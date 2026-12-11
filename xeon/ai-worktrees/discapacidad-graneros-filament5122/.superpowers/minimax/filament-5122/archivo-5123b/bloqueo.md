# Bloqueo filament-5122 (Tarea 1, paso 3: update de composer)

**Regla aplicada:** «Lock solo en `filament/*`» + «Parada general» (plan.md, reglas de la ronda 2). No se reintentó con otros `--with`.

## Qué pasó
El update literal del paso 3 (receta `composer-privado.sh di5122-update update 'filament/*' --with=filament/filament:5.12.3 --with-dependencies ...`) salió 0 y resolvió los 11 `filament/*` a `v5.12.3`, pero **también movió `league/csv` 9.30.0 -> 9.30.1** (`Upgrading league/csv (9.30.0 => 9.30.1)`; 12 updates en vez de 11). `--with-dependencies` arrastra `league/csv` por ser dependencia de filament/*.

## Comprobación
`python3 -I /home/cesar/ai-worktrees/_planes/filament-5122/solo-filament.py 9a6ef3126cfbb3f70675f41d86fab5d88352d3ec v5.12.3` salió **1**:
`cambios: 12; fuera de alcance: ['league/csv']; filament/* fuera de v5.12.3: ninguno`.

Lo que esperaba el plan: solo 11 `filament/*` cambian; `league/csv` queda en `9.30.0` (tabla de literales y `lock.py ... league/csv=9.30.0` de la verificación 1; «Fuera de alcance»: no actualizar `symfony/*` ni `league/csv`).

## Estado del worktree (sin commitear, sin corregir)
- `composer.json`: piso `^5.12.2` aplicado (paso 2).
- `composer.lock`: modificado por el update (incluye league/csv 9.30.1). `vendor/` instalado con ese lock (el `install` del paso 4 NO se corrió; el update ya extrajo los paquetes).
- `CLAUDE.md` sin tocar. Ningún commit de Tarea 1/2.
- Paso 0 en verde: suite BASE `Tests: 12 failed, 1161 warnings, 2 skipped, 118 passed` (fallos previos en `TokenDeGitHubNoExportadoTest` y `RedisAutenticadoTest`, no relacionados), PHPStan BASE OK, assets BASE sin deriva.

## Decisión pedida al arquitecto
Elegir: (a) aceptar league/csv 9.30.1 (parche, sin avisos: `No security vulnerability advisories found`) y ajustar plan/`lock.py`/`solo-filament.py`; o (b) fijar `league/csv` en 9.30.0 con `--with=league/csv:9.30.0` (si filament 5.12.3 lo permite) y repetir el update desde el lock de BASE (`git checkout -- composer.lock`).
