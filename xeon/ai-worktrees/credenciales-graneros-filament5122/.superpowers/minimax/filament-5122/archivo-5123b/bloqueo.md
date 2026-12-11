# Bloqueo — Tarea 1, update acotado (filament-5122)

**Comando:** el update de la Tarea 1 paso 3 (`composer-privado.sh cr5122-update update 'filament/*' --with=filament/filament:5.12.3 --with-dependencies … 21 --with symfony`). Salió 0 y no hubo avisos.

**Resultado:** el lock cambió en 12 paquetes, no en 11. Los 11 `filament/*` pasaron a `v5.12.3`. Además `league/csv` pasó de 9.30.0 a 9.30.1, que es una dependencia no raíz de `filament/*` arrastrada por `--with-dependencies`.

**Comprobación que falla:** `solo-filament.py a5f6c9c… v5.12.3` sale 1 con `fuera de alcance: ['league/csv']` (verificación 2 de la Tarea 1).

**Lo que esperaba el plan:** el lock cambia solo en los 11 `filament/*` (el plan esperaba 0 cambios de otros paquetes). El plan no previó `league/csv`, que además está en «Fuera de alcance» (update propio de symfony/* y league/csv, sin avisos en BASE).

**Estado del worktree (sin commitear):**
- `composer.json`: piso `^5.12.2` aplicado.
- `composer.lock`: actualizado con los 12 cambios.
- `vendor/`: instalado en 5.12.3.
- No se tocó `CLAUDE.md`.
- No hay commits de este carril.

**Hecho y en verde:** Paso 0 completo.
- Suite de BASE: `263 warnings, 7 skipped, 102 passed`.
- PHPStan de BASE: sin errores.
- `public/` de BASE sin deriva.
- Mapeo de los `cmp` y barrido `string`: ok.

**Rojos de la Tarea 1 registrados (con sus verdes):** `filament-todos.py` y el piso de `composer.json`.

**Decisión pendiente del arquitecto:** aceptar `league/csv 9.30.1` (parche, sin salto de minor) y ajustar `solo-filament.py` o el plan, o fijar `league/csv:9.30.0` con `--with` y repetir el update.

No se reintenta con otros flags (regla de parada).
