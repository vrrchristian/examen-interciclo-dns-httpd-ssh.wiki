# 00 - Entorno Base (Modalidad Individual)

## 01 Arquitectura y Requisitos
* **Estudiante:** Christian Valencia (`vrrchristian`) — Modalidad Individual.
* **Rol del componente:** Máquina virtual base en CentOS dentro de VirtualBox, configurada como nodo de infraestructura (`srv-valencia`) con conectividad de red y respaldos previos.
* **Hostname asignado:** `srv-valencia`
* **Direccionamiento IP:** `192.168.110.52`
* **Puertos utilizados:** Sin servicio específico de aplicación aún; conectividad de red y salida a Internet para instalación de paquetes.
* **Paquetes / herramientas base:** `iproute`, `iputils` (`ping`), `hostnamectl`, `firewalld`, SELinux.
* **Rutas de archivos y respaldos:** Directorio central de respaldos en `/root/backups_interciclo/`.

## 02 Despliegue y Configuración
Comandos ejecutados en terminal:
```bash
sudo -i
hostnamectl set-hostname srv-valencia
exec bash
ip -br a
ping -c 10 8.8.8.8
mkdir -p /root/backups_interciclo
ping -c 10 8.8.8.8
mkdir -p /root/backups_interciclo
<img width="940" height="533" alt="11f7cb59-5363-433d-b272-f3ccad5988ce" src="https://github.com/user-attachments/assets/f520da3b-9ba5-4635-aa7e-01697c59301f" />
