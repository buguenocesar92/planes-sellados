Contrasté el plan con el código (ya implementado en 413480bc y 43246688). Los cambios de test y de workflow son correctos, pero hay objeciones en cómo se verifican:

1. **La prueba roja/verde de la Tarea 1 pasa aunque el archivo de test esté roto** (plan.md:36-37). `! env CI=true … pytest …` da exit 0 con cualquier código de pytest distinto de 0: un error de colección o de import (rc=2) o un `-k` que no seleccione nada (rc=5). Así no se prueba que los dos tests corran y fallen.
   **Corrección:** `cd data-py && out="$(env CI=true HEFESTO_TSP_DIR= uv run --no-sync pytest tests/test_requerimientos_tsp.py -k "typespec_real or tsp_invalido" -rs)"; rc=$?; echo "$out"; test "$rc" = 1 && printf "%s\n" "$out" | command grep -qE "(^| )2 failed" && ! printf "%s\n" "$out" | command grep -qi skipped`. En la marca `--rojo` se usa la misma cadena: hoy da 2 skipped y rc 0, así que la condición falla.

2. **El conteo de saltos también puede dar falso positivo** (plan.md:41 y 39). `grep -q "2 skipped"` acepta "12 skipped", y `grep -q "2 passed"` acepta "12 passed".
   **Corrección:** usar `command grep -qE "(^|[^0-9])2 skipped"` y `(^|[^0-9])2 passed`, o bien `-k "typespec_real or tsp_invalido"` con `-rs` y comparar la línea de resumen completa.

3. **El encabezado dice «Ruff y mypy», pero el comando solo corre ruff** (plan.md:42-43). Además `[tool.mypy] files = ["src"]` (`data-py/pyproject.toml:53`) deja fuera `tests/`, así que mypy no revisaría el archivo modificado de todos modos.
   **Corrección:** quitar «y mypy» del título, o agregar `uv run --no-sync mypy tests/test_requerimientos_tsp.py` si se quiere tipado en tests. El implementador no debe creer que hubo verificación de tipos.

4. **Las tareas ya están hechas y el plan no lo dice.** El HEAD ya trae `data-py/tests/test_requerimientos_tsp.py:13-17` y `.github/workflows/data-py.yml:20,33,83-96`. Un implementador literal no podrá reproducir el rojo (`--rojo` daría exit 0 con el código ya corregido), y la compuerta quedaría en rojo.
   **Corrección:** declarar los commits 413480bc y 43246688 como ya entregados. El rojo se registra con `git checkout c4830398 -- data-py/tests/test_requerimientos_tsp.py`, luego la corrida `--rojo` y luego `git checkout HEAD -- data-py/tests/test_requerimientos_tsp.py`. Hay que prohibir que se rehagan o dupliquen los commits.

5. **La evidencia remota no prueba lo que dice prometer** (plan.md:81-82). El criterio pide que el job de data-py muestre los 2 tests TSP en passed. El comando solo exige que todos los checks estén en `pass|skipping`. Si el filtro `paths` no dispara Data PY, o si el job sale como `skipping`, pasa igual.
   **Corrección:** comprobar que exista el check por nombre y en `pass`. Por ejemplo: `gh pr checks P -R buguenocesar92/hefesto-scaffold --json name,bucket -q '.[] | select(.name=="Tests, tipos y seguridad del motor de datos") | .bucket' | command grep -qx pass`. Además, agregar `-rs` al paso Pytest del workflow y revisar en el log del run (`gh run view --log`) que aparezcan `test_compila_con_typespec_real PASSED` y que no haya `SKIPPED … HEFESTO_TSP_DIR`. Así se evita depender de que «verde implica que corrieron».

6. **Endurecimiento: el checkout del job ahora corre código npm de terceros con el token guardado.** `contratos-node.yml:43-45` usa `persist-credentials: false` justo antes de `npm ci`. `data-py.yml:55` no lo usa, y desde esta rama el job ejecuta `tsp compile` (código de `node_modules`) con el `GITHUB_TOKEN` guardado en `.git/config`. El riesgo es bajo: `contents: read`, `--ignore-scripts` y lock fijado. Aun así el plan dice «nada más cambia» y fija la deuda.
   **Corrección:** en la Tarea 2, agregar `with: persist-credentials: false` al `actions/checkout` de `data-py.yml:55` (hay paridad con contratos-node) y quitar «Nada más cambia en el workflow» para ese punto.

7. **Una dependencia implícita no está documentada.** El salto se apoya en que el runner defina `CI=true`, y el job también puede ir al runner self-hosted xeon (`data-py.yml:47`). El runner de Actions define `CI=true` también en self-hosted, pero el plan no lo verifica ni lo menciona. Si alguna VM limpia el entorno, los tests vuelven a saltarse en silencio.
   **Corrección:** en el paso Pytest, agregar `CI: "true"` explícito junto a `HEFESTO_TSP_DIR`. Es idempotente y quita la dependencia del runner.

CRITICA: OBJECIONES
