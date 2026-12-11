Ya revisé el plan contra `Arranque.php`, `ClassLoader.php` y `composer.json`; solo me queda redactar las objeciones. El arreglo de fondo es correcto, pero hay tres problemas que conviene corregir antes de dar el plan por bueno.

## Objeciones

1. **`new ClassLoader($raiz.'/vendor')` pisa en el registro estático al cargador principal de Composer** (Tarea 2, plan:140; ya está aplicado en `tests/Generador/Modulos/Soporte/Arranque.php:36-38`).
   - **Causa:** en `vendor/composer/ClassLoader.php:395-396`, `register(true)` con `vendorDir` hace `self::$registeredLoaders = array($this->vendorDir => $this) + self::$registeredLoaders;`. El `+` conserva la clave de la izquierda, así que en ese proceso `ClassLoader::getRegisteredLoaders()['…/vendor']` pasa a ser el cargador del módulo, que solo conoce `Hefesto\Modulos\Soporte\`.
   - **Efecto:** `InstalledVersions` (`vendor/composer/InstalledVersions.php:358-364`) solo usa la clave y no se rompe. Cualquier otro código que tome de ahí el cargador para leer prefijos PSR-4, el classmap o `findFile` recibe el equivocado: herramientas de arquitectura de Pest, descubrimiento de clases. No pude buscar quién lo usa porque en esta sesión no hay grep, así que queda como riesgo y no como fallo demostrado. El efecto no se queda en soporte: alcanza a toda la corrida de Pest posterior.
   - **Corrección exacta:** usar `$loader = new ClassLoader();` sin argumento. Con `vendorDir` nulo, `register()` termina en `ClassLoader.php:391-392`, antes de tocar `$registeredLoaders`, y el arreglo sigue funcionando igual. Agregar a `ArranqueAutoloadTest.php` un caso que lo fije. Lo más simple es dentro del mismo proceso aparte: después de `registrarAutoload()`, imprimir `ClassLoader::getRegisteredLoaders()[$argv[1].'/vendor']->findFile('Tests\\Generador\\Modulos\\Soporte\\Arranque') !== false` y exigir `true`.

2. **La verificación final no puede fallar, así que no comprueba el criterio de aceptación** (plan:169 frente a plan:162-163).
   - **Causa:** `git diff --stat origin/develop...HEAD` sale siempre con 0, aunque la rama toque más archivos.
   - **Corrección:** reemplazarlo por un comando que falle si sobra o falta algo:
     `test "$(git diff --name-only origin/develop...HEAD | sort | tr '\n' ' ')" = "tests/Generador/Modulos/Soporte/Arranque.php tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php "`

3. **El test de aceptación prueba `class_exists`, no el falso verde de Pest que motiva el bug** (plan:97-103 y diagnóstico en plan:30-31).
   - **Hueco:** si alguien mueve `Arranque::registrarAutoload()` a un `beforeEach`, o cambia `->throws(X::class)` de modo que Pest lo tome como mensaje, ningún test lo detecta. El diagnóstico dice que con dos archivos en orden el segundo pasa en falso, y eso no queda cubierto.
   - **Corrección:** agregar un caso en proceso aparte que cree un archivo Pest temporal fuera de `tests/` con dos piezas:
     - el sondeo `class_exists(BolsaInvalida::class)`;
     - `Arranque::registrarAutoload()` y luego `it(...)->throws(BolsaInvalida::class)` cuyo cuerpo lance `new Error('Class "Hefesto\Modulos\Soporte\Bolsa\BolsaInvalida" not found')`.

     Hay que correrlo con `vendor/bin/pest <archivo>` y exigir salida distinta de 0. Si eso es demasiado caro para este carril, dejarlo explícito en `## Fuera de alcance` y no presentar el test actual como prueba del falso verde.

4. **Contradicción con las reglas del repo** (Tarea 2, plan:153). El CLAUDE.md del repo (sección Pint) dice «Do not run `vendor/bin/pint --test`».
   - **Corrección:** usar `php vendor/bin/pint --dirty --format agent` o `tools/dev/test-aislado.sh <nombre> --pint`, y comprobar después que `git status --porcelain` sale vacío para esos dos archivos.

5. **Hay un criterio que no se puede comprobar** (plan:156-157). «148 tests sin `failed`» se apoya en una cuenta de develop que el constructor no puede reproducir con el comando dado.
   - **Corrección:** el criterio es el código de salida 0 de `verificar.sh`, más que la línea `Tests:` no contenga `failed` ni `risky`. Quitar el número exacto, o fijarlo con su comando de medición en develop.

6. **El plan va por detrás del estado real de la rama.** La rama ya tiene los dos commits de las Tareas 1 y 2 (`d6f29a58` y `008ce374`, git status limpio), y el archivo ya trae la variante con `vendorDir`.
   - **Corrección:** si se acepta la objeción 1, el plan necesita una «Tarea 3» o un re-plan. Debe decir cómo corregir sobre esos commits (commit nuevo que cambia solo `Arranque.php:36` y el test añadido, sin reescribir la historia) y su rojo con `--rojo` antes del cambio.

Lo que sí está bien:
- `Tests\` está en `autoload-dev` (`composer.json:56`), así que el proceso hijo carga `Arranque`.
- `BolsaInvalida.php` existe en `presets/modulos/soporte/src/Bolsa/`.
- `dirname(__DIR__, 4)` apunta a la raíz del repo.
- `Process` recibe un arreglo y no pasa por la shell, así que no hay riesgo de inyección.

CRITICA: OBJECIONES
