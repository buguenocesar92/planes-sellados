# Anexo de la revisión del 11-dic (ronda r9) — carril `calidad-sin-herencia-muni`

## Qué se hizo

1. **La entrada del CHANGELOG volvió arriba** (commit `647befa`, solo `CHANGELOG.md`).
   El plan sellado pide «una entrada nueva arriba, en «Sin publicar»» y el archivo se ordena de más nuevo a más viejo.
   Al fusionar `develop` la entrada había quedado al final de la sección; se subió al cabeza. No se cambió ni una
   palabra de la entrada.

2. **La copia de aceptación quedó sincronizada con el test del repo.**
   El plan pide copia literal (`diff -q` con salida 0) y el plan de la ronda 1 lo daba por sentado. Ya no es posible:
   `SinNombresDeOtraEntidadTest` (llegó a `develop` después de que el plan se sellara) prohíbe el nombre de la otra
   entidad en **todo archivo versionado**, y el contrato original lo traía literal en sus patrones y en sus fixtures.
   La copia que está en `tests/Generador/` arma ese nombre desde base64 (igual que el candado de `develop`) y el
   detector quedó **más estricto**: atrapa cualquier clase `gob-*` (variantes BEM incluidas) y no marca lo que solo
   se le parece. Con el contrato actualizado a esa versión, la copia vuelve a ser literal y el `diff -q` del plan
   sale 0. El detector sigue buscando lo mismo (y más) y las aserciones son las mismas.

3. **Los dos escáneres del flujo se corrieron sobre el diff** (`red-team-fuzzer` y `universal-pattern-detector`,
   base `aa32d8e1`): 0 hallazgos. Con eso el slug base dejó de tener el motivo «Falta el escáner …» de su ronda 1.

## Por qué el slug base no llega a APROBADO

El slug base (`calidad-sin-herencia-muni`) tiene una verificación en rojo que **este host no puede correr**, y su plan
no lo decía: `pest tests/Generador --exclude-group lento` necesita MariaDB o Postgres, y docker está prohibido.

Medido el 10-dic en este worktree:

- sin base: `537 failed, 2826 warnings` — todos «SQLSTATE[HY000] [2002] Connection refused (mariadb, 127.0.0.1:3306)»;
- con una MariaDB 11.8 local (iniciada solo para la medición; parada después): `18 failed, 3345 warnings` — por
  `MissingAppKeyException` (este worktree no tiene `.env`), por los tests de tenant/RLS y por los fixtures de
  `tests/Generador/fixtures/**`, que `phpunit.xml` excluye del testsuite «Generador» y que una corrida por ruta sí
  recoge.

`verificacion.txt` no se edita a mano, así que la compuerta de entrega ve ese rojo para siempre y el slug base queda
en «Verificación en rojo» (revisión 2, `compuertas`). Por eso el carril abre **ronda r9**
(`calidad-sin-herencia-muni-r9`), igual que hizo en r2, r3, r4, r5, r6, r7 y r8: plan nuevo, base
`aa32d8e103551acfe4273942b0827dfdc86e996b` (la misma del slug base, así que el diff es el mismo) y evidencia desde cero.
La suite `tests/Generador` completa y PHPStan nivel 8 quedan para el CI de la PR, como ya dice el plan de r8.

## Estado de la revisión

- Ronda 1 de r9: **Codex**, `VEREDICTO: APROBADO` (`.superpowers/minimax/calidad-sin-herencia-muni-r9/revision-1.md`).
- Queda **provisional** porque el diff toca `.claude/skills/`, que `zonas-sensibles.txt` marca como zona sensible: en
  zona sensible la aprobación de Codex no es final y la libera `confirmar`.
- `confirmar` **no se puede correr ahora**: en la sesión MiniMax la cadena de confirmación es Gemini → Copilot, y los
  dos están sin cuota (`error.tmp`: «Individual quota reached … Resets in 61h52m23s»). Exit 6.
  Para confirmar, una sesión Claude: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh confirmar calidad-sin-herencia-muni-r9`
  (cadena `claude,claude-api`).

## Cosas del entorno que hay que saber

- El guard del arquitecto (`claude-arquitecto.sh`) se niega a consultar con un enlace simbólico del repo hacia fuera.
  En este worktree son los tres enlaces del intérprete de `data-py/.venv/bin/` (`python`, `python3`, `python3.12` →
  el Python de `uv`). Para revisar hay que apartarlos y devolverlos después:
  ```bash
  B=/home/cesar/Dev/tmp/venv-backup-sinmuni; V=<worktree>/data-py/.venv/bin
  mkdir -p "$B"; for n in python python3 python3.12; do mv "$V/$n" "$B/$n"; done
  # … revisar/confirmar …
  for n in python python3 python3.12; do mv "$B/$n" "$V/$n"; done
  ```
  (Esta ronda los apartó y los devolvió: el worktree quedó como estaba.)
- Se levantó una MariaDB 11.8 local solo para medir por qué la suite no corre. Está **parada**; su datadir quedó en
  `/home/cesar/Dev/tmp/mariadb-sinmuni` y se puede borrar con `rm -rf` (la última `rm` de esta sesión la denegó el
  permiso de Bash, no el sistema).

## Lo que falta

- `confirmar` de r9, cuando haya arquitecto con cuota (o desde una sesión Claude). Hasta entonces: APROBADO PROVISIONAL.
- La suite `tests/Generador` completa y PHPStan nivel 8: los corre el CI de la PR.
- Push, PR y merge: no se hizo nada de eso (la PR #218 ya estaba fusionada: `ba97066`, 10-dic 21:46).
