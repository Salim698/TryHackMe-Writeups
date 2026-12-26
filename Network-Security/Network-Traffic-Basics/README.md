# 🌐 Network Traffic Basics

**Platform:** TryHackMe | **Difficulty:** Easy | **Category:** Network Security / Traffic Analysis

🔗 [Room link](https://tryhackme.com/room/networktrafficbasics)

## 📖 Scenario
An introduction to Network Traffic Analysis (NTA): what it is, why it matters, what can be observed at each layer of the TCP/IP stack, and how to capture traffic (taps, port mirroring, NetFlow/IPFIX). The room includes two interactive exercises requiring correct network tap placement to capture specific traffic and recover a flag.

## 📚 Key Concepts
- **NTA** combines log correlation, full packet inspection, and network flow statistics — it's broader than just using Wireshark.
- **TCP/IP layers and what's typically logged:**
  | Layer | Header info | Commonly logged? |
  | :--- | :--- | :--- |
  | Application | HTTP headers, DNS query/response | Headers yes, payload/body usually not |
  | Transport | TCP/UDP ports, flags, sequence numbers | Ports/flags yes, full sequence tracking rarely |
  | Internet | Source/destination IP, TTL | Yes |
  | Data Link | MAC addresses | Yes, but ARP spoofing needs full packet context |
- **Traffic flow directions:** North-South (LAN ↔ WAN, through the firewall) vs. East-West (stays inside the LAN — often under-monitored, but critical for detecting lateral movement).
- **Capture methods:** physical network TAP (no performance impact) vs. port mirroring/SPAN (can impact performance under heavy load).
- **DNS tunneling:** a C2/exfiltration technique that hides commands or data inside DNS queries/responses (e.g. TXT records), often bypassing firewalls that only log the query, not its content.

## 🔎 Exercise — Network Tap Placement

### Scenario 1 — Malicious PS Download
A user clicked a phishing link, triggering an HTTP request to download a malicious PowerShell script.

**Correct tap placement:** `WP1` (Web Proxy) — every device's HTTP(S) traffic passes through the web proxy first, making it the single most efficient capture point for web traffic.

**🚩 Flag:** `THM{...}` *(redacted)*

### Scenario 2 — DNS Infiltration (C2 via DNS TXT records)
A compromised workstation received malicious C2 instructions smuggled inside DNS TXT record responses — a classic case of **DNS tunneling**.

**Correct tap placement:** `SRV-DNS` (DNS Server) — all external DNS requests/responses for every host are handled by this server, making it the most efficient point to capture DNS traffic content (not just the logged query).

**🚩 Flag:** `THM{...}` *(redacted)*

## 💡 Lessons Learned
- A network tap only reveals traffic that physically passes through its location — place it at the device sitting at the center of the specific flow you want to observe (web proxy for HTTP, DNS server for DNS, firewall for all North-South traffic).
- Logs rarely capture full payload/content — DNS tunneling and similar techniques exploit this gap by hiding data where logging stops short (e.g. TXT record content).
- Session hijacking can be spotted via sudden large jumps in TCP sequence numbers; IDS evasion via fragmentation attacks can be spotted via overlapping fragment offsets; ARP poisoning requires full packet context since logs alone won't show a MAC address claimed from multiple sources.
