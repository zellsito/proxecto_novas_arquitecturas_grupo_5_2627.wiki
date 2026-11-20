# 4. Modo Offline y Acceso Local por IP

En un sistema de soporte vital para infraestructuras críticas (búnker), la pérdida de conectividad a Internet no debe comprometer la monitorización ni la capacidad de actuación humana sobre el sistema.

---

## 1. Comportamiento ante Caída de Conectividad (Offline First)

Si el router pierde el enlace WAN (corte de fibra óptica, caída del proveedor de internet o fallo en la nube):
1. **El Broker MQTT Cloud y Node-RED quedan inaccesibles.**
2. **Los microcontroladores locales NO se bloquean:** El ESP32 Gateway detecta la desconexión del broker y activa un temporizador de reintento en segundo plano (no bloqueante), manteniendo el resto de tareas operativas.
3. **La red P2P (ESP-NOW) continúa al 100%:** Los nodos subterráneos de sensores y actuadores siguen comunicándose mediante radiofrecuencia directa en la capa de enlace (sin requerir IP ni router).

---

## 2. Servidor Web Local Embebido en el ESP32

El ESP32 Gateway aloja un servidor HTTP liviano (`WebServer` o `AsyncWebServer`) expuesto en la red de área local (LAN) del búnker.

```
       [ Dispositivo Móvil / Laptop del Búnker ]
                          │
                          │ Conexión Wi-Fi LAN (Sin salida a Internet)
                          ▼
            [ Router Wi-Fi del Refugio ]
                          │
                          │ IP Local: 192.168.1.150 (o http://bunker.local)
                          ▼
             ┌─────────────────────────┐
             │      ESP32 Gateway      │
             │   (Servidor Web Local)  │
             └─────────────────────────┘
```

### Características de la Interfaz Local:
* **Acceso por IP / mDNS:** Accesible desde cualquier navegador ingresando `http://192.168.1.X` o `http://bunker.local`.
* **Dashboard HTML/JS Ligero:**
  * Muestra el estado en tiempo real de todos los sensores (temperatura, escotilla, nivel de agua, presencia de fugas).
  * Informa el estado de enlace con la Nube: `CLOUD: DESCONECTADO (MODO LOCAL ACTIVO)`.
  * Proporciona botones de anulación manual de emergencia (ej: "Cerrar Válvula", "Encender Ventilación").
* **API REST Local:** Expone endpoints simples para integración o diagnóstico:
  * `GET /api/status`: Devuelve el JSON completo con las lecturas de los nodos.
  * `POST /api/valve`: Permite abrir/cerrar la electroválvula localmente.

---

## 3. ¿Existe conflicto entre el Servidor Local y Node-RED?

**No.** El diseño unifica la lógica de negocio en el firmware del ESP32:
* Tanto el callback de un mensaje MQTT proveniente de la nube como el handler de una petición HTTP `POST` proveniente del navegador local invocan el **mismo despachador interno de acciones**.
* Si existe un peligro físico detectado por los sensores, el interbloqueo de seguridad rechaza la acción independientemente de si la petición provino de Node-RED o de la interfaz web local.
