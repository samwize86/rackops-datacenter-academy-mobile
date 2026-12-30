# RackOps: Data Center Academy — Mobile Portrait Edition

A mobile-first portrait edition of **RackOps: Data Center Academy** — an interactive, ticketing-based **Data Center Technician (Levels 1–4)** and **Intro to Network Engineering (Level 5)** training simulator featuring **50 realistic troubleshooting tickets** across a **12U HomeLab (`LAB-01`)** and a **42U Tier-III Commercial Production Rack (`DC-ROW04-CAB12`)**.

This repository is a dedicated mobile edition created alongside [`samwize86/rackops-datacenter-academy`](https://github.com/samwize86/rackops-datacenter-academy) and [`samwize86/rackops-datacenter-academy-compact`](https://github.com/samwize86/rackops-datacenter-academy-compact) without overwriting either project.

## Play Live
Open the live GitHub Pages deployment directly on your phone (or desktop):
https://samwize86.github.io/rackops-datacenter-academy-mobile/

## What's New in the Mobile Portrait Edition
- **Zero-Horizontal-Scroll Portrait Rack:** Replaces the wide 600–910px desktop SVG rack with a native vertical stack of tactile hardware chassis cards framed by EIA-310 steel U-rails, wrapping thumb-sized RJ45/SFP+/QSFP28/FC/PSU ports, 4-column/6-column hot-swap drive bays, and front LCD/thermal readouts that fit cleanly down to 360px phone screens.
- **Interactive Portrait Visual Wiring & Panduit Raceway:** Live DOM-anchored SVG cables plug directly into each port socket. Messy/undressed wires visibly droop diagonally across the hardware faceplates; tapping them with the **Velcro Cable Dresser** snaps them neatly into the right-side slotted **Panduit vertical duct** with visible Velcro cinch straps, and tapping with the **TIA-606 Cable Labeler** stamps crisp white wrap-around tags right onto the cables (with an optional 1-tap expandable `Wires List` tray above the rack).
- **Side-by-Side Rear A/B PDU Cards:** Commercial 42U Rear Hot Aisle renders Blue PDU-A and Red PDU-B side-by-side with live `B1`/`B2` amperage gauges and 2×3 tappable outlet grids—no horizontal panning required.
- **Sticky Current-Step SOP Bar:** Always keeps the active ticket ID, SLA timer, current step, and one-tap **Close Ticket** action pinned right above the rack while leaving full vertical room for hardware interaction.
- **5-Slot Native Bottom Thumb Dock:** Ergonomic one-hand navigation for **Ticket**, **Tools**, **Parts**, **Inspect**, and quick **ESD** ground toggle, backed by mobile bottom sheets for all drawers, diagnostic instruments, and the CLI Console.
- **Portrait Motherboard Service Workbench:** Rebuilt internal server workbench with a 3×2 spinning fan grid, removable translucent air shroud overlay over DIMM Bank A/B grids, CPU/CR2032 CMOS row, and full-width PCIe Gen5 riser strip.
- **Isolated Save Storage:** Uses separate `localStorage` keys (`rackops_dc_academy_mobile_v1` and `rackops_mobile_theme`) so progress and theme preferences stay independent from the desktop and compact editions.

## Core Simulator Highlights
- **50 Playable Tickets (10 per level, L1–L5):** Copper wiremap diagnostics, racking, airflow blanking, hot-swap drives/PSUs/UPS batteries, motherboard servicing, fiber optics, A/B PDU balancing, SAN multipath failover, and L5 network engineering CLI labs.
- **26-Entry Field Manual:** Built-in component reference explaining what each device, cable, optic, and tool does along with real-world specs and field tips.
- **Free Sandbox Lab:** Practice racking, cabling, rear A/B power, Thermal IR, motherboard servicing, and CLI commands without timers.

See [GDD.md](GDD.md) for the complete 50-ticket Studio Game Design Document.
