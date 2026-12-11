# Bloqueo: PHPStan de `final` no puede quedar en verde con este `vendor/`

## Qué falla
`/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
sale con código 1 (59 errores). Quedó registrado en `verificacion.txt` como `tarea=final exit=1`.
No se volvió a correr después: es el último registro de ese comando.

## Causa
`composer.json` declara en `require` `spatie/laravel-passkeys` (^1.8) y `web-auth/webauthn-lib` (^5.3.1),
pero `vendor/spatie/laravel-passkeys` y `vendor/web-auth/webauthn-lib` no existen en este worktree.
No hay `composer.lock`. Los errores revisados son de esas clases ausentes o de código que depende de ellas.

La rama solo cambia `.github/workflows/ci.yml` y `tests/Unit/CiSinTokenEnDiscoTest.php`.
PHPStan analiza solo `src/`, igual que en la base 492e831. No se midió aparte sobre la base.

La suite completa (fuera de las verificaciones del plan, sin registrar en `verificacion.txt`) tiene el mismo
problema: 755 fallan, 173 pasan y 13 se omiten. Hay 755 líneas «not found» de Passkeys/WebAuthn;
754 son el trait `Spatie\LaravelPasskeys\Models\Concerns\InteractsWithPasskeys`.

## Qué no se hizo
No se instaló ni copió nada en `vendor/` (php85 no tiene red) y no se tocó `phpstan.neon` ni se creó un baseline.

## Qué hace falta
Completar `vendor/` del worktree con las dependencias de `composer.json` y repetir el PHPStan con `verificar.sh`.
