# 💧 Nodo Hídrico — ESP32 Hídrico (`esp32-water-01`)

Documentación técnica y especificación del firmware para el **ESP32 #2 (Gestión Hídrica)** de **BunkerOS**, ubicado en `lucianosalgado/esp32_hidrico/`.

- **Placa objetivo:** DFRobot FireBeetle 2 ESP32-S3 (`sketch.yaml`: `esp32:esp32:dfrobot_firebeetle2_esp32s3:CDCOnBoot=cdc,FlashSize=16M,PSRAM=opi,PartitionScheme=app3M_fat9M_16MB`)
- **Identificador de dispositivo (`device_id`):** `esp32-water-01`
- **Prefijo MQTT base:** `bunker/g5`

---

## 1. Sensores y Actuadores del Nodo (Hardware Real — Fase 2)

| Componente físico | Interfaz / Pinout | Campos MQTT / Tipo | Rol en el sistema |
| :--- | :--- | :--- | :--- |
| **Sensirion SCD30** *(CO₂, temperatura y humedad)* | Bus I²C (`SDA = GPIO 1`, `SCL = GPIO 2`, `0x61`, 50 kHz) | `temperature_c`, `humidity_pct`, `gas_ppm` (`float`) | Telemetría ambiental real en `<base>/telemetria/ambiente`. Dispara activación automática del extractor si supera el umbral térmico (`25 °C` en pruebas). |
| **DFRobot SEN0193** *(sensor capacitivo sumergible)* | ADC1 (`GPIO 8`, 12 bits) | `tank_level_pct` (`float`, `0.0`–`100.0` %) | Reserva hídrica en `<base>/telemetria/hidrico` (calibrado: aire `3200` → `0 %`, agua `1400` → `100 %`). El Coordinador dispara `LOW_WATER_LEVEL` si `< 60 %`. |
| **Botón integrado** *(prueba de lógica)* | Digital `INPUT_PULLUP` (`GPIO 47`, debounce 50 ms) | `hatch_state` (`"open"` / `"closed"`) | Publica cambios en `<base>/telemetria/acceso` para validar la alarma de escotilla en hardware real. |
| **LED integrado** *(prueba de lógica)* | Digital `OUTPUT` (`GPIO 21`) | `fan_state` (`"ON"` / `"OFF"`) | Refleja físicamente el estado del extractor autorizado por el Coordinador en `<base>/estado/actuadores`. |
| **Válvula lógica / módulo actuador** | Software (`valve_actuator.cpp`) | `valve_state` (`"OPEN"` / `"CLOSED"`) | Obedece el estado autorizado por el Coordinador en `<base>/estado/actuadores` y reporta confirmación en telemetría. |

> **Nota de arquitectura (acoplamiento temporal en Fase 2):** en la arquitectura objetivo de BunkerOS, la telemetría ambiental/acceso corresponde al Nodo 1 (`esp32-env-01`) y la gestión hídrica al Nodo 2 (`esp32-water-01`). Al disponer de una única placa física en esta práctica, el firmware integra temporalmente ambos subsistemas publicando en tópicos MQTT separados para desacoplarlos sin cambios de backend al sumar hardware.

---

## 2. Responsabilidad de este Nodo (Sin Lógica de Negocio)

Este ESP32 actúa únicamente como **nodo de campo (sensores + actuación física)**:

1. **Publica telemetría real (`simulated: false`)** en `<base>/telemetria/hidrico`, `<base>/telemetria/ambiente` y `<base>/telemetria/acceso`.
2. **Ejecuta acciones** escuchando el estado autorizado por el Coordinador en `<base>/estado/actuadores` (`fan_state`: `"ON"` / `"OFF"` sobre `GPIO 21` y `valve_state`: `"OPEN"` / `"CLOSED"`, con `retain: true`).
3. **Toda la lógica de decisión** (órdenes crudas de `<base>/control/...`, alertas, umbral térmico, interbloqueo `REJECTED_INTERLOCK` e histéresis) vive en el **Coordinador Edge** (alojado en Node-RED durante Fase 2 y en el ESP32 Gateway en Fase 3).

---

## 3. Tópicos MQTT del Nodo *(Transporte Provisorio — Fase 2)*

> **Importante (transición a Fase 3 con ESP32 Gateway):** mientras el Coordinador Edge corre en Node-RED sin el ESP32 Gateway físico, este nodo utiliza **Wi-Fi + MQTT directo** como enlace temporal hacia/desde el Coordinador. Cuando entre en operación el **ESP32 Gateway con ESP-NOW**, este nodo **dejará de usar MQTT** (se reemplaza únicamente el módulo `mqtt_transport` por `espnow_transport`):
> - Los tópicos MQTT (`bunker/g5/...`) **no desaparecen del sistema**, sino que pasan a ser publicados/gestionados exclusivamente por el **ESP32 Gateway** hacia Cloud.
> - En particular, la suscripción de este nodo a `bunker/g5/estado/actuadores` es **provisoria de esta etapa** y se sustituirá por un comando binario `OPEN`/`CLOSE` por ESP-NOW desde el Gateway.

### A. Telemetría saliente (Nodo → Coordinador/Broker, provisorio por MQTT)

- **Tópico:** `bunker/g5/telemetria/hidrico` (`QoS 0`, `retain: false`, cada 10 s o ante cambio)
```json
{
  "device_id": "esp32-water-01",
  "tank_level_pct": 76.4,
  "leak_detected": false,
  "valve_state": "OPEN",
  "simulated": true,
  "timestamp": "2026-11-26T16:30:00Z"
}
```

### B. Estado autorizado entrante (Coordinador → Nodo, provisorio por MQTT)

- **Tópico:** `bunker/g5/estado/actuadores` (`QoS 1`, `retain: true`)
```json
{
  "valve_state": "CLOSED",
  "valve_mode": "AUTO",
  "valve_error": "interlock_active",
  "command_result": "REJECTED_INTERLOCK",
  "timestamp": "2026-11-26T16:31:05Z"
}
```
El nodo lee únicamente `valve_state` (`"OPEN"` / `"CLOSED"`) y actúa si difiere de su estado actual. En Fase 3 esta orden llegará por radio ESP-NOW desde el Gateway y `estado/actuadores` quedará solo para reportar a Cloud/Dashboard.

---

## 4. Estructura Modular del Firmware

Ubicación en el repositorio: `lucianosalgado/esp32_hidrico/`

| Archivo | Responsabilidad |
| :--- | :--- |
| `esp32_hidrico.ino` | Punto de entrada (`setup` / `loop`), orquesta los módulos |
| `config.h` | Constantes de tiempos, buffer MQTT y construcción de tópicos |
| `secrets.h` / `secrets.h.example` | Credenciales locales Wi-Fi y broker MQTT (`secrets.h` ignorado por Git) |
| `node_state.h` | Estructura de estado compartido (`WaterNodeState`) |
| `sensors_hw.h/.cpp` | Lectura de hardware real: SCD30 (I²C), SEN0193 (ADC), botón escotilla (`GPIO 47`) y LED extractor (`GPIO 21`) |
| `sensors_sim.h/.cpp` | Simulación opcional de sensores (tanque y fuga) para pruebas sin hardware |
| `valve_actuator.h/.cpp` | Actuación de la válvula; reemplazable por servo/electroválvula real |
| `wifi_manager.h/.cpp` | Conexión Wi-Fi STA y reconexión no bloqueante |
| `time_sync.h/.cpp` | Sincronización NTP y timestamps ISO-8601 UTC |
| `mqtt_transport.h/.cpp` | Cliente MQTT, publicación de telemetría y suscripción a `estado/actuadores` |
| `serial_cli.h/.cpp` | Consola interactiva por Monitor Serie para pruebas |

---

## 5. Configuración de Credenciales (`secrets.h`) y Compilación

En C++/Arduino las credenciales no se leen de un `.env` en tiempo de ejecución; la buena práctica estándar es usar un header local **`secrets.h`** ignorado por Git (`**/secrets.h` en `.gitignore`) acompañado de la plantilla **`secrets.h.example`**:

1. Copia `secrets.h.example` a `secrets.h` y completa `WIFI_SSID`, `WIFI_PASS` y los datos del broker MQTT (`test.mosquitto.org:1883`, prefijo `bunker/g5`, igual que en `flows.json`).
2. Instala las librerías requeridas con `arduino-cli`:
   ```bash
   arduino-cli lib install "PubSubClient" "ArduinoJson"
   ```
3. Compila, flashea y abre el monitor con los scripts del proyecto:
   ```bash
   cd lucianosalgado/esp32_hidrico
   ../scripts/build.sh .
   ../scripts/flash.sh .
   ../scripts/monitor.sh
   ```

---

## 6. Simulación de Datos Fake y Comandos por Monitor Serie

- **Simulación automática:** cada 10 s actualiza el nivel del tanque (sube si la válvula está abierta y baja si está cerrada) y publica telemetría en `bunker/g5/telemetria/hidrico`.
- **Comandos interactivos por Monitor Serie (`115200` baudios):**
  - `status` — muestra estado Wi-Fi, MQTT, tanque, fuga y válvula
  - `fuga` / `secar` — simula agua en suelo (`true`) o suelo seco (`false`) y publica al instante
  - `nivel <0-100>` — fija manualmente el porcentaje fake del tanque (ej. `nivel 45`)
  - `sim on` / `sim off` — activa o pausa la variación automática del tanque
  - `pub` — fuerza publicación inmediata de telemetría
  - `help` — lista los comandos disponibles

---

[⬅️ Volver a la portada de la Wiki](Home)
