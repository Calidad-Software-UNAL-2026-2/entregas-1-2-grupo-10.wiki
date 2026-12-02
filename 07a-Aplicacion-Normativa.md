# Paso 7a — Aplicación Normativa: Identificación y Selección de Procesos

## 1. Identificación de procesos involucrados

Identifique qué procesos del ciclo de vida del proyecto (caracterizados en [[03a-Mapa-Procesos-Caracterizacion]]) están involucrados en la gestión de calidad, riesgos y ruta crítica. Complete las tres tablas siguientes.

> **Estado:** tablas construidas con los requisitos no funcionales RNF-01 a
> RNF-17, los 15 riesgos del registro (RSG-01 a RSG-15) y las 16 actividades
> críticas de [[06c-Cronograma-PERT-Ruta-Critica]].

La columna **N.º** cuenta cuántos requisitos, riesgos o actividades involucran
a cada proceso. Es el dato que se usa para aplicar el principio de Pareto en
la sección 2.

### 1.1 Procesos vs. requisitos de calidad (no funcionales)

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de requisitos de calidad? (Cuál/Cuáles Requisitos) | Cómo se involucra | N.º |
|---|---|---|---|
| 6.1.2 Suministro | Sí: RNF-09, RNF-10 | El SUS > 80 y la disponibilidad del 99,9 % son criterios de aceptación del contrato. | 2 |
| 6.3.1 Planificación del proyecto | Sí: RNF-12 | Reserva tiempo en el cronograma para despliegues de cambios en ≤ 48 h. | 1 |
| 6.3.2 Evaluación y control del proyecto | No directamente | Controla avance y costo, no atributos de calidad del producto. | 0 |
| 6.3.4 Gestión de riesgos | Sí: RNF-10, RNF-14 | Trata como riesgos las amenazas a la disponibilidad y a la integración con clínicas. | 2 |
| 6.3.5 Gestión de la configuración | Sí: RNF-10, RNF-12 | Versiones y líneas base que permiten desplegar y revertir cambios rápido. | 2 |
| 6.3.7 Medición | Sí: RNF-03, RNF-05, RNF-07, RNF-08, RNF-09, RNF-10, RNF-13 | Recolecta en pruebas y en producción los datos de cada métrica. | 7 |
| 6.3.8 Aseguramiento de la calidad | Sí: RNF-01, RNF-02, RNF-06, RNF-11, RNF-16, RNF-17 | Audita que se cumplan las prácticas de seguridad, privacidad y accesibilidad. | 6 |
| 6.4.2 Necesidades y requisitos de los interesados | No directamente | Produce necesidades, no requisitos medibles. | 0 |
| 6.4.3 Requisitos del sistema/software | Sí: RNF-01 a RNF-17 | Redacta cada RNF con su métrica y umbral. | 17 |
| 6.4.4 Definición de la arquitectura | Sí: RNF-01, RNF-03, RNF-05, RNF-07, RNF-08, RNF-10, RNF-13, RNF-14, RNF-15 | Decide cómo la arquitectura logra rendimiento, disponibilidad, escalabilidad y tolerancia a fallos. | 9 |
| 6.4.5 Definición del diseño | Sí: RNF-04, RNF-09, RNF-11, RNF-16 | Diseña pantallas usables y accesibles y los permisos por rol. | 4 |
| 6.4.7 Implementación | Sí: RNF-01, RNF-02, RNF-06, RNF-16, RNF-17 | Programa el cifrado, el control de acceso y la protección de datos. | 5 |
| 6.4.8 Integración | Sí: RNF-08, RNF-14, RNF-15 | Une módulos y servicios externos de los que depende la entrega y la sincronización. | 3 |
| 6.4.9 Verificación | Sí: RNF-01 a RNF-17 | Comprueba con pruebas que cada RNF alcanza su umbral antes de liberar el incremento. | 17 |
| 6.4.10 Transición | Sí: RNF-12 | Publica los cambios en las tiendas y en el portal. | 1 |
| 6.4.11 Validación | Sí: RNF-04, RNF-09, RNF-11 | Mide con usuarios reales la usabilidad y la accesibilidad. | 3 |

### 1.2 Procesos vs. riesgos

| Proceso del ciclo de vida | ¿Está involucrado en la gestión de riesgos? (Cuál/Cuáles Riesgos) | Cómo se involucra | N.º |
|---|---|---|---|
| 6.1.2 Suministro | Sí: RSG-03, RSG-05, RSG-07, RSG-08, RSG-11, RSG-14 | El contrato fija el control de cambios, la medición de la meta, el tratamiento de datos personales, la exclusión de las caídas de proveedores, el alcance de la integración y las responsabilidades legales. | 6 |
| 6.3.1 Planificación del proyecto | Sí: RSG-09, RSG-12, RSG-13 | El plan define el colchón de cronograma, la redistribución del trabajo y la parte de la reserva de contingencia para infraestructura. | 3 |
| 6.3.2 Evaluación y control del proyecto | Sí: RSG-03, RSG-09, RSG-12, RSG-13, RSG-15 | El seguimiento semanal detecta desviaciones de cronograma y de consumo de Firebase y activa las contingencias. | 5 |
| 6.3.4 Gestión de riesgos | Sí: todos los registrados (RSG-01 a RSG-15) | Identifica, analiza y trata cada riesgo. | 15 |
| 6.3.5 Gestión de la configuración | Sí: RSG-03, RSG-13 | Controla los cambios aprobados y conserva el conocimiento versionado. | 2 |
| 6.3.7 Medición | Sí: RSG-02, RSG-04, RSG-05, RSG-08, RSG-09, RSG-10 | Mide el uso del portal, el SUS, el indicador de la meta del 70 %, la disponibilidad real, el consumo de Firebase y los tiempos de respuesta. | 6 |
| 6.3.8 Aseguramiento de la calidad | Sí: RSG-01, RSG-02, RSG-04, RSG-05, RSG-07, RSG-14, RSG-15 | Revisa supuestos y requisitos, prototipos, el plan de medición, el cumplimiento de la Ley 1581, los avisos legales de las consultas y las políticas de las tiendas. | 7 |
| 6.4.2 Necesidades y requisitos de los interesados | Sí: RSG-01, RSG-02 | Las necesidades mal levantadas originan requisitos ambiguos y baja adopción. | 2 |
| 6.4.3 Requisitos del sistema/software | Sí: RSG-01, RSG-05, RSG-07 | Requisitos sin criterio verificable, meta sin indicador o sin el consentimiento y los derechos que exige la Ley 1581. | 3 |
| 6.4.4 Definición de la arquitectura | Sí: RSG-06, RSG-08, RSG-11 | Correo como canal de respaldo de las notificaciones, diseño sobre el SLA de Firebase y adaptadores e importación CSV para las clínicas. | 3 |
| 6.4.5 Definición del diseño | Sí: RSG-02, RSG-04, RSG-09, RSG-10 | Diseño del portal y de las pantallas con usuarios reales, y modelo de Firestore con índices, paginación y límites de adjuntos. | 4 |
| 6.4.7 Implementación | Sí: RSG-07, RSG-10, RSG-11 | Cifrado de los datos, compresión de adjuntos y construcción del conector con las clínicas. | 3 |
| 6.4.8 Integración | Sí: RSG-11 | Conexión con los sistemas de las clínicas. | 1 |
| 6.4.9 Verificación | Sí: RSG-04, RSG-06, RSG-10, RSG-15 | Pruebas de usabilidad, entrega de notificaciones en varios dispositivos, pruebas de rendimiento y revisión previa al envío a las tiendas. | 4 |
| 6.4.10 Transición | Sí: RSG-02, RSG-15 | Capacitación a veterinarios y publicación en las tiendas. | 2 |
| 6.4.11 Validación | Sí: RSG-02, RSG-04, RSG-05 | Piloto con usuarios: uso del portal, SUS y línea base de la meta. | 3 |

### 1.3 Procesos vs. ruta crítica del cronograma

Ruta crítica: ACT-01, 02, 03, 04, 06, 08, 09, 11, 13, 15, 17, 18, 20, 21, 24 y 25.

| Proceso del ciclo de vida | ¿Está involucrado en la ruta crítica del cronograma? (Cuál/Cuáles Actividades) | Cómo se involucra | N.º |
|---|---|---|---|
| 6.1.2 Suministro | Sí: ACT-01, ACT-25 | Arranque con el contrato firmado y aceptación final del cliente. | 2 |
| 6.3.1 Planificación del proyecto | Sí: ACT-01 | Plan detallado del arranque. | 1 |
| 6.3.2 Evaluación y control del proyecto | Sí: las 16 actividades críticas | Seguimiento semanal de la ruta crítica, consumo del colchón y acciones correctivas. | 16 |
| 6.3.4 Gestión de riesgos | Sí: ACT-08, ACT-18, ACT-24 | Las actividades críticas más inciertas tienen riesgos registrados (RSG-11, RSG-12, RSG-15). | 3 |
| 6.3.5 Gestión de la configuración | Sí: ACT-04, ACT-24 | Entorno con CI/CD y versión 1.0 publicada desde una línea base. | 2 |
| 6.3.7 Medición | Sí: ACT-09, ACT-15, ACT-20 | Métricas de rendimiento y fallos en cada integración y en las pruebas de sistema. | 3 |
| 6.3.8 Aseguramiento de la calidad | Sí: ACT-09, ACT-15, ACT-20, ACT-25 | Revisiones de calidad antes de cerrar cada incremento y en la aceptación final. | 4 |
| 6.4.2 y 6.4.3 Requisitos | Sí: ACT-02 | Refinamiento y validación de requisitos con clínicas piloto. | 1 |
| 6.4.4 Definición de la arquitectura | Sí: ACT-03 | Definición de la arquitectura. | 1 |
| 6.4.5 Definición del diseño | Sí: ACT-06, ACT-11, ACT-17 | Diseño detallado de cada incremento. | 3 |
| 6.4.7 Implementación | Sí: ACT-08, ACT-13, ACT-18 | Recordatorios, portal veterinario y conector con clínicas. | 3 |
| 6.4.8 Integración | Sí: ACT-09, ACT-15, ACT-20 | Integración de cada incremento y del sistema. | 3 |
| 6.4.9 Verificación | Sí: ACT-09, ACT-15, ACT-20 | Verificación de cada incremento y pruebas de sistema. | 3 |
| 6.4.10 Transición | Sí: ACT-21, ACT-24 | Transición del incremento 3 y publicación en las tiendas. | 2 |
| 6.4.11 Validación | Sí: ACT-21, ACT-25 | Validación del incremento 3 y aceptación final. | 2 |

## 2. Selección consolidada (mínimo 3, principio de Pareto)

A partir de las tres tablas anteriores, seleccione un mínimo de tres (3) procesos que podrían representar la causa raíz de un posible fallo de calidad, cronograma o riesgo.

### 2.1 Pareto consolidado

Suma de la columna N.º de las tres tablas, ordenada de mayor a menor. ACT-02
se cuenta en 6.4.2 y en 6.4.3 porque la tabla 1.3 los agrupa en una fila. En
negrita, los tres procesos seleccionados.

| # | Proceso | Calidad | Riesgos | Ruta crítica | Total | % | % acumulado |
|---|---|---|---|---|---|---|---|
| 1 | **6.4.9 Verificación** | 17 | 4 | 3 | 24 | 12,1 % | 12,1 % |
| 2 | **6.3.2 Evaluación y control del proyecto** | 0 | 5 | 16 | 21 | 10,6 % | 22,7 % |
| 3 | 6.4.3 Requisitos del sistema/software | 17 | 3 | 1 | 21 | 10,6 % | 33,3 % |
| 4 | 6.3.4 Gestión de riesgos | 2 | 15 | 3 | 20 | 10,1 % | 43,4 % |
| 5 | **6.3.8 Aseguramiento de la calidad** | 6 | 7 | 4 | 17 | 8,6 % | 52,0 % |
| 6 | 6.3.7 Medición | 7 | 6 | 3 | 16 | 8,1 % | 60,1 % |
| 7 | 6.4.4 Definición de la arquitectura | 9 | 3 | 1 | 13 | 6,6 % | 66,7 % |
| 8 | 6.4.5 Definición del diseño | 4 | 4 | 3 | 11 | 5,6 % | 72,2 % |
| 9 | 6.4.7 Implementación | 5 | 3 | 3 | 11 | 5,6 % | 77,8 % |
| 10 | 6.1.2 Suministro | 2 | 6 | 2 | 10 | 5,1 % | 82,8 % |
| 11 | 6.4.11 Validación | 3 | 3 | 2 | 8 | 4,0 % | 86,9 % |
| 12 | 6.4.8 Integración | 3 | 1 | 3 | 7 | 3,5 % | 90,4 % |
| 13 | 6.3.5 Gestión de la configuración | 2 | 2 | 2 | 6 | 3,0 % | 93,4 % |
| 14 | 6.3.1 Planificación del proyecto | 1 | 3 | 1 | 5 | 2,5 % | 96,0 % |
| 15 | 6.4.10 Transición | 1 | 2 | 2 | 5 | 2,5 % | 98,5 % |
| 16 | 6.4.2 Necesidades y requisitos de los interesados | 0 | 2 | 1 | 3 | 1,5 % | 100,0 % |
| | **Total** | 79 | 69 | 50 | **198** | 100 % | |

**Lectura.** La curva es plana: con 16 procesos, el 80 % de los elementos se
alcanza recién en el décimo. No hay un grupo pequeño de procesos que concentre
casi todo, porque cada perspectiva tiene su propio proceso dominante: la
verificación en calidad, la gestión de riesgos en riesgos y la evaluación y
control en la ruta crítica. Por eso el principio de Pareto se aplica dentro de
cada tabla, y la lista consolidada sirve para comprobar que los elegidos están
arriba: 6.4.9 es el primero, 6.3.2 el segundo y 6.3.8 el quinto. Juntos suman
62 de los 198 elementos (31 %).

### 2.2 Selección por perspectiva

En cada tabla se elige el proceso con mayor N.º, es decir, el que concentra
más requisitos, riesgos o actividades y cuya falla afectaría a más elementos
a la vez. Hay dos ajustes:

- **Calidad:** 6.4.3 y 6.4.9 empatan con 17. Se elige **6.4.9 Verificación**
  porque también aparece en los riesgos (4) y en la ruta crítica (3), y porque
  la definición de requisitos ya tuvo su *tailoring* normativo en el Paso 2
  ([[02a-Tailoring-Normativo-Requisitos]], CMMI RD).
- **Riesgos:** 6.3.4 Gestión de riesgos tiene el N.º más alto (15), pero es el
  ejercicio de *tailoring* del Paso 5 ([[05a-Intro-Gestion-Riesgos]]) y
  repetirlo no aporta. Se elige el siguiente, **6.3.8 Aseguramiento de la
  calidad** (7), que además está en la tabla de calidad (6) y en la de ruta
  crítica (4).

**Por qué 6.3.8 (17) entra antes que 6.4.3 (21) y 6.3.4 (20).** Los dos
procesos que lo superan en el total tienen ya su propio ejercicio de
*tailoring* (Paso 2 y Paso 5), y su peso sale casi todo de una sola tabla: 17
de los 21 elementos de 6.4.3 son de calidad, y 15 de los 20 de 6.3.4 son de
riesgos. En cambio, 6.3.8 aparece en las tres tablas (6, 7 y 4), así que su
falla afecta a la vez a la calidad, a los riesgos y a la ruta crítica.

| Proceso | Relacionado con (calidad / riesgos / ruta crítica) | Justificación de la selección |
|---|---|---|
| [6.4.9 Verificación](07c-Proceso-Verificacion) | Calidad (también riesgos y ruta crítica) | Es el único punto donde se comprueba que los 17 RNF alcanzan su umbral antes de liberar cada incremento. Si falla, los defectos de rendimiento, seguridad o usabilidad llegan a los usuarios y a la aceptación del cliente. Está en 24 elementos de las tres tablas. |
| [6.3.8 Aseguramiento de la calidad](07d-Proceso-Aseguramiento-Calidad) | Riesgos (también calidad y ruta crítica) | Es la revisión independiente que detecta a tiempo supuestos falsos, prototipos poco usables, incumplimientos legales y de las tiendas. Si falla, varios riesgos se materializan sin aviso. Está en 17 elementos de las tres tablas. |
| [6.3.2 Evaluación y control del proyecto](07e-Proceso-Evaluacion-Control) | Ruta crítica (también riesgos) | Controla las 16 actividades críticas y el colchón de 8 días. Si falla, un retraso en cualquiera de ellas se convierte en incumplimiento del plazo contractual sin que nadie lo detecte. Está en 21 elementos de las tres tablas. |
