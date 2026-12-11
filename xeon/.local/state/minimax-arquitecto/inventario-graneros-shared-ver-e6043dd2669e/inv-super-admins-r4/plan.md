# inv-super-admins-r4: las cuentas creadas quedan con el correo verificado

## Por qué esta ronda
La revisión 1 de r3 encontró un bug real: el contrato (paso 4) exige crear las cuentas con el correo verificado y no
ocurre. r3 queda sellado como está; esta ronda corrige solo eso.

## Diagnóstico
`app/Console/Commands/ProvisionarSuperAdmins.php:194-199` crea con `User::query()->create([... 'email_verified_at' =>
now()])`, pero `email_verified_at` no está en `User::$fillable` (`app/Models/User.php:153-161`): Eloquent lo descarta
sin avisar y la cuenta queda con `email_verified_at = null`.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: una asignación fuera de la asignación en masa.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-super-admins`, rama `feature/dev-2a-super-admins`.
- Solo se modifica `app/Console/Commands/ProvisionarSuperAdmins.php`. Prohibido tocar tests, `User::$fillable`,
  Docker, composer, push, `verificacion.txt` y el plan. No leer `.env`.
- No commitea: el arquitecto verifica y commitea.

## Tarea 1: correo verificado al crear
Quita `email_verified_at` del arreglo de `create([...])` y, justo después de crear, haz
`$usuario->forceFill(['email_verified_at' => now()])->save();`. No agregues `email_verified_at` a `$fillable`.

Test (ya commiteado antes de sellar, al final de `tests/Feature/ProvisionarSuperAdminsTest.php`):
```php
it('las cuentas creadas quedan con el correo verificado', function () {
    $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertSuccessful();
    expect(User::where('email', 'ana@example.test')->value('email_verified_at'))->not->toBeNull();
});
```
Verificación, primero `--rojo` (antes del arreglo) y después verde, mismo comando:
`bash $S/verificar.sh inv-super-admins-r4 1 [--rojo] '~/bin/carga-segura inv-superadmins -- /home/cesar/ai-worktrees/.herramientas/inv-superadmins-pest.sh tests/Feature/ProvisionarSuperAdminsTest.php tests/Feature/CuentaDesactivadaTest.php'`
Rojo: falla solo el test nuevo. Verde: todos pasan.

## Verificación final
Pint y PHPStan (rc 0), `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con salida 0.

## Fuera de alcance
Todo lo demás de r3 (aprobado en su revisión salvo este punto).

## Crítica
ARQ_CRITICA_PLAN=0: corrección de una línea indicada literalmente por el revisor; DeepSeek vetado en muni.

PLAN_LISTO
