# Tareas de implementación

## Estado y convenciones

- Las tareas se ejecutan en el orden indicado salvo que una dependencia indique lo contrario.
- Cada tarea termina solo cuando su criterio de cierre está verificable.
- No se modifica configuración de gobierno ni se realizan pushes o merges.
- No se genera código en esta fase documental; estas tareas describen el trabajo posterior.

## T-01 — Preparar modelo y persistencia

**Dependencias:** ninguna.

- Definir la persistencia de incidencias con `title`, `description`, `priority`, estado y identificador.
- Definir la tabla `audit` con incidencia, estado anterior, estado nuevo y momento.
- Crear las tablas necesarias de forma reproducible.
- Verificar que las entradas se usan mediante parámetros SQL.

**Cierre:** las tablas existen y las consultas de acceso usan parámetros.

## T-02 — Implementar US-01

**Dependencias:** T-01.

- Implementar `POST /tickets`.
- Aplicar las reglas de `title`, `description` y `priority`.
- Crear el registro con estado inicial `open`.
- Devolver `201` con identificador y estado.
- Verificar respuestas `422` para entradas inválidas.

**Cierre:** los criterios de US-01 de `specs/spec.md` pasan.

## T-03 — Implementar US-02

**Dependencias:** T-01, T-02.

- Implementar `GET /tickets`.
- Implementar `GET /tickets/{id}`.
- Devolver lista, registro existente, `404` o `422` según corresponda.
- Verificar que la consulta no modifica datos.

**Cierre:** los criterios de US-02 de `specs/spec.md` pasan.

## T-04 — Implementar US-03

**Dependencias:** T-01, T-02.

- Implementar `PATCH /tickets/{id}/status`.
- Validar `open`, `in_progress` y `resolved`.
- Actualizar solo el estado de una incidencia existente.
- Registrar estado anterior, estado nuevo y momento en `audit`.
- Mantener el cambio de estado y la auditoría como una operación conjunta.
- Devolver `200`, `404` o `422` según corresponda.

**Cierre:** los criterios de US-03 de `specs/spec.md` pasan.

## T-05 — Revisar errores y seguridad

**Dependencias:** T-02, T-03, T-04.

- Confirmar que las entradas inválidas responden `422`.
- Confirmar que los recursos inexistentes responden `404`.
- Confirmar que los errores no exponen trazas internas.
- Confirmar que no hay secretos ni PII en datos, logs o repositorio.
- Confirmar que SQL no se construye por concatenación.

**Cierre:** las reglas comunes de `specs/spec.md` pasan.

## T-06 — Verificar operación local

**Dependencias:** T-02, T-03, T-04.

- Confirmar que la API no requiere autenticación.
- Confirmar que el puerto se mantiene privado y no se publica en internet.
- Confirmar que Swagger `/docs` muestra las tres rutas.
- Confirmar que no existe interfaz HTML adicional.

**Cierre:** la ejecución local cumple el contrato y las reglas SEC-01.

## T-07 — Crear pruebas enfocadas

**Dependencias:** T-02, T-03, T-04.

- Cubrir creación válida e inválida de US-01.
- Cubrir lista, registro existente e inexistente de US-02.
- Cubrir actualización válida, inválida e inexistente de US-03.
- Cubrir persistencia del estado y registro de auditoría.
- Cubrir que una petición inválida no modifica datos.

**Cierre:** las pruebas enfocadas fallan si cualquier criterio verificable se incumple.

## T-08 — Ejecutar validación final

**Dependencias:** T-05, T-06, T-07.

- Ejecutar las pruebas enfocadas.
- Ejecutar la suite completa del proyecto.
- Revisar Swagger `/docs` en ejecución local.
- Registrar decisiones y pruebas realizadas al terminar.

**Cierre:** todas las pruebas pasan, la documentación coincide con el comportamiento y no queda trabajo pendiente del alcance.
