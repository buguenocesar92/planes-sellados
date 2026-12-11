# seguridad-graneros: odometro-ci-tests

Rama: bugfix/claude-odometro-validacion-20261124 (worktree /tmp/ai-worktrees/seguridad-odometro)

## Cambios (commits locales, sin push)
- 16d50e10: tests de mantención con `TipoVehiculo::Auto` fijo (la factory elegía al azar y 1 de cada 3 corridas fallaba) y test nuevo de bicicleta.
- 744a3905: renombre de la migración del odómetro a `2026_11_25_130000` (compartía prefijo con la de reportante_rut) y su SQL de revisión.

## Verificación
- MantencionVehiculoTest, MantencionVehiculoResourceTest: exit 0.
- ReglaDeOdometroTest (migra desde cero) y git grep de nombres viejos: exit 0.
- Pint --test sobre los dos tests: PASS. red-team-fuzzer: 0 ALTO, 0 MEDIO. universal-pattern-detector: exit 0.
- Revisión: APROBADO (revisión 1, Claude; Copilot y Codex sin cuota).

## Pendiente / a vigilar
- Constructor MiniMax sin saldo (exit 6): la construcción la hizo la sesión, no MiniMax.
- Quien tenga la migración aplicada con el nombre viejo (entorno local que corrió la rama) verá `migrate` intentar de nuevo las columnas. No está en develop ni en producción.
