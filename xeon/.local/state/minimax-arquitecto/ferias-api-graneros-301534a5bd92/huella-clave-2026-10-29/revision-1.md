La implementación cumple el plan en casi todo, pero falta cerrar un caso del objetivo y la verificación de la suite completa no es válida.

**Lo que está bien:**
- **Tarea 1:** `clave()` rechaza `''`, `null`, `'   '`, `'base64:'` y `' base64: '`. El mensaje de error no incluye el valor de la clave. El vector fijo sigue igual.
- **Tarea 2:** `normalizar()` y la fórmula del HMAC no cambian, así que los `cuenta_hash` ya guardados siguen coincidiendo.
- Los tests que fallaban antes del arreglo (3 en la Tarea 1 y 6 en la Tarea 2) cuadran con el diff y con los números de línea.
- Pint y PHPStan pasan.
- No hay cambios fuera de alcance ni secretos en el código.

**CAMBIOS:**

1. **`app/Support/Seguridad/HuellaDeCuenta.php:47-49`: un correo que mezcla espacios ASCII de control con espacios Unicode sigue calculando una huella compartida.** Las dos condiciones se revisan por separado y ninguna lo detecta. Ejemplo con `"\t\u{00A0}"` o `"\n\u{FEFF}"`:
   - el regex quita el NBSP o el BOM y deja `"\t"`, que no es `''`;
   - `trim()` quita el `\t` y deja el NBSP, que tampoco es `''`;
   - resultado: `utilizable()` devuelve `true`. El limitador arma una llave de cuenta compartida y el listener guarda `cuenta_hash`.

   Es el mismo defecto que pide cerrar el diagnóstico (un correo hecho solo de espacios).
   - **Corrección:** limpiar todo en una sola pasada, `preg_replace('/[\s\p{Z}\x{00A0}\x{FEFF}]+/u', '', $correo) !== ''`, y quitar el `&& trim($correo) !== ''`, que sobra.
   - **Tests:** agregar el caso `'mixto' => ["\t\u{00A0}\n\u{FEFF}"]` a los dos datasets, en `tests/Feature/HuellaDeCuentaTest.php:95-99` y en `tests/Feature/RegistroDeAccesosTest.php:153-157`.

2. **`verificacion.txt:80-111`: la suite completa termina con `EXIT=2` y 3 tests fallidos, sin explicación.** La salida está cortada y el tercer fallo ni siquiera aparece. Los dos que se ven apuntan a un problema de entorno:
   - `RescateDelSegundoFactorTest` cae en el cliente de Redis desde `Ingresar.php:94`, señal de que Redis no estaba corriendo.
   - `SaludDelSistemaTest:100` falla con `not->toContain('')`, señal de que la contraseña de la base de datos estaba vacía.

   El plan pide Redis desechable en 127.0.0.1:36998 cuando el 8002 no responde, y el archivo no muestra los comandos usados, los contenedores levantados ni que se hayan detenido.
   - **Corrección:** volver a correr la suite con MariaDB y Redis desechables, con la contraseña de base de datos definida por variable de entorno y sin escribir su valor. Registrar en `verificacion.txt` el comando con `env DB_HOST/DB_PORT/REDIS_*` y `EXIT=0`, más la salida de detener los contenedores.
   - Si algún fallo existe ya en `6462534` (antes de estos cambios), demostrarlo corriendo esos 3 tests sobre ese commit, con la salida completa en `verificacion.txt`.

3. **`tests/Feature/HuellaDeCuentaTest.php:101-104`: el test nuevo «un correo normal con espacios alrededor conserva la huella de siempre» es copia exacta del que ya existe en las líneas 80-83, así que no prueba nada nuevo.**
   - **Corrección:** borrarlo.
   - Si se quiere cubrir el lado del listener con un vector fijo, agregar en `RegistroDeAccesosTest` que `' Quien@Ejemplo.cl '` guarda `cuenta_hash === hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva')`.

4. **`tests/Feature/RegistroDeAccesosTest.php:151`: el test nuevo no comprueba que el registro exista antes de leer `properties`.** Los tests vecinos sí lo hacen (líneas 105, 129 y 140).
   - **Corrección:** anteponer `expect($registro)->not->toBeNull()` a la cadena de asserts.

VEREDICTO: CAMBIOS
