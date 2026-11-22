# 🚀 Guía de Ejecución y Puesta en Marcha (GitHub Codespaces / Cloud)

Esta guía detalla los pasos para desplegar y ejecutar el backend, el motor de reglas y el Centro de Control de **BunkerOS** en un entorno cloud o máquina virtual (como **GitHub Codespaces** o cualquier servidor Linux con Node.js instalado), sin requerir configuraciones complejas.

---

## 📋 Requisitos Previos

* **Node.js**: v18.x o superior.
* **npm**: v9.x o superior.
* Acceso a Internet (para descargar dependencias y conectar con el broker MQTT público `test.mosquitto.org`).

---

## 🛠️ Paso a Paso de Instalación

### Paso 1: Instalación de Node-RED y Dashboard 2.0
Instala el runtime de Node-RED de forma global y el paquete oficial de **Dashboard 2.0** (`@flowfuse/node-red-dashboard`) dentro del directorio de configuración de usuario:

```bash
# 1. Instalar Node-RED globalmente
npm install -g --unsafe-perm node-red

# 2. Crear directorio de configuración e instalar Dashboard 2.0
mkdir -p ~/.node-red
cd ~/.node-red && npm install @flowfuse/node-red-dashboard
```

---

### Paso 2: Cargar los Flujos del Proyecto (`flows.json`)
Copia el archivo `flows.json` del repositorio al directorio de trabajo de Node-RED (o puedes importarlo después desde el editor web):

```bash
# Si estás en GitHub Codespaces:
cp /workspaces/proxecto_novas_arquitecturas_grupo_5_2627/flows.json ~/.node-red/flows.json

# Si estás en una terminal local dentro del repositorio:
cp ./flows.json ~/.node-red/flows.json
```

---

### Paso 3: Iniciar Node-RED

Inicia el servicio apuntando a la carpeta de configuración:

```bash
node-red -u ~/.node-red
```

#### Variables de Entorno Opcionales (Sobreescritura)
Por defecto, el sistema viene configurado **Zero-Config** (toma `bunker/g5` y `Vigo,ES` automáticamente). Si deseas personalizar el prefijo MQTT o la cadencia de simulación sin tocar el editor, puedes anteponer las variables:

```bash
MQTT_BASE_TOPIC=bunker/g5 SIMULATION_INTERVAL_SEC=10 node-red -u ~/.node-red
```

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
