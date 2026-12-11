**Revisión ronda 2 de `desplegar-comando` (incremental sobre `8ba7ece..e2289d4`)**

Los tres ítems de la revisión 1 quedaron corregidos y no hay hallazgos nuevos. No ejecuté nada: contrasté el diff, el código, `verificacion.txt` y `reporte.md`.

1. **Segunda ruta inventada en errores `required`: corregido.**
   - `scripts/hefesto-esquema.py:105-116` emite una sola tupla por error, con la ruta de `error.absolute_path`. Se borraron `FALTANTE`, el `import re` y el bloque que duplicaba.
   - El test nuevo (`tests/hefesto-esquemas.bats:496-508`) prueba el comportamiento: exactamente una línea `ESQUEMA_INVALIDO` en `$`, y en `--json` las rutas son `["$"]`.
   - El rojo previo está registrado (`verificacion.txt:838-866`, falla con las dos líneas) y el verde después (`:867-891`, 22/22). La tarea 2 se volvió a registrar (`:895-926`, 29/29).
   - No se modificó ningún test del plan; el diff incremental solo agrega al final del archivo.
   - La desviación 1 del informe está corregida.

2. **Registro de la suite completa: corregido.**
   - El bloque `verificacion.txt:991-993` está bien emparejado, con `COMPUERTA_SUITE_OK 11 rojos conocidos` dentro y `exit=0`.
   - Quedó después del commit del arreglo: gitleaks pasa de 764 a 765 commits en el `make lint` anterior (`:961`).
   - El bloque roto de la ronda 1 (`:832-834`) sigue ahí sin editar, que es lo correcto.

3. **Evidencia de los 9 rojos de la base: corregido.**
   - `reporte.md:44-146` trae el comando en el worktree de `a318168`, la salida `COMPUERTA_SUITE_OK 9 rojos conocidos` y las líneas `not ok` con su diagnóstico.
   - Los 9 IDs coinciden uno a uno con `rojos-base.txt:3-11`; son IDs exactos, sin comodines.
   - Todos son tests de archivos que este plan no crea ni modifica, y las causas son de entorno (visudo, OpenSSH, OpenSSL, stub `env`, imagen de redis).
   - `reporte.md:14` ya dice «2 rojos conocidos».

**Alcance y seguridad del incremento.** El commit `e2289d4` toca solo `scripts/hefesto-esquema.py` y `tests/hefesto-esquemas.bats`. No hay cambios en `roles/**`, ni secretos, ni entrada nueva sin validar. El validador sigue sin imprimir valores del documento. Las verificaciones de la tarea 4 y `final` se volvieron a registrar en verde tras el arreglo (`:930-1017`); el detector de patrones solo da 1 hallazgo BAJO con salida 0, que no obliga a corregir.

**Observación no bloqueante.** En `reporte.md:122-125` la línea «IDÉNTICOS: los 9 fallan igual en la base» no es salida literal de `diff`, sino una paráfrasis. La prueba que vale es la salida de la compuerta en la base, que sí está.

VEREDICTO: APROBADO
