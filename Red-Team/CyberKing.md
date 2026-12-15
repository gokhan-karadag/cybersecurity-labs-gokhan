# CyberKing

- **Classification:** Internal — Confidential
- **Engagement Type:** Black-box Penetration Test (CTF Simulation)
- **Target:** `MACHINE_IP`
- **Tester:** CyberKing
- **Date:** December 15, 2026

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Scope & Methodology](#2-scope--methodology)
- [3. Technical Findings](#3-technical-findings)
  - [3.1 Reconnaissance & Service Enumeration](#31-reconnaissance--service-enumeration)
  - [3.2 Web Application Enumeration](#32-web-application-enumeration)
  - [3.3 Sensitive Data Exposure — Backup Archive Analysis](#33-sensitive-data-exposure--backup-archive-analysis)
  - [3.4 Credential Harvesting — BorgBackup Repository Extraction](#34-credential-harvesting--borgbackup-repository-extraction)
  - [3.5 Initial Access — SSH Authentication](#35-initial-access--ssh-authentication)
  - [3.6 Privilege Escalation — Sudo Misconfiguration / Command Injection](#36-privilege-escalation--sudo-misconfiguration--command-injection)
- [4. Risk Summary](#4-risk-summary)
- [5. Remediation Recommendations](#5-remediation-recommendations)
- [6. Conclusion](#6-conclusion)
- [7. Lab Questions & Answers](#7-lab-questions--answers)

---

## 1. Executive Summary

This assessment on `MACHINE_IP` identified chained misconfigurations—starting from an exposed backup archive (`archive.tar`) and leaked hash, leading to plaintext credentials and a `NOPASSWD` `sudo` script—enabling full compromise up to `root`.

| # | Finding | Risk Level |
| :- | :--- | :---: |
| 1 | Unauthenticated access to `archive.tar` over HTTP | High |
| 2 | Exposed password hash in configuration file | High |
| 3 | Weak password vulnerable to dictionary attack | Medium |
| 4 | Plaintext credentials stored on filesystem | High |
| 5 | Unsanitized command execution via `sudo` script | Critical |

Chained configuration flaws turned multiple moderate/high issues into full system compromise.

[Back to Table of Contents](#table-of-contents)

---

## 2. Scope & Methodology

Executed across five PTES phases: reconnaissance/enumeration, vulnerability analysis, initial access, privilege escalation, and remediation reporting.

[Back to Table of Contents](#table-of-contents)

---

## 3. Technical Findings

### 3.1 Reconnaissance & Service Enumeration

Port and service discovery identified two open TCP ports: `22` (`ssh`) and `80` (`http`).

```bash
nmap -p- -sV -T4 -oN fullscan MACHINE_IP
```

| Port | Protocol | Service | Notes |
| :--- | :--- | :--- | :--- |
| `22` | TCP | `ssh` | Remote access service |
| `80` | TCP | `http` | Web application service |

> **Assessment:** HTTP (`80/tcp`) served as the primary initial entry surface.

[Back to Table of Contents](#table-of-contents)

---

### 3.2 Web Application Enumeration

Directory review identified `/admin/` (with `/admin/admin.html` referencing candidate users and `archive.tar` / `music_archive`) and `/etc/` exposure.

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

> **Assessment:** Exposed paths and archive clues guided subsequent backup and credential review.

[Back to Table of Contents](#table-of-contents)

---

### 3.3 Sensitive Data Exposure — Backup Archive Analysis

Extracting `archive.tar` revealed a BorgBackup repository structure, while `/etc/squid/squid.conf` contained an `$apr1$` hash for `music_archive` susceptible to offline dictionary testing.

```bash
tar -xvf archive.tar
```

> **Assessment:** Leaked hashes and weak passphrases undermined backup confidentiality.

[Back to Table of Contents](#table-of-contents)

---

### 3.4 Credential Harvesting — BorgBackup Repository Extraction

Extracting the repository exposed plaintext credentials for `alex` in `/home/alex/Documents/note.txt`.

```bash
borg extract /path/to/final_archive::music_archive
```

> **Assessment:** Plaintext credentials inside backups allow single-layer compromise to cascade.

[Back to Table of Contents](#table-of-contents)

---

### 3.5 Initial Access — SSH Authentication

Authenticated via SSH as `alex` and retrieved `user.txt` (`flag{1_hop3_y0u_ke3p_th3_arch1v3s_saf3}`).

```bash
ssh alex@MACHINE_IP
```

- **Status:** Successful (*Initial Access*).

[Back to Table of Contents](#table-of-contents)

---

### 3.6 Privilege Escalation — Sudo Misconfiguration / Command Injection

`sudo -l` showed `NOPASSWD` execution of `/etc/mp3backups/backup.sh` as `root`, where `-c` input lacked sanitization, allowing privilege escalation and retrieval of `root.txt` (`flag{Than5s_f0r_play1ng_H0p£_y0u_enJ053d}`).

> **Assessment:** Unsanitized privileged script execution enabled full `root` access.

[Back to Table of Contents](#table-of-contents)

---

## 4. Risk Summary

| Finding | Impact | Exploitability | Overall Risk |
| :--- | :--- | :--- | :---: |
| Unauthenticated `archive.tar` access | High | Easy | High |
| Exposed password hash | High | Easy | High |
| Weak password | Medium | Easy | Medium |
| Plaintext credentials | High | Medium | High |
| Unsanitized `sudo` script execution | Critical | Easy | Critical |

[Back to Table of Contents](#table-of-contents)

---

## 5. Remediation Recommendations

| # | Recommendation | Description |
| :- | :--- | :--- |
| 1 | **Web Hardening** | Restrict `/admin/` and block web access to `/etc` and backup archives. |
| 2 | **Secrets Management** | Remove hashes and plaintext credentials from configs/files; use a secrets manager. |
| 3 | **Password & Auth Controls** | Enforce strong passwords and enable MFA where supported. |
| 4 | **Sudo & File Hardening** | Avoid `NOPASSWD` arbitrary command inputs, enforce strict argument validation, and restrict file permissions. |
| 5 | **Patching & Logging** | Keep services patched and monitor `sudo`, auth, and sensitive path access. |

[Back to Table of Contents](#table-of-contents)

---

## 6. Conclusion

Chained misconfigurations across web exposure, credential handling, and privileged scripts led to full compromise, highlighting the value of defense in depth and least privilege.

[Back to Table of Contents](#table-of-contents)

---

## 7. Lab Questions & Answers

| Question | Answer |
| :--- | :--- |
| Scan the machine, how many ports are open? | `2` |
| What service is running on port 22? | `ssh` |
| What service is running on port 80? | `http` |
| What is the user.txt flag? | `flag{1_hop3_y0u_ke3p_th3_arch1v3s_saf3}` |
| What is the root.txt flag? | `flag{Than5s_f0r_play1ng_H0p£_y0u_enJ053d}` |

[Back to Table of Contents](#table-of-contents)

---

<sub>Prepared by CyberKing — for authorized security assessment and educational purposes only.</sub>[cite: 6]

- **Classification:** Internal — Confidential
- **Engagement Type:** Black-box Penetration Test (CTF Simulation)
- **Target:** `MACHINE_IP`
- **Tester:** CyberKing
- **Date:** December 15, 2026

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Scope & Methodology](#2-scope--methodology)
- [3. Technical Findings](#3-technical-findings)
  - [3.1 Reconnaissance & Service Enumeration](#31-reconnaissance--service-enumeration)
  - [3.2 Web Application Enumeration](#32-web-application-enumeration)
  - [3.3 Sensitive Data Exposure — Backup Archive Analysis](#33-sensitive-data-exposure--backup-archive-analysis)
  - [3.4 Credential Harvesting — BorgBackup Repository Extraction](#34-credential-harvesting--borgbackup-repository-extraction)
  - [3.5 Initial Access — SSH Authentication](#35-initial-access--ssh-authentication)
  - [3.6 Privilege Escalation — Sudo Misconfiguration / Command Injection](#36-privilege-escalation--sudo-misconfiguration--command-injection)
- [4. Risk Summary](#4-risk-summary)
- [5. Remediation Recommendations](#5-remediation-recommendations)
- [6. Conclusion](#6-conclusion)

---

## 1. Executive Summary

This assessment on `MACHINE_IP` identified a chained set of misconfigurations—starting with an exposed backup archive (`archive.tar`) and a leaked hash, leading to plaintext credentials and a `NOPASSWD` `sudo` script—that enabled full compromise up to `root`.

| # | Finding | Risk Level |
| :- | :--- | :---: |
| 1 | Unauthenticated access to a sensitive backup archive (`archive.tar`) over the web server | High |
| 2 | Plaintext exposure of a password hash inside a configuration file | High |
| 3 | Weak password policy (hash vulnerable to dictionary attack) | Medium |
| 4 | Plaintext credentials stored on the filesystem | High |
| 5 | Script allowing unsanitized command execution via `sudo` configuration | Critical |

These findings illustrate how lower- and medium-severity misconfigurations can combine into a full system compromise when chained together.

[Back to Table of Contents](#table-of-contents)

---

## 2. Scope & Methodology

The assessment was carried out across five phases aligned with the PTES methodology:

1. **Reconnaissance & Enumeration:** Open port and service discovery, along with web directory enumeration.
2. **Vulnerability Identification:** Analysis of accessible files and system configurations.
3. **Exploitation:** Credential retrieval and *Initial Access*.
4. **Post-Exploitation:** *Privilege Escalation* and impact validation.
5. **Reporting & Remediation:** Documentation of findings and actionable remediation guidance.

[Back to Table of Contents](#table-of-contents)

---

## 3. Technical Findings

### 3.1 Reconnaissance & Service Enumeration

A full port and service scan was performed against the target host:

```bash
nmap -p- -sV -T4 -oN fullscan MACHINE_IP
```

Alternatively, a scan with default scripts and verbose output can be run as follows:

```bash
nmap -Pn -p- -sC -sV MACHINE_IP -vvv -oA nmap_full
```

| Port | Protocol | Service | Notes |
| :--- | :--- | :--- | :--- |
| `22` | TCP | SSH (OpenSSH) | Remote authentication service |
| `80` | TCP | HTTP (Apache) | Web application service |

> **Assessment:** Given the minimal exposed service footprint, the HTTP service (`80/tcp`) was evaluated as the primary initial entry vector.

[Back to Table of Contents](#table-of-contents)

---

### 3.2 Web Application Enumeration

Directory enumeration was conducted to identify hidden paths and resources on the web server:

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

Additional scan examples:

```bash
gobuster dir -u http://MACHINE_IP -w /usr/share/wordlists/dirb/common.txt
dirb http://MACHINE_IP
```

Identified paths and source inspection findings:

- `/admin/` — Administrative area accessible without authentication; inspecting `/admin/admin.html` revealed candidate usernames (`Josh`, `Adam`, `Alex`), an accessible `archive.tar` file, and a reference to `music_archive`.
- `/etc/` — System configuration directory exposed/browsable over HTTP.

> **Assessment:** Exposure of administrative paths along with user and archive hints provided direct leads for subsequent credential and backup analysis.

[Back to Table of Contents](#table-of-contents)

---

### 3.3 Sensitive Data Exposure — Backup Archive Analysis

The accessible `archive.tar` file was retrieved and extracted for inspection:

```bash
tar -xvf archive.tar
```

The extracted structure (`config`, `README`, `nonce`, `hints.*`, `integrity.*`, `index.*`, `data/`) matches a BorgBackup repository layout. In addition, an `$apr1$` (MD5-crypt) password hash for `music_archive` was found inside `/etc/squid/squid.conf`.

Standard offline dictionary cracking tools can be used for hash analysis:

```bash
john passwd --wordlist=/usr/share/wordlists/rockyou.txt
hashcat --force -m 1600 -a 0 hash rockyou.txt
```

> **Assessment:** Leaving a password hash in a service configuration file alongside a weak password present in common wordlists turned repository access into a significant security weakness.

[Back to Table of Contents](#table-of-contents)

---

### 3.4 Credential Harvesting — BorgBackup Repository Extraction

Using the recovered repository passphrase, the BorgBackup archive was extracted:

```bash
sudo apt install borgbackup
borg extract /path/to/final_archive::music_archive
```

Inspecting `/home/alex/Documents/note.txt` within the extracted files revealed plaintext credentials for the `alex` account.

> **Assessment:** Storing plaintext credentials—even inside an encrypted backup archive—means breaching a single layer can compromise additional accounts.

[Back to Table of Contents](#table-of-contents)

---

### 3.5 Initial Access — SSH Authentication

Authenticated remote access was established via SSH using the recovered user credentials:

```bash
ssh alex@MACHINE_IP
```

User-level access was confirmed and the user flag (`flag{1_hop3_y0u_ke3p_th3_arch1v3s_saf3}`) was retrieved.

- **Status:** Successful (*Initial Access* — evaluated under *Valid Accounts*).

[Back to Table of Contents](#table-of-contents)

---

### 3.6 Privilege Escalation — Sudo Misconfiguration / Command Injection

`sudo` privileges were reviewed to identify potential privilege escalation paths:

```bash
sudo -l
```

The output showed that `alex` can run `/etc/mp3backups/backup.sh` as `root` on `cyborg` without a password (`NOPASSWD`). Code review indicated that input passed via `-c` could be evaluated as a command without proper sanitization.

Exploitation proof of concept:

```bash
sudo /etc/mp3backups/backup.sh -c "chmod +s /bin/bash"
bash -p
cat /root/root.txt
```

`root` privileges were confirmed and `flag{Than5s_f0r_play1ng_H0p£_y0u_enJ053d}` was retrieved.

- **Status:** Successful (*Privilege Escalation* — evaluated under *Abuse Elevation Control Mechanism*).

[Back to Table of Contents](#table-of-contents)

---

## 4. Risk Summary

| Finding | Impact | Exploitability | Overall Risk |
| :--- | :--- | :--- | :---: |
| Unauthenticated accessible backup archive | High | Easy | High |
| Password hash exposed in configuration file | High | Easy | High |
| Weak password (present in wordlist) | Medium | Easy | Medium |
| Plaintext credential storage | High | Medium | High |
| Command injection in `sudo` script | Critical | Easy | Critical |

[Back to Table of Contents](#table-of-contents)

---

## 5. Remediation Recommendations

| # | Recommendation | Description |
| :- | :--- | :--- |
| 1 | **Web Server Hardening** | Enforce authentication and access restrictions on sensitive areas such as `/admin/`, and block HTTP access to system directories like `/etc`. |
| 2 | **Credential Management** | Do not store password hashes or plaintext credentials in configuration or backup files; use a centralized secrets management solution. |
| 3 | **Password Policy** | Enforce strong password length and complexity standards, and enable multi-factor authentication (MFA) wherever supported. |
| 4 | **Sudo Configuration** | Avoid allowing arbitrary command input in scripts run with `NOPASSWD`; strictly validate or allowlist arguments. |
| 5 | **File Permissions** | Apply least-privilege permissions (`chmod 750` / `root:root`) to privileged scripts and directories, and audit `sudoers` rules regularly. |
| 6 | **Patch Management** | Keep the operating system, Apache, and OpenSSH up to date with timely security patches. |
| 7 | **Monitoring & Logging** | Centralize logging and alerting for `sudo` execution, authentication events, and access to sensitive directories. |

[Back to Table of Contents](#table-of-contents)

---

## 6. Conclusion

This simulation demonstrates how seemingly isolated configuration and credential weaknesses can chain together into a full system compromise. Applying *defense in depth* and *least privilege* consistently across layers significantly reduces exposure to similar attack paths.

[Back to Table of Contents](#table-of-contents)

---

<sub>Prepared by CyberKing — for authorized security assessment and educational purposes only.</sub>
