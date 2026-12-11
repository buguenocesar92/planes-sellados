# Revisión 1 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
He revisado el carril completo: plan sellado, los 8 commits sobre la base `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f`, el diff.patch y el estado real del repo (working tree limpio en `177d6bd`), contrastando cada criterio con el código y con `verificacion.txt`.

## Criterios de aceptación, tarea por tarea

**Tarea 1 (firma-canales → argv) — CUMPLE**
- Tests nuevos: `tests/islas-desplegar-rol.bats:148-176` (13 mods inválidos, exige `ISLAS_SMOKE` en la salida), `tests/isla-desplegar-firma.bats:373-385` (12 formas mal formadas → `etapa=configuracion`), `tests/isla-desplegar-smoke.bats:167-178`.
- Validador Ansible: `roles/islas/tasks/validar.yml:129-135` (assert único con `and` en corto) + vars `re_cmd0/re_cmdn/re_shell` en `:152-155`; `fail_msg` actualizado en `:142-146`.
- Lector: `roles/islas/files/isla-desplegar:220-229` (jq con centinela `@mal`, `join(" ")`, rechazo de `\s`, `|`, `@`) y `:241-262` (bash revalida `cmd[0]` con `re_cmd0`, el resto con `re_cmdn`, todos contra `re_shell`). `re_smoke` borrado.
- Sin shell: la ejecución es `"${smoke_cmd[@]}"` en `roles/islas/files/isla-desplegar:153-154`; nada de docker corre antes de validar (la primera llamada a docker es la línea 307, la validación termina en 262).
- Comandos: rojo `verificacion.txt:1` (exit 1), verde `:77` (exit 0), rojo 12 en verde `:136` (ok14 «la isla generada pasa la validación del rol islas»).

**Tarea 2 (tablero → argv) — CUMPLE**
- `roles/islas/tasks/tablero-validar.yml:94-100` + vars `:131,141-144`; `roles/islas/templates/tablero.json.j2:22` (default `[]`); `roles/islas/files/islas-tablero:84-89` (`cmd_ok` con las tres regex) y `:296` (`mapfile -t palabras < <(jq -r '.cmd[]')`), usage en `:305`.
- Tests: `tests/islas-tablero-rol.bats:290-308`, `tests/islas-tablero-medir.bats:186-196`, `tests/islas-tablero-salud.bats:131-143`.
- Comandos: rojo `verificacion.txt:186`, verde `:262` (56/56).

**Tarea 3 (restauración sin SQL libre) — CUMPLE**
- `roles/respaldos/files/hefesto-restauracion`: `REGEX_CONSULTA` borrado (ya no está en :25-30), `validar_config` exige exactamente `{dump,tabla,minimo}` (`:94-100`), y la cuenta es siempre `SELECT count(*) FROM $tabla` (`:169-172`) pasando el SQL como un solo argumento (`:132-138`).
- `roles/respaldos/tasks/restauracion-validar.yml:14-18` (tabla obligatoria + ninguna clave fuera de las tres), `:44-46` (se retira `restauracion_regex_consulta`).
- Tests: `tests/restauracion-isla.bats:297-309` (además comprueba que no corra `docker run` y que `REGEX_CONSULTA` no exista en el script), `tests/restauracion-isla-rol.bats:184-192`.
- Comandos: rojo `verificacion.txt:321`, verde `:332` (32/32), grep sin `REGEX_CONSULTA` `:367`.

**Tarea 4 (README) — CUMPLE**: `README.md:826` conserva `{dump: calify, tabla: public.usuarios, minimo: 1}`; `:829-831` dice que no hay SQL libre; `:1877-1883` y `:1915-1916` documentan `cmd` como lista argv. Comando en `verificacion.txt:369` (exit 0).

**Tarea 5 (el `)` de más) — CUMPLE**: `tests/islas-tablero-rol.bats:304` hoy genera JSON válido; la mutación (quitar `and (smoke_cmd | length <= 20)`) se ve en `verificacion.txt:2178-2185` (el caso de 21 elementos «pasó:» → el test falla) y los dos verdes en `:2186` y `:2190`. `roles/islas/tasks/tablero-validar.yml:96` tiene el tope restaurado y el árbol está limpio.

**Final — CUMPLE**: `shellcheck -x` de los tres scripts (`verificacion.txt:374`), `make shellcheck` (`:376`), `yamllint` de `roles/islas/tasks` y `roles/respaldos/tasks` (`:859-860`, verde), `make secretos` (`:867`, sin filtraciones), `red-team-fuzzer` (`:823`, 0 alto/0 medio), `universal-pattern-detector` (`:831`, 0 alto/1 bajo) y la suite de los 15 archivos del carril en 217/217 (`:603`, `:1093`).

## Ítems de revisiones anteriores: los tres están corregidos
1. `tests/isla-desplegar-smoke.bats` aplanaba el argv → corregido: el stub registra el argv con NUL (`tests/stubs/isla-desplegar-docker:20-22`), `argv_tras` (`tests/ayudante.bash:117-148`) y el test afirma4 argumentos y sus valores exactos (`tests/isla-desplegar-smoke.bats:174-177`). Con un argv de un solo argumento, el test cae (`${#cmd[@]}` = 1 ≠ 4).
2. `tests/islas-tablero-salud.bats` idem → corregido igual (`tests/stubs/tablero-runuser:9-11`, `tests/islas-tablero-salud.bats:139-142`).
3. `tests/islas-tablero-rol.bats:304` con el `)` extra → corregido en `177d6bd`; el rojo por mutación demuestra que el tope de 20 se prueba de verdad.

## Seguridad y alcance
- **Inyección**: `smoke.cmd` nunca pasa por shell en las tres capas (Ansible, jq/bash, y `exec -T <servicio> "${cmd[@]}"`); el contrato de las tres regex coincide con `schemas/isla-v1.schema.json:391-428`; la configuración que ejecuta `isla-desplegar` sigue exigiendo archivo regular de root sin escritura de grupo ni de otros (`roles/islas/files/isla-desplegar:199-206`).
- **SQL**: se retira el SQL libre; la tabla pasa por `REGEX_TABLA` (solo alfanuméricos, guion bajo y un punto) y el SQL viaja como argumento único.
- **IDOR/SSRF**: no aplica (no hay URLs ni objetos ajenos por id en el diff).
- **Secretos**: el diff no contiene credenciales; `make secretos` (gitleaks) sin hallazgos.
- **Fuera de alcance**: ninguno. El diff toca solo los archivos de las cinco tareas (más los dos stubs y `tests/ayudante.bash`, que el propio plan registra en los commits `c161262`/`e614eb1`). No se tocaron `schemas/isla-v1.schema.json`, `islas/*.yml` ni `group_vars/`.

## Observaciones (no bloquean)
1. `verificacion.txt:379-386` conserva una entrada **roja** de yamllint (línea de 124 caracteres) para el mismo par (tarea `final`, mismo comando) que las entradas verdes posteriores (`:387`, `:857-860`) sustituyen. La causa es el estado previo al commit `2c4b461`; el árbol actual deja el regex plegado en 113 caracteres (`.yamllint:3` fija 120), así que hoy yamllint pasa. Es higiene de evidencia, no un defecto del código: conviene que la entrega no arrastre ese rojo huérfano.
2. Los dos escáneres corrieron contra la base `3f3bf55` (merge-base con `main`) y no contra la base del carril `8b13d6d`: `red-team-fuzzer` анализ114 archivos (incluye carriles ajenos) y `universal-pattern-detector` solo 3 (no cubre `.yml`/`.bats`/bash). Su «0 hallazgos» no es evidencia fuerte; el único hallazgo BAJO (`scripts/hefesto-esquema.py:119`) está fuera del carril, que es lo que el plan pide anotar.
3. El último comando del plan (`gh pr checks`) no está en la evidencia: el plan lo asigna al arquitecto después de empujar y este carril no publica (los 8 commits ya están en `origin/main` por los PR #66/#76). Queda pendiente para el cierre, no para el constructor.
4. Las re-verificaciones de las tareas 1-4 (`verificacion.txt:389-602`) y las tres corridas de la suite de 217 tests (`:603`, `:873`, `:1093`) se registran **sin** el envoltorio `~/bin/carga-segura` que exige la regla del plan; las de la tarea 5 sí lo usan (`:2178-2208`). Todas en verde; lo dejo anotado por proceso, no es algo corregible en el código.

No encontré ítems de CAMBIOS: cada criterio de aceptación y cada comando de verificación del plan está cumplido con evidencia, los tests prueban comportamiento (no formas), y los tres puntos de las revisiones anteriores están resueltos y demostrables.
## Revisor 2: seguridad
He contrastado el plan sellado, el diff, el working tree real (`177d6bd`, árbol limpio) y la evidencia. Resumen de lo verificado con archivo:línea:

## Tarea por tarea (plan ↔ diff ↔ código ↔ evidencia)

**Tarea 1 — firma-canales a argv. CUMPLE.**
- `roles/islas/tasks/validar.yml:129-135` (assert único con `and` en corto, como pedía el plan), `:150` (`islas_smoke_cmd`), `:152-155` (las tres regex del contrato), `:142-146` (`fail_msg`).
- `roles/islas/files/isla-desplegar:224-227` (jq con centinela `@mal`), `:243-245` (regex), `:246` (centinela), `:248-262` (revalidación en bash de cada palabra), `:153-154` (`exec -T "$SMOKE_SERVICIO" "${smoke_cmd[@]}"`, nunca shell).
- Nada corre antes de validar: la primera llamada a docker es `roles/islas/files/isla-desplegar:307`; la validación cierra en `:262`.
- Tests reales: `tests/islas-desplegar-rol.bats:148-176` (13 formas malas → exige `ISLAS_SMOKE`, más el caso bueno y el render de `desplegar.json`), `tests/isla-desplegar-firma.bats:376-385` (12 formas → `etapa=configuracion`), `tests/isla-desplegar-smoke.bats:167-178` (límites del argv).
- Evidencia: rojo exit=1, verde 56/56, verde 47/47 (incluye el rojo 12 que originaba el carril).

**Tarea 2 — tablero a argv. CUMPLE.** `roles/islas/tasks/tablero-validar.yml:94-100`, `:131`, `:141-144`; `roles/islas/templates/tablero.json.j2:22` (`[]` por omisión); `roles/islas/files/islas-tablero:84-89` (`cmd_ok`), `:296` (`mapfile -t palabras < <(jq -r '.cmd[]')`), `:305` (`argv+=(exec -T "$servicio" "${palabras[@]}")`). Tests en `tests/islas-tablero-rol.bats:289-308`, `tests/islas-tablero-medir.bats:185-196`, `tests/islas-tablero-salud.bats:130-143`. Evidencia: rojo exit=1, verde 56/56.

**Tarea 3 — restauración sin SQL libre. CUMPLE.** `roles/respaldos/files/hefesto-restauracion`: `REGEX_CONSULTA` borrado; `:94-95` exige exactamente `{dump,minimo,tabla}`; `:96-100` el `while` lee `dump tabla minimo` con `REGEX_TABLA`; `:169-172` la cuenta es siempre `SELECT count(*) FROM $tabla`; `:132-138` `consultar` pasa el SQL como argumento único. `roles/respaldos/tasks/restauracion-validar.yml:14-18` y `:44-46`. Tests en `tests/restauracion-isla.bats:296-309` y `tests/restauracion-isla-rol.bats:183-192`. Evidencia: rojo exit=1, verde 32/32, `! grep REGEX_CONSULTA` exit=0.

**Tarea 4 — README. CUMPLE.** `README.md:826` conserva `{dump: calify, tabla: public.usuarios, minimo: 1}`, `:829-831` dice que no hay SQL libre, `:1877-1883` y `:1915-1916` documentan `cmd` como lista argv.

**Tarea 5 — el `)` de más. CUMPLE.** `tests/islas-tablero-rol.bats:304` genera JSON válido; la mutación (quitar `and (smoke_cmd | length <= 20)`) está registrada con el fallo esperado (`pasó: {…21 elementos…}`) y los dos verdes posteriores.

**Final.** `shellcheck -x` de los tres scripts, `make shellcheck`, `yamllint` (verde tras el arreglo del commit `2c4b461`), `make secretos` (gitleaks sin filtraciones), `red-team-fuzzer` 0 alto/0 medio, `universal-pattern-detector` 0 alto/1 bajo (fuera del carril) y la suite de los 15 archivos del carril 217/217.

## Seguridad

- **Inyección**: `smoke.cmd` no pasa por shell en ninguna de las tres capas. La ida y vuelta por cadena (`join(" ")` + `read -a`) no puede partir un elemento: el jq rechaza `\s`, `|` y `@` (`roles/islas/files/isla-desplegar:226`) y después bash revalida cada palabra contra el contrato (`:248-262`), así que al `exec` solo llegan palabras de `[A-Za-z0-9_:./=-]`. El centinela `@mal` no se puede colar como valor (un elemento con `@` hace fallar el jq antes).
- Las tres regex coinciden elemento por elemento con `schemas/isla-v1.schema.json:391-428` (el contrato vigente); el rol, el script y el tablero aplican el mismo criterio.
- **SQL**: se retira el SQL libre; `tabla` pasa por `REGEX_TABLA` (`hefesto-restauracion:98`) y el SQL viaja como argumento único.
- **IDOR/SSRF**: no aplica (no hay URLs ni objetos ajenos por id en el diff).
- **Secretos**: el diff no contiene credenciales; gitleaks limpio. No leí ningún `.env` ni archivo sops.
- **Permisos**: `conf_confiable` (`roles/islas/files/isla-desplegar:199-206`) sigue exigiendo archivo regular de root sin escritura de grupo ni de otros: la configuración que ejecuta el script no cambió de dueño.

## Alcance y estado

El diff toca solo los archivos de las cinco tareas, más `tests/ayudante.bash` y los dos stubs (`c161262`/`e614eb1`), que el propio plan registra. No se tocaron `schemas/isla-v1.schema.json`, `islas/*.yml` ni `group_vars/`; `sin-commit.txt` está vacío.

## Observaciones (no bloquean)

1. Casi todas las verificaciones de las tareas 1-4 y del «final» se registraron **sin** el envoltorio `~/bin/carga-segura` que exige la regla del constructor (se ve en el `cmd=` de la evidencia); solo las de la tarea 5 lo llevan. Las salidas y los códigos de salida son los que el plan espera, así que la desviación es de proceso (la protección del host ya se consumió), no de código. Si se quiere el registro literal del plan, basta re-registrar esos mismos comandos envueltos.
2. La entrada **roja** de yamllint (tarea `final`, mismo cmd) queda superada por la verde posterior con el mismo cmd: la compuerta toma el último rojo=0 → no genera motivo. Es higiene de evidencia.
3. Los dos escáneres corrieron contra el merge-base con `main` (114 archivos) y no contra la base del carril, y `universal-pattern-detector` solo analizó 3 archivos (no cubre `.yml`/`.bats`/bash): su «0 hallazgos» es evidencia débil. El plan pedía exactamente esos dos comandos y el único hallazgo BAJO (`scripts/hefesto-esquema.py:119`) está fuera del carril.
4. El último comando del plan (`gh pr checks`) no está en la evidencia: el plan lo asigna al arquitecto y este carril no publica (los 8 commits ya están en `origin/main` por los PR #66/#76). Queda para el cierre.
5. Nota para el arquitecto (no es del constructor): el plan se contradice entre «Estado del carril» (dice que la crítica del 11-dic la hizo Antigravity directo, con cita en `critica-agy2-1.md`) y «## Crítica del plan (11-dic)» (dice que no hubo crítica externa por 429 en las dos cuentas). La sección específica es la verosímil; la otra parece un resto de una redacción anterior.

## Ítems de revisiones anteriores: los tres corregidos y demostrables

1. `tests/isla-desplegar-smoke.bats` aplanaba el argv → ahora el stub registra el argv con NUL (`tests/stubs/isla-desplegar-docker:20-22`), `argv_tras` (`tests/ayudante.bash:117-149`) y el test afirma 4 argumentos y sus valores exactos (`tests/isla-desplegar-smoke.bats:174-177`), con rojo por mutación en la evidencia.
2. `tests/islas-tablero-salud.bats` idem → corregido igual (`tests/stubs/tablero-runuser:9-11`, `tests/islas-tablero-salud.bats:138-142`), con rojo por mutación.
3. `tests/islas-tablero-rol.bats:304` con el `)` de más → corregido en `177d6bd`; el rojo por mutación demuestra que el tope de 20 palabras se prueba de verdad.

No encontré ítems de CAMBIOS: cada criterio de aceptación del plan está cumplido con evidencia contrastada contra el código, los tests prueban comportamiento (no formas), el argv no llega a ningún shell y no hay cambios fuera de alcance.
## Revisor 3: tests
He revisado el carril completo contra el plan: diff, código real en el worktree, contrato del esquema, y la evidencia de `verificacion.txt` contrastada con los tests.

## Qué verifiqué (archivo:línea)

**El contrato argv es idéntico en las cinco capas** (mismo `re_cmd0`, `re_cmdn`, `re_shell`; mismo 1..20):
- `schemas/isla-v1.schema.json:407,419,410-412` (fuente, sin tocar)
- `roles/islas/tasks/validar.yml:152-155` + la condición única `:129-135`
- `roles/islas/tasks/tablero-validar.yml:141-144` + `:94-100`
- `roles/islas/files/isla-desplegar:243-245` + `:246-262`
- `roles/islas/files/islas-tablero:84-89` (`cmd_ok`)

**El smoke nunca pasa por un shell y se valida antes de ejecutarse**: `isla-desplegar:153-154` (`"${smoke_cmd[@]}"`), `islas-tablero:296` (`mapfile` de `.cmd[]`) + `:305` (`"${palabras[@]}"`); en `isla-desplegar` la validación (`:241-262`) precede a `secretos_faltan` (`:279`) y al `smoke()` (`:341`); en el tablero `main` llama `validar_configuracion` (`:577`) antes de `medir_una` (`:601`).

**La restauración quedó sin SQL libre, en dos capas**: `hefesto-restauracion:94-100` exige `(keys|sort) == ["dump","minimo","tabla"]` y valida `tabla` con `REGEX_TABLA` (`:28`); la cuenta es siempre `sql="SELECT count(*) FROM $tabla"` (`:172`) y viaja como **un solo argumento** a `psql -c`/`mariadb -e` (`:132-138`); `restauracion-validar.yml:14-18` rechaza `consulta` y cualquier clave fuera de `dump/tabla/minimo`; `roles/respaldos/vars/main.yml:48` pasa los conteos verbatim, así que la validación los ve.

**La evidencia del plan está completa** (contrasta bien con los tests): rojo→verde por tarea (T1/T2/T3 con sus mutaciones), Tarea 5 con su rojo por mutación del tope de 20 (`verificacion.txt:988-995`: el caso de 21 «a» llega a la validación y falla al quitar `length <= 20`), los dos rojos de los límites del argv (`:631-642`), y los verdes finales: 217 tests del carril, `make shellcheck`, `yamllint -s`, `make secretos` (gitleaks sin hallazgos). El `yamllint` que falló primero (línea >120) se corrigió en `2c4b461` ✓. Sin cambios fuera de alcance (21 archivos, todos del plan; `schemas/`, `islas/*.yml` y `group_vars/` intactos).

## Observaciones (no bloquean; el plan las prescribe y son idiom preexistente de esos archivos)

1. **`tests/restauracion-isla.bats:307-308`** — `run ! grep -q '^docker run' "$STUB_LOG"` y `run ! grep -q 'REGEX_CONSULTA' "$HR"` **no afirman nada**: en bats, `run` captura el estado en `$status` sin fallar el test. Es el mismo idiom preexistente de `:294`, y el comportamiento está cubierto por `:304-305` (salida 2 + mensaje exacto) y por el `grep` registrado de la Tarea 3; aun así, la corrección exacta es quitar `run` (`! grep -q ...` falla el test si encuentra) o añadir `[ "$status" -eq 0 ] || { echo "..."; false; }`.

2. **`tests/islas-tablero-rol.bats:305-306`** — el bucle solo comprueba `status != 0`: un `-e` con JSON inválido haría «pasar» el caso sin llegar a la validación (exactamente el bug que motivó la Tarea 5). Hoy los 7 casos son JSON válido (leídos uno a uno) y el de 21 palabras está probado que llega a la validación por el rojo de mutación. Convención igual en `:107-108` y `:141-142`. Corrección exacta: añadir `[[ "$output" == *"Isla calify: el tablero necesita"* ]] || { echo "sin mensaje: $caso"; false; }` para que un error de JSON no pueda disfrazarse de fallo de validación.

3. **Sin test que fije las cinco capas al mismo regex** — una deriva en una sola capa (p. ej. cambiar `re_cmdn` solo en `isla-desplegar`) no la detecta ningún test. No lo pedía el plan; queda como seguimiento del carril.

4. **`README.md:811`** — la frase «Nunca lleva conteos, consultas, tablas ni secretos» conserva «consultas», concepto retirado del contrato de restauración. Cosmético.

Nada de esto oculta un defecto de la implementación: el código es correcto, el plan está cumplido tarea por tarea, y los tests fallan si el código estuviera mal (probado por mutación). Queda fuera del alcance del constructor el `gh pr checks` del PR (este carril no publica nada).
VEREDICTO: APROBADO
