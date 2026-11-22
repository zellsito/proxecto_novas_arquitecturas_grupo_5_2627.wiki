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
| **Luciano Ezequiel Salgado Bucco** (DNI: 43944385X) | **Software Architect** | Diseño arquitectónico global, balance Edge-Cloud y especificación técnica | [Ver aportes y evidencias](Aportes-Luciano-Salgado) |
| **Ulviyya Hasanova** (NIE: Z3546129V) | **UX / UI** | Diseño e implementación de Dashboards (Node-RED Dashboard 2.0 y WebServer local) | *(Pendiente)* |
| **Daniel Pérez Pérez** (DNI: 35666868D) | **DevOps** | Entornos de despliegue, CI/CD y gestión de Brokers MQTT | *(Pendiente)* |
| **Rubén Fernández Bastos** (DNI: 39494438B) | **Data Engineer** | Modelado de datos JSON, ingestión de telemetría y reglas de procesamiento | *(Pendiente)* |

---

## 🧭 Secciones de la Documentación

* 📐 **[1. Arquitectura General](Arquitectura-General)**: Diagrama integral de capas, flujo de datos y componentes físicos/virtuales.
* ⚖️ **[2. Edge vs Cloud: Reparto de Lógica](Edge-vs-Cloud-Logica)**: Definición clara de responsabilidades para evitar colisiones entre el ESP32 y Node-RED.
* 📡 **[3. Protocolos y Tópicos MQTT](Protocolos-y-Topicos-MQTT)**: Catálogo oficial de tópicos, niveles de QoS y formatos JSON estándar.
* 📶 **[4. Modo Offline y Acceso Local](Modo-Offline-Acceso-Local)**: Operación sin conexión a Internet y servidor web HTTP local del ESP32.
* 🚀 **[5. Evolución por Fases](Evolucion-por-Fases)**: Cronograma y detalles técnicos de transición entre las 3 etapas académicas.
* 🛡️ **[6. Defensa y Resiliencia](Defensa-y-Resiliencia)**: Justificación técnica frente a fallos catastróficos y preguntas clave para la defensa.
* 🚀 **[Guía de Ejecución y Codespaces](Guia-de-Ejecucion)**: Instrucciones paso a paso para desplegar Node-RED y Dashboard 2.0.

---

## Práctica 1 · Integración con OpenWeatherMap

Node-RED, desplegado en GitHub Codespaces, consulta cada 15 minutos el tiempo actual de Vigo y muestra el resultado en la tarjeta «Clima exterior» del dashboard de BunkerOS. En la prueba se mostraron 18 °C y niebla. Las lecturas interiores de la captura procedían de la simulación local.

<img width="850" alt="Tarjeta Clima exterior de BunkerOS con el tiempo de Vigo" src="https://github.com/user-attachments/assets/2379a368-bab0-44a3-9ab1-71611027ca77" />