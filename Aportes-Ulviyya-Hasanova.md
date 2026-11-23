# 👤 Aportes Individuales — Ulviyya Hasanova

> **Rol:** UX / UI Specialist & Frontend Developer  
> **NIE:** Z3546129V  
> **Asignatura:** Novas Arquitecturas e Paradigmas IoT (Curso 2026 / 2027) — Grupo 5  
> **Versión documentada:** Fase 1 integrada · `flows.json` de `main` · 22/11/2026  

---


## 📋 Resumen Ejecutivo de Contribuciones

Como responsable del **diseño UX/UI y desarrollo frontend** de BunkerOS, mi contribución se centró en el diseño y la implementación del **Dashboard de supervisión del refugio** con **Node-RED Dashboard 2.0**. La interfaz organiza en una vista coherente el estado del sistema, las mediciones ambientales, los actuadores, la meteorología, las gráficas y el registro de eventos.

La propuesta facilita la lectura de estados normales y situaciones críticas mediante una jerarquía visual clara, indicadores diferenciados y avisos contextuales. La versión integrada de Fase 1 conecta el frontend con los flujos de backend y simulación desarrollados en el proyecto.

A continuación se presentan las decisiones de interfaz, su integración y las evidencias funcionales obtenidas durante las pruebas.

---

## 🎨 1. Diseño UX/UI y Organización de la Información

La estructura visual sigue el orden de consulta: primero el estado general, después las mediciones y acciones disponibles, y finalmente el histórico y las pruebas.

| Módulo de la interfaz | Información presentada |
| :--- | :--- |
| **Estado general del refugio** | Situación actual y contadores de alertas activas, críticas y avisos. |
| **Meteorología exterior** | Condiciones exteriores de Vigo en una tarjeta diferenciada. |
| **Monitorización ambiental y recursos** | Temperatura, humedad relativa, reserva de agua, escotilla y detección de fugas. |
| **Actuadores · confirmación MQTT** | Estados y controles del extractor, válvula de agua y seguridad perimetral. |
| **Evolución de las mediciones** | Gráficas de temperatura, humedad y disponibilidad de agua con umbrales de prueba. |
| **Auditoría y eventos de seguridad** | Registro de actividad reciente y avisos del sistema. |
| **Laboratorio de Inyección de Eventos** | Cinco escenarios de prueba y restablecimiento de la normalidad. |

- **Estados visuales:** identificación de las condiciones **NORMAL**, **AVISO** y **CRÍTICA** mediante etiquetas y estilos diferenciados.
- **Mensajes contextuales:** aviso de **«Bloqueo de seguridad activo»** junto a la válvula cuando existe una fuga de agua.
- **Coherencia visual:** tarjetas agrupadas por función, tipografía jerarquizada y gráficos presentados con referencias de umbrales de prueba.

---

## 🖥️ 2. Implementación del Frontend e Integración con Node-RED

- **Interfaz de supervisión:** desarrollo del Dashboard con **Node-RED Dashboard 2.0**, incluyendo panel de estado, tarjetas, controles, gráficas, auditoría y vistas de simulación.
- **Separación de responsabilidades en la versión integrada:**
  - `P1 · Centro de Control`: presentación del Dashboard y recepción del estado consolidado.
  - `P1 · Edge: ESP32 Coordinador & Sensores`: sensores virtuales y lógica de actuación simulada.
  - `P1 · Cloud: Ingesta & Correlación OWM`: procesamiento de mensajes MQTT y consolidación de información para el panel.
- **Controles y confirmación:** el frontend permite solicitar acciones; los estados que muestra corresponden a la información procesada por el sistema, no a una suposición basada únicamente en la pulsación de un botón.
- **Representación de datos:** las gráficas visualizan la evolución de temperatura, humedad relativa y reserva de agua, junto a sus umbrales de prueba.

---

## 🧪 3. Pruebas de Interfaz y Evidencias Visuales

- **Restablecimiento de normalidad:** `Operación normal`, **0 alertas activas**, **0 críticas** y **0 avisos**.
- **Incidencias simultáneas:** activación de temperatura alta, humedad alta, reserva baja, escotilla abierta y fuga de agua; **5 alertas**, **2 críticas** y **3 avisos**.
- **Respuesta ante fuga:** aviso de seguridad y válvula en estado `CLOSED`.
- **Solicitud de apertura durante una fuga:** rechazo con `REJECTED_INTERLOCK`, reflejado en auditoría como **«Comando rechazado: Interbloqueo de seguridad por fuga activo»**.
- **Información complementaria:** representación de meteorología de Vigo, evolución de mediciones y estados de actuadores.

### 3.1. Dashboard en operación normal

<p align="center">
  <a href="https://github.com/user-attachments/assets/d10ec449-18ed-43d7-a577-14c2fcab796c">
    <img src="https://github.com/user-attachments/assets/d10ec449-18ed-43d7-a577-14c2fcab796c" alt="BunkerOS: Dashboard integrado en operación normal" width="780" />
  </a>
</p>
<p align="center"><em>Figura 1. Vista general de BunkerOS en operación normal: sensores, actuadores, gráficas, auditoría y laboratorio de simulación.</em></p>

### 3.2. Dashboard con incidencias simultáneas

<p align="center">
  <a href="https://github.com/user-attachments/assets/e8e783f2-92df-4997-a1cd-22d89ef041ce">
    <img src="https://github.com/user-attachments/assets/e8e783f2-92df-4997-a1cd-22d89ef041ce" alt="BunkerOS: cinco incidencias simultáneas y bloqueo de seguridad" width="780" />
  </a>
</p>
<p align="center"><em>Figura 2. Cinco escenarios activos en Fase 1, con incidencia crítica y bloqueo de seguridad de la válvula.</em></p>

> **Alcance:** evidencias de la **Fase 1 con sensores y actuadores simulados**, obtenidas en un entorno de pruebas separado del MQTT compartido. No constituyen validación de hardware ESP32 ni de la comunicación ESP-NOW de fases posteriores.

---

## 📁 4. Artefactos y Código Entregado

- **Archivos del frontend e integración:**
  - 📄 [**BunkerOS_dashboard.json** — Dashboard UX/UI individual](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/ulviyyahasanova/BunkerOS_dashboard.json): desarrollo individual del panel en Node-RED Dashboard 2.0.
  - 📄 [**BunkerOS_WIKI_ALINEADO.json** — Integración alineada con la Wiki](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/ulviyyahasanova/integracion/BunkerOS_WIKI_ALINEADO.json): versión preparada con los tópicos MQTT documentados.
  - 📄 [**flows.json** — Flujo integrado de Fase 1](https://github.com/zellsito/proxecto_novas_arquitecturas_grupo_5_2627/blob/main/flows.json): implementación conjunta utilizada como referencia para las capturas y pruebas finales.
- **Evidencias de interfaz:** capturas de funcionamiento normal y activación de cinco incidencias incluidas en el apartado 3.

---

[⬅️ Volver a la portada de la Wiki](Home)