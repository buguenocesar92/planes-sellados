# Reporte de construcción — deps-20261128

Rama `chore/deps-20261128`, base `7ce2117` (origin/develop). Todo local, sin merge ni push.

## Qué se hizo

| Tarea | Qué cambió | Commit |
|---|---|---|
| 1 | `actions/setup-go` 7.0.0 → 7.1.0 y `astral-sh/setup-uv` 10.3.3 → 10.4.0, fijados por SHA en los 4 workflows que los usan | `42c5c04` |
| 2 | `marked` 18.2.0 → 18.2.1 y `@playwright/test` 1.65.0 → 1.65.1 en `e2e/` | `0a0b704` |
| 3 | `astro` 7.4.1 → 7.4.13 en el preset `astro-react` (solo `package-lock.json`) | `52c11d0` |

Los SHA de las acciones se verificaron contra la API de GitHub antes de fijarlos
(`git/ref/tags`): `setup-go@v7.1.0` → `d8cbb804…`, `setup-uv@v10.4.0` → `1db35dd8…`.
El resultado es byte a byte el que producen los commits de dependabot `#135` y `#137`.

## Verificaciones

Cada comando del plan se corrió con `verificar.sh`; los códigos de salida reales están en
`verificacion.txt`. Todas en verde (`exit=0`): tarea 1, tarea 2, tarea 3 y la final.

La final (`composer audit --locked`, los dos `npm audit`, la política de workflows, la suite
`tests/Generador` y los dos escáneres) se corrió dos veces: la primera arrastraba `dist/` y
`.astro/` del `npm run build` de la tarea 3, y los escáneres leyeron esos bundles minificados
como si fueran código del repo (3 MEDIO y 5 BAJO, todos en `dist/_astro/*.js`). Con los
artefactos fuera, `red-team-fuzzer` analizó 8 archivos sin hallazgos y
`universal-pattern-detector --with-semgrep` quedó en 0 ALTO, 0 MEDIO, 0 BAJO.

Sobre ese 0: el detector sólo lee `.php/.ts/.js/.py/.go/.rs`, y el diff de esta rama son
`.yml` y `.json`. Su «0 archivos analizados» es una pasada vacía, no una prueba de que el
código esté limpio. `red-team-fuzzer`, que sí mira los 8 archivos del diff, dio 0 ALTO y 0 MEDIO.

## Notas del entorno

- El worktree no tiene `.env` y el plan no lo pide. La suite `tests/Generador` no toca la
  base (la puerta de `tests/bootstrap.php` se cumple con `DB_DATABASE=sistema_test`, que
  `phpunit.xml` fuerza), así que se corrió con el entorno por variable, sin escribir `.env`:
  `APP_KEY`, `DB_HOST=127.0.0.1` y `REDIS_HOST=127.0.0.1`.
- Base de la suite `tests/Generador`: 591 warnings, 1 risky, 0 fallos — la misma del plan.
- `npm run build` del preset deja `dist/` y `.astro/` que no están en `.gitignore`. No se
  versionan (el commit de la tarea 3 usa `--only` sobre el lock) y se borraron al terminar.
  Es una laguna previa del repo, ajena a este plan: si se quiere, `.gitignore` del preset
  debería cubrirlos.

## Lo que quedó fuera

- `#134` (el `ini` y los `COPY` del hotfix `CVE-2026-126714`): sigue pendiente, es otro PR.
- `composer.lock` raíz, `data-py/*`, `schemas/typespec`, `packages/*`, `package.json` del preset:
  sin tocar.
- Sin entrada en `CHANGELOG.md`: los commits de dependencias del repo (incluidos los de
  dependabot que esta rama reproduce) no la tocan. Queda a criterio del arquitecto si el
  cierre de la rama la exige.
- La rama es local: el plan dice «Solo local», así que no hubo push ni merge.

