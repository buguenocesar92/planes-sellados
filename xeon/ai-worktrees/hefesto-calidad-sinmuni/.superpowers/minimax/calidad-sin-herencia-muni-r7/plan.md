# calidad-sin-herencia-muni-r7 (corrige el plan de r6): el detector de identidad municipal atrapa cualquier clase `gob-*`

Ronda nueva del slug `calidad-sin-herencia-muni` (r5 bloqueado en la publicación: `calidad-sin-herencia-muni-r5/bloqueo.md`,
hallazgo de `/code-review high`). Rama `feature/calidad-sin-herencia-muni-20261201`, worktree
`/home/cesar/ai-worktrees/hefesto-calidad-sinmuni`; todo comando se corre desde esa raíz. PR #218 abierta a develop.

**Base de revisión de r6: `eece4594c6ce0ffb120c2993b63fdb2bb668818e`** (`origin/develop` al 10-dic, PR #197). El
arquitecto ya la fusionó en la rama (`2bd79457`, merge normal sin conflictos; `composer.json`/`composer.lock` sin cambios
respecto de `aea190a3`, no hace falta `composer install`). Entre `sellar` y la construcción el arquitecto corre
`printf '%s\n' eece4594c6ce0ffb120c2993b63fdb2bb668818e > ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r7/base.txt`;
la Tarea 0 lo comprueba. Así `revisar` ve exactamente el diff del PR.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic sobre `2bd79457`)

- `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php:28`:
  `return '/gob-(escudo|bar|footer|stripe)\b|--hf-gob-|logo-'.$c.'|escudo municipal|'.$c.'/i';`
  El docblock (`:13-14`) y el título del caso lento (`:113`) prometen bloquear «las clases `gob-*`», pero el patrón solo
  admite cuatro nombres exactos seguidos de límite de palabra. Medido con `php -r` contra el patrón viejo y el nuevo
  (`/\bgob-[a-z0-9_-]+|…/i`), columnas viejo/nuevo:
  `gob-bar__brand` 0/1 · `gob-footer_links` 0/1 · `gob-topbar` 0/1 · `gob-nav` 0/1 · `gob-stripe2` 0/1 ·
  `.fi-logo` 0/0 · `.logob-x` 0/0 · `hf-topbar` 0/0 · `gob- suelto` 0/0 · `.gob-escudo` 1/1 · `gob-bar` 1/1 ·
  `var(--hf-gob-rojo)` 1/1. El `_` es carácter de palabra, así que `\b` falla en las variantes BEM.
- Pint sobre la copia de aceptación, medido antes de sellar: `./vendor/bin/pint --test <copia>` → `passed`, exit 0.
- El patrón de imágenes (`:33`, `(escudo|<comuna>|gob-)[^\/]*\.(png|…)$`) ya admite cualquier `gob-`: no se toca.
- **Falsos positivos con el patrón nuevo: ninguno.** `git -c core.fsmonitor=false grep -n -i -P '\bgob-[a-z0-9_-]+' -- . ':!.superpowers'`
  sobre `2bd79457` da solo `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php:89-91` (los fixtures del
  segundo caso), y `git grep -i 'gob-'` no encuentra ningún otro archivo del repo con `gob-` en ningún sentido.
  `tests/Generador` no viaja (`generador/Operaciones/Exclusiones.php:100`, `['excluir', 'tests/Generador']`), así que
  el primer caso no se marca a sí mismo.
- El caso lento (generar un proyecto real con `bin/scaffold new … --no-up --no-git --no-assets`) corre en local:
  medido el 10-dic **con el patrón viejo**, `--group lento` → exit 0 en 1,4 s (1 aviso: el `.env` ausente del bootstrap,
  ver r5). Con el patrón nuevo, medido antes de sellar r7 sin tocar el repo: `bin/scaffold new 'Sin Herencia' <scratch> --shared=hefesto --port=8961 --no-up --no-git --no-assets` con `PATH` vacío (exit 0) y el patrón nuevo aplicado con `php -r` a los 786 archivos generados (mismas reglas que `restosDeIdentidadMunicipal()`: salta datos de comunas, binarios y >2 MB) → **0 hallazgos**. El quinto comando de 1b lo comprueba con el test. También corre en la CI
  (`.github/workflows/ci.yml`, suite Pest completa con el grupo lento).
- **Regla:** ningún texto que viaje (incluido `CHANGELOG.md`, que `Exclusiones::delArbolBase()` no excluye) puede
  contener `gob-` seguido de letra, dígito, `_` o `-`. Por eso la viñeta del CHANGELOG (1b) no nombra clases concretas:
  `gob-*` no coincide porque `*` no está en `[a-z0-9_-]`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: cambiar una expresión regular de un test y sumar casos.

## Reglas para el constructor

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo se tocan `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` y `CHANGELOG.md`. Prohibido editar
  `verificacion.txt`, el plan o la copia de aceptación. Sin Docker, sin `--no-verify`, sin `*_OMITIR`, sin subir
  `CARGA_MAX*`, sin push, sin merge, sin `reset`.
- Toda verificación con `bash $S/verificar.sh calidad-sin-herencia-muni-r7 <N|final> [--rojo] '<cmd>'`, en serie.
- Commit con `git commit --only -m "…" -- <rutas>` (el `-m` antes de `--`), mensaje en español, sin atribución a IA.
- Si un comando falla de forma no prevista: `bloqueo.md` en `.superpowers/minimax/calidad-sin-herencia-muni-r7/` con
  la salida literal y parar.

## Tarea 0: la base de revisión es origin/develop

**Verificación** (en serie, todas exit 0):
```
bash $S/verificar.sh calidad-sin-herencia-muni-r7 0 'test "$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r7/base.txt)" = eece4594c6ce0ffb120c2993b63fdb2bb668818e'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 0 'git merge-base --is-ancestor eece4594c6ce0ffb120c2993b63fdb2bb668818e HEAD'
```
**Commit**: no hay.

## Tarea 1: el detector atrapa cualquier clase `gob-*` sin falsos positivos

**Tests de aceptación** (copia completa y final del archivo en
`.superpowers/minimax/calidad-sin-herencia-muni-r7/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`,
sha256 `27691add91f0958caeb622fd1ff3c3676939b15f3af2caef47c7e2c53b1503e1`). Respecto del archivo actual trae exactamente dos cambios:
1. Dos casos nuevos, después de «el detector encuentra cada forma de identidad municipal…» y antes del caso lento:
   - «el detector atrapa cualquier clase gob-*, también las variantes BEM y las que no son de la barra», dataset de 5
     líneas (`gob-bar__brand`, `gob-footer_links`, `gob-topbar`, `gob-nav`, `gob-stripe2`): exige `preg_match(...) === 1`.
     Con el patrón viejo los 5 están en rojo (medido, Diagnóstico).
   - «el detector no marca lo que solo se parece a una clase gob-*», dataset de 4 líneas (`.fi-logo`, `.logob-x`,
     `hf-topbar`, `gob- suelto`): exige `0`. Guarda contra falsos positivos del patrón nuevo.
2. `:28` pasa a `return '/\bgob-[a-z0-9_-]+|--hf-gob-|logo-'.$c.'|escudo municipal|'.$c.'/i';`.

Pasos:
a. **Rojo**: el constructor de r6 ya insertó los dos casos nuevos sin commit (`calidad-sin-herencia-muni-r6/bloqueo.md`).
   Si `git diff --quiet -- tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` sale 0 (no están), insertar
   las líneas 113-130 de la copia de aceptación, más una línea en blanco, entre la línea 111 (`});`) y la 113 (caso
   lento) del archivo de `tests/`; no tocar `:28`. Luego correr, en serie:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 'diff <(sed 28d .superpowers/minimax/calidad-sin-herencia-muni-r7/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php) <(sed 28d tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php) && ! grep -qF "gob-[a-z0-9_-]+" tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
```
   (el archivo difiere de la copia solo en `:28`, que sigue siendo el patrón viejo). Y luego, en serie:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 --rojo 'timeout 1800 ~/bin/carga-segura sinmuni-r7-rojo -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --filter "atrapa cualquier clase"'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r7-rojo-causa -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --filter "atrapa cualquier clase" --colors=never 2>&1); printf "%s\n" "$out" | tail -5; grep -qE "Tests: +5 failed" <<<"$out" && ! grep -q "passed" <<<"$out"'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r7-rojo-neg -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --filter "solo se parece" --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -5; test "$rc" -eq 0 && grep -qE "Tests: .*\(4 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
```
   Pest 4 cuenta como `warnings` los casos que pasan con el aviso del `.env` ausente (`tests/TestCase.php:11`, ver
   Diagnóstico), así que el tercero exige exit 0 de Pest, `(4 assertions)` en la línea `Tests:` y ningún `failed`, no
   la palabra `passed` (error del plan de r6). El primero debe fallar; el segundo prueba que la causa son exactamente los 5 casos del dataset (no un error de
   sintaxis ni un filtro vacío); el tercero, que los 4 casos de no-falso-positivo ya pasan con el patrón viejo.
b. **Verde**: cambiar `:28` (punto 2); el archivo queda idéntico a la copia de aceptación. En `CHANGELOG.md`, en la
   entrada existente «### Corregido: el árbol común del scaffold ya no lleva identidad de otra entidad», después de la
   viñeta de `UnProyectoHefestoNoArrastraIdentidadMuniTest`, agregar exactamente estas dos líneas (la segunda con dos
   espacios de sangría; el `gob-*` va entre backticks en el archivo):

       - Su detector atrapa cualquier clase con el prefijo `gob-*`, también las variantes BEM y las que no son de la barra:
         antes solo reconocía cuatro nombres exactos y esas se le escapaban.

   Luego, en serie, exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 '! grep -niP "\bgob-[a-z0-9_-]+" CHANGELOG.md'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 'diff -q .superpowers/minimax/calidad-sin-herencia-muni-r7/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 './vendor/bin/pint --test tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r7-t1 -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -5; test "$rc" -eq 0 && grep -qE "Tests: .*\(14 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r7-lento -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --group lento --colors=never 2>&1); rc=$?; printf "%s\n" "$out" | tail -40; test "$rc" -eq 0 && grep -qE "Tests: .*\(4 assertions\)" <<<"$out" && ! grep -q "failed" <<<"$out"'
```
   El cuarto y el quinto exigen exit 0, el conteo exacto de aserciones (14 = 2 + 3 de los dos primeros casos + 5 + 4
   de los datasets; 4 del caso lento, medido en la sonda de r6) y ningún `failed`. El cuarto prueba que el árbol del scaffold que viaja sigue sin hallazgos con el patrón nuevo (primer caso) y que
   el detector sigue dando exactamente 5 hallazgos en los fixtures (segundo caso) y que la viñeta nueva del CHANGELOG no se marca. El quinto genera un proyecto
   Hefesto real y exige cero hallazgos con el patrón nuevo: es la prueba de que no hay falsos positivos en lo generado.
   Cualquier salida distinta de 0 del quinto (lento), sea por hallazgos, por timeout o por fallo del generador, va a
   `bloqueo.md` con las últimas 40 líneas y se para; no se reintenta con otra cadena y no se toca el patrón.
**Commit**: `git commit --only -m "El detector de identidad municipal atrapa cualquier clase gob-*, no solo cuatro nombres" -- tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php CHANGELOG.md`.

## Tarea final

En serie, todas exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r7 final './vendor/bin/pint --test tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 final 'test "$(git diff --name-only eece4594c6ce0ffb120c2993b63fdb2bb668818e HEAD | LC_ALL=C sort | paste -sd" ")" = ".claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md CHANGELOG.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php"'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 final 'git -c core.fsmonitor=false grep -n -i -P "\bgob-[a-z0-9_-]+|--hf-gob-" -- . ":!tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php" ":!.superpowers" ":!docs/superpowers"; test $? -eq 1'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 final 'red-team-fuzzer --base eece4594c6ce0ffb120c2993b63fdb2bb668818e .'
bash $S/verificar.sh calidad-sin-herencia-muni-r7 final 'universal-pattern-detector --with-semgrep .'
```
El tercero pasa solo si git grep sale 1 (sin coincidencias en el repo fuera del test). Limitación del sexto: solo lee
`.php/.ts/.js/.py/.go/.rs` fuera de `tests/`; este diff no toca ninguno, su exit 0 no prueba nada sobre el diff.
PHPStan nivel 8 y la suite completa corren en GitHub (CI de #218).

## Publicación (coordinador, tras APROBADO de Opus)

Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Volver a correr `sellar` invalida toda
revisión previa (borra `revision-*.md` y `revisado-head.txt`): tras resellar, `revisar` es obligatorio antes del paso 1.

0. `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar calidad-sin-herencia-muni-r7`
   (decisión de César del 10-dic para esta tanda: revisión solo con Opus, aprobación definitiva; reemplaza la cadena
   copilot→codex del CLAUDE.md global para este carril). Comprobar en `consultas.log` que revisó opus.
1. `git fetch -q origin develop && test "$(git rev-parse origin/develop)" = eece4594c6ce0ffb120c2993b63fdb2bb668818e`;
   si sale distinto de 0 (develop avanzó), r7 no se publica: `bloqueo.md` en `.superpowers/minimax/calidad-sin-herencia-muni-r7/` y ronda r8 (slug `calidad-sin-herencia-muni-r8`) con base nueva (merge normal de
   develop; si choca en `CHANGELOG.md`, conservar todas las entradas). Luego `SHA=$(git rev-parse HEAD)` y
   `test "$SHA" = "$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r7/revisado-head.txt)" && test -z "$(git status --porcelain --untracked-files=no)"`;
   si sale distinto de 0, `bloqueo.md` y parar. Luego `git push origin feature/calidad-sin-herencia-muni-20261201:feature/calidad-sin-herencia-muni-20261201`.
Al inicio de los pasos 2, 4 y 5, literalmente (si alguno sale ≠ 0: `bloqueo.md` y parar):
```
export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
SHA=$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r7/revisado-head.txt)
test -n "$SHA" && test "$SHA" = "$(git rev-parse HEAD)"
```
2. `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$SHA"` (exit 0).
3. El coordinador corre `/code-review high` sobre `eece4594c6ce0ffb120c2993b63fdb2bb668818e..$SHA`. Con un hallazgo de
   correctitud: `bloqueo.md` y no se fusiona. `/simplify` no se corre: el contenido del test queda fijado por la copia
   de aceptación (cualquier simplificación va en un plan nuevo). `/security-review` no aplica (sin auth, datos ni CSP).
4. `gh pr view 218 -R Hefesto-spa/hefesto-scaffold --json headRefOid,mergeStateStatus`: `headRefOid` = `$SHA` y
   `mergeStateStatus` = `CLEAN`. Si sale `UNKNOWN`, reintentar hasta 5 veces con 30 s entre intentos. Si el valor final
   no es `CLEAN`: no fusionar; `gh pr view 218 -R Hefesto-spa/hefesto-scaffold --json reviewDecision,statusCheckRollup`
   y poner las dos salidas literales en `bloqueo.md`; prohibido `--admin`.
5. `test -n "$SHA" && gh pr merge 218 -R Hefesto-spa/hefesto-scaffold --merge --match-head-commit "$SHA"` (sin borrar la rama). Si sale
   distinto de 0: `bloqueo.md` con la salida literal y parar.
6. Solo si el paso 5 salió 0: informe corto en `~/Dev/reports/personal/hefesto-scaffold-calidad-sin-herencia-muni-r7.md`
   y `avisar-telegram "hefesto-scaffold: calidad-sin-herencia-muni-r7 aprobado"`.

## Fuera de alcance

- Las skills del diff (`.claude/skills/*/SKILL.md`), `patronImagenMunicipal()` (`:31-34`), la rama `feature/a0-entidad-muni`,
  la capa `archivos-muni`, release a main y tags.
- Cambiar el nombre de la comuna a otra codificación o tocar `SinNombresDeOtraEntidadTest`.

## Diferencia con r6

r6 se detuvo en la Tarea 1a (`calidad-sin-herencia-muni-r6/bloqueo.md`): el tercer comando exigía `Tests: +4 passed`,
pero sin `.env` Pest informa `4 warnings (4 assertions)` con exit 0. r7 exige exit 0 + `(4 assertions)` + sin `failed`,
y parte del árbol que dejó r6 (casos insertados sin commit; se comprueba con el primer comando de 1a). Los demás
comandos que leen `Tests:` buscan `failed` (rojo de 5 casos), que no se ve afectado. Nada más cambia.

## Diferencia con r5

r5 solo registró evidencia y quedó bloqueado por `/code-review high`: el patrón de `:28` no cumplía lo que promete el
docblock. r6 cambia el patrón, suma 9 casos (5 rojos con el patrón viejo, 4 de no-falso-positivo), corre el caso lento
en local y suma una viñeta al CHANGELOG. Base nueva `eece4594` (develop avanzó 114 commits; merge `2bd79457` sin conflictos).

## Crítica opus ronda 1 (10-dic): resolución

1. Viñeta del CHANGELOG con nombres de clase que el patrón nuevo atrapa: aplicado (texto sin clases concretas, regla
   escrita en el Diagnóstico y `! grep -nP` sobre `CHANGELOG.md` en 1b).
2. CHANGELOG antes de las verificaciones: aplicado (se escribe en 1b antes de correr los tests).
3. Causa del rojo: aplicado (segundo comando de 1a exige `5 failed` y ningún `passed`).
4. Develop avanzado en la publicación: aplicado: base `eece4594…`; r7 parte del árbol sin commit de r6 (los casos insertados), comprobado con el primer comando de 1a; la evidencia de r6 no se reutiliza. Si develop avanza otra vez, ronda r8.
5. Falsos positivos en lo generado: reescrito como pendiente de medir con el patrón nuevo; hallazgo real → `bloqueo.md`.

## Crítica opus ronda 2 (10-dic): resolución

1. Caso negativo y conteo exacto: aplicado: `Tests: +5 failed` sin `passed` para el rojo; para el negativo, exit 0 de Pest, `(4 assertions)` en la línea `Tests:` y ningún `failed` (r7, ver Diferencia con r6).
2. Pint: medido sobre la copia (exit 0, Diagnóstico) y agregado en 1b antes del commit.
3. Publicación: reescrita con los pasos literales de r5 (base `eece4594…`, `ARQUITECTO_CADENA=claude`, `revisado-head.txt`,
   `CLEAN` con `-R`, aviso de resellado); fuera `behind_by` (lo reemplaza el `test` de `origin/develop`).
4. `/simplify` y `/security-review`: decisión explícita en el paso 3.
5. 1a: líneas exactas de inserción.
6. Caso lento: cualquier salida ≠ 0 → `bloqueo.md` con 40 líneas, sin reintento.

## Crítica opus r7 ronda 1 (10-dic): resolución

1. Ronda siguiente nombrada r8 en Publicación paso 1. 2. Resolución de ronda 2 alineada con el criterio vigente.
3. Resolución de ronda 1 punto 4 reescrita.

## Crítica opus r7 ronda 2 (10-dic): resolución

1. `$SHA`/`$S` se recalculan al inicio de los pasos 2, 4 y 5 desde `revisado-head.txt`; merge encadenado a `test -n "$SHA"`.
2. Verdes de 1b con conteo exacto de aserciones (14 y 4) y sin `failed`.

## Crítica opus r7 ronda 3 (10-dic): resolución

1. `-m` antes de `--` en el commit y en la regla. 2. `grep -niP` en el chequeo del CHANGELOG.
3. Caso lento medido con el patrón nuevo antes de sellar (0 hallazgos en 786 archivos, Diagnóstico).
4. Comprobación literal con `grep -qF`.

PLAN_LISTO
