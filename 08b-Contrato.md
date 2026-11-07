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
