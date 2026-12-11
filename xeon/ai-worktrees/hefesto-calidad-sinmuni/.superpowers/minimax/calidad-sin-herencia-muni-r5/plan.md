# calidad-sin-herencia-muni-r5: evidencia completa del PR #218 sobre develop 4939fe2a (sin cambios de código)

Ronda nueva del slug `calidad-sin-herencia-muni` (r2 no se construyó: `calidad-sin-herencia-muni-r2/bloqueo.md`, develop avanzó a `f61ce626`; r2 no se toca). Rama
`feature/calidad-sin-herencia-muni-20261201`, worktree `/home/cesar/ai-worktrees/hefesto-calidad-sinmuni`; todo comando
se corre desde esa raíz. PR #218 abierta a develop.

**Base de revisión de r5: `4939fe2a89a2cf4f93a60abfaa88b66748796ef7`** (`origin/develop` al 10-dic tras el PR #263, Laravel 13.46; ya fusionado en la rama por el arquitecto con `aea190a3`, merge normal sin conflictos, y `composer install` corrido). `sellar`
fija la base en HEAD; el arquitecto, entre `sellar` y la construcción, corre
`printf '%s\n' 4939fe2a89a2cf4f93a60abfaa88b66748796ef7 > ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r5/base.txt`,
y la Tarea 0 lo comprueba. Verificado: `revisar` lee la base de `$STATE/base.txt` (`claude-arquitecto.sh:1138`), no de
un hash sellado; `sellar` es el único que la escribe (`:732`). Así el diff revisado es exactamente el del PR: 4 archivos.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic)

- `git diff --stat origin/develop HEAD`: `.claude/skills/blade-livewire-design/SKILL.md` (+/-9),
  `.claude/skills/inertia-react-design/SKILL.md` (+/-2), `CHANGELOG.md` (+7),
  `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php` (+141). El cambio de `AegisFactoryTest.php:10` de
  r1 ya no aparece en el diff: develop trae el mismo contenido.
- PR #218: CI verde en `1f80999a` (13 checks success/skipped) pero `mergeStateStatus=BEHIND`. El coordinador fusionó
  `origin/develop` en la rama (`aea190a3`, merge limpio, sin conflictos) y lo empuja tras la revisión.
- `revision-1.md` de `calidad-sin-herencia-muni` (compuertas mecánicas, CAMBIOS):
  1. «Falta red-team-fuzzer con salida 0» y 2. «Falta universal-pattern-detector con salida 0» → Tarea final.
- El slug anterior no tiene `verificacion.espejo`: anexarle evidencia dejaría un espejo parcial que no coincide byte a
  byte. La evidencia se rehace completa en este slug r5 (rojo de r1 ya registrado en el slug anterior, exit=1).

- Medido por el arquitecto antes de sellar: `git -c core.fsmonitor=false grep -n -i -E "gob-(escudo|bar|footer|stripe)|--hf-gob-" -- . ":!docs/superpowers" ":!tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php" ":!.superpowers"`
  → sin coincidencias, exit 1, en todo el repo (no solo lo que viaja).
- Los `!` y «2 warnings» del test (r1, `verificacion.txt:80-87`): con `--display-warnings` el aviso es
  `file_get_contents(<worktree>/.env): Failed to open stream` desde `vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73`
  vía `tests/TestCase.php:11`: es el bootstrap de Laravel sin archivo de entorno en el worktree, no la lectura de
  archivos del test. No se usa `--fail-on-warning` (fallaría por el entorno); en la CI de GitHub el aviso no aparece.

- Medido por el arquitecto el 10-dic: `red-team-fuzzer --help` línea 11: «--base BASE ref git contra la que se
  calcula el diff»; `red-team-fuzzer --base 4939fe2a89a2cf4f93a60abfaa88b66748796ef7 .` → exit 0 sobre el árbol actual.

- **Re-medido para r5 (10-dic, tras el merge `aea190a3`):** `git diff --name-only 4939fe2a HEAD` → los mismos 4 archivos;
  el `git grep` de identidad sale 1 (sin coincidencias); `red-team-fuzzer --base 4939fe2a… .` sale 0.
  `gh pr view 218`: `headRefOid` = `1f80999a` (la rama remota no tiene aún los merges de develop), `state` = OPEN.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: es documentación de skills y un test de regresión; aquí solo se registra evidencia.

## Reglas para el constructor

- Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Solo se registra evidencia: `bash $S/verificar.sh calidad-sin-herencia-muni-r5 <N|final> '<cmd>'`. Prohibido editar
  código, tests, skills, `CHANGELOG.md` o `verificacion.txt`. Sin Docker, sin `--no-verify`, sin `*_OMITIR`, sin subir
  `CARGA_MAX*`, sin push.
- Si un comando falla: `bloqueo.md` en `.superpowers/minimax/calidad-sin-herencia-muni-r5/` con la salida literal y parar.

## Tarea 0: la base de revisión es origin/develop y el diff revisado es el del PR

Regla del arquitecto: si vuelve a correr `sellar`, repite el `printf` de la base antes de construir. Volver a sellar
invalida toda revisión previa (`claude-arquitecto.sh:733-736` borra `revision-*.md` y `revisado-head.txt`): tras
resellar, `revisar` es obligatorio antes del paso 1 de Publicación.

**Verificación** (cada una por separado, en serie):
```
bash $S/verificar.sh calidad-sin-herencia-muni-r5 0 'test "$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r5/base.txt)" = 4939fe2a89a2cf4f93a60abfaa88b66748796ef7'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 0 'git merge-base --is-ancestor 4939fe2a89a2cf4f93a60abfaa88b66748796ef7 HEAD'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 0 'test "$(git diff --name-only 4939fe2a89a2cf4f93a60abfaa88b66748796ef7 HEAD | LC_ALL=C sort | paste -sd" ")" = ".claude/skills/blade-livewire-design/SKILL.md .claude/skills/inertia-react-design/SKILL.md CHANGELOG.md tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php"'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 0 'git fetch -q origin develop && test "$(git rev-parse origin/develop)" = 4939fe2a89a2cf4f93a60abfaa88b66748796ef7'
```
Si la última sale distinta de 0 (develop avanzó): `bloqueo.md` y parar; el arquitecto rehace el slug.
**Commit**: no hay.

## Tarea 1: el test de regresión en verde sobre el árbol fusionado

**Tests de aceptación** (regresión; el rojo quedó en el slug anterior, `verificacion.txt:33`, exit=1):
- `UnProyectoHefestoNoArrastraIdentidadMuniTest`: «el árbol del scaffold que viaja a todo proyecto no lleva identidad
  municipal» y «el detector encuentra cada forma de identidad municipal y respeta los datos de comunas» en verde.
- El rojo de r1 es de la versión con la comuna en claro; la actual la lleva en base64 (`comunaDeLaOtraEntidad()`,
  `:18-34`). Lo que prueba que la decodificación funciona es el **segundo caso** (`:85-111`): arma 7 archivos, entre
  ellos `README.md` con la comuna y `public/img/escudo-<comuna>.png`, y exige exactamente 5 hallazgos. Si
  `comunaDeLaOtraEntidad()` decodificara mal, ese caso daría 4 hallazgos (otra palabra: se pierde el README; la
  imagen sigue por `escudo`, `:33`) o 6 (cadena vacía: la alternativa vacía del patrón, `:28`, también marca
  `limpio.css` y falla `not->toContain('limpio.css')`, `:110`), y en ambos casos saldría en rojo: no es un verde
  trivial. El **primer caso** (`:71-83`) solo exige `[]` y daría verde aunque la decodificación fallara hacia otra
  palabra: la evidencia de la decodificación descansa únicamente en el segundo caso.
**Verificación**: `bash $S/verificar.sh calidad-sin-herencia-muni-r5 1 'timeout 3600 ~/bin/carga-segura sinmuni-r5-t1 -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento'` (exit 0).
**Commit**: no hay.

## Tarea final

Invocaciones literales, en serie (nunca en paralelo: `verificar.sh` sale 75 si hay otra en curso), todas exit 0:
```
bash $S/verificar.sh calidad-sin-herencia-muni-r5 final 'diff -q .superpowers/minimax/calidad-sin-herencia-muni-r5/aceptacion/UnProyectoHefestoNoArrastraIdentidadMuniTest.php tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 final './vendor/bin/pint --test tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 final 'git -c core.fsmonitor=false grep -n -i -E "gob-(escudo|bar|footer|stripe)|--hf-gob-" -- . ":!docs/superpowers" ":!tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php" ":!.superpowers"; test $? -eq 1'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 final 'red-team-fuzzer --base 4939fe2a89a2cf4f93a60abfaa88b66748796ef7 .'
bash $S/verificar.sh calidad-sin-herencia-muni-r5 final 'universal-pattern-detector --with-semgrep .'
```
El tercero pasa solo si git grep sale 1 (sin coincidencias); 0 o 128 quedan en rojo. Limitación de la evidencia del
quinto: solo lee `.php/.ts/.js/.py/.go/.rs` fuera de `tests/` y este diff no toca ninguno; exit 0 con 0 archivos del diff
analizados es lo esperado y no prueba nada sobre el diff.

Si el `timeout 3600` de la Tarea 1 se cumple: `bloqueo.md` y no se reintenta en este slug.
PHPStan nivel 8, `tests/Generador` completo, el test lento y la suite completa corren en GitHub sobre el PR (CI de #218), no en local.

## Publicación (coordinador, tras APROBADO)

Antes de todo: `export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

0. `revisar` con `ARQUITECTO_CADENA=claude` (decisión de César del 10-dic para esta tanda: crítica y revisión solo con
   Claude; reemplaza la cadena copilot→codex del CLAUDE.md global para este carril).
1. `git fetch -q origin develop && test "$(git rev-parse origin/develop)" = 4939fe2a89a2cf4f93a60abfaa88b66748796ef7`;
   si sale distinto de 0 (develop avanzó), `bloqueo.md` y parar sin push. Luego `SHA=$(git rev-parse HEAD)`; antes del push,
   `test "$SHA" = "$(cat ~/.local/state/minimax-arquitecto/hefesto-calidad-sinmuni-26b1174e8ac2/calidad-sin-herencia-muni-r5/revisado-head.txt)" && test -z "$(git status --porcelain --untracked-files=no)"`;
   si sale distinto de 0, `bloqueo.md` y parar. Luego `git push origin feature/calidad-sin-herencia-muni-20261201:feature/calidad-sin-herencia-muni-20261201`.
2. `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$SHA"` (exit 0).
2b. El coordinador (sesión Claude) corre `/code-review high` sobre `4939fe2a89a2cf4f93a60abfaa88b66748796ef7..$SHA`. Con
   un hallazgo de correctitud: `bloqueo.md` y no se fusiona. `/simplify` no se corre: aplica cambios de código y este
   slug no admite ninguno (cualquier simplificación va en un plan nuevo). `/security-review` no aplica (sin auth, datos ni CSP).
3. `gh pr view 218 -R Hefesto-spa/hefesto-scaffold --json headRefOid,mergeStateStatus`: `headRefOid` = `$SHA` y
   `mergeStateStatus` = `CLEAN`. Si sale `UNKNOWN`, reintentar la misma consulta hasta 5 veces con 30 s entre intentos.
   Solo un valor final distinto de `CLEAN` (`BEHIND`, `BLOCKED`, `DIRTY`, `UNSTABLE`) cuenta. Si no es `CLEAN`: no
   fusionar; correr `gh pr view 218 -R Hefesto-spa/hefesto-scaffold --json reviewDecision,statusCheckRollup` y poner
   en `bloqueo.md` las dos salidas literales (así se distingue aprobación faltante de check pendiente) y parar; prohibido
   `--admin` y prohibido volver a fusionar develop sin un plan nuevo.
4. `gh pr merge 218 -R Hefesto-spa/hefesto-scaffold --merge --match-head-commit "$SHA"` (sin borrar la rama). Si sale
   distinto de 0: `bloqueo.md` con la salida literal y parar; no hay informe de aprobado.
5. Solo si el paso 4 salió 0: informe corto en `~/Dev/reports/personal/hefesto-scaffold-calidad-sin-herencia-muni-r5.md`
   con el resultado real del merge y `avisar-telegram "hefesto-scaffold: calidad-sin-herencia-muni-r5 aprobado"`.

## Fuera de alcance

- La rama `feature/a0-entidad-muni`, la capa `archivos-muni`, renombrar «Escudo» en `ArquitecturaDelPanelTest`.
- Cambiar cualquier archivo del diff. Release a main y tags.
- `/simplify` (ver Publicación 2b). `/code-review high` sí se corre (paso 2b).

## Crítica opus (10-dic): resolución

1. Cadena de `revisar`: **falso positivo**. La regla copilot→codex del CLAUDE.md global quedó reemplazada para esta
   tanda por la decisión de César del 10-dic (crítica y revisión solo con Opus; Copilot sin cuota mensual desde el
   4-dic). Por eso «Publicación» paso 0 fija `ARQUITECTO_CADENA=claude`; con esa cadena no hacen falta
   `COPILOT_*` ni `CODEX_SIN_AISLAR`.
2. `mergeStateStatus=UNKNOWN`: aplicado (paso 3, hasta 5 reintentos de 30 s).
3. Publicado = revisado: aplicado (paso 1, `revisado-head.txt` + árbol limpio antes del push).
4. Observación sobre el nombre de la comuna en `CHANGELOG.md` (corregido en ronda 3): `CHANGELOG.md` **sí viaja**
   (`generador/Operaciones/Exclusiones.php` no lo excluye) y el test de la Tarea 1 lo recorre. Medido el 10-dic sin
   imprimir la palabra: `git grep -c -i -f <archivo con el nombre> -- CHANGELOG.md` → exit 1 (sin coincidencias). El
   texto actual no nombra la comuna, por eso la observación no aplica.
   Medido en r2: `git diff --name-only 8b0321ca HEAD` = los 4 archivos del diagnóstico.

## Crítica opus ronda 2 (10-dic): resolución

1. La copia de aceptación de r1 nombra la comuna en claro y el test actual la lleva en base64 (cambio posterior para
   cumplir `SinNombresDeOtraEntidadTest`, mismos patrones). El arquitecto copió el test actual a
   `.superpowers/minimax/calidad-sin-herencia-muni-r5/aceptacion/` (sha256 idéntico al de `tests/Generador/…`) y el
   `diff -q` apunta a esa copia.
2. Tarea 0: lista exacta de los 4 archivos, no solo el conteo.
3. Merge con `--match-head-commit "$SHA"`.
4. Orden: merge primero, informe y aviso después y solo si el merge salió 0.
5. `export S=…` al inicio de «Publicación».
6. Fuera el `pest tests/Generador` completo en local: lo cubre la CI de #218 (`ci-github.sh`, paso 2).

## Crítica opus ronda 3 (10-dic): resolución

1. Punto 4 reescrito: `CHANGELOG.md` viaja; medido sin coincidencias del nombre.
2. `--base` del fuzzer: falso positivo; `--help` y exit 0 medidos y citados en el Diagnóstico.
3. Tarea 1: el segundo caso es el que prueba la decodificación base64 (5 hallazgos exactos; con decodificación
   errónea darían 4 o 6, ver Tarea 1).
4. `/code-review high` agregado como paso 2b; `/simplify` excluido con motivo (slug sin cambios de código).
5. `BLOCKED`: se registran `reviewDecision` y `statusCheckRollup` en `bloqueo.md`.
6. Re-chequeo de `origin/develop` antes del push.
7. Advertencia de que resellar invalida revisiones.

## Crítica opus ronda 4 (10-dic): resolución

1. Cifra corregida (4 o 6 hallazgos, no 3) y aclarado que el primer caso no prueba la decodificación.

## Diferencia con r4

r4 fue APROBADO por Opus, CI 13/13 verde y `/code-review high` sin hallazgos, pero al fusionar la PR quedó `BEHIND`:
develop avanzó a `4939fe2a` (PR #262). El arquitecto fusionó ese develop (`aea190a3`, merge normal sin conflictos, `composer install`).
Solo cambian la base y el merge; el diff revisado sigue siendo de los mismos 4 archivos.

## Diferencia con r3

r3 se detuvo en la Tarea 0 (`calidad-sin-herencia-muni-r3/bloqueo.md`): la lista de archivos se ordenaba con `sort`
en `LANG=es_ES.UTF-8` y `CHANGELOG.md` quedaba antes que `.claude/…`. Aquí se ordena con `LC_ALL=C sort`. Nada más cambia.

## Diferencia con r2

Solo cambia la base (`8b0321ca` → `f61ce626`, PR #263 de Laravel 13.46), el merge (`8d388e27` → `aea190a3`) y el
nombre del slug. Las resoluciones de crítica de r2 se conservan porque el contenido revisado es el mismo.

PLAN_LISTO
