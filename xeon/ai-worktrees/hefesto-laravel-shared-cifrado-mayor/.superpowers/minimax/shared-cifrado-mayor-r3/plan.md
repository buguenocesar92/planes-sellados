# Plan r3 de shared-cifrado-mayor: verificación local completa después de la fusión, con el comando de Pest corregido

Repo: hefesto-laravel-shared. Worktree: `/home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor`. Rama:
`feature/cifrado-mayor-falla-cerrado` (PR #21 → `develop`). HEAD al escribir este plan: `504a5a3` (merge de
`origin/develop` = `e2fdee6`, que trae el job «CI listo» del PR #27, sobre `7f48d90`, la Tarea 1 del r2).

Este plan continúa `shared-cifrado-mayor-r2`, que no se toca. Si `verificacion.txt` de ESTE slug tiene un bloque
`VERIFICAR inicio` sin su `fin`, no lo toques: escribe `bloqueo.md` con la línea y PARA.

## Zona sensible: sí (cifrado)

El PR es de cifrado. Este plan **no cambia ningún archivo seguido**: solo corre verificaciones. Lo construye Sonnet;
lo revisa Opus (`ARQUITECTO_CADENA=claude`, instrucción de César del 10-dic para esta tanda); el merge queda
pendiente de confirmación de otra casa.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10):

1. **La Tarea 1 del r2 está commiteada pero sin verde.** `git -C <ruta> show --stat 7f48d90` → solo `README.md` y
   `docs/privacidad/modulo.md`. En `.superpowers/minimax/shared-cifrado-mayor-r2/verificacion.txt:4-6` su único bloque
   no rojo imprime `OK` pero cierra `exit=1` (el comando comparaba `HEAD^`, que ya no era `c81c193`). El r3 rehace esa
   verificación en el paso 0 de la Tarea 1, contra `7f48d90` y no contra `HEAD` (medido el 10-dic: `check-t1.sh` → OK,
   `7f48d90^` = `c81c193`).
2. **La Tarea 2 del r2 se bloqueó por un defecto del plan, no del código.**
   `.superpowers/minimax/shared-cifrado-mayor-r2/bloqueo.md`: Pest pasó limpio («778 passed (2006 assertions)», sin
   failed/skipped/incomplete/risky), pero el log trae secuencias ANSI de color entre `Tests:` y `778 passed`, así que
   `grep -Eq "Tests: +[0-9]+ passed"` no calzó y el comando salió 1. Los pasos 2-6 (PHPStan, Pint, `composer audit`,
   `red-team-fuzzer`, `universal-pattern-detector`) no corrieron.
3. **La rama volvió a fusionar develop.** `504a5a3` trae `e2fdee6` (PR #27: `.github/workflows/ci.yml` con el job
   agregador «CI listo» y una entrada `### Cambiado` en `CHANGELOG.md`). El único conflicto fue `CHANGELOG.md`
   (`[Sin publicar]`), resuelto por el arquitecto conservando ambos bloques. Ningún archivo de `src/` ni `tests/` cambió
   en esa fusión: `git diff --stat 7f48d90 504a5a3` → `.github/workflows/ci.yml` y `CHANGELOG.md`.
4. **Corrección del comando:** Pest 4 (`composer.json:34`) acepta `--colors=never`; además se exporta `NO_COLOR=1` y
   el log se limpia de ANSI con `sed` antes del `grep`. La aserción sigue siendo la misma del r2
   (sale 0 solo si Pest sale 0, el resumen dice `Tests: N passed` y no hay failed/skipped/incomplete/risky).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: no hay código, solo verificaciones.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada comando se registra con
  `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 <1|final> '<comando>'`.
  No uses `cd` (un hook lo bloquea); usa `git -C` y `env -C`.
- No hay tests nuevos ni rojos: este plan no cambia comportamiento. No se registra `--rojo`.
- No hay commits: el plan no cambia archivos seguidos. Al terminar, `git -C <ruta> status --short` debe salir
  vacío: `composer.lock`, `pest.log` y `.superpowers/` están en `.gitignore` (lo comprueba el paso 6).
- Prohibido: Docker, subir `CARGA_MAX`, editar `verificacion.txt` a mano, `git reset --hard`, borrar ramas o worktrees,
  push, PR, merge, `--no-verify`, variables `*_OMITIR`, SKIP_PREPUSH, tocar `src/`, `tests/`, `CHANGELOG.md`,
  `UPGRADING.md`, `README.md`, `docs/` o workflows.
- Si cualquier comando sale distinto de 0: **no se corrige nada**. Se escribe
  `.superpowers/minimax/shared-cifrado-mayor-r3/bloqueo.md` con el comando, el código de salida y las últimas 30
  líneas (para los escáneres, además cada hallazgo con archivo:línea y si el archivo aparece en
  `git diff --name-only e2fdee6...HEAD`), y se PARA. Decide el arquitecto.
- Si un paso del plan es contradictorio o imposible, parar y reportarlo en `bloqueo.md`.

## Tarea 1: verificación local completa sobre `504a5a3`

**Pasos** (en orden; cada uno debe salir 0):

0. Rehace el verde de la Tarea 1 del r2 y verifica el diagnóstico 3 (la fusión no tocó `src/` ni `tests/`):
   `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 'bash .superpowers/minimax/shared-cifrado-mayor-r2/check-t1.sh && test "$(git rev-parse 7f48d90^)" = "$(git rev-parse c81c193)" && test "$(git diff --name-only c81c193 7f48d90 | LC_ALL=C sort | tr "\n" " ")" = "README.md docs/privacidad/modulo.md " && test "$(git diff --name-only 7f48d90 504a5a3 | LC_ALL=C sort | tr "\n" " ")" = ".github/workflows/ci.yml CHANGELOG.md "'`
1. Dependencias al día (el lock está en `.gitignore`; la CI resuelve sin lock):
   `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 '~/bin/carga-segura cifrado-r3-composer -- composer update --no-interaction --no-progress --prefer-dist'`
   y luego `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 'test -f composer.lock'`.
   Si `composer update` da 401/404 de un paquete: `bloqueo.md` con paquete y error, y PARA.
2. Suite SQLite sin color (salvo los archivos solo-MariaDB/PostgreSQL):
   `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 'set -o pipefail; L=.superpowers/minimax/shared-cifrado-mayor-r3/pest.log; NO_COLOR=1 ~/bin/carga-segura cifrado-r3-pest -- vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped $(find tests -name "*Test.php" | grep -vE "EnMariaDb|EnPostgres" | sort) 2>&1 | sed -E "s/\x1b\[[0-9;?]*[A-Za-z]//g; s/\x1b\][^\x07]*\x07//g" | tee "$L" && grep -Eq "Tests: +[0-9]+ passed" "$L" && ! grep -E "^ *Tests:" "$L" | grep -Eqi "(failed|skipped|incomplete|risky|todo|warning|deprecated|notice)" && awk "/Tests: +[0-9]+ passed/{for(i=1;i<=NF;i++) if(\$(i+1)==\"passed\"){n=\$i}} END{exit !(n==778)}" "$L"'`
   - Criterio: sale 0, lo que exige exactamente `778 passed` (medido en r2; la fusión no tocó `tests/` ni `src/`,
     diagnóstico 3) y 0 skipped. Cualquier otro número va a `bloqueo.md` junto con la salida de `composer show --direct --locked`, para que el
     arquitecto distinga una deriva de dependencias (la CI y este paso resuelven sin lock fijo) de un test perdido. Se esperan 0 skipped (los `markTestSkipped` condicionales de `LockSincronizadoTest.php:25`, los de `symlink()`, el de root y
     los de `hayMariaDb()` no se cumplen en este host, igual que en r2). Un skip que aparezca va a `bloqueo.md`.
3. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 '~/bin/carga-segura cifrado-r3-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
   (sin rutas: usa `phpstan.neon`, nivel del repo, igual que `ci.yml`).
4. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 'vendor/bin/pint --test'`
5. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 'composer audit --no-dev --format=plain'`
6. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 1 'test -z "$(git status --porcelain)" && test "$(git rev-parse HEAD)" = "$(git rev-parse 504a5a3)"'`
   (ningún archivo seguido cambió ni hay archivos nuevos sin ignorar, y HEAD sigue en `504a5a3`).

**Tests de aceptación:** no hay tests nuevos. La aceptación se toma SOLO de los bloques de `verificacion.txt` (no de
`pest.log`, que es un auxiliar y se sobreescribe): hay exactamente 8 bloques `fin tarea=1`, los 8 con `exit=0`, cada uno de un comando distinto del plan, y
ninguno con salida distinta de 0 (un reintento tras un bloqueo no está permitido en este slug: va a un r4).

**Verificación** (correr con `bash -c` para que un `exit` no cierre la shell del constructor; sale 0):

```
bash -c 'V=.superpowers/minimax/shared-cifrado-mayor-r3/verificacion.txt
test "$(grep -c "^### VERIFICAR fin tarea=1 " $V)" = 8 || exit 1
test "$(grep -c "^### VERIFICAR fin tarea=1 rojo=0 exit=0$" $V)" = 8 || exit 1
! grep -Eq "^### VERIFICAR fin tarea=1 .*exit=[1-9]" $V || exit 1
for p in "shared-cifrado-mayor-r2/check-t1.sh" "composer update --no-interaction --no-progress --prefer-dist" "cmd=test -f composer.lock" "vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped" "vendor/bin/phpstan analyse --memory-limit=1G --no-progress" "vendor/bin/pint --test" "composer audit --no-dev --format=plain" "test -z"; do
  test "$(grep -F "### VERIFICAR inicio tarea=1 rojo=0 cmd=" $V | grep -cF -- "$p")" = 1 || { echo "falta o repetido: $p"; exit 1; }
done'
```

**Commit:** ninguno (no cambia archivos seguidos).

## Tarea final

1. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 final '~/bin/carga-segura cifrado-r3-rtf -- red-team-fuzzer .'` → 0.
2. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 final '~/bin/carga-segura cifrado-r3-upd -- universal-pattern-detector --with-semgrep .'` → 0.
3. `env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 final 'test -z "$(git status --porcelain)" && test "$(git rev-parse HEAD)" = "$(git rev-parse 504a5a3)"'` → 0
   (los escáneres no dejaron archivos sin ignorar y HEAD sigue en `504a5a3`).

Verificación de la Tarea final (constructor, antes de devolver; sale 0). No fija un total exacto, para que siga
siendo cierta cuando el arquitecto sume su bloque de evidencia remota:

```
bash -c 'V=.superpowers/minimax/shared-cifrado-mayor-r3/verificacion.txt
test "$(grep -c "^### VERIFICAR fin tarea=final " $V)" = "$(grep -c "^### VERIFICAR fin tarea=final rojo=0 exit=0$" $V)" || exit 1
test "$(grep -c "^### VERIFICAR fin tarea=final rojo=0 exit=0$" $V)" -ge 3 || exit 1
for p in "red-team-fuzzer ." "universal-pattern-detector --with-semgrep ." "test -z"; do
  test "$(grep -F "### VERIFICAR inicio tarea=final rojo=0 cmd=" $V | grep -cF -- "$p")" = 1 || exit 1
done'
```

Verificación del arquitecto (después de su bloque `evidencia-estricta.sh`, antes de `revisar`; sale 0):

```
bash -c 'V=.superpowers/minimax/shared-cifrado-mayor-r3/verificacion.txt
test "$(grep -c "^### VERIFICAR fin tarea=final " $V)" = 4 || exit 1
test "$(grep -c "^### VERIFICAR fin tarea=final rojo=0 exit=0$" $V)" = 4 || exit 1
for p in "red-team-fuzzer ." "universal-pattern-detector --with-semgrep ." "test -z" "evidencia-estricta.sh"; do
  test "$(grep -F "### VERIFICAR inicio tarea=final rojo=0 cmd=" $V | grep -cF -- "$p")" = 1 || exit 1
done'
```

Escáneres y `vendor/` (objeción 6 de la crítica, comprobado por el arquitecto): `red-team-fuzzer` y
`universal-pattern-detector` están en `/usr/local/bin` y ya corrieron sobre `.` con `vendor/` resuelto en este mismo
worktree (slug `shared-cifrado-mayor`, bloques `final` con `exit=0`). Si aun así un hallazgo alto cae en un archivo
que está solo en `vendor/`, va a `bloqueo.md` como «ajeno al diff» y decide el arquitecto; no se corrige nada.

Lo remoto lo corre el ARQUITECTO (su bloque `final` de evidencia se suma después: 4 bloques `final` al revisar), no el constructor: push al PR #21 y
`env -C /home/cesar/ai-worktrees/hefesto-laravel-shared-cifrado-mayor bash $S/verificar.sh shared-cifrado-mayor-r3 final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared 21 "CI listo" "Pint + PHPStan + Pest" "Pest sobre MariaDB" "Pest sobre PostgreSQL"'`
→ 0, corrido DESPUÉS de `gh pr checks 21 -R Hefesto-spa/hefesto-laravel-shared --watch` (el script no espera: un
check pendiente lo hace fallar). El script (el mismo del r2, plan r2 «Verificación final» paso 2) exige cada
nombre listado exactamente una vez y en `pass`, ningún otro check en fail o pending, y compara el `headRefOid` del PR con HEAD. Rutas absolutas dentro de las comillas: `$S`
no se exporta al `bash -c` de `verificar.sh`.
Si `evidencia-estricta.sh` sale distinto de 0 (un check aún `pending`, un 403 de la API), el arquitecto **no reintenta
en este slug** (la verificación del arquitecto exige exactamente 4 bloques `final` en `exit=0`): diagnostica y abre
`shared-cifrado-mayor-r4`, que solo repite el bloque remoto.
Luego `revisar` con `ARQUITECTO_CADENA=claude` (Opus). Sin merge: zona sensible, queda pendiente confirmación de otra
casa. Nota sobre la crítica (objeción 7): la cadena `copilot,…` del CLAUDE.md global la reemplazó para esta tanda la
instrucción de César del 10-dic («solo Claude Opus + modelos baratos»), que manda revisar solo con Claude; la
confirmación de otra casa queda pendiente y se reporta, no se hace aquí.

## Fuera de alcance

- Cualquier cambio de archivos seguidos (código, tests, docs, CHANGELOG, workflows).
- Corregir fallas: van a `bloqueo.md` y a un plan nuevo.
- Push, PR, merge, tags, release.
- Docker: no hace falta y no se permite.

## Crítica opus (10-dic): resolución

1. Conteo de bloques `final`: la verificación del constructor exige «todos en exit=0 y al menos 3»; la del arquitecto, exactamente 4 con `evidencia-estricta.sh` una vez.
2. Paso 3 nuevo de la Tarea final: árbol limpio y HEAD = `504a5a3` después de los escáneres.
3. Redacción: «Pest 4 (`composer.json:34`)», «debe salir vacío», sin la frase de la versión.

## Crítica opus (10-dic, segunda de esta sesión): resolución

1. Diagnóstico 1 corregido (el r2 dejó `exit=1`); paso 0 nuevo en la Tarea 1 que rehace ese verde contra `7f48d90`.
   Aceptación: 8 bloques `fin tarea=1` y `check-t1.sh` en la lista.
2. El último `test` del paso 0 verifica que la fusión solo tocó `ci.yml` y `CHANGELOG.md` (diagnóstico 3).
3. Regla explícita: `evidencia-estricta.sh` ≠ 0 → sin reintento en este slug, se abre un r4.
- Observación de los `PHP Warning` de `tests/Privacidad/SolicitudRechazadaTest.php`: no bloquea; queda para un plan aparte.

PLAN_LISTO
