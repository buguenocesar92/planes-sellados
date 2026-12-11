Ronda 4, revisión del diff completo desde `b2cbe0b` hasta `f4714ee` (sin cambios pendientes de commit), comparado con el plan sellado y con `revision-3.md`.

**Puntos de la ronda anterior:** los tres siguen corregidos y no hay ningún [REPETIDO].
- El caso `'tests failure y android'` exige tanto `::error::tests failure` como `::error::e2e-android skipped`, el número exacto de líneas y que cada id aparezca una sola vez (`tests/Unit/FiltrosPorRutaDelCiTest.php:433` y `:474-491`).
- Los casos b, b2 y r3 pasan `vision/app/caras.py` y esperan que se pruebe todo sin llamar a git (`:268-269` y `:288`).
- El checklist de `commits.md` sigue desglosado; ya se había comprobado en la ronda 3.

**Comprobaciones contra el plan:**
- **`tools/ci/cambios-por-ruta.sh`:**
  - Sigue el orden de reglas 0 a 5, con `trap … exit 0`.
  - Valida el sha con `^[0-9a-f]{7,40}$` antes de llamar a git.
  - Usa `-c core.quotePath=false diff --no-renames`, descarta líneas vacías y nunca imprime una ruta.
  - Declara cada lista de exentos en una sola línea, con el formato y el orden exactos.
  - No usa `set -e`.
  - Una ruta con caracteres de control llega entre comillas y no calza con ningún prefijo exento, así que en ese caso se prueba todo.
- **`tools/ci/ci-listo.sh`:**
  - Arranca comprobando `jq` y corta de inmediato si `NECESIDADES` no es válido o falta una clave.
  - Las dos pasadas acumulan los rechazos y la salida se decide al final.
  - Solo acepta saltos de los jobs de `PARES_DE_SALTO` y de `e2e-android`.
  - Una clave ausente o vacía no autoriza el salto, y con `probado=true` sigue rechazando jobs que no están en la lista.
  - El mensaje del choque con `EXENTOS_DE_PEST` es el literal del plan.
  - Imprime una línea por job y nunca reimprime un valor de `outputs`; un resultado inyectado sale como `desconocido`.
- **`ci.yml`:**
  - Los `if` de `tests`, `e2e`, `vision` y `transcriptor` son literales a los del plan.
  - `cambios` no tiene `needs`, `permissions` ni `continue-on-error`, lleva `timeout-minutes: 5`, el checkout fijado por SHA con `fetch-depth: 0` y su `env` exacto.
  - `ci-listo` depende de todos los demás jobs, con `always()` y `NECESIDADES` a nivel de job.
  - Los comentarios dicen lo que pide el plan y ya no contiene «El push directo a develop NO gasta CI».
- **Tests:**
  - Están todos los casos de `cambios-por-ruta.sh` (a hasta za, más b2, g2, r2 a r5 y s), con el git falso literal y el control de su única llamada.
  - Las advertencias aparecen exactamente en c, d, r2, r4 y r5.
  - Están todos los casos de `ci-listo` del plan, incluida la matriz cruzada de cada par job→clave y las tres entradas crudas inválidas.
  - El candado de deriva sigue la tabla de directorios y extensiones, con los controles detectados y no detectados pedidos y la regla de comentarios que excluye `#[`.
  - La estructura se compara por igualdad exacta, también el cruce de exentos con la regex de `cambios-terreno` y `PARES_DE_SALTO` decodificado como objeto.
- **Alcance:**
  - Se tocaron 5 archivos, todos permitidos.
  - El único test existente modificado es `JobsLivianosEnGitHubTest.php`, al que solo se le agregan `cambios` y `ci-listo` a la lista.
  - No se tocó la lógica de `ya-probado`.
- **Seguridad:**
  - No hay secretos.
  - Las entradas del PR no llegan sin validar a la línea de comandos ni a la salida del job.
  - Los dos jobs nuevos heredan solo `contents: read`.

**`verificacion.txt`:** coincide con el diff, aunque lo escribió MiniMax.
- Después del último commit corrió el comando completo de la Tarea 1 con salida 0: 55 tests de Node sin saltos, Pint en `passed` y `lint-workflows` en 0 con `nuevos=0`.
- `red-team-fuzzer` reportó 0 hallazgos altos o medios sobre los 5 archivos, y `universal-pattern-detector` 0 hallazgos.
- En el PR #413, `gh pr checks --watch` terminó con salida 0, todos los checks en `pass` y «CI listo» en `pass`.

Queda pendiente, tal como lo prevé el plan, la prueba del salto en un PR real: solo se puede hacer después de fusionar en develop.

VEREDICTO: APROBADO
