# kube-burner-ocp vs kubevirt-benchmark (virtbench): Comparison Report

**Date:** 2026-06-16

## Overview

| Dimension | **kube-burner-ocp** | **kubevirt-benchmark (virtbench)** |
|---|---|---|
| **Maintainer** | Red Hat / CNCF community (kube-burner project) | Portworx (Pure Storage) |
| **Language** | Go | Python |
| **Stars / Forks** | 24 / 52 | 33 / 5 |
| **Contributors** | 30 | 5 |
| **Latest release** | v1.11.16 (2026-06-05), weekly cadence | v2.0.0 (2026-06-08), 2 releases total |
| **Created** | Dec 2023 | Dec 2025 |
| **Scope** | Full OpenShift/K8s + KubeVirt workloads | KubeVirt-only, storage-focused |
| **Platform target** | OpenShift (primary), vanilla K8s | Any K8s with KubeVirt + CSI storage |

---

## Test Coverage Map

### KubeVirt-Specific Workloads (Head-to-Head)

| Test Scenario | kube-burner-ocp | virtbench | Notes |
|---|:---:|:---:|---|
| **VM density / scale-out** | `virt-density` (fill nodes with VMs) | `datasource-clone` (sequential provisioning) | kube-burner measures control-plane pressure; virtbench measures end-to-end time-to-SSH |
| **Boot storm** | -- | `datasource-clone --boot-storm` | **Gap in kube-burner-ocp** -- no dedicated boot-storm scenario |
| **VM cloning (snapshot-based)** | `virt-clone`, `virt-clone-multi` | `datasource-clone` (DataSource-based) | kube-burner supports snapshot + multi-namespace cloning; virtbench uses DataSource clone approach |
| **Live migration** | `virt-migration` | `migration` (sequential, parallel, evacuate, round-robin, multi-node) | virtbench has richer migration modes (multi-node evacuation, interleaved scheduling, auto-select-busiest) |
| **Capacity benchmark** | `virt-capacity-benchmark` (loop until failure, multi-storage-class) | -- | **Gap in virtbench** -- no run-until-failure capacity probing |
| **Parallel operations** | `virt-parallel` (create + migrate + resize + restart + snapshot in loops) | `chaos-benchmark` (concurrent create + resize + clone + restart + snapshot) | Similar coverage; kube-burner runs sequentially with scaling VMs, virtbench runs all concurrently |
| **Ephemeral VM restart** | `virt-ephemeral-restart` | -- | **Gap in virtbench** -- no ephemeral restart workload |
| **UDN (User-Defined Networks) with VMs** | `virt-udn-density` | -- | **Gap in virtbench** -- no SDN/UDN testing |
| **DataVolume clone** | `dv-clone` | -- | **Gap in virtbench** (covered indirectly via datasource-clone) |
| **Failure/recovery** | -- | `failure-recovery` (FAR-based node failure simulation) | **Gap in kube-burner-ocp** -- no HA/failure-recovery workload |
| **Storage I/O (fio)** | -- | `fio` (deploy + run fio inside VMs, IOPS/BW/latency) | **Gap in kube-burner-ocp** -- no in-VM I/O benchmarking |
| **Storage I/O (elbencho)** | -- | `elbencho` (continuous I/O workload management) | **Gap in kube-burner-ocp** -- no steady-state I/O testing |
| **Disk hotplug/coldplug** | -- | `disk-ops` (attach/detach disks to running/stopped VMs) | **Gap in kube-burner-ocp** -- no disk operations testing |
| **VM snapshots** | (within `virt-parallel`) | `vm-ops vm-snapshot` (batched snapshot creation) | kube-burner includes it in composite workloads; virtbench has a standalone command |
| **Node drain** | -- | `vm-ops drain-nodes` | **Gap in kube-burner-ocp** -- no VM-aware drain testing |
| **VM rebalancing** | -- | `vm-ops rebalance-vms` | **Gap in kube-burner-ocp** |
| **Power toggle (VM on/off)** | -- | `vm-ops power-toggle-vms` | **Gap in kube-burner-ocp** |
| **Block discard** | -- | `vm-ops run-blkdiscard` | **Gap in kube-burner-ocp** |
| **Volume resize** | (within `virt-capacity-benchmark`, `virt-parallel`) | (within `chaos-benchmark`) | Both cover this within composite workloads |
| **Single-node pinning** | -- | `datasource-clone --single-node` | **Gap in kube-burner-ocp** for explicit single-node capacity |

### Broader Kubernetes Workloads (kube-burner-ocp only)

| Workload | Description |
|---|---|
| `cluster-density-v2` / `cluster-density-ms` | Pod/service/route/configmap density |
| `node-density` / `node-density-heavy` / `node-density-cni` | Pod density per node |
| `node-scale` | Node scaling |
| `network-policy` | NetworkPolicy scale |
| `pvc-density` | PVC creation at scale |
| `egressip` | EgressIP testing |
| `web-burner-*` | Service mesh / multi-tier app density |
| `cudn-density` / `udn-bgp` / `evpn` | Advanced networking (UDN, BGP, EVPN) |
| `crd-scale` | CRD scaling |
| `kueue-operator-*` | Kueue batch scheduling |
| `build-farm` | OpenShift build system stress |
| `rds-core` | RDS core workload |
| `custom-workload` | User-defined workload (any YAML template) |

**virtbench has zero non-KubeVirt workloads** -- by design it is purely VM-focused.

---

## Metrics & Output

| Dimension | kube-burner-ocp | virtbench |
|---|---|---|
| **Control-plane metrics** | Prometheus queries (CPU, memory, API latency, etcd, etc.) | None -- no Prometheus integration |
| **VM lifecycle latency** | `vmLatency` measurement (VM/VMI/pod state transitions) | Wall-clock time-to-SSH (from API call to guest network reachable) |
| **Latency decomposition** | Phase transitions (Pending->Scheduled->Running) | `clone_duration` + `running_time` + `ping_time` |
| **Storage metrics** | Via Prometheus queries | fio/elbencho (IOPS, bandwidth, latency) |
| **Output formats** | JSON, ElasticSearch indexing | JSON, CSV, interactive HTML dashboard |
| **Dashboards** | Pre-built Grafana dashboards (8 virt-specific) | Auto-generated HTML dashboard |
| **Alerting** | Yes (OCP alert profiles) | No |
| **CI integration** | Deep (OpenShift CI, regular regression runs) | Designed for staging CI pipelines |

---

## Pros & Cons

### kube-burner-ocp

**Pros:**
- **Broad scope**: 25+ workloads covering the entire OpenShift stack (pods, networking, storage, VMs, CRDs, operators)
- **Deep Prometheus integration**: Collects cluster-level metrics during benchmarks, enabling correlation between resource creation and system health
- **Battle-tested in OpenShift CI**: Used by Red Hat's Performance & Scale team for regression tracking across releases
- **Mature project**: 30 contributors, weekly releases, 2.5 years of active development
- **Grafana dashboards**: 8 pre-built virt-specific dashboards for visualization
- **Alerting support**: Can fire alerts based on benchmark results
- **Extensibility**: `custom-workload` allows arbitrary YAML templates; the Go plugin model enables new workload types
- **Churn support**: virt-density supports VM churn (create/delete cycles) to test sustained load

**Cons:**
- **No data-path benchmarking**: Cannot run fio/iperf inside VMs -- only measures control-plane and lifecycle latency
- **No failure/recovery testing**: No workload simulates node failure and measures VM recovery time
- **No boot storm scenario**: Cannot test simultaneous power-on of pre-provisioned VMs
- **No disk operations testing**: No hotplug/coldplug benchmarks
- **OpenShift bias**: Relies on OpenShift-specific APIs and operators (health checks, virtualization version detection); harder to run on vanilla K8s
- **"Pod Running" vs true readiness**: vmLatency tracks KubeVirt state transitions but doesn't verify guest OS network accessibility like virtbench does
- **Go complexity**: Adding new workloads requires Go development against the kube-burner framework

### kubevirt-benchmark (virtbench)

**Pros:**
- **True VM readiness measurement**: Measures wall-clock time until guest SSH is reachable -- the real "time-to-ready" for operators
- **Rich data-path benchmarking**: Built-in fio and elbencho support for storage I/O measurement inside VMs
- **Failure/recovery testing**: Simulates node failures via Fence Agents Remediation and measures VM recovery
- **VM operations toolkit**: drain, rebalance, snapshot, power-toggle, blkdiscard -- operational tasks beyond pure benchmarking
- **Storage-vendor neutral**: Works with any CSI storage class (Portworx, Ceph, vSphere, EBS)
- **Interactive HTML dashboard**: Auto-generated visual reports with per-VM breakdowns
- **Rich migration modes**: Multi-node evacuation, interleaved scheduling, round-robin, auto-select-busiest
- **Python (lower barrier)**: Easier to extend for operations teams that don't write Go
- **Boot storm testing**: Dedicated scenario for testing simultaneous VM power-on

**Cons:**
- **KubeVirt-only scope**: Cannot benchmark pod, networking, CRD, or operator workloads -- not useful for broader K8s/OCP capacity planning
- **No Prometheus integration**: Doesn't collect cluster-level metrics (CPU, memory, etcd latency) during benchmarks -- you're blind to *why* something is slow
- **Very young project**: 5 contributors, 2 releases, 6 months old -- less proven in production
- **No alerting**: Cannot trigger alerts based on benchmark results
- **No built-in Grafana dashboards**: HTML dashboard only, no time-series visualization
- **Portworx heritage**: While vendor-neutral by design, the project is maintained entirely by Portworx engineers -- community breadth is limited
- **No churn/sustained-load workloads**: Cannot test prolonged create/delete churn cycles
- **No capacity-until-failure**: Cannot automatically scale VMs until the cluster breaks (kube-burner's `virt-capacity-benchmark` does this)

---

## Coverage Gap Summary

| Gap in... | Missing Capability | Available in the other |
|---|---|---|
| **kube-burner-ocp** | In-VM I/O benchmarking (fio/elbencho) | virtbench `fio`, `elbencho` |
| **kube-burner-ocp** | Failure/recovery simulation | virtbench `failure-recovery` |
| **kube-burner-ocp** | Boot storm testing | virtbench `datasource-clone --boot-storm` |
| **kube-burner-ocp** | Disk hotplug/coldplug | virtbench `disk-ops` |
| **kube-burner-ocp** | VM-aware node drain measurement | virtbench `vm-ops drain-nodes` |
| **kube-burner-ocp** | VM rebalancing & power toggle | virtbench `vm-ops` |
| **kube-burner-ocp** | True guest-OS-level readiness (SSH probe) | virtbench SSH-based measurement |
| **virtbench** | Control-plane metrics (Prometheus) | kube-burner-ocp Prometheus integration |
| **virtbench** | Broader K8s workloads (pods, networking, CRDs) | kube-burner-ocp's 20+ non-virt workloads |
| **virtbench** | Capacity-until-failure looping | kube-burner-ocp `virt-capacity-benchmark` |
| **virtbench** | VM churn (sustained create/delete cycles) | kube-burner-ocp `virt-density --churn-*` |
| **virtbench** | UDN/SDN-aware VM density testing | kube-burner-ocp `virt-udn-density` |
| **virtbench** | Alert-based pass/fail | kube-burner-ocp alerting profiles |
| **virtbench** | Grafana time-series dashboards | kube-burner-ocp pre-built dashboards |
| **virtbench** | Ephemeral VM restart | kube-burner-ocp `virt-ephemeral-restart` |

---

## Recommendation

The tools are **complementary, not competing**. kube-burner-ocp excels at control-plane stress testing and broad OpenShift capacity planning, while virtbench fills the data-path and operational-readiness gaps that container-centric tools miss. For a comprehensive KubeVirt validation suite, you'd ideally use both: kube-burner-ocp for "can the cluster handle 1000 VMs" and virtbench for "how fast do those VMs actually boot, migrate, and recover."

---

## Sources

- [kube-burner-ocp GitHub](https://github.com/kube-burner/kube-burner-ocp)
- [kubevirt-benchmark GitHub](https://github.com/portworx/kubevirt-benchmark)
- [Benchmarking KubeVirt performance with virtbench (CNCF Blog)](https://www.cncf.io/blog/2026/06/08/benchmarking-kubevirt-performance-with-virtbench/)
- [Red Hat: KubeVirt CRD Support for kube-burner](https://www.redhat.com/en/blog/introducing-kubevirts-crd-support-for-kube-burner-to-benchmark-kubernetes-and-openshift-creation-of-vms)
- [Portworx: KubeVirt Production Readiness Benchmark](https://portworx.com/blog/kubevirt-production-readiness-benchmark/)
- [kube-burner-ocp Documentation](https://kube-burner.github.io/kube-burner-ocp/latest/)
