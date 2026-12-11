# isla-cotizador: alta de la isla hefestocotizador en Contabo (sin runner, túnel, admin por VPN, GHCR, respaldo)

Base de la revisión: `bec4ed05e5eff6b393899af3b766e1c2b940afb7` (punta de `main`, merge de #88). HEAD esperado al
empezar: `bec4ed0`. Rama `feature/isla-cotizador`, PR nuevo contra `main`. Zona sensible (infra-contabo).

## Diagnóstico

- Encargo de dev-8e (coordinador, 4-dic): isla para `Hefesto-spa/hefesto-cotizador` con `runner: false` y bloque
  `ghcr`, como calify (auditoría A-2); entrada por túnel; admin solo por VPN; `HEFESTO_VPN_CIDRS=10.77.0.0/24`;
  uid 2111, puerto 18012, admin 18014, subred 10.210.11.0/24. César fijó el dominio `cotizador.hefesto-studio.cl`
  como definitivo. No se aplica en Contabo sin el hito de dev-8e.
- Contrato de la app (dev-9c, carril del cotizador): `docker-compose.endurecido.yml` con api, backoffice, worker y
  scheduler en `ghcr.io/hefesto-spa/hefesto-cotizador:<sha>`, cloudflared → `api:8000` (sin gateway ni
  cloudflared-admin), backoffice en `${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}`, db `postgres:17-alpine` con
  `container_name ${ISLA_SLUG}-db`, base `sistema`. Roles separados como calify (hallazgo de seguridad del 6-dic,
  adoptado por dev-00): `cotizador_admin` (POSTGRES_PASSWORD_FILE ← DB_ADMIN_PASSWORD, hace el pg_dump) y
  `cotizador_app` (← DB_PASSWORD, sin SUPERUSER ni BYPASSRLS, lo crea el init). Secretos por consumidor:
  app 82:82 (APP_KEY, DB_PASSWORD, REDIS_PASSWORD, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY), db 70:70
  (DB_ADMIN_PASSWORD, DB_PASSWORD),
  redis 999:1000 (REDIS_PASSWORD), cloudflared 65532:65532 (CLOUDFLARED_TUNNEL_TOKEN).
- El rol ya pone en el `.env` ISLA_SLUG, ISLA_PUERTO, ISLA_BIND_IP, ISLA_DATOS, ISLA_SECRETOS, ISLA_PUERTO_ADMIN,
  APP_URL, TRUSTED_PROXIES y CLOUDFLARED_IMAGEN (`roles/islas/templates/app.env.j2:20-46`); la isla agrega en `env`
  solo ADMIN_URL y HEFESTO_VPN_CIDRS. `HEFESTO_GW_TRUSTED_PROXIES` NO puede ir en `env` sin campo `gw`
  (`roles/islas/tasks/validar.yml:172-173,196`): el compose de la app lo toma por omisión.
- **Fuera del inventario por ahora: AWS_ENDPOINT y AWS_BUCKET** (no secretos; el compose los exige). Su valor (bucket
  R2 del cotizador) lo decide César; `env` no admite `PENDIENTE` (`validar.yml:42`). Se agregan en otro carril antes del
  primer despliegue; sin ellos `isla-desplegar` falla en `up` y no publica nada.
- Choques: `git grep` de 2111, 18012, 18014 y 10.210.11 fuera de `tests/` no da nada; el test 3 lo fija.
- Tests que fijan la lista real de islas de Contabo y cambian: `tests/isla-calify.bats:285-289` (valida portal,
  control y calify con sus secretos: se filtra la isla nueva, que valida `tests/isla-cotizador.bats`),
  `tests/islas-entrada.bats:121`, `tests/multi-servidor.bats:126`. Los de respaldos usan fixtures propios.
- Respaldo: `roles/respaldos/vars/main.yml:22` convierte cada isla con `respaldo` en el repo `isla-<slug>`, y
  `roles/respaldos/tasks/validar.yml:196-202` exige su clave restic en sops: la carga César con
  `make respaldo-clave REPO=isla-hefestocotizador` antes del apply (como calify). Ningún test de CI lee sops real para
  eso (`tests/multi-servidor.bats:128-129` fija las claves que hay hoy y no cambia).
- Prueba en seco (4-dic, worktree desechable `_prueba-cotizador` desde `bec4ed0`): con solo el test nuevo, 3 de 4 fallan
  (rojo); con la entrada y los tres tests ajustados, `bats` de los 4 archivos da 46/46 `ok`; con un `# PENDIENTE` en el
  bloque de la isla el test 2 falla. Tras la crítica 1 se repitió con `git add`, la comprobación de diff y el commit.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es una entrada de inventario YAML y sus tests.

## Tarea 1: la isla hefestocotizador en `islas_lista` y su test

1. `tests/isla-cotizador.bats` (nuevo), literal:

```bash
#!/usr/bin/env bats
# Isla del cotizador (Hefesto-spa/hefesto-cotizador), plan isla-cotizador: alta en group_vars/contabo/vars.yml SIN
# runner (auditoría A-2, como calify: despliega con isla-desplegar e imagen de GHCR), entrada por túnel con el admin
# solo por la VPN, login a GHCR de solo lectura, sin gateway (cloudflared → api), un archivo por secreto y
# consumidor, y respaldo pg_dump. El inventario
# lleva solo NOMBRES de secretos; los valores los carga el dueño en sops.
bats_require_minimum_version 1.5.0
load ayudante

I="$RAIZ/roles/islas"
CONTABO="$RAIZ/group_vars/contabo/vars.yml"
RELLENO=$(printf 'x%.0s' {1..24})

# inventario: group_vars/contabo/vars.yml como JSON.
inventario() { python3 -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$CONTABO"; }
# cotizador: la entrada hefestocotizador de islas_lista (vacío si no está).
cotizador() { inventario | jq -c '.islas_lista[] | select(.slug == "hefestocotizador")'; }
# secretos: relleno con los nombres que exige cada isla de Contabo (nunca valores reales).
secretos() {
  jq -cn --arg r "$RELLENO" '{
    portal: {DB_PASSWORD: ("pd" + $r), DB_ROOT_PASSWORD: ("pr" + $r), REDIS_PASSWORD: ("px" + $r), APP_KEY: ("pk" + $r)},
    control: {DB_ROOT_PASSWORD: ("cr" + $r), DB_PASSWORD: ("cd" + $r), N8N_ENCRYPTION_KEY: ("cn" + $r)},
    calify: {APP_KEY: ("k" + $r), DB_PASSWORD: ("d" + $r), DB_ADMIN_PASSWORD: ("a" + $r), REDIS_PASSWORD: ("re" + $r),
      GW_REDIS_PASSWORD: ("gr" + $r), GW_UPSTREAM_SECRET: ("gu" + $r), GW_SESSION_SECRET: ("gs" + $r),
      GW_KEY_SECRET: ("gk" + $r), AWS_ACCESS_KEY_ID: ("ai" + $r), AWS_SECRET_ACCESS_KEY: ("as" + $r),
      CLOUDFLARED_TUNNEL_TOKEN: ("t" + $r), GHCR_READ_TOKEN: ("gh" + $r)},
    hefestocotizador: {APP_KEY: ("qk" + $r), DB_PASSWORD: ("qd" + $r), DB_ADMIN_PASSWORD: ("qm" + $r), REDIS_PASSWORD: ("qx" + $r),
      AWS_ACCESS_KEY_ID: ("qa" + $r), AWS_SECRET_ACCESS_KEY: ("qs" + $r),
      CLOUDFLARED_TUNNEL_TOKEN: ("qt" + $r), GHCR_READ_TOKEN: ("qg" + $r)}}'
}
validar_contabo() {
  local islas comp
  islas=$(inventario | jq -c '{islas_lista, islas_sitios_activo, islas_sitios_redirecciones, islas_sitios_coolify,
    islas_sitios_islas, islas_sitios_reservados, islas_sitios_comodin, islas_caddy_tls, islas_caddy_tls_solo_vpn}')
  comp=$(jq -cn --arg r "$RELLENO" '{pg_portal_reader: ("a" + $r), hmac_portal_n8n: ("b" + $r),
    token_anonimizador: ("c" + $r), pg_n8n_writer: ("d" + $r)}')
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$I/tasks/validar.yml" \
    -e "@$I/defaults/main.yml" -e islas_activo=true -e "$islas" -e "{\"islas_secretos\": $1}" \
    -e "{\"islas_secretos_compartidos\": $comp}" </dev/null 2>&1
}

@test "cotizador: la isla hefestocotizador está en islas_lista con su contrato (sin runner, túnel, admin por VPN)" {
  local c
  c=$(cotizador)
  [ -n "$c" ] || { echo "falta la isla hefestocotizador en islas_lista de $CONTABO"; false; }
  [ "$(jq -c '[.entrada, .runner, .uid, .puerto, .subred, .dominio, .repo]' <<<"$c")" = \
    '["tunel",false,2111,18012,"10.210.11.0/24","cotizador.hefesto-studio.cl","Hefesto-spa/hefesto-cotizador"]' ]
  [ "$(jq -c '.puertos' <<<"$c")" = \
    '{"admin":{"puerto":18014,"dominio":"admin-cotizador.hefesto-studio.cl","solo_vpn":true}}' ]
  [ "$(jq -c '.ghcr' <<<"$c")" = '{"registro":"ghcr.io","usuario":"buguenocesar92","token":"GHCR_READ_TOKEN"}' ]
  [ "$(jq -c '.env' <<<"$c")" = '{"ADMIN_URL":"https://admin-cotizador.hefesto-studio.cl","HEFESTO_VPN_CIDRS":"10.77.0.0/24"}' ]
  [ "$(jq -c '.recursos' <<<"$c")" = '{"cpus":3,"memoria":"3G","pids":2048}' ]
  [ "$(jq -c '.secretos_requeridos' <<<"$c")" = \
    '["APP_KEY","DB_PASSWORD","DB_ADMIN_PASSWORD","REDIS_PASSWORD","AWS_ACCESS_KEY_ID","AWS_SECRET_ACCESS_KEY","CLOUDFLARED_TUNNEL_TOKEN"]' ]
  [ "$(jq -cS '.secretos_archivos' <<<"$c")" = "$(jq -cnS '{
    app: {uid: 82, gid: 82, archivos: {app_key: "APP_KEY", db_password: "DB_PASSWORD", redis_password: "REDIS_PASSWORD",
      aws_access_key_id: "AWS_ACCESS_KEY_ID", aws_secret_access_key: "AWS_SECRET_ACCESS_KEY"}},
    db: {uid: 70, gid: 70, archivos: {db_admin_password: "DB_ADMIN_PASSWORD", db_password: "DB_PASSWORD"}},
    redis: {uid: 999, gid: 1000, archivos: {redis_password: "REDIS_PASSWORD"}},
    cloudflared: {uid: 65532, gid: 65532, archivos: {tunnel_token: "CLOUDFLARED_TUNNEL_TOKEN"}}}')" ]
  # Sin gateway: ninguna HEFESTO_GW_* ni campo gw.
  [ "$(jq -c '[(.env | keys[] | select(startswith("HEFESTO_GW_"))), (.gw // empty)] | length' <<<"$c")" -eq 0 ]
  [ "$(jq -c '.respaldo' <<<"$c")" = '{"plan":"premium","dumps":[{"nombre":"cotizador","contenedor":"hefestocotizador-db","motor":"postgres","base":"sistema","usuario":"cotizador_admin","variable_clave":"POSTGRES_PASSWORD_FILE"}],"excluir":["/srv/islas/hefestocotizador/datos/postgres"]}' ]
  [ "$(jq -c 'keys' <<<"$c")" = \
    '["dominio","entrada","env","ghcr","puerto","puertos","recursos","repo","respaldo","runner","secretos_archivos","secretos_requeridos","slug","subred","uid"]' ]
  [ "$(grep -c PENDIENTE <<<"$c")" -eq 0 ]
}

@test "cotizador: el dominio es definitivo: ningún PENDIENTE en el bloque de la isla" {
  # El bloque: desde su «- slug:» hasta la primera línea con menos de 4 espacios (otra isla, comentario o clave).
  local bloque
  bloque=$(awk '/^  - slug: hefestocotizador$/{p=1; next} p && /^ {0,3}[^ ]/{exit} p' "$CONTABO")
  grep -q 'dominio: cotizador.hefesto-studio.cl' <<<"$bloque"
  [ "$(grep -c PENDIENTE <<<"$bloque")" -eq 0 ]
}

@test "cotizador: uid, puertos, subred y dominios no chocan con las otras islas de Contabo" {
  local otras
  otras=$(inventario | jq -c '[.islas_lista[] | select(.slug != "hefestocotizador")]')
  [ "$(jq '[.[] | .uid] | index(2111)' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .puerto, (.puertos // {} | .[] | .puerto)] | map(select(. == 18012 or . == 18014)) | length' <<<"$otras")" -eq 0 ]
  [ "$(jq '[.[] | .subred] | index("10.210.11.0/24")' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .dominio, (.puertos // {} | .[] | .dominio // empty)] | map(select(test("cotizador"))) | length' <<<"$otras")" -eq 0 ]
}

@test "cotizador: las cuatro islas de Contabo pasan juntas la validación del rol islas; sin GHCR_READ_TOKEN, AWS_SECRET_ACCESS_KEY ni DB_ADMIN_PASSWORD, no" {
  run validar_contabo "$(secretos)"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar_contabo "$(secretos | jq -c 'del(.hefestocotizador.GHCR_READ_TOKEN)')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"hefestocotizador"*"GHCR_READ_TOKEN"* ]]
  [[ "$output" != *"$RELLENO"* ]]
  run validar_contabo "$(secretos | jq -c 'del(.hefestocotizador.AWS_SECRET_ACCESS_KEY)')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"hefestocotizador"*"AWS_SECRET_ACCESS_KEY"* ]]
  [[ "$output" != *"$RELLENO"* ]]
  run validar_contabo "$(secretos | jq -c 'del(.hefestocotizador.DB_ADMIN_PASSWORD)')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"hefestocotizador"*"DB_ADMIN_PASSWORD"* ]]
  [[ "$output" != *"$RELLENO"* ]]
}
```

2. La entrada en `group_vars/contabo/vars.yml` (después de calify) y el ajuste de los tres tests los aplica este
   script, con reemplazos exactos y `assert count == 1`:

```python
import sys
raiz = sys.argv[1]

# 1. group_vars/contabo/vars.yml: la isla hefestocotizador, justo después de calify.
p = f"{raiz}/group_vars/contabo/vars.yml"
s = open(p, encoding="utf-8").read()
ancla = "      excluir:\n        - /srv/islas/calify/datos/postgres\n"
assert s.count(ancla) == 1, s.count(ancla)
nuevo = """
  # hefesto-cotizador (Hefesto-spa/hefesto-cotizador): isla SIN runner (auditoría A-2), como calify. Despliega con
  # isla-desplegar desde ~/repo e imagen de GHCR (hefesto-cotizador, etiqueta = sha de main, nunca latest):
  # ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" isla-desplegar <sha>.
  - slug: hefestocotizador
    # API pública SOLO por Cloudflare Tunnel (cloudflared → api:8000, sin gateway; la API trae su throttle
    # cotizador.public): el borde no publica nada de esta isla.
    entrada: tunel
    runner: false
    uid: 2111
    # Reservado (ISLA_PUERTO); con entrada tunel no lo publica nada ni tiene regla en ufw.
    puerto: 18012
    subred: 10.210.11.0/24
    # Dominio definitivo (César, 2026-12-04).
    dominio: cotizador.hefesto-studio.cl
    repo: Hefesto-spa/hefesto-cotizador
    # Login a GHCR de solo lectura (read:packages) antes de cada despliegue; lee hefesto-cotizador. token es el
    # NOMBRE de la variable de sops, nunca su valor.
    ghcr: {registro: ghcr.io, usuario: buguenocesar92, token: GHCR_READ_TOKEN}
    recursos: {cpus: 3, memoria: 3G, pids: 2048}
    puertos:
      # Backoffice Filament SOLO por la VPN: el compose publica backoffice en ${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}
      # (sin cloudflared-admin ni Access).
      admin: {puerto: 18014, dominio: admin-cotizador.hefesto-studio.cl, solo_vpn: true}
    env:
      ADMIN_URL: https://admin-cotizador.hefesto-studio.cl
      # Rango de la VPN de Contabo (wg_subred) que el backoffice acepta.
      HEFESTO_VPN_CIDRS: 10.77.0.0/24
    # Todos van como archivo (ninguno queda en el .env). Aleatorios con make isla-secretos (nunca impresos); los de
    # fuera (AWS_*, token del túnel, GHCR) con make isla-secreto-pegar.
    secretos_requeridos: [APP_KEY, DB_PASSWORD, DB_ADMIN_PASSWORD, REDIS_PASSWORD, AWS_ACCESS_KEY_ID,
                          AWS_SECRET_ACCESS_KEY, CLOUDFLARED_TUNNEL_TOKEN]
    # Un archivo por secreto y por consumidor, del uid del contenedor que lo lee (compose endurecido, `secrets:`).
    secretos_archivos:
      # api, backoffice, worker y scheduler (www-data de la imagen alpine: 82:82).
      app:
        uid: 82
        gid: 82
        archivos: {app_key: APP_KEY, db_password: DB_PASSWORD, redis_password: REDIS_PASSWORD,
                   aws_access_key_id: AWS_ACCESS_KEY_ID, aws_secret_access_key: AWS_SECRET_ACCESS_KEY}
      # postgres de la imagen alpine (70:70): rol de administración cotizador_admin (POSTGRES_PASSWORD_FILE) y la clave
      # del rol de aplicación cotizador_app (sin SUPERUSER ni BYPASSRLS), que crea el init. Base sistema.
      db: {uid: 70, gid: 70, archivos: {db_admin_password: DB_ADMIN_PASSWORD, db_password: DB_PASSWORD}}
      redis: {uid: 999, gid: 1000, archivos: {redis_password: REDIS_PASSWORD}}
      cloudflared: {uid: 65532, gid: 65532, archivos: {tunnel_token: CLOUDFLARED_TUNNEL_TOKEN}}
    respaldo:
      plan: premium
      # pg_dump -Fc dentro de hefestocotizador-db con el rol de administración (dueño de todo); la clave se lee
      # DENTRO del contenedor del archivo de POSTGRES_PASSWORD_FILE. La clave restic isla-hefestocotizador la carga
      # César en sops (make respaldo-clave).
      dumps:
        - {nombre: cotizador, contenedor: hefestocotizador-db, motor: postgres, base: sistema, usuario: cotizador_admin,
           variable_clave: POSTGRES_PASSWORD_FILE}
      excluir:
        - /srv/islas/hefestocotizador/datos/postgres
"""
s = s.replace(ancla, ancla + nuevo)
open(p, "w", encoding="utf-8").write(s)

# 2. Tests que fijan la lista de islas de Contabo.
def reemplazar(ruta, viejo, nuevo_txt):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo_txt))

# isla-calify.bats valida portal, control y calify: la isla nueva la valida tests/isla-cotizador.bats.
reemplazar("tests/isla-calify.bats",
           "islas_sitios_reservados, islas_sitios_comodin, islas_caddy_tls, islas_caddy_tls_solo_vpn}')\n"
           "  [ \"$(jq -c '[.islas_lista[].slug]' <<<\"$islas\")\" = '[\"portal\",\"control\",\"calify\"]' ]\n",
           "islas_sitios_reservados, islas_sitios_comodin, islas_caddy_tls, islas_caddy_tls_solo_vpn}\n"
           "      | .islas_lista |= map(select(.slug != \"hefestocotizador\"))')\n"
           "  [ \"$(jq -c '[.islas_lista[].slug]' <<<\"$islas\")\" = '[\"portal\",\"control\",\"calify\"]' ]\n")
reemplazar("tests/islas-entrada.bats",
           "'[[\"portal\",\"borde\"],[\"control\",\"borde\"],[\"calify\",\"tunel\"]]'",
           "'[[\"portal\",\"borde\"],[\"control\",\"borde\"],[\"calify\",\"tunel\"],[\"hefestocotizador\",\"tunel\"]]'")
reemplazar("tests/islas-entrada.bats",
           '@test "entrada: en contabo portal y control van por el borde y calify por túnel;',
           '@test "entrada: en contabo portal y control van por el borde y calify y hefestocotizador por túnel;')
reemplazar("tests/multi-servidor.bats",
           '== ["portal", "control", "calify"]',
           '== ["portal", "control", "calify", "hefestocotizador"]')
```

3. `git add -- tests/isla-cotizador.bats` (archivo nuevo: sin esto `git diff --name-only bec4ed0` no lo lista y
   `git commit --only` lo rechaza por pathspec).

Verificación:
- Rojo (solo el test nuevo, sin la entrada): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 --rojo '~/bin/carga-segura isla-cotizador-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-cotizador.bats'` → falla (`rojo=1 exit=1`).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 '~/bin/carga-segura isla-cotizador-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-cotizador.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 '~/bin/carga-segura isla-cotizador-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-entrada.bats tests/multi-servidor.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 'test "$(git diff --name-only bec4ed0 | LC_ALL=C sort | tr "\n" " ")" = "group_vars/contabo/vars.yml tests/isla-calify.bats tests/isla-cotizador.bats tests/islas-entrada.bats tests/multi-servidor.bats "'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 'yamllint -s group_vars/contabo/vars.yml'` → 0 (el job Lint de CI corre `yamllint -s .`; `.yamllint` fija 120 columnas).

Commit: `git -c core.fsmonitor=false commit --only -m "islas: alta de la isla hefestocotizador (sin runner, túnel, admin solo por VPN, imagen GHCR, secretos por consumidor y respaldo pg_dump), para desplegar el cotizador con isla-desplegar" -- group_vars/contabo/vars.yml tests/isla-calify.bats tests/isla-cotizador.bats tests/islas-entrada.bats tests/multi-servidor.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count bec4ed0..HEAD)" = 1 && test "$(git rev-list --count --merges bec4ed0..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador final 'universal-pattern-detector --with-semgrep .'`

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: aquí analiza 0 archivos (limitación de la herramienta, como en
#80, #83 y #84). La evidencia sustituta es la suite bats completa del job «Tests (bats)» y el job Lint (yamllint).

### Final remoto (solo el arquitecto)

Tras empujar `feature/isla-cotizador` y abrir el PR contra `main`, sin bloque guion:

- `bash $S/verificar.sh isla-cotizador final 'P=$(gh pr list -R Hefesto-spa/infra-contabo --head feature/isla-cotizador --json number -q ".[0].number") && test -n "$P" && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh isla-cotizador final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/isla-cotizador --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && test "$(grep -cE "(^|[[:space:]])ok [0-9]+ cotizador: " <<<"$L")" = 4 && ! grep -qE "ok [0-9]+ cotizador: .*# skip" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-isla-cotizador isla-cotizador`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`: el plan
trae el contenido literal (regla 6 del guion). Matar procesos solo por PID propio, nunca pkill/killall por patrón.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse bec4ed0)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, git reset -q -- tests/isla-cotizador.bats; git checkout -- group_vars tests;
# rm -f tests/isla-cotizador.bats antes de --desde
cat > tests/isla-cotizador.bats <<'FIN_BATS'
#!/usr/bin/env bats
# Isla del cotizador (Hefesto-spa/hefesto-cotizador), plan isla-cotizador: alta en group_vars/contabo/vars.yml SIN
# runner (auditoría A-2, como calify: despliega con isla-desplegar e imagen de GHCR), entrada por túnel con el admin
# solo por la VPN, login a GHCR de solo lectura, sin gateway (cloudflared → api), un archivo por secreto y
# consumidor, y respaldo pg_dump. El inventario
# lleva solo NOMBRES de secretos; los valores los carga el dueño en sops.
bats_require_minimum_version 1.5.0
load ayudante

I="$RAIZ/roles/islas"
CONTABO="$RAIZ/group_vars/contabo/vars.yml"
RELLENO=$(printf 'x%.0s' {1..24})

# inventario: group_vars/contabo/vars.yml como JSON.
inventario() { python3 -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' "$CONTABO"; }
# cotizador: la entrada hefestocotizador de islas_lista (vacío si no está).
cotizador() { inventario | jq -c '.islas_lista[] | select(.slug == "hefestocotizador")'; }
# secretos: relleno con los nombres que exige cada isla de Contabo (nunca valores reales).
secretos() {
  jq -cn --arg r "$RELLENO" '{
    portal: {DB_PASSWORD: ("pd" + $r), DB_ROOT_PASSWORD: ("pr" + $r), REDIS_PASSWORD: ("px" + $r), APP_KEY: ("pk" + $r)},
    control: {DB_ROOT_PASSWORD: ("cr" + $r), DB_PASSWORD: ("cd" + $r), N8N_ENCRYPTION_KEY: ("cn" + $r)},
    calify: {APP_KEY: ("k" + $r), DB_PASSWORD: ("d" + $r), DB_ADMIN_PASSWORD: ("a" + $r), REDIS_PASSWORD: ("re" + $r),
      GW_REDIS_PASSWORD: ("gr" + $r), GW_UPSTREAM_SECRET: ("gu" + $r), GW_SESSION_SECRET: ("gs" + $r),
      GW_KEY_SECRET: ("gk" + $r), AWS_ACCESS_KEY_ID: ("ai" + $r), AWS_SECRET_ACCESS_KEY: ("as" + $r),
      CLOUDFLARED_TUNNEL_TOKEN: ("t" + $r), GHCR_READ_TOKEN: ("gh" + $r)},
    hefestocotizador: {APP_KEY: ("qk" + $r), DB_PASSWORD: ("qd" + $r), DB_ADMIN_PASSWORD: ("qm" + $r), REDIS_PASSWORD: ("qx" + $r),
      AWS_ACCESS_KEY_ID: ("qa" + $r), AWS_SECRET_ACCESS_KEY: ("qs" + $r),
      CLOUDFLARED_TUNNEL_TOKEN: ("qt" + $r), GHCR_READ_TOKEN: ("qg" + $r)}}'
}
validar_contabo() {
  local islas comp
  islas=$(inventario | jq -c '{islas_lista, islas_sitios_activo, islas_sitios_redirecciones, islas_sitios_coolify,
    islas_sitios_islas, islas_sitios_reservados, islas_sitios_comodin, islas_caddy_tls, islas_caddy_tls_solo_vpn}')
  comp=$(jq -cn --arg r "$RELLENO" '{pg_portal_reader: ("a" + $r), hmac_portal_n8n: ("b" + $r),
    token_anonimizador: ("c" + $r), pg_n8n_writer: ("d" + $r)}')
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$I/tasks/validar.yml" \
    -e "@$I/defaults/main.yml" -e islas_activo=true -e "$islas" -e "{\"islas_secretos\": $1}" \
    -e "{\"islas_secretos_compartidos\": $comp}" </dev/null 2>&1
}

@test "cotizador: la isla hefestocotizador está en islas_lista con su contrato (sin runner, túnel, admin por VPN)" {
  local c
  c=$(cotizador)
  [ -n "$c" ] || { echo "falta la isla hefestocotizador en islas_lista de $CONTABO"; false; }
  [ "$(jq -c '[.entrada, .runner, .uid, .puerto, .subred, .dominio, .repo]' <<<"$c")" = \
    '["tunel",false,2111,18012,"10.210.11.0/24","cotizador.hefesto-studio.cl","Hefesto-spa/hefesto-cotizador"]' ]
  [ "$(jq -c '.puertos' <<<"$c")" = \
    '{"admin":{"puerto":18014,"dominio":"admin-cotizador.hefesto-studio.cl","solo_vpn":true}}' ]
  [ "$(jq -c '.ghcr' <<<"$c")" = '{"registro":"ghcr.io","usuario":"buguenocesar92","token":"GHCR_READ_TOKEN"}' ]
  [ "$(jq -c '.env' <<<"$c")" = '{"ADMIN_URL":"https://admin-cotizador.hefesto-studio.cl","HEFESTO_VPN_CIDRS":"10.77.0.0/24"}' ]
  [ "$(jq -c '.recursos' <<<"$c")" = '{"cpus":3,"memoria":"3G","pids":2048}' ]
  [ "$(jq -c '.secretos_requeridos' <<<"$c")" = \
    '["APP_KEY","DB_PASSWORD","DB_ADMIN_PASSWORD","REDIS_PASSWORD","AWS_ACCESS_KEY_ID","AWS_SECRET_ACCESS_KEY","CLOUDFLARED_TUNNEL_TOKEN"]' ]
  [ "$(jq -cS '.secretos_archivos' <<<"$c")" = "$(jq -cnS '{
    app: {uid: 82, gid: 82, archivos: {app_key: "APP_KEY", db_password: "DB_PASSWORD", redis_password: "REDIS_PASSWORD",
      aws_access_key_id: "AWS_ACCESS_KEY_ID", aws_secret_access_key: "AWS_SECRET_ACCESS_KEY"}},
    db: {uid: 70, gid: 70, archivos: {db_admin_password: "DB_ADMIN_PASSWORD", db_password: "DB_PASSWORD"}},
    redis: {uid: 999, gid: 1000, archivos: {redis_password: "REDIS_PASSWORD"}},
    cloudflared: {uid: 65532, gid: 65532, archivos: {tunnel_token: "CLOUDFLARED_TUNNEL_TOKEN"}}}')" ]
  # Sin gateway: ninguna HEFESTO_GW_* ni campo gw.
  [ "$(jq -c '[(.env | keys[] | select(startswith("HEFESTO_GW_"))), (.gw // empty)] | length' <<<"$c")" -eq 0 ]
  [ "$(jq -c '.respaldo' <<<"$c")" = '{"plan":"premium","dumps":[{"nombre":"cotizador","contenedor":"hefestocotizador-db","motor":"postgres","base":"sistema","usuario":"cotizador_admin","variable_clave":"POSTGRES_PASSWORD_FILE"}],"excluir":["/srv/islas/hefestocotizador/datos/postgres"]}' ]
  [ "$(jq -c 'keys' <<<"$c")" = \
    '["dominio","entrada","env","ghcr","puerto","puertos","recursos","repo","respaldo","runner","secretos_archivos","secretos_requeridos","slug","subred","uid"]' ]
  [ "$(grep -c PENDIENTE <<<"$c")" -eq 0 ]
}

@test "cotizador: el dominio es definitivo: ningún PENDIENTE en el bloque de la isla" {
  # El bloque: desde su «- slug:» hasta la primera línea con menos de 4 espacios (otra isla, comentario o clave).
  local bloque
  bloque=$(awk '/^  - slug: hefestocotizador$/{p=1; next} p && /^ {0,3}[^ ]/{exit} p' "$CONTABO")
  grep -q 'dominio: cotizador.hefesto-studio.cl' <<<"$bloque"
  [ "$(grep -c PENDIENTE <<<"$bloque")" -eq 0 ]
}

@test "cotizador: uid, puertos, subred y dominios no chocan con las otras islas de Contabo" {
  local otras
  otras=$(inventario | jq -c '[.islas_lista[] | select(.slug != "hefestocotizador")]')
  [ "$(jq '[.[] | .uid] | index(2111)' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .puerto, (.puertos // {} | .[] | .puerto)] | map(select(. == 18012 or . == 18014)) | length' <<<"$otras")" -eq 0 ]
  [ "$(jq '[.[] | .subred] | index("10.210.11.0/24")' <<<"$otras")" = null ]
  [ "$(jq '[.[] | .dominio, (.puertos // {} | .[] | .dominio // empty)] | map(select(test("cotizador"))) | length' <<<"$otras")" -eq 0 ]
}

@test "cotizador: las cuatro islas de Contabo pasan juntas la validación del rol islas; sin GHCR_READ_TOKEN, AWS_SECRET_ACCESS_KEY ni DB_ADMIN_PASSWORD, no" {
  run validar_contabo "$(secretos)"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar_contabo "$(secretos | jq -c 'del(.hefestocotizador.GHCR_READ_TOKEN)')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"hefestocotizador"*"GHCR_READ_TOKEN"* ]]
  [[ "$output" != *"$RELLENO"* ]]
  run validar_contabo "$(secretos | jq -c 'del(.hefestocotizador.AWS_SECRET_ACCESS_KEY)')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"hefestocotizador"*"AWS_SECRET_ACCESS_KEY"* ]]
  [[ "$output" != *"$RELLENO"* ]]
  run validar_contabo "$(secretos | jq -c 'del(.hefestocotizador.DB_ADMIN_PASSWORD)')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"hefestocotizador"*"DB_ADMIN_PASSWORD"* ]]
  [[ "$output" != *"$RELLENO"* ]]
}
FIN_BATS
~/bin/carga-segura isla-cotizador-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 --rojo '~/bin/carga-segura isla-cotizador-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-cotizador.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
python3 - . <<'PY'
import sys
raiz = sys.argv[1]

# 1. group_vars/contabo/vars.yml: la isla hefestocotizador, justo después de calify.
p = f"{raiz}/group_vars/contabo/vars.yml"
s = open(p, encoding="utf-8").read()
ancla = "      excluir:\n        - /srv/islas/calify/datos/postgres\n"
assert s.count(ancla) == 1, s.count(ancla)
nuevo = """
  # hefesto-cotizador (Hefesto-spa/hefesto-cotizador): isla SIN runner (auditoría A-2), como calify. Despliega con
  # isla-desplegar desde ~/repo e imagen de GHCR (hefesto-cotizador, etiqueta = sha de main, nunca latest):
  # ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml ISLA_READYZ_SERVICIOS="api backoffice" isla-desplegar <sha>.
  - slug: hefestocotizador
    # API pública SOLO por Cloudflare Tunnel (cloudflared → api:8000, sin gateway; la API trae su throttle
    # cotizador.public): el borde no publica nada de esta isla.
    entrada: tunel
    runner: false
    uid: 2111
    # Reservado (ISLA_PUERTO); con entrada tunel no lo publica nada ni tiene regla en ufw.
    puerto: 18012
    subred: 10.210.11.0/24
    # Dominio definitivo (César, 2026-12-04).
    dominio: cotizador.hefesto-studio.cl
    repo: Hefesto-spa/hefesto-cotizador
    # Login a GHCR de solo lectura (read:packages) antes de cada despliegue; lee hefesto-cotizador. token es el
    # NOMBRE de la variable de sops, nunca su valor.
    ghcr: {registro: ghcr.io, usuario: buguenocesar92, token: GHCR_READ_TOKEN}
    recursos: {cpus: 3, memoria: 3G, pids: 2048}
    puertos:
      # Backoffice Filament SOLO por la VPN: el compose publica backoffice en ${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}
      # (sin cloudflared-admin ni Access).
      admin: {puerto: 18014, dominio: admin-cotizador.hefesto-studio.cl, solo_vpn: true}
    env:
      ADMIN_URL: https://admin-cotizador.hefesto-studio.cl
      # Rango de la VPN de Contabo (wg_subred) que el backoffice acepta.
      HEFESTO_VPN_CIDRS: 10.77.0.0/24
    # Todos van como archivo (ninguno queda en el .env). Aleatorios con make isla-secretos (nunca impresos); los de
    # fuera (AWS_*, token del túnel, GHCR) con make isla-secreto-pegar.
    secretos_requeridos: [APP_KEY, DB_PASSWORD, DB_ADMIN_PASSWORD, REDIS_PASSWORD, AWS_ACCESS_KEY_ID,
                          AWS_SECRET_ACCESS_KEY, CLOUDFLARED_TUNNEL_TOKEN]
    # Un archivo por secreto y por consumidor, del uid del contenedor que lo lee (compose endurecido, `secrets:`).
    secretos_archivos:
      # api, backoffice, worker y scheduler (www-data de la imagen alpine: 82:82).
      app:
        uid: 82
        gid: 82
        archivos: {app_key: APP_KEY, db_password: DB_PASSWORD, redis_password: REDIS_PASSWORD,
                   aws_access_key_id: AWS_ACCESS_KEY_ID, aws_secret_access_key: AWS_SECRET_ACCESS_KEY}
      # postgres de la imagen alpine (70:70): rol de administración cotizador_admin (POSTGRES_PASSWORD_FILE) y la clave
      # del rol de aplicación cotizador_app (sin SUPERUSER ni BYPASSRLS), que crea el init. Base sistema.
      db: {uid: 70, gid: 70, archivos: {db_admin_password: DB_ADMIN_PASSWORD, db_password: DB_PASSWORD}}
      redis: {uid: 999, gid: 1000, archivos: {redis_password: REDIS_PASSWORD}}
      cloudflared: {uid: 65532, gid: 65532, archivos: {tunnel_token: CLOUDFLARED_TUNNEL_TOKEN}}
    respaldo:
      plan: premium
      # pg_dump -Fc dentro de hefestocotizador-db con el rol de administración (dueño de todo); la clave se lee
      # DENTRO del contenedor del archivo de POSTGRES_PASSWORD_FILE. La clave restic isla-hefestocotizador la carga
      # César en sops (make respaldo-clave).
      dumps:
        - {nombre: cotizador, contenedor: hefestocotizador-db, motor: postgres, base: sistema, usuario: cotizador_admin,
           variable_clave: POSTGRES_PASSWORD_FILE}
      excluir:
        - /srv/islas/hefestocotizador/datos/postgres
"""
s = s.replace(ancla, ancla + nuevo)
open(p, "w", encoding="utf-8").write(s)

# 2. Tests que fijan la lista de islas de Contabo.
def reemplazar(ruta, viejo, nuevo_txt):
    p = f"{raiz}/{ruta}"
    t = open(p, encoding="utf-8").read()
    assert t.count(viejo) == 1, (ruta, t.count(viejo))
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo_txt))

# isla-calify.bats valida portal, control y calify: la isla nueva la valida tests/isla-cotizador.bats.
reemplazar("tests/isla-calify.bats",
           "islas_sitios_reservados, islas_sitios_comodin, islas_caddy_tls, islas_caddy_tls_solo_vpn}')\n"
           "  [ \"$(jq -c '[.islas_lista[].slug]' <<<\"$islas\")\" = '[\"portal\",\"control\",\"calify\"]' ]\n",
           "islas_sitios_reservados, islas_sitios_comodin, islas_caddy_tls, islas_caddy_tls_solo_vpn}\n"
           "      | .islas_lista |= map(select(.slug != \"hefestocotizador\"))')\n"
           "  [ \"$(jq -c '[.islas_lista[].slug]' <<<\"$islas\")\" = '[\"portal\",\"control\",\"calify\"]' ]\n")
reemplazar("tests/islas-entrada.bats",
           "'[[\"portal\",\"borde\"],[\"control\",\"borde\"],[\"calify\",\"tunel\"]]'",
           "'[[\"portal\",\"borde\"],[\"control\",\"borde\"],[\"calify\",\"tunel\"],[\"hefestocotizador\",\"tunel\"]]'")
reemplazar("tests/islas-entrada.bats",
           '@test "entrada: en contabo portal y control van por el borde y calify por túnel;',
           '@test "entrada: en contabo portal y control van por el borde y calify y hefestocotizador por túnel;')
reemplazar("tests/multi-servidor.bats",
           '== ["portal", "control", "calify"]',
           '== ["portal", "control", "calify", "hefestocotizador"]')
PY
git add -- tests/isla-cotizador.bats
~/bin/carga-segura isla-cotizador-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 '~/bin/carga-segura isla-cotizador-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-cotizador.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 '~/bin/carga-segura isla-cotizador-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-calify.bats tests/islas-entrada.bats tests/multi-servidor.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 'test "$(git diff --name-only bec4ed0 | LC_ALL=C sort | tr "\n" " ")" = "group_vars/contabo/vars.yml tests/isla-calify.bats tests/isla-cotizador.bats tests/islas-entrada.bats tests/multi-servidor.bats "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador 1 'yamllint -s group_vars/contabo/vars.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers' ':!group_vars/contabo/vars.yml' ':!tests/isla-calify.bats' ':!tests/isla-cotizador.bats' ':!tests/islas-entrada.bats' ':!tests/multi-servidor.bats')"
git -c core.fsmonitor=false commit --only -m "islas: alta de la isla hefestocotizador (sin runner, túnel, admin solo por VPN, imagen GHCR, secretos por consumidor y respaldo pg_dump), para desplegar el cotizador con isla-desplegar" -- group_vars/contabo/vars.yml tests/isla-calify.bats tests/isla-cotizador.bats tests/islas-entrada.bats tests/multi-servidor.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count bec4ed0..HEAD)" = 1 && test "$(git rev-list --count --merges bec4ed0..HEAD)" = 0'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura isla-cotizador-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura isla-cotizador-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh isla-cotizador final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers')"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Crítica 4 de isla-cotizador: subagente sonnet de la sesión del arquitecto, solo lectura, ronda 2 (6-dic) en `minimax/isla-cotizador/critica-claude-4.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica 4 de isla-cotizador: subagente sonnet de la sesión del arquitecto, solo lectura, ronda 2 (6-dic)
>
> Ronda 2: las correcciones están bien aplicadas y no hay objeciones nuevas.
> - Columnas del YAML: los dos bloques `nuevo = """..."""` (cuerpo y guion) son idénticos, ninguna línea supera 120 columnas y ambos parsean como YAML; secretos_requeridos da los 7 nombres en el orden del test y el dump se llama `cotizador`.
> - El comando nuevo de verificar.sh (`yamllint -s group_vars/contabo/vars.yml`) es literal en el cuerpo y en el guion, con su `tail -n 1 ... | grep -qF 'exit=0'`, después de insertar el YAML y antes del commit; corre desde la raíz, donde está `.yamllint`.
> - Línea base: `yamllint -s -c .yamllint group_vars/contabo/vars.yml` en bec4ed0 sale 0.
> - El comentario de recuperación quedó en dos líneas de comentario e incluye el `git reset -q` previo.
> - El resto del plan no cambió y sigue sin defectos con los criterios de la ronda 1 (anclas únicas en bec4ed0, rojo por el motivo pedido, comandos literales, sin docker/red/secretos reales, validar.yml de islas y respaldos satisfechos).
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Objeciones de la ronda 1 corregidas en el plan (crítica 3); la ronda 2 aprueba. Base bec4ed0 (punta de main, merge de #88). La crítica la hace un subagente sonnet porque Codex y claude -p están sin cuota hasta el 10-dic y Copilot no responde en la cadena oficial (rc=6); César exige que la isla no frene producción (dev-8e, 6-dic).

## Fuera de alcance

- Aplicar en Contabo, cargar secretos o la clave restic (los hace César con su age, tras el hito de dev-8e).
- AWS_ENDPOINT y AWS_BUCKET (los decide César; otro carril antes del primer despliegue).
- La isla de recordatorios (PR aparte), el repo hefesto-cotizador (carril de dev-00) y `docs/`.
- Push, PR y final remoto (los hace el arquitecto). Docker no. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
