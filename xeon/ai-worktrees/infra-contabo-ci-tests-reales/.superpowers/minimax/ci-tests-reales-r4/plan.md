# ci-tests-reales-r4: el test de Caddy real deja de buscar el apex, que desde #77 va por Cloudflare Pages

Base: `1c3238e` (bugfix/ci-tests-reales tras traer main con #73, #77, #78 y #86). PR #82 contra `main`. Zona sensible.
r3 construyó y verificó las Tareas 1–3 (`993da24`, `fefa78c`, `cac800b`); r4 es solo esta corrección.

## Diagnóstico

- Con `TESTS_REALES=1` (lo que activa este carril en el CI hospedado) el test «Caddy real: el Caddyfile completo de
  Contabo valida y cada servidor confía solo en Cloudflare» ya no se salta y falla en `tests/borde.bats:258`:
  `grep -q '^hefesto-studio.cl {$' "$d/Caddyfile"` (CI run 47291687959, job 144901363796, `not ok 325`).
- Causa: `aee7e76` y `e92438c` (#77, ya en main) sacaron el apex y www del servicio del borde: van por Cloudflare Pages,
  y en el Caddy solo quedan en el bloque de reservados que responde 404 (para que el comodín de Coolify no los tome);
  el portal nace en `portal.hefesto-studio.cl` (`islas/portal.yml`). La aserción del test es anterior a ese cambio; en
  main el test se salta siempre (sin `TESTS_REALES`), por eso main no lo ve.
- En el Xeon no está la imagen `caddy:2.11.4-alpine` (`tests/borde.bats:11`; no se descarga), así que el test real se
  salta en local. Se agrega un test sin docker que fija la verdad nueva sobre el mismo `caddyfile_completo`, y el final
  remoto exige que el test real pase por nombre en el CI.
- Sin rojo local: se corrige un test cuya falla ya consta en el CI de arriba; el test nuevo es una guarda de regresión
  que pasa con el código actual. Corrida en seco sobre `1c3238e`: el nuevo pasa, el real se salta por la imagen, y el
  patrón de direcciones detecta `http://www.hefesto-studio.cl:80, otro.cl {` y no confunde `*.hefesto-studio.cl {`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es corregir una aserción y agregar un test de shell.

## Tarea 1: `tests/borde.bats` busca el portal y no el apex

- En el test «Caddy real: el Caddyfile completo…» (`tests/borde.bats:253-258`), `grep -q '^hefesto-studio.cl {$'`
  pasa a `grep -q '^portal.hefesto-studio.cl {$'`.
- Antes de ese test, uno nuevo sin docker: «Caddyfile completo: el apex y www solo están reservados (404) y el portal
  tiene su bloque». Arma `caddyfile_completo` y exige: `^portal.hefesto-studio.cl {$`; exactamente UNA línea de
  direcciones que nombre el apex o www (solo o en lista con comas, con esquema o puerto; patrón
  `^([^#[:space:]][^{]*[ ,/])?(www\.)?hefesto-studio\.cl(:[0-9]+)?(,[^{]*)? \{$`, crítica Claude 1), que es la de
  reservados (lleva `coolify.hefesto-studio.cl`), responde `respond 404` y no tiene `reverse_proxy` en sus 3 líneas.
- Lo aplica el bloque python del guion (reemplazos exactos con `assert count == 1`).

Verificación:
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 1 '~/bin/carga-segura ci-tests-reales-r4-t1 -- env PATH=/usr/bin:$PATH bats tests/borde.bats'` → 0 (el test real se salta en local por la imagen; el nuevo pasa).

Commit: `git -c core.fsmonitor=false commit --only -m "tests(borde): el Caddy real busca portal.hefesto-studio.cl, porque el apex y www van por Cloudflare Pages desde #77" -- tests/borde.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count 1c3238e..HEAD)" = 1 && test "$(git diff --name-only 1c3238e..HEAD)" = tests/borde.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Tras empujar a `bugfix/ci-tests-reales` (PR #82), sin bloque guion. El último exige además, por nombre, que el test de
Caddy real pase en el CI:

- `bash $S/verificar.sh ci-tests-reales-r4 final 'P=82 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh ci-tests-reales-r4 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && test "$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.steps[]|select(.name=="Preparar imágenes y user namespaces para los tests reales")|.conclusion'"'"')" = success'`
- `bash $S/verificar.sh ci-tests-reales-r4 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "TESTS_REALES: 1$" <<<"$L" && ! grep -qE "# skip sin (docker|docker compose|la imagen|unshare)" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && ! grep -qE "not ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && ! grep -qE "not ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ Caddy real: el Caddyfile completo de Contabo valida" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L" && ! grep -q "TESTS_REALES=1: este test no se salta" <<<"$L" && ! grep -qE "# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)" <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r4`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse 1c3238e)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, revisar git diff tests/borde.bats antes de --desde
python3 - tests/borde.bats <<'PY'
import sys
p = sys.argv[1]; s = open(p, encoding="utf-8").read()
viejo = "  caddyfile_completo \"$d\"\n  grep -q '^hefesto-studio.cl {$' \"$d/Caddyfile\"\n"
nuevo = "  caddyfile_completo \"$d\"\n  grep -q '^portal.hefesto-studio.cl {$' \"$d/Caddyfile\"\n"
assert s.count(viejo) == 1, s.count(viejo)
s = s.replace(viejo, nuevo)
ancla = "@test \"Caddy real: el Caddyfile completo de Contabo valida y cada servidor confía solo en Cloudflare\" {\n"
assert s.count(ancla) == 1, s.count(ancla)
test = ("# El apex y www van por Cloudflare Pages (aee7e76 y e92438c, #77): en el Caddy del borde solo aparecen en el bloque de\n"
        "# reservados, que responde 404; el portal vive en portal.hefesto-studio.cl. Sin docker: el Caddy real de abajo\n"
        "# repite la comprobación del portal y valida el archivo entero.\n"
        "@test \"Caddyfile completo: el apex y www solo están reservados (404) y el portal tiene su bloque\" {\n"
        "  d=\"$BATS_TEST_TMPDIR/c\"\n"
        "  mkdir -p \"$d\"\n"
        "  caddyfile_completo \"$d\"\n"
        "  grep -q '^portal.hefesto-studio.cl {$' \"$d/Caddyfile\"\n"
        "  apex='^([^#[:space:]][^{]*[ ,/])?(www\\.)?hefesto-studio\\.cl(:[0-9]+)?(,[^{]*)? \\{$'\n"
        "  [ \"$(grep -cE \"$apex\" \"$d/Caddyfile\")\" -eq 1 ]\n"
        "  grep -E \"$apex\" \"$d/Caddyfile\" | grep -q 'coolify.hefesto-studio.cl'\n"
        "  grep -A3 -E \"$apex\" \"$d/Caddyfile\" | grep -qx $'\\trespond 404'\n"
        "  [ -z \"$(grep -A3 -E \"$apex\" \"$d/Caddyfile\" | grep 'reverse_proxy')\" ]\n"
        "}\n\n")
s = s.replace(ancla, test + ancla)
open(p, "w", encoding="utf-8").write(s)
PY
~/bin/carga-segura ci-tests-reales-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 1 '~/bin/carga-segura ci-tests-reales-r4-t1 -- env PATH=/usr/bin:$PATH bats tests/borde.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
git -c core.fsmonitor=false commit --only -m "tests(borde): el Caddy real busca portal.hefesto-studio.cl, porque el apex y www van por Cloudflare Pages desde #77" -- tests/borde.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count 1c3238e..HEAD)" = 1 && test "$(git diff --name-only 1c3238e..HEAD)" = tests/borde.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r4-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r4 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/ci-tests-reales-r4/critica-claude-2.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 2 de ci-tests-reales-r4 (2026-12-04 05:58, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> Revisé el plan contra el código real y no encontré defectos que bloqueen.
>
> - **Bloque python:** el texto que reemplaza aparece una sola vez, en `tests/borde.bats:257-258`, igual que el ancla de `:253`. Primero cambia la aserción vieja y después inserta el test nuevo, así que el `assert count == 1` no choca con el texto que el propio script agrega. Los escapes dan en bash el patrón esperado, con `\{` literal y `$'\trespond 404'` con tabulador.
> - **Patrón del apex:** con `group_vars/contabo/vars.yml:300-306` y `islas-sitios.caddy.j2:85`, la única línea que calza es la de reservados (`coolify…, hefesto-studio.cl, www.hefesto-studio.cl {`). No calzan `supabase.…`, `*.hefesto-studio.cl` ni `http://supabase.…`. Las tres líneas siguientes son `tls internal`, `respond 404` y `}`, sin `reverse_proxy`. `isla.caddy.j2:4` genera `portal.hefesto-studio.cl {` en la columna 0.
> - **Guion contra cuerpo:** los comandos de `verificar.sh` del guion (líneas 99, 105, 108 y 111) son idénticos a los del cuerpo (38 y 44-46). `$SLUG` lo exporta `construir-b.py`. La línea `exit=` coincide con el formato de `verificar.sh:179`. `make hooks` existe (`Makefile:60`).
> - **Árbol y verificación final:** el commit usa `--only -- tests/borde.bats`. El final exige un solo commit desde `1c3238e`, un solo archivo cambiado y el árbol limpio, sin contar `.superpowers`.
> - **Docker, red y secretos:** el guion no usa docker. `con_caddy` se salta el test cuando no está la imagen y no la descarga. No hay secretos ni contacto con servidores. `gh` solo aparece en el final remoto, que corre el arquitecto.
> - **Verde que pasaría sin el cambio:** pasa igual sin la corrección, porque el test real se salta en local por la imagen y el nuevo es una guarda que ya pasa. El plan lo declara y lo cubre: el final remoto exige que el test «Caddy real: el Caddyfile completo…» pase por nombre en el CI con `TESTS_REALES=1`, y que ningún test esté en `not ok`. No cuenta como defecto.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Crítica 1 aceptada y corregida: el patrón de direcciones detecta el apex o www en listas, con esquema o puerto. Al aplicarlo se vio que el apex y www SÍ están en el Caddy, en el bloque de reservados (404); el test quedó en esa verdad (una sola línea, la de reservados, con respond 404 y sin reverse_proxy). Crítica 2: APROBADO. Corrida en seco: el nuevo pasa, el real se salta por la imagen.

## Fuera de alcance

- Roles, plantillas de Caddy, `islas/*.yml`, `group_vars` y el workflow de CI. Otros tests.
- Push y final remoto (los hace el arquitecto). Docker no. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
