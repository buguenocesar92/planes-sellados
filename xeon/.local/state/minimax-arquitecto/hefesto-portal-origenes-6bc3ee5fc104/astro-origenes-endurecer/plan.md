# Plan: endurecer la validación de orígenes CORS (astro-origenes-endurecer)

## Datos de cliente: no

El plan no contiene datos de clientes ni de personas: solo orígenes y claves sintéticas de prueba.

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-origenes` · rama
`feature/astro-origenes-endurecer`, creada el 3-dic desde `origin/develop` (058e5d2). Integración: PR a `develop`,
**merge normal** (no squash), sin borrar la rama. Este `plan.md` no se versiona en el PR.

Origen: crítica post hoc de Gemini (3-dic) del plan `astro-bloqueos-pr31-r2` (PR #44, fusionado), con el triage del
arquitecto y los ajustes del coordinador. **Prioridad alta**: una credencial mal escrita en `API_PUBLICA_ORIGENES` o
`AREA_CLIENTE_ORIGENES` puede terminar en un log, porque `ArranqueDeProduccion::comprobar()`
(`app/Support/Seguridad/ArranqueDeProduccion.php:160-172`, llamado en `app/Providers/AppServiceProvider.php:191`)
lanza una `RuntimeException` cuyo mensaje incluye las entradas descartadas (`:110-117`), y esa excepción se reporta
al log. La entrada viene de la configuración del operador, no de un usuario: no es explotable desde fuera, pero una
clave no puede quedar en un log.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**. Siempre
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS` ni `SKIP=`.
- No leer `.env`. No tocar nada fuera de este worktree (ni la skill del arquitecto, ni `~/.local/state/`).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`**: si la cola no
  avanza, espera.
- No cambies dependencias ni la configuración `config/*.php` salvo lo que diga una tarea.
- Los tests existentes de `tests/Feature/ApiPublica/OrigenesDelSitioTest.php` no cambian, **salvo** quitar del dataset
  `descarta comodines, rutas, …` (`:60-79`) los dos casos `'con consulta'` y `'con fragmento'`, que pasan al test nuevo
  de la Tarea 1 con su salida enmascarada.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más: sin `run`, `compose`, `network`, `inspect`, `logs` ni `exec` a otros
contenedores, y nunca `docker` invocado por ti directamente. La credencial que lee el guion nunca se imprime ni se
copia a `verificacion.txt`, logs o `reporte.md`.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, `ps`/`/proc` para mirar procesos ajenos, `printenv` de otros procesos, archivos de
  `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`.
- Prohibido editar a mano `verificacion.txt`; solo lo escribe `verificar.sh`. No se borra ni reescribe ninguna entrada.
- El motor de pruebas es el comando literal de cada `verificar.sh` de este plan. No hay alternativas.

## Régimen del 2-dic (manda sobre cualquier otro comando)

En local solo: tests de **un archivo** por `carga-segura`, el rojo y el verde de cada tarea, y `./vendor/bin/pint
--test`. Nada de suites por carpeta, suite completa, `phpstan`, `npm`, Playwright ni E2E: lo cubre el CI del PR, que
registra el arquitecto.

Comando de test del carril (literal; se le llama `<PEST>` abajo):

```
~/bin/carga-segura portal-origenes-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-origenes sistema_def_origenes_test tests/Feature/ApiPublica/OrigenesDelSitioTest.php
```

`pest.sh` corre con `--fail-on-incomplete --fail-on-skipped`. Ninguna línea verde puede decir «(0 assertions)».

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada registro:
`bash $S/verificar.sh astro-origenes-endurecer <N|final> [--rojo] '<comando literal>'`.

## Diagnóstico

1. `app/Support/ApiPublica/OrigenesDelSitio.php:40`: el enmascarado `#^([a-z][a-z0-9+.-]*://)?.*@#i` no lleva `s`;
   con un `\n` antes de la `@` el patrón no coincide, `preg_replace` devuelve la entrada tal cual y la clave queda en
   `descartados`, de ahí al mensaje de `ArranqueDeProduccion` y al log.
2. `:48`: una entrada descartada sin `@` se guarda **cruda**; con consulta o fragmento (`?token=…`, `#…`) un secreto
   llega igual al mensaje.
3. `:82-87` y `:107`: solo `localhost`, `127.0.0.1` y `[::1]` son locales. `https://app.localhost` pasa
   `esNombreDeDominio()` (`:123-140`) como dominio público y esquiva «no admite orígenes locales en producción».
4. `:117-120`: el puerto `:0` se acepta (`https://x.cl:0`).
5. `app/Support/AreaCliente/OrigenesPermitidos.php:35`: une con `implode(',')` y `desde()` vuelve a partir por coma,
   así que un elemento de la config con una coma se convierte en dos orígenes y el segundo puede quedar válido.
6. Las IP literales de loopback, privadas y link-local hoy se descartan como IP (`:133`) salvo `127.0.0.1` y `[::1]`;
   no hay test que lo fije para cada rango.
7. No hay test extremo a extremo negativo de `API_PUBLICA_ORIGENES` ni del preflight de `/api/v1/publico/chat`
   (`routes/api-publica.php:33`; `config/cors.php:21` cubre `api/v1/publico/*`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son validaciones dentro de una clase de utilidades existente y
  un método nuevo que recibe una lista; un patrón no agregaría nada.

## Tarea 1: ningún descartado lleva una credencial, ni al mensaje ni al log

Archivos: `app/Support/ApiPublica/OrigenesDelSitio.php`, `tests/Feature/ApiPublica/OrigenesDelSitioTest.php`.

Criterios:
- El enmascarado de entradas con `@` usa el modificador `s` (cruza saltos de línea). Si el reemplazo falla
  (`null`) o deja la entrada igual, el descartado es `'***'`.
- Una entrada descartada **sin** `@` se enmascara desde su primer `/`, `?` o `#` **posterior a la autoridad**: si
  tiene `://`, la autoridad es lo que va desde `://` hasta el primer `/`, `?` o `#`; si no tiene `://`, se toma desde
  el comienzo. Todo lo que sigue a ese carácter pasa a `***` y el carácter se conserva (`/***`, `?***`, `#***`). Así
  ningún secreto en la ruta, la consulta o el fragmento llega al mensaje. Si no hay ninguno de esos caracteres, el
  descartado se guarda como hoy.
  Aclaración (bloqueo del constructor, 4-dic): una `/` seguida inmediatamente de `?` o `#` se conserva y el
  enmascarado empieza en ese `?` o `#` (`https://x.cl/?token=…` → `https://x.cl/?***`), como fijan los casos del
  dataset.
- `ArranqueDeProduccion` no cambia: ya usa los descartados enmascarados.

Test de aceptación: agregar **tal cual**:

```php
it('el enmascarado cruza saltos de línea y nunca deja la clave', function (string $entrada, string $enmascarado, string $secreto) {
    $resultado = OrigenesDelSitio::desde($entrada);

    expect($resultado['validos'])->toBe([])
        ->and($resultado['descartados'])->toBe([$enmascarado])
        ->and(implode(' ', $resultado['descartados']))->not->toContain($secreto);
})->with([
    'clave con salto de línea' => ["https://u:CLAVE-SINTETICA\nmas@x.cl", 'https://***@x.cl', 'CLAVE-SINTETICA'],
    'usuario con salto de línea' => ["https://u\nCLAVE-SINTETICA:z@x.cl", 'https://***@x.cl', 'CLAVE-SINTETICA'],
    'sin esquema con salto de línea' => ["u:CLAVE-SINTETICA\n@x.cl", '***@x.cl', 'CLAVE-SINTETICA'],
    'con consulta' => ['https://hefesto-studio.cl?x=1', 'https://hefesto-studio.cl?***', 'x=1'],
    'token en la consulta' => ['https://x.cl/?token=CLAVE-SINTETICA', 'https://x.cl/?***', 'CLAVE-SINTETICA'],
    'con fragmento' => ['https://hefesto-studio.cl#a', 'https://hefesto-studio.cl#***', '#a'],
    'token en el fragmento' => ['https://x.cl#access_token=CLAVE-SINTETICA', 'https://x.cl#***', 'CLAVE-SINTETICA'],
    'con ruta' => ['https://hefesto-studio.cl/api', 'https://hefesto-studio.cl/***', '/api'],
    'token en la ruta' => ['https://x.cl/CLAVE-SINTETICA', 'https://x.cl/***', 'CLAVE-SINTETICA'],
    'sin esquema con ruta' => ['x.cl/CLAVE-SINTETICA', 'x.cl/***', 'CLAVE-SINTETICA'],
    'comodín con ruta' => ['https://*.x.cl/CLAVE-SINTETICA', 'https://*.x.cl/***', 'CLAVE-SINTETICA'],
]);

it('la clave de un origen descartado no llega al log cuando el arranque de producción falla', function () {
    $descartados = OrigenesDelSitio::desde("https://u:CLAVE-SINTETICA\nmas@x.cl,https://x.cl/?token=OTRA-CLAVE,https://x.cl/TERCERA-CLAVE")['descartados'];
    config()->set('app.key', 'base64:'.base64_encode(str_repeat('k', 32)));
    config()->set('api-publica.origenes_descartados', $descartados);
    config()->set('area-cliente.origenes_descartados', $descartados);
    $registrado = [];
    Illuminate\Support\Facades\Event::listen(
        Illuminate\Log\Events\MessageLogged::class,
        function (Illuminate\Log\Events\MessageLogged $evento) use (&$registrado): void {
            $registrado[] = $evento->message.' '.json_encode($evento->context);
        },
    );
    app()->detectEnvironment(fn (): string => 'production');
    $error = null;

    try {
        ArranqueDeProduccion::comprobar();
    } catch (RuntimeException $e) {
        $error = $e;
        report($e);
    } finally {
        app()->detectEnvironment(fn (): string => 'testing');
    }

    $log = implode("\n", $registrado);

    expect($error)->toBeInstanceOf(RuntimeException::class)
        ->and($registrado)->not->toBe([])
        ->and($log)->toContain('API_PUBLICA_ORIGENES')
        ->and($log)->not->toContain('CLAVE-SINTETICA')
        ->and($log)->not->toContain('OTRA-CLAVE')
        ->and($log)->not->toContain('TERCERA-CLAVE')
        ->and($error->getMessage())->toContain('API_PUBLICA_ORIGENES')
        ->and($error->getMessage())->not->toContain('CLAVE-SINTETICA')
        ->and($error->getMessage())->not->toContain('OTRA-CLAVE')
        ->and($error->getMessage())->not->toContain('TERCERA-CLAVE');
});
```

Y quitar del dataset `:60-79` las líneas `'con ruta' => [...]`, `'con consulta' => [...]` y `'con fragmento' => [...]`
(pasan arriba, enmascaradas). Y, por la misma regla, en el test existente que lee `AREA_CLIENTE_ORIGENES` de `config/area-cliente.php`
(`:120-129` en la base 058e5d2), la expectativa de `:128` pasa a
`->toBe(['http://sitio.hefesto.test', 'https://sitio.hefesto.test/***'])`: es el único cambio permitido a ese test. El test de log ejercita `comprobar()` + `report()`, que es lo que hace
`AppServiceProvider` (`:191`) al arrancar; no levanta el proveedor entero.
La rama de contingencia (`preg_replace` devuelve `null` o deja la entrada igual → `'***'`) no tiene un caso que la
provoque con entradas reales: queda cubierta por lectura en la revisión (limitación aceptada, crítica de Codex 4-dic,
objeción 7).

Verificación:
- Rojo: `bash $S/verificar.sh astro-origenes-endurecer 1 --rojo '<PEST>'`.
- Verde: `bash $S/verificar.sh astro-origenes-endurecer 1 '<PEST>'` → 0, sin «(0 assertions)».
- Commit con `--only -- app/Support/ApiPublica/OrigenesDelSitio.php tests/Feature/ApiPublica/OrigenesDelSitioTest.php`.

## Tarea 2: `*.localhost` es local, IP de loopback/privadas/link-local y el puerto 0 no pasan

Archivos: `app/Support/ApiPublica/OrigenesDelSitio.php`, `tests/Feature/ApiPublica/OrigenesDelSitioTest.php`.

Criterios:
- Un host que termina en `.localhost` es local (para `esLocal()` y para el `http` permitido en `normalizar()`), igual
  que `localhost`. En producción, por tanto, impide arrancar.
- Ninguna IP literal (v4 o v6, loopback, privada, link-local o pública) queda en `validos` como origen público. Las
  que hoy ya son locales (`127.0.0.1`, `[::1]`) siguen siendo locales; el resto se descarta como hoy.
- Un puerto `0` se descarta.

Test de aceptación: agregar **tal cual**:

```php
it('en producción no arranca con un origen local, de loopback, privado, link-local o IP pública, en ninguna de las dos variables', function (string $clave, string $variable, string $entrada, array $validos, array $descartados) {
    $resultado = OrigenesDelSitio::desde($entrada);

    // Contrato exacto: ninguna IP ni host local queda como origen público.
    expect($resultado)->toBe(['validos' => $validos, 'descartados' => $descartados]);
    foreach ($resultado['validos'] as $origen) {
        expect(OrigenesDelSitio::esLocal($origen))->toBeTrue();
    }

    config()->set('cors.allowed_origins', []);
    config()->set('area-cliente.origenes', []);
    config()->set('api-publica.origenes_descartados', []);
    config()->set('area-cliente.origenes_descartados', []);
    config()->set($clave === 'sitio' ? 'cors.allowed_origins' : 'area-cliente.origenes', $resultado['validos']);
    config()->set($clave === 'sitio' ? 'api-publica.origenes_descartados' : 'area-cliente.origenes_descartados', $resultado['descartados']);

    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain($variable);

    config()->set('app.key', 'base64:'.base64_encode(str_repeat('k', 32)));
    app()->detectEnvironment(fn (): string => 'production');

    try {
        ArranqueDeProduccion::comprobar();
        $error = null;
    } catch (RuntimeException $e) {
        $error = $e;
    } finally {
        app()->detectEnvironment(fn (): string => 'testing');
    }

    expect($error)->toBeInstanceOf(RuntimeException::class)
        ->and($error->getMessage())->toContain($variable);
})->with([
    'sitio' => ['sitio', 'API_PUBLICA_ORIGENES'],
    'área de cliente' => ['area', 'AREA_CLIENTE_ORIGENES'],
])->with([
    'subdominio de localhost' => ['https://app.localhost', ['https://app.localhost'], []],
    'subdominio de localhost por http' => ['http://app.localhost:4321', ['http://app.localhost:4321'], []],
    'loopback 127/8' => ['https://127.0.0.2', [], ['https://127.0.0.2']],
    'loopback 127/8 por http' => ['http://127.10.0.1:4321', [], ['http://127.10.0.1:4321']],
    'loopback v6' => ['https://[::1]', ['https://[::1]'], []],
    'privada 10/8' => ['https://10.1.2.3', [], ['https://10.1.2.3']],
    'privada 172.16/12 inicio' => ['https://172.16.0.1', [], ['https://172.16.0.1']],
    'privada 172.16/12 fin' => ['https://172.31.255.254', [], ['https://172.31.255.254']],
    'privada 192.168/16' => ['https://192.168.1.10', [], ['https://192.168.1.10']],
    'link-local 169.254/16' => ['https://169.254.169.254', [], ['https://169.254.169.254']],
    'única local fc00::/7' => ['https://[fc00::1]', [], ['https://[fc00::1]']],
    'única local fd00' => ['https://[fd12:3456::1]', [], ['https://[fd12:3456::1]']],
    'IPv4 pública' => ['https://8.8.8.8', [], ['https://8.8.8.8']],
    'IPv6 pública' => ['https://[2001:4860:4860::8888]', [], ['https://[2001:4860:4860::8888]']],
]);

it('un subdominio de localhost es local y se admite por http fuera de producción', function () {
    expect(OrigenesDelSitio::desde('http://app.localhost:4321')['validos'])->toBe(['http://app.localhost:4321'])
        ->and(OrigenesDelSitio::esLocal('https://app.localhost'))->toBeTrue()
        ->and(OrigenesDelSitio::esLocal('https://localhost.hefesto-studio.cl'))->toBeFalse();
});

it('el puerto 0 se descarta', function () {
    expect(OrigenesDelSitio::desde('https://x.cl:0'))->toBe(['validos' => [], 'descartados' => ['https://x.cl:0']]);
});
```

Verificación: rojo y verde con `verificar.sh astro-origenes-endurecer 2 [--rojo] '<PEST>'`. Commit con `--only` de los
dos archivos.

## Tarea 3: la lista de la config se valida elemento por elemento

Archivos: `app/Support/ApiPublica/OrigenesDelSitio.php`, `app/Support/AreaCliente/OrigenesPermitidos.php`,
`tests/Feature/ApiPublica/OrigenesDelSitioTest.php`.

Criterios: `OrigenesDelSitio` gana `public static function desdeLista(array $entradas): array` (mismo retorno que
`desde()`), que valida cada cadena **sin partirla por coma**: una cadena con coma es una entrada inválida y se
descarta. `desde(string $lista)` pasa a delegar en `desdeLista(explode(',', $lista))` con el mismo resultado de hoy.
`OrigenesPermitidos::lista()` usa `desdeLista($cadenas)`.

Test de aceptación: agregar **tal cual**:

```php
it('un elemento de la config con una coma no se parte en dos orígenes', function () {
    config()->set('area-cliente.origenes', ['https://sitio.hefesto.test/ruta,https://atacante.test', 'https://bueno.hefesto.test']);

    expect(OrigenesPermitidos::lista())->toBe(['https://bueno.hefesto.test'])
        ->and(OrigenesPermitidos::admite('https://atacante.test'))->toBeFalse()
        ->and(OrigenesDelSitio::desdeLista(['https://a.cl,b.cl']))->toBe(['validos' => [], 'descartados' => ['https://a.cl,b.cl']])
        ->and(OrigenesDelSitio::desdeLista(['https://a.cl', 'https://a.cl/'])['validos'])->toBe(['https://a.cl']);
});
```

Verificación: rojo y verde con `verificar.sh astro-origenes-endurecer 3 [--rojo] '<PEST>'`. Commit con `--only` de los
tres archivos.

## Tarea 4: extremo a extremo negativo de `API_PUBLICA_ORIGENES` y el chat

Archivo: `tests/Feature/ApiPublica/OrigenesDelSitioTest.php` (solo test; si falla, es un hallazgo: `bloqueo.md` y PARA).

Test de aceptación: agregar **tal cual**:

```php
it('extremo a extremo: API_PUBLICA_ORIGENES solo habilita el origen https exacto, en el contacto y en el chat', function (string $ruta) {
    config()->set('cors', ($this->leerConfigCon)(
        ['API_PUBLICA_ORIGENES' => 'https://sitio.hefesto.test/,http://inseguro.hefesto.test,https://*.malo.cl'],
        'cors.php',
    ));

    $admitido = ($this->preflight)($ruta, 'https://sitio.hefesto.test');

    expect($admitido->headers->get('Access-Control-Allow-Origin'))->toBe('https://sitio.hefesto.test')
        ->and((string) $admitido->headers->get('Access-Control-Allow-Methods'))->toContain('POST');

    foreach (['http://inseguro.hefesto.test', 'https://x.malo.cl', 'https://atacante.test'] as $otro) {
        expect(($this->preflight)($ruta, $otro)->headers->has('Access-Control-Allow-Origin'))->toBeFalse();
    }
})->with(['/api/v1/publico/contacto', '/api/v1/publico/chat']);
```

Verificación: `bash $S/verificar.sh astro-origenes-endurecer 4 '<PEST>'` → 0. Commit con `--only` del archivo de test.

## Verificación final (la registras tú, salvo el CI)

- `bash $S/verificar.sh astro-origenes-endurecer final './vendor/bin/pint --format agent app/Support/ApiPublica/OrigenesDelSitio.php app/Support/AreaCliente/OrigenesPermitidos.php tests/Feature/ApiPublica/OrigenesDelSitioTest.php'` → 0, y
  `git status --porcelain` sin cambios después (Pint en modo correctivo, como pide `CLAUDE.md:236-237`).
- `bash $S/verificar.sh astro-origenes-endurecer final '~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh astro-origenes-endurecer final '~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .'` → 0.
- El arquitecto abre el PR borrador a `develop` y registra el CI de GitHub con la comprobación de cada job obligatorio
  en `pass` («Pint + Pest», «Playwright E2E», «Secretos (gitleaks)», «Trivy (vulnerabilidades)», «TypeScript + Vitest
  + build»), que cubre PHPStan y la suite completa.

## Fuera de alcance

- `TurnstilePorHostTest` y su cableado (objeción 6 de la crítica): carril aparte si el coordinador lo pide.
- `OrigenesDelSitio::hosts()`: recibe orígenes ya normalizados en minúscula (objeción 5, sin efecto).
- `docs/API-PUBLICA.md` (objeción 8) y el literal de CI del plan viejo (objeción 9, ya cambiado).
- Revisar logs ya existentes en producción por si alguna vez se registró un origen con clave: tarea de César en el
  servidor; este plan no lee `.env` ni el servidor.

## Crítica externa del plan

Zona sensible (CORS con credenciales, secretos en logs).

Construye **Codex** (`codex exec -s workspace-write … < /dev/null`), por orden de César del 3-dic: zona sensible sin
Claude. Sonnet solo si Codex no tiene cuota, y se declara en el informe. Revisa **Gemini** (Copilot comparte
proveedor GPT con Codex y no cuenta como otra casa); Claude solo como confirmación final si ninguna otra casa puede.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic; Copilot sin respuesta; DeepSeek 402. Crítica de Codex registrada (log sha256 47c2c82529554bb9b038797a880186cd42bcd6182caa5351da6efa4bdd1620f8) y sellado con
`ARQ_CRITICA_PLAN=0`, sin flock externo. Objeciones incorporadas ANTES de sellar:
1. Secretos en la ruta: ahora se enmascara desde el primer `/`, `?` o `#` posterior a la autoridad (Tarea 1, cuatro
   casos nuevos; el caso «con ruta» sale del dataset viejo).
2. y 3. IPs públicas v4/v6 en el dataset de la Tarea 2, y contrato exacto (`validos` y `descartados` por caso, todo
   válido es local), en vez del filtro por `esLocal()`.
4. Tarea 3 afirma el retorno completo de `desdeLista()`.
5. La Tarea 2 llama a `comprobar()` en producción y exige la excepción con la variable.
6. El test de log afirma también el mensaje de la excepción; se aclara que ejercita `comprobar()` + `report()`.
7. Rama de contingencia del enmascarador: limitación aceptada, cubierta por lectura en la revisión.
8. Pint en modo correctivo (`CLAUDE.md:236-237`), no `--test`.
Cita de la ruta del chat: el comentario está en `routes/api-publica.php:33` y la ruta en `:34` (sin efecto).

Veredicto literal de Codex:

```text
El contraste de referencias es mayormente correcto:

- `[OrigenesDelSitio.php:40](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/ApiPublica/OrigenesDelSitio.php:40)` realmente tiene el `preg_replace` sin `s`.
- `[OrigenesDelSitio.php:48](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/ApiPublica/OrigenesDelSitio.php:48)` guarda crudo cualquier descartado sin `@`.
- `[OrigenesPermitidos.php:35](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/AreaCliente/OrigenesPermitidos.php:35)` efectivamente concatena con comas.
- `[ArranqueDeProduccion.php:116](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/Seguridad/ArranqueDeProduccion.php:116)` incorpora los descartados al mensaje; `[AppServiceProvider.php:191](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Providers/AppServiceProvider.php:191)` invoca la comprobación.
- La referencia al chat está desplazada: el comentario está en `routes/api-publica.php:33`, pero la ruta `POST /chat` está en la línea 34.

Objeciones:

1. Alta: el plan deja explícitamente fuera secretos en rutas, aunque el código los puede filtrar.

   Una entrada como `https://x.cl/CLAVE-SINTETICA` llega cruda a `descartados` por `[OrigenesDelSitio.php:48](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/ApiPublica/OrigenesDelSitio.php:48)`, después se concatena en el mensaje de arranque y puede terminar en el log. Esto contradice la intención “ningún descartado lleva una credencial”. La ruta no es un origen válido, pero sí es una forma plausible de que un operador pegue un token en la configuración.

2. Alta: la Tarea 2 no prueba IPs públicas.

   El dataset cubre loopback, privadas, link-local y ULA, pero no incluye una IPv4 o IPv6 pública. Una implementación que siguiera aceptando `https://8.8.8.8` o `https://[2001:4860:4860::8888]` como origen público pasaría las pruebas. Deben añadirse casos públicos y comprobar directamente que `validos` sea vacío.

3. Alta: la aserción de Tarea 2 permite cumplir la letra conservando IPs inválidas.

   El test calcula `$publicos` filtrando con `esLocal()`. Una implementación podría conservar `127.0.0.2` o incluso una IP pública en `validos`, marcarla artificialmente como “local” y aun así pasar: `$publicos` quedaría vacío y `problemas(true)` contendría la variable. Debe verificarse explícitamente `validos === []` y el contenido esperado de `descartados`.

4. Media: la aceptación de Tarea 3 no verifica el contrato completo de `desdeLista()`.

   Solo comprueba que `validos` esté vacío para `['https://a.cl,https://b.cl']`. Una implementación que silenciosamente ignore la entrada, devolviendo `descartados: []`, pasaría aunque el plan exige “mismo retorno que `desde()`”. Hay que afirmar también el elemento completo en `descartados`.

5. Media: el test de Tarea 2 no prueba realmente que el arranque se detenga.

   El nombre dice “en producción no arranca”, pero solo llama a `ArranqueDeProduccion::problemas(true)`. Una implementación que reportara problemas sin lanzar la excepción pasaría. La Tarea 1 sí llama a `comprobar()`; Tarea 2 debería hacer lo mismo o cambiar el nombre del test.

6. Media: el test de logs no cubre exactamente el camino que describe.

   Invoca directamente `ArranqueDeProduccion::comprobar()` y luego llama manualmente a `report($e)`; no ejercita `AppServiceProvider::boot()`. Además, no afirma que `$error->getMessage()` no contenga las claves nuevas; solo inspecciona eventos de log. Conviene mantener una aserción directa sobre el mensaje, especialmente para los casos con salto de línea y consulta.

7. Baja, pero real: no hay prueba de la rama de contingencia del enmascarador.

   El plan exige convertir a `'***'` si `preg_replace()` devuelve `null` o deja la entrada igual, pero ningún caso de aceptación provoca ni verifica esa rama. El código puede implementarla correctamente, pero la cobertura declarada no la demuestra.

La integración CORS principal sí está bien trazada: `config/cors.php` alimenta el middleware global `HandleCors`, que usa el `CorsService` enlazado en `[AppServiceProvider.php:99](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Providers/AppServiceProvider.php:99)`. El área de cliente tiene además middleware propio y tests existentes que cubren credenciales y origen ajeno.

Finalmente, la verificación final del plan manda ejecutar `./vendor/bin/pint --test`, pero las reglas del repositorio exigen `vendor/bin/pint --dirty --format agent` y prohíben usar `--test`. Hay que corregir esa instrucción antes de implementar.

CRITICA: OBJECIONES

## Crítica de contingencia de Antigravity (11-dic-2026)

El sellado automático no obtuvo respuesta porque DeepSeek rechazó el texto por un falso positivo de secreto. La crítica directa autorizada de Antigravity (`gemini-4-neon-high`, sin datos de clientes) respondió `CRITICA: OBJECIONES` y señaló como riesgos adicionales: aceptar hosts malformados con sufijo `.localhost` si se evita la validación de dominio; fugas cuando una entrada combina `@` con ruta, consulta o fragmento, o contiene secretos sin delimitadores; y casos de puerto vacío, IPv6 especiales y tipos no string. También confirmó contradicciones menores de documentación sobre Pint y el dataset. Se mantiene el alcance y las tareas del plan sellado; estas observaciones se consideran revisión preventiva y no amplían el cambio solicitado.

ARQ_CRITICA_PLAN=0
PORQUÉ: el crítico automático no respondió por un falso positivo de secreto; la crítica independiente de Antigravity fue ejecutada directamente con autorización explícita y quedó registrada arriba.
El contraste de referencias es mayormente correcto:

- `[OrigenesDelSitio.php:40](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/ApiPublica/OrigenesDelSitio.php:40)` realmente tiene el `preg_replace` sin `s`.
- `[OrigenesDelSitio.php:48](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/ApiPublica/OrigenesDelSitio.php:48)` guarda crudo cualquier descartado sin `@`.
- `[OrigenesPermitidos.php:35](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/AreaCliente/OrigenesPermitidos.php:35)` efectivamente concatena con comas.
- `[ArranqueDeProduccion.php:116](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/Seguridad/ArranqueDeProduccion.php:116)` incorpora los descartados al mensaje; `[AppServiceProvider.php:191](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Providers/AppServiceProvider.php:191)` invoca la comprobación.
- La referencia al chat está desplazada: el comentario está en `routes/api-publica.php:33`, pero la ruta `POST /chat` está en la línea 34.

Objeciones:

1. Alta: el plan deja explícitamente fuera secretos en rutas, aunque el código los puede filtrar.

   Una entrada como `https://x.cl/CLAVE-SINTETICA` llega cruda a `descartados` por `[OrigenesDelSitio.php:48](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Support/ApiPublica/OrigenesDelSitio.php:48)`, después se concatena en el mensaje de arranque y puede terminar en el log. Esto contradice la intención “ningún descartado lleva una credencial”. La ruta no es un origen válido, pero sí es una forma plausible de que un operador pegue un token en la configuración.

2. Alta: la Tarea 2 no prueba IPs públicas.

   El dataset cubre loopback, privadas, link-local y ULA, pero no incluye una IPv4 o IPv6 pública. Una implementación que siguiera aceptando `https://8.8.8.8` o `https://[2001:4860:4860::8888]` como origen público pasaría las pruebas. Deben añadirse casos públicos y comprobar directamente que `validos` sea vacío.

3. Alta: la aserción de Tarea 2 permite cumplir la letra conservando IPs inválidas.

   El test calcula `$publicos` filtrando con `esLocal()`. Una implementación podría conservar `127.0.0.2` o incluso una IP pública en `validos`, marcarla artificialmente como “local” y aun así pasar: `$publicos` quedaría vacío y `problemas(true)` contendría la variable. Debe verificarse explícitamente `validos === []` y el contenido esperado de `descartados`.

4. Media: la aceptación de Tarea 3 no verifica el contrato completo de `desdeLista()`.

   Solo comprueba que `validos` esté vacío para `['https://a.cl,https://b.cl']`. Una implementación que silenciosamente ignore la entrada, devolviendo `descartados: []`, pasaría aunque el plan exige “mismo retorno que `desde()`”. Hay que afirmar también el elemento completo en `descartados`.

5. Media: el test de Tarea 2 no prueba realmente que el arranque se detenga.

   El nombre dice “en producción no arranca”, pero solo llama a `ArranqueDeProduccion::problemas(true)`. Una implementación que reportara problemas sin lanzar la excepción pasaría. La Tarea 1 sí llama a `comprobar()`; Tarea 2 debería hacer lo mismo o cambiar el nombre del test.

6. Media: el test de logs no cubre exactamente el camino que describe.

   Invoca directamente `ArranqueDeProduccion::comprobar()` y luego llama manualmente a `report($e)`; no ejercita `AppServiceProvider::boot()`. Además, no afirma que `$error->getMessage()` no contenga las claves nuevas; solo inspecciona eventos de log. Conviene mantener una aserción directa sobre el mensaje, especialmente para los casos con salto de línea y consulta.

7. Baja, pero real: no hay prueba de la rama de contingencia del enmascarador.

   El plan exige convertir a `'***'` si `preg_replace()` devuelve `null` o deja la entrada igual, pero ningún caso de aceptación provoca ni verifica esa rama. El código puede implementarla correctamente, pero la cobertura declarada no la demuestra.

La integración CORS principal sí está bien trazada: `config/cors.php` alimenta el middleware global `HandleCors`, que usa el `CorsService` enlazado en `[AppServiceProvider.php:99](/home/cesar/ai-worktrees/hefesto-portal-origenes/app/Providers/AppServiceProvider.php:99)`. El área de cliente tiene además middleware propio y tests existentes que cubren credenciales y origen ajeno.

Finalmente, la verificación final del plan manda ejecutar `./vendor/bin/pint --test`, pero las reglas del repositorio exigen `vendor/bin/pint --dirty --format agent` y prohíben usar `--test`. Hay que corregir esa instrucción antes de implementar.

CRITICA: OBJECIONES
```

PLAN_LISTO
