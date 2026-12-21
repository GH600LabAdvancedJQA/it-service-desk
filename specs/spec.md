# Especificación de la API de incidencias

## Objetivo

Crear una API local para registrar, consultar y resolver incidencias ficticias. La interfaz de uso será Swagger `/docs`; no se requiere interfaz HTML adicional.

## Alcance

La especificación cubre las historias US-01, US-02 y US-03. Cada historia se considera terminada cuando se cumplen sus criterios verificables y las reglas comunes.

## Reglas comunes

- Persistencia: SQLite.
- Consultas SQL: parametrizadas.
- Validación: toda entrada inválida responde `422`.
- Autenticación: no se requiere; la API es una demostración local.
- Exposición: el puerto debe permanecer privado y no publicarse en internet.
- Datos: no se recopila PII; las pruebas usan datos ficticios.
- Errores: respuestas sin trazas internas.
- Documentación: Swagger `/docs` debe describir las rutas y sus entradas.
- Seguridad: no se incluyen secretos ni configuración sensible en el repositorio.

## US-01 — Registrar una incidencia

### Requisito

`POST /tickets` registra una incidencia con:

- `title`: cadena de 1 a 120 caracteres y que no esté formada solo por espacios.
- `description`: cadena de 1 a 1000 caracteres.
- `priority`: uno de `low`, `medium` o `high`.

La incidencia creada inicia con estado `open`.

### Criterios verificables

- Una petición válida responde `201`.
- La respuesta contiene el identificador creado y `status` con valor `open`.
- El registro persistido conserva `title`, `description` y `priority` enviados.
- Una petición con `title` vacío, solo espacios, más de 120 caracteres o con tipo incorrecto responde `422`.
- Una petición con `description` vacía, más de 1000 caracteres o con tipo incorrecto responde `422`.
- Una petición con `priority` distinto de `low`, `medium` o `high` responde `422`.
- La petición se persiste una sola vez por cada llamada válida.

## US-02 — Consultar incidencias

### Requisito

`GET /tickets` devuelve la lista de incidencias. `GET /tickets/{id}` devuelve una incidencia concreta.

### Criterios verificables

- `GET /tickets` responde `200` y una lista.
- La lista contiene los registros persistidos con sus datos y estado actual.
- `GET /tickets/{id}` para un identificador existente responde `200` y devuelve ese registro.
- `GET /tickets/{id}` para un identificador inexistente responde `404`.
- Un identificador con formato inválido responde `422`.
- No se devuelve información de una incidencia inexistente.

## US-03 — Resolver el estado de una incidencia

### Requisito

`PATCH /tickets/{id}/status` acepta un cuerpo con `status` igual a `open`, `in_progress` o `resolved`.

La operación actualiza el estado de la incidencia y registra la transición en la tabla `audit`.

### Criterios verificables

- Una petición válida para una incidencia existente responde `200` y devuelve el registro actualizado.
- El estado devuelto coincide con el valor solicitado.
- El estado persistido coincide con el estado devuelto.
- El cambio de estado produce una fila de auditoría asociada al identificador de la incidencia.
- La fila de auditoría conserva el estado anterior, el estado nuevo y el momento de la transición.
- Una petición con `status` distinto de `open`, `in_progress` o `resolved` responde `422`.
- Una petición para una incidencia inexistente responde `404`.
- Una petición con identificador con formato inválido responde `422`.
- Una petición inválida no modifica el estado ni añade una fila de auditoría.
- Una petición válida no modifica `title`, `description` ni `priority`.

## Reglas de aceptación transversales

- Las rutas US-01, US-02 y US-03 están disponibles en Swagger `/docs`.
- Las consultas a SQLite usan parámetros; no se concatenan entradas de usuario en SQL.
- Las respuestas de error no exponen trazas, rutas internas ni secretos.
- La API no requiere autenticación y no ofrece un mecanismo de autenticación.
- La ejecución local no publica el puerto en internet.
- Los datos de prueba son ficticios y no contienen PII.
- La tabla `audit` registra cambios de estado sin almacenar datos personales.

## Fuentes

- `docs/input/brief.md`
- `docs/input/contrato-api.md`
- `docs/security-policy.md`
- `docs/project-state.md`

Estado: aprobada para el laboratorio
