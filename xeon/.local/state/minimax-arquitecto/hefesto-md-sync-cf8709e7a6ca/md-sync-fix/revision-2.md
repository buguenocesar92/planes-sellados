Ya terminé de cruzar el diff con el plan y con `verificacion.txt`. Este es el resultado.

**Diff contra el plan.** El código de producción y los tests son idénticos a los diffs sellados de las tareas 1 a 5:
- **Procesador y libro:** `SyncBatchProcessor` y `SyncLedger`.
- **Borde HTTP y throttle:** `SyncThrottle`, `SyncBatchController`, `SyncRoutes`, `NucleoServiceProvider` y la config.
- **Poda y columnas reservadas:** `SyncPruneCommand` y `SyncEntityRegistry::all()`.
- **README y CI:** el README del paquete y el job `hefesto-php`.
- **Cliente:** `engine.ts` con `X-XSRF-TOKEN` y lotes de 20.

Solo se tocaron archivos que nombra el plan. No hay `proc_open`, `exec` ni nada parecido en `src/`. No se commitearon `vendor/`, `node_modules/` ni reproductores. Son cinco commits, uno por tarea, sin push y sin atribución a IA.

**Ronda anterior.** Su único ítem era «Tarea 6 sin verificación en verde». Ya está corregido: las nueve verificaciones `final` están en `verificacion.txt` con `exit=0`.

| Verificación | Resultado |
|---|---|
| Pest de `hefesto-php` | `1175 passed`, lo que esperaba el plan |
| PHPStan | `[OK] No errors` |
| Pint del paquete | `passed` |
| Vitest | `11 passed (11)`, `123 passed (123)` |
| `tsc --noEmit` | sin salida |
| `CiDelNucleoTest` | ningún `failed` |
| Pint de `CiDelNucleoTest` | `passed` |
| `red-team-fuzzer` | 0 ALTO |
| `universal-pattern-detector` | 0 ALTO, 7 BAJO (olores de tamaño y de `match`, no seguridad) |

El rojo de la tarea 1 en el registro es real. Falla por lo que tiene que fallar: `conflict` en vez de `duplicate`, y la fila `applied` se degradaba. Los controles que el plan esperaba en verde estaban en verde.

**Seguridad.** No veo problemas nuevos:
- El 415 compara el tipo exacto, no usa `isJson()`.
- La llave del throttle sale del guard configurado.
- Los rechazos anónimos no se guardan en el libro.
- `--days` se valida con una regex y nunca llega al SQL.
- El token CSRF solo viaja a la ruta fija del mismo origen.

Lo que dejo anotado, sin bloquear:
- **Warnings en `CiDelNucleoTest`:** terminó con `34 warnings, 1 risky`, no con un verde limpio. Los 34 tests del archivo tienen el aviso, también los que este cambio no toca, así que parece ser del entorno de la suite raíz. No lo pude confirmar contra la base porque no ejecuto comandos.
- **Cupo anónimo por mutación:** en `SyncThrottle::takeAnonymousMutations`, la consulta del cupo y el descuento no son atómicos. Dos peticiones simultáneas pueden pasarse un poco del cupo. Es el diseño del plan y es aceptable.
- **CI sin correr:** el job nuevo de CI solo se valida con `CiDelNucleoTest`; nadie lo corrió en GitHub ni en el Xeon. El plan lo deja fuera de alcance.

VEREDICTO: APROBADO
