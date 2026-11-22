# 👤 Aportes Individuales — Luciano Ezequiel Salgado Bucco

> **Rol:** Software Architect / Backend Lead  
> **DNI:** 43944385X  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  

---

## 📋 Resumen Ejecutivo de Contribuciones

Como **Software Architect** del proyecto BunkerOS, mi responsabilidad principal abarcó el diseño y la cohesión técnica del sistema integral Edge-to-Cloud, garantizando la resiliencia offline, la estandarización de contratos de datos MQTT, el diseño del backend en Node-RED y el liderazgo en la calidad de código y documentación.

A continuación se detalla el desglose de tareas técnicas desarrolladas con evidencia de diseño e implementación:

---

## 🛠️ 1. Diseño de Arquitectura del Sistema (Edge-to-Cloud)

* **Definición de Topología Distribuida:** Concepción del modelo tripartito (Sensores Edge $\rightarrow$ Coordinador Local con Interbloqueo $\rightarrow$ Nube/Broker $\rightarrow$ Centro de Control / Dashboard).
* **Contratos de Comunicación MQTT:** Especificación rigurosa de tópicos con QoS y Retain (`telemetria/`, `alerta/`, `evento/`, `control/`, `estado/`).
* **Seguridad por Diseño (Safety Interlocks):** Lógica de corte inmediato ante fallas críticas (ej. interbloqueo de válvula de agua ante detección de fuga en suelo, con override de comandos manuales).

> ### 📸 Evidencia / Captura 1: Diagrama de Arquitectura General
> *Ubicación del esquema vectorial oficial:*
> ![Diagrama de Arquitectura](img/arq.svg)

---

## ⚙️ 2. Entorno de Desarrollo, Despliegue y Node-RED

* **Instanciación y Gestión de Entornos:** Configuración del entorno de desarrollo cloud en GitHub Codespaces y despliegue del motor Node-RED con persistencia de volúmenes de datos.
* **Backend y Enrutamiento de Flujos:** Establecimiento de la comunicación asíncrona entre las distintas piezas y subflujos en Node-RED, coordinando la ingesta de telemetría y el despacho de comandos de control.
* **Parametrización por Entorno:** Configuración de variables de ejecución para aislar namespaces de desarrollo (`bunker/g5`) y claves meteorológicas sin exponer secretos en el repositorio.

> ### 📸 Evidencia / Captura 2: Flujo de Backend y Enrutamiento en Node-RED
> *Ubicación de captura del flujo de backend y correlación en Node-RED:*
> ![Flujos de Node-RED](img/backend.jpg)

---

## 🧩 3. Coordinación Técnica, Control de Versiones y Auditorías

* **Gestión de PRs y Merge Grupal:** Revisión técnica de Pull Requests, resolución de conflictos de flujos JSON, verificación de esquemas y merge de las ramas de los integrantes del equipo.
* **Auditorías de Código y Refactorización (Anti-Smells):**
  * Detección y erradicación de "código zombi" en hooks de inicialización (`On Start`).
  * Desacoplamiento de pasarelas locales y eliminación de bypasses en memoria (`flow.set`), obligando a que todo comando manual viaje por MQTT formal.
  * Corrección de valores hardcodeados para garantizar que el sistema funcione en cualquier entorno sin intervención manual.
  * Documento de auditoría y comparativa formal de eventos en el repositorio: 📋 **[Ver Informe de Auditoría y Comparativa de Eventos (reporte1.md)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/auditoria/reporte1.md)**.

> ### 📸 Evidencia / Captura 3: Auditoría y Resolución de Conflictos
> *Documento de auditoría y comparativa técnica disponible en:*
> 📋 **[Ver Informe de Auditoría y Comparativa de Eventos en el Repositorio (reporte1.md)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/lucianosalgado/auditoria/reporte1.md)**

---

## 📚 4. Desarrollo de Documentación Oficial (Wiki)

* **Redacción de la Wiki del Proyecto:**
  * Estructuración y redacción de las páginas principales de la Wiki técnica:
    * 📐 **[1. Arquitectura General](Arquitectura-General)**
    * ⚖️ **[2. Edge vs Cloud: Reparto de Lógica](Edge-vs-Cloud-Logica)**
    * 📡 **[3. Protocolos y Tópicos MQTT](Protocolos-y-Topicos-MQTT)**
    * 🚀 **[Guía de Ejecución y Codespaces](Guia-de-Ejecucion)**
  * Elaboración de matrices de correspondencia de eventos y severidades (`INFO`, `WARNING`, `CRITICAL`).
  * Documentación de la estrategia de variables de entorno y despliegue sin dependencias fijas.
  * Enlace al índice general: 📖 **[Ir a la Portada de la Wiki](Home)**.

---

[⬅️ Volver a la portada de la Wiki](Home)
