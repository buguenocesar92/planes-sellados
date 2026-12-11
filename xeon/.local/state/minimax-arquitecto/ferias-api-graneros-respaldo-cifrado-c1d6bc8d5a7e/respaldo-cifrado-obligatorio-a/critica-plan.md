## Crítica del plan `respaldo-cifrado-obligatorio-a`

Contrasté el plan con el código. Varias afirmaciones son correctas:

- **Evento antes del volcado.** `DumpingDatabase` se emite antes de `dumpToFile` (`vendor/spatie/laravel-backup/src/Tasks/Backup/BackupJob.php:331-333`).
- **Manifiesto dentro del `try`.** `BackupManifestWasCreated` se emite en `:225`, dentro del `try` de `:186-206`.
- **Paso de la excepción.** `BackupCommand.php:104-125` atrapa la excepción, emite `BackupHasFailed` con `getPrevious()` y devuelve 1.
- **Cifrado.** `Encryption::algorithm()` (`src/Enums/Encryption.php:15-25`), y `Zip` lee el `Config` con alcance (`BackupServiceProvider.php:64-66`). Ese `Config` se resuelve al instanciar el comando, después de los `config()->set` del test, porque `tests/Pest.php:21-23` no aplica `RefreshDatabase`.
- **Líneas a reemplazar.** Las de `config/backup.php:189-197` y `.env.example:216-218` coinciden.
- **Banderas de PHPUnit.** `--fail-on-skipped` y `--exclude-filter` existen (`vendor/phpunit/phpunit/src/TextUI/Configuration/Cli/Builder.php:77,127`).
- **Recuento del rojo.** Cuadra: 15 de 17.

Encontré estas objeciones:

1. **El test «ningún arranque registra ni llama al candado» pasa siempre, aunque un proveedor nombre al candado.** En Pest 4, `toContain` es variádico y no acepta mensaje (`vendor/pestphp/pest/src/Mixins/Expectation.php:184`: `toContain(mixed ...$needles)`). El segundo argumento, `"$archivo nombra el candado"`, se trata como otra aguja. A su vez, `OppositeExpectation::__call` (`src/Expectations/OppositeExpectation.php:770-784`) da por buena la negación en cuanto falla **una** aguja. Como ningún archivo contiene el texto «…/X.php nombra el candado», `not->toContain(...)` pasa siempre. El test no protege nada, ni en rojo ni en verde.
   **Corrección exacta** (líneas 291-294 del plan):
   ```php
   foreach ($archivos as $archivo) {
       expect(str_contains((string) file_get_contents($archivo), 'ExigirRespaldoCifradoEnProduccion'))
           ->toBeFalse("{$archivo} nombra el candado");
   }
   ```
   El recuento del rojo no cambia: sigue pasando desde antes, por la razón correcta. Añadir al Diagnóstico la nota «en Pest 4 `toContain`/`not->toContain` no aceptan mensaje: el segundo argumento es otra aguja».

2. **Lo más probable es que `pint --test` de la verificación final falle sobre el propio test.** El test interpola con `"suscripciones a $evento"` (línea 269 del plan) y `"$archivo nombra el candado"` (línea 293). El preset `laravel` de Pint suele incluir `explicit_string_variable`, que exige `{$var}`. No pude comprobarlo en esta sesión porque el preset va dentro del phar `vendor/laravel/pint/builds/pint`. El constructor tiene la orden de escribir el test «tal cual» y de no tocar aserciones, así que se detendría o lo reformatearía por su cuenta.
   **Corrección:** escribir en el plan `"suscripciones a {$evento}"`, junto con el `"{$archivo} nombra el candado"` de la objeción 1. Agregar en la Preparación: «el arquitecto comprobó `./vendor/bin/pint --test tests/Feature/RespaldoCifradoObligatorioTest.php` sobre el test tal cual: salida 0».

3. **A la verificación final le faltan los escáneres que exige el flujo** (CLAUDE.md global, paso 4: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`). Es zona sensible, y la compuerta mira el último verde de cada par.
   **Corrección:** añadir a «Verificación final»
   ```bash
   bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'red-team-fuzzer .'
   bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'universal-pattern-detector --with-semgrep .'
   ```
   Agregar también la nota de que sus MEDIO/BAJO de base (SSRF en tests del emulador, bundles de Filament) son ruido conocido y que solo la salida 1 obliga a corregir.

4. **El caso «el mensaje del candado nunca lleva la clave» solo recorre la rama AES-256** (`'none'`). Si alguien cambia el mensaje de la rama de clave vacía o solo espacios para que interpole la clave, el test no lo detecta.
   **Corrección:** convertirlo en dataset con `['clave-que-no-debe-salir', 'none']` y `['   ', 'aes256']`. Para el segundo, afirmar `->toContain('BACKUP_ARCHIVE_PASSWORD')`. Actualizar el rojo esperado a 16 de 18.

5. **El Diagnóstico afirma sin evidencia que el test de suscripción verá el listener.** Ningún archivo de `tests/` usa `Event::getRawListeners()`, o al menos el plan no cita ninguno. Además, el auto-descubrimiento con tipo unión solo se afirma por `DiscoverEvents.php:93`.
   **Corrección:** indicar en la Preparación que el arquitecto confirmó qué devuelve `php artisan event:list --event='Spatie\Backup\Events\DumpingDatabase'` con un listener de prueba descartado, o al menos citar `vendor/laravel/framework/src/Illuminate/Foundation/Configuration/ApplicationBuilder.php` (`withEvents()` por defecto descubre `app/Listeners`). La parada «si la forma es otra, detenerse» ya existe; con la cita deja de ser una apuesta.

6. **Falta precisar el entorno del `--only-db` local, que no es inocuo.** `config/backup.php:92-94` toma `env('DB_CONNECTION', 'mysql')`, y `phpunit.xml` no define `DB_CONNECTION`. En local el dumper es de MySQL; en GitHub es el del `.env` copiado de `.env.example`. Los casos de fallo siguen siendo válidos, porque el evento sale antes de `dumpToFile`. Pero un constructor que vea un `mysqldump` o un error de conexión en el rojo podría «arreglarlo».
   **Corrección:** añadir en «Rojo esperado»: «en el rojo, los casos `--only-db` fallan por el `mysqldump` o la conexión de la base (no hay candado), no por el mensaje; es lo esperado; no tocar `DB_CONNECTION` ni `config/backup.php` para evitarlo».

CRITICA: OBJECIONES
