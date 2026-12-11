Los tres ítems de la revisión anterior quedaron corregidos y no encontré problemas nuevos.

1. **`SalidaSegura.php:118`:** el `catch` ahora llama a `self::borrar($preparado)` antes de `@rmdir($salida)`, como se pidió. Ya no queda un directorio vacío tras un fallo de escritura. El `finally` sigue ahí y `borrar` es idempotente.
2. **`README.md`:** el comando de la clave pública ahora lee la semilla desde `.env` y toma la última aparición. Valida que sea base64 de 32 bytes y, si no lo es, sale con 1 y avisa por STDERR. No imprime la semilla ni exige exportarla al shell.
3. **`ClavesPublicas.php:114`:** `kids()` devuelve `array_map('strval', array_keys(...))`, así que los kids numéricos vuelven como cadenas y se cumple `list<string>`.

El cambio entre rondas toca solo esos tres archivos, todos dentro del alcance.

Las verificaciones finales de `verificacion.txt` se repitieron después de los arreglos y están en verde:
- **Suite:** 349 pasan, 4 saltados.
- **PHPStan:** `[OK] No errors`.
- **Pint:** `passed`.
- **`red-team-fuzzer`:** 0 ALTO, 0 MEDIO.
- **`universal-pattern-detector`:** 0 ALTO, 0 MEDIO, 17 BAJO. Antes eran 18 en la primera pasada de la ronda; el hallazgo que desapareció es el del `verificar` de `VerificadorDeExportado`.

Dos límites de esta revisión. No comprobé el comando del README ejecutándolo, solo lo leí. Tampoco hay un test nuevo para la limpieza de `SalidaSegura`: el test de «no deja nada a medias» sigue usando un directorio preexistente. El plan decía no tocar los tests, así que no lo objeto.

VEREDICTO: APROBADO
