# Revisión 2 — compuertas mecánicas
1. Verificación en rojo (tarea 3, exit 2): ~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_plans/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-lab tests/Feature/Telefonia tests/Feature/Reportes tests/Feature/Despacho tests/Unit/MigracionesAditivasTest.php
2. Verificación en rojo (tarea final, exit 1): red-team-fuzzer .
3. Falta el escáner red-team-fuzzer con salida 0.
VEREDICTO: CAMBIOS

## Nota del arquitecto (Opus, 1-dic 21:4x) — corrección exacta
1. **red-team-fuzzer, SQL_INTERPOLADO en `app/Services/Reportes/TiemposDeReaccion.php:116`.** `$inicio` y `$fin` salen de la constante `TRAMOS`, no del usuario, pero el escáner no puede saberlo y la compuerta exige salida 0. Corrección: que `TRAMOS` guarde también la expresión SQL literal de cada tramo (por ejemplo `'TIMESTAMPDIFF(SECOND, asignado_en, en_camino_en)'`, escrita a mano para cada par de columnas) y que la consulta use `DB::raw(self::EXPRESION[$tramo])` sin interpolar nada. Un test de unidad recorre todos los tramos y comprueba que la expresión nombra exactamente las dos columnas del tramo. Si `TableroDeGestion.php:226` interpola, se corrige con el mismo criterio o con bindings `?`.
2. **Tarea 3:** el comando con `/home/cesar/ai-worktrees/_plans/seg-suite.lock` es un error de tipeo (el candado está en `_planes`). Repite el comando EXACTO del plan, con `_planes`, y no vuelvas a usar `_plans`.
3. **`verificacion.txt` es de solo anexar** (regla de César, 1-dic). En la línea 2283-2284 se insertó una NOTA y se renombró un bloque a `VERIFICAR RETIRADO`. No vuelvas a editar líneas existentes: si una corrida se corta, repítela idéntica y deja que se anexe.
4. Verificación final completa de nuevo: Pest, PHPStan, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, todos con salida 0.
