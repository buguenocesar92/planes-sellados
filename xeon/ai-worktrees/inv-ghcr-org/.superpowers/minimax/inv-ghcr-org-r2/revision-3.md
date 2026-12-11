Estoy cerrando la revisión. Ya contrasté el plan sellado, el diff completo, los commits y la evidencia de `verificacion.txt`.

**Revisión anterior:** el único problema era que `tests/Unit/LimpiezaGhcrTest.php` usaba `base_path()` sin arrancar la app. Quedó corregido: ahora el test lee el archivo con `dirname(__DIR__, 2)` (`LimpiezaGhcrTest.php:1928` del diff). La segunda corrida en verde de la Tarea 2 fue antes del commit `aaddd49`, así que la corrección está commiteada.

**Contra el plan:**
- **Tarea 2:**
  - El tipo de dueño se consulta una sola vez, entre `ACCEPT=` y el bucle, y si no se puede leer o es desconocido el script termina con `exit 1`. `$BASE` se usa tanto en el listado como en el DELETE.
  - El comentario de cabecera cambió solo la subcadena pedida.
  - `ci.yml` instala `jq` antes de Pest.
  - El `gh` falso anota cada llamada y simula la falla.
  - Hay casos para `Organization`, `User`, `__falla__`, `Bot` y vacío, más los de dos paquetes en `PAQUETES_GHCR` y del dueño en mayúsculas. Todos comprueban que la consulta del tipo va antes de tocar los paquetes.
  - El test ya no se salta si falta `jq`: lanza `RuntimeException`.
- **Tarea 3:**
  - Las redes del override no llevan `driver` ni `internal` ni etiquetas `!override`/`!reset`.
  - El test compara los dos rangos como intervalos, con exactamente 1 entrada de `ipam.config` por red.
  - El README trae todos los textos exigidos, va justo después del bloque `docker network inspect` de «Proxies de confianza» y borra las redes por etiqueta, no por nombre.
  - El bats tiene las 7 líneas literales.
- **Tarea 4:**
  - La imagen de la app ahora declara `labels: org.opencontainers.image.source=…`.
  - En el README, la guarda va antes del `cat >> ~/.ssh/config` y el `chmod 600` después; el test comprueba ese orden dentro de la sección.
  - El test de la imagen usa `lineasDeCodigoShell` y la expresión regular pedida.

**Evidencia:**
- Hay un rojo real por tarea (2, 3 y 4): cada uno falla por la ausencia de la funcionalidad, no por errores del test.
- Los verdes salen con exit 0 y sin tests saltados.
- La verificación final pasa: Pint y PHPStan sin errores.
- En el PR #19, todos los checks están en verde, incluido «Compose de producción (bats)», y el commit del PR es el mismo que `HEAD` (`2facccf`).
- Lo único sin commitear es una corrida extra de la Tarea 2 agregada al final de `verificacion.txt`; no toca código.

**Alcance y seguridad:**
- Los commits tocan solo las rutas permitidas, con mensajes en español y sin atribución a IA.
- No hay secretos en el código ni nada de lo que el plan deja fuera de alcance.
- Lo que el cliente envía no decide ninguna URL ni host del servidor.
- El `exit 1` de la guarda SSH puede cerrar la terminal interactiva de quien lo pegue, pero es el texto literal que pide el plan.

**Pendiente antes del merge a `main`** (según el plan, no son defectos de esta entrega):
- La nueva crítica de Gemini.
- Cargar la variable `PAQUETES_GHCR`.
- Dejar escrito el riesgo residual del runner self-hosted (puede ejecutar código con los secretos de producción desde cualquier rama).

VEREDICTO: APROBADO
