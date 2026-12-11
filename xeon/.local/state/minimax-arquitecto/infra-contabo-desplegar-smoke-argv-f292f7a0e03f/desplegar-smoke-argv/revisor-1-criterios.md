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

VEREDICTO: APROBADO
