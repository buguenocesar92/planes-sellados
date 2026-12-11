# Plan: ci-composer-audit

## Diagnóstico
- El job «Pint + Pest» del CI (.github/workflows/ci.yml, paso «Auditoría de dependencias (composer audit)», `composer audit --no-dev --format=plain`) sale 1: 7 avisos en 5 paquetes publicados el 22-25 nov.
- composer.lock fija: league/csv 9.28.0, symfony/html-sanitizer v8.1.11, symfony/http-kernel v8.1.11, symfony/mailer v8.1.10, symfony/routing v8.1.11.
- Corregidos en: league/csv >=9.29.1, symfony/* 8.1.12 (verificado: `composer update --dry-run` resuelve a csv 9.30.0, html-sanitizer/http-kernel/http-foundation 8.1.13, mailer/mime/routing/var-dumper 8.1.12).
- Preexistente en develop (reproducido con `composer audit --no-dev --locked` en c9fe370: exit 1). No depende de composer.json.

## Patrones de diseño (Refactoring Guru)
No. Solo se actualiza el lockfile; no hay diseño que patronar.

## Tarea 1
Actualizar solo los paquetes afectados y sus dependencias directas, sin tocar composer.json:
`composer update --no-scripts --no-audit --with-dependencies league/csv symfony/html-sanitizer symfony/http-kernel symfony/mailer symfony/routing`
Si `composer install` no se hizo, correrlo antes (`composer install --no-scripts`) para poder probar.
Test de aceptación:
- `composer audit --no-dev --format=plain --locked` sale 0.
- `composer validate --no-check-publish` sale 0.
- `git diff --stat` solo muestra composer.lock.
- `./vendor/bin/pest --compact` verde (mismos resultados que antes) y `./vendor/bin/phpstan analyse --memory-limit=2G` verde.
Comando de verificación: `composer audit --no-dev --locked && composer validate --no-check-publish && ./vendor/bin/phpstan analyse --memory-limit=2G`
Commit: `git commit --only -- composer.lock -m "fix(deps): actualiza league/csv y symfony/* para cerrar los avisos de composer audit"`

## Fuera de alcance
composer.json, otros paquetes, el YAML de compose, workflows, push.

## Excepción de crítica
- El sellado automático no obtuvo crítico disponible (Copilot y DeepSeek omitidos por la compuerta de datos; código 6).
- La crítica directa autorizada de Antigravity no respondió tras varios intervalos y fue cancelada sin resultado.
- César autorizó el 11-dic-2026 continuar con `ARQ_CRITICA_PLAN=0`; el plan es acotado a `composer.lock`, sin datos de clientes ni cambios de aplicación.

PLAN_LISTO
