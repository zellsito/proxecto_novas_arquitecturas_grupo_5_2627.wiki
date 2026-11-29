# 👤 Aportes Individuales — Daniel Pérez Pérez

> **Rol:** DevOps / IoT Simulation Engineer  
> **DNI:** 35666868D  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  

---

## 📋 Resumen Ejecutivo de Contribuciones

Como **DevOps / IoT Simulation Engineer** del proyecto BunkerOS, mi responsabilidad principal se centró en la concepción, implementación y despliegue de la **capa de simulación de sensores virtuales (Edge ESP32)**, la infraestructura de comunicación de telemetría y alertas mediante el broker MQTT Mosquitto, y la configuración de escenarios de inyección de fallas críticas.

A continuación se detalla el desglose de tareas técnicas desarrolladas con evidencia de diseño e implementación:

---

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

[⬅️ Volver a la portada de la Wiki](Home)
