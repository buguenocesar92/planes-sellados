# Plan: una unidad base por familia (kilo, metro, litro) en hefesto-app-ferreteria

## Objetivo
Dejar verde el CI de develop y main. Hoy fallan 3 tests de `MatrizDeVariantesTest` con
`UniqueConstraintViolationException … unidades_medida_unica_base` (run 47672539083 de main). Decisión de César del 6-dic
(vía CEREBRO): una ferretería tiene **una unidad base por familia** (kilo, metro, litro), no una sola. El índice
se ajusta con una migración nueva.

## Diagnóstico
- `api/database/migrations/2026_10_18_000002_crear_sucursales_y_unidades.php:91-98`: el índice parcial único
  `unidades_medida_unica_base ON unidades_medida (tenant_id) WHERE es_base = true` admite una sola base por ferretería.
- `api/app/Services/Unidades/ConversorDeUnidades.php:241-262`: el conversor ya modela familias (la familia de una
  unidad es su unidad base, y convertir entre familias distintas lanza `unidades_incompatibles`). Su docblock dice que
  el índice garantiza una sola base por ferretería; queda desactualizado.
- `api/app/Http/Requests/StoreUnidadMedidaRequest.php:85`: el mensaje dice «es la base de la ferreteria».
- `api/tests/Feature/Catalogo/MatrizDeVariantesTest.php:100-180`: las 3 pruebas crean una segunda base y traen el
  comentario «DECISION DE NEGOCIO PENDIENTE».
- `api/app/Services/Unidades/ConversorDeUnidades.php:125-137`: `presentacionEnUnidadesDeVenta` devuelve 1 si la unidad
  de contenido es la de venta. `test_la_bolsa_de_cemento_se_convierte_en_kilos` arma la variante con
  `conUnidades($producto, $bolsa, $bolsa, '40')` y espera 40: un bug latente de la prueba, oculto hasta hoy por la
  violación del índice. El caso documentado (docblock en la línea 118 y docs/02) es «bolsa de 40 kg vendida en kilos da 40».
- `api/app/Http/Requests/StoreUnidadMedidaRequest.php:53`: `unidad_base_id` solo exige `exists:unidades_medida,id`; nada
  impide que una derivada apunte a otra derivada, y `familiaDe()` resuelve un solo salto. Con varias bases por
  ferretería se valida que la base apuntada sea `es_base = true` y de la misma ferretería.
- El CHECK `unidades_medida_base_valida` (000002, en torno a la línea 110) ya exige que una base tenga
  `unidad_base_id IS NULL` y un factor 1, y que una derivada tenga base y un factor distinto de 1. `unique(['tenant_id','codigo'])` se mantiene. Con eso y la
  validación del formulario, cada base define su propia familia y no hace falta columna nueva.

## Datos de cliente: no
Código genérico de la app de ferretería de Hefesto, con pruebas sobre datos sintéticos. No hay datos de clientes ni de la municipalidad.

## Patrones de diseño (Refactoring Guru)
**No**: es un cambio de restricción en la base y de textos; ningún patrón aporta nada aquí.

## Reglas del constructor
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- `verificacion.txt` es de solo anexar. Prohibido: Docker, push, `gh`, red, `composer install/update`, `carga-segura`,
  `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`, `core.hooksPath`, editar la skill o el arnés, leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<mensaje en español con el porqué>' -- <rutas>`, con los hooks
  activos y sin Co-Authored-By ni atribución a una IA.
- No edites la migración 000002 (ya corrió en las bases existentes): el cambio va en una migración nueva.
- La suite (PHPUnit con PostgreSQL) corre en el CI de GitHub del PR, que lanza el arquitecto. En local se verifica
  solo con los comandos de abajo: NO se ejecutan migraciones ni PHPUnit (lo dirá el reporte).
- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Tarea 1: migración que permite una base por familia
1. Crea `api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php` con este contenido exacto:
```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Support\Facades\DB;

/*
| Una unidad base por familia (kilo, metro, litro), no una por ferreteria.
| Decision de negocio del 6-dic-2026. Cada unidad base define su familia: las
| derivadas apuntan a ella con unidad_base_id, y el CHECK
| unidades_medida_base_valida (000002) sigue exigiendo que una base no tenga
| base y valga 1. Convertir entre familias distintas lo rechaza el conversor
| (unidades_incompatibles).
*/
return new class extends Migration
{
    public function up(): void
    {
        DB::unprepared('DROP INDEX IF EXISTS public.unidades_medida_unica_base;');
    }

    public function down(): void
    {
        // Falla si alguna ferreteria ya tiene mas de una base: volver atras
        // obliga a decidir antes con que base se queda cada una.
        DB::unprepared(<<<'SQL'
            CREATE UNIQUE INDEX unidades_medida_unica_base
                ON public.unidades_medida (tenant_id)
                WHERE es_base = true;
        SQL);
    }
};
```
2. En `api/tests/Feature/Catalogo/MatrizDeVariantesTest.php` agrega `use Illuminate\Support\Facades\DB;` entre los `use`
   de las líneas 7-12 (orden alfabético: después de `use App\Services\Unidades\ConversorDeUnidades;`).
3. En el mismo archivo, inserta este método **inmediatamente después** de
   `test_una_unidad_con_mas_de_seis_decimales_se_rechaza()` (que termina en torno a la línea 246) y **antes** del
   docblock de `private function gerente()`:
```php
    public function test_una_ferreteria_tiene_una_base_por_familia(): void
    {
        // Decision de negocio (6-dic-2026): kilo, metro y litro son familias
        // distintas, cada una con su base, en la misma ferreteria.
        $kilo = UnidadMedida::factory()->base()->create(['codigo' => 'KGF', 'nombre' => 'Kilogramo']);
        $metro = UnidadMedida::factory()->base()->create(['codigo' => 'MTF', 'nombre' => 'Metro']);

        $this->assertSame((string) $kilo->tenant_id, (string) $metro->tenant_id);
        $this->assertSame(
            0,
            (int) DB::scalar("SELECT count(*) FROM pg_indexes WHERE schemaname = 'public' AND indexname = 'unidades_medida_unica_base'")
        );
    }
```
4. En `test_la_bolsa_de_cemento_se_convierte_en_kilos`, corrige el bug latente de la prueba: cambia
   `->conUnidades($producto, $bolsa, $bolsa, '40')` por `->conUnidades($producto, $bolsa, $base, '1')` (una bolsa de
   40 kg vendida en kilos), y el comentario de dos líneas que sigue a `$variante->refresh();` por:
   `// El producto se mide en kilos y se vende por kilo: una bolsa de 40 kg son 40 unidades de venta.`
   El resto de la prueba (las aserciones `'40.000'` y `'500.000'`) no cambia.

Verificación roja (antes de los pasos 1-4):
`bash $S/verificar.sh unidad-base-por-familia 1 --rojo 'php -l api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php && php -l api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && grep -q "^        DB::unprepared(.DROP INDEX IF EXISTS public.unidades_medida_unica_base;.);" api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php && grep -q "CREATE UNIQUE INDEX unidades_medida_unica_base" api/database/migrations/2026_12_06_000001_unidad_base_por_familia.php && grep -q "^use Illuminate.Support.Facades.DB;" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && grep -q "schemaname = .public. AND indexname = .unidades_medida_unica_base." api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && grep -q "conUnidades(.producto, .bolsa, .base, .1.)" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && ! grep -q "conUnidades(.producto, .bolsa, .bolsa, .40.)" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && test "$(grep -n "function test_una_ferreteria_tiene_una_base_por_familia" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php | cut -d: -f1)" -lt "$(grep -n "private function gerente" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php | cut -d: -f1)"'`

Verificación verde (después): el mismo comando, sin `--rojo`.

Commit: `fix(unidades): una unidad base por familia y no una por ferreteria`, con las dos rutas.

## Tarea 2: la unidad derivada apunta a una base de la misma ferretería
1. En `StoreUnidadMedidaRequest::rules()`, la regla de `unidad_base_id` pasa a ser:
```php
            'unidad_base_id' => [
                'nullable',
                'uuid',
                Rule::exists('unidades_medida', 'id')
                    ->where('tenant_id', $this->usuario()->tenant_id)
                    ->where('es_base', true),
            ],
```
2. En `messages()`, `'unidad_base_id.exists'` pasa a ser
   `'La unidad base indicada no existe o no es una unidad base de esta ferreteria.'`.
3. En `MatrizDeVariantesTest`, inmediatamente después de `test_una_ferreteria_tiene_una_base_por_familia()` agrega:
```php
    public function test_una_unidad_derivada_no_puede_apuntar_a_otra_derivada(): void
    {
        $base = UnidadMedida::factory()->base()->create(['codigo' => 'KGD', 'nombre' => 'Kilogramo']);
        $bolsa = UnidadMedida::factory()->derivada($base, '40', 'BOLSA40D', 'Bolsa de 40 kg')->create();

        $this->actingAs($this->gerente())
            ->postJson('/api/v1/unidades', [
                'codigo' => 'PALLET',
                'nombre' => 'Pallet',
                'unidades_por_base' => '50',
                'unidad_base_id' => $bolsa->id,
            ])
            ->assertStatus(422)
            ->assertJsonValidationErrors('unidad_base_id');
    }

    public function test_una_unidad_base_no_declara_otra_base(): void
    {
        $this->actingAs($this->gerente())
            ->postJson('/api/v1/unidades', [
                'codigo' => 'LITRO',
                'nombre' => 'Litro',
                'es_base' => true,
                'unidades_por_base' => '1',
                'unidad_base_id' => $this->contexto->unidadBase->id,
            ])
            ->assertStatus(422)
            ->assertJsonValidationErrors(['unidad_base_id' => 'es la base de su familia.']);
    }
```

Verificación roja (antes de los pasos 1-3):
`bash $S/verificar.sh unidad-base-por-familia 2 --rojo 'php -l api/app/Http/Requests/StoreUnidadMedidaRequest.php && php -l api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && grep -q "^                    ->where(.es_base., true)," api/app/Http/Requests/StoreUnidadMedidaRequest.php && grep -q "no es una unidad base de esta ferreteria." api/app/Http/Requests/StoreUnidadMedidaRequest.php && grep -q "function test_una_unidad_derivada_no_puede_apuntar_a_otra_derivada" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && grep -q "function test_una_unidad_base_no_declara_otra_base" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php'`

Verificación verde (después): el mismo comando, sin `--rojo`. (La prueba `test_una_unidad_base_no_declara_otra_base` queda en verde en CI solo tras la Tarea 3, que cambia el mensaje: el CI corre al final, así que no hay rojo intermedio publicado.)

Commit: `fix(unidades): una unidad derivada solo apunta a una base de su ferreteria`, con las dos rutas.

## Tarea 3: textos al día
1. `MatrizDeVariantesTest.php`: en las 3 pruebas, reemplaza cada bloque de 8 líneas «DECISION DE NEGOCIO PENDIENTE…» por
   la línea `// Decision de negocio (6-dic-2026): una unidad base por familia; esta prueba usa una segunda familia.`
2. `ConversorDeUnidades.php`: en el docblock de `familiaDe`, cambia la frase «El indice parcial
   `unidades_medida_unica_base` garantiza que solo haya una por ferreteria.» (dos líneas) por
   `     * Una ferreteria tiene una unidad base por familia (kilo, metro, litro);` y
   `     * cada base define su familia.`
3. `StoreUnidadMedidaRequest.php:85`: el mensaje pasa a ser
   `'La unidad base no declara otra unidad base: es la base de su familia.'`
4. `api/database/factories/UnidadMedidaFactory.php:41`: el comentario pasa a ser `/** Una unidad base (su propia familia): piezas. */`.
5. `docs/02-MODELO-DE-DATOS.md`: después de la tabla de ejemplo de unidades (en torno a la línea 190), agrega el párrafo
   `**Una base por familia.** Una ferretería puede tener varias unidades base, una por familia (kilo, metro, litro). Cada base define su familia; una unidad derivada apunta a una base de la misma ferretería, y convertir entre familias distintas da `unidades_incompatibles`.`

Verificación roja (antes de los pasos 1-5):
`bash $S/verificar.sh unidad-base-por-familia 3 --rojo 'php -l api/app/Services/Unidades/ConversorDeUnidades.php && php -l api/app/Http/Requests/StoreUnidadMedidaRequest.php && php -l api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && php -l api/database/factories/UnidadMedidaFactory.php && ! grep -rq "DECISION DE NEGOCIO PENDIENTE" api/tests/Feature/Catalogo/MatrizDeVariantesTest.php && ! grep -rq "base de la ferreteria" api/app api/database && ! grep -rq "garantiza que solo haya" api/app && test "$(grep -c "una unidad base por familia; esta prueba usa una segunda familia." api/tests/Feature/Catalogo/MatrizDeVariantesTest.php)" -eq 3 && grep -q "es la base de su familia." api/app/Http/Requests/StoreUnidadMedidaRequest.php && grep -q "cada base define su familia." api/app/Services/Unidades/ConversorDeUnidades.php && grep -q "Una unidad base (su propia familia): piezas." api/database/factories/UnidadMedidaFactory.php && grep -q "Una base por familia" docs/02-MODELO-DE-DATOS.md'`

Verificación verde (después): el mismo comando, sin `--rojo`.

Commit: `docs(unidades): textos al día con una base por familia`, con las rutas tocadas.

## Final
`bash $S/verificar.sh unidad-base-por-familia final 'red-team-fuzzer .'` y
`bash $S/verificar.sh unidad-base-por-familia final 'universal-pattern-detector --with-semgrep .'`.
Escribe `.superpowers/minimax/unidad-base-por-familia/reporte.md` con lo que hiciste, los commits y el resultado de cada
verificación, y deja escrito que las migraciones y PHPUnit contra PostgreSQL **no se ejecutaron localmente**: quedan
para el CI del PR.

## Fuera de alcance
Columna `familia`, cadenas de más de un salto en `familiaDe()` (la Tarea 2 las impide en el formulario), el frontend,
la migración 000002, push y PR (los hace el arquitecto).

## Críticas
- 6-dic, Gemini (gemini-4-neon-high), por error desde el arnés: 5 objeciones, todas incorporadas (bug latente del test
  de la bolsa, import y posición del test, verificaciones positivas, validación de la base apuntada, prueba HTTP y
  constancia de lo no ejecutado). Re-sello con `ARQ_CRITICOS=copilot` (orden 6-dic: nada de Gemini desde el arnés).

## Sellado sin crítica (6-dic)
Zona no sensible. Re-sellado con `ARQ_CRITICOS=copilot,deepseek`: Copilot en enfriamiento, DeepSeek HTTP 402 (rc=6). Gemini no se usa desde el arnés (orden del 6-dic). Se sella con `ARQ_CRITICA_PLAN=0`; la revisión de MiniMax meticuloso y el CI del PR son la red.

PLAN_LISTO
