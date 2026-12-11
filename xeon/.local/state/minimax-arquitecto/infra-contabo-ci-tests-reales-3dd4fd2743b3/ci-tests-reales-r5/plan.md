# ci-tests-reales-r5: solo evidencia, con base en main, para que la revisión vea todo lo que #82 lleva a main

Base: `0f91deb` (main con #86, la punta de main que entró en el merge `1c3238e`). HEAD: `2d81347` (sin commits nuevos en
r5). PR #82 contra `main`. Zona sensible (infra-contabo).

## Diagnóstico

- Ninguna revisión de otra casa aprobó todavía el carril completo: r3 (`993da24`, `fefa78c`, `cac800b`) recibió CAMBIOS
  de Gemini dos veces, por evidencia del final remoto, y r4 (`2d81347`) tiene base `1c3238e`, así que su revisión solo
  vería el último commit.
- r5 no cambia nada: rehace la evidencia sobre `2d81347` con base `0f91deb`. El diff `0f91deb..2d81347` es
  exactamente lo que el PR lleva a main: 11 archivos, los cuatro commits del carril
  (`git log --no-merges 0f91deb..HEAD`). Los merges de main (`d1b8469`, `1c3238e`) no tuvieron conflictos.
- Qué hace el carril, para la revisión:
  - `993da24`: las guardas de docker, compose, imagen y unshare de los tests fallan (en vez de saltarse) cuando
    `TESTS_REALES=1`; `tests/ayudante.bash` trae `saltar_o_fallar`.
  - `fefa78c`: el job «Tests (bats)» de `.github/workflows/ci.yml`, en runners hospedados, descarga Caddy y
    cloudflared por digest, habilita user namespaces y exporta `TESTS_REALES=1`; `tests/ci-tests-reales.bats` lo fija.
  - `cac800b`: `tests/islas.bats` carga las reglas en `unshare -rn` solo con el uid mapeado, y el sed de rangos y el
    eco de la salida quedan corregidos.
  - `2d81347` (r4): el test de Caddy real busca `portal.hefesto-studio.cl`: el apex y www van por Cloudflare Pages desde
    #77 y en el Caddy solo están en el bloque de reservados (404); un test sin docker lo fija.
- El final remoto de r4 ya pasó sobre `2d81347` (con el test de Caddy real en `ok` en el CI); r5 lo repite con su slug.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. r5 no cambia código: es evidencia sobre lo ya commiteado.

## Tarea 1: evidencia en verde sobre `2d81347`

Sin cambios ni commit. Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 1 '~/bin/carga-segura ci-tests-reales-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/ci-tests-reales.bats tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats'` → 0 (en local, los tests reales se saltan sin `TESTS_REALES`; los corre el CI).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 1 '~/bin/carga-segura ci-tests-reales-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .github/workflows/ci.yml'` → 0. (shellcheck lo cubre el job Lint del PR, exigido en el final remoto.)

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse 2d81347)" && test "$(git log --no-merges --format=%h 0f91deb..HEAD | tr "\n" " ")" = "2d81347 cac800b fefa78c 993da24 "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Sin bloque guion, sobre `2d81347` ya empujado:

- `bash $S/verificar.sh ci-tests-reales-r5 final 'P=82 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh ci-tests-reales-r5 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && test "$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.steps[]|select(.name=="Preparar imágenes y user namespaces para los tests reales")|.conclusion'"'"')" = success'`
- `bash $S/verificar.sh ci-tests-reales-r5 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "TESTS_REALES: 1$" <<<"$L" && ! grep -qE "# skip sin (docker|docker compose|la imagen|unshare)" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && ! grep -qE "not ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && ! grep -qE "not ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ Caddy real: el Caddyfile completo de Contabo valida" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L" && ! grep -q "TESTS_REALES=1: este test no se salta" <<<"$L" && ! grep -qE "# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)" <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r5`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse 2d81347)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura ci-tests-reales-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 1 '~/bin/carga-segura ci-tests-reales-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/ci-tests-reales.bats tests/borde.bats tests/hefesto-gw-compose.bats tests/islas-admin-vpn.bats tests/islas-cloudflared.bats tests/islas-ip-cliente.bats tests/islas.bats tests/portal-tunel-compose.bats tests/vpn-acceso-caddy.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 1 '~/bin/carga-segura ci-tests-reales-r5-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .github/workflows/ci.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse 2d81347)" && test "$(git log --no-merges --format=%h 0f91deb..HEAD | tr "\n" " ")" = "2d81347 cac800b fefa78c 993da24 "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r5 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Docker permitido

Solo lo que ya hacen los tests de la Tarea 1 cuando docker está instalado: `docker compose config`,
`docker image inspect` y `docker run --rm --network none` sobre imágenes ya presentes. Sin `pull`, `build`, `push` ni
contenedores persistentes.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/ci-tests-reales-r5/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de ci-tests-reales-r5 (2026-12-04 06:33, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan. Lo revisé solo con Read y Grep: el hook bloqueó Bash, así que no corrí git ni bats.
>
> - **Tarea 0:** `sesion estado` siempre sale con código 0 (`scripts/sesion:112-114`). `make hooks` solo hace `git config core.hooksPath .githooks` (`Makefile:60-61`), así que no ensucia el árbol.
> - **Coherencia con el cuerpo del plan:** los comandos de `verificar.sh` del guion son idénticos, byte a byte, a los del cuerpo. En la tarea 1 coinciden las líneas 64 y 66 con las 32 y 33. En la final coinciden las líneas 71, 74 y 77 con las 37, 38 y 39.
> - **Lectura del resultado:** `verificar.sh` termina con el código real del comando (línea 186) y su última línea anexada es `### VERIFICAR fin … exit=<rc>` (línea 179). Por eso el `tail -n 1 … | grep -qF 'exit=0'` funciona, y `$SLUG` lo exporta `construir-b.py` (línea 78).
> - **Archivos y nombres citados:** existen los 9 archivos de bats que el plan nombra. Los cinco tests que exige el final remoto existen con esos nombres: `islas.bats:891`, `islas.bats:1101`, `islas.bats:1243`, `islas-cloudflared.bats:156` y `borde.bats:268`. También existen el paso «Preparar imágenes y user namespaces…» (`ci.yml:139`), `TESTS_REALES` (`ci.yml:157`) y los tres nombres de job.
> - **Saltos esperados en local:** que en local los tests reales se salten sin `TESTS_REALES` es lo que el plan declara, y r4 ya lo dejó registrado (`ci-tests-reales-r4/verificacion.txt:22-24`).
> - **Docker, secretos y servidores:** hay sección `## Docker permitido` y no hay bloques `codigo`. El guion no contiene `gh`, `ssh` ni red; el final remoto queda fuera del guion, como debe. No hay secretos.
> - **Árbol limpio:** el chequeo del árbol limpio excluye `.superpowers`, donde quedan el log y la evidencia, así que no da falso rojo.
>
> Queda un riesgo menor sin verificar: el `%h` del chequeo final asume hashes abreviados de 7 caracteres. Coinciden con los que cita el plan, pero no pude confirmarlo sin ejecutar git.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 0f91deb: la revisión ve los cuatro commits del carril, que ninguna otra casa aprobó todavía.

## Fuera de alcance

- Cualquier cambio de código, tests, workflow o docs: r5 no commitea. HEAD debe seguir en `2d81347`.
- Push, PR y final remoto (los hace el arquitecto). Docker solo lo de `## Docker permitido`. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
