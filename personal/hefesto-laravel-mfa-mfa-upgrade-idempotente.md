# hefesto-laravel-mfa · mfa-upgrade-idempotente (10-dic)

- Opción (a) de César: conversión 0.2.0 → 0.3.0 (`convertir_tablas_mfa_desde_0_2`, etiqueta `hefesto-mfa-migracion-desde-0-2`) que descarta códigos de recuperación y dispositivos de confianza de 0.2.0 y conserva solo `step_up`; guardas con mensaje claro en `crear_codigos_mfa_recuperacion` y `crear_ajustes_mfa`.
- Sellado en la 5.ª ronda Opus (solo objeciones menores, forzado por la regla de 5 rondas).
- Commits: 132b9aa (conversión + 14 tests, 5 mutaciones en rojo), 225627c (README/CHANGELOG).
- Revisión Opus: APROBADO en la 1.ª ronda. Local: pint, composer audit, red-team-fuzzer, upd en verde.
- Solo probado en SQLite; antes de producción, ensayo sobre copia de una base MariaDB.
- Pusheado a PR #14; CI pendiente de mfa-integrar-develop. Sin merge.
