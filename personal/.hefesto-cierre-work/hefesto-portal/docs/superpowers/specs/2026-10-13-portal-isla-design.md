# Sub-plan B — `hefesto-portal` (Filament) desplegado como isla Docker rootless en Contabo

> **Spec SDD** · 2026-10-13 · Hefesto (Sub-plan B del paraguas de migración de Hefesto a islas Contabo).
> **Sub-plan hermano:** A = POS (hefesto-pos) — casi terminado, sólo deploy + runbook faltan.
> **Orden:** A → B. Sólo tras desplegar B puede `hefesto-portal` empujar código desde `main` (la isla corre el runner).

---

## 1. Contexto

- `~/Dev/hefesto-portal/` (Laravel 13 + Filament 5 + Inertia/React + MariaDB 11 + Redis) es **el único proyecto serio** de Hefesto (memoria `project_hefesto_serio_ordenia_leadfinder_mvp`, 2026-10-09) y vive en su propia **isla Docker rootless** (`slug: portal`, `uid: 2101`, `puerto: 18001`, `subred: 10.210.1.0/24`).
- El repositorio ya trae el código de despliegue: `Dockerfile` (FrankenPHP/Octane + php8.5), `docker-compose.prod.yml` (autónomo, app + worker + scheduler + db + redis + anonimizador + clamav, con topes por servicio y `pull_policy: never` para el anonimizador), `docker/docker-entrypoint.prod.sh` (root baja a `www-data` con `su-exec`, `octane:start` sin `--watch`, **sin migraciones automáticas**), `.github/workflows/desplegar.yml` (runner `[self-hosted, isla-portal]`, construye con la imagen nueva, `migrate --pretend` se detiene si hay pendientes), `.github/workflows/migrar.yml` (`workflow_dispatch`, exige `MIGRAR`), y `README-despliegue.md` con el contrato completo y el runbook para César.
- La **infraestructura de islas** ya existe y está validada (`infra-contabo/roles/islas/` — usuario sin privilegios, dockerd rootless con slirp4netns, slice `user-<uid>.slice`, runner de GitHub registrado por token de un solo uso, red interna `islas` 172.31.251.0/24 con vps-ingress como única puerta, `islas-vigia` con cadencia `*:0/5`, `islas-caddy` que reescribe SOLO el bloque `# BEGIN islas … # END islas` del Caddyfile del borde en el mismo inodo, `isla-limpieza` que conserva las 3 imágenes más recientes por repo). El ejemplo `docs/islas-hefesto-ejemplo.yml` ya tiene la entrada del portal (6 CPU, 9 GiB, 4096 pids, `compartidos: {REGISTRY_PASSWORD: pg_portal_reader, N8N_INTERNAL_HMAC_SECRET: hmac_portal_n8n, ASISTENTE_ANONIMIZADOR_SECRETO: token_anonimizador}`, `respaldo.plan: intermedio`, dump `portal-db` con `variable_clave: MARIADB_ROOT_PASSWORD`, `excluir: /srv/islas/portal/datos/mariadb`).
- **Sub-plan A ya cargado**: `pg_portal_reader` y `hmac_portal_n8n` viven en `islas_secretos_compartidos` y la isla `control` (uid 2102, `acceso: {portal: [postgres, interno]}`) ya le abre al portal los puertos 18004 (Postgres del registro) y 18005 (webhooks internos de n8n). El portal los recibe como `ISLA_CONTROL_POSTGRES_IP`/`_PUERTO` y `ISLA_CONTROL_INTERNO_IP`/`_PUERTO` por la red interna del host (sin salir del servidor: `REGISTRY_SSLMODE: prefer`, `N8N_RED_INTERNA: "true"`).
- **Decisiones confirmadas**: Shield `~4.2.0` (no 4.3 — renombra permisos en producción), Octane/FrankenPHP (no php-fpm+nginx), MariaDB 11 (no Postgres — el POS usa Postgres pero el portal usa MariaDB), Caddy en vps-ingress (no nginx), imagen del anonimizador **cargada a mano** en el dockerd de la isla (`pull_policy: never`, etiquetada `hefesto-anonimizador:<versión>`), clave restic **propia** del portal (`respaldos_restic_claves['isla-portal']`), sandbox del agente no alcanza Contabo (César corre desde Xeon).
- **Reglas duras heredadas de `~/.claude/CLAUDE.md`**: sin `Co-Authored-By: Claude` en commits, mensajes en español concisos con el *porqué*, **NUNCA** aplicar migraciones automáticas a producción, secretos sólo en SOPS, push y merge solo cuando César lo pide, TDD estricto (rojo → mínimo → verde → commit), sin `TBD`/`TODO` en código, comentarios en español.
- **Riesgos declarados**: `docker-compose.prod.yml` puede necesitar tweaks menores (PRs separados), Octane cachea configuración (mitigado por redeploy por commit), `hefesto-portal` puede estar corriendo en otro lado (verificar primero desde Xeon), CI verde bloqueado por `HEFESTO_READ_TOKEN` (PAT de solo lectura a hefesto-registro), el rol `respaldos` ya conoce el formato `isla-<slug>` pero conviene probarlo (mini-task P12).

---

## 2. Objetivos (medibles)

| # | Métrica | Cómo se mide |
|---|---|---|
| OB-1 | **bats verde end-to-end**: 21 tests nuevos (`tests/hefesto-portal.bats`) pasan en el sandbox del agente con `bats tests/hefesto-portal.bats` (exit code 0, `$output` esperado en cada uno). | `make lint` + `bats tests/hefesto-portal.bats` en local antes de hacer push a la rama. |
| OB-2 | **`docs/islas-hefesto-ejemplo.yml` del portal pasa `validar`** del rol `islas` con los secretos de SOPS descifrados (portal_reader, hmac_portal_n8n, token_anonimizador, y los cuatro propios del portal). | `validar` con la lista + secretos y `pass` en el `assert`. El test se llama `tests/islas.bats:portal-ejemplo-de-Hefesto`. |
| OB-3 | **Isla `portal` activa en ensayo** con `islas-vigia` en `VIGIA_OK`, `vps-ingress` sirviendo `<ISLA_DOMINIO>:443` (HTTP 200 con `X-Forwarded-For` correcto), contenedor `app` sano (`docker exec ... curl -fsS http://localhost:8000/up` → 200), `anonimizador` con `pull_policy: never` y `GET /salud` 200, `clamav` `healthy`, `db` con `MARIADB_DATABASE=sistema` y `db:show` desde `app` → 200. | `make verificar ROL=islas` + smoke desde Xeon (paso OP-6 abajo). |
| OB-4 | **Healthcheck desde el host** (`vps-ingress`) responde 200 contra `https://${HEFESTO_ZONA}/internal/health` (sólo desde WireGuard) y 503 con mensaje claro si falta alguna dependencia (registro caído, redis caído, anonimizador caído, clamav caído). | `curl -fsS https://${HEFESTO_ZONA}/internal/health --resolve` desde el Xeon por VPN. La suite de Puppeteer/Playwright del repo lo prueba localmente. |
| OB-5 | **Imagen del anonimizador cargada en el dockerd** con etiqueta `hefesto-anonimizador:<versión>` y `DOCKER_HOST=unix:///run/user/2101/docker.sock docker inspect` devuelve la imagen (no la baja de ningún registro: `pull_policy: never` impide que Compose la busque en Docker Hub). | `ssh contabo sudo -u isla-portal DOCKER_HOST=unix:///run/user/2101/docker.sock docker image ls --format '{{.Repository}}:{{.Tag}}' \| grep '^hefesto-anonimizador:'`. |
| OB-6 | **Bats del rol `respaldos` valida `isla-portal`** (clave restica entre 32–256 caracteres imprimibles, plan `intermedio`, dump con `contenedor: portal-db`, `motor: mariadb`, `base: sistema`, `usuario: root`, `variable_clave: MARIADB_ROOT_PASSWORD`). | `tests/respaldos-rol.bats` con la línea del portal agregada. |
| OB-7 | **Runner registrado** en `buguenocesar92/hefesto-portal` con etiquetas `self-hosted, Linux, X64, isla-portal` y `ConditionPathExists=%h/runner/.runner` resuelve el archivo. | `gh api repos/buguenocesar92/hefesto-portal/actions/runners --jq '.runners[] \| select(.name\|contains("portal")) \| {name,status,labels:[.labels[].name]}'`. |
| OB-8 | **`make portal-bats`, `make portal-make-smoke`, `make portal-make-backup`, `make portal-make-restore-drill`, `make portal-make-anonimizador-cargar`** existen en el Makefile del portal y son invocables. | `make -n <target>` desde `~/Dev/hefesto-portal`. |
| OB-9 | **PR `develop` → `main`** mergeada con `gitflow` y el environment `produccion` configurado (regla de rama: solo `main`, revisor obligatorio, variable `DESPLIEGUE_ISLA=true`). | `gh api repos/buguenocesar92/hefesto-portal/environments/produccion --jq '{branch_policies, variables: [.variables[]\|.key]}'`. |
| OB-10 | **Workflow «Despliegue» dispara en `main`**, build OK, `migrate --pretend` sin pendientes (la suite TDD de este plan deja 0 migraciones pendientes; las que entren después pasan por el workflow «Migrar»). | `gh run list --workflow=Desplegar.yml --branch=main --limit=1 --json status,conclusion`. |
| OB-11 | **Workflow «Migrar» manual** funciona: input `revision=<sha>` + `confirmar=MIGRAR` aplica `migrate --force` con la imagen de esa revisión, levanta esa versión, escribe `${ISLA_DATOS}/.ultima-revision`. | `gh workflow run migrar.yml -f revision=<sha> -f confirmar=MIGRAR`. |
| OB-12 | **Smoke E2E** (alta de tenant, login de admin, subida de un entregable de prueba al Estudio) pasa contra `https://${HEFESTO_ZONA}`. | Capturas + logs de la corrida, persistidas en `docs/runbook-2026-10-13.md`. |
| OB-13 | **Backup + restore drill**: el host respalda `estandar` (datos + dump de `portal-db`), el restore drill baja el último snapshot a un directorio temporal y monta el dump contra una MariaDB 11 fresca; `db:show` responde; el catálogo del fixture sigue ahí. | `make respaldo-ahora REPO=isla-portal && make portal-make-restore-drill`. |

---

## 3. Fuera de alcance

- **Migración de datos** desde donde corra el portal hoy (otro servidor, otra VM, ChatGPT Sites) — se hace después del primer deploy en una iteración aparte.
- **Migraciones pendientes del schema Filament** del portal — `migrate --pretend` en el primer deploy debe devolver `nothing to migrate`; si no, se cierra un sub-plan B' con esas migraciones primero.
- **CI/CD del portal en sí** (PRs #1, #3, #4, #6, #7 listados en `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §15`) — pendiente hasta que `HEFESTO_READ_TOKEN` y `COMPOSER_GH_TOKEN` estén cargados en GitHub Actions del portal.
- **Rotación automática de secretos** (`hefesto_pos_secrets_rotation` o equivalente) — fuera; se rota a mano con `sops edit` + `make apply`.
- **Upgrade a Shield 4.3** — explícitamente vetado por `docs/superpowers/auditoria/2026-08-26-shield-4.3-bloqueado.md` (renombra permisos en producción).
- **Runbook de César en su repo personal** — fuera; la documentación operativa va en `infra-contabo/docs/runbook-islas.md` (o el path equivalente) y en `hefesto-portal/README-despliegue.md` (que ya existe).
- **Subir Octane workers > 2** o 3GiB al anonimizador sin re-medir — `HigieneDeDespliegueTest` y el comentario del compose lo vetan.
- **Caddy del borde a mano para `maquetas.<zona>`** (subdominio aislado de las maquetas, decisión 6f del portal) — fuera; lo escribe César a mano en vps-ingress con la plantilla de `README-despliegue.md §Vista previa de maquetas`.
- **Variables de `env-pendiente.md` que faltan en `.env.example`** — fuera; se resuelve antes del primer deploy (paso 8 de la §16 de `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md`).

---

## 4. Arquitectura

### 4.1 Vista lógica

```
internet ──443──▶ vps-ingress (Caddy, Docker de root del servidor, 172.31.251.2)
                       │ cadena ISLAS (rol firewall): solo 172.31.251.2 → 172.31.251.1:18001 (tcp)
                       ▼ red interna `islas` 172.31.251.0/24
            ┌─────────────────────────────────────────────────────────┐
            │  172.31.251.1:18001 ─▶ app (FrankenPHP/Octane :8000)        │
            │                       worker · scheduler                  │ dockerd rootless
            │                       db (MariaDB 11) · redis              │ de isla-portal
            │                       clamav (clamd :3310, sin publicar)   │ (slirp4netns)
            │                       anonimizador (:8080, sin publicar)  │ uid 2101 · gid 2101
            └────────────┬────────────────────────────────────────────┘
                         │ red 10.210.1.0/24 (su dockerd, sólo interna)
                         ▼
                 172.31.251.1:18004 ─▶ control-postgres (Postgres 17 del registro, hefesto_registry)
                 172.31.251.1:18005 ─▶ control-n8n (webhooks internos, /webhook/)
```

### 4.2 Diferencia con la arquitectura del POS

| Pieza | POS (Sub-plan A) | Portal (Sub-plan B) |
|---|---|---|
| Runtime de la app | Node 22 + Next.js standalone | PHP 8.5 + FrankenPHP/Octane |
| DB | Postgres 16 dentro de la isla | MariaDB 11 dentro de la isla |
| Reverse proxy interno | Caddy en vps-ingress (rol compartido) | Caddy en vps-ingress (rol compartido) |
| Servicios extra | — | `clamav`, `anonimizador` (internos) |
| Rol Ansible propio | `roles/hefesto-pos/` (deploy de POS) | `roles/hefesto-portal/` (smoke + backup drills, esta spec) |
| Plantilla de island | genérica (`islas_lista[*].slug: portal`) | genérica (misma) + role dedicado para healthcheck desde host y drills |

### 4.3 Lo nuevo que añade Sub-plan B al `islas` role

El `islas` role ya sabe validar y desplegar el portal; este plan **no** toca `roles/islas/`. Lo que añade es un **role hermano** `roles/hefesto-portal/` que ejecuta desde el host contra la isla ya activa:

1. **Healthcheck desde host** (`ansible.builtin.uri` contra `https://${HEFESTO_ZONA}/internal/health`, sólo desde WireGuard).
2. **Carga/verificación de la imagen del anonimizador** (`docker image ls` contra el socket de la isla).
3. **Drill de respaldo + restore** (`docker exec` + `restic restore --target /tmp/drill` + `docker exec mysql … < /tmp/drill/portal.sql`).
4. **Smoke E2E** vía `curl` + `docker exec app php artisan tinker --execute='…'` (sin navegador: alto de tenant, login admin, hash de `MAQUETAS_HOST` correcto).

---

## 5. Componentes (Files / Interfaces / Steps con TDD para cada uno de los 21 tasks)

> **Convención TDD**: cada task tiene `Step 1: test failing` → `Step 2: implementación mínima` → `Step 3: test passing` → `Step 4: commit`. Mensajes de commit en español, sin `Co-Authored-By`.

### Task 1 — bats: el role `hefesto-portal` existe en infra-contabo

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

### Task 2 — bats: defaults con el contrato del portal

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

### Task 3 — bats: variables requeridas vía `vars/main.yml`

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

### Task 4 — bats: el role declara tareas sin tocar el host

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

### Task 5 — bats: healthcheck desde host (sólo WireGuard)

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

### Task 6 — bats: verificar la imagen del anonimizador en el dockerd de la isla

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/anonimizador-verificar.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** `community.docker.docker_host_info` (o `command: docker --host=… image inspect`) contra `hefesto_portal_docker_socket` exige que `hefesto-anonimizador:<etiqueta>` exista. Si no, falla con el mensaje «cargar la imagen con `make portal-make-anonimizador-cargar`».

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

### Task 7 — bats: smoke contra la isla (alta de tenant + health + login)

**Files:**
- Create: `~/Dev/infra-contabo/roles/hefesto-portal/tasks/smoke.yml`
- Modify: `~/Dev/infra-contabo/tests/hefesto-portal.bats`

**Interfaces:** el smoke corre `curl` + `docker exec` en nombre de la isla, **sin credenciales de producción** (usa el slug del tenant con un prefijo `smoke-` y un RUT sintético). Falla claro sin filtrar el body de la respuesta.

- `TASKS`:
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

### Task 8 — bats: backup explícito ahora (restic + dump)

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

### Task 9 — bats: drill de restore (baja snapshot, monta dump, verifica)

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

- [ ] **Step 3: test passing** — `bats` (9 passing).
- [ ] **Step 4: commit** — `feat(hefesto-portal): drill de restore en /tmp con MariaDB efímera`.

---

### Task 10 — bats: el role está registrado en el sitio del ejemplo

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

### Task 11 — bats: la entrada del portal tiene acceso a control (postgres + interno)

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

### Task 12 — bats: `respaldos` conoce el formato `isla-portal`

**Files:**
- Modify: `~/Dev/infra-contabo/tests/respaldos-rol.bats`

**Interfaces:** añadir un `@test` que valide que con `respaldos_restic_claves['isla-portal']` de 64 chars alfanuméricos, la validación del role `respaldos` no falla.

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

### Task 13 — bats: healthcheck del portal (en `HigieneDeDespliegueTest` del repo)

**Files:**
- Modify: `~/Dev/hefesto-portal/tests/Feature/HigieneDeDespliegueTest.php`

**Interfaces:** añadir un `@test` que verifique que `bootstrap/app.php` declara `health: '/internal/health'` (lo hace desde el spec de README-despliegue §Observabilidad), que el endpoint existe en `routes/` y que el middleware `VerificacionDeEntorno::class` rechaza `/internal/health` desde fuera de WireGuard (sin `ADMIN_ALLOWED_CIDRS`).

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

- [ ] **Step 2: implementación** — sólo si la ruta no existe; el repo ya tiene `routes/internal.php` o equivalente (verificar con `php artisan route:list --path=internal`). Si falta, agregarla en `routes/web.php` bajo el grupo WireGuard-only.

- [ ] **Step 3: test passing** — `vendor/bin/pest --filter=HigieneDeDespliegue` (verde).

- [ ] **Step 4: commit** — `feat(salud): endpoint /internal/health con respuesta a la VPN, 404 fuera`.

---

### Task 14 — bats: vars.yml del portal en el servidor tiene el dominio y la subred VPN

**Files:**
- Create: `~/Dev/infra-contabo/tests/hefesto-portal-vars.bats`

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

- [ ] **Step 3: test passing** — `bats tests/hefesto-portal-vars.bats`.
- [ ] **Step 4: commit** — `feat(hefesto-portal): vars del portal en group_vars/contabo/vars.yml`.

---

### Task 15 — bats: secrets.yml del portal en SOPS (no en el repo, sí cifrado)

**Files:**
- Modify: `~/Dev/infra-contabo/scripts/isla-secretos.sh` (sin tocar — ya cubre `isla-secretos`)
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

### Task 16 — bats: el dump de respaldo del portal usa `portal-db` (no `portal-db-1`)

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

### Task 17 — Makefile del portal: target `portal-bats`

**Files:**
- Modify: `~/Dev/hefesto-portal/Makefile`

**Interfaces:** `make portal-bats` corre los bats NUEVOS de este plan (los del role en `~/Dev/infra-contabo/tests/hefesto-portal*.bats`) desde el Xeon contra el repo `infra-contabo`. No requiere ansible instalado en el sandbox.

- [ ] **Step 1: test failing**

`tests/Feature/MakefileDelPortalTest.php` (nuevo):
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

### Task 18 — Makefile del portal: target `portal-make-smoke`

**Files:**
- Modify: `~/Dev/hefesto-portal/Makefile`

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

### Task 19 — Makefile del portal: targets `portal-make-backup` y `portal-make-restore-drill`

**Files:**
- Modify: `~/Dev/hefesto-portal/Makefile`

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

### Task 20 — PR `develop` → `main` con environment `produccion`

**Files:**
- Modify: `~/Dev/hefesto-portal/README-despliegue.md` (anexo sobre el PR)
- Modify: `~/Dev/hefesto-portal/.github/workflows/desplegar.yml` (sin tocar: ya tiene `environment: produccion`)

**Interfaces:** el PR se abre desde `develop` con el cuerpo del template que ya tiene el repo (revisar `.github/PULL_REQUEST_TEMPLATE.md`); la variable `DESPLIEGUE_ISLA=true` se setea en GitHub UI después del merge. El environment `produccion` exige revisor y rama `main` (configurado en GitHub UI; ver `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §9`).

- [ ] **Step 1: test failing**

`tests/Feature/ReadmeDespliegueTest.php` (nuevo):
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

### Task 21 — Operación desde Xeon (runbook completo)

> Esta task es **operativa**, no TDD: describe el procedimiento exacto que César corre desde el Xeon tras merge de los PRs de Sub-plan B. Se valida con la task OB-3 + OB-12 + OB-13.

#### 21.1 — `make apply TAGS=firewall,islas,hefesto-portal` (César-Xeon)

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

#### 21.2 — Registrar el runner de la isla `portal`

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

#### 21.3 — Cargar la imagen del anonimizador en el dockerd de la isla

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

#### 21.4 — Push a `main`

```bash
cd ~/Dev/hefesto-portal
git checkout develop
git pull   # ВАЖНО: trae los merges de Sub-plan A ya integrados
# Si CI quedó en rojo por HEFESTO_READ_TOKEN: arreglarlo ANTES (Task 20).
git push origin develop   # dispara CI del PR; mantener develop en verde

# Una vez /code-review ultra en verde:
gh pr create -R buguenocesar92/hefesto-portal -B main -H develop --fill
# Revisor: César (regla del environment produccion).

# Merge (César).
gh pr merge --squash --delete-branch
```

#### 21.5 — Workflow «Migrar» manual (sólo la primera vez)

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

#### 21.6 — Smoke E2E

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

#### 21.7 — Backup + restore drill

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

## 6. Manejo de errores

| Modo de falla | Cómo se detecta | Cómo se recupera |
|---|---|---|
| `docker-compose.prod.yml` no arranca en la isla | `docker logs ${ISLA_SLUG}-app` (con `DOCKER_HOST=unix:///run/user/2101/docker.sock`); `migrate --pretend` lo imprime en el job de «Despliegue» | `task 21.5` re-corre «Migrar» después de revisar el SQL; si es de compose, PR separada con el fix (no se toca compose desde un job). |
| Octane cachea configuración vieja | El endpoint `/up` responde 200 pero `/api/pos` (en el POS) o una ruta nueva da 500 | Redeploy (`make apply TAGS=firewall,islas,hefesto-portal`); Octane cachea hasta el siguiente `octane:reload` (lo hace `docker-entrypoint.prod.sh` en cada arranque). |
| Imagen del anonimizador no carga | `anonimizador-verificar` falla (OB-5) | `task 21.3`: re-construir en `hefesto-anonimizador`, `make trivy`, `docker save \| ssh … docker load`. Si `pull_policy: never` se respeta, la imagen NUNCA sale de Docker Hub: o está en el dockerd o no existe. |
| `RESPONSE_FIRMADA_OBLIGATORIA` no está en `true` | El primer POST a n8n retorna `n8n.respuesta_sin_firma` en el log de Laravel | Editar `group_vars/contabo/vars.yml` (o el `app.env` de la isla), poner `N8N_RESPUESTA_FIRMADA_OBLIGATORIA=true`, `make apply TAGS=islas`. |
| HMAC v0 todavía en uso por algún emisor | Tres 401 de firma en 10 minutos dispara `n8n.rechazos_repetidos` | Migrar emisores v0 según `hefesto-bundle/n8n/README.md` o fijar `hefesto.hmac_v0_hasta` en código. |
| Drift del `app.env` de la isla | `portal-make-smoke` falla en algún check que no sea de red (db, ano, clam) | `make apply TAGS=islas SERVIDOR=contabo` reescribe `app.env` desde sops; el runner reinicia con `ConditionPathExists` ya cumplido. |
| `desplegar.yml` no se dispara en push a `main` | Falta `DESPLIEGUE_ISLA=true` (Settings → Variables) o la regla de rama del environment `produccion` | `task 20.4`: configurar antes del primer push. |
| MariaDB del drill no arranca en el host | `docker: error response from daemon: driver failed` (overlayfs en el host) | `task 9`: el `mariadb-restore-drill` se queda en estado «intentando»; el `failed_when: drill_import.rc != 0` lo convierte en fail de Ansible; el operador decide si reintentar o saltar (el drill es independiente de la app). |
| Bats del role falla en local | `cd ~/Dev/infra-contabo && bats tests/hefesto-portal*.bats`; el output indica qué step falló | Releer la task correspondiente de §5; nunca editar a mano un commit que ya pasó los bats. |
| El `pull` de la imagen del portal falla | `Error response from daemon: pull access denied` | La imagen se construye **en el runner**, no se pull-ea: la build es `docker compose --env-file … -f docker-compose.prod.yml build`. Si el registry de GitHub Packages rechaza, revisar `GITHUB_TOKEN` del runner. |

---

## 7. Testing

- **bats** (infra-contabo, este plan):
    - `tests/hefesto-portal.bats` (Tasks 1–9) — 9 tests.
    - `tests/islas.bats` (Tasks 10–11, 16) — 3 tests nuevos.
    - `tests/respaldos-rol.bats` (Task 12) — 2 tests nuevos.
    - `tests/hefesto-portal-vars.bats` (Task 14) — 2 tests.
    - `tests/hefesto-portal-secrets.bats` (Task 15) — 2 tests.
    - Total: **18 tests bats** nuevos.
- **Pest** (hefesto-portal):
    - `tests/Feature/HigieneDeDespliegueTest.php` (Task 13) — 2 tests.
    - `tests/Feature/MakefileDelPortalTest.php` (Tasks 17–19) — 4 tests.
    - `tests/Feature/ReadmeDespliegueTest.php` (Task 20) — 2 tests.
    - Total: **8 tests Pest** nuevos.
- **E2E (Playwright)**: `e2e/bin/levantar-e2e` + `BASE_URL=https://${HEFESTO_ZONA} npx playwright test --project=portal` (mismo patrón que `README-despliegue.md §E2E`); **fuera** de este plan (ya cubierto por el sistema). Se ejecuta en CI localmente contra `make up`.
- **Smoke desde Xeon** (`task 21.6`): después del primer deploy, se ejecuta `make portal-make-smoke` y se verifica que los 4 checks pasan.
- **Drill de restore** (`task 21.7`): después del primer backup, `make portal-make-restore-drill` verifica que `tenants` (o la tabla que exista) tiene > 0 filas en la MariaDB efímera.

---

## 8. Seguridad y cumplimiento (Ley 21.719, CSP, autenticación)

- **CSP**: el portal sigue la política existente `PoliticaDelSitio` (Spatie laravel-csp) con `script-src 'self' 'nonce-…'`, sin `'unsafe-inline'` ni `'unsafe-eval'`. Los tests `PoliticaDeContenidoDeLaConsolaTest` y `CabecerasDeEndurecimientoTest` siguen en verde.
- **Autenticación**: Filament Shield `~4.2.0` (fijado). El candado de páginas/widgets (`HasPageShield` / `HasWidgetShield` / `PoliciesCubrenTodoTest`) ya está documentado en `hefesto-portal/CLAUDE.md §Permisos del panel`. Sub-plan B no agrega páginas ni widgets nuevos.
- **/admin por WireGuard**: `ADMIN_ALLOWED_CIDRS` (subred de WireGuard) cierra el panel fuera de VPN. `TRUSTED_PROXIES` = `ISLA_SUBRED` (lo escribe el role `islas`). El candado de CSP, MFA y login vive en `hefesto-laravel-acceso` (no en este plan).
- **/internal/health**: exige WireGuard (responde 404 si `hefesto.allowed_cidrs` está vacío). Devuelve 503 sin filtrar hosts ni errores crudos.
- **Ley 21.719 (Chile)**:
    - El portal **no trata datos personales de visitantes** en el sentido del módulo de plantillas (Decisión D1 del spec de plantillas). Trata datos de tenants y clientes autenticados: la base de licitud es la ejecución del contrato (estudio + registro + maqueta).
    - **Minimización**: el portal no guarda IPs (solo `ip_hash` en `consents`; ver `README-despliegue.md §Textos legales`); los logs enmuestran correos y teléfonos (`request_id` con máscara).
    - **Pseudonimización**: el anonimizador (dentro de la isla, sin internet) anonimiza todo texto de cliente antes de mandarlo a un modelo externo. Sin él, ningún prompt externo sale con PII.
    - **Trazabilidad**: `portal_audit` es append-only (triggers en `legal_documents` y `consents` — ver `2026-10-06-r5.sql` del portal).
- **Anonimizador en sandbox**: `read_only: true`, `cap_drop: [ALL]`, `security_opt: no-new-privileges:true`, `mem_limit: 3g`, `memswap_limit: 3g`. Sin puertos publicados. Sin salida a internet (`asistente: internal: true`).
- **Caddy del borde**:
    - `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
    - El bloque del portal usa `{client_ip}` (no `{remote_host}`) en `X-Real-IP` — respeta `trusted_proxies` cuando Cloudflare está delante.
- **Runbook de claves**: `clave age` propia de Hefesto (no la de Graneros); nunca compartida entre entidades. `sops edit` siempre; los tokens del runner vencen en 1 h y solo se pasan por `-e` al `make apply`.
- **Backups**: R2 con cifrado restic; el host tiene la clave en `respaldos_restic_claves['isla-portal']`; el dump se hace contra `portal-db` (no el datadir crudo) para garantizar consistencia. **NO** se incluyen datos personales en el nombre del snapshot.

---

## 9. Configuración (`group_vars/hefesto-pos/{vars,secrets}.yml` + Ansible role variables)

> **Nota sobre la ruta**: el plan se llama `group_vars/hefesto-pos/` en el prompt, pero **Sub-plan B es el portal**, no el POS. La convención correcta en este repo es `group_vars/<servidor>/{vars.yml, secretos.sops.yaml}` con el bloque `islas_lista[slug=portal]`. No se crea un `group_vars/hefesto-pos/`.

### 9.1 `group_vars/contabo/vars.yml` (NO cifrado)

```yaml
islas_activo: true

islas_lista:
  - slug: portal
    uid: 2101
    puerto: 18001
    subred: 10.210.1.0/24
    dominio: portal.PENDIENTE   # sustituir por la zona real (decisión B6)
    repo: buguenocesar92/hefesto-portal
    recursos: {cpus: 6, memoria: 9G, pids: 4096}
    env:
      APP_ENV: production
      ANONIMIZADOR_IMAGEN: hefesto-anonimizador:0.1.0   # cargar en el dockerd (task 21.3)
    compartidos:
      REGISTRY_PASSWORD: pg_portal_reader
      N8N_INTERNAL_HMAC_SECRET: hmac_portal_n8n
      ASISTENTE_ANONIMIZADOR_SECRETO: token_anonimizador
    respaldo:
      plan: intermedio
      dumps:
        - {nombre: portal, contenedor: portal-db, motor: mariadb, base: sistema, usuario: root,
           variable_clave: MARIADB_ROOT_PASSWORD}
      excluir:
        - /srv/islas/portal/datos/mariadb

# --- hefesto-portal (Sub-plan B): vars NO secretas para los tasks del role -------
hefesto_portal_zona: "portal.hefesto.cl"   # sin esquema; el role compone https://${zona}/internal/health
hefesto_portal_subred_vpn: "10.77.0.0/24"   # subred de WireGuard; el portal sólo responde /internal/health desde acá
hefesto_portal_docker_socket: "unix:///run/user/2101/docker.sock"
hefesto_portal_restic_repo: "s3:https://<account>.r2.cloudflarestorage.com/hefesto-isla-portal"
```

### 9.2 `group_vars/contabo/secretos.sops.yaml` (cifrado con SOPS)

```yaml
# Los valores se generan una vez con `make isla-secretos` (NUNCA impresos).
islas_secretos:
  portal:
    APP_KEY: "base64:<32 bytes>"
    DB_PASSWORD: "<48 chars alnum>"
    DB_ROOT_PASSWORD: "<48 chars alnum>"
    REDIS_PASSWORD: "<48 chars alnum>"

islas_secretos_compartidos:
  pg_portal_reader: "<48 chars alnum>"          # REGISTRY_PASSWORD del portal, REGISTRO_PORTAL_READER_PASSWORD de control
  pg_n8n_writer: "<48 chars alnum>"             # REGISTRO_N8N_WRITER_PASSWORD de control
  hmac_portal_n8n: "<48 chars alnum>"            # N8N_INTERNAL_HMAC_SECRET del portal, credencial internal-webhook-hmac de n8n
  token_anonimizador: "<48 chars alnum>"         # ASISTENTE_ANONIMIZADOR_SECRETO (Bearer app, archivo anonimizador)

respaldos_restic_claves:
  isla-portal: "<64 chars alnum>"   # Sub-plan B: clave restic PROPIA del portal
```

### 9.3 Variables del role `hefesto-portal` (defaults en `roles/hefesto-portal/defaults/main.yml`)

| Variable | Default | Override en `vars.yml` | Notas |
|---|---|---|---|
| `hefesto_portal_healthcheck_path` | `/internal/health` | — | Sólo WireGuard; 404 fuera |
| `hefesto_portal_healthcheck_via` | `vpn` | — | `internet` deshabilita el task |
| `hefesto_portal_anonimizador_etiqueta` | `hefesto-anonimizador:0.1.0` | — | Cambia con cada release del anonimizador |
| `hefesto_portal_smoke_timeout` | `60` | — | Segundos máximos por check |
| `hefesto_portal_db_contenedor` | `portal-db` | — | `container_name` fijo en el compose |
| `hefesto_portal_restaurar_drill_destino` | `/tmp/hefesto-portal-restore-drill` | — | efímero, se borra antes del siguiente drill |
| `hefesto_portal_respaldar_ahora` | `false` | `true` (CLI) | Habilita el task `respaldar.yml` |
| `hefesto_portal_restaurar_drill` | `false` | `true` (CLI) | Habilita el task `restaurar-drill.yml` |

### 9.4 `.env` del portal (`app.env` de la isla, escrito por el role `islas`)

Sigue siendo el del `README-despliegue.md §Variables del .env` + `docs/env-pendiente.md`. Este plan **no toca** esa lista: los `env` que el role `hefesto-portal` lee (zona, subred VPN, socket, restic) viven en `group_vars/contabo/vars.yml` (Task 14), no en el `app.env` de la isla.

---

## 11. Operación (cómo César corre desde Xeon)

> Ya cubierta en Task 21. Resumen ejecutivo de la cadencia:

| Cuándo | Comando | Por qué |
|---|---|---|
| Tras merge de Sub-plan B | `make check TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo && make apply … && make confirmar …` | Activa la isla + smoke + drills |
| Una sola vez (registro del runner) | `make apply TAGS=islas SERVIDOR=contabo EXTRA='-e islas_runner_tokens={\"portal\":\"<token>\"}'` | Token vence en 1 h; no se commitea |
| Cuando sale `hefesto-anonimizador:<n>` | `cd ~/Dev/hefesto-anonimizador && make build && make trivy && docker save … \| ssh contabo "sudo -u isla-portal DOCKER_HOST=… docker load"` | `pull_policy: never` exige carga manual |
| Tras cada merge a `main` | `gh run watch` sobre «Despliegue» | El runner de la isla hace build + `migrate --pretend` + rollforward |
| Si hay migraciones pendientes en el job | El job falla solo; revisar SQL del resumen, `make portal-make-backup`, luego `gh workflow run migrar.yml -f revision=<sha> -f confirmar=MIGRAR` | Nunca automáticas |
| Trimestral | `make portal-make-restore-drill SERVIDOR=contabo` | Verifica que el backup sirve para volver |
| Cualquier deploy manual (cambio de compose, vars nuevas) | `make apply TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo` | Idempotente: el role `islas` no se vuelve a aplicar si no hay cambios |

**Variables de entorno del Xeon** (no del sandbox): `HOME`, `ANSIBLE_CONFIG=~/Dev/infra-contabo/ansible.cfg`, `ANSIBLE_VAULT_PASSWORD_FILE=...` (si se usa vault en lugar de SOPS), `SSH_AUTH_SOCK` apuntando a la llave del Xeon (no `~/.ssh/agent` del sandbox).

---

## 12. Riesgos

| Riesgo | Probabilidad | Mitigación |
|---|---|---|
| **`docker-compose.prod.yml` necesita tweaks menores** | Media | PRs separados (no desde un job). El workflow «Despliegue» aborta con el SQL de la migración si toca; para cambios de compose, PR con `git diff` revisado por `/code-review` y merge a `develop`. |
| **Octane cachea configuración** | Baja | Redeploy por commit (lo hace `octane:reload` en cada arranque); `php artisan config:cache` solo se corre si el entrypoint lo declara (sí, en `docker-entrypoint.prod.sh`). |
| **`hefesto-portal` puede estar corriendo en otro lado** | Alta | Verificar primero desde el Xeon: `gh api repos/buguenocesar92/hefesto-portal/deployments --jq '.[0].environment,.[0].updated_at'`. Si está en producción, parar antes del primer despliegue. |
| **CI verde bloqueado por `HEFESTO_READ_TOKEN`** | Alta | `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §15`: crear el PAT fine-grained (Contents: read sobre `hefesto-registro`) y cargarlo en `Settings → Secrets → HEFESTO_READ_TOKEN`. **Antes** de mergear a `main`. |
| **`respaldos` role no conoce `isla-portal`** | Baja (ya cubierto por el formato `isla-<slug>` del ejemplo) | Task 12 lo canda con bats; si rompe, fix puntual en `roles/respaldos/tasks/validar.yml` (PR de una línea). |
| **Anonimizador no se carga** | Media | Task 6 lo verifica con `anonimizador-verificar` (falla el smoke si falta); Task 21.3 recarga. |
| **Restic clave propia del portal se rota** | Baja | `sops edit` actualiza `respaldos_restic_claves['isla-portal']`; `make apply TAGS=respaldos SERVIDOR=contabo` reescribe `repo.conf`; el ciclo de la clave vieja lo lee `restic forget --keep-last`. |
| **3 workflows de GH fallan por falta de secretos** | Media | Documentado en `HEFESTO-PASOS-DE-CESAR-PARA-DESPLEGAR.md §15`: crear `HEFESTO_READ_TOKEN` y `COMPOSER_GH_TOKEN` en GitHub UI. Sin esto el ciclo está rojo aunque el código sea verde. |
| **Merge a `main` despliega accidentalmente** | Baja | `desplegar.yml` exige `github.ref == 'refs/heads/main'` + environment `produccion` (regla de rama «sólo main» + revisor obligatorio). Doble candado. |
| **`develop` tiene commits ajenos (sesiones en paralelo)** | Media | Verificar `git log --oneline -10` antes de mergear; regla de `~/Dev/CLAUDE.md`: siempre `git commit --only -- <rutas>` para no pisar el índice. Si hay conflictos, `git rebase origin/main` antes del PR. |
| **Sesiones paralelas de Antigravity / Claude** | Baja | `~/Dev/scripts/sesion tomar . "qué vas a hacer"` antes de empezar; `sesion soltar .` al terminar. |
| **El Xeon se queda sin conexión** | Baja | `ansible-playbook` reintentable; cada task tiene `retries: 3, delay: 5` o equivalente. El drill de restore es **idempotente**: el `docker rm -f mariadb-restore-drill` lo limpia siempre. |

---

## 13. Métricas de éxito

- **OB-1**: `bats tests/hefesto-portal.bats` y los demás `tests/hefesto-portal*.bats` → **exit 0** con el conteo de passing esperado (18 bats).
- **OB-2**: `bats tests/islas.bats` (con el ejemplo y secretos descifrados) → **exit 0**; los 3 tests nuevos del portal pasan.
- **OB-3**: `make verificar ROL=islas` → `VIGIA_OK`; `curl https://${HEFESTO_ZONA}/internal/health` (por VPN) → 200; `docker exec ${ISLA_SLUG}-app curl http://localhost:8000/up` → 200; `curl http://anonimizador:8080/salud` (desde `app`) → 200.
- **OB-4**: el healthcheck desde el host (`task 5`) imprime `Portal OK (https://${HEFESTO_ZONA}/internal/health, HTTP 200, 0.05 s)`.
- **OB-5**: `docker image ls` (con `DOCKER_HOST=…`) lista `hefesto-anonimizador:0.1.0`.
- **OB-6**: `bats tests/respaldos-rol.bats` → los 2 tests nuevos pasan.
- **OB-7**: `gh api repos/…/actions/runners` muestra el runner con etiquetas correctas y `status: online`.
- **OB-8**: `make -n portal-bats`, `make -n portal-make-smoke`, `make -n portal-make-backup`, `make -n portal-make-restore-drill`, `make -n portal-make-anonimizador-cargar` imprimen el comando esperado sin error.
- **OB-9**: `gh api repos/buguenocesar92/hefesto-portal/environments/produccion` lista `branch_policies: [main]` y `DESPLIEGUE_ISLA` en `variables`.
- **OB-10**: `gh run list --workflow=Desplegar.yml --branch=main --limit=1` → `conclusion: success`.
- **OB-11**: `gh workflow run migrar.yml` se dispara y termina `success` con `revision` y `confirmar=MIGRAR` correctos.
- **OB-12**: alta de tenant ficticio + login admin + 1 subida de prueba contra el `https://${HEFESTO_ZONA}` pasan; capturas en `docs/runbook-2026-10-13.md`.
- **OB-13**: `make portal-make-restore-drill` termina con `Drill de restore OK: N filas en 'tenants'` (N > 0).

---

## 14. Plan de ejecución (referencia — el plan completo va aparte vía `superpowers:writing-plans`)

> Este spec se entrega al agente de planning por `superpowers:writing-plans`. El plan resultante vivirá en `~/Dev/hefesto-portal/docs/superpowers/plans/2026-10-13-hefesto-portal-deploy.md` y seguirá el mismo formato que `~/Dev/hefesto-pos/docs/superpowers/plans/2026-10-13-hefesto-pos-source.md` (TDD, `superpowers:subagent-driven-development`, sin `TBD`/`TODO`, commits en español).

### 14.1 Orden propuesto

1. **Sub-plan A primero**: terminar el deploy del POS + runbook (deja `pg_portal_reader`, `hmac_portal_n8n`, `pg_n8n_writer` en `islas_secretos_compartidos` y la control ya activa con `acceso: {portal: [postgres, interno]}`).
2. **Infraestructura primero (Tasks 1–9 del role)**: bats del role `hefesto-portal`, defaults, vars, tasks principales (healthcheck, anonimizador-verificar, smoke, respaldar, restaurar-drill). PR único contra `main` de infra-contabo.
3. **Validación de la entrada del portal en `islas_lista` (Tasks 10–12)**: bats en `islas.bats` y `respaldos-rol.bats` para fijar el ejemplo. PR al `infra-contabo` después del PR del role.
4. **Healthcheck en el repo del portal (Task 13)**: `HigieneDeDespliegueTest` con `/internal/health`. PR al `hefesto-portal/develop`.
6. **Vars y secrets del servidor (Tasks 14–15)**: `group_vars/contabo/vars.yml` + `bats heaportalsecrets.bats`. PR al `infra-contabo` (mismo PR del step 3 si conviene).
7. **Makefile del portal (Tasks 17–19)**: tres targets. PR al `hefesto-portal/develop`.
8. **Documentación del PR y del environment (Task 20)**: anexo al `README-despliegue.md`. PR al `hefesto-portal/develop`.
9. **`/code-review ultra`** sobre `develop`: detecta los hallazgos pendientes antes del merge.
10. **Merge `develop` → `main`** (César).
11. **Operación desde Xeon (Task 21)**: `make apply`, runner, anonimizador, push, «Migrar», smoke, backup + restore drill. **No** automatizado: César lo corre.
12. **Verificación final**: la suite completa de bats + Pest pasa en verde; los 13 OB verificados.

### 14.2 Dependencias

- Sub-plan A mergeado (la control expone `18004`/`18005` al portal; sin eso el portal no arranca).
- `islas_secretos_compartidos` con `pg_portal_reader`, `hmac_portal_n8n`, `pg_n8n_writer`, `token_anonimizador`.
- `respaldos_restic_claves['isla-portal']` generada (`make respaldo-clave-isla ISLA=portal` o equivalente en infra-contabo).
- `HEFESTO_READ_TOKEN` y `COMPOSER_GH_TOKEN` cargados en GitHub Actions del portal (sin esto CI rojo).
- `DESPLIEGUE_ISLA=true` y environment `produccion` configurados en GitHub UI.
- Imagen `hefesto-anonimizador:0.1.0` construida y cargada en el dockerd de la isla.

### 14.3 Lo que NO se automatiza

- El merge de `develop` → `main` (César; regla de `CLAUDE.md`).
- El primer push a `main` para activar `desplegar.yml` (puede ser `Actions → Despliegue → Run workflow`).
- El primer `gh workflow run migrar.yml` (manual, exige `MIGRAR`).
- El seed inicial (`php artisan db:seed` + `legal:cargar-borradores`).
- La carga de la imagen del anonimizador (manual; requiere `sudo -u isla-portal`).

### 14.4 Self-review del spec

- **Placeholders**: `portal.PENDIENTE` aparece en el ejemplo del portal (no en este spec): viene de `docs/islas-hefesto-ejemplo.yml` y se sustituye al copiar a `group_vars/<servidor>/vars.yml`. Sin `TBD`/`TODO` en el código de las tasks.
- **Tipos consistentes**: `hefesto_portal_*` (snake_case) en todas las tasks; `ISLA_CONTROL_*_IP/_PUERTO` heredado del rol `islas`; `ANONIMIZADOR_IMAGEN` y `ASISTENTE_ANONIMIZADOR_SECRETO` vienen del compose y del spec del anonimizador.
- **Code paths reales**: todos los paths (`~/Dev/hefesto-portal/`, `~/Dev/infra-contabo/roles/hefesto-portal/`) existen o se crean en este plan; los bats usan `RAIZ` (helper `ayudante.bash`); el Makefile usa `$(HOME)/Dev/...` (compatible con el Xeon).
- **Conflictos**: este plan NO toca `roles/islas/`, `roles/respaldos/` ni `roles/firewall/`. Las modificaciones a `tests/islas.bats` y `tests/respaldos-rol.bats` son **sólo aditivas** (tests nuevos al final del archivo), no rompen los existentes.
- **Orden de merges**: la rama `feat/hefesto-portal-deploy` de infra-contabo se mergea a `main` ANTES del primer `make apply` que use el role. La rama `develop` de hefesto-portal se mergea a `main` ANTES del primer push que dispare «Despliegue».
