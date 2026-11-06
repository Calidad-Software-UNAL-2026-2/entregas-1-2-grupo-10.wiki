# Paso 2.1 — Actores

_Identificar los actores/roles mencionados o inferibles del modelo verbal
y de la extensión del Paso 1._

| ID | Actor/Rol | Descripción | Mencionado explícitamente / Inferido |
|---|---|---|---|
| A-01 | Dueño de mascota (dueño principal) | Persona que registra a sus mascotas con raza, edad y enfermedades preexistentes. Programa recordatorios de vacunas y visitas, recibe notificaciones push y correos y hace consultas rápidas a su veterinario sobre síntomas. Busca no olvidar los cuidados de su mascota. Con la extensión del Paso 1, también invita a otros cuidadores, les asigna un rol y puede revocar su acceso. | **Explícito.** «Los dueños de mascotas podrán crear un perfil para cada animal» y «programar recordatorios para vacunas y visitas al veterinario». El rol de dueño principal sale de [[01-Extension-Modelo-Verbal]]. |
| A-02 | Veterinario | Profesional que atiende a las mascotas. Usa una interfaz separada de la de los dueños para enviar notificaciones sobre eventos especiales o chequeos necesarios y para responder las consultas rápidas. Busca hacer un seguimiento proactivo de sus pacientes. | **Explícito.** «Los veterinarios tendrán acceso a una interfaz separada» y «consultas rápidas que permitirá a los dueños preguntar a su veterinario». |
| A-03 | Clínica u hospital veterinario | Organización donde trabajan los veterinarios. Comparte con VetReminder los datos de sus pacientes (vacunas, tratamientos, próximos controles) a través de su sistema de gestión. Busca fidelizar a sus clientes y aumentar la asistencia a controles. Su sistema de gestión se trata como interfaz externa en [[02e-Requisitos-Interfaz]] (INT-07). | **Explícito.** «Este software no solo se dirige a los propietarios de animales, sino también a veterinarios, clínicas y hospitales veterinarios». |
| A-04 | Cuidador invitado | Familiar, pareja, paseador o cuidador temporal que el dueño principal invita al perfil de una mascota. Recibe los recordatorios en su propio dispositivo. Con rol de **consulta** solo ve el historial y los recordatorios; con rol de **gestión** además confirma vacunas o tratamientos aplicados y edita recordatorios. | **Inferido de la extensión.** Decisión del equipo en [[01-Extension-Modelo-Verbal]]; no hace parte del enunciado original. |
| A-05 | Administrador del sistema | Miembro del equipo que opera la plataforma: valida las cuentas de veterinarios y clínicas, gestiona incidentes y despliega actualizaciones. | **Inferido.** El enunciado exige una interfaz separada para veterinarios, disponibilidad del 99,9 % y cambios implementados en máximo 48 horas, lo que requiere alguien que controle quién accede como veterinario y opere el servicio. |

> Los sistemas externos (Firebase, servicios de notificación y correo,
> sistemas de gestión de las clínicas) no se registran como actores: se
> documentan en [[02e-Requisitos-Interfaz]].
