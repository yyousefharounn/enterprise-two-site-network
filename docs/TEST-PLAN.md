# Test Plan

Run each test, take the screenshot, then mark the result. Screenshot files go in `images/screenshots/`.

| ID | Feature | Run on | Command or action | Expected result | Screenshot | Result |
|---|---|---|---|---|---|---|
| T01 | SSH enabled | HQ-Router | `show ip ssh` | SSH Enabled, version 2.0 | T01-ssh-enabled.png | [x] |
| T02 | SSH login from a PC | PC-IT-1 | `ssh -l admin 192.168.10.97` | Banner shown, password prompt, login works | T02-ssh-login.png | [x] |
| T03 | VLANs | HQ-SW1 | `show vlan brief` | VLANs 10,20,30,50 active, ports in the right VLAN | T03-vlans.png | [x] |
| T04 | Trunks | HQ-Core-SW | `show interfaces trunk` | Uplinks trunking | T04-trunks.png | [x] |
| T05 | EtherChannel | HQ-Core-SW | `show etherchannel summary` | Port-channel in use with ports (P) | T05-etherchannel.png | [x] |
| T06 | Root bridge | HQ-Core-SW | `show spanning-tree vlan 10` | This bridge is the root | T06-root-bridge.png | [x] |
| T07 | Port security | HQ-SW1 | `show port-security interface fa0/5` | Enabled, Secure-up, max 1 | T07-port-security.png | [x] |
| T08 | DHCP Snooping | Branch-SW | `show ip dhcp snooping` | Enabled, gig0/1 trusted | T08-snooping.png | [x] |
| T09 | SVIs | HQ-Core-SW | `show ip interface brief` | Vlan10,20,30,50 up up | T09-svi.png | [x] |
| T10 | Router-on-a-Stick | Branch-Router | `show ip interface brief` | Gig0/1.40 up up, 192.168.10.129 | T10-roas.png | [x] |
| T11 | OSPF neighbors | ISP-Router | `show ip ospf neighbor` | 1.1.1.1 and 3.3.3.3 in FULL state | T11-ospf-neighbors.png | [x] |
| T12 | OSPF routes | Branch-Router | `show ip route ospf` | O routes to HQ networks | T12-ospf-routes.png | [x] |
| T13 | DHCP at HQ | PC-Sales-1 | `ipconfig /all` | 192.168.10.x, gateway .1, DNS .162 | T13-dhcp-hq.png | [x] |
| T14 | DHCP relay at Branch | PC-Branch-1 | `ipconfig /all` | 192.168.10.13x, gateway .129 | T14-dhcp-branch.png | [x] |
| T15 | DNS | PC-Sales-1 | `nslookup www.company.local` | 192.168.10.163 | T15-dns.png | [x] |
| T16 | Web | PC-Branch-1 | Browser to `www.company.local` | Welcome page | T16-web.png | [x] |
| T17 | Mail both ways | PC-Sales-1 and PC-Branch-1 | Send and receive | Letters arrive in both directions | T17-mail.png | [x] |
| T18 | Wireless HQ | HQ laptop | `ipconfig` | Address in 192.168.10.96/27 | T18-wifi-hq.png | [x] |
| T19 | Wireless Branch | Branch laptop | `ipconfig` | Address in 192.168.10.128/27 | T19-wifi-branch.png | [x] |
| T20 | PAT | PC-Sales-1 then HQ-Router | `ping 8.8.8.8` then `show ip nat translations` | Replies, translations to 10.0.0.1 | T20-pat-hq.png | [x] |
| T21 | PAT Branch | PC-Branch-1 then Branch-Router | same | Translations to 10.0.0.6 | T21-pat-branch.png | [x] |
| T22 | ACL blocks Sales to Admin | PC-Sales-1 | `ping 192.168.10.70` | Fails | T22-acl-deny.png | [x] |
| T23 | ACL allows Sales to servers | PC-Sales-1 | `ping 192.168.10.162` | Replies | T23-acl-permit.png | [x] |
| T24 | ACL blocks Branch to Admin | PC-Branch-1 | `ping 192.168.10.70` | Fails | T24-acl-branch.png | [x] |
| T25 | ACL counters | HQ-Core-SW | `show access-lists` | Matches counted on deny lines | T25-acl-counters.png | [x] |
| T26 | Path to HQ servers | PC-Branch-1 | `tracert 192.168.10.162` | Hops via the gateway, ISP and HQ routers | T26-traceroute.png | [x] |
| T27 | Simulation mode | PC-Branch-1 | Simulation mode, ping or HTTP to the web server | Packet path and OSI layers visible | T27-simulation.png | [x] |
