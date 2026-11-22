# Paso 7d — Caracterización del proceso 6.3.8 Aseguramiento de la calidad

## 1. Identificación del proceso

- **Nombre del proceso:** 6.3.8 Aseguramiento de la calidad (ISO/IEC/IEEE 12207:2017) · CMMI PPQA
- **Relacionado con (de la tabla de selección de 07a):** Riesgos (también calidad y ruta crítica)
- **Justificación de la selección:** Es la revisión independiente que detecta a tiempo supuestos falsos, prototipos poco usables, incumplimientos legales y de las tiendas. Si falla, varios riesgos se materializan sin aviso. Está en 17 elementos de las tres tablas de [[07a-Aplicacion-Normativa]].
- **Lidera el tailoring:** @DavidCastro88 (David)

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

**Contexto que justifica la adaptación.** El propósito del proceso es, en
palabras de la norma, *«to help ensure the effective application of the
organization's Quality Management process to the project»* (6.3.8.1), y la
norma agrega que *«Quality Assurance focuses on providing confidence that
quality requirements will be fulfilled»*. VetReminder no tiene detrás una
organización con un sistema de gestión de la calidad propio: la consultora es
hipotética y el proceso 6.2.5 *Quality Management* quedó fuera del mapa de
procesos ([[03a-Mapa-Procesos-Caracterizacion]]). Por eso el aseguramiento de
la calidad se adapta para dar esa confianza con las reglas del propio
proyecto: los criterios de aceptación de los RF, los umbrales de los RNF, la
Ley 1581, las políticas de las tiendas y los procesos que el equipo definió en
la wiki. Su foco son los siete riesgos de 07a que dependen de una revisión
independiente (RSG-01, 02, 04, 05, 07, 14 y 15) y las cuatro actividades
críticas donde se cierra un incremento o el proyecto (ACT-09, ACT-15, ACT-20 y
ACT-25).

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) «Prepare for quality assurance.»** | **Se aplica** | Sin una estrategia, las revisiones serían ocasionales y dependerían de quién tenga tiempo. |
| a) 1) *«Define a Quality Assurance strategy.»* i) *«Priorities for applying Quality Assurance resources to processes and tasks that have the most significant impact on the quality of the delivered products and services;»* | **Se aplica completa** | La prioridad sale de 07a: la seguridad y privacidad (RNF-01, RNF-02, RNF-06, RNF-17), la accesibilidad (RNF-11), los permisos por rol (RNF-16), la Ley 1581 (RSG-07), los avisos legales de las consultas (RSG-14) y las políticas de las tiendas (RSG-15). |
| a) 1) ii) *«Defined roles, responsibilities, accountabilities, and authorities;»* | **Se aplica** | El líder del proyecto es el responsable del aseguramiento de la calidad; el analista de pruebas lo apoya y audita el trabajo del líder. Quien hace la auditoría puede detener el cierre de un incremento si hay una no conformidad alta abierta. |
| a) 1) iii) *«Evaluation criteria and methods for processes, products, and services, including criteria for product or service acceptance;»* | **Se aplica completa** | Los criterios son las listas de chequeo de cada auditoría, que salen de los criterios de aceptación del contrato y del PMP 4.5: criterios Dado/Cuando/Entonces de los RF, umbrales de los RNF y ningún defecto abierto de severidad alta. El método es la auditoría con evidencia (issues, *pull requests*, informes). |
| a) 1) iv) *«Activities appropriate to each supplier (including subcontractors);»* | **No se aplica** | No hay subcontratistas ([[08a-PMP]], 6.6). Firebase, Google, Apple y el correo son servicios comerciales que se tratan como riesgos (RSG-08, RSG-15). |
| a) 1) v) *«Required verification, validation, monitoring, measurement, review, inspection, audit, and test activities specific to the products or services;»* | **Se aplica** | La estrategia no repite la verificación: se apoya en ella ([[07c-Proceso-Verificacion]]) y agrega auditorías de proceso y de producto en momentos fijos (tabla de la narrativa). |
| a) 1) vi) *«Problem resolution and process and product improvement activities.»* | **Se aplica** | Cada no conformidad es un issue con responsable y fecha; las que se repiten pasan a la retrospectiva del incremento ([[08a-PMP]], 4.2). |
| a) 2) *«Establish independence of quality assurance from other life cycle processes.»* | **Parcial** | Con seis personas no hay un área de calidad separada. La independencia se logra con una regla: nadie audita su propio trabajo. El líder audita lo que hace el equipo y el analista de pruebas audita los planes y los informes del líder. |
| **b) «Perform product or service evaluations.»** | **Se aplica** | Es la mitad del proceso: revisar los productos antes de que lleguen al cliente. |
| b) 1) *«Evaluate products and services for conformance to established criteria, contracts, standards, and regulations.»* | **Se aplica completa** | Se auditan los requisitos (claridad y trazabilidad, RSG-01), los prototipos (accesibilidad WCAG 2.1, RSG-04), las pantallas de consentimiento y las reglas de seguridad (Ley 1581, RSG-07), los avisos legales de las consultas (RSG-14) y la ficha de la app antes de enviarla a las tiendas (RSG-15). |
| b) 2) *«Monitor that verification and validation of the outputs of the life cycle processes are performed to determine conformance to specified requirements.»* | **Se aplica** | Antes de cerrar ACT-09, ACT-15 y ACT-20 se revisa que cada RNF del incremento tenga un procedimiento ejecutado y un resultado registrado, y que la validación con usuarios tenga su encuesta SUS. |
| **c) «Perform process evaluations.»** | **Se aplica** | La otra mitad: revisar que el equipo trabaje como dice el plan. |
| c) 1) *«Evaluate project life cycle processes for conformance.»* | **Se aplica** | Se auditan cuatro procesos: revisión entre pares (ningún *pull request* sin aprobación), control de cambios (ningún cambio sin issue aprobado), gestión de riesgos (cada riesgo de impacto Alto con plan y disparador) y verificación (procedimientos según la estrategia, GP 2.9 de 07c). |
| c) 2) *«Evaluate tools and environments that support or automate the process for conformance.»* | **Aplica con profundidad acotada** | Solo se revisa lo que afecta la calidad: la protección de la rama principal en GitHub, la separación de los proyectos de Firebase (pruebas y producción) y que la integración continua corra las pruebas. |
| c) 3) *«Evaluate supplier processes for conformance to process requirements.»* | **No se aplica** | No hay proveedores con procesos que auditar, por la misma razón de a) 1) iv). |
| **d) «Manage QA records and reports.»** | **Se aplica** | Sin registros no hay evidencia de que la calidad se aseguró. |
| d) 1) *«Create records and reports related to quality assurance activities.»* | **Se aplica completa** | Cada auditoría deja un issue con el label `calidad`, la lista de chequeo diligenciada y su resultado. |
| d) 2) *«Maintain, store, and distribute records and reports.»* | **Se aplica** | Los issues quedan en el repositorio y el resumen de cada incremento va en el informe de hito al cliente. |
| d) 3) *«Identify incidents and problems associated with product, service, and process evaluations.»* | **Se aplica** | Cada hallazgo se clasifica como no conformidad alta, media u observación, con responsable. Las lecciones aprendidas se anotan en el mismo issue. |
| **e) «Treat incidents and problems.»** | **Se aplica** | Una no conformidad que no se cierra es, según la nota de la norma, un requisito que el proyecto puede incumplir. |
| e) 1) a e) 3) *«Record, analyze and classify incidents.»* · *«Identify selected incidents to associate with known errors or problems.»* · *«Record, analyze and classify problems.»* | **Se aplica** | Al registrar un hallazgo se revisa si ya pasó antes (otro issue `calidad` del mismo tipo). Si se repite, deja de ser un incidente y se trata como problema. |
| e) 4) *«Identify root causes and treatment of problems where feasible.»* | **Parcial** | Solo para los problemas que se repiten o los de severidad alta, con la pregunta «¿por qué?» en la retrospectiva. No se hace un análisis formal de causa raíz. |
| e) 5) *«Prioritize treatment of problems (problem resolution) and track corrective actions.»* | **Se aplica completa** | Las no conformidades altas se corrigen antes de cerrar el incremento; las medias, en el incremento siguiente. Cada acción correctiva se sigue en el issue. |
| e) 6) *«Analyze trends in incidents and problems.»* | **Parcial** | Al cierre de cada incremento se cuentan los hallazgos por tipo; no hay análisis estadístico. |
| e) 7) *«Identify improvements in processes and products that may prevent future incidents and problems.»* | **Se aplica** | Cada problema repetido produce una mejora concreta, por ejemplo un punto nuevo en la lista de chequeo de los *pull requests*. |
| e) 8) *«Inform designated stakeholders of the status of incidents and problems.»* | **Se aplica** | El estado de las no conformidades va en el informe semanal y en el informe de hito. |
| e) 9) *«Track incidents and problems to closure.»* | **Se aplica completa** | Un issue `calidad` solo se cierra cuando el auditor revisa la evidencia de la corrección. |

## 3. Caracterización según CMMI

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

Las citas siguen la traducción al español de CMMI para Desarrollo v1.3, como
en [[02a-Tailoring-Normativo-Requisitos]], [[06a-Intro-Estimacion]] y
[[07c-Proceso-Verificacion]].

### 3.1 Objetivo y prácticas genéricas

Se persigue **«GG 2 Institucionalizar un proceso administrado»**, igual que en
los demás ejercicios del equipo, para que las auditorías se hagan en las
mismas fechas y con los mismos criterios en los tres incrementos.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| «GP 2.2 Planificar el proceso» | **Aplica** | La estrategia de la tarea a) 1) de la ISO es el plan: qué se audita, con qué lista de chequeo y en qué momento del cronograma. |
| «GP 2.3 Proveer recursos» | **Aplica** | Horas del líder dentro de la gestión continua (1.1.2 a 1.1.5 de la EDT) y del analista de pruebas, más las listas de chequeo en la wiki. Su costo ya está en [[06b-Presupuesto-Curva-S]]. |
| «GP 2.4 Asignar responsabilidades» | **Aplica** | Líder responsable, analista de pruebas de apoyo, y la regla de que nadie audita su propio trabajo (tarea a) 2)). |
| «GP 2.6 Administrar la configuración» | **Aplica** | Las listas de chequeo y los registros de auditoría están versionados en la wiki y en los issues. |
| «GP 2.10 Revisar el estado con el nivel directivo superior» | **Aplica** | En cada hito, el resumen de las no conformidades se presenta al responsable de la consultora y al cliente, junto con el acta de aceptación. |

*Prácticas genéricas no seleccionadas:* **GP 2.1** (no hay una política
organizacional de calidad que citar; esa es la brecha de 6.2.5),
**GP 2.5** (se supone un líder con experiencia en auditorías), **GP 2.7**
(los interesados externos participan a través de la validación y la
aceptación, no de las auditorías), **GP 2.8** (el seguimiento del proceso lo
hace la evaluación y control del proyecto, [[07e-Proceso-Evaluacion-Control]])
y **GP 2.9** (evaluar la adherencia del propio aseguramiento de la calidad
sería auditar al auditor; en un equipo de seis personas lo cubre la revisión
cruzada del analista de pruebas).

### 3.2 Área de proceso Aseguramiento de la calidad del proceso y del producto (PPQA)

Propósito: «proporcionar al personal y a la gerencia una visión objetiva de
los procesos y de sus productos de trabajo asociados».

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Evaluar objetivamente los procesos y los productos de trabajo:** «La adherencia del proceso realizado y de los productos de trabajo y servicios asociados a las descripciones de proceso, estándares y procedimientos aplicables se evalúa objetivamente» | **Aplica** | Corresponde a las actividades b) y c) de la ISO. |
| «SP 1.1 Evaluar objetivamente los procesos» | **Aplica** | Auditoría de la revisión entre pares, el control de cambios, la gestión de riesgos y la verificación (tarea c) 1)). |
| «SP 1.2 Evaluar objetivamente los productos de trabajo» | **Aplica completa** | Auditoría de requisitos, prototipos, consentimiento y reglas de seguridad, avisos legales y ficha de las tiendas (tarea b) 1)). |
| **SG 2 Proporcionar una visión objetiva:** «Se hace seguimiento y se comunican las no conformidades y se asegura su resolución» | **Aplica** | Corresponde a las actividades d) y e) de la ISO. |
| «SP 2.1 Comunicar y resolver las no conformidades» | **Aplica completa** | Cada no conformidad se comunica al responsable con un issue y, si no se resuelve en el incremento, se escala al líder o al responsable de la consultora (tareas e) 5) y e) 8)). |
| «SP 2.2 Establecer registros» | **Aplica** | Issues con el label `calidad`, listas de chequeo diligenciadas y resumen en el informe de hito (tareas d) 1) y d) 2)). |

## 4. Narrativa de implementación consolidada

**Un proceso con plan y con dueño.** En la semana de arranque, el líder del
proyecto escribió en la wiki la estrategia de aseguramiento de la calidad,
que funciona como el plan del proceso (**GG 2**, **GP 2.2**, **ISO a) 1)**).
Para decidir dónde poner el esfuerzo, tomó las tablas de
[[07a-Aplicacion-Normativa]]: lo que más puede fallar sin que nadie lo note es
la protección de los datos, la accesibilidad, los permisos por rol, la Ley
1581, los avisos legales de las consultas y las políticas de las tiendas
(**a) 1) i)**). Asignó los roles: él es el responsable de las auditorías y el
analista de pruebas lo apoya. La regla es que nadie audita su propio trabajo,
así que los planes y los informes del líder los audita el analista
(**a) 1) ii)**, **a) 2)** de forma parcial, **GP 2.4**). Las horas de los dos ya
estaban en el presupuesto, dentro de la gestión continua y de las actividades
del analista (**GP 2.3**).

**Criterios antes que opiniones.** Para cada auditoría, el líder preparó una
lista de chequeo tomada de los criterios de aceptación del contrato: los
criterios Dado/Cuando/Entonces de los RF, los umbrales de los RNF y ningún
defecto abierto de severidad alta (**a) 1) iii)**). La estrategia no repite la
verificación, se apoya en ella (**a) 1) v)**), y deja escrito que cada hallazgo
se trata como issue y que los que se repiten van a la retrospectiva
(**a) 1) vi)**). Las listas quedaron versionadas en la wiki (**GP 2.6**).

| Momento | Qué se audita | Actividad del cronograma |
|---|---|---|
| H1 | Requisitos refinados (claridad, criterios verificables, trazabilidad) y prototipos frente a WCAG 2.1 | ACT-02 y ACT-05 |
| Cierre de cada incremento | Que cada RNF del incremento tenga procedimiento y resultado; revisión entre pares, control de cambios y riesgos; reglas de seguridad de Firebase | ACT-09, ACT-15 y ACT-20 (ruta crítica) |
| Incremento 2 | Avisos legales y alerta de síntomas de las consultas rápidas (RSG-14); consentimiento de datos (RSG-07) | ACT-14 y ACT-15 |
| Antes de publicar | Ficha de la app, permisos y política de privacidad frente a las políticas vigentes de Google Play y App Store (RSG-15) | ACT-24 |
| Cierre | Que todos los issues `calidad` estén cerrados y que el instrumento de la meta del 70 % esté instalado (RSG-05) | ACT-25 (ruta crítica) |

**Revisar el producto y el proceso.** Durante el incremento 1, el líder revisó
una muestra de *pull requests* y encontró dos integrados sin aprobación de un
revisor (**c) 1)**, **SP 1.1 Evaluar objetivamente los procesos**). También
revisó que la rama principal estuviera protegida en GitHub y que la
integración continua corriera las pruebas antes de cada integración: la regla
de protección no estaba activada (**c) 2)**). Los dos hallazgos quedaron
como issues `calidad` (**d) 1)**). La causa era la misma: la protección de la
rama se había dejado para después de ACT-04. Se activó y desde entonces
GitHub no deja integrar sin aprobación (**e) 4)**, **e) 7)**).

**El ejemplo: las consultas rápidas en el incremento 2.** Antes de cerrar
ACT-15, el líder audita las consultas rápidas con la lista de chequeo de
RSG-14 y RSG-07 (**b) 1)**, **SP 1.2 Evaluar objetivamente los productos de
trabajo**). Comprueba que el dueño acepta, antes de enviar cada consulta, que
la respuesta es orientación y no reemplaza la consulta presencial (RF-33). Ahí
encuentra una **no conformidad alta**: la pantalla de respuesta del
veterinario no muestra la opción «requiere consulta presencial» de RF-34
cuando la consulta tiene fotos. También encuentra una **no conformidad
media**: los enlaces de las fotos vencen en 30 minutos y RNF-17 pide 15 o
menos. Revisa además que cada RNF del incremento tenga su procedimiento
ejecutado y su resultado en el informe de verificación (**b) 2)**).

Registra los dos hallazgos como issues `calidad`, con la evidencia y su
clasificación (**d) 3)**, **e) 1)**, **e) 3)**). Busca si ya habían pasado
antes: el de RNF-17 se parece a uno del incremento 1 sobre la duración de las
sesiones, así que deja de ser un incidente aislado y se trata como problema de
configuración de tiempos de vencimiento (**e) 2)**). Se lo comunica al
desarrollador *backend* y al móvil responsable (**SG 2**, **SP 2.1 Comunicar y
resolver las no conformidades**). La alta se corrige antes de cerrar el
incremento y la media, en la primera semana del incremento 3 (**e) 5)**). El
líder vuelve a revisar con evidencia, una captura de la pantalla y la prueba
de las reglas de seguridad, y solo entonces cierra los issues (**e) 9)**). Como
mejora, la lista de chequeo de los *pull requests* suma un punto: «¿los
tiempos de vencimiento coinciden con el RNF?» (**e) 7)**).

**Informar y aprender.** Al cierre de cada incremento, el líder cuenta los
hallazgos por tipo: en el incremento 2 la mayoría fueron de configuración de
seguridad, así que el incremento 3 empieza con una revisión de las reglas de
Firebase (**e) 6)** de forma parcial). El estado de las no conformidades va en
el informe semanal y en el de hito (**e) 8)**, **d) 2)**, **SP 2.2 Establecer
registros**). En la revisión de H3, el resumen se presenta al responsable de la
consultora y al cliente junto con el acta de aceptación (**GP 2.10**). El mismo
ciclo se repite en ACT-20 y en la aceptación final (ACT-25), donde la última
auditoría confirma que no queda ningún issue `calidad` abierto.

**Lo que se dejó fuera.** No se evalúan proveedores ni subcontratistas,
porque no los hay (**a) 1) iv)** y **c) 3)**, no aplican).
