# Revisión de `mfa-canales-r3`, ronda 1

## Lo que el código cumple frente al plan

- **T1.** Telegram y WhatsApp quedan apagados por omisión, en `canales.*` y con las variables `MFA_*`.
- **T2b.**
  - Solo correo y recuperación quedan registrados: `src/HefestoMfaServiceProvider.php:111-114`.
  - Los alias son `hefesto-mfa` y `hefesto-mfa.verificado` (`:162-163`); no se registra el alias `mfa`.
  - MFA-02 está bien: no exime un token con `*`, con abilities vacías ni con la lista de exentas vacía (`src/Http/Middleware/ExigirSegundoFactor.php:188-205`).
  - En la salida del `grep`, cada llamada a `canal('totp'|'passkey')` va detrás de `habilitado()`.
- **`portado-anticipado.txt`.** Solo quedan líneas `slug2`, como exige T8.
- **T6.**
  - `regenerate(true)` está en `VerificarMfa.php:758` y en `DesafioMfa.php:138`.
  - Las ventanas de hora y día se consultan antes de comprobar y solo suben con un fallo (`src/Support/TopesDeFallos.php`).
  - La recuperación, el rescate y la passkey quedan fuera de esas ventanas (`DesafioMfa.php:59-60`, `VerificarMfa.php:659-695`).
  - El consumo del correo es atómico y usa la huella leída (`VerificarMfa.php:742-746`, `CodigoPendiente.php:258-284`).
  - `ChannelOtp` anota `codigo_anulado` y `#[\SensitiveParameter]` está puesto.
- **T7.** Los avisos van en cola cifrada y no llevan códigos.
- **T9.** El test de `->regenerate()` quedó como pide el plan, con `-e` y `exitCode() === 1`. El `git diff 2ee1bd4 ae4028d` registrado confirma que solo cambió la forma de llamar al comando (`shell_exec` → `Process::run`).
- **Escáneres.** `red-team-fuzzer` sin hallazgos ALTO (1 MEDIO, que es la contraseña de prueba de un test del plan). `universal-pattern-detector` sin ALTO ni MEDIO.
- **Diferimiento de `AjustesGobiernanCanalesRealesTest` al slug 3.** Lo acepto: solo prueba canales que este slug no registra.

## CAMBIOS

1. **Falta la suite completa.** En `.superpowers/minimax/mfa-canales-r3/verificacion.txt`, los 20 bloques corren listas parciales de archivos. Ninguno corre `./vendor/bin/pest` sin argumentos.
   - La exigen T2b (`plan.md:705`), T3 (`:728`), T4 (`:782`), T5 (`:818`), T6 («luego la suite completa», `:1291`) y la verificación final 1 (`:1404`).
   - Con listas parciales no se puede descartar que haya un test roto fuera de la selección. Hay 132 archivos de test.
   - Corrección: `bash $S/verificar.sh mfa-canales-r3 final '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest'`, con `exit=0`.
   - En ese bloque deben verse los skipped con su motivo, y cada uno debe corresponder a un diferimiento anotado: las rutas de passkey al slug 2 y los canales débiles al slug 3. Hoy los motivos salen truncados (`→…`).
2. **Falta PHPStan nivel 8** (`plan.md:1406`, y `:411` para T2b). No hay ningún bloque de PHPStan en `verificacion.txt`.
   - Corrección: `bash $S/verificar.sh mfa-canales-r3 final '~/bin/carga-segura mfa-canales -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`, con 0 errores y `exit=0`.
   - Sin `phpstan-baseline.neon` ni `ignoreErrors` nuevos en `phpstan.neon`.
3. **Falta Pint** (`plan.md:1408`).
   - Corrección: `bash $S/verificar.sh mfa-canales-r3 final './vendor/bin/pint --test'`, con `exit=0`.
4. **Falta `composer audit`** (`plan.md:263` y `:1409`). T2a agregó `spatie/laravel-passkeys`, `web-auth/webauthn-lib` y `pragmarx/google2fa`, y amplió `spatie/laravel-activitylog`, y no hay evidencia de la auditoría.
   - Corrección: `bash $S/verificar.sh mfa-canales-r3 final 'composer audit'`, sin avisos y con `exit=0`.

## Observación (no bloquea)

En `config/hefesto-mfa.php:284`, `intentos_por_dia.maximo` usa `enteroConCeroComoUno(..., 100)`. El plan pide `VariableDeEntorno::entero(env('MFA_TOPE_DIARIO'), 100)` (`plan.md:834`). El valor por omisión y el test de aceptación coinciden. La diferencia está en `MFA_TOPE_DIARIO=0`: el código lo trata como 1 intento, que es más estricto, mientras que el plan volvería a 100. Si se mantiene así, que quede anotado como desvío.

VEREDICTO: CAMBIOS
