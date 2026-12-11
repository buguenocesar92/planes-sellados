# Plan: piso de Filament a ^5.12.2 (avisos de seguridad < 5.12.1)

Repo: hefesto-laravel-mfa (Hefesto, cuenta buguenocesar92). Rama: `feature/filament-5-12-2-seguridad`,
base `origin/develop` (c30a552). Worktree: `~/ai-worktrees/hefesto-laravel-mfa-filament-5-12-2`.

## Diagnóstico

- `composer.json:15` exige `"filament/filament": "^5.10.1"`. Hay 18 avisos publicados contra
  `filament/*` < 5.12.1 (bypass de autorización en acciones montadas, XSS del `RichEditor`, enumeración de
  correos en la página de login, aislamiento de tenancy). La última versión estable en Packagist es 5.12.2.
- `composer.json` **no** tiene bloque `"conflict"`: no se crea uno.
- El repo no versiona `composer.lock`: el piso de `require` es lo único que impide instalar una versión
  vulnerable a quien consuma el paquete y al CI (`.github/workflows/ci.yml:56` hace `composer install` sin lock y
  `:66` corre `composer audit`).
- `CHANGELOG.md` tiene `## [Sin publicar]` → `### Seguridad` (línea 23); el piso anterior (`^5.10.1`) consta en la
  línea 34. La entrada nueva va en ese `### Seguridad`, no en `### Actualización`.

- Sin `composer.lock`, `composer update "filament/*" -W` sale 3 («Cannot update only a partial set of packages without a lock file»): por eso la verificación usa `composer update -W` completo (equivale al `composer install` del CI, que resuelve la última versión de todo). Lección de hefesto-laravel-acceso.
- Filament 5.12.2 trae Livewire 4.4.10, que responde 404 si `memo.route` del snapshot no coincide con la ruta que resuelve `memo.path` (`PersistentMiddleware.php:195`). Si un test o helper arma snapshots a mano y da 404 tras el update, el arreglo legítimo es fijar `memo.route` (`uri` y `domain` de la ruta resuelta) en ese helper, como en acceso (`CandadosDeAcceso::actualizacionLivewireDesde`). Nunca relajar aserciones. 

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es subir el piso de una dependencia por avisos de
  seguridad, sin código nuevo. Un arreglo de causa no es un patrón.

## Tarea 1: subir el piso de Filament y registrar el cambio

Archivos: `composer.json`, `CHANGELOG.md`. Nada más (salvo que Pest o PHPStan fallen por la versión nueva:
en ese caso, el arreglo mínimo en `src/` o `tests/` y explicarlo en el CHANGELOG; no tocar tests para
silenciarlos).

1. `composer.json`: la línea 15 queda exactamente `"filament/filament": "^5.12.2",`. No crear bloque `conflict`.
   No cambiar ninguna otra restricción.
2. `CHANGELOG.md`, dentro de `## [Sin publicar]` → `### Seguridad` (línea 23), como **primer** ítem:
   un párrafo que diga que el piso de Filament sube a `^5.12.2` porque las versiones `< 5.12.1` están afectadas
   por 18 avisos (bypass de autorización en acciones montadas, XSS del `RichEditor`, enumeración de correos en el
   login y aislamiento de tenancy), y si la suite pasó sin cambios de código. Español, mismo estilo que los ítems
   existentes.
3. Test de aceptación (comandos, todos con `verificar.sh`, en este orden y desde la raíz del worktree):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh filament-5-12-2 1 'jq -e ".require[\"filament/filament\"] == \"^5.12.2\" and (has(\"conflict\") | not)" composer.json'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura mfa-f5122-composer -- composer update -W --no-interaction'
bash $S/verificar.sh filament-5-12-2 1 'composer show filament/filament | grep -E "^versions : \* v5\.(1[2-9]|[2-9][0-9])\."'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura mfa-f5122-pest -- ./vendor/bin/pest'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura mfa-f5122-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh filament-5-12-2 1 'composer audit --format=json | jq -e "[(.advisories // {}) | to_entries[] | select(.key | startswith(\"filament/\"))] | length == 0"'
bash $S/verificar.sh filament-5-12-2 1 './vendor/bin/pint --test'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura mfa-f5122-audit -- composer audit'
```

   Auditoría completa (añadida por el coordinador): hay 8 avisos más en `symfony/http-kernel`, `symfony/routing`,
   `symfony/mailer`, `symfony/html-sanitizer` 8.1.11 (arreglados en 8.1.12/8.1.13) y en `league/csv` (arreglado en
   9.30.0). `composer.json` **no** requiere ninguno de ellos directamente: **no agregues** un require. El último
   comando (`composer audit` completo) debe salir 0; si sale 1 por esos paquetes, corre
   `~/bin/carga-segura mfa-f5122-composer2 -- composer update symfony/* league/csv -W --no-interaction` (también con
   `verificar.sh`) y repite la auditoría completa.

   Salida esperada: todos con código 0. `composer show` muestra `versions : * v5.12.2` (o superior 5.x).
   La consulta de `composer audit` sale 0 (ningún aviso con clave `filament/...`). Avisos de otros paquetes
   no son parte de esta tarea.

4. Commit local: `git -c core.fsmonitor=false commit --only -m "security(deps): sube el piso de filament a ^5.12.2" -m "<porqué en una línea: 18 avisos contra < 5.12.1>" -- composer.json CHANGELOG.md`.
   Mensaje en español, Conventional Commits, **sin** `Co-Authored-By` ni atribución a ninguna IA.

Criterios de aceptación: `composer.json` con `^5.12.2` y sin bloque `conflict`; vendor resuelto con Filament
>= 5.12.2; Pest, PHPStan nivel 8 y Pint en verde; `composer audit` sin avisos de `filament/*`; CHANGELOG
actualizado; un commit con solo esos archivos.

## Tarea final: escáneres

```bash
bash $S/verificar.sh filament-5-12-2 final 'red-team-fuzzer .'
bash $S/verificar.sh filament-5-12-2 final 'universal-pattern-detector --with-semgrep .'
```

## Reglas de trabajo (obligatorias)

- Todo lo pesado (composer, Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <cmd>`, de a un trabajo.
  **No cambies `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna otra variable `CARGA_*` de carga-segura**, ni
  en el entorno ni en archivos de config. Si la cola no avanza, espera.
- No leas `.env` ni ningún archivo de secretos. No uses `git stash`, `--no-verify` ni `HUMAN_OVERRIDE`.
- No hagas push, PR, merge ni tags. No toques otros repos ni la skill del arquitecto.
- Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Fuera de alcance

- Release, tag y PR (los hace el coordinador).
- Subir otras dependencias o arreglar avisos que no sean de `filament/*`.
- Versionar `composer.lock`.
- Los commits de develop que aún no están en main (canales Telegram/WhatsApp y otros).

PLAN_LISTO
