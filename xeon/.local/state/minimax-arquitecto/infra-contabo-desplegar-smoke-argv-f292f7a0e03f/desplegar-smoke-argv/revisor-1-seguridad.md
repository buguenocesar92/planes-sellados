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

VEREDICTO: APROBADO
