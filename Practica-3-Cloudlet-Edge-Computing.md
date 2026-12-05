☁️ Práctica 3 — Rediseño de la Arquitectura para Edge Computing

---
# 📋 Objetivo de la práctica

El objetivo de esta práctica es evolucionar la arquitectura Cloud de BunkerOS hacia el paradigma Edge Computing, desplegando un Cloudlet local encargado de gestionar la comunicación y el procesamiento de los datos enviados por los nodos IoT.

Para ello se utiliza un ordenador con Windows y WSL, donde se ejecutan contenedores Docker con un broker MQTT privado (Mosquitto) y una instancia de Node-RED.

De esta forma, el sistema puede recibir telemetría y ejecutar funciones de supervisión y control dentro de la red local, reduciendo su dependencia de los servicios Cloud utilizados anteriormente.

---
# 🖥️ 1. Despliegue del Cloudlet e integración de nodos IoT 


## 1.1. Arquitectura del Cloudlet

Se ha implementado una arquitectura local formada por un ESP32-S3 y un ordenador que actúa como Cloudlet.

Los elementos principales son:

- **ESP32-S3:** nodo IoT encargado de publicar telemetría MQTT.
- **Red Wi-Fi:** proporciona conectividad entre el nodo y el Cloudlet.
- **Windows + WSL:** entorno donde se ejecutan los servicios locales.
- **Docker Compose:** gestiona el despliegue de los contenedores.
- **Eclipse Mosquitto:** broker privado MQTT.
- **Node-RED:** procesamiento de mensajes, supervisión y dashboard.

**📸 Figura 1 — Arquitectura de comunicaciones**

![Arquitectura Cloudlet](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.12.03.jpeg)


La comunicación entre ESP32 y Mosquitto se realiza mediante TCP/IP utilizando el puerto MQTT 1883. Node-RED accede al broker a través de la red interna de Docker.

## 1.2. Instalación y configuración del broker MQTT

Se despliega Eclipse Mosquitto utilizando la imagen Docker `eclipse-mosquitto:2`.

El contenedor recibe el nombre `bunkeros-mosquitto` y expone el puerto `1883` del equipo anfitrión, permitiendo la conexión de clientes MQTT desde la red local.

La configuración del broker se proporciona mediante el archivo `mosquitto.conf`.

## 1.3. Instalación y ejecución de Node-RED

Se utiliza la imagen Docker `nodered/node-red:latest`, creando el contenedor `bunkeros-nodered`.

Node-RED expone el puerto `1880`, permitiendo acceder al editor desde el navegador:

`http://localhost:1880`

La ejecución conjunta de ambos servicios se gestiona mediante `docker-compose.yml`.

**📸 Figura 2 — Configuración de Docker Compose**

![Configuración de Docker Compose](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.03.21%20(5).jpeg)


### Verificación del despliegue

Para comprobar el estado de los servicios se utiliza:

```bash
docker compose ps
```

La salida obtenida muestra ambos contenedores en ejecución, con Node-RED identificado como saludable.

**📸 Figura 3 — Estado de los contenedores**

[Estado de los contenedores]
![Estado de los contenedores](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2023.28.55.jpeg)


## 1.4. Comunicación entre Node-RED y Mosquitto

Los nodos MQTT de Node-RED se configuran utilizando los siguientes parámetros:

| Parámetro | Valor |
|---|---|
| Broker | `bunkeros-mosquitto` |
| Puerto | `1883` |
| Protocolo | MQTT v3.1.1 |
| Conexión automática | Habilitada |

La utilización del nombre del contenedor permite que Node-RED se comunique con Mosquitto directamente dentro de la red Docker.

**📸 Figura 4 — Configuración del broker en Node-RED**

![Configuración del broker en Node-RED](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.03.20.jpeg)


## 1.5. Integración del ESP32-S3 con el Cloudlet

Para comprobar el funcionamiento del sistema se conecta el ESP32-S3 a la misma red Wi-Fi que el ordenador.

Durante las pruebas, el equipo anfitrión dispone de la dirección IP `10.51.57.32`, utilizada por el firmware para establecer la comunicación MQTT.

La configuración del nodo incluye:

```cpp
#define MQTT_HOST "10.51.57.32"
#define MQTT_PORT 1883
#define MQTT_BASE_TOPIC "bunker/g5/zellsito"
#define DEVICE_ID "esp32-water-01"
```

**📸 Figura 5 — Conectividad de los dispositivos**

![Conectividad de los dispositivos](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.04.03.jpeg)


## 1.6. Publicación de telemetría y recepción en Node-RED

Durante las pruebas, el ESP32 publica periódicamente mensajes MQTT con datos del sistema BunkerOS.

Se utilizan los siguientes topics:

| Topic | Información |
|---|---|
| `bunker/g5/zellsito/telemetria/ambiente` | Temperatura, humedad, gas y ventilación |
| `bunker/g5/zellsito/telemetria/hidrico` | Nivel de agua, fugas y estado de válvula |

La información se transmite en mensajes JSON con identificador de dispositivo, valores, estados y marca temporal.

**📸 Figura 6 — Telemetría enviada por el ESP32**

![TERMINAL CON LOS MENSAJES TX](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.03.21.jpeg)


Para comprobar la recepción de mensajes se utiliza un nodo `debug` en Node-RED, observando la llegada de los objetos JSON publicados por el ESP32.

**📸 Figura 7 — Recepción MQTT en Node-RED**

![DEBUG DE NODE-RED](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.03.21%20(1).jpeg)



---

# 🎛️ 2. Dashboard para el control de actuadores 

## 2.1. Interfaz de supervisión y control

Se utiliza el dashboard de BunkerOS en Node-RED para visualizar variables ambientales y ofrecer controles remotos sobre los actuadores.


## 2.2. Comunicación de control por MQTT

El control remoto utiliza mensajes MQTT para comunicar las órdenes del dashboard con los nodos IoT.

El funcionamiento esperado comprende:

1. Selección de una orden desde el dashboard.
2. Publicación del comando MQTT.
3. Recepción e interpretación por el ESP32.
4. Actualización del actuador correspondiente.
5. Confirmación del estado mediante MQTT.


## 2.3. Montaje y visualización

En la siguiente evidencia se muestra el montaje experimental del ESP32 junto al dashboard de BunkerOS.

**📸 Figura 8 — Hardware y dashboard**

![FOTOGRAFÍA DEL ESP32 JUNTO A LA PANTALLA](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Capturas_Pr%C3%A1ctica_3/2026-11-30%20at%2022.04.04.jpeg)


---
# Código fuente entregado

El código de implementación de la arquitectura Edge de BunkerOS está disponible en el repositorio GitHub del Grupo 5.

**Infraestructura Cloudlet**
- [[Docker Compose — despliegue de Mosquitto y Node-RED](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/docker-compose.yml)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/docker-compose.yml)
- [[Configuración del broker Mosquitto](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/mosquitto/config/mosquitto.conf)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/mosquitto/config/mosquitto.conf)

**Node-RED y Dashboard**
- [[Flujos completos de Node-RED](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/flows.json)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/flows.json)
- [[Diseño del Dashboard BunkerOS](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/ulviyyahasanova/BunkerOS_dashboard.json)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/ulviyyahasanova/BunkerOS_dashboard.json)

**Firmware ESP32-S3**
- [[Código fuente completo del nodo ESP32-S3](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/lucianosalgado/esp32_hidrico)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/tree/main/lucianosalgado/esp32_hidrico)
- [[Programa principal — esp32_hidrico.ino](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/esp32_hidrico/esp32_hidrico.ino)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/esp32_hidrico/esp32_hidrico.ino)
- [[Módulo de comunicaciones — mqtt_transport.cpp](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/esp32_hidrico/mqtt_transport.cpp)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/esp32_hidrico/mqtt_transport.cpp)

Las credenciales privadas de conexión se almacenan localmente y no se incluyen en el repositorio.
---

[[⬅️ Volver a la Wiki de BunkerOS](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki/Home)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki/Home)