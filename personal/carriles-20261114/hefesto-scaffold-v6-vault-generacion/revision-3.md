Encontré un problema en la ronda 3. El ítem de la revisión anterior (`b443c96`) quedó corregido. En `crypto.rs:147-148` y `crypto.rs:168-169`, la contraseña o la frase se envuelve en `Zeroizing` antes de `generation_of(seen)?`, y en `crypto.rs:231-232` y `crypto.rs:264-265` el orden también es el correcto.

Comprobé estos puntos contra el diff y los tests, no solo contra lo que declaró MiniMax:

- **Tarea 1:** `StaleGeneration` va al final del enum, con un mensaje sin dígitos. `check_generation` compara los `u64` completos y `next_generation` usa `checked_add`. El `match` de `crypto_code` no tiene rama `_`. En `tests/error.rs` y `error_codes.rs` solo se agregaron la línea y el par autorizados.
- **Tarea 2:** en `unwrap_dek_gen` el orden de errores es: id, sobre vacío, versión, largo (70), autenticación, generación 0 y al final `check_generation`. La AAD es etiqueta ‖ `0x00` ‖ generación en big-endian ‖ id. La DEK queda en `Zeroizing` antes de los rechazos 6 y 7. Los 12 tests son los del plan.
- **Tarea 3:** el README del crate cubre los cuatro puntos y la frase vieja ya no aparece.
- **Tarea 4:** `contrato.test.mjs` cambió solo en las tres partes autorizadas. `#[allow(clippy::too_many_arguments)]` está solo en las dos funciones permitidas. La generación cruza como `bigint` sin truncar.
- **Verificación final:** las cuatro salidas dan 0. Cargo pasa en debug y en release, aparecen `INTEROP_PHP_OK` y `CORE_WASM_REPRODUCIBLE_OK`, Node da 49/49, y `Cargo.lock`, `Cargo.toml` y `.github` no cambiaron. Los escáneres dan 0 ALTO y 0 MEDIO, más un BAJO por el largo de `vault.rs` que el plan ya acepta.
- **Seguridad y alcance:** no encontré inyección, IDOR, SSRF, secretos en el código ni cambios fuera de alcance. Ninguna clave cruza a JS.

1. **`core-rs/npm/core-wasm/README.md:85`**: la medición de tamaño quedó desactualizada y no cumple el criterio de la Tarea 4 («las dos mediciones del README coinciden con lo que imprimen los tests»).
   - **Qué está mal:** el README dice `hefesto_core_wasm_bg.wasm: 186885 bytes, 72212 bytes con gzip -9`. Ese valor viene del build de la Tarea 4, anterior al arreglo `b443c96` (`verificacion.txt:1217`, `CORE_WASM_BUILD_OK 186885`). El arreglo cambió el `.wasm`, y la verificación final sobre el HEAD actual imprime otro valor (`verificacion.txt:4052`): `186454 bytes, 72171 bytes con gzip -9`.
   - **Corrección exacta:** dejar la línea 85 así: `` Tamaño medido: `hefesto_core_wasm_bg.wasm: 186454 bytes, 72171 bytes con gzip -9` (presupuesto: 450 KiB y 128 KiB con gzip). `` (o con el valor que imprima `contrato.test.mjs` en el HEAD final). Después, volver a correr el primer comando de la «Verificación final» con `verificar.sh … final`, para que `verificacion.txt` muestre que el número coincide.
   - La línea 61 (`antes=0 desbloqueada=4 tras free()=3`) sí coincide con `verificacion.txt:4107`.

VEREDICTO: CAMBIOS
