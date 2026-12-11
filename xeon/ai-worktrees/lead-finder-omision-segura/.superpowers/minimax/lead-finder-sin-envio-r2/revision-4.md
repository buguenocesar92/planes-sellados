1. [REPETIDO] `frontend/src/layoutOverflow.test.ts:57`: el umbral sigue debilitado a `toBeGreaterThan(18)`. Restaurar exactamente `expect(views.length).toBeGreaterThan(20)`.

2. `verificacion.txt:57,74,900,1297,1507,1696`: varias ejecuciones de `pytest` no llevan el filtro obligatorio `-m "not e2e and not perf and not docker"`; una solo usa `-m "not docker"`. Reejecutarlas mediante `verificar.sh` con el filtro completo y registrar salida exitosa.

VEREDICTO: CAMBIOS
1. [REPETIDO] `frontend/src/layoutOverflow.test.ts:57`: el umbral sigue debilitado a `toBeGreaterThan(18)`. Restaurar exactamente `expect(views.length).toBeGreaterThan(20)`.

2. `verificacion.txt:57,74,900,1297,1507,1696`: varias ejecuciones de `pytest` no llevan el filtro obligatorio `-m "not e2e and not perf and not docker"`; una solo usa `-m "not docker"`. Reejecutarlas mediante `verificar.sh` con el filtro completo y registrar salida exitosa.

VEREDICTO: CAMBIOS
