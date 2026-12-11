## Diagnóstico

- El historial que rechazó la revisión terminaba en `8c168f69`. Durante la consulta, `feature/req-portal` volvió a `c1a91cf88c82457401a97735654bb007908dbd9b`, con los dos PHP de la tarea 2 modificados y el índice vacío. El SHA de entrada conserva `b3621b81` y el commit del portal. Su parche acumulado mide 16.746 bytes. El borrador local medía 20.610 bytes y requiere reutilizar la preparación común de las pruebas para cumplir el límite. [Revisión 2, punto 1](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/revision-2.md:1)
- En `c1a91cf8`, ambos modos reales del comando usan `actualizarSiSigueIgual`. El predicado ligado `HEX(respuesta) = HEX(?)` compara bytes en SQLite y MariaDB. La columna es `text` y PostgreSQL 17 requiere `convert_to` para obtener `bytea`. El borrador ya contiene la selección por conexión del constructor de la consulta. [CifrarRespuestas.php:39](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:39) · [Migración:21](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/database/migrations/0004_create_req_clarificaciones_table.php:21) · [PostgreSQL 17, funciones binarias](https://www.postgresql.org/docs/17/functions-binarystring.html)
- El rojo PostgreSQL de la revisión ejecutó en SQLite una prueba de texto SQL. El focalizado SQLite salió 0 con `2 warnings` de `file_get_contents`. Laravel intenta cargar el archivo de entorno durante el arranque y Dotenv efectúa esa lectura. La verificación debe seleccionar un fixture vacío creado exclusivamente para las pruebas y comprobar el número de casos aprobados. El entorno consultado tiene Laravel `13.42.0`, Pest `4.7.8` y `pdo_sqlite`. Carece de los binarios de PostgreSQL 17 y de `pdo_pgsql`. [Evidencia anterior:546](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:546) · [LoadEnvironmentVariables.php:20](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadEnvironmentVariables.php:20) · [Reader.php:70](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/vlucas/phpdotenv/src/Store/File/Reader.php:70)
- El formulario nuevo ya propaga `SesionExpirada` al asistente. La regresión usa el cliente HTTP real y un doble de `fetch` que devuelve 401. La revisión confirmó un caso focalizado aprobado y los conteos de 39 y 16 archivos en los escáneres. Quedan por acreditar el orden de ejecución y la identidad de los 39 archivos. [PasoDescribir.tsx:54](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx:54) · [sesion.test.tsx:65](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/tests/sesion.test.tsx:65) · [Revisión 2, puntos 4–6](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/revision-2.md:9)
- La última consulta registrada del PR #197 mostró `MERGED` con `headRefOid=daed1d40080d0adbac31d61a6a2dbfa96c543455`. La consulta de solo lectura de esta sesión devolvió 404. Si una sesión autorizada confirma ese estado, publicar el nuevo commit en la rama remota no moverá el SHA de ese PR fusionado. [Evidencia anterior:1058](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:1058) · [GitHub, fusión de pull requests](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request)

## Patrones de diseño (Refactoring Guru)

**No**. El método privado de escritura solo necesita seleccionar uno de dos predicados SQL según la conexión de su consulta.

## Cambios al plan

- Se mantienen el padre `c1a91cf8`, los dos commits originales, los nueve casos existentes, los comandos verdes, los conteos y el límite de 20.000 bytes. El registro `revision5-precommit` acredita el rojo y Pint. El registro `revision5` empieza con la certificación exitosa del SHA definitivo.
- El arnés PostgreSQL crea una tabla temporal por conexión y reutiliza las cuatro actualizaciones del arnés existente. La tabla sobrevive al commit de la reversión y se elimina al cerrar la conexión. Así se ejerce la transacción real del comando y se reduce el parche estimado a unos 19,3 KB. La tarea 8 mide el parche real.
- Se conserva el criterio de éxito del CI. Si el PR #197 sigue fusionado con otro SHA, ese criterio es imposible para esta entrega. El resultado obligatorio en ese caso es `CI_PR_197_PENDIENTE`, con causa, código real y espejo idéntico. Sigue siendo un cierre pendiente.

### Preparación

Ejecutar en Bash desde la raíz. En las listas de archivos, `M/` equivale a `presets/modulos/requerimientos/`, `P/` a `presets/modulos/requerimientos/portal/` y `T/` a `tests/Generador/Modulos/Requerimientos/`. Los comandos llevan rutas literales o variables definidas aquí.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision5
PRE="$SLUG-precommit"
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=c1a91cf88c82457401a97735654bb007908dbd9b
export CMD=presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php
export TEST=tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r5.XXXXXX)"
export ARQ_PG_BIN="${ARQ_PG_BIN:-/usr/lib/postgresql/17/bin}"

root=$(git rev-parse --show-toplevel)
id="$(basename "$root")-$(printf '%s' "$(realpath "$root")" | sha256sum | cut -c1-12)"
estado="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id"
EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
ESPEJO="$estado/$SLUG/verificacion.espejo"
PRE_EVIDENCIA=".superpowers/minimax/$PRE/verificacion.txt"
PRE_ESPEJO="$estado/$PRE/verificacion.espejo"
test -f "$S/verificar.sh"
test -x presets/modulos/requerimientos/portal/node_modules/.bin/vitest
git check-ignore "$EVIDENCIA" "$PRE_EVIDENCIA"
test ! -e "$EVIDENCIA" && test ! -e "$ESPEJO"
test ! -e "$PRE_EVIDENCIA" && test ! -e "$PRE_ESPEJO"
```

Detenerse si falla una guarda. Si `HEAD` ya es `ARQ_ENTRADA`, conservar el borrador local y continuar solo si las únicas rutas modificadas son `CMD` y `TEST`, el índice está vacío y no hay archivos sin seguimiento. Si reaparece el historial rechazado, aplicar este bloque **solo** con árbol limpio y `HEAD` igual al SHA rechazado. El comando conserva el intento anterior en una rama local.

```bash
(
    set -euo pipefail
    test "$(git branch --show-current)" = feature/req-portal
    test "$(git rev-parse HEAD)" = 8c168f696bd3e5a715a4c2907e26f25df52ea389
    test -z "$(git status --porcelain=v1 --untracked-files=all)"
    git branch -m feature/req-portal respaldo/req-portal-revision4
    git switch -c feature/req-portal "$ARQ_ENTRADA"
)
```

Ejecutar primero la fase de implementación de la tarea 2. Luego certificar el SHA con el bloque de la tarea 1. Seguir con los verdes de 1 a 7 en orden numérico y terminar con la tarea 8. Ante un bloque fallido, detener esa secuencia. Si la corrección requiere otro intento de certificación, usar un registro nuevo y conservar el anterior.

Definir estos dos auxiliares de Bash en la sesión. Se pasan como comandos a `verificar.sh`; no se agregan al repositorio. El aislamiento PHP crea un fixture de cero bytes únicamente si `.env.testing` está ausente, lo elimina al salir y ejecuta el comando con un entorno de proceso limpio. Si la ruta ya existe, usar un checkout de pruebas libre de ese archivo. No abrirlo ni sobrescribirlo.

```bash
PHP_AISLADO=$(cat <<'BASH'
set -euo pipefail
test ! -e .env.testing && test ! -L .env.testing || {
    printf "El runner requiere la ruta del fixture de entorno de pruebas libre\n"
    exit 2
}
(set -o noclobber; : > .env.testing)
trap 'rm -- .env.testing' EXIT
printf 'Comando de prueba: %s\n' "$ARQ_CASO"
env -i PATH="$PATH" APP_ENV=testing \
    APP_CONFIG_CACHE="$ARQ_TMP/config-de-prueba-no-cacheada.php" \
    ARQ_TMP="$ARQ_TMP" ARQ_PG_BIN="$ARQ_PG_BIN" bash -c "$ARQ_CASO"
BASH
)

php_aislado() {
    printf 'ARQ_CASO=%q\n%s\n' "$1" "$PHP_AISLADO"
}

verde() {
    local tarea="$1" etiqueta="$2" comando="$3"
    bash "$S/verificar.sh" "$SLUG" "$tarea" \
        "set -euo pipefail; printf 'R5_VERDE %s\n' '$etiqueta'; $comando"
}
```

## Tarea 1: certificar el SHA y conservar `CifradoCast`

**Archivos.** Cero cambios versionados. Conservar `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y las pruebas existentes del comando. El `cast` de `respuesta` sigue siendo `CifradoCast::class`.

**Certificación inicial.** Solo después del commit de la tarea 2. Este es el **primer** bloque de `revision5`. Fijar `ARQ_ENTREGA` una vez, tras comprobar el padre. Las sesiones posteriores lo recuperan de la línea `SHA inicial`, con sus 40 caracteres.

```bash
export ARQ_ENTREGA="$(git rev-parse HEAD)"
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git branch --show-current)" = feature/req-portal
sha=$(git rev-parse HEAD)
padre=$(git rev-parse HEAD^)
test "$sha" = "$ARQ_ENTREGA"
test "$padre" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
laravel=$(php -r '"'"'require "vendor/autoload.php"; echo Illuminate\Foundation\Application::VERSION;'"'"')
test -n "$laravel"
printf "SHA inicial %s\nPadre inicial %s\nÁrbol inicial limpio\nLaravel instalado %s\n" "$sha" "$padre" "$laravel"
' && cmp "$EVIDENCIA" "$ESPEJO"
```

**Verificación.** Ejecutar las pruebas completas existentes, tras confirmar las cuatro líneas de certificación y el primer pie `tarea=final rojo=0 exit=0`.

```bash
verde 1 1.cast "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php')"
```

**Aceptación.** Ambos bloques salen 0. La columna guarda cifrado, `Crypt::decryptString()` recupera el original, el cifrado inválido produce `DecryptException` y el texto heredado sigue legible. API, vista previa, huella y conteo de pendientes pasan sus pruebas.

## Tarea 2: ejecutar el recifrado y su reversión en PostgreSQL 17

**Modificar exactamente** `presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php` y `tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php`. Conservar el registro del comando en `M/src/RequerimientosServiceProvider.php` y su documentación en `M/README.md`.

### 2.1. Cambiar primero el arnés y registrar el rojo

Añadir los imports `Hefesto\Modulos\Requerimientos\RequerimientosServiceProvider` y `Tests\Generador\Modulos\Requerimientos\Arranque`. Reemplazar desde `beforeEach(function () {` hasta la asignación de `$this->ids` inclusive, dejando a continuación las **cuatro** llamadas `update` existentes y las asignaciones de `cruda`, `todas`, `cifradaCruda` y `tenant`. Si está presente el borrador, sustituir su preparación equivalente por este fragmento. Conservar el comentario de `tenant` del SHA de entrada.

```php
beforeEach(function (): void {
    if (getenv('ARQ_RECIFRADO_PG') === '1') {
        $pdo = DB::connection()->getPdo();
        expect($pdo->getAttribute(PDO::ATTR_DRIVER_NAME))->toBe('pgsql')
            ->and((int) $pdo->getAttribute(PDO::ATTR_SERVER_VERSION))->toBe(17);

        Arranque::registrarAutoload();
        config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
        app()->forgetInstance('encrypter');
        Crypt::clearResolvedInstance('encrypter');
        app()->register(RequerimientosServiceProvider::class);
        $this->beforeApplicationDestroyed(static fn () => DB::disconnect());

        DB::statement('CREATE TEMP TABLE req_clarificaciones (id BIGINT PRIMARY KEY, respuesta TEXT, respondido_en TIMESTAMP)');
        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
        DB::table('req_clarificaciones')->insert([['id' => 1], ['id' => 2], ['id' => 3], ['id' => 4]]);
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
    }

```

**Pruebas TDD completas.** Usar los cuerpos existentes del SHA de entrada. Este comando recupera su código íntegro. Conservarlo literalmente en el archivo y ejecutar los mismos casos en ambos motores. Las nueve ejecuciones SQLite incluyen los dos datasets de cifrado inválido. La selección PostgreSQL toma los cuatro bloques de escritura y conflicto.

```bash
git show "$ARQ_ENTRADA:$TEST" | sed -n '46,91p;124,199p'
```

- `cifra solo lo que está en claro y una segunda corrida no cambia nada` comprueba un cifrado real, el descifrado del valor guardado y la idempotencia.
- `--revertir descifra todo lo cifrado para poder quitar el cast` comprueba la simulación y dos escrituras reales de reversión.
- `conserva una edición intercalada al cifrar` comprueba que ganan la edición y su `respondido_en`.
- `revierte todo ante una edición intercalada al descifrar` comprueba que la primera fila llegó a escribirse dentro de la transacción y que el rollback restituyó las filas.

Definir un único comando PostgreSQL para ambos colores. El runner debe disponer de los cinco binarios de PostgreSQL 17 y `pdo_pgsql`, y ejecutarse como usuario sin privilegios. El clúster desechable escucha solo en un socket privado. [PostgreSQL 17, opciones de `initdb`](https://www.postgresql.org/docs/17/app-initdb.html)

```bash
PG_CASOS=$(cat <<'BASH'
set -euo pipefail
for bin in initdb postgres pg_ctl createdb psql; do
    test -x "$ARQ_PG_BIN/$bin" || { printf 'Falta binario PostgreSQL 17: %s\n' "$bin"; exit 2; }
done
test "$(id -u)" -ne 0 || { printf 'initdb requiere usuario sin privilegios\n'; exit 2; }
php -r 'exit(extension_loaded("pdo_pgsql") ? 0 : 2);' || { printf 'Falta pdo_pgsql\n'; exit 2; }
version=$("$ARQ_PG_BIN/postgres" --version)
[[ "$version" =~ \(PostgreSQL\ v?17\. ]] || exit 2
pg=$(mktemp -d /tmp/req-portal-pg.XXXXXX)
trap '"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -m fast -w stop >/dev/null 2>&1 || true' EXIT
"$ARQ_PG_BIN/initdb" -D "$pg/data" --no-locale --encoding=UTF8 --auth-local=peer --auth-host=reject
"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -l "$pg/postgres.log" -o "-h \"\" -k $pg -p 55432" -w start
export PGHOST="$pg" PGPORT=55432 PGUSER="$(id -un)" PGPASSFILE=/dev/null
"$ARQ_PG_BIN/createdb" -w sistema_test
servidor=$("$ARQ_PG_BIN/psql" -XwAt -d sistema_test -c 'show server_version_num')
[[ "$servidor" =~ ^17[0-9]{4}$ ]] || exit 2
printf 'PostgreSQL 17 real (server_version_num=%s)\n' "$servidor"
ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_URL= DB_HOST="$pg" DB_PORT=55432 \
    DB_DATABASE=sistema_test DB_USERNAME="$PGUSER" DB_PASSWORD= \
    ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php \
    --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
BASH
)
```

Registrar el rojo con **solo** la versión de producción del SHA de entrada. El subshell guarda y restaura el borrador de producción aunque el comando falle. Si falta algún prerrequisito, conservar el registro del impedimento y ejecutar el mismo bloque en un runner autorizado que cumpla las condiciones antes de contabilizar el rojo.

```bash
(
    set -euo pipefail
    test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
    git diff --quiet --cached
    cp -- "$CMD" "$ARQ_TMP/cifrar-borrador.php"
    trap 'cp -- "$ARQ_TMP/cifrar-borrador.php" "$CMD"' EXIT
    git show "$ARQ_ENTRADA:$CMD" > "$CMD"
    bash "$S/verificar.sh" "$PRE" 2 --rojo \
        "set -euo pipefail
         test \"\$(git hash-object --no-filters \"\$CMD\")\" = \"\$(git rev-parse \"\$ARQ_ENTRADA:\$CMD\")\"
         printf 'R5_ROJO_PG %s\n' \"\$ARQ_ENTRADA\"
         $(php_aislado "$PG_CASOS")"
    test "$(tail -n 1 "$PRE_EVIDENCIA")" = '### VERIFICAR fin tarea=2 rojo=1 exit=1'
    sed -E $'s/\x1b\\[[0-9;]*m//g' "$PRE_EVIDENCIA" \
        | rg '^ *Tests: +4 failed'
    cmp "$PRE_EVIDENCIA" "$PRE_ESPEJO"
)
```

**Rojo esperado.** `PostgreSQL 17 real`, cuatro casos fallidos por escritura o conflicto del comando y pie `rojo=1 exit=1`. Un fallo de arranque, conexión, fixture o selección invalida el rojo. Los casos de reversión pueden fallar en su cifrado preparatorio con el predicado antiguo.

### 2.2. Aplicar la corrección y acreditar Pint antes del commit

En el comando, conservar el docblock del método privado y sustituir sus dos líneas sobre la comparación hexadecimal por `El predicado compara los bytes según el motor, con independencia de la collation.` Dejar este método dentro de la clase. La selección de motor reside aquí.

```php
private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
{
    $consulta = DB::table('req_clarificaciones');
    $predicado = $consulta->getConnection()->getDriverName() === 'pgsql'
        ? "convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')"
        : 'HEX(respuesta) = HEX(?)';

    return $consulta->where('id', $id)
        ->whereRaw($predicado, [$esperada])
        ->update(['respuesta' => $nueva]) === 1;
}
```

Conservar ambas llamadas, los lotes de 500, la firma pública, las dos simulaciones y los mensajes por ID. La reversión real hace rollback ante conflicto o cifrado inválido. Los errores SQL muestran el mensaje fijo sin contenidos, bindings ni detalle de la excepción. La prueba superficial de `comparacionDeBytes` pertenece al historial rechazado y queda fuera al partir de `c1a91cf8`.

Ejecutar este bloque **antes de `git add`**. El inventario explícito acredita los dos archivos de entrada a Pint, cuyo JSON puede enumerar solo los archivos que el formateador corrigió.

```bash
bash "$S/verificar.sh" "$PRE" 2 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
git diff --quiet --cached
test -z "$(git ls-files --others --exclude-standard)"
printf "R5_PINT_PRECOMMIT SHA=%s INDICE=vacío\n" "$ARQ_ENTRADA"
printf " M %s\n" "$CMD" "$TEST" > "$ARQ_TMP/pint-esperado"
git status --porcelain=v1 --untracked-files=all > "$ARQ_TMP/pint-real"
diff -u "$ARQ_TMP/pint-esperado" "$ARQ_TMP/pint-real"
cat "$ARQ_TMP/pint-real"
vendor/bin/pint --dirty --format agent
git diff --quiet --cached
git diff --check
test "$(git diff --binary "$ARQ_BASE" | wc -c)" -lt 20000
'
test "$(tail -n 1 "$PRE_EVIDENCIA")" = '### VERIFICAR fin tarea=2 rojo=0 exit=0'
cmp "$PRE_EVIDENCIA" "$PRE_ESPEJO"
```

Solo con ese pie y el espejo verificado:

```bash
(
    set -euo pipefail
    test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
    git add -- "$CMD" "$TEST"
    git diff --cached --check
    git commit -m 'fix(requerimientos): compara la respuesta por bytes también en PostgreSQL'
    test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
)
```

### 2.3. Registrar los verdes sobre el SHA certificado

Después de certificar y aprobar la tarea 1, ejecutar en este orden. El focalizado SQLite registra el mismo comando del rojo histórico y exige un resumen de **dos aprobados**. Para PostgreSQL, usar la misma definición `PG_CASOS` del rojo.

```bash
verde 2 2.sqlite "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php')"

verde 2 2.foco "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='\''una edición intercalada'\''')" \
    '| REEMPLAZAR'
```

Para el segundo bloque, usar esta invocación completa, que además valida la salida dentro del mismo bloque de evidencia:

```bash
FOCO_PHP='DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='\''una edición intercalada'\'''
verde 2 2.foco "$(php_aislado "$FOCO_PHP")
" 
```

Inmediatamente después del bloque focalizado, comprobar su salida y ejecutar el verde PostgreSQL:

```bash
sed -n '/^R5_VERDE 2\.foco$/,/^### VERIFICAR fin/p' "$EVIDENCIA" \
    | sed -E $'s/\x1b\\[[0-9;]*m//g' \
    | rg '^ *Tests: +2 passed( +\([0-9]+ assertions?\))? *$'
verde 2 2.pg "$(php_aislado "$PG_CASOS")"
sed -n '/^R5_VERDE 2\.pg$/,/^### VERIFICAR fin/p' "$EVIDENCIA" \
    | sed -E $'s/\x1b\\[[0-9;]*m//g' \
    | rg '^ *Tests: +4 passed( +\([0-9]+ assertions?\))? *$'
```

**Aceptación.** Tres bloques verdes con salida 0. La suite SQLite pasa los nueve casos del comando y las pruebas de clarificación. El foco acredita exactamente dos casos aprobados. PostgreSQL acredita versión 17 y cuatro aprobados, con escritura exitosa y conflicto en cada modo, incluido rollback al revertir. `2 warnings` incumple el foco aunque el proceso salga 0.

## Tarea 3: conservar la lista blanca por tenant

**Archivos.** Cero cambios. Conservar `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md`, `T/Soporte/EscenarioGitHub.php` y las pruebas completas existentes del comando.

Conservar `tenant:sistema=owner/repo`, tenant `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y sistema `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida por par. El parser excluye entradas del formato anterior, destinos inválidos y `nuevo_modulo`. Se mantienen `para(?string $tenant, string $sistemaDestino): ?RepoGitHub`, `sistemasDe(?string $tenant): array` y el alcance de `contiene(string $fullName): ?RepoGitHub` para webhook y sincronizador. El puente usa `$r->tenant_id`.

```bash
verde 3 3.tenant "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php')"
```

**Aceptación.** Salida 0, cero fallos, aislamiento por tenant, bloqueo 423 por rama ocupada y liberación del candado ante fallo de GitHub.

## Tarea 4: conservar `/sistemas` y el contrato del destino

**Archivos.** Cero cambios. Conservar `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md`, `T/Portal/ArranquePortal.php` y las pruebas completas de ambos comandos.

Conservar `SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse`, `Gate::authorize('create', Requerimiento::class)`, la ruta `Route::name('sistemas')->get('sistemas', SistemasController::class);` y `Rule::in($permitidos)` derivado del mismo tenant en `store`. OpenAPI mantiene `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$`.

```bash
verde 4 4.api "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php')"
verde 4 4.openapi 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'
```

**Aceptación.** Ambos salen 0. Los tipos coinciden y pasan los casos de vista previa y comprobante. La lista expone `slug` y `etiqueta`, incluye `nuevo_modulo` cuando corresponde y omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de privacidad

**Archivos.** Cero cambios. Conservar `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx` y las tres pruebas completas del comando.

`sistemas(): Promise<SistemaDestino[]>` mantiene `GET /sistemas`. El selector muestra etiquetas y envía slugs. Conservar opción vacía, bloqueo durante carga, foco al primer error, aviso de privacidad y bloqueo del envío ante errores genéricos.

```bash
verde 5 5.selector 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
verde 5 5.textos '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'
```

**Aceptación.** Ambos salen 0. Vitest aprueba 20 casos en tres archivos, TypeScript queda sin errores y `grep` tiene cero coincidencias. El error 500 muestra «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y el formulario bloquea el envío.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos.** Cero cambios. Conservar `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/seguimiento.test.tsx` y las pruebas completas de ambos comandos.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. `ultimaPagina` procede de `meta.last_page`. El componente carga la página solicitada y conserva el flujo de seguimiento.

```bash
verde 6 6.cliente 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
verde 6 6.servidor "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php')"
```

**Aceptación.** Ambos salen 0. Vitest aprueba 16 casos en tres archivos y TypeScript queda sin errores. Pest acredita dos páginas, todos los registros propios y la exclusión de registros ajenos del resultado y del conteo.

## Tarea 7: acreditar el ingreso al vencer la sesión

**Archivos.** Cero cambios. Conservar `P/src/components/pasos/PasoDescribir.tsx`, `P/src/components/Asistente.tsx`, `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `P/tests/sesion.test.tsx`, `P/tests/paso-aprobar-copia.test.tsx` y `M/README.md`.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, `alVencerSesion={fallar}`, `urlDeInicioDeSesion()`, el patrón `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, el default `/login`, el rechazo de rutas inválidas en `loginDeBuild`, el meta `hefesto-login` y el aviso de copia manual con `role="status"` y `aria-live="polite"`.

**Prueba focalizada completa existente.** Mantenerla con sus imports y el helper `meta` del archivo.

```tsx
it('ofrece el ingreso configurado si GET sistemas responde 401 al abrir un requerimiento nuevo', async () => {
    meta('/cliente/ingresar');
    window.history.replaceState({}, '', '/requerimientos/nuevo/');
    const real = await vi.importActual<typeof import('../src/lib/api')>('../src/lib/api');
    vi.mocked(api.sistemas).mockImplementationOnce(real.sistemas);
    const fetchSimulado = vi.spyOn(globalThis, 'fetch').mockResolvedValueOnce(
        new Response(null, { status: 401 }),
    );

    try {
        render(<Asistente />);

        const enlace = await screen.findByRole('link', { name: 'Volver a iniciar sesión' });
        expect(enlace).toHaveAttribute('href', '/cliente/ingresar');
        expect(screen.getByRole('heading', { name: 'Tu sesión terminó' })).toBeInTheDocument();
        expect(screen.queryByText(/Recarga la página/)).not.toBeInTheDocument();
        expect(api.detalle).not.toHaveBeenCalled();
        expect(fetchSimulado).toHaveBeenCalledTimes(1);
        expect(fetchSimulado).toHaveBeenCalledWith(
            '/api/requerimientos/v1/sistemas',
            expect.objectContaining({ method: 'GET' }),
        );
    } finally {
        fetchSimulado.mockRestore();
    }
});
```

```bash
verde 7 7.suite 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
verde 7 7.rutas '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'
verde 7 7.foco 'cd presets/modulos/requerimientos/portal && npx vitest run tests/sesion.test.tsx -t '\''ofrece el ingreso configurado si GET sistemas responde 401'\'''
sed -n '/^R5_VERDE 7\.foco$/,/^### VERIFICAR fin/p' "$EVIDENCIA" \
    | sed -E $'s/\x1b\\[[0-9;]*m//g' \
    | rg '^ *Tests +1 passed( \| [0-9]+ skipped)? \([0-9]+\)$'
```

**Aceptación.** Los tres bloques salen 0. La suite aprueba 32 casos en tres archivos, TypeScript queda sin errores y `grep` produce cero coincidencias. El tercer bloque aprueba exactamente un caso y hace el `GET /sistemas` real con respuesta 401 simulada en `fetch`. El asistente ofrece `/cliente/ingresar`.

## Tarea 8: acreditar parches, escáneres y CI del SHA certificado

**Archivos.** Cero cambios versionados. `verificar.sh` genera los registros y espejos declarados en Preparación. Los parches, inventarios y copias de escaneo viven en `ARQ_TMP`.

### 8.1. Historial, orden y alcance

```bash
cmp "$PRE_EVIDENCIA" "$PRE_ESPEJO" &&
cmp "$EVIDENCIA" "$ESPEJO" &&
diff -u <(printf '%s\n' \
  1.cast 2.sqlite 2.foco 2.pg 3.tenant 4.api 4.openapi 5.selector 5.textos \
  6.cliente 6.servidor 7.suite 7.rutas 7.foco) \
  <(sed -n 's/^R5_VERDE //p' "$EVIDENCIA") &&
awk -v sha="$ARQ_ENTREGA" -v padre="$ARQ_ENTRADA" '
    NR == 1 && !/^### VERIFICAR inicio tarea=final rojo=0 / { exit 1 }
    /^SHA inicial / { s = ($0 == "SHA inicial " sha) }
    /^Padre inicial / { p = ($0 == "Padre inicial " padre) }
    /^Árbol inicial limpio$/ { a = 1 }
    /^Laravel instalado [0-9]/ { l = 1 }
    /^### VERIFICAR fin/ { ok = s && p && a && l && ($0 == "### VERIFICAR fin tarea=final rojo=0 exit=0"); exit }
    END { exit !ok }
' "$EVIDENCIA"
```

Solo con salida 0 del control de orden:

```bash
bash "$S/verificar.sh" "$SLUG" 8 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
test "$(git rev-parse "$ARQ_ENTRADA^")" = b3621b8152f3850d66209f4441870619b53c535a
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git merge-base --is-ancestor "$ARQ_BASE" "$ARQ_ENTREGA"
historicos=$(git rev-list --count 3b25cf94..81d511f6)
acumulados=$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")
test "$historicos" = 11 && test "$acumulados" = 3
git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
git diff --no-renames --name-only "$ARQ_ENTRADA" "$ARQ_ENTREGA" > "$ARQ_TMP/php.txt"
test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
diff -u <(printf "%s\n" "$CMD" "$TEST" | LC_ALL=C sort) "$ARQ_TMP/php.txt"
diff -u <(printf "%s\n" "$CMD" "$TEST" \
    presets/modulos/requerimientos/portal/src/components/Asistente.tsx \
    presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx \
    presets/modulos/requerimientos/portal/tests/sesion.test.tsx | LC_ALL=C sort) "$ARQ_TMP/ronda.txt"
git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
printf "Históricos=%s Acumulados=%s PHP nuevos=2 Rutas acumuladas=5\n" "$historicos" "$acumulados"
cat "$ARQ_TMP/php.txt" "$ARQ_TMP/ronda.txt"
git log --reverse --format="%h %s" 3b25cf94..81d511f6
git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
wc -c "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
'
```

**Aceptación.** Salida 0, 11 commits históricos, tres acumulados, dos rutas PHP nuevas y cinco acumuladas. Entregar ambos parches y sus tamaños. El acumulado pesa menos de 20.000 bytes. Los commits independientes se identifican en el inventario y quedan fuera de ambos parches.

### 8.2. Acreditar los 39 objetos antes de escanearlos

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
mapfile -t rutas < "$ARQ_TMP/escaneo.txt"
test "${#rutas[@]}" -eq 39
for ruta in "${rutas[@]}"; do
    case "$ruta" in
        presets/modulos/requerimientos/*|tests/Generador/Modulos/Requerimientos/*) ;;
        *) exit 1 ;;
    esac
    case "$ruta" in
        *.php|*.ts|*.tsx|*.astro|*/README.md|*/resources/openapi/requerimientos-v1.json) ;;
        *) exit 1 ;;
    esac
done
arbol=$(mktemp -d "$ARQ_TMP/arbol.XXXXXX")
printf "%s\n" "$arbol" > "$ARQ_TMP/ruta-arbol"
git archive "$ARQ_ENTREGA" -- "${rutas[@]}" | tar -xf - -C "$arbol"
for ruta in "${rutas[@]}"; do
    test -f "$arbol/$ruta" && test ! -L "$arbol/$ruta"
    copia=$(git hash-object --no-filters "$arbol/$ruta")
    objeto=$(git rev-parse "$ARQ_ENTREGA:$ruta")
    test "$copia" = "$objeto"
    printf "BLOB_OK %s copia=%s git=%s\n" "$ruta" "$copia" "$objeto"
done
grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" \
    | grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
printf "Seguridad: 39 rutas\nPatrones con Semgrep: 16 rutas\n"
cat "$ARQ_TMP/patrones.txt"
'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" | jq -e "select(.archivos_analizados == 39 and .altos == 0) | {alcance,archivos_analizados,altos,medios}"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" | jq -e "select(.archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0) | {alcance,archivos_analizados,semgrep,por_severidad,no_analizados}"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; test -z "$(git status --porcelain=v1 --untracked-files=all)"; printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación.** Cuatro salidas 0, 39 líneas `BLOB_OK` con hashes iguales, seguridad con 39 rutas y cero altos, patrones con 16 archivos, Semgrep activo, `no_analizados: []` y cero altos. El último bloque confirma el SHA inicial y el árbol limpio.

### 8.3. Cerrar el CI del PR #197 o dejar registrado el impedimento

El arquitecto ejecuta este bloque en una sesión con acceso al PR, en el checkout certificado y con `ARQ_ENTREGA` tomado de `SHA inicial`. Si el PR está abierto y la única causa es que falta publicar la rama, el responsable autorizado publica el commit exacto y el arquitecto repite. Si figura `MERGED` con otro SHA, registrar el impedimento en el primer intento. El estado pendiente no autoriza publicar, reabrir, fusionar ni sustituir el PR.

```bash
rc_ci=0
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
rama=feature/req-portal
stderr="$ARQ_TMP/pr197.stderr"

pendiente() {
    local codigo="$1"
    shift
    printf "CI_PR_197_PENDIENTE: %s (código=%s)\n" "$*" "$codigo" >&2
    exit "$codigo"
}
error_consulta() {
    local codigo="$1" operacion="$2"
    if rg -qi "auth login|bad credentials|HTTP 401" "$stderr"; then
        pendiente "$codigo" "$operacion: autenticación inválida o ausente"
    fi
    if rg -qi "HTTP 403|HTTP 404|not found|resource not accessible" "$stderr"; then
        pendiente "$codigo" "$operacion: PR o referencia inaccesible en $repo"
    fi
    pendiente "$codigo" "$operacion: consulta fallida"
}
local_certificado() {
    test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA" || pendiente 1 "HEAD local distinto del SHA certificado"
    test "$(git branch --show-current)" = "$rama" || pendiente 1 "rama local distinta de $rama"
    local estado
    estado=$(git status --porcelain=v1 --untracked-files=all) || pendiente 1 "git status falló"
    test -z "$estado" || pendiente 1 "árbol local sucio"
}
leer_pr() {
    local estado cabeza sha
    pr=$(timeout 45s gh pr view 197 -R "$repo" \
        --json number,state,headRefName,headRefOid,statusCheckRollup 2>"$stderr") \
        || error_consulta "$?" "gh pr view 197"
    IFS=$'"'"'\t'"'"' read -r estado cabeza sha < <(jq -r "[.state,.headRefName,.headRefOid] | @tsv" <<<"$pr")
    printf "PR #197 estado=%s rama=%s sha=%s\n" "$estado" "$cabeza" "$sha"
    jq -e ".number == 197" <<<"$pr" >/dev/null || pendiente 1 "número de PR inesperado"
    test "$cabeza" = "$rama" && test "$sha" = "$ARQ_ENTREGA" \
        || pendiente 1 "PR #197 $estado apunta a $cabeza en $sha; se esperaba $rama en $ARQ_ENTREGA"
}
leer_remoto() {
    remoto=$(timeout 45s gh api "repos/$repo/git/ref/heads/$rama" --jq .object.sha 2>"$stderr") \
        || error_consulta "$?" "gh api git/ref/heads/$rama"
    printf "Rama remota %s sha=%s\n" "$rama" "$remoto"
    test "$remoto" = "$ARQ_ENTREGA" || pendiente 1 "rama remota en $remoto; se esperaba $ARQ_ENTREGA"
}

[[ "${ARQ_ENTREGA:-}" =~ ^[0-9a-f]{40}$ ]] || pendiente 2 "falta el SHA inicial completo"
for bin in gh jq rg timeout; do
    command -v "$bin" >/dev/null || pendiente 127 "falta $bin"
done
local_certificado
leer_pr
leer_remoto
for intento in $(seq 1 60); do
    leer_pr
    if jq -e "(.statusCheckRollup // []) | length > 0" <<<"$pr" >/dev/null; then
        codigo=0
        checks=$(timeout 45s gh pr checks 197 -R "$repo" --json name,bucket 2>"$stderr") || codigo=$?
        case "$codigo" in 0|1|8) ;; *) error_consulta "$codigo" "gh pr checks 197" ;; esac
        jq -e '"'"'type == "array" and length > 0'"'"' <<<"$checks" >/dev/null \
            || error_consulta "$((codigo == 0 ? 1 : codigo))" "gh pr checks 197 sin lista válida"
        jq -r '"'"'.[] | [.name,.bucket] | @tsv'"'"' <<<"$checks"
        if jq -e '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping")'"'"' <<<"$checks" >/dev/null; then
            test "$codigo" -eq 0 || error_consulta "$codigo" "gh pr checks 197"
            leer_pr
            leer_remoto
            local_certificado
            printf "CI_PR_197_OK rama=%s sha=%s checks=%s arbol=limpio\n" \
                "$rama" "$ARQ_ENTREGA" "$(jq length <<<"$checks")"
            exit 0
        fi
        jq -e '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping" or .bucket == "pending")'"'"' \
            <<<"$checks" >/dev/null || pendiente "$((codigo == 0 ? 1 : codigo))" "checks fallidos, cancelados o inesperados"
        test "$codigo" -eq 0 || test "$codigo" -eq 8 || error_consulta "$codigo" "gh pr checks 197"
    fi
    printf "Intento %s: checks vacíos o pendientes para %s\n" "$intento" "$ARQ_ENTREGA"
    if test "$intento" -lt 60; then sleep 30; fi
done
pendiente 1 "se agotó la espera de checks para $ARQ_ENTREGA"
' || rc_ci=$?

cmp "$EVIDENCIA" "$ESPEJO"
tail -n 2 "$EVIDENCIA"
if test "$rc_ci" -eq 0; then
    test "$(tail -n 1 "$EVIDENCIA")" = '### VERIFICAR fin tarea=final rojo=0 exit=0'
    tail -n 2 "$EVIDENCIA" | head -n 1 \
        | rg "^CI_PR_197_OK rama=feature/req-portal sha=$ARQ_ENTREGA checks=[1-9][0-9]* arbol=limpio$"
else
    test "$(tail -n 1 "$EVIDENCIA")" = "### VERIFICAR fin tarea=final rojo=0 exit=$rc_ci"
    tail -n 2 "$EVIDENCIA" | head -n 1 | rg '^CI_PR_197_PENDIENTE: .+'
fi
```

**Aceptación.** El cierre exitoso acredita PR y rama remota en el SHA certificado, lista no vacía íntegramente en `pass` o `skipping`, árbol limpio, `CI_PR_197_OK`, pie `exit=0` y espejo idéntico. Ante un impedimento, entregar el bloque fallido y su espejo con `CI_PR_197_PENDIENTE`, causa concreta y pie con el código real. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

## Fuera de alcance

- Reimplementar tareas cumplidas, cambiar el portal, borrar pruebas existentes o sustituir los dos commits originales.
- Cambiar hooks, dependencias, migraciones, workflows, ARCOP, guards de cliente, Inertia, carreras del puente GitHub, edición de clarificaciones o automatización del recifrado.
- Leer o modificar credenciales, llaves o archivos de entorno existentes. Modificar scripts del arquitecto, `base.txt`, registros anteriores o los registros y espejos generados.
- Docker, cambios a `CARGA_MAX_*`, anidar `carga-segura`, suites completas locales, PHPStan completo, build local del portal y jobs nuevos.
- Publicación remota por el constructor, apertura de otro PR, merge y tags.

PLAN_LISTO
## Diagnóstico

- El historial que rechazó la revisión terminaba en `8c168f69`. Durante la consulta, `feature/req-portal` volvió a `c1a91cf88c82457401a97735654bb007908dbd9b`, con los dos PHP de la tarea 2 modificados y el índice vacío. El SHA de entrada conserva `b3621b81` y el commit del portal. Su parche acumulado mide 16.746 bytes. El borrador local medía 20.610 bytes y requiere reutilizar la preparación común de las pruebas para cumplir el límite. [Revisión 2, punto 1](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/revision-2.md:1)
- En `c1a91cf8`, ambos modos reales del comando usan `actualizarSiSigueIgual`. El predicado ligado `HEX(respuesta) = HEX(?)` compara bytes en SQLite y MariaDB. La columna es `text` y PostgreSQL 17 requiere `convert_to` para obtener `bytea`. El borrador ya contiene la selección por conexión del constructor de la consulta. [CifrarRespuestas.php:39](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:39) · [Migración:21](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/database/migrations/0004_create_req_clarificaciones_table.php:21) · [PostgreSQL 17, funciones binarias](https://www.postgresql.org/docs/17/functions-binarystring.html)
- El rojo PostgreSQL de la revisión ejecutó en SQLite una prueba de texto SQL. El focalizado SQLite salió 0 con `2 warnings` de `file_get_contents`. Laravel intenta cargar el archivo de entorno durante el arranque y Dotenv efectúa esa lectura. La verificación debe seleccionar un fixture vacío creado exclusivamente para las pruebas y comprobar el número de casos aprobados. El entorno consultado tiene Laravel `13.42.0`, Pest `4.7.8` y `pdo_sqlite`. Carece de los binarios de PostgreSQL 17 y de `pdo_pgsql`. [Evidencia anterior:546](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:546) · [LoadEnvironmentVariables.php:20](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadEnvironmentVariables.php:20) · [Reader.php:70](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/vlucas/phpdotenv/src/Store/File/Reader.php:70)
- El formulario nuevo ya propaga `SesionExpirada` al asistente. La regresión usa el cliente HTTP real y un doble de `fetch` que devuelve 401. La revisión confirmó un caso focalizado aprobado y los conteos de 39 y 16 archivos en los escáneres. Quedan por acreditar el orden de ejecución y la identidad de los 39 archivos. [PasoDescribir.tsx:54](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx:54) · [sesion.test.tsx:65](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/tests/sesion.test.tsx:65) · [Revisión 2, puntos 4–6](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/revision-2.md:9)
- La última consulta registrada del PR #197 mostró `MERGED` con `headRefOid=daed1d40080d0adbac31d61a6a2dbfa96c543455`. La consulta de solo lectura de esta sesión devolvió 404. Si una sesión autorizada confirma ese estado, publicar el nuevo commit en la rama remota no moverá el SHA de ese PR fusionado. [Evidencia anterior:1058](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:1058) · [GitHub, fusión de pull requests](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-a-pull-request)

## Patrones de diseño (Refactoring Guru)

**No**. El método privado de escritura solo necesita seleccionar uno de dos predicados SQL según la conexión de su consulta.

## Cambios al plan

- Se mantienen el padre `c1a91cf8`, los dos commits originales, los nueve casos existentes, los comandos verdes, los conteos y el límite de 20.000 bytes. El registro `revision5-precommit` acredita el rojo y Pint. El registro `revision5` empieza con la certificación exitosa del SHA definitivo.
- El arnés PostgreSQL crea una tabla temporal por conexión y reutiliza las cuatro actualizaciones del arnés existente. La tabla sobrevive al commit de la reversión y se elimina al cerrar la conexión. Así se ejerce la transacción real del comando y se reduce el parche estimado a unos 19,3 KB. La tarea 8 mide el parche real.
- Se conserva el criterio de éxito del CI. Si el PR #197 sigue fusionado con otro SHA, ese criterio es imposible para esta entrega. El resultado obligatorio en ese caso es `CI_PR_197_PENDIENTE`, con causa, código real y espejo idéntico. Sigue siendo un cierre pendiente.

### Preparación

Ejecutar en Bash desde la raíz. En las listas de archivos, `M/` equivale a `presets/modulos/requerimientos/`, `P/` a `presets/modulos/requerimientos/portal/` y `T/` a `tests/Generador/Modulos/Requerimientos/`. Los comandos llevan rutas literales o variables definidas aquí.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision5
PRE="$SLUG-precommit"
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=c1a91cf88c82457401a97735654bb007908dbd9b
export CMD=presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php
export TEST=tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r5.XXXXXX)"
export ARQ_PG_BIN="${ARQ_PG_BIN:-/usr/lib/postgresql/17/bin}"

root=$(git rev-parse --show-toplevel)
id="$(basename "$root")-$(printf '%s' "$(realpath "$root")" | sha256sum | cut -c1-12)"
estado="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/$id"
EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
ESPEJO="$estado/$SLUG/verificacion.espejo"
PRE_EVIDENCIA=".superpowers/minimax/$PRE/verificacion.txt"
PRE_ESPEJO="$estado/$PRE/verificacion.espejo"
test -f "$S/verificar.sh"
test -x presets/modulos/requerimientos/portal/node_modules/.bin/vitest
git check-ignore "$EVIDENCIA" "$PRE_EVIDENCIA"
test ! -e "$EVIDENCIA" && test ! -e "$ESPEJO"
test ! -e "$PRE_EVIDENCIA" && test ! -e "$PRE_ESPEJO"
```

Detenerse si falla una guarda. Si `HEAD` ya es `ARQ_ENTRADA`, conservar el borrador local y continuar solo si las únicas rutas modificadas son `CMD` y `TEST`, el índice está vacío y no hay archivos sin seguimiento. Si reaparece el historial rechazado, aplicar este bloque **solo** con árbol limpio y `HEAD` igual al SHA rechazado. El comando conserva el intento anterior en una rama local.

```bash
(
    set -euo pipefail
    test "$(git branch --show-current)" = feature/req-portal
    test "$(git rev-parse HEAD)" = 8c168f696bd3e5a715a4c2907e26f25df52ea389
    test -z "$(git status --porcelain=v1 --untracked-files=all)"
    git branch -m feature/req-portal respaldo/req-portal-revision4
    git switch -c feature/req-portal "$ARQ_ENTRADA"
)
```

Ejecutar primero la fase de implementación de la tarea 2. Luego certificar el SHA con el bloque de la tarea 1. Seguir con los verdes de 1 a 7 en orden numérico y terminar con la tarea 8. Ante un bloque fallido, detener esa secuencia. Si la corrección requiere otro intento de certificación, usar un registro nuevo y conservar el anterior.

Definir estos dos auxiliares de Bash en la sesión. Se pasan como comandos a `verificar.sh`; no se agregan al repositorio. El aislamiento PHP crea un fixture de cero bytes únicamente si `.env.testing` está ausente, lo elimina al salir y ejecuta el comando con un entorno de proceso limpio. Si la ruta ya existe, usar un checkout de pruebas libre de ese archivo. No abrirlo ni sobrescribirlo.

```bash
PHP_AISLADO=$(cat <<'BASH'
set -euo pipefail
test ! -e .env.testing && test ! -L .env.testing || {
    printf "El runner requiere la ruta del fixture de entorno de pruebas libre\n"
    exit 2
}
(set -o noclobber; : > .env.testing)
trap 'rm -- .env.testing' EXIT
printf 'Comando de prueba: %s\n' "$ARQ_CASO"
env -i PATH="$PATH" APP_ENV=testing \
    APP_CONFIG_CACHE="$ARQ_TMP/config-de-prueba-no-cacheada.php" \
    ARQ_TMP="$ARQ_TMP" ARQ_PG_BIN="$ARQ_PG_BIN" bash -c "$ARQ_CASO"
BASH
)

php_aislado() {
    printf 'ARQ_CASO=%q\n%s\n' "$1" "$PHP_AISLADO"
}

verde() {
    local tarea="$1" etiqueta="$2" comando="$3"
    bash "$S/verificar.sh" "$SLUG" "$tarea" \
        "set -euo pipefail; printf 'R5_VERDE %s\n' '$etiqueta'; $comando"
}
```

## Tarea 1: certificar el SHA y conservar `CifradoCast`

**Archivos.** Cero cambios versionados. Conservar `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y las pruebas existentes del comando. El `cast` de `respuesta` sigue siendo `CifradoCast::class`.

**Certificación inicial.** Solo después del commit de la tarea 2. Este es el **primer** bloque de `revision5`. Fijar `ARQ_ENTREGA` una vez, tras comprobar el padre. Las sesiones posteriores lo recuperan de la línea `SHA inicial`, con sus 40 caracteres.

```bash
export ARQ_ENTREGA="$(git rev-parse HEAD)"
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git branch --show-current)" = feature/req-portal
sha=$(git rev-parse HEAD)
padre=$(git rev-parse HEAD^)
test "$sha" = "$ARQ_ENTREGA"
test "$padre" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
laravel=$(php -r '"'"'require "vendor/autoload.php"; echo Illuminate\Foundation\Application::VERSION;'"'"')
test -n "$laravel"
printf "SHA inicial %s\nPadre inicial %s\nÁrbol inicial limpio\nLaravel instalado %s\n" "$sha" "$padre" "$laravel"
' && cmp "$EVIDENCIA" "$ESPEJO"
```

**Verificación.** Ejecutar las pruebas completas existentes, tras confirmar las cuatro líneas de certificación y el primer pie `tarea=final rojo=0 exit=0`.

```bash
verde 1 1.cast "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php')"
```

**Aceptación.** Ambos bloques salen 0. La columna guarda cifrado, `Crypt::decryptString()` recupera el original, el cifrado inválido produce `DecryptException` y el texto heredado sigue legible. API, vista previa, huella y conteo de pendientes pasan sus pruebas.

## Tarea 2: ejecutar el recifrado y su reversión en PostgreSQL 17

**Modificar exactamente** `presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php` y `tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php`. Conservar el registro del comando en `M/src/RequerimientosServiceProvider.php` y su documentación en `M/README.md`.

### 2.1. Cambiar primero el arnés y registrar el rojo

Añadir los imports `Hefesto\Modulos\Requerimientos\RequerimientosServiceProvider` y `Tests\Generador\Modulos\Requerimientos\Arranque`. Reemplazar desde `beforeEach(function () {` hasta la asignación de `$this->ids` inclusive, dejando a continuación las **cuatro** llamadas `update` existentes y las asignaciones de `cruda`, `todas`, `cifradaCruda` y `tenant`. Si está presente el borrador, sustituir su preparación equivalente por este fragmento. Conservar el comentario de `tenant` del SHA de entrada.

```php
beforeEach(function (): void {
    if (getenv('ARQ_RECIFRADO_PG') === '1') {
        $pdo = DB::connection()->getPdo();
        expect($pdo->getAttribute(PDO::ATTR_DRIVER_NAME))->toBe('pgsql')
            ->and((int) $pdo->getAttribute(PDO::ATTR_SERVER_VERSION))->toBe(17);

        Arranque::registrarAutoload();
        config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
        app()->forgetInstance('encrypter');
        Crypt::clearResolvedInstance('encrypter');
        app()->register(RequerimientosServiceProvider::class);
        $this->beforeApplicationDestroyed(static fn () => DB::disconnect());

        DB::statement('CREATE TEMP TABLE req_clarificaciones (id BIGINT PRIMARY KEY, respuesta TEXT, respondido_en TIMESTAMP)');
        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
        DB::table('req_clarificaciones')->insert([['id' => 1], ['id' => 2], ['id' => 3], ['id' => 4]]);
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
    }

```

**Pruebas TDD completas.** Usar los cuerpos existentes del SHA de entrada. Este comando recupera su código íntegro. Conservarlo literalmente en el archivo y ejecutar los mismos casos en ambos motores. Las nueve ejecuciones SQLite incluyen los dos datasets de cifrado inválido. La selección PostgreSQL toma los cuatro bloques de escritura y conflicto.

```bash
git show "$ARQ_ENTRADA:$TEST" | sed -n '46,91p;124,199p'
```

- `cifra solo lo que está en claro y una segunda corrida no cambia nada` comprueba un cifrado real, el descifrado del valor guardado y la idempotencia.
- `--revertir descifra todo lo cifrado para poder quitar el cast` comprueba la simulación y dos escrituras reales de reversión.
- `conserva una edición intercalada al cifrar` comprueba que ganan la edición y su `respondido_en`.
- `revierte todo ante una edición intercalada al descifrar` comprueba que la primera fila llegó a escribirse dentro de la transacción y que el rollback restituyó las filas.

Definir un único comando PostgreSQL para ambos colores. El runner debe disponer de los cinco binarios de PostgreSQL 17 y `pdo_pgsql`, y ejecutarse como usuario sin privilegios. El clúster desechable escucha solo en un socket privado. [PostgreSQL 17, opciones de `initdb`](https://www.postgresql.org/docs/17/app-initdb.html)

```bash
PG_CASOS=$(cat <<'BASH'
set -euo pipefail
for bin in initdb postgres pg_ctl createdb psql; do
    test -x "$ARQ_PG_BIN/$bin" || { printf 'Falta binario PostgreSQL 17: %s\n' "$bin"; exit 2; }
done
test "$(id -u)" -ne 0 || { printf 'initdb requiere usuario sin privilegios\n'; exit 2; }
php -r 'exit(extension_loaded("pdo_pgsql") ? 0 : 2);' || { printf 'Falta pdo_pgsql\n'; exit 2; }
version=$("$ARQ_PG_BIN/postgres" --version)
[[ "$version" =~ \(PostgreSQL\ v?17\. ]] || exit 2
pg=$(mktemp -d /tmp/req-portal-pg.XXXXXX)
trap '"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -m fast -w stop >/dev/null 2>&1 || true' EXIT
"$ARQ_PG_BIN/initdb" -D "$pg/data" --no-locale --encoding=UTF8 --auth-local=peer --auth-host=reject
"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -l "$pg/postgres.log" -o "-h \"\" -k $pg -p 55432" -w start
export PGHOST="$pg" PGPORT=55432 PGUSER="$(id -un)" PGPASSFILE=/dev/null
"$ARQ_PG_BIN/createdb" -w sistema_test
servidor=$("$ARQ_PG_BIN/psql" -XwAt -d sistema_test -c 'show server_version_num')
[[ "$servidor" =~ ^17[0-9]{4}$ ]] || exit 2
printf 'PostgreSQL 17 real (server_version_num=%s)\n' "$servidor"
ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_URL= DB_HOST="$pg" DB_PORT=55432 \
    DB_DATABASE=sistema_test DB_USERNAME="$PGUSER" DB_PASSWORD= \
    ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php \
    --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
BASH
)
```

Registrar el rojo con **solo** la versión de producción del SHA de entrada. El subshell guarda y restaura el borrador de producción aunque el comando falle. Si falta algún prerrequisito, conservar el registro del impedimento y ejecutar el mismo bloque en un runner autorizado que cumpla las condiciones antes de contabilizar el rojo.

```bash
(
    set -euo pipefail
    test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
    git diff --quiet --cached
    cp -- "$CMD" "$ARQ_TMP/cifrar-borrador.php"
    trap 'cp -- "$ARQ_TMP/cifrar-borrador.php" "$CMD"' EXIT
    git show "$ARQ_ENTRADA:$CMD" > "$CMD"
    bash "$S/verificar.sh" "$PRE" 2 --rojo \
        "set -euo pipefail
         test \"\$(git hash-object --no-filters \"\$CMD\")\" = \"\$(git rev-parse \"\$ARQ_ENTRADA:\$CMD\")\"
         printf 'R5_ROJO_PG %s\n' \"\$ARQ_ENTRADA\"
         $(php_aislado "$PG_CASOS")"
    test "$(tail -n 1 "$PRE_EVIDENCIA")" = '### VERIFICAR fin tarea=2 rojo=1 exit=1'
    sed -E $'s/\x1b\\[[0-9;]*m//g' "$PRE_EVIDENCIA" \
        | rg '^ *Tests: +4 failed'
    cmp "$PRE_EVIDENCIA" "$PRE_ESPEJO"
)
```

**Rojo esperado.** `PostgreSQL 17 real`, cuatro casos fallidos por escritura o conflicto del comando y pie `rojo=1 exit=1`. Un fallo de arranque, conexión, fixture o selección invalida el rojo. Los casos de reversión pueden fallar en su cifrado preparatorio con el predicado antiguo.

### 2.2. Aplicar la corrección y acreditar Pint antes del commit

En el comando, conservar el docblock del método privado y sustituir sus dos líneas sobre la comparación hexadecimal por `El predicado compara los bytes según el motor, con independencia de la collation.` Dejar este método dentro de la clase. La selección de motor reside aquí.

```php
private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
{
    $consulta = DB::table('req_clarificaciones');
    $predicado = $consulta->getConnection()->getDriverName() === 'pgsql'
        ? "convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')"
        : 'HEX(respuesta) = HEX(?)';

    return $consulta->where('id', $id)
        ->whereRaw($predicado, [$esperada])
        ->update(['respuesta' => $nueva]) === 1;
}
```

Conservar ambas llamadas, los lotes de 500, la firma pública, las dos simulaciones y los mensajes por ID. La reversión real hace rollback ante conflicto o cifrado inválido. Los errores SQL muestran el mensaje fijo sin contenidos, bindings ni detalle de la excepción. La prueba superficial de `comparacionDeBytes` pertenece al historial rechazado y queda fuera al partir de `c1a91cf8`.

Ejecutar este bloque **antes de `git add`**. El inventario explícito acredita los dos archivos de entrada a Pint, cuyo JSON puede enumerar solo los archivos que el formateador corrigió.

```bash
bash "$S/verificar.sh" "$PRE" 2 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
git diff --quiet --cached
test -z "$(git ls-files --others --exclude-standard)"
printf "R5_PINT_PRECOMMIT SHA=%s INDICE=vacío\n" "$ARQ_ENTRADA"
printf " M %s\n" "$CMD" "$TEST" > "$ARQ_TMP/pint-esperado"
git status --porcelain=v1 --untracked-files=all > "$ARQ_TMP/pint-real"
diff -u "$ARQ_TMP/pint-esperado" "$ARQ_TMP/pint-real"
cat "$ARQ_TMP/pint-real"
vendor/bin/pint --dirty --format agent
git diff --quiet --cached
git diff --check
test "$(git diff --binary "$ARQ_BASE" | wc -c)" -lt 20000
'
test "$(tail -n 1 "$PRE_EVIDENCIA")" = '### VERIFICAR fin tarea=2 rojo=0 exit=0'
cmp "$PRE_EVIDENCIA" "$PRE_ESPEJO"
```

Solo con ese pie y el espejo verificado:

```bash
(
    set -euo pipefail
    test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
    git add -- "$CMD" "$TEST"
    git diff --cached --check
    git commit -m 'fix(requerimientos): compara la respuesta por bytes también en PostgreSQL'
    test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
)
```

### 2.3. Registrar los verdes sobre el SHA certificado

Después de certificar y aprobar la tarea 1, ejecutar en este orden. El focalizado SQLite registra el mismo comando del rojo histórico y exige un resumen de **dos aprobados**. Para PostgreSQL, usar la misma definición `PG_CASOS` del rojo.

```bash
verde 2 2.sqlite "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php')"

verde 2 2.foco "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='\''una edición intercalada'\''')" \
    '| REEMPLAZAR'
```

Para el segundo bloque, usar esta invocación completa, que además valida la salida dentro del mismo bloque de evidencia:

```bash
FOCO_PHP='DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='\''una edición intercalada'\'''
verde 2 2.foco "$(php_aislado "$FOCO_PHP")
" 
```

Inmediatamente después del bloque focalizado, comprobar su salida y ejecutar el verde PostgreSQL:

```bash
sed -n '/^R5_VERDE 2\.foco$/,/^### VERIFICAR fin/p' "$EVIDENCIA" \
    | sed -E $'s/\x1b\\[[0-9;]*m//g' \
    | rg '^ *Tests: +2 passed( +\([0-9]+ assertions?\))? *$'
verde 2 2.pg "$(php_aislado "$PG_CASOS")"
sed -n '/^R5_VERDE 2\.pg$/,/^### VERIFICAR fin/p' "$EVIDENCIA" \
    | sed -E $'s/\x1b\\[[0-9;]*m//g' \
    | rg '^ *Tests: +4 passed( +\([0-9]+ assertions?\))? *$'
```

**Aceptación.** Tres bloques verdes con salida 0. La suite SQLite pasa los nueve casos del comando y las pruebas de clarificación. El foco acredita exactamente dos casos aprobados. PostgreSQL acredita versión 17 y cuatro aprobados, con escritura exitosa y conflicto en cada modo, incluido rollback al revertir. `2 warnings` incumple el foco aunque el proceso salga 0.

## Tarea 3: conservar la lista blanca por tenant

**Archivos.** Cero cambios. Conservar `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md`, `T/Soporte/EscenarioGitHub.php` y las pruebas completas existentes del comando.

Conservar `tenant:sistema=owner/repo`, tenant `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y sistema `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida por par. El parser excluye entradas del formato anterior, destinos inválidos y `nuevo_modulo`. Se mantienen `para(?string $tenant, string $sistemaDestino): ?RepoGitHub`, `sistemasDe(?string $tenant): array` y el alcance de `contiene(string $fullName): ?RepoGitHub` para webhook y sincronizador. El puente usa `$r->tenant_id`.

```bash
verde 3 3.tenant "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php')"
```

**Aceptación.** Salida 0, cero fallos, aislamiento por tenant, bloqueo 423 por rama ocupada y liberación del candado ante fallo de GitHub.

## Tarea 4: conservar `/sistemas` y el contrato del destino

**Archivos.** Cero cambios. Conservar `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md`, `T/Portal/ArranquePortal.php` y las pruebas completas de ambos comandos.

Conservar `SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse`, `Gate::authorize('create', Requerimiento::class)`, la ruta `Route::name('sistemas')->get('sistemas', SistemasController::class);` y `Rule::in($permitidos)` derivado del mismo tenant en `store`. OpenAPI mantiene `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$`.

```bash
verde 4 4.api "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php')"
verde 4 4.openapi 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'
```

**Aceptación.** Ambos salen 0. Los tipos coinciden y pasan los casos de vista previa y comprobante. La lista expone `slug` y `etiqueta`, incluye `nuevo_modulo` cuando corresponde y omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de privacidad

**Archivos.** Cero cambios. Conservar `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx` y las tres pruebas completas del comando.

`sistemas(): Promise<SistemaDestino[]>` mantiene `GET /sistemas`. El selector muestra etiquetas y envía slugs. Conservar opción vacía, bloqueo durante carga, foco al primer error, aviso de privacidad y bloqueo del envío ante errores genéricos.

```bash
verde 5 5.selector 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
verde 5 5.textos '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'
```

**Aceptación.** Ambos salen 0. Vitest aprueba 20 casos en tres archivos, TypeScript queda sin errores y `grep` tiene cero coincidencias. El error 500 muestra «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y el formulario bloquea el envío.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos.** Cero cambios. Conservar `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/seguimiento.test.tsx` y las pruebas completas de ambos comandos.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. `ultimaPagina` procede de `meta.last_page`. El componente carga la página solicitada y conserva el flujo de seguimiento.

```bash
verde 6 6.cliente 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
verde 6 6.servidor "$(php_aislado 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php')"
```

**Aceptación.** Ambos salen 0. Vitest aprueba 16 casos en tres archivos y TypeScript queda sin errores. Pest acredita dos páginas, todos los registros propios y la exclusión de registros ajenos del resultado y del conteo.

## Tarea 7: acreditar el ingreso al vencer la sesión

**Archivos.** Cero cambios. Conservar `P/src/components/pasos/PasoDescribir.tsx`, `P/src/components/Asistente.tsx`, `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `P/tests/sesion.test.tsx`, `P/tests/paso-aprobar-copia.test.tsx` y `M/README.md`.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, `alVencerSesion={fallar}`, `urlDeInicioDeSesion()`, el patrón `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, el default `/login`, el rechazo de rutas inválidas en `loginDeBuild`, el meta `hefesto-login` y el aviso de copia manual con `role="status"` y `aria-live="polite"`.

**Prueba focalizada completa existente.** Mantenerla con sus imports y el helper `meta` del archivo.

```tsx
it('ofrece el ingreso configurado si GET sistemas responde 401 al abrir un requerimiento nuevo', async () => {
    meta('/cliente/ingresar');
    window.history.replaceState({}, '', '/requerimientos/nuevo/');
    const real = await vi.importActual<typeof import('../src/lib/api')>('../src/lib/api');
    vi.mocked(api.sistemas).mockImplementationOnce(real.sistemas);
    const fetchSimulado = vi.spyOn(globalThis, 'fetch').mockResolvedValueOnce(
        new Response(null, { status: 401 }),
    );

    try {
        render(<Asistente />);

        const enlace = await screen.findByRole('link', { name: 'Volver a iniciar sesión' });
        expect(enlace).toHaveAttribute('href', '/cliente/ingresar');
        expect(screen.getByRole('heading', { name: 'Tu sesión terminó' })).toBeInTheDocument();
        expect(screen.queryByText(/Recarga la página/)).not.toBeInTheDocument();
        expect(api.detalle).not.toHaveBeenCalled();
        expect(fetchSimulado).toHaveBeenCalledTimes(1);
        expect(fetchSimulado).toHaveBeenCalledWith(
            '/api/requerimientos/v1/sistemas',
            expect.objectContaining({ method: 'GET' }),
        );
    } finally {
        fetchSimulado.mockRestore();
    }
});
```

```bash
verde 7 7.suite 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
verde 7 7.rutas '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'
verde 7 7.foco 'cd presets/modulos/requerimientos/portal && npx vitest run tests/sesion.test.tsx -t '\''ofrece el ingreso configurado si GET sistemas responde 401'\'''
sed -n '/^R5_VERDE 7\.foco$/,/^### VERIFICAR fin/p' "$EVIDENCIA" \
    | sed -E $'s/\x1b\\[[0-9;]*m//g' \
    | rg '^ *Tests +1 passed( \| [0-9]+ skipped)? \([0-9]+\)$'
```

**Aceptación.** Los tres bloques salen 0. La suite aprueba 32 casos en tres archivos, TypeScript queda sin errores y `grep` produce cero coincidencias. El tercer bloque aprueba exactamente un caso y hace el `GET /sistemas` real con respuesta 401 simulada en `fetch`. El asistente ofrece `/cliente/ingresar`.

## Tarea 8: acreditar parches, escáneres y CI del SHA certificado

**Archivos.** Cero cambios versionados. `verificar.sh` genera los registros y espejos declarados en Preparación. Los parches, inventarios y copias de escaneo viven en `ARQ_TMP`.

### 8.1. Historial, orden y alcance

```bash
cmp "$PRE_EVIDENCIA" "$PRE_ESPEJO" &&
cmp "$EVIDENCIA" "$ESPEJO" &&
diff -u <(printf '%s\n' \
  1.cast 2.sqlite 2.foco 2.pg 3.tenant 4.api 4.openapi 5.selector 5.textos \
  6.cliente 6.servidor 7.suite 7.rutas 7.foco) \
  <(sed -n 's/^R5_VERDE //p' "$EVIDENCIA") &&
awk -v sha="$ARQ_ENTREGA" -v padre="$ARQ_ENTRADA" '
    NR == 1 && !/^### VERIFICAR inicio tarea=final rojo=0 / { exit 1 }
    /^SHA inicial / { s = ($0 == "SHA inicial " sha) }
    /^Padre inicial / { p = ($0 == "Padre inicial " padre) }
    /^Árbol inicial limpio$/ { a = 1 }
    /^Laravel instalado [0-9]/ { l = 1 }
    /^### VERIFICAR fin/ { ok = s && p && a && l && ($0 == "### VERIFICAR fin tarea=final rojo=0 exit=0"); exit }
    END { exit !ok }
' "$EVIDENCIA"
```

Solo con salida 0 del control de orden:

```bash
bash "$S/verificar.sh" "$SLUG" 8 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
test "$(git rev-parse "$ARQ_ENTRADA^")" = b3621b8152f3850d66209f4441870619b53c535a
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git merge-base --is-ancestor "$ARQ_BASE" "$ARQ_ENTREGA"
historicos=$(git rev-list --count 3b25cf94..81d511f6)
acumulados=$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")
test "$historicos" = 11 && test "$acumulados" = 3
git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
git diff --no-renames --name-only "$ARQ_ENTRADA" "$ARQ_ENTREGA" > "$ARQ_TMP/php.txt"
test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
diff -u <(printf "%s\n" "$CMD" "$TEST" | LC_ALL=C sort) "$ARQ_TMP/php.txt"
diff -u <(printf "%s\n" "$CMD" "$TEST" \
    presets/modulos/requerimientos/portal/src/components/Asistente.tsx \
    presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx \
    presets/modulos/requerimientos/portal/tests/sesion.test.tsx | LC_ALL=C sort) "$ARQ_TMP/ronda.txt"
git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
printf "Históricos=%s Acumulados=%s PHP nuevos=2 Rutas acumuladas=5\n" "$historicos" "$acumulados"
cat "$ARQ_TMP/php.txt" "$ARQ_TMP/ronda.txt"
git log --reverse --format="%h %s" 3b25cf94..81d511f6
git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
wc -c "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
'
```

**Aceptación.** Salida 0, 11 commits históricos, tres acumulados, dos rutas PHP nuevas y cinco acumuladas. Entregar ambos parches y sus tamaños. El acumulado pesa menos de 20.000 bytes. Los commits independientes se identifican en el inventario y quedan fuera de ambos parches.

### 8.2. Acreditar los 39 objetos antes de escanearlos

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
mapfile -t rutas < "$ARQ_TMP/escaneo.txt"
test "${#rutas[@]}" -eq 39
for ruta in "${rutas[@]}"; do
    case "$ruta" in
        presets/modulos/requerimientos/*|tests/Generador/Modulos/Requerimientos/*) ;;
        *) exit 1 ;;
    esac
    case "$ruta" in
        *.php|*.ts|*.tsx|*.astro|*/README.md|*/resources/openapi/requerimientos-v1.json) ;;
        *) exit 1 ;;
    esac
done
arbol=$(mktemp -d "$ARQ_TMP/arbol.XXXXXX")
printf "%s\n" "$arbol" > "$ARQ_TMP/ruta-arbol"
git archive "$ARQ_ENTREGA" -- "${rutas[@]}" | tar -xf - -C "$arbol"
for ruta in "${rutas[@]}"; do
    test -f "$arbol/$ruta" && test ! -L "$arbol/$ruta"
    copia=$(git hash-object --no-filters "$arbol/$ruta")
    objeto=$(git rev-parse "$ARQ_ENTREGA:$ruta")
    test "$copia" = "$objeto"
    printf "BLOB_OK %s copia=%s git=%s\n" "$ruta" "$copia" "$objeto"
done
grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" \
    | grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
printf "Seguridad: 39 rutas\nPatrones con Semgrep: 16 rutas\n"
cat "$ARQ_TMP/patrones.txt"
'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" | jq -e "select(.archivos_analizados == 39 and .altos == 0) | {alcance,archivos_analizados,altos,medios}"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" | jq -e "select(.archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0) | {alcance,archivos_analizados,semgrep,por_severidad,no_analizados}"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; test -z "$(git status --porcelain=v1 --untracked-files=all)"; printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación.** Cuatro salidas 0, 39 líneas `BLOB_OK` con hashes iguales, seguridad con 39 rutas y cero altos, patrones con 16 archivos, Semgrep activo, `no_analizados: []` y cero altos. El último bloque confirma el SHA inicial y el árbol limpio.

### 8.3. Cerrar el CI del PR #197 o dejar registrado el impedimento

El arquitecto ejecuta este bloque en una sesión con acceso al PR, en el checkout certificado y con `ARQ_ENTREGA` tomado de `SHA inicial`. Si el PR está abierto y la única causa es que falta publicar la rama, el responsable autorizado publica el commit exacto y el arquitecto repite. Si figura `MERGED` con otro SHA, registrar el impedimento en el primer intento. El estado pendiente no autoriza publicar, reabrir, fusionar ni sustituir el PR.

```bash
rc_ci=0
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
rama=feature/req-portal
stderr="$ARQ_TMP/pr197.stderr"

pendiente() {
    local codigo="$1"
    shift
    printf "CI_PR_197_PENDIENTE: %s (código=%s)\n" "$*" "$codigo" >&2
    exit "$codigo"
}
error_consulta() {
    local codigo="$1" operacion="$2"
    if rg -qi "auth login|bad credentials|HTTP 401" "$stderr"; then
        pendiente "$codigo" "$operacion: autenticación inválida o ausente"
    fi
    if rg -qi "HTTP 403|HTTP 404|not found|resource not accessible" "$stderr"; then
        pendiente "$codigo" "$operacion: PR o referencia inaccesible en $repo"
    fi
    pendiente "$codigo" "$operacion: consulta fallida"
}
local_certificado() {
    test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA" || pendiente 1 "HEAD local distinto del SHA certificado"
    test "$(git branch --show-current)" = "$rama" || pendiente 1 "rama local distinta de $rama"
    local estado
    estado=$(git status --porcelain=v1 --untracked-files=all) || pendiente 1 "git status falló"
    test -z "$estado" || pendiente 1 "árbol local sucio"
}
leer_pr() {
    local estado cabeza sha
    pr=$(timeout 45s gh pr view 197 -R "$repo" \
        --json number,state,headRefName,headRefOid,statusCheckRollup 2>"$stderr") \
        || error_consulta "$?" "gh pr view 197"
    IFS=$'"'"'\t'"'"' read -r estado cabeza sha < <(jq -r "[.state,.headRefName,.headRefOid] | @tsv" <<<"$pr")
    printf "PR #197 estado=%s rama=%s sha=%s\n" "$estado" "$cabeza" "$sha"
    jq -e ".number == 197" <<<"$pr" >/dev/null || pendiente 1 "número de PR inesperado"
    test "$cabeza" = "$rama" && test "$sha" = "$ARQ_ENTREGA" \
        || pendiente 1 "PR #197 $estado apunta a $cabeza en $sha; se esperaba $rama en $ARQ_ENTREGA"
}
leer_remoto() {
    remoto=$(timeout 45s gh api "repos/$repo/git/ref/heads/$rama" --jq .object.sha 2>"$stderr") \
        || error_consulta "$?" "gh api git/ref/heads/$rama"
    printf "Rama remota %s sha=%s\n" "$rama" "$remoto"
    test "$remoto" = "$ARQ_ENTREGA" || pendiente 1 "rama remota en $remoto; se esperaba $ARQ_ENTREGA"
}

[[ "${ARQ_ENTREGA:-}" =~ ^[0-9a-f]{40}$ ]] || pendiente 2 "falta el SHA inicial completo"
for bin in gh jq rg timeout; do
    command -v "$bin" >/dev/null || pendiente 127 "falta $bin"
done
local_certificado
leer_pr
leer_remoto
for intento in $(seq 1 60); do
    leer_pr
    if jq -e "(.statusCheckRollup // []) | length > 0" <<<"$pr" >/dev/null; then
        codigo=0
        checks=$(timeout 45s gh pr checks 197 -R "$repo" --json name,bucket 2>"$stderr") || codigo=$?
        case "$codigo" in 0|1|8) ;; *) error_consulta "$codigo" "gh pr checks 197" ;; esac
        jq -e '"'"'type == "array" and length > 0'"'"' <<<"$checks" >/dev/null \
            || error_consulta "$((codigo == 0 ? 1 : codigo))" "gh pr checks 197 sin lista válida"
        jq -r '"'"'.[] | [.name,.bucket] | @tsv'"'"' <<<"$checks"
        if jq -e '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping")'"'"' <<<"$checks" >/dev/null; then
            test "$codigo" -eq 0 || error_consulta "$codigo" "gh pr checks 197"
            leer_pr
            leer_remoto
            local_certificado
            printf "CI_PR_197_OK rama=%s sha=%s checks=%s arbol=limpio\n" \
                "$rama" "$ARQ_ENTREGA" "$(jq length <<<"$checks")"
            exit 0
        fi
        jq -e '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping" or .bucket == "pending")'"'"' \
            <<<"$checks" >/dev/null || pendiente "$((codigo == 0 ? 1 : codigo))" "checks fallidos, cancelados o inesperados"
        test "$codigo" -eq 0 || test "$codigo" -eq 8 || error_consulta "$codigo" "gh pr checks 197"
    fi
    printf "Intento %s: checks vacíos o pendientes para %s\n" "$intento" "$ARQ_ENTREGA"
    if test "$intento" -lt 60; then sleep 30; fi
done
pendiente 1 "se agotó la espera de checks para $ARQ_ENTREGA"
' || rc_ci=$?

cmp "$EVIDENCIA" "$ESPEJO"
tail -n 2 "$EVIDENCIA"
if test "$rc_ci" -eq 0; then
    test "$(tail -n 1 "$EVIDENCIA")" = '### VERIFICAR fin tarea=final rojo=0 exit=0'
    tail -n 2 "$EVIDENCIA" | head -n 1 \
        | rg "^CI_PR_197_OK rama=feature/req-portal sha=$ARQ_ENTREGA checks=[1-9][0-9]* arbol=limpio$"
else
    test "$(tail -n 1 "$EVIDENCIA")" = "### VERIFICAR fin tarea=final rojo=0 exit=$rc_ci"
    tail -n 2 "$EVIDENCIA" | head -n 1 | rg '^CI_PR_197_PENDIENTE: .+'
fi
```

**Aceptación.** El cierre exitoso acredita PR y rama remota en el SHA certificado, lista no vacía íntegramente en `pass` o `skipping`, árbol limpio, `CI_PR_197_OK`, pie `exit=0` y espejo idéntico. Ante un impedimento, entregar el bloque fallido y su espejo con `CI_PR_197_PENDIENTE`, causa concreta y pie con el código real. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

## Fuera de alcance

- Reimplementar tareas cumplidas, cambiar el portal, borrar pruebas existentes o sustituir los dos commits originales.
- Cambiar hooks, dependencias, migraciones, workflows, ARCOP, guards de cliente, Inertia, carreras del puente GitHub, edición de clarificaciones o automatización del recifrado.
- Leer o modificar credenciales, llaves o archivos de entorno existentes. Modificar scripts del arquitecto, `base.txt`, registros anteriores o los registros y espejos generados.
- Docker, cambios a `CARGA_MAX_*`, anidar `carga-segura`, suites completas locales, PHPStan completo, build local del portal y jobs nuevos.
- Publicación remota por el constructor, apertura de otro PR, merge y tags.

PLAN_LISTO
