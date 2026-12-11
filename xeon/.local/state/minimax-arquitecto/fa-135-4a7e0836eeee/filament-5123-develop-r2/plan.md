# Plan: llevar Filament 5.12.3 (#135) al develop actual de ferias-api-graneros

## Objetivo
El PR #135 (rama `bugfix/claude-filament-5122-20261130`, cabeza 3befc1c) quedó aprobado por la revisión, pero choca
con develop en 4 archivos. Esta rama (`bugfix/claude-filament-5123-develop-r2-20261206`) parte de esa misma cabeza:
hay que fusionar `graneros/develop` en ella y resolver los conflictos, sin agregar cambios propios. Después el
arquitecto abre un PR nuevo que reemplaza a #135.

## Diagnóstico (merge de prueba del arquitecto)
Conflictos:
- `.github/workflows/ci.yml:308-330`: los dos lados agregan el paso que sube `fs.protected_regular` a 1. El de
  develop es más estricto (`if: runner.environment == 'github-hosted'` y `test ... -ge 1` después).
  → Se queda SOLO el bloque de develop (`--theirs` en ese conflicto).
- `tests/js/npm-audit.test.mjs:79-112`: los dos lados reescriben el mismo test. El de develop es igual o más
  estricto (`evaluar(...).ok === true` y formato de `vence`). → Se queda SOLO el lado de develop.
- `CHANGELOG.md`: se conservan las entradas de los dos lados (primero las de HEAD, luego las de develop), sin
  marcadores.
- `composer.lock`: se toma el de develop y se regenera la subida de Filament (ver Tarea 1). Nunca se edita el lock a mano.
Develop tiene `filament/*` en v5.12.1, `league/csv` en 9.30.0 y `"filament/filament": "^5.10"`. La rama sube a
`^5.12.2` y resuelve 5.12.3.

## Patrones de diseño (Refactoring Guru)
No aplica: es una fusión con regeneración del lock.

## Entorno
- PHP: envoltorio `/tmp/pest-privado-develop-verde/bin/php` (8.5). Composer 2.11.3 en
  `/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer/composer`.
  Todo comando `php`, `composer` y `git commit` va con
  `PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH`
  (de aquí en adelante, `P=…` significa ese PATH).
- `COMPOSER_NO_INTERACTION=1`. Las credenciales de Composer son las del usuario y no se imprimen. Si falla por
  autenticación: `bloqueo.md` y detenerse.
- Sin Docker. Sin push ni PR. No tocar `.env`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5123-develop-r2 <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar.
- Commit con `P=… git -c core.fsmonitor=false commit` (es un merge: sin `--only`). Mensaje en español y sin
  atribución a IA. Nunca `--no-verify`. Si el hook de pre-commit pide vendor, antes `P=… composer install`.

## Tarea 1: fusionar develop y regenerar el lock

### Pasos
1. `git fetch graneros develop` y luego `git -c core.fsmonitor=false merge --no-ff --no-commit graneros/develop`.
2. Resolver:
   - `git checkout --theirs .github/workflows/ci.yml tests/js/npm-audit.test.mjs composer.lock`;
   - `CHANGELOG.md` a mano, conservando todas las entradas y sin marcadores.
   Comprobar con `git diff graneros/develop -- .github/workflows/ci.yml tests/js/npm-audit.test.mjs` que esos dos
   archivos quedan IGUALES a develop (diff vacío). Si en `ci.yml` hubiera otro cambio de la rama fuera de ese
   bloque, que el diff muestre solo eso; en tal caso, `bloqueo.md` y detenerse.
3. `P=… composer update 'filament/*' league/csv --with 'filament/filament:5.12.3' --no-scripts`. El
   `composer.json` de la rama ya dice `^5.12.2`.
4. Comprobar que el lock solo difiere de develop en `filament/*`, `league/csv` y el `content-hash`:
   `verificar.sh filament-5123-develop-r2 1 'bash .superpowers/minimax/filament-5123-develop-r2/lock-solo-filament.sh'`
   (el script ya está escrito; no se modifica).
5. `git add` de los archivos resueltos y commit del merge:
   `merge: develop en Filament 5.12.3 (CI y npm-audit quedan como en develop; el lock se regenera)`.

### Verificación (después del commit)
- `verificar.sh filament-5123-develop-r2 1 'bash -c "P=… composer audit --locked --no-dev"'` (expandir P): salida 0.
- Tests que tocó #135 o que leen el CI:
  `verificar.sh filament-5123-develop-r2 1 'PATH=…:$PATH php vendor/bin/pest --fail-on-skipped tests/Feature/PisoDeFilamentTest.php tests/Feature/Integracion/CiReinicioProtectedRegularTest.php tests/Feature/Integracion/PipelineAuditaNpmTest.php'` (expandir PATH).
  Si un test pide base de datos y se omite, anotarlo en `reporte.md`; queda para el CI.
- `verificar.sh filament-5123-develop-r2 1 'node --test tests/js/npm-audit.test.mjs'` con Node 22.23.4
  (`PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`).
- Si `CiReinicioProtectedRegularTest` falla porque esperaba el texto del paso de la rama y no el de develop, ese
  test se ajusta para exigir el paso de develop (nombre «Protección del kernel como en el servidor
  (fs.protected_regular=1)», `if: runner.environment == 'github-hosted'` y el `sysctl`), sin debilitarlo. Se anota
  en `reporte.md` y se hace en un segundo commit: `test(ci): el test del kernel sigue al paso de develop`.

## Verificación final
- `verificar.sh filament-5123-develop-r2 final 'red-team-fuzzer --base graneros/develop .'`
- `verificar.sh filament-5123-develop-r2 final 'universal-pattern-detector --with-semgrep --base graneros/develop .'`
- `.superpowers/minimax/filament-5123-develop-r2/reporte.md` con la resolución de cada conflicto, los paquetes que
  cambió el lock y las salidas.

## Fuera de alcance
Código de la aplicación, otras dependencias y los assets de `public/` (ya vienen republicados en la rama).

## Crítica del plan
Ronda r2: la r1 resolvió 5.12.5 (salió después de la revisión) y se detuvo con bloqueo.md. El arquitecto fija 5.12.3 exacto, que es lo revisado en #135; 5.12.5 llega después por Dependabot. Se sella con `ARQ_CRITICA_PLAN=0`: es una fusión mecánica de un PR ya revisado. Codex no tiene cuota hasta el
10-dic y gemini está vetado en el arnés.

PLAN_LISTO
