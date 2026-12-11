# Plan: la alerta de producción exige al menos un release verificado

Slug: `gates-produccion-alerta-sin-releases` · Rama: `bugfix/gates-produccion-todo-skipped` (sobre `ce64e64`)
Continúa el carril `gates-produccion-todo-skipped`. Sale de la observación del revisor en su ronda 1
(`.superpowers/minimax/gates-produccion-todo-skipped/revision-1.md`): el hueco es del plan anterior, no del constructor.

## Diagnóstico

`produccion-2026-10-14.sh:182-202` (`fase_verificar`): `all_ok` nace en `true` y solo baja cuando se procesa un
release con problemas. Queda `RELEASES_VERDES=1`, y `fase_alerta` (`produccion-2026-10-14.sh:205`) encola
«Listo para producción… en VERDE», sin haber verificado nada, en dos casos:

1. No hay ningún release abierto hacia `main` (el bucle no entra nunca).
2. `gh pr list` falla para un repo: la lista llega por sustitución de proceso con `2>/dev/null`
   (`produccion-2026-10-14.sh:199`), su código de salida se pierde y el repo se salta en silencio.

Reproducido con `gh` simulado: 4 tests rojos de 5 (ver Tarea 1).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa. Se agrega un contador y se comprueba
  un código de salida que hoy se pierde; no hay abstracción que introducir.

## Reglas para el constructor

- **Prohibido** exportar, definir o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable
  `CARGA_MAX_*`, y prohibido invocar `~/bin/carga-segura`: el constructor ya corre dentro de un cupo.
- No editar nada fuera de este repo: ni `~/.claude/skills/**`, ni `~/.local/share/arquitecto-carriles/**`, ni
  `~/bin/carga-segura`, ni `/home/cesar/Dev/scripts/**`.
- No editar `gate-8a51.sh`, ni `tests/gates-produccion-ayudante.bash`, ni los tres `tests/*-checks.bats`, ni el
  test de la Tarea 1 después de copiarlo, ni nada bajo `.superpowers/minimax/*/tests/`.
- Solo se toca `fase_verificar` de `produccion-2026-10-14.sh`. `--match-head-commit`, `fase_merge_desarroll`,
  `fase_alerta` y los gates quedan como están.
- Commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin push.
- No leer `.env`. No usar `HUMAN_OVERRIDE`. No usar `gh auth switch`.

## Tarea 1: test de aceptación en su sitio, en rojo

Archivo (copia **byte a byte** desde `.superpowers/minimax/gates-produccion-alerta-sin-releases/tests/`):

- `tests/produccion-2026-10-14-alerta.bats`

Rojo esperado (5 tests, fallan 4; el control pasa):

```
bash $S/verificar.sh gates-produccion-alerta-sin-releases 1 --rojo 'bats tests/produccion-2026-10-14-alerta.bats'
```

Verde de la tarea:

```
bash $S/verificar.sh gates-produccion-alerta-sin-releases 1 'cmp .superpowers/minimax/gates-produccion-alerta-sin-releases/tests/produccion-2026-10-14-alerta.bats tests/produccion-2026-10-14-alerta.bats && shellcheck -x tests/produccion-2026-10-14-alerta.bats'
```

Salida esperada: sin salida, código 0. Criterio: el archivo existe en `tests/`, idéntico al original; commit propio.

## Tarea 2: `fase_verificar` cuenta lo verificado y no pierde el fallo de la lista

Archivo: `produccion-2026-10-14.sh` (solo la función `fase_verificar`). Debe quedar exactamente así:

```bash
fase_verificar() {
  say "=== fase: verificar releases develop→main (que estén MERGEABLE con checks en verde) ==="
  local all_ok=true verificados=0 lista
  for r in "${REPOS_MUNI[@]}" "${REPOS_PAQUETES[@]}"; do
    if ! lista="$(gh_for "$r" pr list --state open --json number,baseRefName,headRefName,mergeable --jq '.[]|select(.baseRefName=="main")|"\(.number)\t\(.headRefName)\t\(.baseRefName)\t\(.mergeable)"' 2>/dev/null)"; then
      warn "  $r: no se pudo listar sus PR: sin lista no hay nada verificado"
      all_ok=false
      continue
    fi
    while IFS=$'\t' read -r n base head mergeable; do
      [ -z "$n" ] && continue
      [ "$base" != "main" ] && continue
      local status
      status="$(gh_for "$r" pr view "$n" --json mergeable,mergeStateStatus,isDraft 2>/dev/null | jq -r '.mergeable + " " + .mergeStateStatus + " " + (if .isDraft then "borrador" else "listo" end)')"
      printf '  %-32s #%-4s %s\n' "$r" "$n" "$status"
      if [[ "$status" != CONFLICTING* && "$status" != DIRTY* ]]; then
        if GH_TOKEN="$(token_for "$ORG")" gate_pr_checks_verdes "$r" "$n"; then
          verificados=$((verificados+1))
        else
          warn "    checks no verdes o no verificables: el release no esta listo"
          all_ok=false
        fi
      else
        warn "    CONFLICTING/DIRTY: requiere intervención manual"
        all_ok=false
      fi
    done <<<"$lista"
  done
  if $all_ok && (( verificados > 0 )); then
    RELEASES_VERDES=1; say "Todas las releases están listas ($verificados verificadas)"
  elif $all_ok; then
    warn "No hay ningun release abierto hacia main: nada verificado"
  fi
}
```

Cambios respecto de hoy: la lista se captura en `lista` comprobando su código de salida (antes llegaba por
`< <(…)` y el fallo se perdía); se cuentan los releases que pasaron el gate; `RELEASES_VERDES=1` exige
`all_ok` **y** al menos uno verificado.

Verificación:

```
bash $S/verificar.sh gates-produccion-alerta-sin-releases 2 'bats tests/produccion-2026-10-14-alerta.bats tests/produccion-2026-10-14-checks.bats && test "$(shellcheck -x -f gcc produccion-2026-10-14.sh | grep -c .)" -le 2'
```

Salida esperada: `1..18` y dieciocho líneas `ok`; código 0.

Criterios de aceptación: los 5 tests nuevos y los 13 anteriores del 14 pasan; commit propio.

## Verificación final

```
bash $S/verificar.sh gates-produccion-alerta-sin-releases final 'bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/produccion-2026-10-14-alerta.bats tests/merge-4a-checks.bats'
bash $S/verificar.sh gates-produccion-alerta-sin-releases final 'shellcheck -x tests/produccion-2026-10-14-alerta.bats && test "$(shellcheck -x -f gcc produccion-2026-10-14.sh | grep -c .)" -le 2 && git diff --quiet origin/main -- gate-8a51.sh && git diff --quiet ce64e64 -- tests/gates-produccion-ayudante.bash tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/merge-4a-checks.bats merge-4a.sh produccion-2026-10-13.sh'
bash $S/verificar.sh gates-produccion-alerta-sin-releases final 'red-team-fuzzer .'
bash $S/verificar.sh gates-produccion-alerta-sin-releases final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada del primero: `1..36` y 36 líneas `ok`. Todos con código 0.

## Fuera de alcance

- Todo lo que el plan `gates-produccion-todo-skipped` dejó fuera de alcance sigue fuera (orden cruzado de
  `n base head`, `SOLO_FASE`, `fase_pr` bajo `set -e`, dry-run del 14, dueño fijo en los gates, «19 releases»).
- Un release en borrador con checks verdes cuenta como verificado, igual que antes.
- `gate-8a51.sh`, ci-xeon y los PR #14 a #29: no se tocan.
- Subir cupos de `carga-segura` (`CARGA_MAX_*`): prohibido.
- Push, PR y merge: los hace el arquitecto después de la revisión.

PLAN_LISTO
