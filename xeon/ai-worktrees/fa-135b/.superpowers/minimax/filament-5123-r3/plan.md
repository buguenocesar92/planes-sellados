# Plan r3: Filament 5.12.3 (#135) sobre el develop actual de ferias-api-graneros

## Objetivo
El PR #135 (cabeza 3befc1c) está aprobado por la revisión, pero choca con develop. La r2 (worktree `fa-135`,
commit 7257fa7) fusionó develop y quedó bien. Sin embargo, su base de revisión (3befc1c) arrastra como diff los
workflows que trae develop, y la revisión la bloquea por zona sensible aunque no los cambie. Esta r3 parte de
develop (0befc48) y lleva SOLO lo que #135 cambia de verdad respecto de develop.

## Diagnóstico
`git diff --stat graneros/develop 7257fa7` (el resultado bueno de la r2) toca exactamente estos 8 archivos:
- `CHANGELOG.md` (+14), `README.md` (1 línea), `composer.json` (`filament/filament` ^5.10 → ^5.12.2);
- `composer.lock` (filament/* 5.12.1 → 5.12.3 y league/csv 9.30.0 → 9.30.1);
- `public/js/filament/forms/components/select.js` y `public/js/filament/tables/components/columns/select.js`;
- `tests/Feature/Integracion/CiReinicioProtectedRegularTest.php` (nuevo) y `tests/Feature/PisoDeFilamentTest.php`.
Ningún workflow cambia respecto de develop.

## Patrones de diseño (Refactoring Guru)
No aplica: es llevar un bump ya revisado.

## Entorno
- `P=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH`
  (Composer 2.11.3 y PHP 8.5). Todo `php`, `composer` y `git commit` va con `PATH=$P`. `COMPOSER_NO_INTERACTION=1`.
- Sin Docker. Sin push ni PR. No tocar `.env`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Commit: `PATH=$P git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <los 8 archivos>`. Para el archivo
  nuevo, antes `git add -N`. Mensaje en español y sin atribución a IA. Nunca `--no-verify`.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5123-r3 <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar.

## Tarea 1: traer los 8 archivos del resultado de la r2

### Pasos
1. `git checkout 7257fa7 -- CHANGELOG.md README.md composer.json composer.lock public/js/filament/forms/components/select.js public/js/filament/tables/components/columns/select.js tests/Feature/Integracion/CiReinicioProtectedRegularTest.php tests/Feature/PisoDeFilamentTest.php`
   (7257fa7 está en el repo; es el commit de la r2).
2. `PATH=$P composer install --no-interaction` (el pre-commit necesita vendor).
3. Comprobar el alcance:
   - `verificar.sh filament-5123-r3 1 'bash .superpowers/minimax/filament-5123-r3/lock-solo-filament.sh'` (no se modifica);
   - `verificar.sh filament-5123-r3 1 'bash -c "test -z \"$(git diff --name-only HEAD -- .github)\""'`: ningún workflow cambia.
4. Auditoría: `verificar.sh filament-5123-r3 1 'bash -c "PATH=<P expandido> composer audit --locked --no-dev"'` (salida 0).
5. Tests: `verificar.sh filament-5123-r3 1 'PATH=<P expandido> php vendor/bin/pest tests/Feature/PisoDeFilamentTest.php tests/Feature/Integracion/CiReinicioProtectedRegularTest.php tests/Feature/Integracion/PipelineAuditaNpmTest.php'`.
   Tiene que salir 0. Los avisos por falta de `.env` se anotan; quedan para el CI.
6. Commit: `fix(deps): Filament 5.12.3 sobre develop (reemplaza a #135)`.

## Verificación final
- `verificar.sh filament-5123-r3 final 'red-team-fuzzer --base graneros/develop .'`
- `verificar.sh filament-5123-r3 final 'universal-pattern-detector --with-semgrep --base graneros/develop .'`
- `.superpowers/minimax/filament-5123-r3/reporte.md` con `git diff --stat graneros/develop HEAD` y las salidas.

## Fuera de alcance
Todo lo que no sean esos 8 archivos.

## Crítica del plan
Se sella con `ARQ_CRITICA_PLAN=0`: es trasladar un resultado ya construido y verificado (r2). Codex no tiene cuota
hasta el 10-dic y gemini está vetado en el arnés.

PLAN_LISTO
