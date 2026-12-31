# Hola, soy Luis Jair Santa Cruz 👋

Estudiante de Ingeniería de Sistemas Computacionales (10.º ciclo) en la Universidad Privada del Norte, Lima, Perú.
Trabajo con **redes, Linux y automatización de procesos**, y me estoy orientando hacia la **ciberseguridad**.

---

## 🔐 Proyectos de ciberseguridad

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

## ⚙️ Automatización con n8n

### [Clasificador de solicitudes de soporte con IA](https://github.com/Jait-123/n8n-clasificador-soporte-ia)
Recibe solicitudes, las clasifica por tema y urgencia con Claude y avisa al equipo por Telegram. Si el modelo duda o falla, decide una persona.

- Acceso con clave, y ocultamiento de correos y números largos antes de llamar al modelo.
- Sin duplicados: diez envíos simultáneos de la misma solicitud crean un solo ticket y un solo aviso.
- **12 pruebas de extremo a extremo** en CI, con Claude y Telegram simulados.

`n8n` · `Claude API` · `PostgreSQL` · `Telegram` · `Docker` · `GitHub Actions`

### [Alerta de demanda de pasajeros y buses](https://github.com/Jait-123/n8n-alerta-demanda-buses)
Predice la demanda del día siguiente por ruta y hora, sugiere cuántos buses habilitar y pide la decisión de un operador si la flota no alcanza.

- Validación temporal sin fuga de información: error (WAPE) de **10.3 %**, frente a 13.0 % de repetir la semana anterior, con **datos sintéticos**.
- Convierte la incertidumbre de la predicción en una regla para dimensionar la flota.
- **20 pruebas** en CI: 11 del cálculo y 9 de extremo a extremo.

`n8n` · `Python` · `PostgreSQL` · `Telegram` · `Docker` · `GitHub Actions`

---

## 🧰 Habilidades

| Área | Herramientas |
|---|---|
| Redes | TCP/IP, VLAN, OSPF, ACL, NAT, Cisco Packet Tracer |
| Sistemas | Administración y hardening de Linux, Bash, Ansible |
| Programación y datos | Python, SQL (PostgreSQL), Git/GitHub, pytest, GitHub Actions |
| Automatización e IA | n8n, chatbots, integración de APIs REST, Docker Compose |
| Soporte | Soporte técnico, hardware, documentación técnica |

## 💼 Experiencia

**Practicante de TI, Waposat S.A.C.** (ene–mar 2026, Lima): desarrollé flujos de automatización en n8n con recordatorios por WhatsApp, probé un chatbot de atención al cliente con IA integrado con WhatsApp y Chatwoot, y documenté los flujos para RR. HH.

## 🎓 Cursos e insignias

Cisco Networking Academy: CyberOps Associate, CCNA Enterprise Networking, Security, and Automation, Junior Cybersecurity Analyst Career Path, Network Technician Career Path. Red Hat RH104 Linux Fundamentals.
→ [Todas mis insignias en Credly](https://www.credly.com/users/jair-santa-cruz-saavedra)

## 📫 Contacto

- 📧 [jair200305@gmail.com](mailto:jair200305@gmail.com)
