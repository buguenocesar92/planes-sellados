1. [REPETIDO] `.github/workflows/ci.yml:1409`: se mantiene un cambio fuera del alcance prohibido por el plan (`ls` → `find`). Debe restaurarse la línea original o separarse en otra tarea/commit fuera de esta entrega.

2. `e2e/android/dispositivo.ts:327-333`: `t <= 10_000` duerme 500 ms después de la última comprobación; cada espera puede durar 10,5 s, no “hasta 10 s”. Debe evitarse ese sueño final mediante un límite/deadline de 10 s, y cubrirlo con un test.

VEREDICTO: CAMBIOS
1. [REPETIDO] `.github/workflows/ci.yml:1409`: se mantiene un cambio fuera del alcance prohibido por el plan (`ls` → `find`). Debe restaurarse la línea original o separarse en otra tarea/commit fuera de esta entrega.

2. `e2e/android/dispositivo.ts:327-333`: `t <= 10_000` duerme 500 ms después de la última comprobación; cada espera puede durar 10,5 s, no “hasta 10 s”. Debe evitarse ese sueño final mediante un límite/deadline de 10 s, y cubrirlo con un test.

VEREDICTO: CAMBIOS
