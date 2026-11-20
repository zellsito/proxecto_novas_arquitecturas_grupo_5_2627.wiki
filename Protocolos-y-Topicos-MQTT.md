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

### B. Eventos y Alertas Críticas (ESP32 $\rightarrow$ Node-RED)
*Publicación instantánea al detectarse una anomalía física.*

| Tópico | QoS | Retain | Descripción |
| :--- | :--- | :--- | :--- |
| `bunker/g5/alerta/fuga` | 1 | `true` | Alerta inmediata de agua en el suelo |
| `bunker/g5/alerta/humo` | 1 | `true` | Alerta de detección de concentración peligrosa de gases |
| `bunker/g5/alerta/escotilla` | 1 | `true` | Apertura no autorizada o fuera de horario |

### C. Comandos y Control Remoto (Node-RED $\rightarrow$ ESP32)
*Enviados por el operador desde el Dashboard en la nube.*

| Tópico | QoS | Retain | Descripción |
| :--- | :--- | :--- | :--- |
| `bunker/g5/control/valvula` | 1 | `false` | Orden manual para abrir o cerrar la válvula de suministro |
| `bunker/g5/control/ventilacion` | 1 | `false` | Forzado manual del extractor de aire |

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

### Comando de Control (`bunker/g5/control/valvula`)
```json
{
  "target": "valve",
  "action": "CLOSE",
  "requested_by": "dashboard_admin",
  "timestamp": "2026-11-20T14:35:00Z"
}
```
