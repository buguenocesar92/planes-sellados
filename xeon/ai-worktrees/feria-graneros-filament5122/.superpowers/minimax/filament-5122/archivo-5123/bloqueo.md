# Bloqueo filament-5122 — Tarea 1, paso 3 (update acotado)

**Qué esperaba el plan:** el `update 'filament/*' --with-dependencies --with=…` debía dar 11 operaciones
`filament/* v5.12.1 => v5.12.2` (prueba en seco del arquitecto, 2026-11-30), y las verificaciones exigen `v5.12.2`
literal (`filament-todos.py composer.lock v5.12.2`, `solo-filament.py … v5.12.2`).

**Qué pasó:** el update con el literal exacto del plan (receta `composer-privado.sh fe5122-update`) salió rc=0,
`0 installs, 11 updates, 0 removals`, solo los 11 `filament/*`, `No security vulnerability advisories found`, pero
resolvió **`v5.12.1 => v5.12.3`**: Packagist ya publica 5.12.3 y el piso `^5.12.2` lo admite. No hay ninguna
restricción en el plan que fije 5.12.2 (`--with=filament/filament:5.12.2` no está en el literal y está prohibido
reintentar con otros flags).

**Consecuencia:** las verificaciones 1, 1b, 2 de la Tarea 1 (y Final 4) fallarían, y el commit/CLAUDE.md
(`v5.12.2`) quedarían mintiendo. El delta 5.12.2→5.12.3 no está barrido en el Diagnóstico.

**Estado del worktree (nada restaurado, según la regla de parada):**
- Paso 0 completo y en verde (suite BASE: 15 skipped, 928 passed; PHPStan sin errores; assets sin deriva).
- Tarea 1: rojos 1 y 1c registrados; `sed` del piso aplicado (`composer.json:15` → `^5.12.2`, verde registrado);
  `composer.lock` y `vendor/` ya en `filament/* v5.12.3`. Sin commits. `CLAUDE.md` sin tocar.

**Decisión pedida al arquitecto:** (a) fijar 5.12.2 con `--with=filament/filament:5.12.2` (y demás `filament/*`
exactos) y regenerar el plan; o (b) aceptar 5.12.3, barrer su delta y cambiar los literales `v5.12.2`→`v5.12.3`
en plan, CLAUDE.md, mensajes de commit y verificaciones.
