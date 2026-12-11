# workflow-token-sha-evidencia — revisión de Claude sobre el PR #27 completo; este slug solo registra evidencia

Repo `hefesto-laravel-ui`, rama `bugfix/claude-workflow-token-sha`, PR #27. **Base: `f9a171e`. Cabeza revisada:
`a5dd735`.** **Zona sensible:** CI con token.

## Por qué existe este slug (patrón autorizado por dev-8e en #25, 4-dic)

El PR #27 tiene dos commits, cada uno construido por Codex (opción B) desde su propio plan sellado:

- `eaa5283`, plan `workflow-token-sha-r2` (`.superpowers/minimax/workflow-token-sha-r2/plan.md`). Su crítica de Codex
  hizo 9 objeciones: 7 incorporadas y 2 declaradas por decisión de dev-8e.
- `a5dd735`, plan `workflow-token-sha-r3` (`.superpowers/minimax/workflow-token-sha-r3/plan.md`). Su crítica de Codex
  hizo 6 objeciones: 5 incorporadas y 1 declarada. **Opus lo aprobó** (`workflow-token-sha-r3/revision-1.md`).

El delta r3 existe porque el plan r2 tenía un defecto. En `ci.yml`, `--fail-on-skipped` sin `--exclude-group=bancos`
hace caer el job: en el run 47316923316, las 25 clases del grupo `bancos` se saltaron sin navegador.

La revisión de `workflow-token-sha-r2` (rondas 2 y 3) juzga la cabeza `a5dd735` contra el plan r2 solo. Por eso
repite dos objeciones que el r3 ya resuelve:
- «hay dos commits»: son deliberados, porque no se junta ni se reescribe historia (regla del coordinador: sin rebase
  ni force push);
- «`ci.yml` y el test no son los del r2»: son los del r3.

En lo de seguridad, las dos rondas dieron todo conforme. Este slug junta los dos planes y la evidencia sobre la cabeza
para que una sola revisión juzgue el PR entero.

**Este slug no construye nada ni cambia ningún archivo.** Su diff es `f9a171e..a5dd735`. Revisa **Claude**
(`ARQUITECTO_CADENA=claude,claude-api`), porque construyó Codex. Rige la excepción de César del 4-dic, extendida por
Brain a todo lo sensible de Hefesto hasta el 8-dic: Copilot está en 402 y Gemini sin cuota, así que la aprobación de
Claude basta y la confirmación con Gemini queda pendiente.

Se sella **sin crítica** (`ARQ_CRITICA_PLAN=0`). Es un slug solo de evidencia sobre dos planes que Codex ya criticó
(`workflow-token-sha-r2/critica-codex.txt` y `workflow-token-sha-r3/critica-codex.txt`). Para sellar con base
`f9a171e`, el arquitecto desprende el worktree en `f9a171e` y vuelve a la rama justo después. No se edita `base.txt`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico (lo que el revisor tiene que juzgar: contrato combinado de r2 y r3)

En `.github/workflows/ci.yml` y `.github/workflows/bancos-navegador.yml`:

1. **Acciones.** Toda acción va fijada por un SHA de 40 caracteres, seguido de `# <versión>`, según este mapa exacto:

   | Acción | SHA | Versión |
   |---|---|---|
   | `actions/checkout` | `11d5960a326750d5838078e36cf38b85af677262` | v4.4.0 |
   | `shivammathur/setup-php` | `eb7c497e18156a6bbabfef1d3a82760b9eda3962` | 2.40.0 |
   | `actions/cache` | `0057852bfaa89a56745cba8c7296529d2fc39830` | v4.3.0 |
   | `actions/setup-node` | `49933ea5288caeca8642d1e84afbd3f7d6820020` | v4.4.0 |
   | `actions/setup-python` | `a26af69be951a213d495a4c3e4e4022e16d87065` | v5.6.0 |
   | `actions/upload-artifact` | `ea165f8d65b6e75b540449e92b4886f43607fa02` | v4.6.2 |

2. **Checkout.** Lleva `persist-credentials: false`.
3. **Token.**
   - El único paso que nombra un secreto es `composer install --no-progress --prefer-dist --no-scripts --no-plugins`,
     con `env` igual a solo `COMPOSER_AUTH`.
   - El paso siguiente es `composer dump-autoload`, sin `env`.
   - Ningún secreto va en el `env` del workflow ni en el del job.
4. **Pest.** Corre en un solo paso por workflow, sin `if`, con el comando exacto:
   - en `ci.yml`, paso `Pest`: `./vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped` (r3);
   - en `bancos-navegador.yml`, paso `Pest (grupo bancos)`:
     `vendor/bin/pest --group=bancos --fail-on-incomplete --fail-on-skipped --log-junit build/bancos-junit.xml`.
5. **Sin otros cambios.** `on:`, `permissions` y `paths` no cambian. Los `if:` existentes no cambian.
6. **Archivos.** El diff `f9a171e..a5dd735` toca solo cuatro archivos:
   - `.github/workflows/bancos-navegador.yml`;
   - `.github/workflows/ci.yml`;
   - `tests/BancosDeNavegadorEnCiTest.php`, con la línea del comando de bancos y `--fail-on-incomplete`;
   - `tests/WorkflowsSegurosTest.php`, el test del r2 con los dos cambios del r3.

   Son dos commits: `eaa5283` (r2) y `a5dd735` (r3).

Evidencia ya registrada en los slugs de origen:
- **r2:** el rojo de la T1 por `no está fijada por SHA` y por el candado de bancos; el verde de la T2 con 25 tests;
  Pint; la suite sin `bancos`; PHPStan; los escáneres. Después del r3 se repitieron Pint, la suite (1116 pasados) y
  PHPStan.
- **r3:** el rojo, con la forma exacta `1 failed, 1 passed`; los verdes; los finales; y `FINAL-REMOTO OK` en
  `a5dd735`, run de bancos 47319780246.

## Patrones de diseño (Refactoring Guru)

No aplica: este slug no agrega código.

## Tarea 1 — Los candados en verde sobre la cabeza `a5dd735`

`bash $S/verificar.sh workflow-token-sha-evidencia 1 'vendor/bin/pest tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped'`
→ exit 0.

## Verificación final (la corre el arquitecto)

- `bash $S/verificar.sh workflow-token-sha-evidencia final 'vendor/bin/pint --test tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final '~/bin/carga-segura wtoken-ev -- vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0, `[OK] No errors`.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'red-team-fuzzer .'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'universal-pattern-detector --with-semgrep .'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'git diff --quiet HEAD && test "$(git rev-parse --short=7 HEAD)" = a5dd735 && test "$(git rev-list --count f9a171e..HEAD)" = 2 && test "$(git diff --name-only f9a171e HEAD | tr "\n" " ")" = ".github/workflows/bancos-navegador.yml .github/workflows/ci.yml tests/BancosDeNavegadorEnCiTest.php tests/WorkflowsSegurosTest.php "'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")"'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/workflow-token-sha-evidencia/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-evidencia final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh 27 bugfix/claude-workflow-token-sha "Generated autoload files"'` → `FINAL-REMOTO OK`.

## Fuera de alcance

- Los runners hospedados y `COMPOSER_GH_TOKEN` van en el carril `runners-hospedados`.
- Estabilizar `BotonEstadosNavegadorTest`.
- El merge: lo hace dev-8e.

PLAN_LISTO
