MiniMax construyó las dos tareas y las verificaciones vuelven en verde, pero queda un incumplimiento del contrato que ningún test detecta, y falta evidencia en rojo en la ronda 3.

**Lo que está bien**
- **Cuenta desactivada no entra.** `canAccessPanel()` la rechaza antes del atajo de `super_admin`.
- **Ingreso con clave correcta.** `Ingresar::isUserAllowedToAccessPanel()` devuelve `false`, así que el ingreso falla con el mismo error que una clave mala y el `catch` de `authenticate()` lo cuenta como intento fallido.
- **Sesiones abiertas.** El middleware está en el grupo `web`, en el grupo `api`, en el panel (antes de que Filament autorice) y en los middleware persistentes de Livewire.
- **Asignación en masa.** `desactivada_en` no está en `$fillable`.
- **Sin inyección.** La búsqueda por correo usa `whereRaw` con parámetros enlazados.
- **Sin secretos ni datos personales.** El comando imprime solo conteos, las claves no se registran y no aparecen en el código.
- **Tests.** Coinciden con los del plan r3, sin aserciones relajadas.
- **Evidencia de r3.** Tarea 1 y regresiones: 40 en verde. Tarea 2: 7 en verde. Pint y PHPStan pasan en la última corrida (exit 0). Escáneres: 0 hallazgos altos; los avisos medios son la clave ficticia del plan.

**CAMBIOS**

1. **`app/Console/Commands/ProvisionarSuperAdmins.php:194-199`: las cuentas nuevas se crean sin el correo verificado.** El paso 4 del contrato exige crearlas con «correo verificado».
   - **Qué está mal:** el comando pasa `'email_verified_at' => now()` dentro de `User::query()->create([...])`, pero `email_verified_at` no está en `User::$fillable` (`app/Models/User.php:153-161`). Eloquent lo descarta sin avisar y la cuenta queda con `email_verified_at = null`. El modelo no está en modo `unguard`: si lo estuviera, el test «desactivada_en no se asigna en masa» fallaría.
   - **Corrección:** crear con `create(['name' => …, 'email' => …, 'password' => Hash::make(…)])` y luego `$usuario->forceFill(['email_verified_at' => now()])->save();`. No agregar `email_verified_at` a `$fillable`.
   - **Test que lo cubra:** un caso nuevo en `tests/Feature/ProvisionarSuperAdminsTest.php`, sin modificar los existentes:
     ```php
     it('las cuentas creadas quedan con el correo verificado', function () {
         $this->artisan('inventario:super-admins', ['--claves-desde' => $this->claves])->assertSuccessful();
         expect(User::where('email', 'ana@example.test')->value('email_verified_at'))->not->toBeNull();
     });
     ```
   - **Evidencia:** correrlo primero con `verificar.sh inv-super-admins-r3 2 --rojo …` antes del arreglo (debe fallar) y después sin `--rojo` (verde).

2. **`.superpowers/minimax/inv-super-admins-r3/verificacion.txt`: no hay corridas en rojo de la ronda 3.**
   - **Qué está mal:** el plan exige `--rojo` y luego verde para las tareas 1 y 2. Este archivo solo trae corridas en verde (`rojo=0`). La única corrida en rojo está en `inv-super-admins-r2/verificacion.txt`, con la versión anterior de los tests (los que tenían conteos absolutos).
   - **Corrección:** cumplir el requisito en esta ronda con el test nuevo del ítem 1, siguiendo el orden rojo, arreglo y verde. Después repetir las verificaciones `final` de Pint, PHPStan y los dos escáneres sobre el código corregido.

VEREDICTO: CAMBIOS
