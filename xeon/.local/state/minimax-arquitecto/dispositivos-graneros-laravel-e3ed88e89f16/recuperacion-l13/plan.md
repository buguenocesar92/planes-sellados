# Plan: los 20 tests rojos del PR #144 (Filament 5.12 y Livewire 4.4.10) — dispositivos-graneros

Rama `bugfix/claude-laravel-13441-20261128`, worktree `/home/cesar/ai-worktrees/dispositivos-graneros-laravel`,
HEAD `b730012`. PR muni-graneros/dispositivos-graneros #144. **Zona sensible (auth: recuperación de contraseña y
segundo factor).** Solo local: commits locales, sin push ni PR (los publica el arquitecto).

Versión 2 del plan: corrige las 8 objeciones de `critica-plan.md` (ver «Respuesta a la crítica» al final).

## Diagnóstico

El CI del PR (run 46243840131, job «Pint + Pest») termina con `20 failed`: 18 en
`tests/Feature/TopePorCuentaEnRecuperacionTest.php` y 2 en `tests/Feature/MfaDelPaqueteTest.php`. Pint y PHPStan
pasan. Reproducido en local por el arquitecto (ver «Evidencia»).

**No es Laravel.** `origin/develop` ya está en Laravel 13 (`laravel/framework` v13.42.0); la rama solo toca
`composer.lock` y `public/{js,css,fonts}/filament/`. El salto 13.42.0 → 13.44.1 no interviene: ni el broker de
contraseñas, ni `RateLimiter`, ni `Cache::lock`, ni los prefijos de caché cambiaron de API, y el CSRF
(`PreventRequestForgery`) se salta entero bajo PHPUnit (`runningUnitTests()`,
`vendor/laravel/framework/src/Illuminate/Foundation/Http/Middleware/PreventRequestForgery.php:99`). Rompen los dos
paquetes que arrastró el mismo `composer update`:

| Paquete | develop | rama |
|---|---|---|
| `filament/filament` (y `filament/notifications`) | v5.10.1 | v5.12.0 |
| `livewire/livewire` | v4.4.8 | v4.4.10 |

Las dos roturas están **en el arnés de los tests**, no en el código de la aplicación: los tests miraban dos detalles
internos de los paquetes que cambiaron de forma.

### Causa 1 — 18 tests: Filament 5.12 ya no deja los avisos en la sesión

- `tests/Feature/TopePorCuentaEnRecuperacionTest.php:88` lee la respuesta con
  `session()->pull('filament.notifications', [])` y la línea 93 usa `$avisos[0]`.
- En Filament 5.10.1, `Notification::send()` hacía `session()->push('filament.notifications', $this->toArray())`.
- En Filament 5.12.0, `Notification::send()` hace `app(NotificationMailbox::class)->push($this->toArray())`
  (`vendor/filament/notifications/src/Notification.php:173`). El aviso queda **pendiente en memoria** en el buzón
  (`NotificationMailbox`, `scoped` en `NotificationsServiceProvider.php:34`) y lo publica en la **caché** el middleware
  global `PublishNotifications` (`vendor/filament/notifications/src/Http/Middleware/PublishNotifications.php:14-56`,
  antepuesto al kernel en `NotificationsServiceProvider.php:48`) al cerrar la respuesta HTTP: llama a
  `$mailbox->flush($batch)` y, en una respuesta de Livewire, añade la cabecera `X-Filament-Notifications: <lote>` y
  los campos JSON `filamentNotificationBatch` y `filamentNotifications`. El navegador lo consume con
  `NotificationMailbox::pull([$lote])` (`Livewire/Notifications.php:83-90`). En la sesión solo queda la dirección del
  buzón: `session('filament.notifications')` es `['mailbox' => '<hmac>']` (`NotificationMailbox.php:37-54`).
- Por eso `expect($avisos)->toHaveCount(1)` pasa (un elemento: `mailbox`) y la línea 93 revienta con
  `ErrorException: Undefined array key 0` en los 18 tests que pasan por `solicitarRecuperacionDesde()` (líneas
  77-96). Los 3 que no lo usan siguen verdes.
- `app/Filament/Pages/Auth/SolicitarRecuperacion.php` **no tiene nada que corregir**: sigue llamando a
  `getSentNotification(...)?->send()` (línea 152) y `getRateLimitedNotification(...)?->send()` (línea 111).
- El cliente de pruebas de Livewire (`->call()`) corre **sin middleware**
  (`vendor/livewire/livewire/src/Features/SupportTesting/RequestBroker.php:30`, `->withoutMiddleware()`), así que
  ningún test actual ejercita `PublishNotifications`. Por eso la Tarea 1 suma un test por HTTP real.

### Causa 2 — 2 tests: Livewire 4.4.10 firma en el snapshot el origen y la ruta

- `tests/Feature/MfaDelPaqueteTest.php:156-182` (`actualizacionLivewireDesde()`) toma un snapshot real de
  `VerificarMfa`, le reescribe `memo.path` y `memo.method` (líneas 169-170) para simular `/admin/usuarios`, lo vuelve
  a firmar con `Checksum::generate()` y lo manda al endpoint de actualización.
- Livewire 4.4.10 endureció `PersistentMiddleware`
  (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php`): al deshidratar guarda
  `memo.origin` y `memo.route` (`['uri' => …, 'domain' => …]`, líneas 43-44) y al recibir responde **404** si faltan
  (línea 104), si el origen no es el de la petición (línea 115) o si la ruta de `memo.path` no es la firmada en
  `memo.route` (línea 195). El snapshot del test trae el `memo.route` del montaje de prueba → 404 antes de cualquier
  middleware.
- Además, la crítica tiene razón en que el helper manda `'calls' => []`
  (`MfaDelPaqueteTest.php:179`): `HandleComponents::update()` no ejecuta ningún método
  (`vendor/livewire/livewire/src/Mechanisms/HandleComponents/HandleComponents.php:219-226`). Los dos tests miden el
  middleware persistente (redirect / 200), no una acción. La Tarea 2 suma llamadas reales a `reenviar` con su efecto.
- `reenviar()` de `VerificarMfa`
  (`vendor/muni-graneros/laravel-muni-mfa/src/Livewire/VerificarMfa.php:583-667`) es el método con efecto
  observable: sin el segundo factor superado manda un `CodigoDeAcceso` nuevo y cambia `two_factor_code`; con el
  segundo factor superado no manda nada y llama a `redirectAfterVerification()` (línea 595-596), que deja un
  `effects.redirect` dentro de una respuesta 200.

### Imports `Hash` y `Password` (objeción 1): no faltan

`TopePorCuentaEnRecuperacionTest.php` no declara namespace, así que `Hash::forgetDrivers()` (línea 128) y
`Password::shouldReceive()` (línea 533) resuelven a `\Hash` y `\Password`, los alias de fachada que Laravel registra
por defecto (`vendor/laravel/framework/config/app.php:186`, `'aliases' => Facade::defaultAliases()`, que incluye
`'Hash'` y `'Password'`, `Facade.php:296` y `:305`; `config/app.php` del proyecto no redefine `aliases`). Prueba
empírica: la línea base de abajo falla en esos dos tests con `Undefined array key 0` (el helper), no con
`Class "Hash" not found`; y en la validación del arreglo (sin agregar esos imports) los dos tests pasan:
`mantiene el trabajo bcrypt de producción por debajo del piso común` (usa `Hash`) y
`neutraliza una excepción del broker y registra solo clase y huella` (usa `Password`). **No se agregan.**

### CSRF de Laravel 13: no está implicado

`PreventRequestForgery::hasValidOrigin()` ya está en el Laravel de develop; no participa en ninguno de los 20 fallos.
El patrón `ExigirTokenCsrf` de plataforma-graneros no se aplica en este plan (ver «Fuera de alcance»).

### Evidencia (registrada por el arquitecto el 2026-11-29)

Artefactos en `.superpowers/minimax/recuperacion-l13/` (ignorado por git):

**Línea base, HEAD `b730012` sin cambios** — `linea-base.log`, `linea-base.junit.xml`:

```
~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh \
  tests/Feature/TopePorCuentaEnRecuperacionTest.php tests/Feature/MfaDelPaqueteTest.php --log-junit <xml>
→ rc=2 · Tests: 20 failed, 13 passed («13 warnings»: Pest marca «!» a cada test que pasa en este entorno; misma
  marca en la validación, no es un fallo) · 33 tests, 117 assertions
→ 18 × «Undefined array key 0» (TopePorCuentaEnRecuperacionTest.php:93) · 2 × «but received 404»
```

Los 20 tests que fallan hoy (nombres exactos):

TopePorCuentaEnRecuperacionTest (18 de 21; verdes: `el panel monta la pantalla propia de solicitud, no la de
fábrica`, `la llave del tope lleva su propio prefijo, la huella canónica y nunca el correo`, `la configuración de
autenticación conserva las claves de fábrica y suma la del reloj`):

1. cuatro solicitudes con variantes del correo desde cuatro direcciones mandan tres correos y la cuarta responde igual
2. una cuenta que no existe no recibe nada, no gasta cupo y la pantalla responde exactamente igual
3. el freno de un minuto del broker tampoco se delata: misma pantalla, sin segundo correo y sin gastar cupo
4. tres solicitudes en menos de un minuto mandan un solo correo y gastan un solo lugar del cupo
5. pasada la hora la cuenta vuelve a recibir el correo
6. el freno por dirección de origen sigue vivo, va antes que el tope por cuenta y no gasta cupo de nadie
7. ninguna llave de la caché contiene el correo
8. una petición que no alcanza el candado no manda correo y responde igual
9. un correo que no pasa la validación no gasta el cupo ni manda correo
10. el tope alcanzado y la cuenta inexistente tardan lo mismo que una solicitud aceptada
11. mantiene el trabajo bcrypt de producción por debajo del piso común
12. el rechazo por tope queda en el registro de actividad con la huella de la cuenta y sin el correo
13. registra el tope con la huella canónica para variantes Unicode y no abre otro cupo
14. si el correo no se puede encolar ni enviar, la pantalla responde igual, no se gasta cupo y el registro no lleva el correo
15. neutraliza una excepción del broker y registra solo clase y huella
16. neutraliza un fallo del candado sin crear ni reducir cupo
17. neutraliza un fallo del registro de actividad
18. las formas de ancho completo consumen el mismo cupo y producen la misma secuencia de respuestas

MfaDelPaqueteTest (2 de 12; los otros 10 verdes):

19. sin el segundo factor, una acción real del panel no llega a ejecutarse
20. verificado el segundo factor, la acción real del panel sí pasa

**Validación del arreglo de este plan** — `validacion.log`, `validacion.junit.xml`, parche exacto en
`arreglo-validado.diff` (sha256 `647a3f4f52ef6e29c9734b12e1e541264ae79ecb06c7a83520e2543cde3eb720`), aplicado en el
worktree desechable `~/ai-worktrees/_tmp-disp-l13-val` (mismo HEAD `b730012`, mismo vendor) y pasado por
`vendor/bin/pint --dirty --format agent` (sin cambios de fondo):

```
mismo comando → rc=0 · 37 tests, 0 failed, 289 assertions
TopePorCuentaEnRecuperacionTest 22/22 (21 existentes + 1 nuevo) · MfaDelPaqueteTest 15/15 (12 existentes + 3 nuevos)
```

Cuerpos de los `it(...)` existentes: los hashes de `cuerpos-it.php` sobre el parche coinciden 21/21 y 12/12 con los
de la base (`cuerpos-base-Tope.txt`, `cuerpos-base-Mfa.txt`).

## Patrones de diseño (Refactoring Guru)

No. Son ajustes del arnés de pruebas a la forma nueva de dos paquetes y tres tests nuevos; no hay código de
aplicación que diseñar. (El doble de la Tarea 1 es un espía por subclase anónima, local al helper.)

## Herramientas del plan (no se modifican)

Todo en `.superpowers/minimax/recuperacion-l13/`. El constructor **no edita** ninguno de estos archivos.

- `pest-con-db.sh [args de pest]` — Pest contra una MariaDB y un Redis desechables (los del CI), configuración por
  variables de entorno, **sin `.env`**. Cada contenedor que crea lleva la etiqueta
  `recuperacion-l13.dueno=pest-con-db` y su ID completo queda en `contenedores.txt`. Solo reutiliza un contenedor
  cuyo ID esté en ese archivo **y** lleve la etiqueta; si hay un `disp-l13-db`/`disp-l13-redis` ajeno, se detiene con
  rc 9 sin tocarlo. `pest-con-db.sh --limpiar` borra solo los IDs anotados que lleven la etiqueta.
  (Hoy `contenedores.txt` anota los dos que creó el arquitecto: `cca4c9b15d45…` db y `c3d14eff3328…` redis.)
- `cuerpos-it.php <archivo|->` — una línea `<sha256>  <descripción>` por cada `it(...)` de nivel superior, con el
  texto completo de la llamada. Solo tokeniza; no ejecuta el archivo. Con `cuerpos-it.php <archivo> <base.txt> <N>`
  compara: rc 0 solo si todas las líneas de `base.txt` siguen idénticas y hay exactamente N `it(...)`.
- `cuerpos-base-Tope.txt`, `cuerpos-base-Mfa.txt` — esa salida sobre `git show b730012:<archivo>`.
- `junit.py exacto <xml> <N>` (rc 0 si hay exactamente N tests y todos verdes) y
  `junit.py sin-fallos-nuevos <base.xml> <final.xml>`. Solo lee XML. Correrlo con `python3 -I`.

Prefijo de los comandos (abreviado `PD` abajo; escribirlo completo en cada comando):
`PD=.superpowers/minimax/recuperacion-l13`.

Binario: `php` del sistema (8.4, dentro de `"php": "^8.4"`). `php85` de dev26 corre sin red y no sirve acá.

Todo comando de verificación se registra con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-l13 <N|final> [--rojo] '<comando>'`.
Los informes JUnit van a `.superpowers/minimax/recuperacion-l13/junit-<etiqueta>.xml` (ignorado por git).

## Reglas para las dos tareas (zona sensible)

- **Solo se tocan los dos archivos de test.** Nada de `app/`, `config/`, `bootstrap/`, `routes/`, `composer.*`,
  `public/`, workflows ni las herramientas del plan.
- **Ningún test existente se borra, se salta (`skip`, `todo`), se renombra ni cambia un byte.** Lo comprueba el hash
  de cada `it(...)`. Solo cambian los helpers indicados, sus docblocks/comentarios, los `use` indicados, y se
  **agregan al final** los tests nuevos indicados, con el texto exacto de este plan.
- No se relaja nada para «hacer pasar»: nada de `withoutMiddleware`, `withoutExceptionHandling`, `Notification::fake`
  de Filament, ni apagar el middleware persistente, ni fijar versiones viejas de los paquetes.
- No se agregan `use Illuminate\Support\Facades\Hash;` ni `use Illuminate\Support\Facades\Password;` (ver
  diagnóstico: resuelven por alias y está probado).
- Si después del cambio queda algún test rojo en estos archivos, **se detiene y se reporta con la salida**: no se
  ajusta ninguna aserción.
- Formato: `vendor/bin/pint --dirty --format agent` (regla de `AGENTS.md:149-154`). **Nunca `--test`.**

## Tarea 1: el helper de recuperación lee el buzón de Filament 5.12, y un test HTTP prueba la publicación

Archivo: `tests/Feature/TopePorCuentaEnRecuperacionTest.php`.

### Paso 0 — línea base de la suite completa (antes de tocar nada)

`verificar.sh recuperacion-l13 1 --rojo '~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh --log-junit .superpowers/minimax/recuperacion-l13/junit-suite-base.xml'`

Es la línea base de toda la suite contra la que se compara el «Final». Se espera rc ≠ 0 (al menos los 20 de arriba).
Si el informe no lista los 20 tests de la «Evidencia» como rojos, detenerse y reportar.

### Rojo

`verificar.sh recuperacion-l13 1 --rojo '~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh tests/Feature/TopePorCuentaEnRecuperacionTest.php'`
→ 18 fallos `Undefined array key 0`, 3 verdes.

### Cambio

1. Imports, cada uno en su lugar alfabético del bloque `use` (y nada más en ese bloque):
   - `use Filament\Notifications\NotificationMailbox;` (después de `use Filament\Facades\Filament;`)
   - `use Illuminate\Http\Request;` (después de `use Illuminate\Foundation\Testing\RefreshDatabase;`)
   - `use Livewire\Mechanisms\HandleComponents\Checksum;` y
     `use Livewire\Mechanisms\HandleRequests\HandleRequests;` (después de `use Livewire\Livewire;`)
2. Docblock de `solicitarRecuperacionDesde()` (líneas 71-73): reemplazar

   ```
    * ya montada y se llama a «request()» en proceso. La respuesta en pantalla es
    * lo que Filament dejó en la sesión («filament.notifications»), sin el «id»
    * aleatorio, más el estado del formulario tras la solicitud.
   ```

   por

   ```
    * ya montada y se llama a «request()» en proceso. La respuesta en pantalla es
    * el aviso que la pantalla entregó al buzón de avisos de Filament
    * («NotificationMailbox»), sin el «id» aleatorio, más el estado del formulario
    * tras la solicitud.
   ```

3. En `solicitarRecuperacionDesde()`, reemplazar exactamente

   ```php
       $componente->request();

       /** @var list<array<string, mixed>> $avisos */
       $avisos = session()->pull('filament.notifications', []);
   ```

   por

   ```php
       // Filament 5.12 ya no deja los avisos en la sesión: «send()» los entrega al
       // buzón de la petición (NotificationMailbox), que los publica en la caché al
       // cerrar la respuesta HTTP. Acá no hay respuesta HTTP —«request()» corre en
       // proceso—, así que se escucha la entrega misma: un buzón que anota lo que
       // recibe y delega en el de verdad. No toca la caché: los tests que la
       // simulan o la inspeccionan siguen midiendo solo lo que hace la pantalla.
       // Que el aviso llegue publicado a la respuesta HTTP lo prueba aparte
       // «el aviso de la solicitud sale publicado en la respuesta HTTP…».
       $buzon = new class extends NotificationMailbox
       {
           /** @var list<array<string, mixed>> */
           public array $recibidos = [];

           public function push(array $notification): void
           {
               $this->recibidos[] = $notification;

               parent::push($notification);
           }
       };

       app()->instance(NotificationMailbox::class, $buzon);

       try {
           $componente->request();
       } finally {
           // La siguiente petición vuelve a resolver el buzón de fábrica.
           app()->forgetInstance(NotificationMailbox::class);
       }

       $avisos = $buzon->recibidos;
   ```

   La línea `expect($avisos)->toHaveCount(1, 'cada solicitud deja exactamente un aviso en pantalla');` y el `return`
   quedan idénticos.

   Por qué un espía y no `flush()` + `pull()` del buzón real en el helper: esos dos métodos escriben y leen en
   `Cache::store(...)` con candado, y este archivo tiene un test que reemplaza la fachada `Cache` por un mock
   (`neutraliza un fallo del candado`, líneas 552-575) y otro que cuenta las llaves de la caché (`ninguna llave de la
   caché contiene el correo`, líneas 243-258). El helper no puede meter llamadas propias a la caché en medio de lo
   que esos tests miden. La publicación real la prueba el test nuevo del paso 4, aislado.

4. Agregar **al final del archivo** (después del último `});`, separado por una línea en blanco) exactamente:

   ```php
   /**
    * Lo que el helper de arriba no ve: que el aviso llegue de verdad a quien lo
    * pide. En Filament 5.12 «send()» solo lo deja pendiente en el buzón de la
    * petición; lo publica el middleware global «PublishNotifications» al cerrar la
    * respuesta, que marca la respuesta de Livewire con un lote, y el navegador lo
    * consume con ese lote. Acá viaja una petición HTTP real al endpoint de
    * actualización de Livewire —con todo el middleware, no el cliente de pruebas,
    * que lo apaga— y se consume el lote igual que el componente de avisos.
    */
   it('el aviso de la solicitud sale publicado en la respuesta HTTP y se consume una sola vez', function () {
       $snapshot = livewire(SolicitarRecuperacion::class)->snapshot;

       // El snapshot de prueba trae el origen y la ruta del montaje de prueba: se
       // firman los de la pantalla de verdad, como los firma Livewire 4.4.10.
       $path = route('filament.admin.auth.password-reset.request', absolute: false);
       $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));

       $snapshot['memo']['path'] = ltrim($path, '/');
       $snapshot['memo']['method'] = 'GET';
       $snapshot['memo']['origin'] = Request::create(url('/'))->getSchemeAndHttpHost();
       $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
       unset($snapshot['checksum']);
       $snapshot['checksum'] = Checksum::generate($snapshot);

       $respuesta = $this->withHeaders(['X-Livewire' => 'true'])
           ->postJson(app(HandleRequests::class)->getUpdateUri(), [
               'components' => [[
                   'snapshot' => json_encode($snapshot),
                   'updates' => ['data.email' => 'ana@ejemplo.invalid'],
                   'calls' => [['method' => 'request', 'params' => []]],
               ]],
           ]);

       $respuesta->assertOk();

       $lote = $respuesta->headers->get('X-Filament-Notifications');

       expect($lote)->toBeString()->not->toBeEmpty()
           ->and($respuesta->json('filamentNotificationBatch'))->toBe($lote)
           ->and($respuesta->json('filamentNotifications'))->toBeTrue();

       Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

       $publicados = app(NotificationMailbox::class)->pull([$lote]);

       expect($publicados)->toHaveCount(1)
           ->and($publicados[0]['status'])->toBe('success')
           ->and($publicados[0]['title'])->toBe(__('passwords.sent'))
           ->and(app(NotificationMailbox::class)->pull([$lote]))->toBe([]);
   });
   ```

   Qué prueba: la petición pasa por el middleware global real; `PublishNotifications` publica el aviso con un lote
   (cabecera + JSON); el aviso publicado es el de «correo enviado» y se consume una sola vez. Si `PublishNotifications`
   no corriera o no publicara, `$lote` sería `null` o `pull` devolvería `[]`.

5. `vendor/bin/pint --dirty --format agent`.

### Aceptación

**22/22 verdes** en el archivo (los 21 existentes + el nuevo), rc 0. Los 21 `it(...)` existentes con el mismo hash
que en la base; exactamente 1 `it(...)` nuevo, con la descripción de arriba.

### Verificación (cada una con `verificar.sh recuperacion-l13 1 '<comando>'`)

1. `~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh tests/Feature/TopePorCuentaEnRecuperacionTest.php --log-junit .superpowers/minimax/recuperacion-l13/junit-tarea1.xml`
2. `python3 -I .superpowers/minimax/recuperacion-l13/junit.py exacto .superpowers/minimax/recuperacion-l13/junit-tarea1.xml 22`
3. Cuerpos de los `it(...)`: los 21 de la base intactos (mismo hash) y exactamente 22 en total, el nuevo con su
   nombre:
   `php .superpowers/minimax/recuperacion-l13/cuerpos-it.php tests/Feature/TopePorCuentaEnRecuperacionTest.php .superpowers/minimax/recuperacion-l13/cuerpos-base-Tope.txt 22 && php .superpowers/minimax/recuperacion-l13/cuerpos-it.php tests/Feature/TopePorCuentaEnRecuperacionTest.php | grep -qF "'el aviso de la solicitud sale publicado en la respuesta HTTP y se consume una sola vez'"`
   (validado por el arquitecto sobre el parche: `it(...): 22 (esperados 22), de la base intactos: 21/21`, rc 0).
4. La aserción del helper sigue igual:
   `grep -qF "expect(\$avisos)->toHaveCount(1, 'cada solicitud deja exactamente un aviso en pantalla');" tests/Feature/TopePorCuentaEnRecuperacionTest.php`
5. Sin imports nuevos de `Hash`/`Password` ni rastros de relajación (cuenta 0 líneas añadidas):
   `git -c core.fsmonitor= diff HEAD -- tests/Feature/TopePorCuentaEnRecuperacionTest.php | grep -cE '^\+.*(Facades.(Hash|Password);|withoutMiddleware|withoutExceptionHandling|->skip\(|->todo\(|markTestSkipped)' | grep -qx 0`
6. `vendor/bin/pint --dirty --format agent` (rc 0; si reformatea, repetir las verificaciones 1-3).

Commit: `git -c core.fsmonitor= commit --only -m "<mensaje>" -- tests/Feature/TopePorCuentaEnRecuperacionTest.php`,
mensaje en español, por ejemplo: `test(recuperacion): el arnés lee el buzón de Filament 5.12 y un test HTTP prueba
que el aviso se publica`. Sin atribución a IA.

## Tarea 2: el snapshot del test de MFA lleva origen y ruta, y una llamada real a `reenviar` mide el efecto

Archivo: `tests/Feature/MfaDelPaqueteTest.php`.

### Rojo

`verificar.sh recuperacion-l13 2 --rojo '~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh tests/Feature/MfaDelPaqueteTest.php'`
→ 2 fallos con 404, 10 verdes.

### Cambio

1. Comentario de cabecera de la sección (líneas 144-147): reemplazar

   ```
   // Dos cosas que no se pueden hacer «a ojo»: el endpoint lleva un hash derivado
   // de la APP_KEY (la ruta literal «/livewire/update» daría 404 siempre), y el
   // snapshot va firmado con el mismo checksum del navegador (uno inventado se
   // rechaza ANTES del middleware y daría verde por el motivo equivocado).
   ```

   por

   ```
   // Tres cosas que no se pueden hacer «a ojo»: el endpoint lleva un hash derivado
   // de la APP_KEY (la ruta literal «/livewire/update» daría 404 siempre), el
   // snapshot va firmado con el mismo checksum del navegador (uno inventado se
   // rechaza ANTES del middleware y daría verde por el motivo equivocado), y desde
   // Livewire 4.4.10 el snapshot lleva firmados el origen y la ruta que dibujó el
   // componente: tienen que ser los de la página que se simula.
   ```

2. Firma y docblock de `actualizacionLivewireDesde()` (líneas 150-156): reemplazar

   ```php
    * hubiera montado en $path: el middleware persistente se toma de esa ruta.
    *
    * @param  array<string, mixed>  $snapshotBase
    */
   function actualizacionLivewireDesde(array $snapshotBase, string $path): TestResponse
   ```

   por

   ```php
    * hubiera montado en $path: el middleware persistente se toma de esa ruta.
    * «$calls» son las llamadas a métodos del componente que viajan con ella.
    *
    * @param  array<string, mixed>  $snapshotBase
    * @param  list<array{method: string, params: list<mixed>}>  $calls
    */
   function actualizacionLivewireDesde(array $snapshotBase, string $path, array $calls = []): TestResponse
   ```

   (El valor por omisión `[]` deja a los dos tests existentes exactamente como hoy.)

3. Línea 161: `app('router')->getRoutes()->match(Request::create($path, 'GET'));` pasa a
   `$ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));`

4. Después de `$snapshot['memo']['method'] = 'GET';` (línea 170) y antes de `unset($snapshot['checksum']);`:

   ```php
       // Livewire 4.4.10 firma además de dónde salió el componente: el origen y la
       // ruta que lo dibujó. Un snapshot cuyo «path» resuelve a otra ruta que la
       // firmada recibe 404 antes de que corra ningún middleware, y el caso de
       // abajo quedaría verde —o rojo— por el motivo equivocado.
       $snapshot['memo']['origin'] = Request::create(url('/'))->getSchemeAndHttpHost();
       $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
   ```

   El orden de las claves de `route` (`uri`, `domain`) es el de `PersistentMiddleware::getRouteContext()` y la
   comparación es estricta (`!==`): no invertirlo.

5. Línea 179: `'calls' => [],` pasa a `'calls' => $calls,`.

6. Agregar **al final del archivo** (después del último `});`, separado por una línea en blanco) exactamente:

   ```php
   // Las dos de arriba miran la respuesta: que el middleware persistente corte o
   // deje pasar. Estas dos llaman a un método de verdad del componente
   // («reenviar», que manda un código nuevo y cambia la huella guardada) y miran
   // su EFECTO: sin el segundo factor no corre; con él, corre.

   it('sin el segundo factor, «reenviar» llamado desde el panel no corre: ni otro código ni otra huella', function () {
       $snapshot = snapshotDeSesionSinVerificar($this->usuario);
       $huella = (string) $this->usuario->fresh()->two_factor_code;

       // Montar la pantalla ya mandó el primer código.
       Notification::assertSentToTimes($this->usuario, CodigoDeAcceso::class, 1);

       actualizacionLivewireDesde($snapshot, '/admin/usuarios', [['method' => 'reenviar', 'params' => []]])
           ->assertRedirect(route('mfa.verify'));

       Notification::assertSentToTimes($this->usuario, CodigoDeAcceso::class, 1);
       expect((string) $this->usuario->fresh()->two_factor_code)->toBe($huella);
   });

   it('verificado el segundo factor, «reenviar» llamado desde el panel sí corre', function () {
       $snapshot = snapshotDeSesionSinVerificar($this->usuario);

       MarcaDeVerificacion::marcar();

       $respuesta = actualizacionLivewireDesde($snapshot, '/admin/usuarios', [['method' => 'reenviar', 'params' => []]]);

       // Con el segundo factor ya superado, «reenviar» no pide código: saca de la
       // pantalla. Ese redirect viaja como EFECTO del componente dentro de un 200
       // (lo puso el método), no como un 302 de un middleware.
       $respuesta->assertOk();

       expect($respuesta->json('components.0.effects.redirect'))->toBeString()
           ->not->toBe(route('mfa.verify'));
   });

   it('contraprueba: la misma llamada desde la pantalla de verificación sí manda otro código', function () {
       // Sin esto, las dos de arriba podrían pasar con un «reenviar» que nunca
       // manda nada: acá corre en su propia ruta (sin «mfa») y el efecto se ve.
       $snapshot = snapshotDeSesionSinVerificar($this->usuario);
       $huella = (string) $this->usuario->fresh()->two_factor_code;

       actualizacionLivewireDesde($snapshot, '/verificar-mfa', [['method' => 'reenviar', 'params' => []]])
           ->assertOk();

       Notification::assertSentToTimes($this->usuario, CodigoDeAcceso::class, 2);
       expect((string) $this->usuario->fresh()->two_factor_code)->not->toBe($huella);
   });
   ```

   Qué prueban juntos: sin el segundo factor, la llamada real a `reenviar` desde una página del panel no se ejecuta
   (ni correo nuevo ni huella nueva); con el segundo factor, se ejecuta (efecto `redirect` del método en un 200); y la
   contraprueba demuestra que, cuando `reenviar` corre sin segundo factor, el efecto que la primera dice no ver sí
   se ve (2 correos, huella distinta). No se toca `snapshotDeSesionSinVerificar()` ni ningún `it(...)` existente.

7. `vendor/bin/pint --dirty --format agent`.

### Aceptación

**15/15 verdes** en el archivo (los 12 existentes + los 3 nuevos), rc 0. En particular:

- los dos existentes: sin el segundo factor, **redirect a `mfa.verify`** (lo da `ExigirSegundoFactor` como
  persistente, no un 404 de Livewire); con `MarcaDeVerificacion::marcar()`, **200**;
- los tres nuevos como se describe arriba.

Si el redirect a `mfa.verify` no aparece, o la primera nueva ve un segundo correo, **no se ajusta el test**: se
reporta, porque significaría que el segundo factor dejó de aplicarse a las acciones del panel.

### Verificación (cada una con `verificar.sh recuperacion-l13 2 '<comando>'`)

1. `~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh tests/Feature/MfaDelPaqueteTest.php --log-junit .superpowers/minimax/recuperacion-l13/junit-tarea2.xml`
2. `python3 -I .superpowers/minimax/recuperacion-l13/junit.py exacto .superpowers/minimax/recuperacion-l13/junit-tarea2.xml 15`
3. `php .superpowers/minimax/recuperacion-l13/cuerpos-it.php tests/Feature/MfaDelPaqueteTest.php .superpowers/minimax/recuperacion-l13/cuerpos-base-Mfa.txt 15`
   (validado sobre el parche: `it(...): 15 (esperados 15), de la base intactos: 12/12`, rc 0; sobre HEAD sin cambios
   da rc 1).
4. `git -c core.fsmonitor= diff HEAD -- tests/Feature/MfaDelPaqueteTest.php | grep -cE '^\+.*(withoutMiddleware|withoutExceptionHandling|->skip\(|->todo\(|markTestSkipped)' | grep -qx 0`
5. `vendor/bin/pint --dirty --format agent` (rc 0; si reformatea, repetir 1-3).

Commit: `git -c core.fsmonitor= commit --only -m "<mensaje>" -- tests/Feature/MfaDelPaqueteTest.php`, por ejemplo:
`test(mfa): el snapshot lleva origen y ruta de Livewire 4.4.10 y una llamada real a reenviar mide el efecto`. Sin
atribución a IA.

## Final

Registrar con `verificar.sh recuperacion-l13 final '<comando>'`:

1. Suite completa:
   `~/bin/carga-segura disp-l13 -- bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh --log-junit .superpowers/minimax/recuperacion-l13/junit-suite-final.xml`
   (su rc puede ser ≠ 0 si hay fallos ajenos que ya estaban en la base; el criterio es el punto 2).
2. `python3 -I .superpowers/minimax/recuperacion-l13/junit.py sin-fallos-nuevos .superpowers/minimax/recuperacion-l13/junit-suite-base.xml .superpowers/minimax/recuperacion-l13/junit-suite-final.xml`
   → rc 0: ningún rojo nuevo respecto de la base del Paso 0 y ningún rojo en los dos archivos del plan. Un rojo ajeno
   que ya estaba en la base no se arregla acá: se reporta con su salida.
3. `~/bin/carga-segura disp-l13 -- ./vendor/bin/phpstan analyse --memory-limit=2G`
4. `vendor/bin/pint --dirty --format agent` (rc 0, sin archivos reformateados).
5. `git -c core.fsmonitor= diff --name-only b730012..HEAD | grep -cvE '^tests/Feature/(TopePorCuentaEnRecuperacionTest|MfaDelPaqueteTest)\.php$' | grep -qx 0`
6. Escáneres estáticos **solo sobre los dos archivos tocados**, contra la base (nunca sobre `.`):
   - `red-team-fuzzer --base b730012 tests/Feature/TopePorCuentaEnRecuperacionTest.php`
   - `red-team-fuzzer --base b730012 tests/Feature/MfaDelPaqueteTest.php`
   - `universal-pattern-detector --with-semgrep --base b730012 tests/Feature/TopePorCuentaEnRecuperacionTest.php`
   - `universal-pattern-detector --with-semgrep --base b730012 tests/Feature/MfaDelPaqueteTest.php`
   Salida 1 = hallazgo alto: se reporta con la salida (no se cambia ninguna aserción para callarlo).
7. Limpieza (no se registra como verificación):
   `bash .superpowers/minimax/recuperacion-l13/pest-con-db.sh --limpiar` — borra solo los contenedores cuyo ID está
   en `contenedores.txt` y llevan la etiqueta `recuperacion-l13.dueno=pest-con-db`. **Nunca** `docker rm` por nombre.

## Fuera de alcance

- Push, PR, CI y merge. `composer.json`, `composer.lock`, versiones de paquetes y los assets de `public/`.
- Cualquier cambio en `app/` (incluida `SolicitarRecuperacion`), `config/`, `bootstrap/app.php` y los proveedores:
  el cupo, el candado, el Timebox, la respuesta única y el segundo factor quedan exactamente como están.
- CSRF de Laravel 13 (`PreventRequestForgery` acepta `Sec-Fetch-Site: same-origin`) y el patrón `ExigirTokenCsrf` de
  plataforma-graneros: viene de develop, no causa estos fallos y merece su propio plan.
- El job «Playwright E2E» del mismo run (16 pasaron, 1 inestable por `page.waitForURL`, cancelado por tiempo).
- Que Filament 5.12 entregue los avisos por la caché (`filament.cache_store`, por defecto el store principal) y no por
  la sesión: comportamiento del paquete en producción; se anota como riesgo para el arquitecto y no se configura acá.
- La marca «!» (warning) que Pest pone a cada test que pasa en este entorno: está igual en la línea base, no es de
  este cambio.
- El worktree desechable de validación del arquitecto (`~/ai-worktrees/_tmp-disp-l13-val`): no lo usa el constructor.
- Los fallos de la suite que ya existían sin relación con estos dos archivos.

## Respuesta a la crítica

1. **Imports de `Hash` y `Password` — rechazada.** El archivo no tiene namespace: `Hash` y `Password` resuelven a los
   alias globales que Laravel registra por defecto (`vendor/laravel/framework/config/app.php:186`,
   `Facade.php:296,305`; el `config/app.php` del proyecto no los quita). Probado: la línea base falla en esos tests
   por `Undefined array key 0`, no por clase inexistente, y con el arreglo sin esos imports los dos tests que los usan
   pasan (`validacion.junit.xml`). Agregar imports no cambia nada; el plan prohíbe agregarlos para no ensanchar el
   diff. Sí se aplica la segunda mitad: se exige 22/22 ejecutados y verdes (`junit.py exacto … 22`).
2. **Evidencia no verificable — aplicada.** El arquitecto corrió la reproducción: comando, rc 2, 20 failed / 13
   passed, y la lista exacta de los 20 en «Evidencia», con `linea-base.log` y `linea-base.junit.xml`. La validación
   del arreglo (rc 0, 37/37) queda en `validacion.*` y el parche exacto en `arreglo-validado.diff` con su sha256. La
   aceptación exige 22/22 y 15/15 por JUnit. El marcador `LINEA_BASE_SUITE` se reemplaza por el Paso 0 de la
   Tarea 1 (JUnit de la suite completa antes de tocar nada) y la comparación mecánica `junit.py sin-fallos-nuevos`.
3. **La Tarea 1 no prueba la publicación — aplicada.** Nuevo test que manda una petición HTTP real al endpoint de
   Livewire (con todo el middleware global; el cliente de pruebas lo apaga, `RequestBroker.php:30`) y comprueba lo
   que de verdad ofrece Filament 5.12: cabecera `X-Filament-Notifications` y `filamentNotificationBatch` con el lote
   que añade `PublishNotifications`, `filamentNotifications: true`, y que `NotificationMailbox::pull([$lote])`
   devuelve el aviso de «correo enviado» una sola vez. Validado en verde. El helper sigue con el espía (razón en el
   paso 3: los tests que mockean o cuentan la caché).
4. **La Tarea 2 no ejecuta una acción — aplicada.** El helper acepta `$calls` (por omisión `[]`, los dos tests
   existentes intactos) y tres tests nuevos llaman de verdad a `VerificarMfa::reenviar`: sin MFA desde
   `/admin/usuarios` → redirect a `mfa.verify`, sin correo nuevo y con la misma huella; con MFA → 200 con el efecto
   `redirect` que pone el propio método; contraprueba desde `/verificar-mfa` → segundo correo y huella nueva, que
   demuestra que la ausencia de efecto del primer test es medible. Validados en verde.
5. **Grep de aserciones incompleto — aplicada.** Se reemplaza por hashes del texto completo de cada `it(...)`
   (`cuerpos-it.php`, tokenizador de PHP), comparados con los de `b730012` guardados en `cuerpos-base-*.txt`, más el
   conteo exacto de `it(...)` (22 y 15). Probado que un cambio de una sola aserción (`toBe(1)` → `toBe(2)`) cambia el
   hash. La aserción del helper se fija aparte con `grep -qF` de la línea exacta.
6. **`pint --test` — aplicada.** Todas las verificaciones de formato son `vendor/bin/pint --dirty --format agent`
   (`AGENTS.md:149-154`); `--test` queda prohibido en las reglas.
7. **Escáneres sobre `.` — aplicada.** `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` corren con
   `--base b730012` y una ruta de archivo cada vez (los dos aceptan `[ruta]` = archivo, comprobado con `--help`), solo
   sobre los dos tests tocados.
8. **`docker rm -f` por nombre — aplicada.** `pest-con-db.sh` etiqueta cada contenedor que crea, anota su ID en
   `contenedores.txt`, se niega (rc 9) a reutilizar o borrar un homónimo ajeno, y `--limpiar` borra solo los IDs
   anotados con la etiqueta. Los dos contenedores sin etiqueta que había (`870cb8895e16`, `2888410c41c7`, creados a
   las 14:43 por la corrida anterior de este mismo script) los borró el arquitecto por ID antes de instalar la versión
   nueva; los actuales quedaron registrados.

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
