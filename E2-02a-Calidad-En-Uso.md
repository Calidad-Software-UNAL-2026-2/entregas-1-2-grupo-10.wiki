# Entrega 2 · Paso 2a — Calidad en uso

> **Tipo de documento:** página de trabajo del equipo. Todo el Paso 2 se documenta en esta página. La calidad en uso siempre se define para **un usuario, una tarea y un contexto** determinados (ISO/IEC 25010:2011 y medidas de la ISO/IEC 25022:2016).
>
> Responsable: @DavidCastro88. Revisa: @JemPak.

---

## 1. Escenarios de uso

Cada escenario indica el **actor** ([[02b-Actores]]), la **tarea** que realiza y las **condiciones** en que la realiza. Un mismo escenario sirve para varias medidas.

| Escenario | Actor | Tarea | Condiciones |
|---|---|---|---|
| **ESC-01** | A-01 Dueño de mascota | Registrar su primera mascota, programar el recordatorio de una vacuna, recibir el aviso el día previsto y confirmar la dosis aplicada. | Su propio teléfono, conexión móvil 4G variable, sin capacitación previa ni manual. Grupo del piloto: al menos 10 dueños de 18 a 70 años, de los cuales 3 o más tienen 60 años o más. Muchos abren la app fuera de casa, con una mano y con la mascota encima. |
| **ESC-02** | A-02 Veterinario | Enviar desde el portal un recordatorio de chequeo a un paciente y responder una consulta rápida con fotos. | Computador de la clínica piloto, **entre una consulta y la siguiente**: minutos sueltos, no una sesión dedicada. El veterinario ya trabaja con el sistema de gestión de su clínica y el portal es trabajo adicional sin pago (RSG-02, #74). Recibió una sesión práctica y una guía de una página (ACT-23, #100). |
| **ESC-03** | A-04 Cuidador invitado | Confirmar como cumplido un recordatorio del perfil compartido de una mascota que no es suya. | Su propio teléfono, con rol de gestión, **sin conexión en el momento de confirmar** (paseando al animal, en el veterinario, en zona sin señal) y recuperándola después. Es el escenario de la extensión del equipo ([[01-Extension-Modelo-Verbal]]). |

**Por qué estos tres y no otros.** ESC-01 es el camino completo de la necesidad N-1: sin él no hay producto. ESC-02 es el escenario del que depende el valor de negocio y a la vez el más frágil, porque el veterinario puede simplemente no usar el portal. ESC-03 es el que el enunciado original no contemplaba y que el equipo agregó: es donde la coordinación entre varias personas puede fallar.

## 2. Selección de características de calidad en uso

Se seleccionan **cuatro** de las cinco características. El mínimo es tres; se agrega **Ausencia de riesgo** porque ninguna de las otras tres captura lo que está en juego cuando un recordatorio falla: en este dominio la consecuencia no es una tarea sin terminar sino una vacuna fuera de su ventana clínica.

| Característica | ¿Se incluye? | Justificación |
|---|---|---|
| **Efectividad** | **Sí** | Es la condición mínima: si un dueño de 68 años no logra registrar a su mascota ni programar el recordatorio, nada de lo demás ocurre. #19 (RNF-04) ya la pide medida con usuarios reales: «≥ 90 % completa el registro de una mascota sin ayuda». RSG-04 (#76) advierte que los usuarios objetivo incluyen adultos mayores con poca experiencia en apps y que el equipo no tiene datos previos de usabilidad para este tipo de producto. |
| **Eficiencia** | **Sí** | Completar la tarea no basta si cuesta demasiado tiempo. #19 fija una mediana de 3 minutos para el registro, y en ESC-02 el tiempo es el recurso escaso del veterinario: si publicar un recordatorio le toma más de lo que dura el hueco entre dos pacientes, deja de hacerlo, que es exactamente como se materializa RSG-02 (#74). |
| **Satisfacción** | **Sí** | El producto compite contra una nota en el calendario del teléfono, que es gratis y ya está instalada. Si el dueño no queda satisfecho, desinstala, y la meta del 70 % (N-4) deja de ser alcanzable. #40 (RNF-09) la fija como criterio de aceptación del contrato: SUS promedio mayor a 80 en cada incremento. |
| **Ausencia de riesgo** | **Sí** | La consecuencia de un fallo aquí no es económica ni de productividad: es clínica. Un recordatorio de vacuna que no llega puede significar una dosis fuera de su ventana de protección, y en el caso de la rabia, un riesgo zoonótico para las personas del hogar y del vecindario. La Tabla 8 de la ISO/IEC 25022 contempla expresamente el «riesgo de salud y seguridad» para la comunidad en general, y la NOTA 1 de la medida `RHe-3-G` da como ejemplo la seguridad del paciente, con A = pacientes con tratamiento mal prescrito. Es la característica que mejor expresa para qué existe VetReminder. |
| Cobertura del contexto | No | Los contextos previstos —4G variable, adultos mayores, el portal en la clínica, el cuidador sin conexión— no se dejan sin medir: cada uno está incorporado como condición de un escenario y las cuatro medidas de la sección 3 se recolectan dentro de esos contextos. Medir `CCm-1-G` Context completeness agregaría a un solo número lo que las otras medidas ya dicen escenario por escenario, y haría más difícil, no más fácil, saber cuál contexto falló. La flexibilidad —usar el producto en contextos no previstos— está además fuera de alcance: [[04b-Declaracion-Alcance]] excluye la versión web para dueños y los idiomas adicionales. |

## 3. Medidas de calidad en uso

| # | Característica | Medida 25022 | Escenario | Umbral | Caract. de producto que la influyen |
|---|---|---|---|---|---|
| M-01 | Efectividad | `Ef-1-G` Tasks completed | ESC-01 | ≥ 0,90 | Usabilidad (no seleccionada en el Paso 1) y Eficiencia de desempeño [#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113) |
| M-02 | Eficiencia | `Ey-1-G` Task time | ESC-01 | Mediana ≤ 3 min | Eficiencia de desempeño [#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113) |
| M-03 | Satisfacción | `SUs-1-G` Overall satisfaction (SUS) | ESC-01 y ESC-02 | SUS > 80 | [#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113), `[CAR-02]` Fiabilidad y Seguridad [#109](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/109) |
| M-04 | Ausencia de riesgo | `RHe-3-G` Safety of people affected by use of the system | ESC-01 y ESC-03 | ≤ 0,01 | `[CAR-02]` Fiabilidad, y [#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113) |

### 3.1 M-01 · Efectividad — `Ef-1-G` Tasks completed

**Objetivo (Basili).** Analizar la aplicación móvil de VetReminder con el propósito de evaluarla con respecto a la efectividad, desde el punto de vista del dueño de mascota (A-01), en el contexto de ESC-01: un usuario nuevo, de cualquier edad, que registra su primera mascota y programa un recordatorio sin ayuda ni manual.

**Pregunta.** La norma la plantea como «the proportion of the tasks that are completed correctly without assistance». Adaptada: ¿qué proporción de los dueños del piloto logra, sin que nadie le ayude, registrar a su mascota, programar el recordatorio de una vacuna y confirmar la dosis cuando llega el aviso?

**Métrica.** `X = A / B`
- `A` = número de tareas únicas completadas correctamente sin asistencia.
- `B` = número total de tareas únicas intentadas.
- **Tareas de ESC-01 (4 por participante):** (1) crear la cuenta y verificar el correo; (2) registrar una mascota con raza, edad y enfermedades preexistentes; (3) programar el recordatorio de una vacuna; (4) confirmar la dosis como aplicada cuando llega el aviso.
- **Qué cuenta como completada sin asistencia:** el participante llega al resultado esperado sin que el facilitador responda ninguna pregunta ni señale ningún control. Una tarea abandonada o terminada con ayuda cuenta en `B` pero no en `A`.
- **Fuente del dato:** sesiones de prueba de usabilidad con el grupo piloto, con guion de tareas y registro por observación.
- **Cuándo se recolecta:** en la validación de cada incremento, ACT-10 (#87), ACT-16 (#93) y ACT-21 (#98), con las tareas que ya existen en ese incremento. Las cuatro de ESC-01 están disponibles desde el incremento 1.
- **Escala:** razón, de 0 a 1.

**Umbral y justificación.** `X ≥ 0,90`. Sale directo de #19 (RNF-04), que exige que al menos el 90 % de 10 participantes de 18 a 70 años complete el registro sin ayuda. El valor no se sube a 1,0 porque la prueba incluye a propósito a personas con poca experiencia en aplicaciones: exigir que el 100 % lo logre a la primera dejaría la medida sin capacidad de detectar nada. El 90 % con 10 participantes significa que un solo fracaso ya es señal, y RSG-04 (#76) fija la contingencia: si falla, se priorizan las tres tareas con más errores y se corrigen en las primeras semanas del incremento siguiente.

**Características de producto que la influyen.** La Usabilidad del producto es la influencia principal, y no se seleccionó en el Paso 1 justamente porque su evaluación propia es esta. La Eficiencia de desempeño ([#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113)) también influye: una pantalla que tarda en responder se percibe como que no funcionó, y el participante reintenta o abandona una tarea que en realidad iba bien.

### 3.2 M-02 · Eficiencia — `Ey-1-G` Task time

**Objetivo (Basili).** Analizar la aplicación móvil de VetReminder con el propósito de evaluarla con respecto a la eficiencia, desde el punto de vista del dueño de mascota (A-01), en el contexto de ESC-01: el registro de la primera mascota desde su propio teléfono, sin capacitación previa.

**Pregunta.** La norma la plantea como «the time taken to successfully complete a task». Adaptada: ¿cuánto tarda un dueño nuevo en dejar registrada a su mascota y su primer recordatorio programado?

**Métrica.** `X = T`
- `T` = tiempo de la tarea, en minutos, desde que el participante empieza a interactuar con la pantalla de registro de mascota hasta que ve la mascota creada con su recordatorio.
- Solo se cronometran las tareas **completadas con éxito**, como indica la norma. Las abandonadas se reportan aparte, en M-01.
- **Fuente del dato:** cronometraje en las mismas sesiones de prueba de usabilidad de M-01.
- **Cuándo se recolecta:** ACT-10 (#87), y se repite en ACT-16 (#93) y ACT-21 (#98) con participantes nuevos, para que siga midiendo a un usuario sin experiencia previa.
- Se reporta la **mediana** y no la media. La norma no lo impone, pero con 10 participantes un solo adulto mayor que tarde 15 minutos desplaza la media y oculta cómo le fue al resto.
- **Escala:** razón, en minutos.

**Umbral y justificación.** Mediana ≤ 3 minutos. Sale de #19 (RNF-04), que lo fija expresamente. El umbral mide la primera vez, no el uso rutinario, porque es la que decide si el usuario se queda: el registro ocurre en el momento de menor compromiso con el producto, cuando todavía no ha recibido ningún recordatorio y no tiene ninguna razón para insistir. Tres minutos es además lo que dura la paciencia de alguien que está instalando una app mientras espera turno en la veterinaria, que es el momento típico en que se descarga.

**Características de producto que la influyen.** Eficiencia de desempeño ([#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113)): el tiempo de la tarea incluye los tiempos de respuesta medidos por `PTb-1-G` en [MED-01]. Si el percentil 95 de la carga de pantallas se degrada, esta mediana sube sin que la interfaz haya cambiado, y ese es precisamente el encadenamiento que hace que una medida de producto se note en el uso.

### 3.3 M-03 · Satisfacción — `SUs-1-G` Overall satisfaction

**Objetivo (Basili).** Analizar VetReminder en su conjunto con el propósito de evaluarlo con respecto a la satisfacción, desde el punto de vista del dueño de mascota (A-01) y del veterinario (A-02), en el contexto de ESC-01 y ESC-02, después de haber ejecutado las tareas reales de cada incremento.

> Son dos públicos con intereses distintos sobre la misma característica, y por eso #40 (RNF-09) les pide umbrales separados. Se mantienen en una sola medida porque el instrumento, la escala y el momento de recolección son los mismos; el reporte sí se desagrega.

**Pregunta.** La norma la plantea como «the overall satisfaction of the user». Adaptada: ¿qué tan satisfechos quedan los dueños y los veterinarios del piloto después de usar VetReminder para lo que realmente necesitan hacer?

**Métrica.** `X = Σ Aᵢ`
- `Aᵢ` = respuesta a cada una de las 10 afirmaciones del cuestionario **SUS** (System Usability Scale), en escala Likert de 1 a 5.
- **Cálculo del puntaje SUS:** a los ítems impares se les resta 1; a los pares se les resta su valor de 5; la suma de los 10 resultados se multiplica por 2,5, lo que da un puntaje de 0 a 100. Es el procedimiento estándar del instrumento, visto en clase.
- **Fuente del dato:** el cuestionario SUS aplicado **después** de completar las tareas del escenario, nunca antes, para que la respuesta se refiera a una experiencia real y no a una expectativa.
- **Quiénes responden:** en el incremento 1, al menos 10 dueños o cuidadores de 18 a 70 años, de los cuales 3 o más con 60 años o más. Desde el incremento 2 se suman al menos 2 veterinarios de las clínicas piloto.
- **Cuándo se recolecta:** ACT-10 (#87), ACT-16 (#93) y ACT-21 (#98), con las tareas disponibles en cada incremento, tal como las enumera #40. Además, el sistema de diseño se prueba con prototipos navegables antes de programar, en ACT-05 (#82), como medida preventiva de RSG-04.
- **Escala:** intervalo. El puntaje SUS de 0 a 100 no tiene cero absoluto ni admite decir que 80 es el doble de satisfacción que 40, así que no es una escala de razón.

**Umbral y justificación.** Promedio **mayor a 80**, con dos condiciones adicionales de #40: el promedio del subgrupo de 60 años o más no baja de 70, y el de los veterinarios es mayor a 80 desde el incremento 2.

El 80 viene del enunciado del cliente y es criterio de aceptación en [[08b-Contrato]]. Como referente externo, la tabla de interpretación del SUS vista en clase sitúa el promedio de la industria cerca de 68 y considera 80 o más como el rango excelente, el de los productos que la gente recomienda. Pedir 80 y no 68 es coherente con la meta de negocio: N-4 no pide que el producto se tolere, pide que el 70 % de los usuarios reporte una mejora en el seguimiento de la salud de su mascota, y eso solo ocurre si lo siguen usando.

El piso de 70 para los adultos mayores existe para que el promedio no se cumpla a costa de ellos: con 10 participantes, siete usuarios jóvenes muy satisfechos pueden sostener un 80 general mientras tres personas mayores quedan en 50, y el enunciado exige expresamente que la app sirva a usuarios de todas las edades.

**Características de producto que la influyen.** Las tres del Paso 1. Eficiencia de desempeño ([#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113)): la lentitud es de lo primero que aparece en los comentarios abiertos del SUS. Fiabilidad `[CAR-02]`: un recordatorio que no llegó durante el piloto hunde el puntaje más que cualquier detalle de interfaz, porque rompe la única promesa del producto. Seguridad ([#109](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/109)): influye de forma menos visible pero real, porque el dueño entrega datos de salud y acepta compartir el perfil con terceros; si percibe que el acceso por rol no se respeta, la confianza cae aunque la app funcione.

### 3.4 M-04 · Ausencia de riesgo — `RHe-3-G` Safety of people affected by use of the system

**Objetivo (Basili).** Analizar el ciclo completo de recordatorio y confirmación de VetReminder con el propósito de evaluarlo con respecto a la ausencia de riesgo para la salud, desde el punto de vista del dueño de mascota (A-01) como responsable del animal, en el contexto de ESC-01 y ESC-03: perfiles con uno o varios cuidadores, con conexión intermitente, durante el piloto.

**Pregunta.** La norma la plantea como «the incidence of hazard to people affected by use of the system», y su NOTA 1 ofrece el ejemplo de la seguridad del paciente, con A = pacientes con un tratamiento mal prescrito. Adaptada: ¿en qué proporción de las mascotas del piloto el uso de VetReminder dejó pasar una dosis fuera de su ventana clínica, o indujo a aplicarla dos veces?

**Métrica.** `X = A / B`
- `A` = número de mascotas puestas en riesgo durante el periodo de observación.
- `B` = número total de mascotas con al menos un recordatorio de vacuna o tratamiento programado en ese periodo.
- **Qué cuenta como puesta en riesgo** (basta un caso para contar la mascota en `A`):
  1. Una dosis programada se aplicó **fuera de su ventana clínica** o no se aplicó, y el recordatorio correspondiente no llegó por ningún canal dentro de los 5 minutos siguientes a su hora.
  2. Una dosis se aplicó **dos veces** porque dos cuidadores del mismo perfil actuaron sobre un recordatorio que ya estaba confirmado.
  3. Una alerta de síntoma de alarma (RF-37) no derivó a atención presencial habiendo cumplido su condición de disparo.
- **Por qué «personas» en un sistema sobre animales.** La norma habla de las personas afectadas por el uso del sistema. El dueño es la persona afectada: es quien responde por el animal, quien asume el costo veterinario de una enfermedad prevenible y quien queda expuesto si la dosis omitida es la antirrábica, que es materia de salud pública y no solo del hogar. La Tabla 8 de la ISO/IEC 25022 contempla expresamente el riesgo de salud y seguridad para la comunidad en general, y ese es el caso.
- **Fuente del dato:** cruce de tres fuentes: el registro de envío y entrega de cada recordatorio, el registro de confirmaciones del perfil compartido con su autor y marca de tiempo, y la fecha real de aplicación que reporta el dueño o el veterinario en el historial (RF-25). Los casos candidatos se revisan uno por uno con la clínica piloto antes de contarlos, porque una dosis tardía puede deberse a que el dueño decidió no ir.
- **Cuándo se recolecta:** al cierre de la validación de cada incremento: ACT-10 (#87), ACT-16 (#93) y ACT-21 (#98). El caso 2 solo aplica desde el incremento 3, cuando existe MOD-07.
- **Escala:** razón, de 0 a 1.

**Umbral y justificación.** `X ≤ 0,01`.

El valor no sale de la norma, que no fija umbrales, sino de **mantener la coherencia con #72 (RNF-08)**: el producto admite un índice de fallos menor al 1 % de los recordatorios programados. Si la medida de producto tolera ese 1 % de fallos de entrega, la medida en uso no puede exigir cero sin contradecirla. Poner `X = 0` dejaría dos umbrales incompatibles en el mismo plan de calidad: el equipo estaría aceptando contractualmente un 1 % de recordatorios fallidos y a la vez prometiendo que ninguno tiene consecuencia clínica.

Lo que sí se exige es que el riesgo **no sea peor** que el fallo técnico que lo causa. Si `X` supera 0,01 mientras el índice de fallos de #72 se mantiene bajo 1 %, significa que los fallos no se están repartiendo al azar sino concentrándose en los recordatorios que más importan —las vacunas— y eso es un hallazgo distinto, que obliga a revisar la priorización del envío y no solo su fiabilidad.

Los casos 2 y 3 **no tienen tolerancia**: una dosis aplicada dos veces por descoordinación entre cuidadores contradice directamente el requisito de calidad de la extensión del equipo, que exige 0 notificaciones duplicadas después de la confirmación, y una alerta de síntoma de alarma que no derivó a atención presencial compromete además la responsabilidad profesional que RSG-14 (#52) trata con póliza.

**Características de producto que la influyen.** Fiabilidad `[CAR-02]` es la influencia directa y la razón por la que esta medida existe: `RAv-1-G` en [MED-03] y `RFt-1-G` en [MED-04] determinan si el recordatorio sale y si una falla externa se contiene. Eficiencia de desempeño ([#113](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/113)) influye por el pico de las 8:00 a. m.: si la capacidad medida por `PCa-1-G` no alcanza, los recordatorios que se retrasan son los de un mismo minuto, es decir, muchos a la vez.

> **La relación no es garantía.** La calidad de producto influye en la calidad en uso pero no la asegura: el sistema puede entregar el 100 % de los recordatorios dentro de su umbral y aun así una mascota quedar sin su dosis porque el aviso llegó mientras el dueño conducía y nadie más del perfil lo vio. Por eso las cuatro medidas de esta página se recolectan con usuarios reales en el piloto y no se deducen de las medidas del Paso 1.