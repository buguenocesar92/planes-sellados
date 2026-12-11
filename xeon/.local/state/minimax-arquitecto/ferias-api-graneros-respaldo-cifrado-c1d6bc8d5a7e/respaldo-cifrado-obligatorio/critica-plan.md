Revisé el plan contra el workflow, los dos compose, el `BackupJob`, `BackupCommand` y el enum `Encryption` de spatie, `ArranqueDeProduccion`, `phpunit.xml`, `tests/bootstrap.php`, `ci.yml` y los tests de despliegue que ya existen. Casi todo el diagnóstico se confirma:

- `DumpingDatabase` se emite antes del volcado (`BackupJob.php:331-333`) y `BackupManifestWasCreated` se emite en todo respaldo (`:225`).
- `BackupCommand` atrapa `Exception` y emite `BackupHasFailed` con la excepción original.
- `Default` y `Aes256` del enum caen a `null` si falta `EM_AES_256`.
- El bloque nuevo cabe entre el preflight (`desplegar.yml:422-433`) y `up -d --wait db redis` (`:451`) sin romper el orden que vigila `DespliegueVuelveAtrasTest` (`:250-252`).
- El `docker` falso de la Tarea 2 sigue bien el bash real, tanto en el caso sano como en el que falla.

Quedan dos objeciones.

1. **El test «el candado del respaldo no tumba el build de la imagen» va a fallar en GitHub, y además no prueba el candado.**
   - **Por qué falla:** el job de Pest hace `cp .env.example .env` y `php artisan key:generate` (`.github/workflows/ci.yml:148-149`). El `php artisan package:discover` del subproceso lee ese `.env` desde `base_path()` y queda con `APP_KEY` cargada y `APP_ENV=production`, que el propio test fuerza.
   - Con clave, `ArranqueDeProduccion::comprobar()` ya no sale por el atajo (`app/Support/Seguridad/ArranqueDeProduccion.php:106-108`). Corre `problemas(true)` (`:78-93`) contra un `.env` de desarrollo, con `APP_DEBUG=true`, sin App Check, etc., y lanza `RuntimeException` desde `AppServiceProvider::boot()` (`:192`).
   - Resultado: el subproceso sale con código distinto de 0 y el test cae en la suite completa de GitHub por un motivo ajeno. En local pasa solo porque el worktree no tiene `.env`, así que el «pasa desde antes» del plan vale únicamente en ese entorno.
   - **No prueba nada:** el listener solo corre ante eventos de spatie, y `package:discover` no los emite nunca. El test sale igual con o sin el candado.
   - **Corrección exacta:** quitar ese caso del archivo de test y bajar el rojo esperado a «fallan 13 de 15». Si se quiere conservar el resguardo del arranque, reemplazarlo por uno estático: ningún archivo de `app/Providers/`, ni `bootstrap/app.php`, ni `routes/console.php` contiene `ExigirRespaldoCifradoEnProduccion`.
   - **Alternativa si se mantiene el subproceso:** pasar `'APP_KEY' => ''` en el entorno del `Process`. Una variable de entorno definida, aunque esté vacía, no la pisa phpdotenv. Además, declarar en el plan que corre con un `.env` copiado de `.env.example` y `key:generate`, como en CI, y dejarlo probado así en `verificacion.txt`.

2. **El test «el candado corre en el mismo proceso del respaldo, nunca en cola» pasa aunque la clase no exista.** `is_subclass_of()` sobre una clase inexistente devuelve `false`, así que si alguien borra o renombra el listener este test sigue en verde.
   - **Corrección exacta:** dejarlo así:
     ```php
     expect(class_exists(ExigirRespaldoCifradoEnProduccion::class))->toBeTrue()
         ->and(is_subclass_of(ExigirRespaldoCifradoEnProduccion::class, ShouldQueue::class))->toBeFalse();
     ```
   - Ajustar el rojo esperado en consecuencia: ese caso pasa a fallar antes de implementar. Combinado con la objeción 1, queda «fallan 14 de 15».
   - En el texto del rojo, sacar este caso de la lista de los que «pasan desde antes».

CRITICA: OBJECIONES
