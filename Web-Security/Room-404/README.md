# 🏨 Room 404 — TryHackMe Write-up

- **Category:** Web Security
- **Difficulty:** Easy
- **Target:** Byte Lotus Guest Experience Platform (`http://<TARGET_IP>:8080`)
- **Key Skills & Tools:** Exposed `.git` Directory, Source Code Review, `curl`, `wget`, `git`

---

## 🎯 Scenario
The Byte Lotus customer experience platform was rushed into production by a developer working the night shift, leaving more than just the web application exposed on port `8080`. The objective is to locate the exposed source code and retrieve the hidden flag.

---

## 🔍 Reconnaissance & Enumeration

1. **Inspecting the Web Application:**
   Querying the main endpoint on port `8080` returns a standard HTML landing page (`Byte Lotus`) running on `Werkzeug/3.0.1 Python/3.12.3` with a `/booking` link, without any direct secrets in the HTML source.

2. **Checking for Exposed Files & Version Control:**
   Testing common sensitive endpoints (`robots.txt`, `.git/HEAD`) reveals that the `.git` directory is publicly accessible:
   ```bash
   curl -i http://<TARGET_IP>:8080/.git/HEAD
