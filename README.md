# Wonslimpiadas 2027

## Qué es

El sitio de las Wonslimpiadas, el campeonato de videojuegos de los Wons. Reúne la ficha de la próxima edición, la historia desde 2024 (juegos, formatos, campeones, resultados y equipos) y una tabla de puntos en vivo.

## Cómo funciona

- **Portada.** Muestra el juego, la fecha, el lugar y los organizadores de la próxima edición. Cuando hay fecha, aparece una cuenta regresiva.
- **Historia.** Cada edición anterior con su formato, campeón y, si los hay, subcampeón, resultados y equipos.
- **Tabla en vivo.** Ordena a los equipos por puntos y se actualiza sola cada 15 segundos. Se abre cuando existan los equipos de la edición.
- **Panel de puntos** (`/admin`). Con contraseña, permite cargar puntos por equipo y prueba, y deshacer cargas recientes.

Por dentro son páginas estáticas, sin framework ni compilación, y un servidor Node sin dependencias que las entrega y guarda los puntos. La información del campeonato está en `data/evento.json` y los puntos en `data/puntos.json`, que el servidor crea y no se versiona.

## Probarlo en tu computador

Necesitas Node 18 o superior. Define `ADMIN_PASSWORD` con la contraseña que quieras para el panel; sin ella el panel queda bloqueado.

```bash
ADMIN_PASSWORD=clave node server.mjs
```

En PowerShell:

```powershell
$env:ADMIN_PASSWORD='clave'; node server.mjs
```

Las pruebas se corren con `node --test`.
