# rescate-extract-ir-red-interna-r5: solo evidencia, con base en la punta de feature/hefesto-desplegar, para que la revisión vea solo lo que #85 lleva

Base de la revisión: `34b4040e5a94d1b3aaa9fee26adb8c31bd22317e` (la punta de `feature/hefesto-desplegar` que entró en el
merge `fbcc9f0`, con #84). HEAD: `fbcc9f0` (sin commits nuevos en r5). PR Hefesto-spa/infra-contabo#85 contra
`feature/hefesto-desplegar`. Zona sensible (infra-contabo).

## Diagnóstico

- r5 (4-dic): la base avanzó con #84 (`34b4040`) y se trajo con merge limpio `fbcc9f0`. La revisión de r4 quedó sin veredicto (Codex se colgó sin cuota y se cortó por PID). r5 rehace la evidencia sobre `fbcc9f0` con base `34b4040`.

- r3 construyó las Tareas 1–5 (`6c8e56b`, `d916201`, `0c126d5`, `1d660d3`, `5e976e1`), que aprobaron Gemini
  (revision-1) y Codex (revision-2).
- La revisión 3 de Codex dio CAMBIOS fuera de alcance: su base era anterior a los merges de la rama base (`2c0c033`,
  `fbcc9f0`), y el diff arrastraba contenido ya fusionado de otros PR (#79, #80).
- Desde entonces se trajo la base con merge (`fbcc9f0`, sin conflictos): behind=0 respecto de
  `origin/feature/hefesto-desplegar` = `34b4040`.
- r5 no cambia nada: rehace la evidencia sobre `fbcc9f0` con base `34b4040`. El diff `34b4040..fbcc9f0` es exactamente lo
  que #85 lleva a su base: los cinco commits del carril (`git log --no-merges 34b4040..HEAD`), 31 archivos.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. r5 no cambia código: es evidencia sobre lo ya commiteado.

## Tarea 1: evidencia en verde sobre `fbcc9f0`

Sin cambios ni commit. Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/extract-ir-plantilla.bats tests/isla-red-interna-abc.bats tests/isla-red-interna-def.bats tests/islas-red-interna-infra.bats tests/islas-red-interna-validar.bats'` → 0 (el test de paridad se salta en local sin `CI=true`; lo exige el final remoto).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'` → 0.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse fbcc9f0)" && test "$(git log --no-merges --format=%h 34b4040..HEAD | tr "\n" " ")" = "5e976e1 1d660d3 0c126d5 d916201 6c8e56b "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Sin bloque guion, sobre `fbcc9f0` ya empujado:

- `bash $S/verificar.sh rescate-extract-ir-red-interna-r5 final 'P=85 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh rescate-extract-ir-red-interna-r5 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/rescate-extract-ir-red-interna --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "(^|[[:space:]])ok [0-9]+ paridad \(solo CI\)" <<<"$L" && ! grep -qE "ok [0-9]+ paridad \(solo CI\).*# skip" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-extract-ir-red rescate-extract-ir-red-interna-r5`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse fbcc9f0)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/extract-ir-plantilla.bats tests/isla-red-interna-abc.bats tests/isla-red-interna-def.bats tests/islas-red-interna-infra.bats tests/islas-red-interna-validar.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse fbcc9f0)" && test "$(git log --no-merges --format=%h 34b4040..HEAD | tr "\n" " ")" = "5e976e1 1d660d3 0c126d5 d916201 6c8e56b "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r5 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Docker permitido

El mismo de r3: `docker compose version` y `docker compose config --format json` solo dentro del test «paridad (solo
CI)» de `tests/isla-red-interna-abc.bats` y solo con `CI=true` (en el job bats de GitHub Actions). En local ese test
hace `skip` antes de buscar Docker; ni el guion ni el constructor ejecutan `docker`.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/rescate-extract-ir-red-interna-r5/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de rescate-extract-ir-red-interna-r5 (2026-12-04 08:51, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan.
>
> - **Comandos del guion iguales al plan:** los de `verificar.sh` en el guion (líneas 58, 60, 65, 68 y 71) son copia literal de los del cuerpo (líneas 27, 28, 32, 33 y 34). `$SLUG` lo exporta `construir-b.py`.
> - **Los archivos existen:** las cinco suites `.bats`, `tests/red-interna.bash` y `roles/islas/files/isla-desplegar` están en el repo, y el `Makefile` trae los objetivos `hooks` y `shellcheck`.
> - **HEAD es el correcto:** la rama del worktree apunta a `fbcc9f0cbd01…`, así que el `test` del bloque 0 y el de la verificación final se cumplen.
> - **Sin Docker en local:** en el test «paridad (solo CI)», `guarda_paridad` hace `skip` antes de buscar Docker cuando `CI` no vale `true`. El guion no ejecuta `docker`, y el permiso de Docker está acotado al CI.
> - **El árbol queda limpio:** r5 no escribe nada fuera de `.superpowers/`, y el caché `.ansible/` de `ansible-lint` está en `.gitignore`, así que la comprobación de `git status` de la verificación final no falla por eso.
> - **Sin servidores ni secretos:** el guion no toca red ni servidores reales. Lo que usa `gh` está en la sección «Final remoto», que no tiene bloque guion y la corre solo el arquitecto.
> - **Sin contradicciones:** r5 no commitea, HEAD debe seguir en `fbcc9f0` y no hay bloques `codigo`; eso es coherente con «Fuera de alcance».
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 34b4040e5a94d1b3aaa9fee26adb8c31bd22317e: la punta de la rama base que entró en el último merge; el diff es solo el carril.

## Fuera de alcance

- Cualquier cambio de código, tests, workflow o docs: r5 no commitea. HEAD debe seguir en `fbcc9f0`.
- Declarar `red_interna` en una isla real (lo decide César).
- Push, PR y final remoto (los hace el arquitecto). `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
