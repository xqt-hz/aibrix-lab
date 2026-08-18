# production-stack warm-up — architecture notes, incident log, and friction list

Scope: `vllm-project/production-stack`, chart `vllm-stack` 0.1.11, source pinned at commit
`90ddf82`. Deployment target: single-node kind cluster on WSL2 (10GB memory budget),
CPU-only engines (`vllm/vllm-openai-cpu:v0.25.1-x86_64`, AVX2-tier host), model
`facebook/opt-125m`. All `file:line` references below are pinned at `90ddf82`
(`blob/90ddf82/...#L...` permalinks).

Config artifacts live in `configs/production-stack/`:
`ps-values-cpu-base.yaml` (engines + router, hardened) and
`ps-values-observability.yaml` (ServiceMonitors + dashboards + trimmed
kube-prometheus-stack subchart).

## Architecture notes (verified hands-on)

- **Request path.** Client → router (FastAPI in-process proxy) → engine OpenAI
  endpoints. The router is both data plane and control plane in one Python process —
  the key contrast point against Envoy/ext_proc-style platforms.
- **Service discovery.** Kubernetes mode watches pods by label selector
  (`src/vllm_router/service_discovery.py`); the selector derives from
  `servingEngineSpec.labels` (default `environment=test,release=test`) — an implicit
  contract hidden in values.
- **Routing logics** (`src/vllm_router/routers/routing_logic.py`, 753 lines):
  `RoundRobinRouter` L139; `SessionRouter` L198 — a **consistent hash ring**
  (HashRing), not a sticky table; requests without a session id fall back to the
  lowest-QPS backend. `initialize/reconfigure_routing_logic` L669/L716.
  `PrefixAwareRouter` L431 + `prefix/hashtrie.py` reserved as the comparison target
  for the prefix-cache experiment phase.
- **Dual metrics paths.** The router scrapes engine `/metrics` itself every 15s for
  routing decisions (`stats/engine_stats.py`, log tag `engine_stats.py:146`) —
  fully independent of Prometheus scraping. Routing does not depend on the
  monitoring stack being alive.
- **Observability (current upstream path).** The standalone `observability/` folder
  is deprecated. The supported path is chart-internal: `serviceMonitor.enabled`
  (engine + router) + `grafanaDashboards.enabled` (ConfigMaps picked up by the
  Grafana sidecar) + the `kube-prometheus-stack` subchart. The parent chart pre-wires
  `serviceMonitorSelector` to `app.kubernetes.io/part-of=vllm-stack`, so Prometheus
  scrapes only the vLLM engine + router; Kubernetes/node dashboards staying empty is
  by design in this setup.
- **GPU gating.** `_helpers.tpl` `chart.resources` uses `gt (int .requestGPU) 0`;
  `requestGPU: 0` omits `nvidia.com/gpu` entirely — clean CPU scheduling with no
  node-affinity trap.
- **Helm/CRD semantics (learned the hard way).** Helm installs a chart's `crds/`
  directory only on `install`, never on `upgrade`. Enabling a condition-gated
  subchart (kube-prometheus-stack) on upgrade therefore fails with "ensure CRDs are
  installed first"; fix is a manual `kubectl apply --server-side -f <crds dir>`
  (server-side because prometheus-operator CRDs exceed the 256KB client-side
  annotation limit).

## Measured evidence

All numbers below were captured on the single-node kind cluster described in
Scope. Absolute latencies are CPU-inference figures on contended laptop cores —
treat them as relative signals, not performance claims. Raw log excerpts
below are abridged: date prefixes, epoch fields and logger suffixes are
elided and request ids truncated — time-of-day, `session id`, target and
`process time` fields are verbatim. Pod IPs differ across excerpts because
pods were rebuilt between captures; the discovery/scrape chain re-resolved
targets automatically each time.

### Round-robin (control fingerprint)

- Setup: `routingLogic=roundrobin`, 2 engine replicas; 6 sequential
  `POST /v1/completions` from a single client (spacing ≈1s, set by CPU
  inference latency itself).
- Observation (router log, `Routing request ... to http://<ip>:8000`): targets
  alternate strictly A-B-A-B-A-B between the two engine pod IPs — three full
  cycles, zero deviation. The `session id` field reads `None` on every line
  (no session key configured); that field is the flip-bit the affinity
  experiment later watches.
- Routing-decision overhead (`process time` on the same log line): first
  decision 2.1ms (connection warm-up), then a stable ≈0.3ms. This is the
  in-process Python data-plane figure for the platform comparison table.

Raw router-log excerpt (engine pods held `10.244.0.9` / `10.244.0.8` at capture
time). The two self-scrape lines 15s apart are the router's own metrics loop —
independent of Prometheus; the 11s gap before the second routed request is the
warm-up effect described below:

```
[01:17:57,094] Scraping metrics from 2 serving engine(s)
[01:18:12,112] Scraping metrics from 2 serving engine(s)
[01:18:25,623] Routing request 96ff881c… with session id None to http://10.244.0.9:8000, process time = 0.0021
[01:18:36,703] Routing request f3ae658f… with session id None to http://10.244.0.8:8000, process time = 0.0004
[01:18:37,442] Routing request df995491… with session id None to http://10.244.0.9:8000, process time = 0.0003
[01:18:38,255] Routing request afcf61d3… with session id None to http://10.244.0.8:8000, process time = 0.0003
[01:18:38,996] Routing request 82eeea04… with session id None to http://10.244.0.9:8000, process time = 0.0003
[01:18:39,918] Routing request 56628bd4… with session id None to http://10.244.0.8:8000, process time = 0.0003
```

### Session affinity (consistent hash ring)

- Setup: `--set routerSpec.routingLogic=session --set routerSpec.sessionKey=x-user-id`,
  2 engine replicas (backend A / backend B); 5 requests per session key, then a
  scatter round with 6 additional keys (8 distinct keys total).
- Stickiness: the `session id` field switches from `None` to the raw header
  value; alice lands 5/5 on backend A and bob lands 5/5 on backend A — zero
  intra-session migration.
- Distribution: across the 8 keys both backends receive traffic —
  alice/bob/eve → backend A; dave/frank/grace/henry → backend B (one key
  clipped from the log tail window). Two keys hashing to the same ring node
  (alice + bob) is correct consistent-hashing behavior, not a defect.
- Reading: **per-session consistency ≠ cross-session balance.** The ring
  guarantees stability per key (and minimal remapping when the backend set
  changes) — it does not promise uniform spread over a small key population.
- Overhead: first decision 14ms (includes hash-ring initialization), then
  0.3–0.5ms — same order of magnitude as round-robin.

Raw excerpts — stickiness (9 of the 10 requests landed inside the captured tail
window) and the scatter round (5 of 6 additional keys captured; one scrolled
past). Backend A = `10.244.0.20`, backend B = `10.244.0.21` at capture time;
the two ~11–14ms first decisions are cold-path re-warms after idle:

```
[07:16:43,387] Routing request 859b2bc5… with session id alice to http://10.244.0.20:8000, process time = 0.0140
[07:16:43,652] Routing request f12b0618… with session id alice to http://10.244.0.20:8000, process time = 0.0003
[07:16:43,827] Routing request 94d1ebdf… with session id alice to http://10.244.0.20:8000, process time = 0.0003
[07:16:44,014] Routing request 1532fd1e… with session id alice to http://10.244.0.20:8000, process time = 0.0003
[07:16:44,374] Routing request d95f9c79… with session id bob to http://10.244.0.20:8000, process time = 0.0004
[07:16:44,648] Routing request 652ebdf4… with session id bob to http://10.244.0.20:8000, process time = 0.0004
[07:16:45,033] Routing request a790807d… with session id bob to http://10.244.0.20:8000, process time = 0.0004
[07:16:45,481] Routing request 54615567… with session id bob to http://10.244.0.20:8000, process time = 0.0005
[07:16:45,827] Routing request 11183c5d… with session id bob to http://10.244.0.20:8000, process time = 0.0005
```

```
[07:28:47,623] Routing request 732d07e4… with session id dave to http://10.244.0.21:8000, process time = 0.0113
[07:28:47,852] Routing request ef6f2210… with session id eve to http://10.244.0.20:8000, process time = 0.0003
[07:28:48,128] Routing request b23470c7… with session id frank to http://10.244.0.21:8000, process time = 0.0003
[07:28:49,086] Routing request 670dbcc4… with session id grace to http://10.244.0.21:8000, process time = 0.0003
[07:28:49,340] Routing request 11ed7956… with session id henry to http://10.244.0.21:8000, process time = 0.0003
```

### Scrape chain (metrics path, verified level by level)

- Object level: `kubectl get servicemonitors` lists the two relevant SMs
  (`vllm-engine-servicemonitor`, `vllm-router-servicemonitor`) plus ~10 inert
  kps component SMs (coredns/kubelet/apiserver/…) that exist but are never
  scraped — the pre-wired `serviceMonitorSelector`
  (`app.kubernetes.io/part-of=vllm-stack`) selects only the vLLM pair.
- Target level: Prometheus `/api/v1/targets` reports exactly 3 active targets,
  all `up` — two engine pods and the router, each scraped on `:8000/metrics`.
- Panel level (Grafana vLLM dashboard, fed 60 requests at 1 req/2s,
  `max_tokens=8`): request-latency histogram buckets 34 + 25 + 1 and TTFT
  histogram buckets 36 + 15 + 6 + 2 + 1 — **both sum exactly to 60**; every
  request sent is accounted for end-to-end through the pipeline.
- Series behavior: after the kill-proof pod replacement, "Running Requests"
  shows two series for the same logical engine — metric series follow the
  `instance` label, so pod churn starts new series instead of continuing old
  ones. Directly relevant to reading replica-count/autoscaling graphs later.
- Known blemishes: the "Average ITL" panel shows No data while TTFT populates
  (suspected dashboard/metric-name drift vs. the current vLLM — friction #10);
  GPU/KV panels are empty on the CPU backend (expected).

Raw target query (`/api/v1/targets`, reduced to `health | job | scrapeUrl`):

```
3 active targets
  up | vllm-opt125m-cpu-engine-service | http://10.244.0.5:8000/metrics
  up | vllm-opt125m-cpu-engine-service | http://10.244.0.6:8000/metrics
  up | vllm-router-service | http://10.244.0.7:8000/metrics
```

### Warm-up effect (benchmark hygiene)

- First request after an engine (re)start: ≈11–20s; steady-state requests: ≈1s
  (CPU inference). The lone 20.0-second bucket in *both* histograms above is
  that single post-restart request made visible in the data.
- Rule for load-test phases: always send warm-up traffic before measuring, or
  one cold request will dominate the TTFT tail.

### Memory footprint (`free -h` "used"; 9.7Gi total)

- Cluster idle baseline ≈1.2Gi (kind base ≈0.7Gi over WSL idle).
- Core stack (router + 2 CPU engines, no monitoring) ≈8.4Gi — engines settle
  at ≈2.5–3Gi each under the 4Gi limit, router ≈1Gi.
- Full stack (+ trimmed kube-prometheus-stack) ≈9.0Gi; available ≈0.7Gi with
  swap engaged (~0.25Gi).
- Observed failure mode near available ≈0.75Gi: Grafana query starvation,
  cascading pod restarts, dropped port-forward tunnels. Relief valves that
  worked: scale Grafana to 0 during heavy phases (Prometheus keeps recording)
  and run a single engine replica outside multi-backend experiments.

## Incident log (symptom → root cause → fix → rule)

1. **Router CrashLoop ×13.** Image `lmcache/lmstack-router:latest` is 5.4GB; default
   router startupProbe budget ≈ 5s + 5s×3 = 20s; under CPU contention Python import
   alone exceeds it. Fix: `routerSpec.startupProbe` 30/10/60.
2. **Engine "Error"/exit 1, no traceback, ~2–5.5 min lifespans.** Root cause:
   cgroup **child-process OOM** — dmesg shows `VLLM::Worker` (anon-rss ≈1.95GiB)
   killed under `CONSTRAINT_MEMCG`; pid 1 exits 1 after losing its children, so the
   container reports `Error`, not `OOMKilled`. `oom_score_adj=898` is the kubelet
   Burstable-QoS marker. Fix: `limitMemory` 3Gi → 4Gi (fp32 weights + torch runtime
   + compile peak + 1GiB KV ≈ 3.1GiB).
   **Rule:** exit 1 + no traceback + dmesg memcg entry ⇒ child OOM masquerading as a
   generic error.
3. **Single-node rolling-update livelock.** Old ReplicaSet (crash-looping) starved
   the new one; neither converged; load average hit 89 on 10 vCPU and the API path
   wedged. Recovery: host reboot, then `kubectl delete rs <old> --wait=false` before
   the compile storm re-formed. Prevention now in values:
   `servingEngineSpec.strategy: {type: Recreate}` (kill-old-then-start-new is the
   right shape for one overcommitted node). Note: `strategy` governs rollouts only —
   manual pod deletion is replaced by the ReplicaSet with brief overlap.
4. **Interrupted `helm upgrade`.** No lock resulted; `helm history` showed the prior
   revision `deployed`. **Rule:** judge release state by `helm history`, never by
   what the terminal appeared to do.
5. **Self-heal failure on restricted networks.** Chart-wide default
   `imagePullPolicy: Always` (engine, router, sidecar) forces registry round-trips
   on every container start; with DNS-poisoned/blocked registries the whole stack
   stayed down **although every image was already on the node**. Same image,
   `IfNotPresent`: 1-second start vs hours of `ImagePullBackOff`. Side cost:
   `Always`+`latest` also strands superseded layers (>5GB dead weight observed).
6. **Model fetch failures (multi-layer network).** Symptoms evolved:
   `Can't load configuration` (config fetch blocked) → EngineCore init failure
   (weight download timing out). Contributing layers: DNS pollution returning
   unrelated IPs (Meta/Twitter ranges) for `docker.io`/`huggingface.co`; WSL NAT
   not inheriting the host VPN (fixed via `.wslconfig` `networkingMode=mirrored`);
   kind node `resolv.conf` frozen with the poisoned upstream (fixed by rewriting it
   + restarting CoreDNS); large transfers through mirror+NAT stalling with load ≈ 0
   (suspected PMTU blackhole — small responses pass, bulk stalls). Final fix made
   the question moot: see persistence below.
7. **CLI drift.** `huggingface-cli` is deprecated in favor of `hf` — a live example
   of documentation rot of the same kind this friction list tracks upstream.

## Model persistence (root fix) and re-seed runbook

Goal: engine startup must not depend on any external network.

- `modelSpec.pvcStorage: "5Gi"` → chart creates
  `vllm-opt125m-cpu-storage-claim`, mounts it at `/data`, and switches `HF_HOME`
  to `/data` automatically. On kind, the `standard` (local-path) StorageClass binds
  on first consumer (`WaitForFirstConsumer` — a fresh PVC showing `Pending` before
  the pod schedules is normal).
- Seed procedure (host-side download, zero pod networking):

  ```bash
  HF_HOME=~/hf-seed uvx --from huggingface_hub hf download facebook/opt-125m \
    --exclude "*.h5" --exclude "*.msgpack"
  PVPATH=$(kubectl get pv $(kubectl get pvc vllm-opt125m-cpu-storage-claim \
    -o jsonpath='{.spec.volumeName}') -o jsonpath='{.spec.hostPath.path}')
  docker exec aibrix-control-plane rm -rf $PVPATH/hub
  docker cp ~/hf-seed/hub aibrix-control-plane:$PVPATH/
  ```

- `HF_HUB_OFFLINE=1` (in values) removes even the startup-time metadata probe.
- Validation: deleting the engine pod yields a fresh `1/1` in ~2 minutes with zero
  download (compile warm-up only). Replica #2 shares the same RWO volume on the
  single node — second replicas start download-free.
- **Caution:** `helm uninstall` deletes the PVC and its data (local-path reclaim =
  Delete). The seed source persists on the host at `~/hf-seed`; re-seeding after a
  reinstall is the same `docker cp`, ~30 seconds.

## Friction list (upstream PR candidates)

1. No CPU deployment path under `tutorials/` — the only official CPU reference
   config is buried in the Terraform EKS module.
2. The "minimal" tutorial requires `requestGPU: 1` + 16Gi memory — unschedulable on
   laptop-class kind with no hint given.
3. `observability/` is deprecated upstream but multiple tutorials still point at it
   instead of the chart-internal path (`helm/README.md#observability`).
4. Router image defaults to `latest` + `pullPolicy: Always`: non-reproducible, and
   (proven twice) prevents offline self-healing; also strands superseded 5GB layers.
5. `shmSize` default is a 20Gi memory-backed emptyDir — a landmine on small hosts.
6. `deployment-vllm-multi.yaml` picks the vllm binary path via string equality on
   `repository == "lmcache/vllm-openai"` — breaks under image mirroring/renaming.
7. The Terraform CPU reference points at the legacy ECR channel with an
   AVX512-only tag (SIGILL on AVX2 hosts; upstream issue #18660). Current official
   channel: Docker Hub `vllm/vllm-openai-cpu`, AVX2-capable since 0.17.0.
8. Router startupProbe defaults (≈20s total budget) are untenable for a 5.4GB
   image on modest hardware.
9. Chart-wide `imagePullPolicy: Always` across engine/router/sidecar (see incident
   5) — recommend `IfNotPresent` defaults or at least a documented override.
10. Grafana dashboard: "Average ITL" panel shows No data while TTFT populates —
    suspected metric-name drift vs. current vLLM; PromQL to be verified.

Quirk (observation, not yet a PR): a release named `vllm` makes Kubernetes
service-link env vars (`VLLM_ROUTER_SERVICE_PORT_...`) collide with vLLM's own
`VLLM_*` env scan — harmless warnings; remedy would be `enableServiceLinks: false`.

## Environment prerequisites (reproducibility)

- CPU ISA gate: `grep -o 'avx[0-9a-z_]*' /proc/cpuinfo | sort -u` — AVX2-only hosts
  must use the Docker Hub CPU channel (≥0.17.0), drop `--device cpu`.
- Restricted networks: WSL2 `networkingMode=mirrored` to inherit a host VPN; kind
  node `resolv.conf` may need clean upstreams + CoreDNS restart; prefer the
  persistence + offline path above over fighting per-layer connectivity.
