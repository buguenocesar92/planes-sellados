## Diagnóstico

- La revisión se hizo sobre `add412b7`. Durante la inspección, la rama local pasó a `dd2c218df6b10bf6acdaa18cd2e384af19b12230`. Al terminar la lectura, el árbol estaba limpio y el padre de `dd2c218d` era `c1a91cf8`. El nuevo commit toma la conexión del constructor, pero conserva un fallback a `DB::getDriverName()`. Ambos modos ya comparten el `UPDATE` condicional. El parche acumulado mide **21.587 bytes** en el HEAD observado y **21.052 bytes** en el SHA revisado. [CifrarRespuestas.php:49](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:49) · [Revisión:1](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision5/revision-1.md:1)
- Los dos intentos de PostgreSQL de la revisión terminaron antes de Pest. El `php` por defecto es 8.4 y carece de `pdo_pgsql`. **`/usr/bin/php8.5` es 8.5.13 y carga `pdo_pgsql` y `pdo_sqlite`**. Quedan por provisionar los binarios del servidor 17. El framework instalado es Laravel 13.42.0, el lock fija 13.46.0 y Pest instalado es 4.7.8. En el framework instalado, `Builder::getConnection()` declara `ConnectionInterface` y la implementación concreta `Connection` define `getDriverName()`. [Revisión:1](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision5/revision-1.md:1) · [Builder.php:4834](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4834) · [Connection.php:1575](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Connection.php:1575) · [composer.lock:3222](/home/cesar/ai-worktrees/hefesto-req-portal/composer.lock:3222)
- La revisión registra el focalizado de SQLite como `2 warnings` con 18 aserciones y los verdes de la tarea 2 fuera de orden. El reporte trunca `file_get_contents`. Laravel intenta primero el archivo de `APP_ENV` si existe, y Dotenv usa `@file_get_contents` para cargarlo. La próxima corrida seleccionará un archivo de pruebas vacío creado para el proceso y exigirá el detalle y el fallo de Pest ante cualquier advertencia restante. El origen exacto de la advertencia histórica queda sin confirmar hasta esa corrida. [Revisión:3](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision5/revision-1.md:3) · [LoadEnvironmentVariables.php:49](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadEnvironmentVariables.php:49) · [Reader.php:70](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/vlucas/phpdotenv/src/Store/File/Reader.php:70)
- El cast, la lista por tenant, el endpoint, el selector, la paginación y la propagación del 401 ya existen. El 401 del formulario nuevo se prueba con el cliente HTTP real y un doble de `fetch`. [RequerimientoClarificacion.php:48](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Models/RequerimientoClarificacion.php:48) · [ReposPermitidos.php:56](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/GitHub/ReposPermitidos.php:56) · [SistemasController.php:18](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Http/Portal/SistemasController.php:18) · [api.ts:176](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/lib/api.ts:176) · [Asistente.tsx:129](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:129) · [sesion.test.tsx:65](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/tests/sesion.test.tsx:65)
- El anexo acredita `MERGED` y cabeza `daed1d40` para el PR #197. La última referencia remota disponible localmente también es `daed1d40`, que diverge de `dd2c218d`. La consulta de GitHub de esta sesión no devolvió datos del PR. El arquitecto debe reconfirmar el estado antes de publicar el sucesor. Los workflows de CI y Generador corren para PRs hacia `main` y `develop`. [Anexo:57](/home/cesar/ai-worktrees/hefesto-req-portal/.superpowers/minimax/req-portal-defectos-r2-revision5/anexo-cierre-ronda5.md:57) · [ci.yml:14](/home/cesar/ai-worktrees/hefesto-req-portal/.github/workflows/ci.yml:14) · [generador.yml:9](/home/cesar/ai-worktrees/hefesto-req-portal/.github/workflows/generador.yml:9)

## Patrones de diseño (Refactoring Guru)

**No**. El diagnóstico de `claude-arquitecto.sh patron strategy` fija el umbral en tres ramas, y este método elige entre dos predicados SQL.

## Cambios al plan

- **Se requieren cuatro commits acumulados desde `5bb5be72`.** El HEAD observado ya contiene tres. Corregirlo y conservar sus SHA exige un cuarto commit. Se mantienen las dos rutas PHP para el commit nuevo, las cinco rutas acumuladas, los once commits históricos y el límite estricto de 20.000 bytes.
- **El CI se acredita en un PR sucesor de #197, en `feature/req-portal-recifrado`.** El PR fusionado tiene su cabeza histórica y actualizar la rama remota anterior al SHA de entrega requeriría sobrescribir una historia divergente. El sucesor conserva la igualdad exacta entre cabeza del PR, referencia remota y SHA certificado. El marcador de éxito pasa a `CI_PR_SUCESOR_197_OK`. La publicación corresponde al arquitecto autorizado.
- La evidencia será nueva. Las tareas cumplidas conservan sus contratos, pruebas completas existentes y conteos. El rojo histórico del 401 se conserva en la evidencia anterior y se vuelve a ejecutar el verde focalizado.

### Preparación común

Ejecutar desde la raíz, en Bash, con las dependencias del repo y del portal ya instaladas. Usar una sesión para la implementación y la secuencia local. `M`, `P` y `T` son rutas relativas desde la raíz.

```bash
set -euo pipefail
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision6
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=dd2c218df6b10bf6acdaa18cd2e384af19b12230
export ARQ_ROJO=c1a91cf88c82457401a97735654bb007908dbd9b
export M=presets/modulos/requerimientos
export P="$M/portal"
export T=tests/Generador/Modulos/Requerimientos
export ARQ_COMANDO="$M/src/Consola/CifrarRespuestas.php"
export ARQ_PRUEBA="$T/Portal/CifrarRespuestasTest.php"
export ARQ_PHP=/usr/bin/php8.5
export ARQ_PG_BIN="${ARQ_PG_BIN:-/usr/lib/postgresql/17/bin}"
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r6.XXXXXX)"
export EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
export ESPEJO="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"

test "$(git branch --show-current)" = feature/req-portal
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test -f "$S/verificar.sh"
test ! -e "$EVIDENCIA"
test ! -e "$ESPEJO"
git check-ignore "$EVIDENCIA"
test ! -e .env.testing && test ! -L .env.testing
test ! -e bootstrap/cache/config.php
"$ARQ_PHP" -r 'exit(PHP_MAJOR_VERSION === 8 && PHP_MINOR_VERSION === 5 && extension_loaded("pdo_sqlite") && extension_loaded("pdo_pgsql") ? 0 : 2);'

pest_aislado() (
    set -euo pipefail
    test ! -e .env.testing && test ! -L .env.testing
    (umask 077; set -C; : > .env.testing)
    trap 'rm -- .env.testing' EXIT
    env -u APP_KEY -u APP_PREVIOUS_KEYS \
        APP_ENV=testing APP_CONFIG_CACHE="$ARQ_TMP/config-inexistente.php" \
        "$ARQ_PHP" ./vendor/bin/pest --colors=never --display-warnings \
        --fail-on-warning --do-not-cache-result "$@"
)
sqlite_pest() {
    ARQ_RECIFRADO_PG=0 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: \
        pest_aislado "$@"
}
export -f pest_aislado sqlite_pest

verde() {
    bash "$S/verificar.sh" "$SLUG" "$1" \
        $'set -euo pipefail\ntest "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"\n'"$2"\
        $'\ntest "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"\ntest -z "$(git status --porcelain=v1 --untracked-files=all)"'
}
```

El archivo vacío se crea exclusivamente durante el proceso Pest y se elimina al salir. Si la ruta ya existe, usar un checkout de pruebas preparado del mismo SHA, sin copiar archivos de entorno del checkout original.

Primero ejecutar la fase de implementación de la tarea 2. Después definir las funciones `t1` a `t7` de las secciones siguientes y ejecutar **una sola vez** el bloque de secuencia incluido después de la tarea 7.

## Tarea 1: conservar el cifrado de `respuesta` con `CifradoCast`

**Archivos a crear o modificar:** ninguno. Conservar `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y `'respuesta' => CifradoCast::class`.

**Pruebas completas:** los tres archivos existentes invocados aquí.

```bash
t1() {
    verde 1 'sqlite_pest "$T/Portal/ClarificacionCifradaTest.php" "$T/Portal/PortalAnalisisTest.php" "$T/Portal/PortalListadoTest.php"'
}
```

**Aceptación:** `exit=0` y cero fallos. La lectura recupera el original, el cifrado inválido produce `DecryptException` y el texto heredado sigue legible. API, vista previa, huella y conteo de pendientes conservan su comportamiento.

## Tarea 2: acreditar recifrado y rollback en PostgreSQL 17

**Modificar únicamente** `M/src/Consola/CifrarRespuestas.php` y `T/Portal/CifrarRespuestasTest.php`. Crear cero archivos versionados. Conservar el registro del comando, el README, la firma de Artisan, los lotes de 500, las simulaciones, la transacción de reversión y los mensajes reservados.

### 2.1. Provisionar antes de iniciar TDD

Usar un runner Ubuntu autorizado con el repositorio oficial PGDG habilitado. Si faltan los binarios, el administrador del runner instala `postgresql-17` con `sudo apt-get install -y postgresql-17`. Usar el PHP 8.5 de la preparación. Este paso es previo a cualquier registro rojo o verde. Si el runner actual no puede provisionarse, ejecutar la secuencia completa en uno que cumpla el siguiente preflight. [Paquetes oficiales de PostgreSQL para Ubuntu](https://www.postgresql.org/download/linux/ubuntu/)

```bash
for bin in initdb pg_ctl postgres createdb psql; do
    test -x "$ARQ_PG_BIN/$bin"
done
"$ARQ_PG_BIN/postgres" --version | grep -E '^postgres \(PostgreSQL\) 17\.'
test "$(id -u)" -ne 0
"$ARQ_PHP" -r 'exit(extension_loaded("pdo_pgsql") ? 0 : 2);'
```

### 2.2. Sustituir el arnés y registrar el rojo

En `T/Portal/CifrarRespuestasTest.php` añadir `use Illuminate\Encryption\Encrypter;`. Mantener los imports de `Arranque` y `RequerimientosServiceProvider` ya presentes. Sustituir **solo** el `beforeEach` completo por el siguiente. La tabla temporal usa el PDO de cada aplicación de prueba. Laravel destruye esa aplicación al terminar el caso. La reversión usa la transacción propia del comando.

```php
beforeEach(function (): void {
    if (getenv('ARQ_RECIFRADO_PG') === '1') {
        expect(DB::connection()->getPdo()->getAttribute(PDO::ATTR_DRIVER_NAME))->toBe('pgsql');
        Arranque::registrarAutoload();
        Crypt::swap(new Encrypter(random_bytes(32), 'AES-256-CBC'));
        app()->register(RequerimientosServiceProvider::class);
        DB::statement('CREATE TEMP TABLE req_clarificaciones (id BIGINT PRIMARY KEY, respuesta TEXT, respondido_en TIMESTAMP)');
        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
    }

    foreach (['claro' => EN_CLARO, 'cifrada' => Crypt::encryptString('ya cifrada'), 'nula' => null, 'vacia' => ''] as $tipo => $respuesta) {
        DB::table('req_clarificaciones')->updateOrInsert(['id' => $this->ids[$tipo]], ['respuesta' => $respuesta]);
    }

    $this->cruda = fn (string $k): ?string => DB::table('req_clarificaciones')->where('id', $this->ids[$k])->value('respuesta');
    $this->todas = fn (): array => DB::table('req_clarificaciones')->orderBy('id')->pluck('respuesta', 'id')->all();
    $this->cifradaCruda = (string) ($this->cruda)('cifrada');
    $this->tenant = null;
});
```

**Pruebas TDD completas.** Reutilizar los nueve casos existentes, incluidos los dos datasets de cifrado inválido. El comando siguiente recupera los cuerpos completos fijados al SHA de entrada y comprueba que se conservaron byte a byte. El focalizado ejecuta los dos casos de escritura y los dos de edición intercalada. En la reversión con conflicto, el caso comprueba el descifrado de la primera fila dentro de la transacción y el estado completo luego del rollback.

```bash
diff -u \
    <(git show "$ARQ_ENTRADA:$ARQ_PRUEBA" | sed -n '/^it(/,$p') \
    <(sed -n '/^it(/,$p' "$ARQ_PRUEBA")
```

Definir un solo comando PostgreSQL para reutilizarlo en el rojo y el verde. Crea un clúster desechable UTF-8 con socket privado, autenticación local `peer` y escucha TCP deshabilitada. La comprobación de versión consulta al servidor que ejecutará Pest. [Funciones binarias de PostgreSQL 17](https://www.postgresql.org/docs/17/functions-binarystring.html)

```bash
ARQ_CMD_PG=$(cat <<'BASH'
set -euo pipefail
pg=$(mktemp -d "$ARQ_TMP/pg.XXXXXX")
"$ARQ_PG_BIN/initdb" -D "$pg/data" --no-locale --encoding=UTF8 \
    --auth-local=peer --auth-host=trust >"$pg/init.log" 2>&1
trap '"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -m fast -w stop >"$pg/stop.log" 2>&1 || true' EXIT
"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -l "$pg/server.log" \
    -o "-h \"\" -k $pg -p 55432" -w start
export PGHOST="$pg" PGPORT=55432 PGUSER="$(id -un)" PGPASSFILE=/dev/null
"$ARQ_PG_BIN/createdb" -w sistema_test
version=$("$ARQ_PG_BIN/psql" -wAtX -d sistema_test -c 'SHOW server_version_num')
[[ "$version" =~ ^17[0-9]{4}$ ]]
printf "POSTGRESQL_SERVER_VERSION_NUM=%s\n" "$version"
ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_URL= DB_HOST="$pg" DB_PORT=55432 \
    DB_DATABASE=sistema_test DB_USERNAME="$PGUSER" DB_PASSWORD= DB_SOCKET= \
    pest_aislado "$ARQ_PRUEBA" \
    --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
BASH
)

(
    set -euo pipefail
    git diff --quiet -- "$ARQ_COMANDO"
    trap 'git restore --source="$ARQ_ENTRADA" --worktree -- "$ARQ_COMANDO"' EXIT
    git restore --source="$ARQ_ROJO" --worktree -- "$ARQ_COMANDO"
    test "$(git hash-object "$ARQ_COMANDO")" = "$(git rev-parse "$ARQ_ROJO:$ARQ_COMANDO")"
    grep -Fq 'HEX(respuesta) = HEX(?)' "$ARQ_COMANDO"
    if grep -Fq 'convert_to(respuesta' "$ARQ_COMANDO"; then exit 1; fi

    bash "$S/verificar.sh" "$SLUG" 2 --rojo "$ARQ_CMD_PG" | tee "$ARQ_TMP/rojo-pg"
    grep -Ex 'POSTGRESQL_SERVER_VERSION_NUM=17[0-9]{4}' "$ARQ_TMP/rojo-pg"
    grep -Eq 'Tests:[[:space:]]+4 failed([[:space:]]|$)' "$ARQ_TMP/rojo-pg"
    test "$(tail -n 1 "$ARQ_TMP/rojo-pg")" = '### VERIFICAR fin tarea=2 rojo=1 exit=1'
)
git diff --quiet -- "$ARQ_COMANDO"
```

**Salida roja exigida:** versión de servidor `17xxxx`, los cuatro casos fallan en las expectativas del comando y el pie es `rojo=1 exit=1`. Revisar los cuatro fallos antes de seguir. Una excepción de conexión, un error al crear el fixture o un fallo de arranque invalida el rojo, aunque `verificar.sh --rojo` devuelva cero.

### 2.3. Aplicar la corrección y sellar el commit

Mantener el import `Illuminate\Database\Connection`. Sustituir el método y su PHPDoc por este fragmento exacto. El `assert` documenta el tipo concreto para el análisis estático, y la selección se hace sobre el objeto que ejecuta el `UPDATE`.

```php
/** Compara bytes y conserva cualquier edición posterior a la lectura. */
private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
{
    $consulta = DB::table('req_clarificaciones');
    assert($consulta->getConnection() instanceof Connection);
    $predicado = $consulta->getConnection()->getDriverName() === 'pgsql'
        ? "convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')"
        : 'HEX(respuesta) = HEX(?)';

    return $consulta->where('id', $id)
        ->whereRaw($predicado, [$esperada])
        ->update(['respuesta' => $nueva]) === 1;
}
```

En `revertir()`, quitar únicamente las dos líneas de comentario que empiezan por `// No debería pasar` y `// ilegible se informa`. Conservar la rama `$claro === null` completa. El arnés compacto, el PHPDoc breve y esta supresión reducen el parche acumulado. La guarda usa el tamaño real calculado por Git.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
git diff --cached --quiet
diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA") <(git diff --name-only)
git status --short
"$ARQ_PHP" vendor/bin/pint --dirty --format agent
grep -Fq "\$predicado = \$consulta->getConnection()->getDriverName() === '\''pgsql'\''" "$ARQ_COMANDO"
if grep -Fq "DB::getDriverName(" "$ARQ_COMANDO"; then exit 1; fi
diff -u <(git show "$ARQ_ENTRADA:$ARQ_PRUEBA" | sed -n "/^it(/,\$p") \
        <(sed -n "/^it(/,\$p" "$ARQ_PRUEBA")
git diff --check "$ARQ_BASE"
bytes=$(git diff --binary "$ARQ_BASE" | wc -c)
printf "Parche acumulado antes del commit: %s bytes\n" "$bytes"
test "$bytes" -lt 20000
'
git add -- "$ARQ_COMANDO" "$ARQ_PRUEBA"
git diff --cached --check
git commit -m 'fix(requerimientos): usa la conexión del update en el recifrado'
export ARQ_ENTREGA="$(git rev-parse HEAD)"
```

**Salida esperada:** dos rutas PHP modificadas antes del commit, Pint exitoso, cuerpos idénticos, parche inferior a 20.000 bytes y `exit=0`.

### 2.4. Definir los tres verdes de la tarea

```bash
t2() {
    verde 2 'sqlite_pest "$ARQ_PRUEBA" "$T/Portal/ClarificacionCifradaTest.php"'
    verde 2 '
        sqlite_pest "$ARQ_PRUEBA" --filter='\''una edición intercalada'\'' | tee "$ARQ_TMP/verde-sqlite-focal"
        grep -Eq "Tests:[[:space:]]+2 passed[[:space:]]+\(18 assertions\)" "$ARQ_TMP/verde-sqlite-focal"
    '
    verde 2 "(
$ARQ_CMD_PG
) | tee \"\$ARQ_TMP/verde-pg\"
grep -Ex 'POSTGRESQL_SERVER_VERSION_NUM=17[0-9]{4}' \"\$ARQ_TMP/verde-pg\"
grep -Eq 'Tests:[[:space:]]+4 passed([[:space:]]|$)' \"\$ARQ_TMP/verde-pg\""
}
```

**Aceptación:** tres pies `exit=0` consecutivos. El amplio incluye los nueve casos de recifrado y los dos de cifrado de clarificaciones. El focalizado aprueba exactamente dos con 18 aserciones y cero advertencias. PostgreSQL 17 aprueba los cuatro casos de escritura y conflicto, incluido el rollback. Se conservan las simulaciones sin escrituras y la reserva del cuerpo, el cifrado, los bindings y las excepciones. Si el focalizado sigue avisando, guardar el detalle de `--display-warnings`, corregir la causa en el runner y reiniciar la secuencia con evidencia nueva.

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Archivos a crear o modificar:** ninguno. Conservar `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md` y `T/Soporte/EscenarioGitHub.php`.

`REQUERIMIENTOS_GITHUB_REPOS` conserva `tenant:sistema=owner/repo`, tenant `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y sistema `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida por par. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` usan el tenant del requerimiento. `contiene(string $fullName): ?RepoGitHub` conserva el alcance para webhook y sincronizador.

**Pruebas completas:** los diez archivos existentes.

```bash
t3() {
    verde 3 'sqlite_pest "$T"/{ReposPorTenant,GitHubCliente,GitHubBridge,SincronizarTrazas,WebhookGitHub,RamaOcupadaJob,AnonimizacionGitHub,PuenteEspecificacionLarga,SincronizarBase,SincronizarLote}Test.php'
}
```

**Aceptación:** `exit=0` y cero fallos. Pasan el aislamiento por tenant, la exclusión del formato anterior y de `nuevo_modulo`, la rama tomada por otro tenant, el 423 y la liberación del candado ante fallo de GitHub.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino`

**Archivos a crear o modificar:** ninguno. Conservar `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md` y `T/Portal/ArranquePortal.php`.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` mantiene `Gate::authorize('create', Requerimiento::class)` y la ruta nombrada `sistemas`. `data` expone `slug` y `etiqueta`. El `store` deriva `Rule::in($permitidos)` del mismo tenant. OpenAPI conserva `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$`.

**Pruebas completas:** los seis archivos Pest y `P/tests/drift.test.mjs`.

```bash
t4() {
    verde 4 'sqlite_pest "$T"/Portal/{PortalSistemas,PortalRequerimientos,PortalAnalisis,PortalCsrf,PortalListado,ContratoOpenApi}Test.php'
    verde 4 'cd "$P" && npm run api:check && node --test tests/drift.test.mjs'
}
```

**Aceptación:** ambos bloques salen 0. Cero fallos en Pest y Node, tipos sincronizados y cuerpos reales de vista previa y comprobante válidos. El cliente elige destinos propios y `nuevo_modulo` cuando corresponda. La respuesta omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de datos personales

**Archivos a crear o modificar:** ninguno. Conservar `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx` y los tres archivos Vitest del comando.

`sistemas(): Promise<SistemaDestino[]>` usa `GET /sistemas`. El selector muestra etiquetas, envía slugs y conserva la opción vacía, el estado de carga, el foco al primer error y el aviso de privacidad.

**Pruebas completas:** los archivos del comando, incluido el caso 500.

```bash
t5() {
    verde 5 'cd "$P" && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
    verde 5 'rc=0; grep -rniE "vecino|municipal" "$P/src" || rc=$?; test "$rc" -eq 1'
}
```

**Aceptación:** ambos salen 0, tres archivos Vitest y 20 pruebas aprobadas, TypeScript sin errores y cero coincidencias. El 500 muestra «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y bloquea el envío.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos a crear o modificar:** ninguno. Conservar `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/seguimiento.test.tsx` y los archivos de prueba del comando.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. El componente usa `meta.last_page` mediante `ultimaPagina`, carga la página pedida y conserva el seguimiento.

**Pruebas completas:** los seis archivos existentes invocados.

```bash
t6() {
    verde 6 'cd "$P" && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
    verde 6 'sqlite_pest "$T"/Portal/{PortalPaginacion,PortalListado,ContratoOpenApi}Test.php'
}
```

**Aceptación:** ambos salen 0, tres archivos Vitest, 16 pruebas aprobadas y TypeScript sin errores. Pest acredita dos páginas y la exclusión de registros ajenos del resultado y del conteo.

## Tarea 7: acreditar el ingreso al vencer la sesión en el formulario nuevo

**Archivos a crear o modificar:** ninguno. Conservar `P/src/components/pasos/{PasoDescribir,PasoAprobar}.tsx`, `P/src/components/Asistente.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `M/README.md` y los tres archivos Vitest.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, `alVencerSesion={fallar}`, `urlDeInicioDeSesion()`, la regex `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, la ruta por defecto `/login`, la validación de `loginDeBuild`, `<meta name="hefesto-login" content={login} />`, `role="status"`, `aria-live="polite"` y el aviso de copia manual.

**Prueba TDD completa existente**, fijada en `c1a91cf8`, que debe conservarse:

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
t7() {
    verde 7 'cd "$P" && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
    verde 7 'rc=0; grep -rn "\"/login\"\|href=\"/login\"" "$P/src/components" || rc=$?; test "$rc" -eq 1'
    verde 7 'cd "$P" && npx vitest run tests/sesion.test.tsx -t '\''ofrece el ingreso configurado si GET sistemas responde 401'\'''
}
```

**Aceptación:** tres pies `exit=0`. La suite amplia aprueba 32 pruebas en tres archivos, TypeScript queda sin errores, `grep` produce cero coincidencias y el focalizado aprueba una prueba. Sin `codigo`, el 401 muestra el ingreso configurado. Pasan los casos de copia, ruta inválida, `loginDeBuild` y layout.

### Secuencia única de certificación y verdes

Pegar y ejecutar como un solo bloque. `set -e` detiene la secuencia en el primer bloque fallido. Si falla, conservar el intento íntegro, resolver la causa y empezar la evidencia con un slug nuevo desde la certificación inicial. Si cambia el SHA o se pierde el entorno de TDD, repetir la fase que corresponda antes de certificar.

```bash
(
    set -euo pipefail
    verde final '
        test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
        test -z "$(git status --porcelain=v1 --untracked-files=all)"
        printf "SHA inicial %s\nÁrbol inicial limpio\n" "$ARQ_ENTREGA"
        "$ARQ_PHP" -r '\''require "vendor/autoload.php"; printf("PHP %s\nLaravel instalado %s\n", PHP_VERSION, Illuminate\Foundation\Application::VERSION);'\''
    '
    t1
    t2
    t3
    t4
    t5
    t6
    t7

    awk '
        /^SHA inicial / {certificado=1}
        certificado && /^### VERIFICAR fin / {
            if ($5 != "rojo=0" || $6 != "exit=0") exit 1
            sub(/^tarea=/, "", $4)
            print $4
        }
    ' "$EVIDENCIA" > "$ARQ_TMP/orden"
    diff -u \
        <(printf '%s\n' final 1 2 2 2 3 4 4 5 5 6 6 7 7 7) \
        "$ARQ_TMP/orden"
    cmp -s "$EVIDENCIA" "$ESPEJO"
)
```

La salida incluye `SHA inicial <SHA de 40 caracteres>`, `Árbol inicial limpio` y el pie inicial `tarea=final rojo=0 exit=0`. El inventario de pies exige los tres resultados de la tarea 2 antes de la primera ejecución de la tarea 3.

## Tarea 8: acreditar los parches, escáneres y CI del SHA certificado

**Archivos a crear o modificar:** cero versionados. `verificar.sh` añade bloques en `EVIDENCIA` y `ESPEJO`. Parches, inventarios y copia para escaneo se crean en `ARQ_TMP`.

### 8.1. Generar y comprobar ambos parches

```bash
verde 8 '
    test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
    test "$(git rev-list --count 3b25cf94..81d511f6)" -eq 11
    test "$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")" -eq 4
    for sha in b3621b81 c1a91cf8 "$ARQ_ENTRADA"; do
        git merge-base --is-ancestor "$sha" "$ARQ_ENTREGA"
    done
    git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
    git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
    test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
    diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA" | LC_ALL=C sort) \
        <(git diff --no-renames --name-only "$ARQ_ENTRADA" "$ARQ_ENTREGA" | LC_ALL=C sort)
    diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA" \
        "$P/src/components/Asistente.tsx" "$P/src/components/pasos/PasoDescribir.tsx" \
        "$P/tests/sesion.test.tsx" | LC_ALL=C sort) <(LC_ALL=C sort "$ARQ_TMP/ronda.txt")
    git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
    git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
    wc -c "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
    test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
    git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
    git log --reverse --format="%h %s" 3b25cf94..81d511f6
    git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
    git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
'
```

**Aceptación:** `exit=0`, ambos parches entregados, tamaños impresos, 11 commits históricos, cuatro acumulados, dos rutas del nuevo commit y cinco acumuladas. El acumulado pasa el límite estricto. Los commits independientes quedan identificados fuera de ambos parches.

### 8.2. Verificar la copia y escanear

```bash
verde final '
    LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
    mapfile -t archivos < "$ARQ_TMP/escaneo.txt"
    test "${#archivos[@]}" -eq 39
    for ruta in "${archivos[@]}"; do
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
    git archive "$ARQ_ENTREGA" -- "${archivos[@]}" | tar -xf - -C "$arbol"
    for ruta in "${archivos[@]}"; do
        test -f "$arbol/$ruta"
        test ! -L "$arbol/$ruta"
        test "$(git hash-object --no-filters "$arbol/$ruta")" = "$(git rev-parse "$ARQ_ENTREGA:$ruta")"
    done
    grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" |
        grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
    test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
    printf "SHA %s\n" "$ARQ_ENTREGA"
    cat "$ARQ_TMP/escaneo.txt" "$ARQ_TMP/patrones.txt"
'
verde final '
    red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" |
        jq -e "select(.archivos_analizados == 39 and .altos == 0) | {alcance,archivos_analizados,altos,medios}"
'
verde final '
    SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" \
        universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" |
        jq -e "select(.archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0) | {alcance,archivos_analizados,semgrep,por_severidad,no_analizados}"
'
verde final 'printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación:** cuatro pies `exit=0`. El inventario acredita los objetos de los 39 archivos. Seguridad analiza 39 y reporta cero altos. Patrones analiza 16 con Semgrep, `no_analizados: []` y cero altos. El último bloque registra el mismo SHA con árbol limpio.

### 8.3. Cerrar el CI del sucesor del PR #197

El arquitecto autorizado recupera `ARQ_ENTREGA` de la única línea `SHA inicial` de la evidencia. Reutiliza el mismo registro, su espejo y las definiciones de la preparación. La publicación y la apertura del sucesor requieren su sesión autorizada. Ante falta de acceso, estado histórico inesperado, conflicto de rama o fallo de CI, registrar el paso pendiente con `verificar.sh` y salida 1.

Primero consultar #197, conservar su rama base y publicar el SHA certificado en la rama sucesora. Reusar un PR sucesor abierto solo si su cabeza y su base coinciden. [GitHub sobre ramas tras un merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)

```bash
export ARQ_REPO=Hefesto-spa/hefesto-scaffold
export ARQ_URL="https://github.com/$ARQ_REPO.git"
export ARQ_RAMA_CI=feature/req-portal-recifrado
export ARQ_ENTREGA="$(awk '/^SHA inicial / {print $3}' "$EVIDENCIA")"
[[ "$ARQ_ENTREGA" =~ ^[0-9a-f]{40}$ ]]
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"

gh pr view 197 -R "$ARQ_REPO" --json number,state,headRefOid,baseRefName > "$ARQ_TMP/pr-197.json"
jq -e '.number == 197 and .state == "MERGED" and
    .headRefOid == "daed1d40080d0adbac31d61a6a2dbfa96c543455" and
    (.baseRefName == "develop" or .baseRefName == "main")' "$ARQ_TMP/pr-197.json"
export ARQ_BASE_PR="$(jq -r .baseRefName "$ARQ_TMP/pr-197.json")"

ref="refs/heads/$ARQ_RAMA_CI"
actual="$(git ls-remote --refs "$ARQ_URL" "$ref")"
esperada="$(printf '%s\t%s' "$ARQ_ENTREGA" "$ref")"
if [[ -z "$actual" ]]; then
    git push "$ARQ_URL" "$ARQ_ENTREGA:$ref"
else
    test "$actual" = "$esperada"
fi

gh pr list -R "$ARQ_REPO" --state open --head "$ARQ_RAMA_CI" \
    --json number,headRefOid,baseRefName > "$ARQ_TMP/pr-sucesor-lista.json"
if jq -e 'length == 0' "$ARQ_TMP/pr-sucesor-lista.json" >/dev/null; then
    gh pr create -R "$ARQ_REPO" --base "$ARQ_BASE_PR" --head "$ARQ_RAMA_CI" \
        --title 'Acredita el recifrado de respuestas en PostgreSQL 17' \
        --body 'Seguimiento del PR #197. La cabeza de este PR es el SHA certificado para las verificaciones de recifrado y portal.'
fi
export ARQ_PR_CI="$(gh pr view "$ARQ_RAMA_CI" -R "$ARQ_REPO" --json number --jq .number)"
[[ "$ARQ_PR_CI" =~ ^[0-9]+$ ]]
test "$ARQ_PR_CI" -ne 197
```

Esperar a que aparezcan checks en el sucesor. Si siguen pendientes, usar `gh pr checks "$ARQ_PR_CI" -R "$ARQ_REPO" --watch --interval 30 --fail-fast`. Registrar el cierre con el bloque siguiente. La lista vacía, un check fallido o un SHA distinto hacen fallar la verificación. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
verde final '
    test "$(awk "/^SHA inicial / {print \$3}" "$EVIDENCIA")" = "$ARQ_ENTREGA"
    verificar_remoto() {
        gh pr view "$ARQ_PR_CI" -R "$ARQ_REPO" \
            --json number,state,headRefName,headRefOid,baseRefName,isCrossRepository |
            jq -e --arg sha "$ARQ_ENTREGA" --arg rama "$ARQ_RAMA_CI" --arg base "$ARQ_BASE_PR" \
                ".number != 197 and .state == \"OPEN\" and .headRefOid == \$sha and
                 .headRefName == \$rama and .baseRefName == \$base and .isCrossRepository == false" >/dev/null
        ref="refs/heads/$ARQ_RAMA_CI"
        test "$(git ls-remote --refs "$ARQ_URL" "$ref")" = "$(printf "%s\t%s" "$ARQ_ENTREGA" "$ref")"
    }
    verificar_remoto
    cat "$ARQ_TMP/pr-197.json"
    gh pr checks "$ARQ_PR_CI" -R "$ARQ_REPO" --json name,bucket,workflow > "$ARQ_TMP/checks.json"
    jq -e "select(length > 0 and all(.[]; .bucket == \"pass\" or .bucket == \"skipping\"))" "$ARQ_TMP/checks.json"
    verificar_remoto
    test -z "$(git status --porcelain=v1 --untracked-files=all)"
    printf "CI_PR_SUCESOR_197_OK PR=%s REF=%s SHA=%s\n" "$ARQ_PR_CI" "$ARQ_RAMA_CI" "$ARQ_ENTREGA"
'
test "$(tail -n 1 "$EVIDENCIA")" = '### VERIFICAR fin tarea=final rojo=0 exit=0'
cmp -s "$EVIDENCIA" "$ESPEJO"
```

**Aceptación:** #197 consta como fusionado en su SHA histórico y el sucesor consta abierto. Su cabeza y su referencia remota coinciden antes y después de consultar los checks con el SHA certificado. La lista es no vacía y todos sus checks están en `pass` o `skipping`. El árbol local está limpio, aparece el marcador de éxito con el número real, el pie es `exit=0` y el espejo es idéntico.

## Fuera de alcance

- Reimplementar las tareas cumplidas, borrar pruebas o reescribir commits. Cambiar hooks, migraciones, dependencias, workflows, edición de clarificaciones, ARCOP, guards, Inertia o automatizar el recifrado.
- Cambiar `base.txt`, los scripts del arquitecto o la evidencia previa. Editar a mano la evidencia nueva o su espejo. Leer, copiar o modificar credenciales, llaves, archivos de entorno existentes o archivos SOPS descifrados.
- Docker, ajustes a `CARGA_MAX_*`, anidar `carga-segura`, ejecutar suites completas locales, PHPStan completo, build local del portal o agregar jobs.
- Publicación por el constructor, force-push, actualización de la rama remota histórica, merge y tags.

PLAN_LISTO
## Diagnóstico

- La revisión se hizo sobre `add412b7`. Durante la inspección, la rama local pasó a `dd2c218df6b10bf6acdaa18cd2e384af19b12230`. Al terminar la lectura, el árbol estaba limpio y el padre de `dd2c218d` era `c1a91cf8`. El nuevo commit toma la conexión del constructor, pero conserva un fallback a `DB::getDriverName()`. Ambos modos ya comparten el `UPDATE` condicional. El parche acumulado mide **21.587 bytes** en el HEAD observado y **21.052 bytes** en el SHA revisado. [CifrarRespuestas.php:49](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:49) · [Revisión:1](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision5/revision-1.md:1)
- Los dos intentos de PostgreSQL de la revisión terminaron antes de Pest. El `php` por defecto es 8.4 y carece de `pdo_pgsql`. **`/usr/bin/php8.5` es 8.5.13 y carga `pdo_pgsql` y `pdo_sqlite`**. Quedan por provisionar los binarios del servidor 17. El framework instalado es Laravel 13.42.0, el lock fija 13.46.0 y Pest instalado es 4.7.8. En el framework instalado, `Builder::getConnection()` declara `ConnectionInterface` y la implementación concreta `Connection` define `getDriverName()`. [Revisión:1](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision5/revision-1.md:1) · [Builder.php:4834](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4834) · [Connection.php:1575](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Connection.php:1575) · [composer.lock:3222](/home/cesar/ai-worktrees/hefesto-req-portal/composer.lock:3222)
- La revisión registra el focalizado de SQLite como `2 warnings` con 18 aserciones y los verdes de la tarea 2 fuera de orden. El reporte trunca `file_get_contents`. Laravel intenta primero el archivo de `APP_ENV` si existe, y Dotenv usa `@file_get_contents` para cargarlo. La próxima corrida seleccionará un archivo de pruebas vacío creado para el proceso y exigirá el detalle y el fallo de Pest ante cualquier advertencia restante. El origen exacto de la advertencia histórica queda sin confirmar hasta esa corrida. [Revisión:3](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision5/revision-1.md:3) · [LoadEnvironmentVariables.php:49](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadEnvironmentVariables.php:49) · [Reader.php:70](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/vlucas/phpdotenv/src/Store/File/Reader.php:70)
- El cast, la lista por tenant, el endpoint, el selector, la paginación y la propagación del 401 ya existen. El 401 del formulario nuevo se prueba con el cliente HTTP real y un doble de `fetch`. [RequerimientoClarificacion.php:48](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Models/RequerimientoClarificacion.php:48) · [ReposPermitidos.php:56](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/GitHub/ReposPermitidos.php:56) · [SistemasController.php:18](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Http/Portal/SistemasController.php:18) · [api.ts:176](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/lib/api.ts:176) · [Asistente.tsx:129](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:129) · [sesion.test.tsx:65](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/tests/sesion.test.tsx:65)
- El anexo acredita `MERGED` y cabeza `daed1d40` para el PR #197. La última referencia remota disponible localmente también es `daed1d40`, que diverge de `dd2c218d`. La consulta de GitHub de esta sesión no devolvió datos del PR. El arquitecto debe reconfirmar el estado antes de publicar el sucesor. Los workflows de CI y Generador corren para PRs hacia `main` y `develop`. [Anexo:57](/home/cesar/ai-worktrees/hefesto-req-portal/.superpowers/minimax/req-portal-defectos-r2-revision5/anexo-cierre-ronda5.md:57) · [ci.yml:14](/home/cesar/ai-worktrees/hefesto-req-portal/.github/workflows/ci.yml:14) · [generador.yml:9](/home/cesar/ai-worktrees/hefesto-req-portal/.github/workflows/generador.yml:9)

## Patrones de diseño (Refactoring Guru)

**No**. El diagnóstico de `claude-arquitecto.sh patron strategy` fija el umbral en tres ramas, y este método elige entre dos predicados SQL.

## Cambios al plan

- **Se requieren cuatro commits acumulados desde `5bb5be72`.** El HEAD observado ya contiene tres. Corregirlo y conservar sus SHA exige un cuarto commit. Se mantienen las dos rutas PHP para el commit nuevo, las cinco rutas acumuladas, los once commits históricos y el límite estricto de 20.000 bytes.
- **El CI se acredita en un PR sucesor de #197, en `feature/req-portal-recifrado`.** El PR fusionado tiene su cabeza histórica y actualizar la rama remota anterior al SHA de entrega requeriría sobrescribir una historia divergente. El sucesor conserva la igualdad exacta entre cabeza del PR, referencia remota y SHA certificado. El marcador de éxito pasa a `CI_PR_SUCESOR_197_OK`. La publicación corresponde al arquitecto autorizado.
- La evidencia será nueva. Las tareas cumplidas conservan sus contratos, pruebas completas existentes y conteos. El rojo histórico del 401 se conserva en la evidencia anterior y se vuelve a ejecutar el verde focalizado.

### Preparación común

Ejecutar desde la raíz, en Bash, con las dependencias del repo y del portal ya instaladas. Usar una sesión para la implementación y la secuencia local. `M`, `P` y `T` son rutas relativas desde la raíz.

```bash
set -euo pipefail
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision6
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=dd2c218df6b10bf6acdaa18cd2e384af19b12230
export ARQ_ROJO=c1a91cf88c82457401a97735654bb007908dbd9b
export M=presets/modulos/requerimientos
export P="$M/portal"
export T=tests/Generador/Modulos/Requerimientos
export ARQ_COMANDO="$M/src/Consola/CifrarRespuestas.php"
export ARQ_PRUEBA="$T/Portal/CifrarRespuestasTest.php"
export ARQ_PHP=/usr/bin/php8.5
export ARQ_PG_BIN="${ARQ_PG_BIN:-/usr/lib/postgresql/17/bin}"
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r6.XXXXXX)"
export EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
export ESPEJO="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"

test "$(git branch --show-current)" = feature/req-portal
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test -f "$S/verificar.sh"
test ! -e "$EVIDENCIA"
test ! -e "$ESPEJO"
git check-ignore "$EVIDENCIA"
test ! -e .env.testing && test ! -L .env.testing
test ! -e bootstrap/cache/config.php
"$ARQ_PHP" -r 'exit(PHP_MAJOR_VERSION === 8 && PHP_MINOR_VERSION === 5 && extension_loaded("pdo_sqlite") && extension_loaded("pdo_pgsql") ? 0 : 2);'

pest_aislado() (
    set -euo pipefail
    test ! -e .env.testing && test ! -L .env.testing
    (umask 077; set -C; : > .env.testing)
    trap 'rm -- .env.testing' EXIT
    env -u APP_KEY -u APP_PREVIOUS_KEYS \
        APP_ENV=testing APP_CONFIG_CACHE="$ARQ_TMP/config-inexistente.php" \
        "$ARQ_PHP" ./vendor/bin/pest --colors=never --display-warnings \
        --fail-on-warning --do-not-cache-result "$@"
)
sqlite_pest() {
    ARQ_RECIFRADO_PG=0 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: \
        pest_aislado "$@"
}
export -f pest_aislado sqlite_pest

verde() {
    bash "$S/verificar.sh" "$SLUG" "$1" \
        $'set -euo pipefail\ntest "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"\n'"$2"\
        $'\ntest "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"\ntest -z "$(git status --porcelain=v1 --untracked-files=all)"'
}
```

El archivo vacío se crea exclusivamente durante el proceso Pest y se elimina al salir. Si la ruta ya existe, usar un checkout de pruebas preparado del mismo SHA, sin copiar archivos de entorno del checkout original.

Primero ejecutar la fase de implementación de la tarea 2. Después definir las funciones `t1` a `t7` de las secciones siguientes y ejecutar **una sola vez** el bloque de secuencia incluido después de la tarea 7.

## Tarea 1: conservar el cifrado de `respuesta` con `CifradoCast`

**Archivos a crear o modificar:** ninguno. Conservar `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y `'respuesta' => CifradoCast::class`.

**Pruebas completas:** los tres archivos existentes invocados aquí.

```bash
t1() {
    verde 1 'sqlite_pest "$T/Portal/ClarificacionCifradaTest.php" "$T/Portal/PortalAnalisisTest.php" "$T/Portal/PortalListadoTest.php"'
}
```

**Aceptación:** `exit=0` y cero fallos. La lectura recupera el original, el cifrado inválido produce `DecryptException` y el texto heredado sigue legible. API, vista previa, huella y conteo de pendientes conservan su comportamiento.

## Tarea 2: acreditar recifrado y rollback en PostgreSQL 17

**Modificar únicamente** `M/src/Consola/CifrarRespuestas.php` y `T/Portal/CifrarRespuestasTest.php`. Crear cero archivos versionados. Conservar el registro del comando, el README, la firma de Artisan, los lotes de 500, las simulaciones, la transacción de reversión y los mensajes reservados.

### 2.1. Provisionar antes de iniciar TDD

Usar un runner Ubuntu autorizado con el repositorio oficial PGDG habilitado. Si faltan los binarios, el administrador del runner instala `postgresql-17` con `sudo apt-get install -y postgresql-17`. Usar el PHP 8.5 de la preparación. Este paso es previo a cualquier registro rojo o verde. Si el runner actual no puede provisionarse, ejecutar la secuencia completa en uno que cumpla el siguiente preflight. [Paquetes oficiales de PostgreSQL para Ubuntu](https://www.postgresql.org/download/linux/ubuntu/)

```bash
for bin in initdb pg_ctl postgres createdb psql; do
    test -x "$ARQ_PG_BIN/$bin"
done
"$ARQ_PG_BIN/postgres" --version | grep -E '^postgres \(PostgreSQL\) 17\.'
test "$(id -u)" -ne 0
"$ARQ_PHP" -r 'exit(extension_loaded("pdo_pgsql") ? 0 : 2);'
```

### 2.2. Sustituir el arnés y registrar el rojo

En `T/Portal/CifrarRespuestasTest.php` añadir `use Illuminate\Encryption\Encrypter;`. Mantener los imports de `Arranque` y `RequerimientosServiceProvider` ya presentes. Sustituir **solo** el `beforeEach` completo por el siguiente. La tabla temporal usa el PDO de cada aplicación de prueba. Laravel destruye esa aplicación al terminar el caso. La reversión usa la transacción propia del comando.

```php
beforeEach(function (): void {
    if (getenv('ARQ_RECIFRADO_PG') === '1') {
        expect(DB::connection()->getPdo()->getAttribute(PDO::ATTR_DRIVER_NAME))->toBe('pgsql');
        Arranque::registrarAutoload();
        Crypt::swap(new Encrypter(random_bytes(32), 'AES-256-CBC'));
        app()->register(RequerimientosServiceProvider::class);
        DB::statement('CREATE TEMP TABLE req_clarificaciones (id BIGINT PRIMARY KEY, respuesta TEXT, respondido_en TIMESTAMP)');
        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
    }

    foreach (['claro' => EN_CLARO, 'cifrada' => Crypt::encryptString('ya cifrada'), 'nula' => null, 'vacia' => ''] as $tipo => $respuesta) {
        DB::table('req_clarificaciones')->updateOrInsert(['id' => $this->ids[$tipo]], ['respuesta' => $respuesta]);
    }

    $this->cruda = fn (string $k): ?string => DB::table('req_clarificaciones')->where('id', $this->ids[$k])->value('respuesta');
    $this->todas = fn (): array => DB::table('req_clarificaciones')->orderBy('id')->pluck('respuesta', 'id')->all();
    $this->cifradaCruda = (string) ($this->cruda)('cifrada');
    $this->tenant = null;
});
```

**Pruebas TDD completas.** Reutilizar los nueve casos existentes, incluidos los dos datasets de cifrado inválido. El comando siguiente recupera los cuerpos completos fijados al SHA de entrada y comprueba que se conservaron byte a byte. El focalizado ejecuta los dos casos de escritura y los dos de edición intercalada. En la reversión con conflicto, el caso comprueba el descifrado de la primera fila dentro de la transacción y el estado completo luego del rollback.

```bash
diff -u \
    <(git show "$ARQ_ENTRADA:$ARQ_PRUEBA" | sed -n '/^it(/,$p') \
    <(sed -n '/^it(/,$p' "$ARQ_PRUEBA")
```

Definir un solo comando PostgreSQL para reutilizarlo en el rojo y el verde. Crea un clúster desechable UTF-8 con socket privado, autenticación local `peer` y escucha TCP deshabilitada. La comprobación de versión consulta al servidor que ejecutará Pest. [Funciones binarias de PostgreSQL 17](https://www.postgresql.org/docs/17/functions-binarystring.html)

```bash
ARQ_CMD_PG=$(cat <<'BASH'
set -euo pipefail
pg=$(mktemp -d "$ARQ_TMP/pg.XXXXXX")
"$ARQ_PG_BIN/initdb" -D "$pg/data" --no-locale --encoding=UTF8 \
    --auth-local=peer --auth-host=trust >"$pg/init.log" 2>&1
trap '"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -m fast -w stop >"$pg/stop.log" 2>&1 || true' EXIT
"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -l "$pg/server.log" \
    -o "-h \"\" -k $pg -p 55432" -w start
export PGHOST="$pg" PGPORT=55432 PGUSER="$(id -un)" PGPASSFILE=/dev/null
"$ARQ_PG_BIN/createdb" -w sistema_test
version=$("$ARQ_PG_BIN/psql" -wAtX -d sistema_test -c 'SHOW server_version_num')
[[ "$version" =~ ^17[0-9]{4}$ ]]
printf "POSTGRESQL_SERVER_VERSION_NUM=%s\n" "$version"
ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_URL= DB_HOST="$pg" DB_PORT=55432 \
    DB_DATABASE=sistema_test DB_USERNAME="$PGUSER" DB_PASSWORD= DB_SOCKET= \
    pest_aislado "$ARQ_PRUEBA" \
    --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
BASH
)

(
    set -euo pipefail
    git diff --quiet -- "$ARQ_COMANDO"
    trap 'git restore --source="$ARQ_ENTRADA" --worktree -- "$ARQ_COMANDO"' EXIT
    git restore --source="$ARQ_ROJO" --worktree -- "$ARQ_COMANDO"
    test "$(git hash-object "$ARQ_COMANDO")" = "$(git rev-parse "$ARQ_ROJO:$ARQ_COMANDO")"
    grep -Fq 'HEX(respuesta) = HEX(?)' "$ARQ_COMANDO"
    if grep -Fq 'convert_to(respuesta' "$ARQ_COMANDO"; then exit 1; fi

    bash "$S/verificar.sh" "$SLUG" 2 --rojo "$ARQ_CMD_PG" | tee "$ARQ_TMP/rojo-pg"
    grep -Ex 'POSTGRESQL_SERVER_VERSION_NUM=17[0-9]{4}' "$ARQ_TMP/rojo-pg"
    grep -Eq 'Tests:[[:space:]]+4 failed([[:space:]]|$)' "$ARQ_TMP/rojo-pg"
    test "$(tail -n 1 "$ARQ_TMP/rojo-pg")" = '### VERIFICAR fin tarea=2 rojo=1 exit=1'
)
git diff --quiet -- "$ARQ_COMANDO"
```

**Salida roja exigida:** versión de servidor `17xxxx`, los cuatro casos fallan en las expectativas del comando y el pie es `rojo=1 exit=1`. Revisar los cuatro fallos antes de seguir. Una excepción de conexión, un error al crear el fixture o un fallo de arranque invalida el rojo, aunque `verificar.sh --rojo` devuelva cero.

### 2.3. Aplicar la corrección y sellar el commit

Mantener el import `Illuminate\Database\Connection`. Sustituir el método y su PHPDoc por este fragmento exacto. El `assert` documenta el tipo concreto para el análisis estático, y la selección se hace sobre el objeto que ejecuta el `UPDATE`.

```php
/** Compara bytes y conserva cualquier edición posterior a la lectura. */
private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
{
    $consulta = DB::table('req_clarificaciones');
    assert($consulta->getConnection() instanceof Connection);
    $predicado = $consulta->getConnection()->getDriverName() === 'pgsql'
        ? "convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')"
        : 'HEX(respuesta) = HEX(?)';

    return $consulta->where('id', $id)
        ->whereRaw($predicado, [$esperada])
        ->update(['respuesta' => $nueva]) === 1;
}
```

En `revertir()`, quitar únicamente las dos líneas de comentario que empiezan por `// No debería pasar` y `// ilegible se informa`. Conservar la rama `$claro === null` completa. El arnés compacto, el PHPDoc breve y esta supresión reducen el parche acumulado. La guarda usa el tamaño real calculado por Git.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
git diff --cached --quiet
diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA") <(git diff --name-only)
git status --short
"$ARQ_PHP" vendor/bin/pint --dirty --format agent
grep -Fq "\$predicado = \$consulta->getConnection()->getDriverName() === '\''pgsql'\''" "$ARQ_COMANDO"
if grep -Fq "DB::getDriverName(" "$ARQ_COMANDO"; then exit 1; fi
diff -u <(git show "$ARQ_ENTRADA:$ARQ_PRUEBA" | sed -n "/^it(/,\$p") \
        <(sed -n "/^it(/,\$p" "$ARQ_PRUEBA")
git diff --check "$ARQ_BASE"
bytes=$(git diff --binary "$ARQ_BASE" | wc -c)
printf "Parche acumulado antes del commit: %s bytes\n" "$bytes"
test "$bytes" -lt 20000
'
git add -- "$ARQ_COMANDO" "$ARQ_PRUEBA"
git diff --cached --check
git commit -m 'fix(requerimientos): usa la conexión del update en el recifrado'
export ARQ_ENTREGA="$(git rev-parse HEAD)"
```

**Salida esperada:** dos rutas PHP modificadas antes del commit, Pint exitoso, cuerpos idénticos, parche inferior a 20.000 bytes y `exit=0`.

### 2.4. Definir los tres verdes de la tarea

```bash
t2() {
    verde 2 'sqlite_pest "$ARQ_PRUEBA" "$T/Portal/ClarificacionCifradaTest.php"'
    verde 2 '
        sqlite_pest "$ARQ_PRUEBA" --filter='\''una edición intercalada'\'' | tee "$ARQ_TMP/verde-sqlite-focal"
        grep -Eq "Tests:[[:space:]]+2 passed[[:space:]]+\(18 assertions\)" "$ARQ_TMP/verde-sqlite-focal"
    '
    verde 2 "(
$ARQ_CMD_PG
) | tee \"\$ARQ_TMP/verde-pg\"
grep -Ex 'POSTGRESQL_SERVER_VERSION_NUM=17[0-9]{4}' \"\$ARQ_TMP/verde-pg\"
grep -Eq 'Tests:[[:space:]]+4 passed([[:space:]]|$)' \"\$ARQ_TMP/verde-pg\""
}
```

**Aceptación:** tres pies `exit=0` consecutivos. El amplio incluye los nueve casos de recifrado y los dos de cifrado de clarificaciones. El focalizado aprueba exactamente dos con 18 aserciones y cero advertencias. PostgreSQL 17 aprueba los cuatro casos de escritura y conflicto, incluido el rollback. Se conservan las simulaciones sin escrituras y la reserva del cuerpo, el cifrado, los bindings y las excepciones. Si el focalizado sigue avisando, guardar el detalle de `--display-warnings`, corregir la causa en el runner y reiniciar la secuencia con evidencia nueva.

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Archivos a crear o modificar:** ninguno. Conservar `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md` y `T/Soporte/EscenarioGitHub.php`.

`REQUERIMIENTOS_GITHUB_REPOS` conserva `tenant:sistema=owner/repo`, tenant `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y sistema `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida por par. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` usan el tenant del requerimiento. `contiene(string $fullName): ?RepoGitHub` conserva el alcance para webhook y sincronizador.

**Pruebas completas:** los diez archivos existentes.

```bash
t3() {
    verde 3 'sqlite_pest "$T"/{ReposPorTenant,GitHubCliente,GitHubBridge,SincronizarTrazas,WebhookGitHub,RamaOcupadaJob,AnonimizacionGitHub,PuenteEspecificacionLarga,SincronizarBase,SincronizarLote}Test.php'
}
```

**Aceptación:** `exit=0` y cero fallos. Pasan el aislamiento por tenant, la exclusión del formato anterior y de `nuevo_modulo`, la rama tomada por otro tenant, el 423 y la liberación del candado ante fallo de GitHub.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino`

**Archivos a crear o modificar:** ninguno. Conservar `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md` y `T/Portal/ArranquePortal.php`.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` mantiene `Gate::authorize('create', Requerimiento::class)` y la ruta nombrada `sistemas`. `data` expone `slug` y `etiqueta`. El `store` deriva `Rule::in($permitidos)` del mismo tenant. OpenAPI conserva `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$`.

**Pruebas completas:** los seis archivos Pest y `P/tests/drift.test.mjs`.

```bash
t4() {
    verde 4 'sqlite_pest "$T"/Portal/{PortalSistemas,PortalRequerimientos,PortalAnalisis,PortalCsrf,PortalListado,ContratoOpenApi}Test.php'
    verde 4 'cd "$P" && npm run api:check && node --test tests/drift.test.mjs'
}
```

**Aceptación:** ambos bloques salen 0. Cero fallos en Pest y Node, tipos sincronizados y cuerpos reales de vista previa y comprobante válidos. El cliente elige destinos propios y `nuevo_modulo` cuando corresponda. La respuesta omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de datos personales

**Archivos a crear o modificar:** ninguno. Conservar `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx` y los tres archivos Vitest del comando.

`sistemas(): Promise<SistemaDestino[]>` usa `GET /sistemas`. El selector muestra etiquetas, envía slugs y conserva la opción vacía, el estado de carga, el foco al primer error y el aviso de privacidad.

**Pruebas completas:** los archivos del comando, incluido el caso 500.

```bash
t5() {
    verde 5 'cd "$P" && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
    verde 5 'rc=0; grep -rniE "vecino|municipal" "$P/src" || rc=$?; test "$rc" -eq 1'
}
```

**Aceptación:** ambos salen 0, tres archivos Vitest y 20 pruebas aprobadas, TypeScript sin errores y cero coincidencias. El 500 muestra «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y bloquea el envío.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos a crear o modificar:** ninguno. Conservar `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/seguimiento.test.tsx` y los archivos de prueba del comando.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. El componente usa `meta.last_page` mediante `ultimaPagina`, carga la página pedida y conserva el seguimiento.

**Pruebas completas:** los seis archivos existentes invocados.

```bash
t6() {
    verde 6 'cd "$P" && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
    verde 6 'sqlite_pest "$T"/Portal/{PortalPaginacion,PortalListado,ContratoOpenApi}Test.php'
}
```

**Aceptación:** ambos salen 0, tres archivos Vitest, 16 pruebas aprobadas y TypeScript sin errores. Pest acredita dos páginas y la exclusión de registros ajenos del resultado y del conteo.

## Tarea 7: acreditar el ingreso al vencer la sesión en el formulario nuevo

**Archivos a crear o modificar:** ninguno. Conservar `P/src/components/pasos/{PasoDescribir,PasoAprobar}.tsx`, `P/src/components/Asistente.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `M/README.md` y los tres archivos Vitest.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, `alVencerSesion={fallar}`, `urlDeInicioDeSesion()`, la regex `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, la ruta por defecto `/login`, la validación de `loginDeBuild`, `<meta name="hefesto-login" content={login} />`, `role="status"`, `aria-live="polite"` y el aviso de copia manual.

**Prueba TDD completa existente**, fijada en `c1a91cf8`, que debe conservarse:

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
t7() {
    verde 7 'cd "$P" && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
    verde 7 'rc=0; grep -rn "\"/login\"\|href=\"/login\"" "$P/src/components" || rc=$?; test "$rc" -eq 1'
    verde 7 'cd "$P" && npx vitest run tests/sesion.test.tsx -t '\''ofrece el ingreso configurado si GET sistemas responde 401'\'''
}
```

**Aceptación:** tres pies `exit=0`. La suite amplia aprueba 32 pruebas en tres archivos, TypeScript queda sin errores, `grep` produce cero coincidencias y el focalizado aprueba una prueba. Sin `codigo`, el 401 muestra el ingreso configurado. Pasan los casos de copia, ruta inválida, `loginDeBuild` y layout.

### Secuencia única de certificación y verdes

Pegar y ejecutar como un solo bloque. `set -e` detiene la secuencia en el primer bloque fallido. Si falla, conservar el intento íntegro, resolver la causa y empezar la evidencia con un slug nuevo desde la certificación inicial. Si cambia el SHA o se pierde el entorno de TDD, repetir la fase que corresponda antes de certificar.

```bash
(
    set -euo pipefail
    verde final '
        test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
        test -z "$(git status --porcelain=v1 --untracked-files=all)"
        printf "SHA inicial %s\nÁrbol inicial limpio\n" "$ARQ_ENTREGA"
        "$ARQ_PHP" -r '\''require "vendor/autoload.php"; printf("PHP %s\nLaravel instalado %s\n", PHP_VERSION, Illuminate\Foundation\Application::VERSION);'\''
    '
    t1
    t2
    t3
    t4
    t5
    t6
    t7

    awk '
        /^SHA inicial / {certificado=1}
        certificado && /^### VERIFICAR fin / {
            if ($5 != "rojo=0" || $6 != "exit=0") exit 1
            sub(/^tarea=/, "", $4)
            print $4
        }
    ' "$EVIDENCIA" > "$ARQ_TMP/orden"
    diff -u \
        <(printf '%s\n' final 1 2 2 2 3 4 4 5 5 6 6 7 7 7) \
        "$ARQ_TMP/orden"
    cmp -s "$EVIDENCIA" "$ESPEJO"
)
```

La salida incluye `SHA inicial <SHA de 40 caracteres>`, `Árbol inicial limpio` y el pie inicial `tarea=final rojo=0 exit=0`. El inventario de pies exige los tres resultados de la tarea 2 antes de la primera ejecución de la tarea 3.

## Tarea 8: acreditar los parches, escáneres y CI del SHA certificado

**Archivos a crear o modificar:** cero versionados. `verificar.sh` añade bloques en `EVIDENCIA` y `ESPEJO`. Parches, inventarios y copia para escaneo se crean en `ARQ_TMP`.

### 8.1. Generar y comprobar ambos parches

```bash
verde 8 '
    test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
    test "$(git rev-list --count 3b25cf94..81d511f6)" -eq 11
    test "$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")" -eq 4
    for sha in b3621b81 c1a91cf8 "$ARQ_ENTRADA"; do
        git merge-base --is-ancestor "$sha" "$ARQ_ENTREGA"
    done
    git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
    git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
    test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
    diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA" | LC_ALL=C sort) \
        <(git diff --no-renames --name-only "$ARQ_ENTRADA" "$ARQ_ENTREGA" | LC_ALL=C sort)
    diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA" \
        "$P/src/components/Asistente.tsx" "$P/src/components/pasos/PasoDescribir.tsx" \
        "$P/tests/sesion.test.tsx" | LC_ALL=C sort) <(LC_ALL=C sort "$ARQ_TMP/ronda.txt")
    git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
    git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
    wc -c "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
    test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
    git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
    git log --reverse --format="%h %s" 3b25cf94..81d511f6
    git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
    git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
'
```

**Aceptación:** `exit=0`, ambos parches entregados, tamaños impresos, 11 commits históricos, cuatro acumulados, dos rutas del nuevo commit y cinco acumuladas. El acumulado pasa el límite estricto. Los commits independientes quedan identificados fuera de ambos parches.

### 8.2. Verificar la copia y escanear

```bash
verde final '
    LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
    mapfile -t archivos < "$ARQ_TMP/escaneo.txt"
    test "${#archivos[@]}" -eq 39
    for ruta in "${archivos[@]}"; do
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
    git archive "$ARQ_ENTREGA" -- "${archivos[@]}" | tar -xf - -C "$arbol"
    for ruta in "${archivos[@]}"; do
        test -f "$arbol/$ruta"
        test ! -L "$arbol/$ruta"
        test "$(git hash-object --no-filters "$arbol/$ruta")" = "$(git rev-parse "$ARQ_ENTREGA:$ruta")"
    done
    grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" |
        grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
    test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
    printf "SHA %s\n" "$ARQ_ENTREGA"
    cat "$ARQ_TMP/escaneo.txt" "$ARQ_TMP/patrones.txt"
'
verde final '
    red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" |
        jq -e "select(.archivos_analizados == 39 and .altos == 0) | {alcance,archivos_analizados,altos,medios}"
'
verde final '
    SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" \
        universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" |
        jq -e "select(.archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0) | {alcance,archivos_analizados,semgrep,por_severidad,no_analizados}"
'
verde final 'printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación:** cuatro pies `exit=0`. El inventario acredita los objetos de los 39 archivos. Seguridad analiza 39 y reporta cero altos. Patrones analiza 16 con Semgrep, `no_analizados: []` y cero altos. El último bloque registra el mismo SHA con árbol limpio.

### 8.3. Cerrar el CI del sucesor del PR #197

El arquitecto autorizado recupera `ARQ_ENTREGA` de la única línea `SHA inicial` de la evidencia. Reutiliza el mismo registro, su espejo y las definiciones de la preparación. La publicación y la apertura del sucesor requieren su sesión autorizada. Ante falta de acceso, estado histórico inesperado, conflicto de rama o fallo de CI, registrar el paso pendiente con `verificar.sh` y salida 1.

Primero consultar #197, conservar su rama base y publicar el SHA certificado en la rama sucesora. Reusar un PR sucesor abierto solo si su cabeza y su base coinciden. [GitHub sobre ramas tras un merge](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)

```bash
export ARQ_REPO=Hefesto-spa/hefesto-scaffold
export ARQ_URL="https://github.com/$ARQ_REPO.git"
export ARQ_RAMA_CI=feature/req-portal-recifrado
export ARQ_ENTREGA="$(awk '/^SHA inicial / {print $3}' "$EVIDENCIA")"
[[ "$ARQ_ENTREGA" =~ ^[0-9a-f]{40}$ ]]
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"

gh pr view 197 -R "$ARQ_REPO" --json number,state,headRefOid,baseRefName > "$ARQ_TMP/pr-197.json"
jq -e '.number == 197 and .state == "MERGED" and
    .headRefOid == "daed1d40080d0adbac31d61a6a2dbfa96c543455" and
    (.baseRefName == "develop" or .baseRefName == "main")' "$ARQ_TMP/pr-197.json"
export ARQ_BASE_PR="$(jq -r .baseRefName "$ARQ_TMP/pr-197.json")"

ref="refs/heads/$ARQ_RAMA_CI"
actual="$(git ls-remote --refs "$ARQ_URL" "$ref")"
esperada="$(printf '%s\t%s' "$ARQ_ENTREGA" "$ref")"
if [[ -z "$actual" ]]; then
    git push "$ARQ_URL" "$ARQ_ENTREGA:$ref"
else
    test "$actual" = "$esperada"
fi

gh pr list -R "$ARQ_REPO" --state open --head "$ARQ_RAMA_CI" \
    --json number,headRefOid,baseRefName > "$ARQ_TMP/pr-sucesor-lista.json"
if jq -e 'length == 0' "$ARQ_TMP/pr-sucesor-lista.json" >/dev/null; then
    gh pr create -R "$ARQ_REPO" --base "$ARQ_BASE_PR" --head "$ARQ_RAMA_CI" \
        --title 'Acredita el recifrado de respuestas en PostgreSQL 17' \
        --body 'Seguimiento del PR #197. La cabeza de este PR es el SHA certificado para las verificaciones de recifrado y portal.'
fi
export ARQ_PR_CI="$(gh pr view "$ARQ_RAMA_CI" -R "$ARQ_REPO" --json number --jq .number)"
[[ "$ARQ_PR_CI" =~ ^[0-9]+$ ]]
test "$ARQ_PR_CI" -ne 197
```

Esperar a que aparezcan checks en el sucesor. Si siguen pendientes, usar `gh pr checks "$ARQ_PR_CI" -R "$ARQ_REPO" --watch --interval 30 --fail-fast`. Registrar el cierre con el bloque siguiente. La lista vacía, un check fallido o un SHA distinto hacen fallar la verificación. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
verde final '
    test "$(awk "/^SHA inicial / {print \$3}" "$EVIDENCIA")" = "$ARQ_ENTREGA"
    verificar_remoto() {
        gh pr view "$ARQ_PR_CI" -R "$ARQ_REPO" \
            --json number,state,headRefName,headRefOid,baseRefName,isCrossRepository |
            jq -e --arg sha "$ARQ_ENTREGA" --arg rama "$ARQ_RAMA_CI" --arg base "$ARQ_BASE_PR" \
                ".number != 197 and .state == \"OPEN\" and .headRefOid == \$sha and
                 .headRefName == \$rama and .baseRefName == \$base and .isCrossRepository == false" >/dev/null
        ref="refs/heads/$ARQ_RAMA_CI"
        test "$(git ls-remote --refs "$ARQ_URL" "$ref")" = "$(printf "%s\t%s" "$ARQ_ENTREGA" "$ref")"
    }
    verificar_remoto
    cat "$ARQ_TMP/pr-197.json"
    gh pr checks "$ARQ_PR_CI" -R "$ARQ_REPO" --json name,bucket,workflow > "$ARQ_TMP/checks.json"
    jq -e "select(length > 0 and all(.[]; .bucket == \"pass\" or .bucket == \"skipping\"))" "$ARQ_TMP/checks.json"
    verificar_remoto
    test -z "$(git status --porcelain=v1 --untracked-files=all)"
    printf "CI_PR_SUCESOR_197_OK PR=%s REF=%s SHA=%s\n" "$ARQ_PR_CI" "$ARQ_RAMA_CI" "$ARQ_ENTREGA"
'
test "$(tail -n 1 "$EVIDENCIA")" = '### VERIFICAR fin tarea=final rojo=0 exit=0'
cmp -s "$EVIDENCIA" "$ESPEJO"
```

**Aceptación:** #197 consta como fusionado en su SHA histórico y el sucesor consta abierto. Su cabeza y su referencia remota coinciden antes y después de consultar los checks con el SHA certificado. La lista es no vacía y todos sus checks están en `pass` o `skipping`. El árbol local está limpio, aparece el marcador de éxito con el número real, el pie es `exit=0` y el espejo es idéntico.

## Fuera de alcance

- Reimplementar las tareas cumplidas, borrar pruebas o reescribir commits. Cambiar hooks, migraciones, dependencias, workflows, edición de clarificaciones, ARCOP, guards, Inertia o automatizar el recifrado.
- Cambiar `base.txt`, los scripts del arquitecto o la evidencia previa. Editar a mano la evidencia nueva o su espejo. Leer, copiar o modificar credenciales, llaves, archivos de entorno existentes o archivos SOPS descifrados.
- Docker, ajustes a `CARGA_MAX_*`, anidar `carga-segura`, ejecutar suites completas locales, PHPStan completo, build local del portal o agregar jobs.
- Publicación por el constructor, force-push, actualización de la rama remota histórica, merge y tags.

PLAN_LISTO
