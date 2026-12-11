# Bloqueo filament-5122 — Tarea 1, paso 3 (update acotado)

**Qué esperaba el plan:** el update de `filament/*` deja los 11 paquetes en `v5.12.2`
(prueba en seco del 2026-11-30: `11 updates ... v5.12.0 => v5.12.2`).

**Qué pasó:** el comando exacto del paso 3 salió 0 y no hubo avisos de seguridad, pero composer resolvió
**`v5.12.3`** (hay un parche publicado después de escribir el plan; el piso `^5.12.2` lo permite):

    Upgrading filament/actions (v5.12.0 => v5.12.3) ... (los 11 filament/*, incl. filament/upgrade)
    Package operations: 0 installs, 11 updates, 0 removals
    No security vulnerability advisories found.

Los otros paquetes (livewire, laravel, symfony, shield, permission, muni-ui, muni-mfa) no se movieron
(solo cambian los 11 filament/*).

**Por qué me detengo:** las verificaciones 1 y 2 de la Tarea 1 (`filament-todos.py composer.lock v5.12.2`,
`solo-filament.py ... v5.12.2`) y el literal de `CLAUDE.md` (`v5.12.2`) exigen 5.12.2 exacto; regla de parada
general: no se reintenta con otros flags ni se fija 5.12.3 por mi cuenta. Además 5.12.3 no tiene delta
auditado en el Diagnóstico (el delta analizado fue 5.12.0→5.12.2).

**Estado del worktree (sin commits):** `composer.json` (piso `^5.12.2`, sed ya aplicado), `composer.lock` y
`vendor/` con filament 5.12.3. `CLAUDE.md` y `public/` intactos. Ningún commit hecho en esta sesión.

**Decisión para el arquitecto:** (a) aceptar 5.12.3 y actualizar los literales `v5.12.2` del plan
(filament-todos/solo-filament, CLAUDE.md:280, mensajes de commit) y auditar el delta 5.12.2→5.12.3; o
(b) forzar 5.12.2 con una restricción `--with=filament/*:5.12.2` / `filament/filament:5.12.2` en el update.
