# hslm
HSLM TV — Canal Corporativo (https://hslm.vercel.app)

Cada TV abre el enlace una sola vez. Después todo se controla editando `config.json` en GitHub.
Las TV revisan ese archivo cada minuto, así que los cambios se ven en 1 o 2 minutos (lo que tarda Vercel en publicar más la próxima consulta).

## Estructura
```
index.html      reproductor
config.json     control remoto
vercel.json     caché
videos/         los MP4 (H.264 + AAC, menos de 25 MB cada uno si se suben por la web de GitHub)
```

## config.json
| Campo     | Valores | Qué hace |
|-----------|---------|----------|
| `modo`    | `"videos"` | Reproduce la lista `videos` en orden y en bucle |
|           | `"enlace"` | Muestra `enlace` a pantalla completa dentro de esta página (las TV siguen bajo control) |
|           | `"redirigir"` | Envía la TV a `enlace` y la abandona. Para volver hay que abrir hslm.vercel.app en cada TV |
| `videos`  | lista de rutas | Orden de reproducción |
| `enlace`  | URL | Página que se muestra en modo `enlace` o `redirigir` |
| `sonido`  | `true` / `false` | Activa el audio (si el navegador de la TV lo permite) |
| `version` | número | Al subirlo, todas las TV recargan la página completa. Úsalo después de modificar `index.html` |

## Cambiar un video
Sube el nuevo con **otro nombre** (por ejemplo `video5.mp4`) y cambia la ruta en `config.json`.
Si reemplazas un archivo con el mismo nombre, algunas TV pueden seguir mostrando el anterior hasta 24 h por la caché.
