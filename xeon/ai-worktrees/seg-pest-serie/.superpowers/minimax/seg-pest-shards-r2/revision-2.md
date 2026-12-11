La entrega cumple el plan en lo sustancial, pero queda un defecto real en la nota de `docs/CI-RUNNERS-XEON.md`, así que pido un cambio.

**Lo que cumple** (lo contrasté con el diff y los tests, no solo con lo que dice `verificacion.txt`):
- **`ci.yml`:** el nombre del job, la matriz con `fail-fast: false` y el `env` del paso «Pest» con sus dos claves son los del plan. Las dos ramas llevan `--shard="$PEST_FRAGMENTO"`. Los 10 pasos únicos tienen `if: matrix.shard == 1` y los 9 comunes no tienen `if`. `JOBS_PESADOS` lista los 4 fragmentos en orden y su comentario está actualizado.
- **Dependencias del job `tests`:** `e2e-android` solo mira `needs.tests.result`, que con la matriz da `success` únicamente si los 4 fragmentos pasan. Ningún job lee `outputs` de `tests` y ninguno de sus 19 pasos sube artefactos.
- **Tests:**
  - `PestEnFragmentosTest` tiene los 4 casos pedidos; el de pasos cuenta 19 y clasifica cada uno.
  - `PestEnSerieSegunElRunnerTest` tiene las 9 filas con la salida exacta nueva.
  - `ReleaseSinRepetirLaSuiteTest` agrega `$corridaPest3Rojo` y el caso `'el fragmento 3 de Pest falló'`.
- **Rojos R1 a R5:** cada uno falla por la aserción esperada, sin errores de entorno, y su razón se validó con `razon-del-rojo.sh`. Lo que muestran los fallos (`fail-fast` en true, `if` faltante, `'Pint + Pest'` sin fragmento, `--shard` ausente) coincide con cada mutación.
- **Cobertura de los fragmentos:** son disjuntos y cubren los 9288 tests (2411, 2332, 2307 y 2238).
- **Resto de la verificación:** Pint y `actionlint -ignore SC2012` salen en 0, igual que los dos escáneres, sin hallazgos.
- **Alcance:** fuera de `.superpowers/` solo cambian los 5 archivos permitidos. El primer control de alcance salió en 1 y el segundo, idéntico, en 0. La causa es el orden de `sort` según el locale (pone `docs/` antes de `.github/`), no un archivo de más. El diff lo confirma.
- **Seguridad:** no hay secretos, inyección ni entradas externas nuevas; `PEST_FRAGMENTO` sale de la matriz, no del cliente.

**CAMBIOS**

1. `docs/CI-RUNNERS-XEON.md:175-183`: la nota se insertó como `### Pest en cuatro fragmentos (2026-12-03)` al comienzo de la sección `## Diferencias con ubuntu-latest que hay que saber`. Por eso toda la lista de viñetas que ya existía (líneas 185-209: «Rendimiento medido (2026-10-04)», «Pest en serie donde la suite en paralelo no puede», `/usr/local/...`, `actualizar-imagen.sh`) quedó colgando de ese subtítulo. Ahora se lee como si el rendimiento de la VM del Xeon fuera parte de la nota de fragmentos. Además dice que «llegó a 8010 tests verdes entre las 19:47:34 y las 20:40:36», y eso no es exacto: esa hora es cuando se canceló el paso, y los 8010 se alcanzaron a las 20:35:54 (plan, Diagnóstico).

   **Corrección esperada:**
   - Quitar el `###` y convertir la nota en una viñeta más de la lista, justo después de «Pest en serie donde la suite en paralelo no puede» (después de la línea 201). Otra opción es moverla tal cual después de la última viñeta de la sección, antes del siguiente `##`.
   - Corregir la frase: «el paso «Pest» corrió de 19:47:34 a 20:40:36 (53 min), llegó a 8010 tests verdes a las 20:35:54 y se canceló por el tope de 55 min».
   - Cerrar con `Candado: tests/Feature/PestEnFragmentosTest.php`, como las demás viñetas.

   Es un cambio de un solo archivo y no exige repetir los rojos. Sí hay que repetir el control de alcance final y conviene correrlo con `LC_ALL=C`.

VEREDICTO: CAMBIOS
