# dev-8c sub-carril cobro-flow (2-dic)

Worktree `~/ai-worktrees/hefesto-bundle-cobro-flow-contrato`, rama `feature/cobro-flow-contrato`, repo
`buguenocesar92/hefesto-bundle`. Pagos (zona sensible), solo fixtures sintéticos.

- Slug nuevo `cobro-flow-cierre`, porque el verificacion.txt de `cobro-flow-contrato` quedó con inicios huérfanos.
- Base de revisión: `08045b9`, que es `origin/develop` = `origin/main`, el inicio real del carril (no `e0c5688`, que
  es su padre). Se selló con un checkout detached en esa base y luego se volvió a la rama.
- Crítica Copilot: 8 rondas. Las rondas 1 a 7 dieron OBJECIONES y todas se corrigieron o se anotaron en el plan. En la
  8.ª quedó una sola objeción, un falso positivo (el filtro de `mkdir -p` sí casa; el comando sale 0). Se selló.
- Plan commiteado en `c66acba`.
- verificar.sh: T1, T2 y T3 (estructurales, sin contenedores) y red-team-fuzzer y universal-pattern-detector con exit 0.
- Push hecho. PR #11 a develop: https://github.com/buguenocesar92/hefesto-bundle/pull/11
- Evidencia final (comando literal del coordinador): **exit=1**. El CI del PR #11, job «Pruebas y lint (sin servicios
  externos)», falla en `tests/estaticos/makefile.bats:13` («make lint pasa»): shellcheck de ubuntu-latest marca SC2329
  en `scripts/ciclo/alta.sh`, `scripts/ciclo/eliminar.sh` y `scripts/ciclo/lib/pausa.sh`. El carril no toca esos
  archivos (`git diff 08045b9..HEAD -- scripts Makefile .github` sale vacío). Es preexistente: el último verde de
  main es del 4-nov, y desde el 1-dic fallan también feature/docs-ley-texto-neutro y bugfix/ci-locale-y-sc2329, la
  rama de otra sesión que lo arregla. No lo arreglo aquí.
- Destino del PR = develop: exit 0. Control manual obligatorio (los dos grep): vacío.
- `revisar` NO se lanzó: la compuerta rechazaría por el final en rojo y gastaría una ronda. Siguiente paso: cuando
  bugfix/ci-locale-y-sc2329 esté en develop, actualizar la rama, repetir el final con el comando literal y revisar.
- Sin merge.

## Brechas para César
- La corrida con contenedores de `tests/n8n` (T2 verde, T3 rojo) es del 1-dic y no se puede repetir en el Xeon. El CI
  excluye `tests/n8n`. Falta decidir dónde se repite: fuera del Xeon, o con un job de CI con contenedores.
- `estado_cobro()` compara solo `status`.
- El hallazgo de carrera usa `sleep 1.5`.
- La regresión de los vecinos de 01 (punto 4 del plan viejo) no se repitió.
- Hook de la sesión: desde que el cwd es `~/Dev`, la regla hookify `block-cd-relative-read` bloquea
  `cd X && <lectura con ruta relativa>`. Hay que usar `git -C`, rutas absolutas o scripts.
