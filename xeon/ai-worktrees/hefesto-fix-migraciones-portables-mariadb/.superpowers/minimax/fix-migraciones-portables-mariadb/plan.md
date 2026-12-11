# Plan: `MigracionesPortablesTest` en MariaDB (`tablasDe()` cuenta bases vecinas) y caso MariaDB en el CI

Repo: `hefesto-scaffold` (Hefesto, cuenta personal). Carril `fix-migraciones-portables-mariadb`, parte de
`origin/develop` (`83a43b8`). Rama sugerida: `fix/migraciones-portables-mariadb`, en un worktree propio (no el
checkout principal `~/Dev/personal/hefesto-scaffold`). Todos los comandos se corren desde la raíz de ese worktree.

Requisitos del worktree antes de empezar:
- `vendor/` instalado. `composer.lock` de `origin/develop` es idéntico al de `/home/cesar/ai-worktrees/hefesto-import`
  (sha256 `4345de5d50cd…`): si `sha256sum composer.lock` coincide, sirve
  `cp -a --reflink=auto /home/cesar/ai-worktrees/hefesto-import/vendor vendor`. Si no coincide, detenerse y reportar.
- Imagen `hefesto-scaffold-app:release-20261122` (PHP 8.5.13 con `pdo_mysql`, `pdo_pgsql`, `dom`). El PHP del host
  **no sirve**: `php` es 8.4 y `php8.5` no trae `dom` (Pest muere con `Class "DOMDocument" not found`).
- No hace falta `.env`: los comandos pasan `APP_KEY` y la base por variables. Sin `.env`, Pest marca cada test con
  `!` (aviso de `file_get_contents(.env)`); es ruido, la salida sigue siendo 0.

## Diagnóstico

Reproducido el 27-nov con un `mariadb:11` desechable (11.8.9) y el código de `origin/develop` tal cual.

**Causa real: `tablasDe()` cuenta mal en MariaDB. Ninguna migración está mal.**

- `tests/Feature/MigracionesPortablesTest.php:69-75`: `tablasDe()` llama `getTableListing()` **sin esquema** y después
  le quita el prefijo de esquema a cada nombre.
- `vendor/laravel/framework/src/Illuminate/Database/Schema/Grammars/MySqlGrammar.php:95-105` y `:128-135` (Laravel
  13.42.0): sin esquema, la consulta es
  `… from information_schema.tables where table_schema not in ('information_schema','mysql','ndbinfo','performance_schema','sys')`.
  Para MariaDB «esquema» es la base: devuelve las tablas de **todas las bases que el usuario ve**.
- Entonces `tests/Feature/MigracionesPortablesTest.php:99-100` cruza las tablas del proyecto con ese listado y
  encuentra el `users`, `sessions`, `cache`… de **otra base** (la de la suite, `sistema_test`). El mensaje «migrate:reset
  dejó tablas del proyecto» es falso: son tablas de la vecina.
- El mismo defecto debilita el candado en el otro sentido: `:89` (`toContain('users')` tras `migrate:fresh`) pasa
  aunque `migrate:fresh` no haya creado nada, si la vecina tiene `users`.

Evidencia (contenedor con `sistema_test` migrada y `sistema_portabilidad_test` vacía, usuario `sistema` con permiso
sobre las dos, que es lo que da `docker/mariadb-init/01-bd-de-pruebas.sql:26-30` y lo que daría el CI):

| Escenario | Resultado en `origin/develop` |
|---|---|
| A. `sistema_test` vacía | pasa (8 aserciones) |
| B. `sistema_test` migrada (33 tablas) | `1 failed`, `MigracionesPortablesTest.php:100`, lista `users … headless_rebuild_outbox` |

En el escenario B, tras el `migrate:reset`, `sistema_portabilidad_test` tenía exactamente 12 tablas: `migrations` y
las 11 `privacidad_*` del paquete (`hefesto/laravel-shared`, cargadas con `loadMigrationsFrom`, fuera de
`database/migrations`, que el test deja a propósito: comentario `:25-28`). Ninguna tabla de `database/migrations`
quedó. Las hipótesis descartadas:

- **`down()` que no borra lo que crea:** no. Las 12 migraciones de `database/migrations` revierten (los `Schema::create`
  y sus `dropIfExists`/`drop` calzan uno a uno; `2026_06_01_164859_create_permission_tables.php:125-129` y
  `2026_06_02_124830_create_activity_log_table.php:27` incluidas).
- **Tablas de paquetes fuera de `--path`:** quedan, pero el test no las cuenta (solo cruza los `Schema::create('…')`
  de `database/migrations`).
- **Mayúsculas, vistas:** no. `compileTables` filtra `table_type in ('BASE TABLE','SYSTEM VERSIONED')`.

**Por qué el CI no lo ve.** `.github/workflows/ci.yml:68-77` solo declara `PORTABILIDAD_PGSQL_*`: el caso MariaDB se
salta. Y no basta con declarar `PORTABILIDAD_MARIADB_HOST`: el servicio `mariadb` (`ci.yml:35-46`) solo crea
`sistema_test`, y el usuario `sistema` no puede crear `sistema_portabilidad_test` (`GRANT ALL ON sistema_test.*`
únicamente; comprobado con `SHOW GRANTS`). Apuntar la portabilidad a `sistema_test` vaciaría la base de la suite a
mitad de la corrida. Hace falta un paso que cree la base con root. En cuanto exista, el CI cae en el escenario B (el
paso «Migraciones», `ci.yml:144-145`, migra `sistema_test` antes de Pest): sin el arreglo de `tablasDe()` quedaría rojo.

**Lo que arrastra tocar `ci.yml`.** `ci.yml` viaja al proyecto generado y `tools/aplicar-motor-db.php:265-273` lo
reescribe con anclas exactas para `--db=postgres`; la de `:272` cambia las tres líneas `PORTABILIDAD_PGSQL_*` por
`PORTABILIDAD_MARIADB_*`. Si `ci.yml` pasa a declarar los dos motores, esa ancla dejaría las claves
`PORTABILIDAD_MARIADB_*` duplicadas. Se ajusta la herramienta para que el proyecto con PostgreSQL quede **igual que
hoy** (suite en PostgreSQL, portabilidad solo en MariaDB, cuyo servicio ya nace con `MARIADB_DATABASE:
sistema_portabilidad_test`), y se quita ahí el paso nuevo. Lo vigila `tests/Generador/MotorPostgresTest.php:104-121`.

Candados que leen `ci.yml` y siguen verdes con el cambio (corridos sobre una copia con el cambio aplicado):
`tests/Generador/CiDelNucleoTest.php`, `tests/Generador/MotorPostgresTest.php`,
`tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php`, `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php`,
`tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php`, `tests/Feature/PuertaDeAccesibilidadCiTest.php`,
`tests/Feature/Arranque/RedDeSeguridadTest.php` y `tools/security/check-workflow-policy.sh`.

Observación, sin tocar (va en Fuera de alcance): el cruce de `:96-98` solo reconoce `Schema::create('literal'`; las
tablas de `create_permission_tables` (`$tableNames[...]`) y `activity_log` (`config(...)`) no entran al candado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es corregir una función auxiliar de un test (pedir el listado por
  el esquema de la conexión), agregar un paso y tres variables a un workflow y ajustar un ancla de una herramienta.
  No hay variantes ni jerarquía que ordenar.

## Tarea 1: `tablasDe()` mira solo la base de la conexión

Archivo único: `tests/Feature/MigracionesPortablesTest.php`.

### Paso 1: base desechable (se deja arriba hasta la Tarea 3)

```bash
ss -ltn | grep -E ':53316 ' || echo puerto-libre
docker rm -f fix-maria-portables 2>/dev/null || true
docker run -d --rm --name fix-maria-portables -e MARIADB_ROOT_PASSWORD=raiz_desechable -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass -e MARIADB_DATABASE=sistema_test -p 127.0.0.1:53316:3306 mariadb:11
for i in $(seq 1 90); do docker exec fix-maria-portables healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && break; sleep 1; done
docker exec fix-maria-portables mariadb -uroot -praiz_desechable -e "CREATE DATABASE IF NOT EXISTS sistema_portabilidad_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci; GRANT ALL PRIVILEGES ON sistema_portabilidad_test.* TO sistema@'%';"
docker run --rm --network host --user "$(id -u):$(id -g)" -e HOME=/tmp -e APP_ENV=local -e APP_KEY="base64:$(openssl rand -base64 32)" -e CACHE_STORE=array -e DB_CONNECTION=mariadb -e DB_HOST=127.0.0.1 -e DB_PORT=53316 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 artisan migrate --force
docker exec fix-maria-portables mariadb -uroot -praiz_desechable -N -e "select table_schema, count(*) from information_schema.tables where table_schema like 'sistema%' group by 1"
```

- El primer comando tiene que imprimir `puerto-libre`. Si imprime una línea de `ss`, detenerse y reportar: no elegir
  otro puerto por cuenta propia.
- El `artisan migrate` deja la base de la suite como la deja el paso «Migraciones» del CI: es la vecina con tablas.
  Sin `APP_ENV=local` aborta («La contraseña de la base de datos sigue siendo la del ejemplo»): sin `.env` el entorno
  es `production`.
- El último comando tiene que mostrar `sistema_test	33` (la de portabilidad aún no aparece: está vacía).

### Paso 2: test rojo

Agregar este test **antes** de `it('ninguna migración del proyecto usa SQL crudo…`:

```php
it('tablasDe cuenta sólo la base de la conexión, no las otras que el usuario también ve', function (string $nombre) {
    $conexion = conexionDePortabilidad($nombre);
    if ($conexion === null) {
        expect(true)->toBeTrue();
        test()->markTestSkipped("Sin host para {$nombre} (PORTABILIDAD_*_HOST): no se comprobó este motor.");
    }

    try {
        // En MariaDB «esquema» es la base; en PostgreSQL, los del search_path.
        $esquema = DB::connection($conexion)->getSchemaBuilder();
        $propios = $esquema->getCurrentSchemaListing() ?? [];
        $visibles = collect($esquema->getTables());
        $ajenas = $visibles->reject(fn (array $t): bool => in_array($t['schema'], $propios, true));
        if ($ajenas->isEmpty()) {
            expect(true)->toBeTrue();
            test()->markTestSkipped("El usuario de {$nombre} no ve tablas de otra base: no hay con qué confundirse en este entorno.");
        }

        expect(Artisan::call('migrate:fresh', ['--database' => $conexion, '--force' => true]))
            ->toBe(0, Artisan::output());

        $deLaBase = collect($esquema->getTables())
            ->filter(fn (array $t): bool => in_array($t['schema'], $propios, true))
            ->pluck('name')->sort()->values()->all();
        $listadas = collect(tablasDe($conexion))->sort()->values()->all();

        expect($deLaBase)->toContain('users')
            ->and($listadas)->toBe($deLaBase, 'tablasDe() contó tablas de otra base: '.implode(', ', $ajenas->pluck('schema')->unique()->all()));
    } finally {
        DB::purge($conexion);
    }
})->with('motores_de_portabilidad');
```

Comando de verificación (idéntico en rojo y en verde; solo cambia `--rojo`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb 1 --rojo 'out=$(docker run --rm --network host --user "$(id -u):$(id -g)" -e HOME=/tmp -e APP_KEY="base64:$(openssl rand -base64 32)" -e DB_CONNECTION=mariadb -e DB_HOST=127.0.0.1 -e DB_PORT=53316 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e PORTABILIDAD_MARIADB_HOST=127.0.0.1 -e PORTABILIDAD_MARIADB_PORT=53316 -e PORTABILIDAD_MARIADB_PASSWORD=sistema_pass -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/MigracionesPortablesTest.php 2>&1); rc=$?; echo "$out"; n=$(echo "$out" | grep -Eo "\([0-9]+ assertions\)" | grep -Eo "[0-9]+" | tail -1); echo "rc=$rc aserciones=${n:-0}"; [ "$rc" -eq 0 ] && [ "${n:-0}" -ge 12 ]'
```

Rojo esperado (visto): `Tests: 2 failed, 3 warnings (12 assertions)`; el test nuevo dice
`tablasDe() contó tablas de otra base: sistema_test` y el viejo `migrate:reset dejó tablas del proyecto: users, …`.

### Paso 3: arreglo

Reemplazar la función `tablasDe()` completa (con su docblock de una línea) por:

```php
/**
 * @return list<string> tablas de la base de ESTA conexión, sin esquema
 *
 * Se pregunta por los esquemas de la conexión y no por «todos»: sin ese
 * filtro, MariaDB devuelve las tablas de todas las bases que el usuario ve
 * (para MariaDB «esquema» es la base), y un `users` de la base de la suite se
 * leía como un `users` que migrate:reset no había borrado acá.
 */
function tablasDe(string $conexion): array
{
    $esquema = DB::connection($conexion)->getSchemaBuilder();
    $propios = $esquema->getCurrentSchemaListing();
    if ($propios === null || $propios === []) {
        throw new RuntimeException("La conexión {$conexion} no dice cuál es su esquema: no se puede listar sólo sus tablas.");
    }

    return array_values($esquema->getTableListing($propios, false));
}
```

Firmas reales (Laravel 13.42.0, `vendor/laravel/framework/src/Illuminate/Database/Schema/`):
`Builder::getTableListing($schema = null, $schemaQualified = true)` (`Builder.php:229`),
`MySqlBuilder::getCurrentSchemaListing()` devuelve `[base]` (`MySqlBuilder.php:54-57`),
`PostgresBuilder::getCurrentSchemaListing()` devuelve los esquemas del `search_path` (`PostgresBuilder.php:89-98`).
El driver `mariadb` usa `MySqlBuilder`/`MySqlGrammar`.

### Paso 4: verde

El mismo comando del Paso 2 sin `--rojo`. Esperado (visto): `Tests: 5 warnings (12 assertions)`, `rc=0 aserciones=12`.
Con MariaDB omitida saldrían 5 aserciones: por eso el umbral de 12.

Formato: `docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 vendor/bin/pint --test tests/Feature/MigracionesPortablesTest.php`
(registrarlo con `verificar.sh … 1`). Esperado: `PASS … 1 file`.

Criterios de aceptación:
- El test nuevo y el original pasan con la vecina `sistema_test` migrada; ninguna aserción del test original se quita
  ni se relaja.
- `tablasDe()` falla en vez de listar todo si la conexión no declara esquema.
- No se toca ninguna migración.

Commit: `git commit --only -- tests/Feature/MigracionesPortablesTest.php`.

## Tarea 2: el caso MariaDB en el CI

Archivos: `.github/workflows/ci.yml`, `tools/aplicar-motor-db.php`, `tests/Generador/MotorPostgresTest.php`,
`tests/Feature/MigracionesPortablesTest.php` (solo el docblock de cabecera).

### Paso 1: candados rojos en `tests/Generador/MotorPostgresTest.php`

(a) En `it('con postgres la suite del CI corre sobre PostgreSQL y la portabilidad sobre MariaDB'`, agregar al final
del cuerpo, después de la cadena `expect(…)` existente:

```php
    // MariaDB nace ahí con su base de portabilidad (MARIADB_DATABASE): el
    // paso que la crea en el árbol base se va, y las variables no se duplican.
    $pasos = array_column($suite['steps'], 'name');
    $texto = (string) file_get_contents($dir.'/.github/workflows/ci.yml');
    expect($pasos)->not->toContain('Crear la base de portabilidad en MariaDB')
        ->and($pasos)->toContain('Migraciones')
        ->and($texto)->not->toContain('BASE-DE-PORTABILIDAD')
        ->and(substr_count($texto, 'PORTABILIDAD_MARIADB_HOST'))->toBe(1);
```

(b) Agregar justo después de ese test:

```php
it('en el árbol base el CI prueba la portabilidad en los dos motores, y en MariaDB sobre una base que no es la de la suite', function () {
    $suite = Yaml::parseFile(base_path('.github/workflows/ci.yml'))['jobs']['tests'];
    $env = $suite['env'];

    expect($env['DB_CONNECTION'])->toBe('mariadb')
        ->and($env)->toHaveKey('PORTABILIDAD_PGSQL_HOST')
        ->and($env)->toHaveKey('PORTABILIDAD_MARIADB_HOST')
        ->and($env['PORTABILIDAD_MARIADB_PORT'])->toBe($env['DB_PORT'])
        ->and($env['PORTABILIDAD_MARIADB_PASSWORD'])->toBe($suite['services']['mariadb']['env']['MARIADB_PASSWORD'])
        // Sin PORTABILIDAD_MARIADB_DATABASE el test usa sistema_portabilidad_test:
        // apuntarlo a la base de la suite la vaciaría con migrate:fresh.
        ->and($env)->not->toHaveKey('PORTABILIDAD_MARIADB_DATABASE')
        ->and($env['DB_DATABASE'])->not->toBe('sistema_portabilidad_test');

    // Con su índice: hay pasos sin nombre (el checkout) y array_column los salta.
    $nombres = array_map(fn (array $paso): string => (string) ($paso['name'] ?? ''), $suite['steps']);
    $crear = array_search('Crear la base de portabilidad en MariaDB', $nombres, true);
    $pest = array_search('Pest', $nombres, true);
    expect($crear)->not->toBeFalse('falta el paso que crea la base de portabilidad en MariaDB')
        ->and($pest)->not->toBeFalse()
        ->and($crear)->toBeLessThan($pest);

    $orden = (string) $suite['steps'][$crear]['run'];
    expect($orden)->toContain('CREATE DATABASE IF NOT EXISTS `sistema_portabilidad_test`')
        ->and($orden)->toContain('GRANT ALL PRIVILEGES ON `sistema_portabilidad_test`.* TO `'.$env['DB_USERNAME'].'`@`%`')
        ->and($orden)->toContain('"'.$suite['services']['mariadb']['env']['MARIADB_ROOT_PASSWORD'].'"');
});
```

Comando de verificación de la tarea (rojo ahora, verde en el Paso 4):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb 2 --rojo 'docker run --rm --network host --user "$(id -u):$(id -g)" -e HOME=/tmp -e APP_KEY="base64:$(openssl rand -base64 32)" -e DB_CONNECTION=mariadb -e DB_HOST=127.0.0.1 -e DB_PORT=53316 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=1G vendor/bin/pest --colors=never tests/Generador/MotorPostgresTest.php tests/Generador/CiDelNucleoTest.php tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/Arranque/RedDeSeguridadTest.php && bash tools/security/check-workflow-policy.sh "$PWD"'
```

Rojo esperado: fallan los dos tests tocados de `MotorPostgresTest` (el paso no existe; `PORTABILIDAD_MARIADB_HOST`
no está en el árbol base).

### Paso 2: `.github/workflows/ci.yml` (job `tests`)

(a) Reemplazar el comentario de `:30-33` por:

```yaml
    # Los dos motores: el del proyecto corre la suite, y MigracionesPortablesTest
    # corre y revierte todas las migraciones en los dos (PORTABILIDAD_*), cada
    # uno en su base sistema_portabilidad_test. En el motor del proyecto esa
    # base la crea el paso «Crear la base de portabilidad en MariaDB»: el
    # servicio solo crea la de la suite. tools/aplicar-motor-db.php intercambia
    # los motores en un proyecto generado con --db=postgres.
```

(b) En `env:` del job, inmediatamente después de `PORTABILIDAD_PGSQL_PASSWORD: sistema_pass` (sin línea en blanco
entre medio: la herramienta ancla las seis líneas juntas):

```yaml
      PORTABILIDAD_MARIADB_HOST: 127.0.0.1
      PORTABILIDAD_MARIADB_PORT: 3306
      PORTABILIDAD_MARIADB_PASSWORD: sistema_pass
```

(c) Inmediatamente antes de `      - name: Migraciones` (queda la línea en blanco de antes del bloque; **ninguna**
entre el marcador FIN y `- name: Migraciones`, para que al quitar el bloque no queden dos en blanco):

```yaml
      # BASE-DE-PORTABILIDAD-INICIO
      # MigracionesPortablesTest también corre en el motor del proyecto, en una
      # base aparte: migrate:fresh sobre la de la suite la vaciaría a mitad de
      # la corrida, y el usuario de la app no puede crear bases. Con
      # --db=postgres, tools/aplicar-motor-db.php quita este bloque.
      - name: Crear la base de portabilidad en MariaDB
        run: |
          php -r '
          $pdo = new PDO("mysql:host=127.0.0.1;port=3306", "root", "root_pass", [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
          $pdo->exec("CREATE DATABASE IF NOT EXISTS `sistema_portabilidad_test` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci");
          $pdo->exec("GRANT ALL PRIVILEGES ON `sistema_portabilidad_test`.* TO `sistema`@`%`");
          '
      # BASE-DE-PORTABILIDAD-FIN
```

Por qué `php -r` con PDO y no el cliente `mariadb`: el paso «Setup PHP» ya garantiza `pdo_mysql` en GitHub y en la VM
del Xeon; el cliente de MariaDB no está garantizado en el runner. El DSN es `mysql:` (el driver `mariadb` de Laravel
es `mysql` para PDO). `root_pass` es la contraseña desechable que ya declara el servicio en `ci.yml:41`, no un
secreto nuevo. El job e2e no se toca.

### Paso 3: `tools/aplicar-motor-db.php`

(a) En el primer `reemplazarAnclado('ci.yml', …)` (`:269-273`), sustituir la entrada de `:272` por esta (precedida
del comentario):

```php
        // El árbol base declara los dos motores; acá queda sólo MariaDB, que
        // pasa a ser «el otro» y nace con su base de portabilidad ya creada
        // (MARIADB_DATABASE): el paso que la crea en el árbol base sobra.
        "      PORTABILIDAD_PGSQL_HOST: 127.0.0.1\n      PORTABILIDAD_PGSQL_PORT: 5432\n      PORTABILIDAD_PGSQL_PASSWORD: sistema_pass\n      PORTABILIDAD_MARIADB_HOST: 127.0.0.1\n      PORTABILIDAD_MARIADB_PORT: 3306\n      PORTABILIDAD_MARIADB_PASSWORD: sistema_pass" => "      PORTABILIDAD_MARIADB_HOST: 127.0.0.1\n      PORTABILIDAD_MARIADB_PORT: 3306\n      PORTABILIDAD_MARIADB_PASSWORD: sistema_pass",
```

(b) Justo después del `]);` que cierra esa llamada:

```php
    $ci = reemplazarBloque('ci.yml', $ci, '# BASE-DE-PORTABILIDAD-INICIO', '# BASE-DE-PORTABILIDAD-FIN', '');
```

`reemplazarBloque(string $archivo, string $contenido, string $desde, string $hasta, string $nuevo): string` ya existe
(`:68-80`): quita de la línea de `$desde` a la de `$hasta`, incluidas, y muere si falta un marcador.

### Paso 4: docblock de `tests/Feature/MigracionesPortablesTest.php`

En la cabecera, cambiar la frase «En el CI está declarado el motor que NO es el del proyecto (el del proyecto ya lo
ejercita la suite entera con RefreshDatabase).» por:

```
 * salta y lo dice. En el CI están declarados los dos: el que NO es el del
 * proyecto y el del proyecto, este último en su propia base (RefreshDatabase
 * nunca corre un down(), así que la suite no prueba que migrate:reset
 * revierta ahí). Un proyecto generado con --db=postgres declara sólo MariaDB.
```

(respetando el corte de líneas del párrafo; la frase anterior «Un motor sin host declarado se salta y lo dice.» se
conserva).

### Paso 5: verde

1. El comando del Paso 1 sin `--rojo`. Esperado: salida 0 y la última línea
   `Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.`
   (visto: `MotorPostgresTest` 9 tests / 115 aserciones; los demás sin fallos; hay 1 `risky` que ya existe en `develop`).
2. Simulación del CI: el paso nuevo, **leído desde `ci.yml`**, crea la base contra el contenedor, y el test corre
   sobre ella. Primero se borra la base para que la cree el paso:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb 2 'set -o pipefail; docker exec fix-maria-portables mariadb -uroot -praiz_desechable -e "DROP DATABASE IF EXISTS sistema_portabilidad_test; REVOKE ALL PRIVILEGES ON sistema_portabilidad_test.* FROM sistema" 2>/dev/null; python3 -c "import yaml; w=yaml.safe_load(open(\".github/workflows/ci.yml\")); print([p for p in w[\"jobs\"][\"tests\"][\"steps\"] if p.get(\"name\")==\"Crear la base de portabilidad en MariaDB\"][0][\"run\"])" | sed -e "s/port=3306/port=53316/" -e "s/\"root_pass\"/\"raiz_desechable\"/" | docker run --rm -i --network host --entrypoint sh hefesto-scaffold-app:release-20261122 -e -s && docker exec fix-maria-portables mariadb -uroot -praiz_desechable -N -e "SHOW GRANTS FOR sistema" | grep -c sistema_portabilidad_test'
```

   Esperado: imprime `1` y sale 0.
3. Otra vez el comando de la Tarea 1 sin `--rojo`, registrado como tarea 2. Esperado: `rc=0 aserciones=12`.
4. `docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 vendor/bin/pint --test tests/Generador/MotorPostgresTest.php tests/Feature/MigracionesPortablesTest.php tools/aplicar-motor-db.php`
   → `PASS … 3 files`.
5. PHPStan (analiza `tools/`):
   `docker run --rm --user "$(id -u):$(id -g)" -e HOME=/tmp -e APP_ENV=testing -e APP_KEY="base64:$(openssl rand -base64 32)" -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress tools/aplicar-motor-db.php`
   → `[OK] No errors`. Sin `APP_ENV=testing` PHPStan no arranca Laravel (misma guardia de credenciales).

Criterios de aceptación:
- `ci.yml` declara `PORTABILIDAD_MARIADB_HOST/PORT/PASSWORD` y crea `sistema_portabilidad_test` antes de Pest; la
  base de la suite no es la de portabilidad.
- El `ci.yml` de un proyecto `--db=postgres` queda como hoy: sin el paso, sin los marcadores, con
  `PORTABILIDAD_MARIADB_*` una sola vez y sin `PORTABILIDAD_PGSQL_HOST`.
- `CiDelNucleoTest` y la política de workflows siguen verdes sin tocarlos.

Commit: `git commit --only -- .github/workflows/ci.yml tools/aplicar-motor-db.php tests/Generador/MotorPostgresTest.php tests/Feature/MigracionesPortablesTest.php`.

## Tarea 3: historial, escáneres y cierre

1. `CHANGELOG.md`: bajo `## Sin publicar`, reemplazar «Nada todavía.» por:

```markdown
### Corregido: `MigracionesPortablesTest` contaba tablas de otras bases en MariaDB

- `tablasDe()` listaba sin esquema: en MariaDB eso trae las tablas de todas las bases que el usuario ve, y el test
  acusaba a `migrate:reset` de dejar `users`, `sessions`… que eran de la base de la suite. Ahora pregunta solo por la
  base de la conexión. Ninguna migración estaba mal.
- El CI no lo veía porque solo probaba la portabilidad en PostgreSQL. `ci.yml` ahora la prueba también en MariaDB,
  en `sistema_portabilidad_test`, que crea un paso nuevo. Un proyecto generado con `--db=postgres` queda igual.
- En un sistema ya generado con MariaDB: traerse `tablasDe()` de `tests/Feature/MigracionesPortablesTest.php` y, si
  se quiere el caso en su CI, las tres variables `PORTABILIDAD_MARIADB_*` y el paso «Crear la base de portabilidad
  en MariaDB» de `.github/workflows/ci.yml`.
```

   Commit: `git commit --only -- CHANGELOG.md`.
2. Escáneres:
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb final 'red-team-fuzzer .'`
   - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb final 'universal-pattern-detector --with-semgrep .'`
   - Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril. Los de archivos ajenos se
     anotan en el reporte y no se tocan.
3. Cierre, registrado como `final`: el comando de la Tarea 1 sin `--rojo` (`rc=0 aserciones=12`), el del Paso 1 de
   la Tarea 2 sin `--rojo` (salida 0) y la suite Feature entera con el caso MariaDB encendido (una sola corrida
   pesada, ~80 s; visto en verde: `828 warnings, 1 risky (3325 assertions)`, salida 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb final 'docker run --rm --network host --user "$(id -u):$(id -g)" -e HOME=/tmp -e APP_KEY="base64:$(openssl rand -base64 32)" -e DB_CONNECTION=mariadb -e DB_HOST=127.0.0.1 -e DB_PORT=53316 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e PORTABILIDAD_MARIADB_HOST=127.0.0.1 -e PORTABILIDAD_MARIADB_PORT=53316 -e PORTABILIDAD_MARIADB_PASSWORD=sistema_pass -v "$PWD:$PWD" -w "$PWD" --entrypoint php hefesto-scaffold-app:release-20261122 -d memory_limit=1G vendor/bin/pest --colors=never --testsuite=Feature'
```
4. Bajar la base: `docker rm -f fix-maria-portables` y comprobar `docker ps -a --format '{{.Names}}' | grep -c fix-maria`
   → `0`.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fix-migraciones-portables-mariadb <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias composer. No tocar nada fuera de los archivos listados: ninguna migración, ni
  `generador.yml`, ni `CiDelNucleoTest.php`, ni la skill ni sus scripts.
- No quitar ni relajar ninguna aserción existente de `MigracionesPortablesTest`.
- Contenedores: solo `fix-maria-portables` en `127.0.0.1:53316`. Ninguna base ajena, ni la de desarrollo. Sin push
  ni CI.
- No crear `.env` en el worktree: todo va por variables en el comando.

## Fuera de alcance

- Portabilidad en el motor propio para proyectos `--db=postgres` (haría falta crear `sistema_portabilidad_test` en
  el servicio PostgreSQL de su CI): hoy quedan como antes.
- El job `generado` de `generador.yml` (`:95-101`), que apunta la portabilidad a `sistema_test` del otro servicio.
- Reforzar el cruce de tablas propias (`MigracionesPortablesTest.php:96-98`), que no ve las tablas creadas con nombre
  variable (`create_permission_tables`, `activity_log`). Se informa a César.
- `docker/mariadb-init/01-bd-de-pruebas.sql`, `docker-compose*.yml` y `tools/dev/test-aislado.sh`: no declaran
  `PORTABILIDAD_*` y no cambian.
- El `risky` y los avisos que ya trae `develop`.

PLAN_LISTO
