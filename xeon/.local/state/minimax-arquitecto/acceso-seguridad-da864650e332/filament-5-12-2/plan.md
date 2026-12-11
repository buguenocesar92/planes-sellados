# Plan: piso de Filament a ^5.12.2 (avisos de seguridad < 5.12.1)

Repo: hefesto-laravel-acceso (Hefesto, cuenta buguenocesar92). Rama: `feature/filament-5-12-2-seguridad`,
base `origin/develop` (3fc5a10). Worktree: `~/ai-worktrees/hefesto-laravel-acceso-filament-5-12-2`.

## Diagnóstico

- `composer.json:16` exige `"filament/filament": "^5.10.1"`. Hay 18 avisos publicados contra
  `filament/*` < 5.12.1 (bypass de autorización en acciones montadas, XSS del `RichEditor`, enumeración de
  correos en la página de login, aislamiento de tenancy). La última versión estable en Packagist es 5.12.2.
- `composer.json` **no** tiene bloque `"conflict"`: no se crea uno.
- El repo no versiona `composer.lock` (no está en `git ls-files`): el piso de `require` es lo único que impide
  instalar una versión vulnerable a quien consuma el paquete y al CI (`.github/workflows/ci.yml:34`
  hace `composer install` sin lock, y `:48` corre `composer audit --no-dev`).
- `CHANGELOG.md` tiene la sección `## [Sin publicar]` con `### Seguridad`, donde ya consta el piso anterior
  (`^5.10.1`). La entrada nueva va ahí.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es subir el piso de una dependencia por avisos de
  seguridad, sin código nuevo. Un arreglo de causa no es un patrón.

## Tarea 1: subir el piso de Filament y registrar el cambio

Archivos: `composer.json`, `CHANGELOG.md`. Nada más (salvo que Pest o PHPStan fallen por la versión nueva:
en ese caso, el arreglo mínimo en `src/` o `tests/` y explicarlo en el CHANGELOG; no tocar tests para
silenciarlos).

1. `composer.json`: la línea 16 queda exactamente `"filament/filament": "^5.12.2",`. No crear bloque `conflict`.
   No cambiar ninguna otra restricción.
2. `CHANGELOG.md`, dentro de `## [Sin publicar]` → `### Seguridad`, como **primer** ítem:
   un párrafo que diga que el piso de Filament sube a `^5.12.2` porque las versiones `< 5.12.1` están afectadas
   por 18 avisos (bypass de autorización en acciones montadas, XSS del `RichEditor`, enumeración de correos en el
   login y aislamiento de tenancy), y si la suite pasó sin cambios de código. Español, mismo estilo que los ítems
   existentes.
3. Test de aceptación (comandos, todos con `verificar.sh`, en este orden y desde la raíz del worktree):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh filament-5-12-2 1 'jq -e ".require[\"filament/filament\"] == \"^5.12.2\" and (has(\"conflict\") | not)" composer.json'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura acceso-f5122-composer -- composer update "filament/*" -W --no-interaction'
bash $S/verificar.sh filament-5-12-2 1 'composer show filament/filament | grep -E "^versions : \* v5\.(1[2-9]|[2-9][0-9])\."'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura acceso-f5122-pest -- ./vendor/bin/pest'
bash $S/verificar.sh filament-5-12-2 1 '~/bin/carga-segura acceso-f5122-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh filament-5-12-2 1 'composer audit --format=json | jq -e "[(.advisories // {}) | to_entries[] | select(.key | startswith(\"filament/\"))] | length == 0"'
bash $S/verificar.sh filament-5-12-2 1 './vendor/bin/pint --test'
```

   Salida esperada: todos con código 0. `composer show` muestra `versions : * v5.12.2` (o superior 5.x).
   La consulta de `composer audit` sale 0 (ningún aviso con clave `filament/...`). Avisos de otros paquetes
   no son parte de esta tarea: se anotan en el CHANGELOG solo si son altos, no se arreglan aquí.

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
- El PR #10 abierto (`feature/adopcion-ui-1`).

PLAN_LISTO
