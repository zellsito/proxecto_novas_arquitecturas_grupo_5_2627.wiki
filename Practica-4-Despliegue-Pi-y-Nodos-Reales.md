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

> 🚧 *Sección reservada para documentar el pinaje definitivo y evidencias del Nodo Ambiente (Temperatura, Humedad, Escotilla y Extractor).*

> 📸 **[PENDIENTE]** Guardar foto real del Nodo Ambiente en `wiki_repo/img/p4_nodo_ambiente.jpg`
>
> ![Nodo Ambiente Real](img/p4_nodo_ambiente.jpg)

---

### 3.3. Nodo Hídrico (`esp32-water-01`)

> 🚧 *Sección reservada para documentar el montaje definitivo y evidencias del Nodo Hídrico (Nivel de agua, Fuga en suelo y Electroválvula).*

> 📸 **[PENDIENTE]** Guardar foto real del Nodo Hídrico en `wiki_repo/img/p4_nodo_hidrico.jpg`
>
> ![Nodo Hídrico Real](img/p4_nodo_hidrico.jpg)

---

[⬅️ Volver a la portada de la Wiki](Home)
