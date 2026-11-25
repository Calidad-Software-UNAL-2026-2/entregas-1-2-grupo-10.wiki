# Paso 4.1-4.2 — Declaración de Alcance, EDT y Entregables

Esta página delimita qué construirá la consultora para VetReminder y qué no.
Toma como entrada el enunciado, la extensión del Paso 1
([[01-Extension-Modelo-Verbal]]), las necesidades del negocio
([[02c-Necesidades-Negocio]]), los requisitos registrados como Issues y el
ciclo de vida incremental definido en [[04c-Modelo-Ciclo-Vida]] a partir del
mapa de procesos de [[03a-Mapa-Procesos-Caracterizacion]]. Sigue la actividad *a) Definir el proyecto* del
proceso 6.3.1 de la ISO/IEC/IEEE 12207:2017 (tareas 1, 2 y 4) y la práctica
**CMMI PP SP 1.1 Estimar el alcance del proyecto**, como se explica en
[[04a-Tailoring-Normativo-Planificacion-Proyecto]].

## 1. Objetivos del proyecto

| ID | Tipo | Objetivo | Origen |
| -- | ---- | -------- | ------ |
| O-1 | General (negocio) | Aumentar la tasa de cumplimiento de vacunaciones y visitas veterinarias de las mascotas registradas. | Enunciado, objetivos generales · N-1 |
| O-2 | General (negocio) | Facilitar la comunicación entre dueños y veterinarios. | Enunciado, objetivos generales · N-2, N-5 |
| O-3 | Específico (producto) | Construir un sistema de notificaciones programadas que genere los recordatorios al registrar la mascota y los envíe por push y correo. | Enunciado, objetivos específicos · N-1, N-3 · MOD-04 |
| O-4 | Específico (producto) | Construir el registro del historial médico de cada mascota, alimentado por el dueño, el veterinario y, cuando sea posible, el sistema de la clínica. | Enunciado, objetivos específicos · N-5 · MOD-03, MOD-05 |
| O-5 | Específico (producto) | Habilitar consultas rápidas entre dueños y su veterinario vinculado. | Enunciado, objetivos específicos · N-2 · MOD-06 |
| O-6 | Específico (producto, extensión del equipo) | Permitir que varios cuidadores compartan el perfil de una mascota sin duplicar dosis ni olvidar cuidados. | [[01-Extension-Modelo-Verbal]] · N-6 · MOD-07 |
| O-7 | De proyecto | Entregar VetReminder en 6 meses (a más tardar el 30 de julio de 2027), en tres incrementos aceptados por el cliente, dentro del presupuesto de [[06b-Presupuesto-Curva-S]]. | Enunciado: «duración estimada [...] de seis meses» |
| O-8 | De proyecto (calidad) | Cumplir los requisitos de calidad medibles del enunciado: respuesta ≤ 2 s, disponibilidad del 99,9 %, SUS > 80, índice de fallos < 1 % y cambios desplegados en ≤ 48 h. | Enunciado, requisitos no funcionales y de calidad · MOD-00 |
| O-9 | De proyecto (medición del negocio) | Dejar instalado el instrumento para medir la meta del 70 %: una encuesta dentro de la app con línea base al registrarse y medición a los 6 y 12 meses. | N-4 |

> **Sobre la meta del 70 %.** La meta de que «al menos un 70 % de los
> usuarios reporten una mejora» se mide al finalizar el primer año de
> **implementación**, es decir, después del cierre de este proyecto de
> 6 meses. Por eso no puede ser un criterio de aceptación del contrato. Lo que
> sí entra en el alcance es construir el instrumento (O-9) y el panel de
> cumplimiento de las clínicas (RF-30), para que el cliente pueda medirla.

## 2. Restricciones del proyecto

| Tipo | Restricción |
| ---- | ----------- |
| Gestión: tiempo | 6 meses calendario, de febrero a julio de 2027 (26 semanas). Descontando los 8 festivos de Colombia del periodo, hay 122 días hábiles disponibles. |
| Gestión: entregas | Tres incrementos, cada uno con su acta de aceptación. El acta de un incremento se firma antes de la **integración** del siguiente (ACT-15 y ACT-20); el diseño y la implementación del siguiente pueden empezar antes ([[04c-Modelo-Ciclo-Vida]]). Cada incremento cierra un hito (Milestone). |
| Gestión: costo | Presupuesto total de COP 335,53 millones, con las reservas de contingencia y de gestión, y valor del contrato de COP 459,17 millones con utilidad e IVA ([[06b-Presupuesto-Curva-S]]). Cualquier ampliación pasa por el control de cambios del contrato ([[08b-Contrato]]). |
| Gestión: equipo | Seis personas, equivalentes a 5 de tiempo completo: líder (medio tiempo), 2 desarrolladores móviles, 1 desarrollador *backend*, 1 diseñador UX/UI (medio tiempo) y 1 analista de pruebas ([[06c-Cronograma-PERT-Ruta-Critica]]). |
| Tecnológica | App móvil para Android e iOS desarrollada con **React Native** desde un único código fuente. |
| Tecnológica | Datos, autenticación, archivos, notificaciones y alojamiento del portal sobre **Firebase** (INT-01 a INT-04, INT-13 e INT-14). La disponibilidad del 99,9 % queda limitada por el acuerdo de nivel de servicio de Firebase. |
| Tecnológica | Integración con las clínicas por **API** (INT-07). Solo es posible con clínicas que tengan un sistema con API documentada. |
| Tecnológica | Android e iOS limitan las tareas en segundo plano y pueden retrasar notificaciones; Apple exige APNs (INT-05). |
| Externa | Publicación sujeta a las políticas y a la revisión de Google Play y App Store (INT-09). |
| Legal | Tratamiento de datos personales según la **Ley 1581 de 2012** (consentimiento, finalidad, derechos de los titulares). |
| Legal | Las consultas rápidas no pueden presentarse como diagnóstico: el ejercicio de la medicina veterinaria está regulado (Ley 576 de 2000). |

## 3. Qué entra en el alcance

**Producto (por incremento):**

- **Incremento 1 (hito H2):** cuentas, roles y acceso ([MOD-01](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/2)); perfiles de
  mascotas ([MOD-02](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/3)); motor de recordatorios automáticos y manuales con
  notificaciones push y correo ([MOD-04](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/55)); requisitos transversales de
  [MOD-00](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/1).
- **Incremento 2 (hito H3):** historial médico ([MOD-03](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/54)); portal web para
  veterinarios y clínicas con avisos, recordatorios de chequeo y panel de
  cumplimiento ([MOD-05](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/20)); consultas rápidas con fotos y alerta de síntomas de
  alarma ([MOD-06](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/21)).
- **Incremento 3 (hito H4):** conector con los sistemas de las clínicas que
  tengan API, con importación CSV como alternativa (RF-31, INT-07); cuidadores
  compartidos ([MOD-07](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/22), extensión del equipo).
- **Plantillas de vacunación automáticas** para perros y gatos, validadas por
  un veterinario de las clínicas piloto. Para las demás especies, el dueño o
  el veterinario programan los recordatorios a mano.
- Encuesta de seguimiento dentro de la app para medir la meta del 70 % (O-9),
  disponible desde el incremento 1 para tomar la línea base en el piloto
  (RSG-05).

**Entregables del proyecto:**

- App VetReminder 1.0 publicada en Google Play y App Store.
- Portal veterinario web en producción (Firebase Hosting).
- Código fuente, documentación técnica, manual de usuario y manual del portal.
- Capacitación a los veterinarios de las clínicas piloto.
- Actas de aceptación de cada incremento y de la entrega final.
- Plan de gestión del proyecto ([[08a-PMP]]) y contrato ([[08b-Contrato]]).
- Informes de verificación con las mediciones de los RNF (SUS, disponibilidad,
  tiempos de respuesta, índice de fallos).

## 4. Qué NO entra en el alcance

- **Compra de productos veterinarios** dentro de la app. El enunciado la
  menciona como expansión futura.
- **Conexión con dispositivos *wearables*** para mascotas. También es una
  expansión futura del enunciado.
- **Telemedicina o diagnóstico remoto:** videollamadas, fórmulas médicas o
  diagnósticos formales. Las consultas rápidas son solo orientación.
- **Cobro de consultas o pagos** dentro de la app: no hay pasarela de pagos.
- **Integración con clínicas sin API** o con APIs no documentadas al inicio del
  incremento 3: para ellas se usa el registro manual en el portal o la
  importación CSV.
- **Digitalización de historiales en papel** o migración masiva de datos
  antiguos de las clínicas.
- **Plantillas automáticas de vacunación para especies distintas de perros y
  gatos** (aves, exóticos, animales de granja).
- **Operación y mantenimiento después de la aceptación final** (procesos
  6.4.12 y 6.4.13, omitidos en 03a), salvo la garantía que fije el contrato.
- Idiomas distintos del español y versión de la app para dueños en navegador
  web (los dueños usan la app móvil; el portal web es solo para veterinarios y
  clínicas).

> Los criterios de aceptación y las exclusiones no se redactan como
> secciones separadas: quedan cubiertos implícitamente por los
> requisitos no funcionales y por lo declarado aquí como fuera de alcance.

## 5. EDT / WBS

La EDT está basada en los entregables y en el ciclo de vida incremental de
[[04c-Modelo-Ciclo-Vida]] (tarea 4 de 6.3.1.3 a). El nivel 2
tiene una rama de gestión, una de línea base técnica, una por cada incremento
y una de entrega final. Cada rama del nivel 2, salvo la de gestión, cierra en
un **Milestone** de GitHub (H1 a H5). Cada paquete del nivel 3 es una
actividad **ACT-XX** del cronograma del Paso 6
([[06c-Cronograma-PERT-Ruta-Critica]]). Los paquetes 1.1.2 a 1.1.5 son
gestión del líder: no se programan como actividades propias, sino que se
cuestan como su dedicación de medio tiempo durante los 114 días
([[06b-Presupuesto-Curva-S]], línea GC). De ellos, 1.1.2 a 1.1.4 son continuos y
1.1.5 se hace al final, dentro de las fechas de ACT-25.

Los procesos 6.4.3 y 6.4.4 se repiten en cada incremento
([[04c-Modelo-Ciclo-Vida]]). En 1.2.1 y 1.2.2 se establecen la línea base de
requisitos y la arquitectura base; en 1.3.1, 1.4.1 y 1.5.1 solo se ajustan para
el incremento, junto con su diseño detallado. Por eso no tienen un paquete
aparte.

![EDT de VetReminder](images/edt-vetreminder.png)

_Fuente editable del diagrama: `images/edt-vetreminder.svg`._

| EDT | Paquete de trabajo | Actividad | Hito |
| --- | ------------------ | --------- | ---- |
| **1.1** | **Gestión del proyecto** | | Transversal |
| 1.1.1 | Inicio, plan detallado y contrato | ACT-01 | H1 |
| 1.1.2 | Seguimiento y control semanal | Esfuerzo continuo | — |
| 1.1.3 | Gestión de riesgos | Esfuerzo continuo | — |
| 1.1.4 | Configuración y aseguramiento de la calidad | Esfuerzo continuo | — |
| 1.1.5 | Cierre y lecciones aprendidas | Gestión, en las fechas de ACT-25 | H5 |
| **1.2** | **Línea base técnica** | | **H1** |
| 1.2.1 | Requisitos refinados y validados con clínicas piloto | ACT-02 | H1 |
| 1.2.2 | Arquitectura de la solución | ACT-03 | H1 |
| 1.2.3 | Entorno de desarrollo, Firebase y CI/CD | ACT-04 | H1 |
| 1.2.4 | Sistema de diseño accesible y prototipos | ACT-05 | H1 |
| **1.3** | **Incremento 1: cuentas, mascotas y recordatorios** | | **H2** |
| 1.3.1 | Ajuste de requisitos y arquitectura, y diseño detallado | ACT-06 | H2 |
| 1.3.2 | MOD-01 Cuentas y MOD-02 Mascotas | ACT-07 | H2 |
| 1.3.3 | MOD-04 Recordatorios, push y correo | ACT-08 | H2 |
| 1.3.4 | Integración y verificación | ACT-09 | H2 |
| 1.3.5 | Transición y validación (piloto, SUS) | ACT-10 | H2 |
| **1.4** | **Incremento 2: historial, portal y consultas** | | **H3** |
| 1.4.1 | Ajuste de requisitos y arquitectura, y diseño detallado | ACT-11 | H3 |
| 1.4.2 | MOD-03 Historial médico | ACT-12 | H3 |
| 1.4.3 | MOD-05 Portal veterinario | ACT-13 | H3 |
| 1.4.4 | MOD-06 Consultas rápidas | ACT-14 | H3 |
| 1.4.5 | Integración y verificación | ACT-15 | H3 |
| 1.4.6 | Transición y validación | ACT-16 | H3 |
| **1.5** | **Incremento 3: clínicas y cuidadores compartidos** | | **H4** |
| 1.5.1 | Ajuste de requisitos y arquitectura, diseño detallado y acuerdos técnicos con clínicas | ACT-17 | H4 |
| 1.5.2 | Conector con clínicas (INT-07) | ACT-18 | H4 |
| 1.5.3 | MOD-07 Cuidadores compartidos | ACT-19 | H4 |
| 1.5.4 | Integración y pruebas de sistema | ACT-20 | H4 |
| 1.5.5 | Transición y validación | ACT-21 | H4 |
| **1.6** | **Entrega final** | | **H5** |
| 1.6.1 | Documentación y manuales | ACT-22 | H5 |
| 1.6.2 | Capacitación a veterinarios y clínicas | ACT-23 | H5 |
| 1.6.3 | Publicación v1.0 en las tiendas | ACT-24 | H5 |
| 1.6.4 | Aceptación final | ACT-25 | H5 |

**Trabajo del alcance sin paquete propio.** Se hace dentro de estos paquetes:

| Trabajo | Paquete donde se hace |
| ------- | --------------------- |
| Requisitos transversales de MOD-00 | Se resuelven en la arquitectura (1.2.2), el sistema de diseño (1.2.4) y la implementación de cada módulo, y se verifican en 1.3.4, 1.4.5 y 1.5.4 |
| Plantillas de vacunación de perros y gatos | Se validan con un veterinario en 1.2.1 y se construyen en 1.3.3 |
| Encuesta de la meta del 70 % (O-9) | Se acuerda con el cliente en 1.2.1, se construye en 1.3.2 y toma su línea base en 1.3.5 |
| Medición (proceso 6.3.7) | Las medidas de gestión, en 1.1.2; las de los RNF, en 1.3.4, 1.4.5 y 1.5.4; el SUS, en 1.3.5, 1.4.6 y 1.5.5 |

## 6. Índice de entregables del proyecto

A continuación se enumeran todos los artefactos que componen este proyecto, dónde viven y qué contienen, a modo de índice rápido de todo el repositorio.

| Artefacto                                         | Ubicación                                                                                          | Contenido, según la rúbrica                                                                                                                                                                                                                |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Extensión del modelo verbal                       | Wiki: `01-Extension-Modelo-Verbal`                                                                 | Funcionalidad adicional no contemplada explícitamente en el enunciado, junto con el requisito de calidad asociado, señaladas como decisión del equipo.                                                                                     |
| Tailoring de requisitos (referencia)              | Wiki: `02a-Tailoring-Normativo-Requisitos`                                                         | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI, articulado con BABOK v3, para el proceso de requisitos. Material de referencia, no es un entregable evaluable por sí mismo.                                                  |
| Actores                                           | Wiki: `02b-Actores`                                                                                | Actores y roles mencionados o inferibles del modelo verbal y de su extensión.                                                                                                                                                              |
| Necesidades del negocio                           | Wiki: `02c-Necesidades-Negocio`                                                                    | El porqué de alto nivel del proyecto: qué problema de negocio resuelve.                                                                                                                                                                    |
| Necesidades de los interesados                    | Wiki: `02d-Necesidades-Interesados`                                                                | Necesidades derivadas de los actores y de las necesidades de negocio: qué requiere cada actor para que la necesidad de negocio se satisfaga.                                                                                               |
| Requisitos de interfaz                            | Wiki: `02e-Requisitos-Interfaz`                                                                    | Interacciones con otros sistemas o servicios mencionados o inferidos (APIs, pasarelas de pago, notificaciones, etc.).                                                                                                                      |
| Requisitos funcionales/no funcionales             | Issues: módulos (`tipo:modulo`, issues padre) y requisitos (`tipo:funcional` / `tipo:no-funcional`, sub-issues) + Project, vista **Registro de Requisitos** | Requisitos de solución: funcionales, agrupados por módulo del sistema, y no funcionales.                                                                                                                                                   |
| Mapa de procesos (completo)                       | Wiki: `03a-Mapa-Procesos-Caracterizacion`                                                           | Selección justificada de los procesos del ciclo de vida (estratégicos, de apoyo y clave), con su desglose de Entradas, Actividades, Salidas y Recursos, y el diagrama del mapa de procesos resultante.                                     |
| Mapa de procesos (clave, generado)                | `docs/mapa-procesos.md`                                                                            | Representación interactiva, generada por el workflow de GitHub Actions, de las Entradas, Actividades, Salidas y Recursos de los procesos clave seleccionados.                                                                              |
| Tailoring de planificación (referencia)           | Wiki: `04a-Tailoring-Normativo-Planificacion-Proyecto`                                             | Ejemplo resuelto de _tailoring_ de ISO/IEC/IEEE 12207 y CMMI para el proceso de planificación del proyecto. Material de referencia, no es un entregable evaluable por sí mismo.                                                            |
| Alcance, EDT y entregables                        | Wiki: `04b-Declaracion-Alcance`                                                                    | Objetivos, restricciones, declaración de alcance (qué entra y qué no entra en el proyecto) y Estructura de Desglose del Trabajo (EDT/WBS), con su diagrama correspondiente.                                                                |
| Modelo de ciclo de vida                           | Wiki: `04c-Modelo-Ciclo-Vida`                                                                      | Definición formal y justificada del modelo de ciclo de vida del proyecto, a partir del mapa de procesos del Paso 3, con su representación gráfica.                                                                                         |
| Introducción a gestión de riesgos                 | Wiki: `05a-Intro-Gestion-Riesgos`                                                                   | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la gestión de riesgos, con cita textual de las cláusulas seleccionadas, e introducción de cómo el equipo la abordará.                                                                  |
| Registro de riesgos                               | Issues (label `riesgo`) + Project, vista **Registro de Riesgos**                                   | Riesgos identificados, documentados con causa, efecto, responsable, análisis cualitativo (probabilidad × impacto) y plan de acción, consolidados como línea base de riesgos del proyecto.                                                  |
| Introducción a estimación + FPA/Planning Poker    | Wiki: `06a-Intro-Estimacion`                                                                        | _Tailoring_ de ISO/IEC/IEEE 12207 y CMMI aplicado a la estimación, el cronograma y el presupuesto, con cita textual de las cláusulas seleccionadas; estimación de esfuerzos mediante Análisis de Puntos de Función (FPA) y Planning Poker. |
| Cronograma, PERT y ruta crítica                   | Issues (label `actividad`) + Project, vista **Roadmap**                                            | Cronograma por hitos y actividades, con estimación PERT (optimista, más probable, pesimista), análisis de ruta crítica y diagrama de Gantt.                                                                                                |
| Cronograma: PERT, ruta crítica y Gantt (hoja de trabajo) | Wiki: `06c-Cronograma-PERT-Ruta-Critica` | Tabla PERT y CPM de las 25 actividades, ruta crítica, probabilidad de cumplir el plazo, hitos y Gantt semanal, con la hoja de cálculo adjunta. Es la fuente de los Milestones y de los issues `[ACT-XX]`. |
| Presupuesto y curva S                             | Wiki: `06b-Presupuesto-Curva-S`                                                                     | Presupuesto con reservas de contingencia y de gestión, integrado en una tabla o gráfico de curva S.                                                                                                                                        |
| Aplicación normativa (identificación y selección) | Wiki: `07a-Aplicacion-Normativa`                                                                   | Identificación de los procesos involucrados en la gestión de calidad, riesgos y ruta crítica, y selección justificada de un mínimo de tres procesos críticos, siguiendo el principio de Pareto.                                            |
| Caracterización de procesos (una por proceso)     | Wiki: `07b-Molde-Caracterizacion-Proceso` (molde, no se modifica) y una página por proceso (`07c-Proceso-<Nombre>`, `07d-Proceso-<Nombre>`, ...)                  | Caracterización de cada proceso seleccionado según ISO/IEC/IEEE 12207 y CMMI, con cita textual de cada cláusula, y narrativa de implementación que integra explícitamente todos los elementos seleccionados.                               |
| PMP                                               | Wiki: `08a-PMP`                                                                                    | Estructura del Plan de Gestión del Proyecto según la ISO 16326:2009, con la cobertura explícita de cada sección de la norma a partir de lo desarrollado en los Pasos 1 a 7.                                                                |
| Contrato                                          | Wiki: `08b-Contrato`                                                                               | Contrato del proyecto, según la forma y estructura explicada en clase.                                                                                                                                                                     |

> **Nota:** cualquier página de wiki nueva que se genere durante el proyecto (por ejemplo, al duplicar el molde de caracterización del Paso 7 para procesos adicionales) debe añadirse **tanto a este índice como a la barra de navegación** (`_Sidebar.md`). Un artefacto que no aparece en ninguno de los dos lugares se considera, a efectos prácticos, inexistente para quien lo califica.
