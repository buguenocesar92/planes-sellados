# Bloqueo — Tarea 1, paso 3 (update acotado)

**Comando:** receta `composer-privado.sh fe5122-update update 'filament/*' --with=filament/filament:5.12.3 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.4 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'` (rc=0).

**Esperado por el plan:** 11 operaciones, solo `filament/*` v5.12.1 => v5.12.3 («si aparece otro paquete, detenerse y reportar»).

**Obtenido:** 12 operaciones: los 11 `filament/*` a v5.12.3 más **`league/csv` 9.30.0 => 9.30.1**
(dependencia de filament/support/actions vía `--with-dependencies`; ya no es raíz).
`solo-filament.py 2ccae269… v5.12.3` sale 1: `cambios: 12; fuera de alcance: ['league/csv']`.
`composer audit` tras el update: «No security vulnerability advisories found».

**Estado dejado:** `composer.json` (piso `^5.12.2`) y `composer.lock` modificados sin commitear; `vendor/` instalado con
el lock nuevo (el update ya hizo el install). Sin commits. Paso 0 completo y en verde (suite BASE: 15 skipped, 928 passed;
PHPStan OK; assets BASE sin deriva).

**Decisión para el arquitecto:** aceptar `league/csv` 9.30.1 (patch, mismo minor, sin avisos) y ajustar `solo-filament.py`
o el plan, o fijar `--with=league/csv:9.30.0` y rehacer (revertir lock con `git checkout -- composer.lock`).
