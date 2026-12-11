# Plan symfony-cve: cerrar los avisos de seguridad de Composer del 25-nov

## Diagnóstico
- `composer audit --locked` en `origin/develop` (83a43b8) informa 7 avisos en 5 paquetes Symfony del 25-nov-2026
  (CVE-2026-133743, -133746, -133751, -133754, -133755 y otros), arreglados en `symfony/*` 8.1.12. En el lock:
  `symfony/console`, `http-foundation`, `http-kernel`, `routing` y `html-sanitizer` en 8.1.11; `symfony/mailer` en 8.1.10.
- `league/csv` está en 9.28.0; otra sesión reportó un aviso que se cierra en 9.30.
- El job «Pint + Pest» de `ci.yml` corre `composer audit` y hoy falla en todos los PR a `develop` (p. ej. #144).
- Solo `composer.lock` está versionado (no hay `composer.local.lock` en git). `composer.json` no fija versiones
  exactas de esos paquetes, así que basta con actualizar el lock.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: es una actualización de dependencias en el lock, sin código.

## Tarea 1 — Actualizar Symfony y league/csv en el lock
Archivos: `composer.lock` (y `composer.json` SOLO si una restricción impide llegar a las versiones de abajo; en ese caso
cambiar la mínima restricción necesaria y explicarlo en el commit).

Pasos:
1. Rojo (el audit hoy falla):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh symfony-cve 1 --rojo 'composer audit --locked'`
2. `composer update 'symfony/*' league/csv --with-all-dependencies --no-interaction --no-scripts`
   (no actualizar nada más: si el comando arrastra paquetes ajenos a symfony/* y league/csv que no sean dependencias
   suyas, deshacer y usar `--with-dependencies`).
3. Verde:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh symfony-cve 1 'composer validate --no-check-publish && composer audit --locked && for p in symfony/mailer symfony/routing league/csv; do composer show --locked "$p" | grep -E "^versions"; done && php artisan --version'`
   (corregido por el arquitecto: `composer show` admite un solo paquete por llamada)
   Salida esperada: «No security vulnerability advisories found», mailer/routing ≥ 8.1.12, league/csv ≥ 9.30.0 y la
   versión de Laravel impresa por artisan.
4. Commit: `git commit --only -m "fix(deps): symfony 8.1.12 y league/csv 9.30 cierran los avisos del 25-nov" -- composer.lock`
   (más `composer.json` si fue necesario). Mensaje en español, sin atribución a IA.

Criterios de aceptación: `composer audit --locked` sale 0; el diff solo toca `composer.lock` (y, si hizo falta, una línea
de `composer.json`); ninguna versión mayor cambia.

## Verificación final
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh symfony-cve final 'composer audit --locked && ./vendor/bin/pest --colors=never tests/Generador/Nucleo && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
(la suite completa con base de datos la corre el CI; no correrla local).

## Nota de la compuerta
El primer comando de verificación de la Tarea 1 (con `composer show` de varios paquetes) era inválido por error del
arquitecto y quedó con exit=1 en `verificacion.txt`. Se reemplazó por el bucle de arriba, que salió 0. La revisión de
esta versión corre una vez con `ARQ_COMPUERTA_ENTREGA=0` solo por ese registro histórico.

## Fuera de alcance
- Cualquier otro paquete, `package.json`, Dockerfiles, workflows.
- Correr la suite completa con base de datos en local.

PLAN_LISTO
