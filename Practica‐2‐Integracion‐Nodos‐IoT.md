
## 📋 Objetivo de la práctica

Diseñar, construir e integrar los nodos IoT físicos de BunkerOS con la arquitectura Cloud desarrollada en la Práctica 1.

Se realizará el diseño electrónico de los nodos, su montaje físico y la comunicación bidireccional mediante MQTT, permitiendo supervisar mediciones y controlar actuadores desde Node-RED.

---

## 🛠️ 1. Diseño de los nodos IoT mediante Fritzing 

Se presentan los diseños electrónicos de un nodo del proyecto, incluyendo las tres vistas solicitadas: **Breadboard, Schematic y PCB**.

**Componentes:**
- FireBeetle ESP32-S3.
- Sensor SCD30 de CO₂, temperatura y humedad.
- Sensor capacitivo de humedad SEN0193.

**Descripción:** Diseño del nodo mediante Fritzing, utilizando comunicación I²C para el SCD30 y una entrada analógica para el SEN0193. Se incorpora un conector de tres pines para situar el sensor capacitivo fuera de la PCB.


**📸 Vista Breadboard**

![Montaje Breadboard del nodo hídrico](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Breadboard.png)


**📸 Vista Schematic**

![Esquema eléctrico del nodo hídrico](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/Schematic.png)

**📸 Vista PCB**

![Diseño PCB del nodo hídrico](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/PCB.png)

**Archivo fuente de Fritzing:** ![Enlace al archivo .fzz del repositorio](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/danielperez/BunkerOS_NodoHidrico_v3.fzz)



## 🔌 2. Construcción de los nodos IoT con hardware real 

En esta sección se documentará el montaje físico de los nodos diseñados en el apartado anterior.


**Montaje:** [Describir brevemente las conexiones realizadas]

**Estado:** Pendiente de documentación.


---

## 📡 3. Conexión de los nodos IoT con Node-RED mediante MQTT (0,2 puntos)

Se implementará la comunicación entre los ESP32 y la instancia Cloud de Node-RED utilizando MQTT.

**Broker de pruebas:** `test.mosquitto.org:1883`

Los nodos publicarán mediciones en los topics definidos por el equipo, permitiendo comprobar su recepción mediante nodos `mqtt in` y `debug`.


**📸 Evidencia: recepción de mensajes MQTT**

[Insertar capturas del monitor serie de los ESP32 y del panel Debug de Node-RED]


---

## 🎛️ 4. Control remoto de actuadores desde Node-RED (0,2 puntos)

Se implementará el control de los actuadores simulados mediante comandos enviados desde el dashboard remoto.


### 4.2. Implementación de comandos

**Descripción:** [Explicar cómo se reciben e interpretan las órdenes MQTT en el ESP32]

**📸 Evidencia: control desde el dashboard**

[Insertar captura del control y fotografía o evidencia del actuador respondiendo]

**Código fuente:** [Enlace al firmware]

---

## 📷 5. Evidencias fotográficas y código fuente 

En este apartado se recopilarán las fotografías de los nodos construidos y los enlaces al código desarrollado para las comunicaciones y el control remoto.

### 5.1. Fotografías del hardware


[Insertar fotografía del montaje físico]

### 5.2. Repositorio de código

- **Código del nodo:** [Enlace]
- **Flujos Node-RED:** [Enlace]
- **Diseños Fritzing (.fzz):** [Enlace]


---

## ✅ Resumen del estado de la práctica

| Apartado | Estado |
|---|---|
| 1. Diseños Fritzing | listo |
| 2. Construcción física | Pendiente |
| 3. Comunicación MQTT | Pendiente de pruebas con ESP32 físico |
| 4. Control remoto de actuadores | Pendiente |
| 5. Fotografías y código | En preparación |
| 6. Notificación al profesor | Pendiente |

---

[[⬅️ Volver a la portada de BunkerOS](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki/Home)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki/Home)

**Grupo 5 — Novas Arquitecturas e Paradigmas IoT (2026/2027)**