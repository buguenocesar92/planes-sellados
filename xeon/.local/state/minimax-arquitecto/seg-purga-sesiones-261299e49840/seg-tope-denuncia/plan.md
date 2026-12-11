# Plan: el tope de la denuncia por RUT no puede cerrarle el canal a un tercero (hallazgo M-2)

Rama `bugfix/claude-seg-tope-denuncia-20261127` desde `origin/develop` b5fd833b. Worktree
`/home/cesar/ai-worktrees/seg-tope-denuncia`. Repo municipal (seguridad-graneros). Laravel 13, PHP 8.4, Pest 4.

REGLAS DE MEMORIA Y DE CARRIL (obligatorias):

- Todo Pest SOLO bajo flock, SOLO los tests del área, y en el stack propio de este worktree (MariaDB y Redis efímeros
  que levanta `seg-test.sh`; nunca la base `sistema_test` compartida, nunca `migrate:fresh` fuera de ese stack):
  `PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tope-denuncia'`
- PHPStan y Pint en docker y bajo el mismo flock, SOLO sobre los archivos tocados:
  `EN_DOCKER='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-tope-denuncia:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G'`
- Nunca la suite completa. Sin `pkill -f`. Sin push, sin `gh`. Sin atribución a IA en commits (mensajes en español,
  sin Co-Authored-By). Commit por tarea con `git commit --only -- <rutas>`.
- No tocar `phpunit.xml`. `vendor/` está sin seguimiento y NO se commitea. El aviso de phpdotenv «Failed to open
  stream» que imprime Pest es del entorno (el worktree no tiene archivo de entorno) y no es un fallo: Pest sale 0.
- Toda verificación se registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tope-denuncia <N|final> [--rojo] '<comando>'`.
- No tocar el limitador `emergencia-ciudadana` (app/Providers/AppServiceProvider.php:820-832) ni
  `EmergenciaCiudadanaController`. No tocar `routes/`.

## Diagnóstico

1. `app/Providers/AppServiceProvider.php:759-774` — el limitador `denuncia-ciudadana` arma la llave del cupo por RUT
   como `'rut:'.$normalizado` (línea 762), sin IP, y la usa en `Limit::perMinute(3)` (línea 769) y en
   `Limit::perHour(10)->by('hora-'.$rut)` (línea 772). Además deja el RUT normalizado dentro del texto de la llave.
2. `throttle:denuncia-ciudadana` es middleware de ruta: corre ANTES del Form Request. Cuelga de
   `POST /denuncia` (routes/web.php:443-452), `POST /consultar/dato` (routes/web.php:519-521) y
   `POST /vecino/denuncia` (routes/vecino/denuncia.php:21-23). Por eso CUALQUIER POST con `rut=<RUT ajeno>` -sin
   testigo, sin relato, inválido- suma al cupo de ese RUT.
3. Consecuencia (M-2): un tercero que conoce el RUT de un vecino manda 10 POST inválidos por hora (o 3 por minuto)
   desde su propia IP y el vecino recibe el corte desde cualquier IP, en las tres rutas. Es una denegación del canal
   dirigida a una persona, con costo casi nulo.
4. El corte en `POST /vecino/denuncia` y `POST /consultar/dato` es un 429 seco; en `POST /denuncia` el manejador de
   `bootstrap/app.php:714-763` lo convierte en una redirección con «Recibimos varios avisos desde tu conexión…», que
   no le dice al vecino que puede llamar.
5. Lo que SÍ hay que conservar: el antiabuso de `App\Http\Requests\Concerns\ConSenueloYTestigoDeTiempo` (señuelo y
   testigo de un solo uso), los topes por IP (30/min en :765 y 60/h en :768), y que un mismo RUT no pueda crear más de
   3 avisos por minuto ni más de 10 por hora aunque reparta los envíos entre IP.

Reproducción ya comprobada sobre b5fd833b: el test de aceptación de la Tarea 1 da 11 fallos y 5 verdes (los 5 verdes
son guardas de lo que no puede debilitarse).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa: cambiar la llave de un límite y mover un
  contador de «antes de validar» a «cuando se creó el aviso». Hay un solo tipo de cupo y dos controladores que lo
  usan; una clase de soporte con un método basta, sin jerarquía ni indirección.

## Diseño (contrato; el constructor decide el resto)

**A. Tope corto, antes de validar, con llave RUT+IP (limitador `denuncia-ciudadana`).** Queda con TRES límites, en
este orden:

1. `Limit::perMinute(30)->by($ip)` — sin cambios.
2. `Limit::perHour(self::DENUNCIAS_POR_HORA_POR_IP)->by('hora-ip:'.$ip)` — sin cambios.
3. `Limit::perMinute(3)->by($corto)`, donde `$corto` es:
   - con RUT utilizable: `'rut-ip:'.hash_hmac('sha256', CupoDeDenunciasPorRut::huella($rut).'|'.$ip, (string) config('app.key'))`;
   - sin RUT utilizable (`huella()` devuelve `''`): `'ip:'.$ip`, igual que hoy (una llave vacía sería un cupo común).

Desaparece del limitador el `Limit::perHour(10)` por RUT: ese cupo pasa a B. Ninguna llave del limitador contiene el
RUT en claro. Las llaves de los tres límites son distintas entre sí (lo exige LimitadoresSinLlaveRepetidaTest).

**B. Cupo global por RUT, cobrado solo cuando se creó el aviso.** Clase nueva
`app/Support/Publico/CupoDeDenunciasPorRut.php` (`final`, sin estado: Octane):

```php
public const POR_MINUTO = 3;
public const POR_HORA = 10;

/** HMAC-SHA256 (clave: config('app.key')) de 'denuncia-rut:'.strtoupper(RutHelper::normalize($rut)). '' si no queda RUT. */
public static function huella(string $rut): string;

/**
 * @template T
 * @param  Closure(): T  $crear
 * @return T|null  null = cupo agotado: $crear NO se ejecutó.
 */
public function conCupo(string $rut, Closure $crear): mixed;

/** El texto para el vecino. $numero null ⇒ «…llama ahora al 133.» */
public static function aviso(?string $numero): string;
```

Semántica de `conCupo` (usa `Illuminate\Support\Facades\RateLimiter`, llaves
`'denuncia-cupo-rut:minuto:'.$huella` con 60 s y `'denuncia-cupo-rut:hora:'.$huella` con 3600 s):

1. Si `tooManyAttempts(minuto, POR_MINUTO)` o `tooManyAttempts(hora, POR_HORA)` ⇒ devuelve `null` sin ejecutar
   `$crear` y SIN sumar nada (quien ya está cortado no alarga su propio corte).
2. Si no: `hit()` en las dos llaves ANTES de ejecutar `$crear` (reserva: acota la carrera entre envíos simultáneos al
   instante entre la consulta y el `hit`, no a toda la escritura de fotos y filas).
3. Ejecuta `$crear`. Si lanza cualquier `Throwable`: `RateLimiter::decrement()` en las dos llaves (con el mismo
   plazo) y relanza la MISMA excepción. Así un envío que pasó la validación pero no creó aviso
   (`RegistroDeDenunciaCiudadana::registrar()` lanza `ValidationException` por tipo no ofrecido, o falla la base) no
   cobra.
4. Con `huella() === ''` (no ocurre tras `RutValido`, pero la clase no depende de eso): ejecuta `$crear` sin cupo.

Texto exacto de `aviso()`:
- con número: `"Ya recibimos varios avisos con este RUT. Si necesitas avisar de algo más, llama ahora al {$numero}."`
- sin número: `'Ya recibimos varios avisos con este RUT. Si necesitas avisar de algo más, llama ahora al 133.'`

El número sale de `app(App\Support\Publico\TelefonoDeEmergencia::class)->numero()` (ya existe; no se modifica).

**C. Los dos controladores.** Envolver SOLO la llamada `$registro->registrar(...)` en `conCupo`, con el RUT de
`$request->validated('rut')`:

- `App\Http\Controllers\DenunciaCiudadanaController::registrar()` (línea 126): si devuelve `null`,
  `redirect()->route($request->hasHeader('X-Inertia') ? 'denuncia' : 'denuncia.sin-js')->with('error', <aviso>)`. La
  misma lista cerrada de dos rutas del camino feliz; nada sale del Referer.
- `App\Http\Controllers\Vecino\DenunciaDesdeLaPwaController::registrar()` (línea 36): si devuelve `null`,
  `redirect()->route('vecino.denuncia')->with('error', <aviso>)`; NO se emite ni rota el dispositivo, no se vincula
  nada, no se escribe bitácora y no se adjunta la cookie. La transacción de vínculo queda FUERA de `conCupo`: si falla
  después de creado el aviso, el cupo queda cobrado (el aviso existe).

El aviso viaja por `flash.error`, que las dos pantallas ya pintan como texto (`sin-javascript.blade.php:72-75`,
`Denuncia.tsx:43`, `vecino/components/Marco.tsx:97-100`): no se toca ninguna vista ni componente.

**D. `/consultar/dato` no cobra el cupo global.** Agregar un dato no crea un incidente; ya lo acotan
`consulta-folio` (10/min por IP y 20/h por folio), el máximo de 3 datos por folio, el señuelo y el testigo, y ahora
el tope corto RUT+IP. `ConsultaDeFolioController` no se modifica.

## Tarea 1 — Test de aceptación en rojo

Archivos:
- crear `tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php` como COPIA LITERAL, byte a byte, de
  `.superpowers/minimax/seg-tope-denuncia/aceptacion/TopeDeLaDenunciaPorRutTest.php` (lo escribió el arquitecto y
  está commiteado con el plan). No se le cambia nada, ni en esta tarea ni después.

Comando y salida esperada:

```
cp .superpowers/minimax/seg-tope-denuncia/aceptacion/TopeDeLaDenunciaPorRutTest.php tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php
bash $S/verificar.sh seg-tope-denuncia 1 --rojo "$PEST tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php"
```
Esperado: Pest falla con `Tests: 11 failed` (verificar.sh sale 0 por `--rojo`).

Criterios: el archivo de `tests/` es idéntico al de `aceptacion/`; commit propio
(«test: el tope por RUT de la denuncia no puede cerrarle el canal a un tercero (M-2)»).

## Tarea 2 — Tope corto RUT+IP y cupo global cobrado al crear

Archivos:
- crear `app/Support/Publico/CupoDeDenunciasPorRut.php` (contrato B);
- modificar `app/Providers/AppServiceProvider.php` solo en el bloque del limitador `denuncia-ciudadana` (comentario
  de :746-758 y cierre de :759-774): contrato A, y reescribir el comentario para que diga lo que ahora hace y por qué
  (M-2: el RUT lo escribe quien envía; la llave es HMAC, nunca el RUT);
- modificar `app/Http/Controllers/DenunciaCiudadanaController.php` y
  `app/Http/Controllers/Vecino/DenunciaDesdeLaPwaController.php` (contrato C).

Comando y salida esperada:

```
bash $S/verificar.sh seg-tope-denuncia 2 "$PEST tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php"
```
Esperado: 16 tests, 0 fallos, salida 0.

```
bash $S/verificar.sh seg-tope-denuncia 2 "$EN_DOCKER ./vendor/bin/phpstan analyse --memory-limit=2G app/Support/Publico/CupoDeDenunciasPorRut.php app/Providers/AppServiceProvider.php app/Http/Controllers/DenunciaCiudadanaController.php app/Http/Controllers/Vecino/DenunciaDesdeLaPwaController.php"
```
Esperado: `[OK] No errors`, salida 0 (nivel 8 del `phpstan.neon` del repo; sin `@phpstan-ignore` nuevos ni cambios
en la línea base).

Criterios:
- los 16 tests de aceptación en verde sin tocar el archivo de tests;
- ninguna llave de `RateLimiter`/caché contiene el RUT en claro;
- el bloque `emergencia-ciudadana` queda byte a byte igual;
- `git diff --stat` de la tarea: solo los cuatro archivos de arriba.

## Tarea 3 — Tests existentes que describían el comportamiento viejo, manual y CHANGELOG

Dos tests existentes afirmaban justamente el defecto (que el middleware, antes de validar, corta por RUT desde
cualquier IP). Se reescriben para afirmar el contrato nuevo; ningún otro test existente se modifica.

1. `tests/Feature/LimitadoresDelCanalCiudadanoTest.php`: reemplazar el test «el mismo RUT escrito de cuatro formas
   comparte un solo cupo» (y su comentario) por estos tres, tal cual (agregar los `use` que falten:
   `Illuminate\Cache\RateLimiter as LimitadorDeLaravel`, `Illuminate\Cache\RateLimiting\Limit`,
   `Illuminate\Http\Request`, `Illuminate\Support\Arr`):

```php
/*
 * Ficha 4: RutValido acepta cualquier formato con el dígito verificador
 * correcto, así que la llave se arma con el RUT normalizado. Desde M-2 el tope
 * corto es por RUT + IP: las cuatro formas salen de la MISMA IP.
 */
it('el mismo RUT escrito de cuatro formas desde una misma IP comparte un solo cupo', function () {
    $formatos = ['11.111.111-1', '11111111-1', '111111111', '11 111 111 1'];

    foreach ($formatos as $i => $rut) {
        $respuesta = $this->call('POST', '/prueba-limite-denuncia', ['rut' => $rut], server: [
            'REMOTE_ADDR' => '198.51.100.1',
        ]);

        if ($i < 3) {
            $respuesta->assertOk();
        }
    }

    $respuesta->assertStatus(429);
});

/*
 * M-2: el RUT lo escribe quien envía. Agotar el tope corto con el RUT de otro
 * desde una IP no le corta nada a ese RUT desde otra IP.
 */
it('agotar el tope corto con un RUT desde una IP no corta ese RUT desde otra IP', function () {
    foreach (range(1, 4) as $i) {
        $ultima = $this->call('POST', '/prueba-limite-denuncia', ['rut' => '11.111.111-1'], server: ['REMOTE_ADDR' => '198.51.100.1']);
    }

    $ultima->assertStatus(429);

    $this->call('POST', '/prueba-limite-denuncia', ['rut' => '11.111.111-1'], server: ['REMOTE_ADDR' => '198.51.100.2'])
        ->assertOk();
});

it('ninguna llave del limitador de la denuncia lleva el RUT en claro', function () {
    $limitador = app(LimitadorDeLaravel::class)->limiter('denuncia-ciudadana');

    $llaves = fn (string $rut, string $ip): array => array_map(
        fn (Limit $limite): string => (string) $limite->key,
        Arr::wrap($limitador(Request::create('/prueba', 'POST', ['rut' => $rut], server: ['REMOTE_ADDR' => $ip]))),
    );

    $desdeUna = $llaves('11.111.111-1', '198.51.100.1');

    foreach ($desdeUna as $llave) {
        expect($llave)->not->toContain('11111111');
    }

    // Tres límites: dos por IP y el corto por RUT + IP. El último es el del RUT.
    expect($desdeUna)->toHaveCount(3)
        ->and(end($desdeUna))->toBe(Arr::last($llaves('111111111', '198.51.100.1')))
        ->and(end($desdeUna))->not->toBe(Arr::last($llaves('11.111.111-1', '198.51.100.2')))
        ->and(end($desdeUna))->not->toBe(Arr::last($llaves('10.000.001-6', '198.51.100.1')));
});
```

2. `tests/Feature/LimitadoresSinLlaveRepetidaTest.php`: borrar el test «el tope por hora por RUT de la denuncia corta
   aunque se respete el minuto» (líneas 90-120). Ese tope ya no vive en el middleware: lo cobra
   «el cupo global corta al undécimo aviso creado en una hora…» de la Tarea 1. Dejar en su lugar un comentario de dos
   líneas que lo diga y nombre el archivo nuevo. Quitar los `use` que queden sin usar.

3. `docs/manual/roles/vecino.md`: bajo la fila de «Recibimos varios avisos desde tu conexión…» (línea 192), corregir
   su explicación a «Muchos envíos seguidos desde tu conexión. Espera y vuelve a intentar.» y agregar la fila
   `| «Ya recibimos varios avisos con este RUT. Si necesitas avisar de algo más, llama ahora al 1511.» | Con tu RUT ya se registraron 3 avisos en un minuto o 10 en una hora. Si necesitas avisar de algo más, llama a la central al número que indica el mensaje. |`

4. `CHANGELOG.md`, sección `## [Sin publicar]` → `### Seguridad` (línea 517), una entrada al comienzo de la lista,
   en lenguaje de quien opera: qué pasaba (un tercero con el RUT de un vecino le cerraba la denuncia mandando envíos
   inválidos), qué cambia (el tope previo a la validación es por RUT y conexión; el cupo de 3 por minuto y 10 por
   hora por RUT se cuenta solo sobre avisos creados; al agotarse, el vecino ve un texto que le dice a qué número
   llamar; las llaves no guardan el RUT), **Al desplegar:** nada (sin migraciones ni variables; los contadores
   viejos caducan solos en una hora), y los candados (`tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php`,
   `tests/Feature/LimitadoresDelCanalCiudadanoTest.php`).

Comando y salida esperada:

```
bash $S/verificar.sh seg-tope-denuncia 3 "$PEST tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php tests/Feature/LimitadoresDelCanalCiudadanoTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/ErroresDeLaDenunciaTest.php tests/Feature/CanalCiudadanoTest.php tests/Feature/AntiabusoDenunciaTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/Vecino/DenunciaDesdeLaPwaTest.php tests/Feature/Vecino/FundacionDelVecinoTest.php tests/Feature/Auditoria/N19TopePorHoraDeDenunciasPorIpTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/Publico/FotosEnLaDenunciaTest.php tests/Feature/Publico/CuandoOcurrioTest.php tests/Feature/Publico/ErroresDeLaDenunciaSinJavascriptTest.php tests/Feature/DocumentacionAlDiaTest.php"
```
Esperado: 0 fallos, salida 0 (sobre b5fd833b esa lista sin el archivo nuevo da 142 tests en verde; ahora son más).

Criterios: solo se tocan los cuatro archivos de esta tarea; si algún OTRO test de la lista falla, es un defecto de
la Tarea 2 (se corrige el código, no el test); si de verdad describe el comportamiento viejo, escribir `bloqueo.md`.

## Verificación final

```
bash $S/verificar.sh seg-tope-denuncia final "cmp .superpowers/minimax/seg-tope-denuncia/aceptacion/TopeDeLaDenunciaPorRutTest.php tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php"
bash $S/verificar.sh seg-tope-denuncia final "$EN_DOCKER ./vendor/bin/pint --test app/Support/Publico/CupoDeDenunciasPorRut.php app/Providers/AppServiceProvider.php app/Http/Controllers/DenunciaCiudadanaController.php app/Http/Controllers/Vecino/DenunciaDesdeLaPwaController.php tests/Feature/Publico/TopeDeLaDenunciaPorRutTest.php tests/Feature/LimitadoresDelCanalCiudadanoTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php"
bash $S/verificar.sh seg-tope-denuncia final "git diff --exit-code b5fd833b -- routes app/Http/Controllers/EmergenciaCiudadanaController.php phpunit.xml"
bash $S/verificar.sh seg-tope-denuncia final 'red-team-fuzzer .'
bash $S/verificar.sh seg-tope-denuncia final 'universal-pattern-detector --with-semgrep .'
```
Esperado: todos con salida 0. Si Pint marca el archivo de aceptación, NO se edita la copia de `tests/`: se escribe
`bloqueo.md` para que el arquitecto corrija el original. `git status --short` sin cambios rastreados pendientes.

## Fuera de alcance

- El limitador `emergencia-ciudadana` y todo `EmergenciaCiudadanaController`.
- `routes/`, `bootstrap/app.php` (el texto del 429 del tope corto de `/denuncia` queda como está), vistas Blade y
  componentes React: no hay cambio de interfaz.
- El 429 seco del tope corto en `POST /vecino/denuncia` y en `POST /consultar/dato` (este último es deliberado:
  ErroresDeLaDenunciaTest «el 429 de la consulta de folio sigue siendo un 429»).
- Conservar lo escrito en el formulario cuando el cupo se agota (`withInput`).
- Los topes por IP (30/min, 60/h), `denuncia-con-fotos`, `consulta-folio`, el señuelo y el testigo: no se tocan.
- Variables de entorno nuevas: los números siguen siendo constantes.
- Riesgo residual conocido y aceptado (va al informe, no se arregla acá): quien conozca el RUT de un vecino y complete
  10 denuncias VÁLIDAS por hora con él (pasando señuelo, testigo de un solo uso y topes por IP) sigue agotándole el
  cupo global; es inherente a un cupo por RUT sin verificación de identidad, crea avisos visibles para la central y
  ahora el vecino recibe el texto que lo manda a llamar. Y dos personas detrás de la misma IP (CGNAT) comparten el
  tope corto de un mismo RUT.

PLAN_LISTO
