**Revisión ronda 1: seg-filament-512**

Sin ítems de cambio. El diff cumple el plan tarea por tarea y la salida de `verificacion.txt` coincide con lo que el plan esperaba.

**Contraste por tarea**

- **Tarea 1 (dependencias).** `composer.lock` deja `filament/*` en 5.12.2 y `livewire/livewire` en 4.4.10 (parche posterior de 4.4, permitido). Ningún número mayor cambia: lo más grande son nueve `symfony/*` de 8.1.x a 8.2.0 (más `http-kernel` a 8.1.13) y `symfony/polyfill-deepclone` nuevo. `composer.json` no aparece en el diff. `composer audit --locked` sale sin avisos y el rojo de partida registra las tres causas (4 + 1 + 1 fallos).
- **Tarea 2 (coordenadas).** `UbicacionEnGraneros.php:222-227` es el método literal del plan y el docblock de `reglaDeCoordenada()` lleva la línea pedida (`:162-163`). Los cuatro campos tienen `mutateStateForValidationUsing` justo antes de `dehydrateStateUsing` (`IncidenteForm.php:356` y `:368`, `ProcedimientoForm.php:106` y `:118`). No hay `->numeric()`, ni `$set` pasado a texto, ni cambios en `CoordenadaEscrita`. `tests/Unit/CoordenadaParaValidarTest.php` es idéntico al del plan. Rojo con 16 fallos, verde con exit 0 sobre los 10 archivos, PHPStan sin errores.
- **Tarea 3 (snapshots).** `tests/Pest.php:536-541` más el `use Illuminate\Http\Request` son los del plan. Hay una sola línea agregada en cada uno de los cuatro armados y el punto 3 está en la cabecera de `GateMfaLivewireTest.php:35-37`. Ninguna aserción cambió en ese commit. Rojo con 9 fallos por 404, verde con exit 0. `PollDelPanelConLaSesionVencidaTest.php:84` sigue afirmando 403 y pasa, así que D2 no aplica.
- **Tarea 4 (ingreso).** `Ingresar.php:173-195` es literal del plan; `authenticate()` y `rateLimit()` quedan intactos. `IngresoConElMismoTrabajoTest.php` no aparece en el diff. Rojo con 1 fallo («Component missing error: data.email»), verde en las dos corridas (con `TiempoDelIngresoTest`), PHPStan sin errores.
- **Verificación final.** Suite completa con 489 passed y 0 failed (exit 0, 4347 s); PHPStan sin errores; audit sin avisos; `red-team-fuzzer` con 0 ALTO y 0 MEDIO; `universal-pattern-detector` con exit 0 y 0 ALTO. No leí entera la salida de la suite (unas 11 000 líneas); me apoyo en su resumen y su código de salida.

**Seguridad.** No hay secretos, ni entradas nuevas, ni cambios de autorización. El mutador de la contraseña solo cambia lo que ve el validador; un array sigue llegando a la comprobación de credenciales con el estado crudo, y la propiedad «mismo trabajo exista o no la cuenta» la cobra el test existente, sin tocar.

**Observaciones (no bloquean)**

1. **Commits fuera de este plan.** `24590ef8` y `c06504d0` (`GateMfaLivewireTest.php:62-68`, `:99`, `:110`) cambian los dos `not->toBe(302)` a `assertOk()` y corrigen el helper. Este plan lo declara fuera de alcance «en este carril», pero lo cubre el plan hermano `seg-filament-512-mfa`, commiteado en la misma rama. Su verificación tiene rojo (500) y verde (exit 0) para ese archivo y es solo test. No lo cuento como desvío.
2. **La suite final de este carril es anterior a `c06504d0`.** Lo infiero por horas de commit y duración; el registro no trae marcas de tiempo. El estado actual de `GateMfaLivewireTest.php` lo cubre la corrida dirigida del carril hermano. Las verificaciones finales de ese carril (suite completa, PHPStan, escáneres) no las revisé y, según su reporte, quedaron pendientes: van en su propia revisión antes de integrar la rama.
3. **Hallazgos MEDIO del `universal-pattern-detector`.** Son 14 MEDIO y 39 BAJO; los que leí caen todos en los bundles minificados de Filament bajo `public/js/filament/**` (código de terceros republicado), ninguno en código de la app. Siete de esos bundles no se analizaron por timeout de semgrep.
4. **Zona sensible.** El cambio toca validación del panel y la pantalla de ingreso, así que la aprobación queda provisional hasta `confirmar`. D1 (adoptar o no el corte temprano de Filament para la clave que no es texto) sigue abierta para César.
5. **Otros sistemas municipales.** Los que suban a Filament 5.12 tendrán las causas A y B, como avisa el plan; acá no se tocó ninguno.

VEREDICTO: APROBADO
