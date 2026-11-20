# 1. Arquitectura General del Sistema

## 1. Visión Holística

BunkerOS implementa un modelo jerárquico **Edge-to-Cloud** que equilibra la capacidad de respuesta inmediata ante incidentes físicos (Edge) con la potencia de agregación, correlación de datos y supervisión remota (Cloud).

### Diagrama de Arquitectura
![Diagrama de Arquitectura BunkerOS](arq.svg)

---

### Representación Esquemática de Capas

```
========================================================================================================
                                       🌍 SERVICIOS EXTERNOS
                                    [ API: OpenWeatherMap ]
========================================================================================================
                                                │
                                                │ HTTPS GET (Pronóstico de lluvia, tormentas, temp ext.)
                                                ▼
========================================================================================================
                                      ☁️ CAPA CLOUD (Nube)
                      ┌────────────────────────────────────────────────────────┐
                      │                 Node-RED en la Nube                    │
                      │  • Ingesta y normalización de telemetría               │
                      │  • Correlación con OpenWeatherMap                      │
                      │  • Dashboard 2.0 (Supervisión y control humano)        │
                      │  • Almacenamiento histórico de eventos                 │
                      └──────────────────────────┬─────────────────────────────┘
                                                 │
                                                 │ MQTT (TLS opcional)
                                                 ▼
                      ┌────────────────────────────────────────────────────────┐
                      │              Broker MQTT Central                       │
                      │  (Tópicos estructurados bajo prefijo bunker/g5/...)    │
                      └──────────────────────────┬─────────────────────────────┘
                                                 │
                                                 │ MQTT sobre WiFi / Internet
                                                 ▼
========================================================================================================
                                  🏠 CAPA EDGE: RED LOCAL & GATEWAY
========================================================================================================
                                       [ ESP32 Gateway ]
                 ┌─────────────────────────────────────────────────────────────┐
                 │  • Conexión WiFi STA hacia el Router del búnker             │
                 │  • WebServer HTTP local (192.168.1.X / bunker.local)        │
                 │  • Puente ESP-NOW <-> MQTT                                  │
                 │  • Display LCD 16x2 / Buzzer de advertencia                 │
                 └──────────────────────────────┬──────────────────────────────┘
                                                │
                                                │ Radiofrecuencia ESP-NOW (Canal 6 fijo)
                                                ▼
========================================================================================================
                                🛡️ CAPA EDGE: NODOS SUBTERRÁNEOS P2P
========================================================================================================
      ┌─────────────────────────────────┐             ┌─────────────────────────────────┐
      │     ESP32 #1: Soporte Vital     │             │    ESP32 #2: Gestión Hídrica    │
      │  • DHT22 (Temp / Humedad)       │◄───ESP-NOW──►  • Sensor nivel de agua         │
      │  • MQ-2 (Gases tóxicos/humo)    │             │  • Sensor gotas (filtración)    │
      │  • Relé Ventilador extracción   │             │  • Servomotor / Válvula de corte│
      └─────────────────────────────────┘             └─────────────────────────────────┘
```

---

## 2. Desglose de Componentes

### A. Capa Cloud (Nube)
* **Node-RED en Nube:** Motor central de orquestación, reglas estratégicas y dashboard para el usuario/operador.
* **Broker MQTT:** Facilita la comunicación asíncrona y desacoplada entre el Gateway local y los servicios en la nube.
* **OpenWeatherMap:** Provee telemetría meteorológica externa (temperatura exterior, probabilidad de precipitación, alertas climáticas) para correlacionar con las condiciones internas del refugio.

### B. Capa Edge (Superficie / Gateway)
* **ESP32 Gateway:**
  * Opera en modo dual: interfaz Wi-Fi (conectado a la red local) y radio ESP-NOW (comunicación con nodos bajo tierra).
  * Aloja un **Servidor Web HTTP local** para acceso de emergencia directo desde cualquier teléfono o PC conectada al router local, garantizando control incluso si la conexión a internet de la nube se interrumpe.

### C. Capa Edge (Nodos Subterráneos de Misión Crítica)
* **Nodo 1 - Soporte Vital y Ambiente:**
  * Monitorea temperatura, humedad relativa y presencia de gases/humo.
  * Controla el extractor/ventilador de aire.
* **Nodo 2 - Gestión Hídrica y Accesos:**
  * Detecta fugas o filtraciones en el suelo mediante sensor de contacto resistivo.
  * Monitorea el nivel de reserva de agua potable en el tanque.
  * Supervisa el estado de la escotilla de acceso mediante sensor magnético (Reed switch).
  * Controla la electroválvula/servomotor de corte de agua.
