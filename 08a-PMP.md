# Paso 8.2 — Plan de Gestión del Proyecto (PMP)

> Estructura según la **Figura 1 — «Format of a project management plan»**
> de la ISO/IEC/IEEE 16326:2009, en el mismo orden que exige la norma
> (cláusula 5: *«The PMP shall contain all the items in Figure 1, ordered as
> shown in Figure 1»*). Cada sección resume cómo el proyecto la satisface y
> enlaza al detalle solo como referencia. Las secciones sin contenido del
> proyecto se declaran como **brecha**.
>
> **Estado de redacción:** cláusulas 1 a 4, 6.1, 6.2 y 6.7 por @JemPak;
> cláusulas 5, 6.3 y 6.4 a cargo de @ByronArenilla; cláusulas 6.5, 7 y 8 a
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

**Pagos.** *Pendiente:* la forma de pago atada a la aceptación de cada hito se
resume aquí cuando quede fijada en el contrato ([[08b-Contrato]]).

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

*Pendiente — a cargo de @ByronArenilla (T31).*

### 5.1 Inicio del proyecto

*Pendiente:* plan de estimación (FPA y Planning Poker, [[06a-Intro-Estimacion]]),
plan de personal, plan de adquisición de recursos y plan de capacitación.

### 5.2 Planes de trabajo del proyecto

*Pendiente:* actividades de trabajo, asignación del cronograma, de los recursos
y del presupuesto, y plan de adquisiciones
([[06c-Cronograma-PERT-Ruta-Critica]], [[06b-Presupuesto-Curva-S]]).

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

*Pendiente — a cargo de @ByronArenilla (T31).*

### 6.4 Plan de control del presupuesto

*Pendiente — a cargo de @ByronArenilla (T31).*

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
| 1.1.4 Presupuesto y pagos | Pendiente de [[06b-Presupuesto-Curva-S]] y [[08b-Contrato]]. |
| 4.2 Plan de mejora de procesos | Parcial: solo mejoras dentro del proyecto; no hay programa organizacional. |
| 6.6 Gestión de subcontratistas | No aplica: no hay subcontratistas. |
| 9 Planes adicionales | No hay planes adicionales exigidos. |
| 10 Índice | No se genera índice alfabético. |
