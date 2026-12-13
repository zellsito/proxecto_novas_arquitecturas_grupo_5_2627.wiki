# 🍓 Práctica 4 — Despliegue en Raspberry Pi y Nodos Físicos Reales

> **Objetivo:** Desplegar el **Nodo Fog** de BunkerOS en una **Raspberry Pi 3 Model B+ (`pi-iot`)** con reverse proxy **Nginx (:80)**, mantener el **Cloudlet** como failover automático, e integrar los **nodos ESP32 físicos** con el hardware definitivo.

![Arquitectura Práctica 4](img/p4_arquitectura_pi.svg)

---

## 1. Despliegue del Nodo Fog en Raspberry Pi (`pi-iot`)

Se grabó la microSD con **Raspberry Pi Imager** preconfigurando red Wi-Fi y acceso **SSH por usuario y contraseña** desde el primer arranque:

| Parámetro | Valor |
| :--- | :--- |
| **Hardware** | Raspberry Pi 3 Model B+ |
| **Herramienta** | Raspberry Pi Imager |
| **Hostname / Usuario / Clave SSH** | `pi-iot` / `pi-iot` / `pi-iot` |
| **IP en red local (Fog)** | `192.168.1.130` |

| Raspberry Pi Imager | Nodo Fog (`pi-iot`) operativo |
| :---: | :---: |
| ![Raspberry Pi Imager](img/p4_rpi_imager.png) | ![Raspberry Pi 3B+ pi-iot](img/pi.jpeg) |

### Conexión SSH y verificación de servicios en el Fog
```bash
ssh pi-iot@192.168.1.130
```

![Conexión SSH y servicios Docker en pi-iot](img/ssh.png)

### Reverse Proxy Nginx (puerto 80) y Dashboard en vivo sobre el Fog

| Servicio | Contenedor | Puerto | Función |
| :--- | :--- | :---: | :--- |
| **Nginx** | `bunkeros-nginx` | **`80`** | Reverse proxy directo al Dashboard (`http://192.168.1.130/`) |
| **Node-RED** | `bunkeros-nodered` | `1880` | Ingesta MQTT, correlación OWM y Dashboard 2.0 *(+ tarjeta CO₂)* |
| **Mosquitto** | `bunkeros-mosquitto` | `1883` | Broker MQTT local primario (`bunker/g5/#`) |

![Dashboard BunkerOS en Fog puerto 80](img/dashpi.png)

---

## 2. Cloudlet de Respaldo (`192.168.1.132`)

El Cloudlet sobre PC/WSL ya estaba operativo desde la **[Práctica 3](Practica-3-Cloudlet-Edge-Computing)** con el mismo stack Docker (**Nginx :80 + Node-RED + Mosquitto**). En esta fase actúa como **respaldo automático (failover)**: si el Fog cae, los nodos ESP32 conmutan a `192.168.1.132` en 3–5 s y regresan solos apenas la Raspberry Pi vuelve a estar disponible.

![Dashboard en Cloudlet 192.168.1.132](img/dashcloudlet.png)

---

## 3. Nodos Físicos Reales

Con los sensores definitivos disponibles, se implementaron los nodos físicos independientes.

### 3.1. Nodo Coordinador / HMI (`esp32_coordinador` · `esp32-coord-01`)

Montado sobre **DFRobot FireBeetle 2 ESP32-S3** con pantalla local, alerta sonora, medición de CO₂ en superficie y **failover MQTT automático** (`192.168.1.130` Pi → `192.168.1.132` PC, con failback cada `5 s`).

![Pinout ESP32 Coordinador](img/p4_pinout_coordinador.svg)

| Componente | Pines en `config.h` | Voltaje | Rol |
| :--- | :--- | :---: | :--- |
| **LCD 0802A (8×2, 4 bits)** | `RS=D3(38)`, `E=D6(18)`, `D4=A0(4)`, `D5=A1(5)`, `D6=A2(6)`, `D7=D5(7)`, `RW/VO=GND` | `5V` *(Luz: `3.3V`)* | Carrusel de estadísticas y banner prioritario de alertas |
| **Buzzer pasivo** | `MO (GPIO 15)` + `GND` | `3.3V` | Patrones acústicos (`INFO`, `WARNING`, `CRITICAL`) |
| **Keyestudio MQ-135** | `AO → A4 (GPIO 10)` | `5V` | Telemetría `telemetria/co2` (5 s) y alerta `alerta/co2` (>= 1000 ppm) |

#### Montaje físico real
| Vista completa (ESP32-S3 + LCD + Buzzer + MQ-135) | Detalle de protoboard y bus LCD |
| :---: | :---: |
| ![Nodo Coordinador Completo](img/nodo_coordinador_2.jpeg) | ![Detalle Nodo Coordinador](img/nodo_coordinador_1.jpeg) |

#### Carrusel en vivo del Display LCD 0802A (6 vistas)
| 1. Ambiente (`T` / `H`) | 2. CO₂ local (`MQ-135`) | 3. Hídrico (`H2O` / `VLV`) |
| :---: | :---: | :---: |
| ![Display Temp y Hum](img/display1.jpeg) | ![Display CO2](img/display2.jpeg) | ![Display Agua y Valvula](img/display3.jpeg) |

| 4. Actuadores (`FAN` / `ESC`) | 5. Fog Primario (`P.130`) | 6. Cloudlet Failover (`S.132`) |
| :---: | :---: | :---: |
| ![Display Fan y Escotilla](img/display5.jpeg) | ![Display Broker Primario](img/display4.jpeg) | ![Display Failover S.132](img/display6.jpeg) |

#### Pruebas de Failover y Failback por Monitor Serie (Fog `.130` ↔ Cloudlet `.132`)

**Failover automático (`.130` → `.132`):**
![Log Failover Coordinador](img/coodinador_failover.png)

**Failback automático al recuperar el Fog (`.132` → `.130`):**
![Log Failback Coordinador](img/coordinador_failback.png)

---

### 3.2. Nodo Ambiente (`esp32-env-01`)

Implementado sobre **DFRobot FireBeetle 2 ESP32-S3** con sensor de temperatura y humedad **DHT11**, sensor magnético **Reed Switch** para detectar la apertura de la escotilla y **relé Keyestudio** para el control físico del extractor. Incorpora comunicación MQTT mediante Wi-Fi y **failover/failback automático** (Fog `.130` ↔ Cloudlet `.132`).

![Pinout Nodo Ambiente](img/p4_pinout_ambiente.png)

| Componente | GPIO / Conexión | Alimentación | Función |
| :--- | :--- | :---: | :--- |
| **DHT11 Keyestudio** | `DATA → A0 (GPIO 4)` | `3,3 V`* | Medición de temperatura y humedad |
| **Reed Switch Keyestudio** | `S → A1 (GPIO 5)` | `3,3 V` | Detección de apertura y cierre de la escotilla |
| **Relé Keyestudio (1 canal)** | `S → GPIO 18` | `5 V (VCC USB)` | Control físico del extractor |

*La tensión del DHT11 debe corresponder a la variante del módulo utilizada y al acondicionamiento de su señal.

#### Montaje físico real

![Montaje completo del Nodo Ambiente](img/p4_daniel_ambiente_montaje.png)

#### Pruebas de funcionamiento y telemetría MQTT

Se verificó la lectura del DHT11, la detección de apertura/cierre mediante Reed Switch y la publicación de telemetría real en `bunker/g5/telemetria/ambiente` y `bunker/g5/telemetria/acceso`, con identificación `esp32-env-01` y `simulated: false`.

![Telemetría ambiental y estado de escotilla](img/p4_daniel_ambiente_mqtt.png)

#### Pruebas de Failover y Failback por Monitor Serie  (Fog `.130` ↔ Cloudlet `.132`)

**Failover automático (`.130` → `.132`):** al interrumpir el broker Fog, el nodo recuperó la comunicación MQTT mediante el Cloudlet. Se verificó también la recepción de órdenes de ventilación.

![Failover de ambos nodos](img/p4_daniel_failover_ambiente.png)

**Failback automático (`.132` → `.130`):** tras restablecer el Fog, el nodo recuperó la conexión prioritaria y continuó publicando telemetría.

![Failback de ambos nodos](img/p4_daniel_failback_ambiente.png)


### 3.3. Nodo Hídrico (`esp32-water-01`)

Implementado sobre **ESP32 Dev Module (ESP32-WROOM-32)** con sensor ultrasónico **HC-SR04** para estimar el nivel de agua, **sensor de fugas Keyestudio** y **servomotor SG90** como representación de una válvula. Incorpora control local del actuador, comunicación MQTT y **failover/failback automático** (Fog `.130` ↔ Cloudlet `.132`).

![Pinout Nodo Hídrico](img/p4_pinout_hidrico.png)

| Componente | GPIO / Conexión | Alimentación | Función |
| :--- | :--- | :---: | :--- |
| **HC-SR04** | `TRIG → GPIO 26`, `ECHO → GPIO 25` (mediante divisor resistivo) | `5 V` | Medición del nivel del depósito |
| **Sensor de fugas Keyestudio** | `S/AO → GPIO 34 (ADC)` | `3,3 V` | Detección de presencia de agua |
| **Servomotor SG90** | `PWM → GPIO 18` | `5 V` | Apertura y cierre de válvula simulada |

#### Montaje físico real

![Montaje completo del Nodo Hídrico](img/p4_daniel_hidrico_montaje.png)

#### Pruebas de funcionamiento y telemetría MQTT

Se verificaron las mediciones de distancia y nivel de agua mediante HC-SR04, la lectura del sensor de fugas y el accionamiento del servomotor. Los valores se publicaron en `bunker/g5/telemetria/hidrico` y se recibieron estados de control desde `bunker/g5/estado/actuadores`, con identificación `esp32-water-01` y `simulated: false`.

![Telemetría y control del Nodo Hídrico](img/p4_daniel_hidrico_mqtt.png)

### Pruebas de Failover y Failback por Monitor Serie (Fog `.130` ↔ Cloudlet `.132`)

**Failover automático (`.130` → `.132`):** al interrumpir el broker Fog, el nodo recuperó la comunicación MQTT mediante el Cloudlet. Se verificó también la recepción de órdenes de ventilación.

![Failover de ambos nodos](img/p4_daniel_failover_hidrico.png)

**Failback automático (`.132` → `.130`):** tras restablecer el Fog, el nodo recuperó la conexión prioritaria y continuó publicando telemetría.

![Failback de ambos nodos](img/p4_daniel_failback_hidrico.png)

---

[⬅️ Volver a la portada de la Wiki](Home)
