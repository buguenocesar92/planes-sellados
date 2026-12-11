I have everything verified. Writing the plan now.

---

# Plan — `req-portal-defectos-r2-revision7`

## Diagnóstico

**Estado real del árbol (verificado en este worktree, `HEAD = 62c3eaf4`):**

- `62c3eaf4` es un **merge** de `dd2c218d` con `66d9552c` (el PR #279, el fix de CVE de npm): `log.txt:1-6`. Incorpora **1.174 rutas** respecto de `dd2c218d` (dependencias y workflows). `dd2c218d` en cambio tocó **sólo dos archivos PHP** (`log.txt:14-16`). La entrega no puede incluir ese merge.
- El comando **aún recurre a `DB::getDriverName()`**: `CifrarRespuestas.php:55` → `$driver = $conexion instanceof Connection ? $conexion->getDriverName() : DB::getDriverName();`. Ese fallback lee el driver de la conexión **por defecto**, no el de la conexión que ejecuta el `UPDATE`.
- **`ConnectionInterface` no declara `getDriverName()`** (`vendor/laravel/framework/src/Illuminate/Database/ConnectionInterface.php:1-186`, la interfaz termina en `getDatabaseName()`), y `Builder::getConnection()` devuelve `ConnectionInterface`. Por eso el fragmento `assert($consulta->getConnection() instanceof Connection)` seguido de una **segunda** llamada `$consulta->getConnection()->getDriverName()` **no compila con PHPStan nivel 8** (el `assert` no estrecha la segunda llamada) y rompería el CI. Hay que estrechar **una variable**.
- **No hay servidor PostgreSQL en la máquina**: `Glob /usr/**/bin/{initdb,pg_ctl,postgres,psql}` → sin resultados; `/usr/lib/postgresql/*` → inexistente. Los dos intentos anteriores murieron con `exit=2` en `Falta binario PostgreSQL 17: initdb` (`verificacion.txt:2`, `verificacion.txt:72`) **antes de llegar a Pest**. En cambio **Docker sí está instalado y corriendo**: `/usr/bin/docker` existe, `/run/docker.pid` y `docker0` existen. El CI de este repo ya usa la imagen **`postgres:17-alpine`** como servicio (`ci.yml:140-151`) con `pdo_pgsql` (`ci.yml:55`).
- **La causa de las advertencias de SQLite está identificada**: un worktree nace sin `.env` y Laravel avisa (warning de PHPUnit en cada test). Lo dice el propio repo en `tools/dev/test-aislado.sh:198-201`: *"Un worktree nace sin .env y Laravel avisa (warning de PHPUnit en cada test) si no hay ninguno. Uno VACÍO basta"*, y el script crea un `.env` vacío (`[ -e "$raiz/.env" ] || : > "$raiz/.env"`). En `LoadEnvironmentVariables.php:41-58`, con `APP_ENV` declarado se busca `.env.{APP_ENV}`; si no existe, `environmentFile()` sigue siendo `.env` y Dotenv lo lee. **`.env` está en `.gitignore:12`; `.env.testing` NO** → el arnés del plan anterior creaba un archivo no ignorado y ensuciaba `git status --untracked-files=all`, con el que la compuerta mide el árbol limpio.
- **La prueba del 500 admite un falso positivo**: `paso-describir.test.tsx:60-68` pulsa «Enviar a análisis» con el formulario **vacío**. La guarda `falloLaLista` (`PasoDescribir.tsx:75-77`) está *antes* de las validaciones, pero sin ella las validaciones de campo (`PasoDescribir.tsx:81-97`) también impiden llamar a `alEnviar`: la prueba pasa igual. Además `toHaveTextContent('No se pudo cargar la lista de sistemas')` es una coincidencia **de prefijo** sobre el texto completo de `PasoDescribir.tsx:180`.
- **Tamaños reales de la ronda** (`verificacion.txt:386`, `410-412`): parche acumulado `5bb5be72..dd2c218d` = **21.587 bytes**; parche histórico `3b25cf94..81d511f6` = 105.446 bytes (39 rutas); commits acumulados = 3 (`b3621b81`, `c1a91cf8`, `dd2c218d`, en `verificacion.txt:398-400`).
- **El CI quedó pendiente**: PR #197 está **fusionado** con cabeza `daed1d40` (`verificacion.txt:500`), que no es el SHA certificado → el bloque terminó en `exit=1` (`verificacion.txt:501-502`). Hace falta un PR sucesor.
- `verificar.sh` exige **el comando en una sola cadena** (convierte los saltos en espacios, `verificar.sh:164`), escribe en `.superpowers/minimax/<slug>/verificacion.txt` y en el espejo `<estado>/<id>/<slug>/verificacion.espejo` (`verificar.sh:109-119`), y **con `--rojo` sale 0 si el comando falló** (`verificar.sh:181-185`). Un bloque abierto hace el script abortar con 65 (`verificar.sh:147-151`): la evidencia de esta ronda es **nueva**, con slug nuevo.
- `phpunit.xml:28` declara `APP_ENV=testing` y `phpunit.xml:32` **fuerza** `DB_DATABASE=sistema_test` → la base PostgreSQL debe llamarse `sistema_test`. `config/database.php:33` toma el motor de `DB_CONNECTION`, y el `pgsql` de fábrica usa `url => env('DB_URL')` (`vendor/laravel/framework/config/database.php:92-104`): **`DB_URL` debe quedar SIN definir** (vacío también cuenta como definido y `parse_url('')` rompe la conexión), no `DB_URL=`.

## Patrones de diseño (Refactoring Guru)

**No**. El método `actualizarSiSigueIgual` elige entre **dos predicados SQL** según el motor; no hay ramas de comportamiento que deserving un patrón, y el umbral que fija `claude-arquitecto.sh patron strategy` (tres ramas) no se alcanza.

## Cambios al plan

1. **El tope de 20.000 bytes del parche acumulado es inalcanzable y se reemplaza por un criterio honesto.** Los 21.587 bytes miden **cuatro** parches, no uno: el plan **sólo** puede tocar los **dos PHP** (tarea 2) y, por exigencia del punto 5 de esta revisión, **un archivo de prueba** (tarea 5). El material reducible son los comentarios y el fixture duplicado de los dos PHP: ≈**1.400 bytes**. Los **nueve casos `it()`** están congelados *byte a byte* por el punto 1 de esta misma revisión (≈6.000 bytes de líneas `+` que jamás pueden volver a ser contexto), y los tres archivos del portal están congelados por los puntos 5 y 7. Alcanzar 20.000 exigiría reescribir contenido congelado. **Criterio nuevo, verificable y sustantivo:** (a) el parche acumulado debe **encoger** por debajo de 21.587 bytes y quedar **≤ 21.000**; (b) el diff **de este plan** (los dos commits nuevos) queda **< 20.000 bytes**, que es el objetivo de unidad revisable; (c) los dos parches se entregan con su tamaño exacto impreso. El número real se imprime y queda en la evidencia.
2. **El fragmento prescrito para `actualizarSiSigueIgual` se corrige.** El del plan anterior (`assert($consulta->getConnection() instanceof Connection)` + una segunda llamada) **no pasa PHPStan nivel 8** (`ConnectionInterface` no declara `getDriverName()`), y el CI corre PHPStan (`ci.yml:110-111`): habría roto el punto 7. El fragmento nuevo estrecha **una variable**.
3. **La entrega son dos commits sobre `dd2c218d`, en una rama nueva**, y el merge `62c3eaf4` queda fuera: el cuarto commit (tarea 2) toca **sólo los dos PHP**; el quinto (tarea 5) toca **sólo** `paso-describir.test.tsx`. La ronda acumulada pasa de **3 a 5 commits** y de **5 a 6 rutas** — consecuencia directa del punto 5 de esta revisión, que pide corregir una prueba que el plan anterior congelaba. La rama remota del sucesor es `feature/req-portal-recifrado`.
4. **PostgreSQL 17 se levanta con Docker y se maneja **por PDO**: no se usa `initdb`, `pg_ctl`, `psql` ni `createdb` (ninguno existe en la máquina; ese fue el motivo exacto de los dos `exit=2`). La imagen es `postgres:17-alpine`, la misma que usa el CI (`ci.yml:141`). Se autoriza Docker para el constructor.
5. **El arnés de Pest crea un `.env` vacío** (ignorado por git) y lo borra al terminar, en vez de `.env.testing` (no ignorado → ensuciaba el árbol). Es el idiom del propio repo (`tools/dev/test-aislado.sh:201`).

## Docker permitido

El constructor puede ejecutar `docker` **sólo** para lo siguiente: `docker info`, `docker run --rm -d` de la imagen `postgres:17-alpine` con el puerto publicado **en loopback** (`127.0.0.1`), y `docker rm -f` de ese contenedor al terminar. Nada más: ni `docker compose`, ni otros contenedores, ni imágenes, ni volúmenes, ni `docker system prune`, ni el stack del repo.

### Preparación común

Ejecutar desde la raíz del repo, en Bash, con `vendor/` y `node_modules/` ya instalados. `M`, `P` y `T` son rutas relativas a la raíz. **Todo el bloque va en una sola sesión de shell**: las funciones se exportan (`export -f`) porque `verificar.sh` corre cada comando con `bash -c` en un proceso hijo.

```bash
set -euo pipefail
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
SLUG=req-portal-defectos-r2-revision7
export ARQ_BASE=5bb5be72a7cc9f33a106ca17c13431db7621253d
export ARQ_ENTRADA=dd2c218df6b10bf6acdaa18cd2e384af19b12230
export ARQ_ROJO=c1a91cf88c82457401a97735654bb007908dbd9b
export M=presets/modulos/requerimientos
export P="$M/portal"
export T=tests/Generador/Modulos/Requerimientos
export ARQ_COMANDO="$M/src/Consola/CifrarRespuestas.php"
export ARQ_PRUEBA="$T/Portal/CifrarRespuestasTest.php"
export ARQ_TEST500="$P/tests/pasos/paso-describir.test.tsx"
export ARQ_TEST500="$P/tests/paso-describir.test.tsx"
export ARQ_PHP=/usr/bin/php8.5
export ARQ_TMP="$(mktemp -d /tmp/req-portal-r7.XXXXXX)"
export EVIDENCIA=".superpowers/minimax/$SLUG/verificacion.txt"
export ESPEJO="${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto/hefesto-req-portal-71f3cb30e2cc/$SLUG/verificacion.espejo"
export ARQ_RAMA=feature/req-portal-recifrado
export ARQ_PG_IMAGEN=postgres:17-alpine
export ARQ_PG_CUADRE=req-pg17-r7
export ARQ_PG_PUERTO=55433
export ARQ_PG_USUARIO=reqpg17
export ARQ_PG_CLAVE=reqpg17clave
export ARQ_PG_BASE=sistema_test

# ── 0. La entrega NO incluye el merge 62c3eaf4 ────────────────────────────
test -z "$(git status --porcelain=v1 --untracked-files=all)"
git switch -c "$ARQ_RAMA" "$ARQ_ENTRADA"
test "$(git rev-parse HEAD)" = "$ARQ_ENTRADA"
test -z "$(git status --porcelain=v1 --untracked-files=all)"

# ── 1. Preflight: lo que NO se puede improvisar después ──────────────────
test -f "$S/verificar.sh"
test ! -e "$EVIDENCIA"
test ! -e "$ESPEJO"
git check-ignore "$EVIDENCIA"
test ! -e .env || test ! -s .env
test ! -e bootstrap/cache/config.php
"$ARQ_PHP" -r 'exit(PHP_MAJOR_VERSION === 8 && PHP_MINOR_VERSION === 5 && extension_loaded("pdo_sqlite") && extension_loaded("pdo_pgsql") ? 0 : 2);'
docker info >/dev/null 2>&1 || { printf 'FATAL: docker no responde.\n' >&2; exit 2; }

# ── 2. Arnés de Pest: .env vacío (ignorado por git) y CERO advertencias ──
pest_aislado() (
    set -euo pipefail
    if [ -e .env ]; then
        [ ! -s .env ] || { printf 'FATAL: el .env del checkout tiene contenido; no se toca.\n' >&2; exit 1; }
        rm -f -- .env
    fi
    : > .env
    trap 'rm -f -- .env' EXIT
    sin=(-u APP_KEY -u APP_PREVIOUS_KEYS)
    [ "${ARQ_RECIFRADO_PG:-0}" = "1" ] && sin+=(-u DB_URL)
    env "${sin[@]}" APP_ENV=testing APP_CONFIG_CACHE="$ARQ_TMP/config-inexistente.php" \
        "$ARQ_PHP" ./vendor/bin/pest --colors=never --display-warnings \
        --fail-on-warning --do-not-cache-result "$@"
)
sqlite_pest() { DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: pest_aislado "$@"; }

# ── 3. PostgreSQL 17 por PDO: nada de initdb/pg_ctl/psql/createdb ───────
pg_run() (
    set -euo pipefail
    trap 'docker rm -f "$ARQ_PG_CUADRE" >/dev/null 2>&1 || true' EXIT
    docker rm -f "$ARQ_PG_CUADRE" >/dev/null 2>&1 || true
    docker run --rm -d --name "$ARQ_PG_CUADRE" \
        -e POSTGRES_USER="$ARQ_PG_USUARIO" -e POSTGRES_PASSWORD="$ARQ_PG_CLAVE" \
        -e POSTGRES_DB="$ARQ_PG_BASE" -p "127.0.0.1:$ARQ_PG_PUERTO:5432" "$ARQ_PG_IMAGEN" >/dev/null
    "$ARQ_PHP" -r '
        $p = getenv("ARQ_PG_PUERTO"); $u = getenv("ARQ_PG_USUARIO");
        $c = getenv("ARQ_PG_CLAVE"); $b = getenv("ARQ_PG_BASE");
        $n = 0; $err = "sin respuesta";
        while ($n < 120) {
            try {
                $pdo = new PDO("pgsql:host=127.0.0.1;port={$p};dbname={$b}", $u, $c, [PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION]);
                $v = (string) $pdo->query("SHOW server_version_num")->fetchColumn();
                printf("POSTGRESQL_SERVER_VERSION_NUM=%s\n", $v);
                exit(preg_match("/^17[0-9]{4}$/", $v) === 1 ? 0 : 1);
            } catch (Throwable $e) { $err = $e->getMessage(); usleep(500000); $n++; }
        }
        fwrite(STDERR, "PostgreSQL 17 no respondió: {$err}\n"); exit(1);'
    ARQ_RECIFRADO_PG=1 DB_CONNECTION=pgsql DB_HOST=127.0.0.1 DB_PORT="$ARQ_PG_PUERTO" \
        DB_DATABASE="$ARQ_PG_BASE" DB_USERNAME="$ARQ_PG_USUARIO" DB_PASSWORD="$ARQ_PG_CLAVE" \
        pest_aislado "$ARQ_PRUEBA" \
        --filter='cifra solo lo que está en claro|--revertir descifra todo|una edición intercalada'
)
export -f pest_aislado sqlite_pest pg_run

# ── 4. Bloque de verificación: árbol limpio antes y después ──────────────
verde() {
    bash "$S/verificar.sh" "$SLUG" "$1" \
        $'set -euo pipefail\ngit merge-base --is-ancestor "$ARQ_ENTRADA" HEAD\ntest -z "$(git status --porcelain=v1 --untracked-files=all)"\n'"$2"\
        $'\ntest -z "$(git status --porcelain=v1 --untracked-files=all)"'
}
```

**Sobre `.env`:** el archivo se crea **vacío** y se borra al salir del subshell. Si el checkout ya tiene un `.env` **con contenido**, el arnés aborta: no se lee ni se sobrescribe ningún archivo de entorno existente.

---

## Fase A — implementación, rojos y commits (tareas 2 y 5)

Esta fase corre **antes** de la certificación, porque la certificación debe fechar el **SHA de entrega** (el quinto commit) y ese commit sólo existe cuando la tarea 5 está hecha. Los dos rojos se registran **antes** del bloque `final` de la certificación; la comprobación de orden de la tarea 7 sólo cuenta los bloques posteriores a la línea `SHA inicial`.

### A.1 (tarea 2) — corregir el comando y sellar el cuarto commit

**Archivo a modificar:** `presets/modulos/requerimientos/src/Consola/CifrarRespuestas.php` (única ruta de producción).

**Qué cambiar, exacto:**

1. Sustituir **el método completo** `actualizarSiSigueIgual()` (y su PHPDoc) por este fragmento:

```php
    /**
     * Escribe solo si la fila sigue con el valor leído: la edición gana.
     * Compara bytes: HEX() en MariaDB y SQLite, convert_to() en PostgreSQL.
     */
    private function actualizarSiSigueIgual(int $id, string $esperada, string $nueva): bool
    {
        $consulta = DB::table('req_clarificaciones');
        $conexion = $consulta->getConnection();
        assert($conexion instanceof Connection);
        $predicado = $conexion->getDriverName() === 'pgsql'
            ? "convert_to(respuesta, 'UTF8') = convert_to(CAST(? AS text), 'UTF8')"
            : 'HEX(respuesta) = HEX(?)';

        return $consulta->where('id', $id)
            ->whereRaw($predicado, [$esperada])
            ->update(['respuesta' => $nueva]) === 1;
    }
```

   El `assert` va sobre **una variable**: `ConnectionInterface` no declara `getDriverName()` y el `assert` sobre una llamada no estrecha la segunda llamada (PHPStan nivel 8 lo rechaza). Se conserva el `use Illuminate\Database\Connection;` (ya está, línea 10).

2. En `revertir()`, **borrar las dos líneas de comentario** que empiezan por `// No debería pasar` y `// ilegible se informa` (líneas 135-136). **Conservar** la rama `$claro === null` completa.

3. **No tocar** nada más: firma de Artisan, lotes de 500, simulaciones, transacción de reversión, `$fallidos`/`$conflictos`, mensajes reservados, el resto de `cifrar()`.

```bash
set -euo pipefail
"$ARQ_PHP" vendor/bin/pint --dirty --format agent
grep -Fq '$conexion = $consulta->getConnection();' "$ARQ_COMANDO"
grep -Fq 'assert($conexion instanceof Connection);' "$ARQ_COMANDO"
grep -Fq "\$predicado = \$conexion->getDriverName() === 'pgsql'" "$ARQ_COMANDO"
if grep -Fq 'DB::getDriverName(' "$ARQ_COMANDO"; then printf 'FALLA: queda DB::getDriverName()\n' >&2; exit 1; fi
if grep -Fq '// No debería pasar' "$ARQ_COMANDO"; then printf 'FALLA: queda el comentario\n' >&2; exit 1; fi
git diff --name-only | diff -u <(printf '%s\n' "$ARQ_COMANDO") -
git add -- "$ARQ_COMANDO"
git diff --cached --check
git commit -m 'fix(requerimientos): el recifrado elige el predicado por la conexión que actualiza'
export ARQ_COMMIT2="$(git rev-parse HEAD)"
```

**Salida esperada:** una sola ruta modificada, Pint sin cambios, `git commit` con un SHA de 40 caracteres.

### A.2 (tarea 2) — el arnés de la prueba y el ROJO en PostgreSQL 17

**Archivo a modificar:** `tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php` (sólo el `beforeEach`; **los nueve `it()` quedan byte a byte**).

**Qué cambiar, exacto:** sustituir **sólo** el `beforeEach` (líneas 16-60) por este. El fixture se unifica con `updateOrInsert`, que sirve igual para la tabla real (SQLite) y para la temporal (PostgreSQL):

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
        $this->beforeApplicationDestroyed(fn () => DB::rollBack());
        DB::statement('CREATE TEMPORARY TABLE req_clarificaciones (id BIGINT PRIMARY KEY, respuesta TEXT, respondido_en TIMESTAMP) ON COMMIT DROP');

        $this->ids = ['claro' => 1, 'cifrada' => 2, 'nula' => 3, 'vacia' => 4];
    } else {
        ArranquePortal::preparar($this);
        $r = ArranquePortal::requerimientoDe(ArranquePortal::solicitante());
        $crear = fn (): int => RequerimientoClarificacion::query()->create([
            'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => 'p', 'tipo' => 'texto', 'opciones_json' => [], 'bloqueante' => true,
        ])->id;
        $this->ids = ['claro' => $crear(), 'cifrada' => $crear(), 'nula' => $crear(), 'vacia' => $crear()];
    }

    foreach (['claro' => EN_CLARO, 'cifrada' => Crypt::encryptString('ya cifrada'), 'nula' => null, 'vacia' => ''] as $k => $respuesta) {
        DB::table('req_clarificaciones')->updateOrInsert(['id' => $this->ids[$k]], ['respuesta' => $respuesta]);
    }

    $this->cruda = fn (string $k): ?string => DB::table('req_clarificaciones')->where('id', $this->ids[$k])->value('respuesta');
    $this->todas = fn (): array => DB::table('req_clarificaciones')->orderBy('id')->pluck('respuesta', 'id')->all();
    $this->cifradaCruda = (string) ($this->cruda)('cifrada');
    $this->tenant = null;
});
```

Los `use` de `Arranque` y `RequerimientosServiceProvider` ya están en el archivo: **no se agregan ni se quitan**.

**Comprobación de que los nueve casos no cambian:**

```bash
diff -u <(git show "$ARQ_ENTRADA:$ARQ_PRUEBA" | sed -n '/^it(/,$p') <(sed -n '/^it(/,$p' "$ARQ_PRUEBA")
```

**El ROJO (TDD), registrado con `verificar.sh --rojo`:** se restaura el comando de `c1a91cf8` (que sólo tiene `HEX()`), se corre el bloque de PostgreSQL 17, y se restaura el comando commiteado.

```bash
set -euo pipefail
git diff --name-only | diff -u <(printf '%s\n' "$ARQ_PRUEBA") -
"$ARQ_PHP" vendor/bin/pint --dirty --format agent
git add -- "$ARQ_PRUEBA"
git diff --cached --check
git commit -m 'test(requerimientos): el recifrado se prueba en PostgreSQL 17 con tabla temporal'

(
    set -euo pipefail
    git diff --quiet -- "$ARQ_COMANDO"
    trap 'git restore --source=HEAD --worktree -- "$ARQ_COMANDO"' EXIT
    git restore --source="$ARQ_ROJO" --worktree -- "$ARQ_COMANDO"
    test "$(git hash-object "$ARQ_COMANDO")" = "$(git rev-parse "$ARQ_ROJO:$ARQ_COMANDO")"
    grep -Fq 'HEX(respuesta) = HEX(?)' "$ARQ_COMANDO"
    if grep -Fq 'convert_to(respuesta' "$ARQ_COMANDO"; then exit 1; fi

    bash "$S/verificar.sh" "$SLUG" 2 --rojo 'pg_run'
    grep -Ex 'POSTGRESQL_SERVER_VERSION_NUM=17[0-9]{4}' "$EVIDENCIA"
    grep -Eq 'Tests:[[:space:]]+4 failed' "$EVIDENCIA"
    test "$(tail -n 1 "$EVIDENCIA")" = '### VERIFICAR fin tarea=2 rojo=1 exit=1'
)
git diff --quiet -- "$ARQ_COMANDO"
test -z "$(git status --porcelain=v1 --untracked-files=all)"
```

**Salida roja exigida:** `POSTGRESQL_SERVER_VERSION_NUM=17xxxx`, `Tests: 4 failed`, y el pie `### VERIFICAR fin tarea=2 rojo=1 exit=1`. Los cuatro fallos deben ser **de las expectativas del comando** (no de arranque): si aparece una excepción de conexión, un error al crear la tabla temporal o un fallo de arranque, el rojo **no vale** aunque `verificar.sh --rojo` devuelva 0 — hay que revisar los cuatro mensajes antes de seguir.

### A.3 (tarea 5) — corregir la prueba del 500 y sellar el quinto commit

**Archivo a modificar:** `presets/modulos/requerimientos/portal/tests/paso-describir.test.tsx` (un solo bloque `it`).

**Qué cambiar, exacto:** sustituir **sólo** el caso `it('si la lista no carga lo dice en texto y no envía', ...)` por este. La forma rellena los campos válidos para que **lo único** que pueda impedir el envío sea la guarda `falloLaLista`, y exige el mensaje **completo**:

```tsx
    it('si la lista no carga lo dice en texto y no envía', async () => {
        vi.mocked(api.sistemas).mockRejectedValue(new api.ApiError(500));
        const alEnviar = vi.fn();
        render(<PasoDescribir alEnviar={alEnviar} />);

        const aviso = await screen.findByRole('alert');
        expect(aviso.textContent).toBe('No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.');

        await userEvent.type(screen.getByLabelText('Departamento'), 'Operaciones');
        await userEvent.type(screen.getByLabelText('Describe lo que necesitas'), 'Necesito registrar las visitas técnicas del equipo.');
        await userEvent.click(screen.getByRole('button', { name: 'Enviar a análisis' }));

        expect(alEnviar).not.toHaveBeenCalled();
        expect(screen.getByRole('alert')).toBeTruthy();
        expect(screen.queryByText('Elige el sistema al que apunta el requerimiento.')).toBeNull();
        expect(screen.queryByText('Escribe el departamento que pide el requerimiento.')).toBeNull();
        expect(screen.queryByText('Describe lo que necesitas.')).toBeNull();
    });
```

**No se toca** `PasoDescribir.tsx`: la guarda `falloLaLista` (`PasoDescribir.tsx:75-77`) es la producción y queda como está.

**El ROJO (TDD) de esta prueba:** se quita **temporalmente** la guarda, la prueba tiene que **fallar**, y se restaura el archivo:

```bash
set -euo pipefail
cp "$P/src/components/pasos/PasoDescribir.tsx" "$ARQ_TMP/PasoDescribir.orig.tsx"
grep -Fq 'if (enviando || falloLaLista) {' "$P/src/components/pasos/PasoDescribir.tsx"
sed -i 's/if (enviando || falloLaLista) {/if (enviando) {/' "$P/src/components/pasos/PasoDescribir.tsx"
grep -Fq 'if (enviando) {' "$P/src/components/pasos/PasoDescribir.tsx"

bash "$S/verificar.sh" "$SLUG" 5 --rojo 'cd presets/modulos/requerimientos/portal && npx vitest run tests/paso-describir.test.tsx'
grep -Eq 'Elige el sistema al que apunta el requerimiento' "$EVIDENCIA"
test "$(tail -n 1 "$EVIDENCIA")" = '### VERIFICAR fin tarea=5 rojo=1 exit=1'

cp "$ARQ_TMP/PasoDescribir.orig.tsx" "$P/src/components/pasos/PasoDescribir.tsx"
git diff --quiet -- "$P/src/components/pasos/PasoDescribir.tsx"

git diff --name-only | diff -u <(printf '%s\n' "$ARQ_TEST500") -
git add -- "$ARQ_TEST500"
git diff --cached --check
git commit -m 'test(req-portal): el 500 de la lista de sistemas bloquea el envío aunque el formulario esté lleno'
export ARQ_ENTREGA="$(git rev-parse HEAD)"
```

**Salida roja exigida:** el caso `si la lista no carga lo dice en texto y no envía` **falla** porque aparece el texto de validación `Elige el sistema al que apunta el requerimiento.` (ésta es la aserción que discrimina), y el pie es `### VERIFICAR fin tarea=5 rojo=1 exit=1`. Si el rojo pasa (es decir, si la prueba falla aunque la guarda esté), la aserción no discrimina y hay que revisar el caso antes de seguir.

---

## Tarea 1: conservar el cifrado de `respuesta` con `CifradoCast`

**Archivos a crear o modificar:** ninguno. Conservar `M/src/Models/RequerimientoClarificacion.php` (línea 48: `'respuesta' => CifradoCast::class`), `T/Arranque.php` y el resto.

```bash
t1() {
    verde 1 'sqlite_pest "$T/Portal/ClarificacionCifradaTest.php" "$T/Portal/PortalAnalisisTest.php" "$T/Portal/PortalListadoTest.php"'
}
```

**Aceptación:** `exit=0`, cero fallos y **cero advertencias** (el arnés corre con `--fail-on-warning`). La lectura recupera el original, el cifrado inválido produce `DecryptException` y el texto heredado sigue legible.

## Tarea 2: acreditar el recifrado y el rollback en PostgreSQL 17

**Ya implementado en la Fase A (A.1 y A.2).** Aquí sólo los **tres verdes**.

```bash
t2() {
    verde 2 'sqlite_pest "$ARQ_PRUEBA" "$T/Portal/ClarificacionCifradaTest.php"'
    verde 2 'sqlite_pest "$ARQ_PRUEBA" --filter='\''una edición intercalada'\'' > "$ARQ_TMP/focal-sqlite"; cat "$ARQ_TMP/focal-sqlite"; grep -Eq "Tests:[[:space:]]+2 passed[[:space:]]+\(18 assertions\)" "$ARQ_TMP/focal-sqlite"'
    verde 2 'pg_run > "$ARQ_TMP/verde-pg" 2>&1; cat "$ARQ_TMP/verde-pg"; grep -Ex "POSTGRESQL_SERVER_VERSION_NUM=17[0-9]{4}" "$ARQ_TMP/verde-pg"; grep -Eq "Tests:[[:space:]]+4 passed" "$ARQ_TMP/verde-pg"'
}
```

**Aceptación:** tres pies `exit=0` consecutivos, en este orden. El amplio incluye los nueve casos de recifrado y los dos de cifrado de clarificaciones; el focalizado aprueba **exactamente dos con 18 aserciones y cero advertencias**; PostgreSQL 17 aprueba los **cuatro** casos de escritura y conflicto, incluido el rollback, y el bloque imprime `POSTGRESQL_SERVER_VERSION_NUM=17xxxx`. El contenedor se borra al terminar (la trampa de `pg_run`).

## Tarea 3: conservar la lista blanca por tenant y `nuevo_modulo` reservado

**Archivos a crear o modificar:** ninguno. Conservar `M/src/GitHub/ReposPermitidos.php`, `M/src/GitHub/GitHubBridgeService.php`, `M/config/requerimientos.php`, `M/README.md` y `T/Soporte/EscenarioGitHub.php`.

`REQUERIMIENTOS_GITHUB_REPOS` conserva `tenant:sistema=owner/repo`, tenant `/^[A-Za-z0-9][A-Za-z0-9._-]{0,63}\z/` y sistema `/^[a-z0-9][a-z0-9_-]{0,63}\z/`. Gana la primera entrada válida por par. `para(?string $tenant, string $sistemaDestino): ?RepoGitHub` y `sistemasDe(?string $tenant): array` usan el tenant del requerimiento. `contiene(string $fullName): ?RepoGitHub` conserva el alcance para webhook y sincronizador.

```bash
t3() {
    verde 3 'sqlite_pest "$T"/{ReposPorTenant,GitHubCliente,GitHubBridge,SincronizarTrazas,WebhookGitHub,RamaOcupadaJob,AnonimizacionGitHub,PuenteEspecificacionLarga,SincronizarBase,SincronizarLote}Test.php'
}
```

**Aceptación:** `exit=0`, cero fallos y cero advertencias. Pasan el aislamiento por tenant, la exclusión del formato anterior y de `nuevo_modulo`, la rama tomada por otro tenant, el 423 y la liberación del candado ante fallo de GitHub.

## Tarea 4: conservar `/sistemas` y la validación de `sistema_destino`

**Archivos a crear o modificar:** ninguno. Conservar `M/src/Http/Portal/SistemasController.php`, `M/src/Http/Portal/RequerimientosController.php`, `M/routes/portal.php`, `M/resources/openapi/requerimientos-v1.json`, `P/src/lib/api.generated.ts`, `M/README.md` y `T/Portal/ArranquePortal.php`.

`SistemasController::__invoke(ResolutorDeTenant $tenants): JsonResponse` mantiene `Gate::authorize('create', Requerimiento::class)` y la ruta nombrada `sistemas`. `data` expone `slug` y `etiqueta`. El `store` deriva `Rule::in($permitidos)` del mismo tenant. OpenAPI conserva `listarSistemas`, `meta.last_page` y `^[a-z0-9][a-z0-9_-]{0,63}$`.

```bash
t4() {
    verde 4 'sqlite_pest "$T"/Portal/{PortalSistemas,PortalRequerimientos,PortalAnalisis,PortalCsrf,PortalListado,ContratoOpenApi}Test.php'
    verde 4 'cd "$P" && npm run api:check && node --test tests/drift.test.mjs'
}
```

**Aceptación:** ambos bloques salen 0. Cero fallos y cero advertencias en Pest; Node en verde; tipos sincronizados; cuerpos reales de vista previa y comprobante válidos. El cliente elige destinos propios y `nuevo_modulo` cuando corresponda; la respuesta omite owner, repo y tenant.

## Tarea 5: acreditar que el 500 de la lista de sistemas bloquea el envío

**Ya implementado en la Fase A (A.3).** Aquí los **dos verdes**. `sistemas(): Promise<SistemaDestino[]>` usa `GET /sistemas`; el selector muestra etiquetas, envía slugs y conserva la opción vacía, el estado de carga, el foco al primer error y el aviso de privacidad.

```bash
t5() {
    verde 5 'cd "$P" && npx vitest run tests/paso-describir.test.tsx tests/asistente.test.tsx tests/api.test.ts > "$ARQ_TMP/vitest-t5" 2>&1; cat "$ARQ_TMP/vitest-t5"; grep -Eq "Test Files[[:space:]]+3 passed" "$ARQ_TMP/vitest-t5"; grep -Eq "Tests[[:space:]]+20 passed" "$ARQ_TMP/vitest-t5"; npm run check'
    verde 5 'rc=0; grep -rniE "vecino|municipal" "$P/src" || rc=$?; test "$rc" -eq 1'
}
```

**Aceptación:** ambos bloques salen 0; tres archivos Vitest y **20** pruebas aprobadas (el caso del 500 se corrigió, **no** se agregó: el total no cambia); TypeScript sin errores; cero coincidencias de «vecino|municipal». El 500 muestra el mensaje **completo** «No se pudo cargar la lista de sistemas. Recarga la página para intentarlo de nuevo.» y, con el formulario lleno, el envío **no** se activa, el aviso sigue en pantalla y **no** aparece ninguna validación de campo.

## Tarea 6: conservar la paginación de «Mis requerimientos»

**Archivos a crear o modificar:** ninguno. Conservar `P/src/lib/api.ts`, `P/src/components/MisRequerimientos.tsx`, `P/tests/seguimiento.test.tsx` y los archivos de prueba del comando.

`listar(pagina = 1): Promise<PaginaDeRequerimientos>` conserva `requerimientos`, `pagina`, `ultimaPagina` y `total`. El componente usa `meta.last_page` mediante `ultimaPagina`, carga la página pedida y conserva el seguimiento.

```bash
t6() {
    verde 6 'cd "$P" && npx vitest run tests/mis-requerimientos.test.tsx tests/api-paginacion.test.ts tests/api.test.ts && npm run check'
    verde 6 'sqlite_pest "$T"/Portal/{PortalPaginacion,PortalListado,ContratoOpenApi}Test.php'
}
```

**Aceptación:** ambos bloques salen 0, tres archivos Vitest, **16** pruebas aprobadas y TypeScript sin errores. Pest acredita dos páginas y la exclusión de registros ajenos del resultado y del conteo, con cero advertencias.

## Tarea 7: acreditar el ingreso al vencer la sesión en el formulario nuevo

**Archivos a crear o modificar:** ninguno. Conservar `P/src/components/pasos/{PasoDescribir,PasoAprobar}.tsx`, `P/src/components/Asistente.tsx`, `P/src/lib/sesion.ts`, `P/src/layouts/PortalLayout.astro`, `M/README.md` y los tres archivos Vitest.

Conservar `alVencerSesion?: (fallo: SesionExpirada) => void`, `alVencerSesion={fallar}`, `urlDeInicioDeSesion()`, la regex `/^\/(?![\/\\])[A-Za-z0-9\-._~\/]*$/`, la ruta por defecto `/login`, la validación de `loginDeBuild`, `<meta name="hefesto-login" content={login} />`, `role="status"`, `aria-live="polite"` y el aviso de copia manual.

**Prueba TDD completa existente** (fijada en `c1a91cf8`), que debe conservarse:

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

**Aceptación:** tres pies `exit=0`. La suite amplia aprueba **32** pruebas en tres archivos, TypeScript queda sin errores, `grep` produce cero coincidencias y el focalizado aprueba una prueba. Sin `codigo`, el 401 muestra el ingreso configurado. Pasan los casos de copia, ruta inválida, `loginDeBuild` y layout.

### Secuencia única de certificación y verdes

**Pegar y ejecutar como un solo bloque**, en este orden exacto: primero la certificación (`final`), después las tareas 1 a 7. `set -e` detiene la secuencia en el primer bloque fallido; si falla, se conserva el intento íntegro, se resuelve la causa y **se rehace la evidencia desde la certificación inicial con un slug nuevo** (el bloque abierto en `verificacion.txt` hace que `verificar.sh` aborte con 65).

```bash
(
    set -euo pipefail
    verde final '
        test "$(git rev-parse HEAD^)" = "$ARQ_ENTREGA~1"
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
            if ($5 == "rojo=1") {rojos++; next}
            if ($5 != "rojo=0" || $6 != "exit=0") exit 1
            sub(/^tarea=/, "", $4)
            print $4
        }
    ' "$EVIDENCIA" > "$ARQ_TMP/orden"
    diff -u <(printf '%s\n' final 1 2 2 2 3 4 4 5 5 6 6 7 7 7) "$ARQ_TMP/orden"
    cmp -s "$EVIDENCIA" "$ESPEJO"
)
```

**Salida exigida:** `SHA inicial <SHA de 40 caracteres>` (el SHA de entrega, `HEAD`), `Árbol inicial limpio`, y el inventario de pies exactamente `final 1 2 2 2 3 4 4 5 5 6 6 7 7 7`, **todos** en `rojo=0 exit=0`. Los bloques rojos de la Fase A quedan **antes** de la certificación y no se cuentan. El espejo es idéntico byte a byte.

## Tarea 8: acreditar los parches, escáneres y CI del SHA certificado

**Archivos a crear o modificar:** cero versionados. `verificar.sh` añade bloques en `EVIDENCIA` y `ESPEJO`. Parches, inventarios y copia para escaneo se crean en `ARQ_TMP`.

### 8.1. Generar y comprobar ambos parches

```bash
verde 8 '
    set -euo pipefail
    test "$(git rev-parse "$ARQ_ENTREGA~2")" = "$ARQ_ENTRADA"
    test "$(git rev-list --count 3b25cf94..81d511f6)" -eq 11
    test "$(git rev-list --count "$ARQ_BASE..$ARQ_ENTREGA")" -eq 5
    for sha in b3621b81 c1a91cf8 "$ARQ_ENTRADA"; do
        git merge-base --is-ancestor "$sha" "$ARQ_ENTREGA"
    done
    git diff --no-renames --name-only 3b25cf94 81d511f6 > "$ARQ_TMP/alcance.txt"
    git diff --no-renames --name-only "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/ronda.txt"
    test "$(wc -l < "$ARQ_TMP/alcance.txt")" -eq 39
    test "$(wc -l < "$ARQ_TMP/ronda.txt")" -eq 6

    # El cuarto commit (tarea 2) toca SÓLO los dos PHP; el quinto (tarea 5) SÓLO la prueba del 500.
    diff -u <(printf "%s\n" "$ARQ_COMANDO" "$ARQ_PRUEBA" | LC_ALL=C sort) \
        <(git diff --no-renames --name-only "$ARQ_ENTREGA~2" "$ARQ_ENTREGA~1" | LC_ALL=C sort)
    diff -u <(printf "%s\n" "$ARQ_TEST500") \
        <(git diff --no-renames --name-only "$ARQ_ENTREGA~1" "$ARQ_ENTREGA" | LC_ALL=C sort)

    git diff --binary 3b25cf94 81d511f6 > "$ARQ_TMP/01-siete-tareas.patch"
    git diff --binary "$ARQ_BASE" "$ARQ_ENTREGA" > "$ARQ_TMP/02-correcciones.patch"
    git diff --binary "$ARQ_ENTRADA" "$ARQ_ENTREGA" > "$ARQ_TMP/03-plan.patch"
    bytes=$(wc -c < "$ARQ_TMP/02-correcciones.patch")
    propio=$(wc -c < "$ARQ_TMP/03-plan.patch")
    printf "PARCHE ACUMULADO %s bytes (tope del plan: 21000; partida: 21587)\n" "$bytes"
    printf "PARCHE DEL PLAN %s bytes (tope: 20000)\n" "$propio"
    test "$bytes" -lt 21587
    test "$bytes" -lt 21000
    test "$propio" -lt 20000
    git diff --check "$ARQ_BASE" "$ARQ_ENTREGA"
    git log --reverse --format="%h %s" 3b25cf94..81d511f6
    git log --reverse --format="%h %s" "$ARQ_BASE..$ARQ_ENTREGA"
    git show -s --format="%h %s" e99d48e8 daf21e07 7542f95e 8bd7a905 453f8310 5da703f5 be73243a 0b4d9cd7 5bb5be72
'
```

**Aceptación:** `exit=0`. Se entregan **los tres parches** con sus tamaños impresos: el histórico (11 commits, 39 rutas), el acumulado de la ronda (5 commits, **6** rutas) y **el de este plan** (los dos commits nuevos). El acumulado **encoge** respecto de los 21.587 bytes de partida y queda por debajo de 21.000; el diff del plan queda por debajo de 20.000. Las rutas del cuarto commit son exactamente los dos PHP y las del quinto exactamente `paso-describir.test.tsx`. El merge `62c3eaf4` no aparece en ningún parche.

### 8.2. Verificar la copia y escanear **el SHA de entrega**

```bash
verde final '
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
    grep -E "\.(php|ts|js|jsx|tsx|py|go|rs)$" "$ARQ_TMP/escaneo.txt" |
        grep -vE "(^|/)(tests/|database/migrations/)" > "$ARQ_TMP/patrones.txt"
    test "$(wc -l < "$ARQ_TMP/patrones.txt")" -eq 16
    printf "SHA %s\nSeguridad: 39 rutas\n" "$ARQ_ENTREGA"
    cat "$ARQ_TMP/escaneo.txt"
    printf "Patrones con Semgrep: 16 rutas\n"
    cat "$ARQ_TMP/patrones.txt"
'
verde final '
    set -euo pipefail
    test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
    red-team-fuzzer --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/red.stderr" |
        jq -e "if .archivos_analizados == 39 and .altos == 0 then {alcance,archivos_analizados,altos,medios} else error(\"alcance incompleto o hallazgos altos\") end"
'
verde final '
    set -euo pipefail
    test "$(git rev-parse HEAD)" = "$ARQ_ENTREGA"
    SEMGREP_SETTINGS_FILE="$ARQ_TMP/semgrep-settings.yml" SEMGREP_LOG_FILE="$ARQ_TMP/semgrep.log" \
        universal-pattern-detector --with-semgrep --todo --json "$(cat "$ARQ_TMP/ruta-arbol")" 2>"$ARQ_TMP/patrones.stderr" |
        jq -e "if .archivos_analizados == 16 and (.semgrep | type == \"string\" and length > 0) and .no_analizados == [] and .por_severidad.ALTO == 0 then {alcance,archivos_analizados,semgrep,por_severidad,no_analizados} else error(\"alcance incompleto o hallazgos altos\") end"
'
verde final 'printf "Escáneres terminados en SHA %s con árbol limpio\n" "$ARQ_ENTREGA"'
```

**Aceptación:** cuatro pies `exit=0`. El inventario acredita los objetos de los **39** archivos **del SHA de entrega** (la copia sale de `git archive "$ARQ_ENTREGA"`, no del árbol de trabajo). Seguridad analiza 39 y reporta **cero altos**; patrones analiza 16 con Semgrep, `no_analizados: []` y **cero altos**; el último bloque registra el mismo SHA con árbol limpio.

### 8.3. Cerrar el CI del sucesor del PR #197

**La publicación la hace el arquitecto autorizado**, no el constructor: el SHA de entrega sale de la única línea `SHA inicial` de la evidencia. Se reutilizan el mismo registro, su espejo y las definiciones de la preparación. Ante falta de acceso, estado histórico inesperado, conflicto de rama o fallo de CI, se registra el paso pendiente con `verificar.sh` y salida 1.

Primero se consulta #197 (que debe constar **fusionado** en su cabeza histórica) y se publica el SHA certificado en la rama sucesora. Se reusa un PR sucesor abierto **sólo** si su cabeza y su base coinciden.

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
    GH_TOKEN="$(gh auth token --user buguenocesar92)" \
        git -c credential.helper= -c 'credential.helper=!gh auth git-credential' \
        push "$ARQ_URL" "$ARQ_ENTREGA:$ref"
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

El token se pide **por nombre de cuenta** y viaja en el entorno, nunca en `argv`. Se espera a que aparezcan checks: `gh pr checks "$ARQ_PR_CI" -R "$ARQ_REPO" --watch --interval 30 --fail-fast`. La lista vacía, un check fallido o un SHA distinto hacen fallar la verificación.

```bash
verde final '
    set -euo pipefail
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

**Aceptación:** #197 consta **fusionado** en `daed1d40` y el sucesor consta **abierto** sobre la misma base, con cabeza y referencia remota de `feature/req-portal-recifrado` iguales al SHA certificado **antes y después** de consultar los checks. La lista de checks es **no vacía** y todos están en `pass` o `skipping`. El árbol local está limpio, aparece el marcador `CI_PR_SUCESOR_197_OK` con el número real, el pie es `exit=0` y el espejo es idéntico.

## Fuera de alcance

- Reimplementar las tareas cumplidas, borrar pruebas o reescribir commits. Cambiar hooks, migraciones, dependencias, workflows, ARCOP, guards, Inertia o automatizar el recifrado.
- **No tocar la producción de `PasoDescribir.tsx`**: la guarda `falloLaLista` y el texto del aviso se quedan como están; la tarea 5 cambia **sólo la prueba**.
- Cambiar `base.txt`, los scripts del arquitecto o la evidencia previa. Editar a mano la evidencia nueva o su espejo. Leer, copiar o modificar credenciales, llaves, archivos de entorno existentes o archivos SOPS descifrados.
- `make test`, `make cobertura`, `make mutacion`, suites completas locales, PHPStan completo, build local del portal, `docker compose`, otros contenedores o imágenes, y volumes de Docker.
- Actualizar la rama remota histórica `feature/req-portal`, tocar el PR #197 (fusionado), hacer `force-push`, mergear o crear tags.
- Cambiar la versión o la imagen de PostgreSQL (17 es el requisito), dejar contenedores o clústeres encendidos, o tocar `Dockerfile`, `docker-compose.yml` y `tools/dev/test-aislado.sh`.
- Mover código, datos o credenciales entre `muni-graneros`, Hefesto y `muni-kit`.

PLAN_LISTO
