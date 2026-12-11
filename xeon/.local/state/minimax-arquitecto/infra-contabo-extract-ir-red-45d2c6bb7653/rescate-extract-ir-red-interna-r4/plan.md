# rescate-extract-ir-red-interna-r4: solo evidencia, con base en la punta de feature/hefesto-desplegar, para que la revisión vea solo lo que #85 lleva

Base de la revisión: `f14f80544923f2b4f36d842d0e005dbeca7acf5d` (la punta de `feature/hefesto-desplegar` que entró en el
merge `6eff16d`, con #80). HEAD: `6eff16d` (sin commits nuevos en r4). PR Hefesto-spa/infra-contabo#85 contra
`feature/hefesto-desplegar`. Zona sensible (infra-contabo).

## Diagnóstico

- r3 construyó las Tareas 1–5 (`6c8e56b`, `d916201`, `0c126d5`, `1d660d3`, `5e976e1`), que aprobaron Gemini
  (revision-1) y Codex (revision-2).
- La revisión 3 de Codex dio CAMBIOS fuera de alcance: su base era anterior a los merges de la rama base (`2c0c033`,
  `6eff16d`), y el diff arrastraba contenido ya fusionado de otros PR (#79, #80).
- Desde entonces se trajo la base con merge (`6eff16d`, sin conflictos): behind=0 respecto de
  `origin/feature/hefesto-desplegar` = `f14f805`.
- r4 no cambia nada: rehace la evidencia sobre `6eff16d` con base `f14f805`. El diff `f14f805..6eff16d` es exactamente lo
  que #85 lleva a su base: los cinco commits del carril (`git log --no-merges f14f805..HEAD`), 31 archivos.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. r4 no cambia código: es evidencia sobre lo ya commiteado.

## Tarea 1: evidencia en verde sobre `6eff16d`

Sin cambios ni commit. Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r4-t1 -- env PATH=/usr/bin:$PATH bats tests/extract-ir-plantilla.bats tests/isla-red-interna-abc.bats tests/isla-red-interna-def.bats tests/islas-red-interna-infra.bats tests/islas-red-interna-validar.bats'` → 0 (el test de paridad se salta en local sin `CI=true`; lo exige el final remoto).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'` → 0.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse 6eff16d)" && test "$(git log --no-merges --format=%h f14f805..HEAD | tr "\n" " ")" = "5e976e1 1d660d3 0c126d5 d916201 6c8e56b "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Sin bloque guion, sobre `6eff16d` ya empujado:

- `bash $S/verificar.sh rescate-extract-ir-red-interna-r4 final 'P=85 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh rescate-extract-ir-red-interna-r4 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/rescate-extract-ir-red-interna --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "(^|[[:space:]])ok [0-9]+ paridad \(solo CI\)" <<<"$L" && ! grep -qE "ok [0-9]+ paridad \(solo CI\).*# skip" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-extract-ir-red rescate-extract-ir-red-interna-r4`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse 6eff16d)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura rescate-extract-ir-red-interna-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r4-t1 -- env PATH=/usr/bin:$PATH bats tests/extract-ir-plantilla.bats tests/isla-red-interna-abc.bats tests/isla-red-interna-def.bats tests/islas-red-interna-infra.bats tests/islas-red-interna-validar.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH sh -c "yamllint -s . && ansible-lint && make shellcheck && shellcheck -x roles/islas/files/isla-desplegar && shellcheck tests/red-interna.bash"'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse 6eff16d)" && test "$(git log --no-merges --format=%h f14f805..HEAD | tr "\n" " ")" = "5e976e1 1d660d3 0c126d5 d916201 6c8e56b "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r4 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Docker permitido

El mismo de r3: `docker compose version` y `docker compose config --format json` solo dentro del test «paridad (solo
CI)» de `tests/isla-red-interna-abc.bats` y solo con `CI=true` (en el job bats de GitHub Actions). En local ese test
hace `skip` antes de buscar Docker; ni el guion ni el constructor ejecutan `docker`.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/rescate-extract-ir-red-interna-r4/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de rescate-extract-ir-red-interna-r4 (2026-12-04 07:11, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan de r4.
>
> - **Referencias.** En el worktree, HEAD (`feature/rescate-extract-ir-red-interna`) apunta a `6eff16dedc7c…` y `origin/feature/hefesto-desplegar` apunta a `f14f80544923…`, como dice el plan. El orden que exige el log (`5e976e1 … 6c8e56b`) es el de `git log` de esos cinco commits, del más nuevo al más antiguo. No pude ejecutar git porque el hook lo bloquea, así que no confirmé que esos cinco sean los únicos commits sin merge en el rango. Eso lo comprueba el propio bloque final.
> - **Comandos de `verificar.sh`.** Los del guion coinciden literalmente con los del cuerpo: la línea 56 con la 25, la 58 con la 26, y la 63, 66 y 69 con la 30, 31 y 32. El chequeo `tail -n 1 … | grep -qF 'exit=0'` sirve, porque `verificar.sh` termina siempre con `### VERIFICAR fin … exit=<rc>` (verificar.sh:179).
> - **Archivos y herramientas.** Existen las cinco `.bats` citadas, `tests/red-interna.bash` y `roles/islas/files/isla-desplegar`. Los objetivos `make hooks` (Makefile:61) y `make shellcheck` (Makefile:96) también existen. `sesion estado` siempre sale con 0, así que la tarea 0 no se corta por un marcador ajeno.
> - **Docker.** El plan tiene su sección `## Docker permitido`. Sin `CI=true`, `guarda_paridad` (red-interna.bash:42) hace `skip` antes de llamar a `docker`, así que en local nada toca Docker. Con `CI=true` falla si falta Docker, en vez de saltarse el test, y el final remoto lo exige (línea 39).
> - **Árbol, rojos y verdes.** No hay bloques de código ni commits, así que ninguna restauración puede dejar el árbol sucio. El único archivo que escribe el ejecutor es `construccion-b.log`, dentro de `.superpowers/`, que queda excluido de la comprobación de `git status`. Al no haber cambio, no aplican rojos ni verdes que pasarían sin él.
> - **Secretos y servidores.** No hay fugas de secretos. El guion no contacta servidores reales: lo remoto (`gh`) está solo en el «Final remoto» del arquitecto, sin bloque guion.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base f14f805: la revisión ve solo los cinco commits que #85 lleva a su base.

## Fuera de alcance

- Cualquier cambio de código, tests, workflow o docs: r4 no commitea. HEAD debe seguir en `6eff16d`.
- Declarar `red_interna` en una isla real (lo decide César).
- Push, PR y final remoto (los hace el arquitecto). `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
