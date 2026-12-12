# Entrega 2 · Paso 4a — Ciclo PDCA

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 4 se documenta en esta página.
>
> Se simula **un (1) ciclo PDCA** sobre uno de los procesos críticos del Paso 3, elegido por el equipo, y se documenta directamente en esta página. El resultado del ciclo queda a criterio del equipo: un ciclo que no alcanza la meta también es válido.
>
> Disparo y Planificar: @ByronArenilla. Hacer, Verificar y Actuar: @JemPak. Revisa: @JemPak (Planificar) y @ByronArenilla (Hacer, Verificar y Actuar).

---

## 0. Disparo

- **Proceso crítico elegido y por qué:** 6.3.2 Evaluación y control del proyecto ([[E2-03d-KPI-Evaluacion-Control]]). Es el proceso que protege la fecha contractual, y sus KPI se pueden simular con los datos que ya existen en [[06c-Cronograma-PERT-Ruta-Critica]] (TE, σ, holguras y colchón), sin inventar cifras que no tengan respaldo en la Entrega 1. Además, en la ruta crítica una desviación se traslada entera a la fecha de fin, así que es donde una mejora del proceso se nota más.
- **Momento del cronograma en que ocurre:** semana 14 (viernes 7 de mayo de 2027), en la reunión semanal de seguimiento, durante [ACT-13 #90](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/90) Implementación de MOD-05 Portal veterinario (ruta crítica, 22/04 – 11/05, TE = 12,5 días, σ = 1,5). En paralelo corrieron ACT-12 Historial médico (#89, holgura 3,17) y ACT-14 Consultas rápidas (#91, holgura 4,17), que no son críticas y terminaron el martes 4 y el miércoles 5 de mayo.
- **KPI que cruzó su umbral de alerta:** KPI-2 · Índice de consumo del colchón.
- **Qué pasó:** el colchón ya había perdido 2 días en ACT-09, por la corrección de RNF-07 que narra [[07e-Proceso-Evaluacion-Control]]. En la semana 13, ACT-13 llevaba 6 de sus 12,5 días y solo 2 de sus 6 RF (RF-26, RF-27, RF-28, RF-29, RF-30 y RF-32; RF-31 pasó al incremento 3) estaban integrados con pruebas aprobadas. Durante la semana 14, al cerrar sus últimas tareas, ACT-12 cambió la estructura de los registros del historial y las reglas de acceso del veterinario: RF-27 («Ver pacientes vinculados y su estado de cuidados»), que ya estaba integrado, dejó de funcionar y se reabrió, y la pantalla del panel de cumplimiento (RF-30) tuvo que rehacerse. Al cerrar la semana seguían 2 de 6 RF ganados, y el equipo proyectó que ACT-13 terminaría 3 días después de su EF.
- **Valor observado del KPI (línea base del ciclo):** **1,20**.

  | Semana | Retraso proyectado de la ruta crítica | C = colchón consumido | R = avance de la ruta crítica | KPI-2 = C / R |
  |---|---|---|---|---|
  | S11 (cierre de ACT-09) | 2 días | 2 / 8 = 25,0 % | 50,16 / 114 = 44,0 % | 0,57 |
  | S13 (30 de abril) | 2 + 2,5 = 4,5 días | 56,3 % | (55,33 + 12,5 × 2/6) / 114 = 52,2 % | **1,08** |
  | S14 (7 de mayo) | 2 + 3 = 5 días | 62,5 % | (55,33 + 12,5 × 2/6) / 114 = 52,2 % | **1,20** |

- **Umbral de alerta del KPI:** > 1,0 (meta ≤ 0,8).
- **Por qué es una señal real de desviación y no una variación normal:**
  1. **Está fuera de la variación que el propio plan considera normal.** PERT le asigna a ACT-13 σ = 1,5 días. Un retraso de 3 días es TE + 2σ, y la probabilidad de que la actividad dure eso o más por pura variación es de cerca del 2,3 %.
  2. **Se repite y empeora.** Son dos lecturas semanales seguidas por encima del umbral, y la segunda es mayor que la primera (1,08 → 1,20). En la semana 14 el avance de la ruta crítica no se movió, pero el retraso proyectado sí.
  3. **Tiene una causa asignable.** El retraso no es un día lento repartido entre muchas tareas: hay un RF reabierto y una pantalla rehecha por un cambio concreto de ACT-12.
  4. **El efecto ya toca la regla del PMP.** Quedan 3 días de colchón, justo en el límite de la zona roja de la sección 6.3 de [[08a-PMP]] («quedan menos de 3 días de colchón»), y antes de llegar a ACT-18, ACT-24 y ACT-25, que dependen de terceros.

  **El KPI-1 no lo mostró.** El SPI de la semana 14 fue 0,96, en zona verde, porque ACT-12 y ACT-14, que no son críticas, terminaron en su fecha y sumaron todo su valor ganado, lo que diluyó en el total del proyecto lo que ACT-13 no ganaba. Es justo el caso que describe [[E2-03d-KPI-Evaluacion-Control]] en «Cómo se leen juntos»: por eso el disparo se hizo con el KPI-2.

## 1. Planificar

### 1.1 Diagrama de Ishikawa

![Ishikawa del ciclo PDCA sobre ACT-13](images/ishikawa-pdca-act13.png)

_Fuente editable: `images/ishikawa-pdca-act13.svg`._

| Categoría | Causa | Explicación |
|---|---|---|
| Personas | Un solo desarrollador domina las reglas de seguridad de Firestore | Las reglas de acceso del historial las escribe el desarrollador backend; cuando cambiaron, nadie más pudo ajustar las del portal ese mismo día. Es la forma concreta que toma RSG-13 (#51) en el incremento 2. |
| Personas | El responsable de ACT-12 no sabía que ACT-13 ya usaba su modelo de datos | Cambió la estructura de los registros pensando solo en su módulo. No hubo mala fe ni descuido individual: nadie le había dicho quién consumía esos datos. |
| Personas | El diseñador UX está a medio tiempo y valida tarde con los veterinarios | Los prototipos del panel de cumplimiento se validaron con la clínica piloto cuando la pantalla ya estaba programada; parte del retrabajo de RF-30 vino de ahí. |
| Proceso | **ACT-11 no dejó un contrato de datos entre los módulos que se implementan en paralelo** | El diseño detallado del incremento 2 definió cada módulo por separado. Nada fijó qué colecciones, campos y reglas comparten MOD-03 y MOD-05, que se programan al mismo tiempo y se juntan recién en ACT-15. |
| Proceso | **Los cambios al modelo de datos no pasan por ningún control de cambios interno** | El control de cambios de [[08b-Contrato]] y del PMP 6.2 es para cambios del cliente. Un cambio técnico entre dos actividades del mismo incremento no tiene punto de control. |
| Proceso | La revisión por pares se hace solo dentro de cada módulo | El *pull request* que cambió el modelo del historial lo revisó otro desarrollador de ACT-12, no alguien de ACT-13. |
| Herramientas | La vista «Roadmap» no muestra dependencias de datos | Muestra que ACT-12 y ACT-13 corren en paralelo, pero no que una consume lo que la otra produce. |
| Herramientas | El emulador de Firebase no tiene datos semilla del historial | Las pruebas del portal corrían contra datos creados a mano con la estructura vieja; el cambio no se detectó hasta probar en el entorno integrado. |
| Herramientas | Las pruebas del portal no corren en los *pull requests* de ACT-12 | La integración continua de ACT-04 ejecuta las pruebas del módulo que cambia, no las de los módulos que dependen de él. |
| Medición | **El avance solo se mide los viernes** | Entre el cambio de ACT-12 (martes) y la reunión del viernes pasaron tres días de trabajo sobre una base rota. El proceso de 07e es semanal para todas las actividades, sin importar su duración ni si son críticas. |
| Medición | El criterio de RF «integrado» es binario | Un RF reabierto resta todo lo ganado. Es correcto como regla de valor ganado, pero hace que el avance caiga de golpe y no se vea venir. |
| Entorno | Festivo del lunes 10 de mayo | La semana 15 tiene 4 días hábiles: ya estaba en el cronograma, pero reduce el margen para recuperar en la misma semana. |
| Entorno | La clínica piloto pidió incluir su propio identificador de paciente | Petición razonable que llegó durante ACT-13 y que también toca el modelo de datos compartido. |
| Requisitos | Los permisos del veterinario sobre el historial se precisaron tarde | RF-13 a RF-15 y RNF-06 (#70) se ajustaron para que el veterinario vinculado también registre y consulte; ese ajuste fue el que obligó a cambiar las reglas de acceso en ACT-12. |
| Requisitos | RF-27 depende de MOD-03, que se construye en el mismo incremento | El portal muestra el estado de cuidados de cada paciente, que sale del historial: la dependencia estaba en los requisitos, pero no en el plan de diseño. |

### 1.2 Cinco porqués

Causas seleccionadas del Ishikawa: **ACT-11 sin contrato de datos entre módulos**, **cambios al modelo sin control de cambios** y **avance medido solo los viernes** (marcadas con ● en el diagrama).

| # | ¿Por qué? | Respuesta |
|---|---|---|
| 1 | ¿Por qué el colchón se consume más rápido que el avance de la ruta crítica? | Porque ACT-13, que es crítica, proyecta 3 días de retraso sobre los 2 que ya se gastaron en ACT-09. |
| 2 | ¿Por qué ACT-13 se retrasó 3 días? | Porque en la semana 14 hubo que reabrir RF-27 y rehacer la pantalla de RF-30, en lugar de avanzar con RF-29 y RF-32. |
| 3 | ¿Por qué hubo que reabrir y rehacer? | Porque ACT-12, que corre en paralelo, cambió la estructura de los registros del historial y las reglas de acceso del veterinario después de que el portal ya las usaba. |
| 4 | ¿Por qué ACT-12 pudo cambiarlas sin que ACT-13 se enterara a tiempo? | Porque el diseño detallado del incremento 2 (ACT-11) no dejó un contrato de datos entre los dos módulos, el cambio no pasó por ningún punto de control y el seguimiento del líder no lo vio hasta la reunión del viernes, tres días después. |
| 5 | ¿Por qué ni el diseño detallado ni el seguimiento lo previenen? | Porque tanto la lista de chequeo del diseño detallado como el proceso de evaluación y control de [[07e-Proceso-Evaluacion-Control]] miran **cada actividad por separado y una vez por semana**. Ninguno controla las interfaces entre actividades paralelas que convergen en la misma integración, y la ruta crítica tiene tres de esas convergencias (ACT-09, ACT-15 y ACT-20). |

La respuesta 5 es una causa que el equipo controla: está en cómo el propio equipo definió su diseño detallado y su seguimiento.

### 1.3 Hipótesis de causa raíz

**El proceso planifica y controla las actividades una por una, y no las interfaces de datos entre actividades que se ejecutan en paralelo.** Se agrupan dos causas del Ishikawa porque se refuerzan:

- **Prevención:** sin un contrato de datos acordado en el diseño detallado, cualquier cambio en un módulo rompe al otro sin aviso.
- **Detección:** con un corte de avance solo semanal, el retraso que causa ese cambio se ve cuando ya pasaron varios días.

Si la hipótesis es correcta, al fijar el contrato de datos y medir a mitad de semana debería desaparecer el retrabajo por cambios cruzados en ACT-13 y el KPI-2 debería volver por debajo de la meta al cerrar la actividad. Las demás causas (un solo experto en reglas, prototipos validados tarde) son reales, pero no explican por qué el retraso se concentró en la semana 14: ya existían en la semana 12, cuando el KPI estaba en verde.

### 1.4 Plan de acción

| Acción | Responsable | Plazo |
|---|---|---|
| A1. Reasignar a ACT-13, durante 3 días hábiles, al desarrollador móvil que terminó ACT-14 y estaba preparando ACT-15, que no puede empezar hasta que ACT-13 termine. Es la contingencia de *crashing* de RSG-12 (#50) y no le quita holgura a ninguna actividad; se registra como acción correctiva enlazada a ACT-13. | Líder del proyecto | Martes 11 a jueves 13 de mayo de 2027 |
| A2. Escribir el contrato de datos del historial (colecciones, campos, reglas de acceso por rol, incluido el identificador de paciente de la clínica) y versionarlo en el repositorio. Desde ese momento, un cambio a ese contrato solo entra por un *pull request* aprobado por los responsables de ACT-12 y ACT-13, y la integración continua corre las pruebas de ambos módulos. | Desarrollador backend Firebase, con el responsable de ACT-13 | Martes 11 de mayo de 2027 (1 día) |
| A3. Corte de avance a mitad de semana (miércoles, 15 minutos) para las actividades críticas de más de 10 días: RF integrados, RF reabiertos y retraso proyectado. Se prueba en ACT-13 y se mantiene en ACT-18. | Líder del proyecto | Desde el miércoles 12 de mayo hasta el cierre de ACT-18 (16 de junio) |
| A4. Agregar a la lista de chequeo del diseño detallado el ítem «contrato de datos entre los módulos que se implementan en paralelo, aprobado por sus responsables», y aplicarlo en ACT-17 (#94) a ACT-18 y ACT-19, que comparten el perfil de la mascota y los datos de las clínicas. | Líder del proyecto con el diseñador UX | Antes del inicio de ACT-17 (21 de mayo de 2027) |

- **Valor del KPI que se espera alcanzar:** KPI-2 ≤ 0,8 al cierre de ACT-13, y que se mantenga ≤ 0,8 en las semanas siguientes. Con A1 se espera recuperar 2 de los 3 días; con A2 y A3, que no se vuelvan a perder.

## 2. Hacer

El plan se ejecutó como piloto **en una sola actividad, ACT-13**. A4 se preparó para el incremento 3 y no se puede probar hasta ACT-17.

- **A1:** el desarrollador llegó a ACT-13 el martes 11. Su primer día se fue en conocer el código del portal y el entorno de pruebas, así que aportó 2 días efectivos de los 3 planificados. Tomó RF-29 (avisos de eventos especiales), que no dependía del historial. La preparación de ACT-15 que él adelantaba (datos de prueba y guiones de integración) se pausó: no estaba en la ruta crítica mientras ACT-13 no terminara, pero se dejó registrado en el informe semanal para retomarla el primer día de ACT-15.
- **A2:** el contrato de datos tomó un día y medio y no uno, porque al escribirlo apareció el identificador de paciente que pidió la clínica piloto y hubo que acordar dónde guardarlo. El miércoles 12 quedó versionado; RF-27 se corrigió contra él y no se volvió a reabrir.
- **A3:** el corte del miércoles 12 mostró que RF-30 (panel de cumplimiento) estaba bloqueado porque el emulador no tenía datos semilla del historial con la estructura nueva. Se cargaron el mismo día. Con el corte solo del viernes, ese bloqueo se habría visto dos días después.
- **Desviaciones frente al plan:** A1 rindió menos de lo esperado (curva de aprendizaje del desarrollador reasignado) y A2 tardó medio día más. ACT-13 cerró el jueves 13 de mayo con 1,5 días de retraso sobre su EF, en lugar de los 3 proyectados.

## 3. Verificar

| Línea base | Meta | Valor nuevo (simulado) |
|---|---|---|
| 1,20 (semana 14) | ≤ 0,8 | **0,74** al cierre de ACT-13 (semana 15) · 0,69 en la semana 16, durante ACT-15 |

Cálculo del valor nuevo: retraso acumulado de la ruta crítica = 2 (ACT-09) + 1,5 (ACT-13) = 3,5 días, C = 3,5 / 8 = 43,8 %. Avance con ACT-13 terminada, R = 67,83 / 114 = 59,5 %. KPI-2 = 43,8 / 59,5 = 0,74. Quedan 4,5 días de colchón: zona verde.

- **Comparación con la línea base y con la meta:** el KPI bajó de 1,20 a 0,74 y quedó por debajo de la meta. El colchón restante pasó de 3 días (al borde de la zona roja) a 4,5 días. En la semana 15 no se reabrió ningún RF de ACT-13, frente a uno en la semana 14, y el corte del miércoles detectó un bloqueo dos días antes de lo que lo habría hecho el seguimiento semanal.
- **¿Se confirma la hipótesis?** **Sí, con una reserva.** La parte de detección se confirma: el corte de mitad de semana encontró un bloqueo real a tiempo. La parte de prevención se confirma en ACT-13: con el contrato de datos no hubo más retrabajo por cambios de ACT-12. Pero hay que ser honestos con los números: de los 1,5 días recuperados, la mayor parte la aportó A1, que es una acción sobre el síntoma (más personas) y no sobre la causa. La prueba completa de la hipótesis es el incremento 3: si con A4 ACT-18 y ACT-19 corren en paralelo sin retrabajo por datos compartidos, la causa raíz era la correcta.

## 4. Actuar

**La mejora es suficiente** (se alcanzó la meta). Se **estandariza**:

| Artefacto (definición del proceso de la Entrega 1, sección del PMP, plantilla o práctica del equipo) | Cambio que se estandariza |
|---|---|
| [[08a-PMP]], sección 6.3 Plan de control del cronograma (versión 2.1) | Las actividades críticas de más de 10 días (ACT-07, ACT-08, ACT-13 y ACT-18) tienen un corte de avance el miércoles, además de la reunión del viernes. El informe semanal incluye el KPI-2 junto con el SPI, porque el SPI solo no detectó esta desviación. |
| [[07e-Proceso-Evaluacion-Control]], tarea b) 6) | El cambio de la fila anterior se registra en el historial de revisiones del PMP y se agrega una nota al final de 07e que remite a él. La caracterización de la Entrega 1 no se reescribe, para no romper la línea base. |
| Lista de chequeo del diseño detallado (issues [ACT-11 #88](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/88) y [ACT-17 #94](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/94), paquetes 1.4.1 y 1.5.1 de la EDT) | Nuevo ítem: «contrato de datos entre los módulos que se implementan en paralelo, aprobado por sus responsables y versionado en el repositorio». |
| Práctica del equipo: revisión por pares ([[E2-05a-Practicas-Mejora-Continua]]) | Un *pull request* que cambia un contrato de datos lo aprueba el responsable de cada módulo que lo usa, y la integración continua corre las pruebas de todos esos módulos. |

**Lección aprendida (aunque se alcanzó la meta):** el proceso de 07e estaba bien diseñado para detectar retrasos dentro de una actividad, pero no los que nacen entre dos actividades paralelas. El SPI en verde fue una falsa tranquilidad: el valor ganado de lo que no es crítico puede tapar lo que sí lo es.

**Seguimiento propuesto:** en el incremento 3 se vigila el KPI-2 durante ACT-18 y ACT-19 con el corte de los miércoles. Si el KPI-2 vuelve a pasar de 1,0 por retrabajo de datos compartidos a pesar de A4, la hipótesis queda refutada y se abre un segundo ciclo enfocado en la otra causa del Ishikawa que más pesaba: que un solo desarrollador concentre el conocimiento de las reglas de seguridad (RSG-13).
