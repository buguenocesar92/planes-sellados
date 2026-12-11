# Plan `scaffold-rls-falla-cerrado-fk-tenant`: la RLS emitida falla cerrado y las FK entre tablas aisladas no cruzan tenants

## Datos de cliente: no

## Diagnóstico (léelo primero)

Hallazgo de dev-c9 en `hefesto-app-imprenta`, verificado por dev-8e y por el arquitecto. El emisor del importador del scaffold tiene los mismos dos defectos:

1. **Una FK simple cruza tenants.** `generador/Importador/Emisor/MigracionPortableEmitter.php:96-112` (`claveForanea`) y `:124-130` (`constrained`) emiten `foreignUuid('x_id')->constrained('padre')`, una FK sobre `id` sola. PostgreSQL comprueba las FK sin pasar por la RLS, así que con el tenant A fijado se puede insertar una fila hija que apunte a un padre del tenant B. Ejemplo del dorado: `tests/Generador/fixtures/emisores/veterinaria/database/migrations/0002_create_vet_atenciones_table.php:21`, `vet_atenciones.paciente_id` → `vet_pacientes.id`.
2. **La política no falla cerrado.** `MigracionPortableEmitter.php:293-298` (`archivo`) emite `USING ("tenant_id"::text = current_setting('app.tenant_id', true))`. Sin contexto, `current_setting(..., true)` devuelve NULL y la comparación también da NULL. Se ocultan las filas, pero no se lanza error: la app sigue con una lista vacía y el olvido del contexto (un job, un comando, Octane) no se nota. Además la política no tiene `WITH CHECK` explícito.

El middleware emitido (`generador/Importador/Emisor/AlcanceDeTenantEmitter.php:120-123` y 133-154) fija `''` cuando no hay tenant, y su docblock dice «cero filas: falla cerrada». Con este cambio, una consulta sin tenant lanza error, así que ese docblock queda falso y se corrige.

`tests/Generador/ModulosPortablesTest.php:105-162` es el único test que ejerce la RLS emitida en PostgreSQL de verdad. Hoy exige «sin set_config … cero filas» (`:146`), que es justo el comportamiento que se cambia. Solo corre cuando hay `PORTABILIDAD_PGSQL_HOST`: en el job `tests` («Pint + Pest», `.github/workflows/ci.yml:107-108` y `:158-163`) sí, y en local no, porque no hay PostgreSQL ni se permite Docker.

Copias doradas que cambian. `module verify` compara cada byte y cada sha256:
- `tests/Generador/fixtures/emisores/veterinaria/database/migrations/0001_create_vet_pacientes_table.php` y `0002_create_vet_atenciones_table.php`;
- `tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php`;
- las mismas tres rutas bajo `tests/Generador/fixtures/modulos/veterinaria/`, que hoy son idénticas a las de `emisores/` (`diff -r` vacío);
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`, con los sha256 de esas tres rutas (líneas 37, 47 y 48).

El dorado de `academia` (`multitenant_sin_rls`) no cambia: sus entidades no están aisladas.

## Patrones de diseño (Refactoring Guru)

No amerita patrón. Son tres sentencias SQL más que emite un método privado del emisor existente, con la misma forma que la RLS actual.

## Decisiones

- **Función de contexto.** Se llama `hefesto_tenant_actual()`, como en el spec V6 (`docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md:432`). Lee la variable `app.tenant_id`, que es la que ya fija el middleware emitido; no se cambia a `hefesto.tenant_id` en este carril. Cada migración aislada la crea con `CREATE OR REPLACE`, así que es idempotente. El `down` no la borra, porque la comparten varias tablas y módulos.
- **FK compuesta.** Se emite solo cuando la tabla hija y la tabla padre están aisladas (`Esquema::esAislada`) y la columna de la FK no es la clave de tenant. Toda tabla aislada recibe un `UNIQUE (clave, primaria)`, que es el destino de la FK compuesta. La FK simple de Laravel se conserva: en MariaDB es la única, y en PostgreSQL convive con la compuesta. `set_null` usa `ON DELETE SET NULL ("x_id")` con lista de columnas, que exige PostgreSQL ≥ 15. La CI usa `postgres:17-alpine`.
- **Clave de tenant como primaria.** Si la primaria de la tabla es la clave de tenant, no se emite el `UNIQUE` (sería `UNIQUE (tenant_id, tenant_id)`) ni FK compuestas hacia esa tabla. En su lugar, la hija aislada recibe `CHECK ("{campo}" IS NULL OR "{campo}" = "{clave}")` con nombre `{tabla}_{campo}_tenant_check`: la FK simple solo comprueba que el padre exista, y sin el CHECK un pedido del tenant A podría apuntar a la empresa B.
- **Tipos de la clave de tenant.** Si la clave de tenant de la hija y la del padre tienen tipos distintos, el emisor lanza `ErrorDeEmision("La clave de tenant de {hija} y {padre} tienen tipos distintos.")`, con `{hija}` y `{padre}` como nombres de tabla.
- **Sin interpolación.** El emisor escribe el bloque de la función con un nowdoc o con comillas simples de PHP; nunca con comillas dobles, porque `$hefesto` se interpolaría.
- **Orden dentro del bloque pgsql:** la función, el `UNIQUE` propio, las FK compuestas en el orden de los campos de la entidad, y después `ENABLE`, `FORCE` y `POLICY`. Una autorreferencia funciona porque el `UNIQUE` va antes que la FK.

## Reglas duras para el constructor (zona sensible: aislamiento de tenant. Construye **Sonnet** por la opción B; revisa **Copilot cuenta 2** (otra casa). Orden de dev-8e al levantar la pausa del 6-dic)

- Tocas solo las rutas de cada tarea.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- El commit lo hace el script, con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.
- PHPStan siempre **completo** (`env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G`).
- Los sha256 del manifiesto se recalculan con `sha256sum`, nunca a mano.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 0b4644e4 HEAD'
```

## Tarea 1: el test de PostgreSQL exige fallar cerrado y rechaza la FK cruzada (rojo remoto)

**Rutas:** `tests/Generador/ModulosPortablesTest.php`.

**Cambio 1.** En el test existente `las migraciones del módulo veterinaria suben y se revierten enteras` (`:105-162`), reemplaza solo la línea `:146` (la del `expect(... count())->toBe(0, ...)`), dejando intactas las líneas 144-145:

```php
            expect(DB::connection($conexion)->table($tabla)->count())->toBe(0, 'sin set_config de app.tenant_id la RLS debe mostrar cero filas');
```

por:

```php
            expect(fn () => DB::connection($conexion)->table($tabla)->count())
                ->toThrow(Illuminate\Database\QueryException::class, 'Sin tenant en la sesion');
            DB::purge($conexion);
            entrarSinBypassDeRls($conexion, $tabla);
```

El `purge` hace falta porque PostgreSQL deja abortada la transacción implícita tras el error. Después se vuelve a entrar sin bypass, para el `set_config` del tenant A que sigue.

**Cambio 2.** Agrega al final del archivo este test nuevo (cópialo exacto):

```php
it('en PostgreSQL una atención no puede apuntar al paciente de otro tenant', function () {
    $conexion = conexionDeModuloPortable('PostgreSQL');
    if ($conexion === null) {
        expect(true)->toBeTrue();
        test()->markTestSkipped('Sin host para PostgreSQL (PORTABILIDAD_PGSQL_HOST): no se comprobó la FK compuesta.');
    }
    if (! in_array('pgsql', PDO::getAvailableDrivers(), true) && seOmitePorHerramientaAusente('pdo_pgsql')) {
        test()->markTestSkipped('Este PHP no tiene pdo_pgsql.');
    }

    $copia = sys_get_temp_dir().'/modulo-portable-fk-'.bin2hex(random_bytes(4));
    (new Filesystem)->mirror(base_path('tests/Generador/fixtures/modulos/veterinaria/database/migrations'), $copia);
    $opciones = ['--database' => $conexion, '--path' => $copia, '--realpath' => true, '--force' => true];
    $ir = json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/modulos/veterinaria/modulo.ir.json')), true, flags: JSON_THROW_ON_ERROR);
    $paciente = collect($ir['entities'])->firstWhere('table', 'vet_pacientes');
    $atencion = collect($ir['entities'])->firstWhere('table', 'vet_atenciones');
    [$a, $b] = [(string) Str::uuid(), (string) Str::uuid()];

    try {
        expect(Artisan::call('migrate', $opciones))->toBe(0, Artisan::output());
        $db = DB::connection($conexion);
        $rol = $db->selectOne('select rolsuper, rolbypassrls from pg_roles where rolname = current_user');
        if ($rol->rolsuper || $rol->rolbypassrls) {
            $db->unprepared("DO \$\$ BEGIN IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'modulo_rls_prueba') THEN CREATE ROLE modulo_rls_prueba NOLOGIN NOSUPERUSER NOBYPASSRLS; END IF; END \$\$;");
            $db->unprepared('GRANT USAGE ON SCHEMA public TO modulo_rls_prueba; GRANT SELECT, INSERT ON vet_pacientes, vet_atenciones TO modulo_rls_prueba; SET ROLE modulo_rls_prueba;');
        }

        $pacientes = [];
        foreach ([$a, $b] as $tenant) {
            $db->select("select set_config('app.tenant_id', ?, false)", [$tenant]);
            $fila = filaDePruebaDeModulo($paciente, $conexion, 'tenant_id', $tenant);
            $db->table('vet_pacientes')->insert($fila);
            $pacientes[$tenant] = $fila['id'];
        }

        $db->select("select set_config('app.tenant_id', ?, false)", [$a]);
        $propia = array_merge(filaDePruebaDeModulo($atencion, $conexion, 'tenant_id', $a), ['paciente_id' => $pacientes[$a]]);
        $db->table('vet_atenciones')->insert($propia);
        expect($db->table('vet_atenciones')->pluck('id')->all())->toBe([$propia['id']]);

        $cruzada = array_merge(filaDePruebaDeModulo($atencion, $conexion, 'tenant_id', $a), ['paciente_id' => $pacientes[$b]]);
        expect(fn () => $db->table('vet_atenciones')->insert($cruzada))
            ->toThrow(Illuminate\Database\QueryException::class, 'vet_atenciones_paciente_id_tenant_foreign');

        $ajena = array_merge(filaDePruebaDeModulo($atencion, $conexion, 'tenant_id', $b), ['paciente_id' => $pacientes[$b]]);
        expect(fn () => $db->table('vet_atenciones')->insert($ajena))
            ->toThrow(Illuminate\Database\QueryException::class, 'row-level security policy');
    } finally {
        DB::purge($conexion);
        Artisan::call('migrate:reset', $opciones);
        DB::purge($conexion);
        (new Filesystem)->remove($copia);
    }
});
```

Rojo esperado, solo en la CI de GitHub (en local los dos tests se saltan):
- el test existente falla porque `count()` no lanza (hoy devuelve 0);
- el nuevo falla porque el `insert` cruzado no lanza (hoy la FK simple lo acepta).

**Verificación local** (sintaxis y que el archivo carga; los tests de PostgreSQL se saltan):

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant 1 'php -l tests/Generador/ModulosPortablesTest.php && COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-t1 -- ./vendor/bin/pest tests/Generador/ModulosPortablesTest.php --fail-on-incomplete'
```

Modo `commit-antes`: el commit va sin rojo local. El rojo lo comprueba el arquitecto en remoto (ver «Rojo remoto de la Tarea 1»).

Commit: `test(import): la RLS emitida debe fallar cerrado y la FK no debe cruzar tenants`

## Tarea 2: el emisor emite la función que falla cerrado, WITH CHECK y FK compuestas

**Rutas:**
- `generador/Importador/Emisor/MigracionPortableEmitter.php`
- `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`
- `tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php`
- las seis copias doradas del diagnóstico
- `tests/Generador/fixtures/modulos/veterinaria/manifest.json`

### Tests nuevos (agrégalos exactos al final de `MigracionPortableEmitterTest.php`)

```php
function emisoresIrAislado(array $entidades): array
{
    $ir = emisoresIrBase($entidades);
    $ir['module']['multi_tenant_key'] = 'tenant_id';
    $ir['entities'] = array_map(fn (array $e) => array_merge($e, ['rls_isolated' => true]), $ir['entities']);

    return $ir;
}

it('una tabla aislada falla cerrado, tiene WITH CHECK y un UNIQUE (tenant, primaria)', function () {
    $mapa = emisoresMigraciones(emisoresIrAislado([
        emisoresEntidad('Cliente', 'clientes', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')]),
    ]));
    $php = $mapa['database/migrations/0001_create_clientes_table.php'];

    expect($php)->toContain('CREATE OR REPLACE FUNCTION hefesto_tenant_actual() RETURNS text')
        ->and($php)->toContain("RAISE EXCEPTION 'Sin tenant en la sesion: app.tenant_id no esta fijado' USING ERRCODE = '42501';")
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "clientes" ADD CONSTRAINT "clientes_tenant_id_id_unique" UNIQUE ("tenant_id", "id")\');')
        ->and($php)->toContain('DB::statement(\'CREATE POLICY "clientes_tenant" ON "clientes" USING ("tenant_id"::text = hefesto_tenant_actual()) WITH CHECK ("tenant_id"::text = hefesto_tenant_actual())\');')
        ->and($php)->not->toContain("= current_setting(\\'app.tenant_id\\', true)");
});

it('una FK entre tablas aisladas es compuesta con el tenant y respeta on_delete', function () {
    $mapa = emisoresMigraciones(emisoresIrAislado([
        emisoresEntidad('Pedido', 'pedidos', [
            emisoresCampo('id', 'uuid', ['primary' => true]),
            emisoresCampo('tenant_id', 'uuid'),
            emisoresCampo('cliente_id', 'uuid'),
            emisoresCampo('vendedor_id', 'uuid', ['nullable' => true]),
            emisoresCampo('padre_id', 'uuid', ['nullable' => true]),
        ], [
            ['type' => 'belongsTo', 'target' => 'Cliente', 'foreign_key' => 'cliente_id', 'on_delete' => 'cascade'],
            ['type' => 'belongsTo', 'target' => 'Vendedor', 'foreign_key' => 'vendedor_id', 'on_delete' => 'set_null'],
            ['type' => 'belongsTo', 'target' => 'Pedido', 'foreign_key' => 'padre_id', 'on_delete' => 'restrict'],
        ]),
        emisoresEntidad('Cliente', 'clientes', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')]),
        emisoresEntidad('Vendedor', 'vendedores', [emisoresCampo('codigo', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')]),
    ]));
    $php = $mapa['database/migrations/0003_create_pedidos_table.php'];

    expect($php)->toContain('DB::statement(\'ALTER TABLE "pedidos" ADD CONSTRAINT "pedidos_cliente_id_tenant_foreign" FOREIGN KEY ("tenant_id", "cliente_id") REFERENCES "clientes" ("tenant_id", "id") ON DELETE CASCADE\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "pedidos" ADD CONSTRAINT "pedidos_vendedor_id_tenant_foreign" FOREIGN KEY ("tenant_id", "vendedor_id") REFERENCES "vendedores" ("tenant_id", "codigo") ON DELETE SET NULL ("vendedor_id")\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "pedidos" ADD CONSTRAINT "pedidos_padre_id_tenant_foreign" FOREIGN KEY ("tenant_id", "padre_id") REFERENCES "pedidos" ("tenant_id", "id") ON DELETE RESTRICT\');')
        ->and(strpos($php, '"pedidos_tenant_id_id_unique"'))->toBeLessThan(strpos($php, '"pedidos_padre_id_tenant_foreign"'))
        ->and(strpos($php, '"pedidos_padre_id_tenant_foreign"'))->toBeLessThan(strpos($php, 'ENABLE ROW LEVEL SECURITY'))
        ->and($php)->toContain("\$table->foreignUuid('cliente_id')->constrained('clientes')->cascadeOnDelete();");
});

it('si la clave de tenant es la primaria no hay UNIQUE ni FK compuesta hacia esa tabla', function () {
    $mapa = emisoresMigraciones(emisoresIrAislado([
        emisoresEntidad('Pedido', 'pedidos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid'), emisoresCampo('empresa_id', 'uuid')],
            [['type' => 'belongsTo', 'target' => 'Empresa', 'foreign_key' => 'empresa_id', 'on_delete' => 'restrict']]),
        emisoresEntidad('Empresa', 'empresas', [emisoresCampo('tenant_id', 'uuid', ['primary' => true])]),
    ]));

    expect($mapa['database/migrations/0001_create_empresas_table.php'])->not->toContain('_unique" UNIQUE')
        ->and($mapa['database/migrations/0002_create_pedidos_table.php'])->not->toContain('pedidos_empresa_id_tenant_foreign')
        ->and($mapa['database/migrations/0002_create_pedidos_table.php'])->toContain('DB::statement(\'ALTER TABLE "pedidos" ADD CONSTRAINT "pedidos_empresa_id_tenant_check" CHECK ("empresa_id" IS NULL OR "empresa_id" = "tenant_id")\');')
        ->and($mapa['database/migrations/0002_create_pedidos_table.php'])->toContain('"pedidos_tenant_id_id_unique"');
});

it('rechaza una FK compuesta si la clave de tenant tiene tipos distintos', function () {
    expect(fn () => emisoresMigraciones(emisoresIrAislado([
        emisoresEntidad('Pedido', 'pedidos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid'), emisoresCampo('cliente_id', 'uuid')],
            [['type' => 'belongsTo', 'target' => 'Cliente', 'foreign_key' => 'cliente_id', 'on_delete' => 'restrict']]),
        emisoresEntidad('Cliente', 'clientes', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'string')]),
    ])))->toThrow(Generador\Importador\Emisor\ErrorDeEmision::class, 'La clave de tenant de pedidos y clientes tienen tipos distintos.');
});

it('una FK hacia una tabla no aislada sigue siendo simple', function () {
    $ir = emisoresIrAislado([
        emisoresEntidad('Pedido', 'pedidos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid'), emisoresCampo('region_id', 'uuid')],
            [['type' => 'belongsTo', 'target' => 'Region', 'foreign_key' => 'region_id', 'on_delete' => 'restrict']]),
        emisoresEntidad('Region', 'regiones', [emisoresCampo('id', 'uuid', ['primary' => true])]),
    ]);
    $ir['entities'][1]['rls_isolated'] = false;
    $mapa = emisoresMigraciones($ir);

    expect($mapa['database/migrations/0002_create_pedidos_table.php'])->not->toContain('_tenant_foreign')
        ->and($mapa['database/migrations/0001_create_regiones_table.php'])->not->toContain('ROW LEVEL SECURITY');
});
```

Si `ValidadorIr` rechaza alguno de estos IR (por ejemplo, porque exige el campo `tenant_id` en una entidad no aislada, o un `hasMany` recíproco), **no cambies los tests**: escribe bloqueo.md con el error del validador y PARA.

### Rojo

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant 2 --rojo 'test -z "$(git status --porcelain -- generador tests/Generador/fixtures)" || { echo "generador/ o fixtures/ tienen cambios: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-rojo2 -- ./vendor/bin/pest tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php --filter "falla cerrado, tiene WITH CHECK|es compuesta con el tenant|sigue siendo simple|clave de tenant es la primaria|tipos distintos" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +4 failed, 1 passed(, [0-9]+ [a-z]+)* \(" "$o.l" && grep -qF "hefesto_tenant_actual" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|MissingAppKey|Fatal error|ValidadorIr|no es válido)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
```

Fallan cuatro: los dos primeros, el de la clave primaria (hoy no hay `UNIQUE`) y el de tipos distintos (hoy no lanza). «Sigue siendo simple» ya pasa hoy, y queda como candado. La aserción `not->toContain("= current_setting(\\'app.tenant_id\\', true)")` del primero falla sola contra el código actual.

### Implementación

1. **`MigracionPortableEmitter`:**
   - `emitir()` calcula, por cada entidad aislada, la lista de sentencias PostgreSQL extra y se la pasa a `archivo()`. Pasa de `archivo(int, string, string, array, ?string)` a `archivo(int $numero, string $slug, string $tabla, array $columnas, ?string $claveTenant, list<string> $sentenciasPg = [])`.
   - Las sentencias son las del `UNIQUE` propio y las de las FK compuestas, ya como líneas `DB::statement('...');`.
   - Una FK es compuesta cuando la restricción (`$restricciones[$entidad->nombre][$campo]`) apunta a un `destino` con `esAislada`, la entidad propia también está aislada y el campo no es la clave de tenant.
   - Si el destino está aislado, la entidad propia también y la primaria del destino es su clave de tenant, en vez de FK compuesta se emite `ALTER TABLE "{tabla}" ADD CONSTRAINT "{tabla}_{campo}_tenant_check" CHECK ("{campo}" IS NULL OR "{campo}" = "{clave}")`, en la misma posición que tendría la FK compuesta.
   - Nombres con `Guardia::derivado`: `{tabla}_{clave}_{primaria}_unique`, `{tabla}_{campo}_tenant_foreign` y `{tabla}_{campo}_tenant_check`.
   - `ON DELETE` según `alBorrar`: `cascade` da `CASCADE`, `set_null` da `SET NULL ("{campo}")` y cualquier otro valor da `RESTRICT`.
2. **Bloque pgsql del `up()` en `archivo()`.** Queda exactamente así (sangría de 12 espacios dentro del `if`, como hoy):

```php
        if (DB::connection()->getDriverName() === 'pgsql') {
            DB::unprepared(<<<'SQL'
                CREATE OR REPLACE FUNCTION hefesto_tenant_actual() RETURNS text
                LANGUAGE plpgsql STABLE AS $hefesto$
                DECLARE
                    tenant text := NULLIF(current_setting('app.tenant_id', true), '');
                BEGIN
                    IF tenant IS NULL THEN
                        RAISE EXCEPTION 'Sin tenant en la sesion: app.tenant_id no esta fijado' USING ERRCODE = '42501';
                    END IF;
                    RETURN tenant;
                END;
                $hefesto$
                SQL);
            <sentenciasPg, una por línea>
            DB::statement('ALTER TABLE "<tabla>" ENABLE ROW LEVEL SECURITY');
            DB::statement('ALTER TABLE "<tabla>" FORCE ROW LEVEL SECURITY');
            DB::statement('CREATE POLICY "<tabla>_tenant" ON "<tabla>" USING ("<clave>"::text = hefesto_tenant_actual()) WITH CHECK ("<clave>"::text = hefesto_tenant_actual())');
        }
```

   El `down()` no cambia.
3. **`AlcanceDeTenantEmitter`:** en el docblock emitido, cambia la línea `Sin usuario o sin tenant fija '' (cero filas: falla cerrada) y al terminar la petición lo vuelve a '' para que` por `Sin usuario o sin tenant fija '': toda escritura y toda lectura que toque filas de una tabla del módulo lanza error (falla cerrada). Al terminar la petición lo vuelve a '' para que`. No cambies nada más del archivo.
4. **Copias doradas.**
   - Escribe la salida real del emisor en las tres rutas de `tests/Generador/fixtures/emisores/veterinaria/`: las dos migraciones y el middleware.
   - Copia esas tres rutas, byte a byte, a `tests/Generador/fixtures/modulos/veterinaria/`.
   - Actualiza los tres sha256 de `manifest.json` con `sha256sum`.
   - Para la salida real usa la vía soportada: `t=$(mktemp -d); SCAFFOLD_MODULOS_DIR=$t php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --slug veterinaria --module-version "$(jq -r .version tests/Generador/fixtures/modulos/veterinaria/manifest.json)" --reemplazar`. Copia de `$t/veterinaria/` las tres rutas y toma de su `manifest.json` los tres sha256 nuevos; comprueba que `ir_sha256` no cambió. Si el comando no acepta esas opciones, escribe bloqueo.md con la salida y PARA.
   - En `0002_create_vet_atenciones_table.php`, la línea de la FK compuesta es exactamente `DB::statement('ALTER TABLE "vet_atenciones" ADD CONSTRAINT "vet_atenciones_paciente_id_tenant_foreign" FOREIGN KEY ("tenant_id", "paciente_id") REFERENCES "vet_pacientes" ("tenant_id", "id") ON DELETE RESTRICT');`.

### Verde

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-verde2 -- ./vendor/bin/pest tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Feature/MigracionesPortablesTest.php --fail-on-incomplete'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant 2 'diff -r tests/Generador/fixtures/emisores/veterinaria/database tests/Generador/fixtures/modulos/veterinaria/database && cmp tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant 2 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Sin `--fail-on-skipped`: los tests de PostgreSQL y MariaDB de `ModulosPortablesTest` se saltan en local, porque no hay `PORTABILIDAD_*_HOST`.

Commit: `fix(import): la RLS emitida falla cerrado y las FK entre tablas aisladas son compuestas con el tenant`

## Verificación final

- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant final 'red-team-fuzzer .'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant final 'test -z "$(git status --short)"'`

## Rojo remoto de la Tarea 1 (lo corre el arquitecto, entre las tareas 1 y 2)

1. Empuja la rama con solo el commit de la Tarea 1 y abre el PR en borrador hacia develop.
2. Corre `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120` sobre esa cabeza. Tiene que salir distinto de 0.
3. El rojo vale solo si:
   - en `gh run view <run> --log-failed` del job «Pint + Pest» aparecen fallidos exactamente los tests `las migraciones del módulo veterinaria suben y se revierten enteras` (dataset PostgreSQL) y `en PostgreSQL una atención no puede apuntar al paciente de otro tenant`;
   - el resto del job está en verde.
4. Se anexa con `verificar.sh … 1 --rojo` y la salida literal.

## Final remoto (lo corre el arquitecto)

```
export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'
```

Tiene que salir con 0. Los dos tests de PostgreSQL corren en el job `tests` («Pint + Pest»), y la matriz `generador.yml` genera con `--db=postgres`.

## Revisión

Zona sensible: aislamiento de tenant. Construye Sonnet por la opción B y revisa Copilot cuenta 2 (`GH_CONFIG_DIR=~/.config/gh-student2`). Al sellar: `ARQ_CRITICOS=copilot,opus` con la misma cuenta. Coordinado con dev-5e: este carril cubre F08 en la base de datos (MigracionPortableEmitter); F06, N1/F04 y la validación de destino en Eloquent van en `i141-fix-emisores-datos`, después de este en la serie del fixture veterinaria.

## Fuera de alcance

- **Pivotes `belongsToMany`.** `MigracionPortableEmitter::pivotes`, `:208-256`, emite tablas sin clave de tenant y sin RLS: un pivote puede unir filas de dos tenants. Es un hallazgo aparte, para su propio carril.
- **RLS en `presets/modulos/*`** (caja, cotizaciones, comun y requerimientos). Hoy no la tienen; va en el plan V6 `nucleo-comun-rls`.
- **Alinear `app.tenant_id` con `hefesto.tenant_id`** del spec V6.
- **Propagación a las `hefesto-app-*`.** La lista está en `~/Dev/reports/personal/barrido-rls-fk-hefesto-apps-20261206.md`, sección «Corrección». Va en otro carril, porque cada app tiene su propia migración RLS escrita a mano.
- **Borrar `hefesto_tenant_actual()` en el `down`.** Es compartida.
- **MariaDB:** sin RLS ni FK compuesta; el aislamiento en ese motor depende solo de Eloquent (carril `i141-fix-emisores-datos`, de dev-5e).

## Crítica para sellar

Críticos: Opus y Copilot cuenta 2 (`copilot2.sh`, autorizado por dev-8e; salida en el directorio de estado, `critica-copilot2.md`). Se sella con `ARQ_CRITICA_PLAN=0` porque ambas críticas ya corrieron y están incorporadas o respondidas aquí. Opus objetó 9 puntos, todos incorporados:
1. aserción vacía (la política vieja va con comillas escapadas): corregida;
2. la línea del Cambio 1 es `:146`, no `:144`;
3. el job es `tests` («Pint + Pest»), no `nucleo`;
4. clave de tenant como primaria: sin `UNIQUE` ni FK compuesta, con test;
5. tipos distintos de la clave de tenant: `ErrorDeEmision`, con test (el rojo pasa a 4 fallos);
6. el docblock dice «escritura y lectura que toque filas»;
7. dorados por `bin/scaffold import --desde-ir` en un `SCAFFOLD_MODULOS_DIR` temporal;
8. el bloque de la función nunca va en comillas dobles de PHP;
9. MariaDB queda declarada fuera de alcance.

Copilot-2 objetó 6 puntos:
1. `END` sin punto y coma: en PL/pgSQL el `END` final del cuerpo no lo exige (documentación de PostgreSQL, «Structure of PL/pgSQL»), pero se pone `END;` igual, sin costo.
2. Lectura de una tabla vacía sin tenant no lanza (la política se evalúa por fila): es cierto y aceptado. El docblock ya dice «que toque filas». Toda escritura sí lanza, porque `WITH CHECK` se evalúa sobre cada fila nueva. No se agrega un chequeo por punto de entrada.
3. Clave de tenant como primaria deja cruzar: incorporado con un `CHECK` (decisión, implementación y aserción en el test). El rojo sigue en 4 fallos: ese test ya fallaba.
4. Pivotes: siguen fuera de alcance (exigen agregar la clave de tenant al pivote y tocar los modelos `belongsToMany`); se reporta a dev-8e como carril siguiente.
5. Escritura con otro tenant en PostgreSQL: agregada al test nuevo de la Tarea 1 (insertar con tenant B bajo contexto A lanza `row-level security policy`). Hoy ya lanza (sin `WITH CHECK`, PostgreSQL usa el `USING`), así que es candado y el rojo de la Tarea 1 lo sigue dando la FK cruzada. `SET NULL` en PostgreSQL real no se ejecuta: el fixture veterinaria usa `RESTRICT` y cambiarlo altera el módulo publicado; queda verificado por texto.
6. Marcador `<...>` en el comando: reemplazado por `jq -r .version`.

PLAN_LISTO
