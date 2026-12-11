# Plan: los 4 tests rojos del PR #133 (Filament 5.12.1 y Livewire 4.4.10) — ferias-api-graneros

Rama `bugfix/claude-laravel-13441-20261128`, worktree `/home/cesar/ai-worktrees/ferias-api-graneros-laravel`,
HEAD `9fc2ed5`. PR muni-graneros/ferias-api-graneros #133. **Zona sensible (segundo factor y candado de
exportaciones).** Solo local: commits locales, sin push ni PR (los publica el arquitecto).

## Diagnóstico

El CI del PR (run 46305688136, job «Pint + Pest») termina con `4 failed, 18 skipped, 4788 passed`. PHPStan pasa.
Lo que cambió el `composer update` respecto de develop (`/home/cesar/Dev/muni/ferias-api-graneros/vendor`):

| Paquete | develop | rama |
|---|---|---|
| `filament/*` (incl. `filament/notifications`) | v5.10.3 | v5.12.1 |
| `livewire/livewire` | v4.4.8 | v4.4.10 |
| `laravel/framework` | v13.42.x | v13.44.1 |

Las dos roturas están **en el arnés de los tests**, no en `app/`: los tests reproducen a mano detalles internos de
Livewire/Filament que cambiaron de forma. Nada de `app/` se toca.

### Causa 1 — 3 tests de `tests/Feature/MfaProtegeAccionesTest.php`: Livewire 4.4.10 firma origen y ruta en el snapshot

- `actualizacionLivewireDesde()` (`tests/Feature/MfaProtegeAccionesTest.php:119-151`) toma un snapshot real de
  `App\Livewire\VerificarMfa` (montado con `livewire()`, sin ruta real), le reescribe solo `memo.path` y
  `memo.method` (líneas 138-139), lo vuelve a firmar y lo manda al endpoint de actualización con `'calls' => []`
  (línea 148).
- Livewire 4.4.10 endureció `PersistentMiddleware`
  (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php`): al deshidratar guarda
  `memo.origin` y `memo.route` (`['uri' => …, 'domain' => …]`, líneas 43-44, `getRouteContext()` 215-223) y al
  recibir responde **404** si falta alguno (líneas 98-104), si el origen no es el de la petición (línea 115) o si la
  ruta que resuelve `memo.path` no es la firmada en `memo.route` (línea 195: `routeContext !== getRouteContext($route)`).
  El snapshot del test trae `memo.route = null` (montaje de prueba, sin ruta) y `memo.path` resuelve a una ruta real
  (`/admin/usuarios`, `/verificar-mfa`) → 404 en los tres casos, **antes** de correr ningún middleware persistente.
  Por eso caen los tres que usan el helper (los 4 primeros del archivo no lo usan y siguen verdes).
- Además el helper manda `'calls' => []`: ni hoy ni antes ejecutaba un método del componente; medía solo si el
  middleware persistente corta (302) o deja pasar (200). La Tarea 1 suma llamadas reales a `reenviar()`
  (`app/Livewire/VerificarMfa.php:176-224`) con efecto observable: sin segundo factor superado manda un
  `MfaCodeNotification` nuevo y cambia `two_factor_code` (`generarYEnviarCodigo`, líneas 133-160); con el segundo
  factor superado no manda nada y llama a `redirectAfterVerification()` (líneas 186-190, 342-353), que deja un
  `effects.redirect` dentro de un 200. Igual que el caso hermano dispositivos-graneros (plan
  `recuperacion-l13`, Tarea 2), adaptado a la `VerificarMfa` propia de este repo.
- La seguridad que prueban no cambia: `TwoFactorAuthentication` sigue persistente y el arreglo solo hace que la
  petición simulada llegue al middleware; el caso «sin segundo factor» sigue exigiendo **redirect a `mfa.verify`**.

### Causa 2 — 1 test de `tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`: Filament 5.12 trae `ValidatePanelOrigin`

- El test `dos solicitudes intercaladas…` (`ExportacionesPageTest.php:322-390`) simula dos peticiones a la vez: el
  doble del candado `$primera->get()` (líneas 352-361) corre **dentro** de la primera petición Livewire una segunda
  petición completa (`pantallaDeExportaciones(...)->call('solicitar')`: montaje + 2 `set` + `call`).
- Filament 5.12 agrega `vendor/filament/filament/src/Livewire/ValidatePanelOrigin.php` (no existe en 5.10.3;
  registrado `scoped` y con `register()` en `FilamentServiceProvider.php:92,138`). Guarda por petición el contexto del
  panel (`panelContext`, `tenantContext`, `configurationContext`) y, en una petición Livewire, **lo exige al
  deshidratar**: `getPanelContext()` hace `abort_if(is_null($this->panelContext), 404)` (líneas 177-183; igual 199-205 y
  220-226). Ese estado lo vacía el evento `flush-state` (líneas 86-95).
- El cliente de pruebas de Livewire dispara `flush-state` al terminar **cada** petición
  (`vendor/livewire/livewire/src/Features/SupportTesting/SubsequentRender.php:41`, `app('livewire')->flushState()`).
  La segunda petición, anidada, termina y vacía el contexto de la primera, que sigue en curso; al deshidratarse, la
  primera responde **404**. El cliente de pruebas no lanza los `HttpException` (`RequestBroker.php:30`), arma el estado
  con el último componente deshidratado (`SubsequentRender.php:43-51`, `Render.php:14-16`), que es el de la segunda, y
  `assertHasNoErrors()` (línea 379) ve el error de la segunda: «Hay una exportación de esta feria en curso».
- Evidencia de depuración (arquitecto, worktree desechable, mismo HEAD y vendor): el orden de los candados es el
  correcto (`Cache::lock` 1 desde la primera `solicitar()`, el 2 desde la anidada, `Exportaciones.php:173`); tras la
  llamada, el `Testable` de la primera tiene **el mismo id y el mismo objeto** que la anidada
  (`EXT id despues kYEf… = INT id kYEf…`, `EXT obj 10029 INT obj 10029`) y su respuesta es
  `404 Symfony\Component\HttpKernel\Exception\NotFoundHttpException` (abort). Con la misma prueba y solo dándole a
  cada petición su propio `ValidatePanelOrigin` (el arreglo de la Tarea 2), pasa. Lo que se prueba —el candado
  serializa y hay una sola fila y un solo trabajo— queda igual; las aserciones no se tocan.
- En producción no ocurre: dos peticiones HTTP reales tienen cada una su contenedor y su `ValidatePanelOrigin`.

### Evidencia (registrada por el arquitecto el 2026-11-29)

Artefactos en `.superpowers/minimax/tests-l13/` (ignorado por git: `.gitignore:60`).

**Línea base, HEAD `9fc2ed5` sin cambios** — `linea-base.log`, `linea-base.junit.xml`:

```
~/bin/carga-segura ferias-tl13-base -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never \
  tests/Feature/MfaProtegeAccionesTest.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit <xml>
→ rc=1 · Tests: 4 failed, 18 passed (77 assertions)
→ 3 × «Expected response status code [...] but received 404.» (MfaProtegeAccionesTest.php:186, :198, :206)
→ 1 × «Component has errors: "tipo" => ["Hay una exportación de esta feria en curso. Intenta en un momento."]»
  (ExportacionesPageTest.php:379)
python3 -I .superpowers/minimax/tests-l13/junit.py rojos linea-base.junit.xml rojos-base.txt → rc 0 (exactamente esos 4)
```

Los 4 rojos (nombres exactos, también en `rojos-base.txt`):

1. `Tests\Feature\MfaProtegeAccionesTest::it sin el segundo factor, una acción real del panel no llega a ejecutarse`
2. `Tests\Feature\MfaProtegeAccionesTest::it verificado el segundo factor, la acción real del panel sí pasa`
3. `Tests\Feature\MfaProtegeAccionesTest::it la propia pantalla de verificación nunca queda bloqueada`
4. `Tests\Feature\Ferias\Exportes\ExportacionesPageTest::it dos solicitudes intercaladas del mismo usuario reutilizan una sola fila y un solo trabajo`

**Validación del arreglo de este plan** — parche exacto en `arreglo-validado.diff` (sha256
`b715cc0b1952e78deaf0acc7a76a7179026f9c3261db65002d54dbdb5181b667`), aplicado en el worktree desechable
`~/ai-worktrees/_tmp-ferias-tl13-val` (HEAD `9fc2ed5`, mismo vendor por enlace duro), salida en `validacion.log` y
`validacion.junit.xml`: MfaProtegeAccionesTest **10/10** verdes (7 existentes + 3 nuevos), ExportacionesPageTest
**15/15** verdes. (El único rojo de esa corrida es un test de depuración aparte del arquitecto, `ZzDepuracion`, que
no forma parte del parche. La marca «!» de esa corrida es un `file_get_contents` del worktree desechable, sin `.env`;
en el worktree real los tests salen «✓».) `pint --test` sobre los dos archivos: `passed`.
Hashes de los `it(...)`: Mfa 7/7 de la base intactos + 3 nuevos; Exportes 14/14 intactos + 1 cambiado (el del
diagnóstico). Los hashes esperados del resultado final están en `cuerpos-esperados-Mfa.txt` (10) y
`cuerpos-esperados-Exportes.txt` (15).

## Patrones de diseño (Refactoring Guru)

No aplica. Son ajustes del arnés de pruebas a la forma nueva de dos paquetes y tres tests nuevos; no hay código de
aplicación que diseñar ni estructura que refactorizar.

## Herramientas del plan (no se modifican)

Todo en `.superpowers/minimax/tests-l13/` (abreviado `TD` en el texto; **en cada comando escribir la ruta completa
`.superpowers/minimax/tests-l13`**). El constructor **no edita** ninguno de estos archivos.

- `pest-con-db.sh [args de pest]` — Pest con PHP 8.5 (`seguridad-graneros-app:php2shell-8.5.12`, el PHP del sistema
  es 8.4 y `composer.json` pide `^8.5`) contra una MariaDB y un Redis desechables iguales a los del CI
  (`.github/workflows/ci.yml:49-77`). Configuración por variables de entorno, APP_KEY aleatoria, no crea `.env`. Cada
  contenedor que crea lleva la etiqueta `tests-l13.dueno=pest-con-db` y su ID completo queda en `contenedores.txt`;
  si existe un `ferias-l13-db`/`ferias-l13-redis` ajeno, sale con rc 9 sin tocarlo. `pest-con-db.sh --limpiar`
  borra **solo** los IDs anotados que llevan la etiqueta.
- `cuerpos-it.php <archivo|->` — una línea `<sha256>  <descripción>` por cada `it(...)` de nivel superior (solo
  tokeniza). `cuerpos-it.php <archivo> <base.txt> <N>`: rc 0 solo si todas las líneas de `base.txt` siguen idénticas
  y hay exactamente N `it(...)`.
- `cuerpos-base-Mfa.txt` (7), `cuerpos-base-Exportes.txt` (15) — esa salida sobre `git show 9fc2ed5:<archivo>`.
  `cuerpos-base-Exportes-intactos.txt` (14) — la de Exportes sin el test que se cambia.
  `cuerpos-esperados-Mfa.txt` (10), `cuerpos-esperados-Exportes.txt` (15) — los del parche validado.
- `junit.py exacto <xml> <N>` · `junit.py sin-fallos-nuevos <base.xml> <final.xml>` ·
  `junit.py rojos <xml> <nombres.txt> [<clase>]` (rc 0 si los rojos son exactamente los de `nombres.txt`) ·
  `junit.py incluye-rojos <xml> <nombres.txt>` (rc 0 si todos los de `nombres.txt` están en rojo). Solo lee
  XML; correrlo con `python3 -I`. `rojos-base.txt` (4), `rojos-Mfa.txt` (3), `rojos-Exportes.txt` (1).
- PHP para Pint y PHPStan: `/home/cesar/ai-worktrees/dev26/php85` (Docker sin red, PHP 8.5.12).

Todo comando de verificación se registra con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tests-l13 <N|final> [--rojo] '<comando>'`
(abreviado `$V` abajo; escribirlo completo). Lo pesado va siempre por `~/bin/carga-segura <nombre> -- <cmd>`, de a uno.

## Reglas para las dos tareas (zona sensible)

- **Solo se tocan los dos archivos de test.** Nada de `app/`, `config/`, `bootstrap/`, `routes/`, `composer.*`,
  `public/`, `phpunit.xml`, workflows ni las herramientas del plan.
- **Ningún test existente se borra, se salta (`skip`, `todo`), se renombra ni cambia un byte**, salvo el cuerpo de
  `dos solicitudes intercaladas…` y solo con el cambio exacto de la Tarea 2. Lo comprueba el hash de cada `it(...)`.
- No se relaja nada: nada de `withoutMiddleware`, `withoutExceptionHandling`, quitar `addPersistentMiddleware`,
  apagar `mfa.enabled` en MfaProtegeAccionesTest, cambiar `assertRedirect(route('mfa.verify'))` ni `assertOk()`, ni
  fijar versiones viejas de los paquetes.
- Si después del cambio queda algún test rojo en estos archivos, **se detiene y se reporta con la salida**: no se
  ajusta ninguna aserción.
- Formato: `pint --test` (es lo que corre el CI, `.github/workflows/ci.yml:151-152`; el repo no tiene `pint.json`
  ni otra regla en `AGENTS.md`/`CLAUDE.md`). Si falla, `pint` sobre **solo** ese archivo y repetir las verificaciones.
- `git status --short` inicial guardado por el arquitecto en `status-inicial.txt` (`?? sistema_test`, ajeno: no se
  toca, no se commitea).

## Tarea 1: el snapshot del test de MFA lleva origen y ruta, y una llamada real a `reenviar` mide el efecto

Archivo: `tests/Feature/MfaProtegeAccionesTest.php`.

### Paso 0 — línea base de la suite completa (antes de tocar nada)

`$V 1 --rojo '~/bin/carga-segura ferias-tl13-suite-base -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never --log-junit .superpowers/minimax/tests-l13/junit-suite-base.xml'`

Se espera rc ≠ 0. Luego, sin `--rojo`:

`$V 1 'python3 -I .superpowers/minimax/tests-l13/junit.py incluye-rojos .superpowers/minimax/tests-l13/junit-suite-base.xml .superpowers/minimax/tests-l13/rojos-base.txt'`

→ rc 0: los 4 de la «Evidencia» están en rojo en la suite. Si falta alguno (rc 1), detenerse y reportar. Si lista
«OTRO ROJO» (ajeno al plan, p. ej. por el entorno local), **no se arregla**: se anota en el reporte y se sigue; el
Final solo exige que no aparezcan rojos nuevos respecto de esta base.

### Rojo

`$V 1 --rojo '~/bin/carga-segura ferias-tl13-rojo1 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/MfaProtegeAccionesTest.php --log-junit .superpowers/minimax/tests-l13/junit-rojo1.xml'`

`$V 1 'python3 -I .superpowers/minimax/tests-l13/junit.py rojos .superpowers/minimax/tests-l13/junit-rojo1.xml .superpowers/minimax/tests-l13/rojos-Mfa.txt'`
→ rc 0 (exactamente los 3 de MFA, 404).

### Cambio

1. Imports, cada uno en su lugar alfabético del bloque `use` (y nada más en ese bloque):
   - `use App\Notifications\Auth\MfaCodeNotification;` (después de `use App\Models\User;`)
   - `use Illuminate\Support\Facades\Notification;` (después de `use Illuminate\Http\Request;`)
2. Comentario de la sección (línea 98): `// Dos cosas que no se pueden hacer «a ojo»:` pasa a
   `// Tres cosas que no se pueden hacer «a ojo»:`, y después de la línea 106
   (`//    middleware: un payload inventado daría verde por el motivo equivocado.`) se agregan exactamente:

   ```php
   // 3. Desde Livewire 4.4.10 el snapshot lleva firmados además el origen y la
   //    ruta que dibujó el componente («memo.origin», «memo.route»), y el servidor
   //    responde 404 si la ruta de «memo.path» no es la firmada: tienen que ser
   //    los de la página que se simula, o todo da 404 antes del segundo factor.
   ```

3. Docblock y firma de `actualizacionLivewireDesde()` (líneas 115-119): reemplazar

   ```php
    * snapshot legítimo y volver a firmarlo.
    *
    * @param  array<string, mixed>  $snapshotBase
    */
   function actualizacionLivewireDesde(array $snapshotBase, string $path): TestResponse
   ```

   por

   ```php
    * snapshot legítimo y volver a firmarlo.
    *
    * «$calls» son las llamadas a métodos del componente que viajan con ella.
    *
    * @param  array<string, mixed>  $snapshotBase
    * @param  list<array{method: string, params: list<mixed>}>  $calls
    */
   function actualizacionLivewireDesde(array $snapshotBase, string $path, array $calls = []): TestResponse
   ```

   (El `[]` por omisión deja a los tres tests existentes exactamente como están.)
4. Línea 128: `        app('router')->getRoutes()->match(Request::create($path, 'GET'));` pasa a
   `        $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));`
5. Entre `    $snapshot['memo']['method'] = 'GET';` (línea 139) y `    unset($snapshot['checksum']);` se agregan exactamente:

   ```php
       // Livewire 4.4.10 firma también de dónde salió el componente: el origen y
       // la ruta que lo dibujó, en el orden de claves de
       // PersistentMiddleware::getRouteContext() (la comparación es estricta).
       // Sin esto, cualquier «$path» recibe 404 antes de que corra el middleware.
       $snapshot['memo']['origin'] = Request::create(url('/'))->getSchemeAndHttpHost();
       $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
   ```

   No invertir el orden de `uri` y `domain`.
6. Línea 148: `                'calls' => [],` pasa a `                'calls' => $calls,`.
7. Agregar **al final del archivo** (después del último `});`, separado por una línea en blanco) exactamente:

   ```php
   // Las de arriba miran la respuesta: que el middleware persistente corte o deje
   // pasar. Estas llaman a un método de verdad del componente («reenviar», que
   // manda un código nuevo y cambia la huella guardada) y miran su EFECTO: sin el
   // segundo factor no corre; con él, corre.

   it('sin el segundo factor, «reenviar» llamado desde el panel no corre: ni otro código ni otra huella', function () {
       Notification::fake();

       $snapshot = snapshotDeSesionSinVerificar();
       $usuario = auth()->user();
       $huella = (string) $usuario->fresh()->two_factor_code;

       // Montar la pantalla ya mandó el primer código.
       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 1);

       actualizacionLivewireDesde($snapshot, '/admin/usuarios', [['method' => 'reenviar', 'params' => []]])
           ->assertRedirect(route('mfa.verify'));

       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 1);
       expect((string) $usuario->fresh()->two_factor_code)->toBe($huella);
   });

   it('verificado el segundo factor, «reenviar» llamado desde el panel sí corre', function () {
       $snapshot = snapshotDeSesionSinVerificar();

       session()->put('auth.two_factor_verified', auth()->id());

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
       Notification::fake();

       $snapshot = snapshotDeSesionSinVerificar();
       $usuario = auth()->user();
       $huella = (string) $usuario->fresh()->two_factor_code;

       actualizacionLivewireDesde($snapshot, '/verificar-mfa', [['method' => 'reenviar', 'params' => []]])
           ->assertOk();

       Notification::assertSentToTimes($usuario, MfaCodeNotification::class, 2);
       expect((string) $usuario->fresh()->two_factor_code)->not->toBe($huella);
   });
   ```

   Qué prueban: sin segundo factor, la llamada real a `reenviar` desde una página del panel no se ejecuta (ni correo
   nuevo ni huella nueva, y redirect a `mfa.verify`); con segundo factor, se ejecuta (efecto `redirect` del método en
   un 200); la contraprueba demuestra que el efecto que la primera dice no ver es medible. No se toca
   `snapshotDeSesionSinVerificar()` ni ningún `it(...)` existente.

### Aceptación

**10/10 verdes** (7 existentes + 3 nuevos), rc 0. En particular los tres que estaban rojos: sin segundo factor →
**redirect a `mfa.verify`** (lo da `TwoFactorAuthentication` como persistente, no un 404 de Livewire); con segundo
factor → **200**; `/verificar-mfa` → **200**. Si el redirect a `mfa.verify` no aparece, o la primera nueva ve un
segundo correo, **no se ajusta el test**: se reporta (significaría que el segundo factor dejó de cubrir las acciones).

### Verificación (cada una con `$V 1 '<comando>'`)

1. `~/bin/carga-segura ferias-tl13-t1 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/MfaProtegeAccionesTest.php --log-junit .superpowers/minimax/tests-l13/junit-tarea1.xml`
2. `python3 -I .superpowers/minimax/tests-l13/junit.py exacto .superpowers/minimax/tests-l13/junit-tarea1.xml 10`
3. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/MfaProtegeAccionesTest.php .superpowers/minimax/tests-l13/cuerpos-base-Mfa.txt 10`
   (los 7 de la base intactos y 10 en total)
4. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/MfaProtegeAccionesTest.php .superpowers/minimax/tests-l13/cuerpos-esperados-Mfa.txt 10`
   (los 3 nuevos con el texto exacto del plan)
5. `git -c core.fsmonitor= diff HEAD -- tests/Feature/MfaProtegeAccionesTest.php | grep -cE '^\+.*(withoutMiddleware|withoutExceptionHandling|->skip\(|->todo\(|markTestSkipped|mfa\.enabled)' | grep -qx 0`
6. `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test tests/Feature/MfaProtegeAccionesTest.php`

Commit: `git -c core.fsmonitor= commit -m "<mensaje>" --only -- tests/Feature/MfaProtegeAccionesTest.php`, en español,
por ejemplo `test(mfa): el snapshot lleva origen y ruta de Livewire 4.4.10 y una llamada real a reenviar mide el
efecto`. Sin atribución a IA.

## Tarea 2: cada petición del test intercalado lleva su propio contexto de panel de Filament 5.12

Archivo: `tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`.

### Rojo

`$V 2 --rojo '~/bin/carga-segura ferias-tl13-rojo2 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit .superpowers/minimax/tests-l13/junit-rojo2.xml'`

`$V 2 'python3 -I .superpowers/minimax/tests-l13/junit.py rojos .superpowers/minimax/tests-l13/junit-rojo2.xml .superpowers/minimax/tests-l13/rojos-Exportes.txt'`
→ rc 0 (exactamente el intercalado, «en curso»).

### Cambio

1. Import en su lugar alfabético: `use Filament\Livewire\ValidatePanelOrigin;` (después de
   `use Filament\Facades\Filament;`). Nada más en el bloque `use`.
2. En `it('dos solicitudes intercaladas…')`, después de `    Queue::fake();` (línea 326) y antes del comentario
   `    // El caché se dobla SOLO para el candado…`, agregar exactamente (con una línea en blanco antes y después):

   ```php
       // La que se cuela se monta ANTES, como cualquier otra petición: montarla
       // dentro de la primera la ataría al estado de esa petición en curso.
       $intercalada = pantallaDeExportaciones('f1', TipoExportacion::Padron);
   ```

3. En el mismo test, reemplazar exactamente (líneas 354-358)

   ```php
           ->andReturnUsing(function () use (&$solicitudIntercalada) {
               $solicitudIntercalada = pantallaDeExportaciones(
                   'f1',
                   TipoExportacion::Padron,
               )->call('solicitar');
   ```

   por

   ```php
           ->andReturnUsing(function () use ($intercalada, &$solicitudIntercalada) {
               // Son dos peticiones HTTP distintas, pero acá una corre dentro de
               // la otra. Filament 5.12 guarda el contexto del panel de la
               // petición Livewire en curso (ValidatePanelOrigin, uno por
               // petición), y el cliente de pruebas lo vacía al terminar cada
               // petición: la que se cuela borraría el de la primera y esta
               // respondería 404 al deshidratarse. Cada una lleva el suyo, como
               // en producción.
               $contextoDeLaPrimera = app(ValidatePanelOrigin::class);
               app()->instance(ValidatePanelOrigin::class, new ValidatePanelOrigin);

               try {
                   $solicitudIntercalada = $intercalada->call('solicitar');
               } finally {
                   app()->instance(ValidatePanelOrigin::class, $contextoDeLaPrimera);
               }
   ```

   La línea en blanco y `            return true;` que siguen quedan igual. **Todo lo demás del test queda idéntico**:
   los dobles de `Cache` (`driver`, `remember`, los dos `lock` con `ordered()`), `$segunda->get()` → `false` y
   `release` → `never`, `$primera->release` → `once`, `assertHasNoErrors()`, `assertHasErrors(['tipo'])`,
   `Exportacion::query()->count()` → `1` y `Queue::assertPushed(GenerarExportacion::class, 1)`.

   Por qué así y no otra cosa: la segunda petición sigue pasando entera por Livewire (`call('solicitar')` con su
   snapshot firmado y su propio `ValidatePanelOrigin`, validando su contexto de panel), y se monta fuera de la
   primera porque montarla dentro exige el contexto de la primera (`getPanelContext()` en ruta Livewire). No se toca
   `app/`, no se apaga `ValidatePanelOrigin` ni se reescribe su estado: solo se le da a cada petición su instancia,
   que es lo que hace el contenedor `scoped` con dos peticiones reales.

### Aceptación

**15/15 verdes**, rc 0. Los 14 `it(...)` no tocados con el mismo hash que en la base; el intercalado con el hash del
parche validado.

### Verificación (cada una con `$V 2 '<comando>'`)

1. `~/bin/carga-segura ferias-tl13-t2 -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never tests/Feature/Ferias/Exportes/ExportacionesPageTest.php --log-junit .superpowers/minimax/tests-l13/junit-tarea2.xml`
2. `python3 -I .superpowers/minimax/tests-l13/junit.py exacto .superpowers/minimax/tests-l13/junit-tarea2.xml 15`
3. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php .superpowers/minimax/tests-l13/cuerpos-base-Exportes-intactos.txt 15`
4. `php .superpowers/minimax/tests-l13/cuerpos-it.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php .superpowers/minimax/tests-l13/cuerpos-esperados-Exportes.txt 15`
5. `git -c core.fsmonitor= diff HEAD -- tests/Feature/Ferias/Exportes/ExportacionesPageTest.php | grep -cE '^[-+].*(assertHasNoErrors|assertHasErrors|toBe\(1\)|assertPushed|ordered\(\)|andReturnFalse|->never\(\)|withoutMiddleware|withoutExceptionHandling|->skip\(|->todo\(|markTestSkipped)' | grep -qx 0`
   (ninguna aserción ni expectativa de los dobles se agrega ni se quita)
6. `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`

Commit: `git -c core.fsmonitor= commit -m "<mensaje>" --only -- tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`,
por ejemplo `test(exportes): cada petición del caso intercalado lleva su contexto de panel de Filament 5.12`. Sin
atribución a IA.

## Final

Registrar con `$V final '<comando>'`:

1. Suite completa (su rc puede ser ≠ 0 solo si hay rojos ajenos que ya estaban en la base; el criterio es el 2):
   `~/bin/carga-segura ferias-tl13-suite-final -- bash .superpowers/minimax/tests-l13/pest-con-db.sh --colors=never --log-junit .superpowers/minimax/tests-l13/junit-suite-final.xml`
2. `python3 -I .superpowers/minimax/tests-l13/junit.py sin-fallos-nuevos .superpowers/minimax/tests-l13/junit-suite-base.xml .superpowers/minimax/tests-l13/junit-suite-final.xml`
   → rc 0: ningún rojo nuevo y ningún rojo en los dos archivos del plan.
3. `~/bin/carga-segura ferias-tl13-phpstan -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
4. `/home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test tests/Feature/MfaProtegeAccionesTest.php tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`
5. Solo cambiaron los dos tests:
   `git -c core.fsmonitor= diff --name-only 9fc2ed5..HEAD | grep -cvE '^tests/Feature/(MfaProtegeAccionesTest|Ferias/Exportes/ExportacionesPageTest)\.php$' | grep -qx 0`
6. Escáneres estáticos, uno por archivo y contra la base (nunca sobre `.`):
   - `red-team-fuzzer --base 9fc2ed5 tests/Feature/MfaProtegeAccionesTest.php`
   - `red-team-fuzzer --base 9fc2ed5 tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`
   - `universal-pattern-detector --with-semgrep --base 9fc2ed5 tests/Feature/MfaProtegeAccionesTest.php`
   - `universal-pattern-detector --with-semgrep --base 9fc2ed5 tests/Feature/Ferias/Exportes/ExportacionesPageTest.php`
   Salida 1 = hallazgo alto: se reporta con la salida (no se cambia ninguna aserción para callarlo).
7. Estado del working tree igual al inicial (solo `?? sistema_test`, ajeno):
   `git -c core.fsmonitor= status --short | diff .superpowers/minimax/tests-l13/status-inicial.txt -`
8. Limpieza (no se registra como verificación):
   `bash .superpowers/minimax/tests-l13/pest-con-db.sh --limpiar` — borra solo los contenedores cuyo ID está en
   `contenedores.txt` y llevan la etiqueta `tests-l13.dueno=pest-con-db`. **Nunca** `docker rm` por nombre ni tocar
   `ferias-api-graneros-app-*` ni `pest-l13-db` (ajenos).

## Fuera de alcance

- Push, PR, CI y merge; `composer.json`, `composer.lock`, versiones de paquetes y assets de `public/`.
- Cualquier cambio en `app/` (incluidos `VerificarMfa`, `TwoFactorAuthentication`, `Exportaciones`), `config/`,
  `routes/`, `bootstrap/`, proveedores y `phpunit.xml`: el segundo factor, el candado, el tope y la reutilización
  de filas quedan exactamente como están.
- Producción con Filament 5.12: `ValidatePanelOrigin` endurece el origen de las peticiones Livewire del panel y los
  avisos viajan por `NotificationMailbox` en la caché (`filament.cache_store`); comportamiento del paquete, se anota
  como riesgo para el arquitecto y no se configura acá.
- El archivo `sistema_test` sin seguimiento en la raíz (ajeno) y el contenedor `pest-l13-db` (ajeno).
- El worktree desechable del arquitecto `~/ai-worktrees/_tmp-ferias-tl13-val` (ya borrado con `git worktree remove`;
  el constructor no lo necesita).
- Los contenedores `ferias-l13-db` (`c62e89def4ab…`) y `ferias-l13-redis` (`69ca85b34ecb…`) los creó el arquitecto
  con `pest-con-db.sh` y están anotados en `contenedores.txt`: el script los reutiliza y `--limpiar` los borra.
- Los 18 tests saltados del CI y cualquier rojo ajeno que ya estuviera en la línea base de la suite.

PLAN_LISTO
