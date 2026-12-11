# Reporte seg-filament-512-mfa

## Causa (artefacto del test, no de la app)
- `enviarActualizacionLivewireDesde()` hacía `Livewire::test(VerificarMfa::class)->snapshot`. Con el segundo factor ya verificado en sesión, `VerificarMfa` redirige al montarse (HTML de «Redirecting»), no hay `wire:snapshot` y `Testable::__get('snapshot')` (vendor/livewire/livewire/src/Features/SupportTesting/Testable.php:383) devuelve null.
- El helper escribía `$snapshot['memo']['path']=…` sobre null: PHP autovivificó un `memo` sin `name`.
- Filament `ValidatePanelOrigin::preflightRequest` (vendor/filament/filament/src/Livewire/ValidatePanelOrigin.php:117) llama `Checksum::verify` → `ReleaseToken::verify` lee `$snapshot['memo']['name']` (ReleaseToken.php:17) → «Undefined array key "name»» → 500. Antes del preflight no se valida la estructura (la valida `HandleComponents::update`, :186-193, después).
- Qué versión lo expone: Livewire no cambió (`ReleaseToken.php:17` es idéntico en v4.4.8 y v4.4.10). Lo introdujo **Filament 5.12**: `composer.lock` pasó de filament v5.11.3 (base `b8bc4b09`) a v5.12.2, y `packages/panels/src/Livewire/ValidatePanelOrigin.php` no existe en v5.11.3 (404 en GitHub) pero sí en v5.12.2, con `Checksum::verify` en las líneas 117 y 171 (local: `vendor/filament/filament/src/Livewire/ValidatePanelOrigin.php:117,171`). Sin ese preflight, el payload roto llegaba a `HandleComponents::update` (que valida la estructura, :186-193); no lo reproduje con 5.11.3, es inferencia por el código. En 5.12.2 da 500 y el `not->toBe(302)` lo dejaba pasar.
- La app no tiene camino propio que reviente: es el payload mal fabricado.
- Rojo: solo falló la aserción de `:91` (500); la de `:102` ya daba 200.

## Corrección
Helper: monta el componente sin la marca de verificación (la olvida y la restaura) y afirma que el snapshot es un array con `memo.name`. Las dos aserciones quedan en `assertOk()`.

## Desviación del plan
El plan cita `tests/Feature/PollDelPanelConLaSesionVencidaTest.php`; el archivo real es `tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php`. Se usó esa ruta.

## Verificaciones (todas registradas con verificar.sh en verificacion.txt)
- Tarea 1: rojo (exit 1, solo la aserción `:91` con 500), verde con 13 tests (exit 0), `grep -c "not->toBe("` = 0 (exit 0) y `git diff --exit-code 4cb213a4 -- vendor composer.json composer.lock` (exit 0). El intento con la ruta inexistente del plan quedó marcado `RETIRADO`.
- Final: suite completa exit 0 (0 fallos, 4291 s; una primera corrida cortada por plazo, exit 2, quedó superada por la siguiente), PHPStan nivel 8 exit 0, red-team-fuzzer exit 0 y universal-pattern-detector --with-semgrep exit 0 (solo hallazgos BAJO de `public/js/filament/*`, ajenos a este diff).
