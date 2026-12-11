# i141-fix-stepup-mfa-r4 (corrige r3): cerrar el apilado del importador #141 (credenciales en castellano, comoTenant en PostgreSQL, CHANGELOG) con verificaciones que no dependen del entorno

Repo `Hefesto-spa/hefesto-scaffold` · worktree `/home/cesar/ai-worktrees/hefesto-141-stepup` · rama
`fix/import-stepup-mfa` (HEAD de partida `f425e822`, 24 commits sobre `origin/develop` `8b0321ca`, 0 detrás). Entidad
Hefesto. **ZONA SENSIBLE** (credenciales, step-up MFA, aislamiento por tenant): se publica como PR a `develop` con CI
verde y SIN merge, pendiente de confirmación de otra casa.

## Diagnóstico (medido el 10-dic)

1. Estado de la rama. `git -C <ruta> log --oneline origin/develop..HEAD` = 24 commits: RLS que falla cerrado
   (`86f6a587`, `244f6788`), credenciales-r2 (`bf488bb5`..`2758c72a`), emisores-datos (`c1d272ed`, `f52e5e11`,
   `af9b1f7f`), sus merges (`697814a5`, `9c4e63da`, `709a39d6`) y el step-up r2 (`93f18e45`, `f425e822`). Ninguna de las
   tres dependencias está en el remoto ni tiene PR (`git ls-remote origin fix/import-credenciales` etc. vacío); sus
   carriles quedaron CERRADOS como «cubiertos por fix/import-stepup-mfa» (`hefesto-141-cred/.../i141-fix-credenciales-r2/CERRADO.md`,
   `hefesto-rls-tenant/.../scaffold-rls-falla-cerrado-fk-tenant-r5/CERRADO.md`). Esta rama es la que las integra.
2. Rondas anteriores. `i141-fix-stepup-mfa-r2/revision-1.md` y `revision-2.md` = CAMBIOS, ambas **solo de compuertas
   mecánicas** (ningún modelo revisó el código). Objeciones y cómo se resuelven aquí:
   - Ítems 1-4 (tarea 2): los `grep -E "Tests: +N passed"` del plan r2 salen 1 porque en un worktree sin `.env` Pest
     resume «N warnings» (avisos de `file_get_contents(.env)`), aunque los mismos comandos salen 0 sin fallos
     (`ESTADO.md`). **Resolución:** este plan no usa greps de conteo de Pest; toda verificación de Pest es por código de
     salida con `--fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite`, y el rojo corre el archivo completo (sin `--filter`) y se
     comprueba el recuento de fallos.
   - Ítems 5-6 (final): contaban commits y archivos contra `git merge-base HEAD origin/develop`, que en la base
     compuesta son 24 y no 2. **Resolución:** el alcance de cada commit se verifica con `HEAD~1..HEAD`; el alcance total
     se fija contra el HEAD de partida `f425e822`.
   - Tarea 0 (sonda de dependencias con ruta equivocada): ya resuelta en r2; no se repite.
3. Revisión de seguridad del diff completo (`git diff origin/develop...HEAD -- generador/`, auditoría Claude del 10-dic):
   sin hallazgos ALTOS; el gate de step-up, el scope de tenant, los pivotes, la exclusión de credenciales y el escape de
   identificadores están correctos. Quedan dos MEDIOS que se corrigen aquí y un BAJO fuera de alcance:
   - **M1. `comoTenant()` no llega a PostgreSQL.** `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:138-151`
     (plantilla `SCOPE`): `comoTenant` solo apila el tenant en `self::$contexto`; nunca llama a
     `set_config('app.tenant_id', …)`. Eso solo lo hace el middleware `FijarTenantEnPostgres::fijar()` (mismo archivo,
     líneas 210-217) al empezar una petición HTTP. Con la RLS que falla cerrado (`hefesto_tenant_actual()`, lanza 42501
     sin tenant), un seeder/job/comando que use `comoTenant('A', …)` en pgsql falla siempre, y dentro de una petición
     del tenant A, `comoTenant('B')` filtra B en Eloquent mientras la RLS sigue en A. No filtra datos, pero deja sin
     salida la única vía documentada sin usuario.
   - **M2. Credenciales con nombre en castellano que el validador deja pasar.**
     `generador/Importador/Ir/NombreDeCredencial.php:19` (`ULTIMA_PALABRA`) y `:26-30` (`SECUENCIAS`), y su gemelo
     `data-py/src/hefesto_data/importer/security_tagger.py:119` (`CREDENTIAL_SUFFIXES`) y `:134-153`
     (`CREDENTIAL_SEQUENCES`): no reconocen `secreto`, `secretos`, `clave_api`, `clave_acceso`, `token_acceso`,
     `clave_privada`. Vector: un esquema heredado con `clave_api` clasificada `internal` se emite en texto plano, editable
     en el formulario y visible como columna. El dataset compartido que fija la regla en los dos lenguajes es
     `tests/Generador/fixtures/ir/credenciales-nombres.json` (lista de `[nombre, tipo, esperado]`, 64 filas), leído por
     `tests/Generador/Importador/NombreDeCredencialTest.php:29` y
     `data-py/tests/importer/test_importer_credenciales_nombres.py:14-25`.
   - B1 (fuera de alcance, se reporta a César): un `password` fuera de las tablas `users`/`usuarios` se cifra con
     `encrypted` (reversible) en vez de `hashed` (`ReglasUi::esPasswordDeAutenticable`).
4. `CHANGELOG.md` no tiene entrada de ninguno de los cuatro trabajos (`grep -n "credential\|step-up\|falla cerrado" CHANGELOG.md`
   no encuentra entradas del importador de esta rama).
5. Entorno: no hay MariaDB ni PostgreSQL locales y el constructor no usa Docker. Los tests del emisor corren con SQLite en
   memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), como en r2; el comportamiento pgsql de M1 se prueba con un
   doble de la conexión (`DB::partialMock()`), que solo comprueba el SQL enviado (no hay prueba contra PostgreSQL real;
   ver «Fuera de alcance»). La suite completa corre en la CI de GitHub sobre el commit publicado.

## Por qué existe r4 (error del plan r3)

El constructor de `i141-fix-stepup-mfa-r3` hizo la Tarea 1 completa (commit `2b64e6c5`, todas sus verificaciones con
`exit=0` en `i141-fix-stepup-mfa-r3/verificacion.txt`) y escribió `ComoTenantPostgresTest.php` idéntico al plan (sin
commit, queda en el árbol). Se paró en la Tarea 2, paso 2: el comando exigía `Tests:.*7 failed.*2 passed`, pero en
un worktree sin archivo `.env` Pest resume los dos tests de regresión que pasan como avisos
(`file_get_contents` del dotenv): salida literal `Tests:    7 failed, 2 warnings (45 assertions)`. Es el mismo
problema de conteo del diagnóstico 2, que este plan había resuelto en todos los demás comandos menos en ese. Única
corrección: ese grep acepta exactamente `Tests: +7 failed, 2 (passed|warnings) (` y rechaza `skipped|incomplete|todo|risky` en el resumen.
Nunca se crea el archivo de entorno.

**Tarea 1 en r4:** ya está commiteada (`2b64e6c5`). El constructor **no** la repite ni hace otro commit: solo vuelve
a registrar en r4, en verde y con la etiqueta `1`, los comandos de su «Verificación» salvo el último (el del alcance
`HEAD~1..HEAD`, que ahora apuntaría a otra tarea); en su lugar registra
`test "$(git diff --name-only f425e822 2b64e6c5 | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_credenciales_nombres.py generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/ir/credenciales-nombres.json "`.
El comando `~/bin/carga-segura i141r3-pest-imp -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php` NO se registra al principio: se registra con etiqueta `1`, literal, DESPUÉS del commit de la Tarea 2 (antes, `ComoTenantPostgresTest.php` sin commit da 7 fallos esperados que no son de la Tarea 1). Los demás comandos de la Tarea 1 sí se registran al principio. Este orden no es motivo de `bloqueo.md`.
Los rojos de la Tarea 1 están en `i141-fix-stepup-mfa-r3/verificacion.txt` (no se repiten: el código ya existe).
El revisor revisa también `git show 2b64e6c5` (la Tarea 1 entra en el diff `f425e822..HEAD`).
**Tarea 2 en r4:** el constructor reemplaza el archivo de test sin commit por el contenido del paso 1 (con las cinco
líneas nuevas `expect(AlcanceDeTenant::tenantActual())->toBeNull();` tras cada `toThrow` de los `it` de restaurar y de
«aunque el closure lance»: prueban que el contexto estático no queda pegado si restaurar falla) antes de registrar el `--rojo` del paso 2 y luego el
comando corregido, antes de tocar el emisor. La Tarea final no cambia (tres commits sobre `f425e822`: el de r3 y los
dos de r4).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos arreglos de causa (dos listas de palabras y fijar/restaurar
  una variable de sesión en un método existente); no hay tres casos ni acoplamiento probado que lo justifique.

## Reglas para el constructor (obligatorias)

- Trabaja SOLO en `/home/cesar/ai-worktrees/hefesto-141-stepup`, rama `fix/import-stepup-mfa`
  (`git -C <ruta> branch --show-current`). Usa `git -C <ruta>` o `env -C <ruta>`; nunca `cd`.
- TDD estricto: en cada tarea con código, PRIMERO los tests, y el ROJO se registra antes de tocar el código de
  producción con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh i141-fix-stepup-mfa-r4 <N> --rojo '<comando>'`
  ejecutado con `env -C /home/cesar/ai-worktrees/hefesto-141-stepup`. Los verdes, con el mismo script sin `--rojo`.
  Ningún comando de este plan lleva comillas simples: se pasan a `verificar.sh` entre comillas simples tal cual.
- Los nombres `i141r3-*` de `carga-segura` se copian tal cual, sin renombrarlos a r4: forman parte del texto del
  comando que empareja la compuerta. Antes de empezar, comprobar que no queda ningún proceso del constructor de r3
  (`pgrep -f i141r3-` vacío, solo sobre procesos propios); si queda alguno, PARA y `bloqueo.md`.
- **Prohibido** editar, mover o copiar `verificacion.txt`; solo lo escribe `verificar.sh`.
- Commits en español con el mensaje LITERAL de cada tarea, sin `Co-Authored-By` ni atribución a IA:
  `git -C <ruta> -c core.fsmonitor=false commit -m "<mensaje>" --only -- <rutas>` (el `-m` SIEMPRE antes de `--`).
  Nunca `--no-verify`, `*_OMITIR`, `git stash`, `git add -A`, `git reset --hard`, `git rebase`, merge, push ni PR.
- **Prohibido** Docker, inspeccionar procesos o contenedores ajenos, crear `.env`, y exportar o pasar `CARGA_MAX*`. Lo
  pesado (Pest, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Los fixtures (`tests/Generador/fixtures/**`) solo se cambian con el comando de regeneración de la Tarea 2 o, el
  dataset JSON, con la edición exacta de la Tarea 1. Nunca se formatean con Pint.
- No tocar `.githooks`, `.github/`, `composer.*`, `package*.json`, `phpstan.neon`, `phpunit.xml`, `vendor/`,
  `schemas/**`, `presets/**`, ni el gate de step-up (`FilamentResourceEmitter.php`).
- Si un test es contradictorio, imposible, o una suite de regresión falla por algo que este plan no tocó, PARA y escribe
  `.superpowers/minimax/i141-fix-stepup-mfa-r4/bloqueo.md` con la salida exacta. No edites tests para que pasen.

## Tarea 1: el validador y el etiquetador reconocen credenciales con nombre en castellano (M2)

**Pasos**
0. El entorno Python existe: `data-py/.venv` (uv, con pytest y ruff; el 10-dic `pytest -q tests/importer/test_importer_credenciales_nombres.py`
   pasó en este worktree). El arquitecto lo aparta mientras sella (el sellado rechaza su enlace simbólico fuera del
   repo), por eso un crítico puede no verlo. Registrar como primer verde de la tarea:
   `verificar.sh i141-fix-stepup-mfa-r4 1 'test -x data-py/.venv/bin/pytest && test -x data-py/.venv/bin/ruff'`.
   Si sale 1, correr `uv sync --project data-py --frozen --extra importer --group dev` y repetir; si sigue en 1, PARA y
   `bloqueo.md`.
1. En `tests/Generador/fixtures/ir/credenciales-nombres.json`, agregar estas filas ANTES de la fila
   `["token_count", "string", false]` (las `true`) y al FINAL de la lista (las `false`), una fila por línea con dos espacios de sangría.
   Comas: las `true` nuevas llevan coma; agregar `,` al final de la línea 66 actual (`["password", "int", false]`); las
   `false` nuevas llevan coma salvo la última, `["token_acceso", "datetime", false]`, que va sin coma antes de `]`:
   - verdaderas: `["secreto", "string", true]`, `["secretos", "json", true]`, `["cliente_secreto", "string", true]`,
     `["clave_api", "string", true]`, `["clave_acceso", "string", true]`, `["token_acceso", "text", true]`,
     `["clave_privada", "text", true]`;
   - falsas: `["secretario", "string", false]`, `["secretaria_ejecutiva", "string", false]`,
     `["acceso", "string", false]`, `["clave_publica", "text", false]`, `["token_acceso", "datetime", false]`.
   Comprobar que el JSON sigue válido: `python3 -m json.tool tests/Generador/fixtures/ir/credenciales-nombres.json > /dev/null`.
2. En `tests/Generador/Importador/NombreDeCredencialTest.php`, al final del `->with([...])` del `it` de la línea 38
   («el validador rechaza un campo con nombre de credencial que no está clasificado credential», dataset en las
   líneas 43-48), agregar EXACTAMENTE estas dos líneas después de `'contrasena interna' => ['contrasena', 'internal'],`:
   `'clave_api interna' => ['clave_api', 'internal'],` y `'token_acceso interno' => ['token_acceso', 'internal'],`.
   En `data-py/tests/importer/test_importer_credenciales_nombres.py:58`, el `parametrize` pasa a
   `["api_key", "password", "access_token", "contrasena", "clave_api", "token_acceso"]` (paridad del validador Python).
3. ROJO (antes de tocar `NombreDeCredencial.php` y `security_tagger.py`), registrar los dos:
   - `verificar.sh i141-fix-stepup-mfa-r4 1 --rojo '~/bin/carga-segura i141r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/NombreDeCredencialTest.php'`
   - `verificar.sh i141-fix-stepup-mfa-r4 1 --rojo 'env -C data-py .venv/bin/pytest -q tests/importer/test_importer_credenciales_nombres.py'`
     (cubre el dataset y el `parametrize` del validador Python)
4. `generador/Importador/Ir/NombreDeCredencial.php`:
   - línea 19: `ULTIMA_PALABRA = ['token', 'tokens', 'secret', 'secrets', 'secreto', 'secretos', 'jwt', 'jwts']`;
   - `SECUENCIAS` (líneas 26-30): agregar `['clave', 'api'], ['clave', 'acceso'], ['clave', 'privada'], ['token', 'acceso']`
     al final de la lista;
   - PHPDoc de la clase: una línea más que diga que la regla incluye los nombres en castellano (`secreto`, `clave_api`,
     `clave_acceso`, `clave_privada`, `token_acceso`).
5. `data-py/src/hefesto_data/importer/security_tagger.py`:
   - línea 119: `CREDENTIAL_SUFFIXES = frozenset({"token", "tokens", "secret", "secrets", "secreto", "secretos", "jwt", "jwts"})`;
   - `CREDENTIAL_SEQUENCES` (líneas 134-153): agregar al final `("clave", "api")`, `("clave", "acceso")`,
     `("clave", "privada")`, `("token", "acceso")`.
   Las dos listas tienen que quedar con el MISMO contenido en los dos lenguajes (el dataset compartido lo prueba).
6. `./vendor/bin/pint generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php`
   y `env -C data-py .venv/bin/ruff format src/hefesto_data/importer/security_tagger.py tests/importer/test_importer_credenciales_nombres.py`.

**Tests de aceptación**
- `NombreDeCredencialTest.php:29` con las 12 filas nuevas del dataset: rojos hoy las 7 verdaderas (`coincide` devuelve
  false); las 5 falsas son regresión (deben seguir false).
- `NombreDeCredencialTest.php:38` con `clave_api`/`token_acceso` `internal`: rojos hoy (el validador no da error).
- `test_importer_credenciales_nombres.py` (parametrizado con el mismo dataset): rojo hoy en las 7 verdaderas, y
  `test_un_campo_con_nombre_de_credencial_sin_clasificar_se_rechaza` rojo hoy con `clave_api` y `token_acceso`.
- Regresión: todo `tests/Generador/Importador` y `data-py/tests/importer` en verde (ningún IR válido del corpus usa
  esos nombres sin clasificar; si alguno falla, es la regla nueva tocando un fixture: PARA y `bloqueo.md`).

**Verificación** (`verificar.sh i141-fix-stepup-mfa-r4 1 '<comando>'`, cada una exit 0):
- `~/bin/carga-segura i141r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/NombreDeCredencialTest.php`
- `env -C data-py .venv/bin/pytest -q tests/importer`
- `env -C data-py .venv/bin/ruff check src/hefesto_data/importer/security_tagger.py tests/importer/test_importer_credenciales_nombres.py`
- `env -C data-py .venv/bin/ruff format --check src/hefesto_data/importer/security_tagger.py tests/importer/test_importer_credenciales_nombres.py`
- `~/bin/carga-segura i141r3-pest-imp -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador tests/Generador/ImportadorUniversalTest.php`
- `./vendor/bin/pint --test generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php`
- Después del commit: `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_credenciales_nombres.py generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/ir/credenciales-nombres.json "`

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-141-stepup -c core.fsmonitor=false commit -m "fix(importador): el validador y el etiquetador reconocen credenciales con nombre en castellano (secreto, clave_api, clave_acceso, clave_privada, token_acceso), que antes se emitían en texto plano" --only -- data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_credenciales_nombres.py generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/ir/credenciales-nombres.json`

## Tarea 2: `comoTenant()` fija y restaura `app.tenant_id` en PostgreSQL (M1)

**Pasos**
1. Crear `tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';

use App\Modulos\Veterinaria\Scopes\AlcanceDeTenant;
use Illuminate\Database\Connection;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;

/**
 * comoTenant() es la única vía sin usuario (seeders, jobs, comandos). En PostgreSQL la RLS lee app.tenant_id, que solo
 * fijaba el middleware de la petición: comoTenant tiene que fijarlo mientras corre y devolver el valor anterior al salir,
 * aunque el closure lance. En otros motores no toca la sesión.
 */
const COMO_TENANT_FIJAR = "select set_config('app.tenant_id', ?, false)";
const COMO_TENANT_LEER = "select current_setting('app.tenant_id', true) as valor";

beforeEach(function () {
    config([
        'database.connections.emisores_sqlite' => ['driver' => 'sqlite', 'database' => ':memory:', 'prefix' => '', 'foreign_key_constraints' => true],
        'database.default' => 'emisores_sqlite',
    ]);
    emisoresInstalar('veterinaria');
});

afterEach(function () {
    Auth::forgetUser();
});

/**
 * Conexión pgsql de mentira que exige leer el valor previo, fijar $tenant y restaurar $restaurado, en ese orden, y deja
 * en $estado lo último que pasó en la sesión ('fijado' o 'restaurado'). Si $falloAlRestaurar no es null, restaurar lanza.
 */
function comoTenantConexionPostgres(?string $previo, string $tenant, string $restaurado, ?string &$estado, ?Throwable $falloAlRestaurar = null, bool $desconecta = false, int $nivelTransaccion = 0): Connection
{
    $conexion = Mockery::mock(Connection::class);
    $conexion->shouldReceive('getDriverName')->andReturn('pgsql');
    $conexion->shouldReceive('transactionLevel')->andReturn($nivelTransaccion);
    $desconecta ? $conexion->shouldReceive('disconnect')->once() : $conexion->shouldNotReceive('disconnect');
    $conexion->shouldReceive('selectOne')->once()->ordered()->with(COMO_TENANT_LEER)->andReturn((object) ['valor' => $previo]);
    $conexion->shouldReceive('select')->once()->ordered()->with(COMO_TENANT_FIJAR, [$tenant])
        ->andReturnUsing(function () use (&$estado): array {
            $estado = 'fijado';

            return [];
        });
    $conexion->shouldReceive('select')->once()->ordered()->with(COMO_TENANT_FIJAR, [$restaurado])
        ->andReturnUsing(function () use (&$estado, $falloAlRestaurar): array {
            if ($falloAlRestaurar !== null) {
                throw $falloAlRestaurar;
            }
            $estado = 'restaurado';

            return [];
        });

    return $conexion;
}

it('en PostgreSQL fija app.tenant_id ANTES de correr el closure y lo restaura al salir', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(comoTenantConexionPostgres('t-previo', 't-a', 't-previo', $estado));

    expect(AlcanceDeTenant::comoTenant('t-a', function () use (&$estado): array {
        return [$estado, AlcanceDeTenant::tenantActual()];
    }))->toBe(['fijado', 't-a']);
    expect($estado)->toBe('restaurado');
});

it('en PostgreSQL restaura el valor anterior aunque el closure lance, y la excepción sale igual', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(comoTenantConexionPostgres('t-previo', 't-b', 't-previo', $estado));

    expect(fn () => AlcanceDeTenant::comoTenant('t-b', function (): never {
        throw new RuntimeException('falla adentro');
    }))->toThrow(RuntimeException::class, 'falla adentro');
    expect(AlcanceDeTenant::tenantActual())->toBeNull();
    expect($estado)->toBe('restaurado');
});

it('en PostgreSQL, si restaurar falla después de un error del closure, sale el error original y la conexión se cierra', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(
        comoTenantConexionPostgres('t-previo', 't-c', 't-previo', $estado, new RuntimeException('25P02 transacción abortada'), desconecta: true),
    );

    expect(fn () => AlcanceDeTenant::comoTenant('t-c', function (): never {
        throw new RuntimeException('falla adentro');
    }))->toThrow(RuntimeException::class, 'falla adentro');
    expect(AlcanceDeTenant::tenantActual())->toBeNull();
});

it('en PostgreSQL, si restaurar falla sin error previo, el fallo sale y la conexión se cierra', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(
        comoTenantConexionPostgres('t-previo', 't-d', 't-previo', $estado, new RuntimeException('no pude restaurar'), desconecta: true),
    );

    expect(fn () => AlcanceDeTenant::comoTenant('t-d', fn () => 'ok'))->toThrow(RuntimeException::class, 'no pude restaurar');
    expect(AlcanceDeTenant::tenantActual())->toBeNull();
});

it('en PostgreSQL, dentro de una transacción, si restaurar falla sin error previo, no cierra la conexión y el fallo sale', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(
        comoTenantConexionPostgres('t-previo', 't-f', 't-previo', $estado, new RuntimeException('no pude restaurar'), desconecta: false, nivelTransaccion: 1),
    );

    expect(fn () => AlcanceDeTenant::comoTenant('t-f', fn () => 'ok'))->toThrow(RuntimeException::class, 'no pude restaurar');
    expect(AlcanceDeTenant::tenantActual())->toBeNull();
});

it('en PostgreSQL, dentro de una transacción, si restaurar falla no cierra la conexión y sale el error original', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(
        comoTenantConexionPostgres('t-previo', 't-e', 't-previo', $estado, new RuntimeException('25P02 transacción abortada'), desconecta: false, nivelTransaccion: 1),
    );

    expect(fn () => AlcanceDeTenant::comoTenant('t-e', function (): never {
        throw new RuntimeException('falla adentro');
    }))->toThrow(RuntimeException::class, 'falla adentro');
    expect(AlcanceDeTenant::tenantActual())->toBeNull();
});

it('en PostgreSQL sin valor previo deja la sesión en cadena vacía al salir (falla cerrada)', function () {
    $estado = null;
    DB::partialMock()->shouldReceive('connection')->andReturn(comoTenantConexionPostgres(null, 't-a', '', $estado));

    expect(AlcanceDeTenant::comoTenant('t-a', fn () => 'hecho'))->toBe('hecho');
});

it('fuera de PostgreSQL no toca la sesión de la base', function () {
    DB::flushQueryLog();
    DB::enableQueryLog();

    expect(AlcanceDeTenant::comoTenant('t-a', fn () => AlcanceDeTenant::tenantActual()))->toBe('t-a');

    $consultas = array_column(DB::getQueryLog(), 'query');
    expect(array_filter($consultas, fn (string $q): bool => str_contains($q, 'app.tenant_id')))->toBe([]);
});

it('el tenant vacío sigue rechazándose antes de tocar la sesión', function () {
    $conexion = Mockery::mock(Connection::class);
    $conexion->shouldNotReceive('select');
    $conexion->shouldNotReceive('selectOne');
    DB::partialMock()->shouldReceive('connection')->andReturn($conexion);

    expect(fn () => AlcanceDeTenant::comoTenant('', fn () => null))
        ->toThrow(Illuminate\Auth\Access\AuthorizationException::class, 'El tenant del contexto no puede estar vacío.');
});
```

   (Este archivo es PHP de test: sus comillas simples NO son comandos de verificación.)
2. ROJO, antes de tocar el emisor:
   `verificar.sh i141-fix-stepup-mfa-r4 2 --rojo '~/bin/carga-segura i141r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php'`
   y enseguida, todavía sin tocar el emisor, que el rojo es el esperado y no «No tests found»:
   `verificar.sh i141-fix-stepup-mfa-r4 2 'o=$(~/bin/carga-segura i141r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php 2>&1); printf "%s\n" "$o"; grep -qE "Tests: +7 failed, 2 (passed|warnings) \(" <<<"$o" && ! grep -qE "Tests:.*(skipped|incomplete|todo|risky)" <<<"$o"'`
   (los siete `it` «en PostgreSQL…» fallan hoy: el código emitido nunca llama a `selectOne`/`select`; los dos últimos
   `it` son regresión y pasan hoy).
3. En `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, plantilla `SCOPE`:
   - agregar `use Illuminate\Support\Facades\DB;` después de `use Illuminate\Support\Facades\Auth;` y, en la última
     posición del bloque, `use Throwable;` (el hook pre-commit corre Pint sobre todo `.php` staged, fixtures incluidos;
     con nombres completos `\Throwable` el fixer `fully_qualified_strict_types` reescribe el dorado y rompe el hash del
     manifiesto, como pasó en r2);
   - reemplazar el cuerpo de `comoTenant` (líneas 138-151) por esta lógica, en este orden:
     1. si `$tenant === ''` lanzar la misma `AuthorizationException('El tenant del contexto no puede estar vacío.')`
        (antes de tocar la base);
     2. `$conexion = DB::connection();` y `$postgres = $conexion->getDriverName() === 'pgsql';`
     3. si `$postgres`: `$fila = $conexion->selectOne("select current_setting('app.tenant_id', true) as valor");`,
        `$anterior = is_object($fila) && property_exists($fila, 'valor') && is_string($fila->valor) ? $fila->valor : '';` y
        `$conexion->select("select set_config('app.tenant_id', ?, false)", [$tenant]);`
     4. a partir de aquí, EXACTAMENTE este bloque (ya en el formato de Pint, en varias líneas; declarar `$anterior = '';`
        antes del `if` del punto 3 para que siempre esté definida):

```php
        self::$contexto[] = $tenant;

        try {
            $resultado = $hacer();
        } catch (Throwable $fallo) {
            array_pop(self::$contexto);
            if ($postgres) {
                try {
                    $conexion->select("select set_config('app.tenant_id', ?, false)", [$anterior]);
                } catch (Throwable) {
                    if ($conexion->transactionLevel() === 0) {
                        $conexion->disconnect();
                    }
                }
            }

            throw $fallo;
        }

        array_pop(self::$contexto);
        if ($postgres) {
            try {
                $conexion->select("select set_config('app.tenant_id', ?, false)", [$anterior]);
            } catch (Throwable $e) {
                if ($conexion->transactionLevel() === 0) {
                    $conexion->disconnect();
                }

                throw $e;
            }
        }

        return $resultado;
```

        Así un error del closure nunca queda tapado por el de restaurar (p. ej. 25P02 en una transacción abortada), y si
        restaurar falla **fuera de una transacción** la conexión se cierra (`disconnect()`): una conexión reutilizada
        (cola, Octane) nunca queda con el tenant de otro (falla cerrada). **Dentro** de una transacción no se
        desconecta: `disconnect()` deja `pdo` en null y el `rollBack()` de `ManagesTransactions` (`performRollBack`,
        `vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php:312-324`) lanzaría `Error`
        tapando el error original; además el `ROLLBACK` de PostgreSQL ya revierte el `set_config(..., false)` hecho
        dentro de la transacción. El PHPDoc es el literal de abajo (no se redacta aparte).
     El acceso a `$fila->valor` tiene que pasar PHPStan nivel 8 del fixture (`tests/Generador/fixtures/emisores/phpstan.neon`).
     Las dos cadenas SQL tienen que ser LITERALMENTE iguales a `COMO_TENANT_LEER` y `COMO_TENANT_FIJAR` del test, y la
     de fijar igual a la del middleware (línea 215).
   - El PHPDoc de `comoTenant` queda EXACTAMENTE así (se conservan las cuatro líneas actuales y `@template`/`@param`/
     `@return`, de los que depende PHPStan del fixture; se agregan dos párrafos antes de `@template`):

```php
    /**
     * Corre $hacer como el tenant dado: la vía explícita para quien no tiene usuario (seeder, job, comando).
     * Solo código del servidor la llama, nunca con un valor que venga de la petición. No es un bypass: el scope
     * y la creación siguen aplicando para ese tenant, y al salir se restaura el contexto anterior aunque
     * $hacer lance.
     *
     * En PostgreSQL fija app.tenant_id para la RLS mientras corre y restaura el valor anterior al salir, aunque
     * $hacer lance.
     *
     * Si restaurar falla, sale el error original de $hacer (o el de restaurar si $hacer terminó bien). Fuera de
     * una transacción la conexión se cierra para que nadie la reutilice con este tenant; dentro de una, el
     * ROLLBACK ya revierte app.tenant_id y cerrarla rompería el rollback.
     *
     * @template T
     *
     * @param  Closure(): T  $hacer
     * @return T
     */
```
4. `./vendor/bin/pint generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php`
   ANTES de regenerar (Pint nunca toca los fixtures).
5. Regenerar los dorados con el comando real (no a mano), en un solo comando:

```bash
( T="$(mktemp -d)" && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && R=app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php && cp "$T/veterinaria/$R" "tests/Generador/fixtures/emisores/veterinaria/$R" && cp "$T/veterinaria/$R" "tests/Generador/fixtures/modulos/veterinaria/$R" && cp "$T/veterinaria/manifest.json" tests/Generador/fixtures/modulos/veterinaria/manifest.json && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria; RC=$?; rm -rf "$T"; test $RC = 0 )
```

   El `diff -r` final debe salir 0. ANTES del commit, registrar también
   `./vendor/bin/pint --test tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`
   (si sale 1, el hook reescribiría el dorado: ajustar la PLANTILLA del emisor, no el dorado, regenerar y repetir). Si la regeneración cambia algún archivo fuera de los cuatro de abajo, PARA y
   `bloqueo.md`.

**Tests de aceptación**
- Rojos hoy: los siete `it` «en PostgreSQL…» de `ComoTenantPostgresTest.php` (incluidos los dos «dentro de una
  transacción…», con y sin error previo del closure).
- Regresión (verdes hoy y después): «fuera de PostgreSQL no toca la sesión de la base», «el tenant vacío sigue
  rechazándose…», y toda la suite de emisores (`TenantFallaCerradoTest`, `PivoteDelMismoTenantTest`,
  `DestinoDelMismoTenantTest`, `CargaRealRecursoTest`, etc.), `ModuloVeterinariaVersionadoTest` e
  `ImportadorUniversalTest`.

**Verificación** (`verificar.sh i141-fix-stepup-mfa-r4 2 '<comando>'`, cada una exit 0):
- `~/bin/carga-segura i141r3-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php`
- `~/bin/carga-segura i141r3-pest-imp -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php`
- `./vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php`
- `( T="$(mktemp -d)" && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria; RC=$?; rm -rf "$T"; test $RC = 0 )`
- `~/bin/carga-segura i141r3-stan-emit -- ./vendor/bin/phpstan analyse -c tests/Generador/fixtures/emisores/phpstan.neon --memory-limit=2G --no-progress`
- `cmp tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`
- `grep -qF "current_setting(" tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`
- Después del commit: `test "$(git diff --name-only HEAD~1 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`
- Después del commit: `./vendor/bin/pint --test tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php`
- Después del commit, otra vez: `( T="$(mktemp -d)" && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria; RC=$?; rm -rf "$T"; test $RC = 0 )`
- Después del commit: `test "$(git diff --numstat HEAD~1 HEAD -- tests/Generador/fixtures/modulos/veterinaria/manifest.json | cut -f1-2 | tr "\t" " ")" = "1 1"`

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-141-stepup -c core.fsmonitor=false commit -m "fix(importador): comoTenant del scope emitido fija app.tenant_id en PostgreSQL mientras corre y restaura el anterior al salir, para que seeders y jobs pasen la RLS que falla cerrado" --only -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json`

## Tarea 3: entrada del CHANGELOG del importador endurecido

**Pasos**
1. En `CHANGELOG.md`, bajo `## Sin publicar`, agregar como PRIMERA subsección (antes de
   `### Corregido: la auditoría se leía entera…`):

```markdown
### Seguridad del importador: credenciales, tenant que falla cerrado y step-up MFA en el código emitido

- Clase `credential` en el contrato del IR: el etiquetador y el validador reconocen contraseñas, tokens, claves y
  secretos (también en castellano: `secreto`, `clave_api`, `clave_acceso`, `clave_privada`, `token_acceso`); el modelo
  emitido hashea (`hashed`) la contraseña de la tabla `users`/`usuarios` y cifra (`encrypted`) toda otra credencial, el
  recurso Filament nunca las muestra ni las edita y el validador rechaza
  un campo con nombre de credencial que no esté clasificado `credential`.
- El modelo emitido oculta de `toArray`/JSON todo campo cifrado, y la edición de Filament los vuelve a rellenar sin
  exponerlos.
- Aislamiento por tenant: la RLS emitida falla cerrado sin tenant, las FK entre tablas aisladas son compuestas con el tenant (`FOREIGN KEY (tenant_id, …)` en la migración emitida), el scope falla cerrado al crear sin tenant, los destinos de FK y los dos extremos de cada pivote se validan del
  mismo tenant (solo escrituras por Eloquent; el query builder directo sigue sin guarda), y `comoTenant()` fija
  `app.tenant_id` en PostgreSQL para seeders y jobs.
- El step-up MFA del recurso Filament emitido acepta `true` o una `Response` que permite, y niega todo lo demás.
```

   Respaldo de cada bullet (commits de la rama): 1 → `bf488bb5`, `6edfc2e1`, `147e1e4f`, `1a811ee2`, `152621c4`,
   `2758c72a` y la Tarea 1; 2 → `c1d272ed`; 3 → `86f6a587`, `244f6788`, `f52e5e11`, `af9b1f7f` y la Tarea 2;
   4 → `93f18e45`, `f425e822`. Antes de escribir, registrar que todos están en la rama (no solo en el repositorio):
   `verificar.sh i141-fix-stepup-mfa-r4 3 'for s in bf488bb5 6edfc2e1 147e1e4f 1a811ee2 152621c4 2758c72a c1d272ed 86f6a587 244f6788 f52e5e11 af9b1f7f 93f18e45 f425e822; do git merge-base --is-ancestor $s HEAD || { echo "falta $s"; exit 1; }; done'`
   (medido por el arquitecto el 10-dic: los 13 son ancestros de HEAD; `1c9ad3a5` no lo es). Si sale ≠ 0, PARA y
   `bloqueo.md`. El bullet 3 sobre FK compuestas lo respalda `244f6788` («las FK entre tablas aisladas son compuestas
   con el tenant», `git show --stat 244f6788`: `MigracionPortableEmitter.php` + migraciones del dorado); se ancla con
   `verificar.sh i141-fix-stepup-mfa-r4 3 'grep -q "FOREIGN KEY (\"tenant_id\", \"paciente_id\")" tests/Generador/fixtures/modulos/veterinaria/database/migrations/0002_create_vet_atenciones_table.php'`
   (hoy en `:46`).

**Verificación** (`verificar.sh i141-fix-stepup-mfa-r4 3 '<comando>'`, cada una exit 0):
- `sed -n "/^## Sin publicar/,\$p" CHANGELOG.md | grep -m1 "^### " | grep -qF "### Seguridad del importador: credenciales"`
- Después del commit (solo agrega): `test "$(git diff HEAD~1 HEAD -- CHANGELOG.md | grep -v "^--- " | grep -c "^-")" = 0`
- Después del commit: `test "$(git diff --name-only HEAD~1 HEAD)" = "CHANGELOG.md"`

**Commit**: `git -C /home/cesar/ai-worktrees/hefesto-141-stepup -c core.fsmonitor=false commit -m "docs(changelog): seguridad del importador (credenciales, tenant que falla cerrado, step-up MFA)" --only -- CHANGELOG.md`

## Tarea final

Registrar con `verificar.sh i141-fix-stepup-mfa-r4 final '<comando>'` (cada uno exit 0, en este orden):
1. `test "$(git rev-list --count f425e822..HEAD)" = 3`
2. `test "$(git diff --name-only f425e822 HEAD | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md data-py/src/hefesto_data/importer/security_tagger.py data-py/tests/importer/test_importer_credenciales_nombres.py generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Ir/NombreDeCredencial.php tests/Generador/Importador/Emisores/ComoTenantPostgresTest.php tests/Generador/Importador/NombreDeCredencialTest.php tests/Generador/fixtures/emisores/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/ir/credenciales-nombres.json tests/Generador/fixtures/modulos/veterinaria/app/Modulos/Veterinaria/Scopes/AlcanceDeTenant.php tests/Generador/fixtures/modulos/veterinaria/manifest.json "`
3. `~/bin/carga-segura i141r3-pest-imp -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped --fail-on-empty-test-suite tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php`
4. `env -C data-py .venv/bin/pytest -q tests/importer`
5. `~/bin/carga-segura i141r3-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
5b. `~/bin/carga-segura i141r3-stan-emit -- ./vendor/bin/phpstan analyse -c tests/Generador/fixtures/emisores/phpstan.neon --memory-limit=2G --no-progress`
6. `git diff --name-only --diff-filter=AM origin/develop...HEAD -- "*.php" ":(exclude)tests/Generador/fixtures/**" | xargs -r ./vendor/bin/pint --test`
7. `! git diff f425e822 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`
8. `red-team-fuzzer --base f425e822 .`
9. `universal-pattern-detector --with-semgrep --base f425e822 .` (los dos escáneres aceptan `--base`, comprobado con `--help`
   el 10-dic; los hallazgos los lee el arquitecto en `verificacion.txt`)
10. `test -z "$(git status --porcelain --untracked-files=no)"`

`f425e822` es el HEAD de partida. Tres commits nuevos exactos: Tareas 1, 2 y 3.

**Aceptación del objetivo (la comprueba el arquitecto, no el constructor):** tras publicar la rama como PR a `develop`,
todos los checks del PR en verde (`verificar.sh i141-fix-stepup-mfa-r4 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`).
Sin merge (zona sensible).

## Respuesta a la crítica ronda 4 (Opus, 10-dic)

(1) Verificado en `ManagesTransactions.php:312-324` y `Connection.php:1131-1136`: `disconnect()` deja `pdo` en null y el
rollback posterior lanza `Error`. Se desconecta solo con `transactionLevel() === 0`; el helper del test responde
`transactionLevel` y hay un sexto `it` rojo con nivel 1. (2) PHPDoc literal completo. (3) `merge-base --is-ancestor`
para los 13 SHA (medido: todos ancestros; `1c9ad3a5` no). (4) `244f6788` sí agrega la FK compuesta en la base
(`0002_create_vet_atenciones_table.php:46`): el bullet lo nombra tal cual y se ancla con grep.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus (`consultas.log`: 14:59, 15:02, 15:07 y las dos de este lote). Las objeciones de la
ronda 5 quedaron resueltas en el plan antes de sellar; se sella con `ARQ_CRITICA_PLAN=0` por el tope de rondas:
1. Séptimo `it`: transacción abierta, closure bien, restaurar falla → sin `disconnect` y el fallo sale (cubre la
   segunda rama `transactionLevel() === 0`). Conteos actualizados a siete.
2. El rojo corre el archivo completo, sin `--filter`, y una verificación aparte exige `7 failed` y `2 passed` (o `2 warnings`, ver «Por qué existe r4»).
3. **Seguridad (declarada, no corregida):** el caso residual de una transacción que quien llama confirma tras un
   fallo de restauración queda en «Fuera de alcance» y se reporta a César. Es menor para este plan: un fallo SQL
   aborta la transacción en PostgreSQL (el `COMMIT` se vuelve `ROLLBACK` y revierte `app.tenant_id`); solo un
   fallo que no llegue a la base lo dejaría vivo. Zona sensible: la PR no se fusiona sin la revisión de otra casa.

## Fuera de alcance

- Si restaurar `app.tenant_id` falla dentro de una transacción que quien llama captura y confirma, el tenant de
  `comoTenant` queda en la sesión; los workers de cola sin middleware lo heredan en la RLS (el query builder directo,
  no Eloquent). Se reporta a César.

- B1: hashear `password` de tablas que no son `users`/`usuarios` (se reporta a César; cambia el contrato del IR).
- Exportación ARCOP en tiempo de ejecución con campos cifrados ocultos; escrituras masivas que se saltan los hooks en
  MariaDB; versión mínima de PostgreSQL para `SET NULL (col)`; roles con `BYPASSRLS`.
- `set_config` con réplicas de lectura (`read`/`write` split, `useReadPdo`): `comoTenant` y `FijarTenantEnPostgres`
  fijan solo en la conexión de lectura; se reporta a César, no se da por cerrado.
- Commits `791c57eb`, `49cd2e17`, `1c9ad3a5` de `fix/import-emisores-datos` (columna de tenant del pivote,
  `PivoteDeTenantBuilder` para escrituras masivas, FK compuestas con RLS del pivote) NO integrados en esta rama:
  conflicto previsible con la Tarea 2 en `AlcanceDeTenantEmitter.php`; se reporta a César.
- No hay prueba de `comoTenant` contra PostgreSQL real: el doble de conexión solo comprueba el SQL enviado; queda
  pendiente (ningún job de la CI llama a `comoTenant`).
- Rebase o reescritura de los commits de las dependencias; publicar sus ramas por separado.
- Push, PR o merge (los hace el arquitecto); levantar bases de datos o contenedores.

## Respuesta a la crítica de opus (r4, ronda 1, 10-dic)

1. El Pest de `tests/Generador/Importador` de la Tarea 1 se registra después del commit de la Tarea 2 (literal).
2. El grep del rojo fija el recuento: `Tests: +7 failed, 2 (passed|warnings) \(`.
3. Nombres `i141r3-*` de carga-segura sin renombrar y comprobación de que no queda el constructor de r3.

## Respuesta a la crítica de opus (r4, ronda 2, 10-dic)

1. Los cinco `it` que esperan una excepción comprueban además `AlcanceDeTenant::tenantActual()` nulo: el contexto
   estático no queda pegado (fuga entre tenants en Octane/cola). El recuento del rojo no cambia (7 fallan, 2 pasan).

PLAN_LISTO
