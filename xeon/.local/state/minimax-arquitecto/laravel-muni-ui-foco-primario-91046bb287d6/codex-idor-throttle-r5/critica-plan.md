## Crítica del plan `codex-idor-throttle-r5`

Lo contrasté con el código. El diagnóstico se sostiene:
- `CreateSolicitud.php:84`, `:116`, `:136-146` y el docblock suelto de `:148-162` sobre `llavesDeIntentos()` (`:163-169`) están donde el plan dice.
- `Solicitante::exigeAcreditarRepresentacion()` existe (`vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Solicitante.php:57`).
- `Solicitudes::acreditacionDe()` guarda la ruta también cuando actúa el titular (`Solicitudes.php:234-235`).
- `RUTA_DE_OTRO_EXPEDIENTE` está en `tests/PanelArcopTest.php:780` y el archivo termina en `:833`.
- El `beforeEach` (`:122-136`) deja el panel `arcop` como actual, así que `PanelArcopPlugin::actual()` responde cuando se llama a `handleRecordCreation()` por reflexión.
- Los filtros de Pest con `|` funcionan; r4 ya los usó en `codex-idor-throttle-r4/verificacion.txt:1`.

Aun así, dos pasos fallan tal como están escritos:

1. **El comando rojo de la Tarea 1 (1b, `plan.md:172`) es un error de sintaxis de shell.** Todo el comando va entre comillas simples, pero contiene `grep -qF "poder-de-otro-expediente.pdf' is null"`. El `'` que va después de `.pdf` cierra la comilla de afuera. Lo que queda es `is null" && exit 1; exit 0'`, que abre una comilla doble que nunca se cierra. Bash falla con *unexpected EOF* o se queda esperando más texto, tanto escrito a mano como dentro de la plantilla `setsid … '<comando literal>'`. No se escribe un `fin` válido y el constructor para con `bloqueo.md` antes de llegar al arreglo.
   **Corrección:** cambiar ese tramo por
   `printf "%s" "$out" | grep -qE "poder-de-otro-expediente\.pdf.{1,2} is null"`
   que no lleva comilla simple. Otra opción es escaparla con `'"'"'`, como ya hace la Tarea 2 en `plan.md:240`. Ajustar también la frase de `plan.md:175` para que describa el mismo patrón.

2. **La segunda verificación de la Tarea 3 (`plan.md:274`) exige 5 líneas agregadas, pero el ítem del CHANGELOG tiene 6.** El bloque de `plan.md:261-266` son seis líneas que empiezan por `- **El poder ARCOP tampoco…**`, `la página entregaba…`, `el titular: con ella…`, `solicitante es el titular…`, `` `PanelArcopTest`, un test…`` y `envía el campo oculto.`. `git diff -U0 | grep -c "^+[^+]"` da 6, el `-eq 5` falla y el constructor para con `bloqueo.md` aunque haya hecho todo bien.
   **Corrección:** en `plan.md:274` cambiar `-eq 5` por `-eq 6`. Agregar además una línea que diga que el ítem va pegado al último de `### Seguridad` (`CHANGELOG.md:67-72`), sin línea en blanco adicional, para que el conteo no dependa de cómo interprete eso el constructor.

### Observaciones que no bloquean (no requieren cambio)
- El primer test de la Tarea 1 pasaría también sin el arreglo. El plan lo reconoce (`plan.md:166-168`) y lo deja como candado de que Filament no envía campos ocultos. El test que prueba de verdad el arreglo es el segundo, que llama a la página directamente, y su rojo está bien definido.
- El `numstat` de la Tarea 2 (`plan.md:242`) es robusto: aunque git deslice el bloque una línea por el `    /**` repetido, el conteo sigue siendo 15/15.

CRITICA: OBJECIONES
