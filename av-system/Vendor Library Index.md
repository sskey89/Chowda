# AV System — Vendor Documentation Index

This is the master index of all vendor documentation libraries available for Copilot troubleshooting.

## Registered Libraries

### Q-SYS (QSC)
- **Products covered:** Core 110f, Core 510i, Core 5200, CX-Q/CXD-Q amplifiers, SPA-Q amplifiers, TSC touch screens, IO-8 Flex, DCIO, NV-Series video, NC-Series cameras, Q-SYS Designer software
- **Articles:** 654 reference articles
- **Topics:** Hardware, Networking/Dante, Lua Scripting, Conferencing/AEC, Designer/Components, Security/Admin, Video/Reflect/vCore, APIs/Redundancy, Troubleshooting
- **Training:** https://training.qsc.com/qsys.php
- **Documentation version:** OfflineHelp v9.13.1-LTS

### Netgear GS510TPP
- **Products covered:** GS510TPP 8-Port Gigabit PoE+ Smart Switch (190W), 2x SFP ports
- **Articles:** 14 reference articles
- **Topics:** Setup, System Config (PoE/SNMP/LLDP/DHCP), Switching (VLANs/LAG/STP/IGMP), Routing, QoS, Security/ACLs, Monitoring, Troubleshooting
- **Default IP:** 192.168.0.239
- **Default credentials:** admin / password
- **Documentation version:** December 2024 (202-12816-01)

---

## Cross-Vendor Quick Reference

### When Q-SYS + Netgear are in the same system:

| Q-SYS Setting | Netgear Setting That Must Match |
|---------------|-------------------------------|
| PTPv2 Domain 0 | Switch must pass PTP multicast (224.0.1.129) |
| QoS Preset: Q-LAN (DSCP 46) | QoS enabled, DSCP 46 → highest priority queue |
| Dante multicast audio | IGMP snooping enabled on the VLAN |
| Core NIC at 1 Gbps | Switch port auto-negotiate or forced Gigabit |
| Dante latency setting | Network receive buffer accounts for switch latency |
| PoE devices (TSC, IO, cameras) | PoE budget check: GS510TPP max 190W total |

### Common Conflict Points
- **IGMP snooping:** Q-SYS requires it ON for Dante multicast. GS510TPP has it off by default — must enable per VLAN.
- **QoS/DSCP:** Q-SYS marks Dante audio at DSCP 46. GS510TPP must have DiffServ or CoS configured to honor DSCP markings.
- **PoE budget:** GS510TPP provides 190W total. A Core 110f draws ~40W, TSC-70 draws ~25W, cameras draw ~13W each. Add them up before connecting.
- **STP:** Spanning Tree can temporarily block ports during topology changes, causing Dante audio drops. Consider configuring edge/portfast on endpoint ports.
- **VLAN tagging:** Q-SYS devices expect to be on specific VLANs. GS510TPP PVID and membership must match the design.

---

*Update this index each time a new vendor library is added to SharePoint.*
