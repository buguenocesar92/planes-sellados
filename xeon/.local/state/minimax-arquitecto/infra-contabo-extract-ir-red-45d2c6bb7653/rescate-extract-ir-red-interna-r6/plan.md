# rescate-extract-ir-red-interna-r6: test de regresión para la raíz como ancestro del token (bind o device sobre /, o enlace hacia /)

Base de la revisión: `34b4040e5a94d1b3aaa9fee26adb8c31bd22317e` (la punta de `feature/hefesto-desplegar` que entró en el
merge `fbcc9f0`, con #84). HEAD esperado al empezar: `fbcc9f0`. PR Hefesto-spa/infra-contabo#85 contra
`feature/hefesto-desplegar`. Zona sensible (infra-contabo). La revisión ve el carril completo más este commit.

## Diagnóstico

- La revisión independiente de Codex sobre r5 (`.superpowers/minimax/rescate-extract-ir-red-interna-r5/codex-independiente-1.md`)
  marcó como P1 `roles/islas/files/isla-desplegar:328-330`: tras `realpath -m`, `r=${r%/}` deja `/` vacío, y según
  Codex un tercero que monte `/` (o un enlace hacia `/`) no se detectaría como ancestro del token.
- No es un defecto del código: con `r` vacío, la segunda condición `[[ $t == "$r"/* ]]` queda en `[[ $t == /* ]]`, que
  es verdadera para todo `t` absoluto (y `t` siempre lo es: sale de `realpath -m`). Comprobado en shell: `/`, `/srv`,
  `/srv/secretos` → detecta; `/otra` → pasa.
- Lo que sí falta es la prueba: los tests de enlaces (`tests/isla-red-interna-def.bats:177-197`) solo cubren enlaces
  hacia la carpeta de secretos o hacia el consumidor. r6 agrega un test de regresión con los tres caminos hacia la raíz:
  bind con `source: "/"`, bind sobre un enlace hacia `/`, y `driver_opts.device: "/"`.
- Sin rojo con el código actual (el test pasa: el código ya está bien). Prueba en seco (4-dic, worktree desechable
  `_prueba-xir-r6` desde `fbcc9f0`, ya borrado): el test pasa; con la mutación `r=${r%/}; [[ -n $r ]] || continue` en
  `isla-desplegar:329` falla en `afirmar_fallo token_otro_servicio`, así que la prueba sí detecta la regresión.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es un test de shell.

## Tarea 1: test de regresión de la raíz en `tests/isla-red-interna-def.bats`

- Antes del test «red_interna f: la carpeta se compara con el dueño de desplegar.json (CONF_DUENO), no con el uid de
  quien corre», uno nuevo: «red_interna f: un bind de un tercero sobre / o un enlace hacia / falla
  (token_otro_servicio): la raíz es ancestro del token». Tres casos, cada uno con `afirmar_fallo token_otro_servicio`:
  bind `source: "/"`; bind sobre `$BATS_TEST_TMPDIR/repo/x` enlazado a `/`; volumen con `driver_opts.device: "/"`.
- Lo aplica el bloque python del guion (inserción exacta con `assert count == 1`). Sin cambios de código.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r6-t1 -- env PATH=/usr/bin:$PATH bats -f "sobre / o un enlace hacia /" tests/isla-red-interna-def.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-red-interna-def.bats'` → 0 (el archivo completo).

Commit: `git -c core.fsmonitor=false commit --only -m "tests(red_interna): un bind o un device de un tercero sobre / o un enlace hacia / falla con token_otro_servicio; fija que la raíz cuenta como ancestro del token" -- tests/isla-red-interna-def.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count fbcc9f0..HEAD)" = 1 && test "$(git diff --name-only fbcc9f0..HEAD)" = tests/isla-red-interna-def.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 final 'universal-pattern-detector --with-semgrep .'`

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: aquí analiza 0 archivos (limitación de la herramienta, como en
#80, #83 y #84). La evidencia sustituta es la suite bats completa del job «Tests (bats)» y el job Lint.

### Final remoto (solo el arquitecto)

Tras empujar a `feature/rescate-extract-ir-red-interna` (PR #85), sin bloque guion. El segundo exige además el test de
paridad en `ok` sin skip y el test nuevo en `ok` en el log del CI:

- `bash $S/verificar.sh rescate-extract-ir-red-interna-r6 final 'P=85 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh rescate-extract-ir-red-interna-r6 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/rescate-extract-ir-red-interna --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "(^|[[:space:]])ok [0-9]+ paridad \(solo CI\)" <<<"$L" && ! grep -qE "ok [0-9]+ paridad \(solo CI\).*# skip" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ red_interna f: un bind de un tercero sobre / o un enlace hacia /" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-extract-ir-red rescate-extract-ir-red-interna-r6`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse fbcc9f0)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, revisar git diff tests/isla-red-interna-def.bats antes de --desde
python3 - tests/isla-red-interna-def.bats <<'PY'
import sys
p = sys.argv[1]
s = open(p, encoding="utf-8").read()
ancla = '@test "red_interna f: la carpeta se compara con el dueño de desplegar.json (CONF_DUENO), no con el uid de quien corre" {\n'
assert s.count(ancla) == 1, s.count(ancla)
nuevo = (
    '@test "red_interna f: un bind de un tercero sobre / o un enlace hacia / falla (token_otro_servicio): la raíz es ancestro del token" {\n'
    '  # realpath de / es "/" y r=${r%/} lo deja vacío: el patrón "$r"/* queda en /* y la raíz sigue contando como ancestro.\n'
    '  config_de extract-ir-ok \'.services.otro = {image: "x", volumes: [{type: "bind", source: "/", target: "/m", read_only: true}]}\'\n'
    '  run "$D" v2\n'
    '  afirmar_fallo token_otro_servicio\n'
    '  preparar_red\n'
    '  local l="$BATS_TEST_TMPDIR/repo/x"\n'
    '  ln -sfn -- / "$l"\n'
    '  config_de extract-ir-ok \'.services.otro = {image: "x", volumes: [{type: "bind", source: ($S | sub("/secretos/calify$"; "/repo/x")), target: "/m", read_only: true}]}\'\n'
    '  run "$D" v2\n'
    '  afirmar_fallo token_otro_servicio\n'
    '  preparar_red\n'
    '  config_de extract-ir-ok \'.volumes = ((.volumes // {}) + {v: {driver: "local", driver_opts: {type: "none", o: "bind", device: "/"}}})\n'
    '    | .services.otro = {image: "x", volumes: [{type: "volume", source: "v", target: "/m"}]}\'\n'
    '  run "$D" v2\n'
    '  afirmar_fallo token_otro_servicio\n'
    '}\n\n'
)
s = s.replace(ancla, nuevo + ancla)
open(p, "w", encoding="utf-8").write(s)
PY
~/bin/carga-segura rescate-extract-ir-red-interna-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r6-t1 -- env PATH=/usr/bin:$PATH bats -f "sobre / o un enlace hacia /" tests/isla-red-interna-def.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-red-interna-def.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
git -c core.fsmonitor=false commit --only -m "tests(red_interna): un bind o un device de un tercero sobre / o un enlace hacia / falla con token_otro_servicio; fija que la raíz cuenta como ancestro del token" -- tests/isla-red-interna-def.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count fbcc9f0..HEAD)" = 1 && test "$(git diff --name-only fbcc9f0..HEAD)" = tests/isla-red-interna-def.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r6 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Docker permitido

El mismo de r3: `docker compose version` y `docker compose config --format json` solo dentro del test «paridad (solo
CI)» de `tests/isla-red-interna-abc.bats` y solo con `CI=true`. En local ningún bloque ejecuta `docker`; el test nuevo usa
el stub del archivo.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/rescate-extract-ir-red-interna-r6/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de rescate-extract-ir-red-interna-r6 (2026-12-04 11:03, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> Reviso el plan r6 contra el repo y contra `construir-b.py`. No encontré defectos que bloqueen la ejecución.
>
> **Lo que comprobé:**
> - **Ancla.** Existe una sola vez, en `tests/isla-red-interna-def.bats:199`, así que el `assert count == 1` se cumple. El texto que inserta el python queda en bash válido. El tercer caso sigue el mismo formato de jq en dos líneas que ya usan las líneas 186-187.
> - **Ayudantes.**
>   - `config_de` pasa `--arg S "$SECRETOS"` (`tests/red-interna.bash:114`).
>   - `SECRETOS=$BATS_TEST_TMPDIR/secretos/calify`, así que `sub("/secretos/calify$"; "/repo/x")` resuelve a `$BATS_TEST_TMPDIR/repo/x`, igual que en el test existente de la línea 181.
>   - `preparar_red` crea `ISLA_PROYECTO_DIR=$BATS_TEST_TMPDIR/repo` y no lo borra. `ln -sfn` crea o reemplaza el enlace sin error.
> - **El enlace a `/`** solo lo lee `realpath -m` (`isla-desplegar:328`). Ni el `chmod -R` (solo toca `secretos`) ni el `rm -rf` de limpieza de bats siguen el enlace, así que no hay riesgo para el host.
> - **Filtro de bats.** `bats -f "sobre / o un enlace hacia /"` solo coincide con el test nuevo. El test de la línea 127 dice «hasta /», no «sobre /». El conteo de 89 variaciones (línea 124) no cambia.
> - **Comandos.**
>   - Los de `verificar.sh` del guion (líneas 101, 103, 109, 112 y 115) son idénticos a los del cuerpo del plan (líneas 35-36 y 42-44).
>   - `tail … | grep exit=0` calza con el formato real de `verificar.sh:179`.
>   - `$SLUG` lo exporta `construir-b.py:78`.
>   - `make hooks` solo corre `git config` (`Makefile:61-62`) y no ensucia el árbol.
> - **Seguridad y alcance.**
>   - El guion local no ejecuta docker ni contacta servidores.
>   - `carga-segura` no queda anidado.
>   - El final remoto está fuera del guion.
>   - No hay secretos en el plan.
>   - La sección `## Docker permitido` existe y cubre solo el test de paridad en CI.
> - **Árbol limpio.** El commit con `--only` sobre un único archivo, seguido de la comprobación final de `git status`, `rev-list` y `diff --name-only`, cuadra.
>
> **Observación (no bloquea):** el diagnóstico (líneas 15-17) da a entender que falta cubrir el bind sobre `/`. Ese caso ya lo cubren `tests/isla-red-interna-def.bats:78` (`source: "/"`) y el bucle hasta `/` del test de la línea 127. Por eso el primer caso del test nuevo repite cobertura, y la mutación de la línea 19 también la habrían detectado los tests existentes. Los casos realmente nuevos son el enlace hacia `/` y `driver_opts.device: "/"`. Conviene corregir esa frase del diagnóstico, pero no impide la ejecución.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 34b4040e5a94d1b3aaa9fee26adb8c31bd22317e (punta de la rama base en el último merge): la revisión ve el carril completo.

## Fuera de alcance

- `roles/islas/files/isla-desplegar` y cualquier otro código: el comportamiento ya es el correcto; r6 solo agrega el test.
- Declarar `red_interna` en una isla real (lo decide César).
- Push y final remoto (los hace el arquitecto). `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
