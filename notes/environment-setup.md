# Environment Setup

## Versions
- Ubuntu 24.04.4 (WSL2, kernel 6.18.33.2), native Docker Engine 29.6.2 (~28MB resident)
- kind v0.32.0 / kubectl v1.36.2 / helm v3.21.3 / k9s v0.51.0
- Go 1.26.5 / uv 0.11.29
- Cluster: kindest/node:v1.36.1, single node, context=kind-aibrix

## Memory accounting (free -h, "used" column)
- Idle baseline ~0.5Gi -> cluster up (idle) 1.2Gi, net increase ~0.7Gi
- Planned budget for kind base was ~1.5GB: idle measurement comes in under budget; re-measure after deploying AIBrix
- available: 8.6Gi
