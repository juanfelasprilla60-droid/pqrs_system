# Guía para el instructor — `pqrs_system`

**Repositorio:** https://github.com/juanfelasprilla60-droid/pqrs_system  
**Tema:** JWT, APIs REST y códigos de estado HTTP (dos implementaciones: Node.js y PHP).  
**Estado:** ambas versiones funcionales con las mismas rutas y contratos.

## Opción A — Node.js + Express

```bash
git clone https://github.com/juanfelasprilla60-droid/pqrs_system.git
cd pqrs_system/api-jwt-node
npm install
node server.js                 # http://localhost:3000
```

Importar `postman/JWT-Tareas-Node.postman_collection.json`. Ejecutar primero **0. Login**
(guarda `{{token}}`) y después el CRUD y las pruebas de seguridad.

## Opción B — PHP nativo

```bash
cd pqrs_system/api-jwt-php
composer install
php -S localhost:8000 index.php  # http://localhost:8000
```

Importar `postman/JWT-Tareas-PHP.postman_collection.json`. El orden es el mismo que en Node.

> Si se inicia el servidor sin `index.php` en la URL (`php -S localhost:8000`),
> cambiar la variable `baseUrl` de la colección a `http://localhost:8000/index.php`.

## Verificación rápida (Newman)

```bash
npx --yes newman run api-jwt-node/postman/JWT-Tareas-Node.postman_collection.json
npx --yes newman run api-jwt-php/postman/JWT-Tareas-PHP.postman_collection.json
```

## Credenciales y código de estado

| Usuario | Contraseña |
|---|---|
| `admin` | `123456` |

| Código | Cuándo |
|---|---|
| `200` | Login y lecturas correctas |
| `201` | Tarea creada |
| `400` | Falta `titulo` o JSON mal formado |
| `401` | Sin token, sin `Bearer`, token inválido o expirado |
| `404` | ID inexistente o ruta desconocida |
| `405` | Método no permitido en ruta conocida |

## Extras

Las carpetas `postman/` dentro de cada API conservan además las peticiones originales en
formato **Bruno** (`.request.yaml`), con los casos de seguridad documentados.

`node_modules/`, la carpeta `.vs/` de Visual Studio y los archivos temporales no se versionan.
Las claves `SECRET_KEY` de `server.js` / `index.php` son constantes didácticas del taller,
no credenciales reales.
