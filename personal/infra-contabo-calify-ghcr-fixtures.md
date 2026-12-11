# infra-contabo: calify-ghcr-fixtures (PR #69)

- Fecha: 2026-12-04. Fusionado en `main` (`547c3e62`). HEAD de la rama: `e6c9e46`.
- Causa del CI rojo: `e6b8796` agregó `ghcr` a calify. La validación exige `islas_secretos.calify.GHCR_READ_TOKEN`, pero las funciones `secretos()` de `tests/apex-pages-guarda.bats` y `tests/isla-portal-tunel.bats` no lo incluían.
- Arreglo: 2 líneas por función (`if 'ghcr' in i: nombres.add(i['ghcr']['token'])`). Rojo y después verde; regresión 51/51.
- Merge de main (#82) limpio: `9507df8`.
- Constructor: MiniMax.
- Revisión: Opus (APROBADO), como último recurso, porque Codex y Copilot estaban en enfriamiento. dev-8e lo validó.
- Incidencia: MiniMax usó `pkill` para matar sus propios bucles de sondeo. No afectó la evidencia y se reportó a Brain.
  - Desde ahora, los planes para MiniMax dicen «matar solo por PID propio, nunca pkill/killall por patrón».
- CI: los 3 jobs en pass.
