La enmienda no está lista para sellar: el test nuevo falla con código correcto, por dos causas. Bash y Glob quedaron bloqueados por el hook en algunos comandos, así que la revisión la hice con Grep, Read y `git show`.

**Estado de las 8 objeciones de la ronda 1**

1. **No queda resuelta del todo.** Se agregaron `tiene()` y `habilitado()`, pero la lista de puntos de corte `:231,262,782,1211` está mal:
   - `:782` y `:1211` son de `recuperacion`, que siempre está registrada; protegerlas no sirve de nada.
   - Faltan llamadas a `canal('totp'|'passkey')` que también revientan:
     - `:942` (passkeys en `render()`);
     - `:950` (`totpRegistrado`, se ejecuta siempre que hay usuario);
     - `:1176` y `:1181` (`puedeQuitarTotp` y `puedeQuitarPasskey`, que `render()` llama);
     - `:358` (`quitarTotp`).

   **Corrección:** cambiar la lista por una regla: «toda llamada a `$this->canal('totp')` o `$this->canal('passkey')` en `MetodosDeVerificacion` y `VerificarMfa` va detrás de `habilitado()`». Agregar al comando de verificación de T2b `grep -n "canal('\(totp\|passkey\)')" src/Livewire/` y revisar cada resultado.
2. **Resuelta** (se tomó la opción a).
3. **Resuelta, pero con un error mío de la ronda 1.** El enlace `PoliticaDeMfa→PoliticaMfa` y el de `AjustesMfa` ya están commiteados por T2a (05875c7): `HefestoMfaServiceProvider.php:50,73`. `SelectorDeMetodos.php:49` resuelve `app(PoliticaDeMfa::class)`, así que quitarlos rompe el núcleo. T2a también portó `Support/{AjustesMfa,PoliticaMfa,MenuDeAjustesMfa}`.

   **Corrección:**
   - Quitar esos dos enlaces de «Lo que T2b NO registra».
   - Anotarlos como desvío de T2a aceptado.
   - Agregar esas tres clases a `portado-anticipado.txt` con dueño `T3`.

   El resto de la lista de T3 (componente, ruta, `Livewire\AjustesMfa`, `ExigirAccesoAjustesMfa` y `ReforzarSesionParaAjustes`) se mantiene, y basta para que el rojo de T3 sea real.
4. **Resuelta.**
5. **No queda resuelta: el test no puede pasar.** `tests/Fixtures/migrations/0001_01_01_000000_create_users_table.php:37` ya crea `mfa_dispositivos_confiables`; la agregó T2a en 05875c7. Por eso `Schema::hasTable('mfa_dispositivos_confiables')` es verdadero con código correcto. Como el plan dice que «cualquier cambio a este test va por `bloqueo.md`», el bloqueo es seguro. Además, en los tests `TrustedDevice::disponible()` es verdadero, así que en el arnés no está inerte.

   **Corrección:** la inercia en una instalación real depende de las migraciones que publica el paquete, no de la base del arnés. Reemplazar esa aserción por esta:
   ```php
   $migraciones = implode("\n", array_filter(
       (array) scandir(dirname(__DIR__, 2).'/database/migrations'),
       static fn ($f): bool => is_string($f),
   ));
   expect($migraciones)
       ->not->toContain('dispositivos_mfa_confiables')
       ->not->toContain('respaldo_ofrecido')
       ->not->toContain('sesiones_validas_desde');
   ```
   Hay que usar el directorio real donde el proveedor publica las migraciones y comprobarlo en `HefestoMfaServiceProvider.php:170-180`. Se conserva `Schema::hasColumn('users','sesiones_validas_desde')` falso, porque el fixture de `users` no la tiene. La tabla del fixture se queda, porque T4 la necesita.
6. **Resuelta.**
7. **Resuelta** con la alternativa de que los dos comandos sean obligatorios. Falta escribir el comando exacto del tercero (`…pest tests/Feature/PortadoAnticipadoInerteTest.php`), porque la compuerta indexa por comando literal.
8. **Resuelta.**

**Problemas nuevos en `PortadoAnticipadoInerteTest`**

9. **El caso de la pantalla da 403 con código correcto.** `MetodosDeVerificacion::boot()` hace `abort_unless(MarcaDeVerificacion::estaVerificada(), 403)` (muni 4bc09b0, `MetodosDeVerificacion.php:163`), y el test solo hace `actingAs`. **Corrección**, siguiendo el patrón de muni en `MetodosDeVerificacionDesdeElRegistroTest.php:50-51`:
   - agregar `use Hefesto\Mfa\Support\MarcaDeVerificacion;`;
   - después de `actingAs`, agregar `MarcaDeVerificacion::marcar('email');`.
10. **Al test le falta cubrir `tiene()` y las ramas con cuentas que admiten TOTP o passkey.** El fixture `Usuario` solo implementa `FilamentUser` (`tests/Fixtures/Usuario.php:17`), así que `:942` corta por `instanceof` y nunca llega a `canal('passkey')`. **Corrección:**
    - agregar el caso:
      ```php
      it('el registro distingue lo registrado', function (): void {
          $r = app(MfaChannelRegistry::class);
          expect($r->tiene('email'))->toBeTrue()
              ->and($r->tiene('totp'))->toBeFalse()
              ->and($r->tiene('passkey'))->toBeFalse();
      });
      ```
    - exigir que la regla de grep del punto 1 forme parte del comando de verificación de T2b.

Lo que sí verifiqué y está bien:
- `registrados()` y `clave()` existen (`MfaChannelRegistry.php:31`, `MfaChannelInterface.php:24`).
- El registro actual tiene solo correo y recuperación (`HefestoMfaServiceProvider.php:91-94`).
- `Hefesto\Mfa\Tests\Fixtures\Usuario::factory()` existe.
- `pest-plugin-livewire` está instalado (`^4.0`).
- Los `id` `mfa-totp-titulo`, `mfa-passkey-titulo` y `mfa-recuperacion-titulo` están en la vista de 4bc09b0 (`:76,189,262`).
- `routes/web.php` está vacío, así que las aserciones de `Route::has` son coherentes.
- Con los puntos 5 y 9 corregidos, el test falla ante un registro de TOTP o passkey, ante rutas que no tocan y ante un `render()` que revienta.

CRITICA: OBJECIONES
