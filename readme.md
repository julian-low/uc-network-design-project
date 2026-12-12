## Enterprise Three-Tier Campus Network Architecture (CAN) & Security Hardening Design Project
**Institution:** University of Canberra (Master of Information Technology & Systems)  
**Simulation & Artifacts:** Cisco Packet Tracer (`.pkt`) Topology Diagram, Technical Report

### Overview
Designed, implemented, and validated a fault-tolerant, three-tier Cisco Validated Design (CVD) Campus Area Network across **14 network devices** (2 WAN Edge routers, 2 Core Layer 3 switches, 6 Distribution Layer 3 switches, and 6 Access switches) spanning three campus buildings (Admin, IT/Server Room, and Academic).

### Key Technical Implementation
* **Hierarchical Architecture & High Availability:** Engineered a modular Core/Distribution/Access topology using Layer 3 Switched Virtual Interfaces (SVIs), Single-Area OSPFv2 with `point-to-point` fast-convergence tuning, Equal-Cost Multi-Path (ECMP) load balancing, and lateral distribution cross-links. Aligned Hot Standby Router Protocol (HSRP) active gateways with Rapid PVST+ (RSTP) Root Bridges per VLAN to eliminate Layer 2/Layer 3 traffic tromboning.
* **Segmentation & Core Services:** Structured contiguous RFC1918 VLSM subnetting (`10.10.0.0/16`) with 50%–195% host growth buffers across 11 VLANs (Departmental, Staff/Student Wi-Fi, Out-of-Band Management, Native VLAN 100, and Blackhole VLAN 99), supported by centralized DHCP relay (`ip helper-address`), internal DNS, NTP synchronization, and centralized Syslog logging.
* **Defense-in-Depth Security:** Hardened edge ports via Port Security (`maximum 1`, sticky MACs, `shutdown` violation), BPDU Guard, and unused port isolation in Blackhole VLAN 99; enforced SSHv2 management restricted by VTY `RESTRICT-SSH` ACLs, alongside perimeter Extended ACLs (anti-spoofing and established TCP inspection) and stateful PAT/NAT overload.
* **Verification & Troubleshooting:** Validated end-to-end inter-building routing, DNS resolution, and external HTTP/FTP cloud connectivity, and resolved four injected failure scenarios: HSRP/STP path asymmetry, missing DHCP relay agents, top-down Extended ACL rule ordering conflicts, and rogue MAC port-security violations.

If you want to jump straight into the Packet Tracer file, here are the credentials and access details:

| Access Domain / Service | Target Device / Interface | Username / Parameter | Password / Secret |
| :--- | :--- | :--- | :--- |
| **Console Line Access** | All Routers & Switches | `admin` | `cisco` |
| **SSH v2 Remote Management** | All Routers & Switches | `admin` | `cisco` |
| **Privileged EXEC Mode** | All Routers & Switches | N/A | `class` |
| **Cloud FTP Service** | Cloud-FTP-SRV (198.51.100.20) | `anelabs` | `cisco` |
| **Campus Wireless Networks (ALL Wi-Fi)** | All LWAPs / WLC SSIDs | N/A | `Cisco123` |
| **External Web Services** | Cloud-Web-SRV (198.51.100.10) | URL: `www.ane-labs.net` | Public Access |
