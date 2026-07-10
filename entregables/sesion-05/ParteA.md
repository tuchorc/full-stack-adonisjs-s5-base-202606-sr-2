# Contraste del resultado del ejercicio pre-s04 vs lo visto en el vivo s04

Pueden verificar el output en el archivo `output-s4.md`.

Las historias a grandes rasgos cumplen con lo definido como MVP de Flowsync. En todo caso, se podría repensar ciertas partes del MVP, pero las tareas generadas siguen la definición actual, no hay tareas inventadas ni fuera del scope.

Hay una historia poco verificable: **US-05 — Ver listado de tareas**, donde un criterio de aceptación es "Given un usuario con hasta 200 tareas, when accede al listado, then la carga toma menos de 1 segundo." La verificacion de la demora puede depender de muchos factores no relacionados al código. Y en línea con esto, para la historia: **US-11 — Exportar tareas a CSV, "**Given un usuario con hasta 200 tareas, when exporta, then la generación del archivo no degrada perceptiblemente la experiencia, en línea con el estándar de rendimiento definido para el listado." está más o menos en línea con el AC anterior, aunque es menos restrictivo y pide no degradación en lugar de un límite de tiempo específico.

No realicé una revisión exahustiva entre dependencias de tareas, el sistema es bastante acotado y la versión inicial es bastante adecuada. Lo más complejo es la sincronozación con google y todas las posibles variantes de flujo. Algunas nuevas tareas o AC aparecieron al revisar los poke holes con IA. Y se podría extender a todas las épicas el mismo análisis.

Tendría que revisar de nuevo el vivo, pero de lo que recuerdo él a modo de ejemplo para mostrar como modificar las decisiones propuestas por la IA simplificó el MVP respecto al PRD eliminando cieertas tareas. Creo que el MVP podría simplificarse un poco, pero si tomamos el requerimiento del PRD, el output generado es aceptable.

# Ajustes al backlog

Cierra la Parte A con una lista breve de **2 a 4 ajustes concretos** que harías a tu backlog si lo rehicieras hoy. Para cada ajuste:

```
Ajuste: Cambiar la restricción temporal de mas de 200 tareas por otros requerimientos técnicos
Motivo: La restricción temporal puede verse afectada por la máquina donde corre, la conexión de red, el servicio, algún downtime, etc. En cambio pediría otros parámretros para performance como límite de tamaño del payload, compresión, etc. que puedan asegurar que el flujo va a ser optimizado, pero va a demorar lo que demore dependiendo del contexto.
```

```
Ajuste: Agregar AC para la Sincronización con Google en todas las stories involucradas
Motivo: Al analizar Poke Holes, los posibles escenarios de la sincornización con Google son múltiples. Desde cambios desde el google calendar a eventos creados por FlowSync, a errores de sincronización locales al crear/editar/eliminar tareas.
```

```
Ajuste: Especificar el flujo al desconectar la cuenta de Google
Motivo: Al desconectar la cuenta, no se especifica qué hacer con las tareas ya creadas. Y si se vuelve a conectar con la misma cuenta, tampoco se verifica si las tareas ya existían.
```

