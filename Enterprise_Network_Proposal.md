
# Enterprise Network Infrastructure Proposal

## Executive Summary

Our current network infrastructure is limited in capability and scalability. It was originally built for basic connectivity, similar to a large home network. As our company grows — and with plans to integrate high-performance computing and AI server infrastructure — it is critical that we transition to an enterprise-grade network capable of handling large data throughput, secure multi-user access, and long-term scalability.

This proposal outlines a modernized network foundation built around UniFi enterprise hardware, including a high-performance gateway, PoE switch stack, and structured cabling. The network is designed for:

- Enterprise-grade reliability and uptime  
- Full scalability for future AI infrastructure  
- Secure VLAN segmentation and remote access  
- Centralized network management through UniFi OS

---

## Core System Overview

The new network will be based around the UniFi Dream Machine Pro Max (UDM Pro Max), which will serve as the central controller, router, and firewall. All network devices — including access points, cameras, and door access — will be managed through UniFi’s intuitive, centralized interface.

A high-capacity PoE switch (USW-Pro-Max-48-PoE) will provide power and connectivity to all devices across the building, while allowing for seamless scaling as new systems (AI servers, Protect cameras, UniFi Access, etc.) are added.

---
## 🔷 Why UniFi?

UniFi by Ubiquiti offers a powerful and cost-effective enterprise networking solution that is ideal for our growing operational needs. Choosing UniFi ensures that we get:

### ✅ Unified Ecosystem
All UniFi hardware — including gateways, switches, access points, door access control, cameras, and remote management tools — operates within a **single, cohesive platform**. This means streamlined setup, consistent firmware management, and centralized monitoring, all from one intuitive dashboard.

### ✅ Enterprise-Grade Performance at a Competitive Price
UniFi delivers **enterprise-level performance** (multi-gigabit switching, high-density WiFi, advanced Layer 3 routing, PoE++ support, and robust VLAN management) — at **significantly lower cost** than traditional enterprise vendors like Cisco or Meraki, without recurring licensing fees.

### ✅ Scalable and Modular
The UniFi ecosystem is highly modular, allowing us to **start with essential components** and expand as our needs grow. Whether we’re adding new wireless zones, security cameras, or expanding into AI-powered servers and NAS systems, UniFi supports it all under one roof.

### ✅ Remote Management and Alerting
With UniFi's cloud capabilities and UniFi Gateway/Console integration, we can **remotely manage** the network, perform firmware updates, configure VLANs or VPNs, and receive real-time alerts for security events or hardware issues — **no on-site presence required**.

### ✅ Professional Design and Brand Confidence
UniFi hardware is known for its **clean, minimal design** that looks at home in both office and industrial environments. The brand has earned widespread industry adoption across corporate offices, hotels, schools, and commercial facilities — making it a **trusted standard** for modern networks.

---

By choosing UniFi, we’re not just buying individual pieces of hardware — we’re investing in a **future-ready, reliable, and scalable network foundation** that supports everything from WiFi to security, from remote access to AI workloads.


## 🔐 Cloud Gateway: UniFi Dream Machine Pro Max

**Model:** [UDM-Pro-Max](https://store.ui.com/us/en/category/cloud-gateways-large-scale/products/udm-pro-max?s=us&l=en)  
**Price:** $599.00

**Features:**
- Next-gen security gateway and enterprise network controller
- Integrated UniFi Network, Protect, Access, and Talk applications
- Dual WAN for failover or load balancing
- 10Gbps SFP+ and 2.5GbE WAN support
- Rack-mountable with touchscreen LCD panel
- 128 GB integrated SSD for UniFi OS data

<p align="center">
  <img src="images/UDM_Pro_Max.png" alt="Network Topology" width="800" />
</p>

<p align="center">
  <img src="images/UDM_Pro_Max_Topography.png" alt="Network Topology"  width="800" />
</p>

---

## 🧠 High-End PoE Switch Infrastructure

Deploying a **high-performance PoE switch** is essential in large-scale, multi-use buildings like ours — especially as our network evolves to support security systems, remote access, high-bandwidth applications, and smart automation. With an expanding digital footprint and increasing power demands from connected devices, an entry-level or unmanaged switch would quickly become a bottleneck.

Here’s why an enterprise-grade PoE switch is critical for this deployment:

---

### 🔌 Powering a Growing PoE Ecosystem

The building already integrates or plans to add:
- Multiple **UniFi Access Door Panels**
- **IP Surveillance Cameras** (PoE-powered)
- **Wireless Access Points**
- **Touchscreens or PoE Wall Panels**
- **AI-capable servers or edge devices** (which may include PoE-powered inference nodes)

A switch like the **Pro Max 48 PoE** or **Pro 48 PoE** provides:
- **High Total PoE Budgets** (600–720W)
- **Support for PoE++ (up to 60W–64W per port)** — ideal for door locks, PTZ cameras, or PoE-powered displays
- **Mixed port layouts (1G, 2.5G, and 10G uplinks)** for future-proofed scalability

---

### 🏢 Scalability for a Large Building Footprint

In a large facility, uplink speed and routing table capacity are critical to maintaining seamless communication. These enterprise switches offer:
- **176–224 Gbps switching capacity** ensuring minimal latency and reliable performance across multiple floors or departments  
- **MAC and L3 Table Sizes (16K–32K MAC / 12K ARP & routes)** capable of managing hundreds of connected devices and multiple VLANs  
- Modular design allowing traffic segmentation and **secure isolation** between zones such as server rooms, access control, and guest Wi-Fi networks

---

### 📡 Wi-Fi & Edge Compute Integration

Access points and future edge-AI systems demand bandwidth and reliability that consumer hardware cannot deliver.  
These switches provide:
- **Multi-gig (2.5GbE) ports** to prevent uplink bottlenecks on high-throughput APs  
- **10G SFP+ uplinks** for fiber backbone connections between network racks or datacenters  
- **Non-blocking throughput and deep packet buffers**, ensuring consistent performance under load  

This infrastructure integrates seamlessly with the **UniFi Dream Machine Pro Max**, **Enterprise Gateway**, and **AI/ML servers**, ensuring every subsystem communicates efficiently under a unified management environment.

---

### 🔒 Security, Monitoring & Smart Building Features

High-end PoE switches add critical monitoring and protection capabilities:
- **Etherlighting™** for at-a-glance port diagnostics and troubleshooting  
- **Advanced per-port PoE controls** via the UniFi Controller for power budgeting and failover  
- **Centralized event logging** and alerting for link loss, overcurrent, or device failure  
- Support for **network segmentation** and **access control systems** without needing additional power injectors or adapters  

These features greatly reduce downtime and simplify maintenance across all networked systems.

---

### 🧱 Designed for Future Load & Expansion

This investment is about **long-term scalability and readiness**.  
Our future roadmap includes:
- Full-scale **server rack deployment** (NAS storage, virtualization, AI inference nodes)  
- Expanded **wireless coverage** and user density  
- Additional **secure access zones and automation endpoints**  
- Integration of **AV systems, smart sensors, and IoT controllers**

A high-end PoE switch forms the backbone for all of these — enabling a **stable, scalable, and redundant core network** that will support our infrastructure for years without costly retrofits or hardware bottlenecks.

## 🔌 Network Switch Options

### Recommended Option: Pro Max 48 PoE
**Model:** [USW-Pro-Max-48-PoE (720W)](https://store.ui.com/us/en/category/all-switching/products/usw-pro-max-48-poe)  
**Price:** $1,299.00

### Alternative Option 1: Pro 48 PoE
**Model:** [USW-Pro-48-PoE (600W)](https://store.ui.com/us/en/category/all-switching/products/usw-pro-48-poe)  
**Price:** $1,099.00

### Alternative Option 2: Pro Max 24 PoE
**Model:** [USW-Pro-Max-24-PoE (400W)](https://store.ui.com/us/en/category/all-switching/products/usw-pro-max-24-poe)  
**Price:** $799.00

## 📊 UniFi Switch Comparison

| **Feature**                        | **Pro Max 48 PoE** ($1,299) | **Pro 48 PoE** ($1,099) | **Pro Max 24 PoE** ($799) | **Pro Max 24** ($449) |
|-----------------------------------|-----------------------------|--------------------------|-----------------------------|------------------------|
| **Dimensions (mm)**               | 442.4 x 400 x 44            | 442 x 400 x 44           | 442 x 325 x 44              | 442 x 325 x 44         |
| **Dimensions (inches)**           | 17.4 x 15.7 x 1.7           | 17.4 x 15.7 x 1.7        | 17.4 x 12.8 x 1.7           | 17.4 x 12.8 x 1.7      |
| **1 GbE RJ45 Ports**              | 32 (24 PoE+ / 8 PoE++)      | 48 (40 PoE+ / 8 PoE++)   | 16 (8 PoE+ / 8 PoE++)       | 16                     |
| **2.5 GbE RJ45 Ports**            | 16 (8 PoE+ / 8 PoE++)       | —                        | 8 (All PoE++)               | 8                      |
| **10G SFP+ Ports**                | 4                           | 4                        | 2                           | 2                      |
| **Max PoE Output**                | Up to PoE++                 | Up to PoE++              | Up to PoE++                 | —                      |
| **Total PoE Availability**        | 720W                        | 600W                     | 400W                        | —                      |
| **Etherlighting™**                | ✅                          | ❌                       | ✅                          | ✅                     |

---

## ⚙️ Performance

| **Feature**                        | **Pro Max 48 PoE** | **Pro 48 PoE** | **Pro Max 24 PoE** | **Pro Max 24** |
|-----------------------------------|--------------------|----------------|---------------------|----------------|
| Switching Capacity                | 224 Gbps           | 176 Gbps       | 112 Gbps            | 112 Gbps       |
| Non-Blocking Throughput           | 112 Gbps           | 88 Gbps        | 56 Gbps             | 56 Gbps        |
| Forwarding Rate                   | 167 Mpps           | 131 Mpps       | 83 Mpps             | 83 Mpps        |
| MAC Address Table Size            | 32,000             | 16,000         | 16,000              | 16,000         |
| ARP Entries (L3 Table)            | 12,000             | 4,000          | 6,000               | 6,000          |
| IPv4 Routes (L3 Table)            | 12,000             | 1,000          | —                   | —              |
| Packet Buffer Size                | 2 MB               | 4 MB           | 1.5 MB              | —              |

---

## 🔌 Hardware

| **Feature**                        | **Pro Max 48 PoE** | **Pro 48 PoE** | **Pro Max 24 PoE** | **Pro Max 24** |
|-----------------------------------|--------------------|----------------|---------------------|----------------|
| PoE+ Ports                         | 32                 | 40             | 8                   | —              |
| PoE++ Ports                        | 16                 | 8              | 16                  | —              |
| PoE Wattage (per port)            | 15.4W / 32W / 64W  | 15.4W / 32W / 64W | 15.4W / 32W / 64W | —              |
| Max Power Consumption             | 100W (Excl. PoE) / 820W (Incl.) | 60W / 660W | 50W / 450W           | 50W            |
| Power Supply                      | AC/DC internal 870W | AC/DC internal 660W | AC/DC internal 550W | AC/DC internal 60W |
| Heat Dissipation (Excl. PoE)      | 341.2 BTU/hr       | 204.72 BTU/hr  | 119 BTU/hr           | 170.6 BTU/hr    |
| Weight (w/o / w brackets)         | 6.2 / 6.3 kg (13.7 / 13.9 lb) | 6.2 / 6.3 kg | 5.1 / 5.2 kg         | 4.2 / 4.3 kg   |
| ESD Protection                    | ±16kV Air / ±12kV Contact | ±16kV / ±12kV | —                     | ±16kV / ±12kV  |


---


<p align="center">
  <img src="images/network-topology.png" alt="Network Topology" />
</p>
<!-- ![Network Diagram](images/network-topology.png) -->

This diagram illustrates the layout of the core UniFi network infrastructure, including the Dream Machine Pro Max, Pro Max 48 PoE switch, access points, IP cameras, and the AI server.

---

## 🛰️ Wireless Network Infrastructure — Access Points Overview

### Why We Need Enterprise-Grade Access Points

A reliable and high-performance wireless network is no longer a luxury — it’s a necessity. As our company continues to expand, both in physical footprint and in digital capabilities, the demand for fast, secure, and seamless Wi-Fi connectivity has grown exponentially.

Whether it's employees accessing cloud-based resources, visitors connecting to guest Wi-Fi, or wireless equipment like laptops, tablets, printers, CNC control units, and IoT devices needing uninterrupted access — our network must be able to support high-density, high-bandwidth wireless connections without degradation in speed or stability.

### Limitations of Our Current Setup

Our current wireless infrastructure is basic and insufficient for our evolving needs. It resembles a home-grade solution, lacking the scalability, coverage, and security segmentation required for a professional, multi-user, multi-device environment. Dead zones, bandwidth bottlenecks, and poor roaming performance are all indicators of an outdated Wi-Fi foundation.

This creates friction across departments:
- Engineers experience lag or disconnections during cloud syncs or remote collaboration.
- Support staff struggle with unreliable Wi-Fi calls and device handoffs.
- Future AI servers and NAS units will generate even more internal network traffic — some of which must travel wirelessly.

### Strategic Goals of the New Wireless Deployment

To solve these issues and future-proof our connectivity, we plan to deploy a series of enterprise-grade UniFi Access Points (APs) throughout the building. These APs will form a unified wireless mesh that delivers:

- 🔄 **Seamless handoff** between APs as devices roam the building
- 📶 **Strong coverage** in all tenant spaces, conference rooms, workshops, and common areas
- 🔐 **Network segmentation** (VLAN support) for admin, employee, guest, and IoT networks
- 🚀 **High bandwidth** for dozens — or even hundreds — of simultaneous client devices
- ⚙️ **Centralized management** via the UniFi Controller for monitoring and fine-tuned control

This wireless backbone is a critical pillar of the broader network infrastructure, enabling fast, secure, and consistent wireless access — all built on scalable hardware that integrates seamlessly with the rest of the UniFi ecosystem.

### UniFi Access Point Max Data Rate & Capability Comparison

| Feature / Spec        | **U6+**                              | **U6 Pro**                           | **U7 Pro**                              | **U7 Pro Max**                          |
|-----------------------|--------------------------------------|--------------------------------------|------------------------------------------|------------------------------------------|
| **Price (MSRP)**      | $129.00                              | $159.00                              | $189.00                                  | $279.00                                  |
| **WiFi Standard**     | WiFi 6                               | WiFi 6                               | WiFi 7                                   | WiFi 7                                   |
| **6 GHz Band**        | —                                    | —                                    | 5.8 Gbps (BW320)                         | 5.8 Gbps (BW320)                         |
| **5 GHz Band**        | 2.4 Gbps (BW160)                     | 4.8 Gbps (BW160)                     | 4.3 Gbps (BW240)                         | 8.6 Gbps (BW240)                         |
| **2.4 GHz Band**      | 573.5 Mbps (BW40)                    | 573.5 Mbps (BW40)                    | 688 Mbps (BW40)                          | 688 Mbps (BW40)                          |
| **Total Max Rate**    | ~3.0 Gbps                            | ~5.4 Gbps                            | ~10.8 Gbps                               | ~15.1 Gbps                               |
| **Ethernet Uplink**   | 1 Gbps                               | 1 Gbps                               | 2.5 Gbps                                 | 2.5 Gbps                                 |
| **Power Method(s)**   | 802.3af PoE, 44–57V DC               | 802.3at PoE+, 44–57V DC              | 802.3at PoE+, 44–57V DC                  | 802.3at PoE+, 44–57V DC                  |
| **Max Power Draw**    | 9W                                   | 13W                                  | 21W                                      | 25W                                      |
| **Coverage Area**     | Up to 1,200 ft²                      | Up to 1,500 ft²                      | Up to 1,600 ft²                          | Up to 1,600 ft²                          |
| **Max Client Count**  | 300+                                 | 300+                                 | 600+                                     | 600+                                     |
| **PoE Standard**      | 802.3af                              | 802.3at                              | 802.3at                                  | 802.3at                                  |

---

## 📡 Recommended Option: UniFi Access Points (U6 Pro or U7 Pro)

To ensure reliable, high-speed wireless coverage across the entire facility, we recommend deploying a total of **5 UniFi access points**. This will support:

- Full coverage of a **large commercial building**
- Seamless roaming across multiple zones (offices, lab, production floor, etc.)
- Reliable connectivity for **door access systems, surveillance cameras, mobile devices, laptops**, and other WiFi-connected equipment
- Scalable infrastructure ready for future upgrades, including **NAS and AI-powered servers**

---

### ✅ **Two Viable Options for Access Points**

Both the **U6 Pro** and the **U7 Pro** access points offer exceptional performance and enterprise-grade reliability. Either model will sufficiently cover the facility and support a high client density.

| Model     | Summary |
|-----------|---------|
| **U6 Pro** | A high-performance WiFi 6 access point delivering up to 4.8 Gbps on the 5 GHz band. Ideal for dense deployments, budget-conscious projects, and reliable day-to-day performance. |
| **U7 Pro** | A future-ready WiFi 7 access point with tri-band support, including the 6 GHz band. Offers increased bandwidth, lower latency, and improved spectrum efficiency for next-gen applications. Ideal for projects looking to **future-proof** their wireless infrastructure. |

---

### 💡 Recommended Deployment

Regardless of the model chosen, we recommend installing **5 total access points** to ensure optimal signal strength, coverage overlap, and roaming reliability.

| Location                  | Recommended AP |
|---------------------------|----------------|
| Entrance Area (Main Floor)  | U6 Pro or U7 Pro |
| Kydex/Laser Room | U6 Pro or U7 Pro |
| Dry Goods Area           | U6 Pro or U7 Pro |
| Electronics Room     | U6 Pro or U7 Pro |
| Weld Shop    | U6 Pro or U7 Pro |

This approach ensures strong WiFi performance across all major operational zones and accommodates future growth in bandwidth demand.

---

## 💰 Rough Cost Estimate

Here’s a preliminary budget based on currently selected core hardware plus additional devices for door access, cameras, and structured cabling. Final pricing may vary based on quantities, model variants, shipping, tax, and installation/labor.

| Category                         | Qty | Unit Price (USD) | Subtotal (USD)         |
|----------------------------------|-----|-------------------|--------------------------|
| Gateway: UniFi Dream Machine Pro Max | 1   | $599           | $599                   |
| Switch: USW‑Pro‑Max‑48‑PoE (720W)   | 1   | $1,299         | $1,299                 |
| Access Points (either U6 Pro or U7 Pro) | 5   | ~$180 each*     | ~$900                 |
| Door Access Hub: UniFi UA‑Hub        | 4   | ~$200 each      | ~$800                 |
| Security Cameras: UniFi 4K PoE model | 4   | ~$379 each      | ~$1,516               |
| Structured Cabling: Cat6A/6E Box + Patch Panel + Jacks | 1 lot | ~$400        | ~$400                 |
| **Estimated Total**                  |     |                | **≈ $5,514**          |

\*Assumes ~$180 per AP (mid‑range model). If you choose U7 Pro (or higher), unit cost may increase.

---

### 📊 Notes & Assumptions
- The AP unit price is an estimate; actual model will determine final cost (e.g., U6 Pro vs U7 Pro).  
- Cameras: used ~$379 each for 4K PoE models from UniFi.  [oai_citation:0‡Ubiquiti Store](https://store.ui.com/us/en/products/uvc-g5-pro?utm_source=chatgpt.com)  
- Door Access Hub: assumed ~$200 each for standard UA‑Hub model.  [oai_citation:1‡C3Aero LLC](https://c3aero.com/products/ua-hub?srsltid=AfmBOopdfqcbte9tAginNCsGScoqR6b8c7KHrSDXbbQBYAE6Xwu7h34P&utm_source=chatgpt.com)  
- Structured cabling covers bulk Cat6A/6E, patch panels, jacks, and labour/cable management (labour not separately listed).  
- Does **not** include rack enclosure, UPS, server hardware (AI/NAS), switches beyond core, wireless point mounts, labor, configuration/setup costs.  
- Pricing excludes taxes, shipping, and any optional premium models/accessories.

---

### ✅ Budget Recommendation
To be safe, budgeting in the range of **$6,000‑$7,000** for this phase would provide headroom for:
- Slightly higher model cost (if opting for U7 Pro APs)  
- Additional wiring or mounting accessories  
- Contingency for installation labour or minor expansion (extra camera/door access)  

You can then treat the **AI/NAS server phase** as a separate build‑out and factor that into the next budget phase.

---

Would you like me to produce a **detailed budget worksheet** (Google Sheets style) with line‑item pricing, optional upgrades, and installation labour estimates that you can embed in your proposal?

*More sections (cloud key, Protect cameras, door access, cabling, etc.) can be added as needed.*
