# Plan `islas-runner-off`: IC-10, portal y control sin runner de GitHub (como calify)

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, cuenta personal `buguenocesar92`; zona de seguridad). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-islas-runner-off`, rama `feature/islas-runner-off`, base
`origin/feature/hefesto-desplegar` @ 2c24f92 (PR #66). Todas las rutas son relativas al worktree. Slug: `islas-runner-off`.

Objetivo: las islas `portal` y `control` (datos personales: base del portal, registro de tenants, cobros y credenciales
de n8n) quedan con `runner: false`, igual que `calify`; el rol retira su runner y además borra las credenciales del
runner que quedaron en `~/runner`; ninguna isla con datos personales puede volver a declarar un runner (esquema
`isla-v1` en `make lint`/CI y `validar.yml` en cada `make check/apply`); y queda escrito cómo despliegan desde ahora.

Decisión de César (1-dic-2026, IC-10 aprobado): se quitan los runners de portal y control. Este plan reemplaza al del
30-nov (que conservaba esos runners con `runner: true` y cambiaba la omisión del rol); ese enfoque queda descartado.

## Diagnóstico

Leído en el worktree tras `git merge --ff-only origin/feature/hefesto-desplegar` (2c24f92), el 2026-12-01.

### Por qué esta base y no `origin/main`

- `origin/main` (3f3bf55) todavía declara las islas dentro de `group_vars/contabo/vars.yml` (`islas_lista`). En
  `origin/feature/hefesto-desplegar` (PR #66) las islas viven en `islas/<slug>.yml`, se validan contra
  `schemas/isla-v1.schema.json` (`Makefile:102-105`, `make islas-validar`, dentro de `make lint`) y Ansible las arma desde
  `group_vars/contabo/islas.yml` (`scripts/hefesto-islas-lista.py`). El cambio de IC-10 vive en esos archivos: hacerlo
  sobre main obligaría a rehacerlo al integrar el PR #66.
- La rama ya salía de esa línea (a318168 es ancestro de 2c24f92): el avance fue fast-forward, sin conflictos.
- Consecuencia: este PR se abre contra `feature/hefesto-desplegar` y llega a main con el PR #66.

### El runner de portal y control

- `islas/portal.yml:6-8` e `islas/control.yml:4-6`: no escriben `runner`. El rol lo toma como `true`
  (`isla.runner | default(true)`, `roles/islas/tasks/isla.yml:284`, `:478`, `:484`, `:499`, `:507`, `:559`, `:570`,
  `:583`, `:599`; `roles/islas/tasks/validar.yml:154-155`). Resultado: `actions-runner.service` (`Restart=always`,
  `roles/islas/templates/actions-runner.service.j2`) corre como `isla-portal` / `isla-control` con `DOCKER_HOST` al
  socket rootless de la isla: cualquier job que GitHub le mande lee `~/config/app.env`, entra a `portal-db` /
  `control-db` con `docker exec` y saca la base (auditoría IC-10,
  `~/Dev/reports/personal/auditoria-hefesto-infra-contabo-20261201.md:168-180`).
- `islas/calify.yml:9-11`: `runner: false` con el motivo (auditoría A-2). Es el modelo a copiar.

### Lo que el rol ya hace con `runner: false` (no se reescribe)

- `roles/islas/tasks/isla.yml:281-285` y `:326-329`: no instala ni copia la unidad del runner.
- `:467-478`, `:480-484`, `:487-501`, `:550-559`: no desempaqueta, no mira `.runner`, no registra, no habilita.
- `:564-584`: si la unidad estaba puesta (caso portal/control), la para y la deshabilita (`state: stopped`,
  `enabled: false`).
- `:586-599`: borra el archivo de la unidad (el del home y el preparado por root).
- **Hueco**: `:561-563` deja a propósito `~/runner` entero. Ahí quedan `.runner`, `.credentials` y
  `.credentials_rsaparams`, la identidad del runner ante GitHub: con ellos `~/runner/run.sh` vuelve a escuchar jobs
  sin pedir token. Calify nunca tuvo runner registrado, por eso no le afectó; a portal y control sí. `~/runner/_work`
  **no** se debe borrar: puede ser el directorio del proyecto Compose con el que el runner levantó los contenedores
  vivos (ver riesgos).
- `roles/islas/tasks/isla.yml:161`: `~/runner` (0700) se sigue creando vacío en toda isla. Inocuo; no se toca.

### Lo que falta para que no vuelva a pasar

- `schemas/isla-v1.schema.json:152-154`: `runner` es un booleano libre. `datos_personales` (`:45-87`) existe pero ninguna
  regla lo cruza con `runner`. `allOf` (`:445-509`) es donde van las reglas condicionales.
- `roles/islas/tasks/validar.yml:148-163`: valida tipo y `runner_labels`; nada sobre datos personales.
- `scripts/hefesto-desplegar.sh:337` ya genera toda isla nueva con `runner: false` y `:346-347` con
  `datos_personales.tiene` explícito: el comando no se ve afectado por la regla nueva.
- Portal y control **no** declaran `datos_personales` (son anteriores al campo) y este plan no se los inventa
  (categorías y base de licitud las decide César: fuera de alcance). Por eso la regla del esquema es **de falla
  cerrada**: una isla que no declara `datos_personales: {tiene: false}` se trata como isla con datos personales y tiene
  que escribir `runner: false`.
- En `validar.yml` la regla solo puede ser la explícita (`datos_personales.tiene: true` ⇒ `runner: false` escrito):
  29 archivos de `tests/*.bats` corren `validar.yml` con islas de prueba sin `runner` ni `datos_personales`
  (`grep -l 'tasks/validar.yml\|tareas.yml' tests/*.bats`); la falla cerrada allí los rompería a todos sin agregar
  protección sobre las islas reales, que ya pasan por el esquema en `make lint` y en el CI.

### Tests que el cambio toca

- `tests/islas-runner-opcional.bats:106-117` afirma hoy lo contrario («portal y control sí lo tienen»): se invierte.
- `tests/hefesto-islas.bats:157-164` exige que la lista de islas sea **idéntica** a la de a318168
  (`tests/fixtures/migracion/islas-lista-a318168.json`, que portal y control tienen sin `runner`). Se agrega una
  excepción cerrada: solo `runner: false` en portal y control. El fixture y su sha256 (`:146-155`) **no** se tocan.
- `tests/isla-portal-tunel.bats:15-19`: la diferencia permitida entre `islas/portal.yml` y los ejemplos
  `docs/islas-portal-preparacion-ejemplo.yml` / `docs/islas-portal-corte-ejemplo.yml` no incluye `runner`: los dos
  ejemplos llevan también `runner: false`.
- `tests/hefesto-esquemas.bats:57-69` valida contra `isla-v1` las islas de `islas/` y las tres de
  `docs/islas-hefesto-ejemplo.yml` (portal, control, leadfinder): con la regla nueva las tres del ejemplo llevan
  `runner: false`.
- `tests/hefesto-graduacion.bats:234-240` valida `islas/{portal,control,calify}.yml`: sigue en verde con el cambio.
- Ya fallan en la base y **no** son de este plan: `tests/islas-aislamiento-docker.bats` y `tests/islas-hermes.bats`
  (test de la línea 1461). No se corren en la verificación ni se arreglan aquí.

### Cómo despliegan portal y control sin runner (el mecanismo de calify)

- Calify: `docs/runbook-isla-calify.md:111-133`. El operador, desde el Xeon y por la VPN, entra como `deploy`, y
  **como el usuario de la isla** (`sudo -u isla-<slug>` con `XDG_RUNTIME_DIR` y `DOCKER_HOST` de la isla) trae el
  código a `~/repo` con la llave de despliegue de solo lectura, construye con `APP_REVISION=<sha>` y corre
  `/usr/local/sbin/isla-desplegar <sha>` (`roles/islas/files/isla-desplegar:1-25`): comprueba secretos, firma (o su
  excepción), `pull`, `up -d --wait`, `/readyz`, smoke y vuelta atrás automática.
- No hay CD automático que despliegue: `roles/islas/files/islas-canales:2-4` solo abre un PR de actualización cuando
  cambia el digest firmado; el despliegue lo aplica una persona. La spec de desplegar (§4.3.1) ya prohíbe que un runner
  de CI despliegue.
- Firma: `group_vars/contabo/vars.yml:52-55` (`islas_firma_saltar`) exime a portal, control y calify **hasta el
  2026-12-29** porque construyen su imagen en la isla. Pasada esa fecha `isla-desplegar` falla en `etapa=firma` si
  `hefesto-portal` y `hefesto-registro` no publican su `imagen.yml` firmado.
- Diferencia con calify que importa: `isla-desplegar` usa `--project-directory ~/repo` (`isla-desplegar:34`, `:77`), así
  que sin `name:` en el compose el proyecto se llama `repo`. Con el runner, el proyecto vivo probablemente se llama
  como el checkout del runner (`~/runner/_work/<repo>/<repo>`). Si no coinciden, el primer despliegue a mano levanta
  un segundo stack que choca con el vivo (puertos, `container_name`). El runbook nuevo obliga a mirarlo antes
  (`docker compose ls`).

### No verificable desde el repo (lo confirma César en el servidor o en GitHub)

- Si los runners de portal y control están registrados y vivos hoy (`README.md:1930-1931` lo dejó como pendiente en el
  ensayo).
- Si `hefesto-portal` y `hefesto-registro` tienen workflows con `runs-on: [self-hosted, isla-*]` (despliegue o de
  `pull_request`): tras el corte esos jobs quedan en cola para siempre y hay que deshabilitarlos en esos repos.
- Nombre del proyecto Compose vivo y los valores de `ISLA_COMPOSE_ARCHIVOS` / `ISLA_READYZ_SERVICIOS` de cada isla (salen
  del workflow de despliegue actual de cada repo).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Son tres datos de configuración (`runner: false`), una regla condicional de JSON Schema, un
assert de Ansible y tres rutas más en una tarea existente; un patrón no reduce nada aquí.

## Reglas para el constructor

- No tocar: `tests/fixtures/migracion/islas-lista-a318168.json` (y su sha256), `group_vars/**`, `*.sops.yaml`, la
  omisión `default(true)` del rol, `scripts/hefesto-desplegar.sh`, `.superpowers/minimax/islas-runner-off/traspaso-scaffold.md`.
- No correr nada contra Contabo (`make check/apply`, `ssh`), no descifrar sops, no leer `.env`, no hacer push.
- No anidar `~/bin/carga-segura`: los comandos de verificación del plan ya vienen envueltos en uno (no agregar otro ni envolver `verificar.sh`), y no exportar ni subir ninguna variable `CARGA_MAX_*`.
- Si `git`, `bats`, `yq` o `ansible-playbook` no aparecen: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- Rojo primero: antes de tocar código, cada tarea registra su rojo con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off <N> --rojo '<cmd de la tarea>'`.

## Tarea 1: portal y control con `runner: false`

Archivos: `islas/portal.yml`, `islas/control.yml`, `docs/islas-hefesto-ejemplo.yml`,
`docs/islas-portal-preparacion-ejemplo.yml`, `docs/islas-portal-corte-ejemplo.yml`, `tests/islas-runner-opcional.bats`,
`tests/hefesto-islas.bats`.

1. Test (rojo). En `tests/islas-runner-opcional.bats`, reemplazar el test completo de las líneas 106-117 (desde
   `# --- la isla de calify ---` hasta su `}`) por este texto literal:

```bash
# --- calify, portal y control (IC-10) --------------------------------------------------------------------------------

@test "IC-10: calify, portal y control no tienen runner (runner: false escrito en las tres)" {
  run python3 -I -c '
import sys, yaml
islas = {i["slug"]: i for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]}
for slug in ("calify", "portal", "control"):
    assert islas[slug].get("runner") is False, (slug, islas[slug].get("runner", "omitido = true"))
' "$V"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "IC-10: los ejemplos de docs/ de portal, control y leadfinder tampoco traen runner" {
  run python3 -I - "$RAIZ" <<'PY'
import os, sys, yaml
raiz = sys.argv[1]
malos = []
for doc in ("docs/islas-hefesto-ejemplo.yml", "docs/islas-portal-preparacion-ejemplo.yml",
            "docs/islas-portal-corte-ejemplo.yml", "docs/islas-calify-ejemplo.yml"):
    for isla in yaml.safe_load(open(os.path.join(raiz, doc), encoding="utf-8"))["islas_lista"]:
        if isla.get("runner") is not False:
            malos.append(f"{doc}: {isla['slug']}")
print("\n".join(malos))
sys.exit(1 if malos else 0)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

2. En `tests/hefesto-islas.bats`, reemplazar el cuerpo de las líneas 158-164 del test
   `"migración: islas_lista después (islas-lista y Ansible) es estructuralmente igual a la de a318168"` (desde
   `local fx=` hasta la línea `[ "$(jq -cS . <<<"$output")" = "$(jq -cS . "$fx")" ]`, inclusive) por este texto literal;
   el resto del test (`# Lo que no son islas en vars.yml…` en adelante) queda igual:

```bash
  local fx="$RAIZ/tests/fixtures/migracion/islas-lista-a318168.json"
  # Única diferencia permitida con a318168 (lista cerrada, IC-10 aprobado por César el 1-dic-2026): portal y control
  # escriben runner: false. Se exige el valor y después se quita para comparar todo lo demás.
  local ic10='map(if .slug == "portal" or .slug == "control" then del(.runner) else . end)'
  [ "$("$L" | jq -c '[.[] | select(.slug == "portal" or .slug == "control") | .runner]')" = '[false,false]' ]
  # jq -S ordena las claves de cada objeto y conserva el orden de los arreglos: misma lista, mismo orden de islas,
  # mismos campos, valores y tipos en todos los niveles.
  [ "$("$L" | jq -cS "$ic10")" = "$(jq -cS . "$fx")" ] || { diff <("$L" | jq -S "$ic10") <(jq -S . "$fx"); false; }
  run armada_por_ansible -e "islas_dir=$RAIZ/islas"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '[.[] | select(.slug == "portal" or .slug == "control") | .runner]' <<<"$output")" = '[false,false]' ]
  [ "$(jq -cS "$ic10" <<<"$output")" = "$(jq -cS . "$fx")" ]
```

3. Registrar el rojo (falla el test nuevo de calify/portal/control y el de los ejemplos):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 1 --rojo '~/bin/carga-segura islas-runner-off-t1 -- bats tests/islas-runner-opcional.bats tests/hefesto-islas.bats && yamllint -s islas/portal.yml islas/control.yml docs/islas-hefesto-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'`

4. Código mínimo:
   - `islas/portal.yml`: después de la línea `entrada: borde` (línea 7) insertar:

```yaml
# Sin runner de GitHub (IC-10, aprobado por César el 1-dic-2026): despliega a mano con isla-desplegar, como calify
# (docs/runbook-isla-despliegue-sin-runner.md). Un runner permanente controla el dockerd rootless de la isla y puede
# leer sus secretos y su base.
runner: false
```

   - `islas/control.yml`: el mismo bloque, después de `entrada: borde` (línea 5).
   - `docs/islas-hefesto-ejemplo.yml`: en las islas `portal` (línea 26), `control` (línea 67) y `leadfinder`
     (línea 113), después de su `entrada: borde`, una línea `    runner: false` (4 espacios, mismo nivel que
     `entrada`), precedida por `    # Sin runner de GitHub (IC-10): despliega a mano con isla-desplegar.`
   - `docs/islas-portal-preparacion-ejemplo.yml` y `docs/islas-portal-corte-ejemplo.yml`: después de su
     `entrada:` (línea 11 en los dos) la misma línea `runner: false` con su comentario, a la indentación de `entrada`.
   - Nada más: no tocar `calify.yml` ni el fixture de a318168.

5. Verificación:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 1 '~/bin/carga-segura islas-runner-off-t1 -- bats tests/islas-runner-opcional.bats tests/hefesto-islas.bats && yamllint -s islas/portal.yml islas/control.yml docs/islas-hefesto-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'`

6. Commit: `git commit --only -- islas/portal.yml islas/control.yml docs/islas-hefesto-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml tests/islas-runner-opcional.bats tests/hefesto-islas.bats -m "islas: portal y control sin runner de GitHub (IC-10), como calify"`.

## Tarea 2: una isla con datos personales no puede declarar runner

Archivos: `schemas/isla-v1.schema.json`, `roles/islas/tasks/validar.yml`, `tests/islas-runner-opcional.bats`.

1. Tests (rojo). Agregar al final de `tests/islas-runner-opcional.bats` este texto literal:

```bash
# --- IC-10: datos personales ⇒ sin runner -------------------------------------------------------------------------

ESQ="$RAIZ/scripts/hefesto-esquema.py"
FXI="$RAIZ/tests/fixtures/esquemas/isla-comando.yml"
PII='.datos_personales = {"tiene": true, "categorias": ["contacto"], "base_licitud": "contrato"}'

@test "IC-10 isla-v1: con datos personales, runner: true no pasa (ruta \$.runner)" {
  local f="$BATS_TEST_TMPDIR/pii-con-runner.json"
  yq -o json -I0 '.runner = true' "$FXI" > "$f"
  run "$ESQ" isla-v1 "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [[ "$output" == *"ESQUEMA_INVALIDO isla-v1 $f "'$.runner no cumple const'* ]] || { echo "$output"; false; }
}

@test "IC-10 isla-v1: con datos personales, omitir runner (= true en el rol) no pasa" {
  local f="$BATS_TEST_TMPDIR/pii-sin-runner.json"
  yq -o json -I0 'del(.runner)' "$FXI" > "$f"
  run "$ESQ" isla-v1 "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [[ "$output" == *"ESQUEMA_INVALIDO isla-v1 $f "'$ '"'runner' is a required property"* ]] || { echo "$output"; false; }
}

@test "IC-10 isla-v1: sin declarar datos_personales cuenta como con datos personales (falla cerrada)" {
  local f="$BATS_TEST_TMPDIR/sin-declarar.json"
  yq -o json -I0 'del(.gestion) | del(.datos_personales) | .runner = true' "$FXI" > "$f"
  run "$ESQ" isla-v1 "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  [[ "$output" == *"ESQUEMA_INVALIDO isla-v1 $f "'$.runner no cumple const'* ]] || { echo "$output"; false; }
  yq -o json -I0 'del(.gestion) | del(.datos_personales) | del(.runner)' "$FXI" > "$f"
  run "$ESQ" isla-v1 "$f"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
}

@test "IC-10 isla-v1: con datos personales y runner: false pasa; tiene: false permite runner" {
  local f="$BATS_TEST_TMPDIR/ok.json"
  run "$ESQ" isla-v1 "$FXI"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  yq -o json -I0 '.datos_personales = {"tiene": false} | .runner = true' "$FXI" > "$f"
  run "$ESQ" isla-v1 "$f"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "IC-10 validar: una isla con datos personales y runner escrito u omitido no pasa (ISLAS_RUNNER_PII)" {
  run validar "[$(jq -c "$PII | .runner = true" <<<"$ISLA")]"
  [ "$status" -ne 0 ] || { echo "$output"; false; }
  [[ "$output" == *ISLAS_RUNNER_PII:* ]] || { echo "$output"; false; }
  run validar "[$(jq -c "$PII" <<<"$ISLA")]"
  [ "$status" -ne 0 ] || { echo "$output"; false; }
  [[ "$output" == *ISLAS_RUNNER_PII:* ]] || { echo "$output"; false; }
}

@test "IC-10 validar: con datos personales y runner: false pasa; tiene: false deja el runner" {
  run validar "[$(jq -c "$PII | .runner = false" <<<"$ISLA")]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run validar "[$(jq -c '.datos_personales = {"tiene": false} | .runner = true' <<<"$ISLA")]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "IC-10: toda isla del repo (islas/ y ejemplos de docs/) sin tiene: false declarado escribe runner: false" {
  run python3 -I - "$RAIZ" <<'PY'
import glob, os, sys, yaml
raiz = sys.argv[1]
islas = []
for ruta in sorted(glob.glob(os.path.join(raiz, "islas", "*.yml"))):
    if not os.path.basename(ruta).startswith("_"):
        islas.append((os.path.relpath(ruta, raiz), yaml.safe_load(open(ruta, encoding="utf-8"))))
for doc in ("docs/islas-hefesto-ejemplo.yml", "docs/islas-calify-ejemplo.yml",
            "docs/islas-portal-preparacion-ejemplo.yml", "docs/islas-portal-corte-ejemplo.yml"):
    for isla in yaml.safe_load(open(os.path.join(raiz, doc), encoding="utf-8"))["islas_lista"]:
        islas.append((doc, isla))
assert len(islas) >= 9, f"se esperaban al menos 9 islas, hay {len(islas)}"
malos = []
for origen, isla in islas:
    sin_pii = (isla.get("datos_personales") or {}).get("tiene") is False
    if not sin_pii and isla.get("runner") is not False:
        malos.append(f"{origen}: {isla['slug']} runner={isla.get('runner', 'omitido (= true)')}")
print("\n".join(malos))
sys.exit(1 if malos else 0)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

2. Registrar el rojo (fallan los de esquema y `validar` con runner; el de inventario ya pasa tras la Tarea 1, es la
   red que queda):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 2 --rojo '~/bin/carga-segura islas-runner-off-t2 -- bats tests/islas-runner-opcional.bats && yamllint -s roles/islas/tasks/validar.yml && jq empty schemas/isla-v1.schema.json'`

3. Código mínimo:
   - `schemas/isla-v1.schema.json`: agregar como **tercer** elemento de `allOf` (después del bloque `gestion`, antes del
     `]` de la línea 509) exactamente:

```json
    {
      "$comment": "IC-10: una isla con datos personales (o que no declara datos_personales.tiene: false) no puede tener runner de GitHub: runner va escrito y en false.",
      "if": {
        "required": ["datos_personales"],
        "properties": {
          "datos_personales": {
            "required": ["tiene"],
            "properties": {"tiene": {"const": false}}
          }
        }
      },
      "else": {
        "required": ["runner"],
        "properties": {"runner": {"const": false}}
      }
    }
```

   - `roles/islas/tasks/validar.yml`: después de la tarea `Validar el runner de cada isla (opcional)` (termina en la
     línea 163), agregar exactamente:

```yaml

# IC-10: una isla que declara datos personales no puede tener runner de GitHub (escrito u omitido, que es true): un
# runner permanente corre como la isla, controla su dockerd y lee su app.env y su base. La falla cerrada (sin declarar
# = con datos personales) la exige el esquema isla-v1 sobre islas/*.yml (make lint); aquí solo la declaración explícita,
# porque las islas de prueba de los tests del rol no traen ninguno de los dos campos.
- name: Validar que una isla con datos personales no tenga runner (IC-10)
  ansible.builtin.assert:
    that:
      - not ((isla.datos_personales | default({})).tiene | default(false) | bool) or not (isla.runner | default(true) | bool)
    fail_msg: >-
      ISLAS_RUNNER_PII: la isla {{ isla.slug }} declara datos personales y runner={{ isla.runner | default(true) }}:
      una isla con datos personales despliega con isla-desplegar y lleva runner: false escrito.
    quiet: true
  loop: "{{ islas_lista }}"
  loop_control:
    loop_var: isla
    label: "{{ isla.slug }}"
```

4. Verificación:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 2 '~/bin/carga-segura islas-runner-off-t2 -- bats tests/islas-runner-opcional.bats && yamllint -s roles/islas/tasks/validar.yml && jq empty schemas/isla-v1.schema.json'`

5. Commit: `git commit --only -- schemas/isla-v1.schema.json roles/islas/tasks/validar.yml tests/islas-runner-opcional.bats -m "islas: una isla con datos personales no puede declarar runner de GitHub (IC-10)"`.

## Tarea 3: sin runner, el rol borra también las credenciales de `~/runner`

Archivos: `roles/islas/tasks/isla.yml`, `tests/islas-runner-opcional.bats`.

1. Test (rojo). Agregar al final de `tests/islas-runner-opcional.bats` este texto literal:

```bash
@test "IC-10: sin runner se borran como la isla .runner, .credentials y .credentials_rsaparams; nunca _work ni ~/runner" {
  local t
  t=$(tarea_json roles/islas/tasks/isla.yml "Borrar los archivos del runner")
  run python3 -I - "$t" <<'PY'
import json, sys
t = json.loads(sys.argv[1])
items = {i["ruta"]: i["usuario"] for i in t["loop"]}
for f in (".runner", ".credentials", ".credentials_rsaparams"):
    ruta = "{{ islas_home }}/runner/" + f
    assert items.get(ruta) == "{{ islas_usuario }}", f"{f}: {items.get(ruta)!r}"
# Lo que ya borraba sigue: la unidad del home (como la isla) y la preparada (como root).
assert items.get("{{ islas_home }}/.config/systemd/user/actions-runner.service") == "{{ islas_usuario }}", items
assert items.get("{{ islas_preparado }}/actions-runner.service") == "root", items
# _work puede ser el proyecto Compose de los contenedores vivos; ~/runner lo vuelve a crear el rol.
assert not any("_work" in r for r in items), items
assert not any(r.rstrip("/") == "{{ islas_home }}/runner" for r in items), items
assert t["ansible.builtin.file"]["state"] == "absent", t
assert t["become"] is True and t["become_user"] == "{{ item.usuario }}", t
assert "isla.runner" in t["when"] and "default(true)" in t["when"], t["when"]
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

2. Registrar el rojo:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 3 --rojo '~/bin/carga-segura islas-runner-off-t3 -- bats tests/islas-runner-opcional.bats && yamllint -s roles/islas/tasks/isla.yml'`

3. Código mínimo en `roles/islas/tasks/isla.yml`:
   - Reemplazar el comentario de las líneas 561-563 por:

```yaml
# Una isla sin runner no debe dejar vivo un runner que venga de antes: se para, se deshabilita, se borra su unidad (la
# del home y la preparada por root) y se borran sus credenciales (.runner, .credentials, .credentials_rsaparams): sin
# ellas ~/runner/run.sh no puede volver a escuchar jobs (IC-10). ~/runner/_work NO se borra: puede ser el proyecto
# Compose de los contenedores vivos. Quitar el runner en GitHub (Settings → Actions → Runners) lo hace el dueño.
```

   - En la tarea `Borrar los archivos del runner de la isla (sin runner declarado) — isla {{ isla.slug }}` (líneas
     586-599), agregar al final de su `loop` (después del ítem `islas_preparado`) estas tres entradas, sin cambiar nada
     más de la tarea:

```yaml
    # Credenciales del runner ante GitHub (IC-10): como la isla, que es su dueña.
    - {ruta: "{{ islas_home }}/runner/.runner", usuario: "{{ islas_usuario }}"}
    - {ruta: "{{ islas_home }}/runner/.credentials", usuario: "{{ islas_usuario }}"}
    - {ruta: "{{ islas_home }}/runner/.credentials_rsaparams", usuario: "{{ islas_usuario }}"}
```

4. Verificación:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 3 '~/bin/carga-segura islas-runner-off-t3 -- bats tests/islas-runner-opcional.bats && yamllint -s roles/islas/tasks/isla.yml'`

5. Commit: `git commit --only -- roles/islas/tasks/isla.yml tests/islas-runner-opcional.bats -m "islas: al quitar el runner se borran también sus credenciales en ~/runner (IC-10)"`.

## Tarea 4: runbook del despliegue sin runner y documentación al día

Archivos: `docs/runbook-isla-despliegue-sin-runner.md` (nuevo), `docs/lista-produccion-hefesto.md`, `README.md`,
`tests/islas-runner-opcional.bats`.

1. Test (rojo). Agregar al final de `tests/islas-runner-opcional.bats` este texto literal:

```bash
@test "IC-10 runbook: portal y control despliegan a mano con isla-desplegar, en orden y sin secretos en línea" {
  local rb="$RAIZ/docs/runbook-isla-despliegue-sin-runner.md" paso n anterior=0
  [ -f "$rb" ] || { echo "falta $rb"; false; }
  for paso in 'docker compose ls' 'make check TAGS=islas VIA=vpn' 'make apply TAGS=islas VIA=vpn' \
    'Settings → Actions → Runners' 'sudo -u isla-portal' 'sudo -u isla-control' '/usr/local/sbin/isla-desplegar'; do
    n=$(grep -nF -- "$paso" "$rb" | head -n 1 | cut -d: -f1)
    [ -n "$n" ] || { echo "falta en el runbook: $paso"; false; }
    ((n > anterior)) || { echo "fuera de orden: $paso"; false; }
    anterior=$n
  done
  grep -qF 'islas_firma_saltar' "$rb"
  grep -qF '2026-12-29' "$rb"
  grep -qF 'runs-on' "$rb"
  grep -qF '_work' "$rb"
  grep -qF 'docs/runbook-isla-calify.md' "$rb"
  # Ningún paso pone un token o una clave en la línea de comandos.
  [ "$(grep -cE 'TOKEN=[^ <]|--token [^<]|PGPASSWORD=|MYSQL_PWD=|--password' "$rb")" -eq 0 ]
  # La lista de producción y el README apuntan al runbook y ya no dicen que todas las islas llevan runner.
  grep -qF 'runbook-isla-despliegue-sin-runner.md' "$RAIZ/docs/lista-produccion-hefesto.md"
  grep -qF 'runbook-isla-despliegue-sin-runner.md' "$RAIZ/README.md"
  run grep -nF 'por omisión todas' "$RAIZ/README.md"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
}
```

2. Registrar el rojo:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 4 --rojo '~/bin/carga-segura islas-runner-off-t4 -- bats tests/islas-runner-opcional.bats'`

3. Contenido mínimo de `docs/runbook-isla-despliegue-sin-runner.md` (en español, pasos numerados **en este orden**;
   cada comando del test aparece por primera vez en su paso):
   1. **Antes del corte, en el servidor (por la VPN), como cada isla**: anotar el proyecto Compose vivo con
      `sudo -u isla-portal XDG_RUNTIME_DIR=/run/user/2101 DOCKER_HOST=unix:///run/user/2101/docker.sock docker compose ls`
      (y lo mismo con `isla-control`, uid 2102). Escribirlo así: el comando aparece con `docker compose ls` antes de
      cualquier `make`. Si el proyecto vivo no se llama `repo` ni el compose del repo declara `name:`, el primer
      despliegue a mano levantaría un segundo stack: se resuelve antes (nombre en el compose del repo de la app, o
      bajar el viejo en una ventana decidida por César). Explicar que `~/runner/_work` puede ser ese proyecto y que el
      rol no lo borra.
   2. **En GitHub (César)**: en `buguenocesar92/hefesto-portal` y `buguenocesar92/hefesto-registro`, deshabilitar o
      quitar todo workflow con `runs-on` que apunte a `isla-portal` / `isla-control` (si no, quedan en cola para
      siempre; y ningún workflow de `pull_request` puede volver a apuntar a una isla).
   3. **Aplicar** (por la VPN, tras el merge): `make check TAGS=islas VIA=vpn`, revisar el diff (la unidad
      `actions-runner.service` se para, se deshabilita y se borra; se borran `.runner`, `.credentials` y
      `.credentials_rsaparams`), y `make apply TAGS=islas VIA=vpn`. Comprobar como cada isla que
      `systemctl --user status actions-runner.service` responde «could not be found» y que `ls -A ~/runner` ya no
      muestra esos tres archivos.
   4. **Quitar el runner en GitHub**: Settings → Actions → Runners de cada repo → quitar `<servidor>-isla-portal` /
      `<servidor>-isla-control` (el nombre lo arma el rol: `inventory_hostname ~ '-isla-' ~ slug`,
      `roles/islas/tasks/isla.yml:491`; tras el corte quedan «Offline»). Opcional por CLI con la cuenta personal: listar con
      `gh api repos/<repo>/actions/runners` y borrar con `gh api -X DELETE repos/<repo>/actions/runners/<id>`.
   5. **Desplegar desde ahora (mismo mecanismo que calify, `docs/runbook-isla-calify.md` §6)**: desde el Xeon, por la
      VPN, como la isla (`sudo -u isla-portal XDG_RUNTIME_DIR=/run/user/2101 DOCKER_HOST=unix:///run/user/2101/docker.sock …`,
      e igual `sudo -u isla-control` con 2102): traer el commit a `~/repo` con la llave de despliegue de solo lectura,
      construir con `APP_REVISION=<sha>` y correr
      `cd ~/repo && ISLA_COMPOSE_ARCHIVOS=<compose del repo> ISLA_READYZ_SERVICIOS="<servicios>" /usr/local/sbin/isla-desplegar <sha>`.
      Los valores de `ISLA_COMPOSE_ARCHIVOS` / `ISLA_READYZ_SERVICIOS` se copian del workflow de despliegue que tenía
      cada repo (no se inventan aquí). Salidas de `isla-desplegar` (0/1/2/3/4) como en el runbook de calify; no revierte
      migraciones.
   6. **Firma**: `islas_firma_saltar` (en `group_vars/contabo/vars.yml`) exime a portal y control hasta el
      `2026-12-29`; después `isla-desplegar` exige imagen firmada (`imagen.yml` en cada repo). Sin eso, el despliegue
      falla en `etapa=firma` a partir de esa fecha.
   7. **Vuelta atrás del corte**: `git revert` del commit de `runner: false` + registrar de nuevo con token de un solo
      uso (README, alta de islas). Solo por decisión de César: reabre IC-10.

   - `docs/lista-produccion-hefesto.md`: fila 4.5 (línea 57): agregar al texto «portal y control no llevan runner
     (IC-10): `docs/runbook-isla-despliegue-sin-runner.md`»; fila 4.7 (línea 59): cambiar el comando por
     «`isla-desplegar <sha>` como la isla (`docs/runbook-isla-despliegue-sin-runner.md`)»; fila de la línea 109
     («Despliegue»): «A mano con `isla-desplegar` por la VPN (portal, control y calify, sin runner); runner `isla-<slug>`
     solo en islas sin datos personales».
   - `README.md:1811-1812`: reemplazar «**Solo para las islas con runner** (por omisión todas; `runner: false` la isla se
     despliega a mano …)» por «**Solo para las islas con runner**: una isla con datos personales (o que no declara
     `datos_personales: {tiene: false}`) lleva `runner: false` y se despliega a mano con `isla-desplegar`
     (IC-10; `docs/runbook-isla-despliegue-sin-runner.md`). El esquema `isla-v1` y `validar.yml` lo exigen.» Mantener el
     resto del párrafo.

4. Verificación:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off 4 '~/bin/carga-segura islas-runner-off-t4 -- bats tests/islas-runner-opcional.bats'`

5. Commit: `git commit --only -- docs/runbook-isla-despliegue-sin-runner.md docs/lista-produccion-hefesto.md README.md tests/islas-runner-opcional.bats -m "docs: cómo despliegan portal y control sin runner (IC-10)"`.

## Verificación final

Comprobación puntual y liviana (antes de los tres):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off final '~/bin/carga-segura islas-runner-off-tfinal -- bats tests/islas-runner-opcional.bats'
```

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-runner-off final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.

Lo que antes se corría en local y ahora comprueba el CI del PR (job Tests): las suites `tests/hefesto-islas.bats` (resto), `hefesto-esquemas`, `hefesto-graduacion`, `hefesto-desplegar`, `isla-portal-tunel`, `isla-calify`, `islas`, `islas-entrada`, `documentacion-desfasada` y `estructura`, `make islas-validar`, `yamllint -s .` y `ansible-lint roles/islas`.

(`tests/islas-aislamiento-docker.bats` y `tests/islas-hermes.bats` ya fallan en la base 2c24f92 y quedan fuera.)

## Fuera de alcance

- Aplicar en producción: `make check/apply TAGS=islas VIA=vpn` contra Contabo, quitar los runners en GitHub y
  deshabilitar los workflows con `runs-on: isla-*` en `hefesto-portal` y `hefesto-registro`: lo hace César siguiendo
  el runbook de la Tarea 4, después del merge.
- Declarar `datos_personales` (categorías y base de licitud) en portal, control y calify: lo decide César.
- Cambiar la omisión `isla.runner | default(true)` del rol (plan del 30-nov, descartado): la falla cerrada queda en el
  esquema.
- Lado hefesto-scaffold (workflows `desplegar.yml`/`migrar.yml` con `runs-on: isla-<slug>`):
  `.superpowers/minimax/islas-runner-off/traspaso-scaffold.md`, sin cambios.
- Publicar imágenes firmadas (`imagen.yml`) en `hefesto-portal` y `hefesto-registro` antes del 2026-12-29.
- Arreglar `tests/islas-aislamiento-docker.bats` y `tests/islas-hermes.bats` (fallan en la base).
- Push, PR y merge.

PLAN_LISTO
