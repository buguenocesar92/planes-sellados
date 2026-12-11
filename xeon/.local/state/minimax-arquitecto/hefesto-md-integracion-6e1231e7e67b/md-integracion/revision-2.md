**Revisión ronda 2: md-integracion**

El único ítem de la revisión 1 está corregido: faltaba el bloque verde de la Tarea 5. Ahora el bloque `tarea=5` existe y termina en `### VERIFICAR fin tarea=5 rojo=0 exit=0` (`verificacion.txt:5316`). Contrasté ese bloque con el diff y coinciden: `test --all` da `"ok": true` y `"skipped": []` (`verificacion.txt:4754,4846`), y la paridad da 3 runtimes, 61 casos, 3 manifiestos adulterados y ningún desajuste (`verificacion.txt:4842`). No pude contar las marcas de las Tareas 1, 2, 3, 4 y 6 una por una: no tengo shell y algunas líneas de ese archivo son demasiado grandes para leerlas. Leí directamente solo el bloque de la Tarea 5.

Contra el plan, tarea por tarea:

- **T1**: `planesDePrueba`/`test(bool $all, ?callable)` siguen el orden y los comandos del contrato. La lista de archivos se arma en PHP con `glob` y sin shell. `runPlans` rechaza un `cwd` que empiece con `/` o contenga `..` antes de ejecutar nada, y lo que no tiene binario va a `skipped`. Los 4 tests del plan están transcritos tal cual.
- **T2**: el arnés lanza los subprocesos con `spawn` sin shell y con timeout de 120 s. Un runtime que no arranca cuenta como desajuste y nunca se salta. La variable de sabotaje está documentada en el encabezado y se aplica después de recibir el resultado. Los dos tests del plan están, y el segundo comprueba que la comparación de verdad detecta una desviación. `Validator::validateJson` existe (`packages/hefesto-php/src/Declarativo/Validator.php:25`).
- **T3** (re-plan v2): los 6 casos leen los manifiestos compilados reales con `dirname(__DIR__, 5)` y dan un mensaje claro si falta el archivo. No toca `composer.json` raíz ni el candado `PaqueteDelNucleoNoViajaTest`.
- **T4**: las acciones están fijadas por SHA y los permisos son `contents: read`. Cada job se omite con `::notice::` si falta lo que necesita. El candado exige la matriz con ambos paquetes y la paridad.
- **T6**: la contención con `realpath` está bien hecha: se lee `$real` y el error nombra solo la variable, nunca el contenido. El test del enlace simbólico que apunta fuera es el del plan. En `composer.lock` solo cambian `symfony/*` a la versión de parche 8.1.12 y `league/csv` a 9.29.1. No se agregaron anotaciones `nosemgrep` porque semgrep ya no marca nada; el plan las pedía solo si el hallazgo seguía.
- **Seguridad**: no encontré inyección, IDOR, SSRF ni secretos en el código. Los procesos se lanzan siempre con argumentos en arreglo.

Hay dos cambios fuera de lo que el plan nombra, y los dos están justificados. `phpstan.neon` silencia solo `class.notFound` de `Hefesto\Declarativo` y solo en `runtime-php.php`. `core-rs/README.md` y `presets/rust-wasm/preset.json` se tocaron para arreglar un rojo real de `DescripcionesDelNucleoRustTest`.

Tres observaciones que no bloquean la aprobación:

- **Proyecto generado**: `tools/motor-declarativo/` viaja al proyecto generado, pero `core-rs/`, `data-py/` y `packages/` no. Ahí, `test --all` incluiría `paridad` y fallaría. El plan lo permite («solo si el archivo existe»), pero conviene sumar esa carpeta a `Exclusiones::delArbolBase` en otra tarea. El constructor ya lo anotó en `reporte.md`.
- **Test faltante**: ningún test comprueba que `test()` sin `--all` siempre devuelve la clave `skipped` vacía. Es un hueco menor de cobertura.
- **CI**: el workflow `motor-declarativo.yml` no se ha ejecutado en CI real porque no hubo push.

VEREDICTO: APROBADO
