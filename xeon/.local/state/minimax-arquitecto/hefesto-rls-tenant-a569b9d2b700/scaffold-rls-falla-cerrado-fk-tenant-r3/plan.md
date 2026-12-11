# scaffold-rls-falla-cerrado-fk-tenant-r3: cerrar la Tarea 2 y aislar por tenant los pivotes belongsToMany

Worktree `~/ai-worktrees/hefesto-rls-tenant`, rama `fix/rls-falla-cerrado-fk-tenant`, repo `Hefesto-spa/hefesto-scaffold`, PR a develop. Es la continuación de `scaffold-rls-falla-cerrado-fk-tenant` (r1). Lee primero el plan sellado de la r1, que está en el mismo directorio `.superpowers/minimax/`: sus Decisiones, Reglas duras y Fuera de alcance siguen valiendo, salvo lo que esta r2 cambia explícitamente.

## Datos de cliente: no

## Diagnóstico (por qué hay r2/r3)

La r3 es la r2 más las tres objeciones de Copilot-2 a la r2 (ver «Crítica para sellar»). La r2 nunca se construyó. Esta r3 la reemplaza; donde el texto dice «r2», léase «r3».

1. **La r1 quedó a medias en la pausa del 6-dic.** El constructor se detuvo por PID con el bloque `phpstan analyse` de la Tarea 2 abierto (`inicio` sin `fin`) en la `verificacion.txt` de la r1. Esa evidencia ya no se puede cerrar. Estado heredado:
   - el commit de la Tarea 1 es `86f6a587`;
   - la implementación de la Tarea 2 está en el árbol de trabajo **sin commit**, en 11 rutas: los dos emisores, `MigracionPortableEmitterTest.php`, `ModulosPortablesTest.php` (MM: en el árbol es igual a `86f6a587`; solo el índice difiere), los 6 dorados y `manifest.json`.
2. **El rojo de la Tarea 2 de la r1 salió con `exit=0`**, que es inválido, pero solo por el regex. Pest dio `4 failed, 1 warning`: los cuatro tests esperados fallaron por el defecto, y «sigue siendo simple» pasó con un *warning*. El warning no es del test. Lo da `tests/TestCase.php:11` al arrancar la app en un worktree sin `.env`: `file_get_contents(.env): Failed to open stream`. El arquitecto lo reprodujo el 6-dic con `--filter "sigue siendo simple" --display-warnings`. El rojo es válido en sustancia y la salida literal está en la `verificacion.txt` de la r1. No se rehace, porque el código ya está escrito. Todos los regex de rojo de esta r2 aceptan `passed` o `warning` en el test que debe pasar.
3. **Ampliación pedida por dev-8e (hallazgo de dev-5e).** `MigracionPortableEmitter::pivotes()` (`:276-325` en el árbol actual) emite las tablas pivote de `belongsToMany` sin clave de tenant, sin RLS y con FK simples (`emitir()`, `:57-59`, las pasa a `archivo(..., null)`). Por eso un pivote puede unir un alumno del tenant A con un curso del tenant B, aunque ambas tablas estén aisladas. dev-5e cubre el modelo (`PivoteDeTenant` en `i141-fix-emisores-datos`, que llena la columna en `creating`). Este plan cubre la defensa en la base.

## Acuerdo con dev-5e (6-dic)

- La columna del pivote se llama como la clave de tenant del módulo (`$esquema->claveTenant`, hoy `tenant_id`) y es NOT NULL. Su tipo es el de la clave de tenant de los extremos aislados.
- Este PR entra primero. Después entra `i141-fix-emisores-datos`, que llena la columna.
- **Ventana de riesgo:** mientras tanto, un `attach()` sobre un pivote aislado fallaría en PostgreSQL. En `0b4644e4` ningún test de `tests/Generador` hace `attach()` o `sync()` sobre pivotes del importador, y la verificación final lo vuelve a comprobar.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es una rama más en `pivotes()` y en `emitir()`, que reusa el mismo cálculo de sentencias PostgreSQL que las entidades. Un patrón no aporta: no hay variantes de comportamiento intercambiables.

## Decisiones (nuevas en r2)

- **Cuándo se aísla un pivote:** si el módulo tiene `claveTenant` y **al menos uno** de los dos extremos está aislado (`Esquema::esAislada`). Si ninguno lo está, el pivote no cambia (academia/`multitenant_sin_rls` sigue igual byte a byte).
- **Columnas del pivote aislado, en este orden:**
  1. la columna de tenant;
  2. las dos FK de hoy, sin cambios;
  3. `$table->primary([...])`, sin cambios;
  4. `$table->index('{clave}');`.

  La línea de la columna de tenant **no** usa `columna()`, porque heredaría `nullable`, `default` o `unique` del campo de origen. Se emite explícita según el tipo de `$campoTenant`, que es el campo de clave de tenant del primer extremo aislado (lado `a` si está aislado; si no, lado `b`):
  - `uuid` → `$table->uuid('{clave}');`
  - `string` → `$table->string('{clave}', {longitud ?? 255});`
  - `int` → `$table->integer('{clave}');`
  - `bigint` → `$table->bigInteger('{clave}');`
  - otro tipo → `ErrorDeEmision("La clave de tenant de {tabla} tiene un tipo no soportado para aislar el pivote {pivote}.")`.

  Nunca lleva `nullable`, `default` ni `unique`.
- **Validaciones (ErrorDeEmision, antes de emitir nada del pivote):**
  - Si los dos extremos están aislados y su campo de clave de tenant tiene tipos distintos: `"La clave de tenant de {tablaA} y {tablaB} tienen tipos distintos."`. Es el mismo texto que para las entidades; `{tablaA}` es el lado `a`.
  - Si un extremo aislado tiene como primaria la clave de tenant: `"El pivote {pivote} une con {tabla}, cuya primaria es la clave de tenant: no soportado."`.
  - Si el campo de clave de tenant del extremo aislado es `nullable`: `"La clave de tenant de {tabla} debe ser obligatoria para aislar el pivote {pivote}."`.
- **Sentencias PostgreSQL del pivote aislado.** Por cada extremo aislado, en orden `a` y luego `b`:

  `ALTER TABLE "{pivote}" ADD CONSTRAINT "{pivote}_{columna}_tenant_foreign" FOREIGN KEY ("{clave}", "{columna}") REFERENCES "{tablaExtremo}" ("{clave}", "{primariaExtremo}") ON DELETE CASCADE`

  Los nombres pasan por `Guardia::derivado`. El pivote no lleva `UNIQUE` propio, porque nadie lo referencia. Hacia un extremo no aislado queda solo la FK simple.
- **RLS del pivote aislado:** `emitir()` llama a `archivo(++$numero, $slug, $pivote, $columnas, $claveTenant, $sentencias)`. Con eso el pivote recibe la función `hefesto_tenant_actual()`, las FK compuestas, `ENABLE`, `FORCE` y la política con `USING` y `WITH CHECK`, igual que una entidad. Los pivotes van después de todas las entidades, así que los `UNIQUE (tenant, primaria)` de destino ya existen.
- **Forma del retorno:** `pivotes()` pasa a devolver `array<string, array{columnas: list<string>, aislado: bool, sentencias: list<string>}>`, o lo que el constructor prefiera, siempre que `emitir()` quede como se describe y PHPStan nivel 8 pase.

## Reglas duras para el constructor

Las de la r1, más estas:
- Constructor: **MiniMax** en la sesión `claude-switch minimax` de César (ver `~/Dev/reports/planes-para-minimax.md`) o, si César lo decide, sonnet con `~/Dev/reports/personal/herramientas/sonnet-construye.sh`.
- Es zona sensible (aislamiento de tenant): la revisión la confirma otra casa (`~/Dev/reports/personal/herramientas/copilot2.sh` o Codex desde el 10-dic). Nunca revisa la misma casa que construyó.
- **Nunca** edites ni borres la `verificacion.txt` de la r1 ni su espejo. Esta r2 escribe en la suya.
- **Nada de `git stash`, `git checkout -- <ruta>`, `git restore` ni `git reset`** sobre las 11 rutas heredadas: son el trabajo de la Tarea 2.
- Si un comando no corre tal como está escrito, escribe `bloqueo.md` con la salida y PARA.

## Paso 0

1. `test "$(git rev-parse HEAD)" = "$(git rev-parse 86f6a587)"`. Si no se cumple, escribe bloqueo.md y PARA.
2. `test "$(git status --porcelain --untracked-files=no | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/emisores/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0001_create_vet_pacientes_table.php tests/Generador/fixtures/modulos/veterinaria/database/migrations/0002_create_vet_atenciones_table.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`. Si no se cumple, escribe bloqueo.md y PARA.
3. `git diff HEAD --quiet -- tests/Generador/ModulosPortablesTest.php` debe salir con 0. En el árbol ese archivo es igual a `86f6a587`; solo el índice tiene un cambio viejo (`QueryException` calificado), que el commit `--only` de la Tarea 2 alinea. Si sale distinto de 0, escribe bloqueo.md y PARA.

## Tarea 2 (cierre): verdes y commit de lo ya implementado

No reescribas código. Corre los verdes de la r1 con el slug r2:

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-r2-verde2 -- ./vendor/bin/pest tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Feature/MigracionesPortablesTest.php --fail-on-incomplete'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 2 'diff -r tests/Generador/fixtures/emisores/veterinaria/database tests/Generador/fixtures/modulos/veterinaria/database && cmp tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Http/Middleware/FijarTenantEnPostgres.php'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 2 'env -u APP_KEY ~/bin/carga-segura rls-r2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Si un verde falla, corrige solo lo mínimo dentro de las 11 rutas, siempre conforme al plan de la r1, y repite el verde. Si la corrección exige cambiar un test de la r1, escribe bloqueo.md y PARA.

Antes del commit: `vendor/bin/pint --format agent generador/Importador/Emisor/MigracionPortableEmitter.php generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php` (no pases Pint por los dorados: son salida byte a byte del emisor).

Commit (solo esas rutas):

`git -c core.fsmonitor=false commit -m "fix(import): la RLS emitida falla cerrado y las FK entre tablas aisladas son compuestas con el tenant" --only -- <las 11 rutas del Paso 0>`

Después del commit:

`bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 2 'vendor/bin/pint --format agent generador/Importador/Emisor/MigracionPortableEmitter.php generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php && git diff --exit-code -- generador tests && test -z "$(git status --porcelain --untracked-files=no)"'`

## Tarea 3: los pivotes entre tablas aisladas llevan tenant, FK compuestas y RLS

**Rutas:** `generador/Importador/Emisor/MigracionPortableEmitter.php`, `tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php`, `tests/Generador/ModulosPortablesTest.php`.

### Tests nuevos del emisor (agrégalos exactos al final de `MigracionPortableEmitterTest.php`)

```php
function emisoresIrPivoteAislado(bool $alumnoAislado, bool $cursoAislado, string $tipoTenantCurso = 'uuid'): array
{
    $ir = emisoresIrBase([
        emisoresEntidad('Alumno', 'alumnos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')],
            [['type' => 'belongsToMany', 'target' => 'Curso', 'foreign_key' => 'alumno_id', 'pivot_table' => 'alumno_curso']]),
        emisoresEntidad('Curso', 'cursos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', $tipoTenantCurso)],
            [['type' => 'belongsToMany', 'target' => 'Alumno', 'foreign_key' => 'curso_id', 'pivot_table' => 'alumno_curso']]),
    ]);
    $ir['module']['multi_tenant_key'] = 'tenant_id';
    $ir['entities'][0]['rls_isolated'] = $alumnoAislado;
    $ir['entities'][1]['rls_isolated'] = $cursoAislado;

    return $ir;
}

function emisoresMigracionDePivote(array $mapa): string
{
    $rutas = array_values(array_filter(array_keys($mapa), fn (string $r) => str_ends_with($r, '_create_alumno_curso_table.php')));
    expect($rutas)->toHaveCount(1);

    return $mapa[$rutas[0]];
}

it('un pivote entre tablas aisladas lleva tenant, FK compuestas hacia los dos extremos y RLS', function () {
    $php = emisoresMigracionDePivote(emisoresMigraciones(emisoresIrPivoteAislado(true, true)));

    expect($php)->toContain("            \$table->uuid('tenant_id');\n")
        ->and(strpos($php, "\$table->uuid('tenant_id');"))->toBeLessThan(strpos($php, "('alumno_id')"))
        ->and($php)->toContain("            \$table->index('tenant_id');\n")
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "alumno_curso" ADD CONSTRAINT "alumno_curso_alumno_id_tenant_foreign" FOREIGN KEY ("tenant_id", "alumno_id") REFERENCES "alumnos" ("tenant_id", "id") ON DELETE CASCADE\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "alumno_curso" ADD CONSTRAINT "alumno_curso_curso_id_tenant_foreign" FOREIGN KEY ("tenant_id", "curso_id") REFERENCES "cursos" ("tenant_id", "id") ON DELETE CASCADE\');')
        ->and($php)->toContain('DB::statement(\'ALTER TABLE "alumno_curso" FORCE ROW LEVEL SECURITY\');')
        ->and($php)->toContain('DB::statement(\'CREATE POLICY "alumno_curso_tenant" ON "alumno_curso" USING ("tenant_id"::text = hefesto_tenant_actual()) WITH CHECK ("tenant_id"::text = hefesto_tenant_actual())\');')
        ->and(strpos($php, '"alumno_curso_curso_id_tenant_foreign"'))->toBeLessThan(strpos($php, 'ENABLE ROW LEVEL SECURITY'))
        ->and(emisoresSintaxisValida(new Generador\Importador\Emisor\ArchivoEmitido('x.php', $php)))->toBeTrue();
});

it('un pivote con un solo extremo aislado lleva tenant y FK compuesta solo hacia ese extremo', function () {
    $php = emisoresMigracionDePivote(emisoresMigraciones(emisoresIrPivoteAislado(false, true)));

    expect($php)->toContain("            \$table->uuid('tenant_id');\n")
        ->and($php)->toContain('"alumno_curso_curso_id_tenant_foreign"')
        ->and($php)->not->toContain('"alumno_curso_alumno_id_tenant_foreign"')
        ->and($php)->toContain('CREATE POLICY "alumno_curso_tenant"');
});

it('un pivote entre tablas no aisladas sigue sin tenant ni RLS', function () {
    $php = emisoresMigracionDePivote(emisoresMigraciones(emisoresIrPivoteAislado(false, false)));

    expect($php)->not->toContain("'tenant_id'")
        ->and($php)->not->toContain('ROW LEVEL SECURITY')
        ->and($php)->not->toContain('_tenant_foreign');
});

it('rechaza un pivote aislado si la clave de tenant del extremo admite nulos', function () {
    $ir = emisoresIrPivoteAislado(true, true);
    $ir['entities'][0]['fields'][1]['nullable'] = true;
    $ir['entities'][1]['fields'][1]['nullable'] = true;

    expect(fn () => emisoresMigraciones($ir))
        ->toThrow(Generador\Importador\Emisor\ErrorDeEmision::class, 'debe ser obligatoria para aislar el pivote alumno_curso.');
});

it('rechaza un pivote que une con una tabla cuya primaria es la clave de tenant', function () {
    $ir = emisoresIrPivoteAislado(true, true);
    $ir['entities'][1]['fields'] = [emisoresCampo('tenant_id', 'uuid', ['primary' => true])];

    expect(fn () => emisoresMigraciones($ir))
        ->toThrow(Generador\Importador\Emisor\ErrorDeEmision::class, 'El pivote alumno_curso une con cursos, cuya primaria es la clave de tenant: no soportado.');
});

it('rechaza un pivote aislado si la clave de tenant de los extremos tiene tipos distintos', function () {
    expect(fn () => emisoresMigraciones(emisoresIrPivoteAislado(true, true, 'string')))
        ->toThrow(Generador\Importador\Emisor\ErrorDeEmision::class, 'tienen tipos distintos.');
});
```

Si `ValidadorIr` rechaza alguno de estos IR, **no cambies los tests**: escribe bloqueo.md con el error y PARA. En el cuarto test no hay FK `belongsTo` entre `alumnos` y `cursos`, así que `sentenciasPostgres` no compara tipos: el `ErrorDeEmision` tiene que lanzarlo `pivotes()`.

### Test nuevo de PostgreSQL (agrégalo exacto al final de `tests/Generador/ModulosPortablesTest.php`)

Agrega junto a los `use` de arriba la línea `require_once __DIR__.'/Importador/Emisores/ApoyoEmisores.php';` (después de los `use`). Si ese archivo ya se carga y choca (función redeclarada), escribe bloqueo.md.

```php
it('en PostgreSQL un pivote no une filas de dos tenants', function () {
    $conexion = conexionDeModuloPortable('PostgreSQL');
    if ($conexion === null) {
        expect(true)->toBeTrue();
        test()->markTestSkipped('Sin host para PostgreSQL (PORTABILIDAD_PGSQL_HOST): no se comprobó el pivote aislado.');
    }
    if (! in_array('pgsql', PDO::getAvailableDrivers(), true) && seOmitePorHerramientaAusente('pdo_pgsql')) {
        test()->markTestSkipped('Este PHP no tiene pdo_pgsql.');
    }

    $ir = emisoresIrBase([
        emisoresEntidad('Alumno', 'pv_alumnos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')],
            [['type' => 'belongsToMany', 'target' => 'Curso', 'foreign_key' => 'alumno_id', 'pivot_table' => 'pv_alumno_curso']]),
        emisoresEntidad('Curso', 'pv_cursos', [emisoresCampo('id', 'uuid', ['primary' => true]), emisoresCampo('tenant_id', 'uuid')],
            [['type' => 'belongsToMany', 'target' => 'Alumno', 'foreign_key' => 'curso_id', 'pivot_table' => 'pv_alumno_curso']]),
    ]);
    $ir['module']['multi_tenant_key'] = 'tenant_id';
    $ir['entities'][0]['rls_isolated'] = true;
    $ir['entities'][1]['rls_isolated'] = true;

    $copia = sys_get_temp_dir().'/modulo-portable-pivote-'.bin2hex(random_bytes(4));
    (new Filesystem)->mkdir($copia);
    foreach ((new Generador\Importador\Emisor\MigracionPortableEmitter)->emitir(emisoresIrDe($ir)) as $archivo) {
        file_put_contents($copia.'/'.basename($archivo->ruta), $archivo->contenido);
    }
    $opciones = ['--database' => $conexion, '--path' => $copia, '--realpath' => true, '--force' => true];
    [$a, $b] = [(string) Str::uuid(), (string) Str::uuid()];

    try {
        expect(Artisan::call('migrate', $opciones))->toBe(0, Artisan::output());
        $db = DB::connection($conexion);
        $rol = $db->selectOne('select rolsuper, rolbypassrls from pg_roles where rolname = current_user');
        if ($rol->rolsuper || $rol->rolbypassrls) {
            $db->unprepared("DO \$\$ BEGIN IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'modulo_rls_prueba') THEN CREATE ROLE modulo_rls_prueba NOLOGIN NOSUPERUSER NOBYPASSRLS; END IF; END \$\$;");
            $db->unprepared('GRANT USAGE ON SCHEMA public TO modulo_rls_prueba; GRANT SELECT, INSERT ON pv_alumnos, pv_cursos, pv_alumno_curso TO modulo_rls_prueba; SET ROLE modulo_rls_prueba;');
        }

        $alumnos = $cursos = [];
        foreach ([$a, $b] as $tenant) {
            $db->select("select set_config('app.tenant_id', ?, false)", [$tenant]);
            $alumnos[$tenant] = (string) Str::uuid();
            $cursos[$tenant] = (string) Str::uuid();
            $db->table('pv_alumnos')->insert(['id' => $alumnos[$tenant], 'tenant_id' => $tenant, 'created_at' => now(), 'updated_at' => now()]);
            $db->table('pv_cursos')->insert(['id' => $cursos[$tenant], 'tenant_id' => $tenant, 'created_at' => now(), 'updated_at' => now()]);
        }

        $db->select("select set_config('app.tenant_id', ?, false)", [$a]);
        $db->table('pv_alumno_curso')->insert(['tenant_id' => $a, 'alumno_id' => $alumnos[$a], 'curso_id' => $cursos[$a]]);
        expect($db->table('pv_alumno_curso')->count())->toBe(1);

        expect(fn () => $db->table('pv_alumno_curso')->insert(['tenant_id' => $a, 'alumno_id' => $alumnos[$a], 'curso_id' => $cursos[$b]]))
            ->toThrow(Illuminate\Database\QueryException::class, 'pv_alumno_curso_curso_id_tenant_foreign');
        expect(fn () => $db->table('pv_alumno_curso')->insert(['tenant_id' => $b, 'alumno_id' => $alumnos[$b], 'curso_id' => $cursos[$b]]))
            ->toThrow(Illuminate\Database\QueryException::class, 'row-level security policy');

        $db->select("select set_config('app.tenant_id', '', false)");
        expect(fn () => $db->table('pv_alumno_curso')->insert(['tenant_id' => $a, 'alumno_id' => $alumnos[$a], 'curso_id' => $cursos[$a]]))
            ->toThrow(Illuminate\Database\QueryException::class, 'Sin tenant en la sesion');
    } finally {
        DB::purge($conexion);
        Artisan::call('migrate:reset', $opciones);
        DB::purge($conexion);
        (new Filesystem)->remove($copia);
    }
});
```

Este test se salta en local, porque no hay `PORTABILIDAD_PGSQL_HOST`. Corre en la CI, en el job `tests` («Pint + Pest»). No puede pasar en falso: exige el nombre exacto de la FK compuesta del pivote y el error de RLS.

### Rojo (solo los del emisor; el código de pivotes sin tocar)

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 3 --rojo 'test -z "$(git diff --name-only -- generador)" || { echo "generador/ tiene cambios sin commit: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-r2-rojo3 -- ./vendor/bin/pest tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php --filter "pivote" --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +5 failed, 1 (passed|warning)" "$o.l" && grep -qF "alumno_curso" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|MissingAppKey|Fatal error|ValidadorIr|no es válido)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
```

Fallan cinco: el de los dos extremos, el de un extremo y los tres de rechazo (nulos, primaria de tenant y tipos distintos), que hoy no lanzan. «Sigue sin tenant ni RLS» ya pasa hoy y queda como candado. Puede salir como `warning` por el `.env` ausente del worktree (ver «Diagnóstico», punto 2). El filtro `pivote` no selecciona otros tests del archivo: compruébalo con `grep -c "pivote" tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php` antes del rojo. Si un test previo también contiene «pivote» en el nombre, escribe bloqueo.md.

### Implementación

Lo descrito en «Decisiones (nuevas en r2)», en `MigracionPortableEmitter.php`. Reusa `Guardia::derivado`, `Guardia::identificador` y `columna()`. No dupliques la función PL/pgSQL: el pivote la recibe por `archivo()`. No cambies nada fuera de `pivotes()`, `emitir()` y los helpers privados nuevos que necesites.

### Verde

```bash
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 3 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura rls-r2-verde3 -- ./vendor/bin/pest tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Feature/MigracionesPortablesTest.php tests/Generador/ModulosPortablesTest.php --fail-on-incomplete'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 3 'git diff --quiet -- tests/Generador/fixtures'
bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 3 'env -u APP_KEY ~/bin/carga-segura rls-r2-stan3 -- ./vendor/bin/phpstan analyse --memory-limit=2G'
```

El segundo verde exige que ningún dorado cambie: ni veterinaria (sin `belongsToMany`) ni academia (sin entidades aisladas).

Antes del commit: `vendor/bin/pint --format agent generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php`.

Commit: `git -c core.fsmonitor=false commit -m "fix(import): los pivotes belongsToMany entre tablas aisladas llevan tenant, FK compuestas y RLS" --only -- generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php`

Después del commit: `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 3 'vendor/bin/pint --format agent generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/ModulosPortablesTest.php && git diff --exit-code -- generador tests'`

## Verificación final

- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final 'test "$(git rev-list --count 0b4644e4..HEAD)" = 3 && test "$(git rev-parse HEAD~3)" = "$(git rev-parse 0b4644e4)"'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final '! git log --format=%B 0b4644e4..HEAD | grep -iE "co-authored-by|generated with"'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final '! git grep -nE "->(attach|sync|syncWithoutDetaching|toggle)\(" -- tests/Generador generador/Importador'` (ventana de riesgo del acuerdo con dev-5e: ningún test del generador hace attach sobre pivotes).
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final 'test -z "$(git status --porcelain | grep -v "^?? .superpowers/")"'`

## Lo que hace el arquitecto o César después (no el constructor)

1. **Rojo remoto de la Tarea 1.** Push de `86f6a587` sola a una rama temporal o al PR en borrador. `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120` tiene que salir distinto de 0, con exactamente los dos tests de PostgreSQL de la Tarea 1 fallando en el job «Pint + Pest». Se anexa con `verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 1 --rojo`.
2. **Push de la rama completa y PR a develop.** El final remoto es `bash $S/verificar.sh scaffold-rls-falla-cerrado-fk-tenant-r3 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'` en 0. Con el ruleset de la org 28886390, «CI listo» tiene que estar en verde y la rama al día con develop (develop entra por merge, sin rebase).
3. **Revisión de otra casa** (copilot2.sh o Codex), en `revision-N.md`. Después dev-8e fusiona.
4. **Al fusionar:** avisar a dev-5e para que vuelva a sellar `i141-fix-emisores-datos` (PivoteDeTenant llena la columna).

## Fuera de alcance

- Lo de la r1 (presets/modulos, `hefesto.tenant_id`, propagación a las apps, borrar la función en el `down`, MariaDB).
- Pivotes que unen con una tabla cuya primaria es la clave de tenant: el emisor los rechaza con `ErrorDeEmision`, sin soportarlos.
- Llenar la columna de tenant del pivote desde Eloquent: lo hace `i141-fix-emisores-datos` (dev-5e).
- Columnas extra del pivote (`withPivot`, timestamps del pivote): hoy el emisor no las emite.

## Crítica para sellar

Copilot-2 (copilot2.sh, cuenta cbuguenom3lla) objetó 3 puntos a la r2, todos incorporados en esta r3:
1. Faltaban tests de las validaciones de nulos y de primaria de tenant: se agregaron los dos, y el rojo pasa a 5 fallos.
2. `columna()` heredaba `nullable`, `default` o `unique`: ahora la columna se emite explícita por tipo.
3. Faltaba la escritura en el pivote sin contexto: el test de PostgreSQL ahora exige `Sin tenant en la sesion`.

Se sella con `ARQ_CRITICA_PLAN=0` porque es pausa (orden de dev-8e: «solo planes y críticas») y los críticos de otra casa (Copilot-2) corren a mano con `copilot2.sh`. La salida va a `critica-copilot2.md`, en el directorio de estado del slug. Si objeta, se incorpora en una r3 antes de construir.

PLAN_LISTO
