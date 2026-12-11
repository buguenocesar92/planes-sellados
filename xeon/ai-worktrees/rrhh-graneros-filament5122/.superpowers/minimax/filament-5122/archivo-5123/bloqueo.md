# Bloqueo filament-5122 (Tarea 1, paso 3)

**Comando:** composer-privado.sh rh5122-update update 'filament/*' --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --with=muni-graneros/laravel-muni-mfa:1.26.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'

**Salida (rc=0):** 11 updates, 0 installs, 0 removals; los 11 `filament/*` pasaron de `v5.12.1` a **`v5.12.3`** (no `v5.12.2`). Audit: "No security vulnerability advisories found."

**Esperado por el plan:** `v5.12.1 => v5.12.2` (prueba en seco del 2026-11-30). Ya existe una 5.12.3 publicada y el piso `^5.12.2` la resuelve. Todas las verificaciones del plan exigen el literal `v5.12.2`
(`filament-todos.py`, `solo-filament.py`, `lock.py`), y el delta 5.12.2 barrido en el Diagnóstico no cubre 5.12.3.

**Estado del worktree:** `composer.json` (piso `^5.12.2`), `composer.lock` y `vendor/` ya quedaron en 5.12.3, sin commitear. Sin commits nuevos. Pasos 0 y rojos de la Tarea 1 en verde/registrados. Base de la suite: `1 failed, 583 warnings, 20 skipped, 181 passed` (fallo previo: PisoDeTiempoDeAutenticacionTest).

**Decisión para el arquitecto:** (a) aceptar 5.12.3 y reescribir el plan con ese literal y barrer su delta, o (b) fijar 5.12.2 con `--with=filament/filament:5.12.2` (y demás paquetes). No reintenté con otros flags (regla de parada general).
