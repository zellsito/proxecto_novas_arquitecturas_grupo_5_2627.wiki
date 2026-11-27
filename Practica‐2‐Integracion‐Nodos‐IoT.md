<html>
<body>
<!--StartFragment--><h1><span>🔧 Práctica 2 — Diseño e Integración de Nodos IoT con Cloud</span></h1><blockquote><p><strong><span>Proyecto:</span></strong><span> BunkerOS — Arquitectura IoT Resiliente</span><br><strong><span>Asignatura:</span></strong><span> Novas Arquitecturas e Paradigmas IoT</span><br><strong><span>Curso:</span></strong><span> 2026/2027 — Grupo 5</span><br><strong><span>Fecha de entrega:</span></strong><span> 30/11/2026 — 10:00 h</span><br><strong><span>Tecnologías:</span></strong><span> Fritzing, ESP32-S3, Arduino IDE, MQTT y Node-RED</span></p></blockquote><div><hr></div><h2><span>📋 Objetivo de la práctica</span></h2><p><span>Diseñar, construir e integrar los nodos IoT físicos de BunkerOS con la arquitectura Cloud desarrollada en la Práctica 1.</span></p><p><span>Se realizará el diseño electrónico de los nodos, su montaje físico y la comunicación bidireccional mediante MQTT, permitiendo supervisar mediciones y controlar actuadores desde Node-RED.</span></p><div><hr></div><h2><span>🛠️ 1. Diseño de los nodos IoT mediante Fritzing (0,2 puntos)</span></h2><p><span>Se presentan los diseños electrónicos de los nodos del proyecto, incluyendo las tres vistas solicitadas: </span><strong><span>Breadboard, Schematic y PCB</span></strong><span>.</span></p><h3><span>1.1. Nodo ambiental y acceso</span></h3><p><strong><span>Responsable:</span></strong><span> [Nombre del integrante]</span></p><p><strong><span>Componentes:</span></strong><span> [Indicar microcontrolador, sensores y actuadores utilizados]</span></p><p><strong><span>Descripción:</span></strong><span> [Breve descripción del nodo y sus funciones]</span></p><p><strong><span>📸 Vista Breadboard</span></strong></p><p><span>[Insertar captura]</span></p><p><strong><span>📸 Vista Schematic</span></strong></p><p><span>[Insertar captura]</span></p><p><strong><span>📸 Vista PCB</span></strong></p><p><span>[Insertar captura]</span></p><h3><span>1.2. Nodo hídrico</span></h3><p><strong><span>Responsable:</span></strong><span> Daniel Pérez Pérez</span></p><p><strong><span>Componentes:</span></strong></p><ul><li><p><span>FireBeetle ESP32-S3.</span></p></li><li><p><span>Sensor SCD30 de CO₂, temperatura y humedad.</span></p></li><li><p><span>Sensor capacitivo de humedad SEN0193.</span></p></li></ul><p><strong><span>Descripción:</span></strong><span> Diseño del nodo mediante Fritzing, utilizando comunicación I²C para el SCD30 y una entrada analógica para el SEN0193. Se incorpora un conector de tres pines para situar el sensor capacitivo fuera de la PCB.</span></p><p><span>El diseño incluye un plano de masa en la capa superior de la placa.</span></p><p><strong><span>📸 Vista Breadboard</span></strong></p><p><span>[Insertar captura del montaje]</span></p><p><strong><span>📸 Vista Schematic</span></strong></p><p><span>[Insertar captura del esquemático]</span></p><p><strong><span>📸 Vista PCB</span></strong></p><p><span>[Insertar captura del diseño PCB]</span></p><p><strong><span>Archivo fuente de Fritzing:</span></strong><span> [Enlace al archivo .fzz del repositorio]</span></p><h3><span>1.3. Nodo coordinador</span></h3><p><strong><span>Responsable:</span></strong><span> [Nombre del integrante]</span></p><p><strong><span>Componentes:</span></strong><span> [Indicar microcontrolador, LCD, buzzer y otros elementos utilizados]</span></p><p><strong><span>Descripción:</span></strong><span> [Breve explicación de las funciones del coordinador]</span></p><p><strong><span>📸 Vista Breadboard</span></strong></p><p><span>[Insertar captura]</span></p><p><strong><span>📸 Vista Schematic</span></strong></p><p><span>[Insertar captura]</span></p><p><strong><span>📸 Vista PCB</span></strong></p><p><span>[Insertar captura]</span></p><div><hr></div><h2><span>🔌 2. Construcción de los nodos IoT con hardware real (0,2 puntos)</span></h2><p><span>En esta sección se documentará el montaje físico de los nodos diseñados en el apartado anterior.</span></p><h3><span>2.1. Nodo ambiental y acceso</span></h3><p><strong><span>Montaje:</span></strong><span> [Describir brevemente las conexiones realizadas]</span></p><p><strong><span>Estado:</span></strong><span> Pendiente de documentación.</span></p><h3><span>2.2. Nodo hídrico</span></h3><p><strong><span>Montaje:</span></strong><span> [Describir la conexión de los sensores físicos al ESP32-S3]</span></p><p><strong><span>Estado:</span></strong><span> Pendiente de montaje y verificación física.</span></p><h3><span>2.3. Nodo coordinador</span></h3><p><strong><span>Montaje:</span></strong><span> [Describir los elementos utilizados y sus conexiones]</span></p><p><strong><span>Estado:</span></strong><span> Pendiente de documentación.</span></p><div><hr></div><h2><span>📡 3. Conexión de los nodos IoT con Node-RED mediante MQTT (0,2 puntos)</span></h2><p><span>Se implementará la comunicación entre los ESP32 y la instancia Cloud de Node-RED utilizando MQTT.</span></p><p><strong><span>Broker de pruebas:</span></strong><span> </span><code><span>test.mosquitto.org:1883</span></code></p><p><span>Los nodos publicarán mediciones en los topics definidos por el equipo, permitiendo comprobar su recepción mediante nodos </span><code><span>mqtt in</span></code><span> y </span><code><span>debug</span></code><span>.</span></p><h3><span>3.1. Publicación de telemetría</span></h3>
Nodo | Topic MQTT | Estado
-- | -- | --
Ambiental | bunker/g5/telemetria/ambiente | Pendiente
Acceso | bunker/g5/telemetria/acceso | Pendiente
Hídrico | bunker/g5/telemetria/hidrico | Pendiente

<div><hr></div><p><a href="https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/wiki/Home"><span>⬅️ Volver a la portada de BunkerOS</span></a></p><p><strong><span>Grupo 5 — Novas Arquitecturas e Paradigmas IoT (2026/2027)</span></strong></p><!--EndFragment-->
</body>
</html># 🔧 Práctica 2 — Diseño e Integración de Nodos IoT con Cloud

> **Proyecto:** BunkerOS — Arquitectura IoT Resiliente  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT  
> **Curso:** 2026/2027 — Grupo 5  
> **Fecha de entrega:** 30/11/2026 — 10:00 h  
> **Tecnologías:** Fritzing, ESP32-S3, Arduino IDE, MQTT y Node-RED

---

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



**📸 Vista Schematic**

[Insertar captura del esquemático]

**📸 Vista PCB**

[Insertar captura del diseño PCB]

**Archivo fuente de Fritzing:** [Enlace al archivo .fzz del repositorio]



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