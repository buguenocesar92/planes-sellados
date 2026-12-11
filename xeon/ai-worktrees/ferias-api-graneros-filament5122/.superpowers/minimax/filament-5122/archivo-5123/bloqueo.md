# Bloqueo filament-5122 — Tarea 1, paso 5 (update acotado)

**Comando** (receta, literal del plan): `composer-privado.sh fa5122-update update 'filament/*' --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.19.0 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`

**Salida:** rc=0, "11 updates, 0 removals", sin avisos de seguridad, pero los 11 `filament/*` pasaron
`v5.12.1 => v5.12.3` (no `v5.12.2`). Se publicó 5.12.3 después de que el arquitecto hizo la prueba en seco.

**Esperaba el plan:** todos los `filament/*` en `v5.12.2` (`solo-filament.py ... v5.12.2`, `filament-todos.py ... v5.12.2`,
`lock.py`, `PisoDeFilamentTest` con 5.12.2, assets de 5.12.2). Por la regla de parada general no se corrige ni se
reintenta (p. ej. con `filament/filament:5.12.2` o `--with`).

**Estado del worktree:** sin commits nuevos. Sin commitear: `composer.json` (línea 19 → `^5.12.2`), `composer.lock` (filament/* en
v5.12.3), `vendor/` en 5.12.3 y `tests/Feature/PisoDeFilamentTest.php` (copia del esperado). Hechos y en verde: Paso 0
completo (BASE: 623 passed, 1 skipped, 0 fallos; PHPStan OK; assets sin deriva) y los rojos de la Tarea 1 (pasos 1-3).

**Decisión que necesita el arquitecto:** (a) fijar el objetivo en 5.12.3 (re-sellar: `v5.12.3`, piso `^5.12.3`, assets, hash
del test, README/CHANGELOG) o (b) anclar a 5.12.2 con `--with=filament/filament:5.12.2` (y que el piso quede en `^5.12.2`).
