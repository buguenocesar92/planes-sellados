Revisé el plan contra `ComandoModule.php`, `ParchearPorAncla.php`, `Meta.php`, `ErrorDeUso`/`ErrorDeGeneracion`, `TextoDeTerminal` y `ModuleAddTest.php`. Lo central se sostiene:

- Las referencias archivo:línea del diagnóstico coinciden con el código.
- `ErrorDeUso` acepta `(msg, 0, $e)` porque es un `RuntimeException` sin constructor propio.
- Las clases que usan los tests existen, y el constructor de `Proyecto` acepta argumentos con nombre, como ya hace `ModuleAddTest.php:28`.
- La traza de `deshacer()` sobre el test da exactamente el orden de fallos esperado.
- Los 10 casos nuevos fallan con el código actual: hoy sale un `Warning` por stdout, no hay rollback y se escribe siguiendo el enlace.

Aun así quedan objeciones concretas.

## Objeciones

1. **Los `use` en un paso aparte pueden desaparecer (pasos 1 y 3c).** El hook PostToolUse de Pint borra el `use` de una clase que todavía no se usa. Si el implementador agrega `use Generador\Consola\ComandoModule;` y `use Throwable;` antes del código que los usa, se pierden. Entonces `ComandoModule::class` y `ErrorDeUso::class` del test apuntan a clases globales inexistentes, y `catch (Throwable $e)` pasa a ser `Generador\Consola\Throwable`, que no atrapa nada. El rollback dejaría de funcionar sin que nada avise.
   **Corrección:** en el paso 1, escribir los cuatro `use` en la misma edición que agrega los tests. En el 3c, escribir `use Throwable;` en la misma edición que el bloque `// 6)`. Y agregar un verde: `grep -q '^use Throwable;' generador/Consola/ComandoModule.php`.

2. **El cambio a `Meta::guardar` se verifica solo para `module add`.** `guardar` también lo llaman `Meta::escribir` (`Meta.php:58-59`, el que usa `scaffold new`) y `Meta::agregarOpcional` (`Meta.php:85,97`, el que usa `scaffold add`). `ParchearPorAncla` lo usan además los presets de `new`/`add`. Ningún verde local del paso 6 corre esos tests, y solo los cubre el final remoto.
   **Corrección:** agregar al paso 6 un verde con los tests del generador que ejercitan `new`/`add` y los presets: al menos `tests/Generador/ContratosDePresetsTest.php` y los tests de `ComandoAdd`/`ComandoNew`, con las rutas reales confirmadas con `ls tests/Generador`. Mantener `--fail-on-skipped`, salvo que esas suites salten por herramientas ausentes; en ese caso, documentarlo.

3. **`instantanea()` y la comprobación de destinos fijos no cubren lo mismo.** `$fijos` incluye app, panel y providers solo si hay parches o proveedores. `instantanea()` recibe siempre los 4 y lanza ante cualquier enlace. Así, un proyecto con `bootstrap/providers.php` enlazado se rechaza aunque el módulo nunca lo toque. Además hay dos rutas de código que dan el mismo mensaje.
   **Corrección:** llamar `self::instantanea($proyecto, $fijos)` en vez de la lista fija de 4. Quitar de `instantanea()` la comprobación `is_link`, que ya hizo `exigirDentroDelProyecto` en el bucle anterior, o dejarla como defensa con un comentario que lo explique.

4. **El test de `ParchearPorAncla` declara algo que no comprueba.** El título dice «y no se toca», pero `$antes` se calcula y nunca se usa, porque con `->throws()` no corre nada después de la excepción.
   **Corrección:** en el `finally`, después de `chmod($ruta, 0o644)`, agregar `expect((string) file_get_contents($ruta))->toBe($antes);`. Si no, quitar `$antes` y el «no se toca» del título.

5. **`posix_geteuid()` sin guardia.** `composer.json` no declara `ext-posix`. Si la imagen de CI no la trae, la closure de `->skip()` termina en un error fatal («Call to undefined function»), no en una omisión, y cae toda la suite del archivo.
   **Corrección:** en `sinPermisosDeRootParaModuleAdd()`, usar `(function_exists('posix_geteuid') && posix_geteuid() === 0)`. Si no, declarar `ext-posix` en `require-dev`, pero eso cambia dependencias y está fuera de alcance; prefiero la guardia.

6. **El mensaje del rollback parcial no sirve para archivos creados.** «revisá con git status y git restore» no borra archivos nuevos sin rastrear, y la mayoría de lo que `deshacer()` puede dejar son archivos y directorios creados. El criterio de aceptación repite el mismo error.
   **Corrección:** cambiar el texto a `"No pude deshacer todo; revisá con git status, git restore (archivos modificados) y git clean -fd (archivos nuevos):\n"` y ajustar en el mismo sentido el criterio de aceptación sobre «Si el rollback no puede deshacer algo».

7. **«Nada más cambia en el archivo» deja documentación falsa.** El docblock de `agregar()` (`ComandoModule.php:180-181`) y el comentario del paso 3 (`:218`, «si algo falla a medias, git es la vuelta atrás») describen el comportamiento anterior. Un implementador literal no los toca.
   **Corrección:** autorizar explícitamente que `:218` diga «Árbol git limpio: vuelta atrás manual si el proceso muere a mitad (el rollback en proceso cubre los fallos de escritura)», y agregar al docblock de `agregar()`: «Si una escritura falla, deshace todo lo escrito».

8. **No hay prueba de que el rollback atrape errores que no sean de dominio.** El diagnóstico (`:78`) justifica `catch (Throwable)` por errores fuera de los cuatro tipos capturados. Sin embargo, los tres casos de extremo a extremo lanzan `ErrorDeUso`, `ErrorDeOperacion` y `ErrorDeGeneracion`: si alguien cambia `Throwable` por la lista de esos tipos, todos los tests siguen en verde.
   **Corrección:** basta un verde estático en el paso 6: `grep -q 'catch (Throwable \$e)' generador/Consola/ComandoModule.php`. El grep está escapado para el contexto entre comillas simples de `verificar.sh`.

CRITICA: OBJECIONES
