# Plan desplegar-smoke-argv-r3: re-evidencia del smoke en argv y la restauración sin SQL libre, más un test corregido

> **r3 (4-dic): re-evidencia; el único cambio es la Tarea 5 (un test, ningún archivo de producción): un solo commit.**
> `revisar` de `desplegar-smoke-argv-r2`
> rechazó por la **regla 9** de la compuerta (`comprobar-entrega.sh`: si hay espejo, `verificacion.txt` tiene que ser
> idéntico byte a byte): el espejo `verificacion.espejo` de r2 se creó a mitad del carril, así que no contiene la evidencia
> anterior y nunca va a coincidir. **Decisión del coordinador (4-dic):** r3 rehace con `verificar.sh`, sobre HEAD, los
> rojos y verdes de todas las tareas del plan r2 y el final local, para que la evidencia nueva quede entera en el espejo
> de `desplegar-smoke-argv-r3`. **No** se borra ni se toca ningún espejo, ni el `verificacion.txt`, `reporte.md` o
> `revision-*.md` de r2 (ni de `desplegar-smoke-argv`).
> - **HEAD esperado: `e614eb1`** (rama `feature/desplegar-smoke-argv`, PR #76 con los 3 jobs del CI en pass). Si al empezar
>   HEAD no es `e614eb1`: `git log --oneline -5` y salida 1 (bloqueo.md, PARA). Al cerrar, HEAD = `e614eb1` + 1 commit
>   (`git rev-list --count e614eb1..HEAD` = 1, el de la Tarea 5, que solo toca `tests/islas-tablero-rol.bats`).
> - **Sellado antes de construir; base de la revisión = la de r2: `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`.** El
>   arquitecto sella antes de construir: `sellar` con ARQ_CRITICA_PLAN=0 y base.txt 8b13d6d
>   (`ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-desplegar-smoke-argv desplegar-smoke-argv-r3 8b13d6d`,
>   o a mano tras `sellar`: `git rev-parse 8b13d6d > "$STATE/base.txt"`), y comprueba que el estado de
>   `desplegar-smoke-argv-r3` tenga `plan.md` y `base.txt`. Así `revisar` ve el diff completo del carril (8 commits con el
>   de la Tarea 5). El constructor no toca `base.txt`.
> - Commits del carril sobre la base y a qué tarea pertenecen (ya hechos, ninguno se repite):
>   `e01b2ed` Tarea 1 · `30d8cff` Tarea 2 · `f578710` Tarea 3 · `98f14cb` Tarea 4 · `2c4b461` (yamllint: el patrón
>   de shell en escalar plegado en `validar.yml` y `tablero-validar.yml`, Tareas 1 y 2) · `c161262` (tests y stub del
>   argv de firma-canales, Tarea 1) · `e614eb1` (tests y stub del argv del tablero, Tarea 2).
> - **Rojos:** con los tests en HEAD, SOLO los archivos de implementación de la tarea vuelven a `8b13d6d`
>   (`git checkout 8b13d6d -- <archivos>`; para cada uno es la versión inmediatamente anterior a su commit: ninguna tarea
>   anterior los tocó), `verificar.sh … N --rojo`, y `git checkout HEAD -- <archivos>` en el mismo bloque, con `trap`.
>   Árbol limpio después de cada bloque. Nunca se commitea el estado de la base.
> - Verdes y comandos: los mismos del r2, literales, con el slug `desplegar-smoke-argv-r3` y los nombres de carga-segura
>   con `-r3-`. Cambios respecto de r2: el rojo de la Tarea 4 (README de la base), que el r2 no tenía; el verde de la
>   Tarea 2 excluye el test «Caddy real» (docker real; queda para el CI) con `--negative-filter "^Caddy real:"`; y la
>   Tarea 5 (crítica de Codex, objeción 3). Todo según «Crítica del plan».
> - **Tarea 5:** se corrige la línea 304 de `tests/islas-tablero-rol.bats` (un `)` de más dejaba JSON inválido y el caso
>   de 21 argumentos no medía el tope), con rojo por mutación (sin el tope de 20 en `tablero-validar.yml:96`), verde y
>   commit. Se corre después del rojo y los verdes de las Tareas 1–4, que quedan registrados sobre `e614eb1`.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-desplegar-smoke-argv desplegar-smoke-argv-r3`
>   (el script corre los bloques de «Guion del ejecutor (opción B)»; no hay bloques `codigo`; nunca MiniMax). Con la
>   opción B, las reglas de abajo para el «constructor» (esperas de carga-segura, timeouts, bloqueo.md y PARAR, bloque
>   VERIFICAR abierto, anotar en reporte.md los rojos que no salen así) las cumplen el guion y `construir-b.py`; siguen
>   vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto). Worktree: `/home/cesar/ai-worktrees/infra-contabo-desplegar-smoke-argv`, rama
`feature/desplegar-smoke-argv` desde `feature/hefesto-desplegar` @ 8b13d6d (PR #66).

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
   1. Rojo: `bash $S/verificar.sh desplegar-smoke-argv-r3 1 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t1 -- env PATH=/usr/bin:$PATH bats -f "smoke.cmd es argv" tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats'` → el comando falla (sale 0 el verificar).
   2. Verde: `bash $S/verificar.sh desplegar-smoke-argv-r3 1 '~/bin/carga-segura desplegar-smoke-argv-r3-t1 -- env PATH=/usr/bin:$PATH bats tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/isla-desplegar.bats'` → salida 0.
   3. El rojo 12 en verde: `bash $S/verificar.sh desplegar-smoke-argv-r3 1 '~/bin/carga-segura desplegar-smoke-argv-r3-t1 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar.bats tests/hefesto-esquemas.bats'` → salida 0 (incluye `proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify`).
   **r3, rojo:** con los tests en HEAD, `git checkout 8b13d6d -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar`
   (la versión de la base, que es la anterior a e01b2ed y a 2c4b461), el rojo 5.1, y restaurar con
   `git checkout HEAD -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar` en el mismo bloque (con `trap`).
   Los verdes 5.2 y 5.3, con todo en HEAD. Esperado del rojo: `not ok` en los tres tests filtrados (validar exige
   `cmd is string`; el `jq` viejo hace `join("|")` con un arreglo y `campos` queda vacío → `etapa=configuracion`;
   una cadena pasa la configuración vieja).
6. Criterios: los tres comandos registrados; `isla-desplegar` nunca interpreta `cmd` por shell; ninguna cadena pasa.
   Commit (r3: ya hecho en e01b2ed, con 2c4b461 y c161262 encima; NO se repite): `git commit --only -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats -m "islas: el smoke de firma-canales se valida y ejecuta como argv, el contrato de isla-v1"`.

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
   1. Rojo: `bash $S/verificar.sh desplegar-smoke-argv-r3 2 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t2 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats'` → el comando falla.
   2. Verde: `bash $S/verificar.sh desplegar-smoke-argv-r3 2 '~/bin/carga-segura desplegar-smoke-argv-r3-t2 -- env PATH=/usr/bin:$PATH bats --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-etapas.bats'` → salida 0.
      **r3 (crítica de Codex, objeción 2):** el verde de r2 corría `tests/islas-tablero-rol.bats` entero, y su test
      «Caddy real: el bloque del tablero valida con el caddy del borde» (:279-288) llama al docker real
      (`docker image inspect` y `docker run`). Se excluye SOLO ese test con `--negative-filter "^Caddy real:"` (bats
      1.13; ningún otro de los cinco archivos tiene un test con ese nombre), en vez de `-f "tablero: smoke.cmd es argv"`,
      para no perder en local los 15 tests restantes del archivo, que usan los fixtures argv que esta tarea cambió
      (`CALIFY` :15, :66, :75, :78). El test de Caddy queda para el CI (job «Tests (bats)», que lo salta si no tiene la
      imagen `caddy` del borde). El guion comprueba antes con `bats --count` (no corre nada) que el filtro deja fuera
      exactamente un test. El rojo 6.1 ya va con `-f "tablero: smoke.cmd es argv"`, que no incluye al de Caddy.
      Ningún otro verde local toca el docker real: `restauracion-isla*.bats`, `isla-desplegar*.bats` e
      `islas-desplegar-rol.bats` usan los stubs de `tests/stubs/` (`STUB_LOG`).
   **r3, rojo:** con los tests en HEAD, `git checkout 8b13d6d -- roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 roles/islas/files/islas-tablero`
   (base = versión anterior a 30d8cff y a 2c4b461), el rojo 6.1, y restaurar con `git checkout HEAD -- <esos tres>` en el
   mismo bloque. El verde 6.2 con todo en HEAD. Esperado del rojo: `not ok` en los tres tests filtrados (el assert viejo
   exige `smoke.cmd is string`; `cmd_ok` viejo de `islas-tablero` exige `type == "string"` → la configuración argv es
   inválida y una cadena pasa).
7. Commit (r3: ya hecho en 30d8cff, con 2c4b461 y e614eb1 encima; NO se repite): `git commit --only -- roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 roles/islas/files/islas-tablero tests/islas-tablero-rol.bats tests/tablero-ayudante.bash tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats -m "islas: el tablero lee y corre el smoke como argv, igual que isla-v1 e isla-desplegar"`.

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
   1. Rojo: `bash $S/verificar.sh desplegar-smoke-argv-r3 3 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t3 -- env PATH=/usr/bin:$PATH bats -f "no hay SQL libre" tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'` → el comando falla.
   2. Verde: `bash $S/verificar.sh desplegar-smoke-argv-r3 3 '~/bin/carga-segura desplegar-smoke-argv-r3-t3 -- env PATH=/usr/bin:$PATH bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'` → salida 0.
   3. `bash $S/verificar.sh desplegar-smoke-argv-r3 3 '! ~/bin/carga-segura desplegar-smoke-argv-r3-t3 -- grep -rn "REGEX_CONSULTA\|restauracion_regex_consulta" roles/'` → salida 0.
   **r3, rojo:** con los tests en HEAD, `git checkout 8b13d6d -- roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml`
   (base = versión anterior a f578710), el rojo 5.1, y restaurar con `git checkout HEAD -- <esos dos>` en el mismo bloque.
   Los verdes 5.2 y 5.3 con todo en HEAD. Esperado del rojo: `not ok` en los dos tests filtrados (el código viejo acepta
   `consulta` sin `tabla`: `hefesto-restauracion:94-101` y `restauracion-validar.yml:11-22`).
6. Commit (r3: ya hecho en f578710; NO se repite): `git commit --only -- roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml tests/restauracion-isla.bats tests/restauracion-isla-rol.bats -m "respaldos: la prueba de restauración cuenta solo por tabla, sin SQL libre, como fija isla-v1"`.

## Tarea 4: README

Archivo: `README.md`.

1. `README.md:1878-1879`: el ejemplo pasa a `smoke: {cmd: [php, artisan, smoke], servicio: app}` y se dice que `cmd`
   es una lista (argv) de 1 a 20 palabras sin shell (ni `sh`/`bash`/`env`, ni `-c`); `:1914` igual (`{cmd: [...], servicio, compose}`).
2. `README.md:820-831` (sección «Prueba semanal de restauración de las islas»): se borra la línea del ejemplo con
   `consulta` y el párrafo dice que cada conteo es `{dump, tabla, minimo}` y la restauración corre
   `SELECT count(*) FROM <tabla>`; no hay SQL libre. Debe seguir conteniendo `{dump: calify, tabla: public.usuarios, minimo: 1}`.
3. Verificación:
   1. Rojo (nuevo en r3; el r2 no lo tenía): con `git checkout 8b13d6d -- README.md` (versión anterior a 98f14cb):
      `bash $S/verificar.sh desplegar-smoke-argv-r3 4 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- env PATH=/usr/bin:$PATH bats -f "document" tests/restauracion-isla-rol.bats tests/islas-canales-rol.bats && ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "cmd: [php, artisan, smoke]" README.md && ! ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "consulta: \"SELECT" README.md'` → el comando falla (el README de la base no contiene
      `cmd: [php, artisan, smoke]` y en :827 sí contiene `consulta: "SELECT`). Restaurar con `git checkout HEAD -- README.md`
      en el mismo bloque.
   2. Verde: `bash $S/verificar.sh desplegar-smoke-argv-r3 4 '~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- env PATH=/usr/bin:$PATH bats -f "document" tests/restauracion-isla-rol.bats tests/islas-canales-rol.bats && ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "cmd: [php, artisan, smoke]" README.md && ! ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "consulta: \"SELECT" README.md'` → salida 0.
4. Commit (r3: ya hecho en 98f14cb; NO se repite): `git commit --only -- README.md -m "docs: smoke.cmd es argv y los conteos de restauración son solo por tabla"`.

## Tarea 5: el caso de 21 argumentos del tablero vuelve a ser JSON válido (r3, crítica de Codex, objeción 3)

Archivo: `tests/islas-tablero-rol.bats` (única tarea de r3 con cambio, y solo de un test; ningún archivo de producción).

Diagnóstico: en `tests/islas-tablero-rol.bats:304`, el último caso del test «tablero: smoke.cmd es argv; la plantilla lo
copia y la validación rechaza cadenas e intérpretes» termina en `<<<"$CALIFY")])}"`: el `)` sobrante entre `]` y `}` deja
el `-e` con JSON inválido, `ansible-playbook` falla al leer las variables y el caso «falla» sin llegar a la validación,
así que no prueba el tope de 20 palabras de `smoke.cmd`. El tope existe en la validación del tablero:
`roles/islas/tasks/tablero-validar.yml:96`, `(smoke_cmd | length <= 20)` dentro del assert de :94-100. Los gemelos no
tienen el defecto (pasan el filtro jq directo, sin armar JSON a mano): `tests/islas-desplegar-rol.bats:167`,
`tests/isla-desplegar-firma.bats:383` y `tests/islas-tablero-medir.bats:191`.

1. Cambio exacto (y único) de la línea 304:

```
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = [range(21) | "a"]' <<<"$CALIFY")])}"; do
```

   pasa a

```
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = [range(21) | "a"]' <<<"$CALIFY")]}"; do
```

   `git diff --stat -- tests/islas-tablero-rol.bats` debe decir `1 insertion(+), 1 deletion(-)` y `git diff --name-only`
   solo `tests/islas-tablero-rol.bats`.
2. Rojo por mutación (con la línea ya corregida): quitar temporalmente `and (smoke_cmd | length <= 20)` (con el ` and ` que lo precede) de
   `roles/islas/tasks/tablero-validar.yml:96`; con 21 veces `"a"` (cada una calza con `re_cmd0`/`re_cmdn` y ninguna con
   `re_shell`) la validación mutada acepta el caso y el test falla con `pasó: …`. Restaurar con
   `git checkout HEAD -- roles/islas/tasks/tablero-validar.yml` en el mismo bloque (con `trap`). Con la línea vieja, la
   misma mutación NO hacía fallar el test: eso es el defecto.
   - Rojo: `bash $S/verificar.sh desplegar-smoke-argv-r3 5 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t5 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats'` → el comando falla.
3. Verdes, con la validación en HEAD:
   - `bash $S/verificar.sh desplegar-smoke-argv-r3 5 '~/bin/carga-segura desplegar-smoke-argv-r3-t5 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats'` → salida 0 (mismo comando que el rojo).
   - `bash $S/verificar.sh desplegar-smoke-argv-r3 5 '~/bin/carga-segura desplegar-smoke-argv-r3-t5 -- env PATH=/usr/bin:$PATH bats --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats'` → salida 0 (el archivo entero salvo «Caddy real», que llama al docker real y queda para el CI).
4. Commit: `git -c core.fsmonitor=false commit --only -m "tests: el caso de 21 argumentos del tablero vuelve a ser JSON válido" -- tests/islas-tablero-rol.bats`.
   Al cierre: `git rev-list --count e614eb1..HEAD` = 1 y ese commit solo toca `tests/islas-tablero-rol.bats`.

## Final

```
bash $S/verificar.sh desplegar-smoke-argv-r3 final '~/bin/carga-segura desplegar-smoke-argv-r3-final -- shellcheck -x roles/islas/files/isla-desplegar roles/islas/files/islas-tablero roles/respaldos/files/hefesto-restauracion'
bash $S/verificar.sh desplegar-smoke-argv-r3 final '~/bin/carga-segura desplegar-smoke-argv-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh desplegar-smoke-argv-r3 final '~/bin/carga-segura desplegar-smoke-argv-r3-final -- universal-pattern-detector --with-semgrep .'
```

- Los corre el guion, envueltos en carga-segura. El constructor y el guion nunca corren `gh pr checks`, `gh run` ni el
  final remoto.
- La suite bats completa (incluido «Caddy real» de `tests/islas-tablero-rol.bats`, que llama al docker real y no corre
  en local), `make shellcheck`, yamllint, ansible-lint y `make secretos` los corre el CI del PR (los tres jobs estaban en
  pass sobre `e614eb1`; con el commit de la Tarea 5 vuelven a correr y el final remoto los registra en este slug).

Si un escáner marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con archivo:línea.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar el commit de la Tarea 5 a `feature/desplegar-smoke-argv` (PR #76 ya abierto;
el comando exige `headRefOid` = HEAD local). **El guion del ejecutor no lo corre** (no está en ningún bloque `guion`) y
`construir-b.py` no lo ve:

```
bash $S/verificar.sh desplegar-smoke-argv-r3 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-smoke-argv`. Antes de empezar: HEAD = `e614eb1` y
  árbol limpio (bloque 0 del guion).
- **Sin cambios de código de producción; un solo commit** (Tarea 5, solo `tests/islas-tablero-rol.bats`, con
  `git -c core.fsmonitor=false commit --only`). Los demás cambios al árbol son los `git checkout 8b13d6d -- <archivos>` de
  cada rojo y la mutación de `tablero-validar.yml` de la Tarea 5, restaurados en el mismo bloque. Nunca `git add`,
  `reset`, `stash`, cambio de rama, push, merge ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación van envueltos en `~/bin/carga-segura` (regla de César del 2-dic), uno por comando simple;
  no anidar uno dentro de otro; antes de cada `verificar.sh`, la espera `~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano (solo `verificar.sh` escribe ahí, de solo anexar), ni este plan, ni
  nada de r2 o de `desplegar-smoke-argv`, ni nada en `~/.claude/skills/**`, ni `base.txt`, ni ningún espejo.
- Nada contra producción: ni `make apply`, `make check`, `ansible-playbook` contra Contabo, ssh, docker (ni siquiera
  local) ni systemctl. Solo stubs de `tests/stubs/` y `ansible-playbook` en local (`tests/render/`).
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens.
- Los bats que renderizan con ansible van con `PATH=/usr/bin:$PATH`.

## Límites del constructor

- **Motor de pruebas: bats** (`env PATH=/usr/bin:$PATH bats <archivo>`, envuelto en `~/bin/carga-segura`). Ningún otro motor.
- **(a) Prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps` contra el daemon real, `nsenter` o leer
  `/proc/<pid>/{environ,cmdline}` de procesos ajenos. Este plan no usa contenedores (el `docker` de los tests es un stub).
  No hay `## Docker permitido`.
- **(b) Prohibido** leer variables de entorno de otros procesos, `.env`, sops, tokens de `gh`/Cloudflare/R2 o llaves SSH.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh desplegar-smoke-argv-r3 …` lo escribe.
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** si algo exige romper una de estas reglas, parar y escribir
  `.superpowers/minimax/desplegar-smoke-argv-r3/bloqueo.md` (tarea, comando, salida exacta, regla) sin commitearlo.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-desplegar-smoke-argv desplegar-smoke-argv-r3`.
No hay bloques `codigo`: todo es shell determinista. El único commit es el de la Tarea 5 (una línea de un test,
reemplazada por un bloque python que compara la línea exacta). Cada rojo de las Tareas 1–4 lleva SOLO los archivos de implementación de su
tarea a `8b13d6d` (la base, que para cada uno es la versión inmediatamente anterior a su commit), con los tests en HEAD, y
los restaura en el mismo bloque (también por `trap` si el bloque se corta). Los avisos «si un rojo no sale así, anótalo en
reporte.md» se cumplen leyendo el último bloque de `verificacion.txt` (solo lectura) y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
if [ "$(git rev-parse HEAD)" != "$(git rev-parse e614eb1)" ]; then
  echo "HEAD no es e614eb1 (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
git cat-file -e '8b13d6d^{commit}'
test -z "$(git status --short -- . ':!.superpowers')"
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar' EXIT
git checkout 8b13d6d -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "roles/islas/files/isla-desplegar roles/islas/tasks/validar.yml "
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 1 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t1 -- env PATH=/usr/bin:$PATH bats -f "smoke.cmd es argv" tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats'
git checkout HEAD -- roles/islas/tasks/validar.yml roles/islas/files/isla-desplegar
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 3 ]; then
  printf '%s\n' "- Tarea 1, rojo: no fallaron exactamente los tres tests «smoke.cmd es argv» (hubo $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 1 '~/bin/carga-segura desplegar-smoke-argv-r3-t1 -- env PATH=/usr/bin:$PATH bats tests/islas-desplegar-rol.bats tests/isla-desplegar-firma.bats tests/isla-desplegar-smoke.bats tests/isla-desplegar.bats'
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 1 '~/bin/carga-segura desplegar-smoke-argv-r3-t1 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar.bats tests/hefesto-esquemas.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 roles/islas/files/islas-tablero' EXIT
git checkout 8b13d6d -- roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 roles/islas/files/islas-tablero
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "roles/islas/files/islas-tablero roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 "
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 2 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t2 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats'
git checkout HEAD -- roles/islas/tasks/tablero-validar.yml roles/islas/templates/tablero.json.j2 roles/islas/files/islas-tablero
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 3 ]; then
  printf '%s\n' "- Tarea 2, rojo: no fallaron exactamente los tres tests «tablero: smoke.cmd es argv» (hubo $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=2 fase=shell
# bats --count no corre ningún test: solo cuenta los que pasan el filtro. El filtro saca exactamente «Caddy real».
rol=$(env PATH=/usr/bin:$PATH bats --count tests/islas-tablero-rol.bats)
rol_sin=$(env PATH=/usr/bin:$PATH bats --count --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats)
test "$rol_sin" -eq "$((rol - 1))"
todos=$(env PATH=/usr/bin:$PATH bats --count tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-etapas.bats)
todos_sin=$(env PATH=/usr/bin:$PATH bats --count --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-etapas.bats)
test "$todos_sin" -eq "$((todos - 1))"
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 2 '~/bin/carga-segura desplegar-smoke-argv-r3-t2 -- env PATH=/usr/bin:$PATH bats --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-etapas.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml' EXIT
git checkout 8b13d6d -- roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml "
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 3 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t3 -- env PATH=/usr/bin:$PATH bats -f "no hay SQL libre" tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'
git checkout HEAD -- roles/respaldos/files/hefesto-restauracion roles/respaldos/tasks/restauracion-validar.yml
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 2 ]; then
  printf '%s\n' "- Tarea 3, rojo: no fallaron exactamente los dos tests «no hay SQL libre» (hubo $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=3 fase=shell
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 3 '~/bin/carga-segura desplegar-smoke-argv-r3-t3 -- env PATH=/usr/bin:$PATH bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 3 '! ~/bin/carga-segura desplegar-smoke-argv-r3-t3 -- grep -rn "REGEX_CONSULTA\|restauracion_regex_consulta" roles/'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=4 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- README.md' EXIT
git checkout 8b13d6d -- README.md
test "$(git diff --name-only HEAD)" = README.md
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 4 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- env PATH=/usr/bin:$PATH bats -f "document" tests/restauracion-isla-rol.bats tests/islas-canales-rol.bats && ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "cmd: [php, artisan, smoke]" README.md && ! ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "consulta: \"SELECT" README.md'
git checkout HEAD -- README.md
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=4 fase=shell
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 4 '~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- env PATH=/usr/bin:$PATH bats -f "document" tests/restauracion-isla-rol.bats tests/islas-canales-rol.bats && ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "cmd: [php, artisan, smoke]" README.md && ! ~/bin/carga-segura desplegar-smoke-argv-r3-t4 -- grep -qF "consulta: \"SELECT" README.md'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=5 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
python3 - <<'PY'
p = "tests/islas-tablero-rol.bats"
lineas = open(p, encoding="utf-8").read().split("\n")
vieja = '    "{\\"islas_lista\\": [$(jq -c \'.smoke.cmd = [range(21) | "a"]\' <<<"$CALIFY")])}"; do'
nueva = '    "{\\"islas_lista\\": [$(jq -c \'.smoke.cmd = [range(21) | "a"]\' <<<"$CALIFY")]}"; do'
if lineas[303] == vieja:
    lineas[303] = nueva
    open(p, "w", encoding="utf-8").write("\n".join(lineas))
elif lineas[303] != nueva:
    raise SystemExit("la línea 304 no es la vieja ni la nueva: " + lineas[303])
PY
git diff --stat -- tests/islas-tablero-rol.bats | grep -qF '1 insertion(+), 1 deletion(-)'
test "$(git diff --name-only HEAD)" = tests/islas-tablero-rol.bats
```

```guion tarea=5 fase=shell
test "$(git diff --name-only HEAD)" = tests/islas-tablero-rol.bats
trap 'git checkout HEAD -- roles/islas/tasks/tablero-validar.yml' EXIT
python3 - <<'PY'
p = "roles/islas/tasks/tablero-validar.yml"
t = open(p, encoding="utf-8").read()
tope = ' and (smoke_cmd | length <= 20)'
if t.count(tope) != 1:
    raise SystemExit("tablero-validar.yml no tiene el tope de 20 una sola vez")
open(p, "w", encoding="utf-8").write(t.replace(tope, ""))
PY
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "roles/islas/tasks/tablero-validar.yml tests/islas-tablero-rol.bats "
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 5 --rojo '~/bin/carga-segura desplegar-smoke-argv-r3-t5 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats'
git checkout HEAD -- roles/islas/tasks/tablero-validar.yml
trap - EXIT
test "$(git diff --name-only HEAD)" = tests/islas-tablero-rol.bats
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* || $b != *'pasó: '* || $b != *'"a","a","a","a","a","a","a","a","a","a","a","a","a","a","a","a","a","a","a","a","a"'* ]]; then
  printf '%s\n' "- Tarea 5, rojo de mutación: no falló por el caso de 21 argumentos (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=5 fase=shell
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 5 '~/bin/carga-segura desplegar-smoke-argv-r3-t5 -- env PATH=/usr/bin:$PATH bats -f "tablero: smoke.cmd es argv" tests/islas-tablero-rol.bats'
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 5 '~/bin/carga-segura desplegar-smoke-argv-r3-t5 -- env PATH=/usr/bin:$PATH bats --negative-filter "^Caddy real:" tests/islas-tablero-rol.bats'
test "$(git diff --name-only HEAD)" = tests/islas-tablero-rol.bats
test -z "$(git status --short -- . ':!.superpowers' ':!tests/islas-tablero-rol.bats')"
git -c core.fsmonitor=false commit --only -m "tests: el caso de 21 argumentos del tablero vuelve a ser JSON válido" -- tests/islas-tablero-rol.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 final '~/bin/carga-segura desplegar-smoke-argv-r3-final -- shellcheck -x roles/islas/files/isla-desplegar roles/islas/files/islas-tablero roles/respaldos/files/hefesto-restauracion'
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 final '~/bin/carga-segura desplegar-smoke-argv-r3-final -- red-team-fuzzer .'
~/bin/carga-segura desplegar-smoke-argv-r3-espera -- true
bash $S/verificar.sh desplegar-smoke-argv-r3 final '~/bin/carga-segura desplegar-smoke-argv-r3-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count e614eb1..HEAD)" = 1
test "$(git rev-parse HEAD^)" = "$(git rev-parse e614eb1)"
test "$(git diff --name-only e614eb1 HEAD)" = tests/islas-tablero-rol.bats
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura; sellado con ARQ_CRITICA_PLAN=0 según la excepción de Brain.

Veredicto de Codex (`critica-codex-1.md`, literal, una línea por objeción):

> 1. `.superpowers/minimax/desplegar-smoke-argv-r3/plan.md:27` — `construir-b.py` requiere un plan sellado en `~/.local/state/minimax-arquitecto/.../desplegar-smoke-argv-r3/plan.md`, pero ese estado no existe actualmente; el script terminaría en `construir-b.py:61-64` antes del bloque 0. Corrección exacta: ejecutar previamente `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-desplegar-smoke-argv desplegar-smoke-argv-r3 8b13d6d` y verificar que se creen `plan.md` y `base.txt`.
> 2. `.superpowers/minimax/desplegar-smoke-argv-r3/plan.md:299,511` — el verde de Tarea 2 incluye `tests/islas-tablero-rol.bats`, cuyo test “Caddy real” ejecuta `docker image inspect` y `docker run` contra el daemon local. No existe `## Docker permitido` y el propio plan prohíbe Docker incluso localmente en :425 y :435. Corrección exacta: excluir ese archivo de la corrida local o ejecutar solo el filtro `-f "tablero: smoke.cmd es argv"` para ese archivo; dejar el test Caddy para CI.
> 3. `.superpowers/minimax/desplegar-smoke-argv-r3/plan.md:248` — el test que el plan da por presente en HEAD no coincide con `tests/islas-tablero-rol.bats:304`: contiene `<<<"$CALIFY")])}` y genera JSON inválido, por lo que el caso de 21 argumentos no prueba el límite argv. Corrección exacta: cambiarlo a `<<<"$CALIFY")]}`.
>
> VEREDICTO: OBJECIONES

Respuestas (los números de línea de Codex son del borrador anterior):

1. **Falso positivo:** el arquitecto sella antes de construir. Cabecera: `sellar` con ARQ_CRITICA_PLAN=0 y base.txt 8b13d6d
   (vía `sellar-r2.sh … desplegar-smoke-argv-r3 8b13d6d`), y comprueba que el estado tenga `plan.md` y `base.txt`.
   `construir-b.py` corre después y lee ese plan sellado; antes del sellado no se lanza.
2. **Incorporada** en la Tarea 2: el verde excluye solo «Caddy real» con `--negative-filter "^Caddy real:"` (no el archivo
   entero ni un `-f` que deje fuera los tests de los fixtures argv que la tarea cambió); el guion comprueba con
   `bats --count` que el filtro saca exactamente un test. El rojo ya iba con `-f "tablero: smoke.cmd es argv"`. El test
   de Caddy queda para el CI. Revisados los demás verdes locales: ninguno llama al docker real (stubs y `STUB_LOG`).
3. **Incorporada** como Tarea 5: cambio exacto de la línea 304, rojo por mutación quitando el tope
   `(smoke_cmd | length <= 20)` de `roles/islas/tasks/tablero-validar.yml:96`, verde y commit. Los gemelos
   (`islas-desplegar-rol.bats:167`, `isla-desplegar-firma.bats:383`, `islas-tablero-medir.bats:191`) no tienen el defecto.

## Fuera de alcance

- Cualquier cambio de código de producción, de stubs, de documentación o de otros tests: el único commit de r3 es el de
  la Tarea 5 (línea 304 de `tests/islas-tablero-rol.bats`).
- Agregar a ese test el control positivo de 20 palabras o asertar su `fail_msg` (hallazgo 12 de `critica-opus.md` de r2):
  la Tarea 5 solo arregla el JSON; queda como seguimiento.
- Push, PR o merge desde el guion (el push del commit de la Tarea 5 lo hace el arquitecto antes del final remoto; PR #76).
- El test 584 de la suite bats completa: ya está arreglado por este carril (commits de HEAD, CI en pass); r3 no lo toca.
- Los otros 11 rojos conocidos de la suite completa (`bats tests/`): son de entorno.
- `schemas/isla-v1.schema.json`, `islas/_presets.yml`, `bin/hefesto` y el generador de islas (carril desplegar-comando).
- Endurecer `REGEX_TABLA` de `hefesto-restauracion` (`^(public\.)?[a-z_][a-z0-9_]{0,62}$`): seguimiento.
- Declarar `smoke` o `respaldo.conteos` en islas reales, encender el tablero, el timer de canales o la restauración.
- `roles/islas/files/islas-canales` (no lee `smoke`).
- Rojos propios de los tests de límites del argv agregados en `c161262` y `e614eb1` (mutar los stubs): en r3 esos tests
  fallan ya con el código de la base, antes de llegar a esas aserciones.
- Borrar o editar la evidencia de r2 o de `desplegar-smoke-argv` (verificacion.txt, espejos, reportes, revisiones).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
