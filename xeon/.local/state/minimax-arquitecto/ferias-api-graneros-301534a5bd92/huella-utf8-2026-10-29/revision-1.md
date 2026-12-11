Ya revisé el plan, el diff, los commits y `verificacion.txt`. Todos los pasos de verificación muestran `EXIT=0`. Tarea 1 está correcta. En Tarea 2 quedan problemas: falta una regla explícita y el test no demuestra todo lo que dice.

**Tarea 1 (UTF-8 inválido): correcta.**
- `HuellaDeCuenta.php:49` añade `?? ''`. Con eso, un correo con UTF-8 inválido ya no se trata como utilizable.
- Los tests nuevos cubren `"\xFF"` y `"a@b.cl\xC3"` en `HuellaDeCuentaTest` y en `RegistroDeAccesosTest`. La verificación muestra el rojo antes del cambio (3 fallos, `EXIT=1`) y el verde después (`EXIT=0`).
- El vector fijo de correos normales sigue intacto. Pint, PHPStan y Pest completo (1091 pasados, `EXIT=0`) están bien.
- Los commits están en español y sin atribución a IA.

**Tarea 2 (collation): se tomó el caso «SÍ coincide», pero no se cumple lo que el plan pide para ese caso.**

1. **`app/Filament/Pages/Auth/Ingresar.php:47` — no hay regla de validación.**
   - **Qué está mal:** el plan pide, si la collation coincide, rechazar «en la validación del formulario de ingreso correos con espacios Unicode (regla de validación)». No se añadió ninguna regla. La defensa depende sin decirlo de que la regla `email` de Filament/egulias rechace NBSP, BOM y em-space. Eso solo está probado para 3 caracteres y solo al final del correo.
   - **Riesgo:** `utf8mb4_unicode_ci` también trata como iguales o ignora otros caracteres, como U+3000, U+202F, U+2000–U+200A y los de ancho cero (U+200B–U+200D, U+2060). Si egulias o la conversión a IDN de la parte de dominio acepta alguno, el correo cae en otra llave del limitador y vuelve el bypass del límite por cuenta.
   - **Corrección exacta:** sobrescribir `getEmailFormComponent()` en `Ingresar`. Debe devolver el componente del padre con `->rule('not_regex:/[\p{Z}\x{FEFF}\x{200B}-\x{200D}\x{2060}]/u')` y un mensaje en español.
   - **Fuera de alcance:** `normalizar()` y la fórmula del HMAC no se tocan.

2. **`tests/Feature/CorreoConEspacioUnicodeNoAutenticaTest.php:33` — el test no prueba «antes de autenticar».**
   - **Qué está mal:** `assertHasFormErrors(['email'])` también pasa cuando Filament rechaza las credenciales, porque ese fallo también se reporta en `data.email`. El nombre del test dice «antes de autenticar», pero el test no lo comprueba.
   - **Corrección exacta:**
     - Añadir `Event::fake([\Illuminate\Auth\Events\Attempting::class])` antes de `livewire(...)`.
     - Añadir `Event::assertNotDispatched(Attempting::class)` después.
     - Fijar la regla concreta: `assertHasFormErrors(['email' => 'not_regex'])`.

3. **`tests/Feature/CorreoConEspacioUnicodeNoAutenticaTest.php:36-40` — el dataset es demasiado estrecho.**
   - **Qué está mal:** solo prueba el carácter al final del correo, y solo NBSP, BOM y em-space.
   - **Corrección exacta:** añadir casos para:
     - `"\u{00A0}persona@ejemplo.invalid"` (al inicio)
     - `"persona\u{00A0}@ejemplo.invalid"` (en medio)
     - `"persona@ejemplo.invalid\u{3000}"`
     - `"persona@ejemplo.invalid\u{202F}"`
     - `"persona@ejemplo.invalid\u{200B}"`

4. **`tests/Feature/CorreoConEspacioUnicodeNoAutenticaTest.php:11-16` — el comportamiento de la BD está solo en un comentario.**
   - **Qué está mal:** el plan pedía un test de Feature con `User::where('email', "…\u{00A0}")->exists()`. El probe se borró, y la base de toda la defensa («la collation SÍ los considera iguales, comprobado») quedó como comentario.
   - **No está demostrado:** `verificacion.txt:183` afirma «Auth::attempt=true», pero la salida en rojo (líneas 160–179) se corta en la primera expectativa (`exists()`), con «1 assertions». El resultado de `Auth::attempt` nunca se ve.
   - **Corrección exacta:**
     - Añadir al archivo un test que documente el comportamiento: `expect(User::where('email', "persona@ejemplo.invalid\u{00A0}")->exists())->toBeTrue()`, con un comentario de que es la razón de la regla del punto 1.
     - Volver a correr la Tarea 2 y agregar a `verificacion.txt` (con `tee -a` y `EXIT=$?`) la salida real de esa comprobación.

**Fuera del alcance de este plan, para uno siguiente:** `utf8mb4_unicode_ci` también trata letras con y sin tilde como iguales (por ejemplo, `persóna@…` y `persona@…`). Si la validación acepta una parte local con caracteres UTF-8, eso daría el mismo bypass de la llave por cuenta, con otro carácter. Hay que comprobarlo.

VEREDICTO: CAMBIOS
