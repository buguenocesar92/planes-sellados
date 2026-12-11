No hay cambios que pedir: lo que hizo MiniMax cumple el plan.

**Cambios fuera de alcance:** ninguno. El diff solo toca `README.md`, `tests/readme_destino.bats`, `tests/guard_unico.bats` y `tests/mordida_guard_unico.sh`, como pide el plan. No modifica ningún script de producción ni los composes.

**Tarea 1 (README):**
- Se borró la fila `DB_SSL_PARAMS` y se reescribió el párrafo de Coolify.
- Cada frase que buscan los tests queda en una sola línea física: «el entorno no puede quitar la CA» (`README.md:84`), «Ficheros canónicos», «No se versionan copias en `ops/`» y la de «delega en».
- El párrafo «Pendiente» va en una sola línea y antes del de «Ficheros canónicos», entre las líneas que indica el plan.
- `tests/readme_destino.bats` es igual al texto del plan. `verificacion.txt` registra los cinco tests en rojo antes del cambio y en verde después, con `receta.bats` en verde.

**Tarea 2 (una sola copia del guard):**
- `tests/guard_unico.bats` es igual al texto del plan.
- `tests/mordida_guard_unico.sh` sigue los requisitos exactos:
  - es ejecutable (100755) y trabaja sobre un clon temporal fijado al HEAD, con limpieza al salir;
  - `espera_falla` es la del plan y hay un control previo con los siete tests en verde;
  - tiene las 11 mordidas, cada una en líneas separadas;
  - solo las mordidas 7 a 11 llevan el comentario del `$` y `# shellcheck disable=SC2016`, y no hay otros `disable`.
- Cada mordida rompe exactamente el test que el plan le asigna:
  - la 1 versiona una segunda copia (test 1);
  - la 10 cambia todas las apariciones, también la del comentario, así que el test 4 no queda en verde solo por el comentario;
  - la 9 mete `${X:-}` en los parámetros y la 11 saca `PGSSLMODE` del entorno.

**Tarea final:** `verificacion.txt` registra los diez comandos del plan, todos con salida 0:
- `bats` da `1..173` sin `not ok`, que cuadra con 161 + 5 + 7;
- `shellcheck`, `bash -n` y `sh -n` pasan;
- `coolify-check --base-datos` da OK con los dos composes;
- `gitleaks` no encuentra filtraciones, `red-team-fuzzer` da 0 hallazgos y `universal-pattern-detector` da 0 altos y 0 medios;
- el árbol queda limpio.

Los commits (16:20) son anteriores a la verificación final (16:22), así que esta cubre el HEAD. `status.txt` muestra el árbol limpio.

**Seguridad:** el cambio son documentación y tests de shell que solo modifican el clon temporal. No hay rutas de inyección, IDOR ni SSRF, ni secretos.

**Observación sin efecto en el veredicto:** en `README.md:40` la línea «aplica la política;» quedó cortada demasiado pronto. Es solo de estilo y no rompe ningún requisito del plan.

**Pendiente para ti, como fija el plan:** decidir el re-alcance de las objeciones 1 a 3, incluido llevar los commits de respaldo y restauración a otra PR. Además, `ops/configure.sh` todavía no falla si falta `PGSSLMODE` ni valida `PGHOSTADDR`. La PR queda en borrador y sin merge hasta que lo decidas.

VEREDICTO: APROBADO
