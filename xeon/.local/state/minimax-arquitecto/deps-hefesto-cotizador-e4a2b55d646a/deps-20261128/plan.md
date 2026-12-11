# Plan: dependencias y CVE 28-nov (hefesto-cotizador)

Base: origin/develop c854948. Rama: chore/deps-20261128. Sin PR de dependabot abiertos (los 9 PR abiertos son de otras sesiones: no tocar).

## Diagnóstico
Avisos composer (`composer audit --locked`) y versión objetivo (verificado en prototipo con `composer update ... --with-dependencies`; resultado: «No security vulnerability advisories found»):
- league/csv PKSA-kwst-yd6p-pksp (DoS en CharsetConverter): 9.28.0 -> 9.30.0 (composer.lock:3970).
- symfony/html-sanitizer CVE-2026-133756: v8.1.11 -> v8.1.13 (se cierra desde 8.1.12).
- symfony/http-kernel CVE-2026-133743: v8.1.11 -> v8.1.13.
- symfony/mailer CVE-2026-133751: v8.1.10 -> v8.1.12.
- symfony/routing CVE-2026-133746: v8.1.11 -> v8.1.12.
- Arrastres: http-foundation 8.1.13, mime 8.1.12, var-dumper 8.1.12, egulias/email-validator 4.0.5, masterminds/html5 2.12.0, polyfill-php85 1.44.0. composer.json NO cambia (solo composer.lock).

npm (`frontend-astro/`): astro 7.4.1 (lock) afectado por GHSA-mh32-jxcr-mh9f y GHSA-r3h5-4585-7x3w (<=7.4.6, moderate). Objetivo: astro 7.4.13 (última 7.x, mismo major; en el prototipo: audit con 0 vulnerabilidades, `npm ci`, `npm run test:contract` y `npm run build` OK, 7 páginas). package.json pasa de `^6.0.0 || ^7.0.0` a `^7.4.13`.

PR de dependabot: ninguno abierto, nada que clasificar.

Extra de seguridad: `app/Support/Despliegue/SecretosDeArchivo.php` es la versión vieja (no ignora HTTP_*/REDIRECT_*, sin realpath dentro del directorio, sin tope de tamaño). La versión corregida está en hefesto-scaffold origin/develop (contiene 82637e0, #148); se porta tal cual (mismo namespace y rutas) con su test.

## Patrones de diseño (Refactoring Guru)
**No**: actualización de dependencias (y port literal de una clase ya corregida).

Variable común: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. No leer ni editar el archivo de entorno del repo.

## Tarea 1 (composer)
Sin rojo: no cambia comportamiento.
```
composer update league/csv symfony/html-sanitizer symfony/http-kernel symfony/mailer symfony/routing --with-dependencies --no-interaction --no-scripts
```
Los paquetes hefesto/* se resuelven por VCS de GitHub; si falla la autenticación, informar la causa, no rodearla. Debe cambiar solo composer.lock, con las versiones de la tabla.

Verificación:
`bash $S/verificar.sh deps-20261128 1 'composer audit --locked && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && docker compose exec app ./vendor/bin/pest'`

La suite completa necesita la base de pruebas (`DB_CONNECTION=pgsql`, host `db`, base `sistema_test`): levantarla con `docker compose up -d` y correr pest con `docker compose exec app ./vendor/bin/pest` (igual que `test-all.sh`); liberar los contenedores al terminar. En el prototipo, sin base ni archivo de entorno (el entorno prohíbe copiarlo), la suite da 520 fallos por conexión, así que NO hay línea base de pest: el constructor debe correr la suite con la base arriba (si aún no hay verde por causas previas a este cambio, compararlo con `git stash` de la base limpia y documentarlo). PHPStan en el prototipo: `[OK] No errors`. `composer audit --locked`: salida 0.

Commit: `git commit --only -m "chore(deps): league/csv 9.30 y symfony 8.1.12/13 cierran PKSA-kwst-yd6p-pksp y los CVE-2026-133756/133743/133751/133746" -- composer.lock`

## Tarea 2 (npm, frontend-astro)
Sin rojo: no cambia comportamiento.
```
cd frontend-astro && npm install astro@7.4.13 --no-audit --no-fund
```
Verificación:
`bash $S/verificar.sh deps-20261128 2 'cd frontend-astro && npm audit --package-lock-only --audit-level=moderate && npm ci --no-audit --no-fund && npm run test:contract && npm run build'`
Esperado: 0 vulnerabilidades, contrato y build OK. Revisar además `npm audit --package-lock-only --audit-level=moderate` en la raíz, `e2e/` y `schemas/typespec`; si alguno marca moderate o más, corregir con la versión mínima y reportarlo.

Commit: `git commit --only -m "chore(deps): astro 7.4.13 cierra GHSA-mh32-jxcr-mh9f y GHSA-r3h5-4585-7x3w (XSS y lectura de archivos en el endpoint de imagen)" -- frontend-astro/package.json frontend-astro/package-lock.json`

## Tarea 3 (port de SecretosDeArchivo, con rojo)
Primero `git -C ~/Dev/personal/hefesto-scaffold fetch origin` y usar siempre `origin/develop` (el checkout local del scaffold está en otra rama).

Rojo (probado en prototipo: con la clase vieja y el test nuevo fallan 6 de 19):
```
git -C ~/Dev/personal/hefesto-scaffold show origin/develop:tests/Feature/SecretosDeArchivoTest.php > tests/Feature/SecretosDeArchivoTest.php
bash $S/verificar.sh deps-20261128 3 --rojo './vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php'
```
Mínimo:
```
git -C ~/Dev/personal/hefesto-scaffold show origin/develop:app/Support/Despliegue/SecretosDeArchivo.php > app/Support/Despliegue/SecretosDeArchivo.php
```
La versión nueva ignora `HTTP_*` y `REDIRECT_*`, exige realpath dentro del directorio, solo archivos regulares (rechaza FIFO), tope de 64 KiB, y los mensajes nunca traen el contenido. El test no necesita adaptación (mismo namespace, mismo `bootstrap/app.php`): confirmar que pasa tal cual.

Verde: `bash $S/verificar.sh deps-20261128 3 './vendor/bin/pest tests/Feature/SecretosDeArchivoTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` -> 19 tests, 48 aserciones, PHPStan OK. (En el prototipo sin archivo de entorno salen 19 «warnings» por una lectura fallida del entorno; con el entorno normal deben ser 19 passed.) Añadir una línea en CHANGELOG.md (Unreleased/Seguridad) si el repo la usa.

Commit: `git commit --only -m "fix(secretos): SecretosDeArchivo ignora cabeceras HTTP_/REDIRECT_, valida realpath, solo archivos regulares y tope de 64 KiB (portado del scaffold #148)" -- app/Support/Despliegue/SecretosDeArchivo.php tests/Feature/SecretosDeArchivoTest.php CHANGELOG.md`

## Verificación final
`bash $S/verificar.sh deps-20261128 final 'composer audit --locked && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && docker compose exec app ./vendor/bin/pest && (cd frontend-astro && npm audit --package-lock-only --audit-level=moderate && npm run build) && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
Salida 1 de los escáneres = hallazgo alto: corregir. Liberar contenedores.

## Fuera de alcance
- Los 9 PR abiertos de otras sesiones (#16, #15, #14, #13, #12, #11, #9, #8, #5): no tocarlos ni fusionarlos.
- Subir majors de Laravel/Filament/Pest, cambiar `composer.json` o los paquetes hefesto/*.
- Cambios en `.github/workflows` (no hay avisos de acciones en este barrido), `.githooks/`, la skill del arquitecto, push, PR y CI.
- Otras diferencias entre este repo y el scaffold.

PLAN_LISTO
