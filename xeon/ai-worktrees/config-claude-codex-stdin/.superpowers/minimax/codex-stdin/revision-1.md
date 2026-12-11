**Revisión de codex-stdin, ronda 1: sin cambios pedidos**

- **Arreglo:** cumple el plan. En `skills/minimax-con-arquitecto-claude/scripts/proveedores.sh:327` y `:330` se agregó `</dev/null` antes de `|| rc=$?` en las dos llamadas a `codex exec`, con modelo y sin él. No cambia nada más.
- **Test:** cumple el criterio de aceptación. Está en `skills/minimax-con-arquitecto-claude/tests/codex-stdin.bats`, que es nuevo.
  - Prepara el entorno igual que `codex-aislado.bats`: `load aislar`, `aislar_entorno`, `skip` si no hay bwrap, `HOME` bajo `~/.cache`, y `REPO`, `STATE` y `XDG_STATE_HOME` de prueba.
  - El `codex` falso lee stdin (`cat >/dev/null`) antes de escribir la respuesta en el archivo de `-o`.
  - El stdin es un FIFO abierto con `exec 7<>` que nadie cierra, y la llamada pasa por `timeout 20`.
  - Exige `-ne 124` y `-eq 0`, y cierra el fd 7 en `teardown`.
  - Cubre los dos casos: sin modelo (`unset`) y con `CODEX_ARQUITECTO_MODEL=m` exportado, que el `bash -c` hijo hereda.
  - Carga los scripts con `SCRIPT_DIR` más `source comun.sh` y `proveedores.sh`, que es el mismo orden de `codex-aislado.bats:136-140`.
- **verificacion.txt:** cuadra con el diff y con el historial de commits.
  - El rojo (exit=1) falla por timeout en las líneas 82 y 89. Esas líneas son las aserciones `-ne 124` del archivo de 91 líneas del commit `8a28c53`. El commit del arreglo `13e42cb` no toca el test, así que el rojo se corrió contra el mismo test que después pasa en verde.
  - El verde da 19/19: `codex-stdin.bats` más `codex-aislado.bats`.
  - `shellcheck -x` termina con exit=0.
  - La verificación final pasa con `carga-segura` (431/431 bats, que incluye los dos tests nuevos), `red-team-fuzzer` y `universal-pattern-detector`, sin hallazgos y con exit=0.
- **Alcance:** solo se tocaron `proveedores.sh` y `tests/codex-stdin.bats`. No hay push, Docker ni cambios en el argv de `codex exec`.
- **Seguridad:** la redirección no abre ningún vector de inyección, IDOR o SSRF ni deja secretos en el código. El test no llama a la API de Codex y borra `$BASE` al terminar.

Una observación que no bloquea: el `codex` falso no comprueba que reciba `-m`. En el caso con modelo, el test confía en que la variable exportada lleva la ejecución por esa rama, pero esa rama ya la cubre `codex-aislado`/`arquitecto-cadena` (test 328).

VEREDICTO: APROBADO
