# RackOps: Data Center Academy — Studio Game Design Document (GDD)

> **Studio Role:** Veteran Game Development Team (Game Director, Lead Systems Designer, Principal Data Center SME, Technical Artist, Educational Designer)  
> **Genre:** Interactive Rack-Operations Hardware Simulation & Technical Training RPG  
> **Curriculum Scope:** **50 Unique Playable Tickets** (10 per level × 5 career tiers: Data Center Tech I–IV + Intro to Network Engineering) + Free Lab Sandbox + 26-Entry Field Manual  
> **Target Audience:** Aspiring Entry-Level Data Center Technicians (DCO/DCT), IT Support Pros, CompTIA Server+/Network+ Learners, and Career-Switchers  
> **Playable Web Build:** Built alongside this GDD in [rackops_datacenter_sim.html](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/a5ed2be4-7c64-4453-9c13-432779e3a7e3/rackops_datacenter_sim.html)

---

## 1. High-Concept Vision & Design Pillars

**Elevator Pitch:**  
*RackOps: Data Center Academy* puts players inside the boots of a newly hired Data Center Technician. Starting in a 12U Homelab training cabinet (`LAB-01`) and graduating into a live 42U Tier-III commercial production rack (`DC-ROW04-CAB12`), players diagnose, install, cable, calibrate, and repair authentic enterprise hardware through a realistic **ITSM Ticketing System**—progressing through **50 hands-on incident tickets** from Level 1 physical fundamentals all the way to Level 5 Introductory Network Engineering.

### Core Design Pillars
1. **Authentic Hardware & Real Standards:** Every chassis, port, LED pattern, transceiver, cable jacket, and diagnostic tool mirrors real data center equipment (Dell PowerEdge R750, HPE ProLiant DL380, Arista 7050SX3, Cisco Nexus 93180YC, Juniper MX204, APC Smart-UPS & AP8959 Switched PDUs, Corning LC-LC OM4/OS2 fiber, ANSI/TIA-606 labeling, ASHRAE TC 9.9 thermal envelopes, NEC 80% breaker derating).
2. **Tactile Cause-and-Effect Gameplay:** Zero multiple-choice quizzes. Players clip on an ESD wrist strap, trace Open/Short/Split-Pair copper defects on a Fluke wiremap tester, inspect 400x fiber ferrules for dust, relieve `<30mm` macro-bends, snap on 5dB optical attenuators, mount cage nuts & sliding rails, hot-swap NVMe/SAS/SATA drives, UPS battery cartridges, and 1400W Platinum PSUs, open server lids to replace DDR5 ECC DIMMs, CR2032 CMOS cells, hot-swap fans, and PCIe Gen5 risers, balance live A/B PDU loads, and configure VLANs, STP, LACP, OSPF, ACLs, DHCP Relay, Jumbo MTU, and eBGP in an interactive switch/router CLI.
3. **Ticketing-Driven Operations Loop:** Mirrors real hyperscale & colocation workflows—search and filter a 50-ticket priority queue (P1–P3) with live per-level completion tracking (`0/10` per tier), inspect physical and telemetry symptoms, execute SOP-compliant repairs, validate via instruments/CLI, and review Root Cause Analysis (RCA).
4. **Learn-by-Doing Reference System:** All **26 devices, cables, spares, and diagnostic tools** include an instant Field Manual card explaining **what it is**, **what it does**, **capabilities/specs**, and **real-world field tips**—eliminating jargon walls for entry-level learners.

---

## 2. Core Gameplay Loop

```mermaid
flowchart LR
    A["50-Ticket Queue (L1-L5 Search & Filter)"] --> B["Triage & Physical Inspection"]
    B --> C["Safety Prep (ESD / Host & Path Verify)"]
    C --> D["Diagnostics (Fluke / OPM / Thermal IR / CLI)"]
    D --> E["Hands-On Fix (Install / Swap / Cable / Config)"]
    E --> F["Validation & Telemetry Sign-Off"]
    F --> G["Close Ticket + RCA Debrief & Career XP"]
    G --> A
```

### Assist / Realism Difficulty Modes
- **Apprentice (Guided SOP):** Interactive step checklist highlights required verification criteria, unlocks contextual coaching tips, and displays context-aware CLI command chips.
- **Field Tech (Standard):** Authentic ticket symptoms + SOP objectives; senior-tech hints available on request with minor score adjustment.
- **Senior On-Call (Pro):** Live SLA pressure, zero automated hints, raw keyboard-only CLI entry, and strict ESD & maintenance safety scoring.

---

## 3. Environments & Main Projects

| Project | Rack Footprint | Operational Focus | Key Real-World Hardware |
| :--- | :--- | :--- | :--- |
| **Project A: HomeLab (`LAB-01`)** | 12U Enclosed Cabinet (Front & Rear) | L1–L2 Foundations, copper diagnostics, racking, UPS battery & power, NAS & compute basics | 24-Port Cat6A Patch Panel, Cisco Catalyst 1000-24P Switch, 1U Brush Manager, Edge Firewall (Netgate 1U), Synology 2U RS1221+ NAS (6-bay), Dell PowerEdge R740, APC Smart-UPS 1500VA RM |
| **Project B: Commercial Production Rack (`DC-ROW04-CAB12`)** | 42U Tier-III Cabinet (Cold Aisle Front, Hot Aisle Rear, Dedicated Panduit Vertical Cable Channels, Zero-U A/B PDUs) | L1–L5 Enterprise break-fix, fiber optics, A/B power balancing, thermal containment, OOB serial recovery, L2/L3 CLI engineering | Corning 1U LC Fiber Panel, Arista 7050SX3-48YC8 (Leaf A), Cisco Nexus 93180YC-FX3 (Leaf B), Cisco 9200L + Opengear OOB Console, Juniper MX204 Core Router, 4U 12-Bay SAN JBOD Array, Dell PowerEdge R750 & HPE DL380 Gen11 Nodes, Dual APC AP8959 Switched PDUs (Blue Feed A / Red Feed B) |

---

## 4. Five-Tier Career Progression & 50-Ticket Curriculum Matrix

> **Career XP Rank Milestones:** Apprentice Tech (`0 XP`) → Level 1 Tech (`600 XP`) → Level 2 Tech (`2,400 XP`) → Level 3 Tech (`5,000 XP`) → Level 4 Senior Tech (`8,200 XP`) → Level 5 Junior Network Engineer (`12,000 XP`).

### Level 1 — Data Center Tech I: Entry-Level Foundations (10 Tickets)
*Real-world expectations: Physical layer safety, ESD hygiene, visual LED audits, Fluke copper testing, structured cabling, TIA-606 labeling, blanking panels, and basic racking.*

| ID | Priority | Rack | Scenario & Core Learning Objective |
| :--- | :---: | :--- | :--- |
| **TKT-101** | P3 | `LAB-01` | **NAS Link Down — Copper Open Pair (Pin 3/6):** Fluke open-pair detection, Cat6A replacement, Velcro dressing & TIA-606 labeling. |
| **TKT-102** | P2 | `LAB-01` | **Install 1U Edge Firewall & UPS Power:** ESD prep, M6 cage nuts in U4, front-to-back racking, Rear UPS C13 wiring, LAN patching. |
| **TKT-103** | P2 | `LAB-01` | **Homelab Thermal Spike & Structured Cable Overhaul:** Thermal IR exhaust inspection, 2U blanking panel seal, front Velcro cable dressing. |
| **TKT-104** | P2 | `LAB-01` | **Crushed Patch Cord — Short Circuit on Pair 1-2 (`LAB-ESX-01`):** Detect door-pinched Pair 1-2 short on Fluke, replace & dress clear of cabinet doors. |
| **TKT-105** | P2 | `LAB-01` | **Split-Pair Crosstalk — Miswired T568A/B Uplink (`ISP-ONT-01`):** Diagnose hand-crimped split pair (NEXT failure), replace with factory T568B Cat6A. |
| **TKT-106** | P3 | `LAB-01` | **Rear UPS Power Audit & Redundant PSU Wiring:** Restore `LAB-ESX-01` PSU 2 to UPS Outlet 3, dress & TIA-606 label all rear power cords. |
| **TKT-107** | P3 | `LAB-01` | **Physical Audit & Full TIA-606 Compliance Cleanup:** Seal open U4 airflow gap, dress all front patch cords into vertical channels, label every run. |
| **TKT-108** | P3 | `LAB-01` | **Patch Panel Cross-Connect Turn-Up & Fluke Qualification:** Patch `PP-LAB-01` Port 1 → `SW-LAB-01` Gi0/1, certify PASS with Fluke, dress & label. |
| **TKT-109** | P2 | `42U DC` | **First Commercial Shift: Cold-Aisle Audit & Fiber Hygiene:** Scan 42U rack with Thermal IR, install 2U blanking panel at U21–22, dress/label OM4 fiber. |
| **TKT-110** | P3 | `42U DC` | **Out-of-Band (OOB) Yellow Cable Standard & iDRAC Patching:** Enforce ANSI Yellow OOB Cat6A standard from `SRV-PROD-03` iDRAC9 → `OOB-MGMT-01`, Fluke verify. |

### Level 2 — Data Center Tech II: Hardware Break-Fix & Optics (10 Tickets)
*Real-world expectations: Hot-swap drive/PSU/UPS servicing, safe powered-off motherboard repairs (DIMMs, CMOS, PCIe risers), and fiber optic cleaning/bend calibration.*

| ID | Priority | Rack | Scenario & Core Learning Objective |
| :--- | :---: | :--- | :--- |
| **TKT-201** | P1 | `42U DC` | **Degraded RAID Array — Failed NVMe Drive Hot-Swap:** ESD prep, locate Amber LED on `SRV-PROD-01` Bay 3, live hot-swap spare NVMe. |
| **TKT-202** | P1 | `42U DC` | **Uncorrectable ECC RAM Error (`DIMM_A3`):** Power off `SRV-DB-01` on Motherboard Workbench, ESD, remove air shroud, swap `DIMM_A3`, POST verify. |
| **TKT-203** | P2 | `42U DC` | **10G SFP+ Flapping — 400x Fiber Scope & One-Click Cleaning:** Measure `-18.4 dBm` loss on OPM, clean contaminated LC ferrule & SFP+ bulkhead (`-3.1 dBm`). |
| **TKT-204** | P1 | `LAB-01` | **Synology NAS Degraded RAID-6 — Failed Bay 5 SATA Replacement:** Hot-swap failed Bay 5 caddy on `NAS-HOME-01` without disturbing healthy bays. |
| **TKT-205** | P2 | `LAB-01` | **APC Smart-UPS 1500VA Battery Cartridge Replacement:** Swap swollen/failed RBC battery cartridge live while UPS stays on utility pass-through. |
| **TKT-206** | P1 | `42U DC` | **Failed Redundant PSU Module Hot-Swap (`SRV-PROD-01` PSU 2):** Unplug Red C13 cord, pull dead PSU 2 live (PSU 1 stays online), seat 1400W Platinum spare & re-cord. |
| **TKT-207** | P1 | `42U DC` | **4U SAN Storage Array — Dual-Bay Predictive Drive Failure (Bays 4 & 9):** Replace two predictive-failure drives (`B4` & `B9`) before RAID-6 double-fault loss. |
| **TKT-208** | P3 | `42U DC` | **Server CMOS Battery (CR2032) Failure & BIOS Clock Drift:** Power off `SRV-PROD-01`, remove shroud, replace dead `0.4V` CR2032 lithium cell with fresh `3.0V` cell. |
| **TKT-209** | P2 | `42U DC` | **Unseated PCIe Gen5 Network Riser Card (`SRV-PROD-02`):** Power off safely, lift shroud, reseat unseated PCIe Gen5 x16 riser cage until latches lock, POST verify. |
| **TKT-210** | P2 | `42U DC` | **Macro-Bend Fiber Loss on `LEAF-B` OM4 Uplink (`-16.2 dBm`):** Diagnose `<30mm` tight kink in OPM, relieve bend radius & Velcro-dress fiber (`-2.9 dBm` PASS). |

### Level 3 — Data Center Tech III: Enterprise Integration, Power & Thermal Calibration (10 Tickets)
*Real-world expectations: Full A/B redundant server turn-ups, NEC 80% PDU load engineering, multi-fan thermal recovery, switch PSU/MLAG swaps, and optical attenuation.*

| ID | Priority | Rack | Scenario & Core Learning Objective |
| :--- | :---: | :--- | :--- |
| **TKT-301** | P2 | `42U DC` | **Commission `SRV-PROD-03` with Full A/B Redundancy:** ReadyRails + Dell R750 install, Blue/Red A/B PDU power, dual-homed Leaf A/B DACs, Yellow iDRAC OOB. |
| **TKT-302** | P1 | `42U DC` | **PDU-A Bank 2 Overload Calibration (>80% NEC Limit):** Live-move miswired PSU 2 cords from overloaded `17.2A` PDU-A Bank 2 to Red PDU-B Bank 2 (`8.6A` balanced). |
| **TKT-303** | P2 | `42U DC` | **Hot Aisle Containment Breach & Fan Module 4 Hot-Swap:** Spot U21–22 bypass plume on Thermal IR, install blanking panel, hot-swap `SRV-PROD-02` FAN 4 live. |
| **TKT-304** | P1 | `42U DC` | **Multi-Fan N+2 Thermal Emergency (`SRV-DB-01` Fans 2 & 5):** Confirm `91°C` bloom on Thermal IR, hot-swap BOTH dead FAN 2 & FAN 5 while server stays powered ON. |
| **TKT-305** | P2 | `42U DC` | **Dual-Channel Memory Failure (`SRV-PROD-01` DIMM B2 & B4):** Full maintenance power-off, ESD, swap paired DDR5 ECC RDIMMs (`B2` & `B4`), re-shroud & verify POST. |
| **TKT-306** | P1 | `42U DC` | **Top-of-Rack Switch Redundant PSU Failure (`LEAF-A` PSU-B):** Unplug Red cord, hot-swap dead ToR switch PSU-B live without dropping 48 server ports, reconnect PDU-B. |
| **TKT-307** | P1 | `42U DC` | **MLAG Peer-Link Twinax DAC Failure (`LEAF-A` ↔ `LEAF-B`):** ESD prep, pull faulted MLAG DAC, install fresh SFP28 Twinax DAC, Velcro-dress & TIA-606 label. |
| **TKT-308** | P2 | `42U DC` | **Reverse Power-Feed Audit (`CORE-RTR-01` Single-Fed on PDU-B):** Eliminate single-feed outage risk by hot-moving `CORE-RTR-01` PSU-A from PDU-B to Blue PDU-A. |
| **TKT-309** | P2 | `42U DC` | **Optical Receiver Overload (`+2.4 dBm`) — 5dB Attenuator Calibration:** Detect 80km ZR laser saturating short 100G OS2 patch, install 5dB inline LC attenuator (`-2.6 dBm`). |
| **TKT-310** | P2 | `42U DC` | **Full Cabinet Handover Audit (Thermal + Labeling + Power):** Multi-zone QA sign-off: U21–22 blanking panel, dress/label both OM4 trunks, wire missing `SRV-PROD-02` PSU 2. |

### Level 4 — Data Center Tech IV: Senior Escalation & Multi-Layer RCA (10 Tickets)
*Real-world expectations: Out-of-band console recovery, wavelength & polarity troubleshooting, storage multipath controller swaps, Linux software RAID, duplex isolation, and P1 command.*

| ID | Priority | Rack | Scenario & Core Learning Objective |
| :--- | :---: | :--- | :--- |
| **TKT-401** | P1 | `42U DC` | **P1 DB Node Unreachable — OOB Console & Optic Mismatch:** Diagnose `10G-LR` vs. OM4 fiber mismatch via `ethtool eth0`, swap to `10G-SR`, `ip link set eth0 up` & ping. |
| **TKT-402** | P1 | `42U DC` | **SAN Dual-Path SAS Failure & Live Controller B Replacement:** Verify Path A Active via `multipath -ll`, unplug unseated SAS-B, swap Controller B live, re-lock SFF-8644. |
| **TKT-403** | P2 | `42U DC` | **100G QSFP28 Core-to-Leaf Uplink & Polarity Calibration:** Seat `100G-LR4` optics on both ends, patch OS2 fiber, clean & flip LC polarity clip (`-40` → `-2.4 dBm`), verify CLI DOM. |
| **TKT-404** | P1 | `42U DC` | **Hung Kernel Panic — OOB IPMI Hard Power Cycle & Fan Triage:** Read `ipmitool sel list` to spot FAN 3 thermal halt, replace FAN 3 first, then `ipmitool chassis power cycle` & ping. |
| **TKT-405** | P1 | `42U DC` | **Linux Software RAID Degraded Recovery (`mdadm` + Bay 6 Swap):** Audit `mdadm --detail /dev/md0`, hot-swap Bay 6 NVMe, manually re-add `/dev/nvme5n1` via `mdadm --add`. |
| **TKT-406** | P1 | `42U DC` | **Dual-Failure Escalation: Failed PSU 1 + Dirty 10G Fiber:** Resolve simultaneous Rear PSU 1 replacement on `SRV-DB-01` AND Front OM4 fiber cleaning on `LEAF-A` Eth49. |
| **TKT-407** | P2 | `42U DC` | **Speed/Duplex Mismatch & Layer 1 vs. Layer 2 Isolation:** Spot `100Mb/s Half-Duplex` late collisions via `show interfaces Ethernet10`, apply `speed auto` + `duplex full`. |
| **TKT-408** | P3 | `42U DC` | **Zero-Downtime Cross-Connect Trace via LLDP Neighbor Discovery:** Map live unlabeled production fibers using `show lldp neighbors` without unplugging, then apply TIA-606 labels. |
| **TKT-409** | P1 | `42U DC` | **SAN Controller A Failure & Asymmetric Path Recovery:** Confirm Path B owns 100% I/O via `multipath -ll`, swap primary Controller A live, re-lock SAS-A & confirm Active/Active. |
| **TKT-410** | P1 | `42U DC` | **Senior L4 Capstone: Cascading Thermal + PDU Overload Crisis:** Live P1 incident command—seal U21–22 leak, hot-swap `SRV-PROD-02` FAN 1 (`90°C`), and rebalance `17.2A` PDU-A overload without rebooting. |

### Level 5 — Intro to Network Engineering: Layer 2 & Layer 3 CLI Mastery (10 Tickets)
*Real-world expectations: Transitioning from physical infrastructure into logical switching, loop/STP architecture, IPv4 routing, dynamic protocols (OSPF & eBGP), ACL security, DHCP relay, and MTU tuning.*

| ID | Priority | Rack | Scenario & Core Learning Objective |
| :--- | :---: | :--- | :--- |
| **TKT-501** | P2 | `42U DC` | **802.1Q VLAN Tagging & Uplink Trunk Mismatch:** Assign `Ethernet12` to `access vlan 20`, add VLAN 20 to `Ethernet49` trunk, verify `ping 10.40.20.1`. |
| **TKT-502** | P1 | `42U DC` | **Switching Loop Storm & LACP Port-Channel Suspension:** Align `Po10` to `channel-group 10 mode active`, enable `bpduguard`, clear `err-disabled` on `Eth10`, confirm `SU`. |
| **TKT-503** | P1 | `42U DC` | **eBGP Peering Stuck in `Active` & Prefix Outage:** Fix `et-0/0/1` `/29`→`/30` mask, correct ISP `remote-as 65100`, advertise `198.51.100.0/24`, verify BGP `Established`. |
| **TKT-504** | P2 | `42U DC` | **802.1Q Native VLAN Mismatch (`LEAF-A` Trunk Eth49):** Diagnose CDP/LLDP native VLAN mismatch (`99` vs. `1`), align `switchport trunk native vlan 1`. |
| **TKT-505** | P2 | `42U DC` | **Spanning Tree Root Bridge Hijack Remediation (VLAN 20):** Preempt rogue edge switch (`32768`) by setting deterministic core priority `spanning-tree vlan 20 priority 4096`. |
| **TKT-506** | P1 | `42U DC` | **Missing Static Default Route & Outbound Internet Blackhole:** Audit `show ip route`, install `ip route 0.0.0.0/0 203.0.113.2`, verify `ping 8.8.8.8`. |
| **TKT-507** | P1 | `42U DC` | **OSPF Adjacency Stuck in `INIT` — Backbone Area Mismatch:** Detect Area 10 vs. Area 0 mismatch, move `10.40.0.0/24` to `area 0` under `router ospf 1`, verify `FULL/DR`. |
| **TKT-508** | P1 | `42U DC` | **Layer 3 ACL Blocking Production HTTPS (TCP Port 443):** Audit `EDGE_IN` via `show access-lists`, remove `no 10` deny, add `permit tcp any host 198.51.100.10 eq 443`, verify HTTP 200. |
| **TKT-509** | P2 | `42U DC` | **DHCP Relay (`ip helper-address`) Missing on VLAN 20 SVI:** Configure `ip helper-address 10.40.10.50` on `interface Vlan20` so PXE broadcasts relay across L3, verify DHCP ACK. |
| **TKT-510** | P2 | `42U DC` | **Level 5 Capstone: Jumbo Frame MTU 9000 Storage Mismatch:** Diagnose DF-bit fragmentation drop (`ping 10.40.30.10 size 8972 df-bit`), enable `mtu 9000` on BOTH `Eth12` & `Eth49`. |

---

## 5. Mechanics, Visual & Audio Direction

### Visual Fidelity & Realism
- **Hardware Faceplate Rendering:** Layered SVG metalwork using brushed anodized aluminum gradients, recessed honeycomb ventilation grilles, EIA-310 U-number markings, tactile drive latch levers, brass RJ45 contacts, metallic SFP+/QSFP28 cages, interactive rear hot-swap PSU bays, APC UPS front battery bezel indicators, and realistic status LEDs (steady green, async activity blink, amber predictive fault, crimson critical fault).
- **Physical Cable Engine:** Smooth Bezier patch curves routed cleanly into dedicated left/right Panduit vertical cable channels, proper ANSI/TIA color coding (Blue Cat6A, Yellow OOB, Aqua OM4, Yellow OS2, Black DAC, Blue/Red A/B Power, Charcoal Mini-SAS HD), and wrap-around TIA-606 labels.
- **Specialized Sub-Views:**
  - **Front Cold Aisle / Rear Hot Aisle 180° Flip** with live A/B Zero-U Switched PDU Bank 1 & Bank 2 amperage telemetry
  - **Thermal IR Camera Overlay** (visualizing ASHRAE cold-aisle intake vs. hot exhaust bypass plumes)
  - **Internal Motherboard Workbench** (Dual-CPU Xeon heatsinks, 8 keyed DDR5 ECC DIMM slots, interactive `CR2032` CMOS battery socket, clickable PCIe Gen5 riser cage, removable polycarbonate air shroud, 6 animated hot-swap fan bays)
  - **Handheld Test Instruments** (Fluke 8-pin wiremap supporting Open, Short & Split-Pair faults; 400x Fiber Inspection Scope & digital Optical Power Meter supporting dust cleaning, `<30mm` macro-bend relief, LC duplex polarity flip, and 5dB inline optical attenuation)
  - **Multi-Host Stateful CLI Console** (`SRV-DB-01` Linux/IPMI/mdadm, `SRV-PROD-01` SAN Multipath, Arista `LEAF-A` EOS, Juniper/Cisco-style `CORE-RTR-01`)

### Procedural Sound Design (Web Audio API)
Zero external asset dependencies—pure synthesized tactile audio (mutable):
- Metallic drive latch click & server rail slide
- Crisp mechanical One-Click Fiber Cleaner snap
- Fluke diagnostic chime (pass dual-tone vs. fault low buzz)
- RJ45 / SFP+ / PSU positive detent click
- Ticket resolution confirmation chord

---

## 6. Scoring, Metrics & Educational Assessment

Every closed ticket evaluates four authentic real-world operational KPIs:
1. **Root Cause Accuracy (40%):** All physical/logical fault states verified green without unnecessary collateral changes.
2. **Safety & ESD Compliance (20%):** ESD strap grounded prior to touching sensitive boards/drives/optics/PSUs; powered-off maintenance SOP respected for non-hot-swap parts (DIMMs, CMOS, PCIe risers).
3. **Craftsmanship & Standards (20%):** Proper cable color-coding (including Yellow OOB & Blue/Red A/B power), horizontal/vertical Velcro dressing, TIA-606 labeling, blanking panels, and NEC 80% A/B power diversity.
4. **Operational Efficiency (20%):** SLA timeliness and minimal hint reliance.
