# Istio Multi-Cluster Mesh Architecture (Ambient Mode)

## Overview

This POC demonstrates a highly resilient **Multi-Primary** Istio multi-cluster topology in **Ambient mode** using Kind clusters running on separate virtual networks. Instead of traditional sidecar proxies, the data plane utilizes sidecarless components (`ztunnel` and `istio-cni`) on every node. 

To achieve high availability and bypass the limitations of Ambient mode in primary-remote configurations, each cluster runs its own local `istiod` control plane. Mutual trust is established across clusters using a shared Root CA, with intermediate CA certificates issued to each cluster. Mutual service discovery is accomplished via secure bidirectional Kubernetes API endpoint sharing (remote secrets).

```mermaid
flowchart TB
    subgraph "Kind Network (podman)"
        subgraph cluster1["cluster1 (Primary - Network 1)"]
            istiod1["istiod"]
            ztunnel1["ztunnel (DaemonSet)"]
            cni1["istio-cni (DaemonSet)"]
            ew1["east-west-gateway"]
            hw1["helloworld-v1"]
        end

        subgraph cluster2["cluster2 (Primary - Network 2)"]
            istiod2["istiod"]
            ztunnel2["ztunnel (DaemonSet)"]
            cni2["istio-cni (DaemonSet)"]
            ew2["east-west-gateway"]
            hw2["helloworld-v2"]
        end

        subgraph cluster3["cluster3 (Primary - Network 3)"]
            istiod3["istiod"]
            ztunnel3["ztunnel (DaemonSet)"]
            cni3["istio-cni (DaemonSet)"]
            ew3["east-west-gateway"]
            hw3["helloworld-v3"]
        end
    end

    %% Bidirectional Discovery Secrets
    istiod1 <-->|"remote-secrets\n(API Endpoints)"| istiod2
    istiod1 <-->|"remote-secrets\n(API Endpoints)"| istiod3
    istiod2 <-->|"remote-secrets\n(API Endpoints)"| istiod3

    %% Cross-Network Data Plane mTLS (HBONE)
    ztunnel1 <-->|"HBONE (mTLS) via\nEast-West Gateway (15443)"| ztunnel2
    ztunnel1 <-->|"HBONE (mTLS) via\nEast-West Gateway (15443)"| ztunnel3
    ztunnel2 <-->|"HBONE (mTLS) via\nEast-West Gateway (15443)"| ztunnel3
```

---

## Traffic Flows

### 1. Control Plane & Service Discovery
In a Multi-Primary Ambient topology, each cluster has a fully functional local `istiod` control plane configuring its local node components (`ztunnel` and `istio-cni`) via in-cluster secure gRPC channels. Cross-cluster service discovery is established bidirectionally through remote secrets.

```mermaid
sequenceDiagram
    participant kube1 as Kube API Server (Cluster 1)
    participant istiod2 as istiod (Cluster 2)
    participant ztunnel2 as ztunnel (Cluster 2 Nodes)

    Note over istiod2,kube1: Enabled by cluster1 remote secret on cluster2
    istiod2->>kube1: Watch endpoints, pods, services
    kube1-->>istiod2: Stream cluster1 endpoint updates
    istiod2->>ztunnel2: Push updated L4 routing config (HBONE endpoints)
```

### 2. Cross-Cluster L4 Data Plane (HBONE Tunneling)
When a pod in `cluster1` initiates a request to a service backed by a pod in `cluster2`:
1. The client's traffic is transparently redirected by `istio-cni` to the local `ztunnel` on `cluster1`.
2. The source `ztunnel` encrypts and tunnels the traffic using **HBONE** (HTTP-Based Overlay Network Encapsulation, running HTTP/2 over mTLS).
3. Because the clusters are on different networks, `ztunnel` routes the mTLS-wrapped HTTP/2 CONNECT request to the destination cluster's **east-west gateway** on port `15443`.
4. The destination east-west gateway (configured with `AUTO_PASSTHROUGH`) routes the TLS connection directly to the destination node's `ztunnel` on port `15008`.
5. The destination `ztunnel` terminates the HBONE tunnel, validates mTLS using the shared Root CA chain, and delivers the decrypted L4 payload to the target pod.

```mermaid
sequenceDiagram
    participant client as Client Pod (Cluster 1)
    participant zt1 as Local ztunnel (Cluster 1)
    participant ew2 as East-West GW (Cluster 2)
    participant zt2 as Remote ztunnel (Cluster 2)
    participant target as Target Pod (Cluster 2)

    client->>zt1: TCP packet (App Traffic)
    Note over zt1: Encapsulate in HBONE (HTTP/2 + mTLS)
    zt1->>ew2: HBONE over mTLS (Port 15443)
    Note over ew2: SNI AUTO_PASSTHROUGH to cluster2 ztunnel
    ew2->>zt2: HBONE over mTLS (Port 15008)
    Note over zt2: Terminate HBONE & verify mTLS trust
    zt2->>target: TCP packet (App Traffic)
```

---

## Key Components

| Component | Architecture | Purpose |
|-----------|--------------|---------|
| **istiod** | Multi-Primary | Local control plane for each cluster. Watches local and remote APIs to build the routing directory. |
| **ztunnel** | Sidecarless (DaemonSet) | Secure L4 data plane. Handles mTLS encryption, tunneling (HBONE), telemetry, and L4 authorization policies on each node. |
| **istio-cni** | Sidecarless (DaemonSet) | Intercepts node traffic and transparently redirects it to the node's `ztunnel` without sidecar injection. |
| **istio-eastwestgateway** | Dedicated Gateway | Exposes port `15443` (AUTO_PASSTHROUGH for HBONE mTLS tunneling) and port `15008` (`hbone`) to bridge networks. |
| **MetalLB** | Infrastructure | Assigns local external IP addresses to all gateways, facilitating routing over Podman's kind network bridge. |
| **Shared Root CA** | Security | A shared certificate authority (deployed as `cacerts` secret) ensuring all `ztunnel` instances can authenticate mTLS connections across cluster boundaries. |

---

## Network Configuration

| Cluster | Network | Role | MetalLB IP Range |
|---------|---------|------|------------------|
| **cluster1** | `network1` | Primary (Ambient) | `172.18.255.200 - 172.18.255.220` |
| **cluster2** | `network2` | Primary (Ambient) | `172.18.255.221 - 172.18.255.240` |
| **cluster3** | `network3` | Primary (Ambient) | `172.18.255.241 - 172.18.255.250` |

---

## Service Verification & URLs

Cross-cluster routing can be verified by querying the load-balanced `helloworld` service from the `curl` pod inside any of the clusters. In Ambient mode, requests will round-robin across:
* `helloworld-v1` (running in cluster1)
* `helloworld-v2` (running in cluster2)
* `helloworld-v3` (running in cluster3)

The application gateways are also ready to route traffic to standalone endpoints:

| URL | Targeted Workload Location |
|-----|----------------------------|
| `http://helloworld.localhost/hello` | Round-robin across Cluster 1 (v1), Cluster 2 (v2), and Cluster 3 (v3) |
| `http://nginx.localhost` | Dedicated to Cluster 2 |
| `http://nginx-alt.localhost` | Dedicated to Cluster 3 |
