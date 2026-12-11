# calify-secretos-archivo: `app/resend_api_key` como archivo de secretos de la isla calify, y un fixture del compose que impide otro faltante

Base: `dd70254` (punta de `origin/main`, merge de #95). HEAD esperado al empezar: `dd70254`. Rama
`bugfix/calify-secretos-archivo` (worktree `/home/cesar/ai-worktrees/infra-contabo-calify-secretos`), PR nuevo contra
`main` de `Hefesto-spa/infra-contabo`.

> **Zona sensible: sí.** Secretos de producción de la isla calify (datos de salud): qué archivo de secreto llega a
> qué contenedor y qué queda en el `.env` de la isla.

Sin Docker (no hay sección «Docker permitido»). **No toca `group_vars/contabo/secretos.sops.yaml`** (RESEND_API_KEY ya
está en `islas_secretos.calify`): no mueve `BASE_SECRETOS`.

## Diagnóstico

- El compose endurecido de calify-fit-api en `52baa55` monta **16** archivos de secreto de ejecución
  (`${ISLA_SECRETOS}/<consumidor>/<archivo>`; `git -C /home/cesar/Dev/personal/calify-fit-api show
  52baa55:docker-compose.endurecido.yml | yq '.secrets'`). `composer_auth` es un secreto de BUILD
  (`environment: COMPOSER_GH_TOKEN`, `:584`), no un archivo.
- La isla calify en `group_vars/contabo/vars.yml:201-225` declara 15: **falta `app/resend_api_key`**. Sin él, el
  `compose up` falla (Compose no encuentra el archivo de `app_resend_api_key`). `tests/isla-calify.bats:22-24` fija
  la lista de 15 a mano y por eso no lo detectó: no hay ninguna fuente que la ate al compose.
- **RESEND_API_KEY sale del `.env`** (con evidencia de `52baa55`):
  - el compose la entrega solo como archivo: `secrets` del ancla `x-laravel` (`:64-65`,
    `app_resend_api_key` → `resend_api_key`) y `MAIL_PASSWORD_FILE: /run/secrets/resend_api_key` (`:133`); el
    comentario de `:117-121` y `:599-600` dice «la app la lee como archivo, nunca como variable»;
  - `config/mail.php:56`: `SecretosDeArchivo::contenidoDe(env('MAIL_PASSWORD_FILE')) ?? env('MAIL_PASSWORD')`;
    `git grep RESEND 52baa55 -- config app docker-compose.endurecido.yml` no da ninguna lectura de `RESEND_API_KEY`
    por variable, y el compose no la interpola (`${RESEND_API_KEY}` no aparece);
  - en infra-contabo, `roles/islas/templates/app.env.j2:43-50` escribe en el `.env` todo secreto de sops **menos** los
    que van a un archivo: al declarar `resend_api_key: RESEND_API_KEY`, sale del `.env` sin tocar el rol. Un secreto
    en un solo lugar.
- **COMPOSER_GH_TOKEN se queda en el `.env`** (con evidencia):
  - es la fuente del secreto de build `composer_auth` (`52baa55:docker-compose.endurecido.yml:583-584`,
    `environment: COMPOSER_GH_TOKEN`), que Compose toma de su entorno de interpolación; el build en la isla corre con
    `--env-file ~/config/app.env` (`docs/runbook-isla-calify.md:117-118`). README-despliegue de la app (`:44`) dice
    que el `.env` de la isla trae `COMPOSER_GH_TOKEN` «para este scaffold»; César lo cargó en sops para eso
    (`480b7b1`, PR #95);
  - no llega a ningún contenedor en ejecución: Compose solo pasa las variables declaradas en `environment:` y
    `COMPOSER_GH_TOKEN` no está en ninguna; el `Dockerfile` (`:61-68`) lo usa solo como `--mount=type=secret` y la
    imagen no guarda `auth.json`;
  - **contradicción a corregir:** `docs/runbook-isla-calify.md:66-67` dice «nunca en el `.env` de la isla». La
    Tarea 1 lo reescribe con el mecanismo real. Que Compose resuelva `secrets.*.environment` desde el `--env-file` no
    se comprobó con Docker en este equipo (NO VERIFICADO; es lo que hace el build documentado del runbook).
- `tests/isla-calify.bats:93-99` exige «cada VARIABLE de un archivo está en `secretos_requeridos`, y viceversa»: se suma
  `RESEND_API_KEY` a `secretos_requeridos` (12). `tests/rotacion-doc.bats:26-50` exige una fila por secreto requerido
  del ejemplo: se suma la de `RESEND_API_KEY`. `tests/isla-calify.bats:272-282` exige el mismo bloque en el ejemplo
  (`docs/islas-calify-ejemplo.yml:47-59`).
- **Contrato que no deje volver a pasar:** fixture versionado `tests/fixtures/calify/compose-secretos-archivo.txt` con
  los 16 `<consumidor>/<archivo>` del compose en `52baa55` (solo nombres) y la cabecera con el commit y el comando para
  regenerarlo. `tests/isla-calify.bats` toma `COMPOSE_SECRETOS` del fixture (una sola fuente) y un test nuevo compara
  el fixture con lo que declara la isla en `vars.yml`: falla con `FALTA <consumidor>/<archivo>` o
  `SOBRA <consumidor>/<archivo>`, y se prueba a sí mismo en las dos direcciones.
- **`origin/main` está rojo** en «los secretos y los peers de Contabo son byte a byte los de antes»
  (`tests/multi-servidor.bats`): `480b7b1` (PR #95) cambió el sops sin mover `BASE_SECRETOS`. Este plan no lo arregla
  (no toca sops); lo arregla la Tarea 2 de `calify-llaves-backoffice`. El final remoto lo trata aparte (ver abajo).
- Choque con `calify-llaves-backoffice` (plan en `/home/cesar/ai-worktrees/infra-contabo-calify-llaves`): los dos
  editan la misma línea de `tests/isla-calify.bats` (`COMPOSE_SECRETOS`), `secretos_requeridos` y `secretos_archivos.app`.
  El que se mergee segundo rebasa; si es el de las llaves, sus tres archivos nuevos se suman **al fixture** (no a una
  lista a mano).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Inventario, un fixture de texto y tests.

## Tarea 1: `app/resend_api_key` en la isla calify y el fixture del compose como contrato

1. Tests (rojo): aplicar con `python3 - . <<'PY'` este script (crea el fixture y edita `tests/isla-calify.bats` con
   reemplazos exactos `assert count == 1`):

```python
import os
import sys
raiz = sys.argv[1]

# Fixture: los archivos de secretos que monta el compose endurecido de calify-fit-api en 52baa55 (solo nombres).
os.makedirs(f"{raiz}/tests/fixtures/calify", exist_ok=True)
open(f"{raiz}/tests/fixtures/calify/compose-secretos-archivo.txt", "w", encoding="utf-8").write(
    """# Archivos de secretos de EJECUCIÓN que monta docker-compose.endurecido.yml de calify-fit-api, como
# <consumidor>/<archivo> bajo ${ISLA_SECRETOS} (solo nombres, nunca valores). Los secretos de BUILD
# (composer_auth, `environment:`) no son archivos y no van aquí.
# Commit de calify-fit-api: 52baa55
# Actualizar en cada release de la app que cambie `secrets:` (desde la raíz de infra-contabo, con <sha> el commit
# que se va a desplegar):
#   git -C /home/cesar/Dev/personal/calify-fit-api show <sha>:docker-compose.endurecido.yml \\
#     | yq -r '.secrets[] | select(has("file")) | .file' | sed 's#^\\${ISLA_SECRETOS[^}]*}/##' | LC_ALL=C sort
# y reemplazar las líneas sin «#» por esa salida (y el commit de arriba). Después, tests/isla-calify.bats dice qué
# archivo falta o sobra en secretos_archivos de la isla.
app/app_key
app/aws_access_key_id
app/aws_secret_access_key
app/db_password
app/gw_session_secret
app/gw_upstream_secret
app/redis_password
app/resend_api_key
cloudflared/tunnel_token
db/db_admin_password
db/db_password
gateway/key_secret
gateway/redis_password
gateway/session_secret
gateway/upstream_secret
redis/redis_password
""")

p = f"{raiz}/tests/isla-calify.bats"
s = open(p, encoding="utf-8").read()


def rep(viejo, nuevo):
    global s
    assert s.count(viejo) == 1, (viejo[:70], s.count(viejo))
    s = s.replace(viejo, nuevo)


rep('''# Los 15 archivos de `secrets:` del compose endurecido de calify-fit-api (rama feature/codex-calify-integracion,
# docker-compose.endurecido.yml:477-520; comprobado con `docker compose config --format json` el 2026-11-14).
COMPOSE_SECRETOS='app/app_key app/aws_access_key_id app/aws_secret_access_key app/db_password app/gw_session_secret app/gw_upstream_secret app/redis_password cloudflared/tunnel_token db/db_admin_password db/db_password gateway/key_secret gateway/redis_password gateway/session_secret gateway/upstream_secret redis/redis_password'
''', '''# Los archivos de `secrets:` del compose endurecido de calify-fit-api: UNA fuente, el fixture versionado (cómo se
# actualiza en cada release de la app: su cabecera).
FIXTURE_SECRETOS="$RAIZ/tests/fixtures/calify/compose-secretos-archivo.txt"
COMPOSE_SECRETOS=$(grep -v '^#' "$FIXTURE_SECRETOS" | LC_ALL=C sort | paste -sd' ')
# comparar_con_fixture <isla como JSON>: FALTA/SOBRA por cada consumidor/archivo distinto del fixture; sale 1 si hay.
comparar_con_fixture() {
  local declarados
  declarados=$(jq -r '.secretos_archivos | to_entries[] | .key as $c | .value.archivos | keys[] | "\\($c)/\\(.)"' \\
    <<<"$1" | LC_ALL=C sort)
  LC_ALL=C comm -3 <(grep -v '^#' "$FIXTURE_SECRETOS" | LC_ALL=C sort) <(printf '%s\\n' "$declarados") |
    sed -e 's/^\\t/SOBRA /' -e '/^SOBRA /!s/^/FALTA /' | grep . && return 1
  return 0
}
''')
rep('''    GHCR_READ_TOKEN: ("gh" + $r)})}'
}''', '''    GHCR_READ_TOKEN: ("gh" + $r), RESEND_API_KEY: ("rs" + $r)})}'
}''')
rep('''@test "ejemplo calify: los archivos de secretos son EXACTAMENTE los 15 que monta el compose endurecido" {
  local e lista falta
  e=$(real)
  lista=$(jq -r '.[0].secretos_archivos | to_entries[] | .key as $c | .value.archivos | keys[] | "\\($c)/\\(.)"' \\
    <<<"$e" | sort | paste -sd' ')''', '''@test "ejemplo calify: los archivos de secretos son EXACTAMENTE los que monta el compose endurecido (fixture)" {
  local e lista falta
  e=$(real)
  lista=$(jq -r '.[0].secretos_archivos | to_entries[] | .key as $c | .value.archivos | keys[] | "\\($c)/\\(.)"' \\
    <<<"$e" | LC_ALL=C sort | paste -sd' ')''')
rep('''@test "ejemplo calify: si falta uno de los 11 secretos en sops o está vacío, falla con mensaje fijo y sin valores" {
  local v
  for v in APP_KEY DB_ADMIN_PASSWORD GW_SESSION_SECRET CLOUDFLARED_TUNNEL_TOKEN; do''',
    '''@test "ejemplo calify: si falta uno de los 12 secretos en sops o está vacío, falla con mensaje fijo y sin valores" {
  local v
  for v in APP_KEY DB_ADMIN_PASSWORD GW_SESSION_SECRET CLOUDFLARED_TUNNEL_TOKEN RESEND_API_KEY; do''')

ancla = '''@test "contabo: portal, control y calify pasan juntas la validación del rol islas; sin AWS_* en sops, no" {'''
nuevo = '''@test "contabo: los archivos de secretos de calify son exactamente los del compose de calify-fit-api (fixture), ni falta ni sobra uno" {
  local c
  c=$(contabo_calify)
  [ -n "$c" ] || { echo "falta la isla calify en islas_lista de $CONTABO"; false; }
  # El fixture: solo <consumidor>/<archivo>, sin repetidos ni secretos de build.
  [ "$(grep -vc '^#' "$FIXTURE_SECRETOS")" -eq "$(grep -v '^#' "$FIXTURE_SECRETOS" | sort -u | wc -l)" ]
  run grep -vE '^(#.*|[a-z][a-z0-9_-]{0,30}/[a-z][a-z0-9_]{0,63})$' "$FIXTURE_SECRETOS"
  [ "$status" -eq 1 ] || { echo "línea inválida en el fixture: $output"; false; }
  [ "$(grep -v '^#' "$FIXTURE_SECRETOS" | grep -c composer_auth)" -eq 0 ]
  grep -qx '# Commit de calify-fit-api: [0-9a-f]\\{7,40\\}' "$FIXTURE_SECRETOS"
  run comparar_con_fixture "$c"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # El comparador detecta las dos direcciones.
  run comparar_con_fixture "$(jq -c 'del(.secretos_archivos.app.archivos.resend_api_key)' <<<"$c")"
  [ "$status" -eq 1 ]
  [ "$output" = "FALTA app/resend_api_key" ]
  run comparar_con_fixture "$(jq -c '.secretos_archivos.app.archivos.no_montado = "APP_KEY"' <<<"$c")"
  [ "$status" -eq 1 ]
  [ "$output" = "SOBRA app/no_montado" ]
}

@test "contabo: RESEND_API_KEY sale del .env (la app la lee solo de MAIL_PASSWORD_FILE); COMPOSER_GH_TOKEN se queda (secreto de build)" {
  local c sec
  c=$(contabo_calify)
  [ "$(jq -r '.secretos_archivos.app.archivos.resend_api_key' <<<"$c")" = RESEND_API_KEY ]
  [ "$(jq -r '.secretos_archivos.app | "\\(.uid):\\(.gid)"' <<<"$c")" = "82:82" ]
  sec=$(secretos | jq -c '.calify.COMPOSER_GH_TOKEN = "token-de-build-de-prueba"')
  renderizar "$I/templates/app.env.j2" "$BATS_TEST_TMPDIR/env" -e "@$I/defaults/main.yml" -e "@$I/vars/main.yml" \\
    -e "{\\"isla\\": $c, \\"islas_lista\\": [$c], \\"islas_secretos\\": $sec}" -e islas_home=/srv/islas/calify -i localhost,
  run grep -c '^RESEND_API_KEY=' "$BATS_TEST_TMPDIR/env"
  [ "$output" = 0 ]
  [ "$(grep -c "rs$RELLENO" "$BATS_TEST_TMPDIR/env")" -eq 0 ]
  # composer_auth (build, BuildKit) sale de COMPOSER_GH_TOKEN del entorno de compose (--env-file): queda una vez.
  [ "$(grep -cx "COMPOSER_GH_TOKEN='token-de-build-de-prueba'" "$BATS_TEST_TMPDIR/env")" -eq 1 ]
}

'''
rep(ancla, nuevo + ancla)
open(p, "w", encoding="utf-8").write(s)
```

2. Código (verde): aplicar con `python3 - . <<'PY'` (mismo bloque en `group_vars/contabo/vars.yml` y
   `docs/islas-calify-ejemplo.yml`; runbook; fila de rotación):

```python
import sys
raiz = sys.argv[1]


def reemplazar(ruta, viejo, nuevo):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))


# Inventario y ejemplo con el mismo bloque (tests/isla-calify.bats exige secretos_requeridos y secretos_archivos
# idénticos en los dos).
for ruta in ("group_vars/contabo/vars.yml", "docs/islas-calify-ejemplo.yml"):
    reemplazar(ruta, '''                          GW_UPSTREAM_SECRET, GW_SESSION_SECRET, GW_KEY_SECRET, AWS_ACCESS_KEY_ID,
                          AWS_SECRET_ACCESS_KEY, CLOUDFLARED_TUNNEL_TOKEN]
''', '''                          GW_UPSTREAM_SECRET, GW_SESSION_SECRET, GW_KEY_SECRET, AWS_ACCESS_KEY_ID,
                          AWS_SECRET_ACCESS_KEY, CLOUDFLARED_TUNNEL_TOKEN, RESEND_API_KEY]
''')
    reemplazar(ruta, '''                   gw_upstream_secret: GW_UPSTREAM_SECRET, gw_session_secret: GW_SESSION_SECRET}
''', '''                   gw_upstream_secret: GW_UPSTREAM_SECRET, gw_session_secret: GW_SESSION_SECRET,
                   resend_api_key: RESEND_API_KEY}
''')

RB = "docs/runbook-isla-calify.md"
reemplazar(RB, '''calify-db`, usuario 70:70) y monta exactamente los 15 archivos de `secretos_archivos` del ejemplo''',
           '''calify-db`, usuario 70:70) y monta exactamente los 16 archivos de `secretos_archivos` del ejemplo (la lista
  vive en `tests/fixtures/calify/compose-secretos-archivo.txt`; su cabecera dice cómo actualizarla en cada release)''')
reemplazar(RB, '''- Si `composer install` necesita un repo privado al construir, `COMPOSER_GH_TOKEN` se da solo en la terminal del build
  (nunca en el `.env` de la isla).''', '''- `composer install` necesita los paquetes privados al construir: `COMPOSER_GH_TOKEN` (sops, `islas_secretos.calify`)
  va en el `.env` de la isla porque el compose lo toma de ahí como secreto de BuildKit (`composer_auth`,
  `environment: COMPOSER_GH_TOKEN`) en el `build` con `--env-file`; nunca es un ARG ni llega a un contenedor en
  ejecución (calify-fit-api, README-despliegue: la imagen no lleva `auth.json`).''')
reemplazar(RB, '''  mismo con `AWS_SECRET_ACCESS_KEY`.''', '''  mismo con `AWS_SECRET_ACCESS_KEY` y con `RESEND_API_KEY` (la clave de la API de Resend: la app la lee solo como
  archivo, `app/resend_api_key` → `MAIL_PASSWORD_FILE`, y no queda en el `.env`).''')
reemplazar(RB, '''falla con un mensaje fijo (solo nombres) si falta o está vacío alguno de los 11 secretos, o si''',
           '''falla con un mensaje fijo (solo nombres) si falta o está vacío alguno de los 12 secretos, o si''')
reemplazar(RB, '''muestra 15 archivos: los de `gateway/` en 0440''', '''muestra 16 archivos: los de `gateway/` en 0440''')

reemplazar("docs/rotacion-secretos.md", '''| Clave restic de la isla `isla-<slug>` |''', '''| RESEND_API_KEY | NO VERIFICADO (sin periodicidad en el repo) | Ruta: `islas_secretos.<slug>.RESEND_API_KEY`; consumidor: `app` (`resend_api_key`, la contraseña SMTP de Resend vía `MAIL_PASSWORD_FILE`); rotación: clave nueva en Resend y `make isla-secreto-pegar ISLA=<slug> VARIABLE=RESEND_API_KEY REEMPLAZAR=1` → apply → redesplegar → revocar la anterior en Resend; reinicio: no (hay que redesplegar); verificación: `make verificar ROL=islas VIA=vpn`, `isla-desplegar` y un correo de prueba; rollback: `REEMPLAZAR=1` con la anterior antes de revocarla. La revocación en Resend queda NO VERIFICADO dentro de este repo | César | sin registro |
| Clave restic de la isla `isla-<slug>` |''')
```

3. `git add -- tests/fixtures/calify/compose-secretos-archivo.txt` (archivo nuevo: sin esto `git commit --only` lo
   rechaza y `git diff --name-only HEAD` no lo lista).

Verificación:
- Rojo (solo el paso 1): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo 1 --rojo '~/bin/carga-segura calify-secretos-archivo-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats'` → falla (`rojo=1`; 4 `not ok`:
  «EXACTAMENTE los que monta…» con `FALTA_SECRETO app/resend_api_key`, «si falta uno de los 12…», «contabo: los
  archivos de secretos de calify…» con `FALTA app/resend_api_key` y «contabo: RESEND_API_KEY sale del .env…»).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo 1 '~/bin/carga-segura calify-secretos-archivo-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/rotacion-doc.bats tests/islas-secretos-archivo.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo 1 'yamllint -s group_vars/contabo/vars.yml docs/islas-calify-ejemplo.yml'` → 0.
- El fixture es la salida del comando de su cabecera: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo 1 'diff <(git -C /home/cesar/Dev/personal/calify-fit-api show 52baa55:docker-compose.endurecido.yml | yq -r '\''.secrets[] | select(has("file")) | .file'\'' | sed '\''s#^\${ISLA_SECRETOS[^}]*}/##'\'' | LC_ALL=C sort) <(grep -v "^#" tests/fixtures/calify/compose-secretos-archivo.txt)'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo 1 'test "$(git diff --name-only HEAD | LC_ALL=C sort | tr "\n" " ")" = "docs/islas-calify-ejemplo.yml docs/rotacion-secretos.md docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/fixtures/calify/compose-secretos-archivo.txt tests/isla-calify.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "calify: la clave de Resend llega como archivo (app/resend_api_key) y sale del .env, y un fixture con los secretos del compose de calify-fit-api hace fallar los tests si la isla no declara uno, para que el up no falle por un archivo ausente" -- docs/islas-calify-ejemplo.yml docs/rotacion-secretos.md docs/runbook-isla-calify.md group_vars/contabo/vars.yml tests/fixtures/calify/compose-secretos-archivo.txt tests/isla-calify.bats`.

Prueba en seco (worktree desechable desde `dd70254`): con solo el paso 1, `tests/isla-calify.bats` 4 `not ok` de 16
(los de arriba, por la razón esperada); con el paso 2, `tests/isla-calify.bats tests/rotacion-doc.bats
tests/islas-secretos-archivo.bats` 32/32 `ok`; yamllint 0; el comando de la cabecera reproduce el fixture (diff vacío);
`bats -f "variables no secretas" tests/multi-servidor.bats` `ok`.

## Cómo se actualiza el fixture en cada release de calify-fit-api

Con `<sha>` el commit que se va a desplegar, desde la raíz de infra-contabo:

```bash
{ grep '^#' tests/fixtures/calify/compose-secretos-archivo.txt | sed 's/^# Commit de calify-fit-api: .*/# Commit de calify-fit-api: <sha>/'
  git -C /home/cesar/Dev/personal/calify-fit-api show <sha>:docker-compose.endurecido.yml | yq -r '.secrets[] | select(has("file")) | .file' | sed 's#^\${ISLA_SECRETOS[^}]*}/##' | LC_ALL=C sort; } > tests/fixtures/calify/compose-secretos-archivo.nuevo && mv tests/fixtures/calify/compose-secretos-archivo.nuevo tests/fixtures/calify/compose-secretos-archivo.txt
bats -f "los archivos de secretos" tests/isla-calify.bats
```

(con `<sha>` reemplazado en las dos partes). Si el test dice `FALTA x/y`, se declara `y: <VARIABLE>` en
`secretos_archivos.x` (inventario y ejemplo) y la variable en sops; si dice `SOBRA x/y`, se quita. Va en el mismo PR
que habilita esa versión de la app.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count dd70254..HEAD)" = 1 && test "$(git rev-list --count --merges dd70254..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo final '~/bin/carga-segura calify-secretos-archivo-tf -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-secretos-archivo.bats tests/rotacion-doc.bats tests/islas.bats tests/islas-ghcr-login.bats tests/respaldos-rol.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo final 'yamllint -s . && make shellcheck'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calify-secretos-archivo final 'universal-pattern-detector --with-semgrep .'` (solo mira `.php`/`.ts`/`.py`: aquí 0
  archivos; la evidencia sustituta es el job «Tests (bats)» y el job Lint).

`tests/multi-servidor.bats` no entra en el final local: su test «byte a byte» ya está rojo en `origin/main` (ver
Diagnóstico) y este PR no toca sops.

### Final remoto (solo el arquitecto)

- `bash $S/verificar.sh calify-secretos-archivo final 'P=$(gh pr list -R Hefesto-spa/infra-contabo --head bugfix/calify-secretos-archivo --json number -q ".[0].number") && test -n "$P" && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300; test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && for j in "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh calify-secretos-archivo final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/calify-secretos-archivo --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && test "$(grep -cE "(^|[[:space:]])ok [0-9]+ (contabo: los archivos de secretos de calify son exactamente|contabo: RESEND_API_KEY sale del .env|ejemplo calify: los archivos de secretos son EXACTAMENTE los que monta|ejemplo calify: si falta uno de los 12|la tabla cubre cada secreto requerido por el ejemplo)" <<<"$L")" = 5 && test "$(grep -E "[[:space:]]not ok [0-9]+ " <<<"$L" | grep -vc "los secretos y los peers de Contabo son byte a byte")" = 0'`
  (el único `not ok` admitido es «byte a byte», heredado de `origin/main`; si `calify-llaves-backoffice` ya se
  mergeó y lo arregló, tampoco se admite: se rebasa y se exige el job «Tests (bats)» en `pass`).

Después del merge, `make apply TAGS=islas VIA=vpn` y en Contabo: `sudo ls -ln /var/lib/islas-secretos/calify/app/`
lista `resend_api_key` (0400, dueño 300655441) y `sudo grep -c '^RESEND_API_KEY=' /srv/islas/calify/config/app.env`
→ `0`. Nunca `cat`.

## Fuera de alcance

- `secretos.sops.yaml` y `BASE_SECRETOS` (el rojo heredado de #95 lo arregla `calify-llaves-backoffice`, Tarea 2).
- Los archivos de `separar-llaves-backoffice` (`app/data_encryption_key`, `app/data_encryption_previous_keys`,
  `backoffice/app_key`): plan `calify-llaves-backoffice`.
- Comprobar con Docker que `composer_auth` toma `COMPOSER_GH_TOKEN` del `--env-file` (el arquitecto, en el próximo
  build en la isla).
- El rol islas: no cambia.
- `make apply` y el redespliegue de calify.

## Datos de cliente: no

Ni datos de clientes ni valores de secretos: el fixture lleva solo nombres y los tests usan rellenos sin entropía.

## Sellado
Sellado con crítica externa: /home/cesar/ai-worktrees/infra-contabo-calify-secretos/.superpowers/minimax/calify-secretos-archivo/critica-otra-casa.md
(agy cuenta 1 directo, 2026-12-06 19:46, sobre esta versión del plan: SIN OBJECIONES DE FONDO; 4 de forma, no
bloqueantes, que el constructor NO aplica por su cuenta). Regla temporal de César vía dev-8e (6-dic).

PLAN_LISTO
