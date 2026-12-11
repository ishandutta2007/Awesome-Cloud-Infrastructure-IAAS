# Awesome-Cloud-Infrastructure-IAAS

## Top Cloud Infrastructure (IaaS) Tools Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cloud Infrastructure (IaaS)

> 🌟 A curated directory of leading Cloud Infrastructure-as-a-Service (IaaS) providers, bare-metal & GPU cloud platforms, and open-source private cloud stacks (`OpenStack`, `CloudStack`, `Proxmox VE`, `OpenNebula`), microVM hypervisors (`Firecracker`, `QEMU`, `Cloud Hypervisor`), distributed storage (`Ceph`, `MinIO`), and IaC (`OpenTofu`) repositories.

---

## 📌 Overview

Modern **Cloud Infrastructure-as-a-Service (IaaS)** forms the foundational compute, storage, and software-defined networking layer of global computing—spanning **virtual machines & bare-metal servers**, **NVIDIA/AMD AI GPU clusters**, **block & S3-compatible object storage**, and **VPC/BGP virtual networking**.

This repository tracks the modern Cloud Infrastructure (IaaS) landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Public hyperscale and developer-first cloud infrastructure providers offering on-demand VMs, bare metal, GPUs, and managed storage (e.g., Microsoft Azure, Amazon Web Services, Google Cloud Platform, Oracle Cloud Infrastructure, Alibaba Cloud, IBM Cloud, Akamai Cloud / Linode, DigitalOcean, OVHcloud, Vultr).
- 🛠️ **Open-Source GitHub Projects**: Complete open-source private cloud platforms (`OpenStack`, `Apache CloudStack`, `Proxmox VE`, `OpenNebula`, `Harvester`, `Incus`), hypervisors & microVMs (`Firecracker`, `QEMU`, `KubeVirt`, `Cloud Hypervisor`), distributed storage (`Ceph`, `MinIO`, `Longhorn`), bare-metal provisioning (`MAAS`, `Tinkerbell`, `NetBox`), and Infrastructure-as-Code (`OpenTofu`).

---

## 📑 Table of Contents

- [💡 Core Cloud Infrastructure (IaaS) Concepts](#-core-cloud-infrastructure-iaas-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Infrastructure (IaaS) Concepts

| Concept / Layer | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **Hypervisors & MicroVM Isolation** | Type-1 Bare-Metal Hypervisors (`KVM`, `Xen`) & MicroVMs (`Firecracker`) | ⚡ Providing hardware-enforced multi-tenant virtualization with sub-second boot times and minimal memory overhead. |
| **Software-Defined Storage & Networking** | Distributed Block/Object (`Ceph`, `NVMe-oF`) & Overlay `VPC / VXLAN / BGP` | 🌐 Decoupling elastic block volumes, S3 buckets, and isolated virtual networks from physical server hardware. |
| **Bare-Metal Provisioning & IaC** | PXE/IPMI Automated Metal (`MAAS`, `Tinkerbell`) & Declarative HCL (`OpenTofu`) | 🛠️ Treating physical data-center racks and cloud instances as reproducible, version-controlled infrastructure. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud Infrastructure-as-a-Service (IaaS) market exceeds **$185 billion+** in 2026 and is projected to surpass **$420 billion by 2033** (**13.2%+ CAGR**), propelled by sovereign AI GPU clusters, hybrid-cloud repatriation, and multi-region resilience mandates. Hyperscale titans (**AWS**, **Microsoft Azure**, **Google Cloud**, **Oracle Cloud Infrastructure**, **Alibaba Cloud**, **IBM Cloud**) and developer-friendly cloud challengers (**DigitalOcean**, **Akamai Cloud / Linode**, **OVHcloud**, **Vultr**) lead public IaaS, while open-source infrastructure stacks (**OpenStack**, **Proxmox VE**, **Ceph**, **OpenTofu**, **Firecracker**, **KubeVirt**) power private clouds and sovereign data centers worldwide.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Infrastructure-as-a-Service (IaaS) providers across hyperscale and developer cloud segments. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Core IaaS Compute, Storage & Network | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Microsoft Azure](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Global enterprise cloud platform featuring Azure Virtual Machines, Confidential Computing, Azure Arc hybrid cloud, and AI supercomputing. | VMs (x86/Arm), Bare Metal, NVIDIA GPUs, Managed Disks/Blob Storage, Virtual Network (VNet) | **Pay-as-you-go** (B-series VMs from **~$3.80/month**; Spot discounts up to 90%; 1/3-yr Savings Plans) | **Permanent Free Tier**: **750 hrs/mo** B1s Linux/Windows VM (12 mos) + **55+ always-free services** + **$200 credit** |
| **[Amazon Web Services (AWS)](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 The world's broadest cloud IaaS provider powered by AWS Nitro hypervisors, custom Graviton Arm chips, EC2, S3, and VPC networking. | EC2 VMs, EC2 Bare Metal, Trainium/NVIDIA GPUs, EBS/S3/EFS, VPC, Direct Connect | **Pay-as-you-go** (`t4g.nano` from **~$3.07/month**; EC2 Spot up to 90% off; Savings Plans) | **Permanent Free Tier**: **750 hrs/mo** `t2.micro`/`t3.micro` EC2 + 30 GB EBS (12 mos) + **Always Free** tier |
| **[Google Cloud Platform (GCP)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ High-performance global IaaS built on Google's custom Borg/Jupiter fiber network, Compute Engine, custom Axion Arm CPUs, and TPUs. | Compute Engine VMs, Bare Metal Solution, Cloud TPUs & GPUs, Persistent Disk/GCS, Cloud VPC | **Pay-as-you-go** (`e2-micro` from **~$6.11/month**; per-second billing; Committed Use Discounts) | **Permanent Free Tier**: **1 non-preemptible `e2-micro` VM/month** free forever + **$300 in free credits** (90 days) |
| **[Oracle Cloud Infrastructure (OCI)](https://oracle.com)** | **~$400B+ Parent Market Cap** (NYSE: ORCL) | 🏛️ High-throughput, predictable-pricing enterprise IaaS renowned for bare-metal RDMA GPU clusters, Exadata Cloud, and low egress fees. | Flexible Ampere Arm & x86 VMs, Bare Metal, NVIDIA GPU Superclusters, Block/Object Storage, VCN | **Pay-as-you-go** (Ampere A1 Arm cores from **~$0.01/OCPU-hr**; first **10 TB/month** outbound egress free) | **Permanent Free Tier**: **4 Ampere Arm OCPUs + 24 GB RAM** + 2 AMD Micro VMs + 200 GB block storage **forever** |
| **[Alibaba Cloud](https://alibabacloud.com)** | **~$200B+ Parent Market Cap** (NYSE: BABA) | 🟠 Asia-Pacific's #1 cloud IaaS provider offering Elastic Compute Service (ECS), bare-metal Shenlong architecture, and global edge POPs. | ECS VMs, Bare Metal Instances, GPU Compute, OSS Object Storage, CEN Global Network | **Pay-as-you-go** (Entry burstable ECS instances from **~$3.50–$5.00/month**; subscription discounts) | **Permanent Free Tier**: Free trial credits up to **$300–$1,000** for new accounts + selected free-tier quotas |
| **[IBM Cloud](https://ibm.com)** | **~$200B+ Public Market Cap** (NYSE: IBM) | 🔵 Enterprise hybrid cloud and regulated-industry IaaS featuring VPC Virtual Servers, Bare Metal, Power Systems, and LinuxONE. | VPC VMs, Dedicated Bare Metal, PowerVS, IBM Cloud Object Storage, Hyper Protect Crypto | **Pay-as-you-go** (VPC VMs from **~$0.03–$0.05/hr**; hourly/monthly bare-metal servers) | **Permanent Free Tier**: **IBM Cloud Lite** always-free services + **$200 in free cloud credits** (30 days) |
| **[Akamai Connected Cloud (Linode)](https://linode.com)** | **~$13B–$15B+ Public Market Cap** (NASDAQ: AKAM; $900M acquisition) | ⚡ Developer-friendly cloud compute integrated directly with Akamai's planet-scale edge network across 25+ global core compute regions. | Shared/Dedicated CPU VMs, GPU instances, Block/Object Storage, LKE Kubernetes, Cloud Firewall | **$5/month** (Nanode 1 GB RAM, 1 vCPU, 25 GB NVMe SSD, **1 TB bundled outbound transfer**) | **No permanent free tier**; **$100 in free cloud credits** valid for 60 days for new accounts |
| **[DigitalOcean](https://digitalocean.com)** | **~$3B–$4B+ Public Market Cap** (NYSE: DOCN) | 🌊 Simple, predictable cloud infrastructure built for developers and startups featuring **Droplets**, Spaces S3 storage, and GPU Droplets. | Droplet VMs, NVIDIA H100/RTX GPU Droplets, Volumes Block Storage, Spaces S3, VPC, DOKS | **$4/month** (Basic Droplet: 512 MB RAM, 1 vCPU, 10 GB SSD, 500 GB transfer; $6/mo 1 GB RAM) | **No permanent free tier**; **$200 in free cloud credits** valid for 60 days for new users |
