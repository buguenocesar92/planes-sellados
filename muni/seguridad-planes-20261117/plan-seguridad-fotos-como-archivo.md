# Plan

La foto de evidencia del procedimiento deja de viajar y de esperar señal en base64: sale como `multipart/form-data` y la cola sin señal guarda sus bytes como `Blob` en IndexedDB. El servidor acepta los dos formatos, así que los APK ya instalados siguen funcionando. Además, las fotos que la central rechazó vencen en el teléfono a las 24 h (hallazgo B-4 de R5).

## Diagnóstico

**Cómo viaja hoy la foto (base64 en JSON)**
- `resources/app-terreno/terreno-nativo.js:494-518`: `tomarFoto()` pide `CameraResultType.Base64` (`quality: 60`, `width: 1280`) y devuelve `data:image/<fmt>;base64,…`. El comentario de las líneas 497-499 dice por qué: así la foto puede ir en el mismo JSON y encolarse igual que lo demás.
- `resources/app-terreno/turno.ts:4361-4390`: `enviarFotoDelProcedimiento()` arma `JSON.stringify({ foto: porEnviar.foto, … })` y llama a `enviarEvidencia(…, { conserva: true, id_cliente })`.
- `resources/app-terreno/turno.ts:1533-1581`: `enviarEvidencia()` hace el envío directo en la línea 1556 (`pedir(destino, { body: cuerpo, … })`). Si falla, encola el mismo cuerpo con `guardarEnLaCola` (que termina en `encolar`).
- `resources/app-terreno/api.js:462-486`: `pedir()` fija siempre `'Content-Type': 'application/json'`.

**Cómo espera hoy (Preferences)**
- `api.js:749-775`: `encolar()` guarda la cola entera como UN string en `Preferences` (`CLAVE_COLA`, línea 15). La foto queda en base64 dentro de `cuerpo`.
- `api.js:889-917`, `retener()`: las fotos rechazadas pasan enteras, en base64, a `CLAVE_RETENIDAS` (línea 31).
- `resources/app-terreno/foto-por-enviar.ts:29`: la vista previa también se guarda en `Preferences`, en base64.
- `resources/app-terreno/cola-audio.ts:1-21` ya documenta el problema. En Android, `Preferences` es `SharedPreferences`: mantiene el mapa entero en memoria y reescribe el XML completo en cada escritura. Hoy, cada punto de GPS encolado sin señal (uno cada 25 m) reescribe también todas las fotos que esperan.

**Qué almacenamiento hay sin instalar nada**
- `package.json:15-26` y `node_modules/@capacitor/` traen `app, camera, core, geolocation, haptics, local-notifications, network, preferences, status-bar`. **`@capacitor/filesystem` no está instalado.** Agregarlo sería un plugin nativo nuevo, y no hace falta.
- El WebView de Android ya trae **IndexedDB**, que guarda un `Blob` como binario en el almacenamiento privado de la app: sin base64 y sin pasar por el mapa de `SharedPreferences`.
- El plugin propio `TramosCifrados` (`android/.../TramosCifrados.java`) cifra el audio. Reusarlo exige código Java y un build nativo que aquí no se puede probar, y el puente de Capacitor igual devuelve base64. Queda fuera.
- `capacitor.config.json` no habilita `CapacitorHttp`, así que `fetch` es el del WebView y manda `FormData` con `Blob` de forma nativa.
- `config/cors.php` ya permite `Content-Type`.

**El servidor**
- `routes/api.php:182`: `POST /api/patrullero/procedimientos/{procedimiento}/fotos`, con `AccionIdempotente` y dentro del grupo `throttle:terreno-acciones` + `SoloHabilidadDeTerreno` + `SoloPatrulleroConTurno` (líneas 160-163).
- `app/Http/Controllers/Api/ProcedimientoController.php:225-310`, `adjuntarFoto()`. El orden es: turno propio (403), luego procedimiento abierto (422), luego `validate` con `'foto' => ['required', 'string', 'max:'.MAXIMO_CARACTERES_DATA_URI]` (línea 262), luego el sello y por último `FotoDeTerreno::guardar()` (línea 285).
- `app/Services/Terreno/FotoDeTerreno.php`:
  - Ya tiene la validación por binario: `validarBinario()` revisa el tipo real con finfo y decodifica con tope de píxeles. La usa `validarSubida()`, el multipart de la denuncia, pero con un tope de 8 MiB.
  - El tope de terreno es `MAXIMO_BYTES` = 6 MiB y es `private`.
  - El docblock de las líneas 12-20 dice que la foto no viaja como multipart por la cola: eso deja de ser cierto.
- `AccionIdempotente` arma su clave con usuario, método, ruta y `Idempotency-Key`. No mira el cuerpo, así que no distingue entre los dos formatos.
- `Dockerfile:117`: `upload_max_filesize = 12M` y `post_max_size = 26M`. `docker/99-php2shell-hardening.ini` no toca `file_uploads`. El multipart de la denuncia ya funciona en producción.

**B-4: lo retenido no tiene plazo**
- `api.js:26-28` y `ui/FotosRetenidas.tsx:20` y `:47` dicen «No se borra sola».
- Cerrar el turno YA borra lo retenido: `turno.ts:4105-4127` pregunta antes, y `salir()` (`turno.ts:3929-3933`) llama a `olvidarTodo` → `olvidarCola()` (`api.js:796-809`), que borra `CLAVE_RETENIDAS`.
- Falta el techo cuando la sesión dura más que el turno. Si la app queda abierta sin cerrar turno, la foto en base64 queda en `Preferences` sin plazo.

**Medición: cuántos bytes ahorra**
- En base64 el cuerpo pesa 4/3 del JPEG, más el prefijo `data:image/jpeg;base64,` (23 bytes).
- Como archivo pesa el JPEG más unos 590 bytes de cabeceras del multipart. Lo medí con `new Response(formData)` en Node 22: 200 000 bytes de JPEG dan 266 818 en JSON y 200 590 en multipart. Son **66 228 bytes menos por foto (24,8 % del cuerpo)**.
- Reescalé con GD a 1280 px y calidad 60 tres fotos naturales de `/usr/share/backgrounds`. Pesaron 33, 61 y 63 KB y se ahorran 11, 20 y 21 KB (25,0 %). Una foto de teléfono, con más detalle y ruido, ronda los 100-300 KB, o sea 33-100 KB menos por foto.
- En el almacenamiento el ahorro es el mismo 25 %. Además, la foto sale del mapa en memoria de `SharedPreferences` y deja de reescribirse con cada punto de GPS.
- La Tarea 2 trae un test que deja esta medición fija.

**Prototipo comprobado.** Prototipé fuera del repo (`git archive` + `vendor` en enlace duro), todo verde:
- Pest: el test nuevo da 3 rojos con el código actual y 8 verdes con el cambio. Junto con `EvidenciaSinSenalIdempotenteTest`, `FotoDeTerrenoValidacionTest`, `Strix/FotoProcedimientoFinalizadoTest` y `GaleriaDelProcedimientoTest` suma 58 verdes.
- PHPStan sobre los dos archivos de `app/`: 0 errores.
- Pint: verde.
- Vitest: los 5 archivos nuevos en verde, más 51 archivos y 731 tests de terreno afectados también en verde.
- `tsc --noEmit`: limpio.
- `node --test tests/js/api-*.test.js`: verde.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una conversión de formato en dos puntos (envío y cola) y un almacén con cuatro funciones. El único punto inyectable (`fijarAlmacenDeFotos`) existe para las pruebas, igual que los dobles de `Preferences` que ya usa el repo.

## Tarea 1

**Servidor: `POST procedimientos/{id}/fotos` acepta la foto como archivo (multipart) y sigue aceptando el data URI.** No hay migración, interruptor ni variable nueva. Es aditivo: un APK instalado no nota nada.

Archivos:

1. `app/Services/Terreno/FotoDeTerreno.php`. Antes del docblock de `validarSubida()`, agregar:
```php
    /**
     * Tope de la regla `max:` (en KiB, como la cuenta Laravel para un archivo)
     * de la foto de terreno que llega como ARCHIVO multipart: los mismos 6 MiB
     * de `MAXIMO_BYTES`, para que el tope no lo fije `upload_max_filesize`.
     */
    public const MAXIMO_KIB_ARCHIVO_DE_TERRENO = self::MAXIMO_BYTES / 1024;

    /**
     * La foto de terreno que llega como ARCHIVO (multipart) y no como data
     * URI: el mismo tope de bytes (`MAXIMO_BYTES`), el tipo por contenido y la
     * decodificación con tope de píxeles de `decodificar()`, sin tocar el
     * disco. Lo que sale se escribe con `escribir()`, igual que el data URI.
     *
     * @throws InvalidArgumentException si no es una imagen aceptada
     */
    public static function decodificarArchivo(string $binario): FotoDecodificada
    {
        if (strlen($binario) > self::MAXIMO_BYTES) {
            throw new InvalidArgumentException('La foto pesa demasiado: sácala en menor calidad.');
        }

        return self::validarBinario($binario);
    }
```
   Reescribir el docblock de la clase (líneas 12-20). Debe decir que la app de terreno nueva manda la foto del procedimiento como archivo (`decodificarArchivo()`) y los APK anteriores como data URI (`decodificar()`), que las dos vías tienen el mismo tope y la misma validación por contenido, y que el cierre de incidente y el odómetro siguen llegando como data URI.

2. `app/Http/Controllers/Api/ProcedimientoController.php`:
   - Agregar `use Illuminate\Http\UploadedFile;`.
   - En `adjuntarFoto()`, después de `$bbox = $this->bbox();`, va:
```php
        // Dos formatos conviven: el APK nuevo manda la foto como ARCHIVO
        // (multipart, 25 % menos bytes por la red del móvil) y los APK ya
        // instalados la siguen mandando como data URI dentro del JSON. La
        // validación de la imagen es la misma en los dos.
        $archivo = $request->file('foto');
        $comoArchivo = $archivo instanceof UploadedFile;

        $datos = $request->validate([
            // El tope evita que el tamaño real lo fije post_max_size de PHP
            // en vez del código (B5, auditoría de datos 2026-08-25).
            'foto' => $comoArchivo
                ? ['required', 'file', 'max:'.FotoDeTerreno::MAXIMO_KIB_ARCHIVO_DE_TERRENO]
                : ['required', 'string', 'max:'.FotoDeTerreno::MAXIMO_CARACTERES_DATA_URI],
            // … resto de reglas y mensajes SIN CAMBIOS …
```
   - Cambiar la línea 285 (`FotoDeTerreno::guardar(...)`) por:
```php
            $decodificada = $archivo instanceof UploadedFile
                ? FotoDeTerreno::decodificarArchivo((string) $archivo->get())
                : FotoDeTerreno::decodificar((string) $datos['foto']);

            ['ruta' => $ruta, 'sha256' => $sha256] = FotoDeTerreno::escribir($decodificada, FotoDeTerreno::CARPETA_PROCEDIMIENTOS);
```
   - El `catch (InvalidArgumentException …)` queda igual.
   - No se mueve el orden: pertenencia, estado del procedimiento, validación, sello y recién al final el disco.

Test nuevo, `tests/Feature/FotoDeProcedimientoComoArchivoTest.php`. Lo prototipé: 3 rojos con el código actual y 8 verdes con el cambio. Las funciones globales llevan el prefijo `fotoComoArchivo…` para no chocar con las de `CustodiaDeFotosTest`.
```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Models\Procedimiento;
use App\Models\Ronda;
use App\Models\TipoProcedimiento;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * LA FOTO DEL PROCEDIMIENTO COMO ARCHIVO (multipart), SIN ROMPER LOS APK YA
 * INSTALADOS.
 *
 * El APK nuevo deja de mandar la foto en base64 dentro del JSON: en base64
 * pesa un 33 % más que el binario, y viaja por 4G. Los APK que ya están en los
 * teléfonos siguen mandando el data URI, así que `POST
 * procedimientos/{id}/fotos` acepta los DOS formatos con las mismas reglas:
 * pertenencia al turno antes que nada (403), procedimiento abierto, tope de
 * 6 MiB, tipo por contenido (no por extensión), EXIF fuera, idempotencia por
 * `Idempotency-Key`.
 */
beforeEach(function () {
    Storage::fake('privado');
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $ronda = Turno::abrir(
        [[$this->patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]),
        $this->operador,
    )->iniciarRonda();

    $this->tipo = TipoProcedimiento::factory()->create();
    $this->procedimiento = Procedimiento::abrir($ronda, $this->tipo, $this->patrullero);
    $this->ruta = "/api/patrullero/procedimientos/{$this->procedimiento->id}/fotos";

    Sanctum::actingAs($this->patrullero, ['terreno']);
});

/** Un JPEG chico con un segmento EXIF (`Make`), armado a mano: GD no escribe EXIF. */
function fotoComoArchivoJpegConExif(): string
{
    $imagen = imagecreatetruecolor(8, 8);
    ob_start();
    imagejpeg($imagen, null, 90);
    $jpeg = (string) ob_get_clean();

    $tiff = "II*\x00\x08\x00\x00\x00"
        ."\x01\x00"
        ."\x0f\x01\x02\x00\x07\x00\x00\x00\x1a\x00\x00\x00"
        ."\x00\x00\x00\x00"
        ."Prueba\x00";
    $app1 = "Exif\x00\x00".$tiff;

    return substr($jpeg, 0, 2)."\xFF\xE1".pack('n', strlen($app1) + 2).$app1.substr($jpeg, 2);
}

/** Otro patrullero con su turno y su ronda: su procedimiento es ajeno. */
function fotoComoArchivoRondaAjena(User $operador): array
{
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);

    /** @var Ronda $ronda */
    $ronda = Turno::abrir([[$otro, RolOcupante::Conductor]], Vehiculo::factory()->create(), $operador)->iniciarRonda();

    return [$otro, $ronda];
}

it('acepta la foto como archivo: la guarda sin EXIF, con su huella y su descripción', function () {
    $respuesta = $this->post($this->ruta, [
        'foto' => UploadedFile::fake()->createWithContent('foto.jpg', fotoComoArchivoJpegConExif()),
        'descripcion' => '  Parlante en la vereda  ',
    ], ['Accept' => 'application/json']);

    $respuesta->assertCreated()->assertJsonPath('procedimiento.id', $this->procedimiento->id);

    $foto = $this->procedimiento->fotos()->sole();
    $guardado = (string) Storage::disk('privado')->get($foto->ruta);

    expect($foto->ruta)->toStartWith('procedimientos/')->toEndWith('.jpg')
        ->and(str_contains($guardado, "Exif\x00\x00"))->toBeFalse()
        ->and($foto->sha256)->toBe(hash('sha256', $guardado))
        ->and($foto->descripcion)->toBe('Parlante en la vereda')
        ->and($foto->tomada_por_user_id)->toBe($this->patrullero->id);
});

it('sigue aceptando el data URI de los APK ya instalados', function () {
    $png = (string) file_get_contents(__DIR__.'/../Fixtures/pixel.png');

    $this->postJson($this->ruta, ['foto' => 'data:image/png;base64,'.base64_encode($png)])->assertCreated();

    expect($this->procedimiento->fotos()->count())->toBe(1);
});

it('el reenvío del archivo con la misma clave no guarda otra foto', function () {
    $clave = '22222222-2222-4222-8222-222222222222';
    $enviar = fn () => $this->withHeader('Idempotency-Key', $clave)->post($this->ruta, [
        'foto' => UploadedFile::fake()->createWithContent('foto.jpg', fotoComoArchivoJpegConExif()),
    ], ['Accept' => 'application/json']);

    $primera = $enviar()->assertCreated();
    $segunda = $enviar()->assertCreated();

    expect($segunda->headers->get('Idempotent-Replayed'))->toBe('true')
        ->and($segunda->json())->toEqual($primera->json())
        ->and($this->procedimiento->fotos()->count())->toBe(1)
        ->and(Storage::disk('privado')->allFiles('procedimientos'))->toHaveCount(1);
});

it('un archivo sobre el procedimiento de otro turno da 403 y no deja nada en el disco', function () {
    [$otro, $rondaAjena] = fotoComoArchivoRondaAjena($this->operador);
    $ajeno = Procedimiento::abrir($rondaAjena, $this->tipo, $otro);

    $this->withHeader('Idempotency-Key', '33333333-3333-4333-8333-333333333333')
        ->post("/api/patrullero/procedimientos/{$ajeno->id}/fotos", [
            'foto' => UploadedFile::fake()->createWithContent('foto.jpg', fotoComoArchivoJpegConExif()),
        ], ['Accept' => 'application/json'])
        ->assertForbidden();

    expect($ajeno->fotos()->count())->toBe(0)
        ->and(Storage::disk('privado')->allFiles())->toBe([]);
});

it('un archivo que no es una imagen se rechaza por su contenido, aunque se llame .jpg', function () {
    $this->post($this->ruta, [
        'foto' => UploadedFile::fake()->createWithContent('foto.jpg', '<html><script>alert(1)</script></html>'),
    ], ['Accept' => 'application/json'])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['foto' => 'El archivo no es una imagen.']);

    expect($this->procedimiento->fotos()->count())->toBe(0)
        ->and(Storage::disk('privado')->allFiles())->toBe([]);
});

it('un archivo de más de 6 MiB se rechaza antes de leerlo', function () {
    $this->post($this->ruta, [
        'foto' => UploadedFile::fake()->create('foto.jpg', 6145, 'image/jpeg'),
    ], ['Accept' => 'application/json'])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['foto']);

    expect($this->procedimiento->fotos()->count())->toBe(0)
        ->and(Storage::disk('privado')->allFiles())->toBe([]);
});

it('con archivo, el resto de los campos se valida igual: descripción de más de 140 da 422', function () {
    $this->post($this->ruta, [
        'foto' => UploadedFile::fake()->createWithContent('foto.jpg', fotoComoArchivoJpegConExif()),
        'descripcion' => str_repeat('a', 141),
    ], ['Accept' => 'application/json'])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['descripcion']);

    expect(Storage::disk('privado')->allFiles())->toBe([]);
});

it('un procedimiento cerrado no admite la foto como archivo', function () {
    $this->procedimiento->cerrar($this->patrullero, 'Sin novedad.');

    $this->post($this->ruta, [
        'foto' => UploadedFile::fake()->createWithContent('foto.jpg', fotoComoArchivoJpegConExif()),
    ], ['Accept' => 'application/json'])
        ->assertUnprocessable()
        ->assertJsonValidationErrors(['procedimiento']);

    expect(Storage::disk('privado')->allFiles())->toBe([]);
});
```

Verificación:
bash "$S/verificar.sh" fotos-como-archivo 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/FotoDeProcedimientoComoArchivoTest.php'
bash "$S/verificar.sh" fotos-como-archivo 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/FotoDeProcedimientoComoArchivoTest.php tests/Feature/EvidenciaSinSenalIdempotenteTest.php tests/Feature/FotoDeTerrenoValidacionTest.php tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php tests/Feature/GaleriaDelProcedimientoTest.php tests/Feature/CustodiaDeFotosTest.php'
bash "$S/verificar.sh" fotos-como-archivo 1 './vendor/bin/phpstan analyse --memory-limit=2G app/Http/Controllers/Api/ProcedimientoController.php app/Services/Terreno/FotoDeTerreno.php'

Commit: `feat(terreno): la foto del procedimiento se acepta también como archivo multipart`

## Tarea 2

**Cliente: el almacén de fotos (IndexedDB) y la foto como formulario.** Todavía no lo usa nadie: la cola lo usa en la Tarea 3 y el envío directo en la Tarea 4.

1. Crear `resources/app-terreno/fotos-en-el-telefono.js`. Es JS plano, como `api.js`, porque lo importa `api.js` y `node --test tests/js/api-*.test.js` corre sobre Node 20 sin TypeScript. Contenido exacto:
```js
/**
 * Los BYTES de las fotos que esperan señal, fuera de `Preferences`.
 *
 * POR QUÉ NO EN LA COLA. La cola de `api.js` es UN string JSON en una clave de
 * `@capacitor/preferences`, que en Android es `SharedPreferences`: el mapa
 * entero vive en memoria y el XML se reescribe completo en cada escritura. Una
 * foto ahí son ~33 % más bytes (base64) que el JPEG, y cada punto de GPS que
 * se encola sin señal reescribe también todas las fotos. `@capacitor/filesystem`
 * no está instalado y sumarlo es un plugin nativo nuevo; el WebView ya trae
 * IndexedDB, que guarda un `Blob` como binario, en el almacenamiento privado de
 * la app, sin base64 y sin pasar por el mapa de `SharedPreferences`.
 *
 * LO QUE NO ES: no cifra (tampoco lo hace `Preferences`). La protección es la
 * misma de hoy: el almacenamiento privado de la app y el borrado en `salir()`.
 *
 * Sin IndexedDB (las pruebas en Node, un WebView raro) `guardarFoto()` devuelve
 * `false` y quien llama deja la foto en base64 en la cola, como antes: nunca se
 * pierde una foto por no tener dónde ponerla.
 */

const BASE = 'terreno-fotos';
const ALMACEN = 'fotos';

/** Los tipos que la central acepta (`FotoDeTerreno::FORMATOS`). */
const TIPOS = ['image/jpeg', 'image/png', 'image/webp'];

/** @type {import('./fotos-en-el-telefono').AlmacenDeFotos | null | undefined} */
let almacen;

/**
 * Cambia el almacén (las pruebas) o vuelve al de IndexedDB (`undefined`).
 * `null` simula un teléfono sin IndexedDB.
 */
export function fijarAlmacenDeFotos(otro) {
    almacen = otro;
}

function almacenActual() {
    if (almacen === undefined) {
        almacen = typeof globalThis.indexedDB === 'undefined' ? null : almacenIndexedDb(globalThis.indexedDB);
    }

    return almacen;
}

/** Guarda la foto con su clave. `false` si no hay dónde o falló: quien llama la deja en base64. */
export async function guardarFoto(id, blob) {
    const destino = almacenActual();

    if (destino === null) {
        return false;
    }

    try {
        await destino.guardar(id, blob);

        return true;
    } catch (error) {
        console.error(error);

        return false;
    }
}

/** La foto, o `null` si no está (o el almacén no responde). */
export async function leerFoto(id) {
    const origen = almacenActual();

    if (origen === null) {
        return null;
    }

    try {
        const blob = await origen.leer(id);

        return blob instanceof Blob ? blob : null;
    } catch (error) {
        console.error(error);

        return null;
    }
}

export async function borrarFoto(id) {
    const origen = almacenActual();

    if (origen !== null) {
        await origen.borrar(id);
    }
}

export async function borrarTodasLasFotos() {
    const origen = almacenActual();

    if (origen !== null) {
        await origen.borrarTodo();
    }
}

export async function idsDeFotos() {
    const origen = almacenActual();

    return origen === null ? [] : origen.ids();
}

/**
 * El data URI de la cámara como `Blob`, o `null` si no es una foto que la
 * central aceptaría o el base64 no se puede leer. Con `null`, quien llama manda
 * el data URI tal cual y la central decide, como antes.
 */
export function dataUriABlob(dataUri) {
    const partes = /^data:([a-z/+.-]+);base64,(.+)$/i.exec(typeof dataUri === 'string' ? dataUri : '');

    if (partes === null || ! TIPOS.includes(partes[1].toLowerCase())) {
        return null;
    }

    let binario;

    try {
        binario = atob(partes[2]);
    } catch {
        return null;
    }

    const bytes = new Uint8Array(binario.length);

    for (let indice = 0; indice < binario.length; indice++) {
        bytes[indice] = binario.charCodeAt(indice);
    }

    return new Blob([bytes], { type: partes[1].toLowerCase() });
}

/** IndexedDB con promesas: una base, un almacén, claves fuera de línea. */
function almacenIndexedDb(fabrica) {
    let abierta = null;

    const base = () => {
        abierta ??= new Promise((resolver, rechazar) => {
            const pedido = fabrica.open(BASE, 1);

            pedido.onupgradeneeded = () => pedido.result.createObjectStore(ALMACEN);
            pedido.onsuccess = () => resolver(pedido.result);
            pedido.onerror = () => {
                abierta = null;
                rechazar(pedido.error);
            };
        });

        return abierta;
    };

    const operar = async (modo, accion) => {
        const db = await base();

        return new Promise((resolver, rechazar) => {
            const transaccion = db.transaction(ALMACEN, modo);
            const pedido = accion(transaccion.objectStore(ALMACEN));
            let valor;

            pedido.onsuccess = () => {
                valor = pedido.result;
            };
            // Se resuelve al CONFIRMAR la transacción, no al éxito del pedido:
            // una foto «guardada» que no llegó al disco no es una foto guardada.
            transaccion.oncomplete = () => resolver(valor);
            transaccion.onerror = () => rechazar(transaccion.error);
            transaccion.onabort = () => rechazar(transaccion.error);
        });
    };

    return {
        guardar: (id, blob) => operar('readwrite', (almacen) => almacen.put(blob, id)),
        leer: (id) => operar('readonly', (almacen) => almacen.get(id)),
        borrar: (id) => operar('readwrite', (almacen) => almacen.delete(id)),
        borrarTodo: () => operar('readwrite', (almacen) => almacen.clear()),
        ids: async () => (await operar('readonly', (almacen) => almacen.getAllKeys())).map(String),
    };
}
```
2. Crear `resources/app-terreno/fotos-en-el-telefono.d.ts`:
```ts
/** Tipos de `fotos-en-el-telefono.js`: los bytes de las fotos que esperan señal, en IndexedDB. */

export interface AlmacenDeFotos {
    guardar(id: string, blob: Blob): Promise<unknown>;
    leer(id: string): Promise<unknown>;
    borrar(id: string): Promise<unknown>;
    borrarTodo(): Promise<unknown>;
    ids(): Promise<string[]>;
}

/** `undefined` vuelve a IndexedDB; `null` simula un teléfono sin IndexedDB. */
export declare function fijarAlmacenDeFotos(otro: AlmacenDeFotos | null | undefined): void;

export declare function guardarFoto(id: string, blob: Blob): Promise<boolean>;

export declare function leerFoto(id: string): Promise<Blob | null>;

export declare function borrarFoto(id: string): Promise<void>;

export declare function borrarTodasLasFotos(): Promise<void>;

export declare function idsDeFotos(): Promise<string[]>;

export declare function dataUriABlob(dataUri: unknown): Blob | null;
```
3. `resources/app-terreno/api.js`:
   - Agregar `import { borrarFoto, borrarTodasLasFotos, dataUriABlob, guardarFoto, leerFoto } from './fotos-en-el-telefono.js';` antes del import de `./reintentos.js`. En esta tarea se usa sólo `dataUriABlob`; el resto entra en la Tarea 3. Si ESLint o tsc reclaman por imports sin uso, importar aquí sólo `dataUriABlob` y ampliar en la Tarea 3.
   - Justo antes de `/** Llamada autenticada a la API de terreno. */` (línea 461), agregar:
```js
function esFormulario(cuerpo) {
    return typeof FormData !== 'undefined' && cuerpo instanceof FormData;
}

/**
 * El cuerpo de una foto como FORMULARIO: los campos del JSON, sin la foto, y
 * la foto como archivo. Lo que vale `null` no viaja (en un formulario no hay
 * `null`, y la central lo trata igual que ausente).
 */
export function cuerpoConArchivo(cuerpoJson, foto) {
    let campos = {};

    try {
        const leidos = JSON.parse(cuerpoJson ?? '{}');

        campos = leidos !== null && typeof leidos === 'object' ? leidos : {};
    } catch {
        campos = {};
    }

    const formulario = new FormData();

    for (const [campo, valor] of Object.entries(campos)) {
        if (campo !== 'foto' && valor !== null && valor !== undefined) {
            formulario.append(campo, String(valor));
        }
    }

    formulario.append('foto', foto, `foto.${(foto.type.split('/')[1] ?? 'jpeg').replace('jpeg', 'jpg')}`);

    return formulario;
}

/**
 * El cuerpo de una foto tal como conviene mandarlo: como archivo si trae un
 * data URI que se puede leer; si no, el JSON tal cual -la central lo acepta y
 * decide, como antes-.
 */
export function comoArchivoSiTraeFoto(cuerpoJson) {
    let foto = null;

    try {
        foto = dataUriABlob(JSON.parse(cuerpoJson ?? '{}')?.foto);
    } catch {
        foto = null;
    }

    return foto === null ? cuerpoJson : cuerpoConArchivo(cuerpoJson, foto);
}
```
   - En `pedir()` (líneas 479-485), cambiar la línea `'Content-Type': 'application/json',` por:
```js
            // Con un archivo, el `Content-Type` (multipart y su separador) lo
            // pone `fetch`: escribirlo a mano lo dejaría sin separador.
            ...(esFormulario(opciones.body) ? {} : { 'Content-Type': 'application/json' }),
```
4. `resources/app-terreno/api.d.ts`: debajo de `export declare function pedir(…)`, agregar:
```ts
/** El cuerpo JSON de una foto como formulario: los campos sin `null` y la foto como archivo. */
export declare function cuerpoConArchivo(cuerpoJson: string | null | undefined, foto: Blob): FormData;

/** Un formulario si el cuerpo trae un data URI legible; si no, el mismo JSON. */
export declare function comoArchivoSiTraeFoto(cuerpoJson: string | null | undefined): string | null | undefined | FormData;
```

Test nuevo, `resources/app-terreno/fotos-en-el-telefono.test.ts`. Prototipado: 8 verdes. El último caso deja fija la medición del ahorro.
```ts
/**
 * @vitest-environment node
 *
 * El almacén de fotos y la foto como archivo: las piezas, antes de que la cola
 * las use.
 *
 * - `dataUriABlob()` sólo convierte lo que la central aceptaría; lo demás
 *   vuelve `null` y viaja como antes, para que la central decida.
 * - `guardarFoto()` nunca lanza: sin dónde guardar devuelve `false`.
 * - `pedir()` con un formulario no fija `Content-Type` (lo pone `fetch`, con el
 *   separador del multipart).
 * - Y CUÁNTO SE AHORRA: una foto típica de la app (1280 px, calidad 60) pesa
 *   entre 60 y 300 KB; en base64 viaja un 33 % más grande. Se mide con 200 KB.
 */
import { afterEach, beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = { localStorage: new AlmacenDePrueba(), addEventListener(): void {}, removeEventListener(): void {} };

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { comoArchivoSiTraeFoto, cuerpoConArchivo, guardarServidor, guardarToken, pedir } = await import('./api.js');
const { dataUriABlob, fijarAlmacenDeFotos, guardarFoto, leerFoto } = await import('./fotos-en-el-telefono.js');

const JPEG = Uint8Array.from([0xff, 0xd8, 0xff, 0xe0, 1, 2, 3, 4, 5]);
const dataUri = (bytes: Uint8Array, tipo = 'image/jpeg'): string => `data:${tipo};base64,${Buffer.from(bytes).toString('base64')}`;

afterEach(() => {
    fijarAlmacenDeFotos(undefined);
});

describe('dataUriABlob', () => {
    it('convierte la foto de la cámara en un Blob con los mismos bytes y su tipo', async () => {
        const blob = dataUriABlob(dataUri(JPEG)) as Blob;

        expect(blob.type).toBe('image/jpeg');
        expect(new Uint8Array(await blob.arrayBuffer())).toEqual(JPEG);
    });

    it('no convierte lo que la central no aceptaría ni un base64 roto: eso viaja como antes', () => {
        expect(dataUriABlob(dataUri(JPEG, 'image/svg+xml'))).toBeNull();
        expect(dataUriABlob('data:image/jpeg;base64,FOTO-NUEVA')).toBeNull();
        expect(dataUriABlob('no es un data uri')).toBeNull();
        expect(dataUriABlob(null)).toBeNull();
    });
});

describe('el almacén de fotos', () => {
    it('sin IndexedDB, guardar devuelve false y leer null: nunca lanza', async () => {
        fijarAlmacenDeFotos(null);

        expect(await guardarFoto('a', new Blob([JPEG]))).toBe(false);
        expect(await leerFoto('a')).toBeNull();
    });

    it('si el almacén falla al guardar, devuelve false', async () => {
        fijarAlmacenDeFotos({
            guardar: async () => {
                throw new Error('QuotaExceededError');
            },
            leer: async () => undefined,
            borrar: async () => {},
            borrarTodo: async () => {},
            ids: async () => [],
        });

        expect(await guardarFoto('a', new Blob([JPEG]))).toBe(false);
    });
});

describe('la foto como formulario', () => {
    beforeEach(async () => {
        await guardarServidor('https://seguridad.municipalidadgraneros.cl');
        await guardarToken('token-del-turno');
    });

    it('lleva los campos del JSON menos la foto, sin los null, y la foto como archivo', async () => {
        const formulario = cuerpoConArchivo(
            JSON.stringify({ foto: 'ignorado', descripcion: 'Parlante', capturado_en: '2026-11-19T10:05:00-03:00', latitud: -34.07, longitud: null }),
            new Blob([JPEG], { type: 'image/jpeg' }),
        );

        expect([...formulario.keys()]).toEqual(['descripcion', 'capturado_en', 'latitud', 'foto']);
        expect(formulario.get('latitud')).toBe('-34.07');
        expect((formulario.get('foto') as File).name).toBe('foto.jpg');
        expect(new Uint8Array(await (formulario.get('foto') as Blob).arrayBuffer())).toEqual(JPEG);
    });

    it('un cuerpo sin foto legible queda tal cual', () => {
        const cuerpo = JSON.stringify({ foto: 'data:image/jpeg;base64,FOTO-NUEVA' });

        expect(comoArchivoSiTraeFoto(cuerpo)).toBe(cuerpo);
    });

    it('pedir() con un formulario no fija Content-Type; con JSON sigue fijándolo', async () => {
        const cabeceras: Array<Record<string, string>> = [];

        (globalThis as Record<string, unknown>).fetch = async (_url: string, opciones: RequestInit = {}) => {
            cabeceras.push((opciones.headers ?? {}) as Record<string, string>);

            return { ok: true, status: 201, headers: { get: (): null => null }, json: async () => ({}) };
        };

        await pedir('procedimientos/9/fotos', { method: 'POST', body: cuerpoConArchivo('{}', new Blob([JPEG], { type: 'image/jpeg' })) });
        await pedir('procedimientos/9/pasos/1', { method: 'POST', body: '{}' });

        expect(cabeceras[0]['Content-Type']).toBeUndefined();
        expect(cabeceras[0].Authorization).toBe('Bearer token-del-turno');
        expect(cabeceras[1]['Content-Type']).toBe('application/json');
    });

    it('MIDE: una foto de 200 KB viaja con ~66 KB menos (25 % del cuerpo JSON)', async () => {
        const bytes = Uint8Array.from({ length: 200_000 }, (_, indice) => (indice * 131 + 17) % 256);
        bytes.set([0xff, 0xd8, 0xff], 0);

        const json = JSON.stringify({ foto: dataUri(bytes), descripcion: 'Parlante en la vereda', capturado_en: '2026-11-19T10:05:00-03:00', latitud: -34.07, longitud: -70.73 });
        const multipart = (await new Response(comoArchivoSiTraeFoto(json) as FormData).arrayBuffer()).byteLength;
        const enJson = new TextEncoder().encode(json).byteLength;

        expect(enJson - multipart).toBeGreaterThan(66_000);
        expect(multipart / enJson).toBeLessThan(0.76);
    });
});
```

Verificación:
bash "$S/verificar.sh" fotos-como-archivo 2 --rojo 'npx vitest run resources/app-terreno/fotos-en-el-telefono.test.ts'
bash "$S/verificar.sh" fotos-como-archivo 2 'npx vitest run resources/app-terreno/fotos-en-el-telefono.test.ts resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/turno-galeria.test.ts'
bash "$S/verificar.sh" fotos-como-archivo 2 'node --test tests/js/api-cola.test.js tests/js/api-idempotencia.test.js'

Commit: `feat(terreno): almacén de fotos en IndexedDB y foto como formulario multipart`

## Tarea 3

**La cola sin señal guarda los bytes de la foto aparte y la entrega como archivo.**

Reglas:
- Sólo se tocan las entradas con `conserva: true` (fotos) cuyo `cuerpo` traiga un data URI legible.
- Los bytes van al almacén con `id_cliente` como clave, y la entrada lleva `foto_ref` y el `cuerpo` sin `foto`.
- Si no hay almacén o falla, la foto entra en base64 como hoy.
- Lo que ya estaba en la cola en base64 (por ejemplo, de antes de actualizar el APK) se entrega en JSON como hoy.
- Los bytes se borran cuando ni la cola ni lo retenido los nombran: enviada, descartada, retenida y luego descartada, o `olvidarCola()`.
- La FIFO, el orden del pánico, la poda del rastro y las claves no cambian. Se extiende `api.js` sin reescribir la cola (§3.1).

Cambios en `resources/app-terreno/api.js`:

1. Agregar la constante, junto a `RETENIDA_SIN_MENSAJE` (línea 614):
```js
/** Lo que se dice de una foto en cola cuyos bytes ya no están en el teléfono. */
export const FOTO_SIN_BYTES = 'Una foto guardada sin señal ya no estaba en el teléfono y no se pudo enviar. Sácala de nuevo.';
```
2. En `encolar()` (líneas 760-765), reemplazar la construcción de `conLaNueva` por:
```js
        const entrada = await conLaFotoAparte({ id_cliente: crypto.randomUUID(), ...accion });

        // `salir()` corrió mientras se guardaba la foto: lo guardado se retira.
        if (generacionDeOrigen !== generacion) {
            if (entrada.foto_ref !== undefined) {
                await borrarFoto(entrada.foto_ref);
            }

            return false;
        }

        const conLaNueva = podarElRastro(insertar(cola, { ...entrada, encoladoEn: Date.now() }));
```
3. Antes de `export async function leerCola()`, agregar:
```js
/**
 * Una foto (`conserva: true`) entra a la cola SIN sus bytes: el JPEG va al
 * almacén de fotos (`fotos-en-el-telefono.js`) con su `id_cliente` como clave y
 * la entrada lleva `foto_ref`. Si no se puede -sin IndexedDB, un data URI que
 * no se lee-, entra como antes, en base64: nunca se pierde por esto.
 */
async function conLaFotoAparte(entrada) {
    if (entrada.conserva !== true || typeof entrada.cuerpo !== 'string') {
        return entrada;
    }

    let campos;

    try {
        campos = JSON.parse(entrada.cuerpo);
    } catch {
        return entrada;
    }

    const foto = dataUriABlob(campos?.foto);

    if (foto === null || ! (await guardarFoto(entrada.id_cliente, foto))) {
        return entrada;
    }

    const sinFoto = { ...campos };

    delete sinFoto.foto;

    return { ...entrada, cuerpo: JSON.stringify(sinFoto), foto_ref: entrada.id_cliente };
}

/**
 * Borra los bytes de una foto si ya nada la nombra: ni la cola ni lo
 * retenido. Corre DENTRO de la exclusión de la cola.
 */
async function soltarFotoSiNadieLaUsa(ref) {
    if (typeof ref !== 'string') {
        return;
    }

    const [cola, retenidas] = await Promise.all([leerCola(), leerRetenidas()]);

    if (! cola.some((otra) => otra.foto_ref === ref) && ! retenidas.some((otra) => otra.foto_ref === ref)) {
        await borrarFoto(ref);
    }
}
```
4. En `olvidarCola()`, después de `await Preferences.remove({ key: CLAVE_IDS });`, agregar `await borrarTodasLasFotos();` con el comentario `// Y los bytes de esas fotos, que viven aparte de la cola.`
5. En `descartarRetenida()`, después del `Preferences.set(... quedan)`, agregar `await soltarFotoSiNadieLaUsa(retenidas.find((otra) => otra.id_cliente === idCliente)?.foto_ref);`.
6. En `quitarDeLaCola()`, cambiar `cola.splice(indice, 1);` por `const [quitada] = cola.splice(indice, 1);`. Después del `Preferences.set`, agregar `await soltarFotoSiNadieLaUsa(quitada.foto_ref);` con un comentario que diga que una retenida sigue nombrada por lo retenido.
7. En `entregarUna()`, antes del `try` (línea 1183), agregar lo siguiente y usar `body: cuerpo` en el `pedir`:
```js
    let cuerpo = accion.cuerpo;

    if (typeof accion.foto_ref === 'string') {
        const foto = await leerFoto(accion.foto_ref);

        if (foto === null) {
            // Sin los bytes no hay nada que reintentar ni que retener.
            return sacarSinEntregar({ ...accion, conserva: false }, cuenta, generacionDeOrigen, FOTO_SIN_BYTES, null);
        }

        cuerpo = cuerpoConArchivo(accion.cuerpo, foto);
    }
```
8. Actualizar los comentarios que hablan de base64: el bloque de las líneas 17-29, `olvidarCola` (790-794 y 803-804) y `rastroEnCola` (579). Desde ahora la foto en cola lleva `foto_ref`, y sólo la de un APK anterior o la de un teléfono sin IndexedDB va en base64.

Cambios en `resources/app-terreno/api.d.ts`:
- En `AccionEncolada`, después de `conserva?`, agregar:
```ts
    /**
     * Sólo en una foto encolada: la clave de sus bytes en el almacén de fotos
     * (`fotos-en-el-telefono.js`). La pone `encolar()`; con ella el cuerpo ya
     * no lleva la foto en base64.
     */
    foto_ref?: string;
```
- Agregar también:
```ts
/** Lo que se avisa de una foto en cola cuyos bytes ya no están en el teléfono. */
export declare const FOTO_SIN_BYTES: string;
```

Test nuevo, `resources/app-terreno/foto-como-archivo-en-cola.test.ts`. Prototipado: con el `api.js` de antes da 6 rojos y 3 verdes; con el cambio, 9 verdes.
```ts
/**
 * @vitest-environment node
 *
 * LA FOTO DEL PROCEDIMIENTO VIAJA Y ESPERA COMO ARCHIVO, NO EN BASE64.
 *
 * Antes la foto iba en base64 dentro del JSON (un 33 % más que el JPEG) por
 * 4G, y esperaba la señal dentro de la cola de `Preferences`, que en Android es
 * un mapa que vive entero en memoria y se reescribe completo con cada punto de
 * GPS encolado. Ahora:
 *
 * 1. Al encolar, los bytes van al almacén de fotos (IndexedDB) y la entrada
 *    lleva sólo `foto_ref`; sin almacén, entra como antes.
 * 2. Al vaciar, sale como `multipart/form-data` con la misma clave de
 *    idempotencia; lo que ya estaba en base64 en la cola sale como antes.
 * 3. Los bytes se borran cuando nada los nombra: enviada, descartada,
 *    descartada de lo retenido o `olvidarCola()`.
 *
 * Se mide contra `api.js` de verdad sobre almacenes en memoria; lo único
 * falso es `fetch` y el almacén de fotos.
 */
import { afterEach, beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.has(clave) ? (this.#datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }

    volcado(): string {
        return JSON.stringify([...this.#datos.entries()]);
    }
}

/** El almacén de fotos en memoria, con una puerta para frenar el guardado. */
class FotosDePrueba {
    datos = new Map<string, Blob>();
    frenoDelGuardado: Promise<void> | null = null;

    async guardar(id: string, blob: Blob): Promise<void> {
        if (this.frenoDelGuardado !== null) {
            await this.frenoDelGuardado;
        }

        this.datos.set(id, blob);
    }

    async leer(id: string): Promise<Blob | undefined> {
        return this.datos.get(id);
    }

    async borrar(id: string): Promise<void> {
        this.datos.delete(id);
    }

    async borrarTodo(): Promise<void> {
        this.datos.clear();
    }

    async ids(): Promise<string[]> {
        return [...this.datos.keys()];
    }
}

let almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = { localStorage: almacen, addEventListener(): void {}, removeEventListener(): void {} };

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { descartarRetenida, encolar, FOTO_SIN_BYTES, guardarServidor, guardarToken, invalidarSesion, leerCola, leerRetenidas, olvidarCola, olvidarEsperas, reencolarRetenida, vaciarCola } =
    await import('./api.js');
const { fijarAlmacenDeFotos } = await import('./fotos-en-el-telefono.js');

const CLAVE = '22222222-2222-4222-8222-222222222222';

/** Un «JPEG» de 300 bytes: la firma y relleno. Lo que importa es que los bytes lleguen idénticos. */
const BYTES = Uint8Array.from({ length: 300 }, (_, indice) => (indice < 3 ? [0xff, 0xd8, 0xff][indice] : (indice * 7) % 256));
const DATA_URI = `data:image/jpeg;base64,${Buffer.from(BYTES).toString('base64')}`;

const CUERPO = JSON.stringify({ foto: DATA_URI, descripcion: 'Parlante en la vereda', capturado_en: '2026-11-19T10:05:00-03:00', latitud: null, longitud: null });

interface Pedido {
    ruta: string;
    cuerpo: unknown;
    cabeceras: Record<string, string>;
}

function servidorFalso(estados: number[] = [201]): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        pedidos.push({ ruta: String(url).replace(/^.*\/api\/patrullero\//, ''), cuerpo: opciones.body, cabeceras: (opciones.headers ?? {}) as Record<string, string> });

        const status = estados[Math.min(pedidos.length - 1, estados.length - 1)];

        return { ok: status < 400, status, headers: { get: (): null => null }, json: async () => (status < 400 ? {} : { message: 'La foto no es válida.' }) };
    };

    return pedidos;
}

let fotos = new FotosDePrueba();

beforeEach(async () => {
    almacen = new AlmacenDePrueba();
    (globalThis as Record<string, unknown>).window = { localStorage: almacen, addEventListener(): void {}, removeEventListener(): void {} };
    fotos = new FotosDePrueba();
    fijarAlmacenDeFotos(fotos);
    olvidarEsperas();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

afterEach(() => {
    fijarAlmacenDeFotos(undefined);
});

describe('al encolar', () => {
    it('los bytes van al almacén de fotos y la cola no guarda base64', async () => {
        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });

        const [entrada] = await leerCola();

        expect(entrada.foto_ref).toBe(CLAVE);
        expect(JSON.parse(entrada.cuerpo ?? '{}')).toEqual({ descripcion: 'Parlante en la vereda', capturado_en: '2026-11-19T10:05:00-03:00', latitud: null, longitud: null });
        expect(almacen.volcado()).not.toContain('base64');
        expect(new Uint8Array(await (fotos.datos.get(CLAVE) as Blob).arrayBuffer())).toEqual(BYTES);
        expect((fotos.datos.get(CLAVE) as Blob).type).toBe('image/jpeg');
    });

    it('sin almacén de fotos entra como antes, en base64: no se pierde', async () => {
        fijarAlmacenDeFotos(null);

        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });

        const [entrada] = await leerCola();

        expect(entrada.foto_ref).toBeUndefined();
        expect(entrada.cuerpo).toBe(CUERPO);
    });

    it('si salir() corre mientras se guarda la foto, no queda ni en la cola ni en el almacén', async () => {
        let soltar: () => void = () => {};
        fotos.frenoDelGuardado = new Promise<void>((resolver) => {
            soltar = resolver;
        });

        const encolando = encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });

        await new Promise((resolver) => setTimeout(resolver, 0));
        invalidarSesion();
        soltar();

        expect(await encolando).toBe(false);
        expect(await leerCola()).toEqual([]);
        expect(fotos.datos.size).toBe(0);
    });
});

describe('al vaciar', () => {
    it('sale como formulario con el archivo, la misma clave y sin Content-Type JSON; después se borran sus bytes', async () => {
        const pedidos = servidorFalso([201]);

        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });

        const resultado = await vaciarCola();
        const [pedido] = pedidos;
        const formulario = pedido.cuerpo as FormData;

        expect(resultado.enviadas).toBe(1);
        expect(formulario).toBeInstanceOf(FormData);
        expect(pedido.cabeceras['Idempotency-Key']).toBe(CLAVE);
        expect(pedido.cabeceras['Content-Type']).toBeUndefined();
        expect(new Uint8Array(await (formulario.get('foto') as Blob).arrayBuffer())).toEqual(BYTES);
        expect(formulario.get('descripcion')).toBe('Parlante en la vereda');
        expect(formulario.get('capturado_en')).toBe('2026-11-19T10:05:00-03:00');
        // `null` no viaja: en un formulario no existe, y la central lo trata como ausente.
        expect(formulario.has('latitud')).toBe(false);
        expect(await leerCola()).toEqual([]);
        expect(fotos.datos.size).toBe(0);
    });

    it('lo que ya estaba en base64 en la cola (APK anterior) sale como antes, en JSON', async () => {
        fijarAlmacenDeFotos(null);
        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });
        fijarAlmacenDeFotos(fotos);
        const pedidos = servidorFalso([201]);

        await vaciarCola();

        expect(pedidos[0].cuerpo).toBe(CUERPO);
        expect(pedidos[0].cabeceras['Content-Type']).toBe('application/json');
    });

    it('rechazada de plano, queda retenida CON sus bytes; reintentada y aceptada, se borran', async () => {
        servidorFalso([422, 201]);

        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });
        await vaciarCola();

        expect((await leerRetenidas()).map((retenida) => retenida.foto_ref)).toEqual([CLAVE]);
        expect(fotos.datos.has(CLAVE)).toBe(true);

        expect(await reencolarRetenida(CLAVE)).toBe(true);
        await vaciarCola();

        expect(await leerRetenidas()).toEqual([]);
        expect(fotos.datos.size).toBe(0);
    });

    it('descartar una retenida borra sus bytes', async () => {
        servidorFalso([422]);

        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });
        await vaciarCola();

        expect(await descartarRetenida(CLAVE)).toBe(true);
        expect(fotos.datos.size).toBe(0);
    });

    it('si sus bytes ya no están, no se manda nada: se avisa y sale de la cola', async () => {
        const pedidos = servidorFalso([201]);

        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });
        fotos.datos.clear();

        const resultado = await vaciarCola();

        expect(pedidos).toEqual([]);
        expect(resultado.mensajesDescartados).toEqual([FOTO_SIN_BYTES]);
        expect(await leerCola()).toEqual([]);
        expect(await leerRetenidas()).toEqual([]);
    });
});

describe('al salir', () => {
    it('olvidarCola() borra también los bytes de las fotos', async () => {
        servidorFalso([422]);

        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });
        await vaciarCola();
        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: '33333333-3333-4333-8333-333333333333', conserva: true });

        expect(fotos.datos.size).toBe(2);

        await olvidarCola();

        expect(fotos.datos.size).toBe(0);
    });
});
```

Verificación:
bash "$S/verificar.sh" fotos-como-archivo 3 --rojo 'npx vitest run resources/app-terreno/foto-como-archivo-en-cola.test.ts'
bash "$S/verificar.sh" fotos-como-archivo 3 'npx vitest run resources/app-terreno/foto-como-archivo-en-cola.test.ts resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/cola.test.ts resources/app-terreno/cola-concurrencia.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/escritura-tras-salir.test.ts resources/app-terreno/turno-evidencia-sin-senal.test.ts resources/app-terreno/procedimiento-pendiente.test.ts'
bash "$S/verificar.sh" fotos-como-archivo 3 'node --test tests/js/api-cola.test.js tests/js/api-idempotencia.test.js'

Commit: `feat(terreno): la cola sin señal guarda la foto como Blob y la entrega como archivo`

## Tarea 4

**El envío directo (con señal) de la foto del procedimiento sale como archivo.**

`resources/app-terreno/turno.ts`:
- Agregar `comoArchivoSiTraeFoto` al import de `./api.js` (línea 29).
- En `enviarEvidencia()` (línea 1556), cambiar el `pedir` por:
```ts
        // Una foto viaja como ARCHIVO (multipart): en base64 dentro del JSON
        // pesaba un 33 % más por la red del móvil. Si se encola, la cola la
        // guarda aparte y la manda igual (`api.js`, `conLaFotoAparte`).
        const cuerpoDelEnvio = paraLaCola.conserva === true ? comoArchivoSiTraeFoto(cuerpo) : cuerpo;
        const datos = await pedir(destino, { method: 'POST', body: cuerpoDelEnvio, headers: { 'Idempotency-Key': paraLaCola.id_cliente } });
```
- El encolado de respaldo (`guardarEnLaCola(ruta, cuerpo, …)`) sigue recibiendo el JSON: `encolar()` lo convierte (Tarea 3).

`resources/app-terreno/terreno-nativo.js:494-500`: actualizar el docblock de `tomarFoto()`. La cámara sigue devolviendo el data URI (`CameraResultType.Base64`, a propósito: `Uri` deja un archivo en la caché de la cámara que `salir()` no borra). Antes de salir del teléfono se convierte en archivo (`api.js`). **No cambiar** `quality: 60` ni `width: 1280`.

Test nuevo, `resources/app-terreno/turno-foto-como-archivo.test.ts`. Prototipado: con el `turno.ts` de antes da 1 rojo y 1 verde; con el cambio, 2 verdes. Los mocks son los de `turno-galeria.test.ts`, con otro `tomarFoto`.
```ts
/**
 * @vitest-environment node
 *
 * La foto del procedimiento, enviada CON señal, viaja como archivo.
 *
 * El envío directo (`enviarEvidencia()` en `turno.ts`) mandaba el data URI
 * dentro del JSON: un 33 % más de bytes por 4G. Ahora sale como
 * `multipart/form-data` con la misma clave de idempotencia y los mismos
 * campos; si la central la rechaza, la foto sigue por enviar, como antes.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const BYTES = Uint8Array.from([0xff, 0xd8, 0xff, 0xe0, 0x10, 0x20, 0x30, 0x40, 0x50]);
const FOTO_DE_LA_CAMARA = vi.hoisted(() => 'data:image/jpeg;base64,/9j/4BAgMEBQ');

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'desconocido',
    pedirUbicacionDeFondo: async () => 'desconocido',
    abrirAjustesDeLaApp: async (): Promise<void> => {},
    permisoDeAvisos: async () => 'desconocido',
    pedirPermisoDeAvisos: async (): Promise<void> => {},
    vibrarAviso: async (): Promise<void> => {},
    tomarFoto: async () => FOTO_DE_LA_CAMARA,
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'desconocido',
    permisoDeMicrofono: async () => 'desconocido',
    pedirPermisoDeMicrofono: async () => 'desconocido',
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: false }),
    detenerGrabacion: async () => ({ tramos: 0 }),
    borrarTodoElAudio: async (): Promise<void> => {},
    borrarTramoDeAudio: async (): Promise<void> => {},
    leerTramoDeAudio: async () => '',
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

vi.mock('./tiempo-real.js', () => ({
    conectar: async () => null,
    escucharTurno: (): void => {},
    dejarTurno: (): void => {},
    estadoDeConexion: () => 'desconectado',
    escucharPatrullero: (): boolean => true,
    dejarPatrullero: (): void => {},
    alCambiarConexion: () => (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = {
    localStorage: new AlmacenDePrueba(),
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken } = await import('./api.js');
const { accionesDelTurno, escribir, leerEstado, restablecerParaPruebas } = await import('./turno.js');

const PROCEDIMIENTO = {
    id: 9,
    tipo: 'Ruido',
    permite_infraccion: false,
    pasos: [],
    folio: 'PRO-0009',
    estado: 'en_curso',
    estado_label: 'En curso',
    relato: null,
    direccion: null,
    iniciado_en: '2026-09-24T08:00:00-03:00',
    cerrado_en: null,
    derivaciones: [],
    infracciones: 0,
    fotos: 0,
    galeria: [],
    patentes: [],
};

interface Pedido {
    ruta: string;
    cuerpo: unknown;
    cabeceras: Record<string, string>;
}

function servidorFalso(estadoDeLaFoto = 201): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');
        pedidos.push({ ruta, cuerpo: opciones.body, cabeceras: (opciones.headers ?? {}) as Record<string, string> });

        if (ruta === 'procedimientos/9/fotos' && estadoDeLaFoto >= 400) {
            return { ok: false, status: estadoDeLaFoto, headers: { get: (): null => null }, json: async () => ({ message: 'La hora de captura es anterior al inicio de tu turno.' }) };
        }

        return { ok: true, status: 201, headers: { get: (): null => null }, json: async () => ({ procedimiento: { ...PROCEDIMIENTO, fotos: 1 } }) };
    };

    return pedidos;
}

beforeEach(async () => {
    restablecerParaPruebas();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
    escribir({ pantalla: 'turno', procedimiento: { ...PROCEDIMIENTO } });
});

afterEach(() => {
    vi.restoreAllMocks();
});

describe('enviar la foto del procedimiento con señal', () => {
    it('sale como formulario: la foto como archivo con sus bytes, la descripción y la hora de la toma', async () => {
        const pedidos = servidorFalso();

        await accionesDelTurno.fotoDelProcedimiento();
        const porEnviar = leerEstado().fotoPorEnviar;
        accionesDelTurno.describirFotoPorEnviar('  Parlante en la vereda  ');
        await accionesDelTurno.enviarFotoDelProcedimiento();

        const subida = pedidos.find((pedido) => pedido.ruta === 'procedimientos/9/fotos') as Pedido;
        const formulario = subida.cuerpo as FormData;

        expect(formulario).toBeInstanceOf(FormData);
        expect(new Uint8Array(await (formulario.get('foto') as Blob).arrayBuffer())).toEqual(BYTES);
        expect(formulario.get('descripcion')).toBe('Parlante en la vereda');
        expect(formulario.get('capturado_en')).toBe(porEnviar?.capturado_en);
        expect(subida.cabeceras['Idempotency-Key']).toBe(porEnviar?.id_cliente);
        expect(subida.cabeceras['Content-Type']).toBeUndefined();
        expect(leerEstado().fotoPorEnviar).toBeNull();
    });

    it('rechazada, la foto sigue por enviar y se avisa por qué', async () => {
        servidorFalso(422);

        await accionesDelTurno.fotoDelProcedimiento();
        await accionesDelTurno.enviarFotoDelProcedimiento();

        expect(leerEstado().fotoPorEnviar?.foto).toBe(FOTO_DE_LA_CAMARA);
        expect(leerEstado().aviso).toContain('anterior al inicio de tu turno');
    });
});
```

Verificación:
bash "$S/verificar.sh" fotos-como-archivo 4 --rojo 'npx vitest run resources/app-terreno/turno-foto-como-archivo.test.ts'
bash "$S/verificar.sh" fotos-como-archivo 4 'npx vitest run resources/app-terreno/turno-foto-como-archivo.test.ts resources/app-terreno/turno-galeria.test.ts resources/app-terreno/turno-evidencia-sin-senal.test.ts resources/app-terreno/turno-retomar-procedimiento.test.ts resources/app-terreno/ui/PantallaDeTurno.test.tsx'

Commit: `feat(terreno): la foto del procedimiento se envía como archivo cuando hay señal`

## Tarea 5

**B-4: una foto retenida vence a las 24 horas del rechazo.** Cerrar el turno ya la borraba antes, así que el plazo efectivo es «al cerrar el turno o a las 24 h, lo que ocurra primero».

Justificación:
1. El cierre del turno ya borra todo lo retenido: `turno.ts:4105-4127` y `salir()` → `olvidarCola()`, cubierto por `evidencia-en-cola.test.ts`, «olvidarCola() borra también las fotos retenidas». Lo que falta es el techo cuando la sesión sobrevive al turno.
2. 24 h es la misma ventana que ya usa el sistema para la evidencia que no alcanzó a salir (`custodia-de-audio.ts`, `VENTANA_DE_CUSTODIA_MS`) y que la idempotencia (`AccionIdempotente::TTL_SEGUNDOS`). Supera cualquier turno, así que da tiempo de reintentar dentro del turno y del siguiente día hábil.
3. Sólo vence lo **retenido**, que la central ya rechazó con un 4xx definitivo y sólo sale si el patrullero lo reintenta. **Nunca vence lo que está en la cola**: una foto esperando red, un 429 o un 5xx todavía puede entregarse sola. Tampoco vence la foto por enviar.
4. El patrullero ve en la lista cuándo se borra cada una, y al vencer recibe un aviso en texto. No se borra en silencio.

Cambios:
1. `resources/app-terreno/api.js`, antes de `retener()`:
```js
/**
 * Cuánto vive en el teléfono una foto que la central rechazó: 24 horas desde
 * el rechazo (hallazgo B-4, auditoría R5). Cerrar el turno ya la borra antes
 * (`salir()` → `olvidarCola()`); esto pone el techo cuando la sesión dura más
 * que el turno. Es la misma ventana que la custodia del audio
 * (`VENTANA_DE_CUSTODIA_MS`). Lo que espera señal en la COLA no vence nunca:
 * todavía se puede entregar solo.
 */
export const VIGENCIA_DE_RETENIDA_MS = 24 * 60 * 60 * 1000;

/** Hasta cuándo (ms) se guarda una retenida. Sin `retenidaEn` legible, ya venció. */
export function vencimientoDeRetenida(retenida) {
    return Number.isFinite(retenida?.retenidaEn) ? retenida.retenidaEn + VIGENCIA_DE_RETENIDA_MS : 0;
}

/**
 * Borra las fotos retenidas que pasaron su vigencia, con sus bytes. Devuelve
 * cuántas borró. No toca la cola. Sin sesión (o con otra) no hace nada.
 */
export async function podarRetenidasVencidas(ahora = Date.now(), generacionDeOrigen = generacion) {
    return enExclusiva(async () => {
        if (generacionDeOrigen !== generacion) {
            return 0;
        }

        const retenidas = await leerRetenidas();
        const vigentes = retenidas.filter((retenida) => vencimientoDeRetenida(retenida) > ahora);

        if (vigentes.length === retenidas.length) {
            return 0;
        }

        await Preferences.set({ key: CLAVE_RETENIDAS, value: JSON.stringify(vigentes) });

        for (const vencida of retenidas) {
            if (! vigentes.includes(vencida)) {
                await soltarFotoSiNadieLaUsa(vencida.foto_ref);
            }
        }

        return retenidas.length - vigentes.length;
    });
}
```
   Corregir también el comentario de las líneas 26-28 («No se borran solas»).
2. `resources/app-terreno/api.d.ts`, junto a `leerRetenidas`:
```ts
/** 24 h: cuánto vive en el teléfono una foto que la central rechazó. */
export declare const VIGENCIA_DE_RETENIDA_MS: number;

/** Hasta cuándo (ms) se guarda una retenida; 0 si no se sabe cuándo se retuvo. */
export declare function vencimientoDeRetenida(retenida: Pick<AccionRetenida, 'retenidaEn'>): number;

/** Borra las retenidas vencidas y sus bytes; devuelve cuántas. No toca la cola. */
export declare function podarRetenidasVencidas(ahora?: number, generacionDeOrigen?: number): Promise<number>;
```
3. `resources/app-terreno/cola.ts`:
   - Sumar `podarRetenidasVencidas` al import de `./api.js`.
   - Agregar:
```ts
/** Borra las fotos retenidas de hace más de 24 h (B-4); devuelve cuántas. */
export async function podarRetenidas(generacion?: number): Promise<number> {
    return podarRetenidasVencidas(Date.now(), generacion);
}
```
4. `resources/app-terreno/procedimiento-pendiente.ts`, en `TEXTOS_DE_EVIDENCIA` (línea 337), antes de `fotoRetenida`:
```ts
    retenidaVencida: (n: number): string =>
        n === 1
            ? 'Se borró del teléfono 1 foto que la central rechazó hace más de 24 horas.'
            : `Se borraron del teléfono ${n} fotos que la central rechazó hace más de 24 horas.`,
```
5. `resources/app-terreno/turno.ts`:
   - Sumar `podarRetenidas` al import de `./cola.js` y `vencimientoDeRetenida` al de `./api.js`.
   - En `FotoRetenida` (línea 523), agregar `/** Cuándo se borra sola del teléfono, ISO-8601 (24 h desde el rechazo). */ vence_en?: string | null;`.
   - En `refrescarRetenidas()` (línea 1458), al comienzo:
```ts
    const generacion = generacionDeSesion();
    // Antes de dibujarlas, las vencidas se van (B-4): 24 h desde el rechazo.
    const vencidas = await podarRetenidas(generacion);
    const retenidas = await fotosRetenidasEnElTelefono();

    if (salioDesde(generacion)) {
        return;
    }

    if (vencidas > 0) {
        mostrarAviso(TEXTOS_DE_EVIDENCIA.retenidaVencida(vencidas));
    }
```
   - En el `map`, sumar `vence_en: Number.isFinite(retenida.retenidaEn) ? new Date(vencimientoDeRetenida(retenida)).toISOString() : null,`.
   - En el manejo del resultado del vaciado (línea 4877), cambiar `if (retenidas > 0)` por `if (retenidas > 0 || estado.fotosRetenidas.length > 0)`, con el comentario «así vencen aunque la app pase días abierta sin reiniciarse».
6. `resources/app-terreno/ui/FotosRetenidas.tsx`:
   - Docblock: ya no «no se borra sola». Se borra a las 24 h del rechazo, o antes si se cierra el turno.
   - Texto de ayuda: `Se borra sola 24 horas después del rechazo: reinténtala antes o descártala.`, con salto de línea en el JSX en el mismo lugar del original: `… 24 horas después` / `del rechazo: …`.
   - Debajo de `Motivo: …`, agregar `{cuandoSeBorra(foto.vence_en) === '' ? null : <p className="campo__ayuda">Se borra del teléfono el {cuandoSeBorra(foto.vence_en)}.</p>}`.
   - Helper armado a mano. No usar `toLocaleString`: con ICU de Node 22 da «18/11, 10:05», y el formato corto cambia entre versiones.
```tsx
/**
 * Cuándo se borra sola, como «20-11 a las 10:05» en la hora del teléfono;
 * vacío si no se sabe. Armado a mano y no con `toLocaleString`: el formato
 * corto de fecha cambia entre versiones de ICU (WebView, Node).
 */
function cuandoSeBorra(venceEn: string | null | undefined): string {
    const fecha = new Date(venceEn ?? '');

    if (venceEn === null || venceEn === undefined || Number.isNaN(fecha.getTime())) {
        return '';
    }

    const dos = (numero: number): string => String(numero).padStart(2, '0');

    return `${dos(fecha.getDate())}-${dos(fecha.getMonth() + 1)} a las ${dos(fecha.getHours())}:${dos(fecha.getMinutes())}`;
}
```
   El texto nuevo usa la clase `campo__ayuda`, que ya existe con su contraste. No hay controles nuevos: foco, teclado y área táctil quedan como estaban.
7. `resources/app-terreno/ui/FotosRetenidas.test.tsx`:
   - Agregar `import type { FotoRetenida } from '../turno';` y tipar `const FOTOS: FotoRetenida[] = [`. Sin esto, `tsc` rechaza `vence_en`.
   - Reemplazar el caso `'dice que no se borra sola'` por los dos de abajo.
```tsx
    it('dice que se borra sola a las 24 horas del rechazo (B-4)', () => {
        pintar();

        expect(screen.getByText(/Se borra sola 24 horas después\s+del rechazo: reinténtala antes o descártala\./)).toBeTruthy();
    });

    it('cada foto dice cuándo se borra del teléfono, en texto', () => {
        pintar([{ ...FOTOS[0], vence_en: '2026-11-18T10:05:00-03:00' }, FOTOS[1]]);

        expect(screen.getByText('Se borra del teléfono el 18-11 a las 10:05.')).toBeTruthy();
        // Sin fecha conocida no inventa una.
        expect(screen.getAllByText(/Se borra del teléfono el/)).toHaveLength(1);
    });
```

Test nuevo, `resources/app-terreno/retenidas-con-vencimiento.test.ts`. Prototipado: 6 verdes.
```ts
/**
 * @vitest-environment node
 *
 * B-4 (auditoría R5): LAS FOTOS RECHAZADAS NO SE GUARDAN SIN PLAZO.
 *
 * Una foto que la central rechazó de plano queda retenida en el teléfono para
 * que el patrullero la reintente o la descarte. Cerrar el turno ya la borra
 * (`salir()` → `olvidarCola()`); lo que faltaba era un techo cuando la sesión
 * dura más que el turno: 24 horas desde el rechazo. Lo que espera señal en la
 * COLA no vence: todavía puede entregarse solo.
 */
import { afterEach, beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = { localStorage: new AlmacenDePrueba(), addEventListener(): void {}, removeEventListener(): void {} };

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { encolar, guardarServidor, guardarToken, invalidarSesion, leerCola, leerRetenidas, olvidarEsperas, podarRetenidasVencidas, vaciarCola, VIGENCIA_DE_RETENIDA_MS, vencimientoDeRetenida } =
    await import('./api.js');
const { fijarAlmacenDeFotos } = await import('./fotos-en-el-telefono.js');

const HORA = 60 * 60 * 1000;
const CLAVE = '22222222-2222-4222-8222-222222222222';
const CUERPO = JSON.stringify({ foto: 'data:image/jpeg;base64,/9j/4BAgMEBQ', descripcion: null, capturado_en: null, latitud: null, longitud: null });

const fotos = new Map<string, Blob>();

function servidorQueRechaza(): void {
    (globalThis as Record<string, unknown>).fetch = async () => ({
        ok: false,
        status: 422,
        headers: { get: (): null => null },
        json: async () => ({ message: 'La hora de captura es anterior al inicio de tu turno.' }),
    });
}

/** Una foto rechazada AHORA: queda retenida con sus bytes. */
async function retenerUnaFoto(): Promise<number> {
    servidorQueRechaza();
    await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });
    await vaciarCola();

    const [retenida] = await leerRetenidas();

    return retenida.retenidaEn;
}

beforeEach(async () => {
    (globalThis as Record<string, unknown>).window = { localStorage: new AlmacenDePrueba(), addEventListener(): void {}, removeEventListener(): void {} };
    fotos.clear();
    fijarAlmacenDeFotos({
        guardar: async (id: string, blob: Blob) => fotos.set(id, blob),
        leer: async (id: string) => fotos.get(id),
        borrar: async (id: string) => fotos.delete(id),
        borrarTodo: async () => fotos.clear(),
        ids: async () => [...fotos.keys()],
    });
    olvidarEsperas();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

afterEach(() => {
    fijarAlmacenDeFotos(undefined);
});

describe('el plazo de una foto retenida', () => {
    it('son 24 horas desde el rechazo', async () => {
        const retenidaEn = await retenerUnaFoto();

        expect(VIGENCIA_DE_RETENIDA_MS).toBe(24 * HORA);
        expect(vencimientoDeRetenida({ retenidaEn })).toBe(retenidaEn + 24 * HORA);
    });

    it('antes de las 24 horas sigue ahí, con sus bytes: todavía se puede reintentar', async () => {
        const retenidaEn = await retenerUnaFoto();

        expect(await podarRetenidasVencidas(retenidaEn + 23 * HORA)).toBe(0);
        expect(await leerRetenidas()).toHaveLength(1);
        expect(fotos.has(CLAVE)).toBe(true);
    });

    it('pasadas las 24 horas se borra, con sus bytes, y dice cuántas borró', async () => {
        const retenidaEn = await retenerUnaFoto();

        expect(await podarRetenidasVencidas(retenidaEn + 24 * HORA + 1)).toBe(1);
        expect(await leerRetenidas()).toEqual([]);
        expect(fotos.size).toBe(0);
    });

    it('lo que espera señal en la cola no vence: todavía puede entregarse solo', async () => {
        await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: CUERPO, id_cliente: CLAVE, conserva: true });

        expect(await podarRetenidasVencidas(Date.now() + 48 * HORA)).toBe(0);
        expect(await leerCola()).toHaveLength(1);
        expect(fotos.has(CLAVE)).toBe(true);
    });

    it('una retenida sin fecha legible se trata como vencida', async () => {
        await retenerUnaFoto();
        const [retenida] = await leerRetenidas();

        expect(vencimientoDeRetenida({ ...retenida, retenidaEn: Number.NaN })).toBe(0);
    });

    it('tras salir() no toca nada: lo de la sesión anterior ya lo borró olvidarCola()', async () => {
        const retenidaEn = await retenerUnaFoto();
        const generacionVieja = (await import('./api.js')).generacionDeSesion();

        invalidarSesion();

        expect(await podarRetenidasVencidas(retenidaEn + 48 * HORA, generacionVieja)).toBe(0);
        expect(await leerRetenidas()).toHaveLength(1);
    });
});
```

Test nuevo, `resources/app-terreno/turno-retenidas-vencen.test.ts`. Prototipado: 2 verdes. Los mocks son los mismos de `turno-galeria.test.ts`, copiados tal cual, incluido `tomarFoto: async () => 'data:image/jpeg;base64,FOTO-NUEVA'`.
```ts
/**
 * @vitest-environment node
 *
 * B-4 en la pantalla: una foto retenida dice cuándo se borra, y al vencer
 * (24 h desde el rechazo) se va del teléfono y el patrullero lo lee en un
 * aviso, no en silencio.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'desconocido',
    pedirUbicacionDeFondo: async () => 'desconocido',
    abrirAjustesDeLaApp: async (): Promise<void> => {},
    permisoDeAvisos: async () => 'desconocido',
    pedirPermisoDeAvisos: async (): Promise<void> => {},
    vibrarAviso: async (): Promise<void> => {},
    tomarFoto: async () => 'data:image/jpeg;base64,FOTO-NUEVA',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'desconocido',
    permisoDeMicrofono: async () => 'desconocido',
    pedirPermisoDeMicrofono: async () => 'desconocido',
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: false }),
    detenerGrabacion: async () => ({ tramos: 0 }),
    borrarTodoElAudio: async (): Promise<void> => {},
    borrarTramoDeAudio: async (): Promise<void> => {},
    leerTramoDeAudio: async () => '',
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

vi.mock('./tiempo-real.js', () => ({
    conectar: async () => null,
    escucharTurno: (): void => {},
    dejarTurno: (): void => {},
    estadoDeConexion: () => 'desconectado',
    escucharPatrullero: (): boolean => true,
    dejarPatrullero: (): void => {},
    alCambiarConexion: () => (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = {
    localStorage: new AlmacenDePrueba(),
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { encolar, guardarServidor, guardarToken, leerRetenidas, olvidarEsperas, vaciarCola } = await import('./api.js');
const { accionesDelTurno, escribir, leerEstado, restablecerParaPruebas } = await import('./turno.js');

const HORA = 60 * 60 * 1000;
const CLAVE = '22222222-2222-4222-8222-222222222222';

/** Una foto que la central rechaza de plano: queda retenida. */
async function retenerUnaFoto(): Promise<number> {
    (globalThis as Record<string, unknown>).fetch = async () => ({
        ok: false,
        status: 422,
        headers: { get: (): null => null },
        json: async () => ({ message: 'La hora de captura es anterior al inicio de tu turno.' }),
    });

    await encolar({ ruta: 'procedimientos/9/fotos', cuerpo: JSON.stringify({ foto: 'data:image/jpeg;base64,X', descripcion: 'Parlante' }), id_cliente: CLAVE, conserva: true });
    await vaciarCola();

    return (await leerRetenidas())[0].retenidaEn;
}

beforeEach(async () => {
    restablecerParaPruebas();
    olvidarEsperas();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
    escribir({ pantalla: 'turno', patrulla: { id: 1, codigo: 'M-01', disponible: true } as never });
});

afterEach(() => {
    vi.restoreAllMocks();
});

describe('las fotos retenidas en la pantalla', () => {
    it('antes de vencer se listan con la hora en que se borran', async () => {
        const retenidaEn = await retenerUnaFoto();

        vi.spyOn(Date, 'now').mockReturnValue(retenidaEn + 23 * HORA);
        await accionesDelTurno.restaurarEvidenciaLocal();

        expect(leerEstado().fotosRetenidas).toHaveLength(1);
        expect(leerEstado().fotosRetenidas[0].vence_en).toBe(new Date(retenidaEn + 24 * HORA).toISOString());
    });

    it('vencidas, se borran del teléfono y se avisa cuántas', async () => {
        const retenidaEn = await retenerUnaFoto();

        vi.spyOn(Date, 'now').mockReturnValue(retenidaEn + 25 * HORA);
        await accionesDelTurno.restaurarEvidenciaLocal();

        expect(leerEstado().fotosRetenidas).toEqual([]);
        expect(await leerRetenidas()).toEqual([]);
        expect(leerEstado().aviso).toBe('Se borró del teléfono 1 foto que la central rechazó hace más de 24 horas.');
    });
});
```

Verificación:
bash "$S/verificar.sh" fotos-como-archivo 5 --rojo 'npx vitest run resources/app-terreno/retenidas-con-vencimiento.test.ts resources/app-terreno/turno-retenidas-vencen.test.ts resources/app-terreno/ui/FotosRetenidas.test.tsx'
bash "$S/verificar.sh" fotos-como-archivo 5 'npx vitest run resources/app-terreno/retenidas-con-vencimiento.test.ts resources/app-terreno/turno-retenidas-vencen.test.ts resources/app-terreno/ui/FotosRetenidas.test.tsx resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/turno-evidencia-sin-senal.test.ts resources/app-terreno/sin-voseo.test.ts resources/app-terreno/ui/PantallaDeTurno.test.tsx'
bash "$S/verificar.sh" fotos-como-archivo 5 'npx tsc --noEmit'

Commit: `fix(terreno): las fotos rechazadas vencen en el teléfono a las 24 horas (B-4)`

## Tarea 6

**Documentación y CHANGELOG.**

1. `CHANGELOG.md`, bajo `## [Sin publicar]`, agregar en `### Agregado` una viñeta que empiece exactamente con `- **La foto del procedimiento viaja como archivo, no en base64.**`. Debe decir:
   - La app nueva manda y guarda la foto de evidencia del procedimiento como archivo: un 25 % menos de bytes por foto en la red del móvil (unos 66 KB en una foto de 200 KB) y fuera de la memoria de `Preferences`.
   - El servidor acepta los dos formatos y los APK ya instalados siguen funcionando sin cambios.
   - Las fotos que la central rechazó se borran solas del teléfono 24 horas después del rechazo, o al cerrar el turno; la app avisa cuándo.
   - **Al desplegar:** no hay migraciones, variables ni interruptores. Desplegar el servidor ANTES de publicar el APK nuevo.
   - Candados: `tests/Feature/FotoDeProcedimientoComoArchivoTest.php`, `resources/app-terreno/fotos-en-el-telefono.test.ts`, `resources/app-terreno/foto-como-archivo-en-cola.test.ts`, `resources/app-terreno/turno-foto-como-archivo.test.ts`, `resources/app-terreno/retenidas-con-vencimiento.test.ts`, `resources/app-terreno/turno-retenidas-vencen.test.ts`.
2. `docs/DESPLIEGUE.md`, dentro de `## La app de terreno (APK)`: agregar después de `### Teléfonos de la app de terreno` y antes de `### El canal autónomo…` una subsección `### La foto del procedimiento como archivo` con:
   - **Orden.** Primero el servidor, porque acepta los dos formatos. Después el APK.
     - Un APK nuevo contra un servidor viejo recibe 422 en cada foto. Con señal, la foto queda «por enviar»; desde la cola, queda retenida (24 h).
     - Vuelta atrás del servidor: no volver a una versión anterior a este cambio mientras haya APK nuevos en la flota.
   - **Antes de repartir el APK, en un teléfono real (APK `prueba`):**
     - Sacar una foto con señal y verla en la galería del procedimiento.
     - Sacar otra en modo avión, cerrar la app a la fuerza, reabrirla, volver a tener señal y comprobar que llega.
     - Hacer rechazar una foto (por ejemplo, con `capturado_en` anterior al turno) y ver la línea «Se borra del teléfono el …».
     - Cerrar el turno y comprobar en `chrome://inspect` → Application → IndexedDB `terreno-fotos` que quedó vacío.
     - Nada de esto se probó fuera de Node: el almacén IndexedDB real no tiene test automático, porque `jsdom` y Node no traen IndexedDB.
   - **Qué no cambia:** el cierre de incidente con foto y la foto del odómetro siguen en base64.

Verificación:
bash "$S/verificar.sh" fotos-como-archivo 6 --rojo 'grep -q "La foto del procedimiento viaja como archivo, no en base64" CHANGELOG.md && grep -q "### La foto del procedimiento como archivo" docs/DESPLIEGUE.md'
bash "$S/verificar.sh" fotos-como-archivo 6 'grep -q "La foto del procedimiento viaja como archivo, no en base64" CHANGELOG.md && grep -q "### La foto del procedimiento como archivo" docs/DESPLIEGUE.md'

Commit: `docs(terreno): orden de despliegue y prueba en teléfono de la foto como archivo`

## Tarea final

Cada comando con bash "$S/verificar.sh" fotos-como-archivo final '<cmd>':
bash "$S/verificar.sh" fotos-como-archivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" fotos-como-archivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" fotos-como-archivo final 'npm run test:js'
bash "$S/verificar.sh" fotos-como-archivo final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" fotos-como-archivo final 'npx tsc --noEmit'
bash "$S/verificar.sh" fotos-como-archivo final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" fotos-como-archivo final './vendor/bin/pint --test'
bash "$S/verificar.sh" fotos-como-archivo final 'red-team-fuzzer .'
bash "$S/verificar.sh" fotos-como-archivo final 'universal-pattern-detector --with-semgrep .'

(No toca la UI pública ni la consola: no hay specs de Playwright afectados. La app de terreno no tiene E2E en `seg-e2e.sh`.)

## Fuera de alcance

- **La foto del cierre de incidente** (`turno.ts:3151`, `POST incidentes/{id}/resolver`) **y la del odómetro** (`turno.ts:4150`, `POST turno/cerrar`) siguen en base64 dentro del JSON. Pasan por `PatrulleroController::resolver()` y `::cerrarTurno()`, que decodifican antes de autorizar y escriben después (`FotoDeTerreno::decodificar` + `escribir`). Moverlas a multipart es otro plan con el mismo patrón.
- **La vista previa por enviar** (`foto-por-enviar.ts`, `Preferences`) sigue en base64: es una sola foto a la vez. Pasarla al almacén de fotos toca el arranque, la UI y `salir()`. Plan aparte si se quiere.
- **Cifrar las fotos en el teléfono** (Keystore/`TramosCifrados` o WebCrypto con clave no exportable). Hoy no se cifra ni en `Preferences` ni en IndexedDB. B-4 se trata con el vencimiento; el cifrado es una decisión de César.
- **Registrar en el servidor el borrado de una retenida vencida** (como la custodia del audio). Necesita un endpoint nuevo. Decisión de César o de Jurídica.
- **Agregar `@capacitor/filesystem`** o un plugin nativo. No hace falta: IndexedDB viene en el WebView.
- **Test automático del adaptador IndexedDB real.** Necesitaría `fake-indexeddb` (dependencia de desarrollo nueva y código de terceros por auditar) o un E2E en Chromium. Queda como prueba manual en teléfono (Tarea 6).
- **Un interruptor Pennant para el formato.** El repo dice que la app de terreno no tiene interruptor (`docs/DESPLIEGUE.md`, «Vuelta atrás = reinstalar el APK anterior»). La convivencia en el servidor es permanente. Si César quiere un interruptor, es una decisión suya.
- Cambiar la resolución (1280 px) o la calidad (60) de la cámara.

PLAN_LISTO
