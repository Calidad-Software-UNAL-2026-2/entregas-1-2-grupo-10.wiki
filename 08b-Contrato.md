# Paso 8.3 — Contrato

_Seguir la forma y estructura explicada en clase. Adaptar cláusulas de
alcance, penalizaciones y entregables a los riesgos y dominio ya
identificados (no dejarlo genérico — eso es lo que distingue el nivel
Sobresaliente/Excelente en la matriz de niveles)._

## Cláusulas

_(desarrollar según lo visto en clase)_

### Cláusulas de alcance, aceptación y control de cambios

> Redacta @JemPak (T35). En este contrato, **EL CONTRATANTE** es el cliente
> que adquiere VetReminder y **EL CONTRATISTA** es la consultora que lo
> desarrolla. La numeración definitiva de estas cláusulas se ajusta a la
> estructura general del contrato.

#### CLÁUSULA — ALCANCE DEL CONTRATO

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

**Cuarto. Supuestos del alcance.** El alcance supone que EL CONTRATANTE
dispone de al menos dos clínicas piloto que participan en el refinamiento de
requisitos y en las validaciones, y que entrega a tiempo las credenciales de
prueba de las APIs de las clínicas antes de que termine la actividad ACT-17.
Si un supuesto no se cumple, se aplica el procedimiento de control de cambios
de este contrato.

#### CLÁUSULA — ACEPTACIÓN DE LOS ENTREGABLES

**Primero. Criterios de aceptación.** Cada incremento y la entrega final se
aceptan cuando se cumplen, al mismo tiempo, estas condiciones objetivas:

1. Cada requisito funcional del incremento cumple sus criterios de
   aceptación, escritos en su issue en formato Dado/Cuando/Entonces.
2. Cada requisito no funcional del incremento alcanza el umbral escrito en su
   issue. En particular:

   | Requisito de calidad | Umbral de aceptación |
   |---|---|
   | Tiempo de respuesta al cargar datos o enviar recordatorios | ≤ 2 segundos en el 95 % de las peticiones (RNF-03, RNF-05, RNF-07) |
   | Disponibilidad del servicio | ≥ 99,9 % mensual, medida en las pruebas de sistema (RNF-10) |
   | Usabilidad | Puntaje SUS > 80 con usuarios del piloto (RNF-09) |
   | Confiabilidad | Índice de fallos < 1 % de los recordatorios programados (RNF-08) |
   | Mantenibilidad | El 95 % de los cambios aprobados queda en producción en ≤ 48 horas (RNF-12) |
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
e iOS, análisis (disponibilidad frente al acuerdo de servicio de Firebase) e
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

#### CLÁUSULA — CONTROL DE CAMBIOS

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

### Cláusulas de plazo, pagos y penalizaciones

> Redacta @ByronArenilla (T34). Usa las mismas partes de las cláusulas
> anteriores: **EL CONTRATANTE** (cliente) y **EL CONTRATISTA** (consultora).
> Las fechas salen de los Milestones H1 a H5 y de
> [[06c-Cronograma-PERT-Ruta-Critica]]. La numeración definitiva se ajusta a
> la estructura general del contrato.

#### CLÁUSULA — PLAZO DE EJECUCIÓN

**Primero. Plazo total.** El plazo es de **seis (6) meses**, contados desde la
firma del acta de inicio, prevista para el lunes 1 de febrero de 2027, hasta el
**viernes 30 de julio de 2027**. Si el acta de inicio se firma en otra fecha,
todas las fechas de esta cláusula se mueven el mismo número de días hábiles.

**Segundo. Entregas por hito.** EL CONTRATISTA entregará cada hito para
aceptación, con su informe de verificación y la demostración de la cláusula de
aceptación, a más tardar en estas fechas:

| Hito | Qué se entrega | Fecha contractual de entrega |
|---|---|---|
| H1 — Línea base técnica | Requisitos refinados y aprobados con las clínicas piloto, arquitectura, entorno con integración continua y sistema de diseño accesible | 2 de marzo de 2027 |
| H2 — Incremento 1 | Cuentas, perfiles de mascotas y recordatorios por *push* y correo, verificados y validados en el piloto (SUS) | 22 de abril de 2027 |
| H3 — Incremento 2 | Historial médico, portal veterinario y consultas rápidas, verificados y validados | 27 de mayo de 2027 |
| H4 — Incremento 3 | Conector con las clínicas que tengan API (o importación CSV), cuidadores compartidos y pruebas de sistema | 7 de julio de 2027 |
| H5 — Entrega final | VetReminder 1.0 publicada en Google Play y App Store, código fuente, documentación, manuales y capacitación | 30 de julio de 2027 |

La fecha de H5 incluye un margen de 8 días hábiles sobre la fecha planificada
(19 de julio). Ese margen es del proyecto y lo administra EL CONTRATISTA
según el plan de control del cronograma del PMP ([[08a-PMP]], sección 6.3).

**Tercero. Suspensión.** El plazo se suspende, mediante acta firmada por las
partes, por fuerza mayor o caso fortuito, o por causas atribuibles a EL
CONTRATANTE (cláusula de exoneraciones). Al reanudar, el plazo se amplía en
los mismos días hábiles de la suspensión.

**Cuarto. Prórrogas.** El plazo solo se prorroga por otrosí, después del
procedimiento de control de cambios.

#### CLÁUSULA — VALOR Y FORMA DE PAGO

**Primero. Valor.** El contrato es de **precio global fijo**. Su valor total es
de **[VALOR TOTAL] pesos colombianos**, IVA incluido, y corresponde al
presupuesto total de [[06b-Presupuesto-Curva-S]] (línea base de costo más
reservas). Incluye el personal, los servicios en la nube durante la ejecución
y las herramientas del proyecto. No incluye las cuentas de Apple Developer
Program y Google Play Console, que EL CONTRATANTE abre y paga a su nombre, ni
los costos de operación después de la aceptación final.

**Segundo. Pagos por hito.** EL CONTRATANTE pagará así:

| Pago | Condición | Porcentaje del valor |
|---|---|---|
| Pago anticipado | Firma del acta de inicio y entrega de la póliza de buen manejo del anticipo | 10 % |
| Hito H1 | Acta de aceptación de H1 | 10 % |
| Hito H2 | Acta de aceptación de H2 | 25 % |
| Hito H3 | Acta de aceptación de H3 | 25 % |
| Hito H4 | Acta de aceptación de H4 | 20 % |
| Hito H5 | Acta de aceptación final y entrega del código fuente, las cuentas, los proyectos de Firebase de producción y la documentación | 10 % |

Los porcentajes siguen el esfuerzo de cada hito: los incrementos 1 y 2
concentran la mayor parte de la construcción (814 y 859 horas del análisis de
puntos de función). El último pago funciona como retención: solo se paga
cuando EL CONTRATANTE tiene en su poder todo lo necesario para operar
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

#### CLÁUSULA — PENALIZACIONES POR RETRASO

**Primero. Retraso en un hito intermedio (H1 a H4).** Si EL CONTRATISTA entrega
un hito intermedio más de **cinco (5) días hábiles** después de su fecha
contractual, pagará una multa del **0,5 % del valor del pago de ese hito por
cada día hábil** de retraso después de esos cinco días, con un máximo del 10 %
de ese pago. La multa se descuenta del pago del hito.

**Segundo. Reintegro si se recupera el plazo.** Los cuatro hitos intermedios
están en la ruta crítica, así que un retraso temprano se puede recuperar
después. Si la entrega final se acepta a más tardar el 30 de julio de 2027,
EL CONTRATANTE reintegra las multas de los hitos intermedios junto con el
último pago. Así la multa premia recuperar el plazo y no solo castiga el
retraso.

**Tercero. Retraso en la entrega final (H5).** Si la entrega final se hace
después del 30 de julio de 2027, EL CONTRATISTA pagará una multa del **0,2 % del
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

#### CLÁUSULA — EXONERACIONES Y ESCENARIOS PREVISTOS

**Primero. Cuándo no hay multa.** No hay multa, y el plazo del hito afectado se
amplía en los días de afectación, cuando el retraso se debe a una de estas
causas, que salen del registro de riesgos del proyecto:

| Escenario | Riesgo | Condición para la exoneración |
|---|---|---|
| Una clínica no tiene API documentada o no entrega sus credenciales de prueba antes de que termine ACT-17 | [RSG-11](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10/issues/49) | Se aplica el cuarto punto de la cláusula de control de cambios: la integración con esa clínica pasa a importación CSV. |
| Google Play o App Store rechaza la app o demora su revisión más de cinco (5) días hábiles | [RSG-15](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10/issues/53) | EL CONTRATISTA envió la app cumpliendo las políticas de la tienda vigentes en la fecha de envío y corrigió cada observación en un máximo de tres (3) días hábiles. |
| Falla de Firebase, Google o Apple que supera el acuerdo de servicio del proveedor | [RSG-08](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10/issues/105) | La falla está registrada en la página de estado del proveedor. Esos periodos tampoco cuentan para medir la disponibilidad de RNF-10. |
| EL CONTRATANTE no abre las cuentas de las tiendas antes de ACT-04, las clínicas piloto no asisten a una validación o un pago está en mora | — | EL CONTRATISTA lo informó por escrito cuando ocurrió. |
| Fuerza mayor o caso fortuito, según el artículo 64 del Código Civil colombiano | — | Se firma el acta de suspensión. |
| Cambio de alcance aprobado | [RSG-03](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10/issues/75) | El nuevo plazo queda fijado en el otrosí del cambio. |

**Segundo. Lo que no exonera.** Son responsabilidad de EL CONTRATISTA y no
eximen de las multas:

1. La ausencia o rotación de su personal
   ([RSG-13](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10/issues/51)).
   Debe reemplazar a la persona con un perfil equivalente en un máximo de
   cinco (5) días hábiles.
2. Los errores de estimación o los retrasos propios en las actividades de la
   ruta crítica
   ([RSG-12](https://github.com/Calidad-Software-UNAL-2026-2/entrega1-grupo-10/issues/50)).
3. Un rechazo de las tiendas por incumplir una política que ya estaba vigente
   al enviar la app.

**Tercero. Aviso oportuno.** Para reclamar una exoneración, EL CONTRATISTA debe
avisar por escrito dentro de los **dos (2) días hábiles** siguientes a conocer
la causa, con su evidencia y el efecto estimado en el plazo. Si avisa tarde,
pierde el derecho a la exoneración por los días anteriores al aviso.
