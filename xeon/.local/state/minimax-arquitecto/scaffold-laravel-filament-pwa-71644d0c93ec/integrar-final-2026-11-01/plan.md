Ya tengo lo necesario: estado de refs y reflogs, hooks efectivos, pin, comandos reales de CI/Makefile y los archivos del tope. Redacto el plan.

# Plan: dejar `bugfix/claude-correo-en-log-2026-10-29` lista para PR hacia `develop`

## Diagnóstico

**Dónde está la rama y dónde develop (leído de `.git`, sin ejecutar git: esta sesión no tiene shell).**

- `.git/HEAD:1` apunta a `refs/heads/bugfix/claude-correo-en-log-2026-10-29`; `.git/refs/heads/bugfix/claude-correo-en-log-2026-10-29:1` = `2b3cba0fb9b703707ed72528ba7b466fb4d0c5a1`.
- `.git/refs/remotes/origin/develop:1` = `27aa4dc84f3b72a9c635e992b90a100d1745d8ae` (último fetch registrado en `.git/FETCH_HEAD:1`).
- `.git/logs/refs/heads/bugfix/claude-correo-en-log-2026-10-29:1` dice `branch: Created from origin/develop` en `3ad02938…`; las 32 entradas siguientes (líneas 2 a 34) son `commit:` propios, ninguna `merge`. La base de bifurcación es `3ad02938`.
- `.git/logs/refs/remotes/origin/develop:109-112`: después de `3ad02938`, develop avanzó por fast-forward cuatro veces (`34b7481c` → `00b01e4b` → `c2d0772a` → `27aa4dc8`). **Conclusión: `origin/develop` NO está contenido en la rama; hay algo que integrar.** Qué archivos toca develop en ese tramo no se puede saber sin git: lo determina la Tarea 1 con `merge-tree` (simulación sin escribir).
- No hay fusión ni rebase en curso: no existen `.git/MERGE_HEAD` ni `.git/REBASE_HEAD` (Glob sobre `.git/` solo encontró `HEAD`, `ORIG_HEAD`, `packed-refs`, `FETCH_HEAD`). No hay `.git/refs/stash` ni `.git/worktrees/`.
- `.git/config:6`: `hooksPath = .githooks` → los hooks versionados SÍ corren en cada commit.

**Lo que la rama aporta y debe sobrevivir al merge (el "tope de recuperación").**

- `app/Filament/Pages/Auth/SolicitarRecuperacion.php:79-115` constantes `PREFIJO`, `SOLICITUDES_POR_HORA`, `VENTANA_EN_SEGUNDOS`, `CANDADO_EN_SEGUNDOS`, `PISO_EN_MICROSEGUNDOS`; `:129-131` Timebox; `:155-163` corte por `tooManyAttempts`; `:173` candado `Cache::lock(...)->get(...)`; `:187-191` decisión por el valor de `RateLimiter::hit()`; `:196-210` devolución del cupo y log sin correo; `:239-248` `devolverCupo`.
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php` (569 líneas) y `tests/Feature/TopeDeRecuperacionConcurrenteTest.php` (189 líneas, ocho procesos con `Concurrency::driver('process')`, Redis real).
- Commits de la rama que tocan además `Ingresar`, `HuellaDeCuenta`, `RegistrarAcceso`, la migración `2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php`, `docs/migraciones/2026-10-29-…sql.txt`, la notificación y el canal `CorreoSaneado` (reflog líneas 2-31). El CHANGELOG fue revertido en la rama (`.git/logs/...:22`, "revert: el CHANGELOG no forma parte del paquete"), así que un conflicto en `CHANGELOG.md` sería solo por el lado de develop.

**Pin del escáner.**

- `.githooks/strix-guard.sha256:1` ya contiene `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` en el árbol de trabajo (y `git status` del arranque estaba limpio, así que HEAD también lo tiene). `.githooks/pre-push:94-110` lo lee y bloquea el push si no coincide con el binario. Si develop trae otro valor, el merge lo pondrá en conflicto o lo pisará: la Tarea 3 lo fija.

**Hooks que van a correr en el commit del merge (no se saltan: nunca `--no-verify`).**

- `.githooks/pre-commit:4-14` bloquea commits en `main|master|develop` (no aplica: estamos en `bugfix/*`); `:21-30` rechaza nombres sensibles en staging, con `.env.example` permitido explícitamente (`:26`).
- `.githooks/pre-commit:15-16` delega en `.githooks/pre-commit.xeon-original`: gitleaks sobre lo staged (`:18-32`), **Pint sobre TODOS los `.php` staged** (`:35-54`, y re-agrega lo que formatee) y **PHPStan sobre los `.php` staged bajo `paths:` de `phpstan.neon`** (`:71-144`). En un merge, lo staged es todo lo que develop cambió: develop pasa `pint --test` y PHPStan en CI (`.github/workflows/ci.yml:139,142`), así que debe pasar; si no pasa, es un fallo de la integración a investigar, no a saltar.
- `.githooks/commit-msg:16` rechaza `Co-Authored-By: ...claude` y `noreply@anthropic.com`.

**Verificación real del repo.**

- Pest: `Makefile:67` → `docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest` (`-T` obligatorio sin TTY, `Makefile:9-12`). `phpunit.xml:7-19` define las suites `Unit`, `Feature`, `Generador`.
- PHPStan nivel 8 sin baseline: `phpstan.neon:5` y `ci.yml:142` → `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`.
- Pint: `ci.yml:139` → `./vendor/bin/pint --test`.
- `verificar.sh` no está en el repo ni en el directorio de estado accesible (`integrar-final-2026-11-01/` solo tiene `archivos.txt` y un `error.tmp` vacío): es el registrador del harness que invoca la sesión. El plan dice qué comandos envolver con él; su ruta e invocación las da la sesión.

**Trabajo ajeno.** La sesión declara una modificación ajena en `.env.example`. El snapshot de `git status` al arrancar decía limpio, así que puede existir o no en el momento de ejecutar: la Tarea 1 lo decide con `git status --porcelain -- .env.example`, sin abrir el archivo. Regla de git que manda aquí: un merge real se niega si un archivo que va a actualizar tiene cambios sin commitear en el árbol, y también si el índice difiere de HEAD en cualquier ruta (`builtin/merge.c`, `try_merge_strategy`). Por tanto, si develop cambia `.env.example` y hay modificación local, no hay salida sin stash/checkout/add: bloqueo.

## Patrones de diseño (Refactoring Guru)

**No.** La tarea es integración de git, pin de un hash y verificación: no se crea ni reestructura código, así que no hay problema de diseño que un patrón resuelva. (No pude ejecutar `claude-arquitecto.sh patron …`: esta sesión no tiene shell; no hace falta al ser "No".)

## Tarea 1: Preflight y simulación del merge, sin escribir nada

**Archivos:** ninguno del repo. Se crea solo `/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/integrar-final-2026-11-01/reporte.md` (fuera del repo; nunca se commitea) con la sección `## Preflight`.

**Qué hacer (desde la raíz del repo, en este orden):**

```bash
git status --porcelain=v1 --untracked-files=all
git worktree list
git branch --show-current            # debe ser bugfix/claude-correo-en-log-2026-10-29
git config core.hooksPath            # debe ser .githooks
git fetch origin                     # ÚNICA escritura permitida en .git en esta tarea
ANTES=$(git rev-parse HEAD); DEV=$(git rev-parse origin/develop); BASE=$(git merge-base HEAD origin/develop)
git merge-base --is-ancestor origin/develop HEAD; echo "ancestro=$?"
git log --oneline --no-decorate HEAD..origin/develop
git diff --name-status HEAD origin/develop
git merge-tree --write-tree --name-only HEAD origin/develop; echo "merge_tree_rc=$?"
```

Reglas de decisión, sin excepciones:

1. Si `git status --porcelain` muestra cualquier ruta **distinta** de `.env.example`: anotarla en `reporte.md`; no se toca. Si es un archivo que develop también cambia (aparece en `git diff --name-status HEAD origin/develop`), ir a la regla 3 con ese archivo.
2. Si `ancestro=0`: develop ya está contenido. No hay merge. Saltar a la Tarea 3 (pin) y a la Tarea 4; en `reporte.md` escribir "`origin/develop` ($DEV) es ancestro de HEAD ($ANTES): nada que integrar".
3. `.env.example` (y cualquier otro archivo con modificación local). Sin abrirlo:
   - `git status --porcelain -- .env.example` vacío → sin modificación local; seguir.
   - Con modificación local y `git diff --quiet HEAD origin/develop -- .env.example` con salida 0 (develop no lo cambia) → el merge no lo toca; seguir. Después del merge se verifica que sigue modificado y fuera del commit (Tarea 2).
   - Con modificación local y develop SÍ lo cambia → comparar solo hashes: `git hash-object .env.example` contra `git rev-parse origin/develop:.env.example`. Si difieren: escribir `bloqueo.md` (ruta del punto "Archivos") con el texto exacto siguiente y **detenerse**:
     ```
     # Bloqueo: integrar-final-2026-11-01
     Motivo: .env.example tiene una modificación local ajena (git status: " M .env.example") y origin/develop (<DEV>) también lo cambia respecto de HEAD (<ANTES>). Su contenido NO es idéntico al de develop (hash local <h1> ≠ hash develop <h2>). git se niega a fusionar sobre un archivo con cambios locales que va a actualizar, y las salidas posibles (stash, checkout, add) están prohibidas sobre trabajo ajeno. No se leyó el archivo.
     Acción humana: decidir si ese cambio se commitea aparte o se descarta; luego repetir el plan desde la Tarea 1.
     ```
     Si los hashes son iguales: mismo `bloqueo.md`, cambiando la frase a "Su contenido ES idéntico al de develop (mismo hash), pero git igual se niega a fusionar mientras el árbol difiera del índice en esa ruta, y stash/checkout/add están prohibidos". Detenerse igual.
4. Si `merge_tree_rc` es 1 (conflictos) y entre los archivos listados está `.env.example`: no se puede resolver sin leerlo → `bloqueo.md` con "conflicto de merge en .env.example entre HEAD y origin/develop; resolverlo exige leerlo y está prohibido" y detenerse.
5. Si `merge_tree_rc` es 0 o los conflictos son en otros archivos: anotar la lista en `reporte.md` y pasar a la Tarea 2.

**Test (TDD, shell; se guarda como `preflight.sh` en el directorio de estado, no en el repo):**

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /home/cesar/Dev/muni/scaffold-laravel-filament-pwa
[ "$(git branch --show-current)" = "bugfix/claude-correo-en-log-2026-10-29" ] || { echo "FALLA: rama"; exit 1; }
[ "$(git config core.hooksPath)" = ".githooks" ] || { echo "FALLA: hooksPath"; exit 1; }
[ ! -e .git/MERGE_HEAD ] || { echo "FALLA: merge en curso"; exit 1; }
git rev-parse --verify -q origin/develop >/dev/null || { echo "FALLA: falta origin/develop"; exit 1; }
# Lo único que puede estar sucio es .env.example (trabajo ajeno declarado)
sucio="$(git status --porcelain=v1 --untracked-files=all | grep -v ' \.env\.example$' || true)"
[ -z "$sucio" ] || { echo "AVISO: otras rutas sucias:"; echo "$sucio"; }
git merge-tree --write-tree --name-only HEAD origin/develop >/tmp/merge-tree.txt; rc=$?
echo "merge_tree_rc=$rc"; cat /tmp/merge-tree.txt
! grep -qx '.env.example' /tmp/merge-tree.txt || { echo "BLOQUEO: .env.example en conflicto"; exit 2; }
echo "PREFLIGHT_OK"
```

**Comando de verificación y salida esperada:** `bash preflight.sh` → termina con `PREFLIGHT_OK` (código 0). Código 2 = escribir `bloqueo.md` y detenerse. `merge_tree_rc=1` con otros archivos no es fallo: es la lista de conflictos para la Tarea 2.

**Criterios de aceptación:** `reporte.md` tiene la sección `## Preflight` con `$ANTES`, `$DEV`, `$BASE`, la salida de `git log --oneline HEAD..origin/develop`, la lista de `merge-tree` y la decisión tomada (merge / nada que integrar / bloqueo). `git status` después de esta tarea es idéntico al de antes (el fetch no toca el árbol).

## Tarea 2: Merge de `origin/develop` con commit de fusión

**Archivos:** los que el merge traiga de develop; resoluciones manuales solo en los archivos que `merge-tree` listó. Prohibido: `git add -A`, `git add .`, `git add -u`, `git commit -a`, `git stash`, `git reset`, `git checkout`/`git switch` de rama, `--no-verify`, `PHPSTAN_HOOK_OMITIR`.

**Comandos:**

```bash
ANTES=$(git rev-parse HEAD)
git merge --no-ff --no-commit origin/develop
```

Si git responde `Your local changes to the following files would be overwritten by merge` → no se fuerza nada: `bloqueo.md` con el mensaje literal y los archivos; detenerse (`git merge --abort` SOLO si quedó MERGE_HEAD, y solo porque deshace lo que esta tarea creó, no trabajo ajeno).

**Reglas de resolución de conflictos (cada archivo se abre y se resuelve a mano salvo donde se indique):**

| Archivo en conflicto | Regla |
|---|---|
| `app/Filament/Pages/Auth/SolicitarRecuperacion.php`, `app/Filament/Pages/Auth/Ingresar.php`, `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Listeners/RegistrarAcceso.php`, `app/Notifications/Auth/RestablecerContrasenaNotification.php`, `app/Notifications/Canales/CorreoSaneado.php`, `app/Exceptions/FalloDeEnvioSaneado.php`, `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`, `tests/Feature/TopeDeRecuperacionConcurrenteTest.php`, `tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php`, `database/migrations/2026_10_29_120000_*.php`, `docs/migraciones/2026-10-29-*.sql.txt` | Se conserva el lado HEAD del hunk entero y se **añaden** los fragmentos de develop que no se solapen (nuevos `use`, métodos o tests nuevos). Nunca se eliminan: las cinco constantes (`SolicitarRecuperacion.php:79-115`), el `Timebox` (`:129-131`), `tooManyAttempts` (`:155`), `Cache::lock` (`:173`), la decisión `RateLimiter::hit(...) > SOLICITUDES_POR_HORA` (`:187`), `devolverCupo` (`:239-248`), ni ningún `it(...)` de los dos tests del tope. |
| `composer.lock`, `package-lock.json`, `e2e/package-lock.json` | Primero `git diff --quiet $BASE $ANTES -- <archivo>`. Si la rama NO lo cambió (salida 0): `git checkout --theirs -- <archivo>` (es resolución de un conflicto del merge sobre un archivo versionado, no trabajo ajeno) y `git add -- <archivo>`. Si la rama SÍ lo cambió: `bloqueo.md` ("ambos lados cambian <archivo>; fusionar un lock a mano no es verificable") y detenerse. |
| `CHANGELOG.md`, `README.md`, `docs/**/*.md` | Se conservan las dos entradas; el orden lo marca develop (su texto arriba, el de la rama debajo, sin duplicar). |
| `.githooks/strix-guard.sha256` | Resolver al valor exacto `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` más salto de línea final (Tarea 3). |
| `.env.example` | No se abre: ya habría bloqueado en la Tarea 1. Si aparece aquí igual → `bloqueo.md` y detenerse. |
| Cualquier otro | Se lee el diff de ambos lados (`git diff $BASE origin/develop -- f` y `git diff $BASE $ANTES -- f`), se conserva la intención de ambos. Si no se puede resolver con certeza, `bloqueo.md` con el archivo y el hunk, y detenerse. |

Tras resolver cada archivo: `git add -- <archivo>` (uno por uno). Luego, **revisión del índice completo antes del commit**:

```bash
git status --porcelain=v1
git diff --cached --stat
# El índice debe contener SOLO rutas que develop cambia respecto de HEAD:
comm -23 <(git diff --cached --name-only | sort) <(git diff --name-only "$ANTES" origin/develop | sort)
# .env.example no puede estar en el índice si tenía modificación local:
git diff --cached --name-only | grep -x '.env.example' && echo "REVISAR"
```

Si `comm` imprime algo: esa ruta no viene de develop; sacarla del índice solo si la añadió esta tarea por error (`git restore --staged -- <ruta>`), y anotarlo. Entonces:

```bash
git commit -m "chore: integra origin/develop en la rama del correo en el log" \
  -m "Fusión de origin/develop (<DEV corto>) en bugfix/claude-correo-en-log-2026-10-29. Conflictos resueltos conservando el tope de recuperación por cuenta y sus tests; el pin de strix-guard queda en el hash vigente."
```

Sin `--only` (git lo rechaza durante una fusión; la exención está autorizada para este único commit), sin `--no-verify`, sin líneas de atribución. Si el hook pre-commit falla por Pint o PHPStan sobre un archivo de develop: corregir el formato/tipo en el archivo resuelto solo si el error nace de la resolución; si el error está en código que develop trae intacto, anotar el archivo y el mensaje en `reporte.md` y resolver con la Tarea 4 (fallo preexistente). Si falla porque el host no tiene `php` compatible para `./vendor/bin/phpstan` (`pre-commit.xeon-original:88`), levantar el contenedor (`make up`) y repetir el commit: el hook no usa docker mientras exista `./vendor/bin/phpstan`, así que en ese caso el fallo se documenta como del entorno y se corre PHPStan por docker en la Tarea 4; no se salta el hook.

**Test (TDD, `merge.sh` en el directorio de estado):**

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /home/cesar/Dev/muni/scaffold-laravel-filament-pwa
ANTES="$1"   # sha anotado antes del merge
DEV=$(git rev-parse origin/develop)
[ ! -e .git/MERGE_HEAD ] || { echo "FALLA: merge sin concluir"; exit 1; }
[ "$(git rev-parse HEAD^1)" = "$ANTES" ] || { echo "FALLA: primer padre no es la rama"; exit 1; }
[ "$(git rev-parse HEAD^2)" = "$DEV" ]   || { echo "FALLA: segundo padre no es origin/develop"; exit 1; }
git merge-base --is-ancestor origin/develop HEAD || { echo "FALLA: develop no quedó integrado"; exit 1; }
git log -1 --format=%s | grep -qE '^(chore|fix|feat|security|docs)(\([a-z-]+\))?: ' || { echo "FALLA: mensaje no Conventional"; exit 1; }
! git log -1 --format=%B | grep -qiE 'co-authored-by:.*claude|noreply@anthropic\.com' || { echo "FALLA: atribución"; exit 1; }
# Nada ajeno entró: todo lo que cambia el merge respecto de la rama viene de develop o es resolución de conflicto
sin_origen="$(comm -23 <(git diff --name-only "$ANTES" HEAD | sort) <(git diff --name-only "$ANTES" "$DEV" | sort))"
[ -z "$sin_origen" ] || { echo "FALLA: rutas que no vienen de develop:"; echo "$sin_origen"; exit 1; }
# El tope sobrevive
for s in 'SOLICITUDES_POR_HORA = 3' 'VENTANA_EN_SEGUNDOS = 3600' 'CANDADO_EN_SEGUNDOS = 10' 'PISO_EN_MICROSEGUNDOS = 800_000' \
         'RateLimiter::hit($llave, self::VENTANA_EN_SEGUNDOS) > self::SOLICITUDES_POR_HORA' 'Cache::lock($llave.'"'"':candado'"'"', self::CANDADO_EN_SEGUNDOS)'; do
  grep -qF -- "$s" app/Filament/Pages/Auth/SolicitarRecuperacion.php || { echo "FALLA: falta «$s»"; exit 1; }
done
[ "$(git diff "$ANTES" HEAD --numstat -- tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/TopeDeRecuperacionConcurrenteTest.php | awk '{d+=$2} END{print d+0}')" = "0" ] \
  || { echo "FALLA: el merge borró líneas de los tests del tope"; exit 1; }
# El trabajo ajeno sigue intacto y fuera del commit
git show --name-only --format= HEAD -- .env.example | grep -qx '.env.example' && git diff --quiet "$ANTES" "$DEV" -- .env.example && { echo "FALLA: .env.example entró sin venir de develop"; exit 1; }
echo "MERGE_OK"
```

**Comando de verificación y salida esperada:** `bash merge.sh "$ANTES"` → `MERGE_OK`, código 0. `git log --oneline --graph -3` muestra el commit de fusión con dos padres.

**Criterios de aceptación:** HEAD es un commit de fusión cuyo segundo padre es `origin/develop`; `git status --porcelain` muestra exactamente lo mismo que antes del merge (si había ` M .env.example`, sigue ahí); el pre-commit y el commit-msg corrieron (no hay `--no-verify` en `reporte.md` ni en el historial de comandos); `reporte.md` lista los archivos en conflicto y cómo se resolvió cada uno.

## Tarea 3: Pin del escáner en `.githooks/strix-guard.sha256`

**Archivo:** `.githooks/strix-guard.sha256` (una línea: el hash y un salto de línea).

**Qué cambiar:** hoy el árbol de trabajo ya tiene `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` (`.githooks/strix-guard.sha256:1`). Después de la Tarea 2 (o directamente si no hubo merge):

```bash
ESPERADO=da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]'
```

- Si imprime `$ESPERADO`: **no hay nada que commitear**. Un commit vacío no aporta al PR y git lo rechaza sin `--allow-empty`; se anota en `reporte.md`: "el pin ya está en HEAD (<sha>) con el hash vigente; no hace falta commit".
- Si imprime otro valor (develop trajo un pin distinto y el merge lo tomó): escribir el archivo con `printf '%s\n' "$ESPERADO" > .githooks/strix-guard.sha256`, luego `git add -- .githooks/strix-guard.sha256` y `git commit --only .githooks/strix-guard.sha256 -m "chore(hooks): fija el pin de strix-guard al escáner vigente"` (aquí `--only` sí aplica: ya no hay fusión en curso).

**Test (TDD, `pin.sh` en el directorio de estado):**

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /home/cesar/Dev/muni/scaffold-laravel-filament-pwa
ESPERADO=da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c
[ "$(tr -d '[:space:]' < .githooks/strix-guard.sha256)" = "$ESPERADO" ] || { echo "FALLA: árbol"; exit 1; }
[ "$(git show HEAD:.githooks/strix-guard.sha256 | tr -d '[:space:]')" = "$ESPERADO" ] || { echo "FALLA: HEAD"; exit 1; }
[ "$(wc -l < .githooks/strix-guard.sha256)" = "1" ] || { echo "FALLA: debe ser una sola línea con salto final"; exit 1; }
git diff --quiet -- .githooks/strix-guard.sha256 || { echo "FALLA: pin sin commitear"; exit 1; }
echo "PIN_OK"
```

**Comando de verificación y salida esperada:** `bash pin.sh` → `PIN_OK`. Además `grep -c "$ESPERADO" .githooks/strix-guard.sha256` → `1`.

**Criterios de aceptación:** el pin en HEAD y en el árbol es exactamente el hash dado; si hubo commit, su mensaje es Conventional Commits en español y pasó los hooks.

## Tarea 4: Suite completa, PHPStan nivel 8 y Pint, con registro real

**Archivos:** solo `reporte.md` (directorio de estado). El repo no se edita salvo que un fallo nazca de la integración (ver abajo).

**Comandos exactos (en este orden; cada uno envuelto con `verificar.sh` según la invocación que indique la sesión; si `verificar.sh` no está disponible, la salida completa va a `reporte.md` con `tee` y se anota que el registrador no estaba):**

```bash
cd /home/cesar/Dev/muni/scaffold-laravel-filament-pwa
docker compose ps --status running --services | grep -qx app || make up
docker compose exec -T app ./vendor/bin/pint --test
docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest
```

(Pest es el mismo comando de `Makefile:67`; `make test DC_EXEC_FLAGS=-T` es equivalente. Los tests del tope necesitan Redis y la base `sistema_test` del compose: por eso se corre dentro del contenedor, no en el host.)

**Salida esperada:** Pint → `PASS` y código 0. PHPStan → `[OK] No errors` y código 0. Pest → línea final `Tests: … passed` sin `failed` y código 0 (tests `skipped` por falta de bash/git dentro del contenedor son esperados: `HookPrePushTest.php:30-33`, `HookPreCommitConPhpExcluidoTest.php:27-29`).

**Si algo falla:**

1. Determinar si el fallo nace de la integración: `git diff --name-only "$ANTES" HEAD` lista lo que cambió el merge. Si el test o el código que prueba está ahí y la rama lo tocaba (`git diff --quiet $BASE $ANTES -- <archivo>` ≠ 0), es de la integración: corregir en el archivo resuelto (conservando ambas intenciones), commitear con `git commit --only <archivos> -m "fix: …"` y repetir la suite entera.
2. Si no: comprobar que falla igual en develop sin tocar el árbol principal: `git diff --quiet origin/develop HEAD -- <test> <archivos que prueba>`; si la salida es 0 (idénticos a develop) basta con eso como evidencia. Si difieren, correr ese test en un worktree aparte: `git worktree add --detach /tmp/ai-worktrees/develop-evidencia origin/develop`, copiar `vendor/` NO; ejecutar `docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest --filter '<nombre>'` desde ese worktree solo si el compose lo monta; si no es viable, se registra que la evidencia es la igualdad de archivos o la ausencia de ella, sin inventar resultados. Al terminar `git worktree remove /tmp/ai-worktrees/develop-evidencia`.
3. En `reporte.md`, sección `## Fallos preexistentes en origin/develop`: nombre del test, salida literal del fallo, el comando de evidencia y su salida. **Nunca** se marca `skip`, se relaja una aserción ni se cambia `phpstan.neon`.

**Test (TDD, `verificacion.sh` en el directorio de estado):**

```bash
#!/usr/bin/env bash
set -uo pipefail
cd /home/cesar/Dev/muni/scaffold-laravel-filament-pwa
R=/home/cesar/.local/state/minimax-arquitecto/scaffold-laravel-filament-pwa-71644d0c93ec/integrar-final-2026-11-01/reporte.md
docker compose exec -T app ./vendor/bin/pint --test; pint=$?
docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress; stan=$?
docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest; pest=$?
printf '\n## Resultado real\npint=%s phpstan=%s pest=%s (HEAD %s)\n' "$pint" "$stan" "$pest" "$(git rev-parse --short HEAD)" >> "$R"
[ "$pint$stan$pest" = "000" ] && echo "VERIFICACION_OK" || { echo "VERIFICACION_CON_FALLOS: ver $R"; exit 1; }
```

**Comando de verificación y salida esperada:** `bash verificacion.sh` → `VERIFICACION_OK`, o `VERIFICACION_CON_FALLOS` con cada fallo documentado en `reporte.md` como preexistente (con evidencia) o corregido (con su commit).

**Criterios de aceptación:** `reporte.md` contiene los tres códigos de salida reales y, por cada fallo, su clasificación con evidencia; `git status --porcelain` al final solo muestra, si existía, ` M .env.example`; `git log origin/develop..HEAD` incluye el commit de fusión (o la nota de "nada que integrar"); no se ejecutó ningún `push`.

## Fuera de alcance

- Rehacer o afinar el tope de recuperación, su ventana fija, el piso de 800 ms o sus tests; cualquier cambio de comportamiento.
- Leer, editar, stagear, stashear o restaurar `.env.example`, `.env`, archivos sops o de credenciales; cualquier `git stash`, `git reset`, `git checkout`/`switch` de rama sobre el árbol principal.
- `git push`, abrir el PR, merge a `main` o a `develop`, `HUMAN_OVERRIDE`, `--no-verify`, `PHPSTAN_HOOK_OMITIR`.
- Editar `bloqueo.md`, `reporte.md` o planes de otros slugs bajo `scaffold-laravel-filament-pwa-71644d0c93ec/`; editar `CHANGELOG.md` fuera de una resolución de conflicto.
- Cambiar `phpstan.neon`, `phpunit.xml`, los hooks de `.githooks/` (salvo el contenido del pin), workflows o `Makefile`.
- Debilitar, saltar o borrar tests que fallen; actualizar dependencias en `composer.lock`/`package-lock.json` más allá de tomar la versión de develop en un conflicto donde la rama no los tocó.
- E2E de Playwright y generación de manuales (`test-all.sh`): no forman parte de la suite exigida.

PLAN_LISTO
