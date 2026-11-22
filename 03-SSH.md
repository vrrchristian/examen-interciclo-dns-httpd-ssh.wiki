```markdown
# 03 - Acceso Remoto SSH

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Acceso remoto seguro por SSH hacia el servidor mediante el nombre de dominio `ssh.valencia.lab` en un puerto personalizado (modalidad individual: sin requerimiento de SCP).
* **Hostname asignado:** `srv-valencia`
* **Direccionamiento IP:** `192.168.110.52`
* **Puertos utilizados:** Puerto personalizado `2222` (TCP).
* **Paquetes instalados:** `openssh-server`, `policycoreutils-python-utils` (`semanage`).
* **Rutas de archivos y respaldos:**
  * Configuración del servicio SSH: `/etc/ssh/sshd_config`
  * Respaldo: `/root/backups_interciclo/sshd_config.<fecha_hora>`

## 02 Despliegue y Configuración
* **Respaldo previo:**
```bash
cp /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.$(date +%F_%H%M)