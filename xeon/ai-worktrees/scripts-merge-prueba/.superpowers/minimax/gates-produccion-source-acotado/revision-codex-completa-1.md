# Revisión completa de Codex (gpt-5.6-sol, solo lectura) sobre f88eb20, 30-nov 05:37

## Bloqueantes

- **El segundo `source` puede sustituir guardas más estrictas del gate seleccionado.** En `merge-4a.sh:20`, `produccion-2026-10-13.sh:20` y `produccion-2026-10-14.sh:20` se carga íntegramente el gate de ci-xeon cuando el gate inicial no define `gate_pr_checks_verdes`. Bash redefine también `gate_4a_condicion`, `gate_base_desarrollada` y `gate_head_intacto`. Por tanto, un `MAVI_GATE` válido que implemente guardas más estrictas pero aún no tenga la función nueva queda degradado silenciosamente; después de que `gate_pr_checks_verdes` devuelva 0, una guarda original que habría bloqueado puede haber sido reemplazada por otra que permita fusionar. Lo confirmé cargando una `gate_4a_condicion` que siempre bloquea y observando que el segundo `source` cambia su definición. Las versiones locales y de ci-xeon coinciden hoy en esas tres funciones, pero el camino configurable mediante `MAVI_GATE` y futuros desfases siguen expuestos. Debe cargarse el fallback sin reemplazar las funciones ya definidas, o restaurar/reaplicar el gate inicial después.

## Observaciones

- **El fallo de `token_for` no impide llamar al gate.** En `produccion-2026-10-13.sh:182,185` y `produccion-2026-10-14.sh:153,156,196`, la forma `GH_TOKEN="$(token_for ...)" gate_pr_checks_verdes ...` está dentro de un `if`/`if !`. En ese contexto, `set -e` no aborta: si la sustitución falla, la función igualmente se ejecuta con `GH_TOKEN` vacío y su resultado decide el flujo. Lo reproduje directamente. Normalmente terminará bloqueando, pero puede utilizar otra credencial disponible para `gh`; si se pretende que la ausencia del token solicitado sea fail-closed, debe capturarse y validarse antes de invocar la función. El stub siempre entrega token (`tests/gates-produccion-ayudante.bash:46`), por lo que esto no está cubierto.

- **Los tests sí ejercitan el comportamiento real y no pasan en vacío.** Ejecutan los tres scripts reales, un `gh` simulado y la función real del gate (`tests/gates-produccion-ayudante.bash:8-18`). La ejecución independiente terminó con 36/36 casos aprobados; también pasaron `bash -n`, ShellCheck de los tests y las comparaciones byte a byte con los originales sellados. Los controles positivos comprueban fusión/alerta y `--match-head-commit`. Sin embargo, el gate alternativo del fixture define las demás guardas permisivamente (`tests/gates-produccion-ayudante.bash:83-89`), así que no detecta el bloqueante anterior. Tampoco cubre fallo de obtención del token, JSON múltiple/malformado, buckets desconocidos ni nombres con tabuladores o saltos de línea.

- `if ! lista="$(...)"` captura correctamente el fallo de `gh` en `produccion-2026-10-14.sh:184`, y `done <<<"$lista"` en `produccion-2026-10-14.sh:206` mantiene `all_ok` y `verificados` en el shell actual. No encontré un problema de `set -euo pipefail` en esos dos cambios.

- El head sigue fijándose antes de comprobar checks, después se aplican base/4a/head y finalmente `--match-head-commit` (`produccion-2026-10-13.sh:173-199`, `produccion-2026-10-14.sh:144-170`, `merge-4a.sh:41-45`). No aparece una ventana TOCTOU nueva.

- No encontré secretos, lecturas de `.env`, cambios al gate local ni lecturas nuevas fuera del gate externo expresamente previsto. El parche entregado coincide byte por byte con el diff solicitado y el worktree quedó limpio.

VEREDICTO: CAMBIOS
