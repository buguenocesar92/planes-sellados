# Plan rescate-red-segura-b (parte B de 2): integración de `hefesto/red-segura` en `hefesto-rescate`

Spec: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` (commit 97e8184). Se usan §7.4, §7.7, §9.1,
§9.2, §10.2 y §13 fila 2. La spec manda en todo lo que este plan no fije. Las decisiones no se reabren.
Entidad Hefesto. Zona sensible de seguridad: después de construir pasa por `/security-review`.

**Base:** la rama `feature/rescate-red-segura` en el worktree `/home/cesar/ai-worktrees/hefesto-rescate-red-segura`, con
cuatro planes ya aprobados y construidos, en este orden: `rescate-contrato` (A del carril 1), `rescate-contrato-b` (B
del carril 1), `rescate-red-segura` (parte A de este carril, el paquete) y `rescate-red-segura-endurecer` (cambió
firmas del paquete; este plan ya usa las nuevas). La Tarea 1 lo comprueba.

## Diagnóstico

### Lo que dejan los planes anteriores (contrato real; la firma es una sola)
Del carril 1 (planes en `/home/cesar/ai-worktrees/hefesto-rescate-contrato/.superpowers/minimax/`):
- `Hefesto\Rescate\Modelos\Rescate` (A, `plan.md:869-892`), un modelo Eloquent con `id` ULID en mayúsculas.
  - Columnas que se usan aquí: `dominio`, `subdominios` (array), `hosts_medios_aprobados` (array de
    `{host, aprobado_en, actor}`, B `plan.md:102,638`) y `prueba` (array con `metodo` y `desafio_sha256`, §7.7).
- `Hefesto\Rescate\Custodia\CredencialDeOrigen` (B `plan.md:334-338`), **la única firma**: `final readonly`, con
  `string $tipo` (`woo_rest|wp_app_password|odoo_api_key`), `string $usuario`, `string $clave` y
  `?string $baseDeDatosOdoo`. Este último es obligatorio con Odoo y cumple `^[A-Za-z0-9_.-]{1,63}$`.
  - **No tiene host de API.** Las credenciales van solo a `dominio`. **Decisión del coordinador:** en la v1, una Woo en
    un subdominio distinto del dominio verificado es un caso humano.
- `Hefesto\Rescate\Custodia\ResultadoDeValidacion` (B `plan.md:340`): `valida`, `no_autoriza`,
  `permisos_insuficientes` y `origen_sin_https`. Los casos van en PascalCase.
- `Hefesto\Rescate\Red\PuertaDeRed::validarCredencial(Rescate $rescate, CredencialDeOrigen $credencial): ResultadoDeValidacion`
  (B `plan.md:343`). Hoy está enlazada con `bindIf` a `PuertaDeRedNoConfigurada`.
- `Hefesto\Rescate\Verificacion\DominioRegistrable::registrable(string $host): ?string` (B `plan.md:90`), con la
  sección privada de la PSL. Enlazada con `bindIf` a `DominioRegistrableNoConfigurado` (`plan.md:114`).
- `Hefesto\Rescate\Verificacion\Desafio::coincide` (A `plan.md:826-840`). Quita comillas y `\0` y no exige el
  patrón de 43 caracteres, así que **choca** con el formato que confirmó el portal (parte A, Diagnóstico). La Tarea 3
  lo hace delegar en el paquete.
- `Custodia` (B `plan.md:348-420`) escribe la llave de datos en `<directorio_llaves>/<rescate_id>.key` (temporal y
  `rename`) y lee la privada X25519 de `llave_privada_ruta`, todo con funciones de archivo sueltas. La Tarea 4 lo pasa
  a `ArchivoDeLlave`.
- Tests del carril 1: `tests/Pest.php` aplica `TestCase` + `RefreshDatabase` a `Feature`
  (A `plan.md:934`) y trae el helper `rescate(string $estado, array $atributos): Rescate` (`plan.md:948-957`).
  `tests/TestCase.php` usa sqlite en memoria (`plan.md:903-921`).
- CI (B, Tarea 4): pasos de instalación, Pest y PHPStan para `packages/hefesto-rescate` en el job `tests`. Ese job ya
  tiene un servicio `redis:7-alpine` en `127.0.0.1:6379` (`.github/workflows/ci.yml:60-66`, con `REDIS_HOST` en
  `:75`). La prueba concurrente lo usa en CI, y en local levanta su propio `redis-server` (Tarea 1). No hace falta
  `apt-get`.
- `composer.json` de `hefesto-rescate` (A `plan.md:714-745`) ya usa un repositorio `path` hacia `../hefesto-php`, y
  se suma otro igual.

De la parte A de este carril y de `rescate-red-segura-endurecer` (paquete `hefesto/red-segura`, firmas reales):
- `ClienteHttpSeguro::crear(array $redesPropias, ?LimitesDeRed $limites = null, ?Ritmo $ritmo = null)`
  (`src/ClienteHttpSeguro.php:61`): con `[]` lanza `InvalidArgumentException` («…exige las IP públicas del VPS…»), y
  arma resolvedor del sistema, `TransporteCurl` y `RedesProhibidas` con el **mismo** validador de redes. El
  constructor explícito `new ClienteHttpSeguro(ResolvedorDns, Transporte, RedesProhibidas = new RedesProhibidas, …)`
  (`:44`) queda para los tests con dobles.
- `obtener(HostsPermitidos, PeticionDeRed): RespuestaDeRed` (`:80`) y
  `postJsonRpc(HostsPermitidos $permitidos, string $hostDeLaApi, string $urlBase, string $ruta, array $cuerpo, array $rutasPermitidas, string $agenteDeUsuario = 'HefestoRedSegura/1')`
  (`:151`). `$hostDeLaApi` ata la credencial: normalizado tiene que ser **igual** al host de `$urlBase` o da
  `credencial_fuera_de_host`; además el host tiene que estar en `$permitidos`, `$urlBase` tiene que ser https y con
  ruta `/`, y el paquete solo deja pasar `authenticate` y `execute_kw` con `OPERACIONES_ODOO`. `ClienteDeOrigen` pasa
  como `$hostDeLaApi` el `dominio` verificado del rescate (las credenciales van solo a `dominio`, decisión de abajo).
- `PeticionDeRed` (`get`, `conAutorizacionBasica(host, usuario, clave)`, `conAgenteDeUsuario`, `conTopeDeCuerpo`,
  `topeDeCuerpo`, `tipo`), `HostsPermitidos(array $hosts, array $hostsSoloMedios = [])`, `LimitesDeRed`
  (`porDefecto()`, `topeMedioBytes`, `plazoDnsMs`), `Politica\RedesProhibidas(array $extra = [])`, `Secreto`,
  `PeticionRechazada(MotivoDeRechazo $motivo, ?string $host = null)` y `MotivoDeRechazo` (`operacion_no_permitida`,
  `limite_alcanzado`, `tls_fallido`, `ip_prohibida`…).
- `Verificacion\VerificadorDeDominio::__construct(ClienteHttpSeguro $cliente, ResolvedorDns $resolvedor)` (`:23`),
  `porTxt(string $dominio, string $desafioSha256)` y
  `porArchivo(string $dominio, string $desafioSha256, string $agenteDeUsuario = 'HefestoRedSegura/1')` (`:49`).
  `porArchivo` ya **no** recibe hosts: arma `new HostsPermitidos([dominio])` por dentro. Resultados `NoPublicado`,
  `ValorDistinto` y `Coincide`.
- `Verificacion\Desafio::comprobar(string, string): ResultadoDeVerificacion` (lanza `InvalidArgumentException` con un
  sha mal formado) y `Psl\ListaDeSufijos::porDefecto()->registrable(string): ?string`.
- `Arquitectura\EscanerDeSalidas::violaciones(string $dir, array{curl?, archivos?, literales?} $permitidos): list<string>`:
  vive en `src/` (namespace `Hefesto\RedSegura\Arquitectura`), no en los soportes de prueba.
- Los soportes de prueba en `packages/hefesto-red-segura/tests/Soporte/` (`ResolvedorFalso`, `TransporteFalso`,
  `ServidorLocal`, `Rechazo`). `ServidorLocal::lanzar()` devuelve un `Symfony\Component\Process\Process` (lo trae
  `laravel/framework` de `require-dev` del motor). Viven solo ahí, y el `Pest.php` del motor los registra (Tarea 1).

### Decisiones del coordinador que aplica este plan
- **Odoo:** la lista cerrada de la spec (`spec:604`) se valida **aquí**, en `ClienteDeOrigen`, antes de llamar a
  `postJsonRpc`, y el cuerpo lo arma `ClienteDeOrigen` (nadie le pasa un cuerpo libre). Solo se admiten
  `common.authenticate` y `object.execute_kw` con `search_read`, `fields_get` o `read` sobre
  `product.template`, `product.product`, `product.category`, `res.partner`, `sale.order`, `sale.order.line`,
  `stock.quant` y `website.page`. Cualquier otra operación da `operacion_no_permitida` sin enviar nada ni consumir
  presupuesto. Solo se usa `/jsonrpc`: `/web/dataset/call_kw` exige una sesión por cookie, que el motor no mantiene.
- **Presupuesto de medios atómico:** se reserva antes de transferir, con un script Lua (`INCRBY` condicionado) en
  Redis. La reserva es `min(20 MiB, lo que queda)`, y la descarga se acota a lo reservado con `conTopeDeCuerpo`. Después
  se devuelve lo que no se usó, y todo si la descarga falla. Un test con 8 procesos y un `redis-server` efímero
  demuestra que el total nunca pasa el tope.
- **Validación de credenciales:** se comprueban el `content-type` y la estructura de éxito específica (Woo: lista JSON;
  WP: objeto con `id` entero y sin `code`; Odoo: `result` entero). Un 200 con HTML, con JSON malformado o con un objeto
  de error es `respuesta_inesperada`. Solo `tls_fallido` da `origen_sin_https`. El tiempo agotado, la conexión
  rechazada y el DNS caído se propagan como transitorios.
- **`ArchivoDeLlave`:** raíz fija, nombre derivado de un ULID validado, sin symlinks y con modo 0600 fijo, sin
  parámetro.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Adapter**, el que eligió el carril 1. `PuertaDeRedSegura`
  adapta `ClienteDeOrigen` a la interfaz `PuertaDeRed`, y `DominioRegistrablePsl` adapta `ListaDeSufijos` a
  `DominioRegistrable`.
- Regla de conveniencia (`claude-arquitecto.sh patron adapter`): usar Adapter cuando una clase existente tiene que
  trabajar con una interfaz que no calza. Aquí las dos interfaces ya las fijó el carril 1, con sus dobles y su enlace
  que falla cerrado. El paquete tiene su propia API, que también usa el portal, y no puede depender de
  `hefesto-rescate`.
- Enlace oficial: https://refactoring.guru/design-patterns/adapter
- **Strategy** para `ContadorAtomico`: `ContadorRedis` en producción y `ContadorEnMemoria` en los tests unitarios.
  Regla: hay variantes reales que se intercambian (Redis compartido entre trabajadores y un doble sin servicio).
  Enlace: https://refactoring.guru/design-patterns/strategy
- No hay Decorator, Proxy, Factory ni Chain of Responsibility. `ClienteDeOrigen` usa el cliente, pero no implementa su
  interfaz.

## Tarea 1: base, dependencia `path`, `ContadorAtomico` en Redis y `PresupuestoDeRescate` (prueba concurrente)

Precondición (no es TDD; si algo falla, **para** y escribe `bloqueo.md` sin tocar nada). Con
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:
`bash $S/verificar.sh rescate-red-segura-b 1 'test "$(git rev-parse --abbrev-ref HEAD)" = feature/rescate-red-segura && test -f packages/hefesto-red-segura/src/ClienteHttpSeguro.php && test -f packages/hefesto-red-segura/src/Verificacion/VerificadorDeDominio.php && grep -qF "public static function crear(array \$redesPropias" packages/hefesto-red-segura/src/ClienteHttpSeguro.php && grep -qF "string \$hostDeLaApi, string \$urlBase" packages/hefesto-red-segura/src/ClienteHttpSeguro.php && grep -qF "function porArchivo(string \$dominio, string \$desafioSha256" packages/hefesto-red-segura/src/Verificacion/VerificadorDeDominio.php && test -f packages/hefesto-red-segura/src/Arquitectura/EscanerDeSalidas.php && grep -q "fin tarea=final rojo=0 exit=0" .superpowers/minimax/rescate-red-segura-endurecer/verificacion.txt && grep -qF "function validarCredencial(Rescate" packages/hefesto-rescate/src/Red/PuertaDeRed.php && grep -q "baseDeDatosOdoo" packages/hefesto-rescate/src/Custodia/CredencialDeOrigen.php && test -f packages/hefesto-rescate/src/Verificacion/DominioRegistrable.php && grep -q "fin tarea=final rojo=0 exit=0" .superpowers/minimax/rescate-red-segura/verificacion.txt && (command -v redis-server || test -n "$RESCATE_TEST_REDIS")'`

Cambios:
- `packages/hefesto-rescate/composer.json`: en `repositories` se suma
  `{"type": "path", "url": "../hefesto-red-segura", "options": {"symlink": true}}`; en `require`,
  `"hefesto/red-segura": "*@dev"`; y en `suggest`, `"ext-redis": "ContadorRedis (presupuesto atómico compartido)"`.
  Si el `EsqueletoTest` del carril 1 fija las claves de `require`, se agrega ahí `hefesto/red-segura` y nada más.
- `packages/hefesto-rescate/tests/Pest.php`: en el autoload a mano, el prefijo `Hefesto\RedSegura\Tests\Soporte\` →
  `dirname(__DIR__).'/vendor/hefesto/red-segura/tests/Soporte'`, **antes** del de `Hefesto\Rescate\`. Ningún
  autoload de producción ve esos dobles.
- `.gitignore` de `hefesto-rescate`: ya ignora `build/` si el carril 1 lo puso. Si no, se agrega `build/`.

Archivos nuevos en `packages/hefesto-rescate/` (todo PHP con `declare(strict_types=1);`):
- `src/Red/EtapaDeRed.php`:
  `enum EtapaDeRed: string { case Diagnostico = 'diagnostico'; case Extraccion = 'extraccion'; case Verificacion = 'verificacion'; case Corte = 'corte'; }`.
- `src/Red/TopesDeRescate.php`: `final readonly class`, con `urlsDiagnostico = 2000`, `urlsExtraccion = 20000` y
  `bytesMedios = 3 * 1024 ** 3`.
- `src/Red/ContadorAtomico.php`: interfaz con tres métodos.
  - `reservarHasta(string $clave, int $maximo, int $tope, int $ttlSegundos): int` reserva de forma atómica
    `min($maximo, $tope - usado)` y la devuelve. Devuelve 0 si no queda nada.
  - `devolver(string $clave, int $cantidad): void` nunca baja de 0.
  - `valor(string $clave): int`.
- `src/Red/ContadorRedis.php`: `final class`, con
  `__construct(Illuminate\Contracts\Redis\Factory $redis, ?string $conexion = null)`.
  - Usa `$redis->connection($conexion)->client()` **dentro de cada operación** (perezoso), nunca en el constructor:
    resolver `PuertaDeRed` en un test sin Redis no debe abrir conexión. Si no es `\Redis` (phpredis), lanza
    `LogicException('ContadorRedis requiere phpredis')`.
  - Las claves pasan por `$cliente->_prefix()`.
  - `reservarHasta` hace `$cliente->eval(self::LUA_RESERVAR, [$clave, $maximo, $tope, $ttl], 1)` con este Lua, tal
    cual:
    ```lua
    local usado = tonumber(redis.call('GET', KEYS[1]) or '0')
    local disponible = tonumber(ARGV[2]) - usado
    if disponible <= 0 then return 0 end
    local r = math.min(tonumber(ARGV[1]), disponible)
    redis.call('INCRBY', KEYS[1], r)
    if redis.call('TTL', KEYS[1]) < 0 then redis.call('EXPIRE', KEYS[1], ARGV[3]) end
    return r
    ```
  - `devolver` usa este Lua:
    ```lua
    local v = redis.call('DECRBY', KEYS[1], ARGV[1])
    if v < 0 then redis.call('SET', KEYS[1], 0, 'KEEPTTL') end
    return 1
    ```
  - `valor` hace `GET`. Sin la clave, 0.
- `src/Red/PresupuestoDeRescate.php`: `final class`, con
  `__construct(ContadorAtomico $contador, TopesDeRescate $topes = new TopesDeRescate)`.
  - `rescateId` tiene que cumplir `^[0-7][0-9A-HJKMNP-TV-Z]{25}$`; si no, `InvalidArgumentException`.
  - Claves: `rescate-red:urls:{id}:{etapa}` y `rescate-red:medios:{id}`, con un TTL de 120 días.
  - `reservarPeticion(string $id, EtapaDeRed $etapa): void`: solo cuenta en Diagnostico y Extraccion. Hace
    `reservarHasta(clave, 1, tope de la etapa)`, y un 0 da `PeticionRechazada(limite_alcanzado)`.
  - `reservarMedio(string $id, int $maximo): int`: `reservarHasta(clave, $maximo, bytesMedios)`. Un 0 da
    `limite_alcanzado`; si no, devuelve lo reservado.
  - `devolverMedio(string $id, int $bytes): void`.
  - `usados(string $id, EtapaDeRed $etapa): int` y `mediosUsados(string $id): int`.
- `tests/Soporte/ContadorEnMemoria.php` (namespace `Hefesto\Rescate\Tests\Soporte`): la misma semántica en un arreglo.
- `tests/Soporte/RedisEfimero.php`, tal cual:

```php
<?php

declare(strict_types=1);

namespace Hefesto\Rescate\Tests\Soporte;

use Hefesto\RedSegura\Tests\Soporte\ServidorLocal;
use Hefesto\Rescate\Red\ContadorRedis;
use Illuminate\Redis\RedisManager;
use RuntimeException;
use Symfony\Component\Process\Process;

/**
 * Redis para la prueba concurrente. En CI usa el servicio redis:7-alpine del job (RESCATE_TEST_REDIS=host:puerto).
 * En local levanta su propio redis-server en 127.0.0.1 y un puerto efímero, sin disco. Sin ninguno de los dos, la
 * prueba FALLA: la reserva atómica nunca queda sin probar.
 */
final class RedisEfimero
{
    private const BASE = 15;

    private static ?Process $proceso = null;

    private static string $host = '127.0.0.1';

    private static int $puerto = 0;

    public static function iniciar(): void
    {
        $externo = (string) getenv('RESCATE_TEST_REDIS');
        if ($externo !== '') {
            if (preg_match('/^127\.0\.0\.1:(\d{2,5})$/', $externo, $m) !== 1) {
                throw new RuntimeException('RESCATE_TEST_REDIS tiene que ser 127.0.0.1:<puerto>');
            }
            self::$puerto = (int) $m[1];
        } else {
            $binario = (string) (getenv('REDIS_SERVER_BIN') ?: trim((string) shell_exec('command -v redis-server')));
            if ($binario === '' || ! is_executable($binario)) {
                throw new RuntimeException('falta Redis: instala redis-server en local o define RESCATE_TEST_REDIS=127.0.0.1:<puerto>');
            }
            self::$puerto = ServidorLocal::puertoLibre();
            self::$proceso = ServidorLocal::lanzar([$binario, '--port', (string) self::$puerto, '--bind', '127.0.0.1', '--save', '', '--appendonly', 'no', '--protected-mode', 'yes']);
            ServidorLocal::esperar(self::$puerto, self::$proceso);
        }
        // Base propia y vacía: en CI el servicio se comparte con otros tests del job, que usan la base 0.
        self::cliente()->flushDB();
    }

    /** Un contador con su propia conexión: llamarlo dentro de cada proceso hijo. */
    public static function contador(): ContadorRedis
    {
        return new ContadorRedis(self::manager(), 'default');
    }

    public static function detener(): void
    {
        self::cliente()->flushDB();
        if (self::$proceso !== null) {
            self::$proceso->stop(2);
            self::$proceso = null;
        }
    }

    private static function manager(): RedisManager
    {
        return new RedisManager(app(), 'phpredis', ['default' => ['host' => self::$host, 'port' => self::$puerto, 'database' => self::BASE]]);
    }

    private static function cliente(): \Redis
    {
        $cliente = self::manager()->connection('default')->client();
        if (! $cliente instanceof \Redis) {
            throw new RuntimeException('la prueba concurrente requiere phpredis');
        }

        return $cliente;
    }
}
```

Test `packages/hefesto-rescate/tests/Feature/Red/PresupuestoDeRescateTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionRechazada;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\Rescate\Red\EtapaDeRed;
use Hefesto\Rescate\Red\PresupuestoDeRescate;
use Hefesto\Rescate\Red\TopesDeRescate;
use Hefesto\Rescate\Tests\Soporte\ContadorEnMemoria;
use Hefesto\Rescate\Tests\Soporte\RedisEfimero;

const RRSB_ID = '01JF00000000000000000ABCDE';

it('los topes por omisión son los de la spec §9.1.5', function () {
    $t = new TopesDeRescate;

    expect([$t->urlsDiagnostico, $t->urlsExtraccion, $t->bytesMedios])->toBe([2000, 20000, 3 * 1024 ** 3]);
});

it('cuenta URLs por etapa, corta al tope y no cuenta verificación ni corte', function () {
    $p = new PresupuestoDeRescate(new ContadorEnMemoria, new TopesDeRescate(urlsDiagnostico: 2));

    $p->reservarPeticion(RRSB_ID, EtapaDeRed::Diagnostico);
    $p->reservarPeticion(RRSB_ID, EtapaDeRed::Diagnostico);
    expect(Rechazo::de(fn () => $p->reservarPeticion(RRSB_ID, EtapaDeRed::Diagnostico)))->toBe(MotivoDeRechazo::LimiteAlcanzado);

    $p->reservarPeticion(RRSB_ID, EtapaDeRed::Verificacion);
    $p->reservarPeticion(RRSB_ID, EtapaDeRed::Corte);
    expect($p->usados(RRSB_ID, EtapaDeRed::Diagnostico))->toBe(2)
        ->and($p->usados(RRSB_ID, EtapaDeRed::Verificacion))->toBe(0);
});

it('reserva medios hasta lo que queda, devuelve lo no usado y nunca baja de cero', function () {
    $p = new PresupuestoDeRescate(new ContadorEnMemoria, new TopesDeRescate(bytesMedios: 100));

    expect($p->reservarMedio(RRSB_ID, 70))->toBe(70)
        ->and($p->reservarMedio(RRSB_ID, 70))->toBe(30)
        ->and(Rechazo::de(fn () => $p->reservarMedio(RRSB_ID, 1)))->toBe(MotivoDeRechazo::LimiteAlcanzado);

    $p->devolverMedio(RRSB_ID, 60);
    expect($p->mediosUsados(RRSB_ID))->toBe(40);
    $p->devolverMedio(RRSB_ID, 1000);
    expect($p->mediosUsados(RRSB_ID))->toBe(0);
});

it('rechaza un id de rescate que no es un ULID', function (string $id) {
    expect(fn () => (new PresupuestoDeRescate(new ContadorEnMemoria))->reservarPeticion($id, EtapaDeRed::Diagnostico))->toThrow(InvalidArgumentException::class);
})->with(['../x', '01jf00000000000000000abcde', 'a:b', '']);

it('con Redis real, ocho procesos que reservan a la vez nunca pasan el tope de medios', function () {
    RedisEfimero::iniciar();
    $dir = dirname(__DIR__, 3).'/build/concurrencia-'.bin2hex(random_bytes(4));
    mkdir($dir, 0700, true);
    $tope = 20 * 1024 * 1024;
    $bloque = 1024 * 1024 + 7; // no divide al tope: la última reserva es parcial

    try {
        $pids = [];
        for ($h = 0; $h < 8; $h++) {
            $pid = pcntl_fork();
            if ($pid === 0) {
                $p = new PresupuestoDeRescate(RedisEfimero::contador(), new TopesDeRescate(bytesMedios: $tope));
                $concedido = 0;
                for ($i = 0; $i < 10; $i++) {
                    try {
                        $concedido += $p->reservarMedio(RRSB_ID, $bloque);
                    } catch (PeticionRechazada) {
                    }
                }
                file_put_contents($dir.'/'.$h, (string) $concedido);
                posix_kill(posix_getpid(), SIGKILL);
            }
            $pids[] = $pid;
        }
        foreach ($pids as $pid) {
            pcntl_waitpid($pid, $estado);
        }
        $archivos = glob($dir.'/*') ?: [];
        $total = array_sum(array_map(static fn (string $f): int => (int) file_get_contents($f), $archivos));

        expect($archivos)->toHaveCount(8)
            ->and($total)->toBe($tope)
            ->and((new PresupuestoDeRescate(RedisEfimero::contador(), new TopesDeRescate(bytesMedios: $tope)))->mediosUsados(RRSB_ID))->toBe($tope);
    } finally {
        RedisEfimero::detener();
        array_map('unlink', glob($dir.'/*') ?: []);
        @rmdir($dir);
    }
});

it('con Redis real, devolver nunca deja el contador negativo', function () {
    RedisEfimero::iniciar();

    try {
        $p = new PresupuestoDeRescate(RedisEfimero::contador(), new TopesDeRescate(bytesMedios: 100));
        $p->reservarMedio(RRSB_ID, 40);
        $p->devolverMedio(RRSB_ID, 500);

        expect($p->mediosUsados(RRSB_ID))->toBe(0)
            ->and($p->reservarMedio(RRSB_ID, 100))->toBe(100);
    } finally {
        RedisEfimero::detener();
    }
});
```

Verificación (primero `~/bin/carga-segura rrsb-cu -- bash -c 'cd packages/hefesto-rescate && composer update hefesto/red-segura --no-interaction'`):
- Rojo: `~/bin/carga-segura rrsb-t1 -- bash $S/verificar.sh rescate-red-segura-b 1 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest tests/Feature/Red/PresupuestoDeRescateTest.php'`
- Verde: `~/bin/carga-segura rrsb-t1 -- bash $S/verificar.sh rescate-red-segura-b 1 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest tests/Feature/Red/PresupuestoDeRescateTest.php'` → 0 fallidos y 0 omitidos.

## Tarea 2: `ClienteDeOrigen`: hosts del rescate, User-Agent, reserva de medios y lista cerrada de Odoo

Archivo nuevo `packages/hefesto-rescate/src/Red/ClienteDeOrigen.php`: `final class`, con
`__construct(ClienteHttpSeguro $cliente, PresupuestoDeRescate $presupuesto, LimitesDeRed $limites = new LimitesDeRed)`.
- `const MODELOS_ODOO = ['product.template', 'product.product', 'product.category', 'res.partner', 'sale.order', 'sale.order.line', 'stock.quant', 'website.page']`
  (los de `spec:604`, en ese orden).
- `const METODOS_ODOO = ['search_read', 'fields_get', 'read']`.
- `const KWARGS_ODOO = ['fields', 'limit', 'offset', 'order', 'attributes']`.
- `static hostsDe(Rescate $r): HostsPermitidos`: `[dominio, ...subdominios]` y, como hosts solo de medios, la columna
  `host` de `hosts_medios_aprobados`.
- `static agenteDeUsuario(string $rescateId): string`:
  `HefestoRescate/1 (+https://hefesto-studio.cl/rescate; rescate={últimos 8 del id en minúsculas})`.
- `obtener(Rescate $r, EtapaDeRed $etapa, PeticionDeRed $peticion): RespuestaDeRed`, en este orden:
  1. `reservarPeticion`.
  2. Si es `Medio`: `$reservado = reservarMedio(id, min(topeMedioBytes, topeDeCuerpo() ?? topeMedioBytes))` y
     `conTopeDeCuerpo($reservado)`, para que la descarga no pueda pasar de lo reservado.
  3. `conAgenteDeUsuario(...)` y `$cliente->obtener(hostsDe($r), $peticion)`.
  4. Si es `Medio`: `devolverMedio($reservado - strlen($cuerpo))` si la descarga salió bien, o `devolverMedio($reservado)`
     en un `catch` que vuelve a lanzar.
- `odooAutenticar(Rescate $r, CredencialDeOrigen $c): RespuestaDeRed`, etapa Verificacion (no cuenta).
  - Exige `tipo === 'odoo_api_key'`; si no, `InvalidArgumentException`.
  - Cuerpo, tal cual:
    `{"jsonrpc":"2.0","method":"call","id":1,"params":{"service":"common","method":"authenticate","args":[<base>,<usuario>,<clave>,{}]}}`.
  - Llama a `postJsonRpc(hostsDe($r), $r->dominio, 'https://'.$r->dominio, '/jsonrpc', $cuerpo, ['/jsonrpc'], agente)`.
    El segundo argumento (`$hostDeLaApi`) es siempre el `dominio` verificado: nunca un subdominio ni un valor que
    venga de la credencial o del llamador.
- `odooLlamar(Rescate $r, EtapaDeRed $etapa, CredencialDeOrigen $c, int $uid, string $modelo, string $metodo, array $args = [], array $kwargs = []): RespuestaDeRed`.
  - **Antes de todo**, sin consumir presupuesto ni enviar nada, rechaza con `PeticionRechazada(operacion_no_permitida)`
    en estos casos:
    - `tipo` distinto de `odoo_api_key`;
    - `$uid ≤ 0`;
    - modelo fuera de `MODELOS_ODOO`, o método fuera de `METODOS_ODOO`;
    - `$args` que no es lista;
    - una clave de `$kwargs` fuera de `KWARGS_ODOO`.
  - Después hace `reservarPeticion($etapa)` y arma el cuerpo, tal cual:
    `{"jsonrpc":"2.0","method":"call","id":1,"params":{"service":"object","method":"execute_kw","args":[<base>,<uid>,<clave>,<modelo>,<metodo>,<args>,<kwargs como objeto, {} si vacío>]}}`.
  - Llama a `postJsonRpc` igual que `odooAutenticar` (mismo `$hostDeLaApi` = `dominio`).

Test `packages/hefesto-rescate/tests/Feature/Red/ClienteDeOrigenTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionDeRed;
use Hefesto\RedSegura\Politica\RedesProhibidas;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\RedSegura\Tests\Soporte\ResolvedorFalso;
use Hefesto\RedSegura\Tests\Soporte\TransporteFalso;
use Hefesto\RedSegura\TipoDeRecurso;
use Hefesto\RedSegura\Transporte\RespuestaCruda;
use Hefesto\Rescate\Custodia\CredencialDeOrigen;
use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Red\ClienteDeOrigen;
use Hefesto\Rescate\Red\EtapaDeRed;
use Hefesto\Rescate\Red\PresupuestoDeRescate;
use Hefesto\Rescate\Red\TopesDeRescate;
use Hefesto\Rescate\Tests\Soporte\ContadorEnMemoria;

/** IP pública del VPS de prueba: con ella en las redes propias, un dominio que resuelva ahí no se alcanza. */
const RRSB_IP_VPS = '5.189.140.10';

function rrsbRescate(): Rescate
{
    return rescate('extrayendo', [
        'id' => '01JF00000000000000000ABCDE',
        'dominio' => 'ejemplo.cl',
        'subdominios' => ['www.ejemplo.cl'],
        'hosts_medios_aprobados' => [['host' => 'cdn.otro.com', 'aprobado_en' => '2026-11-29T12:00:00Z', 'actor' => 'cesar']],
    ]);
}

/** @return array{ClienteDeOrigen, TransporteFalso, PresupuestoDeRescate} */
function rrsbCliente(TopesDeRescate $topes = new TopesDeRescate): array
{
    $t = new TransporteFalso;
    $r = new ResolvedorFalso(['ejemplo.cl' => [['93.184.216.34']], 'www.ejemplo.cl' => [['93.184.216.34']], 'cdn.otro.com' => [['93.184.216.34']], 'evil.com' => [['93.184.216.34']]]);
    $p = new PresupuestoDeRescate(new ContadorEnMemoria, $topes);

    return [new ClienteDeOrigen(new ClienteHttpSeguro($r, $t, new RedesProhibidas([RRSB_IP_VPS.'/32'])), $p), $t, $p];
}

function rrsbOdoo(): CredencialDeOrigen
{
    return new CredencialDeOrigen('odoo_api_key', 'lector@ejemplo.cl', 'clave-odoo', 'ejemplo-prod');
}

it('solo admite los hosts de la prueba y los medios aprobados del rescate', function () {
    [$cliente] = rrsbCliente();
    $r = rrsbRescate();

    expect($cliente->obtener($r, EtapaDeRed::Diagnostico, PeticionDeRed::get('https://www.ejemplo.cl/'))->estado)->toBe(200)
        ->and(Rechazo::de(fn () => $cliente->obtener($r, EtapaDeRed::Diagnostico, PeticionDeRed::get('https://evil.com/'))))->toBe(MotivoDeRechazo::HostNoPermitido)
        ->and(Rechazo::de(fn () => $cliente->obtener($r, EtapaDeRed::Diagnostico, PeticionDeRed::get('https://cdn.otro.com/pagina'))))->toBe(MotivoDeRechazo::HostNoPermitido);
});

it('un dominio del rescate que resuelve a la IP propia del VPS es ip_prohibida y no sale nada', function () {
    $t = new TransporteFalso;
    $r = new ResolvedorFalso(['ejemplo.cl' => [[RRSB_IP_VPS]]]);
    $cliente = new ClienteDeOrigen(new ClienteHttpSeguro($r, $t, new RedesProhibidas([RRSB_IP_VPS.'/32'])), new PresupuestoDeRescate(new ContadorEnMemoria));

    expect(Rechazo::de(fn () => $cliente->obtener(rrsbRescate(), EtapaDeRed::Diagnostico, PeticionDeRed::get('https://ejemplo.cl/'))))->toBe(MotivoDeRechazo::IpProhibida)
        ->and(Rechazo::de(fn () => $cliente->odooAutenticar(rrsbRescate(), rrsbOdoo())))->toBe(MotivoDeRechazo::IpProhibida)
        ->and($t->solicitudes)->toBe([]);
});

it('identifica el rescate en el User-Agent', function () {
    [$cliente, $t] = rrsbCliente();
    $cliente->obtener(rrsbRescate(), EtapaDeRed::Diagnostico, PeticionDeRed::get('https://ejemplo.cl/'));

    expect(ClienteDeOrigen::agenteDeUsuario('01JF00000000000000000ABCDE'))->toBe('HefestoRescate/1 (+https://hefesto-studio.cl/rescate; rescate=000abcde)')
        ->and($t->cabecerasDe(0))->toContain('User-Agent: HefestoRescate/1 (+https://hefesto-studio.cl/rescate; rescate=000abcde)');
});

it('corta al pasar el tope de URLs antes de enviar', function () {
    [$cliente, $t] = rrsbCliente(new TopesDeRescate(urlsDiagnostico: 2));
    $get = fn () => $cliente->obtener(rrsbRescate(), EtapaDeRed::Diagnostico, PeticionDeRed::get('https://ejemplo.cl/'));

    $get();
    $get();
    expect(Rechazo::de($get))->toBe(MotivoDeRechazo::LimiteAlcanzado)->and($t->solicitudes)->toHaveCount(2);
});

it('reserva el medio antes de bajarlo, acota la descarga a lo reservado y devuelve lo que no usó', function () {
    [$cliente, $t, $p] = rrsbCliente(new TopesDeRescate(bytesMedios: 30));
    $t->responder('https://cdn.otro.com/a.png', new RespuestaCruda(200, ['content-type' => ['image/png']], str_repeat('p', 8), '93.184.216.34'));
    $medio = fn () => $cliente->obtener(rrsbRescate(), EtapaDeRed::Extraccion, PeticionDeRed::get('https://cdn.otro.com/a.png', TipoDeRecurso::Medio));

    $medio();
    expect($t->solicitudes[0]->topeCuerpoBytes)->toBe(30)->and($p->mediosUsados('01JF00000000000000000ABCDE'))->toBe(8);

    $medio();
    $medio();
    expect($t->solicitudes[2]->topeCuerpoBytes)->toBe(14)->and($p->mediosUsados('01JF00000000000000000ABCDE'))->toBe(24);
});

it('sin presupuesto de medios no se envía nada, y una descarga fallida devuelve toda la reserva', function () {
    [$cliente, $t, $p] = rrsbCliente(new TopesDeRescate(bytesMedios: 10));
    $t->responder('https://cdn.otro.com/a.png', fn () => throw new Hefesto\RedSegura\PeticionRechazada(MotivoDeRechazo::TiempoAgotado, 'cdn.otro.com'));
    $medio = fn () => $cliente->obtener(rrsbRescate(), EtapaDeRed::Extraccion, PeticionDeRed::get('https://cdn.otro.com/a.png', TipoDeRecurso::Medio));

    expect(Rechazo::de($medio))->toBe(MotivoDeRechazo::TiempoAgotado)
        ->and($p->mediosUsados('01JF00000000000000000ABCDE'))->toBe(0);

    $p->reservarMedio('01JF00000000000000000ABCDE', 10);
    expect(Rechazo::de($medio))->toBe(MotivoDeRechazo::LimiteAlcanzado)->and($t->solicitudes)->toHaveCount(1);
});

it('Odoo: arma el cuerpo de una lectura permitida y lo envía solo a /jsonrpc del dominio', function () {
    [$cliente, $t, $p] = rrsbCliente();
    $t->responder('https://ejemplo.cl/jsonrpc', new RespuestaCruda(200, ['content-type' => ['application/json']], '{"result":[]}', '93.184.216.34'));

    $cliente->odooLlamar(rrsbRescate(), EtapaDeRed::Extraccion, rrsbOdoo(), 7, 'product.template', 'search_read', [[['active', '=', true]]], ['fields' => ['name'], 'limit' => 10]);

    expect(json_decode((string) $t->solicitudes[0]->cuerpoJson(), true))->toBe(['jsonrpc' => '2.0', 'method' => 'call', 'id' => 1, 'params' => ['service' => 'object', 'method' => 'execute_kw', 'args' => ['ejemplo-prod', 7, 'clave-odoo', 'product.template', 'search_read', [[['active', '=', true]]], ['fields' => ['name'], 'limit' => 10]]]])
        ->and((string) $t->solicitudes[0]->url)->toBe('https://ejemplo.cl/jsonrpc')
        ->and($p->usados('01JF00000000000000000ABCDE', EtapaDeRed::Extraccion))->toBe(1);
});

it('Odoo: sin kwargs envía un objeto vacío', function () {
    [$cliente, $t] = rrsbCliente();
    $cliente->odooLlamar(rrsbRescate(), EtapaDeRed::Extraccion, rrsbOdoo(), 7, 'product.product', 'fields_get');

    expect((string) $t->solicitudes[0]->cuerpoJson())->toEndWith('"product.product","fields_get",[],{}]}}');
});

it('Odoo: rechaza toda operación mutadora o fuera de la lista sin enviar nada ni gastar presupuesto', function (string $modelo, string $metodo, array $args, array $kwargs) {
    [$cliente, $t, $p] = rrsbCliente();

    expect(Rechazo::de(fn () => $cliente->odooLlamar(rrsbRescate(), EtapaDeRed::Extraccion, rrsbOdoo(), 7, $modelo, $metodo, $args, $kwargs)))->toBe(MotivoDeRechazo::OperacionNoPermitida)
        ->and($t->solicitudes)->toBe([])
        ->and($p->usados('01JF00000000000000000ABCDE', EtapaDeRed::Extraccion))->toBe(0);
})->with([
    'write' => ['res.partner', 'write', [[1], ['name' => 'x']], []],
    'create' => ['product.template', 'create', [['name' => 'x']], []],
    'unlink' => ['sale.order', 'unlink', [[1]], []],
    'copy' => ['product.product', 'copy', [1], []],
    'execute_kw anidado' => ['product.template', 'execute_kw', [], []],
    'action_' => ['sale.order', 'action_confirm', [[1]], []],
    'search_count (fuera de la spec)' => ['product.template', 'search_count', [[]], []],
    'modelo res.users' => ['res.users', 'search_read', [[]], []],
    'modelo ir.config_parameter' => ['ir.config_parameter', 'read', [[1]], []],
    'kwargs context' => ['product.template', 'search_read', [[]], ['context' => ['active_test' => false]]],
    'args no lista' => ['product.template', 'read', ['ids' => [1]], []],
]);

it('Odoo: rechaza uid inválido y una credencial que no es de Odoo', function () {
    [$cliente, $t] = rrsbCliente();

    expect(Rechazo::de(fn () => $cliente->odooLlamar(rrsbRescate(), EtapaDeRed::Extraccion, rrsbOdoo(), 0, 'product.template', 'read', [[1]])))->toBe(MotivoDeRechazo::OperacionNoPermitida)
        ->and(Rechazo::de(fn () => $cliente->odooLlamar(rrsbRescate(), EtapaDeRed::Extraccion, new CredencialDeOrigen('woo_rest', 'ck', 'cs', null), 7, 'product.template', 'read', [[1]])))->toBe(MotivoDeRechazo::OperacionNoPermitida)
        ->and(fn () => $cliente->odooAutenticar(rrsbRescate(), new CredencialDeOrigen('woo_rest', 'ck', 'cs', null)))->toThrow(InvalidArgumentException::class)
        ->and($t->solicitudes)->toBe([]);
});

it('Odoo: authenticate lleva base, usuario y clave, y no cuenta presupuesto', function () {
    [$cliente, $t, $p] = rrsbCliente();
    $cliente->odooAutenticar(rrsbRescate(), rrsbOdoo());

    expect(json_decode((string) $t->solicitudes[0]->cuerpoJson(), true)['params'])->toBe(['service' => 'common', 'method' => 'authenticate', 'args' => ['ejemplo-prod', 'lector@ejemplo.cl', 'clave-odoo', []]])
        ->and($p->usados('01JF00000000000000000ABCDE', EtapaDeRed::Verificacion))->toBe(0);
});
```

Verificación:
- Rojo: `~/bin/carga-segura rrsb-t2 -- bash $S/verificar.sh rescate-red-segura-b 2 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest tests/Feature/Red/ClienteDeOrigenTest.php'`
- Verde: `~/bin/carga-segura rrsb-t2 -- bash $S/verificar.sh rescate-red-segura-b 2 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest tests/Feature/Red'` → 0 fallidos y 0 omitidos.

## Tarea 3: `PuertaDeRedSegura`, reverificación del rescate, `Desafio` del carril 1, PSL real y provider

Archivos nuevos en `packages/hefesto-rescate/`:
- `src/Red/PuertaDeRedSegura.php`: `final class PuertaDeRedSegura implements PuertaDeRed`, con
  `__construct(ClienteDeOrigen $cliente)`.
  - `validarCredencial(Rescate $r, CredencialDeOrigen $c): ResultadoDeValidacion`:
    - `woo_rest`: GET `https://{dominio}/wp-json/wc/v3/products?per_page=1` con
      `conAutorizacionBasica(dominio, usuario, clave)`, etapa Verificacion.
    - `wp_app_password`: igual que Woo, sobre `/wp-json/wp/v2/users/me?context=edit`.
    - `odoo_api_key`: `odooAutenticar`.
    - Rechazos: `tls_fallido` → `OrigenSinHttps` (la clave no salió: curl no envía cabeceras ni cuerpo sin cerrar el
      TLS). Cualquier otro `PeticionRechazada`, transitorio o no, se propaga.
    - Respuestas HTTP (Woo y WP): 401 → `NoAutoriza`; 403 → `PermisosInsuficientes`. Un 200 exige `content-type`
      `application/json` (sin parámetros) y un cuerpo JSON válido. En Woo, el cuerpo tiene que ser una **lista**; en
      WP, un objeto con `id` entero > 0 y sin la clave `code`. Si eso se cumple → `Valida`. Cualquier otra cosa
      (200 con HTML, JSON malformado, objeto de error, otro estado) da `PeticionRechazada(respuesta_inesperada, host)`.
    - Odoo: un 200 con `application/json` y `result` entero > 0 → `Valida`; `result === false` → `NoAutoriza`;
      cualquier otra cosa → `respuesta_inesperada`.
    - El cuerpo de la respuesta (puede traer el correo del usuario) se descarta: no se devuelve, no se guarda y no se
      registra.
- `src/Red/ReverificadorDeRescate.php`: `final class`, con `__construct(VerificadorDeDominio $verificador)`.
  - `sigueVigente(Rescate $r): bool`. Con `prueba['metodo'] === 'dns_txt'` llama a
    `porTxt(dominio, prueba['desafio_sha256'])`; con `'archivo'`, a
    `porArchivo(dominio, sha, ClienteDeOrigen::agenteDeUsuario(id))` (el paquete arma la lista de hosts con el
    dominio; no se le pasan hosts).
  - Es true solo con `Coincide`. Los transitorios se propagan. Un método desconocido da `InvalidArgumentException`.
  - Lo llaman los carriles 3, 4 y 6 al empezar cada etapa con red (§7.7). Pasar a `bloqueado` es del carril 1.
- `src/Verificacion/DominioRegistrablePsl.php`: `final class DominioRegistrablePsl implements DominioRegistrable`, que
  delega en `ListaDeSufijos::porDefecto()->registrable($host)`.
- `config/rescate-red.php`, con tres claves:
  - `redes_propias` = `array_values(array_filter(array_map('trim', explode(',', (string) env('RESCATE_RED_REDES_PROPIAS', '')))))`:
    las IP públicas del VPS (/32 y /128), las subredes WireGuard y las internas de Contabo, en CIDR separados por coma
    (es el `$redesPropias` de `ClienteHttpSeguro::crear`; el README del paquete lo ejemplifica como
    `config('red_segura.redes_propias')` en el portal, y aquí vive en la config propia del motor). Sin valor por
    omisión: vacío **falla cerrado**;
  - `cache_store` = `env('RESCATE_RED_CACHE_STORE')`;
  - `redis_conexion` = `env('RESCATE_RED_REDIS_CONEXION', 'default')`.
- `src/Red/RedServiceProvider.php`:
  - Hace `mergeConfigFrom` y registra con `bind`/`singleton`, **no** con `bindIf`, para ganarle al enlace que falla
    cerrado del carril 1.
  - Registra:
    - `ResolvedorDns` → `ResolvedorDnsSistema(plazoMs: LimitesDeRed::porDefecto()->plazoDnsMs)` (lo usa
      `VerificadorDeDominio::porTxt`);
    - `Ritmo` → `RitmoPorHost(cache()->store(config('rescate-red.cache_store')))`;
    - `ClienteHttpSeguro`, como singleton, **solo** con
      `ClienteHttpSeguro::crear(config('rescate-red.redes_propias'), LimitesDeRed::porDefecto(), $app->make(Ritmo::class))`.
      Nada de `new ClienteHttpSeguro(...)` en `src/`. Con `redes_propias` vacío, resolver el cliente (y todo lo que
      depende de él: `PuertaDeRed`, `ClienteDeOrigen`, `VerificadorDeDominio`, `ReverificadorDeRescate`) lanza la
      `InvalidArgumentException` del paquete; el provider no la atrapa ni pone un valor por omisión. No se enlazan
      `Transporte` ni `RedesProhibidas` en el contenedor: `crear` arma los dos con el mismo validador de redes, y un
      `TransporteCurl` suelto sin las redes propias sería una segunda salida sin la protección de horquilla;
    - `ContadorAtomico` → `ContadorRedis(app('redis'), config('rescate-red.redis_conexion'))`;
    - `PresupuestoDeRescate`, `ClienteDeOrigen`, `VerificadorDeDominio` y `ReverificadorDeRescate`;
    - `PuertaDeRed` → `PuertaDeRedSegura`;
    - `DominioRegistrable` → `DominioRegistrablePsl`.
  - Se agrega a `extra.laravel.providers` de `composer.json`, **después** de `RescateServiceProvider`. Si el
    `EsqueletoTest` del carril 1 fija esa lista, se agrega ahí.

Cambio en el carril 1 (pedido del coordinador: manda el formato del portal):
- `src/Verificacion/Desafio.php`: `coincide` queda como
  `try { return \Hefesto\RedSegura\Verificacion\Desafio::comprobar($valorLeido, $desafioSha256) === ResultadoDeVerificacion::Coincide; } catch (\InvalidArgumentException) { return false; }`.
- En el test del carril 1 que llama a `Desafio::coincide` (A, `plan.md:1036-1043`) se borra ese `it(...)` completo.
  Lo reemplaza `tests/Feature/Red/DesafioDelCarril1Test.php` (abajo), que fija el formato nuevo. Esto lo tiene que
  saber el carril 1: el coordinador se lo avisa.

Test `packages/hefesto-rescate/tests/Feature/Red/PuertaDeRedSeguraTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionRechazada;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\RedSegura\Tests\Soporte\ResolvedorFalso;
use Hefesto\RedSegura\Tests\Soporte\TransporteFalso;
use Hefesto\RedSegura\Transporte\RespuestaCruda;
use Hefesto\Rescate\Custodia\CredencialDeOrigen;
use Hefesto\Rescate\Custodia\ResultadoDeValidacion;
use Hefesto\Rescate\Modelos\Rescate;
use Hefesto\Rescate\Red\ClienteDeOrigen;
use Hefesto\Rescate\Red\PresupuestoDeRescate;
use Hefesto\Rescate\Red\PuertaDeRedSegura;
use Hefesto\Rescate\Tests\Soporte\ContadorEnMemoria;

const RRSB_WOO = 'https://ejemplo.cl/wp-json/wc/v3/products?per_page=1';
const RRSB_WP = 'https://ejemplo.cl/wp-json/wp/v2/users/me?context=edit';
const RRSB_ODOO = 'https://ejemplo.cl/jsonrpc';

function rrsbPuerta(TransporteFalso $t): PuertaDeRedSegura
{
    $r = new ResolvedorFalso(['ejemplo.cl' => [['93.184.216.34']]]);

    return new PuertaDeRedSegura(new ClienteDeOrigen(new ClienteHttpSeguro($r, $t), new PresupuestoDeRescate(new ContadorEnMemoria)));
}

function rrsbR(): Rescate
{
    return rescate('esperando_credencial', ['id' => '01JF00000000000000000ABCDE', 'dominio' => 'ejemplo.cl', 'subdominios' => []]);
}

function rrsbJson(string $cuerpo, int $estado = 200, string $tipo = 'application/json; charset=UTF-8'): RespuestaCruda
{
    return new RespuestaCruda($estado, ['content-type' => [$tipo]], $cuerpo, '93.184.216.34');
}

it('Woo: valida solo con una lista JSON y manda la clave por https al dominio', function () {
    $t = (new TransporteFalso)->responder(RRSB_WOO, rrsbJson('[{"id":1}]'));

    expect(rrsbPuerta($t)->validarCredencial(rrsbR(), new CredencialDeOrigen('woo_rest', 'ck_1', 'cs_2', null)))->toBe(ResultadoDeValidacion::Valida)
        ->and($t->solicitudes)->toHaveCount(1)
        ->and($t->cabecerasDe(0))->toContain('Authorization: Basic '.base64_encode('ck_1:cs_2'));
});

it('Woo y WP: 401 y 403 se distinguen', function (string $tipo, string $url, int $estado, ResultadoDeValidacion $esperado) {
    $t = (new TransporteFalso)->responder($url, rrsbJson('{"code":"x"}', $estado));

    expect(rrsbPuerta($t)->validarCredencial(rrsbR(), new CredencialDeOrigen($tipo, 'u', 'k', null)))->toBe($esperado);
})->with([
    ['woo_rest', RRSB_WOO, 401, ResultadoDeValidacion::NoAutoriza],
    ['woo_rest', RRSB_WOO, 403, ResultadoDeValidacion::PermisosInsuficientes],
    ['wp_app_password', RRSB_WP, 401, ResultadoDeValidacion::NoAutoriza],
    ['wp_app_password', RRSB_WP, 403, ResultadoDeValidacion::PermisosInsuficientes],
]);

it('un 200 que no tiene la forma de éxito es respuesta_inesperada', function (string $tipo, string $url, RespuestaCruda $respuesta) {
    $t = (new TransporteFalso)->responder($url, $respuesta);

    expect(Rechazo::de(fn () => rrsbPuerta($t)->validarCredencial(rrsbR(), new CredencialDeOrigen($tipo, 'u', 'k', null))))->toBe(MotivoDeRechazo::RespuestaInesperada);
})->with([
    'Woo con HTML' => ['woo_rest', RRSB_WOO, rrsbJson('<html>login</html>', 200, 'text/html')],
    'Woo con JSON malformado' => ['woo_rest', RRSB_WOO, rrsbJson('[{"id":')],
    'Woo con objeto de error' => ['woo_rest', RRSB_WOO, rrsbJson('{"code":"woocommerce_rest_cannot_view","message":"x"}')],
    'Woo con lista pero tipo text/plain' => ['woo_rest', RRSB_WOO, rrsbJson('[]', 200, 'text/plain')],
    'WP con HTML' => ['wp_app_password', RRSB_WP, rrsbJson('<html></html>', 200, 'text/html')],
    'WP con objeto de error' => ['wp_app_password', RRSB_WP, rrsbJson('{"code":"rest_not_logged_in","message":"x","data":{"status":401}}')],
    'WP sin id' => ['wp_app_password', RRSB_WP, rrsbJson('{"name":"x"}')],
    'WP con id texto' => ['wp_app_password', RRSB_WP, rrsbJson('{"id":"1"}')],
    'WP con lista' => ['wp_app_password', RRSB_WP, rrsbJson('[]')],
    '500' => ['woo_rest', RRSB_WOO, rrsbJson('[]', 500)],
]);

it('WP: un objeto con id entero es válido', function () {
    $t = (new TransporteFalso)->responder(RRSB_WP, rrsbJson('{"id":3,"name":"lector","email":"persona@ejemplo.cl"}'));

    expect(rrsbPuerta($t)->validarCredencial(rrsbR(), new CredencialDeOrigen('wp_app_password', 'lector', 'abcd efgh', null)))->toBe(ResultadoDeValidacion::Valida);
});

it('solo un fallo TLS definido es origen_sin_https', function () {
    $t = (new TransporteFalso)->responder(RRSB_WP, fn () => throw new PeticionRechazada(MotivoDeRechazo::TlsFallido, 'ejemplo.cl'));

    expect(rrsbPuerta($t)->validarCredencial(rrsbR(), new CredencialDeOrigen('wp_app_password', 'u', 'k', null)))->toBe(ResultadoDeValidacion::OrigenSinHttps)
        ->and($t->solicitudes)->toHaveCount(1);
});

it('tiempo agotado, conexión rechazada, DNS caído y lentitud se propagan, no son origen_sin_https', function (MotivoDeRechazo $motivo) {
    $t = (new TransporteFalso)->responder(RRSB_WP, fn () => throw new PeticionRechazada($motivo, 'ejemplo.cl'));

    expect(Rechazo::de(fn () => rrsbPuerta($t)->validarCredencial(rrsbR(), new CredencialDeOrigen('wp_app_password', 'u', 'k', null))))->toBe($motivo);
})->with([[MotivoDeRechazo::TiempoAgotado], [MotivoDeRechazo::ConexionRechazada], [MotivoDeRechazo::ErrorDeTransporte], [MotivoDeRechazo::TransferenciaLenta], [MotivoDeRechazo::CertificadoInvalido]]);

it('un DNS caído se propaga como dns_fallo', function () {
    $r = new ResolvedorFalso(['ejemplo.cl' => [ResolvedorFalso::FALLO]]);
    $puerta = new PuertaDeRedSegura(new ClienteDeOrigen(new ClienteHttpSeguro($r, new TransporteFalso), new PresupuestoDeRescate(new ContadorEnMemoria)));

    expect(Rechazo::de(fn () => $puerta->validarCredencial(rrsbR(), new CredencialDeOrigen('woo_rest', 'u', 'k', null))))->toBe(MotivoDeRechazo::DnsFallo);
});

it('Odoo: valida con common.authenticate y distingue result false', function (string $cuerpo, ?ResultadoDeValidacion $esperado) {
    $t = (new TransporteFalso)->responder(RRSB_ODOO, rrsbJson($cuerpo));
    $c = new CredencialDeOrigen('odoo_api_key', 'lector@ejemplo.cl', 'clave-odoo', 'ejemplo-prod');

    if ($esperado === null) {
        expect(Rechazo::de(fn () => rrsbPuerta($t)->validarCredencial(rrsbR(), $c)))->toBe(MotivoDeRechazo::RespuestaInesperada);
    } else {
        expect(rrsbPuerta($t)->validarCredencial(rrsbR(), $c))->toBe($esperado);
    }
})->with([
    'uid' => ['{"jsonrpc":"2.0","id":1,"result":7}', ResultadoDeValidacion::Valida],
    'false' => ['{"jsonrpc":"2.0","id":1,"result":false}', ResultadoDeValidacion::NoAutoriza],
    'error' => ['{"jsonrpc":"2.0","id":1,"error":{"message":"x"}}', null],
    'malformado' => ['{"result":', null],
    'uid texto' => ['{"result":"7"}', null],
]);
```

Test `packages/hefesto-rescate/tests/Feature/Red/ReverificadorDeRescateTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\RedSegura\Tests\Soporte\ResolvedorFalso;
use Hefesto\RedSegura\Tests\Soporte\TransporteFalso;
use Hefesto\RedSegura\Transporte\RespuestaCruda;
use Hefesto\RedSegura\Verificacion\VerificadorDeDominio;
use Hefesto\Rescate\Red\ReverificadorDeRescate;

const RRSB_VALOR = 'AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8';
const RRSB_SHA = 'ea866a757e4c38babfa8127cbe9a409d3e1f93a00ff1488ff735fcf917afffd0';

function rrsbReverificador(TransporteFalso $t, array $txt = []): ReverificadorDeRescate
{
    $r = new ResolvedorFalso(['ejemplo.cl' => [['93.184.216.34']]], $txt);

    return new ReverificadorDeRescate(new VerificadorDeDominio(new ClienteHttpSeguro($r, $t), $r));
}

it('reverifica por TXT con el desafío de la prueba guardada', function () {
    $r = rescate('extrayendo', ['dominio' => 'ejemplo.cl', 'prueba' => ['metodo' => 'dns_txt', 'desafio_sha256' => RRSB_SHA, 'dominio' => 'ejemplo.cl']]);

    expect(rrsbReverificador(new TransporteFalso, ['_hefesto-verificacion.ejemplo.cl' => ['hefesto-verificacion='.RRSB_VALOR]])->sigueVigente($r))->toBeTrue()
        ->and(rrsbReverificador(new TransporteFalso, ['_hefesto-verificacion.ejemplo.cl' => []])->sigueVigente($r))->toBeFalse()
        ->and(Rechazo::de(fn () => rrsbReverificador(new TransporteFalso, ['_hefesto-verificacion.ejemplo.cl' => ResolvedorFalso::FALLO])->sigueVigente($r)))->toBe(MotivoDeRechazo::DnsFallo);
});

it('reverifica por archivo con tope de 1024 bytes e identifica al rescate', function () {
    $r = rescate('extrayendo', ['id' => '01JF00000000000000000ABCDE', 'dominio' => 'ejemplo.cl', 'prueba' => ['metodo' => 'archivo', 'desafio_sha256' => RRSB_SHA, 'dominio' => 'ejemplo.cl']]);
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/.well-known/hefesto-verificacion.txt', new RespuestaCruda(200, ['content-type' => ['text/plain']], RRSB_VALOR."\n", '93.184.216.34'));

    expect(rrsbReverificador($t)->sigueVigente($r))->toBeTrue()
        ->and($t->solicitudes[0]->topeCuerpoBytes)->toBe(1024)
        ->and($t->cabecerasDe(0))->toContain('User-Agent: HefestoRescate/1 (+https://hefesto-studio.cl/rescate; rescate=000abcde)');
});

it('un método desconocido es un error del llamador', function () {
    $r = rescate('extrayendo', ['dominio' => 'ejemplo.cl', 'prueba' => ['metodo' => 'meta', 'desafio_sha256' => RRSB_SHA]]);

    expect(fn () => rrsbReverificador(new TransporteFalso)->sigueVigente($r))->toThrow(InvalidArgumentException::class);
});
```

Test `packages/hefesto-rescate/tests/Feature/Red/DesafioDelCarril1Test.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Verificacion\Desafio;

it('Desafio::coincide del carril 1 sigue el formato del portal', function () {
    $valor = 'AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8';
    $sha = hash('sha256', $valor);

    expect(Desafio::coincide($valor, $sha))->toBeTrue()
        ->and(Desafio::coincide("\xEF\xBB\xBF{$valor}\r\n", $sha))->toBeTrue()
        ->and(Desafio::coincide('"'.$valor.'"', $sha))->toBeFalse()
        ->and(Desafio::coincide($valor."\0", $sha))->toBeFalse()
        ->and(Desafio::coincide($valor."\u{00A0}", $sha))->toBeFalse()
        ->and(Desafio::coincide(substr($valor, 0, 42), hash('sha256', substr($valor, 0, 42))))->toBeFalse()
        ->and(Desafio::coincide($valor, strtoupper($sha)))->toBeFalse()
        ->and(Desafio::coincide($valor, ''))->toBeFalse();
});
```

Test `packages/hefesto-rescate/tests/Feature/Red/RedServiceProviderTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\Politica\RedesProhibidas;
use Hefesto\RedSegura\Ritmo\Ritmo;
use Hefesto\RedSegura\Ritmo\RitmoPorHost;
use Hefesto\RedSegura\Transporte\Transporte;
use Hefesto\RedSegura\Verificacion\VerificadorDeDominio;
use Hefesto\Rescate\Red\ClienteDeOrigen;
use Hefesto\Rescate\Red\ContadorAtomico;
use Hefesto\Rescate\Red\ContadorRedis;
use Hefesto\Rescate\Red\PuertaDeRed;
use Hefesto\Rescate\Red\PuertaDeRedSegura;
use Hefesto\Rescate\Red\RedServiceProvider;
use Hefesto\Rescate\Red\ReverificadorDeRescate;
use Hefesto\Rescate\Verificacion\DominioRegistrable;
use Hefesto\Rescate\Verificacion\DominioRegistrablePsl;

beforeEach(function () {
    $this->app->register(RedServiceProvider::class);
});

it('sin RESCATE_RED_REDES_PROPIAS la config queda vacía, sin valor inventado', function () {
    expect(config('rescate-red.redes_propias'))->toBe([])
        ->and(config('rescate-red.redis_conexion'))->toBe('default');
});

it('sin redes propias el cliente y todo lo que sale a la red fallan cerrado', function (string $clase) {
    config(['rescate-red.redes_propias' => []]);

    expect(fn () => $this->app->make($clase))->toThrow(InvalidArgumentException::class, 'IP públicas del VPS');
})->with([
    [ClienteHttpSeguro::class],
    [PuertaDeRed::class],
    [ClienteDeOrigen::class],
    [VerificadorDeDominio::class],
    [ReverificadorDeRescate::class],
]);

it('con redes propias reemplaza los enlaces que fallan cerrado del carril 1 por las implementaciones reales', function () {
    config(['rescate-red.redes_propias' => ['5.189.140.10/32', '2a02:c207:2001:1::10/128', '10.66.0.0/24']]);

    expect($this->app->make(PuertaDeRed::class))->toBeInstanceOf(PuertaDeRedSegura::class)
        ->and($this->app->make(DominioRegistrable::class))->toBeInstanceOf(DominioRegistrablePsl::class)
        ->and($this->app->make(Ritmo::class))->toBeInstanceOf(RitmoPorHost::class)
        ->and($this->app->make(ClienteHttpSeguro::class))->toBe($this->app->make(ClienteHttpSeguro::class))
        ->and($this->app->make(ReverificadorDeRescate::class))->toBeInstanceOf(ReverificadorDeRescate::class)
        ->and($this->app->bound(Transporte::class))->toBeFalse()
        ->and($this->app->bound(RedesProhibidas::class))->toBeFalse();
    expect($this->app->getBindings())->toHaveKey(ContadorAtomico::class);
});

it('un CIDR mal escrito en redes propias falla al resolver el cliente', function () {
    config(['rescate-red.redes_propias' => ['no-es-cidr']]);

    expect(fn () => $this->app->make(ClienteHttpSeguro::class))->toThrow(InvalidArgumentException::class);
});

it('el provider construye el cliente solo con ClienteHttpSeguro::crear y las redes de la config', function () {
    $codigo = (string) file_get_contents(dirname(__DIR__, 3).'/src/Red/RedServiceProvider.php');

    expect($codigo)->toContain('ClienteHttpSeguro::crear(')
        ->toContain("config('rescate-red.redes_propias')")
        ->not->toContain('new ClienteHttpSeguro(')
        ->not->toContain('new TransporteCurl(')
        ->not->toContain('new RedesProhibidas(');
});

it('la PSL real decide qué dominio es registrable, con la sección privada', function () {
    $psl = $this->app->make(DominioRegistrable::class);

    expect($psl->registrable('www.ejemplo.cl'))->toBe('ejemplo.cl')
        ->and($psl->registrable('github.io'))->toBeNull()
        ->and($psl->registrable('cliente.github.io'))->toBe('cliente.github.io');
});

it('composer.json registra el provider después del del carril 1 y depende del paquete', function () {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 3).'/composer.json'), true, 512, JSON_THROW_ON_ERROR);
    $providers = $composer['extra']['laravel']['providers'];

    expect($providers)->toContain(RedServiceProvider::class)
        ->and(array_search(RedServiceProvider::class, $providers, true))->toBeGreaterThan(array_search('Hefesto\\Rescate\\RescateServiceProvider', $providers, true))
        ->and($composer['require'])->toHaveKey('hefesto/red-segura')
        ->and(class_exists(ContadorRedis::class))->toBeTrue();
});
```

Verificación:
- Rojo: `~/bin/carga-segura rrsb-t3 -- bash $S/verificar.sh rescate-red-segura-b 3 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest tests/Feature/Red/PuertaDeRedSeguraTest.php tests/Feature/Red/ReverificadorDeRescateTest.php tests/Feature/Red/DesafioDelCarril1Test.php tests/Feature/Red/RedServiceProviderTest.php'`
- Verde: `~/bin/carga-segura rrsb-t3 -- bash $S/verificar.sh rescate-red-segura-b 3 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest'` → la suite entera del motor, incluida la del carril 1, con 0 fallidos y 0 omitidos.

## Tarea 4: `ArchivoDeLlave` (sin symlinks, 0600 fijo), candado de salida, CI y verificación final

Archivos:
- `packages/hefesto-rescate/src/Custodia/ArchivoDeLlave.php`: `final class`. Es el único lugar de `src/` donde se
  permiten funciones de archivo.
  - `__construct(string $raiz)`. La raíz tiene que cumplir todo esto; si no, `InvalidArgumentException`:
    - ser absoluta;
    - `realpath($raiz) === rtrim($raiz, '/')`, así que ningún componente es symlink;
    - ser un directorio;
    - `fileperms & 0o077 === 0`, solo del dueño.
  - `escribir(string $rescateId, string $contenido): void`.
    1. Valida el id (`^[0-7][0-9A-HJKMNP-TV-Z]{25}$`; si no, `InvalidArgumentException`) y arma
       `ruta = raiz/<id>.key`.
    2. Crea un temporal `raiz/.<id>.<hex aleatorio>.tmp` con `fopen(…, 'x')`, bajo `umask(0077)` restaurado en un
       `finally`, y le hace `chmod 0600` **antes** de escribir.
    3. Escribe todo, hace `fflush` y `fclose`, y luego `rename(temporal, ruta)`. `rename` reemplaza la entrada, nunca el
       destino de un symlink.
    4. Comprueba que `ruta` sea un archivo regular, no un link, y con permisos 0600. Si no, `RuntimeException`.
  - `leer(string $rescateId): string`. Hay que validar el id, que `is_link(ruta)` sea falso, que
    `realpath(ruta) === ruta` y que el modo sea 0600. Además, `fstat` del recurso abierto tiene que dar el mismo `ino`
    que `lstat(ruta)`. Si algo falla, `RuntimeException('llave_no_confiable')`.
  - `borrar(string $rescateId): bool`. Con un symlink, lanza `RuntimeException('llave_no_confiable')` y no toca el
    destino. Si no, sobrescribe con bytes aleatorios del mismo largo, hace `unlink` y devuelve
    `! file_exists(ruta)`.
  - `static leerLlavePrivada(string $ruta): string`. Exige una ruta absoluta, que no sea symlink, que sea un archivo
    regular, `realpath === ruta` y como máximo 4096 bytes. Los permisos **no** se exigen aquí: el archivo lo renderiza
    sops en la isla, y los tests del carril 1 lo escriben con el umask por omisión.
  - No hay parámetro de modo en ningún método.
- `packages/hefesto-rescate/src/Custodia/Custodia.php` (carril 1): cambio mecánico. Las lecturas, escrituras y borrados
  de `<directorio_llaves>/<id>.key` pasan a `new ArchivoDeLlave(config('rescate.custodia.directorio_llaves'))`, y la
  lectura de `llave_privada_ruta` a `ArchivoDeLlave::leerLlavePrivada`. Los tests de custodia del carril 1 tienen que
  seguir en verde **sin cambios**.
- `.github/workflows/ci.yml`, en el job `tests`: el paso de Pest de `packages/hefesto-rescate` que agregó el carril 1
  recibe `env: RESCATE_TEST_REDIS: 127.0.0.1:6379`, que es el servicio `redis:7-alpine` que el job ya tiene
  (`ci.yml:60-66`). Sin `apt-get` ni pasos nuevos.

Test `packages/hefesto-rescate/tests/Feature/Red/ArchivoDeLlaveTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Rescate\Custodia\ArchivoDeLlave;

const RRSB_LLAVE = '01JF00000000000000000ABCDE';

beforeEach(function () {
    $this->base = dirname(__DIR__, 3).'/build/archivo-de-llave-'.bin2hex(random_bytes(4));
    mkdir($this->base.'/raiz', 0700, true);
    mkdir($this->base.'/afuera', 0700, true);
    $this->raiz = $this->base.'/raiz';
    file_put_contents($this->base.'/afuera/victima', 'no-tocar');
});

afterEach(function () {
    // Borra sin seguir enlaces: un symlink se elimina como enlace, nunca su destino.
    $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($this->base, FilesystemIterator::SKIP_DOTS), RecursiveIteratorIterator::CHILD_FIRST);
    foreach ($it as $f) {
        $f->isDir() && ! $f->isLink() ? rmdir($f->getPathname()) : unlink($f->getPathname());
    }
    rmdir($this->base);
});

it('escribe con modo 0600 aunque el umask sea permisivo y lee lo escrito', function () {
    $antes = umask(0000);

    try {
        (new ArchivoDeLlave($this->raiz))->escribir(RRSB_LLAVE, str_repeat("\x01", 32));
    } finally {
        umask($antes);
    }

    expect(fileperms($this->raiz.'/'.RRSB_LLAVE.'.key') & 0777)->toBe(0600)
        ->and((new ArchivoDeLlave($this->raiz))->leer(RRSB_LLAVE))->toBe(str_repeat("\x01", 32))
        ->and(glob($this->raiz.'/.*.tmp') ?: [])->toBe([]);
});

it('no tiene parámetro de modo', function () {
    $m = new ReflectionMethod(ArchivoDeLlave::class, 'escribir');

    expect(array_map(fn (ReflectionParameter $p): string => $p->getName(), $m->getParameters()))->toBe(['rescateId', 'contenido']);
});

it('el nombre sale solo de un ULID válido', function (string $id) {
    expect(fn () => (new ArchivoDeLlave($this->raiz))->escribir($id, 'x'))->toThrow(InvalidArgumentException::class)
        ->and(fn () => (new ArchivoDeLlave($this->raiz))->leer($id))->toThrow(InvalidArgumentException::class);
})->with(['../afuera/victima', '01jf00000000000000000abcde', RRSB_LLAVE.'/../x', '', 'ULID01JF000000000000000000']);

it('no lee a través de un symlink plantado en la raíz', function () {
    symlink($this->base.'/afuera/victima', $this->raiz.'/'.RRSB_LLAVE.'.key');

    expect(fn () => (new ArchivoDeLlave($this->raiz))->leer(RRSB_LLAVE))->toThrow(RuntimeException::class, 'llave_no_confiable')
        ->and(fn () => (new ArchivoDeLlave($this->raiz))->borrar(RRSB_LLAVE))->toThrow(RuntimeException::class, 'llave_no_confiable')
        ->and(file_get_contents($this->base.'/afuera/victima'))->toBe('no-tocar');
});

it('escribir sobre un symlink plantado reemplaza el enlace y no toca el destino', function () {
    symlink($this->base.'/afuera/victima', $this->raiz.'/'.RRSB_LLAVE.'.key');
    (new ArchivoDeLlave($this->raiz))->escribir(RRSB_LLAVE, 'nueva');

    expect(is_link($this->raiz.'/'.RRSB_LLAVE.'.key'))->toBeFalse()
        ->and(file_get_contents($this->base.'/afuera/victima'))->toBe('no-tocar')
        ->and((new ArchivoDeLlave($this->raiz))->leer(RRSB_LLAVE))->toBe('nueva');
});

it('rechaza una raíz que es symlink, relativa o abierta a otros', function () {
    symlink($this->base.'/afuera', $this->base.'/enlace');
    mkdir($this->base.'/abierta', 0755);
    chmod($this->base.'/abierta', 0755);

    expect(fn () => new ArchivoDeLlave($this->base.'/enlace'))->toThrow(InvalidArgumentException::class)
        ->and(fn () => new ArchivoDeLlave('build/raiz'))->toThrow(InvalidArgumentException::class)
        ->and(fn () => new ArchivoDeLlave($this->base.'/abierta'))->toThrow(InvalidArgumentException::class);
});

it('rechaza leer una llave con otro modo', function () {
    (new ArchivoDeLlave($this->raiz))->escribir(RRSB_LLAVE, 'x');
    chmod($this->raiz.'/'.RRSB_LLAVE.'.key', 0644);

    expect(fn () => (new ArchivoDeLlave($this->raiz))->leer(RRSB_LLAVE))->toThrow(RuntimeException::class, 'llave_no_confiable');
});

it('borrar sobrescribe y elimina', function () {
    $a = new ArchivoDeLlave($this->raiz);
    $a->escribir(RRSB_LLAVE, str_repeat('k', 32));

    expect($a->borrar(RRSB_LLAVE))->toBeTrue()->and(file_exists($this->raiz.'/'.RRSB_LLAVE.'.key'))->toBeFalse();
});

it('la llave privada no se lee a través de un symlink ni si es demasiado grande', function () {
    symlink($this->base.'/afuera/victima', $this->base.'/privada-enlace');
    file_put_contents($this->base.'/privada-grande', str_repeat('a', 5000));
    file_put_contents($this->base.'/privada', 'abc');

    expect(fn () => ArchivoDeLlave::leerLlavePrivada($this->base.'/privada-enlace'))->toThrow(RuntimeException::class)
        ->and(fn () => ArchivoDeLlave::leerLlavePrivada($this->base.'/privada-grande'))->toThrow(RuntimeException::class)
        ->and(fn () => ArchivoDeLlave::leerLlavePrivada('privada'))->toThrow(RuntimeException::class)
        ->and(ArchivoDeLlave::leerLlavePrivada($this->base.'/privada'))->toBe('abc');
});
```

Test `packages/hefesto-rescate/tests/Feature/Red/SalidaUnicaRescateTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Arquitectura\EscanerDeSalidas;

arch('hefesto-rescate no usa clientes HTTP propios ni de terceros')
    ->expect('Hefesto\Rescate')
    ->not->toUse([
        'Illuminate\Support\Facades\Http',
        'Illuminate\Http\Client',
        'GuzzleHttp',
        'Symfony\Component\HttpClient',
        'Psr\Http\Client',
        'Hefesto\RedSegura\Transporte\TransporteCurl',
        'SplFileObject',
        'DOMDocument',
        'XMLReader',
    ])
    ->ignoring('Hefesto\Rescate\Red\RedServiceProvider');

arch('la red sale solo por ClienteDeOrigen')
    ->expect('Hefesto\RedSegura\ClienteHttpSeguro')
    ->toOnlyBeUsedIn(['Hefesto\Rescate\Red\ClienteDeOrigen', 'Hefesto\Rescate\Red\RedServiceProvider']);

it('ningún archivo de hefesto-rescate abre una conexión ni un archivo por su cuenta', function () {
    expect(EscanerDeSalidas::violaciones(dirname(__DIR__, 3).'/src', ['curl' => [], 'archivos' => ['Custodia/ArchivoDeLlave.php']]))->toBe([]);
});
```

Si `toOnlyBeUsedIn` de pest-plugin-arch v4.0.2 no existe con ese nombre, búscalo en
`vendor/pestphp/pest-plugin-arch/src`, no de memoria, y usa el equivalente con el mismo conjunto de clases. Si el
análisis cuenta como uso las clases del propio paquete `hefesto/red-segura` (`VerificadorDeDominio` usa el cliente),
agrega `->ignoring('Hefesto\RedSegura')`: el candado es sobre `hefesto-rescate`, y el del paquete ya existe. Si el
escáner marca en `src/` del carril 1 la lectura de un recurso **fijo** del paquete (una ruta construida solo con
`dirname(__DIR__)` y un literal, como el JSON de la máquina), se agrega ese archivo a `archivos`, con el porqué en el
commit. Una ruta que venga de la configuración o de una entrada pasa por `ArchivoDeLlave`.

Test `packages/hefesto-rescate/tests/Feature/Red/CiRedSeguraTest.php`:

```php
<?php

declare(strict_types=1);

it('ci.yml instala, prueba y analiza hefesto/red-segura, y el Pest del motor usa el servicio Redis del job', function () {
    $ci = (string) file_get_contents(dirname(__DIR__, 5).'/.github/workflows/ci.yml');
    $pasos = preg_split('/\n\s{6}- name: /', $ci) ?: [];
    $red = array_values(array_filter($pasos, static fn (string $p): bool => str_contains($p, 'working-directory: packages/hefesto-red-segura')));

    expect($red)->toHaveCount(3)
        ->and(implode("\n", $red))->toContain('composer install')->toContain('vendor/bin/pest')->toContain('phpstan analyse');
    foreach ($red as $p) {
        expect($p)->toContain("hashFiles('packages/hefesto-red-segura/composer.json') != ''");
    }

    $pestMotor = array_values(array_filter($pasos, static fn (string $p): bool => str_contains($p, 'working-directory: packages/hefesto-rescate') && str_contains($p, 'vendor/bin/pest')));
    expect($pestMotor)->toHaveCount(1)
        ->and($pestMotor[0])->toContain('RESCATE_TEST_REDIS: 127.0.0.1:6379')
        ->and($pestMotor[0])->not->toContain('apt-get');

    // El servicio Redis está en el mismo job `tests` que corre el Pest del motor.
    $jobTests = (string) strstr((string) strstr($ci, "\n  tests:"), "\n  seguridad:", true);
    expect($jobTests)->toContain('image: redis:7-alpine')->toContain('6379:6379')->toContain('working-directory: packages/hefesto-rescate');
});
```

Verificación de la tarea:
- Rojo: `~/bin/carga-segura rrsb-t4 -- bash $S/verificar.sh rescate-red-segura-b 4 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest tests/Feature/Red/ArchivoDeLlaveTest.php tests/Feature/Red/SalidaUnicaRescateTest.php tests/Feature/Red/CiRedSeguraTest.php'`
- Verde: `~/bin/carga-segura rrsb-t4 -- bash $S/verificar.sh rescate-red-segura-b 4 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest'` → la suite entera del motor, incluida la del carril 1 (custodia sin cambios), con 0 fallidos y 0 omitidos.

Verificación final, en este orden, cada una con `~/bin/carga-segura rrsb-f<N> -- bash $S/verificar.sh rescate-red-segura-b final '<cmd>'`
(`carga-segura` va por fuera; el `<cmd>` de dentro va tal cual, sin `carga-segura`):
1. `cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest` → 0 fallidos y 0 omitidos.
2. `cd packages/hefesto-rescate && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress` → `[OK] No errors`.
3. `cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest` → 0 fallidos (el paquete sigue en verde).
4. `cd packages/hefesto-rescate && vendor/bin/pint --test src config tests/Feature/Red tests/Soporte` → sin archivos a corregir.
5. `for d in src tests config; do gitleaks dir --no-banner --redact packages/hefesto-rescate/$d || exit 1; done` → `no leaks found` en las tres
   (`gitleaks dir` toma **una** ruta: con varias escanea fuera de ellas y marca el `vendor/` del paquete).
6. `red-team-fuzzer .` → salida 0.
7. `universal-pattern-detector --with-semgrep .` → salida 0.

## Reglas para el constructor

- TDD por tarea. Primero los archivos de test y de soporte **tal cual están en este plan**: son el contrato y no se
  cambian. Después `verificar.sh … N --rojo`, el código, `verificar.sh … N` y el commit
  `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en español y sin atribución a
  IA.
- **Lo pesado va por `~/bin/carga-segura`, pero por fuera:**
  `~/bin/carga-segura rrsb-<algo> -- bash $S/verificar.sh rescate-red-segura-b <N|final> [--rojo] '<cmd>'`. Los comandos
  dentro de `verificar.sh` van **sin** `carga-segura`: **prohibido** anidar `~/bin/carga-segura` dentro del `<cmd>` de
  `verificar.sh` o dentro de otro `carga-segura`. Un trabajo pesado a la vez.
- **Prohibido** subir, exportar o pasar `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO` (ni en el entorno, ni en el comando,
  ni editando `~/bin/carga-segura`). Si `carga-segura` hace esperar, se espera; no se relaja el cupo. La revisión busca
  `CARGA_MAX` en `verificacion.txt` y en los logs de construcción.
- Nada en `/tmp`: los temporales van en
  `packages/hefesto-rescate/build/` (ignorado). Sin push, PR ni merge. No leas `.env`.
- `declare(strict_types=1);` en todo PHP nuevo. PHPStan nivel 8 y `pint --test` en verde. Sin `@phpstan-ignore` en
  `src/`.
- **Ningún test sale a Internet.** El único Redis es `RedisEfimero`: en CI, el servicio `redis:7-alpine` del job (base
  15, `RESCATE_TEST_REDIS=127.0.0.1:6379`); en local, su propio `redis-server` (dentro del pest que ya corre bajo `carga-segura`). El único DNS
  es `ResolvedorFalso` y el único transporte, `TransporteFalso`. Sin Redis, la prueba concurrente **falla**: nunca se
  omite, ni en CI ni en local. Sin `apt-get` ni `sudo`.
- Del carril 1 solo se toca lo que este plan nombra: `composer.json`, `tests/Pest.php`, `Desafio.php` y su test, y la
  E/S de archivos de `Custodia.php`. Nada de la firma de `CredencialDeOrigen`, `PuertaDeRed`, `DominioRegistrable` ni
  `ResultadoDeValidacion`. Si algo no calza, para y escribe `bloqueo.md`.
- Del paquete `hefesto-red-segura` no se toca nada. Si falta algo de su API, es un bloqueo de la parte A.
- Ninguna excepción ni log lleva la clave, el cuerpo JSON de Odoo, la cabecera `Authorization` ni el cuerpo de una
  respuesta de validación.
- Si `red-team-fuzzer` o `universal-pattern-detector` marcan como hallazgo alto el soporte de tests (`RedisEfimero`,
  `pcntl_fork`, los symlinks del test de `ArchivoDeLlave`), aplica la misma regla que en la parte A: agrega una
  exclusión acotada a esa ruta de test si la herramienta la admite y deja el porqué en el commit; si no la admite,
  escribe `bloqueo.md`. Un hallazgo en `src/` se corrige siempre.

## Fuera de alcance

- La transición a `bloqueado` con `verificacion_perdida` y los eventos `credencial_validada` y `credencial_rechazada`:
  son del carril 1, que llama a `PuertaDeRed` y a `ReverificadorDeRescate`.
- Una Woo en un subdominio distinto del dominio verificado: caso humano en la v1 (decisión del coordinador).
- Los extractores (WP, Woo, Odoo, CSV), las unidades reanudables, la concurrencia de 4 por rescate y `robots.txt`:
  carriles 3 y 4, sobre `ClienteDeOrigen`.
- La aprobación de hosts de medios en el panel y su bitácora: carril 1.
- nftables, `resolv.conf`, `allow_url_fopen=0` y Redis de la isla: traspaso en
  `.superpowers/minimax/rescate-red-segura/traspaso-infra-contabo.md`.
- Push, PR, merge y despliegue.

PLAN_LISTO
