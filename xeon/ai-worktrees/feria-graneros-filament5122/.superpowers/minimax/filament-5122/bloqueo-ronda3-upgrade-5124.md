# Bloqueo filament-5122 — Tarea 1, paso 3 (update acotado)

Comando (receta, literal del plan): `composer-privado.sh fe5122-update update 'filament/*' --with=filament/filament:5.12.3 --with=league/csv:9.30.1 --with-dependencies --with=bezhansalleh/filament-shield:4.2.0 --with=spatie/laravel-permission:7.4.2 --with=muni-graneros/laravel-muni-ui:0.22.4 --no-interaction --no-scripts --no-progress --ignore-platform-req='ext-*'`

Salida (rc=0, "No security vulnerability advisories found"), 12 operaciones:
- filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets}: v5.12.1 => v5.12.3
- league/csv 9.30.0 => 9.30.1
- **filament/upgrade: v5.12.1 => v5.12.4** (el plan espera v5.12.3)

Qué esperaba el plan: los 11 filament/* en v5.12.3 (verificación 1: `filament/upgrade=v5.12.3`; `solo-filament.py ... v5.12.3`).
`filament/upgrade` (require-dev `^5.0`, sin `--with`) resolvió a la última, v5.12.4, publicada después de escribirse el plan.
Por la regla de parada general no se corrigió nada ni se reintentó con otros flags.

Estado del worktree: Paso 0 completo y verde (suite BASE: 15 skipped, 928 passed; PHPStan sin errores; assets sin deriva).
Tarea 1: rojos registrados, `composer.json` con piso ^5.12.2 (sed hecho), `composer.lock` y `vendor/` actualizados con el resultado de arriba, SIN commit.
CLAUDE.md sin tocar. Decisión del arquitecto: fijar `--with=filament/upgrade:5.12.3` (o aceptar 5.12.4 y ajustar literales).
