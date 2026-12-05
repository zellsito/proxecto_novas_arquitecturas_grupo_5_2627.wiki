# 👤 Aportes Individuales — Daniel Pérez Pérez

> **Rol:** DevOps / IoT Simulation Engineer  
> **DNI:** 35666868D  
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
## ☁️ Práctica 3 — Implementación de la Arquitectura Edge Computing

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

[⬅️ Volver a la portada de la Wiki](Home)
