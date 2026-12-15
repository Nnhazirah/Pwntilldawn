<div align="center">

<img src="assets/pwntilldawn-captured.png" alt="Merry-Go-Round has fallen" width="760">

# 🐉 MERRY-GO-ROUND

**PwnTillDawn · Boot2Root · Linux**

[![Flags](https://img.shields.io/badge/flags-4%2F4%20captured-e63946?style=for-the-badge&logo=target&logoColor=white)](#-flags)
[![Target](https://img.shields.io/badge/target-10.150.150.100-1f3864?style=for-the-badge&logo=linux&logoColor=white)](https://www.pwntilldawn.com/)
[![Root](https://img.shields.io/badge/access-root%20shell-2ea043?style=for-the-badge&logo=gnubash&logoColor=white)](#-privilege-pivot)
[![Status](https://img.shields.io/badge/status-pwned-000000?style=for-the-badge&logo=kalilinux&logoColor=white)](#)

`recon` ▸ `enumeration` ▸ `source disclosure` ▸ `cookie forgery` ▸ `command injection` ▸ `lateral movement` ▸ `root`

</div>

---

## ⚡ TL;DR

> One IP address in, four flags and a root shell out.

A deliberately vulnerable Linux box on the **PwnTillDawn** battlefield. The whole chain is a lesson in trusting the client: a debug traceback leaked the source, a pile of token services leaked credentials, and the role cookie that decided who was an admin was a plain SHA-256 hash anyone could compute.

```text
debug disclosure  ──▶  JWT credentials  ──▶  cookie forgery  ──▶  command injection
                                                                        │
                        root  ◀──  sudo NOPASSWD  ◀──  happy  ◀──  twinkle
```

---

## 🎯 Target

| | |
| :--- | :--- |
| **IP** | `10.150.150.100` |
| **Hostname** | `merry-go-round` |
| **OS** | Ubuntu 18.04.4 LTS |
| **Kernel** | `4.15.0-101-generic` |
| **Services** | `22/tcp` SSH · `80/tcp` Apache · `5000/tcp` Werkzeug · `8xxx/tcp` token services |
| **Users** | `happy` (uid 1000) · `twinkle` (uid 1001) |

---

## 🧭 Attack Path

<img src="assets/attack-flow.png" alt="Attack flow" width="100%">

| # | Step | What we found |
| :-: | :--- | :--- |
| 01 | Reconnaissance | `nmap` → SSH, Apache, **Werkzeug dev server on 5000**, a cluster of token ports |
| 02 | Web enumeration | `/landing` and `/console` - the Werkzeug debugger behind a PIN |
| 03 | Information disclosure | malformed `POST` → full traceback → **`app.py` source leaked** |
| 04 | Credential discovery | JWTs on `8xxx` → **`john : POjvr8RJwxwujKSe`** |
| 05 | Authorization bypass | `role = sha256(username:role)` → forge admin → **FLAG73, FLAG74** |
| 06 | Command injection | `target=127.0.0.1; id` → shell as **twinkle** → **FLAG76** |
| 07 | Local enumeration | `find / -writable` → **`/var/www/html` is `777`** |
| 08 | Lateral movement | PHP shell in the web root → shell as **happy** |
| 09 | Privilege escalation | `sudo -l` → **`(ALL) NOPASSWD: ALL`** → root → **FLAG75** |

---

## 🚩 Flags

| Flag | Access level | Value |
| :--- | :--- | :--- |
| 🟥 **FLAG73** | web user role | `26ABDA36DFAE4CBA32ADB2DD5B53EFCFC60875C4` |
| 🟧 **FLAG74** | web admin role | `BCE09F9895DED436359E935D0F77B1CDAE3CBC02` |
| 🟨 **FLAG75** | root | `384FA60682220A6AAA314E6A03059215D34A2225` |
| 🟩 **FLAG76** | shell as twinkle | `342E17655889D42D4B90E3985BFFB53E6D2EE36F` |

---

## 🔐 Privilege Pivot

<img src="assets/privilege-pivot.png" alt="Privilege pivot" width="100%">

| Hop | Technique |
| :--- | :--- |
| `web app` → `twinkle` | OS command injection in `os.popen("ping -c1 " + target)` |
| `twinkle` → `happy` | world-writable web root (`777`) + PHP web shell, Apache runs as `happy` |
| `happy` → `root` | passwordless sudo: `(ALL) NOPASSWD: ALL` |

---

## 📄 Deliverables

| File | What it is |
| :--- | :--- |
| [`docs/VA_Evidence_Report_MerryGoRound.docx`](docs/VA_Evidence_Report_MerryGoRound.docx) | Full evidence report - every command and output, findings with CVSS, recommendations |
| [`terminal/kali_merry_go_round.bat`](terminal/kali_merry_go_round.bat) | Kali-styled terminal replay of the engagement (press Enter to step through) |
| [`assets/attack-flow.png`](assets/attack-flow.png) | Attack flow diagram |
| [`assets/privilege-pivot.png`](assets/privilege-pivot.png) | Privilege pivot diagram |

---

## 🛠️ Tooling

```bash
# Kali Linux Rolling - most tools ship preinstalled
sudo apt update && sudo apt install -y nmap curl python3 python3-pip

# the only extra package used in this engagement
python3 -m pip install paramiko
```

`nmap` · `curl` · `python3` · `paramiko` · `base64` · `hashlib` · `sha256sum` · `md5sum` · a PHP one-liner

---

## 🧠 Lessons

- **Debug mode is a vulnerability.** A traceback is a file read if you look at it the right way.
- **Never trust the client with a role.** An unsigned cookie is a suggestion, not an authorization check.
- **Concatenate into a shell and you get a shell.** `os.popen("ping " + target)` is `os.popen(target)`.
- **Permissions are a chain.** `777` on a web root plus a privileged web user equals root.
- **Least privilege is not optional.** `NOPASSWD: ALL` turns one web bug into a whole-box compromise.

---

## ⚠️ Disclaimer

This work was performed against a **deliberately vulnerable lab machine** provided by the PwnTillDawn platform for training and assessment. Every technique here was used inside that authorised environment. Do not point any of it at systems you do not own or have written permission to test.

<div align="center">

`▰▰▰▰▰▰▰▰▰▰` **100%** `▰▰▰▰▰▰▰▰▰▰`

**Merry-Go-Round has fallen.**

</div>
