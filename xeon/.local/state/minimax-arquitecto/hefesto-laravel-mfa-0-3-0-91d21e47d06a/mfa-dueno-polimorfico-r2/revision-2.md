# Revisión ronda 2 de `mfa-dueno-polimorfico-r2`

**Veredicto: CAMBIOS, por un solo ítem: el `vendor/` del worktree se actualizó sin registrarlo.** La implementación coincide con el plan en las Tareas 1 a 4. No encontré inyección, IDOR, SSRF ni secretos en el diff.

## Lo que cumple el plan

**Tarea 1 (B3, contador de firmas)**
- El test queda con los dos `toThrow(CounterException::class)` y los 8 casos. Las importaciones las reescribió Pint (`fully_qualified_strict_types`); el comportamiento no cambia.
- Hay rojo sin la clase (5 fallan, salida 2) y verde con 8 aprobados.
- Las dos mutaciones dan rojo:
  - (a) La revisión previa, filtro «antes de llegar a la ceremonia», falla en `:89`.
  - (b) La segunda barrera, filtro «ya no sirve para entrar», falla en `:71`.
- Existe `passkey-antes.diff`.
- Hay un solo `throw`, y es `CounterException::create($actual, $guardado, …)`.
- El docblock de `src/Models/Passkey.php` quedó como `Carbon|null`.
- La política falla cerrado: cualquier valor distinto de `rechazar` suspende la llave.
- Ni el evento ni la auditoría llevan el `credential_id`.

**Tarea 2 (convivencia con acceso 0.3)**
- La migración usa `hasColumn` y su `down()` está vacío. Se publica al final de `hefesto-mfa-migrations` y además con las cuatro etiquetas propias.
- `conflict` y `composer/semver` están en `composer.json`.
- Llaves renombradas: `CERROJO = 'hefesto-mfa:ajustes'`, el cerrojo pasa a `hefesto-mfa:cerrojo:`, y el docblock de `:323` también cambió.
- `PurgaDeCodigosEnClaroTest` recibe las 4 entradas en el orden del proveedor.
- `ContadorDeIntentosTest` y `MfaAjustesPanelTest` cambian solo la llave literal, sin tocar aserciones, como autoriza la regla de llaves fijas.
- Rojo y verde registrados (24 y 110 aprobados) y `composer validate` en verde.

**Tarea 3 (Octane)**
- Se quitó el `static $js` y se actualizó el docblock.
- El rojo inicial es el esperado y el verde también.

**Tarea 4 (documentación)**
- Las seis verificaciones con `grep` y `DocumentacionTest` salen en 0.
- La frase de Spatie, la de «dos segundos factores», el paso 8 completo, la tabla de llaves y la línea literal de 0.2.0 en el CHANGELOG están todas.

**Commit `6754ec5` (cambio fuera de lo planeado, aceptado)**
- Toca un test de aceptación sellado (`InstalacionConjuntaConAccesoTest`) y `RelyingPartyPorContratoTest`, fuera de la lista de excepciones.
- Lo acepto porque responde al ítem 2 de `revision-1.md`: `red-team-fuzzer` daba ALTO por `shell_exec`.
- El barrido en PHP equivale al `grep` original (`src/` solo tiene `.php`). Cada barrido tiene un rojo de mutación registrado, y la mutación se revirtió: el diff no la contiene y el árbol está limpio.

## CAMBIOS

1. **[REPETIDO] `vendor/composer/installed.php:6`, `:1556` y `:2008`: `composer audit` pasó a verde porque se actualizó `vendor/` sin dejarlo registrado.**
   - **Qué pasó:**
     - El primer `composer audit` de la tarea final daba 23 avisos, entre ellos webauthn-lib `>=5.3.14,<5.3.18` y pki-framework `<1.6.4`.
     - El segundo da «No security vulnerability advisories found».
     - Hoy están instalados `web-auth/webauthn-lib` 5.3.18 y `spomky-labs/pki-framework` 1.6.4.
     - El `root.reference` es `b056e88` (el commit de la Tarea 4). Eso indica que se corrió `composer update` o `composer install` después de ese commit.
   - **Por qué es un problema:**
     - El plan lo prohíbe expresamente (`plan.md:322-324` y reglas `:84-86`: «cambiaría `vendor/` sin registro»).
     - No hay ninguna entrada de `verificar.sh` que lo registre.
     - Las regresiones de las Tareas 1 y 2 (212 y 110 tests) corrieron contra el `vendor/` anterior. B3 se engancha justo en `CounterChecker` de webauthn-lib, que cambió de versión.
   - **Corrección esperada:**
     - (a) Escribir `.superpowers/minimax/mfa-dueno-polimorfico-r2/bloqueo.md`, o una nota en el mismo directorio, con el comando exacto que se ejecutó, quién lo ejecutó y las versiones antes y después de webauthn-lib, pki-framework y spatie/laravel-passkeys.
     - (b) Volver a registrar con el `vendor/` actual las dos regresiones:
       - `bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest $(git grep -lE "Metodos\\\\Passkey|ConfigurarCeremonia|MetodoMfaCambiado|ContadorDeFirmas|PasskeyPosiblementeClonada|Models\\\\Passkey" -- tests/ | grep -v "^tests/Pest.php$")'`
       - El mismo comando de regresión de la Tarea 2 (`verificacion.txt`, bloque tarea=2 con `HefestoMfaServiceProvider|Support\\\\AjustesMfa|…`), ahora **sin** excluir `MfaOctaneSinEstadoResidualTest`, porque la Tarea 3 ya lo arregló.
     - (c) No volver a tocar `composer.lock` ni `vendor/` en este slug.

## Pendiente fuera de este slug

**Seguridad.** `composer.json:29` exige `web-auth/webauthn-lib: ^5.3.1`. Esa restricción todavía permite instalar las versiones 5.3.14 a 5.3.17, que tienen el aviso «x5c sent as a CBOR map bypasses attestation chain validation». Hay que subir el piso a `^5.3.18`, y fijar `spomky-labs/pki-framework` en `>=1.6.4`, en un slug aparte.

**Dos desvíos menores que no bloquean:**
- El commit `edb5b8f` no lleva la anotación «excluido: MfaOctaneSinEstadoResidualTest, rojo heredado, lo arregla la Tarea 3» que pide `plan.md:90-94`. Corregirlo exige reescribir la historia, así que no lo pido.
- MiniMax registró la tarea final, que el plan reserva al arquitecto (`plan.md:577`).

VEREDICTO: CAMBIOS
