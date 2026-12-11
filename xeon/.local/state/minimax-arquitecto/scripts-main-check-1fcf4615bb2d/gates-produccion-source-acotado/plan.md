# Plan: del gate de ci-xeon solo entra la regla, y sin token no se consulta

Slug: `gates-produccion-source-acotado` · Rama: `bugfix/gates-produccion-todo-skipped` (sobre `f88eb20`)
Tercer plan del carril. Corrige los dos hallazgos de la revisión completa de Codex (30-nov 05:37) sobre el diff
de los planes `gates-produccion-todo-skipped` y `gates-produccion-alerta-sin-releases`.

## Diagnóstico

1. **Bloqueante de Codex.** `merge-4a.sh:17-21`, `produccion-2026-10-13.sh:17-21` y
   `produccion-2026-10-14.sh:17-21`: cuando el gate cargado no define `gate_pr_checks_verdes`, se hace
   `. "$GATE_CI"` con el gate entero de ci-xeon. Eso redefine también `gate_4a_condicion`,
   `gate_base_desarrollada` y `gate_head_intacto`. Un gate elegido con `MAVI_GATE` que traiga guardas más
   estrictas queda degradado en silencio: su guarda habría bloqueado y la de ci-xeon deja pasar. Hoy las dos
   copias coinciden en esas tres funciones, pero el camino existe. Además el `set -uo pipefail` del gate de
   ci-xeon se aplica al shell del script.
2. **Observación de Codex.** `produccion-2026-10-13.sh:182,185` y `produccion-2026-10-14.sh:153,156,196`:
   en `GH_TOKEN="$(token_for "$ORG")" gate_pr_checks_verdes …`, si `token_for` falla el gate se llama igual con
   `GH_TOKEN` vacío y `gh` usa la credencial que tenga a mano (la cuenta activa, que es otra entidad).
   `merge-4a.sh:23` exporta `GH_TOKEN` sin comprobar que no esté vacío: mismo efecto.

Reproducido con `gh` simulado: 7 tests rojos de 8 (ver Tarea 1).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa. Se acota qué se importa de un
  archivo y se comprueba un valor antes de usarlo; no hay abstracción nueva que justificar.

## Reglas para el constructor

- **Prohibido** exportar, definir o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable
  `CARGA_MAX_*`, y prohibido invocar `~/bin/carga-segura`: el constructor ya corre dentro de un cupo.
- **Prohibido** canalizar `verificar.sh` hacia `head`, `tail`, `grep` u otro filtro: corta la tubería y deja la
  verificación registrada con código 141. Se corre tal cual está escrito.
- No editar nada fuera de este repo: ni `~/.claude/skills/**`, ni `~/.local/share/arquitecto-carriles/**`, ni
  `~/bin/carga-segura`, ni `/home/cesar/Dev/scripts/**`.
- No editar `gate-8a51.sh`, ni los `tests/*.bats` existentes, ni nada bajo `.superpowers/minimax/*/tests/`.
  `tests/gates-produccion-ayudante.bash` solo se reemplaza por la copia de la Tarea 1.
- No tocar `--match-head-commit` ni las llamadas `gate_base_desarrollada`, `gate_4a_condicion`, `gate_head_intacto`.
- Commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin push.
- No leer `.env`. No usar `HUMAN_OVERRIDE`. No usar `gh auth switch`.

## Tarea 1: tests de aceptación en su sitio, en rojo

Archivos (copia **byte a byte** desde `.superpowers/minimax/gates-produccion-source-acotado/tests/`):

- `tests/gates-produccion-ayudante.bash` (reemplaza al actual: agrega el fallo de token al `gh` simulado, el gate
  local estricto y `consulto_gate`/`no_consulto_gate`; lo demás no cambia)
- `tests/gates-produccion-carga.bats` (nuevo)

Rojo esperado (8 tests, fallan 7; pasa el control):

```
bash $S/verificar.sh gates-produccion-source-acotado 1 --rojo 'bats tests/gates-produccion-carga.bats'
```

Verde de la tarea (copias idénticas, shellcheck limpio y la suite anterior sigue en verde con el ayudante nuevo):

```
bash $S/verificar.sh gates-produccion-source-acotado 1 'for f in gates-produccion-ayudante.bash gates-produccion-carga.bats; do cmp ".superpowers/minimax/gates-produccion-source-acotado/tests/$f" "tests/$f" || exit 1; done; shellcheck -x tests/gates-produccion-ayudante.bash tests/gates-produccion-carga.bats && bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/produccion-2026-10-14-alerta.bats tests/merge-4a-checks.bats'
```

Salida esperada: `1..36` y 36 líneas `ok`; código 0. Criterio: los dos archivos idénticos a los originales; commit propio.

## Tarea 2: del gate de ci-xeon se toma solo `gate_pr_checks_verdes`

Archivos: `produccion-2026-10-13.sh`, `produccion-2026-10-14.sh`, `merge-4a.sh`.

En los tres, dentro del bloque `if ! declare -F gate_pr_checks_verdes >/dev/null; then … fi`, estas dos líneas:

```bash
  # shellcheck source=/dev/null
  [ -r "$GATE_CI" ] && . "$GATE_CI"
```

se reemplazan por estas (el resto del bloque y el `declare -F … || { echo "ABORT: …"; exit 1; }` quedan igual):

```bash
  # Del gate de ci-xeon se toma SOLO esa funcion (se lee en un subshell): las demas guardas del gate ya
  # cargado no se pisan, y sus `set` no llegan a este shell.
  if [ -r "$GATE_CI" ]; then
    # shellcheck source=/dev/null
    GATE_DEF="$(. "$GATE_CI" >/dev/null 2>&1 && declare -f gate_pr_checks_verdes)" || GATE_DEF=""
    [ -n "$GATE_DEF" ] && eval "$GATE_DEF"
  fi
```

El `eval` ejecuta el texto de una función que sale del mismo archivo que antes se cargaba entero con `.`: no
amplía la confianza, la reduce a una función. `gate_pr_checks_verdes` no depende de otras funciones del gate.

Verificación:

```
bash $S/verificar.sh gates-produccion-source-acotado 2 'bats -f "gate local" tests/gates-produccion-carga.bats && bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/produccion-2026-10-14-alerta.bats tests/merge-4a-checks.bats'
```

Salida esperada: `1..4` con cuatro `ok`, y `1..36` con 36 `ok`; código 0.

Criterios: con un gate local más estricto ninguno de los tres fusiona aunque el gate de checks apruebe; el control
con gate permisivo sí fusiona; el aborto por falta de la función sigue funcionando; commit propio.

## Tarea 3: sin el token de la cuenta no se consulta el gate

a) `produccion-2026-10-13.sh` y `produccion-2026-10-14.sh`: justo después de la función `gh_for`, se agrega:

```bash
# checks_verdes <repo> <pr>: 0 solo si gate_pr_checks_verdes aprueba con el token de $ORG.
# Sin ese token el gate no se consulta (gh usaria otra credencial): 2 = no verificable.
checks_verdes() {
  local t
  t="$(token_for "$ORG")" || return 2
  [ -n "$t" ] || return 2
  GH_TOKEN="$t" gate_pr_checks_verdes "$1" "$2"
}
```

y cada aparición de `GH_TOKEN="$(token_for "$ORG")" gate_pr_checks_verdes "$r" "$n"` (dos en el 13, tres en el
14) se reemplaza por `checks_verdes "$r" "$n"`, sin cambiar nada más de esas líneas.

b) `merge-4a.sh`: inmediatamente después de la línea que exporta `GH_TOKEN`, se agrega:

```bash
[ -n "$GH_TOKEN" ] || { echo "ABORT: no hay token de muni-graneros: sin token no se consulta ni se fusiona (fail-closed)" >&2; exit 1; }
```

Verificación:

```
bash $S/verificar.sh gates-produccion-source-acotado 3 'bats tests/gates-produccion-carga.bats && test "$(shellcheck -x -f gcc produccion-2026-10-13.sh | grep -c .)" -le 1 && test "$(shellcheck -x -f gcc produccion-2026-10-14.sh | grep -c .)" -le 2 && test "$(shellcheck -x -f gcc merge-4a.sh | grep -c .)" -le 17'
```

Salida esperada: `1..8` y ocho líneas `ok`; código 0.

Criterios: los 8 tests pasan; no queda ningún `GH_TOKEN="$(token_for` delante de `gate_pr_checks_verdes`; commit propio.

## Verificación final

```
bash $S/verificar.sh gates-produccion-source-acotado final 'bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/produccion-2026-10-14-alerta.bats tests/merge-4a-checks.bats tests/gates-produccion-carga.bats'
bash $S/verificar.sh gates-produccion-source-acotado final 'shellcheck -x tests/gates-produccion-ayudante.bash tests/gates-produccion-carga.bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/produccion-2026-10-14-alerta.bats tests/merge-4a-checks.bats && test "$(shellcheck -x -f gcc produccion-2026-10-13.sh | grep -c .)" -le 1 && test "$(shellcheck -x -f gcc produccion-2026-10-14.sh | grep -c .)" -le 2 && test "$(shellcheck -x -f gcc merge-4a.sh | grep -c .)" -le 17 && git diff --quiet origin/main -- gate-8a51.sh && git diff --quiet f88eb20 -- tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/produccion-2026-10-14-alerta.bats tests/merge-4a-checks.bats'
bash $S/verificar.sh gates-produccion-source-acotado final 'red-team-fuzzer .'
bash $S/verificar.sh gates-produccion-source-acotado final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada del primero: `1..44` y 44 líneas `ok`. Todos con código 0.

## Fuera de alcance

- Lo que los dos planes anteriores dejaron fuera de alcance sigue fuera.
- Casos que Codex nombró como no cubiertos y que pertenecen a la función del gate de ci-xeon, no a estos scripts
  (JSON múltiple o malformado, buckets desconocidos, nombres con tabuladores o saltos de línea): los prueba
  ci-xeon en su propia suite.
- `gate-8a51.sh`, ci-xeon y los PR #14 a #29: no se tocan.
- Subir cupos de `carga-segura` (`CARGA_MAX_*`): prohibido.
- Push, PR y merge: los hace el arquitecto después de la revisión.

PLAN_LISTO
