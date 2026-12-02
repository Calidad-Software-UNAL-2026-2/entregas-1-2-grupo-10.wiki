# Paso 3 — Mapa de Procesos y Modelo de Ciclo de Vida

## 1. Qué se hace aquí y qué se hace en GitHub Actions

Esta página es el lugar donde se caracteriza el **mapa de procesos completo** del proyecto: procesos **estratégicos**, **de apoyo** y **clave/misionales**.

El workflow de GitHub Actions (`.github/workflows/mapa-procesos-*.yml`), que genera `docs/mapa-procesos.md`, **solo representa los procesos clave/misionales** — es decir, los procesos técnicos del ciclo de vida del software (p. ej. Requisitos, Diseño, Implementación, Testing). Los procesos estratégicos y de apoyo **no se representan ahí**: se caracterizan únicamente en esta página.

En resumen:

| Tipo de proceso | Dónde se caracteriza |
|---|---|
| Estratégico | Solo aquí |
| De apoyo | Solo aquí |
| Clave / misional | Aquí **y** en `docs/mapa-procesos.md` (vía el workflow de Actions) |

## 2. Selección y tailoring de procesos

VetReminder es una app móvil con un portal para veterinarios, que se
desarrolla en seis meses por un equipo pequeño y se entrega a un cliente
mediante contrato (Paso 8). Con ese contexto se seleccionaron 16 procesos de
la ISO/IEC/IEEE 12207:2017. Los procesos clave siguen un ciclo de vida
**incremental**: el 6.4.2 se ejecuta una vez al inicio y los procesos del
6.4.3 al 6.4.11 se repiten en cada incremento.

| Incremento | Contenido | Módulos |
|---|---|---|
| 1 | Cuentas, perfiles de mascotas, recordatorios y notificaciones | MOD-00, MOD-01, MOD-02, MOD-04 |
| 2 | Historial médico, portal veterinario y consultas rápidas | MOD-03, MOD-05, MOD-06 |
| 3 | Integración con los sistemas de las clínicas y cuidadores compartidos (extensión del Paso 1) | MOD-05 (INT-07), MOD-07 |

> El modelo de ciclo de vida se define formalmente en [[04c-Modelo-Ciclo-Vida]].
> Si allí cambia, el orden de los procesos clave de esta página se ajusta.

| Proceso ISO/IEC/IEEE 12207:2017 | Tipo | Decisión |
|---|---|---|
| 6.1.2 Suministro | Estratégico | Se incluye |
| 6.3.1 Planificación del proyecto | Estratégico | Se incluye |
| 6.3.2 Evaluación y control del proyecto | Estratégico | Se incluye |
| 6.3.4 Gestión de riesgos | De apoyo | Se incluye |
| 6.3.5 Gestión de la configuración | De apoyo | Se incluye |
| 6.3.7 Medición | De apoyo | Se incluye |
| 6.3.8 Aseguramiento de la calidad | De apoyo | Se incluye |
| 6.4.2 Definición de necesidades y requisitos de los interesados | Clave | Se incluye |
| 6.4.3 Definición de requisitos del sistema/software | Clave | Se incluye |
| 6.4.4 Definición de la arquitectura | Clave | Se incluye |
| 6.4.5 Definición del diseño | Clave | Se incluye |
| 6.4.7 Implementación | Clave | Se incluye |
| 6.4.8 Integración | Clave | Se incluye |
| 6.4.9 Verificación | Clave | Se incluye |
| 6.4.10 Transición | Clave | Se incluye |
| 6.4.11 Validación | Clave | Se incluye |
| 6.1.1 Adquisición | — | Se omite: el equipo es el proveedor, no el comprador. |
| 6.2.1 a 6.2.6 Procesos organizacionales | — | Se omiten: el proyecto no tiene una organización permanente detrás que gestione portafolio, infraestructura o personal. |
| 6.3.3 Gestión de decisiones | — | Se omite como proceso aparte: las decisiones se registran en la wiki y en los issues dentro de 6.3.1 y 6.3.2. |
| 6.3.6 Gestión de la información | — | Se omite como proceso aparte: la wiki y el repositorio la cubren dentro de 6.3.5. |
| 6.4.1 Análisis de la misión del negocio | — | Se omite: el enunciado ya define el problema, los objetivos y la oportunidad de negocio. |
| 6.4.6 Análisis del sistema | — | Se omite: no hay alternativas técnicas complejas que modelar; el enunciado fija React Native y Firebase. |
| 6.4.12 Operación, 6.4.13 Mantenimiento y 6.4.14 Disposición | — | Se omiten: la operación y la evolución del producto después de la aceptación final quedan a cargo del cliente. La garantía de 60 días ([[08a-PMP]], 9.1) no se trata como un proceso de mantenimiento aparte: solo corrige defectos de requisitos ya aceptados, y cada corrección pasa por el mismo ciclo de implementación, verificación y transición (6.4.7 a 6.4.10) con la gestión de la configuración. La meta de mantenibilidad de 48 horas se cubre desde el diseño y la configuración. |

## 3. Molde de caracterización (copiar y pegar por cada proceso)

Use este bloque una vez por cada proceso seleccionado, sin importar su tipo:

```
### Proceso: <Nombre del proceso>

- **Tipo:** Estratégico / De apoyo / Clave
- **Justificación de la selección:** <por qué se incluye este proceso en el tailoring del proyecto>
- **Entradas:** <...>
- **Actividades:** <...>
- **Salidas:** <...>
- **Recursos:** <...>
```

### 3.1 Procesos estratégicos

### Proceso: 6.1.2 Suministro

- **Tipo:** Estratégico
- **Justificación de la selección:** El equipo desarrolla VetReminder para un cliente y formaliza el acuerdo en un contrato (Paso 8). Este proceso fija qué se entrega, cuándo y con qué criterios de aceptación.
- **Entradas:** Enunciado del proyecto, declaración de alcance ([[04b-Declaracion-Alcance]]), presupuesto ([[06b-Presupuesto-Curva-S]]) e hitos del cronograma.
- **Actividades:** Preparar la propuesta, negociar y firmar el contrato, entregar cada incremento según los hitos acordados y cerrar el acuerdo con la aceptación del cliente.
- **Salidas:** Contrato firmado ([[08b-Contrato]]), actas de aceptación de cada incremento.
- **Recursos:** Plantilla de contrato vista en clase, Milestones de GitHub, Ley 1581 de 2012 para el tratamiento de datos personales.

### Proceso: 6.3.1 Planificación del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Sin un plan no hay forma de cumplir los seis meses ni de repartir el trabajo entre los incrementos. Su tailoring está en [[04a-Tailoring-Normativo-Planificacion-Proyecto]] y [[06a-Intro-Estimacion]].
- **Entradas:** Línea base de requisitos (Issues de los módulos), declaración de alcance y EDT, modelo de ciclo de vida.
- **Actividades:** Definir el proyecto y su EDT, estimar el esfuerzo con Puntos de Función y Planning Poker, construir el cronograma con PERT y ruta crítica, calcular el presupuesto y las reservas.
- **Salidas:** Cronograma (vista «Roadmap» del Project), presupuesto y curva S, PMP ([[08a-PMP]]).
- **Recursos:** GitHub Projects y Milestones, hoja de cálculo para FPA y PERT, ISO/IEC/IEEE 16326 para la estructura del PMP.

### Proceso: 6.3.2 Evaluación y control del proyecto

- **Tipo:** Estratégico
- **Justificación de la selección:** Con tres incrementos y un plazo fijo, el equipo necesita detectar a tiempo los retrasos en la ruta crítica y corregirlos antes del cierre de cada incremento.
- **Entradas:** Cronograma y presupuesto línea base, estado de los Issues y Milestones, registro de riesgos.
- **Actividades:** Comparar el avance real con el plan al cierre de cada semana y de cada incremento, analizar las desviaciones de las actividades críticas y definir acciones correctivas.
- **Salidas:** Informe de avance por incremento, acciones correctivas registradas como Issues, cronograma actualizado.
- **Recursos:** Vista «Roadmap» del Project, Milestones, reuniones de seguimiento del equipo.

### 3.2 Procesos de apoyo

### Proceso: 6.3.4 Gestión de riesgos

- **Tipo:** De apoyo
- **Justificación de la selección:** El proyecto tiene riesgos concretos desde el inicio: clínicas sin API, límites de las notificaciones push en iOS y Android, datos personales bajo la Ley 1581 y el 99,9 % de disponibilidad atado al SLA de Firebase. Su tailoring está en [[05a-Intro-Gestion-Riesgos]].
- **Entradas:** Requisitos, supuestos de [[02e-Requisitos-Interfaz]], cronograma y presupuesto.
- **Actividades:** Identificar los riesgos, estimar su probabilidad e impacto, definir la estrategia y el plan de acción y revisarlos al cierre de cada incremento.
- **Salidas:** Registro de riesgos (Issues con label `riesgo` y vista «Registro de Riesgos»), reserva de contingencia del presupuesto.
- **Recursos:** Formulario de Issue «Riesgo», GitHub Projects.

### Proceso: 6.3.5 Gestión de la configuración

- **Tipo:** De apoyo
- **Justificación de la selección:** Seis personas (el líder, dos desarrolladores móviles, uno *backend*, el diseño UX/UI de medio tiempo y el analista de pruebas) trabajan en paralelo sobre el código, la wiki y los Issues. Hace falta controlar las versiones y las líneas base para no perder cambios y para cumplir la meta de desplegar cambios en máximo 48 horas.
- **Entradas:** Código fuente, páginas de la wiki, Issues de requisitos y riesgos.
- **Actividades:** Definir los elementos de configuración, versionarlos en Git, establecer una línea base al cierre de cada incremento y controlar los cambios mediante pull requests revisados.
- **Salidas:** Repositorio versionado, líneas base etiquetadas por incremento, historial de cambios trazable.
- **Recursos:** GitHub (repositorio, wiki, Issues, Projects y Actions).

### Proceso: 6.3.7 Medición

- **Tipo:** De apoyo
- **Justificación de la selección:** El enunciado fija requisitos de calidad medibles: respuesta ≤ 2 s, disponibilidad del 99,9 %, SUS > 80, fallos < 1 % y cambios en ≤ 48 h, además de la meta del 70 % de usuarios con mejor seguimiento. Sin medición no se puede demostrar que se cumplen.
- **Entradas:** Requisitos no funcionales con su métrica y umbral, plan de pruebas.
- **Actividades:** Definir cómo y cuándo se mide cada métrica, recolectar los datos en pruebas y en producción y reportar los resultados al cierre de cada incremento.
- **Salidas:** Informe de métricas por incremento, alertas cuando una métrica supera su umbral.
- **Recursos:** Firebase Performance Monitoring y Crashlytics (INT-08), cuestionario SUS, hoja de cálculo.

### Proceso: 6.3.8 Aseguramiento de la calidad

- **Tipo:** De apoyo
- **Justificación de la selección:** La aplicación maneja datos de salud de las mascotas y datos personales de los dueños, y debe ser usable por personas de todas las edades. El equipo necesita verificar de forma objetiva que los procesos y productos cumplen lo acordado.
- **Entradas:** PMP, requisitos, estándares de codificación y de accesibilidad, resultados de las mediciones.
- **Actividades:** Revisar los artefactos de cada incremento contra sus criterios, auditar que los procesos se sigan, registrar las no conformidades y hacerles seguimiento hasta su cierre.
- **Salidas:** Informes de revisión, no conformidades registradas como Issues, evidencia de revisión cruzada.
- **Recursos:** Checklist de la rúbrica, revisiones en pull requests, Issues de GitHub.

### 3.3 Procesos clave / misionales

> Recuerde: estos procesos, además de caracterizarse aquí, deben quedar representados en `docs/mapa-procesos.md` mediante el workflow de GitHub Actions correspondiente (flujo único o paralelo, según el modelo de ciclo de vida) — ver el `README.md` del repositorio.

Como el ciclo de vida es incremental y no tiene ramas simultáneas, corresponde
el workflow de **flujo único**. El orden de los jobs es el de esta sección.

### Proceso: 6.4.2 Definición de necesidades y requisitos de los interesados

- **Tipo:** Clave
- **Justificación de la selección:** Es el punto de partida: convierte el enunciado y su extensión en actores y necesidades. Se ejecuta una vez al inicio y se revisa solo si cambia el alcance. Su tailoring está en [[02a-Tailoring-Normativo-Requisitos]].
- **Entradas:** Enunciado de VetReminder, extensión del modelo verbal ([[01-Extension-Modelo-Verbal]]).
- **Actividades:** Identificar a los actores, definir las necesidades del negocio y las de cada interesado.
- **Salidas:** Actores ([[02b-Actores]]), necesidades del negocio ([[02c-Necesidades-Negocio]]) y de los interesados ([[02d-Necesidades-Interesados]]).
- **Recursos:** Wiki de GitHub, BABOK v3, docente o monitor para aclarar dudas.

### Proceso: 6.4.3 Definición de requisitos del sistema/software

- **Tipo:** Clave
- **Justificación de la selección:** Traduce las necesidades en requisitos verificables. Cada incremento detalla los requisitos de los módulos que le corresponden.
- **Entradas:** Necesidades del negocio y de los interesados, requisitos de interfaz ([[02e-Requisitos-Interfaz]]).
- **Actividades:** Redactar los requisitos funcionales como historias de usuario con criterios de aceptación, los no funcionales con métrica y umbral, asociarlos a su módulo y establecer la línea base.
- **Salidas:** Módulos y requisitos como Issues, vista «Registro de Requisitos» del Project.
- **Recursos:** Formularios de Issues (módulo, RF y RNF), GitHub Projects.

### Proceso: 6.4.4 Definición de la arquitectura

- **Tipo:** Clave
- **Justificación de la selección:** La app combina un cliente móvil para Android e iOS, un portal para veterinarios y varios servicios externos. Hay que decidir cómo se reparten las responsabilidades antes de diseñar cada módulo.
- **Entradas:** Requisitos del incremento, requisitos de interfaz, restricciones tecnológicas (React Native y Firebase).
- **Actividades:** Definir los componentes (app móvil, portal veterinario, servicios de Firebase, conectores con las clínicas), sus interfaces y cómo se cumplen los RNF de disponibilidad, rendimiento y seguridad.
- **Salidas:** Documento y diagrama de arquitectura.
- **Recursos:** Herramienta de diagramas (draw.io), documentación de Firebase y React Native.

### Proceso: 6.4.5 Definición del diseño

- **Tipo:** Clave
- **Justificación de la selección:** Cada módulo necesita un diseño detallado de datos y pantallas antes de programarse, sobre todo por las metas de usabilidad (SUS > 80) y accesibilidad.
- **Entradas:** Arquitectura, requisitos del incremento.
- **Actividades:** Diseñar el modelo de datos en Firestore, las pantallas y la navegación, y aplicar las pautas de accesibilidad.
- **Salidas:** Modelo de datos, prototipos de pantallas, especificación de diseño por módulo.
- **Recursos:** Herramienta de prototipado (Figma u otra), pautas WCAG 2.1.

### Proceso: 6.4.7 Implementación

- **Tipo:** Clave
- **Justificación de la selección:** Es donde se construye cada incremento de la app y del portal.
- **Entradas:** Especificación de diseño, requisitos del incremento.
- **Actividades:** Programar los módulos, escribir las pruebas unitarias y revisar el código en pull requests.
- **Salidas:** Código fuente versionado, pruebas unitarias.
- **Recursos:** React Native, Firebase SDK, GitHub, entorno de desarrollo.

### Proceso: 6.4.8 Integración

- **Tipo:** Clave
- **Justificación de la selección:** Cada incremento se suma al anterior y además se conecta con servicios externos: notificaciones push, correo y, en el incremento 3, las APIs de las clínicas.
- **Entradas:** Módulos implementados, servicios externos configurados.
- **Actividades:** Integrar los módulos nuevos con los existentes y con los servicios externos y ejecutar pruebas de integración.
- **Salidas:** Versión integrada del incremento, reporte de pruebas de integración.
- **Recursos:** GitHub Actions, entorno de pruebas de Firebase, cuentas de prueba de FCM y APNs.

### Proceso: 6.4.9 Verificación

- **Tipo:** Clave
- **Justificación de la selección:** Hay que comprobar que cada incremento cumple sus requisitos, en especial los RNF medibles: respuesta ≤ 2 s y fallos < 1 %.
- **Entradas:** Versión integrada, requisitos con sus criterios de aceptación y métricas.
- **Actividades:** Ejecutar las pruebas funcionales con los criterios Dado/Cuando/Entonces, las pruebas de rendimiento y de seguridad y registrar los defectos.
- **Salidas:** Reporte de verificación, defectos registrados como Issues.
- **Recursos:** Jest y herramientas de pruebas de React Native, Firebase Test Lab, dispositivos Android e iOS.

### Proceso: 6.4.10 Transición

- **Tipo:** Clave
- **Justificación de la selección:** Cada incremento se entrega a usuarios reales del piloto, y la versión 1.0 a todo el público. La meta de desplegar cambios en ≤ 48 h exige un paso a producción ordenado.
- **Entradas:** Versión verificada, notas de la versión.
- **Actividades:** En los incrementos 1 a 3: preparar los binarios, publicarlos como versión de prueba (prueba interna de Google Play y TestFlight) y desplegar el portal veterinario en el entorno de pruebas para el piloto. Al final del proyecto: publicar la versión 1.0 en Google Play y App Store y el portal en producción (ACT-24), y capacitar a las clínicas (ACT-23), como en la EDT y en [[08a-PMP]], sección 7.
- **Salidas:** Versión de prueba para el piloto en cada incremento; al final, versión 1.0 en las tiendas y portal en producción.
- **Recursos:** Cuentas de desarrollador de Google y Apple (INT-09), Firebase Hosting.

### Proceso: 6.4.11 Validación

- **Tipo:** Clave
- **Justificación de la selección:** Confirma que el incremento resuelve las necesidades reales de dueños y veterinarios, no solo que cumple los requisitos escritos.
- **Entradas:** Versión de prueba entregada al piloto, necesidades del negocio y de los interesados.
- **Actividades:** Hacer pruebas de aceptación con dueños y veterinarios, aplicar el cuestionario SUS y recoger retroalimentación para el siguiente incremento.
- **Salidas:** Acta de aceptación del incremento, puntaje SUS, ajustes para el siguiente incremento.
- **Recursos:** Grupo piloto de usuarios, cuestionario SUS, formulario de retroalimentación.

## 4. Diagrama del mapa de procesos

Los procesos estratégicos dirigen y controlan el ciclo de vida, los de apoyo
lo sostienen y los clave producen VetReminder. Los procesos del 6.4.3 al
6.4.11 se repiten en cada uno de los tres incrementos.

![Mapa de procesos de VetReminder](images/mapa-procesos.png)

_Fuente editable del diagrama: `images/mapa-procesos.svg`._
