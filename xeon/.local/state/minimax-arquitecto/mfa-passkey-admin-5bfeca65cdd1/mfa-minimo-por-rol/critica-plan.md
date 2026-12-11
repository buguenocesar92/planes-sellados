Contrasté el plan con el código del worktree. Casi todo lo que cita existe y calza con el código real, incluidos los archivos de las órdenes de verificación. Quedan cinco objeciones. La primera es la importante, porque un test de aceptación choca con lo que el mismo plan manda implementar.

1. **El aviso tras el rescate choca con un test del propio plan y dice algo falso.**
   - Tarea 3, punto 5: `mount()` pone `avisoTrasRescate()` antes que `MinimoPorRol::aviso()`. Según el punto 3, el flash `CLAVE_AVISO_RESCATE` se escribe con cualquier rescate de una cuenta del mapa (`$deRescate && MinimoPorRol::para($usuario) !== null`), cumpla o no su mínimo.
   - El test «fuera de gracia, el código de rescate entra y la sesión queda obligada…» hace `verificar()`, luego `$this->get('/admin')` y luego `livewire(MetodosDeVerificacion::class)`. Espera el texto «Tu rol exige una passkey…».
   - `Store::save()` (`ageFlashData`) solo pasa el flash de `new` a `old` en la primera petición que guarda la sesión; la clave se borra recién al guardar la siguiente. Que el flash siga vivo en ese `mount()` depende de si el arnés de pruebas de Livewire pasa por `StartSession`. Si no pasa (que yo sepa, Livewire 3 no lo hacía; no lo verifiqué contra el `vendor/` de este worktree), el `pull` devuelve `true`, `aviso` queda en `AVISO_TRAS_RESCATE` y el test falla.
   - Además, el texto («…después quita el que perdiste») es falso para una cuenta que nunca tuvo el método.
   - **Corrección:** en `VerificarMfa::verificar()`, escribir el flash solo si la cuenta cumple:
     ```php
     if ($deRescate && MinimoPorRol::para($usuario) !== null) {
         if (MinimoPorRol::pendiente($usuario) === null) {
             session()->flash(MinimoPorRol::CLAVE_AVISO_RESCATE, true);
         }
         $this->redirect(route('mfa.metodos'), navigate: false);
         return;
     }
     ```
     Y en el test «…obligada a inscribir la passkey», justo después de `->assertHasNoErrors();`, agregar `expect(session()->has(MinimoPorRol::CLAVE_AVISO_RESCATE))->toBeFalse();`. El test «perdió su passkey» queda igual (ahí `pendiente()` es `null`).

2. **El cambio del `catch` en `verificar()` (`VerificarMfa.php:679-689`) es ambiguo para alguien que no decide nada.** Hoy el `catch` llama a `descartarDesafioDe`, agrega el error y hace `return`. «Asignar y seguir» no dice si el desafío se descarta ni dónde va el `return`. **Corrección:** fijar el código exacto.
   ```php
   try {
       $metodo = $selector->elegir($usuario, $this->metodo);
   } catch (AuthorizationException) {
       if ($this->metodo !== 'email' || ! $this->rescateAdmitido($usuario)) {
           $selector->descartarDesafioDe($this->metodo);
           $this->addError('code', 'El método MFA seleccionado no está permitido.');
           $this->dispatch('mfa-fallido');

           return;
       }

       $metodo = app(MfaChannelRegistry::class)->obtener('email');
   }
   ```

3. **El plan se contradice en `MinimoPorRol`.**
   - «Patrones de diseño» dice que `MinimoPorRol` «**nunca** llama a `PoliticaDeMfa`». Pero `admiteRescatePorCorreo()` (Tarea 3) resuelve `app(PoliticaDeMfa::class)`. No hay recursión, porque no llama a `metodoMinimo()`, pero un implementador literal puede quedar trabado o saltarse la condición 1.
   - La lista de métodos de esa sección no incluye `registrable`, `admiteRescatePorCorreo` ni `avisoTrasRescate`.
   - **Corrección:** reescribir la frase como «no invoca métodos de `PoliticaDeMfa` ni de `SelectorDeMetodos` (solo puede comprobar con `instanceof` qué política está enlazada)» y completar la lista.

4. **Las vistas publicadas quedan sin los avisos nuevos.** `MuniMfaServiceProvider.php:391-393` publica las vistas (`muni-mfa-views`). Un sistema que las publicó no mostrará `$avisoSinMetodo` en `verificar-mfa` ni `$avisoDelMinimoPorRol` en `ajustes-mfa`. Seguirá anunciando «te enviamos» y perderá los avisos en texto que promete el objetivo. **Corrección:** agregar en `### Actualizar` del CHANGELOG y en el README: «Si publicaste las vistas (`--tag=muni-mfa-views`), vuelve a publicar `verificar-mfa.blade.php` y `ajustes-mfa.blade.php` o copia los bloques nuevos». Agregar también `->toContain('muni-mfa-views')` a la aserción de la sección en `DocumentacionTest`.

5. **Una promesa de la config queda sin test.** El comentario de `config/muni-mfa.php` dice «Con el segundo factor apagado (`enabled`) no se exige nada». El código lo cumple (el bloque nuevo va después de `ExigirSegundoFactor.php:59-61`), pero nada impide que alguien suba el bloque más arriba. **Corrección:** agregar en `ExigenciaDelMinimoPorRolTest.php`:
   ```php
   it('con el segundo factor apagado, el mínimo por rol no se exige', function (): void {
       config()->set('muni-mfa.enabled', false);
       $this->actingAs(cuentaParaLaExigencia());

       $this->get('/admin')->assertSuccessful();
       expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->count())->toBe(0);
   })->group('seguridad');
   ```

CRITICA: OBJECIONES
