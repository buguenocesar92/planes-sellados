# Plan: dependencias menores de feria sin filament-shield 4.3 (reemplaza a #166)

## Objetivo
Dependabot #166 agrupa 9 subidas. El CI cae en las migraciones de los tests con:
`In FilamentShield.php line 227: The separator "_" cannot be used with the "snake" case format`.
filament-shield 4.3 valida la configuración de nombres de permisos. Cambiar el separador o el formato renombra las
claves de permisos (autorización), que es zona sensible y no entra en esta ola. Tampoco entra muni-ui 0.22 → 0.24:
es 0.x, un salto de minor que puede romper, y el carril de muni-ui lo lleva dev-86.
Se suben SOLO los 7 paquetes de parche o minor que no tocan permisos.

## Diagnóstico
- `composer.json:14` `"bezhansalleh/filament-shield": "~4.2.0"`: queda igual.
- `composer.json:24` `"muni-graneros/laravel-muni-ui": "^0.22"`: queda igual.
- `post-autoload-dump` corre `php artisan filament:upgrade`, que republica los assets de Filament en `public/`. Por
  eso `composer update` se corre CON scripts.

## Patrones de diseño (Refactoring Guru)
No aplica: es un bump de dependencias.

## Entorno
- `P=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH`.
  Todo `php`, `composer` y `git commit` va con `PATH=$P`. `COMPOSER_NO_INTERACTION=1`.
- Si el worktree no tiene `.env`: `cp .env.example .env` y `PATH=$P php artisan key:generate` (el `.env` es
  ignorado por git y no se commitea).
- Sin Docker. Sin push ni PR. No tocar `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Commit: `PATH=$P git -c core.fsmonitor=false commit --only -m "<mensaje>" -- composer.json composer.lock <assets de public/ que cambien>`.
  Mensaje en español y sin atribución a IA. Nunca `--no-verify`.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh menores-sin-shield-r2 <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar.

## Tarea 1: subir los 7 paquetes

### Pasos
1. `PATH=$P composer install`.
2. `PATH=$P composer update laravel/framework filament/filament filament/upgrade spatie/laravel-activitylog spatie/laravel-backup laravel/boost rector/rector --with-dependencies`.
   No usar `-W` ni actualizar otros paquetes por nombre.
3. Comprobar que shield y muni-ui siguen igual que en develop:
   `verificar.sh menores-sin-shield-r2 1 'bash .superpowers/minimax/menores-sin-shield-r2/sin-shield-ni-ui.sh'` (ya escrito; no se modifica).
4. `verificar.sh menores-sin-shield-r2 1 'bash -c "PATH=<P expandido> composer audit --locked --no-dev"'`: salida 0.
5. `git status --short`: solo `composer.json` (si cambió), `composer.lock` y archivos de `public/` publicados por
   Filament. Cualquier otro archivo: `bloqueo.md` y detenerse.
6. Sin tests locales: la suite de feria (también Unit, por `tests/TestCase.php:19`) necesita base de datos y
   corre en el CI del PR. Ningún test local se registra en este paso.
7. Commit: `chore(deps): menores de laravel, filament y spatie sin filament-shield 4.3 (reemplaza a #166)`.

## Verificación final
- `verificar.sh menores-sin-shield-r2 final 'red-team-fuzzer --base origin/develop .'`
- `verificar.sh menores-sin-shield-r2 final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `.superpowers/minimax/menores-sin-shield-r2/reporte.md` con la salida del script de alcance, `git diff --stat origin/develop HEAD` sin editar y las salidas tal cual.

## Fuera de alcance
filament-shield, muni-ui, código de la aplicación y workflows.

## Ronda r2
La r1 se detuvo con bloqueo.md: el plan suponía que `--testsuite=Unit` no usa base de datos, y la usa. El
resto de la r1 había salido bien (script de alcance y audit en 0). La r2 deja las suites al CI.

## Crítica del plan
Se sella con `ARQ_CRITICA_PLAN=0`: es un bump mecánico. Codex no tiene cuota hasta el 10-dic y gemini está vetado
en el arnés.

PLAN_LISTO
