Revisé el diff contra el plan, el test `LlaveDeCuentaDelLimitadorTest`, `HuellaDeCuenta` y `verificacion.txt`. Es la ronda 1, así que ningún ítem lleva [REPETIDO]. La Tarea 2 (`JSON_THROW_ON_ERROR` en la migración, conservando los flags) y la guarda de la Tarea 1 en `Ingresar.php:242-244` están bien. Los dos commits están en español y no tienen atribución a IA. El problema está en el test y en la verificación.

1. **`tests/Feature/LlaveDeCuentaDelLimitadorTest.php:28-39`: el test no distingue el código nuevo del viejo, y el plan lo exige.** El comentario de la línea 29 («si calculara una huella, lanzaría») es falso. En `app/Support/Seguridad/HuellaDeCuenta.php:44`, `paraLimitador` llama primero a `normalizar()`, que lanza `InvalidArgumentException` con `''`. Recién después llega a `hmac()`/`clave()`. Por eso, con `app.key = ''`, el código anterior (`paraLimitador('')` dentro del `catch`) también devolvía `…sin-correo` y este test pasaba igual. Si alguien quita la guarda, sigue en verde. Además, el diff no toca ningún test, así que no hubo «test primero».
   **Corrección:** hacer que el test falle con el código anterior. La forma más corta:
   - En `HuellaDeCuenta::paraRegistro`/`paraLimitador`, leer `self::clave()` antes de normalizar. Por ejemplo, `hmac()` recibe la clave ya leída y `paraLimitador` hace `$clave = self::clave();` antes de `self::normalizar(...)`.
   - Así, con `app.key = ''`, cualquier llamada al helper lanza `RuntimeException`, que el `catch (\InvalidArgumentException)` de `Ingresar` no atrapa.
   - Sacar el caso `'espacio Unicode'` del dataset con clave vacía y moverlo a un test propio con clave válida. Ese caso pasa la guarda a propósito y llega al `catch`.
   - Mostrar en `verificacion.txt` que el test falla con la guarda comentada y pasa con ella.
   
   Si se prefiere no tocar el helper, sirve otra aserción que pruebe que no se llama a `HuellaDeCuenta`. Lo que no basta es la clave vacía sola.

2. **`.githooks/strix-guard.sha256:1`: cambio fuera de alcance.** El hash de integridad del guard de hooks está modificado sin commitear, y el plan no lo pide. Cambiar ese hash puede legitimar un hook alterado. Además, el hash suelto de la línea 1 de `verificacion.txt` (`95816a…`) no coincide ni con el valor viejo ni con el nuevo, y no se explica.
   **Corrección:** no incluirlo en esta rama. Restaurarlo con `git checkout -- .githooks/strix-guard.sha256` salvo que lo haya cambiado el usuario, y en ese caso dejarlo documentado. Explicar o quitar la línea 1 de `verificacion.txt`.

3. **`verificacion.txt:26-28`: el Pest filtrado no corrió.** Falló con `Unknown option "--no-ansi"`. La salida de `LlaveDeCuentaDelLimitadorTest` de las líneas 2-15 aparece sin el comando que la produjo. Tampoco hay corrida filtrada de los tests de la migración de seudonimización.
   **Corrección:** volver a correr `php artisan test --filter='LlaveDeCuentaDelLimitador|Seudonimizar'` (o los archivos tocados) sin `--no-ansi`, con el comando visible, y agregarlo con `tee -a`.

4. **`verificacion.txt:30-56`: la suite completa tiene 3 fallos sin evidencia de que sean ajenos.** El de `RedisAclTest` no aparece en la salida, y los de `HookPreCommitConPhpExcluidoTest` fallan por un hook global («BLOQUEO XEON») que se ejecuta en el repo temporal. «Ajenos» es una afirmación de MiniMax que la salida no respalda.
   **Corrección:** incluir la salida completa de los 3 fallos. Demostrar que también fallan en `6a336fb` sin estos cambios, o correrlos con el entorno de hooks aislado.

5. **`verificacion.txt`: no hay evidencia del MariaDB que pide la Tarea 3.** Falta el `mariadb:11` desechable con nombre y puerto únicos y su detención al terminar.
   **Corrección:** agregar con `tee -a` los comandos `docker run --name <único> -p <puerto único> mariadb:11 …`, las variables de BD usadas en la corrida y el `docker stop`/`rm` final con su salida.

VEREDICTO: CAMBIOS
