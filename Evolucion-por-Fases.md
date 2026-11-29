# 5. Evolución por Fases del Proyecto

Para dar cumplimiento a los requisitos académicos de la materia **Novas Arquitecturas e Paradigmas IoT (Curso 2026/2027)**, BunkerOS se estructura en tres fases evolutivas que transicionan desde un modelo puramente Cloud hasta un ecosistema Edge/P2P totalmente distribuido.

---

## 🎯 Objetivo del Proyecto

El propósito de BunkerOS es demostrar la evolución arquitectónica de un sistema IoT de misión crítica, transitando por tres paradigmas clave:
1. **Fase 1 (Cloud Computing):** Centralización de lógica, integración con API meteorológica externa (**OpenWeatherMap**) y visualización en la nube mediante **Node-RED en Nube**.
2. **Fase 2 (Edge Computing):** Despliegue de inteligencia local en microcontroladores ESP32 con actuación de latencia cero (< 5 ms) e interfaz web local de emergencia.
3. **Fase 3 (P2P Descentralizado):** Red de sensores y actuadores por radiofrecuencia (ESP-NOW) inmune a caídas de routers y fallos de infraestructura.

---

## Comparativa de las 3 Fases

```text
FASE 1: CLOUD COMPUTING ────────────────> FASE 2: EDGE COMPUTING ────────────────> FASE 3: DESCENTRALIZADA P2P
(Node-RED en Nube + Simulación)           (ESP32 Físico + Latencia Cero)            (Malla P2P con ESP-NOW)
```

---

## Detalle Técnico de Cada Fase

### Fase 1: Cloud Computing (Centralizada)
* **Objetivo:** Establecer la infraestructura de integración, ingesta de telemetría y dashboard de supervisión.
* **Componentes:**
  * **Simulador de Sensores:** Implementado en Node-RED mediante nodos `inject` y funciones generadoras que emiten lecturas periódicas y eventos de prueba.
  * **Broker MQTT:** Enrutamiento de mensajes.
  * **Node-RED en la Nube:** Ejecución de todas las reglas de negocio, lógica de alarmas y alojamiento de **Dashboard 2.0**.
  * **API Meteorológica:** Consumo de **OpenWeatherMap** mediante peticiones HTTPS periódicas para contextualizar el entorno exterior.
* **Dependencia:** 100% dependiente de conectividad a Internet. Si la red cae, el sistema deja de procesar eventos.

### Fase 2: Edge Computing (Autonomía Local)
* **Objetivo:** Reducir la latencia ante emergencias y desacoplar la seguridad física de la conectividad externa.
* **Componentes:**
  * **Microcontrolador ESP32:** Conectado a sensores reales (DHT22, sensor de gotas, flotador, contacto magnético) y actuadores (relé de extractor, servo/electroválvula).
  * **Reglas Locales:** Las acciones críticas (fuga de agua $\rightarrow$ corte de válvula) se ejecutan en el propio microcontrolador en $< 5\text{ ms}$.
  * **Servidor Web Local (HTTP):** Dashboard de emergencia accesible por IP local (`192.168.1.X`) dentro de la Wi-Fi del búnker.
  * **Node-RED Cloud:** Pasa a un rol de supervisión estratégica, histórico y anulación manual autorizada.

### Fase 3: Arquitectura Descentralizada P2P
* **Objetivo:** Eliminar puntos únicos de fallo en la red local (hacer el sistema inmune a caídas del router Wi-Fi o del AP).
* **Componentes:**
  * **Protocolo ESP-NOW:** Los nodos subterráneos se comunican directamente a nivel de capa de enlace (MAC address) por radiofrecuencia a 2.4 GHz.
  * **Nodo Gateway:** Un nodo ESP32 actúa como pasarela híbrida, recopilando los mensajes de la red mallada ESP-NOW y reenviándolos por Wi-Fi/MQTT a la nube.
  * **Aislamiento Físico y Ciberseguridad:** Los nodos de soporte vital subterráneos no poseen dirección IP ni credenciales de red, quedando completamente blindados ante accesos externos no autorizados.
