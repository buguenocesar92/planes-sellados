# Bloqueo filament-5122 — Tarea 1, paso 3 (update acotado)

**Comando** (receta `composer-privado.sh rh5122-update update 'filament/*' --with=filament/filament:5.12.3 --with-dependencies --with=… --no-scripts --ignore-platform-req='ext-*'`): salió 0.

**Qué esperaba el plan:** "las mismas operaciones de la prueba en seco; si aparece otro paquete, detenerse y reportar", y la regla «Lock solo en `filament/*`» (`solo-filament.py` ≠ 0 → `bloqueo.md`).

**Qué pasó:** `Lock file operations: 0 installs, 12 updates, 0 removals`. Los 11 `filament/*` suben de v5.12.1 a v5.12.3 y además:

```
- Upgrading league/csv (9.30.0 => 9.30.1)
```

`python3 -I …/solo-filament.py 2630ca9e… v5.12.3` → rc=1:
`cambios: 12; fuera de alcance: ['league/csv']; filament/* fuera de v5.12.3: ninguno`
(la salida de composer terminó con «No security vulnerability advisories found»).

**Causa probable:** `filament/*` 5.12.3 (o `--with-dependencies` sobre `filament/actions`/`tables`/`support`) arrastra `league/csv` (dependencia no raíz); la prueba en seco con 5.12.2 no lo movía (el plan ya preveía solo los 11).

**Estado:** Paso 0 completo y verde (PHPStan sin errores, suite BASE `1 failed, 583 warnings, 20 skipped, 181 passed`, assets BASE limpios, cmp de mapeo 0). Tarea 1: rojos registrados, piso `composer.json` → `^5.12.2` aplicado (sed), update ejecutado. **Sin commits.** `composer.json` y `composer.lock` quedan modificados sin commitear en el worktree; `vendor/` aún no se reinstaló sobre el lock nuevo. No se reintentó con otros `--with`, ni se corrigió nada.

**Decisión pedida al arquitecto:** aceptar `league/csv` 9.30.1 como parte del alcance (ajustar `solo-filament.py`/plan) o fijarlo con `--with=league/csv:9.30.0` (si 5.12.3 lo permite; revisar el constraint de `filament/*` v5.12.3).
