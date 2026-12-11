Revisé el diff, los cuatro tests de aceptación (coinciden con el plan, salvo un `use` de `CodigosDeRecuperacion` en lugar del nombre completo, que no cambia nada) y `verificacion.txt` contra el plan. Lo que está bien:

- **TOTP:** el alta gasta su paso con `shouldPreventCodeReuse`, y sin cifrado falla cerrado antes de guardar.
- **Passkeys:** el desafío sale de `random_bytes(32)` al ingresar y al registrar. El `rpId` sale solo de la configuración. El limitador `hefesto-mfa-passkey` funciona y `GastarDesafioDePasskey` se ejecuta antes del throttle.
- **Topes:** `metodos_no_adivinables` se lee de la configuración y no de la clase.
- **Sin cambios fuera de alcance:** `composer.json` no cambió.
- **Verificaciones:** las tareas 1 a 4 están en verde y los escaneos de cierre terminaron con salida 0.

Quedan tres cambios por hacer:

1. **Falta el rojo de la Tarea 3** (`.superpowers/minimax/mfa-totp-passkeys/verificacion.txt:914`). El plan pide «Primero `--rojo` y después verde» para `tests/Feature/TopesTotpYPasskeyTest.php`. El único bloque `tarea=3 rojo=1` (línea 925) es de `MetodosNoAdivinablesPorConfigTest.php`, un test propio de MiniMax, y `TopesTotpYPasskeyTest.php` solo aparece en verde.
   **Corrección:** reproducir el rojo en un worktree desechable en `be70976`, con `tests/Feature/TopesTotpYPasskeyTest.php` copiado encima y el slug enlazado. Ahí correr `bash $S/verificar.sh mfa-totp-passkeys 3 --rojo '~/bin/carga-segura mfa-totp-passkeys -- ./vendor/bin/pest tests/Feature/TopesTotpYPasskeyTest.php'`. El bloque debe quedar en el mismo `verificacion.txt` con `exit≠0`.

2. **El step-up con TOTP y passkey no tiene ningún test** (`tests/Feature/MfaStepUpTest.php:270-314`). El plan (Tarea 4) dice que lo cubren `MfaStepUpTest` y `MfaDesafioPorMetodoTest` portados, y si no, un test nuevo `StepUpTotpYPasskeyTest`.
   - `MfaDesafioPorMetodoTest` no se portó.
   - `StepUpTotpYPasskeyTest` no existe.
   - `MfaStepUpTest` prueba la passkey sola y la passkey repetida, pero nunca que el segundo canal (TOTP después de passkey, o al revés) complete la sesión.

   **Corrección:** portar `MfaDesafioPorMetodoTest` desde muni `4bc09b0` o crear `tests/Feature/StepUpTotpYPasskeyTest.php` con dos casos:
   - **Passkey y luego TOTP.** Con `step_up.enabled=true`, TOTP dado de alta con el paso anterior, la fila `passkeys` insertada y `FindPasskeyToAuthenticateAction` simulado:
     - `POST hefesto-mfa.passkey.verify` con la sesión `passkey-authentication-options` responde 200;
     - después, `estaVerificada()` es `false` y `primerCanal()` es `'passkey'`;
     - luego `VerificarMfa` con `totp` y `getCurrentOtp` deja `estaVerificada()` en `true` y `sesionConDosFactores()` en `true`.
   - **TOTP y luego passkey.** El mismo caso en orden inverso: la passkey por la ruta HTTP completa la sesión.

   Registrarlo con `bash $S/verificar.sh mfa-totp-passkeys 4 '~/bin/carga-segura mfa-totp-passkeys -- ./vendor/bin/pest tests/Feature/StepUpConDosCanalesRealesTest.php tests/Feature/StepUpTotpYPasskeyTest.php'` (o con `MfaDesafioPorMetodoTest.php` si se porta ese).

3. **`secretoProtegido` deja pasar como cifrado un cast que no cifra** (`src/Metodos/Totp.php:59-60`). La regla `class_exists($cast) && stripos($cast, 'encrypt') !== false` acepta cualquier clase con «encrypt» en el nombre. Por ejemplo, un cast `App\Casts\UnencryptedString` da `true`: `registrar` guarda el secreto TOTP en claro y `registrado()` lo da por válido, que es justo lo que la Corrección 2 de la Tarea 1 prohíbe.
   **Corrección:** aceptar solo
   - `$cast === 'encrypted'`;
   - `str_starts_with($cast, 'encrypted:')`;
   - o una clase de una lista explícita: `is_a($cast, \Illuminate\Database\Eloquent\Casts\AsEncryptedArrayObject::class, true)`, `is_a($cast, \Illuminate\Database\Eloquent\Casts\AsEncryptedCollection::class, true)`, o una lista configurable `hefesto-mfa.totp.casts_cifrados` vacía por omisión.

   Agregar a `tests/Feature/TotpAbusoTest.php` no, porque el test de aceptación no se toca. Va en un test nuevo `tests/Feature/TotpCastCifradoTest.php`, con un fixture cuyo cast sea una clase llamada `UnencryptedString` y que no cifra: `registrar` debe lanzar `LogicException` y `registrado()` debe dar `false`.

VEREDICTO: CAMBIOS
