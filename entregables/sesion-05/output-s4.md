```
# Console output (prepend final output)

He revisado el PRD completo. Voy a generar las user stories agrupadas por épica y guardar el resultado en `entregables/sesion-04/output.md`, ya que es el output que corresponde a la Parte 2 del ejercicio.

He generado el backlog completo a partir del PRD y lo guardé en `entregables/sesion-04/output.md` (Parte 2 del ejercicio). Resumen de lo que contiene:

**5 épicas, 15 user stories**, todas en formato `Como [rol], quiero [acción], para [beneficio]`, cada una con 3-5 criterios de aceptación en Given/When/Then:

1. **Autenticación y gestión de cuenta** (3 stories) — registro, login, logout.
2. **Gestión de tareas (CRUD)** (5 stories) — crear, listar, editar, borrar, cambiar estado.
3. **Organización y filtrado** (2 stories) — filtrar por estado, orden por relevancia del día.
4. **Exportación** (1 story) — exportar a CSV.
5. **Sincronización con Google Calendar** (4 stories) — conectar, creación de eventos, actualización/eliminación de eventos, desconectar.

Respeté los non-goals: nada de equipos/compartición, otros calendarios, notificaciones push/email, etiquetas/subtareas o recordatorios configurables (todo explícitamente fuera del MVP en el PRD). Tampoco incluí estimaciones ni decisiones de arquitectura/tecnología.

Cada vez que inferí algo que **no estaba literal en el PRD** (p. ej. criterio exacto de ordenación, comportamiento del CSV sin tareas, cálculo de zona horaria, qué pasa con eventos ya publicados al desconectar, etc.) lo marqué con **(asumido)** en la propia AC, y al final del documento dejé un listado consolidado de los 15 supuestos para que sea fácil de revisar en la sesión en vivo.

Esto te deja listo para avanzar a la Parte 3 del ejercicio (poke-holes): elegir una de estas stories —probablemente **US-13** o **US-14** de sincronización, que son las que tienen más AC y supuestos— y pedirle a la IA que la critique explícitamente.

---



# Backlog inicial — FlowSync MVP

> Generado a partir de `docs/PRD.md`. Solo incluye funcionalidades del MVP (sección 3 y sus notas). No se estiman tiempos ni se proponen decisiones de arquitectura/tecnología. Todo lo marcado **(asumido)** es una inferencia no literal del PRD y requiere validación humana antes de implementarse.

---



## Épica 1 — Autenticación y gestión de cuenta



### US-01 — Registro de cuenta

Como visitante, quiero crear una cuenta con email y contraseña, para poder empezar a usar FlowSync.

**Criterios de aceptación**

- Given un email no registrado y una contraseña de al menos 8 caracteres, when el visitante envía el formulario de registro, then el sistema crea la cuenta, la autentica y la deja lista para usar.
- Given un email que ya está registrado, when el visitante intenta registrarse con ese email, then el sistema muestra un mensaje indicando que el email ya existe y ofrece una acción para ir a inicio de sesión.
- Given una contraseña de menos de 8 caracteres, when el visitante envía el formulario, then el sistema rechaza el registro y muestra un error de validación comprensible (no un error técnico).
- Given un registro exitoso, when el usuario es redirigido, then llega a una pantalla de bienvenida que explica en una frase qué hace FlowSync y lo invita a crear su primera tarea.
- **(asumido)** Given un email con formato inválido (sin `@`, dominio incompleto, etc.), when el visitante envía el formulario, then el sistema muestra un error de formato antes de intentar crear la cuenta.



### US-02 — Inicio de sesión

Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas.

**Criterios de aceptación**

- Given credenciales válidas, when el usuario envía el formulario de login, then el sistema lo autentica y lo lleva al listado de tareas.
- Given un email no registrado o una contraseña incorrecta, when el usuario intenta iniciar sesión, then el sistema muestra un error de credenciales inválidas sin indicar cuál de los dos campos falló **(asumido, por seguridad; el PRD no lo especifica)**.
- Given una sesión iniciada mediante token de acceso, when el usuario recarga la página o vuelve más tarde dentro del período de validez del token, then permanece autenticado sin volver a ingresar credenciales.
- **(asumido)** Given un token de acceso expirado o inválido, when el usuario intenta realizar una acción que requiere autenticación, then el sistema lo redirige a la pantalla de login.



### US-03 — Cierre de sesión

Como usuario autenticado, quiero cerrar sesión, para proteger el acceso a mis datos si comparto el dispositivo.

**Criterios de aceptación**

- Given un usuario autenticado, when hace clic en "cerrar sesión", then el sistema invalida el token de acceso y lo redirige a la pantalla de login.
- Given una sesión ya cerrada, when el usuario intenta acceder directamente a una URL protegida (p. ej. el listado de tareas), then el sistema lo redirige al login en vez de mostrar el contenido.
- **(asumido)** Given una sesión cerrada, when el usuario navega hacia atrás con el botón del navegador, then no se muestra contenido protegido previamente cacheado.

---



## Épica 2 — Gestión de tareas (CRUD)



### US-04 — Crear tarea

Como usuario, quiero crear una tarea indicando al menos un título, para registrar un pendiente.

**Criterios de aceptación**

- Given un título no vacío, when el usuario guarda la tarea sin completar descripción ni fecha límite, then la tarea se crea correctamente con esos dos campos vacíos.
- Given un título vacío, when el usuario intenta guardar la tarea, then el sistema muestra un error de validación indicando que el título es obligatorio y no crea la tarea.
- Given título, descripción y fecha límite completados, when el usuario guarda la tarea, then los tres valores quedan almacenados y visibles en la tarea creada.
- Given una tarea recién creada, when se consulta su estado, then el estado es `pending`.



### US-05 — Ver listado de tareas

Como usuario, quiero ver el listado de mis tareas, para saber qué tengo pendiente.

**Criterios de aceptación**

- Given un usuario con tareas existentes, when accede al listado, then ve todas sus tareas con al menos título, estado y fecha límite (si la tiene).
- Given un usuario sin ninguna tarea (cuenta nueva o todas archivadas), when accede al listado, then ve un estado vacío con una invitación a crear su primera tarea.
- Given tareas pertenecientes a otro usuario, when el usuario consulta su propio listado, then no ve en ningún caso tareas que no le pertenecen.
- Given un usuario con hasta 200 tareas, when accede al listado, then la carga toma menos de 1 segundo.



### US-06 — Editar tarea

Como usuario, quiero editar cualquier campo de una tarea existente, para mantenerla actualizada.

**Criterios de aceptación**

- Given una tarea existente, when el usuario modifica título, descripción o fecha límite y guarda, then los cambios quedan reflejados de inmediato en el listado.
- Given una tarea existente, when el usuario intenta guardar dejando el título vacío, then el sistema rechaza el cambio y muestra un error de validación.
- Given una tarea con fecha límite y sincronizada con Google Calendar, when el usuario cambia la fecha límite, then el evento correspondiente en Google Calendar se actualiza (dependencia con la Épica 5).
- **(asumido)** Given una tarea que pertenece a otro usuario, when se intenta editar accediendo directamente por URL o API, then el sistema rechaza la operación.



### US-07 — Borrar tarea

Como usuario, quiero borrar una tarea, para eliminar pendientes que ya no son relevantes.

**Criterios de aceptación**

- Given una tarea existente, when el usuario confirma su borrado, then la tarea deja de aparecer en el listado de forma permanente.
- **(asumido)** Given una acción de borrado iniciada, when el usuario la dispara, then el sistema solicita una confirmación antes de eliminar definitivamente, dado que el MVP no contempla papelera ni deshacer.
- Given una tarea sincronizada con Google Calendar, when el usuario la borra en FlowSync, then el evento correspondiente en Google Calendar se elimina.
- Given una tarea que pertenece a otro usuario, when se intenta borrar accediendo directamente por URL o API, then el sistema rechaza la operación.



### US-08 — Cambiar estado de una tarea

Como usuario, quiero cambiar el estado de una tarea, para reflejar su progreso (pendiente, completada o archivada).

**Criterios de aceptación**

- Given una tarea en estado `pending`, when el usuario la marca como `completed`, then el cambio se refleja inmediatamente en el listado.
- Given una tarea con fecha límite sincronizada, when el usuario la marca como `completed`, then el evento correspondiente en Google Calendar se elimina o se marca según corresponda.
- Given una tarea en cualquier estado, when el usuario la archiva (`archived`), then deja de aparecer en las vistas de tareas activas por defecto.
- **(asumido)** Given una tarea en cualquier estado, when el usuario intenta cambiarla a cualquier otro de los tres estados, then el sistema permite la transición sin restricciones, ya que el PRD no define una máquina de estados restrictiva.

---



## Épica 3 — Organización y filtrado



### US-09 — Filtrar tareas por estado

Como usuario, quiero filtrar mis tareas por estado, para enfocarme en las que me interesan en cada momento.

**Criterios de aceptación**

- Given tareas en distintos estados, when el usuario selecciona el filtro "pendientes", then solo se muestran tareas en estado `pending`.
- Given tareas en distintos estados, when el usuario selecciona el filtro "completadas", then solo se muestran tareas en estado `completed`.
- **(asumido)** Given tareas en distintos estados, when el usuario selecciona una opción de "ver todas" o retira el filtro, then se muestran tareas de todos los estados, ya que el PRD no aclara explícitamente si existe esta vista combinada.
- Given un filtro aplicado, when no existen tareas que cumplan ese criterio, then se muestra un estado vacío específico para ese filtro.



### US-10 — Orden por relevancia del día

Como usuario, quiero que mi listado priorice las tareas más relevantes para hoy, para saber qué hacer primero sin esfuerzo adicional.

**Criterios de aceptación**

- **(asumido)** Given tareas con distintas fechas límite, when el usuario abre el listado sin aplicar un filtro u orden manual, then las tareas con fecha límite más próxima (incluidas las vencidas) aparecen primero — el PRD deja el criterio exacto de ordenación a decisión del equipo en refinamiento.
- **(asumido)** Given tareas sin fecha límite mezcladas con tareas con fecha, when se muestra el orden por defecto, then las tareas sin fecha aparecen después de las que sí tienen una fecha próxima.
- **(asumido)** Given tareas en estado `completed` o `archived`, when se aplica el orden por defecto sin filtro activo, then no compiten por las primeras posiciones con las tareas `pending` activas.

---



## Épica 4 — Exportación



### US-11 — Exportar tareas a CSV

Como usuario, quiero exportar mis tareas a un archivo CSV, para conservar o reutilizar mis datos fuera de FlowSync.

**Criterios de aceptación**

- Given un usuario con tareas existentes, when solicita la exportación, then se genera un archivo CSV descargable que incluye, como mínimo, título, descripción, estado y fecha límite de cada tarea.
- Given una tarea sin descripción o sin fecha límite, when se incluye en la exportación, then el campo correspondiente aparece vacío en el CSV sin romper el formato del archivo.
- **(asumido)** Given un usuario sin ninguna tarea, when solicita la exportación, then el sistema genera un CSV válido solo con encabezados (comportamiento no especificado en el PRD).
- Given un usuario con hasta 200 tareas, when exporta, then la generación del archivo no degrada perceptiblemente la experiencia, en línea con el estándar de rendimiento definido para el listado.

---



## Épica 5 — Sincronización con Google Calendar



### US-12 — Conectar cuenta de Google

Como usuario, quiero conectar mi cuenta de Google a FlowSync, para habilitar la sincronización de mis tareas con mi calendario.

**Criterios de aceptación**

- Given un usuario autenticado sin conexión previa, when inicia el flujo "conectar Google" y autoriza el consentimiento OAuth, then FlowSync queda con acceso autorizado y lo refleja como "conectado".
- Given un usuario que cancela o rechaza el consentimiento OAuth, when regresa a FlowSync, then el sistema indica que la conexión no se completó y no queda ninguna conexión parcial activa.
- Given un usuario con conexión ya establecida, when consulta su configuración, then puede ver que su cuenta de Google está conectada.
- **(asumido)** Given los tokens de acceso de Google obtenidos, when se almacenan en el sistema, then se guardan de forma segura y no son accesibles por otros usuarios, conforme al requisito de privacidad del PRD.



### US-13 — Creación automática de eventos desde tareas

Como usuario con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en mi Google Calendar, para dejar de mirar dos herramientas distintas.

**Criterios de aceptación**

- Given una tarea con fecha límite creada estando la cuenta de Google conectada, when se guarda la tarea, then se crea un evento correspondiente en el Google Calendar del usuario.
- Given una tarea sin fecha límite, when se crea o edita, then no se genera ningún evento en Google Calendar.
- **(asumido)** Given una tarea con fecha límite, when se crea el evento correspondiente, then la hora del evento se calcula de forma consistente respecto a la zona horaria del usuario — el PRD señala este punto como riesgo pendiente de definir con detalle.
- **(asumido)** Given un usuario que conecta su cuenta de Google teniendo tareas previas con fecha límite, when se completa la conexión, then esas tareas existentes se sincronizan retroactivamente como eventos, ya que el PRD no aclara explícitamente este comportamiento.



### US-14 — Actualización y eliminación de eventos sincronizados

Como usuario, quiero que los cambios de fecha, el completado o el borrado de una tarea se reflejen en su evento de Google Calendar, para no tener que actualizar el calendario a mano.

**Criterios de aceptación**

- Given una tarea sincronizada, when el usuario cambia su fecha límite en FlowSync, then el evento correspondiente en Google Calendar se actualiza a la nueva fecha.
- Given una tarea sincronizada, when el usuario la marca como completada, then el evento correspondiente se elimina o se marca según corresponda en Google Calendar.
- Given una tarea sincronizada, when el usuario la borra en FlowSync, then el evento correspondiente se elimina de Google Calendar.
- Given una llamada a la API de Google que falla o no está disponible durante una sincronización, when ocurre el error, then la tarea permanece guardada en FlowSync y la sincronización se reintenta más tarde.
- **(asumido)** Given reintentos de sincronización que siguen fallando, when se supera un umbral razonable de reintentos, then el usuario recibe alguna señal visible de que esa tarea tiene la sincronización pendiente o fallida — el PRD pide un manejo "razonable" de errores sin definir la UX exacta.



### US-15 — Desconectar cuenta de Google

Como usuario, quiero desconectar mi cuenta de Google en cualquier momento, para dejar de compartir mi calendario con FlowSync cuando lo desee.

**Criterios de aceptación**

- Given una cuenta de Google conectada, when el usuario la desconecta desde su configuración, then FlowSync deja de sincronizar nuevas tareas o cambios con Google Calendar.
- Given una desconexión realizada, when se completa, then las tareas ya existentes en FlowSync no se borran ni se modifican.
- **(asumido)** Given una desconexión realizada, when se completa, then los eventos ya creados previamente en Google Calendar no se eliminan automáticamente, ya que el PRD no especifica qué ocurre con eventos ya publicados al desconectar.
- Given una cuenta desconectada, when el usuario decide volver a conectar Google, then puede iniciar el flujo de autorización OAuth nuevamente desde cero.

---



## Resumen de supuestos marcados como "(asumido)"

1. Validación de formato de email en el registro.
2. Mensaje de error genérico (sin distinguir campo) en login fallido.
3. Redirección a login ante token expirado.
4. Navegación hacia atrás del navegador tras logout.
5. Restricción de edición/borrado de tareas ajenas vía manipulación directa de URL/API.
6. Confirmación previa antes de borrar una tarea.
7. Permisividad total de transiciones entre estados de tarea.
8. Existencia de una vista "todas" en el filtro por estado.
9. Criterio exacto de ordenación por "relevancia para hoy".
10. Comportamiento del CSV para un usuario sin tareas.
11. Almacenamiento seguro de tokens de Google (aunque está en los NFR, se asume el detalle de implementación a nivel de historia).
12. Regla de cálculo de zona horaria/hora del evento generado.
13. Sincronización retroactiva de tareas existentes al conectar Google por primera vez.
14. Señal visible al usuario ante fallos repetidos de sincronización.
15. Destino de los eventos ya publicados en Google Calendar tras una desconexión.

Todos estos puntos requieren validación con el Product Owner / equipo antes de pasar a implementación.
```

