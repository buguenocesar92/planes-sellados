# Plan: encender los respaldos de Contabo con verificación de restauración (`respaldos-encender`)

Repo `infra-contabo` (Hefesto, cuenta GitHub personal). Worktree
`/home/cesar/ai-worktrees/infra-contabo-respaldos-encender`, rama `feature/respaldos-encender`, base
`origin/feature/hefesto-desplegar` @ `2c24f92` (PR #66: trae el rol de restauración y `hefesto-restauracion`).
Solo commits locales con `git commit --only -- <rutas>`. Nada de push, PR, CI, `make apply`, `make check`, sops,
`.env` ni conexión a Contabo. Cierra IC-01 e IC-05 de `~/Dev/reports/personal/auditoria-hefesto-infra-contabo-20261201.md`.

**Encender en producción (`make apply` con estos cambios) = decisión de César.** Este plan deja la configuración lista,
la compuerta que dice qué falta (`make respaldos-listo`) y el runbook. Mergear esta rama a la que se aplica equivale a
encender en el próximo `make apply`: no se mergea hasta que `make respaldos-listo` salga 0.

## Diagnóstico

Verificado en el worktree (números de línea de `2c24f92`):

- `roles/respaldos/defaults/main.yml:4` `respaldos_activo: false`; `:39` `respaldos_repos_adicionales: []`;
  `:94` `respaldos_restaurar_activo: false`. `group_vars/contabo/vars.yml:61` `islas_activo: true` y `:75-77` solo
  fija `respaldos_cuenta_islas: hefesto` (comentario «Los respaldos siguen apagados… decisión del dueño»): ni
  `respaldos_activo` ni los repos adicionales. En Contabo corren las islas calify, control y portal (`islas/*.yml`, con
  `respaldo:` declarado en `islas/calify.yml:69`, `islas/control.yml:32`, `islas/portal.yml:37`).
- `docs/islas-hefesto-ejemplo.yml:179-207` ya tiene el diseño de `coolify` y `supabase` (dump `pg_dump -Fc`, la
  `APP_KEY` excluida, uuid `PENDIENTE`) y `docs/dominio-hefesto-studio.md:303-327` lo explica; `tests/respaldos-rol.bats:253-276`
  prueba que con `PENDIENTE` la validación no pasa. Contabo nunca lo adoptó.
- Nombres de clave en `group_vars/contabo/secretos.sops.yaml` (solo nombres, sin descifrar):
  `respaldos_r2_cuentas.hefesto.{endpoint,bucket,access_key_id,secret_access_key}` y
  `respaldos_restic_claves.{coolify,isla-calify,isla-control,isla-leadfinder,isla-portal,supabase}`. **Faltan** la
  cuenta principal (`respaldos_r2_endpoint`, `_bucket`, `_access_key_id`, `_secret_access_key`) y la clave
  `servidor`: el repo `servidor` es obligatorio (`roles/respaldos/vars/main.yml:63-69`) y va siempre a la principal.
  Con `respaldos_activo: true` y sin esos valores, `roles/respaldos/tasks/validar.yml` falla y, como el rol va antes de
  `tenants_host`, `borde` e `islas` (`playbooks/site.yml:43-49`), un `make apply` completo se detiene ahí. Por eso la
  compuerta es explícita (Tarea 4) y el encendido no se mezcla con otros despliegues.
- Dumps: `roles/respaldos/files/respaldo:150-193` (`comando_dump`) arma `pg_dump -Fc` dentro del contenedor (clave leída
  ahí, nunca en argv del host); `:217-218` lo sube con `restic backup --stdin-from-command`. `pg_dump` es consistente
  dentro de una base (una sola instantánea MVCC), pero **nada registra cuántas filas tenía cada tabla** en esa
  instantánea: la prueba de restauración (`roles/respaldos/files/hefesto-restauracion:142-182`) solo compara contra
  `minimo` declarados a mano (`:177`), y ninguna isla los declara. No puede detectar una restauración incompleta.
- Retención y prune: `roles/respaldos/files/respaldo:257-279` (`politica`, `cmd_forget`) corre `forget --prune` en el
  propio host con el token de R2 (`defaults/main.yml:19-20`: «R2 no ofrece tokens por prefijo ni escribir sin borrar»).
  Root en Contabo puede borrar las copias (IC-05). R2 Bucket Lock (developers.cloudflare.com/r2/buckets/bucket-locks/,
  leído hoy): reglas por **prefijo**, tipo `Age` (días), bloquean borrado y sobrescritura pero no la creación, hasta
  1000 reglas por bucket; se configuran en el panel, con `wrangler r2 bucket lock` o la API REST, no por S3.
- Techo de retención de la Ley 21.719: `docs/dominio-hefesto-studio.md:335-338` (≤35 diarios) y
  `tests/respaldos.bats:362-376`.
- Stubs existentes (`tests/stubs/respaldos-docker`, `restauracion-docker`, `respaldos-restic`) registran `$*` en
  `STUB_LOG`: pierden los límites de argv. Los stubs **nuevos** de este plan guardan argv con separador NUL.
- Carril previo `/home/cesar/ai-worktrees/infra-contabo-desplegar-restauracion` (ya integrado en la base, `e46f96d`): se
  reutilizan `hefesto-restauracion`, su contenedor desechable `hefesto-restauracion-<slug>-<dump>` (`--network none`,
  borrado en `limpiar_todo` y `ExecStopPost`) y el patrón de tests de `tests/restauracion-isla.bats`.

## Patrones de diseño (Refactoring Guru)

¿Este cambio amerita un patrón? No. El cambio extiende dos scripts de shell y un rol de Ansible que ya tienen su forma
(`comando_dump` arma un arreglo por motor, `probar_dump` encadena etapas). Una función nueva por paso
(`comando_sesion`, `dump_postgres_con_conteos`, la comparación del manifiesto) y una constante SQL compartida bastan. Un
Strategy por motor o un Template Method agregarían indirección en bash para dos motores y un solo punto de variación
(Postgres sí lleva manifiesto, MariaDB no).

## Decisiones

1. **Supabase se vuelca con `pg_dump -Fc` de la base `postgres` como `supabase_admin`**, dentro de
   `supabase-db-<uuid>` (una instantánea MVCC: consistente sin parar el servicio). El datadir
   (`/data/coolify/services/<uuid>/volumes/db/data`) se **excluye**: nunca se copia un volumen de Postgres en caliente.
   Storage y config van como archivos (`…/volumes`). Los roles los crea la imagen de Supabase de la misma versión al
   restaurar (procedimiento manual del runbook); no se agrega un volcado de roles. El uuid va en una sola variable,
   `respaldos_supabase_uuid` (no es secreto), con `PENDIENTE` hasta que César lo dé: la validación existente lo rechaza.
2. **Conteos exactos por tabla en la misma instantánea del dump** (solo Postgres): `respaldo` abre una sesión `psql`,
   exporta la instantánea (`pg_export_snapshot()`), corre `pg_dump --snapshot=<id>`, cuenta las filas de cada tabla
   en esa misma transacción y sube el manifiesto `<dump>.conteos.tsv` junto al dump. `hefesto-restauracion` restaura en
   el contenedor desechable y **falla si un conteo difiere**. MariaDB/MySQL no comparten instantánea entre
   `mariadb-dump` y otra sesión: quedan con `minimo` (limitación documentada; afecta al portal).
3. **IC-05: el prune se queda en el host**, alineado con un Bucket Lock que activa César. Moverlo fuera del host **no
   quita nada**: R2 no tiene un token de «escribir sin borrar», así que el token del host podría borrar igual. Además
   obligaría a dejar un token de Hefesto con permiso de borrado en el Xeon, que también corre trabajo municipal (mezcla
   de entidades). Lo que protege es el lock: con `respaldos_r2_bucket_lock_dias: N` (30–33), `forget` agrega
   `--keep-within (N+2)d --max-unused unlimited` (no borra snapshots dentro del lock ni reempaqueta packs recientes).
   N+2 ≤ 35 respeta el techo de la ley. Las reglas cubren `restic/<repo>/{data,snapshots,keys}/` y `restic/<repo>/config`.
   **Nunca** `locks/` ni `index/`, porque restic los reescribe. `respaldos_copia_offline` (copia pull-only desde fuera)
   queda declarada y apagada: es decisión de César.
4. **Compuerta**: `respaldos_activo: true` solo en `group_vars/contabo/vars.yml`. `scripts/respaldos-listo.py` (`make
   respaldos-listo`) lee solo nombres de clave de sops y vars, sin descifrar nada, y lista lo que falta. Sale 0 solo
   cuando está todo.

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Solo en este
  worktree.
- TDD por tarea: crea el test, corre el rojo con `verificar.sh … <N> --rojo '<cmd>'` (el mismo comando literal que el
  verde), implementa, corre el verde con `verificar.sh … <N> '<cmd>'`, commitea con `git commit --only -- <rutas>`.
  Mensajes en español, sin atribución a IA ni `Co-Authored-By`. Nunca `git add -A`, `reset`, push.
- **Regla de stubs**: todo stub nuevo, y toda rama nueva de un stub existente, inspecciona sus argumentos como arreglo
  (`"$@"`, `for a in "$@"`) y nunca reconstruye argv desde `$*`. Los stubs nuevos guardan cada llamada en un archivo
  propio de `STUB_ARGV_DIR` con `printf '%s\0' "$@"` (NUL como separador: un argumento con espacios sigue siendo uno) y
  los tests lo leen con Python (`split('\0')`). `STUB_LOG` con `$*` solo se conserva para compatibilidad de lectura humana.
- Ningún test unitario llama a restic, docker, psql, systemctl ni ansible contra un host real; `ansible-playbook` solo en
  local (`tests/render/`). La única excepción es `tests/integracion/restauracion-desechable.bats` (Tarea 3), que usa
  Docker real **solo** con `RESPALDOS_INTEGRACION_DOCKER=1`, contenedores con nombre propio del carril
  (`respaldos-encender-origen-<pid>`, `hefesto-restauracion-encender-encender`), sin red, borrados en `teardown`.
- El constructor ya corre dentro de `~/bin/carga-segura`: **no** lo anides en los comandos de verificación y **no**
  subas `CARGA_MAX_*` (ni por entorno ni en archivos). Los bats van con `PATH=/usr/bin:$PATH` (pipx roto en el Xeon).
- No toques `group_vars/*/secretos.sops.yaml`, `.env`, `~/.claude/skills/**` ni este plan. No cambies el default
  `respaldos_activo: false` del rol (`roles/respaldos/defaults/main.yml:4`).
- Si un comando de verificación no se puede ejecutar por el entorno (no por el código), regístralo igual con
  `verificar.sh` y explica la causa en el commit.

Comando base: `V="bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender"`
(abajo va escrito completo en cada tarea).

## Tarea 1: `coolify` y `supabase` como repos adicionales de Contabo

Archivos: `group_vars/contabo/vars.yml` (bloque nuevo junto a `respaldos_cuenta_islas`, `:75-77`),
`tests/respaldos-adicionales-contabo.bats` (nuevo).

Cambio en `group_vars/contabo/vars.yml`, inmediatamente después de `respaldos_cuenta_islas: hefesto` (copia del ejemplo
`docs/islas-hefesto-ejemplo.yml:179-207` con el uuid parametrizado; conservar sus comentarios):

```yaml
# uuid del servicio Supabase en Coolify (no es secreto): `docker ps | grep supabase-db` en Contabo, o la URL del
# servicio en Coolify. Mientras diga PENDIENTE, el rol respaldos no aplica (validar.yml).
respaldos_supabase_uuid: PENDIENTE
respaldos_repos_adicionales:
  # Coolify (Docker de root): su base Postgres por dump y su configuración. La APP_KEY de /data/coolify/source/.env
  # cifra los secretos de esa base: se excluye y vive en Vaultwarden (restaurar = misma APP_KEY).
  - nombre: coolify
    plan: intermedio
    cuenta: hefesto
    rutas: [/data/coolify/source, /data/coolify/ssh, /data/coolify/proxy]
    excluir:
      - /data/coolify/source/.env
      - /data/coolify/ssh/mux
      - /data/coolify/proxy/backups
    dumps:
      - {nombre: coolify, contenedor: coolify-db, motor: postgres, base: coolify, usuario: coolify,
         variable_clave: POSTGRES_PASSWORD}
  # Supabase (servicio de Coolify): pg_dump -Fc de la base postgres como supabase_admin (una instantánea MVCC,
  # consistente sin parar el servicio). El datadir NUNCA se copia en caliente: se excluye. Storage y config, como archivos.
  - nombre: supabase
    plan: intermedio
    cuenta: hefesto
    rutas: ["/data/coolify/services/{{ respaldos_supabase_uuid }}/volumes"]
    excluir:
      - "/data/coolify/services/{{ respaldos_supabase_uuid }}/volumes/db/data"
    dumps:
      - {nombre: supabase, contenedor: "supabase-db-{{ respaldos_supabase_uuid }}", motor: postgres, base: postgres,
         usuario: supabase_admin, variable_clave: POSTGRES_PASSWORD}
```

Archivo `tests/respaldos-adicionales-contabo.bats`:

```bash
#!/usr/bin/env bats
# IC-01 (auditoría 2026-12-01): Contabo respalda Coolify y Supabase como repos adicionales, por pg_dump y nunca
# copiando un datadir de Postgres en caliente.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/respaldos"
GV="$RAIZ/group_vars/contabo/vars.yml"
CLAVE='clave-de-repo-de-prueba-con-mas-de-32-caracteres'
ID_PRUEBA=$(printf 'a%.0s' {1..32})
SECRETO_PRUEBA=$(printf 'b%.0s' {1..64})
R2_OK="{\"respaldos_r2_endpoint\": \"https://$ID_PRUEBA.r2.cloudflarestorage.com\",
  \"respaldos_r2_bucket\": \"kraftdo-respaldos\", \"respaldos_r2_access_key_id\": \"$ID_PRUEBA\",
  \"respaldos_r2_secret_access_key\": \"$SECRETO_PRUEBA\"}"
HEFESTO_OK="{\"respaldos_r2_cuentas\": {\"hefesto\": {\"endpoint\": \"https://$(printf 'c%.0s' {1..32}).r2.cloudflarestorage.com\",
  \"bucket\": \"hefesto-respaldos\", \"access_key_id\": \"$(printf 'h%.0s' {1..32})\",
  \"secret_access_key\": \"$(printf 'k%.0s' {1..64})\"}}}"
CLAVES="{\"respaldos_restic_claves\": {\"servidor\": \"$CLAVE\", \"coolify\": \"$CLAVE\", \"supabase\": \"$CLAVE\"}}"

validar() {
  ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" -e respaldos_activo=true "$@" </dev/null 2>&1
}

# adicionales: respaldos_repos_adicionales de Contabo tal como está escrito (sin renderizar), en JSON.
adicionales() {
  python3 - "$GV" <<'PY'
import json, sys, yaml
d = yaml.safe_load(open(sys.argv[1])) or {}
print(json.dumps(d.get("respaldos_repos_adicionales", []), ensure_ascii=False))
PY
}

@test "contabo: coolify y supabase declarados como repos adicionales, en la cuenta hefesto" {
  a=$(adicionales)
  [ "$(jq -r '[.[].nombre] | sort | join(",")' <<<"$a")" = "coolify,supabase" ]
  [ "$(jq -r '[.[].cuenta] | unique | join(",")' <<<"$a")" = "hefesto" ]
  [ "$(jq -r '[.[].plan] | unique | join(",")' <<<"$a")" = "intermedio" ]
}

@test "contabo: las bases van por pg_dump (motor postgres), nunca el datadir en caliente" {
  a=$(adicionales)
  [ "$(jq -c '[.[] | {(.nombre): [.dumps[] | "\(.motor):\(.base):\(.usuario):\(.variable_clave)"]}] | add' <<<"$a")" = \
    '{"coolify":["postgres:coolify:coolify:POSTGRES_PASSWORD"],"supabase":["postgres:postgres:supabase_admin:POSTGRES_PASSWORD"]}' ]
  # El datadir de Supabase queda excluido explícitamente de los archivos.
  [ "$(jq -r '.[] | select(.nombre == "supabase") | .excluir | map(select(endswith("/volumes/db/data"))) | length' <<<"$a")" -eq 1 ]
  # Ninguna ruta respaldada ES un datadir de Postgres.
  [ "$(jq '[.[].rutas[] | select(test("/db/data$|/postgres(ql)?$|pgdata"))] | length' <<<"$a")" -eq 0 ]
}

@test "contabo: la APP_KEY de Coolify no viaja con su dump; ssh/mux y los backups del proxy tampoco" {
  a=$(adicionales)
  [ "$(jq -c '.[] | select(.nombre == "coolify") | .rutas' <<<"$a")" = '["/data/coolify/source","/data/coolify/ssh","/data/coolify/proxy"]' ]
  for e in /data/coolify/source/.env /data/coolify/ssh/mux /data/coolify/proxy/backups; do
    jq -e --arg e "$e" '.[] | select(.nombre == "coolify") | .excluir | index($e) != null' <<<"$a"
  done
}

@test "contabo: el uuid de Supabase sale de una sola variable; con PENDIENTE el rol no aplica, completo sí" {
  grep -qE '^respaldos_supabase_uuid: ' "$GV"
  a=$(adicionales)
  [ "$(jq -r '.[] | select(.nombre == "supabase") | .dumps[0].contenedor' <<<"$a")" = 'supabase-db-{{ respaldos_supabase_uuid }}' ]
  [ "$(jq -r '.[] | select(.nombre == "supabase") | .rutas | join(",")' <<<"$a")" = '/data/coolify/services/{{ respaldos_supabase_uuid }}/volumes' ]
  run validar -e "@$GV" -e respaldos_supabase_uuid=PENDIENTE -e "$R2_OK" -e "$HEFESTO_OK" -e "$CLAVES"
  [ "$status" -ne 0 ]
  [[ "$output" == *"PENDIENTE"* ]]
  run validar -e "@$GV" -e respaldos_supabase_uuid=a1b2c3d4e5f6 -e "$R2_OK" -e "$HEFESTO_OK" -e "$CLAVES"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "contabo: los repos renderizados con un uuid real apuntan al contenedor y volúmenes de ese servicio" {
  printf '{{ respaldos_repos | to_json }}' > "$BATS_TEST_TMPDIR/repos.j2"
  renderizar "$BATS_TEST_TMPDIR/repos.j2" "$BATS_TEST_TMPDIR/repos.json" -e "@$R/defaults/main.yml" \
    -e "@$R/vars/main.yml" -e "@$GV" -e respaldos_supabase_uuid=a1b2c3d4e5f6
  s=$(jq -c '.[] | select(.nombre == "supabase")' "$BATS_TEST_TMPDIR/repos.json")
  [ "$(jq -r '.dumps[0].contenedor' <<<"$s")" = supabase-db-a1b2c3d4e5f6 ]
  [ "$(jq -r '.rutas[0]' <<<"$s")" = /data/coolify/services/a1b2c3d4e5f6/volumes ]
  [ "$(jq -r '.excluir[0]' <<<"$s")" = /data/coolify/services/a1b2c3d4e5f6/volumes/db/data ]
  [ "$(jq -r '.tipo' <<<"$s")" = adicional ]
}
```

Verificación (rojo, luego verde, mismo comando):

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 1 --rojo 'PATH=/usr/bin:$PATH bats tests/respaldos-adicionales-contabo.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 1 'PATH=/usr/bin:$PATH bats tests/respaldos-adicionales-contabo.bats'` → salida 0.
- Regresión: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 1 'PATH=/usr/bin:$PATH bats tests/respaldos-rol.bats'` → salida 0.

Commit: `respaldos: Contabo declara coolify y supabase como repos adicionales (pg_dump, sin datadir en caliente)`.

## Tarea 2: IC-05. Bucket Lock declarado y `forget` compatible con él; el prune se queda en el host, con su justificación

Archivos: `roles/respaldos/defaults/main.yml`, `roles/respaldos/tasks/validar.yml`,
`roles/respaldos/templates/general.env.j2`, `roles/respaldos/files/respaldo` (`cargar_backend` `:103-106`,
`politica` `:257-264`, `cmd_forget` `:266-279`), `group_vars/contabo/vars.yml`, `README.md` (sección «Respaldos restic a
R2», subsección nueva `### Inmutabilidad: Bucket Lock de R2 (IC-05)`), `docs/dominio-hefesto-studio.md` §6.2 (una
línea sobre `--keep-within`), `tests/stubs/respaldos-restic-nul` (nuevo), `tests/respaldos-inmutable.bats` (nuevo).

Implementación:

1. Defaults (junto a la sección R2):
   ```yaml
   # Días de R2 Bucket Lock (regla Age) que César activó en el bucket de la cuenta (0 = sin lock). Lo activa César en
   # Cloudflare (no Ansible): README «Inmutabilidad: Bucket Lock de R2». Con N > 0, forget agrega --keep-within (N+2)d
   # y --max-unused unlimited: no intenta borrar nada que el lock protege. N + 2 <= 35 (techo de la Ley 21.719, §6.2).
   respaldos_r2_bucket_lock_dias: 0
   # Copia pull-only fuera del host (p. ej. rest-server --append-only tirado desde otra máquina). No implementada:
   # declararla true exige que exista y la mantenga César fuera de este repo.
   respaldos_copia_offline: false
   ```
2. `validar.yml`, tarea nueva «Validar el Bucket Lock declarado»: `respaldos_r2_bucket_lock_dias | string` calza
   `^[0-9]{1,2}$`, su valor entero ≤ 33 y `respaldos_copia_offline is boolean`. `fail_msg` nombra
   `respaldos_r2_bucket_lock_dias` y el techo de 33.
3. `general.env.j2`: línea `RESPALDOS_BLOQUEO_DIAS={{ respaldos_r2_bucket_lock_dias | int }}`.
4. `respaldo`: `cargar_backend` admite también `RESPALDOS_BLOQUEO_DIAS`. `politica()` deja el arreglo base igual y, si
   `RESPALDOS_BLOQUEO_DIAS` > 0, agrega `--keep-within "$((dias + 2))d" --max-unused unlimited` al final. En
   `cmd_forget`, antes de `asegurar_repo`: si `RESPALDOS_BLOQUEO_DIAS` no calza `^[0-9]{1,2}$` o es > 33,
   `fallo forget bloqueo config` y `return 1`, sin llamar a restic. Vacío o ausente = 0.
5. `group_vars/contabo/vars.yml`: `respaldos_r2_bucket_lock_dias: 30` con comentario: «declara la regla que César
   activa en hefesto-respaldos ANTES de encender; `make respaldos-listo` lo exige».
6. README, subsección nueva. Debe decir, con estas palabras clave (el test las busca):
   - «**Bucket Lock**» de R2, tipo Age, `respaldos_r2_bucket_lock_dias` días, **lo activa César** en el panel de
     Cloudflare (R2 → bucket → Settings → Bucket lock rules) o con `wrangler r2 bucket lock add`.
   - Una regla por repo y prefijo: `restic/<repo>/data/`, `restic/<repo>/snapshots/`, `restic/<repo>/keys/` y
     `restic/<repo>/config`. **Nunca** `restic/<repo>/locks/` ni `restic/<repo>/index/` (restic los borra y reescribe;
     bloquearlos rompe backup y prune). Si un índice se borra: `restic repair index` lo rehace desde `data/`.
   - `forget` usa `--keep-within (N+2)d --max-unused unlimited`: no borra snapshots ni packs dentro del lock.
   - **Por qué el prune no sale del host**: «R2 no ofrece» un token que escriba sin poder borrar, así que sacar el
     prune no le quita al host la capacidad de borrar. Además dejaría un token de Hefesto con permiso de borrado en el
     Xeon, que también corre trabajo municipal. La protección es el lock.
   - `respaldos_copia_offline`: alternativa pull-only, «decisión de César», no implementada aquí.
   - Verificación: `wrangler r2 bucket lock list hefesto-respaldos` muestra las reglas.
7. `docs/dominio-hefesto-studio.md` §6.2: una línea: con Bucket Lock de N días todo snapshot vive al menos N+2 días
   (`--keep-within`), que no supera los 35 diarios declarados.

Archivo `tests/stubs/respaldos-restic-nul` (ejecutable, `chmod +x`):

```bash
#!/usr/bin/env bash
# Envoltorio del stub de restic que preserva los límites de argv: cada llamada deja sus argumentos separados por NUL en
# STUB_ARGV_DIR/<nnnnnn> (un argumento con espacios sigue siendo uno) y delega en respaldos-restic.
dir=${STUB_ARGV_DIR:?}
mkdir -p "$dir"
n=$(find "$dir" -maxdepth 1 -type f | wc -l)
printf '%s\0' "$@" > "$dir/$(printf '%06d' "$((n + 1))")"
exec "$(dirname "${BASH_SOURCE[0]}")/respaldos-restic" "$@"
```

Archivo `tests/respaldos-inmutable.bats`:

```bash
#!/usr/bin/env bats
# IC-05 (auditoría 2026-12-01): el token de R2 del host puede borrar; la protección es un Bucket Lock declarado
# (30..33 días) o una copia pull-only, y forget no intenta borrar nada que el lock protege.
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
R="$RAIZ/roles/respaldos"
RS="$R/files/respaldo"
GV="$RAIZ/group_vars/contabo/vars.yml"
CLAVE='clave-de-repo-de-prueba-con-mas-de-32-caracteres'
CLAVE_REPO=clave-repo-de-prueba-que-no-debe-aparecer
ID_PRUEBA=$(printf 'a%.0s' {1..32})
SECRETO_PRUEBA=$(printf 'b%.0s' {1..64})
R2_OK="{\"respaldos_r2_endpoint\": \"https://$ID_PRUEBA.r2.cloudflarestorage.com\",
  \"respaldos_r2_bucket\": \"kraftdo-respaldos\", \"respaldos_r2_access_key_id\": \"$ID_PRUEBA\",
  \"respaldos_r2_secret_access_key\": \"$SECRETO_PRUEBA\"}"
CLAVES="{\"respaldos_restic_claves\": {\"servidor\": \"$CLAVE\"}}"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true
  export RESTIC_BIN="$S/respaldos-restic-nul"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  export STUB_RESTIC_DIR="$BATS_TEST_TMPDIR/restic"
  export RESPALDOS_DIR="$BATS_TEST_TMPDIR/etc"
  export RESPALDOS_ESTADO="$BATS_TEST_TMPDIR/estado"
  mkdir -p "$ESTADO_ALERTAS" "$RESPALDOS_DIR/repos" "$RESPALDOS_ESTADO" "$STUB_RESTIC_DIR/repos"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
  cat > "$RESPALDOS_DIR/backend-r2.env" <<'EOF'
AWS_ACCESS_KEY_ID=AKIDPRUEBASECRETO0001
AWS_SECRET_ACCESS_KEY=secretoawsdepruebaquenodebeaparecer00000000
AWS_DEFAULT_REGION=auto
RESPALDOS_ENDPOINT=https://cuenta.r2.cloudflarestorage.com
RESPALDOS_BUCKET=hefesto-respaldos
RESPALDOS_PREFIJO=restic
RESPALDOS_PROVEEDOR=Cloudflare
EOF
  printf 'RESPALDOS_TIPO=isla\nRESPALDOS_PLAN=intermedio\n' > "$RESPALDOS_DIR/repos/isla-portal.conf"
  printf '%s\n' "$CLAVE_REPO" > "$RESPALDOS_DIR/repos/isla-portal.pass"
  touch "$STUB_RESTIC_DIR/repos/isla-portal"
}

validar() {
  ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/validar.yml" \
    -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" -e respaldos_activo=true "$@" </dev/null 2>&1
}
# forget_argv: los argumentos (JSON) de la llamada a restic que hizo forget, leídos con su separador NUL.
forget_argv() {
  python3 - "$STUB_ARGV_DIR" <<'PY'
import json, os, sys
d = sys.argv[1]
for n in sorted(os.listdir(d)) if os.path.isdir(d) else []:
    a = open(os.path.join(d, n), "rb").read().decode().split("\0")[:-1]
    if "forget" in a:
        print(json.dumps(a))
PY
}
lineas() { grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2} $1( |$)" "$LOG_ALERTAS" | cut -d' ' -f2- || true; }

@test "defaults: sin lock ni copia offline por omisión (el rol no asume nada que César no activó)" {
  grep -qx 'respaldos_r2_bucket_lock_dias: 0' "$R/defaults/main.yml"
  grep -qx 'respaldos_copia_offline: false' "$R/defaults/main.yml"
}

@test "contabo: Bucket Lock declarado de 30 a 33 días o una copia pull-only" {
  python3 - "$R/defaults/main.yml" "$GV" <<'PY'
import sys, yaml
d = {**(yaml.safe_load(open(sys.argv[1])) or {}), **(yaml.safe_load(open(sys.argv[2])) or {})}
dias = d.get("respaldos_r2_bucket_lock_dias", 0)
assert (isinstance(dias, int) and 30 <= dias <= 33) or d.get("respaldos_copia_offline") is True, \
    "sin object lock ni copia pull-only, root en Contabo borra los respaldos"
PY
}

@test "forget: con lock de 30 días conserva 32 días completos y no reempaqueta (un argumento por opción)" {
  printf 'RESPALDOS_BLOQUEO_DIAS=30\n' > "$RESPALDOS_DIR/general.env"
  run "$RS" forget isla-portal
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG_ALERTAS"; false; }
  [ "$(forget_argv)" = '["--retry-lock", "30m", "forget", "--prune", "--keep-daily", "7", "--keep-weekly", "4", "--keep-within", "32d", "--max-unused", "unlimited"]' ]
}

@test "forget: sin lock (0 o ausente) la política es la de siempre" {
  printf 'RESPALDOS_BLOQUEO_DIAS=0\n' > "$RESPALDOS_DIR/general.env"
  run "$RS" forget isla-portal
  [ "$status" -eq 0 ]
  [ "$(forget_argv)" = '["--retry-lock", "30m", "forget", "--prune", "--keep-daily", "7", "--keep-weekly", "4"]' ]
  rm -rf "$STUB_ARGV_DIR"
  : > "$RESPALDOS_DIR/general.env"
  run "$RS" forget isla-portal
  [ "$status" -eq 0 ]
  [ "$(forget_argv)" = '["--retry-lock", "30m", "forget", "--prune", "--keep-daily", "7", "--keep-weekly", "4"]' ]
}

@test "forget: un lock fuera de rango o no numérico no poda nada y avisa (etapa=bloqueo rc=config)" {
  for v in 34 abc '1;rm' -1; do
    rm -rf "$STUB_ARGV_DIR"
    printf 'RESPALDOS_BLOQUEO_DIAS=%s\n' "$v" > "$RESPALDOS_DIR/general.env"
    run "$RS" forget isla-portal
    [ "$status" -ne 0 ]
    [ -z "$(forget_argv)" ]
  done
  lineas RESPALDO_FALLO | grep -qx 'RESPALDO_FALLO repo=isla-portal backend=r2 operacion=forget etapa=bloqueo rc=config'
}

@test "plantilla: general.env lleva RESPALDOS_BLOQUEO_DIAS como entero" {
  renderizar roles/respaldos/templates/general.env.j2 "$BATS_TEST_TMPDIR/general.env" \
    -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" -e respaldos_r2_bucket_lock_dias=31
  grep -qx 'RESPALDOS_BLOQUEO_DIAS=31' "$BATS_TEST_TMPDIR/general.env"
}

@test "validar: el lock es un entero de 0 a 33 (N+2 <= 35, techo de la Ley 21.719) y copia_offline un booleano" {
  run validar -e "$R2_OK" -e "$CLAVES" -e '{"respaldos_r2_bucket_lock_dias": 30}'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar -e "$R2_OK" -e "$CLAVES" -e '{"respaldos_r2_bucket_lock_dias": 34}'
  [ "$status" -ne 0 ]
  [[ "$output" == *respaldos_r2_bucket_lock_dias* ]]
  run validar -e "$R2_OK" -e "$CLAVES" -e '{"respaldos_r2_bucket_lock_dias": "treinta"}'
  [ "$status" -ne 0 ]
  run validar -e "$R2_OK" -e "$CLAVES" -e '{"respaldos_copia_offline": "si"}'
  [ "$status" -ne 0 ]
}

@test "README: Bucket Lock por prefijo (sin locks/ ni index/), lo activa César, y por qué el prune no sale del host" {
  s=$(awk '/^### Inmutabilidad: Bucket Lock de R2 \(IC-05\)/{p=1; next} p && /^##/{exit} p' "$RAIZ/README.md")
  [ -n "$s" ]
  for t in 'Bucket Lock' 'restic/<repo>/data/' 'restic/<repo>/snapshots/' 'restic/<repo>/keys/' 'restic/<repo>/config' \
    'restic/<repo>/locks/' 'restic/<repo>/index/' 'restic repair index' '--keep-within' '--max-unused unlimited' \
    'R2 no ofrece' 'decisión de César' 'respaldos_copia_offline' 'wrangler r2 bucket lock'; do
    grep -qF -- "$t" <<<"$s" || { echo "falta: $t"; false; }
  done
  grep -qF -- '--keep-within' "$RAIZ/docs/dominio-hefesto-studio.md"
}
```

Verificación:

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 2 --rojo 'PATH=/usr/bin:$PATH bats tests/respaldos-inmutable.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 2 'PATH=/usr/bin:$PATH bats tests/respaldos-inmutable.bats'` → 0.
- Regresión: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 2 'PATH=/usr/bin:$PATH bats tests/respaldos.bats tests/respaldos-rol.bats'` → 0.

Commit: `respaldos: Bucket Lock declarado y forget compatible con él; el prune sigue en el host (R2 no tiene token sin borrado)`.

## Tarea 3: conteos exactos por tabla y prueba de restauración que falla si difieren

Archivos: `roles/respaldos/files/respaldo`, `roles/respaldos/files/hefesto-restauracion`,
`roles/respaldos/templates/general.env.j2`, `roles/respaldos/defaults/main.yml`, `tests/stubs/conteos-docker` (nuevo),
`tests/stubs/restauracion-docker` (una rama nueva), `tests/respaldos-conteos.bats` (nuevo),
`tests/integracion/restauracion-desechable.bats` (nuevo), README (subsección de restauración semanal: párrafo de
conteos exactos).

### Implementación

**Constante compartida, idéntica en ambos scripts** (una sola línea, el test compara las dos):

```bash
CONTEOS_SQL="SELECT format('%I.%I', n.nspname, c.relname) || E'\\t' || (xpath('/row/c/text()', query_to_xml(format('SELECT count(*) AS c FROM %I.%I', n.nspname, c.relname), false, true, '')))[1]::text FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace WHERE c.relkind IN ('r', 'p') AND n.nspname NOT IN ('pg_catalog', 'information_schema') AND n.nspname !~ '^pg_toast' AND has_table_privilege(c.oid, 'SELECT') ORDER BY 1;"
```

**`respaldo`**:

1. `cargar_backend` admite también `RESPALDOS_CONTEOS`. Defaults: `respaldos_conteos_exactos: true`; `general.env.j2`:
   `RESPALDOS_CONTEOS={{ 1 if respaldos_conteos_exactos | bool else 0 }}`. Sin `RESPALDOS_CONTEOS=1` el
   comportamiento es **idéntico** al actual (los tests existentes escriben `general.env` sin esa clave).
2. `comando_dump` acepta un sexto argumento opcional `snapshot`. Si no está vacío, `pg_dump` recibe
   `--snapshot=<id>` como **un argumento propio, inmediatamente después de `pg_dump`** en la forma directa
   (`pg_dump --snapshot=<id> -U <usuario> -Fc <base>`), y como **último** parámetro posicional en las formas `sh -c`
   (`… sh "$var" "$usuario" "$base" "--snapshot=<id>"`, script `exec pg_dump ${4:+"$4"} -U "$2" -Fc "$3"`). Nunca se
   interpola en el texto del script.
3. `comando_sesion <contenedor> <base> <usuario> <variable>` arma `SESION_CMD` con el mismo patrón de clave que el dump:
   - `-`: `"$DOCKER" exec -i "$c" psql -X -A -t -q -v ON_ERROR_STOP=1 -U "$usuario" -d "$base"`.
   - `*_FILE`: `"$DOCKER" exec -i "$c" sh -c 'f="$(printenv "$1")" && [ -r "$f" ] && PGPASSWORD="$(cat -- "$f")" && [ -n "$PGPASSWORD" ] && export PGPASSWORD && exec psql -X -A -t -q -v ON_ERROR_STOP=1 -U "$2" -d "$3"' sh "$var" "$usuario" "$base"`.
   - otra variable: `"$DOCKER" exec -i "$c" sh -c 'PGPASSWORD="$(printenv "$1")" exec psql -X -A -t -q -v ON_ERROR_STOP=1 -U "$2" -d "$3"' sh "$var" "$usuario" "$base"`.
   - Mismo prefijo `env DOCKER_HOST=…` que el dump si hay `RESPALDOS_DOCKER_HOST`.
4. En `cmd_backup`, para cada dump con `motor == postgres` y `RESPALDOS_CONTEOS == 1`: `dump_postgres_con_conteos`:
   - `coproc SESION { "${SESION_CMD[@]}" 2> /dev/null; }`; escribe en una sola línea cada sentencia:
     `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;` y `SELECT pg_export_snapshot();`. Lee con `read -t 60` hasta
     una línea que calce `^[0-9A-Fa-f]+-[0-9A-Fa-f]+(-[0-9]+)?$`. Si no llega (EOF, timeout o formato raro):
     `fallo backup "conteos:$nombre" snapshot`, cuenta un fallo, cierra la sesión y **hace el dump igual sin
     `--snapshot`** (el respaldo no se pierde por el manifiesto).
   - Con instantánea: dump con `--snapshot=<id>` (paso 2) por `restic backup --stdin-from-command` como hoy. Después
     manda `CONTEOS_SQL` (una línea) y `\echo __FIN_CONTEOS__`; lee líneas con `read -t 300` hasta el marcador,
     conserva solo las que calzan `^[^\t;]{1,130}\t[0-9]{1,18}$` y las escribe en un temporal 0600 creado con
     `mktemp "$ESTADO/.conteos.XXXXXX"`. Luego manda `COMMIT;` y `\q`, y espera la sesión. Si no llegó el marcador:
     `fallo backup "conteos:$nombre" sesion`.
   - Sube el manifiesto: `restic backup --stdin-from-command --stdin-filename "$nombre.conteos.tsv" --tag conteos
     --tag "dump=$nombre" "${etiquetas[@]}" -- cat -- "$tmp"` (en ese orden). Si falla, `fallo backup
     "conteos:$nombre" "$rc"`. Borra el temporal siempre (trap RETURN o `rm -f` en todas las salidas).
   - MariaDB/MySQL: sin cambios y sin manifiesto (su `--single-transaction` no comparte instantánea con otra sesión).
5. Nada de la sesión va a stdout, al log ni a alertas: solo el `fallo` con etapa y rc.

**`hefesto-restauracion`** (`probar_dump`, después de los conteos `minimo` y antes de `borrar_contenedor`):

1. Solo con `motor == postgres`: busca `"$n.conteos.tsv"` igual que el dump (`find "$dir" -mindepth 2 -maxdepth 2`).
   Si no hay, sigue como hoy (respaldos anteriores a este cambio).
2. Si hay: toda línea debe calzar `^[^\t;]{1,130}\t[0-9]{1,18}$` (y al menos una). Si no:
   `fallar 1 si conteo "dump=$n" motivo=manifiesto_invalido`.
3. `salida=$(consultar "$c" "$motor" "$CONTEOS_SQL")` (un solo argumento `-c`); si falla:
   `fallar 1 si conteo "dump=$n" motivo=consulta "rc=$rc"`. Cuenta las líneas del manifiesto que **no** están tal
   cual en la salida (tabla ausente o número distinto). Si son más de 0:
   `fallar 1 si conteo "dump=$n" motivo=difiere "diferencias=$k"`. Las tablas de más en la restaurada no cuentan.
4. Suma las tablas comparadas a `EXACTOS`. `RESTAURACION_OK` queda
   `RESTAURACION_OK snapshots=… dumps=… conteos=… exactos=<n> duracion_s=…` **solo si `EXACTOS > 0`**. Si no, la línea
   queda igual que hoy (los tests existentes la exigen así). Nunca nombres de tabla ni números en estado ni alertas.

### Stubs

Archivo `tests/stubs/conteos-docker` (ejecutable):

```bash
#!/usr/bin/env bash
# Stub de docker para tests/respaldos-conteos.bats. Cada llamada deja sus argumentos SEPARADOS POR NUL en
# STUB_ARGV_DIR/<nnnnnn> (preserva los límites de argv) y una línea "docker <args>" en STUB_LOG (solo lectura humana).
#   exec … psql …  (directo o `sh -c '… exec psql …'`): sesión por stdin. Responde pg_export_snapshot() con
#                  STUB_PG_SNAPSHOT, la consulta de conteos (query_to_xml) con el archivo STUB_PG_CONTEOS y
#                  `\echo X` con X; `\q` o EOF terminan. STUB_PG_SIN_SNAPSHOT=1: sale con 3 sin responder.
#   exec … (cualquier otro, p. ej. pg_dump): imprime "PGDMP-<id>" con el --snapshot=<id> recibido, o "PGDMP-sin".
dir=${STUB_ARGV_DIR:?}
mkdir -p "$dir"
n=$(find "$dir" -maxdepth 1 -type f | wc -l)
printf '%s\0' "$@" > "$dir/$(printf '%06d' "$((n + 1))")"
echo "docker $*" >> "${STUB_LOG:?}"
[[ ${1:-} == exec ]] || exit 0
es_psql=0
snapshot=sin
for a in "$@"; do
  case $a in
    psql | *"exec psql "*) es_psql=1 ;;
    --snapshot=*) snapshot=${a#--snapshot=} ;;
  esac
done
if ((es_psql)); then
  while IFS= read -r linea; do
    case $linea in
      *pg_export_snapshot*)
        [[ ${STUB_PG_SIN_SNAPSHOT:-0} == 1 ]] && exit 3
        printf '%s\n' "${STUB_PG_SNAPSHOT:-00000003-0000001B-1}"
        ;;
      *query_to_xml*) cat "${STUB_PG_CONTEOS:?}" ;;
      '\echo '*) printf '%s\n' "${linea#\\echo }" ;;
      '\q') exit 0 ;;
    esac
  done
  exit 0
fi
printf 'PGDMP-%s\n' "$snapshot"
exit "${STUB_DOCKER_RC:-0}"
```

Rama nueva en `tests/stubs/restauracion-docker`, dentro de `psql | mariadb | mysql)`, **antes** de la rama de
`CREATE ROLE` (recorre `"$@"`, no `$*`), y una línea en la cabecera que documente `STUB_DOCKER_CONTEOS_EXACTOS` y
`STUB_DOCKER_RC_EXACTOS`:

```bash
        for a in "$@"; do
          if [[ $a == *query_to_xml* ]]; then
            rc=${STUB_DOCKER_RC_EXACTOS:-0}
            ((rc != 0)) && exit "$rc"
            cat "${STUB_DOCKER_CONTEOS_EXACTOS:?}"
            exit 0
          fi
        done
```

### Tests unitarios

Archivo `tests/respaldos-conteos.bats`:

```bash
#!/usr/bin/env bats
# Conteos exactos por tabla en la misma instantánea del dump de Postgres (respaldo) y su comparación tras restaurar
# en el contenedor desechable (hefesto-restauracion). Docker, psql y restic simulados; argv leído con separador NUL.
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
RS="$RAIZ/roles/respaldos/files/respaldo"
HR="$RAIZ/roles/respaldos/files/hefesto-restauracion"
CLAVE_AWS=AKIDPRUEBASECRETO0001
SECRETO_AWS=secretoawsdepruebaquenodebeaparecer00000000
CLAVE_REPO=clave-repo-de-prueba-que-no-debe-aparecer

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true
  export RESTIC_BIN="$S/respaldos-restic"
  export DOCKER_BIN="$S/conteos-docker"
  export STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv"
  export STUB_RESTIC_DIR="$BATS_TEST_TMPDIR/restic"
  export RESPALDOS_DIR="$BATS_TEST_TMPDIR/etc"
  export RESPALDOS_ESTADO="$BATS_TEST_TMPDIR/estado"
  export RESPALDOS_SCRATCH="$BATS_TEST_TMPDIR/scratch"
  export STUB_PG_CONTEOS="$BATS_TEST_TMPDIR/pg-conteos.tsv"
  printf 'public.usuarios\t37\nventas.pedidos\t5\n' > "$STUB_PG_CONTEOS"
  mkdir -p "$ESTADO_ALERTAS" "$RESPALDOS_DIR/repos" "$RESPALDOS_ESTADO" "$STUB_RESTIC_DIR/repos"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
  cat > "$RESPALDOS_DIR/backend-r2.env" <<EOF
AWS_ACCESS_KEY_ID=$CLAVE_AWS
AWS_SECRET_ACCESS_KEY=$SECRETO_AWS
AWS_DEFAULT_REGION=auto
RESPALDOS_ENDPOINT=https://cuenta.r2.cloudflarestorage.com
RESPALDOS_BUCKET=hefesto-respaldos
RESPALDOS_PREFIJO=restic
RESPALDOS_PROVEEDOR=Cloudflare
EOF
  printf 'RESPALDOS_CHECK_SUBSET=5%%\nRESPALDOS_CONTEOS=1\n' > "$RESPALDOS_DIR/general.env"
  printf 'RESPALDOS_TIPO=isla\nRESPALDOS_PLAN=premium\n' > "$RESPALDOS_DIR/repos/isla-calify.conf"
  printf '%s\n' "$CLAVE_REPO" > "$RESPALDOS_DIR/repos/isla-calify.pass"
  : > "$RESPALDOS_DIR/repos/isla-calify.rutas"
  : > "$RESPALDOS_DIR/repos/isla-calify.excluir"
  printf '%s\n' 'calify|calify-db|postgres|sistema|calify_admin|-' > "$RESPALDOS_DIR/repos/isla-calify.dumps"
  touch "$STUB_RESTIC_DIR/repos/isla-calify"
}

# llamadas: una línea JSON por llamada a docker, con sus argumentos tal cual (separador NUL del stub).
llamadas() {
  python3 - "$STUB_ARGV_DIR" <<'PY'
import json, os, sys
d = sys.argv[1]
for n in sorted(os.listdir(d)) if os.path.isdir(d) else []:
    print(json.dumps(open(os.path.join(d, n), "rb").read().decode().split("\0")[:-1]))
PY
}
lineas() { grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2} $1( |$)" "$LOG_ALERTAS" | cut -d' ' -f2- || true; }

# --- respaldo: manifiesto en la misma instantánea --------------------------------------------

@test "backup: pg_dump toma la instantánea exportada (argumento propio) y el manifiesto viaja como <dump>.conteos.tsv" {
  run "$RS" backup isla-calify
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG_ALERTAS"; false; }
  [ "$(llamadas | jq -s '[.[] | select(any(.[]; . == "psql"))] | length')" -eq 1 ]
  [ "$(llamadas | jq -sc '.[] | select(any(.[]; . == "psql"))')" = \
    '["exec","-i","calify-db","psql","-X","-A","-t","-q","-v","ON_ERROR_STOP=1","-U","calify_admin","-d","sistema"]' ]
  [ "$(llamadas | jq -sc '.[] | select(any(.[]; . == "pg_dump"))')" = \
    '["exec","calify-db","pg_dump","--snapshot=00000003-0000001B-1","-U","calify_admin","-Fc","sistema"]' ]
  [ "$(cat "$STUB_RESTIC_DIR/stdin/isla-calify.calify.dump")" = 'PGDMP-00000003-0000001B-1' ]
  [ "$(cat "$STUB_RESTIC_DIR/stdin/isla-calify.calify.conteos.tsv")" = "$(cat "$STUB_PG_CONTEOS")" ]
  grep -qE -- '--stdin-filename calify\.conteos\.tsv --tag conteos --tag dump=calify ' "$STUB_LOG"
  [ -z "$(find "$RESPALDOS_ESTADO" -name '*conteos*' -print -quit)" ]
  lineas RESPALDO_OK | grep -qx 'RESPALDO_OK repo=isla-calify backend=r2 operacion=backup'
}

@test "backup: con clave por variable, sesión y dump la leen DENTRO del contenedor y --snapshot sigue siendo un argumento" {
  printf '%s\n' 'calify|calify-db|postgres|sistema|calify_admin|POSTGRES_PASSWORD_FILE' > "$RESPALDOS_DIR/repos/isla-calify.dumps"
  run "$RS" backup isla-calify
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG_ALERTAS"; false; }
  sesion=$(llamadas | jq -sc '.[] | select(any(.[]; test("exec psql ")))')
  [ "$(jq -r '.[0:5] | join(" ")' <<<"$sesion")" = 'exec -i calify-db sh -c' ]
  [ "$(jq -r '.[-4:] | join(" ")' <<<"$sesion")" = 'sh POSTGRES_PASSWORD_FILE calify_admin sistema' ]
  dump=$(llamadas | jq -sc '.[] | select(any(.[]; test("exec pg_dump ")))')
  [ "$(jq -r '.[-1]' <<<"$dump")" = '--snapshot=00000003-0000001B-1' ]
  [ "$(jq -r '.[-4:-1] | join(" ")' <<<"$dump")" = 'POSTGRES_PASSWORD_FILE calify_admin sistema' ]
  # El id nunca se interpola en el texto del script.
  run ! jq -e 'map(select(test("exec pg_dump ") and test("0000001B"))) | length > 0' <<<"$dump"
  run ! grep -qF "$CLAVE_REPO" "$STUB_LOG"
}

@test "backup: si la instantánea no se exporta, el dump se hace igual (sin --snapshot), sin manifiesto, y avisa" {
  export STUB_PG_SIN_SNAPSHOT=1
  run "$RS" backup isla-calify
  [ "$status" -eq 1 ]
  [ "$(cat "$STUB_RESTIC_DIR/stdin/isla-calify.calify.dump")" = 'PGDMP-sin' ]
  [ ! -e "$STUB_RESTIC_DIR/stdin/isla-calify.calify.conteos.tsv" ]
  lineas RESPALDO_FALLO | grep -qx 'RESPALDO_FALLO repo=isla-calify backend=r2 operacion=backup etapa=conteos:calify rc=snapshot'
}

@test "backup: sin RESPALDOS_CONTEOS=1 nada cambia (ni sesión psql ni --snapshot ni manifiesto)" {
  printf 'RESPALDOS_CHECK_SUBSET=5%%\n' > "$RESPALDOS_DIR/general.env"
  run "$RS" backup isla-calify
  [ "$status" -eq 0 ]
  [ "$(llamadas | jq -s '[.[] | select(any(.[]; . == "psql" or test("exec psql ")))] | length')" -eq 0 ]
  [ "$(llamadas | jq -sc '.[] | select(any(.[]; . == "pg_dump"))')" = '["exec","calify-db","pg_dump","-U","calify_admin","-Fc","sistema"]' ]
  [ ! -e "$STUB_RESTIC_DIR/stdin/isla-calify.calify.conteos.tsv" ]
}

@test "backup: MariaDB no lleva manifiesto (su instantánea no se comparte con otra sesión)" {
  printf '%s\n' 'portal|portal-db|mariadb|sistema|root|MARIADB_ROOT_PASSWORD' > "$RESPALDOS_DIR/repos/isla-calify.dumps"
  run "$RS" backup isla-calify
  [ "$status" -eq 0 ]
  [ "$(llamadas | jq -s '[.[] | select(any(.[]; . == "psql" or test("exec psql ")))] | length')" -eq 0 ]
  [ ! -e "$STUB_RESTIC_DIR/stdin/isla-calify.portal.conteos.tsv" ]
}

@test "consulta: una sola línea, solo tablas legibles por el rol, idéntica en respaldo y en hefesto-restauracion" {
  a=$(grep -E '^CONTEOS_SQL=' "$RS")
  b=$(grep -E '^CONTEOS_SQL=' "$HR")
  [ -n "$a" ]
  [ "$a" = "$b" ]
  eval "$a"
  [[ $CONTEOS_SQL == *query_to_xml* ]]
  [[ $CONTEOS_SQL == *"has_table_privilege(c.oid, 'SELECT')"* ]]
  [[ $CONTEOS_SQL == *"relkind IN ('r', 'p')"* ]]
  [[ $CONTEOS_SQL != *$'\n'* ]]
  grep -qF '__FIN_CONTEOS__' "$RS"
}

@test "plantilla: general.env lleva RESPALDOS_CONTEOS=1 por omisión y 0 si se apaga" {
  R="$RAIZ/roles/respaldos"
  grep -qx 'respaldos_conteos_exactos: true' "$R/defaults/main.yml"
  renderizar roles/respaldos/templates/general.env.j2 "$BATS_TEST_TMPDIR/g1" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml"
  grep -qx 'RESPALDOS_CONTEOS=1' "$BATS_TEST_TMPDIR/g1"
  renderizar roles/respaldos/templates/general.env.j2 "$BATS_TEST_TMPDIR/g0" -e "@$R/defaults/main.yml" \
    -e "@$R/vars/main.yml" -e respaldos_conteos_exactos=false
  grep -qx 'RESPALDOS_CONTEOS=0' "$BATS_TEST_TMPDIR/g0"
}

# --- hefesto-restauracion: comparación exacta en el contenedor desechable ----------------------

# listar_arbol: restic ls y stats coherentes con ARBOL (restaurar-prueba compara archivos y tamaños).
listar_arbol() {
  local f t total=0
  : > "$BATS_TEST_TMPDIR/ls"
  for f in "$ARBOL"/*; do
    t=$(stat -c %s "$f")
    total=$((total + t))
    printf '{"name":"%s","type":"file","path":"/%s","size":%s,"struct_type":"node","message_type":"node"}\n' \
      "${f##*/}" "${f##*/}" "$t" >> "$BATS_TEST_TMPDIR/ls"
  done
  export STUB_RESTIC_LS="$BATS_TEST_TMPDIR/ls"
  printf 'isla-calify %s\n' "$total" > "$BATS_TEST_TMPDIR/stats"
  export STUB_RESTIC_STATS="$BATS_TEST_TMPDIR/stats"
}

preparar_restauracion() {
  export DOCKER_BIN="$S/restauracion-docker"
  export RESPALDO_BIN="$RS"
  export STUB_DOCKER_DIR="$BATS_TEST_TMPDIR/docker"
  export RESTAURACION_DIR="$BATS_TEST_TMPDIR/etc-restauracion"
  export HEFESTO_ESTADO_DIR="$BATS_TEST_TMPDIR/hefesto-estado"
  export RESTAURACION_SCRATCH="$BATS_TEST_TMPDIR/scratch-restauracion"
  export RESTAURACION_PAUSA=0
  mkdir -p "$RESTAURACION_DIR"
  ARBOL="$BATS_TEST_TMPDIR/arbol"
  mkdir -p "$ARBOL"
  printf 'PGDMP-falso' > "$ARBOL/calify.dump"
  printf 'public.usuarios\t37\nventas.pedidos\t5\n' > "$ARBOL/calify.conteos.tsv"
  export STUB_RESTIC_ARBOL="$ARBOL"
  printf '[{"id":"id1aaaa","short_id":"id1","time":"%s"}]\n' "$(date -Is)" > "$BATS_TEST_TMPDIR/snaps"
  export STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/snaps"
  listar_arbol
  cat > "$RESTAURACION_DIR/calify.json" <<'EOF'
{"version": 1, "slug": "calify", "repo": "isla-calify", "respaldos_activo": true, "memoria": "2g", "espera_s": 4,
 "dumps": [{"nombre": "calify", "motor": "postgres", "imagen": "postgres:17-alpine", "roles": []}], "conteos": []}
EOF
  export STUB_DOCKER_CONTEOS_EXACTOS="$BATS_TEST_TMPDIR/exactos.tsv"
  printf 'public.usuarios\t37\nventas.pedidos\t5\npublic.solo_en_restaurada\t9\n' > "$STUB_DOCKER_CONTEOS_EXACTOS"
}

@test "restauracion: conteos iguales al manifiesto → OK con exactos=2 (tablas de más en la restaurada no importan)" {
  preparar_restauracion
  run "$HR" probar calify
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "${lines[-1]}" =~ ^RESTAURACION_OK\ snapshots=1\ dumps=1\ conteos=0\ exactos=2\ duracion_s=[0-9]+$ ]]
  grep -qE '^docker exec hefesto-restauracion-calify-calify psql -h 127\.0\.0\.1 -U postgres -d restaurada -XAtq -v ON_ERROR_STOP=1 -c SELECT .*query_to_xml' "$STUB_LOG"
  [ -z "$(ls -A "$STUB_DOCKER_DIR/vivos")" ]
  [ -z "$(ls -A "$RESTAURACION_SCRATCH")" ]
}

@test "restauracion: un conteo distinto falla (etapa=conteo motivo=difiere), alerta, limpia y no filtra tablas" {
  preparar_restauracion
  printf 'public.usuarios\t36\nventas.pedidos\t5\n' > "$ARBOL/calify.conteos.tsv"
  listar_arbol
  run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify motivo=difiere diferencias=1" ]
  [ "$(jq -r .ok "$HEFESTO_ESTADO_DIR/calify/restauracion.json")" = false ]
  grep -q 'RESPALDO_FALLO repo=isla-calify backend=r2 operacion=restauracion_isla etapa=conteo' "$LOG_ALERTAS"
  run ! grep -rqE 'usuarios|pedidos' "$HEFESTO_ESTADO_DIR" "$LOG_ALERTAS"
  [ -z "$(ls -A "$STUB_DOCKER_DIR/vivos")" ]
  [ -z "$(ls -A "$RESTAURACION_SCRATCH")" ]
}

@test "restauracion: una tabla del manifiesto ausente en la restaurada es una diferencia" {
  preparar_restauracion
  printf 'public.usuarios\t37\n' > "$STUB_DOCKER_CONTEOS_EXACTOS"
  run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify motivo=difiere diferencias=1" ]
}

@test "restauracion: un manifiesto mal formado no se compara a ciegas (motivo=manifiesto_invalido)" {
  preparar_restauracion
  printf 'public.usuarios;DROP\tx\n' > "$ARBOL/calify.conteos.tsv"
  listar_arbol
  run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify motivo=manifiesto_invalido" ]
}

@test "restauracion: si la consulta exacta falla en el contenedor, falla con motivo=consulta" {
  preparar_restauracion
  export STUB_DOCKER_RC_EXACTOS=2
  run "$HR" probar calify
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=calify motivo=consulta rc=2" ]
}

@test "restauracion: sin manifiesto (respaldos anteriores) se comporta como antes, sin exactos ni consulta exacta" {
  preparar_restauracion
  rm "$ARBOL/calify.conteos.tsv"
  listar_arbol
  run "$HR" probar calify
  [ "$status" -eq 0 ]
  [[ "${lines[-1]}" =~ ^RESTAURACION_OK\ snapshots=1\ dumps=1\ conteos=0\ duracion_s=[0-9]+$ ]]
  run ! grep -q query_to_xml "$STUB_LOG"
}
```

### Test de integración con Docker real (contra base desechable)

Archivo `tests/integracion/restauracion-desechable.bats` (no lo recoge `bats tests/`: no es recursivo):

```bash
#!/usr/bin/env bats
# Integración REAL con Docker: respaldo (pg_dump + manifiesto en la misma instantánea) → restauración en el contenedor
# desechable de hefesto-restauracion → falla si un conteo difiere. Restic simulado (no hay R2). Solo corre con
# RESPALDOS_INTEGRACION_DOCKER=1, y quien lo lanza lo pone dentro de ~/bin/carga-segura (el test no lo anida).
# Contenedores con nombre propio del carril, sin red, borrados en teardown.
bats_require_minimum_version 1.5.0

RAIZ="$(cd "$BATS_TEST_DIRNAME/../.." && pwd)"
S="$RAIZ/tests/stubs"
RS="$RAIZ/roles/respaldos/files/respaldo"
HR="$RAIZ/roles/respaldos/files/hefesto-restauracion"
IMAGEN=postgres:17-alpine

setup() {
  [[ ${RESPALDOS_INTEGRACION_DOCKER:-0} == 1 ]] || skip "integración con Docker: RESPALDOS_INTEGRACION_DOCKER=1"
  ORIGEN="respaldos-encender-origen-$$"
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas" ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true RESTIC_BIN="$S/respaldos-restic" DOCKER_BIN=docker
  export STUB_RESTIC_DIR="$BATS_TEST_TMPDIR/restic" RESPALDOS_DIR="$BATS_TEST_TMPDIR/etc"
  export RESPALDOS_ESTADO="$BATS_TEST_TMPDIR/estado" RESPALDOS_SCRATCH="$BATS_TEST_TMPDIR/scratch"
  export RESPALDO_BIN="$RS" RESTAURACION_DIR="$BATS_TEST_TMPDIR/etc-restauracion"
  export HEFESTO_ESTADO_DIR="$BATS_TEST_TMPDIR/hefesto-estado" RESTAURACION_SCRATCH="$BATS_TEST_TMPDIR/scratch-r"
  export RESTAURACION_PAUSA=1
  mkdir -p "$ESTADO_ALERTAS" "$RESPALDOS_DIR/repos" "$RESPALDOS_ESTADO" "$STUB_RESTIC_DIR/repos" "$RESTAURACION_DIR"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
  printf '%s\n' AWS_ACCESS_KEY_ID=AKIDINTEGRACION0001 AWS_SECRET_ACCESS_KEY=secretointegracion0000000000000000 \
    AWS_DEFAULT_REGION=auto RESPALDOS_ENDPOINT=https://cuenta.r2.cloudflarestorage.com \
    RESPALDOS_BUCKET=hefesto-respaldos RESPALDOS_PREFIJO=restic RESPALDOS_PROVEEDOR=Cloudflare \
    > "$RESPALDOS_DIR/backend-r2.env"
  printf 'RESPALDOS_CONTEOS=1\n' > "$RESPALDOS_DIR/general.env"
  printf 'RESPALDOS_TIPO=isla\nRESPALDOS_PLAN=intermedio\n' > "$RESPALDOS_DIR/repos/isla-encender.conf"
  printf 'clave-integracion-que-no-importa-0000000\n' > "$RESPALDOS_DIR/repos/isla-encender.pass"
  : > "$RESPALDOS_DIR/repos/isla-encender.rutas"
  : > "$RESPALDOS_DIR/repos/isla-encender.excluir"
  printf 'encender|%s|postgres|origen|postgres|-\n' "$ORIGEN" > "$RESPALDOS_DIR/repos/isla-encender.dumps"
  touch "$STUB_RESTIC_DIR/repos/isla-encender"
  docker run -d --name "$ORIGEN" --network none -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=origen "$IMAGEN" > /dev/null
  for _ in $(seq 1 60); do
    docker exec "$ORIGEN" pg_isready -h 127.0.0.1 -U postgres -d origen > /dev/null 2>&1 && break
    sleep 1
  done
  docker exec "$ORIGEN" psql -h 127.0.0.1 -U postgres -d origen -v ON_ERROR_STOP=1 -q -c \
    "CREATE TABLE clientes(id int); INSERT INTO clientes SELECT generate_series(1, 37);
     CREATE SCHEMA ventas; CREATE TABLE ventas.pedidos(id int); INSERT INTO ventas.pedidos SELECT generate_series(1, 5);"
  cat > "$RESTAURACION_DIR/encender.json" <<EOF
{"version": 1, "slug": "encender", "repo": "isla-encender", "respaldos_activo": true, "memoria": "1g", "espera_s": 120,
 "dumps": [{"nombre": "encender", "motor": "postgres", "imagen": "$IMAGEN", "roles": []}], "conteos": []}
EOF
}

teardown() {
  [[ ${RESPALDOS_INTEGRACION_DOCKER:-0} == 1 ]] || return 0
  docker rm -f -v "$ORIGEN" > /dev/null 2>&1 || true
  "$HR" limpiar encender > /dev/null 2>&1 || true
  docker rm -f -v hefesto-restauracion-encender-encender > /dev/null 2>&1 || true
}

# arbol: arma el snapshot simulado con lo que el respaldo REAL subió (dump y manifiesto).
arbol() {
  local f t total=0
  ARBOL="$BATS_TEST_TMPDIR/arbol"
  mkdir -p "$ARBOL"
  cp "$STUB_RESTIC_DIR/stdin/isla-encender.encender.dump" "$ARBOL/encender.dump"
  cp "$STUB_RESTIC_DIR/stdin/isla-encender.encender.conteos.tsv" "$ARBOL/encender.conteos.tsv"
  export STUB_RESTIC_ARBOL="$ARBOL"
  printf '[{"id":"id1aaaa","short_id":"id1","time":"%s"}]\n' "$(date -Is)" > "$BATS_TEST_TMPDIR/snaps"
  export STUB_RESTIC_SNAPSHOTS="$BATS_TEST_TMPDIR/snaps"
  : > "$BATS_TEST_TMPDIR/ls"
  for f in "$ARBOL"/*; do
    t=$(stat -c %s "$f")
    total=$((total + t))
    printf '{"name":"%s","type":"file","path":"/%s","size":%s,"struct_type":"node","message_type":"node"}\n' \
      "${f##*/}" "${f##*/}" "$t" >> "$BATS_TEST_TMPDIR/ls"
  done
  export STUB_RESTIC_LS="$BATS_TEST_TMPDIR/ls"
  printf 'isla-encender %s\n' "$total" > "$BATS_TEST_TMPDIR/stats"
  export STUB_RESTIC_STATS="$BATS_TEST_TMPDIR/stats"
}

@test "real: el manifiesto tiene los conteos exactos y la restauración en base desechable los reproduce" {
  run "$RS" backup isla-encender
  [ "$status" -eq 0 ] || { echo "$output"; cat "$LOG_ALERTAS"; false; }
  [ "$(cat "$STUB_RESTIC_DIR/stdin/isla-encender.encender.conteos.tsv")" = "$(printf 'public.clientes\t37\nventas.pedidos\t5')" ]
  arbol
  run "$HR" probar encender
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "${lines[-1]}" =~ ^RESTAURACION_OK\ snapshots=1\ dumps=1\ conteos=0\ exactos=2\ duracion_s=[0-9]+$ ]]
  [ -z "$(docker ps -aq --filter label=hefesto.restauracion=encender)" ]
}

@test "real: si un conteo del manifiesto no coincide con lo restaurado, la prueba falla y no deja contenedores" {
  run "$RS" backup isla-encender
  [ "$status" -eq 0 ]
  arbol
  # Altera el manifiesto conservando su tamaño (37→36): el ls simulado sigue valiendo.
  sed -i 's/^public\.clientes\t37$/public.clientes\t36/' "$ARBOL/encender.conteos.tsv"
  grep -qP '^public\.clientes\t36$' "$ARBOL/encender.conteos.tsv"
  run "$HR" probar encender
  [ "$status" -eq 1 ]
  [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=conteo dump=encender motivo=difiere diferencias=1" ]
  [ -z "$(docker ps -aq --filter label=hefesto.restauracion=encender)" ]
}
```

(En el segundo test el `sed` conserva el tamaño del archivo, así que el `ls` simulado sigue siendo válido. **No** llames
a `arbol` después del `sed`, porque volvería a copiar el manifiesto original.)

### Verificación

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 3 --rojo 'PATH=/usr/bin:$PATH bats tests/respaldos-conteos.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 3 'PATH=/usr/bin:$PATH bats tests/respaldos-conteos.bats'` → 0.
- Regresión: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 3 'PATH=/usr/bin:$PATH bats tests/respaldos.bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats tests/respaldos-inmutable.bats'` → 0.
- Integración real (Docker, el constructor ya está dentro de carga-segura):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 3 'RESPALDOS_INTEGRACION_DOCKER=1 PATH=/usr/bin:$PATH bats tests/integracion/restauracion-desechable.bats'` → 0.
  Si falla por el entorno (sin imagen, sin Docker), queda registrado con su causa en el commit; **no** se salta.
- Al terminar, sin contenedores del carril (dos filtros `name` se combinan con O):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 3 'test -z "$(docker ps -aq --filter name=respaldos-encender --filter name=hefesto-restauracion-encender)"'` → 0.

Commit: `respaldos: manifiesto de conteos en la instantánea del dump y restauración que falla si difieren`.

## Tarea 4: encender en la configuración de Contabo, compuerta `respaldos-listo` y runbook

Archivos: `group_vars/contabo/vars.yml` (`:75-77`), `scripts/respaldos-listo.py` (nuevo, ejecutable), `Makefile`
(objetivo `respaldos-listo` y su línea en `.PHONY` si existe), `README.md` (subsección nueva
`### Encender en producción (Contabo)` dentro de «Respaldos restic a R2»), `tests/respaldos-encender.bats` (nuevo).

1. `group_vars/contabo/vars.yml`: reemplaza el comentario de `:75-76` por:
   ```yaml
   # Respaldos de Hefesto ENCENDIDOS en la configuración (IC-01, auditoría 2026-12-01). Encender en producción
   # (make apply) es decisión de César: antes, `make respaldos-listo` en 0 y el runbook del README («Encender en
   # producción (Contabo)»). Mientras falten secretos, un make apply completo se detiene en el rol respaldos:
   # make apply EXTRA='--skip-tags respaldos'.
   respaldos_activo: true
   respaldos_restaurar_activo: true
   ```
   y deja `respaldos_cuenta_islas: hefesto` debajo. El default del rol sigue en `false`.
2. `scripts/respaldos-listo.py --raiz <dir> --servidor <nombre>` (Python 3 + PyYAML, sin dependencias nuevas; **no
   llama a sops ni descifra nada**: lee los nombres de clave del YAML cifrado y exige que cada valor sea `ENC[…]`).
   Imprime una línea `FALTA <qué>` por pendiente y al final `LISTO repos=<n>` (salida 0) o `NO_LISTO faltan=<k>`
   (salida 1). Argumentos inválidos o archivos ausentes: mensaje a stderr y salida 2. Nunca imprime un valor. Comprueba:
   - `respaldos_activo: true` en `group_vars/<servidor>/vars.yml` → si no, `FALTA respaldos_activo: true`.
   - Bucket Lock: `30 <= respaldos_r2_bucket_lock_dias <= 33` o `respaldos_copia_offline: true` → si no,
     `FALTA respaldos_r2_bucket_lock_dias>=30 o respaldos_copia_offline`.
   - Si hay un adicional `supabase`: `respaldos_supabase_uuid` calza `^[a-z0-9]{8,64}$` → si no,
     `FALTA respaldos_supabase_uuid`.
   - Repos esperados: `servidor`; `nfc` si `respaldos_nfc_activo`; `isla-<slug>` por cada `islas/*.yml` sin `_` inicial
     con clave `respaldo` (si `islas_activo`); el `nombre` de cada `respaldos_repos_adicionales`. Por cada uno,
     `respaldos_restic_claves.<repo>` presente y cifrado → si no, `FALTA respaldos_restic_claves.<repo>`.
   - Cuenta principal (siempre, por `servidor`): `respaldos_r2_endpoint`, `respaldos_r2_bucket`,
     `respaldos_r2_access_key_id`, `respaldos_r2_secret_access_key` → `FALTA <clave>`.
   - Cada cuenta aparte usada (`respaldos_cuenta_islas` si hay islas con respaldo, `respaldos_cuenta_tenants` si hay
     tenants, `cuenta` de cada adicional; distinta de `principal`): `respaldos_r2_cuentas.<cuenta>.{endpoint,bucket,
     access_key_id,secret_access_key}` → `FALTA respaldos_r2_cuentas.<cuenta>.<campo>`.
   - Un valor presente que no empieza con `ENC[` → `FALTA <clave> (sin cifrar)`.
   Usa `yaml.safe_load`. Las expresiones Jinja de vars no se renderizan: solo se leen escalares.
3. `Makefile`:
   ```make
   # Compuerta del encendido: qué falta (solo nombres de clave de sops, nada se descifra) para encender los respaldos.
   respaldos-listo:
   	python3 scripts/respaldos-listo.py --raiz . --servidor $(SERVIDOR)
   ```
4. README, `### Encender en producción (Contabo)`. Pasos numerados con estos términos (el test los busca):
   1. «**Encender en producción = decisión de César.**» No mergear esta rama a la que se aplica hasta que
      `make respaldos-listo` salga 0. Si se mergea antes: `make apply EXTRA='--skip-tags respaldos'`.
   2. Cargar en sops lo que diga `make respaldos-listo` (cuenta principal, `make respaldo-clave REPO=servidor`, el uuid
      de Supabase en `respaldos_supabase_uuid`, la APP_KEY de Coolify en Vaultwarden).
   3. Activar el Bucket Lock (subsección IC-05) y comprobarlo con `wrangler r2 bucket lock list`.
   4. `make check TAGS=respaldos VIA=vpn`, revisar el diff, `make apply TAGS=respaldos VIA=vpn`.
   5. **Primer respaldo manual** por repo: `make respaldo-ahora REPO=<repo> VIA=vpn` (servidor, isla-calify,
      isla-control, isla-portal, coolify, supabase) y `respaldo estado <repo>` en el servidor.
   6. **`restic check`**: `sudo systemctl start respaldo-check@<repo>.service`, y que deje
      `RESPALDO_OK … operacion=check`.
   7. **Prueba de restauración por isla hacia base desechable**:
      `sudo systemctl start hefesto-restauracion@<slug>.service` y
      `cat /var/lib/hefesto-estado/<slug>/restauracion.json`. Postgres (calify, control): `exactos=<n>` > 0,
      conteos por tabla iguales al manifiesto de la instantánea. MariaDB (portal): solo `minimo` (limitación
      documentada). Coolify y Supabase, a mano: `respaldo restaurar-prueba <repo> --conservar`, `pg_restore` en un
      contenedor desechable `respaldos-manual-<repo>` sin red, de la **misma imagen y versión** que producción (Supabase
      crea sus roles al iniciar), contar con la consulta `CONTEOS_SQL` y comparar con `<dump>.conteos.tsv`, borrar el
      contenedor y el directorio.
   8. **Criterio de verde**: todos los repos con snapshot de menos de 26 h (`respaldo estado`), `check` OK,
      `make respaldo-restaurar-prueba REPO=<repo> VIA=vpn` con `RESTAURACION_OK` para cada uno,
      `hefesto-restauracion` OK en las tres islas con `exactos` > 0 donde hay Postgres, y la restauración manual de
      Coolify y Supabase con conteos iguales. Cualquier diferencia = **no** verde: se investiga antes de seguir.
      Anotar el tiempo (RTO medido).

Archivo `tests/respaldos-encender.bats`:

```bash
#!/usr/bin/env bats
# IC-01: Contabo sirve islas en producción, así que sus respaldos quedan encendidos en la configuración. El encendido
# real lo decide César con la compuerta `make respaldos-listo`, que no descifra nada.
bats_require_minimum_version 1.5.0
load ayudante

GV="$RAIZ/group_vars/contabo/vars.yml"
LISTO="$RAIZ/scripts/respaldos-listo.py"
E='ENC[AES256_GCM,data:SECRETOFALSO,iv:x,tag:y,type:str]'

setup() {
  RZ="$BATS_TEST_TMPDIR/raiz"
  mkdir -p "$RZ/group_vars/contabo" "$RZ/islas" "$BATS_TEST_TMPDIR/bin"
  cat > "$RZ/group_vars/contabo/vars.yml" <<'EOF'
islas_activo: true
respaldos_activo: true
respaldos_cuenta_islas: hefesto
respaldos_supabase_uuid: a1b2c3d4e5f6
respaldos_r2_bucket_lock_dias: 30
respaldos_repos_adicionales:
  - {nombre: coolify, cuenta: hefesto}
  - {nombre: supabase, cuenta: hefesto}
EOF
  printf 'slug: portal\nuid: 2101\nrespaldo:\n  plan: intermedio\n' > "$RZ/islas/portal.yml"
  printf 'slug: web\nuid: 2109\n' > "$RZ/islas/web.yml"
  printf 'portal: {uid: 2101}\n' > "$RZ/islas/_asignaciones.yml"
  cat > "$RZ/group_vars/contabo/secretos.sops.yaml" <<EOF
respaldos_r2_endpoint: $E
respaldos_r2_bucket: $E
respaldos_r2_access_key_id: $E
respaldos_r2_secret_access_key: $E
respaldos_r2_cuentas:
  hefesto:
    endpoint: $E
    bucket: $E
    access_key_id: $E
    secret_access_key: $E
respaldos_restic_claves:
  servidor: $E
  isla-portal: $E
  coolify: $E
  supabase: $E
sops:
  version: 3.9.0
EOF
  # sops nunca se llama: si se llamara, deja la marca.
  printf '#!/usr/bin/env bash\ntouch "%s/sops-llamado"\nexit 1\n' "$BATS_TEST_TMPDIR" > "$BATS_TEST_TMPDIR/bin/sops"
  chmod +x "$BATS_TEST_TMPDIR/bin/sops"
  export PATH="$BATS_TEST_TMPDIR/bin:$PATH"
}

listo() { python3 "$LISTO" --raiz "$RZ" --servidor contabo; }
quitar_clave() { python3 - "$RZ/group_vars/contabo/secretos.sops.yaml" "$1" <<'PY'
import sys, yaml
f, ruta = sys.argv[1], sys.argv[2].split(".")
d = yaml.safe_load(open(f))
x = d
for k in ruta[:-1]:
    x = x[k]
del x[ruta[-1]]
yaml.safe_dump(d, open(f, "w"), sort_keys=False)
PY
}
poner_var() { printf '%s\n' "$1" >> "$RZ/group_vars/contabo/vars.yml"; }

@test "contabo: con islas activas los respaldos están encendidos (y la restauración mensual también); solo en Contabo" {
  python3 - "$RAIZ/roles/respaldos/defaults/main.yml" "$GV" <<'PY'
import sys, yaml
d = {**(yaml.safe_load(open(sys.argv[1])) or {}), **(yaml.safe_load(open(sys.argv[2])) or {})}
assert d.get("islas_activo") is True
assert d["respaldos_activo"] is True, "Contabo sirve islas en producción sin respaldos"
assert d["respaldos_restaurar_activo"] is True
PY
  grep -qx 'respaldos_activo: false' "$RAIZ/roles/respaldos/defaults/main.yml"
  run grep -rlx 'respaldos_activo: true' "$RAIZ/group_vars" "$RAIZ/inventario"
  [ "$output" = "$GV" ]
  grep -qF 'decisión de César' "$GV"
  grep -qF 'make respaldos-listo' "$GV"
}

@test "listo: todo cargado → LISTO con los repos esperados, sale 0, sin valores ni sops" {
  run listo
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "${lines[-1]}" = "LISTO repos=4" ]
  run ! grep -q SECRETOFALSO <<<"$output"
  [ ! -e "$BATS_TEST_TMPDIR/sops-llamado" ]
}

@test "listo: falta la clave restic de servidor → FALTA y sale 1" {
  quitar_clave respaldos_restic_claves.servidor
  run listo
  [ "$status" -eq 1 ]
  [[ "$output" == *"FALTA respaldos_restic_claves.servidor"* ]]
  [ "${lines[-1]}" = "NO_LISTO faltan=1" ]
}

@test "listo: una isla con respaldo sin su clave; la isla sin respaldo no pide nada" {
  quitar_clave respaldos_restic_claves.isla-portal
  run listo
  [ "$status" -eq 1 ]
  [[ "$output" == *"FALTA respaldos_restic_claves.isla-portal"* ]]
  run ! grep -q 'isla-web' <<<"$output"
}

@test "listo: falta la cuenta principal de R2 (la usa servidor) o un campo de la cuenta hefesto" {
  quitar_clave respaldos_r2_endpoint
  quitar_clave respaldos_r2_cuentas.hefesto.secret_access_key
  run listo
  [ "$status" -eq 1 ]
  [[ "$output" == *"FALTA respaldos_r2_endpoint"* ]]
  [[ "$output" == *"FALTA respaldos_r2_cuentas.hefesto.secret_access_key"* ]]
  [ "${lines[-1]}" = "NO_LISTO faltan=2" ]
}

@test "listo: uuid de Supabase PENDIENTE, sin Bucket Lock o respaldos apagados → FALTA cada uno" {
  poner_var 'respaldos_supabase_uuid: PENDIENTE'
  poner_var 'respaldos_r2_bucket_lock_dias: 0'
  poner_var 'respaldos_activo: false'
  run listo
  [ "$status" -eq 1 ]
  [[ "$output" == *"FALTA respaldos_supabase_uuid"* ]]
  [[ "$output" == *"FALTA respaldos_r2_bucket_lock_dias>=30 o respaldos_copia_offline"* ]]
  [[ "$output" == *"FALTA respaldos_activo: true"* ]]
}

@test "listo: la copia offline reemplaza al lock" {
  poner_var 'respaldos_r2_bucket_lock_dias: 0'
  poner_var 'respaldos_copia_offline: true'
  run listo
  [ "$status" -eq 0 ]
}

@test "listo: un valor sin cifrar en el archivo de sops se reporta sin mostrarlo" {
  sed -i 's/^respaldos_r2_bucket: .*/respaldos_r2_bucket: bucket-en-claro-NOMOSTRAR/' "$RZ/group_vars/contabo/secretos.sops.yaml"
  run listo
  [ "$status" -eq 1 ]
  [[ "$output" == *"FALTA respaldos_r2_bucket (sin cifrar)"* ]]
  run ! grep -q NOMOSTRAR <<<"$output"
}

@test "listo: argumentos inválidos o servidor inexistente → salida 2" {
  run python3 "$LISTO" --raiz "$RZ" --servidor noexiste
  [ "$status" -eq 2 ]
  run python3 "$LISTO"
  [ "$status" -eq 2 ]
}

@test "Makefile: objetivo respaldos-listo con el servidor elegido" {
  grep -qE '^respaldos-listo:' "$RAIZ/Makefile"
  grep -qF 'python3 scripts/respaldos-listo.py --raiz . --servidor $(SERVIDOR)' "$RAIZ/Makefile"
}

@test "README: runbook de encendido con decisión de César, primer respaldo manual, check, restauración y criterio de verde" {
  s=$(awk '/^### Encender en producción \(Contabo\)/{p=1; next} p && /^##/{exit} p' "$RAIZ/README.md")
  [ -n "$s" ]
  for t in 'Encender en producción = decisión de César.' 'make respaldos-listo' "--skip-tags respaldos" \
    'make respaldo-ahora REPO=' 'respaldo-check@' 'hefesto-restauracion@' 'exactos' 'respaldos-manual-' \
    'misma imagen y versión' 'Criterio de verde' 'make respaldo-clave REPO=servidor' 'wrangler r2 bucket lock list' \
    'make respaldo-restaurar-prueba REPO='; do
    grep -qF -- "$t" <<<"$s" || { echo "falta: $t"; false; }
  done
}
```

Verificación:

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 4 --rojo 'PATH=/usr/bin:$PATH bats tests/respaldos-encender.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 4 'PATH=/usr/bin:$PATH bats tests/respaldos-encender.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 4 'python3 scripts/respaldos-listo.py --raiz . --servidor contabo; test $? -eq 1'`
  → 0. Hoy faltan la cuenta principal, la clave `servidor` y el uuid. Queda registrado como evidencia de que la
  compuerta está cerrada.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender 4 'uvx ruff check scripts/respaldos-listo.py'` → 0.

Commit: `respaldos: encendidos en la configuración de Contabo con compuerta respaldos-listo y runbook de encendido`.

## Tarea 5: lint, escáneres y suite del carril

Sin archivos nuevos. Corrige solo en archivos de este carril. Lo preexistente se anota con archivo:línea.

1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'uvx --from yamllint yamllint -s .'` → 0.
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'uvx --from ansible-lint ansible-lint roles/respaldos'` → 0.
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'make shellcheck && shellcheck tests/stubs/conteos-docker tests/stubs/respaldos-restic-nul'` → 0.
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'make secretos'` → `no leaks found`, 0.
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'PATH=/usr/bin:$PATH bats tests/respaldos-adicionales-contabo.bats tests/respaldos-inmutable.bats tests/respaldos-conteos.bats tests/respaldos-encender.bats tests/respaldos.bats tests/respaldos-rol.bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats tests/isla-calify.bats tests/verificadores-servidor.bats'` → 0.
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'red-team-fuzzer .'` → 0 (1 = hallazgo alto: corregir).
7. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender final 'universal-pattern-detector --with-semgrep .'` → 0 (1 = hallazgo alto: corregir).

Criterio: los siete en verde en `verificacion.txt`, más las verificaciones de las tareas 1 a 4. Antes de cerrar,
`grep -n CARGA_MAX .superpowers/minimax/respaldos-encender/verificacion.txt` debe estar vacío.

## Fuera de alcance

- `make apply`, `make check` o cualquier ejecución contra Contabo. Encender en producción es decisión de César.
- Cambios en `group_vars/*/secretos.sops.yaml`: los valores (cuenta principal de R2, clave `servidor`, uuid real de
  Supabase si fuera secreto, que no lo es) los carga César. Activar el Bucket Lock en la cuenta de Cloudflare: César.
- Implementar la copia pull-only (`respaldos_copia_offline`) o mover el prune a otra máquina (justificado en la Tarea 2).
- Restauración automática semanal de `coolify` y `supabase` (`hefesto-restauracion` es por isla). Queda manual en el
  runbook, con manifiesto de conteos.
- Conteos exactos para MariaDB/MySQL (portal): sin instantánea compartida no hay conteo exacto consistente.
- Calify real, `islas-runner-off`, IC-02 (`rotar-vpn.sh`) y el resto de hallazgos de la auditoría.
- Cambiar el default del rol `respaldos_activo: false` o la plantilla de servidores dedicados.

PLAN_LISTO
