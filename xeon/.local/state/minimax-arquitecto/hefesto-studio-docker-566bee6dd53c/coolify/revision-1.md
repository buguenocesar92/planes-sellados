Ya terminé de revisar el diff, el script, el compose y el README contra el plan. Abajo va el veredicto.

1. **`scripts/coolify-check.sh:114-121`**: el chequeo de binds no cumple el punto 1 del contrato («binds fuera del repo, ni `docker.sock`»).
   - **Qué está mal:** solo marca `/var/run/docker.sock`, `/proc*`, `/sys*` y `/dev/*`. Un bind como `/etc:/etc`, `/:/host`, `/home/...` o `/run/docker.sock` pasa como OK. Además lee `.source` de todos los volúmenes, también de los volúmenes con nombre, y recorre `$mounts` separando por espacios.
   - **Corrección:** usar `jq -r '.volumes // [] | .[] | select(.type=="bind") | .source'`, leer el resultado con `while IFS= read -r m` y fallar con `"$svc: bind fuera del repo: $m"` en todo `m` que no sea `"$project_dir"` ni empiece por `"$project_dir"/`. Si `m` contiene `docker.sock`, fallar siempre.

2. **`scripts/coolify-check.sh:53-60`**: no cumple el paso 2 de la Tarea 1 (`--project-directory <base_dir> -f <compose>`).
   - **Qué está mal:** el script copia solo `compose.yaml` y `Dockerfile` a un directorio temporal y renderiza ahí. Las rutas relativas (binds `./...`, `env_file`, `build`) se resuelven contra el temporal y no contra el repo, así que el chequeo de binds no puede distinguir «dentro» de «fuera» del repo.
   - **Corrección:** renderizar con `docker compose --project-directory "$repo_root" -f "$compose_path" --env-file "$tmp_env" config --format json`. El `--env-file` explícito evita leer el `.env` real. Hay que quitar los `cp` y el `> "$tmp/.env"`, y usar `project_dir="$repo_root"` en el ítem 1.

3. **`.superpowers/minimax/coolify/verificacion.txt:2-10`**: la salida roja de la Tarea 1 no la produjo el script commiteado.
   - **Qué está mal:** los mensajes registrados («nombre de proyecto fijo: hefesto», «red default tiene name fijo: hefesto_default», «volumen ... tiene name fijo») no existen en `scripts/coolify-check.sh`. El script final escribe `el compose declara name: raíz fijo` y `volumes.<k>.name = ...`, y no revisa redes del render. O sea, el script se reescribió después de la corrida roja, y nunca se demostró que la versión final falla con el compose original. La línea 1 (`exit=0`) aparece antes de cualquier corrida y no corresponde a nada.
   - **Corrección:** aceptar un argumento opcional `"${1:-$repo_root/compose.yaml}"` como ruta del compose. Correr la versión final contra `git show aa16c39:compose.yaml > "$(mktemp)"`, sin stash ni reset, y anexar esa salida roja a verificacion.txt. Debe mostrar al menos `caddy` exponiendo puertos y `name:` raíz fijo. Borrar la línea 1 suelta.

4. **`.superpowers/minimax/coolify/verificacion.txt:18-20`**: el `git diff main --stat` registrado no coincide con lo commiteado.
   - **Qué está mal:** muestra 2 archivos (README, compose). El commit `b9a432c` y el diff incluyen además `scripts/coolify-check.sh` (154 líneas). La verificación se corrió con el script sin trackear, así que no refleja el estado final.
   - **Corrección:** después de corregir y commitear, volver a correr la Tarea 3 completa y anexar la salida. Debe listar README.md, compose.yaml y scripts/coolify-check.sh, con `exit=0`.

5. **`README.md:54-56`** (último párrafo de «Despliegue en Coolify (MVP Hefesto)»): afirma algo falso.
   - **Qué está mal:** dice que el flujo local «con Caddy incluido» sigue disponible con el `.env` y `portable/README.md`. Pero el servicio `caddy`, sus volúmenes y todo `ports:` se quitaron de `compose.yaml`, así que `http://localhost:8080` (`portable/README.md:29,32`) y `SITE_ADDRESS`/`HTTP_PORT`/`HTTPS_PORT` (`portable/README.md:36`) ya no funcionan.
   - **Corrección:** reemplazar el párrafo por uno exacto: «Este compose ya no incluye Caddy ni publica puertos; para uso local sin Coolify agrega un override propio que publique `app` (p. ej. `ports: ["8080:3000"]`). Las variables `SITE_ADDRESS`, `HTTP_PORT` y `HTTPS_PORT` de `portable/README.md` ya no aplican.» Ajustar también `portable/README.md:36-38` en la misma línea.

Sin hallazgos en el resto:
- **`compose.yaml`:** sin `name:` raíz, sin caddy, sin `ports`, variables explícitas en lugar de `env_file`. Cubre todas las variables que leen `server.mjs`, `db.mjs` y `core.mjs`, y conserva el healthcheck.
- **Mensaje de commit:** en español y sin menciones prohibidas.
- **Secretos:** ninguno en el código.

VEREDICTO: CAMBIOS
