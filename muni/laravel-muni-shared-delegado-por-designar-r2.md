# laravel-muni-shared: delegado «por designar» (r2), APROBADO (6-dic-2026)

- Rama `feature/claude-delegado-por-designar-r2-20261206`, base `a27c91c`. Commits `74561d0`, `7ecbfa5`, `15d12cc`. Revisión Opus: APROBADO (`revision-1.md`).
- Cambio: la clase `DelegadoDeProteccion` decide si hay delegado designado. La copia al titular y el RAT en JSON dicen «por designar». El diagnóstico y la advertencia del RAT lo siguen marcando pendiente. CHANGELOG 1.28.0.
- Verificación local: Pest `781 passed, 7 skipped`, PHPStan OK, Pint OK, escáneres en 0.
- La r1 (`feature/claude-delegado-por-designar-20261206`, worktree `shared-delegado`) se abandona: traía dos comandos de verificación rotos en el plan.
- Pendiente antes del tag (lo hace César): `composer test:mariadb`, y revisar los consumidores fuera de arcop-panel y muni-ui. Sus constraints `^1.x` toman la 1.28.0 en el próximo `composer update`.
