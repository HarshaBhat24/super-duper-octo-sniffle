# Candidate Knowledge Base Digest (Low-Token Source of Truth)

> Authoritative, dense fact sheet distilled from `knowledge-base/01`–`07`. Zero facts omitted; zero unverified claims added.

## 1. Identity & Education (Fixed)
- **Name:** S Harsha Bhat | **Location:** Bengaluru, India | **Phone:** 9483022191
- **Email:** harshabhat666@gmail.com | **LinkedIn:** https://www.linkedin.com/in/s-harsha-bhat/ | **GitHub:** https://github.com/Harshabhat24 | **Portfolio:** https://harsha-bhat.vercel.app/
- **Education:** New Horizon College of Engineering, Bengaluru (`Nov 2022 - July 2026`) — B.E. in Information Science and Engineering, CGPA: 8.57
- **Certifications (always both, in order):**
  1. CompTIA Security+ (SY0-701) - June 2026
  2. ISC2 Certified in Cybersecurity (CC) - Feb 2026

## 2. Experience (Always Both Entries)

### A. Epicor Software, Bengaluru
- **Role 1 — Associate Product Developer (`Sep 2026 - Present`, 2 bullets):**
  - **Pentest Defect Re-Testing (AppSec/API/Product Sec priority):** Re-tested 5 penetration testing defect tickets using Burp Suite and manual API manipulation; identified 3 incomplete remediations (CSP `unsafe-inline` bypass, BOLA unauthorized user-data exposure, JWT post-logout invalidation failure) and returned tickets in Jira with PoC reproduction steps.
  - **Certificate Lifecycle & Delivery:** Renewed an application certificate and created a CA certificate for the application; worked in Azure DevOps (ADO) CI/CD pipelines and Agile delivery workflows.
- **Role 2 — Product Development Intern (`Oct 2025 - Sep 2026`, 2 bullets):**
  - **VM Cleanup Automation (primary automation achievement):** Engineered a PowerShell cleanup script deployed across 5 agent VMs via a weekly automated ADO pipeline, clearing ~ 50 GB of logs and temp data per run and eliminating pipeline failures caused by storage exhaustion.
  - **UI & Load Automation / DB / Logs:** Developed TypeScript UI automation and Python/Locust load testing scripts exercising enterprise workflows across multiple parallel Chrome instances under concurrent load; performed SQL querying and DB backup/restoration via Microsoft SSMS; conducted log-based root-cause analysis; migrated/worked across Jenkins (pre-migration) and Azure DevOps.

### B. Mindpex (`July - Aug 2026`, 3 bullets)
- **Title:** `Security Consultant (Freelancer) - Mindpex` (or `Freelance VAPT Engagement - Enterprise SaaS Platform` if client anonymity requested)
- **Scope & Stack:** Full-scope VAPT (static code analysis + dynamic testing + black-box enumeration) across 7 security domains on a multi-tenant SaaS platform (Next.js 61 API routes + FastAPI 3 routers, PostgreSQL with 47 migration files, Groq/Cerebras LLM microservices) using OWASP WSTG.
- **Findings & Deliverables:** 30+ CVSS-scored findings (14 Critical, 17 High, 8 Medium, 3 Low, 6 Informational) across 7 domain audit reports with P0-to-backlog remediation roadmap and code-level fixes in TypeScript, Python, and SQL.
- **Key Technical Highlights:**
  - **API & Auth/Authz:** Identified SSRF via unvalidated webhook URL (confirmed OOB with `interactsh`), BOLA/auth bypass in API routes, FastAPI unauthenticated endpoints, account takeover via invitation flow privilege escalation, SQL `ilike` wildcard mass-deletion injection.
  - **Perimeter & Session Config:** Reviewed CSP, security headers, cookie attributes (`HttpOnly`, `Secure`, `SameSite`), and rate limiting; uncovered a middleware misconfiguration leaving all perimeter controls inactive; delivered TypeScript remediation.
  - **PostgreSQL RLS & Audit Logging:** Audited 47 PostgreSQL RLS migrations and audit-logging coverage; identified 2 Critical unauthenticated-write misconfigurations (MFA config, webhook URLs) and 14+ admin operations lacking audit records; delivered SQL migration and code-level fixes.
  - **AI / LLM Security:** Tested Groq/Cerebras LLM microservices; identified prompt injection and LLM memory poisoning vectors.
- **Tools Used:** Burp Suite, Nmap, ffuf, interactsh, nikto, sqlmap, curl, Browser DevTools.

## 3. Projects (Select Exactly 2 of 3 per JD, 3 Bullets Each)

### Project 1: Authorized Black-Box Web Application Security Assessment
- **Suggested Title:** `Black-Box Web Pentest - Powerdialer` (or generic `Authorized Black-Box Web Application Security Assessment`) | **Date:** `Jun 2026` | **Link:** `https://github.com/Harshabhat24` (note: never disclose confidential client/internal details)
- **Facts:** End-to-end black-box OWASP WSTG assessment of a modern SaaS web app covering authentication, authorization, API security, secret management, WebSocket security, configuration, and info disclosure.
- **Findings & Tools:** Used Burp Suite, ffuf, Gobuster; identified BOLA, exposed OAuth client credentials in client-side resources, and CORS misconfiguration; CVSS-scored with attack chains, PoC evidence, executive summary, and remediation guidance (least privilege, secret management, secure config).

### Project 2: VigiLynx — Winner, HackAthena'25 Cybersecurity Track
- **Title:** `VigiLynx - Winner, HackAthena'25 Cybersecurity Track` | **Links:** Live Web App (`https://vigilynx-web.vercel.app/`) | Github (`https://github.com/Harshabhat24/VigiLynx`) | **Date:** `Apr - June 2025`
- **Facts:** Hackathon project (team of 4); Chrome Extension + Web App + Backend Services + Authenticated Threat Dashboard.
- **Metrics & Tech:** Random Forest URL-classification pipeline analyzing 1,000+ URLs with real-time Chrome extension phishing alerts; VirusTotal threat-intelligence API integration automating malware verdicts across 50+ scanned files; authenticated monitoring dashboard logging phishing detections, scan history, and per-user threat stats.

### Project 3: CipherCrack
- **Title:** `CipherCrack` | **Link:** Github Repository (`https://github.com/Harshabhat24`) | **Date:** `June 2025 - Present`
- **Facts:** Individual offline Python cryptanalysis CLI toolkit used across 10+ CTF competitions.
- **Metrics & Tech:** Implements 9 classical ciphers (Caesar, Affine, Atbash, Baconian, Vigenère, Monoalphabetic, Hill, Four Square, ROT13) with automated frequency analysis and cryptanalysis workflows.

## 4. Verified Skills Inventory (Group by Bold Categories)
- **Security:** Application Security, Product Security, API Security, OWASP WSTG / Top 10, VAPT, Authentication & Authorization (JWT, OAuth, BOLA, RBAC, RLS), SSRF, SQL Injection, Prompt Injection / LLM Security, Secret Management, SAST, Security Headers / CSP, CVSS Scoring, Threat Intelligence.
- **Programming:** Python, JavaScript, TypeScript, PowerShell, SQL.
- **Operating Systems:** Linux, Windows.
- **Networking:** TCP/IP, DNS, HTTP/S, WebSockets.
- **Tools:** Burp Suite, Nmap, ffuf, Gobuster, interactsh, nikto, sqlmap, Semgrep, VirusTotal API, Locust, Microsoft SSMS, Jira, Azure DevOps (ADO), Jenkins, Git.

## 5. Achievements (Max 3, Ordered by Role Priority)
- `Winner - HackAthena'25 Cybersecurity Track (National Hackathon)` (200+ participants)
- `Finalist - KJSSE CTF 2.0 (Ranked 17th out of 662 teams)`
- `Smart India Hackathon (SIH) Finalist`
- `Solved 200+ CTF Challenges | Top 10% Ranking on TryHackMe`

## 6. Truth Guard (STRICTLY FORBIDDEN — Never Claim)
AWS, GCP / Google Cloud, Kubernetes / K8s, Azure Security (only Azure DevOps / ADO is verified), Splunk, Microsoft Sentinel, IBM QRadar, CrowdStrike, Microsoft Defender XDR, SIEM, EDR, Incident Response, Threat Hunting, Reverse Engineering, Malware Development, Bug Bounty, CVE references, 97% accuracy metric, production ownership, team leadership/management.
