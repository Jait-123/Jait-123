# Hi, I'm Luis Jair Santa Cruz 👋

Computer Systems Engineering student (10th semester) at Universidad Privada del Norte, Lima, Peru.
I work with **networking, Linux and process automation**, and I'm growing toward **cybersecurity**.

🇪🇸 *Estudiante de Ingeniería de Sistemas Computacionales (UPN, Lima). Redes, Linux y automatización, con rumbo a la ciberseguridad.*

---

## 🔐 Featured projects

### [Linux Hardening Lab](https://github.com/Jait-123/linux-hardening-lab)
Hardening an Ubuntu Server 24.04 host from its default install to a measured, verifiable baseline, using the CIS Benchmark as reference.

- **Lynis hardening index 59 → 80**, 0 warnings, 0 pending security patches.
- `audit.sh`: a Bash script with **46 checks** against the system's *effective* state, not its config files.
- **Ansible role** that applies the baseline, validated on a real VM: **46/46 compliant** and idempotent (`changed=0` on re-run). Linted in CI.
- UFW drops packets silently: a full port scan went from **6 s to 107 s**.
- Key lesson: *written configuration is not effective configuration* (5 of 14 findings).

`Ubuntu Server` · `Ansible` · `UFW` · `fail2ban` · `auditd` · `AIDE` · `Lynis` · `nmap` · `Bash` · `GitHub Actions`

### [IOC Triage Bot](https://github.com/Jait-123/ioc-triage-bot)
A Telegram bot for Tier 1 SOC triage: send an IP, domain, URL or hash and get a rule-based verdict with evidence from VirusTotal and AbuseIPDB.

- Thresholds **calibrated with real API responses** to cut false positives on legitimate sites.
- **69 offline tests** with pytest (APIs mocked, no quota spent), run in CI on Python 3.10–3.13.
- Secure by design: user allowlist, defanged output, parameterised SQL, no exposed ports.

`Python` · `VirusTotal API` · `AbuseIPDB API` · `SQLite` · `Telegram` · `pytest` · `GitHub Actions`

---

## 🧰 Skills

| Area | Tools |
|---|---|
| Networking | TCP/IP, VLAN, OSPF, ACL, NAT, Cisco Packet Tracer |
| Systems | Linux administration and hardening, Bash, Ansible |
| Programming & data | Python, SQL, Git/GitHub, pytest, GitHub Actions |
| Automation & AI | n8n, chatbots, REST API integration |
| Support | Technical support, hardware, technical documentation |

## 💼 Experience

**IT Intern, Waposat S.A.C.** (Jan–Mar 2026, Lima): built n8n automation flows with WhatsApp reminders, tested an AI customer-service chatbot integrated with WhatsApp and Chatwoot, and documented the flows for HR.

## 🎓 Courses and badges

Cisco Networking Academy: CyberOps Associate, CCNA Enterprise Networking, Security, and Automation, Junior Cybersecurity Analyst Career Path, Network Technician Career Path. Red Hat RH104 Linux Fundamentals.
→ [All badges on Credly](https://www.credly.com/users/jair-santa-cruz-saavedra)

## 📫 Contact

[Email](mailto:jair200305@gmail.com) · [Credly](https://www.credly.com/users/jair-santa-cruz-saavedra)
