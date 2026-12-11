# Plan: registro-panel-reader (R1 de registro) — infra-contabo — r2

> **r2 (2-dic):** La Tarea 1 ya está commiteada (4e51b41). Se acredita con el procedimiento r2: rojo con los archivos de
> implementación de la base y verde en HEAD; nunca se commitea el estado de la base. Archivos de implementación de la
> Tarea 1: `README.md`, `docs/islas-hefesto-ejemplo.yml`, `docs/rotacion-secretos.md`, `islas/control.yml`,
> `islas/portal.yml`, `roles/islas/defaults/main.yml`, `roles/islas/tasks/validar.yml`, `roles/islas/templates/app.env.j2`
> (los tests y `tests/fixtures/esquemas/secretos-prueba.json` se quedan como están en HEAD). Orden: (1) guardar la
> Tarea 2 sin commitear con `git diff -- roles/islas/tasks/validar.yml tests/registro-panel-reader.bats > "$TMPDIR/t2.patch"`
> y `git stash push -- roles/islas/tasks/validar.yml tests/registro-panel-reader.bats`; (2) rojo de la Tarea 1:
> `git checkout 4e51b41~1 -- <archivos de implementación>`, correr la línea `--rojo` de la Tarea 1, y
> `git checkout HEAD -- <los mismos archivos>`; (3) verde de la Tarea 1 en HEAD limpio; (4) `git stash pop`.
> La Tarea 2 está implementada sin commitear en el árbol (`validar.yml` y `tests/registro-panel-reader.bats`) y se
> termina con TDD normal: el test 15 se reescribe como indica la Tarea 2, el rojo se acredita con `validar.yml` de HEAD
> (`git stash push -- roles/islas/tasks/validar.yml`, correr, `git stash pop`) y el verde con todo el árbol; luego commit
> `git commit --only -- roles/islas/tasks/validar.yml tests/registro-panel-reader.bats`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Objetivo: que el login de Postgres `portal_panel_reader` del registro (isla `control`) tenga su secreto en sops con
UNA sola fuente, llegue a la isla `control` (para que el `init` del registro le fije la clave) y a la isla `portal`
(conexión `registry_panel` del portal), con validación que falla cerrado y no permite reutilizar la clave del lector
existente ni la clave de pruebas del portal.

Base: `origin/feature/hefesto-desplegar` (2c24f92). Justificación: `islas/control.yml` e `islas/portal.yml` solo
existen en esa rama (en `origin/main`, 3f3bf55, no hay `islas/`); `origin/main` ya está contenido en ella.

Entidad: Hefesto (cuenta personal `buguenocesar92`). Nada de Graneros.

## Diagnóstico

1. **El pg_hba y el compose del registro NO viven en este repo.** Viven en `buguenocesar92/hefesto-registro`
   (`origin/main` 8b69ea3): `isla-control/db/pg_hba.conf:20-23`, `isla-control/docker-compose.prod.yml` (servicios
   `db`, `init`, `pgproxy`) e `isla-control/init/control-init.sh`. infra-contabo solo declara la isla
   (`islas/control.yml`) y escribe su `app.env` desde sops (`roles/islas/templates/app.env.j2:16-19,50-53`). Por eso
   la parte de pg_hba/compose/init va como **pedido a dev-64** (sección al final), con su test.
2. **pg_hba no puede filtrar por IP para este login, por diseño.** El portal llega por `pgproxy` (HAProxy, uid 99) que
   entra a Postgres por el **socket unix** (`isla-control/pgproxy/haproxy.cfg`, `backend registro`): en pg_hba esas
   conexiones son `local`, sin dirección. La restricción de red ya está en el host: `islas/control.yml:15`
   `acceso: {portal: [postgres, interno]}` + `puertos.postgres` sin dominio (`islas/control.yml:12`) → ufw
   (cadena ISLAS-SALIDA, rol firewall) solo deja llegar a la isla `portal` a 172.31.251.1:18004. La regla mínima de
   pg_hba es entonces `local hefesto_registry portal_panel_reader scram-sha-256` (solo esa base, solo SCRAM, solo
   socket), antes del `local all all reject`; la regla `host all all all scram-sha-256` solo la alcanza la red
   interna `datos` (n8n), no el puerto publicado. El test de red vive aquí (acceso solo `portal`) y el de pg_hba en
   hefesto-registro.
3. **Consumidor:** el panel del portal (hefesto-portal, dev-cc, opción a de César): conexión aparte
   `registry_panel` con `REGISTRY_PANEL_USERNAME` (por omisión `portal_panel_reader`) y `REGISTRY_PANEL_PASSWORD`
   (sin omisión); host/puerto/base/sslmode compartidos con `REGISTRY_*`. Sin clave el portal arranca y el panel
   lista vacío; en producción no arranca si `REGISTRY_PANEL_USERNAME == REGISTRY_USERNAME` (por omisión
   `portal_reader`, `config/database.php:36` de hefesto-portal) ni con la clave `portal_panel_reader_dev`.
4. **Mecanismo de secretos del portal: `compartidos` → `.env`**, no `secretos_archivos` (`islas/portal.yml:33-36`;
   `secretos_archivos` solo lo usa calify, `islas/calify.yml:49`). Se sigue ese: `islas_secretos_compartidos.<nombre>`
   en `group_vars/contabo/secretos.sops.yaml:54-55` (hoy `pg_portal_reader`, `pg_n8n_writer`), resuelto en
   `app.env.j2:17-19`. Nombre nuevo: **`pg_portal_panel_reader`**.
   - control: `REGISTRO_PORTAL_PANEL_READER_PASSWORD: pg_portal_panel_reader` (la lee el `init` del registro).
   - portal: `REGISTRY_PANEL_PASSWORD: pg_portal_panel_reader` (compartidos) y `REGISTRY_PANEL_USERNAME:
     portal_panel_reader` (en `env`, no es secreto; explícito para poder validarlo).
5. **Qué pasa mientras César no carga el secreto: OPCIONAL (decisión del coordinador, 1-dic).** Hoy
   `roles/islas/tasks/validar.yml:635-653` («Exigir los secretos compartidos de cada isla en sops») falla ante
   cualquier compartido ausente y es global: bloquearía el `make apply` de TODAS las islas (calify y portal tienen
   despliegues pendientes). Y `app.env.j2:18` indexa `islas_secretos_compartidos[nombre]` sin `default`: con el nombre
   ausente el render revienta. Como el portal arranca con la clave vacía (panel vacío) y el registro deja el rol
   `NOLOGIN PASSWORD NULL` con la variable vacía (patrón `login_sql` de `control-init.sh`), el secreto es opcional:
   - nueva lista en `roles/islas/defaults/main.yml`: `islas_compartidos_opcionales: [pg_portal_panel_reader]`
     (nombres de `islas_secretos_compartidos` que pueden faltar; es la única entrada y un test lo fija);
   - `validar.yml:635`: `islas_faltan` excluye los opcionales; una tarea `ansible.builtin.debug` nueva emite un AVISO
     visible por isla con el comando exacto (`make isla-secretos COMPARTIDO="pg_portal_panel_reader" SERVIDOR=<servidor>`);
   - `app.env.j2:18`: un nombre opcional ausente se escribe vacío (`''`); los obligatorios siguen indexados estricto;
   - si el secreto ESTÁ, rigen todas las reglas de la Tarea 2 (largo mínimo, no repetir `pg_portal_reader`, no la de
     pruebas) y fallan cerrado.
   El esquema `schemas/isla-v1.schema.json` no cambia (no hay campo nuevo por isla).
6. **Fixtures:** `tests/fixtures/esquemas/secretos-prueba.json:35-40` suma el valor (camino feliz con clave). Los
   tests que arman los compartidos a mano (`tests/isla-calify.bats:292-293`, `tests/islas.bats:620,845`) NO necesitan
   cambio porque el secreto es opcional; sí `tests/islas.bats:633-634` (JSON exacto de compartidos del portal del
   ejemplo de docs).
7. **Línea base de secretos** (`tests/multi-servidor.bats:13`, `BASE_SECRETOS=f70fc0a`): cuando César agregue la
   clave en sops, ese test exige mover la línea base con su aprobación. Fuera de alcance de este carril; se avisa.
8. Docs que nombran los compartidos: `README.md:1709,1718,1743`, `docs/islas-hefesto-ejemplo.yml:10,46-49,87-89`,
   `docs/rotacion-secretos.md:43,70`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es una entrada más de datos declarativos (`compartidos`/`env`) sobre un mecanismo existente y
una regla de validación de Ansible; un patrón agregaría indirección sin un segundo caso que la justifique.

## Reglas para el constructor

- No leer `.env`, no descifrar sops, no editar `group_vars/contabo/secretos.sops.yaml`, nada contra Contabo, no push.
- Cada comando de test va envuelto UNA vez en `~/bin/carga-segura <slug>-t<N> -- …` (el constructor no corre dentro de carga-segura; nunca anidar), sin subir `CARGA_MAX_*` (ni exportarlo, ni en
  `verificacion.txt`).
- No tocar `tests/multi-servidor.bats` (línea base de secretos) ni la skill del arquitecto.
- Ningún mensaje de error puede imprimir el valor de un secreto (solo nombres).
- Commits locales por tarea con `git commit --only -- <rutas>`, en español, sin atribución a IA.

## Tarea 1: declarar `pg_portal_panel_reader` (opcional) en control y portal (una sola fuente)

Archivos:
- `roles/islas/defaults/main.yml`, junto al comentario de `islas_secretos_compartidos` (línea ~37):
  `islas_compartidos_opcionales: [pg_portal_panel_reader]` con comentario: puede faltar en sops; falta = AVISO en
  validar y variable vacía en el `.env` (portal: panel vacío; registro: rol NOLOGIN). Si está, se valida.
- `roles/islas/tasks/validar.yml:645`: `islas_faltan` pasa a
  `islas_nombres | difference(islas_fuente.keys() | list) | difference(islas_compartidos_opcionales)`. Tarea nueva
  después, `ansible.builtin.debug` en bucle sobre `islas_lista` (mismo `loop_control`), `when` hay opcionales de esa
  isla ausentes, `msg`: `AVISO isla {{ isla.slug }}: falta en sops el secreto opcional [<nombres>]; la variable queda
  vacía. Generarlo con: make isla-secretos COMPARTIDO="<nombres>" SERVIDOR=<servidor>.` Nunca un valor.
- `roles/islas/templates/app.env.j2:18`: `{variable: (islas_secretos_compartidos.get(nombre, '') if nombre in
  islas_compartidos_opcionales else islas_secretos_compartidos[nombre])}`.
- `islas/control.yml`: en `compartidos`, agregar `REGISTRO_PORTAL_PANEL_READER_PASSWORD: pg_portal_panel_reader` con
  un comentario de una línea: rol `portal_panel_reader` del registro (lo crea la migración 0022_portal_panel_reader.sql de hefesto-registro; `init` le fija la
  clave; vacía = NOLOGIN).
- `islas/portal.yml`: en `env`, `REGISTRY_PANEL_USERNAME: portal_panel_reader`; en `compartidos`,
  `REGISTRY_PANEL_PASSWORD: pg_portal_panel_reader` (comentario: conexión `registry_panel` del panel; tiene que ser
  distinta de `REGISTRY_USERNAME`/`pg_portal_reader`).
- `tests/fixtures/esquemas/secretos-prueba.json`: `"pg_portal_panel_reader": "e-xxxxxxxxxxxxxxxxxxxxxxxx"`.
- `docs/islas-hefesto-ejemplo.yml`: las mismas tres entradas en portal y control del ejemplo, y
  `pg_portal_panel_reader` en el `make isla-secretos COMPARTIDO=…` de la línea 10 (marcado «opcional»). Ajustar
  `tests/islas.bats:633-634` (el JSON exacto de compartidos del portal pasa a incluir
  `"REGISTRY_PANEL_PASSWORD":"pg_portal_panel_reader"`; `jq -c` respeta el orden del YAML: ponerla al final del mapa
  en el ejemplo y al final del JSON esperado). `tests/isla-calify.bats` y `tests/islas.bats:620,845` NO se tocan:
  tienen que seguir pasando sin el secreto (prueba de que es opcional).
- `README.md` (1709-1718 y 1743) y `docs/rotacion-secretos.md` (fila nueva junto a la 43, misma forma: ruta
  `islas_secretos_compartidos.pg_portal_panel_reader`, consumidores control `REGISTRO_PORTAL_PANEL_READER_PASSWORD`
  y portal `REGISTRY_PANEL_PASSWORD`, frecuencia «NO VERIFICADO (sin periodicidad en el repo)», rotación: nuevo valor
  con `make isla-secretos COMPARTIDO=pg_portal_panel_reader` tras borrar la clave → apply → `up` de control (init fija
  la clave) → redeploy del portal).

Test nuevo, archivo `tests/registro-panel-reader.bats` (completo; la Tarea 2 le agrega tests al final):

```bash
#!/usr/bin/env bats
# registro-panel-reader: login `portal_panel_reader` del registro (isla control) para el panel del portal.
# Una sola fuente en sops (islas_secretos_compartidos.pg_portal_panel_reader); el pg_hba vive en hefesto-registro.
bats_require_minimum_version 1.5.0
load ayudante

FX="$RAIZ/tests/fixtures/esquemas/secretos-prueba.json"
L="$RAIZ/scripts/hefesto-islas-lista.py"

lista_real() { INFRA_REPO="$RAIZ" "$L"; }
isla_real() { lista_real | jq -c --arg s "$1" '.[] | select(.slug == $s)'; }

# validar_real [-e …]: validar.yml del rol islas con las islas reales (islas/*.yml) y los secretos de prueba.
# Los -e que siguen pisan claves enteras (p. ej. islas_secretos_compartidos o islas_lista).
validar_real() {
  ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$RAIZ/roles/islas/tasks/validar.yml" \
    -e "@$RAIZ/roles/islas/defaults/main.yml" -e "@$(vars_contabo)" -e islas_activo=true -e "@$FX" "$@" </dev/null 2>&1
}

# env_de <slug> [-e …]: el app.env que el rol escribiría para esa isla real, con los secretos de prueba (los -e
# extra pisan, p. ej. islas_secretos_compartidos sin el opcional).
env_de() {
  local slug=$1 isla
  shift
  isla=$(isla_real "$slug")
  renderizar "$RAIZ/roles/islas/templates/app.env.j2" "$BATS_TEST_TMPDIR/$slug.env" \
    -e "@$RAIZ/roles/islas/defaults/main.yml" -e "@$RAIZ/roles/islas/vars/main.yml" -e "@$(vars_contabo)" \
    -e "@$FX" -e "{\"isla\": $isla}" -e islas_home=/srv/islas/x -e islas_octeto=1 "$@" >/dev/null
  cat "$BATS_TEST_TMPDIR/$slug.env"
}

SIN_PANEL=$(jq -c '{islas_secretos_compartidos: (.islas_secretos_compartidos | del(.pg_portal_panel_reader))}' "$FX")

@test "panel-reader: control y portal toman pg_portal_panel_reader de UNA fuente; distinto del lector del portal" {
  control=$(isla_real control)
  portal=$(isla_real portal)
  [ "$(jq -r '.compartidos.REGISTRO_PORTAL_PANEL_READER_PASSWORD' <<<"$control")" = pg_portal_panel_reader ]
  [ "$(jq -r '.compartidos.REGISTRY_PANEL_PASSWORD' <<<"$portal")" = pg_portal_panel_reader ]
  [ "$(jq -r '.env.REGISTRY_PANEL_USERNAME' <<<"$portal")" = portal_panel_reader ]
  # El lector existente sigue con su propia fuente: nunca la misma variable de sops para los dos logins.
  [ "$(jq -r '.compartidos.REGISTRY_PASSWORD' <<<"$portal")" = pg_portal_reader ]
  [ "$(jq -r '.compartidos.REGISTRO_PORTAL_READER_PASSWORD' <<<"$control")" = pg_portal_reader ]
  # Ni archivo ni secreto propio: solo compartidos (una fuente).
  [ "$(jq -r '.secretos_archivos // {} | length' <<<"$portal")" -eq 0 ]
  [ "$(jq -r '(.env.REGISTRY_PANEL_PASSWORD // "no") ' <<<"$portal")" = no ]
}

@test "panel-reader: al Postgres publicado de control solo entra la isla portal (pg_hba no ve IP: el filtro es ufw)" {
  control=$(isla_real control)
  # puertos.postgres sin dominio ni solo_vpn: el borde no lo sirve; solo `acceso`.
  [ "$(jq -c '.puertos.postgres' <<<"$control")" = '{"puerto":18004}' ]
  # Exactamente una isla con postgres en acceso, y es portal.
  [ "$(jq -c '[.acceso | to_entries[] | select(.value | index("postgres")) | .key]' <<<"$control")" = '["portal"]' ]
  # Y ninguna otra isla de la lista se abre a sí misma el postgres de control por otra vía.
  [ "$(lista_real | jq -c '[.[] | select(.slug != "control") | .acceso // {} | to_entries[]
      | select(.value | index("postgres"))] | length')" -eq 0 ]
}

@test "panel-reader: los app.env de control y portal llevan la clave del panel desde la misma fuente" {
  valor=$(jq -r '.islas_secretos_compartidos.pg_portal_panel_reader' "$FX")
  [ -n "$valor" ] && [ "$valor" != null ]
  run env_de control
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF "REGISTRO_PORTAL_PANEL_READER_PASSWORD='$valor'" <<<"$output"
  run env_de portal
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF "REGISTRY_PANEL_PASSWORD='$valor'" <<<"$output"
  grep -qxF "REGISTRY_PANEL_USERNAME='portal_panel_reader'" <<<"$output"
}

@test "panel-reader: el único compartido opcional es pg_portal_panel_reader" {
  run python3 -I -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))["islas_compartidos_opcionales"]))' \
    "$RAIZ/roles/islas/defaults/main.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = '["pg_portal_panel_reader"]' ]
}

@test "panel-reader: sin pg_portal_panel_reader en sops la validación PASA con un aviso y el comando exacto" {
  run validar_real -e "$SIN_PANEL"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *"AVISO isla portal: falta en sops el secreto opcional [pg_portal_panel_reader]"* ]]
  [[ "$output" == *"AVISO isla control: falta en sops el secreto opcional [pg_portal_panel_reader]"* ]]
  [[ "$output" == *'make isla-secretos COMPARTIDO="pg_portal_panel_reader"'* ]]
  # Solo nombres: ningún valor de prueba aparece en la salida.
  [[ "$output" != *"$(jq -r '.islas_secretos_compartidos.pg_portal_reader' "$FX")"* ]]
}

@test "panel-reader: sin el secreto, control y portal reciben la variable VACÍA (portal: panel vacío; registro: NOLOGIN)" {
  run env_de control -e "$SIN_PANEL"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF "REGISTRO_PORTAL_PANEL_READER_PASSWORD=''" <<<"$output"
  run env_de portal -e "$SIN_PANEL"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF "REGISTRY_PANEL_PASSWORD=''" <<<"$output"
  grep -qxF "REGISTRY_PANEL_USERNAME='portal_panel_reader'" <<<"$output"
}

@test "panel-reader: lo opcional no afloja a los obligatorios: sin hmac_portal_n8n sigue fallando cerrado" {
  comp=$(jq -c '.islas_secretos_compartidos | del(.hmac_portal_n8n) | del(.pg_portal_panel_reader)' "$FX")
  run validar_real -e "{\"islas_secretos_compartidos\": $comp}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"faltan [hmac_portal_n8n]"* ]]
  [[ "$output" != *"faltan [hmac_portal_n8n, pg_portal_panel_reader]"* ]]
}

@test "panel-reader: con todo en sops las islas reales pasan la validación" {
  run validar_real
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

Rojo esperado: antes del cambio fallan «toman pg_portal_panel_reader de UNA fuente», «llevan la clave del panel»,
«el único compartido opcional», «PASA con un aviso» y «reciben la variable VACÍA». «solo entra la isla portal», «no
afloja a los obligatorios» y «con todo en sops» ya pasan (candados del estado actual).

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 1 --rojo '~/bin/carga-segura registro-panel-reader-t1 -- bats tests/registro-panel-reader.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 1 '~/bin/carga-segura registro-panel-reader-t1 -- bats tests/registro-panel-reader.bats'
```

Criterio de regresión de las demás suites (`tests/islas.bats`, `tests/isla-calify.bats`, `tests/hefesto-islas.bats`, `tests/hefesto-desplegar.bats`, filtros «compartido|ejemplo de Hefesto|hefesto-studio.cl|plantilla .env|pasan juntas|la lista armada pasa»): lo comprueba el CI del PR (job Tests).

## Tarea 2: validación — usuario del panel distinto del lector y clave no reutilizada ni de pruebas

En `roles/islas/tasks/validar.yml`, justo después de «Exigir los secretos compartidos de cada isla en sops»
(línea 635), una tarea nueva `ansible.builtin.fail` en bucle sobre `islas_lista` (misma forma y `loop_control` que la
anterior) que, **solo para islas con `env.REGISTRY_PANEL_USERNAME` definido o con `pg_portal_panel_reader` entre los
valores de `compartidos`**, falla si:

1. `env.REGISTRY_PANEL_USERNAME | default('portal_panel_reader')` es igual a
   `env.REGISTRY_USERNAME | default('portal_reader')` → mensaje que contenga
   `REGISTRY_PANEL_USERNAME no puede ser el mismo login que REGISTRY_USERNAME`.
Las reglas 2 a 4 rigen SOLO si `pg_portal_panel_reader` está en sops (si falta, ya avisó la Tarea 1 y no se
falla). Presente pero vacío cuenta como presente (falla la 4).

2. `islas_secretos_compartidos.pg_portal_panel_reader` es igual a
   `islas_secretos_compartidos.pg_portal_reader` → mensaje que contenga
   `pg_portal_panel_reader no puede repetir la clave de pg_portal_reader`.
3. `islas_secretos_compartidos.pg_portal_panel_reader` es `portal_panel_reader_dev` (la clave de pruebas del
   portal) → mensaje que contenga `pg_portal_panel_reader es la clave de pruebas del portal`.
4. `islas_secretos_compartidos.pg_portal_panel_reader | string | length < 24` (mismo mínimo que `clave_valida` de
   `control-init.sh`; `isla-secretos.sh` genera 48) → mensaje que contenga
   `pg_portal_panel_reader tiene que tener 24+ caracteres`.

El mensaje empieza por `Isla {{ isla.slug }}:` y termina con
`Regenerar: borrar la clave con sops y make isla-secretos COMPARTIDO="pg_portal_panel_reader" SERVIDOR=<servidor>.`
Nunca interpola un valor de secreto. La comparación tolera que `islas_secretos_compartidos` no sea un mapping (mismo
truco `islas_fuente_cruda`/`islas_fuente` de la tarea anterior). Comentario de dos líneas arriba: por qué (el portal
ya se niega a arrancar así en producción; aquí se corta antes de escribir el `.env`).

Tests: agregar al FINAL de `tests/registro-panel-reader.bats`:

```bash
@test "panel-reader: la clave del panel no puede repetir la del lector del portal (sin mostrar valores)" {
  comp=$(jq -c '.islas_secretos_compartidos | .pg_portal_panel_reader = .pg_portal_reader' "$FX")
  run validar_real -e "{\"islas_secretos_compartidos\": $comp}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"pg_portal_panel_reader no puede repetir la clave de pg_portal_reader"* ]]
  [[ "$output" == *'make isla-secretos COMPARTIDO="pg_portal_panel_reader"'* ]]
  [[ "$output" != *"$(jq -r '.islas_secretos_compartidos.pg_portal_reader' "$FX")"* ]]
}

@test "panel-reader: la clave de pruebas del portal (portal_panel_reader_dev) no pasa" {
  comp=$(jq -c '.islas_secretos_compartidos | .pg_portal_panel_reader = "portal_panel_reader_dev"' "$FX")
  run validar_real -e "{\"islas_secretos_compartidos\": $comp}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"pg_portal_panel_reader es la clave de pruebas del portal"* ]]
}

@test "panel-reader: con el secreto presente pero corto o vacío, falla cerrado (largo mínimo 24)" {
  for v in "corta-de-23-caracteres!" ""; do
    comp=$(jq -c --arg v "$v" '.islas_secretos_compartidos | .pg_portal_panel_reader = $v' "$FX")
    run validar_real -e "{\"islas_secretos_compartidos\": $comp}"
    [ "$status" -ne 0 ] || { echo "pasó con largo ${#v}"; false; }
    [[ "$output" == *"pg_portal_panel_reader tiene que tener 24+ caracteres"* ]]
  done
  # 24 exactos, distinta de las demás: pasa.
  comp=$(jq -c '.islas_secretos_compartidos | .pg_portal_panel_reader = "panelpanelpanelpanel1234"' "$FX")
  run validar_real -e "{\"islas_secretos_compartidos\": $comp}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "panel-reader: REGISTRY_PANEL_USERNAME igual a REGISTRY_USERNAME (explícito o por omisión) no pasa" {
  # Igual al valor por omisión del portal (portal_reader).
  lista=$(lista_real | jq -c 'map(if .slug == "portal" then .env.REGISTRY_PANEL_USERNAME = "portal_reader" else . end)')
  run validar_real -e "{\"islas_lista\": $lista}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"REGISTRY_PANEL_USERNAME no puede ser el mismo login que REGISTRY_USERNAME"* ]]
  # Igual a un REGISTRY_USERNAME explícito.
  lista=$(lista_real | jq -c 'map(if .slug == "portal"
    then .env.REGISTRY_USERNAME = "lector_x" | .env.REGISTRY_PANEL_USERNAME = "lector_x" else . end)')
  run validar_real -e "{\"islas_lista\": $lista}"
  [ "$status" -ne 0 ]
  [[ "$output" == *"REGISTRY_PANEL_USERNAME no puede ser el mismo login que REGISTRY_USERNAME"* ]]
  # Distintos: pasa.
  lista=$(lista_real | jq -c 'map(if .slug == "portal"
    then .env.REGISTRY_USERNAME = "lector_x" | .env.REGISTRY_PANEL_USERNAME = "panel_x" else . end)')
  run validar_real -e "{\"islas_lista\": $lista}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "panel-reader: una isla sin panel (calify) no se ve afectada por la regla" {
  lista=$(lista_real | jq -c '[.[] | select(.slug == "calify")]')
  comp=$(jq -c '.islas_secretos_compartidos | .pg_portal_panel_reader = .pg_portal_reader' "$FX")
  # Stub (decisión del coordinador, 2-dic): con solo calify, las validaciones globales que nombran a portal y control
  # (islas_firma_saltar, validar.yml ~65) y los sitios del borde (validar.yml ~397) fallarían antes de llegar a la regla.
  # Se pisan con los valores por omisión del rol (roles/islas/defaults/main.yml), no con lógica real.
  stub='{"islas_firma_saltar": {}, "islas_sitios_activo": false, "islas_sitios_redirecciones": [], "islas_sitios_coolify": [], "islas_sitios_islas": [], "islas_sitios_reservados": [], "islas_sitios_comodin": ""}'
  run validar_real -e "{\"islas_lista\": $lista}" -e "{\"islas_secretos_compartidos\": $comp}" -e "$stub"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

```

Nota (r2): el test 15 original reducía `islas_lista` a solo calify y fallaba por validaciones globales ajenas a esta
tarea (`islas_firma_saltar` nombra `portal` y `control`, `validar.yml:65`; sitios del borde de `vars_contabo`,
`validar.yml:397`). Decisión del coordinador (2-dic): se mantiene solo calify y se aísla con un stub de
`islas_firma_saltar` y de los `islas_sitios_*` con los valores por omisión del rol, no con lógica real. Si con el stub
aparece otra validación global que nombre portal o control, NO amplíes el stub por tu cuenta: escribe bloqueo.md y
PARA. Este texto del test 15 es el único que sustituye al del plan original; los demás quedan idénticos.

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 2 --rojo '~/bin/carga-segura registro-panel-reader-t2 -- bats --filter "repetir la del lector|clave de pruebas|corto o vacío|REGISTRY_PANEL_USERNAME igual" tests/registro-panel-reader.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 2 '~/bin/carga-segura registro-panel-reader-t2 -- bats tests/registro-panel-reader.bats'
```

Criterio de regresión de `tests/islas.bats`, `tests/isla-calify.bats` y `tests/hefesto-islas.bats` (filtros «validar:|compartido|pasan juntas|la lista armada pasa»): lo comprueba el CI del PR (job Tests).

## Verificación final

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 final '~/bin/carga-segura registro-panel-reader-tfinal -- bats tests/registro-panel-reader.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-panel-reader-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- Se conserva antes de los tres la comprobación puntual de `tests/registro-panel-reader.bats`; la regresión de `tests/islas.bats`, `tests/isla-calify.bats`, `tests/hefesto-islas.bats` y `tests/hefesto-desplegar.bats` la comprueba el CI del PR (job Tests).

(`tests/multi-servidor.bats` no se corre en este carril: compara contra la línea base de secretos y este carril no
toca sops.)

## Pedido a dev-64 (hefesto-registro, migración 0022, rama feature/panel-reader) — no lo hace este carril

Contrato de nombres: rol `portal_panel_reader`; variable de entorno de la isla control
`REGISTRO_PORTAL_PANEL_READER_PASSWORD` (sale de sops `islas_secretos_compartidos.pg_portal_panel_reader`).

1. **Migración `0022_portal_panel_reader.sql`** (se aplica después de la 0020; la 0021 es mora):
   `CREATE ROLE portal_panel_reader NOLOGIN` si no existe, atributos
   `NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS NOREPLICATION`, y SOLO `SELECT` sobre su vista propia de mínimo
   privilegio (nombre tentativo `v_panel_tenants`) más el `USAGE` del esquema que la contiene: nada sobre tablas base
   ni `v_portal_*`, sin heredar de `portal_reader` ni ser miembro de `registry_admin`. La migración no fija clave.
2. **`isla-control/db/pg_hba.conf`**: nueva línea, ANTES de `local all all reject`:
   `local   hefesto_registry  portal_panel_reader     scram-sha-256`. Nada de `host` para este rol.
3. **`tests/isla/10_compose.bats:152-161`**: la lista exacta de reglas efectivas pasa a ser
   `local all postgres peer` / `local hefesto_registry portal_reader scram-sha-256` /
   `local hefesto_registry portal_panel_reader scram-sha-256` / `local all all reject` /
   `host all all all scram-sha-256`. Como compara la lista completa, falla si el rol aparece con otro método
   (md5/password/trust), otra base, `all`, o en una línea `host` (otra red). Agregar además:
   `[ "$(grep -Ev '^[[:space:]]*(#|$)' "$ISLA_DIR/db/pg_hba.conf" | tr -s ' \t' ' ' | grep -c 'portal_panel_reader')" -eq 1 ]`.
4. **`tests/isla/20_arranque.bats:123-137`**: `portal_panel_reader` entra por el puerto publicado a
   `hefesto_registry` con su clave, y es rechazado (`pg_hba.conf rejects connection`) a `n8n` y a `postgres`.
5. **`docker-compose.prod.yml`** servicio `init`:
   `REGISTRO_PORTAL_PANEL_READER_PASSWORD: ${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}` (opcional, como
   `REGISTRO_OPS_READER_PASSWORD`).
6. **`init/control-init.sh`**: `portal_panel_reader` en `RESERVADOS`, en los dos `unnest(ARRAY[…])`, en
   `clave_valida REGISTRO_PORTAL_PANEL_READER_PASSWORD 0 || true`, `login_sql portal_panel_reader
   REGISTRO_PORTAL_PANEL_READER_PASSWORD` y en `GRANT CONNECT ON DATABASE :"registro_db"`. Vacía = `NOLOGIN PASSWORD
   NULL` (falla cerrado: el panel lista vacío, la isla arranca). Rechazar en init la clave igual a
   `REGISTRO_PORTAL_READER_PASSWORD` y la de pruebas `portal_panel_reader_dev`.
7. **`produccion.env.example`**: la variable vacía, en «Secretos compartidos», con su origen.

Orden de despliegue acordado: portal primero, luego la 0022. Este carril (infra) puede aplicarse antes que ambos y
antes de que César genere el secreto: falta = aviso y variable vacía (Diagnóstico 5).

## Fuera de alcance

- Crear el rol `portal_panel_reader` y sus GRANT y su vista `v_panel_tenants` (migración 0022 de dev-64, hefesto-registro).
- pg_hba, compose, `control-init.sh` y sus tests en hefesto-registro (pedido a dev-64, arriba).
- Cargar el secreto: César corre `make isla-secretos COMPARTIDO=pg_portal_panel_reader SERVIDOR=contabo` y, con su
  aprobación, mueve `BASE_SECRETOS` en `tests/multi-servidor.bats`.
- Aplicar en producción (`make apply`, `up` de control, redeploy del portal), push y PR.
- `REGISTRY_SSLMODE`: el portal usa `verify-full` por omisión en producción y `pgproxy` no tiene TLS a propósito; el
  panel hereda lo que ya use la conexión `registry`. Si esa conexión no está resuelta hoy, es un problema aparte del
  portal/registro, no de este carril (se avisa a dev-cc).
- Rotación periódica de la clave.

PLAN_LISTO
