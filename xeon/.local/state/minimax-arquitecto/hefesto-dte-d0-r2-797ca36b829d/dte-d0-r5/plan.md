# Plan dte-d0-r5: formato Pint del spike D0

- **Repo y rama:** `hefesto-scaffold`, rama local `spike/dte-d0-r2` (worktree `~/ai-worktrees/hefesto-dte-d0-r2`), base `8eb0f18b`. Se publica como `refs/heads/spike/dte-d0`.
- **Origen:**
  - `dte-d0-r4` quedó APROBADO por Opus con el commit único `c1aba1a3`, ya empujado.
  - El CI del PR en borrador #230 («NO FUSIONAR — solo CI del spike») falló en «Pint + Pest». `./vendor/bin/pint --test` marcó los cinco archivos de `tools/dte-spike/` (`blank_line_after_opening_tag`, `concat_space`, `braces_position`, `single_quote`, `new_with_parentheses`…).
  - Como el job corta en Pint, PHPStan no llegó a correr. dev-8e exige el CI en verde sobre el mismo SHA que apruebe César.
- **Roles:** zona sensible (credenciales DTE). Construye Codex y revisa Opus (decisión de César del 4-dic: lo sensible lo construye Codex y lo revisa Opus).
- **Crítica:** se sella con `ARQ_CRITICA_PLAN=0`. Es un cambio solo de formato.
- **Pint en el Xeon:** este worktree no tiene `vendor/`, y está prohibido instalarlo (sin carga). Se usa el binario de otro worktree del mismo repo: `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint`, con preset laravel porque no hay `pint.json`. El arquitecto comprobó que `--test` reporta los mismos cinco archivos que el CI.

## Diagnóstico

- **Fallo:** run CI del PR #230 sobre `c1aba1a3`, job «Pint + Pest», paso «Verificar formato (Pint)». Resultado: `FAIL … 736 files, 5 style issues`, en `tools/dte-spike/Redactor.php`, `spike.php`, `tests/folio_test.php`, `tests/redactor_test.php` y `tests/spike_test.php`.
- **Causa:** el repo no tiene `pint.json`, así que Pint aplica el preset laravel también a `tools/`.
- **Nota del arquitecto (4-dic):**
  - El primer `sellar` de este plan falló porque faltaba esta sección.
  - Mi script no comprobó ese fallo, y Codex construyó `017c59a9` sobre este mismo texto sin sellar.
  - Esta sección se agregó **después** de la construcción, solo para pasar la compuerta de forma del sellado. Las tareas, los comandos y el alcance no cambiaron.

## Variables del hook

- **Autorizado solo en el commit de la Tarea 1:** `PHPSTAN_HOOK_OMITIR=1`, por el mismo motivo que en r3 y r4: no hay `vendor/` ni contenedor, y PHPStan nivel 8 lo corre el CI del PR #230.
- **Prohibido:** `PHPSTAN_HOOK_OMITIR` en cualquier otro comando, cualquier otra variable `*_OMITIR`, `SKIP_*`, `STRIX_GUARD_*`, `HUMAN_OVERRIDE`, `--no-verify` y `-c core.hooksPath=…`.
- La salida completa del constructor va a `.superpowers/minimax/dte-d0-r5/construccion.log`, y la revisión hace grep de ese log.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Fuera de alcance

- Cualquier cambio que no sea de formato: lógica, valores, regex o aserciones de los tests.
  - Si Pint cambia algo que rompe un test (por ejemplo, un chequeo estático de `spike_test.php` sobre el texto de `spike.php`), escribe `bloqueo.md` con el test y la regla de Pint, y PARA. No ajustes el test a mano.
- El workflow `.github/workflows/dte-spike-d0.yml`, Docker, `composer install` y el push.

## Patrones de diseño (Refactoring Guru)

**No.** Es solo formato.

## Tarea 1: aplicar Pint a tools/dte-spike

1. `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint tools/dte-spike` (sin `--test`), desde la raíz de este worktree.
2. Revisa el diff: debe ser solo formato. Si hay otro cambio, aplica la regla de «Fuera de alcance».
3. Commit: `git add -- tools/dte-spike` y `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m "Formato Pint del spike DTE D0 (preset laravel), sin cambios de lógica" -- tools/dte-spike`. Sin atribución a IA.

**Verificación:**
- Rojo, antes del paso 1: `bash $S/verificar.sh dte-d0-r5 1 --rojo '/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
- Verde, después del commit:
  - `bash $S/verificar.sh dte-d0-r5 1 '/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
  - `bash $S/verificar.sh dte-d0-r5 1 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && php -l tools/dte-spike/spike.php && php -l tools/dte-spike/Redactor.php'`
  - `bash $S/verificar.sh dte-d0-r5 1 'test "$(git rev-list --count c1aba1a375252234226a321f55d2cccd4a4bb489..HEAD)" = 1 && git diff --quiet c1aba1a375252234226a321f55d2cccd4a4bb489 HEAD -- .github && test -z "$(git diff --name-only c1aba1a375252234226a321f55d2cccd4a4bb489 HEAD | grep -v "^tools/dte-spike/")" && git diff -w --ignore-blank-lines --stat c1aba1a375252234226a321f55d2cccd4a4bb489 HEAD'`. Un solo commit nuevo, solo en `tools/dte-spike/`; el `--stat` sin espacios queda como evidencia para la revisión.

## Verificación final

- `bash $S/verificar.sh dte-d0-r5 final 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php && tools/security/check-workflow-policy.sh && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike'`
- `bash $S/verificar.sh dte-d0-r5 final 'gitleaks git --no-banner --redact --log-opts="HEAD --not --remotes=origin" . && gitleaks dir --no-banner --redact tools/dte-spike'`
- `bash $S/verificar.sh dte-d0-r5 final '{ git diff --name-only --no-renames 8eb0f18b..HEAD; git status --porcelain --untracked-files=all --no-renames | cut -c4-; } | sort -u | grep -v -E "^(tools/dte-spike/|\.github/workflows/dte-spike-d0\.yml$|\.superpowers/)" | wc -l | grep -qx 0'`
- `bash $S/verificar.sh dte-d0-r5 final 'red-team-fuzzer . --base 8eb0f18b; universal-pattern-detector --with-semgrep . --base 8eb0f18b'`

PLAN_LISTO
