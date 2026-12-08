# Adivina la Forma - Proyecto Final de Redes

Juego multijugador en tiempo real desarrollado en Python bajo una arquitectura **Cliente-Servidor**, implementando múltiples protocolos de transporte y aplicación según la naturaleza de cada dato.

## Integrantes del Equipo
* Laura Fernanda López Carrizosa
* Jaziel Jouse Aranda Carreras
* Karolina Ramos Taylor
* Yahir Alexis Félix Balderrama

## Arquitectura y Protocolos Utilizados
* **TCP (Puerto 5000):** Manejo de conexiones concurrentes mediante hilos (`threading`), registro de jugadores, asignación de roles (`DESCRIPTOR` / `ADIVINADOR`), chat en vivo e intentos de respuesta con delimitación por salto de línea (`\n`) y serialización JSON.
* **UDP (Puerto 5001):** Transmisión en tiempo real del temporizador de 40 segundos (`SOCK_DGRAM`) con control de desorden de paquetes mediante números de secuencia (`seq`).
* **HTTP (Puerto 8000):** Servidor web integrado (`HTTPServer`) para la descarga asíncrona de las imágenes de cada figura hacia los clientes.

## Requisitos e Instalación
1. Tener instalado **Python 3.10 o superior**.
2. Instalar la librería `Pillow` para el procesamiento de imágenes en el cliente:
   ```bash
   pip install pillow
