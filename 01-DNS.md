# 01 - Servicio DNS (named / BIND)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor DNS para la zona directa `valencia.lab`, resolviendo nombres de host (`ns1.valencia.lab`, `web.valencia.lab`, `ssh.valencia.lab`) hacia la máquina virtual.
* **Hostname asignado:** `srv-valencia`
* **Direccionamiento IP:** `192.168.110.52`
* **Puertos utilizados:** Puerto `53` (TCP y UDP).
* **Paquetes instalados:** `bind`, `bind-utils`.
* **Rutas de archivos y respaldos:**
  * Configuración principal: `/etc/named.conf`
  * Archivo de zona directa: `/var/named/valencia.lab.zone`
  * Respaldo: `/root/backups_interciclo/named.conf.<fecha_hora>`

## 02 Despliegue y Configuración
* **Respaldo previo:**
```bash
cp /etc/named.conf /root/backups_interciclo/named.conf.$(date +%F_%H%M)
```

<img width="566" height="477" alt="image" src="https://github.com/user-attachments/assets/17896ea6-8b80-4a51-a93e-654c2bc5346b" />
