# Cost-Effective Private Cloud Infrastructure Using Open-Source Technologies

[![Plagiarism Check](https://img.shields.io/badge/Dupli%20Checker-100%25%20Unique%20(0%25%20Plagiarism)-brightgreen)](#artifacts-in-this-repository)
[![Platform](https://img.shields.io/badge/Hypervisor-Proxmox%20VE%208.x-E57000)](#technology-stack)
[![Storage](https://img.shields.io/badge/Storage-Ceph%20BlueStore%20%2B%20MinIO-007ACC)](#distributed-storage-extension-ceph-vmstore)
[![Monitoring](https://img.shields.io/badge/Observability-Prometheus%20%2B%20Grafana-E6522C)](#operations-monitoring--backups)

> **An operational strategy, benchmarked 3-node reference implementation, and conceptual adoption framework for digital transformation in higher education and small enterprises.**

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Authors & Academic Context](#authors--academic-context)
3. [System Architecture](#system-architecture)
4. [Cluster Hardware & Technology Stack](#cluster-hardware--technology-stack)
5. [Empirical Benchmarks & High-Availability Results](#empirical-benchmarks--high-availability-results)
6. [Distributed Storage Extension (Ceph `vmstore`)](#distributed-storage-extension-ceph-vmstore)
7. [Operations, Monitoring & Backups](#operations-monitoring--backups)
8. [Conceptual Adoption Framework (TOE + DOI)](#conceptual-adoption-framework-toe--doi)
9. [Limitations & Future Scope](#limitations--future-scope)
10. [Repository Structure](#repository-structure)

---

## Project Overview

Organizations with predictable, long-running workloads—especially **higher-education institutions** and **small-to-medium enterprises (SMEs)**—frequently face a dual infrastructure barrier:

1. **Public Cloud Economics & Sovereignty:** Consumption-based hyperscale pricing (recurring subscriptions, egress charges, per-core licensing) accumulates significantly for steady-state workloads, while data-localization expectations and abstracted consoles limit infrastructure visibility and pedagogical transparency.
2. **Proprietary / Heavyweight Private Cloud Barriers:** Enterprise hypervisors (e.g., VMware ESXi/vSphere) carry per-core licensing fees, whereas feature-maximal open-source stacks like OpenStack impose steep operational complexity for small IT teams.

This project addresses both gaps by designing, deploying, and benchmarking a **three-node open-source private cloud cluster** at **The Neotia University**, paired with a **conceptual organizational adoption framework** grounded in the Technology–Organization–Environment (TOE) model and Diffusion of Innovations (DOI) theory.

---

## Authors & Academic Context

- **Aritra Adak** — B.Tech in Computer Science Engineering (Cyber Security), The Neotia University, Diamond Harbour, West Bengal, India
- **Gourab Das** — B.Tech in Computer Science Engineering (Cyber Security), The Neotia University, Diamond Harbour, West Bengal, India
- **Aditya Dubey** — B.Tech in Computer Science Engineering (Cyber Security), The Neotia University, Diamond Harbour, West Bengal, India

**Conference Context:** Prepared for the *4th International Conference on Emerging Socio-economic Trends & Business Strategy (ESETBiz 4.0)* — Track: *Cost-Effective Private Cloud Adoption Using Open-Source Technologies*.

---

## System Architecture

The cluster combines KVM virtual machines and LXC containers on **Proxmox VE 8.x**, VLAN-segmented networking via **Open vSwitch**, zero-config WireGuard mesh remote access via **Tailscale**, **Node.js** REST microservices, **MinIO** S3-compatible object storage, **Prometheus + Grafana + PVE Exporter** observability, and a post-paper **Ceph BlueStore** distributed storage pool (`vmstore`).

```mermaid
flowchart TB
    Remote["Remote Admins / Students<br/>(Tailscale WireGuard Mesh)"] --> OVS["Open vSwitch<br/>(VLAN-Segmented 1 Gbps Network)"]

    subgraph Cluster["3-Node Proxmox VE 8.x Cluster (Corosync Quorum)"]
        direction LR
        N1["pve-node1 (192.168.1.4)<br/>Intel Xeon | 32 GB ECC<br/>500 GB SSD + 1 TB HDD<br/>Ceph MON / MGR / OSD.0 (310 GiB)"]
        N2["pve-node2 (192.168.1.5)<br/>Intel Xeon | 16 GB ECC<br/>500 GB SSD + 1 TB HDD<br/>Ceph OSD.1 (310 GiB)"]
        N3["pve-node3 (192.168.1.6)<br/>Intel Xeon | 16 GB ECC<br/>500 GB SSD + 1 TB HDD<br/>Ceph OSD.2 (310 GiB)"]
    end

    OVS --> Cluster
    N1 & N2 & N3 --> Ceph["Ceph RBD Pool: vmstore<br/>(~930 GiB raw, size=1, min_size=1)"]
    Cluster --> Workloads["Workloads<br/>Node.js Microservices (LXC/KVM) + MinIO S3"]
    Cluster --> Obs["Observability Stack (Ubuntu Server)<br/>Prometheus + Grafana + Proxmox PVE Exporter"]
    Cluster --> Backup["Automated Backups<br/>systemd daily-backup.timer (02:15)"]
```

---

## Cluster Hardware & Technology Stack

### Physical Node Specifications

| Component | Specification | `pve-node1` | `pve-node2` | `pve-node3` |
| :--- | :--- | :---: | :---: | :---: |
| **CPU** | Intel Xeon (64-bit) | Yes | Yes | Yes |
| **RAM** | DDR4 ECC | 32 GB | 16 GB | 16 GB |
| **Primary Storage** | SSD (OS + VMs) | 500 GB | 500 GB | 500 GB |
| **Backup Storage** | HDD (Backup) | 1 TB | 1 TB | 1 TB |
| **Networking** | Ethernet NIC | 1 Gbps | 1 Gbps | 1 Gbps |

### Technology Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Hypervisor & Clustering** | Proxmox VE 8.x (KVM + LXC + Corosync) | Unified VM/container management, quorum, HA fencing, live migration |
| **Software-Defined Networking** | Open vSwitch | VLAN segmentation across management, guest, and storage traffic |
| **Remote Connectivity** | Tailscale (WireGuard) | Encrypted peer-to-peer remote access without legacy IPSec overhead |
| **Distributed Block Storage** | Ceph BlueStore (`vmstore` RBD pool) | Pooled ~930 GiB storage across 3× 310 GiB thin-LV OSDs |
| **Object Storage** | MinIO | S3-compatible object storage for application data |
| **Representative Workloads** | Node.js REST Microservices | Application workload benchmarking and HA failover testing |
| **Observability** | Prometheus + Grafana + PVE Exporter | Cluster metrics scraping and dashboard visualization |
| **Backup Automation** | Bash + `systemd` service & timer | Daily scheduled archive creation with 30-day retention |

---

## Empirical Benchmarks & High-Availability Results

### 1. Virtualization Performance vs. Bare-Metal Baseline

Benchmarks were executed using `sysbench` (CPU), `STREAM` (memory bandwidth), `fio` (sequential and random 4K disk I/O), and `iperf3` (network throughput):

| Metric | Tool | Bare-Metal | KVM VM | LXC Container |
| :--- | :--- | :---: | :---: | :---: |
| **CPU** | `sysbench` | 100% | 94–96% | **98.7%** |
| **Memory Bandwidth** | `STREAM` | 100% | 95% | **99%** |
| **Sequential Disk R/W** | `fio` | 100% | 85% | **97%** |
| **Random 4K Disk I/O** | `fio` | 100% | 87% | **96%** |
| **Network Throughput** | `iperf3` | 100% | 98% | **99%** |

**Key Takeaways:**
- **LXC containers** achieved **96–99%** of bare-metal performance by sharing the host kernel, making them ideal for stateless Linux-native microservices.
- **KVM virtual machines** incurred a modest **4–15% overhead**, concentrated in disk I/O due to the VirtIO storage emulation layer, while CPU and network remained within 2–6% of native speed.

### 2. High Availability & Live Migration

| Test Scenario | Storage Backend | Measured Behavior |
| :--- | :--- | :--- |
| **Simulated Node Failure** (`pve-node2` powered off running 2 Node.js LXC containers) | Local storage + Corosync | Failure detected in **~6 s**; automated fencing and restart on `pve-node1` completed in **~35 s** |
| **KVM VM Live/Offline Migration** (20 GB disk) | Local storage | Offline disk-copy migration averaged **110 s** (~**8 s** VM handoff downtime) |
| **LXC Container Migration** | Local storage | Completed in **< 3 s** via incremental rootfs synchronization |
| **Online KVM Live Migration** | Temporary shared NFS datastore | **Zero-downtime** online live migration demonstrated across all 3 nodes |

---

## Distributed Storage Extension (Ceph `vmstore`)

During the initial research paper benchmarking, no Ceph backend was available (identified as a future scope item in Sections X–XI). Subsequent infrastructure work extended the three-node cluster by deploying **Ceph BlueStore** across `PVE1`, `PVE2`, and `PVE3` to merge unused local storage into a unified Proxmox RBD pool:

- **Per-Node OSD Provisioning:** Each node (`PVE1` → `osd.0`, `PVE2` → `osd.1`, `PVE3` → `osd.2`) exposes a **310 GiB** thin-provisioned logical volume (`/dev/pve/loop-storage`) initialized as a BlueStore OSD.
- **Configuration & Keyring Fixes:** Resolved Ceph CLI auto-discovery on `PVE2` by symlinking `/etc/pve/ceph.conf` → `/etc/ceph/ceph.conf` and distributing `client.bootstrap-osd` keyrings to `/etc/pve/priv/` and `/var/lib/ceph/bootstrap-osd/`.
- **Pool Configuration (`vmstore`):** Configured with `size = 1` and `min_size = 1` and RBD enabled, yielding **~930 GiB** of raw pooled VM storage capacity.

> [!WARNING]
> Setting Ceph `size = 1` eliminates replication to maximize usable lab capacity (~930 GiB from 3× 310 GiB OSDs). If any node or OSD fails, objects stored solely on that OSD become unavailable or lost. Production deployments requiring fault tolerance must use `size = 3` (or `min_size = 2`) with redundant storage networking. Additionally, rotate the `client.bootstrap-osd` CephX key if ever exposed in terminal screenshots or logs.

Full step-by-step commands and verification outputs are documented in [docs/ceph-storage-setup.md](docs/ceph-storage-setup.md).

---

## Operations, Monitoring & Backups

Operational tooling added alongside the cluster deployment includes:
- **Automated Daily System Backups:** A hardened root-only script (`/usr/local/sbin/daily_backup.sh`, `umask 077`, 30-day retention) triggered daily at `02:15:00` via `daily-backup.service` and `daily-backup.timer`.
- **Cluster Observability Stack:** Docker Compose deployment under `/opt/proxmox-monitoring` running **Prometheus**, **Grafana**, and **Proxmox PVE Exporter**, scraping nodes `192.168.1.4`, `192.168.1.5`, and `192.168.1.6` via `monitoring@pve` API token authentication.

See [docs/operations-and-monitoring.md](docs/operations-and-monitoring.md) for sanitized configuration details and unit files.

---

## Conceptual Adoption Framework (TOE + DOI)

To complement the technical implementation, the paper proposes a testable conceptual model combining **TOE**, **Diffusion of Innovations**, and **UTAUT**:

- **Independent Variables:**
  1. *Relative Cost Advantage* (`H1`: +)
  2. *Perceived Technical Complexity* (`H2`: −)
  3. *Organizational Readiness* (`H3`: +)
  4. *Perceived Data Security / Sovereignty Benefit* (`H4`: +)
- **Mediating Variable:** *Technical Support Availability* (`H5`: mediates Organizational Readiness → Intention to Adopt)
- **Moderating Variable:** *Institutional Type* (`H6`: moderates Relative Cost Advantage → Intention to Adopt across Higher Education vs. Small Enterprises)
- **Dependent Variable:** *Intention to Adopt Open-Source Private Cloud Infrastructure*

> [!NOTE]
> The survey instrument (5-point Likert questionnaire in the paper's Appendix) and statistical tables in Section VI-B are **illustrative designs** prepared for future empirical survey validation (`N = 150–200` via SmartPLS/AMOS) and are not primary survey findings.

---

## Limitations & Future Scope

- **Single-Cluster Scope:** Findings reflect a three-node university laboratory cluster running Proxmox VE 8.x on 1 Gbps Ethernet with a single managed switch.
- **Storage Redundancy:** Initial HA tests used local storage (~35 s failover); subsequent Ceph testing used `size = 1` for capacity rather than `size = 3` fault tolerance.
- **Future Work:**
  - Transitioning `vmstore` to replicated `size = 3` Ceph storage with LACP-bonded redundant networking for zero-downtime live migration and production-grade HA.
  - Fielding the adoption questionnaire across 150–200 IT decision-makers in universities and SMEs for SEM validation of `H1–H6`.
  - Head-to-head benchmarking against OpenStack and Kubernetes on identical hardware, plus multi-year TCO tracking (power, depreciation, staff time).

---

## Repository Structure

```text
.
├── README.md                                          # Complete project writeup and architecture overview
├── docs/
│   ├── ceph-storage-setup.md                          # 3-node Ceph BlueStore OSD & vmstore RBD pool guide
│   └── operations-and-monitoring.md                   # Systemd backup units, Prometheus/Grafana monitoring & network notes
├── Private_Cloud_Infrastructure_Research_Paper.docx   # Full ESETBiz 4.0 research paper manuscript
├── Private_cloud_Infrastructure_Plagiarism_Report.pdf # Dupli Checker originality report (0% plagiarism / 100% unique)
└── .gitignore                                         # Excludes sensitive/raw credential notes and temp files
```
