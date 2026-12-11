# HESK Help Desk on RHEL 9

A self-hosted IT help desk (ticketing system and knowledgebase) built from scratch on **Red Hat Enterprise Linux 9** with Apache, PHP 8.2 and MariaDB. **SELinux stays enforcing** and **firewalld stays on** for the entire build. Every component is locked down to least privilege, and every phase is verified.

> **Why this project?** Every IT department runs a ticketing system. Building one shows the core work of a Linux administrator in a single deliverable: deploying a multi-tier application, securing it at the network, file, database and SELinux levels, documenting the decisions, and proving that it works.

📄 **Full build report (24 pages, every command and the reasoning behind it):** [`docs/HESK_on_RHEL9_Build_Report.pdf`](docs/HESK_on_RHEL9_Build_Report.pdf)

---

## Contents

- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Skills Demonstrated](#skills-demonstrated)
- [Build Summary](#build-summary)
- [Security Controls](#security-controls)
- [Verification](#verification)
- [Problems I Solved](#problems-i-solved)
- [What I Would Add in Production](#what-i-would-add-in-production)
- [Repository Layout](#repository-layout)

---

## Tech Stack

| Component | Version / detail | Why this choice |
|---|---|---|
| OS | RHEL 9.9 (installed 9.3, fully patched) | Target platform for enterprise and federal Linux roles |
| Web server | Apache httpd | Default RHEL web server |
| Runtime | **PHP 8.2.36** via PHP-FPM | Chose the `php:8.2` module stream over the 8.0 default, which is no longer supported by the PHP project |
| Database | MariaDB (RHEL AppStream) | MySQL-compatible, as HESK requires; ships with RHEL |
| Application | **HESK 3.7.12** | Lightweight, free PHP help desk with a knowledgebase |
| Hypervisor | VirtualBox (bridged network) | The VM is a real host on the LAN |

| Server | Value |
|---|---|
| Hostname | `helpdesk.example.com` |
| IP | `10.0.0.30/24` (static) |
| SELinux | Enforcing |
| Open ports | 22 (SSH), 80 (HTTP) |

---

## Architecture

```
   Browser (staff / customers)
             │  HTTP :80
             ▼
 ┌──────────────────────────────────────────────┐
 │ helpdesk.example.com   10.0.0.30   RHEL 9.9  │
 │                                              │
 │  firewalld (public zone): ssh, http only     │
 │        │                                     │
 │  Apache httpd ──► PHP-FPM (user apache)      │
 │        │                │                    │
 │  hesk.conf rules    HESK 3.7.12              │
 │  deny: attachments/,    │ local socket       │
 │  cache/, install/       ▼                    │
 │                 MariaDB on 127.0.0.1:3306    │
 │                 db: hesk   user: hesk_user   │
 │                                              │
 │  SELinux: Enforcing                          │
 └──────────────────────────────────────────────┘
```

---

## Skills Demonstrated

- **System administration:** minimal install, static networking with `nmcli`, patching with `dnf`, AppStream module streams, `systemd` service management
- **SELinux:** persistent file contexts with `semanage fcontext` + `restorecon`, reading denials with `ausearch`, never disabling enforcement
- **Firewalling:** `firewalld` zones and permanent rules, opening only what is needed
- **Database administration:** secure install, unix_socket root authentication, a least-privilege application user, binding to localhost
- **Web server hardening:** blocking private paths, hiding the server version, safe config testing before reload
- **Linux permissions:** ownership and modes designed around the process that needs access
- **Troubleshooting:** 13 real problems diagnosed from their error output and fixed at the root cause
- **Version control:** Git from the first command, SSH key authentication, protected secrets with `.gitignore`

---

## Build Summary

Each phase was verified before the next one started, and committed to Git as it was completed.

### Phase 1: Server setup and version control
- RHEL 9 **minimal install**: fewer packages means less to patch and less exposed to attack.
- **Static IP** with `nmcli` (`ipv4.method manual`). A DHCP lease can change after a reboot and break access.
- Git configured with the **GitHub no-reply email**, so the personal address stays out of public history.
- Per-machine **ed25519 SSH key** for GitHub; repository created on GitHub and **cloned**, which sets up the remote and branch tracking automatically.

### Phase 2: System update and web stack
- **Patched 9.3 → 9.9 before installing anything**, so the application is not deployed on top of known vulnerabilities.
- Enabled **PHP 8.2** as a module stream *before* installing, so no reinstall was needed later.
- Installed Apache, PHP-FPM, MariaDB and the required PHP extensions (`mysqlnd`, `mbstring`, `gd`, `xml`).
- Tested each layer separately: Apache, PHP through Apache, MariaDB, loaded PHP modules.
- Recorded exact package versions in [`docs/package-versions.txt`](docs/package-versions.txt).

### Phase 3: Securing MariaDB
- **Bound MariaDB to `127.0.0.1`** even though the firewall already blocks 3306. If the firewall were ever misconfigured, the database would still be unreachable from the network (defense in depth).
- Ran `mysql_secure_installation`: removed anonymous users and the test database, disallowed remote root. Kept **unix_socket** authentication for root, so there is no root password to steal.
- Created the `hesk` database (`utf8mb4`) and **`hesk_user`@`localhost`** with privileges on `hesk.*` only, using a randomly generated password.

### Phase 4: Deploying HESK
- Inspected the archive before extracting, and extracted **directly** into `/var/www/html` so files received the correct SELinux label (moved files keep their old label).
- **Ownership `root:apache`, folders `750`, files `640`.** The web server can read the code but not change it, and other users get no access at all.
- Only three paths made writable: `attachments/`, `cache/`, and the settings file (temporarily, for the installer).
- **SELinux:** `httpd_sys_rw_content_t` on exactly those paths with `semanage fcontext` + `restorecon`. Unix permissions and SELinux are separate gates, and both must allow a write.
- **Found a gap:** HESK protects its private folders with `.htaccess`, but RHEL's Apache uses `AllowOverride None`, so those files are **ignored**. Customer uploads were directly downloadable. Fixed in [`configs/hesk.conf`](configs/hesk.conf) with `Require all denied`, plus `ServerTokens Prod` to hide the Apache version.

### Phase 5: Firewall, installer, lockdown
- Opened **only `http`** in firewalld (permanent + reload). Port 3306 stays closed.
- Ran the HESK web installer with the least-privilege database account and a non-default admin username.
- **Deleted the installer**, and blocked its path in Apache in case an upgrade ever restores it.
- **Made the settings file read-only** at both levels (`chmod 640` + removed its SELinux rw rule), because it now contains the database password.

### Phase 6: Reboot test and final review *(in progress)*
- Reboot to prove every setting survives a restart, review default firewall services, final SELinux and port audit.

---

## Security Controls

| Layer | Control | Threat it addresses |
|---|---|---|
| OS | Minimal install, patched to RHEL 9.9 | Unneeded software, known vulnerabilities |
| Network | firewalld: only `ssh` and `http` | Direct attacks on internal services |
| Database network | MariaDB bound to `127.0.0.1` | Exposure if the firewall is misconfigured |
| Database accounts | unix_socket root, no anonymous users, `hesk_user` limited to `hesk.*` | Credential guessing, access to other data |
| Files | `root:apache`, `750`/`640`, three writable paths | Code tampering through an application bug |
| SELinux | Enforcing; rw label only on `attachments/` and `cache/` | A compromised web process writing elsewhere |
| Apache | Deny `attachments/`, `cache/`, `install/`; version hidden | Direct download of private uploads, fingerprinting |
| Application | Installer removed, settings read-only, non-default admin name | Reinstallation attack, config tampering |
| Source control | `.gitignore` for settings and SQL dumps, no-reply email | Leaking credentials or personal data |

---

## Verification

| Test | Result | What it proves |
|---|---|---|
| `getenforce` | `Enforcing` | SELinux was never disabled |
| `ss -tlnp \| grep 3306` | `127.0.0.1:3306` | Database is not on the network |
| `mysql -u hesk_user -e "SHOW DATABASES"` | `hesk`, `information_schema` only | Least privilege: other databases are invisible |
| `mysql -u hesk_user -h 10.0.0.30` | `ERROR 2002 Can't connect` | Network connections to the database are impossible |
| `ls` inside the web root as a normal user | `Permission denied` | Other accounts cannot read HESK or its config |
| `curl http://10.0.0.30/hesk/` (from another machine) | `200` | App reachable through the firewall |
| `curl .../hesk/attachments/` | `403` | Private uploads blocked |
| `curl .../hesk/install/` | `404` | Installer removed |
| `curl -I` server header | `Server: Apache` | No version disclosed |
| Settings file | `-rw-r-----` `httpd_sys_content_t` | Read-only at both permission levels |
| Upload a ticket attachment | Saved, owned by `apache`, labeled `httpd_sys_rw_content_t` | SELinux rw context works in real use |
| `ausearch -m avc -ts today` | `<no matches>` | **Zero SELinux denials during the whole install** |

<!--
Screenshots: once uploaded to docs/screenshots/, uncomment and adjust:
![Ticket submitted](docs/screenshots/01-ticket-form.png)
![Admin dashboard](docs/screenshots/03-admin-dashboard.png)
![Attachments blocked](docs/screenshots/05-attachments-403.png)
-->

---

## Problems I Solved

The full table of all 13 issues is in the [build report](docs/HESK_on_RHEL9_Build_Report.pdf). Highlights:

| Symptom | Root cause | Fix |
|---|---|---|
| `dnf update`: *nothing provides python3 = 3.9.25-17.el9_9.1* | Repository metadata cached ~10 hours, out of sync | `dnf clean all && dnf makecache`. Tried the simplest fix before workarounds like `--nobest` |
| `semanage fcontext -l -C` showed `/var/www/hesk/cache` and no rule for the settings file | Path typo (missing `html/`); `semanage` doesn't check that paths exist | Deleted the bad rule with `-d`, re-added correct rules, `restorecon -Rv`. Now I verify both the policy and the files (`ls -Z`) |
| Customer uploads directly downloadable (`200`) | RHEL's `AllowOverride None` makes HESK's `.htaccess` protection ineffective | `Require all denied` in `/etc/httpd/conf.d/hesk.conf` → `403` |
| `git push`: *GH007: would publish a private email address* | Commits contained a private Gmail address | Switched to the GitHub no-reply address and rewrote the commits with `git rebase --root --exec "git commit --amend --no-edit --reset-author"` |
| `unzip -l /tmp/hesk*.zip` listed 0 files | Wildcard matched three archives; `unzip` read names 2 and 3 as files to find inside the first | Removed extra archives, used the exact filename |
| `SELECT DATABASES;` → `ERROR 1064` | `SELECT` retrieves data; `SHOW` displays server metadata | `SHOW DATABASES;`. A 1064 also proved the login itself had worked (a bad login gives 1045) |

---

## What I Would Add in Production

- **HTTPS** with `mod_ssl` and an internal-CA or public certificate; HTTP redirected to HTTPS
- **Multi-factor authentication** for staff accounts (supported by HESK 3)
- **Email notifications** through my Postfix mail server lab (`setsebool -P httpd_can_sendmail on`)
- **Automated, tested backups** (`mysqldump --single-transaction` + attachments), copied off-host
- **Monitoring** of this host with Zabbix *(my next project)*
- **Ansible playbook** to rebuild the whole server repeatably
- **OpenSCAP scan** against the DISA STIG profile, remediated and documented
- **Separate database server** at scale, with 3306 allowed only from the web server

---

## Repository Layout

```
hesk-deployment/
├── README.md
├── .gitignore                         ← keeps credentials and dumps out of Git
├── configs/
│   ├── hesk.conf                      ← Apache hardening (/etc/httpd/conf.d/)
│   └── mariadb-server.cnf             ← bind-address=127.0.0.1 (/etc/my.cnf.d/)
└── docs/
    ├── HESK_on_RHEL9_Build_Report.pdf ← full build report
    ├── package-versions.txt           ← exact versions built and tested on
    └── screenshots/
```

Credentials are never committed. The database password exists only on the server and in a password manager.

---

*Built by Enoch Osei Poku, RHCSA*
