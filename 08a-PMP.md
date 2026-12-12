# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

> Estructura según la **Figura 1 — «Format of a project management plan»**
> de la ISO/IEC/IEEE 16326:2009, en el mismo orden que exige la norma
> (cláusula 5: *«The PMP shall contain all the items in Figure 1, ordered as
> shown in Figure 1»*). Cada sección resume cómo el proyecto la satisface y
> enlaza al detalle solo como referencia. Las secciones sin contenido del
> proyecto se declaran como **brecha**.
>
> **Estado de redacción:** cláusulas 1 a 4, 6.1, 6.2 y 6.7 por @JemPak;
> cláusulas 5, 6.3 y 6.4 por @ByronArenilla; cláusulas 6.5, 7 y 8 asignadas a
> @DavidCastro88 (T32). Todas las cláusulas están redactadas.

---

## Portada

| Campo | Valor |
|---|---|
| Proyecto | VetReminder — Aplicación de recordatorios veterinarios |
| Documento | Plan de Gestión del Proyecto (PMP) |
| Identificador | VR-PMP, versión 2.1 (plan de calidad de la Entrega 2) |
| Fecha de emisión | 8 de noviembre de 2026 |
| Organización emisora | Consultora del Grupo 10 — Calidad de Software 2026-2 |

## Página de firmas

| Rol | Nombre | Responsabilidad | Firma |
|---|---|---|---|
| Líder del proyecto (consultora) | _Por asignar al firmar el contrato_ | Aprueba el PMP y sus cambios | Pendiente |
| Representante del cliente (adquirente) | _Por asignar al firmar el contrato_ | Aprueba el PMP como parte del acuerdo | Pendiente |
| Equipo que elaboró el plan | @JemPak, @DavidCastro88, @ByronArenilla | Revisan el PMP antes de la línea base | Pendiente |

> Las firmas se obtienen con la firma del contrato ([[08b-Contrato]]). Hasta
> entonces el PMP es un borrador.

## Historial de cambios

| Versión | Fecha | Secciones cambiadas | Descripción del cambio |
|---|---|---|---|
| 0.1 | 8 nov 2026 | Todas | Estructura completa según la ISO/IEC/IEEE 16326 y redacción de las cláusulas 1 a 4, 6.1, 6.2 y 6.7. |
| 0.2 | 8 nov 2026 | 1.1.4, 5, 6.3, 6.4 | Planificación del proyecto (estimación, personal, recursos, capacitación, actividades, cronograma, recursos, presupuesto y adquisiciones), control del cronograma y del presupuesto con valor ganado, y pagos por hito. |
| 0.3 | 21 nov 2026 | 1.1.4, 5.2.4, 6.5, 7, 8, 9, 10 | Cifras del presupuesto y reservas, plan de aseguramiento de la calidad, entrega del producto y planes de los procesos de soporte (8.1 a 8.9) y plan de garantía (9.1). |
| 0.4 | 25 nov 2026 | 1.1.4, 5, 6.3, 6.4 | Recursos por actividad iguales a los de 06b, cuentas de las tiendas a cargo del cliente, espera por la aceptación, reglas del valor ganado, cálculo del EAC y sobrecostos en el precio fijo. |
| 1.0 | 2 dic 2026 | Portada, 2, 4.6.1, 4.6.3, 6.2 | Cambios de más de 3 días pagados por el cliente con otrosí (6.2); fuente real de las citas de CMMI y área RSKM en las referencias; 05a entre las desviaciones; servicio OTA (INT-11) y monitor de disponibilidad (INT-12) en las interfaces externas; aprobación del aseguramiento de la calidad en la matriz RACI. Cierra la Entrega 1 con las correcciones de la revisión cruzada (#108). |
| 2.0 | 9 dic 2026 | Portada, 2, 4.2, 6.5, 8.7, 8.9, resumen de brechas | Plan de calidad de la Entrega 2: referencias a las ISO/IEC 25010, 25023 y 25022 y al GQM (2); ciclo PDCA y prácticas de mejora continua (4.2); KPI de los procesos críticos y medidas de producto en el aseguramiento de la calidad (6.5); plan de medición de producto, de calidad en uso y de procesos (8.7); medidas de producto en cada verificación y disponibilidad con el monitor externo (8.9). |
| 2.1 | 12 dic 2026 | 6.3 | Lo que estandarizó el ciclo PDCA de [[E2-04a-Ciclo-PDCA]]: corte de avance de los miércoles para las actividades críticas largas y KPI-2 de consumo del colchón en el informe semanal, junto con el SPI. Faltaba en la versión 2.0. |

Las versiones anteriores y el detalle de cada cambio quedan en el historial de
la wiki (pestaña *History* de esta página).

## Prefacio

Este PMP describe cómo la consultora planifica, ejecuta, controla y cierra el
desarrollo de VetReminder durante seis meses, de febrero a julio de 2027. Está
dirigido a tres públicos: el **cliente**, que lo aprueba junto con el contrato;
el **equipo de ejecución**, que lo usa como guía de trabajo; y el **docente del
curso**, que evalúa su rigor normativo. El detalle técnico vive en las páginas
de la wiki, los Issues y el Project del equipo; este documento lo resume y lo
integra.

## Tabla de contenido

1. Visión general del proyecto
2. Referencias
3. Definiciones
4. Contexto del proyecto
5. Planificación del proyecto
6. Evaluación y control del proyecto
7. Entrega del producto
8. Planes de los procesos de soporte
9. Planes adicionales
10. Anexos e índice

## Lista de figuras

| Figura | Dónde está |
|---|---|
| Mapa de procesos | [[03a-Mapa-Procesos-Caracterizacion]] (sección 4) |
| EDT de VetReminder | [[04b-Declaracion-Alcance]] (sección 5) |
| Gantt semanal | [[06c-Cronograma-PERT-Ruta-Critica]] (sección 5) |
| Curva S del costo planificado | [[06b-Presupuesto-Curva-S]] (sección 6) |

## Lista de tablas

Tablas principales de este documento: hitos y presupuesto (1.1.4),
interfaces externas (4.6.1), matriz de responsabilidades (4.6.3),
procedimiento de cambio de alcance (6.2), mecanismos de calidad (6.5),
entregas (7), resumen de los procesos de soporte (8), categorías de decisión
(8.2), plan de documentación (8.5.1), plan de comunicación (8.5.2), medidas
(8.7) y revisiones (8.8).

---

## 1. Visión general del proyecto

### 1.1 Resumen del proyecto

#### 1.1.1 Propósito, alcance y objetivos

**Propósito.** Muchos dueños de mascotas en entornos urbanos olvidan vacunas,
chequeos y tratamientos, y no existe una solución que centralice y
automatice esos recordatorios. VetReminder resuelve esa necesidad con una app
móvil que envía recordatorios personalizados y conecta a los dueños con su
veterinario y su clínica ([[02c-Necesidades-Negocio]], N-1 a N-6).

**Objetivos.** El proyecto persigue dos objetivos de negocio (O-1, aumentar el
cumplimiento de vacunaciones y visitas; O-2, facilitar la comunicación entre
dueños y veterinarios), cuatro objetivos de producto (O-3 a O-6:
notificaciones programadas, historial médico, consultas rápidas y cuidadores
compartidos) y tres de proyecto (O-7 a O-9: entregar en seis meses y tres
incrementos, cumplir los requisitos de calidad medibles y dejar instalado el
instrumento para medir la meta del 70 %). El detalle está en
[[04b-Declaracion-Alcance]], sección 1.

**Alcance y productos.** Se entrega la app VetReminder 1.0 para Android e iOS,
el portal web para veterinarios y clínicas, el conector con los sistemas de
las clínicas que tengan API, el código fuente, los manuales y la capacitación
de las clínicas piloto. El alcance es el mismo del contrato
([[08b-Contrato]]) y de [[04b-Declaracion-Alcance]].

**Cómo se determina que se cumplió.** Cada incremento se acepta cuando sus
requisitos pasan la verificación ([[07c-Proceso-Verificacion]]) y la
validación con usuarios reales, según el plan de aceptación de la sección 4.5.

**Relación con otros proyectos.** VetReminder es un proyecto independiente.
Se integra con trabajo existente de terceros: los sistemas de gestión de las
clínicas (INT-07) y los servicios de Firebase, Google y Apple
([[02e-Requisitos-Interfaz]]).

**Requisitos oficiales del producto.** La especificación oficial es el
enunciado de VetReminder y su extensión ([[01-Extension-Modelo-Verbal]]),
formalizada en los Issues de los módulos MOD-00 a MOD-07 (42 RF y 17 RNF) y en
la vista «Registro de Requisitos» del Project.

#### 1.1.2 Supuestos y restricciones

**Supuestos.**
- El proyecto inicia el lunes 1 de febrero de 2027, con el contrato firmado.
- Lo ejecuta un equipo de 5 personas equivalentes a tiempo completo: líder
  (medio tiempo), dos desarrolladores móviles, un desarrollador *backend*, un
  diseñador UX/UI (medio tiempo) y un analista de pruebas
  ([[06c-Cronograma-PERT-Ruta-Critica]], sección 1).
- Al menos dos clínicas piloto participan en el refinamiento de requisitos y
  en las validaciones.
- No hay datos históricos de proyectos anteriores; por eso la productividad
  del análisis de puntos de función es un supuesto ([[06a-Intro-Estimacion]]).

**Restricciones.**
- **Plazo:** seis meses (122 días hábiles, descontando 8 festivos de Colombia).
- **Tecnología:** React Native para Android e iOS desde un único código fuente
  y Firebase para datos, autenticación, archivos, notificaciones y
  alojamiento del portal.
- **Interfaces:** la integración con clínicas solo es posible con las que
  tengan API documentada; las notificaciones dependen de FCM y APNs; la
  publicación depende de la revisión de Google Play y App Store.
- **Calidad exigida por el cliente:** respuesta ≤ 2 s, disponibilidad del
  99,9 %, SUS > 80, índice de fallos < 1 % y cambios desplegados en ≤ 48 h.
- **Legales:** Ley 1581 de 2012 (datos personales) y Ley 576 de 2000
  (ejercicio de la medicina veterinaria).
- **Nivel de integridad:** la app maneja datos de salud de las mascotas y
  datos personales de los dueños, pero no toma decisiones clínicas: las
  consultas rápidas son orientación, no diagnóstico.

**Exclusiones.** Quedan fuera la compra de productos veterinarios, los
*wearables*, la telemedicina, los pagos, la integración con clínicas sin API,
la digitalización de historiales en papel, las plantillas de vacunación para
especies distintas de perros y gatos, y la operación y el mantenimiento
después de la aceptación final ([[04b-Declaracion-Alcance]], sección 4).

#### 1.1.3 Entregables del proyecto

| Entregable | Para quién | Fecha prevista | Medio de entrega |
|---|---|---|---|
| Incremento 1 aceptado (cuentas, mascotas y recordatorios) | Cliente | 22 abr 2027 (H2) | Versión de prueba en las tiendas + acta |
| Incremento 2 aceptado (historial, portal y consultas) | Cliente | 27 may 2027 (H3) | Versión de prueba + portal en pruebas + acta |
| Incremento 3 aceptado (integración con clínicas y cuidadores) | Cliente | 7 jul 2027 (H4) | Versión de prueba + acta |
| App VetReminder 1.0 publicada | Cliente y usuarios | 14 jul 2027 | Google Play y App Store |
| Portal veterinario en producción | Clínicas | 14 jul 2027 | Firebase Hosting |
| Código fuente, documentación técnica y manuales | Cliente | 19 jul 2027 (H5) | Repositorio de GitHub transferido al cliente |
| Capacitación a veterinarios y clínicas piloto | Clínicas | 12 jul 2027 | Sesiones prácticas y guía de una página |
| Informes de verificación de cada incremento | Cliente | Al cierre de cada incremento | Wiki del proyecto |
| Acta de aceptación final | Cliente | 19 jul 2027 (H5) | Documento firmado |

Entregables internos del equipo: línea base de requisitos (H1), arquitectura
(ACT-03), diseño detallado de cada incremento (ACT-06, ACT-11, ACT-17) y las
mediciones de los RNF que alimentan el proceso de medición.

#### 1.1.4 Resumen del cronograma y del presupuesto

**Cronograma.** El proyecto tiene 25 actividades (ACT-01 a ACT-25) agrupadas en
cinco hitos. La duración esperada de la ruta crítica es de 114 días hábiles,
con 8 días de colchón frente a los 122 disponibles y una probabilidad de
terminar a tiempo cercana al 97 %, que baja al 93 % si el cliente usa los 5 días
hábiles que tiene para firmar la aceptación final
([[06c-Cronograma-PERT-Ruta-Critica]]).

| Hito (Milestone) | Rama de la EDT | Fecha de cierre |
|---|---|---|
| H1 — Línea base técnica | 1.1.1, 1.2 | 2 mar 2027 |
| H2 — Incremento 1 | 1.3 | 22 abr 2027 |
| H3 — Incremento 2 | 1.4 | 27 may 2027 |
| H4 — Incremento 3 | 1.5 | 7 jul 2027 |
| H5 — Entrega final y cierre | 1.6, 1.1.5 | 19 jul 2027 |

**Esfuerzo y presupuesto.** El análisis de puntos de función da 252 PF
ajustados, unas 2.016 horas de construcción ([[06a-Intro-Estimacion]]). El
presupuesto se armó actividad por actividad, con 4.015 horas de personal
([[06b-Presupuesto-Curva-S]]):

| Concepto | Valor (COP) |
|---|---|
| Costo estimado (personal, servicios, licencias, equipos y pólizas) | 296.973.400 |
| Reserva de contingencia (riesgos identificados) | 22.580.000 |
| **Línea base de costo** | **319.553.400** |
| Reserva de gestión (5 %) | 15.977.670 |
| **Presupuesto total** | **335.531.070** |
| Valor del contrato (con utilidad del 15 % e IVA del 19 %) | 459.174.269 |

La curva S de 06b es el valor planificado contra el que se mide el avance
(secciones 6.3 y 6.4).

**Pagos.** El valor del contrato se paga por hitos, cada pago atado al acta
de aceptación del hito: 10 % de anticipo al firmar el acta de inicio, 10 % en
H1, 25 % en H2, 25 % en H3, 20 % en H4 y 10 % en la aceptación final (H5). Los
retrasos en la entrega de los hitos tienen penalizaciones, con
exoneraciones cuando la causa es del cliente o de un tercero. El detalle está
en las cláusulas quinta a octava de [[08b-Contrato]].

### 1.2 Evolución del plan

Este PMP es un documento vivo. Su versión inicial (1.0) entra en línea base
cuando el cliente y el líder del proyecto firman el contrato; desde entonces
toda modificación queda en el historial de la wiki, que hace las veces de
control de configuración del plan (proceso 6.3.5 de la ISO 12207).

- **Actualizaciones programadas:** al cierre de cada hito (H1 a H5) el líder
  revisa el plan y actualiza cronograma, riesgos y presupuesto con los datos
  reales.
- **Actualizaciones no programadas:** cuando se aprueba un cambio de alcance
  (sección 6.2), se materializa un riesgo o una desviación de la ruta crítica
  supera el colchón.
- **Cómo se controla:** cada cambio se hace con un commit que empieza por
  `PMP:` y explica el motivo; el historial de cambios de este documento
  resume cada versión.
- **Cómo se difunde:** cada nueva versión se anuncia en un issue del Project
  y se envía al cliente por correo con la lista de secciones cambiadas.

---

## 2. Referencias

| Documento | Identificación | Uso en este PMP |
|---|---|---|
| Enunciado «Aplicación de Recordatorios Veterinarios VetReminder» | Calidad de Software 2025-2, prof. Albeiro Espinosa Bedoya | Requisitos oficiales del producto |
| ISO/IEC/IEEE 12207:2017 *Software life cycle processes* | Primera edición, 2017 | Procesos del ciclo de vida y su *tailoring* |
| ISO/IEC/IEEE 16326:2009 *Project management* | Primera edición, 2009 | Estructura y contenido de este PMP |
| *Una Introducción a CMMI* (*white paper*, 2006), texto del curso | Resumen en español del CMMI v1.1 (Software Engineering Institute) | Áreas de proceso RD, PP, RSKM, VER, PPQA y PMC |
| BABOK v3 | IIBA, 2015 | Elicitación y clasificación de necesidades |
| Manual de prácticas de conteo de IFPUG | IFPUG | Análisis de puntos de función |
| Ley 1581 de 2012 | Congreso de Colombia | Tratamiento de datos personales |
| Ley 576 de 2000 | Congreso de Colombia | Ejercicio de la medicina veterinaria |
| WCAG 2.1 | W3C, 2018 | Accesibilidad (RNF-11) |
| ISO/IEC 25010:2011 *System and software quality models* | Primera edición, 2011 | Características y subcaracterísticas de calidad del producto y de calidad en uso ([[E2-01a-Seleccion-Caracteristicas]], [[E2-02a-Calidad-En-Uso]]) |
| ISO/IEC 25023:2016 *Measurement of system and software product quality* | Primera edición, 2016 | Medidas de calidad de producto de los issues `[MED-XX]` |
| ISO/IEC 25022:2016 *Measurement of quality in use* | Primera edición, 2016 | Medidas de calidad en uso ([[E2-02a-Calidad-En-Uso]]) |
| *The Goal Question Metric Approach* | V. Basili, G. Caldiera y H. D. Rombach, 1994 | Objetivo, preguntas y medidas de cada `[CAR-XX]` y de cada página de KPI |
| Wiki, Issues y Project «PMP — grupo-10» | github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10 | Detalle de cada sección, versionado en el historial |

**Desviaciones de las normas referenciadas.** La ISO 12207 y el CMMI se
adaptan (*tailoring*) al contexto académico; cada adaptación se justifica en
[[02a-Tailoring-Normativo-Requisitos]], [[04a-Tailoring-Normativo-Planificacion-Proyecto]],
[[05a-Intro-Gestion-Riesgos]], [[06a-Intro-Estimacion]] y las páginas 07c a 07e. Frente a la ISO 16326, este
PMP no tiene índice alfabético (ver sección 10) y la página de firmas queda
pendiente hasta la firma del contrato.

## 3. Definiciones

| Término | Definición |
|---|---|
| ACT-XX | Actividad del cronograma, registrada como issue con su análisis PERT y CPM. |
| APNs / FCM | Servicios de notificaciones push de Apple y de Google (Firebase Cloud Messaging). |
| CPM | Método de la ruta crítica. |
| EDT | Estructura de desglose del trabajo (WBS). |
| EI, EO, EQ, ILF, EIF | Tipos de función del análisis de puntos de función: entrada, salida y consulta externas; archivo lógico interno y de interfaz externa. |
| FPA / PF | Análisis de puntos de función / punto de función. |
| H1 a H5 | Hitos del proyecto, registrados como Milestones de GitHub. |
| INT-XX | Interfaz con un sistema externo ([[02e-Requisitos-Interfaz]]). |
| MOD-XX | Módulo del sistema; agrupa requisitos como sub-issues. |
| N-X / NI-XX | Necesidad del negocio / necesidad de un interesado. |
| PERT | Técnica de estimación con tres valores (optimista, más probable y pesimista). |
| RF / RNF | Requisito funcional / requisito no funcional. |
| RSG-XX | Riesgo del registro de riesgos. |
| SUS | *System Usability Scale*, cuestionario de usabilidad. |
| VAF | Factor de ajuste del valor en el análisis de puntos de función. |

## 4. Contexto del proyecto

### 4.1 Modelo de procesos

El proyecto sigue un ciclo de vida **incremental** de tres incrementos, con
los procesos seleccionados de la ISO/IEC/IEEE 12207:2017 en
[[03a-Mapa-Procesos-Caracterizacion]] y el modelo formal en
[[04c-Modelo-Ciclo-Vida]].

- **Inicio:** arranque y plan detallado (ACT-01), refinamiento de requisitos
  con clínicas piloto (ACT-02), arquitectura (ACT-03) y entorno con
  integración continua (ACT-04). Cierra en la **línea base técnica (H1)**.
- **Cada incremento** repite el mismo flujo: diseño detallado →
  implementación de los módulos en paralelo → integración y verificación →
  transición y validación con usuarios. El diseño del incremento siguiente
  empieza apenas termina la verificación del anterior.
- **Productos que fluyen entre actividades:** la línea base de requisitos
  alimenta el diseño; el código verificado alimenta la transición; el
  resultado de la validación (SUS, comentarios del piloto) entra como ajuste
  al incremento siguiente.
- **Revisiones y aprobaciones:** revisión entre pares en cada cambio de
  código; informe de verificación al cierre de cada incremento; acta de
  aceptación del cliente en cada hito.
- **Líneas base:** requisitos (H1) y producto de cada incremento (H2, H3, H4),
  etiquetados en el repositorio.
- **Terminación:** documentación, capacitación, publicación en las tiendas y
  aceptación final (ACT-22 a ACT-25), con el plan de cierre de la sección 6.7.

**Adaptación del modelo estándar.** El proyecto no parte de un modelo de
procesos de una organización; los procesos de la 12207 se seleccionan y
adaptan en 03a, con las omisiones justificadas allí (por ejemplo, 6.4.12
Operación y 6.4.13 Mantenimiento quedan fuera del plazo).

### 4.2 Plan de mejora de procesos

Al cierre de cada incremento, el equipo hace una reunión de retrospectiva de
una hora. Se revisan los defectos encontrados en la verificación, las
desviaciones de la ruta crítica y las no conformidades del aseguramiento de la
calidad, y se busca la causa raíz de los problemas que se repiten. Cada mejora
acordada se registra como issue y se aplica en el incremento siguiente si no
interrumpe el trabajo en curso.

**Mejora formal: ciclo PDCA.** Cuando un KPI de un proceso crítico cruza su
umbral de alerta ([[E2-03b-KPI-Verificacion]], [[E2-03c-KPI-Aseguramiento-Calidad]] y [[E2-03d-KPI-Evaluacion-Control]]),
el líder abre un ciclo PDCA: el valor observado es la línea base, el equipo
busca la causa raíz con un Ishikawa y los cinco porqués, prueba la acción como
piloto, mide de nuevo y estandariza lo que funcione en la caracterización del
proceso (07c a 07e) y en este PMP. Es la práctica de CMMI «Análisis y
resolución de causas de defectos/problemas (CAR)». El ciclo simulado está en
[[E2-04a-Ciclo-PDCA]].

**Mejora diaria: prácticas.** Entre ciclos, el equipo aplica las prácticas de
mejora continua de [[E2-05a-Practicas-Mejora-Continua]]; cada una está ligada
al KPI que busca mover.

**Brecha:** no hay una organización con un proceso de gestión del modelo de
ciclo de vida (6.2.1 de la 12207) ni un programa de mejora institucional; las
mejoras que excedan el proyecto se dejan como lecciones aprendidas en el
informe final (6.7).

### 4.3 Plan de infraestructura

| Recurso | Uso | Cuándo se establece |
|---|---|---|
| Repositorio, wiki, Issues, Projects y Actions de GitHub | Código, documentación, requisitos, riesgos, cronograma e integración continua | Antes de ACT-01 |
| Tres proyectos de Firebase (desarrollo, pruebas y producción) | Datos, autenticación, archivos, notificaciones y portal, separando pruebas de producción | ACT-04 |
| Cuentas de desarrollador de Google Play y Apple | Publicación de versiones de prueba y de la 1.0 | ACT-04 |
| Dispositivos Android e iOS de prueba | Verificación de notificaciones y rendimiento | ACT-04 |
| Computadores del equipo con el entorno de React Native | Desarrollo | ACT-04 |
| Herramientas de diseño (Figma u otra) | Prototipos y sistema de diseño accesible | ACT-05 |

El equipo trabaja de forma remota. La seguridad del acceso se controla con
cuentas personales, doble factor de autenticación en GitHub y Firebase, y
permisos mínimos por rol.

### 4.4 Métodos, herramientas y técnicas

- **Requisitos:** historias de usuario con criterios Dado/Cuando/Entonces;
  RNF con métrica y umbral; trazabilidad por ID entre necesidades,
  requisitos, actividades y riesgos.
- **Diseño:** prototipos navegables, pautas WCAG 2.1 y diagramas de
  arquitectura.
- **Construcción:** React Native (JavaScript/TypeScript) con el SDK de
  Firebase; revisión entre pares en cada *pull request*.
- **Pruebas:** pruebas unitarias, de integración, de carga y de seguridad;
  demostración en dispositivos reales ([[07c-Proceso-Verificacion]]).
- **Gestión:** análisis de puntos de función y Planning Poker para estimar;
  PERT y CPM para el cronograma; registro de riesgos en Issues; GitHub
  Projects para el seguimiento.
- **Documentación:** wiki del proyecto y diagramas en draw.io o SVG.

### 4.5 Plan de aceptación del producto

Cada incremento y la entrega final se aceptan con un **acta firmada** por el
representante del cliente y el líder del proyecto. Los criterios son
objetivos y ya están escritos en los requisitos:

- Cada RF del incremento cumple sus criterios de aceptación Dado/Cuando/Entonces.
- Cada RNF del incremento alcanza su umbral, por ejemplo respuesta ≤ 2 s en el
  95 % de las peticiones, índice de fallos < 1 % o SUS > 80.
- No quedan defectos abiertos de severidad alta.

**Métodos:** pruebas (funcionales, de carga y de seguridad), demostración con
los veterinarios de las clínicas piloto, análisis (disponibilidad frente al
acuerdo de servicio de Firebase) e inspección (código y documentación). La
evidencia es el informe de verificación ([[07c-Proceso-Verificacion]]) y los
resultados de la validación con usuarios. El acuerdo formal sobre estos
criterios se firma en el contrato ([[08b-Contrato]]).

La meta del 70 % de usuarios con mejor seguimiento se mide al año de
operación, después del cierre; por eso no es criterio de aceptación. Se
acepta, en cambio, que el instrumento para medirla quede instalado (O-9).

### 4.6 Organización del proyecto

#### 4.6.1 Interfaces externas

| Entidad externa | Relación con el proyecto |
|---|---|
| Cliente (adquirente) | Aprueba el PMP, el alcance y los cambios; acepta cada incremento; paga por hito. |
| Clínicas piloto y sus veterinarios | Validan requisitos y prototipos, participan en las validaciones y reciben capacitación. |
| Sistemas de gestión de las clínicas | Fuente de datos por API (INT-07). |
| Google (Firebase, FCM y Google Play) y Apple (APNs y App Store) | Proveedores de la plataforma, las notificaciones y la publicación. |
| Proveedor de correo transaccional | Envío de recordatorios y avisos por correo (INT-06). |
| Servicio de actualizaciones por aire | Publica las correcciones del código JavaScript sin esperar la revisión de las tiendas (INT-11, RNF-12). |
| Monitor externo de disponibilidad | Consulta el servicio cada minuto y da la medición de RNF-10 (INT-12). |

No hay organizaciones subcontratadas.

#### 4.6.2 Interfaces internas

El líder del proyecto coordina a cuatro frentes: desarrollo móvil (dos
personas), *backend* y Firebase (una persona), diseño UX/UI (medio tiempo) y
pruebas (una persona). Los procesos de soporte no tienen unidades separadas:
la gestión de la configuración la lleva el desarrollador *backend* con el
líder; la verificación, el analista de pruebas; y el aseguramiento de la
calidad, el líder con apoyo del analista, sin revisar su propio trabajo
([[07d-Proceso-Aseguramiento-Calidad]]). El equipo se comunica a diario por
mensajería y en una reunión semanal de seguimiento; las decisiones quedan en
los Issues.

#### 4.6.3 Autoridades y responsabilidades

R = responsable de ejecutar · A = aprueba · C = consultado. «Consultora» es el responsable de la consultora, por encima del líder.

| Actividad o proceso | Líder | Móvil | Backend | UX/UI | Pruebas | Cliente | Consultora |
|---|---|---|---|---|---|---|---|
| Planificación, evaluación y control | R, A | C | C | C | C | C | |
| Requisitos y cambios de alcance | R | C | C | C | C | A | |
| Arquitectura | A | C | R | C | C | | |
| Diseño detallado | A | R | R | R | C | | |
| Implementación | A | R | R | | | | |
| Integración y verificación | A | C | C | | R | | |
| Transición y validación | R | C | C | C | R | A | |
| Gestión de riesgos | R, A | C | C | C | C | C | |
| Gestión de la configuración | A | C | R | | | | |
| Aseguramiento de la calidad | R | | | | R | | A |
| Cierre del proyecto | R | C | C | C | C | A | |

En el aseguramiento de la calidad nadie audita su propio trabajo
([[07d-Proceso-Aseguramiento-Calidad]]): el líder audita al equipo y el
analista de pruebas audita los planes e informes del líder. Por eso aprueba el
responsable de la consultora, que recibe el resumen de no conformidades en
cada hito (GP 2.10) y es a quien se escalan las que no se resuelven.

---

## 5. Planificación del proyecto

Esta cláusula resume cómo se estimó, programó y presupuestó VetReminder. El
enfoque normativo es el *tailoring* de la ISO/IEC/IEEE 12207 6.3.1 b) y de
CMMI PP en [[06a-Intro-Estimacion]]. Según la ISO 16326 (5.5), esta cláusula
incluye los planes de inicio (5.1) y los planes de trabajo (5.2). Los planes de
evaluación y control están en la cláusula 6 y el de cierre en la 6.7.

### 5.1 Inicio del proyecto

#### 5.1.1 Plan de estimación

**Qué se estimó y con qué técnica.**

| Magnitud | Técnica | Resultado | Detalle |
|---|---|---|---|
| Tamaño del producto | Análisis de Puntos de Función (IFPUG) sobre los 42 RF | 252 PF ajustados (223 sin ajustar × VAF 1,13) | [[06a-Intro-Estimacion]] y [fpa-vetreminder.xlsx](archivos/fpa-vetreminder.xlsx) |
| Esfuerzo de construcción | PF × productividad de 8 h/PF | 2.016 horas; el reparto por incremento está en 06a | [[06a-Intro-Estimacion]] |
| Esfuerzo por historia | Planning Poker con cartas 1, 2, 3, 5, 8, 13 y 21 | Pendiente (T22): su resultado se registra en la tabla resumen de 06a y se compara con el FPA | [[06a-Intro-Estimacion]] |
| Duración | PERT de tres puntos (O, M, P) por actividad y ruta crítica (CPM) | 114 días hábiles en la ruta crítica | [[06c-Cronograma-PERT-Ruta-Critica]] |
| Costo | Horas por rol × tarifa, más servicios y reservas | Presupuesto total y curva S | [[06b-Presupuesto-Curva-S]] |

**Base de la estimación.** La EDT de [[04b-Declaracion-Alcance]], la línea
base de requisitos (Issues de MOD-00 a MOD-07) y el equipo de ejecución de la
sección 5.1.2. La productividad de 8 h/PF es un supuesto, porque la
consultora no tiene datos históricos propios.

**Nivel de confianza.** Con σ = 4,15 días, la probabilidad de terminar la ruta
crítica dentro de los 122 días hábiles disponibles es del 97 %. La duración con
95 % de confianza es de 120,8 días. Si el cliente usa los 5 días de la
aceptación final, la probabilidad baja al 93 %. En esfuerzo, el dato más sensible es la
productividad: con 12 h/PF, el esfuerzo sube a unas 3.000 horas. Cuando
esté el Planning Poker, su diferencia con el FPA será otra medida de la
incertidumbre que deja no tener datos históricos.

**Reestimación.**
- **Al cierre de cada hito (H1 a H5):** se recalcula la red PERT con las
  duraciones reales y se reemplaza la productividad supuesta por la real
  (horas reales ÷ PF entregados en el incremento). La probabilidad de cumplir
  se vuelve a calcular y se informa en la revisión de hito.
- **Cada mes:** se actualiza la proyección del costo final (EAC) con el valor
  ganado (sección 6.4).
- **Con cada cambio aprobado:** se recalculan los PF de las funciones
  afectadas en la hoja del FPA (sección 6.1).

#### 5.1.2 Plan de personal

El proyecto lo ejecuta personal de planta de la consultora. No se contrata
personal nuevo ni se aloja personal del cliente. Las clínicas piloto
participan en sesiones puntuales (ACT-02, ACT-10, ACT-16 y ACT-21), sin
formar parte del equipo.

| Rol | Cantidad y dedicación | Cuándo se necesita | Qué hace en cada fase |
|---|---|---|---|
| Líder del proyecto | 1 persona, medio tiempo | S1 a S25 | Planificación, seguimiento semanal, riesgos, relación con el cliente, aseguramiento de la calidad |
| Desarrollador móvil React Native | 2 personas, tiempo completo | S2 a S25 | Apoyo en requisitos y arquitectura (H1); implementación de la app (H2 a H4); publicación (H5) |
| Desarrollador *backend* Firebase | 1 persona, tiempo completo | S2 a S25 | Arquitectura y entorno (H1); reglas de seguridad, funciones en la nube y conector con clínicas (H2 a H4); entrega de la infraestructura (H5) |
| Diseñador UX/UI | 1 persona, medio tiempo | S2 a S24 | Prototipos y sistema de diseño accesible (H1); diseño detallado de cada incremento; apoyo en las pruebas SUS |
| Analista de pruebas | 1 persona, tiempo completo | S2 a S25 | Criterios de verificación (H1); verificación de cada incremento; pruebas de sistema (H4) |

Total: 5 personas equivalentes de tiempo completo. Es la capacidad que se
comparó con el esfuerzo estimado en [[06a-Intro-Estimacion]] (4.880 horas
disponibles frente a 2.016 de construcción). Con la gestión, los requisitos, la
transición y la publicación, el presupuesto asigna 4.015 horas, el 82 % de la
capacidad ([[06b-Presupuesto-Curva-S]]). En S1 solo trabaja el líder (ACT-01).
Si alguien sale del proyecto
(RSG-13), su reemplazo sale del personal de planta y recibe la inducción de
la sección 5.1.4.

#### 5.1.3 Plan de adquisición de recursos

| Recurso | Se adquiere | Se libera | Responsable |
|---|---|---|---|
| Organización y repositorio en GitHub | Antes de ACT-01 | Se transfiere al cliente en ACT-25 | Líder |
| Cuentas de Apple Developer Program y Google Play Console **a nombre del cliente** | Solicitud en S1, lista antes de ACT-04 | Quedan del cliente | Cliente, con apoyo del líder |
| Tres proyectos de Firebase (desarrollo, pruebas y producción) | ACT-04 (S4–S5) | Desarrollo y pruebas se cierran en ACT-25; producción se transfiere al cliente | *Backend* |
| Dominio del proyecto | ACT-04 | Se transfiere al cliente en ACT-25 | *Backend* |
| Servicio de correo transaccional (INT-06) | Antes de ACT-08 (S6) | Se transfiere al cliente en ACT-25 | *Backend* |
| Servicio de actualizaciones por aire (INT-11), plan gratuito supuesto | Antes de ACT-10 (S11) | Se transfiere al cliente en ACT-25 | *Backend* |
| Dispositivos de prueba (2 Android y 2 iPhone) | ACT-04 | Vuelven al inventario de la consultora en ACT-25 | Analista de pruebas |
| Herramienta de diseño (Figma u otra) | ACT-05 (S3) | Al cerrar ACT-17 | UX/UI |
| Herramienta de pruebas de carga y monitor externo de disponibilidad | Antes de ACT-09 (S10) | Al cerrar ACT-20 | Analista de pruebas |
| Credenciales de prueba de las APIs de las clínicas | Antes de que termine ACT-17 (S17) | Al cerrar ACT-20 | Cliente y clínicas piloto |

**Por qué las cuentas de las tiendas van a nombre del cliente.** Si la app se
publica con la cuenta de la consultora, hay que transferirla después, y eso
pone en riesgo ACT-24, que está en la ruta crítica (RSG-15). Las cuentas de
organización exigen verificar la identidad de la empresa, lo que puede tardar
varias semanas. Por eso se solicitan en la primera semana y no en ACT-04.

**Restricciones.** El costo de Firebase depende del uso (RSG-09). Las
credenciales de las clínicas no dependen del equipo: si no llegan a tiempo,
se aplica el control de cambios del contrato ([[08b-Contrato]]).

#### 5.1.4 Plan de capacitación del personal

Se supone un equipo con experiencia en React Native y Firebase (por eso CMMI
PP SP 2.5 no se aplicó en 06a). La capacitación cubre lo que el equipo no trae
de otros proyectos: el dominio veterinario, la ley de datos personales y la
accesibilidad.

| Capacitación | Quiénes | Cuándo | Método | Criterio de entrada → salida |
|---|---|---|---|---|
| Inducción al dominio: vacunas, chequeos, tratamientos y vocabulario de las clínicas | Todo el equipo (6) | S2, dentro de ACT-02 (4 h) | Charla de un veterinario de una clínica piloto | Estar asignado al proyecto → participar en el refinamiento de requisitos |
| Tratamiento de datos personales (Ley 1581 de 2012) | Todo el equipo (6) | S2, al iniciar ACT-02 (2 h) | Sesión con el líder y lectura guiada | Ninguno → firma del compromiso de confidencialidad |
| Accesibilidad (WCAG 2.1) en apps móviles | UX/UI y desarrolladores móviles (3) | S3, antes de ACT-05 (4 h) | Taller práctico | Ninguno → aplicar la lista de chequeo de accesibilidad a un prototipo |
| Herramientas y flujo del proyecto (Issues, Project, revisión de *pull requests*) | Todo el equipo (6) | S2, al iniciar ACT-02 (2 h) | Mentoría del líder | Ninguno → primer *pull request* revisado y aprobado |
| Inducción de un reemplazo por rotación (RSG-13) | Quien entre | Cuando ocurra (2 días) | Mentoría de un par del mismo rol | Asignación → cerrar una tarea de su actividad con revisión |

La capacitación a los veterinarios y a las clínicas (ACT-23) no es de este
plan: es un entregable del producto (cláusula 7).

### 5.2 Planes de trabajo del proyecto

#### 5.2.1 Actividades de trabajo

Las actividades salen de la EDT de [[04b-Declaracion-Alcance]]. El paquete
1.1.1 y cada paquete de las ramas 1.2 a 1.6 son una actividad `[ACT-XX]` (25 en
total), registrada como issue con el formulario «Actividad de cronograma». Cada
issue dice sus predecesoras, sus estimaciones O, M y P, su paquete de la EDT, su
hito y si es crítica. Los paquetes 1.1.2 a 1.1.4 (seguimiento, riesgos,
configuración y calidad) son esfuerzo continuo de gestión y el 1.1.5 (cierre y
lecciones aprendidas) se hace al final, en las fechas de ACT-25. Ninguno de los
cuatro entra a la red: se costean aparte, en la línea GC.

La descomposición es más fina donde hay más riesgo. Las cuatro actividades de
más de 10 días (ACT-07, ACT-08, ACT-13 y ACT-18) se siguen por los RF que
implementan, porque concentran la incertidumbre de la ruta crítica: el motor
de recordatorios (ACT-08) y el conector con las clínicas (ACT-18) son las
actividades críticas con mayor σ (1,83 y 1,67 días).

#### 5.2.2 Asignación del cronograma

La red PERT/CPM está en [[06c-Cronograma-PERT-Ruta-Critica]] y el Gantt que
se gestiona es la vista «Roadmap» del Project, agrupada por Milestone.

- **Ruta crítica:** ACT-01 → 02 → 03 → 04 → 06 → 08 → 09 → 11 → 13 → 15 → 17
  → 18 → 20 → 21 → 24 → 25. Son 114 días hábiles, con fin esperado el 19 de
  julio de 2027 y 8 días de colchón hasta el 30 de julio.
- **Trabajo en paralelo:** el sistema de diseño (ACT-05) corre junto con la
  arquitectura (ACT-03) y el comienzo del entorno (ACT-04). Dentro de cada
  incremento, los módulos se programan en paralelo. El diseño del incremento
  siguiente empieza cuando termina la verificación del anterior, en paralelo
  con su transición. Su **integración** (ACT-15 y ACT-20) no empieza sin el
  acta del anterior; con los 5 días del cliente, ese acta llega con 7,5 y 7
  días de margen (06c, sección 4).
- **Restricciones externas:** los 8 festivos de Colombia del periodo, las
  credenciales de las APIs de las clínicas (ACT-18), la revisión de Google Play
  y App Store (ACT-24) y la disponibilidad de las clínicas piloto para las
  validaciones (ACT-10, ACT-16 y ACT-21).
- **Hitos con indicadores objetivos:** H1 a H5 (tabla de la sección 1.1.4).
  Cada uno se cumple con el acta de aceptación firmada y los RNF del
  incremento verificados ([[07c-Proceso-Verificacion]]).

#### 5.2.3 Asignación de recursos

Dedicación de cada rol en cada actividad, en personas equivalentes a tiempo
completo (FTE). Son los mismos valores con los que se calcula el costo en
[[06b-Presupuesto-Curva-S]] (tabla 2). Cuando dos actividades corren en
paralelo, el rol se reparte entre ellas: en ningún momento se asignan más de 2
desarrolladores móviles, 1 *backend*, 0,5 de UX/UI y 1 analista de pruebas. El
líder trabaja medio tiempo en todo el proyecto (línea GC) y es el único en
ACT-01.

| Actividad | Móvil | *Backend* | UX/UI | Pruebas | Otros recursos |
|---|---|---|---|---|---|
| ACT-01 Arranque del proyecto y plan detallado | — | — | — | — | GitHub |
| ACT-02 Refinamiento y validación de requisitos con clínicas piloto | 2 | 1 | 0,5 | 1 | Clínicas piloto |
| ACT-03 Definición de la arquitectura | 1 | 1 | — | 1 | — |
| ACT-04 Entorno de desarrollo, Firebase y CI/CD | 1 | 1 | — | 1 | Firebase, dominio, cuentas de las tiendas, dispositivos |
| ACT-05 Sistema de diseño accesible y prototipos base | 1 | — | 0,5 | — | Herramienta de diseño |
| ACT-06 Diseño detallado del incremento 1 | 2 | 1 | 0,5 | 1 | Herramienta de diseño |
| ACT-07 Implementación de MOD-01 Cuentas y MOD-02 Mascotas | 1 | — | 0,25 | 0,5 | Firebase de desarrollo |
| ACT-08 Implementación de MOD-04 Recordatorios, push y correo | 1 | 1 | 0,25 | 0,5 | Firebase de desarrollo, correo, dispositivos |
| ACT-09 Integración y verificación del incremento 1 | 2 | 1 | — | 1 | Firebase de pruebas, dispositivos, herramienta de carga, monitor de disponibilidad |
| ACT-10 Transición y validación del incremento 1 (piloto y SUS) | 1 | — | 0,25 | 1 | Clínicas piloto, encuesta SUS |
| ACT-11 Diseño detallado del incremento 2 | 1 | 1 | 0,25 | — | Herramienta de diseño |
| ACT-12 Implementación de MOD-03 Historial médico | 0,5 | 0,25 | — | 0,25 | Firebase de desarrollo |
| ACT-13 Implementación de MOD-05 Portal veterinario | 1 | 0,5 | 0,25 | 0,5 | Firebase de desarrollo |
| ACT-14 Implementación de MOD-06 Consultas rápidas | 0,5 | 0,25 | 0,25 | 0,25 | Firebase de desarrollo |
| ACT-15 Integración y verificación del incremento 2 | 2 | 1 | — | 1 | Firebase de pruebas, dispositivos, herramienta de carga, monitor de disponibilidad |
| ACT-16 Transición y validación del incremento 2 | 1 | — | 0,25 | 1 | Clínicas piloto, encuesta SUS |
| ACT-17 Diseño detallado del incremento 3 y acuerdos técnicos con clínicas | 1 | 1 | 0,25 | — | Herramienta de diseño |
| ACT-18 Conector con los sistemas de las clínicas (INT-07) | 1 | 1 | — | 0,5 | APIs de las clínicas |
| ACT-19 Implementación de MOD-07 Cuidadores compartidos | 1 | — | 0,5 | 0,5 | Firebase de desarrollo |
| ACT-20 Integración y pruebas de sistema | 2 | 1 | — | 1 | Firebase de pruebas, dispositivos, herramienta de carga, monitor de disponibilidad |
| ACT-21 Transición y validación del incremento 3 | 1 | 0,5 | 0,25 | 1 | Clínicas piloto, encuesta SUS |
| ACT-22 Documentación y manuales | 1 | 0,5 | 0,25 | — | — |
| ACT-23 Capacitación a veterinarios y clínicas | — | — | 0,25 | 0,5 | — |
| ACT-24 Publicación de la versión 1.0 en Google Play y App Store | 2 | 1 | — | 0,5 | Cuentas de las tiendas |
| ACT-25 Aceptación final y cierre del proyecto | 1 | 1 | — | 0,5 | Repositorio y Firebase de producción |

#### 5.2.4 Asignación del presupuesto

El presupuesto se arma actividad por actividad, con una línea por tipo de
recurso, en la hoja de [[06b-Presupuesto-Curva-S]]:

- **Personal:** horas de cada rol en la actividad × tarifa del rol.
- **Servicios y licencias:** Firebase (pago por uso), correo transaccional,
  dominio, herramientas de diseño y de carga y monitor de disponibilidad,
  asignados a las actividades donde se usan.
- **Pólizas y pilotos:** pólizas del contrato, inducción al dominio e incentivos
  de las validaciones con usuarios.
- **Equipos:** dispositivos de prueba, costeados por uso en el periodo.
- **Gestión del líder (1.1.2 a 1.1.5, línea GC):** medio tiempo repartido por
  semana.
- **Reservas:** la reserva de contingencia sale de los riesgos del registro
  (probabilidad × impacto en dinero) y la de gestión es un porcentaje para
  imprevistos. Línea base = costo + contingencia; presupuesto total = línea
  base + reserva de gestión.

Las cuentas de Apple Developer Program y Google Play Console no entran al
presupuesto: las abre y las paga el cliente (sección 5.1.3).

Las cifras por actividad, las reservas y la curva S están en
[[06b-Presupuesto-Curva-S]] y en su hoja de cálculo; el total se resume en la
sección 1.1.4. El costo por hito de las actividades es de COP 38,7 millones en
H1, 69,8 en H2, 53,2 en H3, 56,5 en H4 y 20,2 en H5, más la gestión continua
del líder (COP 50,2 millones) y los otros costos (COP 8,4 millones), que se
reparten en todo el proyecto.

#### 5.2.5 Plan de adquisiciones

No hay subcontratos (sección 6.6). Solo se compran servicios y licencias
estándar, con órdenes de compra de la consultora o, en el caso de las cuentas
de las tiendas, directamente por el cliente.

| Bien o servicio | Tipo de contrato | Quién lo compra | Fecha límite | Anticipación necesaria |
|---|---|---|---|---|
| Apple Developer Program (organización) | Suscripción anual | Cliente | Antes de ACT-04 (25 feb 2027) | Varias semanas, por la verificación de la empresa: se solicita en S1 |
| Google Play Console (organización) | Pago único | Cliente | Antes de ACT-04 (25 feb 2027) | Varios días, por la verificación de identidad: se solicita en S1 |
| Firebase, plan de pago por uso | Pago por uso con alerta de presupuesto | Consultora (*backend*) | Antes de ACT-04 | 1 día |
| Dominio del proyecto | Suscripción anual | Consultora (*backend*) | En ACT-04 (25 feb 2027) | 1 día |
| Correo transaccional | Suscripción mensual | Consultora (*backend*) | Antes de ACT-08 (10 mar 2027) | 1 semana, por la verificación del dominio |
| Actualizaciones por aire | Plan gratuito supuesto durante los pilotos | Consultora (*backend*) | Antes de ACT-10 (15 abr 2027) | 1 día |
| Dispositivos de prueba | Préstamo del inventario | Consultora (analista de pruebas) | En ACT-04 (25 feb 2027) | 1 semana |
| Herramienta de diseño | Suscripción mensual por usuario | Consultora (UX/UI) | Antes de ACT-05 (17 feb 2027) | 1 día |
| Herramienta de carga y monitor de disponibilidad | Suscripción mensual | Consultora (analista de pruebas) | Antes de ACT-09 (5 abr 2027) | 1 día |

---

## 6. Evaluación y control del proyecto

### 6.1 Plan de gestión de requisitos

**Línea base.** Los requisitos del producto son los Issues de los módulos
MOD-00 a MOD-07 (42 RF y 17 RNF), aprobados en el hito H1. Cada requisito
tiene su origen (necesidad, actor o interfaz) en el campo de trazabilidad.

**Cómo se mide y se reporta.** En el seguimiento semanal se informa cuántos
requisitos hay en la línea base, cuántos cambios se solicitaron y aprobaron y
cuántos requisitos están verificados. Un número alto de cambios en un módulo
es una señal temprana de requisitos ambiguos (RSG-01).

**Cómo se controlan los cambios.** Nadie edita un requisito de la línea base
directamente. Quien detecta la necesidad abre un issue de solicitud de cambio
que enlaza el requisito afectado. El cambio sigue el procedimiento de la
sección 6.2 y, si se aprueba, se actualiza el issue del requisito dejando
constancia de la versión anterior en su historial.

**Análisis de impacto.** Para cada solicitud se evalúa:
- **Alcance y calidad:** qué otros requisitos, módulos e interfaces cambian,
  siguiendo la trazabilidad por ID.
- **Tamaño y esfuerzo:** se recalculan los puntos de función de las funciones
  afectadas en la hoja del FPA y se convierten a horas.
- **Cronograma:** si la actividad afectada está en la ruta crítica, cuántos
  días consume del colchón ([[06c-Cronograma-PERT-Ruta-Critica]]).
- **Presupuesto, recursos y riesgos:** costo de las horas adicionales,
  persona que lo absorbe y riesgos nuevos o que cambian.

**Técnicas.** Trazabilidad por ID, prototipos navegables para aclarar
requisitos dudosos antes de construirlos (ACT-05), análisis de impacto y
revisión de los requisitos con las clínicas piloto (ACT-02).

### 6.2 Plan de control de cambios de alcance

**Cómo se detecta trabajo fuera de alcance.** El alcance está declarado en
[[04b-Declaracion-Alcance]], con una lista explícita de lo que no entra. Toda
tarea o solicitud se compara con esa lista y con la EDT: si no corresponde a
un paquete de trabajo ni a un requisito de la línea base, está fuera de
alcance. Las fuentes más probables son las clínicas y el cliente durante los
pilotos (RSG-03).

**Qué se hace cuando aparece.**

| Paso | Qué se hace | Responsable |
|---|---|---|
| 1. Registrar | Se abre un issue de solicitud de cambio con la descripción y quién la pide. Ningún trabajo empieza antes de la aprobación. | Quien detecta la solicitud |
| 2. Evaluar | Se hace el análisis de impacto de la sección 6.1 sobre alcance, esfuerzo, cronograma, presupuesto y riesgos. | Líder del proyecto |
| 3. Decidir | El cliente aprueba o rechaza por escrito. Si el cambio supera 3 días hábiles, el cliente elige retirar una funcionalidad de igual tamaño o ampliar plazo y valor por otrosí, que paga él ([[08b-Contrato]]). Solo los cambios menores se absorben con la reserva de gestión, mientras alcance. | Cliente |
| 4. Actualizar | Si se aprueba, se actualizan los requisitos, la EDT, el cronograma, el presupuesto y este PMP (nueva versión, sección 1.2). | Líder del proyecto |
| 5. Comunicar | Se informa al equipo en el Project y al cliente con la nueva versión del plan. | Líder del proyecto |

Las solicitudes rechazadas quedan en una lista de mejoras para versiones
posteriores a la 1.0. El procedimiento contractual equivalente está en
[[08b-Contrato]].

### 6.3 Plan de control del cronograma

Este plan aplica el proceso 6.3.2 Evaluación y control del proyecto,
caracterizado en [[07e-Proceso-Evaluacion-Control]]. Como recomienda la
ISO 16326 (5.6.3), el avance se mide con **valor ganado** y los hitos con
criterios objetivos.

**Cómo se mide el avance.**
- **Actividades:** cada `[ACT-XX]` tiene estado en el Project (pendiente, en
  curso, terminada) y fechas de inicio y fin. Una actividad solo cuenta como
  terminada cuando su issue se cierra con sus productos entregados.
- **Actividades largas** (más de 10 días: ACT-07, ACT-08, ACT-13 y ACT-18): el
  avance es la fracción de sus RF con código integrado y pruebas unitarias
  aprobadas. Así no se depende de porcentajes estimados a ojo.
- **Las demás actividades:** el avance es la fracción de los productos de su
  paquete de la EDT que ya se aprobaron, según la lista de chequeo del issue.
  La gestión del líder (GC) es esfuerzo continuo y su EV es igual a su PV. Los
  otros costos se ganan con la actividad en la que se usan.
- **Hitos:** se cumplen con el acta de aceptación firmada, los RNF del
  incremento verificados y ningún defecto abierto de severidad alta.

**Cómo se compara con el plan.** Cada viernes, el líder calcula:
- La variación del cronograma y el índice de desempeño: SV = EV − PV y
  SPI = EV / PV, con el valor planificado de la curva S de
  [[06b-Presupuesto-Curva-S]].
- El retraso acumulado de la ruta crítica, comparando el fin real de cada
  actividad crítica con su LF de [[06c-Cronograma-PERT-Ruta-Critica]].
- El consumo del colchón de 8 días frente al avance de la ruta crítica.
- Las holguras de las actividades no críticas con poco margen (ACT-05,
  ACT-07, ACT-12, ACT-14, ACT-19, ACT-22 y ACT-23). Si una se retrasa más
  que su holgura menos un día, se trata como crítica.
- Los días que el cliente lleva con cada acta. Las de H2 y H3 se comparan con el
  inicio de ACT-15 y ACT-20; la de H5 puede consumir hasta 1,8 días de colchón
  (06c, sección 4), así que su fecha se acuerda desde que se entrega H4.

**Corte de mitad de semana.** En las actividades críticas de más de 10 días
(ACT-07, ACT-08, ACT-13 y ACT-18), el líder hace además un corte de 15
minutos los miércoles: RF integrados, RF reabiertos y retraso proyectado. Así
un bloqueo o un retrabajo que aparece a comienzos de semana no espera hasta el
viernes para verse.

**Indicadores del informe semanal.** El informe lleva los KPI de
[[E2-03d-KPI-Evaluacion-Control]]: el SPI (KPI-1) y, **junto a él**, el índice
de consumo del colchón (KPI-2 = colchón consumido ÷ avance de la ruta
crítica, meta ≤ 0,8, alerta > 1,0). El SPI solo no basta: el valor ganado de
las actividades no críticas puede tapar el retraso de una crítica. Las dos
reglas salen del ciclo PDCA de [[E2-04a-Ciclo-PDCA]], donde el SPI estaba en
verde (0,96) mientras el KPI-2 llegaba a 1,20 en ACT-13.

**Cuándo se actúa.**

| Zona | Condición | Acción |
|---|---|---|
| Verde | SPI ≥ 0,95 y el colchón consumido (%) no supera el avance de la ruta crítica (%) | Ninguna. Se informa en el reporte semanal. |
| Amarilla | SPI entre 0,90 y 0,95, o el colchón se consume más rápido que el avance | Plan de recuperación en la semana sin mover los hitos: reasignar personas de actividades no críticas, adelantar trabajo en paralelo o acotar detalles de diseño. Se registra como issue y se avisa al cliente. |
| Roja | SPI < 0,90, quedan menos de 3 días de colchón o la probabilidad de cumplir baja del 80 % | Replanificación: se recalcula la red PERT y se propone al cliente reducir alcance de baja prioridad, sumar personal o tramitar un cambio de plazo según [[08b-Contrato]]. Se activa el plan de RSG-12. |

El colchón solo se consume con autorización del líder y cada consumo queda
registrado en el informe semanal con su causa. Si la causa es del cliente o de
un tercero (por ejemplo, credenciales de las APIs que no llegan), se tramita
como cambio y no se descuenta del colchón del equipo.

**Herramientas.** Vista «Roadmap» del Project, hoja del cronograma
([cronograma-pert-vetreminder.xlsx](archivos/cronograma-pert-vetreminder.xlsx))
actualizada con las fechas reales, registro semanal de horas e informe semanal
al cliente. Al cierre de cada hito se hace la revisión de cumplimiento con el
cliente (CMMI PMC SP 1.7) y se recalcula la probabilidad de cumplir
(sección 5.1.1).

### 6.4 Plan de control del presupuesto

**Cómo se mide el costo del trabajo hecho.**
- **Personal:** cada persona registra sus horas por actividad cada semana. El
  costo real es horas × tarifa del rol.
- **Servicios:** las facturas mensuales de Firebase, correo, dominio y
  herramientas se asignan a las actividades que los usaron.
- **Valor ganado:** PV sale de la curva S de [[06b-Presupuesto-Curva-S]]; EV es
  el presupuesto de lo terminado, medido con las mismas reglas objetivas de la
  sección 6.3; AC es el costo real. Con ellos se calculan CV = EV − AC,
  CPI = EV / AC y la proyección del costo final EAC = BAC ÷ CPI, donde el BAC es
  el costo estimado de la curva S (COP 296.973.400), sin reservas.

**Intervalos de reporte.**
- **Semanal:** horas y CPI dentro del informe semanal de seguimiento.
- **Mensual:** informe de costos al cliente el último día hábil de cada mes,
  con PV, EV, AC, CPI y EAC, y la curva S real sobre la planificada.
- **En cada hito:** cierre de costos del incremento, para comparar lo gastado con
  lo planificado. El pago del hito no depende de ese cierre sino del acta: el
  contrato es de precio fijo ([[08b-Contrato]]).

**Cuándo se actúa.**

| Zona | Condición | Acción |
|---|---|---|
| Verde | CPI ≥ 0,95 | Ninguna. |
| Amarilla | CPI entre 0,90 y 0,95 | Se analiza la causa por actividad y rol, se ajusta la asignación y se revisa la productividad usada en la estimación (sección 5.1.1). |
| Roja | CPI < 0,90, o EAC mayor que la línea base de costo (COP 319.553.400, que ya incluye la contingencia) | Se presenta al responsable de la consultora y al cliente (CMMI GP 2.10): se usa la reserva de gestión, se asume con la utilidad o se negocia alcance según el control de cambios. |

**Uso de las reservas.**
- **Contingencia:** solo cuando se materializa un riesgo del registro. La
  autoriza el líder y el gasto se registra contra el issue `[RSG-XX]`
  correspondiente.
- **Gestión:** para imprevistos que no estaban en el registro y para los
  cambios menores que el contrato permite absorber (hasta 3 días hábiles de
  trabajo). La autoriza el responsable de la consultora.
- **Sobrecosto que no cubre ninguna reserva:** lo asume la consultora con su
  utilidad, porque el precio es fijo. Solo se cobra al cliente, por otrosí, si
  viene de un cambio aprobado o de una causa suya.

**Herramientas.** La hoja del presupuesto de 06b, con columnas de PV, EV y AC
por semana. Además, una alerta de presupuesto en la facturación de Firebase al
50 %, 90 % y 100 % del gasto mensual previsto, porque el costo de la nube crece
con el número de usuarios y de recordatorios (RSG-09).

### 6.5 Plan de aseguramiento de la calidad

Este plan aplica el proceso 6.3.8 Aseguramiento de la calidad, caracterizado
en [[07d-Proceso-Aseguramiento-Calidad]]. Según la ISO 16326 (5.6.5), dice con
qué mecanismos se mide y controla la calidad de los procesos de trabajo y de
sus productos.

**Mecanismos.**

| Mecanismo | Sobre qué | Cuándo | Responsable | Evidencia |
|---|---|---|---|---|
| Revisión entre pares | Cada *pull request* | Continua | Un desarrollador distinto del autor | Aprobación en GitHub |
| Verificación | RF y RNF del incremento | ACT-09, ACT-15 y ACT-20 | Analista de pruebas | Informe de verificación ([[07c-Proceso-Verificacion]]) |
| Validación con usuarios | Incremento completo, SUS | ACT-10, ACT-16 y ACT-21 | Líder y analista de pruebas | Resultados del piloto y encuesta SUS |
| Auditoría de producto | Requisitos, prototipos, consentimiento y reglas de seguridad, avisos legales de las consultas, ficha de las tiendas | Tabla de momentos de 07d | Líder (el analista audita el trabajo del líder) | Issue con el label `calidad` y lista de chequeo |
| Auditoría de proceso | Revisión entre pares, control de cambios, gestión de riesgos y verificación | Cierre de cada incremento | Líder | Issue `calidad` |
| Revisión conjunta | Avance, riesgos y no conformidades | Cada hito | Líder y cliente | Acta de aceptación del hito |

**Calidad del producto y de los procesos.** Además de los mecanismos
anteriores, el aseguramiento de la calidad sigue dos planes de medición de la
Entrega 2 (detalle en 8.7):

- *Producto:* los issues `[CAR-XX]` y sus medidas `[MED-XX]` (ISO/IEC 25010 y
  25023), en la vista «Plan de Medición» del Project. Cada medida dice qué se
  cuenta, de dónde sale el dato, en qué actividad se mide y su umbral.
- *Procesos críticos:* los KPI de 6.4.9 Verificación, 6.3.8 Aseguramiento de
  la calidad y 6.3.2 Evaluación y control ([[E2-03b-KPI-Verificacion]],
  [[E2-03c-KPI-Aseguramiento-Calidad]] y [[E2-03d-KPI-Evaluacion-Control]]). Un KPI en su umbral de alerta abre un ciclo PDCA (4.2).

**Criterios.** Los mismos de la aceptación (sección 4.5): criterios
Dado/Cuando/Entonces de los RF, umbrales de los RNF y ningún defecto abierto
de severidad alta. Las no conformidades se clasifican en altas (bloquean el
cierre del incremento), medias (se corrigen en el incremento siguiente) y
observaciones.

**Proveedores.** La norma pide evaluar y controlar a los proveedores. El
proyecto no tiene subcontratistas (6.6). A los servicios comerciales
(Firebase, Google, Apple y el correo) se les controla el acuerdo de servicio
con el monitor externo de disponibilidad (RNF-10) y la página de estado del
proveedor, como pide la exoneración de RSG-08 en [[08b-Contrato]].

**Evaluación del proceso.** Las retrospectivas de cada incremento (4.2) revisan
los hallazgos por tipo y proponen mejoras. No hay una evaluación formal del
proceso con un modelo externo; esa es parte de la brecha de 4.2.

### 6.6 Plan de gestión de subcontratistas

**Brecha (no aplica):** el proyecto no subcontrata trabajo. Los proveedores
externos (Firebase, Google, Apple y el servicio de correo) son servicios
comerciales que se contratan por suscripción y se gestionan como interfaces
externas (4.6.1) y como riesgos (RSG-11, RSG-15), no como subcontratistas.

### 6.7 Plan de cierre del proyecto

El cierre ocurre en ACT-25 (aceptación final y cierre, 14 al 19 de julio de
2027) y sigue estos pasos:

1. **Aceptación final:** el cliente firma el acta de aceptación de la versión
   1.0 con los informes de verificación y validación (sección 4.5).
2. **Entrega al cliente:** se transfiere el repositorio, los proyectos de
   Firebase de producción, las cuentas de las tiendas y la documentación, y se
   entrega configurado el instrumento para medir la meta del 70 % (O-9).
3. **Archivo:** se etiqueta la versión final en el repositorio, se exporta la
   wiki y el Project, y se respaldan las bases de datos de pruebas y los
   informes. Los datos personales de los pilotos se eliminan o anonimizan
   según la Ley 1581.
4. **Reasignación del personal:** cada integrante termina sus actividades
   abiertas, documenta lo pendiente y se libera para otros proyectos de la
   consultora en la semana del 19 de julio.
5. **Reunión de cierre (*post-mortem*):** dos horas con todo el equipo para
   revisar qué funcionó y qué no en estimación, ruta crítica, riesgos y
   calidad.
6. **Informe final:** compara los objetivos O-1 a O-9 con lo logrado, el
   cronograma y el presupuesto planificados con los reales, los riesgos que se
   materializaron y las lecciones aprendidas.

---

## 7. Entrega del producto

**Enfoque.** La entrega es **incremental**: cada incremento se publica como
versión de prueba y la versión 1.0 se publica al final. Así el cliente y las
clínicas piloto usan el producto desde abril y la publicación final no es la
primera vez que la app pasa por las tiendas.

| Entrega | Qué se entrega | Cómo | Cuándo |
|---|---|---|---|
| Incrementos 1, 2 y 3 | App de prueba y portal en el entorno de pruebas | Google Play (prueba interna), TestFlight y Firebase Hosting de pruebas | H2, H3 y H4 |
| VetReminder 1.0 | App para Android e iOS | Google Play y App Store, con la cuenta del cliente (ACT-24) | 14 jul 2027 |
| Portal veterinario | Portal web en producción | Firebase Hosting del proyecto de producción | 14 jul 2027 |
| Código fuente y configuración | Repositorio con la etiqueta `v1.0`, reglas de seguridad, funciones en la nube y guía de despliegue | Transferencia del repositorio de GitHub y del proyecto de Firebase de producción al cliente | 19 jul 2027 (H5) |
| Documentación | Manual de usuario del dueño, manual del portal para veterinarios y clínicas, manual técnico de operación (despliegue, respaldo, monitoreo y alertas de costo) | Wiki y PDF en el repositorio (ACT-22) | 6 jul 2027 |
| Capacitación | Sesiones prácticas con las clínicas piloto y guía de una página | Presencial o virtual (ACT-23) | 12 jul 2027 |
| Instrumento de la meta del 70 % | Encuesta dentro de la app y tablero del indicador configurados (O-9) | Dentro de la versión 1.0 | 14 jul 2027 |

**Empaque y entrega física.** No hay entrega física. El «empaque» son los
binarios firmados para cada tienda y la versión etiquetada en el repositorio.
Las credenciales (Firebase, correo, dominio y tiendas) se entregan en un acta,
por un canal cifrado, y la consultora retira sus accesos el día de la
aceptación final.

**Flujo de información.**
- *Dentro del proyecto:* el desarrollador *backend* prepara la versión y la
  publica en el entorno de pruebas; el analista de pruebas confirma que pasó
  la verificación; el líder autoriza el envío a las tiendas.
- *Hacia afuera:* el cliente abre las cuentas de las tiendas desde la semana 1
  y aprueba la ficha de la app (textos, capturas y política de privacidad).
  Las clínicas piloto reciben aviso de cada versión de prueba y la
  convocatoria a la validación. Google y Apple revisan la app (RSG-15).

---

## 8. Planes de los procesos de soporte

Los procesos de soporte duran todo el proyecto. La ISO 16326 (5.8) pide que
cada plan diga roles, responsabilidades, autoridad, cronograma, presupuesto,
recursos, factores de riesgo y productos de trabajo. Esta tabla lo resume y
cada subsección lo detalla. El costo de todos está dentro de la gestión
continua del líder y de las horas de cada rol en [[06b-Presupuesto-Curva-S]];
ninguno tiene una línea de presupuesto propia.

| Proceso | Responsable (autoridad) | Cronograma | Recursos | Riesgos | Productos |
|---|---|---|---|---|---|
| 8.1 Supervisión y entorno | Líder | Diario y semanal | Mensajería, Project | RSG-12, RSG-13 | Reunión semanal, tablero |
| 8.2 Decisiones | Según la categoría (tabla 8.2) | Cuando surge la necesidad | Issues | RSG-03, RSG-12 | Issue de decisión |
| 8.3 Riesgos | Líder (aprueba); cada responsable de riesgo | Semanal (ruta crítica) y cierre de incremento | Issues, vista «Registro de Riesgos» | Todos | Registro de riesgos |
| 8.4 Configuración | *Backend* (ejecuta), líder (aprueba líneas base) | Continuo; líneas base en H1 a H5 | GitHub, Firebase | RSG-03 | Líneas base etiquetadas |
| 8.5 Información | Líder | Semanal, mensual y por hito | Wiki, correo | RSG-07 | Informes, documentación |
| 8.6 Aseguramiento de la calidad | Líder (el analista audita al líder) | Cierre de incremento y momentos de 07d | Listas de chequeo | RSG-04, 07, 14 y 15 | Issues `calidad` |
| 8.7 Medición | Líder y analista de pruebas | Semanal y por incremento | Hoja del presupuesto, Crashlytics, monitor | RSG-05, RSG-10 | Indicadores |
| 8.8 Revisiones y auditorías | Líder | Hitos, semanal y continuo | Project, actas | RSG-12 | Actas e informes |
| 8.9 Verificación y validación | Analista de pruebas | ACT-09/10, 15/16 y 20/21 | Dispositivos, entorno de pruebas | RSG-04, RSG-06 | Informes de verificación y validación |

### 8.1 Supervisión del proyecto y entorno de trabajo

**Instrucción diaria.** El líder publica cada lunes en el Project las tareas
de la semana por persona, sacadas de las actividades `[ACT-XX]` en curso. Cada
día hay un mensaje corto por persona en el canal del equipo (qué hizo, qué
hará y qué lo bloquea), y los bloqueos se resuelven en el mismo día o se
convierten en un issue.

**Entorno de trabajo.** El equipo es remoto. La información fluye por tres
canales con reglas claras: lo que se decide va a un issue, lo que se
construye va al repositorio y lo urgente va a la mensajería. Cada rol decide
dentro de su campo sin pedir permiso: el *backend*, el modelo de datos; el
UX/UI, el diseño visual; el analista, cómo probar. Lo que afecta a otro rol o
a la ruta crítica se consulta con el líder.

**Metas.** Las del equipo son las de los hitos (fecha, RNF verificados y cero
defectos altos). Las individuales salen de las actividades de cada persona:
por ejemplo, para el analista de pruebas, un informe de verificación completo
al cierre de cada incremento.

**Desacuerdos.** Las diferencias técnicas se discuten con datos en el issue
(una medición o un prototipo). Si no hay acuerdo en dos días, decide quien
tiene la autoridad según la tabla de 8.2 y la decisión queda escrita.

### 8.2 Gestión de decisiones

| Categoría | Cuándo surge | Estrategia | Quién decide y quién participa | Criterio de éxito |
|---|---|---|---|---|
| Técnica (alternativas de diseño) | Dos o más opciones de arquitectura o de librería | Comparar las opciones contra los RNF afectados, con un prototipo si hace falta | Decide el *backend* o el móvil responsable; aprueba el líder si afecta la arquitectura | El RNF afectado pasa la verificación sin rehacer el diseño |
| Problema reportado | Defecto de la verificación, la validación o una auditoría | Clasificar por severidad: los altos se corrigen antes de cerrar el incremento | Analista de pruebas clasifica; desarrollador corrige | Cero defectos altos abiertos al cierre del incremento |
| Riesgo sobre el umbral | Se cumple el disparador de un riesgo | Ejecutar el plan de contingencia del issue `[RSG-XX]` | Responsable del riesgo propone; líder aprueba el uso de la contingencia | El hito afectado se cumple dentro del colchón |
| Cambio de alcance | Solicitud del cliente o de una clínica | Procedimiento de 6.2 | Cliente aprueba por escrito; líder analiza el impacto | Análisis en 3 días hábiles; ningún trabajo sin aprobación |
| Paso al siguiente hito | Cierre de un incremento | Recomendación del líder con los criterios de 4.5 ([[07e-Proceso-Evaluacion-Control]]) | Líder recomienda; cliente firma el acta | Acta firmada a tiempo y pago del hito |
| Oportunidad | Una mejora que no estaba prevista | Se trata como cambio de alcance o se deja para después de la 1.0 | Cliente | No mueve la ruta crítica |

Cada decisión queda en un issue con las opciones consideradas, la elegida y
el porqué. El resultado se revisa en la retrospectiva del incremento y las
decisiones que cambian una línea base se informan según 8.5.

### 8.3 Gestión de riesgos

El plan de riesgos es el de [[05a-Intro-Gestion-Riesgos]] (proceso 6.3.4 y
CMMI RSKM), y el registro son los 15 issues `[RSG-XX]` de la vista «Registro de
Riesgos».

- **Análisis inicial:** hecho en la planificación. Los riesgos se clasifican
  en técnicos, de negocio y de gestión, con probabilidad e impacto en tres
  niveles. Cubren los factores que pide la norma: la relación con el cliente y
  los contractuales (RSG-03, RSG-14), los tecnológicos (RSG-06, RSG-08, RSG-10),
  los de tamaño y complejidad (RSG-11), los de personal (RSG-13), los de
  cronograma y presupuesto (RSG-09, RSG-12) y los de aceptación (RSG-02,
  RSG-04).
- **Contingencia:** todo riesgo de impacto Alto tiene un plan con disparador.
  Su costo esperado es la reserva de contingencia de COP 22,58 millones
  ([[06b-Presupuesto-Curva-S]]).
- **Seguimiento:** cada semana para los riesgos de la ruta crítica (RSG-11 y
  RSG-12) y al cierre de cada incremento para todo el registro. Cada
  responsable actualiza su issue cuando cambia el estado del riesgo.
- **Comunicación:** el perfil de riesgos va en el informe de cada hito al
  cliente. Un riesgo que se materializa se avisa el mismo día al líder y, si
  afecta un hito, al cliente dentro de los dos días hábiles que pide la
  cláusula de exoneraciones de [[08b-Contrato]].

### 8.4 Gestión de la configuración

**Identificación.** Son elementos de configuración el código de la app, el
portal y las funciones en la nube; las reglas de seguridad de Firebase; los
scripts de prueba; la wiki (requisitos, planes y este PMP); y los issues de
requisitos, riesgos y actividades. Cada uno se identifica por su ruta en el
repositorio o por su ID (RF-XX, RNF-XX, RSG-XX, ACT-XX).

**Control.** La rama principal está protegida: nada se integra sin *pull
request*, revisión aprobada e integración continua en verde. Los cambios a
los requisitos o al plan pasan por el control de cambios (6.2). No hay un
comité de control de cambios separado: el líder hace de comité y el cliente
aprueba lo que cambia el alcance, el plazo o el valor.

**Líneas base.** Requisitos y arquitectura en H1; producto de cada incremento
en H2, H3 y H4; versión 1.0 en H5. Cada línea base es una etiqueta en el
repositorio (`h1-linea-base`, `v0.1`, `v0.2`, `v0.3`, `v1.0`) y una versión
del PMP (1.2). Cuando se crea o cambia una línea base se avisa al equipo en el
Project y al cliente en el informe de hito.

**Estado y auditoría.** El tablero del Project muestra el estado de cada
cambio en curso. Antes de cada hito, el aseguramiento de la calidad revisa que
la etiqueta corresponda a lo verificado (8.6).

**Versiones.** Las versiones de prueba y la 1.0 se generan desde la
integración continua con el número de versión de la etiqueta, para que lo
publicado en las tiendas sea exactamente lo verificado.

**Herramientas.** Git y GitHub (repositorio, *pull requests*, Actions, Issues
y Projects) y tres proyectos de Firebase separados por entorno.

### 8.5 Gestión de la información

**Qué se gestiona y dónde.** Los requisitos, riesgos y actividades viven en los
Issues; los planes y la documentación, en la wiki; el código, en el
repositorio; los datos de los pilotos, en el proyecto de Firebase de pruebas.
El líder es responsable de la información de gestión; cada rol, de la de su
campo.

**Protección.** Los datos personales de los pilotos se tratan según la Ley
1581 de 2012 (RSG-07): consentimiento expreso, acceso solo para quien lo
necesita y eliminación o anonimización en el cierre (6.7). La información del
cliente (credenciales, datos de las clínicas) se guarda en el gestor de
secretos de Firebase o se entrega por un canal cifrado, nunca en el
repositorio. Todo el equipo firma un compromiso de confidencialidad en la
semana 1 (5.1.4).

#### 8.5.1 Documentación

| Documento | Entregable | Plantilla o norma | Quién lo prepara | Quién lo revisa | Fecha de la versión base |
|---|---|---|---|---|---|
| Línea base de requisitos | No | Formularios de Issues (RF, RNF) | Líder y equipo | Clínicas piloto y cliente | H1 (2 mar 2027) |
| Documento de arquitectura | No | Diagramas en la wiki | *Backend* | Líder y analista | ACT-03 (25 feb 2027) |
| Diseño detallado de cada incremento | No | Wiki y prototipos | UX/UI, móvil y *backend* | Líder | ACT-06, ACT-11, ACT-17 |
| Estrategia e informes de verificación | Sí | [[07c-Proceso-Verificacion]] | Analista de pruebas | Líder | ACT-09, ACT-15, ACT-20 |
| Registros de auditoría | No | Lista de chequeo de 07d | Líder | Analista de pruebas | Cada incremento |
| Manual de usuario y manual del portal | Sí | Guía con capturas, lenguaje sencillo | UX/UI y móvil | Analista y una clínica piloto | ACT-22 (6 jul 2027) |
| Manual técnico de operación | Sí | Wiki del repositorio | *Backend* | Líder | ACT-22 (6 jul 2027) |
| Código fuente y pruebas automatizadas | Sí | Repositorio | Desarrolladores | Revisión entre pares | H5 (19 jul 2027) |
| Este PMP | Sí (con el contrato) | ISO/IEC/IEEE 16326 | Líder | Equipo y cliente | Firma del contrato |

Las versiones de revisión se distribuyen al equipo en la wiki; las versiones
base de los entregables, al cliente con el acta del hito.

#### 8.5.2 Comunicación y publicidad

| Qué | Para quién | Formato | Frecuencia | Responsable |
|---|---|---|---|---|
| Estado diario | Equipo | Mensaje en el canal | Diaria | Cada integrante |
| Reunión de seguimiento | Equipo | Reunión de 45 min con el tablero | Semanal (viernes) | Líder |
| Informe semanal | Cliente | Correo: avance, SPI y CPI, riesgos, no conformidades y decisiones pendientes | Semanal | Líder |
| Informe de costos | Cliente | PV, EV, AC, CPI y EAC con la curva S real | Mensual | Líder |
| Revisión de hito | Cliente y responsable de la consultora | Reunión, demostración y acta | Cada hito | Líder |
| Aviso de versión de prueba y convocatoria | Clínicas piloto | Correo | Cada incremento | Líder |

**Escalamiento.** Un tema que el equipo no resuelve en dos días hábiles sube al
líder; si el líder no lo resuelve en tres días hábiles o requiere al cliente,
sube a la revisión con el cliente o al responsable de la consultora.

**Publicidad.** El lanzamiento comercial y el mercadeo de VetReminder no hacen
parte del alcance: no están en la EDT de [[04b-Declaracion-Alcance]] ni en el
contrato, y los hace el cliente. El
proyecto solo entrega la ficha de las tiendas con textos y capturas.

**Glosario.** Los términos y siglas del proyecto están en la sección 3. Este
plan se actualiza con cada versión del PMP (1.2).

### 8.6 Aseguramiento de la calidad

El plan de mecanismos está en la sección 6.5 y la caracterización del proceso
en [[07d-Proceso-Aseguramiento-Calidad]]. Esta sección explica cómo se
relaciona con los demás procesos:

- **Con la verificación y la validación (8.9):** el aseguramiento de la
  calidad no repite las pruebas, revisa que se hayan hecho según la estrategia
  y que cada RNF tenga su resultado.
- **Con las revisiones y auditorías (8.8):** las auditorías de calidad son uno
  de los tipos de revisión del proyecto.
- **Con la configuración (8.4):** antes de cada hito revisa que la línea base
  etiquetada sea la verificada.
- **Con los riesgos (8.3):** audita los productos que mitigan RSG-01, 02, 04,
  05, 07, 14 y 15.

### 8.7 Medición

| Necesidad de información | Medida | Definición y fuente | Frecuencia | Umbral o uso |
|---|---|---|---|---|
| ¿Vamos a tiempo? | SPI | EV / PV con la curva S de [[06b-Presupuesto-Curva-S]] | Semanal | Zonas de 6.3 |
| ¿Cuánto colchón queda? | Días de colchón consumidos | Fin real de las actividades críticas frente a su LF | Semanal | Zona roja con menos de 3 días |
| ¿Vamos dentro del presupuesto? | CPI y EAC | EV / AC; presupuesto total ÷ CPI | Semanal y mensual | Zonas de 6.4 |
| ¿La estimación era buena? | Productividad real | Horas reales ÷ PF entregados en el incremento | Cada hito | Reemplaza las 8 h/PF supuestas (5.1.1) |
| ¿El producto cumple? | Medidas de los RNF | Tiempo de respuesta, disponibilidad, índice de fallos, SUS, tiempo de despliegue, etc., según cada issue RNF | Cada verificación | Umbral de cada RNF |
| ¿La calidad mejora? | Defectos por severidad y no conformidades por tipo | Issues de verificación y `calidad` | Cada incremento | Cero altos al cierre |
| ¿Se cumplirá la meta del negocio? | % de usuarios que reportan mejor seguimiento | Encuesta en la app (O-9, RSG-05) | Se instala en la 1.0; se mide al año | Meta del 70 % (después del contrato) |
| ¿El producto tiene la calidad que necesita? | Medidas de producto `[MED-XX]` de las características seleccionadas (ISO/IEC 25023) | Función de medición, fuente y momento de cada issue; vista «Plan de Medición» del Project | Cada verificación (ACT-09, ACT-15, ACT-20) | Umbral de cada `[MED-XX]` |
| ¿Los usuarios logran sus objetivos con el producto? | Medidas de calidad en uso (ISO/IEC 25022) | Escenarios de [[E2-02a-Calidad-En-Uso]] | Cada validación (ACT-10, ACT-16, ACT-21) | Umbral de cada medida |
| ¿Los procesos críticos están bajo control? | KPI de 6.4.9, 6.3.8 y 6.3.2 | [[E2-03b-KPI-Verificacion]], [[E2-03c-KPI-Aseguramiento-Calidad]] y [[E2-03d-KPI-Evaluacion-Control]] | Según cada KPI (cierre de verificación, auditoría o semana) | Meta y umbral de alerta de cada KPI; el umbral abre un PDCA (4.2) |

Las medidas de gestión, de producto y de procesos se derivan con GQM: cada
`[CAR-XX]` y cada página de KPI parte de un objetivo, lo traduce en preguntas
y responde cada pregunta con una medida. Así ninguna medida se recoge sin una
decisión que la necesite.

Las medidas se guardan en la hoja del presupuesto (valor ganado), en los
informes de verificación y en Crashlytics y el monitor de disponibilidad. El
analista de pruebas valida que los datos de los RNF salgan de una medición
reproducible (script versionado). El líder analiza las medidas de gestión y
las reporta en el informe semanal.

### 8.8 Revisiones y auditorías

| Tipo | Cuándo | Participantes | Método | Resultado |
|---|---|---|---|---|
| Revisión conjunta cliente-consultora | Cada hito (H1 a H5) | Cliente, líder y responsable de la consultora | Demostración, informe de verificación y estado de riesgos y costos | Acta de aceptación del hito |
| Revisión de avance de gestión | Semanal | Equipo | Tablero, SPI, CPI y colchón | Acciones de la zona amarilla o roja |
| Revisión entre pares | Cada *pull request* | Dos desarrolladores | Lista de chequeo | Aprobación o cambios pedidos |
| Auditoría de calidad | Momentos de 07d | Líder o analista | Lista de chequeo | Issues `calidad` |
| Revisión del cliente | Cuando el cliente lo pida, con 5 días hábiles de aviso | Cliente | Acceso de lectura al repositorio, la wiki y el Project | Observaciones por escrito |

**Entidades externas que aprueban o regulan.** Google Play y App Store
aprueban la publicación (RSG-15). La Superintendencia de Industria y Comercio
vigila el tratamiento de datos personales según la Ley 1581 (RSG-07). La
Ley 576 de 2000 limita lo que una consulta remota puede afirmar (RSG-14).

### 8.9 Verificación y validación

**Alcance.** La verificación comprueba que cada incremento cumple sus 42 RF y
17 RNF especificados; la validación, que resuelve la necesidad real de los
dueños, los veterinarios y las clínicas. La primera se hace en ACT-09, ACT-15 y
ACT-20; la segunda, en ACT-10, ACT-16 y ACT-21 con las clínicas piloto y la
encuesta SUS ([[07c-Proceso-Verificacion]]). En cada verificación se toman
las medidas de producto `[MED-XX]` asignadas a esa actividad, y en cada
validación las de calidad en uso ([[E2-02a-Calidad-En-Uso]]).

**Técnicas.**
- *Verificación:* trazabilidad entre requisitos, pruebas y resultados;
  revisión entre pares; prototipos navegables (ACT-05); revisiones de avance y
  de hito.
- *Validación:* pruebas con usuarios reales, demostración del portal a los
  veterinarios, análisis de la disponibilidad con los registros del monitor
  externo (INT-12) e inspección de la ficha de las tiendas.

**Herramientas.** Pruebas unitarias y de integración en la integración
continua de GitHub Actions, emuladores y entorno de pruebas de Firebase,
dispositivos Android e iOS, herramienta de pruebas de carga, monitor externo
de disponibilidad, Crashlytics y la encuesta SUS.

**Independencia.** El analista de pruebas diseña y ejecuta la verificación y
no programa módulos. Los desarrolladores corrigen los defectos, pero no
deciden si un RNF pasa. La validación la hacen usuarios externos al equipo y
el acuerdo final lo da el cliente en el acta. La independencia no es total,
porque el analista y los desarrolladores dependen del mismo líder; es una
limitación aceptada por el tamaño del equipo.

---

## 9. Planes adicionales

### 9.1 Plan de garantía

La cláusula de garantías de [[08b-Contrato]] fija **60 días calendario** de
garantía después de la aceptación final (hasta mediados de septiembre de
2027).

- **Qué cubre:** defectos de la versión 1.0 que impidan cumplir un requisito
  aceptado. No cubre cambios de alcance, fallas de los proveedores de la nube
  ni cambios hechos por terceros.
- **Cómo se reporta:** EL CONTRATANTE registra el defecto como issue en el
  repositorio, que ya es suyo, y EL CONTRATISTA conserva un acceso de lectura y
  de *pull request* solo para la garantía.
- **Tiempos de atención:** severidad alta en 2 días hábiles; los demás en 10.
- **Quién lo atiende:** el desarrollador *backend* y un desarrollador móvil,
  con revisión entre pares y el mismo flujo de despliegue de la sección 8.4.
- **Costo:** sin línea propia en el presupuesto; se paga con la reserva de
  gestión que no se haya usado y, si no alcanza, con la utilidad
  ([[06b-Presupuesto-Curva-S]]).
- **Cierre:** al terminar la garantía, EL CONTRATISTA retira su acceso y se
  firma el acta de liquidación.

La privacidad de los datos, que la norma menciona como posible plan
adicional, ya está cubierta en la cláusula de datos personales del contrato y
en la sección 8.5.

**Brecha:** el contrato no exige otros planes adicionales (seguridad física,
pruebas independientes o soporte después de la garantía).

## 10. Anexos e índice

- **Anexos:** hoja del análisis de puntos de función
  ([fpa-vetreminder.xlsx](archivos/fpa-vetreminder.xlsx)), hoja del cronograma
  ([cronograma-pert-vetreminder.xlsx](archivos/cronograma-pert-vetreminder.xlsx))
  y hoja del presupuesto
  ([presupuesto-vetreminder.xlsx](archivos/presupuesto-vetreminder.xlsx)).
- **Índice:** **brecha.** La wiki no genera un índice alfabético; la tabla de
  contenido y la búsqueda de la wiki cumplen esa función.

---

## Resumen de brechas frente a la ISO/IEC/IEEE 16326

| Sección | Situación |
|---|---|
| Página de firmas | Pendiente hasta la firma del contrato. |
| 4.2 Plan de mejora de procesos | Parcial: hay ciclo PDCA y prácticas de mejora dentro del proyecto, pero no un programa organizacional. |
| 6.5 Plan de aseguramiento de la calidad | Sin evaluación formal del proceso con un modelo externo; la evaluación de proveedores se limita a vigilar el acuerdo de servicio. |
| 6.6 Gestión de subcontratistas | No aplica: no hay subcontratistas. |
| 9 Planes adicionales | Solo el plan de garantía; el contrato no exige otros. |
| 10 Índice | No se genera índice alfabético. |
