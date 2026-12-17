# Enterprise Two-Site Network (HQ + Branch + ISP) | Cisco Packet Tracer

A complete, fully configured enterprise network lab built in Cisco Packet Tracer. A company headquarters with two floors and a branch office are connected through an ISP. The project covers VLANs, trunking, EtherChannel, Spanning Tree, inter-VLAN routing, OSPF, DHCP relay, DNS, web and mail services, wireless, NAT/PAT, ACLs and secure management with SSH.

Built as a Computer Networks 1 college project, aligned with CCNA topics.

## Topology
<img width="1917" height="1020" alt="Enterprise-Network" src="https://github.com/user-attachments/assets/2b364381-fdd9-420a-a5fd-2a6195938b88" />

## Highlights

- VLSM subnetting of `192.168.10.0/24` into 5 VLAN subnets plus 3 point-to-point WAN links
- 5 VLANs with 802.1Q trunking across 3 HQ switches and 1 Branch switch
- Inter-VLAN routing two ways: SVIs on a Layer 3 switch (HQ) and Router-on-a-Stick (Branch)
- OSPF (Area 0) across HQ-Router, ISP-Router, Branch-Router and the Layer 3 core switch
- Central DHCP server at HQ serving the Branch through `ip helper-address` (DHCP relay)
- DNS, HTTP and Mail (SMTP/POP3) servers
- Wireless access points with WPA2-PSK at both sites
- PAT (NAT overload) for internet access
- Extended ACLs to isolate departments
- Hardening: SSH v2 only, port security, banner, encrypted passwords

## Addressing Plan

| Site / Department | VLAN | Hosts | Network | Mask | Gateway |
|---|---|---|---|---|---|
| HQ Sales | 10 | 50 | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 |
| HQ Admin | 20 | 25 | 192.168.10.64/27 | 255.255.255.224 | 192.168.10.65 |
| HQ IT and Wireless | 30 | 25 | 192.168.10.96/27 | 255.255.255.224 | 192.168.10.97 |
| Branch Employees | 40 | 25 | 192.168.10.128/27 | 255.255.255.224 | 192.168.10.129 |
| HQ Servers | 50 | 6 | 192.168.10.160/29 | 255.255.255.248 | 192.168.10.161 |
| WAN HQ to ISP | none | 2 | 10.0.0.0/30 | 255.255.255.252 | HQ .1, ISP .2 |
| WAN ISP to Branch | none | 2 | 10.0.0.4/30 | 255.255.255.252 | ISP .5, Branch .6 |
| HQ-Router to HQ-Core-SW | none | 2 | 10.0.0.8/30 | 255.255.255.252 | Router .9, Core .10 |

Static server addresses (VLAN 50): DHCP-DNS-Server `192.168.10.162`, Web-Server `192.168.10.163`, Mail-Server `192.168.10.164`.

## Devices

| Device | Model | Role |
|---|---|---|
| HQ-Router | 2911 | HQ edge router, NAT, OSPF |
| ISP-Router | 2911 | Simulated ISP, fake internet `8.8.8.8` on Loopback0 |
| Branch-Router | 2911 | Branch gateway (Router-on-a-Stick), NAT, OSPF |
| HQ-Core-SW | 3560-24PS | Layer 3 core, SVIs, OSPF, ACLs, root bridge |
| HQ-SW1 / HQ-SW2 | 2960-24TT | HQ access switches (floor 1 and floor 2) |
| Branch-SW | 2960-24TT | Branch access switch |
| HQ-AP / Branch-AP | AccessPoint-PT | Wi-Fi (HQ-WiFi, Branch-WiFi) |
| 3 servers | Server-PT | DHCP and DNS, Web, Mail |

### Device names in the Packet Tracer file

The documentation uses descriptive names. Inside the `.pkt` file some devices still show Packet Tracer's default display names (their CLI hostnames match the documentation).

| Documentation name | Display name in Packet Tracer |
|---|---|
| DHCP-DNS-Server | Server1 |
| Web-Server | Server2 |
| Mail-Server | Server3 |
| PC-Sales-1 / PC-Admin-1 | PC0 / PC1 |
| PC-Sales-2 / PC-IT-1 | PC2 / PC3 |
| PC-Branch-1 / PC-Branch-2 | PC4 / PC5 |
| HQ laptop / Branch laptop | Laptop0 / Laptop1 |
| ISP-Router | Router3 |

## Technologies Used

| Topic | Where it is used |
|---|---|
| VLANs and 802.1Q trunking | All switches |
| EtherChannel (LACP) | HQ-Core-SW to HQ-SW1 (Port-channel 1) and HQ-SW2 (Port-channel 2) |
| Rapid PVST+ | HQ-Core-SW is the root bridge |
| SVI inter-VLAN routing | HQ-Core-SW |
| Router-on-a-Stick | Branch-Router `Gig0/1.40` |
| OSPF Area 0 | Routers and core switch |
| DHCP and DHCP relay | Server at HQ, `ip helper-address` on gateways |
| DNS, HTTP, SMTP/POP3 | Servers in VLAN 50 |
| NAT overload (PAT) | HQ-Router and Branch-Router |
| Extended ACLs | HQ-Core-SW |
| Port security | Access ports on all access switches |
| SSH v2, banner, password encryption | All devices |
| DHCP Snooping | Branch-SW (see Known Limitations) |

## Repository Structure

```
.
|-- README.md
|-- project/
|   `-- Enterprise-Network.pkt
|-- configs/
|   |-- HQ-Router.txt
|   |-- ISP-Router.txt
|   |-- Branch-Router.txt
|   |-- HQ-Core-SW.txt
|   |-- HQ-SW1.txt
|   |-- HQ-SW2.txt
|   `-- Branch-SW.txt
|-- docs/
|   |-- Project-Documentation.pdf
|   |-- TEST-PLAN.md
|   `-- TROUBLESHOOTING.md
`-- images/
    `-- screenshots/
```

## How to Use

1. Install Cisco Packet Tracer (version used: 9.0.1).
2. Open `project/Enterprise-Network.pkt`.
3. Lab login for all network devices: user `admin`, password `Admin@123`, enable secret `Cisco@123`. These are lab-only credentials.
4. SSH example from a PC command prompt: `ssh -l admin 192.168.10.1`.
5. Follow `docs/TEST-PLAN.md` to verify every feature.

## Verification

Every feature has a test with a command and an expected result in [docs/TEST-PLAN.md](docs/TEST-PLAN.md), with screenshot evidence in `images/screenshots/`.

## Screenshots

A selection of the evidence. All 27 tests with screenshots are in [docs/TEST-PLAN.md](docs/TEST-PLAN.md), and the full set is in `images/screenshots/`.

**DHCP pools on the central server (used by HQ and, through relay, by the Branch)**

![DHCP pools](images/screenshots/DHCP-Pools.png)

**DNS records**

![DNS records](images/screenshots/DNS-Records.png)

**Mail server users**

![Mail users](images/screenshots/Email-Users.png)

**Web server page**

![Web page](images/screenshots/HTTP%20Page.png)

**OSPF neighbors on the ISP router (T11)**

![OSPF neighbors](images/screenshots/T11-ospf-neighbors.png)

**ACL hit counters on the core switch (T25)**

![ACL counters](images/screenshots/T25-acl-counters.png)

**Simulation mode packet path (T27)**

![Simulation mode](images/screenshots/T27-simulation.png)

## Challenges and Troubleshooting

Real problems found and fixed during the build (missing sub-interface, DHCP blocked by snooping, DNS service off, mail domain rejected) are written up in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Known Limitations

- DHCP Snooping is enabled on Branch-SW only. On HQ-SW1 and HQ-SW2 it blocked legitimate DHCP replies in Packet Tracer, so it was disabled there. In a real network it would stay on with the uplinks trusted.
- Packet Tracer ISP has no real internet. A loopback `8.8.8.8` on ISP-Router simulates it.
- ACLs are stateless. `WAN-IN` on the core starts with `permit icmp any 192.168.10.64 0.0.0.31 echo-reply`, so Admin can ping the Branch and get replies, while the Branch and Sales still cannot reach Admin.
- NAT uses named ACLs (`NAT-HQ`, `NAT-BR`) that exclude HQ to Branch traffic, so only internet traffic is translated. Without this exclusion, the DHCP relay replies to the Branch were broken.
- Mail uses the domain `company.com` because the Packet Tracer mail client rejected `company.local`. Web uses `www.company.local`.

## Author

Youssef Ahmed Abdulaziz Haroun

Computer and Communications Engineering, Mansoura National University

[LinkedIn](https://linkedin.com/in/yossef-haroun) | [GitHub](https://github.com/yyousefharounn)
