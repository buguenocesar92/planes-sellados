# Fase 4.5: terreno, ronda 2 — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** cerrar lo del APK que se nota en el primer turno: fotos con cadena de custodia y sin EXIF, llamar a la central, versión y ayuda, distancia y minutos hasta el incidente, estado de señal honesto, aviso que insiste, «lo de hoy», batería, tema, trío anunciado, galería del procedimiento, cierre sin teclear (desenlace + respuestas rápidas), texto del cierre sin señal y revocación desde el panel.

**Architecture:** la API de terreno **se agranda, no cambia**: cada clave nueva es opcional para el APK anterior y `ContratoDeTiposDeTerrenoTest` obliga a reflejarla en `tipos.ts`. Lo de servidor y panel se despliega **antes** que el APK. Todo lo del teléfono cabe en una release firmada.

**Tech Stack:** PHP 8.5, Laravel 13.30, Filament 5.7, Capacitor 8 (`@capacitor/geolocation`, `@capacitor/local-notifications`, `@capacitor/app` ya instalados; **cero dependencias nuevas**), React 19 sin Inertia (APK), Vitest, Pest 4, PHPStan 8.

**Spec:** `docs/superpowers/specs/2026-09-22-fase4-5-terreno-ronda-2-design.md`

---

## Global Constraints

- Las de la Fase 4.3 (idioma, commits, `.env.example` por `printf`, SQL de revisión por migración, Pest/Vitest en verde por tarea, nada de push).
- **Contrato de terreno:** ninguna ruta existente cambia su forma; solo se agregan claves opcionales y rutas nuevas. `ContratoDeTiposDeTerrenoTest` y `tipos.ts` se actualizan en la misma tarea que el servidor.
- **Un campo nuevo en el store del APK va también a `estadoDeUnTurnoUsado()`** de `borrado-al-salir.test.ts`, o el candado 21.719 no lo cobra.
- Nada del cliente decide hosts: OSRM, el número de la central y la versión mínima salen de `config/`.
- Orden: carril **S** (servidor: T1, T2, T3, T4, T6, T8, T11, T13) y carril **A** (app: T5, T7, T9, T10, T12) en paralelo por archivos disjuntos; T9 y T12 esperan a T3 y T11 respectivamente (consumen claves nuevas).

### APIs verificadas al escribir este plan

| API | Dónde | Nota |
|---|---|---|
| `FotoDeTerreno::decodificar()/escribir()/guardar()` | `app/Services/Terreno/FotoDeTerreno.php:89,126,150` | `escribir()` hoy devuelve `string` (ruta) |
| GD en la imagen | `Dockerfile:34` (`gd`) | `imagecreatefromstring`, `imagejpeg`, `imagepng`, `imagewebp` |
| `PatrulleroController::marcaDeCaptura()` | `:427` | valida futuro y anterior al turno |
| `Vehiculo::registrarPosicion()` | `app/Models/Vehiculo.php:213` | `posiciones()->create([...])` |
| `PosicionVehiculo` | columnas `vehiculo_id, turno_id, user_id, latitud, longitud, registrado_en` | agregar `bateria` |
| `OsrmProximidad` | `app/Services/Despacho/OsrmProximidad.php` | `table/v1/car`, `config('despacho.osrm_url')`, timeout `osrm_timeout_s` |
| `Despachador::resolver(Incidente, User, ?string $nota)` | `:173` | agregar `?Desenlace $desenlace = null` |
| `LocalNotifications.schedule({notifications:[{id, schedule:{at}}]})` y `.cancel({notifications:[{id}]})` | `@capacitor/local-notifications` 8.2 | `schedule.at: Date` |
| `EstadoDespacho` | `app/Enums/EstadoDespacho.php` | `Disponible, EnCamino, EnSitio, FueraServicio` |
| `VehiculosTable` «Última posición» | `app/Filament/Resources/Vehiculos/Tables/VehiculosTable.php:44` | `->since()` |
| `RevocarTokensDeTerreno` | `app/Console/Commands/RevocarTokensDeTerreno.php:76` | opciones `--patrullero --motivo --por --forzar --seco` |

---

## Entorno

El de la Fase 4.3 (mismo prefijo docker, mismos comandos). Para el APK: `npm --prefix /home/cesar/Dev/seguridad-nivelar run app:build`, `npm --prefix /home/cesar/Dev/seguridad-nivelar/e2e run test:bundle` (línea base 30). Build Android local: `nvm use 22` antes de `npx cap sync android`.

---

### Task 1: Cadena de custodia de la foto: sin EXIF, con `sha256` y sello de captura (servidor)

**Modelo sugerido: Haiku.**

**Files:**
- Modify: `app/Services/Terreno/FotoDeTerreno.php`
- Create: `database/migrations/2026_09_22_130000_agregar_custodia_a_fotos_de_terreno.php`
- Modify: `app/Models/ProcedimientoFoto.php`, `app/Models/Incidente.php` (`$fillable`)
- Modify: `app/Http/Controllers/Api/ProcedimientoController.php` (`adjuntarFoto`, ~línea 195) y `PatrulleroController.php` (`resolver`, ~línea 320; `cerrarTurno`, ~línea 176)
- Modify: `config/despacho.php` (`fotos_dias`: incidentes y procedimientos → 180)
- Modify: `docs/privacidad/decisiones-del-municipio.md` (decisión 9: retención de fotos)
- Create: `tests/Feature/CustodiaDeFotosTest.php`

**Step 1: test en ROJO.**

```php
<?php

declare(strict_types=1);

use App\Services\Terreno\FotoDeTerreno;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

/** Un JPEG de 8×8 con un bloque EXIF que trae GPS y modelo, generado con GD + una cabecera APP1 a mano. */
function jpegConExif(): string
{
    $imagen = imagecreatetruecolor(8, 8);
    ob_start();
    imagejpeg($imagen, null, 90);
    $jpeg = (string) ob_get_clean();
    imagedestroy($imagen);

    // APP1 Exif mínimo: "Exif\0\0" + TIFF little-endian con un IFD0 de una entrada (Make = "Prueba").
    $tiff = "II*\x00\x08\x00\x00\x00"."\x01\x00"."\x0f\x01\x02\x00\x07\x00\x00\x00\x1a\x00\x00\x00"."\x00\x00\x00\x00"."Prueba\x00";
    $app1 = "Exif\x00\x00".$tiff;
    $segmento = "\xFF\xE1".pack('n', strlen($app1) + 2).$app1;

    // Insertar tras el SOI (FFD8).
    return substr($jpeg, 0, 2).$segmento.substr($jpeg, 2);
}

it('la foto guardada no conserva EXIF y su sha256 es el del binario guardado', function () {
    Storage::fake('privado');
    $original = jpegConExif();
    expect(@exif_read_data('data://image/jpeg;base64,'.base64_encode($original)))->toHaveKey('Make');

    $resultado = FotoDeTerreno::escribir($original, FotoDeTerreno::CARPETA_PROCEDIMIENTOS);

    $guardado = Storage::disk('privado')->get($resultado['ruta']);
    expect($guardado)->not->toBeNull()
        ->and(@exif_read_data('data://image/jpeg;base64,'.base64_encode((string) $guardado)))->not->toHaveKey('Make')
        ->and($resultado['sha256'])->toBe(hash('sha256', (string) $guardado))
        ->and($resultado['sha256'])->not->toBe(hash('sha256', $original));
});

it('conserva el formato: png sigue png y webp sigue webp', function () {
    Storage::fake('privado');
    $imagen = imagecreatetruecolor(4, 4);
    ob_start();
    imagepng($imagen);
    $png = (string) ob_get_clean();

    $resultado = FotoDeTerreno::escribir($png, FotoDeTerreno::CARPETA_INCIDENTES);
    expect($resultado['ruta'])->toEndWith('.png');
});
```

**Step 2: `FotoDeTerreno::escribir()`** pasa a devolver `array{ruta: string, sha256: string}` y re-codifica:

```php
    /**
     * Escribe en el disco privado un binario que YA pasó por `decodificar()`.
     *
     * Se RE-CODIFICA con GD antes de escribir: es lo que elimina el EXIF (GPS,
     * modelo del teléfono, hora) sin una dependencia nueva. Una foto con el GPS
     * del patrullero adentro es un dato personal que viajaría con cada oficio
     * al que se adjunte. El `sha256` es el del binario GUARDADO -no el del
     * original-, porque ése es el que se va a servir y a entregar.
     *
     * @return array{ruta: string, sha256: string}
     */
    public static function escribir(string $binario, string $carpeta): array
    {
        $tipo = self::tipoReal($binario) ?? 'image/jpeg';
        $limpio = self::sinMetadatos($binario, $tipo);
        $extension = match ($tipo) {
            'image/png' => 'png',
            'image/webp' => 'webp',
            default => 'jpg',
        };

        $ruta = trim($carpeta, '/').'/'.Str::ulid()->toString().'.'.$extension;

        Storage::disk('privado')->put($ruta, $limpio);

        return ['ruta' => $ruta, 'sha256' => hash('sha256', $limpio)];
    }

    /** Re-codifica con GD: sale la imagen, se quedan fuera EXIF, ICC y XMP. */
    private static function sinMetadatos(string $binario, string $tipo): string
    {
        $imagen = @imagecreatefromstring($binario);

        if ($imagen === false) {
            throw new InvalidArgumentException('La foto no se pudo leer.');
        }

        ob_start();

        match ($tipo) {
            'image/png' => imagepng($imagen, null, 6),
            'image/webp' => imagewebp($imagen, null, 88),
            default => imagejpeg($imagen, null, 88),
        };

        $salida = (string) ob_get_clean();
        imagedestroy($imagen);

        if ($salida === '') {
            throw new InvalidArgumentException('La foto no se pudo volver a codificar.');
        }

        return $salida;
    }
```

`guardar()` devuelve el mismo array. **Llamadores** (`grep -rn "FotoDeTerreno::escribir\|FotoDeTerreno::guardar" app/`): `ProcedimientoController::adjuntarFoto()` guarda `ruta` y `sha256` en la fila (+ `capturado_en` validado con el patrón `marcaDeCaptura()` si viene); `PatrulleroController::resolver()` guarda `foto_cierre_path` y `foto_cierre_sha256`; `cerrarTurno()` guarda `odometro_foto_path` y su `sha256` si la tabla lo admite (si no hay columna en `turno_vehiculos`, agregarla en la misma migración).

**Step 3: migración** `agregar_custodia_a_fotos_de_terreno`: `procedimiento_fotos`: `char('sha256', 64)->nullable()->after('ruta')`, `timestamp('capturado_en')->nullable()->after('sha256')`, `string('descripcion', 140)->nullable()->after('capturado_en')` (T10 la usa); `incidentes`: `char('foto_cierre_sha256', 64)->nullable()->after('foto_cierre_path')`. `fillable` + casts. `config/despacho.php`: `CARPETA_INCIDENTES => 180`, `CARPETA_PROCEDIMIENTOS => 180` con comentario (E-J4, Ley 21.802) y decisión 9 en privacidad.

**Step 4: VERDE**, `grep -rn "escribir(\|guardar(" tests/` para los tests que esperaban `string`. PHPStan (el tipo de retorno cambió). SQL de revisión.

**Commit:** `Cadena de custodia de la foto de terreno: se re-codifica al escribir (fuera el EXIF), se guarda su sha256 y el sello de captura del telefono; las fotos de evidencia se conservan 180 dias`.

---

### Task 2: El número de la central y la versión mínima viajan en `GET /turno`

**Modelo sugerido: Haiku.**

**Files:**
- Modify: `config/despacho.php` (`telefono_central`), `.env.example` (append)
- Modify: `app/Http/Controllers/Api/PatrulleroController.php` (`turno()`, los dos `return`)
- Modify: `resources/app-terreno/tipos.ts` (`RespuestaDeTurno.central`)
- Modify: `tests/Feature/ContratoDeTiposDeTerrenoTest.php` si compara claves de primer nivel
- Create: `tests/Feature/CentralEnElTurnoTest.php`

**Test en ROJO:**

```php
it('el turno trae el teléfono de la central, con y sin turno abierto', function () {
    config(['despacho.telefono_central' => '+56722471200']);
    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);
    Sanctum::actingAs($patrullero, ['terreno']);

    $this->getJson('/api/patrullero/turno')->assertOk()->assertJsonPath('central.telefono', '+56722471200');
});

it('sin número configurado viaja null y la app no dibuja el botón', function () {
    config(['despacho.telefono_central' => '']);
    // …mismo patrullero…
    $this->getJson('/api/patrullero/turno')->assertJsonPath('central.telefono', null);
});
```

**Implementación:** `config/despacho.php`: `'telefono_central' => env('DESPACHO_TELEFONO_CENTRAL', ''),` con docblock (E-O5). `.env.example`: `printf '\n# Numero de la central, para el boton Llamar de la app de terreno (vacio = sin boton).\nDESPACHO_TELEFONO_CENTRAL=\n' >> …`. En `turno()`, los dos `response()->json([...])` suman `'central' => ['telefono' => ((string) config('despacho.telefono_central')) !== '' ? (string) config('despacho.telefono_central') : null]`. `tipos.ts`: `central?: { telefono: string | null }` en `RespuestaDeTurno`. **Ojo con `ContratoDeTiposDeTerrenoTest`**: si compara las claves del caso sin turno contra una lista cerrada («conserva sus tres claves exactas»), actualizarla a cuatro.

**Commit:** `El telefono de la central viaja en el turno desde la configuracion del servidor: la app tendra un boton Llamar sin hornear ningun numero en el APK`.

---

### Task 3: Ruta hasta el incidente por OSRM (M2), y el ETA en el panel

**Modelo sugerido: Haiku.**

**Files:**
- Create: `app/Services/Despacho/OsrmRuta.php`
- Modify: `app/Http/Controllers/Api/PatrulleroController.php` (`ruta()`)
- Modify: `routes/api.php` (`GET /incidentes/{incidente}/ruta` dentro del grupo con turno)
- Create: `app/Support/Salud/OsrmCheck.php` + registro en `AppServiceProvider` (junto a `TranscriptorCheck`)
- Modify: `resources/app-terreno/tipos.ts` (`RutaAlIncidente`)
- Create: `tests/Feature/RutaAlIncidenteTest.php`

**Step 0 (M2, se pega en el reporte):** `<prefijo> exec -T app sh -c 'curl -s "http://osrm:5000/route/v1/car/-70.7297,-34.0664;-70.7200,-34.0700?overview=false" | head -c 300'`. Si responde `"code":"Ok"`, OSRM tiene el extracto cargado en desarrollo; si no, correr `docker/osrm/preparar-datos.sh` primero y anotarlo en `docs/DESPLIEGUE.md` como prerrequisito de esta fase en producción.

**Test en ROJO** (con `Http::fake()` sobre `*/route/v1/*`):

```php
it('devuelve distancia, duración y geometría desde la última posición del móvil', function () {
    Http::fake(['*/route/v1/*' => Http::response(['code' => 'Ok', 'routes' => [['distance' => 1850.4, 'duration' => 312.0, 'geometry' => 'abc']]])]);
    [$patrullero, $turno, $incidente] = incidenteAsignadoA(/* … helper existente de ApiPatrulleroTest … */);
    $turno->vehiculoActual()?->registrarPosicion(-34.07, -70.72, $turno, null);

    $this->getJson("/api/patrullero/incidentes/{$incidente->id}/ruta")
        ->assertOk()
        ->assertJsonPath('ruta.distancia_m', 1850)
        ->assertJsonPath('ruta.duracion_s', 312)
        ->assertJsonPath('ruta.geometria', 'abc');
});

it('sin OSRM responde 503 y un mensaje, no un 500', function () {
    Http::fake(['*/route/v1/*' => Http::response('', 502)]);
    // …
    $this->getJson("/api/patrullero/incidentes/{$incidente->id}/ruta")->assertStatus(503)->assertJsonPath('mensaje', 'No se pudo calcular la ruta ahora. Usa «Cómo llegar».');
});

it('sin posición del móvil o sin coordenadas del incidente responde 422', function () { /* … */ });

it('un incidente de otra patrulla da 403', function () { /* exigirQueSeaDeLaPatrulla */ });
```

**`OsrmRuta.php`** (calcado de `OsrmProximidad`):

```php
<?php

declare(strict_types=1);

namespace App\Services\Despacho;

use Illuminate\Support\Facades\Http;
use RuntimeException;

/**
 * Una ruta real por calle entre dos puntos, con OSRM autoalojado (F4-35).
 *
 * `route/v1/car` con `overview=simplified` y `geometries=polyline`: la app
 * dibuja la polilínea, el panel muestra distancia y minutos. La URL de OSRM
 * sale de config, nunca del cliente. Falla ruidoso: quien la llama decide si
 * degrada (la app oculta el dato; el panel deja el ETA en null).
 */
class OsrmRuta
{
    /**
     * @return array{distancia_m: int, duracion_s: int, geometria: string}
     */
    public function calcular(float $desdeLat, float $desdeLng, float $hastaLat, float $hastaLng): array
    {
        $respuesta = Http::timeout((int) config('despacho.osrm_timeout_s'))
            ->retry(0)
            ->get(config('despacho.osrm_url')."/route/v1/car/{$desdeLng},{$desdeLat};{$hastaLng},{$hastaLat}", [
                'overview' => 'simplified',
                'geometries' => 'polyline',
            ])
            ->throw()
            ->json();

        if (($respuesta['code'] ?? null) !== 'Ok' || empty($respuesta['routes'][0])) {
            throw new RuntimeException("OSRM no pudo rutear (código '".($respuesta['code'] ?? '?')."').");
        }

        $ruta = $respuesta['routes'][0];

        return [
            'distancia_m' => (int) round((float) $ruta['distance']),
            'duracion_s' => (int) round((float) $ruta['duration']),
            'geometria' => (string) ($ruta['geometry'] ?? ''),
        ];
    }
}
```

**Controlador** `ruta()`: `exigirQueSeaDeLaPatrulla($request, $incidente)`; 422 si el incidente no tiene coordenadas o el vehículo no tiene posición; `try { … } catch (Throwable) { return response()->json(['mensaje' => 'No se pudo calcular la ruta ahora. Usa «Cómo llegar».'], 503); }`. **`OsrmCheck`**: calcado de `TranscriptorCheck`, `GET {osrm_url}/nearest/v1/car/-70.7297,-34.0664` con timeout 2 s; «no aplica» si `osrm_url` está vacío. **Panel (ETA):** en `Despachador::asignar()`, tras la transición, calcular la ruta si hay posición y coordenadas y guardar `eta_s` (int nullable) en `incidentes` (migración en esta misma tarea, SQL de revisión); `IncidentesTable` muestra «Llega en ~N min» con `state()`. Fallo de OSRM al asignar **no** impide asignar (try/catch, `eta_s = null`).

**Commit:** `Ruta real hasta el incidente con el OSRM propio: la app muestra distancia y minutos, el panel el ETA, y la salud del sistema vigila OSRM`.

---

### Task 4: Estado de señal derivado (al día / retrasada / sin señal) y H5

**Modelo sugerido: Haiku.**

**Files:**
- Create: `app/Enums/EstadoDeSenal.php`
- Modify: `app/Models/Vehiculo.php` (`estadoDeSenal(): EstadoDeSenal`, `senalHaceSegundos(): ?int`)
- Modify: `app/Enums/EstadoDespacho.php` (H5: `label()` no cambia; se corrige donde se pinta «Fuera de servicio» con incidente en curso: `grep -rn "FueraServicio" app/Filament app/Livewire resources/views`)
- Modify: `app/Filament/Resources/Vehiculos/Tables/VehiculosTable.php` (columna «Señal» con icono + texto), `resources/js/mapa.js` (etiqueta de señal en el popup, además de la opacidad)
- Modify: `app/Services/Despacho/OsrmProximidad.php` y `HaversineProximidad` (excluir `SinSenal`) — o mejor en quien arma `$turnos` para la sugerencia (`grep -rn "masCercanas(" app/`)
- Modify: `PatrulleroController::turnoComoArray()` (`senal: {estado, hace_s}`) + `tipos.ts`
- Create: `tests/Feature/EstadoDeSenalTest.php`

```php
enum EstadoDeSenal: string
{
    case AlDia = 'al_dia';        // < 2 min
    case Retrasada = 'retrasada'; // 2–15 min
    case SinSenal = 'sin_senal';  // > 15 min o nunca

    public static function desde(?\Carbon\CarbonInterface $ultima): self
    {
        if ($ultima === null) return self::SinSenal;
        $segundos = $ultima->diffInSeconds(now());
        return match (true) {
            $segundos < 120 => self::AlDia,
            $segundos < 900 => self::Retrasada,
            default => self::SinSenal,
        };
    }

    public function label(): string { return match ($this) { self::AlDia => 'Al día', self::Retrasada => 'Retrasada', self::SinSenal => 'Sin señal' }; }
    public function icono(): string { return match ($this) { self::AlDia => 'heroicon-m-signal', self::Retrasada => 'heroicon-m-clock', self::SinSenal => 'heroicon-m-signal-slash' }; }
}
```

Tests: los tres umbrales con `Carbon::setTestNow`; «un móvil sin señal no entra en la sugerencia»; «un turno con incidente en curso no se etiqueta Fuera de servicio» (H5: buscar dónde se pinta y cobrarlo con `assertDontSee`).

**Commit:** `El estado de la patrulla dice si la señal esta al dia, retrasada o perdida, con la antiguedad exacta; sin señal no entra en la sugerencia y con incidente en curso nunca dice Fuera de servicio`.

---

### Task 5: «Llamar a la central», versión en el pie, primera ejecución y hoja de ayuda (app)

**Modelo sugerido: Haiku.**

**Files:**
- Modify: `vite.app-terreno.config.js` (`define: { __VERSION_TERRENO__: JSON.stringify(process.env.VERSION_TERRENO ?? 'desarrollo') }`), `.github/workflows/apk.yml` (`VERSION_TERRENO: ${{ … la etiqueta … }}` en el paso de `app:build`), `resources/app-terreno/vite-env.d.ts` (`declare const __VERSION_TERRENO__: string;`)
- Modify: `resources/app-terreno/turno.ts` (campo `centralTelefono: string | null` desde `datos.central?.telefono`; **también en `estadoDeUnTurnoUsado()`**; acción `llamarALaCentral()`)
- Create: `resources/app-terreno/ui/LlamarALaCentral.tsx` (+ test), `resources/app-terreno/ui/PrimeraVez.tsx` (+ test), `resources/app-terreno/ui/Ayuda.tsx` (+ test), `resources/app-terreno/ui/PieDeVersion.tsx`
- Modify: `PantallaDeTurno.tsx`, `PantallaSinTurno.tsx`, `Terreno.tsx`

**Reglas literales:** `llamarALaCentral()` en el store: `if (estado.centralTelefono) window.open(`tel:${estado.centralTelefono}`, '_system');` (misma técnica que `comoLlegar()`, línea 1904). Botón: `aria-label={`Llamar a la central, ${telefono}`}`, 44 px, icono de teléfono en `iconos.tsx`. Primera vez: clave `terreno.primera-vez-vista` en `Preferences`; **se borra en `salir()`** (agregar al orden fijo, con su `try`, y el caso en `borrado-al-salir.test.ts`). Pie: `v{__VERSION_TERRENO__} · {new URL(estado.urlServidor).host}`. Tests: «sin número no hay botón», «con número el botón abre tel:», «la primera vez muestra tres tarjetas y al cerrarlas no vuelven», «salir() borra la marca de primera vez».

**Commit:** `Llamar a la central desde la app, version en el pie, tres tarjetas la primera vez y una hoja de ayuda: lo que un patrullero nuevo necesita en el primer turno`.

---

### Task 6: «Lo de hoy» en `GET /turno` (servidor)

**Modelo sugerido: Haiku.** `resumen: {incidentes: [{folio, tipo, resuelto_en}], procedimientos: [{folio, tipo, cerrado_en}], rondas: [{inicio, fin}]}` solo con turno, solo lo cerrado en **este** turno (`where turno_id`), máximo 50 por lista, sin descripción ni datos del reportante. Test: «el resumen trae lo cerrado del turno y no lo de otro turno», «no trae descripción». `tipos.ts`: `ResumenDelTurno`.

**Commit:** `El turno trae un resumen de lo que ya cerro: folio, tipo y hora, sin descripcion ni datos del vecino`.

---

### Task 7: Aviso que insiste (0 s, 60 s, 180 s) y se calla al aceptar (app)

**Modelo sugerido: Haiku.**

**Files:** `resources/app-terreno/terreno-nativo.js` (+ `.d.ts`), `resources/app-terreno/turno.ts`, `resources/app-terreno/avisos.test.ts` (nuevo; mock de `LocalNotifications`).

En `avisarIncidente(incidente)`: tres entradas en `notifications` con `id: base + 0/1/2` (`base = (Number(incidente.id) % 100000) * 10`) y `schedule: { at: new Date(Date.now() + 60_000) }` / `180_000` en la segunda y tercera; `title` de la segunda «Sigue sin aceptar · Incidente …». Nueva función `cancelarAvisosDe(incidenteId)` → `LocalNotifications.cancel({ notifications: [{id: base}, {id: base+1}, {id: base+2}] })`. En el store: al `aceptar` con éxito (línea ~1186) y cuando `datos.incidente` cambia o se va (`cargarTurno`), llamar `cancelarAvisosDe`. Tests: «programa tres avisos con esos tiempos», «aceptar cancela los tres», «un incidente nuevo cancela los del anterior».

**Commit:** `El aviso de incidente vuelve a sonar a los 60 s y a los 3 min mientras no se acepte, y se calla al aceptar`.

---

### Task 8: Batería con la posición (servidor + panel)

**Modelo sugerido: Haiku.** Migración `posiciones_vehiculo.bateria` (`unsignedTinyInteger` nullable) + `vehiculos.ultima_bateria` (si `ultima_lat/lng` viven en `vehiculos`, calcar); `POST /ubicacion` acepta `bateria` `['nullable','integer','between:0,100']`; `Vehiculo::registrarPosicion()` recibe `?int $bateria`; `VehiculosTable` columna «Batería» con icono y aviso `< 20 %` (color **y** texto «Baja»); `mapa.js` en el popup. Tests: guarda, rechaza 101, pinta «Baja». `tipos.ts` no cambia (es una clave de envío; documentar en `api.js` el campo).

**Commit:** `La posicion de la patrulla trae el nivel de bateria y el panel lo muestra: sin señal, app cerrada o telefono muerto ya no se ven iguales`.

---

### Task 9: Distancia y minutos en la tarjeta, batería en el reporte, tema y trío anunciado (app)

**Modelo sugerido: Haiku.**

- **Ruta:** al recibir/aceptar un incidente con coordenadas y con posición conocida, `GET incidentes/{id}/ruta` (una vez, y cada 2 min mientras esté `en_camino`); guardar `rutaAlIncidente: {distanciaM, duracionS} | null` en el store (**y en `estadoDeUnTurnoUsado()`**); `IncidenteAsignado` muestra «A 1,8 km · ~5 min» encima de «Cómo llegar». 503 → `null` y sin aviso (es información extra).
- **Batería:** en el punto de `alReportar` (`terreno-nativo.js:110`), leer `navigator.getBattery?.()` (existe en el WebView de Android; si no, `undefined`) y mandar `bateria: Math.round(level*100)` junto a `latitud/longitud/capturado_en`.
- **Tema:** `tema: 'auto'|'claro'|'oscuro'` en el store (y en `estadoDeUnTurnoUsado()`), `Preferences` clave `terreno.tema`, **se borra en `salir()`**; `Terreno.tsx` pone `data-tema` en `<html>`; `terreno.css` ya tiene los dos esquemas (`:21`, `:74`): añadir selectores `[data-tema="claro"]`/`[data-tema="oscuro"]` que fuercen cada uno. Conmutador `radiogroup` de tres botones en la cabecera.
- **Trío:** `TrioDeEstado` envuelve los tres chips en `<div role="status" aria-live="polite" aria-atomic="true">` con un `<span className="visualmente-oculto">` que compone el texto («Conexión: sin señal. GPS: al día. Sin enviar: 3.»); el diálogo de infracción recibe `aria-modal="true"` y `aria-labelledby`.
- Tests Vitest para cada uno; bundle E2E: el conmutador de tema por teclado.

**Commit:** `Distancia y minutos hasta el incidente, bateria en cada posicion, tema claro/oscuro/auto y el trio de estado anunciado por lector de pantalla`.

---

### Task 10: Galería del procedimiento (servidor + app)

**Modelo sugerido: Haiku.** Servidor: `POST /procedimientos/{p}/fotos` acepta `descripcion` (140) y `capturado_en`; `GET /procedimientos/{p}/fotos/{foto}` (miniatura, Bearer, `exigirQueSeaDeLaPatrulla`, `Cache-Control: private, max-age=300`, devuelve el binario reducido a 320 px con GD); `comoArray()` del procedimiento lista `fotos: [{id, descripcion, capturado_en}]` (no la ruta). App: antes de subir, vista previa con «Quitar» (solo cliente) y campo de descripción; después, miniaturas desde el endpoint con Bearer (`fetch` + `blob:`; **no** `<img src>` directo, que no lleva Bearer). Tests: 403 ajeno, miniatura del tamaño, descripción guardada.

**Commit:** `Galeria del procedimiento: miniaturas con Bearer, descripcion por foto y quitar antes de enviar`.

---

### Task 11: Desenlace tipificado en el cierre (servidor)

**Modelo sugerido: Haiku.**

**Files:** `app/Enums/Desenlace.php`, migración `incidentes.desenlace` (string 20 nullable), `Despachador::resolver(…, ?Desenlace $desenlace = null)`, `PatrulleroController::resolver()` (`'desenlace' => ['nullable', Rule::enum(Desenlace::class)]`), `IncidentesTable` (columna con texto e icono), `ReporteTendencias` (conteo por desenlace), `tipos.ts` (`Incidente.desenlace`), `tests/Feature/DesenlaceTest.php`.

```php
/** Catálogo de desenlace del cierre (E-O4). BORRADOR: la Dirección lo corrige acá, con su test. */
enum Desenlace: string
{
    case Resuelto = 'resuelto';
    case NoConstatado = 'no_constatado';
    case FalsoAviso = 'falso_aviso';
    case Derivado = 'derivado';
    case SinUbicar = 'sin_ubicar';

    public function label(): string { /* Resuelto en el lugar · No se constató · Falso aviso · Derivado a otra unidad · No se pudo ubicar */ }

    /** @return list<string> Respuestas rápidas que llenan la nota con un toque (F4-72). */
    public function respuestasRapidas(): array
    {
        return match ($this) {
            self::Resuelto => ['Se conversa con los involucrados y se retiran sin novedad.', 'Se controla la situación; sin lesionados.', 'Se orienta al vecino y se retira el móvil.'],
            self::NoConstatado => ['Se recorre el sector y no se observa nada anormal.', 'Sin moradores; se deja tarjeta.', 'El vecino no responde al llamado.'],
            self::FalsoAviso => ['No corresponde a lo denunciado.', 'Aviso repetido de un hecho ya atendido.'],
            self::Derivado => ['Se deriva a Carabineros.', 'Se deriva a SAMU.', 'Se deriva a Bomberos.'],
            self::SinUbicar => ['La dirección no existe o no se encontró.', 'Sin coordenadas ni referencia suficiente.'],
        };
    }
}
```

`GET /turno` (`incidenteComoArray`) suma `desenlaces: [{valor, texto, respuestas: [...]}]` para que la app **no hornee** el catálogo. Tests: «resolver guarda el desenlace», «un valor fuera del catálogo da 422», «sin desenlace sigue funcionando (APK anterior)», «Tendencias cuenta por desenlace».

**Commit:** `Desenlace tipificado al cerrar, con respuestas rapidas por desenlace que viajan en el turno: la jefatura puede contar sin leer prosa y la app no hornea el catalogo`.

---

### Task 12: Cierre sin teclear: desenlace y respuestas rápidas en el APK; texto del cierre sin señal

**Modelo sugerido: Haiku.** `IncidenteAsignado`: antes de la nota, un `radiogroup` de cinco botones (44 px, texto + icono) y, elegido uno, sus respuestas rápidas como botones que **reemplazan** el texto de la nota (con «Deshacer» que restaura lo que había); «Dictar» ya existe si el audio está encendido; si no, un botón «Dictar» que hace `focus()` al `textarea` y muestra «Usa el micrófono del teclado» (Android lo ofrece). `resolver` manda `desenlace`; la acción **se encola igual** (misma cola, con el campo). `CierreDeTurno`: el texto del spec §2 F4-57 cuando no hay conexión. Tests: «con desenlace elegido y respuesta rápida, resolver manda ambos sin teclear», «deshacer restaura la nota», bundle E2E por teclado.

**Commit:** `Cerrar un incidente sin teclear: desenlace y respuesta rapida a un toque, y el cierre de turno sin señal dice que hacer`.

---

### Task 13: Revocar acceso de terreno desde el panel

**Modelo sugerido: Haiku.**

**Files:** `app/Filament/Resources/UserResource.php` (acción de fila), `app/Support/Permisos.php` (`REVOCAR_ACCESO_TERRENO = 'revocar_acceso_terreno'`), `config/filament-shield.php` (custom), `database/seeders/RolesSeeder.php` (supervisor), `app/Console/Commands/RevocarTokensDeTerreno.php` (H8: `--por` respeta lo que llega), `tests/Feature/RevocarDesdeElPanelTest.php`.

Acción `revocarTerreno`: visible solo si el usuario del registro tiene rol `patrullero` y quien mira tiene el permiso; formulario con `Textarea motivo` (obligatorio, 255), `Checkbox revocar_tokens` (true por defecto), `Checkbox quitar_rol` («Quitar el rol patrullero: corta el token vivo y la emisión de uno nuevo»); confirmación; `Artisan::call('terreno:revocar-tokens', ['--patrullero' => $email, '--motivo' => $motivo, '--por' => auth()->user()->email, '--forzar' => true])` si `revocar_tokens`, `$record->removeRole(Roles::PATRULLERO)` si `quitar_rol`; `activity('terreno')->causedBy(auth()->user())->performedOn($record)->withProperties([...])->log('acceso de terreno revocado desde el panel')`. **Nunca** sobre un administrador (`abort_if($record->hasRole(Roles::ADMINISTRADOR), 403)`). Tests: rol (supervisor sí, operador no, `assertTableActionHidden`), efecto (tokens borrados, rol quitado), traza, administrador protegido.

**Commit:** `Revocar el acceso de terreno desde el panel, con motivo y traza, y con la opcion de quitar el rol que si corta el token vivo`.

---

## Cierre de la rama

- Suite completa, PHPStan, Pint, Vitest, `node --test`, `app:build`, bundle E2E, E2E web; `assembleDebug` con `nvm use 22` + `cap sync`.
- `CHANGELOG.md` (sección Fase 4.5, con «el APK cambia» y la lista de claves nuevas de la API), `docs/DESPLIEGUE.md` (OSRM en producción como prerrequisito, `DESPACHO_TELEFONO_CENTRAL`, tres SQL), `docs/PENDIENTE.md` (M3, E-P3, FCM).
- Capturas (turno con incidente, cierre, ayuda) claro/oscuro; contraste.
- Revisión final en el modelo más capaz: cadena de custodia sobre binario guardado, IDOR de la miniatura, revocación (admin protegido), contrato de terreno intacto.

## Resumen de tareas, esfuerzo y modelo

| Tarea | Esfuerzo | Carril |
|---|---|---|
| T1 custodia de la foto | M | S |
| T2 central en el turno | S | S |
| T3 ruta OSRM + ETA + salud (M2) | M | S |
| T4 estado de señal + H5 | S | S |
| T5 llamar, versión, primera vez, ayuda | M | A |
| T6 «lo de hoy» | S | S |
| T7 aviso que insiste | S | A |
| T8 batería | S | S |
| T9 ruta, batería, tema, trío (app) | M | A (tras T3, T8) |
| T10 galería | M | S+A |
| T11 desenlace (servidor) | S | S |
| T12 cierre sin teclear + texto | M | A (tras T11) |
| T13 revocar desde el panel | M | S |

## Dudas que este plan resolvió por su cuenta

1. **Re-codificar con GD** para quitar el EXIF, aceptando una recompresión (calidad 88): es la única forma sin dependencia nueva; se pierde algo de calidad y se gana no guardar el GPS del patrullero en cada foto.
2. **Retención 180 días** para fotos de incidentes y procedimientos (E-J4), igual que el audio; odómetros 365.
3. **El desenlace es opcional en la API** para que el APK anterior siga cerrando incidentes durante la ventana de actualización; el APK nuevo siempre lo manda.
4. **El catálogo de desenlace y las respuestas rápidas viajan en `GET /turno`**: cambiarlos no exige repartir un APK.
5. **Batería con `navigator.getBattery()`** del WebView, sin `@capacitor/device`: cero dependencias nuevas.
6. **Varias fotos al resolver quedan fuera** (E-P3): la galería es del procedimiento.
