# Infinity Quest: Boot-to-Root CTF Lab

A **Capture-the-Flag virtual machine I designed and built** on Ubuntu. Players collect six themed "stones" by moving through enumeration, steganography, database access and finally **Linux privilege escalation** to root.

> MSc Cybersecurity, Dublin Business School (2025). The project was about designing a CTF: building deliberately misconfigured services that teach specific offensive and defensive concepts.

---

## Lab architecture

| Port | Service | Purpose in the challenge |
|---|---|---|
| 22 | OpenSSH | Foothold once credentials are found |
| 21 | vsftpd | Anonymous FTP misconfiguration |
| 80 | Apache | Hidden web content to enumerate |
| 3306 | MySQL | Database holding clues and a flag |
| 5000 | Flask "Sanctum" portal | Custom web app with a login-gated flag |

Built on an Ubuntu VM (VirtualBox) with multiple low-privilege player accounts and a systemd-managed Flask service.

## Challenge path

| # | Flag | Category | Concept taught |
|---|---|---|---|
| 1 | Space Stone | Web enumeration | Directory and hidden-file discovery |
| 2 | Reality Stone | FTP enumeration | Anonymous access, hidden directories |
| 3 | Mind Stone | Steganography | Data hidden inside an image (`steghide`) |
| 4 | Power Stone | Database | Weak DB credentials, data exposure |
| 5 | Time Stone | Web application | Credential reuse found in leaked notes |
| 6 | Soul Stone | **Privilege escalation** | Misconfigured SUID binary + PATH hijacking to root |

Each flag reveals a clue to the next, so players follow a realistic attack chain: recon → initial access → lateral movement → root.

## Design highlights

- **Realistic misconfigurations** instead of contrived puzzles: anonymous FTP with write access, a database reachable with weak credentials, secrets left in notes, and a custom SUID "monitoring tool" that calls a system binary by relative path.
- **Custom Flask web app** with templated pages and a login, run as an unprivileged `www-data` systemd service.
- **Layered difficulty:** early flags reward thorough enumeration, the last one needs an understanding of Linux permissions.

## Defensive lessons (blue-team view)

| Weakness built in | How to prevent it in real systems |
|---|---|
| Anonymous FTP | Disable `anonymous_enable` and prefer SFTP |
| Hidden but world-readable web files | Don't rely on obscurity. Use access control and keep backups out of the web root |
| Weak DB credentials | Strong unique passwords, bind to localhost, least privilege |
| Secrets in notes/DB | Use a secrets manager and never store plaintext credentials |
| SUID binary using relative command paths | Avoid SUID, use absolute paths, audit with `find / -perm -4000` |

## Screenshots

| | |
|---|---|
| ![FTP config](screenshots/02-vsftpd-anonymous-config.png) | ![Flask setup](screenshots/03-flask-portal-setup.png) |
| vsftpd configuration | Flask portal deployment |

## Skills demonstrated

Linux administration · service configuration (Apache, vsftpd, MySQL, Flask, systemd) · Linux privilege-escalation concepts · steganography · challenge design · offensive *and* defensive thinking

---

> ⚠️ This VM is intentionally insecure. Run it only on an isolated host-only network, never on the internet.
