# Plan: /consultar solo con el código de seguimiento o su enlace

Worktree NUEVO `/home/cesar/ai-worktrees/seg-consulta-codigo` (lo crea el arquitecto, no este plan), rama `feature/consulta-por-codigo` desde `origin/develop`. Sin push.
Repo municipal (seguridad-graneros). Laravel 13, Pest, React/Inertia en `resources/js/publico`.
Spec: `docs/superpowers/specs/2026-11-30-consulta-solo-codigo-o-enlace-design.md` (decisiones de César en su §0).

REGLAS PARA EL CONSTRUCTOR (obligatorias):

- No subir `CARGA_MAX_TRABAJOS` ni ninguna variable `CARGA_*`. Todo lo pesado pasa por `~/bin/carga-segura`, sin anidar.
- Comandos en primer plano, nunca en segundo plano. Un comando que falla se repite IDÉNTICO tras corregir el código; no se
  cambia el comando para que pase.
- Si falta `vendor/` o `node_modules/`: `~/bin/carga-segura seg-concod-deps -- composer install --no-interaction -d /home/cesar/ai-worktrees/seg-consulta-codigo`
  y `~/bin/carga-segura seg-concod-npm -- npm ci --prefix /home/cesar/ai-worktrees/seg-consulta-codigo`. Nunca editar `vendor/`.
- Pest SOLO con el molde de cada tarea (flock + `seg-test.sh`), SOLO los tests del área. Nunca la suite completa, nunca
  `migrate:fresh` fuera de ese stack, no tocar `phpunit.xml`.
- Toda verificación se registra con `verificar.sh seg-consulta-codigo <N|final>`; primero `--rojo` (test nuevo fallando), luego verde.
- Commit local por tarea con `git commit --only -m "<mensaje en español>" -- <rutas>`. Sin push, sin `gh`, sin
  `Co-Authored-By` ni atribución a IA.
- No tocar la skill del arquitecto, `verificar.sh`, ni nada bajo `.superpowers/` salvo lo que el flujo escribe solo.
- NO tocar: `routes/vecino/*`, `app/Http/Controllers/Vecino/*`, `resources/js/vecino/*` (PWA, fuera de alcance);
  el bloque `<p class="nota">` con el teléfono en `resources/views/consulta/formulario.blade.php:60-66` ni ninguna línea
  de Blade que imprima un teléfono (las cambia el PR #394 a `TelefonoDeEmergencia`; ver «Nota para el merge»).
- El código en claro nunca va a `Log::`, `activity()`, llaves de Redis, ni a la ruta o la query de una URL.

## Diagnóstico

1. `app/Support/Publico/CodigoDeConsulta.php:17-19` — alfabeto de 31 símbolos y `LARGO = 10`: 49,54 bits, bajo los 50
   pedidos. `generar()` (:25-35) usa `random_int` (correcto) y presenta `XXXXX-XXXXX`. `normalizar()` (:38-41) solo quita
   espacios y guion ASCII; no hay validación de forma.
2. `database/migrations/2026_11_24_180000_crear_codigos_de_consulta.php:19-24` — `hash` char(64) con índice NO único y sin
   columna de canal. Como llave global el hash no puede repetirse.
3. `app/Http/Controllers/EmergenciaCiudadanaController.php:147-162` — la emisión vive en el controlador de la
   emergencia; la denuncia (`DenunciaCiudadanaController.php:151-156`) redirige solo con `folio` y `mensaje`, y
   `app/Data/Publico/DenunciaRecibidaData.php` solo lleva esos dos.
4. `app/Support/Publico/BuscadorDeAviso.php:80-110` — `buscarConCodigo($folio, $codigo)` parte del folio.
   `ConsultaDeFolioController.php:79-96` valida `folio` + (`rut` xor `codigo`) y `:146-156` elige el buscador.
   `AgregarDatoDelVecinoRequest.php:54-60` define esa credencial doble.
5. `app/Providers/AppServiceProvider.php:658-670` — `consulta-folio` limita por `$request->ip()` (IPv6 sin agrupar) y por
   folio. `app/Support/Seguridad/RedDeOrigen.php:24` ya agrupa /64 y no se usa acá.
6. `routes/web.php:504-522` — las tres rutas usan `sin-cache`, que solo actúa con sesión autenticada
   (`bootstrap/app.php:411`); existe `sin-cache-siempre` (:416). Ninguna fija `Referrer-Policy: no-referrer`;
   `CabecerasDeEndurecimiento.php:66` lo respeta si ya viene puesto. `consultar` es ruta indexable
   (`config/sitio.php:124`), así que el POST del resultado sale sin `X-Robots-Tag`.
7. `resources/views/consulta/formulario.blade.php:19-56` — tres campos (folio, RUT, código).
   `resources/views/consulta/resultado.blade.php:26` nombra folio y RUT; `:107-135` vuelve a pedir RUT o código para
   agregar un dato. El layout (`consulta/layout.blade.php`) no carga JavaScript; el patrón de script propio con nonce es
   `<script nonce="{{ $cspNonce }}">` (`resources/views/profile.blade.php:321`).
8. Comprobantes: `resources/js/publico/components/denuncia/Confirmacion.tsx:7-17` (solo folio; `:94` imprime «con tu
   folio y tu RUT»), `Emergencia.tsx:511-516`, `resources/views/denuncia/emergencia.blade.php:45-48`,
   `resources/views/denuncia/sin-javascript.blade.php`. `bacon/bacon-qr-code ^3.1` ya está en `composer.json:16`.
   `PoliticaBase.php:58` permite `data:` en `img-src`.
9. Correo: `app/Listeners/AvisarAlVecino.php:149-155` encola `AvisoAlVecino` con `urlConsulta: route('consulta')`;
   `resources/views/emails/vecino/aviso.blade.php:16` dice «con tu folio y tu RUT». Solo llega a quien consintió
   (`RegistroDeDenunciaCiudadana.php:278-282`).
10. Borrado: `AnonimizarDenunciantes.php:139-144` y `Persona.php:261-263` borran por `incidente_id`: cubren cualquier canal.
11. `CamposPersonales.php:26` ya saca `codigo` de la sesión y de Sentry.
12. Tests que hoy consultan con folio + RUT o folio + código y hay que adaptar (llamadas a `/consultar*`):
    `tests/Feature/Publico/CodigoDeConsultaTest.php` (30), `DatoDelVecinoEnConsultaTest.php` (23),
    `ConsultaDeFolioTest.php` (10), `Auditoria/GVariantesUnicodeTest.php` (8), `SentrySinDatosDelVecinoTest.php` (6),
    `CabecerasDeSeguridadTest.php` (5), `LlegadaParaElVecinoTest.php` (4), `PersonaTitularDeDatosTest.php` (3),
    `Publico/LineaDeTiempoDelAvisoTest.php` (3), `Publico/AvisoAgrupadoParaElVecinoTest.php` (2),
    `Publico/DisenoDeLaConsultaTest.php` (2), `ErroresDeLaDenunciaTest.php` (1), `Publico/BuscadorDeAvisoTest.php`.
13. PWA «Vincular» NO es chico y queda fuera: `Vecino/AvisosController.php:112-125`, `routes/vecino/avisos.php:40-42`,
    `VincularAvisoData.php:13`, `resources/js/vecino/pages/Vincular.tsx:38-90` y su test, más `VincularAvisoTest.php`
    (281 líneas), `K10FolioDeVincularConFormatoExactoTest.php`, `K15ViaDelVinculoDelVecinoTest.php`,
    `DejarDeCompartirAvisoTest.php`, `TopeDeTelefonosPorAvisoTest.php`, `DenunciaDesdeLaPwaTest.php`. Es otra pantalla
    React con su propia parada de diseño. Por eso `BuscadorDeAviso::buscar()` y `consulta-folio` se CONSERVAN.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es mover la emisión a un servicio con un método, agregar un método de búsqueda y un limitador con
nombre. Un solo tipo de código y tres canales que solo difieren en un valor de enum y en si rotan; una jerarquía o una
estrategia por canal sería indirección sin variantes reales.

## Contrato común (nombres que los tests usan)

- `App\Support\Publico\CodigoDeConsulta`: `LARGO = 12`, `LARGO_ANTERIOR = 10`, `generar()` devuelve `XXXX-XXXX-XXXX`,
  `normalizar()` quita además U+2010–U+2015, `esValido(string): bool` (normalizado, solo el alfabeto, largo 10 o 12).
- `App\Enums\CanalDeCodigoDeConsulta`: `Comprobante = 'comprobante'`, `Correo = 'correo'`, `Canje = 'canje'`.
- `App\Services\Publico\EmisorDeCodigoDeConsulta::emitir(Incidente $incidente, CanalDeCodigoDeConsulta $canal): ?string`.
  `Comprobante`: tope `MAXIMO_POR_INCIDENTE` (null al alcanzarlo). `Correo` y `Canje`: borra el anterior de ese canal y
  emite. Fila del aviso bloqueada; si el hash choca con el índice único, genera otro (hasta 3 veces).
- `BuscadorDeAviso::buscarPorCodigo(string $codigo): ?Incidente`.
- `App\Support\Publico\EnlaceDeConsulta::para(string $codigo): string` → `rtrim(config('app.url'), '/').'/consultar#c='.<normalizado>`;
  `::qr(string $codigo): string` → `data:image/svg+xml;base64,…` del enlace.
- Limitador `consulta-codigo`. Middleware con alias `consulta-privada`.
- Rutas nuevas: `consulta.recuperar` (GET) y `consulta.recuperar.enviar` (POST) en `/consultar/recuperar`.
- Config `consulta.canje.corte` (env `CONSULTA_CANJE_CORTE`, fecha o null) y `consulta.canje.dias` (90).

## Tarea 1 — Código de 12, índice único, canal y emisor compartido

Archivos: `app/Support/Publico/CodigoDeConsulta.php`, `app/Enums/CanalDeCodigoDeConsulta.php` (nuevo),
`app/Models/CodigoDeConsulta.php` (`canal` en fillable y cast al enum),
`database/migrations/2026_11_30_120000_codigos_de_consulta_hash_unico_y_canal.php` (nuevo),
`app/Services/Publico/EmisorDeCodigoDeConsulta.php` (nuevo), `app/Http/Controllers/EmergenciaCiudadanaController.php`
(usa el emisor; se borra `emitirCodigoDeConsulta`).

Migración: agrega `canal` string(12) no nulo con valor por omisión `comprobante`; si
`select hash from codigos_de_consulta group by hash having count(*) > 1` devuelve filas, lanza `RuntimeException` con
«hay códigos de consulta repetidos; resuélvelos antes de migrar» y no borra nada; si no, reemplaza el índice de `hash`
por uno único. `down()` deshace las dos cosas.

Convivencia: los códigos de 10 ya emitidos conservan su hash y siguen valiendo; `esValido()` acepta 10 y 12.
En `tests/Feature/Publico/CodigoDeConsultaTest.php:69` la expresión del formato pasa a tres grupos de cuatro.

Test de aceptación — `tests/Feature/Publico/CodigoDeDoceTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\CanalDeCodigoDeConsulta;
use App\Models\CodigoDeConsulta as Fila;
use App\Services\Publico\EmisorDeCodigoDeConsulta;
use App\Support\Publico\CodigoDeConsulta;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('un código nuevo tiene doce símbolos del alfabeto en tres grupos de cuatro', function () {
    foreach (range(1, 50) as $_) {
        expect(CodigoDeConsulta::generar())->toMatch('/^[A-HJKMNP-Z2-9]{4}-[A-HJKMNP-Z2-9]{4}-[A-HJKMNP-Z2-9]{4}\z/');
    }
    expect(CodigoDeConsulta::LARGO)->toBe(12);
});

it('normaliza minúsculas, espacios y guiones tipográficos', function () {
    expect(CodigoDeConsulta::normalizar(" abcd\u{2013}efgh\u{2014}jkmn "))->toBe('ABCDEFGHJKMN')
        ->and(CodigoDeConsulta::hash('abcd efgh-jkmn'))->toBe(CodigoDeConsulta::hash('ABCD-EFGH-JKMN'));
});

it('acepta la forma de 12 y la de 10 ya emitida, y nada más', function (string $codigo, bool $vale) {
    expect(CodigoDeConsulta::esValido($codigo))->toBe($vale);
})->with([
    ['ABCD-EFGH-JKMN', true],
    ['abcde-fgh23', true],
    ['ABCD-EFGH-JKM', false],
    ['ABCD-EFGH-JKMNP', false],
    ['ABCD-EFGH-JKM0', false],
    ['ABCD-EFGH-JKMI', false],
    ["ＡBCD-EFGH-JKMN", false],
    ["ABCD\u{200B}-EFGH-JKMN", false],
    ['', false],
]);

it('el emisor guarda solo el hash, con su canal', function () {
    $aviso = denunciaDe('11.111.111-1');
    $codigo = app(EmisorDeCodigoDeConsulta::class)->emitir($aviso, CanalDeCodigoDeConsulta::Comprobante);

    $fila = Fila::sole();
    expect($codigo)->not->toBeNull()
        ->and($fila->hash)->toBe(CodigoDeConsulta::hash((string) $codigo))
        ->and($fila->canal)->toBe(CanalDeCodigoDeConsulta::Comprobante)
        ->and($fila->incidente_id)->toBe($aviso->id);
});

it('el canal comprobante respeta el tope por aviso y devuelve null al alcanzarlo', function () {
    $aviso = denunciaDe('11.111.111-1');
    $emisor = app(EmisorDeCodigoDeConsulta::class);

    foreach (range(1, CodigoDeConsulta::MAXIMO_POR_INCIDENTE) as $_) {
        expect($emisor->emitir($aviso, CanalDeCodigoDeConsulta::Comprobante))->not->toBeNull();
    }
    expect($emisor->emitir($aviso, CanalDeCodigoDeConsulta::Comprobante))->toBeNull();
});

it('los canales correo y canje rotan: queda un solo código vivo por canal', function (CanalDeCodigoDeConsulta $canal) {
    $aviso = denunciaDe('11.111.111-1');
    $emisor = app(EmisorDeCodigoDeConsulta::class);

    $primero = (string) $emisor->emitir($aviso, $canal);
    $segundo = (string) $emisor->emitir($aviso, $canal);

    expect(Fila::where('canal', $canal->value)->count())->toBe(1)
        ->and(Fila::where('hash', CodigoDeConsulta::hash($primero))->exists())->toBeFalse()
        ->and(Fila::where('hash', CodigoDeConsulta::hash($segundo))->exists())->toBeTrue();
})->with([[CanalDeCodigoDeConsulta::Correo], [CanalDeCodigoDeConsulta::Canje]]);

it('la base rechaza dos filas con el mismo hash', function () {
    $aviso = denunciaDe('11.111.111-1');
    $hash = CodigoDeConsulta::hash('ABCD-EFGH-JKMN');
    Fila::create(['incidente_id' => $aviso->id, 'hash' => $hash]);

    expect(fn () => Fila::create(['incidente_id' => $aviso->id, 'hash' => $hash]))->toThrow(QueryException::class);
});
```

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 1 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/CodigoDeDoceTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 1 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/CodigoDeDoceTest.php tests/Feature/Publico/CodigoDeConsultaTest.php tests/Feature/Publico/EmergenciaCiudadanaTest.php tests/Feature/AnonimizarDenunciantesTest.php'
```

Commit: `consulta: código de 12 caracteres, hash único y emisor compartido`.

## Tarea 2 — Búsqueda solo por código, limitador por /64, respuesta uniforme y cabeceras

Archivos: `app/Support/Publico/BuscadorDeAviso.php`, `app/Http/Controllers/ConsultaDeFolioController.php`,
`app/Http/Requests/AgregarDatoDelVecinoRequest.php`, `app/Providers/AppServiceProvider.php`,
`app/Http/Middleware/CabecerasDeLaConsulta.php` (nuevo), `bootstrap/app.php` (alias), `routes/web.php:504-522`.

- `buscarPorCodigo`: HMAC siempre; una fila por `hash` con su incidente; `hash_equals` contra el hash traído o contra
  `HASH_SENUELO`; devuelve el aviso solo si coincide, `origen = Ciudadano` y no está en la papelera. Se borra
  `buscarConCodigo`. `buscar($folio, $rut)` NO se toca (PWA y canje).
- `POST /consultar` valida solo `codigo` (`required|string|max:40` + regla de forma con `esValido`; mensaje
  «El código tiene 12 letras y números, como ABCD-EFGH-JKMN.»). `folio` y `rut` se ignoran aunque vengan.
- `POST /consultar/dato`: `codigo` + `dato` + antiabuso. `reglasDeCredencial()` y `mensajesDeCredencial()` pasan a
  describir solo el código. No encontrado responde la misma vista que la consulta fallida.
- Texto único de fallo en `resultado.blade.php:26`: «No encontramos un aviso con ese código. Revisa que esté bien escrito.»
- Limitador `consulta-codigo`, con `$red = RedDeOrigen::de($request->ip())`:
  `Limit::perMinute(10)->by('consulta-codigo:min:'.$red)`, `Limit::perHour(60)->by('consulta-codigo:hora:'.$red)` y, solo
  si el código es válido, `Limit::perHour(20)->by('consulta-codigo:codigo:'.substr(CodigoDeConsulta::hash($codigo), 0, 32))`.
- `consulta-folio` (:661): la llave de IP pasa a `RedDeOrigen::de($request->ip())`. Nada más cambia ahí.
- Middleware `consulta-privada`: `Referrer-Policy: no-referrer` siempre; en respuestas a POST además
  `Cache-Control: no-store, private` y `X-Robots-Tag: noindex, nofollow`.
- Rutas: GET `/consultar` → `['throttle:lectura-publica', 'sin-cache', 'consulta-privada']`; POST `/consultar` →
  `['throttle:consulta-codigo', 'consulta-privada']`; POST `/consultar/dato` →
  `['throttle:consulta-codigo', 'throttle:denuncia-ciudadana', 'consulta-privada']`.

Adaptar los tests del diagnóstico 12: donde consultaban con folio + RUT o folio + código, ahora emiten un código con el
emisor y mandan solo `codigo`; `RateLimiter::clear('consulta-folio')` pasa a `consulta-codigo`. Poner el ayudante
`codigoDeConsultaPara(Incidente $aviso): string` junto a `denunciaDe()`. Los casos que prueban el RUT en sí (formas de
escribirlo, RUT ajeno, «folio solo no basta», «RUT y código a la vez») se marcan con
`->skip('se reubican en la Tarea 5 (canje)')`, con ese texto exacto; la Tarea 5 los reubica y no puede quedar ninguno.

Test de aceptación — `tests/Feature/Publico/ConsultaSoloConCodigoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\CanalDeCodigoDeConsulta;
use App\Enums\OrigenIncidente;
use App\Models\CodigoDeConsulta as Fila;
use App\Models\Incidente;
use App\Services\Publico\EmisorDeCodigoDeConsulta;
use App\Support\Publico\BuscadorDeAviso;
use App\Support\Publico\CodigoDeConsulta;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->withoutVite();
});

function codigoNuevoPara(Incidente $aviso): string
{
    return (string) app(EmisorDeCodigoDeConsulta::class)->emitir($aviso, CanalDeCodigoDeConsulta::Comprobante);
}

function cuerpoVisible(string $html): string
{
    $html = (string) preg_replace('#<script\b[^>]*>.*?</script>#is', '', $html);
    $html = (string) preg_replace('#<style\b[^>]*>.*?</style>#is', '', $html);
    $html = (string) preg_replace('#\s(nonce|data-csrf|value)="[^"]*"#i', '', $html);
    $html = (string) preg_replace('#<!--.*?-->#s', '', $html);

    return trim((string) preg_replace('/\s+/', ' ', $html));
}

it('con el código solo, sin folio ni RUT, el vecino ve en qué va su aviso', function () {
    $aviso = denunciaDe('11.111.111-1');

    $this->post('/consultar', ['codigo' => codigoNuevoPara($aviso)])->assertOk()->assertSee($aviso->folio);
});

it('un código de 10 ya emitido sigue abriendo su aviso', function () {
    $aviso = denunciaDe('11.111.111-1');
    Fila::create(['incidente_id' => $aviso->id, 'hash' => CodigoDeConsulta::hash('ABCDE-FGH23')]);

    $this->post('/consultar', ['codigo' => 'abcde fgh23'])->assertOk()->assertSee($aviso->folio);
});

it('folio y RUT ya no abren nada: sin código se rechaza por forma', function () {
    $aviso = denunciaDe('11.111.111-1');

    $this->post('/consultar', ['folio' => $aviso->folio, 'rut' => '11.111.111-1'])
        ->assertSessionHasErrors('codigo');
});

it('un código válido manda aunque vengan un folio y un RUT ajenos', function () {
    $aviso = denunciaDe('11.111.111-1');
    $otro = denunciaDe('22.222.222-2');

    $this->post('/consultar', ['codigo' => codigoNuevoPara($aviso), 'folio' => $otro->folio, 'rut' => '22.222.222-2'])
        ->assertOk()->assertSee($aviso->folio)->assertDontSee($otro->folio);
});

it('inexistente, en la papelera y no ciudadano responden exactamente lo mismo', function () {
    $borrado = denunciaDe('11.111.111-1');
    $codigoBorrado = codigoNuevoPara($borrado);
    $borrado->delete();

    $interno = denunciaDe('22.222.222-2');
    $codigoInterno = codigoNuevoPara($interno);
    $interno->forceFill(['origen' => OrigenIncidente::Radio])->save();

    $respuestas = array_map(
        fn (string $codigo) => $this->post('/consultar', ['codigo' => $codigo]),
        ['AAAA-AAAA-AAAA', $codigoBorrado, $codigoInterno],
    );

    foreach ($respuestas as $respuesta) {
        $respuesta->assertOk()->assertSee('No encontramos un aviso con ese código');
        expect(cuerpoVisible($respuesta->getContent()))->toBe(cuerpoVisible($respuestas[0]->getContent()));
    }
});

it('el buscador devuelve null sin fila y el aviso con ella', function () {
    $aviso = denunciaDe('11.111.111-1');
    $codigo = codigoNuevoPara($aviso);

    expect(BuscadorDeAviso::buscarPorCodigo('AAAA-AAAA-AAAA'))->toBeNull()
        ->and(BuscadorDeAviso::buscarPorCodigo(strtolower($codigo))?->id)->toBe($aviso->id)
        ->and(method_exists(BuscadorDeAviso::class, 'buscarConCodigo'))->toBeFalse();
});

it('el tope por red agrupa una IPv6 por su /64', function () {
    foreach (range(1, 10) as $n) {
        $this->withServerVariables(['REMOTE_ADDR' => "2001:db8:1:2::{$n}"])
            ->post('/consultar', ['codigo' => 'AAAA-AAAA-AAAA'])->assertOk();
    }

    $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:1:2:ffff::99'])
        ->post('/consultar', ['codigo' => 'AAAA-AAAA-AAAA'])->assertStatus(429);
    $this->withServerVariables(['REMOTE_ADDR' => '2001:db8:1:3::1'])
        ->post('/consultar', ['codigo' => 'AAAA-AAAA-AAAA'])->assertOk();
});

it('el tope por código corta a los veinte aunque cambien de IP', function () {
    $codigo = codigoNuevoPara(denunciaDe('11.111.111-1'));

    foreach (range(1, 20) as $n) {
        $this->withServerVariables(['REMOTE_ADDR' => "10.0.0.{$n}"])->post('/consultar', ['codigo' => $codigo])->assertOk();
    }

    $this->withServerVariables(['REMOTE_ADDR' => '10.0.1.1'])->post('/consultar', ['codigo' => $codigo])->assertStatus(429);
});

it('el limitador no deja el código en claro en sus llaves', function () {
    $fuente = file_get_contents(app_path('Providers/AppServiceProvider.php'));
    preg_match("/RateLimiter::for\('consulta-codigo'.*?\n        \}\);/s", (string) $fuente, $bloque);

    expect($bloque[0] ?? '')->toContain('RedDeOrigen::de(')->toContain('CodigoDeConsulta::hash(')
        ->not->toContain("->by(\$codigo")->not->toContain("'.\$codigo)");
});

it('la consulta sale sin Referer, sin caché y sin indexar', function () {
    $this->get('/consultar')->assertOk()->assertHeader('Referrer-Policy', 'no-referrer');

    $respuesta = $this->post('/consultar', ['codigo' => codigoNuevoPara(denunciaDe('11.111.111-1'))])->assertOk();

    $respuesta->assertHeader('Referrer-Policy', 'no-referrer')->assertHeader('X-Robots-Tag', 'noindex, nofollow');
    expect((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store');
});
```


Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 2 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/ConsultaSoloConCodigoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 2 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/ConsultaSoloConCodigoTest.php tests/Feature/Publico/CodigoDeConsultaTest.php tests/Feature/Publico/BuscadorDeAvisoTest.php tests/Feature/Publico/LineaDeTiempoDelAvisoTest.php tests/Feature/Publico/AvisoAgrupadoParaElVecinoTest.php tests/Feature/ConsultaDeFolioTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/LlegadaParaElVecinoTest.php tests/Feature/CabecerasDeSeguridadTest.php tests/Feature/SentrySinDatosDelVecinoTest.php tests/Feature/PersonaTitularDeDatosTest.php tests/Feature/ErroresDeLaDenunciaTest.php tests/Feature/LimitadoresDelCanalCiudadanoTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/Auditoria/GVariantesUnicodeTest.php tests/Feature/Vecino/VincularAvisoTest.php'
```

Commit: `consulta: el aviso se busca solo por su código, con tope por red /64 y por código`.

## Tarea 3 — Pantalla de un campo, enlace por fragmento y respaldo sin JavaScript

Archivos: `resources/views/consulta/formulario.blade.php` (líneas 9-58; NO el bloque `:60-66`),
`resources/views/consulta/resultado.blade.php`, `resources/views/consulta/layout.blade.php` solo si hace falta un
`@yield` para el script, y `tests/Feature/Publico/DisenoDeLaConsultaTest.php` (adaptar).

- Formulario: un solo campo `codigo` con `label` «Código de seguimiento», ayuda «Son 12 letras y números que aparecen en
  tu comprobante. Si tu código tiene 10, también sirve.», `autocomplete="off"`, `autocapitalize="characters"`,
  `spellcheck="false"`, `maxlength="40"`, `required`, error enlazado con `aria-describedby` y `aria-invalid`. Sin campos
  `folio` ni `rut`. Párrafo `<p id="consultando" role="status" aria-live="polite" hidden>Consultando tu aviso…</p>`.
- Script propio con `nonce="{{ $cspNonce }}"` al final del formulario. Si `location.hash` empieza con `#c=`: toma el
  valor, lo quita de la barra con `history.replaceState(null, '', location.pathname)`, y solo si calza con
  `/^[A-Za-z2-9-]{10,16}$/` lo pone en el campo, muestra `#consultando` y envía el formulario con `requestSubmit()`.
  Nunca manda el código a otra URL ni lo guarda en `localStorage`/`sessionStorage`.
- Sin JavaScript no hay nada que hacer: el formulario de un campo ya está en la página.
- Resultado: el formulario de «agregar un dato» lleva `<input type="hidden" name="codigo">` con el código normalizado
  que se acaba de presentar (el controlador se lo pasa a la vista); desaparecen los campos RUT y código visibles
  (`:115-135`). El foco inicial del resultado va al `h1` (`tabindex="-1"` + `autofocus`).
- Solo CSS ya existente en el layout; áreas táctiles de 44 px; nada de animaciones.

Test de aceptación — `tests/Feature/Publico/PantallaDeUnCampoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\CanalDeCodigoDeConsulta;
use App\Http\Requests\AgregarDatoDelVecinoRequest;
use App\Models\IncidenteNota;
use App\Services\Publico\EmisorDeCodigoDeConsulta;
use App\Support\Publico\CodigoDeConsulta;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->withoutVite();
});

it('el formulario pide un solo dato: el código', function () {
    $html = $this->get('/consultar')->assertOk()->getContent();

    expect($html)->toContain('name="codigo"')->toContain('for="codigo"')->toContain('Código de seguimiento')
        ->not->toContain('name="folio"')->not->toContain('name="rut"');
    expect(preg_match_all('/<input\b(?![^>]*type="hidden")[^>]*>/i', (string) preg_replace('#<script.*?</script>#is', '', $html)))->toBe(1);
});

it('el enlace con fragmento se resuelve en el navegador y se borra de la barra', function () {
    $html = $this->get('/consultar')->assertOk()->getContent();
    preg_match('#<script nonce="[^"]+">(.*?)</script>#s', $html, $script);

    expect($script[1] ?? '')->toContain('location.hash')->toContain('#c=')->toContain('history.replaceState')
        ->toContain('requestSubmit')
        ->not->toContain('localStorage')->not->toContain('sessionStorage')->not->toContain('fetch(');
    expect($html)->toContain('id="consultando"')->toContain('aria-live="polite"');
});

it('sin JavaScript el formulario está completo en el HTML', function () {
    $html = (string) preg_replace('#<script.*?</script>#is', '', $this->get('/consultar')->getContent());

    expect($html)->toContain('method="POST"')->toContain('name="codigo"')->toContain('type="submit"');
});

it('el código no se repinta tras un error de forma', function () {
    $this->from('/consultar')->post('/consultar', ['codigo' => 'ZZZZ-0000'])->assertSessionHasErrors('codigo');

    expect(session()->getOldInput('codigo'))->toBeNull();
    $this->get('/consultar')->assertSee('El código tiene 12 letras y números', false);
});

it('agregar un dato no vuelve a pedir el código ni el RUT', function () {
    $aviso = denunciaDe('11.111.111-1');
    $codigo = (string) app(EmisorDeCodigoDeConsulta::class)->emitir($aviso, CanalDeCodigoDeConsulta::Comprobante);

    $html = $this->post('/consultar', ['codigo' => $codigo])->assertOk()->getContent();

    expect($html)->toContain('type="hidden" name="codigo" value="'.CodigoDeConsulta::normalizar($codigo).'"')
        ->not->toContain('name="rut"')->not->toContain('id="codigo-dato"');

    $this->post('/consultar/dato', [
        'codigo' => $codigo,
        'dato' => 'La patente del auto era ABCD-12.',
        AgregarDatoDelVecinoRequest::CAMPO_SENUELO => '',
        'formulario_emitido_en' => AgregarDatoDelVecinoRequest::testigoDeTiempo(now()->subSeconds(5)),
    ])->assertOk()->assertSee('Tu dato quedó agregado');

    expect(IncidenteNota::where('incidente_id', $aviso->id)->count())->toBe(1);
});

it('agregar un dato con un código malo responde como una consulta fallida y no escribe', function () {
    $this->post('/consultar/dato', [
        'codigo' => 'AAAA-AAAA-AAAA',
        'dato' => 'La patente del auto era ABCD-12.',
        AgregarDatoDelVecinoRequest::CAMPO_SENUELO => '',
        'formulario_emitido_en' => AgregarDatoDelVecinoRequest::testigoDeTiempo(now()->subSeconds(5)),
    ])->assertOk()->assertSee('No encontramos un aviso con ese código');

    expect(IncidenteNota::count())->toBe(0);
});
```

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 3 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/PantallaDeUnCampoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 3 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/PantallaDeUnCampoTest.php tests/Feature/Publico/DisenoDeLaConsultaTest.php tests/Feature/Publico/ConsultaSoloConCodigoTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/Publico/CodigoDeConsultaTest.php tests/Feature/CabecerasDeSeguridadTest.php'
```

Commit: `consulta: pantalla de un solo campo y enlace directo por fragmento`.

## Tarea 4 — Enlace y QR en los comprobantes y en el correo consentido

Archivos: `app/Support/Publico/EnlaceDeConsulta.php` (nuevo), `app/Http/Controllers/DenunciaCiudadanaController.php:151-156`,
`app/Data/Publico/DenunciaRecibidaData.php`, `app/Http/Controllers/EmergenciaCiudadanaController.php:80-100`,
`resources/js/publico/components/denuncia/Confirmacion.tsx` y su test, `resources/js/publico/pages/Denuncia.tsx:34-38`,
`resources/js/publico/components/denuncia/Emergencia.tsx:385-410,511-516` y `Emergencia.codigo.test.tsx`,
`resources/views/denuncia/emergencia.blade.php:45-48`, `resources/views/denuncia/sin-javascript.blade.php`,
`app/Mail/AvisoAlVecino.php`, `app/Listeners/AvisarAlVecino.php:149-155`, `resources/views/emails/vecino/aviso.blade.php:16-18`.

- Denuncia: tras crear el aviso, emite un código `Comprobante` y lo agrega al flash (`codigo`). `DenunciaRecibidaData`
  suma `?string $codigo`, `?string $enlace`, `?string $qr` (los dos últimos calculados con `EnlaceDeConsulta` desde el
  código en flash). Los tipos TS se regeneran, no se escriben a mano:
  `docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-consulta-codigo:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app artisan typescript:transform`.
- Emergencia: el JSON suma `enlace` y `qr` (null si `codigo` es null). La vista sin JS los calcula desde `session('codigo')`.
- Comprobantes (React y Blade): código en texto, botón «Copiar enlace», `<img src={qr} alt="Código QR para abrir el
  estado de tu aviso" width="160" height="160">`, y el texto «Guarda este código: es la única llave para ver en qué va tu
  aviso. Quien lo tenga puede verlo.». En `Confirmacion.tsx:94` el texto impreso pasa a «Consulta en qué va con tu
  código {codigo} en: {urlConsulta}». Sin código (null) no se muestra QR ni enlace, solo el folio como hoy.
- El QR se genera en el servidor con `bacon/bacon-qr-code` (SVG) y viaja como `data:` en la misma respuesta. Nunca una
  URL de imagen con el código.
- Correo: `AvisoAlVecino` recibe además `?int $incidenteId = null`. El enlace con código se emite AL CONSTRUIR el correo
  (en `content()`), no al encolarlo: así el código no queda en claro en el payload de la cola ni en Horizon. Con
  `incidenteId`, emite `Correo` (rota el anterior) y el botón apunta a `EnlaceDeConsulta::para($codigo)`; sin él o si el
  aviso ya no existe, apunta a `urlConsulta`. El listener pasa `incidenteId: $incidente->id`. Texto de la línea 16:
  «Puedes ver en qué va tu aviso cuando quieras con este enlace:».

Tests de aceptación — `tests/Feature/Publico/ComprobanteConCodigoTest.php`. `denunciaValidaParaComprobante()` es una copia
de `denunciaConCorreo()` (`tests/Feature/AvisoAlVecinoPorCorreoTest.php:56`) con otro nombre; copiar también su `beforeEach`.

```php
<?php

declare(strict_types=1);

use App\Data\Publico\DenunciaRecibidaData;
use App\Enums\CanalDeCodigoDeConsulta;
use App\Mail\AvisoAlVecino;
use App\Models\CodigoDeConsulta as Fila;
use App\Models\Incidente;
use App\Support\Publico\BuscadorDeAviso;
use App\Support\Publico\CodigoDeConsulta;
use App\Support\Publico\EnlaceDeConsulta;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('el enlace usa el dominio configurado y lleva el código en el fragmento', function () {
    config()->set('app.url', 'https://seguridad.example.cl/');

    expect(EnlaceDeConsulta::para('abcd-efgh-jkmn'))->toBe('https://seguridad.example.cl/consultar#c=ABCDEFGHJKMN')
        ->and(parse_url(EnlaceDeConsulta::para('ABCD-EFGH-JKMN'), PHP_URL_QUERY))->toBeNull()
        ->and(parse_url(EnlaceDeConsulta::para('ABCD-EFGH-JKMN'), PHP_URL_PATH))->toBe('/consultar');
});

it('el QR es un SVG en línea, no una URL con el código', function () {
    $qr = EnlaceDeConsulta::qr('ABCD-EFGH-JKMN');

    expect($qr)->toStartWith('data:image/svg+xml;base64,')
        ->and(base64_decode(substr($qr, 26), true))->toContain('<svg');
});

it('la denuncia nueva entrega código, enlace y QR en su comprobante', function () {
    config()->set('app.url', 'https://seguridad.example.cl');

    $this->withHeader('Host', 'malo.example.com')
        ->post('/denuncia', denunciaValidaParaComprobante())
        ->assertSessionHas('folio')->assertSessionHas('codigo');

    $codigo = (string) session('codigo');
    $recibida = DenunciaRecibidaData::desdeLaSesion(request()->setLaravelSession(session()->driver()));

    expect($codigo)->toMatch('/^[A-HJKMNP-Z2-9]{4}-[A-HJKMNP-Z2-9]{4}-[A-HJKMNP-Z2-9]{4}\z/')
        ->and(BuscadorDeAviso::buscarPorCodigo($codigo)?->folio)->toBe(session('folio'))
        ->and($recibida?->codigo)->toBe($codigo)
        ->and($recibida?->enlace)->toBe('https://seguridad.example.cl/consultar#c='.CodigoDeConsulta::normalizar($codigo))
        ->and($recibida?->qr)->toStartWith('data:image/svg+xml;base64,');
});

it('la emergencia entrega enlace y QR junto al código', function () {
    // Usar el ayudante `emergenciaConGps()` y el beforeEach de CodigoDeConsultaTest.php:25-43 (copiarlos acá con otro nombre).
    $respuesta = $this->postJson('/denuncia/emergencia', emergenciaParaComprobante())->assertOk();

    expect($respuesta->json('enlace'))->toBe(EnlaceDeConsulta::para((string) $respuesta->json('codigo')))
        ->and($respuesta->json('qr'))->toStartWith('data:image/svg+xml;base64,');
});

it('el correo de estado lleva el enlace con un código del canal correo, emitido al construirlo', function () {
    $aviso = denunciaDe('11.111.111-1');

    $correo = new AvisoAlVecino(folio: $aviso->folio, estado: 'Recibido', motivo: null, urlConsulta: route('consulta'), incidenteId: $aviso->id);
    expect(Fila::count())->toBe(0);

    $html = $correo->render();
    preg_match('/#c=([A-HJKMNP-Z2-9]{12})/', $html, $m);

    expect(Fila::where('canal', CanalDeCodigoDeConsulta::Correo->value)->count())->toBe(1)
        ->and(BuscadorDeAviso::buscarPorCodigo($m[1] ?? '')?->id)->toBe($aviso->id)
        ->and(json_encode($correo))->not->toContain($m[1] ?? 'x');

    (new AvisoAlVecino(folio: $aviso->folio, estado: 'Asignado', motivo: null, urlConsulta: route('consulta'), incidenteId: $aviso->id))->render();
    expect(Fila::where('canal', CanalDeCodigoDeConsulta::Correo->value)->count())->toBe(1)
        ->and(BuscadorDeAviso::buscarPorCodigo($m[1] ?? ''))->toBeNull();
});

it('sin aviso, el correo enlaza a la consulta sin credencial', function () {
    $html = (new AvisoAlVecino(folio: '2026-000001', estado: 'Recibido', motivo: null, urlConsulta: route('consulta')))->render();

    expect($html)->toContain(route('consulta'))->not->toContain('#c=');
    expect(Incidente::count())->toBe(0);
});
```

Ajustar los argumentos de `AvisoAlVecino` a su constructor real (`app/Mail/AvisoAlVecino.php:52-58`) sin cambiar lo afirmado.

Vitest — agregar a `Confirmacion.test.tsx`:

```tsx
it('muestra el código, el QR con texto alternativo y copia el enlace', async () => {
    const escribir = vi.fn().mockResolvedValue(undefined);
    Object.assign(navigator, { clipboard: { writeText: escribir } });
    render(<Confirmacion folio="2026-000123" mensaje="Recibido" urlConsulta="https://x.test/consultar" urlSitio="/"
        codigo="ABCD-EFGH-JKMN" enlace="https://x.test/consultar#c=ABCDEFGHJKMN" qr="data:image/svg+xml;base64,AAAA" />);

    expect(screen.getByText('ABCD-EFGH-JKMN')).toBeInTheDocument();
    expect(screen.getByRole('img', { name: /código qr/i })).toHaveAttribute('src', 'data:image/svg+xml;base64,AAAA');
    await userEvent.click(screen.getByRole('button', { name: /copiar enlace/i }));
    expect(escribir).toHaveBeenCalledWith('https://x.test/consultar#c=ABCDEFGHJKMN');
});

it('sin código no muestra QR ni enlace, solo el folio', () => {
    render(<Confirmacion folio="2026-000123" mensaje="Recibido" urlConsulta="https://x.test/consultar" urlSitio="/" codigo={null} enlace={null} qr={null} />);

    expect(screen.queryByRole('img', { name: /código qr/i })).toBeNull();
    expect(screen.queryByRole('button', { name: /copiar enlace/i })).toBeNull();
    expect(screen.getByText('2026-000123')).toBeInTheDocument();
});
```

Y en `Emergencia.codigo.test.tsx` un caso equivalente: con `codigo`, `enlace` y `qr` en la respuesta se ven el QR y
«Copiar enlace»; con `codigo: null` no.

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 4 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/ComprobanteConCodigoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 4 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/ComprobanteConCodigoTest.php tests/Feature/Publico/CodigoDeConsultaTest.php tests/Feature/Publico/EmergenciaCiudadanaTest.php tests/Feature/Publico/DenunciaEnReactTest.php tests/Feature/Publico/PropsDeLaDenunciaSonDataTest.php tests/Feature/Publico/PropsPublicasSinIdentidadTest.php tests/Feature/AvisoAlVecinoPorCorreoTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/SentrySinDatosDelVecinoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 4 '~/bin/carga-segura seg-concod-vitest -- npm --prefix /home/cesar/ai-worktrees/seg-consulta-codigo run test:js -- resources/js/publico/components/denuncia/Confirmacion.test.tsx resources/js/publico/components/denuncia/Emergencia.codigo.test.tsx resources/js/publico/pages/Denuncia.test.tsx'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 4 '~/bin/carga-segura seg-concod-tsc -- npm --prefix /home/cesar/ai-worktrees/seg-consulta-codigo exec -- tsc --noEmit -p /home/cesar/ai-worktrees/seg-consulta-codigo'
```

Commit: `consulta: enlace y QR en los comprobantes y en el correo de estado`.

## Tarea 5 — Canje con folio y RUT por 90 días para las denuncias anteriores

Archivos: `config/consulta.php` (nuevo), `app/Support/Publico/CanjeDeCodigo.php` (nuevo: `activo(): bool`,
`admite(Incidente): bool`, `venceEl(): ?CarbonImmutable`), `app/Http/Controllers/CanjeDeCodigoController.php` (nuevo),
`routes/web.php` (dos rutas tras la :522), `resources/views/consulta/recuperar.blade.php` y
`resources/views/consulta/codigo-recuperado.blade.php` (nuevas, sobre `consulta.layout`),
`resources/views/consulta/formulario.blade.php` (un enlace bajo el botón, antes del bloque `:60-66`).

- `consulta.canje.corte`: fecha desde la que todo comprobante trae código; null mientras no se fije (sin fecha fija por
  decisión de César). `consulta.canje.dias`: 90.
- `activo()`: corte null → true; si no, `now() < corte + dias`. `admite($aviso)`: corte null → true; si no,
  `created_at < corte`.
- GET `/consultar/recuperar`: formulario folio + RUT (los campos de hoy), con el aviso «Solo para denuncias anteriores
  al {corte}. Disponible hasta el {vencimiento}.» cuando hay corte. Inactivo: 404.
- POST: valida `folio` con `AgregarDatoDelVecinoRequest::FORMATO_DE_FOLIO` y `rut`; `BuscadorDeAviso::buscar()`; si no
  hay aviso O no lo admite, la MISMA respuesta neutra («No encontramos un aviso con ese folio y ese RUT, o ya no se puede
  recuperar por esta vía. Llama a Seguridad Municipal.», sin número escrito a mano: usar `TelefonoDeEmergencia` si la
  vista lo necesita). Si lo hay: emite `Canje` (rota) y muestra `codigo-recuperado` con código, enlace, QR y un
  formulario POST a `/consultar` con el código oculto y botón «Ver en qué va mi aviso». Inactivo: 404.
- Middleware: GET `['throttle:lectura-publica', 'consulta-privada']`; POST `['throttle:consulta-folio', 'consulta-privada']`.
- `rut` ya está en `dontFlash`. La emergencia no se canjea (no tiene RUT): `buscar()` ya devuelve null.
- El enlace «¿Tu denuncia es anterior y no tienes código? Recupéralo con tu folio y tu RUT» sale en `/consultar` solo
  con el canje activo.
- Reubicar acá, apuntando a `/consultar/recuperar`, todos los tests marcados `skip('se reubican en la Tarea 5 (canje)')`.

Test de aceptación — `tests/Feature/Publico/CanjeDeCodigoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\CanalDeCodigoDeConsulta;
use App\Models\CodigoDeConsulta as Fila;
use App\Support\Publico\BuscadorDeAviso;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->withoutVite();
    config()->set('consulta.canje.corte', null);
    config()->set('consulta.canje.dias', 90);
});

function codigoMostrado(string $html): string
{
    preg_match('/[A-HJKMNP-Z2-9]{4}-[A-HJKMNP-Z2-9]{4}-[A-HJKMNP-Z2-9]{4}/', $html, $m);

    return $m[0] ?? '';
}

it('con folio y RUT correctos entrega un código del canal canje que abre el aviso', function () {
    $aviso = denunciaDe('11.111.111-1');

    $html = $this->post('/consultar/recuperar', ['folio' => $aviso->folio, 'rut' => '11.111.111-1'])->assertOk()->getContent();
    $codigo = codigoMostrado($html);

    expect($codigo)->not->toBe('')
        ->and(Fila::sole()->canal)->toBe(CanalDeCodigoDeConsulta::Canje)
        ->and(BuscadorDeAviso::buscarPorCodigo($codigo)?->id)->toBe($aviso->id);
    $this->post('/consultar', ['codigo' => $codigo])->assertOk()->assertSee($aviso->folio);
});

it('canjear otra vez deja sin efecto el código anterior del canje', function () {
    $aviso = denunciaDe('11.111.111-1');
    $datos = ['folio' => $aviso->folio, 'rut' => '11.111.111-1'];

    $primero = codigoMostrado($this->post('/consultar/recuperar', $datos)->getContent());
    $segundo = codigoMostrado($this->post('/consultar/recuperar', $datos)->getContent());

    expect(Fila::count())->toBe(1)
        ->and(BuscadorDeAviso::buscarPorCodigo($primero))->toBeNull()
        ->and(BuscadorDeAviso::buscarPorCodigo($segundo)?->id)->toBe($aviso->id);
});

it('folio inexistente, RUT ajeno y aviso posterior al corte responden lo mismo y no emiten', function () {
    $antiguo = denunciaDe('11.111.111-1');
    $nuevo = denunciaDe('22.222.222-2');
    $antiguo->forceFill(['created_at' => now()->subDays(10)])->save();
    config()->set('consulta.canje.corte', now()->subDays(5)->toDateString());

    $respuestas = [
        $this->post('/consultar/recuperar', ['folio' => '2026-999999', 'rut' => '11.111.111-1']),
        $this->post('/consultar/recuperar', ['folio' => $antiguo->folio, 'rut' => '33.333.333-3']),
        $this->post('/consultar/recuperar', ['folio' => $nuevo->folio, 'rut' => '22.222.222-2']),
    ];

    foreach ($respuestas as $respuesta) {
        $respuesta->assertOk()->assertSee('No encontramos un aviso con ese folio y ese RUT');
        expect(codigoMostrado($respuesta->getContent()))->toBe('');
    }
    expect(Fila::count())->toBe(0);

    $this->post('/consultar/recuperar', ['folio' => $antiguo->folio, 'rut' => '11.111.111-1'])->assertOk();
    expect(Fila::count())->toBe(1);
});

it('pasados los 90 días del corte el canje deja de existir', function () {
    $aviso = denunciaDe('11.111.111-1');
    $aviso->forceFill(['created_at' => now()->subDays(200)])->save();
    config()->set('consulta.canje.corte', now()->subDays(91)->toDateString());

    $this->get('/consultar/recuperar')->assertNotFound();
    $this->post('/consultar/recuperar', ['folio' => $aviso->folio, 'rut' => '11.111.111-1'])->assertNotFound();
    $this->get('/consultar')->assertOk()->assertDontSee('/consultar/recuperar', false);
    expect(Fila::count())->toBe(0);
});

it('con el canje activo, la consulta lo ofrece y el formulario pide folio y RUT', function () {
    $this->get('/consultar')->assertOk()->assertSee('/consultar/recuperar', false);

    $html = $this->get('/consultar/recuperar')->assertOk()->assertHeader('Referrer-Policy', 'no-referrer')->getContent();
    expect($html)->toContain('name="folio"')->toContain('name="rut"');
});

it('el canje conserva el tope de intentos de folio y RUT y no se cachea', function () {
    $aviso = denunciaDe('11.111.111-1');

    foreach (range(1, 10) as $_) {
        $this->post('/consultar/recuperar', ['folio' => $aviso->folio, 'rut' => '22.222.222-2']);
    }
    $this->post('/consultar/recuperar', ['folio' => $aviso->folio, 'rut' => '11.111.111-1'])->assertStatus(429);
});

it('el folio mal formado se rechaza por forma, sin buscar', function () {
    $this->post('/consultar/recuperar', ['folio' => "２026-000123", 'rut' => '11.111.111-1'])->assertSessionHasErrors('folio');
});

it('no queda ningún test pendiente de reubicar', function () {
    $pendientes = shell_exec('grep -rl "se reubican en la Tarea 5 (canje)" '.escapeshellarg(base_path('tests')).' | grep -v CanjeDeCodigoTest');

    expect(trim((string) $pendientes))->toBe('');
});
```

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 5 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/CanjeDeCodigoTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 5 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/CanjeDeCodigoTest.php tests/Feature/Publico/PantallaDeUnCampoTest.php tests/Feature/Publico/ConsultaSoloConCodigoTest.php tests/Feature/Publico/CodigoDeConsultaTest.php tests/Feature/ConsultaDeFolioTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/Auditoria/GVariantesUnicodeTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/Vecino/VincularAvisoTest.php'
```

Commit: `consulta: canje de código con folio y RUT por 90 días para denuncias anteriores`.

## Tarea 6 — Textos, documentación y CHANGELOG

Archivos: `CHANGELOG.md` (bajo `## [Sin publicar]`, secciones «Cambiado» y «Agregado»), el runbook de despliegue del
repo (buscarlo con `grep -rln "APLICAR_MIGRACIONES\|runbook" docs`), y los textos que aún digan «folio y tu RUT» fuera
de la PWA: `resources/views/sitio/portada.blade.php`, `resources/views/vecino/baja-correo.blade.php`,
`resources/views/components/denuncia/marco.blade.php`, `resources/js/publico/components/denuncia/Marco.tsx`, preguntas
frecuentes. En cada uno, solo la frase; ninguna línea con teléfono.

- CHANGELOG: qué cambia para el vecino; la migración (aborta si hay hashes repetidos); `CONSULTA_CANJE_CORTE` (sin
  valor = canje abierto sin vencimiento: fijarla el día de la publicación); que rotar `APP_KEY` invalida todos los
  códigos; que la PWA «Vincular» sigue con folio + RUT.
- Docblocks de `ConsultaDeFolioController`, `BuscadorDeAviso` y `CodigoDeConsulta` al día con la regla nueva.

Test de aceptación — `tests/Feature/Publico/TextosDeLaConsultaTest.php`:

```php
<?php

declare(strict_types=1);

it('ninguna pantalla pública fuera de la PWA promete consultar con folio y RUT', function () {
    $archivos = [
        'resources/views/sitio/portada.blade.php',
        'resources/views/vecino/baja-correo.blade.php',
        'resources/views/components/denuncia/marco.blade.php',
        'resources/views/denuncia/sin-javascript.blade.php',
        'resources/views/denuncia/emergencia.blade.php',
        'resources/views/emails/vecino/aviso.blade.php',
        'resources/views/consulta/formulario.blade.php',
        'resources/views/consulta/resultado.blade.php',
        'resources/js/publico/components/denuncia/Marco.tsx',
        'resources/js/publico/components/denuncia/Confirmacion.tsx',
        'resources/js/publico/components/denuncia/Emergencia.tsx',
    ];

    foreach ($archivos as $archivo) {
        expect(file_get_contents(base_path($archivo)))->not->toMatch('/folio y (tu |su )?RUT|folio y este código/iu', $archivo);
    }
});

it('el registro de cambios explica el canje y su variable', function () {
    $cambios = (string) file_get_contents(base_path('CHANGELOG.md'));
    $sinPublicar = substr($cambios, (int) strpos($cambios, '## [Sin publicar]'), 6000);

    expect($sinPublicar)->toContain('CONSULTA_CANJE_CORTE')->toContain('código de seguimiento')->toContain('/consultar/recuperar');
});
```

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 6 --rojo '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/TextosDeLaConsultaTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 6 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico/TextosDeLaConsultaTest.php tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/Publico/DisenoDeLaConsultaTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo 6 '~/bin/carga-segura seg-concod-vitest -- npm --prefix /home/cesar/ai-worktrees/seg-consulta-codigo run test:js -- resources/js/publico/components/denuncia'
```

Commit: `docs: consulta solo con código, canje y variable de corte`.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo final '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico tests/Feature/Auditoria tests/Feature/Vecino tests/Feature/ConsultaDeFolioTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/LlegadaParaElVecinoTest.php tests/Feature/CabecerasDeSeguridadTest.php tests/Feature/SentrySinDatosDelVecinoTest.php tests/Feature/PersonaTitularDeDatosTest.php tests/Feature/ErroresDeLaDenunciaTest.php tests/Feature/AvisoAlVecinoPorCorreoTest.php tests/Feature/AnonimizarDenunciantesTest.php tests/Feature/LimitadoresDelCanalCiudadanoTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo final '~/bin/carga-segura seg-concod-stan -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-consulta-codigo:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo final '~/bin/carga-segura seg-concod-tsc -- npm --prefix /home/cesar/ai-worktrees/seg-consulta-codigo exec -- tsc --noEmit -p /home/cesar/ai-worktrees/seg-consulta-codigo'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo final '~/bin/carga-segura seg-concod-vitest -- npm --prefix /home/cesar/ai-worktrees/seg-consulta-codigo run test:js -- resources/js/publico'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo final 'cd /home/cesar/ai-worktrees/seg-consulta-codigo && red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo final 'cd /home/cesar/ai-worktrees/seg-consulta-codigo && universal-pattern-detector --with-semgrep .'
```

Además, a mano y sin registrar como test: `git -C /home/cesar/ai-worktrees/seg-consulta-codigo diff --stat origin/develop -- routes/vecino app/Http/Controllers/Vecino resources/js/vecino` debe salir vacío.

## Nota para el merge (PR #394)

El PR #394 cambia las vistas Blade para leer el teléfono de `TelefonoDeEmergencia`. Este carril reescribe
`resources/views/consulta/formulario.blade.php:9-58` y deja intacto el bloque `:60-66` (hoy con `1402`); también toca
`resultado.blade.php`, `denuncia/emergencia.blade.php` y `denuncia/sin-javascript.blade.php` sin tocar líneas de
teléfono. Si #394 entra primero, el rebase solo debería chocar por contexto cercano: se resuelve conservando el
teléfono de #394. Las vistas nuevas (`recuperar`, `codigo-recuperado`) usan `TelefonoDeEmergencia` desde el inicio.

## Fuera de alcance

- La integración final (PR, merge a develop, despliegue, migración en producción): solo tras la parada de diseño con
  César, con capturas de formulario, resultado, llegada por enlace, comprobantes (React, sin JS e impreso), canje y
  correo, en escritorio y móvil, claro y oscuro. La prueba en navegador real del enlace con fragmento y la revisión
  WCAG 2.2 AA en vivo son parte de esa parada.
- PWA del vecino «Vincular un aviso» (diagnóstico 13): sigue con folio + RUT; carril y parada de diseño propios.
- «Generar código» desde la central (fase 2) y la alerta por barrido global.
- Fijar `CONSULTA_CANJE_CORTE` en producción y cualquier fecha de corte.
- Retirar `BuscadorDeAviso::buscar()` y el limitador `consulta-folio`.
- Cambiar el teléfono de las vistas existentes (PR #394).
- Reemitir o invalidar los códigos de 10 caracteres ya entregados.

## Crítica del plan

Lo más frágil es la Tarea 2: adapta unos cien llamados en trece archivos de test y deja casos del RUT en `skip` hasta la Tarea 5; el script del fragmento solo se prueba por texto, no en navegador, hasta la parada de diseño.

PLAN_LISTO
