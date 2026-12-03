# Documentación de API — `pqrs_system`

Repositorio con **dos implementaciones del mismo taller** ("JWT, APIs REST y Códigos de
Estado"), sobre un archivo `data.json` que actúa como base de datos de tareas.

| Implementación | Tecnología | Base URL | Carpeta |
|---|---|---|---|
| Node.js | Express + `jsonwebtoken` | `http://localhost:3000` | `api-jwt-node/` |
| PHP | PHP nativo + `firebase/php-jwt` | `http://localhost:8000` | `api-jwt-php/` |

Ambas exponen el **mismo contrato** y usan las credenciales de la guía:
`admin` / `123456`.

## 1. Contrato común

- Formato: `application/json`
- Autenticación: `Authorization: Bearer <token>`
- Token: JWT **HS256** con expiración de **1 hora**
- Recurso: tareas (`id`, `titulo`, `completado`)
- Persistencia: `data.json` (se reescribe en cada alta, edición o baja)

### 1.1 Endpoints

| Método | Ruta | Auth | Éxito | Descripción |
|---|---|---|---|---|
| `POST` | `/api/login` | No | `200` | Genera el JWT |
| `GET` | `/api/tareas` | Bearer | `200` | Lista las tareas |
| `POST` | `/api/tareas` | Bearer | `201` | Crea una tarea (`titulo` obligatorio) |
| `PUT` | `/api/tareas/{id}` | Bearer | `200` | Actualiza `titulo` y/o `completado` |
| `DELETE` | `/api/tareas/{id}` | Bearer | `200` | Elimina y devuelve el ítem |

> En PHP el enrutamiento usa `strpos()` sobre `REQUEST_URI`, por lo que también
> responde en `/login` y `/tareas` (sin el prefijo `/api`). La ruta documentada es
> `/api/...` para mantener paridad con Node.

### 1.2 Formato de respuestas

**Éxito**

```json
{
  "success": true,
  "status": 201,
  "message": "Tarea creada con éxito",
  "data": { "id": 3, "titulo": "Implementar pruebas de API", "completado": false }
}
```

`GET /api/tareas` usa `mensaje` (en español) y agrega `total`:

```json
{
  "success": true,
  "status": 200,
  "mensaje": "Acceso concedido para usuario: admin",
  "total": 2,
  "data": [
    { "id": 1, "titulo": "Aprender JWT en Node.js", "completado": false },
    { "id": 2, "titulo": "Configurar Postman", "completado": true }
  ]
}
```

**Error**

```json
{
  "success": false,
  "status": 401,
  "error": "Unauthorized",
  "message": "Token inválido o expirado"
}
```

## 2. Login

```http
POST /api/login
Content-Type: application/json

{ "username": "admin", "password": "123456" }
```

**200**

```json
{
  "success": true,
  "status": 200,
  "message": "Autenticación exitosa. Token generado.",
  "token": "eyJhbGciOiJIUzI1NiIs..."
}
```

**401**

```json
{
  "success": false,
  "status": 401,
  "error": "Unauthorized",
  "message": "Credenciales inválidas. Usa username: admin / password: 123456"
}
```

### 2.1 Anatomía del token

| Implementación | Payload |
|---|---|
| Node | `{ userId: 1, username: "admin", role: "administrador", iat, exp }` |
| PHP | `{ iat, exp, data: { userId: 1, username: "admin", role: "administrador" } }` |

- Algoritmo: `HS256`.
- `exp = iat + 3600` (1 hora).
- La clave `SECRET_KEY` vive en el servidor (`server.js` / `index.php`).
- Si se altera el token, la verificación falla y se responde `401`.

## 3. CRUD de tareas

### 3.1 Listar

```http
GET /api/tareas
Authorization: Bearer <token>
```

**200** con `total` y `data`. **401** si falta la cabecera, el formato no es
`Bearer <token>` o el token es inválido/expirado.

### 3.2 Crear

```http
POST /api/tareas
Authorization: Bearer <token>
Content-Type: application/json

{ "titulo": "Implementar pruebas de API" }
```

- **201** con `{ id, titulo, completado: false }`.
- **400** `El campo "titulo" es obligatorio` si falta o está vacío (Node) /
  `El campo 'titulo' es obligatorio` (PHP).
- Node además responde `400 JSON inválido en el cuerpo de la petición` si el body no
  es JSON válido.
- El `id` se calcula como `último id + 1`.

### 3.3 Actualizar

```http
PUT /api/tareas/{id}
Authorization: Bearer <token>
Content-Type: application/json

{ "titulo": "Tarea actualizada", "completado": true }
```

- **200** con la tarea actualizada; los campos omitidos conservan su valor.
- **404** `No se encontró la tarea con ID {id}`.
- En PHP, un `PUT` sin `id` responde `400 Se requiere ID de la tarea`.

### 3.4 Eliminar

```http
DELETE /api/tareas/{id}
Authorization: Bearer <token>
```

- **200** con el ítem eliminado en `data`.
- **404** si el `id` no existe.

## 4. Códigos de estado

| Código | Situación |
|---|---|
| `200` | Login, listado, actualización o eliminación exitosa |
| `201` | Tarea creada |
| `400` | Falta `titulo`, body inválido o falta `id` en `PUT` |
| `401` | Sin cabecera, sin `Bearer`, token inválido o expirado |
| `404` | `id` inexistente o ruta desconocida |
| `405` | Método no permitido (por ejemplo `PATCH`) |
| `500` | Error inesperado (solo Node) |

## 5. Diferencias entre implementaciones

| Aspecto | Node | PHP |
|---|---|---|
| Puerto | `3000` | `8000` |
| Dependencia JWT | `jsonwebtoken` | `firebase/php-jwt` |
| Payload | `userId` en la raíz | `userId` dentro de `data` |
| JSON mal formado | `400` explícito | body vacío → `400` al crear |
| Ruta sin `/api` | No | Sí (`strpos`) |
| CORS | `cors()` | cabeceras `Access-Control-Allow-*` + `OPTIONS` |

## 6. Pruebas con Postman / Newman

| Colección | Peticiones | Aserciones |
|---|---|---|
| `api-jwt-node/postman/JWT-Tareas-Node.postman_collection.json` | 9 | 11 |
| `api-jwt-php/postman/JWT-Tareas-PHP.postman_collection.json` | 9 | 11 |

```bash
npx --yes newman run api-jwt-node/postman/JWT-Tareas-Node.postman_collection.json
npx --yes newman run api-jwt-php/postman/JWT-Tareas-PHP.postman_collection.json
```

La primera petición guarda el token en `{{token}}`; el resto lo reutiliza en
`Authorization: Bearer {{token}}`.

## 7. Notas de seguridad

- Las claves JWT de este repositorio son **didácticas** y están en el código porque el
  taller lo pide; no deben reutilizarse en producción.
- Las credenciales `admin/123456` son de demostración.
- En un sistema real, `SECRET_KEY` iría en una variable de entorno y las contraseñas
  se validarían contra hashes, no contra texto plano.
