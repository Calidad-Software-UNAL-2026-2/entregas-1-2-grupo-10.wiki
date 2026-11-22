# Paso 1 — Extensión del Modelo Verbal

> Recuerda: mínimo 1 funcionalidad adicional + 1 requisito de calidad
> asociado, señalados explícitamente como decisión del equipo (no parte
> del enunciado original).

**Decisión del equipo.** La funcionalidad y el requisito de calidad de esta
página son una decisión del equipo y no hacen parte del enunciado original
de VetReminder.

## Funcionalidad adicional propuesta por el equipo: Gestión de múltiples cuidadores por mascota (perfil compartido con roles).

El equipo propone que el dueño principal de una mascota pueda invitar a otras personas de su entorno (familiares, pareja, paseador o cuidador temporal) para que compartan el perfil de esa mascota. Cada persona invitada recibirá los recordatorios de vacunación, chequeos y tratamientos del animal en su propio dispositivo. El dueño principal definirá el rol de cada invitado: puede ser solo de consulta (ver el historial y los recordatorios) o de gestión (confirmar que una vacuna o un tratamiento ya fue aplicado, y editar recordatorios).

Cuando cualquiera de los cuidadores marque un recordatorio como cumplido, el sistema lo reflejará de inmediato en el perfil compartido y dejará de insistir a los demás con esa notificación. Así se evitan duplicidades, como dos personas aplicando la misma dosis, y olvidos por suponer que “otro ya lo hizo”. El historial registrará quién realizó cada confirmación y cuándo.

## Requisito de calidad asociado

Consistencia y oportunidad en la sincronización entre cuidadores (atributo: confiabilidad y seguridad de acceso).

Cuando un cuidador confirme un recordatorio como cumplido, el cambio deberá reflejarse en los dispositivos de todos los cuidadores del perfil en máximo 5 segundos bajo conexión estable. Si el cuidador que confirma no tiene conexión, el cambio queda guardado en su dispositivo y se sincroniza con los demás en máximo 5 segundos después de recuperar la conexión. Esta métrica quedó en RNF-15.

El sistema deberá garantizar que ningún recordatorio ya confirmado vuelva a notificarse a otro cuidador del mismo perfil (0 notificaciones duplicadas tras la confirmación, medido en las pruebas de aceptación).

Los permisos por rol deberán cumplirse en el 100% de los intentos de acceso: un cuidador con rol de solo consulta no podrá modificar ni eliminar datos. El dueño principal podrá revocar el acceso de un invitado, con efecto inmediato.

## Justificación de la decisión

Como equipo, notamos que el enunciado parte de un supuesto que no siempre se cumple: que cada mascota tiene un único usuario responsable de su cuidado. En la vida real, los animales suelen vivir en hogares donde varias personas participan en su día a día, ya sean familiares, la pareja o un paseador o cuidador temporal. Si los recordatorios llegan solo a una persona que quizá no es quien lleva a la mascota al veterinario, el sistema pierde eficacia y se compromete el objetivo central del proyecto: aumentar el cumplimiento de vacunaciones y visitas. Además, sin coordinación entre cuidadores aparece un riesgo que el enunciado no contempla: la doble aplicación de una dosis o el olvido de un tratamiento por suponer que “otro ya lo hizo”, situaciones que afectan directamente la salud del animal.

Decidimos incluir esta extensión porque creemos que fortalece el valor real de la aplicación sin desviarla de su propósito. Al permitir el cuidado compartido, la meta de que el 70% de los usuarios reporte una mejora en el seguimiento de la salud de sus mascotas se vuelve más alcanzable, ya que los recordatorios llegan a quienes realmente pueden actuar sobre ellos. También consideramos que esta funcionalidad aumenta la confianza de los usuarios, pues el historial deja constancia de quién realizó cada acción y cuándo, lo que da transparencia y ayuda a los veterinarios a contar con información más completa y confiable durante las consultas.

## Revisión

Revisado por @JemPak el 5 de noviembre de 2026.

- Se agregó al inicio la declaración explícita de que la extensión es una
  decisión del equipo, como pide la rúbrica.
- La sincronización sin conexión no tenía un umbral medible. Se fijó en
  máximo 5 segundos después de recuperar la conexión, igual que en RNF-15
  (resuelto el 21 de noviembre de 2026).
