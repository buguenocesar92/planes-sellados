No encontré objeciones que bloqueen el plan. Lo contrasté con el código real y cada punto que revisé se sostiene:

- **Línea base:** `data-py.yml:55` es el checkout sin `persist-credentials` y `data-py.yml:93-96` es el paso Pytest con `HEFESTO_TSP_DIR`. Coincide con el diagnóstico, y `contratos-node.yml:43-45` es el precedente que se cita.
- **Rojo (Tarea 1, paso 2):** con `HEFESTO_TSP_DIR=` vacío, la versión anterior del test se salta. Pytest sale con 0, así que C1 (`test "$rc" = 1`) falla, como se espera.
- **El paso 3 confirma la causa:** pytest sale con 0 cuando todos los tests elegidos se saltan; los otros quedan *deselected*, no sin recolectar. Así el conteo «2 skipped» prueba que el rojo viene del salto.
- **«Verde» (paso 5):** con el test actual, `CI=true` y el directorio vacío, el test ya no se salta. `compilar_tsp` devuelve `verificado=False` (`validador_tsp.py:31-33`) y la aserción de `test_requerimientos_tsp.py:133` y `:139` falla: rc=1 y «2 failed». El paso se llama «verde» pero espera dos fallos a propósito, porque prueba que en el CI el test falla en vez de saltarse. El verde real con compilador es el paso 6.
- **Formato de salida:** con `addopts = "-q"` (`pyproject.toml:40`) siguen saliendo la línea de resumen y las líneas `PASSED tests/…::test_…` de `-rA`. Los greps anclados `(^|[^0-9])2 …` y `PASSED .*::…` funcionan.
- **Tarea 2:** las sangrías del YAML coinciden con las que piden `grep -qx`: `run:` a 8 espacios y `CI:` y `persist-credentials:` a 10. Ambas líneas quedan dentro de las ventanas `-A7` y `-A4`. El conteo `8 1` también cuadra: 4 líneas nuevas en el checkout, y en Pytest 2 comentarios, `CI:` y el `run:` reemplazado, que es la única línea borrada.
- **Seguridad:** ningún paso posterior al checkout necesita el token, así que `persist-credentials: false` no rompe nada y quita el token de `.git/config` justo cuando el job empieza a ejecutar código de `node_modules`. Fijar `CI: "true"` a mano no tiene efectos secundarios. `-rA` no expone nada: `compilar_tsp` captura la salida del compilador (`capture_output=True`) y nunca la devuelve.
- **Pasos del arquitecto:** el `grep -vqxE "pass|skipping"` aplica `-x` a toda la alternancia y valida bien. El push va sin `--force` y la rama del PR se comprueba antes.

Dos detalles menores, que no considero objeciones:
- El plan no dice dónde escribir `bloqueo.md`. Por convención de la skill, va en `.superpowers/minimax/data-py-typespec-real-r2/`.
- La comprobación con ruff del paso 8 de la Tarea 1 es redundante, porque el test no cambia en este r2. No hace daño.

Límite de esta revisión: solo leí archivos y no ejecuté ningún comando. No revisé la versión anterior del test (`413480bc^`) ni comprobé que `node` y `actionlint` estén instalados en el equipo.

CRITICA: SIN_OBJECIONES
