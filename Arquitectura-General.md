# 1. Arquitectura General del Sistema

## 1. Visión Holística

BunkerOS implementa un modelo jerárquico **Edge-to-Cloud** que equilibra la capacidad de respuesta inmediata ante incidentes físicos (Edge) con la potencia de agregación, correlación de datos y supervisión remota (Cloud).

### Tabla Resumen del Stack Tecnológico

| Capa | Tecnologías | Propósito |
| :--- | :--- | :--- |
| **Cloud** | Node-RED (en Nube) + Dashboard 2.0 | Supervisión remota, reglas contextuales, histórico y control manual |
| **Servicios Externos** | OpenWeatherMap API | Contexto meteorológico exterior (lluvia, tormenta, temperatura exterior) |
| **Broker** | MQTT | Mensajería asíncrona, desacoplada y estandarizada bajo `bunker/g5/...` |
| **Edge Gateway** | ESP32 (Wi-Fi + WebServer HTTP + ESP-NOW) | Puente Cloud/P2P e interfaz web de emergencia local |
| **Edge Subterráneo** | ESP32 + Sensores/Actuadores físicos | Reflejos de latencia cero (< 5 ms) e interbloqueos de seguridad |

### Diagrama de Arquitectura
![Diagrama de Arquitectura BunkerOS](img/arq.svg)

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
      │ ESP32 #1: Soporte Vital y Acceso│             │    ESP32 #2: Gestión Hídrica    │
      │  • DHT22 (Temp / Humedad)       │◄───ESP-NOW──►  • Sensor nivel de agua         │
      │  • MQ-2 (Gases tóxicos/humo)    │             │  • Sensor gotas (filtración)    │
      │  • Reed switch (escotilla)      │             │  • Servomotor / Válvula de corte│
      │  • Relé Ventilador extracción   │             └─────────────────────────────────┘
      └─────────────────────────────────┘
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
* **Nodo 1 - Soporte Vital, Ambiente y Acceso:**
  * Monitorea temperatura, humedad relativa y presencia de gases/humo.
  * Supervisa el estado de la escotilla de acceso mediante sensor magnético (Reed switch).
  * Controla el extractor/ventilador de aire.
* **Nodo 2 - Gestión Hídrica:**
  * Detecta fugas o filtraciones en el suelo mediante sensor de contacto resistivo.
  * Monitorea el nivel de reserva de agua potable en el tanque.
  * Controla la electroválvula/servomotor de corte de agua.

---

## 3. Variables de Entorno y Configuración de Despliegue

Para cumplir con las buenas prácticas de arquitectura y desacoplar la configuración del código fuente (evitando pisar flujos entre entornos locales, Codespaces y producción), el sistema se parametriza mediante **Variables de Entorno** (definidas en el sistema operativo / variables de ejecución o en el apartado `env` de los flujos de Node-RED):

| Variable de Entorno | Tipo | Valor por Defecto | Propósito y Ámbito |
| :--- | :--- | :--- | :--- |
| `MQTT_BASE_TOPIC` | `string` | `bunker/g5` | **Prefijo base del bus MQTT**. Permite aislar entornos de desarrollo en brokers públicos compartidos (ej: `bunker/g5/dev_luciano`), evitando colisiones y tormentas de telemetría entre compañeros. En producción / Codespaces se establece en `bunker/g5`. |
| `SIMULATION_INTERVAL_SEC` | `number` | `10` | **Frecuencia del reloj de simulación de telemetría Edge** (en segundos). Define la cadencia del pulso periódico en el nodo `Reloj de simulacion` (10s por defecto), gobernando la tasa de emisión de sensores ambientales e hídricos. |
| `OPENWEATHER_API_KEY` | `string` | *(Requerida para clima en vivo)* | **Credencial de acceso a la API OpenWeatherMap**. Si no se suministra, el módulo emite aviso informativo en la UI sin bloquear el funcionamiento offline del búnker. |
| `OPENWEATHER_CITY` | `string` | `Vigo,ES` | **Ubicación geográfica del refugio** para la consulta meteorológica externa (temperatura exterior, lluvia y riesgo de tormenta). Formato: `Ciudad,CódigoPaís`. |

### Estrategia de Inyección y Despliegue Robusto (Zero-Config)
El sistema implementa una arquitectura de configuración en capas (**defensiva y con tolerancia a fallos**), pensada para que cualquier evaluador pueda importar y desplegar `flows.json` directamente sin configurar variables previas en su sistema operativo:

1. **Variables de Pestaña Nativas (`env` en `flows.json`):**
   * Cada pestaña del flujo en Node-RED tiene sus variables embebidas con valores predeterminados operativos:
     * Pestaña Meteorología: `OPENWEATHER_CITY = "Vigo,ES"` (y `OPENWEATHER_API_KEY` opcional).
     * Pestañas Cloud, Edge y Centro de Control: `MQTT_BASE_TOPIC = "bunker/g5"`, `SIMULATION_INTERVAL_SEC = 10`
2. **Fallback en Código JavaScript (`Function Nodes`):**
   * En todas las funciones JavaScript, la lectura utiliza el operador de coalescencia / fallback seguro:
     * `const baseTopic = (env.get("MQTT_BASE_TOPIC") || "bunker/g5").trim();`
     * `const city = (env.get("OPENWEATHER_CITY") || "Vigo,ES").trim() || "Vigo,ES";`
3. **Suscripción MQTT Robusta:**
   * Dado que los nodos core MQTT de Node-RED resuelven `${VAR}` solo a nivel de sistema operativo y no en el scope de pestañas, las suscripciones y publicaciones por defecto están fijadas en el estándar oficial `bunker/g5/#`. Para cambiar de prefijo, se puede sobreescribir la variable de entorno a nivel de proceso del sistema o editar la pestaña de configuración.
4. **Sobreescritura Externa Opcional (`.env` / OS):**
   * Si se despliega en un entorno automatizado o contenedor, las variables del sistema operativo tienen prioridad máxima:
     ```bash
     MQTT_BASE_TOPIC=bunker/g5
     SIMULATION_INTERVAL_SEC=10
     OPENWEATHER_API_KEY=tu_api_key_aqui
     OPENWEATHER_CITY=Vigo,ES
     ```

> [!TIP]
> Para consultar la guía paso a paso con los comandos de instalación de Node-RED, Dashboard 2.0 y ejecución en GitHub Codespaces o Cloud, consulta: **[Guía de Ejecución y Puesta en Marcha](Guia-de-Ejecucion)**.
