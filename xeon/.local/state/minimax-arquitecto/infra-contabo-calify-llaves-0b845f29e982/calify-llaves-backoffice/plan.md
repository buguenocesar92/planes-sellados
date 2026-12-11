# calify-llaves-backoffice: llave de datos propia y APP_KEY del backoffice como archivos de secretos de la isla calify (fase 1; fase 2 aparte)

Base: `dd70254` (punta de `origin/main`, merge de #95). HEAD esperado al empezar: `dd70254` más el commit de la
Tarea 0 (lo hace el arquitecto antes del constructor). Rama `feature/calify-llaves-backoffice` (worktree
`/home/cesar/ai-worktrees/infra-contabo-calify-llaves`), PR nuevo contra `main` de `Hefesto-spa/infra-contabo`.

> **Zona sensible: sí.** Llaves de cifrado de datos de salud (Ley 21.719, datos sensibles) y la APP_KEY del panel de
> administración de calify; toca `secretos_archivos` y mueve la línea base de los secretos de Contabo.

Sin Docker (no hay sección «Docker permitido»). El constructor **nunca** toca `group_vars/contabo/secretos.sops.yaml`
ni lo descifra: lo hace el arquitecto en la Tarea 0.

**Depende de (antes del apply en Contabo, no del merge):** en `develop` de `calify-fit-api` tienen que estar fusionados
`separar-llaves-backoffice` (plan `/home/cesar/ai-worktrees/calify-fit-api-llaves/.superpowers/minimax/separar-llaves-backoffice/plan.md`,
su Tarea 4 monta los tres archivos nuevos) y `aislar-backoffice-de-api` (la Tarea 4 de ese plan depende de él).

## Diagnóstico

- Lo que pide el plan de la app (Tarea 4 y «Orden de despliegue», `separar-llaves-backoffice/plan.md:709-848`): el
  compose endurecido monta `${ISLA_SECRETOS}/app/data_encryption_key`, `${ISLA_SECRETOS}/app/data_encryption_previous_keys`
  (api, backoffice, worker y scheduler) y `${ISLA_SECRETOS}/backoffice/app_key` (solo el backoffice).
  `SecretosDeArchivo` (`app/Support/Despliegue/SecretosDeArchivo.php:41-49` de la app) **falla cerrado** si un
  `*_FILE` apunta a un archivo que falta o está vacío: los tres tienen que existir antes del primer `compose up` con esa
  rama (paso 0 del orden de despliegue).
- Isla calify en `group_vars/contabo/vars.yml:159-237`: `secretos_requeridos` en `:201-203` (11 variables) y
  `secretos_archivos` en `:206-225` (consumidores `app` 82:82, `db`, `redis`, `gateway`, `cloudflared`; la sintaxis
  es `archivos: {<archivo>: <VARIABLE de sops>}`, y una variable puede alimentar dos archivos, como
  `db_password: DB_PASSWORD` en `app` y en `db`). El ejemplo `docs/islas-calify-ejemplo.yml:47-71` tiene el mismo
  bloque y `tests/isla-calify.bats:272-282` exige que `secretos_requeridos` y `secretos_archivos` sean idénticos en los
  dos.
- Contrato del rol islas (`roles/islas/tasks/validar.yml:496-534`): cada consumidor tiene **exactamente** las claves
  `archivos,gid,uid` (o con `modo`) (`:503`); nombres de archivo `^[a-z][a-z0-9_]{0,63}$`, variables
  `^[A-Z][A-Z0-9_]{0,63}$`. `:566-592` falla si una VARIABLE nombrada por un archivo falta en sops o está vacía (mensaje
  fijo, solo nombres).
- **El `.env` de la isla lleva todo secreto de sops que no vaya a un archivo** (`roles/islas/templates/app.env.j2:43-50`:
  `propios` = `islas_secretos.<slug>` menos las variables archivadas). Por eso una variable de sops que no está en
  ningún archivo termina en el `.env` (y `tests/isla-calify.bats:93-99` exige que el `.env` no traiga ningún secreto).
  Consecuencia: si la Tarea 0 genera `APP_KEY_BACKOFFICE` y la fase 1 no la mapea a un archivo, la llave del panel cae en
  el `.env`. La fase 1 la deja en un archivo que el compose no monta (`backoffice/app_key_siguiente`).
- Archivos sobrantes: `roles/islas/tasks/secretos-archivo.yml:48-60` borra todo archivo de la carpeta de la isla que ya
  no se declara (minimización). La fase 2 se apoya en eso para retirar `app_key_siguiente`.
- **Decisión de fases: dos PRs, este con la fase 1 y la «Tarea F2» aparte en este mismo documento.**
  - Una variable de fase en la entrada no cabe en el contrato: el consumidor no admite otras claves (`validar.yml:503`)
    y una clave nueva de isla obliga a cambiar el rol islas, que es compartido por todas las islas (portal, control,
    cotizador), para una transición que ocurre una sola vez. Más superficie en zona sensible por un interruptor que
    después sobra.
  - La fase 2 es un cambio de una línea en dos YAML (`app_key: APP_KEY_BACKOFFICE` y quitar `app_key_siguiente`), con
    sus tests, y no toca sops (la llave ya está desde la Tarea 0). Se construye y se mergea después de que
    `calify:recifrar-datos` salga 0, cuando el arquitecto lo confirme.
- Formato de las llaves: `scripts/isla-secretos.sh:6,15-16` (`--formato app_key` = `base64:` + 32 bytes en base64,
  `:54`; uso `isla-secretos.sh [--formato F] <slug> [VARIABLE…]`; el servidor sale de `SERVIDOR`, contabo por omisión,
  `scripts/servidor.sh:6`). Equivalente: `make isla-secretos ISLA=calify VARIABLES="…" FORMATO=app_key`
  (`Makefile:261-266`). Idempotente: si la variable ya existe no la toca.
- Formato comprobable sin descifrar: sops cifra con AES-GCM y el dato cifrado mide lo mismo que el valor; una app_key
  mide 51 bytes (`base64:` + 44). La `APP_KEY` actual de calify mide 51 (comprobado leyendo solo el largo del cifrado).
  El test de la Tarea 2 usa eso.
- Línea base de los secretos: `tests/multi-servidor.bats:13-15` (`BASE_SECRETOS=69c42b0`) y el comentario del test
  `:173-174`. `comparar_secretos` (`:40-55`) compara por clave de primer nivel, así que sumar variables dentro de
  `islas_secretos` cambia `islas_secretos` y hace fallar «byte a byte» hasta mover la base.
  **Hallazgo: `origin/main` ya está rojo en ese test** (comprobado en la prueba en seco, antes de cualquier cambio):
  `480b7b1` (PR #95, «Carga COMPOSER_GH_TOKEN de la isla calify») cambió el sops sin mover `BASE_SECRETOS`. Mover la base
  al commit de la Tarea 0 lo absorbe; el comentario lo dice explícitamente.
- Política de rotación: `tests/rotacion-doc.bats:26-50` exige una fila en `docs/rotacion-secretos.md` por cada secreto
  requerido del ejemplo de calify: la Tarea 1 suma `DATA_ENCRYPTION_KEY` y `APP_KEY_BACKOFFICE`.
- **Fuera de este PR pero bloquea el primer up con la rama de la app** (no lo arregla este plan): el compose de la app
  monta también `app/resend_api_key` (lo exige el test de la app, `LlavesEnElComposeTest`, «el backoffice conserva los
  demás secretos»), y Contabo no lo declara en `secretos_archivos` (`RESEND_API_KEY` está en sops y hoy viaja en el
  `.env`). Igual `COMPOSER_GH_TOKEN` (PR #95) viaja en el `.env`. El arquitecto lo comprueba con el comando de
  «Final remoto» antes del apply (lista de `secrets:` del compose contra los archivos del render) y lo reporta al
  carril de correo de calify.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es inventario (YAML) y tests; el rol islas no cambia.

## Prerrequisitos

- La Tarea 0 (arquitecto) commiteada en la rama antes de lanzar al constructor.
- Para el apply (no para el merge): los dos PRs de `calify-fit-api` en `develop` y la etiqueta a desplegar los contiene.

## Tarea 0 (solo el arquitecto, antes del constructor)

En `/home/cesar/ai-worktrees/infra-contabo-calify-llaves`, con la clave age de trabajo cargada (nunca se imprime un
valor; el script lo pasa por stdin a `sops set`):

1. `env -C /home/cesar/ai-worktrees/infra-contabo-calify-llaves SERVIDOR=contabo scripts/isla-secretos.sh --formato app_key calify DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE`
   → «Secretos de calify (contabo): generados DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE … (cifrados; no se muestran)».
2. `git -C /home/cesar/ai-worktrees/infra-contabo-calify-llaves -c core.fsmonitor=false commit --only -m "calify: genera DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE (formato app_key) para separar las llaves del backoffice" -- group_vars/contabo/secretos.sops.yaml`
   (el mensaje empieza EXACTAMENTE así: la Tarea 2 lo busca con `--grep`).
3. César guarda copia de `DATA_ENCRYPTION_KEY` en Vaultwarden (sin ella, lo cifrado con esa llave no se recupera de un respaldo).
4. `git -C … diff --stat HEAD~1 -- group_vars/contabo/secretos.sops.yaml` → solo ese archivo.

## Tarea 1: fase 1: tres archivos nuevos en `secretos_archivos` de calify (inventario, ejemplo, runbook y rotación)

Antes de empezar: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 1 'test "$(git log -1 --format=%s -- group_vars/contabo/secretos.sops.yaml)" != "" && git log -1 --format=%s -- group_vars/contabo/secretos.sops.yaml | grep -q "^calify: genera DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE"'` → 0.
Si da ≠ 0, falta la Tarea 0: el constructor se detiene y lo escribe en `bloqueo.md` (nunca toca el sops).

1. Tests (rojo): aplicar con `python3 - . <<'PY'` este script sobre `tests/isla-calify.bats` (reemplazos exactos con
   `assert count == 1`): la lista del compose pasa a 18 archivos más el de espera de la fase 1, `secretos()` suma las
   dos llaves, el consumidor `backoffice` 82:82, qué variable alimenta cada llave, los 13 secretos requeridos, y un test
   nuevo que corre las tareas reales de `roles/islas/tasks/secretos-archivo.yml` con el inventario de Contabo y exige
   cada archivo del compose presente y no vacío (con el contenido de la fase 1) y ninguna llave en el `.env`.

```python
import sys
raiz = sys.argv[1]
p = f"{raiz}/tests/isla-calify.bats"
s = open(p, encoding="utf-8").read()


def rep(viejo, nuevo):
    global s
    assert s.count(viejo) == 1, (viejo[:70], s.count(viejo))
    s = s.replace(viejo, nuevo)


rep('''# Los 15 archivos de `secrets:` del compose endurecido de calify-fit-api (rama feature/codex-calify-integracion,
# docker-compose.endurecido.yml:477-520; comprobado con `docker compose config --format json` el 2026-11-14).
COMPOSE_SECRETOS='app/app_key app/aws_access_key_id app/aws_secret_access_key app/db_password app/gw_session_secret app/gw_upstream_secret app/redis_password cloudflared/tunnel_token db/db_admin_password db/db_password gateway/key_secret gateway/redis_password gateway/session_secret gateway/upstream_secret redis/redis_password'
''', '''# Los 18 archivos de `secrets:` del compose endurecido de calify-fit-api: los 15 de la rama
# feature/codex-calify-integracion (docker-compose.endurecido.yml:477-520; `docker compose config --format json` el
# 2026-11-14) más los 3 de separar-llaves-backoffice (Tarea 4 del plan de calify-fit-api: app/data_encryption_key,
# app/data_encryption_previous_keys y backoffice/app_key).
COMPOSE_SECRETOS='app/app_key app/aws_access_key_id app/aws_secret_access_key app/data_encryption_key app/data_encryption_previous_keys app/db_password app/gw_session_secret app/gw_upstream_secret app/redis_password backoffice/app_key cloudflared/tunnel_token db/db_admin_password db/db_password gateway/key_secret gateway/redis_password gateway/session_secret gateway/upstream_secret redis/redis_password'
# Fase 1 de las llaves del backoffice: la APP_KEY propia espera en un archivo que el compose no monta.
FASE1_EXTRA='backoffice/app_key_siguiente'
''')
rep('''    GHCR_READ_TOKEN: ("gh" + $r)})}'
}''', '''    GHCR_READ_TOKEN: ("gh" + $r), DATA_ENCRYPTION_KEY: ("de" + $r), APP_KEY_BACKOFFICE: ("kb" + $r)})}'
}''')
rep('''@test "ejemplo calify: los archivos de secretos son EXACTAMENTE los 15 que monta el compose endurecido" {
  local e lista falta
  e=$(real)
  lista=$(jq -r '.[0].secretos_archivos | to_entries[] | .key as $c | .value.archivos | keys[] | "\\($c)/\\(.)"' \\
    <<<"$e" | sort | paste -sd' ')
  for falta in $COMPOSE_SECRETOS; do
    [[ " $lista " == *" $falta "* ]] || { echo "FALTA_SECRETO $falta"; false; }
  done
  [ "$lista" = "$COMPOSE_SECRETOS" ] || { echo "SOBRA_SECRETO: $lista"; false; }''',
'''@test "ejemplo calify: los archivos de secretos son EXACTAMENTE los 18 que monta el compose endurecido (más la llave en espera de la fase 1)" {
  local e lista falta
  e=$(real)
  lista=$(jq -r '.[0].secretos_archivos | to_entries[] | .key as $c | .value.archivos | keys[] | "\\($c)/\\(.)"' \\
    <<<"$e" | sort | paste -sd' ')
  for falta in $COMPOSE_SECRETOS; do
    [[ " $lista " == *" $falta "* ]] || { echo "FALTA_SECRETO $falta"; false; }
  done
  [ "$lista" = "$(printf '%s\\n' $COMPOSE_SECRETOS $FASE1_EXTRA | sort | paste -sd' ')" ] ||
    { echo "SOBRA_SECRETO: $lista"; false; }''')
rep('''    "app=82:82:0400 cloudflared=65532:65532:0400 db=70:70:0400 gateway=65532:1000:0440 redis=999:1000:0400" ]''',
    '''    "app=82:82:0400 backoffice=82:82:0400 cloudflared=65532:65532:0400 db=70:70:0400 gateway=65532:1000:0440 redis=999:1000:0400" ]''')
rep('''    "GW_SESSION_SECRET GW_SESSION_SECRET GW_UPSTREAM_SECRET GW_UPSTREAM_SECRET DB_PASSWORD DB_PASSWORD" ]
''', '''    "GW_SESSION_SECRET GW_SESSION_SECRET GW_UPSTREAM_SECRET GW_UPSTREAM_SECRET DB_PASSWORD DB_PASSWORD" ]
  # Llaves (separar-llaves-backoffice): la anterior de datos es la APP_KEY de hoy, sin copia; fase 1: el backoffice
  # sigue con la APP_KEY de la api y la propia espera en app_key_siguiente.
  [ "$(jq -r '.[0].secretos_archivos as $s | [$s.app.archivos.app_key, $s.app.archivos.data_encryption_previous_keys,
    $s.backoffice.archivos.app_key, $s.app.archivos.data_encryption_key, $s.backoffice.archivos.app_key_siguiente]
    | join(" ")' <<<"$e")" = "APP_KEY APP_KEY APP_KEY DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE" ]
''')
rep('''@test "ejemplo calify: si falta uno de los 11 secretos en sops o está vacío, falla con mensaje fijo y sin valores" {
  local v
  for v in APP_KEY DB_ADMIN_PASSWORD GW_SESSION_SECRET CLOUDFLARED_TUNNEL_TOKEN; do''',
    '''@test "ejemplo calify: si falta uno de los 13 secretos en sops o está vacío, falla con mensaje fijo y sin valores" {
  local v
  for v in APP_KEY DB_ADMIN_PASSWORD GW_SESSION_SECRET CLOUDFLARED_TUNNEL_TOKEN DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE; do''')

ancla = '''@test "contabo: portal, control y calify pasan juntas la validación del rol islas; sin AWS_* en sops, no" {'''
nuevo = '''@test "contabo: fase 1 de las llaves del backoffice: los 3 archivos nuevos existen y no están vacíos antes del primer up" {
  # SecretosDeArchivo de calify-fit-api falla cerrado si falta un *_FILE o está vacío: las tareas reales del rol
  # (secretos-archivo.yml) escriben, con lo del inventario, todo lo que monta el compose.
  local c d u g grupo mis f
  c=$(contabo_calify)
  [ -n "$c" ] || { echo "falta la isla calify en islas_lista de $CONTABO"; false; }
  d="$BATS_TEST_TMPDIR/secretos"
  u=$(id -u)
  g=$(id -g)
  grupo=$(id -gn)
  # Un elemento por archivo declarado, como islas_secretos_archivos_todos, con el usuario del test de dueño.
  mis=$(jq -c --argjson u "$u" --argjson g "$g" '[.secretos_archivos | to_entries[] | .key as $c
    | .value.modo as $m | .value.archivos | to_entries[]
    | {slug: "calify", consumidor: $c, archivo: .key, variable: .value, uid: $u, gid: $g, modo: ($m // "0400")}]' <<<"$c")
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$I/tasks/secretos-archivo.yml" \\
    -e "{\\"isla\\": $c, \\"islas_secretos\\": $(secretos), \\"islas_mis_secretos\\": $mis}" \\
    -e "islas_secretos_dir=$d" -e "islas_usuario=$grupo" -e "islas_secretos_dueno=$(id -un)" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" != *"$RELLENO"* ]]
  for f in $COMPOSE_SECRETOS; do
    [ -s "$d/calify/$f" ] || { echo "FALTA_O_VACIO $f"; false; }
  done
  [ "$(cat "$d/calify/app/data_encryption_key")" = "de$RELLENO" ]
  # Fase 1: la llave anterior de datos y la APP_KEY del backoffice son la APP_KEY de la api.
  [ "$(cat "$d/calify/app/data_encryption_previous_keys")" = "k$RELLENO" ]
  [ "$(cat "$d/calify/backoffice/app_key")" = "k$RELLENO" ]
  [ "$(cat "$d/calify/backoffice/app_key_siguiente")" = "kb$RELLENO" ]
  [ "$(stat -c '%a' "$d/calify/backoffice/app_key")" = 400 ]
  [ "$(stat -c '%a' "$d/calify/app/data_encryption_key")" = 400 ]
  # Ninguna llave va al .env de la isla.
  renderizar "$I/templates/app.env.j2" "$BATS_TEST_TMPDIR/env" -e "@$I/defaults/main.yml" -e "@$I/vars/main.yml" \\
    -e "{\\"isla\\": $c, \\"islas_lista\\": [$c], \\"islas_secretos\\": $(secretos)}" \\
    -e islas_home=/srv/islas/calify -i localhost,
  run grep -cE '^(DATA_ENCRYPTION_KEY|APP_KEY_BACKOFFICE|APP_KEY)=' "$BATS_TEST_TMPDIR/env"
  [ "$output" = 0 ]
  [ "$(grep -cE "(de|kb|k)$RELLENO" "$BATS_TEST_TMPDIR/env")" -eq 0 ]
}

'''
rep(ancla, nuevo + ancla)
open(p, "w", encoding="utf-8").write(s)
```

2. Código (verde): aplicar con `python3 - . <<'PY'` (mismo bloque en `group_vars/contabo/vars.yml` y
   `docs/islas-calify-ejemplo.yml`; cantidades del runbook; dos filas en `docs/rotacion-secretos.md`):

```python
import sys
raiz = sys.argv[1]


def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


# Inventario y ejemplo con el mismo bloque: tests/isla-calify.bats («contabo: calify alineada con el ejemplo…») exige
# secretos_requeridos y secretos_archivos idénticos en los dos.
for ruta in ("group_vars/contabo/vars.yml", "docs/islas-calify-ejemplo.yml"):
    reemplazar(ruta, '''    secretos_requeridos: [APP_KEY, DB_PASSWORD, DB_ADMIN_PASSWORD, REDIS_PASSWORD, GW_REDIS_PASSWORD,
                          GW_UPSTREAM_SECRET, GW_SESSION_SECRET, GW_KEY_SECRET, AWS_ACCESS_KEY_ID,
                          AWS_SECRET_ACCESS_KEY, CLOUDFLARED_TUNNEL_TOKEN]
''', '''    # DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE: formato app_key («base64:» + 32 bytes), generadas con
    # make isla-secretos ISLA=calify VARIABLES="DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE" FORMATO=app_key.
    secretos_requeridos: [APP_KEY, DB_PASSWORD, DB_ADMIN_PASSWORD, REDIS_PASSWORD, GW_REDIS_PASSWORD,
                          GW_UPSTREAM_SECRET, GW_SESSION_SECRET, GW_KEY_SECRET, AWS_ACCESS_KEY_ID,
                          AWS_SECRET_ACCESS_KEY, CLOUDFLARED_TUNNEL_TOKEN, DATA_ENCRYPTION_KEY, APP_KEY_BACKOFFICE]
''')
    reemplazar(ruta, '''        archivos: {app_key: APP_KEY, db_password: DB_PASSWORD, redis_password: REDIS_PASSWORD,
                   aws_access_key_id: AWS_ACCESS_KEY_ID, aws_secret_access_key: AWS_SECRET_ACCESS_KEY,
                   gw_upstream_secret: GW_UPSTREAM_SECRET, gw_session_secret: GW_SESSION_SECRET}
''', '''        # data_encryption_key: llave de datos propia (cifrado de columnas y huellas), la MISMA en los cuatro
        # servicios. data_encryption_previous_keys: la APP_KEY de hoy (mismo valor de sops, sin copia) mientras
        # calify:recifrar-datos migra lo cifrado y la bitácora tenga huellas viejas; se retira con el compose.
        archivos: {app_key: APP_KEY, db_password: DB_PASSWORD, redis_password: REDIS_PASSWORD,
                   aws_access_key_id: AWS_ACCESS_KEY_ID, aws_secret_access_key: AWS_SECRET_ACCESS_KEY,
                   gw_upstream_secret: GW_UPSTREAM_SECRET, gw_session_secret: GW_SESSION_SECRET,
                   data_encryption_key: DATA_ENCRYPTION_KEY, data_encryption_previous_keys: APP_KEY}
      # backoffice (82:82, el mismo www-data): APP_KEY propia del panel. FASE 1 (este cambio): app_key ← APP_KEY, el
      # mismo valor que app/app_key, porque los datos se recifran primero; la llave nueva espera en app_key_siguiente
      # (el compose no la monta; así no cae en el .env). FASE 2 (después de que calify:recifrar-datos salga 0):
      # app_key ← APP_KEY_BACKOFFICE y se quita app_key_siguiente (el rol borra el archivo que deja de declararse).
      backoffice:
        uid: 82
        gid: 82
        archivos: {app_key: APP_KEY, app_key_siguiente: APP_KEY_BACKOFFICE}
''')

# Runbook: cantidades de archivos y de secretos.
RB = "docs/runbook-isla-calify.md"
reemplazar(RB, '''calify-db`, usuario 70:70) y monta exactamente los 15 archivos de `secretos_archivos` del ejemplo''',
           '''calify-db`, usuario 70:70) y monta exactamente 18 de los archivos de `secretos_archivos` del ejemplo (en la
  fase 1 de las llaves del backoffice hay uno más, `backoffice/app_key_siguiente`, que el compose no monta)''')
reemplazar(RB, '''falla con un mensaje fijo (solo nombres) si falta o está vacío alguno de los 11 secretos, o si''',
           '''falla con un mensaje fijo (solo nombres) si falta o está vacío alguno de los 13 secretos, o si''')
reemplazar(RB, '''- En el servidor, `sudo ls -ln /var/lib/islas-secretos/calify/*/` muestra 15 archivos: los de `gateway/` en 0440''',
           '''- En el servidor, `sudo ls -ln /var/lib/islas-secretos/calify/*/` muestra 19 archivos (18 en la fase 2 de las
  llaves del backoffice; `backoffice/` es del mismo uid que `app/`): los de `gateway/` en 0440''')

# Política de rotación: una fila por secreto requerido del ejemplo (tests/rotacion-doc.bats).
reemplazar("docs/rotacion-secretos.md", '''| Clave restic de la isla `isla-<slug>` |''', '''| DATA_ENCRYPTION_KEY | solo ante incidente | Ruta: `islas_secretos.<slug>.DATA_ENCRYPTION_KEY` (formato `base64:` de 32 bytes, `make isla-secretos ISLA=<slug> VARIABLES=DATA_ENCRYPTION_KEY FORMATO=app_key`); consumidor: `app` (`data_encryption_key`, la misma en api, backoffice, worker y scheduler); rotación: la llave vigente pasa a `data_encryption_previous_keys` (su VARIABLE en `secretos_archivos`), valor nuevo en sops → apply → redesplegar → `php artisan calify:recifrar-datos` en `api` hasta que salga 0; reinicio: no (hay que redesplegar); verificación: `calify:recifrar-datos --simular` sin ilegibles; rollback: la anterior vuelve como vigente mientras siga en `data_encryption_previous_keys`. DESTRUCTIVO: sin la llave anterior configurada, lo cifrado con ella (datos de salud) no se descifra; copia en Vaultwarden antes de cambiarla | César | sin registro |
| APP_KEY_BACKOFFICE | NO VERIFICADO (sin periodicidad en el repo) | Ruta: `islas_secretos.<slug>.APP_KEY_BACKOFFICE` (formato `base64:` de 32 bytes); consumidor: `backoffice` (`app_key`; en la fase 1 de las llaves espera en `app_key_siguiente`); rotación: valor nuevo en sops (`--pegar --reemplazar` o `sops set --value-stdin`) → apply → redesplegar; reinicio: no (hay que redesplegar); efecto: se cierran las sesiones del panel; verificación: `make verificar ROL=islas VIA=vpn` + `isla-desplegar` + login al panel por la VPN; rollback: valor viejo en sops → apply → redesplegar | César | sin registro |
| Clave restic de la isla `isla-<slug>` |''')
```

Verificación:
- Rojo (solo el paso 1): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 1 --rojo '~/bin/carga-segura calify-llaves-backoffice-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'` → falla (`rojo=1`; 3 `not ok`: «EXACTAMENTE los 18…», «si falta uno de los 13…» y «fase 1 de las llaves…»).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 1 '~/bin/carga-segura calify-llaves-backoffice-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-secretos-archivo.bats tests/rotacion-doc.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 1 'yamllint -s group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 1 'test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "docs/islas-calify-ejemplo.yml docs/rotacion-secretos.md docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "calify: la llave de datos y la APP_KEY del backoffice llegan como archivos (fase 1: el backoffice sigue con la APP_KEY de la api hasta recifrar los datos), para que el primer up de separar-llaves-backoffice no falle cerrado" -- docs/islas-calify-ejemplo.yml docs/rotacion-secretos.md docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats`.

Prueba en seco: con solo el paso 1, `tests/isla-calify.bats` 3 `not ok` de 15; con el paso 2,
`tests/isla-calify.bats tests/islas-secretos-archivo.bats` 25/25 `ok`, `tests/rotacion-doc.bats` 6/6 `ok` (sin las
filas de rotación falla «la tabla cubre cada secreto requerido…»: por eso van en esta tarea) y yamllint 0.

## Tarea 2: las llaves en sops (por nombre y largo, sin descifrar) y la línea base de los secretos al commit de la Tarea 0

1. Test nuevo: aplicar con `python3 - . <<'PY'` (inserta en `tests/isla-calify.bats`, antes del test «contabo:
   portal, control y calify pasan juntas…»). Sale verde de inmediato si la Tarea 0 está hecha: es la guarda de que el
   sops tiene las dos llaves con formato app_key.

```python
import sys
raiz = sys.argv[1]
p = f"{raiz}/tests/isla-calify.bats"
s = open(p, encoding="utf-8").read()
ancla = '''@test "contabo: portal, control y calify pasan juntas la validación del rol islas; sin AWS_* en sops, no" {'''
assert s.count(ancla) == 1
nuevo = '''@test "contabo: sops trae DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE de calify con el largo de una app_key, sin descifrar" {
  # Solo nombres y el largo del texto cifrado: sops cifra con AES-GCM, así que el dato cifrado mide lo mismo que el
  # valor («base64:» + 44 caracteres = 51 bytes, como la APP_KEY de hoy). Nunca se descifra ni se imprime un valor.
  run python3 - "$RAIZ/group_vars/contabo/secretos.sops.yaml" <<'PY2'
import base64, re, sys, yaml
c = yaml.safe_load(open(sys.argv[1]))["islas_secretos"]["calify"]
for v in ("APP_KEY", "DATA_ENCRYPTION_KEY", "APP_KEY_BACKOFFICE"):
    m = re.fullmatch(r"ENC\\[AES256_GCM,data:([A-Za-z0-9+/=]+),iv:[^\\]]+,type:str\\]", str(c.get(v, "")))
    assert m, f"{v}: falta o no está cifrada"
    assert len(base64.b64decode(m.group(1))) == 51, f"{v}: no tiene el largo de una app_key"
print("ok")
PY2
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = ok ]
}

'''
open(p, "w", encoding="utf-8").write(s.replace(ancla, nuevo + ancla))
```

2. Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 2 --rojo '~/bin/carga-segura calify-llaves-backoffice-t2 -- env PATH=/usr/bin:$PATH bats -f "byte a byte" tests/multi-servidor.bats'` → falla (`rojo=1`): el sops cambió y la
   base sigue en `69c42b0`.
3. Código: mover `BASE_SECRETOS` al commit de la Tarea 0, calculado con `git log` (nunca a mano). Correr tal cual desde
   la raíz del worktree (`bash <<'SH' … SH`):

```bash
# Commit de la Tarea 0 (el último que toca el sops, con el mensaje fijo de la Tarea 0).
T0=$(git log -1 --abbrev=7 --format=%h --grep='^calify: genera DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE' -- group_vars/contabo/secretos.sops.yaml)
test -n "$T0" && test "$T0" = "$(git log -1 --abbrev=7 --format=%h -- group_vars/contabo/secretos.sops.yaml)" || { echo "falta la Tarea 0 o hay otro commit del sops después"; exit 1; }
python3 - "$T0" <<'PY'
import sys
t0 = sys.argv[1]
p = "tests/multi-servidor.bats"
s = open(p, encoding="utf-8").read()
a = '''# islas_secretos.calify.GHCR_READ_TOKEN; ninguna otra clave. La base pasa a ese commit (69c42b0).
BASE_SECRETOS=69c42b0
'''
b = f'''# islas_secretos.calify.GHCR_READ_TOKEN; ninguna otra clave. La base pasa a ese commit (69c42b0).
# 2026-12-06 (PR de calify-llaves-backoffice): suma islas_secretos.calify.DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE
# (formato app_key, generadas con make isla-secretos; plan separar-llaves-backoffice de calify-fit-api) e incluye
# islas_secretos.calify.COMPOSER_GH_TOKEN (480b7b1, PR #95, que no movió la base). La base pasa a ese commit ({t0}).
BASE_SECRETOS={t0}
'''
assert s.count(a) == 1
s = s.replace(a, b)
a = '''  # 69c42b0, que carga el token real de lectura de GHCR de calify. Ninguna otra clave cambió.
'''
b = f'''  # 69c42b0, que carga el token real de lectura de GHCR de calify. Ninguna otra clave cambió.
  # NUEVA LÍNEA BASE DE LOS SECRETOS (2026-12-06, PR de calify-llaves-backoffice): BASE_SECRETOS pasa de 69c42b0 a
  # {t0}: islas_secretos.calify suma DATA_ENCRYPTION_KEY y APP_KEY_BACKOFFICE y queda incluido COMPOSER_GH_TOKEN
  # (480b7b1, PR #95). Ninguna otra clave cambió.
'''
assert s.count(a) == 1
open(p, "w", encoding="utf-8").write(s.replace(a, b))
PY
```

Verificación:
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 2 '~/bin/carga-segura calify-llaves-backoffice-t2 -- env PATH=/usr/bin:$PATH bats tests/multi-servidor.bats tests/isla-calify.bats tests/rotacion-doc.bats tests/islas-secretos-archivo.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 2 'T0=$(git log -1 --abbrev=7 --format=%h -- group_vars/contabo/secretos.sops.yaml) && grep -qx "BASE_SECRETOS=$T0" tests/multi-servidor.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice 2 'test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "tests/isla-calify.bats tests/multi-servidor.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "multi-servidor: la línea base de los secretos pasa al commit que genera las llaves de calify (incluye COMPOSER_GH_TOKEN de #95, que no la había movido), y un test exige las dos llaves en sops con largo de app_key sin descifrar" -- tests/isla-calify.bats tests/multi-servidor.bats`.

Prueba en seco (con la Tarea 0 simulada en el worktree desechable: dos entradas cifradas copiadas por texto, sin
descifrar nada, y commit local): «byte a byte» `not ok` antes del paso 3; después, `multi-servidor.bats`,
`isla-calify.bats`, `rotacion-doc.bats` e `islas-secretos-archivo.bats` 51/51 `ok`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count dd70254..HEAD)" = 3 && test "$(git rev-list --count --merges dd70254..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice final '~/bin/carga-segura calify-llaves-backoffice-tf -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-secretos-archivo.bats tests/rotacion-doc.bats tests/multi-servidor.bats tests/islas.bats tests/islas-ghcr-login.bats tests/respaldos-rol.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice final 'yamllint -s . && make shellcheck'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice final 'universal-pattern-detector --with-semgrep .'` (solo mira `.php`/`.ts`/`.py`: aquí analiza
  0 archivos; la evidencia sustituta es la suite bats del job «Tests (bats)» y el job Lint).

### Final remoto (solo el arquitecto)

Tras empujar `feature/calify-llaves-backoffice` y abrir el PR contra `main`:

- `bash $S/verificar.sh calify-llaves-backoffice final 'P=$(gh pr list -R Hefesto-spa/infra-contabo --head feature/calify-llaves-backoffice --json number -q ".[0].number") && test -n "$P" && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh calify-llaves-backoffice final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/calify-llaves-backoffice --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && test "$(grep -cE "(^|[[:space:]])ok [0-9]+ (contabo: fase 1 de las llaves del backoffice|contabo: sops trae DATA_ENCRYPTION_KEY|ejemplo calify: los archivos de secretos son EXACTAMENTE los 18|ejemplo calify: si falta uno de los 13|los secretos y los peers de Contabo son byte a byte|la tabla cubre cada secreto requerido por el ejemplo)" <<<"$L")" = 6 && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

Antes del apply en Contabo (no del merge):
- En un checkout de `calify-fit-api` en la etiqueta a desplegar: `git merge-base --is-ancestor origin/bugfix/claude-separar-llaves-backoffice <etiqueta> && git merge-base --is-ancestor origin/bugfix/aislar-backoffice-de-api <etiqueta>` → 0 (o los merges equivalentes en `develop`).
- Archivos que monta el compose contra los que escribe el rol: `diff <(ISLA_SECRETOS=/s docker compose -f docker-compose.endurecido.yml config --format json | jq -r '.secrets[].file' | sed 's#^/s/##' | sort) <(python3 -c 'import json,sys,yaml; c=[i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"] if i["slug"]=="calify"][0]; print("\n".join(f"{k}/{a}" for k,v in c["secretos_archivos"].items() for a in v["archivos"]))' group_vars/contabo/vars.yml | sort)`
  → solo `> backoffice/app_key_siguiente` (fase 1). Cualquier `<` (p. ej. `app/resend_api_key`) bloquea el apply y se
  reporta: el primer up fallaría cerrado. (Lo corre el arquitecto donde haya Docker; no el constructor.)
- Después del `make apply TAGS=islas VIA=vpn`: `sudo find /var/lib/islas-secretos/calify -type f -empty | wc -l` → `0`
  y `sudo ls -ln /var/lib/islas-secretos/calify/backoffice/` → `app_key` y `app_key_siguiente`, 0400, dueño 300655441.
  Nunca `cat`.

## Tarea F2 (se construye después; plan mínimo aparte, mismo documento)

**No es parte de este PR.** Se construye en una rama nueva desde `main` (`feature/calify-llaves-backoffice-fase2`)
recién cuando el arquitecto registra que `php artisan calify:recifrar-datos` (contenedor `api` de calify, en Contabo)
salió 0 y `--simular` no cuenta ilegibles. Sin sops (la llave ya está desde la Tarea 0) ni línea base nueva.

1. Tests (rojo): aplicar con `python3 - . <<'PY'`:

```python
import sys
raiz = sys.argv[1]
p = f"{raiz}/tests/isla-calify.bats"
s = open(p, encoding="utf-8").read()


def rep(viejo, nuevo):
    global s
    assert s.count(viejo) == 1, (viejo[:70], s.count(viejo))
    s = s.replace(viejo, nuevo)


rep('''# Fase 1 de las llaves del backoffice: la APP_KEY propia espera en un archivo que el compose no monta.
FASE1_EXTRA='backoffice/app_key_siguiente'
''', '''# Fase 2 de las llaves del backoffice: ya no hay llave en espera (backoffice/app_key es la propia).
FASE1_EXTRA=''
''')
rep('''  # Llaves (separar-llaves-backoffice): la anterior de datos es la APP_KEY de hoy, sin copia; fase 1: el backoffice
  # sigue con la APP_KEY de la api y la propia espera en app_key_siguiente.
  [ "$(jq -r '.[0].secretos_archivos as $s | [$s.app.archivos.app_key, $s.app.archivos.data_encryption_previous_keys,
    $s.backoffice.archivos.app_key, $s.app.archivos.data_encryption_key, $s.backoffice.archivos.app_key_siguiente]
    | join(" ")' <<<"$e")" = "APP_KEY APP_KEY APP_KEY DATA_ENCRYPTION_KEY APP_KEY_BACKOFFICE" ]
''', '''  # Llaves (separar-llaves-backoffice): la anterior de datos es la APP_KEY de hoy, sin copia; fase 2: el backoffice
  # tiene su APP_KEY propia y nada más.
  [ "$(jq -r '.[0].secretos_archivos as $s | [$s.app.archivos.app_key, $s.app.archivos.data_encryption_previous_keys,
    $s.backoffice.archivos.app_key, $s.app.archivos.data_encryption_key, ($s.backoffice.archivos | keys | join(","))]
    | join(" ")' <<<"$e")" = "APP_KEY APP_KEY APP_KEY_BACKOFFICE DATA_ENCRYPTION_KEY app_key" ]
''')
rep('''@test "contabo: fase 1 de las llaves del backoffice: los 3 archivos nuevos existen y no están vacíos antes del primer up" {''',
    '''@test "contabo: fase 2 de las llaves del backoffice: APP_KEY propia en backoffice/app_key y la llave en espera se borra" {''')
rep('''  grupo=$(id -gn)
  # Un elemento por archivo declarado''', '''  grupo=$(id -gn)
  # El archivo en espera de la fase 1 queda en disco hasta este apply: el rol lo borra por no declararse.
  mkdir -p "$d/calify/backoffice"
  echo viejo > "$d/calify/backoffice/app_key_siguiente"
  # Un elemento por archivo declarado''')
rep('''  # Fase 1: la llave anterior de datos y la APP_KEY del backoffice son la APP_KEY de la api.
  [ "$(cat "$d/calify/app/data_encryption_previous_keys")" = "k$RELLENO" ]
  [ "$(cat "$d/calify/backoffice/app_key")" = "k$RELLENO" ]
  [ "$(cat "$d/calify/backoffice/app_key_siguiente")" = "kb$RELLENO" ]
''', '''  # Fase 2: la llave anterior de datos sigue siendo la APP_KEY de la api; el backoffice tiene la suya.
  [ "$(cat "$d/calify/app/data_encryption_previous_keys")" = "k$RELLENO" ]
  [ "$(cat "$d/calify/backoffice/app_key")" = "kb$RELLENO" ]
  [ ! -e "$d/calify/backoffice/app_key_siguiente" ]
''')
rep('''EXACTAMENTE los 18 que monta el compose endurecido (más la llave en espera de la fase 1)" {''',
    '''EXACTAMENTE los 18 que monta el compose endurecido" {''')
open(p, "w", encoding="utf-8").write(s)
```

2. Código (verde): aplicar con `python3 - . <<'PY'`:

```python
import sys
raiz = sys.argv[1]


def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


for ruta in ("group_vars/contabo/vars.yml", "docs/islas-calify-ejemplo.yml"):
    reemplazar(ruta, '''      # backoffice (82:82, el mismo www-data): APP_KEY propia del panel. FASE 1 (este cambio): app_key ← APP_KEY, el
      # mismo valor que app/app_key, porque los datos se recifran primero; la llave nueva espera en app_key_siguiente
      # (el compose no la monta; así no cae en el .env). FASE 2 (después de que calify:recifrar-datos salga 0):
      # app_key ← APP_KEY_BACKOFFICE y se quita app_key_siguiente (el rol borra el archivo que deja de declararse).
      backoffice:
        uid: 82
        gid: 82
        archivos: {app_key: APP_KEY, app_key_siguiente: APP_KEY_BACKOFFICE}
''', '''      # backoffice (82:82, el mismo www-data): APP_KEY propia del panel (fase 2 de las llaves, después de que
      # calify:recifrar-datos salió 0): una cookie cifrada por la api ya no vale en el backoffice.
      backoffice:
        uid: 82
        gid: 82
        archivos: {app_key: APP_KEY_BACKOFFICE}
''')
RB = "docs/runbook-isla-calify.md"
reemplazar(RB, '''calify-db`, usuario 70:70) y monta exactamente 18 de los archivos de `secretos_archivos` del ejemplo (en la
  fase 1 de las llaves del backoffice hay uno más, `backoffice/app_key_siguiente`, que el compose no monta)''',
           '''calify-db`, usuario 70:70) y monta exactamente los 18 archivos de `secretos_archivos` del ejemplo''')
reemplazar(RB, '''muestra 19 archivos (18 en la fase 2 de las
  llaves del backoffice; `backoffice/` es del mismo uid que `app/`)''', '''muestra 18 archivos (`backoffice/` es del
  mismo uid que `app/`)''')
reemplazar("docs/rotacion-secretos.md", '''consumidor: `backoffice` (`app_key`; en la fase 1 de las llaves espera en `app_key_siguiente`)''',
           '''consumidor: `backoffice` (`app_key`)''')
```

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice-fase2 1 --rojo '~/bin/carga-segura calify-llaves-backoffice-f2 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'` → falla (2 `not ok`).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-llaves-backoffice-fase2 1 '~/bin/carga-segura calify-llaves-backoffice-f2 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/rotacion-doc.bats tests/islas-secretos-archivo.bats'` → 0.
- `yamllint -s group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "calify: el backoffice pasa a su APP_KEY propia (fase 2, datos ya recifrados) y se borra la llave en espera" -- docs/islas-calify-ejemplo.yml docs/rotacion-secretos.md docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/isla-calify.bats`.
Después del apply: `make apply TAGS=islas VIA=vpn`, redesplegar (reinicia el backoffice) y comprobar
`sudo ls /var/lib/islas-secretos/calify/backoffice/` → solo `app_key`. Efecto: se cierran las sesiones del panel.

Prueba en seco (sobre la fase 1 ya aplicada): rojo 2 `not ok`; verde `isla-calify.bats` y `rotacion-doc.bats` 22/22
`ok`; yamllint 0.

## Fuera de alcance

- El retiro de `DATA_ENCRYPTION_PREVIOUS_KEYS` (carril siguiente, **fecha = despliegue de la fase 1 + 7 días**): va
  junto con el cambio del compose de calify-fit-api (dev-2b: quitar el montaje, la variable y el secreto) y, aquí,
  quitar `data_encryption_previous_keys: APP_KEY` de `secretos_archivos` (inventario y ejemplo) y de la lista del
  test. Antes no: mientras el compose declare `DATA_ENCRYPTION_PREVIOUS_KEYS_FILE`, el archivo tiene que existir.
- Generar o rotar valores, descifrar el sops o imprimir una llave (Tarea 0 es del arquitecto; el constructor nunca).
- `app/resend_api_key` y `RESEND_API_KEY`/`COMPOSER_GH_TOKEN` en el `.env` (carril de correo de calify; ver
  Diagnóstico).
- El rol islas (contrato de `secretos_archivos`): no cambia.
- `make apply` en Contabo, el despliegue de calify y `calify:recifrar-datos` (los hace el arquitecto/dev-71 según el
  orden de despliegue del plan de la app).
- Docker (solo lo usa el arquitecto para el `docker compose config` previo al apply).

## Datos de cliente: no

El plan no contiene datos de clientes ni valores de secretos; los tests usan rellenos sin entropía.

## Sellado
Sellado con crítica externa: /home/cesar/ai-worktrees/infra-contabo-calify-llaves/.superpowers/minimax/calify-llaves-backoffice/critica-otra-casa.md
(agy cuenta 1 directo, 2026-12-06, sobre esta versión del plan: SIN OBJECIONES DE FONDO; 4 de forma, no
bloqueantes, que el constructor NO aplica por su cuenta). Regla temporal de César vía dev-8e (6-dic).

PLAN_LISTO
