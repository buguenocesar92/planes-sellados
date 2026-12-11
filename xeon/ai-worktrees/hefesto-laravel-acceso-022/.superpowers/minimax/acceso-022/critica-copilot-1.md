1. **La exención por `abilities_exentas` puede saltarse MFA en cualquier ruta.** El plan solo comprueba que las habilidades del token estén en la lista; no verifica que la ruta actual requiera una de ellas. Así, un token exento para `terreno:leer` omite el MFA también en otras rutas que usen este middleware. Limita la exención a rutas API con autorización Sanctum de habilidades y añade una prueba de que ese token no omite MFA en una ruta protegida distinta.

2. **ACC-01 promete atomicidad sin garantizarla ni probarla.** `RateLimiter::hit()` no implica una operación atómica compartida en todos los backends; la prueba anidada con `Attempting` comprueba el orden, no la concurrencia entre workers. Especifica los stores que garantizan el incremento atómico —o usa un mecanismo que lo garantice— y prueba con el store compartido de producción. Si el entorno de pruebas no puede hacerlo, cambia el criterio: no presentar esa prueba como prueba de concurrencia.

3. **Falta un fixture requerido por las pruebas propuestas.** `TokensDeApiTest.php` ejecuta `require_once .../TransientToken.php`, pero ese archivo no aparece entre los adjuntos ni en la lista de archivos de la Tarea 2. Añádelo a la tarea con su implementación, o elimina el `require_once` y usa una dependencia/clase disponible. El `PersonalAccessToken.php` adjunto, en cambio, sí debe actualizarse para exponer `abilities`.

4. **La lista de archivos de la Tarea 4 omite `CandadosDeAcceso.php`.** Ese archivo todavía contiene `route('mfa.verify')` en las líneas 216, 433, 472 y 497; con el renombre quedaría apuntando a una ruta inexistente. Agrégalo explícitamente a la lista de archivos de Tarea 4 y reemplaza todas esas referencias por `TwoFactorAuthentication::nombreDeRuta()` o el helper indicado.

5. **La huella de política depende de un incremento manual no suficientemente especificado.** Si cambian `roles_exigidos`, las exenciones o la política de tokens sin cambiar `MFA_VERSION_POLITICA`, las sesiones ya verificadas conservan su marca. Enumera qué cambios obligan a subir la versión y cuándo hacerlo en el despliegue; alternativamente, incorpora esas opciones a la huella.

6. **Los comandos de verificación no son reproducibles tal como están escritos.** Se usa `bash $S/verificar.sh` repetidamente, pero el plan no define `$S` ni la ubicación del script. Define la variable y su ruta antes de las tareas, o escribe la ruta literal. También separa como requisito externo verificable la dependencia de `origin/develop` y del worktree de 0.2.1, que no están entre los adjuntos.

7. **La prueba propuesta del README no asegura que la guía de actualización esté completa.** Comprueba algunas cadenas, pero no los pasos de migración requeridos. Añade aserciones para cada cambio de alias/ruta, configuración de abilities y revalidación de sesiones, o una comprobación estructurada de la tabla y los pasos.

No veo en los cambios descritos un vector nuevo directo de SSRF, inyección o filtración de secretos; el riesgo principal es la exención de MFA demasiado amplia.

CRITICA: OBJECIONES
