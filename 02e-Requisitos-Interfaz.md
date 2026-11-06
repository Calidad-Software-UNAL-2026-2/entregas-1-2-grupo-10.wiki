# Paso 2.5 — Requisitos de Interfaz

_Interacciones con otros sistemas o servicios mencionados o inferidos
(APIs, pasarelas de pago, servicios de notificación, etc.)._

VetReminder depende de diez sistemas o servicios externos. Cuatro salen
directamente del enunciado: Firebase para los datos en la nube, las
notificaciones push, el correo electrónico y las APIs de las clínicas
veterinarias. Los demás se infieren de lo que el enunciado exige.
Siguiendo la práctica **CMMI RD SP 2.3 Identificar Requerimientos de
Interfaz** con la profundidad acotada definida en
[[02a-Tailoring-Normativo-Requisitos]], aquí se identifica cada interacción,
qué datos cruzan y por qué existe, sin especificar todavía el protocolo en
detalle.

## Interfaces identificadas

| ID | Sistema/Servicio externo | Tipo de interacción | Datos que se intercambian | Módulos relacionados | Justificación/Origen |
|---|---|---|---|---|---|
| INT-01 | Firebase Authentication | Bidireccional. La app envía credenciales y recibe un token de sesión (SDK de Firebase, OAuth 2.0 / OpenID Connect). | Correo, contraseña o cuenta de terceros, identificador de usuario, rol, token de sesión. | MOD-01, MOD-07 | **Inferido.** El enunciado define Firebase como plataforma y exige perfiles por usuario y una interfaz separada para veterinarios, lo que requiere autenticar y distinguir roles. |
| INT-02 | Cloud Firestore (Firebase) | Bidireccional, con sincronización en tiempo real (SDK de Firebase). | Perfiles de usuario y de mascota, historial médico, recordatorios programados, consultas y respuestas. | MOD-02, MOD-03, MOD-04, MOD-05, MOD-06, MOD-07 | **Explícito.** «Firebase para la gestión de datos en la nube». Para MOD-07 se usa además la sincronización en tiempo real con persistencia sin conexión, que sostiene el requisito de reflejar una confirmación en ≤ 5 s (RNF-15). |
| INT-03 | Cloud Storage para Firebase | Bidireccional. La app sube y descarga archivos. | Fotos de la mascota, fotos de síntomas en las consultas y documentos del historial (carné, resultados de exámenes). | MOD-02, MOD-03, MOD-06 | **Inferido.** Las consultas sobre síntomas y el historial médico suelen necesitar imágenes y documentos, que no conviene guardar en la base de datos. |
| INT-04 | Firebase Cloud Messaging (FCM) | Saliente. El sistema envía notificaciones push a los dispositivos Android. | Token del dispositivo, título y cuerpo del recordatorio o aviso, identificador de la mascota. | MOD-04, MOD-05, MOD-06, MOD-07 | **Explícito.** «Recordatorios que se enviarán a través de notificaciones push». |
| INT-05 | Apple Push Notification service (APNs) | Saliente. Las notificaciones push llegan a iOS a través de FCM, que las reenvía a APNs. | Los mismos de INT-04 más el certificado o la llave de APNs de la cuenta de Apple. | MOD-04, MOD-05, MOD-06, MOD-07 | **Inferido.** React Native produce la app para Android e iOS, y en iOS el único canal de push es APNs. |
| INT-06 | Servicio de correo transaccional (SMTP o API HTTP de un proveedor) | Saliente. El sistema envía correos automáticos. | Dirección del destinatario, recordatorios, avisos del veterinario, recuperación de contraseña, invitaciones a cuidadores. | MOD-01, MOD-04, MOD-05, MOD-06, MOD-07 | **Explícito.** «Notificaciones push y correos electrónicos». |
| INT-07 | APIs de los sistemas de gestión de clínicas y hospitales veterinarios | Bidireccional. VetReminder consulta y recibe datos de la clínica, y le envía los datos que la clínica acepte. Se asume REST/JSON; el formato y la autenticación se acuerdan con cada clínica. | Datos del paciente, vacunas aplicadas, tratamientos, fechas de próximos controles, eventos especiales de la clínica. | MOD-03, MOD-05 | **Explícito.** «APIs para la integración con sistemas de clínicas veterinarias» e «integración con bases de datos veterinarias». |
| INT-08 | Firebase Crashlytics (o servicio equivalente de reporte de fallos) | Saliente. La app reporta errores y cierres inesperados. | Trazas de error anonimizadas, versión de la app, modelo de dispositivo. | MOD-00 | **Inferido.** Sin un registro de fallos no se puede medir el requisito de calidad «índice de fallos menor al 1 %». |
| INT-09 | Tiendas de aplicaciones (Google Play y App Store) | Saliente. El equipo publica la app y sus actualizaciones. | Binarios de la app, versión, ficha de la tienda, declaración de privacidad. | MOD-00 | **Inferido.** Es el único medio de distribuir una app móvil y condiciona la meta de mantenibilidad de desplegar cambios en 48 horas como máximo. |
| INT-10 | Enlaces universales de iOS (Universal Links) y App Links de Android | Entrante. El enlace de invitación que llega por correo (INT-06) abre la app directamente en la pantalla para aceptar la invitación, o la tienda si la app no está instalada. | Token de invitación, identificador de la mascota, rol asignado. | MOD-07 | **Inferido de la extensión** ([[01-Extension-Modelo-Verbal]]). Lo exigen RF-38 y RF-39: el invitado debe poder aceptar desde el correo sin buscar la mascota a mano. |

Cuando existan los issues de requisitos, cada RF o RNF que use una de estas
interfaces la citará por su ID (INT-XX) en el campo Origen/Trazabilidad.

## Supuestos y restricciones

- **No todas las clínicas tienen API.** Se supone que habrá clínicas sin
  sistema de gestión o con sistemas incompatibles entre sí. Para ellas, el
  veterinario registra los datos manualmente desde el portal (MOD-05). Este
  supuesto pone en riesgo la «integración con bases de datos veterinarias»
  del enunciado y se analiza en el registro de riesgos (Paso 5).
- **La entrega de las notificaciones push no está garantizada.** Android e
  iOS pueden retrasar o bloquear notificaciones cuando la app está en
  segundo plano o el usuario activa el ahorro de batería. Por eso el correo
  (INT-06) funciona como canal de respaldo para los recordatorios.
- **La disponibilidad depende de un tercero.** El 99,9 % de tiempo de
  actividad que pide el enunciado está limitado por el acuerdo de nivel de
  servicio de Firebase (INT-01 a INT-04).
- **Datos personales y de salud.** Los datos de dueños y mascotas que
  cruzan INT-01, INT-02, INT-03 e INT-07 viajan cifrados en tránsito (TLS)
  y se almacenan cifrados, como exige el enunciado. Su tratamiento queda
  sujeto a la Ley 1581 de 2012 de protección de datos personales.
- **Cuentas de desarrollador.** INT-05 e INT-09 requieren cuentas de
  desarrollador de Apple y Google. Su costo entra en el presupuesto
  (Paso 6).
- **Cuidadores compartidos (extensión).** MOD-07 no agrega proveedores
  nuevos de datos: reutiliza Firebase (INT-01, INT-02), las notificaciones
  (INT-04, INT-05) y el correo (INT-06), y solo suma los enlaces de invitación
  (INT-10). El enlace caduca a los 7 días (RF-38).
- **Fuera de alcance.** La compra de productos veterinarios y la conexión
  con dispositivos *wearables* se mencionan en el enunciado como
  ampliaciones futuras. No se definen interfaces para ellas en esta versión.
