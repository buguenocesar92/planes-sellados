# Bloqueo — Tarea 1, verificación 2 (solo-filament.py)

**Comando:** `python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/series.py 1df6e93… && python3 -I …/solo-filament.py 1df6e934edbf6c3dff28a0adf61f4c5242732079 v5.12.3`
**Salida (cola):** `cambios: 12; fuera de alcance: ['league/csv']; filament/* fuera de v5.12.3: ninguno` (`league/csv: 9.30.0 -> 9.30.1`)

**Qué esperaba el plan:** el lock cambia solo en los 11 `filament/*`; cualquier otro paquete movido es `bloqueo.md` sin reintentar.
**Qué pasó:** el update (paso 3) resolvió y escribió `league/csv` 9.30.0 → 9.30.1 además de los 11 `filament/*` (v5.12.3). Probablemente `--with-dependencies` arrastra `league/csv` (dependencia de `filament/actions`/`support`). El `composer update` terminó con rc=0 y «No security vulnerability advisories found».

**Estado del worktree (sin commitear, sin corregir):** `composer.json` con el piso `^5.12.2` (sed aplicado), `composer.lock` actualizado, `vendor/` instalado por el update. `CLAUDE.md` sin tocar; Tarea 1 pasos 4–5 y siguientes sin ejecutar. Sin commits.
**Hecho antes:** Paso 0 completo (BASE: `Tests: 7 failed, 869 warnings, 1 risky, 16 skipped, 200 passed`; PHPStan OK; assets BASE limpios; cmp OK; barrido string vacío) y rojos de la Tarea 1 paso 1 válidos.

**Decisión pendiente del arquitecto:** aceptar `league/csv` 9.30.1 (ajustando `solo-filament.py`/plan) o fijarlo con `--with=league/csv:9.30.0` en el update.
