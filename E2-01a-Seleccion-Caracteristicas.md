# Entrega 2 · Paso 1a — Selección de características de calidad de producto

> **Tipo de documento:** página de trabajo del equipo. Complete la tabla de la sección 1 en esta misma página. La caracterización y las medidas de cada característica seleccionada **no** van aquí: se registran como issues `[CAR-XX]` y `[MED-XX]` (sección 2).

---

## 1. Selección (ISO/IEC 25010:2011)

Se seleccionan **tres** características: **Seguridad**, **Fiabilidad** y **Eficiencia de desempeño**. Entre las tres recogen 13 de los 17 RNF de la Entrega 1 y las tres perspectivas que hicieron críticos los procesos del Paso 7: la calidad prometida en el contrato, los riesgos del registro y la ruta crítica.

| Característica | ¿Se incluye? | Justificación | Issue `[CAR-XX]` |
|---|---|---|---|
| Adecuación funcional | No | Ningún RNF la cubre. Los 42 RF ya traen criterios de aceptación Dado/Cuando/Entonces y su cumplimiento se comprueba en 6.4.9 Verificación contra el acta de cada incremento, así que su control natural es el KPI-2 de cobertura de verificación ([[E2-03b-KPI-Verificacion]]) y no una medida de producto. Si los usuarios logran completar sus tareas se mide además como Efectividad en el Paso 2. | — |
| Eficiencia de desempeño | **Sí** | Cuatro RNF: [#18](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/18), [#69](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/69) y [#71](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/71) fijan ≤ 2 s en el percentil 95, y [#44](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/44) el pico de 50 000 recordatorios programados para el mismo minuto. Es la característica con más peso en la arquitectura (9 RNF según [[07a-Aplicacion-Normativa]]) y la causa directa de RSG-10 ([#107](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/107)). En este dominio el tiempo no es comodidad: un recordatorio despachado tarde deja de ser un recordatorio. | [CAR-01 #113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113) |
| Compatibilidad | No | Ningún RNF la cubre. La interoperabilidad con los sistemas de las clínicas existe (INT-07), pero [[08b-Contrato]] limita el alcance a las clínicas cuya API esté documentada al inicio del incremento 3, y RSG-11 ([#49](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/49)) la trata como riesgo de alcance, no de calidad del producto. Lo que sí le importa al dueño —que una API caída no lo afecte— está en [#45](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/45) y se mide dentro de Fiabilidad. Coexistencia no aplica: la app no comparte recursos con otro producto en el mismo entorno. | — |
| Usabilidad | No | Tres RNF la cubren ([#19](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/19), [#40](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/40) y [#42](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/42)), pero su evaluación propia es con usuarios reales del piloto y no sobre el producto aislado: #19 se mide como Efectividad y #40 (SUS > 80) como Satisfacción en el Paso 2 ([[E2-02a-Calidad-En-Uso]]), que es donde la ISO/IEC 25022 tiene sus medidas. #42 (WCAG 2.1 AA) se controla como conformidad en las auditorías de [[07d-Proceso-Aseguramiento-Calidad]]. Incluirla aquí repetiría las mismas mediciones en dos pasos. | — |
| Fiabilidad | **Sí** | Cuatro RNF: [#72](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/72) (índice de fallos < 1 %), [#41](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/41) (99,9 % de disponibilidad), [#45](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/45) (una API de clínica caída no afecta al resto) y [#46](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/46) (sincronización entre cuidadores). Es la promesa central del producto: todo el valor de VetReminder depende de que el aviso llegue. La amenazan RSG-06 ([#103](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/103)), RSG-08 ([#105](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/105)) y RSG-11, y #41 es criterio de aceptación del contrato. | [CAR-02 #116](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/116) |
| Seguridad | **Sí** | Cinco RNF, más que cualquier otra: [#16](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/16), [#17](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/17), [#70](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/70), [#47](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/47) y [#48](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/48). El sistema guarda datos personales de dueños y veterinarios junto con historiales médicos y fotos de síntomas, bajo la Ley 1581 de 2012, y la extensión de cuidadores con roles ([[01-Extension-Modelo-Verbal]]) agrega una superficie de acceso que el enunciado original no contemplaba. La amenazan RSG-07 ([#104](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/104)) y RSG-14 ([#52](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/52)). | [CAR-03 #109](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/109) |
| Mantenibilidad | No | Un solo RNF ([#43](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/43), cambios disponibles en ≤ 48 h). Ese umbral no es una propiedad del código sino del canal de despliegue (actualizaciones por aire por INT-11 y despliegue automatizado por INT-14): mide cómo trabaja el equipo, no cómo es el producto, así que se controla como KPI del proceso en el Paso 3. Tratarlo como medida de producto sería justamente confundir producto y proceso. Además, durante el proyecto no hay un mantenedor externo: la consultora entrega y acompaña 60 días de garantía ([[08a-PMP]], cláusula 9). | — |
| Portabilidad | No | Ningún RNF la cubre. Las plataformas quedaron fijadas desde la arquitectura (React Native sobre Android e iOS, portal web sobre Firebase Hosting) y [[04b-Declaracion-Alcance]] excluye del alcance la versión web para dueños y los idiomas adicionales. No hay requisito de instalación, adaptación a un entorno nuevo ni reemplazo de otro producto que medir. | — |

### 1.1 Dónde quedó cada RNF de la Entrega 1

El formulario de RNF de la Entrega 1 no usaba los nombres de la norma. Esta es la ubicación de los 17, con la subcaracterística de la ISO/IEC 25010:2011 que les corresponde.

| RNF | Título | Característica (25010:2011) | Subcaracterística |
|---|---|---|---|
| [RNF-01](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/16) | Cifrado de la información sensible | Seguridad ✔ | Confidencialidad |
| [RNF-02](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/17) | Protección de las cuentas contra accesos no autorizados | Seguridad ✔ | Autenticidad |
| [RNF-03](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/18) | Tiempo de carga del perfil de mascota | Eficiencia de desempeño ✔ | Comportamiento temporal |
| [RNF-04](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/19) | Facilidad para registrar una mascota | Usabilidad | Aprendibilidad |
| [RNF-05](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/69) | Tiempo de carga del historial | Eficiencia de desempeño ✔ | Comportamiento temporal |
| [RNF-06](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/70) | Protección de los datos del historial | Seguridad ✔ | Confidencialidad |
| [RNF-07](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/71) | Tiempo de envío de recordatorios | Eficiencia de desempeño ✔ | Comportamiento temporal |
| [RNF-08](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/72) | Fiabilidad en la entrega de recordatorios | Fiabilidad ✔ | Madurez |
| [RNF-09](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/40) | Usabilidad medida con SUS | Usabilidad → Paso 2 | Operabilidad / Satisfacción en uso |
| [RNF-10](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/41) | Disponibilidad del servicio | Fiabilidad ✔ | Disponibilidad |
| [RNF-11](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/42) | Accesibilidad para personas con discapacidad | Usabilidad | Accesibilidad |
| [RNF-12](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/43) | Despliegue de cambios en 48 horas | Mantenibilidad → KPI del Paso 3 | Modificabilidad |
| [RNF-13](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/44) | Escalabilidad ante picos de recordatorios | Eficiencia de desempeño ✔ | Capacidad |
| [RNF-14](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/45) | Tolerancia a fallos de la integración con clínicas | Fiabilidad ✔ | Tolerancia a fallos |
| [RNF-15](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/46) | Sincronización entre cuidadores | Fiabilidad ✔ | Tolerancia a fallos / Recuperabilidad |
| [RNF-16](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/47) | Control de acceso por rol en el perfil compartido | Seguridad ✔ | Confidencialidad |
| [RNF-17](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/48) | Confidencialidad de las consultas y sus fotos | Seguridad ✔ | Confidencialidad |

✔ = pertenece a una característica seleccionada.

**Nota sobre RNF-15.** Su umbral de 5 segundos podría leerse como comportamiento temporal, pero lo que el requisito protege no es la rapidez sino que los dispositivos de todos los cuidadores queden consistentes y que nadie reciba un aviso ya confirmado. Por eso se ubica en Fiabilidad, igual que lo declara su propio issue.

**Nota sobre RNF-12.** Se deja fuera de las medidas de producto a propósito: las 48 horas se cuentan desde la aprobación del cambio en su issue hasta que el usuario lo tiene, es decir, miden al equipo y a su canal de despliegue. Su lugar es un KPI del proceso en el Paso 3.

### 1.2 Necesidad implícita identificada

El levantamiento de la Entrega 1 pidió cifrar el historial ([#70](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/70)) y restringir quién puede leerlo ([#47](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/47)), pero **ningún RNF pide dejar rastro de quién consultó o modificó el historial de una mascota**. La extensión del modelo verbal sí lo anticipaba —«el historial registrará quién realizó cada confirmación y cuándo»— y la Ley 1581 de 2012 obliga a informar al titular quién ha tratado sus datos, pero eso nunca llegó a ser un requisito medible. Es una necesidad implícita del dominio: en un perfil compartido entre varios cuidadores, el dueño necesita poder reconstruir quién hizo qué.

Se registra como tal en una medida de Seguridad con el label `origen:implicita`. **No modifica la línea base de requisitos de la Entrega 1**: queda documentada para mostrar qué faltó en el levantamiento.

## 2. Caracterización y medidas (en Issues)

Por cada característica incluida:

1. Cree un issue con el formulario **Característica de calidad** (`[CAR-XX]`): definición adaptada al dominio y necesidades o RNF que la motivan. Asigne al integrante responsable.
2. Cree **como mínimo dos (2)** medidas de la ISO/IEC 25023:2016 con el formulario **Medida de calidad de producto** (`[MED-XX] <Subcaracterística>: <nombre de la medida>`). Se recomienda que sean de subcaracterísticas distintas, aunque no es obligatorio.
3. Asocie cada medida a su característica como **sub-issue**. Se hace desde la medida, después de crearla: abra el issue `[MED-XX]` → en el panel derecho, **Relationships** → **Add parent** → busque el issue `[CAR-XX]` y selecciónelo.
4. Agregue a cada medida el label `origen:rnf` o `origen:implicita`.

Mínimo esperado: **3 características y 6 medidas en total**. Las necesidades implícitas **no modifican** la línea base de requisitos de la Entrega 1: se registran como tales (con el label `origen:implicita`) y muestran qué faltó en el levantamiento de requisitos.

## 3. Vista "Plan de Medición" del Project

El equipo docente ya agregó al Project del equipo la vista **Plan de Medición** (una tabla filtrada por `label:"tipo:medida-producto"`, con la columna *Labels* visible). Falta un ajuste que debe hacer el equipo, **una sola vez**:

1. Abra el Project del equipo y seleccione la pestaña **Plan de Medición**.
2. Abra el menú de la vista (la flecha junto al nombre de la pestaña) → **Group by** → **Parent issue**.
3. Pulse **Save** para guardar la vista.

Así se ven todas las medidas agrupadas bajo su característica, y se distingue a simple vista cuáles provienen de un RNF y cuáles son necesidades implícitas. Una medida que aparece en el grupo *No Parent issue* aún no se ha asociado a su característica.
