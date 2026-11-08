# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

> Estructura según la **Figura 1 — «Format of a project management plan»**
> de la ISO/IEC/IEEE 16326:2009, en el mismo orden que exige la norma
> (cláusula 5: *«The PMP shall contain all the items in Figure 1, ordered as
> shown in Figure 1»*). Cada sección resume cómo el proyecto la satisface y
> enlaza al detalle solo como referencia. Las secciones sin contenido del
> proyecto se declaran como **brecha**.
>
> **Estado de redacción:** cláusulas 1 a 4, 6.1, 6.2 y 6.7 por @JemPak;
> cláusulas 5, 6.3 y 6.4 por @ByronArenilla; cláusulas 6.5, 7 y 8 a
> cargo de @DavidCastro88. Las secciones marcadas *«Pendiente»* se completan
> antes de la entrega.

---

## Portada

| Campo | Valor |
|---|---|
| Proyecto | VetReminder — Aplicación de recordatorios veterinarios |
| Documento | Plan de Gestión del Proyecto (PMP) |
| Identificador | VR-PMP, versión 0.1 (borrador para la línea base) |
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

## Lista de tablas

Tablas principales de este documento: hitos (1.1.4), interfaces externas
(4.6.1), matriz de responsabilidades (4.6.3) y procedimiento de cambio de
alcance (6.2).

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
terminar a tiempo cercana al 97 % ([[06c-Cronograma-PERT-Ruta-Critica]]).

| Hito (Milestone) | Rama de la EDT | Fecha de cierre |
|---|---|---|
| H1 — Línea base técnica | 1.1.1, 1.2 | 2 mar 2027 |
| H2 — Incremento 1 | 1.3 | 22 abr 2027 |
| H3 — Incremento 2 | 1.4 | 27 may 2027 |
| H4 — Incremento 3 | 1.5 | 7 jul 2027 |
| H5 — Entrega final y cierre | 1.6, 1.1.5 | 19 jul 2027 |

**Esfuerzo y presupuesto.** El análisis de puntos de función da 252 PF
ajustados, unas 2.016 horas de construcción (814, 859 y 344 horas por
incremento) ([[06a-Intro-Estimacion]]). *Pendiente:* el presupuesto total, las
reservas de contingencia y de gestión y la curva S se resumen aquí cuando
estén en [[06b-Presupuesto-Curva-S]].

**Pagos.** El valor del contrato se paga por hitos, cada pago atado al acta
de aceptación del hito: 10 % de anticipo al firmar el acta de inicio, 10 % en
H1, 25 % en H2, 25 % en H3, 20 % en H4 y 10 % en la aceptación final (H5). Los
retrasos en los hitos de la ruta crítica tienen penalizaciones, con
exoneraciones cuando la causa es del cliente o de un tercero. El detalle está
en la cláusula de plazos, pagos y penalizaciones de [[08b-Contrato]].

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
| CMMI para Desarrollo, versión 1.3 | Software Engineering Institute, 2010 | Áreas de proceso RD, PP, VER, PPQA y PMC |
| BABOK v3 | IIBA, 2015 | Elicitación y clasificación de necesidades |
| Manual de prácticas de conteo de IFPUG | IFPUG | Análisis de puntos de función |
| Ley 1581 de 2012 | Congreso de Colombia | Tratamiento de datos personales |
| Ley 576 de 2000 | Congreso de Colombia | Ejercicio de la medicina veterinaria |
| WCAG 2.1 | W3C, 2018 | Accesibilidad (RNF-11) |
| Wiki, Issues y Project «PMP — grupo-10» | github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10 | Detalle de cada sección, versionado en el historial |

**Desviaciones de las normas referenciadas.** La ISO 12207 y el CMMI se
adaptan (*tailoring*) al contexto académico; cada adaptación se justifica en
[[02a-Tailoring-Normativo-Requisitos]], [[04a-Tailoring-Normativo-Planificacion-Proyecto]],
[[06a-Intro-Estimacion]] y las páginas 07c a 07e. Frente a la ISO 16326, este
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

R = responsable de ejecutar · A = aprueba · C = consultado.

| Actividad o proceso | Líder | Móvil | Backend | UX/UI | Pruebas | Cliente |
|---|---|---|---|---|---|---|
| Planificación, evaluación y control | R, A | C | C | C | C | C |
| Requisitos y cambios de alcance | R | C | C | C | C | A |
| Arquitectura | A | C | R | C | C | |
| Diseño detallado | A | R | R | R | C | |
| Implementación | A | R | R | | | |
| Integración y verificación | A | C | C | | R | |
| Transición y validación | R | C | C | C | R | A |
| Gestión de riesgos | R, A | C | C | C | C | C |
| Gestión de la configuración | A | C | R | | | |
| Aseguramiento de la calidad | R | | | | C | |
| Cierre del proyecto | R | C | C | C | C | A |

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
| Esfuerzo de construcción | PF × productividad de 8 h/PF | 2.016 horas: 814 (incremento 1), 859 (incremento 2) y 344 (incremento 3) | [[06a-Intro-Estimacion]] |
| Esfuerzo por historia | Planning Poker con cartas 1, 2, 3, 5, 8, 13 y 21 | Se compara con el FPA en la tabla resumen de 06a | [[06a-Intro-Estimacion]] |
| Duración | PERT de tres puntos (O, M, P) por actividad y ruta crítica (CPM) | 114 días hábiles en la ruta crítica | [[06c-Cronograma-PERT-Ruta-Critica]] |
| Costo | Horas por rol × tarifa, más servicios y reservas | Presupuesto total y curva S | [[06b-Presupuesto-Curva-S]] |

**Base de la estimación.** La EDT de [[04b-Declaracion-Alcance]], la línea
base de requisitos (Issues de MOD-00 a MOD-07) y el equipo de ejecución de la
sección 5.1.2. La productividad de 8 h/PF viene de una referencia de la
industria, porque la consultora no tiene datos históricos propios.

**Nivel de confianza.** Con σ = 4,15 días, la probabilidad de terminar la ruta
crítica dentro de los 122 días hábiles disponibles es del 97 %. La duración con
95 % de confianza es de 120,8 días. En esfuerzo, el dato más sensible es la
productividad: con 12 h/PF, el esfuerzo sube a unas 3.000 horas. La diferencia
entre el FPA y el Planning Poker se usa como medida de la incertidumbre que
dejan los datos históricos que no hay.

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
| Desarrollador móvil React Native | 2 personas, tiempo completo | S1 a S25 | Apoyo en requisitos y arquitectura (H1); implementación de la app (H2 a H4); publicación (H5) |
| Desarrollador *backend* Firebase | 1 persona, tiempo completo | S1 a S25 | Arquitectura y entorno (H1); reglas de seguridad, funciones en la nube y conector con clínicas (H2 a H4); entrega de la infraestructura (H5) |
| Diseñador UX/UI | 1 persona, medio tiempo | S1 a S25 | Prototipos y sistema de diseño accesible (H1); diseño detallado de cada incremento; apoyo en las pruebas SUS |
| Analista de pruebas | 1 persona, tiempo completo | S1 a S25 | Criterios de verificación (H1); verificación de cada incremento; pruebas de sistema (H4) |

Total: 5 personas equivalentes de tiempo completo. Es la capacidad que se
comparó con el esfuerzo estimado en [[06a-Intro-Estimacion]] (4.880 horas
disponibles frente a 2.016 de construcción). Si alguien sale del proyecto
(RSG-13), su reemplazo sale del personal de planta y recibe la inducción de
la sección 5.1.4.

#### 5.1.3 Plan de adquisición de recursos

| Recurso | Se adquiere | Se libera | Responsable |
|---|---|---|---|
| Organización y repositorio en GitHub | Antes de ACT-01 | Se transfiere al cliente en ACT-25 | Líder |
| Cuentas de Apple Developer Program y Google Play Console **a nombre del cliente** | Solicitud en S1, lista antes de ACT-04 | Quedan del cliente | Cliente, con apoyo del líder |
| Tres proyectos de Firebase (desarrollo, pruebas y producción) | ACT-04 (S4–S5) | Desarrollo y pruebas se cierran en ACT-25; producción se transfiere al cliente | *Backend* |
| Servicio de correo transaccional y dominio | ACT-04 | Se transfieren al cliente en ACT-25 | *Backend* |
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
| Inducción al dominio: vacunas, chequeos, tratamientos y vocabulario de las clínicas | Todo el equipo (6) | S1–S2, dentro de ACT-02 (4 h) | Charla de un veterinario de una clínica piloto | Estar asignado al proyecto → participar en el refinamiento de requisitos |
| Tratamiento de datos personales (Ley 1581 de 2012) | Todo el equipo (6) | S1 (2 h) | Sesión con el líder y lectura guiada | Ninguno → firma del compromiso de confidencialidad |
| Accesibilidad (WCAG 2.1) en apps móviles | UX/UI y desarrolladores móviles (3) | S3, antes de ACT-05 (4 h) | Taller práctico | Ninguno → aplicar la lista de chequeo de accesibilidad a un prototipo |
| Herramientas y flujo del proyecto (Issues, Project, revisión de *pull requests*) | Todo el equipo (6) | S1 (2 h) | Mentoría del líder | Ninguno → primer *pull request* revisado y aprobado |
| Inducción de un reemplazo por rotación (RSG-13) | Quien entre | Cuando ocurra (2 días) | Mentoría de un par del mismo rol | Asignación → cerrar una tarea de su actividad con revisión |

La capacitación a los veterinarios y a las clínicas (ACT-23) no es de este
plan: es un entregable del producto (cláusula 7).

### 5.2 Planes de trabajo del proyecto

#### 5.2.1 Actividades de trabajo

Las actividades salen de la EDT de [[04b-Declaracion-Alcance]]. Cada paquete
de trabajo de las ramas 1.2 a 1.6 es una actividad `[ACT-XX]` (25 en total),
registrada como issue con el formulario «Actividad de cronograma». Cada issue
dice sus predecesoras, sus estimaciones O, M y P, sus productos, su hito y si
es crítica. Los paquetes 1.1.2 a 1.1.5 (seguimiento, riesgos, configuración y
cierre administrativo) son esfuerzo continuo de gestión: no entran a la red y
se costean aparte.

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
- **Trabajo en paralelo:** el sistema de diseño (ACT-05) corre junto con el
  entorno (ACT-04). Dentro de cada incremento, los módulos se programan en
  paralelo. El diseño del incremento siguiente empieza cuando termina la
  verificación del anterior, en paralelo con su transición.
- **Restricciones externas:** los 8 festivos de Colombia del periodo, las
  credenciales de las APIs de las clínicas (ACT-18), la revisión de Google Play
  y App Store (ACT-24) y la disponibilidad de las clínicas piloto para las
  validaciones (ACT-10, ACT-16 y ACT-21).
- **Hitos con indicadores objetivos:** H1 a H5 (tabla de la sección 1.1.4).
  Cada uno se cumple con el acta de aceptación firmada y los RNF del
  incremento verificados ([[07c-Proceso-Verificacion]]).

#### 5.2.3 Asignación de recursos

Número de personas de cada rol que trabaja en cada grupo de actividades
(Líder y UX/UI a medio tiempo).

| Actividades | Líder | Móvil | *Backend* | UX/UI | Pruebas | Otros recursos |
|---|---|---|---|---|---|---|
| ACT-01 Arranque y plan detallado | 1 | — | — | — | — | GitHub |
| ACT-02 Refinamiento de requisitos con clínicas piloto | 1 | 2 | 1 | 1 | 1 | Clínicas piloto |
| ACT-03 Arquitectura | 1 | 2 | 1 | — | 1 | — |
| ACT-04 Entorno, Firebase e integración continua | — | 1 | 1 | — | 1 | Firebase, cuentas de las tiendas, dispositivos |
| ACT-05 Sistema de diseño accesible | — | 1 | — | 1 | — | Figma |
| ACT-06, 11 y 17 Diseño detallado de cada incremento | 1 | 2 | 1 | 1 | 1 | Figma |
| ACT-07, 08, 12, 13, 14, 18 y 19 Implementación de módulos | — | 2 | 1 | 1 | 1 | Firebase de desarrollo, APIs de clínicas (ACT-18) |
| ACT-09, 15 y 20 Integración y verificación | 1 | 2 | 1 | — | 1 | Firebase de pruebas, dispositivos, herramienta de carga, monitor de disponibilidad |
| ACT-10, 16 y 21 Transición y validación con usuarios | 1 | 1 | 1 | 1 | 1 | Clínicas piloto, encuesta SUS |
| ACT-22 a 25 Documentación, capacitación, publicación y cierre | 1 | 2 | 1 | 1 | 1 | Cuentas de las tiendas |

#### 5.2.4 Asignación del presupuesto

El presupuesto se arma actividad por actividad, con una línea por tipo de
recurso, en la hoja de [[06b-Presupuesto-Curva-S]]:

- **Personal:** horas de cada rol en la actividad × tarifa del rol.
- **Servicios en la nube:** Firebase (pago por uso), correo transaccional,
  dominio, herramienta de carga y monitor de disponibilidad, asignados a las
  actividades donde se usan.
- **Cuentas y licencias:** Apple Developer Program (USD 99 al año), Google
  Play Console (USD 25, pago único) y herramienta de diseño.
- **Equipos:** dispositivos de prueba, costeados por uso en el periodo.
- **Gestión continua (1.1.2 a 1.1.5):** horas del líder repartidas por
  semana.
- **Reservas:** la reserva de contingencia sale de los riesgos del registro
  (probabilidad × impacto en dinero) y la de gestión es un porcentaje para
  imprevistos. Línea base = costo + contingencia; presupuesto total = línea
  base + reserva de gestión.

**Brecha temporal:** las cifras por actividad, el total y las reservas se
completan en [[06b-Presupuesto-Curva-S]] (T25). Este PMP no repite las
cifras: cuando estén, se resume el total en la sección 1.1.4.

#### 5.2.5 Plan de adquisiciones

No hay subcontratos (sección 6.6). Solo se compran servicios y licencias
estándar, con órdenes de compra de la consultora o, en el caso de las cuentas
de las tiendas, directamente por el cliente.

| Bien o servicio | Tipo de contrato | Quién lo compra | Fecha límite | Anticipación necesaria |
|---|---|---|---|---|
| Apple Developer Program (organización) | Suscripción anual | Cliente | Antes de ACT-04 (25 feb 2027) | Varias semanas, por la verificación de la empresa: se solicita en S1 |
| Google Play Console (organización) | Pago único | Cliente | Antes de ACT-04 (25 feb 2027) | Varios días, por la verificación de identidad: se solicita en S1 |
| Firebase, plan de pago por uso | Pago por uso con alerta de presupuesto | Consultora (*backend*) | Antes de ACT-04 | 1 día |
| Correo transaccional y dominio | Suscripción mensual y anual | Consultora (*backend*) | Antes de ACT-08 (10 mar 2027) | 1 semana, por la verificación del dominio |
| Dispositivos de prueba | Préstamo del inventario o compra | Consultora (analista de pruebas) | Antes de ACT-08 | 1 semana |
| Herramienta de diseño | Suscripción mensual por usuario | Consultora (UX/UI) | Antes de ACT-05 (17 feb 2027) | 1 día |
| Herramienta de carga y monitor de disponibilidad | Suscripción mensual o software libre | Consultora (analista de pruebas) | Antes de ACT-09 (5 abr 2027) | 1 día |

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
| 3. Decidir | El cliente aprueba o rechaza por escrito. Si el cambio supera 3 días hábiles, se negocia mover otra funcionalidad de igual tamaño o ampliar plazo y costo con la reserva de gestión. | Cliente |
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
  CPI = EV / AC y la proyección del costo final EAC = presupuesto total ÷ CPI.

**Intervalos de reporte.**
- **Semanal:** horas y CPI dentro del informe semanal de seguimiento.
- **Mensual:** informe de costos al cliente el último día hábil de cada mes,
  con PV, EV, AC, CPI y EAC, y la curva S real sobre la planificada.
- **En cada hito:** cierre de costos del incremento, que sirve de soporte para
  el pago del hito ([[08b-Contrato]]).

**Cuándo se actúa.**

| Zona | Condición | Acción |
|---|---|---|
| Verde | CPI ≥ 0,95 | Ninguna. |
| Amarilla | CPI entre 0,90 y 0,95 | Se analiza la causa por actividad y rol, se ajusta la asignación y se revisa la productividad usada en la estimación (sección 5.1.1). |
| Roja | CPI < 0,90, o EAC mayor que la línea base más la contingencia que queda | Se presenta al responsable de la consultora y al cliente (CMMI GP 2.10): se usa la reserva de gestión o se negocia alcance según el control de cambios. |

**Uso de las reservas.**
- **Contingencia:** solo cuando se materializa un riesgo del registro. La
  autoriza el líder y el gasto se registra contra el issue `[RSG-XX]`
  correspondiente.
- **Gestión:** para imprevistos que no estaban en el registro y para los
  cambios menores que el contrato permite absorber (hasta 3 días hábiles de
  trabajo). La autoriza el responsable de la consultora.
- Lo que no alcance a cubrir ninguna reserva se tramita como cambio de valor
  del contrato.

**Herramientas.** La hoja del presupuesto de 06b, con columnas de PV, EV y AC
por semana. Además, una alerta de presupuesto en la facturación de Firebase al
50 %, 90 % y 100 % del gasto mensual previsto, porque el costo de la nube crece
con el número de usuarios y de recordatorios (RSG-09).

### 6.5 Plan de aseguramiento de la calidad

*Pendiente — a cargo de @DavidCastro88 (T32).*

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

*Pendiente — a cargo de @DavidCastro88 (T32).*

---

## 8. Planes de los procesos de soporte

*Pendiente — a cargo de @DavidCastro88 (T32).*

### 8.1 Supervisión del proyecto y entorno de trabajo
*Pendiente.*

### 8.2 Gestión de decisiones
*Pendiente.*

### 8.3 Gestión de riesgos
*Pendiente.*

### 8.4 Gestión de la configuración
*Pendiente.*

### 8.5 Gestión de la información
*Pendiente.* (Documentación; comunicación y publicidad.)

### 8.6 Aseguramiento de la calidad
*Pendiente.*

### 8.7 Medición
*Pendiente.*

### 8.8 Revisiones y auditorías
*Pendiente.*

### 8.9 Verificación y validación
*Pendiente.*

---

## 9. Planes adicionales

**Brecha:** el contrato no exige planes adicionales (por ejemplo, de
seguridad física, de pruebas independientes o de soporte posterior a la
entrega). La garantía después de la aceptación, si el contrato la fija, se
documentará como plan adicional en la siguiente versión del PMP.

## 10. Anexos e índice

- **Anexos:** hoja del análisis de puntos de función
  ([fpa-vetreminder.xlsx](archivos/fpa-vetreminder.xlsx)) y hoja del cronograma
  ([cronograma-pert-vetreminder.xlsx](archivos/cronograma-pert-vetreminder.xlsx)).
- **Índice:** **brecha.** La wiki no genera un índice alfabético; la tabla de
  contenido y la búsqueda de la wiki cumplen esa función.

---

## Resumen de brechas frente a la ISO/IEC/IEEE 16326

| Sección | Situación |
|---|---|
| Página de firmas | Pendiente hasta la firma del contrato. |
| 1.1.4 y 5.2.4 Presupuesto | Las cifras (costo por actividad, reservas y total) se completan en [[06b-Presupuesto-Curva-S]]. Los pagos por hito ya están fijados en [[08b-Contrato]]. |
| 4.2 Plan de mejora de procesos | Parcial: solo mejoras dentro del proyecto; no hay programa organizacional. |
| 6.6 Gestión de subcontratistas | No aplica: no hay subcontratistas. |
| 9 Planes adicionales | No hay planes adicionales exigidos. |
| 10 Índice | No se genera índice alfabético. |
