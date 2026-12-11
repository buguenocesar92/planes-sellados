# Videotutorial

Un caso completo de punta a punta (33:52, 25 capítulos) y un curso por rol. Se graban con
demo-engine sobre datos de demostración: no muestran datos de vecinos reales.

## Dónde se ven

Todos bajo `https://seguridad.municipalidadgraneros.cl/demo/salida/final/`:

| Archivo | Contenido |
| --- | --- |
| `tutorial-completo.mp4` (+ `.vtt`, `.md` con el índice de capítulos) | Los 25 capítulos seguidos |
| `curso-operador.mp4` · `curso-supervisor.mp4` · `curso-patrullero.mp4` · `curso-jefatura.mp4` · `curso-administrador.mp4` · `curso-vecino.mp4` · `curso-afectado.mp4` | Un curso por rol, cada uno con su `.vtt` |

Hoy son públicos para quien tenga el enlace. Para limitarlos a la VPN, usar el mismo matcher
`remote_ip 10.8.0.0/24` que tiene el vhost de `dispositivos`.

## Cómo se sirven

Los vídeos **no** están en el repo (`/demo/salida/` está en `.gitignore`) ni dentro de la imagen
Docker. Viven en el VPS en `/var/www/html/demo/salida/` y los sirve el Caddy del host
(`caddy.service`, `/etc/caddy/Caddyfile`), con este bloque dentro del vhost de seguridad, antes
del `reverse_proxy` a la app:

```caddy
@videotutorial path /demo/salida/*
handle @videotutorial {
    root * /var/www/html
    header Cache-Control "public, max-age=2592000"
    file_server
}
```

`/etc/caddy/Caddyfile` es el proxy de **todos** los sistemas del VPS, no solo de este. Antes de
tocarlo: leerlo entero, editar solo el bloque de seguridad, `caddy validate --config
/etc/caddy/Caddyfile` y `systemctl reload caddy`. Nunca `caddy run` a mano ni `pkill caddy`. El
`docker/Caddyfile` de este repo es el de FrankenPHP dentro del contenedor: no sirve los vídeos.

## Regrabar y publicar

1. Grabar un capítulo (de día, entre 09:00 y 19:00: la hora en pantalla tiene que cuadrar con
   la voz), fuera del sandbox:

   ```bash
   tools/demo/grabar.sh c04-denuncia
   ```

   Los capítulos y los cursos se declaran en `demo/guiones/curso.mjs`.
2. Volver a montar el completo y los cursos con los capítulos ya grabados, sin regrabar:

   ```bash
   node tools/demo/montar-curso.mjs            # completo + los 7 cursos
   node tools/demo/montar-curso.mjs completo   # solo el completo
   ```

3. Publicar en el VPS:

   ```bash
   rsync -a --chmod=D755,F644 demo/salida/final/ graneros:/var/www/html/demo/salida/final/
   ```

4. Comprobar:

   ```bash
   curl -sI https://seguridad.municipalidadgraneros.cl/demo/salida/final/tutorial-completo.mp4 | head -1
   ```

   Cloudflare cachea los `.mp4` por un mes. Si se reemplaza un archivo con el mismo nombre, hay
   que purgar esa URL en el panel de Cloudflare (o publicarlo con otro nombre).
