# Hi, I'm Adarsh Ranjan Nayak 👋

**Aspiring SOC Analyst (L1)** · B.Tech in Computer Science and Engineering, JK Lakshmipat University (2025) · Bangalore, India

I'm getting ready for SOC work by doing it: I collect logs in a SIEM, write detections mapped to MITRE ATT&CK,
attack my own lab and investigate what happened, start to finish. Before that, I spent six months doing VAPT as a
cybersecurity intern.

**Open to:** SOC Analyst, Security Analyst and NOC roles, and cybersecurity internships, in Bangalore, anywhere in
India, or remote. I can join immediately and I'm open to 24x7 rotational shifts.

<a href="https://www.linkedin.com/in/adarshranjannayak/"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

## Featured projects

### [Home SOC Lab](https://github.com/ARN089-main/soclab): Splunk detection engineering and incident response

`Splunk` `SPL` `Docker` `Sysmon` `MITRE ATT&CK` `Python`

- A SOC lab in Docker. A Linux server sends its logs to Splunk through a Universal Forwarder, and an attacker
  box runs a scripted intrusion against it.
- 11 detections mapped to MITRE ATT&CK. All 5 Linux alerts fired 96 seconds after the attacker's first successful login.
- An incident report following NIST SP 800-61, with a timeline, IOCs, the ATT&CK mapping and 8 detection gaps, each with a fix.
- In 20,465 Windows Sysmon and Security events, the Windows rules found Mimikatz reading LSASS memory, an LSASS dump
  and a backdoor user created over WMI.
- A live Windows 11 VM sends its own Sysmon, Security and PowerShell logs to Splunk.

### [BOLA Demo](https://github.com/ARN089-main/bola-demo): Broken Object Level Authorization, step by step

`OWASP API Security Top 10` `HTML` `JavaScript` · [Try it live](https://arn089-main.github.io/bola-demo/)

- An interactive page that teaches OWASP API1:2023: change one ID in a request and watch the server return
  someone else's data.
- Six steps, from a token that refuses edits to six common fixes, each tested against every user and order.

### [API Pentest of OWASP crAPI](https://github.com/ARN089-main/api-pentest): black-box API security testing (in progress)

`OWASP API Security Top 10` `Burp Suite` `Docker` `CVSS 3.1`

- A black-box penetration test of OWASP crAPI, an intentionally vulnerable car-services platform built from REST
  microservices, running in a local Docker lab.
- Each finding gets an OWASP API Security Top 10 (2023) category, a CVSS 3.1 score and a fix, in a client-style report.
- Planned: a Python script that automates BOLA testing with two user accounts.
- Status: the lab and report templates are ready; findings will be added as testing progresses.

## Experience

**Cyber Security Intern**, Odisha Knowledge Corporation Limited, Bhubaneswar · Jan 2025 – Jun 2025

- Did a vulnerability assessment and penetration test (VAPT) of the organization's HRMS ERP system and found CSRF,
  SSL POODLE and exposed database services.
- Used Nmap, OWASP ZAP, Metasploit and Linux tools, and wrote technical reports and executive summaries.

## Skills

- **SIEM and detection:** Splunk (SPL, dashboards, scheduled alerts, Universal Forwarder), MITRE ATT&CK, alert triage, log analysis
- **Logs:** Sysmon, Windows Security and PowerShell event logs, Linux auth, syslog and cron logs
- **Incident response:** NIST SP 800-61, finding IOCs, building timelines, phishing analysis
- **Offensive security:** VAPT, web application security, Burp Suite, Nmap, OWASP ZAP, Metasploit, Wireshark
- **Platforms and code:** Linux, Docker, Git, Python, Bash, SQL
- **Networking:** TCP/IP, DNS, HTTP/HTTPS, firewalls

[![Skills](https://skillicons.dev/icons?i=linux,ubuntu,kali,docker,bash,python,git,github)](https://skillicons.dev)

## Certifications and training

- Google Cybersecurity Professional Certificate (in progress)
- TryHackMe Hacker Holidays 2026 (August 2026)
- Computer Communications, Coursera

<img src="https://tryhackme-badges.s3.amazonaws.com/arn089.png" alt="TryHackMe badge" />

## Contact

[LinkedIn](https://www.linkedin.com/in/adarshranjannayak/) · [X (Twitter)](https://x.com/ARN089_)
