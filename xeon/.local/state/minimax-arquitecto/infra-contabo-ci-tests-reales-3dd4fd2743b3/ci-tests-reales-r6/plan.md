# ci-tests-reales-r6: solo evidencia, con base en main, para que la revisión vea todo lo que #82 lleva a main

Base: `6227e67` (main con #83, la punta de main que entró en el merge `c46d60b`). HEAD: `c46d60b` (sin commits nuevos en
r6). PR #82 contra `main`. Zona sensible (infra-contabo).

## Diagnóstico

- r6 (4-dic): main avanzó con #83 (`6227e67`) y se trajo con merge limpio `c46d60b`. r5 quedó sin revisión de otra casa (Codex se colgó sin cuota y se cortó por PID). r6 rehace la evidencia sobre `c46d60b` con base `6227e67`: el diff sigue siendo solo los cuatro commits del carril.

- Ninguna revisión de otra casa aprobó todavía el carril completo: r3 (`993da24`, `fefa78c`, `cac800b`) recibió CAMBIOS
  de Gemini dos veces, por evidencia del final remoto, y r4 (`2d81347`) tiene base `1c3238e`, así que su revisión solo
  vería el último commit.
- r6 no cambia nada: rehace la evidencia sobre `c46d60b` con base `6227e67`. El diff `6227e67..c46d60b` es
  exactamente lo que el PR lleva a main: 11 archivos, los cuatro commits del carril
  (`git log --no-merges 6227e67..HEAD`). Los merges de main (`d1b8469`, `1c3238e`, `c46d60b`) no tuvieron conflictos.
- Qué hace el carril, para la revisión:
  - `993da24`: las guardas de docker, compose, imagen y unshare de los tests fallan (en vez de saltarse) cuando
    `TESTS_REALES=1`; `tests/ayudante.bash` trae `saltar_o_fallar`.
  - `fefa78c`: el job «Tests (bats)» de `.github/workflows/ci.yml`, en runners hospedados, descarga Caddy y
    cloudflared por digest, habilita user namespaces y exporta `TESTS_REALES=1`; `tests/ci-tests-reales.bats` lo fija.
  - `cac800b`: `tests/islas.bats` carga las reglas en `unshare -rn` solo con el uid mapeado, y el sed de rangos y el
    eco de la salida quedan corregidos.
  - `2d81347` (r4): el test de Caddy real busca `portal.hefesto-studio.cl`: el apex y www van por Cloudflare Pages desde
    #77 y en el Caddy solo están en el bloque de reservados (404); un test sin docker lo fija.
- El final remoto de r4 ya pasó sobre `2d81347` (con el test de Caddy real en `ok` en el CI); r6 lo repite con su slug.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. r6 no cambia código: es evidencia sobre lo ya commiteado.

## Tarea 1: evidencia en verde sobre `c46d60b`

Sin cambios ni commit. Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 1 '~/bin/carga-segura ci-tests-reales-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/ci-tests-reales.bats tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats'` → 0 (en local, los tests reales se saltan sin `TESTS_REALES`; los corre el CI).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 1 '~/bin/carga-segura ci-tests-reales-r6-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .github/workflows/ci.yml'` → 0. (shellcheck lo cubre el job Lint del PR, exigido en el final remoto.)

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse c46d60b)" && test "$(git log --no-merges --format=%h 6227e67..HEAD | tr "\n" " ")" = "2d81347 cac800b fefa78c 993da24 "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Sin bloque guion, sobre `c46d60b` ya empujado:

- `bash $S/verificar.sh ci-tests-reales-r6 final 'P=82 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh ci-tests-reales-r6 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && test "$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.steps[]|select(.name=="Preparar imágenes y user namespaces para los tests reales")|.conclusion'"'"')" = success'`
- `bash $S/verificar.sh ci-tests-reales-r6 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "TESTS_REALES: 1$" <<<"$L" && ! grep -qE "# skip sin (docker|docker compose|la imagen|unshare)" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && ! grep -qE "not ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && ! grep -qE "not ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ Caddy real: el Caddyfile completo de Contabo valida" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L" && ! grep -q "TESTS_REALES=1: este test no se salta" <<<"$L" && ! grep -qE "# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)" <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r6`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse c46d60b)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura ci-tests-reales-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 1 '~/bin/carga-segura ci-tests-reales-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/ci-tests-reales.bats tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 1 '~/bin/carga-segura ci-tests-reales-r6-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .github/workflows/ci.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse c46d60b)" && test "$(git log --no-merges --format=%h 6227e67..HEAD | tr "\n" " ")" = "2d81347 cac800b fefa78c 993da24 "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r6 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Docker permitido

Solo lo que ya hacen los tests de la Tarea 1 cuando docker está instalado: `docker compose config`,
`docker image inspect` y `docker run --rm --network none` sobre imágenes ya presentes. Sin `pull`, `build`, `push` ni
contenedores persistentes.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/ci-tests-reales-r6/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de ci-tests-reales-r6 (2026-12-04 08:51, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan r6.
>
> - **HEAD y commits:** el reflog del worktree muestra HEAD en `c46d60b`, que es el merge de origin/main sobre `2d81347`. Los cuatro commits (`2d81347 cac800b fefa78c 993da24`) siguen el orden de `git log` (del más nuevo al más viejo) que espera el test de la verificación final.
> - **Tests de la Tarea 1:** los nueve `.bats` que nombra existen. `make hooks` existe (`Makefile:60`) y pone `core.hooksPath .githooks`, que es justo lo que comprueba el guion.
> - **Comandos de `verificar.sh`:** los del guion son idénticos a los del cuerpo, en la Tarea 1 y en `final`. `verificar.sh` corre cada comando con `bash -c` en la raíz del repo, así que `~` y `$HOME` se expanden bien. La última línea que escribe es `### VERIFICAR fin … exit=<rc>` (línea 179), así que el `tail -n 1 | grep -qF 'exit=0'` funciona.
> - **Árbol limpio:** no hay bloques `codigo` ni commits. Lo que se escribe queda en `.superpowers/`, que la verificación de árbol limpio deja fuera con `:!.superpowers`.
> - **`sesion estado`:** siempre sale 0, así que no corta el guion.
> - **Docker:** está declarado en `## Docker permitido` y acotado a `compose config`, `image inspect` y `run --rm --network none`.
> - **Servidores y secretos:** el guion no contacta servidores reales; `gh` solo aparece en el final remoto, que corre el arquitecto fuera del guion. No hay secretos.
>
> Un detalle que no llega a objeción: `--format=%h` depende de que el hash abreviado siga teniendo 7 caracteres. Es igual en el cuerpo y en el guion, y si el repo creciera fallaría en rojo y lo veríamos, no daría un verde falso.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 6227e672d902660ac966200a5f807badd6382c6f: la punta de la rama base que entró en el último merge; el diff es solo el carril.

## Fuera de alcance

- Cualquier cambio de código, tests, workflow o docs: r6 no commitea. HEAD debe seguir en `c46d60b`.
- Push, PR y final remoto (los hace el arquitecto). Docker solo lo de `## Docker permitido`. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
