# Hola, soy Luis Jair Santa Cruz 👋

Estudiante de Ingeniería de Sistemas Computacionales (10.º ciclo) en la Universidad Privada del Norte, Lima, Perú.
Trabajo con **redes, Linux y automatización de procesos**, y me estoy orientando hacia la **ciberseguridad**.

---

## 🔐 Proyectos destacados

### [Linux Hardening Lab](https://github.com/Jait-123/linux-hardening-lab)
Bastionado de un Ubuntu Server 24.04 desde su instalación por defecto hasta una línea base medida y verificable, con el CIS Benchmark como referencia.

- **Índice de hardening de Lynis 59 → 80**, 0 advertencias y 0 parches de seguridad pendientes.
- `audit.sh`: script en Bash con **46 controles** sobre el estado *efectivo* del sistema, no sobre sus archivos de configuración.
- **Rol de Ansible** que aplica la línea base, validado en una VM real: **46/46 conforme** e idempotente (`changed=0` al repetirlo). Revisado con CI.
- UFW descarta paquetes en silencio: un escaneo completo de puertos pasó de **6 s a 107 s**.
- Lección clave: *la configuración escrita no es la configuración efectiva* (5 de 14 hallazgos).

`Ubuntu Server` · `Ansible` · `UFW` · `fail2ban` · `auditd` · `AIDE` · `Lynis` · `nmap` · `Bash` · `GitHub Actions`

### [IOC Triage Bot](https://github.com/Jait-123/ioc-triage-bot)
Bot de Telegram para el triaje de Nivel 1 en un SOC: recibe una IP, dominio, URL o hash y devuelve un veredicto basado en reglas, con evidencia de VirusTotal y AbuseIPDB.

- Umbrales **calibrados con respuestas reales de las APIs** para reducir falsos positivos en sitios legítimos.
- **69 pruebas offline** con pytest (APIs simuladas, sin gastar cuota), ejecutadas en CI con Python 3.10–3.13.
- Seguro por diseño: lista de usuarios permitidos, salida *defanged*, SQL parametrizado y ningún puerto expuesto.

`Python` · `VirusTotal API` · `AbuseIPDB API` · `SQLite` · `Telegram` · `pytest` · `GitHub Actions`

---

## 🧰 Habilidades

| Área | Herramientas |
|---|---|
| Redes | TCP/IP, VLAN, OSPF, ACL, NAT, Cisco Packet Tracer |
| Sistemas | Administración y hardening de Linux, Bash, Ansible |
| Programación y datos | Python, SQL, Git/GitHub, pytest, GitHub Actions |
| Automatización e IA | n8n, chatbots, integración de APIs REST |
| Soporte | Soporte técnico, hardware, documentación técnica |

## 💼 Experiencia

**Practicante de TI, Waposat S.A.C.** (ene–mar 2026, Lima): desarrollé flujos de automatización en n8n con recordatorios por WhatsApp, probé un chatbot de atención al cliente con IA integrado con WhatsApp y Chatwoot, y documenté los flujos para RR. HH.

## 🎓 Cursos e insignias

Cisco Networking Academy: CyberOps Associate, CCNA Enterprise Networking, Security, and Automation, Junior Cybersecurity Analyst Career Path, Network Technician Career Path. Red Hat RH104 Linux Fundamentals.
→ [Todas mis insignias en Credly](https://www.credly.com/users/jair-santa-cruz-saavedra)

## 📫 Contacto

[Correo](mailto:jair200305@gmail.com) · [Credly](https://www.credly.com/users/jair-santa-cruz-saavedra)
