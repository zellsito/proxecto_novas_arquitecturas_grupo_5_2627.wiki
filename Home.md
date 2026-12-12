# 🛡️ BunkerOS: Arquitectura IoT Resiliente (Edge-to-Cloud)

> **Materia:** Novas Arquitecturas e Paradigmas IoT  
> **Curso:** 2026 / 2027  
> **Equipo:** Grupo 5  

Bienvenido a la documentación oficial y base de conocimiento de **BunkerOS**, un sistema integral de monitorización ambiental, soporte vital y respuesta automática ante emergencias para infraestructuras subterráneas críticas.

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

### 🛡️ BunkerOS Wiki
* 📐 **[1. Arquitectura General](Arquitectura-General)**: Diagrama integral de capas, flujo de datos y componentes físicos/virtuales.
* ⚖️ **[2. Edge vs Cloud: Reparto de Lógica](Edge-vs-Cloud-Logica)**: Definición clara de responsabilidades para evitar colisiones entre el ESP32 y Node-RED.
* 📡 **[3. Protocolos y Tópicos MQTT](Protocolos-y-Topicos-MQTT)**: Catálogo oficial de tópicos, niveles de QoS y formatos JSON estándar.
* 📶 **[4. Modo Offline y Acceso Local](Modo-Offline-Acceso-Local)**: Operación sin conexión a Internet y servidor web HTTP local del ESP32.
* 🚀 **[5. Evolución por Fases](Evolucion-por-Fases)**: Cronograma y detalles técnicos de transición entre las 3 etapas académicas.
* 🛡️ **[6. Defensa y Resiliencia](Defensa-y-Resiliencia)**: Justificación técnica frente a fallos catastróficos y preguntas clave para la defensa.

### 🚀 Puesta en Marcha
* 🚀 **[Guía de Ejecución y Codespaces](Guia-de-Ejecucion)**: Instrucciones paso a paso para desplegar Node-RED y Dashboard 2.0.

### ☁️ Práctica 1
* ⚙️ **[Implementación en Node-RED](Practica-1-Implementacion-Node-RED)**: Explicación detallada de los 4 flujos de trabajo, comunicación WebSocket, ingesta meteorológica, simulación Edge y reglas de interbloqueo.

### 🔧 Práctica 2
* 🔧 **[Integración Nodos IoT](Practica-2-Integracion-Nodos-IoT)**: Diseño en Fritzing, montaje físico, comunicación MQTT y control remoto de actuadores.

### ☁️ Práctica 3
* ☁️ **[Cloudlet y Edge Computing](Practica-3-Cloudlet-Edge-Computing)**: Despliegue del Cloudlet local con Docker Compose (Mosquitto + Node-RED).

### 🍓 Práctica 4
* 🍓 **[Despliegue en Raspberry Pi y Nodos Físicos Reales](Practica-4-Despliegue-Pi-y-Nodos-Reales)**: Puesta en marcha de la Raspberry Pi (`pi-iot`), Nginx en puerto 80 y montaje de los nodos físicos reales.
