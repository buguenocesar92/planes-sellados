# Plan rescate-red-segura (parte A de 2): paquete `hefesto/red-segura`

Spec: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` (commit 97e8184). Léela entera antes de
empezar, sobre todo §6, §7.4, §7.7, §9.1, §9.4 y §13. La spec manda en todo lo que este plan no fije. Las decisiones
de la spec no se reabren.
Entidad Hefesto. Zona sensible de seguridad: después de construir pasa por `/security-review`.

**Base (decisión del coordinador):** la rama `feature/rescate-contrato`, **después** de que estén aprobados y
construidos los dos planes del carril 1: `rescate-contrato` (A) y `rescate-contrato-b` (B). La Tarea 1 empieza
comprobándolo. Este paquete no depende de `hefesto-rescate`, pero se construye en la misma rama para que la parte B
de este carril lo integre sin mezclar ramas.

**El carril 2 se parte en dos planes** (la crítica de Copilot lo llevó a más de 6 tareas):
- **Este plan, `rescate-red-segura`:** el paquete `packages/hefesto-red-segura` (`hefesto/red-segura`), que sirve
  tanto al motor como a `hefesto-portal`. Incluye `ClienteHttpSeguro` (GET/HEAD y la vía cerrada `postJsonRpc`),
  el verificador del desafío de dominio con el formato del portal y la PSL (`ListaDeSufijos`).
- **Plan `rescate-red-segura-b`** (en `.superpowers/minimax/rescate-red-segura-b/plan.md`, mismo worktree): la
  integración en `packages/hefesto-rescate`. Incluye `ClienteDeOrigen` con el presupuesto atómico y la lista cerrada de
  Odoo, `PuertaDeRed`, `DominioRegistrable`, la reverificación del rescate, `ArchivoDeLlave` y el candado de
  arquitectura. Se construye después de este.

## Diagnóstico

### Lo que pide la spec
- §9.1 (`spec:475-516`): `ClienteHttpSeguro` es la única puerta de salida del trabajador `red`.
  - Host permitido antes de resolver (`:480`).
  - Solo http/https en los puertos 80/443 (`:484`).
  - Resolución propia, con la IP fijada y una lista de redes prohibidas (`:487-493`).
  - Redirecciones a mano, con un máximo de 5 (`:494-496`).
  - Conexión de 5 s, **total de 20 s** y velocidad mínima, con un tope del cuerpo descomprimido (`:497-502`).
  - Solo GET/HEAD (`:503`).
  - Credenciales solo por https al host de la API (`:505`).
  - User-Agent fijo (`:507`) y nftables como segunda capa (`:510`).
- §7.4.5 (`spec:368-370`) y §7.7 (`spec:449-452`): validación de la clave y reverificación del dominio, que integra la
  parte B. Este plan da las piezas genéricas: `ClienteHttpSeguro`, `Desafio`, `VerificadorDeDominio` y la PSL.
- §10.2 (`spec:604`): Odoo por JSON-RPC, con los métodos `search_read`, `fields_get` y `read` sobre una lista cerrada de
  modelos. Necesita un POST, y la §9.1.6 lo prohíbe. Ver la decisión más abajo.
- §13, fila 2 (`spec:738`), y ajustes (`spec:745-747`). Tests obligatorios: rebinding, IPv6, NAT64, IPv4 mapeada,
  redirección a una IP privada, bomba gzip/brotli, slowloris, IDN, `user:pass@`, puertos y métodos.
- §13, fila 3 (`spec:739`): el carril 3 prueba contra un servidor local «en una IP pública simulada». Lo da
  `TransporteHaciaServidorLocal`, que vive **solo** en `tests/Soporte/` de este paquete y que ningún autoload de
  producción carga.

### Lo que hay en el repo
- No hay cliente HTTP endurecido ni protección SSRF de salida. `grep -rniE 'ssrf|IpUtils|FILTER_FLAG_NO_PRIV|CURLOPT_RESOLVE'`
  solo encuentra controles de **entrada**: `app/Support/Security/TrustedNetwork.php:7,53`,
  `app/Models/HeadlessApiToken.php:11,164` y `app/Http/Middleware/EnsureVpnOrTunnelAccess.php:127`. No se tocan.
- `symfony/http-foundation` v8.1.8 trae `IpUtils::PRIVATE_SUBNETS` (`vendor/symfony/http-foundation/IpUtils.php:21-46`
  del checkout principal). Se usa **solo en un test**, como lista mínima que la nuestra tiene que cubrir. No incluye
  `192.0.0.0/24`, `224.0.0.0/4`, `255.255.255.255` ni `ff00::/8`, y bloquea toda `::ffff:0:0/96` en vez de
  reevaluarla como IPv4 (`spec:492`).
- Patrón de paquete:
  - `packages/hefesto-php/composer.json:1-61`, `packages/hefesto-php/phpstan.neon:1-7` y
    `packages/hefesto-php/phpunit.xml:1-32`;
  - `packages/hefesto-php/tests/Pest.php:13-33` (autoload a mano) y `packages/hefesto-php/tests/EsqueletoTest.php:10-31`;
  - CI en `.github/workflows/ci.yml:191-210`.
- Versiones (checkout principal): laravel/framework v13.30.1, guzzlehttp/guzzle 8.2.0, pestphp/pest v4.7.8,
  pest-plugin-arch v4.0.2 y phpstan 2.3.1. PHP CLI del Xeon: 8.4.28, con libcurl 8.18.0 (brotli, `CURLOPT_CONNECT_TO`
  y `CURLOPT_PROTOCOLS_STR`) y con `ext-intl`, `ext-openssl`, `ext-pcntl` y `ext-redis`. `redis-server` está en
  `/usr/bin`.
- `dns_get_record` (medido en el Xeon el 29-nov): NXDOMAIN y «sin TXT» devuelven `[]`. Un fallo del resolvedor
  devuelve `false` con el aviso «A temporary server error occurred». La función **no** acepta un plazo propio: lo
  fija `resolv.conf` (`options timeout:2 attempts:2`, que va en el traspaso a infra-contabo).

### Dependencia del carril 1 (planes A y B sellados en `/home/cesar/ai-worktrees/hefesto-rescate-contrato/.superpowers/minimax/`)
Este plan no usa nada de `hefesto-rescate`. Lo que el carril 1 espera de este carril lo cubre la parte B:
`PuertaDeRed::validarCredencial(Rescate, CredencialDeOrigen): ResultadoDeValidacion` (B del carril 1, `plan.md:343`),
`DominioRegistrable::registrable(string): ?string` (`plan.md:90`, con la sección privada de la PSL) y la reverificación
real. Aquí van las piezas que la parte B y el portal reutilizan: `ListaDeSufijos`, `Desafio` y `VerificadorDeDominio`.
La firma de `CredencialDeOrigen` es **una sola**, la del plan B del carril 1:
`final readonly CredencialDeOrigen(string $tipo, string $usuario, string $clave, ?string $baseDeDatosOdoo)`. Este plan
no la toca.

### Por qué curl directo y no `Http::` de Laravel (desvío de redacción en `spec:151`, misma intención)
La spec dice «cliente HTTP de Laravel sobre curl con `CURLOPT_RESOLVE`». Lo que importa ahí es curl y la IP fijada.
Guzzle 8 (context7, `request-options.md`, opción `curl`) acepta solo una lista cerrada de `CURLOPT_*`, y esa lista no
incluye `CURLOPT_WRITEFUNCTION`, `CURLOPT_HEADERFUNCTION` ni `CURLOPT_PROTOCOLS_STR`. Sin ellas, los topes del cuerpo
descomprimido y de las cabeceras quedan en manos del *sink* de Guzzle. Con `ext-curl` directo en una sola clase
(`TransporteCurl`), cada opción de seguridad está en un solo archivo y se prueba contra un servidor real.
La IP se fija con `CURLOPT_CONNECT_TO`, el «equivalente» de `CURLOPT_RESOLVE`: curl no resuelve una IP literal, y el
SNI y el certificado siguen siendo del nombre. Así los tests pueden llevar la conexión a `127.0.0.1:<puerto efímero>`
sin abrir en producción un camino de código distinto.

### Formato del desafío (confirmado por el portal: spec del portal 7f9ce0e, §7.2)
- Hay dos métodos: `dns_txt` y `archivo`. El valor tiene 43 caracteres `[A-Za-z0-9_-]` (32 bytes en base64url sin
  relleno).
- `dns_txt`: el nombre es `_hefesto-verificacion.<dominio>` (en punycode) y el contenido
  `hefesto-verificacion=<valor>`. Se quita el prefijo antes de comparar. Un TXT partido en varias cadenas se concatena,
  y con varios TXT basta con que uno coincida.
- `archivo`: la ruta exacta es `/.well-known/hefesto-verificacion.txt` y el cuerpo es solo el valor.
- Normalización: se quita un BOM UTF-8 inicial y luego **solo** espacio, tab, CR y LF en los bordes. Después, el valor
  tiene que cumplir `^[A-Za-z0-9_-]{43}$`; si no, es `valor_distinto` y no se calcula el hash.
- Comparación: `hash_equals($desafioSha256, hash('sha256', $valor))`, en hex minúscula de 64.
- Lo implementa `Hefesto\RedSegura\Verificacion\Desafio` (Tarea 4).
- **Choca con el carril 1.** Su `Desafio::coincide` (A del carril 1, `plan.md:826-840`) quita comillas y `\0` y no exige
  el patrón. La parte B de este carril lo hace delegar en el `Desafio` del paquete y ajusta su test. El coordinador
  tiene que avisarle al carril 1.

### Odoo: vía POST cerrada (decisión del arquitecto coordinador, 29-nov)
GET y HEAD siguen siendo los únicos métodos genéricos (`MetodoHttp`). Aparte va `ClienteHttpSeguro::postJsonRpc`, que
cumple todo esto:
- solo https;
- solo `/jsonrpc` o `/web/dataset/call_kw` (el llamador declara su lista y el paquete la valida);
- `Content-Type: application/json`;
- un cuerpo de 64 KiB como máximo;
- sin redirecciones;
- la misma IP fijada y los mismos topes que GET.
El paquete no conoce los métodos de Odoo. La **lista cerrada de métodos y modelos de la spec** (`search_read`,
`fields_get` y `read` sobre los modelos de `spec:604`), más `common.authenticate` para validar la clave, la impone la
parte B **en este carril**, en `ClienteDeOrigen`, antes de llamar a `postJsonRpc`. Se sacan `search_count` y
`version`, que no están en la spec. La Tarea 3 agrega el párrafo a §9.1.6.

### Lo que cambia por la crítica de Copilot (decisiones del coordinador)
- La autorización y el cuerpo JSON viajan dentro de un `Secreto`, que guarda el valor fuera del objeto en un
  `WeakMap`. `SolicitudFijada`, que es lo que llega al transporte, no muestra nada en `var_dump`, `print_r`,
  `var_export` ni `json_encode`, y `serialize` lanza una excepción. Hay un test sobre el objeto final.
- Solo un fallo TLS definido (`tls_fallido`: certificado o handshake) puede llevar a `origen_sin_https` o al respaldo
  por http. El tiempo agotado, la conexión rechazada y el resto se propagan como transitorios. Un test por caso.
- DNS: «sin registros» (`no_resuelve`, no transitorio) se distingue de un fallo del resolvedor (`dns_fallo`,
  transitorio). Hay un plazo de DNS y un plazo total de 20 s por operación, que cubre la espera del ritmo, el DNS y
  todos los saltos.
- Brotli: si la libcurl de la imagen no lo trae, la respuesta `br` se rechaza con `codificacion_no_soportada`, y el
  test lo exige. Ninguna rama del test pasa en verde sin afirmar un rechazo concreto.
- La reverificación por archivo corta en 1024 bytes **durante** la descarga (`PeticionDeRed::conTopeDeCuerpo`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy** para el transporte y el resolvedor.
  - `Transporte`: `TransporteCurl` en producción; `TransporteFalso` y `TransporteHaciaServidorLocal` en los tests.
  - `ResolvedorDns`: `ResolvedorDnsSistema` en producción y `ResolvedorFalso` en los tests.
- Regla de conveniencia (`claude-arquitecto.sh patron strategy`): usar Strategy cuando hay variantes de un algoritmo
  que se intercambian y se quiere aislar al cliente de sus detalles. Aquí hay tres variantes reales: la red de verdad,
  el doble sin red y el servidor local en «IP pública simulada». Sin Strategy, la lista de prueba viviría dentro de
  `ClienteHttpSeguro`, y eso el coordinador lo prohíbe.
- Enlace oficial: https://refactoring.guru/design-patterns/strategy
- **No** se aplican otros patrones:
  - `Secreto` es un objeto de valor con almacenamiento lateral, no un Proxy.
  - `VerificadorDeDominio` usa el cliente, pero no lo envuelve: no es un Decorator.
  - `ListaDeSufijos` es un algoritmo puro sobre datos versionados.
  - No hay Builder, Factory ni Chain of Responsibility.

## Tarea 1: base del carril 1, paquete `hefesto/red-segura`, `Secreto`, normalización de URL, redes y hosts

Precondición (no es TDD; si algo falla, **para** y escribe `bloqueo.md` sin tocar nada):
- `git rev-parse --abbrev-ref HEAD` da `feature/rescate-contrato`.
- `git log --oneline -60` contiene los commits de los planes `rescate-contrato` y `rescate-contrato-b` (sus
  `verificacion.txt` en `/home/cesar/ai-worktrees/hefesto-rescate-contrato/.superpowers/minimax/` muestran
  `final … exit=0`).
- Existen `packages/hefesto-rescate/composer.json`, `packages/hefesto-rescate/src/Red/PuertaDeRed.php` (con
  `function validarCredencial(Rescate $rescate, CredencialDeOrigen $credencial): ResultadoDeValidacion`) y
  `packages/hefesto-rescate/src/Verificacion/DominioRegistrable.php`.
Lo comprueba
`bash $S/verificar.sh rescate-red-segura 1 'test "$(git rev-parse --abbrev-ref HEAD)" = feature/rescate-contrato && test -f packages/hefesto-rescate/composer.json && grep -qF "function validarCredencial(Rescate" packages/hefesto-rescate/src/Red/PuertaDeRed.php && test -f packages/hefesto-rescate/src/Verificacion/DominioRegistrable.php'`.

Archivos nuevos (todo PHP con `declare(strict_types=1);`):
- `packages/hefesto-red-segura/composer.json`: `name: hefesto/red-segura`, `type: library`, `license: proprietary`,
  `require`: `php ^8.4`, `ext-curl`, `ext-intl`, `ext-sodium`, `illuminate/contracts ^13.0` (y nada más). `require-dev`:
  `laravel/framework ^13.0` (trae `symfony/http-foundation` para el test de paridad y el array cache),
  `laravel/pint ^1.13`, `pestphp/pest ^4.7`, `phpstan/phpstan ^2.1`. `autoload.psr-4`:
  `Hefesto\RedSegura\` → `src/`. `autoload-dev.psr-4`: `Hefesto\RedSegura\Tests\` → `tests/`.
  `minimum-stability: stable`, `prefer-stable`, `config.allow-plugins.pestphp/pest-plugin: true`.
- `packages/hefesto-red-segura/{phpunit.xml,phpstan.neon,.gitignore,.gitattributes}`: copia de los de `hefesto-php`.
  `phpstan.neon` con `level: 8` y `paths: [src]`. `.gitignore` con `vendor/` y `composer.lock`. `.gitattributes` con
  `/tests export-ignore`. Al `.gitignore` se agrega `tests/build/`, que es donde los tests escriben sus archivos
  temporales (certificados, resultados). Nunca en `/tmp`.
- `packages/hefesto-red-segura/tests/Pest.php`: mismo autoload a mano que `hefesto-php/tests/Pest.php:13-33`, con
  `Hefesto\RedSegura\Tests\` antes que `Hefesto\RedSegura\`.
- `src/MotivoDeRechazo.php`: `enum MotivoDeRechazo: string` con los casos de abajo, en este orden, y
  `esTransitorio(): bool`, que es true solo para `dns_fallo`, `tiempo_agotado`, `transferencia_lenta` y
  `error_de_transporte`. `no_resuelve` (NXDOMAIN o sin registros) y `tls_fallido` **no** son transitorios.
- `src/Secreto.php`: `final class Secreto implements \JsonSerializable`, con constructor privado y estas piezas:
  - `static de(#[\SensitiveParameter] string $valor): self`;
  - `valor(): string`, que lanza `LogicException` si ya se borró;
  - `largo(): int`;
  - `borrar(): void`, que hace `sodium_memzero` sobre la copia guardada.
  El valor **no** es una propiedad del objeto: vive en `private static ?\WeakMap $valores`, indexado por la
  instancia. Por eso no aparece en `var_dump`, `print_r`, `var_export`, `json_encode` ni `(array)`. `__debugInfo()`
  devuelve `['valor' => '[redactado]', 'largo' => n]`. `__serialize()` y `__clone()` lanzan `LogicException`, y
  `jsonSerialize()` devuelve `'[redactado]'`. `ext-sodium` se agrega a `require`.
- `src/PeticionRechazada.php`: `final class PeticionRechazada extends \RuntimeException`, con
  `__construct(public readonly MotivoDeRechazo $motivo, public readonly ?string $host = null)`. El mensaje es
  `"{motivo}"` o `"{motivo} ({host})"`, nada más: nunca la URL, la consulta, cabeceras ni el cuerpo. `$host` llega
  siempre normalizado (ASCII) o en `null`.
- `src/TipoDeRecurso.php`: `enum TipoDeRecurso { case Documento; case Medio; }`.
- `src/HostsPermitidos.php`: `final readonly class HostsPermitidos`, con
  `__construct(array $hosts, array $hostsSoloMedios = [])` (`list<string>`).
- `src/Politica/UrlSegura.php`: `final readonly class UrlSegura` con `esquema`, `host` (ASCII), `puerto` y
  `rutaYConsulta`. Expone `static desde(string $url): self`, `static normalizarHost(string $host): ?string`,
  `resolver(string $referencia): self` (RFC 3986 §5.2, con `remove_dot_segments`) y `__toString()` (reconstruye
  `esquema://host[:puerto]rutaYConsulta`, y omite el puerto si es el de omisión). Orden de las comprobaciones: (1) cualquier byte de
  control, espacio ASCII o `\` → `url_malformada`; (2) esquema distinto de http/https (en minúsculas) →
  `esquema_no_permitido`; (3) `@` en la autoridad cruda (entre `//` y el primer `/?#`) → `credenciales_en_url`;
  (4) `parse_url` falla o el host queda vacío → `url_malformada`; (5) host entre corchetes, que `filter_var` acepte como
  IP, o cuya última etiqueta sea toda dígitos o `0x…` → `ip_literal`; (6) `idn_to_ascii` con
  `IDNA_NONTRANSITIONAL_TO_ASCII|IDNA_CHECK_BIDI|IDNA_CHECK_CONTEXTJ|IDNA_USE_STD3_RULES` y UTS46, sin el punto final:
  si falla → `url_malformada`; (7) puerto fuera de {80, 443} → `puerto_no_permitido`. El fragmento se descarta. Los
  bytes de ruta y consulta fuera del conjunto de RFC 3986 se codifican con `%XX` en mayúsculas, y un `%` sin dos
  hexadecimales detrás pasa a `%25`.
- `src/Politica/RedesProhibidas.php`: `final class RedesProhibidas` con `const BASE` (las redes de `spec:487-493` más
  `::/96`, `2002::/16`, `2001::/32`, `2001:db8::/32`, `64:ff9b:1::/48`, `100::/64` y `2001:2::/48`). Expone
  `__construct(array $extra = [])`, que lanza `InvalidArgumentException` si un CIDR no es válido;
  `esProhibida(string $ip): bool`, que falla cerrado: lo que no es IP da `true`; y
  `static normalizar(string $ip): ?string`, que devuelve la forma canónica de `inet_ntop` y pasa la mapeada
  `::ffff:a.b.c.d` a `a.b.c.d`. La comparación es binaria por prefijo, con `inet_pton`. La mapeada se reevalúa como
  IPv4.
- `src/Politica/PoliticaDeHosts.php`: `final class PoliticaDeHosts` con
  `admite(HostsPermitidos $p, string $hostAscii, TipoDeRecurso $tipo): bool`. Normaliza cada host de `$p` con
  `UrlSegura::normalizarHost` e ignora los inválidos y los que traen `*`. Compara por igualdad exacta. Los
  `hostsSoloMedios` admiten solo `Medio`.
- `.github/workflows/ci.yml`: después del paso de PHPStan de `hefesto/php` (`:210`), tres pasos iguales a los de
  `:196-210` para `packages/hefesto-red-segura` (con `hashFiles('packages/hefesto-red-segura/composer.json')`).

`MotivoDeRechazo`, en este orden: `url_malformada`, `esquema_no_permitido`, `puerto_no_permitido`,
`credenciales_en_url`, `ip_literal`, `host_no_permitido`, `no_resuelve`, `dns_fallo`, `ip_prohibida`,
`redireccion_externa`, `demasiadas_redirecciones`, `credencial_sin_https`, `credencial_fuera_de_host`,
`cuerpo_excede_tope`, `cabeceras_exceden_tope`, `codificacion_no_soportada`, `tiempo_agotado`, `transferencia_lenta`,
`tls_fallido`, `tipo_de_medio_no_permitido`, `ip_conectada_distinta`, `error_de_transporte`, `respuesta_inesperada`,
`limite_alcanzado`, `ruta_no_permitida`, `cuerpo_de_peticion_excede_tope` y `operacion_no_permitida`. Los nombres de
caso van en PascalCase (`UrlMalformada`…).

Test de soporte, `packages/hefesto-red-segura/tests/Soporte/Rechazo.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionRechazada;

final class Rechazo
{
    /** Corre $f y devuelve el motivo del rechazo, o null si no lanzó. */
    public static function de(callable $f): ?MotivoDeRechazo
    {
        try {
            $f();
        } catch (PeticionRechazada $e) {
            return $e->motivo;
        }

        return null;
    }
}
```

Test `packages/hefesto-red-segura/tests/EsqueletoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\MotivoDeRechazo;

it('el paquete no depende de hefesto-rescate ni de un cliente HTTP de terceros', function () {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__).'/composer.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($composer['name'])->toBe('hefesto/red-segura')
        ->and(array_keys($composer['require']))->toBe(['php', 'ext-curl', 'ext-intl', 'ext-sodium', 'illuminate/contracts'])
        ->and($composer['autoload']['psr-4'])->toBe(['Hefesto\\RedSegura\\' => 'src/']);
});

it('los códigos de rechazo son estables', function () {
    expect(array_map(static fn (MotivoDeRechazo $m): string => $m->value, MotivoDeRechazo::cases()))->toBe([
        'url_malformada', 'esquema_no_permitido', 'puerto_no_permitido', 'credenciales_en_url', 'ip_literal',
        'host_no_permitido', 'no_resuelve', 'dns_fallo', 'ip_prohibida', 'redireccion_externa',
        'demasiadas_redirecciones', 'credencial_sin_https', 'credencial_fuera_de_host', 'cuerpo_excede_tope',
        'cabeceras_exceden_tope', 'codificacion_no_soportada', 'tiempo_agotado', 'transferencia_lenta', 'tls_fallido',
        'tipo_de_medio_no_permitido', 'ip_conectada_distinta', 'error_de_transporte', 'respuesta_inesperada',
        'limite_alcanzado', 'ruta_no_permitida', 'cuerpo_de_peticion_excede_tope', 'operacion_no_permitida',
    ]);

    $transitorios = array_values(array_filter(MotivoDeRechazo::cases(), static fn (MotivoDeRechazo $m): bool => $m->esTransitorio()));
    expect(array_map(static fn (MotivoDeRechazo $m): string => $m->value, $transitorios))
        ->toBe(['dns_fallo', 'tiempo_agotado', 'transferencia_lenta', 'error_de_transporte']);
});
```

Test `packages/hefesto-red-segura/tests/SecretoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Secreto;

it('entrega el valor solo por valor() y no lo muestra en ningún volcado', function () {
    $s = Secreto::de('cs_secreto_123');
    ob_start();
    var_dump($s);
    $volcado = (string) ob_get_clean();

    expect($s->valor())->toBe('cs_secreto_123')
        ->and($s->largo())->toBe(14)
        ->and($volcado)->not->toContain('cs_secreto_123')
        ->and(print_r($s, true))->not->toContain('cs_secreto_123')
        ->and(var_export($s, true))->not->toContain('cs_secreto_123')
        ->and((string) json_encode($s))->not->toContain('cs_secreto_123')
        ->and(print_r((array) $s, true))->not->toContain('cs_secreto_123')
        ->and(fn () => serialize($s))->toThrow(LogicException::class)
        ->and(fn () => clone $s)->toThrow(LogicException::class);
});

it('dos secretos no se pisan y borrar() deja de entregar el valor', function () {
    $a = Secreto::de('uno');
    $b = Secreto::de('dos');
    $a->borrar();

    expect($b->valor())->toBe('dos')
        ->and(fn () => $a->valor())->toThrow(LogicException::class);
});
```

Test `packages/hefesto-red-segura/tests/Politica/UrlSeguraTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\Politica\UrlSegura;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;

it('normaliza esquema y host, quita el punto final y el fragmento y reconstruye la URL', function () {
    $url = UrlSegura::desde('HTTPS://Ejemplo.CL./a/b?x=1#frag');

    expect($url->esquema)->toBe('https')
        ->and($url->host)->toBe('ejemplo.cl')
        ->and($url->puerto)->toBe(443)
        ->and($url->rutaYConsulta)->toBe('/a/b?x=1')
        ->and((string) $url)->toBe('https://ejemplo.cl/a/b?x=1');
});

it('usa el puerto por omisión y solo lo muestra cuando no lo es', function () {
    expect((string) UrlSegura::desde('http://ejemplo.cl'))->toBe('http://ejemplo.cl/')
        ->and(UrlSegura::desde('http://ejemplo.cl')->puerto)->toBe(80)
        ->and((string) UrlSegura::desde('https://ejemplo.cl:80/x'))->toBe('https://ejemplo.cl:80/x')
        ->and((string) UrlSegura::desde('https://ejemplo.cl:443/x'))->toBe('https://ejemplo.cl/x');
});

it('convierte IDN a punycode y mapea el punto ideográfico', function () {
    expect(UrlSegura::desde('https://EJÉMPLO.cl/')->host)->toBe('xn--ejmplo-cva.cl')
        ->and(UrlSegura::desde('https://ejemplo。cl/')->host)->toBe('ejemplo.cl')
        ->and(UrlSegura::normalizarHost('Ejémplo.CL.'))->toBe('xn--ejmplo-cva.cl')
        ->and(UrlSegura::normalizarHost('*.ejemplo.cl'))->toBeNull()
        ->and(UrlSegura::normalizarHost('127.0.0.1'))->toBeNull();
});

it('el homógrafo cirílico no se normaliza al dominio latino', function () {
    expect(UrlSegura::desde('https://еjemplo.cl/')->host)->toBe('xn--jemplo-2of.cl')
        ->and(UrlSegura::desde('https://еjemplo.cl/')->host)->not->toBe('ejemplo.cl');
});

it('rechaza usuario y clave en la URL', function (string $url) {
    expect(Rechazo::de(fn () => UrlSegura::desde($url)))->toBe(MotivoDeRechazo::CredencialesEnUrl);
})->with([
    'https://u:p@ejemplo.cl/',
    'https://u@ejemplo.cl/',
    'https://ejemplo.cl@evil.com/',
    'https://:@ejemplo.cl/',
    'http://ejemplo.cl:80@127.0.0.1/',
]);

it('rechaza IP literales en cualquier notación', function (string $url) {
    expect(Rechazo::de(fn () => UrlSegura::desde($url)))->toBe(MotivoDeRechazo::IpLiteral);
})->with([
    'http://127.0.0.1/',
    'http://2130706433/',
    'http://017700000001/',
    'http://0177.0.0.1/',
    'http://0x7f.0.0.1/',
    'http://0x7f000001/',
    'http://127.1/',
    'http://0.0.0.0/',
    'http://0/',
    'http://169.254.169.254/latest/meta-data/',
    'http://[::1]/',
    'http://[::ffff:127.0.0.1]/',
    'http://[fd00:ec2::254]/',
    'http://[64:ff9b::a9fe:a9fe]/',
]);

it('rechaza esquemas que no son http ni https', function (string $url) {
    expect(Rechazo::de(fn () => UrlSegura::desde($url)))->toBe(MotivoDeRechazo::EsquemaNoPermitido);
})->with([
    'ftp://ejemplo.cl/',
    'file:///etc/passwd',
    'gopher://ejemplo.cl/',
    'dict://ejemplo.cl:11211/',
    'javascript:alert(1)',
    '//ejemplo.cl/x',
    'ejemplo.cl/x',
    'php://filter/resource=/etc/passwd',
]);

it('rechaza puertos fuera de 80 y 443', function (string $url) {
    expect(Rechazo::de(fn () => UrlSegura::desde($url)))->toBe(MotivoDeRechazo::PuertoNoPermitido);
})->with([
    'https://ejemplo.cl:8443/',
    'http://ejemplo.cl:8080/',
    'http://ejemplo.cl:22/',
    'https://ejemplo.cl:6379/',
]);

it('rechaza URLs malformadas o que confunden a los parsers', function (string $url) {
    expect(Rechazo::de(fn () => UrlSegura::desde($url)))->toBe(MotivoDeRechazo::UrlMalformada);
})->with([
    'backslash' => ['https://ejemplo.cl\\@evil.com/'],
    'crlf' => ["https://ejemplo.cl/\r\nX-Inyectada: 1"],
    'espacio' => ['https://ejemplo.cl /'],
    'tab' => ["https://ejemplo.cl/\tx"],
    'nul' => ["https://ejemplo.cl/\0"],
    'sin host' => ['https:///x'],
    'host con %' => ['https://ej%65mplo.cl/'],
    'guion bajo' => ['https://ejemplo_x.cl/'],
    'guion inicial' => ['https://-ejemplo.cl/'],
    'etiqueta larga' => ['https://'.str_repeat('a', 64).'.cl/'],
    'puerto inválido' => ['https://ejemplo.cl:99999/'],
]);

it('codifica la ruta fuera de RFC 3986 y respeta los %XX válidos', function () {
    expect(UrlSegura::desde('https://ejemplo.cl/año/b?q=ñ&x=%41&y=%zz')->rutaYConsulta)
        ->toBe('/a%C3%B1o/b?q=%C3%B1&x=%41&y=%25zz');
});

it('resuelve referencias relativas, absolutas y sin esquema', function (string $referencia, string $esperada) {
    expect((string) UrlSegura::desde('https://ejemplo.cl/a/b?c=1')->resolver($referencia))->toBe($esperada);
})->with([
    ['/x', 'https://ejemplo.cl/x'],
    ['y', 'https://ejemplo.cl/a/y'],
    ['?q=2', 'https://ejemplo.cl/a/b?q=2'],
    ['../z', 'https://ejemplo.cl/z'],
    ['/a/../../b', 'https://ejemplo.cl/b'],
    ['//www.ejemplo.cl/z', 'https://www.ejemplo.cl/z'],
    ['http://ejemplo.cl/w', 'http://ejemplo.cl/w'],
]);

it('una referencia resuelta pasa por las mismas reglas', function (string $referencia, MotivoDeRechazo $motivo) {
    expect(Rechazo::de(fn () => UrlSegura::desde('https://ejemplo.cl/')->resolver($referencia)))->toBe($motivo);
})->with([
    ['http://127.0.0.1/', MotivoDeRechazo::IpLiteral],
    ['https://u:p@ejemplo.cl/', MotivoDeRechazo::CredencialesEnUrl],
    ['//ejemplo.cl:8080/', MotivoDeRechazo::PuertoNoPermitido],
    ['file:///etc/passwd', MotivoDeRechazo::EsquemaNoPermitido],
]);
```

Test `packages/hefesto-red-segura/tests/Politica/RedesProhibidasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Politica\RedesProhibidas;
use Symfony\Component\HttpFoundation\IpUtils;

it('prohíbe IPv4 privadas, reservadas, CGNAT, multicast y de metadatos', function (string $ip) {
    expect((new RedesProhibidas)->esProhibida($ip))->toBeTrue();
})->with([
    '0.0.0.0', '0.1.2.3', '10.0.0.1', '100.64.0.1', '100.100.100.200', '127.0.0.1', '127.255.255.254',
    '169.254.169.254', '169.254.0.1', '172.16.0.1', '172.31.255.255', '192.0.0.8', '192.0.2.1', '192.168.1.1',
    '198.18.0.1', '198.51.100.1', '203.0.113.1', '224.0.0.1', '239.255.255.250', '240.0.0.1', '255.255.255.255',
]);

it('prohíbe IPv6 de loopback, ULA, link-local, multicast, NAT64, 6to4, Teredo y metadatos', function (string $ip) {
    expect((new RedesProhibidas)->esProhibida($ip))->toBeTrue();
})->with([
    '::', '::1', 'fc00::1', 'fd00:ec2::254', 'fd12:3456::1', 'fe80::1', 'ff02::1',
    '64:ff9b::a9fe:a9fe', '64:ff9b::808:808', '64:ff9b:1::1', '2002:7f00:1::1', '2001::1', '2001:db8::1',
    '::127.0.0.1', '100::1',
]);

it('reevalúa la IPv4 mapeada como IPv4', function () {
    $redes = new RedesProhibidas;

    expect($redes->esProhibida('::ffff:127.0.0.1'))->toBeTrue()
        ->and($redes->esProhibida('::ffff:7f00:1'))->toBeTrue()
        ->and($redes->esProhibida('::ffff:a9fe:a9fe'))->toBeTrue()
        ->and($redes->esProhibida('::FFFF:10.0.0.1'))->toBeTrue()
        ->and($redes->esProhibida('::ffff:93.184.216.34'))->toBeFalse()
        ->and(RedesProhibidas::normalizar('::ffff:93.184.216.34'))->toBe('93.184.216.34')
        ->and(RedesProhibidas::normalizar('2606:4700:0:0::1111'))->toBe('2606:4700::1111')
        ->and(RedesProhibidas::normalizar('no-es-ip'))->toBeNull();
});

it('admite direcciones públicas', function (string $ip) {
    expect((new RedesProhibidas)->esProhibida($ip))->toBeFalse();
})->with(['93.184.216.34', '1.1.1.1', '8.8.8.8', '2606:4700::1111', '2a00:1450:4001:80b::200e']);

it('falla cerrado con lo que no es una IP', function (string $valor) {
    expect((new RedesProhibidas)->esProhibida($valor))->toBeTrue();
})->with(['', 'localhost', '1.2.3', '1.2.3.4.5', '::g', '93.184.216.34 ']);

it('suma las redes de configuración (WireGuard, internas de Contabo)', function () {
    $redes = new RedesProhibidas(['45.10.0.0/16', '2a02:c207::/32']);

    expect($redes->esProhibida('45.10.3.4'))->toBeTrue()
        ->and($redes->esProhibida('45.11.0.1'))->toBeFalse()
        ->and($redes->esProhibida('2a02:c207:1::1'))->toBeTrue();
});

it('rechaza al construir una red de configuración mal escrita', function (string $cidr) {
    expect(fn () => new RedesProhibidas([$cidr]))->toThrow(InvalidArgumentException::class);
})->with(['10.0.0.0/33', 'nada', '10.0.0.0', 'fe80::/129']);

it('cubre todas las subredes privadas de Symfony IpUtils', function () {
    $redes = new RedesProhibidas;

    foreach (IpUtils::PRIVATE_SUBNETS as $cidr) {
        expect($redes->esProhibida(explode('/', $cidr)[0]))->toBeTrue("no cubre {$cidr}");
    }
});
```

Test `packages/hefesto-red-segura/tests/Politica/PoliticaDeHostsTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\HostsPermitidos;
use Hefesto\RedSegura\Politica\PoliticaDeHosts;
use Hefesto\RedSegura\TipoDeRecurso;

it('admite solo los hosts declarados, por igualdad exacta', function () {
    $p = new HostsPermitidos(['Ejemplo.cl', 'www.ejemplo.cl', 'tienda.ejemplo.cl'], ['cdn.otro.com']);
    $politica = new PoliticaDeHosts;

    expect($politica->admite($p, 'ejemplo.cl', TipoDeRecurso::Documento))->toBeTrue()
        ->and($politica->admite($p, 'www.ejemplo.cl', TipoDeRecurso::Documento))->toBeTrue()
        ->and($politica->admite($p, 'tienda.ejemplo.cl', TipoDeRecurso::Medio))->toBeTrue()
        ->and($politica->admite($p, 'otro.ejemplo.cl', TipoDeRecurso::Documento))->toBeFalse()
        ->and($politica->admite($p, 'ejemplo.cl.evil.com', TipoDeRecurso::Documento))->toBeFalse()
        ->and($politica->admite($p, 'evilejemplo.cl', TipoDeRecurso::Documento))->toBeFalse()
        ->and($politica->admite($p, 'xn--jemplo-2of.cl', TipoDeRecurso::Documento))->toBeFalse();
});

it('los hosts solo de medios no sirven para documentos', function () {
    $p = new HostsPermitidos(['ejemplo.cl'], ['cdn.otro.com']);

    expect((new PoliticaDeHosts)->admite($p, 'cdn.otro.com', TipoDeRecurso::Medio))->toBeTrue()
        ->and((new PoliticaDeHosts)->admite($p, 'cdn.otro.com', TipoDeRecurso::Documento))->toBeFalse();
});

it('normaliza IDN en la lista e ignora comodines, IPs y hosts inválidos', function () {
    $p = new HostsPermitidos(['ejémplo.cl', '*.otro.cl', '127.0.0.1', 'mal_host.cl']);
    $politica = new PoliticaDeHosts;

    expect($politica->admite($p, 'xn--ejmplo-cva.cl', TipoDeRecurso::Documento))->toBeTrue()
        ->and($politica->admite($p, 'a.otro.cl', TipoDeRecurso::Documento))->toBeFalse()
        ->and($politica->admite($p, '127.0.0.1', TipoDeRecurso::Documento))->toBeFalse();
});
```

Verificación (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`, primero
`cd packages/hefesto-red-segura && composer install --no-interaction --no-progress` por `carga-segura`):
- Rojo: `bash $S/verificar.sh rescate-red-segura 1 --rojo 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t1 -- php -d memory_limit=1G vendor/bin/pest tests/EsqueletoTest.php tests/SecretoTest.php tests/Politica'`
- Verde: `bash $S/verificar.sh rescate-red-segura 1 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t1 -- php -d memory_limit=1G vendor/bin/pest tests/EsqueletoTest.php tests/SecretoTest.php tests/Politica'` → 0 fallidos.

## Tarea 2: resolvedor DNS con plazo y fallo distinguible, y `TransporteCurl` con IP fijada, TLS y topes en el stream

Archivos nuevos en `packages/hefesto-red-segura/`:
- `src/MetodoHttp.php`: `enum MetodoHttp: string { case Get = 'GET'; case Head = 'HEAD'; }`. Es la API genérica y no
  admite más casos, nunca.
- `src/Transporte/MetodoDeTransporte.php`:
  `enum MetodoDeTransporte: string { case Get = 'GET'; case Head = 'HEAD'; case PostJson = 'POST'; }`, con
  `static desde(MetodoHttp $m): self`. Es interno: `PostJson` solo lo construye `ClienteHttpSeguro::postJsonRpc`.
- `src/LimitesDeRed.php`: `final readonly class LimitesDeRed`, con constructor de argumentos con nombre. Valores por
  omisión:
  - `conexionMs = 5000`, `totalMs = 20000` y `plazoDnsMs = 5000`;
  - `velocidadMinimaBytesPorSegundo = 10240` y `ventanaVelocidadSegundos = 10`;
  - `topeDocumentoBytes = 5 * 1024 * 1024`, `topeMedioBytes = 20 * 1024 * 1024` y `topeCabecerasBytes = 65536`;
  - `maxSaltos = 5`.
  Expone `static porDefecto(): self`. Un valor ≤ 0 → `InvalidArgumentException`.
- `src/Dns/ResolvedorDns.php`: interfaz con dos métodos.
  - `direcciones(string $hostAscii): array` (`list<string>`). Lista vacía = NXDOMAIN o sin A/AAAA. Si el resolvedor
    falla, lanza `PeticionRechazada(dns_fallo, $host)`.
  - `txt(string $nombreAscii): array` (`list<string>`, cada registro con sus cadenas concatenadas). Lista vacía = sin
    TXT o NXDOMAIN. Si el resolvedor falla, lanza `dns_fallo`.
- `src/Dns/ResolvedorDnsSistema.php`: `__construct(?\Closure $consulta = null, int $plazoMs = 5000, ?\Closure $ahora = null)`.
  - Por omisión, `$consulta = static fn (string $n, int $t): array|false => @dns_get_record($n, $t)` y
    `$ahora = static fn (): float => hrtime(true) / 1e9`.
  - `direcciones` hace **una** consulta `DNS_A | DNS_AAAA` y devuelve `ip`/`ipv6` de los registros `A`/`AAAA`, sin
    duplicados y en orden. Pasa los valores tal cual: los que no son IP los rechaza `RedesProhibidas`.
  - `txt` hace una consulta `DNS_TXT` y devuelve `implode('', entries)`, o `txt` si no hay `entries`.
  - En los dos: `false` → `dns_fallo`. Si la consulta tardó más que `$plazoMs` (medido con `$ahora`), también es
    `dns_fallo`, aunque haya traído datos: una respuesta tardía no se usa. `dns_get_record` no se puede interrumpir;
    el plazo real lo da `resolv.conf` (traspaso a infra-contabo).
- `src/Transporte/SolicitudFijada.php`: `final class SolicitudFijada`.
  - Propiedades `public readonly`: `MetodoDeTransporte $metodo`, `UrlSegura $url`, `string $ip`,
    `int $puertoDeConexion`, `array $cabeceras` (`list<string>` «Nombre: valor», **sin** `Authorization`),
    `int $topeCuerpoBytes`, `LimitesDeRed $limites` e `int $plazoMs` (lo que queda del plazo total de la operación).
  - Propiedades `private readonly`: `?Secreto $autorizacion` y `?Secreto $cuerpoJson`.
  - Constructor:
    `(MetodoDeTransporte $metodo, UrlSegura $url, string $ip, int $puertoDeConexion, array $cabeceras, int $topeCuerpoBytes, LimitesDeRed $limites, ?int $plazoMs = null, ?Secreto $autorizacion = null, ?Secreto $cuerpoJson = null)`.
    `plazoMs` vale por omisión `limites->totalMs`. Lanza `InvalidArgumentException` en estos casos: una cabecera que
    empieza con `authorization:` (sin distinguir mayúsculas) o que trae `\r`, `\n` o `\0`; `PostJson` sin
    `cuerpoJson`; `Get`/`Head` con `cuerpoJson`; o `plazoMs ≤ 0`.
  - `cabecerasParaEnviar(): list<string>`: las cabeceras más `Authorization: <valor>` si hay autorización.
  - `cuerpoJson(): ?string` y `tieneAutorizacion(): bool`.
  - `conConexionA(string $ip, int $puerto): self`: copia con otra IP y otro puerto y los mismos secretos. Lo usa solo
    `TransporteHaciaServidorLocal`.
  - `__debugInfo()` muestra todo menos los secretos, que salen como `'[redactado]'` o `null`. `__serialize()` lanza
    `LogicException`. Implementa `JsonSerializable` con lo mismo que `__debugInfo()`.
- `src/Transporte/RespuestaCruda.php`:
  `final readonly class RespuestaCruda(int $estado, array $cabeceras /* array<string, list<string>>, nombres en minúsculas */, string $cuerpo, string $ipConectada)`.
- `src/Transporte/Transporte.php`: interfaz `enviar(SolicitudFijada $s): RespuestaCruda`, que lanza `PeticionRechazada`.
- `src/Transporte/TransporteCurl.php`: `final class`. Es el **único** archivo del repo que llama `curl_*`. Expone
  `static soportaBrotli(): bool` (`curl_version()['features'] & CURL_VERSION_BROTLI`). Cada solicitud usa un
  `curl_init` nuevo con estas opciones:
  - `CURLOPT_URL => (string) $s->url`;
  - `CURLOPT_CONNECT_TO => ["{host}:{puerto}:{ip, entre [] si es v6}:{puertoDeConexion}"]`;
  - `CURLOPT_PROTOCOLS_STR` y `CURLOPT_REDIR_PROTOCOLS_STR => 'http,https'`;
  - `CURLOPT_FOLLOWLOCATION => false` y `CURLOPT_MAXREDIRS => 0`;
  - `CURLOPT_PROXY => ''` y `CURLOPT_NOPROXY => '*'`;
  - `CURLOPT_CONNECTTIMEOUT_MS => min(conexionMs, plazoMs)` y `CURLOPT_TIMEOUT_MS => min(totalMs, plazoMs)`;
  - `CURLOPT_LOW_SPEED_LIMIT` y `CURLOPT_LOW_SPEED_TIME`;
  - `CURLOPT_ACCEPT_ENCODING => ''` (curl anuncia solo lo que sabe decodificar);
  - `CURLOPT_FORBID_REUSE` y `CURLOPT_FRESH_CONNECT => true`;
  - `CURLOPT_SSL_VERIFYPEER => true`, `CURLOPT_SSL_VERIFYHOST => 2` y `CURLOPT_SSLVERSION => CURL_SSLVERSION_TLSv1_2`;
  - `CURLOPT_NOBODY` con HEAD;
  - con `PostJson`, `CURLOPT_POST => true` y `CURLOPT_POSTFIELDS => $s->cuerpoJson()`. **Nunca**
    `CURLOPT_CUSTOMREQUEST`;
  - `CURLOPT_HTTPHEADER => $s->cabecerasParaEnviar()`.

  `CURLOPT_HEADERFUNCTION` suma bytes. Si pasan de `topeCabecerasBytes`, marca el exceso y devuelve 0. Al ver una
  línea `HTTP/`, reinicia las cabeceras (por los 1xx).

  `CURLOPT_WRITEFUNCTION` suma los bytes **ya decodificados**. Si pasan de `topeCuerpoBytes`, marca el exceso y
  devuelve 0.

  Mapeo de errores (en este orden; cada rechazo lleva `host` y nunca el texto de `curl_error`):
  1. exceso de cabeceras → `cabeceras_exceden_tope`;
  2. exceso de cuerpo → `cuerpo_excede_tope`;
  3. `CURLE_BAD_CONTENT_ENCODING` (61) → `codificacion_no_soportada`;
  4. TLS definido → `tls_fallido`. Son `CURLE_SSL_CONNECT_ERROR` (35), `CURLE_PEER_FAILED_VERIFICATION` (60, que en
     libcurl ≥ 7.62 es el mismo código que `CURLE_SSL_CACERT`), `CURLE_SSL_CERTPROBLEM` (58), `CURLE_SSL_CIPHER` (59),
     `CURLE_SSL_ISSUER_ERROR` (83) y `CURLE_SSL_INVALIDCERTSTATUS` (91);
  5. `CURLE_OPERATION_TIMEDOUT` (28): con «too slow» en `curl_error` → `transferencia_lenta`; sin eso →
     `tiempo_agotado`;
  6. cualquier otro error, incluida la conexión rechazada (7) → `error_de_transporte`.

  Al terminar, si `inet_pton(CURLINFO_PRIMARY_IP) !== inet_pton($s->ip)` → `ip_conectada_distinta`. El handle se
  cierra en `finally`.

Archivos nuevos de soporte en `packages/hefesto-red-segura/tests/Soporte/` (namespace
`Hefesto\RedSegura\Tests\Soporte`), tal cual:

`tests/Soporte/router.php`:

```php
<?php

declare(strict_types=1);

// Servidor de prueba (php -S). Solo escucha en 127.0.0.1, y solo lo arrancan los tests.
$uri = (string) ($_SERVER['REQUEST_URI'] ?? '/');
$ruta = (string) parse_url($uri, PHP_URL_PATH);
parse_str((string) parse_url($uri, PHP_URL_QUERY), $q);

switch ($ruta) {
    case '/ok':
        header('Content-Type: text/html');
        header('X-Prueba: a');
        header('X-Prueba: b', false);
        echo 'host='.($_SERVER['HTTP_HOST'] ?? '');
        break;
    case '/eco-cabeceras':
        header('Content-Type: application/json');
        echo json_encode(array_change_key_case(getallheaders(), CASE_LOWER));
        break;
    case '/jsonrpc':
        header('Content-Type: application/json');
        echo json_encode(['metodo' => $_SERVER['REQUEST_METHOD'] ?? '', 'tipo' => $_SERVER['CONTENT_TYPE'] ?? '', 'cuerpo' => file_get_contents('php://input')]);
        break;
    case '/cuerpo':
        header('Content-Type: '.(string) ($q['tipo'] ?? 'text/plain'));
        echo str_repeat('a', (int) ($q['bytes'] ?? 0));
        break;
    case '/redir':
        header('Location: '.(string) ($q['a'] ?? '/ok'), true, (int) ($q['codigo'] ?? 302));
        break;
    case '/gz-bomba': // 64 MiB de ceros en ~64 KiB de gzip, generado en el momento
        header('Content-Type: text/html');
        header('Content-Encoding: gzip');
        $c = deflate_init(ZLIB_ENCODING_GZIP, ['level' => 9]);
        $bloque = str_repeat("\0", 1 << 20);
        for ($i = 0; $i < 64 && ! connection_aborted(); $i++) {
            echo deflate_add($c, $bloque, ZLIB_NO_FLUSH);
            flush();
        }
        echo deflate_add($c, '', ZLIB_FINISH);
        break;
    case '/br-bomba': // 64 MiB de ceros en 53 bytes de brotli (node zlib, calidad 11, lgwin 24, size_hint 64 MiB; libcurl 8.18 lo decodifica)
        header('Content-Type: text/html');
        header('Content-Encoding: br');
        echo base64_decode('z///f/gnAOKxQCD3/p/////wTwDEYQGA7v0/////4Z8AiMMiAN37//z//8c/ARCHBQC69/8=');
        break;
    case '/codificacion-desconocida':
        header('Content-Type: text/html');
        header('Content-Encoding: x-hefesto-desconocida');
        echo 'zzzz';
        break;
    case '/lento': // slowloris: un byte por segundo
        header('Content-Type: text/html');
        for ($i = 0; $i < 30 && ! connection_aborted(); $i++) {
            echo 'x';
            flush();
            sleep(1);
        }
        break;
    case '/infinito': // rápido y sin fin: solo lo corta el tiempo total
        header('Content-Type: text/html');
        $inicio = microtime(true);
        while (microtime(true) - $inicio < 30 && ! connection_aborted()) {
            echo str_repeat('x', 65536);
            flush();
            usleep(20_000);
        }
        break;
    case '/cabeceras-gigantes':
        for ($i = 0; $i < 200; $i++) {
            header('X-Relleno-'.$i.': '.str_repeat('r', 1000));
        }
        echo 'ok';
        break;
    default:
        http_response_code(404);
        echo 'no';
}
```

`tests/Soporte/ServidorLocal.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use RuntimeException;

/** Arranca `php -S 127.0.0.1:<puerto efímero>` con router.php. Nunca sale de la máquina. */
final class ServidorLocal
{
    /** @var resource|null */
    private static $proceso = null;

    private static int $puerto = 0;

    public static function iniciar(): void
    {
        if (self::$proceso !== null) {
            return;
        }

        self::$puerto = self::puertoLibre();
        $comando = [PHP_BINARY, '-d', 'output_buffering=0', '-d', 'zlib.output_compression=0', '-S', '127.0.0.1:'.self::$puerto, __DIR__.'/router.php'];
        self::$proceso = self::lanzar($comando, ['PHP_CLI_SERVER_WORKERS' => '4']);
        self::esperar(self::$puerto, self::$proceso);
    }

    public static function puerto(): int
    {
        return self::$puerto;
    }

    /** Un puerto que nadie escucha. */
    public static function puertoCerrado(): int
    {
        return self::puertoLibre();
    }

    public static function detener(): void
    {
        if (self::$proceso !== null) {
            proc_terminate(self::$proceso);
            proc_close(self::$proceso);
            self::$proceso = null;
        }
    }

    public static function puertoLibre(): int
    {
        $socket = stream_socket_server('tcp://127.0.0.1:0');
        if ($socket === false) {
            throw new RuntimeException('sin puerto libre');
        }
        $nombre = (string) stream_socket_get_name($socket, false);
        fclose($socket);

        return (int) substr($nombre, (int) strrpos($nombre, ':') + 1);
    }

    /**
     * @param  list<string>  $comando
     * @param  array<string, string>  $entorno
     * @return resource
     */
    public static function lanzar(array $comando, array $entorno = [])
    {
        $proceso = proc_open($comando, [1 => ['file', '/dev/null', 'w'], 2 => ['file', '/dev/null', 'w']], $tuberias, null, $entorno + ['PATH' => (string) getenv('PATH')]);
        if (! is_resource($proceso)) {
            throw new RuntimeException('no se pudo lanzar el proceso de prueba');
        }

        return $proceso;
    }

    /** @param resource $proceso */
    public static function esperar(int $puerto, $proceso): void
    {
        $limite = microtime(true) + 5;
        while (microtime(true) < $limite) {
            $conexion = @fsockopen('127.0.0.1', $puerto, $errno, $error, 0.2);
            if ($conexion !== false) {
                fclose($conexion);

                return;
            }
            usleep(50_000);
        }
        proc_terminate($proceso);

        throw new RuntimeException('el proceso de prueba no abrió su puerto');
    }
}
```

`tests/Soporte/servidor-tls.php` (un servidor TLS con certificado autofirmado, solo para probar el rechazo):

```php
<?php

declare(strict_types=1);

// Uso: php servidor-tls.php <puerto> <pem con certificado y llave>. Solo 127.0.0.1.
[$_, $puerto, $pem] = $argv;
$contexto = stream_context_create(['ssl' => ['local_cert' => $pem, 'allow_self_signed' => true, 'verify_peer' => false]]);
$servidor = stream_socket_server('tls://127.0.0.1:'.$puerto, $errno, $error, STREAM_SERVER_BIND | STREAM_SERVER_LISTEN, $contexto);
if ($servidor === false) {
    exit(1);
}
$limite = time() + 120;
while (time() < $limite) {
    $cliente = @stream_socket_accept($servidor, 1);
    if ($cliente !== false) {
        @fwrite($cliente, "HTTP/1.1 200 OK\r\nContent-Length: 2\r\nConnection: close\r\n\r\nok");
        @fclose($cliente);
    }
}
```

`tests/Soporte/ServidorTls.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use RuntimeException;

/** Servidor TLS de prueba con un certificado autofirmado para rebind.invalid, generado en cada corrida. */
final class ServidorTls
{
    /** @var resource|null */
    private static $proceso = null;

    private static int $puerto = 0;

    public static function iniciar(): int
    {
        if (self::$proceso !== null) {
            return self::$puerto;
        }

        $dir = dirname(__DIR__).'/build';
        @mkdir($dir, 0700, true);
        $llave = openssl_pkey_new(['private_key_bits' => 2048, 'private_key_type' => OPENSSL_KEYTYPE_RSA]);
        $csr = openssl_csr_new(['commonName' => 'rebind.invalid'], $llave);
        $cert = $llave !== false && $csr !== false ? openssl_csr_sign($csr, null, $llave, 1) : false;
        if ($llave === false || $cert === false || ! openssl_x509_export($cert, $pemCert) || ! openssl_pkey_export($llave, $pemLlave)) {
            throw new RuntimeException('no se pudo generar el certificado de prueba');
        }
        $pem = $dir.'/tls-'.bin2hex(random_bytes(4)).'.pem';
        file_put_contents($pem, $pemCert.$pemLlave);
        chmod($pem, 0600);

        self::$puerto = ServidorLocal::puertoLibre();
        self::$proceso = ServidorLocal::lanzar([PHP_BINARY, __DIR__.'/servidor-tls.php', (string) self::$puerto, $pem]);
        ServidorLocal::esperar(self::$puerto, self::$proceso);

        return self::$puerto;
    }

    public static function detener(): void
    {
        if (self::$proceso !== null) {
            proc_terminate(self::$proceso);
            proc_close(self::$proceso);
            self::$proceso = null;
        }
        foreach (glob(dirname(__DIR__).'/build/tls-*.pem') ?: [] as $archivo) {
            @unlink($archivo);
        }
    }
}
```

`tests/Soporte/TransporteHaciaServidorLocal.php` (la «IP pública simulada» de la spec. Existe **solo** aquí):

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use Hefesto\RedSegura\Transporte\RespuestaCruda;
use Hefesto\RedSegura\Transporte\SolicitudFijada;
use Hefesto\RedSegura\Transporte\Transporte;
use Hefesto\RedSegura\Transporte\TransporteCurl;

/**
 * Solo para tests: la política ya validó y fijó una IP pública. Aquí la conexión se lleva a
 * 127.0.0.1:<puerto del servidor local> sin cambiar la URL, el Host ni el SNI.
 */
final class TransporteHaciaServidorLocal implements Transporte
{
    /** @var list<SolicitudFijada> */
    public array $solicitudes = [];

    public function __construct(private readonly TransporteCurl $curl = new TransporteCurl) {}

    public function enviar(SolicitudFijada $s): RespuestaCruda
    {
        $this->solicitudes[] = $s;

        return $this->curl->enviar($s->conConexionA('127.0.0.1', ServidorLocal::puerto()));
    }
}
```

Test `packages/hefesto-red-segura/tests/Transporte/TransporteCurlTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\LimitesDeRed;
use Hefesto\RedSegura\MetodoHttp;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionRechazada;
use Hefesto\RedSegura\Politica\UrlSegura;
use Hefesto\RedSegura\Secreto;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\RedSegura\Tests\Soporte\ServidorLocal;
use Hefesto\RedSegura\Tests\Soporte\ServidorTls;
use Hefesto\RedSegura\Transporte\MetodoDeTransporte;
use Hefesto\RedSegura\Transporte\SolicitudFijada;
use Hefesto\RedSegura\Transporte\TransporteCurl;

beforeAll(fn () => ServidorLocal::iniciar());
afterAll(function () {
    ServidorLocal::detener();
    ServidorTls::detener();
});

function solicitudLocal(string $ruta, MetodoDeTransporte $metodo = MetodoDeTransporte::Get, int $tope = 5 * 1024 * 1024, ?LimitesDeRed $limites = null, array $cabeceras = [], ?int $puerto = null, ?string $cuerpoJson = null, ?int $plazoMs = null, string $esquema = 'http'): SolicitudFijada
{
    // rebind.invalid no existe en DNS: si curl lo resolviera, la petición fallaría.
    return new SolicitudFijada($metodo, UrlSegura::desde($esquema.'://rebind.invalid'.$ruta), '127.0.0.1', $puerto ?? ServidorLocal::puerto(), $cabeceras, $tope, $limites ?? LimitesDeRed::porDefecto(), $plazoMs, null, $cuerpoJson === null ? null : Secreto::de($cuerpoJson));
}

it('los límites por omisión son los de la spec §9.1.5', function () {
    $l = LimitesDeRed::porDefecto();

    expect([$l->conexionMs, $l->totalMs, $l->plazoDnsMs, $l->velocidadMinimaBytesPorSegundo, $l->ventanaVelocidadSegundos, $l->topeDocumentoBytes, $l->topeMedioBytes, $l->topeCabecerasBytes, $l->maxSaltos])
        ->toBe([5000, 20000, 5000, 10240, 10, 5 * 1024 * 1024, 20 * 1024 * 1024, 65536, 5]);
    expect(fn () => new LimitesDeRed(totalMs: 0))->toThrow(InvalidArgumentException::class);
});

it('conecta a la IP fijada sin consultar el DNS (cierra el rebinding)', function () {
    $r = (new TransporteCurl)->enviar(solicitudLocal('/ok'));

    expect($r->estado)->toBe(200)
        ->and($r->cuerpo)->toBe('host=rebind.invalid')
        ->and($r->ipConectada)->toBe('127.0.0.1')
        ->and($r->cabeceras['x-prueba'])->toBe(['a', 'b']);
});

it('ignora los proxies del entorno', function () {
    $variables = ['http_proxy', 'HTTP_PROXY', 'https_proxy', 'HTTPS_PROXY', 'ALL_PROXY', 'all_proxy'];
    foreach ($variables as $v) {
        putenv($v.'=http://127.0.0.1:1');
    }

    try {
        expect((new TransporteCurl)->enviar(solicitudLocal('/ok'))->estado)->toBe(200);
    } finally {
        foreach ($variables as $v) {
            putenv($v);
        }
    }
});

it('no sigue redirecciones', function () {
    $r = (new TransporteCurl)->enviar(solicitudLocal('/redir?a='.rawurlencode('http://rebind.invalid/ok')));

    expect($r->estado)->toBe(302)
        ->and($r->cabeceras['location'])->toBe(['http://rebind.invalid/ok'])
        ->and($r->cuerpo)->not->toContain('host=');
});

it('HEAD no descarga cuerpo', function () {
    expect((new TransporteCurl)->enviar(solicitudLocal('/cuerpo?bytes=1000', MetodoDeTransporte::Head))->cuerpo)->toBe('');
});

it('PostJson envía POST con el cuerpo y el tipo pedidos', function () {
    $r = (new TransporteCurl)->enviar(solicitudLocal('/jsonrpc', MetodoDeTransporte::PostJson, cabeceras: ['Content-Type: application/json'], cuerpoJson: '{"a":1}'));

    expect(json_decode($r->cuerpo, true, 512, JSON_THROW_ON_ERROR))->toBe(['metodo' => 'POST', 'tipo' => 'application/json', 'cuerpo' => '{"a":1}'])
        ->and(MetodoDeTransporte::desde(MetodoHttp::Head))->toBe(MetodoDeTransporte::Head);
});

it('el tope del cuerpo es exacto', function () {
    expect(strlen((new TransporteCurl)->enviar(solicitudLocal('/cuerpo?bytes=1000', tope: 1000))->cuerpo))->toBe(1000)
        ->and(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/cuerpo?bytes=1000', tope: 999))))->toBe(MotivoDeRechazo::CuerpoExcedeTope);
});

it('corta la bomba gzip por bytes descomprimidos y sin inflarla en memoria', function () {
    memory_reset_peak_usage();
    $antes = memory_get_peak_usage();

    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/gz-bomba'))))->toBe(MotivoDeRechazo::CuerpoExcedeTope)
        ->and(memory_get_peak_usage() - $antes)->toBeLessThan(16 * 1024 * 1024);
});

it('brotli: con soporte corta la bomba; sin soporte la rechaza explícitamente', function () {
    memory_reset_peak_usage();
    $antes = memory_get_peak_usage();

    // Las dos ramas afirman un rechazo concreto: ninguna pasa en verde por omisión.
    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/br-bomba'))))
        ->toBe(TransporteCurl::soportaBrotli() ? MotivoDeRechazo::CuerpoExcedeTope : MotivoDeRechazo::CodificacionNoSoportada)
        ->and(memory_get_peak_usage() - $antes)->toBeLessThan(16 * 1024 * 1024);
});

it('una codificación que curl no conoce se rechaza explícitamente', function () {
    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/codificacion-desconocida'))))->toBe(MotivoDeRechazo::CodificacionNoSoportada);
});

it('corta el slowloris por velocidad mínima', function () {
    $inicio = microtime(true);
    $limites = new LimitesDeRed(totalMs: 10_000, ventanaVelocidadSegundos: 1);

    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/lento', limites: $limites))))->toBe(MotivoDeRechazo::TransferenciaLenta)
        ->and(microtime(true) - $inicio)->toBeLessThan(5.0);
});

it('corta por tiempo total aunque el servidor envíe rápido', function () {
    $inicio = microtime(true);
    $limites = new LimitesDeRed(totalMs: 1500, topeDocumentoBytes: 1 << 30);

    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/infinito', tope: 1 << 30, limites: $limites))))->toBe(MotivoDeRechazo::TiempoAgotado)
        ->and(microtime(true) - $inicio)->toBeLessThan(4.0);
});

it('el plazo restante de la operación manda sobre el total por petición', function () {
    $inicio = microtime(true);

    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/infinito', tope: 1 << 30, limites: new LimitesDeRed(topeDocumentoBytes: 1 << 30), plazoMs: 1000))))->toBe(MotivoDeRechazo::TiempoAgotado)
        ->and(microtime(true) - $inicio)->toBeLessThan(3.0);
});

it('corta las cabeceras gigantes', function () {
    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/cabeceras-gigantes'))))->toBe(MotivoDeRechazo::CabecerasExcedenTope);
});

it('https contra un servidor sin TLS es un fallo de handshake: tls_fallido', function () {
    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/ok', esquema: 'https'))))->toBe(MotivoDeRechazo::TlsFallido);
});

it('un certificado que no valida es tls_fallido', function () {
    $puerto = ServidorTls::iniciar();

    expect(Rechazo::de(fn () => (new TransporteCurl)->enviar(solicitudLocal('/ok', puerto: $puerto, esquema: 'https'))))->toBe(MotivoDeRechazo::TlsFallido);
});

it('una conexión rechazada es error_de_transporte, no TLS, y el mensaje no trae detalle de curl', function () {
    foreach (['http', 'https'] as $esquema) {
        try {
            (new TransporteCurl)->enviar(solicitudLocal('/ok', puerto: ServidorLocal::puertoCerrado(), esquema: $esquema));
            $this->fail('debió rechazar');
        } catch (PeticionRechazada $e) {
            expect($e->motivo)->toBe(MotivoDeRechazo::ErrorDeTransporte)
                ->and($e->motivo->esTransitorio())->toBeTrue()
                ->and($e->getMessage())->toBe('error_de_transporte (rebind.invalid)');
        }
    }
});

it('envía solo las cabeceras pedidas y anuncia la compresión que sabe decodificar', function () {
    $r = (new TransporteCurl)->enviar(solicitudLocal('/eco-cabeceras', cabeceras: ['User-Agent: Prueba/1', 'Accept: text/html']));
    $eco = json_decode($r->cuerpo, true, 512, JSON_THROW_ON_ERROR);

    expect($eco['user-agent'])->toBe('Prueba/1')
        ->and($eco['host'])->toBe('rebind.invalid')
        ->and($eco)->not->toHaveKeys(['cookie', 'authorization', 'proxy-authorization'])
        ->and($eco['accept-encoding'])->toContain('gzip');
});

it('la autorización viaja como cabecera aunque no esté en las cabeceras públicas', function () {
    $s = new SolicitudFijada(MetodoDeTransporte::Get, UrlSegura::desde('http://rebind.invalid/eco-cabeceras'), '127.0.0.1', ServidorLocal::puerto(), [], 1 << 20, LimitesDeRed::porDefecto(), null, Secreto::de('Basic '.base64_encode('ck:cs_secreto')));
    $eco = json_decode((new TransporteCurl)->enviar($s)->cuerpo, true, 512, JSON_THROW_ON_ERROR);

    expect($eco['authorization'])->toBe('Basic '.base64_encode('ck:cs_secreto'))
        ->and($s->cabeceras)->toBe([]);
});
```

Test `packages/hefesto-red-segura/tests/Transporte/SolicitudFijadaTest.php` (el objeto final que llega al transporte):

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\LimitesDeRed;
use Hefesto\RedSegura\Politica\UrlSegura;
use Hefesto\RedSegura\Secreto;
use Hefesto\RedSegura\Transporte\MetodoDeTransporte;
use Hefesto\RedSegura\Transporte\SolicitudFijada;

function solicitudConSecretos(): SolicitudFijada
{
    return new SolicitudFijada(MetodoDeTransporte::PostJson, UrlSegura::desde('https://ejemplo.cl/jsonrpc'), '93.184.216.34', 443, ['Content-Type: application/json'], 1024, LimitesDeRed::porDefecto(), null, Secreto::de('Basic Y2s6Y3Nfc2VjcmV0bw=='), Secreto::de('{"args":["db","u","clave-odoo-secreta"]}'));
}

it('no expone la autorización ni el cuerpo en ningún volcado', function () {
    $s = solicitudConSecretos();
    ob_start();
    var_dump($s);
    $volcados = [(string) ob_get_clean(), print_r($s, true), var_export($s, true), (string) json_encode($s), print_r((array) $s, true)];

    foreach ($volcados as $volcado) {
        expect($volcado)->not->toContain('clave-odoo-secreta')
            ->and($volcado)->not->toContain('Y2s6Y3Nfc2VjcmV0bw==');
    }
    expect(fn () => serialize($s))->toThrow(LogicException::class)
        ->and($s->cuerpoJson())->toContain('clave-odoo-secreta')
        ->and($s->cabecerasParaEnviar())->toContain('Authorization: Basic Y2s6Y3Nfc2VjcmV0bw==')
        ->and($s->conConexionA('127.0.0.1', 8080)->cuerpoJson())->toContain('clave-odoo-secreta');
});

it('valida la forma de la solicitud', function (Closure $crear) {
    expect($crear)->toThrow(InvalidArgumentException::class);
})->with([
    'authorization en las cabeceras públicas' => [fn () => new SolicitudFijada(MetodoDeTransporte::Get, UrlSegura::desde('https://ejemplo.cl/'), '93.184.216.34', 443, ['authorization: Basic x'], 1, LimitesDeRed::porDefecto())],
    'cabecera con salto de línea' => [fn () => new SolicitudFijada(MetodoDeTransporte::Get, UrlSegura::desde('https://ejemplo.cl/'), '93.184.216.34', 443, ["X-A: 1\r\nX-B: 2"], 1, LimitesDeRed::porDefecto())],
    'post sin cuerpo' => [fn () => new SolicitudFijada(MetodoDeTransporte::PostJson, UrlSegura::desde('https://ejemplo.cl/'), '93.184.216.34', 443, [], 1, LimitesDeRed::porDefecto())],
    'get con cuerpo' => [fn () => new SolicitudFijada(MetodoDeTransporte::Get, UrlSegura::desde('https://ejemplo.cl/'), '93.184.216.34', 443, [], 1, LimitesDeRed::porDefecto(), null, null, Secreto::de('{}'))],
    'plazo cero' => [fn () => new SolicitudFijada(MetodoDeTransporte::Get, UrlSegura::desde('https://ejemplo.cl/'), '93.184.216.34', 443, [], 1, LimitesDeRed::porDefecto(), 0)],
]);
```

Test `packages/hefesto-red-segura/tests/Dns/ResolvedorDnsSistemaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Dns\ResolvedorDnsSistema;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;

it('hace una sola consulta A+AAAA y devuelve solo direcciones, sin duplicados', function () {
    $consultas = [];
    $r = new ResolvedorDnsSistema(function (string $n, int $t) use (&$consultas): array {
        $consultas[] = [$n, $t];

        return [
            ['host' => $n, 'type' => 'CNAME', 'target' => 'otro.cl'],
            ['host' => $n, 'type' => 'A', 'ip' => '93.184.216.34'],
            ['host' => $n, 'type' => 'A', 'ip' => '93.184.216.34'],
            ['host' => $n, 'type' => 'AAAA', 'ipv6' => '2606:4700::1111'],
            ['host' => $n, 'type' => 'MX', 'target' => 'mx.otro.cl'],
        ];
    });

    expect($r->direcciones('ejemplo.cl'))->toBe(['93.184.216.34', '2606:4700::1111'])
        ->and($consultas)->toBe([['ejemplo.cl', DNS_A | DNS_AAAA]]);
});

it('NXDOMAIN o sin registros es lista vacía, no un fallo', function () {
    $r = new ResolvedorDnsSistema(fn (string $n, int $t): array => []);

    expect($r->direcciones('no-existe.cl'))->toBe([])
        ->and($r->txt('_hefesto-verificacion.ejemplo.cl'))->toBe([]);
});

it('un fallo del resolvedor es dns_fallo, transitorio, en direcciones y en TXT', function () {
    $r = new ResolvedorDnsSistema(fn (string $n, int $t): bool => false);

    expect(Rechazo::de(fn () => $r->direcciones('ejemplo.cl')))->toBe(MotivoDeRechazo::DnsFallo)
        ->and(Rechazo::de(fn () => $r->txt('_hefesto-verificacion.ejemplo.cl')))->toBe(MotivoDeRechazo::DnsFallo)
        ->and(MotivoDeRechazo::DnsFallo->esTransitorio())->toBeTrue()
        ->and(MotivoDeRechazo::NoResuelve->esTransitorio())->toBeFalse();
});

it('una resolución más lenta que el plazo de DNS es dns_fallo aunque traiga datos', function () {
    $reloj = 100.0;
    $r = new ResolvedorDnsSistema(function (string $n, int $t) use (&$reloj): array {
        $reloj += 6.0; // el resolvedor tardó 6 s

        return [['type' => 'A', 'ip' => '93.184.216.34']];
    }, 5000, function () use (&$reloj): float {
        return $reloj;
    });

    expect(Rechazo::de(fn () => $r->direcciones('ejemplo.cl')))->toBe(MotivoDeRechazo::DnsFallo);
});

it('concatena las cadenas de cada TXT', function () {
    $r = new ResolvedorDnsSistema(fn (string $n, int $t): array => $t === DNS_TXT
        ? [['type' => 'TXT', 'txt' => 'abcdef', 'entries' => ['abc', 'def']], ['type' => 'TXT', 'txt' => 'otro']]
        : []);

    expect($r->txt('_hefesto-verificacion.ejemplo.cl'))->toBe(['abcdef', 'otro']);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura 2 --rojo 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t2 -- php -d memory_limit=1G vendor/bin/pest tests/Transporte tests/Dns'`
- Verde: `bash $S/verificar.sh rescate-red-segura 2 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t2 -- php -d memory_limit=1G vendor/bin/pest tests/Transporte tests/Dns'` → 0 fallidos.

## Tarea 3: `ClienteHttpSeguro` (GET/HEAD, vía cerrada `postJsonRpc`, plazo total de 20 s), ritmo, README y candado

Archivos nuevos en `packages/hefesto-red-segura/`:
- `src/PeticionDeRed.php`: `final class`, con constructor **privado**.
  - Fábricas: `static get(string $url, TipoDeRecurso $tipo = TipoDeRecurso::Documento): self` y `static head(...)`.
  - Métodos inmutables:
    - `conAutorizacionBasica(string $hostPermitido, string $usuario, #[\SensitiveParameter] string $clave): self`.
      Guarda `Secreto::de('Basic '.base64_encode("$usuario:$clave"))`.
    - `conAgenteDeUsuario(string $ua): self`. Un `\r`, `\n` o `\0` → `InvalidArgumentException`. Por omisión
      `HefestoRedSegura/1`.
    - `conTopeDeCuerpo(int $bytes): self`. Admite de 1 hasta el tope del tipo; fuera de eso,
      `InvalidArgumentException`. Lo usa la reverificación (1024 bytes).
  - Getters: `url()`, `metodo()`, `tipo()`, `agenteDeUsuario()`, `topeDeCuerpo(): ?int`, `hostDeAutorizacion(): ?string`
    y `autorizacion(): ?Secreto`.
  - `__debugInfo()` redacta la autorización. `__serialize()` lanza `LogicException`.
- `src/RespuestaDeRed.php`: `final readonly class RespuestaDeRed(int $estado, array $cabeceras, string $cuerpo,
  string $urlFinal, string $ipConectada, int $saltos)`, con `cabecera(string $nombre): ?string` (el primer valor, sin
  distinguir mayúsculas).
- `src/Ritmo/Ritmo.php`: interfaz con dos métodos.
  - `esperarTurno(string $hostAscii, float $esperaMaximaSegundos): void`. Si la espera necesaria pasa de
    `$esperaMaximaSegundos`, lanza `tiempo_agotado` **sin dormir**.
  - `fijarIntervalo(string $hostAscii, float $segundos): void`.
- `src/Ritmo/SinRitmo.php`: no hace nada. Es el que usa el portal, que pide un solo archivo.
- `src/Ritmo/RitmoPorHost.php`:
  `__construct(Illuminate\Contracts\Cache\Repository $cache, ?\Closure $ahora = null, ?\Closure $dormir = null, float $intervaloBase = 0.5)`.
  - El intervalo vale `max(base, intervalo fijado)`. `fijarIntervalo` lo acota a [0.5, 10] (Crawl-delay ≤ 10 s,
    `spec:508`) y lo guarda 1 día.
  - El turno se reserva con `Repository::add`, que es atómico, sobre la clave
    `rescate-red:ritmo:{host}:{intervaloMs}:{ranura}`, con `ranura = ceil(ahora / intervalo) + i` para `i` de 0 a 999.
  - Al lograr una ranura, la espera es `ranura * intervalo - ahora`. Si es mayor que la máxima, hace `forget` de esa
    clave y lanza `tiempo_agotado`. Si es mayor que 0, duerme.
  - Si no reserva ninguna ranura → `tiempo_agotado`.
- `src/ClienteHttpSeguro.php`: `final class`.
  - Constructor:
    `__construct(ResolvedorDns $resolvedor, Transporte $transporte, RedesProhibidas $redes = new RedesProhibidas, LimitesDeRed $limites = new LimitesDeRed, Ritmo $ritmo = new SinRitmo, PoliticaDeHosts $politica = new PoliticaDeHosts, ?\Closure $reloj = null)`.
    `$reloj` devuelve segundos monotónicos: por omisión, `hrtime(true) / 1e9`.
  - Fábrica `static crear(array $redesProhibidasExtra = [], ?LimitesDeRed $limites = null, ?Ritmo $ritmo = null): self`,
    con `ResolvedorDnsSistema(plazoMs: limites->plazoDnsMs)` y `TransporteCurl`.
  - **Plazo de la operación:** al entrar a `obtener` o a `postJsonRpc` se fija `límite = reloj() + totalMs / 1000`.
    `restante()` es `límite - reloj()`. Ese plazo cubre el ritmo, el DNS y todos los saltos:
    - el ritmo recibe `esperaMaxima = restante()`;
    - después del ritmo y después del DNS, si `restante() ≤ 0` → `tiempo_agotado`, sin llamar al transporte;
    - cada `SolicitudFijada` lleva `plazoMs = max(1, (int) floor(restante() * 1000))`;
    - antes de seguir una redirección, si `restante() ≤ 0` → `tiempo_agotado`.
  - `obtener(HostsPermitidos $permitidos, PeticionDeRed $peticion): RespuestaDeRed`. Cada salto `n` sigue este orden:
    1. `UrlSegura::desde` (`n = 0`) o `$anterior->resolver($location)` (`n > 0`).
    2. Política de hosts, **antes** de resolver. Si falla, es `host_no_permitido` en `n = 0` y `redireccion_externa`
       con el host destino en `n > 0`.
    3. Autorización, solo en `n = 0`. Si no es https → `credencial_sin_https`. Si el host no es exactamente
       `normalizarHost($hostDeAutorizacion)` → `credencial_fuera_de_host`. En `n > 0` nunca se envía.
    4. `$ritmo->esperarTurno($host, restante())`.
    5. **Una** llamada a `$resolvedor->direcciones($host)`. `dns_fallo` se propaga tal cual (es transitorio). Una lista
       vacía da `no_resuelve`. Cada dirección se normaliza; si **alguna** es prohibida o no es IP → `ip_prohibida`.
       Se fija la primera IPv4 o, si no hay, la primera IPv6.
    6. `$transporte->enviar(new SolicitudFijada(...))`, con `puertoDeConexion = $url->puerto`, las cabeceras
       `User-Agent` y `Accept: */*`, y la autorización como `Secreto`. El tope es `topeDeCuerpo()` si viene; si no,
       `topeMedioBytes` para `Medio` y `topeDocumentoBytes` para lo demás.
    7. Con estado 301, 302, 303, 307 o 308 y `location`: si `n + 1 > maxSaltos` → `demasiadas_redirecciones`; si no,
       sigue el bucle. HEAD sigue como HEAD, salvo con 303, que pasa a GET.
    8. `Medio` con estado 2xx: el `content-type`, sin parámetros y en minúsculas, tiene que empezar con `image/` o
       `video/`, o ser `application/pdf`. Si no → `tipo_de_medio_no_permitido`.
    9. Devuelve `RespuestaDeRed` con `urlFinal = (string) $url` y `saltos = n`.
  - La vía cerrada de Odoo:
    `postJsonRpc(HostsPermitidos $permitidos, string $urlBase, string $ruta, array $cuerpo, array $rutasPermitidas, string $agenteDeUsuario = 'HefestoRedSegura/1'): RespuestaDeRed`,
    con `const RUTAS_JSON_RPC = ['/jsonrpc', '/web/dataset/call_kw']`. Orden:
    1. `$rutasPermitidas` vacía, o con algo fuera de `RUTAS_JSON_RPC` → `InvalidArgumentException` (es un error del
       llamador).
    2. `$ruta` que no está, con igualdad exacta, en `$rutasPermitidas` → `ruta_no_permitida`.
    3. `UrlSegura::desde($urlBase)` tiene que ser https (si no, `credencial_sin_https`, porque en Odoo la clave viaja en
       el cuerpo) y su `rutaYConsulta` tiene que ser `/` (si no, `ruta_no_permitida`).
    4. Política de hosts (`Documento`) → `host_no_permitido`.
    5. `json_encode(JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE)`, guardado en un `Secreto`.
       Más de 65 536 bytes → `cuerpo_de_peticion_excede_tope`.
    6. Ritmo, plazo, una resolución y el chequeo de IP, iguales que en `obtener`.
    7. `enviar` con `PostJson`, las cabeceras `User-Agent`, `Accept: application/json` y
       `Content-Type: application/json`, y el tope `topeDocumentoBytes`.
    8. Una respuesta 3xx → `respuesta_inesperada`: no se sigue ninguna redirección.
    El paquete **no** mira el contenido del cuerpo. La lista cerrada de métodos y modelos la impone quien llama (la
    parte B, en `ClienteDeOrigen`). El cuerpo nunca aparece en una excepción ni en un log.
- `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` §9.1.6 (línea 503): después de
  «…doblemente acotada: por el permiso que le dio el cliente y por el código.» se agrega este párrafo, tal cual:
  «**Excepción cerrada para Odoo [DA, 29-nov]:** `ClienteHttpSeguro::postJsonRpc` envía `POST` solo por https, solo a
  `/jsonrpc` o `/web/dataset/call_kw` (lista que declara el llamador y valida el paquete), con
  `Content-Type: application/json`, un cuerpo de 64 KiB como máximo, sin redirecciones y con la misma IP fijada y los
  mismos topes. GET y HEAD siguen siendo los únicos métodos genéricos. El motor, en `ClienteDeOrigen`, arma el cuerpo
  por su cuenta y solo admite `common.authenticate` (validar la clave) y `object.execute_kw` con `search_read`,
  `fields_get` o `read` sobre los modelos de §10.2; cualquier otra operación se rechaza antes de enviar.»
- `README.md`. Sin emojis. Contiene:
  - la API pública estable: `ClienteHttpSeguro::crear`/`obtener`/`postJsonRpc` con sus reglas, `HostsPermitidos`,
    `PeticionDeRed`, `RespuestaDeRed`, `LimitesDeRed` con sus valores por omisión, `Secreto`, `MotivoDeRechazo` con la
    tabla de códigos y `esTransitorio`, `Ritmo`, `Desafio`, `VerificadorDeDominio` y `ListaDeSufijos` (Tarea 4);
  - qué garantiza: las reglas de §9.1, citando la spec;
  - qué **no** garantiza: no reemplaza a nftables, no lee `robots.txt`, no lleva presupuestos por cliente, no valida
    métodos de Odoo y no puede interrumpir `dns_get_record` (el plazo real del DNS es `resolv.conf`);
  - un ejemplo de 10 líneas para el portal, con `VerificadorDeDominio::porArchivo`;
  - una sección «Pruebas»: `TransporteHaciaServidorLocal`, `ServidorLocal` y `ServidorTls` viven en `tests/Soporte` y
    no se autocargan en producción.

Archivos de soporte nuevos (tal cual):

`tests/Soporte/ResolvedorFalso.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use Closure;
use Hefesto\RedSegura\Dns\ResolvedorDns;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionRechazada;

final class ResolvedorFalso implements ResolvedorDns
{
    public const FALLO = 'fallo';

    /** @var array<string, int> */
    public array $llamadas = [];

    /**
     * @param  array<string, list<list<string>|string|Closure(): list<string>>>  $direcciones  host => respuestas
     *         sucesivas (la última se repite). self::FALLO simula un fallo del resolvedor; un Closure, una consulta
     *         que hace algo antes de responder (por ejemplo, adelantar un reloj falso).
     * @param  array<string, list<string>|string>  $txt  nombre => registros, o self::FALLO
     */
    public function __construct(private array $direcciones = [], private readonly array $txt = []) {}

    public function direcciones(string $hostAscii): array
    {
        $this->llamadas[$hostAscii] = ($this->llamadas[$hostAscii] ?? 0) + 1;
        $cola = $this->direcciones[$hostAscii] ?? [[]];
        $respuesta = count($cola) > 1 ? array_shift($cola) : $cola[0];
        $this->direcciones[$hostAscii] = $cola;

        if ($respuesta === self::FALLO) {
            throw new PeticionRechazada(MotivoDeRechazo::DnsFallo, $hostAscii);
        }

        return $respuesta instanceof Closure ? $respuesta() : $respuesta;
    }

    public function txt(string $nombreAscii): array
    {
        $respuesta = $this->txt[$nombreAscii] ?? [];
        if ($respuesta === self::FALLO) {
            throw new PeticionRechazada(MotivoDeRechazo::DnsFallo, $nombreAscii);
        }

        return $respuesta;
    }
}
```

`tests/Soporte/TransporteFalso.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use Closure;
use Hefesto\RedSegura\Transporte\RespuestaCruda;
use Hefesto\RedSegura\Transporte\SolicitudFijada;
use Hefesto\RedSegura\Transporte\Transporte;

final class TransporteFalso implements Transporte
{
    /** @var list<SolicitudFijada> */
    public array $solicitudes = [];

    /** @var array<string, RespuestaCruda|Closure(SolicitudFijada): RespuestaCruda> */
    private array $respuestas = [];

    public function responder(string $url, RespuestaCruda|Closure $respuesta): self
    {
        $this->respuestas[$url] = $respuesta;

        return $this;
    }

    public static function html(string $cuerpo = 'ok', int $estado = 200, array $cabeceras = []): RespuestaCruda
    {
        return new RespuestaCruda($estado, $cabeceras + ['content-type' => ['text/html']], $cuerpo, '93.184.216.34');
    }

    public static function redireccion(string $location, int $estado = 302): RespuestaCruda
    {
        return new RespuestaCruda($estado, ['location' => [$location]], '', '93.184.216.34');
    }

    /** @return list<string> lo que de verdad sale por la red, con la autorización */
    public function cabecerasDe(int $i): array
    {
        return $this->solicitudes[$i]->cabecerasParaEnviar();
    }

    public function enviar(SolicitudFijada $s): RespuestaCruda
    {
        $this->solicitudes[] = $s;
        $r = $this->respuestas[(string) $s->url] ?? self::html();

        return $r instanceof Closure ? $r($s) : $r;
    }
}
```

`tests/Soporte/RitmoQueAnota.php`:

```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use Hefesto\RedSegura\Ritmo\Ritmo;

final class RitmoQueAnota implements Ritmo
{
    /** @var list<string> */
    public array $turnos = [];

    /** @var list<float> */
    public array $esperasMaximas = [];

    public function esperarTurno(string $hostAscii, float $esperaMaximaSegundos): void
    {
        $this->turnos[] = $hostAscii;
        $this->esperasMaximas[] = $esperaMaximaSegundos;
    }

    public function fijarIntervalo(string $hostAscii, float $segundos): void {}
}
```

Test `packages/hefesto-red-segura/tests/ClienteHttpSeguroTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\HostsPermitidos;
use Hefesto\RedSegura\LimitesDeRed;
use Hefesto\RedSegura\MetodoHttp;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionDeRed;
use Hefesto\RedSegura\PeticionRechazada;
use Hefesto\RedSegura\Politica\RedesProhibidas;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\RedSegura\Tests\Soporte\ResolvedorFalso;
use Hefesto\RedSegura\Tests\Soporte\RitmoQueAnota;
use Hefesto\RedSegura\Tests\Soporte\ServidorLocal;
use Hefesto\RedSegura\Tests\Soporte\TransporteFalso;
use Hefesto\RedSegura\Tests\Soporte\TransporteHaciaServidorLocal;
use Hefesto\RedSegura\TipoDeRecurso;
use Hefesto\RedSegura\Transporte\MetodoDeTransporte;
use Hefesto\RedSegura\Transporte\RespuestaCruda;

const RRS_PUBLICA = '93.184.216.34';

function permitidos(): HostsPermitidos
{
    return new HostsPermitidos(['ejemplo.cl', 'www.ejemplo.cl', 'tienda.ejemplo.cl'], ['cdn.otro.com']);
}

function resolvedorPublico(array $extra = []): ResolvedorFalso
{
    return new ResolvedorFalso($extra + [
        'ejemplo.cl' => [[RRS_PUBLICA]], 'www.ejemplo.cl' => [[RRS_PUBLICA]], 'tienda.ejemplo.cl' => [[RRS_PUBLICA]], 'cdn.otro.com' => [[RRS_PUBLICA]],
    ]);
}

it('solo existen GET y HEAD y no hay forma de construir otro método', function () {
    expect(array_map(static fn (MetodoHttp $m): string => $m->value, MetodoHttp::cases()))->toBe(['GET', 'HEAD'])
        ->and(MetodoHttp::tryFrom('POST'))->toBeNull()
        ->and((new ReflectionClass(PeticionDeRed::class))->getConstructor()?->isPrivate())->toBeTrue();
});

it('rechaza antes de resolver lo que la política no admite', function (string $url, MotivoDeRechazo $motivo) {
    $r = resolvedorPublico();
    $t = new TransporteFalso;

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro($r, $t))->obtener(permitidos(), PeticionDeRed::get($url))))->toBe($motivo)
        ->and($r->llamadas)->toBe([])
        ->and($t->solicitudes)->toBe([]);
})->with([
    ['https://evil.com/', MotivoDeRechazo::HostNoPermitido],
    ['https://otro.ejemplo.cl/', MotivoDeRechazo::HostNoPermitido],
    ['https://еjemplo.cl/', MotivoDeRechazo::HostNoPermitido],
    ['https://cdn.otro.com/pagina', MotivoDeRechazo::HostNoPermitido],
    ['http://127.0.0.1/', MotivoDeRechazo::IpLiteral],
    ['http://2130706433/', MotivoDeRechazo::IpLiteral],
    ['https://u:p@ejemplo.cl/', MotivoDeRechazo::CredencialesEnUrl],
    ['https://ejemplo.cl:8443/', MotivoDeRechazo::PuertoNoPermitido],
    ['gopher://ejemplo.cl/', MotivoDeRechazo::EsquemaNoPermitido],
]);

it('resuelve una sola vez por salto y conecta a la IP validada (DNS rebinding)', function () {
    $r = new ResolvedorFalso(['ejemplo.cl' => [[RRS_PUBLICA], ['127.0.0.1']]]);
    $t = new TransporteFalso;
    $cliente = new ClienteHttpSeguro($r, $t);

    $respuesta = $cliente->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'));

    expect($respuesta->estado)->toBe(200)
        ->and($r->llamadas['ejemplo.cl'])->toBe(1)
        ->and($t->solicitudes[0]->ip)->toBe(RRS_PUBLICA)
        ->and($t->solicitudes[0]->puertoDeConexion)->toBe(443)
        ->and((string) $t->solicitudes[0]->url)->toBe('https://ejemplo.cl/');

    // El atacante cambia el DNS: la siguiente petición vuelve a resolver y se corta antes de conectar.
    expect(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))->toBe(MotivoDeRechazo::IpProhibida)
        ->and($t->solicitudes)->toHaveCount(1);
});

it('rechaza el host si alguna de sus direcciones es prohibida', function (array $direcciones) {
    $t = new TransporteFalso;

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [$direcciones]]), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))
        ->toBe(MotivoDeRechazo::IpProhibida)
        ->and($t->solicitudes)->toBe([]);
})->with([
    'mezcla' => [[RRS_PUBLICA, '10.0.0.5']],
    'metadatos' => [['169.254.169.254']],
    'metadatos ipv6' => [['fd00:ec2::254']],
    'mapeada' => [['::ffff:127.0.0.1']],
    'nat64' => [['64:ff9b::a9fe:a9fe']],
    'cero' => [['0.0.0.0']],
    'loopback v6' => [['::1']],
    'ula' => [['fc00::1']],
    'cgnat' => [['100.100.100.200']],
    'basura' => [['no-es-ip']],
]);

it('un host sin direcciones no resuelve', function () {
    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [[]]]), new TransporteFalso))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))
        ->toBe(MotivoDeRechazo::NoResuelve);
});

it('la mapeada pública se fija como IPv4 y se prefiere IPv4 sobre IPv6', function () {
    $t = new TransporteFalso;
    (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [['::ffff:93.184.216.34']], 'www.ejemplo.cl' => [['2606:4700::1111', '1.1.1.1']]]), $t))
        ->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'));
    (new ClienteHttpSeguro(resolvedorPublico(['www.ejemplo.cl' => [['2606:4700::1111', '1.1.1.1']]]), $t))
        ->obtener(permitidos(), PeticionDeRed::get('https://www.ejemplo.cl/'));

    expect($t->solicitudes[0]->ip)->toBe(RRS_PUBLICA)->and($t->solicitudes[1]->ip)->toBe('1.1.1.1');
});

it('aplica las redes prohibidas de configuración', function () {
    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), new TransporteFalso, new RedesProhibidas(['93.184.0.0/16'])))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))
        ->toBe(MotivoDeRechazo::IpProhibida);
});

it('sigue redirecciones a mano y revalida y resuelve en cada salto', function () {
    $r = resolvedorPublico();
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/a', TransporteFalso::redireccion('/b', 301));
    $ritmo = new RitmoQueAnota;

    $respuesta = (new ClienteHttpSeguro($r, $t, ritmo: $ritmo))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/a'));

    expect($respuesta->estado)->toBe(200)
        ->and($respuesta->urlFinal)->toBe('https://ejemplo.cl/b')
        ->and($respuesta->saltos)->toBe(1)
        ->and($r->llamadas['ejemplo.cl'])->toBe(2)
        ->and($ritmo->turnos)->toBe(['ejemplo.cl', 'ejemplo.cl']);
});

it('corta la redirección a una IP privada, literal o por DNS', function (string $location, MotivoDeRechazo $motivo) {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/', TransporteFalso::redireccion($location));

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['www.ejemplo.cl' => [['10.0.0.7']]]), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))
        ->toBe($motivo)
        ->and($t->solicitudes)->toHaveCount(1);
})->with([
    ['http://169.254.169.254/latest/meta-data/', MotivoDeRechazo::IpLiteral],
    ['http://[::ffff:127.0.0.1]/', MotivoDeRechazo::IpLiteral],
    ['https://www.ejemplo.cl/', MotivoDeRechazo::IpProhibida],
    ['https://ejemplo.cl:8080/', MotivoDeRechazo::PuertoNoPermitido],
]);

it('corta la redirección a otro host y nombra el destino', function (string $location, string $host) {
    $r = resolvedorPublico();
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/', TransporteFalso::redireccion($location));

    try {
        (new ClienteHttpSeguro($r, $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'));
        $this->fail('debió rechazar');
    } catch (PeticionRechazada $e) {
        expect($e->motivo)->toBe(MotivoDeRechazo::RedireccionExterna)
            ->and($e->host)->toBe($host)
            ->and($e->getMessage())->not->toContain('token')
            ->and($r->llamadas)->not->toHaveKey($host);
    }
})->with([
    ['https://evil.com/?token=abc', 'evil.com'],
    ['https://otro.ejemplo.cl/', 'otro.ejemplo.cl'],
    ['//evil.com/x', 'evil.com'],
]);

it('permite de http a https en el mismo host', function () {
    $t = (new TransporteFalso)->responder('http://ejemplo.cl/', TransporteFalso::redireccion('https://ejemplo.cl/', 301));

    $respuesta = (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('http://ejemplo.cl/'));

    expect($respuesta->urlFinal)->toBe('https://ejemplo.cl/')
        ->and($t->solicitudes[0]->puertoDeConexion)->toBe(80)
        ->and($t->solicitudes[1]->puertoDeConexion)->toBe(443);
});

it('sigue como máximo 5 saltos', function () {
    $t = new TransporteFalso;
    for ($i = 0; $i <= 6; $i++) {
        $t->responder('https://ejemplo.cl/r'.$i, TransporteFalso::redireccion('/r'.($i + 1)));
    }

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/r0'))))
        ->toBe(MotivoDeRechazo::DemasiadasRedirecciones)
        ->and($t->solicitudes)->toHaveCount(6);
});

it('HEAD sigue como HEAD salvo con 303', function () {
    $t = (new TransporteFalso)
        ->responder('https://ejemplo.cl/a', TransporteFalso::redireccion('/b', 301))
        ->responder('https://ejemplo.cl/b', TransporteFalso::redireccion('/c', 303));

    (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::head('https://ejemplo.cl/a'));

    expect(array_map(static fn ($s) => $s->metodo, $t->solicitudes))->toBe([MetodoDeTransporte::Head, MetodoDeTransporte::Head, MetodoDeTransporte::Get]);
});

it('la autorización va solo por https y solo al host declarado', function () {
    $t = new TransporteFalso;
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);

    expect(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('http://ejemplo.cl/wp-json/')->conAutorizacionBasica('ejemplo.cl', 'ck', 'cs_secreto'))))
        ->toBe(MotivoDeRechazo::CredencialSinHttps)
        ->and(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('https://www.ejemplo.cl/wp-json/')->conAutorizacionBasica('ejemplo.cl', 'ck', 'cs_secreto'))))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('https://cdn.otro.com/a.png', TipoDeRecurso::Medio)->conAutorizacionBasica('ejemplo.cl', 'ck', 'cs_secreto'))))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and($t->solicitudes)->toBe([]);

    $cliente->obtener(permitidos(), PeticionDeRed::get('https://tienda.ejemplo.cl/wp-json/')->conAutorizacionBasica('Tienda.Ejemplo.cl', 'ck', 'cs_secreto'));

    expect($t->cabecerasDe(0))->toContain('Authorization: Basic '.base64_encode('ck:cs_secreto'));
});

it('la autorización no sobrevive a una redirección, ni al mismo host', function () {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/wp-json/wc/v3/products', TransporteFalso::redireccion('/otra'));

    (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/wp-json/wc/v3/products')->conAutorizacionBasica('ejemplo.cl', 'ck', 'cs_secreto'));

    expect(implode("\n", $t->cabecerasDe(0)))->toContain('Authorization: Basic')
        ->and(implode("\n", $t->cabecerasDe(1)))->not->toContain('Authorization');
});

it('ni la petición ni la solicitud final que recibe el transporte muestran la autorización', function () {
    $t = new TransporteFalso;
    $p = PeticionDeRed::get('https://ejemplo.cl/')->conAutorizacionBasica('ejemplo.cl', 'ck', 'cs_secreto');
    (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), $p);
    $final = $t->solicitudes[0];
    $basic = base64_encode('ck:cs_secreto');

    foreach ([$p, $final] as $objeto) {
        ob_start();
        var_dump($objeto);
        $volcados = [(string) ob_get_clean(), print_r($objeto, true), var_export($objeto, true), (string) json_encode($objeto), print_r((array) $objeto, true)];
        foreach ($volcados as $volcado) {
            expect($volcado)->not->toContain('cs_secreto')->and($volcado)->not->toContain($basic);
        }
        expect(fn () => serialize($objeto))->toThrow(LogicException::class);
    }
    expect($final->cabeceras)->not->toContain('Authorization: Basic '.$basic)
        ->and($final->cabecerasParaEnviar())->toContain('Authorization: Basic '.$basic);
});

it('el cuerpo de postJsonRpc tampoco aparece al volcar la solicitud final', function () {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/jsonrpc', new RespuestaCruda(200, ['content-type' => ['application/json']], '{"result":1}', RRS_PUBLICA));
    (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'https://ejemplo.cl', '/jsonrpc', ['params' => ['args' => ['db', 'u', 'clave-odoo-secreta']]], ['/jsonrpc']);
    $final = $t->solicitudes[0];
    ob_start();
    var_dump($final);

    foreach ([(string) ob_get_clean(), print_r($final, true), var_export($final, true), (string) json_encode($final)] as $volcado) {
        expect($volcado)->not->toContain('clave-odoo-secreta');
    }
    expect(fn () => serialize($final))->toThrow(LogicException::class);
});

it('un fallo del resolvedor se propaga como dns_fallo transitorio, distinto de no_resuelve', function () {
    $t = new TransporteFalso;

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [ResolvedorFalso::FALLO]]), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))->toBe(MotivoDeRechazo::DnsFallo)
        ->and(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [[]]]), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))->toBe(MotivoDeRechazo::NoResuelve)
        ->and($t->solicitudes)->toBe([]);
});

it('un DNS lento que se come el plazo total corta antes de conectar', function () {
    $reloj = 1000.0;
    $r = resolvedorPublico(['ejemplo.cl' => [function () use (&$reloj): array {
        $reloj += 21.0;

        return [RRS_PUBLICA];
    }]]);
    $t = new TransporteFalso;

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro($r, $t, reloj: function () use (&$reloj): float {
        return $reloj;
    }))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))->toBe(MotivoDeRechazo::TiempoAgotado)
        ->and($t->solicitudes)->toBe([]);
});

it('el ritmo recibe lo que queda del plazo y el transporte el plazo restante de cada salto', function () {
    $reloj = 1000.0;
    $ritmo = new RitmoQueAnota;
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/a', function () use (&$reloj) {
        $reloj += 8.0; // el primer salto tardó 8 s

        return TransporteFalso::redireccion('/b');
    });

    (new ClienteHttpSeguro(resolvedorPublico(), $t, ritmo: $ritmo, reloj: function () use (&$reloj): float {
        return $reloj;
    }))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/a'));

    expect($t->solicitudes[0]->plazoMs)->toBe(20000)
        ->and($t->solicitudes[1]->plazoMs)->toBe(12000)
        ->and($ritmo->esperasMaximas[0])->toEqualWithDelta(20.0, 1e-9)
        ->and($ritmo->esperasMaximas[1])->toEqualWithDelta(12.0, 1e-9);
});

it('si el plazo se acaba entre saltos no se sigue la redirección', function () {
    $reloj = 1000.0;
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/a', function () use (&$reloj) {
        $reloj += 20.5;

        return TransporteFalso::redireccion('/b');
    });

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t, reloj: function () use (&$reloj): float {
        return $reloj;
    }))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/a'))))->toBe(MotivoDeRechazo::TiempoAgotado)
        ->and($t->solicitudes)->toHaveCount(1);
});

it('conTopeDeCuerpo baja el tope de la solicitud y no admite subirlo', function () {
    $t = new TransporteFalso;
    (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/')->conTopeDeCuerpo(1024));

    expect($t->solicitudes[0]->topeCuerpoBytes)->toBe(1024)
        ->and(fn () => PeticionDeRed::get('https://ejemplo.cl/')->conTopeDeCuerpo(0))->toThrow(InvalidArgumentException::class)
        ->and(fn () => PeticionDeRed::get('https://ejemplo.cl/')->conTopeDeCuerpo(5 * 1024 * 1024 + 1))->toThrow(InvalidArgumentException::class);
});

it('envía el User-Agent pedido y rechaza saltos de línea en él', function () {
    $t = new TransporteFalso;
    (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/')->conAgenteDeUsuario('HefestoRescate/1 (+https://hefesto-studio.cl/rescate; rescate=000abcde)'));

    expect($t->cabecerasDe(0))->toContain('User-Agent: HefestoRescate/1 (+https://hefesto-studio.cl/rescate; rescate=000abcde)')
        ->and(fn () => PeticionDeRed::get('https://ejemplo.cl/')->conAgenteDeUsuario("x\r\nX-Inyectada: 1"))->toThrow(InvalidArgumentException::class);
});

it('los medios solo aceptan imagen, video o PDF, y usan su propio tope', function (string $tipo, ?MotivoDeRechazo $motivo) {
    $t = (new TransporteFalso)->responder('https://cdn.otro.com/m', new RespuestaCruda(200, ['content-type' => [$tipo]], 'x', RRS_PUBLICA));

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://cdn.otro.com/m', TipoDeRecurso::Medio))))->toBe($motivo)
        ->and($t->solicitudes[0]->topeCuerpoBytes)->toBe(LimitesDeRed::porDefecto()->topeMedioBytes);
})->with([
    ['image/png', null],
    ['IMAGE/JPEG; charset=binary', null],
    ['video/mp4', null],
    ['application/pdf', null],
    ['text/html', MotivoDeRechazo::TipoDeMedioNoPermitido],
    ['application/octet-stream', MotivoDeRechazo::TipoDeMedioNoPermitido],
]);

it('los documentos usan el tope de 5 MiB', function () {
    $t = new TransporteFalso;
    (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'));

    expect($t->solicitudes[0]->topeCuerpoBytes)->toBe(5 * 1024 * 1024);
});

it('propaga el rechazo del transporte', function () {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/', fn () => throw new PeticionRechazada(MotivoDeRechazo::TiempoAgotado, 'ejemplo.cl'));

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/'))))->toBe(MotivoDeRechazo::TiempoAgotado);
});

it('postJsonRpc solo admite las rutas declaradas, y el llamador solo puede declarar las de Odoo', function () {
    $t = new TransporteFalso;
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);
    $post = fn (string $base, string $ruta, array $rutas = ['/jsonrpc']) => $cliente->postJsonRpc(permitidos(), $base, $ruta, ['jsonrpc' => '2.0'], $rutas);

    expect(Rechazo::de(fn () => $post('https://ejemplo.cl', '/web/dataset/call_kw')))->toBe(MotivoDeRechazo::RutaNoPermitida)
        ->and(Rechazo::de(fn () => $post('https://ejemplo.cl', '/jsonrpc?x=1')))->toBe(MotivoDeRechazo::RutaNoPermitida)
        ->and(Rechazo::de(fn () => $post('https://ejemplo.cl', '/web/session/authenticate')))->toBe(MotivoDeRechazo::RutaNoPermitida)
        ->and(Rechazo::de(fn () => $post('https://ejemplo.cl', '/xmlrpc/2/object')))->toBe(MotivoDeRechazo::RutaNoPermitida)
        ->and(Rechazo::de(fn () => $post('https://ejemplo.cl/otra', '/jsonrpc')))->toBe(MotivoDeRechazo::RutaNoPermitida)
        ->and(Rechazo::de(fn () => $post('http://ejemplo.cl', '/jsonrpc')))->toBe(MotivoDeRechazo::CredencialSinHttps)
        ->and(Rechazo::de(fn () => $post('https://evil.com', '/jsonrpc')))->toBe(MotivoDeRechazo::HostNoPermitido)
        ->and(fn () => $post('https://ejemplo.cl', '/jsonrpc', []))->toThrow(InvalidArgumentException::class)
        ->and(fn () => $post('https://ejemplo.cl', '/jsonrpc', ['/jsonrpc', '/web/session/authenticate']))->toThrow(InvalidArgumentException::class)
        ->and($t->solicitudes)->toBe([]);
});

it('postJsonRpc envía JSON por POST a la IP fijada, sin seguir redirecciones', function () {
    $t = (new TransporteFalso)
        ->responder('https://ejemplo.cl/jsonrpc', new RespuestaCruda(200, ['content-type' => ['application/json']], '{"result":1}', RRS_PUBLICA))
        ->responder('https://www.ejemplo.cl/web/dataset/call_kw', TransporteFalso::redireccion('https://www.ejemplo.cl/web/login'));
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);

    $r = $cliente->postJsonRpc(permitidos(), 'https://ejemplo.cl', '/jsonrpc', ['jsonrpc' => '2.0', 'params' => ['a' => 'ñ/x']], ['/jsonrpc']);

    expect($r->cuerpo)->toBe('{"result":1}')
        ->and($t->solicitudes[0]->metodo)->toBe(MetodoDeTransporte::PostJson)
        ->and($t->solicitudes[0]->ip)->toBe(RRS_PUBLICA)
        ->and($t->solicitudes[0]->cuerpoJson())->toBe('{"jsonrpc":"2.0","params":{"a":"ñ/x"}}')
        ->and($t->cabecerasDe(0))->toContain('Content-Type: application/json')
        ->and(Rechazo::de(fn () => $cliente->postJsonRpc(permitidos(), 'https://www.ejemplo.cl', '/web/dataset/call_kw', [], ['/jsonrpc', '/web/dataset/call_kw'])))->toBe(MotivoDeRechazo::RespuestaInesperada)
        ->and($t->solicitudes)->toHaveCount(2);
});

it('postJsonRpc corta el cuerpo de más de 64 KiB y aplica las mismas reglas de IP', function () {
    $t = new TransporteFalso;

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'https://ejemplo.cl', '/jsonrpc', ['x' => str_repeat('a', 65536)], ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::CuerpoDePeticionExcedeTope)
        ->and(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [['169.254.169.254']]]), $t))->postJsonRpc(permitidos(), 'https://ejemplo.cl', '/jsonrpc', [], ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::IpProhibida)
        ->and($t->solicitudes)->toBe([]);
});

it('el rechazo de postJsonRpc no filtra el cuerpo', function () {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/jsonrpc', TransporteFalso::redireccion('/x'));

    try {
        (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'https://ejemplo.cl', '/jsonrpc', ['params' => ['args' => ['db', 'u', 'clave-odoo-secreta']]], ['/jsonrpc']);
        $this->fail('debió rechazar');
    } catch (PeticionRechazada $e) {
        expect($e->getMessage())->not->toContain('clave-odoo-secreta');
    }
});

it('de punta a punta con curl real: redirección local revalidada y bomba cortada', function () {
    ServidorLocal::iniciar();

    try {
        $t = new TransporteHaciaServidorLocal;
        $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);

        $r = $cliente->obtener(permitidos(), PeticionDeRed::get('http://ejemplo.cl/redir?a='.rawurlencode('http://www.ejemplo.cl/ok')));
        expect($r->cuerpo)->toBe('host=www.ejemplo.cl')->and($r->saltos)->toBe(1)->and($t->solicitudes[1]->ip)->toBe(RRS_PUBLICA);

        expect(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('http://ejemplo.cl/redir?a='.rawurlencode('http://127.0.0.1/ok')))))->toBe(MotivoDeRechazo::IpLiteral)
            ->and(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('http://ejemplo.cl/gz-bomba'))))->toBe(MotivoDeRechazo::CuerpoExcedeTope);
    } finally {
        ServidorLocal::detener();
    }
});
```

Test `packages/hefesto-red-segura/tests/Ritmo/RitmoPorHostTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Ritmo\RitmoPorHost;
use Illuminate\Cache\ArrayStore;
use Illuminate\Cache\Repository;

function ritmo(float $ahora, array &$sueños): RitmoPorHost
{
    return new RitmoPorHost(new Repository(new ArrayStore), fn (): float => $ahora, function (float $s) use (&$sueños): void {
        $sueños[] = $s;
    });
}

it('reparte las peticiones a 2 por segundo por host', function () {
    $sueños = [];
    $r = ritmo(10.2, $sueños);

    $r->esperarTurno('a.cl', 60.0);
    $r->esperarTurno('a.cl', 60.0);
    $r->esperarTurno('a.cl', 60.0);
    $r->esperarTurno('b.cl', 60.0);

    expect($sueños)->toHaveCount(4)
        ->and($sueños[0])->toEqualWithDelta(0.3, 1e-9)
        ->and($sueños[1])->toEqualWithDelta(0.8, 1e-9)
        ->and($sueños[2])->toEqualWithDelta(1.3, 1e-9)
        ->and($sueños[3])->toEqualWithDelta(0.3, 1e-9);
});

it('respeta Crawl-delay hasta 10 s y nunca baja de 0,5 s', function () {
    $sueños = [];
    $r = ritmo(10.0, $sueños);

    $r->fijarIntervalo('a.cl', 3.0);
    $r->esperarTurno('a.cl', 60.0);
    $r->fijarIntervalo('b.cl', 25.0);
    $r->esperarTurno('b.cl', 60.0);
    $r->fijarIntervalo('c.cl', 0.1);
    $r->esperarTurno('c.cl', 60.0);
    $r->esperarTurno('c.cl', 60.0);

    // a.cl: ranura ceil(10/3)=4, hora 12 → duerme 2.0. b.cl: intervalo acotado a 10, ranura 1, hora 10 → no duerme.
    // c.cl: intervalo acotado a 0,5; la primera cae en la hora 10 (no duerme) y la segunda en 10,5 → duerme 0,5.
    expect($sueños)->toHaveCount(2)
        ->and($sueños[0])->toEqualWithDelta(2.0, 1e-9)
        ->and($sueños[1])->toEqualWithDelta(0.5, 1e-9);
});
```

Y este, al final del mismo archivo:

```php
it('si la espera necesaria pasa de la máxima, corta sin dormir y libera la ranura', function () {
    $sueños = [];
    $r = ritmo(10.0, $sueños);
    $r->fijarIntervalo('a.cl', 10.0);
    $r->esperarTurno('a.cl', 60.0); // ranura 1, hora 10: no duerme

    expect(Hefesto\RedSegura\Tests\Soporte\Rechazo::de(fn () => $r->esperarTurno('a.cl', 5.0)))->toBe(Hefesto\RedSegura\MotivoDeRechazo::TiempoAgotado)
        ->and($sueños)->toBe([]);

    $r->esperarTurno('a.cl', 60.0); // la ranura liberada se vuelve a ofrecer: hora 20, duerme 10

    expect($sueños)->toHaveCount(1)->and($sueños[0])->toEqualWithDelta(10.0, 1e-9);
});
```

`RitmoPorHost` llama a `dormir` solo cuando la espera es > 0.

Test `packages/hefesto-red-segura/tests/SalidaUnicaTest.php` (el candado del paquete). Usa `EscanerDeSalidas`, que se
crea en esta tarea (descrito más abajo) y que la parte B reutiliza desde `hefesto-rescate`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Tests\Soporte\EscanerDeSalidas;

it('solo TransporteCurl habla con la red', function () {
    // ListaDeSufijos (Tarea 4) lee solo su archivo fijo de resources/psl.
    expect(EscanerDeSalidas::violaciones(dirname(__DIR__).'/src', ['curl' => ['Transporte/TransporteCurl.php'], 'archivos' => ['Psl/ListaDeSufijos.php']]))->toBe([]);
});

it('el escáner detecta cada salida prohibida plantada', function () {
    $violaciones = EscanerDeSalidas::violacionesEnTexto((string) file_get_contents(__DIR__.'/Fixtures/salidas-prohibidas.php.txt'), 'plantado.php', ['curl' => [], 'archivos' => []]);

    expect($violaciones)->toBe([
        'plantado.php:5 curl_init', 'plantado.php:6 curl_exec', 'plantado.php:7 Http::',
        'plantado.php:8 GuzzleHttp', 'plantado.php:9 file_get_contents', 'plantado.php:10 fopen',
        'plantado.php:11 fsockopen', 'plantado.php:12 stream_socket_client', 'plantado.php:13 get_headers',
        'plantado.php:14 simplexml_load_file', 'plantado.php:15 SplFileObject', 'plantado.php:16 DOMDocument',
        'plantado.php:17 createFromFile', 'plantado.php:18 getimagesize', 'plantado.php:19 shell_exec',
        'plantado.php:20 proc_open', 'plantado.php:21 Symfony\\Component\\HttpClient',
        'plantado.php:22 stream_context_create', 'plantado.php:23 copy', 'plantado.php:24 hash_file',
    ]);
});
```

`tests/Fixtures/salidas-prohibidas.php.txt` (extensión `.txt` a propósito: así ningún escáner lo toma por código):

```text
<?php
namespace Plantado;
final class X { public function f(string $u): void
{
    \curl_init($u);
    curl_exec($h);
    Http::get($u);
    $c = new \GuzzleHttp\Client();
    file_get_contents($u);
    fopen($u, 'r');
    fsockopen('h', 80);
    stream_socket_client('tcp://h:80');
    get_headers($u);
    simplexml_load_file($u);
    new \SplFileObject($u);
    new \DOMDocument();
    \Dom\HTMLDocument::createFromFile($u);
    getimagesize($u);
    shell_exec('curl '.$u);
    proc_open(['curl', $u], [], $p);
    $s = new \Symfony\Component\HttpClient\HttpClient();
    stream_context_create([]);
    copy($u, '/x');
    hash_file('sha256', $u);
}}
```

`tests/Soporte/EscanerDeSalidas.php`: tokeniza con `PhpToken::tokenize` y devuelve `list<string>` con el formato
`"{archivo relativo}:{línea} {regla}"`, en orden de aparición y con a lo más una regla por token. Las reglas son
estas, y cualquier regla nueva se agrega aquí:
- **Funciones** (un `T_STRING` o `T_NAME_FULLY_QUALIFIED`, sin la `\` inicial y sin distinguir mayúsculas, seguido de
  `(`, sin `->`, `?->`, `::` ni `function` delante). Son `curl_*` (todas, con su nombre real); `fsockopen`,
  `pfsockopen`, `stream_socket_client`, `socket_create`, `socket_connect`, `get_headers`, `stream_context_create`;
  las de archivo que aceptan envoltorios de URL: `file_get_contents`, `file_put_contents`, `fopen`, `file`,
  `readfile`, `copy`, `getimagesize`, `exif_read_data`, `hash_file`, `md5_file`, `sha1_file`, `simplexml_load_file`,
  `parse_ini_file`, `finfo_file`, `mime_content_type` y el prefijo `imagecreatefrom`; y las de shell: `exec`,
  `shell_exec`, `system`, `passthru`, `proc_open`, `popen`. `curl_*` no da violación en los archivos de
  `$permitidos['curl']`, y las de archivo no la dan en los de `$permitidos['archivos']`.
- **Nombres:** un `T_STRING` `Http` seguido de `::` da la regla `Http::`. Cualquier nombre (en `use`, `new` o
  `T_NAME_*`) que contenga `GuzzleHttp`, `Symfony\Component\HttpClient`, `Psr\Http\Client`,
  `Illuminate\Http\Client` o `Illuminate\Support\Facades\Http` da el prefijo encontrado como regla. `SplFileObject`,
  `DOMDocument`, `XMLReader` y el método `createFromFile` dan su propio nombre.
`violaciones(string $dir, array $permitidos)` recorre los `*.php` de `$dir` de forma recursiva, con las rutas
relativas a `$dir`. `violacionesEnTexto(string $codigo, string $archivo, array $permitidos)` analiza un texto suelto.

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura 3 --rojo 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t3 -- php -d memory_limit=1G vendor/bin/pest tests/ClienteHttpSeguroTest.php tests/Ritmo tests/SalidaUnicaTest.php'`
- Verde: `bash $S/verificar.sh rescate-red-segura 3 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t3 -- php -d memory_limit=1G vendor/bin/pest'` → la suite entera del paquete, con 0 fallidos.

## Tarea 4: desafío de dominio con el formato del portal, `VerificadorDeDominio`, PSL y verificación final del paquete

Archivos nuevos en `packages/hefesto-red-segura/`:
- `src/Verificacion/ResultadoDeVerificacion.php`:
  `enum ResultadoDeVerificacion: string { case Coincide = 'coincide'; case ValorDistinto = 'valor_distinto'; case NoPublicado = 'no_publicado'; }`.
- `src/Verificacion/Desafio.php`: `final class`, con `const PREFIJO_TXT = 'hefesto-verificacion='` y
  `const PATRON = '/^[A-Za-z0-9_-]{43}$/'`.
  - `static normalizar(string $crudo): string`: quita **un** `"\xEF\xBB\xBF"` inicial y después hace
    `trim($x, " \t\r\n")`, nada más.
  - `static comprobar(string $valorCrudo, string $desafioSha256): ResultadoDeVerificacion`.
    1. El desafío tiene que cumplir `^[0-9a-f]{64}$`; si no, `InvalidArgumentException`.
    2. Normaliza el valor.
    3. Si no cumple `PATRON`, `ValorDistinto` sin calcular el hash.
    4. Si cumple, compara con `hash_equals` y devuelve `Coincide` o `ValorDistinto`.
  - `static comprobarTxt(string $registro, string $desafioSha256): ResultadoDeVerificacion`: normaliza el registro. Si
    no empieza con `PREFIJO_TXT` (sensible a mayúsculas), `ValorDistinto`. Si empieza, aplica `comprobar` al resto
    **sin** volver a normalizar, así que un espacio tras el `=` falla.
- `src/Verificacion/VerificadorDeDominio.php`: `final class`, con
  `__construct(ClienteHttpSeguro $cliente, ResolvedorDns $resolvedor)`. Lo usan el motor (parte B) y el portal.
  - `porTxt(string $dominio, string $desafioSha256): ResultadoDeVerificacion`.
    1. El nombre es `'_hefesto-verificacion.'.UrlSegura::normalizarHost($dominio)`. Un dominio inválido da
       `InvalidArgumentException`.
    2. `txt()`: el `dns_fallo` se propaga.
    3. Una lista vacía da `NoPublicado`. Si algún registro da `Coincide`, devuelve `Coincide`. Si no, `ValorDistinto`.
  - `porArchivo(HostsPermitidos $permitidos, string $dominio, string $desafioSha256, string $agenteDeUsuario = 'HefestoRedSegura/1'): ResultadoDeVerificacion`.
    1. GET `https://{dominio}/.well-known/hefesto-verificacion.txt` con `conTopeDeCuerpo(1024)` y el agente. El tope
       se aplica **durante** la descarga.
    2. Rechazos:
       - `tls_fallido`: reintenta **una** vez por `http://` en la misma ruta. Es el único caso que pasa a http.
       - otro transitorio (`esTransitorio()`): se propaga.
       - `cuerpo_excede_tope`: `ValorDistinto`.
       - cualquier otro: `NoPublicado`.
       El intento por http trata sus rechazos igual, salvo que no tiene un segundo respaldo.
    3. Si el estado no es 200 → `NoPublicado`. Si es 200, devuelve `Desafio::comprobar($cuerpo, $desafioSha256)`.
- `src/Psl/ListaDeSufijos.php`: `final class`, con `__construct(?string $archivo = null)` (por omisión
  `dirname(__DIR__, 2).'/resources/psl/public_suffix_list.dat'`) y `static porDefecto(): self` (memoizada).
  - Carga perezosa. Ignora líneas vacías y comentarios `//`, y toma solo el primer token de cada línea. Pasa cada regla
    a punycode con `idn_to_ascii` UTS46. Separa reglas normales, comodines (`*.x`) y excepciones (`!x`). Usa las
    **dos** secciones, ICANN y privada.
  - `registrable(string $host): ?string`.
    1. `UrlSegura::normalizarHost($host)`. Si da null (IP, comodín o inválido) → null.
    2. Aplica el algoritmo de publicsuffix.org: una excepción gana; si no, la regla que más etiquetas coincide; sin
       coincidencia, la regla `*`.
    3. Si el host es el sufijo público → null. Si no, devuelve el sufijo con una etiqueta más.
- `resources/psl/public_suffix_list.dat`, `resources/psl/VERSION` y `tests/Fixtures/psl/test_psl.txt`. El constructor
  los baja de **un mismo commit** de `https://github.com/publicsuffix/list`:
  - el commit sale de `git ls-remote https://github.com/publicsuffix/list HEAD`;
  - los archivos salen de `https://raw.githubusercontent.com/publicsuffix/list/<commit>/public_suffix_list.dat` y de
    `…/<commit>/tests/test_psl.txt`;
  - `VERSION` lleva tres líneas: `commit=<sha>`, `fecha=<AAAA-MM-DD>` y `sha256=<sha256 del .dat>`.
  Todo eso va por `~/bin/carga-segura rrs-psl -- …`. Licencias: la lista es MPL-2.0 (su cabecera lo dice y se
  conserva tal cual) y `test_psl.txt` es de dominio público. El README lo menciona (Ley 17.336).

Test `packages/hefesto-red-segura/tests/Verificacion/DesafioTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Verificacion\Desafio;
use Hefesto\RedSegura\Verificacion\ResultadoDeVerificacion;

const RRS_VALOR = 'AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8'; // 32 bytes 0x00..0x1f en base64url
const RRS_SHA = 'ea866a757e4c38babfa8127cbe9a409d3e1f93a00ff1488ff735fcf917afffd0'; // sha256(RRS_VALOR)

it('el valor de prueba y su hash son los del formato del portal', function () {
    expect(strlen(RRS_VALOR))->toBe(43)
        ->and(hash('sha256', RRS_VALOR))->toBe(RRS_SHA)
        ->and(rtrim(strtr(base64_encode(implode('', array_map('chr', range(0, 31)))), '+/', '-_'), '='))->toBe(RRS_VALOR);
});

it('normaliza solo BOM y espacio, tab, CR y LF en los bordes', function (string $crudo, ResultadoDeVerificacion $esperado) {
    expect(Desafio::comprobar($crudo, RRS_SHA))->toBe($esperado);
})->with([
    'exacto' => [RRS_VALOR, ResultadoDeVerificacion::Coincide],
    'con salto de línea' => [RRS_VALOR."\n", ResultadoDeVerificacion::Coincide],
    'con CRLF y tabs' => ["\t ".RRS_VALOR."\r\n", ResultadoDeVerificacion::Coincide],
    'con BOM' => ["\xEF\xBB\xBF".RRS_VALOR."\n", ResultadoDeVerificacion::Coincide],
    'BOM doble' => ["\xEF\xBB\xBF\xEF\xBB\xBF".RRS_VALOR, ResultadoDeVerificacion::ValorDistinto],
    'U+00A0 al final' => [RRS_VALOR."\u{00A0}", ResultadoDeVerificacion::ValorDistinto],
    'U+00A0 al inicio' => ["\u{00A0}".RRS_VALOR, ResultadoDeVerificacion::ValorDistinto],
    'entre comillas' => ['"'.RRS_VALOR.'"', ResultadoDeVerificacion::ValorDistinto],
    '42 caracteres' => [substr(RRS_VALOR, 0, 42), ResultadoDeVerificacion::ValorDistinto],
    '44 caracteres' => [RRS_VALOR.'A', ResultadoDeVerificacion::ValorDistinto],
    'con relleno' => [RRS_VALOR.'=', ResultadoDeVerificacion::ValorDistinto],
    'alfabeto base64 estándar' => ['+'.substr(RRS_VALOR, 1), ResultadoDeVerificacion::ValorDistinto],
    'otro valor válido' => [str_repeat('A', 43), ResultadoDeVerificacion::ValorDistinto],
    'espacio interno' => [substr(RRS_VALOR, 0, 20).' '.substr(RRS_VALOR, 21), ResultadoDeVerificacion::ValorDistinto],
]);

it('un valor que no cumple el patrón es valor_distinto aunque su hash coincida', function () {
    expect(Desafio::comprobar('corto', hash('sha256', 'corto')))->toBe(ResultadoDeVerificacion::ValorDistinto);
});

it('rechaza un desafío que no es hex minúscula de 64', function (string $sha) {
    expect(fn () => Desafio::comprobar(RRS_VALOR, $sha))->toThrow(InvalidArgumentException::class);
})->with([strtoupper(RRS_SHA), substr(RRS_SHA, 1), RRS_SHA.'0', 'zz'.substr(RRS_SHA, 2)]);

it('el TXT exige el prefijo y lo quita antes de comparar', function (string $registro, ResultadoDeVerificacion $esperado) {
    expect(Desafio::comprobarTxt($registro, RRS_SHA))->toBe($esperado);
})->with([
    'con prefijo' => ['hefesto-verificacion='.RRS_VALOR, ResultadoDeVerificacion::Coincide],
    'con BOM y salto' => ["\xEF\xBB\xBFhefesto-verificacion=".RRS_VALOR."\n", ResultadoDeVerificacion::Coincide],
    'prefijo ausente' => [RRS_VALOR, ResultadoDeVerificacion::ValorDistinto],
    'prefijo en mayúsculas' => ['HEFESTO-VERIFICACION='.RRS_VALOR, ResultadoDeVerificacion::ValorDistinto],
    'espacio tras el =' => ['hefesto-verificacion= '.RRS_VALOR, ResultadoDeVerificacion::ValorDistinto],
    'otro prefijo' => ['google-site-verification='.RRS_VALOR, ResultadoDeVerificacion::ValorDistinto],
]);
```

Test `packages/hefesto-red-segura/tests/Verificacion/VerificadorDeDominioTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\ClienteHttpSeguro;
use Hefesto\RedSegura\Dns\ResolvedorDnsSistema;
use Hefesto\RedSegura\HostsPermitidos;
use Hefesto\RedSegura\MotivoDeRechazo;
use Hefesto\RedSegura\PeticionRechazada;
use Hefesto\RedSegura\Tests\Soporte\Rechazo;
use Hefesto\RedSegura\Tests\Soporte\ResolvedorFalso;
use Hefesto\RedSegura\Tests\Soporte\TransporteFalso;
use Hefesto\RedSegura\Transporte\RespuestaCruda;
use Hefesto\RedSegura\Verificacion\ResultadoDeVerificacion;
use Hefesto\RedSegura\Verificacion\VerificadorDeDominio;

const RRS_V = 'AAECAwQFBgcICQoLDA0ODxAREhMUFRYXGBkaGxwdHh8';
const RRS_H = 'ea866a757e4c38babfa8127cbe9a409d3e1f93a00ff1488ff735fcf917afffd0';
const RRS_ARCHIVO_HTTPS = 'https://ejemplo.cl/.well-known/hefesto-verificacion.txt';
const RRS_ARCHIVO_HTTP = 'http://ejemplo.cl/.well-known/hefesto-verificacion.txt';

function verificador(TransporteFalso $t, array $txt = [], array $direcciones = []): VerificadorDeDominio
{
    $r = new ResolvedorFalso($direcciones + ['ejemplo.cl' => [['93.184.216.34']]], $txt);

    return new VerificadorDeDominio(new ClienteHttpSeguro($r, $t), $r);
}

function rrsTexto(string $cuerpo, int $estado = 200): RespuestaCruda
{
    return new RespuestaCruda($estado, ['content-type' => ['text/plain']], $cuerpo, '93.184.216.34');
}

function rrsPermitidos(): HostsPermitidos
{
    return new HostsPermitidos(['ejemplo.cl']);
}

it('TXT: varios registros con uno bueno coincide; sin ninguno bueno es valor_distinto; sin TXT es no_publicado', function () {
    $t = new TransporteFalso;
    $n = '_hefesto-verificacion.ejemplo.cl';

    expect(verificador($t, [$n => ['v=spf1 -all', 'hefesto-verificacion='.str_repeat('A', 43), 'hefesto-verificacion='.RRS_V]])->porTxt('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::Coincide)
        ->and(verificador($t, [$n => ['hefesto-verificacion='.str_repeat('A', 43)]])->porTxt('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::ValorDistinto)
        ->and(verificador($t, [$n => [RRS_V]])->porTxt('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::ValorDistinto)
        ->and(verificador($t, [])->porTxt('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::NoPublicado)
        ->and($t->solicitudes)->toBe([]);
});

it('TXT: el nombre va en punycode', function () {
    expect(verificador(new TransporteFalso, ['_hefesto-verificacion.xn--ejmplo-cva.cl' => ['hefesto-verificacion='.RRS_V]])->porTxt('Ejémplo.CL', RRS_H))->toBe(ResultadoDeVerificacion::Coincide);
});

it('TXT partido en varias cadenas, con el resolvedor real', function () {
    $consultas = [];
    $r = new ResolvedorDnsSistema(function (string $nombre, int $tipo) use (&$consultas): array {
        $consultas[] = $nombre;

        return [['type' => 'TXT', 'entries' => ['hefesto-verificacion=', substr(RRS_V, 0, 20), substr(RRS_V, 20)]]];
    });

    expect((new VerificadorDeDominio(new ClienteHttpSeguro($r, new TransporteFalso), $r))->porTxt('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::Coincide)
        ->and($consultas)->toBe(['_hefesto-verificacion.ejemplo.cl']);
});

it('TXT: un fallo del resolvedor se propaga, no se toma como pérdida', function () {
    expect(Rechazo::de(fn () => verificador(new TransporteFalso, ['_hefesto-verificacion.ejemplo.cl' => ResolvedorFalso::FALLO])->porTxt('ejemplo.cl', RRS_H)))->toBe(MotivoDeRechazo::DnsFallo);
});

it('archivo: ruta exacta, cuerpo solo el valor', function (RespuestaCruda $respuesta, ResultadoDeVerificacion $esperado) {
    $t = (new TransporteFalso)->responder(RRS_ARCHIVO_HTTPS, $respuesta);

    expect(verificador($t)->porArchivo(rrsPermitidos(), 'ejemplo.cl', RRS_H))->toBe($esperado)
        ->and((string) $t->solicitudes[0]->url)->toBe(RRS_ARCHIVO_HTTPS)
        ->and($t->solicitudes[0]->topeCuerpoBytes)->toBe(1024)
        ->and($t->solicitudes)->toHaveCount(1);
})->with([
    'vigente' => [rrsTexto(RRS_V."\n"), ResultadoDeVerificacion::Coincide],
    'con BOM' => [rrsTexto("\xEF\xBB\xBF".RRS_V), ResultadoDeVerificacion::Coincide],
    'con prefijo (es solo para TXT)' => [rrsTexto('hefesto-verificacion='.RRS_V), ResultadoDeVerificacion::ValorDistinto],
    'U+00A0 al borde' => [rrsTexto(RRS_V."\u{00A0}"), ResultadoDeVerificacion::ValorDistinto],
    '42 caracteres' => [rrsTexto(substr(RRS_V, 0, 42)), ResultadoDeVerificacion::ValorDistinto],
    '44 caracteres' => [rrsTexto(RRS_V.'A'), ResultadoDeVerificacion::ValorDistinto],
    '404' => [rrsTexto(RRS_V, 404), ResultadoDeVerificacion::NoPublicado],
]);

it('archivo: el tope de 1024 bytes corta durante la descarga y da valor_distinto', function () {
    $t = (new TransporteFalso)->responder(RRS_ARCHIVO_HTTPS, fn () => throw new PeticionRechazada(MotivoDeRechazo::CuerpoExcedeTope, 'ejemplo.cl'));

    expect(verificador($t)->porArchivo(rrsPermitidos(), 'ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::ValorDistinto)
        ->and($t->solicitudes)->toHaveCount(1);
});

it('archivo: solo un fallo TLS definido pasa a http', function () {
    $t = (new TransporteFalso)
        ->responder(RRS_ARCHIVO_HTTPS, fn () => throw new PeticionRechazada(MotivoDeRechazo::TlsFallido, 'ejemplo.cl'))
        ->responder(RRS_ARCHIVO_HTTP, rrsTexto(RRS_V));

    expect(verificador($t)->porArchivo(rrsPermitidos(), 'ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::Coincide)
        ->and((string) $t->solicitudes[1]->url)->toBe(RRS_ARCHIVO_HTTP);
});

it('archivo: tiempo agotado, conexión rechazada o DNS caído se propagan y no pasan a http', function (MotivoDeRechazo $motivo) {
    $t = (new TransporteFalso)
        ->responder(RRS_ARCHIVO_HTTPS, fn () => throw new PeticionRechazada($motivo, 'ejemplo.cl'))
        ->responder(RRS_ARCHIVO_HTTP, rrsTexto(RRS_V));

    expect(Rechazo::de(fn () => verificador($t)->porArchivo(rrsPermitidos(), 'ejemplo.cl', RRS_H)))->toBe($motivo)
        ->and($t->solicitudes)->toHaveCount(1);
})->with([[MotivoDeRechazo::TiempoAgotado], [MotivoDeRechazo::ErrorDeTransporte], [MotivoDeRechazo::TransferenciaLenta]]);

it('archivo: un dominio que ahora apunta a una IP privada no está publicado', function () {
    $t = new TransporteFalso;

    expect(verificador($t, direcciones: ['ejemplo.cl' => [['10.0.0.9']]])->porArchivo(rrsPermitidos(), 'ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::NoPublicado)
        ->and($t->solicitudes)->toBe([]);
});
```

Test `packages/hefesto-red-segura/tests/Psl/ListaDeSufijosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Psl\ListaDeSufijos;

it('la lista empaquetada es la del commit declarado en VERSION', function () {
    $raiz = dirname(__DIR__, 2).'/resources/psl';
    $version = (string) file_get_contents($raiz.'/VERSION');

    expect($version)->toMatch('/^commit=[0-9a-f]{40}$/m')
        ->and($version)->toMatch('/^fecha=\d{4}-\d{2}-\d{2}$/m')
        ->and($version)->toContain('sha256='.hash_file('sha256', $raiz.'/public_suffix_list.dat'))
        ->and((string) file_get_contents($raiz.'/public_suffix_list.dat'))->toContain('===BEGIN PRIVATE DOMAINS===');
});

it('cumple todos los vectores oficiales de test_psl.txt', function () {
    $texto = (string) file_get_contents(dirname(__DIR__).'/Fixtures/psl/test_psl.txt');
    preg_match_all("/checkPublicSuffix\\((null|'[^']*'), (null|'[^']*')\\);/", $texto, $m, PREG_SET_ORDER);
    $lista = ListaDeSufijos::porDefecto();
    $ascii = static fn (string $h): string => (string) idn_to_ascii(strtolower($h), IDNA_NONTRANSITIONAL_TO_ASCII, INTL_IDNA_VARIANT_UTS46);
    $probados = 0;

    foreach ($m as [$_, $entrada, $esperado]) {
        if ($entrada === 'null') {
            continue;
        }
        $host = trim($entrada, "'");
        $esperadoAscii = $esperado === 'null' ? null : $ascii(trim($esperado, "'"));
        expect($lista->registrable($host))->toBe($esperadoAscii, "registrable({$host})");
        $probados++;
    }

    expect($probados)->toBeGreaterThan(50);
});

it('usa la sección privada y normaliza el host', function (string $host, ?string $esperado) {
    expect(ListaDeSufijos::porDefecto()->registrable($host))->toBe($esperado);
})->with([
    ['github.io', null],
    ['cliente.github.io', 'cliente.github.io'],
    ['www.cliente.github.io', 'cliente.github.io'],
    ['www.ejemplo.cl', 'ejemplo.cl'],
    ['Ejemplo.CL.', 'ejemplo.cl'],
    ['a.b.ejemplo.co.uk', 'ejemplo.co.uk'],
    ['co.uk', null],
    ['ejémplo.cl', 'xn--ejmplo-cva.cl'],
    ['127.0.0.1', null],
    ['*.ejemplo.cl', null],
    ['', null],
]);
```

Verificación de la tarea (primero, la descarga de la PSL por `carga-segura`, como se describe arriba):
- Rojo: `bash $S/verificar.sh rescate-red-segura 4 --rojo 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t4 -- php -d memory_limit=1G vendor/bin/pest tests/Verificacion tests/Psl'`
- Verde: `bash $S/verificar.sh rescate-red-segura 4 'cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-t4 -- php -d memory_limit=1G vendor/bin/pest tests/Verificacion tests/Psl'` → 0 fallidos.

Verificación final, en este orden, cada una con `bash $S/verificar.sh rescate-red-segura final '<cmd>'`:
1. `cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-f1 -- php -d memory_limit=1G vendor/bin/pest` → 0 fallidos y ningún test omitido (`skipped` = 0).
2. `cd packages/hefesto-red-segura && ~/bin/carga-segura rrs-f2 -- vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress` → `[OK] No errors`.
3. `cd packages/hefesto-red-segura && vendor/bin/pint --test src tests` → sin archivos a corregir.
4. `~/bin/carga-segura rrs-gl -- gitleaks dir --no-banner --redact packages/hefesto-red-segura` → `no leaks found`.
5. `~/bin/carga-segura rrs-fuzz -- red-team-fuzzer .` → salida 0.
6. `~/bin/carga-segura rrs-upd -- universal-pattern-detector --with-semgrep .` → salida 0.

## Reglas para el constructor

- TDD por tarea. Primero van los archivos de test y de soporte **tal cual están en este plan**: son el contrato y no se
  cambian. Después `verificar.sh … N --rojo`, el código, `verificar.sh … N` y el commit
  `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en español y sin atribución a
  IA.
- Todo lo pesado va por `~/bin/carga-segura rrs-<algo> -- <cmd>` (composer, pest, phpstan, escáneres, descarga de la
  PSL), sin anidar un `carga-segura` dentro de otro. Nada en `/tmp`: los temporales van en
  `packages/hefesto-red-segura/tests/build/` (ignorado por git). Sin push, PR ni merge. No leas `.env`.
- `declare(strict_types=1);` en todo PHP nuevo. PHPStan nivel 8 y `pint --test` en verde en lo que toques. Sin
  `@phpstan-ignore` en `src/`.
- **Ningún test sale a Internet.** Los únicos servidores son `ServidorLocal` y `ServidorTls`, los dos en `127.0.0.1`, y
  el único DNS es `ResolvedorFalso` (o `ResolvedorDnsSistema` con una consulta falsa). `TransporteHaciaServidorLocal` y
  los dobles viven **solo** en `tests/Soporte/`. Nunca agregues a `src/`, a `config/` ni a una variable de entorno una
  lista de IPs o hosts «de prueba», ni un interruptor que relaje `RedesProhibidas`.
- Un test **nunca** pasa en verde sin afirmar un resultado concreto: sin `markTestSkipped` ni ramas que no afirmen
  nada. La verificación final exige `skipped = 0`.
- `curl_*` existe solo en `src/Transporte/TransporteCurl.php`. No hay `CURLOPT_CUSTOMREQUEST`: el único POST es
  `PostJson`, que solo construye `postJsonRpc`.
- Ningún mensaje de excepción ni log lleva la URL completa, la consulta, cabeceras, el cuerpo, `curl_error` ni un
  secreto. La autorización y el cuerpo JSON viajan siempre en `Secreto`.
- `PeticionRechazada::$host` siempre es un host normalizado por `UrlSegura` (ASCII), nunca el texto crudo de un
  `Location`.
- No toques `packages/hefesto-rescate` ni el `composer.json` o el `composer.lock` de la raíz. Las únicas dependencias
  son `ext-curl`, `ext-intl`, `ext-sodium` e `illuminate/contracts`.
- Si `red-team-fuzzer` o `universal-pattern-detector` marcan como hallazgo alto el soporte de tests (`proc_open` de
  `ServidorLocal` o `ServidorTls`, `router.php`, `servidor-tls.php` o la fixture `.txt`), no debilites el código ni
  borres el test. Agrega la exclusión que admita la herramienta para esa ruta de test exacta, si la admite, y deja el
  porqué en el commit. Si no la admite, escribe `bloqueo.md`. Un hallazgo en `src/` se corrige siempre.
- Comprobado por el arquitecto el 29-nov con libcurl 8.18, PHP 8.4.28 y servidores locales:
  - `CURLOPT_CONNECT_TO` hacia `127.0.0.1` con el host `rebind.invalid` conecta sin consultar el DNS, con `http_proxy`
    puesto.
  - `CURLOPT_WRITEFUNCTION` recibe bytes descomprimidos. La bomba gzip y la brotli de `router.php` se cortan en 5 MiB
    (`errno=23`). Un brotli generado sin `size_hint` (empieza con `Z///`) da `errno=61`: usa **exactamente** el base64
    del plan.
  - Una codificación desconocida da `errno=61` y el slowloris se corta a 1 s (`errno=28`).
  - https contra el `php -S` da `errno=35`, el certificado autofirmado `errno=60` y el puerto cerrado `errno=7`.
  Si en tu ejecución algo no se cumple, no lo «arregles» en el test: escribe `bloqueo.md` con la salida.

## Fuera de alcance

- **Parte B** (`rescate-red-segura-b`): todo lo de `packages/hefesto-rescate`. Eso es `ClienteDeOrigen` con el
  presupuesto atómico y la lista cerrada de Odoo, `PuertaDeRed`, `DominioRegistrable` sobre `ListaDeSufijos`, la
  reverificación del rescate, la delegación de `Desafio::coincide` del carril 1, `ArchivoDeLlave`, el candado de
  arquitectura y el CI del paquete del motor.
- **nftables de la isla `rescate`** (§9.1.9), `resolv.conf` con plazo, `allow_url_fopen=0` y curl con brotli en la
  imagen. Va en `infra-contabo` como ficha de isla, con el traspaso en
  `.superpowers/minimax/rescate-red-segura/traspaso-infra-contabo.md`.
- La actualización periódica de la PSL (un trabajo que la baje y abra PR). Por ahora se actualiza a mano con el mismo
  procedimiento de la Tarea 4.
- La concurrencia de 4 por rescate y la lectura de `robots.txt`/`Crawl-delay` son del carril 3, que llama
  `Ritmo::fijarIntervalo`.
- El uso desde `hefesto-portal` lo hace dev-75 en su repo, con la API del README.
- Push, PR, merge y despliegue.

PLAN_LISTO
