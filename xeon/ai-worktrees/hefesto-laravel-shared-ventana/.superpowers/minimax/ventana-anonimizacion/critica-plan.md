Revisé el plan contra el código real. Hay 6 objeciones: 2 de fondo y 4 menores.

1. **El `truncarAlDia()` del plan no pasa PHPStan nivel 8, y eso aparece recién en la verificación final, cuando ya hay 3 commits.**
   - **Causa.** Tarea 3.1 llama `$filas->getConnection()->getSchemaBuilder()`. Pero `$filas` es un `Illuminate\Database\Query\Builder` (`Bitacora.php:14`), y su `$connection` está declarado `@var ConnectionInterface` (`vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:47-49`). `ConnectionInterface` no declara `getSchemaBuilder()`: el archivo termina en la línea 186 y el único método parecido es `getDatabaseName()`. El repo corre Larastan a `level: 8` (`phpstan.neon:2,5`), así que PHPStan reporta un método inexistente.
   - **Por qué importa.** PHPStan solo corre en «Verificación final». Ahí el arreglo exige un cuarto commit o enmendar uno, y el criterio `git rev-list --count 6026f8f..HEAD = 3` lo rechaza.
   - **Corrección.**
     - Agregar un parámetro explícito: `private function truncarAlDia(Connection $conexion, Builder $filas, string $tabla, CarbonInterface $ventana, string $clave = 'id')`, con `use Illuminate\Database\Connection;`. Usar `$conexion->getSchemaBuilder()->getColumns($tabla)`.
     - En el `foreach`, llamarlo con `DB::connection()`. Para la persona, con `$titular->getConnection()`, que devuelve `Connection` concreta.
     - Agregar `vendor/bin/phpstan analyse --memory-limit=2G --no-progress` a los «Verdes» de las Tareas 2 y 3, antes de cada commit.

2. **El CHANGELOG, `modulo.md` y el contrato prometen más de lo que hace el código para quien llama `desvincular()` directo.**
   - `Bitacora.php:35-37` y `:421-423` dicen que «los sistemas del ecosistema» llaman `desvincular()` directamente, por ejemplo desde «eliminar mi cuenta».
   - Esos llamadores no pasan `desde`. Entonces la ventana es `now()` al entrar a `desvincular()`, y `truncarAlDia()` filtra `>= $ventana`.
   - Si el adoptante llamó `anonimizar()` un segundo antes, o fuera de la transacción, dos cosas quedan sin arreglar:
     - `personas.updated_at` no se trunca y conserva la hora exacta;
     - lo que escribió antes recibe el ref.
   - Es exactamente la fuga que el plan cierra solo para los dos llamadores internos. Sin embargo, el texto del CHANGELOG (3.5) dice sin condición «desvincular() trunca al día esos instantes».
   - **Corrección.**
     - En el docblock de `desvincular()` (2.1), en el ítem del CHANGELOG (3.5) y en el de `modulo.md` (3.6), agregar esta frase: «Quien llame `desvincular()` directo tiene que capturar `$instante = now()` antes de escribir la primera fila de la anonimización (incluido `anonimizar()`) y pasar `desde: $instante`. Sin `desde`, ni la ventana ni el truncado cubren lo escrito antes del segundo en curso.»
     - Agregar `grep -q "desde: \$instante" CHANGELOG.md` al primer Verde de la Tarea 3.

3. **El test 3c pasa aunque el código esté mal: no puede fallar.**
   - Su propósito declarado es vigilar que «el truncado va DESPUÉS de decidir quién recibe el ref y nunca toca `created_at`».
   - Pero en el código del plan pasan dos cosas:
     - `created_at` se excluye de las columnas;
     - aunque un implementador lo incluyera, el piso (`$piso = created_at` de la fila) deja el valor igual a sí mismo.
   - En ninguna mutación del orden o de las columnas cambia `created_at` ni el ref de la fila nacida. Lo único que lo haría fallar es ignorar `desde`, y eso ya lo cubre 1c.
   - **Corrección.** Hay dos opciones:
     - Reescribir el comentario de 3c y la línea del criterio de aceptación para que digan lo que realmente cubre («con `desde`, una fila nacida dentro queda sin ref y con `created_at` intacto»).
     - O reemplazarlo por un guard que sí pueda fallar. Por ejemplo, sobre `personas_de_prueba` sin piso: una tabla de fixture con un instante escrito en la ventana y sin `created_at`. Se afirma `00:00:00` y que la fila nacida dentro mantiene su `updated_at` sin tocar si no recibe el ref.

4. **«Commit (lo hace el script)» en la Tarea 1 es ambiguo.**
   - En las Tareas 2 y 3 dice solo «Commit:». `verificar.sh` guarda evidencia; nada en el plan indica que haga commit.
   - Si el constructor lo cree y no hace commit, el control final de «3 commits» falla. Si lo hace dos veces, también.
   - **Corrección.** Cambiar el texto a «Commit (lo hace el constructor, tras el rojo verificado):», igual que en las otras tareas.

5. **3a y 3d no son deterministas un día al año.**
   - La zona de los tests es `APP_TIMEZONE=America/Santiago` (`testbench.yaml:19`).
   - El día en que empieza el horario de verano en Chile, las 00:00 no existen. `startOfDay()` da 01:00, y las aserciones literales `'00:00:00'` y `str_ends_with(' 00:00:00')` de 3a fallan ese día.
   - **Corrección.** En 3a y 3d, reemplazar `now()->setTime(...)` por una fecha fija fuera de transición, por ejemplo `$this->travelTo(Carbon::parse('2026-06-10 13:37:21'))`. En 3d, encadenar las horas sobre esa misma fecha.
   - 3b depende del `beforeEach` de hoy, así que no puede usar fecha fija. Ya compara contra `startOfDay()` y no contra un literal; se deja así.

6. **Hay un paso condicional que el constructor no puede resolver bien.**
   - 3.1 dice «Si `InmutabilidadEnBaseDeDatos` está en otro namespace, se agrega su `use`».
   - Está en el mismo namespace `Hefesto\Shared\Privacidad` (`src/Privacidad/InmutabilidadEnBaseDeDatos.php:3`, igual que `Bitacora.php:3`).
   - **Corrección.** Escribirlo afirmativo: «Mismo namespace: no se agrega `use` para `InmutabilidadEnBaseDeDatos`».
   - Del mismo modo: «`Builder` ya está importado (`Bitacora.php:14`): se reutiliza».
   - Y nombrar exactos los `use` nuevos de `Bitacora.php`:
     - `Carbon\CarbonInterface`;
     - `Illuminate\Support\Carbon`;
     - `Illuminate\Database\Connection` (por la objeción 1).

**Comprobado y sin problema:**
- Los números de línea de los tres archivos de `src` coinciden.
- `freezeSecond()` existe (`InteractsWithTime.php:33`).
- `--filter` con espacios y acentos funciona: Pest filtra por el nombre imprimible (`vendor/pestphp/pest/overrides/Runner/Filter/NameFilterIterator.php:101-104`).
- El trigger deja `updated_at` libre en la bitácora (`InmutabilidadEnBaseDeDatos.php:93-96`).
- La tabla de la EIPD tiene 5 columnas y ninguna fila (`stubs/privacidad/eipd.md:23-24`).
- Los imports que la Tarea 1 da por existentes están todos.
- El test existente de `AnonimizacionDelGrafoTest.php:470` sigue siendo compatible con el truncado.

CRITICA: OBJECIONES
