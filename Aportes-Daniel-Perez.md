# 👤 Aportes Individuales — Daniel Pérez Pérez

> **Rol:** DevOps / IoT Simulation Engineer   
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  

---

## 📋 Resumen Ejecutivo de Contribuciones

Como **DevOps / IoT Simulation Engineer** del proyecto BunkerOS, mi responsabilidad principal se centró en la concepción, implementación y despliegue de la **capa de simulación de sensores virtuales (Edge ESP32)**, la infraestructura de comunicación de telemetría y alertas mediante el broker MQTT Mosquitto, y la configuración de escenarios de inyección de fallas críticas.

A continuación se detalla el desglose de tareas técnicas desarrolladas con evidencia de diseño e implementación:

---


# ☁️ PRÁCTICA 1 — SIMULACIÓN E INTEGRACIÓN CLOUD

## 🛠️ 1. Simulación de Sensores Virtuales ESP32 y Telemetría

* **Desarrollo de Nodos de Generación de Telemetría:**
  * Implementación del subflujo/nodo `Simulador Esp32-ambiente`: Generación periódica de temperatura ambiente y humedad relativa con variaciones continuas.
  * Implementación del subflujo/nodo `Simulador Esp32-Hidrico`: Simulación de nivel de reserva hídrica y sensor de presencia de agua / fugas en el suelo.
  * Implementación del subflujo/nodo `Simulador Esp32-Acceso`: Simulación del estado magnético de la escotilla principal (abierta / cerrada).
* **Ciclo de Inyección Periódica:** Configuración de inyectores temporizados automáticos (intervalos de 5 segundos) emulando los bucles `loop()` de microcontroladores Edge.
* **Empaquetado JSON:** Conformado de payloads estructurados bajo las directrices del contrato de datos de BunkerOS.

---

## 📡 2. Integración MQTT y Despliegue de Comunicaciones

* **Configuración del Broker:** Despliegue y vinculación con el broker público `test.mosquitto.org` / broker de desarrollo en puerto `1883`.
* **Publicación en Tópicos de Telemetría:**
  * `bunker/g5/telemetria/ambiente`: Publicación de temperatura y humedad.
  * `bunker/g5/telemetria/hidrico`: Publicación de reservas y nivel de tanque.
  * `bunker/g5/telemetria/acceso`: Publicación de posición de escotilla.
* **Publicación y Recepción de Alertas:**
  * Configuración de nodos emisores hacia `bunker/g5/alerta/fuga` y suscriptores generales en `bunker/g5/telemetria/#` y `bunker/g5/alerta/#` para monitorización en tiempo real.

---

## 🧪 3. Laboratorio de Inyección de Fallas y Escenarios Críticos

* **Lógica de Control de Escenarios:**
  * Diseño del nodo de función `Control escenarios` para pruebas de estrés y validación funcional.
  * Disparadores manuales para forzar:
    * Inyección de temperatura crítica / alta.
    * Inyección de humedad crítica / alta.
    * Inyección de nivel de reserva de agua baja.
    * Inyección de estado de filtración / fuga de agua activa.
    * Inyección de escotilla de acceso abierta.
    * Inyección de restablecimiento de normalidad en el sistema.
* **Detección Rápida de Umbrales:** Funciones para disparo reactivo de alertas locales (`Alerta de fuga`, `Alerta de escotilla`).

---

## 📚 4. Artefactos y Código Entregado

* **Flujos de Simulación y Telemetría:** 
  * 📄 **[danielperez/Cloud_NodeRed_MQTT.json](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Cloud_NodeRed_MQTT.json)**: Flujo con nodos de simulación, inyección y conexión MQTT.
  * 📄 **[danielperez/flows (2).json](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/flows%20%282%29.json)**: Exportación integral de la lógica desarrollada.
  * 📄 **[danielperez/README.md](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/README.md)**: Documentación de la capa de sensores virtuales.

---



# 🔧 PRÁCTICA 2 — DISEÑO E INTEGRACIÓN DE NODOS IoT

## 🛠️ 5. Diseño Electrónico del Nodo IoT mediante Fritzing

- **Selección y representación de componentes:**
  - Microcontrolador **FireBeetle ESP32-S3**.
  - Sensor **SCD30**, para la medición de CO₂, temperatura y humedad mediante comunicación I²C.
  - Sensor capacitivo de humedad **SEN0193**, conectado a una entrada analógica del ESP32-S3.

- **Desarrollo del diseño en Fritzing:**
  - Elaboración de la vista **Breadboard**, representando los componentes y sus conexiones.
  - Elaboración del **esquemático eléctrico**, identificando las señales de alimentación, comunicación y adquisición de datos.
  - Elaboración del diseño **PCB**, definiendo la distribución de los componentes y el trazado de las pistas eléctricas.

- **Adaptación del diseño para sensores externos:**
  - Incorporación de un conector de tres pines para el sensor capacitivo SEN0193.
  - Ubicación del sensor fuera de la superficie física de la PCB, manteniendo su representación en la vista Breadboard.
  - Organización de las conexiones para facilitar el montaje y la conexión de sensores.

- **Diseño de alimentación y masa:**
  - Configuración del enrutado de las señales sobre la capa superior de cobre.
  - Incorporación de un plano de masa (*Ground Fill*) en la capa superior de la PCB.
  - Revisión de las conexiones de alimentación y GND.

---

## 📐 6. Documentación del Diseño y Preparación para su Integración

- Preparación de las tres vistas de Fritzing requeridas en la práctica: Breadboard, Schematic y PCB.
- Documentación de los componentes seleccionados y sus interfaces de comunicación.
- Organización del diseño como base para el posterior montaje del ESP32-S3 y su integración con Node-RED mediante MQTT.
- Incorporación de los avances en la documentación colaborativa del proyecto.

**Estado:** Diseño electrónico realizado en Fritzing. La validación física y la comunicación MQTT con el ESP32 real corresponden a las siguientes fases de implementación.

---

## 📚 7. Artefactos y Evidencias — Práctica 2

- 📄 **Diseño Fritzing del nodo IoT:** archivo `.fzz` del circuito.
- 📸 **Vista Breadboard:** representación gráfica de los componentes y sus conexiones.
- 📸 **Vista Schematic:** esquema de conexiones eléctricas.
- 📸 **Vista PCB:** distribución de componentes, pistas y plano de masa.

**Documentación general:** [[Práctica 2 — Integración Nodos IoT](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki)

**Archivos del diseño:** disponibles en el repositorio del proyecto, según la organización de carpetas del equipo.

---
# ☁️ Práctica 3 — Implementación de la Arquitectura Edge Computing

**Responsables:** Luciano Salgado y Daniel Pérez Pérez  
**Modalidad:** Trabajo colaborativo mediante videollamadas.

### 8. Despliegue de la infraestructura Cloudlet
- Adaptación de BunkerOS desde una arquitectura Cloud hacia **Edge Computing**.
- Configuración de Docker Compose para el despliegue local de **Mosquitto y Node-RED**.
- Verificación del funcionamiento de los contenedores y servicios.

### 9. Integración y comunicación MQTT
- Configuración de la conectividad Wi-Fi entre el ESP32-S3 y el Cloudlet.
- Integración del nodo físico con el broker MQTT local.
- Pruebas de publicación y recepción de telemetría mediante el monitor serie y Debug de Node-RED.

### 10. Dashboard y control de actuadores
- Adaptación del dashboard de BunkerOS al entorno local.
- Integración de los controles de actuadores mediante MQTT.
- Implementación del control del LED del ESP32 como representación del extractor y gestión lógica del estado de la válvula.

### 11. Documentación y código fuente
- Organización del firmware ESP32-S3, los flujos Node-RED y los archivos de configuración de Docker.
- Recopilación de capturas y evidencias de las pruebas realizadas.
- Documentación de la Práctica 3 en la Wiki de GitHub, incluyendo enlaces al código fuente.

**Resultado:** Implementación de un Cloudlet local funcional, con comunicación MQTT verificada entre el ESP32-S3, Mosquitto y Node-RED, e integración del dashboard para supervisión y control.

---

## 🍓 Aportes para la Práctica 4 — Implementación de Nodos Físicos y Resiliencia MQTT

**Responsable:** Daniel Pérez Pérez  
**Entorno de desarrollo:** Visual Studio Code, PlatformIO y Arduino Framework (C++).

### a. Implementación física del nodo ambiental

- Montaje e integración de un **DFRobot FireBeetle 2 ESP32-S3** con sensor DHT11 para temperatura y humedad, Reed Switch para detección de apertura de escotilla y relé Keyestudio para el accionamiento del extractor.
- Desarrollo y validación del firmware de lectura de sensores y control del actuador físico.
- Comprobación individual de los componentes y posterior integración de todas las funciones en un único nodo.
- Verificación de las mediciones y de los cambios de estado mediante el monitor serie de PlatformIO.

### b. Implementación física del nodo hídrico

- Montaje de un segundo nodo independiente, basado en **ESP32 Dev Module**, con sensor ultrasónico HC-SR04, detector de fugas de agua Keyestudio y servomotor SG90.
- Desarrollo del firmware para la medición del nivel del depósito, detección de fugas y accionamiento de una válvula simulada mediante el servomotor.
- Incorporación de acondicionamiento de señal para la entrada ECHO del HC-SR04 y lógica de control local para el cierre ante detección de fuga.
- Validación de las mediciones, publicación de estados y recepción de órdenes de apertura y cierre.

### c. Integración de los nodos con la arquitectura MQTT

- Configuración de la conectividad Wi-Fi de ambos ESP32 y comunicación con el broker Mosquitto.
- Integración de las mediciones reales en la arquitectura BunkerOS, utilizando el prefijo MQTT `bunker/g5`.
- Publicación de telemetría ambiental, acceso y nivel de agua, con identificación independiente de los dispositivos `esp32-env-01` y `esp32-water-01`.
- Suscripción a los estados autorizados de actuadores publicados por Node-RED, comprobando el control del relé y del servomotor.

### d. Implementación y validación de fail-over/fail-back

- Adaptación de los dos firmwares para incorporar **conmutación automática entre el broker Fog de la Raspberry Pi y el Cloudlet de respaldo**.
- Configuración de prioridad para el broker Fog y recuperación de la comunicación mediante el Cloudlet ante una interrupción.
- Incorporación del retorno automático al broker principal cuando vuelve a estar disponible.
- Realización de pruebas experimentales con ambos ESP32 funcionando simultáneamente, comprobando mediante monitor serie el cambio de broker, la continuidad de publicación de telemetría y la recepción de órdenes MQTT.

### e. Gestión de código y documentación

- Organización y publicación de los dos proyectos PlatformIO en el repositorio GitHub del Grupo 5, incluyendo el firmware C++, las dependencias y la configuración de los proyectos, sin exponer credenciales privadas.
- Elaboración de los esquemas de conexiones y recopilación de fotografías de los montajes físicos y capturas de las pruebas.
- Documentación de los apartados **3.2. Nodo Ambiente** y **3.3. Nodo Hídrico** de la Wiki, incluyendo montaje, componentes, pinaje, telemetría y evidencias de resiliencia.

**Código fuente:**
- [Firmware del nodo ambiental](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/danielperez/firmware/BunkerOS_Nodo_Ambiente).
- [Firmware del nodo hídrico](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/danielperez/firmware/BunkerOS_Nodo_Hidrico).

**Evidencias:** [Práctica 4 — Despliegue en Raspberry Pi y Nodos Físicos Reales](Practica-4-Despliegue-Pi-y-Nodos-Reales).

**Resultado:** implementación y validación experimental de dos nodos ESP32 físicos e independientes, integrados en la infraestructura MQTT de BunkerOS y con capacidad de conmutar automáticamente entre los brokers Fog y Cloudlet, conservando el funcionamiento local de sensores y actuadores.
---

[⬅️ Volver a la portada de la Wiki](Home)
