# Paso 7e — Caracterización del proceso 6.3.2 Evaluación y control del proyecto

## 1. Identificación del proceso

- **Nombre del proceso:** 6.3.2 Evaluación y control del proyecto (ISO/IEC/IEEE 12207:2017) · CMMI PMC
- **Relacionado con (de la tabla de selección de 07a):** Ruta crítica (también riesgos)
- **Justificación de la selección:** Controla las 16 actividades críticas y el colchón de 8 días. Si falla, un retraso en cualquiera de ellas se convierte en incumplimiento del plazo contractual sin que nadie lo detecte. Está en 21 elementos de las tres tablas de [[07a-Aplicacion-Normativa]].
- **Lidera el tailoring:** @ByronArenilla (Byron)

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

**Contexto que justifica la adaptación.** El propósito del proceso es, en
palabras de la norma, *«to assess if the plans are aligned and feasible;
determine the status of the project, technical and process performance; and
direct execution to help ensure that the performance is according to plans and
schedules, within projected budgets, to satisfy technical objectives»*
(6.3.2.1). En [[06a-Intro-Estimacion]] el equipo solo *planificó* (6.3.1): la
red PERT de [[06c-Cronograma-PERT-Ruta-Critica]] deja 114 días hábiles en la
ruta crítica frente a 122 disponibles. Ese margen de 8 días es pequeño: un
solo retraso de una semana en ACT-08 o ACT-18 lo consume casi entero. Por eso
este proceso se aplica completo en lo que toca a la ruta crítica, a los hitos
H1 a H5 y al colchón. Se adaptan con profundidad acotada las tareas que
suponen una organización con varios proyectos, una oficina de proyectos o
tecnologías nuevas que vigilar. El proceso usa como insumos el registro de
riesgos del Paso 5, las mediciones de los RNF de [[07c-Proceso-Verificacion]] y
las no conformidades de [[07d-Proceso-Aseguramiento-Calidad]].

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) «Plan for project assessment and control.»** | **Se aplica** | Sin una estrategia escrita, el seguimiento depende de la memoria del líder y los retrasos se ven cuando ya no hay margen. |
| a) 1) *«Define the project assessment and control strategy.»* | **Se aplica completa** | La estrategia queda en el PMP (secciones 6.3 y 6.4 de [[08a-PMP]]): seguimiento semanal de la ruta crítica, revisión de hito al cierre de H1 a H5, valor ganado (SPI y CPI) y reglas de consumo del colchón con umbrales de acción. |
| **b) «Assess the project.»** | **Se aplica** | Es el núcleo del proceso: comparar el avance real con la línea base de 06c. |
| b) 1) *«Assess the alignment of project objectives and plans with the project context.»* | **Aplica con profundidad acotada** | Solo se revisa al cierre de cada hito, cuando cambia el contexto: por ejemplo, si las clínicas piloto no entregan las credenciales de sus APIs antes de ACT-17 (supuesto del contrato). No hay un portafolio de proyectos con el cual alinear. |
| b) 2) *«Assess the management and technical plans against objectives to determine adequacy and feasibility.»* | **Se aplica** | Al cierre de cada incremento se recalcula la probabilidad de terminar el 30 de julio con las duraciones reales. Si baja del 80 %, el plan deja de ser factible y se activa c) 2). |
| b) 3) *«Assess the project and its technical status against appropriate plans to determine actual and projected cost, schedule, and performance variances.»* | **Se aplica completa** | Cada semana se calculan las variaciones de cronograma y de costo (SV, CV, SPI y CPI) contra la línea base y se proyecta la fecha de fin. La variación técnica es el estado de los RNF medidos en la verificación. |
| b) 4) *«Assess the adequacy of the roles, responsibilities, accountabilities, and authorities.»* | **Aplica con profundidad acotada** | Se revisa solo cuando hay ausencia o rotación de alguien del equipo (RSG-13) o cuando una actividad crítica no tiene responsable claro. La matriz base está en la sección 4.6.3 del PMP. |
| b) 5) *«Assess the adequacy and availability of resources allocated to the project.»* | **Se aplica** | Cada semana se verifica que las personas asignadas a la actividad crítica en curso estén disponibles y que los servicios externos (Firebase, cuentas de las tiendas, APIs de las clínicas) estén activos. |
| b) 6) *«Assess progress using measured achievement and milestone completion.»* | **Se aplica completa** | El avance se mide con criterios objetivos, no con porcentajes estimados: una actividad `[ACT-XX]` solo cuenta como terminada cuando su issue se cierra con sus productos entregados, y un hito solo se cumple con el acta de aceptación firmada y los RNF del incremento verificados. |
| b) 7) *«Conduct required management and technical reviews, audits, and inspections.»* | **Parcial** | Se hacen la revisión semanal de seguimiento y la revisión de hito. Las revisiones técnicas son de [[07c-Proceso-Verificacion]] y las auditorías de [[07d-Proceso-Aseguramiento-Calidad]]; este proceso usa sus resultados y no las repite. |
| b) 8) *«Monitor critical processes and new technologies.»* | **Aplica con profundidad acotada** | Se vigilan dos dependencias críticas que el equipo no controla: el comportamiento de las notificaciones *push* en segundo plano en Android e iOS (RSG-06) y la revisión de Google Play y App Store (RSG-15). No se adoptan tecnologías nuevas durante el proyecto. |
| b) 9) *«Analyze measurement results and make recommendations.»* | **Se aplica** | Si SPI o CPI bajan de 0,95 o el colchón se consume más rápido que el avance, el líder analiza la causa y recomienda una acción concreta en el informe semanal. |
| b) 10) *«Record and provide status and findings from the assessment tasks.»* | **Se aplica completa** | El estado queda en el Project (vista «Roadmap» y campo de estado de cada `[ACT-XX]`) y en un informe semanal corto que se envía al cliente. El informe de hito se adjunta al acta de aceptación. |
| b) 11) *«Monitor process execution within the project.»* | **Parcial** | Solo se verifica que los procesos del mapa de [[03a-Mapa-Procesos-Caracterizacion]] se ejecuten en el orden del ciclo de vida. La evaluación de la adherencia a cada proceso es de 6.3.8 ([[07d-Proceso-Aseguramiento-Calidad]]). |
| **c) «Control the project.»** | **Se aplica** | Medir sin corregir no protege el plazo. |
| c) 1) *«Initiate necessary actions needed to address identified issues.»* | **Se aplica completa** | Cada desviación que supere un umbral se registra como issue con responsable y fecha, y se sigue hasta cerrarla. |
| c) 2) *«Initiate necessary project replanning.»* | **Se aplica** | Si el retraso acumulado de la ruta crítica supera el colchón o la probabilidad de cumplir baja del 80 %, se recalcula la red PERT y se propone al cliente un nuevo plan (con los mismos pasos de CMMI SP 3.2 aplicados en 06a). |
| c) 3) *«Initiate change actions when there is a contractual change to cost, time, or quality due to the impact of an acquirer or supplier request.»* | **Se aplica** | Si el cambio viene del cliente o de un proveedor (por ejemplo, una clínica sin API o un cambio de políticas de las tiendas), se tramita con el control de cambios de [[08b-Contrato]] y la sección 6.2 del PMP, y se aplican las exoneraciones de la cláusula de penalizaciones. |
| c) 4) *«Recommend the project to proceed toward the next milestone or event, if justified.»* | **Se aplica completa** | Al cierre de cada incremento, el líder recomienda empezar la **integración** del siguiente (ACT-15 y ACT-20) solo si el acta del anterior está firmada, no quedan defectos de severidad alta y el colchón restante es suficiente para lo que falta. El diseño y la implementación del siguiente no esperan el acta ([[04c-Modelo-Ciclo-Vida]]). |

## 3. Caracterización según CMMI

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

Las citas son del texto en español entregado en el curso, *Una Introducción a
CMMI* (*white paper*, 2006), que resume el CMMI v1.1. Es la misma fuente de
[[06a-Intro-Estimacion]].

### 3.1 Objetivo y prácticas genéricas

Se persigue **«GG 2 Institucionalizar un proceso administrado»**, igual que en
los demás ejercicios del equipo. El seguimiento del proyecto tiene que hacerse
cada semana y de la misma forma durante seis meses, aunque cambien las
personas.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| «GP 2.2 Planificar el proceso» | **Aplica** | La estrategia de evaluación y control (tarea a) 1) de la ISO) es el plan del proceso: qué se mide, con qué frecuencia, con qué umbrales y quién decide. |
| «GP 2.3 Proveer recursos» | **Aplica** | GitHub Projects con la vista «Roadmap», la hoja del cronograma con fórmulas, el registro de horas del equipo y 45 minutos semanales del líder y del equipo para la reunión de seguimiento. |
| «GP 2.4 Asignar responsabilidades» | **Aplica** | El líder del proyecto ejecuta y aprueba el seguimiento; cada responsable de actividad actualiza el estado de su `[ACT-XX]`; el cliente decide sobre replanificaciones y cambios. |
| «GP 2.6 Administrar la configuración» | **Aplica** | La línea base del cronograma (06c y los Milestones) y la del presupuesto (06b) no se editan: cada replanificación aprobada se registra como una nueva versión del PMP con un commit que explica el motivo. |
| «GP 2.7 Identificar e involucrar a los interesados» | **Aplica** | El cliente recibe el informe semanal y participa en la revisión de cada hito; las clínicas piloto informan cualquier retraso en las credenciales de sus APIs. |
| «GP 2.8 Monitorear y controlar el proceso» | **Aplica** | Se controla el propio seguimiento: que el informe semanal salga todas las semanas y que cada acción correctiva abierta tenga fecha y se cierre. |
| «GP 2.10 Revisar el estado con la alta gerencia» | **Aplica** | En cada revisión de hito, el estado del cronograma, el presupuesto y los riesgos se presenta al representante del cliente y al responsable de la consultora. Es la práctica que [[07c-Proceso-Verificacion]] delega en este proceso. |

*Prácticas genéricas no seleccionadas:* **GP 2.1** (no hay una organización
con políticas propias que citar), **GP 2.5** (se supone un líder con
experiencia en PERT y valor ganado) y **GP 2.9** (la adherencia a este proceso
la evalúa 6.3.8 dentro de su plan general, sin una auditoría propia).

### 3.2 Área de proceso Monitoreo y Control del Proyecto (PMC)

Propósito, según el texto citado: *«monitorear la ejecución del proyecto
–empleando para ello el plan- y gestionar acciones correctivas en el caso de
detectarse desvíos»*. Es la contraparte de PP, aplicada en 06a.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Monitorear el Proyecto:** «El avance y la performance del proyecto se monitorean respecto a lo establecido en el plan de proyecto.» | **Aplica** | Corresponde a la actividad b) de la ISO. |
| «SP 1.1 Monitorear los parámetros de planificación del proyecto» | **Aplica completa** | Se monitorean los parámetros que salieron de PP: duración real frente a TE de cada actividad, esfuerzo real frente a las 2.016 horas del FPA y costo real frente a la curva S (tareas b) 3) y b) 6)). |
| «SP 1.2 Monitorear los compromisos» | **Aplica** | Se siguen los compromisos externos que condicionan la ruta crítica: credenciales de las APIs antes de ACT-17, disponibilidad de las clínicas piloto para ACT-10, ACT-16 y ACT-21, y firma de actas en cinco días hábiles. |
| «SP 1.3 Monitorear los riesgos del proyecto» | **Aplica** | En la reunión semanal se revisan los riesgos ligados a la ruta crítica (RSG-03, RSG-11, RSG-12, RSG-13 y RSG-15) y se actualiza su estado en el registro. La gestión completa de riesgos es de [[05a-Intro-Gestion-Riesgos]]. |
| «SP 1.4 Monitorear la administración de datos del proyecto» | **No se aplica** | Igual que en 06a (SP 2.3 de PP no se aplicó): los datos del proyecto viven en GitHub, que ya los versiona. |
| «SP 1.5 Monitorear la participación de los interesados» | **Parcial** | Solo se registra si el cliente y las clínicas piloto asistieron a las validaciones y revisiones de hito, porque su ausencia retrasa la aceptación. |
| «SP 1.6 Conducir revisiones de avance» | **Aplica completa** | Reunión semanal de 45 minutos con el equipo: avance de la actividad crítica en curso, SPI y CPI, colchón restante y acciones abiertas (tareas b) 7) y b) 10)). |
| «SP 1.7 Conducir revisiones de cumplimiento de hitos» | **Aplica completa** | Al cierre de H1 a H5 se revisa con el cliente el cumplimiento del hito con criterios objetivos y se decide si se continúa (tarea c) 4)). |
| **SG 2 Gestionar Acciones Correctivas:** «Cuando los resultados o la performance del proyecto se desvían significativamente del plan se gestionan acciones correctivas.» | **Aplica** | Corresponde a la actividad c) de la ISO. |
| «SP 2.1 Analizar temas pendientes» | **Aplica** | Cada desviación sobre los umbrales se analiza para encontrar la causa y decidir si basta una acción local o hay que replanificar (tarea b) 9)). |
| «SP 2.2 Ejecutar acciones correctivas» | **Aplica completa** | La acción se registra como issue con responsable y fecha, y se ejecuta (tareas c) 1) y c) 2)). |
| «SP 2.3 Administrar acciones correctivas» | **Aplica** | Se verifica en la revisión siguiente si la acción corrigió la desviación; si no, se escala al cliente. |

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

> Entre paréntesis se indica la cláusula que respalda cada decisión. Las
> tareas de la ISO se nombran por su letra y número dentro de 6.3.2.3.

**Un seguimiento que no depende de la memoria del líder.** El 1 de febrero de
2027, el día en que arranca ACT-01, el líder del proyecto dejó escrita la
estrategia de evaluación y control en el PMP (**ISO a) 1)**, **GP 2.2 Planificar
el proceso**). Tiene tres piezas: una reunión semanal de seguimiento de 45
minutos, una revisión con el cliente al cierre de cada hito y unos umbrales que
dicen cuándo hay que actuar. Para hacerlo posible, el equipo recibió los
recursos: la vista «Roadmap» del Project, la hoja del cronograma con fórmulas
y un registro de horas por actividad (**GP 2.3 Proveer recursos**). Las
responsabilidades también quedaron claras: cada responsable de actividad
actualiza el estado de su issue `[ACT-XX]`, el líder consolida y decide, y el
cliente aprueba las replanificaciones (**GP 2.4 Asignar responsabilidades**).
Todo el proceso se repite igual las 25 semanas, como un proceso administrado
(**GG 2**).

**Medir con hechos, no con porcentajes.** Cada viernes, el líder compara lo
real con la línea base de [[06c-Cronograma-PERT-Ruta-Critica]]
(**b) 3)**, **SG 1 Monitorear el Proyecto**, **SP 1.1 Monitorear los parámetros
de planificación del proyecto**). Para no depender de «vamos en un 80 %», el
avance se mide de forma objetiva: una actividad solo cuenta como terminada
cuando su issue se cierra con sus productos, y un hito solo se cumple con el
acta firmada (**b) 6)**). Con eso calcula el valor ganado de la semana: el
valor planificado sale de la curva S de [[06b-Presupuesto-Curva-S]], el valor
ganado del costo presupuestado de lo terminado y el costo real del registro de
horas. De ahí salen el SPI y el CPI. También verifica que las personas de la
actividad crítica en curso estén disponibles y que Firebase, las cuentas de
las tiendas y las APIs de las clínicas sigan activas (**b) 5)**).

**El ejemplo: dos días que salen del colchón en ACT-09.** En la semana 10, la
verificación del incremento 1 encuentra que RNF-07 no se cumple: el 95 % de los
recordatorios sale en 3,4 segundos, no en 2 ([[07c-Proceso-Verificacion]]).
Corregirlo toma dos días hábiles. Como ACT-09 está en la ruta crítica, el
retraso pasa entero a la fecha de fin. En la reunión semanal
(**SP 1.6 Conducir revisiones de avance**), el líder analiza el caso
(**b) 9)**, **SP 2.1 Analizar temas pendientes**). Con 42 de 114 días
recorridos de la ruta crítica (37 %), se gastaron 2 de los 8 días del colchón
(25 %). El consumo del colchón va por detrás del avance, así que el proyecto
sigue en zona verde según las reglas de la sección 6.3 de [[08a-PMP]]. La
recomendación es no replanificar y tomar una acción local (**SG 2 Gestionar
Acciones Correctivas**). El desarrollador backend corrige el envío en lotes, el analista vuelve a
verificar y la acción se registra como issue enlazado a ACT-09, con
responsable y fecha (**c) 1)**, **SP 2.2 Ejecutar acciones correctivas**). La
semana siguiente, el líder confirma que la segunda medición dio 1,6 segundos y
cierra la acción (**SP 2.3 Administrar acciones correctivas**). El consumo del
colchón queda registrado en el informe semanal, que se envía al cliente
(**b) 10)**, **GP 2.7 Identificar e involucrar a los interesados**).

**Vigilar lo que el equipo no controla.** La ruta crítica tiene dos
dependencias externas: las APIs de las clínicas (ACT-18) y la revisión de las
tiendas (ACT-24). Cada semana, el líder revisa los compromisos que las
sostienen. Las clínicas piloto deben entregar las credenciales de prueba antes
de que termine ACT-17, y el cliente debe firmar cada acta en cinco días
hábiles (**SP 1.2 Monitorear los compromisos**). También revisa si las
clínicas asistieron a las validaciones, porque sin ellas no hay acta
(**SP 1.5**, de forma parcial). En la misma reunión se actualiza el estado de
los riesgos de la ruta crítica: RSG-11 clínicas sin API, RSG-12 retraso en la
ruta crítica, RSG-13 rotación del equipo, RSG-15 rechazo en las tiendas y
RSG-03 cambios de alcance (**SP 1.3 Monitorear los riesgos del proyecto**).
Además se sigue de cerca el comportamiento de las notificaciones en segundo
plano en las versiones nuevas de Android e iOS (RSG-06), que puede afectar
ACT-08 y ACT-20 (**b) 8)**, con profundidad acotada).

**Cuando el problema viene de afuera.** Supongamos que en la semana 17 una de
las dos clínicas piloto informa que su sistema de gestión no tiene API
documentada. Eso no es un retraso del equipo: es un supuesto del contrato que
no se cumple. El líder revisa si el plan sigue alineado con el nuevo contexto
(**b) 1)**) y si sigue siendo factible (**b) 2)**). Recalcula la probabilidad de
cumplir con las duraciones reales y abre una solicitud de cambio según
[[08b-Contrato]] (**c) 3)**). La integración con esa clínica pasa a
importación CSV y el retraso que cause no genera penalización. Si en cambio la
probabilidad de terminar el 30 de julio bajara del 80 %, el líder recalcularía
la red PERT y propondría un nuevo plan al cliente, con los mismos criterios de
ajuste que se usaron al fijar la línea base (**c) 2)**).

**Las revisiones de hito.** Al cierre de cada incremento, el líder y el
representante del cliente revisan juntos el estado del cronograma, el
presupuesto, los riesgos y los RNF verificados (**SP 1.7 Conducir revisiones
de cumplimiento de hitos**, **GP 2.10 Revisar el estado con la alta
gerencia**). Para la revisión usan los informes técnicos de
[[07c-Proceso-Verificacion]] y las auditorías de
[[07d-Proceso-Aseguramiento-Calidad]], sin repetirlos (**b) 7)**, de forma
parcial). También comprueban que los procesos del incremento se ejecutaron en
el orden del ciclo de vida (**b) 11)**, de forma parcial) y que los roles
siguen cubiertos, en especial si alguien del equipo salió (RSG-13)
(**b) 4)**, con profundidad acotada). El líder solo recomienda empezar la
integración del incremento siguiente si el acta está firmada, no quedan defectos
de severidad alta y el colchón restante alcanza para lo que falta
(**c) 4)**). Si se aprueba una
replanificación, la línea base no se borra: la nueva versión del cronograma
entra al PMP con un commit que explica el motivo (**GP 2.6 Administrar la
configuración**). Por último, el líder se controla a sí mismo: revisa que el
informe semanal haya salido todas las semanas y que no queden acciones
correctivas abiertas sin fecha (**GP 2.8 Monitorear y controlar el proceso**).

### Limitaciones de la adaptación

- **El valor ganado depende de 06b.** El SPI y el CPI necesitan la curva S
  del presupuesto como valor planificado. Mientras no exista un registro de
  horas real, el cálculo del ejemplo es ilustrativo.
- **El equipo del curso no es el que ejecuta.** La estrategia supone el
  equipo de seis personas de 06c. Con otro equipo, cambian los umbrales de
  disponibilidad (b) 5)).
- **PERT supone que la ruta crítica no cambia.** Por eso el seguimiento
  semanal vigila también las actividades con poca holgura (ACT-05, ACT-07,
  ACT-12, ACT-14 y ACT-19), que podrían volverse críticas con un retraso
  moderado.

### Nota de la Entrega 2

Esta caracterización es la línea base de la Entrega 1 y no se reescribe. El
ciclo PDCA de [[E2-04a-Ciclo-PDCA]] cambió dos cosas de la tarea **b) 6)**:
las actividades críticas de más de 10 días tienen un corte de avance los
miércoles, además de la reunión del viernes, y el informe semanal lleva el
KPI-2 de consumo del colchón junto con el SPI. Ambas quedan en la sección 6.3
de [[08a-PMP]] (versión 2.1).
