# Plan de implementación

## Objetivo

Convertir la especificación aprobable en una API local, pequeña y verificable para las historias US-01 a US-03.

## Decisiones registradas

- Usar SQLite como persistencia local.
- Usar consultas SQL parametrizadas.
- Exponer solo las rutas descritas en `specs/spec.md`.
- Mantener la API sin autenticación porque es una demostración local.
- Mantener el puerto privado y no publicarlo en internet.
- Usar datos ficticios sin PII.
- Registrar las transiciones de estado en una tabla `audit`.
- Exponer Swagger `/docs` como interfaz.
- Devolver errores `422` para entradas inválidas y `404` para recursos inexistentes.

## Secuencia de trabajo

### 1. Preparar persistencia y validación

- Definir el modelo de incidencia y el estado inicial `open`.
- Definir la tabla `audit` con asociación a la incidencia, estado anterior, estado nuevo y momento.
- Crear las tablas necesarias de forma reproducible.
- Centralizar las reglas de longitud, espacios y enumeraciones descritas en la especificación.

### 2. Implementar US-01

- Implementar `POST /tickets`.
- Validar `title`, `description` y `priority`.
- Persistir una incidencia válida con estado `open`.
- Devolver `201` con identificador y estado.

### 3. Implementar US-02

- Implementar `GET /tickets`.
- Implementar `GET /tickets/{id}`.
- Diferenciar recurso inexistente (`404`) de entrada inválida (`422`).
- Mantener el orden y contenido de la lista según los registros persistidos.

### 4. Implementar US-03

- Implementar `PATCH /tickets/{id}/status`.
- Validar el enumerado de estado.
- Actualizar el estado de una incidencia existente.
- Registrar la transición en `audit` de forma conjunta con el cambio de estado.
- Devolver el registro actualizado o `404`.

### 5. Verificar seguridad y operación local

- Revisar que no haya SQL construido por concatenación.
- Revisar que los errores no publiquen trazas internas.
- Confirmar que no se almacenan secretos ni PII.
- Confirmar que la ejecución usa un puerto privado.
- Revisar la documentación Swagger `/docs`.

### 6. Ejecutar pruebas

- Ejecutar pruebas enfocadas de US-01, US-02 y US-03.
- Ejecutar pruebas de entradas inválidas y recursos inexistentes.
- Ejecutar pruebas de persistencia y auditoría.
- Ejecutar la suite completa del proyecto cuando las pruebas enfocadas pasen.

## Dependencias

- US-02 depende de la persistencia creada para US-01.
- US-03 depende del modelo de incidencia y de la tabla `audit`.
- Las pruebas de seguridad dependen de las rutas implementadas.
- La revisión final depende de que todas las pruebas anteriores estén en verde.

## Criterios de finalización

- Todas las historias de `specs/spec.md` cumplen sus criterios verificables.
- Las reglas comunes de seguridad y operación local están satisfechas.
- Swagger `/docs` refleja las entradas y respuestas de las tres rutas.
- No quedan cambios de estado sin registro de auditoría.
- Las pruebas enfocadas y la suite completa pasan.

## Riesgos y límites

- El contrato no define formato de error; no se debe inventar un esquema nuevo.
- El contrato no fija un número de puerto; se debe preservar la ejecución local privada.
- La API no es un sistema autenticado de producción.
- No se debe ampliar el alcance con interfaz HTML ni rutas adicionales.
