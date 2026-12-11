# Reporte filament-5123-develop-r2

Merge `7257fa7`: `graneros/develop` fusionado en la rama de Filament 5.12.3.

## Conflictos
- `.github/workflows/ci.yml`: `--theirs`; diff contra develop vacío.
- `tests/js/npm-audit.test.mjs`: `--theirs`; diff contra develop vacío.
- `CHANGELOG.md`: conservadas las entradas de ambos lados (HEAD primero), sin marcadores.
- `composer.lock`: tomado de develop y regenerado con `composer update 'filament/*' league/csv --with filament/filament:5.12.3 --no-scripts`.

## Lock
Cambia solo: filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,upgrade,widgets} 5.12.1→5.12.3 y league/csv 9.30.0→9.30.1 (`lock-solo-filament.sh`, salida 0).
Desviación: con solo `--with filament/filament:5.12.3`, `filament/upgrade` resolvía 5.12.5. Se repitió con `--with filament/upgrade:5.12.3` para dejar los 11 paquetes en 5.12.3, como en #135.

## Verificación
- `composer audit --locked --no-dev`: sin avisos (exit 0).
- `node --test tests/js/npm-audit.test.mjs` (Node 22.23.4): 9/9.
- Pest (PisoDeFilamentTest, CiReinicioProtectedRegularTest, PipelineAuditaNpmTest): 6 warnings, 29 aserciones, exit 0. Los warnings son por la falta del archivo de entorno del worktree (no se toca): `file_get_contents` falla al abrirlo. Queda para el CI. No hizo falta ajustar `CiReinicioProtectedRegularTest`.
- red-team-fuzzer: 0 ALTO, 0 MEDIO. universal-pattern-detector: exit 0 (solo heurísticos de patrón).
