# 👤 Aportes Individuales — Luciano Ezequiel Salgado Bucco

> **Rol:** Software Architect / Backend Lead  
> **DNI:** 43944385X  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  

---

## 📋 Resumen Ejecutivo de Contribuciones

Como **Software Architect** del proyecto BunkerOS, mi responsabilidad principal abarcó el diseño y la cohesión técnica del sistema integral Edge-to-Cloud, garantizando la resiliencia offline, la estandarización de contratos de datos MQTT, el diseño del backend en Node-RED y el liderazgo en la calidad de código y documentación.

A continuación se detalla el desglose de tareas técnicas desarrolladas con evidencia de diseño e implementación:

---

## 🛠️ 1. Diseño de Arquitectura del Sistema (Edge-to-Cloud)

* **Definición de Topología Distribuida:** Concepción del modelo tripartito (Sensores Edge $\rightarrow$ Coordinador Local con Interbloqueo $\rightarrow$ Nube/Broker $\rightarrow$ Centro de Control / Dashboard).
* **Contratos de Comunicación MQTT:** Especificación rigurosa de tópicos con QoS y Retain (`telemetria/`, `alerta/`, `evento/`, `control/`, `estado/`).
* **Seguridad por Diseño (Safety Interlocks):** Lógica de corte inmediato ante fallas críticas (ej. interbloqueo de válvula de agua ante detección de fuga en suelo, con override de comandos manuales).

> ### 📸 Evidencia / Captura 1: Diagrama de Arquitectura General
> *Ubicación del esquema vectorial oficial:*
> ![Diagrama de Arquitectura](img/arq.svg)

---

## ⚙️ 2. Entorno de Desarrollo, Despliegue y Node-RED

* **Instanciación y Gestión de Entornos:** Configuración del entorno de desarrollo cloud en GitHub Codespaces y despliegue del motor Node-RED con persistencia de volúmenes de datos.
* **Backend y Enrutamiento de Flujos:** Establecimiento de la comunicación asíncrona entre las distintas piezas y subflujos en Node-RED, coordinando la ingesta de telemetría y el despacho de comandos de control.
* **Parametrización por Entorno:** Configuración de variables de ejecución para aislar namespaces de desarrollo (`bunker/g5`) y claves meteorológicas sin exponer secretos en el repositorio.

> ### 📸 Evidencia / Captura 2: Flujo de Backend y Enrutamiento en Node-RED
> *Ubicación de captura del flujo de backend y correlación en Node-RED:*
> ![Flujos de Node-RED](img/backend.jpg)

---

## 🧩 3. Coordinación Técnica, Control de Versiones y Auditorías

* **Gestión de PRs y Merge Grupal:** Revisión técnica de Pull Requests, resolución de conflictos de flujos JSON, verificación de esquemas y merge de las ramas de los integrantes del equipo.
* **Auditorías de Código y Refactorización (Anti-Smells):**
  * Detección y erradicación de "código zombi" en hooks de inicialización (`On Start`).
  * Desacoplamiento de pasarelas locales y eliminación de bypasses en memoria (`flow.set`), obligando a que todo comando manual viaje por MQTT formal.
  * Corrección de valores hardcodeados para garantizar que el sistema funcione en cualquier entorno sin intervención manual.
  * Documento de auditoría y comparativa formal de eventos en el repositorio: 📋 **[Ver Informe de Auditoría y Comparativa de Eventos (reporte1.md)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/auditoria/reporte1.md)**.

> ### 📸 Evidencia / Captura 3: Auditoría y Resolución de Conflictos
> *Documento de auditoría y comparativa técnica disponible en:*
> 📋 **[Ver Informe de Auditoría y Comparativa de Eventos en el Repositorio (reporte1.md)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/auditoria/reporte1.md)**

---

## 📚 4. Desarrollo de Documentación Oficial (Wiki)

* **Redacción de la Wiki del Proyecto:**
  * Estructuración y redacción de las páginas principales de la Wiki técnica:
    * 📐 **[1. Arquitectura General](Arquitectura-General)**
    * ⚖️ **[2. Edge vs Cloud: Reparto de Lógica](Edge-vs-Cloud-Logica)**
    * 📡 **[3. Protocolos y Tópicos MQTT](Protocolos-y-Topicos-MQTT)**
    * 🚀 **[Guía de Ejecución y Codespaces](Guia-de-Ejecucion)**
  * Elaboración de matrices de correspondencia de eventos y severidades (`INFO`, `WARNING`, `CRITICAL`).
  * Documentación de la estrategia de variables de entorno y despliegue sin dependencias fijas.
  * Enlace al índice general: 📖 **[Ir a la Portada de la Wiki](Home)**.

---

## 🔌 5. Aportes para la Práctica 2 (Integración de Nodos IoT y Hardware Real)

* **Coordinación y Arquitectura de Transición:** Dirección técnica de la evolución hacia nodos físicos, manteniendo intacto el contrato MQTT de la frontera Edge–Cloud para que el enlace directo de Fase 2 migre sin fricción a ESP-NOW + ESP32 Gateway en Fase 3.
* **Desacoplamiento de Simuladores en Node-RED:** Separación de los bloques simuladores del flujo Edge respecto del Coordinador y del backend Cloud, permitiendo sustituir sensores virtuales por dispositivos ESP32 reales sin modificar reglas de interbloqueo ni el Dashboard.
* **Programación y Conexión del Nodo ESP32 con Hardware Real:** Montaje e implementación del firmware modular del nodo hídrico (`esp32-water-01`) sobre **DFRobot FireBeetle 2 ESP32-S3** (`lucianosalgado/esp32_hidrico/`), estructurado en módulos independientes para sensores, actuador de válvula, Wi-Fi, NTP y consola de pruebas por Monitor Serie.
* **Comunicación MQTT Embebida:** Desarrollo del transporte MQTT no bloqueante (`PubSubClient` + `ArduinoJson`) con gestión segura de credenciales (`secrets.h`), publicación de telemetría en `bunker/g5/telemetria/hidrico` y ejecución del estado autorizado desde `bunker/g5/estado/actuadores`.
* **Evaluaciones, Control de Calidad y Testeos:** Pruebas de integración extremo a extremo (ESP32 ↔ Broker Mosquitto ↔ Node-RED ↔ Dashboard 2.0), validación de interbloqueos ante fugas, control de reconexión y automatización del ciclo de compilación/flasheo (`build.sh`, `flash.sh`, `monitor.sh`).
* **Aportes a la Documentación:** Actualización de [Protocolos y Tópicos MQTT](Protocolos-y-Topicos-MQTT) con la matriz de transición Fase 2 → Fase 3 y reorganización de la Wiki por prácticas.

---

## ☁️ 6. Aportes para la Práctica 3 — Implementación de la Arquitectura Edge Computing

**Responsables:** Luciano Salgado y Daniel Pérez Pérez  
**Modalidad:** Trabajo colaborativo mediante videollamadas.

### a. Despliegue de la infraestructura Cloudlet
- Adaptación de BunkerOS desde una arquitectura Cloud hacia **Edge Computing**.
- Configuración de Docker Compose para el despliegue local de **Mosquitto y Node-RED**.
- Verificación del funcionamiento de los contenedores y servicios.

### b. Integración y comunicación MQTT
- Configuración de la conectividad Wi-Fi entre el ESP32-S3 y el Cloudlet.
- Integración del nodo físico con el broker MQTT local.
- Pruebas de publicación y recepción de telemetría mediante el monitor serie y Debug de Node-RED.

### c. Dashboard y control de actuadores
- Adaptación del dashboard de BunkerOS al entorno local.
- Integración de los controles de actuadores mediante MQTT.
- Implementación del control del LED del ESP32 como representación del extractor y gestión lógica del estado de la válvula.

### d. Documentación y código fuente
- Organización del firmware ESP32-S3, los flujos Node-RED y los archivos de configuración de Docker.
- Recopilación de capturas y evidencias de las pruebas realizadas.
- Documentación de la Práctica 3 en la Wiki de GitHub, incluyendo enlaces al código fuente.

**Resultado:** Implementación de un Cloudlet local funcional, con comunicación MQTT verificada entre el ESP32-S3, Mosquitto y Node-RED, e integración del dashboard para supervisión y control.

---

## 🍓 7. Aportes para la Práctica 4 — Despliegue en Raspberry Pi y Nodo Coordinador

* **Despliegue completo en Raspberry Pi (`pi-iot`):** flasheo de microSD con Raspberry Pi Imager (Wi-Fi + SSH `pi-iot`/`pi-iot`), despliegue automatizado del Cloudlet (`deploy-pi.sh --up`) y configuración de **Nginx** como reverse proxy para publicar el Dashboard directamente en el **puerto 80** (`http://192.168.1.130/`).
* **Desarrollo integral del Nodo Coordinador (`esp32_coordinador`):** montaje físico y firmware modular sobre FireBeetle 2 ESP32-S3 con **LCD 0802A (8×2)**, **buzzer pasivo** y **sensor CO₂ Keyestudio MQ-135**, incluyendo **failover/failback MQTT automático** (`192.168.1.130` Pi ↔ `192.168.1.132` PC cada 5 s).
* **Actualización de Backend y Dashboard 2.0:** integración de `telemetria/co2` y `alerta/co2` en Node-RED y nueva tarjeta responsiva de **CO₂ / Calidad aire** en el Centro de Control.
* **Documentación y diagramas:** redacción de 🍓 **[Práctica 4](Practica-4-Despliegue-Pi-y-Nodos-Reales)** y esquemas vectoriales de arquitectura y pinout (`img/p4_arquitectura_pi.svg` y `img/p4_pinout_coordinador.svg`).

---
## 💻 8. Scripts de Automatización para ESP32 / Arduino en WSL

Desarrollo de un conjunto de scripts Bash en [`lucianosalgado/scripts/`](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/lucianosalgado/scripts) orientados a agilizar el flujo completo de trabajo con placas ESP32 y Arduino desde **WSL (Windows Subsystem for Linux)** mediante `usbipd-win` y `arduino-cli`:

| Script | Función principal |
| :--- | :--- |
| **`mount.sh`** | Monta y desmonta placas USB en WSL vía `usbipd-win` con detección automática de dispositivos (Espressif/ESP32, Arduino, CH340, CP210x, FTDI), gestión de `bind` y reconexión automática (`--auto-attach`) ante reinicios de la placa. |
| **`build.sh`** | Compila sketches `.ino` con `arduino-cli`, resolviendo automáticamente el `FQBN` desde `sketch.yaml` o mediante alias cortos (`esp32`, `esp32s3`, `uno`, etc.). |
| **`flash.sh`** | Compila y flashea directamente sobre el puerto serie detectado (`/dev/ttyACM*` o `/dev/ttyUSB*`), con opción `-m` para encadenar la apertura del monitor serie. |
| **`monitor.sh`** | Abre el Monitor Serie en terminal (`115200` baudios por defecto) autodetectando el puerto activo. |
| **`_common.sh`** | Funciones compartidas de resolución de sketches, autodetección de puertos/placas y verificación de permisos del grupo `dialout`. |

---

[⬅️ Volver a la portada de la Wiki](Home)
