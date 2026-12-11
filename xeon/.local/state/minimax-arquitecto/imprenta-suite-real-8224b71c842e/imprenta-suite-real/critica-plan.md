Revisé el plan contra el código. Tiene 11 objeciones concretas, con la corrección exacta para cada una.

1. **El rojo y el verde de la Tarea 1 no pueden correr así.** No existe `api/vendor` (no está `api/vendor/autoload.php`). `phpunit.xml:21` arranca con `vendor/autoload.php`, así que el `--rojo` registraría un fallo por falta de dependencias y no por el `TypeError`, y el verde nunca saldría 0. Además `composer.lock` exige PHP ≥ 8.4.1 (`docs/ESTADO-REAL.md:11`).
   - **Corrección:** agregar un paso 0 que corra `bash scripts/install-ci.sh api` (hace `composer install` en `api/`, `scripts/install-ci.sh:16-20`) y anexe `php -v` (debe ser ≥ 8.4.1) a `verificacion.txt`. Si la versión no alcanza, se escribe `bloqueo.md` y no se usa el script alternativo.
   - **Corrección:** confirmar que el rojo es el correcto con `--rojo '… phpunit --filter CalculadoraDeMermaTest 2>&1 | command grep -q "TypeError"'`, invertido como corresponda, o pedir que el log del rojo muestre `TypeError … conPorcentajeReal`.

2. **La Tarea 1 está sobredimensionada y es ambigua.** `DesgloseDeMerma.php:39` ya declara `?float $porcentajeReal = null`, y `toArray()` (`:76`) ya serializa `null`. Lo único roto es la firma en `DesgloseDeMerma.php:54`. La frase «quien lo muestre trata null como sin medir» no dice qué archivo tocar ni con qué prueba se acepta.
   - **Corrección:** limitar el fix a `public function conPorcentajeReal(?float $porcentajeReal): self` en `:54`, y corregir el `@param float` del docblock (`:32`) a `float|null`. La parte de la pantalla sale del alcance o se especifica con archivo y prueba.
   - **Corrección:** CalculadoraDeMermaTest no toca la base (`setUp` en `:27-32` solo instancia la clase), así que hay que quitar la vía alternativa de `merma-null.php`, que solo confunde.

3. **El diagnóstico de G2 está incompleto, y la Tarea 2 no autoriza el arreglo real.** Varias pruebas ya usan `comoEmpresa` (`AislamientoDeDatosTest.php:63-65`). Aun así fallan porque `PedidoFactory::definition()` crea `'cliente_id' => Cliente::factory()` (`PedidoFactory.php:26`) con su propio `Tenant::factory()` (`ClienteFactory.php:22`), y `de()` (`PedidoFactory.php:35-38`) solo reasigna `tenant_id`. El cliente queda en otra empresa y la RLS de `clientes` rechaza el INSERT (`000014:89-90`). Lo mismo pasa en `EntregaParcialTest.php:64`. Un helper de contexto no arregla esto.
   - **Corrección:** agregar a la Tarea 2: «`PedidoFactory::de(Tenant $t)` asigna también `'cliente_id' => Cliente::factory()->de($t)`; se permite editar `api/database/factories/*.php` solo para que sus foráneas por defecto queden en la misma empresa que `de()`».
   - **Corrección:** revisar igual `PapelFactory::de()`, que deja `plancha_id => Plancha::factory()` con otra empresa (`PapelFactory.php:30,44-47`), y `PruebaFactory`, que usa `PedidoItem::factory()` (`PruebaFactory.php:24`) aunque no existe `PedidoItemFactory.php`.

4. **La plantilla citada no compila en este repo.** `parqueadero/api/tests/TestCase.php:77` usa `ContextoTenant::VARIABLE`, y esa constante no existe en `api/app/Services/Tenancy/ContextoTenant.php` (usa el literal `'app.tenant_id'` en `:53-55`). Un constructor que copie «igual que la plantilla» provoca un error fatal en toda la suite.
   - **Corrección:** dar el helper literal: `protected function fijarEmpresa(string $tenantId): void { DB::selectOne("SELECT set_config('app.tenant_id', ?, false)", [$tenantId]); }`. Prohibir referenciar `ContextoTenant::VARIABLE` y prohibir agregar constantes a `ContextoTenant`, que es código de producto en zona de aislamiento.

5. **Falta prohibir que el contexto se fije globalmente.** Si el helper corre en `TestCase::setUp()` o en un trait aplicado a todas las clases, `la_funcion_de_contexto_falla_cerrado…` (`AislamientoDeDatosTest.php:141-150`) y `la_vista_de_empresas_se_puede_leer_sin_contexto…` (`:173-185`) dejan de probar lo que dicen.
   - **Corrección:** «el helper se llama explícitamente en el `setUp` de cada clase afectada o en cada prueba, nunca en `Tests\TestCase::setUp`. Tampoco se agrega `RefreshDatabase` a la base `TestCase`, porque rompería la corrida local de CalculadoraDeMermaTest sin base».

6. **G1 también choca con la RLS y el plan no lo dice.** `CalculadoraDeConsumoTest.php:48` crea `Plancha::factory()->deReferencia()->create()` sin `de()`, y `:211-216` crea `Papel` sin contexto. `planchas` y `papeles` tienen RLS (`000014:42-43`), así que agregar solo `RefreshDatabase`, como sugiere el plan, deja las 8 pruebas en rojo.
   - **Corrección:** elegir una sola vía.
     - (a) Recomendada: la calculadora lee relaciones (comentario en `:218-220`), así que usar `->make()` con `id` asignado a mano y sin tocar la base. Validarla con `phpunit --filter CalculadoraDeConsumoTest` en local, que sale 0 sin PostgreSQL.
     - (b) `RefreshDatabase`, crear el `Tenant`, llamar a `fijarEmpresa`, y crear la plancha y el papel con `->de($tenant)`.
   - **Corrección:** con la vía (a), el verde de la Tarea 2 incluye esa corrida local además de `php -l`.

7. **G4 ya se puede diagnosticar desde el código, y la sospecha del plan no se sostiene.**
   - `la_funcion_de_contexto_falla_cerrado…`: `app_tenant_id()` hace `NULLIF(current_setting('app.tenant_id', true), '')::uuid` (`000014:68`). Sin contexto eso devuelve `NULL` y no lanza: el `EXCEPTION WHEN others` solo atrapa un cast inválido. El defecto está en la función, no en el harness, y el comentario de `:57-64` lo contradice.
   - `no_se_puede_insertar…`: la política solo exige `tenant_id = app_tenant_id()` (`000014:90`), y la foránea es simple, `cliente_id → clientes.id` (`000006:61-64`). En PostgreSQL las comprobaciones de foránea no pasan por la RLS, así que se puede insertar un pedido de la empresa A que apunte a un cliente de la empresa B. Es un defecto real de aislamiento entre empresas, cercano a un IDOR por escritura.
   - **Corrección:** reescribir la Tarea 3 como «escribe `bloqueo.md` con estas dos causas (`000014:68` y `000006:61-64`, más la ausencia de una foránea compuesta `(tenant_id, cliente_id)`); no toques el harness para G4; G4 se queda en la lista con su comentario corregido en `fallos-conocidos.txt` y en `ESTADO-REAL.md`».
   - **Corrección:** prohibir explícitamente que una prueba fije un contexto inválido para forzar la excepción.
   - **Corrección:** el coordinador debe avisar a César del hallazgo de seguridad, que va al carril de zona sensible.

8. **El último criterio de aceptación es casi vacío.** `test $(grep -c "^Tests") -le 2 || grep -q "^# G5"` pasa con cualquier cantidad de líneas si existe un encabezado `# G5`. Tampoco comprueba cuáles son las líneas que quedan.
   - **Corrección:** reemplazarlo por tres comprobaciones:
     - ninguna línea de G1 a G3 sigue en la lista: `! command grep -qE '^Tests\\(Unit\\Calculadora|Feature\\(Entregas|Pruebas)\\)' api/tests/fallos-conocidos.txt`;
     - las líneas de G2 de `AislamientoDeDatosTest` (`una_empresa_no_ve…`, `cada_empresa_ve…`) ya no están;
     - toda línea fuera de las dos de G4 está bajo `# G5` y su prueba falla con un 500 por `authorize`, comprobado en `ci-log.txt`.

9. **Ninguna tarea tiene una prueba de aceptación real fuera de la CI, y la CI no es un criterio del plan.** El verde de la Tarea 2 es `php -l`, que pasa aunque no se toque ninguna prueba. Borrar líneas sin evidencia deja la CI en rojo por «SOBRA EN LA LISTA» o la deja verde por accidente.
   - **Corrección:** agregar un criterio de cierre: «el job `api` del PR termina en success y su log muestra `[comparar] sin fallos nuevos` y `no pasan: N`, con N igual a las líneas restantes de la lista». La Tarea 4 se repite hasta cumplirlo.

10. **La Tarea 4 permite agregar G5 a la lista sin evidencia.** Ese es justo el patrón de verde falso que el plan quiere eliminar.
    - **Corrección:** cada línea de G5 debe citar en `reporte.md` el fragmento de `ci-log.txt` con `Call to undefined method …::authorize()` o un 500 equivalente. Si la línea no cumple esa condición, no entra en G5.

11. **El alcance del comando de la Tarea 2 omite archivos.** `git diff --name-only origin/develop -- api` no incluye los archivos sin rastrear (por ejemplo, un trait nuevo antes del commit).
    - **Corrección:** usar `git ls-files -m -o --exclude-standard -- api` junto con el diff, o correr el comando después del commit.

CRITICA: OBJECIONES
