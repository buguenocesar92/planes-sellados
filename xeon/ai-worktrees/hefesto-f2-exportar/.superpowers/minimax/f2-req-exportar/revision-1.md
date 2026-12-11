Revisé el diff completo contra el plan y la evidencia de `verificacion.txt`: hay un defecto real en la limpieza tras fallo de escritura y dos correcciones menores, así que pido cambios.

Lo demás cumple:
- **Tests:** los cuatro archivos de test y `EscenarioExportacion.php` coinciden con el plan (comparados a la vista, no byte a byte).
- **Orden de comprobaciones:** el del comando y el del verificador son los del plan.
- **Alcance:** el diff solo toca rutas permitidas, sin secretos, red ni `app.key`.
- **Verificación:** los cuatro rojos fallaron de verdad y la ronda final vigente está en verde:
  - suite: 349 pasan, 4 saltados (242 de base + 107 nuevos);
  - PHPStan: `[OK] No errors`;
  - Pint: `passed`;
  - `red-team-fuzzer`: 0 ALTO, 0 MEDIO;
  - `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 17 BAJO.

El commit extra `96592c6` (refactor del verificador) toca solo un archivo permitido y la ronda final se repitió después, así que no lo objeto.

1. **`presets/modulos/requerimientos/src/Exportacion/SalidaSegura.php:111-121` — un fallo de escritura deja el directorio de salida creado.**
   - **Qué está mal:** el `catch` ejecuta `@rmdir($salida)` (línea 116) antes de que el `finally` borre el directorio de preparación (línea 121). Si el comando creó `--salida` y falla al escribir o publicar (disco lleno, cuota), el `rmdir` falla en silencio porque `--salida` aún contiene `.requerimiento-exportando-*`, y queda un directorio vacío nuevo. Viola la Tarea 3 («se borra `--salida` solo si lo creó este comando», «tras un rechazo no queda ningún archivo nuevo»). Ningún test lo cubre: el de `0500` usa un directorio preexistente.
   - **Corrección:** en el `catch`, tras borrar los publicados, llamar `self::borrar($preparado);` antes de `if ($creada) { @rmdir($salida); }`. El `finally` puede quedarse; `borrar` es idempotente. No tocar los tests.

2. **`presets/modulos/requerimientos/README.md:271` — el comando documentado para obtener la clave pública no funciona.**
   - **Qué está mal:** lee la semilla con `getenv("REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA")`, pero el paso anterior la escribió solo en `.env`, que no está en el entorno del shell. `base64_decode` devuelve cadena vacía y `sodium_crypto_sign_seed_keypair` lanza `SodiumException`. Es el único camino documentado para publicar la clave.
   - **Corrección:** que el comando lea la semilla desde `.env`, tomando la última aparición porque el paso anterior agrega con `FILE_APPEND`. Por ejemplo:
     ```bash
     php -r '$l=preg_grep("/^REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA=/",file(".env",FILE_IGNORE_NEW_LINES)); $s=base64_decode(substr((string)end($l),strlen("REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA=")),true); if(!is_string($s)||strlen($s)!==32){fwrite(STDERR,"semilla inválida\n");exit(1);} echo base64_encode(sodium_crypto_sign_publickey(sodium_crypto_sign_seed_keypair($s))),PHP_EOL;'
     ```
     No debe imprimir la semilla ni exigir exportarla al shell.

3. **`presets/modulos/requerimientos/src/Exportacion/ClavesPublicas.php:114` — `kids()` no cumple `list<string>` con kids numéricos.**
   - **Qué está mal:** un kid válido según el patrón pero numérico (p. ej. `"2026"`) se convierte en clave entera del arreglo, y `array_keys` devuelve `int`. Con `strict_types`, un consumidor (F3) que lo pase a un parámetro `string` recibe `TypeError`.
   - **Corrección:** `return array_map('strval', array_keys($this->porKid));`.

Tras los cambios, repetir en serie las verificaciones de la tarea 3 y las `final` con `verificar.sh`.

VEREDICTO: CAMBIOS
