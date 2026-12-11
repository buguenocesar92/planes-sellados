# Bloqueo de T2b (constructor, 2-dic)

T1 y T2a están commiteadas (8f39569, 05875c7). T2a: `tests/Unit` verde (94 con Purga y Auditoria5); en
`CodigoMfaHasheadoTest` fallan 6 pruebas porque necesitan `Livewire\VerificarMfa` (T2b).
Cambios de T2a que el plan no nombraba: `composer.json` pasa `spatie/laravel-activitylog` a `^4.12 || ^5.0`
(el test `AuditoriaActivitylog5Test` exige v5 en vendor; como en muni) y la aserción de
`PurgaDeCodigosEnClaroTest:110` pasa de `NOT LIKE '$2y$%'` a `LIKE '$2y$%'` por la corrección de las huellas HMAC.

## T2b no compila con lo que el plan permite portar
`VerificarMfa` y `MetodosDeVerificacion` (muni 4bc09b0) importan clases que el plan asigna a otras tareas o slugs,
y T2b exige PHPStan nivel 8 sin baseline:
- T3/T4/T5 (mismo slug, después de T2b): `Support\{StepUp,RefuerzoDeSesion,TrustedDevice,OfertaDeRespaldo,RescateDeCuenta}`.
- Slug 2: `Metodos\{Totp,Passkey}` (el plan manda portar sus secciones de `MetodosDeVerificacion`).
- Slug 3: `Canales\Telegram`/`WhatsApp` (el plan manda quitarlas; en `MetodosDeVerificacion` hay secciones enteras).

Decisión que necesita el arquitecto: (a) reordenar T3→T5 antes de T2b, y portar ya `Metodos\{Totp,Passkey}` (y
controlador/middleware de passkey) o quitar sus secciones; o (b) permitir stubs. `CodigoMfaHasheadoTest` y el
resto de los tests de T2b dependen de esto.

## Trabajo parcial (no commiteado, fuera del repo)
`/tmp/mfa-canales-t2b-parcial.tgz` y `.patch`: copias de muni con renombres (`--muni-`→`--hf-`, `data-hf-theme`,
rutas `hefesto-mfa.*`, clave de sesión `hefesto-mfa.verificado`) y MFA-02 en `ExigirSegundoFactor` (abilities
vacías ya no eximen). El árbol quedó limpio en HEAD.
