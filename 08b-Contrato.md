# Paso 8.3 — Contrato

> Contrato de desarrollo de software entre el cliente que adquiere VetReminder
> y la consultora que lo desarrolla. Sigue la estructura vista en clase:
> identificación de las partes, consideraciones, cláusulas y firmas. Las
> cláusulas de alcance, aceptación, cambios, plazo, pagos, penalizaciones y
> exoneraciones están atadas a los requisitos, al cronograma, al presupuesto y
> a los riesgos del proyecto. Los datos de identificación de las partes se
> completan al firmar.

**CONTRATO DE DESARROLLO DE SOFTWARE N.º VR-001-2027**

Entre los suscritos:

- **EL CONTRATANTE:** [razón social de la empresa dueña de VetReminder],
  sociedad identificada con NIT [número], con domicilio en Medellín, Antioquia,
  representada legalmente por [nombre], identificado con cédula de ciudadanía
  [número], quien en adelante se denomina **EL CONTRATANTE**.
- **EL CONTRATISTA:** Consultora del Grupo 10 S. A. S., sociedad identificada
  con NIT [número], con domicilio en Medellín, Antioquia., representada legalmente por
  [nombre], identificado con cédula de ciudadanía [número], quien en adelante
  se denomina **EL CONTRATISTA**.

Hemos acordado celebrar el presente contrato, previas las siguientes

## Consideraciones

1. EL CONTRATANTE necesita una aplicación móvil que centralice y automatice
   los recordatorios de vacunas, chequeos y tratamientos de las mascotas, y
   que conecte a los dueños con su veterinario y su clínica (enunciado de
   VetReminder y [[02c-Necesidades-Negocio]]).
2. EL CONTRATISTA presentó la propuesta técnica y económica contenida en el
   Plan de Gestión del Proyecto ([[08a-PMP]]), con la línea base de
   requisitos, el cronograma ([[06c-Cronograma-PERT-Ruta-Critica]]) y el
   presupuesto ([[06b-Presupuesto-Curva-S]]).
3. Las partes identificaron los riesgos del proyecto en el registro de riesgos
   (RSG-01 a RSG-15) y acuerdan en este contrato cómo se reparten sus
   consecuencias.
4. VetReminder tratará datos personales de los dueños de las mascotas, por lo
   que el contrato debe cumplir la Ley 1581 de 2012 y sus decretos
   reglamentarios.

## Cláusulas

#### CLÁUSULA PRIMERA — OBJETO

EL CONTRATISTA se obliga a desarrollar, verificar, publicar y entregar a EL
CONTRATANTE la aplicación VetReminder 1.0 para Android e iOS, el portal web
para veterinarios y clínicas y el conector con los sistemas de las clínicas,
con el alcance, el plazo, el valor y las condiciones de calidad de este
contrato. EL CONTRATANTE se obliga a pagar el valor pactado y a cumplir las
obligaciones que le corresponden.

#### CLÁUSULA SEGUNDA — ALCANCE DEL CONTRATO

**Primero. Qué se contrata.** EL CONTRATISTA desarrollará, verificará y
pondrá en producción la aplicación VetReminder según los requisitos de la
línea base aprobada en el hito H1: los módulos MOD-00 a MOD-07, con 42
requisitos funcionales y 17 requisitos no funcionales registrados en el
repositorio del proyecto. El alcance se entrega en tres incrementos:

| Incremento | Contenido | Hito |
|---|---|---|
| 1 | Cuentas y acceso, perfiles de mascotas, recordatorios automáticos y manuales por notificación *push* y correo | H2 |
| 2 | Historial médico, portal web para veterinarios y clínicas, consultas rápidas con fotos y alerta de síntomas de alarma | H3 |
| 3 | Conector con los sistemas de gestión de las clínicas que tengan API documentada, con importación CSV como alternativa, y cuidadores compartidos | H4 |

**Segundo. Productos que se entregan.** La app VetReminder 1.0 publicada en
Google Play y App Store; el portal veterinario en producción; el código
fuente; la documentación técnica y los manuales de usuario y del portal; la
capacitación a los veterinarios de las clínicas piloto; los informes de
verificación de cada incremento; y la encuesta dentro de la app para que EL
CONTRATANTE mida la meta del 70 % de usuarios con mejor seguimiento.

**Tercero. Qué no incluye el contrato.** Quedan expresamente excluidos:

1. La compra de productos veterinarios dentro de la app y la conexión con
   dispositivos *wearables*, que el enunciado plantea como ampliaciones
   futuras.
2. La telemedicina y el diagnóstico remoto: las consultas rápidas son
   orientación y no reemplazan la consulta presencial.
3. El cobro de consultas y cualquier pasarela de pagos.
4. La integración con clínicas que no tengan sistema de gestión o cuya API no
   esté documentada y disponible al iniciar el incremento 3. Para esas
   clínicas, los datos se registran en el portal o se importan por archivo
   CSV.
5. La digitalización de historiales en papel y la migración masiva de datos
   antiguos de las clínicas.
6. Las plantillas automáticas de vacunación para especies distintas de perros
   y gatos.
7. La operación y el mantenimiento después de la aceptación final, salvo la
   garantía que se pacte en este contrato.
8. Idiomas distintos del español.
9. Una versión de la app para dueños en navegador web: los dueños usan la app
   móvil y el portal web es solo para veterinarios y clínicas.

**Cuarto. Supuestos del alcance.** El alcance supone que EL CONTRATANTE
dispone de al menos dos clínicas piloto que participan en el refinamiento de
requisitos y en las validaciones, y que entrega a tiempo las credenciales de
prueba de las APIs de las clínicas antes de que termine la actividad ACT-17.
Si un supuesto no se cumple, se aplica el procedimiento de control de cambios
de este contrato.

#### CLÁUSULA TERCERA — ACEPTACIÓN DE LOS ENTREGABLES

**Primero. Criterios de aceptación.** Cada incremento y la entrega final se
aceptan cuando se cumplen, al mismo tiempo, estas condiciones objetivas:

1. Cada requisito funcional del incremento cumple sus criterios de
   aceptación, escritos en su issue en formato Dado/Cuando/Entonces.
2. Cada requisito no funcional del incremento alcanza el umbral escrito en su
   issue. En particular:

   | Requisito de calidad | Umbral de aceptación |
   |---|---|
   | Tiempo de respuesta al cargar datos o enviar recordatorios | ≤ 2 segundos en el 95 % de las peticiones (RNF-03, RNF-05, RNF-07) |
   | Disponibilidad del servicio | ≥ 99,9 % mensual, medida con el monitor externo (INT-12) sobre el entorno de los pilotos, de forma continua desde ACT-09 hasta ACT-20. En el incremento 1, que aún no completa 30 días, se informa el valor parcial y se acepta con las pruebas de recuperación (RNF-10) |
   | Usabilidad | Puntaje SUS > 80 con usuarios del piloto (RNF-09) |
   | Confiabilidad | Índice de fallos < 1 % de los recordatorios programados (RNF-08) |
   | Mantenibilidad | El 95 % de los cambios aprobados queda disponible para los usuarios en ≤ 48 horas: antes de la versión 1.0, los del piloto; desde la 1.0, los de producción (RNF-12) |
   | Accesibilidad | 0 hallazgos críticos en la auditoría de accesibilidad del incremento (RNF-11) |

3. No quedan defectos abiertos de severidad alta. Un defecto es de severidad
   alta si impide usar una función principal, expone datos personales o
   impide que un recordatorio llegue por algún canal.

**Segundo. Procedimiento.** Al cierre de cada incremento, EL CONTRATISTA
entrega a EL CONTRATANTE el informe de verificación con el resultado de cada
requisito y lo invita a una demostración con los veterinarios de las clínicas
piloto. EL CONTRATANTE tiene **cinco (5) días hábiles** para firmar el acta de
aceptación o entregar por escrito la lista de requisitos que no cumplen, con
la evidencia. EL CONTRATISTA corrige esos puntos y repite solo las pruebas
afectadas. Si EL CONTRATANTE no se pronuncia en el plazo, el incremento se
entiende aceptado.

**Tercero. Métodos de comprobación.** La aceptación se comprueba con pruebas
(funcionales, de carga y de seguridad), demostración en dispositivos Android
e iOS, análisis (disponibilidad medida con el monitor externo, sin contar las
caídas registradas del proveedor) e
inspección del código y la documentación. EL CONTRATANTE puede presenciar
cualquiera de estas pruebas.

**Cuarto. Lo que no es criterio de aceptación.** La meta de que al menos el
70 % de los usuarios reporte una mejora en el seguimiento de la salud de sus
mascotas se mide al cumplirse un año de operación, después de terminado este
contrato. Por eso no condiciona la aceptación. Sí es criterio de aceptación
que la encuesta para medirla quede instalada y entregue datos de línea base
del piloto.

**Quinto. Aceptación final.** La aceptación final se firma en la actividad
ACT-25, a más tardar el 30 de julio de 2027, cuando los tres incrementos están
aceptados, la versión 1.0 está publicada en las tiendas y se entregaron el
código fuente, la documentación y la capacitación.

#### CLÁUSULA CUARTA — CONTROL DE CAMBIOS

**Primero. Qué es un cambio.** Es cualquier solicitud que agregue, quite o
modifique un requisito de la línea base, un entregable o un supuesto del
alcance, o que pida algo de la lista de exclusiones. Ningún trabajo por fuera
del alcance se ejecuta sin un cambio aprobado.

**Segundo. Procedimiento.**

1. **Solicitud.** Cualquiera de las partes registra la solicitud por escrito,
   como issue del proyecto, describiendo qué se pide y por qué.
2. **Evaluación.** En un máximo de **tres (3) días hábiles**, EL CONTRATISTA
   entrega un análisis de impacto con: requisitos y módulos afectados, puntos
   de función y horas adicionales, efecto en la ruta crítica y en la fecha de
   entrega, costo y riesgos nuevos.
3. **Decisión.** EL CONTRATANTE aprueba o rechaza el cambio por escrito. Sin
   aprobación escrita, el cambio no existe.
4. **Actualización.** Si se aprueba, se actualizan la línea base de
   requisitos, el cronograma, el presupuesto y el plan de gestión del
   proyecto, y la modificación se firma como otrosí de este contrato.

**Tercero. Costo y plazo de los cambios.** Un cambio que requiera más de
**tres (3) días hábiles** de trabajo se compensa de una de dos formas, a
elección de EL CONTRATANTE: retirando del alcance una funcionalidad de tamaño
equivalente o ampliando el plazo y el valor del contrato en proporción a las
horas estimadas. Los cambios menores se absorben con la reserva de gestión
mientras alcance.

**Cuarto. Cambios por supuestos que no se cumplen.** Si las clínicas piloto no
participan o las APIs de las clínicas no están disponibles al terminar
ACT-17, la integración del incremento 3 se limita a la importación CSV y al
registro manual en el portal, sin penalización para EL CONTRATISTA, y se
tramita como cambio.

**Quinto. Solicitudes rechazadas.** Las solicitudes rechazadas quedan
registradas en una lista de mejoras para versiones posteriores a la 1.0.

#### CLÁUSULA QUINTA — PLAZO DE EJECUCIÓN

**Primero. Plazo total.** El plazo es de **seis (6) meses**, contados desde la
firma del acta de inicio, prevista para el lunes 1 de febrero de 2027, hasta el
**viernes 30 de julio de 2027**. Si el acta de inicio se firma en otra fecha,
todas las fechas de esta cláusula se mueven el mismo número de días hábiles.

**Segundo. Entregas por hito.** EL CONTRATISTA entregará cada hito para
aceptación, con su informe de verificación y la demostración de la cláusula de
aceptación, a más tardar en estas fechas. La fecha contractual es la de la
**entrega para aceptación**: los cinco (5) días hábiles que EL CONTRATANTE tiene
para pronunciarse no cuentan como retraso de EL CONTRATISTA.

| Hito | Qué se entrega | Fecha contractual de entrega |
|---|---|---|
| H1 — Línea base técnica | Requisitos refinados y aprobados con las clínicas piloto, arquitectura, entorno con integración continua y sistema de diseño accesible | 2 de marzo de 2027 |
| H2 — Incremento 1 | Cuentas, perfiles de mascotas y recordatorios por *push* y correo, verificados y validados en el piloto (SUS) | 22 de abril de 2027 |
| H3 — Incremento 2 | Historial médico, portal veterinario y consultas rápidas, verificados y validados | 27 de mayo de 2027 |
| H4 — Incremento 3 | Conector con las clínicas que tengan API (o importación CSV), cuidadores compartidos y pruebas de sistema | 7 de julio de 2027 |
| H5 — Entrega final | VetReminder 1.0 publicada en Google Play y App Store, código fuente, documentación, manuales y capacitación | 23 de julio de 2027 |

H5 se entrega cinco días hábiles antes del fin del plazo para que la aceptación
final quede firmada a más tardar el 30 de julio. La entrega está planificada para
el 14 de julio, al publicarse la versión 1.0, y el cierre para el 19 de julio,
ocho (8) días hábiles antes del fin del plazo. Ese margen es del proyecto y lo
administra EL CONTRATISTA según el plan de control del cronograma del PMP
([[08a-PMP]], sección 6.3).

El diseño y la implementación de un incremento no esperan la aceptación del
anterior. Su integración (ACT-15 y ACT-20) sí: no empieza hasta que el acta del
incremento anterior esté firmada o se entienda aceptado según la cláusula
tercera.

**Tercero. Suspensión.** El plazo se suspende, mediante acta firmada por las
partes, por fuerza mayor o caso fortuito, o por causas atribuibles a EL
CONTRATANTE (cláusula de exoneraciones). Al reanudar, el plazo se amplía en
los mismos días hábiles de la suspensión.

**Cuarto. Prórrogas.** El plazo solo se prorroga por otrosí, después del
procedimiento de control de cambios.

#### CLÁUSULA SEXTA — VALOR Y FORMA DE PAGO

**Primero. Valor.** El contrato es de **precio global fijo**. Su valor total es
de **cuatrocientos cincuenta y nueve millones ciento setenta y cuatro mil
doscientos sesenta y nueve pesos colombianos (COP 459.174.269)**, IVA
incluido. Corresponde al presupuesto total de [[06b-Presupuesto-Curva-S]]
(COP 335.531.070: línea base de costo con la reserva de contingencia, más la
reserva de gestión), más la utilidad de EL CONTRATISTA (15 %) y el IVA (19 %).
Incluye el personal, los servicios en la nube durante la ejecución, las
herramientas y los equipos de prueba, las pólizas y los incentivos de las
validaciones con usuarios. No incluye las cuentas de Apple Developer
Program y Google Play Console, que EL CONTRATANTE abre y paga a su nombre, ni
los costos de operación después de la aceptación final.

**Segundo. Pagos por hito.** EL CONTRATANTE pagará así:

| Pago | Condición | Porcentaje del valor | Valor (COP) |
|---|---|---|---|
| Pago anticipado | Firma del acta de inicio y entrega de la póliza de buen manejo del anticipo | 10 % | 45.917.427 |
| Hito H1 | Acta de aceptación de H1 | 10 % | 45.917.427 |
| Hito H2 | Acta de aceptación de H2 | 25 % | 114.793.567 |
| Hito H3 | Acta de aceptación de H3 | 25 % | 114.793.567 |
| Hito H4 | Acta de aceptación de H4 | 20 % | 91.834.854 |
| Hito H5 | Acta de aceptación final y entrega del código fuente, las cuentas, los proyectos de Firebase de producción y la documentación | 10 % | 45.917.427 |

Los porcentajes siguen la curva S del costo planificado. La proporción del valor
del contrato que se causa hasta cada acta se parece a la proporción del costo
estimado en la fecha planificada del hito: 20 % y 17 % en H1, 45 % y 49 % en H2,
70 % y 71 % en H3, y 90 % y 93 % en H4. El último pago funciona como retención:
solo se paga cuando EL CONTRATANTE tiene en su poder todo lo necesario para operar
VetReminder sin EL CONTRATISTA.

**Tercero. Plazo de pago.** Cada pago se hace dentro de los **treinta (30) días
calendario** siguientes a la firma del acta y la radicación de la factura. Un
hito que queda aceptado sin respuesta de EL CONTRATANTE en el plazo de la
cláusula de aceptación se paga igual que uno aceptado con acta.

**Cuarto. Mora de EL CONTRATANTE.** Si un pago se retrasa más de treinta (30)
días calendario, EL CONTRATISTA puede, con aviso escrito de cinco (5) días
hábiles, suspender el trabajo hasta recibir el pago. El plazo se amplía en los
días de suspensión y el valor en mora causa intereses a la tasa legal.

**Quinto. Pago de los cambios.** El valor de un cambio aprobado por otrosí se
paga junto con el hito en el que se entrega.

#### CLÁUSULA SÉPTIMA — PENALIZACIONES POR RETRASO

**Primero. Retraso en un hito intermedio (H1 a H4).** Si EL CONTRATISTA entrega
un hito intermedio más de **cinco (5) días hábiles** después de su fecha
contractual, pagará una multa del **0,5 % del valor del pago de ese hito por
cada día hábil** de retraso después de esos cinco días, con un máximo del 10 %
de ese pago. La multa se descuenta del pago del hito.

**Segundo. Reintegro si se recupera el plazo.** Un retraso en un hito
intermedio se puede recuperar después: las últimas actividades de H2 y H3
tienen holgura, y las de H1 y H4, que están en la ruta crítica, se pueden
compensar en los hitos siguientes. Si la entrega final se hace en la fecha de
la cláusula quinta y cumple los criterios de aceptación, EL CONTRATANTE
reintegra las multas de los hitos intermedios junto con el último pago. Así la
multa premia recuperar el plazo y no solo castiga el retraso.

**Tercero. Retraso en la entrega final (H5).** Si la entrega final se hace
después del 23 de julio de 2027, EL CONTRATISTA pagará una multa del **0,2 % del
valor total del contrato por cada día hábil** de retraso, con un máximo del
10 % del valor total.

**Cuarto. Entregar a tiempo pero incompleto.** Entregar un hito en la fecha sin
que cumpla los criterios de aceptación no evita la multa. EL CONTRATISTA tiene
**diez (10) días hábiles** para corregir lo que EL CONTRATANTE señale. Si la
corrección supera ese plazo, la multa se cuenta desde la fecha contractual del
hito, no desde la fecha de la corrección.

**Quinto. Tope y consecuencia.** La suma de todas las multas no puede superar
el **10 % del valor total del contrato**. Si se alcanza el tope, EL CONTRATANTE
puede declarar el incumplimiento, terminar el contrato y hacer efectiva la
póliza de cumplimiento según la cláusula de terminación.

**Sexto. Procedimiento.** EL CONTRATANTE informa por escrito el retraso y el
valor de la multa. EL CONTRATISTA tiene tres (3) días hábiles para responder
con su evidencia, por ejemplo una exoneración de la cláusula siguiente. Si no
responde o la respuesta no se acepta, la multa se descuenta del pago
siguiente.

#### CLÁUSULA OCTAVA — EXONERACIONES Y ESCENARIOS PREVISTOS

**Primero. Cuándo no hay multa.** No hay multa, y el plazo del hito afectado se
amplía en los días de afectación, cuando el retraso se debe a una de estas
causas, que salen del registro de riesgos del proyecto:

| Escenario | Riesgo | Condición para la exoneración |
|---|---|---|
| Una clínica no tiene API documentada o no entrega sus credenciales de prueba antes de que termine ACT-17 | [RSG-11](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/49) | Se aplica el cuarto punto de la cláusula de control de cambios: la integración con esa clínica pasa a importación CSV. |
| Google Play o App Store rechaza la app o demora su revisión más de cinco (5) días hábiles | [RSG-15](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/53) | EL CONTRATISTA envió la app cumpliendo las políticas de la tienda vigentes en la fecha de envío y corrigió cada observación en un máximo de tres (3) días hábiles. |
| Falla de Firebase, Google Cloud o Apple que supera el acuerdo de servicio del proveedor | [RSG-08](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/105) | La falla está registrada en la página de estado del proveedor. Esos periodos tampoco cuentan para medir la disponibilidad de RNF-10. |
| EL CONTRATANTE no abre las cuentas de las tiendas antes de ACT-04, las clínicas piloto no asisten a una validación o un pago está en mora | — | EL CONTRATISTA lo informó por escrito cuando ocurrió. |
| Fuerza mayor o caso fortuito, según el artículo 64 del Código Civil colombiano | — | Se firma el acta de suspensión. |
| Cambio de alcance aprobado | [RSG-03](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/75) | El nuevo plazo queda fijado en el otrosí del cambio. |

**Segundo. Lo que no exonera.** Son responsabilidad de EL CONTRATISTA y no
eximen de las multas:

1. La ausencia o rotación de su personal
   ([RSG-13](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/51)).
   Debe reemplazar a la persona con un perfil equivalente en un máximo de
   cinco (5) días hábiles.
2. Los errores de estimación o los retrasos propios en las actividades de la
   ruta crítica
   ([RSG-12](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/50)).
3. Un rechazo de las tiendas por incumplir una política que ya estaba vigente
   al enviar la app.

**Tercero. Aviso oportuno.** Para reclamar una exoneración, EL CONTRATISTA debe
avisar por escrito dentro de los **dos (2) días hábiles** siguientes a conocer
la causa, con su evidencia y el efecto estimado en el plazo. Si avisa tarde,
pierde el derecho a la exoneración por los días anteriores al aviso.


#### CLÁUSULA NOVENA — OBLIGACIONES DE EL CONTRATISTA

1. Ejecutar el proyecto según el Plan de Gestión del Proyecto ([[08a-PMP]]),
   con el personal y la dedicación de su sección 5.1.2, y reemplazar a quien
   salga del proyecto con un perfil equivalente en un máximo de cinco (5) días
   hábiles.
2. Entregar cada hito con su informe de verificación y cumplir los criterios
   de la cláusula de aceptación.
3. Enviar a EL CONTRATANTE el informe semanal de avance y el informe mensual
   de costos con el valor ganado, y avisar por escrito, dentro de los dos (2)
   días hábiles siguientes a conocerlo, cualquier hecho que ponga en riesgo un
   hito.
4. Mantener actualizado el registro de riesgos y presentarlo en cada revisión
   de hito.
5. Tratar los datos personales como encargado del tratamiento, según la
   cláusula de datos personales.
6. Publicar la app con la cuenta de EL CONTRATANTE, cumpliendo las políticas
   vigentes de Google Play y App Store.
7. Entregar, en la aceptación final, el código fuente, el repositorio, los
   proyectos de Firebase de producción, las credenciales y la documentación,
   y retirar sus accesos ese mismo día.
8. Capacitar a los veterinarios y al personal de las clínicas piloto.

#### CLÁUSULA DÉCIMA — OBLIGACIONES DE EL CONTRATANTE

1. Pagar el valor del contrato en la forma y los plazos pactados.
2. Abrir y pagar a su nombre las cuentas de Apple Developer Program y Google
   Play Console durante la primera semana del proyecto, para que estén listas
   antes de ACT-04.
3. Disponer de al menos dos clínicas piloto que participen en el refinamiento
   de requisitos (ACT-02) y en las tres validaciones (ACT-10, ACT-16 y
   ACT-21), y gestionar las credenciales de prueba de las APIs de las clínicas
   antes de que termine ACT-17.
4. Designar un representante con autoridad para aprobar cambios y firmar las
   actas, y responder las solicitudes de aceptación y de cambio en los plazos
   de este contrato.
5. Como responsable del tratamiento de los datos personales, adoptar la
   política de tratamiento de datos y registrar la base de datos ante la
   autoridad si la ley lo exige.
6. Contratar una póliza de responsabilidad civil que cubra el uso de las
   consultas rápidas antes de la publicación de la versión 1.0 (ACT-24), y
   exigir en el acuerdo de vinculación con cada clínica que el contenido
   profesional de las respuestas es responsabilidad del veterinario
   ([RSG-14](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/52)).

#### CLÁUSULA DÉCIMA PRIMERA — GARANTÍAS Y PÓLIZAS

**Primero. Garantía de funcionamiento.** Durante los **sesenta (60) días
calendario** siguientes a la aceptación final, EL CONTRATISTA corregirá sin
costo los defectos de VetReminder 1.0 que impidan cumplir un requisito
aceptado. Los defectos de severidad alta se atienden en un máximo de dos (2)
días hábiles y los demás, en diez (10) días hábiles. La garantía no cubre
cambios de alcance, fallas de los proveedores de la nube ni modificaciones
hechas por terceros.

**Segundo. Pólizas.** EL CONTRATISTA constituirá a favor de EL CONTRATANTE, con
una aseguradora legalmente establecida en Colombia, las siguientes pólizas:

| Amparo | Valor asegurado | Vigencia |
|---|---|---|
| Buen manejo del anticipo | 100 % del anticipo | Plazo del contrato y cuatro (4) meses más |
| Cumplimiento | 10 % del valor del contrato | Plazo del contrato y cuatro (4) meses más |
| Calidad y correcto funcionamiento | 10 % del valor del contrato | Desde la aceptación final y durante la garantía, más dos (2) meses |
| Pago de salarios y prestaciones sociales | 5 % del valor del contrato | Plazo del contrato y tres (3) años más |

Su costo está incluido en el valor del contrato ([[06b-Presupuesto-Curva-S]]).

#### CLÁUSULA DÉCIMA SEGUNDA — PROPIEDAD INTELECTUAL

Los derechos patrimoniales de autor sobre el código fuente, los diseños, la
documentación y demás productos desarrollados para este contrato pertenecen a
EL CONTRATANTE desde su pago, conforme al artículo 20 de la Ley 23 de 1982
sobre obras por encargo. EL CONTRATISTA conserva los derechos morales y la
propiedad de las herramientas y componentes genéricos que ya tenía antes del
contrato, sobre los cuales concede a EL CONTRATANTE una licencia gratuita,
perpetua y no exclusiva para usar VetReminder. Las librerías de código abierto
se usan según sus propias licencias, que EL CONTRATISTA lista en la
documentación técnica.

#### CLÁUSULA DÉCIMA TERCERA — CONFIDENCIALIDAD

Las partes mantendrán en reserva la información técnica, comercial y
financiera que conozcan por este contrato, incluida la información de las
clínicas y sus sistemas. La obligación se extiende a los empleados de cada
parte, que firman un compromiso de confidencialidad, y dura hasta dos (2)
años después de terminado el contrato. No es confidencial la información que
ya era pública o que una autoridad exija revelar.

#### CLÁUSULA DÉCIMA CUARTA — TRATAMIENTO DE DATOS PERSONALES

**Primero. Roles.** EL CONTRATANTE es el **responsable** del tratamiento de los
datos personales de los dueños, cuidadores y veterinarios que usan
VetReminder. EL CONTRATISTA es el **encargado** del tratamiento durante la
ejecución del contrato, según la Ley 1581 de 2012 y el Decreto 1074 de 2015.

**Segundo. Obligaciones de EL CONTRATISTA como encargado.** Tratar los datos
solo para desarrollar y probar VetReminder; incluir en la app la aceptación
expresa de la política de datos y la opción de consultar y eliminar los datos
(RF-07); cifrar la información sensible (RNF-01 y RNF-06); restringir el
acceso a quien lo necesite; avisar a EL CONTRATANTE de cualquier incidente de
seguridad dentro de las veinticuatro (24) horas siguientes a conocerlo; y
eliminar o anonimizar los datos de los pilotos en el cierre del proyecto.

**Tercero. Responsabilidad.** Cada parte responde por los incumplimientos de
la ley que le sean atribuibles según su rol
([RSG-07](https://github.com/Calidad-Software-UNAL-2026-2/entregas-1-2-grupo-10/issues/104)).

#### CLÁUSULA DÉCIMA QUINTA — RESPONSABILIDAD E INDEMNIDAD

**Primero. Consultas rápidas.** Las consultas rápidas de VetReminder son
orientación y no reemplazan la consulta presencial ni constituyen diagnóstico
(Ley 576 de 2000). EL CONTRATISTA cumple con implementar los avisos, la
aceptación de los términos de uso antes de cada consulta (RF-33), la opción
«requiere consulta presencial» (RF-34) y la alerta de síntomas de alarma
(RF-37). El contenido profesional de las respuestas no es responsabilidad de
EL CONTRATISTA.

**Segundo. Límite.** Salvo dolo o culpa grave, la responsabilidad total de EL
CONTRATISTA por este contrato no supera el valor del contrato.

**Tercero. Indemnidad.** EL CONTRATISTA mantendrá indemne a EL CONTRATANTE
frente a reclamos de terceros por violación de derechos de propiedad
intelectual atribuibles a EL CONTRATISTA, y frente a reclamos laborales de su
personal.

#### CLÁUSULA DÉCIMA SEXTA — TERMINACIÓN

El contrato termina por: (a) el cumplimiento de su objeto y la firma del acta
de aceptación final; (b) mutuo acuerdo escrito; (c) incumplimiento grave de una
de las partes que no se corrija dentro de los quince (15) días hábiles
siguientes al aviso escrito de la otra; (d) alcanzar el tope de multas de la
cláusula de penalizaciones, a decisión de EL CONTRATANTE; o (e) fuerza mayor que
impida ejecutarlo por más de treinta (30) días calendario. Si termina antes de
tiempo, se paga a EL CONTRATISTA el trabajo aceptado hasta la fecha, EL
CONTRATISTA entrega todo lo desarrollado y, si la causa es su incumplimiento,
EL CONTRATANTE puede hacer efectiva la póliza de cumplimiento. Las partes
firman un acta de liquidación dentro de los treinta (30) días calendario
siguientes a la terminación.

#### CLÁUSULA DÉCIMA SÉPTIMA — SOLUCIÓN DE CONTROVERSIAS

Las diferencias se resuelven primero por **arreglo directo** entre los
representantes de las partes, dentro de los quince (15) días hábiles
siguientes al aviso escrito. Si no hay acuerdo, se acude a **conciliación** en
el Centro de Arbitraje y Conciliación de la Cámara de Comercio de Bogotá. Si la
conciliación fracasa, la controversia la decide un **tribunal de arbitramento**
de ese centro, con un árbitro, que decide en derecho, según la Ley 1563 de
2012. Las diferencias puramente técnicas sobre si un requisito se cumple
pueden someterse antes a un perito técnico elegido por las partes.

#### CLÁUSULA DÉCIMA OCTAVA — CESIÓN Y SUBCONTRATACIÓN

EL CONTRATISTA no puede ceder este contrato ni subcontratar su ejecución sin
autorización escrita de EL CONTRATANTE. La contratación de servicios
comerciales en la nube (Firebase, correo transaccional, herramientas de
prueba) no se considera subcontratación.

#### CLÁUSULA DÉCIMA NOVENA — AUTONOMÍA E INEXISTENCIA DE RELACIÓN LABORAL

EL CONTRATISTA ejecuta el contrato con autonomía técnica y administrativa y con
su propio personal. No existe relación laboral entre EL CONTRATANTE y el
personal de EL CONTRATISTA, quien paga sus salarios, prestaciones y aportes a
la seguridad social.

#### CLÁUSULA VIGÉSIMA — DOCUMENTOS DEL CONTRATO Y NOTIFICACIONES

**Primero. Documentos.** Hacen parte de este contrato: el Plan de Gestión del
Proyecto ([[08a-PMP]]), la línea base de requisitos (issues MOD-00 a MOD-07),
el cronograma ([[06c-Cronograma-PERT-Ruta-Critica]]), el presupuesto
([[06b-Presupuesto-Curva-S]]), el registro de riesgos, las actas de aceptación
y los otrosíes. Si hay contradicción, prevalece este contrato y después el
documento más reciente.

**Segundo. Notificaciones.** Las comunicaciones se hacen por escrito a los
correos electrónicos que las partes registren en el acta de inicio. Las
solicitudes de cambio y los avisos de riesgo se registran además como issue
del proyecto.

#### CLÁUSULA VIGÉSIMA PRIMERA — PERFECCIONAMIENTO, EJECUCIÓN Y DOMICILIO

El contrato se perfecciona con la firma de las partes y se ejecuta desde la
firma del acta de inicio y la aprobación de las pólizas. Para todos los
efectos, el domicilio contractual es Bogotá D. C.

## Firmas

En constancia se firma en Bogotá D. C., el [día] de [mes] de 2027, en dos (2)
ejemplares del mismo valor.

| EL CONTRATANTE | EL CONTRATISTA |
|---|---|
| [Nombre del representante legal] | [Nombre del representante legal] |
| [Razón social], NIT [número] | Consultora del Grupo 10 S. A. S., NIT [número] |
| Firma: ______________________ | Firma: ______________________ |
