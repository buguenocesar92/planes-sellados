# Plan desplegar-comando-b — contrato motor/formato del volcado, `hefesto asignar` (flock), `desplegar --solo-preparar` (par age) y `--proyecto` atómico

Worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-comando` · rama `feature/desplegar-comando` · se construye
**después** de aprobar `desplegar-comando` (`.superpowers/minimax/desplegar-comando/plan.md`), **sobre la misma rama y
encima de sus commits**. Spec:
`/home/cesar/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`
§4.1–4.3.1. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Slug de verificación: `desplegar-comando-b`.

## Diagnóstico

Verificado el 29-nov (arquitecto Opus) en el worktree (HEAD `a318168`) y en una copia de scratchpad; vuelto a
verificar el 29-nov 19:10 (arquitecto Fable) sobre el plan `desplegar-comando` **ya construido** (HEAD `8ba7ece`, en
su ronda 2 de revisión), con los prototipos de «Prototipos corridos» más abajo.

- **Dependencia con el plan `desplegar-comando` (se construye después, sobre su rama).** Este plan usa lo que aquel
  crea (no existía en `a318168`; en `8ba7ece` ya está): `bin/hefesto` (despachador `exec scripts/hefesto-<sub>.{sh,py}`),
  `scripts/hefesto-esquema.py`, `scripts/hefesto-graduacion.py` (códigos `GRADUACION_ILEGIBLE`, `ESQUEMA_INVALIDO`,
  `GRADUACION_NO_APROBADA`, `COMPUERTA_COMMIT_DISTINTO`), `scripts/hefesto-islas-lista.py`, `schemas/*.schema.json`,
  `islas/{portal,control,calify}.yml`, `islas/_asignaciones.yml` (portal 2101, control 2102, leadfinder 2103 apartado,
  calify 2110; reservados uid 2104-2106 y puerto 18080), `islas/_presets.yml`, `vars_contabo` en
  `tests/ayudante.bash`, `tests/fixtures/esquemas/{isla-comando.yml,secretos-prueba.json}` y
  `tests/fixtures/graduacion/aprobado.json`. Si al empezar falta alguno (`ls bin/hefesto scripts/hefesto-graduacion.py
  islas/_asignaciones.yml tests/fixtures/graduacion/aprobado.json`), **parar**: el plan `desplegar-comando` no está
  construido o no está en esta rama.
- **Repo de prueba.** `tests/ayudante.bash:23-47` (`preparar_repo`): sops con clave age de prueba, `INFRA_REPO=$REPO`,
  `tests/stubs` al frente del PATH (`:46`); no hay stub de `yq` ni de `sops` en `tests/stubs/` (`ls tests/stubs`), así
  que los dos se simulan **por test** anteponiendo un directorio al PATH, como el binario simulado por variable de
  `tests/isla-desplegar.bats:10-23` (`DOCKER_BIN`, `STUB_LOG`).
- **Secretos.** `scripts/isla-secretos.sh:20` (`set -euo pipefail`), `:22` (`RAIZ=${INFRA_REPO:-…}`), `:121-122`
  (lee los nombres existentes con `sops decrypt --extract … --output-type json`), `:139` (`--pegar`: valor por stdin a
  `sops set --value-stdin`) y `:155` (genera cada faltante con `sops set`, uno por variable): una falla de sops a
  mitad deja **algunos** secretos escritos en `group_vars/contabo/secretos.sops.yaml` (objeción 5 de Copilot). Llama a
  `sops` por PATH, así que un `sops` simulado en el PATH del test lo intercepta sin tocar el script (que no se
  modifica). `scripts/servidor.sh:16` da `SECRETOS_REL=group_vars/$SERVIDOR/secretos.sops.yaml`.
- **Candado (objeción 3).** `yq -i` **reemplaza el archivo** (inodo 376540 → 376541, comprobado con `stat`): un
  `flock` sobre `islas/_asignaciones.yml` mismo dejaría a dos procesos con candados sobre inodos distintos. El
  candado protege la lectura-cálculo-escritura de `_asignaciones.yml` pero vive en un archivo aparte que no cambia:
  `$(git rev-parse --path-format=absolute --git-common-dir)/hefesto-asignaciones.lock` (dentro de `.git`, nunca se
  versiona; el mismo para el checkout y sus worktrees, como `scripts/sesion`; git 2.53.0 tiene `--path-format`).
  `flock` es `/usr/bin/flock` (util-linux). Prototipo del arquitecto: con un `yq` que duerme 1 s antes de `-i`, dos
  asignadores en paralelo **sin** candado dan el mismo uid (y se pierde una fila); **con** el candado, uids distintos.
- **Par age (objeciones 4 y 6).** El plan anterior daba `sin_cambios` con las dos mitades presentes sin compararlas.
  Ahora: la privada se descifra con sops **en una tubería** directo a `age-keygen -y` (nunca pasa por una variable,
  argv ni la salida; `2>/dev/null` en los dos porque `age-keygen` cita parte de la entrada en sus errores: comprobado,
  `unknown identity type: "k"`), y la pública derivada se compara con `islas/<slug>.age.pub`. La forma X25519 nativa
  (`^age1[02-9ac-hj-np-z]{58}$`) es la acordada con dev-09.
- **Rollback de `--proyecto` (objeción 5).** `arbol_limpio` ya exige que `islas/<slug>.yml`, `_asignaciones.yml` y
  `SECRETOS_REL` estén sin cambios antes de escribir, así que su estado previo **es** `HEAD` de la rama de trabajo:
  deshacer = `git checkout <head> -- <rutas versionadas>` + borrar la isla si no existía + volver a la rama de inicio.
  Los temporales van en `mktemp -d -p "$GITDIR" hefesto-desplegar.XXXXXX` (dentro del repo, en `.git`, nunca en
  `/tmp`). Comprobado: `sops set`, `yq -i`, `git commit/switch` y `python3` funcionan con `TMPDIR` inexistente y
  `mktemp -d` sin `-p` falla con él: por eso el test corre con `TMPDIR` inexistente.
- **`islas/<slug>.yml` ausente (objeción 2).** Es una isla nueva: sigue. Solo se rechaza (`ISLA_MANUAL`) si **existe**
  con `gestion` distinto de `comando` (incluido sin campo, que por omisión es `manual`, como portal, control y calify).
- **Entradas mal formadas (objeción 6).** `.scaffold-meta.json` inexistente → `PROYECTO_INCOMPLETO`; ilegible, JSON
  mal formado o que no es un objeto → `META_ILEGIBLE`; JSON válido con `esquema ≠ 1` → `META_DESCONOCIDA`. Lo mismo
  para `graduacion.json` lo resuelve `hefesto-graduacion.py` (`GRADUACION_ILEGIBLE`). Ningún mensaje lleva el texto
  del parser.
- **Contrato de `graduacion.json`.** El del plan `desplegar-comando` (Diagnóstico y tarea 2): `puertos.health` objeto
  `{puerto, ruta}` como en `mvp.json`, `compuerta_e2e: {commit, resultado, suites}`. `--proyecto` no repite esas
  reglas: llama a `scripts/hefesto-graduacion.py` y usa su código.
- **Cambio de contrato acordado con graduar (dev-2c), nombres finales: motor de destino ↔ formato del volcado.**
  - Hoy `schemas/graduacion-v1.schema.json:67` acepta `volcado.formato` ∈ `pg_dump -Fc | mariadb-dump` (nombres
    viejos) y `:69` `volcado.motor_destino` ∈ `postgres | mariadb`, **sin ninguna regla que los ate**: un volcado
    `pg_dump -Fc` con destino `mariadb` pasa el esquema y el validador (`scripts/hefesto-graduacion.py:51-75` solo
    mira esquema, `estado` y el commit de la compuerta).
  - `motor_destino` **vive dentro de `volcado`** (`:64` lo exige y `volcado` es obligatorio si aprobado, `:94-95`):
    así lo escribe graduar (`generador/Graduar/ValidadorDeGraduacion.php:230-233` y `schemas/graduacion/v1.schema.json:170`
    de `hefesto-scaffold`, rama `feature/graduar-g5`). No se crea un `motor_destino` de primer nivel: serían dos
    fuentes para el mismo dato. Los nombres finales del formato son `pg_dump-custom` (postgres) y `mariadb-dump-sql`
    (mariadb).
  - El validador corre el esquema **antes** que cualquier regla propia (`scripts/hefesto-graduacion.py:51-63`): si la
    pareja se dejara solo al `if/then`, el par cruzado saldría como `ESQUEMA_INVALIDO`. Para darle su código
    (`VOLCADO_FORMATO_DISTINTO`) la pareja se mira **antes** de llamar al esquema; el `if/then` queda como segunda
    barrera para quien valide solo con `hefesto-esquema.py`.
  - **isla-v1 no declara el motor de la isla.** El único `motor` es el de cada dump del respaldo
    (`schemas/isla-v1.schema.json:551`, dentro de `$defs.dump`, `:531`), y `respaldo` es opcional; entre `repo`
    (`:177`) y `recursos` (`:181`) no hay campo. Las tres migradas no llevan `motor` de primer nivel
    (`islas/portal.yml:40` solo declara `motor: mariadb` en su dump; `control.yml:37`, `calify.yml:76` postgres). Este
    plan agrega `motor` como campo **opcional** de isla-v1 (`postgres | mariadb`, por omisión `postgres`) y **no toca
    las islas migradas** (`tests/hefesto-islas.bats` las compara con la base `a318168`).
  - `scripts/hefesto-esquema.py:50-52` toma los esquemas de `INFRA_REPO`: un test que apunte `INFRA_REPO` a un repo
    de prueba tiene que copiarle `schemas/` (si no, el esquema «no se pudo leer» y todo sale `ESQUEMA_INVALIDO`).
  - Fixtures atados a `aprobado.json`: `tests/fixtures/graduacion/aprobado.sha256` es
    `jq -cS . aprobado.json | sha256sum` (`tests/hefesto-esquemas.bats:445-448`) y los `rechazo-*.json` son
    transformaciones exactas de él (`tests/hefesto-graduacion.bats:33-38`): cambiar el formato en `aprobado.json`
    obliga a regenerar los cuatro en el mismo commit. `jq --indent 4` reproduce los archivos byte a byte (comprobado
    con `cmp`).
- **Prototipos corridos (29-nov 19:10-19:40, arquitecto Fable).** Sobre clones de `8ba7ece` en el scratchpad; nada
  se escribió en el worktree ni en `verificacion.txt`.
  - Línea base de A: `bats tests/hefesto-graduacion.bats tests/hefesto-esquemas.bats tests/hefesto-islas.bats` →
    `1..41`, 41 `ok`, código 0.
  - `tests/hefesto-desplegar.bats` y `tests/stubs/hefesto-gh` tal como están en este plan, sobre el código de A sin
    los scripts nuevos: `1..23`, 23 `not ok`, todos porque `bin/hefesto` no tiene `asignar` ni `desplegar` (sale 2);
    `preparar_repo_hefesto` (git, sops y age de prueba) sí arma el repo. `shellcheck tests/stubs/hefesto-gh` → 0.
  - Tarea 1 en rojo: el `tests/hefesto-graduacion.bats` y los fixtures de la tarea 1 sobre el código de A → `1..13`,
    9 `not ok` (1, 2, 3 y 8-13), porque el esquema viejo no conoce `pg_dump-custom` y el validador no tiene `--isla`.
  - Tarea 1 en verde: con el esquema, el validador y el campo `motor` prototipados → `1..13`, 13 `ok`;
    `bats tests/hefesto-esquemas.bats tests/hefesto-islas.bats` → `1..34`, 34 `ok` (las mutaciones
    `tests/hefesto-esquemas.bats:289-291` siguen dando `$.volcado.formato` y `$.volcado.motor_destino`);
    `make islas-validar` → `ESQUEMA_OK` en las tres migradas.
  - `roles/islas/tasks/validar.yml` acepta una isla con `motor: postgres` junto a las tres migradas
    (`ansible-playbook … tests/render/tareas.yml`, `failed=0`): el campo nuevo no rompe el rol.
  - Sobre el código de A: `make shellcheck` → 0 y `make secretos` → `no leaks found` (716 commits). Con el prototipo:
    `gitleaks --no-git` sobre los tests, el stub y los fixtures de este plan → sin hallazgos; `red-team-fuzzer .` → 0
    alto, 0 medio; `universal-pattern-detector --with-semgrep .` → 0 alto, 0 medio, 2 bajo (ver tarea 4).
  - **No corridos por el arquitecto:** la suite larga (`compuerta-suite.sh … tests/*.bats`) y `make lint` completo.
    La suite se lanzó por `~/bin/carga-segura` a las 19:17 y no llegó a arrancar (9 trabajos en curso, fila de
    espera); se retiró de la fila. La línea base de la suite es la que deje registrada la aprobación del plan
    `desplegar-comando`. Tampoco hay prototipo en verde de `hefesto-asignar.sh` ni de `hefesto-desplegar.sh` (tareas
    2 y 3): de esos tests solo está comprobado que cargan, que arman el repo de prueba y que fallan por la razón
    esperada.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** Hay una sola operación transaccional (`--proyecto`) y su deshacer
es restaurar tres rutas desde `HEAD` con git: un Memento o un Command con `deshacer()` agregaría una abstracción para
un único caso (la regla pide 3 o más). Los dos binarios simulados (`yq` lento y `sops`) son scripts de test, no
código del comando. La pareja motor ↔ formato son dos entradas de un diccionario (`postgres → pg_dump-custom`,
`mariadb → mariadb-dump-sql`) y una comparación: una Strategy por motor no se justifica mientras la restauración por
motor (que sí tendría comportamiento distinto) esté fuera de alcance.

## Tarea 1: contrato `graduacion.json` — `volcado.motor_destino` ↔ `volcado.formato` y motor de la isla

**Archivos.** Modificar `schemas/graduacion-v1.schema.json`, `schemas/isla-v1.schema.json`,
`scripts/hefesto-graduacion.py`, `tests/hefesto-graduacion.bats`, `tests/fixtures/graduacion/aprobado.json`,
`aprobado.sha256`, `rechazo-commit-e2e.json`, `rechazo-basico-datos-personales.json` y
`tests/fixtures/esquemas/isla-comando.yml`. Crear `tests/fixtures/graduacion/rechazo-formato-volcado.json`. No se
tocan `islas/*.yml`, `scripts/hefesto-esquema.py` ni `tests/hefesto-esquemas.bats`.

**Contrato.**
- `schemas/graduacion-v1.schema.json`, dentro de `properties.volcado`:
  - `formato`: `{"enum": ["pg_dump-custom", "mariadb-dump-sql"]}` (en ese orden; reemplaza los nombres viejos).
  - `motor_destino` sigue siendo `{"enum": ["postgres", "mariadb"]}` y sigue en el `required` de `volcado`: como
    `volcado` es obligatorio si `estado` es `aprobado`, `motor_destino` lo es también; un rechazado no lo necesita.
  - Un `allOf` nuevo en `volcado` con dos `if/then` (el `required` del `if` evita que valga en vacío):
    `{"if": {"required": ["motor_destino"], "properties": {"motor_destino": {"const": "postgres"}}}, "then":
    {"properties": {"formato": {"const": "pg_dump-custom"}}}}` y el mismo con `mariadb` ⇒ `mariadb-dump-sql`.
- `schemas/isla-v1.schema.json`: propiedad nueva de primer nivel `motor`, **opcional** (no entra en ningún
  `required`, tampoco en el de `gestion: comando`): `{"description": "…", "enum": ["postgres", "mariadb"], "default":
  "postgres"}`. Solo se agrega esa propiedad: el resto del archivo queda byte a byte igual (no reformatearlo).
- `scripts/hefesto-graduacion.py [--isla <slug>] <graduacion.json>` (se mantienen las salidas 0/1/2 y que nunca
  imprime un valor del documento). Orden exacto de las reglas:
  1. Argumentos: `<archivo>` o `--isla <slug> <archivo>` (el `--isla` **primero**), y `<slug>` cumple
     `^[a-z][a-z0-9]{2,19}$`. Cualquier otra forma → `uso: hefesto-graduacion.py [--isla <slug>] <graduacion.json>`
     en stderr, sale 2.
  2. `GRADUACION_ILEGIBLE` (como hoy).
  3. **Pareja, antes del esquema:** si `volcado` es un objeto y `motor_destino` y `formato` son strings, el motor es
     `postgres` o `mariadb`, el formato es uno de los dos nombres finales y no es el del motor →
     `error: VOLCADO_FORMATO_DISTINTO: volcado.formato no es el de volcado.motor_destino` (esa línea exacta y
     ninguna otra), sale 1. Vale para cualquier `estado`. Si alguno de los dos no es un valor conocido, no decide
     aquí: lo nombra el esquema.
  4. Esquema (`ESQUEMA_INVALIDO`), `GRADUACION_NO_APROBADA` y `COMPUERTA_COMMIT_DISTINTO`, como hoy y en ese orden.
  5. **Isla destino, solo con `--isla`:** lee `<raiz>/islas/<slug>.yml` (`raiz()` = `INFRA_REPO` o el padre de
     `scripts/`). Si **no existe**, es una isla nueva y no hay nada que comparar. Si existe y no se puede leer, no
     es YAML o no es un mapa → `error: ISLA_ILEGIBLE: no se pudo leer islas/<slug>.yml` (sin el texto del parser),
     sale 1. Su motor es el campo `motor` y, si no lo declara, `postgres`. Si es distinto de
     `volcado.motor_destino` → `error: VOLCADO_FORMATO_DISTINTO: la isla <slug> no declara el motor de destino del
     volcado`, sale 1.
  6. `GRADUACION_OK <archivo>`.
  Actualizar también el docstring del script (uso y lista de códigos).
- **Fixtures** (desde la raíz del worktree; `F=tests/fixtures/graduacion`; `jq --indent 4` conserva el formato):
  - `jq --indent 4 '.volcado.formato = "pg_dump-custom"' $F/aprobado.json > $F/aprobado.nuevo && mv $F/aprobado.nuevo $F/aprobado.json`
    (`motor_destino` ya es `postgres`: el diff es una sola línea).
  - `jq --indent 4 '.compuerta_e2e.commit = "fedcba9876543210fedcba9876543210fedcba98"' $F/aprobado.json > $F/rechazo-commit-e2e.json`
  - `jq --indent 4 '.plan = "basico"' $F/aprobado.json > $F/rechazo-basico-datos-personales.json`
  - `jq --indent 4 '.volcado.formato = "mariadb-dump-sql"' $F/aprobado.json > $F/rechazo-formato-volcado.json`
    (nuevo: destino postgres con formato de mariadb).
  - `jq -cS . $F/aprobado.json | sha256sum | cut -d' ' -f1 > $F/aprobado.sha256` → tiene que quedar
    `effd858a68faa5d12ac7549590392a38bc599ac0296c65e90b23e45ab5e9e4b8` (el contrato cambió a propósito,
    `tests/hefesto-esquemas.bats:446-447`).
  - `tests/fixtures/esquemas/isla-comando.yml`: una línea nueva `motor: postgres` justo después de
    `repo: buguenocesar92/taller-perez` (la isla que genera el comando declara su motor, tarea 3).

**Test `tests/hefesto-graduacion.bats`.** Cuatro cambios en lo que ya existe y un bloque al final.

1. En el comentario de cabecera: `Los cuatro fixtures` → `Los cinco fixtures`.
2. En el test «cada fixture de rechazo falla con su código y sale 1», una línea más antes de `CASOS`:
   `rechazo-formato-volcado VOLCADO_FORMATO_DISTINTO`.
3. En el test «los rechazos son exactamente su transformación de aprobado.json», después de la comparación de
   `rechazado.json` (la que termina en `"$(jq -cS . "$FG/rechazado.json")" ]`):

```bash
  [ "$(jq -cS '.volcado.formato = "mariadb-dump-sql"' "$FG/aprobado.json")" = "$(jq -cS . "$FG/rechazo-formato-volcado.json")" ]
```

4. En ese mismo test, después de la última línea (`[[ "$output" == *'$.plan no cumple enum'* ]]`) y antes de su `}`:

```bash
  # El par cruzado tampoco pasa el esquema solo (if/then de volcado): el validador lo nombra antes con su código.
  run "$RAIZ/scripts/hefesto-esquema.py" graduacion-v1 "$FG/rechazo-formato-volcado.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.volcado.formato no cumple const'* ]]
```

5. Bloque que se agrega al final del archivo:

```bash

# --- plan desplegar-comando-b, tarea 1: motor de destino y formato del volcado ---------------------------------------

# repo_de_islas: INFRA_REPO de prueba con los esquemas del repo y un islas/ vacío (para --isla).
repo_de_islas() {
  R="$BATS_TEST_TMPDIR/repo"
  mkdir -p "$R/islas" "$R/schemas"
  cp "$RAIZ"/schemas/*.schema.json "$R/schemas/"
  export INFRA_REPO="$R"
}

@test "graduacion: el fixture aprobado declara motor_destino postgres y formato pg_dump-custom (nombres finales)" {
  [ "$(jq -c '[.estado, .volcado.motor_destino, .volcado.formato]' "$FG/aprobado.json")" = '["aprobado","postgres","pg_dump-custom"]' ]
  [ "$(jq -c '.properties.volcado.properties.formato.enum' "$RAIZ/schemas/graduacion-v1.schema.json")" = '["pg_dump-custom","mariadb-dump-sql"]' ]
  [ "$(jq -c '.properties.volcado.properties.motor_destino.enum' "$RAIZ/schemas/graduacion-v1.schema.json")" = '["postgres","mariadb"]' ]
  # motor_destino es obligatorio si aprobado: sin él, el esquema lo rechaza en $.volcado.
  jq 'del(.volcado.motor_destino)' "$FG/aprobado.json" > "$BATS_TEST_TMPDIR/sin-motor.json"
  run --separate-stderr "$V" "$BATS_TEST_TMPDIR/sin-motor.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *'$.volcado '*"'motor_destino' is a required property"* ]]
  [[ "$stderr" == *"error: ESQUEMA_INVALIDO: "* ]]
  # Un rechazado sigue sin necesitar volcado ni motor.
  run --separate-stderr "$V" "$FG/rechazado.json"
  [[ "$stderr" == *"error: GRADUACION_NO_APROBADA: "* ]]
}

@test "graduacion: motor y formato son pareja (postgres ↔ pg_dump-custom, mariadb ↔ mariadb-dump-sql); cruzados → VOLCADO_FORMATO_DISTINTO" {
  local d="$BATS_TEST_TMPDIR" motor formato rc
  while read -r motor formato rc; do
    jq --arg m "$motor" --arg f "$formato" '.volcado.motor_destino = $m | .volcado.formato = $f' "$FG/aprobado.json" > "$d/par.json"
    run --separate-stderr "$V" "$d/par.json"
    [ "$status" -eq "$rc" ] || { echo "$motor + $formato salió $status: $stderr"; false; }
    if [ "$rc" -eq 0 ]; then
      [ "$output" = "GRADUACION_OK $d/par.json" ]
      [ -z "$stderr" ]
    else
      [ -z "$output" ]
      # Una sola línea, con el código propio (no el genérico del esquema) y sin valores del documento.
      [ "$stderr" = 'error: VOLCADO_FORMATO_DISTINTO: volcado.formato no es el de volcado.motor_destino' ]
    fi
  done <<'CASOS'
postgres pg_dump-custom 0
mariadb mariadb-dump-sql 0
postgres mariadb-dump-sql 1
mariadb pg_dump-custom 1
CASOS
}

@test "graduacion: los nombres viejos del formato y un formato desconocido son ESQUEMA_INVALIDO en \$.volcado.formato" {
  local d="$BATS_TEST_TMPDIR" formato
  while IFS= read -r formato; do
    jq --arg f "$formato" '.volcado.formato = $f' "$FG/aprobado.json" > "$d/viejo.json"
    run --separate-stderr "$V" "$d/viejo.json"
    [ "$status" -eq 1 ] || { echo "pasó: $formato"; false; }
    [[ "$stderr" == *'$.volcado.formato no cumple enum'* ]] || { echo "$formato → $stderr"; false; }
    [[ "$stderr" == *"error: ESQUEMA_INVALIDO: "* ]]
    [[ "$stderr" != *VOLCADO_FORMATO_DISTINTO* ]]
  done <<'CASOS'
pg_dump -Fc
mariadb-dump
sql
CASOS
  # Un rechazado que trae un volcado cruzado tampoco pasa: el par se mira antes que el estado.
  jq '.estado = "rechazado" | .motivo = "faltan pasos: compuerta_e2e" | .volcado.formato = "mariadb-dump-sql"' \
    "$FG/aprobado.json" > "$d/rechazado-cruzado.json"
  run --separate-stderr "$V" "$d/rechazado-cruzado.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: VOLCADO_FORMATO_DISTINTO: "* ]]
}

@test "graduacion --isla: la isla destino tiene que declarar el motor del volcado (sin campo motor = postgres)" {
  repo_de_islas
  local d="$BATS_TEST_TMPDIR"
  jq '.volcado.motor_destino = "mariadb" | .volcado.formato = "mariadb-dump-sql"' "$FG/aprobado.json" > "$d/mariadb.json"
  # Isla nueva (no hay islas/<slug>.yml): nada que comparar.
  run --separate-stderr "$V" --isla tallerperez "$FG/aprobado.json"
  [ "$status" -eq 0 ] || { echo "$stderr"; false; }
  [ "$output" = "GRADUACION_OK $FG/aprobado.json" ]
  run --separate-stderr "$V" --isla tallerperez "$d/mariadb.json"
  [ "$status" -eq 0 ] || { echo "$stderr"; false; }
  # Isla sin campo motor (como las migradas): es postgres.
  printf 'slug: tallerperez\ngestion: comando\n' > "$R/islas/tallerperez.yml"
  run --separate-stderr "$V" --isla tallerperez "$FG/aprobado.json"
  [ "$status" -eq 0 ] || { echo "$stderr"; false; }
  run --separate-stderr "$V" --isla tallerperez "$d/mariadb.json"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
  [ "$stderr" = 'error: VOLCADO_FORMATO_DISTINTO: la isla tallerperez no declara el motor de destino del volcado' ]
  # Isla que declara mariadb: acepta el volcado de mariadb y rechaza el de postgres.
  printf 'slug: tallerperez\ngestion: comando\nmotor: mariadb\n' > "$R/islas/tallerperez.yml"
  run --separate-stderr "$V" --isla tallerperez "$d/mariadb.json"
  [ "$status" -eq 0 ] || { echo "$stderr"; false; }
  run --separate-stderr "$V" --isla tallerperez "$FG/aprobado.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: VOLCADO_FORMATO_DISTINTO: la isla tallerperez "* ]]
  # Sin --isla no se mira ninguna isla.
  run --separate-stderr "$V" "$FG/aprobado.json"
  [ "$status" -eq 0 ]
  # Las reglas anteriores van primero: un commit distinto se informa como tal aunque la isla tampoco calce.
  run --separate-stderr "$V" --isla tallerperez "$FG/rechazo-commit-e2e.json"
  [[ "$stderr" == *"error: COMPUERTA_COMMIT_DISTINTO: "* ]]
}

@test "graduacion --isla: isla ilegible → ISLA_ILEGIBLE (1) sin el texto del parser; slug inválido o argumentos de más → uso (2)" {
  repo_de_islas
  printf 'slug: [tallerperez\n' > "$R/islas/tallerperez.yml"
  run --separate-stderr "$V" --isla tallerperez "$FG/aprobado.json"
  [ "$status" -eq 1 ]
  [ "$stderr" = 'error: ISLA_ILEGIBLE: no se pudo leer islas/tallerperez.yml' ]
  printf -- '- no\n- es un mapa\n' > "$R/islas/tallerperez.yml"
  run --separate-stderr "$V" --isla tallerperez "$FG/aprobado.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: ISLA_ILEGIBLE: "* ]]
  local malo
  for malo in '../x' 'Taller' 'ab' 'x;y' 'taller-perez'; do
    run --separate-stderr "$V" --isla "$malo" "$FG/aprobado.json"
    [ "$status" -eq 2 ] || { echo "$malo salió $status"; false; }
    [[ "$stderr" == *"uso: hefesto-graduacion.py [--isla <slug>] <graduacion.json>"* ]]
  done
  run --separate-stderr "$V" --isla tallerperez
  [ "$status" -eq 2 ]
  run --separate-stderr "$V" --isla tallerperez "$FG/aprobado.json" "$FG/rechazado.json"
  [ "$status" -eq 2 ]
  run --separate-stderr "$V" "$FG/aprobado.json" --isla tallerperez
  [ "$status" -eq 2 ]
}

@test "isla-v1: motor es opcional (postgres o mariadb); portal, control y calify no lo declaran y siguen válidas" {
  local f
  for f in portal control calify; do
    [ "$(yq '.motor' "$RAIZ/islas/$f.yml")" = null ] || { echo "$f declara motor"; false; }
  done
  run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$RAIZ/islas/portal.yml" "$RAIZ/islas/control.yml" "$RAIZ/islas/calify.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '[.properties.motor.enum, .properties.motor.default, (.required | index("motor"))]' "$RAIZ/schemas/isla-v1.schema.json")" = \
    '[["postgres","mariadb"],"postgres",null]' ]
  # La isla que genera el comando lo declara; sin el campo, con mariadb o con postgres pasa; con otro valor no.
  local fx="$RAIZ/tests/fixtures/esquemas/isla-comando.yml" d="$BATS_TEST_TMPDIR"
  [ "$(yq '.motor' "$fx")" = postgres ]
  yq -o json -I0 'del(.motor)' "$fx" > "$d/sin.json"
  yq -o json -I0 '.motor = "mariadb"' "$fx" > "$d/mariadb.json"
  run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$fx" "$d/sin.json" "$d/mariadb.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  yq -o json -I0 '.motor = "sqlite"' "$fx" > "$d/otro.json"
  run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$d/otro.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.motor no cumple enum'* ]]
}
```

**Verificación** (en serie, una a la vez; primero se escriben el test y los fixtures, después el código).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 1 --rojo 'bats tests/hefesto-graduacion.bats'` → `1..13`; con el test y
  los fixtures nuevos y el código de A sin tocar, fallan 9 (1, 2, 3 y 8 a 13) y pasan 4, 5, 6 y 7 (corrido por el
  arquitecto). Si falla otro conjunto, parar y anotarlo: el rojo no es el esperado.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 1 'bats tests/hefesto-graduacion.bats'` → `1..13`, todos `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 1 'bats tests/hefesto-esquemas.bats tests/hefesto-islas.bats'` →
  `1..34`, todos `ok` (el sha256 nuevo, el esquema con `if/then` y `motor` no rompen lo de A).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 1 'make islas-validar'` → `ESQUEMA_OK` en `calify`, `control` y `portal`.

**Aceptación.** 13 + 34 en verde; `aprobado.json` trae `motor_destino: postgres` y `formato: pg_dump-custom` y su
sha256 es el de arriba; el par cruzado sale `VOLCADO_FORMATO_DISTINTO` en una sola línea (también en un rechazado) y
los nombres viejos del formato salen `ESQUEMA_INVALIDO`; con `--isla`, una isla que existe con otro motor (o sin
`motor` cuando el volcado es de mariadb) sale `VOLCADO_FORMATO_DISTINTO` y una que no existe pasa; portal, control y
calify siguen sin `motor` y válidas; `git diff --stat schemas/isla-v1.schema.json` muestra solo las líneas del campo
nuevo.

## Tarea 2: `hefesto asignar` (con flock) y `hefesto desplegar <slug> --solo-preparar` (par age por isla)

**Archivos.** Crear `scripts/hefesto-asignar.sh`, `scripts/hefesto-desplegar.sh` (ejecutables; esta tarea solo
`--solo-preparar` y el esqueleto común), `tests/stubs/hefesto-gh` (ejecutable), `tests/hefesto-desplegar.bats`.

**Contrato `hefesto asignar <slug> [--puertos N] [--json]`** (bash; `RAIZ=${INFRA_REPO:-…}`; datos con `yq`/`jq`):
- `slug` `^[a-z][a-z0-9]{2,19}$` si no `error: SLUG_INVALIDO: …` y sale 2; `N` 1..10 (2 por omisión) si no `error: USO: …`, 2.
- **Candado.** Antes de leer el registro: `GITCOMUN=$(git -C "$RAIZ" rev-parse --path-format=absolute
  --git-common-dir)` (si falla: `error: HERRAMIENTA: el registro de asignaciones necesita el repo git`, 4);
  `exec 9>"$GITCOMUN/hefesto-asignaciones.lock"`; `flock -w "${HEFESTO_ASIGNAR_ESPERA:-30}" 9` y, si vence,
  `error: ASIGNACION_OCUPADA: otro hefesto asignar tiene el registro`, 3, sin escribir. **La lectura del máximo, el
  cálculo y el `yq -i` quedan los tres dentro del candado**; se suelta al salir del proceso. `HEFESTO_ASIGNAR_ESPERA`
  es un entero de 1 a 300 (si no, `USO`, 2).
- Fila existente con ≥ N puertos: la devuelve sin escribir (`nueva: false`); con menos: `error: ASIGNACION_INSUFICIENTE: …`, 3.
- Fila nueva: `uid` = mayor `uid` de `.islas` + 1, saltando `reservados.uid`; puertos = desde el mayor puerto de
  `.islas` + 1, N seguidos saltando `reservados.puerto`; subred = `10.210.<mayor tercer octeto + 1>.0/24`. Si
  uid > 2199, puerto > 18999 u octeto > 255: `error: ASIGNACION_AGOTADA: …`, 3, sin escribir.
- Escritura con `yq -i` (conserva comentarios), la fila en estilo flujo:
  `FILA="$fila" SLUG="$slug" yq -i '.islas[strenv(SLUG)] = (strenv(FILA) | from_yaml) | .islas[strenv(SLUG)] style="flow"' "$A"`.
- Texto: `ASIGNADA <slug> uid=<u> subred=<s> puertos=<p1,p2>` o `YA_ASIGNADA …`; `--json`:
  `{"slug","uid","subred","puertos":[…],"nueva":bool}` en una línea (orden de claves exacto).

**Contrato común de `hefesto desplegar <slug> (--solo-preparar | --proyecto <ruta>) [--json] [--sin-pr]`:**
- Carga `scripts/servidor.sh` (da `SECRETOS_REL`). `GH_BIN` (por omisión `gh`) es el binario de gh; `sops`, `yq`,
  `age-keygen` y `git` se buscan en el PATH. Se parsean TODOS los argumentos antes de decidir: `--aplicar`,
  `--cortar` o `--retirar` → `NO_DISPONIBLE` (2) «llega con el plan desplegar-comando-2»; sin acción → `USO` (2);
  slug inválido → `SLUG_INVALIDO` (2).
- Códigos de salida: 0 ok · 1 entrada rechazada · 2 uso · 3 conflicto de estado · 4 herramienta externa.
- Error en texto: `error: <CODIGO>: <mensaje>` en stderr. Éxito en texto: `DESPLEGAR <accion> <slug> <estado>[ pr=<url>]`
  y una línea `PENDIENTE <VARIABLE>` por pendiente. `--json`: SOLO esto en stdout, una línea, claves en este orden:
  `{"version":"hefesto-desplegar/v1","accion","slug","estado","rama","pr","archivos":[…],"pendientes":[…],"error"}`;
  `estado` ∈ `creada|actualizada|sin_cambios|rechazada`; `rama`/`pr` null si no hubo; `error` null o
  `{"codigo","mensaje"}` (y entonces `estado: "rechazada"`). Arreglos vacíos con `jq -cn '$ARGS.positional' --args`.
- Git: `arbol_limpio <rutas>` (`git status --porcelain -- <rutas>` vacío, si no `ARBOL_SUCIO`, 3) **antes** de cambiar
  de rama; rama `desplegar/<slug>` (la crea desde HEAD o se cambia a ella); `git add -- <rutas>` y
  `git commit --only -m <msg> -- <rutas>` solo si cambiaron; sin `--sin-pr`: `git push -q -u origin <rama>`, luego
  `"$GH" pr view <rama> --json url -q .url` y, si falla, `"$GH" pr create --base main --head <rama> --title
  "desplegar: <slug> (<accion>)" --body "…sin secretos…"`. Fallo de git/gh → `HERRAMIENTA` (4). Un fallo de push o
  de gh **después** del commit local no deshace el commit: la corrida siguiente da `sin_cambios` y reintenta.
- Existencia en sops **solo por nombre de clave**: `sops decrypt --extract '["islas_secretos"]["<slug>"]' --output-type
  json <SECRETOS_REL> | jq -e --arg v <VAR> 'has($v)'` (patrón de `isla-secretos.sh:121-122`); nunca se imprime un valor.
- Ningún temporal en `/tmp`: el único `mktemp` del script es `mktemp -d -p "$GITDIR" hefesto-desplegar.XXXXXX` con
  `GITDIR=$(git -C "$RAIZ" rev-parse --path-format=absolute --git-dir)`, y se borra con `trap … EXIT`. El test lo
  comprueba por texto: la palabra `mktemp` aparece **una sola vez** en `scripts/hefesto-desplegar.sh` y ni `/tmp` ni
  `/var/tmp` aparecen en `hefesto-desplegar.sh`, `hefesto-asignar.sh` ni `bin/hefesto` (tampoco en comentarios).

**`--solo-preparar`** (en este orden; nada se escribe hasta el paso 5):
1. `tiene_pub` = existe `islas/<slug>.age.pub`; `tiene_priv` = `islas_secretos.<slug>.AGE_ISLA_KEY` existe en sops
   (por nombre).
2. `tiene_pub` y el archivo no es exactamente una línea `^age1[02-9ac-hj-np-z]{58}$` → `AGE_PUBLICA_INVALIDA` (3),
   sin tocar ninguna mitad (vale aunque falte la privada).
3. Solo una de las dos → `AGE_INCOMPLETA` (3), no regenera.
4. Las dos → derivar y comparar, con la privada solo en la tubería:
   `derivada=$(sops decrypt --extract "[\"islas_secretos\"][\"$slug\"][\"AGE_ISLA_KEY\"]" "$SECRETOS_REL" 2>/dev/null |
   age-keygen -y 2>/dev/null)` (con `pipefail`; correr desde `$RAIZ`). Si la tubería falla o `derivada` no es igual a la
   línea del `.age.pub` → `AGE_DISCREPANTE` (3) «la privada de sops no corresponde a islas/<slug>.age.pub», sin tocar
   ninguna mitad ni repetir lo que entregó sops. Si coinciden → `sin_cambios` (si se está en `desplegar/<slug>`,
   reintenta commit/PR; si no, sale 0 sin tocar git).
5. Ninguna → genera (fragmento obligatorio: la privada nunca pasa por una variable, argv ni la salida):

```bash
umask 077
pub=$({ age-keygen 2>/dev/null |
  awk '/^# public key: /{print $4 > "/dev/fd/3"; next} /^AGE-SECRET-KEY-1/{print}' |
  INFRA_REPO="$RAIZ" "$RAIZ/scripts/isla-secretos.sh" --pegar "$slug" AGE_ISLA_KEY >/dev/null; } 3>&1) ||
  salir 4 HERRAMIENTA "age-keygen o sops falló"
[[ $pub =~ ^age1[02-9ac-hj-np-z]{58}$ ]] || salir 4 HERRAMIENTA "age-keygen no devolvió un destinatario X25519"
```

  El destinatario es **X25519 nativo** (acordado con dev-09, que cifra el volcado contra él): `age1` + 58 caracteres
  del alfabeto bech32 (`[02-9ac-hj-np-z]`: sin `1`, `b`, `i`, `o`), 62 en total. Nada de `age1pq…`, plugins ni
  claves SSH: un `.age.pub` que no cumpla esa forma no se escribe.

  Después: comprobar que AGE_ISLA_KEY quedó en sops, escribir `$pub` + `\n` en `islas/<slug>.age.pub`, `estado=creada`,
  `archivos=(islas/<slug>.age.pub group_vars/contabo/secretos.sops.yaml)`, commit
  `desplegar <slug>: destinatario age de la isla`. Si algo falla entre el `sops set` y el commit, se deshace igual que
  `--proyecto` (tarea 3): `git checkout -- SECRETOS_REL` y borrar el `.age.pub` nuevo, para no dejar una mitad suelta.

**`tests/stubs/hefesto-gh`:**

```bash
#!/usr/bin/env bash
# gh simulado para hefesto desplegar (tests/hefesto-desplegar.bats): registra la llamada en $STUB_LOG y contesta como
# gh sin tocar GitHub. `pr view` responde «no hay PR» hasta que un `pr create` lo abre (marca en $STUB_DIR).
set -u
printf 'gh %s\n' "$*" >> "${STUB_LOG:?falta STUB_LOG}"
url=https://github.com/buguenocesar92/infra-contabo/pull/999
case "${1:-} ${2:-}" in
  "pr view")
    [[ -f ${STUB_DIR:?falta STUB_DIR}/pr-abierto ]] || exit 1
    echo "$url" ;;
  "pr create")
    [[ -n ${STUB_GH_FALLA:-} ]] && exit 1
    : > "${STUB_DIR:?falta STUB_DIR}/pr-abierto"
    echo "$url" ;;
  *) exit 1 ;;
esac
```

**Test `tests/hefesto-desplegar.bats`** (esta tarea crea el archivo; la tarea 3 agrega al final):

```bash
#!/usr/bin/env bats
# bin/hefesto (plan desplegar-comando-b, tareas 2 y 3): despachador, asignador de uid/subred/puertos con flock,
# `desplegar --solo-preparar` (par age por isla) y `desplegar --proyecto` (caso 1, hefesto-scaffold). Todo en una copia
# temporal del repo con sops y age de prueba (preparar_repo), git con un remoto local y gh simulado
# (tests/stubs/hefesto-gh): nada toca GitHub, Cloudflare ni Contabo.
bats_require_minimum_version 1.5.0
load ayudante

H="$RAIZ/bin/hefesto"

# preparar_repo_hefesto: preparar_repo (sops con clave de prueba, INFRA_REPO=$REPO) + lo que usa bin/hefesto, como
# repo git con remoto local; git aislado de la configuración del usuario.
preparar_repo_hefesto() {
  preparar_repo
  mkdir -p "$REPO/bin" "$REPO/schemas" "$REPO/islas"
  cp "$RAIZ/bin/hefesto" "$REPO/bin/"
  cp "$RAIZ"/scripts/hefesto-*.py "$REPO/scripts/"
  cp "$RAIZ"/schemas/*.schema.json "$REPO/schemas/"
  cp "$RAIZ"/islas/*.yml "$REPO/islas/"
  export GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1
  export GIT_AUTHOR_NAME=prueba GIT_AUTHOR_EMAIL=prueba@ejemplo.invalid
  export GIT_COMMITTER_NAME=prueba GIT_COMMITTER_EMAIL=prueba@ejemplo.invalid
  git -C "$REPO" init -q -b main
  git -C "$REPO" add -A
  git -C "$REPO" commit -qm base
  git init -q --bare "$BATS_TEST_TMPDIR/remoto.git"
  git -C "$REPO" remote add origin "$BATS_TEST_TMPDIR/remoto.git"
  export GH_BIN="$RAIZ/tests/stubs/hefesto-gh" STUB_LOG="$BATS_TEST_TMPDIR/gh.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  mkdir -p "$STUB_DIR"
  : > "$STUB_LOG"
}

# en_sops <slug> <VARIABLE>: 0 si existe (mira solo nombres de clave).
en_sops() {
  (cd "$REPO" && sops decrypt --extract "[\"islas_secretos\"][\"$1\"]" --output-type json \
    group_vars/contabo/secretos.sops.yaml 2>/dev/null | jq -e --arg v "$2" 'has($v)' >/dev/null)
}

# sops_simulado <dir> <archivo con la privada>: un `sops` en <dir> que, al pedirle el valor de AGE_ISLA_KEY, entrega
# el contenido de ese archivo (una clave de prueba generada en el test) y para todo lo demás llama al sops real.
# Se usa anteponiendo <dir> al PATH en un solo `run`.
sops_simulado() {
  local d=$1 privada=$2 real
  real=$(command -v sops)
  mkdir -p "$d"
  cat > "$d/sops" <<EOF
#!/usr/bin/env bash
for a in "\$@"; do
  [[ \$a == *'["AGE_ISLA_KEY"]'* ]] && exec cat "$privada"
done
exec "$real" "\$@"
EOF
  chmod +x "$d/sops"
}

# --- tarea 2: despachador, asignador y --solo-preparar ---------------------------------------------------------------

@test "hefesto: sin subcomando o con uno desconocido sale 2 y lista los que hay; islas-lista y esquema despachan" {
  run "$H"
  [ "$status" -eq 2 ]
  [[ "$output" == *"uso: hefesto <subcomando>"* ]]
  [[ "$output" == *"desplegar"* && "$output" == *"asignar"* && "$output" == *"islas-lista"* ]]
  [[ "$output" != *"doctor"* ]]
  run "$H" no-existe
  [ "$status" -eq 2 ]
  run "$H" '../x'
  [ "$status" -eq 2 ]
  run "$H" esquema isla-v1 "$RAIZ/tests/fixtures/esquemas/isla-comando.yml"
  [ "$status" -eq 0 ]
}

@test "asignar: una isla nueva toma el mayor + 1 (uid 2111, subred .11, puertos 18012-18013) y queda registrada" {
  preparar_repo_hefesto
  run "$REPO/bin/hefesto" asignar tallerperez --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = '{"slug":"tallerperez","uid":2111,"subred":"10.210.11.0/24","puertos":[18012,18013],"nueva":true}' ]
  [ "$(yq -o json -I0 '.islas.tallerperez' "$REPO/islas/_asignaciones.yml")" = \
    '{"uid":2111,"subred":"10.210.11.0/24","puertos":[18012,18013]}' ]
  # Los comentarios del registro se conservan.
  grep -qF 'NUNCA se reutiliza' "$REPO/islas/_asignaciones.yml"
  # Idempotente: la segunda vez devuelve lo mismo y no toca el archivo.
  local antes
  antes=$(sha256sum "$REPO/islas/_asignaciones.yml")
  run "$REPO/bin/hefesto" asignar tallerperez
  [ "$status" -eq 0 ]
  [ "$output" = 'YA_ASIGNADA tallerperez uid=2111 subred=10.210.11.0/24 puertos=18012,18013' ]
  [ "$(sha256sum "$REPO/islas/_asignaciones.yml")" = "$antes" ]
  # La siguiente no reutiliza nada.
  run "$REPO/bin/hefesto" asignar otraisla --puertos 3 --json
  [ "$(jq -c '[.uid, .subred, .puertos]' <<<"$output")" = '[2112,"10.210.12.0/24",[18014,18015,18016]]' ]
}

@test "asignar: salta los reservados (uid de Hermes, 18080 de Traefik) y nunca reutiliza una fila retirada" {
  preparar_repo_hefesto
  # «vieja»: una isla retirada (su fila se queda para siempre) con los puertos más altos.
  yq -i '.islas.vieja = {"uid": 2109, "subred": "10.210.9.0/24", "puertos": [18078, 18079]} | .reservados.uid += [2111]' \
    "$REPO/islas/_asignaciones.yml"
  run "$REPO/bin/hefesto" asignar nueva --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # uid: mayor 2110 → 2111 reservado → 2112; puertos: mayor 18079 → 18080 reservado → 18081, 18082.
  [ "$(jq -c '[.uid, .puertos]' <<<"$output")" = '[2112,[18081,18082]]' ]
}

@test "asignar: más puertos que los registrados, slug inválido o rango agotado fallan sin tocar el registro" {
  preparar_repo_hefesto
  local antes
  antes=$(sha256sum "$REPO/islas/_asignaciones.yml")
  run "$REPO/bin/hefesto" asignar calify --puertos 3
  [ "$status" -eq 3 ]
  [[ "$output" == *"ASIGNACION_INSUFICIENTE"* ]]
  run "$REPO/bin/hefesto" asignar 'Mal;rm'
  [ "$status" -eq 2 ]
  [[ "$output" == *"SLUG_INVALIDO"* ]]
  run "$REPO/bin/hefesto" asignar buena --puertos 11
  [ "$status" -eq 2 ]
  [ "$(sha256sum "$REPO/islas/_asignaciones.yml")" = "$antes" ]
  yq -i '.islas.tope = {"uid": 2199, "subred": "10.210.99.0/24", "puertos": [18900]}' "$REPO/islas/_asignaciones.yml"
  antes=$(sha256sum "$REPO/islas/_asignaciones.yml")
  run "$REPO/bin/hefesto" asignar otra
  [ "$status" -eq 3 ]
  [[ "$output" == *"ASIGNACION_AGOTADA"* ]]
  [ "$(sha256sum "$REPO/islas/_asignaciones.yml")" = "$antes" ]
}

@test "solo-preparar: privada a sops (nunca a la salida), pública en islas/<slug>.age.pub, commit en desplegar/<slug>" {
  preparar_repo_hefesto
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '{version, accion, slug, estado, rama, pr, archivos, pendientes, error}' <<<"$output")" = \
    '{"version":"hefesto-desplegar/v1","accion":"solo-preparar","slug":"tallerperez","estado":"creada","rama":"desplegar/tallerperez","pr":null,"archivos":["islas/tallerperez.age.pub","group_vars/contabo/secretos.sops.yaml"],"pendientes":[],"error":null}' ]
  [[ "$output" != *"AGE-SECRET-KEY"* ]]
  # Destinatario X25519 nativo: age1 + 58 del alfabeto bech32, 62 caracteres, una sola línea.
  grep -qxE 'age1[02-9ac-hj-np-z]{58}' "$REPO/islas/tallerperez.age.pub"
  [ "$(wc -l < "$REPO/islas/tallerperez.age.pub")" -eq 1 ]
  [ "$(tr -d '\n' < "$REPO/islas/tallerperez.age.pub" | wc -c)" -eq 62 ]
  en_sops tallerperez AGE_ISLA_KEY
  # La privada de sops corresponde a la pública publicada.
  [ "$(cd "$REPO" && sops decrypt --extract '["islas_secretos"]["tallerperez"]["AGE_ISLA_KEY"]' \
    group_vars/contabo/secretos.sops.yaml | age-keygen -y)" = "$(cat "$REPO/islas/tallerperez.age.pub")" ]
  # El repo nunca guarda la privada en claro.
  run grep -rl 'AGE-SECRET-KEY' "$REPO/islas" "$REPO/group_vars"
  [ "$status" -eq 1 ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = desplegar/tallerperez ]
  [ "$(git -C "$REPO" log -1 --format=%s)" = 'desplegar tallerperez: destinatario age de la isla' ]
  [ -z "$(git -C "$REPO" status --porcelain)" ]
  # --sin-pr: ni push ni gh.
  [ ! -s "$STUB_LOG" ]
  run git -C "$BATS_TEST_TMPDIR/remoto.git" rev-parse --verify -q refs/heads/desplegar/tallerperez
  [ "$status" -ne 0 ]
}

@test "solo-preparar: idempotente; con una sola mitad del par falla con AGE_INCOMPLETA y no regenera" {
  preparar_repo_hefesto
  run "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr
  [ "$status" -eq 0 ]
  [ "$output" = 'DESPLEGAR solo-preparar tallerperez creada' ]
  local pub commits
  pub=$(cat "$REPO/islas/tallerperez.age.pub")
  commits=$(git -C "$REPO" rev-list --count HEAD)
  run "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr
  [ "$status" -eq 0 ]
  [ "$output" = 'DESPLEGAR solo-preparar tallerperez sin_cambios' ]
  [ "$(cat "$REPO/islas/tallerperez.age.pub")" = "$pub" ]
  [ "$(git -C "$REPO" rev-list --count HEAD)" = "$commits" ]
  # Pública sin privada (otra isla): no se pisa nada.
  printf 'age1%s\n' "$(printf 'q%.0s' {1..58})" > "$REPO/islas/otraisla.age.pub"
  git -C "$REPO" add islas/otraisla.age.pub
  git -C "$REPO" commit -qm 'pub suelta'
  run --separate-stderr "$REPO/bin/hefesto" desplegar otraisla --solo-preparar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = AGE_INCOMPLETA ]
  [ "$(jq -r '.estado' <<<"$output")" = rechazada ]
  run ! en_sops otraisla AGE_ISLA_KEY
  # Privada sin pública (se borró el .age.pub de tallerperez): tampoco se regenera ni se toca sops.
  git -C "$REPO" rm -q islas/tallerperez.age.pub
  git -C "$REPO" commit -qm 'sin pub'
  local s
  s=$(sha256sum "$REPO/group_vars/contabo/secretos.sops.yaml")
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = AGE_INCOMPLETA ]
  [ ! -e "$REPO/islas/tallerperez.age.pub" ]
  [ "$(sha256sum "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$s" ]
}

@test "solo-preparar: sin --sin-pr empuja la rama y abre el PR contra main (y lo reutiliza si ya existe)" {
  preparar_repo_hefesto
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -r '.pr' <<<"$output")" = 'https://github.com/buguenocesar92/infra-contabo/pull/999' ]
  git -C "$BATS_TEST_TMPDIR/remoto.git" rev-parse --verify -q refs/heads/desplegar/tallerperez
  grep -qF 'gh pr create --base main --head desplegar/tallerperez --title desplegar: tallerperez (solo-preparar)' "$STUB_LOG"
  # Segunda vez, en su rama: no abre otro PR.
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --json
  [ "$status" -eq 0 ]
  [ "$(grep -c 'pr create' "$STUB_LOG")" -eq 1 ]
  # Si gh falla, sale 4 con HERRAMIENTA.
  rm -f "$STUB_DIR/pr-abierto"
  STUB_GH_FALLA=1 run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = HERRAMIENTA ]
}

@test "desplegar: uso, slug inválido y los subcomandos del plan desplegar-comando-2 salen 2 sin tocar nada" {
  preparar_repo_hefesto
  run "$REPO/bin/hefesto" desplegar tallerperez
  [ "$status" -eq 2 ]
  [[ "$output" == *"USO"* ]]
  run "$REPO/bin/hefesto" desplegar 'x;y' --solo-preparar
  [ "$status" -eq 2 ]
  [[ "$output" == *"SLUG_INVALIDO"* ]]
  local s
  for s in --aplicar --cortar --retirar; do
    run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez "$s" --json
    [ "$status" -eq 2 ]
    [ "$(jq -r '.error.codigo' <<<"$output")" = NO_DISPONIBLE ]
  done
  [ -z "$(git -C "$REPO" status --porcelain)" ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
}

@test "solo-preparar: con las dos mitades descifra la privada (sops simulado), deriva con age-keygen -y y compara" {
  preparar_repo_hefesto
  "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr >/dev/null
  local k1="$BATS_TEST_TMPDIR/k1.txt" k2="$BATS_TEST_TMPDIR/k2.txt" antes
  # Dos pares de PRUEBA (nunca claves reales): k1 corresponde a una pública que se publica a mano; k2 no.
  age-keygen -o "$k1" 2>/dev/null
  age-keygen -o "$k2" 2>/dev/null
  age-keygen -y "$k1" > "$REPO/islas/tallerperez.age.pub"
  git -C "$REPO" commit -qam 'pub de k1'
  antes=$(sha256sum "$REPO/islas/tallerperez.age.pub" "$REPO/group_vars/contabo/secretos.sops.yaml")
  # sops entrega k1: coincide → sin_cambios.
  sops_simulado "$BATS_TEST_TMPDIR/s1" "$k1"
  PATH="$BATS_TEST_TMPDIR/s1:$PATH" run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.estado' <<<"$output")" = sin_cambios ]
  # sops entrega k2: no coincide → AGE_DISCREPANTE (3) y ninguna mitad cambia.
  sops_simulado "$BATS_TEST_TMPDIR/s2" "$k2"
  PATH="$BATS_TEST_TMPDIR/s2:$PATH" run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = AGE_DISCREPANTE ]
  [ "$(jq -r '.estado' <<<"$output")" = rechazada ]
  [ "$(sha256sum "$REPO/islas/tallerperez.age.pub" "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
  [[ "$output$stderr" != *AGE-SECRET-KEY* ]]
  # sops entrega algo que no es una privada age: tampoco deriva → AGE_DISCREPANTE, sin repetir lo recibido.
  printf 'AGE-SECRET-KEY-1NOESUNACLAVEVALIDA\n' > "$BATS_TEST_TMPDIR/basura.txt"
  sops_simulado "$BATS_TEST_TMPDIR/s3" "$BATS_TEST_TMPDIR/basura.txt"
  PATH="$BATS_TEST_TMPDIR/s3:$PATH" run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = AGE_DISCREPANTE ]
  [[ "$output$stderr" != *NOESUNACLAVE* ]]
  [ "$(sha256sum "$REPO/islas/tallerperez.age.pub" "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
  # Sin simular: la privada real de sops (la del primer --solo-preparar) no corresponde a la pública de k1.
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = AGE_DISCREPANTE ]
  [ "$(sha256sum "$REPO/islas/tallerperez.age.pub" "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
}

@test "solo-preparar: pública inválida con la privada presente → AGE_PUBLICA_INVALIDA (3) sin tocar ninguna mitad" {
  preparar_repo_hefesto
  "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr >/dev/null
  local malo antes
  for malo in 'age1pqnoesx25519' 'ssh-ed25519 AAAAC3Nza prueba' "age1$(printf 'b%.0s' {1..58})"; do
    printf '%s\n' "$malo" > "$REPO/islas/tallerperez.age.pub"
    git -C "$REPO" commit -qam "pub inválida"
    antes=$(sha256sum "$REPO/islas/tallerperez.age.pub" "$REPO/group_vars/contabo/secretos.sops.yaml")
    run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr --json
    [ "$status" -eq 3 ] || { echo "$malo: $status $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = AGE_PUBLICA_INVALIDA ]
    [ "$(sha256sum "$REPO/islas/tallerperez.age.pub" "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
  done
  en_sops tallerperez AGE_ISLA_KEY
}

@test "asignar: dos procesos en paralelo no se pisan (flock): uid, subred y puertos distintos y las dos filas" {
  preparar_repo_hefesto
  # yq lento: duerme 1 s antes de cada escritura (-i), para que sin candado los dos lean el mismo máximo antes de que
  # el otro escriba (sin flock esto da uid repetido; comprobado por el arquitecto).
  local real lento="$BATS_TEST_TMPDIR/lento"
  real=$(command -v yq)
  mkdir -p "$lento"
  printf '#!/usr/bin/env bash\nfor a in "$@"; do [[ $a == -i ]] && sleep 1; done\nexec %q "$@"\n' "$real" > "$lento/yq"
  chmod +x "$lento/yq"
  # 3>&-: bats no espera a los procesos de fondo por su descriptor 3.
  PATH="$lento:$PATH" "$REPO/bin/hefesto" asignar uno --json > "$BATS_TEST_TMPDIR/uno.json" 3>&- &
  local p1=$!
  PATH="$lento:$PATH" "$REPO/bin/hefesto" asignar dos --json > "$BATS_TEST_TMPDIR/dos.json" 3>&- &
  local p2=$!
  wait "$p1"
  wait "$p2"
  local a=$BATS_TEST_TMPDIR/uno.json b=$BATS_TEST_TMPDIR/dos.json
  [ "$(jq -r '.nueva' "$a")" = true ] && [ "$(jq -r '.nueva' "$b")" = true ]
  [ "$(jq -r '.uid' "$a")" != "$(jq -r '.uid' "$b")" ]
  [ "$(jq -r '.subred' "$a")" != "$(jq -r '.subred' "$b")" ]
  [ "$(jq -n --slurpfile x "$a" --slurpfile y "$b" '[$x[0].puertos[], $y[0].puertos[]] | length == (unique | length)')" = true ]
  # Las dos filas quedaron escritas y coinciden con lo que contestó cada proceso.
  [ "$(yq -o json -I0 '.islas.uno.uid' "$REPO/islas/_asignaciones.yml")" = "$(jq -r '.uid' "$a")" ]
  [ "$(yq -o json -I0 '.islas.dos.uid' "$REPO/islas/_asignaciones.yml")" = "$(jq -r '.uid' "$b")" ]
  # El candado vive dentro de .git (nunca se versiona) y no deja nada en el árbol.
  [ -f "$REPO/.git/hefesto-asignaciones.lock" ]
  [ -z "$(git -C "$REPO" status --porcelain -- islas/ | grep -v '_asignaciones.yml')" ]
}

@test "asignar: si otro proceso tiene el candado más que la espera, ASIGNACION_OCUPADA (3) sin escribir" {
  preparar_repo_hefesto
  local antes
  antes=$(sha256sum "$REPO/islas/_asignaciones.yml")
  flock "$REPO/.git/hefesto-asignaciones.lock" sleep 3 3>&- &
  local p=$!
  sleep 0.5
  HEFESTO_ASIGNAR_ESPERA=1 run "$REPO/bin/hefesto" asignar nueva
  [ "$status" -eq 3 ]
  [[ "$output" == *"ASIGNACION_OCUPADA"* ]]
  [ "$(sha256sum "$REPO/islas/_asignaciones.yml")" = "$antes" ]
  kill "$p" 2>/dev/null || true
  wait "$p" 2>/dev/null || true
}
```

**Verificación.**
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 2 --rojo 'bats tests/hefesto-desplegar.bats'` → `1..12`, los 12 `not ok`
  porque `bin/hefesto` todavía no tiene `asignar` ni `desplegar` (corrido por el arquitecto sobre el código de A).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 2 'bats tests/hefesto-desplegar.bats'` → `1..12`, todos `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 2 'shellcheck bin/hefesto scripts/hefesto-asignar.sh scripts/hefesto-desplegar.sh tests/stubs/hefesto-gh'` → sin salida, código 0.

**Aceptación.** 12 en verde; dos `asignar` en paralelo dan uid, subred y puertos distintos y las dos filas;
`ASIGNACION_OCUPADA` si el candado no se suelta a tiempo; con las dos mitades del par, la privada (sops simulado o de
prueba) se deriva con `age-keygen -y` y se compara: igual → `sin_cambios`, distinta o que no deriva →
`AGE_DISCREPANTE`; pública inválida → `AGE_PUBLICA_INVALIDA`; una sola mitad → `AGE_INCOMPLETA`; en ningún rechazo
cambia una mitad; `grep -r AGE-SECRET-KEY` sobre el repo de prueba no encuentra nada; `--sin-pr` no llama a gh ni
empuja.

## Tarea 3: `hefesto desplegar <slug> --proyecto <ruta>` atómico (caso 1, hefesto-scaffold)

**Archivos.** Modificar `scripts/hefesto-desplegar.sh`; agregar el bloque de abajo al final de
`tests/hefesto-desplegar.bats`.

**Orden obligatorio** (todas las validaciones antes de cambiar de rama o escribir; los tests lo exigen):
1. `islas/<slug>.yml`: si **no existe**, es una isla nueva y se sigue. Si existe y su `gestion` (por omisión
   `manual`) no es `comando` → `ISLA_MANUAL` (3).
2. `<ruta>/.scaffold-meta.json` y `<ruta>/graduacion/graduacion.json` existen (`-e`), si no `PROYECTO_INCOMPLETO` (1).
3. meta: legible y JSON que es un objeto (`jq -e 'type == "object"' "$meta" >/dev/null 2>&1`), si no `META_ILEGIBLE`
   (1); `esquema == 1`, si no `META_DESCONOCIDA` (1); `entidad == "hefesto"`, si no `ENTIDAD_NO_HEFESTO` (1). Ningún
   mensaje lleva la salida de jq.
4. `scripts/hefesto-graduacion.py --isla <slug> <ruta>/graduacion/graduacion.json` (plan `desplegar-comando`, tarea 2,
   con el `--isla` de la tarea 1 de este plan). Si sale ≠ 0, sus líneas van a stderr y el código es el de su última
   línea `error: <CODIGO>:` (`GRADUACION_ILEGIBLE`, `VOLCADO_FORMATO_DISTINTO`, `ESQUEMA_INVALIDO`,
   `GRADUACION_NO_APROBADA` o `COMPUERTA_COMMIT_DISTINTO`), salida 1. Si no reconoce la línea (incluido
   `ISLA_ILEGIBLE`, que es un archivo del repo roto y no una entrada rechazada): `HERRAMIENTA` (4). Con `--isla`, una
   isla que **ya existe** (`gestion: comando`, generada antes) con otro motor que `volcado.motor_destino` sale
   `VOLCADO_FORMATO_DISTINTO`: `--proyecto` no cambia el motor de una isla (eso es restaurar datos, fuera de
   alcance). Esto reemplaza los antiguos pasos 4 y 5: `estado`, `compuerta_e2e.commit == commit` y el esquema
   (con `puertos.health {puerto, ruta}` y `compuerta_e2e {commit, resultado, suites}`) los decide ese validador.
5. `meta.slug == graduacion.slug`, y `deIsla(graduacion.slug) == <slug>`, si no `SLUG_DISTINTO` (1). Regla exacta:
   `islaslug=$(sed -E 's/[^a-z0-9]+//g; s/^[0-9]+//' <<<"$pslug"); ((${#islaslug} >= 3)) || islaslug="app$islaslug";
   islaslug=${islaslug:0:20}`.
6. `imagen == "ghcr.io/buguenocesar92/<graduacion.slug>"`, si no `IMAGEN_DISTINTA` (1).
7. Ley 21.719: si `datos_personales.categorias` no está vacía (la condición es la lista, nunca un flag), exige
   `base_licitud` no vacía y `plan` intermedio o premium, si no `DATOS_PERSONALES_SIN_RESGUARDO` (1). El plan básico
   con categorías ya lo frena el esquema en el paso 4 (`ESQUEMA_INVALIDO`); este paso se queda como segunda barrera
   y es el que exige `base_licitud`, que el esquema de graduar no pide.
8. `islas/_presets.yml`: `.presets[meta.preset][volcado.motor_destino]` existe, si no `PRESET_NO_SOPORTADO` (1).
9. `islas/<slug>.age.pub` existe, si no `SIN_PREPARAR` (3).
10. **Inicio de la transacción.** `arbol_limpio islas/<slug>.yml islas/_asignaciones.yml <SECRETOS_REL>`;
    `TRABAJO=$(mktemp -d -p "$GITDIR" hefesto-desplegar.XXXXXX)` y `trap 'rm -rf "$TRABAJO"' EXIT`; anotar
    `rama_ini` (`git symbolic-ref --short HEAD`), si `desplegar/<slug>` ya existía, y si `islas/<slug>.yml` existía;
    cambiar a `desplegar/<slug>` y anotar `head_tx=$(git rev-parse HEAD)`. Desde aquí, **cualquier** `salir` con
    código ≠ 0 antes del commit llama a `deshacer`:
    `git checkout -q "$head_tx" -- islas/_asignaciones.yml "$SECRETOS_REL"`, la isla con
    `git checkout -q "$head_tx" -- islas/<slug>.yml` si existía o `rm -f islas/<slug>.yml` si no,
    `git reset -q -- <las tres rutas>`, `git switch -q "$rama_ini"` y, si la rama la creó esta corrida y sigue en
    `head_tx`, `git branch -q -D desplegar/<slug>`. El error que se informa es el original (no el del deshacer).
11. `hefesto-asignar.sh <slug> --puertos 2 --json` (toma su propio candado).
12. Armar la isla con jq (claves en este orden, el test compara contra `isla-comando.yml`): `slug, entidad: hefesto,
    gestion: comando, cliente, canal, entrada: tunel, runner: false, uid, puerto (puertos[0]), subred, dominio:
    <slug>.hefesto-studio.cl, repo: buguenocesar92/<graduacion.slug>, motor: volcado.motor_destino, recursos: planes[plan], puertos.admin {puerto:
    puertos[1], dominio: admin-<slug>.hefesto-studio.cl, solo_vpn: true}, env {APP_ENV: production}, smoke: presets[preset].smoke (argv `[php, artisan, smoke]`),
    secretos_requeridos: preset.secretos + [CLOUDFLARED_TUNNEL_TOKEN], secretos_archivos.cloudflared {uid 65532, gid
    65532, archivos {tunnel_token: CLOUDFLARED_TUNNEL_TOKEN}}, datos_personales ({tiene: true, categorias,
    base_licitud} o {tiene: false}), dominios [{nombre: hefesto-studio.cl, dueno_registro: hefesto}], costo {plan, extras: []}, respaldo {plan,
    dumps: [preset.dump + {nombre: <slug>, contenedor: <slug>-db}], excluir: [/srv/islas/<slug>/datos/<preset.datos>]},
    graduacion {aprobacion_cliente: copia exacta de graduacion.json → aprobacion_cliente (fecha, rol, referencia)}`.
    `fecha` y `referencia` son strings: en el YAML tienen que quedar como texto (`yq -P` entrecomilla la fecha; el
    test lo comprueba validando el archivo generado contra isla-v1, que exige `type: string`). `puertos.health` de
    graduacion.json no pasa a la isla (isla-v1 no tiene ese campo).
13. Escribir a `"$TRABAJO/isla.yml"` (nunca en `islas/`): primera línea `# Generado por bin/hefesto desplegar <slug>
    --proyecto (gestion: comando): no editar a mano.` y luego `yq -P -o yaml '.'`. Validar con isla-v1 (si falla:
    `HERRAMIENTA` (4) y `deshacer`: es un defecto del comando). Igual byte a byte al existente → `sin_cambios`; si no,
    `mv "$TRABAJO/isla.yml" islas/<slug>.yml` (mismo sistema de archivos: renombre atómico) y `creada`/`actualizada`.
14. `isla-secretos.sh <slug> <preset.secretos…>` (genera solo los que faltan; si falla → `HERRAMIENTA` (4) y
    `deshacer`). `CLOUDFLARED_TUNNEL_TOKEN` ausente en sops → `pendientes`. `archivos=(islas/<slug>.yml
    islas/_asignaciones.yml <SECRETOS_REL>)`, commit `desplegar <slug>: isla desde el proyecto graduado` (**fin de la
    transacción**: después del commit ya no se deshace), push/PR como en la tarea 2.

**Bloque que se agrega a `tests/hefesto-desplegar.bats`:**

```bash

# --- tarea 3: --proyecto (caso 1, hefesto-scaffold) ------------------------------------------------------------------

FX="$RAIZ/tests/fixtures/esquemas"
FG="$RAIZ/tests/fixtures/graduacion"

# proyecto_falso <dir> [jq sobre graduacion.json] [jq sobre .scaffold-meta.json]: proyecto graduado de taller-perez
# (isla tallerperez) con el graduacion.json aprobado del fixture (categorías de datos personales, plan intermedio).
proyecto_falso() {
  local d=$1
  mkdir -p "$d/graduacion"
  jq -n '{esquema: 1, scaffold: {commit: "desconocido", rama: "develop"}, generado_el: "2026-11-28T00:00:00-03:00",
    nombre: "Taller Perez", slug: "taller-perez", entidad: "hefesto", preset: "completo", frontend: "blade",
    opcionales: {}, puertos: {app: 8010, db: 5442}, herramientas: {php: "8.5.0", node: "v24.0.0"}}' |
    jq "${3:-.}" > "$d/.scaffold-meta.json"
  jq "${2:-.}" "$FG/aprobado.json" > "$d/graduacion/graduacion.json"
}

# preparado: repo de prueba con tallerperez ya en --solo-preparar (commit en desplegar/tallerperez).
preparado() {
  preparar_repo_hefesto
  "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr >/dev/null
  P="$BATS_TEST_TMPDIR/taller-perez"
}

@test "proyecto: genera islas/tallerperez.yml (tunel, admin solo VPN, postgres, intermedio) y los secretos del preset" {
  preparado
  proyecto_falso "$P"
  # islas/tallerperez.yml no existe: es una isla nueva, no un rechazo.
  [ ! -e "$REPO/islas/tallerperez.yml" ]
  # TMPDIR inexistente: si algo del comando usara /tmp (mktemp sin -p), fallaría.
  TMPDIR="$BATS_TEST_TMPDIR/no-existe" run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '{accion, slug, estado, rama, archivos, pendientes, error}' <<<"$output")" = \
    '{"accion":"proyecto","slug":"tallerperez","estado":"creada","rama":"desplegar/tallerperez","archivos":["islas/tallerperez.yml","islas/_asignaciones.yml","group_vars/contabo/secretos.sops.yaml"],"pendientes":["CLOUDFLARED_TUNNEL_TOKEN"],"error":null}' ]
  # La isla es exactamente la del fixture de isla-v1 (mismo contenido JSON) y lleva la marca de generada.
  [ "$(yq -o json -I0 '.' "$REPO/islas/tallerperez.yml" | jq -cS .)" = "$(yq -o json -I0 '.' "$FX/isla-comando.yml" | jq -cS .)" ]
  head -1 "$REPO/islas/tallerperez.yml" | grep -qF 'Generado por bin/hefesto desplegar tallerperez --proyecto'
  # La aprobación del cliente pasa tal cual de graduacion.json a la isla (graduacion.aprobacion_cliente), como texto.
  [ "$(yq -o json -I0 '.graduacion.aprobacion_cliente' "$REPO/islas/tallerperez.yml" | jq -cS .)" = \
    "$(jq -cS '.aprobacion_cliente' "$P/graduacion/graduacion.json")" ]
  [ "$(python3 -I -c 'import sys,yaml; print(type(yaml.safe_load(open(sys.argv[1]))["graduacion"]["aprobacion_cliente"]["fecha"]).__name__)' \
    "$REPO/islas/tallerperez.yml")" = str ]
  # Secretos aleatorios del preset completo + postgres en sops; ninguno en la salida.
  local v val
  for v in APP_KEY DB_PASSWORD REDIS_PASSWORD; do
    en_sops tallerperez "$v" || { echo "falta $v en sops"; false; }
    val=$(cd "$REPO" && sops decrypt --extract "[\"islas_secretos\"][\"tallerperez\"][\"$v\"]" group_vars/contabo/secretos.sops.yaml)
    [[ $output != *"$val"* ]]
  done
  run en_sops tallerperez DB_ROOT_PASSWORD
  [ "$status" -ne 0 ]
  [ "$(git -C "$REPO" log -1 --format=%s)" = 'desplegar tallerperez: isla desde el proyecto graduado' ]
  [ -z "$(git -C "$REPO" status --porcelain)" ]
}

@test "proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify" {
  preparado
  proyecto_falso "$P"
  "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr >/dev/null
  local lista
  lista=$(INFRA_REPO="$REPO" "$REPO/scripts/hefesto-islas-lista.py")
  [ "$(jq -c 'map(.slug)' <<<"$lista")" = '["portal","control","calify","tallerperez"]' ]
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$RAIZ/roles/islas/tasks/validar.yml" \
    -e "@$RAIZ/roles/islas/defaults/main.yml" -e "@$(vars_contabo)" -e islas_activo=true \
    -e "{\"islas_lista\": $lista}" -e "@$FX/secretos-prueba.json" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "proyecto: idempotente (sin_cambios, sin commit nuevo, mismas asignaciones)" {
  preparado
  proyecto_falso "$P"
  "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr >/dev/null
  local antes commits
  antes=$(sha256sum "$REPO/islas/tallerperez.yml" "$REPO/islas/_asignaciones.yml" "$REPO/group_vars/contabo/secretos.sops.yaml")
  commits=$(git -C "$REPO" rev-list --count HEAD)
  run "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(head -1 <<<"$output")" = 'DESPLEGAR proyecto tallerperez sin_cambios' ]
  [ "$(sed -n 2p <<<"$output")" = 'PENDIENTE CLOUDFLARED_TUNNEL_TOKEN' ]
  [ "$(sha256sum "$REPO/islas/tallerperez.yml" "$REPO/islas/_asignaciones.yml" "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
  [ "$(git -C "$REPO" rev-list --count HEAD)" = "$commits" ]
}

@test "proyecto: una isla ya generada con otro motor que el del volcado sale VOLCADO_FORMATO_DISTINTO y no se reescribe" {
  preparado
  proyecto_falso "$P"
  "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr >/dev/null
  # La isla generada declara el motor de destino del volcado.
  [ "$(yq '.motor' "$REPO/islas/tallerperez.yml")" = postgres ]
  local antes commits
  antes=$(sha256sum "$REPO/islas/tallerperez.yml" "$REPO/islas/_asignaciones.yml" "$REPO/group_vars/contabo/secretos.sops.yaml")
  commits=$(git -C "$REPO" rev-list --count HEAD)
  # El mismo proyecto, graduado ahora hacia MariaDB (par coherente): la isla existe y es postgres.
  proyecto_falso "$P" '.volcado.motor_destino = "mariadb" | .volcado.formato = "mariadb-dump-sql"'
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 1 ] || { echo "$status $output $stderr"; false; }
  [ "$(jq -r '.error.codigo' <<<"$output")" = VOLCADO_FORMATO_DISTINTO ]
  [ "$(jq -r '.estado' <<<"$output")" = rechazada ]
  [[ "$stderr" == *"la isla tallerperez no declara el motor de destino del volcado"* ]]
  [ "$(sha256sum "$REPO/islas/tallerperez.yml" "$REPO/islas/_asignaciones.yml" "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$antes" ]
  [ "$(git -C "$REPO" rev-list --count HEAD)" = "$commits" ]
  [ -z "$(git -C "$REPO" status --porcelain)" ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = desplegar/tallerperez ]
}

@test "proyecto: rechaza cada entrada inválida con su código, sin escribir nada ni cambiar de rama" {
  preparado
  git -C "$REPO" switch -q main
  # La pública ya está en main para que el rechazo sea por el proyecto y no por SIN_PREPARAR.
  git -C "$REPO" checkout -q desplegar/tallerperez -- islas/tallerperez.age.pub
  git -C "$REPO" commit -qm 'pub en main'
  local grad meta codigo rc
  while IFS='@' read -r grad meta codigo rc; do
    rm -rf "$P"
    proyecto_falso "$P" "$grad" "$meta"
    run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
    [ "$status" -eq "$rc" ] || { echo "$codigo: salió $status: $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = "$codigo" ] || { echo "$grad / $meta → $output"; false; }
    [ "$(jq -r '.estado' <<<"$output")" = rechazada ]
    [ ! -e "$REPO/islas/tallerperez.yml" ]
    [ -z "$(git -C "$REPO" status --porcelain)" ] || { echo "$codigo dejó cambios"; false; }
    [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
  done <<'CASOS'
.estado = "rechazado" | .motivo = "faltan pasos: compuerta"@.@GRADUACION_NO_APROBADA@1
.compuerta_e2e.commit = ("f" * 40)@.@COMPUERTA_COMMIT_DISTINTO@1
.entidad = "muni"@.@ESQUEMA_INVALIDO@1
.compuerta_e2e.resultado = "rojo"@.@ESQUEMA_INVALIDO@1
.puertos.health = 8080@.@ESQUEMA_INVALIDO@1
del(.volcado.conteos)@.@ESQUEMA_INVALIDO@1
.volcado.formato = "mariadb-dump-sql"@.@VOLCADO_FORMATO_DISTINTO@1
.volcado.motor_destino = "mariadb"@.@VOLCADO_FORMATO_DISTINTO@1
.volcado.formato = "pg_dump -Fc"@.@ESQUEMA_INVALIDO@1
del(.volcado.motor_destino)@.@ESQUEMA_INVALIDO@1
.@.entidad = "muni"@ENTIDAD_NO_HEFESTO@1
.@.esquema = 2@META_DESCONOCIDA@1
.@.preset = "astro-react"@PRESET_NO_SOPORTADO@1
del(.aprobacion_cliente)@.@ESQUEMA_INVALIDO@1
.aprobacion_cliente.rol = "Gerente 12.345.678-5"@.@ESQUEMA_INVALIDO@1
.aprobacion_cliente.referencia = "ACTA-2026-0042"@.@ESQUEMA_INVALIDO@1
.slug = "-taller-perez"@.slug = "-taller-perez"@ESQUEMA_INVALIDO@1
.slug = "Taller_Perez"@.slug = "Taller_Perez"@ESQUEMA_INVALIDO@1
.@.slug = "otro-cliente"@SLUG_DISTINTO@1
.slug = "otro-cliente" | .cliente = "otro-cliente"@.slug = "otro-cliente"@SLUG_DISTINTO@1
.imagen = "ghcr.io/buguenocesar92/otra"@.@IMAGEN_DISTINTA@1
.plan = "basico"@.@ESQUEMA_INVALIDO@1
.mvp_origen.version = null@.@ESQUEMA_INVALIDO@1
del(.datos_personales.base_licitud)@.@DATOS_PERSONALES_SIN_RESGUARDO@1
CASOS
  # Sin graduacion.json.
  rm -f "$P/graduacion/graduacion.json"
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 1 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = PROYECTO_INCOMPLETO ]
}

@test "proyecto: sin --solo-preparar antes, con la isla manual o con el árbol sucio sale 3" {
  preparar_repo_hefesto
  P="$BATS_TEST_TMPDIR/taller-perez"
  proyecto_falso "$P"
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = SIN_PREPARAR ]
  # calify es manual (migrada, sin campo gestion: por omisión manual): el comando no la reescribe.
  run --separate-stderr "$REPO/bin/hefesto" desplegar calify --proyecto "$P" --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_MANUAL ]
  # Una isla con `gestion: manual` explícito, tampoco (solo se rechaza si EXISTE con gestion distinto de comando).
  printf 'slug: tallerperez\ngestion: manual\n' > "$REPO/islas/tallerperez.yml"
  git -C "$REPO" add islas/tallerperez.yml
  git -C "$REPO" commit -qm 'tallerperez manual'
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_MANUAL ]
  git -C "$REPO" rm -q islas/tallerperez.yml
  git -C "$REPO" commit -qm 'sin tallerperez'
  "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar --sin-pr >/dev/null
  printf '# cambio a mano\n' >> "$REPO/islas/_asignaciones.yml"
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = ARBOL_SUCIO ]
  [ ! -e "$REPO/islas/tallerperez.yml" ]
}

@test "proyecto: MariaDB de destino y sin datos personales → DB_ROOT_PASSWORD, dump root y plan básico" {
  preparado
  proyecto_falso "$P" '.volcado.motor_destino = "mariadb" | .volcado.formato = "mariadb-dump-sql" | .plan = "basico"
    | .datos_personales = {categorias: []}'
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  local i
  i=$(yq -o json -I0 '.' "$REPO/islas/tallerperez.yml")
  [ "$(jq -c '.secretos_requeridos' <<<"$i")" = '["APP_KEY","DB_PASSWORD","DB_ROOT_PASSWORD","REDIS_PASSWORD","CLOUDFLARED_TUNNEL_TOKEN"]' ]
  [ "$(jq -c '.respaldo' <<<"$i")" = \
    '{"plan":"basico","dumps":[{"motor":"mariadb","base":"sistema","usuario":"root","variable_clave":"MARIADB_ROOT_PASSWORD","nombre":"tallerperez","contenedor":"tallerperez-db"}],"excluir":["/srv/islas/tallerperez/datos/mariadb"]}' ]
  [ "$(jq -c '.datos_personales' <<<"$i")" = '{"tiene":false}' ]
  [ "$(jq -r '.motor' <<<"$i")" = mariadb ]
  [ "$(jq -c '.recursos' <<<"$i")" = '{"cpus":1,"memoria":"2G","pids":1024}' ]
  en_sops tallerperez DB_ROOT_PASSWORD
}

@test "proyecto: un slug de graduar con guiones y dígito inicial da un slug de isla válido para isla-v1 (Slug::deIsla)" {
  # 3d-taller-perez-2 cumple ^[a-z0-9][a-z0-9-]{1,62}$; deIsla quita guiones y dígitos iniciales → dtallerperez2.
  preparar_repo_hefesto
  "$REPO/bin/hefesto" desplegar dtallerperez2 --solo-preparar --sin-pr >/dev/null
  P="$BATS_TEST_TMPDIR/3d-taller-perez-2"
  proyecto_falso "$P" '.slug = "3d-taller-perez-2" | .cliente = "3d-taller-perez-2" | .imagen = "ghcr.io/buguenocesar92/3d-taller-perez-2"' \
    '.slug = "3d-taller-perez-2"'
  run "$REPO/scripts/hefesto-esquema.py" graduacion-v1 "$P/graduacion/graduacion.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Pedir la isla con el slug de graduar (con guiones) no vale: el de isla es el derivado.
  run --separate-stderr "$REPO/bin/hefesto" desplegar 3d-taller-perez-2 --proyecto "$P" --sin-pr --json
  [ "$status" -eq 2 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = SLUG_INVALIDO ]
  run --separate-stderr "$REPO/bin/hefesto" desplegar dtallerperez2 --proyecto "$P" --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -r '.estado' <<<"$output")" = creada ]
  run "$REPO/scripts/hefesto-esquema.py" isla-v1 "$REPO/islas/dtallerperez2.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(yq -o json -I0 '[.slug, .repo, .cliente, .dominio]' "$REPO/islas/dtallerperez2.yml")" = \
    '["dtallerperez2","buguenocesar92/3d-taller-perez-2","3d-taller-perez-2","dtallerperez2.hefesto-studio.cl"]' ]
}

@test "proyecto: sin --sin-pr empuja desplegar/tallerperez y reutiliza el PR que abrió --solo-preparar" {
  preparar_repo_hefesto
  P="$BATS_TEST_TMPDIR/taller-perez"
  proyecto_falso "$P"
  "$REPO/bin/hefesto" desplegar tallerperez --solo-preparar >/dev/null
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -r '.pr' <<<"$output")" = 'https://github.com/buguenocesar92/infra-contabo/pull/999' ]
  [ "$(grep -c 'pr create' "$STUB_LOG")" -eq 1 ]
  [ "$(git -C "$BATS_TEST_TMPDIR/remoto.git" rev-parse desplegar/tallerperez)" = "$(git -C "$REPO" rev-parse HEAD)" ]
}

@test "proyecto: .scaffold-meta.json o graduacion.json inexistente, ilegible o mal formado → su código, sin tocar nada" {
  preparado
  git -C "$REPO" switch -q main
  git -C "$REPO" checkout -q desplegar/tallerperez -- islas/tallerperez.age.pub
  git -C "$REPO" commit -qm 'pub en main'
  local caso codigo
  while read -r caso codigo; do
    rm -rf "$P"
    proyecto_falso "$P"
    case $caso in
      meta-inexistente) rm -f "$P/.scaffold-meta.json" ;;
      meta-mal-formado) printf '{"esquema": 1, "slug": ' > "$P/.scaffold-meta.json" ;;
      meta-no-objeto) printf '[1, 2]\n' > "$P/.scaffold-meta.json" ;;
      meta-ilegible) chmod 000 "$P/.scaffold-meta.json" ;;
      grad-inexistente) rm -f "$P/graduacion/graduacion.json" ;;
      grad-mal-formado) printf '{"version": "graduacion/v1", ' > "$P/graduacion/graduacion.json" ;;
      grad-ilegible) chmod 000 "$P/graduacion/graduacion.json" ;;
    esac
    if [[ $caso == *-ilegible && -r "$P/.scaffold-meta.json" && -r "$P/graduacion/graduacion.json" ]]; then
      continue # corre como root: chmod 000 no quita la lectura
    fi
    run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
    [ "$status" -eq 1 ] || { echo "$caso: salió $status: $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = "$codigo" ] || { echo "$caso → $output"; false; }
    [[ "$stderr" != *Expecting* && "$stderr" != *"parse error"* ]] || { echo "$caso filtra el parser: $stderr"; false; }
    [ ! -e "$REPO/islas/tallerperez.yml" ]
    [ -z "$(git -C "$REPO" status --porcelain)" ]
    [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
  done <<'CASOS'
meta-inexistente PROYECTO_INCOMPLETO
meta-mal-formado META_ILEGIBLE
meta-no-objeto META_ILEGIBLE
meta-ilegible META_ILEGIBLE
grad-inexistente PROYECTO_INCOMPLETO
grad-mal-formado GRADUACION_ILEGIBLE
grad-ilegible GRADUACION_ILEGIBLE
CASOS
}

@test "proyecto: si sops falla a mitad, rollback: el árbol, la rama y el registro quedan idénticos y nada usa /tmp" {
  preparado
  proyecto_falso "$P"
  local real falla="$BATS_TEST_TMPDIR/sopsfalla" rutas antes rama head
  real=$(command -v sops)
  mkdir -p "$falla"
  # sops simulado: el PRIMER `sops set` escribe de verdad (queda un secreto a medias en el archivo cifrado) y el
  # segundo falla, como una caída a mitad de isla-secretos.sh.
  cat > "$falla/sops" <<EOF
#!/usr/bin/env bash
if [[ \${1:-} == set ]]; then
  n=\$(cat "$BATS_TEST_TMPDIR/sets" 2>/dev/null || echo 0)
  echo \$((n + 1)) > "$BATS_TEST_TMPDIR/sets"
  if ((n >= 1)); then cat >/dev/null; exit 1; fi
fi
exec "$real" "\$@"
EOF
  chmod +x "$falla/sops"
  rutas=(islas/_asignaciones.yml islas/tallerperez.age.pub group_vars/contabo/secretos.sops.yaml)
  antes=$(cd "$REPO" && sha256sum "${rutas[@]}")
  rama=$(git -C "$REPO" rev-parse --abbrev-ref HEAD)
  head=$(git -C "$REPO" rev-parse HEAD)
  PATH="$falla:$PATH" TMPDIR="$BATS_TEST_TMPDIR/no-existe" \
    run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 4 ] || { echo "$status $output $stderr"; false; }
  [ "$(jq -r '.error.codigo' <<<"$output")" = HERRAMIENTA ]
  [ "$(jq -r '.estado' <<<"$output")" = rechazada ]
  # El primer secreto sí se escribió antes de la falla: el rollback lo deshizo.
  [ "$(cat "$BATS_TEST_TMPDIR/sets")" -ge 2 ]
  [ "$(cd "$REPO" && sha256sum "${rutas[@]}")" = "$antes" ]
  [ ! -e "$REPO/islas/tallerperez.yml" ]
  [ "$(yq '.islas | has("tallerperez")' "$REPO/islas/_asignaciones.yml")" = false ]
  [ -z "$(git -C "$REPO" status --porcelain --untracked-files=all)" ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = "$rama" ]
  [ "$(git -C "$REPO" rev-parse HEAD)" = "$head" ]
  # Los temporales vivían dentro del repo (.git/hefesto-desplegar.*) y no quedó ninguno.
  [ -z "$(find "$REPO/.git" -maxdepth 1 -name 'hefesto-desplegar.*')" ]
  # Un único mktemp, con -p dentro de .git, y ninguna ruta /tmp en los scripts del comando.
  [ "$(grep -c 'mktemp' "$RAIZ/scripts/hefesto-desplegar.sh")" -eq 1 ]
  grep -qF 'mktemp -d -p "$GITDIR" hefesto-desplegar.XXXXXX' "$RAIZ/scripts/hefesto-desplegar.sh"
  run grep -nE '/tmp|/var/tmp' "$RAIZ/scripts/hefesto-desplegar.sh" "$RAIZ/scripts/hefesto-asignar.sh" "$RAIZ/bin/hefesto"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # Con sops sano, la misma corrida termina bien: no quedó nada a medias que la bloquee.
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --proyecto "$P" --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.estado' <<<"$output")" = creada ]
}
```

**Verificación.**
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 3 --rojo 'bats tests/hefesto-desplegar.bats'` → `1..23`: fallan los 11
  de `--proyecto` (13 a 23) y siguen en verde los 12 de la tarea 2.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 3 'bats tests/hefesto-desplegar.bats'` → `1..23`, todos `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 3 'shellcheck scripts/hefesto-desplegar.sh'` → código 0.

**Aceptación.** 23 en verde; una isla sin `islas/<slug>.yml` se crea y una que existe con `gestion` distinto de
`comando` sale `ISLA_MANUAL`; `.scaffold-meta.json` inexistente, mal formado o ilegible y `graduacion.json`
inexistente, mal formado o ilegible salen cada uno con su código y sin el texto del parser; un `graduacion.json` con
`puertos.health` entero (forma vieja) sale `ESQUEMA_INVALIDO`; un volcado con el par motor/formato cruzado, o de
otro motor que el de la isla ya generada, sale `VOLCADO_FORMATO_DISTINTO` sin tocar nada, y la isla generada lleva
`motor` igual a `volcado.motor_destino`; con sops fallando a mitad, el árbol, la rama, `HEAD`,
`_asignaciones.yml` y `secretos.sops.yaml` quedan idénticos, no queda ningún `hefesto-desplegar.*` en `.git` y nada
usa `/tmp`; un slug de graduar con guiones da un slug de isla válido para isla-v1; la isla generada es exactamente
`isla-comando.yml` y pasa `roles/islas/tasks/validar.yml` junto a las tres migradas; cada rechazo deja el repo en
`main` y sin cambios; la segunda corrida no hace commit.

## Tarea 4: lint, gitleaks y escáneres (tarea final)

**Archivos.** Ninguno nuevo: solo corregir lo que encuentren los comandos (sin tocar el alcance).

**Verificación** (en serie, una a la vez; las cinco primeras con el número `4`; las dos últimas con `final`):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 4 'make lint'` → `yamllint -s .`, `ansible-lint`, `islas-validar`,
  `make shellcheck` (incluye `bin/hefesto`, `scripts/*.sh` y `tests/stubs/*`) y `make secretos` (gitleaks) en verde.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 4 'make shellcheck'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 4 'make secretos'` → gitleaks sin hallazgos.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 4 'bats tests/hefesto-desplegar.bats tests/hefesto-islas.bats tests/hefesto-graduacion.bats tests/hefesto-esquemas.bats'` → todos `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b 4 'bash .superpowers/minimax/desplegar-comando/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt tests/*.bats'`
  → `COMPUERTA_SUITE_OK …`: cero fallos fuera de los IDs exactos (`archivo|nombre`) del `rojos-base.txt` **tal como
  lo dejó aprobado el plan `desplegar-comando`** (este plan no le agrega ni le quita líneas). Es la suite larga: una
  sola vez, sola (ninguna otra verificación corriendo a la vez), en segundo plano y con tiempo de espera amplio; el
  bloque de `verificacion.txt` tiene que traer la línea `COMPUERTA_SUITE_OK` **dentro** y `exit=0`. Si aparece un
  `ROJO_NUEVO`: es de este plan y se corrige; solo si se demuestra que también falla en la base de este plan (el
  último commit del plan `desplegar-comando`, en un `git worktree add --detach` aparte bajo `~/ai-worktrees/`, con
  la salida literal de bats pegada en `reporte.md`) se informa como rojo de la base, **sin** tocar `rojos-base.txt`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b final 'red-team-fuzzer .'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-b final 'universal-pattern-detector --with-semgrep .'`

**Aceptación.** Todo lo anterior con código 0; salida 1 de un escáner = hallazgo alto que se corrige en esta tarea.
`universal-pattern-detector` marcó en el prototipo (nivel bajo, no bloquea) un `main` de 55 líneas en
`scripts/hefesto-graduacion.py`: dejar `main` en 50 líneas o menos sacando a funciones la lectura de argumentos, la
pareja motor/formato y la comprobación de la isla.

## Reglas para el constructor

- **Empezar solo con el plan `desplegar-comando` aprobado y construido en esta rama** (ver Diagnóstico); si falta lo
  que aquel crea, parar y avisar, sin crearlo aquí.
- **Compuerta de entrega:** entradas `verificar.sh desplegar-comando-b 1 …`, `… 2 …`, `… 3 …`, `… 4 …` y `… final …` con
  código 0 en `verificacion.txt` (las de `--rojo` no cuentan). La tarea 4 se registra con `4`; `final` es solo para
  los dos escáneres. Si un comando falla, corregir y repetir **el mismo comando con el mismo número**.
- **`verificacion.txt` solo lo escribe `verificar.sh`.** Nunca editarlo, moverle líneas ni «emparejar» bloques a mano
  (en el plan `desplegar-comando` eso invalidó la evidencia y costó una ronda). Si un bloque quedó mal, se vuelve a
  correr el comando.
- **Las verificaciones van en serie:** un `verificar.sh` a la vez, nunca dos en paralelo ni una suite de fondo
  mientras corre otra (las salidas se mezclan en `verificacion.txt`).
- **Ningún rojo es «conocido» sin evidencia corrida en la base.** No agregar IDs a
  `.superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt` ni declarar un fallo «de entorno» o «de la
  base» sin la salida literal de bats sobre la base (ver tarea 4). Las cuentas de rojo esperado de cada tarea están
  en su «Verificación»: si el rojo real es otro, parar y anotarlo.
- Trabajar solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-comando`. Antes de empezar: `sesion estado .`;
  commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español. **Nunca** push, PR, CI ni
  `make apply`/`check`. Ningún comando corre `bin/hefesto desplegar` ni `asignar` sin `INFRA_REPO` apuntando a un repo
  de prueba (los tests ya lo hacen): contra el repo real crearía ramas, tocaría sops y tomaría el candado real.
- Prohibido leer `group_vars/*/secretos.sops.yaml` en claro y usar claves age reales: los tests crean las suyas
  (`preparar_repo`, `age-keygen -o "$BATS_TEST_TMPDIR/…"`). Los `sops` y `yq` simulados viven en `$BATS_TEST_TMPDIR`,
  nunca en `tests/stubs/` (los cargaría todo test que use `preparar_repo`).
- Nada en `/tmp`: ni en el comando (un único `mktemp -d -p "$GITDIR"`) ni en los tests (`$BATS_TEST_TMPDIR`).
- No modificar `scripts/isla-secretos.sh`, los roles, `islas/portal.yml`, `islas/control.yml`, `islas/calify.yml`,
  `scripts/hefesto-esquema.py`, `tests/hefesto-esquemas.bats` ni lo demás que creó el plan `desplegar-comando`, salvo
  lo que cada tarea dice: la tarea 1 cambia los dos esquemas, `scripts/hefesto-graduacion.py`,
  `tests/hefesto-graduacion.bats` y los fixtures que nombra; `tests/hefesto-desplegar.bats` es de este plan.
- Copiar el stub y los tests **exactos** del plan; si un test parece mal, no cambiarlo para que pase: anotarlo.
- Ningún script interpola entrada del usuario sin comillas ni la pasa a `eval`; slug y rutas se validan antes de
  usarse. Ningún secreto, clave age privada ni valor de sops en argv, logs ni salida; `age-keygen -y` siempre con
  `2>/dev/null`.
- Ya se corre dentro de carga-segura: no anidarlo.
- `.scaffold-meta.json` de prueba usa `preset: completo`; el motor sale siempre de `volcado.motor_destino`, nunca del
  preset ni del nombre del formato.

## Fuera de alcance

- **Restaurar el volcado según el motor** (`pg_restore` de un `pg_dump-custom`, `mariadb` de un
  `mariadb-dump-sql`), descifrarlo y comprobar `sha256` y conteos: es del carril `--aplicar`/`--cortar` (plan
  `desplegar-comando-2`). Este plan solo valida que motor, formato e isla sean coherentes.
- Cambiar el motor de una isla ya generada, declarar `motor` en las islas migradas (portal, control, calify) y atar
  `motor` con `respaldo.dumps[].motor` en isla-v1.
- El lado de graduar (`hefesto-scaffold`: `GraduacionJson::FORMATOS_VOLCADO`, su esquema y su ejemplo): lo cambia
  dev-2c con los mismos nombres finales.
- Todo lo del plan `desplegar-comando` (esquemas, validador de graduación, migración, `bin/hefesto`, `islas-lista`).
- **Plan `desplegar-comando-2`:** `--aplicar`, `--cortar`, `--retirar`, `hefesto estado`, túnel + DNS por la API de
  Cloudflare dentro de `--proyecto` (hasta entonces `CLOUDFLARED_TUNNEL_TOKEN` queda en `pendientes`),
  `--proyecto <repo>` (hoy solo ruta local) y que `--aplicar` falle si quedan `pendientes`.
- Serializar asignaciones **entre ramas o PRs distintos**: el candado serializa los procesos de un mismo checkout (y
  sus worktrees); dos ramas que asignan a la vez chocan en `_asignaciones.yml` al fusionar (conflicto de git
  visible), no en silencio.
- Deshacer un commit local ya hecho cuando falla el push o gh: se reintenta con la corrida siguiente.
- El generador de isla desde ficha (`--ficha`).

PLAN_LISTO
