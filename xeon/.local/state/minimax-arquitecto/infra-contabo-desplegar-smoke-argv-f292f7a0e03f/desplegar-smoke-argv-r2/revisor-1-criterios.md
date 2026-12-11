He revisado el plan sellado, el diff completo (20 archivos), los commits y la evidencia de `verificacion.txt`, contrastando todo contra el código real del worktree.

## Alcance y base revisada

- Base: `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`; HEAD `177d6bd`. 8 commits, `git status` limpio, `sin-commit.txt` vacío, 20 archivos cambiados (`cambiados.txt`), todos dentro del alcance del plan.

## Criterios de aceptación, tarea por tarea

**Tarea 1 — firma-canales / `isla-desplegar` en argv: CUMPLE**
- `roles/islas/tasks/validar.yml:129-135`: contrato argv (lista 1-20, `re_cmd0`, `re_cmdn`, `re_shell`) en una sola expresión con cortocircuito de Jinja — un `first` sobre mapa/`none` no puede reventar con error en vez de `ISLAS_SMOKE` (el orden de los `and` lo garantiza: `is not mapping` precede a `first`, `reject('string')` precede a `match`).
- Las tres regex son **idénticas** a las del contrato fuente `schemas/isla-v1.schema.json:407,410-424` y a las de `roles/islas/files/islas-desplegar:243-245` y `roles/islas/files/islas-tablero:86-89`: mismo `re_cmd0`, `re_cmdn`, `re_shell`, mismo rango 1-20.
- `roles/islas/files/isla-desplegar:220-229` (jq con centinela `@mal`, elemento sin `\s`, `|` ni `@`) + `:246-262` (bash valida `cmd[0]`, el resto y `re_shell` contra **todos**). La validación ocurre **antes** de `secretos_faltan` (`:279`) y del exec (`:153-154`, `"${smoke_cmd[@]}"`): nunca hay shell.
- Tests: `tests/islas-desplegar-rol.bats:148-176`, `tests/isla-desplegar-firma.bats:376-388`, `tests/isla-desplegar-smoke.bats:167-178`. El último **sí** prueba los límites del argv: `tests/ayudante.bash:120-148` (`argv_tras`) + `tests/stubs/isla-desplegar-docker:20-22` (log NUL) → `mapfile -d ''` y `= 4` argumentos.
- Evidencia: rojo con los 3 tests en rojo (`verificacion.txt:1-76`), verde 56/56 (`:77-135`), y el **rojo 12 cerrado**: `verificacion.txt:151` “ok 14 proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify”.

**Tarea 2 — tablero en argv: CUMPLE**
- `roles/islas/tasks/tablero-validar.yml:94-100` + vars `:131,141-144`; `roles/islas/templates/tablero.json.j2:22` (omisión `'' → []`); `roles/islas/files/islas-tablero:84-89` (`cmd_ok` de array) y `:296` (`mapfile -t palabras < <(jq -r '.cmd[]')`), con el exec por argv en `:305`.
- Orden correcto: `islas-tablero:577` (`validar_configuracion`) antes del loop de medición (`:599-606`), así que `cmd_ok` ya validó la forma antes de `medir_salud`.
- Tests: `tests/islas-tablero-rol.bats:290-308`, `tests/islas-tablero-medir.bats:186-196`, `tests/islas-tablero-salud.bats:131-145` (con `argv_tras` y log NUL del stub `tests/stubs/tablero-runuser:9-11`).
- Evidencia: rojo (3 tests) `verificacion.txt:186-…`, verde 56/56 `:190`.

**Tarea 3 — restauración sin SQL libre: CUMPLE**
- `roles/respaldos/files/hefesto-restauracion`: `REGEX_CONSULTA` borrado (`:30`), `validar_config` exige claves exactas `["dump","minimo","tabla"]` (`:94-101`), y el conteo es siempre `sql="SELECT count(*) FROM $tabla"` (`:169-181`) pasado como **un solo argumento** a `psql -c` / `mariadb -e` (`:132-138`).
- `roles/respaldos/tasks/restauracion-validar.yml:14-18` (tabla obligatoria + ninguna clave fuera del juego).
- Tests: `tests/restauracion-isla.bats:297-309` (config inválida → 2, sin `docker run`, sin `REGEX_CONSULTA`) y `tests/restauracion-isla-rol.bats:184-192`.
- Evidencia: rojo y verde registrados + `! grep -rn "REGEX_CONSULTA|restauracion_regex_consulta" roles/` en verde (`verificacion.txt:237-238`).

**Tarea 4 — README: CUMPLE.** `README.md:818-831` (conteos solo por tabla; conserva `{dump: calify, tabla: public.usuarios, minimo: 1}`), `:1877-1883` y `:1915-1917` (`cmd` como lista argv). Verificación en verde (`:239-243`).

**Tarea 5 — el `)` de más del tablero: CUMPLE.** `tests/islas-tablero-rol.bats:304` tiene JSON válido; el rojo es **por mutación** del assert (21 elementos aceptados → “pasó: {…}”), no por JSON roto (`verificacion.txt:312-319`), y el verde con el archivo restaurado (`:320-323`) más la suite del archivo salvo “Caddy real” (`:324-342`).

**Final:** `shellcheck -x` de los 3 scripts en verde; `red-team-fuzzer` 0 ALTO/0 MEDIO; `universal-pattern-detector` 0 ALTO/0 MEDIO (1 BAJO preexistente en `scripts/hefesto-esquema.py:119`, fuera del carril); CI del PR #76 en verde (`Lint`, `Secretos`, `Tests (bats)`) con `headRefOid == HEAD`.

## Seguridad
Sin inyección: el argv nunca pasa por shell (`isla-desplegar:153-154`, `islas-tablero:305`); las tres capas de validación son coherentes y el patrón de intérprete se busca, no se ancla (`select('search', …)` en Ansible, `=~` en bash, `test()` en jq: búsqueda, no `re.match`). Sin IDOR/SSRF introducidos (el tablero sigue corriendo el smoke **como la isla**, con `env -i` y su dockerd rootless, `islas-tablero:298-305`). Sin secretos en código, diff ni fixtures (solo nombres de variable).

## Fuera de alcance y higiene
Intactos `schemas/isla-v1.schema.json`, `islas/*.yml`, `islas/_presets.yml` (ya argv), `group_vars/`, `bin/hefesto`. Los 20 archivos tocados son los del plan. Commits en español, sin atribución a IA. `verificacion.txt` con bloques `VERIFICAR inicio/fin` emparejados y `exit=` por tarea (1,2,3,4,5,final) — resuelve el ítem de la revisión anterior (`anexo-revisiones-anteriores.md`), que pedía rehacer la evidencia desde cero en un slug r2.

## Observaciones (no bloqueantes)
1. `README.md:811` sigue diciendo “Nunca lleva conteos, **consultas**, tablas ni secretos”; el script ya no nombra consultas (`roles/respaldos/files/hefesto-restauracion:13` → “conteos ni tablas”). Solo cosmético.
2. Divergencia de anclaje en el salto de línea final (NO VERIFICADO en la capa jq, no ejecuté jq): Python/Ansible acepta `"abc\n"` porque `$` casa antes del `\n` final (`roles/islas/tasks/validar.yml:152-153`, `is match`), mientras el esquema ECMA-262 lo rechaza (`schemas/isla-v1.schema.json:407`). Impacto nulo en seguridad (los elementos viajan como argv, sin shell) y falla cerrado: en `islas-tablero` un `mapfile` (`:296`) añadiría un argumento vacío al exec. Si se quiere cerrarlo: anclar con `\Z` en las vars de los dos `.yml` y añadir el caso a los tests de argv.

VEREDICTO: APROBADO
