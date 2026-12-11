# construccion — ventana-anonimizacion

Constructor: sonnet (fallback declarado; Codex sin cuota). Base 6026f8f. Sin push.

## Commits
- 1ed700d test(privacidad): rojos deterministas de la ventana de anonimización (evidencia, acogida y desde explícito)
- 5f4f6be seguridad(privacidad): la ventana de desvincular la fija quien anonimiza, al entrar a la transacción; la evidencia ya no recibe el ref si la transacción cruza de segundo
- 1073ef9 seguridad(privacidad): desvincular() trunca al día los instantes de la anonimización en la persona y en las filas con ref (decisión del 4-dic)

## Verificaciones (verificacion.txt: 22 bloques inicio / 22 fin)
Tarea 1
- rojo (--rojo): exit 2 — Tests: 5 failed, 1 passed (8 assertions)
- forma exacta: exit 0 — Tests: 5 failed, 1 passed (8 assertions); "Unknown named parameter $desde" presente

Tarea 2
- filtro 6: exit 0 — Tests: 6 passed (22 assertions)
- tests/Privacidad: exit 0 — Tests: 14 skipped, 471 passed (1188 assertions)
- phpstan: exit 0 — [OK] No errors
- pint: exit 0 — passed (el primer intento devolvió 75 «otra verificación en curso» por el lock; se reintentó con el mismo comando)

Tarea 3
- rojo (--rojo): exit 1 — Tests: 3 failed, 1 passed (8 assertions)
- forma exacta: exit 0 — Tests: 3 failed, 1 passed
- grep desde: $instante: exit 0
- grep César dijo, 4-dic: exit 0
- filtro 4: exit 0 — Tests: 4 passed (17 assertions)
- repetición ×5: exit 0 — Tests: 12 passed (44 assertions) en cada vuelta
- tests/Privacidad: exit 0 — Tests: 14 skipped, 475 passed (1205 assertions)
- phpstan: exit 0 — [OK] No errors
- pint: exit 0 — passed

Final (local)
- carga-segura pest: exit 0 — Tests: 1 risky, 15 skipped, 740 passed (1860 assertions). El risky es el de correo:probar (fuera de alcance, carril de CI estricto); saltos por motor (sin MariaDB/PostgreSQL local).
- phpstan: exit 0 — [OK] No errors
- red-team-fuzzer: exit 0 — 0 ALTO, 0 MEDIO
- universal-pattern-detector --with-semgrep: exit 0 — 0 ALTO, 0 MEDIO, 11 BAJO (sugerencias de tamaño de método, p. ej. 52 líneas → Extract Method)
- diff/commits/archivos: exit 0 (3 commits, 10 archivos exactos)
- árbol limpio: exit 0
- sin (0 assertions): exit 0
- Remota: pendiente, la corre el arquitecto tras push y PR.

## Notas
- No se modificó ningún test existente; solo se agregaron al final y los `use` que pide la Tarea 3 en SupresionArcopTest.
- En Supresiones el `$instante = now();` es la primera sentencia de la closure, precedida solo por un comentario.
