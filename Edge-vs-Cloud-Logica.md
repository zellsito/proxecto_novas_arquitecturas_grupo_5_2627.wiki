# 2. Edge vs Cloud: Reparto de Lógica y Anti-Colisión

Uno de los desafíos más críticos al integrar microcontroladores Edge con plataformas en la nube como Node-RED es **evitar que ambas capas colisionen (se pisen)** enviando órdenes contradictorias a los actuadores físicos.

BunkerOS resuelve este problema mediante el patrón arquitectónico de **Jerarquía por Interbloqueo de Seguridad (Safety Interlock Pattern)**.

---

## 1. El Principio Rector

> **"El Edge tiene autoridad absoluta sobre la Seguridad Física; la Nube tiene autoridad sobre la Estrategia, la Optimización y el Contexto."**

* **Edge (ESP32): Reflejos autónomos de latencia cero (< 5 ms).** Actúa inmediatamente ante situaciones de peligro vital sin esperar la confirmación de la nube.
* **Cloud (Node-RED): Supervisión global y enriquecimiento de contexto.** Analiza tendencias, correlaciona con el clima exterior (OpenWeatherMap) y permite órdenes manuales remotas siempre y cuando no violen la seguridad local.

---

## 2. Matriz de Decisión y Reparto de Responsabilidades

| Evento / Sensor | Acción en Edge (ESP32) | Acción en Cloud (Node-RED) | ¿Quién gana en conflicto? |
| :--- | :--- | :--- | :--- |
| **Detección de Fuga de Agua** | Cierra la válvula inmediatamente por hardware (< 5 ms). Emite alerta MQTT `alerta/fuga`. | Registra la incidencia histórica en auditoría y actualiza el banner consolidado. | **Gana Edge.** La válvula queda en bloqueo local (*Interlock*). |
| **Comando "Abrir Válvula" desde Dashboard** | Evalúa el estado del sensor de agua: si hay humedad residual, **rechaza el comando** y responde con `REJECTED_INTERLOCK`. | Envía la orden `OPEN` por MQTT tras solicitud del operador. | **Gana Edge.** Previene inundaciones causadas por errores humanos. |
| **Escotilla Abierta + Pronóstico de Tormenta** | Mantiene monitorizado el estado físico (abierta/cerrada) y emite `alerta/escotilla` si está armada. | Consulta **OpenWeatherMap**. Si detecta tormenta/lluvia y escotilla abierta, emite alerta de correlación climática. | **Node-RED enriquece el contexto;** Edge reporta el estado físico. |
| **Calidad de Aire / Temperatura y Humedad** | Detecta umbrales críticos locales (Temp >= 25 °C, Humedad >= 70 %) y emite alertas MQTT formales (`alerta/temperatura`, `alerta/humedad`). Fuerza ventilación. | Visualiza métricas, ingesta eventos en auditoría y no calcula umbrales falsos en la UI. | **Gana Edge.** Prioridad de supervivencia y fuente de verdad local. |

---

## 3. Mecanismo Técnico Anti-Colisión (Flujo de Comandos)

Para asegurar que un comando enviado desde Node-RED no sobreescriba un estado de emergencia local, el ESP32 implementa una máquina de estados finitos (FSM):

```mermaid
stateDiagram-v2
    [*] --> Standby: Sistema Normal
    Standby --> BloqueoEmergencia: Detección Fuga / Humo
    BloqueoEmergencia --> BloqueoEmergencia: Comando Cloud Ignorado (Rechazo)
    BloqueoEmergencia --> Standby: Reset Físico Manual
    
    Standby --> EjecutandoComandoCloud: Comando Remoto Válido
    EjecutandoComandoCloud --> Standby: Fin Ejecución
```

### Reglas de Implementación en Código:
1. **Validación de Precondiciones:** Toda función de actuación en el ESP32 (ej: `setValveState(bool open)`) comprueba primero las banderas de emergencia locales (`isWaterDetected()`).
2. **Confirmación de Estado (Feedback Loop):** El dashboard de Node-RED nunca asume que un actuador cambió de estado solo por haber enviado un comando. El dashboard solo actualiza la interfaz cuando recibe el tópico de telemetría de confirmación emitido por el ESP32 (`bunker/g5/telemetria/hidrico`).
3. **Frontend Presentacional (Dumb View):** La interfaz de usuario no realiza evaluaciones matemáticas de umbrales ni genera alertas sintéticas. Consume directamente el array `alerts` y el histórico de `events` originados en el bus MQTT, garantizando que todos los clientes visualicen idéntica fuente de verdad.
