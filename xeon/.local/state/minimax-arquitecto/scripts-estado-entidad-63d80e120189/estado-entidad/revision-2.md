**Revisión ronda 2 — estado-entidad**

El único ítem de la ronda 1 quedó corregido y no hay cambios nuevos que objetar. Revisé el diff incremental (commit `5f38c47`) contra el plan sellado, sin ejecutar nada.

## Ítem de la revisión anterior

1. **`estado-entidad/estado-entidad:78-95` (`ee_local`, bucle de `sin_publicar`) — corregido.**
   - El bucle itera `for-each-ref --format='%(refname)' refs/heads`, filtra por `refs/heads/*`, deriva `b` por prefijo y pasa el ref completo a `rev-list --count "$ref" --not --remotes=origin`. Es la corrección pedida, línea por línea.
   - `ref` está en los `local` de la función (línea 78).
   - Una rama con tag homónimo ya no se reconstruye como `refs/heads/heads/<nombre>`, así que no se descarta en silencio.
   - El orden de `for-each-ref` y la forma del JSON no cambian.

## Alcance del cambio incremental

- El commit `5f38c47` toca solo `estado-entidad/estado-entidad` (14 líneas) y `verificacion.txt`, como se pidió.
- Los cinco `.bats`, `ayudante.bash` y los stubs no se tocaron.
- `construccion-1.log` (sin commitear) y los `construccion-2.log` / `revision-1.md` sin seguir son artefactos del arnés bajo `.superpowers/`, excluidos del chequeo de alcance.
- No hay secretos ni vectores nuevos: el cambio solo afecta qué ref local se le pasa a `git rev-list`. La cabecera con la neutralización de fsmonitor sigue siendo el primer `export` (línea 12).

## `verificacion.txt` (dato de MiniMax, contrastado con el diff)

Todo lo que pedí volver a registrar está, con exit 0:

| Verificación | Resultado registrado |
|---|---|
| Tarea 2, `test-local.bats` | `1..5`, 5 `ok` |
| Final 1, `bats estado-entidad/tests` | `1..31`, 31 `ok` |
| Final 2, shellcheck | exit 0 |
| Final 3, suites existentes | `1..143`, 143 `ok`, igual a la línea base |
| Final 4, `red-team-fuzzer` | 0 ALTO, 0 MEDIO |
| Final 4, `universal-pattern-detector` | 0 archivos analizados (no cubre shell: no es evidencia) |
| Final 5, alcance exacto | exit 0 |
| Final 6, bits de ejecución | exit 0 |

- Los nombres de los 31 tests coinciden con las suites selladas del plan.
- MiniMax registró además un rojo y un verde del caso rama + tag `v1.2` con `/tmp/ee-regresion-ref-corto.sh` (exit 1 antes, exit 0 después). Ese script está fuera del repo y no pude leerlo; lo tomo como indicio, no como prueba. La corrección la sostengo por lectura del código.

## Observaciones no bloqueantes (para el arquitecto, no para MiniMax)

- **Sin test de regresión en la suite:** el caso rama + tag homónimo solo existe en ese script de `/tmp`. Conviene un replan corto que lo agregue a `test-local.bats`.
- **Hueco del plan en `ee_prs`:** con más de `EE_MAX_PRS` PR abiertos, la lista sale truncada con `estado:"OK"`, aunque «Fuera de alcance» dice que se reporta `NO_VERIFICADO`. No produce falso verde; cerrarlo exige replan con test.

VEREDICTO: APROBADO
