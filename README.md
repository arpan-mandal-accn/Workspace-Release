<div align="center">

# 🪄 GenWizard Secure Workspace

### Packages &amp; Distribution

**The on-prem Windows automation platform** - author, schedule, and run
Python · PowerShell · VBScript at scale, from a clean dashboard, with team-scoped
access, Active Directory sign-in, desktop-automation runners and governed deployment.

<br/>

![Version](https://img.shields.io/badge/version-2.0.0-6D28D9?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Python](https://img.shields.io/badge/python-3.11%20|%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Packages](https://img.shields.io/badge/packages-AES--256-16A34A?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)

![FastAPI](https://img.shields.io/badge/FastAPI-async-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-aioodbc-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![WebSocket](https://img.shields.io/badge/runners-WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![IIS](https://img.shields.io/badge/HTTPS-IIS%20reverse%20proxy-5C2D91?style=flat-square&logo=microsoft&logoColor=white)
![Distribution](https://img.shields.io/badge/distribution-internal%20only-EA580C?style=flat-square)

</div>

---

> 🔐 **All archives are AES-256 encrypted.** [Contact the maintainer](#-contact) for the distribution password.

<br/>

## 📖 About

**GenWizard Secure Workspace** is a self-hosted automation control platform for enterprise Windows
environments. Teams register, organize, run, schedule, and monitor automations from a web dashboard
or a REST API - with role-based access, AD sign-in, failure alerting, and full run history.
Desktop-automation runners execute GUI scripts in a real interactive session, and platform backups
restore on the same or a new server. Version 2.0 adds **Deployment**: Genwizard agents and Workspace
tools move from dev to prod as versioned packages in GitHub, after an automated **code review** and an
approval.

<table>
<tr>
<td width="50%" valign="top">

### 🧩 Automation
- 📂 Scripts in a **nested folder tree** with a Monaco editor
- ⚡ Priority queue + worker pool, timeouts, retries, artifacts
- 🖥️ **Desktop runners** - Normal (console auto-login) &amp; RDP
- ⏰ Cron / interval / daily / weekly schedules, per-schedule **timezones**, several triggers per schedule
- 💾 **Backup & restore** - daily AES-256 backups, restorable on a new server
- 🚀 **Deployment** - packages in GitHub, code review, approval, Deploy now, full history

</td>
<td width="50%" valign="top">

### 🔐 Security &amp; access
- 👥 **Teams &amp; RBAC** - 5 roles, capability-based, folder-scoped
- 🪪 **Active Directory** sign-in, provisioning, group→role sync
- 🔑 Team-scoped **API keys** + HMAC-signed callbacks, run limits per key and per script
- ✉️ Allowed recipients for **script email**, notifications, first-login T&amp;C gate

</td>
</tr>
</table>

<br/>

## 🧱 Architecture

| Layer | Stack |
|:--|:--|
| 🚀 **API / server** | FastAPI (async), single uvicorn process |
| 🗄️ **Database** | SQL Server via `aioodbc` - database `secure_workspace` |
| 🎨 **Frontend** | Vanilla JS + HTML, Monaco editor |
| 🔑 **Auth** | Cookie sessions + AD/LDAP + API keys |
| 🖥️ **Desktop runners** | Outbound-WebSocket agent - LocalSystem service, Win32 token APIs |
| 🧬 **Schema** | Model-driven, **additive-only** - never drops data |

<br/>

## 📦 Downloads

> Latest release: **[v2.0.0](v2.0.0/)** · released 2026-12-25

> ⚠️ **Check this before you upgrade to 2.0.0.**
>
> **A server or device installed before the rename (1.6.x) is moved once with the migration
> scripts**: `setup\migrate.ps1` on the server, `migrate-agent.ps1` on each desktop device. Snapshot
> the server first and try it on dev first.
>
> **Update mail and ticket rules:** email subjects now start with `[Secure Workspace]`, ServiceNow
> incidents with `Secure Workspace:`.
>
> Full detail in the **[v2.0.0 notes](v2.0.0/)**.

| Package | Size | Use it to |
|:--|--:|:--|
| 🟣 **`SecureWorkspace-2.0.0-Setup.zip`** | ~66 MB | **Install a fresh server** - bundles the Python 3.12 wheelhouse, fully offline (guide in `setup\INSTALL.html`) |
| 🟡 **`SecureWorkspace-2.0.0-patch.zip`** | ~13.7 MB | **Migrate a 1.6.x server** (`setup\migrate.ps1`) or **update a Secure Workspace server** (`setup\update.ps1`) |
| 🟢 **`SecureWorkspace-Agent-2.0.0.zip`** | ~38 MB | **Install a desktop runner** on a device - bundles its own offline wheelhouse |
| ⚪ **`SecureWorkspace-Agent-2.0.0-patch.zip`** | ~4 MB | **Migrate a 1.6.x device** (`migrate-agent.ps1`) or **update an installed agent** (`update-agent.ps1`) |

<br/>

## 🚀 Quick start

<details open>
<summary><b>🟣 Fresh server install</b></summary>

```powershell
# Extract SecureWorkspace-2.0.0-Setup.zip (7-Zip → enter password), then elevated:
cd SecureWorkspace
.\setup\install.ps1
```
Installs to `C:\Program Files\Secure Workspace` + `C:\ProgramData\Secure Workspace`, registers
the `SecureWorkspace` service + SYSTEM watchdog, and optionally sets up HTTPS via IIS.
Dashboard: `https://<host>/dashboard/`.
</details>

<details>
<summary><b>🔵 Migrate a server installed before the rename (1.6.x)</b></summary>

```powershell
# Snapshot the machine first. Extract the Setup or patch zip, then elevated:
cd SecureWorkspace
.\setup\migrate.ps1
```
Checks first and changes nothing if a check fails. Then it backs up the config and the database,
moves the folders, renames the tasks, firewall rules, IIS site, database and SQL login, installs
2.0.0 and verifies the result. Rollback steps are in `setup\SETUP_GUIDE.md`.
</details>

<details>
<summary><b>🟡 Patch an existing Secure Workspace server</b></summary>

```powershell
# Already running Secure Workspace? Extract the patch zip, then elevated:
cd SecureWorkspace
.\setup\update.ps1
```
In-place code overlay. Stops the service, overwrites the app code (nothing deleted), previews the
additive schema migration, takes a copy-only database backup when something is pending, applies and
verifies it, re-registers the SYSTEM watchdog, restarts.
</details>

<details>
<summary><b>🟢 Install a desktop runner</b></summary>

```powershell
cd SecureWorkspace-Agent
.\install.ps1 -ServerUrl https://your-server -EnrollToken rre_xxx
```
Installs the `SecureWorkspaceAgent` LocalSystem service (auto-start, auto-restart). The device
appears **online** in the server's Devices page within seconds.
</details>

<details>
<summary><b>⚪ Migrate or update an installed agent</b></summary>

```powershell
cd SecureWorkspace-Agent-patch
.\migrate-agent.ps1        # once, on a device installed before the rename (1.6.x)
.\update-agent.ps1         # later updates; add -Deps if requirements.txt changed
```
`migrate-agent.ps1` moves the agent to the new folders and service name and keeps the enrollment.
`update-agent.ps1` stops the service, overlays only the Python source, restarts.
</details>

<br/>

## 🗂️ Extracting

Windows Explorer can't open AES-256 zips. Use **[7-Zip](https://www.7-zip.org)**:

```text
Right-click the zip → 7-Zip → Extract Here → enter the password
```

<br/>

## 💻 Platform requirements

| Component | Requirement |
|:--|:--|
| 🪟 OS | Windows Server 2016+ or Windows 10/11 (64-bit) |
| 🐍 Python | 3.11 / 3.12 (bundled offline in Setup) |
| 🗄️ Database | SQL Server (any edition) + ODBC Driver 17/18 |
| 🌐 IIS | Optional - only for HTTPS (URL Rewrite + ARR, downloaded from Microsoft) |
| 🖥️ Runner device | Windows 10/11, Python 3.9-3.13, pywin32 |
| 🖧 FreeRDP | Only for the RDP deployment type |

<br/>

---

<div align="center">

## 📬 Contact

**This repository is for internal distribution only.**
Packages are encrypted and not intended for public use.

Reach out for the zip password or any deployment questions:

**Arpan Mandal**
[![Email](https://img.shields.io/badge/arpan.mandal@accenture.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:arpan.mandal@accenture.com)

<sub>GenWizard Secure Workspace 2.0.0 · Windows / on-prem · FastAPI + SQLAlchemy (SQL Server) + vanilla-JS dashboard</sub>

</div>
