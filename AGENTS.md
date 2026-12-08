# Wonslimpiadas 2027

Sitio del campeonato de los Wons: portada, historia de ediciones y tabla de puntos en vivo. Sin framework ni compilación, con un servidor Node sin dependencias (Node 18+).

## Comandos

- Ejecutar en local: `ADMIN_PASSWORD=clave node server.mjs` (http://127.0.0.1:8787; `PORT` y `HOST` opcionales)
- Ejecutar en local (PowerShell): `$env:ADMIN_PASSWORD='clave'; node server.mjs`
- Probar: `node --test`

## Estructura

- `public/index.html` — portada (la ficha del campeonato), historia, equipos y tabla en vivo.
- `public/admin.html` (`/admin`) — panel para cargar y deshacer puntos. La contraseña la valida el servidor.
- `public/css/`, `public/js/`, `public/img/` — estilos, scripts y fotos.
- `server.mjs` — archivos estáticos + `GET /api/clasificacion`, `GET|POST /api/puntos`, `DELETE /api/puntos/:id` (Bearer `ADMIN_PASSWORD`).
- `data/evento.json` — fecha, lugar, pruebas, equipos y ediciones anteriores.
- `data/puntos.json` — lo escribe el servidor; no se versiona.
- `data/creditos-fotos.json` — origen y licencia de las fotos de `public/img/`.
- `test/` — pruebas del servidor.

## Convenciones

- `data/evento.json` se edita en el repo. `fecha` va en ISO (p. ej. `2027-03-20T10:00:00-03:00`); con fecha aparece la cuenta regresiva.
- El servidor lee `data/evento.json` al arrancar: reinícialo después de cambiar equipos o pruebas.
- No agregues dependencias, framework ni paso de compilación.

## Pruebas

- `node --test` debe pasar antes de dar un cambio por terminado.

## Publicación

Los pasos de QA y producción están en `AGENTS.local.md`, un archivo local que no se versiona. Léelo antes de publicar; si no existe, pregunta.

## Reglas

- Nunca subas la contraseña ni otros secretos al repositorio.
- No publiques en QA ni en producción sin que lo pidan.
- No copies datos de servidores (direcciones, usuarios, rutas) a archivos versionados: el repositorio es público.
