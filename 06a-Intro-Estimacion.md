# Paso 6.1 — Introducción a Estimación, Cronograma y Presupuesto

Redactar una breve introducción de cómo el equipo abordará la
estimación de esfuerzos, el cronograma y el presupuesto, mediante un
ejercicio de *tailoring* de los procesos correspondientes de la norma
de ciclo de vida (ISO/IEC/IEEE 12207:2017) y de los objetivos y
prácticas específicas y genéricas del CMMI asociados a dichos procesos.

> Este ejercicio debe ser liderado por un (1) integrante del equipo,
> distinto de quien lideró el Paso 5, de modo que — junto con los tres
> (3) procesos mínimos del Paso 7 — cada integrante del equipo realice
> al menos un ejercicio completo e independiente de *tailoring* de
> ISO/IEC/IEEE 12207 y CMMI. El equipo tiene tres integrantes, por lo que
> los cinco ejercicios se reparten como indica [[Home]].

## Desarrollo del tailoring

> **Lidera este ejercicio:** @ByronArenilla (Byron). Revisa: @DavidCastro88
> (David). Ver el reparto en [[Home]].

### 1. Introducción

#### 1.1 Propósito

Este documento describe cómo VetReminder estima su esfuerzo, construye su
cronograma y calcula su presupuesto bajo criterios normativos. Retoma el punto
exacto donde terminó [[04a-Tailoring-Normativo-Planificacion-Proyecto]]: allí
se aplicó la actividad *a) Define the project* del proceso 6.3.1 y se dejó
explícitamente la actividad *b) Plan project and technical management* para
el Paso 6. Este documento la desarrolla. Sus entradas son la línea base de
requisitos (Issues de los módulos), la EDT de [[04b-Declaracion-Alcance]], el
ciclo de vida incremental de [[03a-Mapa-Procesos-Caracterizacion]] y
[[04c-Modelo-Ciclo-Vida]] y el registro de riesgos del Paso 5.

#### 1.2 Documentos complementarios

| Página / artefacto | Qué contiene | Relación con este documento |
|---|---|---|
| [[04b-Declaracion-Alcance]] | Alcance, EDT y relación EDT → actividad → hito | Entrada: cada paquete de la EDT es una actividad |
| Issues `[RF-XX]` y vista «Registro de Requisitos» | Requisitos funcionales como historias de usuario | Entrada: se miden con FPA y se estiman con Planning Poker |
| [[05a-Intro-Gestion-Riesgos]] e Issues `[RSG-XX]` | Registro de riesgos | Entrada: la reserva de contingencia sale de los riesgos |
| Sección «Estimación de esfuerzos» de esta página | FPA y Planning Poker | Resultado de SP 1.2 y SP 1.4 |
| [[06c-Cronograma-PERT-Ruta-Critica]] | PERT, ruta crítica, hitos y Gantt semanal | Resultado de la tarea b) 1) y b) 2) y de SP 2.1 |
| Milestones H1 a H5, Issues `[ACT-XX]` y vista «Roadmap» | Cronograma en GitHub | Resultado de la tarea b) 1) y b) 2) |
| [[06b-Presupuesto-Curva-S]] | Presupuesto, reservas y curva S | Resultado de la tarea b) 3) y de SP 2.1 |
| [[08a-PMP]] | Plan consolidado | Destino de la tarea b) 7) y de SP 2.7 |

### 2. Uso y adaptación de las normas (*tailoring*)

#### 2.1 ISO/IEC/IEEE 12207:2017 — Proceso 6.3.1 Planificación del proyecto

**Contexto que justifica la adaptación.** El propósito del proceso es, en
palabras de la norma, *«to produce and coordinate effective and workable
plans»* (6.3.1.1). Para VetReminder, un plan «factible» tiene una condición
dura: caber en los seis meses del enunciado con un equipo pequeño y con
dependencias de terceros (Firebase, APIs de clínicas, revisión de las
tiendas). Por eso se aplica completa la actividad b), que convierte la EDT en
cronograma y presupuesto, y se adaptan con profundidad acotada las tareas que
en una organización real tendrían su propio proceso (roles, infraestructura,
adquisiciones). La actividad a) ya se resolvió en 04a y no se repite. La
actividad c) no se aplica.

| Actividad y tarea de 6.3.1.3 (cita textual) | Decisión | Justificación |
|---|---|---|
| **a) «Define the project.»** (tareas 1 a 5) | **No se aplica en este documento** | Se aplicó completa en [[04a-Tailoring-Normativo-Planificacion-Proyecto]] y sus productos (alcance, EDT y ciclo de vida) son la entrada de este paso. Repetirla duplicaría trabajo y abriría la puerta a contradicciones. |
| **b) «Plan project and technical management.»** | **Se aplica** | Es el núcleo del Paso 6. |
| b) 1) *«Define and maintain a project schedule based on management and technical objectives and work estimates.»* — NOTA: *«This includes definition of the duration, relationship, dependencies and sequence of activities, achievement milestones, resources employed, reviews, and reserves for risk management necessary for timely completion of the project.»* | **Se aplica completa** | Cada elemento de la nota tiene su producto en [[06c-Cronograma-PERT-Ruta-Critica]]: duración (PERT), relación y secuencia (predecesoras), dependencias (red CPM), hitos (H1 a H5), recursos (equipo de ejecución) y reservas para riesgos (colchón de 8 días hábiles, del que también sale la espera por la aceptación final). La nota es la que justifica tratar el colchón como reserva de cronograma y no como holgura sobrante. |
| b) 2) *«Define achievement criteria for the life cycle stage decision gates, delivery dates, and major dependencies on external inputs or outputs.»* | **Se aplica** | En un ciclo incremental, cada cierre de incremento es una puerta de decisión: la integración del siguiente (ACT-15 y ACT-20) no empieza sin el acta del anterior. Cada Milestone tiene fecha y criterio: acta de aceptación del cliente y mediciones de los RNF del incremento. Las dependencias externas mayores (APIs de las clínicas para ACT-18 y revisión de las tiendas para ACT-24) quedan identificadas en la red y en el registro de riesgos. |
| b) 3) *«Define the costs and plan a budget.»* | **Se aplica** | Se desarrolla en [[06b-Presupuesto-Curva-S]]: costo de mano de obra por actividad, servicios, licencias, equipos y pólizas, más reservas de contingencia y de gestión. |
| b) 4) *«Define roles, responsibilities, accountabilities, and authorities.»* | **Aplica con profundidad acotada** | Se definen los roles del equipo de ejecución que suponen las duraciones (ver 06c) y quién estima, programa y presupuesta. La matriz completa de responsabilidades del proyecto es parte del PMP (cláusula 4.6 de la ISO 16326). |
| b) 5) *«Define the infrastructure and services required.»* | **Aplica con profundidad acotada** | Solo se identifican los servicios que generan costo o dependencias de cronograma: plan de pago por uso de Firebase, correo transaccional, monitor externo, herramientas de diseño y de pruebas de carga, dispositivos de prueba y las cuentas de Apple y Google, que abre y paga el cliente. No se diseña la infraestructura (eso es arquitectura, ACT-03). |
| b) 6) *«Plan the acquisition of materials and enabling systems and services supplied from outside the project.»* | **Parcial** | Solo se planifica la contratación de servicios y herramientas, con su momento en el cronograma (la mayoría en ACT-04), y la fecha en que el cliente debe tener abiertas las cuentas de las tiendas (antes de ACT-04). El detalle está en el PMP (5.1.3). No hay subcontratistas ni compra de *hardware*. |
| b) 7) *«Generate and communicate a plan for project and technical management and execution, including reviews.»* | **No se aplica en este documento** | El plan consolidado se genera y comunica en el Paso 8 ([[08a-PMP]]). Aquí solo se producen sus insumos. |
| **c) «Activate the project.»** (1) *«Obtain authorization for the project.»* 2) *«Submit requests and obtain commitments for necessary resources to perform the project.»* 3) *«Implement project plans.»*) | **No se aplica** | Supone que el contrato ya está adjudicado y el proyecto arranca. En el escenario de la licitación, el equipo todavía es un proponente; la activación ocurriría el 1 de febrero de 2027 (inicio supuesto en 06c), fuera del alcance de esta entrega. |

**Proceso relacionado no incluido aquí.** El control del cronograma y del
presupuesto durante la ejecución pertenece al proceso **6.3.2 Evaluación y
control del proyecto**, que el equipo seleccionó como proceso crítico ligado a
la ruta crítica en el Paso 7. Para no duplicar el ejercicio, se caracteriza en
su propia página del Paso 7 (ver [[07a-Aplicacion-Normativa]]).

#### 2.2 CMMI — Objetivo y prácticas genéricas

Se persigue el objetivo genérico **«GG 2 Institucionalizar un proceso
administrado»**, igual que en 02a y 04a, porque estimar, programar y
presupuestar debe hacerse con un plan, recursos, responsables y control de
versiones, no de forma improvisada. Las citas de esta sección y de la 2.3 son
del texto en español entregado en el curso, *Una Introducción a CMMI* (*white
paper*, 2006), que resume el CMMI v1.1.

| Práctica genérica (cita textual) | Qué exige | Cómo se cumple en el proyecto |
|---|---|---|
| **«GP 2.2 Planificar el proceso»** | Definir cómo se ejecutará el proceso | El plan de trabajo del Paso 6 está en el tablero del equipo: tailoring → FPA y Planning Poker → PERT y ruta crítica → presupuesto y curva S, con criterio de salida «Milestones creados, issues `[ACT-XX]` en el Roadmap y presupuesto con reservas». |
| **«GP 2.3 Proveer recursos»** | Disponer de los recursos para ejecutarlo | Hoja de cálculo con fórmulas (FPA, PERT, CPM), GitHub Milestones y Projects, la EDT de 04b y una sesión de Planning Poker con los tres integrantes. |
| **«GP 2.4 Asignar responsabilidades»** | Designar responsables | Byron: tailoring, hitos, PERT y ruta crítica. Juan José: FPA, issues `[ACT-XX]`, presupuesto y curva S. David: registro del Planning Poker. Los tres: votos del Planning Poker. |
| **«GP 2.6 Administrar la configuración»** | Controlar versiones y líneas base | Las estimaciones, el cronograma y el presupuesto quedan como línea base en el historial de la wiki y en los Milestones. Todo cambio posterior se hace con un commit que explique el motivo. |
| **«GP 2.7 Identificar e involucrar a los interesados»** | Determinar quiénes intervienen y cómo | Los tres integrantes estiman juntos en el Planning Poker; el cliente hipotético (docente o monitor) valida los supuestos de inicio y plazo. |
| **«GP 2.10 Revisar el estado con la alta gerencia»** | Presentar el estado a un nivel superior | El cronograma y el presupuesto se presentan al docente en las asesorías; en la licitación, el docente cumple el papel del comité evaluador. |

*Prácticas genéricas no seleccionadas:* **GP 2.1** (no hay una organización
con políticas propias que citar), **GP 2.5** (el equipo ya vio FPA, Planning
Poker y PERT en clase), **GP 2.8** (monitorear y controlar el cronograma
durante la ejecución pertenece a 6.3.2 y a CMMI PMC, que se tratan en el
Paso 7) y **GP 2.9** (no hay un tercero independiente que audite la adhesión
al proceso).

#### 2.3 CMMI — Área de proceso Planificación del Proyecto (PP)

En 04a se aplicaron SP 1.4 y SP 2.1 solo de forma preliminar y se dejaron para
este paso. Aquí se aplican completas.

| Objetivo / práctica (cita textual) | Aplicación |
|---|---|
| **SG 1 Establecer estimaciones:** «Se realizan y mantienen estimaciones de las magnitudes del proyecto» | **Aplica** |
| «SP 1.1 Estimar el alcance del proyecto» | **Se reutiliza:** la EDT de 04b (aplicada en 04a) es el alcance que se estima. |
| «SP 1.2 Estimar atributos de las tareas y de los productos del proyecto» | **Aplica completa:** el tamaño del producto se mide en puntos de función (FPA) y en puntos de historia (Planning Poker) sobre los RF. |
| «SP 1.3 Definir el ciclo de vida del proyecto» | **No se aplica aquí:** el ciclo de vida incremental ya está definido (03a, 04c) y se usa como entrada para ordenar las actividades. |
| «SP 1.4 Estimar esfuerzo y costo del proyecto» | **Aplica completa:** los puntos de función y de historia se convierten en horas con una productividad justificada, y las horas en costo con la tarifa de cada rol. |
| **SG 2 Desarrollar el plan de proyecto:** «Se establece y mantiene un plan de proyecto que es empleado para administrar el proyecto» | **Aplica parcialmente** |
| «SP 2.1 Establecer el cronograma y el presupuesto del proyecto» | **Aplica completa:** PERT, ruta crítica, hitos y Gantt (06c); presupuesto, reservas y curva S (06b). |
| «SP 2.2 Identificar los riesgos del proyecto» | **Se usa como entrada:** los riesgos se identifican en el Paso 5; aquí solo se traducen en reserva de contingencia y en colchón de cronograma. |
| «SP 2.3 Planificar la administración de datos del proyecto» | No se aplica. |
| «SP 2.4 Planificar recursos necesarios para el proyecto» | **Aplica:** roles del equipo de ejecución, servicios, herramientas y equipos (tareas b) 4) a b) 6) de la ISO). |
| «SP 2.5 Planificar la adquisición de conocimiento y habilidades» | No se aplica: se supone un equipo con experiencia en React Native y Firebase. |
| «SP 2.6 Planificar la participación de los interesados en el proyecto» | No se aplica en este paso. |
| «SP 2.7 Establecer el plan del proyecto» | Se aplica en el Paso 8 ([[08a-PMP]]). |
| **SG 3 Obtener el compromiso de los interesados acerca del plan de proyecto:** «Los compromisos con el plan están formalmente establecidos y son mantenidos a lo largo del proyecto» | **Aplica solo una práctica** |
| «SP 3.2 Ajustar el plan de proyecto para reflejar recursos estimados vs. disponibles» | **Aplica:** el esfuerzo estimado con FPA y Planning Poker se compara con la capacidad del equipo en los 122 días hábiles disponibles. Si no cabe, se ajusta el plan antes de fijar la línea base. |
| «SP 3.1 Revisar todos los planes que puedan afectar al proyecto» y «SP 3.3 Obtener compromisos respecto al plan» | No se aplican: el compromiso formal se sustituye por GP 2.10 y por la firma del contrato ([[08b-Contrato]]). |

### 3. Narrativa de implementación: cómo se lleva a cabo el proceso

> Entre paréntesis se indica la cláusula que respalda cada decisión. Los
> ejemplos son de VetReminder.

#### 3.1 Un proceso planificado, con recursos y responsables

Con la EDT y el ciclo de vida ya aprobados como línea base en el Paso 4, el
equipo abrió el Paso 6 como un proceso administrado (**GG 2**). Primero dejó
por escrito en el tablero del equipo el orden de trabajo y su criterio de
salida (**GP 2.2**): tailoring, luego tamaño y esfuerzo, luego cronograma y al
final presupuesto, porque cada paso usa el resultado del anterior. Declaró los
recursos: la hoja de cálculo con fórmulas, los Milestones y el Project de
GitHub y una sesión de Planning Poker (**GP 2.3**). Repartió las
responsabilidades: Byron el tailoring, los hitos y la ruta crítica; Juan José
el FPA, los issues de actividades y el presupuesto; David el registro del Poker
(**GP 2.4**). Como el tailoring de 04a ya había resuelto la actividad *a) Define
the project*, el equipo no la repitió y la tomó como entrada.

La tarea **b) 4)** pide además definir *«roles, responsibilities,
accountabilities, and authorities»* de quienes ejecutan. El equipo definió los
seis integrantes que suponen las duraciones (líder, dos desarrolladores
móviles, un *backend*, un diseñador UX/UI y un analista de pruebas) y fijó la
autoridad sobre las reservas: el líder autoriza el colchón y la reserva de
contingencia, y solo el responsable de la consultora autoriza la reserva de
gestión. La matriz completa de responsabilidades quedó para el PMP.

#### 3.2 Medir el tamaño y estimar el esfuerzo con dos técnicas

Las estimaciones se establecen y se mantienen (**SG 1 Establecer
estimaciones**) sobre un alcance fijo. Ese alcance es la EDT de 04b, que el
equipo reutilizó sin cambios (**CMMI SP 1.1 Estimar el alcance del proyecto**):
cada paquete de trabajo es una actividad y cada RF pertenece a un incremento.

Para estimar los atributos del producto (**CMMI SP 1.2**), el equipo eligió dos
técnicas sobre los mismos requisitos. Con el **Análisis de Puntos de Función**,
Juan José clasifica cada RF como entrada, salida o consulta externa y reconoce
los archivos lógicos internos (usuario, mascota, historial, recordatorio,
consulta, cuidador) y los externos (datos de las clínicas por INT-07, que
VetReminder solo lee). Por ejemplo, RF-28 «Enviar recordatorio de chequeo a un
paciente» es una entrada externa que actualiza el archivo de recordatorios, y
RF-30 «Panel de cumplimiento» es una salida externa porque calcula porcentajes.
Con el **Planning Poker**, los tres integrantes votan a la vez cada historia de
usuario con cartas 1, 2, 3, 5, 8, 13 y 21 (**GP 2.7**). Cuando las cartas
difieren mucho, quienes pusieron la más alta y la más baja explican su voto y
se vuelve a votar. Un caso típico es RF-41 «Confirmar un recordatorio
compartido»: parece un botón, pero dos cuidadores pueden confirmar al mismo
tiempo y no puede haber avisos duplicados (RNF-15). Esa diferencia de
percepción es justo la que el Poker hace visible. La sesión está pendiente
(T22); mientras se hace, el esfuerzo de referencia es el del FPA.

Ambos resultados se convierten en horas (**CMMI SP 1.4 Estimar esfuerzo y costo
del proyecto**): los puntos de función con una productividad en horas por punto
de función que es un supuesto del equipo, intermedio para una app móvil nueva
con servicios en la nube; y los puntos de historia con las horas por punto que
los tres acuerdan a partir de una historia de referencia. Ese valor no se
deriva del FPA: si saliera de sus horas, las dos cifras coincidirían siempre y
compararlas en la tabla resumen no diría nada. El costo sale de las horas de
cada rol por su tarifa (sección 3.4).

#### 3.3 Del esfuerzo al cronograma

El cronograma y el presupuesto son las dos piezas con las que el equipo
desarrolla el plan (**SG 2 Desarrollar el plan de proyecto**). Con la EDT y las
estimaciones, Byron construyó el cronograma (**ISO 6.3.1.3 b) 1)** y **CMMI
SP 2.1**). Cada paquete de la EDT se volvió una actividad con
predecesoras y tres estimaciones en días hábiles. Por ejemplo, ACT-08
«Implementación de MOD-04 Recordatorios, push y correo» quedó con O = 11,
M = 15 y P = 22: el pesimista es alto porque las notificaciones se comportan
distinto en Android y en iOS y hay que probarlas en dispositivos reales. Con
PERT, su tiempo esperado es (11 + 4 × 15 + 22) / 6 = 15,5 días. Después se
hizo el pase hacia adelante y hacia atrás de la red: 16 de las 25
actividades quedaron con holgura 0 y forman la ruta crítica, con un total de
114 días hábiles.

La nota de la tarea b) 1) pide incluir las *«reserves for risk management
necessary for timely completion of the project»*. El equipo la aplicó en dos
pasos. Primero, contó los días hábiles reales entre febrero y julio de 2027
descontando los 8 festivos de Colombia, incluida la Semana Santa: quedan 122,
no 130. Segundo, dejó la diferencia de 8 días como colchón de cronograma y
calculó que la probabilidad de terminar a tiempo es del 97 %. Si el cliente usa
los 5 días que el contrato le da para firmar la aceptación final, baja al 93 %
([[06c-Cronograma-PERT-Ruta-Critica]]).

Los riesgos del registro entraron al plan como dato, no se identificaron otra
vez (**CMMI SP 2.2 Identificar los riesgos del proyecto**). Los que amenazan el
plazo, como RSG-11, RSG-12 y RSG-15, justifican el colchón. Los doce que se
mitigan o se aceptan, con su probabilidad y su impacto, dan la reserva de
contingencia de la sección 3.4; los que se evitan o se transfieren no suman.

Para la tarea **b) 2)**, cada rama del nivel 2 de la EDT se volvió un
Milestone (H1 a H5) con fecha y un criterio de logro: el acta de aceptación
del cliente y las mediciones de los RNF de ese incremento. Sin el acta de un
incremento no empieza la integración del siguiente. Allí también se
nombraron las dos dependencias externas mayores: las APIs de las clínicas
(ACT-18) y la revisión de las tiendas (ACT-24), ambas en la ruta crítica y
registradas como riesgos (RSG-11 y RSG-15).

#### 3.4 Del cronograma al presupuesto

Con las actividades y su duración, Juan José calculó el costo (**ISO 6.3.1.3 b)
3)** y **CMMI SP 2.1**): horas de cada rol por actividad multiplicadas por su
tarifa, más los costos que salen de las tareas **b) 5)** y **b) 6)**, como el
plan de pago por uso de Firebase, el correo transaccional, el monitor externo y
las pólizas (**CMMI SP 2.4**). Las cuentas de Apple y de Google Play no suman:
las abre y las paga el cliente a su nombre, pero su fecha sí está en el plan
porque sin ellas no avanza ACT-04. La reserva de contingencia se calculó con
los riesgos del registro (probabilidad por impacto en dinero) y la reserva de
gestión como un porcentaje para lo imprevisto. El costo acumulado semana a
semana, siguiendo el cronograma, forma la curva S de
[[06b-Presupuesto-Curva-S]].

#### 3.5 Ajustar el plan a la capacidad real

Un compromiso solo sirve si se puede cumplir (**SG 3 Obtener el compromiso de
los interesados acerca del plan de proyecto**). Por eso, antes de fijar la
línea base, el equipo comparó lo estimado con lo disponible (**CMMI SP 3.2**).
La primera versión de la red daba 118 días hábiles en la ruta crítica: con solo
122 días reales, la probabilidad de cumplir era de apenas el 81 %. En vez de
prometer una fecha frágil, el equipo revisó las cuatro actividades críticas con
estimaciones más altas. Bajó un día el más probable del refinamiento de
requisitos (ACT-02) y del diseño del incremento 3 (ACT-17), porque el
inventario de los sistemas de las clínicas se hace desde ACT-02 y no hay que
repetirlo. Acotó el motor de recordatorios (ACT-08) usando directamente
Firebase Cloud Messaging para Android e iOS, con envío por lotes (RNF-13), en
lugar de construir un servicio de mensajería propio. Y acotó el conector con
las clínicas (ACT-18) al limitar contractualmente la integración a las APIs
documentadas al inicio del incremento 3 (RSG-11). La red quedó en 114 días y la
probabilidad subió al 97 %. La tabla de 06c es la que resultó de este ajuste.

#### 3.6 Línea base y revisión

Con el cronograma y el presupuesto completos, el equipo los fijó como línea
base (**GP 2.6**): la tabla de 06c, los Milestones con sus fechas y la hoja de
cálculo adjunta. Cualquier cambio posterior se hace con un commit que diga qué
cambió y por qué. Por último, el cronograma y la estimación se presentan al
docente en la asesoría (**GP 2.10**) y lo que salga de esa revisión se
incorpora al plan con su commit. El plan consolidado
y su comunicación formal (**ISO 6.3.1.3 b) 7)** y **CMMI SP 2.7**) quedan para
el PMP del Paso 8.

### 4. Limitaciones y adaptaciones de la norma al contexto académico

- **No hay datos históricos.** CMMI PP espera que las estimaciones se apoyen
  en datos de proyectos anteriores de la organización. El equipo no los
  tiene, así que la productividad del FPA (8 h/PF) y las horas por punto del
  Poker son supuestos. Por eso se usan dos técnicas y se comparan: la
  diferencia entre ambas es la medida de incertidumbre que reemplaza a los
  datos históricos. Hasta que se haga la sesión de Planning Poker, esa medida
  es la sensibilidad del FPA: con 12 h/PF, unas 3.000 horas.
- **El equipo que estima no es el que ejecuta.** Los tres integrantes del curso
  estiman el trabajo de un equipo hipotético de seis personas. Las duraciones
  suponen ese equipo; si el cliente pidiera otro, habría que volver a
  calcular la red (SP 3.2).
- **La 12207 separa planificar de controlar.** Este documento solo planifica.
  Sin el proceso 6.3.2, el cronograma sería una foto: por eso se caracteriza
  en el Paso 7, ligado a la ruta crítica.
- **PERT supone actividades independientes** y que la ruta crítica no cambia.
  Con holguras de 2 a 4 días en ACT-05, ACT-07, ACT-12, ACT-14 y ACT-19, un
  retraso moderado en esas actividades puede crear una segunda ruta crítica.
  El seguimiento semanal (RSG-12) vigila también estas actividades.

---

## Estimación de esfuerzos (FPA + Planning Poker)

### Resumen de resultados

| Técnica | Resultado | Observaciones |
|---|---|---|
| FPA | **252 PF ajustados** (223 sin ajustar × VAF 1,13) → **2.016 horas** con 8 h/PF | 42 RF medidos en 45 funciones transaccionales (32 EI, 6 EO, 7 EQ) y 7 archivos lógicos (6 ILF y 1 EIF). RF-05 no suma porque es control de acceso dentro de otras funciones. Por incremento: 1 → 814 h, 2 → 859 h, 3 → 344 h. |
| Planning Poker | **237 puntos de historia** → **1.659 horas** con 7 h/punto | 42 RF votados por los tres integrantes con cartas 1, 2, 3, 5, 8, 13 y 21. Nueve historias necesitaron segunda ronda. Por incremento: 1 → 630 h, 2 → 847 h, 3 → 182 h. Las horas por punto salen de la historia de referencia RF-24, no del FPA. |

**Detalle del FPA:** [fpa-vetreminder.xlsx](archivos/fpa-vetreminder.xlsx)

La hoja tiene cinco pestañas: *Resumen*, *Transacciones* (cada RF con su
función elemental, tipo, FTR, DET, complejidad y justificación), *Archivos*
(ILF y EIF con sus RET y DET), *CGS* (las 14 características generales con
su grado y justificación) y *Parámetros* (pesos de IFPUG y supuestos). La
complejidad y los puntos se calculan con fórmulas a partir de los FTR, DET y
RET, así que cambiar un conteo actualiza todo el resultado.

**Detalle del Planning Poker:** [planning-poker-vetreminder.xlsx](archivos/planning-poker-vetreminder.xlsx)

La hoja tiene cuatro pestañas: *Resumen*, *Parámetros* (participantes, escala,
historias de referencia y derivación de las horas por punto), *Votos* (los 42 RF
con los votos de cada ronda, el valor acordado y los supuestos registrados) y
*Comparación* (FPA frente a Planning Poker por incremento y por módulo). El
valor acordado de cada historia es una celda editable y las horas y los totales
son fórmulas, así que cambiar un voto actualiza todo el resultado.

**Lectura del resultado.**

- **Productividad.** Las 8 h/PF son un supuesto, porque el equipo no tiene
  datos históricos (sección 4). Es el dato que más mueve el resultado: con
  12 h/PF el esfuerzo sube a unas 3.000 horas.
- **Tamaño por incremento.** El incremento 2 es el más grande (portal
  veterinario, historial y consultas), lo que coincide con la ruta crítica de
  [[06c-Cronograma-PERT-Ruta-Critica]].
- **Capacidad.** Las 2.016 horas equivalen al 41 % de la capacidad del equipo
  de ejecución (5 FTE × 122 días hábiles × 8 h = 4.880 h). La diferencia
  cubre lo que el FPA no mide: gestión, requisitos, pruebas de sistema,
  publicación, capacitación y un margen frente a la incertidumbre (CMMI SP 3.2).
  Al sumar todo eso, el presupuesto asigna 4.015 horas, el 82 % de la capacidad
  ([[06b-Presupuesto-Curva-S]], sección 2).

---

> El cronograma (hitos, actividades, PERT, ruta crítica) se gestiona en
> el Project del equipo, vista "Roadmap", y su hoja de trabajo está en
> [[06c-Cronograma-PERT-Ruta-Critica]]. El presupuesto y la curva S
> se documentan en [[06b-Presupuesto-Curva-S]].
