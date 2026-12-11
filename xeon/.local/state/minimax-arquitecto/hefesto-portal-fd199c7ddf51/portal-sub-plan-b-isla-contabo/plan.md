## Diagnóstico

- La rama activa es `feature/sitio-studio`. El árbol no está limpio: `.env.example` tiene cambios locales y existen tres archivos no versionados. Dos pertenecen a este sub-plan y el tercero es un plan de pagos ajeno. Ninguno debe perderse durante el cherry-pick.
- El manifiesto exige `filament/filament ^5.10.1`, Laravel `^13.0`, Octane `^2.15`, Shield `~4.2.0` y Pest `^4.7` ([composer.json](/home/cesar/Dev/hefesto-portal/composer.json:14)). El lock actual contiene Filament `v5.7.6`, Livewire `v4.4.2`, Laravel `v13.30.1` y Octane `v2.19.1`; por tanto `composer.json` y `composer.lock` están efectivamente desalineados.
- El commit `32c2d17` no modifica solamente `composer.lock`: también cambia `.ai/rules/sitio-publico.md`, `CHANGELOG.md`, `boost.json`, `config/features.php` y `routes/web.php`. No debe aplicarse parcialmente porque su propósito es restaurar conjuntamente cambios perdidos durante el rebase.
- El repositorio ya contiene la mayor parte del despliegue:
  - Compose autónomo de producción, sin migraciones automáticas ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:1)).
  - Único puerto público en `app` ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:101)).
  - MariaDB con nombre fijo `${ISLA_SLUG}-db` ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:204)).
  - Redis autenticado ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:227)).
  - Anonimizador con `pull_policy: never` ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:146)).
  - Octane/FrankenPHP con reciclado cada 500 requests ([docker/docker-entrypoint.prod.sh](/home/cesar/Dev/hefesto-portal/docker/docker-entrypoint.prod.sh:90)).
  - Workflows manuales y protegidos de despliegue/migración ([desplegar.yml](/home/cesar/Dev/hefesto-portal/.github/workflows/desplegar.yml:36), [migrar.yml](/home/cesar/Dev/hefesto-portal/.github/workflows/migrar.yml:33)).
- `/internal/health` ya existe, está protegido con `SoloPorWireGuard` y rate limiting ([bootstrap/app.php](/home/cesar/Dev/hefesto-portal/bootstrap/app.php:45)). Devuelve 200 o 503 según las dependencias ([SaludController.php](/home/cesar/Dev/hefesto-portal/app/Http/Controllers/Internal/SaludController.php:16)) y comprueba MariaDB, Redis, registro, n8n, R2 y cola ([Salud.php](/home/cesar/Dev/hefesto-portal/app/Support/Observabilidad/Salud.php:37)).
- El plan existente no está listo para ejecución literal por MiniMax:
  - Declara Pest 3, pero el repositorio exige Pest 4 ([composer.json](/home/cesar/Dev/hefesto-portal/composer.json:45)).
  - Fija 5 CPU/7 GiB, mientras el propio Compose exige al menos 6 CPU/9 GiB ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:27)).
  - La Tarea 5 usa `failed_when: false`; un healthcheck agotado no hace fallar el play.
  - La Tarea 6 inspecciona la imagen con `failed_when: false`; la imagen ausente tampoco detiene el play.
  - La Tarea 7 recoge cuatro códigos de salida, pero nunca afirma que sean cero.
  - La Tarea 7 busca un contenedor llamado literalmente `app`, aunque Compose fija el proyecto como `portal`; debe usarse `docker compose exec -T app` o el nombre real resuelto.
  - La Tarea 7 intenta obtener `DB_ROOT_PASSWORD` mediante `lookup('env', ...)`, es decir, del proceso de Ansible, no del `app.env` administrado por la isla.
  - La Tarea 9 no garantiza cleanup si falla el restore; una tarea posterior no equivale a `always`.
  - La Tarea 13 se titula “503 con dependencias caídas” pero su test espera 200 y usa la clave inexistente `hefesto.allowed_cidrs`; el middleware real lee `admin.allowed_cidrs` ([SoloPorWireGuard.php](/home/cesar/Dev/hefesto-portal/app/Http/Middleware/SoloPorWireGuard.php:24), [admin.php](/home/cesar/Dev/hefesto-portal/config/admin.php:22)).
  - La Tarea 14 introduce `<account>`, contrario a la regla “sin placeholders”, y mezcla configuración no secreta con un endpoint operativo que debe proceder de la configuración existente de respaldos.
  - La Tarea 17 promete cinco targets, pero nunca define `portal-make-anonimizador-cargar`.
  - La Tarea 20 propone `yaml_parse_file()`, aunque `ext-yaml` no está declarado en Composer. Los tests existentes usan `Symfony\Component\Yaml\Yaml`.
  - El runbook pasa un token mediante argumento de proceso y propone editar un archivo no cifrado con SOPS. Ambas instrucciones deben eliminarse.
  - El plan dice que el entrypoint ejecuta `octane:reload`, pero no lo hace; reconstruye cachés y arranca un proceso nuevo ([docker-entrypoint.prod.sh](/home/cesar/Dev/hefesto-portal/docker/docker-entrypoint.prod.sh:85)).
- `docs/v0-pendiente-revision.md` es una revisión de pantallas, no una crítica de este despliegue. No contiene observaciones aplicables al Sub-plan B.
- Los documentos que se sellarán son:
  - [diseño](/home/cesar/Dev/hefesto-portal/docs/superpowers/specs/2026-10-13-portal-isla-design.md:1)
  - [plan](/home/cesar/Dev/hefesto-portal/docs/superpowers/plans/2026-10-13-portal-isla-contabo.md:1)
- No se puede validar el código real de `~/Dev/infra-contabo` dentro del alcance de lectura concedido. Antes de implementar las tareas que lo modifican, MiniMax debe comprobar cada ruta y convención allí; si difieren, debe detenerse y avisar, no improvisar.

## Tarea 0: reparar el lock antes del Sub-plan B

**Bloqueo obligatorio:** no ejecutar nada hasta que César confirme explícitamente: `Sí, cherry-pick 32c2d17`.

**Archivos que modificará el commit**

- `.ai/rules/sitio-publico.md`
- `CHANGELOG.md`
- `boost.json`
- `composer.lock`
- `config/features.php`
- `routes/web.php`

No tocar ni incluir `.env.example` ni los tres archivos no versionados.

**Procedimiento exacto**

```bash
git branch --show-current
git status --short
git show --stat --oneline 32c2d17
git cherry-pick 32c2d17
```

Si hay conflicto, detenerse y avisar a César. No resolver automáticamente.

**Test TDD completo**

Esta tarea repara un artefacto de dependencias; el “rojo” reproducible es:

```bash
composer validate
```

Salida previa esperada: error de lock desactualizado o incompatibilidad entre `composer.json` y `composer.lock`.

Después del cherry-pick:

```bash
composer validate
vendor/bin/pint --test
vendor/bin/phpstan analyse --no-progress --level=8
composer audit --no-dev
```

Salidas esperadas:

- `composer validate`: manifiesto y lock válidos; exit 0.
- Pint: `PASS` o equivalente; exit 0.
- PHPStan: `[OK] No errors`; exit 0, sin baseline.
- Audit: ninguna vulnerabilidad en dependencias de producción; exit 0.

Verificación adicional exacta:

```bash
composer show filament/filament livewire/livewire laravel/framework laravel/octane
git status --short
git show --stat --oneline HEAD
```

Debe verse Filament `v5.10.1`; el cherry-pick debe ser el único commit nuevo y los cambios previos del usuario deben continuar presentes.

**Commit**

`git cherry-pick` ya crea el commit local. No crear un segundo commit vacío ni reescribir autoría.

**Criterios de aceptación**

- Los cuatro gates terminan con exit 0.
- `composer.lock` queda alineado con `composer.json`.
- `.env.example` y los tres untracked permanecen intactos.
- No hay push ni merge.
- Se notifica a César con SHA, gates ejecutados y resultado.
- Se detiene el trabajo. No iniciar la Tarea 1 sin una nueva confirmación explícita.

## Tarea 1: eliminar las ramas temporales tras autorización

Ejecutar solamente después de:

1. Tarea 0 verde.
2. Notificación a César.
3. Confirmación explícita para continuar y borrar las ramas.

**Archivos**

Ninguno.

**Cambio exacto**

```bash
git branch --contains 32c2d17
git branch -D reconstruccion/sitio-studio-2026-10-15
git branch -D reparacion/sitio-studio-rebase-2026-10-15
```

No borrar ramas remotas.

**Test completo**

```bash
test -z "$(git branch --list reconstruccion/sitio-studio-2026-10-15)"
test -z "$(git branch --list reparacion/sitio-studio-rebase-2026-10-15)"
git branch --show-current
```

Salida esperada: los dos `test` sin salida y exit 0; rama activa `feature/sitio-studio`.

**Criterios de aceptación**

- Solo desaparecen las dos ramas locales nombradas.
- `32c2d17` sigue alcanzable desde la rama activa.
- No hay push, merge ni modificación de archivos.

## Tarea 2: corregir y sellar el contrato de recursos

**Archivos**

- Modificar `docs/superpowers/specs/2026-10-13-portal-isla-design.md`.
- Modificar `docs/superpowers/plans/2026-10-13-portal-isla-contabo.md`.
- En `infra-contabo`, modificar únicamente la entrada `slug: portal` de `docs/islas-hefesto-ejemplo.yml` si todavía declara 5 CPU/7 GiB.

**Cambio exacto**

El contrato debe ser:

```yaml
slug: portal
uid: 2101
puerto: 18001
subred: 10.210.1.0/24
recursos:
  cpus: 6
  memoria: 9G
  pids: 4096
```

Sustituir todas las expectativas `>= 5 CPU` y `7G` por `>= 6 CPU` y `9G`.

**Test completo**

```bash
@test "ejemplo de Hefesto: los recursos del portal cubren la suma del compose" {
  portal="$(yq -o=json '.islas_lista[] | select(.slug == "portal")' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")"

  [ "$(jq -r '.uid' <<<"$portal")" -eq 2101 ]
  [ "$(jq -r '.puerto' <<<"$portal")" -eq 18001 ]
  [ "$(jq -r '.subred' <<<"$portal")" = "10.210.1.0/24" ]
  [ "$(jq -r '.recursos.cpus' <<<"$portal")" -ge 6 ]
  [ "$(jq -r '.recursos.memoria' <<<"$portal")" = "9G" ]
  [ "$(jq -r '.recursos.pids' <<<"$portal")" -eq 4096 ]
}
```

**Verificación**

```bash
cd ~/Dev/infra-contabo
bats tests/islas.bats
```

Esperado: todos los tests verdes, exit 0.

**Criterios de aceptación**

- El ejemplo no queda por debajo de los límites documentados por el Compose.
- Slug, UID, puerto y subred coinciden exactamente con el objetivo.
- Commit local en español; sin push.

## Tarea 3: crear el role y sus contratos estáticos

Corresponde a las Tasks 1–4 del plan existente.

**Archivos**

- Crear `roles/hefesto-portal/meta/main.yml`.
- Crear `roles/hefesto-portal/defaults/main.yml`.
- Crear `roles/hefesto-portal/vars/main.yml`.
- Crear `roles/hefesto-portal/tasks/main.yml`.
- Crear o modificar `tests/hefesto-portal.bats`.

**Contratos**

- `role_name: hefesto_portal`.
- `hefesto_portal_healthcheck_path: "/internal/health"`.
- `hefesto_portal_healthcheck_via: "vpn"`.
- `hefesto_portal_smoke_timeout: 60`.
- `hefesto_portal_db_contenedor: "portal-db"`.
- El socket debe derivarse del UID configurado o validarse contra `2101`; no duplicar valores divergentes.
- `tasks/main.yml` solo incluye archivos del role.
- Los includes de backup y restore llevan sus condiciones en `tasks/main.yml`.
- El role no crea usuarios, firewall, servicios systemd ni recursos de la isla.

**Test completo**

```bash
#!/usr/bin/env bats

bats_require_minimum_version 1.5.0
load ayudante

@test "rol: declara metadata, defaults y socket de la isla portal" {
  R="$RAIZ/roles/hefesto-portal"

  [ -f "$R/meta/main.yml" ]
  [ -f "$R/defaults/main.yml" ]
  [ -f "$R/vars/main.yml" ]
  [ -f "$R/tasks/main.yml" ]

  grep -qxE '  role_name: hefesto_portal' "$R/meta/main.yml"
  grep -qxE '  license: MIT' "$R/meta/main.yml"
  grep -qx 'hefesto_portal_healthcheck_path: "/internal/health"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_healthcheck_via: "vpn"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_smoke_timeout: 60' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_db_contenedor: "portal-db"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_usuario_isla: "isla-portal"' "$R/vars/main.yml"
  grep -qx 'hefesto_portal_docker_socket: "unix:///run/user/2101/docker.sock"' "$R/vars/main.yml"
}

@test "tasks/main: incluye solo operaciones del role" {
  R="$RAIZ/roles/hefesto-portal/tasks/main.yml"

  grep -q 'include_tasks: healthcheck.yml' "$R"
  grep -q 'include_tasks: anonimizador-verificar.yml' "$R"
  grep -q 'include_tasks: smoke.yml' "$R"
  grep -q 'include_tasks: respaldar.yml' "$R"
  grep -q 'include_tasks: restaurar-drill.yml' "$R"

  run grep -E '/etc|/var|ufw|systemd_service|ansible\.builtin\.user' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
cd ~/Dev/infra-contabo
bats tests/hefesto-portal.bats
ansible-lint roles/hefesto-portal/
```

Esperado: 2 tests verdes y `ansible-lint` sin errores.

**Criterios de aceptación**

- No se modifica `roles/islas`.
- No hay operación de host fuera de lo declarado.
- Commit local en español; sin push.

## Tarea 4: implementar un healthcheck que falle de verdad

Corrige la Task 5 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/healthcheck.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato crítico**

Usar `ansible.builtin.uri`, `validate_certs: true`, 3 reintentos y `no_log: true`. No usar `failed_when: false`. Si se necesita un mensaje propio, ejecutar un `assert` posterior:

```yaml
- ansible.builtin.assert:
    that:
      - healthcheck.status == 200
    fail_msg: "Portal caído: /internal/health no respondió HTTP 200."
```

No imprimir body, host interno, excepción ni datos de respuesta.

**Test completo**

```bash
@test "healthcheck: valida TLS, reintenta y hace fallar el play si no obtiene 200" {
  R="$RAIZ/roles/hefesto-portal/tasks/healthcheck.yml"

  [ -f "$R" ]
  grep -qF 'url: "https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}"' "$R"
  grep -qF 'validate_certs: true' "$R"
  grep -qF 'status_code: 200' "$R"
  grep -qF 'retries: 3' "$R"
  grep -qF 'delay: 5' "$R"
  grep -qF 'until: healthcheck.status == 200' "$R"
  grep -qF 'no_log: true' "$R"
  grep -qF 'healthcheck.status == 200' "$R"

  run grep -qF 'failed_when: false' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'healthcheck'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Tres fallos consecutivos producen `failed=1`.
- La respuesta no aparece en logs.
- Commit local en español; sin push.

## Tarea 5: bloquear si falta la imagen del anonimizador

Corrige la Task 6 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/anonimizador-verificar.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato crítico**

Ejecutar mediante `command.argv`:

```yaml
argv:
  - docker
  - --host
  - "{{ hefesto_portal_docker_socket }}"
  - image
  - inspect
  - "{{ hefesto_portal_anonimizador_etiqueta }}"
```

`changed_when: false`, `no_log: true`; no `failed_when: false`. El mensaje seguro puede darse con `block/rescue`, sin imprimir stderr.

**Test completo**

```bash
@test "anonimizador: la imagen ausente detiene el role sin imprimir inspect" {
  R="$RAIZ/roles/hefesto-portal/tasks/anonimizador-verificar.yml"

  [ -f "$R" ]
  grep -qF -- '--host' "$R"
  grep -qF '"{{ hefesto_portal_docker_socket }}"' "$R"
  grep -qF 'image' "$R"
  grep -qF 'inspect' "$R"
  grep -qF '"{{ hefesto_portal_anonimizador_etiqueta }}"' "$R"
  grep -qF 'no_log: true' "$R"
  grep -qF 'portal-make-anonimizador-cargar' "$R"

  run grep -qF 'failed_when: false' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'anonimizador'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Imagen ausente detiene el apply antes de Compose.
- No se consulta ningún registro remoto.
- Commit local en español; sin push.

## Tarea 6: smoke sin secretos en argumentos

Corrige la Task 7 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/smoke.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato**

Cuatro checks:

1. Portada HTTPS devuelve 200.
2. Health interno devuelve 200.
3. `docker compose ... exec -T db healthcheck.sh --connect --innodb_initialized`.
4. `docker compose ... exec -T app php artisan db:show --no-interaction`.

No usar `mysql -p...`, `lookup('env', 'DB_ROOT_PASSWORD')`, `tinker` ni un nombre literal de contenedor. Todos los códigos deben verificarse con `assert`.

**Test completo**

```bash
@test "smoke: ejecuta cuatro checks y afirma que todos terminaron correctamente" {
  R="$RAIZ/roles/hefesto-portal/tasks/smoke.yml"

  [ -f "$R" ]
  grep -qF 'https://{{ hefesto_portal_zona }}/' "$R"
  grep -qF 'https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}' "$R"
  grep -qF 'exec' "$R"
  grep -qF 'healthcheck.sh' "$R"
  grep -qF 'db:show' "$R"
  grep -qF 'smoke_portada.rc == 0' "$R"
  grep -qF 'smoke_health.rc == 0' "$R"
  grep -qF 'smoke_db.rc == 0' "$R"
  grep -qF 'smoke_artisan.rc == 0' "$R"

  run grep -E 'DB_ROOT_PASSWORD|mysql.*-p|artisan.*tinker|docker exec app' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'smoke'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Cualquier check fallido detiene el play.
- Ningún secreto aparece en argumentos o logs.
- No se crean tenants ni otros datos.
- Commit local en español; sin push.

## Tarea 7: delegar el backup existente

Corresponde a la Task 8 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/respaldar.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato**

Delegar exclusivamente en el target real de `infra-contabo`:

```yaml
argv:
  - make
  - respaldo-ahora
  - REPO=isla-portal
  - SERVIDOR=contabo
```

Antes de codificar, comprobar con lectura que esos parámetros existen. Si difieren, detenerse.

**Test completo**

```bash
@test "backup: delega en el target respaldado por infra-contabo" {
  R="$RAIZ/roles/hefesto-portal/tasks/respaldar.yml"

  [ -f "$R" ]
  grep -qF 'respaldo-ahora' "$R"
  grep -qF 'REPO=isla-portal' "$R"
  grep -qF 'SERVIDOR=contabo' "$R"
  grep -qF 'changed_when: true' "$R"

  run grep -E '\brestic\b|\bmysqldump\b|\bmariadb-dump\b' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'backup'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- El role no duplica la lógica de respaldos.
- El task solo corre cuando `hefesto_portal_respaldar_ahora=true`.
- Commit local en español; sin push.

## Tarea 8: restore drill con cleanup garantizado

Corrige la Task 9 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/restaurar-drill.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato crítico**

Usar un bloque Ansible:

```yaml
- block:
    # restore, crear contenedor, importar, comprobar
  always:
    - name: Eliminar MariaDB efímera
      ansible.builtin.command:
        argv: [docker, rm, --force, mariadb-restore-drill]
      failed_when: false
      changed_when: false
```

No cargar el dump completo con `lookup('file', ...)`. Usar una tubería local controlada o `docker cp` seguido de import dentro del contenedor. El password del drill es efímero y no debe registrarse.

**Test completo**

```bash
@test "restore drill: restaura en MariaDB efímera y siempre la elimina" {
  R="$RAIZ/roles/hefesto-portal/tasks/restaurar-drill.yml"

  [ -f "$R" ]
  grep -qF 'restore' "$R"
  grep -qF 'mariadb:11' "$R"
  grep -qF 'mariadb-restore-drill' "$R"
  grep -qF 'SELECT COUNT(*) FROM tenants' "$R"
  grep -qE '^  always:$|^    always:$' "$R"
  grep -qF 'docker' "$R"
  grep -qF 'rm' "$R"
  grep -qF -- '--force' "$R"
  grep -qF 'no_log: true' "$R"

  run grep -qF "lookup('file'" "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'restore drill'
ansible-lint roles/hefesto-portal/
```

Esperado: test verde y lint sin errores.

**Criterios de aceptación**

- Nunca toca `portal-db`.
- El contenedor efímero se elimina tanto en éxito como en fallo.
- El conteo debe ser mayor que cero.
- Commit local en español; sin push.

## Tarea 9: validar la entrada de la isla y el acceso a control

Agrupa las Tasks 10, 11 y 16 originales.

**Archivos**

- Modificar `tests/islas.bats`.
- Modificar `docs/islas-hefesto-ejemplo.yml` solo si el test revela drift.

**Test completo**

```bash
@test "portal: contrato completo de isla, compartidos, acceso y dump" {
  portal="$(yq -o=json '.islas_lista[] | select(.slug == "portal")' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")"
  control="$(yq -o=json '.islas_lista[] | select(.slug == "control")' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")"

  [ "$(jq -r '.slug' <<<"$portal")" = "portal" ]
  [ "$(jq -r '.uid' <<<"$portal")" -eq 2101 ]
  [ "$(jq -r '.puerto' <<<"$portal")" -eq 18001 ]
  [ "$(jq -r '.subred' <<<"$portal")" = "10.210.1.0/24" ]
  [ "$(jq -c '.compartidos' <<<"$portal")" = \
    '{"REGISTRY_PASSWORD":"pg_portal_reader","N8N_INTERNAL_HMAC_SECRET":"hmac_portal_n8n","ASISTENTE_ANONIMIZADOR_SECRETO":"token_anonimizador"}' ]
  [ "$(jq -c '.acceso.portal | sort' <<<"$control")" = '["interno","postgres"]' ]
  [ "$(jq -c '[.respaldo.dumps[] | [.contenedor,.base,.motor,.usuario,.variable_clave]]' <<<"$portal")" = \
    '[["portal-db","sistema","mariadb","root","MARIADB_ROOT_PASSWORD"]]' ]
}
```

**Verificación**

```bash
bats tests/islas.bats
```

Esperado: suite completa verde.

**Criterios de aceptación**

- No se imprimen valores de secretos.
- El dump usa `portal-db`, MariaDB y la variable de clave correcta.
- Commit local en español; sin push.

## Tarea 10: validar la clave restic propia

Corresponde a la Task 12 original.

**Archivos**

- Modificar `tests/respaldos-rol.bats`.

**Test completo**

```bash
@test "respaldos: isla-portal acepta una clave válida y rechaza formatos inválidos" {
  valida="$(printf 'x%.0s' {1..64})"

  run ansible-playbook "$RAIZ/tests/render/tareas.yml" \
    -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" \
    -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e 'respaldos_activo=true' \
    -e 'respaldos_repos=[{"nombre":"isla-portal","tipo":"isla","plan":"intermedio","docker_host":"unix:///run/user/2101/docker.sock"}]' \
    -e "{\"respaldos_restic_claves\":{\"isla-portal\":\"$valida\"}}" </dev/null
  [ "$status" -eq 0 ]

  run ansible-playbook "$RAIZ/tests/render/tareas.yml" \
    -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" \
    -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e 'respaldos_activo=true' \
    -e 'respaldos_repos=[{"nombre":"isla-portal","tipo":"isla","plan":"intermedio","docker_host":"unix:///run/user/2101/docker.sock"}]' \
    -e '{"respaldos_restic_claves":{"isla-portal":"corta"}}' </dev/null
  [ "$status" -ne 0 ]
}
```

**Verificación**

```bash
bats tests/respaldos-rol.bats
```

Esperado: suite verde.

**Criterios de aceptación**

- Plan `intermedio`.
- Clave separada bajo `isla-portal`.
- Ningún valor real se lee o imprime.
- Commit local en español; sin push.

## Tarea 11: probar el health interno real

Corrige la Task 13 original.

**Archivos**

- Crear `tests/Feature/SaludInternaTest.php`.
- No modificar `bootstrap/app.php`, `SaludController`, `Salud` ni `SoloPorWireGuard` salvo que el test descubra un defecto real.

**Test completo**

```php
<?php

declare(strict_types=1);

use App\Support\Observabilidad\Salud;

it('responde 200 por WireGuard cuando todas las dependencias están sanas', function (): void {
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);

    $this->mock(Salud::class)
        ->shouldReceive('comprobar')
        ->once()
        ->andReturn([
            'checks' => [
                'base' => Salud::OK,
                'redis' => Salud::OK,
                'registro' => Salud::OK,
                'n8n' => Salud::OK,
                'r2' => Salud::OMITIDO,
                'cola' => Salud::OK,
            ],
            'cola_pendientes' => 0,
        ]);

    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.10'])
        ->getJson('/internal/health')
        ->assertOk()
        ->assertHeader('Cache-Control', 'no-store, private')
        ->assertJsonPath('estado', 'ok');
});

it('responde 503 por WireGuard cuando una dependencia falla', function (): void {
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);

    $this->mock(Salud::class)
        ->shouldReceive('comprobar')
        ->once()
        ->andReturn([
            'checks' => [
                'base' => Salud::OK,
                'redis' => Salud::FALLA,
                'registro' => Salud::OK,
                'n8n' => Salud::OK,
                'r2' => Salud::OMITIDO,
                'cola' => Salud::OK,
            ],
            'cola_pendientes' => 0,
        ]);

    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.10'])
        ->getJson('/internal/health')
        ->assertStatus(503)
        ->assertJsonPath('estado', 'degradado')
        ->assertJsonMissingPath('error');
});

it('responde 404 fuera de WireGuard antes de comprobar dependencias', function (): void {
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);

    $this->mock(Salud::class)
        ->shouldNotReceive('comprobar');

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.7'])
        ->getJson('/internal/health')
        ->assertNotFound();
});
```

Si el valor exacto del header añadido por Laravel difiere, afirmar que contiene `no-store`, no cambiar producción para satisfacer una cadena incidental.

**Verificación**

```bash
php artisan test --compact tests/Feature/SaludInternaTest.php
vendor/bin/pint --dirty --format agent
```

Esperado: 3 tests verdes; Pint sin cambios pendientes.

**Criterios de aceptación**

- 200 sano, 503 degradado, 404 fuera de VPN.
- El caso 404 prueba que las dependencias no se consultan.
- La respuesta no filtra hosts, excepciones ni credenciales.
- Commit local en español; sin push.

## Tarea 12: declarar solo variables no secretas

Corrige la Task 14 original.

**Archivos**

- Crear `tests/hefesto-portal-vars.bats`.
- Modificar `group_vars/contabo/vars.yml`.

**Contrato**

Solo:

```yaml
hefesto_portal_zona: "<hostname real ya decidido>"
hefesto_portal_subred_vpn: "10.77.0.0/24"
```

No agregar `<account>`, URLs R2 incompletas, claves ni tokens. El socket pertenece a defaults/vars del role, no debe duplicarse en `group_vars` salvo convención existente comprobada.

**Test completo**

```bash
#!/usr/bin/env bats

bats_require_minimum_version 1.5.0
load ayudante

@test "vars del portal: zona válida y CIDR WireGuard exacto, sin placeholders" {
  R="$RAIZ/group_vars/contabo/vars.yml"

  grep -qE '^hefesto_portal_zona: "[a-z0-9.-]+"$' "$R"
  grep -qx 'hefesto_portal_subred_vpn: "10.77.0.0/24"' "$R"

  run grep -E '<account>|PENDIENTE|TBD|TODO|https?://' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal-vars.bats
```

Esperado: 1 test verde.

**Criterios de aceptación**

- No hay placeholders.
- No hay secretos.
- Commit local en español; sin push.

## Tarea 13: probar generación de secretos sin leerlos

Corrige la Task 15 original.

**Archivos**

- Crear `tests/hefesto-portal-secrets.bats`.
- No abrir ni modificar `secretos.sops.yaml`.
- No tocar `scripts/isla-secretos.sh` si los tests pasan.

**Test completo**

```bash
#!/usr/bin/env bats

bats_require_minimum_version 1.5.0
load ayudante

@test "secretos del portal: falla cerrado sin sops y no imprime material generado" {
  preparar_repo

  PATH="/usr/bin:/bin" run make --no-print-directory isla-secretos ISLA=portal

  [ "$status" -ne 0 ]
  [[ "$output" == *"sops"* || "$output" == *"age"* ]]
  [[ "$output" != *"APP_KEY="* ]]
  [[ "$output" != *"DB_PASSWORD="* ]]
  [[ "$output" != *"DB_ROOT_PASSWORD="* ]]
  [[ "$output" != *"REDIS_PASSWORD="* ]]
}

@test "secretos del portal: los nombres requeridos están declarados sin valores" {
  run rg -n 'APP_KEY|DB_PASSWORD|DB_ROOT_PASSWORD|REDIS_PASSWORD' \
    "$RAIZ/roles/islas" "$RAIZ/docs/islas-hefesto-ejemplo.yml"

  [ "$status" -eq 0 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal-secrets.bats
```

Esperado: 2 tests verdes.

**Criterios de aceptación**

- No se lee ningún archivo cifrado o descifrado.
- No se imprime ningún valor.
- Commit local en español; sin push.

## Tarea 14: añadir targets operativos al Makefile

Corrige las Tasks 17–19 y el objetivo omitido de carga del anonimizador.

**Archivos**

- Modificar `Makefile`.
- Crear `tests/Feature/MakefileDelPortalTest.php`.

**Contratos**

Crear exactamente:

- `portal-bats`
- `portal-make-smoke`
- `portal-make-backup`
- `portal-make-restore-drill`
- `portal-make-anonimizador-cargar`

El target de carga debe delegar en un script o target existente y exigir una variable de etiqueta; no debe contener `<versión>` ni construir comandos con secretos.

**Test completo**

```php
<?php

declare(strict_types=1);

it('declara todos los targets operativos del Sub-plan B', function (): void {
    $makefile = (string) file_get_contents(base_path('Makefile'));

    foreach ([
        'portal-bats',
        'portal-make-smoke',
        'portal-make-backup',
        'portal-make-restore-drill',
        'portal-make-anonimizador-cargar',
    ] as $target) {
        expect($makefile)->toMatch('/^'.preg_quote($target, '/').':/m');
    }

    expect($makefile)
        ->toContain('bats tests/hefesto-portal')
        ->toContain('--tags hefesto-portal')
        ->toContain('REPO=isla-portal')
        ->toContain('hefesto_portal_restaurar_drill=true')
        ->not->toContain('<versión>');
});

it('los targets operativos no incluyen valores de secretos', function (): void {
    $makefile = (string) file_get_contents(base_path('Makefile'));

    expect($makefile)
        ->not->toMatch('/APP_KEY\s*=/')
        ->not->toMatch('/DB_PASSWORD\s*=/')
        ->not->toMatch('/DB_ROOT_PASSWORD\s*=/')
        ->not->toMatch('/REDIS_PASSWORD\s*=/');
});
```

**Verificación**

```bash
php artisan test --compact tests/Feature/MakefileDelPortalTest.php
make -n portal-bats
make -n portal-make-smoke
make -n portal-make-backup
make -n portal-make-restore-drill
make -n portal-make-anonimizador-cargar ANONIMIZADOR_ETIQUETA=hefesto-anonimizador:prueba
vendor/bin/pint --dirty --format agent
```

Esperado: 2 tests verdes; cada `make -n` imprime comandos sin ejecutarlos.

**Criterios de aceptación**

- Existen los cinco targets prometidos.
- `make -n` no accede a red ni servidor.
- Commit local en español; sin push.

## Tarea 15: documentar el PR y proteger los workflows

Corrige la Task 20 original.

**Archivos**

- Modificar `README-despliegue.md`.
- Crear `tests/Feature/ReadmeDespliegueTest.php`.
- No modificar workflows si los tests pasan.

**Test completo**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

it('documenta el PR y el environment de producción', function (): void {
    $contenido = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($contenido)
        ->toContain('develop')
        ->toContain('main')
        ->toContain('`produccion`')
        ->toContain('DESPLIEGUE_ISLA')
        ->toContain('MIGRAR')
        ->toContain('No hacer push ni merge sin autorización de César');
});

it('los workflows quedan limitados al repositorio, main y produccion', function (string $archivo, string $job): void {
    $workflow = Yaml::parseFile(base_path(".github/workflows/{$archivo}"));
    $configuracion = $workflow['jobs'][$job];

    expect($configuracion['environment'])->toBe('produccion')
        ->and($configuracion['if'])->toContain("github.repository == 'buguenocesar92/hefesto-portal'")
        ->and($configuracion['if'])->toContain("github.ref == 'refs/heads/main'")
        ->and($configuracion['runs-on'])->toContain('isla-portal');
})->with([
    ['desplegar.yml', 'desplegar'],
    ['migrar.yml', 'migrar'],
]);
```

**Verificación**

```bash
php artisan test --compact tests/Feature/ReadmeDespliegueTest.php
vendor/bin/pint --dirty --format agent
```

Esperado: 3 datasets/tests verdes.

**Criterios de aceptación**

- No se usa `yaml_parse_file`.
- Se documenta aprobación humana, pero no se ejecuta `gh pr create`, merge o push.
- Commit local en español; sin push.

## Tarea 16: sellar los dos documentos del Sub-plan B

**Archivos**

- Modificar los dos documentos del Sub-plan B.
- No tocar `docs/superpowers/plans/2026-10-14-pagos-webpay-stripe.md`.

**Cambios obligatorios**

- Corregir Pest 3 → Pest 4.
- Corregir recursos → 6 CPU/9 GiB/4096 pids.
- Incorporar las correcciones de las Tareas 4–15.
- Eliminar `<account>`, `<versión>`, `PENDIENTE`, `TBD`, `TODO`.
- Eliminar toda afirmación de que el entrypoint ejecuta `octane:reload`.
- Explicar que cada arranque crea un proceso Octane nuevo después de regenerar cachés.
- Eliminar instrucciones que pasen tokens por CLI.
- Eliminar la instrucción de abrir con SOPS un archivo no cifrado.
- Mantener la prohibición de push/merge sin autorización.
- Añadir el gate: Tasks 1–21 no empiezan hasta nueva confirmación tras la Tarea 0.

**Test completo**

```bash
#!/usr/bin/env bats

@test "plan sellado: no conserva contradicciones ni placeholders" {
  archivos=(
    docs/superpowers/specs/2026-10-13-portal-isla-design.md
    docs/superpowers/plans/2026-10-13-portal-isla-contabo.md
  )

  run grep -nE 'Pest 3|>= 5 CPU|7 GiB|<account>|<versión>|TBD|TODO|octane:reload en cada arranque' "${archivos[@]}"
  [ "$status" -eq 1 ]

  grep -qF '6 CPU' "${archivos[0]}"
  grep -qF '9 GiB' "${archivos[0]}"
  grep -qF 'Pest 4' "${archivos[1]}"
  grep -qF 'NO comenzar Tasks 1-21 sin nueva confirmación de César' "${archivos[1]}"
}
```

**Verificación**

```bash
bats tests/plan-portal.bats
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Los dos documentos coinciden entre sí y con el código real.
- No quedan instrucciones inseguras o ambiguas.
- Commit local en español; sin push.

## Tarea 17: gates locales completos de `infra-contabo`

**Archivos**

Ninguno, salvo correcciones estrictamente necesarias para poner verdes los tests anteriores.

**Verificación exacta**

```bash
cd ~/Dev/infra-contabo
ansible-lint roles/hefesto-portal/
bats tests/hefesto-portal.bats
bats tests/hefesto-portal-vars.bats
bats tests/hefesto-portal-secrets.bats
bats tests/islas.bats
bats tests/respaldos-rol.bats
make lint
git status --short
```

**Salida esperada**

- Todos los comandos con exit 0.
- Ningún secreto impreso.
- Solo archivos del Sub-plan B modificados.

**Criterios de aceptación**

- Si falla una ruta o interfaz porque el repo vecino difiere del plan, detenerse y avisar.
- No adaptar a ciegas mediante regex débiles.
- Commit local en español; sin push.

## Tarea 18: gates locales completos de `hefesto-portal`

**Archivos**

Ninguno, salvo correcciones estrictamente necesarias para los tests del sub-plan.

**Verificación exacta**

```bash
cd ~/Dev/hefesto-portal
php artisan test --compact tests/Feature/SaludInternaTest.php
php artisan test --compact tests/Feature/MakefileDelPortalTest.php
php artisan test --compact tests/Feature/ReadmeDespliegueTest.php
vendor/bin/pint --dirty --format agent
vendor/bin/phpstan analyse --no-progress --level=8
composer validate
composer audit --no-dev
npm run types:check
npm run test:js
git status --short
```

**Salida esperada**

Todos los comandos con exit 0; PHPStan sin baseline; auditoría sin vulnerabilidades de producción.

**Criterios de aceptación**

- `.env.example` conserva exactamente el cambio previo del usuario.
- El plan de pagos no se incluye en commits del Sub-plan B.
- No hay push ni merge.

## Tarea 19: preparar la operación sin ejecutarla

**Archivos**

- Modificar únicamente `README-despliegue.md` si falta el runbook corregido.

**Contrato**

El runbook debe ordenar:

1. Confirmar Sub-plan A.
2. Aplicar infraestructura.
3. Registrar runner mediante el mecanismo seguro ya existente en `infra-contabo`; nunca token en CLI.
4. Cargar la imagen del anonimizador mediante el target de Tarea 14.
5. Configurar GitHub Environment/variable manualmente.
6. Autorizar push y merge.
7. Ejecutar despliegue.
8. Revisar SQL.
9. Respaldar.
10. Ejecutar workflow manual `Migrar`.
11. Ejecutar smoke.
12. Ejecutar restore drill.

**Test completo**

```php
it('el runbook conserva el orden seguro y no pasa tokens por argumentos', function (): void {
    $runbook = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($runbook)
        ->toContain('Sub-plan A')
        ->toContain('portal-make-anonimizador-cargar')
        ->toContain('portal-make-backup')
        ->toContain('portal-make-smoke')
        ->toContain('portal-make-restore-drill')
        ->toContain('confirmar=MIGRAR')
        ->not->toContain('EXTRA="-e islas_runner_tokens=')
        ->not->toMatch('/TOKEN="<token/');
});
```

**Verificación**

```bash
php artisan test --compact tests/Feature/ReadmeDespliegueTest.php
```

Esperado: suite verde.

**Criterios de aceptación**

- Ningún paso operativo se ejecuta en esta tarea.
- No hay secretos ni placeholders.
- Commit local en español; sin push.

## Tarea 20: punto de control antes de producción

**Archivos**

Ninguno.

**Comprobaciones**

```bash
git -C ~/Dev/infra-contabo status --short
git -C ~/Dev/hefesto-portal status --short
git -C ~/Dev/hefesto-portal log --format='%B' --no-merges -n 30 | grep -i 'Co-Authored-By'
```

El último comando debe producir cero coincidencias.

Notificar a César:

- SHAs locales.
- Resumen de archivos.
- Gates ejecutados.
- Resultado de auditoría.
- Operaciones pendientes en GitHub/Contabo.
- Confirmación de que no hubo push ni merge.

**Criterios de aceptación**

- César autoriza explícitamente cada operación remota.
- Sin autorización, detenerse aquí.

## Tarea 21: runbook operativo ejecutado exclusivamente por César desde Xeon

**Archivos**

Ninguno.

**Operación**

César ejecuta los comandos ya sellados en `README-despliegue.md`. MiniMax no debe sustituir valores, inventar rutas ni ejecutar desde el sandbox.

**Verificaciones obligatorias**

```bash
make check TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo
make apply TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo
make confirmar SERVIDOR=contabo
make portal-make-anonimizador-cargar ANONIMIZADOR_ETIQUETA=<etiqueta_aprobada>
make portal-make-smoke SERVIDOR=contabo
make portal-make-backup SERVIDOR=contabo
make portal-make-restore-drill SERVIDOR=contabo
```

La etiqueta se obtiene de la release aprobada; no se deja literalmente como placeholder en ningún archivo versionado.

**Salida esperada**

- `PLAY RECAP`: `failed=0`.
- Isla `portal`: uid 2101, puerto 18001, subred `10.210.1.0/24`.
- App, worker, scheduler, MariaDB, Redis, ClamAV y anonimizador sanos.
- `/internal/health`: 200 desde WireGuard y 404 fuera.
- Smoke: 4/4.
- Backup: snapshot y dump completados.
- Restore drill: conteo de `tenants` mayor que cero y contenedor efímero eliminado.
- Runner registrado con `self-hosted` e `isla-portal`.
- Ninguna migración aplicada fuera del workflow manual.

**Criterios de aceptación**

- Push y merge solo tras autorización explícita.
- Migración solo tras revisión humana del SQL y backup.
- No se imprimen secretos en terminal, logs o reportes.
- Evidencia operativa guardada sin credenciales ni datos personales.

## Fuera de alcance

- Modificar o descartar el cambio local existente de `.env.example`.
- Incluir `docs/superpowers/plans/2026-10-14-pagos-webpay-stripe.md` en commits de este sub-plan.
- Leer `.env`, archivos de credenciales, llaves, certificados privados o contenido SOPS descifrado.
- Migrar datos desde otra instalación.
- Actualizar Shield a 4.3.
- Cambiar Laravel, Filament, Livewire, Octane, Pest u otras dependencias fuera del cherry-pick aprobado.
- Cambiar el diseño funcional de Filament, Inertia/React o las pantallas revisadas en `docs/v0-pendiente-revision.md`.
- Cambiar `roles/islas`, firewall, Caddy del borde o el esquema de red salvo defecto demostrado y autorización separada.
- Automatizar migraciones de producción.
- Aumentar workers de Octane o recursos del anonimizador sin medición.
- Crear o rotar secretos.
- Push, merge, PR, cambios en GitHub Environments o ejecución contra Contabo sin orden explícita de César.

PLAN_LISTO
## Diagnóstico

- La rama activa es `feature/sitio-studio`. El árbol no está limpio: `.env.example` tiene cambios locales y existen tres archivos no versionados. Dos pertenecen a este sub-plan y el tercero es un plan de pagos ajeno. Ninguno debe perderse durante el cherry-pick.
- El manifiesto exige `filament/filament ^5.10.1`, Laravel `^13.0`, Octane `^2.15`, Shield `~4.2.0` y Pest `^4.7` ([composer.json](/home/cesar/Dev/hefesto-portal/composer.json:14)). El lock actual contiene Filament `v5.7.6`, Livewire `v4.4.2`, Laravel `v13.30.1` y Octane `v2.19.1`; por tanto `composer.json` y `composer.lock` están efectivamente desalineados.
- El commit `32c2d17` no modifica solamente `composer.lock`: también cambia `.ai/rules/sitio-publico.md`, `CHANGELOG.md`, `boost.json`, `config/features.php` y `routes/web.php`. No debe aplicarse parcialmente porque su propósito es restaurar conjuntamente cambios perdidos durante el rebase.
- El repositorio ya contiene la mayor parte del despliegue:
  - Compose autónomo de producción, sin migraciones automáticas ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:1)).
  - Único puerto público en `app` ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:101)).
  - MariaDB con nombre fijo `${ISLA_SLUG}-db` ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:204)).
  - Redis autenticado ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:227)).
  - Anonimizador con `pull_policy: never` ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:146)).
  - Octane/FrankenPHP con reciclado cada 500 requests ([docker/docker-entrypoint.prod.sh](/home/cesar/Dev/hefesto-portal/docker/docker-entrypoint.prod.sh:90)).
  - Workflows manuales y protegidos de despliegue/migración ([desplegar.yml](/home/cesar/Dev/hefesto-portal/.github/workflows/desplegar.yml:36), [migrar.yml](/home/cesar/Dev/hefesto-portal/.github/workflows/migrar.yml:33)).
- `/internal/health` ya existe, está protegido con `SoloPorWireGuard` y rate limiting ([bootstrap/app.php](/home/cesar/Dev/hefesto-portal/bootstrap/app.php:45)). Devuelve 200 o 503 según las dependencias ([SaludController.php](/home/cesar/Dev/hefesto-portal/app/Http/Controllers/Internal/SaludController.php:16)) y comprueba MariaDB, Redis, registro, n8n, R2 y cola ([Salud.php](/home/cesar/Dev/hefesto-portal/app/Support/Observabilidad/Salud.php:37)).
- El plan existente no está listo para ejecución literal por MiniMax:
  - Declara Pest 3, pero el repositorio exige Pest 4 ([composer.json](/home/cesar/Dev/hefesto-portal/composer.json:45)).
  - Fija 5 CPU/7 GiB, mientras el propio Compose exige al menos 6 CPU/9 GiB ([docker-compose.prod.yml](/home/cesar/Dev/hefesto-portal/docker-compose.prod.yml:27)).
  - La Tarea 5 usa `failed_when: false`; un healthcheck agotado no hace fallar el play.
  - La Tarea 6 inspecciona la imagen con `failed_when: false`; la imagen ausente tampoco detiene el play.
  - La Tarea 7 recoge cuatro códigos de salida, pero nunca afirma que sean cero.
  - La Tarea 7 busca un contenedor llamado literalmente `app`, aunque Compose fija el proyecto como `portal`; debe usarse `docker compose exec -T app` o el nombre real resuelto.
  - La Tarea 7 intenta obtener `DB_ROOT_PASSWORD` mediante `lookup('env', ...)`, es decir, del proceso de Ansible, no del `app.env` administrado por la isla.
  - La Tarea 9 no garantiza cleanup si falla el restore; una tarea posterior no equivale a `always`.
  - La Tarea 13 se titula “503 con dependencias caídas” pero su test espera 200 y usa la clave inexistente `hefesto.allowed_cidrs`; el middleware real lee `admin.allowed_cidrs` ([SoloPorWireGuard.php](/home/cesar/Dev/hefesto-portal/app/Http/Middleware/SoloPorWireGuard.php:24), [admin.php](/home/cesar/Dev/hefesto-portal/config/admin.php:22)).
  - La Tarea 14 introduce `<account>`, contrario a la regla “sin placeholders”, y mezcla configuración no secreta con un endpoint operativo que debe proceder de la configuración existente de respaldos.
  - La Tarea 17 promete cinco targets, pero nunca define `portal-make-anonimizador-cargar`.
  - La Tarea 20 propone `yaml_parse_file()`, aunque `ext-yaml` no está declarado en Composer. Los tests existentes usan `Symfony\Component\Yaml\Yaml`.
  - El runbook pasa un token mediante argumento de proceso y propone editar un archivo no cifrado con SOPS. Ambas instrucciones deben eliminarse.
  - El plan dice que el entrypoint ejecuta `octane:reload`, pero no lo hace; reconstruye cachés y arranca un proceso nuevo ([docker-entrypoint.prod.sh](/home/cesar/Dev/hefesto-portal/docker/docker-entrypoint.prod.sh:85)).
- `docs/v0-pendiente-revision.md` es una revisión de pantallas, no una crítica de este despliegue. No contiene observaciones aplicables al Sub-plan B.
- Los documentos que se sellarán son:
  - [diseño](/home/cesar/Dev/hefesto-portal/docs/superpowers/specs/2026-10-13-portal-isla-design.md:1)
  - [plan](/home/cesar/Dev/hefesto-portal/docs/superpowers/plans/2026-10-13-portal-isla-contabo.md:1)
- No se puede validar el código real de `~/Dev/infra-contabo` dentro del alcance de lectura concedido. Antes de implementar las tareas que lo modifican, MiniMax debe comprobar cada ruta y convención allí; si difieren, debe detenerse y avisar, no improvisar.

## Tarea 0: reparar el lock antes del Sub-plan B

**Bloqueo obligatorio:** no ejecutar nada hasta que César confirme explícitamente: `Sí, cherry-pick 32c2d17`.

**Archivos que modificará el commit**

- `.ai/rules/sitio-publico.md`
- `CHANGELOG.md`
- `boost.json`
- `composer.lock`
- `config/features.php`
- `routes/web.php`

No tocar ni incluir `.env.example` ni los tres archivos no versionados.

**Procedimiento exacto**

```bash
git branch --show-current
git status --short
git show --stat --oneline 32c2d17
git cherry-pick 32c2d17
```

Si hay conflicto, detenerse y avisar a César. No resolver automáticamente.

**Test TDD completo**

Esta tarea repara un artefacto de dependencias; el “rojo” reproducible es:

```bash
composer validate
```

Salida previa esperada: error de lock desactualizado o incompatibilidad entre `composer.json` y `composer.lock`.

Después del cherry-pick:

```bash
composer validate
vendor/bin/pint --test
vendor/bin/phpstan analyse --no-progress --level=8
composer audit --no-dev
```

Salidas esperadas:

- `composer validate`: manifiesto y lock válidos; exit 0.
- Pint: `PASS` o equivalente; exit 0.
- PHPStan: `[OK] No errors`; exit 0, sin baseline.
- Audit: ninguna vulnerabilidad en dependencias de producción; exit 0.

Verificación adicional exacta:

```bash
composer show filament/filament livewire/livewire laravel/framework laravel/octane
git status --short
git show --stat --oneline HEAD
```

Debe verse Filament `v5.10.1`; el cherry-pick debe ser el único commit nuevo y los cambios previos del usuario deben continuar presentes.

**Commit**

`git cherry-pick` ya crea el commit local. No crear un segundo commit vacío ni reescribir autoría.

**Criterios de aceptación**

- Los cuatro gates terminan con exit 0.
- `composer.lock` queda alineado con `composer.json`.
- `.env.example` y los tres untracked permanecen intactos.
- No hay push ni merge.
- Se notifica a César con SHA, gates ejecutados y resultado.
- Se detiene el trabajo. No iniciar la Tarea 1 sin una nueva confirmación explícita.

## Tarea 1: eliminar las ramas temporales tras autorización

Ejecutar solamente después de:

1. Tarea 0 verde.
2. Notificación a César.
3. Confirmación explícita para continuar y borrar las ramas.

**Archivos**

Ninguno.

**Cambio exacto**

```bash
git branch --contains 32c2d17
git branch -D reconstruccion/sitio-studio-2026-10-15
git branch -D reparacion/sitio-studio-rebase-2026-10-15
```

No borrar ramas remotas.

**Test completo**

```bash
test -z "$(git branch --list reconstruccion/sitio-studio-2026-10-15)"
test -z "$(git branch --list reparacion/sitio-studio-rebase-2026-10-15)"
git branch --show-current
```

Salida esperada: los dos `test` sin salida y exit 0; rama activa `feature/sitio-studio`.

**Criterios de aceptación**

- Solo desaparecen las dos ramas locales nombradas.
- `32c2d17` sigue alcanzable desde la rama activa.
- No hay push, merge ni modificación de archivos.

## Tarea 2: corregir y sellar el contrato de recursos

**Archivos**

- Modificar `docs/superpowers/specs/2026-10-13-portal-isla-design.md`.
- Modificar `docs/superpowers/plans/2026-10-13-portal-isla-contabo.md`.
- En `infra-contabo`, modificar únicamente la entrada `slug: portal` de `docs/islas-hefesto-ejemplo.yml` si todavía declara 5 CPU/7 GiB.

**Cambio exacto**

El contrato debe ser:

```yaml
slug: portal
uid: 2101
puerto: 18001
subred: 10.210.1.0/24
recursos:
  cpus: 6
  memoria: 9G
  pids: 4096
```

Sustituir todas las expectativas `>= 5 CPU` y `7G` por `>= 6 CPU` y `9G`.

**Test completo**

```bash
@test "ejemplo de Hefesto: los recursos del portal cubren la suma del compose" {
  portal="$(yq -o=json '.islas_lista[] | select(.slug == "portal")' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")"

  [ "$(jq -r '.uid' <<<"$portal")" -eq 2101 ]
  [ "$(jq -r '.puerto' <<<"$portal")" -eq 18001 ]
  [ "$(jq -r '.subred' <<<"$portal")" = "10.210.1.0/24" ]
  [ "$(jq -r '.recursos.cpus' <<<"$portal")" -ge 6 ]
  [ "$(jq -r '.recursos.memoria' <<<"$portal")" = "9G" ]
  [ "$(jq -r '.recursos.pids' <<<"$portal")" -eq 4096 ]
}
```

**Verificación**

```bash
cd ~/Dev/infra-contabo
bats tests/islas.bats
```

Esperado: todos los tests verdes, exit 0.

**Criterios de aceptación**

- El ejemplo no queda por debajo de los límites documentados por el Compose.
- Slug, UID, puerto y subred coinciden exactamente con el objetivo.
- Commit local en español; sin push.

## Tarea 3: crear el role y sus contratos estáticos

Corresponde a las Tasks 1–4 del plan existente.

**Archivos**

- Crear `roles/hefesto-portal/meta/main.yml`.
- Crear `roles/hefesto-portal/defaults/main.yml`.
- Crear `roles/hefesto-portal/vars/main.yml`.
- Crear `roles/hefesto-portal/tasks/main.yml`.
- Crear o modificar `tests/hefesto-portal.bats`.

**Contratos**

- `role_name: hefesto_portal`.
- `hefesto_portal_healthcheck_path: "/internal/health"`.
- `hefesto_portal_healthcheck_via: "vpn"`.
- `hefesto_portal_smoke_timeout: 60`.
- `hefesto_portal_db_contenedor: "portal-db"`.
- El socket debe derivarse del UID configurado o validarse contra `2101`; no duplicar valores divergentes.
- `tasks/main.yml` solo incluye archivos del role.
- Los includes de backup y restore llevan sus condiciones en `tasks/main.yml`.
- El role no crea usuarios, firewall, servicios systemd ni recursos de la isla.

**Test completo**

```bash
#!/usr/bin/env bats

bats_require_minimum_version 1.5.0
load ayudante

@test "rol: declara metadata, defaults y socket de la isla portal" {
  R="$RAIZ/roles/hefesto-portal"

  [ -f "$R/meta/main.yml" ]
  [ -f "$R/defaults/main.yml" ]
  [ -f "$R/vars/main.yml" ]
  [ -f "$R/tasks/main.yml" ]

  grep -qxE '  role_name: hefesto_portal' "$R/meta/main.yml"
  grep -qxE '  license: MIT' "$R/meta/main.yml"
  grep -qx 'hefesto_portal_healthcheck_path: "/internal/health"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_healthcheck_via: "vpn"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_smoke_timeout: 60' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_db_contenedor: "portal-db"' "$R/defaults/main.yml"
  grep -qx 'hefesto_portal_usuario_isla: "isla-portal"' "$R/vars/main.yml"
  grep -qx 'hefesto_portal_docker_socket: "unix:///run/user/2101/docker.sock"' "$R/vars/main.yml"
}

@test "tasks/main: incluye solo operaciones del role" {
  R="$RAIZ/roles/hefesto-portal/tasks/main.yml"

  grep -q 'include_tasks: healthcheck.yml' "$R"
  grep -q 'include_tasks: anonimizador-verificar.yml' "$R"
  grep -q 'include_tasks: smoke.yml' "$R"
  grep -q 'include_tasks: respaldar.yml' "$R"
  grep -q 'include_tasks: restaurar-drill.yml' "$R"

  run grep -E '/etc|/var|ufw|systemd_service|ansible\.builtin\.user' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
cd ~/Dev/infra-contabo
bats tests/hefesto-portal.bats
ansible-lint roles/hefesto-portal/
```

Esperado: 2 tests verdes y `ansible-lint` sin errores.

**Criterios de aceptación**

- No se modifica `roles/islas`.
- No hay operación de host fuera de lo declarado.
- Commit local en español; sin push.

## Tarea 4: implementar un healthcheck que falle de verdad

Corrige la Task 5 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/healthcheck.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato crítico**

Usar `ansible.builtin.uri`, `validate_certs: true`, 3 reintentos y `no_log: true`. No usar `failed_when: false`. Si se necesita un mensaje propio, ejecutar un `assert` posterior:

```yaml
- ansible.builtin.assert:
    that:
      - healthcheck.status == 200
    fail_msg: "Portal caído: /internal/health no respondió HTTP 200."
```

No imprimir body, host interno, excepción ni datos de respuesta.

**Test completo**

```bash
@test "healthcheck: valida TLS, reintenta y hace fallar el play si no obtiene 200" {
  R="$RAIZ/roles/hefesto-portal/tasks/healthcheck.yml"

  [ -f "$R" ]
  grep -qF 'url: "https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}"' "$R"
  grep -qF 'validate_certs: true' "$R"
  grep -qF 'status_code: 200' "$R"
  grep -qF 'retries: 3' "$R"
  grep -qF 'delay: 5' "$R"
  grep -qF 'until: healthcheck.status == 200' "$R"
  grep -qF 'no_log: true' "$R"
  grep -qF 'healthcheck.status == 200' "$R"

  run grep -qF 'failed_when: false' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'healthcheck'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Tres fallos consecutivos producen `failed=1`.
- La respuesta no aparece en logs.
- Commit local en español; sin push.

## Tarea 5: bloquear si falta la imagen del anonimizador

Corrige la Task 6 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/anonimizador-verificar.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato crítico**

Ejecutar mediante `command.argv`:

```yaml
argv:
  - docker
  - --host
  - "{{ hefesto_portal_docker_socket }}"
  - image
  - inspect
  - "{{ hefesto_portal_anonimizador_etiqueta }}"
```

`changed_when: false`, `no_log: true`; no `failed_when: false`. El mensaje seguro puede darse con `block/rescue`, sin imprimir stderr.

**Test completo**

```bash
@test "anonimizador: la imagen ausente detiene el role sin imprimir inspect" {
  R="$RAIZ/roles/hefesto-portal/tasks/anonimizador-verificar.yml"

  [ -f "$R" ]
  grep -qF -- '--host' "$R"
  grep -qF '"{{ hefesto_portal_docker_socket }}"' "$R"
  grep -qF 'image' "$R"
  grep -qF 'inspect' "$R"
  grep -qF '"{{ hefesto_portal_anonimizador_etiqueta }}"' "$R"
  grep -qF 'no_log: true' "$R"
  grep -qF 'portal-make-anonimizador-cargar' "$R"

  run grep -qF 'failed_when: false' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'anonimizador'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Imagen ausente detiene el apply antes de Compose.
- No se consulta ningún registro remoto.
- Commit local en español; sin push.

## Tarea 6: smoke sin secretos en argumentos

Corrige la Task 7 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/smoke.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato**

Cuatro checks:

1. Portada HTTPS devuelve 200.
2. Health interno devuelve 200.
3. `docker compose ... exec -T db healthcheck.sh --connect --innodb_initialized`.
4. `docker compose ... exec -T app php artisan db:show --no-interaction`.

No usar `mysql -p...`, `lookup('env', 'DB_ROOT_PASSWORD')`, `tinker` ni un nombre literal de contenedor. Todos los códigos deben verificarse con `assert`.

**Test completo**

```bash
@test "smoke: ejecuta cuatro checks y afirma que todos terminaron correctamente" {
  R="$RAIZ/roles/hefesto-portal/tasks/smoke.yml"

  [ -f "$R" ]
  grep -qF 'https://{{ hefesto_portal_zona }}/' "$R"
  grep -qF 'https://{{ hefesto_portal_zona }}{{ hefesto_portal_healthcheck_path }}' "$R"
  grep -qF 'exec' "$R"
  grep -qF 'healthcheck.sh' "$R"
  grep -qF 'db:show' "$R"
  grep -qF 'smoke_portada.rc == 0' "$R"
  grep -qF 'smoke_health.rc == 0' "$R"
  grep -qF 'smoke_db.rc == 0' "$R"
  grep -qF 'smoke_artisan.rc == 0' "$R"

  run grep -E 'DB_ROOT_PASSWORD|mysql.*-p|artisan.*tinker|docker exec app' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'smoke'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Cualquier check fallido detiene el play.
- Ningún secreto aparece en argumentos o logs.
- No se crean tenants ni otros datos.
- Commit local en español; sin push.

## Tarea 7: delegar el backup existente

Corresponde a la Task 8 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/respaldar.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato**

Delegar exclusivamente en el target real de `infra-contabo`:

```yaml
argv:
  - make
  - respaldo-ahora
  - REPO=isla-portal
  - SERVIDOR=contabo
```

Antes de codificar, comprobar con lectura que esos parámetros existen. Si difieren, detenerse.

**Test completo**

```bash
@test "backup: delega en el target respaldado por infra-contabo" {
  R="$RAIZ/roles/hefesto-portal/tasks/respaldar.yml"

  [ -f "$R" ]
  grep -qF 'respaldo-ahora' "$R"
  grep -qF 'REPO=isla-portal' "$R"
  grep -qF 'SERVIDOR=contabo' "$R"
  grep -qF 'changed_when: true' "$R"

  run grep -E '\brestic\b|\bmysqldump\b|\bmariadb-dump\b' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'backup'
```

Esperado: 1 test verde.

**Criterios de aceptación**

- El role no duplica la lógica de respaldos.
- El task solo corre cuando `hefesto_portal_respaldar_ahora=true`.
- Commit local en español; sin push.

## Tarea 8: restore drill con cleanup garantizado

Corrige la Task 9 original.

**Archivos**

- Crear `roles/hefesto-portal/tasks/restaurar-drill.yml`.
- Modificar `tests/hefesto-portal.bats`.

**Contrato crítico**

Usar un bloque Ansible:

```yaml
- block:
    # restore, crear contenedor, importar, comprobar
  always:
    - name: Eliminar MariaDB efímera
      ansible.builtin.command:
        argv: [docker, rm, --force, mariadb-restore-drill]
      failed_when: false
      changed_when: false
```

No cargar el dump completo con `lookup('file', ...)`. Usar una tubería local controlada o `docker cp` seguido de import dentro del contenedor. El password del drill es efímero y no debe registrarse.

**Test completo**

```bash
@test "restore drill: restaura en MariaDB efímera y siempre la elimina" {
  R="$RAIZ/roles/hefesto-portal/tasks/restaurar-drill.yml"

  [ -f "$R" ]
  grep -qF 'restore' "$R"
  grep -qF 'mariadb:11' "$R"
  grep -qF 'mariadb-restore-drill' "$R"
  grep -qF 'SELECT COUNT(*) FROM tenants' "$R"
  grep -qE '^  always:$|^    always:$' "$R"
  grep -qF 'docker' "$R"
  grep -qF 'rm' "$R"
  grep -qF -- '--force' "$R"
  grep -qF 'no_log: true' "$R"

  run grep -qF "lookup('file'" "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal.bats --filter 'restore drill'
ansible-lint roles/hefesto-portal/
```

Esperado: test verde y lint sin errores.

**Criterios de aceptación**

- Nunca toca `portal-db`.
- El contenedor efímero se elimina tanto en éxito como en fallo.
- El conteo debe ser mayor que cero.
- Commit local en español; sin push.

## Tarea 9: validar la entrada de la isla y el acceso a control

Agrupa las Tasks 10, 11 y 16 originales.

**Archivos**

- Modificar `tests/islas.bats`.
- Modificar `docs/islas-hefesto-ejemplo.yml` solo si el test revela drift.

**Test completo**

```bash
@test "portal: contrato completo de isla, compartidos, acceso y dump" {
  portal="$(yq -o=json '.islas_lista[] | select(.slug == "portal")' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")"
  control="$(yq -o=json '.islas_lista[] | select(.slug == "control")' \
    "$RAIZ/docs/islas-hefesto-ejemplo.yml")"

  [ "$(jq -r '.slug' <<<"$portal")" = "portal" ]
  [ "$(jq -r '.uid' <<<"$portal")" -eq 2101 ]
  [ "$(jq -r '.puerto' <<<"$portal")" -eq 18001 ]
  [ "$(jq -r '.subred' <<<"$portal")" = "10.210.1.0/24" ]
  [ "$(jq -c '.compartidos' <<<"$portal")" = \
    '{"REGISTRY_PASSWORD":"pg_portal_reader","N8N_INTERNAL_HMAC_SECRET":"hmac_portal_n8n","ASISTENTE_ANONIMIZADOR_SECRETO":"token_anonimizador"}' ]
  [ "$(jq -c '.acceso.portal | sort' <<<"$control")" = '["interno","postgres"]' ]
  [ "$(jq -c '[.respaldo.dumps[] | [.contenedor,.base,.motor,.usuario,.variable_clave]]' <<<"$portal")" = \
    '[["portal-db","sistema","mariadb","root","MARIADB_ROOT_PASSWORD"]]' ]
}
```

**Verificación**

```bash
bats tests/islas.bats
```

Esperado: suite completa verde.

**Criterios de aceptación**

- No se imprimen valores de secretos.
- El dump usa `portal-db`, MariaDB y la variable de clave correcta.
- Commit local en español; sin push.

## Tarea 10: validar la clave restic propia

Corresponde a la Task 12 original.

**Archivos**

- Modificar `tests/respaldos-rol.bats`.

**Test completo**

```bash
@test "respaldos: isla-portal acepta una clave válida y rechaza formatos inválidos" {
  valida="$(printf 'x%.0s' {1..64})"

  run ansible-playbook "$RAIZ/tests/render/tareas.yml" \
    -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" \
    -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e 'respaldos_activo=true' \
    -e 'respaldos_repos=[{"nombre":"isla-portal","tipo":"isla","plan":"intermedio","docker_host":"unix:///run/user/2101/docker.sock"}]' \
    -e "{\"respaldos_restic_claves\":{\"isla-portal\":\"$valida\"}}" </dev/null
  [ "$status" -eq 0 ]

  run ansible-playbook "$RAIZ/tests/render/tareas.yml" \
    -e "tareas=$RAIZ/roles/respaldos/tasks/validar.yml" \
    -e "@$RAIZ/roles/respaldos/defaults/main.yml" \
    -e "@$RAIZ/roles/respaldos/vars/main.yml" \
    -e 'respaldos_activo=true' \
    -e 'respaldos_repos=[{"nombre":"isla-portal","tipo":"isla","plan":"intermedio","docker_host":"unix:///run/user/2101/docker.sock"}]' \
    -e '{"respaldos_restic_claves":{"isla-portal":"corta"}}' </dev/null
  [ "$status" -ne 0 ]
}
```

**Verificación**

```bash
bats tests/respaldos-rol.bats
```

Esperado: suite verde.

**Criterios de aceptación**

- Plan `intermedio`.
- Clave separada bajo `isla-portal`.
- Ningún valor real se lee o imprime.
- Commit local en español; sin push.

## Tarea 11: probar el health interno real

Corrige la Task 13 original.

**Archivos**

- Crear `tests/Feature/SaludInternaTest.php`.
- No modificar `bootstrap/app.php`, `SaludController`, `Salud` ni `SoloPorWireGuard` salvo que el test descubra un defecto real.

**Test completo**

```php
<?php

declare(strict_types=1);

use App\Support\Observabilidad\Salud;

it('responde 200 por WireGuard cuando todas las dependencias están sanas', function (): void {
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);

    $this->mock(Salud::class)
        ->shouldReceive('comprobar')
        ->once()
        ->andReturn([
            'checks' => [
                'base' => Salud::OK,
                'redis' => Salud::OK,
                'registro' => Salud::OK,
                'n8n' => Salud::OK,
                'r2' => Salud::OMITIDO,
                'cola' => Salud::OK,
            ],
            'cola_pendientes' => 0,
        ]);

    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.10'])
        ->getJson('/internal/health')
        ->assertOk()
        ->assertHeader('Cache-Control', 'no-store, private')
        ->assertJsonPath('estado', 'ok');
});

it('responde 503 por WireGuard cuando una dependencia falla', function (): void {
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);

    $this->mock(Salud::class)
        ->shouldReceive('comprobar')
        ->once()
        ->andReturn([
            'checks' => [
                'base' => Salud::OK,
                'redis' => Salud::FALLA,
                'registro' => Salud::OK,
                'n8n' => Salud::OK,
                'r2' => Salud::OMITIDO,
                'cola' => Salud::OK,
            ],
            'cola_pendientes' => 0,
        ]);

    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.10'])
        ->getJson('/internal/health')
        ->assertStatus(503)
        ->assertJsonPath('estado', 'degradado')
        ->assertJsonMissingPath('error');
});

it('responde 404 fuera de WireGuard antes de comprobar dependencias', function (): void {
    config()->set('admin.allowed_cidrs', ['10.77.0.0/24']);

    $this->mock(Salud::class)
        ->shouldNotReceive('comprobar');

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.7'])
        ->getJson('/internal/health')
        ->assertNotFound();
});
```

Si el valor exacto del header añadido por Laravel difiere, afirmar que contiene `no-store`, no cambiar producción para satisfacer una cadena incidental.

**Verificación**

```bash
php artisan test --compact tests/Feature/SaludInternaTest.php
vendor/bin/pint --dirty --format agent
```

Esperado: 3 tests verdes; Pint sin cambios pendientes.

**Criterios de aceptación**

- 200 sano, 503 degradado, 404 fuera de VPN.
- El caso 404 prueba que las dependencias no se consultan.
- La respuesta no filtra hosts, excepciones ni credenciales.
- Commit local en español; sin push.

## Tarea 12: declarar solo variables no secretas

Corrige la Task 14 original.

**Archivos**

- Crear `tests/hefesto-portal-vars.bats`.
- Modificar `group_vars/contabo/vars.yml`.

**Contrato**

Solo:

```yaml
hefesto_portal_zona: "<hostname real ya decidido>"
hefesto_portal_subred_vpn: "10.77.0.0/24"
```

No agregar `<account>`, URLs R2 incompletas, claves ni tokens. El socket pertenece a defaults/vars del role, no debe duplicarse en `group_vars` salvo convención existente comprobada.

**Test completo**

```bash
#!/usr/bin/env bats

bats_require_minimum_version 1.5.0
load ayudante

@test "vars del portal: zona válida y CIDR WireGuard exacto, sin placeholders" {
  R="$RAIZ/group_vars/contabo/vars.yml"

  grep -qE '^hefesto_portal_zona: "[a-z0-9.-]+"$' "$R"
  grep -qx 'hefesto_portal_subred_vpn: "10.77.0.0/24"' "$R"

  run grep -E '<account>|PENDIENTE|TBD|TODO|https?://' "$R"
  [ "$status" -eq 1 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal-vars.bats
```

Esperado: 1 test verde.

**Criterios de aceptación**

- No hay placeholders.
- No hay secretos.
- Commit local en español; sin push.

## Tarea 13: probar generación de secretos sin leerlos

Corrige la Task 15 original.

**Archivos**

- Crear `tests/hefesto-portal-secrets.bats`.
- No abrir ni modificar `secretos.sops.yaml`.
- No tocar `scripts/isla-secretos.sh` si los tests pasan.

**Test completo**

```bash
#!/usr/bin/env bats

bats_require_minimum_version 1.5.0
load ayudante

@test "secretos del portal: falla cerrado sin sops y no imprime material generado" {
  preparar_repo

  PATH="/usr/bin:/bin" run make --no-print-directory isla-secretos ISLA=portal

  [ "$status" -ne 0 ]
  [[ "$output" == *"sops"* || "$output" == *"age"* ]]
  [[ "$output" != *"APP_KEY="* ]]
  [[ "$output" != *"DB_PASSWORD="* ]]
  [[ "$output" != *"DB_ROOT_PASSWORD="* ]]
  [[ "$output" != *"REDIS_PASSWORD="* ]]
}

@test "secretos del portal: los nombres requeridos están declarados sin valores" {
  run rg -n 'APP_KEY|DB_PASSWORD|DB_ROOT_PASSWORD|REDIS_PASSWORD' \
    "$RAIZ/roles/islas" "$RAIZ/docs/islas-hefesto-ejemplo.yml"

  [ "$status" -eq 0 ]
}
```

**Verificación**

```bash
bats tests/hefesto-portal-secrets.bats
```

Esperado: 2 tests verdes.

**Criterios de aceptación**

- No se lee ningún archivo cifrado o descifrado.
- No se imprime ningún valor.
- Commit local en español; sin push.

## Tarea 14: añadir targets operativos al Makefile

Corrige las Tasks 17–19 y el objetivo omitido de carga del anonimizador.

**Archivos**

- Modificar `Makefile`.
- Crear `tests/Feature/MakefileDelPortalTest.php`.

**Contratos**

Crear exactamente:

- `portal-bats`
- `portal-make-smoke`
- `portal-make-backup`
- `portal-make-restore-drill`
- `portal-make-anonimizador-cargar`

El target de carga debe delegar en un script o target existente y exigir una variable de etiqueta; no debe contener `<versión>` ni construir comandos con secretos.

**Test completo**

```php
<?php

declare(strict_types=1);

it('declara todos los targets operativos del Sub-plan B', function (): void {
    $makefile = (string) file_get_contents(base_path('Makefile'));

    foreach ([
        'portal-bats',
        'portal-make-smoke',
        'portal-make-backup',
        'portal-make-restore-drill',
        'portal-make-anonimizador-cargar',
    ] as $target) {
        expect($makefile)->toMatch('/^'.preg_quote($target, '/').':/m');
    }

    expect($makefile)
        ->toContain('bats tests/hefesto-portal')
        ->toContain('--tags hefesto-portal')
        ->toContain('REPO=isla-portal')
        ->toContain('hefesto_portal_restaurar_drill=true')
        ->not->toContain('<versión>');
});

it('los targets operativos no incluyen valores de secretos', function (): void {
    $makefile = (string) file_get_contents(base_path('Makefile'));

    expect($makefile)
        ->not->toMatch('/APP_KEY\s*=/')
        ->not->toMatch('/DB_PASSWORD\s*=/')
        ->not->toMatch('/DB_ROOT_PASSWORD\s*=/')
        ->not->toMatch('/REDIS_PASSWORD\s*=/');
});
```

**Verificación**

```bash
php artisan test --compact tests/Feature/MakefileDelPortalTest.php
make -n portal-bats
make -n portal-make-smoke
make -n portal-make-backup
make -n portal-make-restore-drill
make -n portal-make-anonimizador-cargar ANONIMIZADOR_ETIQUETA=hefesto-anonimizador:prueba
vendor/bin/pint --dirty --format agent
```

Esperado: 2 tests verdes; cada `make -n` imprime comandos sin ejecutarlos.

**Criterios de aceptación**

- Existen los cinco targets prometidos.
- `make -n` no accede a red ni servidor.
- Commit local en español; sin push.

## Tarea 15: documentar el PR y proteger los workflows

Corrige la Task 20 original.

**Archivos**

- Modificar `README-despliegue.md`.
- Crear `tests/Feature/ReadmeDespliegueTest.php`.
- No modificar workflows si los tests pasan.

**Test completo**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

it('documenta el PR y el environment de producción', function (): void {
    $contenido = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($contenido)
        ->toContain('develop')
        ->toContain('main')
        ->toContain('`produccion`')
        ->toContain('DESPLIEGUE_ISLA')
        ->toContain('MIGRAR')
        ->toContain('No hacer push ni merge sin autorización de César');
});

it('los workflows quedan limitados al repositorio, main y produccion', function (string $archivo, string $job): void {
    $workflow = Yaml::parseFile(base_path(".github/workflows/{$archivo}"));
    $configuracion = $workflow['jobs'][$job];

    expect($configuracion['environment'])->toBe('produccion')
        ->and($configuracion['if'])->toContain("github.repository == 'buguenocesar92/hefesto-portal'")
        ->and($configuracion['if'])->toContain("github.ref == 'refs/heads/main'")
        ->and($configuracion['runs-on'])->toContain('isla-portal');
})->with([
    ['desplegar.yml', 'desplegar'],
    ['migrar.yml', 'migrar'],
]);
```

**Verificación**

```bash
php artisan test --compact tests/Feature/ReadmeDespliegueTest.php
vendor/bin/pint --dirty --format agent
```

Esperado: 3 datasets/tests verdes.

**Criterios de aceptación**

- No se usa `yaml_parse_file`.
- Se documenta aprobación humana, pero no se ejecuta `gh pr create`, merge o push.
- Commit local en español; sin push.

## Tarea 16: sellar los dos documentos del Sub-plan B

**Archivos**

- Modificar los dos documentos del Sub-plan B.
- No tocar `docs/superpowers/plans/2026-10-14-pagos-webpay-stripe.md`.

**Cambios obligatorios**

- Corregir Pest 3 → Pest 4.
- Corregir recursos → 6 CPU/9 GiB/4096 pids.
- Incorporar las correcciones de las Tareas 4–15.
- Eliminar `<account>`, `<versión>`, `PENDIENTE`, `TBD`, `TODO`.
- Eliminar toda afirmación de que el entrypoint ejecuta `octane:reload`.
- Explicar que cada arranque crea un proceso Octane nuevo después de regenerar cachés.
- Eliminar instrucciones que pasen tokens por CLI.
- Eliminar la instrucción de abrir con SOPS un archivo no cifrado.
- Mantener la prohibición de push/merge sin autorización.
- Añadir el gate: Tasks 1–21 no empiezan hasta nueva confirmación tras la Tarea 0.

**Test completo**

```bash
#!/usr/bin/env bats

@test "plan sellado: no conserva contradicciones ni placeholders" {
  archivos=(
    docs/superpowers/specs/2026-10-13-portal-isla-design.md
    docs/superpowers/plans/2026-10-13-portal-isla-contabo.md
  )

  run grep -nE 'Pest 3|>= 5 CPU|7 GiB|<account>|<versión>|TBD|TODO|octane:reload en cada arranque' "${archivos[@]}"
  [ "$status" -eq 1 ]

  grep -qF '6 CPU' "${archivos[0]}"
  grep -qF '9 GiB' "${archivos[0]}"
  grep -qF 'Pest 4' "${archivos[1]}"
  grep -qF 'NO comenzar Tasks 1-21 sin nueva confirmación de César' "${archivos[1]}"
}
```

**Verificación**

```bash
bats tests/plan-portal.bats
```

Esperado: 1 test verde.

**Criterios de aceptación**

- Los dos documentos coinciden entre sí y con el código real.
- No quedan instrucciones inseguras o ambiguas.
- Commit local en español; sin push.

## Tarea 17: gates locales completos de `infra-contabo`

**Archivos**

Ninguno, salvo correcciones estrictamente necesarias para poner verdes los tests anteriores.

**Verificación exacta**

```bash
cd ~/Dev/infra-contabo
ansible-lint roles/hefesto-portal/
bats tests/hefesto-portal.bats
bats tests/hefesto-portal-vars.bats
bats tests/hefesto-portal-secrets.bats
bats tests/islas.bats
bats tests/respaldos-rol.bats
make lint
git status --short
```

**Salida esperada**

- Todos los comandos con exit 0.
- Ningún secreto impreso.
- Solo archivos del Sub-plan B modificados.

**Criterios de aceptación**

- Si falla una ruta o interfaz porque el repo vecino difiere del plan, detenerse y avisar.
- No adaptar a ciegas mediante regex débiles.
- Commit local en español; sin push.

## Tarea 18: gates locales completos de `hefesto-portal`

**Archivos**

Ninguno, salvo correcciones estrictamente necesarias para los tests del sub-plan.

**Verificación exacta**

```bash
cd ~/Dev/hefesto-portal
php artisan test --compact tests/Feature/SaludInternaTest.php
php artisan test --compact tests/Feature/MakefileDelPortalTest.php
php artisan test --compact tests/Feature/ReadmeDespliegueTest.php
vendor/bin/pint --dirty --format agent
vendor/bin/phpstan analyse --no-progress --level=8
composer validate
composer audit --no-dev
npm run types:check
npm run test:js
git status --short
```

**Salida esperada**

Todos los comandos con exit 0; PHPStan sin baseline; auditoría sin vulnerabilidades de producción.

**Criterios de aceptación**

- `.env.example` conserva exactamente el cambio previo del usuario.
- El plan de pagos no se incluye en commits del Sub-plan B.
- No hay push ni merge.

## Tarea 19: preparar la operación sin ejecutarla

**Archivos**

- Modificar únicamente `README-despliegue.md` si falta el runbook corregido.

**Contrato**

El runbook debe ordenar:

1. Confirmar Sub-plan A.
2. Aplicar infraestructura.
3. Registrar runner mediante el mecanismo seguro ya existente en `infra-contabo`; nunca token en CLI.
4. Cargar la imagen del anonimizador mediante el target de Tarea 14.
5. Configurar GitHub Environment/variable manualmente.
6. Autorizar push y merge.
7. Ejecutar despliegue.
8. Revisar SQL.
9. Respaldar.
10. Ejecutar workflow manual `Migrar`.
11. Ejecutar smoke.
12. Ejecutar restore drill.

**Test completo**

```php
it('el runbook conserva el orden seguro y no pasa tokens por argumentos', function (): void {
    $runbook = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($runbook)
        ->toContain('Sub-plan A')
        ->toContain('portal-make-anonimizador-cargar')
        ->toContain('portal-make-backup')
        ->toContain('portal-make-smoke')
        ->toContain('portal-make-restore-drill')
        ->toContain('confirmar=MIGRAR')
        ->not->toContain('EXTRA="-e islas_runner_tokens=')
        ->not->toMatch('/TOKEN="<token/');
});
```

**Verificación**

```bash
php artisan test --compact tests/Feature/ReadmeDespliegueTest.php
```

Esperado: suite verde.

**Criterios de aceptación**

- Ningún paso operativo se ejecuta en esta tarea.
- No hay secretos ni placeholders.
- Commit local en español; sin push.

## Tarea 20: punto de control antes de producción

**Archivos**

Ninguno.

**Comprobaciones**

```bash
git -C ~/Dev/infra-contabo status --short
git -C ~/Dev/hefesto-portal status --short
git -C ~/Dev/hefesto-portal log --format='%B' --no-merges -n 30 | grep -i 'Co-Authored-By'
```

El último comando debe producir cero coincidencias.

Notificar a César:

- SHAs locales.
- Resumen de archivos.
- Gates ejecutados.
- Resultado de auditoría.
- Operaciones pendientes en GitHub/Contabo.
- Confirmación de que no hubo push ni merge.

**Criterios de aceptación**

- César autoriza explícitamente cada operación remota.
- Sin autorización, detenerse aquí.

## Tarea 21: runbook operativo ejecutado exclusivamente por César desde Xeon

**Archivos**

Ninguno.

**Operación**

César ejecuta los comandos ya sellados en `README-despliegue.md`. MiniMax no debe sustituir valores, inventar rutas ni ejecutar desde el sandbox.

**Verificaciones obligatorias**

```bash
make check TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo
make apply TAGS=firewall,islas,hefesto-portal SERVIDOR=contabo
make confirmar SERVIDOR=contabo
make portal-make-anonimizador-cargar ANONIMIZADOR_ETIQUETA=<etiqueta_aprobada>
make portal-make-smoke SERVIDOR=contabo
make portal-make-backup SERVIDOR=contabo
make portal-make-restore-drill SERVIDOR=contabo
```

La etiqueta se obtiene de la release aprobada; no se deja literalmente como placeholder en ningún archivo versionado.

**Salida esperada**

- `PLAY RECAP`: `failed=0`.
- Isla `portal`: uid 2101, puerto 18001, subred `10.210.1.0/24`.
- App, worker, scheduler, MariaDB, Redis, ClamAV y anonimizador sanos.
- `/internal/health`: 200 desde WireGuard y 404 fuera.
- Smoke: 4/4.
- Backup: snapshot y dump completados.
- Restore drill: conteo de `tenants` mayor que cero y contenedor efímero eliminado.
- Runner registrado con `self-hosted` e `isla-portal`.
- Ninguna migración aplicada fuera del workflow manual.

**Criterios de aceptación**

- Push y merge solo tras autorización explícita.
- Migración solo tras revisión humana del SQL y backup.
- No se imprimen secretos en terminal, logs o reportes.
- Evidencia operativa guardada sin credenciales ni datos personales.

## Fuera de alcance

- Modificar o descartar el cambio local existente de `.env.example`.
- Incluir `docs/superpowers/plans/2026-10-14-pagos-webpay-stripe.md` en commits de este sub-plan.
- Leer `.env`, archivos de credenciales, llaves, certificados privados o contenido SOPS descifrado.
- Migrar datos desde otra instalación.
- Actualizar Shield a 4.3.
- Cambiar Laravel, Filament, Livewire, Octane, Pest u otras dependencias fuera del cherry-pick aprobado.
- Cambiar el diseño funcional de Filament, Inertia/React o las pantallas revisadas en `docs/v0-pendiente-revision.md`.
- Cambiar `roles/islas`, firewall, Caddy del borde o el esquema de red salvo defecto demostrado y autorización separada.
- Automatizar migraciones de producción.
- Aumentar workers de Octane o recursos del anonimizador sin medición.
- Crear o rotar secretos.
- Push, merge, PR, cambios en GitHub Environments o ejecución contra Contabo sin orden explícita de César.

PLAN_LISTO
