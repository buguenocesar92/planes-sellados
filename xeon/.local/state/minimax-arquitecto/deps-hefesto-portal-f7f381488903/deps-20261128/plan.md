# Plan: dependencias y CVE (hefesto-portal, 28-nov)

## Diagnóstico
Base `origin/develop` 3b062ed. `composer audit --locked` da 5 avisos; `npm audit` (raíz) sin avisos. Sin PR de
dependabot abiertos (los 3 PR abiertos, #31, #36 y #37, son de otras sesiones y no se tocan). No hay rama de
deps/CVE vigente de otra sesión (las `bugfix/*cve*` y `fix/cve*` remotas son de nov-6 a nov-21, ya integradas o viejas).

| Aviso | Paquete | Actual (composer.lock) | Cierra en | Prototipo |
|---|---|---|---|---|
| PKSA-kwst-yd6p-pksp (GHSA-m9j4-54gj-jvf8, DoS CharsetConverter) | league/csv | 9.29.0 | >=9.29.1 (9.30.0 es la última) | 9.30.0 |
| CVE-2026-133756 | symfony/html-sanitizer | v8.1.11 | >=8.1.12 | v8.1.13 |
| CVE-2026-133743 | symfony/http-kernel | v8.1.11 | >=8.1.12 | v8.1.13 |
| CVE-2026-133751 | symfony/mailer | v8.1.10 | >=8.1.12 | v8.1.12 |
| CVE-2026-133746 | symfony/routing | v8.1.11 | >=8.1.12 | v8.1.12 |

Mismo cierre que en hefesto-scaffold. Sin saltos de major; `composer.json` no cambia (solo `composer.lock`).
Ya probado en un prototipo (copia de la base): `composer update symfony/html-sanitizer symfony/http-kernel
symfony/mailer symfony/routing league/csv --with-dependencies --no-interaction --no-scripts` toca 10 paquetes y
`composer audit --locked` queda en «No security vulnerability advisories found».
Resultado de la suite en el prototipo: ver `## Verificación en prototipo` al final.

## Patrones de diseño (Refactoring Guru)
**No**: actualización de dependencias.

## Tarea 1 — composer (único cambio)
Sin rojo: no cambia comportamiento. Ejecutar en el worktree:
```
composer update symfony/html-sanitizer symfony/http-kernel symfony/mailer symfony/routing league/csv --with-dependencies --no-interaction
```
Si `post-update-cmd`/`filament:upgrade` falla por falta de `.env`, copiar `.env.example` a `.env` SOLO para correr (no
commitearlo, borrarlo después) o repetir con `--no-scripts`. Confirmar que `composer.json` no cambió
(`git diff --stat` solo `composer.lock`) y que no quedó tocado `public/` ni otro archivo publicado por los scripts
(`git status --short`; revertir lo ajeno con `git checkout --`).
Verificación (suite con MariaDB de prueba; ver nota):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 1 'composer audit --locked && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && php -d memory_limit=1G ./vendor/bin/pest && npm audit --package-lock-only --audit-level=moderate'
```
Nota de suite: la suite exige MariaDB `sistema_test` y Redis (`phpunit.xml` fuerza `DB_DATABASE=sistema_test`). Levantar
`docker run -d --name deps-portal-db -p 127.0.0.1:33992:3306 -e MARIADB_ROOT_PASSWORD=x -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sp mariadb:11.8`
y exportar `DB_HOST=127.0.0.1 DB_PORT=33992 DB_USERNAME=sistema DB_PASSWORD=sp REDIS_HOST=127.0.0.1` antes de la
verificación; `docker rm -f deps-portal-db` al terminar. No usar el `.env` de nadie.
Salida esperada: «No security vulnerability advisories found.», PHPStan «[OK] No errors», Pest sin fallos, npm «found 0 vulnerabilities».
Commit:
`git commit --only -m "deps: symfony 8.1.12/8.1.13 y league/csv 9.30.0 para cerrar CVE-2026-133756/133743/133751/133746 y PKSA-kwst-yd6p-pksp" -- composer.lock`

## Tarea 2 — npm
Sin cambios: `npm audit --package-lock-only --audit-level=moderate` ya da 0. Solo correr
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 2 'npm audit --package-lock-only --audit-level=moderate && npm ci --ignore-scripts && npm run build && npm run test:js'`
(salida esperada: 0 vulnerabilidades, build y vitest verdes). Sin commit (nada que commitear).
Si `e2e/` tiene su propio `package-lock.json` con avisos moderados, informarlo; en el barrido de la raíz no hay.

## Verificación `final`
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 final 'composer audit --locked && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && php -d memory_limit=1G ./vendor/bin/pest && npm audit --package-lock-only --audit-level=moderate && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'
```
(con las variables de la base de prueba de la Tarea 1).

## Fuera de alcance
- Acciones de GitHub (`.github/workflows`): no hay aviso ni PR; no tocar.
- Subir majors o actualizar paquetes sin aviso (`composer update` global).
- Los PR #31, #36 y #37 y sus ramas; el checkout principal y sus cambios sin commitear (otra sesión).
- Push, PR, CI, merges.

## Verificación en prototipo
Hecha en `~/.cache/deps-hefesto-portal-plan/p` (copia de la base con el lock nuevo, `.env` copiado de `.env.example`
con APP_KEY propio, MariaDB 11.8 desechable en el puerto 33992):
- `composer audit --locked`: sin avisos. `phpstan analyse` nivel 8: `[OK] No errors`. `npm audit`: 0.
- `pest` completo: 2628 pasan, 74 skipped, **86 fallan**. Los 86 fallan IGUAL en la base sin tocar (22 archivos
  corridos en `.../base` con el lock viejo: mismos 86 nombres, diferencia vacía). Causa: el entorno del prototipo, no
  las dependencias. El host no tiene `pdo_pgsql` («could not find driver (Connection: registry, Host: registry-test)»)
  y la suite necesita el registro Postgres de `bin/registry-test-up` (requiere `../hefesto-registro`) y `qpdf`;
  ese script no pudo correr porque el contenedor `hefesto-portal-app-registry-test` ya existe (detenido, de otra sesión, no se tocó).
- Por eso el criterio de la verificación de la Tarea 1 es: **sin fallos nuevos respecto de la base**. Si el
  constructor dispone de `pdo_pgsql` + registro de pruebas (CI usa `php 8.5` con `pdo_pgsql` y `registry-test`), la suite debe quedar en 0 fallos;
  si no, debe dar exactamente los mismos 86 de la base (comprobar corriendo esos 22 archivos con el lock viejo
  en un checkout aparte: `git stash`-free, con `git worktree` o `git archive`). `verificar.sh` guardará el código real;
  documentar el entorno en el informe.

PLAN_LISTO
