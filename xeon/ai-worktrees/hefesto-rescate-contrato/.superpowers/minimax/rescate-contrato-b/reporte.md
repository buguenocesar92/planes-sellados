# Reporte rescate-contrato-b

Commits (locales, sin push): T1 21addc65 (+c667a630 previo), T2 d94a8a31 (+17381ebc, 6879a2a4), T3 8d3fa116, T4 5494d021,
T5 2f3e2ca0, fix del escáner 6e655b93. Verificaciones finales de todas las tareas repetidas sobre 6e655b93: todas exit 0.

Desviaciones y notas:
- T3: el middleware `CedeAnteElPago` recibe el *comando*, no el `Job` del driver (con `Job $job` lanzaba TypeError y la
  cola gratis reencolaba con espera 0). El orden exacto del plan solo se cumplía porque el test pasaba `--tries 0`, que el plan no traía. Corregido en la ronda 3: `trabajar()` vuelve a ser el del plan y el trait `TrabajoDeRescate` declara `tries() = 0`, `maxExceptions = 1` y `failOnTimeout = true`.
- T3: la marca `--rojo` se registró en la ronda 3 con `ColasTest.php`.
- T4: no se tocó `extensions` de setup-php (sodium viene en el PHP de setup-php); no se pudo correr `tests/Generador/CiDelNucleoTest` porque la raíz no tiene `vendor/`.
- T5: la policy se registra en `RescatePlugin::register()` y no en `boot()`: `Filament::setCurrentPanel` no arranca el panel y con `boot()` el recurso queda sin policy (Filament lo permite todo) hasta la primera petición HTTP.
- T5: se agregó `tests/Panel/ProveedorLocal.php` (solo para servir el panel en local, ver parada-ui.md) y dos tests propios (outbox del mismo rescate sin `datos`, filtro «espera»).
- T6: `red-team-fuzzer` marcó ALTO `exec('rm -rf …')` en CustodiaTest (copiado del plan); se cambió por `Filesystem::deleteDirectory`.
- Sin probar: concurrencia real con `FOR UPDATE` en Postgres y UPDATE X→X en MariaDB (SQLite no las reproduce; se prueban por SQL compilado).
- Capturas del panel: pendientes del arquitecto (parada-ui.md).

- Ronda 3: el hook de seguridad marcó `tries() = 0` como reintentos sin tope. Es lo que pide el plan; los fallos reales los acotan `maxExceptions = 1` y `failOnTimeout = true`. Un tope de espera (`retryUntil`) para lo gratis queda fuera de alcance, pendiente de decisión de César.
