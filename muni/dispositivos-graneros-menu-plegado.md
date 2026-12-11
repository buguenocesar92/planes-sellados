# dispositivos-graneros: el menú del panel sin ítems (2026-11-16)

## Qué se hizo

- **Causa:** los assets de Filament versionados en `public/` estaban desfasados respecto de `composer.lock`.
  El `public/js/filament/filament/app.js` era de la 5.10.2 y las vistas de `vendor/` de la 5.10.1: el JavaScript
  guardaba el estado de los grupos del menú en `filament:sidebar:collapsed_groups` y la vista lo leía de
  `collapsedGroups`. En un navegador nuevo el store quedaba en `null`, `$store.sidebar.groupIsCollapsed()` lanzaba
  (`Cannot read properties of null (reading 'includes')`) y los grupos del menú no mostraban ningún ítem.
- **Republicación:** `php artisan filament:assets` (25 archivos bajo `public/js/filament` y `public/css/filament`
  volvieron a los de la 5.10.1). No se tocó `composer.json` ni `composer.lock`.
- **Candado del desfase (repo):** `tests/Feature/AssetsDeFilamentAlineadosTest.php` compara por hash cada asset
  registrado en Filament con su copia en `public/`, y exige que el JavaScript y la vista del menú usen la misma clave
  de `localStorage`.
- **Candado del desfase (imagen):** la etapa final del `Dockerfile` copia ahora los assets de Filament desde la etapa
  `vendor` (que ya los publica con `filament:upgrade` al hacer `composer dump-autoload`), después del `COPY . .`.
  Antes se quedaba con el `public/` de git, que es de donde venía el desfase.
- **Candado del desfase (CI):** paso nuevo «Assets de Filament al día con composer.lock» en el job de Pest: tras
  `composer install` (que los republica) falla si el `public/` versionado no coincide.
- **Repo:** rama local `bugfix/claude-menu-plegado-20261116` (worktree
  `/tmp/ai-worktrees/dispositivos-graneros-menu-plegado`), sin push. Commits `5a56314` (republicación y candado del
  repo) y `8389cff` (imagen y CI).

## Verificación

- Rojo registrado antes de cada cambio: los dos tests de la Tarea 1 detectaron los 25 assets desfasados y la clave
  distinta; los dos de la Tarea 2, la falta de las tres líneas `COPY` y del paso de CI.
- Verde: los cuatro tests nuevos más `AssetsDelPanelPublicadosTest`, `CarpetasDeCacheEnElBuildTest` y
  `RutasPublicasTest` en 0; PHPStan nivel 8 sin errores; YAML del workflow válido; `red-team-fuzzer` 0 ALTO,
  0 MEDIO; `universal-pattern-detector` 0 ALTO (los MEDIO son `innerHTML` de los JS minificados de Filament, no
  código del repo).
- Revisión: Codex aprobó provisional (salida 4). El cambio toca `Dockerfile` y `.github/workflows/`, zona sensible:
  falta la segunda opinión de otro arquitecto (`confirmar menu-plegado`) antes de publicar.
- En este worktree no hay `.env`, así que la batería local necesita `APP_KEY` en el entorno; el CI lo genera en el
  paso «Preparar entorno». Los «warnings» que muestra la salida local son el `.env` ausente, no fallos.
- No se construyó la imagen Docker: necesita el secreto de los paquetes privados que el worktree no tiene. Lo
  valida el CI.

## Pendiente

- `confirmar menu-plegado` (segunda opinión) y después push, PR y merge: los hace el arquitecto.
- Matiz del candado del CI: `git diff --exit-code` no ve archivos sin versionear, así que un asset nuevo que se
  publicara y no estuviera en git no lo detendría ese paso (sí lo detecta el test, que compara contra `vendor/`).
  Los fonts tampoco entran en la comparación por hash del test: `filament:assets` los publica archivo por archivo y
  no cambiaron entre la 5.10.1 y la 5.10.2.
