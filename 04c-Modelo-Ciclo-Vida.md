# Paso 4.4 — Modelo de Ciclo de Vida

_Definición formal del modelo de ciclo de vida del proyecto (p. ej.
cascada, paralelo, iterativo, incremental, etc.), a partir del mapa de
procesos generado en el Paso 3 (ver `docs/mapa-procesos.md`)._

## Modelo seleccionado

## **Modelo incremental**

VetReminder se construye en tres incrementos a lo largo de los seis meses de desarrollo. Cada incremento entrega una versión funcional, verificada y publicada del producto, y la siguiente versión se suma a la anterior sin rehacerla. Los incrementos se ejecutan uno después de otro, sin ramas simultáneas, por lo que en el mapa de procesos corresponde el workflow de flujo único.

## Orden y relación entre los procesos seleccionados

El orden de los procesos es el mismo del mapa de procesos y del workflow de flujo único:
 
1. **6.4.2 Definición de necesidades y requisitos de los interesados.** Se ejecuta **una sola vez al inicio**. Convierte el enunciado y su extensión en actores y necesidades. Solo se revisa si cambia el alcance.
2. **6.4.3 Definición de requisitos del sistema/software.** Traduce esas necesidades en requisitos funcionales y no funcionales verificables, organizados por módulo.
3. **6.4.4 Definición de la arquitectura.** Reparte las responsabilidades entre la app móvil, el portal veterinario, los servicios de Firebase y los conectores externos.
4. **6.4.5 Definición del diseño.** Detalla el modelo de datos en Firestore, las pantallas y la navegación de los módulos del incremento.
5. **6.4.7 Implementación.** Programa los módulos y sus pruebas unitarias.
6. **6.4.8 Integración.** Une los módulos nuevos con los existentes y con los servicios externos (notificaciones push, correo y, más adelante, las APIs de las clínicas).
7. **6.4.9 Verificación.** Comprueba que el incremento cumple sus requisitos, en especial las métricas de los RNF.
8. **6.4.10 Transición.** Publica la versión en las tiendas y despliega el portal veterinario.
9. **6.4.11 Validación.** Confirma con usuarios reales que el incremento resuelve sus necesidades y define los ajustes para el siguiente.

#### Qué se ejecuta una vez y qué se repite
 
- El proceso **6.4.2** se hace una vez, antes del primer incremento.
- Los procesos **6.4.3 a 6.4.11** forman un **ciclo que se repite en cada uno de los tres incrementos**.
- El diseño del incremento siguiente (**6.4.3** a **6.4.5**) comienza cuando el anterior terminó su **6.4.9 Verificación**, en paralelo con su **6.4.10 Transición** y su **6.4.11 Validación**. La integración del incremento siguiente (**6.4.8**) espera a que termine esa validación, para incorporar los ajustes y el puntaje SUS del piloto. Por eso las actividades de transición y validación de los incrementos 1 y 2 (ACT-10 y ACT-16) tienen holgura en [[06c-Cronograma-PERT-Ruta-Critica]].
- En el primer incremento el proceso **6.4.4** establece la arquitectura base. En los siguientes se **ajusta y amplía**, no se rehace.
### Distribución de los módulos por incremento
 
| Incremento | Módulos | Entrega |
|---|---|---|
| 1 | MOD-01 Cuentas y acceso, MOD-02 Perfiles de mascotas, MOD-04 Recordatorios y notificaciones | Núcleo de la aplicación para dueños: registro de la mascota y recordatorios por push y correo |
| 2 | MOD-03 Historial médico, MOD-05 Portal veterinario y clínicas, MOD-06 Consultas rápidas | Historial de salud de la mascota y comunicación entre dueños y veterinarios: interfaz separada del veterinario, avisos y consultas con síntomas |
| 3 | Integración con las APIs de las clínicas y MOD-07 (funcionalidad de la extensión) | Conexión con los sistemas de las clínicas y la funcionalidad adicional decidida por el equipo |
 

## Justificación

El modelo incremental se adapta a VetReminder por las siguientes razones:
 
1. **El alcance se divide de forma natural.** El enunciado describe funcionalidades con dependencias claras: sin cuentas y perfiles de mascotas no hay recordatorios, y los recordatorios automáticos se generan con la especie y la edad del perfil (RF-20). Cuando llegue el historial, cada vacuna o chequeo registrado con fecha de próxima dosis creará también su recordatorio. El historial médico, el portal veterinario y las consultas dependen de que ese núcleo ya exista: el veterinario consulta y alimenta el historial desde el portal, por eso los dos van juntos en el incremento 2. Esa dependencia permite ordenar los módulos en tres entregas.
2. **Entrega valor temprano.** El primer incremento ya resuelve la necesidad central del proyecto: aumentar el cumplimiento de vacunas y visitas mediante recordatorios eficaces (N-1 y N-3). No hay que esperar los seis meses para que los dueños usen la aplicación.
3. **Reduce los riesgos más importantes.** Los riesgos del proyecto (límites de las notificaciones push en Android e iOS, clínicas sin API, dependencia del SLA de Firebase) se enfrentan por partes. Las notificaciones se prueban en el incremento 1 y las integraciones con clínicas, las más inciertas, se dejan para el 3, cuando el producto base ya es estable.
4. **Permite medir y validar en cada entrega.** El enunciado fija metas medibles: respuesta ≤ 2 s, fallos < 1 %, SUS > 80 y cambios desplegados en ≤ 48 h. Con tres validaciones con usuarios reales se mide el SUS tres veces y se corrige a tiempo, en lugar de descubrir problemas de usabilidad al final.
5. **Se ajusta al tamaño y a la organización del equipo.** Con tres personas y un plazo fijo, no hay capacidad para frentes simultáneos. Un ciclo secuencial con una versión funcional al final de cada incremento hace más fácil repartir el trabajo, controlar la ruta crítica y gestionar la configuración.
6. **Tolera el cambio del alcance.** Los requisitos de los módulos posteriores se detallan al iniciar su incremento, con la retroalimentación del anterior. Esto facilita incorporar ajustes, algo importante porque la funcionalidad de la extensión es una decisión del equipo que se concreta más tarde.


```mermaid
flowchart TD
    A["6.4.2 Definición de necesidades y requisitos de los interesados<br/>(se ejecuta una sola vez)"]

    subgraph CICLO["Se repite en cada incremento (1, 2 y 3)"]
        direction TB
        B["6.4.3 Definición de requisitos del sistema/software"]
        C["6.4.4 Definición de la arquitectura"]
        D["6.4.5 Definición del diseño"]
        E["6.4.7 Implementación"]
        F["6.4.8 Integración"]
        G["6.4.9 Verificación"]
        H["6.4.10 Transición"]
        I["6.4.11 Validación"]
        B --> C --> D --> E --> F --> G --> H --> I
    end

    A --> B
    G -. "Si quedan incrementos: el diseño del siguiente arranca al terminar la verificación" .-> B
    I -. "Ajustes y puntaje SUS del piloto: entran antes de la integración del siguiente" .-> F
    I --> J{"¿Quedan incrementos?"}
    J -- "No" --> K(["VetReminder completo entregado"])
```