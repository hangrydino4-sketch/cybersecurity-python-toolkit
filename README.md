# cybersecurity-python-toolkit

A collection of Python scripts and AI tools I'm building to automate threat analysis, network recon, and Linux defense. Mostly made for my cybersecurity coursework, labs, and messing around with defensive scripting.

## Tools Included

### 1. AI Phishing & Email Header Analyzer
* **What it does:** Parses raw email headers and suspicious links, then uses an LLM API to break down social engineering tactics and red flags in plain English.
* **Built with:** Python, LLM APIs, Regex

### 2. Linux SSH Brute-Force & Auth Sentinel
* **What it does:** Monitors Linux authentication logs in real time to catch failed login spikes, flag brute-force attempts, and track suspicious IPs.
* **Built with:** Python, Linux system logs

### 3. Multi-Threaded Port & Banner Grabber
* **What it does:** Fast network scanner that checks open ports across a target and grabs service banners to see what's actually running on them.
* **Built with:** Python (`socket`, `threading`)

### 4. SHA-256 File Integrity Monitor (FIM)
* **What it does:** Generates SHA-256 hashes for critical files and alerts you if anything gets modified, deleted, or tampered with.
* **Built with:** Python (`hashlib`)

---

## Setup & Installation

1. **Clone the repo:**
   ```bash
   git clone [https://github.com/hangrydino4-sketch/cybersecurity-python-toolkit.git](https://github.com/hangrydino4-sketch/cybersecurity-python-toolkit.git)
   cd cybersecurity-python-toolkit
