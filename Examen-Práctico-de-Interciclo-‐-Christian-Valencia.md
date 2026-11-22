# Examen Práctico de Interciclo — Infraestructura de Servicios de Red en Linux (DNS, HTTPD y SSH)

* **Estudiante:** Christian Valencia (`vrrchristian`)
* **Modalidad:** Individual
* **Asignatura:** S01 — Administración de Infraestructura y Plataformas Tecnológicas
* **Entorno de trabajo:** Máquina virtual CentOS / RHEL en VirtualBox (`srv-valencia` — `192.168.110.52`)
* **Zona DNS configurada:** `valencia.lab` (`ns1.valencia.lab`, `web.valencia.lab`, `ssh.valencia.lab`)
* **Puerto SSH personalizado:** `2222/tcp`

## Índice de Documentación Técnica

1. [[00-Entorno-Base]] — Configuración inicial de red, hostname personalizado (`srv-valencia`), conectividad a Internet y gestión de respaldos previos.
2. [[01-DNS]] — Despliegue, aseguramiento y pruebas de resolución de nombres con `named` / BIND (`valencia.lab`).
3. [[02-HTTPD]] — Instalación, aseguramiento y verificación del servidor web Apache (`httpd`) accesible mediante dominio.
4. [[03-SSH]] — Configuración de acceso remoto seguro por SSH en puerto personalizado `2222` con `firewalld` y `SELinux` activos.