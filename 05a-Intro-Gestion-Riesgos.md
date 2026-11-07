# Paso 5.1 — Introducción a la Gestión de Riesgos

Redactar una breve introducción de cómo el equipo abordará la gestión
de riesgos, mediante un ejercicio de *tailoring* de los procesos
correspondientes de la norma de ciclo de vida (ISO/IEC/IEEE 12207:2017)
y de los objetivos y prácticas específicas y genéricas del CMMI
asociados a dicho proceso.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quienes lideren los ejercicios de *tailoring* de los
> Pasos 6 y 7, de modo que — entre este paso, el Paso 6 y los tres (3)
> procesos mínimos del Paso 7 — cada uno de los cinco integrantes del
> equipo realice un ejercicio completo e independiente de *tailoring*
> de ISO/IEC/IEEE 12207 y CMMI.

## Desarrollo del tailoring

VetReminder maneja datos de salud de las mascotas y datos personales de sus dueños, depende de servicios externos (Firebase, notificaciones push con FCM y APNs, correo y las APIs de las clínicas) y debe cumplir metas medibles: respuesta de 2 s o menos, disponibilidad del 99,9 %, índice de fallos menor al 1 %, SUS superior a 80 y cambios desplegados en 48 h o menos. Todo esto se desarrolla en seis meses, en tres incrementos y con un equipo de tres personas. Por eso el equipo adopta una gestión de riesgos **continua y transparente**, basada en el *tailoring* de la ISO/IEC/IEEE 12207:2017 y del área de proceso de Gestión del Riesgo (RSKM) del CMMI.
 
La gestión se lleva en GitHub. Cada amenaza identificada se registra como un **Issue individual** con el label `riesgo` y con un responsable (*Assignee*), usando el formulario «Riesgo» (causa, efecto, probabilidad, impacto, estrategia y plan de acción). Los riesgos se numeran como `[RSG-XX]` (RSG-01 a RSG-15, repartidos entre los tres integrantes) y se priorizan en la vista «Registro de Riesgos» de GitHub Projects mediante un análisis cualitativo de probabilidad e impacto. El equipo los revisa al cierre de cada incremento.
 
### 1. Adaptación de la ISO/IEC/IEEE 12207:2017
 
Se selecciona el proceso **6.3.4 Gestión de riesgos** (*Risk Management Process*), que en el mapa de procesos del Paso 3 está clasificado como proceso de apoyo.
 
- **6.3.4.1 Propósito.** El proceso busca, en palabras de la norma, «identify, analyze, treat and monitor risks continually». *Justificación e implementación:* se adopta para vigilar el proyecto de forma permanente y anticipar problemas como clínicas sin API para integrarse, límites de las notificaciones push en segundo plano en Android e iOS, el SLA de Firebase frente al 99,9 % prometido y el tratamiento de datos personales bajo la Ley 1581 de 2012, antes de que afecten un incremento.
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **6.3.4.3 c) Analizar riesgos.** La actividad consiste en identificar los riesgos y estimar la probabilidad y las consecuencias de cada uno. *Justificación e implementación:* se adapta con una escala cualitativa de probabilidad (Baja, Media, Alta) e impacto (Bajo, Medio, Alto) que se registra en cada Issue. Cada riesgo menciona además los RF o RNF que afecta, como los de recordatorios (RF-20 a RF-25) o de rendimiento (RNF-05 y RNF-07).
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **6.3.4.3 d) Tratar riesgos.** La actividad consiste en definir alternativas de tratamiento e implementarlas para que el riesgo sea aceptable. *Justificación e implementación:* se adapta con las cuatro estrategias de respuesta (evitar, transferir, mitigar o aceptar) y un plan de acción, documentados en cada Issue. Los riesgos tratados alimentan la reserva de contingencia del presupuesto (Paso 6) y las cláusulas del contrato (Paso 8).
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **6.3.4.3 e) Monitorear riesgos.** La actividad consiste en dar seguimiento a los riesgos y a su tratamiento. *Justificación e implementación:* se adapta con la revisión del Registro de Riesgos al cierre de cada incremento, donde se actualizan probabilidad, impacto y estado de cada Issue y se agregan los riesgos nuevos.
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
### 2. Adaptación del CMMI (área de proceso RSKM, nivel 3 de madurez)
 
Para complementar la norma se adoptan las metas y prácticas del área **Gestión del Riesgo (RSKM)**, que pertenece al nivel 3 (Definido).
 
- **SG 1 Preparar la gestión del riesgo, SP 1.1 Determinar fuentes y categorías de riesgo.** *Justificación e implementación:* el equipo clasifica los riesgos de VetReminder en tres categorías: **Técnicos y de arquitectura** (notificaciones push, dependencia de Firebase, rendimiento de 2 s y disponibilidad del 99,9 %), **De negocio y de dominio** (clínicas sin API, adopción por parte de los usuarios, meta del 70 % de mejora en el seguimiento y protección de datos personales) y **De gestión y de proyecto** (equipo de tres personas, plazo de seis meses, retrasos en la ruta crítica y definición tardía de la extensión).
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **SG 2 Identificar y analizar riesgos, SP 2.1 Identificar riesgos.** *Justificación e implementación:* sustenta la creación estructurada de los Issues `[RSG-XX]`, con causa, efecto, responsable y requisitos afectados.
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **SG 2, SP 2.2 Evaluar, categorizar y priorizar riesgos.** *Justificación e implementación:* se calcula el nivel de severidad como probabilidad × impacto para ordenar la atención de las amenazas en la vista «Registro de Riesgos».
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **SG 3 Mitigar riesgos, SP 3.1 Desarrollar planes de mitigación de riesgos y SP 3.2 Implementar planes de mitigación de riesgos.** *Justificación e implementación:* cada Issue define su estrategia y su plan de acción, y el responsable le hace seguimiento hasta que el riesgo se cierra o se acepta.
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_
- **GG 2 Institucionalizar un proceso administrado, GP 2.6 Administrar la configuración.** *Justificación e implementación:* el Registro de Riesgos y sus planes de respuesta quedan bajo control de versiones en GitHub, y cualquier cambio se registra en el historial de Issues y de commits.
  > **Cita textual:** _(pegar aquí el texto de la cláusula, tomado de la norma)_

---

> El Registro de Riesgos completo (causa, efecto, responsable, análisis
> cualitativo, estrategia, plan de acción) se lleva como **Issues** con
> label `riesgo` — ver vista "Registro de Riesgos" en el Project.
