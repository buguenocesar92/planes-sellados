# Plan politica-r2: la rama vuelve exactamente al plan sellado `politica` (checker canónico dd77136e)

- Entidad: Hefesto (org Hefesto-spa). Repo: Hefesto-spa/recordatorios.
- Rama: `bugfix/politica-workflows`. Worktree: `/home/cesar/ai-worktrees/recordatorios-politica`.
- Base del PR: `develop` (`0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c`; medido hoy 10-dic: `git rev-list --left-right --count hefesto/develop...HEAD` = `0 3`, la rama está al día).
- Plan anterior: `.superpowers/minimax/politica/plan.md` (sellado). Revisión: `.superpowers/minimax/politica/revision-1.md` → CAMBIOS.

## Datos de cliente: no

Solo se tocan workflows, el checker canónico y un test Pest estático. No hay datos de clientes ni secretos.

## Diagnóstico

Medido el 10-dic-2026 en el worktree:

1. `git log --oneline hefesto/develop..HEAD` =
   - `5bacf5d` Alinea los workflows con la política canónica de Hefesto (es la Tarea 1 del plan sellado `politica`; la revisión-1 lo da por cumplido).
   - `71db0d9` fix(seguridad): re-copia el checker canónico de workflows y cierra el gate (fuera de plan).
   - `0b82cac` Re-copia el checker canónico definitivo de la política de workflows (fuera de plan).
2. `git diff --stat 5bacf5d HEAD` = 8 archivos, +1662/−64: `.github/workflows/ci.yml`, `.gitleaks.toml`,
   `tests/Feature/PoliticaDeWorkflowsTest.php`, `tools/security/check-workflow-policy.sh`,
   y cuatro archivos nuevos `tools/security/check-workflow-policy.canonico.test.sh`, `check-workflow-policy.sha256`,
   `check-workflow-policy.test.sh`, `workflows-declarados.txt`.
3. `sha256sum tools/security/check-workflow-policy.sh` en HEAD = `1dbe9c20…`; en `5bacf5d` = blob `ed5936f9…`, sha256 `dd77136e…`.
4. **¿Cuál es el canónico vigente?** Medido en hefesto-scaffold:
   - `git show origin/develop:tools/security/check-workflow-policy.sh | sha256sum` = `dd77136e…` (blob `ed5936f9…`). Es el canónico publicado.
   - El `1dbe9c20…` vive solo en `7453387d`, de la rama `fix/checker-canonico-robusto`, que **solo existe en local**:
     `git ls-remote origin | grep checker` no la muestra y `gh pr list --head fix/checker-canonico-robusto` = `[]`.
     No tiene PR, no tiene revisión y no está en develop.
   - Ningún otro repo Hefesto lleva `1dbe9c20` en develop (calify-fit, calify-fit-api, hefesto-cotizador, hefesto-portal y hefesto-registro: el archivo falta o tiene otro hash).
   - **Decisión:** el canónico correcto para este PR es `dd77136e`, el del plan sellado. Un repo consumidor no puede adelantarse a la fuente: adoptar un checker que no está publicado ni revisado en hefesto-scaffold invierte la fuente única. La mejora de `1dbe9c20` (falla cerrado, checker de la BASE contra workflows del CANDIDATO, agregador «CI listo») se publica primero en hefesto-scaffold y después se propaga con un plan propio (ver Fuera de alcance).
5. `gitleaks git --redact --no-banner --log-opts="0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD" .` sobre el HEAD actual (`0b82cac`, incluye `71db0d9` y sus fixtures): `3 commits scanned … no leaks found`, salida 0. El criterio final 7 corre sobre esos mismos commits más el de reversión, así que no hay hallazgo previsto (ver la regla de salida en la Tarea final).
6. `git log --format=%B 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD | grep -iE "co-authored-by|claude|anthropic|generated with"` hoy sale vacío (grep sale 1): los mensajes de `5bacf5d`, `71db0d9` y `0b82cac` no rompen el criterio 8. Si al cerrar no saliera vacío, reescribir la historia es decisión de César (la rama aún no está publicada): se registra como bloqueo y no lo hace el constructor.
7. `git status --porcelain` hoy sale vacío (`.superpowers/` está ignorado, `.gitignore:61`): el criterio 8 se mantiene literal, con `git status --porcelain` sin flags.
8. Protección de `develop` medida con `gh api repos/Hefesto-spa/recordatorios/rules/branches/develop`: solo `deletion`, `non_fast_forward` y `pull_request` (0 aprobaciones). No exige el check «CI listo», así que quitar el job `ci-listo` no bloquea el merge.

### Objeciones de revision-1.md y cómo se resuelven

1. *Test fija `1dbe9c20` en vez de `dd77136e`; test con contenido distinto a 1.1.* → La Tarea 1 revierte `0b82cac` y `71db0d9`: el test vuelve byte a byte al de `5bacf5d` (blob `70ac5c5a…`), que fija `dd77136e` y es el contenido exacto de 1.1.
2. *Cinco archivos fuera de alcance.* → La reversión los borra; el criterio final 8 lo comprueba.
3. *`.gitleaks.toml` agrega excepción para `vendor/`.* → Revertido; el archivo vuelve a su contenido de develop.
4. *Job `politica` no coincide con 1.3 b.2.* → Revertido al de `5bacf5d` (timeout 5, un checkout, un `run`).
5. *`continue-on-error` movido del job `seguridad` a los pasos de Trivy.* → Revertido.
6. *Job nuevo `ci-listo`.* → Revertido (fuera de alcance; ver punto 5 del Diagnóstico).
7. *Evidencia desactualizada.* → La verificación final 1–11 se corre de nuevo con `verificar.sh politica-r2 final` sobre el HEAD final.
8. *No hay registro del cambio de canónico.* → Resuelto por el punto 4: no se adopta; el canónico es `dd77136e`, blob `ed5936f9e576331c85d65bb20c555164dcbb2b49` de hefesto-scaffold `origin/develop`, y el test lo fija.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una reversión de dos commits fuera de plan; no hay código nuevo ni tres casos concretos que justifiquen un patrón.

## Reglas para el constructor

- El constructor es `implementador-tdd` (Sonnet). Todos los comandos corren con la raíz del worktree:
  `git -C /home/cesar/ai-worktrees/recordatorios-politica …` y `env -C /home/cesar/ai-worktrees/recordatorios-politica …` (no usar `cd`: un hook lo bloquea).
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- TDD: primero el rojo con `bash $S/verificar.sh politica-r2 1 --rojo '<cmd>'`, luego el cambio, luego el verde con `verificar.sh politica-r2 1 '<cmd>'`.
- Se permite **solo** `git revert --no-commit 0b82cac04657543e326d1fceb6a3d34e714d0c26 71db0d9e71a51e2ac79b7e3ce1bcdef867bccca9` y el commit indicado. Si tras el commit queda `REVERT_HEAD` o `sequencer/`, parar y escribir `bloqueo.md` con `git status` y `ls $(git rev-parse --git-path REVERT_HEAD) $(git rev-parse --git-path sequencer)`. Prohibido: `reset`, `checkout` de ramas, `rebase`, `amend`, `stash`, `push`, PR, merge, Docker, `pkill`, `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH*`, `CARGA_MAX*`, `core.hooksPath`, instalar dependencias, editar `verificacion.txt` a mano, leer `.env`.
- Commit con `git commit --only -F <archivo> -- <rutas>`, en español, sin atribución a IA (ni `Co-Authored-By` ni menciones a Claude/Anthropic).
- No se edita ningún archivo a mano: todo el contenido sale de la reversión.
- Si un test o criterio es contradictorio, **parar**, escribir `.superpowers/minimax/politica-r2/bloqueo.md` con la salida literal y reportar. Si la reversión da conflicto: no resolver a mano; guardar en `bloqueo.md` la salida literal de `git -C /home/cesar/ai-worktrees/recordatorios-politica status` y `git -C /home/cesar/ai-worktrees/recordatorios-politica diff --name-only --diff-filter=U`, después `git -C /home/cesar/ai-worktrees/recordatorios-politica revert --abort` (único uso permitido) y comprobar `test -z "$(git -C /home/cesar/ai-worktrees/recordatorios-politica status --porcelain)"`; reportar.

## Tarea 1 — Revertir `0b82cac` y `71db0d9`: el árbol vuelve exactamente a `5bacf5d`

**Pasos**

1. Rojos (hoy el árbol difiere de `5bacf5d` en 8 archivos y el checker es `1dbe9c20`; ambos deben fallar):
   `env -C /home/cesar/ai-worktrees/recordatorios-politica bash $S/verificar.sh politica-r2 1 --rojo 'git cat-file -e 5bacf5df78d2d4e6d5a2def5970e60d3ee9a811d^{commit} || exit 0; git diff --quiet 5bacf5df78d2d4e6d5a2def5970e60d3ee9a811d HEAD -- . ":(exclude).superpowers"; test $? -eq 1 && exit 1 || exit 0'`
   `env -C /home/cesar/ai-worktrees/recordatorios-politica bash $S/verificar.sh politica-r2 1 --rojo 'test "$(git rev-parse HEAD:tools/security/check-workflow-policy.sh)" = ed5936f9e576331c85d65bb20c555164dcbb2b49'`
   Cada uno sale 0 (el comando interno sale 1; el primero solo cuenta el 1 de «difiere» y sale 0 —verde, rojo inválido— si el SHA no resolviera o git fallara con 128). Antes de los rojos, línea base de la regresión: el tercer comando de Verificación, que hoy debe salir 0. Si alguno sale 1, parar: el árbol ya cambió y el plan no aplica.
2. `git -C /home/cesar/ai-worktrees/recordatorios-politica revert --no-commit 0b82cac04657543e326d1fceb6a3d34e714d0c26 71db0d9e71a51e2ac79b7e3ce1bcdef867bccca9`
   (orden: primero el más nuevo). Por qué: deshace los dos commits sin reescribir historia ni force-push; la rama no está publicada pero la historia queda explicable en el PR.
3. Comprobar sin commitear que el índice es igual a `5bacf5d`:
   `git -C /home/cesar/ai-worktrees/recordatorios-politica diff --cached --quiet 5bacf5df78d2d4e6d5a2def5970e60d3ee9a811d -- . ":(exclude).superpowers"` debe salir 0.
   `git -C /home/cesar/ai-worktrees/recordatorios-politica diff --cached --name-only HEAD` debe listar exactamente estos 8 archivos:
   `.github/workflows/ci.yml`, `.gitleaks.toml`, `tests/Feature/PoliticaDeWorkflowsTest.php`,
   `tools/security/check-workflow-policy.sh`, `tools/security/check-workflow-policy.canonico.test.sh`,
   `tools/security/check-workflow-policy.sha256`, `tools/security/check-workflow-policy.test.sh`,
   `tools/security/workflows-declarados.txt`.
4. Escribir el mensaje en `/home/cesar/ai-worktrees/recordatorios-politica/.superpowers/minimax/politica-r2/commit-1.txt` (archivo ignorado, no se commitea) con el texto literal de **Commit** y commitear:
   `git -C /home/cesar/ai-worktrees/recordatorios-politica -c core.fsmonitor=false commit --only -F .superpowers/minimax/politica-r2/commit-1.txt -- .github/workflows/ci.yml .gitleaks.toml tests/Feature/PoliticaDeWorkflowsTest.php tools/security/check-workflow-policy.sh tools/security/check-workflow-policy.canonico.test.sh tools/security/check-workflow-policy.sha256 tools/security/check-workflow-policy.test.sh tools/security/workflows-declarados.txt`
   (El pre-commit corre Pint sobre el test; el contenido es el de `5bacf5d`, ya formateado. Si Pint cambia algo, parar y reportar.)

**Tests de aceptación**

- *Árbol igual al plan sellado* (rojo hoy, verde tras el commit): `git diff --quiet 5bacf5df78d2d4e6d5a2def5970e60d3ee9a811d HEAD -- . ":(exclude).superpowers"` sale 0.
- *Checker canónico* (rojo hoy: HEAD tiene `1dbe9c20`): `test "$(git rev-parse HEAD:tools/security/check-workflow-policy.sh)" = ed5936f9e576331c85d65bb20c555164dcbb2b49`.
- *Test Pest del plan* (verde después con el contenido de 1.1): sale 0, imprime `3 passed` y ningún `skipped` (comando exacto en Verificación).
- *Reversión cerrada*: no quedan `REVERT_HEAD` ni `sequencer` en el directorio git del worktree.
- *Regresión de los tests que leen workflows* (verdes hoy y después): el comando de 1.4 del plan `politica`.

**Verificación**

```
env -C /home/cesar/ai-worktrees/recordatorios-politica bash $S/verificar.sh politica-r2 1 'git diff --quiet 5bacf5df78d2d4e6d5a2def5970e60d3ee9a811d HEAD -- . ":(exclude).superpowers" && test "$(git rev-parse HEAD:tools/security/check-workflow-policy.sh)" = ed5936f9e576331c85d65bb20c555164dcbb2b49 && test -z "$(git status --porcelain)" && test ! -e "$(git rev-parse --git-path REVERT_HEAD)" && test ! -d "$(git rev-parse --git-path sequencer)"'
env -C /home/cesar/ai-worktrees/recordatorios-politica bash $S/verificar.sh politica-r2 1 'out="$(./vendor/bin/pest tests/Feature/PoliticaDeWorkflowsTest.php 2>&1)"; rc=$?; echo "$out"; test $rc = 0 && grep -qE "3 passed" <<<"$out" && ! grep -qi "skipped" <<<"$out"'
env -C /home/cesar/ai-worktrees/recordatorios-politica bash $S/verificar.sh politica-r2 1 './vendor/bin/pest tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php'
```

Las tres salen 0.

**Commit** (mensaje literal):

```
Revierte el checker no publicado y vuelve al canónico de hefesto-scaffold

Los dos commits anteriores copiaban un checker (sha256 1dbe9c20) que solo
existe en una rama local de hefesto-scaffold, sin PR ni revisión, y
agregaban archivos, una excepción de gitleaks y un job «CI listo» que el
plan sellado no pedía. Un repo consumidor no puede adelantarse a la fuente:
se vuelve al canónico publicado en hefesto-scaffold@develop (dd77136e).
La mejora se propaga después de publicarse allí.
```

## Tarea final

La corre el arquitecto (no el constructor), cada comando con
`env -C /home/cesar/ai-worktrees/recordatorios-politica bash $S/verificar.sh politica-r2 final '<cmd>'`, todos deben salir 0. Son los criterios 1–11 del plan sellado `politica`, literales, sobre el HEAD final:

1. `command -v actionlint gitleaks red-team-fuzzer universal-pattern-detector php sha256sum /home/cesar/bin/carga-segura && test -x vendor/bin/pest`
2. `actionlint`
3. `bash tools/security/check-workflow-policy.sh`
4. `~/bin/carga-segura rec-politica-test -- ./vendor/bin/pest tests/Feature/PoliticaDeWorkflowsTest.php`
5. `~/bin/carga-segura rec-politica-rtf -- red-team-fuzzer .`
6. `~/bin/carga-segura rec-politica-upd -- universal-pattern-detector --with-semgrep .`
7. `gitleaks git --redact --log-opts="0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD" .`
8. `test -z "$(git diff --name-only 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD | grep -vxE "\.github/workflows/(ci|desplegar)\.yml|\.github/actionlint\.yaml|tools/security/check-workflow-policy\.sh|tests/Feature/PoliticaDeWorkflowsTest\.php")" && ! git log --format=%B 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD | grep -iqE "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)" && test "$(git ls-files -s tools/security/check-workflow-policy.sh | cut -d' ' -f1)" = 100755`
9. `export GH_TOKEN="$(gh auth token --user buguenocesar92)"; for x in actions/checkout:v7.0.1:3d3c42e5aac5ba805825da76410c181273ba90b1 actions/checkout:v4.4.0:11d5960a326750d5838078e36cf38b85af677262 shivammathur/setup-php:2.40.0:eb7c497e18156a6bbabfef1d3a82760b9eda3962 actions/setup-node:v7.2.0:8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce actions/cache:v6.1.0:55cc8345863c7cc4c66a329aec7e433d2d1c52a9 actions/upload-artifact:v7.0.2:cf430e030ddbb5b0abf93d22962f4752f3646cd9; do IFS=: read -r r t s <<<"$x"; test "$(gh api "repos/$r/commits/$t" -q .sha)" = "$s" || { echo "MAL $r $t"; exit 1; }; done`
10. `d="$(git diff -U0 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD -- .github/workflows/ci.yml .github/workflows/desplegar.yml)"; test "$(grep -cE "^-[^-]" <<<"$d")" = 12 && test -z "$(grep -E "^-[^-]" <<<"$d" | grep -vE "^-[[:space:]]+(- )?uses: (actions/(checkout|setup-node|cache|upload-artifact)|shivammathur/setup-php)@v[0-9]+\$")" && test -z "$(grep -E "^\+[^+]" <<<"$d" | grep -vE "^\+[[:space:]]*\$|uses: (actions/(checkout|setup-node|cache|upload-artifact)|shivammathur/setup-php)@[0-9a-f]{40} # v?[0-9.]+\$|^\+permissions:\$|^\+  contents: read\$|^\+  politica:\$|^\+    name: Política de workflows\$|^\+    runs-on: ubuntu-24\.04\$|^\+    timeout-minutes: 5\$|^\+    permissions:\$|^\+      contents: read\$|^\+    steps:\$|^\+        with:\$|^\+          persist-credentials: false\$|^\+      - name: Verificar la política de workflows\$|^\+        run: bash tools/security/check-workflow-policy\.sh\$")"`
11. `for p in "ci.yml:5:actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1" "ci.yml:2:shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0" "ci.yml:2:actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0" "ci.yml:2:actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0" "ci.yml:1:actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2" "desplegar.yml:1:actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0"; do IFS=: read -r f n l <<<"$p"; test "$(grep -cF "uses: $l" ".github/workflows/$f")" = "$n" || { echo "MAL $f $l"; exit 1; }; done`
12. El canónico sigue siendo el de hefesto-scaffold al cerrar: `git -C /home/cesar/Dev/personal/hefesto-scaffold fetch -q origin develop && test "$(git -C /home/cesar/Dev/personal/hefesto-scaffold rev-parse origin/develop:tools/security/check-workflow-policy.sh)" = ed5936f9e576331c85d65bb20c555164dcbb2b49`. Si falla (scaffold publicó otro canónico), no se publica: se replanifica con el canónico nuevo.
13. Publicación (la hace el arquitecto, solo si 1–12 dieron 0 y `revisar` dio APROBADO): `git -C /home/cesar/ai-worktrees/recordatorios-politica push -u hefesto bugfix/politica-workflows` y `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh pr create -R Hefesto-spa/recordatorios --base develop --head bugfix/politica-workflows --title "Alinea los workflows con la política canónica de Hefesto" --body-file /home/cesar/ai-worktrees/recordatorios-politica/.superpowers/minimax/politica-r2/pr-body.md`. El cuerpo debe incluir el aviso de Fuera de alcance: este PR revierte una mejora de seguridad aún no publicada (checker `1dbe9c20`), con el riesgo fail-open descrito. El `git fetch` del criterio 12 usa la cuenta personal `buguenocesar92` (remoto SSH de hefesto-scaffold). Toca `ci.yml` (zona sensible CI): PR abierta con CI verde, sin merge.
14. Remoto, tras push y PR a `develop` (lo hace el arquitecto): `bash $S/verificar.sh politica-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/recordatorios --intervalo 120'`.

Regla de salida del 7: hoy sale 0 sobre esos commits (Diagnóstico 5). Si al cerrar marca **cualquier** hallazgo, no se publica y no hay exclusión por ruta: se corre `d="$(mktemp -d)"; gitleaks git --redact --no-banner --report-format json --report-path "$d/gitleaks.json" --log-opts="0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD" .; jq -r '.[] | [.RuleID,.File,.Commit,.StartLine] | @tsv' "$d/gitleaks.json"` con `verificar.sh politica-r2 final`, se escribe `bloqueo.md` y decide César (la historia con `71db0d9`/`0b82cac` se publicaría tal cual). Nunca se reescribe historia ni se agrega una excepción a `.gitleaks.toml`.

## Fuera de alcance

- Adoptar el checker `1dbe9c20`, sus suites, el pin `.sha256`, `workflows-declarados.txt` y el agregador «CI listo». Camino correcto: publicar `fix/checker-canonico-robusto` en hefesto-scaffold (PR a develop, revisión), y después un plan propio por repo consumidor. Riesgo conocido que queda abierto hasta entonces: con `dd77136e` el job corre el checker del checkout del PR, así que un PR podría reescribir el checker (lo dice `71db0d9`). Además, según el mensaje de `71db0d9`, `dd77136e` **falla abierto**: lee el YAML con `grep` y se salta lo que no entiende, así que una forma de workflow que no reconoce (por ejemplo un job con una sintaxis distinta a la esperada) pasa sin auditar y el job da verde sin haber verificado nada; y como el job lo corre desde el checkout del PR, un PR puede reescribir el checker y su hash para aprobarse solo. Es el mismo riesgo que hoy tiene todo Hefesto con el canónico publicado. **Pendiente obligatorio en el informe de cierre y en el aviso a César (que diga claramente que este PR revierte una mejora de seguridad no publicada):** abrir el PR de `fix/checker-canonico-robusto` (`7453387d`) a `develop` en https://github.com/Hefesto-spa/hefesto-scaffold y, tras su merge, propagarlo a recordatorios con un plan propio.
- La excepción de `vendor/` en `.gitleaks.toml`.
- Mover `continue-on-error` de Trivy.
- Protección de rama, checks requeridos y release a `main`.

PLAN_LISTO
