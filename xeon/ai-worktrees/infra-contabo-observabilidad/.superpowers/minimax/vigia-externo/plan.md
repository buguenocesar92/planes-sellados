# Plan: vigía externo, sondeo principal y página de estado pública fuera de Contabo (`vigia-externo`)

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo `infra-contabo` (Hefesto, cuenta GitHub personal). Worktree `/home/cesar/ai-worktrees/infra-contabo-observabilidad`,
rama `feature/observabilidad-encender`, base local `feature/respaldos-encender` @ `3287e19`. Se construye **después** de
`observabilidad-encender` (Tarea 4 de ese plan enciende Kuma en Contabo, paso 1). Solo commits locales con
`git commit --only -- <rutas>`. Nada de push, `make apply`, sops, `.env` ni conexión a Contabo o a otro VPS.

Fuente: `~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` B3, B4 y **O3** («VPS mínimo de otro proveedor
con Kuma»), decidido por César el 2026-12-01 («O1–O9 tal como vienen»).

## Diagnóstico

- `roles/monitoreo/templates/compose.yml.j2:23-24` publica Kuma **solo** en `wg_servidor_ip`; el rol ya está fijado
  por digest (`roles/monitoreo/defaults/main.yml:13-15`, NO VERIFICADO) y endurecido. Sirve tal cual para otro servidor.
- `roles/monitoreo/tasks/validar.yml:41-54` exige que la push URL apunte a **este** servidor por WireGuard
  (`^http://<wg_servidor_ip>:<puerto>/api/push/…`) y `roles/monitoreo/files/monitoreo-latido:51` fuerza `--proto =http`:
  hoy el latido de Contabo no puede ir a un receptor externo. `latido.service.j2:34` solo permite `AF_UNIX AF_INET`
  (sirve para https por IPv4).
- `scripts/nuevo-servidor.sh` + `docs/plantillas/dedicado/{vars.yml,inventario.yml}` ya generan un servidor nuevo con
  su propia subred WireGuard (`10.79.<n>.0/24`), su propia clave age y su inventario (`inventario/<nombre>.yml`, un
  servidor por archivo: `inventario/produccion.yml:8-9`).
- No hay página de estado fuera de Contabo; el Kuma de Contabo cae con el VPS (`roles/monitoreo/files/monitoreo-latido:15`).

## Límites del constructor

Regla fija tras un incidente (coordinador, 2026-12-01). Incumplir cualquiera de estos puntos invalida la tarea:

- **(a)** Prohibido `docker inspect`, `docker exec`, `docker logs`, `docker ps`, `docker compose up` y mirar
  contenedores o procesos ajenos (`ps`, `/proc/<pid>`, `systemctl status`/`journalctl` ajenos). Este plan **no
  levanta contenedores**: Kuma y Caddy del vigía solo se **renderizan** con Ansible en local (`tests/render/`).
- **(b)** Prohibido leer `.env`, credenciales, `secretos.sops.yaml` descifrado, `~/.config/**` ajeno, `~/.ssh`, tokens
  de `gh`, `/proc/*/environ` o variables que no haya puesto el propio test. Nada de `sops`.
- **(c)** `verificacion.txt` no se edita a mano; tampoco `base.txt`, el plan ni `~/.claude/skills/**`.
- **Motor de pruebas fijo:** `bats` de `/usr/bin/bats` (bats-core ≥ 1.5), siempre `PATH=/usr/bin:$PATH bats <archivos>`;
  `ansible-playbook` solo vía `renderizar` de `tests/ayudante.bash`; Python solo como `python3 -I`; `shellcheck`,
  `yamllint -s` y `ansible-lint` para el lint. Nada de instalar paquetes.
- **Salida por bloqueo:** si algo exige una acción prohibida, escribe `.superpowers/minimax/vigia-externo/bloqueo.md`
  (tarea, comando, por qué, qué probaste), commitéalo con `git add -f` + `git commit --only -- <ruta>` y sigue.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son dos variables nuevas en un rol existente (`monitoreo_receptor_externo`,
`monitoreo_publico_dominio`), un servicio más en su compose y un playbook que reutiliza roles. Nada que componer.

## Decisiones

1. **Vigía = servidor dedicado `vigia`** generado con `scripts/nuevo-servidor.sh` (su propia clave age, subred
   WireGuard y archivo de inventario), con roles `base`, `ssh`, `firewall`, `wireguard`, `alertas`, `alertas_envio` y
   `monitoreo`, **nunca** `respaldos`, `islas`, `tenants_host` ni `borde`: el vigía no guarda datos de clientes.
   Proveedor y plan los elige César (Hetzner CX22 o similar; pago chico).
2. **Kuma del vigía**: panel solo por la VPN del vigía (como hoy). Público, por un Caddy fijado por digest en el mismo
   compose, **solo** la página de estado y lo que ella necesita (`/status/hefesto*`, `/api/status-page/hefesto*`,
   `/api/status-page/heartbeat/hefesto*`, `/assets/*`, `/upload/*`, `/icon.svg`) y los push monitors (`/api/push/*`,
   protegidos por su token). Todo lo demás 404.
3. **Componentes públicos**: Sitio, Panel e ingreso, Plataforma de islas, Respaldos. **Nunca** islas por nombre. Los
   monitores por isla existen en el Kuma del vigía pero no se agregan a la página pública (runbook).
4. **Latido de Contabo → vigía**: `monitoreo_receptor_externo: <dominio del vigía>` cambia la validación a
   `https://<dominio>/api/push/<token>` y el script a `--proto =https`. Si Contabo cae, el push monitor del vigía queda
   rojo en ≤ 3 min. El Xeon sigue como segunda vista (`chequeo-externo`).
5. **DNS**: el dominio del vigía (p. ej. `estado.hefesto-studio.cl`) queda en Cloudflare, punto único de falla
   declarado (`docs/operacion-continuidad.md`). Si Cloudflare cae, la página tampoco se ve por ese nombre: pregunta para
   César si usar un dominio con DNS en otro proveedor.

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Si `git` o `grep`
  fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- TDD por tarea con `verificar.sh … <N> --rojo '<cmd>'` y el mismo comando en verde; `git commit --only -- <rutas>`, en
  español, sin atribución a IA. Nunca `git add -A`, `reset`, push. Ya corres dentro de `~/bin/carga-segura`: no lo
  anides ni subas `CARGA_MAX_*`. Stubs nuevos (si hicieran falta): argv con `printf '%s\0' "$@"`, nunca `$*`.
- No toques `group_vars/contabo/**` en este plan (encender el latido externo es de César) ni ningún `secretos.sops.yaml`.

## Tarea 1: latido hacia un receptor externo (https) en el rol monitoreo

Archivos: `roles/monitoreo/defaults/main.yml`, `roles/monitoreo/tasks/validar.yml`, `roles/monitoreo/files/monitoreo-latido`,
`roles/monitoreo/templates/latido.service.j2`, `tests/monitoreo-receptor-externo.bats` (nuevo), `README.md` («Monitoreo
con Uptime Kuma»).

### Implementación

1. Defaults: `monitoreo_receptor_externo: ""` (vacío = Kuma local, como hoy), con comentario: «dominio del vigía
   externo (plan vigia-externo); con valor, la push URL debe ser https://<dominio>/api/push/<token>».
2. `validar.yml`: la tarea «Validar la URL de push del latido» acepta, **si** `monitoreo_receptor_externo` no está
   vacío, solo `^https://<dominio regex_escape>/api/push/[A-Za-z0-9]{8,64}$`; si está vacío, la regla de hoy. Nueva
   tarea antes: `monitoreo_receptor_externo` vacío o calza
   `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,63}$` (sin esquema, sin ruta), y nunca contiene `kraftdo`.
3. `latido.service.j2`: `Environment=MONITOREO_PROTO={{ 'https' if monitoreo_receptor_externo else 'http' }}`.
4. `monitoreo-latido`: `PROTO="${MONITOREO_PROTO:-http}"`, validado `^(http|https)$` (si no → `falla proto_invalido`);
   `--proto "=$PROTO"` en lugar de `--proto =http`. Nada más cambia.

### Tests de aceptación (crear `tests/monitoreo-receptor-externo.bats`)

```bash
#!/usr/bin/env bats
# Latido de un servidor hacia el Kuma del vigía externo (https) sin perder la regla de hoy (Kuma local por WireGuard).
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
R="$RAIZ/roles/monitoreo"
H="$R/files/monitoreo-latido"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh"
  export LOGGER_BIN=true
  export CURL_BIN="$S/alertas-curl"
  export SYSTEMCTL_BIN="$S/systemctl"
  export STUB_CURL_DIR="$BATS_TEST_TMPDIR/curl"
  export MONITOREO_CURL_CONFIG="$BATS_TEST_TMPDIR/latido.curl"
  export MONITOREO_LATIDO_TIMERS="alerta-login-ssh.timer"
  export STUB_ACTIVOS="alerta-login-ssh.timer"
  printf 'url = "https://estado.hefesto-studio.cl/api/push/TOKENSECRETO123"\n' > "$MONITOREO_CURL_CONFIG"
  mkdir -p "$ESTADO_ALERTAS"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
}

@test "latido: con MONITOREO_PROTO=https usa --proto =https y no expone el token" {
  MONITOREO_PROTO=https run "$H"
  [ "$status" -eq 0 ]
  grep -q -- '--proto =https' "$STUB_LOG"
  ! grep -q -- '--proto =http ' "$STUB_LOG"
  ! grep -q TOKENSECRETO123 "$STUB_LOG"
}

@test "latido: sin MONITOREO_PROTO sigue con --proto =http (Kuma local)" {
  run "$H"
  grep -q -- '--proto =http' "$STUB_LOG"
  ! grep -q -- '--proto =https' "$STUB_LOG"
}

@test "latido: un MONITOREO_PROTO raro falla con proto_invalido y no llama a curl" {
  MONITOREO_PROTO=ftp run "$H"
  [ "$status" -ne 0 ]
  grep -q 'proto_invalido' "$LOG_ALERTAS"
  ! grep -q '^curl ' "$STUB_LOG"
}

@test "unidad: MONITOREO_PROTO https solo con receptor externo" {
  renderizar "$R/templates/latido.service.j2" "$BATS_TEST_TMPDIR/a" -e "@$R/defaults/main.yml" \
    -e monitoreo_receptor_externo=estado.hefesto-studio.cl
  grep -qx 'Environment=MONITOREO_PROTO=https' "$BATS_TEST_TMPDIR/a"
  renderizar "$R/templates/latido.service.j2" "$BATS_TEST_TMPDIR/b" -e "@$R/defaults/main.yml"
  grep -qx 'Environment=MONITOREO_PROTO=http' "$BATS_TEST_TMPDIR/b"
}

@test "validar: por omision el receptor esta vacio y la regla de la push URL local no cambia" {
  run python3 -I -c 'import sys, yaml; print(repr(yaml.safe_load(open(sys.argv[1]))["monitoreo_receptor_externo"]))' "$R/defaults/main.yml"
  [ "$output" = "''" ]
  grep -qF "'^http://' ~ (wg_servidor_ip | regex_escape)" "$R/tasks/validar.yml"
}

@test "validar: con receptor externo exige https a ese dominio, y el dominio se valida y veta kraftdo" {
  grep -qF "'^https://' ~ (monitoreo_receptor_externo | regex_escape) ~ '/api/push/[A-Za-z0-9]{8,64}$'" "$R/tasks/validar.yml"
  python3 -I - "$R/tasks/validar.yml" <<'PY'
import sys, yaml
ts = yaml.safe_load(open(sys.argv[1]))
t = next(x for x in ts if x.get('name') == 'Validar el dominio del receptor externo')
texto = yaml.safe_dump(t)
assert 'monitoreo_receptor_externo' in texto and 'kraftdo' in texto, texto
PY
}
```

Nota: si `tests/stubs/alertas-curl` no registra `--proto` en `STUB_LOG`, no lo cambies: lee su argv tal como lo
registra hoy (ya lo usa `tests/monitoreo.bats`), y si no registra argv, agrega una rama que lo guarde con
`printf '%s\0' "$@"` en `STUB_ARGV_DIR` y adapta solo estos tests a leerlo.

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo 1 --rojo '~/bin/carga-segura vigia-externo-t1 -- env PATH=/usr/bin:$PATH bats tests/monitoreo-receptor-externo.bats tests/monitoreo.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo 1 '~/bin/carga-segura vigia-externo-t1 -- env PATH=/usr/bin:$PATH bats tests/monitoreo-receptor-externo.bats tests/monitoreo.bats'
```

Commit: `git commit --only -- roles/monitoreo/defaults/main.yml roles/monitoreo/tasks/validar.yml roles/monitoreo/files/monitoreo-latido roles/monitoreo/templates/latido.service.j2 tests/monitoreo-receptor-externo.bats README.md`.

## Tarea 2: página de estado pública por Caddy, solo las rutas del status page y de push

Archivos: `roles/monitoreo/defaults/main.yml`, `roles/monitoreo/templates/compose.yml.j2`,
`roles/monitoreo/templates/Caddyfile.publico.j2` (nuevo), `roles/monitoreo/tasks/main.yml` (instala el Caddyfile solo
con dominio público), `roles/monitoreo/tasks/validar.yml`, `tests/monitoreo-publico.bats` (nuevo).

### Implementación

1. Defaults: `monitoreo_publico_dominio: ""` (vacío = nada público, como hoy), `monitoreo_publico_slug: hefesto`,
   `monitoreo_caddy_imagen: caddy`, `monitoreo_caddy_version` y `monitoreo_caddy_digest` (versión 2.x concreta y
   digest marcados «NO VERIFICADO: comprobar con docker buildx imagetools inspect antes del primer apply»).
2. `compose.yml.j2`: con `monitoreo_publico_dominio`, un servicio `caddy-estado` (imagen por digest, `cap_drop: [ALL]`,
   `cap_add: [NET_BIND_SERVICE]`, `read_only: true`, `security_opt: [no-new-privileges:true]`, límites de pids/memoria,
   volúmenes `{{ monitoreo_dir }}/caddy/Caddyfile:/etc/caddy/Caddyfile:ro` y datos de certificados en
   `{{ monitoreo_dir }}/caddy/data`), puertos `80:80` y `443:443`, y una red interna `estado` compartida con
   `uptime-kuma`. Kuma **sigue** publicado solo en `wg_servidor_ip`.
3. `Caddyfile.publico.j2`: un sitio `{{ monitoreo_publico_dominio }}` con `@permitidas path /status/{{ slug }} /status/{{ slug }}/*
   /api/status-page/{{ slug }} /api/status-page/{{ slug }}/* /api/status-page/heartbeat/{{ slug }} /api/push/* /assets/*
   /upload/* /icon.svg`, `handle @permitidas { reverse_proxy uptime-kuma:3001 }`, `handle { respond 404 }`, `redir /
   /status/{{ slug }}` y cabeceras `Strict-Transport-Security`, `X-Content-Type-Options nosniff`, `Referrer-Policy
   no-referrer`, `-Server`.
4. `validar.yml`: el dominio público vacío o con la regex de dominio de la Tarea 1 y sin `kraftdo`; slug
   `^[a-z][a-z0-9-]{1,30}$`; el digest de Caddy `^sha256:[0-9a-f]{64}$`.

### Tests de aceptación (crear `tests/monitoreo-publico.bats`)

```bash
#!/usr/bin/env bats
# Página de estado pública del vigía: Caddy expone solo el status page y los push; el panel de Kuma nunca es público.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/monitoreo"
D=sha256:2222222222222222222222222222222222222222222222222222222222222222

publico() {
  renderizar "$R/templates/$1" "$BATS_TEST_TMPDIR/$2" -e "@$R/defaults/main.yml" -e wg_servidor_ip=10.79.1.1 \
    -e monitoreo_publico_dominio=estado.hefesto-studio.cl -e monitoreo_caddy_digest=$D
}

@test "sin dominio publico el compose es el de hoy: sin caddy y Kuma solo en la IP WireGuard" {
  renderizar "$R/templates/compose.yml.j2" "$BATS_TEST_TMPDIR/c" -e "@$R/defaults/main.yml" -e wg_servidor_ip=10.79.1.1
  ! grep -q 'caddy' "$BATS_TEST_TMPDIR/c"
  grep -q '"10.79.1.1:3001:3001"' "$BATS_TEST_TMPDIR/c"
}

@test "con dominio publico: caddy por digest en 80/443, endurecido, y Kuma sigue sin puerto publico" {
  publico compose.yml.j2 c
  run python3 -I - "$BATS_TEST_TMPDIR/c" <<'PY'
import sys, yaml
c = yaml.safe_load(open(sys.argv[1]))['services']
k, cd = c['uptime-kuma'], c['caddy-estado']
assert k['ports'] == ['10.79.1.1:3001:3001'], k['ports']
assert sorted(cd['ports']) == ['443:443', '80:80'], cd['ports']
assert cd['image'].endswith('@sha256:' + '2' * 64), cd['image']
assert cd['cap_drop'] == ['ALL'] and cd['cap_add'] == ['NET_BIND_SERVICE']
assert cd['read_only'] is True and 'no-new-privileges:true' in cd['security_opt']
assert not any('docker.sock' in v for v in cd.get('volumes', []))
assert 'estado' in (k.get('networks') or []) and 'estado' in (cd.get('networks') or [])
PY
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "Caddyfile: solo rutas del status page del slug y de push; todo lo demas 404" {
  publico Caddyfile.publico.j2 f
  f="$BATS_TEST_TMPDIR/f"
  grep -q '^estado.hefesto-studio.cl' "$f"
  for r in /status/hefesto /api/status-page/hefesto /api/status-page/heartbeat/hefesto '/api/push/\*' '/assets/\*'; do
    grep -q -- "$r" "$f" || { echo "falta $r"; return 1; }
  done
  grep -q 'respond 404' "$f"
  grep -q 'reverse_proxy uptime-kuma:3001' "$f"
  ! grep -qE '/dashboard|/settings|/manage-status-page|/metrics' "$f"
  grep -q 'Strict-Transport-Security' "$f"
  grep -q -- '-Server' "$f"
}

@test "validar: dominio publico con kraftdo o slug raro se rechaza; digest de caddy obligatorio" {
  python3 -I - "$R/tasks/validar.yml" <<'PY'
import sys, yaml
texto = open(sys.argv[1]).read()
assert 'monitoreo_publico_dominio' in texto and 'kraftdo' in texto
assert 'monitoreo_publico_slug' in texto
assert "monitoreo_caddy_digest is match('^sha256:[0-9a-f]{64}$')" in texto
PY
}

@test "defaults: nada publico por omision y el digest de caddy marcado NO VERIFICADO" {
  run python3 -I -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1])); print(repr(d["monitoreo_publico_dominio"]), d["monitoreo_publico_slug"])' "$R/defaults/main.yml"
  [ "$output" = "'' hefesto" ]
  grep -B4 '^monitoreo_caddy_digest:' "$R/defaults/main.yml" | grep -q 'NO VERIFICADO'
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo 2 --rojo '~/bin/carga-segura vigia-externo-t2 -- env PATH=/usr/bin:$PATH bats tests/monitoreo-publico.bats tests/monitoreo.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo 2 '~/bin/carga-segura vigia-externo-t2 -- env PATH=/usr/bin:$PATH bats tests/monitoreo-publico.bats tests/monitoreo.bats tests/monitoreo-receptor-externo.bats'
```

Commit: `git commit --only -- roles/monitoreo/defaults/main.yml roles/monitoreo/templates/compose.yml.j2 roles/monitoreo/templates/Caddyfile.publico.j2 roles/monitoreo/tasks/main.yml roles/monitoreo/tasks/validar.yml tests/monitoreo-publico.bats`.

## Tarea 3: playbook del vigía (sin datos de clientes) y runbook de monitores y componentes

Archivos: `playbooks/vigia.yml` (nuevo), `docs/vigia.md` (nuevo), `docs/plantillas/vigia/vars.yml.ejemplo` (nuevo),
`tests/vigia.bats` (nuevo), `README.md` (enlace).

### Implementación

1. `playbooks/vigia.yml`: `hosts: vigia`, roles en este orden `base`, `ssh`, `firewall`, `wireguard`, `alertas`,
   `alertas_envio`, `monitoreo`, cada uno con su tag. Nada más.
2. `docs/plantillas/vigia/vars.yml.ejemplo`: lo que `scripts/nuevo-servidor.sh vigia …` genera más
   `monitoreo_activo: true`, `monitoreo_publico_dominio: estado.hefesto-studio.cl`, `monitoreo_publico_slug: hefesto`,
   y un comentario de que el vigía **no** lleva `respaldos_activo`, `islas_activo` ni `tenants_host_activo`.
3. `docs/vigia.md`, encabezados exactos: `## Para qué`, `## Crear el servidor` (César: proveedor, `nuevo-servidor.sh`,
   clave age propia, `make apply SERVIDOR=vigia`), `## Monitores` (por cada objetivo de
   `scripts/chequeo-externo.objetivos`: HTTP con palabra clave cada 60 s, aviso tras 2 fallos; push monitor
   «Latido de Contabo» con gracia de 3 min; push monitor «Restauración fuera del nodo» con gracia de 35 días;
   certificado a 14 días; Healthchecks como vigilante del vigía), `## Página pública` (componentes exactos **Sitio**,
   **Panel e ingreso**, **Plataforma de islas**, **Respaldos**; los monitores por isla nunca se agregan a la página;
   plantilla de Telegram/ntfy propia con `[hefesto] <componente> <ESTADO> desde HH:MM`, sin el error HTTP),
   `## Encender el latido de Contabo hacia el vigía` (César: `monitoreo_receptor_externo` en `group_vars/contabo`,
   push URL en sops, `make monitoreo-listo`), `## Límites` (si cae el vigía avisa Healthchecks; DNS en Cloudflare,
   punto único de falla declarado).

### Tests de aceptación (crear `tests/vigia.bats`)

```bash
#!/usr/bin/env bats
# Vigía externo: playbook sin roles que guarden datos de clientes, ejemplo de vars sin secretos y runbook con los
# componentes públicos permitidos (nunca islas por nombre).
bats_require_minimum_version 1.5.0
load ayudante

P="$RAIZ/playbooks/vigia.yml"
D="$RAIZ/docs/vigia.md"

@test "playbook: solo base, ssh, firewall, wireguard, alertas, alertas_envio y monitoreo, en ese orden" {
  run python3 -I - "$P" <<'PY'
import sys, yaml
jugadas = yaml.safe_load(open(sys.argv[1]))
assert len(jugadas) == 1 and jugadas[0]['hosts'] == 'vigia', jugadas
roles = [r['role'] if isinstance(r, dict) else r for r in jugadas[0]['roles']]
print(' '.join(roles))
PY
  [ "$status" -eq 0 ]
  [ "$output" = "base ssh firewall wireguard alertas alertas_envio monitoreo" ]
}

@test "playbook: nunca respaldos, islas, tenants_host, borde ni hefesto-* (sin datos de clientes)" {
  ! grep -qE 'respaldos|islas|tenants_host|borde|hefesto-' "$P"
}

@test "ejemplo de vars: Kuma publico en el dominio de estado, sin secretos ni roles con datos" {
  e="$RAIZ/docs/plantillas/vigia/vars.yml.ejemplo"
  grep -qx 'monitoreo_activo: true' "$e"
  grep -qx 'monitoreo_publico_dominio: estado.hefesto-studio.cl' "$e"
  ! grep -qE '^(respaldos_activo|islas_activo|tenants_host_activo): true' "$e"
  ! grep -qiE 'token|password|secret|AGE-SECRET-KEY|kraftdo' "$e"
}

@test "runbook: secciones exactas y solo los cuatro componentes publicos" {
  for t in '## Para qué' '## Crear el servidor' '## Monitores' '## Página pública' \
    '## Encender el latido de Contabo hacia el vigía' '## Límites'; do
    grep -qxF "$t" "$D" || { echo "falta: $t"; return 1; }
  done
  pag=$(awk '/^## Página pública/{s=1; next} s && /^## /{exit} s' "$D")
  for c in Sitio 'Panel e ingreso' 'Plataforma de islas' Respaldos; do
    [[ $pag == *"$c"* ]] || { echo "falta componente $c"; return 1; }
  done
  for isla in calify control portal leadfinder; do
    [[ ${pag,,} != *"$isla"* ]] || { echo "la página nombra $isla"; return 1; }
  done
}

@test "runbook: latido con gracia de 3 min, restauracion con 35 dias, Healthchecks y Cloudflare declarado" {
  m=$(awk '/^## Monitores/{s=1; next} s && /^## /{exit} s' "$D")
  [[ $m == *"3 min"* ]]
  [[ $m == *"35 días"* ]]
  [[ $m == *Healthchecks* ]]
  l=$(awk '/^## Límites/{s=1; next} s && /^## /{exit} s' "$D")
  [[ $l == *Cloudflare* ]]
  [[ $l == *"punto único de falla"* ]]
  ! grep -qiE 'kraftdo|punto en el tiempo|PITR' "$D"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo 3 --rojo '~/bin/carga-segura vigia-externo-t3 -- env PATH=/usr/bin:$PATH bats tests/vigia.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo 3 '~/bin/carga-segura vigia-externo-t3 -- env PATH=/usr/bin:$PATH bats tests/vigia.bats tests/monitoreo-publico.bats tests/monitoreo-receptor-externo.bats tests/monitoreo.bats && ~/bin/carga-segura vigia-externo-t3b -- yamllint -s playbooks/vigia.yml roles/monitoreo'
```

### Verificación final

Comprobación liviana del alcance del diff (se conserva):

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo final '! git diff --name-only 3287e19...HEAD | grep -E "secretos\.sops\.yaml|(^|/)\.env$"'
```

Después, exactamente estos tres:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vigia-externo final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- La suite completa de bats y los linters del repo entero los corre el CI del PR (job Tests); en local solo los archivos de este plan.


Commit: `git commit --only -- playbooks/vigia.yml docs/vigia.md docs/plantillas/vigia/vars.yml.ejemplo tests/vigia.bats README.md`.

## Fuera de alcance

- Contratar el VPS, generar el servidor con `nuevo-servidor.sh`, su clave age, `make apply SERVIDOR=vigia`, crear los
  monitores y la página en Kuma, el chequeo de Healthchecks y el registro DNS: César.
- Encender el latido de Contabo hacia el vigía (`monitoreo_receptor_externo`, push URL en sops): César.
- Cambiar el DNS del dominio de estado fuera de Cloudflare: pregunta para César.
- Push, PR, `make apply`, sops, `.env`, conexión a Contabo o al vigía.

PLAN_LISTO
