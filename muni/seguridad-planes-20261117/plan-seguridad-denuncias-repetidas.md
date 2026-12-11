# Plan

Etapa 1 de «denuncias repetidas»: con el interruptor `sugerencia-de-mismo-hecho` encendido, la ficha de un aviso abierto en la sala sugiere otros avisos que pueden ser el mismo hecho (mismo tipo, cerca, en poco tiempo) y el operador puede descartar la sugerencia con un gesto, con bitácora. No une nada y no cambia lo que ve ningún vecino.

## Diagnóstico

Diseño completo: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-denuncias-repetidas.md`.

### A. Estado actual

- No existe «denuncia» como entidad: cada aviso es una fila de `incidentes`. La denuncia ciudadana crea un `Incidente` con `origen = ciudadano` y `estado = sin_confirmar` (`app/Services/Publico/RegistroDeDenunciaCiudadana.php:247-276`). El folio es del incidente (`app/Models/Incidente.php:172`, `:274`) y el vecino sigue SU incidente por folio + RUT (`app/Support/Publico/BuscadorDeAviso.php:42`) y por los avisos de `app/Listeners/AvisarAlVecino.php:64`.
- No hay ninguna relación incidente↔incidente. Lo parecido que ya existe y que este plan NO duplica ni cambia de comportamiento:
  - La deduplicación del botón de emergencia (`RegistroDeDenunciaCiudadana.php:153-222` y `:293-323`): al crear, misma huella de IP + mismo tipo + menos de 100 m + menos de 120 s devuelve el incidente anterior. Es anti-repetición automática de UNA conexión, no una sugerencia al operador entre vecinos distintos.
  - «Vincular un procedimiento a un incidente» (`app/Http/Controllers/Api/ProcedimientoController.php:72-90`, `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoForm.php:53`): `procedimientos.incidente_id`. Es incidente↔procedimiento.
  - «Antecedentes en la cuadra» (`app/Support/Consola/AntecedentesDeLaCuadra.php:24`, umbrales en `config/despacho.php:272`): cifras históricas por tipo en la ficha. Es el patrón técnico que se sigue acá.
- Hoy un duplicado se descarta o se cancela a mano con motivo (`docs/manual/roles/operador.md:30`, `:178`).
- La ficha de la sala se arma en `app/Support/Consola/ArmadorDeFicha.php:31` (`FichaDeIncidenteData`), la sirve `app/Http/Controllers/Consola/SalaController.php:68` y la pinta `resources/js/consola/components/sala/FichaDeIncidente.tsx` (los antecedentes en `:144`). El historial de la ficha lee `activity('despacho')` y traduce cada descripción a palabras (`ArmadorDeFicha.php:197`).
- La distancia tiene un punto único para código nuevo: `App\Support\Geo::distanciaEnMetros()` (`app/Support/Geo.php:27`). La normalización de dirección es hoy un método privado de `RegistroDeDenunciaCiudadana` (`:341`).

### B. Qué falta (este plan)

1. Un servicio que, para un incidente abierto, liste los candidatos a «mismo hecho» con umbrales de configuración, detrás del interruptor `sugerencia-de-mismo-hecho` (apagado por defecto).
2. Dónde guardar «este par NO es el mismo hecho» y la ruta para decirlo, con permiso, bitácora y la lista blanca de Ziggy.
3. La sugerencia en la ficha (servidor y React), accesible.
4. Documentación: CHANGELOG, manual del operador, runbook y el SQL de la migración.

### C. Reglas que valen para todas las tareas

- **La regla de la sugerencia** (un solo lugar: `App\Support\Consola\PosibleMismoHecho`). Para un incidente abierto que no sea pánico de patrulla (`turno_origen_id` nulo), son candidatos los otros incidentes con: el mismo `tipo_incidente_id`; no cancelados ni borrados; sin `turno_origen_id`; `created_at` a `ventana_min` minutos o menos (antes o después); y, con coordenadas en los dos, a `radio_m` metros o menos; si a alguno le faltan coordenadas, sólo si la dirección normalizada es idéntica y no vacía; y el par no está descartado. A lo más `maximo`, del más nuevo al más viejo.
- **Nunca une ni cambia el estado de nada.** Sólo lee incidentes y escribe en la tabla nueva y en la bitácora.
- **Privacidad (Ley 21.719).** Del otro aviso viajan sólo `id`, `folio`, `estado`, `estado_label`, `direccion`, `creado_en`, `distancia_m`. Nunca el relato ni nada del reportante. Nada de esto va a `Log::` ni a Telegram. La bitácora guarda ids y folios.
- **Interruptor apagado = nada cambia:** la ficha lleva `mismo_hecho: null`, el servicio no consulta nada y la ruta de descarte responde 404.
- **Migración aditiva:** una tabla nueva (`descartes_de_mismo_hecho`). Ninguna columna existente cambia.
- No tocar `phpunit.xml`. No agregar dependencias. No tocar `metrosEntre()` ni el flujo del botón de emergencia más allá de la línea que se indica en la Tarea 1.
- Tests SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`; nunca la suite entera en un proceso. Cada verificación se registra con `bash "$S/verificar.sh" denuncias-repetidas <N|final> [--rojo] '<comando>'`, de a una; el `--rojo` va ANTES de escribir el código de la tarea.
- El código de este plan fue prototipado fuera del repo y sus pruebas pasaron ahí (Pest, Vitest, `tsc`, PHPStan sobre los archivos nuevos y Pint). Si algo no calza, lo más probable es una diferencia de transcripción: comparar con el bloque del plan antes de cambiar una prueba.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una consulta acotada con un filtro en PHP y una tabla de pares; el patrón del repo (un servicio pequeño inyectado en `ArmadorDeFicha`, como `AntecedentesDeLaCuadra`) alcanza.

## Tarea 1

**El núcleo: interruptor, umbrales, tabla de descartes y el servicio que sugiere.**

Archivos nuevos:

`app/Support/Direccion.php`

```php
<?php

declare(strict_types=1);

namespace App\Support;

/**
 * La forma comparable de una dirección escrita a mano.
 */
final class Direccion
{
    /** Minúsculas y espacios colapsados: «  Calle   A 10 » es «calle a 10». */
    public static function normalizar(?string $direccion): string
    {
        return mb_strtolower(trim((string) preg_replace('/\s+/u', ' ', (string) $direccion)));
    }
}
```

`app/Data/Consola/Sala/CandidatoDeMismoHechoData.php`

```php
<?php

declare(strict_types=1);

namespace App\Data\Consola\Sala;

use Spatie\LaravelData\Data;

/**
 * Otro aviso que puede ser el mismo hecho. Sólo lo que la sala ya muestra de
 * cualquier incidente: ni relato ni nada del reportante.
 */
final class CandidatoDeMismoHechoData extends Data
{
    public function __construct(
        public int $id,
        public string $folio,
        public string $estado,
        public string $estado_label,
        public ?string $direccion,
        public string $creado_en,
        /** Metros entre los dos avisos; null si se parecen por la dirección escrita y no por el mapa. */
        public ?int $distancia_m,
    ) {}
}
```

`app/Data/Consola/Sala/PosibleMismoHechoData.php`

```php
<?php

declare(strict_types=1);

namespace App\Data\Consola\Sala;

use Spatie\LaravelData\Data;

/**
 * La sugerencia de «posible mismo hecho» de la ficha: los umbrales con que se
 * buscó y los avisos que calzan. Es una sugerencia: nada se une solo.
 */
final class PosibleMismoHechoData extends Data
{
    /**
     * @param  list<CandidatoDeMismoHechoData>  $candidatos
     */
    public function __construct(
        public int $radio_m,
        public int $ventana_min,
        public array $candidatos,
    ) {}
}
```

`database/migrations/2026_11_19_090000_crear_descartes_de_mismo_hecho.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Aditiva: una tabla nueva, ninguna columna existente cambia.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('descartes_de_mismo_hecho', function (Blueprint $tabla): void {
            $tabla->id();
            $tabla->foreignId('incidente_menor_id')->constrained('incidentes')->cascadeOnDelete();
            $tabla->foreignId('incidente_mayor_id')->constrained('incidentes')->cascadeOnDelete();
            $tabla->foreignId('user_id')->nullable()->constrained('users')->nullOnDelete();
            $tabla->timestamps();

            $tabla->unique(['incidente_menor_id', 'incidente_mayor_id'], 'descartes_de_mismo_hecho_par_unico');
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('descartes_de_mismo_hecho');
    }
};
```

`app/Models/DescarteDeMismoHecho.php`

```php
<?php

declare(strict_types=1);

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

/**
 * «Estos dos avisos NO son el mismo hecho»: lo dijo un operador y la
 * sugerencia no vuelve a aparecer para ese par. El par se guarda ordenado
 * (menor, mayor) para que valga en los dos sentidos.
 *
 * @property int $incidente_menor_id
 * @property int $incidente_mayor_id
 * @property int|null $user_id
 */
class DescarteDeMismoHecho extends Model
{
    protected $table = 'descartes_de_mismo_hecho';

    /** @var list<string> */
    protected $fillable = ['incidente_menor_id', 'incidente_mayor_id', 'user_id'];

    /** @return array{incidente_menor_id: int, incidente_mayor_id: int} */
    public static function par(int $a, int $b): array
    {
        return ['incidente_menor_id' => min($a, $b), 'incidente_mayor_id' => max($a, $b)];
    }

    /** @return BelongsTo<User, $this> */
    public function usuario(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id');
    }
}
```

`app/Support/Consola/PosibleMismoHecho.php`

```php
<?php

declare(strict_types=1);

namespace App\Support\Consola;

use App\Data\Consola\Sala\CandidatoDeMismoHechoData;
use App\Data\Consola\Sala\PosibleMismoHechoData;
use App\Enums\EstadoIncidente;
use App\Models\DescarteDeMismoHecho;
use App\Models\Incidente;
use App\Support\Direccion;
use App\Support\Geo;
use Laravel\Pennant\Feature;

/**
 * Sugiere que un aviso abierto puede ser el mismo hecho que otro reciente:
 * mismo tipo, cerca en el mapa y cerca en el tiempo. Sólo sugiere.
 */
final class PosibleMismoHecho
{
    public const INTERRUPTOR = 'sugerencia-de-mismo-hecho';

    public function de(Incidente $incidente): ?PosibleMismoHechoData
    {
        if (! Feature::active(self::INTERRUPTOR) || ! $this->admiteSugerencia($incidente)) {
            return null;
        }

        $radio = (int) config('despacho.mismo_hecho.radio_m');
        $ventana = (int) config('despacho.mismo_hecho.ventana_min');
        $maximo = (int) config('despacho.mismo_hecho.maximo');
        $creado = $incidente->created_at ?? now();
        $id = (int) $incidente->getKey();

        $descartados = DescarteDeMismoHecho::query()
            ->where('incidente_menor_id', $id)
            ->orWhere('incidente_mayor_id', $id)
            ->get(['incidente_menor_id', 'incidente_mayor_id'])
            ->map(fn (DescarteDeMismoHecho $descarte): int => $descarte->incidente_menor_id === $id ? $descarte->incidente_mayor_id : $descarte->incidente_menor_id)
            ->all();

        $candidatos = array_values(Incidente::query()
            ->select(['id', 'folio', 'estado', 'direccion', 'latitud', 'longitud', 'created_at'])
            ->whereKeyNot($id)
            ->whereNotIn('id', $descartados)
            ->where('tipo_incidente_id', $incidente->tipo_incidente_id)
            ->whereNull('turno_origen_id')
            ->where('estado', '!=', EstadoIncidente::Cancelado->value)
            ->whereBetween('created_at', [$creado->copy()->subMinutes($ventana), $creado->copy()->addMinutes($ventana)])
            ->orderByDesc('created_at')
            ->orderByDesc('id')
            ->get()
            ->map(fn (Incidente $otro): ?CandidatoDeMismoHechoData => $this->candidato($incidente, $otro, $radio))
            ->filter()
            ->take($maximo)
            ->all());

        return new PosibleMismoHechoData(radio_m: $radio, ventana_min: $ventana, candidatos: $candidatos);
    }

    /** Si `$otro` es hoy un candidato vigente de `$incidente`. */
    public function esCandidato(Incidente $incidente, Incidente $otro): bool
    {
        foreach ($this->de($incidente)->candidatos ?? [] as $candidato) {
            if ($candidato->id === (int) $otro->getKey()) {
                return true;
            }
        }

        return false;
    }

    private function admiteSugerencia(Incidente $incidente): bool
    {
        return $incidente->estado->estaAbierto() && $incidente->turno_origen_id === null;
    }

    private function candidato(Incidente $incidente, Incidente $otro, int $radio): ?CandidatoDeMismoHechoData
    {
        $distancia = null;

        if ($incidente->latitud !== null && $incidente->longitud !== null && $otro->latitud !== null && $otro->longitud !== null) {
            $distancia = (int) round(Geo::distanciaEnMetros($incidente->latitud, $incidente->longitud, $otro->latitud, $otro->longitud));

            if ($distancia > $radio) {
                return null;
            }
        } else {
            $direccion = Direccion::normalizar($incidente->direccion);

            if ($direccion === '' || $direccion !== Direccion::normalizar($otro->direccion)) {
                return null;
            }
        }

        return new CandidatoDeMismoHechoData(
            id: (int) $otro->id,
            folio: (string) $otro->folio,
            estado: $otro->estado->value,
            estado_label: $otro->estado->label(),
            direccion: $otro->direccion,
            creado_en: (string) $otro->created_at?->toIso8601String(),
            distancia_m: $distancia,
        );
    }
}
```

`docs/migraciones/2026-11-19-descartes-de-mismo-hecho.sql.txt` (texto exacto):

```sql
-- Migración: 2026_11_19_090000_crear_descartes_de_mismo_hecho
-- Propósito: «Posible mismo hecho» (interruptor `sugerencia-de-mismo-hecho`). Guarda los pares de
-- avisos que un operador dijo que NO son el mismo hecho, para no volver a sugerirlos. El par va
-- ordenado (menor, mayor) y vale en los dos sentidos. Quién y cuándo quedan también en
-- `activity_log` (canal `despacho`, descripción `mismo_hecho_descartado`).
--
-- ADITIVA: una tabla nueva, vacía. No toca ninguna tabla existente ni ningún dato.
-- No guarda datos de vecinos: dos ids de incidente y el id del funcionario.
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM descartes_de_mismo_hecho;
--
-- Orden: ANTES o DESPUÉS del código, da igual mientras el interruptor siga apagado (nace apagado y
-- apagado nada lee la tabla). ANTES de encender el interruptor es obligatorio: encendido y sin la
-- tabla, abrir la ficha de un incidente abierto falla con error de SQL.
--
-- Rollback (con el interruptor apagado):
--   drop table `descartes_de_mismo_hecho`;
-- El SQL de abajo es la salida de `php artisan migrate --pretend` sobre MariaDB 11 con Laravel 13.
-- No se aplica solo.

create table `descartes_de_mismo_hecho` (`id` bigint unsigned not null auto_increment primary key, `incidente_menor_id` bigint unsigned not null, `incidente_mayor_id` bigint unsigned not null, `user_id` bigint unsigned null, `created_at` timestamp null, `updated_at` timestamp null) default character set utf8mb4 collate 'utf8mb4_unicode_ci';
alter table `descartes_de_mismo_hecho` add constraint `descartes_de_mismo_hecho_incidente_menor_id_foreign` foreign key (`incidente_menor_id`) references `incidentes` (`id`) on delete cascade;
alter table `descartes_de_mismo_hecho` add constraint `descartes_de_mismo_hecho_incidente_mayor_id_foreign` foreign key (`incidente_mayor_id`) references `incidentes` (`id`) on delete cascade;
alter table `descartes_de_mismo_hecho` add constraint `descartes_de_mismo_hecho_user_id_foreign` foreign key (`user_id`) references `users` (`id`) on delete set null;
alter table `descartes_de_mismo_hecho` add unique `descartes_de_mismo_hecho_par_unico`(`incidente_menor_id`, `incidente_mayor_id`);

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente y el deploy la repite y falla («Table already exists»).
INSERT INTO migrations (migration, batch) SELECT '2026_11_19_090000_crear_descartes_de_mismo_hecho', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

Archivos que cambian:

`config/features.php` (el interruptor, al final de la lista):

```diff
--- a/config/features.php
+++ b/config/features.php
@@ -128,4 +128,13 @@
     // `php artisan feature boton-de-emergencia apagada`.
     'boton-de-emergencia' => true,
 
+    // Sugerencia de «posible mismo hecho» en la ficha de la sala: cuando varios
+    // vecinos avisan de lo mismo, la ficha de un aviso abierto lista los otros
+    // avisos del mismo tipo, cercanos y recientes (umbrales en
+    // config/despacho.php, `mismo_hecho`). Sólo SUGIERE: no une ni cierra nada.
+    // Nace APAGADA: apagada, la ficha lleva `mismo_hecho: null`, no se consulta
+    // nada y la ruta para descartar una sugerencia responde 404. Se enciende
+    // con `php artisan feature sugerencia-de-mismo-hecho encendida`.
+    'sugerencia-de-mismo-hecho' => false,
+
 ];
```

`config/despacho.php` (los umbrales, después de `antecedentes`):

```diff
--- a/config/despacho.php
+++ b/config/despacho.php
@@ -275,6 +275,20 @@
     ],
 
     /*
+     * «Posible mismo hecho» (interruptor `sugerencia-de-mismo-hecho`): cuándo
+     * dos avisos del mismo tipo se sugieren como el mismo hecho. `radio_m`:
+     * metros máximos entre los dos puntos. `ventana_min`: minutos máximos entre
+     * la entrada de uno y la del otro. `maximo`: cuántos candidatos se muestran.
+     * Sin variable de entorno a propósito, como `antecedentes`: cambiarlo es
+     * una decisión de la central, no de despliegue.
+     */
+    'mismo_hecho' => [
+        'radio_m' => 200,
+        'ventana_min' => 60,
+        'maximo' => 5,
+    ],
+
+    /*
      * Días que se conserva cada foto de terreno, por carpeta.
      *
      * NO es el plazo del rastro GPS y por eso vive aparte. El rastro es la
```

`app/Services/Publico/RegistroDeDenunciaCiudadana.php` (el botón de emergencia delega la normalización en la clase nueva; nada más cambia en ese archivo):

```diff
--- a/app/Services/Publico/RegistroDeDenunciaCiudadana.php
+++ b/app/Services/Publico/RegistroDeDenunciaCiudadana.php
@@ -17,6 +17,7 @@
 use App\Services\Terreno\FotoDeTerreno;
 use App\Services\Terreno\FotoPreparada;
 use App\Support\AvisoEnVivo;
+use App\Support\Direccion;
 use App\Support\TelefonoChileno;
 use Illuminate\Contracts\Cache\LockTimeoutException;
 use Illuminate\Http\Request;
@@ -340,7 +341,7 @@
     /** Minúsculas y espacios colapsados: «  calle   a 10 » es «calle a 10». */
     private static function direccionNormalizada(string $direccion): string
     {
-        return mb_strtolower(trim((string) preg_replace('/\s+/u', ' ', $direccion)));
+        return Direccion::normalizar($direccion);
     }
 
     /** Distancia en metros entre dos puntos (haversine). */
```

`resources/js/consola/types/generated.d.ts`: las dos Data nuevas entran en los tipos generados. El archivo se genera con `php artisan typescript:transform`; si ese comando no se puede correr en el entorno, aplicar a mano exactamente este cambio (`tests/Feature/Consola/TiposGeneradosAlDiaTest.php` regenera y compara, así que es el juez):

```diff
--- a/resources/js/consola/types/generated.d.ts
+++ b/resources/js/consola/types/generated.d.ts
@@ -131,6 +131,15 @@
 ultimo_en: string | null,
 por_tipo: App.Data.Consola.Sala.TipoConCantidadData[],
 };
+export type CandidatoDeMismoHechoData = {
+id: number,
+folio: string,
+estado: string,
+estado_label: string,
+direccion: string | null,
+creado_en: string,
+distancia_m: number | null,
+};
 export type DerivacionDeFichaData = {
 unidad: string,
 unidad_label: string,
@@ -243,6 +253,11 @@
 libera_min: number | null,
 en_cola: number,
 };
+export type PosibleMismoHechoData = {
+radio_m: number,
+ventana_min: number,
+candidatos: App.Data.Consola.Sala.CandidatoDeMismoHechoData[],
+};
 export type SalaData = {
 incidentes: App.Data.Consola.Sala.IncidenteDeSalaData[],
 patrullas: App.Data.Consola.Sala.PatrullaDeSalaData[],
```

Tests de aceptación. Archivo nuevo `tests/Feature/Consola/PosibleMismoHechoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Models\Turno;
use App\Support\Consola\PosibleMismoHecho;
use App\Support\Direccion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * «Posible mismo hecho»: cuando varios vecinos avisan de lo mismo, la sala
 * recibe una SUGERENCIA (mismo tipo, cerca en el mapa, cerca en el tiempo).
 * Nunca une nada: sólo propone, y sólo con el interruptor encendido.
 */
beforeEach(function () {
    $this->freezeTime();
    $this->robo = TipoIncidente::factory()->create(['nombre' => 'Robo']);
    $this->ruido = TipoIncidente::factory()->create(['nombre' => 'Ruidos molestos']);
});

/** Un aviso a `$metrosAlNorte` del punto base, creado hace `$minutos` minutos. */
function avisoParaMismoHecho(TipoIncidente $tipo, float $metrosAlNorte, int $minutos, array $extra = []): Incidente
{
    return Incidente::factory()->create(array_merge([
        'tipo_incidente_id' => $tipo->id,
        'estado' => EstadoIncidente::SinConfirmar,
        'direccion' => 'Los Carrera 450',
        'latitud' => -34.0650000 + $metrosAlNorte / 111_320,
        'longitud' => -70.7250000,
        'created_at' => now()->subMinutes($minutos),
    ], $extra));
}

function sugerenciaDe(Incidente $incidente): ?array
{
    return app(PosibleMismoHecho::class)->de($incidente)?->toArray();
}

it('con el interruptor apagado no sugiere nada', function () {
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0);
    avisoParaMismoHecho($this->robo, 50, 10);

    expect(Feature::active('sugerencia-de-mismo-hecho'))->toBeFalse()
        ->and(sugerenciaDe($nuevo))->toBeNull();
});

it('sugiere los avisos del mismo tipo, cercanos y recientes, del más nuevo al más viejo', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0);
    $cerca = avisoParaMismoHecho($this->robo, 80, 10, ['direccion' => 'Los Carrera 460']);
    $antes = avisoParaMismoHecho($this->robo, 150, 40, ['estado' => EstadoIncidente::Asignado]);
    avisoParaMismoHecho($this->ruido, 20, 5);   // otro tipo
    avisoParaMismoHecho($this->robo, 400, 5);   // lejos
    avisoParaMismoHecho($this->robo, 20, 90);   // fuera de la ventana

    expect(sugerenciaDe($nuevo))->toBe([
        'radio_m' => 200,
        'ventana_min' => 60,
        'candidatos' => [
            ['id' => $cerca->id, 'folio' => $cerca->folio, 'estado' => 'sin_confirmar', 'estado_label' => 'Por confirmar', 'direccion' => 'Los Carrera 460', 'creado_en' => now()->subMinutes(10)->toIso8601String(), 'distancia_m' => 80],
            ['id' => $antes->id, 'folio' => $antes->folio, 'estado' => 'asignado', 'estado_label' => 'Asignado', 'direccion' => 'Los Carrera 450', 'creado_en' => now()->subMinutes(40)->toIso8601String(), 'distancia_m' => 150],
        ],
    ]);
});

it('los umbrales salen de la configuración', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    config()->set('despacho.mismo_hecho.radio_m', 60);
    config()->set('despacho.mismo_hecho.ventana_min', 15);
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0);
    $dentro = avisoParaMismoHecho($this->robo, 50, 10);
    avisoParaMismoHecho($this->robo, 80, 10);
    avisoParaMismoHecho($this->robo, 50, 20);

    $sugerencia = sugerenciaDe($nuevo);

    expect($sugerencia['radio_m'])->toBe(60)
        ->and($sugerencia['ventana_min'])->toBe(15)
        ->and(array_column($sugerencia['candidatos'], 'id'))->toBe([$dentro->id]);
});

it('no muestra más candidatos que el máximo configurado', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    config()->set('despacho.mismo_hecho.maximo', 2);
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0);
    avisoParaMismoHecho($this->robo, 10, 30);
    $segundo = avisoParaMismoHecho($this->robo, 10, 20);
    $primero = avisoParaMismoHecho($this->robo, 10, 10);

    expect(array_column(sugerenciaDe($nuevo)['candidatos'], 'id'))->toBe([$primero->id, $segundo->id]);
});

it('sin coordenadas sólo sugiere si la dirección escrita es la misma', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0, ['latitud' => null, 'longitud' => null, 'direccion' => '  los   CARRERA 450 ']);
    $misma = avisoParaMismoHecho($this->robo, 0, 10);
    avisoParaMismoHecho($this->robo, 0, 10, ['direccion' => 'Los Carrera 999']);

    $candidatos = sugerenciaDe($nuevo)['candidatos'];

    expect(array_column($candidatos, 'id'))->toBe([$misma->id])
        ->and($candidatos[0]['distancia_m'])->toBeNull();
});

it('sin coordenadas y sin dirección no sugiere nada', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0, ['latitud' => null, 'longitud' => null, 'direccion' => null]);
    avisoParaMismoHecho($this->robo, 0, 10, ['latitud' => null, 'longitud' => null, 'direccion' => null]);

    expect(sugerenciaDe($nuevo)['candidatos'])->toBe([]);
});

it('no ofrece avisos cancelados ni borrados', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $nuevo = avisoParaMismoHecho($this->robo, 0, 0);
    avisoParaMismoHecho($this->robo, 10, 10, ['estado' => EstadoIncidente::Cancelado]);
    avisoParaMismoHecho($this->robo, 10, 10)->delete();
    $resuelto = avisoParaMismoHecho($this->robo, 10, 10, ['estado' => EstadoIncidente::Resuelto]);

    expect(array_column(sugerenciaDe($nuevo)['candidatos'], 'id'))->toBe([$resuelto->id]);
});

it('no sugiere para un aviso ya cerrado', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $cerrado = avisoParaMismoHecho($this->robo, 0, 0, ['estado' => EstadoIncidente::Resuelto]);
    avisoParaMismoHecho($this->robo, 10, 10);

    expect(sugerenciaDe($cerrado))->toBeNull();
});

it('un pánico de patrulla ni recibe sugerencias ni se ofrece como candidato', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $turno = Turno::factory()->create();
    $panico = avisoParaMismoHecho($this->robo, 0, 0, ['turno_origen_id' => $turno->id]);
    $denuncia = avisoParaMismoHecho($this->robo, 10, 5);

    expect(sugerenciaDe($panico))->toBeNull()
        ->and(sugerenciaDe($denuncia)['candidatos'])->toBe([]);
});

it('la dirección se compara en minúsculas y sin espacios repetidos', function () {
    expect(Direccion::normalizar('  Calle   A 10 '))->toBe('calle a 10')
        ->and(Direccion::normalizar(null))->toBe('');
});
```

Verificación:

```bash
bash "$S/verificar.sh" denuncias-repetidas 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/PosibleMismoHechoTest.php'
bash "$S/verificar.sh" denuncias-repetidas 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/PosibleMismoHechoTest.php'
bash "$S/verificar.sh" denuncias-repetidas 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/EsquemaDiagramaTest.php tests/Feature/Consola/TiposGeneradosAlDiaTest.php tests/Feature/Publico/RegistroDeEmergenciaTest.php tests/Feature/Publico/EmergenciaCiudadanaTest.php'
bash "$S/verificar.sh" denuncias-repetidas 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Direccion.php app/Support/Consola/PosibleMismoHecho.php app/Models/DescarteDeMismoHecho.php app/Data/Consola/Sala/CandidatoDeMismoHechoData.php app/Data/Consola/Sala/PosibleMismoHechoData.php app/Services/Publico/RegistroDeDenunciaCiudadana.php'
bash "$S/verificar.sh" denuncias-repetidas 1 './vendor/bin/pint --test app/Support/Direccion.php app/Support/Consola/PosibleMismoHecho.php app/Models/DescarteDeMismoHecho.php app/Data/Consola/Sala app/Services/Publico/RegistroDeDenunciaCiudadana.php config/features.php config/despacho.php database/migrations/2026_11_19_090000_crear_descartes_de_mismo_hecho.php tests/Feature/Consola/PosibleMismoHechoTest.php'
```

Commit: `feat(sala): sugiere avisos que pueden ser el mismo hecho, detrás de un interruptor apagado`

## Tarea 2

**La sugerencia viaja en la ficha y se puede descartar, con bitácora.**

Archivos nuevos:

`app/Http/Controllers/Consola/MismoHechoController.php`

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Consola;

use App\Http\Controllers\Controller;
use App\Models\DescarteDeMismoHecho;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Consola\PosibleMismoHecho;
use App\Support\Permisos;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Laravel\Pennant\Feature;
use Symfony\Component\HttpFoundation\Response;

/**
 * «No es el mismo hecho»: el operador descarta una sugerencia de la ficha.
 * Queda en la bitácora de despacho quién lo dijo y de qué par de avisos.
 */
final class MismoHechoController extends Controller
{
    public function descartar(Request $request, Incidente $incidente, Incidente $otro, PosibleMismoHecho $sugerencias): JsonResponse
    {
        abort_unless(Feature::active(PosibleMismoHecho::INTERRUPTOR), Response::HTTP_NOT_FOUND);

        Gate::authorize(Permisos::DESPACHAR_INCIDENTE);

        $autor = $request->user();
        abort_unless($autor instanceof User, Response::HTTP_FORBIDDEN);

        if (! $sugerencias->esCandidato($incidente, $otro)) {
            return response()->json(['mensaje' => 'Esa sugerencia ya no está vigente.'], Response::HTTP_CONFLICT);
        }

        DescarteDeMismoHecho::query()->firstOrCreate(
            DescarteDeMismoHecho::par((int) $incidente->id, (int) $otro->id),
            ['user_id' => $autor->id],
        );

        activity('despacho')
            ->performedOn($incidente)
            ->causedBy($autor)
            ->withProperties(['otro_incidente_id' => $otro->id, 'otro_folio' => $otro->folio])
            ->log('mismo_hecho_descartado');

        return response()->json(['mismo_hecho' => $sugerencias->de($incidente)]);
    }
}
```

`routes/consola/mismo-hecho.php`

```php
<?php

declare(strict_types=1);

use App\Http\Controllers\Consola\MismoHechoController;
use Illuminate\Support\Facades\Route;

/*
|--------------------------------------------------------------------------
| «Posible mismo hecho» en la ficha de la sala
|--------------------------------------------------------------------------
|
| `require`-ido desde routes/consola.php DENTRO del grupo de la sala: hereda
| su middleware (sesión, MFA, throttle:consola, CSP) sin repetirlo acá, igual
| que routes/consola/plantillas.php. Con el interruptor
| `sugerencia-de-mismo-hecho` apagado el controlador responde 404.
|
| El nombre es parte del contrato: la lista blanca de Ziggy lo enumera
| (config/ziggy.php).
*/

Route::post('/sala/incidentes/{incidente}/mismo-hecho/{otro}/descartar', [MismoHechoController::class, 'descartar'])->name('sala.mismo_hecho.descartar');
```

Archivos que cambian:

`routes/consola.php` (dentro del grupo de la sala, después del `require` de la demostración):

```diff
--- a/routes/consola.php
+++ b/routes/consola.php
@@ -136,4 +136,7 @@
         // Modo demostración (spec 2026-09-30-modo-demostracion-design.md):
         // sólo local/testing/demo con el interruptor encendido.
         require __DIR__.'/consola/demostracion.php';
+        // «Posible mismo hecho» en la ficha (interruptor `sugerencia-de-mismo-hecho`):
+        // mismo patrón, un archivo propio.
+        require __DIR__.'/consola/mismo-hecho.php';
     });
```

`config/ziggy.php` (la ruta nueva entra a la lista blanca; el cliente la construye con `route()`):

```diff
--- a/config/ziggy.php
+++ b/config/ziggy.php
@@ -108,6 +108,7 @@
         'consola.sala.resolver',
         'consola.sala.cancelar',
         'consola.sala.ficha',
+        'consola.sala.mismo_hecho.descartar',
         'consola.sala.enterado',
         'consola.sala.enterado.deshacer',
         'consola.sala.llegadas',
```

`app/Data/Consola/Sala/FichaDeIncidenteData.php` (una clave más, al final):

```diff
--- a/app/Data/Consola/Sala/FichaDeIncidenteData.php
+++ b/app/Data/Consola/Sala/FichaDeIncidenteData.php
@@ -45,5 +45,7 @@
         public array $fotos,
         public array $historial,
         public ?AntecedentesDeLaCuadraData $antecedentes,
+        /** Otros avisos que pueden ser el mismo hecho; null con el interruptor apagado o si no aplica. */
+        public ?PosibleMismoHechoData $mismo_hecho = null,
     ) {}
 }
```

`app/Support/Consola/ArmadorDeFicha.php` (inyecta el servicio, llena la clave y traduce la entrada de bitácora a palabras):

```diff
--- a/app/Support/Consola/ArmadorDeFicha.php
+++ b/app/Support/Consola/ArmadorDeFicha.php
@@ -26,7 +26,10 @@
  */
 final class ArmadorDeFicha
 {
-    public function __construct(private readonly AntecedentesDeLaCuadra $antecedentes) {}
+    public function __construct(
+        private readonly AntecedentesDeLaCuadra $antecedentes,
+        private readonly PosibleMismoHecho $mismoHecho,
+    ) {}
 
     public function armar(Incidente $incidente): FichaDeIncidenteData
     {
@@ -53,6 +56,7 @@
             fotos: $this->fotos($incidente),
             historial: $this->historial($incidente),
             antecedentes: $this->antecedentes->de($incidente),
+            mismo_hecho: $this->mismoHecho->de($incidente),
         );
     }
 
@@ -200,10 +204,20 @@
             'transicion' => $this->tituloDeTransicion($registro),
             'apoyo_sumado' => 'Se sumó un móvil de apoyo',
             'apoyo_liberado' => 'Se liberó un móvil de apoyo',
+            'mismo_hecho_descartado' => $this->tituloDeMismoHechoDescartado($registro),
             default => $this->humanizar((string) $registro->description),
         };
     }
 
+    private function tituloDeMismoHechoDescartado(Activity $registro): string
+    {
+        $folio = $registro->getProperty('otro_folio');
+
+        return is_string($folio) && $folio !== ''
+            ? "Se descartó que sea el mismo hecho que el aviso {$folio}"
+            : 'Se descartó que sea el mismo hecho que otro aviso';
+    }
+
     private function tituloDeTransicion(Activity $registro): string
     {
         $de = $registro->getProperty('de');
```

`resources/js/consola/types/generated.d.ts` (la clave nueva de la ficha; mismo criterio que en la Tarea 1):

```diff
--- a/resources/js/consola/types/generated.d.ts
+++ b/resources/js/consola/types/generated.d.ts
@@ -160,6 +169,7 @@
 fotos: App.Data.Consola.Sala.FotoDeFichaData[],
 historial: App.Data.Consola.Sala.HitoDeFichaData[],
 antecedentes: App.Data.Consola.Sala.AntecedentesDeLaCuadraData | null,
+mismo_hecho: App.Data.Consola.Sala.PosibleMismoHechoData | null,
 };
 export type FotoDeFichaData = {
 url: string,
```

`tests/Feature/Consola/FichaDeIncidenteTest.php` (la lista cerrada de claves de la ficha suma `mismo_hecho` al final; es el único cambio en ese archivo):

```diff
--- a/tests/Feature/Consola/FichaDeIncidenteTest.php
+++ b/tests/Feature/Consola/FichaDeIncidenteTest.php
@@ -53,7 +53,7 @@
 
     $respuesta = $this->actingAs(operadorDeFicha())->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertOk();
 
-    expect(array_keys($respuesta->json()))->toBe(['id', 'folio', 'tipo', 'tipo_codigo', 'prioridad', 'estado', 'estado_label', 'origen', 'direccion', 'latitud', 'longitud', 'relato', 'creado_en', 'patrulla', 'protocolo', 'notas_del_vecino', 'nota_de_cierre', 'desenlace', 'derivaciones', 'fotos', 'historial', 'antecedentes'])
+    expect(array_keys($respuesta->json()))->toBe(['id', 'folio', 'tipo', 'tipo_codigo', 'prioridad', 'estado', 'estado_label', 'origen', 'direccion', 'latitud', 'longitud', 'relato', 'creado_en', 'patrulla', 'protocolo', 'notas_del_vecino', 'nota_de_cierre', 'desenlace', 'derivaciones', 'fotos', 'historial', 'antecedentes', 'mismo_hecho'])
         ->and($respuesta->getContent())
         ->not->toContain('Juana')
         ->not->toContain('11112222')
```

Reglas:

- El controlador responde 404 con el interruptor apagado ANTES de mirar permisos (la ruta «no existe»).
- Sólo se descarta un par que el servicio esté sugiriendo en ese momento; si no, 409 con `{"mensaje": "Esa sugerencia ya no está vigente."}` (la clave `mensaje` es la que ya lee `resources/js/consola/sala/api.ts:37`).
- La ruta hereda `throttle:consola`, MFA y CSRF del grupo de la sala; no se le agrega middleware propio.

Tests de aceptación. Archivo nuevo `tests/Feature/Consola/DescartarMismoHechoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Models\DescarteDeMismoHecho;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * «No es el mismo hecho»: el operador descarta la sugerencia con un gesto, la
 * sugerencia no vuelve para ese par (en ninguno de los dos sentidos) y queda
 * en la bitácora quién lo dijo.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    $this->freezeTime();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $tipo = TipoIncidente::factory()->create(['nombre' => 'Robo']);
    $base = ['tipo_incidente_id' => $tipo->id, 'estado' => EstadoIncidente::SinConfirmar, 'latitud' => -34.065, 'longitud' => -70.725];
    $this->primero = Incidente::factory()->create($base + ['created_at' => now()->subMinutes(10)]);
    $this->nuevo = Incidente::factory()->create($base);
});

function urlDeDescarte(Incidente $incidente, Incidente $otro): string
{
    return "/consola/sala/incidentes/{$incidente->id}/mismo-hecho/{$otro->id}/descartar";
}

it('con el interruptor apagado la ruta no existe para nadie', function () {
    $this->actingAs($this->operador)->postJson(urlDeDescarte($this->nuevo, $this->primero))->assertNotFound();

    expect(DescarteDeMismoHecho::query()->count())->toBe(0);
});

it('descarta la sugerencia, la deja en la bitácora y no vuelve en ninguno de los dos sentidos', function () {
    Feature::activate('sugerencia-de-mismo-hecho');

    $this->actingAs($this->operador)
        ->postJson(urlDeDescarte($this->nuevo, $this->primero))
        ->assertOk()
        ->assertExactJson(['mismo_hecho' => ['radio_m' => 200, 'ventana_min' => 60, 'candidatos' => []]]);

    $descarte = DescarteDeMismoHecho::query()->sole();
    expect($descarte->incidente_menor_id)->toBe($this->primero->id)
        ->and($descarte->incidente_mayor_id)->toBe($this->nuevo->id)
        ->and($descarte->user_id)->toBe($this->operador->id);

    $registro = Activity::query()->where('log_name', 'despacho')->where('description', 'mismo_hecho_descartado')->sole();
    expect($registro->causer_id)->toBe($this->operador->id)
        ->and($registro->subject_id)->toBe($this->nuevo->id)
        ->and($registro->getProperty('otro_incidente_id'))->toBe($this->primero->id)
        ->and($registro->getProperty('otro_folio'))->toBe($this->primero->folio);

    // Desde el otro aviso tampoco se sugiere: el par vale en los dos sentidos.
    $this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$this->primero->id}/ficha")
        ->assertOk()
        ->assertJsonPath('mismo_hecho.candidatos', []);
});

it('descartar dos veces el mismo par responde que ya no está vigente y no duplica', function () {
    Feature::activate('sugerencia-de-mismo-hecho');

    $this->actingAs($this->operador)->postJson(urlDeDescarte($this->nuevo, $this->primero))->assertOk();
    $this->actingAs($this->operador)
        ->postJson(urlDeDescarte($this->primero, $this->nuevo))
        ->assertConflict()
        ->assertExactJson(['mensaje' => 'Esa sugerencia ya no está vigente.']);

    expect(DescarteDeMismoHecho::query()->count())->toBe(1);
});

it('no deja descartar un par que el sistema no sugirió', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $ajeno = Incidente::factory()->create(['estado' => EstadoIncidente::SinConfirmar]);

    $this->actingAs($this->operador)->postJson(urlDeDescarte($this->nuevo, $ajeno))->assertConflict();

    expect(DescarteDeMismoHecho::query()->count())->toBe(0)
        ->and(Activity::query()->where('description', 'mismo_hecho_descartado')->count())->toBe(0);
});

it('exige el permiso de despachar', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');

    $this->actingAs($sinPermiso)->postJson(urlDeDescarte($this->nuevo, $this->primero))->assertForbidden();

    expect(DescarteDeMismoHecho::query()->count())->toBe(0);
});

it('la ruta está en la lista blanca de Ziggy y lleva el limitador de la consola', function () {
    $ruta = app('router')->getRoutes()->getByName('consola.sala.mismo_hecho.descartar');

    expect(config('ziggy.only'))->toContain('consola.sala.mismo_hecho.descartar')
        ->and($ruta)->not->toBeNull()
        ->and($ruta->gatherMiddleware())->toContain('throttle:consola', 'mfa');
});

it('la ficha cuenta el descarte en el historial, sin códigos de máquina', function () {
    Feature::activate('sugerencia-de-mismo-hecho');
    $this->actingAs($this->operador)->postJson(urlDeDescarte($this->nuevo, $this->primero))->assertOk();

    $titulos = array_column(
        $this->actingAs($this->operador)->getJson("/consola/sala/incidentes/{$this->nuevo->id}/ficha")->assertOk()->json('historial'),
        'titulo',
    );

    expect($titulos)->toContain("Se descartó que sea el mismo hecho que el aviso {$this->primero->folio}");
});
```

Archivo nuevo `tests/Feature/Consola/FichaConMismoHechoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * La sugerencia viaja en la ficha de la sala. Del otro aviso sólo va lo que la
 * sala ya muestra de cualquier incidente: folio, estado, dirección y hora.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    $this->freezeTime();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $tipo = TipoIncidente::factory()->create(['nombre' => 'Robo']);
    $base = ['tipo_incidente_id' => $tipo->id, 'estado' => EstadoIncidente::SinConfirmar, 'latitud' => -34.065, 'longitud' => -70.725];
    $this->primero = Incidente::factory()->create($base + [
        'created_at' => now()->subMinutes(10),
        'direccion' => 'Los Carrera 450',
        'descripcion' => 'Relato reservado del primer vecino',
        'reportado_por' => 'Juana Denunciante',
        'reportante_telefono' => '+56911112222',
        'reportante_rut_norm' => '198765432',
        'reportante_correo' => 'juana.denunciante@example.com',
    ]);
    $this->nuevo = Incidente::factory()->create($base + ['direccion' => 'Los Carrera 455']);
});

it('con el interruptor apagado la ficha lleva la clave en null', function () {
    $this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$this->nuevo->id}/ficha")
        ->assertOk()
        ->assertJsonPath('mismo_hecho', null);
});

it('encendido, la ficha trae el otro aviso sin relato ni reportante', function () {
    Feature::activate('sugerencia-de-mismo-hecho');

    $respuesta = $this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$this->nuevo->id}/ficha")
        ->assertOk();

    expect($respuesta->json('mismo_hecho'))->toBe([
        'radio_m' => 200,
        'ventana_min' => 60,
        'candidatos' => [[
            'id' => $this->primero->id,
            'folio' => $this->primero->folio,
            'estado' => 'sin_confirmar',
            'estado_label' => 'Por confirmar',
            'direccion' => 'Los Carrera 450',
            'creado_en' => now()->subMinutes(10)->toIso8601String(),
            'distancia_m' => 0,
        ]],
    ])
        ->and($respuesta->getContent())
        ->not->toContain('Relato reservado')
        ->not->toContain('Juana')
        ->not->toContain('11112222')
        ->not->toContain('198765432')
        ->not->toContain('juana.denunciante');
});
```

Verificación:

```bash
bash "$S/verificar.sh" denuncias-repetidas 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/DescartarMismoHechoTest.php tests/Feature/Consola/FichaConMismoHechoTest.php'
bash "$S/verificar.sh" denuncias-repetidas 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/DescartarMismoHechoTest.php tests/Feature/Consola/FichaConMismoHechoTest.php'
bash "$S/verificar.sh" denuncias-repetidas 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/FichaDeIncidenteTest.php tests/Feature/Consola/TiposGeneradosAlDiaTest.php tests/Feature/Consola/ReproduccionDeIncidenteTest.php tests/Feature/Consola/AntecedentesDeLaCuadraTest.php tests/Feature/Consola/PropsDeLaConsolaSonDataTest.php tests/Feature/Consola/FronteraDeLaConsolaTest.php tests/Feature/Consola/PosibleMismoHechoTest.php'
bash "$S/verificar.sh" denuncias-repetidas 2 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncias-repetidas 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Consola/MismoHechoController.php app/Support/Consola/ArmadorDeFicha.php app/Data/Consola/Sala/FichaDeIncidenteData.php'
bash "$S/verificar.sh" denuncias-repetidas 2 './vendor/bin/pint --test app/Http/Controllers/Consola/MismoHechoController.php app/Support/Consola/ArmadorDeFicha.php app/Data/Consola/Sala routes/consola.php routes/consola/mismo-hecho.php config/ziggy.php tests/Feature/Consola/DescartarMismoHechoTest.php tests/Feature/Consola/FichaConMismoHechoTest.php tests/Feature/Consola/FichaDeIncidenteTest.php'
```

Commit: `feat(sala): la ficha trae el posible mismo hecho y el operador puede descartarlo con bitácora`

## Tarea 3

**La sección «Posible mismo hecho» en la ficha de la sala (React), y la documentación.**

`resources/js/consola/components/sala/FichaDeIncidente.tsx`:

```diff
--- a/resources/js/consola/components/sala/FichaDeIncidente.tsx
+++ b/resources/js/consola/components/sala/FichaDeIncidente.tsx
@@ -5,9 +5,10 @@
  * NUNCA nada del reportante: `FichaDeIncidenteData` ya lo garantiza del lado
  * del servidor, y acá no se agrega ningún dato nuevo.
  */
-import { useEffect, useState } from 'react';
+import { useEffect, useRef, useState } from 'react';
 import { Boton } from '@/consola/components/ui/Boton';
 import { Modal } from '@/consola/components/ui/Modal';
+import { formatearFechaHora } from '@/consola/lib/fecha';
 import { usePermiso } from '@/consola/lib/permisos';
 import { useRuta } from '@/consola/lib/ruta';
 import { ejecutarAccion } from '@/consola/sala/acciones';
@@ -35,6 +36,10 @@
     // La foto abierta en la galería (null = cerrada); se cierra al cambiar de incidente.
     const [fotoAbierta, setFotoAbierta] = useState<number | null>(null);
     useEffect(() => setFotoAbierta(null), [id]);
+    // «No es el mismo hecho»: el candidato cuyo descarte está en vuelo, y lo que se le dice al operador después.
+    const [descartandoMismoHecho, setDescartandoMismoHecho] = useState<number | null>(null);
+    const [avisoDeMismoHecho, setAvisoDeMismoHecho] = useState<{ texto: string; error: boolean } | null>(null);
+    useEffect(() => setAvisoDeMismoHecho(null), [id]);
 
     const cerrar = () => despachar({ tipo: 'ficha', id: null });
 
@@ -94,6 +99,25 @@
         }
     };
 
+    const descartarMismoHecho = async (otro: { id: number; folio: string }) => {
+        if (id === null) {
+            return;
+        }
+
+        setDescartandoMismoHecho(otro.id);
+        setAvisoDeMismoHecho(null);
+
+        try {
+            const respuesta = await pedir<{ mismo_hecho: DatosDeFicha['mismo_hecho'] }>(ruta('consola.sala.mismo_hecho.descartar', { incidente: id, otro: otro.id }), { metodo: 'POST' });
+            setFicha((actual) => (actual !== null && actual.id === id ? { ...actual, mismo_hecho: respuesta.mismo_hecho } : actual));
+            setAvisoDeMismoHecho({ texto: `Listo: ${otro.folio} ya no se sugiere como el mismo hecho.`, error: false });
+        } catch (e: unknown) {
+            setAvisoDeMismoHecho({ texto: e instanceof ErrorDeSala ? e.message : 'No se pudo descartar la sugerencia.', error: true });
+        } finally {
+            setDescartandoMismoHecho(null);
+        }
+    };
+
     const alEncolar = async (turnoId: number) => {
         if (id === null) {
             return;
@@ -141,6 +165,17 @@
                         </section>
                     ) : null}
 
+                    {ficha.mismo_hecho && (ficha.mismo_hecho.candidatos.length > 0 || avisoDeMismoHecho !== null) ? (
+                        <PosibleMismoHecho
+                            mismoHecho={ficha.mismo_hecho}
+                            puedeDescartar={puedeDespachar}
+                            descartando={descartandoMismoHecho}
+                            aviso={avisoDeMismoHecho}
+                            alDescartar={(otro) => void descartarMismoHecho(otro)}
+                            alVer={(otroId) => despachar({ tipo: 'ficha', id: otroId })}
+                        />
+                    ) : null}
+
                     {ficha.antecedentes ? <Antecedentes antecedentes={ficha.antecedentes} /> : null}
 
                     {ficha.notas_del_vecino.length > 0 ? (
@@ -329,3 +364,77 @@
     );
 }
 
+
+type MismoHecho = NonNullable<DatosDeFicha['mismo_hecho']>;
+type CandidatoDeMismoHecho = MismoHecho['candidatos'][number];
+
+/**
+ * «Posible mismo hecho»: otros avisos del mismo tipo, cerca y recientes. Es una
+ * SUGERENCIA: acá no se une ni se cierra nada. «No es el mismo hecho» la
+ * descarta para ese par y queda en el historial. Del otro aviso sólo se ve lo
+ * que la sala ya muestra de cualquier incidente (folio, estado, dirección, hora).
+ *
+ * Al descartar, el botón desaparece con su fila: el foco va al título de la
+ * sección (`tabIndex={-1}`) para no perderse en el `<body>`, y el resultado se
+ * dice en una región viva (`role="status"`; `role="alert"` si falló).
+ */
+function PosibleMismoHecho({
+    mismoHecho,
+    puedeDescartar,
+    descartando,
+    aviso,
+    alDescartar,
+    alVer,
+}: {
+    mismoHecho: MismoHecho;
+    puedeDescartar: boolean;
+    descartando: number | null;
+    aviso: { texto: string; error: boolean } | null;
+    alDescartar: (otro: CandidatoDeMismoHecho) => void;
+    alVer: (id: number) => void;
+}) {
+    const titulo = useRef<HTMLHeadingElement>(null);
+    const cuantos = mismoHecho.candidatos.length;
+
+    useEffect(() => {
+        if (aviso !== null && !aviso.error) {
+            titulo.current?.focus();
+        }
+    }, [aviso]);
+
+    return (
+        <section aria-labelledby="ficha-mismo-hecho" data-demo="ficha:mismo-hecho" className="rounded-consola border border-borde-2 bg-superficie-2 p-3">
+            <h3 id="ficha-mismo-hecho" ref={titulo} tabIndex={-1} className="font-semibold focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco">
+                Posible mismo hecho
+            </h3>
+            {cuantos > 0 ? (
+                <p>
+                    {cuantos === 1 ? 'Hay otro aviso' : `Hay ${cuantos} avisos`} del mismo tipo a menos de {mismoHecho.radio_m} m y con menos de {mismoHecho.ventana_min} min de diferencia. Es una sugerencia:
+                    el sistema no une ni cierra nada.
+                </p>
+            ) : null}
+            <ul className="mt-2 flex flex-col gap-2">
+                {mismoHecho.candidatos.map((otro) => (
+                    <li key={otro.id} className="flex flex-wrap items-center gap-2">
+                        <span className="min-w-0 flex-1">
+                            <span className="font-medium">{otro.folio}</span> · {otro.estado_label} · {otro.direccion ?? 'Sin dirección'} ·{' '}
+                            {otro.distancia_m === null ? 'misma dirección escrita' : `a ${otro.distancia_m} m`} · entró {formatearFechaHora(otro.creado_en)}
+                        </span>
+                        <Boton type="button" aria-label={`Ver la ficha de ${otro.folio}`} onClick={() => alVer(otro.id)}>
+                            Ver ficha
+                        </Boton>
+                        {puedeDescartar ? (
+                            <Boton type="button" aria-label={`No es el mismo hecho que ${otro.folio}`} ocupado={descartando === otro.id} onClick={() => alDescartar(otro)}>
+                                No es el mismo hecho
+                            </Boton>
+                        ) : null}
+                    </li>
+                ))}
+            </ul>
+            <p role={aviso?.error ? 'alert' : 'status'} className={aviso?.error ? 'mt-2 font-medium text-peligro' : 'mt-2 text-atenuado'}>
+                {aviso?.error ? <span className="font-bold">Error: </span> : null}
+                {aviso?.texto ?? ''}
+            </p>
+        </section>
+    );
+}
```

Reglas de accesibilidad (WCAG 2.2 AA) que el cambio ya cumple y que no se deben perder al transcribir:

- La sección tiene título (`<h3>`) y `aria-labelledby`. Sólo existe si hay candidatos o un resultado que anunciar: con el interruptor apagado no aparece nada.
- Los dos botones de cada fila usan `<Boton>` (44 px, foco visible) y su nombre accesible contiene el texto visible y el folio.
- Al descartar, la fila desaparece: el foco va al título de la sección (`tabIndex={-1}`) y el resultado se dice en una región viva (`role="status"`; `role="alert"` con «Error:» en texto si falló). El color nunca va solo.
- No se usa ningún color nuevo: sólo tokens que ya usa la ficha (`border-borde-2`, `bg-superficie-2`, `text-atenuado`, `text-peligro`).

Tests de aceptación. Archivo nuevo `resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx`:

```tsx
import { fireEvent, render, waitFor, within } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { ErrorDeSala } from '@/consola/sala/api';
import { despachar, leerEstado, restablecerParaPruebas } from '@/consola/sala/store';
import { FichaDeIncidente } from './FichaDeIncidente';

/*
 * «Posible mismo hecho» en la ficha: la sala SUGIERE que este aviso puede ser
 * el mismo hecho que otro reciente. Un gesto la descarta; nada se une solo.
 */
const pedirMock = vi.fn();
let conPermisoDespachar = true;

// Una sola función para toda la prueba: el efecto que pide la ficha depende de su identidad.
const { rutaFalsa } = vi.hoisted(() => ({
    rutaFalsa: (n: string, p?: { incidente?: number; otro?: number }) => `/${n}/${p?.incidente ?? ''}${p?.otro === undefined ? '' : `/${p.otro}`}`,
}));

vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));

vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => conPermisoDespachar }));

vi.mock('@/consola/sala/api', async () => {
    const real = await vi.importActual<typeof import('@/consola/sala/api')>('@/consola/sala/api');

    return { ...real, pedir: (...args: unknown[]) => pedirMock(...args) };
});

const candidato = { id: 7, folio: '2026-000007', estado: 'asignado', estado_label: 'Asignado', direccion: 'Los Carrera 450', creado_en: '2026-11-18T14:05:00-03:00', distancia_m: 80 };
const otroCandidato = { id: 8, folio: '2026-000008', estado: 'sin_confirmar', estado_label: 'Por confirmar', direccion: null, creado_en: '2026-11-18T14:10:00-03:00', distancia_m: null };

function fichaCon(mismoHecho: unknown) {
    return {
        id: 1,
        folio: '2026-000001',
        tipo: 'Robo',
        tipo_codigo: 'robo',
        prioridad: 'alta',
        estado: 'sin_confirmar',
        estado_label: 'Por confirmar',
        origen: 'ciudadano',
        direccion: 'Los Carrera 455',
        latitud: -34.06,
        longitud: -70.72,
        relato: 'Relato del aviso.',
        creado_en: '2026-11-18T14:15:00-03:00',
        patrulla: null,
        protocolo: null,
        notas_del_vecino: [],
        nota_de_cierre: null,
        desenlace: null,
        derivaciones: [],
        fotos: [],
        historial: [{ ts: 1, hora: '18/11 14:15', titulo: 'Entró el aviso' }],
        antecedentes: null,
        mismo_hecho: mismoHecho,
    };
}

/** Abre la ficha 1 y espera, con una consulta barata, a que la sección esté (o a que la ficha cargue sin ella). */
async function abrirFicha(): Promise<HTMLElement> {
    render(<FichaDeIncidente />);
    despachar({ tipo: 'ficha', id: 1 });

    let dialogo: HTMLElement | undefined;
    await waitFor(() => {
        dialogo = Array.from(document.querySelectorAll<HTMLElement>('dialog[open]')).find((d) => d.querySelector('h2')?.textContent === 'Incidente 2026-000001');
        expect(dialogo).toBeDefined();
    });

    return dialogo as HTMLElement;
}

const seccion = () => document.querySelector<HTMLElement>('[data-demo="ficha:mismo-hecho"]');

beforeEach(() => {
    restablecerParaPruebas();
    pedirMock.mockReset();
    conPermisoDespachar = true;
});

describe('FichaDeIncidente — posible mismo hecho', () => {
    it('sin sugerencia (interruptor apagado o nada que sugerir) la sección no existe', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon(null));
        await abrirFicha();
        expect(seccion()).toBeNull();
    });

    it('con candidatos vacíos tampoco aparece', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [] }));
        await abrirFicha();
        expect(seccion()).toBeNull();
    });

    it('muestra cada candidato con folio, estado, dirección y distancia, y dice que es una sugerencia', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [candidato, otroCandidato] }));
        await abrirFicha();

        const bloque = seccion() as HTMLElement;
        expect(within(bloque).getByRole('heading', { level: 3, name: 'Posible mismo hecho' })).not.toBeNull();
        expect(bloque.textContent).toContain('Hay 2 avisos del mismo tipo a menos de 200 m y con menos de 60 min de diferencia');
        expect(bloque.textContent).toContain('el sistema no une ni cierra nada');

        const filas = Array.from(bloque.querySelectorAll('li'));
        expect(filas).toHaveLength(2);
        expect(filas[0]?.textContent).toContain('2026-000007 · Asignado · Los Carrera 450 · a 80 m · entró 18-11-2026 14:05');
        expect(filas[1]?.textContent).toContain('2026-000008 · Por confirmar · Sin dirección · misma dirección escrita');
    });

    it('«No es el mismo hecho» envía el descarte, quita la fila, lo anuncia y deja el foco en el título', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [candidato, otroCandidato] }));
        await abrirFicha();
        pedirMock.mockResolvedValueOnce({ mismo_hecho: { radio_m: 200, ventana_min: 60, candidatos: [otroCandidato] } });

        fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'No es el mismo hecho que 2026-000007' }));

        await waitFor(() => expect((seccion() as HTMLElement).querySelectorAll('li')).toHaveLength(1));
        expect(pedirMock).toHaveBeenLastCalledWith('/consola.sala.mismo_hecho.descartar/1/7', { metodo: 'POST' });
        expect(within(seccion() as HTMLElement).getByRole('status').textContent).toBe('Listo: 2026-000007 ya no se sugiere como el mismo hecho.');
        expect(document.activeElement).toBe(document.getElementById('ficha-mismo-hecho'));
    });

    it('al descartar el último candidato la sección queda con el anuncio, sin lista', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [candidato] }));
        await abrirFicha();
        pedirMock.mockResolvedValueOnce({ mismo_hecho: { radio_m: 200, ventana_min: 60, candidatos: [] } });

        fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'No es el mismo hecho que 2026-000007' }));

        await waitFor(() => expect((seccion() as HTMLElement).querySelectorAll('li')).toHaveLength(0));
        expect(within(seccion() as HTMLElement).getByRole('status').textContent).toContain('2026-000007 ya no se sugiere');
    });

    it('si el servidor lo rechaza, lo dice en texto como error y conserva la fila', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [candidato] }));
        await abrirFicha();
        pedirMock.mockRejectedValueOnce(new ErrorDeSala(409, 'Esa sugerencia ya no está vigente.', {}, null));

        fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'No es el mismo hecho que 2026-000007' }));

        const alerta = await within(seccion() as HTMLElement).findByRole('alert');
        expect(alerta.textContent).toBe('Error: Esa sugerencia ya no está vigente.');
        expect((seccion() as HTMLElement).querySelectorAll('li')).toHaveLength(1);
    });

    it('sin permiso de despachar se ve la sugerencia pero no el botón de descartar', async () => {
        conPermisoDespachar = false;
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [candidato] }));
        await abrirFicha();

        const bloque = seccion() as HTMLElement;
        expect(within(bloque).queryByRole('button', { name: /No es el mismo hecho/ })).toBeNull();
        expect(within(bloque).getByRole('button', { name: 'Ver la ficha de 2026-000007' })).not.toBeNull();
    });

    it('«Ver ficha» abre la ficha del otro aviso', async () => {
        pedirMock.mockResolvedValueOnce(fichaCon({ radio_m: 200, ventana_min: 60, candidatos: [candidato] }));
        await abrirFicha();
        pedirMock.mockResolvedValueOnce({ ...fichaCon(null), id: 7, folio: '2026-000007' });

        fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'Ver la ficha de 2026-000007' }));

        expect(leerEstado().ficha).toBe(7);
        await waitFor(() => expect(pedirMock).toHaveBeenLastCalledWith('/consola.sala.ficha/7'));
    });
});
```

Documentación (misma tarea):

- `CHANGELOG.md`, en `## [Sin publicar]` → `### Agregado`, como primer ítem:

```markdown
- **«Posible mismo hecho» en la ficha de la sala.** Cuando varios vecinos avisan de lo mismo, la ficha de un aviso abierto sugiere los otros avisos del mismo tipo que entraron cerca (200 m) y con poca diferencia de tiempo (60 minutos), con su folio, estado, dirección y hora. Es sólo una sugerencia: el sistema no une ni cierra nada, y cada vecino conserva su folio y su aviso. «No es el mismo hecho» descarta la sugerencia para ese par y queda en el historial quién lo dijo. Un aviso sin ubicación sólo se sugiere si la dirección escrita es la misma. Del otro aviso no se muestra el relato ni nada de quien avisó. **Nace apagado: al desplegar no cambia nada.** Se enciende con `php artisan feature sugerencia-de-mismo-hecho encendida`; los umbrales están en `config/despacho.php` (`mismo_hecho`). **Al desplegar:** una tabla nueva, `descartes_de_mismo_hecho` (aditiva: `docs/migraciones/2026-11-19-descartes-de-mismo-hecho.sql.txt`); tiene que existir ANTES de encender el interruptor. Unir avisos queda para una etapa posterior. Candados: `tests/Feature/Consola/PosibleMismoHechoTest.php`, `tests/Feature/Consola/DescartarMismoHechoTest.php`, `tests/Feature/Consola/FichaConMismoHechoTest.php`, `resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx`.
```

- `docs/manual/roles/operador.md`, al final de la sección `### 2.4 Abrir la ficha del incidente` (antes del título `### 2.5`), este párrafo:

```markdown
**Posible mismo hecho.** Si la central encendió esta función, la ficha de un aviso abierto puede mostrar
la sección **Posible mismo hecho**: otros avisos del mismo tipo que entraron cerca y con poca diferencia
de tiempo, cada uno con su folio, su estado, su dirección y la hora en que entró. Es una sugerencia: el
sistema no une ni cierra nada. Con **Ver ficha** abres el otro aviso para comparar. Si no es el mismo
hecho, toca **No es el mismo hecho**: esa sugerencia no vuelve a aparecer y queda en el historial. Si sí
es el mismo hecho, sigue el procedimiento de siempre para un duplicado (ver 2.5).
```

- `docs/DESPLIEGUE.md`, una subsección nueva inmediatamente antes de `### Segundo factor en la app de terreno`:

```markdown
### Sugerencia de «posible mismo hecho» (`sugerencia-de-mismo-hecho`)

Nace apagada. Apagada, la ficha de la sala no cambia y nada lee la tabla nueva.

1. Antes de encender: la tabla `descartes_de_mismo_hecho` tiene que existir. Con
   `APLICAR_MIGRACIONES=true` la crea el despliegue; si no, aplicar a mano
   `docs/migraciones/2026-11-19-descartes-de-mismo-hecho.sql.txt` (es aditiva).
2. Encender: `php artisan feature sugerencia-de-mismo-hecho encendida`. Surte efecto en la petición
   siguiente, sin redeploy.
3. Umbrales: `config/despacho.php`, clave `mismo_hecho` (`radio_m`, `ventana_min`, `maximo`). Cambiarlos
   es un despliegue.
4. Vuelta atrás: `php artisan feature sugerencia-de-mismo-hecho apagada`. Los descartes ya guardados
   quedan en la tabla y en la bitácora; no molestan.
```

Verificación:

```bash
bash "$S/verificar.sh" denuncias-repetidas 3 --rojo 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx'
bash "$S/verificar.sh" denuncias-repetidas 3 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx'
bash "$S/verificar.sh" denuncias-repetidas 3 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.test.tsx resources/js/consola/pages/ReproduccionDeIncidente.test.tsx resources/js/consola/acentoDeLosControles.test.ts'
bash "$S/verificar.sh" denuncias-repetidas 3 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncias-repetidas 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ManualesReemplazadosTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

Commit: `feat(sala): la ficha muestra el posible mismo hecho y deja descartarlo con un gesto`

## Tarea final

```bash
bash "$S/verificar.sh" denuncias-repetidas final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" denuncias-repetidas final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" denuncias-repetidas final 'npm run test:js'
bash "$S/verificar.sh" denuncias-repetidas final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" denuncias-repetidas final 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncias-repetidas final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" denuncias-repetidas final './vendor/bin/pint --test'
bash "$S/verificar.sh" denuncias-repetidas final 'red-team-fuzzer .'
bash "$S/verificar.sh" denuncias-repetidas final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" denuncias-repetidas final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" denuncias-repetidas final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar consola-sala-protocolo-del-tipo.spec.ts consola-sala.spec.ts'
bash "$S/verificar.sh" denuncias-repetidas final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

Los specs de Playwright corren con el interruptor apagado (su valor de nacimiento): `consola-sala-protocolo-del-tipo.spec.ts` abre la ficha de la sala y `consola-sala.spec.ts` recorre la sala; comprueban que nada cambió para quien no lo encendió. La sección nueva, con el interruptor encendido, la cubren Vitest y Pest; no hay un spec de Playwright para ella en este plan.

## Fuera de alcance

- **Unir avisos** (etapa 2): marcar un aviso como parte de otro conservando el folio y el acuse de cada vecino. Requiere decisiones de César (estado del aviso unido, qué ve el vecino en `/consultar` y en la PWA, si se le avisa y con qué texto, estadísticas, deshacer, quién une). No se crea ninguna columna ni estado para eso en este plan.
- **Insignia «Posible repetido» en la tarjeta** de la sala y cualquier cambio a `IncidenteDeSalaData`, `SalaData`, el store o los eventos de Reverb.
- La sugerencia en el panel Filament (listado y edición de incidentes).
- Sumar el interruptor a «Interruptores del sistema» del panel (`InterruptoresAdministrables`).
- Deshacer un descarte desde la pantalla.
- Sugerir entre tipos distintos, o comparar direcciones «parecidas» (sólo idénticas tras normalizar).
- Cambiar la deduplicación del botón de emergencia o `metrosEntre()`; unificar las otras copias de haversine.
- Encender el interruptor en producción y aplicar la migración: es decisión de despliegue.

PLAN_LISTO
