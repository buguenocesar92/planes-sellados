No hay cambios que pedir. La implementación cumple el plan y los tests prueban el comportamiento pedido.

**Comprobaciones contra el plan**

- **Llave por cuenta** (`app/Filament/Pages/Auth/Ingresar.php:272-294`):
  - Una entrada que no sirve como correo sigue yendo a la llave fija `acceso-panel:cuenta:sin-correo`.
  - La cuenta se busca con `Filament::auth()->getProvider()->retrieveByCredentials(['email' => …])`. Es el mismo guard y el mismo proveedor que usa el login de Filament.
  - Si la cuenta existe, se firma el correo guardado con `HuellaDeCuenta::de()`. Si no existe, se firma el texto recibido, como antes.
  - La llave tiene el mismo formato en los dos casos y nunca lleva el id. `normalizar()` y la fórmula de `de()` no cambian.
- **Una sola función:** no hay ningún `RateLimiter::for('auth')` ni otro limitador basado en el correo. Revisé `AppServiceProvider` y `routes/web.php`. Solo `authenticate()` usa `llaveDeCuenta`.
- **Formulario** (`Ingresar.php:98`): el `not_regex` es exactamente el que pide el plan. El dataset de `CorreoConEspacioUnicodeNoAutenticaTest.php:57-58` incluye CGJ y VS16.
- **Seguridad:** la búsqueda pasa por el proveedor de Eloquent con parámetros enlazados, así que no hay inyección. No hay secretos ni el id en la llave. En los dos casos se hace una consulta, así que no hay diferencia observable entre "existe" y "no existe".

**Tests**

`tests/Feature/LlaveDeCuentaCanonicaTest.php` cubre los cuatro casos del plan:
- Las variantes dan la misma llave, y la igualdad solo se afirma cuando la consulta encuentra la cuenta (`exists()`), con un mínimo de 2 casos comprobados.
- Agotar el cupo con variantes bloquea la cuenta real. La prueba de control (la cuenta entra sin intentos previos) descarta un falso positivo, y se comprueba que el tope por origen no se agotó.
- Un correo sin cuenta da una llave estable y distinta, sin lanzar excepción.
- La llave no lleva el id ni el correo en claro.

Los casos anteriores (no-string, vacío, UTF-8 inválido, APP_KEY vacía) siguen pasando en `HuellaDeCuentaTest`. Añadirle `RefreshDatabase` era necesario y no se sale del alcance.

**`verificacion.txt` contrastado con el diff**

- **Rojo primero:** el rojo es real. Fallan las variantes, el cupo y los datasets CGJ/VS16.
- **Verde:** 88 tests pasan en una MariaDB 11 desechable con PID en el nombre. La primera base, en el puerto 8002, se cayó durante esa corrida y se repitió en otra.
- **Pint y PHPStan:** Pint pasa. PHPStan nivel 8 dio un error que se corrigió restringiendo el guard a `SessionGuard`, y después queda sin errores.
- **Suite completa:** 1103 pasan y 2 fallan, ambos del dataset `redis` de `RescateDelSegundoFactorTest`. Fallan porque no se resuelve el host `redis` (`getaddrinfo`) en este entorno; no tienen que ver con el limitador. El plan pide la suite "si el entorno lo permite", así que lo acepto.
- **Cierre:** el contenedor se detuvo al terminar.

**Alcance:** hay un solo commit (`a21dcf4`) con los 4 archivos esperados. No toca migraciones, `.githooks/`, `normalizar()` ni `paraRegistro()`.

**Observación que no bloquea:** el test `en MariaDB la collation iguala CGJ y VS16…` afirma la igualdad sin condición. Fallaría con otra collation, pero es intencional, ya que documenta la razón del arreglo en el motor de destino.

VEREDICTO: APROBADO
