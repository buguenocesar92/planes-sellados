## Datos de cliente: no

Copia literal del plan sellado `astro-bloqueos-pr31-r2` (sellado sin crítica externa el 2-dic); se critica post hoc, sin re-sellar.

# Plan: cerrar del lado Laravel los 5 bloqueos del sitio Astro (PR #31) (r2)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-astro-bloqueos` · rama
`feature/astro-bloqueos-pr31`, creada desde `origin/develop` (7d02937). Es el paso 1 del orden de la spec
`docs/superpowers/specs/2026-12-01-studio-a-portal-astro-design.md` (rama `feature/docs-studio-astro-spec`, commit
d69382e), aprobada por César el 1-dic-2026 con las recomendaciones del arquitecto. Los 5 bloqueos son los de la
§6 de `docs/superpowers/specs/2026-11-16-sitio-astro-design.md`, que viene en el PR #31 (borrador,
`feature/claude-sitio-astro`). Este plan **no toca** `frontend-astro/` ni la rama del PR: deja listo el backend para
que el PR consuma la API.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`, ni la rama del PR #31.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-astro-bloqueos/pest.sh [args de pest]`. Si ese guion no existe, detente y avisa: lo prepara
  el coordinador, no tú.
- No cambies dependencias.
- El CORS es una **lista explícita de orígenes desde la configuración**. Nunca `*`, nunca un patrón con comodín y
  nunca un origen que decida el cliente (no se refleja el `Origin` que llega).


## Ronda r2 (por qué existe y qué evidencia vale)

r2 de `astro-bloqueos-pr31`: el código ya está construido y commiteado (mismo worktree y rama, PR #44). La r1 quedó con
verificaciones de suite por carpeta en rojo porque el servicio `registry-test` no existe en el Xeon; esas suites no se
pueden repetir en local (régimen del 2-dic: sin docker ni suites). La evidencia de r2 va desde cero, en
`.superpowers/minimax/astro-bloqueos-pr31-r2/verificacion.txt`, y es exactamente esta (sustituye a todas las listas «Verificación» de
abajo; los rojos quedaron registrados en la r1):

- Tarea 1: `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/OrigenesDelSitioTest.php` → 0.
- Tarea 2: `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/Antibots/TurnstilePorHostTest.php` → 0.
- Tarea 3: `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/TextosDelFormularioYFaqEnLaApiTest.php` → 0, y `<CI>` → 0 (cubre ApiPublica, Contacto, Sitio y Admin con `registry-test`).
- Tarea 4: `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ReglaDelCorteAstroTest.php` → 0.
- Final: `./vendor/bin/pint --test` → 0, y `<CI>` → 0 (suite completa, PHPStan y Playwright en GitHub).

`<CI>` es el comando literal del coordinador:
`gh pr checks 44 -R buguenocesar92/hefesto-portal --watch --interval 300 && test "$(gh pr view 44 -R buguenocesar92/hefesto-portal --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 44 -R buguenocesar92/hefesto-portal --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`
No hay código nuevo que construir en r2. Si un revisor pide cambios, se corrigen en ronda con la misma evidencia.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.

## Diagnóstico

Los 5 bloqueos del PR #31 (`2026-11-16-sitio-astro-design.md` §6), contra `origin/develop`:

1. **Turnstile rechaza otro host.** `HttpTurnstileVerifier::verificar()`
   (`app/Services/Antibots/HttpTurnstileVerifier.php:56-62`) exige que el `hostname` del token sea el de `APP_URL`.
   Un token resuelto en el sitio Astro (otro dominio) se rechaza siempre, así que el contacto y el chat del sitio
   nuevo no pueden funcionar. La comprobación por acción (`:64`) sí sirve y se conserva.
   - Las acciones que usa la API pública son `contacto` (`app/Http/Requests/Contacto/EnviarContactoRequest.php:50`)
     y `chat` (`app/Http/Requests/Asistente/PreguntaDelChatRequest.php:37`). Todas las demás (`registro`,
     `recuperar`, `alta-*`, `estudio-*`, `maqueta-subida`, `asistente`) son formularios del portal y **no** deben
     aceptar tokens de otro host.
   - `contacto` es **compartida** entre el formulario Blade y la API: `EnviarContactoApiRequest`
     (`app/Http/Requests/Contacto/EnviarContactoApiRequest.php:33-38`) hereda las reglas de `EnviarContactoRequest`,
     incluida `TurnstileRule('contacto')`. Una acción distinta (`contacto-api`) rompería el cliente Astro del PR #31,
     que firma con `action: 'contacto'` y `data-action="contacto"` en código
     (`frontend-astro/src/components/FormularioContacto.tsx:112` y `:382` en `origin/feature/claude-sitio-astro`), y
     ese archivo está fuera de alcance. Decisión: se **conserva** la acción compartida, se documenta y se prueba
     (Tarea 2). Consecuencia aceptada: un token del sitio Astro con acción `contacto` también lo acepta el formulario
     Blade del portal. Riesgo bajo: Cloudflare marca cada token como de un solo uso (`timeout-or-duplicate` al
     repetirlo), ambos endpoints tienen su propio cupo, y los dos son el mismo formulario de contacto.
2. **Los textos del formulario y de «enviado» no están en la API.**
   `SiteContentSeeder::PAGINA_POR_SECCION` (`database/seeders/SiteContentSeeder.php:24-33`) no copia
   `formulario_contacto` (`lang/es/sitio.php:409-438`). Además, el `bajada` de Blade dice «no guardamos tu mensaje en
   ninguna base de datos», que es cierto para el formulario Blade (`app/Http/Controllers/Contacto/ContactoController.php:31`)
   pero **falso** para la API, que lo guarda cifrado `retencion_dias` = 180 (`config/contacto.php:45`). El PR #31
   resolvió esto con textos fijos en `frontend-astro/src/i18n/formulario.ts`, que no se editan desde el panel.
   - `SiteContent::PAGINAS` (`app/Models/SiteContent.php:35`) no tiene una página `contacto`, y el modelo rechaza
     una página desconocida (`:60-62`).
3. **Las FAQ.** Las preguntas ya están en la API (`faqs`, `FaqSeeder`, recurso `faq-es`/`faq-en` con `categoria`).
   Lo que falta son los **encabezados de la sección** (`faq.etiqueta`, `faq.titulo_1`, `faq.titulo_2`,
   `faq.bajada`, `lang/es/sitio.php:378-382`), que el PR #31 escribió a mano en `frontend-astro/src/lib/preguntas.ts`.
4. **La regla escrita.** `CLAUDE.md:470-471` («toda URL indexable sigue siendo Blade») y
   `.ai/rules/sitio-publico.md` (sin mención del corte) dicen que todo lo indexable es Blade, sin condición. Hay que
   enmendarlos para que digan qué rige hasta el corte y qué después, según la spec aprobada el 1-dic.
5. **CORS.** El `POST` del contacto y del chat ya tiene CORS por origen exacto
   (`app/Support/ApiPublica/CorsServiceConOrigenesExactos.php:28-50`, probado en
   `tests/Feature/ApiPublica/ContactoPorLaApiTest.php:159-173` y `ChatTest.php:493`). Lo que falta es que la lista
   sea confiable:
   - `config/cors.php:13-16` solo quita `*` y vacíos. Un origen con barra final (`https://x.cl/`), con ruta, con
     comodín de subdominio (`https://*.x.cl`), con credenciales o `http://` público pasa a la lista: o no calza
     nunca (el sitio queda roto en silencio) o abre más de lo que se quiso;
   - nada avisa en producción si la lista trae algo inválido o un origen local;
   - Turnstile (bloqueo 1) necesita los **mismos** hosts. Si se configuran por separado, se desalinean.
   - `ArranqueDeProduccion::problemas()` (`app/Support/Seguridad/ArranqueDeProduccion.php:39-90`) es el lugar donde
     el proyecto ya rechaza configuraciones peligrosas de producción. Su docblock (`:9-35`) enumera cada regla y
     hay que sumarle las nuevas.
6. **CORS con credenciales del área de cliente (mismo defecto, más grave).** `config/area-cliente.php:21-24` arma
   `area-cliente.origenes` con el mismo filtro débil (solo quita `*` y vacíos), y
   `app/Support/AreaCliente/OrigenesPermitidos.php:37-43` lo repite en tiempo de ejecución. Esa lista la usa
   `app/Http/Middleware/AreaCliente/CorsDelAreaCliente.php:53-60` con `supports_credentials => true` (y
   `OrigenDelAreaCliente.php:49` para rechazar escrituras). Un `http://` público ahí manda la cookie de sesión a un
   origen sin TLS; una barra final o una ruta dejan el área de cliente rota en silencio. Se corrige con la misma
   clase y la misma comprobación de arranque, sobre `AREA_CLIENTE_ORIGENES` (variable **separada**: no se fusiona
   con `API_PUBLICA_ORIGENES`, porque una va con credenciales y la otra no).
7. **Entorno de pruebas.** `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php:249,253,271` y
   `tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php:92` exigen `ArranqueDeProduccion::problemas(true)
   === []`. `phpunit.xml` no fija `API_PUBLICA_ORIGENES` ni `AREA_CLIENTE_ORIGENES`, así que un `.env` de desarrollo
   con `http://localhost:4321` los volvería rojos al sumar las reglas nuevas. Se fijan vacías con `force="true"`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Basta una clase pequeña que valida y normaliza listas de
  orígenes, leída por cuatro archivos de config y por `OrigenesPermitidos`, y una condición más en el verificador.
  Un patrón no agregaría nada.

## Tarea 1: listas de orígenes validadas (sitio y área de cliente), para CORS, Turnstile y arranque

### Test de aceptación (archivo nuevo `tests/Feature/ApiPublica/OrigenesDelSitioTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

Sin funciones ni constantes globales: los ayudantes son cierres guardados en `$this` dentro de `beforeEach`.

Qué tiene que estar rojo antes del cambio:
- Todo el archivo falla de entrada porque `OrigenesDelSitio` no existe. Eso **no basta**.
- Tienen que fallar **por comportamiento** (aunque la clase existiera vacía): «extremo a extremo: API_PUBLICA_ORIGENES
  con barra final…» (hoy la barra queda en la lista y el preflight no recibe la cabecera), «extremo a extremo:
  AREA_CLIENTE_ORIGENES con barra final…» y «OrigenesPermitidos vuelve a validar…» (hoy `lista()` devuelve
  `https://sitio.hefesto.test/` y `http://otro.hefesto.test`). Por eso hay un segundo rojo con `--filter`.
- «el CORS responde al origen exacto de la lista…» (caso positivo) y «el CORS no refleja…» pasan antes y después:
  son guardas de regresión, no prueban el cambio.

```php
<?php

declare(strict_types=1);

use App\Support\ApiPublica\OrigenesDelSitio;
use App\Support\AreaCliente\OrigenesPermitidos;
use App\Support\Seguridad\ArranqueDeProduccion;

beforeEach(function (): void {
    // Lee un archivo de config con variables de entorno puestas solo durante la lectura, y las restaura.
    $this->leerConfigCon = static function (array $variables, string $archivo): array {
        $previos = [];

        foreach ($variables as $nombre => $valor) {
            $previos[$nombre] = [$_ENV[$nombre] ?? null, $_SERVER[$nombre] ?? null, getenv($nombre)];
            $_ENV[$nombre] = $valor;
            $_SERVER[$nombre] = $valor;
            putenv("{$nombre}={$valor}");
        }

        try {
            return require config_path($archivo);
        } finally {
            foreach ($previos as $nombre => [$env, $server, $getenv]) {
                if ($env === null) {
                    unset($_ENV[$nombre]);
                } else {
                    $_ENV[$nombre] = $env;
                }
                if ($server === null) {
                    unset($_SERVER[$nombre]);
                } else {
                    $_SERVER[$nombre] = $server;
                }
                putenv($getenv === false ? $nombre : "{$nombre}={$getenv}");
            }
        }
    };

    $this->preflight = fn (string $ruta, string $origen) => $this->call('OPTIONS', $ruta, server: [
        'HTTP_ORIGIN' => $origen,
        'HTTP_ACCESS_CONTROL_REQUEST_METHOD' => 'POST',
    ]);
});

it('acepta orígenes exactos, los normaliza y quita repetidos', function () {
    $resultado = OrigenesDelSitio::desde(' https://Hefesto-Studio.cl , https://www.hefesto-studio.cl/ ,http://localhost:4321,https://hefesto-studio.cl:443,https://localhost,http://127.0.0.1:4321,http://[::1]:4321');

    expect($resultado['validos'])->toBe([
        'https://hefesto-studio.cl', 'https://www.hefesto-studio.cl', 'http://localhost:4321',
        'https://localhost', 'http://127.0.0.1:4321', 'http://[::1]:4321',
    ])->and($resultado['descartados'])->toBe([]);
});

it('descarta comodines, rutas, http público, hosts inválidos e IP literales', function (string $entrada) {
    $resultado = OrigenesDelSitio::desde($entrada);

    expect($resultado['validos'])->toBe([])
        ->and($resultado['descartados'])->toBe([$entrada]);
})->with([
    'comodín' => ['*'],
    'comodín de subdominio' => ['https://*.hefesto-studio.cl'],
    'con ruta' => ['https://hefesto-studio.cl/api'],
    'con consulta' => ['https://hefesto-studio.cl?x=1'],
    'con fragmento' => ['https://hefesto-studio.cl#a'],
    'sin esquema' => ['hefesto-studio.cl'],
    'http público' => ['http://hefesto-studio.cl'],
    'otro esquema' => ['ftp://hefesto-studio.cl'],
    'null literal' => ['null'],
    'guion bajo' => ['https://hefesto_studio.cl'],
    'solo puntos' => ['https://..'],
    'etiqueta que empieza con guion' => ['https://-x.cl'],
    'punto final' => ['https://x.cl.'],
    'sin punto' => ['https://intranet'],
    'IPv4 privada' => ['https://10.0.0.5'],
    'IPv4 cero' => ['https://0.0.0.0'],
    'IPv4 abreviada' => ['https://127.1'],
    'IPv6 que no es ::1' => ['https://[::2]'],
]);

it('una entrada con @ se descarta enmascarada antes de interpretarla, y la clave nunca aparece', function (string $entrada, string $enmascarado, string $secreto) {
    $resultado = OrigenesDelSitio::desde($entrada);

    expect($resultado['validos'])->toBe([])
        ->and($resultado['descartados'])->toBe([$enmascarado])
        ->and(implode(' ', $resultado['descartados']))->not->toContain($secreto);
})->with([
    'usuario y clave' => ['https://usuario:clave@hefesto-studio.cl', 'https://***@hefesto-studio.cl', 'usuario:clave'],
    'sin esquema' => ['usuario:clave@x.cl', '***@x.cl', 'usuario:clave'],
    'clave con #' => ['https://u:p#ss@x.cl', 'https://***@x.cl', 'p#ss'],
    'clave con /' => ['https://u:pa/ss@x.cl', 'https://***@x.cl', 'pa/ss'],
    'clave con ?' => ['https://u:pa?ss@x.cl', 'https://***@x.cl', 'pa?ss'],
    'clave con @' => ['HTTPS://u:x@y@x.cl', 'HTTPS://***@x.cl', 'x@y'],
]);

it('una lista vacía no abre nada', function () {
    expect(OrigenesDelSitio::desde(''))->toBe(['validos' => [], 'descartados' => []])
        ->and(OrigenesDelSitio::desde(' , ,'))->toBe(['validos' => [], 'descartados' => []]);
});

it('los hosts del sitio salen de los orígenes válidos, sin esquema ni puerto', function () {
    expect(OrigenesDelSitio::hosts(['https://hefesto-studio.cl', 'https://www.hefesto-studio.cl', 'http://localhost:4321']))
        ->toBe(['hefesto-studio.cl', 'www.hefesto-studio.cl', 'localhost']);
});

it('cors, api-publica y antibots leen la misma variable API_PUBLICA_ORIGENES', function () {
    $variables = ['API_PUBLICA_ORIGENES' => 'https://hefesto-studio.cl/,https://*.malo.cl'];

    $cors = ($this->leerConfigCon)($variables, 'cors.php');
    $api = ($this->leerConfigCon)($variables, 'api-publica.php');
    $antibots = ($this->leerConfigCon)($variables, 'antibots.php');

    expect($cors['allowed_origins'])->toBe(['https://hefesto-studio.cl'])
        ->and($cors['allowed_origins_patterns'])->toBe([])
        ->and($cors['supports_credentials'])->toBeFalse()
        ->and($api['origenes_descartados'])->toBe(['https://*.malo.cl'])
        ->and($antibots['turnstile']['hosts_del_sitio'])->toBe(['hefesto-studio.cl'])
        ->and($antibots['turnstile']['acciones_del_sitio'])->toBe(['contacto', 'chat']);
});

it('area-cliente valida AREA_CLIENTE_ORIGENES con la misma regla', function () {
    $area = ($this->leerConfigCon)(
        ['AREA_CLIENTE_ORIGENES' => 'https://sitio.hefesto.test/,http://sitio.hefesto.test,https://sitio.hefesto.test/app'],
        'area-cliente.php',
    );

    expect($area['origenes'])->toBe(['https://sitio.hefesto.test'])
        ->and($area['origenes_descartados'])->toBe(['http://sitio.hefesto.test', 'https://sitio.hefesto.test/app']);
});

it('el CORS responde al origen exacto de la lista y anuncia POST en el contacto', function () {
    config()->set('cors.allowed_origins', ['https://sitio.hefesto.test']);

    $respuesta = ($this->preflight)('/api/v1/publico/contacto', 'https://sitio.hefesto.test');

    expect($respuesta->headers->get('Access-Control-Allow-Origin'))->toBe('https://sitio.hefesto.test')
        ->and((string) $respuesta->headers->get('Access-Control-Allow-Methods'))->toContain('POST');
});

it('el CORS no refleja un origen que no está en la lista, aunque se le parezca', function (string $origen) {
    config()->set('cors.allowed_origins', ['https://sitio.hefesto.test']);

    expect(($this->preflight)('/api/v1/publico/contacto', $origen)->headers->has('Access-Control-Allow-Origin'))->toBeFalse();
})->with([
    'subdominio' => ['https://otro.sitio.hefesto.test'],
    'sufijo' => ['https://sitio.hefesto.test.atacante.test'],
    'http' => ['http://sitio.hefesto.test'],
    'null' => ['null'],
]);

it('extremo a extremo: API_PUBLICA_ORIGENES con barra final igual habilita el preflight del origen', function () {
    config()->set('cors', ($this->leerConfigCon)(['API_PUBLICA_ORIGENES' => 'https://sitio.hefesto.test/'], 'cors.php'));

    $respuesta = ($this->preflight)('/api/v1/publico/contacto', 'https://sitio.hefesto.test');

    expect($respuesta->headers->get('Access-Control-Allow-Origin'))->toBe('https://sitio.hefesto.test')
        ->and((string) $respuesta->headers->get('Access-Control-Allow-Methods'))->toContain('POST');
});

it('extremo a extremo: AREA_CLIENTE_ORIGENES con barra final habilita el CORS con credenciales, y un http público no', function () {
    config()->set('area-cliente', ($this->leerConfigCon)(
        ['AREA_CLIENTE_ORIGENES' => 'https://sitio.hefesto.test/,http://inseguro.hefesto.test'],
        'area-cliente.php',
    ));

    $admitido = ($this->preflight)('/api/v1/cliente/sesion', 'https://sitio.hefesto.test');
    $inseguro = ($this->preflight)('/api/v1/cliente/sesion', 'http://inseguro.hefesto.test');

    expect($admitido->headers->get('Access-Control-Allow-Origin'))->toBe('https://sitio.hefesto.test')
        ->and($admitido->headers->get('Access-Control-Allow-Credentials'))->toBe('true')
        ->and($inseguro->headers->has('Access-Control-Allow-Origin'))->toBeFalse();
});

it('OrigenesPermitidos vuelve a validar la lista aunque la config se cambie en caliente', function () {
    config()->set('area-cliente.origenes', ['https://sitio.hefesto.test/', 'http://otro.hefesto.test', 'https://*.x.cl', '*', 'https://x.cl/ruta']);

    expect(OrigenesPermitidos::lista())->toBe(['https://sitio.hefesto.test'])
        ->and(OrigenesPermitidos::admite('https://sitio.hefesto.test'))->toBeTrue()
        ->and(OrigenesPermitidos::admite('http://otro.hefesto.test'))->toBeFalse()
        ->and(OrigenesPermitidos::admite('https://sitio.hefesto.test/'))->toBeFalse();
});

it('en producción, una entrada descartada impide arrancar', function (string $variable, string $clave) {
    config()->set('api-publica.origenes_descartados', []);
    config()->set('area-cliente.origenes_descartados', []);
    config()->set($clave, ['https://*.malo.cl']);

    expect(implode(' ', ArranqueDeProduccion::problemas(true)))
        ->toContain("{$variable} trae entradas que no son un origen https exacto: https://*.malo.cl");
})->with([
    'sitio' => ['API_PUBLICA_ORIGENES', 'api-publica.origenes_descartados'],
    'área de cliente' => ['AREA_CLIENTE_ORIGENES', 'area-cliente.origenes_descartados'],
]);

it('en producción, un origen local impide arrancar', function (string $variable, string $clave, string $local) {
    config()->set('cors.allowed_origins', []);
    config()->set('area-cliente.origenes', []);
    config()->set($clave, [$local]);

    expect(implode(' ', ArranqueDeProduccion::problemas(true)))
        ->toContain("{$variable} no admite orígenes locales en producción: {$local}");
})->with([
    'sitio' => ['API_PUBLICA_ORIGENES', 'cors.allowed_origins'],
    'área de cliente' => ['AREA_CLIENTE_ORIGENES', 'area-cliente.origenes'],
])->with(['http://localhost:4321', 'https://localhost', 'http://127.0.0.1:4321', 'http://[::1]:4321']);

it('el mensaje de arranque nunca repite la clave de una entrada descartada', function (string $entrada, string $secreto) {
    $descartados = OrigenesDelSitio::desde($entrada)['descartados'];
    config()->set('app.key', 'base64:'.base64_encode(str_repeat('k', 32)));
    config()->set('api-publica.origenes_descartados', $descartados);
    config()->set('area-cliente.origenes_descartados', $descartados);
    app()->detectEnvironment(fn (): string => 'production');

    $mensaje = '';

    try {
        ArranqueDeProduccion::comprobar();
    } catch (RuntimeException $error) {
        $mensaje = $error->getMessage();
    } finally {
        app()->detectEnvironment(fn (): string => 'testing');
    }

    expect($mensaje)->toContain('API_PUBLICA_ORIGENES')
        ->and($mensaje)->toContain('AREA_CLIENTE_ORIGENES')
        ->and($mensaje)->not->toContain($secreto);
})->with([
    ['https://usuario:clave@hefesto-studio.cl', 'usuario:clave'],
    ['usuario:clave@x.cl', 'usuario:clave'],
    ['https://u:p#ss@x.cl', 'p#ss'],
    ['https://u:pa/ss@x.cl', 'pa/ss'],
    ['https://u:pa?ss@x.cl', 'pa?ss'],
]);

it('fuera de producción no se queja, y listas vacías son válidas en producción', function () {
    config()->set('api-publica.origenes_descartados', ['*']);
    config()->set('area-cliente.origenes_descartados', ['*']);
    config()->set('cors.allowed_origins', ['http://localhost:4321']);
    config()->set('area-cliente.origenes', ['http://localhost:4321']);

    expect(ArranqueDeProduccion::problemas(false))->toBe([]);

    config()->set('api-publica.origenes_descartados', []);
    config()->set('area-cliente.origenes_descartados', []);
    config()->set('cors.allowed_origins', []);
    config()->set('area-cliente.origenes', []);

    $problemas = implode(' ', ArranqueDeProduccion::problemas(true));

    expect($problemas)->not->toContain('API_PUBLICA_ORIGENES')
        ->and($problemas)->not->toContain('AREA_CLIENTE_ORIGENES');
});
```

Rojo (los dos, por `verificar.sh`):
- `bash $S/verificar.sh astro-bloqueos-pr31 1 --rojo '~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/OrigenesDelSitioTest.php'`
- `bash $S/verificar.sh astro-bloqueos-pr31 1 --rojo '~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/OrigenesDelSitioTest.php --filter=extremo'`

### Cambio

1. `app/Support/ApiPublica/OrigenesDelSitio.php` (nuevo), `declare(strict_types=1)`, `final class`, sin estado, solo
   métodos estáticos (se llama desde archivos de config):
   - `desde(string $lista): array{validos: list<string>, descartados: list<string>}`.
     - Separa por coma, recorta espacios y salta vacíos.
     - **Primero**, antes de cualquier `parse_url`: si la entrada contiene `@`, va a `descartados` enmascarada con
       `preg_replace('#^([a-z][a-z0-9+.-]*://)?.*@#i', '$1***@', $entrada)` y se pasa a la siguiente. Nunca es válida
       (el `.*` es codicioso a propósito: una clave con `@`, `#`, `/` o `?` queda cubierta entera).
     - Si no, es válida solo si se cumple todo:
       - `parse_url` devuelve arreglo con `scheme` y `host`, sin `user`, `pass`, `query` ni `fragment`, y con `path`
         ausente o igual a `/`;
       - con el host en minúsculas: o es uno de los tres hosts locales (`localhost`, `127.0.0.1`, `[::1]`), o cumple
         **todas**: `filter_var($host, FILTER_VALIDATE_DOMAIN, FILTER_FLAG_HOSTNAME) !== false`, contiene al menos un
         `.`, no empieza ni termina en `.`, no es una IP (`filter_var($host, FILTER_VALIDATE_IP) === false`, sin
         `[`), y su última etiqueta cumple `^[a-z][a-z0-9-]*$` (esto rechaza `127.1`, `10.0.0.5`, `0.0.0.0`);
       - esquema en minúsculas `https`, o `http` solo con uno de los tres hosts locales.
     - Normaliza a `esquema://host[:puerto]` en minúsculas, sin barra final y sin el puerto por omisión (`:443` en
       https, `:80` en http). Quita repetidos conservando el primer orden.
     - Lo inválido sin `@` va a `descartados` tal como venía (recortado).
   - `hosts(list<string> $origenes): list<string>`: el host de cada origen, sin esquema ni puerto, sin repetidos.
   - `esLocal(string $origen): bool`: si el host del origen es `localhost`, `127.0.0.1` o `[::1]`.
2. `config/cors.php`: `allowed_origins` = `OrigenesDelSitio::desde((string) env('API_PUBLICA_ORIGENES', ''))['validos']`.
   Todo lo demás del archivo queda igual (`allowed_methods` sigue en `['GET']`; el `POST` lo agrega
   `CorsServiceConOrigenesExactos` solo en sus dos rutas). Actualizar el comentario de cabecera.
3. `config/api-publica.php`: agregar `'origenes_descartados'` con los `descartados` de la misma llamada, con un
   comentario que diga que el arranque de producción falla si no está vacío.
4. `config/antibots.php`, dentro de `turnstile`:
   - `'hosts_del_sitio' => OrigenesDelSitio::hosts(OrigenesDelSitio::desde((string) env('API_PUBLICA_ORIGENES', ''))['validos'])`;
   - `'acciones_del_sitio' => ['contacto', 'chat']`.
   - Comentario: los hosts del sitio Astro salen de la misma variable que el CORS, para que no se desalineen; y un
     token de esos hosts solo vale para esas dos acciones.
5. `config/area-cliente.php:21-27`: `$origenes = OrigenesDelSitio::desde((string) env('AREA_CLIENTE_ORIGENES', ''))`;
   `'origenes' => $origenes['validos']` y `'origenes_descartados' => $origenes['descartados']`. Actualizar el
   comentario de cabecera (origen exacto, `http` solo local, el arranque de producción falla con descartados o
   locales). La variable sigue **separada** de `API_PUBLICA_ORIGENES`.
6. `app/Support/AreaCliente/OrigenesPermitidos.php:22-47`: `lista()` toma las cadenas de
   `config('area-cliente.origenes')` (si no es arreglo, `[]`; descarta lo que no sea `string`) y devuelve
   `OrigenesDelSitio::desde(implode(',', $cadenas))['validos']`. `admite()` no cambia (comparación exacta contra esa
   lista). Actualizar el docblock de la clase: ahora se revalida con la regla completa, no solo el `*`.
7. `app/Support/Seguridad/ArranqueDeProduccion.php`, en `problemas()` (solo producción), antes del `return`, para
   cada par (`API_PUBLICA_ORIGENES`: `api-publica.origenes_descartados` + `cors.allowed_origins`;
   `AREA_CLIENTE_ORIGENES`: `area-cliente.origenes_descartados` + `area-cliente.origenes`), con un método privado
   estático `problemasDeOrigenes(string $variable, mixed $descartados, mixed $validos): list<string>`:
   - si los descartados no están vacíos:
     `"{$variable} trae entradas que no son un origen https exacto: ".implode(', ', $descartados).'.'`
     (los descartados ya vienen enmascarados de `OrigenesDelSitio`; no se reconstruyen desde el entorno);
   - por cada origen válido con `OrigenesDelSitio::esLocal($origen)`:
     `"{$variable} no admite orígenes locales en producción: {$origen}."`.
   - Las listas vacías son válidas: el sitio Astro todavía no está publicado.
   - Docblock de la clase (`:9-35`): agregar dos puntos, uno por variable: entradas descartadas (comodín, ruta,
     `http` público, credenciales, host inválido o IP) u orígenes locales impiden arrancar; en el área de cliente
     además porque va con credenciales (un `http` público mandaría la cookie de sesión sin TLS).
8. `phpunit.xml`, junto a las otras `<env … force="true"/>`: `<env name="API_PUBLICA_ORIGENES" value="" force="true"/>`
   y `<env name="AREA_CLIENTE_ORIGENES" value="" force="true"/>`, con un comentario XML: las pruebas de arranque
   exigen `problemas(true) === []` y no pueden depender del `.env` local (Diagnóstico 7). Nada más cambia en ese archivo.
9. `.env.example:343-345` y `:349-354`, `docs/API-PUBLICA.md:145-147` y `docs/API-CLIENTE.md:93`: decir que cada
   entrada es un origen exacto (`https://dominio`, sin ruta ni barra; `http` solo para `localhost`, `127.0.0.1` y
   `[::1]`), que `*`, comodines, credenciales, IP y `http` público se descartan, que en producción una entrada
   descartada o local impide arrancar, y (solo en lo de `API_PUBLICA_ORIGENES`) que la misma lista fija los hosts de
   Turnstile del sitio.

Verificación (cada una por `verificar.sh astro-bloqueos-pr31 1 '<comando>'`):
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/OrigenesDelSitioTest.php` → 0.
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/OrigenesDelSitioTest.php --filter=extremo` → 0.
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica tests/Feature/Arranque tests/Feature/Antibots tests/Feature/Seguridad tests/Feature/Maquetas tests/Feature/N8n tests/Feature/AreaCliente` → 0.

## Tarea 2: Turnstile acepta el host del sitio Astro, solo para contacto y chat

### Test de aceptación (archivo nuevo `tests/Feature/Antibots/TurnstilePorHostTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

Sin funciones ni constantes globales: el ayudante es un cierre en `$this`.

```php
<?php

declare(strict_types=1);

use App\Http\Requests\Contacto\EnviarContactoRequest;
use App\Rules\TurnstileRule;
use App\Services\Antibots\HttpTurnstileVerifier;
use Illuminate\Support\Facades\Http;

beforeEach(function (): void {
    config()->set('antibots.turnstile.secret', 'secreto-de-prueba');
    config()->set('app.url', 'https://portal.hefesto.test');
    config()->set('antibots.turnstile.hosts_del_sitio', ['sitio.hefesto.test']);
    config()->set('antibots.turnstile.acciones_del_sitio', ['contacto', 'chat']);

    // Simula la respuesta de siteverify; una acción null no viaja en la respuesta.
    $this->siteverifyResponde = static function (string $hostname, ?string $accion): void {
        Http::fake(['challenges.cloudflare.com/*' => Http::response(array_filter([
            'success' => true,
            'hostname' => $hostname,
            'action' => $accion,
        ], fn (mixed $valor): bool => $valor !== null))]);
    };
});

it('acepta un token del sitio Astro para el contacto y el chat', function (string $accion) {
    ($this->siteverifyResponde)('sitio.hefesto.test', $accion);

    expect((new HttpTurnstileVerifier)->verificar('token', '203.0.113.9', $accion))->toBeTrue();
})->with(['contacto', 'chat']);

it('el hostname del sitio se compara sin distinguir mayúsculas', function () {
    ($this->siteverifyResponde)('SITIO.Hefesto.test', 'contacto');

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeTrue();
});

it('un token del sitio Astro no sirve para los formularios del portal', function (string $accion) {
    ($this->siteverifyResponde)('sitio.hefesto.test', $accion);

    expect((new HttpTurnstileVerifier)->verificar('token', '203.0.113.9', $accion))->toBeFalse();
})->with(['registro', 'recuperar', 'alta-confirmar', 'alta-reintentar', 'estudio-pedido', 'estudio-premium', 'maqueta-subida', 'asistente']);

it('un token del sitio Astro no vale si el formulario no declara acción', function () {
    ($this->siteverifyResponde)('sitio.hefesto.test', 'contacto');

    expect((new HttpTurnstileVerifier)->verificar('token', null, null))->toBeFalse();
});

it('un token del sitio Astro sin acción no vale cuando el servidor espera contacto', function () {
    ($this->siteverifyResponde)('sitio.hefesto.test', null);

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeFalse();
});

it('la acción del token tiene que coincidir también en el sitio', function () {
    ($this->siteverifyResponde)('sitio.hefesto.test', 'chat');

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeFalse();
});

it('el portal sigue aceptando sus propios tokens', function (?string $accion) {
    ($this->siteverifyResponde)('portal.hefesto.test', $accion);

    expect((new HttpTurnstileVerifier)->verificar('token', null, $accion))->toBeTrue();
})->with(['registro', 'contacto', 'chat', 'sin acción' => [null]]);

it('un host fuera de la lista se rechaza aunque la acción sea del sitio', function (string $hostname) {
    ($this->siteverifyResponde)($hostname, 'contacto');

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeFalse();
})->with(['atacante.test', 'sitio.hefesto.test.atacante.test', 'otro.sitio.hefesto.test', 'vacío' => ['']]);

it('sin hosts del sitio configurados, solo vale el host del portal, como antes', function () {
    config()->set('antibots.turnstile.hosts_del_sitio', []);
    ($this->siteverifyResponde)('sitio.hefesto.test', 'contacto');

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeFalse();
});

it('sin APP_URL no acepta nada, ni siquiera del sitio (falla cerrado)', function () {
    config()->set('app.url', '');
    ($this->siteverifyResponde)('sitio.hefesto.test', 'contacto');

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeFalse();
});

it('decisión documentada: el formulario Blade y la API comparten la acción contacto, así que un token del sitio con contacto vale para ambos', function () {
    // La API (EnviarContactoApiRequest) hereda estas reglas; el cliente Astro del PR #31 firma con «contacto».
    $regla = (new EnviarContactoRequest)->rules()['cf-turnstile-response'][0];

    expect($regla)->toBeInstanceOf(TurnstileRule::class)
        ->and((new ReflectionProperty(TurnstileRule::class, 'accion'))->getValue($regla))->toBe('contacto')
        ->and((string) file_get_contents(app_path('Http/Requests/Contacto/EnviarContactoApiRequest.php')))
        ->toContain('(new EnviarContactoRequest)->rules()')
        ->not->toContain('TurnstileRule');

    ($this->siteverifyResponde)('sitio.hefesto.test', 'contacto');

    expect((new HttpTurnstileVerifier)->verificar('token', null, 'contacto'))->toBeTrue();
});
```

Rojo:
`bash $S/verificar.sh astro-bloqueos-pr31 2 --rojo '~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/Antibots/TurnstilePorHostTest.php'`

### Cambio

1. `app/Services/Antibots/HttpTurnstileVerifier.php:52-64`, reemplazar la comprobación del hostname:
   - `$propio` como hoy; si es `''`, rechazar (falla cerrado, igual que hoy).
   - `$hostname = strtolower((string) $respuesta->json('hostname'))`; vacío, rechazar.
   - Se acepta si `$hostname === $propio`; **o** si `$hostname` está (comparación estricta) en
     `config('antibots.turnstile.hosts_del_sitio')` **y** `$accion !== null` **y** `$accion` está en
     `config('antibots.turnstile.acciones_del_sitio')`.
   - Lo demás, como hoy: registrar «Turnstile: token de otro hostname; se rechaza.» sin el token y sin el hostname
     recibido, y al final comprobar la acción (`$accion === null || $respuesta->json('action') === $accion`).
   - Actualizar el comentario: un token del sitio Astro vale solo para las acciones de la API pública; la acción
     `contacto` la comparten a propósito el formulario Blade y la API (el cliente del PR #31 firma con ella), así que
     ese token también lo acepta el formulario Blade; Cloudflare no acepta el mismo token dos veces.
2. Nada más cambia: `TurnstileRule`, las solicitudes (incluida `EnviarContactoApiRequest`, que sigue heredando
   `TurnstileRule('contacto')`) y los tests existentes de `tests/Feature/Antibots/TurnstileVerifierTest.php` quedan
   igual y tienen que seguir en verde.

Verificación (cada una por `verificar.sh astro-bloqueos-pr31 2 '<comando>'`):
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/Antibots/TurnstilePorHostTest.php` → 0.
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/Antibots tests/Feature/App/TurnstileEnLaAppTest.php tests/Feature/ApiPublica tests/Feature/Contacto` → 0.

## Tarea 3: los textos del formulario de contacto y los encabezados de las FAQ en la API

### Test de aceptación (archivo nuevo `tests/Feature/ApiPublica/TextosDelFormularioYFaqEnLaApiTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

Sin funciones ni constantes globales: las listas y el ayudante viven en `$this`.

```php
<?php

declare(strict_types=1);

use App\Models\SiteContent;
use Database\Seeders\SiteContentSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function (): void {
    $this->seed(SiteContentSeeder::class);

    $this->clavesDelFormularioEnLaApi = [
        'formulario_contacto.titulo', 'formulario_contacto.descripcion', 'formulario_contacto.h1',
        'formulario_contacto.nombre', 'formulario_contacto.email', 'formulario_contacto.mensaje',
        'formulario_contacto.privacidad', 'formulario_contacto.privacidad_enlace', 'formulario_contacto.privacidad_nota',
        'formulario_contacto.verificacion', 'formulario_contacto.sin_script', 'formulario_contacto.enviar',
        'formulario_contacto.resumen_errores', 'formulario_contacto.error_generico', 'formulario_contacto.error_una_linea',
        'formulario_contacto.error_privacidad', 'formulario_contacto.error_demasiados', 'formulario_contacto.error_envio',
        'formulario_contacto.no_disponible', 'formulario_contacto.cerrado', 'formulario_contacto.enviado_titulo',
        'formulario_contacto.enviado_texto', 'formulario_contacto.volver',
        'formulario_contacto_api.bajada', 'formulario_contacto_api.error_nombre', 'formulario_contacto_api.error_email',
        'formulario_contacto_api.error_mensaje', 'formulario_contacto_api.error_verificacion',
    ];

    $this->clavesDelFormularioSoloBlade = [
        'formulario_contacto.asunto', 'formulario_contacto.empresa', 'formulario_contacto.opcional',
        'formulario_contacto.bajada', 'formulario_contacto.escribir',
    ];

    $this->encabezadosDeLasFaq = ['faq.etiqueta', 'faq.titulo_1', 'faq.titulo_2', 'faq.bajada'];

    // Atributos por clave del recurso contenido-{idioma}.
    $this->contenidoDeLaApi = fn (string $idioma): array => collect(
        $this->getJson("/api/v1/publico/resources/contenido-{$idioma}")->assertOk()->json('data')
    )->mapWithKeys(fn (array $registro): array => [$registro['attributes']['clave'] => $registro['attributes']])->all();
});

it('contacto es una página de textos del sitio', function () {
    expect(SiteContent::PAGINAS)->toContain('contacto');
});

it('la API entrega los textos del formulario en la página contacto, iguales a lang', function (string $idioma) {
    $api = ($this->contenidoDeLaApi)($idioma);
    $textos = require lang_path("{$idioma}/sitio.php");

    foreach ($this->clavesDelFormularioEnLaApi as $clave) {
        expect($api)->toHaveKey($clave)
            ->and($api[$clave]['pagina'])->toBe('contacto')
            ->and($api[$clave]['texto'])->toBe(data_get($textos, $clave));
    }
})->with(['es', 'en']);

it('los campos que la API no recibe y el texto falso para la API no salen', function (string $idioma) {
    $api = ($this->contenidoDeLaApi)($idioma);

    foreach ($this->clavesDelFormularioSoloBlade as $clave) {
        expect($api)->not->toHaveKey($clave);
    }
})->with(['es', 'en']);

it('la bajada de la API dice que el mensaje se guarda cifrado y por cuántos días', function (string $idioma, string $cifrado) {
    $bajada = ($this->contenidoDeLaApi)($idioma)['formulario_contacto_api.bajada']['texto'];

    expect($bajada)->toContain($cifrado)
        ->and($bajada)->toContain((string) config('contacto.retencion_dias'));
})->with([['es', 'cifrado'], ['en', 'encrypted']]);

it('la API entrega los encabezados de las FAQ en la portada, pero no las preguntas sueltas', function (string $idioma) {
    $api = ($this->contenidoDeLaApi)($idioma);
    $textos = require lang_path("{$idioma}/sitio.php");

    foreach ($this->encabezadosDeLasFaq as $clave) {
        expect($api)->toHaveKey($clave)
            ->and($api[$clave]['pagina'])->toBe('portada')
            ->and($api[$clave]['texto'])->toBe(data_get($textos, $clave));
    }

    expect(array_filter(array_keys($api), fn (string $clave): bool => str_starts_with($clave, 'faq.preguntas')))->toBe([]);
})->with(['es', 'en']);

it('el formulario Blade no cambia: su bajada sigue siendo la suya', function () {
    expect(__('sitio.formulario_contacto.bajada', [], 'es'))->toContain('no guardamos tu mensaje');
});

it('al volver a sembrar, las filas nuevas van después de la última y las existentes no se mueven', function () {
    $borradas = [...$this->clavesDelFormularioEnLaApi, ...$this->encabezadosDeLasFaq];
    SiteContent::query()->where('locale', 'es')->whereIn('content_key', $borradas)->delete();
    $antes = SiteContent::query()->where('locale', 'es')->pluck('position', 'content_key')->all();
    $maximo = max($antes);

    $this->seed(SiteContentSeeder::class);

    $despues = SiteContent::query()->where('locale', 'es')->pluck('position', 'content_key')->all();
    $nuevas = array_diff_key($despues, $antes);

    expect(array_intersect_key($despues, $antes))->toEqual($antes)
        ->and(array_keys($nuevas))->toEqualCanonicalizing($borradas)
        ->and(array_unique(array_values($nuevas)))->toHaveCount(count($borradas))
        ->and(min($nuevas))->toBe($maximo + 1)
        ->and(max($nuevas))->toBe($maximo + count($borradas));
});
```

Rojo:
`bash $S/verificar.sh astro-bloqueos-pr31 3 --rojo '~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/TextosDelFormularioYFaqEnLaApiTest.php'`

### Cambio

1. `app/Models/SiteContent.php:35`: agregar `'contacto'` al final de `PAGINAS`.
2. `lang/es/sitio.php` y `lang/en/sitio.php`: sección nueva `formulario_contacto_api`, justo después de
   `formulario_contacto`, con los textos que el PR #31 dejó en `frontend-astro/src/i18n/formulario.ts`:
   - es:
     - `bajada` → `'Cuéntanos qué necesitas. Te respondemos por correo. Guardamos tu mensaje cifrado hasta 180 días para poder responderte.'`
     - `error_nombre` → `'Escribe tu nombre (entre 2 y 100 letras).'`
     - `error_email` → `'Escribe un correo electrónico válido.'`
     - `error_mensaje` → `'El mensaje necesita entre 10 y 3000 caracteres.'`
     - `error_verificacion` → `'No pudimos comprobar que eres una persona. Vuelve a intentarlo.'`
   - en:
     - `bajada` → `'Tell us what you need. We reply by email. We keep your message encrypted for up to 180 days so we can answer you.'`
     - `error_nombre` → `'Enter your name (between 2 and 100 characters).'`
     - `error_email` → `'Enter a valid email address.'`
     - `error_mensaje` → `'The message must be between 10 and 3000 characters.'`
     - `error_verificacion` → `'We could not verify that you are a person. Please try again.'`
   - Comentario sobre la sección: son los textos del formulario **de la API** (el sitio Astro), que guarda el
     mensaje; el formulario Blade sigue usando `formulario_contacto`. Si cambia `contacto.retencion_dias`, cambia
     también este texto (lo vigila el test).
3. `database/seeders/SiteContentSeeder.php`:
   - en `PAGINA_POR_SECCION`, agregar una entrada `'formulario_contacto.<clave>' => 'contacto'` por cada una de las
     23 claves de `formulario_contacto` del test (no las 5 solo de Blade), `'formulario_contacto_api' => 'contacto'`
     y `'faq.etiqueta' => 'portada'`, `'faq.titulo_1' => 'portada'`, `'faq.titulo_2' => 'portada'`,
     `'faq.bajada' => 'portada'`;
   - `paginaDe()` no cambia: ya busca primero `seccion.subclave` y después `seccion`, así que `faq.preguntas.*` y
     las 5 claves de Blade siguen sin página;
   - **posiciones** (`run()`, `:44-57`): por idioma, el contador parte en
     `(int) SiteContent::query()->where('locale', $idioma)->max('position')` (0 en una base vacía) y solo avanza
     cuando la fila **se crea**: `firstOrNew(['content_key' => …, 'locale' => …])`; si `! $fila->exists`,
     `$posicion++`, se llenan `page`, `position`, `is_published` y `body`, y se guarda. Una fila existente no se
     toca (igual que hoy con `firstOrCreate`). Por qué: con el contador actual, las claves nuevas (las FAQ en
     `lang/es/sitio.php:378` y el formulario en `:409`, en medio del archivo) recibirían en una base ya sembrada
     posiciones que ya usan otras filas, y como `scopePublicadosEn` ordena por `position`
     (`app/Models/SiteContent.php:86`) quedarían intercaladas al azar entre textos existentes. Con `max+1` van al
     final, sin choques, y en una base vacía el orden es idéntico al de hoy (todas se crean en el orden del
     archivo). El consumidor lee por clave, así que el final de la página no le cambia nada;
   - actualizar el docblock de la clase y el comentario de la constante: ahora el formulario de la API y los
     encabezados de las FAQ sí se copian; las preguntas de las FAQ van por `FaqSeeder`; y las filas nuevas van
     después de la última posición existente.
4. `tests/Feature/ApiPublica/ContenidoTest.php`, solo estos dos ajustes:
   - `:27-38`: el título pasa a «copia cada texto de lang/{idioma}/sitio.php salvo las preguntas de las FAQ y lo
     que solo usa el formulario Blade», y el filtro pasa a excluir las claves que empiezan con `faq.preguntas.` y
     las 5 claves solo de Blade (escritas en línea en ese test), en vez de todo `faq.` y todo
     `formulario_contacto.`;
   - `:121`: `->and($es->has('faq-titulo-1'))->toBeFalse()` pasa a `->and($es->has('faq-preguntas-0-0'))->toBeFalse()`.

Verificación (cada una por `verificar.sh astro-bloqueos-pr31 3 '<comando>'`):
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ApiPublica/TextosDelFormularioYFaqEnLaApiTest.php` → 0.
- (Retirado por el régimen del 2-dic: esta suite la corre el CI de GitHub del PR #44; queda cubierta por la verificación final `gh pr checks 44 --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal`.)

## Tarea 4: enmendar `CLAUDE.md` y `.ai/rules/sitio-publico.md` con la regla del corte

### Test de aceptación (archivo nuevo `tests/Feature/ReglaDelCorteAstroTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

it('CLAUDE.md y la regla del sitio dicen qué rige hasta el corte a Astro y qué después', function () {
    $documentos = [
        'CLAUDE.md' => (string) file_get_contents(base_path('CLAUDE.md')),
        '.ai/rules/sitio-publico.md' => (string) file_get_contents(base_path('.ai/rules/sitio-publico.md')),
    ];

    foreach ($documentos as $nombre => $texto) {
        expect(str_contains($texto, '2026-12-01-studio-a-portal-astro-design'))->toBeTrue("{$nombre} no cita la spec del corte")
            ->and(str_contains($texto, 'frontend-astro/'))->toBeTrue("{$nombre} no nombra el sitio Astro")
            ->and(str_contains($texto, '/api/v1/publico'))->toBeTrue("{$nombre} no dice de dónde lee los datos el sitio")
            ->and(str_contains($texto, 'API_PUBLICA_ORIGENES'))->toBeTrue("{$nombre} no dice dónde van los orígenes del sitio")
            ->and(str_contains($texto, '301'))->toBeTrue("{$nombre} no exige 301 para una URL que cambie")
            ->and(str_contains($texto, 'hasta el corte'))->toBeTrue("{$nombre} no dice que la regla Blade rige hasta el corte");
    }

    expect(str_contains($documentos['CLAUDE.md'], 'toda URL indexable sigue siendo Blade y'))
        ->toBeFalse('CLAUDE.md conserva la regla Blade sin la condición del corte');
});

it('la enmienda no borra las reglas que otros tests exigen', function () {
    $claude = (string) file_get_contents(base_path('CLAUDE.md'));
    $regla = (string) file_get_contents(base_path('.ai/rules/sitio-publico.md'));

    expect(str_contains($claude, 'routes/sitio-interactivo.php'))->toBeTrue()
        ->and(str_contains($regla, "  - 'routes/sitio-interactivo.php'"))->toBeTrue()
        ->and(str_contains($regla, 'PoliticaDeVistaPrevia'))->toBeTrue()
        ->and(str_contains($claude, 'No Vue, no Svelte, no jQuery'))->toBeTrue();
});
```

Rojo:
`bash $S/verificar.sh astro-bloqueos-pr31 4 --rojo '~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ReglaDelCorteAstroTest.php'`

### Cambio

1. `CLAUDE.md:470-471`: reemplazar `nunca reemplazan la página SEO (toda URL indexable sigue siendo Blade y
   completa sin JavaScript)` por `nunca reemplazan la página SEO (hasta el corte a Astro, toda URL indexable es
   Blade y completa sin JavaScript; ver la enmienda del corte, abajo)`. Cuidar el corte de línea: la frase vieja
   no puede quedar en ninguna forma.
2. `CLAUDE.md`, un punto nuevo justo después del de «Inertia + React vive en tres lugares», con este texto:

   > - **Enmienda del corte a Astro** (spec `docs/superpowers/specs/2026-12-01-studio-a-portal-astro-design.md`,
   >   aprobada por César el 1-dic-2026). Lo de arriba rige **hasta el corte**: mientras Blade sirva el sitio, toda
   >   URL indexable es Blade. Desde el corte (paso 2 de esa spec, con su propio plan y su parada con César), las
   >   URLs indexables las sirve el sitio estático `frontend-astro/` (Astro, con React solo en islas), por túnel
   >   desde Contabo, y todos sus datos salen de `/api/v1/publico`. Las URLs se conservan; la que cambie lleva su
   >   301. Nunca hay dos versiones indexables de la misma URL: en el mismo corte, la ruta Blade equivalente se
   >   retira o redirige. Laravel conserva la API pública, `/app`, `/consola`, el panel Filament, las maquetas y
   >   `/.well-known/security.txt` mientras atienda su dominio. Los orígenes del sitio van en
   >   `API_PUBLICA_ORIGENES`, que fija el CORS y los hosts de Turnstile del sitio.

3. `.ai/rules/sitio-publico.md`, justo después del párrafo «Aplica a …» (antes del primer punto), un punto nuevo:

   > - **Vigencia: hasta el corte a Astro** (spec `docs/superpowers/specs/2026-12-01-studio-a-portal-astro-design.md`,
   >   aprobada el 1-dic-2026). Estas reglas rigen mientras Blade sirva el sitio. Desde el corte, lo indexable lo
   >   sirve `frontend-astro/` con datos de `/api/v1/publico`; cada URL se conserva o lleva su 301, y la ruta Blade
   >   equivalente se retira o redirige en el mismo corte. Los orígenes del sitio van en `API_PUBLICA_ORIGENES`
   >   (CORS y hosts de Turnstile). Mientras tanto, nada de esto autoriza a tocar las vistas Blade del sitio.

4. No cambiar nada más de esos dos archivos.

Verificación (cada una por `verificar.sh astro-bloqueos-pr31 4 '<comando>'`):
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/ReglaDelCorteAstroTest.php` → 0.
- `~/bin/carga-segura portal-astro-bloqueos-pest -- ~/.local/state/portal-astro-bloqueos/pest.sh tests/Feature/Plantillas/ConfiguracionDePlantillasTest.php tests/Feature/Contacto tests/Feature/Sitio` → 0.

## Verificación final

Por `verificar.sh astro-bloqueos-pr31 final '<comando>'`:
- `~/bin/carga-segura portal-astro-bloqueos-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y
  sin baseline nuevo.
- `~/bin/carga-segura portal-astro-bloqueos-pint -- ./vendor/bin/pint --test` → 0.
- `gh pr checks 44 --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal` → 0, con todos los checks en pass o skipping y `headRefOid` igual a `git rev-parse HEAD` (la suite completa, con el servicio `registry-test`, corre en el CI de GitHub; régimen del 2-dic). Antes, empujar la rama: `git push origin HEAD`.
- `~/bin/carga-segura portal-astro-bloqueos-fuzzer -- red-team-fuzzer .` → 0.
- `~/bin/carga-segura portal-astro-bloqueos-patrones -- universal-pattern-detector --with-semgrep .` → 0.

Archivos de test nuevos: todos con `declare(strict_types=1);` y sin funciones ni constantes globales (Pest carga
todos los archivos en el mismo proceso, y `tests/` ya declara decenas de nombres globales). Si el constructor
necesitara una de todos modos, antes corre `grep -rn "function <nombre>\|const <NOMBRE>" tests` y elige un
nombre que no exista; lo preferido es un cierre en `$this` o un `dataset()`.


## Régimen del 2-dic (enmienda del arquitecto)

Orden de César (2-dic 02:30), retransmitida por el coordinador: en el Xeon no hay carga, solo construcción de código; la
verificación pesada la hace el CI del PR en GitHub. Por eso este plan se enmienda así, sin tocar tareas ni tests:
- En local quedan solo los tests puntuales de cada tarea (archivo único, por `carga-segura`), que ya están en verde.
- Las suites por carpeta se retiran de las tareas y las cubre el CI del PR #44 (draft a `develop`).
- La verificación final de Pest pasa a ser `gh pr checks 44 --watch --interval 300 --fail-fast -R buguenocesar92/hefesto-portal`. Se consulta cada 5 minutos como mínimo; nunca `gh event listen`.
- Lo que el constructor dejó en `bloqueo.md` (fallos ajenos por el servicio `registry-test` o previos en HEAD) lo resuelve el CI:
  si allí falla un test, se corrige en ronda; no se debilita ninguno.

## Fuera de alcance

- Todo `frontend-astro/` y la rama del PR #31. Cuando este plan se integre, el PR #31 cambia `i18n/formulario.ts` y
  `lib/preguntas.ts` para leer de la API; ese cambio va en el PR, no acá.
- Volver a sembrar `site_contents` en producción: `SiteContentSeeder` usa `firstOrCreate` y solo agrega las filas
  nuevas, pero alguien tiene que correrlo después del despliegue. Corregir filas viejas de producción (por ejemplo,
  textos de FAQ que el PR #31 cambió) tampoco entra.
- El dominio final y el host de la API (DATO PENDIENTE de César) y cargar `API_PUBLICA_ORIGENES` en producción.
- El corte en sí (paso 2 de la spec): sitemap, CSP en cabeceras estáticas, apagar Blade, DNS y túnel.
- `ASISTENTE_APAGADO=true` en el despliegue: es configuración del despliegue, aprobada por César, sin código.
- Exponer la lista de subencargados en la API: va con el carril `subencargados` o con el corte.
- Separar la acción de Turnstile del contacto de la API (`contacto-api`). Hoy rompería el cliente Astro del PR #31,
  que firma con `contacto` en `FormularioContacto.tsx:112` y `:382`. Se conserva compartida, documentada y probada
  (Tarea 2). **Coordinación con el PR #31:** si se quiere separar, el PR cambia primero a `contacto-api` y, en el
  mismo despliegue, `EnviarContactoApiRequest` pasa a `TurnstileRule('contacto-api')` y `acciones_del_sitio` a
  `['contacto-api', 'chat']`, con su propio plan.
- Unificar `API_PUBLICA_ORIGENES` y `AREA_CLIENTE_ORIGENES` en una sola variable: una va con credenciales y la otra
  no; se validan con la misma regla pero siguen separadas.
- Reordenar las posiciones de filas ya existentes en producción: el seeder solo da `max+1` a las filas nuevas.

## Crítica externa del plan

Zona sensible (API pública, CORS con credenciales, Turnstile): criticado por un subagente Opus de solo lectura el 1-dic (10 objeciones, 4 medias, ninguna alta), todas incorporadas. DeepSeek sin saldo; Gemini aún no integrado como crítico de planes. Sellado con ARQ_CRITICA_PLAN=0 por eso.

PLAN_LISTO
