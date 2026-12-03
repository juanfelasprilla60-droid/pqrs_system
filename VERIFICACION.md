# Verificación — `pqrs_system`

Fecha de la verificación: **2026-12-02**.
Entorno: Windows 11, Node.js 18+ y PHP 8.2 (`C:\xampp\php\php.exe`).

## 1. Ejecución

**Node**

```powershell
cd api-jwt-node
npm install
node server.js
# http://localhost:3000
```

**PHP**

```powershell
cd api-jwt-php
C:\xampp\php\php.exe C:\xampp\composer.phar install
C:\xampp\php\php.exe -S localhost:8000 index.php
# http://localhost:8000
```

## 2. Pruebas funcionales con Newman

| Implementación | Peticiones | Aserciones | Fallos |
|---|---:|---:|---:|
| Node (`JWT-Tareas-Node`) | **9** | **11** | **0** |
| PHP (`JWT-Tareas-PHP`) | **9** | **11** | **0** |

```powershell
npx --yes newman run api-jwt-node/postman/JWT-Tareas-Node.postman_collection.json
npx --yes newman run api-jwt-php/postman/JWT-Tareas-PHP.postman_collection.json
```

Cada colección verifica login, listado, creación, actualización, eliminación y los
casos de seguridad (`401`).

## 3. Casos verificados en ambas implementaciones

| Caso | Node | PHP |
|---|---|---|
| Login con `admin` / `123456` | `200` + JWT | `200` + JWT |
| Login con password incorrecto | `401` | `401` |
| `GET /api/tareas` sin token | `401` | `401` |
| Token alterado | `401` | `401` |
| `GET /api/tareas` | `200` + `total` | `200` + `total` |
| `POST` sin `titulo` | `400` | `400` |
| `POST` válido | `201` | `201` |
| `PUT /api/tareas/1` | `200` | `200` |
| `PUT /api/tareas/999` | `404` | `404` |
| `DELETE /api/tareas/{id}` | `200` | `200` |
| `DELETE` repetido | `404` | `404` |
| `PATCH /api/tareas/{id}` | `405` | `405` |
| Ruta desconocida | `404` | `404` |
| JSON mal formado | `400` | body vacío → `400` al crear |
| `OPTIONS` (CORS) | — | `200` |
| `data.json` restaurado | ✅ | ✅ |

## 4. Sintaxis

| Archivo | Comando | Resultado |
|---|---|---|
| `api-jwt-node/server.js` | `node --check` | OK |
| `api-jwt-php/index.php` | `php -l` | OK |

**Total: 1 archivo JS + 1 archivo PHP, 0 errores** (sin contar `node_modules` ni
`vendor`).

```powershell
node --check api-jwt-node/server.js
& 'C:\xampp\php\php.exe' -l api-jwt-php/index.php
```

## 5. Persistencia

- `data.json` inicia con 2 tareas semilla.
- Cada `POST`, `PUT` y `DELETE` reescribe el archivo con formato legible
  (`JSON.stringify(..., null, 2)` en Node; `JSON_PRETTY_PRINT` en PHP).
- Al terminar las pruebas, el archivo se restauró a su estado inicial.

## 6. Búsqueda de secretos

- Las claves `SECRET_KEY` de `server.js` e `index.php` son **valores didácticos del
  taller**, no credenciales reales.
- Las credenciales `admin/123456` son de demostración.
- No hay tokens, contraseñas de producción ni claves privadas en el repositorio.
- `node_modules/` y `vendor/` no se versionan (ver `.gitignore`).

## 7. Checklist de la rúbrica

| Criterio | Estado | Evidencia |
|---|---|---|
| Repositorio público | ✅ | `https://github.com/juanfelasprilla60-droid/pqrs_system` |
| Documentación de API | ✅ | `API.md` + README de cada variante + Postman |
| Commits del proceso | ✅ | Historial en `main` (implementación, corrección y documentación) |
| Creación ≥ 1 mes antes de la entrega | ✅ | Creado el `2026-11-27`; entrega `2026-12-27` o después |
