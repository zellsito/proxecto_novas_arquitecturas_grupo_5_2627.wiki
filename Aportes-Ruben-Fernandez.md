# 👤 Aportes Individuales — Rubén Fernández Bastos

> **Rol:** Data Engineer / Cloud Ingestion Specialist  
> **DNI:** 39494438B  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  

---

## 📋 Resumen Ejecutivo de Contribuciones

Como **Data Engineer / Cloud Ingestion Specialist** del proyecto BunkerOS, mi responsabilidad principal abarcó la integración de servicios cloud externos (OpenWeatherMap API), la modelación y parseo de datos meteorológicos, la sincronización asíncrona entre capas y la gestión robusta de contingencias y fallos de red en la nube.

A continuación se detalla el desglose de tareas técnicas desarrolladas con evidencia de diseño e implementación:

---

## ☁️ 1. Integración con OpenWeatherMap API (Práctica 1)

* **Cliente HTTP Asíncrono en Node-RED:** Configuración de la llamada REST a los endpoints de la API de OpenWeatherMap para la monitorización de condiciones climáticas exteriores en la ciudad de Vigo.
* **Estrategia de Muestreo Eficiente:** Configuración del programador temporal (`Consultar cada 15 min`) para respetar las cuotas y límites de consumo de la API pública sin degradar la actualización del dashboard.
* **Construcción Dinámica de Peticiones:** Implementación del nodo `Configurar consulta HTTPS` para gestionar endpoints, coordenadas geográficas de Vigo, unidades métricas y claves de API de manera segura.

---

## 🔄 2. Modelado, Validación y Filtrado de Datos Meteorológicos

* **Normalización de Payloads:** Desarrollo del procesador de datos `Validar y formatear`, transformando la estructura compleja de la respuesta OpenWeatherMap a un modelo simplificado y compatible con el Dashboard de BunkerOS:
  * Extracción de temperatura exterior (°C).
  * Humedad ambiental exterior (%).
  * Presión barométrica y velocidad del viento.
  * Estado general del cielo y descripción del clima.
* **Correlación de Contexto Exterior:** Acondicionamiento de los datos climáticos para contrastar el ambiente subterráneo del búnker frente a las condiciones de la superficie.

---

## 🛡️ 3. Resiliencia, Manejo de Excepciones y Enrutamiento

* **Gestión de Errores con Nodos Catch:** Implementación del nodo `Catch Error de petición HTTP` para capturar timeouts, caídas del servicio externo o códigos 4xx/5xx de la API.
* **Estrategia de Fallback:** Creación de la lógica `Mostrar fallo de conexión` para emitir estados informativos claros en el dashboard y evitar que excepciones en la nube interrumpan el flujo de telemetría del búnker.
* **Desacoplamiento mediante Links:** Uso de nodos `link out` (`Tiempo exterior → Dashboard`) para transferir de manera limpia y modular los datos procesados a la capa de presentación.

---

## 📚 4. Artefactos y Código Entregado

* **Flujos de Integración y Procesamiento:**
  * 📄 **[rubenfernandez/bunker-os-openweather.json](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/rubenfernandez/bunker-os-openweather.json)**: Flujo modular de consulta, validación y control de errores HTTP de OpenWeatherMap.
  * 📄 **[rubenfernandez/flows.json](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/rubenfernandez/flows.json)**: Implementación completa de la canalización de datos y componentes de UI asociados.

---

[⬅️ Volver a la portada de la Wiki](Home)
