# Crítica Codex 1 de ci-tests-reales-r6 (2026-12-04 08:51, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

No encontré defectos reales en el plan r6.

- **HEAD y commits:** el reflog del worktree muestra HEAD en `c46d60b`, que es el merge de origin/main sobre `2d81347`. Los cuatro commits (`2d81347 cac800b fefa78c 993da24`) siguen el orden de `git log` (del más nuevo al más viejo) que espera el test de la verificación final.
- **Tests de la Tarea 1:** los nueve `.bats` que nombra existen. `make hooks` existe (`Makefile:60`) y pone `core.hooksPath .githooks`, que es justo lo que comprueba el guion.
- **Comandos de `verificar.sh`:** los del guion son idénticos a los del cuerpo, en la Tarea 1 y en `final`. `verificar.sh` corre cada comando con `bash -c` en la raíz del repo, así que `~` y `$HOME` se expanden bien. La última línea que escribe es `### VERIFICAR fin … exit=<rc>` (línea 179), así que el `tail -n 1 | grep -qF 'exit=0'` funciona.
- **Árbol limpio:** no hay bloques `codigo` ni commits. Lo que se escribe queda en `.superpowers/`, que la verificación de árbol limpio deja fuera con `:!.superpowers`.
- **`sesion estado`:** siempre sale 0, así que no corta el guion.
- **Docker:** está declarado en `## Docker permitido` y acotado a `compose config`, `image inspect` y `run --rm --network none`.
- **Servidores y secretos:** el guion no contacta servidores reales; `gh` solo aparece en el final remoto, que corre el arquitecto fuera del guion. No hay secretos.

Un detalle que no llega a objeción: `--format=%h` depende de que el hash abreviado siga teniendo 7 caracteres. Es igual en el cuerpo y en el guion, y si el repo creciera fallaría en rojo y lo veríamos, no daría un verde falso.

VEREDICTO: APROBADO
