# Blue View Infrastructure

Infrastructure-as-code and design records for **Blue View**, my personal three-node Proxmox cluster over 100GbE Cisco Nexus fabric. I use it to build and document datacenter networking skills: eBGP fabrics, Kubernetes networking, lossless Ethernet (RoCEv2), and network automation.

> **Status:** This repository is in it's early stages. The physical platform is up. Kubernetes with BGP peering (Phase 1) is in progress.

---

## What this lab demonstrates

- **Datacenter routing:** eBGP between Kubernetes nodes and a Nexus 9300 in a dedicated VRF, following the RFC 7938 model
- **Kubernetes networking:** Cilium in native-routing mode with kube-proxy replacement, plus LoadBalancer IPs advertised over BGP with ECMP
- **Design discipline:** every significant decision recorded as an ADR with its sources ([`docs/adr/`](docs/adr/))
- **Coming next:** GitOps-driven network changes, a VXLAN BGP EVPN fabric, and RoCEv2 tuning on ConnectX-5

---

## Platform

| Component | Details |
| --- | --- |
| Compute | 3x Proxmox VE nodes (`node-0X.lab.blue-view.org`), ~140 CPU cores, 384 GB RAM total (128 GB per node) |
| Fabric | Cisco Nexus N9K-C93108TC-EX (`nx-01`), Mellanox ConnectX-5 100GbE NICs |
| Server uplinks | Dual 100GbE per server in LACP, plus 1GbE management |
| Storage | ~35 TB raw. ZFS primary pool on `node-02` (striped mirrors + hot spare), backup pool on `node-03` |
| Edge / security | OPNsense (`fw-01`) with VLAN segmentation and VRF `LAB` transit |
| Identity | Authentik SSO at `auth.lab.blue-view.org` |

### Network segments

| VLAN | Name | Purpose | MTU |
| --- | --- | --- | --- |
| 30 | MGMT-EDGE | Management / home edge | 1500 |
| 21 | COROSYNC-LINK1 | Proxmox cluster heartbeat | 1500 |
| 31 | TRANSIT-LAB | `fw-01` ↔ `nx-01` transit (VRF LAB) | 1500 |
| 40 | NFS-STORAGE | Storage traffic | 9000 |
| 50 | MIGRATION | Live migration | 9000 |
| 60 | RDMA-ROCE | RoCEv2 (planned) | 9000 |
| 100 | VM-SERVERS | General lab VMs (VRF LAB) | 1500 |
| 110 | VM-K8S | Kubernetes nodes (VRF LAB) | 1500 |
| 120 | VM-AI-LAB | AI / HPC workloads (VRF LAB) | 1500 |

### Phase 1 topology

```mermaid
flowchart TB
    fw["fw-01 · OPNsense<br/>Transit VLAN 31"] --- nx["nx-01 · Nexus 93108TC-EX<br/>AS 65100 · VRF LAB<br/>SVI Vlan110 10.1.110.254"]
    nx ---|"2x100G LACP"| n1["node-01<br/>k8s-cp-01 · k8s-wk-01"]
    nx ---|"2x100G LACP"| n2["node-02<br/>k8s-cp-02 · k8s-wk-02"]
    nx ---|"2x100G LACP"| n3["node-03<br/>k8s-cp-03 · k8s-wk-03"]
```

Every Kubernetes VM runs Cilium (AS 65110) and peers eBGP with `nx-01`. It advertises its pod /24 from `10.110.0.0/16` and LoadBalancer /32s from `10.111.0.0/24`.

---

## Implemented

- [x] Three-node Proxmox VE cluster
- [x] 100GbE fabric: ConnectX-5 NICs to Nexus 93108TC-EX with dual-link LACP bonds per server
- [x] VLAN plan and addressing (`10.1.<vlan>.0/24` convention), configured on the switch and hosts
- [x] VRF `LAB` with `nx-01` as gateway for lab VLANs and `fw-01` transit
- [x] OPNsense edge firewall with VLAN segmentation
- [x] Authentik SSO for lab services under `lab.blue-view.org`
- [x] Ceph removed in favour of ZFS, given the uneven drive layout across my nodes
- [X] **ZFS pools:** primary on `node-02`, backup on `node-03`
## In progress

- [ ] **Phase 1: Kubernetes + BGP to the fabric**
  - [ ] Six kubeadm VMs (3 control plane with stacked etcd, 3 workers)
  - [ ] kube-vip API VIP (ARP mode)
  - [ ] Cilium: native routing, kube-proxy replacement, cluster-pool IPAM
  - [ ] Cilium BGP Control Plane peering with `nx-01` (inbound prefix filtering, `maximum-prefix`, ECMP)
  - [ ] Cilium LB IPAM for LoadBalancer services
  - [ ] ADRs for each Phase 1 design decision

## Roadmap

| Phase | Goal | Highlights |
| --- | --- | --- |
| 2 | **Network automation / GitOps** | NetBox as source of truth, Ansible-rendered NX-OS config, Argo CD for cluster state, Batfish + kubeconform in CI |
| 3 | **VXLAN BGP EVPN fabric** | Virtual leaf-spine (Nexus 9000v), `nx-01` as border leaf, type-5 routes to Kubernetes services, multi-tenant L3VNIs |
| 4 | **RoCEv2 / lossless Ethernet** | PFC + ECN/DCQCN on `nx-01`, SR-IOV VFs into Kubernetes (Multus / NVIDIA Network Operator), `perftest` and MPI benchmarks |
| 5 | **Tenant onboarding pipeline** | One pull request creates a VLAN/VNI, VRF, namespace, BGP-advertised service and optional RDMA network |
| — | **Observability** | gNMI streaming telemetry from NX-OS, Hubble, Prometheus/Grafana dashboards |
| — | **Storage networking** | Isolated Fibre Channel lab (HBAs, MDS 9148S), NVMe-oF over TCP and RoCE |
| — | **HPC** | Slurm + OpenMPI over RoCE, OSU micro-benchmarks |

---

## Repository layout

```
docs/
  architecture.md       topology, addressing, ASN plan
  adr/                  architecture decision records
  runbooks/             rebuild, recovery and troubleshooting procedures
  diagrams/             exported diagrams
network/nx-01/          sanitized running-config and config snippets
proxmox/                cloud-init templates and VM build scripts
kubernetes/
  bootstrap/            kubeadm and kube-vip
  platform/cilium/      Helm values, BGP and LB IPAM resources
  apps/smoke-test/      LoadBalancer validation workload
.github/workflows/      linting and validation
```

## Conventions

- **Naming:** hosts and VMs use FQDNs under `lab.blue-view.org`
- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/), e.g. `feat(cilium): add BGP peering to nx-01`
- **Milestones:** tagged per phase (`phase-1-complete`, …)
- **Secrets:** never committed. Scanned with gitleaks; encrypted secrets (SOPS + age) arrive in Phase 2.

## License

MIT, unless noted otherwise in a subdirectory.
