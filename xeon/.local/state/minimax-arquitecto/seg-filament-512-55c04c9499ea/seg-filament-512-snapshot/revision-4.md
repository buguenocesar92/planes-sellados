**Revisión ronda 4 — `seg-filament-512-snapshot`**

El único ítem de la revisión 3 quedó corregido y no encuentro problemas nuevos en el diff.

**Ítem de la revisión anterior**
- Los dos escáneres se volvieron a correr sobre el estado actual, después del último Pest y PHPStan: `red-team-fuzzer .` (`verificacion.txt:2049-2056`, 0 ALTO, 0 MEDIO, exit 0) y `universal-pattern-detector --with-semgrep .` (`verificacion.txt:2057-2494`, 0 ALTO, exit 0).
- Los 14 MEDIO del segundo están todos en `public/js/filament/**`, assets publicados por Filament que este cambio no toca.

**Contraste del diff con el plan**
- **Middleware** (`app/Http/Middleware/SnapshotDeLivewireBienFormado.php`): actúa solo en POST a la ruta de Livewire, valida todas las condiciones del plan, usa la llave `livewire-snapshot-malformado:{ip}` y responde 404 con conteo o 429 al tope. No lee al usuario ni registra el snapshot.
- **Registro** (`bootstrap/app.php:328-332`): va en el grupo `web`, antes del controlador y por tanto del evento `request`. La corrida roja muestra el 500 dentro de `handleUpdate`; la verde, el 404.
- **Config** (`config/seguridad.php:153-156`, `.env.example`): tope y ventana configurables con piso 1, sin secretos.
- **Tests**: cubren (s1) con 18 variantes, (s2) anónimo y autenticado, (s3) con el 419 fijado, y (s4) con aserción de que el contador queda en 0. Afirman estados exactos y el rojo original falla por el 500 esperado.
- **Verificación**: Pest final con 35 tests y 79 aserciones, exit 0; PHPStan sin errores; `git diff --exit-code` de `vendor`, `composer.json` y `composer.lock` con exit 0.
- **Alcance**: los commits tocan solo los seis archivos previstos (middleware, `bootstrap/app.php`, config, `.env.example`, test, `CHANGELOG.md`).

**Lo que no revisé**
- De `verificacion.txt` leí las líneas 1-326, 1180-1509 y 1900-2495. El bloque de la Tarea 2 (`DocumentacionAlDiaTest`) cae en el tramo que no abrí; no lo pude confirmar y me apoyo en que las rondas anteriores no lo objetaron.

**Observación no bloqueante**
- El 429 se evalúa antes de validar, así que con el tope alcanzado también se rechazan durante la ventana las actualizaciones válidas de esa IP. Es lo que el plan pide («responde 429 sin procesar»), pero quien comparta IP con la central (NAT municipal) puede cortar el panel con 10 envíos por minuto. Si se quiere acotar, es un plan aparte.

VEREDICTO: APROBADO
