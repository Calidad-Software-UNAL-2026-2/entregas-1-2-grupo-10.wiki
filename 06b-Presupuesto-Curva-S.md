# Paso 6.4 — Presupuesto y Curva S

Esta página es la hoja de trabajo del presupuesto. Convierte el cronograma de
[[06c-Cronograma-PERT-Ruta-Critica]] en costo, actividad por actividad, y lo
reparte semana a semana para obtener la curva S, que es el valor planificado
(PV) con el que se controla el proyecto ([[08a-PMP]], secciones 6.3 y 6.4). El
enfoque normativo (ISO/IEC/IEEE 12207 6.3.1.3 b) 3) y CMMI PP SP 1.4 y SP 2.1)
está en [[06a-Intro-Estimacion]], sección 3.4.

📎 **Hoja de cálculo con las fórmulas:**
[presupuesto-vetreminder.xlsx](archivos/presupuesto-vetreminder.xlsx)
(pestañas *Resumen*, *Parámetros*, *Personal*, *Otros costos*, *Contingencia*
y *Curva S*). Cambiar una tarifa, una asignación o una probabilidad recalcula
todo, incluida la curva.

## 1. Supuestos

| Supuesto | Valor | Por qué |
|---|---|---|
| Moneda | Pesos colombianos (COP) de 2027 | El contrato se paga en pesos ([[08b-Contrato]]). |
| Tarifas por hora (costo para la consultora) | Líder COP 110.000 · Móvil COP 70.000 · *Backend* COP 75.000 · UX/UI COP 60.000 · Pruebas COP 55.000 | Incluyen salario, prestaciones sociales y gastos de administración de la consultora. Son supuestos de mercado: no hay datos históricos propios (la misma limitación de 06a). |
| Jornada | 8 horas por día hábil | La misma unidad del cronograma. |
| Asignación por actividad | FTE de cada rol en cada actividad (tabla 2) | Sale de la tabla de recursos del PMP (5.2.3). Cuando dos actividades corren en paralelo, el rol se reparte entre ellas: en ningún momento se asignan más de 2 desarrolladores móviles, 1 *backend*, 0,5 de UX/UI y 1 analista de pruebas. |
| Líder del proyecto | Medio tiempo durante los 114 días, en la línea de gestión continua | Los paquetes 1.1.2 a 1.1.5 de la EDT son esfuerzo continuo y no entran a la red ([[06c-Cronograma-PERT-Ruta-Critica]]). Por eso ACT-01, que hace el líder, no tiene costo propio. |
| TRM supuesta | COP 4.200 por dólar | Para los servicios que se cobran en dólares. |
| Escala de probabilidad de los riesgos | Baja 10 % · Media 30 % · Alta 50 % | Convierte la escala cualitativa del registro de riesgos ([[05a-Intro-Gestion-Riesgos]], SP 1.2) en un número para calcular el valor esperado. |
| Reserva de gestión | 5 % de la línea base | Para lo que no está en el registro de riesgos. |
| Utilidad e impuestos | Utilidad del 15 % sobre el presupuesto total; IVA del 19 % | El contrato es de precio global fijo con IVA incluido. |
| Garantía de 60 días después de la aceptación | Sin línea propia | Los defectos que se corrijan en la garantía de [[08b-Contrato]] se pagan con la reserva de gestión que no se haya usado y, si no alcanza, con la utilidad de la consultora. |
| Fuera del presupuesto | Cuentas de Apple Developer Program (USD 99 al año) y Google Play Console (USD 25), y la operación después de la aceptación | Las cuentas las abre y las paga el cliente a su nombre ([[08a-PMP]], 5.1.3). La operación no hace parte del contrato. |

## 2. Costo del personal por actividad

Horas = TE × 8 × FTE del rol · Costo = horas × tarifa del rol.

| ID | Actividad | Hito | TE | FTE Móvil | FTE Backend | FTE UX/UI | FTE Pruebas | Horas | Costo (COP) |
|---|---|---|---|---|---|---|---|---|---|
| ACT-01 | Arranque del proyecto y plan detallado | H1 | 5,17 | 0 | 0 | 0 | 0 | 0 | 0 |
| ACT-02 | Refinamiento y validación de requisitos con clínicas piloto | H1 | 7,33 | 2 | 1 | 0,5 | 1 | 264 | 17.592.000 |
| ACT-03 | Definición de la arquitectura | H1 | 6,33 | 1 | 1 | 0 | 1 | 152 | 10.128.000 |
| ACT-04 | Entorno de desarrollo, Firebase y CI/CD | H1 | 3,17 | 1 | 1 | 0 | 1 | 76 | 5.072.000 |
| ACT-05 | Sistema de diseño accesible y prototipos base | H1 | 7,33 | 1 | 0 | 0,5 | 0 | 88 | 5.864.000 |
| ACT-06 | Diseño detallado del incremento 1 | H2 | 5,33 | 2 | 1 | 0,5 | 1 | 192 | 12.792.000 |
| ACT-07 | Implementación de MOD-01 Cuentas y MOD-02 Mascotas | H2 | 13,50 | 1 | 0 | 0,25 | 0,5 | 189 | 12.150.000 |
| ACT-08 | Implementación de MOD-04 Recordatorios, push y correo | H2 | 15,50 | 1 | 1 | 0,25 | 0,5 | 341 | 23.250.000 |
| ACT-09 | Integración y verificación del incremento 1 | H2 | 7,33 | 2 | 1 | 0 | 1 | 235 | 15.832.800 |
| ACT-10 | Transición y validación del incremento 1 (piloto y SUS) | H2 | 5,17 | 1 | 0 | 0,25 | 1 | 93 | 5.790.400 |
| ACT-11 | Diseño detallado del incremento 2 | H3 | 5,17 | 1 | 1 | 0,25 | 0 | 93 | 6.617.600 |
| ACT-12 | Implementación de MOD-03 Historial médico | H3 | 9,33 | 0,5 | 0,25 | 0 | 0,25 | 75 | 5.038.200 |
| ACT-13 | Implementación de MOD-05 Portal veterinario | H3 | 12,50 | 1 | 0,5 | 0,25 | 0,5 | 225 | 15.000.000 |
| ACT-14 | Implementación de MOD-06 Consultas rápidas | H3 | 8,33 | 0,5 | 0,25 | 0,25 | 0,25 | 83 | 5.497.800 |
| ACT-15 | Integración y verificación del incremento 2 | H3 | 7,17 | 2 | 1 | 0 | 1 | 229 | 15.487.200 |
| ACT-16 | Transición y validación del incremento 2 | H3 | 5,00 | 1 | 0 | 0,25 | 1 | 90 | 5.600.000 |
| ACT-17 | Diseño detallado del incremento 3 y acuerdos técnicos con clínicas | H4 | 5,33 | 1 | 1 | 0,25 | 0 | 96 | 6.822.400 |
| ACT-18 | Conector con los sistemas de las clínicas (INT-07) | H4 | 11,67 | 1 | 1 | 0 | 0,5 | 233 | 16.104.600 |
| ACT-19 | Implementación de MOD-07 Cuidadores compartidos | H4 | 8,33 | 1 | 0 | 0,5 | 0,5 | 133 | 8.496.600 |
| ACT-20 | Integración y pruebas de sistema | H4 | 8,33 | 2 | 1 | 0 | 1 | 267 | 17.992.800 |
| ACT-21 | Transición y validación del incremento 3 | H4 | 5,00 | 1 | 0,5 | 0,25 | 1 | 110 | 7.100.000 |
| ACT-22 | Documentación y manuales | H5 | 4,17 | 1 | 0,5 | 0,25 | 0 | 58 | 4.086.600 |
| ACT-23 | Capacitación a veterinarios y clínicas | H5 | 3,17 | 0 | 0 | 0,25 | 0,5 | 19 | 1.077.800 |
| ACT-24 | Publicación de la versión 1.0 en Google Play y App Store | H5 | 5,50 | 2 | 1 | 0 | 0,5 | 154 | 10.670.000 |
| ACT-25 | Aceptación final y cierre del proyecto | H5 | 3,17 | 1 | 1 | 0 | 0,5 | 63 | 4.374.600 |
| GC | Gestión continua 1.1.2 a 1.1.5 (líder, medio tiempo) | Todos | 114 | — | — | — | — | 456 | 50.160.000 |
| | **Total personal** | | | | | | | **4.015** | **288.597.400** |

**Lectura.** Las 4.015 horas de personal equivalen al 82 % de la capacidad del
equipo (4.880 horas, [[06a-Intro-Estimacion]]). Diseño, implementación e
integración y verificación suman 2.391 horas, un 19 % más que las 2.016 horas
de construcción del FPA. La diferencia se explica porque las actividades de
integración también incluyen las pruebas de sistema, de carga y de seguridad,
que la productividad de 8 h/PF no cubre del todo. El resto del esfuerzo es
gestión, requisitos, transición, documentación y publicación. Las dos cifras
se parecen lo suficiente para dar confianza en la estimación, y la diferencia
coincide con la sensibilidad que ya se había señalado en 06a.

**ACT-19 sin *backend*.** RNF-16 exige que los permisos de los cuidadores se
validen en el servidor, con las reglas de seguridad de Firestore. Esas reglas
no necesitan un servicio propio: el desarrollador *backend* define el modelo
de roles y permisos en ACT-17 (1 FTE), los desarrolladores móviles escriben las
reglas en ACT-19 junto con las pantallas, y el *backend* las revisa en el pull
request y las prueba en el emulador en ACT-20 (1 FTE). Por eso ACT-19 no
tiene horas de *backend*: en esas mismas semanas el *backend* está dedicado a
ACT-18, que es crítica.

## 3. Servicios, licencias, equipos y pólizas

| Concepto | Valor (COP) | Justificación |
|---|---|---|
| Pólizas del contrato (anticipo, cumplimiento, calidad y salarios) | 2.500.000 | Exigidas por la cláusula de garantías del contrato; prima estimada al firmar el acta de inicio. |
| Inducción al dominio con un veterinario de una clínica piloto | 600.000 | 4 horas de honorarios dentro de ACT-02 (PMP 5.1.4). |
| Herramienta de diseño (1 editor) | 252.000 | USD 15 al mes de febrero a mayo, hasta cerrar ACT-17. |
| Dominio del proyecto | 63.000 | USD 15 por un año, se compra en ACT-04. |
| Firebase (3 proyectos, pago por uso durante la ejecución) | 1.260.000 | USD 300 en total de marzo a julio; sube con los pilotos y las pruebas de carga (RSG-09). |
| Dispositivos de prueba (2 Android y 2 iPhone, uso del inventario) | 1.625.000 | Depreciación de equipos por COP 13 millones a 36 meses, unos 4,5 meses de uso. |
| Correo transaccional | 420.000 | USD 20 al mes de marzo a julio, desde ACT-08. |
| Herramienta de pruebas de carga | 630.000 | USD 50 al mes durante las tres verificaciones (ACT-09 a ACT-20). |
| Monitor externo de disponibilidad | 126.000 | USD 10 al mes en el mismo periodo, para medir RNF-10. |
| Incentivos de las validaciones con usuarios (SUS) | 300.000 | 10 participantes × COP 30.000 en ACT-10. |
| Incentivos de las validaciones con usuarios (SUS) | 300.000 | 10 participantes × COP 30.000 en ACT-16. |
| Incentivos de las validaciones con usuarios (SUS) | 300.000 | 10 participantes × COP 30.000 en ACT-21. |
| **Total** | **8.376.000** | |

## 4. Reservas

### 4.1 Reserva de contingencia (riesgos identificados)

Valor esperado de cada riesgo del registro = probabilidad × impacto en dinero.
El impacto es el costo de ejecutar el plan de contingencia del issue, calculado
con las tarifas de la sección 1.

| Riesgo | Estrategia | Probabilidad | Impacto (COP) | Cómo se estima | Valor esperado (COP) |
|---|---|---|---|---|---|
| RSG-01 Requisitos ambiguos o incompletos | Mitigar | Media (30 %) | 7.200.000 | 3 días de retrabajo de desarrollo, pruebas y diseño | 2.160.000 |
| RSG-02 Baja adopción del portal por los veterinarios | Mitigar | Media (30 %) | 3.200.000 | 4 días de rediseño del portal (móvil y UX/UI) | 960.000 |
| RSG-03 Cambios de alcance | Evitar | Alta (50 %) | 0 | Se evita con el control de cambios: cada cambio lo paga el cliente por otrosí | 0 |
| RSG-04 SUS menor a 80 | Mitigar | Media (30 %) | 5.700.000 | 3 días de ajustes y una ronda adicional de validación | 1.710.000 |
| RSG-05 Meta del 70 % no medible | Mitigar | Alta (50 %) | 2.320.000 | 2 días de retrabajo si la encuesta construida en ACT-07 no permite calcular el indicador (preguntas o momento de medición) | 1.160.000 |
| RSG-06 Límites de las notificaciones push | Mitigar | Alta (50 %) | 6.400.000 | 4 días para reforzar el respaldo por correo y probar en más dispositivos | 3.200.000 |
| RSG-07 Incumplimiento de la Ley 1581 | Mitigar | Media (30 %) | 5.200.000 | Asesoría jurídica y 2 días de ajustes en el backend | 1.560.000 |
| RSG-08 Disponibilidad de Firebase < 99,9 % | Transferir | Media (30 %) | 0 | Se transfiere al proveedor (SLA) y se exonera en el contrato | 0 |
| RSG-09 Costos de Firebase al escalar | Aceptar | Media (30 %) | 1.500.000 | Sobrecosto de la nube durante pilotos y pruebas de carga | 450.000 |
| RSG-10 Tiempo de respuesta > 2 s | Mitigar | Media (30 %) | 3.480.000 | 3 días de optimización de consultas y adjuntos | 1.044.000 |
| RSG-11 Clínicas sin API | Mitigar | Alta (50 %) | 8.000.000 | 5 días de retrabajo si los archivos de las clínicas no siguen el formato CSV acordado en ACT-17 | 4.000.000 |
| RSG-12 Retraso en la ruta crítica | Mitigar | Media (30 %) | 14.200.000 | 5 días de trabajo adicional de todo el equipo para recuperar el plazo | 4.260.000 |
| RSG-13 Rotación de un integrante clave | Mitigar | Media (30 %) | 3.920.000 | 2 días de inducción y 5 de menor productividad de un desarrollador | 1.176.000 |
| RSG-14 Consultas interpretadas como diagnóstico | Transferir | Media (30 %) | 0 | Se transfiere con los términos de uso aceptados por el dueño y la cláusula del contrato | 0 |
| RSG-15 Rechazo o demora en las tiendas | Mitigar | Media (30 %) | 3.000.000 | 3 días de correcciones y nuevo envío | 900.000 |
| **Reserva de contingencia** | | | | | **22.580.000** |

Los riesgos que se **evitan** (RSG-03) o se **transfieren** (RSG-08 y RSG-14)
no suman a la contingencia. El costo de un cambio de alcance lo paga el
cliente por otrosí. Las caídas de Firebase están exoneradas en el contrato, y
la responsabilidad por las consultas se traslada con los términos de uso y la
cláusula del contrato. RSG-09 es el único riesgo **aceptado**: su valor
esperado queda en la reserva y se vigila con la alerta de facturación de
Firebase.

**Lo que la contingencia no paga.** La encuesta de la meta del 70 % (O-9) y
la importación CSV (RF-31) son entregables del contrato, no planes de
contingencia. Su construcción ya está en el costo del personal: la encuesta en
ACT-07, junto con el registro de RF-01 ([[04b-Declaracion-Alcance]], 1.3.2), y
el CSV en ACT-18, junto con el conector. Las líneas de RSG-05 y RSG-11 solo
cubren el retrabajo si el riesgo se materializa. Por eso el BAC y el precio
del contrato no cambian.

### 4.2 Resumen de reservas

| Concepto | Valor | Justificación |
|---|---|---|
| Reserva de contingencia | **COP 22.580.000** (7,6 % del costo) | Para los riesgos identificados (*known unknowns*). Es la suma de los valores esperados de la tabla 4.1, forma parte de la línea base y la autoriza el líder del proyecto. Cada uso se registra contra el issue `[RSG-XX]` que se materializó ([[08a-PMP]], 6.4). |
| Reserva de gestión | **COP 15.977.670** (5 % de la línea base) | Para lo no identificado (*unknown unknowns*) y para los cambios menores que el contrato permite absorber (hasta 3 días hábiles). **No** forma parte de la línea base: usarla requiere autorización del responsable de la consultora. |

La reserva de cronograma es aparte: los 8 días hábiles de colchón de
[[06c-Cronograma-PERT-Ruta-Critica]]. No tiene costo propio porque, si se
consume, el personal ya está costeado dentro de la contingencia de RSG-12.

## 5. Resumen del presupuesto

| Concepto | Valor (COP) | Cómo se calcula |
|---|---|---|
| Personal (actividades y gestión continua) | 288.597.400 | Tabla 2 |
| Servicios, licencias, equipos y pólizas | 8.376.000 | Tabla 3 |
| **Costo estimado** | **296.973.400** | Personal + otros costos |
| Reserva de contingencia | 22.580.000 | Tabla 4.1 |
| **Línea base de costo** | **319.553.400** | Costo + contingencia. Es el total de la curva S más la contingencia. |
| Reserva de gestión | 15.977.670 | 5 % de la línea base |
| **Presupuesto total** | **335.531.070** | Línea base + reserva de gestión |
| Utilidad de la consultora | 50.329.660 | 15 % del presupuesto total |
| Precio antes de IVA | 385.860.730 | |
| IVA | 73.313.539 | 19 % |
| **Valor del contrato** | **459.174.269** | Va en la cláusula de valor de [[08b-Contrato]] |

## 6. Curva S

![Curva S del costo planificado de VetReminder](images/curva-s-vetreminder.png)

_Fuente editable: `images/curva-s-vetreminder.svg`. La pestaña *Curva S* de la
hoja reparte, con fórmulas, el costo de cada actividad entre los días hábiles
de cada semana._

| Semana | Lunes | Costo semanal (COP) | PV acumulado (COP) | % del costo |
|---|---|---|---|---|
| S1 | 01/02 | 4.700.000 | 4.700.000 | 1,6 % |
| S2 | 08/02 | 14.187.362 | 18.887.362 | 6,4 % |
| S3 | 15/02 | 14.413.926 | 33.301.288 | 11,2 % |
| S4 | 22/02 | 14.141.296 | 47.442.584 | 16,0 % |
| S5 | 01/03 | 12.809.894 | 60.252.478 | 20,3 % |
| S6 | 08/03 | 14.383.085 | 74.635.564 | 25,1 % |
| S7 | 15/03 | 14.394.377 | 89.029.940 | 30,0 % |
| S8 | 22/03 | 5.757.751 | 94.787.691 | 31,9 % |
| S9 | 29/03 | 13.341.377 | 108.129.067 | 36,4 % |
| S10 | 05/04 | 12.701.403 | 120.830.470 | 40,7 % |
| S11 | 12/04 | 13.808.486 | 134.638.956 | 45,3 % |
| S12 | 19/04 | 14.653.346 | 149.292.302 | 50,3 % |
| S13 | 26/04 | 14.460.116 | 163.752.417 | 55,1 % |
| S14 | 03/05 | 10.992.116 | 174.744.533 | 58,8 % |
| S15 | 10/05 | 9.811.293 | 184.555.826 | 62,1 % |
| S16 | 17/05 | 13.560.116 | 198.115.941 | 66,7 % |
| S17 | 24/05 | 14.328.027 | 212.443.968 | 71,5 % |
| S18 | 31/05 | 11.553.232 | 223.997.200 | 75,4 % |
| S19 | 07/06 | 11.206.432 | 235.203.632 | 79,2 % |
| S20 | 14/06 | 10.901.540 | 246.105.171 | 82,9 % |
| S21 | 21/06 | 13.241.540 | 259.346.711 | 87,3 % |
| S22 | 28/06 | 14.294.287 | 273.640.999 | 92,1 % |
| S23 | 05/07 | 10.446.641 | 284.087.639 | 95,7 % |
| S24 | 12/07 | 11.030.601 | 295.118.240 | 99,4 % |
| S25 | 19/07 | 1.855.160 | 296.973.400 | 100,0 % |

**Cómo leer la curva.**

- **La forma.** La curva arranca despacio en S1, porque en el arranque solo
  trabaja el líder, y termina despacio en S25, con el cierre. En el medio es
  casi una recta, porque el equipo trabaja con la misma asignación durante los
  tres incrementos. Las semanas con festivos (S8 con Semana Santa, S15 y S23)
  bajan el ritmo, y lo mismo pasa al final de cada incremento, cuando quedan
  módulos con holgura sin trabajo asignado.
- **Los hitos.** El valor planificado acumulado en cada hito es la referencia
  para el valor ganado: 17,4 % del costo en H1, 48,6 % en H2, 70,7 % en H3,
  93,2 % en H4 y 100 % en H5.
- **El flujo de caja.** Los pagos del contrato se causan cerca de la curva de
  costo: 20 % del valor en H1 (anticipo más H1), 45 % en H2, 70 % en H3, 90 % en
  H4 y 100 % en H5. Pero el dinero llega después, porque el cliente tiene 5 días
  hábiles para firmar cada acta y 30 días calendario para pagar
  ([[08b-Contrato]], cláusulas tercera y sexta). Con esos plazos al máximo, el
  pago de H1 entra el 8 de abril, el de H2 el 29 de mayo, el de H3 el 4 de julio
  y los de H4 y H5 en agosto, después del cierre. El desfase más grande es a
  finales de mayo: al 28 de mayo se habrán gastado unos COP 212 millones y solo
  habrán entrado el anticipo y el pago de H1, unos COP 77 millones antes de IVA.
  La consultora necesita entonces **unos COP 135 millones de capital de
  trabajo**, y hay un segundo pico de unos COP 100 millones a comienzos de
  julio, antes del pago de H3. Los cubre con capital propio o con un crédito de
  tesorería; el costo financiero no está en este presupuesto y, si lo hay, se
  paga con la utilidad.
- **El control.** Cada viernes, el valor ganado (EV) se compara con esta
  curva (SPI = EV / PV) y con el costo real (CPI = EV / AC), con las zonas
  verde, amarilla y roja de [[08a-PMP]] 6.3 y 6.4.

---

## Resumen y conclusión del trabajo práctico en GitHub Projects

- **Requisitos.** 42 RF y 17 RNF como issues, agrupados en 8 módulos (MOD-00 a
  MOD-07), en la vista «Registro de Requisitos».
- **Riesgos.** 15 riesgos `[RSG-XX]` en la vista «Registro de Riesgos», cada
  uno con responsable, probabilidad, impacto, estrategia y plan. Su valor
  esperado es la reserva de contingencia de esta página.
- **Cronograma.** 25 actividades `[ACT-XX]` con sus valores PERT y CPM,
  repartidas en cinco Milestones (H1 a H5) con fecha de cierre. La vista
  «Roadmap», agrupada por Milestone, es el Gantt del proyecto.
- **Ruta crítica.** 16 actividades con el label `ruta-critica`, que suman
  114 días hábiles frente a 122 disponibles: 8 días de colchón y 97 % de
  probabilidad de cumplir.
- **Presupuesto.** COP 296,97 millones de costo, COP 319,55 millones de línea
  base con la contingencia, COP 335,53 millones de presupuesto total con la
  reserva de gestión y un valor del contrato de COP 459,17 millones con
  utilidad e IVA.
- **Conclusión.** El plan cabe en el plazo y en la capacidad del equipo. Los
  dos frentes que más pueden moverlo son los mismos en el cronograma, en los
  riesgos y en el presupuesto: el conector con las clínicas (ACT-18, RSG-11) y
  la ruta crítica en general (RSG-12). Por eso son los que tienen más
  contingencia y los que se siguen cada semana.
