# `pqrs_system` — talleres de JWT, APIs REST y códigos de estado

Repositorio con **dos implementaciones del mismo taller** ("JWT, APIs REST y Códigos de Estado"):

| Carpeta | Tecnología | Cómo arrancar | Base URL |
|---|---|---|---|
| `api-jwt-node/` | Node.js + Express + jsonwebtoken | `npm install && node server.js` | `http://localhost:3000` |
| `api-jwt-php/` | PHP nativo + firebase/php-jwt | `composer install && php -S localhost:8000 index.php` | `http://localhost:8000` |

Ambas usan `data.json` como "base de datos" de tareas y las mismas credenciales de la guía:
`admin` / `123456`.

## Documentación

- `API.md` — contrato HTTP común de ambas implementaciones (login, CRUD y errores).
- `VERIFICACION.md` — resultados de Newman (9 peticiones/11 aserciones en cada API).
- `api-jwt-node/README.md` — instalación, endpoints, estructura del JWT y códigos de estado.
- `api-jwt-php/README.md` y `GUIA-PASO-A-PASO.md` — guía detallada paso a paso.
- `GUIA-INSTRUCTOR.md` — resumen de ejecución y verificación.
- `api-jwt-node/postman/` y `api-jwt-php/postman/` — peticiones originales en formato Bruno.
- `api-jwt-node/postman/JWT-Tareas-Node.postman_collection.json` y
  `api-jwt-php/postman/JWT-Tareas-PHP.postman_collection.json` — colecciones Postman con tests.

## Endpoints

| Método | Ruta | Auth | Éxito |
|---|---|---|---|
| `POST` | `/api/login` | No | `200` + JWT |
| `GET` | `/api/tareas` | Bearer | `200` |
| `POST` | `/api/tareas` | Bearer | `201` (`titulo` obligatorio) |
| `PUT` | `/api/tareas/{id}` | Bearer | `200` |
| `DELETE` | `/api/tareas/{id}` | Bearer | `200` + ítem eliminado |

Errores: `400` (sin título / JSON mal formado), `401` (sin token, token inválido o expirado),
`404` (ID inexistente o ruta desconocida) y `405` (método no permitido).
