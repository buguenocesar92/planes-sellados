# Bloqueo — Tarea 1, paso 3 (update acotado)

**Qué pasó:** el update (comando exacto del plan, rc=0, sin avisos de seguridad) resolvió los 11 `filament/*` a **v5.12.3**,
no a v5.12.2. Apareció una 5.12.3 en Packagist después de que el arquitecto probó en seco (2026-11-30).

**Evidencia:**
- `filament-todos.py composer.lock v5.12.2` → rc=1: los 11 `filament/*` están en `v5.12.3`.
- `solo-filament.py a5f6c9c… v5.12.2` → rc=1: cambios 11, fuera de alcance: ninguno, pero todos en v5.12.3.
- Ningún otro paquete cambió (ni symfony, ni livewire, ni laravel, ni shield/permission/muni-ui).

**Qué esperaba el plan:** v5.12.2. El plan prevé este caso (Respuesta a la crítica, ronda 3, punto 2): «si apareciera una
5.12.3, los ayudantes fallan antes de cualquier commit y la regla de parada deja el lock sin commitear».

**Estado del worktree (sin commits):** `composer.json` (piso `^5.12.2`, aplicado) y `composer.lock` (en 5.12.3) modificados y
sin commitear; `vendor/` instalado con 5.12.3. `CLAUDE.md` sin tocar. Paso 0 completo y en verde (suite base:
`263 warnings, 7 skipped, 102 passed (1294 assertions)`; PHPStan sin errores; deriva de assets BASE = 0).

**Decisión pendiente del arquitecto:** (a) fijar el objetivo en 5.12.3 (piso `^5.12.3`, literales `v5.12.3`, `CLAUDE.md`
y el delta 5.12.2→5.12.3 por barrer), o (b) fijar `filament/*` en 5.12.2 con `--with` (el plan lo marcó sin probar con
`filament/upgrade` en `require-dev`). No se reintentó con otros flags.
