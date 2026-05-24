# Istio Multi-Cluster Mesh Setup with Kind (Ambient Mode)

This repository contains a proof-of-concept (POC) for setting up a sidecarless, multi-cluster, multi-network **Istio Ambient Mesh** using Kubernetes Kind clusters running on separate networks.

For detailed sequence diagrams, traffic flows, and components details, see [architecture.md](architecture.md).

---

## Architecture Overview

Instead of injecting resource-heavy Envoy sidecars into every pod, this architecture leverages a highly resilient **Multi-Primary** setup utilizing Istio's next-generation **Ambient Mesh** data plane:

- **Control Plane**: Each cluster runs its own local `istiod` instance.
- **L4 Secure Overlay**: Deployed sidecarless via node-level `ztunnel` and `istio-cni` DaemonSets on every cluster.
- **Cross-Cluster Trust**: A generated shared Root CA signs intermediate certificates for all clusters, allowing secure L4 mTLS (HBONE) over network boundaries.
- **Mutually Shared Service Registry**: Bidirectional discovery secrets (remote secrets) sync endpoint registries between clusters securely.
- **Network Boundaries Bridge**: Cross-network traffic is routed over east-west gateways configured with `15443` (AUTO_PASSTHROUGH) and `15008` (HBONE).

---

## Prerequisites

- [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installing-from-release-binaries)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Task](https://taskfile.dev/)
- [istioctl (v1.24+)](https://istio.io/latest/docs/setup/getting-started/#download)
- [Podman Desktop / Podman CLI](https://podman-desktop.io/) (and `podman-docker` compatibility layer)
- `openssl` (for root/intermediate CA generation)
- `jq`

---

## Quick Start Command Registry

Use `task` to spin up, configure, verify, and tear down the mesh:

```bash
# List all available tasks
task

# 1. Boot up clusters, generate certificates, install Ambient mesh & establish peer trusts
task setup

# 2. Check cluster-to-cluster registry sync status
task verify-mesh

# 3. Deploy multi-cluster workloads (helloworld v1/v2/v3, curl, nginx) in ambient namespaces
task deploy-nginx

# 4. Spin up Prometheus & Kiali monitoring dashboards
task kiali-setup

# 5. Launch Kiali Dashboard to visualize sidecarless traffic flows
task kiali-dashboard

# 6. Tear down all deployed Kubernetes applications, secrets, and mesh configs
task clean-mesh

# 7. Delete all Kind clusters from the local system
task clean
```

---

## Component Topology

### **cluster1 (Primary - Ambient)**
- MetalLB (LoadBalancer IPs: `172.18.255.200 - 172.18.255.220`)
- Standard Kubernetes Gateway API CRDs (v1.1.0)
- Istio control plane (`istiod` with `ambient` profile)
- Node components (`ztunnel` and `istio-cni` DaemonSets)
- Istio east-west gateway (cross-cluster HBONE port `15008` & `15443`)
- Localhost gateway for browser routing (`*.localhost`)
- Intermediate CA signed by shared Root CA
- Remote registry secrets for `cluster2` and `cluster3`

### **cluster2 (Primary - Ambient)**
- MetalLB (LoadBalancer IPs: `172.18.255.221 - 172.18.255.240`)
- Standard Kubernetes Gateway API CRDs (v1.1.0)
- Istio control plane (`istiod` with `ambient` profile)
- Node components (`ztunnel` and `istio-cni` DaemonSets)
- Istio east-west gateway (cross-cluster HBONE port `15008` & `15443`)
- Intermediate CA signed by shared Root CA
- Remote registry secrets for `cluster1` and `cluster3`

### **cluster3 (Primary - Ambient)**
- MetalLB (LoadBalancer IPs: `172.18.255.241 - 172.18.255.250`)
- Standard Kubernetes Gateway API CRDs (v1.1.0)
- Istio control plane (`istiod` with `ambient` profile)
- Node components (`ztunnel` and `istio-cni` DaemonSets)
- Istio east-west gateway (cross-cluster HBONE port `15008` & `15443`)
- Intermediate CA signed by shared Root CA
- Remote registry secrets for `cluster1` and `cluster2`

---

## Verifying Sidecarless HBONE Traffic

After running `task deploy-nginx`, verify that pods are communicating sidecarless over HBONE tunnels:

1. **Verify No Sidecar Proxies**:
   ```bash
   kubectl get pods -n sample --context kind-cluster1
   ```
   *Observe that the container count is `1/1` (no `istio-proxy` injected).*

2. **Verify Namespace Dataplane Label**:
   ```bash
   kubectl get namespace sample --show-labels --context kind-cluster1
   ```
   *Observe the label `istio.io/dataplane-mode=ambient` is set.*

3. **Monitor ZTunnel Logs**:
   To watch L4 HBONE handshakes happening across clusters in real time, run:
   ```bash
   kubectl logs -n istio-system -l app=ztunnel --context kind-cluster1 -f
   ```
   *Observe outbound mTLS connection tunnels being established to external IPs on HBONE port `15008` / `15443`.*

---

## Relevant References

- [Istio Ambient Mesh Documentation](https://istio.io/latest/docs/ambient/)
- [Istio Multi-Cluster Documentation](https://istio.io/latest/docs/setup/install/multicluster/)
- [Kubernetes Gateway API Specification](https://gateway-api.sigs.k8s.io/)
- [Kiali Documentation](https://kiali.io/)