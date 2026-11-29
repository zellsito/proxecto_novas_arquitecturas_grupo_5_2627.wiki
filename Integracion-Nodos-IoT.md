# 🔧 Práctica 2 — Integración de Nodos IoT con Hardware Real

## 📋 Objetivo de la práctica

Diseñar, construir e integrar el nodo IoT físico de **BunkerOS** con la arquitectura Cloud desarrollada en la Práctica 1, sustituyendo por completo la capa de simulación de Node-RED por **datos y actuación 100% reales** sobre hardware ESP32-S3 y comunicación bidireccional mediante MQTT.

> [!NOTE]
> **Alcance del hardware en esta entrega (1 nodo físico integrado):** en la arquitectura objetivo de BunkerOS se contemplaban dos nodos subterráneos independientes (uno ambiental y otro hídrico). Dado que aún no se ha recibido desde el laboratorio el hardware solicitado para el proyecto, estas adaptaciones temporales se realizaron utilizando la placa y los sensores propios que ya teníamos disponibles los alumnos (reutilizados del bimestre anterior), consolidando **un único nodo físico integrado** sobre **DFRobot FireBeetle 2 ESP32-S3** que unifica las mediciones ambientales (SCD30), la medición hídrica capacitiva (SEN0193) y el control físico de acceso/actuación, respetando el contrato MQTT del proyecto y operando sin ningún simulador activo en Node-RED.

---

## 🛠️ 1. Modelado del nodo IoT con Fritzing

A continuación se documenta el diseño electrónico completo del nodo físico integrado de **BunkerOS** realizado en **Fritzing**, incluyendo las tres vistas requeridas (**Breadboard**, **Schematic** y **PCB**) y el enlace al archivo fuente del diseño.

* **Archivo fuente Fritzing (`.fzz`):** 📄 [`danielperez/BunkerOS_NodoHidrico_v3.fzz`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/BunkerOS_NodoHidrico_v3.fzz)

### Componentes modelados

| Componente | Interfaz / Pinout | Función en el nodo |
| :--- | :--- | :--- |
| **DFRobot FireBeetle 2 ESP32-S3** | MCU + Wi-Fi + USB-C | Unidad de control, adquisición de sensores y comunicación MQTT |
| **Sensirion SCD30** | Bus I²C (`SDA = GPIO 1`, `SCL = GPIO 2`, `0x61`) | Medición real de CO₂ (ppm), temperatura (°C) y humedad relativa (%) |
| **Sensor capacitivo SEN0193** | Entrada analógica ADC (`GPIO 8`) | Medición de humedad / nivel hídrico mediante conector externo de 3 pines |

> **Nota de diseño PCB:** se incorpora un conector de 3 pines (`VCC`, `GND`, `AOUT`) para situar la sonda capacitiva **SEN0193** fuera de la placa PCB y facilitar su inmersión o contacto con el medio a medir.

### 📸 Vista Breadboard (Protoboard)

![Montaje Breadboard del nodo IoT BunkerOS](img/Breadboard.png)

### 📸 Vista Schematic (Esquemático eléctrico)

![Esquema eléctrico del nodo IoT BunkerOS](img/Schematic.png)

### 📸 Vista PCB (Placa de circuito impreso)

![Diseño PCB del nodo IoT BunkerOS](img/PCB.png)

---
## 🔌 2. Construcción del nodo IoT con hardware real

El nodo diseñado en el apartado anterior se construyó físicamente sobre protoboard utilizando la placa **DFRobot FireBeetle 2 ESP32-S3** y los sensores reales que ya teníamos disponibles los alumnos (del bimestre anterior), a la espera de recibir el hardware solicitado al laboratorio.

### Cableado y asignación de pines

| Componente físico | Tipo | Pines en FireBeetle 2 ESP32-S3 | Función en el banco de pruebas |
| :--- | :--- | :--- | :--- |
| **Sensirion SCD30** | Sensor I²C (`0x61`, 50 kHz) | `3.3V`, `GND`, `SDA → GPIO 1`, `SCL → GPIO 2` | Lectura real de CO₂ (ppm), temperatura (°C) y humedad relativa (%) |
| **DFRobot SEN0193** | Sensor capacitivo analógico | `3.3V`, `GND`, `AOUT → GPIO 8` (ADC 12 bits) | Lectura sumergible de nivel hídrico (calibrado: aire `3200` → `0 %`, agua `1400` → `100 %`) |
| **Botón integrado** | Entrada digital (`INPUT_PULLUP`) | `GPIO 47` *(debounce 50 ms)* | **Prueba de lógica:** mantener pulsado simula la apertura física de la escotilla |
| **LED integrado** | Salida digital (`OUTPUT`) | `GPIO 21` | **Prueba de lógica:** indicador físico de encendido/apagado del extractor de ventilación |

*(Nota: inicialmente se cableó un sensor de luminosidad durante pruebas preliminares, pero finalmente no se utilizó ni se integró en el firmware definitivo).*

> [!NOTE]
> **Elementos de prueba y arquitectura de enlace (Fase 2):**
> * El botón y el LED integrados de la placa se emplearon exclusivamente como **interfaces físicas de validación de lógica** (escotilla y extractor) para comprobar en hardware real las alertas y la actuación remota, sin implicar que constituyan los actuadores mecánicos finales del refugio.
> * A diferencia de la Fase 3 objetivo (malla **ESP-NOW** hacia un **ESP32 Gateway**), en esta etapa el nodo opera conectado directamente por **Wi-Fi + MQTT**, ya que el nodo Gateway físico no forma parte del alcance de esta práctica y el **Coordinador Edge** permanece alojado en Node-RED (con todos los simuladores de sensores desconectados).

### Verificaciones funcionales en hardware real

1. **Detección de escotilla y alarma:** con el sistema de seguridad armado, se mantuvo pulsado el botón integrado (`GPIO 47`) y se confirmó la detección inmediata de apertura y la emisión de la alerta en Node-RED.
2. **Umbral térmico y activación del extractor:** se configuró el umbral de disparo térmico en `25 °C` para facilitar la validación controlada en banco de pruebas; al aplicar un estímulo de calor y humedad sobre el sensor **SCD30** y superar el umbral, el sistema activó automáticamente el extractor, reflejándose físicamente en el encendido del LED integrado (`GPIO 21`).
3. **Medición hídrica sumergible:** se validó la variación de la lectura analógica del **SEN0193** al pasar de estado seco a inmersión en agua.

### 📸 Vista del montaje físico construido

![Montaje físico del nodo ESP32-S3 con sensores SCD30 y SEN0193](img/esp32-1.jpeg)

*(Ver documentación detallada del firmware en 💧 [ESP32 Hídrico](ESP32-Hidrico).)*


---

## 📡 3. Conexión del nodo IoT con Node-RED mediante MQTT

El nodo físico **FireBeetle 2 ESP32-S3** (`esp32-water-01`) se conecta por Wi-Fi al broker público **`test.mosquitto.org:1883`** y publica periódicamente (cada 10 s y ante cambios de estado) las lecturas reales de sus sensores en formato JSON con marca de tiempo sincronizada por NTP y bandera **`"simulated": false`**.

Para garantizar que toda la telemetría procesada procede del hardware real, **se desconectaron por completo todos los generadores y nodos simuladores de Node-RED**, dejando activa únicamente la ingesta real por MQTT.

### Tópicos publicados por el nodo físico

| Tópico MQTT | Origen físico en el nodo | Campos principales |
| :--- | :--- | :--- |
| `<base>/telemetria/hidrico` | Sensor capacitivo **SEN0193** (`GPIO 8`) | `tank_level_pct`, `leak_detected`, `valve_state`, `simulated: false` |
| `<base>/telemetria/ambiente` | Sensor **SCD30** (`I²C 0x61`) + estado extractor | `temperature_c`, `humidity_pct`, `gas_ppm`, `fan_state`, `simulated: false` |
| `<base>/telemetria/acceso` | Botón integrado de prueba (`GPIO 47`) | `hatch_state` (`open` / `closed`), `simulated: false` |

> [!NOTE]
> **Acoplamiento temporal y prefijo MQTT de pruebas:**
> * En las capturas se observa que tanto `telemetria/hidrico` como `telemetria/ambiente` llegan con `device_id: "esp32-water-01"`. Al trabajar temporalmente con la única placa física disponible de los alumnos mientras se aguarda el hardware solicitado al laboratorio, se acoplaron ambos sensores manteniendo tópicos MQTT separados; al incorporar más placas, la telemetría ambiental se desacoplará en su nodo dedicado sin modificar el backend ni el Dashboard.
> * Asimismo, en las pruebas con el broker público `test.mosquitto.org` se configuró el prefijo aislado `MQTT_BASE_TOPIC=bunker/g5/zellsito` (mediante `secrets.h` y `settings.js`) para evitar interferencias con otros clientes del grupo.

### 📸 Evidencia 1: Monitor Serie del ESP32 transmitiendo telemetría real

![Monitor serie del ESP32 conectado al broker MQTT](img/log_esp.jpg)

### 📸 Evidencia 2: Recepción en el panel Debug de Node-RED (`Debug MQTT ESP32`)

Mediante un nodo **`mqtt in`** suscrito al prefijo del proyecto conectado a un nodo **`debug`** (`Debug MQTT ESP32`), se verifica la recepción directa de los mensajes JSON reales publicados por el hardware:

![Panel Debug de Node-RED recibiendo mensajes MQTT reales del ESP32](img/debug_mqtt_esp.jpg)

### 📸 Evidencia 3: Dashboard de Node-RED operando con datos 100 % reales

Con los simuladores desconectados, el panel de supervisión muestra las mediciones reales del ESP32 (temperatura, humedad relativa, nivel hídrico con aviso `< 60 %` y evolución histórica en tiempo real):

![Dashboard BunkerOS operando con datos reales del ESP32](img/panel_real.jpg)


---

## 🎛️ 4. Control remoto de actuadores hardware desde Node-RED

El control bidireccional de actuadores se ejecuta completamente sobre MQTT entre el **Dashboard 2.0 de Node-RED** y el **ESP32-S3 físico**, tanto por **comando manual del operador** (*Encender / Apagar / Automático*) como por **activación automática de seguridad** (superación del umbral térmico de `25 °C`).

### Flujo de actuación e interpretación en el ESP32

```text
Dashboard 2.0 (Encender / Apagar / Automático)
   └─► MQTT: <base>/control/ventilador  (o activación automática por T > 25 °C)
         └─► Coordinador Edge (Node-RED) valida reglas e interbloqueos
               └─► MQTT (QoS 1, retain): <base>/estado/actuadores  ({"fan_state": "ON", ...})
                     └─► ESP32-S3 (mqtt_transport.cpp) parsea JSON y acciona GPIO 21 (LED extractor)
```

* En el firmware ([`mqtt_transport.cpp`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/esp32_hidrico/mqtt_transport.cpp)), el callback `handleIncomingMessage()` permanece suscrito a `<base>/estado/actuadores` (`QoS 1`).
* Al recibir `fan_state: "ON"` o `"OFF"`, invoca a `setFanLed()` en [`sensors_hw.cpp`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/esp32_hidrico/sensors_hw.cpp), encendiendo o apagando físicamente el **LED integrado (`GPIO 21`)** que actúa como indicador hardware del extractor de aire en el banco de pruebas.
* De forma análoga, el firmware procesa `valve_state` (`"OPEN"` / `"CLOSED"`) a través de `valve_actuator.cpp` y re-publica la confirmación del estado real al cambiar.

### 📸 Evidencia 1: Dashboard confirmando actuación MQTT (`EXTRACTOR DE AIRE: ON`)

![Control del extractor de aire en Dashboard 2.0 con confirmación MQTT](img/fan_prueba.jpg)

### 📸 Evidencia 2: Respuesta física en hardware (LED integrado `GPIO 21` encendido)

![Respuesta física del actuador en la placa FireBeetle 2 ESP32-S3 con LED verde encendido](img/luz_verde_fan.jpeg)

* **Código fuente del control MQTT y actuación:** 📂 [`lucianosalgado/esp32_hidrico/`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/lucianosalgado/esp32_hidrico)

---

## 📷 5. Evidencias fotográficas y código fuente

### 5.1. Fotografías del hardware construido

**Montaje físico sobre protoboard (FireBeetle 2 ESP32-S3, SCD30 y SEN0193):**

![Montaje físico completo del nodo IoT sobre protoboard](img/esp32-1.jpeg)

**Nodo en operación real con activación del LED indicador del extractor (`GPIO 21`):**

![Placa FireBeetle 2 ESP32-S3 operando con el LED de actuación encendido](img/luz_verde_fan.jpeg)

### 5.2. Repositorio de código fuente y diseños

| Recurso | Ubicación en el repositorio | Descripción |
| :--- | :--- | :--- |
| **Firmware del nodo ESP32-S3 (apartados 3 y 4)** | 📂 [`lucianosalgado/esp32_hidrico/`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/lucianosalgado/esp32_hidrico) | Código modular C++/Arduino (sensores `SCD30`/`SEN0193`, Wi-Fi, NTP, MQTT bidireccional, actuación `GPIO 21` y consola serie). Ver detalle en 💧 [ESP32 Hídrico](ESP32-Hidrico). |
| **Scripts de compilación y flasheo (WSL)** | 📂 [`lucianosalgado/scripts/`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/lucianosalgado/scripts) | Automatización de montaje USB (`mount.sh`), compilación (`build.sh`), flasheo (`flash.sh`) y monitor serie (`monitor.sh`). |
| **Flujos de Node-RED (Cloud + Coordinador + Dashboard)** | 📄 [`flows.json`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/flows.json) | Backend MQTT, integración OpenWeatherMap, Coordinador Edge con interbloqueos y Dashboard 2.0. |
| **Diseño electrónico Fritzing (`.fzz`)** | 📄 [`danielperez/BunkerOS_NodoHidrico_v3.fzz`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/BunkerOS_NodoHidrico_v3.fzz) | Modelo completo en Fritzing (Breadboard, Schematic y PCB). |

---

## ✅ Resumen del estado de la práctica

| Apartado | Estado |
| :--- | :--- |
| 1. Diseños Fritzing | OK |
| 2. Construcción física | OK |
| 3. Comunicación MQTT | OK |
| 4. Control remoto de actuadores | OK |
| 5. Fotografías y código | OK |
| 6. Notificación al profesor | Pendiente |

---

[⬅️ Volver a la portada de la Wiki](Home)