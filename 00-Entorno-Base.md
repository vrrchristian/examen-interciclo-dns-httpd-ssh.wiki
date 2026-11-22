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
```

<img width="875" height="1145" alt="image" src="https://github.com/user-attachments/assets/3367e0c0-2a61-422f-bfea-04a07c454fec" />
