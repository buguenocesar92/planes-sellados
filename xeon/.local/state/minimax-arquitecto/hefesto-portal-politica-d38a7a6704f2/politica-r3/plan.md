# Plan politica-r3: volver al diseño sellado de la política de workflows (cf87ec7) y rehacer la evidencia

- Entidad: Hefesto · Repo: Hefesto-spa/hefesto-portal · Rama: `bugfix/politica-workflows`
- Worktree: `/home/cesar/ai-worktrees/hefesto-portal-politica` · PR destino: `develop`
- Base de la rama: `90044827bd935598f1721dc2f2bc8eaeffc023aa` (origin/develop, sin cambios al 10-dic)
- Checker canónico: `tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop, sha256
  `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003` (medido hoy: `git show
  origin/develop:tools/security/check-workflow-policy.sh | sha256sum` en hefesto-scaffold → `dd77136e…`).

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10):

- `git log --oneline 9004482..HEAD` → 3 commits: `cf87ec7` «Fija las actions por SHA y agrega la política de
  workflows a la CI» (el del plan r2, §1.5), y dos posteriores sin amparo del plan: `f7dd493` «fix(seguridad):
  re-copia el checker canónico de workflows y cierra el gate» y `cf5f790` «Re-copia el checker canónico definitivo…».
- `git show cf87ec7:tools/security/check-workflow-policy.sh | sha256sum` → `dd77136e…` (el canónico de develop del
  scaffold). El árbol de HEAD tiene `1dbe9c20…`, copiado de una rama del scaffold **no fusionada**
  (`fix/checker-canonico-robusto`, 7453387d).
- `git diff --stat cf87ec7 HEAD` → 8 archivos, +1638/−65: `.github/workflows/ci.yml`, `.gitleaks.toml`,
  `tests/Feature/PoliticaDeWorkflowsTest.php`, `tools/security/check-workflow-policy{.sh,.sha256,.test.sh,.canonico.test.sh}`,
  `tools/security/workflows-declarados.txt`.
- Revisión `politica-r2` ronda 1 (Opus) = CAMBIOS, siete objeciones; cómo se resuelve cada una:
  1. «El checker no es el que pide el plan» (1dbe9c20 en vez de dd77136e) → se revierte a `cf87ec7`, que tiene la copia exacta.
  2. «El test no tiene el contenido exacto del §1.1» (4 tests, timeout 10, base/candidato) → el revert devuelve el test de `cf87ec7`, que es el literal.
  3. «El job politica no es el del §1.3.b» (concurrency, dos checkouts, dos suites) → el revert devuelve el job simple de `cf87ec7`.
  4. «Este PR no puede pasar su propia CI» (`bash base/tools/security/check-workflow-policy.sh` no existe en la base)
     → con el diseño de un solo checkout de `cf87ec7` el problema no existe.
  5. «Cambios fuera de alcance» (`.gitleaks.toml`, tres archivos de tools, job `seguridad`) → el revert los quita todos.
  6. «La verificación está vieja» → evidencia desde cero en este slug, con los comandos literales del r2 sobre el HEAD final.
  7. «Los commits no siguen el §1.5» → se conserva `cf87ec7` tal cual; los dos posteriores se deshacen con `git revert`
     (no se reescribe historia: la rama no se fuerza).
- Medido hoy: `git log --format=%B 90044827..HEAD | grep -Eic "co-authored-by|claude|anthropic|generated with"` → `0`.
- Medido hoy: `git diff cf87ec7 HEAD -- .gitleaks.toml` → solo agrega la exclusión `(^|/)vendor/`; el revert la quita.
  `gitleaks git --redact -c <.gitleaks.toml de cf87ec7> --log-opts="9004482..HEAD" .` → «3 commits scanned … no leaks
  found»: el paso 7 de la Tarea final pasa con la configuración que deja el revert.
- Huecos conocidos del checker `dd77136e` que cerraba `f7dd493` (según su mensaje de commit, que el revisor no
  objetó): (a) lee el YAML con `grep` y se salta lo que no entiende (fallo abierto); (b) el job lo corre desde el
  checkout del PR, así que un PR podría reescribir el checker y su hash esperado. Entran con esta PR como debilidad
  conocida y declarada en su descripción; los cierra el plan de seguimiento de «Fuera de alcance».
- El endurecimiento del checker (parseo real del YAML, fallo cerrado, base contra candidato) es valioso pero depende de
  que el scaffold fusione `fix/checker-canonico-robusto`; entonces se porta en un plan propio.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: se deshacen dos commits y se rehace la evidencia; no hay diseño nuevo.

## Reglas para el constructor

- No uses `cd`: `git -C /home/cesar/ai-worktrees/hefesto-portal-politica …` y `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 …`.
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Una verificación a la vez**, nunca en segundo plano ni con `timeout`; usa el timeout máximo de Bash y espera.
- `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`.
- Nada de `reset`, `rebase`, `commit --amend` ni force-push: solo `git revert`. Nada de push, PR ni merge. No leas `.env`.
- Commits sin atribución a IA; nada de `--no-verify`, `core.hooksPath`, `SKIP_PREPUSH*`, `SKIP=`, `*_OMITIR`; no subas `CARGA_MAX_*`.
- Sin Docker.
- Si un comando sale distinto de lo esperado, o un test es contradictorio, escribe `bloqueo.md` con la salida literal y PARA.

## Tarea 1: revertir f7dd493 y cf5f790 y comprobar que el árbol es el de cf87ec7

`<wt>` = `/home/cesar/ai-worktrees/hefesto-portal-politica`.

**Pasos y verificación** (en este orden, una a la vez):
1. `git -C <wt> status --porcelain` → vacío. Si no, `bloqueo.md` y PARA.
2. Rojo: `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 --rojo 'git diff --quiet cf87ec7 HEAD'`. El comando **falla** (el árbol
   difiere de cf87ec7 en 8 archivos), así que el bloque queda `rojo=1 exit=1` y `verificar.sh` sale 0.
3. `git -C <wt> -c core.fsmonitor=false revert --no-commit cf5f790 f7dd493`. Si hay conflicto,
   `git -C <wt> revert --abort`, `bloqueo.md` y PARA.
4. `git -C <wt> -c core.fsmonitor=false commit -F .superpowers/minimax/politica-r3/commit-msg.txt` (mensaje escrito
   por el arquitecto; no se edita).
5. `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 'git diff --quiet cf87ec7 HEAD && test "$(sha256sum tools/security/check-workflow-policy.sh | cut -c1-64)" = dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003'` → 0.
6. `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 'out="$(/home/cesar/bin/carga-segura portal-politica -- php vendor/bin/pest --colors=never tests/Feature/PoliticaDeWorkflowsTest.php tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/RunnerDeCiFijoTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; rc=$?; printf "%s\n" "$out" | tail -4; [ "$rc" -eq 0 ] && printf "%s\n" "$out" | grep -Eq "\(197 assertions\)" && ! printf "%s\n" "$out" | grep -Eq "[0-9]+ failed" && [ "$(printf "%s\n" "$out" | grep -E "^ *Tests:" | grep -Eo "[0-9]+ (warnings|passed)" | awk "{s+=\$1} END{print s}")" = 46 ]'` → 0.
7. `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 'bash tools/security/check-workflow-policy.sh'` → 0.
8. `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 'test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Ec "^\s*(- )?uses:")" = 15'` → 0.

9. `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 'test "$(git log -1 --format=%s)" = "Deshace f7dd493 y cf5f790: vuelve al checker canónico de develop del scaffold"'` → 0.
10. `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 1 'grep -q "fallo abierto" .superpowers/minimax/politica-r3/pr-body.md && grep -q "checkout del PR" .superpowers/minimax/politica-r3/pr-body.md && grep -q "pendiente" .superpowers/minimax/politica-r3/pr-body.md'` → 0
    (`pr-body.md` lo escribió el arquitecto: es la descripción de la PR, que declara los huecos (a) y (b)).

**Commit**: el del paso 4 (uno solo).

## Tarea final

La corre el constructor, a continuación de la Tarea 1, con el slug `politica-r3` y la tarea `final`.
Cada comando con `env -C /home/cesar/ai-worktrees/hefesto-portal-politica bash "$S/verificar.sh" politica-r3 final '<cmd>'`, en orden, → 0:

1. `command -v actionlint php red-team-fuzzer universal-pattern-detector gitleaks semgrep >/dev/null && test -x /home/cesar/bin/carga-segura && test -f vendor/bin/pest`
2. `actionlint -no-color` (sobre la base `9004482` también sale 0: no hay hallazgos previos)
3. `bash tools/security/check-workflow-policy.sh && test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Ec "^\s*(- )?uses:")" = 15 && test "$(grep -Ehv "^\s*#" .github/workflows/ci.yml .github/workflows/consola.yml | grep -Eo "uses: [^ ]+ # [^ ]+" | sort | uniq -c | tr -s " " | tr "\n" "|")" = " 2 uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0| 7 uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1| 3 uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0| 1 uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2| 2 uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0|"`
4. `out="$(/home/cesar/bin/carga-segura portal-politica -- php vendor/bin/pest --colors=never tests/Feature/PoliticaDeWorkflowsTest.php tests/Feature/CiHospedadoSinXeonTest.php tests/Feature/RunnerDeCiFijoTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/WorkflowDeDespliegueTest.php 2>&1)"; rc=$?; printf "%s\n" "$out" | tail -4; [ "$rc" -eq 0 ] && printf "%s\n" "$out" | grep -Eq "\(197 assertions\)" && ! printf "%s\n" "$out" | grep -Eq "[0-9]+ failed" && [ "$(printf "%s\n" "$out" | grep -E "^ *Tests:" | grep -Eo "[0-9]+ (warnings|passed)" | awk "{s+=\$1} END{print s}")" = 46 ]`
5. `/home/cesar/bin/carga-segura portal-politica -- red-team-fuzzer .`
6. `/home/cesar/bin/carga-segura portal-politica -- universal-pattern-detector --with-semgrep .`
7. `gitleaks git --redact --log-opts="90044827bd935598f1721dc2f2bc8eaeffc023aa..HEAD" .`
8. `test "$(git diff --name-only 90044827bd935598f1721dc2f2bc8eaeffc023aa..HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/consola.yml tests/Feature/PoliticaDeWorkflowsTest.php tools/security/check-workflow-policy.sh " && test "$(git ls-files -s tools/security/check-workflow-policy.sh | cut -c1-6)" = 100755 && ! git log --format=%B 90044827bd935598f1721dc2f2bc8eaeffc023aa..HEAD | grep -Eiq "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)"`


## Fuera de alcance

- Portar el checker endurecido: plan de seguimiento `politica-checker-robusto`, que se dispara cuando hefesto-scaffold
  fusione `fix/checker-canonico-robusto` (7453387d) a develop; cierra los huecos (a) y (b) del Diagnóstico.
- Mitigación fuera del código mientras tanto (**hoy no existe ninguna de las dos**: medido el 10-dic, no hay
  `.github/CODEOWNERS` ni `CODEOWNERS`; `pr-body.md` la declara pendiente): revisión humana obligatoria de `.github/**`, `tools/security/**` y
  `tests/Feature/PoliticaDeWorkflowsTest.php` por regla del ruleset o CODEOWNERS de la organización. Responsable: César
  (se le reporta en el cierre del carril).
- Código de la app, Dockerfiles, compose, `composer.*`, `package*.json`, `desplegar.yml`, `migrar.yml`.
- Push, PR, CI remota y merge: los hace el arquitecto (`ci-github.sh`).

## Crítica opus (10-dic): resolución

1. `pr-body.md` declara la mitigación como **pendiente** (sin CODEOWNERS ni ruleset); el paso 10 lo comprueba.
2. Regla de `env -C` sin marcador ni duplicado.
3. La Tarea final la corre el constructor; Pest de la Tarea 1 también por `carga-segura`.
4. Pest exige 46 tests (`passed` + `warnings` de la línea `Tests:`) además de 197 aserciones (cifra de r2 sobre `cf87ec7`).

PLAN_LISTO
