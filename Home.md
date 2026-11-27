# 🛡️ BunkerOS: Arquitectura IoT Resiliente (Edge-to-Cloud)

> **Materia:** Novas Arquitecturas e Paradigmas IoT  
> **Curso:** 2026 / 2027  
> **Equipo:** Grupo 5  

Bienvenido a la documentación oficial y base de conocimiento de **BunkerOS**, un sistema integral de monitorización ambiental, soporte vital y respuesta automática ante emergencias para infraestructuras subterráneas críticas.

---

## 🎯 Objetivo del Proyecto

El propósito de BunkerOS es demostrar la evolución arquitectónica de un sistema IoT de misión crítica, transitando por tres paradigmas clave:
1. **Fase 1 (Cloud Computing):** Centralización de lógica, integración con API meteorológica externa (**OpenWeatherMap**) y visualización en la nube mediante **Node-RED en Nube**.
2. **Fase 2 (Edge Computing):** Despliegue de inteligencia local en microcontroladores ESP32 con actuación de latencia cero (< 5 ms) e interfaz web local de emergencia.
3. **Fase 3 (P2P Descentralizado):** Red de sensores y actuadores por radiofrecuencia (ESP-NOW) inmune a caídas de routers y fallos de infraestructura.

---

## 👥 Integrantes del Equipo y Roles


| Integrante | Rol | Responsabilidad Principal | Aportes Individuales |
| :--- | :--- | :--- | :--- |
| **Luciano Ezequiel Salgado Bucco** | **Software Architect** | Diseño arquitectónico global, balance Edge-Cloud y especificación técnica | [Ver](Aportes-Luciano-Salgado) |
| **Ulviyya Hasanova** | **UX / UI** | Diseño e implementación de Dashboards (Node-RED Dashboard 2.0 y WebServer local) | [Ver](Aportes-Ulviyya-Hasanova) |
| **Daniel Pérez Pérez** | **DevOps** | Entornos de despliegue, CI/CD y gestión de Brokers MQTT | [Ver](Aportes-Daniel-Perez) |
| **Rubén Fernández Bastos** | **Data Engineer** | Modelado de datos JSON, ingestión de telemetría y reglas de procesamiento | [Ver](Aportes-Ruben-Fernandez) |

---

## 🧭 Secciones de la Documentación

* 📐 **[1. Arquitectura General](Arquitectura-General)**: Diagrama integral de capas, flujo de datos y componentes físicos/virtuales.
* ⚖️ **[2. Edge vs Cloud: Reparto de Lógica](Edge-vs-Cloud-Logica)**: Definición clara de responsabilidades para evitar colisiones entre el ESP32 y Node-RED.
* 📡 **[3. Protocolos y Tópicos MQTT](Protocolos-y-Topicos-MQTT)**: Catálogo oficial de tópicos, niveles de QoS y formatos JSON estándar.
* 📶 **[4. Modo Offline y Acceso Local](Modo-Offline-Acceso-Local)**: Operación sin conexión a Internet y servidor web HTTP local del ESP32.
* 🚀 **[5. Evolución por Fases](Evolucion-por-Fases)**: Cronograma y detalles técnicos de transición entre las 3 etapas académicas.
* 🛡️ **[6. Defensa y Resiliencia](Defensa-y-Resiliencia)**: Justificación técnica frente a fallos catastróficos y preguntas clave para la defensa.
* ⚙️ **[Implementación en Node-RED](Nodered)**: Explicación detallada de los 4 flujos de trabajo, comunicación WebSocket, ingesta meteorológica, simulación Edge y reglas de interbloqueo.
* 🚀 **[Guía de Ejecución y Codespaces](Guia-de-Ejecucion)**: Instrucciones paso a paso para desplegar Node-RED y Dashboard 2.0.

### 🔌 Nodos
* 💧 **[ESP32 Hídrico](ESP32-Hidrico)**: Especificación, estructura modular del firmware, tópicos MQTT y simulación del nodo de gestión hídrica (`esp32-water-01`).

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
