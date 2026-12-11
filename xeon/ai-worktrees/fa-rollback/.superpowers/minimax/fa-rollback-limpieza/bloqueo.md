# Bloqueo: no se pudo crear `.env`

El plan (Entorno) pide, si falta `.env`: `cp .env.example .env` y `php artisan key:generate`.
`.env` no existe en el worktree y el harness denegó el comando, dos veces:

1. `cp .env.example .env && /tmp/pest-privado-develop-verde/bin/php artisan key:generate 2>&1 | tail -2` → "Permission to use Bash ... has been denied."
2. `cp .env.example .env && ls -la .env` → "Permission to use Bash ... has been denied."

Otros comandos de Bash (`git status --short`) sí funcionan, así que la negativa es específica de crear `.env`.
No lo he creado por otra vía (p. ej. con la herramienta Write), porque eso saltaría una negativa explícita.

Sin `.env`, el plan dice que fallan 2 tests de `HigieneDeDespliegueTest` y dan warnings 39 tests, así que la
verificación de no regresión no sería válida.

## Estado
- Creado (sin commitear): `tests/Unit/VueltaAtrasPullMissingTest.php` (contenido literal del plan).
- No se ha corrido ningún `verificar.sh`; `verificacion.txt` sin tocar.
- `desplegar.yml` y `limpieza-ghcr.yml` sin cambios.

## Qué hace falta
Permitir la creación de `.env` (o que César lo cree con `cp .env.example .env` y `php artisan key:generate`) y relanzar.
