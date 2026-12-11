La enmienda arregla las importaciones de `VerificarMfa` y `MetodosDeVerificacion`, pero no deja la Tarea 2b construible ni cerrada. Quedan contradicciones en rutas y proveedor, un fallo en tiempo de ejecución y huecos para que trabajo de T3, T5 y el slug 2 entre como hecho sin su prueba en rojo. Todo lo revisé con `git grep` y `git show` sobre 4bc09b0, solo lectura.

1. **`MetodosDeVerificacion` revienta al mostrarse (tiempo de ejecución, no compilación).** `render()` llama siempre a `$this->canal('totp')` y `$this->canal('passkey')` (`MetodosDeVerificacion.php:949,955`). Ese método usa `MfaChannelRegistry::obtener()`, que lanza `InvalidArgumentException` si la clave no está registrada (`MfaChannelRegistry.php:83`). La enmienda insiste en no registrarlos en este slug. Resultado: la pantalla de métodos y sus tests de T2b fallan, aunque PHPStan pase.
   **Corrección:** agregar a T2b:
   - `MfaChannelRegistry::tiene(string $clave): bool`;
   - en `MetodosDeVerificacion`, un `habilitado(string $clave): bool` que dé `false` si `tiene()` es falso, usado en `render()` y en los cortes de `:231,262,782,1211`.

   Lo anoto como «adaptación autorizada» en la tabla de reglas.

2. **Rutas: la enmienda excluye Telegram, pero T2b sigue exigiendo su ruta.**
   - `routes/web.php` de muni importa `TelegramWebhookController` (`:7,100`) y `PasskeyMfaController` (`:6,56-80`).
   - «Nombres únicos» de T2b exige `hefesto-mfa.telegram.webhook`, `/mfa/telegram/webhook` y las cuatro rutas `hefesto-mfa.passkey.*`.
   - `PasskeyMfaController`, que el propio bloqueo pidió, no está en la lista de la enmienda.

   **Corrección:**
   - En T2b, quitar de «Nombres únicos» la ruta y el path de Telegram y pasarlos al slug 3.
   - Para passkey, decidir una de dos opciones de forma explícita:
     - (a) no registrar las rutas `passkey.*` ni portar el controlador en T2b. Pasan al slug 2. Las vistas solo llaman a `route('…passkey…')` dentro de `@if ($passkeyHabilitado)` / `@if ($metodo === 'passkey')` (`verificar-mfa.blade.php:123-129`, `metodos-de-verificacion.blade.php:154-157`), lo que funciona una vez corregido el punto 1.
     - (b) portar `PasskeyMfaController` y cambiar `obtener('passkey')` por `tiene('passkey') &&` con `abort(404)`.

   Recomiendo la (a).

3. **El proveedor portado entero arrastra T3, T5 y el slug 2, y anula el rojo de T5.** T2b porta `HefestoMfaServiceProvider`, y el de muni trae:
   - el enlace de `PoliticaDeMfa` y de `AjustesMfa` (`:84,110`) y el componente de ajustes (`:252`), que son de T3;
   - el middleware `CerrarSesionesRevocadas` en el grupo `web` con su prioridad, y los listeners `Login`, `Attempting`, `PasswordReset` y `eloquent.updated` (`:295-366`), que son de T5;
   - los enlaces de `Totp` y `Passkey` y su alta en el registro (`:85-86,152-153`), que son del slug 2.

   Con `CerrarSesionesRevocadas`, `RescateDeCuenta` y `TrustedDevice` ya presentes, nada impide que el constructor porte los listeners en T2b. Entonces `CambioDeContrasenaCortaSesionesYDispositivosTest` saldría verde desde el primer momento: T5 entra «como hecho» sin rojo.
   **Corrección:** lista cerrada de lo que el proveedor de T2b **no** registra:
   - de T3: enlace `PoliticaDeMfa→PoliticaMfa`, enlace `AjustesMfa`, componente `hefesto-mfa.ajustes`, ruta `hefesto-mfa.ajustes`. Hay que quitarlos también de «Nombres únicos» de T2b;
   - de T5: el middleware `CerrarSesionesRevocadas` en `web` ni su prioridad, y ninguno de los cuatro listeners;
   - del slug 2: ni `Totp` ni `Passkey` en el registro, ni la prioridad de `GastarDesafioDePasskey`.

   Y una regla: T3, T4, T5 y el slug 2 deben correr su prueba de aceptación con `--rojo` y que salga roja de verdad. Si sale verde, se escribe `bloqueo.md`.

4. **«Cualquier otra clase de 4bc09b0 que haga falta para compilar» es una puerta abierta.** Permite meter en T2b `PoliticaMfa`, `AjustesMfa`, `Livewire\AjustesMfa`, `ExigirAccesoAjustesMfa`, `ReforzarSesionParaAjustes`, `PasskeyMfaController` o `GuionDePasskeys` sin que nadie lo decida.
   **Corrección:** reemplazar la frase por una lista cerrada. Con el punto 3 aplicado, al portado anticipado solo le falta `Contratos\DestinoTrasVerificar`; `Metodos/Passkey/*` ya cubre `ConfigurarCeremonia` y `GenerarOpcionesDe{Desafio,Registro}`. Cualquier otra clase va por `bloqueo.md` con la clase y la línea.

5. **Portado sin corrección de seguridad: hoy está inerte, pero solo por casualidad.**
   - `TrustedDevice` (`SameSite=Lax`, sin `__Host-`) queda inerte solo porque `hasTable('mfa_dispositivos_confiables')` es falso (`TrustedDevice.php:60`).
   - `OfertaDeRespaldo` y `RescateDeCuenta` también dependen de que no existan sus columnas (`mfa_respaldo_ofrecido_en`, `sesiones_validas_desde`).
   - `Totp` y `Passkey` sin los hallazgos del slug 2 quedan inertes solo por no estar en el registro.

   Si el constructor porta «de paso» las migraciones de T4 o T5, la cookie débil y el corte de sesiones sin tests quedan vivos.
   **Corrección:**
   - Prohibir de forma explícita en T2b las migraciones `crear_dispositivos_mfa_confiables`, `agregar_respaldo_ofrecido_a_users`, `agregar_sesiones_validas_desde_a_users` y `sesiones_validas_desde_en_microsegundos`.
   - Agregar una prueba de aceptación en T2b, `tests/Feature/PortadoAnticipadoInerteTest.php`, que exija:
     - las claves de `app(MfaChannelRegistry::class)->registrados()` son exactamente `['email','recuperacion']`;
     - `Route::has('hefesto-mfa.passkey.options')` y `Route::has('hefesto-mfa.telegram.webhook')` son falsos;
     - `Schema::hasTable('mfa_dispositivos_confiables')` y `Schema::hasColumn('users','sesiones_validas_desde')` son falsos;
     - `livewire(MetodosDeVerificacion::class)` se muestra sin error y sin la sección de TOTP ni la de passkey.

   T4 y T5 actualizan esa prueba cuando agregan sus migraciones.

6. **La lista en el mensaje del commit no se verifica.** Nada obliga a que exista ni impide que el revisor dé T3 a T5 por hechas.
   **Corrección:** que T2b deje también la lista en `.superpowers/minimax/mfa-canales/portado-anticipado.txt`, con una línea por clase y la tarea dueña. Cada tarea dueña quita su línea al pasar su `verificar.sh`, y la tarea final exige el archivo vacío.

7. **T2a y T2b comparten el número de verificación `2`.** T2a usa `verificar.sh mfa-canales 2 '…pest tests/Unit'` y T2b `verificar.sh mfa-canales 2 '…pest'`. Como la compuerta indexa por tarea y comando, el estado de las dos se mezcla.
   **Corrección:** T2b verifica con su propio identificador (`2b`) en el `verificar.sh` y en el encabezado, o se fija que los dos comandos exactos son obligatorios para la Tarea 2.

8. **Menor: «Trabajo parcial de T2b» se puede reutilizar sin revisión.** El parche aplica MFA-02 en `ExigirSegundoFactor` partiendo de la versión de muni, mientras que el plan manda partir de la lógica de abilities de Hefesto (`ExigirSegundoFactor.php:141-195`).
   **Corrección:** agregar «el `ExigirSegundoFactor` del parche se descarta; MFA-02 se aplica sobre el de Hefesto como dice la sección MFA-02».

Los desvíos de T2a que la enmienda acepta (activitylog `^4.12 || ^5.0` y `LIKE '$2y$%'`) son correctos y no abren huecos.

CRITICA: OBJECIONES
