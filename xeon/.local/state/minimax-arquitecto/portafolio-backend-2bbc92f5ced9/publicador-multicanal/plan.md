# Plan: publicador multicanal (fase 2): cola con aprobación, registro de envíos, dev.to, LinkedIn, Instagram y canal manual

Rama: `feature/proyectos-y-entradas` (base; HEAD `acd9575` al escribir este plan). Spec: diseño del backend del
portafolio (2026-11-29) §8 (publicación en redes) y §9 (filtro), más el anexo
`docs/superpowers/specs/2026-12-01-publicador-multicanal-anexo.md`, que manda donde difieran. En particular: la
aprobación es obligatoria en todos los canales (decisión de César del 1-dic), Hashnode queda como canal manual y se
agrega el canal `manual`. Las pantallas nuevas quedan con el mínimo funcional, marcadas «PENDIENTE DE DISEÑO
APROBADO», hasta que César las vea en la parada.

**Convivencia con `instantanea-cv-hitos`.** Ese plan trabaja sobre la misma rama y puede construirse antes o después
de este. Este plan no toca nada suyo: ni `Hito`, ni la instantánea, ni el CV. Las migraciones de acá llevan fecha
`2026_12_02_*`, posterior a la suya (`2026_12_01_160000`). Los candados que comparten los dos planes
(`PoliciesCubrenTodoTest`, `EsquemaDiagramaTest`, `RolesSeeder`) se tocan **sumando**, nunca reemplazando lo que
haya.

**Reglas para el constructor** (valen para todas las tareas):

- Un commit por tarea, en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -- <rutas>`
  (archivos nuevos: `git add -N` antes). Sin push ni PR. No cambiar de rama ni tocar otras ramas.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias.
- Comandos PHP con `docker compose exec -T app …`; `artisan make:*` con `--no-interaction`. Antes de escribir la API de
  Filament 5.12, mirarla en `vendor/filament`. Formato con `./vendor/bin/pint --dirty`.
- **No correr `shield:generate` contra la base de desarrollo ni commitear lo que regenere**: borra los métodos propios
  de las policies (`.ai/rules/policies.md`), y acá `VariantePolicy::aprobar` es uno. Las policies se escriben a mano;
  las pruebas corren `shield:generate` contra `sistema_test`.
- No correr la suite completa ni los escáneres. PHPStan solo sobre los archivos tocados, si se usa. Las verificaciones
  van en primer plano con `verificar.sh publicador-multicanal <N> [--rojo] '<comando literal de este plan>'`.
- No borrar pruebas. Las aserciones existentes cambian solo donde este plan lo dice, con el texto exacto que da. Las
  pruebas nuevas se escriben tal cual. Si una aserción resulta incumplible, se reporta con la salida literal y no se
  debilita.
- No levantar, recrear ni borrar contenedores o volúmenes. No usar variables `CARGA_*`. Un solo trabajo pesado a la vez.
- **Ninguna prueba ni comando habla con una API real.** Toda prueba que toque HTTP llama a `Http::preventStrayRequests()`.
- Ningún valor con forma de secreto en código, pruebas, mensajes ni commits. Las pruebas usan cadenas visiblemente
  falsas que empiezan por `SECRETO-FALSO-`.
- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a
  `.superpowers/minimax/publicador-multicanal/reporte.md` con evidencia.

## Diagnóstico

- **Cifrado existente que NO sirve para tokens.** `vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:50`
  devuelve el valor crudo cuando no puede descifrar («texto plano heredado: no romper la lectura»), y
  `vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php:101-103` devuelve en claro todo lo que no tenga forma
  de payload cifrado. Si alguien escribe un token en claro saltándose el modelo, los dos lo leerían y lo enviarían.
  §8.4 exige un cast que **falle cerrado**. Se escribe uno propio (Tarea 1), sin tocar el paquete.
- **Contenido que ya existe y que se reutiliza.** `app/Models/Caso.php`, `app/Models/Proyecto.php` y
  `app/Models/Entrada.php` serán origen de una `Pieza`. `app/Models/Concerns/EsContenidoBilingue.php:41` (`slugValido`)
  y `:51` (`listaDeTextos`) son estáticos públicos y se reutilizan. La excepción de negocio es
  `app/Support/Contenido/ContenidoInvalido.php:11-17` (`campo` del formulario), y el puente al formulario es
  `app/Filament/Concerns/TraduceErroresDeContenido.php:21-28` (clave `data.<campo>`). El patrón de barreras en
  `saving` es `app/Models/Entrada.php:38-55`.
- **Patrón de panel.** `app/Filament/Resources/ProyectoResource.php:31-148` (grupo, etiquetas, `recordActions`,
  `toolbarActions`) y sus páginas `Pages/EditProyecto.php` (envuelve `handleRecordUpdate` con `traducirErrores`).
  Las policies son de una línea por permiso: `app/Policies/ProyectoPolicy.php:13-41`.
- **Rastro de acciones.** `app/Filament/Pages/Respaldos.php:94-97` usa
  `activity()->causedBy(...)->withProperties([...])->log(...)`. Aprobar, rechazar, marcar a mano, resolver una duda y
  cargar un token siguen ese patrón, sin texto ni secretos en `properties`.
- **Permisos.** `database/seeders/RolesSeeder.php:116-139` declara `PERMISOS_DE_CASO/PROYECTO/ENTRADA` y `:168` los
  suma en un `array_merge`. `:169` solo asigna los que existen. `config/filament-shield.php:121-123`
  (`custom_permissions`) es donde Shield crea un permiso que no es de recurso: ahí va `aprobar_variante`. La clave de
  recurso es `snake(affix)_snake(Modelo)` (`config/filament-shield.php:57-58`, `resources.subject = model`):
  `Canal` → `view_any_canal`, `Pieza` → `view_any_pieza`, `Variante` → `view_any_variante`, `Envio` →
  `view_any_envio`.
- **Candados que cambian.** `tests/Feature/PoliciesCubrenTodoTest.php:106` cuenta las policies (7 en `acd9575`; 10 si
  `instantanea-cv-hitos` ya se construyó). La Tarea 6 suma 4. La misma prueba (`:30-37`) saca los permisos con la
  regex `can\(\s*'…'` y llama a cada método con un modelo vacío: las policies no pueden mirar el estado del registro.
  `tests/Feature/EsquemaDiagramaTest.php:10-16` (columnas), `:19-21` (`LLAVES_FORANEAS`, hoy vacía y por eso
  saltada) y `:24-29` (claves únicas). `tests/Feature/EnvExampleCompletoTest.php:133` y `:149` exigen que
  `.env.example` nombre exactamente las variables que lee `config/`.
- **Trampas verificadas.** `app/Providers/AppServiceProvider.php:290` activa `preventLazyLoading` fuera de
  producción: servicios, job y tablas cargan `canal` y `pieza` con `with()`/`loadMissing()`. Laravel pluraliza
  `Canal` como `canals`, así que el modelo declara `$table = 'canales'`. `phpunit.xml:37` pone la cola en `sync`:
  `dispatchSync` corre el job en el acto. `tests/Pest.php:82` define `conAppDeAutenticacion()`. Las funciones de
  ayuda de Pest son globales: ya existen `usuarioDeContenidoCon`, `usuarioDeCasos`, `usuarioDeProyectosCon`,
  `usuarioDeEntradasCon`, `leerJson`, `modeloDePrueba` (y `usuarioDeHitosCon` si el otro plan ya corrió). Este plan
  usa nombres nuevos y pone las fábricas compartidas en una clase autoload (`Tests\Dobles\…`, `composer.json`
  autoload-dev `Tests\\` → `tests/`).
- **Salida HTTP existente.** `app/Services/HeadlessApi/CloudflareGitRebuilder.php:114-131` usa `Http::` con
  `timeout(5)`. Los publicadores agregan `withoutRedirecting()`
  (`vendor/laravel/framework/src/Illuminate/Http/Client/PendingRequest.php:605`) para que una redirección no lleve
  al servidor a otro host (SSRF), y **no** usan `retry()`, porque un reintento automático puede duplicar una
  publicación.
- **Lo que llega por la cola.** `tests/Feature/SecretosFueraDeLaColaTest.php` fija que nada con secreto se serializa
  en Redis ni en `failed_jobs`. El job de este plan recibe solo el id de la variante.
- **Planificador.** `routes/console.php:69-82` registra tareas con `Schedule::command(...)`.
  `tests/Feature/RetencionDeDatosTest.php:14-20` muestra cómo se prueba un evento agendado.
- **APIs (verificadas el 1-dic, URLs en el anexo §2).** dev.to: cabecera `api-key`, `accept:
  application/vnd.forem.api-v1+json`, `POST https://dev.to/api/articles`, hasta 4 etiquetas en una cadena separada por
  comas; la respuesta 201 sale vacía en la doc, así que su forma está **sin verificar**. LinkedIn:
  `POST https://api.linkedin.com/rest/posts` con `Linkedin-Version` y `X-Restli-Protocol-Version: 2.0.0`; 201 con el
  id en `x-restli-id`; caracteres reservados de «little text» `| { } @ [ ] ( ) < > # \ * _ ~`. Instagram (Facebook
  Login): `POST /{ig-user-id}/media` con `image_url` y `caption`, luego `POST /{ig-user-id}/media_publish` con
  `creation_id`; JPEG; leyenda de hasta 2200 caracteres y 30 hashtags; versión `v27.0`. Hashnode: **sin verificar** y
  de pago desde el 13-may-2026, por eso queda fuera (canal manual).

## Patrones de diseño (Refactoring Guru)

Sí. **Adapter** (https://refactoring.guru/es/design-patterns/adapter). Su regla de aplicabilidad es usarlo «cuando
quieras usar una clase existente, pero cuya interfaz no sea compatible con el resto del código». Forem, la Posts
API y la Graph API tienen cada una su forma: cabeceras, cuerpo, dónde viene el id, cómo responden un error.
`PublicadorDevto`, `PublicadorLinkedin` y `PublicadorInstagram` las traducen a una sola interfaz,
`PublicadorDeCanal`, que es lo único que conocen el job y la cola.

**Strategy** (https://refactoring.guru/es/design-patterns/strategy). Su regla es usarlo «cuando quieras utilizar
distintas variantes de un algoritmo dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de
ejecución». `RegistroDePublicadores` elige en tiempo de ejecución el publicador según el tipo del canal, y las
pruebas lo cambian por `PublicadorFalso` sin tocar el job.

La clasificación HTTP común (corte → `incierta`, 2xx → `publicada`, 429 → `reintentable`, otro 4xx → `fallida`, 3xx
o 5xx → `incierta`) es un método protegido de una clase base abstracta, `PublicadorHttp::enviar`. Es un ayudante
compartido, no un Template Method con pasos sobrescribibles.

Se descartó **State** (https://refactoring.guru/es/design-patterns/state) para los diez estados de la variante. Las
transiciones viven en un servicio (`ColaDePublicacion`) y las barreras en el `saving` del modelo, como exige
`.ai/rules/policies.md`. Una clase por estado repartiría esas barreras en diez archivos y abriría caminos que
saltan el modelo.

## Tarea 1: Tipos, filtro de §9, cast que falla cerrado y configuración

Archivos nuevos en `app/Support/Publicacion/`:

1. `TipoDeCanal.php`: `enum TipoDeCanal: string` con `Devto = 'devto'`, `Linkedin = 'linkedin'`,
   `Instagram = 'instagram'` y `Manual = 'manual'`. Métodos:
   - `hostPublico(): ?string` → `'dev.to'`, `'www.linkedin.com'`, `'www.instagram.com'`; `null` para `Manual`.
   - `usaToken(): bool` → `true` solo para `Linkedin` e `Instagram`.
2. `EstadoDeVariante.php`: `enum EstadoDeVariante: string` con `Borrador = 'borrador'`, `Lista = 'lista'`,
   `BloqueadaPorFiltro = 'bloqueada_por_filtro'`, `Aprobada = 'aprobada'`, `Programada = 'programada'`,
   `Publicando = 'publicando'`, `Publicada = 'publicada'`, `Fallida = 'fallida'`, `Incierta = 'incierta'` y
   `Vencida = 'vencida'`. Métodos:
   - `exigeAprobacion(): bool` → `true` para `Aprobada`, `Programada`, `Publicando`, `Publicada` e `Incierta`.
   - `fueEnviada(): bool` → `true` para `Publicando`, `Publicada` e `Incierta`.
3. `ResultadoDeEnvio.php`: `enum ResultadoDeEnvio: string` con `Publicada = 'publicada'`, `Fallida = 'fallida'`,
   `Incierta = 'incierta'`, `Reintentable = 'reintentable'`, `BloqueadaPorFiltro = 'bloqueada_por_filtro'`,
   `SinAprobacionValida = 'sin_aprobacion_valida'`, `Vencida = 'vencida'`, `AMano = 'a_mano'`,
   `ResueltaPublicada = 'resuelta_publicada'` y `ResueltaNoPublicada = 'resuelta_no_publicada'`.
4. `FiltroDePublicacion.php`: `final class FiltroDePublicacion` con
   `public function revisar(array $campos): array`. Recibe `array<string, string|null>` y devuelve
   `list<array{regla: string, campo: string}>`. Recorre los campos en el orden recibido, ignora los `null` y las
   cadenas vacías, y aplica las reglas en este orden fijo. Agrega un hallazgo por par (regla, campo), sin repetir. **No
   guarda el fragmento encontrado** (minimización, Ley 21.719):
   - `graneros`: `/graneros/iu` (cubre «Municipalidad de Graneros», `muni-graneros`, mayúsculas). Fija, no
     configurable.
   - `rut`: candidatos `/(?<![\d.])(\d{1,2}\.?\d{3}\.?\d{3})-([\dkK])(?![\dA-Za-z])/`. Solo es hallazgo si el dígito
     verificador cuadra (módulo 11 sobre los dígitos sin puntos, factores 2..7 de derecha a izquierda; 11 → `0`,
     10 → `K`).
   - `correo`: `/[A-Z0-9._%+-]+@[A-Z0-9-]+(?:\.[A-Z0-9-]+)*\.[A-Z]{2,}/i`, salvo los que estén (sin distinguir
     mayúsculas) en `config('publicacion.correos_permitidos')`.
   - `telefono`: `/\+?56[\s.-]?9[\s.-]?\d{4}[\s.-]?\d{4}\b/` (móvil chileno con prefijo 56).
   - `ip`: IPv4 `/\b(?:(?:25[0-5]|2[0-4]\d|1?\d?\d)\.){3}(?:25[0-5]|2[0-4]\d|1?\d?\d)\b/`; IPv6 con candidatos
     `/[0-9A-Fa-f:]{2,}/` que tengan al menos dos `:` y pasen
     `filter_var($c, FILTER_VALIDATE_IP, FILTER_FLAG_IPV6)`.
   - `host_interno`: `/\b(?:[a-z0-9-]+\.)+(?:ts\.net|local|internal|lan|home\.arpa)\b/i` o `/\blocalhost\b/i`.
   - `ruta_de_sistema`: `/(?<![\w.\/])(?:\/(?:home|etc|var|root|srv|opt|usr)\/|~\/|[A-Za-z]:\\\\)/`.
   - `vetado`: cada término no vacío de `config('publicacion.vetados')` buscado con `mb_stripos`.
5. `TokenCifrado.php`: `final class TokenCifrado implements CastsAttributes` (`@implements CastsAttributes<string|null, string|null>`).
   - `set`: `null` o `''` → `null`; si no, `Crypt::encryptString((string) $value)`.
   - `get`: `null` → `null`; si no, `Crypt::decryptString`, y ante `DecryptException` lanza `new TokenIlegible()`
     **sin** pasar la excepción previa ni el valor.
6. `TokenIlegible.php`: `final class TokenIlegible extends RuntimeException`, con el mensaje fijo «El token guardado no
   se puede descifrar: vuelva a cargarlo.» en el constructor.

`config/publicacion.php` (archivo nuevo; las listas se arman con `array_values(array_filter(array_map('trim', explode(',', (string) env(...)))))`):

```php
return [
    'tope_diario_maximo' => 3,
    'tolerancia_atraso_horas' => 6,
    'publicando_atascada_minutos' => 15,
    'reintentos_maximos' => 3,
    'hosts_de_enlace' => ['cesarbugueno.dev', 'www.cesarbugueno.dev', 'github.com'],
    'hosts_de_imagen' => /* lista desde env('PUBLICACION_HOSTS_DE_IMAGEN', '') */,
    'correos_permitidos' => /* lista desde env('PUBLICACION_CORREOS_PERMITIDOS', '') */,
    'vetados' => /* lista desde env('PUBLICACION_VETADOS', '') */,
    'devto' => ['clave' => env('PUBLICACION_DEVTO_CLAVE')],
    'linkedin' => ['version' => env('PUBLICACION_LINKEDIN_VERSION', '202611')],
    'instagram' => ['version' => env('PUBLICACION_INSTAGRAM_VERSION', 'v27.0')],
];
```

En `.env.example`, bajo un comentario «Publicación en redes (claves y tokens los carga César; nunca en el repo)»,
agregar con **valor vacío** las seis variables: `PUBLICACION_HOSTS_DE_IMAGEN`, `PUBLICACION_CORREOS_PERMITIDOS`,
`PUBLICACION_VETADOS`, `PUBLICACION_DEVTO_CLAVE`, `PUBLICACION_LINKEDIN_VERSION` y `PUBLICACION_INSTAGRAM_VERSION`.

Pruebas de aceptación (archivos nuevos, tal cual):

`tests/Feature/Publicacion/FiltroDePublicacionTest.php`

```php
<?php

use App\Support\Publicacion\FiltroDePublicacion;

function reglasDe(string $texto): array
{
    return array_column(app(FiltroDePublicacion::class)->revisar(['cuerpo' => $texto]), 'regla');
}

it('deja pasar un texto limpio con versiones y enlaces propios', function () {
    expect(reglasDe('Publiqué la versión 2.1.0 de mi gestor de casos con Laravel 13.44.1: https://cesarbugueno.dev/bitacora/v2'))
        ->toBe([]);
});

it('bloquea Graneros en cualquier forma', function (string $texto) {
    expect(reglasDe($texto))->toContain('graneros');
})->with(['Sistema para la Municipalidad de Graneros', 'repo muni-graneros/sitio', 'GRANEROS']);

it('bloquea un RUT solo si su dígito verificador es válido', function () {
    expect(reglasDe('RUT 11.111.111-1'))->toContain('rut')
        ->and(reglasDe('rut 12345678-5'))->toContain('rut')
        ->and(reglasDe('rut 12.345.678-5'))->toContain('rut')
        ->and(reglasDe('rut 12.345.678-9'))->not->toContain('rut')
        ->and(reglasDe('versión v1.2.3 del 2026-11'))->not->toContain('rut');
});

it('bloquea correos salvo los permitidos', function () {
    config(['publicacion.correos_permitidos' => ['contacto@cesarbugueno.dev']]);

    expect(reglasDe('escríbele a ana.perez@ejemplo.cl'))->toContain('correo')
        ->and(reglasDe('escríbeme a Contacto@CesarBugueno.dev'))->not->toContain('correo')
        ->and(reglasDe('mención a @usuario en la red'))->not->toContain('correo');
});

it('bloquea teléfonos móviles chilenos', function (string $texto) {
    expect(reglasDe($texto))->toContain('telefono');
})->with(['+56 9 1234 5678', '+56912345678', '56 9 8765 4321']);

it('bloquea direcciones IP pero no horas ni versiones', function () {
    foreach (['servidor 192.168.1.10', 'en 10.0.0.1', 'v6 2001:db8::1', 'loopback ::1'] as $texto) {
        expect(reglasDe($texto))->toContain('ip');
    }

    expect(reglasDe('a las 10:30 hrs'))->not->toContain('ip')
        ->and(reglasDe('a las 10:30:15'))->not->toContain('ip')
        ->and(reglasDe('versión 1.2.3'))->not->toContain('ip');
});

it('bloquea hosts internos y rutas de sistema', function () {
    foreach (['xeon.tail1234.ts.net', 'nas.local', 'api.internal', 'localhost:8000'] as $texto) {
        expect(reglasDe($texto))->toContain('host_interno');
    }

    foreach (['en /home/cesar/Dev/x', 'lee /etc/passwd', 'clona ~/Dev/algo', 'C:\\Users\\x'] as $texto) {
        expect(reglasDe($texto))->toContain('ruta_de_sistema');
    }

    expect(reglasDe('https://cesarbugueno.dev/var/x y https://github.com/home/'))->not->toContain('ruta_de_sistema')
        ->and(reglasDe('en la localidad de Rancagua'))->not->toContain('host_interno');
});

it('bloquea los nombres vetados de la configuración', function () {
    config(['publicacion.vetados' => ['AcmeCorp']]);

    expect(reglasDe('Trabajé para acmecorp este año'))->toBe(['vetado']);
});

it('dice en qué campo saltó cada regla, sin repetir y sin el fragmento', function () {
    $hallazgos = app(FiltroDePublicacion::class)->revisar([
        'titulo' => 'Título limpio',
        'cuerpo' => 'ip 10.0.0.1 y otra 10.0.0.2',
        'enlace' => null,
        'etiquetas' => 'graneros',
    ]);

    expect($hallazgos)->toBe([
        ['regla' => 'ip', 'campo' => 'cuerpo'],
        ['regla' => 'graneros', 'campo' => 'etiquetas'],
    ]);
});
```

`tests/Feature/Publicacion/TokenCifradoTest.php`

```php
<?php

use App\Support\Publicacion\TokenCifrado;
use App\Support\Publicacion\TokenIlegible;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;

function modeloConToken(): Model
{
    return new class extends Model {};
}

it('guarda el token cifrado y lo lee igual', function () {
    $cast = new TokenCifrado;
    $secreto = 'SECRETO-FALSO-DE-PRUEBA-1';

    $guardado = $cast->set(modeloConToken(), 'token_acceso', $secreto, []);

    expect($guardado)->toBeString()->not->toContain($secreto)
        ->and($cast->get(modeloConToken(), 'token_acceso', $guardado, []))->toBe($secreto);
});

it('nulo y vacío quedan como nulo', function () {
    $cast = new TokenCifrado;

    expect($cast->set(modeloConToken(), 'token_acceso', null, []))->toBeNull()
        ->and($cast->set(modeloConToken(), 'token_acceso', '', []))->toBeNull()
        ->and($cast->get(modeloConToken(), 'token_acceso', null, []))->toBeNull();
});

it('falla cerrado: un valor en claro o de otra clave nunca se devuelve', function (string $crudo) {
    $cast = new TokenCifrado;

    try {
        $cast->get(modeloConToken(), 'token_acceso', $crudo, []);
        $this->fail('Debió lanzar TokenIlegible');
    } catch (TokenIlegible $e) {
        expect($e->getMessage())->not->toContain($crudo)
            ->and($e->getPrevious())->toBeNull();
    }
})->with([
    'texto plano' => ['SECRETO-FALSO-EN-CLARO'],
    'cifrado con otra clave' => [(new Encrypter(str_repeat('k', 32), 'aes-256-cbc'))->encryptString('SECRETO-FALSO')],
]);
```

Rojo (pruebas escritas, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion/FiltroDePublicacionTest.php tests/Feature/Publicacion/TokenCifradoTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php`
→ en verde.

Commit: los seis archivos de `app/Support/Publicacion/`, `config/publicacion.php`, `.env.example` y las dos pruebas.
Mensaje: «Agrega el filtro de publicación de §9 y un cast de tokens que falla cerrado» (cuerpo: EncryptedSeguro y
CifradoCast devuelven el valor crudo si no descifran; para tokens eso es inaceptable).

## Tarea 2: Canal, Pieza, Variante y registro de envíos, con la cola y sus reglas

### Migraciones (nuevas)

- `database/migrations/2026_12_02_100000_create_canales_table.php`: `id`, `slug` string(60) único, `tipo`
  string(20), `nombre` string(100), `activo` boolean por omisión `false`, `autor_ref` string(100) nullable,
  `host_publico` string(253) nullable, `tope_diario` unsignedTinyInteger por omisión `3`, `token_acceso` text
  nullable, `token_vence_en` timestamp nullable, timestamps.
- `…_100100_create_piezas_table.php`: `id`, `titulo` string(200), `origen_tipo` string(20) por omisión `'manual'`,
  `origen_id` unsignedBigInteger nullable, `notas` text nullable, timestamps.
- `…_100200_create_variantes_table.php`: `id`, `pieza_id` FK `piezas` `restrictOnDelete`, `canal_id` FK `canales`
  `restrictOnDelete`, `idioma` string(2), `titulo` string(200) nullable, `cuerpo` text, `etiquetas` json,
  `enlace` string(2048) nullable, `imagen_url` string(2048) nullable, `estado` string(30) por omisión `'borrador'`
  con índice, `hallazgos_filtro` json nullable, `hash_aprobado` string(64) nullable, `aprobada_por` FK `users`
  nullable `nullOnDelete`, `aprobada_en` timestamp nullable, `programada_para` timestamp nullable con índice,
  `intentos` unsignedSmallInteger por omisión `0`, `contenedor_externo` string(255) nullable, `id_externo`
  string(255) nullable, `url_externa` string(2048) nullable, timestamps.
- `…_100300_create_envios_table.php`: `id`, `variante_id` FK `variantes` `restrictOnDelete`, `canal_id` FK `canales`
  `restrictOnDelete`, `resultado` string(30), `aprobada_por` FK `users` nullable `nullOnDelete`, `aprobada_en`
  timestamp nullable, `hash_contenido` string(64) nullable, `registrado_por` FK `users` nullable `nullOnDelete`,
  `codigo_http` unsignedSmallInteger nullable, `id_externo` string(255) nullable, `url_externa` string(2048)
  nullable, `detalle` string(500) nullable, `created_at` timestamp nullable. **Sin `updated_at` y sin columna de
  contenido**: el registro guarda el hash, no el texto.
- Todas con `down()` que borra la tabla.

### Soporte (nuevos, `app/Support/Publicacion/`)

- `OrigenDePieza.php`: `enum OrigenDePieza: string` con `Caso = 'caso'`, `Proyecto = 'proyecto'`,
  `Entrada = 'entrada'` y `Manual = 'manual'`. Método `modelo(): ?string` → `Caso::class`, `Proyecto::class`,
  `Entrada::class`; `null` para `Manual`.
- `UrlPublica.php`: `final class UrlPublica` con dos métodos.
  - `public static function valida(string $url, string $host): bool`. Exige: sin espacios ni caracteres de control
    (`/[\s\x00-\x1F\x7F]/`, **sin recortar antes**), que empiece por `https://` (exacto, en minúsculas), que
    `parse_url` dé un `host` y no traiga `user` ni `pass`, y que el host en minúsculas sea igual a `$host` o termine
    en `'.'.$host`.
  - `public static function enLista(string $url, array $hosts): bool`: verdadero si `valida` pasa con alguno de los
    hosts.
- `Redactor.php`: `final class Redactor` con dos métodos.
  - `public static function limpiar(?string $texto, array $secretos): ?string`. `null` → `null`. Reemplaza por
    `[oculto]` cada secreto de 8 caracteres o más, luego aplica `preg_replace('/Bearer\s+\S+/i', 'Bearer [oculto]', …)`
    y `preg_replace('/(access_token|api-key|api_key)=[^&\s"]+/i', '$1=[oculto]', …)`, y recorta a 500 caracteres con
    `mb_substr`.
  - `public static function secretosConocidos(?Canal $canal): array`. Devuelve `config('publicacion.devto.clave')` y
    el `token_acceso` del canal, si existen. Un `TokenIlegible` se ignora: no hay secreto legible que ocultar.
- `CredencialAusente.php`: `final class CredencialAusente extends RuntimeException`. Constructor
  `(string $canal)`, con el mensaje «Falta la credencial del canal {$canal}.».
- `RegistroInmutable.php`: `final class RegistroInmutable extends LogicException`, con el mensaje fijo «El registro de
  envíos no se modifica ni se borra.».

### Modelos (nuevos, con `HasFactory`)

**`app/Models/Canal.php`** (`$table = 'canales'`; `fillable`: todas las columnas menos `id` y timestamps;
`$hidden = ['token_acceso']`; casts: `tipo` → `TipoDeCanal`, `activo` → `boolean`, `tope_diario` → `integer`,
`token_acceso` → `TokenCifrado::class`, `token_vence_en` → `datetime`). En `saving`, en orden, lanzando
`ContenidoInvalido(mensaje, campo)`:

1. Slug que no pasa `EsContenidoBilingue::slugValido` → `slug`, «El slug solo admite minúsculas, números y guiones
   simples.».
2. `nombre` recortado, vacío o de más de 100 caracteres → `nombre`, «El canal necesita un nombre de hasta 100
   caracteres.».
3. `tope_diario` menor que 1 o mayor que `config('publicacion.tope_diario_maximo')` → `tope_diario`, «El tope
   diario va de 1 a 3 publicaciones.».
4. Si `tipo` es `Manual`: `host_publico` recortado y en minúsculas, que cumpla
   `/^(?=.{1,253}$)(?:[a-z0-9-]+\.)+[a-z]{2,}$/` → si no, `host_publico`, «Un canal manual necesita el host donde
   se publica (p. ej. www.reddit.com).». Si no es manual: `host_publico = null`.
5. Si `! $tipo->usaToken()` y el atributo crudo `token_acceso` (`$this->getAttributes()['token_acceso'] ?? null`)
   no es `null` → `token_acceso`, «Este canal no guarda tokens: su clave va en el entorno.».
6. `autor_ref`: cadena vacía → `null`. Si no es `null`: en `Linkedin` debe cumplir `/^[A-Za-z0-9_-]{1,100}$/D` y en
   `Instagram` `/^\d{1,30}$/D`; si no → `autor_ref`, «El identificador de autor no tiene el formato del canal.».
   En los demás tipos queda `null`.

Relación `variantes(): HasMany`.

**`app/Models/Pieza.php`** (`fillable`: `titulo`, `origen_tipo`, `origen_id`, `notas`; casts: `origen_tipo` →
`OrigenDePieza`, `origen_id` → `integer`). En `saving`:

1. `titulo` recortado, vacío o de más de 200 caracteres → `titulo`, «La pieza necesita un título de hasta 200
   caracteres.».
2. `origen_tipo` `null` → `Manual`. Si es `Manual`: `origen_id = null`. Si no, debe existir el registro
   (`($origen->modelo())::query()->whereKey($origen_id)->exists()`) → si no, `origen_id`, «El origen elegido no
   existe.».

En `deleting`: si tiene variantes, lanza `ContenidoInvalido('Una pieza con variantes no se borra.', 'titulo')`.
Relación `variantes(): HasMany`.

**`app/Models/Variante.php`** (usa `EsContenidoBilingue` solo por `listaDeTextos`; constante
`CAMPOS_DE_CONTENIDO = ['pieza_id', 'canal_id', 'idioma', 'titulo', 'cuerpo', 'etiquetas', 'enlace', 'imagen_url']`;
`fillable`: todas las columnas menos `id` y timestamps. Casts: `pieza_id`, `canal_id`, `aprobada_por` e `intentos` →
`integer`; `etiquetas` y `hallazgos_filtro` → `array`; `estado` → `EstadoDeVariante`; `aprobada_en` y
`programada_para` → `datetime`.) Relaciones: `pieza()`, `canal()`, `aprobador()` (`belongsTo(User::class,
'aprobada_por')`) y `envios()`. Método público `hashDeContenido(): string`, que da el `hash('sha256', …)` de un
`json_encode` con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR` sobre
`['pieza_id', 'canal_id', 'idioma', 'titulo', 'cuerpo', 'etiquetas', 'enlace', 'imagen_url']`, en ese orden y con sus
valores casteados.

En `saving`, en este orden:

1. `idioma` que no sea `'es'` ni `'en'` → `idioma`, «El idioma es es o en.».
2. `titulo` recortado; vacío → `null`; más de 200 caracteres → `titulo`, «El título va hasta 200 caracteres.».
3. `cuerpo` recortado; vacío → `cuerpo`, «La variante necesita texto.».
4. `etiquetas` → `listaDeTextos`.
5. `enlace` y `imagen_url`: cadena vacía → `null`. Si `enlace` no es `null` y no pasa
   `UrlPublica::enLista($enlace, config('publicacion.hosts_de_enlace'))` → `enlace`, «El enlace debe ser https y de
   un sitio permitido.». Si `imagen_url` no es `null` y no pasa `UrlPublica::enLista(..., config('publicacion.hosts_de_imagen'))`
   con la ruta terminada en `.jpg` o `.jpeg` (sin distinguir mayúsculas) → `imagen_url`, «La imagen debe ser un JPEG
   https del dominio de imágenes declarado.».
6. Si existe, algún campo de `CAMPOS_DE_CONTENIDO` cambió y `getOriginal('estado')?->fueEnviada()` →
   `cuerpo`, «Una variante enviada o en duda no se edita.».
7. Si existe y algún campo de contenido cambió: `hash_aprobado`, `aprobada_por`, `aprobada_en` y `contenedor_externo`
   pasan a `null`, y si el estado es `Aprobada` o `Programada`, pasa a `Lista` (§8.2: aprobar congela).
8. Si el estado es `Lista` y (es nueva, o cambió `estado`, o cambió el contenido): corre `FiltroDePublicacion` sobre
   `titulo`, `cuerpo`, `etiquetas` (unidas por un espacio), `enlace` e `imagen_url`. Con hallazgos: estado
   `BloqueadaPorFiltro` y `hallazgos_filtro` = los hallazgos. Sin hallazgos: `hallazgos_filtro = null`.
9. Si `estado->exigeAprobacion()` y falta `hash_aprobado` o `aprobada_por` → `estado`, «Sin aprobación no se
   programa ni se publica.».
10. Si el estado es `Programada` y el canal (`Canal::query()->whereKey($canal_id)->value('tipo')`) es `manual` →
    `estado`, «Un canal manual no se programa: se publica a mano.».
11. Si cambió `estado` y el nuevo es `Aprobada` o `Programada`, y existe otra variante (id distinto) con la misma
    `pieza_id`, `canal_id` e `idioma` en `Aprobada`, `Programada`, `Publicando`, `Publicada` o `Incierta` →
    `estado`, «Ya hay una variante de esta pieza aprobada, enviada o en duda en este canal e idioma.» (§8.2: sin
    duplicados).

En `deleting`: si `estado->fueEnviada()` o tiene envíos → `ContenidoInvalido('Una variante con envíos registrados no se borra.', 'estado')`.

**`app/Models/Envio.php`** (`const UPDATED_AT = null`; `fillable`: todas las columnas menos `id` y `created_at`;
casts: `resultado` → `ResultadoDeEnvio`; `variante_id`, `canal_id`, `aprobada_por`, `registrado_por` y
`codigo_http` → `integer`; `aprobada_en` → `datetime`). En `updating` y en `deleting` lanza `new RegistroInmutable()`.
Relaciones `variante()` y `canal()`. Método estático:

```php
public static function registrar(Variante $variante, ResultadoDeEnvio $resultado, ?int $codigoHttp = null, ?string $idExterno = null, ?string $urlExterna = null, ?string $detalle = null, ?User $registradoPor = null): self
```

Copia `canal_id`, `aprobada_por`, `aprobada_en` y `hash_aprobado` (en `hash_contenido`) desde la variante. El
detalle pasa por `Redactor::limpiar($detalle, Redactor::secretosConocidos(Canal::find($variante->canal_id)))`.

### Contrato de publicadores (nuevos, `app/Services/Publicacion/`)

- `PublicadorDeCanal.php`, la interfaz:

  ```php
  public function tipo(): TipoDeCanal;
  /** @return list<string> problemas en palabras de César; vacío si se puede publicar */
  public function validar(Variante $variante): array;
  public function publicar(Variante $variante, Canal $canal): ResultadoDePublicacion;
  ```

- `ResultadoDePublicacion.php`: `final readonly class`, constructor
  `(ResultadoDeEnvio $resultado, ?int $codigoHttp = null, ?string $idExterno = null, ?string $urlExterna = null, ?string $detalle = null)`.
  Constructores estáticos `publicada(?int $codigo, ?string $id, ?string $url)`, `fallida(?int $codigo, string $detalle)`,
  `incierta(?int $codigo, string $detalle)` y `reintentable(?int $codigo, string $detalle)`.
- `RegistroDePublicadores.php`: `final class`, constructor `(?array $publicadores = null)` (`list<PublicadorDeCanal>|null`).
  Con `null` usa `self::porOmision()`, que en esta tarea devuelve `[]`. Las Tareas 4 y 5 le agregan los reales.
  Métodos: `tiene(TipoDeCanal $tipo): bool`; `para(TipoDeCanal $tipo): PublicadorDeCanal`, que lanza
  `DomainException('El canal no tiene publicador.')` si falta; y `problemasDe(Variante $variante, TipoDeCanal $tipo): array`,
  que devuelve `[]` si no hay publicador. **No se registra en ningún service provider**: el contenedor lo construye
  con el `null` por omisión.
- `ColaDePublicacion.php`: `final class`, constructor `(private RegistroDePublicadores $publicadores)`. Cada método
  carga `canal` con `loadMissing` y devuelve la variante con `refresh()`. Las violaciones lanzan `ContenidoInvalido`
  con el campo indicado:
  - `marcarLista(Variante $v): Variante`. Solo desde `Borrador`, `BloqueadaPorFiltro`, `Fallida` o `Vencida` (si no,
    `estado`, «Solo un borrador, una variante bloqueada, fallida o vencida pasa a lista.»). Problemas: si el canal es
    `Manual`, que falte `titulo` («El foro necesita un título.»); si no, `problemasDe`. Si hay problemas →
    `cuerpo`, con los problemas unidos por un espacio. Pone `intentos = 0`, `contenedor_externo`, `id_externo` y
    `url_externa` en `null`, y estado `Lista`. El filtro lo corre el modelo.
  - `aprobar(Variante $v, User $u): Variante`. Solo desde `Lista` (`estado`, «Solo se aprueba una variante lista.»).
    Estado `Aprobada`, `hash_aprobado = hashDeContenido()`, `aprobada_por`, `aprobada_en = now()`,
    `contenedor_externo = null`. Guarda, y **después** registra
    `activity()->causedBy($u)->performedOn($v)->withProperties(['variante' => $v->id, 'hash' => $hash])->log('aprobación de variante')`.
  - `rechazar(Variante $v, User $u): Variante`. Desde `Lista`, `Aprobada` o `Programada` → `Borrador`, sin
    aprobación y sin `programada_para`. Actividad «rechazo de variante».
  - `programar(Variante $v, ?CarbonInterface $cuando = null): Variante`. Solo desde `Aprobada`. Con canal `Manual`
    o sin publicador registrado → `estado`, «Este canal se publica a mano.». Con canal inactivo → `estado`, «El canal
    está inactivo.». Si pasa: `programada_para = $cuando ?? now()` y estado `Programada`. **No encola nada**: lo hace
    el despachador (Tarea 3).
  - `marcarPublicadaAMano(Variante $v, User $u, string $url): Variante`. Canal `Manual` y estado `Aprobada` (si no,
    `estado`, «Solo una variante aprobada de un canal manual se marca como publicada a mano.»). Si
    `UrlPublica::valida($url, $canal->host_publico)` falla → `url`, «La dirección debe ser https y del sitio del
    canal.». Registra `Envio::registrar($v, ResultadoDeEnvio::AMano, urlExterna: $url, registradoPor: $u)`, luego
    estado `Publicada` y `url_externa = $url`. Actividad «publicación a mano».
  - `resolverIncierta(Variante $v, User $u, ?string $url): Variante`. Solo desde `Incierta`.
    - Con `$url`: si no es válida para `$canal->tipo->hostPublico()` (o para `host_publico` en un canal manual) →
      `url`, con el mismo mensaje. Si es válida: registro `ResueltaPublicada` y estado `Publicada` con `url_externa`.
    - Con `$url` `null`: registro `ResueltaNoPublicada` **antes** de quitar la aprobación, y luego estado `Lista`
      sin aprobación (vuelve a pedir el clic).
    - Actividad «resolución de variante en duda».

### Dobles de prueba y fábricas

- `tests/Dobles/PublicadorFalso.php` (`namespace Tests\Dobles`): implementa `PublicadorDeCanal`. Constructor
  `(private TipoDeCanal $tipo, private ResultadoDePublicacion|Throwable|null $respuesta = null, private array $problemas = [])`.
  Tiene `public int $llamadas = 0`. `validar` devuelve `$problemas`. `publicar` suma una llamada, lanza `$respuesta`
  si es `Throwable`, y si no la devuelve, o devuelve
  `ResultadoDePublicacion::publicada(201, 'falso-'.$variante->id, 'https://dev.to/falso/'.$variante->id)`.
- `tests/Dobles/FabricaDePublicacion.php` (`namespace Tests\Dobles`), con dos métodos estáticos:
  - `aprobada(array $atributos = [], ?Canal $canal = null): Variante` crea una variante con
    `Variante::factory()->for($canal ?? Canal::factory()->create(), 'canal')->create($atributos)` y la lleva por el
    camino real: `marcarLista` y luego `aprobar` con un `User::factory()->create()`.
  - `programada(array $atributos = [], ?Canal $canal = null, ?CarbonInterface $cuando = null): Variante` hace
    `programar(self::aprobada(...), $cuando)`.
- `database/factories/CanalFactory.php`. Por omisión: `slug` `'canal-'.fake()->unique()->numberBetween(1, 999999)`,
  `tipo` `Devto`, `nombre` `'dev.to'`, `activo` `true`, `tope_diario` `3`; el resto `null`. Estados:
  - `linkedin()` → `tipo` `Linkedin`, `nombre` `'LinkedIn'`, `autor_ref` `'abcDEF123'`.
  - `instagram()` → `tipo` `Instagram`, `nombre` `'Instagram'`, `autor_ref` `'17841400000000001'`.
  - `manual(?string $host)` → `tipo` `Manual`, `nombre` `'Foro'`, `host_publico` `$host`.
- `database/factories/PiezaFactory.php`: `titulo` `'Lanzamiento '.fake()->unique()->numerify('v#.#.#')`,
  `origen_tipo` `Manual`.
- `database/factories/VarianteFactory.php`. Por omisión: `pieza_id` `Pieza::factory()`, `canal_id`
  `Canal::factory()`, `idioma` `'es'`, `titulo` `'Versión 2 del gestor de casos'`, `cuerpo` `'Publiqué la versión 2
  con búsqueda por etiquetas y exportación a Markdown.'`, `etiquetas` `['laravel', 'php']`, `enlace`
  `'https://cesarbugueno.dev/bitacora/version-2'`, `imagen_url` `null`, `estado` `Borrador`. Estado
  `conAprobacion(EstadoDeVariante $estado)` → ese estado, `aprobada_por` `User::factory()`, `aprobada_en` `now()`,
  `hash_aprobado` `str_repeat('a', 64)`.

### Candado de esquema

`tests/Feature/EsquemaDiagramaTest.php`, **sumando** a lo que haya:

```php
// en ESQUEMA
'canales' => ['id', 'slug', 'tipo', 'nombre', 'activo', 'autor_ref', 'host_publico', 'tope_diario', 'token_acceso', 'token_vence_en'],
'piezas' => ['id', 'titulo', 'origen_tipo', 'origen_id', 'notas'],
'variantes' => ['id', 'pieza_id', 'canal_id', 'idioma', 'titulo', 'cuerpo', 'etiquetas', 'enlace', 'imagen_url', 'estado', 'hallazgos_filtro', 'hash_aprobado', 'aprobada_por', 'aprobada_en', 'programada_para', 'intentos', 'contenedor_externo', 'id_externo', 'url_externa'],
'envios' => ['id', 'variante_id', 'canal_id', 'resultado', 'aprobada_por', 'aprobada_en', 'hash_contenido', 'registrado_por', 'codigo_http', 'id_externo', 'url_externa', 'detalle'],
// en LLAVES_FORANEAS
'variantes.pieza_id' => 'piezas',
'variantes.canal_id' => 'canales',
'variantes.aprobada_por' => 'users',
'envios.variante_id' => 'variantes',
'envios.canal_id' => 'canales',
'envios.aprobada_por' => 'users',
'envios.registrado_por' => 'users',
// en CLAVES_UNICAS
['canales', 'slug'],
```

Pruebas de aceptación (archivos nuevos, tal cual):

`tests/Feature/Publicacion/CanalYPiezaTest.php`

```php
<?php

use App\Models\Canal;
use App\Models\Pieza;
use App\Models\Proyecto;
use App\Models\Variante;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Publicacion\OrigenDePieza;
use App\Support\Publicacion\TipoDeCanal;
use App\Support\Publicacion\TokenIlegible;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

it('guarda el token cifrado, lo oculta al serializar y lo lee igual', function () {
    $secreto = 'SECRETO-FALSO-DE-PRUEBA-LINKEDIN';
    $canal = Canal::factory()->linkedin()->create(['token_acceso' => $secreto]);

    expect(DB::table('canales')->where('id', $canal->id)->value('token_acceso'))->not->toContain($secreto)
        ->and($canal->fresh()->token_acceso)->toBe($secreto)
        ->and($canal->fresh()->toArray())->not->toHaveKey('token_acceso')
        ->and($canal->fresh()->toJson())->not->toContain($secreto);
});

it('un token escrito en claro por fuera del modelo falla cerrado', function () {
    $canal = Canal::factory()->linkedin()->create();
    DB::table('canales')->where('id', $canal->id)->update(['token_acceso' => 'SECRETO-FALSO-EN-CLARO']);

    expect(fn () => $canal->fresh()->token_acceso)->toThrow(TokenIlegible::class);
});

it('solo LinkedIn e Instagram guardan token', function () {
    expect(fn () => Canal::factory()->create(['tipo' => TipoDeCanal::Devto, 'token_acceso' => 'SECRETO-FALSO-DE-PRUEBA']))
        ->toThrow(ContenidoInvalido::class);
    expect(Canal::count())->toBe(0);
});

it('un canal manual exige el host donde se publica', function () {
    expect(fn () => Canal::factory()->manual(null)->create())->toThrow(ContenidoInvalido::class)
        ->and(fn () => Canal::factory()->manual('https://reddit.com')->create())->toThrow(ContenidoInvalido::class);

    expect(Canal::factory()->manual('WWW.Reddit.com')->create()->host_publico)->toBe('www.reddit.com')
        ->and(Canal::factory()->create(['host_publico' => 'www.reddit.com'])->host_publico)->toBeNull();
});

it('el tope diario va de 1 a 3', function (int $tope) {
    expect(fn () => Canal::factory()->create(['tope_diario' => $tope]))->toThrow(ContenidoInvalido::class);
})->with([0, 4, -1]);

it('valida el slug y el identificador de autor según el tipo', function () {
    expect(fn () => Canal::factory()->create(['slug' => 'Con Espacio']))->toThrow(ContenidoInvalido::class)
        ->and(fn () => Canal::factory()->linkedin()->create(['autor_ref' => 'urn:li:person:abc']))->toThrow(ContenidoInvalido::class)
        ->and(fn () => Canal::factory()->instagram()->create(['autor_ref' => 'abc']))->toThrow(ContenidoInvalido::class);

    expect(Canal::factory()->instagram()->create(['autor_ref' => '17841400000000009'])->autor_ref)->toBe('17841400000000009');
});

it('una pieza necesita título y un origen que exista', function () {
    expect(fn () => Pieza::factory()->create(['titulo' => '  ']))->toThrow(ContenidoInvalido::class)
        ->and(fn () => Pieza::factory()->create(['origen_tipo' => OrigenDePieza::Proyecto, 'origen_id' => 999999]))->toThrow(ContenidoInvalido::class);

    $proyecto = Proyecto::factory()->create();

    expect(Pieza::factory()->create(['origen_tipo' => OrigenDePieza::Proyecto, 'origen_id' => $proyecto->id])->fresh()->origen_id)->toBe($proyecto->id)
        ->and(Pieza::factory()->create(['origen_tipo' => OrigenDePieza::Manual, 'origen_id' => 5])->fresh()->origen_id)->toBeNull();
});

it('una pieza con variantes no se borra', function () {
    $variante = Variante::factory()->create();
    $pieza = Pieza::findOrFail($variante->pieza_id);

    expect(fn () => $pieza->delete())->toThrow(ContenidoInvalido::class);
    expect(Pieza::whereKey($pieza->id)->exists())->toBeTrue();
});
```

`tests/Feature/Publicacion/VarianteTest.php`

```php
<?php

use App\Models\User;
use App\Models\Variante;
use App\Services\Publicacion\ColaDePublicacion;
use App\Services\Publicacion\RegistroDePublicadores;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Publicacion\EstadoDeVariante;
use App\Support\Publicacion\TipoDeCanal;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Dobles\FabricaDePublicacion;
use Tests\Dobles\PublicadorFalso;

uses(RefreshDatabase::class);

beforeEach(function () {
    app()->instance(RegistroDePublicadores::class, new RegistroDePublicadores([new PublicadorFalso(TipoDeCanal::Devto)]));
});

it('normaliza título, texto y etiquetas', function () {
    $variante = Variante::factory()->create(['titulo' => '  Título  ', 'cuerpo' => '  Texto  ', 'etiquetas' => [' laravel ', 'laravel', '']]);

    expect($variante->fresh()->titulo)->toBe('Título')
        ->and($variante->fresh()->cuerpo)->toBe('Texto')
        ->and($variante->fresh()->etiquetas)->toBe(['laravel']);
});

it('rechaza enlaces que no son https de un sitio permitido', function (string $enlace) {
    expect(fn () => Variante::factory()->create(['enlace' => $enlace]))->toThrow(ContenidoInvalido::class);
    expect(Variante::count())->toBe(0);
})->with([
    'javascript' => ['javascript:alert(1)'],
    'http' => ['http://cesarbugueno.dev/x'],
    'metadatos de la nube' => ['https://169.254.169.254/latest/meta-data'],
    'host ajeno' => ['https://evil.example/x'],
    'host parecido' => ['https://cesarbugueno.dev.evil.example/x'],
    'credenciales en la url' => ['https://usuario:clave@cesarbugueno.dev/x'],
    'con espacio' => ['https://cesarbugueno.dev/a b'],
]);

it('la imagen debe ser un JPEG https del dominio declarado', function () {
    config(['publicacion.hosts_de_imagen' => ['img.cesarbugueno.dev']]);

    expect(fn () => Variante::factory()->create(['imagen_url' => 'https://img.cesarbugueno.dev/a.png']))->toThrow(ContenidoInvalido::class)
        ->and(fn () => Variante::factory()->create(['imagen_url' => 'https://otro.dev/a.jpg']))->toThrow(ContenidoInvalido::class);

    expect(Variante::factory()->create(['imagen_url' => 'https://img.cesarbugueno.dev/tarjetas/v2.jpg'])->imagen_url)
        ->toBe('https://img.cesarbugueno.dev/tarjetas/v2.jpg');
});

it('al pasar a lista corre el filtro, un hallazgo bloquea y no se puede aprobar', function () {
    $variante = app(ColaDePublicacion::class)->marcarLista(
        Variante::factory()->create(['cuerpo' => 'Hecho para la Municipalidad de Graneros, contacto ana@ejemplo.cl'])
    );

    expect($variante->estado)->toBe(EstadoDeVariante::BloqueadaPorFiltro)
        ->and($variante->hallazgos_filtro)->toContain(['regla' => 'graneros', 'campo' => 'cuerpo'])
        ->and($variante->hallazgos_filtro)->toContain(['regla' => 'correo', 'campo' => 'cuerpo']);

    expect(fn () => app(ColaDePublicacion::class)->aprobar($variante, User::factory()->create()))->toThrow(ContenidoInvalido::class);
    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::BloqueadaPorFiltro);
});

it('sin aprobación no se llega a aprobada, programada ni enviada', function (EstadoDeVariante $estado) {
    expect(fn () => Variante::factory()->create(['estado' => $estado]))->toThrow(ContenidoInvalido::class);

    $lista = app(ColaDePublicacion::class)->marcarLista(Variante::factory()->create());

    expect(fn () => $lista->update(['estado' => $estado]))->toThrow(ContenidoInvalido::class);
    expect($lista->fresh()->estado)->toBe(EstadoDeVariante::Lista);
})->with([
    EstadoDeVariante::Aprobada, EstadoDeVariante::Programada, EstadoDeVariante::Publicando,
    EstadoDeVariante::Publicada, EstadoDeVariante::Incierta,
]);

it('aprobar congela un hash y editar después devuelve a lista sin aprobación', function () {
    $variante = FabricaDePublicacion::aprobada();

    expect($variante->estado)->toBe(EstadoDeVariante::Aprobada)
        ->and($variante->hash_aprobado)->toBe($variante->hashDeContenido())
        ->and($variante->aprobada_por)->not->toBeNull();

    $variante->update(['cuerpo' => 'Texto cambiado después de aprobar.']);
    $variante->refresh();

    expect($variante->estado)->toBe(EstadoDeVariante::Lista)
        ->and($variante->hash_aprobado)->toBeNull()
        ->and($variante->aprobada_por)->toBeNull()
        ->and($variante->aprobada_en)->toBeNull();
});

it('el hash cambia con cualquier campo que se publica', function (string $campo, mixed $valor) {
    $variante = Variante::factory()->create();
    $antes = $variante->hashDeContenido();

    $variante->{$campo} = $valor;

    expect($variante->hashDeContenido())->not->toBe($antes);
})->with([
    ['titulo', 'Otro título'],
    ['cuerpo', 'Otro texto'],
    ['etiquetas', ['otra']],
    ['enlace', 'https://cesarbugueno.dev/otra'],
    ['idioma', 'en'],
]);

it('una variante enviada o en duda no se edita ni se borra', function (EstadoDeVariante $estado) {
    $variante = Variante::factory()->conAprobacion($estado)->create();

    expect(fn () => $variante->update(['cuerpo' => 'Edición tardía']))->toThrow(ContenidoInvalido::class);
    expect(fn () => $variante->fresh()->delete())->toThrow(ContenidoInvalido::class);
    expect($variante->fresh()->cuerpo)->not->toBe('Edición tardía');
})->with([EstadoDeVariante::Publicando, EstadoDeVariante::Publicada, EstadoDeVariante::Incierta]);

it('no se aprueba otra variante de la misma pieza, canal e idioma mientras una esté aprobada, enviada o en duda', function (EstadoDeVariante $estado) {
    $otra = Variante::factory()->conAprobacion($estado)->create();
    $cola = app(ColaDePublicacion::class);

    $nueva = $cola->marcarLista(Variante::factory()->create([
        'pieza_id' => $otra->pieza_id, 'canal_id' => $otra->canal_id, 'idioma' => $otra->idioma,
    ]));

    expect(fn () => $cola->aprobar($nueva, User::factory()->create()))->toThrow(ContenidoInvalido::class);
    expect($nueva->fresh()->estado)->toBe(EstadoDeVariante::Lista);

    $otroIdioma = $cola->marcarLista(Variante::factory()->create([
        'pieza_id' => $otra->pieza_id, 'canal_id' => $otra->canal_id, 'idioma' => $otra->idioma === 'es' ? 'en' : 'es',
    ]));

    expect($cola->aprobar($otroIdioma, User::factory()->create())->estado)->toBe(EstadoDeVariante::Aprobada);
})->with([EstadoDeVariante::Aprobada, EstadoDeVariante::Publicando, EstadoDeVariante::Publicada, EstadoDeVariante::Incierta]);
```

`tests/Feature/Publicacion/ColaDePublicacionTest.php`

```php
<?php

use App\Models\Canal;
use App\Models\Envio;
use App\Models\User;
use App\Models\Variante;
use App\Services\Publicacion\ColaDePublicacion;
use App\Services\Publicacion\RegistroDePublicadores;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Publicacion\EstadoDeVariante;
use App\Support\Publicacion\ResultadoDeEnvio;
use App\Support\Publicacion\TipoDeCanal;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;
use Tests\Dobles\FabricaDePublicacion;
use Tests\Dobles\PublicadorFalso;

uses(RefreshDatabase::class);

beforeEach(function () {
    app()->instance(RegistroDePublicadores::class, new RegistroDePublicadores([new PublicadorFalso(TipoDeCanal::Devto)]));
});

it('aprobar registra quién aprobó y deja rastro sin el texto', function () {
    $usuario = User::factory()->create();
    $cola = app(ColaDePublicacion::class);

    $variante = $cola->aprobar($cola->marcarLista(Variante::factory()->create(['cuerpo' => 'Texto único 7781'])), $usuario);

    expect($variante->aprobada_por)->toBe($usuario->id)
        ->and($variante->aprobada_en)->not->toBeNull();

    $actividad = Activity::query()->where('description', 'aprobación de variante')->sole();
    expect($actividad->causer_id)->toEqual($usuario->id)
        ->and(json_encode($actividad->properties))->not->toContain('Texto único 7781');
});

it('solo se aprueba una variante lista', function () {
    expect(fn () => app(ColaDePublicacion::class)->aprobar(Variante::factory()->create(), User::factory()->create()))
        ->toThrow(ContenidoInvalido::class);
});

it('marcar lista aplica las reglas del publicador del canal', function () {
    app()->instance(RegistroDePublicadores::class, new RegistroDePublicadores([
        new PublicadorFalso(TipoDeCanal::Devto, problemas: ['dev.to admite hasta 4 etiquetas.']),
    ]));
    $variante = Variante::factory()->create();

    expect(fn () => app(ColaDePublicacion::class)->marcarLista($variante))
        ->toThrow(ContenidoInvalido::class, 'dev.to admite hasta 4 etiquetas.');
    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Borrador);
});

it('rechazar devuelve a borrador y quita la aprobación', function () {
    $variante = app(ColaDePublicacion::class)->rechazar(FabricaDePublicacion::aprobada(), User::factory()->create());

    expect($variante->estado)->toBe(EstadoDeVariante::Borrador)
        ->and($variante->hash_aprobado)->toBeNull();
});

it('programar exige aprobación, canal activo y que el canal tenga publicador', function () {
    $cola = app(ColaDePublicacion::class);

    expect(fn () => $cola->programar($cola->marcarLista(Variante::factory()->create())))->toThrow(ContenidoInvalido::class)
        ->and(fn () => $cola->programar(FabricaDePublicacion::aprobada(canal: Canal::factory()->create(['activo' => false]))))->toThrow(ContenidoInvalido::class)
        ->and(fn () => $cola->programar(FabricaDePublicacion::aprobada(canal: Canal::factory()->manual('www.reddit.com')->create())))->toThrow(ContenidoInvalido::class);

    $this->travelTo('2026-12-02 10:00:00');
    $programada = $cola->programar(FabricaDePublicacion::aprobada(), now()->addHour());

    expect($programada->estado)->toBe(EstadoDeVariante::Programada)
        ->and($programada->programada_para->format('Y-m-d H:i'))->toBe('2026-12-02 11:00');
});

it('un canal manual se marca publicado a mano solo con una URL https de su host', function () {
    $usuario = User::factory()->create();
    $variante = FabricaDePublicacion::aprobada(canal: Canal::factory()->manual('www.reddit.com')->create());
    $cola = app(ColaDePublicacion::class);

    foreach (['javascript:alert(1)', 'http://www.reddit.com/r/laravel/1', 'https://evil.example/r/1', 'https://www.reddit.com.evil.example/x', "https://www.reddit.com/r/x\n"] as $mala) {
        expect(fn () => $cola->marcarPublicadaAMano($variante->fresh(), $usuario, $mala))->toThrow(ContenidoInvalido::class);
    }
    expect(Envio::count())->toBe(0);

    $publicada = $cola->marcarPublicadaAMano($variante->fresh(), $usuario, 'https://www.reddit.com/r/laravel/comments/abc/mi_post/');
    $envio = Envio::sole();

    expect($publicada->estado)->toBe(EstadoDeVariante::Publicada)
        ->and($publicada->url_externa)->toBe('https://www.reddit.com/r/laravel/comments/abc/mi_post/')
        ->and($envio->resultado)->toBe(ResultadoDeEnvio::AMano)
        ->and($envio->registrado_por)->toBe($usuario->id)
        ->and($envio->hash_contenido)->toBe($variante->hash_aprobado)
        ->and($envio->aprobada_por)->toBe($variante->aprobada_por);
});

it('el registro de envíos no se modifica ni se borra', function () {
    $variante = FabricaDePublicacion::aprobada(canal: Canal::factory()->manual('news.ycombinator.com')->create());
    app(ColaDePublicacion::class)->marcarPublicadaAMano($variante, User::factory()->create(), 'https://news.ycombinator.com/item?id=1');
    $envio = Envio::sole();

    expect(fn () => $envio->update(['detalle' => 'cambiado']))->toThrow(LogicException::class)
        ->and(fn () => $envio->delete())->toThrow(LogicException::class);
    expect(Envio::sole()->detalle)->toBeNull();
});

it('el detalle del registro nunca guarda secretos', function () {
    $secreto = 'SECRETO-FALSO-DE-PRUEBA-DEVTO';
    config(['publicacion.devto.clave' => $secreto]);
    $variante = FabricaDePublicacion::aprobada();

    $envio = Envio::registrar($variante, ResultadoDeEnvio::Fallida, 401, detalle: "api-key {$secreto} inválida; Authorization: Bearer {$secreto}; access_token={$secreto}");

    expect($envio->fresh()->detalle)->not->toContain($secreto)->toContain('[oculto]');
});

it('resolver una variante en duda: con URL queda publicada, sin URL vuelve a lista sin aprobación', function () {
    $usuario = User::factory()->create();
    $cola = app(ColaDePublicacion::class);

    $salio = Variante::factory()->conAprobacion(EstadoDeVariante::Incierta)->create();
    expect(fn () => $cola->resolverIncierta($salio, $usuario, 'https://evil.example/x'))->toThrow(ContenidoInvalido::class);
    $resuelta = $cola->resolverIncierta($salio->fresh(), $usuario, 'https://dev.to/cesar/version-2-1abc');

    expect($resuelta->estado)->toBe(EstadoDeVariante::Publicada)
        ->and(Envio::where('variante_id', $salio->id)->sole()->resultado)->toBe(ResultadoDeEnvio::ResueltaPublicada);

    $noSalio = Variante::factory()->conAprobacion(EstadoDeVariante::Incierta)->create();
    $vuelta = $cola->resolverIncierta($noSalio, $usuario, null);

    expect($vuelta->estado)->toBe(EstadoDeVariante::Lista)
        ->and($vuelta->hash_aprobado)->toBeNull()
        ->and(Envio::where('variante_id', $noSalio->id)->sole()->resultado)->toBe(ResultadoDeEnvio::ResueltaNoPublicada);
});
```

Rojo (pruebas escritas, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion/CanalYPiezaTest.php tests/Feature/Publicacion/VarianteTest.php tests/Feature/Publicacion/ColaDePublicacionTest.php tests/Feature/EsquemaDiagramaTest.php`
→ falla.

Verde: el mismo comando → en verde.

Commit: las cuatro migraciones, los modelos, el soporte nuevo, `app/Services/Publicacion/` (interfaz, resultado,
registro, cola), las tres fábricas, `tests/Dobles/`, las tres pruebas nuevas y `EsquemaDiagramaTest.php`. Mensaje:
«Agrega canales, piezas, variantes y el registro de envíos con aprobación obligatoria» (cuerpo: aprobar congela un
hash; editar devuelve a lista; sin duplicados mientras haya una variante en duda; el registro no se modifica).

## Tarea 3: Job que publica una variante aprobada y despachador

**`app/Jobs/PublicarVariante.php`**: `final class PublicarVariante implements ShouldQueue`, usa
`Illuminate\Foundation\Queue\Queueable`. Constructor `(public readonly int $varianteId)`: **solo el id**. Tiene
`public int $tries = 1`, porque los reintentos los decide el job y no la cola.
`handle(RegistroDePublicadores $publicadores, FiltroDePublicacion $filtro): void`, en este orden:

1. Dentro de `DB::transaction`, toma `Variante::query()->with('canal')->lockForUpdate()->find($id)`.
   - Si no existe, si su estado no es `Programada` o si `programada_para > now()`, **termina sin hacer nada** (es
     idempotente).
   - Si `programada_para < now()->subHours(config('publicacion.tolerancia_atraso_horas'))`: registra `Vencida`, deja
     la variante en `Vencida` y termina.
   - Si el canal está inactivo o `! $publicadores->tiene($tipo)`: registra `Fallida` (detalle «El canal está inactivo
     o no tiene publicador.»), deja la variante en `Fallida` y termina.
   - Si `hash_aprobado !== hashDeContenido()` o `aprobada_por === null`: registra `SinAprobacionValida` y después
     deja la variante en `Lista` sin aprobación. El filtro lo corre el modelo. Termina.
   - Corre `$filtro->revisar(...)` sobre los mismos campos que el modelo. Con hallazgos: registra
     `BloqueadaPorFiltro`, deja la variante en `BloqueadaPorFiltro` con `hallazgos_filtro` y termina.
   - Tope diario: si los envíos del canal con resultado `Publicada`, `AMano` o `ResueltaPublicada` y
     `created_at >= now()->startOfDay()` llegan a `canal->tope_diario`, pone
     `programada_para = now()->addDay()->setTime(9, 0)`, **no registra envío** y termina.
   - Si nada de lo anterior aplica: estado `Publicando` e `intentos + 1`, y se guarda. El intento queda escrito antes
     de llamar a la API (§8.2).
2. Fuera de la transacción: `$resultado = $publicadores->para($tipo)->publicar($variante, $canal)`.
   - Un `CredencialAusente`, `TokenIlegible` o `DomainException` se convierte en `ResultadoDePublicacion::fallida(null, <mensaje fijo de la excepción>)`.
   - Cualquier otro `Throwable` se convierte en `ResultadoDePublicacion::incierta(null, 'Error inesperado del publicador: '.class_basename($e))`,
     **sin** el mensaje de la excepción.
3. Registra `Envio::registrar($variante, $resultado->resultado, $resultado->codigoHttp, $resultado->idExterno, $resultado->urlExterna, $resultado->detalle)`
   y aplica el resultado:
   - `Publicada` → estado `Publicada`, `id_externo` y `url_externa`.
   - `Fallida` → `Fallida`.
   - `Incierta` → `Incierta`, **sin reintento**.
   - `Reintentable` con `intentos < config('publicacion.reintentos_maximos')` → `Programada` con
     `programada_para = now()->addSeconds(60 * 2 ** ($intentos - 1))`.
   - `Reintentable` con `intentos` igual o mayor al tope → se registra además una fila `Fallida` (detalle «Se agotaron
     los reintentos.») y la variante pasa a `Fallida`.

**`app/Console/Commands/PublicacionDespachar.php`** (`publicacion:despachar`, descripción «Encola las variantes
programadas y marca en duda las que quedaron publicando»):

- Toda variante `Publicando` con `updated_at < now()->subMinutes(config('publicacion.publicando_atascada_minutos'))`
  registra `Incierta` (detalle «Sin respuesta registrada: el proceso se cortó.») y pasa a `Incierta`.
- Toda variante `Programada` con `programada_para <= now()` se encola con `PublicarVariante::dispatch($id)`.
- Devuelve `self::SUCCESS`.

`routes/console.php`: agregar al final
`Schedule::command('publicacion:despachar')->everyMinute()->withoutOverlapping();`, con un comentario de una línea
que diga que publica solo lo que César aprobó.

Pruebas de aceptación (archivo nuevo, tal cual):

`tests/Feature/Publicacion/PublicarVarianteTest.php`

```php
<?php

use App\Jobs\PublicarVariante;
use App\Models\Canal;
use App\Models\Envio;
use App\Models\Variante;
use App\Services\Publicacion\RegistroDePublicadores;
use App\Services\Publicacion\ResultadoDePublicacion;
use App\Support\Publicacion\CredencialAusente;
use App\Support\Publicacion\EstadoDeVariante;
use App\Support\Publicacion\ResultadoDeEnvio;
use App\Support\Publicacion\TipoDeCanal;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;
use Tests\Dobles\FabricaDePublicacion;
use Tests\Dobles\PublicadorFalso;

uses(RefreshDatabase::class);

function falsoDevtoEnElRegistro(ResultadoDePublicacion|Throwable|null $respuesta = null): PublicadorFalso
{
    $falso = new PublicadorFalso(TipoDeCanal::Devto, $respuesta);
    app()->instance(RegistroDePublicadores::class, new RegistroDePublicadores([$falso]));

    return $falso;
}

beforeEach(fn () => $this->travelTo('2026-12-02 10:00:00'));

it('publica una variante programada y lo registra con el hash aprobado', function () {
    $falso = falsoDevtoEnElRegistro();
    $variante = FabricaDePublicacion::programada();

    PublicarVariante::dispatchSync($variante->id);

    $variante->refresh();
    $envio = Envio::sole();
    expect($falso->llamadas)->toBe(1)
        ->and($variante->estado)->toBe(EstadoDeVariante::Publicada)
        ->and($variante->id_externo)->toBe('falso-'.$variante->id)
        ->and($envio->resultado)->toBe(ResultadoDeEnvio::Publicada)
        ->and($envio->hash_contenido)->toBe($variante->hash_aprobado)
        ->and($envio->aprobada_por)->toBe($variante->aprobada_por)
        ->and($envio->canal_id)->toBe($variante->canal_id);
});

it('una variante aprobada pero no programada no se publica', function () {
    $falso = falsoDevtoEnElRegistro();

    PublicarVariante::dispatchSync(FabricaDePublicacion::aprobada()->id);

    expect($falso->llamadas)->toBe(0)->and(Envio::count())->toBe(0);
});

it('si el contenido cambió por fuera del modelo después de aprobar, no publica y vuelve a lista', function () {
    $falso = falsoDevtoEnElRegistro();
    $variante = FabricaDePublicacion::programada();
    DB::table('variantes')->where('id', $variante->id)->update(['cuerpo' => 'Texto colado sin aprobación']);

    PublicarVariante::dispatchSync($variante->id);

    expect($falso->llamadas)->toBe(0)
        ->and($variante->fresh()->estado)->toBe(EstadoDeVariante::Lista)
        ->and($variante->fresh()->hash_aprobado)->toBeNull()
        ->and(Envio::sole()->resultado)->toBe(ResultadoDeEnvio::SinAprobacionValida);
});

it('el filtro corre otra vez justo antes de publicar', function () {
    $falso = falsoDevtoEnElRegistro();
    $variante = FabricaDePublicacion::programada(['cuerpo' => 'Proyecto hecho con AcmeCorp como cliente.']);
    config(['publicacion.vetados' => ['AcmeCorp']]);

    PublicarVariante::dispatchSync($variante->id);

    expect($falso->llamadas)->toBe(0)
        ->and($variante->fresh()->estado)->toBe(EstadoDeVariante::BloqueadaPorFiltro)
        ->and($variante->fresh()->hallazgos_filtro)->toBe([['regla' => 'vetado', 'campo' => 'cuerpo']])
        ->and(Envio::sole()->resultado)->toBe(ResultadoDeEnvio::BloqueadaPorFiltro);
});

it('una respuesta incierta no se reintenta nunca sola', function () {
    $falso = falsoDevtoEnElRegistro(ResultadoDePublicacion::incierta(null, 'Sin respuesta de la plataforma.'));
    $variante = FabricaDePublicacion::programada();

    PublicarVariante::dispatchSync($variante->id);
    PublicarVariante::dispatchSync($variante->id);
    $this->artisan('publicacion:despachar')->assertSuccessful();
    $this->travel(2)->days();
    $this->artisan('publicacion:despachar')->assertSuccessful();

    expect($falso->llamadas)->toBe(1)
        ->and($variante->fresh()->estado)->toBe(EstadoDeVariante::Incierta)
        ->and(Envio::where('resultado', ResultadoDeEnvio::Incierta)->count())->toBe(1);
});

it('una excepción inesperada cuenta como incierta y su mensaje no llega al registro', function () {
    falsoDevtoEnElRegistro(new RuntimeException('SECRETO-FALSO-EN-EXCEPCION'));
    $variante = FabricaDePublicacion::programada();

    PublicarVariante::dispatchSync($variante->id);

    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Incierta)
        ->and(Envio::sole()->detalle)->not->toContain('SECRETO-FALSO-EN-EXCEPCION');
});

it('una credencial ausente es un fallo definitivo, no una duda', function () {
    falsoDevtoEnElRegistro(new CredencialAusente('devto'));
    $variante = FabricaDePublicacion::programada();

    PublicarVariante::dispatchSync($variante->id);

    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Fallida)
        ->and(Envio::sole()->resultado)->toBe(ResultadoDeEnvio::Fallida);
});

it('un 429 se reintenta con espera creciente y a la tercera queda fallida', function () {
    $falso = falsoDevtoEnElRegistro(ResultadoDePublicacion::reintentable(429, 'Demasiadas solicitudes.'));
    $variante = FabricaDePublicacion::programada();

    PublicarVariante::dispatchSync($variante->id);
    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Programada)
        ->and($variante->fresh()->programada_para->format('H:i:s'))->toBe('10:01:00')
        ->and($variante->fresh()->intentos)->toBe(1);

    $this->travelTo('2026-12-02 10:01:00');
    PublicarVariante::dispatchSync($variante->id);
    expect($variante->fresh()->programada_para->format('H:i:s'))->toBe('10:03:00');

    $this->travelTo('2026-12-02 10:03:00');
    PublicarVariante::dispatchSync($variante->id);

    expect($falso->llamadas)->toBe(3)
        ->and($variante->fresh()->estado)->toBe(EstadoDeVariante::Fallida)
        ->and(Envio::where('resultado', ResultadoDeEnvio::Reintentable)->count())->toBe(3)
        ->and(Envio::where('resultado', ResultadoDeEnvio::Fallida)->count())->toBe(1);
});

it('respeta el tope diario del canal y deja el resto para mañana a las 9', function () {
    $falso = falsoDevtoEnElRegistro();
    $canal = Canal::factory()->create(['tope_diario' => 2]);
    $variantes = collect(range(1, 3))->map(fn (): Variante => FabricaDePublicacion::programada(canal: $canal));

    $variantes->each(fn (Variante $v) => PublicarVariante::dispatchSync($v->id));

    expect($falso->llamadas)->toBe(2)
        ->and($variantes[2]->fresh()->estado)->toBe(EstadoDeVariante::Programada)
        ->and($variantes[2]->fresh()->programada_para->format('Y-m-d H:i'))->toBe('2026-12-03 09:00');
});

it('si la hora programada pasó hace más de 6 horas queda vencida; con menos, publica', function () {
    $falso = falsoDevtoEnElRegistro();
    $vieja = FabricaDePublicacion::programada(cuando: now()->subHours(7));
    $atrasada = FabricaDePublicacion::programada(cuando: now()->subHours(5));

    PublicarVariante::dispatchSync($vieja->id);
    PublicarVariante::dispatchSync($atrasada->id);

    expect($falso->llamadas)->toBe(1)
        ->and($vieja->fresh()->estado)->toBe(EstadoDeVariante::Vencida)
        ->and(Envio::where('variante_id', $vieja->id)->sole()->resultado)->toBe(ResultadoDeEnvio::Vencida)
        ->and($atrasada->fresh()->estado)->toBe(EstadoDeVariante::Publicada);
});

it('un canal desactivado después de programar no publica', function () {
    $falso = falsoDevtoEnElRegistro();
    $variante = FabricaDePublicacion::programada();
    Canal::findOrFail($variante->canal_id)->update(['activo' => false]);

    PublicarVariante::dispatchSync($variante->id);

    expect($falso->llamadas)->toBe(0)
        ->and($variante->fresh()->estado)->toBe(EstadoDeVariante::Fallida);
});

it('el despachador encola lo que está en hora y marca en duda lo que quedó publicando', function () {
    Queue::fake();
    falsoDevtoEnElRegistro();
    $enHora = FabricaDePublicacion::programada();
    $despues = FabricaDePublicacion::programada(cuando: now()->addHour());
    $atascada = Variante::factory()->conAprobacion(EstadoDeVariante::Publicando)->create();
    DB::table('variantes')->where('id', $atascada->id)->update(['updated_at' => now()->subMinutes(20)]);

    $this->artisan('publicacion:despachar')->assertSuccessful();

    Queue::assertPushed(PublicarVariante::class, 1);
    Queue::assertPushed(PublicarVariante::class, fn (PublicarVariante $job): bool => $job->varianteId === $enHora->id);
    expect($atascada->fresh()->estado)->toBe(EstadoDeVariante::Incierta)
        ->and(Envio::where('variante_id', $atascada->id)->sole()->resultado)->toBe(ResultadoDeEnvio::Incierta)
        ->and($despues->fresh()->estado)->toBe(EstadoDeVariante::Programada);
});

it('el job solo lleva el id: ningún secreto viaja por la cola', function () {
    $parametros = collect((new ReflectionClass(PublicarVariante::class))->getConstructor()?->getParameters() ?? [])
        ->map(fn (ReflectionParameter $p): string => $p->getName())
        ->all();

    expect($parametros)->toBe(['varianteId'])
        ->and(is_subclass_of(PublicarVariante::class, ShouldQueue::class))->toBeTrue();
});

it('el despachador corre cada minuto', function () {
    $eventos = collect(app(Schedule::class)->events())
        ->filter(fn ($evento): bool => str_contains((string) $evento->command, 'publicacion:despachar'));

    expect($eventos)->toHaveCount(1)
        ->and($eventos->first()->expression)->toBe('* * * * *');
});
```

Nota para el constructor: en la prueba del 429, los tres intentos registran `Reintentable` y el tercero suma además
la fila `Fallida` de «Se agotaron los reintentos». Por eso se esperan 3 y 1.

Rojo (prueba escrita, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion/PublicarVarianteTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/RetencionDeDatosTest.php`
→ en verde.

Commit: `app/Jobs/PublicarVariante.php`, `app/Console/Commands/PublicacionDespachar.php`, `routes/console.php` y la
prueba. Mensaje: «Agrega el job que publica solo variantes aprobadas y el despachador por minuto» (cuerpo: un
resultado incierto no se reintenta; el filtro y el hash se revisan otra vez antes de llamar a la API; tope diario).

## Tarea 4: Adaptador dev.to y base HTTP común

**`app/Services/Publicacion/PublicadorHttp.php`**: `abstract class PublicadorHttp implements PublicadorDeCanal`.

- `protected function cliente(): PendingRequest` → `Http::withoutRedirecting()->timeout(20)->connectTimeout(5)`.
  **Sin `retry()`**.
- `protected function enviar(Closure $peticion, Closure $extraer, array $secretos): ResultadoDePublicacion`.
  `$peticion` recibe el cliente y devuelve un `Response`; `$extraer` recibe el `Response` y devuelve
  `array{0: ?string, 1: ?string}` (id, url).
  - Ante `ConnectionException` → `incierta(null, 'Sin respuesta de la plataforma: no se sabe si salió.')`.
  - 2xx → `publicada($status, ...$extraer($r))`.
  - 429 → `reintentable`.
  - Otro 4xx → `fallida`.
  - 3xx o 5xx → `incierta`.
  - El detalle sale del primer texto que exista entre `error.message`, `error` (si es cadena) y `message` del JSON;
    si no hay, `'HTTP '.$status`. Siempre pasa por `Redactor::limpiar($detalle, $secretos)`.
- Las URLs de cada adaptador son **constantes de la clase**, nunca configuración ni datos de la variante (SSRF).

**`app/Services/Publicacion/PublicadorDevto.php`**: `final class PublicadorDevto extends PublicadorHttp`, con
`const URL = 'https://dev.to/api/articles'`.

- `tipo()` → `Devto`.
- `validar` devuelve una lista con estos problemas, según apliquen:
  - sin `titulo` → «dev.to necesita un título.»;
  - más de 4 etiquetas → «dev.to admite hasta 4 etiquetas.».
- `publicar`:
  - Si `config('publicacion.devto.clave')` es `null` o `''` → `throw new CredencialAusente('devto')` antes de
    enviar nada.
  - Envía `POST self::URL` con las cabeceras `api-key: <clave de dev.to cargada por César>` y
    `Accept: application/vnd.forem.api-v1+json` (`->withHeaders([...])->accept(...)`), y el cuerpo JSON
    `{"article": {"title", "body_markdown": cuerpo, "published": true, "tags": implode(',', etiquetas), "canonical_url": enlace}}`.
    `canonical_url` se omite si `enlace` es `null`.
  - Del JSON de respuesta extrae `id` (como cadena) y `url` si existen. La doc muestra la respuesta 201 vacía: que
    falten no la vuelve incierta.
- `RegistroDePublicadores::porOmision()` → `[app(PublicadorDevto::class)]`.

Pruebas de aceptación (archivo nuevo, tal cual). Las respuestas son grabadas a mano desde
https://developers.forem.com/api/v1:

`tests/Feature/Publicacion/PublicadorDevtoTest.php`

```php
<?php

use App\Jobs\PublicarVariante;
use App\Models\Canal;
use App\Models\Envio;
use App\Models\Variante;
use App\Services\Publicacion\PublicadorDevto;
use App\Services\Publicacion\RegistroDePublicadores;
use App\Support\Publicacion\CredencialAusente;
use App\Support\Publicacion\EstadoDeVariante;
use App\Support\Publicacion\ResultadoDeEnvio;
use App\Support\Publicacion\TipoDeCanal;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\Dobles\FabricaDePublicacion;

uses(RefreshDatabase::class);

beforeEach(function () {
    Http::preventStrayRequests();
    config(['publicacion.devto.clave' => 'SECRETO-FALSO-DE-PRUEBA-DEVTO']);
    $this->travelTo('2026-12-02 10:00:00');
});

function varianteParaDevto(array $atributos = []): Variante
{
    return Variante::factory()->conAprobacion(EstadoDeVariante::Publicando)->create($atributos);
}

function publicarEnDevto(Variante $variante): App\Services\Publicacion\ResultadoDePublicacion
{
    return app(PublicadorDevto::class)->publicar($variante, Canal::findOrFail($variante->canal_id));
}

it('envía el artículo a dev.to con la clave en la cabecera y el contenido aprobado', function () {
    Http::fake(['dev.to/*' => Http::response(['id' => 1234567, 'url' => 'https://dev.to/cesar/version-2-abcd'], 201)]);
    $variante = varianteParaDevto();

    $resultado = publicarEnDevto($variante);

    expect($resultado->resultado)->toBe(ResultadoDeEnvio::Publicada)
        ->and($resultado->idExterno)->toBe('1234567')
        ->and($resultado->urlExterna)->toBe('https://dev.to/cesar/version-2-abcd');
    Http::assertSentCount(1);
    Http::assertSent(fn (Request $r): bool => $r->method() === 'POST'
        && $r->url() === 'https://dev.to/api/articles'
        && $r->header('api-key') === ['SECRETO-FALSO-DE-PRUEBA-DEVTO']
        && $r->header('Accept') === ['application/vnd.forem.api-v1+json']
        && $r['article']['title'] === 'Versión 2 del gestor de casos'
        && $r['article']['body_markdown'] === $variante->cuerpo
        && $r['article']['published'] === true
        && $r['article']['tags'] === 'laravel,php'
        && $r['article']['canonical_url'] === 'https://cesarbugueno.dev/bitacora/version-2');
});

it('una respuesta 201 sin cuerpo sigue siendo publicada', function () {
    Http::fake(['dev.to/*' => Http::response('', 201)]);

    $resultado = publicarEnDevto(varianteParaDevto());

    expect($resultado->resultado)->toBe(ResultadoDeEnvio::Publicada)
        ->and($resultado->idExterno)->toBeNull();
});

it('clasifica la respuesta sin reintentar por su cuenta', function (int $status, ResultadoDeEnvio $esperado) {
    Http::fake(['dev.to/*' => Http::response(['error' => 'algo pasó', 'status' => $status], $status)]);

    expect(publicarEnDevto(varianteParaDevto())->resultado)->toBe($esperado);
    Http::assertSentCount(1);
})->with([
    [422, ResultadoDeEnvio::Fallida],
    [401, ResultadoDeEnvio::Fallida],
    [429, ResultadoDeEnvio::Reintentable],
    [500, ResultadoDeEnvio::Incierta],
    [503, ResultadoDeEnvio::Incierta],
]);

it('un corte de conexión deja la publicación en duda', function () {
    Http::fake(['dev.to/*' => Http::failedConnection()]);

    expect(publicarEnDevto(varianteParaDevto())->resultado)->toBe(ResultadoDeEnvio::Incierta);
});

it('no sigue redirecciones: solo habla con dev.to', function () {
    Http::fake(['dev.to/*' => Http::response('', 302, ['Location' => 'http://169.254.169.254/latest/meta-data'])]);

    expect(publicarEnDevto(varianteParaDevto())->resultado)->toBe(ResultadoDeEnvio::Incierta);
    Http::assertSentCount(1);
    Http::assertSent(fn (Request $r): bool => str_starts_with($r->url(), 'https://dev.to/'));
});

it('la clave no aparece en el detalle aunque la plataforma la repita', function () {
    Http::fake(['dev.to/*' => Http::response(['error' => 'invalid api-key SECRETO-FALSO-DE-PRUEBA-DEVTO', 'status' => 401], 401)]);

    $resultado = publicarEnDevto(varianteParaDevto());

    expect($resultado->detalle)->not->toContain('SECRETO-FALSO-DE-PRUEBA-DEVTO');
});

it('sin clave no envía nada', function (?string $clave) {
    Http::fake();
    config(['publicacion.devto.clave' => $clave]);

    expect(fn () => publicarEnDevto(varianteParaDevto()))->toThrow(CredencialAusente::class);
    Http::assertNothingSent();
})->with(['nula' => [null], 'vacía' => ['']]);

it('valida título y etiquetas antes de pasar a lista', function () {
    $publicador = app(PublicadorDevto::class);

    expect($publicador->validar(Variante::factory()->make(['titulo' => null])))->toContain('dev.to necesita un título.')
        ->and($publicador->validar(Variante::factory()->make(['etiquetas' => ['a', 'b', 'c', 'd', 'e']])))->toContain('dev.to admite hasta 4 etiquetas.')
        ->and($publicador->validar(Variante::factory()->make()))->toBe([]);
});

it('viene registrado por omisión', function () {
    $registro = app(RegistroDePublicadores::class);

    expect($registro->tiene(TipoDeCanal::Devto))->toBeTrue()
        ->and($registro->para(TipoDeCanal::Devto))->toBeInstanceOf(PublicadorDevto::class);
});

it('de punta a punta: el job publica en dev.to y el registro no guarda la clave', function () {
    Http::fake(['dev.to/*' => Http::response(['id' => 99, 'url' => 'https://dev.to/cesar/x-1'], 201)]);
    $variante = FabricaDePublicacion::programada();

    PublicarVariante::dispatchSync($variante->id);

    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Publicada)
        ->and(Envio::sole()->url_externa)->toBe('https://dev.to/cesar/x-1')
        ->and(json_encode(Envio::sole()->toArray()))->not->toContain('SECRETO-FALSO-DE-PRUEBA-DEVTO');
});
```

`Variante::factory()->make()` no guarda nada, así que no dispara `saving`: el `titulo` `null` llega tal cual a
`validar`.

Rojo (prueba escrita, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion/PublicadorDevtoTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion`
→ en verde.

Commit: `PublicadorHttp.php`, `PublicadorDevto.php`, `RegistroDePublicadores.php` y la prueba. Mensaje: «Agrega el
publicador de dev.to con host fijo, sin redirecciones ni reintentos automáticos».

## Tarea 5: Adaptadores LinkedIn e Instagram y carga segura de tokens

**`app/Services/Publicacion/PublicadorLinkedin.php`** (`extends PublicadorHttp`,
`const URL = 'https://api.linkedin.com/rest/posts'`):

- `validar` (carga `canal` con `loadMissing`): sin `autor_ref` en el canal → «Falta el identificador de persona del
  canal LinkedIn.».
- `publicar`:
  - Token `null` → `CredencialAusente('linkedin')`. Leer el token puede lanzar `TokenIlegible`: se deja subir.
  - Envía `POST self::URL` con `withToken(<token de LinkedIn guardado cifrado>)` y las cabeceras
    `Linkedin-Version: config('publicacion.linkedin.version')` y `X-Restli-Protocol-Version: 2.0.0`. Cuerpo JSON:
    `author` `'urn:li:person:'.$canal->autor_ref`, `commentary` (el `cuerpo` escapado), `visibility` `'PUBLIC'`,
    `distribution` `['feedDistribution' => 'MAIN_FEED', 'targetEntities' => [], 'thirdPartyDistributionChannels' => []]`,
    `lifecycleState` `'PUBLISHED'` e `isReshareDisabledByAuthor` `false`.
  - Si hay `enlace`, agrega `content.article` con `source` = enlace y `title` = `titulo ?? pieza.titulo`. La Posts
    API no lee la vista previa del enlace: el título va explícito.
  - Escape «little text»: `preg_replace('/([\\\\|{}@\[\]()<>#*_~])/', '\\\\$1', $texto)` en una sola pasada
    (https://learn.microsoft.com/en-us/linkedin/marketing/community-management/shares/little-text-format).
  - El id sale de la cabecera `x-restli-id` (puede faltar → `null`). La URL queda `null`.

**`app/Services/Publicacion/PublicadorInstagram.php`** (`extends PublicadorHttp`,
`const BASE = 'https://graph.facebook.com/'`):

- `validar`:
  - sin `imagen_url` → «Instagram exige una imagen JPEG.»;
  - leyenda de más de 2200 caracteres (`mb_strlen`) → «La leyenda de Instagram va hasta 2200 caracteres.»;
  - más de 30 hashtags (`/#[\p{L}\p{N}_]+/u`) en la leyenda → «Instagram admite hasta 30 hashtags.».
- Leyenda: el `cuerpo`, y si hay etiquetas, `"\n\n"` seguido de cada etiqueta con `#` delante, separadas por un
  espacio.
- `publicar`:
  - Token `null` → `CredencialAusente('instagram')`. Sin `autor_ref` → la misma excepción.
  - Base: `self::BASE.config('publicacion.instagram.version').'/'.$canal->autor_ref`. El token va en el **cuerpo**
    del formulario (`asForm()`, campo `access_token`), **nunca en la URL**.
  - Si `contenedor_externo` está vacío: `POST {base}/media` con `image_url` y `caption`.
    - Si no es 2xx, devuelve el resultado clasificado y no publica.
    - Si es 2xx, guarda `id` en `contenedor_externo` con `forceFill([...])->save()` antes del paso siguiente.
  - `POST {base}/media_publish` con `creation_id` = `contenedor_externo`, **una vez**. El id del medio queda en
    `idExterno`; la URL queda `null` (el permalink pide otra llamada: fuera de alcance).
  - **El servidor nunca descarga `imagen_url`**: la descarga Meta.
- `RegistroDePublicadores::porOmision()` → `[app(PublicadorDevto::class), app(PublicadorLinkedin::class), app(PublicadorInstagram::class)]`.

**`app/Console/Commands/PublicacionCargarToken.php`**
(`publicacion:cargar-token {canal : slug del canal} {--vence= : fecha AAAA-MM-DD}`). Busca el canal por `slug`; si no
existe → error «No existe el canal {$slug}.» y `self::FAILURE`. Si `! $canal->tipo->usaToken()` → error «Este canal
no usa token.» y `FAILURE`. Pide `$this->secret('Token de acceso (no se muestra)')`; vacío → error «No se cargó
ningún token.» y `FAILURE`. Guarda `token_acceso` y `token_vence_en` (si viene `--vence`, con
`Carbon::createFromFormat('Y-m-d', ..., config('app.timezone'))->endOfDay()`). Registra
`activity()->performedOn($canal)->withProperties(['canal' => $canal->slug])->log('carga de token de canal')`.
Imprime «Token guardado para el canal {$slug}.» y devuelve `SUCCESS`. **Nunca** imprime ni registra el token.

Pruebas de aceptación (archivos nuevos, tal cual). Las respuestas son grabadas a mano desde las docs citadas en el
anexo §2:

`tests/Feature/Publicacion/PublicadorLinkedinTest.php`

```php
<?php

use App\Models\Canal;
use App\Models\Variante;
use App\Services\Publicacion\PublicadorLinkedin;
use App\Services\Publicacion\ResultadoDePublicacion;
use App\Support\Publicacion\CredencialAusente;
use App\Support\Publicacion\EstadoDeVariante;
use App\Support\Publicacion\ResultadoDeEnvio;
use App\Support\Publicacion\TokenIlegible;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

beforeEach(fn () => Http::preventStrayRequests());

function varianteParaLinkedin(array $atributos = [], array $canal = []): Variante
{
    $canalLinkedin = Canal::factory()->linkedin()->create($canal + ['token_acceso' => 'SECRETO-FALSO-DE-PRUEBA-LINKEDIN']);

    return Variante::factory()->conAprobacion(EstadoDeVariante::Publicando)->for($canalLinkedin, 'canal')->create($atributos);
}

function publicarEnLinkedin(Variante $variante): ResultadoDePublicacion
{
    return app(PublicadorLinkedin::class)->publicar($variante, Canal::findOrFail($variante->canal_id));
}

it('publica en /rest/posts con el token, la versión y el texto escapado', function () {
    Http::fake(['api.linkedin.com/*' => Http::response('', 201, ['x-restli-id' => 'urn:li:share:7000000000000000000'])]);
    $variante = varianteParaLinkedin(['cuerpo' => 'Hola (v2) #Laravel @x *y* [a] {b} <c> | ~ _ \\ fin']);

    $resultado = publicarEnLinkedin($variante);

    expect($resultado->resultado)->toBe(ResultadoDeEnvio::Publicada)
        ->and($resultado->idExterno)->toBe('urn:li:share:7000000000000000000');
    Http::assertSentCount(1);
    Http::assertSent(fn (Request $r): bool => $r->method() === 'POST'
        && $r->url() === 'https://api.linkedin.com/rest/posts'
        && $r->header('Authorization') === ['Bearer '.'SECRETO-FALSO-DE-PRUEBA-LINKEDIN']
        && $r->header('Linkedin-Version') === ['202611']
        && $r->header('X-Restli-Protocol-Version') === ['2.0.0']
        && $r['author'] === 'urn:li:person:abcDEF123'
        && $r['commentary'] === 'Hola \\(v2\\) \\#Laravel \\@x \\*y\\* \\[a\\] \\{b\\} \\<c\\> \\| \\~ \\_ \\\\ fin'
        && $r['visibility'] === 'PUBLIC'
        && $r['distribution']['feedDistribution'] === 'MAIN_FEED'
        && $r['lifecycleState'] === 'PUBLISHED'
        && $r['content']['article']['source'] === 'https://cesarbugueno.dev/bitacora/version-2'
        && $r['content']['article']['title'] === 'Versión 2 del gestor de casos');
});

it('sin enlace no manda artículo y la versión sale de la configuración', function () {
    config(['publicacion.linkedin.version' => '202612']);
    Http::fake(['api.linkedin.com/*' => Http::response('', 201)]);

    $resultado = publicarEnLinkedin(varianteParaLinkedin(['enlace' => null]));

    expect($resultado->resultado)->toBe(ResultadoDeEnvio::Publicada)->and($resultado->idExterno)->toBeNull();
    Http::assertSent(fn (Request $r): bool => ! isset($r['content']) && $r->header('Linkedin-Version') === ['202612']);
});

it('sin token no envía nada y un token ilegible tampoco', function () {
    Http::fake();

    expect(fn () => publicarEnLinkedin(varianteParaLinkedin(canal: ['token_acceso' => null])))->toThrow(CredencialAusente::class);

    $variante = varianteParaLinkedin();
    DB::table('canales')->where('id', $variante->canal_id)->update(['token_acceso' => 'SECRETO-FALSO-EN-CLARO']);
    expect(fn () => publicarEnLinkedin($variante))->toThrow(TokenIlegible::class);

    Http::assertNothingSent();
});

it('un 401 que repite el token es fallida y el detalle no lo trae', function () {
    Http::fake(['api.linkedin.com/*' => Http::response(['message' => 'Invalid access token SECRETO-FALSO-DE-PRUEBA-LINKEDIN', 'status' => 401], 401)]);

    $resultado = publicarEnLinkedin(varianteParaLinkedin());

    expect($resultado->resultado)->toBe(ResultadoDeEnvio::Fallida)
        ->and($resultado->detalle)->not->toContain('SECRETO-FALSO-DE-PRUEBA-LINKEDIN');
});

it('un corte deja la publicación en duda', function () {
    Http::fake(['api.linkedin.com/*' => Http::failedConnection()]);

    expect(publicarEnLinkedin(varianteParaLinkedin())->resultado)->toBe(ResultadoDeEnvio::Incierta);
});

it('pide el identificador de persona antes de pasar a lista', function () {
    $variante = varianteParaLinkedin(canal: ['autor_ref' => null]);

    expect(app(PublicadorLinkedin::class)->validar($variante))->toContain('Falta el identificador de persona del canal LinkedIn.');
});
```

`tests/Feature/Publicacion/PublicadorInstagramTest.php`

```php
<?php

use App\Models\Canal;
use App\Models\Variante;
use App\Services\Publicacion\PublicadorInstagram;
use App\Services\Publicacion\ResultadoDePublicacion;
use App\Support\Publicacion\EstadoDeVariante;
use App\Support\Publicacion\ResultadoDeEnvio;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

beforeEach(function () {
    Http::preventStrayRequests();
    config(['publicacion.hosts_de_imagen' => ['img.cesarbugueno.dev']]);
});

function varianteParaInstagram(array $atributos = []): Variante
{
    $canal = Canal::factory()->instagram()->create(['token_acceso' => 'SECRETO-FALSO-DE-PRUEBA-INSTAGRAM']);

    return Variante::factory()->conAprobacion(EstadoDeVariante::Publicando)->for($canal, 'canal')
        ->create($atributos + ['imagen_url' => 'https://img.cesarbugueno.dev/tarjetas/v2.jpg']);
}

function publicarEnInstagram(Variante $variante): ResultadoDePublicacion
{
    return app(PublicadorInstagram::class)->publicar($variante, Canal::findOrFail($variante->canal_id));
}

const BASE_IG_PRUEBA = 'https://graph.facebook.com/v27.0/17841400000000001';

it('crea el contenedor, lo guarda y publica una sola vez, con el token fuera de la URL', function () {
    Http::fake([
        BASE_IG_PRUEBA.'/media' => Http::response(['id' => '1790000000000001'], 200),
        BASE_IG_PRUEBA.'/media_publish' => Http::response(['id' => '1790000000000999'], 200),
    ]);
    $variante = varianteParaInstagram();

    $resultado = publicarEnInstagram($variante);

    expect($resultado->resultado)->toBe(ResultadoDeEnvio::Publicada)
        ->and($resultado->idExterno)->toBe('1790000000000999')
        ->and($variante->fresh()->contenedor_externo)->toBe('1790000000000001');
    Http::assertSentCount(2);
    Http::assertSent(fn (Request $r): bool => $r->url() === BASE_IG_PRUEBA.'/media'
        && $r['image_url'] === 'https://img.cesarbugueno.dev/tarjetas/v2.jpg'
        && $r['caption'] === $variante->cuerpo."\n\n#laravel #php"
        && $r['access_token'] === 'SECRETO-FALSO-DE-PRUEBA-INSTAGRAM');
    Http::assertSent(fn (Request $r): bool => $r->url() === BASE_IG_PRUEBA.'/media_publish'
        && $r['creation_id'] === '1790000000000001');
    Http::assertNotSent(fn (Request $r): bool => str_contains($r->url(), 'SECRETO-FALSO') || str_contains($r->url(), 'img.cesarbugueno.dev'));
});

it('si el contenedor falla no publica', function () {
    Http::fake([BASE_IG_PRUEBA.'/media' => Http::response(['error' => ['message' => 'Invalid parameter', 'code' => 100]], 400)]);

    expect(publicarEnInstagram(varianteParaInstagram())->resultado)->toBe(ResultadoDeEnvio::Fallida);
    Http::assertSentCount(1);
});

it('reutiliza un contenedor ya creado', function () {
    Http::fake([BASE_IG_PRUEBA.'/media_publish' => Http::response(['id' => '1790000000000777'], 200)]);

    $resultado = publicarEnInstagram(varianteParaInstagram(['contenedor_externo' => '1790000000000001']));

    expect($resultado->idExterno)->toBe('1790000000000777');
    Http::assertSentCount(1);
});

it('un corte al publicar deja la duda y conserva el contenedor', function () {
    Http::fake([
        BASE_IG_PRUEBA.'/media' => Http::response(['id' => '1790000000000001'], 200),
        BASE_IG_PRUEBA.'/media_publish' => Http::failedConnection(),
    ]);
    $variante = varianteParaInstagram();

    expect(publicarEnInstagram($variante)->resultado)->toBe(ResultadoDeEnvio::Incierta)
        ->and($variante->fresh()->contenedor_externo)->toBe('1790000000000001');
});

it('el detalle de un error no trae el token', function () {
    Http::fake([BASE_IG_PRUEBA.'/media' => Http::response(['error' => ['message' => 'Invalid OAuth access token SECRETO-FALSO-DE-PRUEBA-INSTAGRAM', 'code' => 190]], 400)]);

    expect(publicarEnInstagram(varianteParaInstagram())->detalle)->not->toContain('SECRETO-FALSO-DE-PRUEBA-INSTAGRAM');
});

it('valida imagen, largo de la leyenda y hashtags', function () {
    $publicador = app(PublicadorInstagram::class);

    expect($publicador->validar(Variante::factory()->make(['imagen_url' => null])))->toContain('Instagram exige una imagen JPEG.')
        ->and($publicador->validar(Variante::factory()->make(['imagen_url' => 'https://img.cesarbugueno.dev/a.jpg', 'cuerpo' => str_repeat('a', 2201)])))->toContain('La leyenda de Instagram va hasta 2200 caracteres.')
        ->and($publicador->validar(Variante::factory()->make(['imagen_url' => 'https://img.cesarbugueno.dev/a.jpg', 'etiquetas' => array_map(fn (int $i): string => "tag{$i}", range(1, 31))])))->toContain('Instagram admite hasta 30 hashtags.');
});
```

`tests/Feature/Publicacion/CargarTokenTest.php`

```php
<?php

use App\Models\Canal;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

it('carga el token cifrado sin mostrarlo ni registrarlo', function () {
    $canal = Canal::factory()->linkedin()->create(['slug' => 'linkedin']);

    $this->artisan('publicacion:cargar-token', ['canal' => 'linkedin', '--vence' => '2027-01-30'])
        ->expectsQuestion('Token de acceso (no se muestra)', 'SECRETO-FALSO-DE-PRUEBA-LINKEDIN')
        ->expectsOutput('Token guardado para el canal linkedin.')
        ->doesntExpectOutputToContain('SECRETO-FALSO-DE-PRUEBA-LINKEDIN')
        ->assertSuccessful();

    expect($canal->fresh()->token_acceso)->toBe('SECRETO-FALSO-DE-PRUEBA-LINKEDIN')
        ->and($canal->fresh()->token_vence_en->format('Y-m-d'))->toBe('2027-01-30')
        ->and(json_encode(Activity::query()->where('description', 'carga de token de canal')->sole()->properties))
        ->not->toContain('SECRETO-FALSO');
});

it('rechaza un canal sin token, uno inexistente y un token vacío', function () {
    Canal::factory()->create(['slug' => 'devto']);
    $instagram = Canal::factory()->instagram()->create(['slug' => 'instagram']);

    $this->artisan('publicacion:cargar-token', ['canal' => 'devto'])->assertFailed();
    $this->artisan('publicacion:cargar-token', ['canal' => 'no-existe'])->assertFailed();
    $this->artisan('publicacion:cargar-token', ['canal' => 'instagram'])
        ->expectsQuestion('Token de acceso (no se muestra)', '')
        ->assertFailed();

    expect($instagram->fresh()->token_acceso)->toBeNull();
});
```

Si `$this->secret()` de Laravel 13 no responde a `expectsQuestion` en la versión instalada (mirar
`vendor/laravel/framework/src/Illuminate/Testing/PendingCommand.php:104`), se ajusta **solo** cómo se pide el valor
(sigue oculto) y se anota en el reporte. Las aserciones no cambian.

Rojo (pruebas escritas, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion/PublicadorLinkedinTest.php tests/Feature/Publicacion/PublicadorInstagramTest.php tests/Feature/Publicacion/CargarTokenTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion`
→ en verde.

Commit: los dos publicadores, `RegistroDePublicadores.php`, el comando y las tres pruebas. Mensaje: «Agrega los
publicadores de LinkedIn e Instagram y la carga oculta de tokens» (cuerpo: el token de Instagram viaja en el cuerpo
y no en la URL; media_publish se llama una vez por contenedor; Hashnode queda manual).

## Tarea 6: Pantallas mínimas (cola, canales, piezas, registro) con policies y permisos

Todas las clases de recurso llevan en el docblock, como primera línea: «PENDIENTE DE DISEÑO APROBADO: mínimo
funcional; César revisa en la parada antes de integrar.». **Nada de diseño propio**: sin vistas Blade nuevas, sin CSS,
sin `style=`, sin colores hexadecimales ni fuentes. Solo componentes de Filament y sus colores semánticos
(`success`, `danger`, `warning`, `gray`), que toman la paleta Hefesto del panel (`var(--hf-*)`). Grupo de navegación
«Publicación».

**Policies** (nuevas, forma de `ProyectoPolicy`, una línea `return $authUser->can('…');` por método):

- `CanalPolicy`, `PiezaPolicy` y `VariantePolicy`: `viewAny`, `view`, `create`, `update`, `delete` y `deleteAny`, con
  `*_canal`, `*_pieza` y `*_variante`.
- `VariantePolicy` agrega `aprobar(AuthUser $authUser, Variante $variante): bool` → `can('aprobar_variante')`.
- `EnvioPolicy`: solo `viewAny` → `view_any_envio` y `view` → `view_envio`.
- Ninguna mira el estado del registro: las reglas viven en el modelo y en `ColaDePublicacion`.

`tests/Feature/PoliciesCubrenTodoTest.php:106`: **sumar 4** al número que tenga la línea en ese momento (7 → 11; o
10 → 14 si `instantanea-cv-hitos` ya está construido), sin tocar el mensaje.

`config/filament-shield.php`: en `custom_permissions` agregar `'aprobar_variante'` después de
`'access_panel_admin'`.

`database/seeders/RolesSeeder.php`: constantes `PERMISOS_DE_CANAL`, `PERMISOS_DE_PIEZA` y `PERMISOS_DE_VARIANTE` (seis
cada una, como `PERMISOS_DE_PROYECTO`) y `PERMISOS_DE_ENVIO = ['view_any_envio', 'view_envio']`, sumadas en el mismo
`array_merge`. **`aprobar_variante` no se le da a `administrator`**: aprobar es de César (`super_admin`, por el
`Gate::before` de Shield).

**Recursos** (patrón de `ProyectoResource`; las páginas de crear y editar envuelven el guardado con
`traducirErrores`):

- `CanalResource` (slug `canales`, `navigationSort` 40, icono `heroicon-o-megaphone`; páginas `ListCanales`,
  `CreateCanal` y `EditCanal`).
  - Formulario: `slug`, `tipo` (Select con los casos de `TipoDeCanal`), `nombre`, `activo` (Toggle), `autor_ref`
    (ayuda «LinkedIn: id de persona; Instagram: id de la cuenta profesional»), `host_publico` (ayuda «Solo canales
    manuales, p. ej. www.reddit.com») y `tope_diario` (numérico, 1 a 3).
  - **Sin campo de token.**
  - Tabla: `nombre`, `tipo`, `activo` (`IconColumn` booleano), «Token cargado» (`IconColumn` booleano con estado
    `fn (Canal $c): bool => $c->getRawOriginal('token_acceso') !== null`, **sin descifrar**) y `token_vence_en`.
- `PiezaResource` (slug `piezas`, `navigationSort` 20, icono `heroicon-o-light-bulb`; páginas `ListPiezas`,
  `CreatePieza` y `EditPieza`).
  - Formulario: `titulo`, `origen_tipo` (Select con `OrigenDePieza`), `origen_id` (numérico, opcional) y `notas`
    (Textarea).
  - Tabla: `titulo` y `origen_tipo`.
- `VarianteResource` (slug `variantes`, etiqueta «Cola de publicación», `modelLabel` «variante», `navigationSort` 30,
  icono `heroicon-o-queue-list`; páginas `ListVariantes`, `CreateVariante`, `EditVariante` y `ViewVariante`).
  - Formulario: `pieza_id` (`Select::make('pieza_id')->relationship('pieza', 'titulo')->required()`), `canal_id`
    (`relationship('canal', 'nombre')`), `idioma` (es/en), `titulo`, `cuerpo` (Textarea de 12 filas, ayuda
    «Markdown en dev.to y foros; texto plano en LinkedIn e Instagram»), `etiquetas` (TagsInput), `enlace` e
    `imagen_url` (TextInput `->url()`). Ningún campo de estado, aprobación ni registro.
  - Tabla con `->modifyQueryUsing(fn (Builder $q): Builder => $q->with(['pieza', 'canal']))`. Columnas `titulo`
    (o el comienzo del `cuerpo`), `pieza.titulo`, `canal.nombre`, `idioma`, `estado` (insignia) y
    `programada_para`.
  - `ViewVariante` muestra en un infolist (`TextEntry`) `titulo`, `cuerpo`, `enlace`, `etiquetas`, `estado` y
    `hallazgos_filtro`, para copiar el borrador de un canal manual.
  - `recordActions` (`Filament\Actions\Action`). Cada una llama a `ColaDePublicacion`; si el servicio lanza
    `ContenidoInvalido`, la acción lo atrapa y muestra
    `Notification::make()->danger()->title($e->getMessage())->send()`:

    | Acción | Visible cuando | Autoriza | Llama a |
    |---|---|---|---|
    | `marcarLista` | `Borrador`, `BloqueadaPorFiltro`, `Fallida`, `Vencida` | `update` | `marcarLista` |
    | `aprobar` (con confirmación) | `Lista` | `aprobar` | `aprobar($record, auth()->user())` |
    | `rechazar` (con confirmación) | `Lista`, `Aprobada`, `Programada` | `aprobar` | `rechazar` |
    | `programar` (formulario `DateTimePicker::make('cuando')`, opcional = ahora) | `Aprobada` y canal no manual | `aprobar` | `programar` |
    | `marcarPublicadaAMano` (formulario `TextInput::make('url')->required()->url()`) | `Aprobada` y canal manual | `aprobar` | `marcarPublicadaAMano` |
    | `resolverIncierta` (formulario `TextInput::make('url')->url()`, ayuda «Vacío si no salió») | `Incierta` | `aprobar` | `resolverIncierta` |

    Más `ViewAction`, y `EditAction` visible solo si el estado no `fueEnviada()`. Borrado en lote. Las condiciones
    `visible` que miran el tipo de canal usan `$record->canal`, que ya viene cargado por `modifyQueryUsing`
    (`preventLazyLoading`, `AppServiceProvider.php:290`).
- `EnvioResource` (slug `envios`, etiqueta «Registro de envíos», `navigationSort` 50, icono
  `heroicon-o-clipboard-document-list`). **Solo** página `ListEnvios`, sin acciones de cabecera, de fila ni en
  lote.
  - Tabla con `with(['canal'])`, orden por omisión `created_at` desc. Columnas `created_at`, `canal.nombre`,
    `variante_id`, `resultado` (insignia), `codigo_http`, `id_externo`, `url_externa` y `detalle`.
  - Filtros por `resultado` y por canal.

Prueba de aceptación (archivo nuevo, tal cual):

`tests/Feature/Publicacion/PanelDePublicacionTest.php`

```php
<?php

use App\Filament\Resources\CanalResource;
use App\Filament\Resources\CanalResource\Pages\EditCanal;
use App\Filament\Resources\EnvioResource;
use App\Filament\Resources\PiezaResource;
use App\Filament\Resources\VarianteResource;
use App\Filament\Resources\VarianteResource\Pages\CreateVariante;
use App\Filament\Resources\VarianteResource\Pages\EditVariante;
use App\Filament\Resources\VarianteResource\Pages\ListVariantes;
use App\Models\Canal;
use App\Models\Envio;
use App\Models\Pieza;
use App\Models\User;
use App\Models\Variante;
use App\Services\Publicacion\ColaDePublicacion;
use App\Support\Publicacion\EstadoDeVariante;
use Database\Seeders\RolesSeeder;
use Filament\Actions\Testing\TestAction;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;
use Tests\Dobles\FabricaDePublicacion;

uses(RefreshDatabase::class);

function usuarioDePublicacionCon(array $permisos): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return conAppDeAutenticacion($usuario);
}

it('sin permiso no entra a ninguna pantalla de publicación ni la ve en el menú', function (string $recurso) {
    $this->actingAs(usuarioDePublicacionCon([]));

    $this->get($recurso::getUrl('index'))->assertForbidden();
    expect($recurso::canViewAny())->toBeFalse();
})->with([CanalResource::class, PiezaResource::class, VarianteResource::class, EnvioResource::class]);

it('con permiso ve la cola con sus variantes', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante']));
    $variante = Variante::factory()->create(['titulo' => 'Variante visible en la cola']);

    $this->get(VarianteResource::getUrl('index'))->assertOk();
    Livewire::test(ListVariantes::class)->assertCanSeeTableRecords([$variante])->assertSee('Variante visible en la cola');
});

it('sin el permiso de aprobar no ve la acción y la variante sigue lista', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'update_variante']));
    $variante = app(ColaDePublicacion::class)->marcarLista(Variante::factory()->create());

    Livewire::test(ListVariantes::class)->assertActionHidden(TestAction::make('aprobar')->table($variante));
    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Lista);
});

it('con el permiso de aprobar, aprueba desde la cola y queda quién lo hizo', function () {
    $usuario = usuarioDePublicacionCon(['view_any_variante', 'aprobar_variante']);
    $this->actingAs($usuario);
    $variante = app(ColaDePublicacion::class)->marcarLista(Variante::factory()->create());

    Livewire::test(ListVariantes::class)->callAction(TestAction::make('aprobar')->table($variante));

    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Aprobada)
        ->and($variante->fresh()->aprobada_por)->toBe($usuario->id);
});

it('marca publicada a mano solo con una URL https del foro', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'aprobar_variante']));
    $variante = FabricaDePublicacion::aprobada(canal: Canal::factory()->manual('news.ycombinator.com')->create());

    Livewire::test(ListVariantes::class)
        ->callAction(TestAction::make('marcarPublicadaAMano')->table($variante), ['url' => 'javascript:alert(1)']);
    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Aprobada)->and(Envio::count())->toBe(0);

    Livewire::test(ListVariantes::class)
        ->callAction(TestAction::make('marcarPublicadaAMano')->table($variante), ['url' => 'https://news.ycombinator.com/item?id=42']);
    expect($variante->fresh()->estado)->toBe(EstadoDeVariante::Publicada)
        ->and(Envio::sole()->url_externa)->toBe('https://news.ycombinator.com/item?id=42');
});

it('la acción manual no aparece en un canal con API y programar no aparece en uno manual', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'aprobar_variante']));
    $conApi = FabricaDePublicacion::aprobada();
    $manual = FabricaDePublicacion::aprobada(canal: Canal::factory()->manual('www.reddit.com')->create());

    Livewire::test(ListVariantes::class)
        ->assertActionHidden(TestAction::make('marcarPublicadaAMano')->table($conApi))
        ->assertActionHidden(TestAction::make('programar')->table($manual));
});

it('el borrador de un canal manual se ve completo para copiarlo', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'view_variante']));
    $variante = Variante::factory()->for(Canal::factory()->manual('www.reddit.com')->create(), 'canal')->create([
        'titulo' => 'Mostré mi gestor de casos', 'cuerpo' => 'Texto para el foro.',
    ]);

    $this->get(VarianteResource::getUrl('view', ['record' => $variante]))
        ->assertOk()
        ->assertSee('Mostré mi gestor de casos')
        ->assertSee('Texto para el foro.')
        ->assertSee('https://cesarbugueno.dev/bitacora/version-2');
});

it('ver no autoriza a editar una variante', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'view_variante']));
    $variante = Variante::factory()->create();

    $this->get(VarianteResource::getUrl('edit', ['record' => $variante]))->assertForbidden();
});

it('crea una variante en borrador desde el formulario', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'create_variante']));
    $pieza = Pieza::factory()->create();
    $canal = Canal::factory()->create();

    Livewire::test(CreateVariante::class)
        ->fillForm([
            'pieza_id' => $pieza->id,
            'canal_id' => $canal->id,
            'idioma' => 'es',
            'titulo' => 'Nueva variante',
            'cuerpo' => 'Texto nuevo.',
            'etiquetas' => ['laravel'],
            'enlace' => 'https://cesarbugueno.dev/x',
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    expect(Variante::where('titulo', 'Nueva variante')->sole()->estado)->toBe(EstadoDeVariante::Borrador);
});

it('editar una variante publicada es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioDePublicacionCon(['view_any_variante', 'view_variante', 'update_variante']));
    $variante = Variante::factory()->conAprobacion(EstadoDeVariante::Publicada)->create();

    Livewire::test(EditVariante::class, ['record' => $variante->getRouteKey()])
        ->fillForm(['cuerpo' => 'Edición tardía'])
        ->call('save')
        ->assertHasFormErrors(['cuerpo']);

    expect($variante->fresh()->cuerpo)->not->toBe('Edición tardía');
});

it('el registro de envíos es de solo lectura', function () {
    expect(array_keys(EnvioResource::getPages()))->toBe(['index']);

    $this->actingAs(usuarioDePublicacionCon(['view_any_envio']));
    $this->get(EnvioResource::getUrl('index'))->assertOk();
});

it('ninguna pantalla muestra el token de un canal y editar el canal no lo borra', function () {
    $secreto = 'SECRETO-FALSO-DE-PRUEBA-PANEL';
    $this->actingAs(usuarioDePublicacionCon(['view_any_canal', 'view_canal', 'update_canal', 'view_any_envio']));
    $canal = Canal::factory()->linkedin()->create(['token_acceso' => $secreto]);

    $this->get(CanalResource::getUrl('index'))->assertOk()->assertDontSee($secreto);
    $this->get(CanalResource::getUrl('edit', ['record' => $canal]))->assertOk()->assertDontSee($secreto);
    $this->get(EnvioResource::getUrl('index'))->assertOk()->assertDontSee($secreto);

    Livewire::test(EditCanal::class, ['record' => $canal->getRouteKey()])
        ->fillForm(['nombre' => 'LinkedIn personal'])
        ->call('save')
        ->assertHasNoFormErrors();

    expect($canal->fresh()->token_acceso)->toBe($secreto)
        ->and($canal->fresh()->nombre)->toBe('LinkedIn personal');
});

it('las pantallas quedan marcadas pendientes de diseño y sin estilos propios', function (string $recurso) {
    $codigo = (string) file_get_contents((new ReflectionClass($recurso))->getFileName());

    expect($codigo)->toContain('PENDIENTE DE DISEÑO APROBADO')
        ->not->toMatch('/#[0-9a-fA-F]{3,8}\b|style=|font-family|rgb\(/');
})->with([CanalResource::class, PiezaResource::class, VarianteResource::class, EnvioResource::class]);

it('administrator recibe los permisos de publicación salvo aprobar, y user ninguno', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin', '--no-interaction' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $esperados = [];
    foreach (['canal', 'pieza', 'variante'] as $modelo) {
        foreach (['view_any', 'view', 'create', 'update', 'delete', 'delete_any'] as $accion) {
            $esperados[] = "{$accion}_{$modelo}";
        }
    }
    $esperados = [...$esperados, 'view_any_envio', 'view_envio'];

    foreach ($esperados as $permiso) {
        expect(Role::findByName('administrator', 'web')->hasPermissionTo($permiso))->toBeTrue("administrator sin {$permiso}");
        expect(Role::findByName('user', 'web')->hasPermissionTo($permiso))->toBeFalse("user con {$permiso}");
    }

    expect(Permission::where('name', 'aprobar_variante')->exists())->toBeTrue()
        ->and(Role::findByName('administrator', 'web')->hasPermissionTo('aprobar_variante'))->toBeFalse();
});
```

Si `TestAction::make(...)->table($registro)` o `assertActionHidden` de Filament 5.12.2 piden otra preparación
(mirar `vendor/filament/actions/src/Testing/TestAction.php:30-60` y `TestsActions.php:84,237`), se ajusta **solo**
esa preparación, sin tocar las aserciones, y se anota en el reporte.

Rojo (prueba escrita, sin código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion/PanelDePublicacionTest.php tests/Feature/PoliciesCubrenTodoTest.php`
→ falla.

Verde: el mismo comando → en verde. Y
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Publicacion tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/EsquemaDiagramaTest.php`
→ en verde.

Commit: las cuatro policies, los cuatro recursos con sus páginas, `config/filament-shield.php`, `RolesSeeder.php`,
`PoliciesCubrenTodoTest.php` y la prueba nueva. Mensaje: «Agrega la cola de aprobación, canales, piezas y registro en
el panel, pendientes de diseño» (cuerpo: aprobar exige un permiso propio que administrator no recibe; el token no se
muestra en ninguna pantalla; las vistas esperan la parada con César).

## Verificación final

La registra el arquitecto con `verificar.sh publicador-multicanal final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores
   (nivel 8, el de `phpstan.neon`).
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
5. `git status --porcelain` vacío.

Revisión de seguridad que el arquitecto hace sobre el diff:

- **SSRF:** las URLs de destino son constantes de cada publicador; ninguna sale de la variante ni de la
  configuración; `withoutRedirecting()` en la base; sin `retry()`.
- **IDOR:** cada recurso tiene policy; editar exige `update_*`; aprobar, rechazar, programar, marcar a mano y
  resolver exigen `aprobar_variante`.
- **Filtro de §9:** corre en el modelo al pasar a `lista` y otra vez en el job antes de llamar a la API.
- **Hash:** se recalcula en el job, y si no cuadra no se publica.
- **Duda:** `incierta` nunca vuelve a `programada` sin la mano de César.
- **Secretos:** el job recibe solo el id; `TokenCifrado` falla cerrado y el token está en `$hidden`; `Redactor` limpia
  todo detalle; las excepciones inesperadas solo dejan el nombre de la clase.
- **Ley 21.719:** el filtro atrapa correos, RUT y teléfonos de terceros; el registro guarda el hash, no el texto; el
  filtro no guarda el fragmento encontrado.

## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- No usar `docker` (ni `docker inspect`, `exec`, `ps`, `logs`) ni inspeccionar contenedores o procesos ajenos, salvo
  el motor de pruebas fijado en este plan tal cual está escrito.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Una corrida interrumpida se repite, no se arregla.
- No cambiar el motor de pruebas. Si algo lo exige, escribir `bloqueo.md` con el error literal y detenerse.

## Fuera de alcance

- **OAuth de 3 patas de LinkedIn** (botón «Conectar/Reautorizar», `state`, retorno al host de la VPN). PKCE no está
  documentado para este flujo. Mientras tanto, el token se carga con `publicacion:cargar-token`. Va en el plan
  siguiente.
- **Avisos de vencimiento** (`introspectToken`, `debug_token`, Telegram a 14/7/3/1 días, aviso fijo en el panel) y
  aviso del fin de vida de la versión de API fijada. Plan siguiente; `token_vence_en` ya queda guardado.
- **Adaptador de Hashnode:** exige plan Pro desde el 13-may-2026 y su documentación no se pudo verificar. En v1 es un
  canal `manual`.
- **Instagram más allá de una imagen por URL pública:** carrusel, Reels, GIF→MP4, subida reanudable, bucket R2
  efímero con purga, conversión a JPEG y relación de aspecto, sondeo de `status_code`, `is_ai_generated`, lectura de
  `content_publishing_limit` y permalink. En v1, la imagen JPEG ya está publicada en un host declarado por César, y
  el servidor nunca la descarga.
- **LinkedIn:** imágenes, multi-imagen, video, documentos y miniatura del artículo (Images/Videos/Documents API).
- **`Medio`, procedencia, OCR y filtro de imágenes;** la lista de vetados editable desde el panel (en v1 va por
  entorno).
- **Modo automático:** desactivado en v1 por decisión de César (1-dic). El modelo no tiene la columna `modo`.
- **Generación de piezas desde hitos, redactor con IA, MCP y skill** (fases 3 y 4).
- **Inmutabilidad del registro a nivel de base de datos** (disparador). En v1 la impone el modelo; un `DB::table()`
  la saltaría.
- **Diseño de las pantallas** (parada con César). Integración a `develop`, push y PR.

PLAN_LISTO
