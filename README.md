# 🔴 WEEK 02 — RECONNAISSANCE & NETWORK DISCOVERY

### `NETWORKWALKS` · CYBERSECURITY INTERNSHIP

Building practical cybersecurity skills through information gathering, DNS analysis, and network discovery.

---

## 📌 Contents

- [🎯 Overview](#-overview)
- [🧪 Lab Environment](#-lab-environment)
- [🕵️ Practical 1 — Footprinting & Reconnaissance](#-practical-1--footprinting--reconnaissance)
  - [WHOIS](#1--whois--domain-registration)
  - [WhatWeb](#2--whatweb--technology-fingerprinting)
  - [Nslookup](#3--nslookup--dns-resolution)
  - [cURL](#4--curl--http-header-inspection)
  - [WAFW00F](#5--wafw00f--waf-detection)
  - [DNSRecon](#6--dnsrecon--dns-enumeration)
- [🌐 Practical 2 — Network Scanning & Discovery](#-practical-2--network-scanning--discovery)
- [📊 Consolidated Findings](#-consolidated-findings)
- [🧠 Learning Outcomes](#-learning-outcomes)
- [🏁 Conclusion](#-conclusion)

---

## 🎯 Overview

This repository documents the hands-on tasks completed during Week 02 of my Cybersecurity Internship at Networkwalks.

The work was divided into two practical modules:

| Module | Focus | What I practised |
|---|---|---|
| W2-PM1 | Footprinting & Reconnaissance | Domain research, technology fingerprinting, HTTP analysis, and DNS enumeration |
| W2-PM5 | Network Scanning & Discovery | Local host discovery, MAC address observation, and network topology visualisation |

The objective was to understand how cybersecurity professionals gather information about a target and map devices within an authorised network.

## 🧪 Lab Environment

| Parameter | Details |
|---|---|
| Internship | Networkwalks |
| Week | 02 |
| Operating System | Kali Linux |
| Virtualisation | VMware |
| Domain Target | YOUR_ASSIGNED_DOMAIN |
| Local Network | YOUR_LOCAL_SUBNET |
| Date | YOUR_DATE |

> **Scope & authorisation:** All reconnaissance and network discovery activities were performed within the scope of the assigned internship exercises and authorised systems.

---

# 🕵️ Practical 1 — Footprinting & Reconnaissance

*MODULE W2-PM1 · KALI LINUX*

### Objective

Collect publicly available information about the assigned domain, identify its web technologies, inspect HTTP response headers, detect its reported WAF, and enumerate DNS records.

### 1 · WHOIS — Domain Registration

`TOOL: WHOIS`

**Purpose:** Retrieve domain registration details, registrar information, registration dates, and name servers.

| Finding | Result |
|---|---|
| Creation date | YOUR_RESULT |
| Last updated | YOUR_RESULT |
| Registrar | YOUR_RESULT |
| Domain status | YOUR_RESULT |
| Name servers | YOUR_RESULT |

**Observation:** Add a short explanation of what you discovered.

### 2 · WhatWeb — Technology Fingerprinting

`TOOL: WHATWEB`

**Purpose:** Identify technologies and frameworks detectable from the target website.

| Technology | Detection |
|---|---|
| Web server | YOUR_RESULT |
| CMS | YOUR_RESULT |
| Programming language | YOUR_RESULT |
| JavaScript library | YOUR_RESULT |
| Other | YOUR_RESULT |

**Observation:** Explain the technologies identified by WhatWeb.

### 3 · Nslookup — DNS Resolution

`TOOL: NSLOOKUP`

**Command:**

```bash
nslookup YOUR_ASSIGNED_DOMAIN
```

| Finding | Result |
|---|---|
| DNS resolver | YOUR_RESULT |
| Domain | YOUR_RESULT |
| Resolved IPv4 | YOUR_RESULT |
| Response | YOUR_RESULT |

**Observation:** Explain how the domain was resolved into an IP address.

### 4 · cURL — HTTP Header Inspection

`TOOL: CURL`

**Command:**

```bash
curl -I https://YOUR_ASSIGNED_DOMAIN
```

**Purpose:** Retrieve HTTP response headers without downloading the complete webpage.

| Header / Detail | Result |
|---|---|
| HTTP status | YOUR_RESULT |
| Web server | YOUR_RESULT |
| Content type | YOUR_RESULT |
| Other headers | YOUR_RESULT |

**Observation:** Briefly explain the HTTP response received.

### 5 · WAFW00F — WAF Detection

`TOOL: WAFW00F`

**Purpose:** Identify whether a Web Application Firewall is detected.

| Finding | Result |
|---|---|
| WAF detected | YOUR_RESULT |
| Identified technology | YOUR_RESULT |
| Vendor | YOUR_RESULT |

**Observation:** Explain the detection result.

### 6 · DNSRecon — DNS Enumeration

`TOOL: DNSRECON`

**Purpose:** Enumerate DNS records and identify domain-related information.

| Record / Finding | Result |
|---|---|
| SOA | YOUR_RESULT |
| NS | YOUR_RESULT |
| A | YOUR_RESULT |
| MX | YOUR_RESULT |
| TXT | YOUR_RESULT |
| Other | YOUR_RESULT |

**Observation:** Summarise the DNS records discovered.

---

# 🌐 Practical 2 — Network Scanning & Discovery

*MODULE W2-PM5 · NMAP + ZENMAP*

### Objective

Discover active devices on the authorised local network, record available IP and MAC address information, and visualise discovered hosts using Zenmap.

### Scan Configuration

| Parameter | Result |
|---|---|
| Tool | Nmap through Zenmap |
| Profile | Ping Scan |
| Network | YOUR_LOCAL_SUBNET |
| Active hosts found | YOUR_RESULT |
| Scan duration | YOUR_RESULT |
| Scan date | YOUR_DATE |

### Command

```bash
nmap -sn YOUR_AUTHORISED_SUBNET
```

- `nmap` — Network discovery tool.
- `-sn` — Host discovery without a port scan.
- Target — Your authorised local network.

### Active Hosts Discovered

| No. | IP Address | MAC Address | Vendor / Result |
|---|---|---|---|
| 01 | YOUR_RESULT | YOUR_RESULT | YOUR_RESULT |
| 02 | YOUR_RESULT | YOUR_RESULT | YOUR_RESULT |

### Scan Snapshot

| Hosts discovered | Addresses scanned | Scan time |
|---|---|---|
| YOUR_RESULT | YOUR_RESULT | YOUR_RESULT |

**Observations:**

- Number of active hosts discovered.
- MAC address information observed.
- Network discovery results.
- Zenmap topology visualisation.

### 🧭 Understanding the Topology View

Zenmap provides a graphical representation of hosts discovered by Nmap. Its topology view helps make network discovery results easier to understand.

---

## 📊 Consolidated Findings

| Tool | Activity | Main Result |
|---|---|---|
| WHOIS | Domain registration lookup | YOUR_RESULT |
| WhatWeb | Technology fingerprinting | YOUR_RESULT |
| Nslookup | DNS resolution | YOUR_RESULT |
| cURL | HTTP header inspection | YOUR_RESULT |
| WAFW00F | WAF detection | YOUR_RESULT |
| DNSRecon | DNS enumeration | YOUR_RESULT |
| Nmap | Host discovery | YOUR_RESULT |
| Zenmap | Network visualisation | YOUR_RESULT |

---

## 🧠 Learning Outcomes

During these practicals, I gained hands-on experience with:

- Domain registration research using WHOIS.
- Website technology fingerprinting using WhatWeb.
- DNS resolution using Nslookup.
- HTTP response-header inspection using cURL.
- WAF identification using WAFW00F.
- DNS record enumeration using DNSRecon.
- Local host discovery using Nmap.
- Network topology visualisation using Zenmap.
- Documenting and interpreting reconnaissance findings.

## 🏁 Conclusion

Week 02 strengthened my understanding of the initial stages of a cybersecurity assessment, including footprinting, reconnaissance, DNS enumeration, technology identification, and network discovery.

Working with these tools helped me understand how to collect and interpret information about a domain and identify active devices within an authorised network.

These exercises also reinforced the importance of accurate documentation and responsible security practices.

---

### `END OF WEEK 02 REPORT`

**Sufiyan Pathan**  
Cybersecurity Intern · Networkwalks

*W2-PM1 — Footprinting & Reconnaissance · W2-PM5 — Network Scanning*
