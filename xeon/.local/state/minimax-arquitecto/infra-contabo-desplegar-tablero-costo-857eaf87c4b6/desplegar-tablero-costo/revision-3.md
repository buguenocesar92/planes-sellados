**Revisión ronda 3 — `desplegar-tablero-costo`**

Los cuatro ítems de la revisión 2 quedaron corregidos. Contrasté los tres commits nuevos con los archivos del worktree y con `verificacion.txt`; no ejecuté nada.

**Ítems de la revisión anterior**

1. **[REPETIDO en ronda 2] `smoke.compose` como lista: corregido.**
   - `roles/islas/tasks/tablero-validar.yml:97-101` trae el assert `is sequence` / `is not string` / `is not mapping`, antes del chequeo de largo y regex, tal como pedía el plan.
   - `tests/islas-tablero-rol.bats:137-138` agrega los casos `"abc"` y `{"a": 1}`.
   - El rojo es legítimo (`verificacion.txt:2176-2179`): falla con `pasó: … "compose":"abc"`, o sea el test detecta el defecto por tipo y no por largo. El verde está en `:2191-2209` (`1..16`, yamllint sin salida).
   - El commit `34e6f25` toca exactamente 5 + 2 líneas.

2. **Temporal `.medicion.<pid>`: corregido.**
   - `roles/islas/files/islas-tablero:579-582` deja `MEDICION` global y pone `trap 'rm -f -- "$MEDICION"' EXIT` con comillas simples, después del `flock`. Las salidas anteriores al trap (uso, configuración, `TABLERO_EN_CURSO`) aún no crean el archivo.
   - Los `rm` previos se conservan; `escribir_estado` y `publicar` no cambiaron.
   - `tests/islas-tablero-etapas.bats:33,45,55` comprueba que no queda el temporal en las etapas `estado`, `html` y `publicar`.
   - Rojo con `not ok 2/3/4` en la aserción nueva (`:2213-2221`); verde `1..27` con shellcheck limpio (`:2224-2253`).

3. **`smoke` sin `servicio` o `compose`: corregido.**
   - `islas-tablero:94-97` exige ambos campos sin `//`; ya no queda ningún valor por omisión en el script.
   - `tests/islas-tablero-medir.bats:155-156` agrega `{"cmd": …}` y `servicio = null`. El test sigue verificando `STUB_LOG` vacío y que no hay `estado.json`.
   - Rojo con `pasó: .islas[0].smoke = {"cmd": "php artisan smoke"}` (`:2267-2270`); verde `1..40` (`:2274-2316`).

4. **Evidencia sobre el HEAD final: corregida.**
   - Los 16 comandos de la tarea 10 están registrados en serie, con las cadenas exactas y `exit=0` (`:2317-3041`).
   - Son posteriores al último commit: `make secretos` escanea 761 commits contra 751 de la ronda anterior, y «no leaks found».
   - Ningún `not ok`; los skips son solo los dos admitidos. ansible-lint: «Passed».

**Observaciones (no son cambios para el constructor)**

- **Conteos distintos a los del plan.** La tarea 4 completa da `1..216` (el plan decía 213) y el bats `final` de 12 suites da `1..267` (el plan decía 263). El error es del plan: esos números son de antes de la ronda 2, que sumó 3 tests a `islas-tablero-rol.bats` y 1 a `hefesto-estado.bats`. El propio plan usa 16 y 9 para esas suites en la tarea 10, y con ellos la suma cuadra (16 + 200 = 216; 32 + 16 + 9 + 200 + 10 = 267).
- **`universal-pattern-detector`** sigue con «0 archivos analizados»; su resultado no aporta evidencia, como ya anticipaba el plan.

**Alcance y seguridad**

- Los tres commits tocan solo los cinco archivos autorizados, con los tamaños de diff esperados. Lo único sin commitear es `plan.md`, que es del arquitecto.
- Sin secretos ni valores reales en el diff. El cambio de `smoke_ok` cierra el camino en que root lanzaba `docker compose … exec -T null` sin `-f`. El trap solo borra una ruta que arma el propio script bajo `$ESTADO`, ya validada por `RE_RUTA`.

VEREDICTO: APROBADO
