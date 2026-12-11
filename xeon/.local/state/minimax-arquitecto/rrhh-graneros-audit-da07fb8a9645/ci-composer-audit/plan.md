# Plan: composer audit en 0 con el bump de league/csv y symfony — rrhh-graneros

Rama `bugfix/claude-ci-composer-audit-20261128` desde `origin/develop` (552add2), en el worktree `/home/cesar/ai-worktrees/rrhh-graneros-audit`.
**Solo local:** commits locales, sin push, PR ni CI (los publica el arquitecto).

## Diagnóstico

El paso de CI «composer audit» (`.github/workflows/ci.yml`, `composer audit --no-dev …`) cae en rojo sobre develop por
avisos publicados entre el 22 y el 25 de noviembre. Medido por el arquitecto con
`php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain` sobre `composer.lock` de `origin/develop`:

```
league/csv  PKSA-kwst-yd6p-pksp  sin CVE  CharsetConverter - Denial of Service through unbounded buffering of invalid multibyte sequences
symfony/html-sanitizer  PKSA-8dv1-1nwm-344v  CVE-2026-133756  CVE-2026-133756: HtmlSanitizer Doesn't Check Meta Refresh URLs Whose Time Follows a Vertical Tab or a Unicode Space: Incomplete Fix for CVE-2026-121373
symfony/http-kernel  PKSA-k1tg-4k6j-w4xf  CVE-2026-133743  CVE-2026-133743: Inline Fragments Let Untrusted Forwarded Headers Change the URLs of asset() and absolute_url(): Incomplete Fix for CVE-2026-123339
symfony/mailer  PKSA-vqxj-j8fm-1q3k  CVE-2026-133751  CVE-2026-133751: Mailer's require_tls Can Be Bypassed by a Man in the Middle
symfony/mailer  PKSA-9r8k-3vgs-8f3v  CVE-2026-133755  CVE-2026-133755: Mailer Trusts Replies That a Man in the Middle Injects Right After STARTTLS
symfony/routing  PKSA-pbtx-4qgh-mmkh  CVE-2026-133746  CVE-2026-133746: UrlGenerator Can Still Generate URLs to Another Host: Incomplete Fix for CVE-2026-45065
symfony/routing  PKSA-2vy6-qchn-f13r  CVE-2026-133754  CVE-2026-133754: UrlGenerator Lets Host Placeholder Values Send Generated URLs to Another Host
symfony/serializer  PKSA-1b51-1qqv-synq  CVE-2026-133761  CVE-2026-133761: CsvEncoder Nests Rows Once per Key Separator of a Header, Letting a Small CSV Payload Crash PHP
symfony/serializer  PKSA-8kyx-1yw4-pbyj  CVE-2026-133752  CVE-2026-133752: The Serializer Doesn't Enforce #[Ignore] on the Class Picked by a Discriminator Map or object_to_populate
```

Ninguno de esos paquetes está en `require` de `composer.json`: son transitivos (Laravel, Filament, exportaciones), y
las versiones corregidas (league/csv ≥ 9.29.1, symfony ≥ 8.1.12) caben en las restricciones actuales. Por eso basta un
`composer update` acotado que solo reescribe `composer.lock`. Es el mismo arreglo que ya entró en dispositivos (#140).

Línea base de la suite Unit sobre develop: Tests:    20 skipped, 177 passed (3410 assertions)

## Patrones de diseño (Refactoring Guru)

No. Es una actualización de dependencias en el archivo de bloqueo; no hay código de aplicación que diseñar.

## Tarea 1: bump acotado del lock

1. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar update league/csv symfony/html-sanitizer symfony/http-kernel symfony/mailer symfony/routing symfony/serializer --with-dependencies --no-interaction --no-scripts --no-progress --ignore-platform-reqs`
   (si Composer pide credenciales de github.com, usar `COMPOSER_AUTH` en el entorno del comando, nunca
   `composer config --global` ni escribir un `auth.json`).
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-scripts --no-progress --prefer-dist --ignore-platform-reqs` para que `vendor`
   quede igual al lock nuevo.
3. Revisar `git diff --stat`: **solo** puede cambiar `composer.lock`. Si cambió `composer.json` o cualquier otro archivo,
   restaurarlo con `git checkout -- <ruta>`. Si el bump exige tocar `composer.json`, detenerse y reportarlo en el
   bloqueo: no se resuelve en este plan.
4. Los paquetes que cambian de versión deben ser los de arriba y, a lo sumo, otros `symfony/*` o dependencias directas
   que Composer arrastre con `--with-dependencies`. Ningún paquete `muni-graneros/*` ni `laravel/framework` puede
   cambiar de versión mayor o menor.

Commit local: `git -c core.fsmonitor= commit --only -- composer.lock` con mensaje
`security(deps): league/csv y symfony parcheados cierran los avisos del 22 al 25-nov`, en español, cuerpo con la lista
de paquetes y versiones de antes → después, sin ninguna atribución a IA.

Verificación (cada una con `verificar.sh … 1`):
1. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`
2. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --locked --format=plain` (debe salir 0: tampoco quedan avisos en dependencias de desarrollo; si
   queda alguno solo en dev, anotarlo en el commit y usar como verificación la 1).
3. `php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all`
4. `test -z "$(git -c core.fsmonitor= diff --name-only origin/develop..HEAD | grep -v '^composer.lock$')"`
5. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh rrhh-graneros`

## Final

Registrar con `final`:
1. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh rrhh-graneros`
2. `test "$(php /home/cesar/ai-worktrees/dev26/composer/composer.phar audit --no-dev --locked --format=plain 2>&1 | grep -c '^Package:')" = 0`

## Fuera de alcance

- Push, PR y CI.
- `composer.json`, código de la aplicación, workflows y tests.
- Los fallos de la suite Unit que ya existen en develop (lista en `/home/cesar/ai-worktrees/dev26/base-fallos-*.txt`),
  la suite Feature y las que piden MariaDB: las corre el CI.
- PHPStan: el lock no cambia código propio.

PLAN_LISTO
