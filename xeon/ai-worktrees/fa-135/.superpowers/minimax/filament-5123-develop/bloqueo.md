# Bloqueo — Tarea 1, paso 4

El plan espera que `composer update 'filament/*' league/csv --with 'filament/filament:^5.12.2'` resuelva
Filament **5.12.3**; hoy resuelve **5.12.5** (los 11 `filament/*`; `league/csv` 9.30.0 → 9.30.1).
`lock-solo-filament.sh` (no modificable) sale 1 con «filament/filament no quedó en v5.12.3».
El resto del lock sí cumple (solo difiere en filament/*, league/csv y content-hash).

Además, los assets de `public/` de la rama están republicados con 5.12.3, así que aceptar 5.12.5 los dejaría
desfasados del lock (fuera de alcance según el plan).

Decisión pendiente del arquitecto: (a) fijar 5.12.3 con `--with 'filament/filament:5.12.3'` (o `==5.12.3`),
o (b) aceptar 5.12.5 y republicar assets + ajustar script/CHANGELOG. No elegí por mi cuenta.

## Estado del árbol (merge SIN commitear)
- `ci.yml` y `npm-audit.test.mjs`: iguales a graneros/develop (diff vacío).
- `CHANGELOG.md`: resuelto, sin marcadores, entradas de ambos lados.
- `composer.lock`: regenerado con 5.12.5 (a rehacer si se elige (a)). `vendor/` ya quedó en 5.12.5.
- Sin commit de merge, sin verificaciones posteriores, sin reporte.md final.
