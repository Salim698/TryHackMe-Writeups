# 🌐 Traffic Analysis Essentials

**Platform:** TryHackMe | **Difficulty:** Easy | **Category:** Network Security / Traffic Analysis

## 📖 Scenario
An interactive simulation presenting a Traffic Analyser (source/destination IP:port pairs) alongside an IDS/IPS alert table. The goal is to correlate both tables to identify malicious hosts and traffic, then configure filters to stop an ongoing server compromise.

## 🔎 Level 1 — Blocking Malicious IPs
Correlating the Traffic Analyser flows with the IDS/IPS alert labels revealed two hosts tied to clearly malicious activity:

| IP | IDS/IPS Alert |
| :--- | :--- |
| `10.10.99.62` | Bad Traffic |
| `10.10.99.99` | Multiple Login Attempts **and** Metasploit Traffic |

`10.10.99.99` stood out by appearing twice in the IDS table, linking a brute-force attempt (destination port 21) to a Metasploit callback (destination port 4444) — the classic sign of a successful compromise following a brute-forced login.

**Blocked IPs:** `10.10.99.62`, `10.10.99.99`

**🚩 Flag:** `THM{...}` *(redacted)*

## 🔎 Level 2 — Blocking Malicious Ports
This time, the task required identifying **3 destination ports** instead of IP addresses, to stop the server from getting re-compromised.

| Port | Associated Traffic |
| :--- | :--- |
| `4444` | Metasploit default handler port (reverse shell callback) |
| `7777` | Flagged as "Bad Traffic" in the IDS |
| `2222` | Flagged as "Suspicious ARP Behaviour" — an alternate SSH port used here for unauthorized access |

**Blocked ports:** `4444`, `7777`, `2222`

**🚩 Flag:** `THM{...}` *(redacted)*

## 💡 Lessons Learned
- Correlate the Traffic Analyser (raw flows) against the IDS/IPS alert table rather than trusting alert labels alone — some labels (e.g. "Social Media Usage", "Protocol Other") are noise, while others (e.g. "Bad Traffic", "Metasploit Traffic") point directly to compromise.
- A host appearing under multiple distinct IDS alerts is a strong signal it is the pivot point of an attack chain.
- Well-known "bad" ports (4444 = Metasploit default) are a fast way to spot C2 traffic, even without deep packet inspection.
