# Bloqueo — Tarea 1, paso 3 (update)

Comando: receta `composer-privado.sh pw5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=league/csv:9.30.1 ...` (literal del plan). Salió 0, "No security vulnerability advisories found".

Resultado: 12 actualizaciones; los 10 `filament/*` de `packages` quedaron en `v5.12.3` y `league/csv` en 9.30.1, **pero `filament/upgrade` (require-dev, `^5.10`) resolvió a `v5.12.4`** (el plan exige `v5.12.3`; el `--with` solo fija `filament/filament`).

Verificación que falla (≠0): `filament-todos.py composer.lock v5.12.3` -> `filament/* fuera de v5.12.3: filament/upgrade=v5.12.4`; `solo-filament.py ... v5.12.3 "league/csv"` -> `fuera de alcance: ninguno; filament/* fuera de v5.12.3: ['filament/upgrade=v5.12.4']`. También fallaría la verificación 1 de la Tarea 1 (`filament/upgrade=v5.12.3`).

Estado: `composer.json` (piso `^5.12.2`) y `composer.lock` modificados, sin commit; `vendor/` instalado con el lock nuevo (filament/upgrade 5.12.4). Por la parada general no se reintentó con otros `--with`.

Decisión del arquitecto: (a) cambiar el objetivo de `filament/upgrade` a v5.12.4 (el sello pasa a tolerarlo) o (b) agregar `--with=filament/upgrade:5.12.3` al update.
