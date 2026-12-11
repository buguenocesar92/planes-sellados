# Reporte filament-5122 — laravel-panel-base con Filament 5.12.3

Base 86fe726, rama bugfix/claude-filament-5122-20261130. Dos commits locales: `tests/PluginTest.php` (filtra los render hooks que no son Closure, por el cambio interno de Filament 5.12.0) y `CHANGELOG.md` (constancia de compatibilidad).

- Suite: base (Filament 5.10.3) `Tests: 58 passed (163 assertions)`; final (5.12.3, symfony 8.1 parchado, league/csv 9.30.1) `Tests: 58 passed (163 assertions)`.
- PHPStan nivel 8: sin errores. Pint: passed.
- `audit-cero.sh`: avisos: 0. `series.py`: sin saltos mayores, sin bajas y symfony en su serie.
- red-team-fuzzer y universal-pattern-detector: 0 hallazgos.
- Paridad con el CI: no cubre lo que resuelve el CI sin lock (symfony 8.2; PHP 8.3 y 8.4). Pest/PHPStan en PHP 8.5, Pint con PHP del host.
- Recomendación (decide César): llevar el lock local del checkout principal a este mismo resultado; no se tocó.
