## Diagnóstico

- `feature/req-portal` está en `c1a91cf88c82457401a97735654bb007908dbd9b`, con árbol limpio. Sobre `5bb5be72a7cc9f33a106ca17c13431db7621253d` hay dos commits de corrección, cinco archivos modificados y un parche de 16.746 bytes. El tramo histórico `3b25cf94..81d511f6` contiene 11 commits y 39 rutas.
- Ambos modos reales del comando ya condicionan el `UPDATE` al valor leído. La condición `HEX(respuesta) = HEX(?)` funciona en los motores usados para la verificación anterior, pero PostgreSQL no ofrece `HEX(text)`. La excepción llega al mensaje fijo de fallo de escritura. La columna es `text`, el proyecto admite `pgsql` y ambos modos pasan por el mismo método privado. [CifrarRespuestas.php:47](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:47) · [Migración:21](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/database/migrations/0004_create_req_clarificaciones_table.php:21) · [config/database.php:11](/home/cesar/ai-worktrees/hefesto-req-portal/config/database.php:11) · [Funciones binarias de PostgreSQL 17](https://www.postgresql.org/docs/17/functions-binarystring.html)
- El formulario nuevo ya pasa `fallar` a `PasoDescribir`. El paso propaga `SesionExpirada` y el asistente muestra la alerta y el enlace de ingreso. La regresión ejecuta el cliente HTTP real con un doble de `fetch` que devuelve 401. Se conserva esta implementación. [PasoDescribir.tsx:54](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx:54) · [Asistente.tsx:129](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:129) · [sesion.test.tsx:65](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/tests/sesion.test.tsx:65)
- En la evidencia anterior, el bloque inicial de SHA falló. Los verdes 1 a 7 se registraron antes de la primera certificación exitosa. Faltan los verdes focalizados y Pint previo al commit. Los escáneres finalmente acreditaron 39 y 16 archivos. El último bloque solo certificó Git local. [Verificación anterior:546](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:546) · [Verificación anterior:903](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:903) · [Verificación anterior:993](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:993)
- El `vendor` local contiene Laravel `13.42.0` y Pest `4.7.8`. El lock fija Laravel `13.46.0`. El portal instalado usa React `19.3.1` y Vitest `5.1.2`. Están disponibles `whereRaw`, `getConnection`, `getDriverName` y `beforeExecuting` en el framework instalado. En este entorno faltan `pdo_pgsql`, los binarios de PostgreSQL 17 y una sesión `gh` autenticada para consultar el PR. Los resultados de PostgreSQL y CI quedan por acreditar. [composer.lock:3222](/home/cesar/ai-worktrees/hefesto-req-portal/composer.lock:3222) · [Builder.php:1292](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:1292) · [Builder.php:4834](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4834) · [Connection.php:1117](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Connection.php:1117)

## Patrones de diseño (Refactoring Guru)

**No**. El método de escritura existente solo necesita elegir un predicado SQL según el motor de su conexión.

## Cambios al plan

- Los dos commits de corrección anteriores se conservan. Esta ronda agrega **un commit PHP** con dos archivos. La revisión sigue mostrando los dos parches solicitados. El segundo conserva las cinco rutas autorizadas y el límite de 20.000 bytes. Ahora contiene tres commits, incluidos los dos que ya existen.
- El SHA de entrada es `c1a91cf8`. La base del parche acumulado de correcciones sigue siendo `5bb5be72`. La evidencia nueva usa `req-portal-defectos-r2-revision5`. Los verdes literales de las tareas 1 a 7 se conservan y se vuelven a registrar sobre el nuevo SHA, después de certificarlo.
- La tarea 2 incorpora el rojo y el verde de PostgreSQL real y conserva los nueve casos existentes en SQLite. La tarea 7 conserva el rojo histórico y exige el verde focalizado sobre el SHA nuevo. La tarea 8 reemplaza el cierre de CI por un bloque que registra cada impedimento y termina con una comprobación explícita del PR, la rama remota y el árbol local.
- Los conteos de pruebas y escáneres, los contratos de usuario y el criterio de CI se conservan.

### Preparación y orden de ejecución

Ejecutar desde la raíz en Bash. `M/` significa `presets/modulos/requerimientos/`, `P/` significa `presets/modulos/requerimientos/portal/` y `T/` significa `tests/Generador/Modulos/Requerimientos/`.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision5
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=c1a91cf88c82457401a97735654bb007908dbd9b
EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
ESPEJO="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
test "$(git branch --show-current)" = feature/req-portal
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test -f "$S/verificar.sh"
test ! -e "$EVIDENCIA"
test ! -e "$ESPEJO"
git check-ignore "$EVIDENCIA"
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r5.XXXXXX)"
```

Si falla una guarda, resolverla antes de continuar. Ejecutar primero la fase de implementación de la tarea 2, incluido el rojo PostgreSQL, Pint y el commit. Fijar `ARQ_ENTREGA` **después** del commit. Ejecutar el siguiente bloque antes de cualquier verde de las tareas 1 a 7. Sus tres líneas de evidencia y el pie `exit=0` deben estar presentes antes de seguir.

```bash
export ARQ_ENTREGA="$(git rev-parse HEAD)"
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
sha=$(git rev-parse HEAD)
printf "SHA inicial %s\n" "$sha"
test "$sha" = "$ARQ_ENTREGA"
test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
git status --porcelain=v1 --untracked-files=all > "$ARQ_TMP/estado-inicial"
test ! -s "$ARQ_TMP/estado-inicial"
printf "Árbol inicial limpio\n"
printf "Laravel instalado %s\n" "$(php -r '\''require "vendor/autoload.php"; echo Illuminate\Foundation\Application::VERSION;'\'')"
'
```

Salida esperada `SHA inicial <SHA completo>`, `Árbol inicial limpio`, `Laravel instalado <versión instalada>` y `### VERIFICAR fin tarea=final rojo=0 exit=0`. Después ejecutar en serie los bloques verdes de las tareas 1 a 7, en ese orden, y luego la tarea 8. Cada bloque debe terminar en `exit=0` antes de avanzar. Si se necesita otro commit, fijar el nuevo SHA y repetir la secuencia desde la certificación inicial con evidencia nueva. Conservar el registro del intento previo.

## Tarea 1: conservar el cifrado de `respuesta` con `CifradoCast`

**Archivos existentes.** `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y `T/Portal/ClarificacionCifradaTest.php`. Cero archivos a crear o modificar. Conservar `'respuesta' => CifradoCast::class` y el arnés existente.

**Pruebas completas existentes.** Los tres archivos del comando.

```bash
bash "$S/verificar.sh" "$SLUG" 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'
```

**Aceptación.** Salida 0 y cero fallos. La columna almacena un cifrado distinto del texto, `Crypt::decryptString()` recupera el original y un cifrado inválido produce `DecryptException`. El texto heredado sigue legible. API, vista previa, huella y conteo de pendientes conservan su comportamiento.

## Tarea 2: comparar los bytes de la respuesta en PostgreSQL

**Modificar exactamente** `M/src/Consola/CifrarRespuestas.php` y `T/Portal/CifrarRespuestasTest.php`. Conservar el registro en `M/src/RequerimientosServiceProvider.php` y la documentación en `M/README.md`.

### Fase de implementación, antes de fijar el SHA

1. Preparar el arnés PostgreSQL en el archivo de prueba. Añadir los imports `Hefesto\Modulos\Requerimientos\RequerimientosServiceProvider` y `Tests\Generador\Modulos\Requerimientos\Arranque`. Sustituir **solo** el `beforeEach` existente por este bloque completo. Los nueve casos ya escritos conservan su cuerpo. El arnés nuevo ejecuta esos mismos casos contra un servidor real con una tabla temporal que reproduce las tres columnas usadas por el comando y las pruebas.

```php
beforeEach(function (): void {
    if (getenv('ARQ_RECIFRADO_PG') === '1') {
        expect(DB::connection()->getPdo()->getAttribute(PDO::ATTR_DRIVER_NAME))->toBe('pgsql');

        Arranque::registrarAutoload();
        config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
        app()->forgetInstance('encrypter');
        Crypt::clearResolvedInstance('encrypter');
        app()->register(RequerimientosServiceProvider::class);

        DB::beginTransaction();
        $this->beforeApplicationDestroyed(function (): void {
            DB::rollBack();
        });
        DB::statement('CREATE TEMPORARY TABLE req_clarificaciones (
            id BIGINT PRIMARY KEY,
            respuesta TEXT,
            respondido_en TIMESTAMP
        ) ON COMMIT DROP');

        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
        DB::table('req_clarificaciones')->insert([
            ['id' => 1, 'respuesta' => EN_CLARO],
            ['id' => 2, 'respuesta' => Crypt::encryptString('ya cifrada')],
            ['id' => 3, 'respuesta' => null],
            ['id' => 4, 'respuesta' => ''],
        ]);
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
        DB::table('req_clarificaciones')->where('id', $this->ids['claro'])->update(['respuesta' => EN_CLARO]);
        DB::table('req_clarificaciones')->where('id', $this->ids['cifrada'])->update(['respuesta' => Crypt::encryptString('ya cifrada')]);
        DB::table('req_clarificaciones')->where('id', $this->ids['nula'])->update(['respuesta' => null]);
        DB::table('req_clarificaciones')->where('id', $this->ids['vacia'])->update(['respuesta' => '']);
    }

    $this->cruda = fn (string $k): ?string => DB::table('req_clarificaciones')->where('id', $this->ids[$k])->value('respuesta');
    $this->todas = fn (): array => DB::table('req_clarificaciones')->orderBy('id')->pluck('respuesta', 'id')->all();
    $this->cifradaCruda = (string) ($this->cruda)('cifrada');
    $this->tenant = null;
});
```

**Pruebas completas existentes que ejecuta el nuevo arnés.** Escritura e idempotencia al cifrar, escritura al revertir, edición intercalada al cifrar y edición intercalada con rollback al revertir. El primer conflicto comprueba la edición y su fecha de respuesta. El segundo observa la primera fila descifrada dentro de la transacción antes de verificar que el rollback restituye las filas. Mantener también los casos de simulación, cifrado inválido y salida reservada. [CifrarRespuestasTest.php:46](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:46) · [CifrarRespuestasTest.php:72](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:72) · [CifrarRespuestasTest.php:124](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:124) · [CifrarRespuestasTest.php:161](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:161)

2. Ejecutar el rojo con los binarios de PostgreSQL 17 y `pdo_pgsql` en un runner de pruebas autorizado. `ARQ_PG_BIN` es el directorio que contiene `initdb`, `pg_ctl`, `postgres` y `createdb`. El valor por defecto corresponde a Debian. Si el runner no tiene ese runtime, registrar el prerrequisito faltante y trasladar esta verificación a un runner que lo tenga. El bloque usa un clúster desechable, autenticación `peer` y un socket privado sin escucha TCP. [Opciones de initdb](https://www.postgresql.org/docs/17/app-initdb.html) · [Autenticación de PostgreSQL](https://www.postgresql.org/docs/17/auth-pg-hba-conf.html)

```bash
export ARQ_PG_BIN="${ARQ_PG_BIN:-/usr/lib/postgresql/17/bin}"
ARQ_CMD_PG=$(cat <<'BASH'
set -euo pipefail
for bin in initdb pg_ctl postgres createdb; do
    test -x "$ARQ_PG_BIN/$bin" || { printf "Falta binario PostgreSQL 17: %s\n" "$bin"; exit 2; }
done
pgversion=$("$ARQ_PG_BIN/postgres" --version)
printf "%s\n" "$pgversion"
[[ "$pgversion" =~ \(PostgreSQL\ v?17\. ]] || exit 2
php -r 'exit(extension_loaded("pdo_pgsql") ? 0 : 1);' || { printf "Falta pdo_pgsql\n"; exit 2; }
test "$(id -u)" -ne 0 || { printf "Ejecutar initdb como usuario sin privilegios\n"; exit 2; }

pg=$(mktemp -d /tmp/req-portal-pg.XXXXXX)
"$ARQ_PG_BIN/initdb" -D "$pg/data" --no-locale --encoding=UTF8 --auth-local=peer --auth-host=reject
trap '"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -m fast -w stop >/dev/null 2>&1 || true' EXIT
"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -l "$pg/postgres.log" -o "-h \"\" -k $pg -p 55432" -w start
PGPASSFILE=/dev/null "$ARQ_PG_BIN/createdb" -h "$pg" -p 55432 -U "$(id -un)" sistema_test
ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_URL= DB_HOST="$pg" DB_PORT=55432 \
    DB_DATABASE=sistema_test DB_USERNAME="$(id -un)" DB_PASSWORD= PGPASSFILE=/dev/null \
    APP_CONFIG_CACHE="$pg/config-inexistente.php" \
    ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php \
    --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
BASH
)
bash "$S/verificar.sh" "$SLUG" 2 --rojo "$ARQ_CMD_PG"
```

El rojo válido muestra PostgreSQL 17, los cuatro casos seleccionados y fallos en las expectativas de escritura o conflicto. El pie debe mostrar `rojo=1 exit=1`. Un fallo de arranque, de fixture o de conexión requiere corregir el entorno y repetir el rojo antes de tocar producción.

3. Actualizar el comentario del método privado para describir la comparación por bytes según el motor. Sustituir su cuerpo con el siguiente fragmento exacto.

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

Conservar ambas llamadas al método, los lotes de 500, la firma pública y las opciones. En cifrado real, una escritura afectada aumenta el conteo y un conflicto interrumpe el recorrido con el mensaje por ID. En reversión real, un conflicto o cifrado inválido fuerza el rollback dentro de la transacción existente. Conservar ambas simulaciones, el mensaje fijo de `QueryException` y la prohibición de emitir el contenido de las respuestas, los bindings o el detalle de la excepción.

4. Ejecutar Pint mientras los dos archivos PHP estén modificados y **antes** de agregar al índice o hacer commit. El bloque imprime el inventario y valida que Pint corra sobre los dos PHP.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
git status --short
git diff --quiet --cached
git diff --name-only -- "*.php" > "$ARQ_TMP/php-pint"
printf "%s\n" \
  presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php \
  tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php \
  | diff -u - "$ARQ_TMP/php-pint"
vendor/bin/pint --dirty --format agent
'
```

Salida esperada 0, dos rutas en `git status --short` y Pint exitoso. Luego crear el commit.

```bash
git add -- \
  presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php \
  tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php
git diff --cached --check
git commit -m 'fix(requerimientos): compara la respuesta por bytes también en PostgreSQL'
```

### Verificación verde, después de certificar el SHA y ejecutar la tarea 1

Ejecutar los tres bloques en este orden. Si cambia de sesión, volver a definir `ARQ_CMD_PG` con el mismo contenido.

```bash
bash "$S/verificar.sh" "$SLUG" 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php'
bash "$S/verificar.sh" "$SLUG" 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='\''una edición intercalada'\'''
bash "$S/verificar.sh" "$SLUG" 2 "$ARQ_CMD_PG"
```

**Aceptación.** Los tres bloques salen 0. El primero incluye los nueve casos del comando, incluidos los dos datasets de cifrado inválido. El segundo aprueba exactamente dos casos y conserva el filtro literal del rojo histórico. El tercero aprueba cuatro casos, incluido un `UPDATE` exitoso y un conflicto en cada modo, y acredita PostgreSQL 17. Las simulaciones dejan intactas las filas. Los fallos indican el ID cuando corresponde y resguardan el contenido.

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Archivos existentes.** `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md`, `T/Soporte/EscenarioGitHub.php`, `T/GitHubClienteTest.php`, `T/ReposPorTenantTest.php` y `T/SincronizarTrazasTest.php`. Cero archivos a crear o modificar.

`REQUERIMIENTOS_GITHUB_REPOS` conserva `tenant:sistema=owner/repo`, con `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` para tenant y `/^[a-z0-9][a-z0-9_-]{0,63}\z/` para sistema. Gana la primera entrada válida por par. Se excluyen el formato anterior, destinos inválidos y `nuevo_modulo`. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` quedan acotados al tenant. El puente pasa `$r->tenant_id`. `contiene(string $fullName): ?RepoGitHub` conserva su alcance para webhook y sincronizador.

**Pruebas completas existentes.** Los diez archivos del comando.

```bash
bash "$S/verificar.sh" "$SLUG" 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'
```

**Aceptación.** Salida 0, cero fallos. Pasan los casos de rama tomada por otro tenant, bloqueo 423 y liberación del candado ante fallo de GitHub. Cada tenant solo lista y resuelve sus destinos y el puente emplea el tenant del requerimiento.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino`

**Archivos existentes.** `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md`, `T/Portal/ArranquePortal.php`, `T/Portal/PortalSistemasTest.php`, `T/Portal/PortalRequerimientosTest.php` y `T/Portal/ContratoOpenApiTest.php`. Cero archivos a crear o modificar.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` conserva `Gate::authorize('create', Requerimiento::class)` y `Route::name('sistemas')->get('sistemas', SistemasController::class);`. `data` contiene `slug` y `etiqueta`, más `nuevo_modulo` para un tenant habilitado. `Rule::in($permitidos)` se deriva del mismo tenant en `store`. OpenAPI mantiene `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$` para `sistema_destino`.

**Pruebas completas existentes.** Los archivos de ambos comandos, incluido el caso de cuerpos reales de vista previa y comprobante en `ContratoOpenApiTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
bash "$S/verificar.sh" "$SLUG" 4 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'
```

**Aceptación.** Ambos salen 0. Pest y Node reportan cero fallos y `api:check` confirma la correspondencia de tipos. El cliente puede elegir destinos propios y `nuevo_modulo` cuando corresponda. La respuesta omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de datos personales

**Archivos existentes.** `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx`, `P/tests/paso-describir.test.tsx` y `P/tests/asistente.test.tsx`. Cero archivos a crear o modificar.

`sistemas(): Promise<SistemaDestino[]>` pide `GET /sistemas`. El selector muestra etiquetas y envía slugs. Conservar la opción vacía, el selector deshabilitado en carga, el foco al primer error y el aviso de privacidad. Para fallos genéricos, conservar el aviso de recarga y bloquear el envío.

**Pruebas completas existentes.** Los tres archivos Vitest del comando, incluido `ApiError(500)` en `paso-describir.test.tsx`.

```bash
bash "$S/verificar.sh" "$SLUG" 5 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 5 '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'
```

**Aceptación.** Ambos salen 0. Tres archivos Vitest, 20 pruebas aprobadas, TypeScript sin errores y cero coincidencias en `grep`. El 500 muestra «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y el formulario bloquea el envío.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos existentes.** `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/mis-requerimientos.test.tsx`, `P/tests/api-paginacion.test.ts`, `P/tests/seguimiento.test.tsx`, `T/Portal/PortalListadoTest.php` y `T/Portal/PortalPaginacionTest.php`. Cero archivos a crear o modificar.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. El componente usa `meta.last_page` a través de `ultimaPagina`, carga la página pedida y conserva el flujo de seguimiento.

**Pruebas completas existentes.** Los archivos de ambos comandos, incluido el caso de vista previa y comprobante en `ContratoOpenApiTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 6 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
```

**Aceptación.** Ambos salen 0. Tres archivos Vitest, 16 pruebas aprobadas y TypeScript sin errores. Pest comprueba dos páginas, todos los registros propios y la exclusión de registros ajenos del resultado y del conteo.

## Tarea 7: acreditar el ingreso al vencer la sesión en el formulario nuevo

**Archivos existentes.** `P/src/components/pasos/PasoDescribir.tsx`, `P/src/components/Asistente.tsx` y `P/tests/sesion.test.tsx`. Cero archivos a crear o modificar. Conservar también `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `P/tests/paso-aprobar-copia.test.tsx` y `M/README.md`.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, su propagación desde el efecto vigente y `alVencerSesion={fallar}` en el asistente. El enlace usa `urlDeInicioDeSesion()`. `sesion.ts` conserva `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, el default `/login` para ausencia o valor vacío y el rechazo de valores inválidos en `loginDeBuild`. El layout conserva `<meta name="hefesto-login" content={login} />`. El portapapeles conserva `role="status"`, `aria-live="polite"` y el aviso de copia manual.

**Prueba focalizada completa existente.** Conservarla en `describe('ruta de inicio de sesión', ...)`, con los imports y el helper `meta` del archivo.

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

Registrar primero los verdes literales y enseguida el verde focalizado.

```bash
bash "$S/verificar.sh" "$SLUG" 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
bash "$S/verificar.sh" "$SLUG" 7 '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'
bash "$S/verificar.sh" "$SLUG" 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/sesion.test.tsx -t '\''ofrece el ingreso configurado si GET sistemas responde 401'\'''
```

**Aceptación.** Los tres bloques salen 0. La suite amplia aprueba 32 pruebas en tres archivos, TypeScript queda sin errores y `grep` produce cero coincidencias. El bloque focalizado aprueba **una** prueba. Sin `codigo`, el 401 de `/sistemas` muestra el ingreso configurado. Se conservan los casos de copia, ruta inválida, `loginDeBuild` y layout.

## Tarea 8: acreditar el diff, los escáneres y el CI del mismo SHA

**Archivos.** Cero cambios versionados. `verificar.sh` crea `.superpowers/minimax/req-portal-defectos-r2-revision5/verificacion.txt` y su espejo. Los parches, inventarios y archivos de escáner se escriben en `ARQ_TMP`.

### 8.1. Acreditar el alcance de ambos parches

Usar `ARQ_ENTRADA..ARQ_ENTREGA` para identificar el cambio nuevo y `ARQ_BASE..ARQ_ENTREGA` para revisar el parche acumulado. Entregar ambos parches del bloque, incluidos los nombres y sus tamaños en bytes.

```bash
bash "$S/verificar.sh" "$SLUG" 8 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git merge-base --is-ancestor "$ARQ_BASE" "$ARQ_ENTREGA"
test "$(git rev-list --count 3b25cf94..81d511f6)" -eq 11
test "$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")" -eq 3
git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39

php_comando=presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php
php_prueba=tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php
diff -u <(printf "%s\n" "$php_comando" "$php_prueba" | LC_ALL=C sort) \
  <(git diff --no-renames --name-only "$ARQ_ENTRADA" "$ARQ_ENTREGA" | LC_ALL=C sort)
diff -u <(printf "%s\n" \
  presets/modulos/requerimientos/portal/src/components/Asistente.tsx \
  presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx \
  presets/modulos/requerimientos/portal/tests/sesion.test.tsx \
  "$php_comando" "$php_prueba" | LC_ALL=C sort) \
  <(LC_ALL=C sort "$ARQ_TMP/ronda.txt")

git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
git log --reverse --format="%h %s" 3b25cf94..81d511f6
git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
wc -c "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
'
```

**Aceptación.** Salida 0, 11 commits históricos, tres commits acumulados, dos rutas PHP nuevas respecto de la entrada y cinco rutas respecto de la base de revisión. El parche acumulado pesa menos de 20.000 bytes. Los commits independientes se identifican en el inventario y quedan fuera de ambos parches.

### 8.2. [REPETIDO] Escanear una copia verificada de los 39 archivos

1. Materializar cada ruta con `git archive` desde `ARQ_ENTREGA`. Comparar el objeto Git de cada copia con el objeto de esa ruta en el commit. Crear los dos inventarios antes de invocar los escáneres.

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
mapfile -t archivos < "$ARQ_TMP/escaneo.txt"
test "${#archivos[@]}" -eq 39
for ruta in "${archivos[@]}"; do
    case "$ruta" in
        presets/modulos/requerimientos/*|tests/Generador/Modulos/Requerimientos/*) ;;
        *) printf "Ruta inesperada: %s\n" "$ruta"; exit 1 ;;
    esac
    case "$ruta" in
        *.php|*.ts|*.tsx|*.astro|*/README.md|*/resources/openapi/requerimientos-v1.json) ;;
        *) printf "Extensión inesperada: %s\n" "$ruta"; exit 1 ;;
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
grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" \
    | grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
printf "SHA %s\nSeguridad: 39 rutas\n" "$ARQ_ENTREGA"
cat "$ARQ_TMP/escaneo.txt"
printf "Patrones con Semgrep: 16 rutas\n"
cat "$ARQ_TMP/patrones.txt"
'
```

2. Pasar a ambos escáneres únicamente el directorio de copia. Los filtros publican conteos y metadatos. `pipefail` exige éxito del escáner y del filtro.

```bash
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" | jq -e "if .archivos_analizados == 39 and .altos == 0 then {alcance,archivos_analizados,altos,medios} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" | jq -e "if .archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0 then {alcance,archivos_analizados,semgrep,por_severidad,no_analizados} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; test -z "$(git status --porcelain=v1 --untracked-files=all)"; printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación.** Los cuatro bloques salen 0. Seguridad acredita 39 rutas y cero altos. Patrones acredita 16 archivos, Semgrep activo, `no_analizados: []` y cero altos. El bloque posterior a los escáneres acredita el mismo SHA y árbol limpio. Un escaneo de cero archivos falla.

### 8.3. [REPETIDO] Cerrar el PR #197 con evidencia emitida por el arquitecto

1. El arquitecto recupera el **SHA literal de 40 caracteres** que aparece como `SHA inicial` en la evidencia nueva. Si cambia de sesión, vuelve a definir `S`, `SLUG`, `EVIDENCIA` y exporta ese SHA como `ARQ_ENTREGA`. Usa el mismo checkout y un `ARQ_TMP` externo disponible para guardar stderr de `gh`. El SHA proviene de la evidencia inicial, pues derivarlo nuevamente de `HEAD` podría acreditar otro commit.
2. Ejecuta el bloque siguiente aunque se espere un fallo de acceso o publicación. Si falta publicación, el responsable autorizado publica ese commit en `feature/req-portal`. Si falta acceso, el arquitecto repite en una sesión autorizada con el mismo SHA. El constructor entrega la evidencia local al arquitecto. Una comprobación local sola deja el cierre pendiente.
3. El bloque vincula el PR al SHA antes y después de consultar los checks. También contrasta el SHA con la referencia real de `feature/req-portal` en el remoto canónico. Espera si aún no hay checks o si están pendientes. Un fallo, cancelación, estado inesperado o impedimento de consulta produce un pie no cero. `gh pr checks` puede devolver 8 con checks pendientes. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
rama=feature/req-portal
stderr="$ARQ_TMP/pr-197.stderr"

bloqueo() {
    printf "CI_PR_197_PENDIENTE: %s\n" "$*" >&2
    exit 1
}

error_gh() {
    if rg -qi "auth login|bad credentials|HTTP 401" "$stderr"; then
        bloqueo "$1: sesión gh sin autenticación válida"
    fi
    if rg -qi "HTTP 403|HTTP 404|could not resolve|resource not accessible" "$stderr"; then
        bloqueo "$1: PR o referencia no accesible en $repo"
    fi
    bloqueo "$1: consulta fallida, código $2"
}

verificar_local() {
    local sha estado
    sha=$(git rev-parse HEAD) || bloqueo "no se pudo leer HEAD"
    test "$sha" = "$ARQ_ENTREGA" || bloqueo "HEAD local $sha difiere de $ARQ_ENTREGA"
    test "$(git branch --show-current)" = "$rama" || bloqueo "rama local distinta de $rama"
    estado=$(git status --porcelain=v1 --untracked-files=all) || bloqueo "git status falló"
    test -z "$estado" || bloqueo "árbol local sucio"
}

leer_pr() {
    local rc
    PR=$(timeout 60s gh pr view 197 -R "$repo" \
        --json number,headRefName,headRefOid,statusCheckRollup 2>"$stderr") || {
        rc=$?
        error_gh "gh pr view 197" "$rc"
    }
    printf "%s\n" "$PR" | jq -e --arg rama "$rama" --arg sha "$ARQ_ENTREGA" \
        '"'"'.number == 197 and .headRefName == $rama and .headRefOid == $sha'"'"' >/dev/null || {
        printf "%s\n" "$PR" | jq -c "{number,headRefName,headRefOid}"
        bloqueo "el PR debe apuntar a $rama en $ARQ_ENTREGA"
    }
}

[[ "${ARQ_ENTREGA:-}" =~ ^[0-9a-f]{40}$ ]] || bloqueo "falta SHA inicial completo"
command -v gh >/dev/null || bloqueo "falta gh"
command -v jq >/dev/null || bloqueo "falta jq"
command -v timeout >/dev/null || bloqueo "falta timeout"
verificar_local
printf "CI_PR_197_INICIO repo=%s rama=%s sha=%s\n" "$repo" "$rama" "$ARQ_ENTREGA"

for intento in $(seq 1 60); do
    leer_pr
    if printf "%s\n" "$PR" | jq -e "(.statusCheckRollup // []) | length == 0" >/dev/null; then
        printf "Intento %s: aún no hay checks para %s\n" "$intento" "$ARQ_ENTREGA"
    else
        rc=0
        checks=$(timeout 60s gh pr checks 197 -R "$repo" --json name,bucket 2>"$stderr") || rc=$?
        printf "%s\n" "$checks" | jq -e '"'"'type == "array" and length > 0'"'"' >/dev/null \
            || error_gh "gh pr checks 197" "$rc"
        leer_pr
        printf "%s\n" "$checks" | jq -r '"'"'.[] | [.name,.bucket] | @tsv'"'"'
        if printf "%s\n" "$checks" | jq -e \
            '"'"'any(.[]; .bucket != "pass" and .bucket != "skipping" and .bucket != "pending")'"'"' >/dev/null; then
            bloqueo "hay checks fallidos, cancelados o en estado inesperado"
        fi
        if printf "%s\n" "$checks" | jq -e \
            '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping")'"'"' >/dev/null; then
            test "$rc" -eq 0 || error_gh "gh pr checks 197" "$rc"
            remoto=$(timeout 60s gh api "repos/$repo/git/ref/heads/$rama" --jq .object.sha 2>"$stderr") || {
                rc=$?
                error_gh "gh api git/ref/heads/$rama" "$rc"
            }
            test "$remoto" = "$ARQ_ENTREGA" || bloqueo "rama remota en $remoto, se esperaba $ARQ_ENTREGA"
            leer_pr
            verificar_local
            cantidad=$(printf "%s\n" "$checks" | jq length)
            printf "CI_PR_197_OK rama=%s sha=%s checks=%s arbol=limpio\n" "$rama" "$ARQ_ENTREGA" "$cantidad"
            exit 0
        fi
        test "$rc" -eq 0 || test "$rc" -eq 8 || error_gh "gh pr checks 197" "$rc"
        printf "Intento %s: checks pendientes para %s\n" "$intento" "$ARQ_ENTREGA"
    fi
    if test "$intento" -lt 60; then sleep 30; fi
done
bloqueo "agotada la espera con checks vacíos o pendientes para $ARQ_ENTREGA"
'
```

4. Verificar el registro antes de declarar la entrega. La última aparición de `CI_PR_197_OK` debe corresponder al SHA inicial y el pie inmediatamente siguiente debe decir `exit=0`. Comparar el registro con el espejo. Si el bloque falló, conservarlo y comunicar su línea `CI_PR_197_PENDIENTE`, junto con el comando afectado y el pie real.

```bash
awk -v sha="$ARQ_ENTREGA" '
    /^CI_PR_197_OK / {
        ok = index($0, " sha=" sha " ") && $0 ~ /checks=[1-9][0-9]* arbol=limpio$/
        if (getline <= 0 || $0 != "### VERIFICAR fin tarea=final rojo=0 exit=0") ok = 0
    }
    END { exit !ok }
' "$EVIDENCIA"
cmp "$EVIDENCIA" "$ESPEJO"
```

**Aceptación.** El bloque del arquitecto sale 0. El PR #197 y la referencia remota `feature/req-portal` apuntan al SHA completo certificado antes de los verdes. La lista de checks es no vacía y todos figuran en `pass` o `skipping`. El árbol local está limpio y el registro coincide con su espejo. Cualquier impedimento deja el cierre pendiente con evidencia explícita.

## Fuera de alcance

- Reimplementar las tareas cumplidas, cambiar la lógica del portal, borrar pruebas o reescribir los commits existentes.
- Cambios de hooks, carreras del puente GitHub, edición de clarificaciones, migraciones, dependencias, workflows, ARCOP, guards de cliente, Inertia o automatización del recifrado.
- Archivos de credenciales, llaves, `.env`, scripts del arquitecto, `base.txt`, evidencia anterior y edición manual del registro nuevo o su espejo.
- Docker, ajustes a `CARGA_MAX_*`, anidar `carga-segura`, suites completas locales, PHPStan completo, build local del portal y jobs nuevos.
- Publicación por el constructor, apertura de otro PR, merge y tags. La intervención remota corresponde al arquitecto o al responsable autorizado del PR existente.

## Crítica

Crítica: la cadena de críticos no tiene cuota hoy — Copilot sin créditos, DeepSeek con 402 y Opus no se llama
desde una sesión que no es de Claude; Antigravity responde `RESOURCE_EXHAUSTED` (429) en sus dos cuentas hasta
el 13 de diciembre. Se sella con `ARQ_CRITICA_PLAN=0` y este porqué. El contenido del plan es el del arquitecto
(v2 de la ronda 3 de Codex), sin cambios.

PLAN_LISTO
## Diagnóstico

- `feature/req-portal` está en `c1a91cf88c82457401a97735654bb007908dbd9b`, con árbol limpio. Sobre `5bb5be72a7cc9f33a106ca17c13431db7621253d` hay dos commits de corrección, cinco archivos modificados y un parche de 16.746 bytes. El tramo histórico `3b25cf94..81d511f6` contiene 11 commits y 39 rutas.
- Ambos modos reales del comando ya condicionan el `UPDATE` al valor leído. La condición `HEX(respuesta) = HEX(?)` funciona en los motores usados para la verificación anterior, pero PostgreSQL no ofrece `HEX(text)`. La excepción llega al mensaje fijo de fallo de escritura. La columna es `text`, el proyecto admite `pgsql` y ambos modos pasan por el mismo método privado. [CifrarRespuestas.php:47](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php:47) · [Migración:21](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/database/migrations/0004_create_req_clarificaciones_table.php:21) · [config/database.php:11](/home/cesar/ai-worktrees/hefesto-req-portal/config/database.php:11) · [Funciones binarias de PostgreSQL 17](https://www.postgresql.org/docs/17/functions-binarystring.html)
- El formulario nuevo ya pasa `fallar` a `PasoDescribir`. El paso propaga `SesionExpirada` y el asistente muestra la alerta y el enlace de ingreso. La regresión ejecuta el cliente HTTP real con un doble de `fetch` que devuelve 401. Se conserva esta implementación. [PasoDescribir.tsx:54](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx:54) · [Asistente.tsx:129](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/src/components/Asistente.tsx:129) · [sesion.test.tsx:65](/home/cesar/ai-worktrees/hefesto-req-portal/presets/modulos/requerimientos/portal/tests/sesion.test.tsx:65)
- En la evidencia anterior, el bloque inicial de SHA falló. Los verdes 1 a 7 se registraron antes de la primera certificación exitosa. Faltan los verdes focalizados y Pint previo al commit. Los escáneres finalmente acreditaron 39 y 16 archivos. El último bloque solo certificó Git local. [Verificación anterior:546](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:546) · [Verificación anterior:903](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:903) · [Verificación anterior:993](/home/cesar/.local/state/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/req-portal-defectos-r2-revision4/verificacion.espejo:993)
- El `vendor` local contiene Laravel `13.42.0` y Pest `4.7.8`. El lock fija Laravel `13.46.0`. El portal instalado usa React `19.3.1` y Vitest `5.1.2`. Están disponibles `whereRaw`, `getConnection`, `getDriverName` y `beforeExecuting` en el framework instalado. En este entorno faltan `pdo_pgsql`, los binarios de PostgreSQL 17 y una sesión `gh` autenticada para consultar el PR. Los resultados de PostgreSQL y CI quedan por acreditar. [composer.lock:3222](/home/cesar/ai-worktrees/hefesto-req-portal/composer.lock:3222) · [Builder.php:1292](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:1292) · [Builder.php:4834](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4834) · [Connection.php:1117](/home/cesar/ai-worktrees/hefesto-req-portal/vendor/laravel/framework/src/Illuminate/Database/Connection.php:1117)

## Patrones de diseño (Refactoring Guru)

**No**. El método de escritura existente solo necesita elegir un predicado SQL según el motor de su conexión.

## Cambios al plan

- Los dos commits de corrección anteriores se conservan. Esta ronda agrega **un commit PHP** con dos archivos. La revisión sigue mostrando los dos parches solicitados. El segundo conserva las cinco rutas autorizadas y el límite de 20.000 bytes. Ahora contiene tres commits, incluidos los dos que ya existen.
- El SHA de entrada es `c1a91cf8`. La base del parche acumulado de correcciones sigue siendo `5bb5be72`. La evidencia nueva usa `req-portal-defectos-r2-revision5`. Los verdes literales de las tareas 1 a 7 se conservan y se vuelven a registrar sobre el nuevo SHA, después de certificarlo.
- La tarea 2 incorpora el rojo y el verde de PostgreSQL real y conserva los nueve casos existentes en SQLite. La tarea 7 conserva el rojo histórico y exige el verde focalizado sobre el SHA nuevo. La tarea 8 reemplaza el cierre de CI por un bloque que registra cada impedimento y termina con una comprobación explícita del PR, la rama remota y el árbol local.
- Los conteos de pruebas y escáneres, los contratos de usuario y el criterio de CI se conservan.

### Preparación y orden de ejecución

Ejecutar desde la raíz en Bash. `M/` significa `presets/modulos/requerimientos/`, `P/` significa `presets/modulos/requerimientos/portal/` y `T/` significa `tests/Generador/Modulos/Requerimientos/`.

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision5
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=c1a91cf88c82457401a97735654bb007908dbd9b
EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
ESPEJO="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
test "$(git branch --show-current)" = feature/req-portal
test -z "$(git status --porcelain=v1 --untracked-files=all)"
test -f "$S/verificar.sh"
test ! -e "$EVIDENCIA"
test ! -e "$ESPEJO"
git check-ignore "$EVIDENCIA"
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r5.XXXXXX)"
```

Si falla una guarda, resolverla antes de continuar. Ejecutar primero la fase de implementación de la tarea 2, incluido el rojo PostgreSQL, Pint y el commit. Fijar `ARQ_ENTREGA` **después** del commit. Ejecutar el siguiente bloque antes de cualquier verde de las tareas 1 a 7. Sus tres líneas de evidencia y el pie `exit=0` deben estar presentes antes de seguir.

```bash
export ARQ_ENTREGA="$(git rev-parse HEAD)"
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
sha=$(git rev-parse HEAD)
printf "SHA inicial %s\n" "$sha"
test "$sha" = "$ARQ_ENTREGA"
test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
git status --porcelain=v1 --untracked-files=all > "$ARQ_TMP/estado-inicial"
test ! -s "$ARQ_TMP/estado-inicial"
printf "Árbol inicial limpio\n"
printf "Laravel instalado %s\n" "$(php -r '\''require "vendor/autoload.php"; echo Illuminate\Foundation\Application::VERSION;'\'')"
'
```

Salida esperada `SHA inicial <SHA completo>`, `Árbol inicial limpio`, `Laravel instalado <versión instalada>` y `### VERIFICAR fin tarea=final rojo=0 exit=0`. Después ejecutar en serie los bloques verdes de las tareas 1 a 7, en ese orden, y luego la tarea 8. Cada bloque debe terminar en `exit=0` antes de avanzar. Si se necesita otro commit, fijar el nuevo SHA y repetir la secuencia desde la certificación inicial con evidencia nueva. Conservar el registro del intento previo.

## Tarea 1: conservar el cifrado de `respuesta` con `CifradoCast`

**Archivos existentes.** `M/src/Models/RequerimientoClarificacion.php`, `T/Arranque.php` y `T/Portal/ClarificacionCifradaTest.php`. Cero archivos a crear o modificar. Conservar `'respuesta' => CifradoCast::class` y el arnés existente.

**Pruebas completas existentes.** Los tres archivos del comando.

```bash
bash "$S/verificar.sh" "$SLUG" 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php'
```

**Aceptación.** Salida 0 y cero fallos. La columna almacena un cifrado distinto del texto, `Crypt::decryptString()` recupera el original y un cifrado inválido produce `DecryptException`. El texto heredado sigue legible. API, vista previa, huella y conteo de pendientes conservan su comportamiento.

## Tarea 2: comparar los bytes de la respuesta en PostgreSQL

**Modificar exactamente** `M/src/Consola/CifrarRespuestas.php` y `T/Portal/CifrarRespuestasTest.php`. Conservar el registro en `M/src/RequerimientosServiceProvider.php` y la documentación en `M/README.md`.

### Fase de implementación, antes de fijar el SHA

1. Preparar el arnés PostgreSQL en el archivo de prueba. Añadir los imports `Hefesto\Modulos\Requerimientos\RequerimientosServiceProvider` y `Tests\Generador\Modulos\Requerimientos\Arranque`. Sustituir **solo** el `beforeEach` existente por este bloque completo. Los nueve casos ya escritos conservan su cuerpo. El arnés nuevo ejecuta esos mismos casos contra un servidor real con una tabla temporal que reproduce las tres columnas usadas por el comando y las pruebas.

```php
beforeEach(function (): void {
    if (getenv('ARQ_RECIFRADO_PG') === '1') {
        expect(DB::connection()->getPdo()->getAttribute(PDO::ATTR_DRIVER_NAME))->toBe('pgsql');

        Arranque::registrarAutoload();
        config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
        app()->forgetInstance('encrypter');
        Crypt::clearResolvedInstance('encrypter');
        app()->register(RequerimientosServiceProvider::class);

        DB::beginTransaction();
        $this->beforeApplicationDestroyed(function (): void {
            DB::rollBack();
        });
        DB::statement('CREATE TEMPORARY TABLE req_clarificaciones (
            id BIGINT PRIMARY KEY,
            respuesta TEXT,
            respondido_en TIMESTAMP
        ) ON COMMIT DROP');

        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
        DB::table('req_clarificaciones')->insert([
            ['id' => 1, 'respuesta' => EN_CLARO],
            ['id' => 2, 'respuesta' => Crypt::encryptString('ya cifrada')],
            ['id' => 3, 'respuesta' => null],
            ['id' => 4, 'respuesta' => ''],
        ]);
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
        DB::table('req_clarificaciones')->where('id', $this->ids['claro'])->update(['respuesta' => EN_CLARO]);
        DB::table('req_clarificaciones')->where('id', $this->ids['cifrada'])->update(['respuesta' => Crypt::encryptString('ya cifrada')]);
        DB::table('req_clarificaciones')->where('id', $this->ids['nula'])->update(['respuesta' => null]);
        DB::table('req_clarificaciones')->where('id', $this->ids['vacia'])->update(['respuesta' => '']);
    }

    $this->cruda = fn (string $k): ?string => DB::table('req_clarificaciones')->where('id', $this->ids[$k])->value('respuesta');
    $this->todas = fn (): array => DB::table('req_clarificaciones')->orderBy('id')->pluck('respuesta', 'id')->all();
    $this->cifradaCruda = (string) ($this->cruda)('cifrada');
    $this->tenant = null;
});
```

**Pruebas completas existentes que ejecuta el nuevo arnés.** Escritura e idempotencia al cifrar, escritura al revertir, edición intercalada al cifrar y edición intercalada con rollback al revertir. El primer conflicto comprueba la edición y su fecha de respuesta. El segundo observa la primera fila descifrada dentro de la transacción antes de verificar que el rollback restituye las filas. Mantener también los casos de simulación, cifrado inválido y salida reservada. [CifrarRespuestasTest.php:46](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:46) · [CifrarRespuestasTest.php:72](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:72) · [CifrarRespuestasTest.php:124](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:124) · [CifrarRespuestasTest.php:161](/home/cesar/ai-worktrees/hefesto-req-portal/tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php:161)

2. Ejecutar el rojo con los binarios de PostgreSQL 17 y `pdo_pgsql` en un runner de pruebas autorizado. `ARQ_PG_BIN` es el directorio que contiene `initdb`, `pg_ctl`, `postgres` y `createdb`. El valor por defecto corresponde a Debian. Si el runner no tiene ese runtime, registrar el prerrequisito faltante y trasladar esta verificación a un runner que lo tenga. El bloque usa un clúster desechable, autenticación `peer` y un socket privado sin escucha TCP. [Opciones de initdb](https://www.postgresql.org/docs/17/app-initdb.html) · [Autenticación de PostgreSQL](https://www.postgresql.org/docs/17/auth-pg-hba-conf.html)

```bash
export ARQ_PG_BIN="${ARQ_PG_BIN:-/usr/lib/postgresql/17/bin}"
ARQ_CMD_PG=$(cat <<'BASH'
set -euo pipefail
for bin in initdb pg_ctl postgres createdb; do
    test -x "$ARQ_PG_BIN/$bin" || { printf "Falta binario PostgreSQL 17: %s\n" "$bin"; exit 2; }
done
pgversion=$("$ARQ_PG_BIN/postgres" --version)
printf "%s\n" "$pgversion"
[[ "$pgversion" =~ \(PostgreSQL\ v?17\. ]] || exit 2
php -r 'exit(extension_loaded("pdo_pgsql") ? 0 : 1);' || { printf "Falta pdo_pgsql\n"; exit 2; }
test "$(id -u)" -ne 0 || { printf "Ejecutar initdb como usuario sin privilegios\n"; exit 2; }

pg=$(mktemp -d /tmp/req-portal-pg.XXXXXX)
"$ARQ_PG_BIN/initdb" -D "$pg/data" --no-locale --encoding=UTF8 --auth-local=peer --auth-host=reject
trap '"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -m fast -w stop >/dev/null 2>&1 || true' EXIT
"$ARQ_PG_BIN/pg_ctl" -D "$pg/data" -l "$pg/postgres.log" -o "-h \"\" -k $pg -p 55432" -w start
PGPASSFILE=/dev/null "$ARQ_PG_BIN/createdb" -h "$pg" -p 55432 -U "$(id -un)" sistema_test
ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_URL= DB_HOST="$pg" DB_PORT=55432 \
    DB_DATABASE=sistema_test DB_USERNAME="$(id -un)" DB_PASSWORD= PGPASSFILE=/dev/null \
    APP_CONFIG_CACHE="$pg/config-inexistente.php" \
    ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php \
    --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
BASH
)
bash "$S/verificar.sh" "$SLUG" 2 --rojo "$ARQ_CMD_PG"
```

El rojo válido muestra PostgreSQL 17, los cuatro casos seleccionados y fallos en las expectativas de escritura o conflicto. El pie debe mostrar `rojo=1 exit=1`. Un fallo de arranque, de fixture o de conexión requiere corregir el entorno y repetir el rojo antes de tocar producción.

3. Actualizar el comentario del método privado para describir la comparación por bytes según el motor. Sustituir su cuerpo con el siguiente fragmento exacto.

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

Conservar ambas llamadas al método, los lotes de 500, la firma pública y las opciones. En cifrado real, una escritura afectada aumenta el conteo y un conflicto interrumpe el recorrido con el mensaje por ID. En reversión real, un conflicto o cifrado inválido fuerza el rollback dentro de la transacción existente. Conservar ambas simulaciones, el mensaje fijo de `QueryException` y la prohibición de emitir el contenido de las respuestas, los bindings o el detalle de la excepción.

4. Ejecutar Pint mientras los dos archivos PHP estén modificados y **antes** de agregar al índice o hacer commit. El bloque imprime el inventario y valida que Pint corra sobre los dos PHP.

```bash
bash "$S/verificar.sh" "$SLUG" 2 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
git status --short
git diff --quiet --cached
git diff --name-only -- "*.php" > "$ARQ_TMP/php-pint"
printf "%s\n" \
  presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php \
  tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php \
  | diff -u - "$ARQ_TMP/php-pint"
vendor/bin/pint --dirty --format agent
'
```

Salida esperada 0, dos rutas en `git status --short` y Pint exitoso. Luego crear el commit.

```bash
git add -- \
  presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php \
  tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php
git diff --cached --check
git commit -m 'fix(requerimientos): compara la respuesta por bytes también en PostgreSQL'
```

### Verificación verde, después de certificar el SHA y ejecutar la tarea 1

Ejecutar los tres bloques en este orden. Si cambia de sesión, volver a definir `ARQ_CMD_PG` con el mismo contenido.

```bash
bash "$S/verificar.sh" "$SLUG" 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php'
bash "$S/verificar.sh" "$SLUG" 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php --filter='\''una edición intercalada'\'''
bash "$S/verificar.sh" "$SLUG" 2 "$ARQ_CMD_PG"
```

**Aceptación.** Los tres bloques salen 0. El primero incluye los nueve casos del comando, incluidos los dos datasets de cifrado inválido. El segundo aprueba exactamente dos casos y conserva el filtro literal del rojo histórico. El tercero aprueba cuatro casos, incluido un `UPDATE` exitoso y un conflicto en cada modo, y acredita PostgreSQL 17. Las simulaciones dejan intactas las filas. Los fallos indican el ID cuando corresponde y resguardan el contenido.

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Archivos existentes.** `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md`, `T/Soporte/EscenarioGitHub.php`, `T/GitHubClienteTest.php`, `T/ReposPorTenantTest.php` y `T/SincronizarTrazasTest.php`. Cero archivos a crear o modificar.

`REQUERIMIENTOS_GITHUB_REPOS` conserva `tenant:sistema=owner/repo`, con `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` para tenant y `/^[a-z0-9][a-z0-9_-]{0,63}\z/` para sistema. Gana la primera entrada válida por par. Se excluyen el formato anterior, destinos inválidos y `nuevo_modulo`. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` quedan acotados al tenant. El puente pasa `$r->tenant_id`. `contiene(string $fullName): ?RepoGitHub` conserva su alcance para webhook y sincronizador.

**Pruebas completas existentes.** Los diez archivos del comando.

```bash
bash "$S/verificar.sh" "$SLUG" 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php'
```

**Aceptación.** Salida 0, cero fallos. Pasan los casos de rama tomada por otro tenant, bloqueo 423 y liberación del candado ante fallo de GitHub. Cada tenant solo lista y resuelve sus destinos y el puente emplea el tenant del requerimiento.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino`

**Archivos existentes.** `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md`, `T/Portal/ArranquePortal.php`, `T/Portal/PortalSistemasTest.php`, `T/Portal/PortalRequerimientosTest.php` y `T/Portal/ContratoOpenApiTest.php`. Cero archivos a crear o modificar.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` conserva `Gate::authorize('create', Requerimiento::class)` y `Route::name('sistemas')->get('sistemas', SistemasController::class);`. `data` contiene `slug` y `etiqueta`, más `nuevo_modulo` para un tenant habilitado. `Rule::in($permitidos)` se deriva del mismo tenant en `store`. OpenAPI mantiene `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$` para `sistema_destino`.

**Pruebas completas existentes.** Los archivos de ambos comandos, incluido el caso de cuerpos reales de vista previa y comprobante en `ContratoOpenApiTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
bash "$S/verificar.sh" "$SLUG" 4 'cd presets/modulos/requerimientos/portal && npm run api:check && node --test tests/drift.test.mjs'
```

**Aceptación.** Ambos salen 0. Pest y Node reportan cero fallos y `api:check` confirma la correspondencia de tipos. El cliente puede elegir destinos propios y `nuevo_modulo` cuando corresponda. La respuesta omite owner, repo y tenant.

## Tarea 5: conservar el selector y el aviso de datos personales

**Archivos existentes.** `P/src/lib/api.ts`, `P/src/components/pasos/PasoDescribir.tsx`, `P/tests/paso-describir.test.tsx` y `P/tests/asistente.test.tsx`. Cero archivos a crear o modificar.

`sistemas(): Promise<SistemaDestino[]>` pide `GET /sistemas`. El selector muestra etiquetas y envía slugs. Conservar la opción vacía, el selector deshabilitado en carga, el foco al primer error y el aviso de privacidad. Para fallos genéricos, conservar el aviso de recarga y bloquear el envío.

**Pruebas completas existentes.** Los tres archivos Vitest del comando, incluido `ApiError(500)` en `paso-describir.test.tsx`.

```bash
bash "$S/verificar.sh" "$SLUG" 5 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 5 '! grep -rniE "vecino|municipal" presets/modulos/requerimientos/portal/src'
```

**Aceptación.** Ambos salen 0. Tres archivos Vitest, 20 pruebas aprobadas, TypeScript sin errores y cero coincidencias en `grep`. El 500 muestra «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y el formulario bloquea el envío.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos existentes.** `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/mis-requerimientos.test.tsx`, `P/tests/api-paginacion.test.ts`, `P/tests/seguimiento.test.tsx`, `T/Portal/PortalListadoTest.php` y `T/Portal/PortalPaginacionTest.php`. Cero archivos a crear o modificar.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. El componente usa `meta.last_page` a través de `ultimaPagina`, carga la página pedida y conserva el flujo de seguimiento.

**Pruebas completas existentes.** Los archivos de ambos comandos, incluido el caso de vista previa y comprobante en `ContratoOpenApiTest.php`.

```bash
bash "$S/verificar.sh" "$SLUG" 6 'cd presets/modulos/requerimientos/portal && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
bash "$S/verificar.sh" "$SLUG" 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php'
```

**Aceptación.** Ambos salen 0. Tres archivos Vitest, 16 pruebas aprobadas y TypeScript sin errores. Pest comprueba dos páginas, todos los registros propios y la exclusión de registros ajenos del resultado y del conteo.

## Tarea 7: acreditar el ingreso al vencer la sesión en el formulario nuevo

**Archivos existentes.** `P/src/components/pasos/PasoDescribir.tsx`, `P/src/components/Asistente.tsx` y `P/tests/sesion.test.tsx`. Cero archivos a crear o modificar. Conservar también `P/src/components/pasos/PasoAprobar.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `P/tests/paso-aprobar-copia.test.tsx` y `M/README.md`.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, su propagación desde el efecto vigente y `alVencerSesion={fallar}` en el asistente. El enlace usa `urlDeInicioDeSesion()`. `sesion.ts` conserva `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, el default `/login` para ausencia o valor vacío y el rechazo de valores inválidos en `loginDeBuild`. El layout conserva `<meta name="hefesto-login" content={login} />`. El portapapeles conserva `role="status"`, `aria-live="polite"` y el aviso de copia manual.

**Prueba focalizada completa existente.** Conservarla en `describe('ruta de inicio de sesión', ...)`, con los imports y el helper `meta` del archivo.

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

Registrar primero los verdes literales y enseguida el verde focalizado.

```bash
bash "$S/verificar.sh" "$SLUG" 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-aprobar-copia.test.tsx tests/sesion.test.tsx tests/asistente.test.tsx && npm run check'
bash "$S/verificar.sh" "$SLUG" 7 '! grep -rn "\"/login\"\|href=\"/login\"" presets/modulos/requerimientos/portal/src/components'
bash "$S/verificar.sh" "$SLUG" 7 'cd presets/modulos/requerimientos/portal && npx vitest run tests/sesion.test.tsx -t '\''ofrece el ingreso configurado si GET sistemas responde 401'\'''
```

**Aceptación.** Los tres bloques salen 0. La suite amplia aprueba 32 pruebas en tres archivos, TypeScript queda sin errores y `grep` produce cero coincidencias. El bloque focalizado aprueba **una** prueba. Sin `codigo`, el 401 de `/sistemas` muestra el ingreso configurado. Se conservan los casos de copia, ruta inválida, `loginDeBuild` y layout.

## Tarea 8: acreditar el diff, los escáneres y el CI del mismo SHA

**Archivos.** Cero cambios versionados. `verificar.sh` crea `.superpowers/minimax/req-portal-defectos-r2-revision5/verificacion.txt` y su espejo. Los parches, inventarios y archivos de escáner se escriben en `ARQ_TMP`.

### 8.1. Acreditar el alcance de ambos parches

Usar `ARQ_ENTRADA..ARQ_ENTREGA` para identificar el cambio nuevo y `ARQ_BASE..ARQ_ENTREGA` para revisar el parche acumulado. Entregar ambos parches del bloque, incluidos los nombres y sus tamaños en bytes.

```bash
bash "$S/verificar.sh" "$SLUG" 8 '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
test "$(git rev-parse HEAD^)" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git merge-base --is-ancestor "$ARQ_BASE" "$ARQ_ENTREGA"
test "$(git rev-list --count 3b25cf94..81d511f6)" -eq 11
test "$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")" -eq 3
git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39

php_comando=presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php
php_prueba=tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php
diff -u <(printf "%s\n" "$php_comando" "$php_prueba" | LC_ALL=C sort) \
  <(git diff --no-renames --name-only "$ARQ_ENTRADA" "$ARQ_ENTREGA" | LC_ALL=C sort)
diff -u <(printf "%s\n" \
  presets/modulos/requerimientos/portal/src/components/Asistente.tsx \
  presets/modulos/requerimientos/portal/src/components/pasos/PasoDescribir.tsx \
  presets/modulos/requerimientos/portal/tests/sesion.test.tsx \
  "$php_comando" "$php_prueba" | LC_ALL=C sort) \
  <(LC_ALL=C sort "$ARQ_TMP/ronda.txt")

git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
test "$(wc -c < "$ARQ_TMP/02-correcciones.patch")" -lt 20000
git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
git log --reverse --format="%h %s" 3b25cf94..81d511f6
git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
wc -c "$ARQ_TMP/01-siete-tareas.patch" "$ARQ_TMP/02-correcciones.patch"
'
```

**Aceptación.** Salida 0, 11 commits históricos, tres commits acumulados, dos rutas PHP nuevas respecto de la entrada y cinco rutas respecto de la base de revisión. El parche acumulado pesa menos de 20.000 bytes. Los commits independientes se identifican en el inventario y quedan fuera de ambos parches.

### 8.2. [REPETIDO] Escanear una copia verificada de los 39 archivos

1. Materializar cada ruta con `git archive` desde `ARQ_ENTREGA`. Comparar el objeto Git de cada copia con el objeto de esa ruta en el commit. Crear los dos inventarios antes de invocar los escáneres.

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
LC_ALL=C sort -u "$ARQ_TMP/alcance.txt" "$ARQ_TMP/ronda.txt" > "$ARQ_TMP/escaneo.txt"
mapfile -t archivos < "$ARQ_TMP/escaneo.txt"
test "${#archivos[@]}" -eq 39
for ruta in "${archivos[@]}"; do
    case "$ruta" in
        presets/modulos/requerimientos/*|tests/Generador/Modulos/Requerimientos/*) ;;
        *) printf "Ruta inesperada: %s\n" "$ruta"; exit 1 ;;
    esac
    case "$ruta" in
        *.php|*.ts|*.tsx|*.astro|*/README.md|*/resources/openapi/requerimientos-v1.json) ;;
        *) printf "Extensión inesperada: %s\n" "$ruta"; exit 1 ;;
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
grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" \
    | grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
printf "SHA %s\nSeguridad: 39 rutas\n" "$ARQ_ENTREGA"
cat "$ARQ_TMP/escaneo.txt"
printf "Patrones con Semgrep: 16 rutas\n"
cat "$ARQ_TMP/patrones.txt"
'
```

2. Pasar a ambos escáneres únicamente el directorio de copia. Los filtros publican conteos y metadatos. `pipefail` exige éxito del escáner y del filtro.

```bash
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" | jq -e "if .archivos_analizados == 39 and .altos == 0 then {alcance,archivos_analizados,altos,medios} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" | jq -e "if .archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0 then {alcance,archivos_analizados,semgrep,por_severidad,no_analizados} else error(\"alcance incompleto o hallazgos altos\") end"'
bash "$S/verificar.sh" "$SLUG" final 'set -euo pipefail; test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"; test -z "$(git status --porcelain=v1 --untracked-files=all)"; printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación.** Los cuatro bloques salen 0. Seguridad acredita 39 rutas y cero altos. Patrones acredita 16 archivos, Semgrep activo, `no_analizados: []` y cero altos. El bloque posterior a los escáneres acredita el mismo SHA y árbol limpio. Un escaneo de cero archivos falla.

### 8.3. [REPETIDO] Cerrar el PR #197 con evidencia emitida por el arquitecto

1. El arquitecto recupera el **SHA literal de 40 caracteres** que aparece como `SHA inicial` en la evidencia nueva. Si cambia de sesión, vuelve a definir `S`, `SLUG`, `EVIDENCIA` y exporta ese SHA como `ARQ_ENTREGA`. Usa el mismo checkout y un `ARQ_TMP` externo disponible para guardar stderr de `gh`. El SHA proviene de la evidencia inicial, pues derivarlo nuevamente de `HEAD` podría acreditar otro commit.
2. Ejecuta el bloque siguiente aunque se espere un fallo de acceso o publicación. Si falta publicación, el responsable autorizado publica ese commit en `feature/req-portal`. Si falta acceso, el arquitecto repite en una sesión autorizada con el mismo SHA. El constructor entrega la evidencia local al arquitecto. Una comprobación local sola deja el cierre pendiente.
3. El bloque vincula el PR al SHA antes y después de consultar los checks. También contrasta el SHA con la referencia real de `feature/req-portal` en el remoto canónico. Espera si aún no hay checks o si están pendientes. Un fallo, cancelación, estado inesperado o impedimento de consulta produce un pie no cero. `gh pr checks` puede devolver 8 con checks pendientes. [Manual de `gh pr checks`](https://cli.github.com/manual/gh_pr_checks)

```bash
bash "$S/verificar.sh" "$SLUG" final '
set -euo pipefail
repo=Hefesto-spa/hefesto-scaffold
rama=feature/req-portal
stderr="$ARQ_TMP/pr-197.stderr"

bloqueo() {
    printf "CI_PR_197_PENDIENTE: %s\n" "$*" >&2
    exit 1
}

error_gh() {
    if rg -qi "auth login|bad credentials|HTTP 401" "$stderr"; then
        bloqueo "$1: sesión gh sin autenticación válida"
    fi
    if rg -qi "HTTP 403|HTTP 404|could not resolve|resource not accessible" "$stderr"; then
        bloqueo "$1: PR o referencia no accesible en $repo"
    fi
    bloqueo "$1: consulta fallida, código $2"
}

verificar_local() {
    local sha estado
    sha=$(git rev-parse HEAD) || bloqueo "no se pudo leer HEAD"
    test "$sha" = "$ARQ_ENTREGA" || bloqueo "HEAD local $sha difiere de $ARQ_ENTREGA"
    test "$(git branch --show-current)" = "$rama" || bloqueo "rama local distinta de $rama"
    estado=$(git status --porcelain=v1 --untracked-files=all) || bloqueo "git status falló"
    test -z "$estado" || bloqueo "árbol local sucio"
}

leer_pr() {
    local rc
    PR=$(timeout 60s gh pr view 197 -R "$repo" \
        --json number,headRefName,headRefOid,statusCheckRollup 2>"$stderr") || {
        rc=$?
        error_gh "gh pr view 197" "$rc"
    }
    printf "%s\n" "$PR" | jq -e --arg rama "$rama" --arg sha "$ARQ_ENTREGA" \
        '"'"'.number == 197 and .headRefName == $rama and .headRefOid == $sha'"'"' >/dev/null || {
        printf "%s\n" "$PR" | jq -c "{number,headRefName,headRefOid}"
        bloqueo "el PR debe apuntar a $rama en $ARQ_ENTREGA"
    }
}

[[ "${ARQ_ENTREGA:-}" =~ ^[0-9a-f]{40}$ ]] || bloqueo "falta SHA inicial completo"
command -v gh >/dev/null || bloqueo "falta gh"
command -v jq >/dev/null || bloqueo "falta jq"
command -v timeout >/dev/null || bloqueo "falta timeout"
verificar_local
printf "CI_PR_197_INICIO repo=%s rama=%s sha=%s\n" "$repo" "$rama" "$ARQ_ENTREGA"

for intento in $(seq 1 60); do
    leer_pr
    if printf "%s\n" "$PR" | jq -e "(.statusCheckRollup // []) | length == 0" >/dev/null; then
        printf "Intento %s: aún no hay checks para %s\n" "$intento" "$ARQ_ENTREGA"
    else
        rc=0
        checks=$(timeout 60s gh pr checks 197 -R "$repo" --json name,bucket 2>"$stderr") || rc=$?
        printf "%s\n" "$checks" | jq -e '"'"'type == "array" and length > 0'"'"' >/dev/null \
            || error_gh "gh pr checks 197" "$rc"
        leer_pr
        printf "%s\n" "$checks" | jq -r '"'"'.[] | [.name,.bucket] | @tsv'"'"'
        if printf "%s\n" "$checks" | jq -e \
            '"'"'any(.[]; .bucket != "pass" and .bucket != "skipping" and .bucket != "pending")'"'"' >/dev/null; then
            bloqueo "hay checks fallidos, cancelados o en estado inesperado"
        fi
        if printf "%s\n" "$checks" | jq -e \
            '"'"'all(.[]; .bucket == "pass" or .bucket == "skipping")'"'"' >/dev/null; then
            test "$rc" -eq 0 || error_gh "gh pr checks 197" "$rc"
            remoto=$(timeout 60s gh api "repos/$repo/git/ref/heads/$rama" --jq .object.sha 2>"$stderr") || {
                rc=$?
                error_gh "gh api git/ref/heads/$rama" "$rc"
            }
            test "$remoto" = "$ARQ_ENTREGA" || bloqueo "rama remota en $remoto, se esperaba $ARQ_ENTREGA"
            leer_pr
            verificar_local
            cantidad=$(printf "%s\n" "$checks" | jq length)
            printf "CI_PR_197_OK rama=%s sha=%s checks=%s arbol=limpio\n" "$rama" "$ARQ_ENTREGA" "$cantidad"
            exit 0
        fi
        test "$rc" -eq 0 || test "$rc" -eq 8 || error_gh "gh pr checks 197" "$rc"
        printf "Intento %s: checks pendientes para %s\n" "$intento" "$ARQ_ENTREGA"
    fi
    if test "$intento" -lt 60; then sleep 30; fi
done
bloqueo "agotada la espera con checks vacíos o pendientes para $ARQ_ENTREGA"
'
```

4. Verificar el registro antes de declarar la entrega. La última aparición de `CI_PR_197_OK` debe corresponder al SHA inicial y el pie inmediatamente siguiente debe decir `exit=0`. Comparar el registro con el espejo. Si el bloque falló, conservarlo y comunicar su línea `CI_PR_197_PENDIENTE`, junto con el comando afectado y el pie real.

```bash
awk -v sha="$ARQ_ENTREGA" '
    /^CI_PR_197_OK / {
        ok = index($0, " sha=" sha " ") && $0 ~ /checks=[1-9][0-9]* arbol=limpio$/
        if (getline <= 0 || $0 != "### VERIFICAR fin tarea=final rojo=0 exit=0") ok = 0
    }
    END { exit !ok }
' "$EVIDENCIA"
cmp "$EVIDENCIA" "$ESPEJO"
```

**Aceptación.** El bloque del arquitecto sale 0. El PR #197 y la referencia remota `feature/req-portal` apuntan al SHA completo certificado antes de los verdes. La lista de checks es no vacía y todos figuran en `pass` o `skipping`. El árbol local está limpio y el registro coincide con su espejo. Cualquier impedimento deja el cierre pendiente con evidencia explícita.

## Fuera de alcance

- Reimplementar las tareas cumplidas, cambiar la lógica del portal, borrar pruebas o reescribir los commits existentes.
- Cambios de hooks, carreras del puente GitHub, edición de clarificaciones, migraciones, dependencias, workflows, ARCOP, guards de cliente, Inertia o automatización del recifrado.
- Archivos de credenciales, llaves, `.env`, scripts del arquitecto, `base.txt`, evidencia anterior y edición manual del registro nuevo o su espejo.
- Docker, ajustes a `CARGA_MAX_*`, anidar `carga-segura`, suites completas locales, PHPStan completo, build local del portal y jobs nuevos.
- Publicación por el constructor, apertura de otro PR, merge y tags. La intervención remota corresponde al arquitecto o al responsable autorizado del PR existente.

PLAN_LISTO
