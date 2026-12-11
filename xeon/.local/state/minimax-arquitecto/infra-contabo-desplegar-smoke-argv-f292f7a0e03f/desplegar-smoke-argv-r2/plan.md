# Plan desplegar-smoke-argv: el smoke se entrega como argv en firma-canales y tablero; la restauración sin SQL libre

> **r2 (2-dic):** mismo plan, resellado con la verificación remota (regla de César del 2-dic, 02:30), y la
> evidencia se arma desde cero en este slug `desplegar-smoke-argv-r2`. La base es `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`, anterior al trabajo.
> - Las tareas YA implementadas en commits posteriores a la base no se reescriben. Para cada una:
>   1. rojo: deja en el árbol la versión de la base SOLO de los archivos de implementación de esa tarea
>      (`git checkout 8b13d6d0e0a7 -- <archivos de implementación>`), con los tests en HEAD;
>   2. corre el comando literal de la tarea con `--rojo`;
>   3. restaura con `git checkout HEAD -- <esos archivos>` y corre el verde con el mismo comando literal.
>   Nunca commitees el estado de la base. Al terminar cada tarea, `git status` limpio.
>   Si un test no da rojo así, anótalo en reporte.md con la causa.
> - Las tareas o correcciones de revisión que falten se construyen con TDD normal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la
>   línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto). Worktree: `/home/cesar/ai-worktrees/infra-contabo-desplegar-smoke-argv`, rama
`feature/desplegar-smoke-argv` desde `feature/hefesto-desplegar` @ 8b13d6d (PR #66).

## Estado del carril (11-dic): base, sellado y commits bajo revisión

- **Base de la revisión: `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`.** Es la que declara este plan (`8b13d6d` es anterior al trabajo) y la que usaron todas las
  revisiones de este carril. El estado del carril se purgó el 10-dic y volvió sin sello válido (`critico-plan.txt` = «ninguno») y con
  `base.txt` = `3f3bf55` (merge-base con `main`), que no es la base de este carril: con ella el diff abarca 73 commits y 125 archivos
  de otros carriles. Por eso hoy (11-dic) se re-sella con la base de este plan, para que `revisar` vea solo el carril.
- **Commits bajo revisión y su tarea** (8 commits sobre `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`): `e01b2ed` Tarea 1 · `30d8cff` Tarea 2 · `f578710` Tarea 3 ·
  `98f14cb` Tarea 4 · `2c4b461` (yamllint: el patrón en shell del escalar plegado, Tareas 1 y 2) · `c161262` (tests y stub del argv de
  firma-canales, Tarea 1) · `e614eb1` (tests y stub del argv del tablero, Tarea 2) · `177d6bd` (Tarea 5: el `)` de más en
  `tests/islas-tablero-rol.bats`).
- **Sellado de hoy (11-dic):** `ARQ_CRITICA_PLAN=0` (la excepción de César) con la crítica hecha por **Antigravity directo** (cuenta 2,
  `agy2`, modelo `gemini-4-neon-high`, bajo `flock ~/.cache/agy1.turno`), porque hoy Copilot no tiene créditos y DeepSeek no tiene saldo,
  y Opus no se llama desde una sesión MiniMax. La crítica literal queda en `.superpowers/minimax/desplegar-smoke-argv-r2/critica-agy2-1.md` y su veredicto,
  más abajo, en «## Crítica del plan».
- **Estado frente al upstream:** los 8 commits ya están en `origin/feature/hefesto-desplegar` (PR #76 fusionado) y en `main` por el
  PR #66. Este carril no publica nada: sin push, sin PR, sin merge.
- Las revisiones anteriores de este carril están copiadas en `.superpowers/minimax/desplegar-smoke-argv-r2/anexo-revisiones-anteriores.md`; sus objetos
  (el stub que aplanaba el argv y el `)` de más) ya están implementados en `c161262`, `e614eb1` y `177d6bd`.
## Diagnóstico

Corrida acotada (14 archivos bats del carril desplegar, 187 tests) en 8b13d6d: **un solo rojo**, el 12.º de la suite:

```
not ok 146 proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify
# (in test file tests/hefesto-desplegar.bats, line 387)
# [ERROR]: ... ISLAS_SMOKE: isla tallerperez: ... smoke es un mapa {cmd, servicio, compose} con cmd ^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$ ...
# Origin: roles/islas/tasks/validar.yml:120:3
# assertion: isla.smoke is not defined or (islas_smoke.cmd | default('')) is string
```

Causa: dos contratos distintos para `smoke.cmd`.

- **Contrato vigente (argv)**, del carril desplegar-comando: `schemas/isla-v1.schema.json:391-427` define `smoke.cmd`
  como **arreglo** de 1 a 20 cadenas: `cmd[0]` `^[A-Za-z0-9][A-Za-z0-9_:./=-]{0,99}$`, el resto
  `^-{0,2}[A-Za-z0-9][A-Za-z0-9_:./=-]{0,97}$`, y ninguno puede calzar con
  `(^|/)(sh|bash|dash|zsh|ash|ksh|mksh|busybox|env)$`, `^-[A-Za-z]*c[A-Za-z]*$` ni `^--?(command|init-file|rcfile)(=|$)`.
  `islas/_presets.yml:10,20` genera `smoke: {cmd: [php, artisan, smoke], servicio: api}` y
  `tests/fixtures/esquemas/isla-comando.yml:22` lo mismo. Ninguna isla real (`islas/*.yml`) declara `smoke`.
- **Contrato viejo (texto)**, en los carriles firma-canales y tablero, que todavía esperan una cadena con espacios:
  - `roles/islas/tasks/validar.yml:120-145` (assert `ISLAS_SMOKE`: `cmd is string` y la regex con espacio) → **el rojo**.
  - `roles/islas/files/isla-desplegar:215-239`: `jq … (.smoke.cmd // "") … join("|")` (con un arreglo, `join` falla y
    `campos` queda vacío → `DESPLIEGUE_FALLIDO etapa=configuracion` en **toda** isla con smoke argv: bug latente de
    producción), `re_smoke` de cadena en :236-237 y `read -r -a smoke_cmd <<<"$SMOKE_CMD"` en :239.
  - `roles/islas/templates/desplegar.json.j2:10-14`: pasa `isla.smoke.cmd` tal cual (con argv ya sale arreglo; se
    mantiene).
  - `roles/islas/tasks/tablero-validar.yml:88-97`: `smoke.cmd is string` + regex de cadena.
  - `roles/islas/templates/tablero.json.j2:22`: `'cmd': s.cmd … else ''` (el valor por omisión es una cadena).
  - `roles/islas/files/islas-tablero:84` `def cmd_ok: (type == "string") and test(...)` y `:286-290`
    `cmd=$(jq -r '.cmd')` + `read -r -a palabras <<<"$cmd"`.
  - Fixtures de tests con `"cmd": "php artisan smoke"` (cadena): `tests/islas-desplegar-rol.bats:40,43,56-59,86,90,98`,
    `tests/isla-desplegar-smoke.bats:29`, `tests/isla-desplegar-firma.bats:224,329-330`,
    `tests/islas-tablero-rol.bats:15,66,75,78`, `tests/tablero-ayudante.bash:39`,
    `tests/islas-tablero-medir.bats:155`.
  - README: `README.md:1878-1879` documenta `smoke: {cmd: php artisan smoke, servicio: app}` (cadena) y `:1914`.
- **Restauración (SQL libre por texto)**: el esquema ya dice en `schemas/isla-v1.schema.json:340-362` que cada conteo
  es `{dump, tabla, minimo}` («quien restaura arma SELECT count(*) FROM <tabla>. No hay SQL libre»,
  `additionalProperties: false`), pero:
  - `roles/respaldos/files/hefesto-restauracion:30` `REGEX_CONSULTA='^[Ss][Ee][Ll][Ee][Cc][Tt][[:space:]][^;]{1,1000}$'`,
    `:94-101` acepta `consulta` como alternativa a `tabla` y `:170-180` la ejecuta tal cual (`sql=$consulta`).
  - `roles/respaldos/tasks/restauracion-validar.yml:11-22,39,48` acepta y valida `consulta` con
    `restauracion_regex_consulta`.
  - Tests: `tests/restauracion-isla.bats:65,97,242-244`, `tests/restauracion-isla-rol.bats:14,50,64,71-73`.
  - README `:827,830-831` documenta `consulta`.
  Ninguna isla real declara `respaldo.conteos` (`grep -rn consulta islas/` vacío), así que retirar `consulta` no rompe
  datos. La consulta que queda es fija (`SELECT count(*) FROM <tabla>` con `<tabla>` validada por `REGEX_TABLA`) y viaja
  como **un solo elemento de argv** a `psql -c` / `mariadb -e` (`consultar`, `:133-139`, ya sin shell).

Los otros 11 rojos conocidos de la suite completa son de entorno y no se tocan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es alinear validadores y lectores al contrato argv que ya fija el
  esquema y retirar un campo; un arreglo de contrato no es un patrón. Las validaciones viven en tres lenguajes
  distintos (Jinja/Ansible, jq, bash) por diseño de defensa en capas, y unificarlas no es posible sin un intérprete
  común.

## Contrato argv que implementan todas las capas (copiar tal cual)

- `smoke.cmd`: lista (no cadena, no mapa) de **1 a 20** cadenas.
- `cmd[0]`: `^[A-Za-z0-9][A-Za-z0-9_:./=-]{0,99}$`.
- `cmd[1..]`: `^-{0,2}[A-Za-z0-9][A-Za-z0-9_:./=-]{0,97}$`.
- Ningún elemento calza (búsqueda, no anclada al inicio salvo lo indicado) con:
  `(^|/)(sh|bash|dash|zsh|ash|ksh|mksh|busybox|env)$` · `^-[A-Za-z]*c[A-Za-z]*$` · `^--?(command|init-file|rcfile)(=|$)`.
- Una cadena (`"php artisan smoke"`) es **inválida**: no hay compatibilidad hacia atrás (ninguna isla real la usa).
- Se ejecuta como `docker compose … exec -T <servicio> "${cmd[@]}"`: cada elemento es un argumento, nunca pasa por shell.

## Tarea 1: firma-canales (rol islas `validar.yml` + `isla-desplegar`) en argv — cierra el rojo 12

Archivos: `roles/islas/tasks/validar.yml`, `roles/islas/files/isla-desplegar`, `tests/islas-desplegar-rol.bats`,
`tests/isla-desplegar-firma.bats`, `tests/isla-desplegar-smoke.bats`.

1. Tests primero. Agregar al final de `tests/islas-desplegar-rol.bats`:

```bash
@test "validar: smoke.cmd es argv (lista sin shell); una cadena, un intérprete o una palabra rara fallan con ISLAS_SMOKE" {
  local mod isla
  isla=$(jq -c '. + {smoke: {cmd: ["php", "artisan", "smoke", "--formato=json"], servicio: "api"}}' <<<"$ISLA")
  run validar "[$isla]"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  for mod in \
    '.smoke = {cmd: "php artisan smoke"}' \
    '.smoke = {cmd: []}' \
    '.smoke = {cmd: {"0": "php"}}' \
    '.smoke = {cmd: ["php", 42]}' \
    '.smoke = {cmd: ["php artisan smoke"]}' \
    '.smoke = {cmd: ["-php"]}' \
    '.smoke = {cmd: ["sh", "-c", "id"]}' \
    '.smoke = {cmd: ["/bin/bash", "x"]}' \
    '.smoke = {cmd: ["env", "id"]}' \
    '.smoke = {cmd: ["php", "-ec", "x"]}' \
    '.smoke = {cmd: ["php", "--rcfile=x"]}' \
    '.smoke = {cmd: ["php", "$(id)"]}' \
    '.smoke = {cmd: ["php", "a;b"]}' \
    '.smoke = {cmd: [range(21) | "a"]}'; do
    isla=$(jq -c "$mod" <<<"$ISLA")
    run validar "[$isla]"
    [ "$status" -ne 0 ] || { echo "pasó: $mod"; false; }
    [[ "$output" == *ISLAS_SMOKE* ]] || { echo "sin ISLAS_SMOKE: $mod"; echo "$output"; false; }
  done
  isla=$(jq -c '. + {smoke: {cmd: ["php", "artisan", "smoke"], servicio: "api"}}' <<<"$ISLA")
  conf "$isla"
  [ "$(jq -c .smoke "$BATS_TEST_TMPDIR/conf/desplegar.json")" = '{"cmd":["php","artisan","smoke"],"servicio":"api","compose":[]}' ]
}
```

   Agregar al final de `tests/isla-desplegar-firma.bats`:

```bash
@test "desplegar.json: smoke.cmd es argv; una cadena, un intérprete o una palabra con espacio fallan en configuracion" {
  local f
  for f in '.smoke = {"cmd": "php artisan smoke"}' '.smoke = {"cmd": []}' '.smoke = {"cmd": ["php artisan smoke"]}' \
    '.smoke = {"cmd": ["sh", "-c", "id"]}' '.smoke = {"cmd": ["/usr/bin/env", "id"]}' \
    '.smoke = {"cmd": ["php", "-ec", "x"]}' '.smoke = {"cmd": ["php", "--command=x"]}' \
    '.smoke = {"cmd": ["php", "a|b"]}' '.smoke = {"cmd": ["php", 7]}' '.smoke = {"cmd": ["php", "a\nb"]}' \
    '.smoke = {"cmd": ["-x"]}' '.smoke = {"cmd": [range(21) | "a"]}' '.smoke = {"cmd": {"0": "php"}}'; do
    conf "$f"
    run "$D" v1
    falla_configuracion v1 || { echo "pasó: $f"; false; }
  done
}
```

   Agregar al final de `tests/isla-desplegar-smoke.bats`:

```bash
@test "smoke.cmd es argv: cada elemento llega como un argumento a docker compose exec, opciones incluidas" {
  conf '.smoke.cmd = ["php", "artisan", "smoke", "--formato=json"]'
  run "$D" v1
  [ "$status" -eq 0 ] || { echo "$output"; cat "$STUB_LOG"; false; }
  grep -qxF "APP_REVISION=v1 $(BASE_COMPOSE) -f docker-compose.endurecido.yml exec -T app php artisan smoke --formato=json" "$STUB_LOG"
}
```

2. Fixtures existentes: **toda** cadena válida `"php artisan smoke"` / `"bin/smoke"` usada como smoke *válido* pasa a
   argv (`["php", "artisan", "smoke"]` / `["bin/smoke"]`) en `tests/islas-desplegar-rol.bats:40,43,56-59,86,90,98`
   (y las salidas esperadas de :89 y :93: `"cmd":["php","artisan","smoke"]` / `"cmd":["bin/smoke"]`),
   `tests/isla-desplegar-smoke.bats:29` y `tests/isla-desplegar-firma.bats:224,329-330`. Los casos *inválidos* que hoy
   son cadenas (`"php artisan smoke; id"`, `"$(id)"`, `.smoke = "php artisan smoke"`) se quedan como están: tienen
   que seguir fallando. En :56-59 y :329-330 (que prueban servicio/compose/extra) el `cmd` pasa a argv para que el
   caso falle por lo que dice probar.
3. `roles/islas/tasks/validar.yml:120-145`: reemplazar los dos asserts de `cmd` por el contrato argv, con
   `islas_smoke_cmd: "{{ (isla.smoke | default({})).cmd | default(none) }}"` en `vars` y, por ejemplo:
   - `isla.smoke is not defined or (islas_smoke_cmd is sequence and islas_smoke_cmd is not string and islas_smoke_cmd is not mapping)`
   - `isla.smoke is not defined or (islas_smoke_cmd | length >= 1 and islas_smoke_cmd | length <= 20)`
   - `isla.smoke is not defined or (islas_smoke_cmd | reject('string') | list | length == 0)`
   - `isla.smoke is not defined or (islas_smoke_cmd | first) is match(re_cmd0)`
   - `isla.smoke is not defined or (islas_smoke_cmd[1:] | reject('match', re_cmdn) | list | length == 0)`
   - `isla.smoke is not defined or (islas_smoke_cmd | select('search', re_shell) | list | length == 0)`
   con `re_cmd0: '^[A-Za-z0-9][A-Za-z0-9_:./=-]{0,99}$'`, `re_cmdn: '^-{0,2}[A-Za-z0-9][A-Za-z0-9_:./=-]{0,97}$'`,
   `re_shell: '(^|/)(sh|bash|dash|zsh|ash|ksh|mksh|busybox|env)$|^-[A-Za-z]*c[A-Za-z]*$|^--?(command|init-file|rcfile)(=|$)'`.
   Ojo: Jinja evalúa todo el `that`; cada línea que use `islas_smoke_cmd` debe estar guardada por el `or` previo y por
   el tipo (un `first` sobre `none` o un mapa explota con error, no con `ISLAS_SMOKE`: el test exige el mensaje). Si
   hace falta, encadenar con `and` dentro de una sola expresión. `fail_msg` describe: «cmd es una lista (argv) de 1 a
   20 palabras sin shell: cmd[0] ^[A-Za-z0-9][A-Za-z0-9_:./=-]{0,99}$, el resto ^-{0,2}[A-Za-z0-9][A-Za-z0-9_:./=-]{0,97}$,
   ningún intérprete (sh, bash, env…) ni -c».
4. `roles/islas/files/isla-desplegar:215-239`: en el `jq` de `campos`, `(.smoke.cmd // "")` se reemplaza por

```jq
(.smoke | if . == null then ""
  elif (.cmd | type) == "array" and (.cmd | length) >= 1 and (.cmd | length) <= 20
    and (.cmd | all(type == "string" and test("^[^\\s|@]+$"))) then .cmd | join(" ")
  else "@mal" end)
```

   (`@` no calza con ninguna palabra válida: es el centinela). En bash, después del `read` de `campos`:
   `[[ $SMOKE_CMD != @mal ]] || conf_mal "smoke.cmd tiene que ser una lista (argv)"`; `read -r -a smoke_cmd <<<"$SMOKE_CMD"`;
   validar `smoke_cmd[0]` con `re_cmd0`, cada `smoke_cmd[i>0]` con `re_cmdn` y **todos** contra `re_shell` (mismas
   tres regex del contrato, en variables bash), cada fallo → `conf_mal "smoke.cmd inválido"`. Se borra `re_smoke`.
   Actualizar el comentario de :214-215 (`"cmd":[…]`). Nada se ejecuta antes de validar.
5. Verificación (en este orden):
   1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 1 --rojo '~/bin/carga-segura desplegar-smoke-argv-t1 -- env PATH=/usr/bin:$PATH bats -f "smoke.cmd es argv" tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats'` → el comando falla (sale 0 el verificar).
   2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 1 '~/bin/carga-segura desplegar-smoke-argv-t1 -- env PATH=/usr/bin:$PATH bats tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/isla-desplegar.bats'` → salida 0.
   3. El rojo 12 en verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 1 '~/bin/carga-segura desplegar-smoke-argv-t1 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar.bats tests/hefesto-esquemas.bats'` → salida 0 (incluye `proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify`).
6. Criterios: los tres comandos registrados; `isla-desplegar` nunca interpreta `cmd` por shell; ninguna cadena pasa.
   Commit: `git commit --only -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats -m "islas: el smoke de firma-canales se valida y ejecuta como argv, el contrato de isla-v1"`.

## Tarea 2: tablero (validación, plantilla e `islas-tablero`) en argv

Archivos: `roles/islas/tasks/tablero-validar.yml`, `roles/islas/templates/tablero.json.j2`,
`roles/islas/files/islas-tablero`, `tests/islas-tablero-rol.bats`, `tests/tablero-ayudante.bash`,
`tests/islas-tablero-medir.bats`, `tests/islas-tablero-salud.bats`.

1. Tests primero. Agregar al final de `tests/islas-tablero-rol.bats`:

```bash
@test "tablero: smoke.cmd es argv; la plantilla lo copia y la validación rechaza cadenas e intérpretes" {
  local caso
  run plantilla tablero.json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  jq -e '.islas[0].smoke.cmd == ["php", "artisan", "smoke"]' "$BATS_TEST_TMPDIR/tablero.json"
  run validar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  for caso in \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = "php artisan smoke"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = []' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = ["php artisan"]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = ["bash", "-c", "id"]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = ["php", "-lc", "x"]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = ["php", 1]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = [range(21) | "a"]' <<<"$CALIFY")]}"; do
    run validar -e "$caso"
    [ "$status" -ne 0 ] || { echo "pasó: $caso"; false; }
  done
}
```

   Agregar al final de `tests/islas-tablero-medir.bats`:

```bash
@test "tablero: smoke.cmd es argv en la configuración; una cadena o un intérprete salen 2 sin medir" {
  local f
  for f in '.islas[0].smoke.cmd = "php artisan smoke"' '.islas[0].smoke.cmd = []' \
    '.islas[0].smoke.cmd = ["sh", "-c", "id"]' '.islas[0].smoke.cmd = ["php", "--init-file=x"]' \
    '.islas[0].smoke.cmd = ["php", "a b"]' '.islas[0].smoke.cmd = ["php", "a\nb"]' \
    '.islas[0].smoke.cmd = [range(21) | "a"]'; do
    conf_tablero "$f"
    run "$T" medir
    [ "$status" -eq 2 ] || { echo "pasó: $f"; false; }
  done
}
```

   Agregar al final de `tests/islas-tablero-salud.bats`:

```bash
@test "tablero: smoke.cmd es argv y cada elemento llega como un argumento al exec de la isla" {
  conf_tablero '.islas[0].smoke.cmd = ["php", "artisan", "smoke", "--formato=json"]'
  smoke calify '{"chequeo":"rutas","ok":true,"ms":12}'
  medir
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qE ' exec -T app php artisan smoke --formato=json$' "$STUB_LOG"
}
```

2. Fixtures: `"cmd": "php artisan smoke"` → `"cmd": ["php", "artisan", "smoke"]` en `tests/tablero-ayudante.bash:39`,
   `tests/islas-tablero-rol.bats:15,66,75,78` (también la salida esperada) y en el caso válido de
   `tests/islas-tablero-medir.bats:155` (`.islas[0].smoke = {"cmd": ["php", "artisan", "smoke"]}`: debe seguir
   fallando por faltar servicio/compose). Los casos inválidos con cadena (`; id`, `$(id)`, `42`) se quedan.
3. `roles/islas/tasks/tablero-validar.yml:88-97`: mismo contrato argv que la Tarea 1 (lista 1-20, `re_cmd0`, `re_cmdn`,
   `re_shell` en `vars`), guardado por `(smoke is none) or (…)`. Actualizar `fail_msg`.
4. `roles/islas/templates/tablero.json.j2:22`: el valor por omisión de `cmd` pasa de `''` a `[]` (la validación ya
   exige `cmd`; nunca debe salir una cadena).
5. `roles/islas/files/islas-tablero`: en el `jq` de validación (:84) `cmd_ok` pasa a
   `(type == "array") and (length >= 1) and (length <= 20) and (.[0] | type == "string" and test(<re_cmd0>)) and
   (.[1:] | all(type == "string" and test(<re_cmdn>))) and (all(.[]; (type == "string") and (test(<re_shell>) | not)))`
   (las mismas tres regex, escapadas para jq). En `medir_salud` (:286-290) se borra `cmd=$(…'.cmd')` y
   `read -r -a palabras <<<"$cmd"`; se usa `mapfile -t palabras < <("$JQ" -r '.cmd[]' <<<"$smoke")` (seguro: la
   configuración ya pasó `cmd_ok`, ningún elemento trae salto de línea).
6. Verificación:
   1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 2 --rojo '~/bin/carga-segura desplegar-smoke-argv-t2 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats'` → el comando falla.
   2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 2 '~/bin/carga-segura desplegar-smoke-argv-t2 -- env PATH=/usr/bin:$PATH bats tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-etapas.bats'` → salida 0.
7. Commit: `git commit --only -- roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 roles/islas/files/islas-tablero tests/islas-tablero-rol.bats tests/tablero-ayudante.bash tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats -m "islas: el tablero lee y corre el smoke como argv, igual que isla-v1 e isla-desplegar"`.

## Tarea 3: restauración sin `consulta` ni `REGEX_CONSULTA`

Archivos: `roles/respaldos/files/hefesto-restauracion`, `roles/respaldos/tasks/restauracion-validar.yml`,
`tests/restauracion-isla.bats`, `tests/restauracion-isla-rol.bats`.

1. Tests primero. Agregar al final de `tests/restauracion-isla.bats`:

```bash
@test "probar: no hay SQL libre; un conteo con consulta invalida la configuración y no corre nada" {
  local malo
  for malo in '[{"dump": "calify", "consulta": "SELECT count(*) FROM evaluaciones", "minimo": 0}]' \
    '[{"dump": "calify", "tabla": "usuarios", "consulta": "SELECT 1", "minimo": 1}]' \
    '[{"dump": "calify", "tabla": "usuarios", "minimo": 1, "extra": 1}]'; do
    config true "$malo"
    run "$HR" probar calify
    [ "$status" -eq 2 ] || { echo "aceptó: $malo"; return 1; }
    [ "${lines[-1]}" = "RESTAURACION_FALLO etapa=config motivo=invalida" ]
  done
  run ! grep -q '^docker run' "$STUB_LOG"
  run ! grep -q 'REGEX_CONSULTA' "$HR"
}
```

   Agregar al final de `tests/restauracion-isla-rol.bats`:

```bash
@test "validar: no hay SQL libre; consulta o una clave desconocida en un conteo fallan" {
  local malo
  for malo in '[{"dump": "calify", "consulta": "SELECT count(*) FROM evaluaciones", "minimo": 0}]' \
    '[{"dump": "calify", "tabla": "usuarios", "minimo": 1, "extra": 1}]'; do
    run validar -e "$(con_conteos "$malo")"
    [ "$status" -ne 0 ] || { echo "aceptó: $malo"; return 1; }
    [[ "$output" == *"respaldo.conteos inválido"* ]] || { echo "sin mensaje: $malo"; return 1; }
  done
}
```

2. Fixtures: el conteo `consulta` válido pasa a `{"dump": "calify", "tabla": "evaluaciones", "minimo": 0}` en
   `tests/restauracion-isla.bats:65` (y :97 espera `-c SELECT count(\*) FROM evaluaciones`) y en
   `tests/restauracion-isla-rol.bats:14` (y la salida esperada de :50). El nombre del test de :64 pasa a
   «validar: acepta tabla con mínimo entero ≥ 0 sobre un dump de la isla». Los casos inválidos con `consulta`
   (`restauracion-isla.bats:242-244`, `restauracion-isla-rol.bats:71-73`) se quedan: siguen fallando.
3. `roles/respaldos/files/hefesto-restauracion`: borrar `REGEX_CONSULTA` (:30); en `validar_config` (:79-101) cada
   conteo debe tener exactamente las claves `dump`, `tabla`, `minimo` (jq: `(keys | sort) == ["dump","minimo","tabla"]`)
   y el `while` lee `dump tabla minimo` (sin `consulta`); en la ejecución (:170-180) `sql="SELECT count(*) FROM $tabla"`
   siempre (sin rama `consulta`) y el `jq` deja de emitir `.value.consulta`. `consultar` sigue pasando el SQL como un
   solo argumento (sin shell). Actualizar el comentario de :13 si nombra consultas.
4. `roles/respaldos/tasks/restauracion-validar.yml`: quitar los asserts de `consulta` (:11-13 con `selectattr('consulta')`,
   :14-16, :20-22) y `restauracion_regex_consulta` (:48); exigir `tabla` en todos
   (`rejectattr('tabla', 'defined') | list | length == 0`) y ninguna clave fuera de `dump`, `tabla`, `minimo`
   (p. ej. `restauracion_isla.conteos | map('dict2items') | map('map', attribute='key') | flatten | reject('in', ['dump', 'tabla', 'minimo']) | list | length == 0`).
   `fail_msg`: «Cada conteo es {dump: <un dump de la isla>, tabla: <tabla o esquema.tabla>, minimo: <entero ≥ 0>}; no
   hay SQL libre: se cuenta SELECT count(*) FROM <tabla>».
5. Verificación:
   1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 3 --rojo '~/bin/carga-segura desplegar-smoke-argv-t3 -- env PATH=/usr/bin:$PATH bats -f "no hay SQL libre" tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'` → el comando falla.
   2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 3 '~/bin/carga-segura desplegar-smoke-argv-t3 -- env PATH=/usr/bin:$PATH bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'` → salida 0.
   3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 3 '! ~/bin/carga-segura desplegar-smoke-argv-t3 -- grep -rn "REGEX_CONSULTA\|restauracion_regex_consulta" roles/'` → salida 0.
6. Commit: `git commit --only -- roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml tests/restauracion-isla.bats tests/restauracion-isla-rol.bats -m "respaldos: la prueba de restauración cuenta solo por tabla, sin SQL libre, como fija isla-v1"`.

## Tarea 4: README

Archivo: `README.md`.

1. `README.md:1878-1879`: el ejemplo pasa a `smoke: {cmd: [php, artisan, smoke], servicio: app}` y se dice que `cmd`
   es una lista (argv) de 1 a 20 palabras sin shell (ni `sh`/`bash`/`env`, ni `-c`); `:1914` igual (`{cmd: [...], servicio, compose}`).
2. `README.md:820-831` (sección «Prueba semanal de restauración de las islas»): se borra la línea del ejemplo con
   `consulta` y el párrafo dice que cada conteo es `{dump, tabla, minimo}` y la restauración corre
   `SELECT count(*) FROM <tabla>`; no hay SQL libre. Debe seguir conteniendo `{dump: calify, tabla: public.usuarios, minimo: 1}`.
3. Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 4 '~/bin/carga-segura desplegar-smoke-argv-t4 -- env PATH=/usr/bin:$PATH bats -f "document" tests/restauracion-isla-rol.bats tests/islas-canales-rol.bats && ~/bin/carga-segura desplegar-smoke-argv-t4 -- grep -qF "cmd: [php, artisan, smoke]" README.md && ! ~/bin/carga-segura desplegar-smoke-argv-t4 -- grep -qF "consulta: \"SELECT" README.md'` → salida 0.
4. Commit: `git commit --only -- README.md -m "docs: smoke.cmd es argv y los conteos de restauración son solo por tabla"`.

## Tarea 5: el caso de 21 argumentos del tablero vuelve a ser JSON válido

Archivo: `tests/islas-tablero-rol.bats` (una sola línea; ningún archivo de producción).

Diagnóstico: en `tests/islas-tablero-rol.bats:304`, el último caso del test «tablero: smoke.cmd es argv; la plantilla lo copia y la
validación rechaza cadenas e intérpretes» terminaba en `<<<"$CALIFY")]}}"`: el `)` sobrante entre `]` y `}` deja el `-e` con JSON inválido,
`ansible-playbook` falla al leer las variables y el caso «falla» sin llegar a la validación, así que no probaba el tope de 20 palabras de
`smoke.cmd`. El tope existe en la validación del tablero: `roles/islas/tasks/tablero-validar.yml:96`, `(smoke_cmd | length <= 20)` dentro
del assert de :94-100.

1. Cambio exacto (y único) de la línea 304:

```
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = [range(21) | \"a\"]' <<<\"$CALIFY\")]}"; do
```

   El `)` sobrante ya no está: el cambio está en HEAD (commit `177d6bd`, solo `tests/islas-tablero-rol.bats`). En este carril no se
   reescribe código: lo que queda es la evidencia TDD de esa línea.
2. Rojo por mutación (con la línea ya corregida): quitar temporalmente `and (smoke_cmd | length <= 20)` (con el ` and ` que lo precede) de
   `roles/islas/tasks/tablero-validar.yml:96`; con 21 veces `"a"` (cada una calza con `re_cmd0`/`re_cmdn` y ninguna con `re_shell`) la
   validación mutada acepta el caso y el test falla con `pasó: …`. Restaurar con `git checkout HEAD -- roles/islas/tasks/tablero-validar.yml`
   en el mismo bloque (con `trap`).
   - Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 5 --rojo '~/bin/carga-segura desplegar-smoke-argv-r2-t5 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats'` → el comando falla.
3. Verdes, con la validación en HEAD:
   - `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 5 '~/bin/carga-segura desplegar-smoke-argv-r2-t5 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats'` → salida 0 (mismo comando que el rojo).
   - `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 5 '~/bin/carga-segura desplegar-smoke-argv-r2-t5 -- env PATH=/usr/bin:$PATH bats --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats'` → salida 0 (el archivo entero salvo «Caddy real», que llama al docker real y queda para el CI).
4. Commit: ninguno nuevo en esta tarea (el código ya está en `177d6bd`); la evidencia es lo que se agrega hoy al slug.

## Final: escáneres y verificación en el CI del PR

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 final 'shellcheck -x roles/islas/files/isla-desplegar roles/islas/files/islas-tablero roles/respaldos/files/hefesto-restauracion'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-smoke-argv-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El último (el de `gh pr checks`) lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre `shellcheck` puntual y los dos escáneres.
- `make shellcheck`, `yamllint -s` de `roles/islas/tasks` y `roles/respaldos/tasks`, `make secretos` y el bats de los 15 archivos del carril (era 1 rojo de 187) los comprueba el CI del PR (job Tests).

Si un escáner marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con archivo:línea.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-smoke-argv`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`.
- TDD por tarea: test → rojo con `verificar.sh … --rojo` → implementación → verde → `git commit --only -- <rutas>`.
  Nunca `git add -A`, `reset`, `checkout` de archivos ajenos, push, merge ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación de cada tarea van envueltos en `~/bin/carga-segura` (según la regla de César del 2-dic), uno por comando simple; no anidar uno dentro de otro.
- **No editar** `.superpowers/minimax/desplegar-smoke-argv/verificacion.txt` a mano (solo `verificar.sh` escribe ahí),
  ni este plan, ni nada en `~/.claude/skills/**`.
- Nada contra producción: ni `make apply`, `make check`, `ansible-playbook` contra Contabo, ssh, docker (ni siquiera local) ni
  systemctl. Solo stubs de `tests/stubs/` y `ansible-playbook` en local (`tests/render/`).
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens; los fixtures usan valores falsos.
- No cambiar `schemas/isla-v1.schema.json` (es la fuente del contrato), ni `islas/*.yml`, ni `group_vars/`.
- Los bats que renderizan con ansible van con `PATH=/usr/bin:$PATH`.
- Si un comando no puede correr por el entorno (no por el código), registrarlo igual con `verificar.sh` y explicar la
  causa en el commit.
- Mensajes de commit en español, sin atribución a IA.

## Crítica del plan (11-dic): sin crítica externa, sellado con la excepción autorizada

**Hoy (11-dic) no hubo crítica externa.** Se intentó Antigravity directo —el método que pidió el coordinador: cuenta 2 (`agy2`) y cuenta 1
(`agy`), modelo `gemini-4-neon-high`, bajo `flock ~/.cache/agy1.turno`— y las dos cuentas respondieron `429 «Individual quota reached»`
(`RESOURCE_EXHAUSTED`; se restablece en 46 h). Las demás casas de la cadena de críticos tampoco pueden responder: Copilot no tiene créditos
hoy, DeepSeek está en 402 (sin saldo) y Opus no se llama desde una sesión MiniMax.

Por eso el sellado va con **`ARQ_CRITICA_PLAN=0`**, la excepción que César autorizó para esta tarea («si ningún crítico responde, `sellar` sale
con PLAN SIN CRÍTICA (código 6): en ese caso se usa `ARQ_CRITICA_PLAN=0` con el porqué escrito en el plan»), y este párrafo es el porqué. Lo que
decide si el carril va APROBADO es la revisión del código, que va por otra casa y con el diff del carril (base `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`, 21 archivos).

Efecto sobre el estado: `sellar` reinicia las rondas y borra las revisiones anteriores de este carril. Su texto no se pierde: queda copiado en
`.superpowers/minimax/desplegar-smoke-argv-r2/anexo-revisiones-anteriores.md` (el estado no se edita a mano).

## Fuera de alcance

- Los otros 11 rojos conocidos de la suite completa (`bats tests/`): son de entorno.
- `schemas/isla-v1.schema.json`, `islas/_presets.yml`, `bin/hefesto` y el generador de islas (carril desplegar-comando).
- Endurecer `REGEX_TABLA` de `hefesto-restauracion` para que calce exactamente con el esquema
  (`^(public\.)?[a-z_][a-z0-9_]{0,62}$`): hoy acepta cualquier esquema y mayúsculas; queda como seguimiento.
- Declarar `smoke` o `respaldo.conteos` en islas reales, encender el tablero, el timer de canales o la restauración.
- `roles/islas/files/islas-canales` (no lee `smoke`).
- Push, PR o merge a `feature/hefesto-desplegar`.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
