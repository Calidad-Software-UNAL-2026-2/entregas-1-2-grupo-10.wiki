# Paso 6.3 — Cronograma: PERT, ruta crítica y Gantt

Esta página es la hoja de trabajo del cronograma. Aquí están los cálculos
PERT y de ruta crítica (CPM) de las 25 actividades que salen de la EDT de
[[04b-Declaracion-Alcance]]. Es la fuente de los **Milestones** H1 a H5 del
repositorio y de los issues `[ACT-XX]` de la vista «Roadmap» del Project. El
enfoque normativo (ISO/IEC/IEEE 12207 6.3.1.3 b y CMMI PP SP 2.1) está en
[[06a-Intro-Estimacion]].

📎 **Hoja de cálculo con las fórmulas:**
[cronograma-pert-vetreminder.xlsx](archivos/cronograma-pert-vetreminder.xlsx)
(pestañas *Parámetros*, *PERT-CPM*, *Resumen*, *Hitos* y *Gantt*).

## 1. Supuestos

| Supuesto | Valor | Por qué |
|---|---|---|
| Inicio del proyecto | Lunes 1 de febrero de 2027 | Fecha supuesta de firma del contrato ([[08b-Contrato]]) y arranque. |
| Plazo contractual | 6 meses: viernes 30 de julio de 2027 | Enunciado: «duración estimada [...] de seis meses». |
| Unidad | Días hábiles (lunes a viernes) | Las estimaciones O, M y P se hicieron en días de trabajo del equipo. |
| Festivos | 8 festivos de Colombia en el periodo: 22, 25 y 26 de marzo; 10 y 31 de mayo; 7 de junio; 5 y 20 de julio | Sin descontarlos, el cronograma prometería 8 días que no existen. Con ellos quedan **122 días hábiles** disponibles. |
| Equipo de ejecución | Líder de proyecto (medio tiempo), 2 desarrolladores móviles React Native, 1 desarrollador backend Firebase, 1 diseñador UX/UI (medio tiempo) y 1 analista de pruebas | Es el equipo de la consultora para ejecutar el proyecto (no el equipo del curso). Las duraciones suponen este personal; el costo se calcula en [[06b-Presupuesto-Curva-S]]. |
| Gestión del líder | Los paquetes 1.1.2 a 1.1.5 de la EDT no son actividades de la red | Son la dedicación de medio tiempo del líder (1.1.5, al final, en las fechas de ACT-25): no alargan la ruta crítica y se cuestan aparte. |
| Aceptación del cliente | Hasta 5 días hábiles por acta ([[08b-Contrato]], cláusula tercera). No es una actividad de la red | En H1 a H4 corre en paralelo con el trabajo siguiente y no detiene la ruta crítica; solo la de H5 puede consumir colchón (sección 4). |

## 2. Hitos (Milestones)

Cada rama del nivel 2 de la EDT cierra en un Milestone del repositorio. La
fecha es el fin más temprano (EF) de la última actividad del hito.

| Milestone | EDT | Actividades | Fecha de cierre | Semana |
|---|---|---|---|---|
| H1 — Línea base técnica | 1.1.1, 1.2 | ACT-01 a ACT-05 | 2 de marzo de 2027 | S5 |
| H2 — Incremento 1: cuentas, mascotas y recordatorios | 1.3 | ACT-06 a ACT-10 | 22 de abril de 2027 | S12 |
| H3 — Incremento 2: historial, portal veterinario y consultas | 1.4 | ACT-11 a ACT-16 | 27 de mayo de 2027 | S17 |
| H4 — Incremento 3: integración con clínicas y cuidadores compartidos | 1.5 | ACT-17 a ACT-21 | 7 de julio de 2027 | S23 |
| H5 — Entrega final y cierre | 1.6, 1.1.5 | ACT-22 a ACT-25 | 19 de julio de 2027 | S25 |

## 3. Tabla PERT y CPM

TE = (O + 4M + P) / 6 · σ = (P − O) / 6 · ES, EF, LS y LF en días hábiles
contados desde el inicio · Holgura = LS − ES. Las fechas y semanas salen de
convertir ES y EF a calendario, saltando fines de semana y festivos
(S1 = semana del 1 de febrero).

| ID | Actividad | EDT | Predecesoras | O | M | P | TE | σ | ES | EF | LS | LF | Holgura | ¿Crítica? | Fechas | Semanas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ACT-01 | Arranque del proyecto y plan detallado | 1.1.1 | — | 3 | 5 | 8 | 5,17 | 0,83 | 0,00 | 5,17 | 0,00 | 5,17 | 0,00 | **Sí** | 01/02 – 08/02 | S1–S2 |
| ACT-02 | Refinamiento y validación de requisitos con clínicas piloto | 1.2.1 | ACT-01 | 5 | 7 | 11 | 7,33 | 1,00 | 5,17 | 12,50 | 5,17 | 12,50 | 0,00 | **Sí** | 08/02 – 17/02 | S2–S3 |
| ACT-03 | Definición de la arquitectura | 1.2.2 | ACT-02 | 4 | 6 | 10 | 6,33 | 1,00 | 12,50 | 18,83 | 12,50 | 18,83 | 0,00 | **Sí** | 17/02 – 25/02 | S3–S4 |
| ACT-04 | Entorno de desarrollo, Firebase y CI/CD | 1.2.3 | ACT-03 | 2 | 3 | 5 | 3,17 | 0,50 | 18,83 | 22,00 | 18,83 | 22,00 | 0,00 | **Sí** | 25/02 – 02/03 | S4–S5 |
| ACT-05 | Sistema de diseño accesible y prototipos base | 1.2.4 | ACT-02 | 5 | 7 | 11 | 7,33 | 1,00 | 12,50 | 19,83 | 14,67 | 22,00 | 2,17 | No | 17/02 – 26/02 | S3–S4 |
| ACT-06 | Diseño detallado del incremento 1 | 1.3.1 | ACT-04, ACT-05 | 4 | 5 | 8 | 5,33 | 0,67 | 22,00 | 27,33 | 22,00 | 27,33 | 0,00 | **Sí** | 03/03 – 10/03 | S5–S6 |
| ACT-07 | Implementación de MOD-01 Cuentas y MOD-02 Mascotas | 1.3.2 | ACT-06 | 10 | 13 | 19 | 13,50 | 1,50 | 27,33 | 40,83 | 29,33 | 42,83 | 2,00 | No | 10/03 – 01/04 | S6–S9 |
| ACT-08 | Implementación de MOD-04 Recordatorios, push y correo | 1.3.3 | ACT-06 | 11 | 15 | 22 | 15,50 | 1,83 | 27,33 | 42,83 | 27,33 | 42,83 | 0,00 | **Sí** | 10/03 – 05/04 | S6–S10 |
| ACT-09 | Integración y verificación del incremento 1 | 1.3.4 | ACT-07, ACT-08 | 5 | 7 | 11 | 7,33 | 1,00 | 42,83 | 50,16 | 42,83 | 50,16 | 0,00 | **Sí** | 05/04 – 15/04 | S10–S11 |
| ACT-10 | Transición y validación del incremento 1 (piloto y SUS) | 1.3.5 | ACT-09 | 3 | 5 | 8 | 5,17 | 0,83 | 50,16 | 55,33 | 62,66 | 67,83 | 12,50 | No | 15/04 – 22/04 | S11–S12 |
| ACT-11 | Diseño detallado del incremento 2 | 1.4.1 | ACT-09 | 4 | 5 | 7 | 5,17 | 0,50 | 50,16 | 55,33 | 50,16 | 55,33 | 0,00 | **Sí** | 15/04 – 22/04 | S11–S12 |
| ACT-12 | Implementación de MOD-03 Historial médico | 1.4.2 | ACT-11 | 7 | 9 | 13 | 9,33 | 1,00 | 55,33 | 64,66 | 58,50 | 67,83 | 3,17 | No | 22/04 – 05/05 | S12–S14 |
| ACT-13 | Implementación de MOD-05 Portal veterinario | 1.4.3 | ACT-11 | 9 | 12 | 18 | 12,50 | 1,50 | 55,33 | 67,83 | 55,33 | 67,83 | 0,00 | **Sí** | 22/04 – 11/05 | S12–S15 |
| ACT-14 | Implementación de MOD-06 Consultas rápidas | 1.4.4 | ACT-11 | 6 | 8 | 12 | 8,33 | 1,00 | 55,33 | 63,66 | 59,50 | 67,83 | 4,17 | No | 22/04 – 04/05 | S12–S14 |
| ACT-15 | Integración y verificación del incremento 2 | 1.4.5 | ACT-10, ACT-12, ACT-13, ACT-14 | 5 | 7 | 10 | 7,17 | 0,83 | 67,83 | 75,00 | 67,83 | 75,00 | 0,00 | **Sí** | 11/05 – 20/05 | S15–S16 |
| ACT-16 | Transición y validación del incremento 2 | 1.4.6 | ACT-15 | 3 | 5 | 7 | 5,00 | 0,67 | 75,00 | 80,00 | 87,00 | 92,00 | 12,00 | No | 21/05 – 27/05 | S16–S17 |
| ACT-17 | Diseño detallado del incremento 3 y acuerdos técnicos con clínicas | 1.5.1 | ACT-15 | 4 | 5 | 8 | 5,33 | 0,67 | 75,00 | 80,33 | 75,00 | 80,33 | 0,00 | **Sí** | 21/05 – 28/05 | S16–S17 |
| ACT-18 | Conector con los sistemas de las clínicas (INT-07) | 1.5.2 | ACT-17 | 8 | 11 | 18 | 11,67 | 1,67 | 80,33 | 92,00 | 80,33 | 92,00 | 0,00 | **Sí** | 28/05 – 16/06 | S17–S20 |
| ACT-19 | Implementación de MOD-07 Cuidadores compartidos | 1.5.3 | ACT-17 | 6 | 8 | 12 | 8,33 | 1,00 | 80,33 | 88,66 | 83,67 | 92,00 | 3,34 | No | 28/05 – 11/06 | S17–S19 |
| ACT-20 | Integración y pruebas de sistema (rendimiento, disponibilidad y seguridad) | 1.5.4 | ACT-16, ACT-18, ACT-19 | 6 | 8 | 12 | 8,33 | 1,00 | 92,00 | 100,33 | 92,00 | 100,33 | 0,00 | **Sí** | 17/06 – 29/06 | S20–S22 |
| ACT-21 | Transición y validación del incremento 3 | 1.5.5 | ACT-20 | 3 | 5 | 7 | 5,00 | 0,67 | 100,33 | 105,33 | 100,33 | 105,33 | 0,00 | **Sí** | 29/06 – 07/07 | S22–S23 |
| ACT-22 | Documentación y manuales | 1.6.1 | ACT-20 | 3 | 4 | 6 | 4,17 | 0,50 | 100,33 | 104,50 | 103,49 | 107,66 | 3,16 | No | 29/06 – 06/07 | S22–S23 |
| ACT-23 | Capacitación a veterinarios y clínicas | 1.6.2 | ACT-21, ACT-22 | 2 | 3 | 5 | 3,17 | 0,50 | 105,33 | 108,50 | 107,66 | 110,83 | 2,33 | No | 07/07 – 12/07 | S23–S24 |
| ACT-24 | Publicación de la versión 1.0 en Google Play y App Store | 1.6.3 | ACT-21 | 3 | 5 | 10 | 5,50 | 1,17 | 105,33 | 110,83 | 105,33 | 110,83 | 0,00 | **Sí** | 07/07 – 14/07 | S23–S24 |
| ACT-25 | Aceptación final y cierre del proyecto | 1.6.4 | ACT-23, ACT-24 | 2 | 3 | 5 | 3,17 | 0,50 | 110,83 | 114,00 | 110,83 | 114,00 | 0,00 | **Sí** | 14/07 – 19/07 | S24–S25 |

**Cómo leer la red.** La línea base técnica es secuencial hasta la
arquitectura; después el sistema de diseño (ACT-05) corre en paralelo con el
entorno (ACT-04). Dentro de cada incremento, los módulos se programan en
paralelo y se unen en la integración. El diseño del incremento siguiente
arranca apenas termina la verificación del anterior, en paralelo con su
transición y validación: por eso ACT-10 y ACT-16 tienen 12 días de holgura. La
integración del incremento 2 (ACT-15) espera la validación del incremento 1
(ACT-10), para incorporar los ajustes que pida el piloto.

## 4. Ruta crítica

**ACT-01 → ACT-02 → ACT-03 → ACT-04 → ACT-06 → ACT-08 → ACT-09 → ACT-11 →
ACT-13 → ACT-15 → ACT-17 → ACT-18 → ACT-20 → ACT-21 → ACT-24 → ACT-25**

| Indicador | Valor |
|---|---|
| Duración esperada (Σ TE de la ruta crítica) | **114 días hábiles** (≈ 22,8 semanas de trabajo) |
| Desviación estándar del proyecto (√Σσ²) | 4,15 días |
| Días hábiles disponibles hasta el 30 de julio de 2027 | 122 |
| Colchón de cronograma | 8 días hábiles |
| Z = (122 − 114) / 4,15 | 1,93 |
| **Probabilidad de terminar dentro del plazo** | **≈ 97 %** |
| Duración con 95 % de confianza (TE + 1,645σ) | 120,8 días hábiles |
| Fecha esperada de fin | Lunes 19 de julio de 2027 (semana 25) |

**La espera por la aceptación del cliente.** El contrato le da al cliente hasta
5 días hábiles para firmar cada acta. Aunque los use completos, las actas
intermedias no detienen la red:

| Acta | Puede firmarse hasta (día) | Qué espera esa acta | Empieza en (día) | Margen |
|---|---|---|---|---|
| H1 | 22,00 + 5 = 27,00 | El diseño del incremento 1 (ACT-06) arranca con los requisitos ya aprobados por escrito antes de ACT-03 (RSG-01); el acta solo habilita el pago | — | — |
| H2 | 55,33 + 5 = 60,33 | Integración del incremento 2 (ACT-15) | 67,83 | 7,5 días |
| H3 | 80,00 + 5 = 85,00 | Integración del incremento 3 (ACT-20) | 92,00 | 7 días |
| H4 | 105,33 + 5 = 110,33 | Aceptación final (ACT-25); mientras tanto avanzan ACT-23 y ACT-24 | 110,83 | 0,5 días |

La excepción es H5: ACT-25 dura 3,17 días y el cliente puede tomarse 5. En ese
caso el proyecto termina en el día 115,83, el colchón baja de 8 a 6,2 días y la
probabilidad de cumplir, del 97 % al 93 %. Por eso el líder acuerda la fecha de
la firma final con el cliente desde que se entrega H4. Si un acta se devuelve
con observaciones, la corrección consume primero ese margen y después el
colchón.

**Lo que dice la ruta crítica sobre el dominio.** Las actividades críticas no
son cualquier actividad: son las que sostienen la promesa central de
VetReminder. El motor de recordatorios con push y correo (ACT-08) es la
actividad crítica más incierta del incremento 1 (σ = 1,83), porque Android e
iOS limitan las notificaciones en segundo plano y hay que probarlas en
dispositivos reales. El portal veterinario (ACT-13) es crítico porque sin él
no hay canal entre dueños y veterinarios. El conector con las clínicas
(ACT-18) depende de APIs de terceros que el equipo no controla, y la
publicación en las tiendas (ACT-24) depende de la revisión de Google Play y
App Store. Estas dependencias externas están registradas como riesgos:
[RSG-11](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/49) clínicas sin API, [RSG-12](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/50) retraso en la ruta crítica y [RSG-15](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/53)
rechazo en las tiendas.

**Sensibilidad.** Si la ruta crítica se alarga 5 días hábiles, la probabilidad
de cumplir baja a cerca del 77 %; si se alarga 8, al 50 %. Por eso el colchón
de 8 días se trata como reserva de cronograma: solo se consume con
autorización del líder del proyecto y queda registrado en el seguimiento
semanal (ver [RSG-12](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/50)).

## 5. Gantt semanal

![Gantt semanal de VetReminder](images/gantt-vetreminder.png)

_Fuente editable: `images/gantt-vetreminder.svg`. La pestaña *Gantt* de la
hoja de cálculo tiene la misma vista por semanas, calculada con fórmulas._

## 6. Paso a GitHub (issues `[ACT-XX]` y Roadmap)

- Cada fila de la tabla 3 se registra como un issue con el formulario
  «Actividad de cronograma», con sus valores PERT y CPM copiados de esta tabla.
- **Milestone** = columna «Hito» de la EDT en [[04b-Declaracion-Alcance]]
  (H1 a H5, ya creados en el repositorio con su fecha de cierre).
- **Start date** y **Target date** del panel lateral = columna «Fechas».
- Label `ruta-critica` en las 16 actividades con holgura 0.
- La vista «Roadmap» del Project, agrupada por Milestone, es el Gantt que se
  califica; el de esta página es su respaldo con escala semanal, que GitHub
  no ofrece.
