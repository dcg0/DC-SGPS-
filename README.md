
<p align="center">
  <a href="https://github.com/dcg0/DC-SGPS-/actions/workflows/security.yml"><img src="https://github.com/dcg0/DC-SGPS-/actions/workflows/security.yml/badge.svg" alt="Security checks"></a>
  <a href="https://github.com/dcg0/DC-SGPS-/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/Security%20policy-present-brightgreen?logo=github" alt="Security policy: present"></a>
</p>

<p align="center">
  <img src="assets/portada.png" alt="DC-SGPS- Portada" width="100%">
</p>

<p align="center">
  <img src="assets/logo.jpg" alt="DC-SGPS- Logo" width="150" height="150">
</p>

<h1 align="center">DC-SGPS</h1>

<p align="center">
  <b>Servidor GPS Personalizado y Autohospedado en Termux (Android)</b>
</p>

---

## 📍 Acerca del Proyecto
**DC-SGPS** es una solución de rastreo GPS privada y optimizada, ejecutándose de forma persistente en entornos móviles Android mediante Termux, enlazada con dispositivos de telemetría y clientes móviles.

## 🚀 Acceso Rápido (QR)
Escanea el siguiente código QR para acceder rápidamente a la interfaz del servidor o enlazar tus dispositivos:

<p align="center">
  <img src="assets/qr.jpg" alt="QR Code DC-SGPS" width="200">
</p>

## 📱 Instalación y Configuración del Cliente

<p align="center">
  <img src="assets/instalacion.png" alt="Instalación DC-SGPS" width="100%">
</p>

Para conectar tus dispositivos al servidor DC-SGPS, descarga e instala la aplicación oficial **Traccar Client** en tu dispositivo móvil (disponible en Google Play Store). Una vez instalada, asegúrate de configurar correctamente los siguientes datos clave:
* **URL del Servidor:** Ingresa la dirección IP y el puerto de tu servidor DC-SGPS (por ejemplo: `http://<tu-ip-o-dominio>:8082`).
* **Identificador (ID / IMEI):** Introduce el identificador único con el que registrarás el dispositivo en tu panel.
* **Frecuencia de actualización:** Configura el intervalo de envío según tus necesidades de monitoreo.

## ⚙️ Características
* Servidor de rastreo autohospedado con base de datos local.
* Automatización mediante alias rápido (`sgps`).
* Conectividad en tiempo real con clientes móviles y dispositivos de rastreo.
* Control de versiones y despliegue integrado en GitHub.

---
<p align="center">Desarrollado con 🚀 por DC Laboratory.</p>
> **Nota:** el `.gitignore` de este repositorio sigue el estándar universal de DC-LAB, adaptado a este proyecto conservando sus reglas específicas.
