# calidad-sin-herencia-muni-r8: evidencia de r7 sobre develop f12806c1 (sin cambios de código)

Ronda nueva del slug `calidad-sin-herencia-muni`. r7 (`calidad-sin-herencia-muni-r7`) construyó `86e6d069` (patrón
`/\bgob-[a-z0-9_-]+/i`, 9 casos nuevos, viñeta del CHANGELOG), Opus lo APROBÓ (`r7/revision-1.md`), pero al publicar
`origin/develop` había avanzado a `f12806c1` (`r7/bloqueo.md`). El arquitecto fusionó ese develop en la rama
(`fd2598c5`, merge normal sin conflictos, `composer.json`/`composer.lock` sin cambios). Rama
`feature/calidad-sin-herencia-muni-20261201`, worktree `/home/cesar/ai-worktrees/hefesto-calidad-sinmuni`; todo comando
desde esa raíz. PR #218 abierta a develop.

**Base de revisión de r8: `f12806c1aa8a41be4e6b6db173793d6b7261765b`.** Tras `sellar`, el arquitecto corre
`printf '%s\n' f12806c1aa8a41be4e6b6db173793d6b7261765b > ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r8/base.txt`.
Volver a sellar invalida revisiones previas: tras resellar, `revisar` es obligatorio antes de publicar.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic sobre `fd2598c5`)

- `git diff --name-only origin/develop HEAD` → los 4 archivos del PR: `.claude/skills/blade-livewire-design/SKILL.md`,
  `.claude/skills/inertia-react-design/SKILL.md`, `CHANGELOG.md`, `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`.
- develop trae 10 commits nuevos, entre ellos `tests/Generador/IdentidadDeClientesFueraDelArbolTest.php` (candado de
  identidad de clientes, otro propósito; no se toca). `git grep -i -P '\bgob-[a-z0-9_-]+|--hf-gob-'` en `origin/develop`
  solo da `.claude/skills/blade-livewire-design/SKILL.md:166` y `.claude/skills/inertia-react-design/SKILL.md:136`,
  que son justo las líneas que este PR quita; sobre `fd2598c5` (fuera del test, `.superpowers` y `docs/superpowers`) sale 1.
- Medido por el arquitecto: `pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/IdentidadDeClientesFueraDelArbolTest.php`
  (incluido el grupo lento) → `15 warnings (29 assertions)`, exit 0. Los `warnings` son el aviso conocido del `.env`
  ausente (`tests/TestCase.php:11`, ver r5/r6), no fallos.
- El test del árbol es idéntico a la copia de aceptación de r7 (copiada a `r8/aceptacion/`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: solo se registra evidencia.

## Reglas para el constructor

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo evidencia con `bash $S/verificar.sh calidad-sin-herencia-muni-r8 <N|final> '<cmd>'`, en serie. Prohibido editar
  código, tests, skills, `CHANGELOG.md`, el plan o `verificacion.txt`. Sin Docker, sin `--no-verify`, sin `*_OMITIR`,
  sin subir `CARGA_MAX*`, sin push, sin commit, sin `reset`.
- Si un comando sale distinto de lo previsto: `bloqueo.md` en `.superpowers/minimax/calidad-sin-herencia-muni-r8/` con
  la salida literal (últimas 40 líneas) y parar; sin reintentos con otra cadena.

## Tarea 0: la base de revisión es origin/develop

En serie, exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r8 0 'test "$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r8/base.txt)" = f12806c1aa8a41be4e6b6db173793d6b7261765b'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 0 'git merge-base --is-ancestor f12806c1aa8a41be4e6b6db173793d6b7261765b HEAD'
```
**Commit**: no hay.

## Tarea 1: el detector sigue en verde sobre el árbol fusionado

**Tests de aceptación** (regresión; el rojo de los 5 casos quedó en `r7/verificacion.txt`, `--rojo` exit=1): los casos
de `UnProyectoHefestoNoArrastraIdentidadMuniTest` y el candado nuevo de develop en verde.
En serie, exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r8 1 'diff -q .superpowers/minimax/calidad-sin-herencia-muni-r8/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r8-t1 -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -5; test "$rc" -eq 0 && grep -qE "Tests: .*\(14 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r8-lento -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --group lento --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -40; test "$rc" -eq 0 && grep -qE "Tests: .*\(4 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r8-candado -- ./vendor/bin/pest tests/Generador/IdentidadDeClientesFueraDelArbolTest.php --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -10; test "$rc" -eq 0 && grep -qE "Tests: .*\(11 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
```
**Commit**: no hay.

## Tarea final

En serie, todas exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final './vendor/bin/pint --test tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final 'test "$(git diff --name-only f12806c1aa8a41be4e6b6db173793d6b7261765b HEAD | LC_ALL=C sort | paste -sd" ")" = ".claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md CHANGELOG.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php"'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final 'git -c core.fsmonitor=false grep -n -i -P "\bgob-[a-z0-9_-]+|--hf-gob-" -- . ":!tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php" ":!.superpowers" ":!docs/superpowers"; test $? -eq 1'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final 'export LC_ALL=C.UTF-8; d=$(git diff -U0 f12806c1aa8a41be4e6b6db173793d6b7261765b HEAD) || exit 2; test -n "$d" || exit 2; printf "%s\n" "$d" | grep -P "^\+(?!\+\+)" | grep -P "(?i:\bmunicipalidad\s+de\s+)(?-i:\p{Lu}\p{L}+)|(?i:$(printf Z3JhbmVyb3M= | base64 -d))" | grep -viP "municipalidad\s+de\s+(valle claro|ejemplo)\b"; test $? -eq 1'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final 'red-team-fuzzer --base f12806c1aa8a41be4e6b6db173793d6b7261765b .'
bash $S/verificar.sh calidad-sin-herencia-muni-r8 final 'universal-pattern-detector --with-semgrep .'
```
Limitación del último: solo lee `.php/.ts/.js/.py/.go/.rs` fuera de `tests/`; su exit 0 no prueba nada sobre este diff.
PHPStan nivel 8 y la suite completa corren en GitHub (CI de #218).

## Publicación (coordinador, tras APROBADO de Opus)

0. `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar calidad-sin-herencia-muni-r8`
   (decisión de César del 10-dic: revisión solo con Opus y aprobación definitiva para esta tanda). Comprobar en
   `consultas.log` que revisó opus.
Al inicio de los pasos 1, 2, 3, 4 y 5, literalmente (si sale ≠ 0: `bloqueo.md` y parar):
```
export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
SHA=$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r8/revisado-head.txt)
test -n "$SHA" && test "$SHA" = "$(git rev-parse HEAD)"
```
1. `git fetch -q origin develop && test "$(git rev-parse origin/develop)" = f12806c1aa8a41be4e6b6db173793d6b7261765b && test -z "$(git status --porcelain --untracked-files=no)" && git push origin feature/calidad-sin-herencia-muni-20261201:feature/calidad-sin-herencia-muni-20261201`
   (encadenado con `&&`: si develop avanzó no hay push; `bloqueo.md` y ronda r9 con base nueva).
2. `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$SHA"` (exit 0).
3. `/code-review high` sobre `f12806c1aa8a41be4e6b6db173793d6b7261765b..$SHA`. Hallazgo de correctitud → `bloqueo.md`,
   sin merge. `/simplify` no se corre (contenido fijado por la copia de aceptación; simplificar va en otro plan).
   `/security-review` no aplica (sin auth, datos ni CSP).
4. `gh pr view 218 -R Hefesto-spa/hefesto-scaffold --json headRefOid,mergeStateStatus` → `headRefOid` = `$SHA` y
   `CLEAN` (hasta 5 reintentos de 30 s si `UNKNOWN`); además
   `gh api repos/Hefesto-spa/hefesto-scaffold/compare/develop...$SHA --jq .behind_by` = `0`. Si no: no fusionar;
   `gh pr view 218 -R Hefesto-spa/hefesto-scaffold --json reviewDecision,statusCheckRollup` literal en `bloqueo.md`; sin `--admin`.
5. `test -n "$SHA" && gh pr merge 218 -R Hefesto-spa/hefesto-scaffold --merge --match-head-commit "$SHA"` (sin borrar la
   rama). Si sale ≠ 0: `bloqueo.md` con la salida literal.
6. Solo si 5 salió 0: informe `~/Dev/reports/personal/hefesto-scaffold-calidad-sin-herencia-muni-r8.md` y
   `avisar-telegram "hefesto-scaffold: calidad-sin-herencia-muni-r8 aprobado"`.

## Fuera de alcance

- Cualquier cambio de archivo. `IdentidadDeClientesFueraDelArbolTest` (solo se corre). Release a main y tags.

## Diferencia con r7

Solo cambian la base (`eece4594` → `f12806c1`) y el merge (`fd2598c5`); el contenido del PR es el que Opus aprobó en
r7. Se corren los tests unitarios del candado de identidad nuevo de develop (11 aserciones; su barrido con sal
`IDENTIDAD_CANDADO_SAL` se omite en local y en la PR y solo corre en push a main), la regla «Municipalidad de X» se
cubre con el grep sin sal de las líneas añadidas en la Tarea final (el nombre de la comuna se busca sin distinguir mayúsculas; medido: exit 1, sin coincidencias; revisa línea por
línea solo lo añadido, así que no cubre nombres partidos entre dos líneas ni el prefijo `ilustre`: esa cobertura
completa la da el barrido con sal en el push a `main`), y se suma el
`behind_by` en la Publicación.

## Crítica opus ronda 1 (10-dic): resolución

1. Barrido del candado omitido sin sal: declarado en «Diferencia con r7»; grep sin sal de las líneas añadidas en la Tarea final.
2. Constancia del candado: conteo exacto de 11 aserciones (medido: `3 warnings (11 assertions)`, exit 0) y sin `failed`.
3. Frase de «Diferencia con r7» reescrita.

## Crítica opus ronda 2 (10-dic): resolución

1. El grep del diff falla con exit 2 si `git diff` falla o sale vacío. 2. Preámbulo de `$SHA` también en el paso 3.
3. `LC_ALL=C.UTF-8` y límite de cobertura declarado.

## Crítica opus ronda 3 (10-dic): resolución

1. Comuna sin distinguir mayúsculas (`(?i:…)`), registrado en «Diferencia con r7».

PLAN_LISTO
