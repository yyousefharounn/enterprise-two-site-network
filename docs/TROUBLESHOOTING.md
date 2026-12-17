# Troubleshooting Log

Problems found while building the network, how each was isolated, and how it was fixed.

## 1. Branch PCs could not reach their gateway

- **Symptom:** Branch PCs with a static IP could not ping `192.168.10.129`.
- **Investigation:** `show ip interface brief` on Branch-Router showed no `GigabitEthernet0/1.40`.
- **Root cause:** The sub-interface commands were entered as one multi-line block, and the CLI dropped part of it before the sub-interface was created, so the later lines never applied.
- **Fix:** Typed the commands line by line, checking the prompt changed to `(config-subif)#`, then added `encapsulation dot1Q 40`, the IP address and `ip helper-address`.
- **Lesson:** When entering many lines at once, verify with `show ip interface brief` and `show running-config` right after.

## 2. DHCP requests failed on the HQ access switches

- **Symptom:** All PCs behind HQ-SW1 and HQ-SW2 got `DHCP request failed`, while static IPs could ping the gateway and server.
- **Investigation:** Because static IPs worked, the path was fine. Turning DHCP Snooping off on HQ-SW1 made DHCP work.
- **Root cause:** DHCP Snooping dropped the server replies. Trust was set on the Port-channel, but Packet Tracer still treated the uplink as untrusted, even after trusting the physical member ports.
- **Fix:** Disabled DHCP Snooping on HQ-SW1 and HQ-SW2. Snooping remains enabled on Branch-SW with its uplink trusted.
- **Lesson:** Split the problem: test the path with a static IP first, then test the service. In production, snooping stays on with uplinks trusted.

## 3. DNS lookups timed out

- **Symptom:** `nslookup` timed out, then returned a non-existent domain error.
- **Root cause:** The DNS service on the server was Off. After turning it on, the records were missing from the table.
- **Fix:** Turned the service On and added the A records with the Add button.

## 4. Mail client rejected the email address

- **Symptom:** "Invalid email address" when saving the mail setup on a PC.
- **Root cause:** The Packet Tracer mail client did not accept the `.local` domain.
- **Fix:** Changed the mail domain to `company.com`, updated the DNS record to `mail.company.com`, and the mail settings on both PCs.

## 5. DHCP gave unexpected addresses

- **Symptom:** PCs received `.22`, `.23` instead of `.10`, `.11`.
- **Explanation:** The server had already leased addresses during the failed attempts, so it gave the next free ones. This is normal behavior, not an error.

## 6. Branch DHCP broke after adding NAT

- **Symptom:** Branch PCs that had received addresses earlier got no DHCP at all after Stage 6 (PAT).
- **Investigation:** DHCP worked before NAT was added, so the change was the cause, not the Branch switch.
- **Root cause:** The NAT ACL matched all private traffic, so replies from the HQ server to the Branch were translated and the relay exchange failed.
- **Fix:** Replaced the NAT ACL with named extended ACLs that deny HQ to Branch traffic and permit everything else, on both routers, then cleared the NAT table.
- **Lesson:** NAT should only translate traffic leaving for the internet. After adding a feature, retest the older ones.
