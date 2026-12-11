# hefesto-scaffold (worktree hefesto-calidad-a11y) — calidad-a11y-r4

- Fecha: 2026-12-10
- Plan: `calidad-a11y-r4`, una reescritura acotada (regla de César del 10-dic para planes que no convergen). Reemplaza a `calidad-a11y-r2` y `-r3`, que quedaron bloqueados porque develop avanzaba durante la construcción. `r4` fija la base en el SHA `4939fe2a` y se selló en la ronda 2 de 5.
- Revisión: APROBADO por opus en la revisión 2. La revisión 1 pidió el registro de un comando del plan que no puede funcionar: `git grep -x` no existe en git 2.53 y sale con 129. La sustitución por `grep -qxF` quedó documentada y registrada.
- PR: https://github.com/Hefesto-spa/hefesto-scaffold/pull/219, hacia `develop`.
- CI: en verde sobre `6c19bb00`, `09c49726` y `15b07e8d`, tras dos `update-branch`. Incluye `Playwright E2E` (el axe que estaba en rojo) y `Pint + Pest`. Cosign y provenance salen en skip en los PR.
- Merge: **no**. develop sigue recibiendo PRs grandes (#197, #269, #270): al cierre la rama iba `behind_by=110`, y la regla exige `behind_by=0`. Hay que hacer otro `update-branch` y merge `--merge` cuando develop se calme. La zona no es sensible.

## Qué se hizo

- Tarea 1: merge de develop `4939fe2a` (commit `8b1d0201`) y `composer install`, que deja Laravel en v13.46.0.
- Tarea 2 (`6c19bb00`): nueva clase `App\Support\EtiquetaDelDisparadorDeFiltros`. Es una función pura y la cubre un test unitario de 21 casos. El nombre accesible pasa a ser «Filtrar, N filtros activos», sin paréntesis: axe 4.14 los descarta (removeParentheticals) y la insignia visible quedaba fuera del nombre (WCAG 2.5.3).

## Pendiente

- La entrada del CHANGELOG pasa al slug `calidad-a11y-changelog`, sin plan todavía.
- El merge del PR #219.
