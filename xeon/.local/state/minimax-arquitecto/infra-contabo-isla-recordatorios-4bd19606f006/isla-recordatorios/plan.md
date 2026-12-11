# isla-recordatorios: alta de la isla recordatorios en Contabo (sin runner, borde, GHCR, respaldo mariadb)

Base de la revisión: `53ab066` (punta de `feature/isla-cotizador`, PR #91, sobre `main` bec4ed0). HEAD esperado al
empezar: `53ab066`. Rama `feature/isla-recordatorios`, PR contra `feature/isla-cotizador` (las dos tocan las mismas líneas de `islas_lista` y de
los tests). Zona sensible (infra-contabo).

## Diagnóstico

- Decisión de César (dev-8e, 4-dic y 6-dic): recordatorios va a una isla propia, como calify (imagen GHCR,
  `runner: false`), con slug `recordatorios`, uid 2112, puerto 18013, subred 10.210.12.0/24 y dominio
  `recordatorios.hefesto-studio.cl` definitivo. Las referencias a Recordatorios como MVP de Coolify pasan a un ejemplo
  genérico. Sin apply en Contabo.
- Contrato de la app (dev-00, carril de recordatorios): `docker-compose.prod.yml` con el contrato ISLA_*, publica solo
  `app` en `${ISLA_BIND_IP}:${ISLA_PUERTO}:8000`, `env_file: ${ISLA_ENV_FILE}`, datos bajo `${ISLA_DATOS}`,
  `/readyz`; imagen `ghcr.io/hefesto-spa/recordatorios:<sha>`. MariaDB 11 con `container_name ${ISLA_SLUG}-db`, base
  `sistema`, `MARIADB_ROOT_PASSWORD`. Secretos en el `.env` desde sops (sin archivos): APP_KEY, DB_PASSWORD,
  DB_ROOT_PASSWORD, REDIS_PASSWORD. Por el borde (como portal), sin túnel. Variables no secretas que pone la isla:
  DB_CONNECTION=mariadb, DB_HOST=db, DB_PORT=3306 (el rol ya pone ISLA_*, APP_URL y TRUSTED_PROXIES,
  `roles/islas/templates/app.env.j2:20-46`).
- **Fuera por ahora:** MAIL_*, BACKUP_* y AWS_* (opcionales según dev-00; los valores los decide César) y
  SENTRY_LARAVEL_DSN. Se agregan en otro carril antes del primer despliegue si la app los exige.
- Respaldo: dump mariadb con `root` y `MARIADB_ROOT_PASSWORD` dentro de `recordatorios-db` (mismo patrón que portal,
  `group_vars/contabo/vars.yml`, isla portal); plan premium (datos personales de contacto). La clave restic
  `isla-recordatorios` la carga César (`make respaldo-clave REPO=isla-recordatorios`).
- Referencias a Coolify: `README.md:1430-1431`, `roles/tenants_host/defaults/main.yml:195`,
  `roles/tenants_host/files/hefesto-deriva:18-19`. `tests/deriva.bats` usa `recordatorios` como nombre de fixture de
  un servicio cualquiera: no cambia (no dice Coolify ni MVP).
- Tests de la lista de islas: `tests/isla-calify.bats` (filtro), `tests/islas-entrada.bats:121`,
  `tests/multi-servidor.bats:126`; la validación conjunta de `tests/isla-cotizador.bats` suma los secretos de relleno
  de recordatorios.
- Prueba en seco (6-dic, worktree desechable `_prueba-cotizador` desde `53ab066`): con solo el test nuevo fallan 2 de 3;
  con todo, `bats` de isla-recordatorios, isla-cotizador, isla-calify, islas-entrada, multi-servidor, deriva, borde e
  islas da 189/189 `ok`; yamllint en 0.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es una entrada de inventario YAML, sus tests y tres comentarios.

## Tarea 1: la isla recordatorios en `islas_lista` y su test

1. `tests/isla-recordatorios.bats` (nuevo), literal:

```bash
#!/usr/bin/env bats
# Isla de recordatorios (Hefesto-spa/recordatorios), plan isla-recordatorios: alta en group_vars/contabo/vars.yml SIN
# runner (auditoría A-2: el job [self-hosted, despliegue] era el runner municipal), entrada por el borde, login a GHCR
# de solo lectura, secretos en el .env desde sops y respaldo mariadb-dump. La validación conjunta del rol islas con
# todas las islas de Contabo está en tests/isla-cotizador.bats.
bats_require_minimum_version 1.5.0
load ayudante

CONTABO="$RAIZ/group_vars/contabo/vars.yml"

inventario() { python3 -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$CONTABO"; }
recordatorios() { inventario | jq -c '.islas_lista[] | select(.slug == "recordatorios")'; }

@test "recordatorios: la isla está en islas_lista con su contrato (sin runner, borde, GHCR, respaldo mariadb)" {
  local c
  c=$(recordatorios)
  [ -n "$c" ] || { echo "falta la isla recordatorios en islas_lista de $CONTABO"; false; }
  [ "$(jq -c '[.entrada, .runner, .uid, .puerto, .subred, .dominio, .repo]' <<<"$c")" = \
    '["borde",false,2112,18013,"10.210.12.0/24","recordatorios.hefesto-studio.cl","Hefesto-spa/recordatorios"]' ]
  [ "$(jq -c '.ghcr' <<<"$c")" = '{"registro":"ghcr.io","usuario":"buguenocesar92","token":"GHCR_READ_TOKEN"}' ]
  [ "$(jq -c '.env' <<<"$c")" = '{"DB_CONNECTION":"mariadb","DB_HOST":"db","DB_PORT":"3306"}' ]
  [ "$(jq -c '.recursos' <<<"$c")" = '{"cpus":2,"memoria":"2G","pids":1024}' ]
  [ "$(jq -c '.secretos_requeridos' <<<"$c")" = '["APP_KEY","DB_PASSWORD","DB_ROOT_PASSWORD","REDIS_PASSWORD"]' ]
  [ "$(jq -c '.respaldo' <<<"$c")" = '{"plan":"premium","dumps":[{"nombre":"recordatorios","contenedor":"recordatorios-db","motor":"mariadb","base":"sistema","usuario":"root","variable_clave":"MARIADB_ROOT_PASSWORD"}],"excluir":["/srv/islas/recordatorios/datos/mariadb"]}' ]
  [ "$(jq -c 'keys' <<<"$c")" = \
    '["dominio","entrada","env","ghcr","puerto","recursos","repo","respaldo","runner","secretos_requeridos","slug","subred","uid"]' ]
  [ "$(grep -c PENDIENTE <<<"$c")" -eq 0 ]
}

@test "recordatorios: uid, puerto, subred y dominio no chocan con las otras islas de Contabo" {
  local otras
  otras=$(inventario | jq -c '[.islas_lista[] | select(.slug != "recordatorios")]')
  [ "$(jq '[.[] | .uid] | index(2112)' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .puerto, (.puertos // {} | .[] | .puerto)] | map(select(. == 18013)) | length' <<<"$otras")" -eq 0 ]
  [ "$(jq '[.[] | .subred] | index("10.210.12.0/24")' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .dominio, (.puertos // {} | .[] | .dominio // empty)] | map(select(test("recordatorios"))) | length' <<<"$otras")" -eq 0 ]
}

@test "recordatorios: ya no figura como MVP de Coolify en README, tenants_host ni hefesto-deriva" {
  [ "$(grep -ciE 'recordatorios' "$RAIZ/README.md" "$RAIZ/roles/tenants_host/defaults/main.yml" \
    "$RAIZ/roles/tenants_host/files/hefesto-deriva" | awk -F: '{s += $2} END {print s}')" -eq 0 ]
}
```

2. `git add -- tests/isla-recordatorios.bats` (archivo nuevo: sin esto `git diff --name-only` no lo lista y
   `git commit --only` lo rechaza).
3. La entrada, el ajuste de los tests y los comentarios los aplica este script (reemplazos exactos, `assert count == 1`):

```python
import sys
raiz = sys.argv[1]


def cambiar(ruta, pares):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    for viejo, nuevo in pares:
        assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
        t = t.replace(viejo, nuevo)
    open(p, "w", encoding="utf-8").write(t)


# 1. La isla recordatorios, después de hefestocotizador.
ancla = "      excluir:\n        - /srv/islas/hefestocotizador/datos/postgres\n"
cambiar("group_vars/contabo/vars.yml", [(ancla, ancla + """
  # recordatorios (Hefesto-spa/recordatorios): isla SIN runner (auditoría A-2; el job [self-hosted, despliegue] era
  # el runner municipal y se borró), imagen de GHCR. Despliega desde ~/repo:
  # ISLA_COMPOSE_ARCHIVOS=docker-compose.prod.yml ISLA_READYZ_SERVICIOS=app isla-desplegar <sha>.
  - slug: recordatorios
    # Por el borde: el compose publica solo app en ${ISLA_BIND_IP}:${ISLA_PUERTO}:8000.
    entrada: borde
    runner: false
    uid: 2112
    puerto: 18013
    subred: 10.210.12.0/24
    # Dominio definitivo (César, 2026-12-04).
    dominio: recordatorios.hefesto-studio.cl
    repo: Hefesto-spa/recordatorios
    # Login a GHCR de solo lectura (read:packages) antes de cada despliegue; lee hefesto-spa/recordatorios.
    ghcr: {registro: ghcr.io, usuario: buguenocesar92, token: GHCR_READ_TOKEN}
    recursos: {cpus: 2, memoria: 2G, pids: 1024}
    env:
      DB_CONNECTION: mariadb
      DB_HOST: db
      DB_PORT: "3306"
    # Van al .env de la isla desde sops (el compose no usa archivos de secretos). Aleatorios con make isla-secretos.
    secretos_requeridos: [APP_KEY, DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD]
    respaldo:
      # premium: datos personales de contacto de quienes reciben los recordatorios.
      plan: premium
      dumps:
        - {nombre: recordatorios, contenedor: recordatorios-db, motor: mariadb, base: sistema, usuario: root,
           variable_clave: MARIADB_ROOT_PASSWORD}
      excluir:
        - /srv/islas/recordatorios/datos/mariadb
""")])

# 2. Tests que fijan la lista de islas de Contabo.
cambiar("tests/isla-calify.bats", [
    ('      | .islas_lista |= map(select(.slug != "hefestocotizador"))\')\n',
     '      | .islas_lista |= map(select(.slug != "hefestocotizador" and .slug != "recordatorios"))\')\n')])
cambiar("tests/isla-cotizador.bats", [
    ('      CLOUDFLARED_TUNNEL_TOKEN: ("qt" + $r), GHCR_READ_TOKEN: ("qg" + $r)}}\'',
     '      CLOUDFLARED_TUNNEL_TOKEN: ("qt" + $r), GHCR_READ_TOKEN: ("qg" + $r)},\n'
     '    recordatorios: {APP_KEY: ("rk" + $r), DB_PASSWORD: ("rd" + $r), DB_ROOT_PASSWORD: ("rr" + $r),\n'
     '      REDIS_PASSWORD: ("rx" + $r), GHCR_READ_TOKEN: ("rg" + $r)}}\''),
    ('@test "cotizador: las cuatro islas de Contabo pasan juntas', '@test "cotizador: las islas de Contabo pasan juntas'),
])
cambiar("tests/islas-entrada.bats", [
    ('["hefestocotizador","tunel"]]', '["hefestocotizador","tunel"],["recordatorios","borde"]]'),
    ('van por el borde y calify y hefestocotizador por túnel;',
     'y recordatorios van por el borde y calify y hefestocotizador por túnel;'),
])
cambiar("tests/multi-servidor.bats", [
    ('== ["portal", "control", "calify", "hefestocotizador"]',
     '== ["portal", "control", "calify", "hefestocotizador", "recordatorios"]')])

# 3. Recordatorios ya no es un MVP de Coolify: el ejemplo de «servicio que no es tenant» pasa a uno genérico.
cambiar("README.md", [
    ("(p. ej. el MVP de Recordatorios en Coolify, sin `cl.hefesto.client_id`)",
     "(p. ej. un MVP desplegado en Coolify, sin `cl.hefesto.client_id`)"),
    ("`tenants_host_deriva_servicios: [{nombre: recordatorios, uuid: <uuid del recurso>}]`",
     "`tenants_host_deriva_servicios: [{nombre: <servicio>, uuid: <uuid del recurso>}]`")])
cambiar("roles/tenants_host/defaults/main.yml", [
    ("# Servicios de Coolify que NO son tenants (p. ej. el MVP de Recordatorios):",
     "# Servicios de Coolify que NO son tenants (p. ej. un MVP):")])
cambiar("roles/tenants_host/files/hefesto-deriva", [
    ("NO es tenant (p. ej. el MVP de\n#                                                       Recordatorios); pasa",
     "NO es tenant (p. ej. un MVP\n#                                                       de Coolify); pasa")])
```

Verificación:
- Rojo (solo el test nuevo): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 --rojo '~/bin/carga-segura isla-recordatorios-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-recordatorios.bats'` → falla (`rojo=1 exit=1`).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 '~/bin/carga-segura isla-recordatorios-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-recordatorios.bats tests/isla-cotizador.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 '~/bin/carga-segura isla-recordatorios-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-entrada.bats tests/multi-servidor.bats tests/deriva.bats tests/borde.bats tests/islas.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 'yamllint -s group_vars/contabo/vars.yml'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 'test "$(git diff --name-only 53ab066 | LC_ALL=C sort | tr "\n" " ")" = "README.md group_vars/contabo/vars.yml roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva tests/isla-calify.bats tests/isla-cotizador.bats tests/isla-recordatorios.bats tests/islas-entrada.bats tests/multi-servidor.bats "'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "islas: alta de la isla recordatorios (sin runner, borde, imagen GHCR, respaldo mariadb) y el ejemplo de servicio que no es tenant deja de nombrarla como MVP de Coolify" -- README.md group_vars/contabo/vars.yml roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva tests/isla-calify.bats tests/isla-cotizador.bats tests/isla-recordatorios.bats tests/islas-entrada.bats tests/multi-servidor.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count 53ab066..HEAD)" = 1 && test "$(git rev-list --count --merges 53ab066..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios final 'universal-pattern-detector --with-semgrep .'`

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: aquí analiza 0 archivos (limitación de la herramienta, como en
#80, #83 y #84). La evidencia sustituta es la suite bats del job «Tests (bats)» y el job Lint.

### Final remoto (solo el arquitecto)

Tras empujar `feature/isla-recordatorios` y abrir el PR contra `feature/isla-cotizador`, sin bloque guion:

- `bash $S/verificar.sh isla-recordatorios final 'P=$(gh pr list -R Hefesto-spa/infra-contabo --head feature/isla-recordatorios --json number -q ".[0].number") && test -n "$P" && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-isla-recordatorios isla-recordatorios`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`. Matar
procesos solo por PID propio, nunca pkill/killall por patrón.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse 53ab066)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, git reset -q -- tests/isla-recordatorios.bats; git checkout -- .;
# rm -f tests/isla-recordatorios.bats antes de --desde
cat > tests/isla-recordatorios.bats <<'FIN_BATS'
#!/usr/bin/env bats
# Isla de recordatorios (Hefesto-spa/recordatorios), plan isla-recordatorios: alta en group_vars/contabo/vars.yml SIN
# runner (auditoría A-2: el job [self-hosted, despliegue] era el runner municipal), entrada por el borde, login a GHCR
# de solo lectura, secretos en el .env desde sops y respaldo mariadb-dump. La validación conjunta del rol islas con
# todas las islas de Contabo está en tests/isla-cotizador.bats.
bats_require_minimum_version 1.5.0
load ayudante

CONTABO="$RAIZ/group_vars/contabo/vars.yml"

inventario() { python3 -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$CONTABO"; }
recordatorios() { inventario | jq -c '.islas_lista[] | select(.slug == "recordatorios")'; }

@test "recordatorios: la isla está en islas_lista con su contrato (sin runner, borde, GHCR, respaldo mariadb)" {
  local c
  c=$(recordatorios)
  [ -n "$c" ] || { echo "falta la isla recordatorios en islas_lista de $CONTABO"; false; }
  [ "$(jq -c '[.entrada, .runner, .uid, .puerto, .subred, .dominio, .repo]' <<<"$c")" = \
    '["borde",false,2112,18013,"10.210.12.0/24","recordatorios.hefesto-studio.cl","Hefesto-spa/recordatorios"]' ]
  [ "$(jq -c '.ghcr' <<<"$c")" = '{"registro":"ghcr.io","usuario":"buguenocesar92","token":"GHCR_READ_TOKEN"}' ]
  [ "$(jq -c '.env' <<<"$c")" = '{"DB_CONNECTION":"mariadb","DB_HOST":"db","DB_PORT":"3306"}' ]
  [ "$(jq -c '.recursos' <<<"$c")" = '{"cpus":2,"memoria":"2G","pids":1024}' ]
  [ "$(jq -c '.secretos_requeridos' <<<"$c")" = '["APP_KEY","DB_PASSWORD","DB_ROOT_PASSWORD","REDIS_PASSWORD"]' ]
  [ "$(jq -c '.respaldo' <<<"$c")" = '{"plan":"premium","dumps":[{"nombre":"recordatorios","contenedor":"recordatorios-db","motor":"mariadb","base":"sistema","usuario":"root","variable_clave":"MARIADB_ROOT_PASSWORD"}],"excluir":["/srv/islas/recordatorios/datos/mariadb"]}' ]
  [ "$(jq -c 'keys' <<<"$c")" = \
    '["dominio","entrada","env","ghcr","puerto","recursos","repo","respaldo","runner","secretos_requeridos","slug","subred","uid"]' ]
  [ "$(grep -c PENDIENTE <<<"$c")" -eq 0 ]
}

@test "recordatorios: uid, puerto, subred y dominio no chocan con las otras islas de Contabo" {
  local otras
  otras=$(inventario | jq -c '[.islas_lista[] | select(.slug != "recordatorios")]')
  [ "$(jq '[.[] | .uid] | index(2112)' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .puerto, (.puertos // {} | .[] | .puerto)] | map(select(. == 18013)) | length' <<<"$otras")" -eq 0 ]
  [ "$(jq '[.[] | .subred] | index("10.210.12.0/24")' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .dominio, (.puertos // {} | .[] | .dominio // empty)] | map(select(test("recordatorios"))) | length' <<<"$otras")" -eq 0 ]
}

@test "recordatorios: ya no figura como MVP de Coolify en README, tenants_host ni hefesto-deriva" {
  [ "$(grep -ciE 'recordatorios' "$RAIZ/README.md" "$RAIZ/roles/tenants_host/defaults/main.yml" \
    "$RAIZ/roles/tenants_host/files/hefesto-deriva" | awk -F: '{s += $2} END {print s}')" -eq 0 ]
}
FIN_BATS
git add -- tests/isla-recordatorios.bats
~/bin/carga-segura isla-recordatorios-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 --rojo '~/bin/carga-segura isla-recordatorios-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-recordatorios.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
python3 - . <<'PY'
import sys
raiz = sys.argv[1]


def cambiar(ruta, pares):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    for viejo, nuevo in pares:
        assert t.count(viejo) == 1, (ruta, viejo[:60], t.count(viejo))
        t = t.replace(viejo, nuevo)
    open(p, "w", encoding="utf-8").write(t)


# 1. La isla recordatorios, después de hefestocotizador.
ancla = "      excluir:\n        - /srv/islas/hefestocotizador/datos/postgres\n"
cambiar("group_vars/contabo/vars.yml", [(ancla, ancla + """
  # recordatorios (Hefesto-spa/recordatorios): isla SIN runner (auditoría A-2; el job [self-hosted, despliegue] era
  # el runner municipal y se borró), imagen de GHCR. Despliega desde ~/repo:
  # ISLA_COMPOSE_ARCHIVOS=docker-compose.prod.yml ISLA_READYZ_SERVICIOS=app isla-desplegar <sha>.
  - slug: recordatorios
    # Por el borde: el compose publica solo app en ${ISLA_BIND_IP}:${ISLA_PUERTO}:8000.
    entrada: borde
    runner: false
    uid: 2112
    puerto: 18013
    subred: 10.210.12.0/24
    # Dominio definitivo (César, 2026-12-04).
    dominio: recordatorios.hefesto-studio.cl
    repo: Hefesto-spa/recordatorios
    # Login a GHCR de solo lectura (read:packages) antes de cada despliegue; lee hefesto-spa/recordatorios.
    ghcr: {registro: ghcr.io, usuario: buguenocesar92, token: GHCR_READ_TOKEN}
    recursos: {cpus: 2, memoria: 2G, pids: 1024}
    env:
      DB_CONNECTION: mariadb
      DB_HOST: db
      DB_PORT: "3306"
    # Van al .env de la isla desde sops (el compose no usa archivos de secretos). Aleatorios con make isla-secretos.
    secretos_requeridos: [APP_KEY, DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD]
    respaldo:
      # premium: datos personales de contacto de quienes reciben los recordatorios.
      plan: premium
      dumps:
        - {nombre: recordatorios, contenedor: recordatorios-db, motor: mariadb, base: sistema, usuario: root,
           variable_clave: MARIADB_ROOT_PASSWORD}
      excluir:
        - /srv/islas/recordatorios/datos/mariadb
""")])

# 2. Tests que fijan la lista de islas de Contabo.
cambiar("tests/isla-calify.bats", [
    ('      | .islas_lista |= map(select(.slug != "hefestocotizador"))\')\n',
     '      | .islas_lista |= map(select(.slug != "hefestocotizador" and .slug != "recordatorios"))\')\n')])
cambiar("tests/isla-cotizador.bats", [
    ('      CLOUDFLARED_TUNNEL_TOKEN: ("qt" + $r), GHCR_READ_TOKEN: ("qg" + $r)}}\'',
     '      CLOUDFLARED_TUNNEL_TOKEN: ("qt" + $r), GHCR_READ_TOKEN: ("qg" + $r)},\n'
     '    recordatorios: {APP_KEY: ("rk" + $r), DB_PASSWORD: ("rd" + $r), DB_ROOT_PASSWORD: ("rr" + $r),\n'
     '      REDIS_PASSWORD: ("rx" + $r), GHCR_READ_TOKEN: ("rg" + $r)}}\''),
    ('@test "cotizador: las cuatro islas de Contabo pasan juntas', '@test "cotizador: las islas de Contabo pasan juntas'),
])
cambiar("tests/islas-entrada.bats", [
    ('["hefestocotizador","tunel"]]', '["hefestocotizador","tunel"],["recordatorios","borde"]]'),
    ('van por el borde y calify y hefestocotizador por túnel;',
     'y recordatorios van por el borde y calify y hefestocotizador por túnel;'),
])
cambiar("tests/multi-servidor.bats", [
    ('== ["portal", "control", "calify", "hefestocotizador"]',
     '== ["portal", "control", "calify", "hefestocotizador", "recordatorios"]')])

# 3. Recordatorios ya no es un MVP de Coolify: el ejemplo de «servicio que no es tenant» pasa a uno genérico.
cambiar("README.md", [
    ("(p. ej. el MVP de Recordatorios en Coolify, sin `cl.hefesto.client_id`)",
     "(p. ej. un MVP desplegado en Coolify, sin `cl.hefesto.client_id`)"),
    ("`tenants_host_deriva_servicios: [{nombre: recordatorios, uuid: <uuid del recurso>}]`",
     "`tenants_host_deriva_servicios: [{nombre: <servicio>, uuid: <uuid del recurso>}]`")])
cambiar("roles/tenants_host/defaults/main.yml", [
    ("# Servicios de Coolify que NO son tenants (p. ej. el MVP de Recordatorios):",
     "# Servicios de Coolify que NO son tenants (p. ej. un MVP):")])
cambiar("roles/tenants_host/files/hefesto-deriva", [
    ("NO es tenant (p. ej. el MVP de\n#                                                       Recordatorios); pasa",
     "NO es tenant (p. ej. un MVP\n#                                                       de Coolify); pasa")])
PY
~/bin/carga-segura isla-recordatorios-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 '~/bin/carga-segura isla-recordatorios-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-recordatorios.bats tests/isla-cotizador.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 '~/bin/carga-segura isla-recordatorios-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-entrada.bats tests/multi-servidor.bats tests/deriva.bats tests/borde.bats tests/islas.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 'yamllint -s group_vars/contabo/vars.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios 1 'test "$(git diff --name-only 53ab066 | LC_ALL=C sort | tr "\n" " ")" = "README.md group_vars/contabo/vars.yml roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva tests/isla-calify.bats tests/isla-cotizador.bats tests/isla-recordatorios.bats tests/islas-entrada.bats tests/multi-servidor.bats "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers' ':!README.md' ':!group_vars/contabo/vars.yml' ':!roles/tenants_host/defaults/main.yml' ':!roles/tenants_host/files/hefesto-deriva' ':!tests/isla-calify.bats' ':!tests/isla-cotizador.bats' ':!tests/isla-recordatorios.bats' ':!tests/islas-entrada.bats' ':!tests/multi-servidor.bats')"
git -c core.fsmonitor=false commit --only -m "islas: alta de la isla recordatorios (sin runner, borde, imagen GHCR, respaldo mariadb) y el ejemplo de servicio que no es tenant deja de nombrarla como MVP de Coolify" -- README.md group_vars/contabo/vars.yml roles/tenants_host/defaults/main.yml roles/tenants_host/files/hefesto-deriva tests/isla-calify.bats tests/isla-cotizador.bats tests/isla-recordatorios.bats tests/islas-entrada.bats tests/multi-servidor.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count 53ab066..HEAD)" = 1 && test "$(git rev-list --count --merges 53ab066..HEAD)" = 0'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura isla-recordatorios-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura isla-recordatorios-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-recordatorios final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers')"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Crítica 1 de isla-recordatorios: subagente sonnet de la sesión del arquitecto, solo lectura (6-dic; Codex y claude -p sin cuota hasta el 10-dic, Copilot rc=6 en la cadena oficial) en `minimax/isla-recordatorios/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica 1 de isla-recordatorios: subagente sonnet de la sesión del arquitecto, solo lectura (6-dic; Codex y claude -p sin cuota hasta el 10-dic, Copilot rc=6 en la cadena oficial)
>
> Sin defectos reales; comprobado aplicando el guion a una copia de 53ab066 en el scratchpad (sin red, docker ni ansible). 3 bloques guion; bash -n en verde; heredocs entrecomillados. Las 12 anclas aparecen exactamente una vez (incluido el salto de línea de hefesto-deriva). Rojo: con solo el test nuevo fallan el 1 (falta la isla) y el 3 (menciones a Coolify); el 2 pasa. Verde: isla-recordatorios + isla-cotizador 7/7, y el test de validación conjunta fallaría sin el relleno de recordatorios. isla-calify, islas-entrada, multi-servidor, deriva, borde, islas, apex-pages-guarda, documentacion-desfasada, sondeo-kuma y firewall-cloudflare sin not ok. La entrada cumple roles/islas/tasks/validar.yml (borde, runner booleano, ghcr exacto, env sin ISLA_* ni PENDIENTE, sin choques; secretos al .env y token GHCR como archivo) y el dump mariadb root/MARIADB_ROOT_PASSWORD cumple roles/respaldos/tasks/validar.yml. yamllint 0, gitleaks sin hallazgos, los 8 comandos de verificar.sh literales entre cuerpo y guion, git diff en orden C con el archivo nuevo tras el git add. Sin docker ni red.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 53ab066 (punta de feature/isla-cotizador, PR #91). Crítica de un subagente sonnet: Codex y claude -p sin cuota hasta el 10-dic y Copilot sin respuesta en la cadena oficial (rc=6).

## Fuera de alcance

- Aplicar en Contabo, cargar secretos o la clave restic (César, con su age, tras el hito de dev-8e).
- MAIL_*, BACKUP_*, AWS_* y SENTRY_LARAVEL_DSN; el repo recordatorios (carril de dev-00); `tests/deriva.bats`.
- Push, PR y final remoto (los hace el arquitecto). Docker no. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
