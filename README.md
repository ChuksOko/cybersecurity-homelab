# 🏗️ Integrated Cybersecurity Homelab — Full-Stack Security Architecture

> A multi-VM, multi-discipline cybersecurity homelab combining offensive reconnaissance, WAF deployment and validation, SIEM log collection, and a Cowrie SSH honeypot — all running on a VirtualBox isolated network. This project brings together skills from five previous labs into a single unified, production-realistic architecture.

---

## 📌 Project Overview

| | |
|---|---|
| **Objective** | Design and operate a full-stack cybersecurity lab with offensive, defensive, and monitoring capabilities |
| **Network** | VirtualBox Host-Only — `192.168.56.0/24` |
| **VMs Deployed** | 4 (Kali Linux · DVWA Server · ELK Server · Cowrie Honeypot) |
| **Components** | Nmap · DVWA · ModSecurity WAF · Filebeat · Elasticsearch · Kibana · Cowrie |
| **Date** | Feb 24–26, 2026 |

---

## 🗺️ Network Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│              VIRTUALBOX HOST-ONLY LAB — 192.168.56.0/24             │
│                                                                     │
│  ┌──────────────┐   HTTP Attack Traffic (Nmap | SQLi | Metasploit)  │
│  │  KALI LINUX  │ ──────────────────────────────────────────────►  │
│  │ 192.168.56   │                       ┌─────────────────────────┐ │
│  │    .102      │                       │     DVWA SERVER         │ │
│  │              │                       │   192.168.56.110        │ │
│  │ Tools:       │                       │                         │ │
│  │ • Nmap       │                       │ • Apache (Port 80)      │ │
│  │ • Metasploit │                       │ • DVWA Application      │ │
│  │ • Browser    │                       │ • ModSecurity WAF       │ │
│  └──────────────┘                       │ • Filebeat (log ship)   │ │
│                                         └──────────┬──────────────┘ │
│                                                    │                │
│                    Apache Access Logs (Filebeat → Elasticsearch)    │
│                                                    ▼                │
│                                         ┌──────────────────────┐   │
│                                         │     ELK SERVER       │   │
│                                         │  192.168.56.112      │   │
│                                         │                      │   │
│                                         │ • Elasticsearch      │   │
│                                         │ • Kibana             │   │
│                                         │ • Log Storage        │   │
│                                         │ Dashboards:          │   │
│                                         │ • SQLi Timeline      │   │
│                                         │ • Top Attacker IP    │   │
│                                         │ • HTTP Status Codes  │   │
│                                         └──────────────────────┘   │
│                                                                     │
│  ┌──────────────────────┐                                           │
│  │   COWRIE HONEYPOT    │                                           │
│  │  192.168.56.101      │                                           │
│  │ • SSH Decoy (Port 22)│                                           │
│  │ • Captures attack    │                                           │
│  │   commands & creds   │                                           │
│  └──────────────────────┘                                           │
└─────────────────────────────────────────────────────────────────────┘
```

![Lab Network Architecture](screenshots/Lab_Network_Architecture.png)

---

## 🖥️ VM Inventory

| VM | Role | IP Address | OS | Key Services |
|---|---|---|---|---|
| **Kali Linux** | Attacker | `192.168.56.102` | Kali Linux | Nmap · Metasploit · Browser |
| **DVWA Server** | Target + WAF | `192.168.56.110` | Ubuntu | Apache · DVWA · ModSecurity · Filebeat |
| **ELK Server** | SIEM | `192.168.56.112` | Ubuntu | Elasticsearch · Kibana |
| **Cowrie Honeypot** | Deception | `192.168.56.101` | Ubuntu | Cowrie SSH honeypot |

---

## ⚙️ Phase 1 — Lab Setup & Network Validation

All four VMs were configured with Host-Only Adapter NICs on the `192.168.56.0/24` subnet. IP addresses were confirmed via `ip a` on each VM.

### Kali Linux (Attacker) — `192.168.56.102`
```bash
eth0: inet 192.168.56.102/24
```
![Kali IP](screenshots/kali_attacker_ip_address.png)

### DVWA Server — `192.168.56.110`
```bash
enp0s8: inet 192.168.56.110/24
```
Apache confirmed active:
```
apache2.service – Active: active (running) since Tue 2026-02-24 15:56:58 UTC
```
![DVWA IP](screenshots/DVWA__Ubuntu__ip_address.png)
![Apache Running](screenshots/Apache_HTTP_Server_successfully_running_on_DVWA_server.png)

### ELK Server — `192.168.56.112`
```bash
enp0s3: inet 192.168.56.112/24
```
![ELK IP](screenshots/ELK_Server__Ubuntu__ip_address.png)

### Cowrie Honeypot — `192.168.56.101`
```bash
enp0s3: inet 192.168.56.101/24
```
![Cowrie IP](screenshots/Honeypot__Cowrie__ip_address.png)

---

## 🔍 Phase 2 — Nmap Service Enumeration

Service version scan launched from Kali against the DVWA server.

```bash
nmap -sV 192.168.56.110
```

**Results:**

| Port | State | Service | Version |
|---|---|---|---|
| `22/tcp` | open | SSH | OpenSSH 8.9p1 Ubuntu |
| `80/tcp` | open | HTTP | Apache httpd 2.4.52 (Ubuntu) |

![Nmap Scan](screenshots/nmpa_scan.png)

---

## 🛡️ Phase 3 — WAF Deployment (ModSecurity)

ModSecurity was enabled on the DVWA server's Apache instance with custom blocking rules for SQL Injection and XSS.

### ModSecurity Enabled

```bash
sudo a2enmod security2
sudo systemctl restart apache2
sudo apachectl -M | grep security
# → security2_module (shared)
```

![ModSecurity Enabled](screenshots/Modsecurity_Enabled.png)

### Custom WAF Rules

**XSS Rule (ID: 1001)**
```apache
SecRule ARGS "<script>" \
"id:1001,phase:2,deny,status:403,log,msg:'XSS attempt detected and blocked'"
```

![XSS WAF Rule](screenshots/DVWA_XSS_Configured_WAF_rule_file.png)

**SQL Injection Rule (ID: 1002)**
```apache
SecRule ARGS "(?i:(union select|or 1=1|' or '|--|drop table|information_schema))" \
"id:1002,phase:2,deny,status:403,log,msg:'SQL Injection attempt detected and blocked'"
```

![SQLi WAF Rule](screenshots/DVWA_SQL_config_WAF_rule_file.png)

---

## 📊 Phase 4 — SIEM Integration (ELK + Filebeat)

Filebeat was configured on the DVWA server to ship Apache access logs to Elasticsearch on the ELK server. Kibana dashboards were built for:

- **SQLi Timeline** — attack frequency over time
- **Top Attacker IP** — source IP metric card
- **HTTP Status Codes** — 200 vs 403 distribution
- **Metasploit Activity** — suspicious user-agent detection

**Log pipeline:**
```
DVWA Apache /var/log/apache2/access.log → Filebeat → Elasticsearch (192.168.56.112) → Kibana
```

---

## 🍯 Phase 5 — Cowrie SSH Honeypot

A Cowrie SSH honeypot was deployed on `192.168.56.101` to capture attacker behaviour on a decoy SSH service. Cowrie logs all:
- SSH connection attempts
- Submitted credentials
- Commands typed in the fake shell
- File download attempts

Any attacker probing the network who connects to port 22 on `192.168.56.101` is silently logged by Cowrie without alerting them.

---

## 📋 Architecture Summary

| Layer | Component | VM | Function |
|---|---|---|---|
| **Offensive** | Nmap, Metasploit, Browser | Kali `102` | Attack generation & recon |
| **Target** | DVWA, Apache | DVWA `110` | Vulnerable web app |
| **Defence** | ModSecurity WAF | DVWA `110` | Attack blocking (403) |
| **Logging** | Filebeat → ES | DVWA→ELK | Log shipping pipeline |
| **Monitoring** | Kibana Dashboards | ELK `112` | SIEM visualisation |
| **Deception** | Cowrie Honeypot | Honeypot `101` | Attacker credential capture |

---

## 🔐 Key Security Controls Implemented

| Control | Implementation | Status |
|---|---|---|
| WAF (XSS blocking) | ModSecurity Rule ID:1001 | ✅ Active |
| WAF (SQLi blocking) | ModSecurity Rule ID:1002 | ✅ Active |
| Log centralisation | Filebeat → Elasticsearch | ✅ Active |
| SIEM dashboards | Kibana — 4 panels | ✅ Active |
| SSH honeypot | Cowrie on port 22 | ✅ Active |
| Network isolation | VirtualBox Host-Only | ✅ Active |

---

## 🧰 Full Technology Stack

| Category | Tools |
|---|---|
| **Attack** | Kali Linux · Nmap · Metasploit Framework |
| **Target App** | DVWA (PHP/MySQL) · Apache 2.4.52 |
| **WAF** | ModSecurity 2.x · OWASP CRS |
| **Log Shipping** | Filebeat |
| **SIEM** | Elasticsearch · Kibana |
| **Honeypot** | Cowrie SSH Honeypot |
| **Virtualisation** | VirtualBox · Host-Only Adapter |

---

## 📁 Repository Structure

```
📦 cybersecurity-homelab/
├── 📄 README.md
├── 📄 index.html
├── 📄 INCIDENT_RESPONSE_REPORT.docx
└── 📁 screenshots/
    ├── Lab_Network_Architecture.png
    ├── kali_attacker_ip_address.png
    ├── DVWA__Ubuntu__ip_address.png
    ├── Apache_HTTP_Server_successfully_running_on_DVWA_server.png
    ├── ELK_Server__Ubuntu__ip_address.png
    ├── Honeypot__Cowrie__ip_address.png
    ├── nmpa_scan.png
    ├── Modsecurity_Enabled.png
    ├── DVWA_XSS_Configured_WAF_rule_file.png
    └── DVWA_SQL_config_WAF_rule_file.png
```

---

## ⚠️ Disclaimer

> All activities were conducted in a **fully isolated VirtualBox Host-Only virtual lab**. No external networks, production systems, or third-party infrastructure were accessed. Strictly for educational and skill-development purposes.

---

## 👤 Skills Demonstrated

- Multi-VM lab design and network architecture
- Service enumeration (Nmap)
- WAF deployment and custom rule writing (ModSecurity)
- Log shipping pipeline (Filebeat → Elasticsearch)
- SIEM dashboard construction (Kibana)
- Honeypot deployment and deception strategy (Cowrie)
- Incident response documentation

---

*⭐ This project consolidates offensive, defensive, and monitoring security disciplines into a single integrated lab environment.*
