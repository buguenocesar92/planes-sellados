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
