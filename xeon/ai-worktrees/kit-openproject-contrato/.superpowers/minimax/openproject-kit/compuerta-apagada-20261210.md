# Compuerta de entrega apagada en la revisión 3 (10-dic, arquitecto)

La compuerta mecánica (`comprobar-entrega.sh`, regla 3) exige que el último resultado de cada par
(tarea, comando) sea 0. El plan, en la Tarea 6, espera que `scripts/estado-coolify.sh` salga **3**
(«el kit NO está dado de alta en Coolify»), y así quedó registrado. Ese par no puede quedar en 0 sin
mentir, y `verificacion.txt` es de solo anexar.

La salida 3 esperada quedó afirmada explícitamente en otra entrada de la Tarea 6
(`... bash scripts/estado-coolify.sh; test $? -eq 3` → exit=0), junto con `bats tests/estado_coolify.bats`
(exit=0) y los dos escáneres (exit=0). Por eso la revisión 3 corre con `ARQ_COMPUERTA_ENTREGA=0`:
el revisor Opus revisa el fondo; las demás compuertas ya pasaron en la revisión 2 (solo quedaba este ítem).
