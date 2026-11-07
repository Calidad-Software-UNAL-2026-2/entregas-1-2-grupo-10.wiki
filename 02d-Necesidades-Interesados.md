# Paso 2.3 — Necesidades de los Interesados

_Derivadas de los actores y las necesidades de negocio: qué necesita
cada actor para que se cumpla la necesidad de negocio._

| ID | Interesado | Necesidad | Relacionada con (necesidad de negocio) |
|---|---|---|---|
| NI-01 | A-01 Dueño de mascota (dueño principal) | Registrar a cada una de sus mascotas con raza, edad y enfermedades preexistentes, de modo que los cuidados queden asociados a un perfil propio y centralizado. | N-3, N-4 |
| NI-02 | A-01 Dueño de mascota (dueño principal) | Recibir un aviso antes de la fecha de cada vacuna, chequeo y tratamiento, por notificación push y correo electrónico, para no olvidar ningún cuidado de su mascota. | N-1, N-3 |
| NI-03 | A-01 Dueño de mascota (dueño principal) | Programar y modificar fácilmente los recordatorios de vacunas y visitas al veterinario desde un panel intuitivo, sin necesidad de conocimientos técnicos. | N-1, N-3 |
| NI-04 | A-01 Dueño de mascota (dueño principal) | Consultar rápidamente a su veterinario sobre los síntomas de su mascota y recibir respuesta a tiempo. | N-2 |
| NI-05 | A-01 Dueño de mascota (dueño principal) | Consultar el historial médico de su mascota para tener claridad sobre lo que se ha hecho y lo que falta. | N-4 |
| NI-06 | A-01 Dueño de mascota (dueño principal) | Invitar a otros cuidadores, asignarles un rol (consulta o gestión) y revocar su acceso de forma inmediata cuando lo considere necesario. | N-6 |
| NI-07 | A-01 Dueño de mascota (dueño principal) | Tener la certeza de que sus datos y los de su mascota están protegidos y de que la aplicación responde rápido y está disponible cuando la necesita. | N-4 |
| NI-08 | A-02 Veterinario | Contar con una interfaz propia, separada de la de los dueños, para gestionar a sus pacientes y la comunicación con sus clientes. | N-2, N-5 |
| NI-09 | A-02 Veterinario | Enviar notificaciones sobre chequeos necesarios o eventos especiales a los dueños de sus pacientes, para hacer un seguimiento proactivo de su salud. | N-1, N-5 |
| NI-10 | A-02 Veterinario | Recibir y responder las consultas rápidas de los dueños, con el contexto del perfil y el historial de la mascota. | N-2, N-4 |
| NI-11 | A-02 Veterinario | Acceder a un historial confiable de cada mascota, que indique qué cuidados se aplicaron, quién los confirmó y cuándo, para decidir con información completa. | N-4, N-6 |
| NI-12 | A-03 Clínica u hospital veterinario | Intercambiar con VetReminder los datos de sus pacientes (vacunas, tratamientos, próximos controles) desde su sistema de gestión, sin duplicar el trabajo de registro. | N-5 |
| NI-13 | A-03 Clínica u hospital veterinario | Aumentar la asistencia de sus clientes a controles y vacunaciones y fortalecer su relación con ellos mediante recordatorios y comunicación directa. | N-1, N-5 |
| NI-14 | A-03 Clínica u hospital veterinario | Mantener el control sobre qué veterinarios de la clínica participan en la plataforma y sobre la información de sus pacientes. | N-5 |
| NI-15 | A-04 Cuidador invitado | Recibir en su propio dispositivo los recordatorios de la mascota que cuida, para actuar a tiempo aunque no sea el dueño principal. | N-1, N-6 |
| NI-16 | A-04 Cuidador invitado | Ver el historial y los recordatorios de la mascota (rol de consulta) para saber qué cuidados están al día y cuáles están pendientes. | N-6 |
| NI-17 | A-04 Cuidador invitado | Confirmar vacunas o tratamientos ya aplicados y editar recordatorios (rol de gestión), y que el cambio se refleje de inmediato para los demás cuidadores. | N-6, N-3 |
| NI-18 | A-04 Cuidador invitado | No recibir notificaciones de recordatorios que otro cuidador ya confirmó, para evitar dosis duplicadas y confusiones. | N-6 |
| NI-19 | A-05 Administrador del sistema | Validar las cuentas de veterinarios y clínicas antes de darles acceso a la interfaz profesional, para proteger a los usuarios y la información. | N-5, N-2 |
| NI-20 | A-05 Administrador del sistema | Operar la plataforma con alta disponibilidad (99,9 %), detectar y gestionar incidentes y monitorear el envío de notificaciones. | N-3, N-4 |
| NI-21 | A-05 Administrador del sistema | Desplegar actualizaciones y correcciones en un tiempo máximo de 48 horas, sin afectar el servicio a los usuarios. | N-4 |

> Cada necesidad de los interesados tiene un ID (NI-01 a NI-21) para que
> los requisitos registrados como Issues puedan citar de qué NI proceden.
>
> Los requisitos funcionales y no funcionales (desglose de estas
> necesidades) se gestionan como **Issues**: cada módulo es un issue padre
> (`tipo:modulo`) y sus requisitos son sub-issues (`tipo:funcional` /
> `tipo:no-funcional`). Se listan, agrupados por módulo, en la vista
> "Registro de Requisitos" del GitHub Project — no en esta página.
