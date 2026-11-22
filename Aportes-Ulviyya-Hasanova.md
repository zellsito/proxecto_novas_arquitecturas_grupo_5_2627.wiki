# 👤 Aportes Individuales — Ulviyya Hasanova

> **Rol:** UX / UI Specialist & Frontend Developer  
> **NIE:** Z3546129V  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  
> **Versión documentada:** Fase 1 integrada · `flows.json` de `main` · 22/11/2026  

---

## 📋 Resumen Ejecutivo de Contribuciones

Como **UX / UI Specialist & Frontend Developer** del proyecto BunkerOS, mi responsabilidad principal abarcó la concepción, diseño e implementación integral del Dashboard de supervisión y control del refugio en **Node-RED Dashboard 2.0**, garantizando una jerarquía visual intuitiva para monitorización ambiental, control de actuadores, registro de auditoría y laboratorio de simulación.

---

## 1. Objetivo del frontend

El Dashboard de BunkerOS reúne en una sola interfaz la información necesaria para supervisar el refugio: estado general, sensores, meteorología, actuadores, evolución de las mediciones y registro de eventos. También permite solicitar acciones de control y activar escenarios de prueba desde el laboratorio de simulación.

La interfaz está implementada con **Node-RED Dashboard 2.0**. En la versión integrada, la presentación se organiza en el flujo **`P1 · Centro de Control`**, que recibe el estado consolidado desde el backend. La simulación de sensores y la lógica de actuación se encuentran en el flujo **`P1 · Edge: ESP32 Coordinador & Sensores`**; el procesamiento de datos MQTT se organiza en **`P1 · Cloud: Ingesta & Correlación OWM`**.

## 2. Organización de la interfaz

El diseño presenta la información de forma jerárquica para identificar rápidamente el estado del sistema y consultar los detalles de cada módulo.

| Zona del Dashboard | Información mostrada |
|---|---|
| **Estado general del refugio** | Estado normal o incidencia crítica; contadores de alertas activas, críticas y avisos |
| **Módulo meteorológico** | Condiciones exteriores de Vigo |
| **Monitorización ambiental y recursos** | Temperatura, humedad relativa, reserva de agua, escotilla y detección de fugas |
| **Actuadores · confirmación MQTT** | Estado del extractor, válvula de agua y seguridad perimetral; controles correspondientes |
| **Evolución de las mediciones** | Gráficas de temperatura, humedad y disponibilidad de agua |
| **Auditoría y eventos de seguridad** | Actividad reciente y avisos del sistema |
| **Laboratorio de Inyección de Eventos** | Cinco condiciones de simulación y opción de restablecer la normalidad |

La interfaz distingue visualmente los estados **NORMAL**, **AVISO** y **CRÍTICA**. Cuando existe una fuga de agua, muestra un aviso específico de **bloqueo de seguridad** junto al control de la válvula.

## 3. Evidencias visuales

### 3.1. Operación normal

<p align="center">
  <a href="https://github.com/user-attachments/assets/d10ec449-18ed-43d7-a577-14c2fcab796c">
    <img
      src="https://github.com/user-attachments/assets/d10ec449-18ed-43d7-a577-14c2fcab796c"
      alt="BunkerOS - Dashboard en operación normal"
      width="900"
    />
  </a>
</p>

*Figura 1. Vista completa de BunkerOS en operación normal, con cero alertas activas, indicadores ambientales, actuadores, gráficas, auditoría y laboratorio de simulación.*

En la captura, el sistema muestra **Operación normal**, con **0 alertas activas, 0 críticas y 0 avisos**. Los cinco indicadores están en estado normal; la escotilla aparece cerrada, no se detecta fuga y la válvula está abierta.

### 3.2. Incidencias simultáneas

<p align="center">
  <a href="https://github.com/user-attachments/assets/e8e783f2-92df-4997-a1cd-22d89ef041ce">
    <img
      src="https://github.com/user-attachments/assets/e8e783f2-92df-4997-a1cd-22d89ef041ce"
      alt="BunkerOS - Incidencias simultáneas y bloqueo de seguridad"
      width="900"
    />
  </a>
</p>


*Figura 2. Prueba con cinco condiciones simultáneas: temperatura alta, humedad alta, reserva baja, escotilla abierta y fuga de agua.*

En este escenario, el panel muestra **5 alertas activas (2 críticas y 3 avisos)**. El extractor figura encendido y la válvula de agua permanece en estado **`CLOSED`**. La interfaz muestra el aviso **«Bloqueo de seguridad activo»** durante la fuga.

## 4. Interacción y respuesta del sistema

Los controles del Dashboard permiten solicitar acciones sobre el extractor, la válvula y la seguridad perimetral. El estado que se presenta al usuario procede de los mensajes procesados por el sistema; no se debe interpretar una pulsación como una confirmación automática del cambio físico o simulado.

En la versión integrada de Fase 1 se comprobó que, ante una fuga de agua, el coordinador simulado mantiene la válvula cerrada y rechaza las solicitudes de apertura con **`REJECTED_INTERLOCK`**. El rechazo se reflejó en el registro de eventos como **«Comando rechazado: Interbloqueo de seguridad por fuga activo»**.

## 5. Pruebas verificadas

| Prueba | Resultado observado |
|---|---|
| Restablecimiento de normalidad | 0 alertas activas; sensores en estado normal |
| Cinco condiciones simultáneas | 5 alertas visibles: 2 críticas y 3 avisos |
| Fuga de agua | Alerta crítica y válvula `CLOSED` |
| Solicitud de apertura durante una fuga | Comando rechazado por interbloqueo; evento registrado |
| Meteorología y gráficas | Datos de Vigo y evolución de mediciones visibles |
| Supervisión de actuadores | Estados y controles del extractor, válvula y perímetro visibles |

## 6. Alcance de la evidencia

Las capturas corresponden a la **Fase 1 con sensores y actuadores simulados**, ejecutada en un entorno de pruebas separado del MQTT compartido del grupo. Documentan el comportamiento de la interfaz y su integración con los flujos de simulación y backend. **No representan una validación de hardware físico ESP32 ni de la comunicación ESP-NOW**, previstas para fases posteriores.

**Código de referencia:** [Flujo integrado de Node-RED (`flows.json`)](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/flows.json).

---

[⬅️ Volver a la portada de la Wiki](Home)
