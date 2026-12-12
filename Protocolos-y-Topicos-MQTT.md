# 3. Protocolos de Comunicación y Tópicos MQTT

Para garantizar interoperabilidad y orden entre los microcontroladores ESP32 y el servidor Node-RED en la nube, se define un esquema de tópicos estructurado bajo el prefijo `bunker/g5/`.

---

## 1. Catálogo de Tópicos MQTT

### A. Telemetría Periódica (ESP32 $\rightarrow$ Node-RED)
*Publicación cada 5 a 10 segundos, o inmediatamente tras un cambio significativo.*

| Tópico | QoS | Retain | Descripción |
| :--- | :--- | :--- | :--- |
| `bunker/g5/telemetria/ambiente` | 0 | `false` | Mediciones de temperatura, humedad relativa y gas |
| `bunker/g5/telemetria/hidrico` | 0 | `false` | Nivel de reserva de agua (%) y estado de electroválvula |
| `bunker/g5/telemetria/acceso` | 1 | `true` | Estado actual de la escotilla de entrada (`open` / `closed`) |
| `bunker/g5/telemetria/co2` | 0 | `false` | Medición local de CO₂ / calidad de aire en superficie (MQ-135 del `esp32-coord-01`) |

### B. Alertas Críticas y Ambientales (ESP32 $\rightarrow$ Node-RED)
*Publicación instantánea al detectarse una anomalía física, con retención (`retain: true`) para sincronizar a clientes nuevos y garantizar el ciclo de vida completo de cada incidencia.*

| Tópico | QoS | Retain | Evento Principal / Despeje | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `bunker/g5/alerta/fuga` | 1 | `true` | `WATER_LEAK_TRIGGERED` / `WATER_LEAK_CLEARED` | Alerta inmediata de agua en el suelo / Resolución de fuga |
| `bunker/g5/alerta/hidrico` | 1 | `true` | `LOW_WATER_LEVEL` / `WATER_LEVEL_RECOVERED` | Alerta cuando el nivel del tanque está por debajo del 60% / Recuperación |
| `bunker/g5/alerta/escotilla` | 1 | `true` | `UNAUTHORIZED_HATCH_OPEN` / `HATCH_ALERT_CLEARED` | Apertura no autorizada con perímetro armado / Perímetro asegurado |
| `bunker/g5/alerta/temperatura` | 1 | `true` | `HIGH_TEMPERATURE` / `TEMPERATURE_NORMAL` | Alerta de temperatura elevada en cabina (>= 25 °C) / Normalizada |
| `bunker/g5/alerta/humedad` | 1 | `true` | `HIGH_HUMIDITY` / `HUMIDITY_NORMAL` | Alerta de humedad relativa elevada (>= 70 %) / Normalizada |
| `bunker/g5/alerta/co2` | 1 | `true` | `HIGH_CO2` / `CO2_NORMAL` | Alerta de CO₂ elevado en superficie (>= 1000 ppm, MQ-135) / Normalizado (<= 850 ppm) |


### C. Eventos y Confirmaciones de Actuadores (ESP32 $\rightarrow$ Node-RED)
| Tópico | QoS | Retain | Eventos Clave | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `bunker/g5/evento/hidrico` | 0 / 1 | `false` / `true` | `VALVE_CLOSED` / `VALVE_OPENED` | Cierre al 100% / Apertura por debajo del 80% |
| `bunker/g5/evento/ventilacion` | 0 / 1 | `false` / `true` | `FAN_OFF` / `FAN_ON` | Apagado / Encendido del extractor de aire |
| `bunker/g5/estado/actuadores` | 1 | `true` | `REJECTED_INTERLOCK`, `REJECTED_SAFETY_OVERRIDE` | Estado consolidado de modos (`AUTO`/`MANUAL`) y rechazos de comando |
| `bunker/g5/evento/seguridad` | 1 | `true` | `ACCEPTED_ARM` / `ACCEPTED_DISARM` | Cambio de modo de protección perimetral |


### D. Comandos y Control Remoto (Node-RED $\rightarrow$ ESP32)
*Enviados por el operador desde el Dashboard en la nube.*

| Tópico | QoS | Retain | Descripción |
| :--- | :--- | :--- | :--- |
| `bunker/g5/control/valvula` | 1 | `false` | Orden manual para abrir, cerrar o poner en `AUTO` la válvula de suministro |
| `bunker/g5/control/ventilacion` | 1 | `false` | Forzado manual (`ON` / `OFF` / `AUTO`) del extractor de aire |
| `bunker/g5/control/seguridad` | 1 | `false` | Armado o desarmado del perímetro (`ARM` / `DISARM`) |

---

## 2. Esquemas de Payload JSON Estándar

### Telemetría Ambiental (`bunker/g5/telemetria/ambiente`)
```json
{
  "device_id": "esp32-env-01",
  "temperature_c": 23.4,
  "humidity_pct": 52.1,
  "gas_ppm": 120,
  "fan_state": "OFF",
  "timestamp": "2026-11-20T14:30:00Z"
}
```

### Telemetría Hídrica (`bunker/g5/telemetria/hidrico`)
```json
{
  "device_id": "esp32-water-01",
  "tank_level_pct": 82,
  "leak_detected": false,
  "valve_state": "OPEN",
  "timestamp": "2026-11-20T14:30:00Z"
}
```

### Telemetría de CO₂ en Superficie (`bunker/g5/telemetria/co2`)
```json
{
  "device_id": "esp32-coord-01",
  "co2_ppm": 512,
  "mq135_raw": 560,
  "alert_active": false,
  "simulated": false,
  "timestamp": "2026-12-12T21:55:00Z"
}
```

### Alerta Crítica de Fuga (`bunker/g5/alerta/fuga`)
```json
{
  "device_id": "esp32-water-01",
  "severity": "CRITICAL",
  "event": "WATER_LEAK_TRIGGERED",
  "action_taken": "VALVE_CLOSED_IMMEDIATELY",
  "timestamp": "2026-11-20T14:31:05Z"
}
```

### Alerta de Humedad / Temperatura (`bunker/g5/alerta/humedad` o `bunker/g5/alerta/temperatura`)
```json
{
  "device_id": "esp32-env-01",
  "severity": "WARNING",
  "event": "HIGH_HUMIDITY",
  "alert_id": "humedad",
  "text": "Humedad elevada (>= 70 %)",
  "active": true,
  "value": 78.5,
  "timestamp": "2026-11-22T14:40:00Z"
}
```

### Comando de Control (`bunker/g5/control/valvula`)
```json
{
  "target": "valve",
  "action": "CLOSE",
  "requested_by": "dashboard_admin",
  "timestamp": "2026-11-20T14:35:00Z"
}
```

---

## 3. Jerarquía de Tópicos y Transición hacia el ESP32 Gateway

### Árbol Jerárquico del Bus MQTT
Todos los tópicos siguen una estructura jerárquica de tres niveles (`<prefijo>/<categoría>/<recurso>`) bajo `MQTT_BASE_TOPIC` (`bunker/g5`):

```text
bunker/g5/
├── telemetria/   (Edge → Cloud)  ambiente | hidrico | acceso | co2
├── alerta/       (Edge → Cloud)  fuga | hidrico | escotilla | temperatura | humedad | co2
├── evento/       (Edge → Cloud)  hidrico | ventilacion | seguridad
├── estado/       (Edge → Cloud)  actuadores
└── control/      (Cloud → Edge)  valvula | ventilacion | seguridad
```

### Tráfico Permanente vs. Enlace Provisorio de Fase 2

| Plano de comunicación | Etapa actual (Fase 2 — sin ESP32 Gateway físico) | Etapa objetivo (Fase 3 — con ESP32 Gateway + ESP-NOW) | ¿Desaparece el tópico? |
| :--- | :--- | :--- | :---: |
| **Frontera Edge ↔ Cloud** (`telemetria/`, `alerta/`, `evento/`, `estado/`, `control/`) | Coordinador Edge (Node-RED) ↔ Broker MQTT ↔ Cloud/Dashboard | **ESP32 Gateway** ↔ Broker MQTT ↔ Cloud/Dashboard | **No (permanente)** |
| **Nodo de Campo → Coordinador** *(ej. `esp32_hidrico` publicando en `telemetria/hidrico`)* | El ESP32 físico publica directo al broker MQTT | El ESP32 físico deja de usar MQTT y envía tramas **ESP-NOW** al Gateway; el **Gateway** publica `telemetria/hidrico` | **Solo cambia el emisor** (pasa al Gateway) |
| **Coordinador → Nodo de Campo** *(ej. `esp32_hidrico` suscrito a `estado/actuadores`)* | El ESP32 físico escucha `estado/actuadores` como canal provisorio de actuación | El ESP32 físico deja de suscribirse a MQTT y recibe `OPEN`/`CLOSE` por **ESP-NOW** desde el Gateway; `estado/actuadores` queda solo para Cloud/Dashboard | **Desaparece esa suscripción en el nodo** |

> [!NOTE]
> El contrato MQTT de la frontera **Gateway ↔ Cloud** es **inmutable** entre fases: al introducir el ESP32 Gateway en Fase 3, Node-RED Cloud y el Dashboard 2.0 no requieren ningún cambio de tópicos.
