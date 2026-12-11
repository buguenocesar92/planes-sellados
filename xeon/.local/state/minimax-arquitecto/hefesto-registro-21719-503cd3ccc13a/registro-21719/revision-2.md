**Revisión ronda 2 — registro-21719**

Sin ítems de CAMBIOS. Contrasté el plan sellado con el diff, el log y `verificacion.txt`.

**Ítem de la revisión 1 (corregido).** El comando literal de la verificación final (`pest … RegistroTratamientoTest … DeFabricaTest … EncryptedSeguroTest`) tiene ahora como última marca `exit=0` con 34 passed (`verificacion.txt:1004-1049`). El rojo anterior (`:574-853`, `MissingAppKeyException`) era de entorno; no hubo cambio de código para arreglarlo.

**Tarea 3, contra el plan** (`app/Console/Commands/RegistroTratamiento.php`):
- **Punto 1 y 3:** `:49` distingue la ruta de archivo por sufijo exacto `.json`; `:136` escribe en esa ruta y `:148` no escribe el `.md`. La forma carpeta conserva nombres y valor por defecto.
- **Punto 2:** `:51-55` rechaza `--formato=md` con ruta `.json` con `INVALID`, antes de crear nada.
- **Punto 4:** la ruta de archivo pasa por el mismo `esFueraDelProyecto` (`:57`): vacía, absoluta, `..` y camino real resuelto por el ancestro existente. Reutiliza `estaDentroDelProyecto` y `escribir` sin duplicar lógica.
- **Enlaces simbólicos:** un directorio enlazado hacia fuera se rechaza antes de crear nada. Un archivo destino que es enlace (también colgante) lo rechaza `is_link` en `escribir`. Tras `ensureDirectoryExists` se vuelve a comprobar (`:129`). No queda ruta de escritura nueva sin validar.
- **Punto 5:** el JSON sale de la misma llamada a `json_encode` y los códigos de `--estricto` no cambian; el archivo se escribe antes de evaluar la compuerta.
- **Punto 6:** `$signature` describe las dos formas.

**Tests.** `RegistroTratamientoSalidaTest.php` es idéntico al adjunto: mismo blob `4792a3f` en el diff, además del `cmp` con exit 0. El rojo es real (`:343-468`, exit 2, 6 fallos por el comportamiento antiguo) y el verde final da 10 passed (`:510-527`). Los tests de las Tareas 1 y 2 y `SalidaSeguraTest` dan 21 passed sin haberse editado.

**Verificaciones.** Las 7 de la Tarea 3 y las 16 finales están registradas y su última marca es `exit=0`:
- PHPStan completo: `[OK] No errors`; `phpstan.neon` no aparece en el diff neto.
- Pint: passed.
- `test ! -e graduacion && test ! -e docs/legal`: exit 0.
- `red-team-fuzzer`: 0 ALTO, 0 MEDIO.
- `universal-pattern-detector`: 2 BAJO (`handle` con 51 líneas y los 8 parámetros de `Tratamiento`, que es contrato del plan). No son trabajo.

**Alcance y seguridad.** El diff neto solo toca los archivos del plan. `reporte.md` y `verificacion.txt` quedaron fuera del índice. `Persona.php` y `User.php` solo tienen líneas añadidas. No hay secretos en el código: `APP_KEY` y las credenciales de la base se pasaron por entorno. El comando no lee la base ni sale a la red, y `descubrir` resuelve clases solo por autoload.

**Observaciones no bloqueantes:**
- El commit `bcbac3d` dice «sacar del índice la evidencia» pero en realidad agrega `verificacion.txt`; lo corrigen `85f3666` y `f63a9f4`. El estado final es correcto, el historial queda confuso.
- Si `--salida=x.json` apunta a algo que ya existe como directorio, `File::put` fallará con una excepción sin mensaje propio. El plan no lo pide.

VEREDICTO: APROBADO
