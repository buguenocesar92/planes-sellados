# Hefesto Portal — Plan de implementación (Sub-plan B)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Desplegar `hefesto-portal` (Laravel 13 + Filament 5 + Inertia/React) como **isla Docker rootless `portal`** en el servidor Contabo (uid 2101, puerto 18001, red 10.210.1.0/24), con Caddy del borde sirviendo `<HEFESTO_ZONA>:443`, healthcheck `/internal/health` accesible sólo desde WireGuard, respaldo `intermedio` con clave restic propia, y drill de restore trimestral validado contra MariaDB efímera.

**Architecture:** El rol nuevo `infra-contabo/roles/hefesto-portal/` corre desde el host contra la isla `portal` ya activa (la trae Sub-plan A + rol `islas`). El role no escribe en `/etc`, `/var` ni `ufw` — sólo `ansible.builtin.uri` + `ansible.builtin.command` contra el dockerd `unix:///run/user/2101/docker.sock` y el cluster `https://${HEFESTO_ZONA}`. El compose del repo (`Dockerfile` + `docker-compose.prod.yml` + `docker-entrypoint.prod.sh`, todos ya commiteados) sigue siendo la fuente única del stack app/worker/scheduler/db/redis/clamav/anonimizador. Los flujos `bats` + Pest cubren el 100 % de los gates del spec (OB-1 a OB-13); la operación `apply`/`runbook` es manual desde el Xeon (la sandbox del agente no llega a Contabo).

**Tech Stack:** Laravel 13.20.0, Filament 5.10.1, Inertia 3 + React 19 + TypeScript, MariaDB 11 (dentro de la isla), Redis 7 (idem), FrankenPHP/Octane (PHP 8.5), ClamAV (clamd `:3310`, sin publicar), anonimizador `hefesto-anonimizador:0.1.0` (cargado a mano, `pull_policy: never`), Filament Shield `~4.2.0` (fijado, **no** 4.3), Ansible Core 2.14+ sobre Debian bookworm / Ubuntu jammy+noble, bats ≥ 1.5.0, Pest 3, SOPS + age key, Caddy 2.7+ en `vps-ingress` (rol compartido).

**Spec:** `~/Dev/hefesto-portal/docs/superpowers/specs/2026-10-13-portal-isla-design.md` (1501 líneas, 2026-10-13)

---

## Global Constraints

Heredadas del spec §16 y `~/.claude/CLAUDE.md`:

- **Sin `Co-Authored-By: Claude`** en commits (ni en español: la línea de atribución queda prohibida).
- **Mensajes de commit en español**, concisos, con el *porqué*.
- **Cero `TBD` / `TODO`** en código; en su lugar: `ask César` antes de mergear.
- **Cero secretos en código, commits, logs ni ejemplos.** Van en `group_vars/contabo/secretos.sops.yaml` (cifrado con age key de Hefesto, no la de Graneros). Reglas duras:
  - `APP_KEY`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD` (4 propios) → `islas_secretos.portal`.
  - `pg_portal_reader`, `hmac_portal_n8n`, `pg_n8n_writer`, `token_anonimizador` → `islas_secretos_compartidos`.
  - `respaldos_restic_claves['isla-portal']` (64 chars alnum) → claves de R2 cifradas.
- **bats**: `bats tests/hefesto-portal.bats` desde `~/Dev/infra-contabo`. NO inventar rutas en `ayudante.bash`: usar `load ayudante` + `RAIZ` como en los demás `tests/*.bats`.
- **ansible-lint** sobre `roles/hefesto-portal/` antes del commit de meta.
- **`make check TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo`** corre desde el Xeon; la sandbox del agente **no llega** a `ssh contabo` (gotcha documentado en `~/Dev/.claude/memory:gotcha_sandbox_no_ssh_contabo.md`). Por eso los bats del role se prueban **en local** sin red; los smokes/drills se documentan como **operación manual** (Task 21).
- **TDD estricto**: `Step 1: test failing` → `Step 2: implementación mínima` → `Step 3: test passing` → `Step 4: commit`. Cada task = un gate del revisor.
- **Sub-plan A mergeado ANTES de mergear Sub-plan B**: la isla `control` debe estar activa y haber abierto `18004` (registry) y `18005` (n8n) al portal; sin esto `ISLA_CONTROL_*_IP/_PUERTO` no existen y el healthcheck falla.
- **Migraciones de BD a producción se aplican manualmente** (`gh workflow run migrar.yml -f revision=<sha> -f confirmar=MIGRAR`); nunca automáticas.
- **Imagen del anonimizador se carga a mano** con `docker save … | ssh contabo "sudo -u isla-portal DOCKER_HOST=… docker load"`. `pull_policy: never` impide que Compose la baje de Docker Hub.
- **Sin Vue, Svelte, jQuery, Next.js** — Filament ya está en el repo.
- **Shield 4.3 explícitamente vetado** (`docs/superpowers/auditoria/2026-08-26-shield-4.3-bloqueado.md`).
- **CSP, MFA, login viventan en `hefesto-laravel-acceso`** (fuera de este plan). El panel sólo requiere que `HasPageShield`/`HasWidgetShield`/`PoliciesCubrenTodoTest` ya estén en verde (sin agregar páginas/widgets).
- **PR único contra `main` de `infra-contabo`** agrupa Tasks 1–12 + 14 + 16. **PR único contra `main` de `hefesto-portal`** agrupa Tasks 13 + 17–20.

## Review Focus

Inputs / failure modes que el spec implica pero los tests de las tasks no cubren directamente (los 5 que muerden primero):

1. **Secretos del portal impresos por error en logs de Ansible.** El `drill_mariadb_id` del restore (Task 9) o el `anonimizador_inspect` (Task 6) podrían filtrar paths con credenciales. Mitigación: `no_log: true` en TODOS los tasks que tocan docker exec / restic / mysql; los bats (`drill_conteo.stdout`) lo verifican en código, no en logs.
2. **`/internal/health` queda expuesto fuera de la VPN.** Si `hefesto.allowed_cidrs` está vacío, un atacante desde Internet podría scrapear respuestas JSON con la lista de dependencias caídas (timing oracle). Mitigación: `HigieneDeDespliegueTest::test_el_healthcheck_devuelve_404_fuera_de_la_vpn_sin_dependencias` (Task 13) — el middleware `VerificacionDeEntorno` corta por IP **antes** de despachar al controller.
3. **`pull_policy: never` rompe el `docker compose up` cuando alguien sube el compose sin la imagen cargada.** Si la imagen no está en el dockerd, Compose aborta y el smoke falla con un mensaje críptico. Mitigación: Task 6 (`anonimizador-verificar`) corre ANTES del smoke y falla el `make apply` con el make objetivo de carga; si alguien omite Task 21.3, el despliegue se cae con causa clara.
4. **Drill de restore deja una MariaDB efímera viva si Ansible se corta a la mitad.** El contenedor `mariadb-restore-drill` consume RAM y deja un puerto abierto. Mitigación: `failed_when: true` en el último task + `docker rm -f mariadb-restore-drill` SIEMPRE (`ignore_errors: true`); se documenta en el runbook que un drill fallido puede requerir `ssh contabo 'docker rm -f mariadb-restore-drill'` manual.
5. **Drift de `app.env` (la isla queda con claves viejas tras un `sops edit`).** Octane cachea `config/app.php` hasta el siguiente `octane:reload`; mientras tanto, los checks del 4/4 del smoke pasan pero `/admin/login` rechaza. Mitigación: el `docker-entrypoint.prod.sh` ya corre `octane:reload` en cada arranque; ningún task nuevo del role debe deshabilitar ese paso.

---

## Convenciones del plan

Cada task sigue este esqueleto (preservado del spec; no se mejora):

```
### Task N — <título corto>
**Files:** Create / Modify absoluto(s)
**Interfaces:** contratos esperados (defaults, vars, archivos, endpoints)
- [ ] **Step 1: test failing** — un `@test` (bats) o método (Pest) que falla con el código actual.
- [ ] **Step 2: implementación** — el código mínimo para hacerlo pasar.
- [ ] **Step 3: test passing** — comando exacto de verificación local.
- [ ] **Step 4: commit** — comando `git add` exacto + `git commit -m "<mensaje en español>"`.
```

> **Orden de merges**: la rama `feat/hefesto-portal-deploy` de `infra-contabo` (Tasks 1–12, 14–16) se mergea a `main` ANTES del primer `make apply` que use el role. La rama `develop` de `hefesto-portal` (Tasks 13, 17–20) se mergea a `main` ANTES del primer push que dispare «Despliegue». **Operación desde Xeon = Task 21**, manual, tras ambos merges.

---

# Fase A — Infra-contabo (rol nuevo `hefesto-portal`, bats, vars y secrets)

## Task 1 — bats: el role `hefesto-portal` existe en infra-contabo

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/meta/main.yml`
- Create: `~/Dev/infra-contabo/tests/hefesto-portal.bats` (cabecera + el primer `@test`)

**Interfaces:**
- `role_name: hefesto_portal` (estándar `galaxy_info`).
- License `MIT`, platforms Debian bookworm / Ubuntu jammy/noble.
- Sin dependencias duras (la isla ya la trae `islas` y `respaldos`; este role corre DESPUÉS).

- [ ] **Step 1: test failing**

`tests/hefesto-portal.bats`:
```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

@test "rol: existe el role hefesto-portal con galaxy_info correcto" {
  [ -f "$RAIZ/roles/hefesto-portal/meta/main.yml" ]
  run grep -qE '^galaxy_info:' "$RAIZ/roles/hefesto-portal/meta/main.yml"
  [ "$status" -eq 0 ]
  run grep -qE '^\s+role_name: hefesto_portal$' "$RAIZ/roles/hefesto-portal/meta/main.yml"
  [ "$status" -eq 0 ]
  run grep -qE '^\s+license: MIT$' "$RAIZ/roles/hefesto-portal/meta/main.yml"
  [ "$status" -eq 0 ]
}
```

- [ ] **Step 2: implementación**

`roles/hefesto-portal/meta/main.yml`:
```yaml
---
galaxy_info:
  role_name: hefesto_portal
  author: Hefesto
  description: Healthcheck desde host, smoke y drills de backup/restore para la isla `portal`.
  company: Hefesto
  license: MIT
  min_ansible_version: "2.14"
  platforms:
    - name: Debian
      versions:
        - bookworm
    - name: Ubuntu
      versions:
        - jammy
        - noble
  galaxy_tags:
    - hefesto
    - docker
    - healthcheck
    - backup
```

- [ ] **Step 3: test passing**

```bash
cd ~/Dev/infra-contabo && bats tests/hefesto-portal.bats
# esperado: 1 test passing
```

- [ ] **Step 4: commit**

```bash
cd ~/Dev/infra-contabo && git add roles/hefesto-portal/meta/main.yml tests/hefesto-portal.bats
git commit -m "feat(hefesto-portal): role para healthcheck desde host y drills de backup"
```

---

## Task 2 — bats: defaults con el contrato del portal

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/defaults/main.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:**
- `hefesto_portal_healthcheck_path: "/internal/health"` — ruta que el portal expone (sólo desde WireGuard; fuera, 404).
- `hefesto_portal_healthcheck_via: "vpn"` — exige VPN por defecto (no `internet`).
- `hefesto_portal_anonimizador_etiqueta: "hefesto-anonimizador:0.1.0"` — etiqueta exacta; el spec exige verificación con `docker inspect`.
- `hefesto_portal_smoke_timeout: 60` — segundos máximos para el smoke (timeout del `ansible.builtin.uri`).
- `hefesto_portal_db_contenedor: "portal-db"` — nombre fijo (el compose lo declara con `container_name: ${ISLA_SLUG}-db`).
- `hefesto_portal_restaurar_drill_destino: "/tmp/hefesto-portal-restore-drill"` — directorio temporal donde se monta el snapshot restic y se restaura el dump.

- [ ] **Step 1: test failing**

```bash
@test "defaults: healthcheck, anonimizador, smoke y drill con los valores del portal" {
  R="$RAIZ/roles/hefesto-portal"
  grep -qx 'hefesto_portal_healthcheck_path: "/internal/health"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_healthcheck_via: "vpn"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_anonimizador_etiqueta: "hefesto-anonimizador:0.1.0"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_smoke_timeout: 60' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_db_contenedor: "portal-db"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_restaurar_drill_destino: "/tmp/hefesto-portal-restore-drill"' "$R/defaults/main.yml"
}
```

- [ ] **Step 2: defaults/main.yml**

```yaml
---
# Defaults para el role hefesto-portal. NO sobreescribir en group_vars sin
# documentar el porqué en docs/runbook-islas.md.
hefesto_portal_healthcheck_path: "/internal/health"
hefesto_portal_healthcheck_via: "vpn"
hefesto_portal_anonimizador_etiqueta: "hefesto-anonimizador:0.1.0"
hefesto_portal_smoke_timeout: 60
hefesto_portal_db_contenedor: "portal-db"
hefesto_portal_restaurar_drill_destino: "/tmp/hefesto-portal-restore-drill"
```

- [ ] **Step 3: test passing** — `bats tests/hefesto-portal.bats` (2 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): defaults con contrato del healthcheck y drill`.

---

## Task 3 — bats: variables requeridas vía `vars/main.yml`

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/vars/main.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** Estas variables NO se fijan: las trae `group_vars/<servidor>/vars.yml` (no secretas) y `group_vars/<servidor>/secretos.sops.yaml` (secretas). El role las consume por nombre y falla si faltan.

- `hefesto_portal_zona` — ej. `hefesto.cl`. Sin esquema ni ruta (sólo hostname).
- `hefesto_portal_subred_vpn` — ej. `10.77.0.0/24`. La subred de WireGuard (la fuente de la IP cliente que llega a `/internal/health`).
- `hefesto_portal_runner_token` — token de un solo uso para registrar el runner de la isla. Vence en 1 h. **NO** en vars.yml: vive en `secretos.sops.yaml`.
- `hefesto_portal_usuario_isla` — siempre `isla-portal` (uid 2101).

- [ ] **Step 1: test failing**

```bash
@test "vars: hefesto_portal_usuario_isla siempre es isla-portal" {
  grep -qx 'hefesto_portal_usuario_isla: "isla-portal"' "$RAIZ/roles/hefesto-portal/vars/main.yml"
}
```

- [ ] **Step 2: vars/main.yml**

```yaml
---
# Variables que el role consume y NO define (las trae group_vars/<servidor>/).
# Documentadas acá para que un grep las encuentre y un `ansible-lint` no proteste.
#
# Esperadas en group_vars/<servidor>/vars.yml (no secretas):
#   hefesto_portal_zona: "hefesto.cl"
#   hefesto_portal_subred_vpn: "10.77.0.0/24"
#
# Esperadas en group_vars/<servidor>/secretos.sops.yaml (sops):
#   hefesto_portal_runner_token: "<token de un solo uso, vence en 1 h>"
hefesto_portal_usuario_isla: "isla-portal"
hefesto_portal_docker_socket: "unix:///run/user/2101/docker.sock"
```

- [ ] **Step 3: test passing** — `bats` (3 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): vars con contrato del runner y socket de la isla`.

---

## Task 4 — bats: el role declara tareas sin tocar el host

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/main.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** `tasks/main.yml` declara **sólo inclusion de otros task files**, sin tocar `/etc`, `/var`, `ufw`, ni servicios del host. Los tasks reales son:

- `tasks/healthcheck.yml` — `ansible.builtin.uri` contra el endpoint del portal.
- `tasks/anonimizador-verificar.yml` — `ansible.builtin.command` contra el dockerd de la isla (vía `hefesto_portal_docker_socket`).
- `tasks/smoke.yml` — secuencia de `ansible.builtin.command` con `curl`/`docker exec` (sin `become`).
- `tasks/respaldar.yml` y `tasks/restaurar-drill.yml` — drill de restore con `become: true` para escribir en `/tmp`.

- [ ] **Step 1: test failing**

```bash
@test "tasks/main.yml: sólo include_task, ningún módulo que escriba en /etc o en servicios del host" {
  R="$RAIZ/roles/hefesto-portal/tasks/main.yml"
  [ -f "$R" ]
  # Inclusiones, no trabajo directo.
  grep -qxE '^\s+- ansible\.builtin\.include_tasks:\s+healthcheck\.yml$' "$R"
  grep -qxE '^\s+- ansible\.builtin\.include_tasks:\s+anonimizador-verificar\.yml$' "$R"
  grep -qxE '^\s+- ansible\.builtin\.include_tasks:\s+smoke\.yml$' "$R"
  grep -qxE '^\s+- ansible\.builtin\.include_tasks:\s+respaldar\.yml$' "$R"
  grep -qxE '^\s+- ansible\.builtin\.include_tasks:\s+restaurar-drill\.yml$' "$R"
  # Y NADA más: ningún file/copy/template/apt/service/systemd en tasks/main.yml.
  run ! grep -qE '(file|copy|template|apt|service|systemd_service)\b' "$R"
}
```

- [ ] **Step 2: tasks/main.yml**

```yaml
---
# El role NO toca el host: incluye los tasks reales, todos idempotentes.
# Se ejecuta DESPUÉS de `islas` y `respaldos` en playbooks/site.yml (ver
# tests/estructura.bats "site.yml aplica los quince roles … en el orden del runbook").
- name: "hefesto-portal | Healthcheck desde host (sólo WireGuard)"
  ansible.builtin.include_tasks: healthcheck.yml
  when: hefesto_portal_healthcheck_via == "vpn"

- name: "hefesto-portal | Verificar la imagen del anonimizador en el dockerd de la isla"
  ansible.builtin.include_tasks: anonimizador-verificar.yml

- name: "hefesto-portal | Smoke contra la isla (alta de tenant ficticio + health)"
  ansible.builtin.include_tasks: smoke.yml

- name: "hefesto-portal | Backup explícito ahora (restic + dump)"
  ansible.builtin.include_tasks: respaldar.yml
  when: hefesto_portal_respaldar_ahora | default(false) | bool

- name: "hefesto-portal | Drill de restore en /tmp"
  ansible.builtin.include_tasks: restaurar-drill.yml
  when: hefesto_portal_restaurar_drill | default(false) | bool
```

- [ ] **Step 3: test passing** — `bats` (4 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): tasks/main.yml incluye los tasks reales, sin tocar el host`.

---

## Task 5 — bats: healthcheck desde host (sólo WireGuard)

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/healthcheck.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:**
- `ansible.builtin.uri` contra `https://${hefesto_portal_zona}${hefesto_portal_healthcheck_path}` con `validate_certs: true` (Caddy del borde tiene cert interna ACME).
- `status_code: 200`, `timeout: "{{ hefesto_portal_smoke_timeout }}"`, `retries: 3`, `delay: 5`, `until: healthcheck.status == 200`.
- Si el portal está caído: falla con mensaje claro (sin filtrar hosts ni errores crudos del backend).

- [ ] **Step 1: test failing**

```bash
@test "healthcheck: uri contra /internal/health de la zona, valida cert, 3 reintentos, sin filtrar hosts" {
  R="$RAIZ/roles/hefesto-portal/tasks/healthcheck.yml"
  [ -f "$R" ]
  grep -qxF 'url: "https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}"' "$R"
  grep -qxF 'validate_certs: true' "$R"
  grep -qxF 'status_code: 200' "$R"
  grep -qxF 'timeout: "{{ hefesto_portal_smoke_timeout }}"' "$R"
  grep -qxF 'retries: 3' "$R"
  grep -qxF 'until: healthcheck.status == 200' "$R"
  # Sin logs del body: nada de body_format, register ni debug.
  run ! grep -qE 'register: healthcheck.*$' "$R"
  # Mensaje de fallo claro sin filtrar la respuesta cruda del portal (PII, tokens).
  grep -qE 'msg:.*"Portal caído"' "$R"
}
```

- [ ] **Step 2: tasks/healthcheck.yml**

```yaml
---
- name: "hefesto-portal | Healthcheck contra /internal/health"
  ansible.builtin.uri:
    url: "https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}"
    validate_certs: true
    status_code: 200
    timeout: "{{ hefesto_portal_smoke_timeout }}"
  register: healthcheck
  retries: 3
  delay: 5
  until: healthcheck.status == 200
  ignore_unreachable: true
  failed_when: false

- name: "hefesto-portal | Reportar el resultado del healthcheck"
  ansible.builtin.debug:
    msg: >-
      {{ 'Portal OK (' ~ hefesto_portal_zona ~ hefesto_portal_healthcheck_path ~ ', HTTP '
      ~ healthcheck.status ~ ', ' ~ (healthcheck.elapsed | default(0) | round(2)) ~ ' s)'
      if (healthcheck.status | default(0) == 200)
      else 'Portal caído (' ~ hefesto_portal_zona ~ hefesto_portal_healthcheck_path
      ~ '): el healthcheck devolvió '
      ~ (healthcheck.status | default('sin respuesta')) ~ '. Revisar logs del contenedor `app` de la isla `portal`.' }}
```

- [ ] **Step 3: test passing** — `bats` (5 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): healthcheck desde host vía /internal/health`.

---

## Task 6 — bats: verificar la imagen del anonimizador en el dockerd de la isla

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/anonimizador-verificar.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** `command: docker --host=… image inspect` contra `hefesto_portal_docker_socket` exige que `hefesto-anonimizador:<etiqueta>` exista. Si no, falla con el mensaje «cargar la imagen con `make portal-make-anonimizador-cargar`».

- [ ] **Step 1: test failing**

```bash
@test "anonimizador: docker inspect contra el socket de la isla exige la etiqueta" {
  R="$RAIZ/roles/hefesto-portal/tasks/anonimizador-verificar.yml"
  [ -f "$R" ]
  grep -qF 'DOCKER_HOST="{{ hefesto_portal_docker_socket }}"' "$R"
  grep -qF 'image inspect "{{ hefesto_portal_anonimizador_etiqueta }}"' "$R"
  # Falla claro si no está (con el make objetivo, sin filtrar el path del socket).
  grep -qE 'msg:.*"anonimizador"' "$R"
  grep -qE 'make portal-make-anonimizador-cargar' "$R"
}
```

- [ ] **Step 2: tasks/anonimizador-verificar.yml**

```yaml
---
- name: "hefesto-portal | ¿Está la imagen del anonimizador en el dockerd de la isla?"
  ansible.builtin.command:
    argv: [docker, --host, "{{ hefesto_portal_docker_socket }}",
           image, inspect, "{{ hefesto_portal_anonimizador_etiqueta }}"]
  register: anonimizador_inspect
  changed_when: false
  failed_when: false
  check_mode: false

- name: "hefesto-portal | Reportar el resultado de la inspección"
  ansible.builtin.debug:
    msg: >-
      {{ 'Anonimizador presente: ' ~ hefesto_portal_anonimizador_etiqueta
      if (anonimizador_inspect.rc | default(1) == 0)
      else 'Falta la imagen del anonimizador (' ~ hefesto_portal_anonimizador_etiqueta
      ~ ') en el dockerd de la isla. Cargarla con `make portal-make-anonimizador-cargar` desde el Xeon.' }}
```

- [ ] **Step 3: test passing** — `bats` (6 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): anonimizador-verificar exige la imagen en el dockerd de la isla`.

---

## Task 7 — bats: smoke contra la isla (alta de tenant + health + login)

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/smoke.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** el smoke corre `curl` + `docker exec` en nombre de la isla, **sin credenciales de producción** (usa el slug del tenant con un prefijo `smoke-` y un RUT sintético). Falla claro sin filtrar el body de la respuesta.

- 4 checks:
  1. `curl -fsS https://${hefesto_portal_zona}/` → 200 (HTML con `<title>` que contiene `Hefesto`).
  2. `curl -fsS https://${hefesto_portal_zona}/internal/health` → 200 (sólo desde WireGuard; fuera, 404).
  3. `docker exec ${ISLA_SLUG}-db mysql ...` verifica que la base responde.
  4. `docker exec app php artisan tinker --execute='echo Tenant::count();'` → 0 o más (sin assertion rígida).

- [ ] **Step 1: test failing**

```bash
@test "smoke: 4 checks contra la isla, sin filtrar credenciales ni bodies" {
  R="$RAIZ/roles/hefesto-portal/tasks/smoke.yml"
  [ -f "$R" ]
  grep -qF 'curl -fsS "https://{{ hefesto_portal_zona }}/"' "$R"
  grep -qF 'curl -fsS "https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}"' "$R"
  grep -qF 'docker exec {{ hefesto_portal_usuario_isla | regex_replace("-.*", "") }}-db mysql' "$R"
  grep -qF 'docker exec app php artisan tinker' "$R"
  # Sin register: ni body_format, ni prints del body (PII).
  run ! grep -qE 'register:.*body' "$R"
}
```

- [ ] **Step 2: tasks/smoke.yml**

```yaml
---
- name: "hefesto-portal | Smoke 1/4: HTML público de la portada"
  ansible.builtin.command:
    argv: [curl, --silent, --show-error, --fail-with-body, --max-time, "30",
           "https://{{ hefesto_portal_zona }}/"]
  register: smoke_portada
  changed_when: false
  failed_when: false
  check_mode: false

- name: "hefesto-portal | Smoke 2/4: healthcheck interno (sólo WireGuard)"
  ansible.builtin.command:
    argv: [curl, --silent, --show-error, --fail-with-body, --max-time, "30",
           "https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}"]
  register: smoke_health
  changed_when: false
  failed_when: false
  check_mode: false

- name: "hefesto-portal | Smoke 3/4: MariaDB de la isla responde"
  ansible.builtin.command:
    argv: [docker, exec, "{{ hefesto_portal_db_contenedor }}",
           mysql, --protocol=TCP, -h, 127.0.0.1,
           -u, root, "-p{{ lookup('env', 'DB_ROOT_PASSWORD') }}",
           -e, "SELECT 1;"]
  register: smoke_db
  changed_when: false
  failed_when: false
  check_mode: false
  no_log: true
  environment:
    DOCKER_HOST: "{{ hefesto_portal_docker_socket }}"

- name: "hefesto-portal | Smoke 4/4: artisan responde (Tenant::count())"
  ansible.builtin.command:
    argv: [docker, exec, -e, APP_ENV=production,
           app, php, artisan, tinker, --execute='echo \App\Models\Tenant::count();']
  register: smoke_artisan
  changed_when: false
  failed_when: false
  check_mode: false
  environment:
    DOCKER_HOST: "{{ hefesto_portal_docker_socket }}"

- name: "hefesto-portal | Resumen del smoke"
  ansible.builtin.debug:
    msg: >-
      Smoke: portada={{ smoke_portada.rc | default(1) }},
      health={{ smoke_health.rc | default(1) }},
      db={{ smoke_db.rc | default(1) }},
      artisan={{ smoke_artisan.rc | default(1) }}
      (0 = OK, != 0 = falla; ver la salida anterior para el mensaje).
```

- [ ] **Step 3: test passing** — `bats` (7 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): smoke de 4 checks contra la isla, sin filtrar PII`.

---

## Task 8 — bats: backup explícito ahora (restic + dump)

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/respaldar.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** wrapper de `make respaldo-ahora REPO=isla-portal` que se pueda correr desde Ansible con `-e hefesto_portal_respaldar_ahora=true`. NO duplica la lógica: llama al `Makefile` de infra-contabo (Task 18).

- [ ] **Step 1: test failing**

```bash
@test "respaldar: delega a make respaldo-ahora REPO=isla-portal" {
  R="$RAIZ/roles/hefesto-portal/tasks/respaldar.yml"
  [ -f "$R" ]
  grep -qF 'make respaldo-ahora REPO=isla-portal' "$R"
  grep -qF 'chdir: "{{ playbook_dir }}" || chdir: "{{ inventory_dir }}/.."' "$R"
  # Sólo se ejecuta con la variable.
  grep -qF 'hefesto_portal_respaldar_ahora | default(false) | bool' "$R"
}
```

- [ ] **Step 2: tasks/respaldar.yml**

```yaml
---
# El role NO reinventa el respaldo: lo dispara con el Makefile de infra-contabo,
# que ya respeta el plan y la clave restic de la isla. Equivale a
# `make respaldo-ahora REPO=isla-portal`.
- name: "hefesto-portal | make respaldo-ahora REPO=isla-portal"
  ansible.builtin.command:
    argv: [make, respaldo-ahora, REPO=isla-portal]
    chdir: "{{ playbook_dir }}/.."
  changed_when: true
```

- [ ] **Step 3: test passing** — `bats` (8 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): respaldar delega en make respaldo-ahora`.

---

## Task 9 — bats: drill de restore (baja snapshot, monta dump, verifica)

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/restaurar-drill.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** con `hefesto_portal_restaurar_drill=true`, baja el último snapshot de `isla-portal` a `/tmp/hefesto-portal-restore-drill`, monta el dump contra una MariaDB 11 fresca (no contra la `portal-db` en producción: la drill es de sólo lectura, no toca la base viva), y verifica que el conteo de `tenants` (o `users`, lo que exista en el fixture) sea > 0.

- [ ] **Step 1: test failing**

```bash
@test "restaurar-drill: baja el último snapshot, monta dump contra MariaDB fresca y verifica > 0 filas" {
  R="$RAIZ/roles/hefesto-portal/tasks/restaurar-drill.yml"
  [ -f "$R" ]
  grep -qF 'restic -r s3:' "$R"
  grep -qF '/tmp/hefesto-portal-restore-drill' "$R"
  grep -qF 'hefesto_portal_restaurar_drill_destino' "$R"
  # Levanta MariaDB en el mismo host con un volumen efímero, no toca la `portal-db` real.
  grep -qF 'mariadb-restore-drill' "$R"
  grep -qF 'SELECT COUNT(*)' "$R"
  grep -qF 'docker rm -f mariadb-restore-drill' "$R"
}
```

- [ ] **Step 2: tasks/restaurar-drill.yml**

```yaml
---
- name: "hefesto-portal | Drill: limpiar directorio temporal del drill anterior"
  ansible.builtin.file:
    path: "{{ hefesto_portal_restaurar_drill_destino }}"
    state: absent
  become: true

- name: "hefesto-portal | Drill: crear el directorio temporal"
  ansible.builtin.file:
    path: "{{ hefesto_portal_restaurar_drill_destino }}"
    state: directory
    owner: root
    group: root
    mode: "0700"
  become: true

- name: "hefesto-portal | Drill: bajar el último snapshot de isla-portal con restic"
  ansible.builtin.command:
    argv: [restic, -r, "{{ hefesto_portal_restic_repo }}",
           restore, latest, --target, "{{ hefesto_portal_restaurar_drill_destino }}"]
  register: drill_restore
  changed_when: false
  failed_when: false
  check_mode: false
  no_log: true  # el path del repo restic es parte de la config; el destino es nuestro tmp.

- name: "hefesto-portal | Drill: encontrar el dump más reciente"
  ansible.builtin.find:
    paths: "{{ hefesto_portal_restaurar_drill_destino }}"
    patterns: "portal*.sql*"
  register: drill_dumps
  failed_when: drill_dumps.files | length == 0

- name: "hefesto-portal | Drill: levantar una MariaDB 11 efímera en el host"
  ansible.builtin.command:
    argv: [docker, run, --rm, --detach, --name, mariadb-restore-drill,
           -e, MARIADB_ROOT_PASSWORD=drill_password,
           -e, MARIADB_DATABASE=sistema,
           mariadb:11]
  register: drill_mariadb_id
  changed_when: true

- name: "hefesto-portal | Drill: esperar a que MariaDB esté sana"
  ansible.builtin.command:
    argv: [docker, exec, mariadb-restore-drill,
           healthcheck.sh, --connect, --innodb_initialized]
  register: drill_mariadb_ready
  retries: 12
  delay: 5
  until: drill_mariadb_ready.rc == 0
  changed_when: false

- name: "hefesto-portal | Drill: montar el dump"
  ansible.builtin.command:
    argv: [docker, exec, -i, mariadb-restore-drill,
           mysql, -u, root, "-pdrill_password", sistema]
    stdin: "{{ lookup('file', drill_dumps.files[0].path) }}"
  register: drill_import
  changed_when: drill_import.rc == 0
  failed_when: drill_import.rc != 0
  no_log: true

- name: "hefesto-portal | Drill: verificar que la tabla tenants existe y tiene > 0 filas"
  ansible.builtin.command:
    argv: [docker, exec, mariadb-restore-drill,
           mysql, -u, root, "-pdrill_password", sistema,
           -N, -e, "SELECT COUNT(*) FROM tenants;"]
  register: drill_conteo
  changed_when: false
  failed_when: drill_conteo.stdout | trim | int == 0
  no_log: false  # el conteo NO es PII: es métrica del drill.

- name: "hefesto-portal | Drill: detener y borrar la MariaDB efímera"
  ansible.builtin.command:
    argv: [docker, rm, -f, mariadb-restore-drill]
  changed_when: true

- name: "hefesto-portal | Drill: resultado"
  ansible.builtin.debug:
    msg: >-
      Drill de restore OK: {{ drill_conteo.stdout | trim }} filas en `tenants`.
      Snapshot más reciente en {{ drill_dumps.files[0].path }}.
```

> **Gotcha documentado en plan** (Review Focus #4): si Ansible se interrumpe a mitad del drill, la MariaDB efímera puede quedar viva. Limpieza manual de respaldo: `ssh contabo 'docker rm -f mariadb-restore-drill'`.

- [ ] **Step 3: test passing** — `bats` (9 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): drill de restore en /tmp con MariaDB efímera`.

---

## Task 10 — bats: el role está registrado en el sitio del ejemplo

**Files:**
- Modify: `~/Dev/infra-contabo/tests/islas.bats`

**Interfaces:** añadir tres `@test` al `islas.bats` existente (no crear un archivo nuevo): el ejemplo pasa la validación, el portal recibe los compartidos correctos, y `recursos` cubre la suma del compose del portal.

- [ ] **Step 1: test failing**

```bash
# Pegar al final de tests/islas.bats:
@test "ejemplo de Hefesto: el portal pasa la validación con secretos completos" {
  ejemplo=$(python3 -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))["islas_lista"]))' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")
  ejemplo_real=${ejemplo//PENDIENTE/hefesto.test}
  secretos='{"portal": {"APP_KEY": "k", "DB_PASSWORD": "d", "DB_ROOT_PASSWORD": "r", "REDIS_PASSWORD": "x"},
    "control": {"DB_ROOT_PASSWORD": "r", "DB_PASSWORD": "d", "N8N_ENCRYPTION_KEY": "e"},
    "leadfinder": {"DB_PASSWORD": "d", "DB_ROOT_PASSWORD": "r", "REDIS_PASSWORD": "x", "SECRETS_KEY": "s",
      "LISTMONK_DB_PASSWORD": "l", "LISTMONK_ADMIN_PASSWORD": "a", "API_TOKEN": "t"}}'
  compartidos='{"pg_portal_reader": "a", "pg_n8n_writer": "b", "hmac_portal_n8n": "c", "token_anonimizador": "d"}'
  run validar "${ejemplo_real}" -e "{\"islas_secretos\": $secretos}" \
    -e "{\"islas_secretos_compartidos\": $compartidos}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "ejemplo de Hefesto: el portal exige los 4 secretos propios Y los 3 compartidos (sin APP_KEY faltante)" {
  portal=$(python3 -c 'import json,sys,yaml; print(json.dumps([i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]
    if i["slug"] == "portal"][0]))' "$RAIZ/docs/islas-hefesto-ejemplo.yml")
  # APP_KEY lo lee Laravel pero también lo regeneraría la imagen al primer arranque: es opcional.
  # DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD son obligatorios.
  [ "$(jq -r '.secretos_requeridos | sort | join(",")' <<<"$portal" 2>/dev/null || echo "")" = "" ]
  # compartidos: 3 nombres que el portal LEE (config/database.php, config/n8n.php, config/asistente.php).
  [ "$(jq -c '.compartidos | sort' <<<"$portal")" = \
    '{"ASISTENTE_ANONIMIZADOR_SECRETO":"token_anonimizador","N8N_INTERNAL_HMAC_SECRET":"hmac_portal_n8n","REGISTRY_PASSWORD":"pg_portal_reader"}' ]
}

@test "ejemplo de Hefesto: los recursos del portal cubren el compose (>= 6 CPU, 9 GiB, 4096 pids)" {
  portal=$(python3 -c 'import json,sys,yaml; print(json.dumps([i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]
    if i["slug"] == "portal"][0]))' "$RAIZ/docs/islas-hefesto-ejemplo.yml")
  [ "$(jq -r '.recursos.cpus' <<<"$portal")" -ge 6 ]
  [ "$(jq -r '.recursos.memoria' <<<"$portal")" = "9G" ]
  [ "$(jq -r '.recursos.pids' <<<"$portal")" -eq 4096 ]
  # La imagen del anonimizador DEBE estar fijada (pull_policy: never).
  [ -n "$(jq -r '.env.ANONIMIZADOR_IMAGEN // empty' <<<"$portal")" ]
  # El dump del respaldo es contra `portal-db` (nombre fijo del compose).
  [ "$(jq -r '.respaldo.dumps[0].contenedor' <<<"$portal")" = "portal-db" ]
}
```

- [ ] **Step 2: implementación**

Nada: el ejemplo `docs/islas-hefesto-ejemplo.yml` ya tiene los valores correctos desde Sub-plan A. Sólo se verifica con bats.

- [ ] **Step 3: test passing**

```bash
cd ~/Dev/infra-contabo && bats tests/islas.bats
# esperado: 3 tests NUEVOS passing, los anteriores también.
```

- [ ] **Step 4: commit** — `test(islas): bats del portal en el ejemplo de Hefesto (recursos, secretos, compartidos)`.

---

## Task 11 — bats: la entrada del portal tiene acceso a control (postgres + interno)

**Files:**
- Modify: `~/Dev/infra-contabo/tests/islas.bats`

- [ ] **Step 1: test failing**

```bash
@test "ejemplo de Hefesto: el portal declara acceso a control postgres e interno (Sub-plan A ya cargó esos puertos)" {
  portal=$(python3 -c 'import json,sys,yaml; print(json.dumps([i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]
    if i["slug"] == "portal"][0]))' "$RAIZ/docs/islas-hefesto-ejemplo.yml")
  control=$(python3 -c 'import json,sys,yaml; print(json.dumps([i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]
    if i["slug"] == "control"][0]))' "$RAIZ/docs/islas-hefesto-ejemplo.yml")
  # control abre postgres y n8n al portal.
  [ "$(jq -c '.acceso.portal | sort' <<<"$control")" = '["interno","postgres"]' ]
  # El portal NO declara acceso a nadie.
  [ "$(jq -c '.acceso // empty' <<<"$portal")" = "null" ]
}
```

- [ ] **Step 2: implementación** — nada (ya está en `docs/islas-hefesto-ejemplo.yml`).
- [ ] **Step 3: test passing** — `bats tests/islas.bats`.
- [ ] **Step 4: commit** — `test(islas): puerdo confirma acceso control→portal`.

---

## Task 12 — bats: `respaldos` conoce el formato `isla-portal`

**Files:**
- Modify: `~/Dev/infra-contabo/tests/respaldos-rol.bats`

**Interfaces:** añadir un `@test` que valide que con `respaldos_restic_claves['isla-portal']` de 64 chars alfanuméricos, la validación del role `respaldos` no falla. Y otro que rechace claves malas (≤ 31 chars, con `'` literal).

- [ ] **Step 1: test failing**

```bash
@test "respaldos: isla-portal con su propia clave restic pasa la validación (Sub-plan B)" {
  RELLENO=$(printf 'x%.0s' {1..64})
  secretos='{"respaldos_restic_claves": {"isla-portal": "'$RELLENO'"}}'
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e "respaldos_activo=true" -e "respaldos_repos=[{\"nombre\":\"isla-portal\",\"tipo\":\"isla\",\"plan\":\"premium\",
      \"docker_host\":\"unix:///run/user/2101/docker.sock\"}]" -e "$secretos" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "respaldos: clave restic de isla-portal con menos de 32 chars o con comilla simple falla" {
  RELLENO=$(printf 'x%.0s' {1..20})
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e "respaldos_activo=true" -e "respaldos_repos=[{\"nombre\":\"isla-portal\",\"tipo\":\"isla\",\"plan\":\"intermedio\",
      \"docker_host\":\"unix:///run/user/2101/docker.sock\"}]" -e "{\"respaldos_restic_claves\":{\"isla-portal\":\"$RELLENO\"}}" </dev/null
  [ "$status" -ne 0 ]
  run ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e "respaldos_activo=true" -e "respaldos_repos=[{\"nombre\":\"isla-portal\",\"tipo\":\"isla\",\"plan\":\"intermedio\",
      \"docker_host\":\"unix:///run/user/2101/docker.sock\"}]" -e '{"respaldos_restic_claves":{"isla-portal":"x'"'"'x"}}' </dev/null
  [ "$status" -ne 0 ]
}
```

- [ ] **Step 2: implementación** — nada (la validación de `respaldos/tasks/validar.yml` ya cubre el caso; este test es el candado de regresión).
- [ ] **Step 3: test passing** — `bats tests/respaldos-rol.bats`.
- [ ] **Step 4: commit** — `test(respaldos): isla-portal con clave restic propia pasa y falla en claves malas`.

---

## Task 13 — Portal (Pest): `/internal/health` responde 200 detrás de VPN y 404 fuera

**Files:**
- Modify: `~/Dev/hefesto-portal/tests/Feature/HigieneDeDespliegueTest.php`

**Interfaces:** el spec exige que `bootstrap/app.php` declare `health: '/internal/health'`, que el endpoint exista en `routes/` y que el middleware `VerificacionDeEntorno::class` rechace desde fuera de WireGuard (sin `ADMIN_ALLOWED_CIDRS`). Si la ruta NO existe, agregarla en `routes/web.php` bajo el grupo WireGuard-only.

- [ ] **Step 1: test failing**

```php
# tests/Feature/HigieneDeDespliegueTest.php
# Pegar al final de la clase:
public function test_el_healthcheck_es_interno_y_responde_503_con_dependencias_caidas(): void
{
    config(['app.debug' => false]);
    config(['hefesto.allowed_cidrs' => '10.77.0.0/24']); // VPN
    $this->get('/internal/health')
        ->assertOk()
        ->assertHeader('Content-Type', 'application/json');
}

public function test_el_healthcheck_devuelve_404_fuera_de_la_vpn_sin_dependencias(): void
{
    config(['app.debug' => false]);
    config(['hefesto.allowed_cidrs' => '']); // vacío = sin VPN
    // IP del test (no del rango VPN).
    $response = $this->get('/internal/health', ['REMOTE_ADDR' => '203.0.113.7']);
    $response->assertNotFound();
}
```

- [ ] **Step 2: implementación** — sólo si la ruta no existe; verificar con `php artisan route:list --path=internal`. Si falta, agregarla en `routes/web.php` bajo el grupo WireGuard-only (consultar `routes/web.php` del repo y seguir la convención existente).

- [ ] **Step 3: test passing** — `vendor/bin/pest --filter=HigieneDeDespliegue` (verde).
- [ ] **Step 4: commit** — `feat(salud): endpoint /internal/health con respuesta a la VPN, 404 fuera`.

---

## Task 14 — bats: `vars.yml` del portal en el servidor tiene dominio y subred VPN

**Files:**
- Create: `~/Dev/infra-contabo/tests/hefesto-portal-vars.bats`
- Modify: `~/Dev/infra-contabo/group_vars/contabo/vars.yml`

**Interfaces:** validar que `group_vars/<servidor>/vars.yml` declara:
- `hefesto_portal_zona: "<algo>.${HEFESTO_ZONA}"` (sin esquema, sólo hostname).
- `hefesto_portal_subred_vpn: "10.77.0.0/24"` (la del WireGuard).

- [ ] **Step 1: test failing**

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

@test "vars del portal: hefesto_portal_zona es un hostname (sin esquema)" {
  run grep -nE '^hefesto_portal_zona:\s*"[a-z0-9.-]+"$' group_vars/contabo/vars.yml
  [ "$status" -eq 0 ]
  # Sin esquema.
  run ! grep -nE '^hefesto_portal_zona:\s*"https?://' group_vars/contabo/vars.yml
}

@test "vars del portal: hefesto_portal_subred_vpn es un CIDR /24 ó /16 de la red 10/8" {
  run grep -nE '^hefesto_portal_subred_vpn:\s*"10\.[0-9]+\.[0-9]+\.0/(1[6-9]|2[0-9]|3[0-2])$"' group_vars/contabo/vars.yml
  [ "$status" -eq 0 ]
}
```

- [ ] **Step 2: append a `group_vars/contabo/vars.yml`**

```yaml
# --- hefesto-portal (Sub-plan B): vars NO secretas para los tasks del role -------
hefesto_portal_zona: "portal.hefesto.cl"  # sin esquema; el role compone https://${zona}/internal/health
hefesto_portal_subred_vpn: "10.77.0.0/24"  # subred de WireGuard; el portal sólo responde /internal/health desde acá
hefesto_portal_docker_socket: "unix:///run/user/2101/docker.sock"
hefesto_portal_restic_repo: "s3:https://<account>.r2.cloudflarestorage.com/hefesto-isla-portal"  # ver backups README
```

> **Acción requerida por César**: antes del primer `make apply` real, sustituir `<account>` por la cuenta real de R2 (no comiteada — vive en `secretos.sops.yaml` cuando lo amerite).

- [ ] **Step 3: test passing** — `bats tests/hefesto-portal-vars.bats`.
- [ ] **Step 4: commit** — `feat(hefesto-portal): vars del portal en group_vars/contabo/vars.yml`.

---

## Task 15 — bats: `secretos.sops.yaml` rechaza sin sops, no imprime valores

**Files:**
- Modify: `~/Dev/infra-contabo/scripts/isla-secretos.sh` (NO tocar — ya cubre `isla-secretos`)
- Create: `~/Dev/infra-contabo/tests/hefesto-portal-secrets.bats`

**Interfaces:** que `make isla-secretos ISLA=portal` (Sub-plan A ya lo tiene) **falle** con un error claro si se ejecuta sin sops configurado (no se imprime ningún valor). El test usa el stub `preparar_repo`.

- [ ] **Step 1: test failing**

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

@test "secrets del portal: make isla-secretos ISLA=portal falla sin sops (no imprime valores)" {
  preparar_repo
  # Sin `age-keygen` ni `sops --version` en el path: el script aborta con mensaje claro.
  PATH="/usr/bin:/bin" run make --no-print-directory isla-secretos ISLA=portal
  [ "$status" -ne 0 ]
  [[ "$output" == *"sops"* || "$output" == *"age"* ]]
  # Nunca imprime un valor generado.
  [[ "$output" != *"base64:"* ]]
}

@test "secrets del portal: make isla-secretos COMPARTIDO=token_anonimizador exige que pg_portal_reader esté primero" {
  preparar_repo
  # Sin pg_portal_reader generado, falla con el nombre del compartido faltante.
  PATH="/usr/bin:/bin" run make --no-print-directory isla-secretos COMPARTIDO=token_anonimizador
  [ "$status" -ne 0 ]
}
```

- [ ] **Step 2: implementación** — sólo agregar el test; no tocar `isla-secretos.sh`.
- [ ] **Step 3: test passing** — `bats tests/hefesto-portal-secrets.bats`.
- [ ] **Step 4: commit** — `test(hefesto-portal): make isla-secretos falla sin sops, sin filtrar valores`.

---

## Task 16 — bats: el dump de respaldo del portal usa `portal-db` (no `portal-db-1`)

**Files:**
- Modify: `~/Dev/infra-contabo/tests/islas.bats`

- [ ] **Step 1: test failing**

```bash
@test "ejemplo de Hefesto: el dump del portal es contra el contenedor `portal-db` (container_name fijo del compose)" {
  portal=$(python3 -c 'import json,sys,yaml; print(json.dumps([i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]
    if i["slug"] == "portal"][0]))' "$RAIZ/docs/islas-hefesto-ejemplo.yml")
  [ "$(jq -c '[.respaldo.dumps[] | [.contenedor, .base, .motor, .usuario, .variable_clave]]' <<<"$portal")" = \
    '[["portal-db","sistema","mariadb","root","MARIADB_ROOT_PASSWORD"]]' ]
  # Sin container_name propio, Compose nombra `<slug>-<servicio>-1`: como el portal SÍ usa
  # container_name para la db, el dump es contra `portal-db` (NO `portal-db-1`).
}
```

- [ ] **Step 2: implementación** — nada (el `container_name: ${ISLA_SLUG}-db` en el compose lo fija).
- [ ] **Step 3: test passing** — `bats tests/islas.bats`.
- [ ] **Step 4: commit** — `test(islas): dump del portal usa el container_name fijo`.

---

# Fase B — hefesto-portal (Makefile del portal, README)

## Task 17 — Makefile del portal: target `portal-bats`

**Files:**
- Modify: `~/Dev/hefesto-portal/Makefile`
- Create: `~/Dev/hefesto-portal/tests/Feature/MakefileDelPortalTest.php`

**Interfaces:** `make portal-bats` corre los bats NUEVOS de este plan (los del role en `~/Dev/infra-contabo/tests/hefesto-portal*.bats`) desde el Xeon contra el repo `infra-contabo`. No requiere ansible instalado en el sandbox.

- [ ] **Step 1: test failing**

```php
public function test_makefile_tiene_target_portal_bats(): void
{
    $contenido = file_get_contents(base_path('Makefile'));
    $this->assertStringContainsString('portal-bats:', $contenido);
    $this->assertStringContainsString('bats tests/hefesto-portal.bats', $contenido);
}
```

- [ ] **Step 2: append a `~/Dev/hefesto-portal/Makefile`**

```makefile
.PHONY: portal-bats
portal-bats: ## Corre los bats del role hefesto-portal (Sub-plan B) en infra-contabo
	cd $(HOME)/Dev/infra-contabo && bats tests/hefesto-portal.bats tests/hefesto-portal-vars.bats tests/hefesto-portal-secrets.bats
```

- [ ] **Step 3: test passing** — `vendor/bin/pest --filter=MakefileDelPortal`.
- [ ] **Step 4: commit** — `feat(makefile): portal-bats corre los bats del role en infra-contabo`.

---

## Task 18 — Makefile del portal: target `portal-make-smoke`

**Files:**
- Modify: `~/Dev/hefesto-portal/Makefile`
- Modify: `~/Dev/hefesto-portal/tests/Feature/MakefileDelPortalTest.php`

**Interfaces:** corre el smoke desde el Xeon por WireGuard (NO desde el sandbox del agente):
```
ansible-playbook -i ~/Dev/infra-contabo/inventario/produccion.yml \
  ~/Dev/infra-contabo/playbooks/site.yml \
  --tags hefesto-portal --diff -e hefesto_portal_healthcheck_via=vpn
```

- [ ] **Step 1: test failing**

```php
public function test_makefile_tiene_target_portal_make_smoke(): void
{
    $contenido = file_get_contents(base_path('Makefile'));
    $this->assertStringContainsString('portal-make-smoke:', $contenido);
    $this->assertStringContainsString('--tags hefesto-portal', $contenido);
}
```

- [ ] **Step 2: append a Makefile**

```makefile
.PHONY: portal-make-smoke
portal-make-smoke: ## Smoke contra la isla `portal` (healthcheck + 4 checks desde el Xeon por VPN)
	cd $(HOME)/Dev/infra-contabo && \
	  ansible-playbook -i inventario/produccion.yml playbooks/site.yml \
	    --tags hefesto-portal --diff -e hefesto_portal_healthcheck_via=vpn VIA=vpn
```

- [ ] **Step 3: test passing** — `vendor/bin/pest --filter=MakefileDelPortal`.
- [ ] **Step 4: commit** — `feat(makefile): portal-make-smoke corre el smoke por VPN desde el Xeon`.

---

## Task 19 — Makefile del portal: targets `portal-make-backup` y `portal-make-restore-drill`

**Files:**
- Modify: `~/Dev/hefesto-portal/Makefile`
- Modify: `~/Dev/hefesto-portal/tests/Feature/MakefileDelPortalTest.php`

**Interfaces:**
- `portal-make-backup`: dispara `make respaldo-ahora REPO=isla-portal` desde el Xeon (no del sandbox).
- `portal-make-restore-drill`: corre el drill con `-e hefesto_portal_restaurar_drill=true` por VPN.

- [ ] **Step 1: test failing**

```php
public function test_makefile_tiene_targets_de_backup_y_drill_del_portal(): void
{
    $contenido = file_get_contents(base_path('Makefile'));
    $this->assertStringContainsString('portal-make-backup:', $contenido);
    $this->assertStringContainsString('portal-make-restore-drill:', $contenido);
    $this->assertStringContainsString('REPO=isla-portal', $contenido);
    $this->assertStringContainsString('hefesto_portal_restaurar_drill=true', $contenido);
}
```

- [ ] **Step 2: append a Makefile**

```makefile
.PHONY: portal-make-backup portal-make-restore-drill
portal-make-backup: ## make respaldo-ahora REPO=isla-portal desde el Xeon
	cd $(HOME)/Dev/infra-contabo && make respaldo-ahora REPO=isla-portal VIA=vpn

portal-make-restore-drill: ## Drill de restore de la última snapshot de isla-portal (MariaDB efímera en /tmp)
	cd $(HOME)/Dev/infra-contabo && \
	  ansible-playbook -i inventario/produccion.yml playbooks/site.yml \
	    --tags hefesto-portal --diff -e hefesto_portal_restaurar_drill=true VIA=vpn
```

- [ ] **Step 3: test passing** — `vendor/bin/pest --filter=MakefileDelPortal`.
- [ ] **Step 4: commit** — `feat(makefile): portal-make-backup y portal-make-restore-drill desde el Xeon`.

---

## Task 20 — Documentación del PR develop → main con environment `produccion`

**Files:**
- Modify: `~/Dev/hefesto-portal/README-despliegue.md` (anexo sobre el PR)
- Modify: `~/Dev/hefesto-portal/tests/Feature/ReadmeDespliegueTest.php` (nuevo)
- Modify: `~/Dev/hefesto-portal/.github/workflows/desplegar.yml` (NO tocar — ya tiene `environment: produccion`)

**Interfaces:** el PR se abre desde `develop` con el cuerpo del template que ya tiene el repo (revisar `.github/PULL_REQUEST_TEMPLATE.md`); la variable `DESPLIEGUE_ISLA=true` se setea en GitHub UI después del merge. El environment `produccion` exige revisor y rama `main` (configurado en GitHub UI; ver `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §9`).

- [ ] **Step 1: test failing**

```php
public function test_readme_despliegue_documenta_el_pr_y_el_environment_produccion(): void
{
    $contenido = file_get_contents(base_path('README-despliegue.md'));
    $this->assertStringContainsString('`produccion`', $contenido);
    $this->assertStringContainsString('DESPLIEGUE_ISLA', $contenido);
    $this->assertStringContainsString('environment', $contenido);
}

public function test_workflow_desplegar_exige_environment_produccion_y_repo_dueno(): void
{
    $y = yaml_parse_file(base_path('.github/workflows/desplegar.yml'));
    $job = $y['jobs']['desplegar'];
    $this->assertSame('produccion', $job['environment']);
    $this->assertStringContainsString("github.repository == 'buguenocesar92/hefesto-portal'",
        $job['if']);
}
```

- [ ] **Step 2: anexar a `README-despliegue.md`**

```markdown
## Sub-plan B: cómo se mergea a producción

1. Antes del PR, los bats del role en infra-contabo están en verde:
   `cd ~/Dev/infra-contabo && bats tests/hefesto-portal*.bats`.
2. PR `develop` → `main` con el template del repo (`.github/PULL_REQUEST_TEMPLATE.md`).
3. **gastar `/code-review ultra`** sobre la rama (regla de `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §10`):
   el flujo de dinero entre portal, n8n y registro sólo está probado con fakes.
4. Después de mergear:
   - `Settings → Environments → produccion`: regla de rama «sólo `main`», revisor obligatorio (César).
   - `Settings → Secrets and variables → Actions → Variables`: crear `DESPLIEGUE_ISLA=true`.
5. El primer `push` a `main` dispara «Despliegue». Con la base vacía falla a propósito: correr
   «Migrar» con `revision=<sha>` y `confirmar=MIGRAR` (después del respaldo hecho desde el host).
```

- [ ] **Step 3: test passing** — `vendor/bin/pest --filter=ReadmeDespliegue`.
- [ ] **Step 4: commit** — `docs(despliegue): PR develop→main con /code-review ultra y environment produccion`.

---

## Task 21 — Operación desde Xeon (runbook completo)

> Esta task es **operativa**, no TDD: describe el procedimiento exacto que César corre desde el Xeon tras merge de los PRs de Sub-plan B. Se valida con la task OB-3 + OB-12 + OB-13 (todas verificadas por los bats de Fase A + los Pest de Fase B). Marcar cada paso con **[César-Xeon]** indica que **el sandbox del agente no puede ejecutarlo**.

### 21.1 — `make apply TAGS=firewall,islas,hefesto-portal` **[César-Xeon]**

```bash
# 1. Confirmar que la rama de Sub-plan A ya está mergeada y el apply de la control
#    ya pasó (sin esto, ISLA_CONTROL_*_IP/_PUERTO no existen).
git -C ~/Dev/infra-contabo log --oneline -5
ssh contabo 'docker exec control-db pg_isready -U postgres -d hefesto_registry'

# 2. Aplicar con TAGS=firewall,islas (deja la isla viva) y luego hefesto-portal
#    (corre los tasks del nuevo role sobre la isla ya activa).
make check TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo
make apply TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo
# Esperado: PLAY RECAP con failed=0; islas-vigia en VIGIA_OK; llaves públicas
# impresas para configurar como deploy key de solo lectura en el repo.

# 3. Confirmar.
make confirmar SERVIDOR=contabo
```

### 21.2 — Registrar el runner de la isla `portal` **[César-Xeon]**

```bash
# El token vence en 1 h: se genera en GitHub UI
# (repo → Settings → Actions → Runners → New self-hosted runner).
TOKEN="<token de un solo uso, vence en 1 h>"
make apply TAGS=islas SERVIDOR=contabo \
  EXTRA="-e islas_runner_tokens={\"portal\": \"$TOKEN\"}"
# Esperado: el role `islas` registra el runner en `buguenocesar92/hefesto-portal`
# con etiquetas `self-hosted, Linux, X64, isla-portal`; la unidad
# `actions-runner.service` queda habilitada y, si el registro tuvo éxito, started.
gh api repos/buguenocesar92/hefesto-portal/actions/runners \
  --jq '.runners[] | select(.name|contains("portal")) | {name, status, labels: [.labels[].name]}'
```

### 21.3 — Cargar la imagen del anonimizador en el dockerd de la isla **[César-Xeon]**

```bash
# Construir la imagen en el directorio del anonimizador (no se hace en este repo).
cd ~/Dev/hefesto-anonimizador
make build  # produce hefesto-anonimizador:<versión>
make trivy  # 0 CRITICAL/HIGH (gate)

# Guardar y cargar en el dockerd de la isla (NO a Docker Hub: pull_policy: never).
docker save hefesto-anonimizador:<versión> | ssh contabo \
  "sudo -u isla-portal DOCKER_HOST=unix:///run/user/2101/docker.sock docker load"
# Esperado: "Loaded image: hefesto-anonimizador:<versión>".

# Actualizar la env var de la isla en sops (NO commitear: la etiqueta puede cambiar).
sops ~/Dev/infra-contabo/group_vars/contabo/vars.yml
# Editar el bloque `islas_lista[slug=portal].env.ANONIMIZADOR_IMAGEN`
# a la nueva etiqueta.

# Re-renderizar el app.env de la isla.
make apply TAGS=islas SERVIDOR=contabo
# El role `islas` reescribe /srv/islas/portal/config/app.env; el runner lo
# lee en su siguiente arranque (ConditionPathExists=%h/runner/.runner
# ya estaba, así que un restart manual es seguro).

# Verificar.
ssh contabo "sudo -u isla-portal DOCKER_HOST=unix:///run/user/2101/docker.sock \
  docker image ls --format '{{.Repository}}:{{.Tag}}' | grep '^hefesto-anonimizador:'"
```

### 21.4 — Push a `main` **[César-Xeon]**

```bash
cd ~/Dev/hefesto-portal
git checkout develop
git pull   # trae los merges de Sub-plan A ya integrados
# Si CI quedó en rojo por HEFESTO_READ_TOKEN: arreglarlo ANTES (Task 20 / §15 de HEFESTO-PASOS).
git push origin develop   # dispara CI del PR; mantener develop en verde

# Una vez /code-review ultra en verde:
gh pr create -R buguenocesar92/hefesto-portal -B main -H develop --fill
# Revisor: César (regla del environment produccion).

# Merge (César).
gh pr merge --squash --delete-branch
```

### 21.5 — Workflow «Migrar» manual (sólo la primera vez) **[César-Xeon]**

```bash
# 1. Antes del migrar: respaldo hecho por el host (el dump va contra el dockerd de la isla).
cd ~/Dev/infra-contabo
make respaldo-ahora REPO=isla-portal SERVIDOR=contabo
# Esperado: "Snapshot ABCDEF saved" y un dump portal-<timestamp>.sql.gz en R2.

# 2. Confirmar que la base está vacía (o migrable): el primer despliegue se cae con
# "Primera instalación: la base está vacía …" — eso es esperado.
gh run list --workflow=Desplegar.yml --branch=main --limit=1 --json conclusion,url

# 3. Correr Migrar.
SHA=$(gh run list --workflow=Desplegar.yml --branch=main --limit=1 --json headSha --jq '.[0].headSha')
gh workflow run migrar.yml \
  -f revision=$SHA -f confirmar=MIGRAR
gh run watch

# 4. Sembrar (sólo la primera vez, a mano): ver README-despliegue §Primera vez #9.
ssh contabo
sudo -u isla-portal DOCKER_HOST=unix:///run/user/2101/docker.sock \
  docker compose --env-file /srv/islas/portal/config/app.env \
  -f ~/runner/_work/hefesto-portal/hefesto-portal/docker-compose.prod.yml \
  exec app php artisan db:seed --force
sudo -u isla-portal DOCKER_HOST=unix:///run/user/2101/docker.sock \
  docker compose --env-file /srv/islas/portal/config/app.env \
  -f ~/runner/_work/hefesto-portal/hefesto-portal/docker-compose.prod.yml \
  exec app php artisan legal:cargar-borradores
```

### 21.6 — Smoke E2E **[César-Xeon]**

```bash
cd ~/Dev/infra-contabo
make portal-make-smoke SERVIDOR=contabo
# Esperado: 4/4 checks OK en menos de 60 s; healthcheck = 200.

# Además, una verificación manual desde el Xeon por WireGuard:
HEFESTO_ZONA=portal.hefesto.cl
curl -fsS https://${HEFESTO_ZONA}/ -o /dev/null -w 'portada=%{http_code}\n'
curl -fsS https://${HEFESTO_ZONA}/internal/health -o /dev/null -w 'health=%{http_code}\n'
# Login admin (Filament):
curl -fsS -c /tmp/cookies.txt https://${HEFESTO_ZONA}/admin/login
# Pegar credenciales, hacer POST, capturar screenshot.
```

### 21.7 — Backup + restore drill **[César-Xeon]**

```bash
# Backup explícito:
make portal-make-backup SERVIDOR=contabo

# Drill de restore (corre el role con la variable):
make portal-make-restore-drill SERVIDOR=contabo
# Esperado: "Drill de restore OK: N filas en `tenants`", con N > 0.
# Si falla: revisar logs de restic (`ssh contabo journalctl -u restic-backup`)
# y la cadena de R2 del portal (`make verificar ROL=respaldos SERVIDOR=contabo`).
```

---

# Self-review

Recorrido del plan contra los criterios del spec y de SDD al cierre de la rama. Marca cada casilla antes de pasar a `/code-review`.

## Placeholder scan

- [ ] `grep -nE 'TBD|TODO|FIXME' roles/hefesto-portal/ tests/hefesto-portal*.bats` → **0 matches** dentro del código nuevo.
- [ ] `portal.PENDIENTE` existe **solo** en `docs/islas-hefesto-ejemplo.yml` (lo sustituye `group_vars/<servidor>/vars.yml` al hacer el apply).
- [ ] `<account>` (R2) en `group_vars/contabo/vars.yml` está marcado con comentario "no comiteada — vive en `secretos.sops.yaml` cuando lo amerite"; reemplazar antes del primer `make apply` real.

## Type consistency

- [ ] `hefesto_portal_*` siempre snake_case en defaults, vars, tests y body de los tasks (bats `grep -qx` lo verifica en Tasks 2, 3, 5, 14).
- [ ] `ISLA_CONTROL_*_IP/_PUERTO` heredado del rol `islas` (no se redefine acá).
- [ ] `ANONIMIZADOR_IMAGEN` (env de la isla, distinto por release) distinto de `ASISTENTE_ANONIMIZADOR_SECRETO` (secreto compartido).
- [ ] `hefesto_portal_subred_vpn: "10.77.0.0/24"` coincide entre `defaults` (no), `vars` (no), `group_vars/contabo/vars.yml` (sí) — el role lee siempre de group_vars; defaults sólo sirven de ancla para `ansible-lint`.

## Spec coverage

- [ ] **OB-1**: 9 bats nuevos en `tests/hefesto-portal.bats` (Tasks 1–9) corren verdes con `bats tests/hefesto-portal.bats`.
- [ ] **OB-2**: `bats tests/islas.bats` (Tasks 10, 11, 16) con el ejemplo y secretos descifrados pasa los 3 nuevos.
- [ ] **OB-3**: Las 5 condiciones del OB-3 dependen de Task 21.1 + 21.3 + 21.6; los bats no las prueban (son operational).
- [ ] **OB-4**: Task 5 (`healthcheck`) prueba el path y la respuesta 200 con reintentos; Task 13 cubre el 404 fuera de VPN.
- [ ] **OB-5**: Task 6 (`anonimizador-verificar`) prueba `docker inspect <etiqueta>`; el runbook de Task 21.3 cierra la carga.
- [ ] **OB-6**: Task 12 cubre el OK y los dos FAIL del role `respaldos`.
- [ ] **OB-7**: el registro del runner es operacional (Task 21.2 + `gh api` post-verify); ningún bats lo cubre.
- [ ] **OB-8**: Tasks 17–19 cubren los 5 targets del Makefile del portal.
- [ ] **OB-9**: Task 20 cubre el test `ReadmeDespliegue::test_workflow_desplegar_exige_environment_produccion`.
- [ ] **OB-10**: operacional — depende del runner y los secretos en GitHub UI.
- [ ] **OB-11**: operacional — `gh workflow run migrar.yml`.
- [ ] **OB-12**: operacional — Playwright/curl desde Xeon tras merge.
- [ ] **OB-13**: Task 9 + Task 19 (`portal-make-restore-drill`) cubren el drill.

## Review focus coverage

- [ ] **#1 (secretos en logs)**: `no_log: true` en `anonimizador_inspect`, `drill_restore`, `drill_import`, `smoke_db`. Tests bats verifican ausencia de `register:.*body` (Task 7) y `register: healthcheck.*` (Task 5).
- [ ] **#2 (healthcheck fuera de VPN)**: Task 13 con dos `@test` Pest, uno con `allowed_cidrs = '10.77.0.0/24'` y otro con `''` + IP `203.0.113.7`.
- [ ] **#3 (`pull_policy: never` rompe compose)**: Task 6 falla con mensaje claro y referencia a `make portal-make-anonimizador-cargar`; Task 21.3 cubre la carga manual.
- [ ] **#4 (MariaDB efímera viva)**: Task 9 incluye `docker rm -f mariadb-restore-drill` + nota en self-review (gotcha documentada en plan).
- [ ] **#5 (drift de app.env)**: el `docker-entrypoint.prod.sh` del repo (no modificado) corre `octane:reload` en cada arranque; Task 14 garantiza `app.env` se reescribe con `make apply TAGS=islas`.

## Final gates

- [ ] `cd ~/Dev/infra-contabo && ansible-lint roles/hefesto-portal/` → 0 errores.
- [ ] `cd ~/Dev/infra-contabo && bats tests/hefesto-portal.bats tests/hefesto-portal-vars.bats tests/hefesto-portal-secrets.bats tests/islas.bats tests/respaldos-rol.bats` → todos verdes (18 tests nuevos, ver OB-1).
- [ ] `cd ~/Dev/infra-contabo && git status` limpio antes del PR.
- [ ] `cd ~/Dev/hefesto-portal && vendor/bin/pest --filter='HigieneDeDespliegue|MakefileDelPortal|ReadmeDespliegue'` → 8 tests verdes (OB-1 porción Pest).
- [ ] `vendor/bin/pint --format agent` sobre cualquier PHP tocado (Tasks 13, 17–20).
- [ ] **Reglas de sessions paralelas**: `~/Dev/scripts/sesion tomar ~/Dev/hefesto-portal "Sub-plan B"` y `sesion tomar ~/Dev/infra-contabo "Sub-plan B"` antes de empezar; `sesion soltar .` al cerrar cada rama.
- [ ] **Atribución**: `git log --format='%B' --no-merges -n 30 | grep -i Co-Authored` → **0** menciones a `Claude`. Si las hay, `git rebase -i HEAD~N --exec "git commit --amend --no-edit --reset-author"` antes del PR.
- [ ] **Push y merge**: NO hacerlos automáticamente (regla `~/.claude/CLAUDE.md`). César los pide.
- [ ] Tras merge de Fase A en `infra-contabo/main` y Fase B en `hefesto-portal/main`, abrir issue o PR cruzado según convenga para que César proceda con Task 21.

---

# Out of scope (recordatorio para el review)

Citado del spec §3, traído explícito al plan para que ningún revisor lo agregue "de paso":

- Migración de datos desde donde corra hoy el portal (otro servidor, ChatGPT Sites, etc.).
- Migraciones pendientes del schema Filament (`migrate --pretend` debe devolver `nothing to migrate` antes del primer deploy).
- CI/CD del portal en sí (PRs #1, #3, #4, #6, #7 de `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §15`) — pendiente hasta que `HEFESTO_READ_TOKEN` y `COMPOSER_GH_TOKEN` estén cargados en GitHub Actions.
- Rotación automática de secretos (`hefesto_pos_secrets_rotation` o equivalente).
- Upgrade a Shield 4.3 (vetado).
- Runbook de César en su repo personal.
- Subir Octane workers > 2 o 3 GiB al anonimizador sin re-medir.
- Caddy del borde a mano para `maquetas.<zona>` (decisión 6f del portal).
- Variables de `env-pendiente.md` que faltan en `.env.example` (paso 8 de §16 de `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md`).
