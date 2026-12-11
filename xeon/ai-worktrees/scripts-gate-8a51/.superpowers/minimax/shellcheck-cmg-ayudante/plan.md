# Plan: shellcheck-cmg-ayudante

Rama `bugfix/gate-8a51-todo-skipped` (PR #21, punta de la pila #18 → #19 → #20 → #21) de `buguenocesar92/scripts`.
Worktree `/home/cesar/ai-worktrees/scripts-gate-8a51`. El arreglo va como commit nuevo en la punta: nada de rebase ni
force-push de la pila. Sin push en esta tarea (lo hace el arquitecto tras la revisión).

## Diagnóstico

- `ci-xeon/tests/cmg-ayudante.bash:150` dice `IFS== read -r p a z <<<"$x"`. shellcheck lo marca **SC1097 (error)**:
  `==` en una asignación es ambiguo. Bash lo interpreta como `IFS='='` (asignación del literal `=`), así que el
  comportamiento actual es el correcto; solo hay que escribirlo sin ambigüedad: `IFS='=' read -r p a z <<<"$x"`.
  El error vino con PR #18 (`feature/automerge-parches`, 7f6f593) y sigue igual en la punta.
- `ci-xeon/tests/cmg-ayudante.bash:63` asigna `EST` y `ALERTAS`; shellcheck da **SC2034 (warning)** porque no las
  ve usadas, pero las leen los `.bats` que cargan el ayudante (p. ej. `test-cve-merge-gate-alerta.bats:57` y
  `test-cve-merge-gate-dependabot-pr.bats:16` usan `$ALERTAS`). Es un falso positivo; para que `shellcheck -x` salga 0
  se silencia con una directiva justo encima de esa línea, explicando el porqué.
- Reproducción: `shellcheck -x ci-xeon/tests/cmg-ayudante.bash` sale 1 con SC1097 (línea 150) y SC2034 (línea 63).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: son dos líneas de sintaxis en un ayudante de tests.

## Tarea 1: cmg-ayudante.bash limpio en shellcheck

Archivo único: `ci-xeon/tests/cmg-ayudante.bash`. No se toca ningún otro archivo.

### Paso 1 (rojo)

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh shellcheck-cmg-ayudante 1 --rojo 'shellcheck -x ci-xeon/tests/cmg-ayudante.bash'`

### Paso 2 (mínimo)

1. Línea 150: reemplazar exactamente `    IFS== read -r p a z <<<"$x";` por `    IFS='=' read -r p a z <<<"$x";`
   (el resto de la línea queda igual).
2. Encima de la línea 63 (`  EST="$AI_CORE_STATE_DIR/muni/cve-merge-gate"; ALERTAS="$CI_ESTADO_MUNI/alertas"`),
   con la misma sangría de dos espacios, agregar:
   `  # shellcheck disable=SC2034  # EST y ALERTAS las leen los .bats que cargan este ayudante`
   La línea 63 no cambia.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh shellcheck-cmg-ayudante 1 'shellcheck -x ci-xeon/tests/cmg-ayudante.bash'
```

Aceptación:
- `shellcheck -x ci-xeon/tests/cmg-ayudante.bash` sale 0 (sin ningún aviso);
- `git diff --stat HEAD~1 -- . ':!.superpowers'` (tras el commit) muestra solo `ci-xeon/tests/cmg-ayudante.bash`,
  con 1 línea cambiada y 1 agregada.

### Commit

`git commit --only -m "fix(ci-xeon): cmg-ayudante.bash pasa shellcheck (IFS='=' explícito y SC2034 de variables que leen los bats)" -- ci-xeon/tests/cmg-ayudante.bash`

## Verificación final

La suite `ci-xeon/tests/` tiene que quedar igual que la línea base (los rojos de
`.superpowers/minimax/shellcheck-cmg-ayudante/linea-base-rojos.txt`, medidos en 8e39ca7 antes del cambio; vacío =
todo verde):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh shellcheck-cmg-ayudante final 'set -o pipefail; s="$(mktemp)"; trap "rm -f \"$s\"" EXIT; shellcheck -x ci-xeon/tests/cmg-ayudante.bash && { ~/bin/carga-segura final-shellcheck-cmg -- bats ci-xeon/tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/shellcheck-cmg-ayudante/linea-base-rojos.txt'
```

## Fuera de alcance

- Cualquier otro archivo, incluido `ci-xeon/cve-merge-gate` y los `.bats`.
- Rebase, force-push, push, PR, merge y tags (el push lo hace el arquitecto; el merge, la sesión principal).
- Las ramas #18, #19 y #20: el arreglo vive solo en la punta (#21).
- Los archivos de la skill `minimax-con-arquitecto-claude` y de `~/.local/share/arquitecto-carriles`.
- `~/Dev/scripts` (checkout principal) y el repo anidado `~/Dev/scripts/ci-xeon`.

PLAN_LISTO
