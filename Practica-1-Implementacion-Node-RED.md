# Implementación en Node-RED: Flujos, Nodos y Dinámica de Comunicación

En esta sección se detalla el funcionamiento interno de **BunkerOS** dentro del motor **Node-RED**. Se desglosa la arquitectura de comunicación por eventos, cómo interactúa el frontend mediante WebSockets con el backend, la integración con la API externa de OpenWeatherMap, el transporte asíncrono MQTT y el desacoplamiento entre las reglas críticas de seguridad (Edge) y la correlación contextual (Cloud).

---

## Práctica 1 · Integración con OpenWeatherMap
Node-RED, desplegado en GitHub Codespaces, consulta periódicamente la información meteorológica de Vigo y muestra el resultado en la tarjeta «Clima exterior» del dashboard de BunkerOS. El módulo meteorológico refleja las condiciones exteriores obtenidas desde OpenWeatherMap, mientras que las lecturas interiores mostradas en la interfaz proceden de la simulación local del sistema.

<p align="center">
  <a href="https://github.com/user-attachments/assets/7626d744-8ec1-4cf7-b9bb-e961f2ae40fe">
    <img src="https://github.com/user-attachments/assets/7626d744-8ec1-4cf7-b9bb-e961f2ae40fe"
         alt="Dashboard BunkerOS - Vista general en operación normal"
         width="900" />
  </a>
</p>

<p align="center">
  <em>Figura. Vista general del Dashboard integrado de BunkerOS en operación normal. Se muestran el estado del refugio, la información meteorológica de Vigo, los sensores ambientales y los controles de actuadores.</em>
</p>

---

## 1. Visión General de la Comunicación en Node-RED

El sistema se organiza en cuatro pestañas de flujos que operan de forma asíncrona, desacoplada y orientada a eventos:

```
[ Frontend: Dashboard 2.0 ]
       ▲
       │  WebSocket bidireccional (Node-RED runtime)
       ▼
[ Backend Cloud (Ingesta & Correlación) ] ◄─── REST HTTPS ─── [ API OpenWeatherMap ]
       ▲
       │  MQTT (bunker/g5/...) sobre broker Mosquitto (test.mosquitto.org:1883)
       ▼
[ Coordinador Edge (Simulador ESP32, Sensores e Interbloqueos) ]
```

### Dinámica de transporte:
1. **Frontend $\leftrightarrow$ Backend (WebSockets):** La interfaz visual (`Node-RED Dashboard 2.0`) se comunica en tiempo real con el runtime de Node-RED mediante WebSockets. Los comandos de usuario (ej. cambiar el estado de la ventilación o de la válvula) se envían al backend, y el backend publica de vuelta el estado consolidado del búnker hacia la UI sin necesidad de recargar la página.
2. **Backend $\leftrightarrow$ Servicio Meteorológico (HTTPS REST):** Cada 15 minutos, un cron en Node-RED realiza una petición GET segura a la API de OpenWeatherMap consultando los datos de Vigo. Los normaliza y los inyecta en el estado global.
3. **Backend $\leftrightarrow$ Edge Coordinador (MQTT Mosquitto):** La capa Cloud y la capa Edge se comunican exclusivamente a través del broker MQTT. No hay dependencias en memoria directa ni variables compartidas entre el Edge y la Nube: todo viaja formateado en JSON con tópicos bajo el prefijo `bunker/g5/...`.

---

## 2. Flujo 1: Meteorología Exterior (OpenWeatherMap)

Este flujo se encarga de obtener las condiciones climáticas de la superficie (Vigo) para que el búnker conozca el contexto exterior y pueda predecir riesgos (por ejemplo, tormentas o lluvias que puedan inundar el acceso si la escotilla queda abierta).

![Flujo de Meteorología en Node-RED](img/clima.jpg)

### Componentes y funcionamiento:
* **`Consultar cada 15 min` (`inject`):** Temporizador que arranca la consulta al desplegar y luego repite periódicamente cada 15 minutos para optimizar la cuota de la API pública.
* **`Configurar consulta HTTPS` (`function`):** Obtiene de forma defensiva la clave `OPENWEATHER_API_KEY` y la ciudad `OPENWEATHER_CITY` (Vigo, ES) desde las variables de entorno de Node-RED (`env.get()`). Arma la URL con parámetros en unidades métricas e idioma español.
* **`OpenWeatherMap` (`http request`):** Cliente HTTP asíncrono que realiza la petición `GET` a `api.openweathermap.org`.
* **`Validar y formatear` (`function`):** Valida que la respuesta sea un JSON 200 OK. Extrae temperatura, humedad, presión atmosférica, viento y banderas booleanas (`lluvia`, `tormenta`).
* **`Error de petición HTTP` & `Mostrar fallo de conexión` (`catch`):** Si internet se corta o la API de OpenWeatherMap cae, este nodo atrapa la excepción y emite un payload de degradación elegante, asegurando que el búnker siga funcionando sin bloquearse.
* **`Adaptar clima para BunkerOS` & Link Out (`link out`):** Despacha el objeto climático normalizado (`bunkeros/weather`) hacia el backend central sin cables cruzados entre pestañas.

---

## 3. Flujo 2: Centro de Control (Frontend Dashboard 2.0)

Es la consola de supervisión y control del operador del búnker. Está diseñada con componentes de Node-RED Dashboard 2.0 (`@flowfuse/node-red-dashboard`).

![Flujo del Centro de Control en Node-RED](img/front.jpg)

### Componentes y funcionamiento:
* **`BunkerOS · Centro de control / Multi-escenario` (`ui-template`):** Componente web reactivo desarrollado con Vue 3 y Vuetify. 
  * Se conecta vía **WebSocket nativo** al runtime de Node-RED.
  * Muestra tarjetas de estado general (Normal, Aviso, Crítico), datos climáticos exteriores, telemetría interior de sensores (temperatura, humedad, nivel de agua, presencia de fuga, escotilla), indicadores visuales de actuadores (ventilador, válvula de corte, sellado perimetral) y el registro histórico de eventos de seguridad.
  * Incorpora un panel de control manual para solicitar encendido/apagado de actuadores y un laboratorio para forzar escenarios de prueba.
* **`Comandos manuales UI → MQTT` (`link out`):** Cuando el operador pulsa un botón en la interfaz (por ejemplo, «Abrir Válvula» o «Modo Automático»), el evento se emite al backend para que sea validado y enviado por MQTT hacia el Edge.
* **`Estado Consolidado desde Backend` (`link in`):** Recibe el payload completo `bunkeros/state` procesado por el backend y refresca la pantalla en milisegundos sin parpadeos.

---

## 4. Flujo 3: Edge — ESP32 Coordinador, Sensores e Interbloqueos

Representa la inteligencia local del búnker. En esta Fase 1, la lógica que residirá físicamente en el microcontrolador ESP32 está modelada como un gemelo digital de alta fidelidad, manteniendo idénticas máquinas de estado e interbloqueos de seguridad física.

![Flujo de Simulación Edge en Node-RED](img/simu1.jpg)
![Coordinador e Interbloqueos Edge en Node-RED](img/simu2.jpg)

El flujo está estructurado en cinco bloques claramente divididos:

### A. Banco de Ensayos y Simulación Periódica
* **`Reloj de simulacion` (`inject`):** Pulso periódico (cada 10 segundos por defecto) que simula el bucle `loop()` de los microcontroladores.
* **Sensores Virtuales:**
  * `Sensor ambiente DHT22 + MQ-2`: Genera temperatura y humedad interior, oscilando alrededor de condiciones normales (21 °C, 50 % HR) o desviándose si se fuerza un escenario crítico.
  * `Sensor 2 — Reed virtual`: Monitorea el estado magnético de la escotilla principal (abierta o cerrada).
  * `Sensor 3 — HC-SR04 virtual`: Simula el nivel del tanque de reserva hídrica (0 a 100 %).
  * `Sensor 4 — Detector de agua virtual`: Detecta presencia de agua o inundación en el suelo.
* **Disparadores Manuales de Escenarios:** Inyectores que permiten simular incidencias extremas con un clic (ola de calor, reserva hídrica baja, fuga de agua en suelo, escotilla abierta, o vuelta a la normalidad).

### B. Empaquetado y Publicación de Telemetría
* **`Empaquetar Ambiente` y `Empaquetar Hídrico` (`function`):** Ensamblan los payloads JSON con formato estándar ISO, estampando timestamps y estados de dispositivos.
* **Nodos `mqtt out`:** Publican la telemetría periódica hacia:
  * `bunker/g5/telemetria/ambiente`
  * `bunker/g5/telemetria/hidrico`
  * `bunker/g5/telemetria/acceso`

### C. Alertas Reactivas Locales
Antes de que la nube procese nada, el Edge evalúa los umbrales de seguridad en milisegundos:
* `Alerta de fuga`: Si el detector marca agua en el suelo, emite de inmediato a `bunker/g5/alerta/fuga` con severidad `CRITICAL`.
* `Alerta de escotilla`: Si el modo seguridad está armado y la escotilla se abre, emite a `bunker/g5/alerta/escotilla`.
* `Alerta de temperatura alta`, `Alerta de humedad alta` y `Alerta de reserva hidrica baja`: Publican avisos preventivos a sus respectivos tópicos de alerta.

### D. Coordinador Edge: Máquina de Estados (FSM) e Interbloqueos Físicos
El nodo **`Coordinador Edge (FSM & Interbloqueo)`** es el corazón de la resiliencia del refugio. Escucha tanto la telemetría local como los comandos que llegan por MQTT (`bunker/g5/control/#`):
1. **Regla de Interbloqueo Hídrico (Safety Interlock):**
   * Si hay detección de fuga de agua activa (`leak_detected === true`), el coordinador **fuerza el cierre inmediato de la válvula** (`valve_state = "CLOSED"`).
   * Si un operador desde el dashboard o desde la nube intenta mandar un comando de apertura (`OPEN`), el coordinador **rechaza la orden** emitiendo el evento `REJECTED_INTERLOCK` con severidad `CRITICAL`. La seguridad física del refugio se antepone a cualquier orden humana remota.
2. **Regla de Ventilación Térmica:**
   * Si la temperatura interior supera los 25 °C, el extractor se enciende automáticamente por seguridad (`SAFETY_OVERTEMP`).
   * Si alguien intenta apagarlo manualmente mientras la temperatura siga alta, el comando se rechaza con `REJECTED_SAFETY_OVERRIDE`.
3. **Confirmación de Estado Real:**
   * El coordinador es el único que publica el estado oficial de los actuadores hacia `bunker/g5/estado/actuadores`. El frontend nunca asume un cambio hasta que este mensaje llega de vuelta por MQTT.

### E. Despachador de Ensayos Manuales
Los botones de ensayo locales se conectan al nodo de función **`Despachar Ensayos Manuales (Env)`**, el cual resuelve dinámicamente el prefijo mediante `env.get("MQTT_BASE_TOPIC") || "bunker/g5"`, asegurando que cualquier comando de prueba viaje con el namespace correcto.

---

## 5. Flujo 4: Cloud — Ingesta, Correlación OWM y Despacho

Representa la capa de orquestación en la nube. Conecta la información meteorológica externa con los eventos locales del búnker y sirve como pasarela hacia el Dashboard.

![Flujo de Backend Cloud en Node-RED](img/backend.jpg)

### Componentes y funcionamiento:
* **`MQTT IN · Telemetría y Alertas` (`mqtt in`):** Suscriptor global conectado al broker en `bunker/g5/#`. Recibe toda la actividad del búnker (telemetrías, alertas, eventos de auditoría y estados de actuadores).
* **`1. Ingesta y Normalización` (`function`):**
  * Procesa los mensajes entrantes y mantiene en memoria (`global.get('bunkerCore')`) el gemelo digital del sistema.
  * Realiza la traducción de códigos técnicos de eventos a descripciones legibles para el operador humano (ej. convierte `VALVE_OPENED` a «Válvula de agua abierta», `REJECTED_INTERLOCK` a «Comando rechazado: Interbloqueo de seguridad por fuga activo», etc.).
  * Registra el buffer histórico de eventos de seguridad (últimos 25 eventos) y la serie temporal de mediciones ambientales para las gráficas.
* **`2. Correlación de Contexto & Estado` (`function`):**
  * **Regla de Correlación Cloud:** Cruza los datos de superficie con los sensores subterráneos. Si la escotilla de acceso está abierta (`puertaAbierta === true`) y el reporte de OpenWeatherMap indica lluvia exterior en Vigo (`meteo.lluvia === true`), dispara una alarma crítica preventiva:  
    *«¡Riesgo de inundación! Escotilla abierta durante lluvia exterior»*.
  * Consolida todo el estado en el mensaje `bunkeros/state` y lo transmite por el link out `Estado Consolidado → Dashboard`.
* **`3. Despacho de Comandos Remotos` (`function`) & `MQTT OUT`:**
  * Recibe las intenciones de control desde el dashboard vía WebSocket (`FAN_ON`, `VALVE_CLOSE`, `SEC_ARM`, etc.).
  * Valida la estructura, estampa el usuario solicitante (`requested_by: "dashboard_admin"`) y la marca temporal.
  * Publica el comando formal por MQTT al tópico correspondiente (`bunker/g5/control/...`) para que sea evaluado por el Coordinador Edge.

---

## 6. Resumen de Flujo de Datos Extremo a Extremo

Para entender cómo interactúan todas las piezas en un caso real, veamos el ciclo completo ante una **fuga de agua con intento de apertura remota**:

```
1. Sensor de suelo detecta agua 
   └─► Emite a bunker/g5/telemetria/hidrico (leak_detected: true)

2. Edge: Alerta inmediata
   └─► Dispara a bunker/g5/alerta/fuga (Severidad: CRITICAL)

3. Edge: Coordinador aplica Interbloqueo
   ├─► Cierra físicamente la válvula (valve_state = "CLOSED")
   └─► Publica estado oficial en bunker/g5/estado/actuadores

4. Cloud: Ingesta y Normalización
   ├─► Recibe telemetría, alerta y estado por MQTT
   ├─► Actualiza el buffer de auditoría con la alerta crítica
   └─► Envía bunkeros/state por WebSocket al Dashboard 2.0

5. Operador: Intenta abrir la válvula desde la web
   ├─► Dashboard envía VALVE_OPEN al backend por WebSocket
   ├─► Backend valida y publica en bunker/g5/control/valvula
   ├─► Coordinador Edge intercepta la orden, detecta leak_detected === true
   ├─► RECHAZA la orden y publica evento REJECTED_INTERLOCK
   └─► Dashboard muestra aviso sonoro/visual: "Comando rechazado por interbloqueo"
```

Esta arquitectura garantiza que, incluso si la conexión a internet o el backend en la nube fallan por completo, **el búnker nunca se inunde ni se destruya**, pues las decisiones críticas de protección física se ejecutan en el Edge sin depender de la nube.

---

[⬅️ Volver a la portada de la Wiki](Home)
