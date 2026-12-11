Revisión de `php86-base`, ronda 1, contra el plan sellado. Las tareas 1 a 3 cumplen. Hay cuatro ítems que bloquean la aprobación: uno de alcance, dos de evidencia y uno de test.

1. **`composer.lock:7` y `composer.lock:6528-6590` (también `:16865`) — cambio fuera de alcance.**
   - Qué está mal: el plan lo prohíbe tres veces (Diagnóstico: «`composer.lock` NO se toca»; Tarea 4.1: «NO regenerar `composer.lock`»; Fuera de alcance). El commit `b58740d` añade el bloque de `predis/predis`, cambia el `content-hash` y sube `plugin-api-version` de `2.6.0` a `2.11.0`. Esto chocará con el lock que dev-48 regenera en `bugfix/claude-laravel-13441-20261128`.
   - Corrección: restaurar `composer.lock` al estado de `81b1df6` (`git checkout 81b1df6 -- composer.lock`) y commitear solo esa ruta. `composer.json` conserva `"predis/predis": "^3.8"`.
   - Si al revertir falla algún candado de sincronía del lock, no tocar ni el lock ni el test: reportarlo como bloqueo del plan, con el nombre del test y su salida.
   - Dejar anotado en el informe que el lock de predis se regenera tras traer la rama de dev-48.

2. **`verificacion.txt` (Tarea 5) — falta PHPStan.**
   - Qué está mal: el plan exige `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` con el resultado anotado. No hay ningún bloque `### VERIFICAR` con ese comando, y `app/Console/Commands/Doctor.php:136-150` cambió código PHP.
   - Corrección: `bash $S/verificar.sh php86-base 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` con salida 0, o corregir en `Doctor.php` lo que reporte.

3. **`verificacion.txt:1433-1438` (Tarea 5) — los 28 fallos de la suite no están evidenciados.**
   - Qué está mal: la suite termina con «28 failed, 5 skipped, 1504 passed», pero la salida va a `/tmp/php86-suite-final.log`. La comparación usa `/tmp/php86-suite-base.log`, cuya corrida no pasó por `verificar.sh`. No se lista ningún fallo, así que «preexistentes» no es contrastable, y el plan pide reportarlos.
   - Corrección: registrar con `verificar.sh` la corrida de la base (el plan dice `origin/develop`; si se usa `81b1df6`, decirlo). Volver a correr la suite de la rama después del ítem 1.
   - En ambas corridas, imprimir a `verificacion.txt` la lista completa de líneas `FAILED` (sin ANSI) y el `comm -13` vacío.

4. **`tests/Feature/RedisConPredisTest.php:942-944` (líneas del archivo nuevo ~83-85) — el test de cola no prueba lo que pide el plan y ensucia Redis.**
   - Qué está mal: el caso (f) exige que la cola «encola y la saca». El test solo hace `push` y `size() > 0`, que pasa con cualquier job previo en la cola `default`. Además deja un job de clase inexistente `prueba:predis` en el Redis real, que un worker conectado a ese Redis intentaría ejecutar.
   - Corrección: usar una cola propia y sacarla. Por ejemplo, `$nombre = 'prueba-predis-'.bin2hex(random_bytes(4));` y `$cola->push('prueba:predis', ['x' => 1], $nombre);`. Luego `expect($cola->size($nombre))->toBe(1);`, `$job = $cola->pop($nombre);`, `expect($job)->not->toBeNull();`, `$job->delete();` y `expect($cola->size($nombre))->toBe(0);`.
   - Borrar también la clave de caché al final: `Cache::store('redis')->forget('prueba:predis')`.

Observaciones que no bloquean:

- `tests/Fixtures/imagen-base/metadata-bake.json:984`: el `containerimage.config.digest` de `php86` tiene 65 hexadecimales y falta `containerimage.digest`, que el target `php85` sí trae. El lector no lo usa; conviene dejarlo con la forma de `php85` al pasar por el archivo.
- La ruta `tests/Feature/DockerComposeDesarrollo*` del comando de la Tarea 4 no existe: es un error del plan, no de MiniMax. La corrida equivalente con `tests/Unit/DockerComposeDesarrolloTest.php` salió en verde y se acepta.
- `imagen-base.sh all` en CI ahora escanea `php86` con Trivy, y esa corrida no está en `verificacion.txt`. El plan no la exige, pero puede poner el PR en rojo; conviene correr `tools/dev/imagen-base.sh scan php86` antes de abrirlo.

Seguridad: sin hallazgos de inyección, IDOR, SSRF ni secretos en el diff. Los ARG nuevos solo los fija el bake, los digests de `php86` coinciden con los del plan, y el workflow no cambia permisos, disparadores ni pins.

VEREDICTO: CAMBIOS
