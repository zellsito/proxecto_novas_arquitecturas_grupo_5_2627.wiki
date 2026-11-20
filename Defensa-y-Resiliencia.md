# 6. Justificación Técnica y Matriz de Resiliencia

Esta sección reúne los fundamentos de diseño para la defensa académica del proyecto frente a la cátedra de **Novas Arquitecturas e Paradigmas IoT (2026/2027)**, así como el análisis formal de tolerancia ante fallos catastróficos.

---

## 1. Matriz de Resiliencia y Tolerancia a Fallos

| Escenario de Fallo Catastrófico | Impacto en la Capa Cloud | Impacto en los ESP32 Subterráneos | Comportamiento y Mitigación del Sistema |
| :--- | :--- | :--- | :--- |
| **Corte de Fibra Óptica / Caída de Internet** | Se interrumpe la sincronización con Node-RED en la nube y el consumo de OpenWeatherMap. | **Ninguno.** | El Gateway conmuta a modo local (servidor web HTTP en LAN accesible en `192.168.1.X`). Los ESP32 subterráneos continúan ejecutando todas las automatizaciones de soporte vital de forma 100% autónoma. |
| **Apagón / Caída del Router Wi-Fi Local** | El Gateway no puede asociarse por Wi-Fi; se pierde el servidor web HTTP. | **Ninguno.** | Los nodos subterráneos de misión crítica se comunican vía radiofrecuencia **ESP-NOW** antena a antena (Capa 2 / MAC address). El corte de válvula por fuga y la ventilación operan normalmente. |
| **Destrucción o Fallo del Gateway (ESP32 Superficie)** | Se pierde la ingesta hacia la nube y la pantalla exterior LCD. | **Ninguno.** | Malla subterránea intacta. El nodo de gestión hídrica sigue cerrando la válvula ante fugas y coordinándose con el nodo de soporte vital de forma peer-to-peer. |

---

## 2. Preguntas Clave para la Defensa del Proyecto

### 1. ¿Por qué Node-RED y Broker MQTT en la Nube y no en el Edge?
* **Optimización de Recursos del Microcontrolador:** Los ESP32 están diseñados para tareas de adquisición determinista y control en tiempo real, no para gestionar decenas de sockets TCP concurrentes, colas de retención de mensajes MQTT complejas ni bases de datos de series temporales.
* **Seguridad y Accesibilidad de Red:** Alojar el broker y Node-RED en la nube evita la necesidad de abrir puertos en el router del refugio (NAT traversal / Port Forwarding) y simplifica el acceso remoto seguro vía HTTPS.

### 2. ¿Por qué ESP-NOW frente a Wi-Fi convencional para los sensores críticos?
* **Eliminación del Punto Único de Fallo (SPOF):** No depende de que un router doméstico o punto de acceso esté encendido o no se cuelgue.
* **Latencia Ultra-Baja:** La negociación de tramas ESP-NOW se realiza en $< 5\text{ ms}$, frente a los cientos de milisegundos que demora el handshake y resolución ARP en redes TCP/IP Wi-Fi.
* **Ciberseguridad por Aislamiento:** Los nodos subterráneos no poseen stack IP, no tienen dirección IP ni credenciales de red, quedando físicamente inmunizados ante ataques remotos o escaneos de red.

### 3. ¿Por qué descartar una Raspberry Pi en el Edge?
* **Inmunidad ante Cortes de Energía Abruptos:** Una Raspberry Pi u ordenador monoplaca (SBC) con sistema operativo basado en Linux sufre riesgo crítico de corrupción de tarjeta microSD si se le corta la energía de golpe.
* **Tiempo de Recuperación (Cold Boot):** El ESP32 reanuda ejecución en $< 1\text{ segundo}$ desde su memoria Flash tras un corte de energía, frente a los 30-45 segundos que toma el booteo de Linux.
* **Consumo Energético Ultra-Bajo:** La red completa de ESP32 opera por debajo de $1\text{ W}$, condición indispensable para la autonomía con baterías de respaldo en un refugio.
