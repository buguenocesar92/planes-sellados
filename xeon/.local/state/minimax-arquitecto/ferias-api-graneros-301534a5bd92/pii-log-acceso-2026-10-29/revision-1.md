No hay ítems de CAMBIOS. Revisé el diff contra el plan y contrasté `verificacion.txt` con el código y los tests.

**Tarea 1: helper único, listener y limitador**
- `app/Support/Seguridad/HuellaDeCuenta.php` coincide con el plan. Usa la misma fórmula de antes, lee la llave en cada llamada (sin estado compartido) y lanza `RuntimeException` si `APP_KEY` está vacía. El docblock incluye la decisión sobre `LOG_HASH_KEY`.
- `app/Listeners/RegistrarAcceso.php:72-74` cambia `filled()` por `is_string && trim !== ''`. Así un `email[]` ya no provoca «Array to string»: el registro de verificación muestra el rojo con esa excepción y después el verde.
- `app/Filament/Pages/Auth/Ingresar.php`: `llaveDeCuenta` ya no usa sha1 y ahora usa `HuellaDeCuenta`. El docblock quita la frase falsa sobre «/login» y avisa que los contadores se reinician (expiran en ≤60 s).
- Los 7 tests viejos de `RegistroDeAccesosTest` siguen en verde y no se editaron (solo se añadió un import). Eso prueba que la fórmula no cambió. El plan decía 6, pero el archivo tiene 7.
- Volver a sha1 a propósito deja en rojo 3 tests de `HuellaDeCuentaTest`. Los tests sí detectan el defecto.
- El grep no encuentra `sha1(strtolower` en `app`. La única combinación de HMAC con `mb_strtolower` está en el helper.

**Tarea 2: migración**
- El código coincide con el plan. Solo toca filas «ingreso fallido» que tienen `properties->cuenta` a nivel raíz. Procesa con `chunkById(500)`, sin `->get()` de toda la tabla. Pide la llave solo si hay una fila que la necesita, conserva una `cuenta_hash` previa, no toca las fechas y `down()` queda vacío.
- Según `toSql`, en MariaDB la consulta filtra por `json_extract` y además descarta el JSON null. Una fila con `"cuenta": null` queda como está, sin PII, y el test lo acepta en ambos casos, como pedía el plan.
- Los 11 tests pasan en verde. Comentar el `unset` deja 4 en rojo: comprueban de verdad que el correo se borra.
- `migrate:fresh` terminó con exit 0 e incluye la migración nueva. El primer intento falló por el Redis del `.env`, y el reintento usó el entorno de `phpunit.xml`, una desviación justificada.

**Tarea 3: verificación global y seguridad**
- Pint pasó. La última corrida de PHPStan da `[OK] No errors`. Antes, una corrida intermedia había analizado archivos de test y reportó 22 errores; en las líneas nuevas son del mismo tipo `Activity|null` que en las viejas. La corrida global final y el pre-commit dan OK.
- `--group=seguridad`: la primera corrida falló 2 tests por DNS de `redis`. Con un Redis desechable (`REDIS_HOST=127.0.0.1`) pasan 49/49. El fallo era del entorno, no del cambio.
- `ArranqueDeProduccionTest` pasa 55/55. Los escáneres no dan hallazgos ALTO ni MEDIO.
- No encontré inyección SQL (la consulta usa query builder con bindings), secretos en código ni archivos fuera de alcance. Los commits son dos y sus mensajes coinciden con el plan.

**Lo que no pude comprobar**
- El informe de cierre en `~/Dev/reports/...` queda fuera de los directorios que puedo leer.
- Solo se corrieron los archivos de test que pide el plan, no la suite completa. Por eso no está comprobado que `filaDeActividad`, `propiedadesDe`, `migracionDeCuentas` y `MIGRACION_CUENTAS` (declarados de forma global en el test nuevo) no choquen con otros tests. Esos nombres los dictó el plan.

VEREDICTO: APROBADO
