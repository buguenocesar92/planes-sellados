# Informe de construcción: inv-ci-rapido

## Qué hice

- Retomé la Tarea 2 desde el trabajo pendiente del árbol y añadí la selección de tests impactados, el fallo rápido de arquitectura y las cachés de PHPStan/Playwright, además de `tmpfs` para MariaDB.
- En la Tarea 3 añadí el candado `BaseDeTestRapidaTest`, migré los tests a `LazilyRefreshDatabase` y conservé `RefreshDatabase` en las cinco excepciones DDL documentadas.
- La Tarea 1 ya estaba commiteada en `819ed57` y no se modificó.

## Commits

- `819ed57` — filtro de E2E y veredicto único del CI (existente al retomar).
- `d26ddc4` — tests impactados y cachés persistentes.
- `4d470f8` — base perezosa de tests.

## Verificaciones

- Tarea 2 `--rojo`: pasó con 109 tests, 963 aserciones, shellcheck, Pint y lint de workflows; la implementación pendiente ya estaba presente antes de esta ejecución.
- Tarea 2 verde: pasó con 109 tests, 963 aserciones, shellcheck, Pint y lint de workflows.
- Tarea 3 `--rojo`: falló como se esperaba en los dos candados que detectaban `RefreshDatabase` directo; la prueba de excepciones pasó.
- Tarea 3 verde: pasó con 3 tests, 605 aserciones, `php -l` en `tests/` y Pint.
- `red-team-fuzzer .`: código 0; 0 hallazgos altos y 1 medio en `tests/Feature/Terreno/ElementosAcotadosPorAmbitoTest.php`, por un `withoutMiddleware` acotado a tests.
- `universal-pattern-detector --with-semgrep .`: código 0; 0 hallazgos altos, medios o bajos.

## Hooks omitidos: ninguno

Los hooks se ejecutaron activos en ambos commits. No se usó `--no-verify`, `core.hooksPath` ni `SKIP`.
