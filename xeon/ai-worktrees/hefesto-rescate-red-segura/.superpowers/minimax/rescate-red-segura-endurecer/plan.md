# Plan rescate-red-segura-endurecer: hallazgos de la auditoría de `hefesto/red-segura` antes del merge

Entidad Hefesto. **Zona sensible de seguridad**: después de construir pasa por `/security-review`.
Worktree `/home/cesar/ai-worktrees/hefesto-rescate-red-segura`, rama `feature/rescate-red-segura`. El paquete se aprobó
en `8bd0a2e2`; el HEAD al escribir este plan es `0c8a128e` (solo README). Todo ocurre en
`packages/hefesto-red-segura`. Fuente: el informe de la auditoría posterior, con 0 hallazgos altos, 2 medios (M-1, M-2)
y 7 bajos (B-1 a B-7), más una observación sobre las redirecciones. Lo copio y lo verifico abajo. B-7 no va en este
plan (ver «Fuera de alcance»).

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todas las rutas de este plan son relativas a
`packages/hefesto-red-segura/` salvo que digan otra cosa.

## Diagnóstico

Verificado por el arquitecto el 30-nov sobre `0c8a128e`.

### M-1: `postJsonRpc` no ata la credencial al host de la API
- `src/ClienteHttpSeguro.php:130`: la firma es `postJsonRpc(HostsPermitidos $permitidos, string $urlBase, ...)` y no
  recibe un host de la credencial.
- `:139-148`: solo se exige https, ruta base `/` y que el host de `$urlBase` esté en `$permitidos`.
  Si `$permitidos` trae `[dominio, ...subdominios]`, como hace `ClienteDeOrigen::hostsDe` en el plan B (`plan.md:356`),
  basta con que `$urlBase` apunte a cualquier subdominio aprobado para que la clave de Odoo viaje allí.
- `:163-174`: el cuerpo con la clave se envía sin más comprobaciones. `obtener` sí ata la Basic al host
  (`:214-217`).

### M-2: el candado de salida única se evade y el transporte confía en la IP recibida
- `tests/SalidaUnicaTest.php:8-9`: solo escanea `src/` del paquete. El escáner vive en
  `tests/Soporte/EscanerDeSalidas.php`, así que nadie fuera del paquete puede usarlo.
- `tests/Soporte/EscanerDeSalidas.php:117-122`: una función se marca solo si la sigue `(` y no la precede `->`, `::`
  ni `function`. Por eso `use function curl_init as abrir;` (el `curl_init` va después de `T_FUNCTION`) pasa.
- `:19-36`: faltan `gzopen`, `gzfile`, `readgzfile`, `opendir`, `scandir`, `dir`, `ftp_*`, `ssh2_*`, `mail`,
  `SoapClient`, e `include`/`require` con URL. Tampoco se miran las cadenas, así que pasan
  `$f = 'file_get_'.'contents'`, `call_user_func('fsockopen')` y `Closure::fromCallable('stream_socket_client')`.
- `src/Transporte/TransporteCurl.php:23-39`: `enviar()` conecta a `$s->ip` sin validarla. La única defensa está en
  `ClienteHttpSeguro::ipValidada` (`src/ClienteHttpSeguro.php:223-245`). Cualquier código que construya una
  `SolicitudFijada` y llame al transporte llega a cualquier IP.
- `src/ClienteHttpSeguro.php:57`: `crear()` hace `new TransporteCurl` sin redes.

### B-1: la clave de `postJsonRpc` queda en la traza
- `src/ClienteHttpSeguro.php:130`: `array $cuerpo` no lleva `#[\SensitiveParameter]`. Con
  `zend.exception_ignore_args=0` (el valor de desarrollo), cualquier excepción posterior, como la `RespuestaInesperada`
  de `:177`, trae el arreglo con la clave en `getTrace()`.
- `:150`: `json_encode(..., JSON_THROW_ON_ERROR)` con UTF-8 inválido lanza `JsonException`, y el marco de
  `json_encode` lleva el arreglo entero como argumento. Lo comprobé con PHP 8.4.28:
  `[function] => json_encode, [args] => [[..., 'k' => 'clave-y']]`. `ini_set('zend.exception_ignore_args','0')` funciona en tiempo
  de ejecución, y `print_r` de un `SensitiveParameterValue` imprime `SensitiveParameterValue Object ( )`.

### B-2: `postJsonRpc` es un POST genérico
- `src/ClienteHttpSeguro.php:122-123`: el docblock dice «El paquete no mira el contenido». Cualquier llamador puede
  mandar `write`, `unlink` o `create` a Odoo.
- `src/MotivoDeRechazo.php:36`: `OperacionNoPermitida` ya existe y no se usa en `src/`.
- El plan B arma exactamente `{"jsonrpc":"2.0","method":"call","id":1,"params":{"service":"common","method":"authenticate","args":[base,usuario,clave,{}]}}`
  y `{"...","params":{"service":"object","method":"execute_kw","args":[base,uid,clave,modelo,metodo,args,kwargs]}}`
  (B `plan.md:368-385`), con `METODOS_ODOO = ['search_read', 'fields_get', 'read']` (B `:354`).

### B-3: la verificación por archivo baja a http con un certificado inválido
- `src/Transporte/TransporteCurl.php:14,107`: `ERRORES_TLS = [35, 58, 59, 60, 83, 91]` dan todos `TlsFallido`.
- `src/Verificacion/VerificadorDeDominio.php:56-66`: con `TlsFallido` reintenta por http. Así, un certificado inválido
  (errno 60, la firma típica de un MITM) termina en una descarga en claro.
- `:49,57,65`: usa el `HostsPermitidos` del llamador. Si este trae subdominios, una redirección del archivo a
  `www.` se seguiría.
- En el plan anterior (`rescate-red-segura/plan.md:2411`) quedó comprobado: https contra `php -S` da errno 35, un
  certificado autofirmado da 60 y un puerto cerrado da 7.
- Hoy errno 7 es `ErrorDeTransporte` (transitorio). `tests/Verificacion/VerificadorDeDominioTest.php:103-110` fija que
  una conexión rechazada se propaga y no baja a http. La auditoría lo cambia: un 443 cerrado con el 80 abierto es un
  sitio legítimo solo http.

### B-4: redes que faltan y redes propias opcionales
- `src/Politica/RedesProhibidas.php:12-18`: faltan `3fff::/20` (documentación, RFC 9637) y `2001:20::/28`
  (ORCHIDv2). `::ffff:0:0/96` (la mapeada) también falta. Hoy no se explota, porque `normalizar` (`:62-64`) la convierte
  a IPv4 antes de comparar, pero se agrega como defensa en profundidad.
- **Hallazgo nuevo del arquitecto:** la IPv4 traducida de SIIT, `::ffff:0:a.b.c.d` (`::ffff:0:0:0/96`, RFC 2765), no
  se normaliza ni está cubierta. `::ffff:0:a00:1` (= `10.0.0.1`) hoy se admite. Se agrega `::ffff:0:0:0/96`.
- `src/ClienteHttpSeguro.php:50-51`: `crear(array $redesProhibidasExtra = [])`. Sin las IP públicas del VPS, una
  petición a un dominio del cliente que resuelva a la IP del propio VPS (horquilla) alcanza los servicios expuestos en
  esa IP, y nada lo detecta.

### B-5: `Secreto::__debugInfo` muestra el largo
- `src/Secreto.php:52-58`: devuelve `['valor' => '[redactado]', 'largo' => N]`. El largo de una clave filtra entropía.

### B-6: la Basic puede ir a un host solo de medios
- `src/ClienteHttpSeguro.php:205-220`: `autorizacionPara` compara contra `hostDeAutorizacion`, pero no contra
  `$permitidos->hosts` ni contra el tipo. Hoy se envía la autorización en
  `PeticionDeRed::get('https://cdn.otro.com/a.png', Medio)->conAutorizacionBasica('cdn.otro.com', …)` con
  `cdn.otro.com` en `hostsSoloMedios`.

### Observación: de https a http en el mismo host
- `src/ClienteHttpSeguro.php:98-110`: una redirección se sigue si el host destino está permitido, sin mirar el
  esquema. `https://ejemplo.cl/` puede llevar a `http://ejemplo.cl/`. La credencial no se filtra, porque solo viaja en
  el salto 0 (`:77`).
- **Decisión: se rechaza con un motivo nuevo, `redireccion_a_http`, no transitorio.** Si solo se anotara, quedarían
  dos riesgos concretos:
  1. En la verificación por archivo, un atacante en el camino que fuerce la bajada falsifica el desafío y se queda con
     un dominio ajeno.
  2. En el rescate, ese mismo atacante inyecta HTML o JS en un sitio que Hefesto vuelve a publicar.
  Un sitio que de verdad solo sirve http se pide por http desde el principio, y de http a https se sigue permitiendo.

### B-7 (contagio): `Desafio` del motor
- `packages/hefesto-rescate/src/Verificacion/Desafio.php:15-22` tiene sus propias reglas: `trim` con comillas y sin
  BOM.
- Lo cubre el plan B. En `.superpowers/minimax/rescate-red-segura-b/plan.md:591-596`, `coincide` pasa a ser solo
  `try { return \Hefesto\RedSegura\Verificacion\Desafio::comprobar(...) === Coincide; } catch (\InvalidArgumentException) { return false; }`,
  el `it(...)` viejo se borra y lo reemplaza `DesafioDelCarril1Test`. La copia de las reglas desaparece; la clase queda
  como envoltorio de una línea. **Está explícito: no se toca aquí.**

### Lo que este plan rompe aguas abajo (a propósito)
Cambian tres firmas públicas: `postJsonRpc` (gana `$hostDeLaApi`), `VerificadorDeDominio::porArchivo` (pierde
`$permitidos`) y `ClienteHttpSeguro::crear` (`$redesPropias` es obligatorio). También aparecen
`certificado_invalido`, `conexion_rechazada` y `redireccion_a_http`. Ni `packages/hefesto-rescate` ni ningún otro
código del repo los llama hoy: `grep` en el worktree solo los encuentra en el paquete, su README y la spec. El plan B
aún no se construye (no hay `construccion-*.log`). Las líneas que B debe ajustar están en «Fuera de alcance».

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? Sí: Proxy (de protección), porque hay tres o más casos concretos: el transporte revalida la IP, el validador se sustituye en los tests y la lista blanca de operaciones de Odoo. Patrón: Proxy. Regla de conveniencia: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh patron proxy` (https://refactoring.guru/es/design-patterns/proxy). Complementa con Strategy (https://refactoring.guru/es/design-patterns/strategy) para `ValidadorDeIp`.

- **Proxy de protección (Refactoring Guru):** `ClienteHttpSeguro` ya es el proxy delante de `Transporte`. M-2 pone un
  segundo control dentro del sujeto real: `TransporteCurl` valida la IP por su cuenta. Así, un llamador que salte el
  proxy tampoco llega a una red prohibida. El validador entra por constructor, sin valor por omisión.
- **Strategy:** la interfaz nueva `Politica\ValidadorDeIp` (`esProhibida(string): bool`), que implementa
  `RedesProhibidas`. Se elige una interfaz en lugar de exigir la clase final porque los tests de curl conectan a
  `127.0.0.1`. Su validador (`tests/Soporte/SoloLoopbackDePrueba`) vive solo en `tests/`, admite únicamente
  `127.0.0.1` y delega el resto en `RedesProhibidas`. Así no existe en `src/` ningún interruptor que relaje las redes.
- **Lista blanca cerrada (B-2):** constantes `OPERACIONES_ODOO` y pares `service`→`method` en `ClienteHttpSeguro`. Lo
  que no está, se rechaza. El plan B achica la lista con sus modelos y métodos; el paquete pone el techo.
- **Fallar al arrancar (B-4):** `crear()` exige `$redesPropias` no vacío. El paquete no puede adivinar las IP del VPS
  ni las subredes WireGuard. Si son opcionales, se olvidan en silencio, mientras que un `InvalidArgumentException` al
  construir el servicio se ve en el primer despliegue. Por eso la regla vale siempre: cada entorno en el que corre el
  motor o el portal tiene una IP pública propia. Para los tests y para un uso sin VPS queda el constructor explícito
  `new ClienteHttpSeguro(...)`, que no cambia.
- **Escáner como herramienta, no como test (M-2):** `src/Arquitectura/EscanerDeSalidas.php` más
  `bin/red-segura-escanear`. Cada repo consumidor lo corre en su CI sobre su propio código.
  - **Decisión sobre los nombres sueltos:** la auditoría pide marcar un `T_STRING` prohibido «aunque no lo siga `(`».
    Se aplica donde ese nombre puede llegar a ejecutarse sin `(`: en un `use function` (alias) y en las cadenas (las
    pasan los callables). Un nombre suelto en cualquier otro lugar (`new File(...)`, `case Copy`, `const FILE`,
    `$x->copy`, `File::class`) no llama a nada en PHP. Marcarlo daría falsos positivos en los consumidores, que
    terminarían agregando excepciones por ruta, y eso es peor.

## Tarea 1: `Secreto` sin largo, redes prohibidas completas y `crear()` con redes propias obligatorias

Archivos: `src/Secreto.php`, `src/Politica/RedesProhibidas.php`, `src/Politica/ValidadorDeIp.php` (nuevo),
`src/ClienteHttpSeguro.php` (solo `crear`), `tests/SecretoTest.php`, `tests/Politica/RedesProhibidasTest.php`,
`tests/ClienteHttpSeguroTest.php`.

Código:
- `Secreto::__debugInfo()` devuelve exactamente `['valor' => '[redactado]']`, con `@return array{valor: string}`.
  `largo()` sigue existiendo.
- `RedesProhibidas::BASE` agrega, al final y en este orden, `'::ffff:0:0/96', '::ffff:0:0:0/96', '3fff::/20',
  '2001:20::/28'`. El docblock de `BASE` nombra las RFC de cada una: 4291, 2765, 9637 y 7343.
- `src/Politica/ValidadorDeIp.php`:
  `interface ValidadorDeIp { /** Falla cerrado: lo que no es una IP es prohibido. */ public function esProhibida(string $ip): bool; }`.
  `RedesProhibidas` lo implementa (`final class RedesProhibidas implements ValidadorDeIp`).
- `ClienteHttpSeguro::crear(array $redesPropias, ?LimitesDeRed $limites = null, ?Ritmo $ritmo = null): self`:
  - `@param list<string> $redesPropias`: las IP públicas del VPS (/32 y /128), las subredes WireGuard y las
    internas de Contabo.
  - Si `$redesPropias === []`, lanza
    `InvalidArgumentException('ClienteHttpSeguro::crear() exige las IP públicas del VPS y las subredes WireGuard en $redesPropias.')`
    (comillas simples: el `$` es literal).
  - Si no, construye **una** `RedesProhibidas($redesPropias)` y la pasa al cliente. En esta tarea el transporte sigue
    siendo `new TransporteCurl`.

Tests (se agregan tal cual):

`tests/SecretoTest.php`, al final:
```php
it('el volcado de un secreto no muestra ni el largo', function () {
    $s = Secreto::de('cs_secreto_123');
    ob_start();
    var_dump($s);
    $volcado = (string) ob_get_clean();

    expect($s->__debugInfo())->toBe(['valor' => '[redactado]'])
        ->and($volcado)->not->toContain('largo')
        ->and($volcado)->not->toContain('int(14)')
        ->and(print_r($s, true))->not->toContain('largo');

    $s->borrar();
    expect($s->__debugInfo())->toBe(['valor' => '[redactado]']);
});
```

`tests/Politica/RedesProhibidasTest.php`, al final (agrega `use Hefesto\RedSegura\Politica\ValidadorDeIp;`):
```php
it('prohíbe la IPv4 traducida de SIIT, el prefijo de documentación 3fff::/20 y ORCHIDv2', function (string $ip) {
    expect((new RedesProhibidas)->esProhibida($ip))->toBeTrue();
})->with([
    'siit 10.0.0.1' => '::ffff:0:a00:1',
    'siit 127.0.0.1' => '::ffff:0:7f00:1',
    'siit 169.254.169.254' => '::ffff:0:a9fe:a9fe',
    'documentación' => '3fff::1',
    'documentación borde' => '3fff:fff:ffff::1',
    'orchid v2' => '2001:20::1',
    'orchid v2 borde' => '2001:2f:ffff::1',
]);

it('la lista base trae la mapeada, la traducida, 3fff::/20 y 2001:20::/28', function () {
    expect(RedesProhibidas::BASE)->toContain('::ffff:0:0/96', '::ffff:0:0:0/96', '3fff::/20', '2001:20::/28')
        ->and(new RedesProhibidas)->toBeInstanceOf(ValidadorDeIp::class)
        ->and((new RedesProhibidas)->esProhibida('3fff:1000::1'))->toBeFalse();
});
```
(`3fff:1000::1` queda fuera de `3fff::/20`, que llega hasta `3fff:0fff:…`, así que debe admitirse.)

`tests/ClienteHttpSeguroTest.php`, al final:
```php
it('crear() exige las IP públicas del VPS y las subredes WireGuard', function () {
    expect(fn () => ClienteHttpSeguro::crear([]))->toThrow(InvalidArgumentException::class, 'IP públicas del VPS')
        ->and(fn () => ClienteHttpSeguro::crear(['no-es-cidr']))->toThrow(InvalidArgumentException::class);

    $cliente = ClienteHttpSeguro::crear(['5.189.140.10/32', '2a02:c207:2001:1::10/128', '10.66.0.0/24']);
    $redes = (new ReflectionProperty(ClienteHttpSeguro::class, 'redes'))->getValue($cliente);

    expect($redes->esProhibida('5.189.140.10'))->toBeTrue()
        ->and($redes->esProhibida('5.189.140.11'))->toBeFalse()
        ->and($redes->esProhibida('2a02:c207:2001:1::10'))->toBeTrue()
        ->and((new ReflectionMethod(ClienteHttpSeguro::class, 'crear'))->getParameters()[0]->isDefaultValueAvailable())->toBeFalse();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura-endurecer 1 --rojo 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest tests/SecretoTest.php tests/Politica/RedesProhibidasTest.php tests/ClienteHttpSeguroTest.php'`
- Verde: `bash $S/verificar.sh rescate-red-segura-endurecer 1 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'` → la suite completa con 0 fallidos.
- Commit: `fix(red-segura): secreto sin largo, redes SIIT/3fff/ORCHIDv2 y crear() exige las redes propias del VPS`.

## Tarea 2: `TransporteCurl` valida la IP fijada, certificado inválido distinto de TLS, y `porArchivo` con su propio host

Archivos: `src/Transporte/TransporteCurl.php`, `src/MotivoDeRechazo.php`, `src/ClienteHttpSeguro.php` (solo
`crear`), `src/Verificacion/VerificadorDeDominio.php`, `tests/Soporte/SoloLoopbackDePrueba.php` (nuevo),
`tests/Soporte/TransporteHaciaServidorLocal.php`, `tests/Transporte/TransporteCurlTest.php`,
`tests/Verificacion/VerificadorDeDominioTest.php`, `tests/EsqueletoTest.php`, `tests/ClienteHttpSeguroTest.php`.

Código:
- `MotivoDeRechazo`: agrega al final, en este orden, `CertificadoInvalido = 'certificado_invalido'`,
  `ConexionRechazada = 'conexion_rechazada'` y `RedireccionAHttp = 'redireccion_a_http'`. `esTransitorio()` agrega solo
  `ConexionRechazada`. `RedireccionAHttp` se usa en la Tarea 3; se crea aquí para tocar `EsqueletoTest` una sola vez.
- `TransporteCurl`:
  - `public function __construct(private readonly ValidadorDeIp $redes) {}`: obligatorio, sin valor por omisión, y la
    propiedad se llama exactamente `redes`.
  - Al principio de `enviar()`, **antes de `curl_init()`**:
    `$ipFijada = RedesProhibidas::normalizar($s->ip); if ($ipFijada === null || $this->redes->esProhibida($ipFijada)) { throw new PeticionRechazada(MotivoDeRechazo::IpProhibida, $s->url->host); }`.
    Desde ahí, `CURLOPT_CONNECT_TO` y la comparación de `CURLINFO_PRIMARY_IP` usan `$ipFijada`.
  - `ERRORES_TLS = [35, 58, 59]` → `TlsFallido`; `ERRORES_CERTIFICADO = [60, 83, 91]` → `CertificadoInvalido`;
    `$errno === 7` → `ConexionRechazada`. El orden del `match` es el actual, con estas dos ramas antes de
    `$errno !== 0`.
- `ClienteHttpSeguro::crear()`: `$redes = new RedesProhibidas($redesPropias); return new self(new ResolvedorDnsSistema(...), new TransporteCurl($redes), $redes, ...)`.
  Es la misma instancia para el cliente y el transporte.
- `VerificadorDeDominio::porArchivo(string $dominio, string $desafioSha256, string $agenteDeUsuario = 'HefestoRedSegura/1')`:
  - Ya no recibe `HostsPermitidos`: construye `new HostsPermitidos([$host])` con el host normalizado.
  - El respaldo por http ocurre **solo** si el motivo del intento https es `TlsFallido` o `ConexionRechazada`.
  - `CertificadoInvalido` (no transitorio) pasa por `resolverRechazo` y da `NoPublicado`. El resto queda igual.
- `tests/Soporte/SoloLoopbackDePrueba.php` (nuevo, tal cual):
```php
<?php

declare(strict_types=1);

namespace Hefesto\RedSegura\Tests\Soporte;

use Hefesto\RedSegura\Politica\RedesProhibidas;
use Hefesto\RedSegura\Politica\ValidadorDeIp;

/** Solo para tests: admite 127.0.0.1 (el ServidorLocal) y delega todo lo demás en las redes reales. */
final class SoloLoopbackDePrueba implements ValidadorDeIp
{
    private readonly RedesProhibidas $reales;

    public function __construct()
    {
        $this->reales = new RedesProhibidas;
    }

    public function esProhibida(string $ip): bool
    {
        return $ip === '127.0.0.1' ? false : $this->reales->esProhibida($ip);
    }
}
```
- `tests/Soporte/TransporteHaciaServidorLocal.php`: el constructor pasa a ser
  `public function __construct(private readonly TransporteCurl $curl = new TransporteCurl(new SoloLoopbackDePrueba)) {}`.

Tests:

`tests/EsqueletoTest.php`: en «los códigos de rechazo son estables», la lista termina en
`'operacion_no_permitida', 'certificado_invalido', 'conexion_rechazada', 'redireccion_a_http',`. Los transitorios pasan
a ser `['dns_fallo', 'tiempo_agotado', 'transferencia_lenta', 'error_de_transporte', 'conexion_rechazada']`.

`tests/Transporte/TransporteCurlTest.php`:
- Agrega `use Hefesto\RedSegura\Politica\RedesProhibidas;`, `use Hefesto\RedSegura\Politica\ValidadorDeIp;` y
  `use Hefesto\RedSegura\Tests\Soporte\SoloLoopbackDePrueba;`.
- Debajo de `solicitudLocal`, agrega:
```php
function curlLocal(): TransporteCurl
{
    return new TransporteCurl(new SoloLoopbackDePrueba);
}
```
- Reemplaza **todas** las apariciones de `(new TransporteCurl)` por `curlLocal()`.
- Reemplaza los tests «un certificado que no valida es tls_fallido» y «una conexión rechazada es error_de_transporte…»
  por:
```php
it('un certificado que no valida es certificado_invalido, no tls_fallido, y no es transitorio', function () {
    $puerto = ServidorTls::iniciar();

    expect(Rechazo::de(fn () => curlLocal()->enviar(solicitudLocal('/ok', puerto: $puerto, esquema: 'https'))))->toBe(MotivoDeRechazo::CertificadoInvalido)
        ->and(MotivoDeRechazo::CertificadoInvalido->esTransitorio())->toBeFalse();
});

it('una conexión rechazada es conexion_rechazada, transitoria, y el mensaje no trae detalle de curl', function () {
    foreach (['http', 'https'] as $esquema) {
        try {
            curlLocal()->enviar(solicitudLocal('/ok', puerto: ServidorLocal::puertoCerrado(), esquema: $esquema));
            $this->fail('debió rechazar');
        } catch (PeticionRechazada $e) {
            expect($e->motivo)->toBe(MotivoDeRechazo::ConexionRechazada)
                ->and($e->motivo->esTransitorio())->toBeTrue()
                ->and($e->getMessage())->toBe('conexion_rechazada (rebind.invalid)');
        }
    }
});
```
- Agrega al final:
```php
it('TransporteCurl vuelve a validar la IP fijada antes de conectar', function (string $ip) {
    $s = new SolicitudFijada(MetodoDeTransporte::Get, UrlSegura::desde('http://rebind.invalid/ok'), $ip, ServidorLocal::puerto(), [], 1024, LimitesDeRed::porDefecto());

    expect(Rechazo::de(fn () => (new TransporteCurl(new RedesProhibidas))->enviar($s)))->toBe(MotivoDeRechazo::IpProhibida);
})->with(['127.0.0.1', '10.0.0.1', '169.254.169.254', '::1', '::ffff:127.0.0.1', '::ffff:0:7f00:1', 'no-es-ip', '']);

it('TransporteCurl exige su validador de IP: no hay uno por omisión', function () {
    $parametros = (new ReflectionClass(TransporteCurl::class))->getConstructor()?->getParameters() ?? [];

    expect($parametros)->toHaveCount(1)
        ->and($parametros[0]->isDefaultValueAvailable())->toBeFalse()
        ->and((string) $parametros[0]->getType())->toBe(ValidadorDeIp::class);
});
```

`tests/ClienteHttpSeguroTest.php`, al final:
```php
it('crear() pasa al transporte las mismas redes prohibidas del cliente', function () {
    $cliente = ClienteHttpSeguro::crear(['5.189.140.10/32']);
    $redes = (new ReflectionProperty(ClienteHttpSeguro::class, 'redes'))->getValue($cliente);
    $transporte = (new ReflectionProperty(ClienteHttpSeguro::class, 'transporte'))->getValue($cliente);

    expect($transporte)->toBeInstanceOf(\Hefesto\RedSegura\Transporte\TransporteCurl::class)
        ->and((new ReflectionProperty(\Hefesto\RedSegura\Transporte\TransporteCurl::class, 'redes'))->getValue($transporte))->toBe($redes);
});
```

`tests/Verificacion/VerificadorDeDominioTest.php`:
- Borra la función `rrsPermitidos()` y cambia cada `porArchivo(rrsPermitidos(), ` por `porArchivo(`.
  Borra también `use Hefesto\RedSegura\HostsPermitidos;` si queda sin uso.
- Reemplaza «archivo: solo un fallo TLS definido pasa a http» por:
```php
it('archivo: solo un servidor que no habla TLS o que rechaza el 443 pasa a http', function (MotivoDeRechazo $motivo) {
    $t = (new TransporteFalso)
        ->responder(RRS_ARCHIVO_HTTPS, fn () => throw new PeticionRechazada($motivo, 'ejemplo.cl'))
        ->responder(RRS_ARCHIVO_HTTP, rrsTexto(RRS_V));

    expect(verificador($t)->porArchivo('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::Coincide)
        ->and((string) $t->solicitudes[1]->url)->toBe(RRS_ARCHIVO_HTTP);
})->with([[MotivoDeRechazo::TlsFallido], [MotivoDeRechazo::ConexionRechazada]]);

it('archivo: un certificado inválido no baja a http: no está publicado', function () {
    $t = (new TransporteFalso)
        ->responder(RRS_ARCHIVO_HTTPS, fn () => throw new PeticionRechazada(MotivoDeRechazo::CertificadoInvalido, 'ejemplo.cl'))
        ->responder(RRS_ARCHIVO_HTTP, rrsTexto(RRS_V));

    expect(verificador($t)->porArchivo('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::NoPublicado)
        ->and($t->solicitudes)->toHaveCount(1);
});

it('archivo: http rechazado tras el respaldo se propaga como transitorio', function () {
    $t = (new TransporteFalso)
        ->responder(RRS_ARCHIVO_HTTPS, fn () => throw new PeticionRechazada(MotivoDeRechazo::ConexionRechazada, 'ejemplo.cl'))
        ->responder(RRS_ARCHIVO_HTTP, fn () => throw new PeticionRechazada(MotivoDeRechazo::ConexionRechazada, 'ejemplo.cl'));

    expect(Rechazo::de(fn () => verificador($t)->porArchivo('ejemplo.cl', RRS_H)))->toBe(MotivoDeRechazo::ConexionRechazada)
        ->and($t->solicitudes)->toHaveCount(2);
});

it('archivo: solo se permite el host del dominio, nunca los del llamador', function () {
    $t = (new TransporteFalso)->responder(RRS_ARCHIVO_HTTPS, TransporteFalso::redireccion('https://www.ejemplo.cl/.well-known/hefesto-verificacion.txt'));

    expect(verificador($t, direcciones: ['www.ejemplo.cl' => [['93.184.216.34']]])->porArchivo('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::NoPublicado)
        ->and($t->solicitudes)->toHaveCount(1)
        ->and(array_map(static fn (ReflectionParameter $p): string => $p->getName(), (new ReflectionMethod(VerificadorDeDominio::class, 'porArchivo'))->getParameters()))
        ->toBe(['dominio', 'desafioSha256', 'agenteDeUsuario']);
});
```
- En «archivo: tiempo agotado, conexión rechazada o DNS caído se propagan y no pasan a http», cambia solo el título a
  `'archivo: tiempo agotado, error de transporte o transferencia lenta se propagan y no pasan a http'`. El dataset
  queda igual.

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura-endurecer 2 --rojo 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest tests/Transporte tests/Verificacion tests/EsqueletoTest.php tests/ClienteHttpSeguroTest.php'`
- Verde: `bash $S/verificar.sh rescate-red-segura-endurecer 2 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'` → la suite completa con 0 fallidos.
- Commit: `fix(red-segura): el transporte revalida la IP fijada y la verificación por archivo no baja a http con un certificado inválido`.

## Tarea 3: autorización Basic solo a hosts de documentos y sin bajar de https a http

Archivos: `src/ClienteHttpSeguro.php` (`obtener` y `autorizacionPara`), `src/Politica/PoliticaDeHosts.php`,
`tests/ClienteHttpSeguroTest.php`, `tests/Verificacion/VerificadorDeDominioTest.php`.

Código:
- `PoliticaDeHosts::admiteCredencial(HostsPermitidos $permitidos, string $hostAscii): bool`: igualdad exacta contra
  `normalizar($permitidos->hosts)` y **nunca** contra `hostsSoloMedios`.
- `autorizacionPara(HostsPermitidos $permitidos, PeticionDeRed $peticion, UrlSegura $url)`. Con autorización
  presente, en este orden:
  1. tipo `Medio` → `CredencialFueraDeHost`;
  2. esquema distinto de https → `CredencialSinHttps`;
  3. host declarado distinto del de la URL → `CredencialFueraDeHost`;
  4. `! $this->politica->admiteCredencial($permitidos, $url->host)` → `CredencialFueraDeHost`.
- En `obtener`, la redirección queda así:
  `$siguiente = $url->resolver($location); if ($url->esquema === 'https' && $siguiente->esquema === 'http') { throw new PeticionRechazada(MotivoDeRechazo::RedireccionAHttp, $url->host); } $url = $siguiente;`.
  Va después de la comprobación de `maxSaltos` y de `exigirPlazo`, y antes de `$saltos++`. `resolver` sigue primero:
  una `Location` a una IP literal da `ip_literal`, como hoy.

Tests (al final de `tests/ClienteHttpSeguroTest.php`):
```php
it('la autorización Basic nunca va a un host solo de medios ni en una petición de medio', function () {
    $t = new TransporteFalso;
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);

    expect(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('https://cdn.otro.com/a.png', TipoDeRecurso::Medio)->conAutorizacionBasica('cdn.otro.com', 'ck', 'cs_secreto'))))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/a.png', TipoDeRecurso::Medio)->conAutorizacionBasica('ejemplo.cl', 'ck', 'cs_secreto'))))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and(Rechazo::de(fn () => $cliente->obtener(permitidos(), PeticionDeRed::get('http://cdn.otro.com/a.png', TipoDeRecurso::Medio)->conAutorizacionBasica('cdn.otro.com', 'ck', 'cs_secreto'))))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and($t->solicitudes)->toBe([]);
});

it('una redirección de https a http se rechaza, también en el mismo host', function (string $location) {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/a', TransporteFalso::redireccion($location));

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('https://ejemplo.cl/a'))))
        ->toBe(MotivoDeRechazo::RedireccionAHttp)
        ->and($t->solicitudes)->toHaveCount(1)
        ->and(MotivoDeRechazo::RedireccionAHttp->esTransitorio())->toBeFalse();
})->with(['http://ejemplo.cl/a', 'http://ejemplo.cl:80/', 'http://www.ejemplo.cl/b']);

it('de http a https se sigue, pero volver a http después se rechaza', function () {
    $t = (new TransporteFalso)
        ->responder('http://ejemplo.cl/', TransporteFalso::redireccion('https://ejemplo.cl/'))
        ->responder('https://ejemplo.cl/', TransporteFalso::redireccion('http://ejemplo.cl/x'));

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->obtener(permitidos(), PeticionDeRed::get('http://ejemplo.cl/'))))
        ->toBe(MotivoDeRechazo::RedireccionAHttp)
        ->and($t->solicitudes)->toHaveCount(2);
});
```

Al final de `tests/Verificacion/VerificadorDeDominioTest.php`:
```php
it('archivo: si el https redirige a http, no está publicado (un MITM no fuerza la bajada)', function () {
    $t = (new TransporteFalso)
        ->responder(RRS_ARCHIVO_HTTPS, TransporteFalso::redireccion(RRS_ARCHIVO_HTTP, 301))
        ->responder(RRS_ARCHIVO_HTTP, rrsTexto(RRS_V));

    expect(verificador($t)->porArchivo('ejemplo.cl', RRS_H))->toBe(ResultadoDeVerificacion::NoPublicado)
        ->and($t->solicitudes)->toHaveCount(1);
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura-endurecer 3 --rojo 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest tests/ClienteHttpSeguroTest.php tests/Verificacion'`
- Verde: `bash $S/verificar.sh rescate-red-segura-endurecer 3 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'` → la suite completa con 0 fallidos.
- Commit: `fix(red-segura): la Basic solo va a hosts de documentos y una redirección de https a http se rechaza`.

## Tarea 4: `postJsonRpc` ata la credencial al host de la API, limita las operaciones de Odoo y no filtra la clave en la traza

Archivos: `src/ClienteHttpSeguro.php` (`postJsonRpc` y sus ayudantes), `tests/ClienteHttpSeguroTest.php`.

Código:
- Firma nueva:
  `postJsonRpc(HostsPermitidos $permitidos, string $hostDeLaApi, string $urlBase, string $ruta, #[\SensitiveParameter] array $cuerpo, array $rutasPermitidas, string $agenteDeUsuario = 'HefestoRedSegura/1'): RespuestaDeRed`.
- Constantes públicas:
  - `OPERACIONES_ODOO = ['search_read', 'read', 'fields_get', 'search_count']`;
  - `SERVICIOS_ODOO = ['common' => 'authenticate', 'object' => 'execute_kw']`.
- Orden de las comprobaciones (todas antes de resolver, del ritmo y del transporte):
  1. lista de rutas (`InvalidArgumentException`, como hoy);
  2. ruta ∈ rutas → `RutaNoPermitida`;
  3. `UrlSegura::desde($urlBase)`;
  4. https → `CredencialSinHttps`;
  5. ruta base `/` → `RutaNoPermitida`;
  6. `UrlSegura::normalizarHost($hostDeLaApi)`: si da `null` o es distinto de `$base->host` → `CredencialFueraDeHost`;
  7. `politica->admite(..., Documento)` → `HostNoPermitido`;
  8. operación (abajo) → `OperacionNoPermitida`;
  9. `json_encode` y tope de 64 KiB.
- Operación, en un método privado
  `exigirOperacionDeLectura(string $ruta, #[\SensitiveParameter] array $cuerpo, string $host): void`. **Todo**
  parámetro de un ayudante que reciba el cuerpo o una parte de él lleva `#[\SensitiveParameter]`. Reglas:
  - Siempre: `$cuerpo['jsonrpc'] === '2.0'`, `$cuerpo['method'] === 'call'`, `params` es un arreglo, y en el primer
    nivel no hay claves fuera de `jsonrpc`, `method`, `params` e `id`.
  - Ruta `/jsonrpc`:
    - las claves de `params` son exactamente `service`, `method` y `args`;
    - `SERVICIOS_ODOO[service] === method`, comparado estrictamente y con `service` cadena;
    - `args` es una lista (`array_is_list`).
    - Con `authenticate`: `count(args) === 4`.
    - Con `execute_kw`: `count(args)` entre 5 y 7, `args[3]` es cadena, y `args[4]` es cadena y está en
      `OPERACIONES_ODOO` (comparación estricta y sensible a mayúsculas).
  - Ruta `/web/dataset/call_kw`:
    - las claves de `params` ⊆ `model`, `method`, `args` y `kwargs`;
    - `model` es cadena;
    - `method` es cadena y está en `OPERACIONES_ODOO`.
  - Cualquier otra forma → `PeticionRechazada(OperacionNoPermitida, $host)`.
- `json_encode($cuerpo, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE)` va **sin** `JSON_THROW_ON_ERROR`. Si
  devuelve `false`, lanza `new InvalidArgumentException('El cuerpo de postJsonRpc no se puede codificar como JSON.')`,
  sin `previous`.
- El docblock de `postJsonRpc` cambia: el paquete ata la credencial al host de la API y solo deja pasar autenticar y
  las cuatro operaciones de lectura. Los modelos y el subconjunto de métodos los impone quien llama.

Tests en `tests/ClienteHttpSeguroTest.php`:

Debajo de `resolvedorPublico()` (antes del primer `it`, porque los datasets las usan al cargar el archivo), agrega:
```php
function rrsOdooAutenticar(string $clave = 'clave-odoo-secreta'): array
{
    return ['jsonrpc' => '2.0', 'method' => 'call', 'id' => 1, 'params' => ['service' => 'common', 'method' => 'authenticate', 'args' => ['db', 'u', $clave, []]]];
}

function rrsOdooLlamar(string $operacion, string $modelo = 'product.template'): array
{
    return ['jsonrpc' => '2.0', 'method' => 'call', 'id' => 1, 'params' => ['service' => 'object', 'method' => 'execute_kw', 'args' => ['db', 2, 'clave-odoo-secreta', $modelo, $operacion, [], []]]];
}

function rrsOdooCallKw(string $operacion): array
{
    return ['jsonrpc' => '2.0', 'method' => 'call', 'id' => 1, 'params' => ['model' => 'product.template', 'method' => $operacion, 'args' => [], 'kwargs' => []]];
}

function rrsOdooCon(array $cuerpo, array $cambios): array
{
    return array_replace_recursive($cuerpo, $cambios);
}

/** Argumentos de los marcos propios del cliente (y de json_encode) en la traza: ahí no puede estar la clave. */
function rrsArgumentosDeLaTraza(Throwable $e): string
{
    $propios = array_values(array_filter($e->getTrace(), static fn (array $marco): bool => ($marco['class'] ?? '') === ClienteHttpSeguro::class || ($marco['function'] ?? '') === 'json_encode'));
    expect($propios)->not->toBe([]);

    return print_r(array_map(static fn (array $marco): array => $marco['args'] ?? [], $propios), true);
}
```

Reemplaza el test «el cuerpo de postJsonRpc tampoco aparece al volcar la solicitud final» por:
```php
it('el cuerpo de postJsonRpc tampoco aparece al volcar la solicitud final', function () {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/jsonrpc', new RespuestaCruda(200, ['content-type' => ['application/json']], '{"result":1}', RRS_PUBLICA));
    (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc']);
    $final = $t->solicitudes[0];
    ob_start();
    var_dump($final);

    foreach ([(string) ob_get_clean(), print_r($final, true), var_export($final, true), (string) json_encode($final)] as $volcado) {
        expect($volcado)->not->toContain('clave-odoo-secreta');
    }
    expect(fn () => serialize($final))->toThrow(LogicException::class);
});
```

Reemplaza los cuatro tests de `postJsonRpc`, desde «postJsonRpc solo admite las rutas declaradas…» hasta «el rechazo de
postJsonRpc no filtra el cuerpo», ambos incluidos, por:
```php
it('postJsonRpc solo admite las rutas declaradas, y el llamador solo puede declarar las de Odoo', function () {
    $t = new TransporteFalso;
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);
    $post = fn (string $base, string $ruta, array $rutas = ['/jsonrpc']) => $cliente->postJsonRpc(permitidos(), (string) parse_url($base, PHP_URL_HOST), $base, $ruta, rrsOdooAutenticar(), $rutas);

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

it('postJsonRpc ata la credencial al host de la API', function () {
    $t = new TransporteFalso;
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);

    expect(Rechazo::de(fn () => $cliente->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://www.ejemplo.cl', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and(Rechazo::de(fn () => $cliente->postJsonRpc(permitidos(), 'no es un host', 'https://ejemplo.cl', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::CredencialFueraDeHost)
        ->and(Rechazo::de(fn () => $cliente->postJsonRpc(permitidos(), 'cdn.otro.com', 'https://cdn.otro.com', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::HostNoPermitido)
        ->and($t->solicitudes)->toBe([]);

    $t->responder('https://tienda.ejemplo.cl/jsonrpc', new RespuestaCruda(200, ['content-type' => ['application/json']], '{"result":2}', RRS_PUBLICA));
    expect($cliente->postJsonRpc(permitidos(), 'Tienda.Ejemplo.CL', 'https://tienda.ejemplo.cl', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc'])->cuerpo)->toBe('{"result":2}')
        ->and($t->solicitudes)->toHaveCount(1)
        ->and((new ReflectionMethod(ClienteHttpSeguro::class, 'postJsonRpc'))->getParameters()[1]->getName())->toBe('hostDeLaApi');
});

it('postJsonRpc solo deja pasar autenticar y las operaciones de lectura de Odoo', function (array $cuerpo, string $ruta, ?MotivoDeRechazo $esperado) {
    $t = new TransporteFalso;

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', $ruta, $cuerpo, ClienteHttpSeguro::RUTAS_JSON_RPC)))
        ->toBe($esperado)
        ->and($t->solicitudes)->toHaveCount($esperado === null ? 1 : 0);
})->with([
    'autenticar' => [rrsOdooAutenticar(), '/jsonrpc', null],
    'search_read' => [rrsOdooLlamar('search_read'), '/jsonrpc', null],
    'read' => [rrsOdooLlamar('read'), '/jsonrpc', null],
    'fields_get' => [rrsOdooLlamar('fields_get'), '/jsonrpc', null],
    'search_count' => [rrsOdooLlamar('search_count'), '/jsonrpc', null],
    'call_kw search_read' => [rrsOdooCallKw('search_read'), '/web/dataset/call_kw', null],
    'write' => [rrsOdooLlamar('write'), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'unlink' => [rrsOdooLlamar('unlink', 'res.users'), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'create' => [rrsOdooLlamar('create'), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'mayúsculas' => [rrsOdooLlamar('SEARCH_READ'), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'operación no cadena' => [rrsOdooCon(rrsOdooLlamar('search_read'), ['params' => ['args' => [4 => ['search_read']]]]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'modelo no cadena' => [rrsOdooCon(rrsOdooLlamar('search_read'), ['params' => ['args' => [3 => 7]]]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'common con execute_kw' => [rrsOdooCon(rrsOdooLlamar('search_read'), ['params' => ['service' => 'common']]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'object con authenticate' => [rrsOdooCon(rrsOdooAutenticar(), ['params' => ['service' => 'object']]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'servicio db' => [rrsOdooCon(rrsOdooAutenticar(), ['params' => ['service' => 'db', 'method' => 'list']]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'common version' => [rrsOdooCon(rrsOdooAutenticar(), ['params' => ['method' => 'version']]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'authenticate con 3 args' => [['jsonrpc' => '2.0', 'method' => 'call', 'params' => ['service' => 'common', 'method' => 'authenticate', 'args' => ['db', 'u', 'k']]], '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'execute_kw con 4 args' => [['jsonrpc' => '2.0', 'method' => 'call', 'params' => ['service' => 'object', 'method' => 'execute_kw', 'args' => ['db', 2, 'k', 'product.template']]], '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'args no lista' => [rrsOdooCon(rrsOdooAutenticar(), ['params' => ['args' => ['x' => 1]]]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'clave extra en params' => [rrsOdooCon(rrsOdooAutenticar(), ['params' => ['kwargs' => []]]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'clave extra arriba' => [rrsOdooCon(rrsOdooAutenticar(), ['extra' => 1]), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'sin params' => [['jsonrpc' => '2.0', 'method' => 'call'], '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'jsonrpc 1.0' => [rrsOdooCon(rrsOdooAutenticar(), ['jsonrpc' => '1.0']), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'método notify' => [rrsOdooCon(rrsOdooAutenticar(), ['method' => 'notify']), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'call_kw write' => [rrsOdooCallKw('write'), '/web/dataset/call_kw', MotivoDeRechazo::OperacionNoPermitida],
    'call_kw con service' => [rrsOdooCon(rrsOdooCallKw('read'), ['params' => ['service' => 'object']]), '/web/dataset/call_kw', MotivoDeRechazo::OperacionNoPermitida],
    'autenticar por call_kw' => [rrsOdooAutenticar(), '/web/dataset/call_kw', MotivoDeRechazo::OperacionNoPermitida],
    'call_kw por /jsonrpc' => [rrsOdooCallKw('read'), '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
    'vacío' => [[], '/jsonrpc', MotivoDeRechazo::OperacionNoPermitida],
]);

it('postJsonRpc envía JSON por POST a la IP fijada, sin seguir redirecciones', function () {
    $t = (new TransporteFalso)
        ->responder('https://ejemplo.cl/jsonrpc', new RespuestaCruda(200, ['content-type' => ['application/json']], '{"result":1}', RRS_PUBLICA))
        ->responder('https://www.ejemplo.cl/web/dataset/call_kw', TransporteFalso::redireccion('https://www.ejemplo.cl/web/login'));
    $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);
    $cuerpo = rrsOdooCon(rrsOdooLlamar('search_read'), ['params' => ['args' => [5 => [['name', '=', 'ñ/x']]]]]);

    $r = $cliente->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', $cuerpo, ['/jsonrpc']);

    expect($r->cuerpo)->toBe('{"result":1}')
        ->and($t->solicitudes[0]->metodo)->toBe(MetodoDeTransporte::PostJson)
        ->and($t->solicitudes[0]->ip)->toBe(RRS_PUBLICA)
        ->and($t->solicitudes[0]->cuerpoJson())->toBe(json_encode($cuerpo, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE))
        ->and($t->solicitudes[0]->cuerpoJson())->toContain('"ñ/x"')
        ->and($t->cabecerasDe(0))->toContain('Content-Type: application/json')
        ->and(Rechazo::de(fn () => $cliente->postJsonRpc(permitidos(), 'www.ejemplo.cl', 'https://www.ejemplo.cl', '/web/dataset/call_kw', rrsOdooCallKw('search_read'), ['/jsonrpc', '/web/dataset/call_kw'])))->toBe(MotivoDeRechazo::RespuestaInesperada)
        ->and($t->solicitudes)->toHaveCount(2);
});

it('postJsonRpc corta el cuerpo de más de 64 KiB y aplica las mismas reglas de IP', function () {
    $t = new TransporteFalso;
    $grande = rrsOdooCon(rrsOdooLlamar('search_read'), ['params' => ['args' => [5 => [str_repeat('a', 65536)]]]]);

    expect(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', $grande, ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::CuerpoDePeticionExcedeTope)
        ->and(Rechazo::de(fn () => (new ClienteHttpSeguro(resolvedorPublico(['ejemplo.cl' => [['169.254.169.254']]]), $t))->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc'])))
        ->toBe(MotivoDeRechazo::IpProhibida)
        ->and($t->solicitudes)->toBe([]);
});

it('el rechazo de postJsonRpc no filtra el cuerpo', function () {
    $t = (new TransporteFalso)->responder('https://ejemplo.cl/jsonrpc', TransporteFalso::redireccion('/x'));

    try {
        (new ClienteHttpSeguro(resolvedorPublico(), $t))->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', rrsOdooAutenticar(), ['/jsonrpc']);
        $this->fail('debió rechazar');
    } catch (PeticionRechazada $e) {
        expect($e->motivo)->toBe(MotivoDeRechazo::RespuestaInesperada)
            ->and($e->getMessage())->not->toContain('clave-odoo-secreta');
    }
});

it('la clave de postJsonRpc no queda en los argumentos de la traza, ni con zend.exception_ignore_args=0', function () {
    $anterior = ini_set('zend.exception_ignore_args', '0');

    try {
        expect(ini_get('zend.exception_ignore_args'))->toBe('0');
        $t = (new TransporteFalso)->responder('https://ejemplo.cl/jsonrpc', TransporteFalso::redireccion('/x'));
        $cliente = new ClienteHttpSeguro(resolvedorPublico(), $t);

        foreach ([[rrsOdooAutenticar(), MotivoDeRechazo::RespuestaInesperada], [rrsOdooLlamar('unlink'), MotivoDeRechazo::OperacionNoPermitida]] as [$cuerpo, $motivo]) {
            try {
                $cliente->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', $cuerpo, ['/jsonrpc']);
                $this->fail('debió rechazar');
            } catch (PeticionRechazada $e) {
                $argumentos = rrsArgumentosDeLaTraza($e);
                expect($e->motivo)->toBe($motivo)
                    ->and($argumentos)->not->toContain('clave-odoo-secreta')
                    ->and($argumentos)->toContain('SensitiveParameterValue');
            }
        }

        $malo = rrsOdooCon(rrsOdooAutenticar(), ['params' => ['args' => [1 => "\xB1\x31"]]]);
        try {
            $cliente->postJsonRpc(permitidos(), 'ejemplo.cl', 'https://ejemplo.cl', '/jsonrpc', $malo, ['/jsonrpc']);
            $this->fail('debió rechazar');
        } catch (InvalidArgumentException $e) {
            $argumentos = rrsArgumentosDeLaTraza($e);
            expect($e->getPrevious())->toBeNull()
                ->and($e->getMessage())->toBe('El cuerpo de postJsonRpc no se puede codificar como JSON.')
                ->and($argumentos)->not->toContain('clave-odoo-secreta')
                ->and($argumentos)->toContain('SensitiveParameterValue');
        }
    } finally {
        ini_set('zend.exception_ignore_args', $anterior === false ? '1' : $anterior);
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura-endurecer 4 --rojo 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest tests/ClienteHttpSeguroTest.php'`
- Verde: `bash $S/verificar.sh rescate-red-segura-endurecer 4 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'` → la suite completa con 0 fallidos.
- Commit: `fix(red-segura): postJsonRpc ata la clave al host de la API, solo admite lecturas de Odoo y no la deja en la traza`.

## Tarea 5: escáner de salidas exportado (`src/Arquitectura`, `bin/red-segura-escanear`) y reglas contra las evasiones

Archivos:
- `src/Arquitectura/EscanerDeSalidas.php` (nuevo);
- `bin/red-segura-escanear` (nuevo y ejecutable: `git update-index --chmod=+x`);
- `composer.json` (`"bin": ["bin/red-segura-escanear"]`, después de `autoload-dev`);
- `tests/Soporte/EscanerDeSalidas.php` (se borra con `git rm`);
- `tests/SalidaUnicaTest.php`;
- `tests/Fixtures/evasiones.php.txt` (nuevo);
- `tests/Arquitectura/EscanerCliTest.php` (nuevo).

Código. `Hefesto\RedSegura\Arquitectura\EscanerDeSalidas` parte de la clase actual de `tests/Soporte`, movida con
`git mv` y luego editada. Sin dependencias:
- API:
  - `violaciones(string $dir, array $permitidos): list<string>`;
  - `violacionesEnTexto(string $codigo, string $archivo, array $permitidos): list<string>`;
  - `principal(list<string> $argumentos, resource $salida, resource $error): int`.
  `$permitidos` es `array{curl?: list<string>, archivos?: list<string>, literales?: list<string>}`, con rutas
  relativas a `$dir`. El formato de cada violación es el de hoy: `"{archivo}:{línea} {regla}"`.
- `violaciones()` no entra en ningún directorio llamado `vendor`, `node_modules` ni `.git`.
- Listas:
  - `FUNCIONES_DE_RED` = las actuales + `mail`, `mb_send_mail`, `imap_open`, `ldap_connect`.
  - `FUNCIONES_DE_ARCHIVO` = las actuales + `gzopen`, `gzfile`, `readgzfile`, `opendir`, `scandir`, `dir`,
    `get_meta_tags`.
  - `PREFIJOS_DE_FUNCION`: `curl_` (lo levanta `curl`), `ftp_`, `ssh2_` y `socket_`.
  - `NOMBRES_PROPIOS` = los actuales + `SoapClient`.
  - `AMBIGUAS = ['file', 'copy', 'system', 'exec', 'mail', 'dir']`.
- Reglas sobre tokens no ignorables:
  1. Nombres de clase y prefijos de paquete: como hoy.
  2. **Llamada:** un nombre seguido de `(` se marca si el token anterior no es `->`, `?->`, `::`, `T_FUNCTION` ni
     `T_NEW`. `T_NEW` es nuevo: `new File(...)` no es la función `file`.
  3. **`use function`:** todo nombre que venga después de `T_USE T_FUNCTION`, hasta el `;` (incluidos los grupos
     `{a, b}`), se marca si es prohibido, aunque no lo siga `(`. El alias después de `T_AS` no se mira.
  4. **Cadenas:** una racha de `T_CONSTANT_ENCAPSED_STRING` unidas por `.` se pliega a un solo valor, sin comillas,
     con `stripcslashes` si es de comillas dobles, y comparado en minúsculas. Se evalúa una vez, en la línea del primer
     literal de la racha. Se marca como `"{nombre} (en cadena)"`:
     - si es una función prohibida, o empieza por un prefijo de función, **y no** está en `AMBIGUAS`;
     - o si está en `AMBIGUAS` y la racha está en posición de callable: la sigue `(` (`'copy'($u)`), o es el primer
       argumento (la precede `(`, y a esta un nombre) de `call_user_func`, `call_user_func_array`,
       `forward_static_call`, `forward_static_call_array`, `array_map`, `register_shutdown_function`,
       `fromCallable` (sin distinguir mayúsculas) o de `new ReflectionFunction`.
     Las categorías `curl` y `archivos` respetan sus permisos, igual que en la regla 2. Un archivo en `literales` salta
     esta regla entera.
  5. **`include`/`require`** (`T_INCLUDE`, `T_INCLUDE_ONCE`, `T_REQUIRE`, `T_REQUIRE_ONCE`): si el siguiente token,
     saltando un `(` opcional, es un literal que contiene `://`, se marca `include con URL`.
- `principal()`:
  - Uso: `red-segura-escanear <dir> [--curl=<ruta>]... [--archivos=<ruta>]... [--literales=<ruta>]...`.
  - Sin `<dir>`, con más de un `<dir>`, con un `<dir>` que no es directorio o con una opción desconocida, escribe el
    uso en `$error` y devuelve 2.
  - Con violaciones, escribe una por línea en `$salida` y devuelve 1. Sin violaciones, no escribe nada y devuelve 0.
- `bin/red-segura-escanear`, tal cual:
```php
#!/usr/bin/env php
<?php

declare(strict_types=1);

require_once dirname(__DIR__).'/src/Arquitectura/EscanerDeSalidas.php';

exit(\Hefesto\RedSegura\Arquitectura\EscanerDeSalidas::principal(array_values(array_slice($argv, 1)), STDOUT, STDERR));
```

`tests/Fixtures/evasiones.php.txt` (nuevo, tal cual; los números de línea importan):
```
<?php
namespace Evasion;
use function curl_init as abrir;
use function \fsockopen;
final class Y { public function f(string $u): void
{
    $f = 'file_get_'.'contents';
    call_user_func('fsockopen', 'h', 80);
    gzopen('https://h/x', 'r');
    $s = new \SoapClient($u);
    opendir('ftp://h/');
    ftp_connect('h');
    $c = \Closure::fromCallable('stream_socket_client');
    call_user_func_array('copy', [$u, '/x']);
    array_map('file', [$u]);
    include 'https://h/x.php';
    mail('a@b', 's', 'm');
    $g = "readgz" . "file";
    scandir('ftp://h/');
    \Closure::fromCallable('exec');
    'copy'($u, '/x');
    readgzfile($u);
    gzfile($u);
    require_once('ftp://h/y.php');
    $ok = ['file' => 1, 'copy' => 'system', 'exec' => 'mail'];
    $this->copy($u);
    Foo::file();
    $x = new File($u);
}}
```

`tests/SalidaUnicaTest.php` (reemplazo completo):
```php
<?php

declare(strict_types=1);

use Hefesto\RedSegura\Arquitectura\EscanerDeSalidas;

it('solo TransporteCurl habla con la red', function () {
    // ListaDeSufijos lee solo su archivo fijo de resources/psl; el escáner lee el código que escanea y trae los nombres en cadenas.
    expect(EscanerDeSalidas::violaciones(dirname(__DIR__).'/src', [
        'curl' => ['Transporte/TransporteCurl.php'],
        'archivos' => ['Psl/ListaDeSufijos.php', 'Arquitectura/EscanerDeSalidas.php'],
        'literales' => ['Arquitectura/EscanerDeSalidas.php'],
    ]))->toBe([]);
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

it('el escáner detecta las evasiones de la auditoría y no marca nombres que no llaman a nada', function () {
    $violaciones = EscanerDeSalidas::violacionesEnTexto((string) file_get_contents(__DIR__.'/Fixtures/evasiones.php.txt'), 'evasion.php', []);

    expect($violaciones)->toBe([
        'evasion.php:3 curl_init', 'evasion.php:4 fsockopen', 'evasion.php:7 file_get_contents (en cadena)',
        'evasion.php:8 fsockopen (en cadena)', 'evasion.php:9 gzopen', 'evasion.php:10 SoapClient',
        'evasion.php:11 opendir', 'evasion.php:12 ftp_connect', 'evasion.php:13 stream_socket_client (en cadena)',
        'evasion.php:14 copy (en cadena)', 'evasion.php:15 file (en cadena)', 'evasion.php:16 include con URL',
        'evasion.php:17 mail', 'evasion.php:18 readgzfile (en cadena)', 'evasion.php:19 scandir',
        'evasion.php:20 exec (en cadena)', 'evasion.php:21 copy (en cadena)', 'evasion.php:22 readgzfile',
        'evasion.php:23 gzfile', 'evasion.php:24 include con URL',
    ]);
});

it('los permisos por archivo siguen valiendo para las reglas nuevas', function () {
    $codigo = "<?php\nuse function curl_init as abrir;\n\$f = 'curl_'.'exec';\nfile_get_contents(\$u);\n\$g = 'file_get_contents';\n";

    expect(EscanerDeSalidas::violacionesEnTexto($codigo, 'a.php', ['curl' => ['a.php'], 'archivos' => ['a.php']]))->toBe([])
        ->and(EscanerDeSalidas::violacionesEnTexto($codigo, 'a.php', ['curl' => ['a.php'], 'archivos' => ['a.php'], 'literales' => ['a.php']]))->toBe([])
        ->and(EscanerDeSalidas::violacionesEnTexto($codigo, 'a.php', []))->toBe([
            'a.php:2 curl_init', 'a.php:3 curl_exec (en cadena)', 'a.php:4 file_get_contents', 'a.php:5 file_get_contents (en cadena)',
        ]);
});
```

`tests/Arquitectura/EscanerCliTest.php` (nuevo, tal cual):
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

function rrsDirEscaner(): string
{
    $dir = dirname(__DIR__).'/build/escaner-'.bin2hex(random_bytes(4));
    mkdir($dir.'/vendor/x', 0o700, true);

    return $dir;
}

function rrsBorrarDir(string $dir): void
{
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($dir, FilesystemIterator::SKIP_DOTS), RecursiveIteratorIterator::CHILD_FIRST) as $f) {
        $f->isDir() ? rmdir($f->getPathname()) : unlink($f->getPathname());
    }
    rmdir($dir);
}

function rrsEscanear(array $argumentos): Process
{
    $p = new Process([PHP_BINARY, dirname(__DIR__, 2).'/bin/red-segura-escanear', ...$argumentos]);
    $p->run();

    return $p;
}

it('el comando marca las salidas prohibidas, salta vendor y sale con 1', function () {
    $dir = rrsDirEscaner();
    try {
        file_put_contents($dir.'/Malo.php', "<?php\n\$f = 'file_get_'.'contents';\n");
        file_put_contents($dir.'/vendor/x/Ajeno.php', "<?php\ncurl_init();\n");
        $p = rrsEscanear([$dir]);

        expect($p->getExitCode())->toBe(1)
            ->and($p->getOutput())->toBe("Malo.php:2 file_get_contents (en cadena)\n");
    } finally {
        rrsBorrarDir($dir);
    }
});

it('el comando respeta los permisos y sin violaciones sale con 0 y no escribe nada', function () {
    $dir = rrsDirEscaner();
    try {
        file_put_contents($dir.'/Lector.php', "<?php\nfile_get_contents(__DIR__.'/datos.txt');\n");
        $p = rrsEscanear([$dir, '--archivos=Lector.php']);

        expect($p->getExitCode())->toBe(0)->and($p->getOutput())->toBe('');
    } finally {
        rrsBorrarDir($dir);
    }
});

it('el comando mal usado sale con 2', function (array $argumentos) {
    $dir = rrsDirEscaner();
    try {
        $argumentos = array_map(static fn (string $a): string => str_replace('{dir}', $dir, $a), $argumentos);
        $p = rrsEscanear($argumentos);

        expect($p->getExitCode())->toBe(2)->and($p->getErrorOutput())->toContain('red-segura-escanear <dir>');
    } finally {
        rrsBorrarDir($dir);
    }
})->with([
    'sin directorio' => [[]],
    'no es directorio' => [['{dir}/no-existe']],
    'opción desconocida' => [['{dir}', '--nada=1']],
    'dos directorios' => [['{dir}', '{dir}']],
]);

it('composer.json publica el comando', function () {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($composer['bin'])->toBe(['bin/red-segura-escanear'])
        ->and(is_executable(dirname(__DIR__, 2).'/bin/red-segura-escanear'))->toBeTrue();
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rescate-red-segura-endurecer 5 --rojo 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest tests/SalidaUnicaTest.php tests/Arquitectura'`
- Verde: `bash $S/verificar.sh rescate-red-segura-endurecer 5 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'` → la suite completa con 0 fallidos.
- Commit: `feat(red-segura): escáner de salidas exportable (bin/red-segura-escanear) que cierra las evasiones por alias, cadenas e include`.

## Tarea 6: README y verificación final del paquete

Archivos: `README.md` del paquete. Sin test nuevo: la tarea solo documenta y verifica.

Cambios en `README.md`:
- `crear(array $redesPropias, ...)`: es obligatorio, explica qué va en él (IP públicas del VPS y subredes
  WireGuard/Contabo), por qué (horquilla) y que vacío lanza una excepción.
- `postJsonRpc`:
  - la firma nueva, con `$hostDeLaApi`;
  - la lista cerrada del paquete (`authenticate` y `execute_kw`, con `search_read`, `read`, `fields_get` y
    `search_count`);
  - la regla «quien llama achica, el paquete pone el techo».
  Borra «El paquete no mira el contenido del cuerpo» y la viñeta «No valida los métodos de Odoo».
- `porArchivo(string $dominio, string $desafioSha256, string $agente)`: solo baja a http con `tls_fallido` o
  `conexion_rechazada`, nunca con `certificado_invalido`. El ejemplo del portal usa la firma nueva y
  `ClienteHttpSeguro::crear(config('red_segura.redes_propias'))`.
- Tabla de motivos: `certificado_invalido` y `redireccion_a_http` van en «no»; `conexion_rechazada` va en «sí».
  La frase «Solo `tls_fallido` autoriza un respaldo…» se corrige a `tls_fallido` o `conexion_rechazada`.
- «Qué garantiza»:
  - el transporte revalida la IP aunque lo llame otro código;
  - de https a http no se sigue;
  - la Basic solo va a hosts de documentos.
- Sección nueva «Candado de salida única en tu repo»:
  `vendor/bin/red-segura-escanear app --archivos=<ruta>...` en el CI. Explica que sale con 1 si hay violaciones.
  Explica también lo que **no** detecta: nombres armados en tiempo de ejecución (`sprintf`, `strrev`,
  `base64_decode`), un nombre ambiguo (`file`, `copy`, `system`, `exec`, `mail`, `dir`) guardado en una variable y
  llamado después, y los envoltorios de stream en funciones de stat (`file_exists('ftp://…')`). Por eso
  `allow_url_fopen=0` y nftables siguen siendo obligatorios.
- «Qué no garantiza»: el respaldo por http de la verificación por archivo sigue expuesto a un atacante en el camino
  que pueda cortar el 443 (spec §7.4). Se acepta, porque el TXT es el método recomendado.

Verificación (cada comando con su número y además como `final`, en este orden):
1. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'`
   y `bash $S/verificar.sh rescate-red-segura-endurecer final 'cd packages/hefesto-red-segura && php -d memory_limit=1G vendor/bin/pest'`
   → 0 fallidos y `skipped` = 0.
2. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'cd packages/hefesto-red-segura && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'`
   y lo mismo con `final` → `[OK] No errors`.
3. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'cd packages/hefesto-red-segura && vendor/bin/pint --test src tests bin'`
   y lo mismo con `final` → sin archivos a corregir.
4. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'gitleaks dir --no-banner --redact packages/hefesto-red-segura'`
   y lo mismo con `final` → `no leaks found`.
5. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'red-team-fuzzer .'` y lo mismo con `final` → salida 0.
6. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'universal-pattern-detector --with-semgrep .'` y lo mismo
   con `final` → salida 0.
7. `bash $S/verificar.sh rescate-red-segura-endurecer 6 'packages/hefesto-red-segura/bin/red-segura-escanear packages/hefesto-red-segura/src --curl=Transporte/TransporteCurl.php --archivos=Psl/ListaDeSufijos.php --archivos=Arquitectura/EscanerDeSalidas.php --literales=Arquitectura/EscanerDeSalidas.php'`
   y lo mismo con `final` → salida 0: el comando publicado da lo mismo que el test.

Commit: `docs(red-segura): README con redes propias obligatorias, lista cerrada de Odoo y el escáner para los consumidores`.

## Reglas para el constructor

- Construye `sonnet`, con TDD por tarea. Primero van los tests y el soporte **tal cual están en este plan**: son el
  contrato y no se cambian. El orden es:
  1. `verificar.sh … N --rojo`;
  2. el código;
  3. `verificar.sh … N`;
  4. el commit `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>` (los archivos
     nuevos van antes con `git add`), en español y sin atribución a IA.
- **Lo pesado va por `~/bin/carga-segura`, pero por fuera:**
  `~/bin/carga-segura rrse-<N> -- bash $S/verificar.sh rescate-red-segura-endurecer <N> '<cmd>'`. Los comandos dentro
  de `verificar.sh` van **sin** `carga-segura`, y nunca se anida uno dentro de otro. No lances nada si `free -g` da
  menos de 8 GB disponibles o si la carga pasa de 30: espera.
- Nada en `/tmp`: los temporales van en `packages/hefesto-red-segura/tests/build/`, que git ignora. Sin push, PR ni
  merge. No leas `.env`.
- `declare(strict_types=1);` en todo PHP nuevo. PHPStan nivel 8 y `pint --test` en verde en lo que toques. Sin
  `@phpstan-ignore` en `src/`.
- **Ningún test sale a Internet.** `SoloLoopbackDePrueba` y `TransporteHaciaServidorLocal` viven solo en
  `tests/Soporte/`. Nunca agregues a `src/`, a `config/` ni al entorno una lista de IP «de prueba», un validador
  permisivo, un valor por omisión para el validador de `TransporteCurl` ni un interruptor que relaje `RedesProhibidas`.
- `#[\SensitiveParameter]` va en todo parámetro que reciba el cuerpo de `postJsonRpc` o una parte de él. Ningún mensaje
  de excepción lleva el cuerpo, la URL completa, cabeceras ni `curl_error`.
- Si la autoverificación del escáner (`SalidaUnicaTest`, primer test) marca algo en `src/`:
  - si es un falso positivo de las reglas nuevas, se corrige **la regla**, siempre que el test de evasiones siga
    exacto;
  - si es una salida real, se corrige el código.
  Nunca se agrega una ruta a `curl`, `archivos` o `literales` más allá de las del plan.
- No toques `packages/hefesto-rescate`, el `composer.json` ni el `composer.lock` de la raíz, ni los planes de
  `.superpowers/minimax/rescate-red-segura*`. Las dependencias de `require` no cambian; `EsqueletoTest` lo fija.
- Si `red-team-fuzzer` o `universal-pattern-detector` marcan como alto algo del soporte de tests (las fixtures `.txt`,
  `ServidorLocal`, `ServidorTls` o `EscanerCliTest`), no debilites el código ni borres el test: agrega la exclusión
  que admita la herramienta para esa ruta exacta, con el porqué en el commit. Si no la admite, escribe `bloqueo.md`.
  Un hallazgo en `src/` o en `bin/` se corrige siempre.
- Si un hecho de curl de este plan no se cumple en tu ejecución (errno 35, 60 o 7), no lo «arregles» en el test:
  escribe `bloqueo.md` con la salida.

## Fuera de alcance

- **B-7**: lo cubre el plan `rescate-red-segura-b` (`plan.md:591-596`), que deja el `Desafio::coincide` del motor
  como un envoltorio del paquete y borra el test viejo. Ya está explícito; no se agrega nada.
- **Lo que el plan B tiene que ajustar por este plan.** Este plan va primero; B aún no se construye. El coordinador se
  lo pasa a quien revise B antes de sellarlo:
  - `plan.md:371` (y `:382`, «igual que odooAutenticar»): la llamada pasa a ser
    `postJsonRpc(hostsDe($r), $dominio, 'https://'.$dominio, '/jsonrpc', $cuerpo, ['/jsonrpc'], agente)`. El segundo
    argumento es el host que el cliente aprobó para la credencial: el dominio del rescate, normalizado.
  - `plan.md:566`: `porArchivo(dominio, sha, ClienteDeOrigen::agenteDeUsuario(id))`, sin `hostsDe`.
  - `plan.md:553` y el test de `:683-694`:
    - `certificado_invalido` también va a `OrigenSinHttps`. La clave no salió, porque curl corta antes de enviar.
      Si B prefiere otro resultado, que lo decida su arquitecto, pero no puede caer en «se propaga» sin decirlo.
    - En el dataset de «se propaga», `ErrorDeTransporte` sigue y se agrega `ConexionRechazada`.
  - El proveedor de servicios de B que construya el cliente con `crear()` tiene que pasarle
    `config('red_segura.redes_propias')`, que no puede estar vacío.
  - `METODOS_ODOO` de B (`:354`) ya es un subconjunto de `OPERACIONES_ODOO`, así que no cambia.
- **Portal (`hefesto-portal`, dev-75):** adopta las firmas nuevas de `porArchivo` y `crear` y corre
  `bin/red-segura-escanear` en su CI. El traductor y `hefesto-rescate` también lo agregan a su CI. Cada repo, en su
  carril.
- **infra-contabo:** publica en la configuración de las islas `rescate` y `portal` las IP públicas del VPS y las
  subredes WireGuard (`red_segura.redes_propias`). Mantiene `allow_url_fopen=0` y nftables. Va en el traspaso de
  infra-contabo.
- Detectar nombres de función armados en tiempo de ejecución (`sprintf`, `strrev`, decodificaciones) o funciones de
  stat con envoltorios. Ningún escáner estático lo prueba. Queda documentado en el README como límite.
- Push, PR, merge y despliegue.

PLAN_LISTO
