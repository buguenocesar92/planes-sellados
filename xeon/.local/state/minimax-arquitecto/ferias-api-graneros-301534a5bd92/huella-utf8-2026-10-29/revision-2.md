Los cuatro ítems de la revisión anterior quedaron corregidos. No encontré cambios fuera de alcance ni problemas de seguridad nuevos.

1. **Regla de validación (`Ingresar.php:26-36`): corregida.** `getEmailFormComponent()` devuelve el componente del padre con `->rule('not_regex:/[\p{Z}\x{FEFF}\x{200B}-\x{200D}\x{2060}]/u')` y un mensaje en español. Es la regla exacta que se pidió. `normalizar()` y el HMAC siguen sin cambios, como exige el plan.
2. **Prueba de «antes de autenticar»: corregida.** El test usa `Event::fake([Attempting::class])` con `Event::assertNotDispatched(Attempting::class)`. También fija `assertHasFormErrors(['email' => 'not_regex'])`, así que ya no pasa por un rechazo de credenciales.
3. **Dataset ampliado: corregido.** Ahora cubre NBSP al inicio, NBSP en medio, U+3000, U+202F y U+200B, además de los tres casos anteriores. Son 8 casos.
4. **Comportamiento de la BD: corregido.** Hay un test explícito: `User::where('email', "persona@ejemplo.invalid\u{00A0}")->exists()` es `true`. Su comentario dice que es la razón de la regla.

**Verificación (`verificacion.txt`):**
- La ronda 2 en rojo muestra `EXIT=2` con 8 fallos, antes de corregir `validationMessages`. Después pasa en verde: `EXIT=0`, 9 tests y 57 assertions.
- Pint pasa (`EXIT=0`) y PHPStan nivel 8 no reporta errores.
- El Pest completo termina con `EXIT=0`: 1097 pasados y 11 omitidos. Los omitidos son los mismos que ya había: dependen de la extensión yaml o del entorno.
- El archivo termina con el Redis desechable detenido.
- La salida es coherente con el diff: el archivo de tests tiene 9 casos y el total de tests subió de 1091 a 1097.

**Para un plan siguiente (no bloquea):** la lista de la regla no incluye otros caracteres de formato que la collation puede ignorar, como U+00AD o U+2061–U+2064. Se podría cubrir con `\p{Cf}`. Sigue pendiente la comprobación de tildes en la parte local del correo, que la revisión anterior ya dejó fuera de este plan.

VEREDICTO: APROBADO
