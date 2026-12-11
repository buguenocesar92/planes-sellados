# conflicto-182 — merge de develop en el PR #182 (muni-ui 0.22.2)

Repo `muni-graneros/paginaweb-graneros`. Worktree `/home/cesar/ai-worktrees/paginaweb-graneros-conflicto-182`,
rama `chore/claude-muni-ui-0222-20261123`. **Sin push, sin PR y sin merge a develop** (fuera de alcance).

## Resultado

Commit `d0228df` — merge de dos padres:

- `HEAD^1 = e9b5684` (cabeza del PR: `composer.json` con `muni-graneros/laravel-muni-ui: ^0.22`, el lock con
  0.22.2 y el tema republicado).
- `HEAD^2 = 676cf8a` (`origin/develop` fijado por el arquitecto tras el `fetch`).

El único conflicto del merge era `composer.lock`. Resolverlo:

1. `composer.lock` se partió del de develop (`git show 676cf8a:composer.lock > composer.lock`), nunca a mano.
2. Se repitió el bump mínimo con **Composer 2.11.3** sobre PHP 8.5.13 (lo que `setup-php` instaló en los runs
   de develop del workflow municipal):
   `composer update muni-graneros/laravel-muni-ui --with=muni-graneros/laravel-muni-ui:0.22.2`
   → **«Lock file operations: 0 installs, 1 update, 0 removals»** (solo `muni-graneros/laravel-muni-ui`
   v0.21.0 → v0.22.2, referencia `704b861`).
3. El `content-hash` (`62fe99fd…`) y el `plugin-api-version` (`2.11.0`) los calculó Composer: no se editó
   ninguno a mano.

El `post-update-cmd` republicó `muni-ui-filament` y `laravel-assets`; `filament:upgrade` volvió a publicar
los assets de Filament y el resultado es **idéntico a los versionados en develop** (el paso «Assets publicados
al día con el lock» del CI sale limpio).

### Diff contra develop

Exactamente los cinco archivos que el PR debía aportar:

```
composer.json  composer.lock  public/vendor/muni-ui/filament.css
tests/Feature/MuniUiVersionYTemaTest.php
tests/Feature/Seguridad/EstilosDelPaqueteConNonceTest.php
```

`composer.json`, todo `public/vendor/muni-ui` y los dos tests son **idénticos a los del PR**.

## Verificaciones

Las 13 de la Tarea 1 están en `verificacion.txt` con su código de salida real, más la verificación final
(`verificar_merge.sh`, **fallas=0**).

| # | Qué | Resultado |
|---|---|---|
| rojo | detector de marcadores sobre el `composer.lock` en conflicto (estado previo a la resolución) | exit 1 (falla como debe) |
| 1 | sin marcadores de conflicto ni entradas sin fusionar | 0 |
| 2 | `lock_igual.py` (autoprueba + comparación real) | 0 |
| 3 | `composer validate` (lock al día con `composer.json`) | 0 |
| 4 | versión instalada = tag `704b861`; tema publicado = el del paquete; nada más cambió | 0 |
| 5 | `composer check-platform-reqs` | 0 |
| 6 | `migrate --force` sobre base nueva (104 migraciones aplicadas) | 0 |
| 7 | candados dirigidos (7 archivos, 31 tests, **0 skipped**) | 0 |
| 8 | `view:cache` (todas las vistas compilan) | 0 |
| 9a | suite Pest completa **en el carril del arquitecto** | **2** (ver abajo) |
| 9b | suite Pest completa **en un entorno equivalente al runner del CI** | 0 — 2386 passed, 74 skipped, 0 failed |
| 10 | PHPStan nivel 8 sin baseline | 0 — `[OK] No errors` |
| 11 | `pint --test` (816 archivos) | 0 |
| 12 | `pint --dirty` sin cambios resultantes | 0 |
| 13 | `composer audit --no-dev` | 0 — sin avisos |
| final | `verificar_merge.sh` | 0 — **fallas=0** |
| final | `red-team-fuzzer .` (diff contra develop, 4 archivos) | 0 — 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | 0 — 0 ALTO, 0 MEDIO, 0 BAJO |

### La #9a: dos fallos que son del carril, no del cambio

El comando del plan, tal cual, en la imagen `ci-php85-conflictos:8.5.13` (Alpine, sin CLI de `docker` y con
4 CPU) falla en **dos** tests de `tests/Unit/CredencialesDeDesarrolloTest.php`, ambos de develop y ajenos al
merge:

1. `it detiene compose local sin credenciales…` — el test invoca `docker compose config` y en la imagen del
   carril el binario no existe: `sh: exec: line 0: docker: not found`. El runner del CI sí tiene `docker`.
2. `it el escáner no encuentra secretos en el árbol de pruebas del repo` — `ProcessTimedOutException`: el
   escaneo `gitleaks detect --no-git` sobre los 230 MB del árbol tarda **105 s** dentro del carril y el test
   tiene un timeout de 60 s (en el host sin tope de CPU, 31 s).

Prueba de que no son del cambio: la **misma suite** (`bash /tmp/con182-pest-docker.sh --colors=never`, el mismo
contenedor con el CLI de `docker` de Alpine montado y 16 CPU en vez de 4) sale **2386 passed, 74 skipped,
0 failed**. Los 74 skipped son los mismos que ya había en develop.

El script auxiliar `/tmp/con182-pest-docker.sh` (y el CLI musl en `/tmp/con182-dockerbin/`) queda **fuera del
repo**: no se agregó ningún archivo al worktree. La imagen del carril (`ci-php.sh`) no se editó, como pide el
plan.

## Qué NO se corrió localmente (queda para el CI)

El job `seguridad` (Trivy), el job Playwright E2E, el workflow de Secretos y `desplegar.yml`. Del job `tests`
se corrió todo, incluido Pest completo contra MariaDB 11 y Redis 7 reales.

## Notas para quien revise

- **`public/assets` es un enlace simbólico versionado a `/app/public/sitio`** (ruta que no existe fuera del
  contenedor). La corrida anterior de `revisar` se cayó por eso («enlace simbólico fuera del repo:
  public/assets -> /app/public/sitio»). No se lo tocó: es de `develop` y está fuera del alcance.
- La imagen del carril es Alpine; `composer` y `php` de `setup-php` no se fijan por versión en el workflow
  (queda como sugerencia, no se cambió el CI).

## Sugerencias que el plan dejó pendientes

- **Fijar la versión de Composer en los workflows**: hoy `tools: composer:v2` toma la última 2.x estable; el
  lock de este merge se generó con 2.11.3 y su `plugin-api-version` (2.11.0) depende de eso.
- **Aserción de `plugin-api-version` en `PinDeFilamentShieldTest`**: hoy solo se comprueba que el lock esté
  sincronizado con `composer.json`; nadie vigila que el `plugin-api-version` del lock sea el de develop.
  Quedó fuera porque cambiaría un test que no es del PR.

## Cómo reproducir

```bash
cd /home/cesar/ai-worktrees/paginaweb-graneros-conflicto-182
bash .superpowers/minimax/conflicto-182/ci-php.sh arriba
# el token de Composer viaja solo por COMPOSER_AUTH, en línea; nunca se imprime ni queda en disco
bash .superpowers/minimax/conflicto-182/ci-php.sh composer install --no-interaction --prefer-dist --no-progress
bash .superpowers/minimax/conflicto-182/ci-php.sh php artisan migrate --force
bash .superpowers/minimax/conflicto-182/ci-php.sh php -d memory_limit=1G ./vendor/bin/pest
bash .superpowers/minimax/conflicto-182/verificar_merge.sh
```
