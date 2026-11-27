# 🚀 Guía de Ejecución y Puesta en Marcha (GitHub Codespaces / Cloud)

Esta guía detalla los pasos para desplegar y ejecutar el backend, el motor de reglas y el Centro de Control de **BunkerOS** en un entorno cloud o máquina virtual (como **GitHub Codespaces** o cualquier servidor Linux con Node.js instalado), sin requerir configuraciones complejas.

---

## 📋 Requisitos Previos

* **Node.js**: v18.x o superior.
* **npm**: v9.x o superior.
* Acceso a Internet (para descargar dependencias y conectar con el broker MQTT público `test.mosquitto.org`).

---

## 🛠️ Paso a Paso de Instalación y Ejecución

### Paso 1: Instalar Node-RED
Ejecuta en la terminal para instalar Node-RED de forma global:

```bash
npm install -g --unsafe-perm node-red
```

---

### Paso 2: Instalar Dashboard 2.0 y Preparar Datos
Instala el paquete de **Dashboard 2.0** en la carpeta de datos del proyecto (`node_red_data/`) y copia los flujos:

```bash
mkdir -p ./node_red_data
cd ./node_red_data && npm install @flowfuse/node-red-dashboard
cd ..
cp ./flows.json ./node_red_data/flows.json
```

---

### Paso 3: Iniciar Node-RED
Inicia el servicio inyectando la credencial de OpenWeatherMap, apuntando al directorio de datos y cargando el archivo `settings.js` de la raíz (que deriva automáticamente los tópicos MQTT a partir de `MQTT_BASE_TOPIC`):

```bash
OPENWEATHER_API_KEY="tu_api_key_aqui" node-red --userDir ./node_red_data -s ./settings.js
```

*(Opcional: Si además deseas personalizar el prefijo MQTT o el intervalo de simulación:)*
```bash
OPENWEATHER_API_KEY="tu_api_key_aqui" MQTT_BASE_TOPIC=bunker/g5 SIMULATION_INTERVAL_SEC=10 node-red --userDir ./node_red_data -s ./settings.js
```

> [!NOTE]
> **Ejecución local con Docker:** si trabajas en local con Docker Compose, basta con configurar tu `.env` (con `OPENWEATHER_API_KEY` y opcionalmente `MQTT_BASE_TOPIC`) y correr `docker compose up -d`. El archivo `docker-compose.yml` monta automáticamente `./settings.js` sobre `/data/settings.js`.

---

## 🌐 Paso 4: Acceso a las Interfaces

Una vez iniciado Node-RED, los servicios quedan disponibles a través del puerto `1880` (gestionado directamente desde la pestaña **Ports / Puertos** de GitHub Codespaces o mediante el dominio/IP de la instancia cloud):

| Interfaz | Ruta / Endpoint | Propósito |
| :--- | :--- | :--- |
| **Editor de Flujos (Admin)** | `/` *(Puerto 1880)* | Programación visual, inspección de nodos, debug y variables de entorno. |
| **Centro de Control BunkerOS** | `/bunkeros/control` *(o `/dashboard`)* | Panel de supervisión en tiempo real (Dashboard 2.0), telemetría, alertas y mandos de control. |

> [!TIP]
> En **GitHub Codespaces**, ve a la pestaña inferior **"Ports"** (Puertos), ubica la fila del puerto `1880`, asegúrate de que el puerto esté reenviado (visibilidad *Public* para compartirlo si es necesario) y haz clic en el ícono de **abrir en el navegador** (globo terráqueo) o copia la URL pública generada (ej: `https://<codespace-id>-1880.app.github.dev`). Para ir al dashboard directamente, añade `/bunkeros/control` al final de dicha URL.

---

## 🧪 Verificación Rápida del Sistema

1. Abre el **Centro de Control** en `/bunkeros/control`.
2. Comprueba que el estado general indique **BÚNKER OPERATIVO**.
3. Verifica que la telemetría hídrica y ambiental se actualice automáticamente cada 10 segundos.
4. En la tarjeta de **Comandos Manuales**, acciona el botón del ventilador o la válvula para verificar el despacho por MQTT y el feedback loop.
