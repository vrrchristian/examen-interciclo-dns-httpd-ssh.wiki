01 Arquitectura y Requisitos

Estudiante: Christian Valencia (vrrchristian) — Modalidad individual.

Rol: Máquina virtual CentOS en VirtualBox (srv-valencia) con red y respaldos previos.

Hostname: srv-valencia

IP: 192.168.110.52

Puertos: Conectividad general de red y salida a Internet.

Paquetes/herramientas: iproute, iputils (ping), hostnamectl, firewalld, SELinux.

Rutas de respaldos: /root/backups_interciclo/

02 Despliegue y Configuración

Se asignó el hostname srv-valencia con hostnamectl set-hostname srv-valencia.

Se verificó la IP con ip -br a y la conexión a Internet con ping -c 10 8.8.8.8.

Se creó la carpeta de respaldos con mkdir -p /root/backups_interciclo.

03 Aseguramiento Seguridad SELinux/Firewall

firewalld activo sin deshabilitarse.

SELinux en modo Enforcing.

04 Pruebas de Aceptación y Troubleshooting

Evidencias: [Pega aquí tu captura de whoami, hostname e IP]

Incidente y solución: Al inicio el prompt mostraba vrrchristian@localhost y no existía /root/backups_interciclo; se configuró srv-valencia y se creó la carpeta de respaldos antes de tocar servicios.

Página 2: 01-DNS
ping -c 10 8.8.8.8
mkdir -p /root/backups_interciclo