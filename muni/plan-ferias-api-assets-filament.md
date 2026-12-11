# Plan

Rehacer desde develop el cambio de la PR #84 (cerrada por ir directo a main) SOLO si sigue haciendo falta: que la
imagen de producción tome los assets de Filament de la etapa `vendor` y no queden desalineados con el código PHP.

## Diagnóstico

- La PR #84 (rama `bugfix/claude-assets-en-la-imagen-20261116`, commit `e2262bbab04718fef892f98ab147a91b1c17f98d`)
  cambia `Dockerfile` (+32/−61), `.github/workflows/ci.yml` (+14/−3) y agrega
  `tests/Feature/AssetsDeFilamentAlineadosTest.php` (+57) y `tests/Feature/AssetsDeFilamentEnLaImagenTest.php` (+72).
- El `Dockerfile` de develop cambió bastante desde el 16-nov (etapa propia de `vendor`, `filament:upgrade` en
  `post-autoload-dump`, etapa `assets` con Vite). Puede que ya resuelva lo mismo. El cherry-pick aplica limpio
  (probado con `git merge-tree`), pero aplicar limpio no prueba que haga falta.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es comprobar y, si hace falta, traer un commit existente; no hay diseño nuevo.

## Tarea 1 — ¿sigue haciendo falta?

- Trae SOLO los dos tests:
  `git checkout e2262bbab04718fef892f98ab147a91b1c17f98d -- tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php`
  y córrelos contra develop sin tocar el Dockerfile.
- Si FALLAN por aserción (lo que vigilan sigue roto en develop): rojo registrado; sigue a la Tarea 2.
- Si PASAN: el arreglo ya está en develop por otra vía. Escribe en `reporte.md` por qué (archivo:línea del Dockerfile
  de develop que lo resuelve), conserva los dos tests como candado (commit
  `test(imagen): los assets de Filament quedan vigilados en la imagen`), y NO hagas la Tarea 2.
- Si fallan por otra causa (entorno, contenedor), arréglalo o explícalo en `reporte.md`; no cuenta como rojo.

Verificación:

```bash
bash "$S/verificar.sh" assets-filament 1 --rojo 'bash tools/dev/test-aislado.sh assets_t1 tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php'
```

(si pasan, registra el mismo comando SIN `--rojo` y explica en `reporte.md`).

## Tarea 2 — solo si la Tarea 1 dio rojo

- `git restore --staged --worktree` de los dos tests y `git cherry-pick -x e2262bbab04718fef892f98ab147a91b1c17f98d`.
  Resuelve conflictos conservando lo que develop agregó al Dockerfile desde el 16-nov.
- Cualquier `runs-on` nuevo en `ci.yml` usa la expresión del Xeon de los demás jobs, nunca `ubuntu-latest` fijo.

```bash
bash "$S/verificar.sh" assets-filament 2 'bash tools/dev/test-aislado.sh assets_t2 tests/Feature/AssetsDeFilamentAlineadosTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php'
bash "$S/verificar.sh" assets-filament 2 'docker build -t ferias-api-assets-prueba:local . && docker image rm ferias-api-assets-prueba:local'
```

(la imagen final es la última etapa del `Dockerfile`, sin nombre; las etapas con nombre son `vendor` y `assets`).

## Tarea final

Cada comando con `bash "$S/verificar.sh" assets-filament final '<comando>'`, todos con exit 0:

```bash
bash tools/dev/test-aislado.sh assets_final
bash tools/dev/test-aislado.sh assets_final --pint
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

## Fuera de alcance

- Cambios de Dockerfile que no vengan del commit de #84.
- Push, PR o merge.

PLAN_LISTO
