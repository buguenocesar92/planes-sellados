Estoy terminando la revisión de la implementación de MiniMax. Ya contrasté el diff con el plan y con `verificacion.txt`, y ahora escribo el veredicto.

**Lo que cumple:**
- El archivo de test de aceptación es idéntico al del plan y su rojo está registrado. El rojo falla por la constante que faltaba, por el formato 4-4 y por las 8 comprobaciones de hash; el verde da 9/9.
- Están bien el alfabeto Crockford, las equivalencias O/I/L, el rechazo sin consultar la base cuando el largo no es 22 y `#[\SensitiveParameter]`.
- Hay una sola fila buscada por cuenta + identificador + `used_at IS NULL`, un único `Hash::check` y el UPDATE condicional que exige 1 fila afectada.
- `regenerar` corre dentro de la transacción.
- El stub y la migración de fixture traen `identificador string(8)` y el índice `(user_id, identificador)`.
- La vista quedó con `maxlength="32"` y la ayuda del plan; el texto de consola y el README/CHANGELOG también están.
- La migración de purga no necesitaba cambios: solo toca `users.two_factor_code`.
- Faltan Pest completo y PHPStan en `final`, pero lo permite la regla del plan (línea 18): los cubre el CI.

**CAMBIOS**

1. `src/Support/CodigosDeRecuperacion.php:28` y `:96`: la huella de relleno es un bcrypt de coste 12 escrito a mano en el código. El plan (Tarea 1, «Comprobación», punto 2) pide `Hash::make` de un valor constante, calculado una vez por proceso.
   - **Con Argon:** si la app usa `hashing.driver = argon`/`argon2id`, que el propio README anterior nombraba, Laravel 13 tiene `hashing.*.verify = true` por omisión. Con eso, `Hash::check` contra un hash `$2y$` lanza `RuntimeException`. Un identificador inexistente daría entonces un 500 y uno real un `false`, lo que es justo el oráculo de existencia que el plan quiere cerrar.
   - **Con bcrypt y otro coste:** si la app usa `BCRYPT_ROUNDS` distinto de 12, el tiempo del relleno no coincide con el de las filas reales y vuelve a filtrar si el identificador existe.
   - **Corrección:**
     - Quitar la constante.
     - Agregar `private ?string $huellaDeRelleno = null;`, una propiedad de instancia y no estática, porque la clase es singleton (`HefestoMfaServiceProvider.php:74`) y así se calcula una vez por worker sin romper `MfaOctaneSinEstadoResidualTest`.
     - En `consumir`, cuando `$fila === null`, usar `$this->huellaDeRelleno ??= Hash::make('hefesto-mfa-relleno-sin-uso')`.
     - Agregar un test nuevo, por ejemplo `tests/Feature/RellenoSigueAlHasherTest.php`. No se toca el test de aceptación. El test debe:
       - poner `config(['hashing.driver' => 'argon2id'])` y luego `app()->forgetInstance('hash'); Hash::clearResolvedInstance('hash');`;
       - usar `new CodigosDeRecuperacion()`;
       - afirmar que `consumir($cuenta, 'ZZZZZZ-0000-0000-0000-0000')` devuelve `false` sin lanzar excepción;
       - afirmar que un código recién generado devuelve `true`.
     - Registrar ese test en `verificar.sh … 1 --rojo` y después en verde.

2. Commit `5b1be65` («saca .superpowers del control de versiones»): borra 5374 líneas, que son los planes de otros slugs (`mfa-canales`, `mfa-dueno-polimorfico`, `mfa-valores-cesar`, etc.) y `.superpowers/minimax/siguientes.md`. Es un cambio fuera de alcance:
   - No figura en ninguna tarea del plan.
   - Las reglas del constructor dicen «sin tocar planes».
   - El propio plan (sección «Fuera de alcance») remite MFA-W11 y W16 a `.superpowers/minimax/siguientes.md`, que ese commit elimina.
   - **Corrección:** `git revert 5b1be65`, salvo que conste por escrito que el commit lo hizo César o el arnés del arquitecto y no el constructor. En ese caso, dejar esa constancia en el informe de la tarea.

VEREDICTO: CAMBIOS
