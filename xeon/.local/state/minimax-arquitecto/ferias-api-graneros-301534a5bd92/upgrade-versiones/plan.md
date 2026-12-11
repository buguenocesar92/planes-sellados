# Plan: PHP 8.5 al día y dependencias sin CVE (pedido de César, 2026-10-24)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. En paralelo otro
constructor trabaja el doble opt-in en `/tmp/ai-worktrees/api-optin` (otra rama): **aquí solo versiones**, no tocar
código de `app/`, `routes/` ni tests salvo que una actualización lo obligue. Reglas: commit por tarea
`git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push; verificación con
`2>&1 | tee -a .superpowers/minimax/upgrade-versiones/verificacion.txt`. Suite: `make test` (contenedor; la red local
usa `docker-compose.override.yml`, no tocarlo). Bats con `PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`.

## Diagnóstico (relevado por el orquestador)
- `composer audit`: **livewire/livewire GHSA-mhf7-xp6r-6qrc** (medium, bypass de autorización en `#[Authorize]`,
  afecta >=4.3.0,<4.4.8).
- `composer outdated --direct`: laravel/framework 13.35.0 → 13.38.0; filament/filament 5.10.1 → 5.10.3;
  laravel/octane 2.21.0 → 2.22.0.
- Imagen final `Dockerfile:153` `dunglas/frankenphp:1.13.1-php8.5-alpine`; la más nueva publicada es
  **1.13.3 con PHP 8.5.12** (no existe imagen php8.6). `composer.json` exige `"php": "^8.4"`.

## Tarea 1 — Imagen y requisito de PHP
- `Dockerfile`: `FROM dunglas/frankenphp:1.13.3-php8.5-alpine` (fijo, sin flotantes). Revisar otras etapas que
  fijen PHP (`composer:2` etapa vendor: asegurar `--ignore-platform-req` no hace falta o fijar `platform.php` 8.5).
- `composer.json`: `"php": "^8.5"` y `config.platform.php` = `8.5.12` si existe la clave `platform` (si no existe,
  agregarla para que el lock se resuelva para producción).
- CI (`.github/workflows/ci.yml`): PHP 8.5 en los jobs que fijen versión.

## Tarea 2 — Dependencias
`composer update laravel/framework livewire/livewire filament/filament laravel/octane --with-all-dependencies`
(dentro del contenedor si el host no tiene PHP 8.5: `docker compose exec app composer …`), luego
`composer audit` → **0 advisories**. `npm audit --omit=dev --audit-level=high` del frontend del scaffold → exit 0
(si hay altos, subir lo mínimo necesario).

## Verificación
`composer audit` sin hallazgos; `make test` verde; PHPStan 0 errores; bats verde; `docker build` de la imagen de
producción OK (`docker build -t ferias-api:verif .`) y `docker run --rm --entrypoint php ferias-api:verif -v` muestra
PHP 8.5.12.

## Fuera de alcance
Código de negocio, doble opt-in, otros repos (el scaffold y demás sistemas se actualizan aparte).

PLAN_LISTO
