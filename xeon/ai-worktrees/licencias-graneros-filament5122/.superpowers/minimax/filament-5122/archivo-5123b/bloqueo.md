# Bloqueo filament-5122 — Tarea 1, paso 3 (update acotado)

**Comando** (receta literal del plan, rc=0):
`composer-privado.sh li5122-update update 'filament/*' --with=filament/filament:5.12.3 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.2 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`

**Qué esperaba el plan:** 11 operaciones, solo `filament/*` (v5.12.1 → v5.12.3). «Si aparece otro paquete, detenerse y reportar.»

**Qué pasó:** 12 operaciones. Los 11 `filament/*` suben a v5.12.3 y además **`league/csv` 9.30.0 → 9.30.1**
(`filament/actions` v5.12.3 requiere `league/csv ^9.27`; al estar en la lista de dependencias de `filament/*` con
`--with-dependencies`, composer lo sube a la última 9.x). `composer audit` tras el update: «No security vulnerability advisories found».

`solo-filament.py 56a08da… v5.12.3` sale 1:
`cambios: 12; fuera de alcance: ['league/csv']; filament/* fuera de v5.12.3: ninguno`.

**Estado del worktree (sin commitear, sin reintentar):** `composer.json` (piso `^5.12.2`) y `composer.lock` modificados;
`vendor/` ya instalado con lo resuelto (filament 5.12.3, league/csv 9.30.1). CLAUDE.md y CHANGELOG.md sin tocar.
Paso 0 completo y en verde (suite BASE `1142 warnings, 21 skipped, 200 passed`, PHPStan 0 errores, assets sin deriva).

**Decisión que necesita el arquitecto:** aceptar `league/csv` 9.30.1 (patch de una dependencia directa de filament/actions;
el plan lo trata como paquete fijo en la regla «lock solo en filament/*») ampliando `solo-filament.py` y el plan, o
fijar `league/csv` a 9.30.0 con `--with=league/csv:9.30.0` (compatible con `^9.27`).
