# Bloqueo — Tarea 1, paso 3 (update acotado)

**Comando** (receta `composer-privado.sh di5122-update update 'filament/*' --with-dependencies --with=… --no-scripts --ignore-platform-req='ext-*'`): salió 0, pero resolvió distinto de lo que el plan anuncia.

**Esperado por el plan:** 11 updates, solo `filament/*` v5.12.1 => v5.12.2; `league/csv` fijo en 9.30.0.

**Obtenido:** 12 updates: los 11 `filament/*` v5.12.1 => **v5.12.3** (no existe tope a 5.12.2: el piso `^5.12.2` admite 5.12.3, que ya está publicado) y **`league/csv` 9.30.0 => 9.30.1** (dependencia de filament, movida por `--with-dependencies`; el plan la declara fuera de alcance). `composer` dice "No security vulnerability advisories found".

Consecuencia: `filament-todos.py … v5.12.2`, `lock.py` (league/csv=9.30.0, filament=v5.12.2) y `solo-filament.py … v5.12.2` fallarían; los assets y `CLAUDE.md:226` del plan apuntan a 5.12.2.

**Estado del worktree:** `composer.json` (piso ^5.12.2), `composer.lock` y `vendor/` modificados sin commitear; ningún commit hecho. No reintenté con otros flags (regla «Parada general»).

**Decisión para el arquitecto:** (a) aceptar 5.12.3 + league/csv 9.30.1 y rehacer el plan (literales v5.12.3, delta de assets a re-medir), o (b) fijar `--with=filament/*:5.12.2` y `league/csv:9.30.0` y reintentar.
