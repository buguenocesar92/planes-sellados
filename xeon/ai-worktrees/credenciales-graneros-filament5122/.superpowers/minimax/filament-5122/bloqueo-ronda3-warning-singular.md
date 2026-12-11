# Bloqueo — Tarea 2, verificación 3 (humo de assets)

Comando (literal del plan, ronda 2): `verificar.sh filament-5122 2 'bash …/sin-fallos-en-base.sh … tests/Feature/AssetsDelPanelPublicadosTest.php && … suite.sh … > cr5122-assets.log; comparar.sh … && l="$(grep -E "^ *Tests: " …)" && echo "$l" | grep -qE "[0-9]+ (passed|warnings)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky"'`

Salida: `sin fallos nuevos frente a BASE (0 previos)` pero la línea de resumen es `Tests: 1 warning (1 assertions)`.
La regex del plan exige `warnings` (plural); con un solo test Pest escribe `1 warning` (singular), así que el literal sale 1
aunque no hay fallos (comparar.sh sale 0, el test pasó con el mismo warning de entorno que en BASE).

Esperaba el plan: exit 0. Defecto del criterio del plan (debería ser `warnings?`), no del cambio.
Las otras tres (pins, humo, snapshot) quedaron en 0 con el literal de la ronda 2 (plural, varios tests).
Parada por la regla general; no se reintentó con otro literal ni se editó el plan. El arquitecto decide (`warnings?`).
