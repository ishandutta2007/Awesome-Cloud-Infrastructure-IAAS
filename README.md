# Awesome-Cloud-Infrastructure-IAAS

## Top Cloud Infrastructure (IaaS) Tools Ecosystem

<div align="center">

<img src="assets/banner.svg" alt="Awesome Cloud Infrastructure (IaaS) Banner" width="100%" />

<br/><br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Infrastructure-IAAS?style=social)](https://github.com/ishandutta2007/Awesome-Cloud-Infrastructure-IAAS/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Infrastructure-IAAS?style=social)](https://github.com/ishandutta2007/Awesome-Cloud-Infrastructure-IAAS/network/members)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Project | GitHub_Stars | Category | Description |
|:---|:---|:---|:---|
| **[MinIO](https://github.com/minio/minio)** | [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers) | 🗄️ Object Storage | High-performance, S3-compatible distributed object storage built for AI/ML and cloud-native workloads. |
| **[OpenTofu](https://github.com/opentofu/opentofu)** | [![GitHub_Stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers) | 🛠️ Infrastructure as Code | Open-source, community-driven Infrastructure-as-Code (IaC) tool forked from Terraform, managed by the Linux Foundation. |
| **[Firecracker](https://github.com/firecracker-microvm/firecracker)** | [![GitHub_Stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers) | ⚡ MicroVM Hypervisor | Secure, fast microVMs for serverless computing and multi-tenant container workloads, powering AWS Lambda and Fargate. |
| **[NetBox](https://github.com/netbox-community/netbox)** | [![GitHub_Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers) | 🌐 DCIM & IPAM | The premier open-source source of truth for network automation, IP address management (IPAM), and data-center infrastructure. |
| **[Ceph](https://github.com/ceph/ceph)** | [![GitHub_Stars](https://img.shields.io/github/stars/ceph/ceph?style=social&color=white)](https://github.com/ceph/ceph/stargazers) | 💾 Distributed Storage | Unified, self-healing distributed object, block, and file storage system designed for exabyte-scale cloud infrastructure. |
| **[QEMU](https://github.com/qemu/qemu)** | [![GitHub_Stars](https://img.shields.io/github/stars/qemu/qemu?style=social&color=white)](https://github.com/qemu/qemu/stargazers) | 🖥️ Hypervisor / Emulator | Generic and open-source machine emulator and virtualizer powering KVM-based cloud virtualization stacks. |
| **[KubeVirt](https://github.com/kubevirt/kubevirt)** | [![GitHub_Stars](https://img.shields.io/github/stars/kubevirt/kubevirt?style=social&color=white)](https://github.com/kubevirt/kubevirt/stargazers) | ☸️ VM-on-Kubernetes | Virtual Machine Management add-on for Kubernetes, enabling VMs and containers to run side-by-side. |
| **[Longhorn](https://github.com/longhorn/longhorn)** | [![GitHub_Stars](https://img.shields.io/github/stars/longhorn/longhorn?style=social&color=white)](https://github.com/longhorn/longhorn/stargazers) | 📦 Block Storage | Cloud-native distributed block storage for Kubernetes built with microservices and NVMe-oF support. |
| **[Harvester](https://github.com/harvester/harvester)** | [![GitHub_Stars](https://img.shields.io/github/stars/harvester/harvester?style=social&color=white)](https://github.com/harvester/harvester/stargazers) | 🚜 Hyperconverged IaaS | Open-source hyperconverged infrastructure (HCI) solution built on Kubernetes, KubeVirt, and Longhorn. |
| **[Cloud Hypervisor](https://github.com/cloud-hypervisor/cloud-hypervisor)** | [![GitHub_Stars](https://img.shields.io/github/stars/cloud-hypervisor/cloud-hypervisor?style=social&color=white)](https://github.com/cloud-hypervisor/cloud-hypervisor/stargazers) | ⚡ VMM | Open-source Virtual Machine Monitor (VMM) written in Rust that runs on top of KVM and MSHV. |
| **[Incus](https://github.com/lxc/incus)** | [![GitHub_Stars](https://img.shields.io/github/stars/lxc/incus?style=social&color=white)](https://github.com/lxc/incus/stargazers) | 📦 System Containers & VMs | Modern, secure, and powerful system container and virtual machine manager forked from LXD. |
| **[MAAS](https://github.com/canonical/maas)** | [![GitHub_Stars](https://img.shields.io/github/stars/canonical/maas?style=social&color=white)](https://github.com/canonical/maas/stargazers) | 🔧 Bare-Metal Provisioning | Metal as a Service: turns physical servers into an elastic bare-metal cloud with automated PXE/IPMI provisioning. |
| **[OpenStack](https://github.com/openstack/openstack)** | [![GitHub_Stars](https://img.shields.io/github/stars/openstack/openstack?style=social&color=white)](https://github.com/openstack/openstack/stargazers) | ☁️ Private Cloud Stack | The industry-standard open-source cloud operating system controlling large pools of compute, storage, and networking. |
| **[Apache CloudStack](https://github.com/apache/cloudstack)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/cloudstack?style=social&color=white)](https://github.com/apache/cloudstack/stargazers) | ☁️ IaaS Orchestration | Turnkey open-source IaaS cloud computing software for creating, managing, and deploying infrastructure cloud services. |
| **[Tinkerbell](https://github.com/tinkerbell/tink)** | [![GitHub_Stars](https://img.shields.io/github/stars/tinkerbell/tink?style=social&color=white)](https://github.com/tinkerbell/tink/stargazers) | 🛠️ Bare-Metal Provisioning | CNCF cloud-native bare-metal provisioning engine for automating physical server lifecycles. |
| **[OpenNebula](https://github.com/OpenNebula/one)** | [![GitHub_Stars](https://img.shields.io/github/stars/OpenNebula/one?style=social&color=white)](https://github.com/OpenNebula/one/stargazers) | ☁️ Edge & Private Cloud | Open-source cloud & edge computing platform to build and manage enterprise clouds and virtualized data centers. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Infrastructure-IAAS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Infrastructure-IAAS&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome-Cloud-Infrastructure-IAAS**! If you find this repository helpful, please consider:
- ⭐ **Starring** the repository on GitHub
- 🍴 **Forking** and contributing new IaaS tools or updates
- 📢 **Sharing** it with your team and the cloud infrastructure community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## 🤝 How to Contribute

Contributions are always welcome! Please feel free to submit a Pull Request or open an Issue to suggest new IaaS providers, open-source hypervisors, storage engines, or pricing updates.

---

## ⚖️ Disclaimer

Pricing, free-tier quotas, and market valuations are subject to change by their respective providers. Always verify current terms on the official vendor websites.
