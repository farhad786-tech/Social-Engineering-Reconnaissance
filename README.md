# Ethical Hacking — Social Engineering & Reconnaissance Lab

Exercises accompanying chapters 7 and 8 of *Ethical Hacking: A Hands-on Introduction to Breaking In* by Daniel G. Graham. Covers social-engineering tooling, mail-server auditing, vulnerability assessment, and OSINT reconnaissance.

> ⚠️ **Educational use only.** All work was performed in an isolated lab
> environment against machines owned by the author. Using these techniques
> against systems you do not own or have explicit written permission to test
> is illegal.

## Chapter 7 — Social Engineering Methods & Server Auditing

### Exercise 1 — Text-to-Speech / Voice Synthesis

Implemented a text-to-speech script using Google's **gTTS** library on Kali Linux to explore how synthesized audio can be abused in social-engineering pretexts. A short Python script passed a text string to gTTS and produced an audio file, demonstrating how accessible speech synthesis has become.

![gTTS install on Kali](tts_install.png)

![gTTS script in Google Colab](tts_colab.png)

### Exercise 2 — Phishing Simulation Framework

Installed and deployed **GoPhish**, then accessed its admin interface from Kali to configure campaigns, email templates, and landing pages. Illustrates why organizations run phishing simulations: to measure employee awareness and the quality of security training.

![GoPhish service start](gophish_start.png)

![GoPhish admin dashboard](gophish_dashboard.png)

### Exercise 3 — SMTP Mail-Server Auditing

Audited SMTP on an Ubuntu VM (`192.168.56.107`). Port 25 was initially closed, so **Postfix** was installed and configured. From Kali, an Nmap port-25 scan plus SMTP NSE scripts were used to inspect the banner, test user enumeration, and check open-relay settings.

**Findings:** Port 25 open with an active SMTP service; POP3/IMAP4 indicated. Relay commands were rejected, so unauthorized relay appears disabled — though further testing would be needed for a full assessment.

![Postfix configuration](postfix_config.png)

![Nmap SMTP NSE audit](smtp_audit.png)

## Chapter 8 — Active Reconnaissance & Automated ISR

### Exercise 1 — Vulnerability Assessment with Nmap

Ran service/version detection against an Ubuntu target (`192.168.56.107`) and loaded the **vulners** NSE script to map detected software to known CVEs.

**Results:**
- Port 22 (SSH) — OpenSSH 10.2p1
- Port 80 (HTTP) — Apache

Multiple high-severity CVEs were enumerated against the detected versions, reinforcing the importance of keeping software patched.

![Nmap vulners CVE enumeration](nmap_vulners.png)

### Exercise 2 — OSINT with Discover

Cloned the **Discover** toolkit from GitHub and ran its interactive menu to pull and organize publicly available data on a domain and an individual, showing how OSINT supports an authorized security assessment — and why responsible use matters.

![Discover interactive menu](discover_menu.png)

### Exercise 3 — Custom OSINT Tool & Breach Checking

Wrote a Python script using the `subprocess` module to run **WHOIS** lookups and parse the output with string functions to isolate email and admin-contact lines. Discovered addresses were then checked manually against **Have I Been Pwned (HIBP)**. (The paid breach API was swapped for a manual check due to cost.)

**Takeaway:** simple web research is powerful reconnaissance, underscoring the need for strong unique passwords and MFA.

![OSINT WHOIS tool source](osint_tool_code.png)

![OSINT tool extracting contacts](whois_osint.png)

![HIBP breach check](hibp_check.png)

## Summary

Chapters 7 and 8 cover the social/behavioral side of offensive security and the reconnaissance tooling that precedes an engagement — from speech synthesis and phishing frameworks to mail-server auditing, Nmap vulnerability scanning, and OSINT automation — alongside the ethical responsibility to protect individuals' privacy when handling gathered data.

## Repository Layout

| Path | Contents |
| --- | --- |
| `report/Lab4_Report.txt` | Full written report |
| `*.png` | Verification screenshots referenced above |

## Requirements

Tools used across the exercises:

- Python 3.x with [`gTTS`](https://pypi.org/project/gTTS/)
- [GoPhish](https://getgophish.com/)
- [Nmap](https://nmap.org/) (with `vulners` and SMTP NSE scripts)
- [Postfix](https://www.postfix.org/)
- [Discover](https://github.com/leebaird/discover)
- `whois`
