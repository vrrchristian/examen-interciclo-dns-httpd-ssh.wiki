```markdown
# 02 - Servicio Web (httpd / Apache)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Servidor web HTTP accesible desde el equipo cliente mediante el nombre de dominio `web.valencia.lab` (modalidad individual: se mantiene la página por defecto/prueba de Apache sin alterar).
* **Hostname asignado:** `srv-valencia`
* **Direccionamiento IP:** `192.168.110.52`
* **Puertos utilizados:** Puerto `80` (TCP / servicio `http`).
* **Paquetes instalados:** `httpd`.
* **Rutas de archivos y respaldos:**
  * Archivos de prueba/defecto: `/usr/share/httpd/noindex/index.html` y `/var/www/html/`
  * Respaldo preventivo: `/root/backups_interciclo/index.html.default.<fecha_hora>`

## 02 Despliegue y Configuración
* **Respaldo previo y despliegue:**
```bash
dnf install -y httpd
if [ -f /usr/share/httpd/noindex/index.html ]; then
  cp /usr/share/httpd/noindex/index.html /root/backups_interciclo/index.html.default.$(date +%F_%H%M)
fi
systemctl enable --now httpd
systemctl status httpd --no-pager
```

<img width="940" height="344" alt="image" src="https://github.com/user-attachments/assets/93ad185a-843a-4123-8fe4-26fc410c6422" />
