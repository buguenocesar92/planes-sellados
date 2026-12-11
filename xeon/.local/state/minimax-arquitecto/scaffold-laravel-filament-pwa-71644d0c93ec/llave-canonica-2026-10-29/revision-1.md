No encontré problemas que obliguen a cambiar algo. El cambio cumple el plan.

**Lógica (`app/Filament/Pages/Auth/Ingresar.php:256-278`)**
- **Regla 1:** si el correo no es texto o trae UTF-8 inválido, va a `sin-correo` sin consultar la base. Un correo vacío o con solo espacios llega ahí por `InvalidArgumentException` antes de la búsqueda.
- **Regla 2:** la cuenta se busca con `Filament::auth()->getProvider()->retrieveByCredentials(['email' => …])`, el mismo proveedor que usa `Login::authenticate()`. Si la cuenta existe, la huella sale del correo guardado. No aparece el id en claro.
- **Regla 3:** solo `Ingresar` usa una llave que depende del correo. `AppServiceProvider` (`broadcasting-auth` cuenta por id o IP) y `routes/web.php` no tienen limitadores por correo, así que no queda nada duplicado. El patrón quedó documentado en el docblock (`Ingresar.php:240-254`).
- **Regla 4:** la llave tiene el mismo formato exista o no la cuenta, y los mensajes no cambian.
- **Regla 5:** no se tocaron `HuellaDeCuenta::normalizar()` ni `paraRegistro()`.
- **Seguridad:** la búsqueda pasa por el ORM, sin SQL armado a mano. No hay secretos en el código ni cambios fuera de alcance; el diff toca solo tres archivos.

**Tests**
- **Variantes:** `U+034F`, `U+FE0F`, mayúsculas y el correo exacto dan la misma llave, con el salto por collation documentado (`LlaveDeCuentaDelLimitadorTest.php:47-66`).
- **Integración:** el test agota el cupo con cinco variantes desde IP distintas y comprueba que después la contraseña correcta queda bloqueada (`UnaSolaPuertaDeAccesoTest.php:239-273`). Es una prueba real del comportamiento: en la corrida en rojo la cuenta entró y en verde queda bloqueada, así que las variantes sí pasan la validación y sí se cuentan.
- **Correo sin cuenta:** la llave es estable, distinta de la de una cuenta existente, y no lanza.
- **Casos de v2:** siguen pasando, y se agregó el de UTF-8 inválido y el de falta de `APP_KEY`.

**`verificacion.txt` frente al diff y los tests**
- **TDD:** hay una corrida en rojo con 4 fallos que son justo los tests nuevos, y luego una en verde con 51 pasando. Las líneas y aserciones que cita la salida coinciden con los tests del diff.
- **Pint y PHPStan:** Pint pasa y PHPStan nivel 8 no reporta errores.
- **Suite completa:** termina con 10 fallos y MiniMax los atribuye al entorno. `RescateDelSegundoFactorTest` falló por no tener Redis y pasa 19/19 al volver a correrlo con Redis desechable. Los demás son el hook local, `CLAUDE.md` y `npm`, ninguno en archivos del diff. No puedo ejecutar comandos, así que eso no lo verifiqué.

**Commit:** está en español y sin atribución a IA.

**Observación menor, no bloqueante:** el plan no exige actualizar el CHANGELOG y este cambio no lo toca, aunque los commits anteriores de la serie sí lo actualizaban.

VEREDICTO: APROBADO
