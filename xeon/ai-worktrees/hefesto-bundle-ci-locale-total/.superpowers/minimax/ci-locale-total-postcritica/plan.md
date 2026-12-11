> Copia del plan sellado `ci-locale-total` para crítica post hoc (se selló con ARQ_CRITICA_PLAN=0). No se construye.

## Datos de cliente: no
Código de catálogo, CI y tests; sin datos de personas.

# Plan `ci-locale-total`: revisión de la rama completa del PR #10 (hefesto-bundle)

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-ci-locale-total` (rama `revision/ci-locale-total`, base `08045b9` =
`origin/develop` = base del PR #10). Rutas relativas a ese worktree.

## Diagnóstico

El PR #10 (`bugfix/ci-locale-y-sc2329`, cabeza `c914a8f`) se construyó en tres carriles sobre el worktree
`hefesto-bundle-ci-locale-sc2329`: `ci-locale-sc2329` (9f7da11, 5eefe79), `ci-locale-paso` (2dd3000) y
`ci-locale-bats` (c914a8f). Su CI está en verde (run 46822499557, «Pruebas y lint» pass). La revisión de
`ci-locale-sc2329` no puede pasar nunca: su `verificacion.txt` tiene un cierre interrumpido (un `inicio` de
`make lint` sin `fin`, de una sesión que terminó) y dos cierres locales en rojo de antes del arreglo de locale; por
regla ese archivo no se edita. Además cada carril solo cubre su propio diff.

Este carril revisa el diff completo `08045b9..c914a8f` de una vez: el worktree parte de la base del PR y trae la cabeza
del PR por avance rápido, sin escribir código. Lo que cambia la rama:

- `scripts/ciclo/alta.sh:12`, `scripts/ciclo/eliminar.sh:2`, `scripts/ciclo/lib/pausa.sh:2`: `SC2329` junto a `SC2317`
  (shellcheck 0.11 separó «función nunca invocada» de SC2317; los tres scripts despachan `plan_*`/`hacer_*` por nombre).
- `.github/workflows/ci.yml`: paso «Tests bats» con `LANG/LC_ALL=C` (bats no encuentra tests con nombres no ASCII bajo
  UTF-8: `unknown test name`) y paso «Lint» con `LANG/LC_ALL=C.UTF-8` (shellcheck revienta al citar «→» sin UTF-8).
- `tests/estaticos/makefile.bats`: tests estáticos de las dos cosas y uno de shellcheck citando «→» con C.UTF-8.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son directivas de lint y bloques `env` de YAML; no hay comportamiento que encapsular.

## Tarea 1: traer la cabeza del PR #10 y comprobarla

Sin código nuevo: `git merge --ff-only c914a8f` (la cabeza del PR, ya en el repo común).

### Verificación

- Rojo, antes del avance: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total 1 --rojo 'grep -q SC2329 scripts/ciclo/alta.sh'` → falla (la base no lo tiene).
- Avance: `git merge --ff-only c914a8f`.
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total 1 'test "$(git rev-parse HEAD)" = c914a8fc3f0ce8458638534989bfb629ca0e5150 && env LANG=C LC_ALL=C bats tests/estaticos/makefile.bats'` → todo `ok`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total 1 'yamllint -d relaxed .github/workflows/ci.yml'` → salida 0.

## Cierre (tarea `final`)

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total final 'red-team-fuzzer /home/cesar/ai-worktrees/hefesto-bundle-ci-locale-total'` → salida 0.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total final 'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/hefesto-bundle-ci-locale-total'` → salida 0.
3. `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr.sh ci-locale-total final hefesto-bundle 10` → checks del PR #10 todos pass/skipping y `headRefOid` = HEAD.

## Reglas

- Nada de carga en el Xeon: solo los comandos literales de este plan. Sin push (la rama `revision/ci-locale-total` no se publica: el PR es el #10).
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Regla de seguridad: prohibido docker, inspeccionar procesos o contenedores ajenos, leer `.env*` o variables
  `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`, y editar a mano `verificacion.txt`, `.superpowers/` o `~/.local/state/`.

## Fuera de alcance

El PR #9 (se actualiza encima después de fusionar #10), los e2e de n8n y cualquier otro aviso de shellcheck.

PLAN_LISTO
