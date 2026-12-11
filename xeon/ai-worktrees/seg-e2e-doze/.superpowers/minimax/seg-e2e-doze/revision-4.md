Encontré un problema que bloquea y dos menores. El resto del diff cumple el plan; el detalle va después de la lista.

1. **`tests/Feature/PuertaDelEmuladorAndroidCiTest.php:399-413` debilita un test que ya existía, y el plan no lo pedía.**
   - **Qué pasó:** la Tarea 4 solo autorizaba agregar un `it`. El commit 5ed36e7e reescribió además el test «el sello del workflow se calcula igual que el de la imagen» para quitar el `shell_exec` que marcaba el escáner. Ese hallazgo era un falso positivo: el argumento era la constante literal `SELLO_DEL_AVD_HORNEADO` de `:346` más una ruta escapada.
   - **Qué se perdió:** antes el test ejecutaba esa constante, la misma que `:371` exige que aparezca en `ci.yml`. Ahora ejecuta una copia escrita a mano (`['grep', '-E', '^AVD_[A-Z_]+=', 'tools/e2e-android/avd.conf']`) que no está atada a la constante.
   - **Cómo falla:** si alguien cambia el comando del sello en `ci.yml` y en la constante, por ejemplo a otro patrón de `grep`, `:371` sigue pasando y `:392` también, porque prueba la copia y no el comando del workflow. El test ya no detecta que el sello del CI deje de coincidir con el de la imagen del Xeon.
   - **Corrección exacta:** sacar el patrón y el archivo a variables (`$patron = '^AVD_[A-Z_]+='; $archivo = 'tools/e2e-android/avd.conf';`), pasarlas a `new Process(['grep', '-E', $patron, $archivo], base_path())` y agregar antes de ejecutar `expect(SELLO_DEL_AVD_HORNEADO)->toBe("grep -E '{$patron}' {$archivo} | sha256sum");`. Así se conserva el cambio sin shell y el test vuelve a probar el comando del workflow. Registrar de nuevo con `verificar.sh` la verificación de la Tarea 4, la final y `red-team-fuzzer .`.

2. **`e2e/android/medicion-del-rastro.ts:22` tiene texto corrupto.** Dice «Un punto que la prueba le Hopper al teléfono». Corrección: «Un punto que la prueba le inyecta al teléfono».

3. **`e2e/android/servidor.ts:967` mezcla inglés en un comentario en español.** Dice «un `[]` legitimate». Corrección: «un `[]` legítimo».

Lo que comprobé y está bien:
- **Ítem de la revisión 3:** `estadoDeDoze` usa `dumpsys deviceidle get deep` (`dispositivo.ts:150-152`), como pide el plan, y lo cubre `e2e/tests/estado-de-doze.vitest.ts`. Ese test salió en rojo contra la versión vieja con `get state` y en verde tras el arreglo.
- **Tareas:**
  - **Tarea 1:** el contrato y los 10 casos de vitest coinciden con el plan.
  - **Tarea 2:** `posicionesDelTurnoDesde` valida `desdeMs` con `Number.isSafeInteger` antes de meterlo en el PHP que corre Tinker, y lleva el `setTimezone`.
  - **Tarea 3:** el spec sigue los pasos 1 a 10 en orden, con los umbrales sin relajar y sin `fixme` ni `skip`.
  - **Tareas 4 y 5:** `ci.yml` tiene los mismos parámetros en los dos caminos del emulador, y el runbook y el CHANGELOG están según el plan.
- **`verificacion.txt`:** cuadra con el diff. Los rojos fallan por la causa esperada, la final sale con exit 0 y muestra «Total: 8 tests in 2 files», y los escáneres quedan sin hallazgos altos.
- **Seguridad:** no encontré inyección, IDOR, SSRF ni secretos. Los comandos de `adb` van como arreglo de argumentos y el logcat se adjunta con los tokens tachados.

VEREDICTO: CAMBIOS
