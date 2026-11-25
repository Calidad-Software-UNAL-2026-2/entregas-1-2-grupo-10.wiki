# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

VetReminder depende de catorce sistemas o servicios externos. Cuatro salen
directamente del enunciado: Firebase para los datos en la nube, las
notificaciones push, el correo electrónico y las APIs de las clínicas
veterinarias. Los demás se infieren de lo que el enunciado exige.
Siguiendo la práctica **CMMI RD SP 2.3 Identificar Requerimientos de
Interfaz** con la profundidad acotada definida en
[[02a-Tailoring-Normativo-Requisitos]], aquí se identifica cada interacción,
qué datos cruzan, con qué mecanismo previsto y por qué existe. El protocolo
detallado se define en la arquitectura (ACT-03).

## Interfaces identificadas

| ID | Sistema/Servicio externo | Tipo de interacción | Datos que se intercambian | Módulos relacionados | RF y RNF relacionados | Justificación/Origen |
|---|---|---|---|---|---|---|
| INT-01 | Firebase Authentication | Bidireccional. La app envía credenciales y recibe un token de sesión (SDK de Firebase, OAuth 2.0 / OpenID Connect). | Correo, contraseña o cuenta de terceros, identificador de usuario, rol, token de sesión. | MOD-01, MOD-07 | RF-01 a RF-05, RF-07, RF-38, RF-39 · RNF-01, RNF-02, RNF-10, RNF-16 | **Inferido.** El enunciado define Firebase como plataforma y exige perfiles por usuario y una interfaz separada para veterinarios, lo que requiere autenticar y distinguir roles. |
| INT-02 | Cloud Firestore (Firebase) | Bidireccional, con sincronización en tiempo real (SDK de Firebase). | Perfiles de usuario y de mascota, historial médico, recordatorios programados, consultas y respuestas. | MOD-02, MOD-03, MOD-04, MOD-05, MOD-06, MOD-07 | RF-07 a RF-11, RF-13 a RF-21, RF-24 a RF-34, RF-36, RF-38 a RF-42 · RNF-01, RNF-03, RNF-05, RNF-06, RNF-10, RNF-13, RNF-15, RNF-16 | **Explícito.** «Firebase para la gestión de datos en la nube». Para MOD-07 se usa además la sincronización en tiempo real con persistencia sin conexión, que sostiene el requisito de reflejar una confirmación en ≤ 5 s (RNF-15). |
| INT-03 | Cloud Storage para Firebase | Bidireccional. La app sube y descarga archivos (SDK de Firebase, HTTPS). | Fotos de la mascota, fotos de síntomas en las consultas y documentos del historial (carné, resultados de exámenes). | MOD-02, MOD-03, MOD-06 | RF-11, RF-12, RF-16, RF-19, RF-33 · RNF-01, RNF-06, RNF-10, RNF-17 | **Inferido.** Las consultas sobre síntomas y el historial médico suelen necesitar imágenes y documentos, que no conviene guardar en la base de datos. |
| INT-04 | Firebase Cloud Messaging (FCM) | Saliente. El sistema envía notificaciones push a los dispositivos Android (API HTTP de FCM). | Token del dispositivo, título y cuerpo del recordatorio o aviso, identificador de la mascota. | MOD-04, MOD-05, MOD-06, MOD-07 | RF-22, RF-28, RF-29, RF-35 · RNF-07, RNF-08, RNF-10, RNF-13 | **Explícito.** «Recordatorios que se enviarán a través de notificaciones push». |
| INT-05 | Apple Push Notification service (APNs) | Saliente. Las notificaciones push llegan a iOS a través de FCM, que las reenvía a APNs. | Los mismos de INT-04 más el certificado o la llave de APNs de la cuenta de Apple. | MOD-04, MOD-05, MOD-06, MOD-07 | RF-22, RF-28, RF-29, RF-35 · RNF-07, RNF-08 | **Inferido.** React Native produce la app para Android e iOS, y en iOS el único canal de push es APNs. |
| INT-06 | Servicio de correo transaccional (SMTP o API HTTP de un proveedor) | Saliente. El sistema envía correos automáticos. | Dirección del destinatario, recordatorios, avisos del veterinario, recuperación de contraseña, invitaciones a cuidadores. | MOD-01, MOD-04, MOD-05, MOD-06, MOD-07 | RF-01, RF-03, RF-06, RF-07, RF-23, RF-28, RF-29, RF-35, RF-38 · RNF-07, RNF-08 | **Explícito.** «Notificaciones push y correos electrónicos». |
| INT-07 | APIs de los sistemas de gestión de clínicas y hospitales veterinarios | Entrante. VetReminder consulta el sistema de la clínica y recibe los datos de los pacientes vinculados; no escribe en él. Se asume REST/JSON; el formato y la autenticación se acuerdan con cada clínica (ACT-17). | Datos del paciente, vacunas aplicadas, tratamientos y fechas de próximos controles. | MOD-03, MOD-05 | RF-31 · RNF-14 | **Explícito.** «APIs para la integración con sistemas de clínicas veterinarias» e «integración con bases de datos veterinarias». |
| INT-08 | Firebase Crashlytics y Performance Monitoring (o servicios equivalentes) | Saliente. La app reporta errores, cierres inesperados y tiempos de carga (SDK de Firebase). | Trazas de error anonimizadas, tiempos de carga, versión de la app, modelo de dispositivo. | MOD-00 | RNF-03, RNF-05, RNF-08 | **Inferido.** Sin un registro de fallos y de tiempos no se puede medir el «índice de fallos menor al 1 %» ni el tiempo de respuesta de dos segundos que pide el enunciado. |
| INT-09 | Tiendas de aplicaciones (Google Play y App Store) | Saliente. El equipo publica la app y sus actualizaciones (consolas de Google Play y App Store Connect). | Binarios de la app, versión, ficha de la tienda, declaración de privacidad. | MOD-00 | RNF-12 | **Inferido.** Es el único medio de distribuir una app móvil y condiciona la meta de mantenibilidad de desplegar cambios en 48 horas como máximo. |
| INT-10 | Enlaces universales de iOS (Universal Links) y App Links de Android | Entrante. El enlace de invitación que llega por correo (INT-06) abre la app directamente en la pantalla para aceptar la invitación, o la tienda si la app no está instalada. | Token de invitación, identificador de la mascota, rol asignado. | MOD-07 | RF-38, RF-39 | **Inferido de la extensión** ([[01-Extension-Modelo-Verbal]]). Lo exigen RF-38 y RF-39: el invitado debe poder aceptar desde el correo sin buscar la mascota a mano. |
| INT-11 | Servicio de actualizaciones por aire (OTA) para React Native | Bidireccional. El equipo publica el paquete de código JavaScript y la app consulta si hay una versión nueva y la descarga (HTTPS). | Paquete JavaScript firmado, versión de la app, canal (pruebas o producción). | MOD-00 | RNF-12 | **Inferido.** El enunciado pide desplegar cambios en 48 horas como máximo, y la revisión de las tiendas (INT-09) puede tardar más. |
| INT-12 | Monitor externo de disponibilidad | Entrante. El monitor consulta el servicio cada minuto y avisa al equipo si no responde (HTTPS). | Estado y tiempo de respuesta del servicio, hora de cada caída. No recibe datos personales. | MOD-00 | RNF-10 | **Inferido.** El 99,9 % de tiempo de actividad del enunciado solo se puede demostrar con una medición ajena a la plataforma que se mide. |
| INT-13 | Cloud Functions y programador de tareas de Google Cloud | Bidireccional. El programador despierta las funciones a la hora de cada recordatorio; las funciones leen los datos, envían por INT-04, INT-05 e INT-06 y sincronizan con las clínicas por INT-07. | Recordatorios por enviar, resultado de cada envío y reintento, sincronizaciones pendientes. | MOD-04, MOD-05 | RF-20, RF-22, RF-23, RF-31 · RNF-07, RNF-08, RNF-10, RNF-13, RNF-14 | **Inferido.** Los recordatorios deben salir a su hora aunque ningún usuario tenga la app abierta, así que no los puede enviar el teléfono. |
| INT-14 | Firebase Hosting | Saliente. El equipo publica el portal web y los usuarios lo abren en el navegador (HTTPS). | Archivos del portal y archivos de verificación del dominio que usa INT-10. | MOD-05, MOD-06, MOD-07 | RF-27 a RF-30, RF-32, RF-34, RF-38 · RNF-10, RNF-12 | **Inferido.** El enunciado pide una interfaz separada para los veterinarios y define Firebase como plataforma. |

La columna «RF y RNF relacionados» reúne los requisitos que citan la interfaz
por su ID en el campo Origen/Trazabilidad y los que la usan según sus criterios
de aceptación. Si cambia una interfaz, esa columna dice qué hay que revisar.

## Supuestos y restricciones

- **No todas las clínicas tienen API.** Se supone que habrá clínicas sin
  sistema de gestión o con sistemas incompatibles entre sí. Para ellas hay
  dos alternativas: la clínica carga un archivo CSV (RF-31, criterio 4) o el
  veterinario registra los datos a mano desde el portal (RF-27, criterio 3).
  Este supuesto pone en riesgo la «integración con bases de datos
  veterinarias» del enunciado y se gestiona en RSG-11.
- **La clínica es la fuente de los datos.** En esta versión los datos de
  INT-07 viajan solo de la clínica hacia VetReminder, que es lo que pide RF-31.
  El veterinario que use el portal ve allí lo que registra el dueño (RF-27).
- **La entrega de las notificaciones push no está garantizada.** Android e
  iOS pueden retrasar o bloquear notificaciones cuando la app está en
  segundo plano o el usuario activa el ahorro de batería. Por eso el correo
  (INT-06) funciona como canal de respaldo para los recordatorios
  (RSG-06).
- **La disponibilidad depende de un tercero.** El 99,9 % de tiempo de
  actividad que pide el enunciado está limitado por el acuerdo de nivel de
  servicio de Firebase y Google Cloud (INT-01 a INT-04, INT-13 e INT-14). Se
  gestiona en RSG-08.
- **Datos personales y de salud.** Los datos de dueños y mascotas que
  cruzan INT-01, INT-02, INT-03 e INT-07 viajan cifrados en tránsito (TLS)
  y se almacenan cifrados, como exige el enunciado. Su tratamiento queda
  sujeto a la Ley 1581 de 2012 de protección de datos personales.
- **Cuentas de desarrollador.** INT-05 e INT-09 requieren cuentas de
  desarrollador de Apple y Google. Las abre y las paga el cliente a su
  nombre, así que no entran en el presupuesto
  ([[06b-Presupuesto-Curva-S]]; [[08b-Contrato]]).
- **Cuidadores compartidos (extensión).** MOD-07 no agrega proveedores
  nuevos de datos: reutiliza Firebase (INT-01, INT-02), las notificaciones
  (INT-04, INT-05) y el correo (INT-06), y solo suma los enlaces de invitación
  (INT-10), cuya verificación de dominio se publica en INT-14. El enlace caduca a los 7 días (RF-38).
- **Servicios por elegir.** El proveedor de INT-06, INT-11 e INT-12 se elige en
  la arquitectura (ACT-03). Mientras tanto se supone que el volumen de los
  pilotos cabe en el plan gratuito de INT-11, que por eso no tiene línea propia
  en el presupuesto.
- **Herramientas del equipo.** GitHub, GitHub Actions, la herramienta de diseño
  y la de pruebas de carga sirven para construir y verificar el producto, pero
  no intercambian datos con él cuando está en uso. No son interfaces.
- **Fuera de alcance.** La compra de productos veterinarios y la conexión
  con dispositivos *wearables* se mencionan en el enunciado como
  ampliaciones futuras. No se definen interfaces para ellas en esta versión.
