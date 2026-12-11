# Plan B: `ordenia-docker-coolify-supabase` listo para Coolify (rama `coolify`)

Repo: `/home/cesar/Dev/ordenia-docker-coolify-supabase`, rama `coolify` (ya creada desde `main`; no cambiar de rama). Lo despliega Coolify desde
`https://github.com/buguenocesar92/ordenia-docker-coolify-supabase`, rama `coolify`, con build pack Docker Compose, detrás de Traefik, que pone TLS y dominio.

## Diagnóstico (inventario del arquitecto, archivo:línea)

### App `ordenia`
- base_dir `/`, compose `docker-compose.yml (docker-compose.coolify-whatsapp.yml al activar WhatsApp)`, servicio web `web`, puerto 3000, extras con dominio: `whatsapp:8789->whatsapp-ordenia (solo con docker-compose.coolify-whatsapp.yml)`
- bd: **supabase-pg**, grupo media, alta privada no, SMTP obligatorio
- Variables obligatorias: APP_URL,SUPABASE_URL,SUPABASE_PUBLISHABLE_KEY,DATABASE_URL,N8N_INGEST_TOKEN (+META_APP_SECRET,META_VERIFY_TOKEN,META_ACCESS_TOKEN,WHATSAPP_PHONE_NUMBER_ID con whatsapp)
- Cambios detectados:
  - migrate one-shot restart no (docker-compose.yml:2-8) y web/migrate con build: . duplicado
  - DATABASE_SSL=true usa rejectUnauthorized:true (scripts/migrate.mjs:3) -> con Supabase self-hosted interno sin cert válido poner DATABASE_SSL=false
  - migración supabase/migrations/001_ordenia.sql:2 hace REVOKE ... FROM anon, authenticated (requiere roles Supabase)
  - usa SUPABASE_URL+SUPABASE_PUBLISHABLE_KEY para Supabase Auth (Site URL y Redirect URLs /auth/confirm deben apuntar a APP_URL
  - SMTP en Supabase Auth)
  - registro público abierto (app/login/actions.ts:5)

## Contrato común: lo que debe cumplir el compose que use Coolify (compose_file de cada app)

1. **Nada que salte Traefik ni dé poder sobre el host.** En los servicios sin `profiles` no puede haber:
   - `ports:`
   - `container_name`
   - `privileged`, `cap_add`, `devices`
   - `network_mode: host`, `pid`/`ipc: host`
   - `security_opt` con `unconfined`
   - binds fuera del repo, ni `docker.sock`

   Si el kit trae su propio Caddy o nginx publicando 80/443, se quitan esos `ports`: el servicio sigue como gateway
   interno y Coolify enruta el dominio a él.
2. **Nombres estables sin forzar.** No usar `name:` fijo a nivel raíz ni redes con `name:` fijo; Coolify pone el nombre
   de proyecto. Los volúmenes sin `name:` fijo; si el kit usa `${VOLUME_PREFIX}`, dejarlo con un valor por defecto.
3. **Postgres del Supabase compartido** (solo apps `bd: supabase-pg`). Cada app tiene **su propia base**
   (`mvp_<slug>`) en el mismo Postgres y se conecta por la red interna de Docker:
   - **Nombre de base parametrizable:** `DB_NAME` (o la variable que el kit ya use), por defecto `postgres` para no
     romper el uso original. Va en el DSN, la URL o la config en lugar del `postgres` fijo.
   - **`sslmode` parametrizable:** `DB_SSLMODE`, por defecto `verify-full` para no romper el uso original. Si es
     distinto de `verify-full`, la CA (`certs/ca.crt`) **no es obligatoria**: los scripts `ops/*` no deben abortar por
     su ausencia y el DSN no debe exigir `sslrootcert`.
   - **Chequeos de host:** los que exigen `*.supabase.co` aceptan además el host interno cuando `DB_SSLMODE=disable`
     (por ejemplo, aceptar cualquier host con `DB_ALLOW_INTERNAL_HOST=true`).
   - **Usuario parametrizable:** si el kit fija el usuario del rol en el compose, parametrizarlo con su valor actual
     como defecto.
   - **Preflights que exigen proyecto dedicado y Data API apagada:** se mantienen. Su base es dedicada y no tiene
     PostgREST; el despliegue pone esas variables en `true`.
4. **Supabase por REST** (apps `bd: supabase-rest`): el `compose.supabase.yaml` sin `ports`. Debe aceptar una
   `SUPABASE_URL` interna `http://supabase-kong:8000` (revisar la lista de hosts permitidos de `portable/storage.mjs`).
   Si la tabla tiene nombre genérico (`hefesto_workshops`/`hefesto_sessions`), renombrarla a
   `hefesto_<producto>_states`/`hefesto_<producto>_sessions` en la migración **y** en el código.
5. **Correo opcional:** no hay proveedor SMTP. Si el arranque aborta cuando `SMTP_READY` no es `true`, el kit tiene que
   poder arrancar con `SMTP_READY=false`, con el correo desactivado (`null://` o equivalente). No inventar un SMTP.
6. **Healthcheck:** si el servicio web no tiene, agregarle uno que no dependa de credenciales. Si la imagen no trae shell
   (scratch), omitirlo y anotarlo.
7. **No romper el uso original:** los defaults dejan el comportamiento anterior. Los `compose.bootstrap.yaml` y los
   servicios con `profiles` se pueden dejar como están.
8. **README:** agregar una sección corta «Despliegue en Coolify (MVP Hefesto)» con las variables nuevas.

## Tarea 1 — test de aceptación primero

Crear `scripts/coolify-check.sh` (bash, `set -euo pipefail`):
1. Para cada compose del contrato de este repo: genera un `.env` temporal con un valor ficticio no secreto (`x123…`) por
   cada `${VAR}` que aparezca en el compose. Las de host o URL van con `https://ejemplo.invalid`. Para `supabase-pg`
   además `DB_SSLMODE=disable` y `DB_NAME=mvp_prueba`.
2. Corre `docker compose --project-directory <base_dir> -f <compose> --env-file <tmp> config --format json`. Debe
   renderizar sin error.
3. Con `jq` comprueba los puntos 1 y 2 del contrato en los servicios sin `profiles`, y falla con `servicio: motivo`.
4. Para `supabase-pg` comprueba que en el render aparezcan `mvp_prueba` y `disable` (en el DSN o en las variables del
   servicio web).

Correrlo **antes** de cambiar nada y guardar la salida roja:
`bash scripts/coolify-check.sh 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt`.

## Tarea 2 — aplicar los cambios del diagnóstico y del contrato

Mínimo indispensable: tocar solo lo necesario para cumplir el contrato. Si un punto del diagnóstico es solo operativo
(por ejemplo, «crear usuarios por CLI»), se documenta en el README; no se programa.

## Tarea 3 — verificación final

```
bash scripts/coolify-check.sh 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt; echo "exit=$?" | tee -a .superpowers/minimax/coolify/verificacion.txt
git diff main --stat 2>&1 | tee -a .superpowers/minimax/coolify/verificacion.txt
```
Esperado: `exit=0` y un diff acotado a compose, `ops/` o config, `scripts/coolify-check.sh` y el README.

Commit en la rama `coolify` con `git commit --only -- <rutas>`. El mensaje explica el cambio del kit y no menciona
`.superpowers`, planes, MiniMax ni rutas internas, porque el repo es público. Mensaje en español, sin `Co-Authored-By` ni mención a
IA.

## Fuera de alcance

- Push (lo hace el orquestador).
- Tocar `main`.
- Leer `.env` reales o llaves.
- Agregar funcionalidades.
- Cambiar versiones de imágenes.
- Commitear `.superpowers/`.
- `git stash`, `reset` o `rebase`.

PLAN_LISTO
