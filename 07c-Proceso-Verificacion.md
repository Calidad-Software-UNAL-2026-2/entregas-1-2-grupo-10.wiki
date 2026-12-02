# Paso 7c — Caracterización del proceso 6.4.9 Verificación

## 1. Identificación del proceso

- **Nombre del proceso:** 6.4.9 Verificación (ISO/IEC/IEEE 12207:2017) · CMMI VER
- **Relacionado con (de la tabla de selección de 07a):** Calidad (también riesgos y ruta crítica)
- **Justificación de la selección:** Es el único punto donde se comprueba que los 17 RNF alcanzan su umbral antes de liberar cada incremento. Si falla, los defectos de rendimiento, seguridad o usabilidad llegan a los usuarios y a la aceptación del cliente. Está en 24 elementos de las tres tablas de [[07a-Aplicacion-Normativa]].
- **Lidera el tailoring:** @JemPak (Juan José)

## 2. Caracterización según ISO/IEC/IEEE 12207:2017

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

**Contexto que justifica la adaptación.** El propósito del proceso es, en
palabras de la norma, *«to provide objective evidence that a system or system
element fulfils its specified requirements and characteristics»* (6.4.9.1).
En VetReminder esa evidencia es la que demuestra que los 17 RNF alcanzan su
umbral antes de cerrar cada incremento (ACT-09, ACT-15 y ACT-20, las tres en
la ruta crítica). Por eso se aplican las tres actividades de 6.4.9.3. Se
adaptan con profundidad acotada las tareas que suponen una organización con
laboratorio propio o con un cliente que firma cada verificación, porque el
proyecto usa servicios en la nube y el cliente acepta el producto en la
validación (6.4.11).

| Actividad / tarea de la norma | Decisión | Justificación |
|---|---|---|
| **a) «Prepare for verification.»** | **Se aplica** | Sin estrategia ni criterios no hay forma objetiva de decir que un RNF se cumplió. |
| a) 1) *«Define the verification strategy, which includes the following:»* i) *«Identify the verification scope, including the software system, element, or artifact, the properties to be verified, and the expected results.»* | **Se aplica completa** | El alcance son los 42 RF (criterios Dado/Cuando/Entonces) y los 17 RNF (métrica y umbral). El resultado esperado de cada uno ya está escrito en su issue. |
| a) 1) ii) *«Identify the constraints that potentially limit the feasibility of verification actions.»* | **Se aplica** | Restricciones reales: las notificaciones push solo se prueban de verdad en dispositivos Android e iOS; las APIs de las clínicas pueden no tener entorno de pruebas (RSG-11); y las tres verificaciones están en la ruta crítica, así que el tiempo es limitado. |
| a) 1) iii) *«Identify verification priorities.»* | **Se aplica** | No se puede probar todo con la misma profundidad. Primero van los RNF que sostienen la promesa del producto y están en actividades críticas: envío y entrega de recordatorios (RNF-07, RNF-08), disponibilidad (RNF-10) y seguridad de los datos (RNF-01, RNF-06, RNF-17). |
| a) 2) *«Identify constraints from the verification strategy to be incorporated in the system/software requirements, architecture, or design.»* | **Aplica con profundidad acotada** | Solo se pide a la arquitectura (ACT-03) lo indispensable para poder medir: registro de la hora de despacho de cada recordatorio, monitoreo de fallos (INT-08) y un entorno de pruebas separado de producción. |
| a) 3) *«Define the purpose, conditions and conformance criteria for each verification action.»* | **Se aplica completa** | El criterio de conformidad de cada acción es el umbral del RNF o el criterio de aceptación del RF; las condiciones son las que fija la métrica (por ejemplo, 4G y 10 mascotas en RNF-03, o 1.000 recordatorios a la misma hora en RNF-07). |
| a) 4) *«Select appropriate verification methods or techniques and associated criteria for verification actions, such as inspection, analysis, demonstration, or testing.»* | **Se aplica** | Inspección: revisión entre pares de cada pull request y de los documentos. Pruebas: unitarias, de integración, de carga y de seguridad. Demostración: notificaciones push en dispositivos reales. Análisis: disponibilidad calculada con los registros del monitor externo, no con el acuerdo de servicio de Firebase (ver [[08b-Contrato]], cláusula tercera). |
| a) 5) *«Identify and plan for the necessary enabling systems or services needed to support verification.»* | **Se aplica** | Emuladores y entorno de pruebas de Firebase, dispositivos Android e iOS, herramienta de pruebas de carga, monitor externo de disponibilidad y Crashlytics. |
| a) 6) *«Obtain or acquire access to the enabling systems or services to be used to support verification.»* | **Aplica con profundidad acotada** | No se compran laboratorios: se usan servicios en la nube y dispositivos del equipo. Su costo entra en [[06b-Presupuesto-Curva-S]] y el acceso se configura en ACT-04. |
| **b) «Perform verification.»** | **Se aplica** | Es el núcleo del proceso. |
| b) 1) *«Define the verification procedures, each supporting one or a set of verification actions.»* | **Se aplica** | Un procedimiento por RNF y uno por módulo para los RF, versionados en el repositorio como scripts de prueba o listas de pasos. |
| b) 2) *«Perform the verification procedures.»* | **Se aplica completa** | Se ejecutan al cierre de cada incremento, en ACT-09, ACT-15 y ACT-20. |
| **c) «Manage results of verification.»** | **Se aplica** | Sin gestionar los resultados, un defecto encontrado puede quedar sin corregir. |
| c) 1) *«Review verification results and anomalies encountered and identify follow-up actions.»* | **Se aplica** | Cada resultado se compara con el umbral. Si falla, se define la acción: corregir y volver a verificar, o tramitar un cambio del requisito. |
| c) 2) *«Record incidents and problems during verification and track their resolution.»* | **Se aplica completa** | Cada anomalía se registra como issue de GitHub enlazado al RNF o RF que incumple y se sigue hasta cerrarlo. |
| c) 3) *«Obtain stakeholder agreement that the software system or element meets the specified requirements.»* | **Parcial** | Dentro de la verificación, el acuerdo lo da el líder del proyecto con el informe de verificación del incremento. El acuerdo del cliente se obtiene en la validación (6.4.11) y en la aceptación del contrato, para no duplicar la firma. |
| c) 4) *«Maintain traceability of the verified software system elements.»* | **Se aplica completa** | Trazabilidad bidireccional entre el issue del requisito, el procedimiento de prueba y el resultado, usando los ID (RF-XX, RNF-XX) en los commits y en el informe. |
| c) 5) *«Provide key artifacts and information items that have been selected for baselines.»* | **Se aplica** | La estrategia, los procedimientos y el informe de verificación de cada incremento entran en la línea base del incremento mediante el proceso 6.3.5 Gestión de la configuración. |

## 3. Caracterización según CMMI

> **Es obligatorio citar textualmente cada cláusula seleccionada.**

Las citas son del texto en español entregado en el curso, *Una Introducción a
CMMI* (*white paper*, 2006), que resume el CMMI v1.1. Es la misma fuente de
[[06a-Intro-Estimacion]] y [[07e-Proceso-Evaluacion-Control]].

### 3.1 Objetivo y prácticas genéricas

Se persigue **«GG 2 Institucionalizar un proceso administrado»**, igual que en
los demás ejercicios del equipo, porque la verificación tiene que repetirse
igual en los tres incrementos y no depender de quién pruebe.

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| «GP 2.2 Planificar el proceso» | **Aplica** | La estrategia de verificación (tarea a) 1) de la ISO) es el plan del proceso: qué se verifica, cómo, con qué prioridad y cuándo (ACT-09, ACT-15, ACT-20). |
| «GP 2.3 Proveer Recursos» | **Aplica** | Dispositivos, entorno de pruebas de Firebase, herramientas de carga y monitoreo, y el analista de pruebas del equipo de ejecución. |
| «GP 2.4 Asignar responsabilidades» | **Aplica** | El analista de pruebas diseña y ejecuta los procedimientos; cada desarrollador corrige los defectos de su módulo; el líder del proyecto aprueba el informe. |
| «GP 2.6 Administrar la configuración» | **Aplica** | Procedimientos, scripts e informes versionados en el repositorio y en la línea base de cada incremento. |
| «GP 2.7 Identificar e involucrar a los interesados» | **Aplica** | Los veterinarios de las clínicas piloto participan en la demostración del portal; el cliente recibe el informe de verificación antes de la validación. |
| «GP 2.8 Monitorear y controlar los procesos» | **Aplica** | Se sigue cuántos procedimientos se ejecutaron, cuántos pasaron y cuántos defectos siguen abiertos al cierre de cada incremento. |
| «GP 2.9 Evaluar adhesión objetivamente» | **Aplica** | La realiza el proceso 6.3.8 Aseguramiento de la calidad ([[07d-Proceso-Aseguramiento-Calidad]]), que revisa que la verificación se haga según la estrategia. |

*Prácticas genéricas no seleccionadas:* **GP 2.1** (no hay una organización
con políticas propias que citar), **GP 2.5** (se supone un analista de pruebas
con experiencia en aplicaciones móviles) y **GP 2.10** (el estado se reporta en
la evaluación y control del proyecto, [[07e-Proceso-Evaluacion-Control]]).

### 3.2 Área de proceso Verificación (VER; «VE» en el texto del curso)

Propósito: «garantizar que los artefactos seleccionados cumplan con los requerimientos asignados».

| Área de proceso / objetivo / práctica | Decisión | Justificación |
|---|---|---|
| **SG 1 Preparar la Verificación:** «Se prepara la verificación de los artefactos.» | **Aplica** | Corresponde a la actividad a) de la ISO. |
| «SP 1.1 Seleccionar Artefactos para su Verificación» | **Aplica completa** | Se seleccionan el código de cada módulo, la arquitectura y los 59 requisitos, con la prioridad de la tarea a) 1) iii). |
| «SP 1.2 Establecer el Ambiente de Verificación» | **Aplica** | Entorno de pruebas de Firebase separado de producción, dispositivos y herramientas (tareas a) 5) y a) 6) de la ISO). |
| «SP 1.3 Establecer Procedimientos y Criterios de Verificación» | **Aplica completa** | Los criterios son las métricas y umbrales de los RNF y los criterios de aceptación de los RF (tareas a) 3) y b) 1)). |
| **SG 2 Realizar Revisiones de Pares:** «Se realizan revisiones de pares sobre artefactos seleccionados.» | **Aplica** | Es el método de inspección elegido en la tarea a) 4). |
| «SP 2.1 Preparar la Revisión de Pares» | **Aplica** | Cada pull request tiene al menos un revisor distinto del autor y una lista de chequeo (seguridad, accesibilidad, pruebas incluidas). |
| «SP 2.2 Conducir la Revisión de Pares» | **Aplica** | Ningún cambio entra a la rama principal sin revisión aprobada. |
| «SP 2.3 Analizar Datos de la Revisión de Pares» | **Parcial** | Solo se cuenta cuántos defectos se encuentran en revisión por módulo, para decidir dónde probar más. No se hace análisis estadístico. |
| **SG 3 Verificar Artefactos Seleccionados:** «Artefactos seleccionados son verificados versus los requerimientos especificados.» | **Aplica** | Corresponde a las actividades b) y c) de la ISO. |
| «SP 3.1 Realizar la Verificación» | **Aplica completa** | Ejecución de los procedimientos en ACT-09, ACT-15 y ACT-20 (tarea b) 2)). |
| «SP 3.2 Analizar los resultados de la Verificación e Identificar Acciones Correctivas» | **Aplica completa** | Comparación con los umbrales, registro de anomalías como issues y acciones de seguimiento (tareas c) 1) y c) 2)). |

## 4. Narrativa de implementación consolidada

Una vez caracterizado el proceso, redacte aquí una única narrativa que **integre absolutamente todas las cláusulas normativas seleccionadas** (ISO y CMMI, de todos los procesos), a modo de historia con un ejemplo práctico de implementación — de la misma forma en que se hizo en [[02a-Tailoring-Normativo-Requisitos]] y en [[04a-Tailoring-Normativo-Planificacion-Proyecto]].

**Un proceso planificado y con responsables.** Antes de escribir la primera
línea de código, el líder del proyecto decidió que la verificación de
VetReminder no dependería de quién estuviera probando, sino de un proceso
administrado (**GG 2**). El analista de pruebas escribió la estrategia de
verificación, que funciona como el plan del proceso (**GP 2.2**, **ISO a) 1)**).
En ella definió el alcance: los 42 RF con sus criterios Dado/Cuando/Entonces y
los 17 RNF con su métrica y umbral, cada uno con su resultado esperado ya
escrito en el issue (**a) 1) i)**, **SP 1.1 Seleccionar Artefactos para su Verificación**). Anotó las restricciones: las notificaciones push solo se
pueden probar de verdad en teléfonos reales, algunas clínicas no tienen
entorno de pruebas para su API (RSG-11) y las tres verificaciones caen en la
ruta crítica, así que no hay tiempo de sobra (**a) 1) ii)**). Con eso fijó las
prioridades: primero los recordatorios (RNF-07 y RNF-08), la disponibilidad
(RNF-10) y la protección de los datos (RNF-01, RNF-06 y RNF-17)
(**a) 1) iii)**). El líder repartió las responsabilidades: el analista diseña y
ejecuta las pruebas, cada desarrollador corrige los defectos de su módulo y el
líder aprueba el informe (**GP 2.4**).

**Preparar el terreno.** Todo lo que sigue, hasta tener el entorno listo, es
la preparación de la verificación (**SG 1 Preparar la Verificación**). Para poder medir el tiempo de envío de los
recordatorios, el analista le pidió a la arquitectura (ACT-03) que cada
recordatorio guardara la hora en que se despacha a FCM, APNs o al correo, y
que existiera un entorno de pruebas separado de producción (**a) 2)**). Para
cada acción de verificación escribió su propósito, sus condiciones y su
criterio de conformidad, tomados de la métrica del RNF (**a) 3)**,
**SP 1.3 Establecer Procedimientos y Criterios de Verificación**).
Eligió el método según lo que se verifica: revisión entre pares para el
código, pruebas automáticas y de carga para el rendimiento, demostración en
dispositivos para las notificaciones y análisis de los registros del monitor
externo para la disponibilidad (**a) 4)**). Luego identificó y consiguió lo
necesario: el entorno de pruebas de Firebase, dos teléfonos Android y dos
iPhone, una herramienta de carga y el monitor externo de disponibilidad, cuyo
costo quedó en el presupuesto (**a) 5)**, **a) 6)**, **SP 1.2 Establecer el Ambiente de Verificación**, **GP 2.3 Proveer Recursos**).

**Revisiones entre pares todos los días.** Desde el incremento 1, ningún
cambio entra a la rama principal sin que otro desarrollador lo revise con una
lista de chequeo que incluye seguridad, accesibilidad y pruebas
(**SG 2 Realizar Revisiones de Pares**, **SP 2.1**, **SP 2.2**). Al cierre de
cada incremento, el analista cuenta cuántos defectos se encontraron en
revisión por módulo; si un módulo acumula más que los otros, recibe más pruebas
en la verificación (**SP 2.3**, de forma parcial).

**El ejemplo: verificar los recordatorios en el incremento 1.** En ACT-09, el
analista ejecuta el procedimiento de RNF-07, que está versionado en el
repositorio como un script (**b) 1)**, **GP 2.6 Administrar la configuración**).
El script programa 1.000 recordatorios a las 8:00 a. m. en el entorno de
pruebas y mide el tiempo entre la hora programada y el despacho a cada canal
(**b) 2)**, **SG 3**, **SP 3.1 Realizar la Verificación**). El resultado: el 95 %
de los recordatorios sale en 3,4 segundos, por encima del umbral de 2 segundos.
El analista compara el resultado con el criterio, concluye que RNF-07 no se
cumple y propone la acción: procesar los envíos en lotes paralelos y volver a
verificar (**c) 1)**, **SP 3.2 Analizar los resultados de la Verificación e Identificar Acciones Correctivas**).
Registra la anomalía como un issue enlazado a RNF-07 y a ACT-09, con las
condiciones exactas para reproducirla, y el desarrollador backend la corrige
en dos días, que salen del colchón de cronograma (**c) 2)**). La segunda
ejecución da 1,6 segundos y el issue se cierra. En el informe, cada requisito
queda enlazado con su procedimiento y su resultado, y lo mismo se ve desde el
issue del requisito (**c) 4)**).

**Cerrar el incremento.** El líder del proyecto revisa el informe de
verificación y declara que el incremento cumple sus requisitos; el acuerdo
del cliente se obtiene después, en la validación con usuarios reales
(**c) 3)**, de forma parcial). Antes, el cliente y los veterinarios de las
clínicas piloto recibieron el informe y vieron la demostración de las
notificaciones en los teléfonos (**GP 2.7**). La estrategia, los procedimientos
y el informe entran en la línea base del incremento 1 a través de la gestión de
la configuración (**c) 5)**). Durante todo el incremento, el líder siguió en el
tablero cuántos procedimientos se ejecutaron, cuántos pasaron y cuántos
defectos seguían abiertos (**GP 2.8 Monitorear y controlar los procesos**), y el
aseguramiento de la calidad revisó que la verificación se hubiera hecho según
la estrategia (**GP 2.9 Evaluar adhesión objetivamente**, ver
[[07d-Proceso-Aseguramiento-Calidad]]). El mismo ciclo se repite en ACT-15 y en
ACT-20.
