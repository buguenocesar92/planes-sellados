La implementación corrige los cuatro ítems de la ronda anterior, pero la corrección del ítem 1 abre un caso nuevo. Queda un ítem de CAMBIOS.

**Ítems de la revisión anterior**
- **Ítem 1 (correo mixto):** corregido en `HuellaDeCuenta.php:48`, con una sola pasada `[\s\p{Z}\x{00A0}\x{FEFF}]`. Además se agregó el caso `'mixto'` a los dos datasets. `verificacion.txt` muestra el rojo antes del arreglo y el verde después.
- **Ítem 2 (suite completa):** corregido. Hay una corrida con MariaDB y Redis desechables, con `DB_PASSWORD` por variable de entorno, que termina con 1081 tests pasados, 11 omitidos y `EXIT=0`. También figura el `docker rm -f` de ambos contenedores.
- **Ítem 3 (test duplicado):** corregido. Se borró el duplicado en `HuellaDeCuentaTest` y se agregó el vector fijo en `RegistroDeAccesosTest`.
- **Ítem 4 (`not->toBeNull()`):** corregido.

**CAMBIOS**

1. **`app/Support/Seguridad/HuellaDeCuenta.php:48`: un correo hecho solo de NUL (`"\0"`) vuelve a calcular una huella compartida.**
   - **Qué está mal:** `trim()` quita `" \t\n\r\0\x0B"`, pero `\s` en PCRE no incluye `\0`. El código anterior usaba `trim($correo) !== ''` y lo rechazaba. Con la nueva expresión, `"\0"` y `"\0\u{00A0}"` quedan como `"\0"`, que no es `''`, y `utilizable()` devuelve `true`.
   - **Efecto:** `normalizar()` hace `trim` y deja `''`. Entonces `Ingresar::llaveDeCuenta` usa el HMAC de la cadena vacía, y el listener guarda un `cuenta_hash` compartido. Es el mismo defecto que el plan manda cerrar, y además es una regresión respecto del estado anterior.
   - **Corrección esperada:** agregar `\0` a la clase: `preg_replace('/[\s\0\p{Z}\x{00A0}\x{FEFF}]+/u', '', $correo) !== ''`. Una alternativa equivalente es combinar `trim($correo, " \t\n\r\0\x0B")` con la limpieza Unicode.
   - **Tests:** agregar `'nul' => ["\0"]` y `'nul-nbsp' => ["\0\u{00A0}"]` a los datasets de `tests/Feature/HuellaDeCuentaTest.php` (alrededor de las líneas 108-113) y de `tests/Feature/RegistroDeAccesosTest.php` (alrededor de las líneas 154-159). Hay que correr el rojo y el verde y registrarlos en `verificacion.txt`, junto con Pint, PHPStan y Pest de esos dos archivos.

VEREDICTO: CAMBIOS
