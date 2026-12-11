# Plan sitios-dominio: consulta de disponibilidad de dominios (.cl por whois de NIC Chile, el resto por Namecheap) con isla en /dominio/

## Datos de cliente: no

## Contexto fijo (vale para todo el plan)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Estado sellado del plan: `$ST=/home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/<slug>`;
  la base real es `$(cat $ST/base.txt)`. Toda comprobación «no se tocó astro-front» usa esa base, nunca `HEAD~N`.
- Repo `next-ia`, worktree `~/ai-worktrees/next-ia-sitios`, rama `feature/next-ia-sitios`. Todas las rutas de
  este plan son relativas a la raíz del worktree. Los comandos de verificación corren desde esa raíz.
- Spec: `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md`. Catálogo fuente:
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`. Diseño aprobable (referencia visual, no
  código): https://claude.ai/artifact/EtCyHV33UNkXdedxQHTtUE
- Base acordada con César: `68fa4b71492a2600443559a1321a1284f63df146` más los commits de documentación de la
  spec. El estado sellado guarda la base real en `base.txt`.
- **El repo no tiene remoto ni CI de GitHub.** Toda la verificación es local con `verificar.sh`. No hay
  `ci-github.sh` para este plan. Prohibido `git push`, PR y merge.
- **Prohibido editar cualquier archivo bajo `astro-front/`.** La verificación final lo comprueba con
  `B=$(cat $ST/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"`.
- Marca: «Powered by Hefesto» (en el logo de Next-IA) y «Una plataforma de Hefesto» en el pie son las únicas
  menciones de Hefesto; no se agregan otras en el texto visible.
- Los tests TypeScript compilan con `noUncheckedIndexedAccess` (heredado de `astro-front/tsconfig.json`): usar
  guardas o `!` en accesos indexados.
- Commits: uno por tarea, `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a IA.
- Versiones reales (no asumir otras): Laravel `^13.17`, Filament `^5.12.2`, Pest `^4.7`, PHP `^8.4`, Astro
  `^7.4.14`, React `^19.3.1`, Tailwind `^4.3.5`, Vitest `^5.1.2`, TypeScript `^5.9.3`.

## Límites del constructor

- Sin Docker ni Podman; no inspecciones contenedores ajenos.
- No leas `.env` ni archivos de credenciales; los valores secretos viven en `.env` y en este plan solo aparecen
  como nombres de variable. Ningún secreto en código, tests, commits ni logs.
- `verificacion.txt` lo escribe solo `verificar.sh`; nunca lo edites a mano. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas queda fijo: Pest para PHP (`filament-admin`, SQLite `:memory:` de `phpunit.xml`), Vitest
  para TypeScript (`astro-sitios`). No cambies `phpunit.xml` ni la configuración de Vitest salvo que la tarea lo
  diga.
- Comandos pesados (instalación de dependencias, build, suites) por `~/bin/carga-segura <nombre> -- <cmd>`.
- Dependencias: `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`
  y `~/bin/carga-segura npm -- npm ci --prefix astro-sitios` (después de que exista su `package-lock.json`).
  No agregues paquetes que el plan no nombre.
- Si algo del plan resulta imposible o contradice el código real, escribe `bloqueo.md` con el motivo exacto y
  continúa con las tareas independientes.
- Un `verificar.sh <slug> N` por cada `## Tarea N`, más `verificar.sh <slug> final` con los escáneres.

## Hefesto UI: qué reutilizar y qué no inventar

- **Tokens:** solo las variables `--hf-*` de `astro-sitios/src/styles/global.css` (copiadas de Next-IA en
  `sitios-astro-scaffold`). Paleta Hefesto UI naranja/cian de Next-IA: acción `--hf-accent` (#f97316) con texto
  `--hf-on-accent`, información `--hf-ia`/`--hf-ia-strong`, estados `--hf-success|warning|danger`. Prohibido
  escribir un color hexadecimal nuevo en un componente o página: si falta un tono, `bloqueo.md`.
- **Primitivas React** (islas): `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx`
  y `src/lib/utils.ts`, copiadas tal cual de `astro-front` en el commit base. No se crean primitivas nuevas ni se
  editan estas salvo para importar rutas.
- **Patrones visuales de Hefesto UI** (en `.astro`): tarjeta = `--hf-surface` + borde `--hf-border` + radio
  `--hf-radius-lg`; fila de estado = franja izquierda de 3 px con el color del estado **más** el texto del estado
  (el color nunca va solo); cifras y códigos en `--hf-font-mono` con `font-variant-numeric: tabular-nums`; foco
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`.
- **Panel Filament:** recursos nuevos bajo el panel existente, con `hefesto/laravel-ui` ya instalado
  (`config/hefesto-ui.php`); no se cambia la marca ni el tema del panel.
- **No inventar:** precios, plazos, textos legales, datos de contacto, testimonios, cifras de clientes, logos o
  fotos. El copy sale del catálogo; lo que falte queda como `[PENDIENTE CÉSAR: …]` visible en el texto.


## Diagnóstico

- **Depende de `sitios-astro-scaffold`, `sitios-catalogo-y-paginas`, `sitios-contacto-seguro` y `sitios-cotizador`
  construidos.** Antes de la Tarea 1, comprobar que existen `filament-admin/config/sitios.php` (con
  `namecheap.{api_user,api_key,client_ip,sandbox}` y `dominios.tlds`), `filament-admin/app/Antibots/TurnstileVerifier.php`,
  `filament-admin/app/Http/Middleware/OrigenSitios.php`, `filament-admin/app/Sitios/Contacto/IpCliente.php`,
  `astro-sitios/src/lib/{catalogo,formularioContacto,cotizacion}.ts`, `astro-sitios/src/components/WidgetTurnstile.tsx`,
  `astro-sitios/src/lib/turnstile.d.ts` y `astro-sitios/src/pages/[servicio].astro` con el hueco
  `<div id="consulta-dominio"></div>`. Si falta uno, `bloqueo.md` con la lista y parar.
- Spec §6.6 (`docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md:332-358`): validación de `nombre` con
  `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$`, TLD en lista blanca, minúsculas antes de validar, rechazo de `--` en
  las posiciones 3 y 4; Turnstile; 10/min y 60/h por IP más 500/h global; caché 600 s (60 s para `desconocido`);
  respuesta `{fqdn, estado, consultado_en}` con 4 estados; **nunca** «disponible» ante un error. El catálogo
  (servicio `dominio`) trae la opción `tld` con valores `cl`, `com`, `net`, `org`, igual que
  `config('sitios.dominios.tlds')` del scaffold.
- **Decisión `.cl`: whois en `whois.nic.cl:43`, no RDAP.** La spec dejó RDAP condicionado a comprobar el
  contrato. Comprobado hoy (10-dic): el bootstrap RDAP de IANA (`https://data.iana.org/rdap/dns.json`,
  publicación 2026-12-02) no incluye `cl`, y `rdap.nic.cl` no resuelve en DNS (curl, código 6). El whois sí
  responde. Un nombre libre devuelve un banner de líneas `%%` y la línea exacta
  `<fqdn>: no entries found.`. Un nombre registrado trae `Registrant name:`, `Creation date:`,
  `Expiration date:` y `Name server:`. **Esa respuesta trae datos personales del titular**: nunca se guarda,
  se registra ni se devuelve. Solo se lee para decidir el estado.
- Namecheap `namecheap.domains.check` (documentación oficial, consultada vía context7
  `/websites/namecheap_support_api`): `GET https://api.namecheap.com/xml.response` (sandbox
  `https://api.sandbox.namecheap.com/xml.response`) con `ApiUser`, `ApiKey`, `UserName`, `Command`, `ClientIp`
  (IPv4 en la lista blanca de la cuenta) y `DomainList`. Responde
  `<ApiResponse Status="OK" xmlns="http://api.namecheap.com/xml.response">…<DomainCheckResult Domain="…"
  Available="true|false" ErrorNo="0" IsPremiumName="true|false" …/>`. `UserName` = `ApiUser` (cuenta propia), así
  que no se agrega ninguna variable `SITIOS_*` (el `ConfiguracionTest` del scaffold no cambia).
- APIs heredadas: `IpCliente::real($r)` para Turnstile e `IpCliente::clave($r)` para limitadores (`$request->ip()`
  no se usa detrás de `cloudflared`); un `Limit` por clave distinta; el límite global se cuenta en el controlador
  **después** de Turnstile (mismo criterio que `sitios-contacto-seguro`); `config()->string()/array()/boolean()`
  (Larastan nivel 8, sin `@phpstan-ignore`); en `astro-sitios`, `interpretarRespuesta` y el tipo `Resultado` de
  `src/lib/cotizacion.ts`, `WidgetTurnstile` (con prop `reinicio`), `formularioDisponible` y `MENSAJES` de
  `src/lib/formularioContacto.ts`; tests sobre `dist/` como `*.dist.ts` con `npm run test:dist`; la CSP la genera
  `scripts/csp.mjs` (el `connect-src` ya incluye el origen de la API, no cambia). `filament-admin/tests/Pest.php:22`
  aplica `RefreshDatabase` a `tests/Feature`; Pest carga todos los archivos en un proceso, así que las funciones
  globales de test llevan el prefijo `dominio`.
- PHP 8.4 con libxml 2.9.14 en este equipo: sin `LIBXML_NOENT` las entidades no se sustituyen y la carga externa
  viene apagada; igual se rechaza todo documento con `<!DOCTYPE` o `<!ENTITY` antes de parsear (defensa en
  profundidad contra XXE).
- No se guarda nada en base de datos: la consulta vive solo en la caché 10 minutos (minimización, Ley 21.719).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**. Patrón: **Strategy**
  (https://refactoring.guru/es/design-patterns/strategy). Regla de conveniencia: hay dos algoritmos de consulta
  con protocolos distintos (whois por socket TCP y XML por HTTPS) que responden la misma pregunta y se eligen
  según el TLD. `ConsultorDeDominio` es la interfaz común, `WhoisNicCl` y `NamecheapCheck` son las
  estrategias y `ConsultaDeDominio` elige una y agrega la caché. No se aplica a más: no hay fábrica ni
  registro. La elección es un `if` sobre el TLD.

## Tarea 1: valor `NombreDeDominio` (validación pura)

**Archivos (nuevos):**

- `filament-admin/app/Sitios/Dominios/DominioInvalido.php`: `final class DominioInvalido extends \InvalidArgumentException`
  con `public function __construct(public readonly string $campo, string $mensaje) { parent::__construct($mensaje); }`.
- `filament-admin/app/Sitios/Dominios/NombreDeDominio.php`:

```php
final readonly class NombreDeDominio
{
    private function __construct(public string $nombre, public string $tld) {}

    /** @throws DominioInvalido */
    public static function desde(string $nombre, string $tld): self;

    public function fqdn(): string; // "{$nombre}.{$tld}"
}
```

  Reglas de `desde`, en orden: `$tld = strtolower(trim($tld))`; si no está (comparación estricta) en
  `config()->array('sitios.dominios.tlds')` → `DominioInvalido('tld', 'Elige una terminación de la lista.')`.
  `$nombre = strtolower(trim($nombre))` (`strtolower`, no `mb_`: cualquier byte no ASCII queda y la regex lo
  rechaza); si no cumple `/^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$/D` →
  `DominioInvalido('nombre', 'Escribe solo el nombre, sin puntos, espacios ni www (por ejemplo: mipyme).')`; si
  `substr($nombre, 2, 2) === '--'` → `DominioInvalido('nombre', 'Por ahora no consultamos nombres con tildes, ñ ni dos guiones seguidos en esa posición. Escríbenos y lo vemos.')`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/NombreDeDominioTest.php`

```php
<?php

namespace Tests\Feature\Sitios\NombreDeDominioTest;

use App\Sitios\Dominios\DominioInvalido;
use App\Sitios\Dominios\NombreDeDominio;

it('normaliza a minúsculas y arma el fqdn', function (): void {
    $d = NombreDeDominio::desde('  MiPyme ', 'CL');
    expect([$d->nombre, $d->tld, $d->fqdn()])->toBe(['mipyme', 'cl', 'mipyme.cl']);
    expect(NombreDeDominio::desde(str_repeat('a', 63), 'com')->fqdn())->toBe(str_repeat('a', 63).'.com');
    expect(NombreDeDominio::desde('a', 'org')->fqdn())->toBe('a.org');
    expect(NombreDeDominio::desde('mi-pyme-2', 'net')->fqdn())->toBe('mi-pyme-2.net');
});

it('rechaza todo lo que no sea un nombre simple', function (string $nombre, string $tld, string $campo): void {
    try {
        NombreDeDominio::desde($nombre, $tld);
        $this->fail('debió rechazar');
    } catch (DominioInvalido $e) {
        expect($e->campo)->toBe($campo)->and($e->getMessage())->not->toBe('');
    }
})->with([
    'con punto' => ['mi.pyme', 'cl', 'nombre'],
    'con esquema' => ['https://mipyme', 'cl', 'nombre'],
    'con arroba' => ['ana@mipyme', 'cl', 'nombre'],
    'con puerto' => ['mipyme:80', 'cl', 'nombre'],
    'con barra' => ['mipyme/x', 'cl', 'nombre'],
    'codificado' => ['%2e%2e', 'cl', 'nombre'],
    'guion inicial' => ['-mipyme', 'cl', 'nombre'],
    'guion final' => ['mipyme-', 'cl', 'nombre'],
    'vacío' => ['', 'cl', 'nombre'],
    '64 caracteres' => [str_repeat('a', 64), 'cl', 'nombre'],
    'con ñ' => ['muñoz', 'cl', 'nombre'],
    'salto de línea' => ["mipyme\r\nhelp", 'cl', 'nombre'],
    'punycode' => ['xn--muoz-7ta', 'cl', 'nombre'],
    'tld fuera de la lista' => ['mipyme', 'io', 'tld'],
    'tld con punto' => ['mipyme', '.cl', 'tld'],
]);

it('explica el motivo del rechazo con el texto exacto', function (): void {
    expect(fn () => NombreDeDominio::desde('xn--muoz-7ta', 'cl'))
        ->toThrow(DominioInvalido::class, 'Por ahora no consultamos nombres con tildes, ñ ni dos guiones seguidos en esa posición. Escríbenos y lo vemos.');
    expect(fn () => NombreDeDominio::desde('mi.pyme', 'cl'))
        ->toThrow(DominioInvalido::class, 'Escribe solo el nombre, sin puntos, espacios ni www (por ejemplo: mipyme).');
});
```

Cuenta: 1 + 15 (dataset) + 1 = **17 casos**.

**Verificación:**

```
bash $S/verificar.sh sitios-dominio 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/NombreDeDominioTest.php"'
bash $S/verificar.sh sitios-dominio 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/NombreDeDominioTest.php"'
```

Rojo: `NombreDeDominio` no existe. Verde: `17 passed`.

Pint de la tarea (antes del commit, sobre los archivos PHP de esa tarea que lista su commit, sin el prefijo
`filament-admin/`): `~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint <rutas PHP de la tarea>"`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-dominio 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add -- filament-admin/app/Sitios/Dominios filament-admin/tests/Feature/Sitios/NombreDeDominioTest.php` y
`git commit --only -m "feat(sitios): validación estricta del nombre de dominio" -- filament-admin/app/Sitios/Dominios filament-admin/tests/Feature/Sitios/NombreDeDominioTest.php`
(`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero; igual en cada tarea).

## Tarea 2: estrategia `.cl` por whois de NIC Chile

**Archivos (nuevos):**

- `filament-admin/app/Sitios/Dominios/EstadoDeDominio.php`:
  `enum EstadoDeDominio: string { case Disponible = 'disponible'; case Registrado = 'registrado'; case Premium = 'premium'; case Desconocido = 'desconocido'; }`.
- `filament-admin/app/Sitios/Dominios/ConsultorDeDominio.php`:
  `interface ConsultorDeDominio { public function consultar(NombreDeDominio $dominio): EstadoDeDominio; }`
  (contrato: devuelve `Desconocido` ante respuestas nulas o ilegibles; las excepciones de `ConexionWhois` **no** se
  capturan aquí: las captura `ConsultaDeDominio`, que registra la clase).
- `filament-admin/app/Sitios/Dominios/ConexionWhois.php`:
  `interface ConexionWhois { /** null ante cualquier fallo */ public function preguntar(string $consulta): ?string; }`.
- `filament-admin/app/Sitios/Dominios/SocketWhois.php` (`final class … implements ConexionWhois`):
  `public const HOST = 'whois.nic.cl'; public const PUERTO = 43; public const MAXIMO = 65536;`
  constructor `(private readonly string $host = self::HOST, private readonly int $puerto = self::PUERTO, private readonly float $segundos = 3.0)`
  (los parámetros existen solo para el test con un servidor local; el contenedor usa los valores por omisión y
  ningún dato de la petición llega aquí). `preguntar`: `@stream_socket_client("tcp://{$host}:{$puerto}", $n, $m, $segundos)`
  (falso → `null`); `stream_set_timeout` con los mismos segundos; escribe `$consulta."\r\n"`; lee con `fread`
  hasta `feof`, hasta `MAXIMO` bytes o hasta un plazo total de `2 × $segundos` (`$limite = microtime(true) + 2 * $segundos`;
  **antes de cada `fread`**: `$restante = $limite - microtime(true)`; si `$restante <= 0` → `null`; si no,
  `stream_set_timeout($s, (int) $restante, (int) (($restante - (int) $restante) * 1e6))`); si
  `stream_get_meta_data()['timed_out']` o se pasa el plazo → cierra y `null`; si se alcanza `MAXIMO` sin `feof`, la
  respuesta se **descarta** y devuelve `null` (una respuesta whois de más de 64 KB es anómala); respuesta vacía → `null`. Todo lo que
  viene después de conectar va en `try { … } catch (\Throwable) { return null; } finally { if (is_resource($s)) { fclose($s); } }`
  (Laravel convierte los avisos de `fwrite`/`fread`/`stream_set_timeout` en `ErrorException`): nunca lanza y
  siempre cierra el socket. No registra nada.
- `filament-admin/app/Sitios/Dominios/WhoisNicCl.php` (`final class … implements ConsultorDeDominio`), constructor
  `(private readonly ConexionWhois $conexion)`. `consultar`: si `$dominio->tld !== 'cl'` → `Desconocido`;
  `$r = $conexion->preguntar($dominio->fqdn())` (sin `try`/`catch` alrededor de `preguntar()`); `null` → `Desconocido`; separa en líneas (`preg_split('/\r?\n/')`,
  cada una con `trim`); si alguna línea es **exactamente** `"{$fqdn}: no entries found."` → `Disponible`; si
  alguna línea empieza con `Expiration date:` → `Registrado`; cualquier otra cosa → `Desconocido`. La respuesta
  cruda no sale de este método. Señal para el monitoreo: si `preguntar` devuelve `null`,
  `Log::warning('sitios.dominio.fallo', ['consultor' => 'nic', 'motivo' => 'sin_respuesta'])`; si la respuesta no
  es ni disponible ni registrado, lo mismo con `'motivo' => 'formato'`. Nunca se registran la respuesta ni el fqdn.
- `filament-admin/app/Providers/AppServiceProvider.php`: en `register()`,
  `$this->app->bind(ConexionWhois::class, SocketWhois::class);`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/WhoisNicClTest.php`

```php
<?php

namespace Tests\Feature\Sitios\WhoisNicClTest;

use App\Sitios\Dominios\ConexionWhois;
use App\Sitios\Dominios\EstadoDeDominio;
use App\Sitios\Dominios\NombreDeDominio;
use App\Sitios\Dominios\SocketWhois;
use App\Sitios\Dominios\WhoisNicCl;
use Illuminate\Support\Facades\Log;

function dominioWhoisFalso(?string $respuesta): ConexionWhois
{
    return new class($respuesta) implements ConexionWhois {
        /** @var list<string> */
        public array $consultas = [];

        public function __construct(private ?string $respuesta) {}

        public function preguntar(string $consulta): ?string
        {
            $this->consultas[] = $consulta;

            return $this->respuesta;
        }
    };
}

const DOMINIO_BANNER_NIC = "%%\n%% This is the NIC Chile Whois server (whois.nic.cl).\n%%\n%% Rights restricted by copyright.\n%% See https://www.nic.cl/normativa/politica-publicacion-de-datos-cl.pdf\n%%\n\n";

/** @return array{0: resource, 1: int, 2: array<int, resource>} */
function dominioServidorWhois(string $modo): array
{
    $script = <<<'PHP'
<?php
$srv = stream_socket_server('tcp://127.0.0.1:0', $n, $m);
fwrite(STDOUT, (string) stream_socket_get_name($srv, false) . "\n");
fflush(STDOUT);
$c = stream_socket_accept($srv, 10);
$linea = (string) fgets($c);
fwrite(STDERR, $linea);
if ($argv[1] === 'mudo') { sleep(5); exit(0); }
if ($argv[1] === 'goteo') { for ($i = 0; $i < 20; $i++) { fwrite($c, 'x'); usleep(300000); } exit(0); }
fwrite($c, $argv[1] === 'grande' ? str_repeat('x', 70000) : "prueba.cl: no entries found.\n");
fclose($c);
PHP;
    $archivo = (string) tempnam(sys_get_temp_dir(), 'whois');
    file_put_contents($archivo, $script);
    register_shutdown_function(static function () use ($archivo): void { @unlink($archivo); });
    $proc = proc_open([PHP_BINARY, $archivo, $modo], [1 => ['pipe', 'w'], 2 => ['pipe', 'w']], $pipes);
    if (! is_resource($proc)) {
        throw new \RuntimeException('no se pudo abrir el servidor de prueba');
    }
    $direccion = trim((string) fgets($pipes[1]));
    $puerto = (int) substr($direccion, (int) strrpos($direccion, ':') + 1);

    return [$proc, $puerto, $pipes];
}

it('lee «no entries found» como disponible y consulta solo el fqdn', function (): void {
    $conexion = dominioWhoisFalso(DOMINIO_BANNER_NIC."mipyme.cl: no entries found.\n");
    expect((new WhoisNicCl($conexion))->consultar(NombreDeDominio::desde('mipyme', 'cl')))->toBe(EstadoDeDominio::Disponible);
    expect($conexion->consultas)->toBe(['mipyme.cl']);
});

it('lee la fecha de expiración como registrado sin devolver datos del titular', function (): void {
    $r = DOMINIO_BANNER_NIC."Domain name: mipyme.cl\nRegistrant name: Persona Ficticia\nRegistrant organisation: \nRegistrar name: NIC Chile\nCreation date: 2010-01-01 00:00:00 CLST\nExpiration date: 2027-01-01 00:00:00 CLST\nName server: ns1.ejemplo.test\n";
    expect((new WhoisNicCl(dominioWhoisFalso($r)))->consultar(NombreDeDominio::desde('mipyme', 'cl')))->toBe(EstadoDeDominio::Registrado);
});

it('ante cualquier otra respuesta dice desconocido, nunca disponible', function (?string $respuesta): void {
    expect((new WhoisNicCl(dominioWhoisFalso($respuesta)))->consultar(NombreDeDominio::desde('mipyme', 'cl')))->toBe(EstadoDeDominio::Desconocido);
})->with([
    'sin respuesta' => [null],
    'vacía' => [''],
    'límite de consultas' => [DOMINIO_BANNER_NIC."Excedido el limite de consultas\n"],
    'otro dominio libre' => [DOMINIO_BANNER_NIC."otro.cl: no entries found.\n"],
    'texto parecido' => [DOMINIO_BANNER_NIC."mipyme.cl: no entries found. (cache)\n"],
]);

it('no consulta NIC Chile por un dominio que no es .cl', function (): void {
    $conexion = dominioWhoisFalso('x');
    expect((new WhoisNicCl($conexion))->consultar(NombreDeDominio::desde('mipyme', 'com')))->toBe(EstadoDeDominio::Desconocido);
    expect($conexion->consultas)->toBe([]);
});

it('el socket apunta por omisión al host y puerto fijos de NIC Chile', function (): void {
    expect([SocketWhois::HOST, SocketWhois::PUERTO, SocketWhois::MAXIMO])->toBe(['whois.nic.cl', 43, 65536]);
    expect(app(ConexionWhois::class))->toBeInstanceOf(SocketWhois::class);
});

it('el socket manda la consulta con CRLF y devuelve la respuesta', function (): void {
    [$proc, $puerto, $pipes] = dominioServidorWhois('responde');
    expect((new SocketWhois('127.0.0.1', $puerto, 2.0))->preguntar('prueba.cl'))->toBe("prueba.cl: no entries found.\n");
    expect(stream_get_contents($pipes[2]))->toBe("prueba.cl\r\n");
    proc_close($proc);
});

it('el socket descarta una respuesta de más de 64 KB', function (): void {
    [$proc, $puerto] = dominioServidorWhois('grande');
    expect((new SocketWhois('127.0.0.1', $puerto, 2.0))->preguntar('prueba.cl'))->toBeNull();
    proc_terminate($proc);
    proc_close($proc);
});

it('el socket devuelve null si el servidor no contesta a tiempo', function (): void {
    [$proc, $puerto] = dominioServidorWhois('mudo');
    $inicio = microtime(true);
    expect((new SocketWhois('127.0.0.1', $puerto, 0.5))->preguntar('prueba.cl'))->toBeNull();
    expect(microtime(true) - $inicio)->toBeLessThan(2.0);
    proc_terminate($proc);
    proc_close($proc);
});

it('el socket devuelve null si no puede conectar', function (): void {
    expect((new SocketWhois('127.0.0.1', 1, 0.5))->preguntar('prueba.cl'))->toBeNull();
});

it('el socket corta por plazo total aunque lleguen bytes', function (): void {
    [$proc, $puerto] = dominioServidorWhois('goteo');
    $inicio = microtime(true);
    expect((new SocketWhois('127.0.0.1', $puerto, 0.5))->preguntar('prueba.cl'))->toBeNull();
    expect(microtime(true) - $inicio)->toBeLessThan(1.5);
    proc_terminate($proc);
    proc_close($proc);
});

it('registra el fallo sin el contenido', function (): void {
    Log::spy();
    $r = DOMINIO_BANNER_NIC."Domain name: mipyme.cl\nRegistrant name: Persona Ficticia\n";
    expect((new WhoisNicCl(dominioWhoisFalso($r)))->consultar(NombreDeDominio::desde('mipyme', 'cl')))->toBe(EstadoDeDominio::Desconocido);
    Log::shouldHaveReceived('warning')->once()->withArgs(fn (string $m, array $c = []): bool => $c === ['consultor' => 'nic', 'motivo' => 'formato']
        && ! str_contains($m.json_encode($c), 'Persona') && ! str_contains($m.json_encode($c), 'mipyme'));
});
```

Cuenta: 1 + 1 + 5 (dataset) + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = **15 casos**. Los tres tests del socket usan un servidor
TCP en `127.0.0.1` lanzado con `proc_open` (sin red externa ni Docker).

**Verificación:** rojo y verde con
`bash $S/verificar.sh sitios-dominio 2 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/WhoisNicClTest.php"'`
→ verde `15 passed`.

Pint de la tarea (antes del commit, sobre los archivos PHP de esa tarea que lista su commit, sin el prefijo
`filament-admin/`): `~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint <rutas PHP de la tarea>"`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-dominio 2 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): consulta de dominios .cl por whois de NIC Chile" -- filament-admin/app/Sitios/Dominios filament-admin/app/Providers/AppServiceProvider.php filament-admin/tests/Feature/Sitios/WhoisNicClTest.php`.

## Tarea 3: estrategia Namecheap (XML sin entidades, host fijo)

**Archivos:**

- `filament-admin/app/Sitios/Dominios/NamecheapCheck.php` (`final class … implements ConsultorDeDominio`):
  - `private const BASES = ['sandbox' => 'https://api.sandbox.namecheap.com/xml.response', 'produccion' => 'https://api.namecheap.com/xml.response'];`
    y `private const NS = 'http://api.namecheap.com/xml.response';`. El modo sale **solo** de
    `config()->boolean('sitios.namecheap.sandbox')`.
  - Si `$dominio->tld === 'cl'` → `Desconocido` sin petición (los `.cl` los ve NIC Chile).
  - Si `api_user` o `api_key` están vacíos, o `client_ip` no pasa
    `filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_IPV4)` → `Desconocido` sin petición.
  - Dentro de `try`: `Http::timeout(3)->withoutRedirecting()->accept('application/xml')->get(<base>, ['ApiUser' => $u, 'ApiKey' => $k, 'UserName' => $u, 'Command' => 'namecheap.domains.check', 'ClientIp' => $ip, 'DomainList' => $dominio->fqdn()])`.
  - Respuesta no 200 → `Log::warning('sitios.dominio.fallo', ['consultor' => 'namecheap', 'status' => $r->status()])`
    y `Desconocido`. `catch (\Throwable $e)` → `Log::warning('sitios.dominio.fallo', ['consultor' => 'namecheap', 'motivo' => class_basename($e)])`
    y `Desconocido`. **Nunca** se registra el mensaje de la excepción: trae la URL con la `ApiKey`.
  - Toda salida a `Desconocido` con respuesta 200 registra `Log::warning('sitios.dominio.fallo', ['consultor' => 'namecheap', 'motivo' => <motivo>])`
    (sin cuerpo, sin fqdn, sin clave), con `<motivo>`: `'dtd'` (filtro de texto o `doctype` tras parsear),
    `'formato'` (XML ilegible o sin el `DomainCheckResult` del fqdn), `'estado'` (`Status` distinto de `OK`: así se
    ve una IP fuera de la lista blanca o una clave inválida) y `'error_no'` (`ErrorNo` distinto de `0`).
  - Cuerpo con `<!DOCTYPE` o `<!ENTITY` (sin distinguir mayúsculas) → `Desconocido` sin parsear.
  - `libxml_use_internal_errors(true)`; `$xml = simplexml_load_string($cuerpo, \SimpleXMLElement::class, LIBXML_NONET)`
    (sin `LIBXML_NOENT`); `false` → `Desconocido`; si `dom_import_simplexml($xml)->ownerDocument?->doctype !== null`
    → `Desconocido` (cubre un DTD que el filtro de texto no ve, por ejemplo en UTF-16; el filtro de texto se mantiene). Atributo `Status` distinto de `OK` → `Desconocido`.
    `registerXPathNamespace('nc', self::NS)`; entre `//nc:DomainCheckResult`, el que tenga `Domain` igual (sin
    distinguir mayúsculas) al fqdn; si no hay → `Desconocido`; `ErrorNo` distinto de `0` → `Desconocido`;
    en este orden: `Available="false"` → `Registrado`; `Available="true"` y `IsPremiumName="true"` → `Premium`;
    `Available="true"` y `IsPremiumName="false"` → `Disponible`; otro valor → `Desconocido` (spec §6.6: solo es
    premium lo que está disponible).

**Test (primero):** `filament-admin/tests/Feature/Sitios/NamecheapCheckTest.php`

```php
<?php

namespace Tests\Feature\Sitios\NamecheapCheckTest;

use App\Sitios\Dominios\EstadoDeDominio;
use App\Sitios\Dominios\NamecheapCheck;
use App\Sitios\Dominios\NombreDeDominio;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request as PeticionNamecheap;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;

function dominioXmlNamecheap(string $dominio, string $disponible, string $premium, string $estado = 'OK', string $error = '0'): string
{
    return '<?xml version="1.0" encoding="utf-8"?>'
        .'<ApiResponse Status="'.$estado.'" xmlns="http://api.namecheap.com/xml.response"><Errors /><Warnings />'
        .'<RequestedCommand>namecheap.domains.check</RequestedCommand><CommandResponse Type="namecheap.domains.check">'
        .'<DomainCheckResult Domain="'.$dominio.'" Available="'.$disponible.'" ErrorNo="'.$error.'" Description="" IsPremiumName="'.$premium.'" PremiumRegistrationPrice="0" PremiumRenewalPrice="0" PremiumRestorePrice="0" PremiumTransferPrice="0" IcannFee="0" EapFee="0" />'
        .'</CommandResponse><Server>PRUEBA</Server><GMTTimeDifference>--5:00</GMTTimeDifference><ExecutionTime>0.01</ExecutionTime></ApiResponse>';
}

function dominioConsultaNamecheap(string $nombre = 'mipyme', string $tld = 'com'): EstadoDeDominio
{
    return app(NamecheapCheck::class)->consultar(NombreDeDominio::desde($nombre, $tld));
}

beforeEach(function (): void {
    config([
        'sitios.namecheap.api_user' => 'usuario-prueba', 'sitios.namecheap.api_key' => 'CLAVE-PRUEBA',
        'sitios.namecheap.client_ip' => '203.0.113.10', 'sitios.namecheap.sandbox' => true,
    ]);
    Http::preventStrayRequests();
});

it('interpreta disponible, registrado y premium', function (string $disponible, string $premium, EstadoDeDominio $esperado): void {
    Http::fake(['api.sandbox.namecheap.com/*' => Http::response(dominioXmlNamecheap('mipyme.com', $disponible, $premium))]);
    expect(dominioConsultaNamecheap())->toBe($esperado);
})->with([
    'disponible' => ['true', 'false', EstadoDeDominio::Disponible],
    'registrado' => ['false', 'false', EstadoDeDominio::Registrado],
    'premium' => ['true', 'true', EstadoDeDominio::Premium],
    'registrado premium' => ['false', 'true', EstadoDeDominio::Registrado],
]);

it('consulta el host fijo con los parámetros exactos', function (): void {
    Http::fake(['api.sandbox.namecheap.com/*' => Http::response(dominioXmlNamecheap('mipyme.com', 'true', 'false'))]);
    dominioConsultaNamecheap();
    Http::assertSent(function (PeticionNamecheap $r): bool {
        parse_str((string) parse_url($r->url(), PHP_URL_QUERY), $q);

        return str_starts_with($r->url(), 'https://api.sandbox.namecheap.com/xml.response?') && $q === [
            'ApiUser' => 'usuario-prueba', 'ApiKey' => 'CLAVE-PRUEBA', 'UserName' => 'usuario-prueba',
            'Command' => 'namecheap.domains.check', 'ClientIp' => '203.0.113.10', 'DomainList' => 'mipyme.com',
        ];
    });
});

it('en producción usa el host de producción', function (): void {
    config(['sitios.namecheap.sandbox' => false]);
    Http::fake(['api.namecheap.com/*' => Http::response(dominioXmlNamecheap('mipyme.com', 'true', 'false'))]);
    expect(dominioConsultaNamecheap())->toBe(EstadoDeDominio::Disponible);
    Http::assertSent(fn (PeticionNamecheap $r): bool => str_starts_with($r->url(), 'https://api.namecheap.com/xml.response?'));
});

it('registra un Status ERROR de Namecheap sin datos', function (): void {
    Log::spy();
    Http::fake(['api.sandbox.namecheap.com/*' => Http::response(dominioXmlNamecheap('mipyme.com', 'true', 'false', 'ERROR'))]);
    expect(dominioConsultaNamecheap())->toBe(EstadoDeDominio::Desconocido);
    Log::shouldHaveReceived('warning')->once()->with('sitios.dominio.fallo', ['consultor' => 'namecheap', 'motivo' => 'estado']);
});

it('el cuerpo UTF-16 de control se puede leer y trae un doctype', function (): void {
    // control del caso «DTD en UTF-16»: si libxml no lo lee, ese caso no prueba la defensa → bloqueo.md
    $cuerpo = mb_convert_encoding('<?xml version="1.0" encoding="UTF-16"?><!DOCTYPE r [<!ENTITY x "y">]><ApiResponse Status="OK" xmlns="http://api.namecheap.com/xml.response"><CommandResponse><DomainCheckResult Domain="mipyme.com" Available="true" ErrorNo="0" IsPremiumName="false" /></CommandResponse></ApiResponse>', 'UTF-16', 'UTF-8');
    $xml = simplexml_load_string($cuerpo, \SimpleXMLElement::class, LIBXML_NONET);
    expect($xml)->not->toBeFalse();
    expect(dom_import_simplexml($xml)->ownerDocument?->doctype)->not->toBeNull();
});

it('ante respuestas raras dice desconocido', function (string $cuerpo, int $status): void {
    Http::fake(['api.sandbox.namecheap.com/*' => Http::response($cuerpo, $status)]);
    expect(dominioConsultaNamecheap())->toBe(EstadoDeDominio::Desconocido);
})->with([
    'estado ERROR' => [dominioXmlNamecheap('mipyme.com', 'true', 'false', 'ERROR'), 200],
    'otro dominio' => [dominioXmlNamecheap('otro.com', 'true', 'false'), 200],
    'con ErrorNo' => [dominioXmlNamecheap('mipyme.com', 'true', 'false', 'OK', '2011166'), 200],
    'no es XML' => ['<html>error</html>', 200],
    'error 500' => ['falla', 500],
    'redirección' => ['', 302],
    // documento VÁLIDO con un DTD que no se usa: sin el filtro de <!DOCTYPE/<!ENTITY daría Disponible
    'DTD declarado' => ['<?xml version="1.0"?><!DOCTYPE r [<!ENTITY x "y">]><ApiResponse Status="OK" xmlns="http://api.namecheap.com/xml.response"><CommandResponse><DomainCheckResult Domain="mipyme.com" Available="true" ErrorNo="0" IsPremiumName="false" /></CommandResponse></ApiResponse>', 200],
    'DTD en UTF-16' => [mb_convert_encoding('<?xml version="1.0" encoding="UTF-16"?><!DOCTYPE r [<!ENTITY x "y">]><ApiResponse Status="OK" xmlns="http://api.namecheap.com/xml.response"><CommandResponse><DomainCheckResult Domain="mipyme.com" Available="true" ErrorNo="0" IsPremiumName="false" /></CommandResponse></ApiResponse>', 'UTF-16', 'UTF-8'), 200],
]);

it('sin credenciales o con una IP de cliente inválida no llama a Namecheap', function (array $cambio): void {
    config($cambio);
    Http::fake();
    expect(dominioConsultaNamecheap())->toBe(EstadoDeDominio::Desconocido);
    Http::assertNothingSent();
})->with([
    'sin usuario' => [['sitios.namecheap.api_user' => '']],
    'sin clave' => [['sitios.namecheap.api_key' => '']],
    'IPv6' => [['sitios.namecheap.client_ip' => '2001:db8::1']],
    'IP vacía' => [['sitios.namecheap.client_ip' => '']],
]);

it('no consulta los .cl', function (): void {
    Http::fake();
    expect(dominioConsultaNamecheap('mipyme', 'cl'))->toBe(EstadoDeDominio::Desconocido);
    Http::assertNothingSent();
});

it('ante un error de red no deja la clave en el log', function (): void {
    Http::fake(fn () => throw new ConnectionException('cURL error 28 for https://api.sandbox.namecheap.com/xml.response?ApiKey=CLAVE-PRUEBA'));
    Log::spy();
    expect(dominioConsultaNamecheap())->toBe(EstadoDeDominio::Desconocido);
    Log::shouldHaveReceived('warning')->once()->withArgs(
        fn (string $mensaje, array $contexto = []): bool => ! str_contains($mensaje.json_encode($contexto), 'CLAVE-PRUEBA')
    );
});
```

Cuenta: 4 (dataset) + 1 + 1 + 1 + 1 + 8 (dataset) + 4 (dataset) + 1 + 1 = **22 casos**. Si el caso de control
UTF-16 falla, el constructor escribe `bloqueo.md` (no da por buena la defensa del `doctype`).

**Verificación:** rojo y verde con
`bash $S/verificar.sh sitios-dominio 3 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/NamecheapCheckTest.php"'`
→ verde `22 passed`.

Pint de la tarea (antes del commit, sobre los archivos PHP de esa tarea que lista su commit, sin el prefijo
`filament-admin/`): `~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint <rutas PHP de la tarea>"`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-dominio 3 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado y
`git commit --only -m "feat(sitios): consulta de dominios por Namecheap con XML seguro" -- filament-admin/app/Sitios/Dominios/NamecheapCheck.php filament-admin/tests/Feature/Sitios/NamecheapCheckTest.php`.

## Tarea 4: `ConsultaDeDominio` con caché y `POST /api/sitios/dominios/consulta`

**Archivos:**

- `filament-admin/app/Sitios/Dominios/ConsultaDeDominio.php`: constructor
  `(private readonly WhoisNicCl $nicCl, private readonly NamecheapCheck $namecheap)`;
  `/** @return array{fqdn: string, estado: string, consultado_en: string} */ public function consultar(NombreDeDominio $d): array`:
  1. `$clave = 'sitios:dominio:'.$d->fqdn()`; si `Cache::get($clave)` es un arreglo con esas tres claves string,
     se devuelve tal cual.
  2. Si no: `$consultor = $d->tld === 'cl' ? $this->nicCl : $this->namecheap;` (tipo `ConsultorDeDominio`);
     `try { $estado = $consultor->consultar($d); } catch (\Throwable $e) { $estado = EstadoDeDominio::Desconocido; Log::warning('sitios.dominio.fallo', ['consultor' => $d->tld === 'cl' ? 'nic' : 'namecheap', 'motivo' => class_basename($e)]); }`.
  3. `$r = ['fqdn' => $d->fqdn(), 'estado' => $estado->value, 'consultado_en' => now()->toIso8601String()]`;
     `Cache::put($clave, $r, $estado === EstadoDeDominio::Desconocido ? 60 : 600)`; devuelve `$r`.
- `filament-admin/app/Http/Requests/Sitios/ConsultaDominioRequest.php`: `authorize()` → `true`; `nombre`
  `required|string|max:253`; `tld` `required|string|max:10`; `cf-turnstile-response` `required|string|max:2048`.
  (La forma exacta la valida `NombreDeDominio`, una sola fuente.)
- `filament-admin/app/Http/Controllers/Api/Sitios/DominioController.php`,
  `__invoke(ConsultaDominioRequest $r, TurnstileVerifier $turnstile, ConsultaDeDominio $consulta)`:
  1. `$d = NombreDeDominio::desde($r->string('nombre')->toString(), $r->string('tld')->toString())` (y el token con
     `$r->string('cf-turnstile-response')->toString()`; nunca `input()`/`validated()`, que devuelven `mixed`); `DominioInvalido` → `ValidationException::withMessages([$e->campo => $e->getMessage()])` (422).
  2. `$turnstile->verificar($token, IpCliente::real($r), 'dominio')` falso → 422 en `cf-turnstile-response` con
     «No pudimos comprobar que no eres un robot. Recarga la página e inténtalo otra vez.»
  3. Límite global después de Turnstile: `RateLimiter::tooManyAttempts('sitios-dominio:global', 500)` →
     `429 {"message":"Too Many Attempts."}`; si no, `RateLimiter::hit('sitios-dominio:global', 3600)`.
  4. `200 {"data": $consulta->consultar($d)}`. Nada de la petición ni de la respuesta se escribe en el log.
- `filament-admin/app/Providers/AppServiceProvider.php`: `boot()` agrega `$this->limitarDominiosSitios();` después de
  las llamadas existentes (hoy `AppServiceProvider.php:25`), con los imports `App\Sitios\Contacto\IpCliente`,
  `Illuminate\Cache\RateLimiting\Limit` e `Illuminate\Http\Request`; el método privado `limitarDominiosSitios()`:

```php
RateLimiter::for('sitios-dominio', function (Request $request): array {
    $h = hash_hmac('sha256', IpCliente::clave($request), config()->string('app.key'));

    return [
        Limit::perMinute(10)->by('sitios-dominio:min:'.$h),
        Limit::perHour(60)->by('sitios-dominio:hora:'.$h),
    ];
});
```

- `filament-admin/routes/api.php`: **agregar al final**:

```php
Route::post('/sitios/dominios/consulta', \App\Http\Controllers\Api\Sitios\DominioController::class)
    ->middleware([\App\Http\Middleware\OrigenSitios::class, 'throttle:sitios-dominio'])
    ->name('api.sitios.dominios.consulta');
```

- `docs/CONTRATO-SITIOS.md`: sección con encabezado `## N. \`POST /api/sitios/dominios/consulta\`` (formato de
  `docs/CONTRATO-WAITLIST.md:21`; cuerpo, `200` con
  `{fqdn, estado, consultado_en}`, los 4 estados y su significado, `403`, `422`, `429`) con la nota «"disponible"
  no reserva el dominio; se confirma al registrar», y **dentro de esa sección** un párrafo «Prerrequisitos»:
  «`SITIOS_NAMECHEAP_API_USER`, `SITIOS_NAMECHEAP_API_KEY` y `SITIOS_NAMECHEAP_CLIENT_IP` configuradas, con la IP de
  salida del servidor en la lista blanca de Namecheap; salida TCP 43 hacia `whois.nic.cl` permitida desde el VPS;
  `SITIOS_NAMECHEAP_SANDBOX=false` solo después de probar a mano; API de Namecheap habilitada en la cuenta (según
  los requisitos de elegibilidad de Namecheap) y cuenta sandbox aparte para `SITIOS_NAMECHEAP_SANDBOX=true`;
  `[PENDIENTE CÉSAR: política de uso del whois de NIC Chile]`». La misma línea, resumida, en la sección general «Prerrequisitos de despliegue».
- `docs/ESTADO.md`: una viñeta «`filament-admin`/`astro-sitios`: consulta de dominios lista (whois NIC .cl,
  Namecheap el resto); no publicar sin los prerrequisitos de `CONTRATO-SITIOS.md`».

**Test (primero):** `filament-admin/tests/Feature/Sitios/ConsultaDominioTest.php`

```php
<?php

namespace Tests\Feature\Sitios\ConsultaDominioTest;

use App\Antibots\TurnstileVerifier;
use App\Sitios\Dominios\ConexionWhois;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\RateLimiter;

function dominioPost(array $cambios = [], string $origen = 'https://sitios.next-ia.cl'): \Illuminate\Testing\TestResponse
{
    return test()->postJson('/api/sitios/dominios/consulta', array_merge(
        ['nombre' => 'mipyme', 'tld' => 'cl', 'cf-turnstile-response' => 'token-valido'], $cambios
    ), ['Origin' => $origen]);
}

beforeEach(function (): void {
    config([
        'sitios.api.origenes' => ['https://sitios.next-ia.cl'], 'sitios.api.proxies_confiables' => [],
        'sitios.namecheap.api_user' => 'usuario-prueba', 'sitios.namecheap.api_key' => 'CLAVE-PRUEBA',
        'sitios.namecheap.client_ip' => '203.0.113.10', 'sitios.namecheap.sandbox' => true,
    ]);
    Http::preventStrayRequests();
    $this->espia = new class implements TurnstileVerifier {
        /** @var list<?string> */
        public array $acciones = [];

        public function verificar(string $token, ?string $ip, ?string $accion = null): bool
        {
            $this->acciones[] = $accion;

            return $token === 'token-valido';
        }
    };
    app()->instance(TurnstileVerifier::class, $this->espia);
    $this->whois = new class implements ConexionWhois {
        public int $llamadas = 0;

        public ?string $respuesta = "mipyme.cl: no entries found.\n";

        public ?\Throwable $lanza = null;

        public function preguntar(string $consulta): ?string
        {
            $this->llamadas++;
            if ($this->lanza !== null) {
                throw $this->lanza;
            }

            return $this->respuesta;
        }
    };
    app()->instance(ConexionWhois::class, $this->whois);
});

it('consulta un .cl y responde solo fqdn, estado y fecha', function (): void {
    Http::fake();
    Log::spy();
    $r = dominioPost(['nombre' => ' MiPyme '])->assertOk()
        ->assertJsonPath('data.fqdn', 'mipyme.cl')->assertJsonPath('data.estado', 'disponible');
    expect(array_keys((array) $r->json('data')))->toBe(['fqdn', 'estado', 'consultado_en']);
    expect($this->espia->acciones)->toBe(['dominio']);
    Http::assertNothingSent();
    Log::shouldNotHaveReceived('info');
    Log::shouldNotHaveReceived('warning');
    Log::shouldNotHaveReceived('error');
});

it('consulta un .com en Namecheap', function (): void {
    Http::fake(['api.sandbox.namecheap.com/*' => Http::response('<?xml version="1.0"?><ApiResponse Status="OK" xmlns="http://api.namecheap.com/xml.response"><CommandResponse><DomainCheckResult Domain="mipyme.com" Available="false" ErrorNo="0" IsPremiumName="false" /></CommandResponse></ApiResponse>')]);
    dominioPost(['tld' => 'com'])->assertOk()->assertJsonPath('data.estado', 'registrado');
    expect($this->whois->llamadas)->toBe(0);
});

it('rechaza nombres que no son un nombre simple antes de consultar', function (string $nombre, string $tld, string $campo): void {
    Http::fake();
    $r = dominioPost(['nombre' => $nombre, 'tld' => $tld])->assertStatus(422)->assertJsonValidationErrors($campo);
    if ($nombre === 'mi.pyme') {
        $r->assertJsonValidationErrors(['nombre' => 'Escribe solo el nombre, sin puntos, espacios ni www (por ejemplo: mipyme).']);
    }
    expect($this->whois->llamadas)->toBe(0);
    Http::assertNothingSent();
})->with([
    'punto' => ['mi.pyme', 'cl', 'nombre'],
    'barra' => ['mipyme/x', 'cl', 'nombre'],
    'arroba' => ['a@b', 'cl', 'nombre'],
    'dos puntos' => ['x:80', 'cl', 'nombre'],
    'porcentaje' => ['%2e', 'cl', 'nombre'],
    'punycode' => ['xn--muoz-7ta', 'cl', 'nombre'],
    'tld ajeno' => ['mipyme', 'io', 'tld'],
]);

it('si el consultor lanza, responde desconocido y registra solo la clase', function (): void {
    Log::spy();
    $this->whois->lanza = new \RuntimeException('Persona Ficticia mipyme.cl');
    dominioPost()->assertOk()->assertJsonPath('data.estado', 'desconocido');
    Log::shouldHaveReceived('warning')->once()->with('sitios.dominio.fallo', ['consultor' => 'nic', 'motivo' => 'RuntimeException']);
});

it('nunca dice disponible si la consulta falla', function (): void {
    $this->whois->respuesta = null;
    dominioPost()->assertOk()->assertJsonPath('data.estado', 'desconocido');
});

it('guarda en caché 10 minutos y solo 1 minuto lo desconocido', function (): void {
    $this->freezeTime(); // ArrayStore redondea el vencimiento a segundos: sin congelar, el test falla al azar
    dominioPost()->assertOk();
    $this->travel(599)->seconds();
    dominioPost()->assertOk();
    expect($this->whois->llamadas)->toBe(1);
    $this->travel(2)->seconds();
    $this->whois->respuesta = null;
    dominioPost()->assertOk()->assertJsonPath('data.estado', 'desconocido');
    $this->travel(59)->seconds();
    dominioPost()->assertJsonPath('data.estado', 'desconocido');
    expect($this->whois->llamadas)->toBe(2); // lo desconocido SÍ queda guardado durante 60 s
    $this->travel(2)->seconds();
    $this->whois->respuesta = "mipyme.cl: no entries found.\n";
    dominioPost()->assertOk()->assertJsonPath('data.estado', 'disponible');
    expect($this->whois->llamadas)->toBe(3);
});

it('exige Turnstile y origen', function (): void {
    dominioPost(['cf-turnstile-response' => 'otro'])->assertStatus(422)
        ->assertJsonValidationErrors(['cf-turnstile-response' => 'No pudimos comprobar que no eres un robot. Recarga la página e inténtalo otra vez.']);
    dominioPost([], 'https://malicioso.test')->assertStatus(403);
    expect($this->whois->llamadas)->toBe(0);
});

it('limita a 10 consultas por minuto por dirección', function (): void {
    foreach (range(1, 10) as $_) {
        dominioPost()->assertOk();
    }
    dominioPost()->assertStatus(429);
});

it('define los límites por dirección con claves distintas', function (): void {
    $limiter = RateLimiter::limiter('sitios-dominio');
    expect($limiter)->not->toBeNull();
    $h = hash_hmac('sha256', '203.0.113.5', config()->string('app.key'));
    /** @var list<Limit> $limites */
    $limites = $limiter(Request::create('/api/sitios/dominios/consulta', 'POST', [], [], [], ['REMOTE_ADDR' => '203.0.113.5']));
    expect(array_map(fn (Limit $l): array => [$l->key, $l->maxAttempts, $l->decaySeconds], $limites))
        ->toBe([['sitios-dominio:min:'.$h, 10, 60], ['sitios-dominio:hora:'.$h, 60, 3600]]);
});

it('documenta el contrato de la ruta', function (): void {
    $todo = (string) file_get_contents(base_path('../docs/CONTRATO-SITIOS.md'));
    $hay = preg_match('/^## .*POST \/api\/sitios\/dominios\/consulta.*$/m', $todo, $m, PREG_OFFSET_CAPTURE);
    expect($hay)->toBe(1); // el encabezado de la sección, no una mención en otra parte
    $resto = substr($todo, $m[0][1]);
    $fin = strpos($resto, "\n## ", 1);
    $doc = $fin === false ? $resto : substr($resto, 0, $fin); // solo la sección de dominios
    $p = strpos($todo, '## Prerrequisitos de despliegue');
    expect($p)->not->toBeFalse();
    $pre = substr($todo, (int) $p);
    $finPre = strpos($pre, "\n## ", 1);
    expect($finPre === false ? $pre : substr($pre, 0, $finPre))->toContain('whois.nic.cl');
    expect($doc)->toContain('POST /api/sitios/dominios/consulta')
        ->toContain('disponible')->toContain('registrado')->toContain('premium')->toContain('desconocido')
        ->toContain('403')->toContain('422')->toContain('429')
        ->toContain('no reserva el dominio')->toContain('whois.nic.cl');
});

it('el límite global cuenta solo lo que pasó Turnstile y corta en 500', function (): void {
    dominioPost(['cf-turnstile-response' => 'otro'])->assertStatus(422);
    expect(RateLimiter::attempts('sitios-dominio:global'))->toBe(0);
    dominioPost()->assertOk();
    expect(RateLimiter::attempts('sitios-dominio:global'))->toBe(1);
    $llamadas = $this->whois->llamadas;
    foreach (range(1, 499) as $_) {
        RateLimiter::hit('sitios-dominio:global', 3600);
    }
    dominioPost(['nombre' => 'otronombre'])->assertStatus(429);
    expect($this->whois->llamadas)->toBe($llamadas);
});
```

Cuenta: 1 + 1 + 7 (dataset) + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 = **17 casos**.

**Verificación:** rojo y verde con
`bash $S/verificar.sh sitios-dominio 4 [--rojo] '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/ConsultaDominioTest.php"'`
→ verde `17 passed`.

Pint de la tarea (antes del commit, sobre los archivos PHP de esa tarea que lista su commit, sin el prefijo
`filament-admin/`): `~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint <rutas PHP de la tarea>"`.

PHPStan de la tarea (nivel 8, antes del commit):
`bash $S/verificar.sh sitios-dominio 4 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'` → sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): endpoint de consulta de dominios con caché y límites" -- filament-admin/app/Sitios/Dominios/ConsultaDeDominio.php filament-admin/app/Http/Requests/Sitios/ConsultaDominioRequest.php filament-admin/app/Http/Controllers/Api/Sitios/DominioController.php filament-admin/app/Providers/AppServiceProvider.php filament-admin/routes/api.php docs/CONTRATO-SITIOS.md docs/ESTADO.md filament-admin/tests/Feature/Sitios/ConsultaDominioTest.php`.

## Tarea 5: isla de consulta en `/dominio/`

**Archivos:**

- `astro-sitios/src/lib/dominio.ts` (nuevo, funciones puras; no lee `import.meta.env`):

```ts
import type { Servicio } from "./catalogo";
import type { OpcionCotizable, Resultado } from "./cotizacion";
import { opcionesDe } from "./cotizacion";
export type EstadoDominio = "disponible" | "registrado" | "premium" | "desconocido";
export type RespuestaDominio = { fqdn: string; estado: EstadoDominio; consultado_en: string };
export type EstadoIsla = "inactivo" | "consultando" | "resultado" | "invalido" | "fallo";
export const TEXTO_ESTADO: Readonly<Record<EstadoDominio, string>>;
export const ERROR_NOMBRE = "Escribe solo el nombre, sin puntos, espacios ni www (por ejemplo: mipyme).";
export function tldsDe(s: Servicio | undefined): { valor: string; etiqueta: string }[];
  // implementación textual (TS no infiere el predicado con && sobre una unión):
  //   type OpcionLista = Extract<OpcionCotizable, { tipo: "lista" }>;
  //   const o = s ? opcionesDe(s).find((x): x is OpcionLista => x.tipo === "lista" && x.code === "tld") : undefined;
  //   return o ? Object.entries(o.valores).map(([valor, etiqueta]) => ({ valor, etiqueta })) : [];
export function prepararNombre(entrada: string): string;   // trim + toLowerCase
export function nombreValido(nombre: string): boolean;     // la regex de la spec y sin "--" en las posiciones 3 y 4
export function esRespuestaDominio(x: unknown): x is RespuestaDominio;
export function trasRespuesta(r: Resultado<RespuestaDominio>): { estado: EstadoIsla; reiniciar: true };
  // ok → "resultado"; validacion → "invalido"; cualquier otro → "fallo"; reiniciar SIEMPRE true (el token de Turnstile es de un solo uso)
export function erroresEnOrden(errores: Record<string, string[]>): { campo: "nombre" | "tld" | "cf-turnstile-response"; mensaje: string }[];
  // en el orden nombre, tld, cf-turnstile-response; solo esas claves, con errores[clave][0]
export function hayErroresFueraDeLista(errores: Record<string, string[]>): boolean; // alguna clave distinta de esas tres
export async function consultarDominio(nombre: string, tld: string, turnstile: string, base: string, f?: typeof fetch):
  Promise<Resultado<RespuestaDominio>>;
```

  `TEXTO_ESTADO` (spec §6.6, literal): `disponible` → «Parece disponible: se confirma al registrar»,
  `registrado` → «Ya está registrado», `premium` → «Es premium: lo cotizamos a mano», `desconocido` → «No
  pudimos verificar. Prueba de nuevo en unos minutos». `consultarDominio`: `POST {base}/api/sitios/dominios/consulta`
  con `credentials: "omit"`, `headers` como **objeto literal** `{ Accept: "application/json", "Content-Type": "application/json" }`
  (igual que en `cotizacion.ts`; nunca `new Headers(...)`), cuerpo
  `{ nombre, tld, "cf-turnstile-response": turnstile }`; usa `interpretarRespuesta` de `cotizacion.ts`; si el
  resultado es `ok` pero `datos` no pasa `esRespuestaDominio` → `{ ok: false, tipo: "servicio" }` (un error
  nunca se convierte en «disponible»); excepción de red → `red`.
- `astro-sitios/src/components/ConsultaDominio.tsx` (isla, props `{ tlds: { valor: string; etiqueta: string }[] }`:
  las terminaciones se calculan en la página para no meter el catálogo entero en el bundle; la isla **no** importa
  `catalogo.ts`): `apiUrl`/`siteKey` de `PUBLIC_SITIOS_API_URL` y
  `PUBLIC_SITIOS_TURNSTILE_SITE_KEY` (`?? ""`); si `!formularioDisponible(siteKey, apiUrl)` muestra solo
  `MENSAJES.noDisponible`. Si no, un `<form>` con `ui/label` «Nombre del dominio» + `ui/input` (`autoCapitalize="none"`,
  `spellCheck={false}`, `autoComplete="off"`, `maxLength={63}`), `ui/label` «Terminación» + un `<select id="campo-tld" name="tld">` **nativo** con un
  `<option value={t.valor}>{t.etiqueta}</option>` por cada `tlds` (primer valor preseleccionado), estilado con los
  tokens `--hf-*` y la misma clase de `ui/input` (no `ui/select`: es Radix y no pre-renderiza sus ítems; un control
  nativo no es una primitiva nueva, igual que las casillas nativas del cotizador),
  `<WidgetTurnstile siteKey={siteKey} accion="dominio" alResolver={setToken} reinicio={reinicio} />`, y el botón,
  textualmente, `<Button type="submit" disabled={!hidratado || token === "" || estado === "consultando"}>Consultar</Button>`
  (`ui/button` no fija `type`). Un `<p role="status" aria-live="polite">` **siempre presente** en el formulario
  (vacío en `inactivo`) muestra «Consultando…», el resultado y el texto de `fallo`; los enlaces van **fuera** de ese
  `<p>`. Los errores viven en **un solo** estado `errores: Record<string, string[]>`, usado igual por la validación
  local y por el 422. Cinco estados (`EstadoIsla`): `inactivo` (región viva vacía),
  `consultando` («Consultando…» en la región viva), `resultado` («{fqdn}: {TEXTO_ESTADO[estado]}» en la región viva;
  si `disponible`, enlace «Cotizar este dominio» a `/cotizar/?servicio=dominio`; si
  `premium`, enlace «Escríbenos» a `/#contacto`), `invalido` (al enviar, textualmente:
  `const nombre = prepararNombre(valorDelInput); if (!nombreValido(nombre)) { …invalido… } else { consultarDominio(nombre, tld, token, apiUrl) }`;
  si falla `nombreValido` antes de enviar:
  `errores = { nombre: [ERROR_NOMBRE] }`, que da `<p id={idError("nombre")}>` y `{...atributosError("nombre", errores)}`
  (`aria-invalid` y `aria-describedby`) en `campo-nombre`, y foco a `campo-nombre`; si vino 422: por cada elemento de `erroresEnOrden(errores)`,
  `<p id={idError(campo)}>` con su `mensaje` y `atributosError(campo, …)` en `campo-nombre`, `campo-tld` o
  `campo-cf-turnstile-response`, foco al primero; si `hayErroresFueraDeLista(errores)`, además
  `MENSAJES.validacionGeneral` en `<p role="alert">`), `fallo` (en la región viva: `MENSAJES.limite` si 429; `TEXTO_ESTADO.desconocido` en cualquier otro caso).
  Tras **cada** respuesta (`ok` o no, incluida una excepción de red) aplica `trasRespuesta(r)`: pone el token en
  `""` e incrementa `reinicio` (el visitante se queda en `/dominio/` y puede consultar otra vez). El estado nunca se comunica solo con color.
  Mismo patrón que `FormularioContacto.tsx`: `<form method="post" noValidate onSubmit={…}>` con `preventDefault`,
  botón `disabled` hasta que `useEffect(() => setHidratado(true), [])` corre; `id="campo-nombre"` en el input,
  `id="campo-tld"` en el `<select>` nativo, cada uno con su `<Label htmlFor>`, y Turnstile en
  `<div id="campo-cf-turnstile-response" tabIndex={-1}>`.
- `astro-sitios/src/pages/[servicio].astro`: en el frontmatter se agregan solo
  `import ConsultaDominio from "../components/ConsultaDominio";` y `import { tldsDe } from "../lib/dominio";` (si
  `servicioPorSlug` no está ya importado, también su import desde `../lib/catalogo`), y el hueco existente pasa a
  `<div id="consulta-dominio"><ConsultaDominio client:visible tlds={tldsDe(servicioPorSlug("dominio"))} /><noscript>Para consultar un dominio necesitas JavaScript. Escríbenos y lo revisamos por ti.</noscript></div>`
  (sigue apareciendo solo en `dominio`, en la misma posición). Cambian el hueco y esos imports; nada más.

**Test (primero):** `astro-sitios/tests/dominio.test.ts`

```ts
import { describe, expect, it, vi } from "vitest";
import { servicioPorSlug } from "../src/lib/catalogo";
import { consultarDominio, erroresEnOrden, esRespuestaDominio, hayErroresFueraDeLista, nombreValido, prepararNombre, TEXTO_ESTADO, tldsDe, trasRespuesta } from "../src/lib/dominio";

const respuesta = (status: number, cuerpo: unknown = {}) =>
  vi.fn(async () => new Response(JSON.stringify(cuerpo), { status, headers: { "Content-Type": "application/json" } }));
const comoFetch = (f: unknown) => f as typeof fetch;

describe("consulta de dominio", () => {
  it("prepara y valida el nombre como el servidor", () => {
    expect(prepararNombre("  MiPyme ")).toBe("mipyme");
    for (const ok of ["mipyme", "a", "mi-pyme-2", "a".repeat(63)]) expect(nombreValido(ok), ok).toBe(true);
    for (const malo of ["mi.pyme", "-a", "a-", "", "a".repeat(64), "muñoz", "xn--muoz-7ta", "a b", "x:80"]) expect(nombreValido(malo), malo).toBe(false);
  });
  it("toma las terminaciones del catálogo", () => {
    expect(tldsDe(servicioPorSlug("dominio"))).toEqual([
      { valor: "cl", etiqueta: ".cl" }, { valor: "com", etiqueta: ".com" }, { valor: "net", etiqueta: ".net" }, { valor: "org", etiqueta: ".org" },
    ]);
    expect(tldsDe(undefined)).toEqual([]);
  });
  it("usa los textos de la spec", () => {
    expect(TEXTO_ESTADO).toEqual({
      disponible: "Parece disponible: se confirma al registrar", registrado: "Ya está registrado",
      premium: "Es premium: lo cotizamos a mano", desconocido: "No pudimos verificar. Prueba de nuevo en unos minutos",
    });
  });
  it("consulta con POST JSON, sin credenciales", async () => {
    const datos = { fqdn: "mipyme.cl", estado: "disponible", consultado_en: "2026-12-10T12:00:00-03:00" };
    const f = respuesta(200, { data: datos });
    expect(await consultarDominio("mipyme", "cl", "tok", "https://api.test", comoFetch(f))).toEqual({ ok: true, datos });
    const llamada = f.mock.calls[0] as unknown as [string, RequestInit] | undefined;
    if (!llamada) throw new Error("no hubo llamada");
    const [url, init] = llamada;
    expect(url).toBe("https://api.test/api/sitios/dominios/consulta");
    expect(init.method).toBe("POST");
    expect(init.credentials).toBe("omit");
    expect((init.headers as Record<string, string>)["Content-Type"]).toBe("application/json");
    expect(JSON.parse(init.body as string)).toEqual({ nombre: "mipyme", tld: "cl", "cf-turnstile-response": "tok" });
  });
  it("nunca convierte un error o un dato raro en disponible", async () => {
    expect(await consultarDominio("a", "cl", "t", "https://api.test", comoFetch(respuesta(200, { data: { estado: "disponible" } }))))
      .toEqual({ ok: false, tipo: "servicio" });
    expect(await consultarDominio("a", "cl", "t", "https://api.test", comoFetch(respuesta(429)))).toEqual({ ok: false, tipo: "limite" });
    expect(await consultarDominio("a", "cl", "t", "https://api.test", comoFetch(respuesta(422, { errors: { nombre: ["x"] } }))))
      .toEqual({ ok: false, tipo: "validacion", errores: { nombre: ["x"] } });
    const caida = vi.fn(async () => { throw new TypeError("red"); });
    expect(await consultarDominio("a", "cl", "t", "https://api.test", comoFetch(caida))).toEqual({ ok: false, tipo: "red" });
    expect(esRespuestaDominio({ fqdn: "a.cl", estado: "libre", consultado_en: "x" })).toBe(false);
  });
  it("reinicia Turnstile tras cada respuesta, también tras un ok", () => {
    const datos = { fqdn: "mipyme.cl", estado: "disponible" as const, consultado_en: "x" };
    expect(trasRespuesta({ ok: true, datos })).toEqual({ estado: "resultado", reiniciar: true });
    expect(trasRespuesta({ ok: false, tipo: "validacion", errores: { nombre: ["x"] } })).toEqual({ estado: "invalido", reiniciar: true });
    expect(trasRespuesta({ ok: false, tipo: "limite" })).toEqual({ estado: "fallo", reiniciar: true });
    expect(trasRespuesta({ ok: false, tipo: "red" })).toEqual({ estado: "fallo", reiniciar: true });
  });
  it("ordena los errores del servidor por campo", () => {
    const errores = { "cf-turnstile-response": ["t"], tld: ["d"], nombre: ["n", "n2"], otro: ["o"] };
    expect(erroresEnOrden(errores)).toEqual([
      { campo: "nombre", mensaje: "n" }, { campo: "tld", mensaje: "d" }, { campo: "cf-turnstile-response", mensaje: "t" },
    ]);
    expect(hayErroresFueraDeLista(errores)).toBe(true);
    expect(hayErroresFueraDeLista({ nombre: ["n"] })).toBe(false);
  });
});
```

**Test (primero):** `astro-sitios/tests/dominio.dist.ts` (lee `dist/`, corre con `npm run test:dist`)

```ts
import { describe, expect, it } from "vitest";
import { readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";

const dist = new URL("../dist/", import.meta.url).pathname;
function paginas(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? paginas(p) : p.endsWith(".html") ? [p] : [];
  });
}

describe("consulta de dominio publicada", () => {
  it("vive solo en /dominio/, dentro del hueco, con etiquetas y terminaciones", () => {
    const h = readFileSync(join(dist, "dominio/index.html"), "utf8");
    const ini = h.indexOf('id="consulta-dominio"');
    const fin = h.indexOf('id="incluye"');
    expect(ini).toBeGreaterThan(-1);
    expect(fin).toBeGreaterThan(ini);
    const hueco = h.slice(ini, fin);
    expect(hueco).toMatch(/<astro-island[^>]*component-url="[^"]*ConsultaDominio/);
    expect(hueco).toContain(">Nombre del dominio<");
    expect(hueco).toContain(">Terminación<");
    for (const t of [".cl", ".com", ".net", ".org"]) expect(hueco).toContain(`>${t}<`);
    expect(hueco).toContain("Para consultar un dominio necesitas JavaScript.");
    expect(hueco).toMatch(/<form[^>]*method="post"/);
    expect(hueco.match(/<button[^>]*type="submit"[^>]*>/)?.[0] ?? "").toMatch(/\bdisabled\b/);
    expect(hueco).toMatch(/<label[^>]*for="campo-nombre"/);
    expect(hueco).toMatch(/id="campo-nombre"/);
    expect(hueco).toMatch(/role="status"/);
    const otras = paginas(dist).filter((p) => !p.endsWith("dominio/index.html"));
    for (const p of otras) expect(readFileSync(p, "utf8"), p).not.toContain("ConsultaDominio");
  });
});
```

**Revisión en vivo (UI, después del verde):** con el build de la verificación,
`~/bin/carga-segura astro-preview -- npm --prefix astro-sitios run preview -- --port 4329` y capturas de `/dominio/`
(sección de consulta) en 1280×800 y 390×844 en `.superpowers/minimax/sitios-dominio/capturas/` (no se
commitean); recorrido solo con teclado anotado en `capturas/notas.md` (orden de foco, foco visible, error en
texto). El sitio solo tiene modo oscuro (scaffold). Sin navegador en el entorno: anotarlo en `bloqueo.md` y seguir.

**Orden de los pasos (fijo):** (1) escribir `dominio.test.ts` y registrar su rojo; (2) crear `src/lib/dominio.ts`
y `ConsultaDominio.tsx` y dejar `npm test -- dominio` en verde; (3) escribir `dominio.dist.ts` y correr el rojo sobre
`dist/`: el build debe terminar en 0 (`astro check` revisa también `tests/`) y `test:dist` debe fallar **solo** por
la aserción `astro-island…ConsultaDominio`; si el build sale distinto de 0, `bloqueo.md`; (4) editar `[servicio].astro`.

**Verificación:**

```
bash $S/verificar.sh sitios-dominio 5 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- dominio'
# antes de cambiar [servicio].astro: build en verde (registro propio) y, aparte, rojo del test sobre dist/ (el hueco todavía no contiene ConsultaDominio)
bash $S/verificar.sh sitios-dominio 5 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-dominio 5 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- dominio'
bash $S/verificar.sh sitios-dominio 5 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-dominio 5 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-dominio 5 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-dominio 5 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Rojo: `src/lib/dominio.ts` no existe. Verde: build en 0; Vitest completo en verde (`dominio.test.ts` aporta 7
casos); `test:dist` en verde (`dominio.dist.ts` aporta 1 caso; `paginas`/`seo`/`publicadoContacto` siguen
verdes, el hueco sigue entre `problema` e `incluye`); typecheck sin errores.

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): isla de consulta de dominio en /dominio/" -- astro-sitios/src/lib/dominio.ts astro-sitios/src/components/ConsultaDominio.tsx "astro-sitios/src/pages/[servicio].astro" astro-sitios/tests/dominio.test.ts astro-sitios/tests/dominio.dist.ts`.

## Verificación final

```
bash $S/verificar.sh sitios-dominio final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
bash $S/verificar.sh sitios-dominio final '~/bin/carga-segura phpstan -- bash -c "cd filament-admin && vendor/bin/phpstan analyse --memory-limit=1G --no-progress"'
bash $S/verificar.sh sitios-dominio final '~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint --test app/Sitios/Dominios app/Http/Requests/Sitios/ConsultaDominioRequest.php app/Http/Controllers/Api/Sitios/DominioController.php app/Providers/AppServiceProvider.php routes/api.php tests/Feature/Sitios/NombreDeDominioTest.php tests/Feature/Sitios/WhoisNicClTest.php tests/Feature/Sitios/NamecheapCheckTest.php tests/Feature/Sitios/ConsultaDominioTest.php"'
bash $S/verificar.sh sitios-dominio final 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-dominio final '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-dominio final '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-dominio final '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-dominio final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-dominio/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-dominio final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-dominio/base.txt)" .'
bash $S/verificar.sh sitios-dominio final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-dominio/base.txt)" .'
```

## Respuesta a la crítica

**Histórico: las cifras vigentes son las de cada `## Tarea`.**

Ronda 1 (opus, 12 objeciones). Se aceptaron todas:
- 1: `trasRespuesta` puro: reinicia Turnstile tras cada respuesta, también tras `ok`; botón deshabilitado sin token.
- 2: `<select>` nativo en vez de `ui/select` (Radix no pre-renderiza los ítems).
- 3: más de 64 KB → `null`, con aserción `toBeNull()`.
- 4: premium solo si está disponible; fila «registrado premium» (`NamecheapCheckTest` 19).
- 5: `erroresEnOrden` y `hayErroresFueraDeLista` puros con test (`dominio.test.ts` 7).
- 6: props completas de `WidgetTurnstile`.
- 7: cabeceras como objeto literal.
- 8: caso «documenta el contrato de la ruta» (`ConsultaDominioTest` 16).
- 9: cambian el hueco y los imports del frontmatter.
- 10: el archivo temporal del servidor de prueba se borra con `register_shutdown_function`.
- 11: rojo registrado del test sobre `dist/`.
- 12: las terminaciones se calculan en la página y llegan como prop; la isla no importa el catálogo.

Ronda 2 (opus, 11 objeciones). Se aceptaron todas:
- 1: el caso XXE pasa a un documento válido con DTD sin usar (sin el filtro daría Disponible) y se agrega
  `<!entity` en minúsculas (`NamecheapCheckTest` 20).
- 2: el test del límite global comprueba que el controlador suma (`attempts` = 1 tras un 200).
- 3: `parent::__construct($mensaje)`, mensaje no vacío en el dataset, caso de textos exactos (Tarea 1: 17) y
  textos exactos de `nombre` y Turnstile en la Tarea 4.
- 4: el test del contrato recorta la sección de dominios.
- 5: orden fijo de pasos en la Tarea 5.
- 6: `type="submit"` explícito en el botón.
- 7: región viva `role="status"` siempre presente; aserción en `dominio.dist.ts`.
- 8: un solo estado de errores, con `atributosError` también en la validación local.
- 9: `Http::preventStrayRequests()` en `ConsultaDominioTest` y `NamecheapCheckTest`.
- 10: `tldsDe` sobre `opcionesDe` del cotizador.
- 11: el DNS sin tope queda como riesgo en Fuera de alcance.

Ronda 3 (opus, 7 objeciones). Se aceptaron todas:
- 1: modo `goteo` y caso de plazo total (Tarea 2).
- 2: `WhoisNicCl` registra `sitios.dominio.fallo` sin contenido; caso con `Log::spy()` (Tarea 2: 15).
- 3: comprobación del `doctype` después de parsear; el caso en minúsculas pasa a `DTD en UTF-16`.
- 4: build y rojo de `test:dist` en dos registros separados.
- 5: `Log::spy()` y `shouldNotHaveReceived` en el caso `.cl`.
- 6: lectura literal con `$r->string(...)->toString()`.
- 7: prerrequisitos en `CONTRATO-SITIOS.md` (con `whois.nic.cl` en el test) y viñeta en `ESTADO.md`.

Ronda 4 (opus, 7 objeciones). Se aceptaron todas:
- 1: `tldsDe` con predicado de tipo explícito sobre `Extract<OpcionCotizable, { tipo: "lista" }>`.
- 2: `SocketWhois` con `try/catch/finally` después de conectar.
- 3: motivos de log de Namecheap (`dtd`, `formato`, `estado`, `error_no`) y caso con `Log::spy()`.
- 4: el test de caché prueba que lo desconocido dura 60 s.
- 5: caso del `catch` de `ConsultaDeDominio` (Tarea 4: 17).
- 6: caso de control del cuerpo UTF-16 (Tarea 3: 22; si falla, `bloqueo.md`).
- 7: elegibilidad de la API de Namecheap y cuenta sandbox en los prerrequisitos.

Ronda 5 (opus, 8 objeciones, todas menores: precisión de tests y redacción). Se aplicaron todas:
- 1: `freezeTime()` en el test de caché.
- 2: la isla normaliza con `prepararNombre` antes de validar y enviar (texto literal).
- 3: `stream_set_timeout` con el tiempo restante antes de cada `fread`.
- 4: el test del contrato ubica el encabezado con `preg_match` y revisa `whois.nic.cl` en «Prerrequisitos de despliegue».
- 5: `dominio.dist.ts` exige que existan las dos anclas del hueco.
- 6: `boot()` llama a `limitarDominiosSitios()` (texto literal e imports).
- 7: Pint por tarea antes de cada commit.
- 8: el contrato de `ConsultorDeDominio` deja las excepciones de `ConexionWhois` a `ConsultaDeDominio`.

## Fuera de alcance

- Registrar dominios (lo hace César a mano tras el pago), precios premium, renovaciones y la prueba contra
  Namecheap real o su sandbox (necesita cuenta, `ClientIp` en lista blanca y red; se hace a mano antes de
  producción con las credenciales en `.env`).
- Nombres internacionalizados (ñ, tildes, punycode) y TLDs fuera de `cl|com|net|org`.
- Pasar el fqdn consultado a `/cotizar/` (el cotizador elige TLD; el nombre se pide al contratar).
- Política de uso del whois de NIC Chile (límite de consultas por IP): `[PENDIENTE CÉSAR: revisar la política
  de NIC Chile antes de producción]`; la caché y el límite global de 500/h acotan el volumen.
- La resolución DNS de `whois.nic.cl` no tiene tope propio (`stream_socket_client` no acota `getaddrinfo`): si el
  monitoreo muestra latencias de más de 6 s, mover la consulta `.cl` a un job con tope. No se resuelve la IP a mano
  ni se deja fija en el código.
- Guardar consultas en base de datos; cualquier archivo de `astro-front/`; push, PR y merge.

## Sellado forzado (César, 10-dic)

Ronda 5 de 5. Las 8 objeciones de la última crítica eran menores (precisión de tests, redacción y un orden de
comandos), ninguna de diseño, seguridad ni datos, y todas quedaron aplicadas en este cuerpo tal como las prescribió
el crítico (ver «Ronda 5» en la respuesta a la crítica). Por la regla de la ronda 5 del encargo de César, se sella
con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
