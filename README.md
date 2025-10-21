# cyber-portfolio
## Phase 0 — setup your learning workspace (Day 0–3)

- [DONE]  Create accounts: GitHub, LinkedIn, TryHackMe, and a free blog (GitHub Pages).
    - TryHackMe is the single best hands-on site for beginners. [TryHackMe](https://tryhackme.com/?utm_source=chatgpt.com)
- [ ]  Install VirtualBox or VMware Player (free) on your machine. Create these VMs: Ubuntu (desktop), Kali Linux (for learning tools), and a Windows 10/11 VM for testing.
- [ ]  Create a dedicated learning folder & a GitHub repo called `cyber-portfolio` to store writeups and code.
- [ ]  Optional but recommended: get a cheap domain (optional) or use `username.github.io` for your portfolio site.

---

## Phase 1 — Foundations (4–6 weeks) — *must do, do not skip*

**Goal:** Comfortable with Linux, networking, and basic scripting.

### Linux & command line (2 weeks)

- [ ]  Complete an introductory Linux tutorial (learn file system, permissions, basic tools). Use Linux Journey or similar interactive tutorials. [LabEx](https://labex.io/linuxjourney?utm_source=chatgpt.com)
- [ ]  Practice: solve 10 OverTheWire *Bandit* levels (teaches SSH, file commands, pipes, permissions). This is incredibly practical. [overthewire.org](https://overthewire.org/wargames/bandit/?utm_source=chatgpt.com)
- **Deliverable:** Publish a GitHub README “Linux skills” with 10 commands you use and notes (copy/paste sample commands).

### Networking basics (2 weeks)

- [ ]  Learn OSI vs TCP/IP layers, IP addressing, subnetting, DNS, HTTP/S, ports. (Search “network fundamentals” on TryHackMe or use any free CCNA intro).
- [ ]  Practice: capture traffic with Wireshark on a VM and inspect an HTTP GET/POST. Save screenshots.
- **Deliverable:** Publish a short writeup: “How HTTP works (with Wireshark screenshots).”

### Python basics & scripting (2 weeks)

- [ ]  Learn Python basics: variables, loops, functions, file I/O. Use *Automate the Boring Stuff with Python* (free online). [automatetheboringstuff.com](https://automatetheboringstuff.com/?utm_source=chatgpt.com)
- [ ]  Practice: write a script to parse an Apache access log and count unique IPs.
- **Deliverable:** Push the script and README to your GitHub.

---

## Phase 2 — Core security concepts + hands-on labs (6–10 weeks)

**Goal:** Be able to use basic security tools, understand web security, do simple pentests and defensive monitoring.

### Follow a beginner security path (continuous)

- [ ]  Start the TryHackMe **“Pre-Security”** or **“Cyber Security 101”** path — do at least 2 modules per week. This gives hands-on labs across topics. [TryHackMe+1](https://tryhackme.com/path/outline/presecurity?utm_source=chatgpt.com)

### Tools & techniques (4–6 weeks)

- [ ]  Learn and practice: `nmap` (scanning), `tcpdump`/`Wireshark` (traffic), `grep`/`awk` (log parsing), `netcat` (network debugging).
- [ ]  Web app security: study **OWASP Top 10** and attempt related labs (SQLi, XSS) — understand causes and fixes. [OWASP](https://owasp.org/Top10/?utm_source=chatgpt.com)
- [ ]  Use Burp Suite Community to intercept and inspect web traffic; try Vuln-web labs and intentionally vulnerable apps (DVWA, WebGoat).
- **Deliverable:** Publish a short pentest-style report (1–2 pages): target, tools used, findings, remediation steps.

### Defensive skills (3–4 weeks)

- [ ]  Learn basics of logging (syslog), install and configure a simple ELK/Graylog or use Splunk free trial to index logs.
- [ ]  Set up simple IDS/alerting (Snort/Suricata) on a VM and generate an alert with a simulated attack.
- **Deliverable:** Document setup, show screenshots of alerts and a short incident summary.

---

## Phase 3 — Projects for your portfolio (ongoing; 4–8 projects in 3 months)

**Goal:** Publish reproducible, well-written projects that prove you can *do* the work.

Target 6 projects (mix of defensive/offensive). Each project = GitHub repo + blog post (1–2 pages). Example projects:

1. **Home Network Security Audit**
    - Run `nmap` against your own network (with permission), list open ports, explain risks, show fixes.
    - Deliverable: audit.pdf + remediation checklist.
2. **Web App Vulnerability + Fix**
    - Deploy DVWA, exploit SQLi or XSS, then fix the app and show mitigation.
    - Deliverable: step-by-step writeup + POC screenshots.
3. **Log Monitoring Lab**
    - Simulate login brute-force attempts, ingest logs into ELK/Splunk, create an alert and a playbook.
    - Deliverable: dashboard screenshot + playbook.
4. **Simple Python Security Tool**
    - Build a script (log parser, port scanner wrapper, or mail notifier). Publish on GitHub.
    - Deliverable: repo + README + usage examples.
5. **Capture-The-Flag Report**
    - Complete a TryHackMe/OverTheWire room and write a “lessons learned” post, showing commands used.
    - Deliverable: blog post + screenshots.
6. **Cloud Security Mini-Audit** (optional)
    - Create free AWS/Azure account, spin a small app, show a misconfiguration (public S3/bucket) and fix it. Document the shared responsibility model.
    - Deliverable: mini-report.

**Portfolio checklist (for each project):**

- [ ]  GitHub repo with code/commands.
- [ ]  Blog post (GitHub Pages or Medium) describing purpose, steps, tools, output, remediation.
- [ ]  One concise PDF “one-page executive summary” (for non-technical clients).
- [ ]  Tag project with skills: `Linux`, `Network`, `Web`, `Python`, `Cloud`, `Monitoring`.

---

## Phase 4 — Start earning: freelancing & bug bounties (start after 3–6 projects)

**Goal:** Get paid small gigs, build reputation, and carve a niche.

### Freelancing checklist

- [ ]  Create a service listing: “Basic web security audit — $X — 3 day delivery” (Upwork, Freelancer, Fiverr). Offer a low introductory price to get reviews.
- [ ]  Use your one-page executive summary as the deliverable template for clients. Keep deliverables consistent.
- [ ]  Always get written scope + permission. Use a simple contract: scope, timeframe, deliverables, liability notice.
- [ ]  Ask for a review/testimonial and link it on your portfolio.

### Low-effort gigs to offer first

- Website vulnerability scan (no exploitation beyond low-risk testing) + report.
- Secure WordPress configuration (plugins, backups, firewall).
- Log monitoring setup for small businesses (simple alerts).
- Bug bounty participation (HackerOne, Bugcrowd) — start with low-complexity web bugs.

### Pricing & growth

- Start low: $20–$100 gigs to get 5 reviews. Then increase to $200–$800 for full audits.
- Offer retainer services: monthly monitoring/patching for small businesses (recurring revenue).

---

## Phase 5 — Job applications & interview prep (once you have 4–6 solid projects)

**Goal:** Land SOC analyst / junior pentester / vulnerability analyst job.

### Job application checklist

- [ ]  CV: include 6 projects (with links), tools, languages, labs, CTF wins (if any).
- [ ]  LinkedIn: publish one article summarizing 3 projects; recruiters notice this.
- [ ]  Apply to roles: “SOC Analyst Tier-1”, “Junior Security Analyst”, “Vulnerability Analyst”, “Junior Pen-Tester”.
- [ ]  Prepare interview walkthrough: pick one project and rehearse a 3-minute technical walkthrough + business impact + remediation.

### Interview prep tasks

- [ ]  Practice Linux commands, `nmap` options, interpreting `tcpdump`, reading a Wireshark capture.
- [ ]  Know OWASP Top 10 basics to answer web security questions. [OWASP](https://owasp.org/Top10/?utm_source=chatgpt.com)
- [ ]  Be ready to solve small whiteboard problems (e.g., what happens when DNS query occurs).

---

## Continuous learning (never stop)

- [ ]  Keep completing TryHackMe modules and CTFs (hands-on practice). [TryHackMe](https://tryhackme.com/?utm_source=chatgpt.com)
- [ ]  Follow blogs: Black Hills InfoSec, SANS, Krebs on Security. Consider SANS free resources. [SANS Institute](https://www.sans.org/cyberaces?utm_source=chatgpt.com)
- [ ]  Use CISA learning resources for free official training & exercises. [CISA](https://www.cisa.gov/cybersecurity-training-exercises?utm_source=chatgpt.com)
