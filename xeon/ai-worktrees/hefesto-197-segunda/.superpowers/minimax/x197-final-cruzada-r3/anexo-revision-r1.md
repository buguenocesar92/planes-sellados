Ya revisé los tramos de Codex. Te entrego el veredicto.

Lo que sí coincide:
- `verificacion.txt` trae el comando del plan con exit 0. Las 39 clases están en PASS, y las dos AnonimizadorHumo* aparecen como salto declarado, que es lo que el plan aceptaba.
- red-team-fuzzer: 0 ALTO y 0 MEDIO. universal-pattern-detector: 0 ALTO y 0 MEDIO, con 22 BAJO de diseño que no bloquean porque el plan dice que no hace falta patrón. `final-estricto.sh`: FINAL-OK.
- **Carreras de GitHub** (`GitHubBridgeService`, `SincronizadorDeTrazas`, `SincronizarTraza`):
  - El candado está bien armado: devuelve 423 si no lo consigue y lo suelta si GitHub falla.
  - Se niega a abrir una rama ocupada por el requerimiento de otro tenant antes de llamar a GitHub o de crear la traza.
  - El lote se lee dentro de la transacción con `lockForUpdate`.
  - La carrera solo se tolera si el estado ya no es `EnConstruccion`.
  - Los tests prueban todo esto de verdad: bloqueo con dos conexiones y error 1205, el candado tomado, y que no sale ninguna petición HTTP.
- **Tests de la API**: `BloqueoAprobarTest` comprueba que ninguna consulta a `req_*` corra antes del `FOR UPDATE`. `ContratoOpenApiTest` compara de forma recursiva las claves y los campos `required` contra las respuestas reales.
- **Portal**: el código se valida antes de llamar a la red. El enlace al PR se arma con el host fijo `github.com`. La paginación no inventa valores y devuelve el foco al `caption`.

## CAMBIOS

1. **`tests/Generador/ScriptsHumoAnonimizadorTest.php:148-149`: dos casos no prueban lo que dicen.** `'tests/../etc/passwd'` y `'tests/Generador/OtroTest.php'` son rutas que no existen. Por eso el script sale con 2 en la comprobación de existencia (`humo-anonimizador.sh:12-15`) y nunca llega a la del directorio (`:16`) ni a la del nombre (`:20`). Si alguien borra esas dos guardas, la suite sigue en verde.
   - **Corrección:** usar archivos que existan.
     - `'fuera del directorio' => 'tests/Generador/ScriptsHumoAnonimizadorTest.php'`
     - `'nombre no permitido' => 'tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php'`
   - Además, afirmar el mensaje de stderr de cada caso: `toContain('fuera del directorio permitido')` y `toContain('el nombre del test no está permitido')`, aparte del exit 2 y de que no exista `docker.log`.

2. **`presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh:2`: falla si se corre fuera de la raíz del repo.** Pasa la ruta relativa `tests/Generador/...`, y `humo-anonimizador.sh:12` la resuelve con `realpath` contra el directorio actual, no contra `$W`. Si se corre desde otro lugar, sale con 2 y el mensaje «el test no existe». El script principal sí resuelve `$W` para funcionar desde cualquier lugar.
   - **Corrección:** `exec bash "$(dirname "$0")/humo-anonimizador.sh" "$(cd "$(dirname "$0")/../../../.." && pwd -P)/tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php"`.
   - Agregar en `ScriptsHumoAnonimizadorTest` un caso que lo ejecute con `cwd` distinto de `base_path()`, por ejemplo `sys_get_temp_dir()`, y espere exit 0.

3. **`presets/modulos/requerimientos/portal/src/components/Asistente.tsx:99` y `:118`: el aviso de error se queda en pantalla después de un reintento exitoso.** `responder` y `aprobar` no limpian el error. Si el usuario guarda una respuesta después de un fallo, el `role="alert"` anterior sigue visible y contradice al aviso «Respuesta guardada.».
   - **Corrección:** poner `setError(null);` como primera línea del `try` en las dos funciones, como ya hace `enviar` (`:77`).
   - Agregar un test en `asistente.test.tsx`: primer `responder` rechazado y segundo resuelto, y luego afirmar que ya no hay `role="alert"`.

4. **`presets/modulos/requerimientos/portal/src/components/pasos/PasoClarificar.tsx:186-194`: el foco se pierde con teclado (WCAG 2.4.3).** Al activar «Cambiar», el botón se desmonta y el foco cae al `body`. Pasa lo mismo al guardar con éxito, porque el formulario se desmonta (`:65-71`). Quien usa teclado pierde su posición.
   - **Corrección:**
     - Al entrar en modo edición, enfocar el `textarea` `texto-${id}`, o el primer radio `opcion-${id}-0`, con un `useEffect` o una `ref` que dependa de `editando`.
     - Después de guardar, enfocar el botón «Cambiar» de esa misma clarificación.
   - Cubrirlo en `paso-clarificar.test.tsx` con `expect(document.activeElement).toBe(...)` en los dos casos.

VEREDICTO: CAMBIOS
