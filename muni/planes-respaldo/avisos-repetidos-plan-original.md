# Plan: F3, detectar avisos repetidos y proponer agruparlos (avisos-repetidos)

Repo: seguridad-graneros (Municipalidad de Graneros). Worktree: `/tmp/ai-worktrees/seguridad-avisos-repetidos`,
rama `feature/claude-avisos-repetidos-20261124` desde `origin/develop` (ef1f1e7f). Spec:
`docs/superpowers/specs/2026-11-24-avisos-repetidos-design.md` (léela primero: la tabla «Qué existe hoy» explica
por qué se reutiliza `PosibleMismoHecho` y `AgrupadorDeIncidentes` y no se toca `Despachador`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del worktree.
Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

**Preparación (ya hecha):** `vendor/` y `node_modules/` están en el worktree, copiados de un worktree con el mismo
`composer.lock` y `package-lock.json`. No hay `.env` y no hace falta: no lo crees ni lo leas. Los tests PHP se corren
SIEMPRE de a un archivo con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivo>` (MariaDB y Redis
efímeros solo para este worktree), sin `--parallel`.

**Base de test aislada (regla del coordinador, 24-nov):** comprobado. `seg-test.sh` deriva un sufijo del sha256 de la
ruta del worktree y levanta un contenedor MariaDB y uno Redis PROPIOS (`seg-mfa-db-fe7b0c` y `seg-mfa-redis-fe7b0c`
para esta ruta, con `--tmpfs`): la base `sistema_test` vive dentro de ese contenedor y ningún otro worktree la
comparte. No hace falta `.env.testing` ni `DB_DATABASE` propio; no los crees. Al terminar el carril se borran con
`docker rm -f seg-mfa-db-fe7b0c seg-mfa-redis-fe7b0c` (solo esos dos nombres; nunca otros contenedores). Los de JS, `npx vitest run <archivo>`. Prohibido: suites
completas locales, Playwright, `docker compose` del checkout principal. Datos de prueba siempre ficticios.

Para regenerar los tipos TypeScript (Tarea 3 y 4) usa exactamente:
```
docker run --rm -u 1000:1000 -v "$PWD":/app -w /app -e HOME=/tmp -e APP_ENV=testing -e APP_KEY=base64:+A0IapKPysnyJW1OnqAv4M04yBa1ztJGPm1iQZ7yXYs= -e DB_CONNECTION=sqlite -e DB_DATABASE=:memory: -e PRIVACIDAD_SISTEMA=seguridad --entrypoint php seguridad-graneros-app:latest artisan typescript:transform
```
(es la misma clave de pruebas que usa `seg-test.sh`; nunca escribas `generated.d.ts` a mano).

**Archivos compartidos con otras ramas abiertas** (`feature/claude-aviso-proximidad-20261124`, que toca `Despachador`, y
`feature/claude-eta-patrulla-20261124`, que planifica el ETA de patrullas: `SalaController::llegadas`,
`EstimadorDeLlegada`): este plan **NO toca** `app/Services/Despacho/Despachador.php`,
`app/Services/Despacho/AgrupadorDeIncidentes.php`, `app/Http/Controllers/Consola/SalaController.php`,
`app/Support/Consola/ArmadorDeFicha.php` ni `app/Support/Geo.php`. Sí toca, con cambios acotados y localizados, estos
archivos que otra rama puede tocar también: `config/despacho.php` (solo el bloque `mismo_hecho`), `config/ziggy.php`
(una línea), `resources/js/consola/types/generated.d.ts` (regenerado), `resources/js/consola/sala/tipos.ts` (una línea
al final), `resources/js/consola/components/sala/FichaDeIncidente.tsx` (solo la sección «Posible mismo hecho" y su
estado), `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php` (solo la acción `agrupar`). No edites
`CHANGELOG.md`.

## Diagnóstico

Hoy hay dos mecanismos que no se hablan:

- `app/Services/Despacho/AgrupadorDeIncidentes.php:154-215` (`candidatos()`), usado por el modal del panel
  (`app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:836-888`, `principalesSugeridos()` en `:896-912`).
  Criterio amplio: ventana `despacho.agrupacion.ventana_horas` = ±6 h (`config/despacho.php:358`); el mismo tipo **en
  cualquier lugar** (`:188-190` y `estaEnElRango()` `:342-359`, que devuelve `true` para el mismo tipo sin mirar la
  distancia); cualquier otro tipo a ≤ 300 m (`:359`). Aplica el alcance (`:168-171`) y excluye pánicos (`:178-179`).
  Es la lista de lo que **se puede** agrupar y `Despachador.php:714` la revalida con `esCandidato()` (`:314-333`).
- `app/Support/Consola/PosibleMismoHecho.php:39-78` (`de()`), sección «Posible mismo hecho» de la ficha de la consola
  (`ArmadorDeFicha.php:59`, `FichaDeIncidente.tsx:168-176` y `:382-441`). Es casi F3, pero:
  - solo el mismo tipo (`:62`), sin afines;
  - ventana `mismo_hecho.ventana_min` = 60 (`config/despacho.php:340`), sin variable de entorno;
  - excluye solo `Cancelado` (`:64`): propone **Resueltos** y ya **agrupados**, que no se pueden agrupar;
  - **no aplica el alcance** (`:58-71`); con afines entre grupos filtraría casos ajenos;
  - pánico excluido solo por `turno_origen_id` (`:63`, `:94`), no por tipo (`ReglaDelPanico::esPanico`);
  - no tiene caja espacial en la base: trae hasta 200 del mismo tipo y filtra la distancia en PHP (`:72`);
  - solo ofrece «No es el mismo hecho» (`MismoHechoController.php:25-79`); no hay forma de agrupar desde la consola
    (`routes/consola/mismo-hecho.php:22` es la única ruta).
- Coordenadas: `incidentes.latitud`/`longitud` son `DECIMAL(10,7)`
  (`database/migrations/2026_07_29_180001_crear_incidentes.php:24`), no `POINT`. Índices ya existentes:
  `[latitud, longitud]` (`:53`), `[tipo_incidente_id, created_at]` (`:51` y
  `2026_11_19_100000_indice_de_tipo_y_hora_en_incidentes.php:40`). **No hace falta migración.**
- Alcance: `app/Support/Despacho/AlcanceDeIncidentes.php:88-119`. Gestión de riesgo no entra a la consola
  (`app/Http/Middleware/SoloOperacionDeLaCentral.php:32`) pero sí al panel, y tiene `agrupar_incidente`
  (`database/seeders/RolesSeeder.php:254`).
- Auditoría: `Despachador.php:635-639` ya escribe `activity('despacho')->log('agrupacion')` con `causedBy($autor)`,
  `performedOn($principal)` y `agrupado_id`. F3 no agrega otro registro.
- Pánico como principal: `AgrupadorDeIncidentes.php:112-114` (lote) y `:276-278` ya lo impiden.
- Lazy loading: `AppServiceProvider.php:1032` lo impide fuera de producción; cualquier colección de incidentes que
  pase por `ReglaDelPanico::esPanico()` (`ReglaDelPanico.php:30-34`, lee `$incidente->tipo`) necesita
  `with('tipo')`.

## Patrones de diseño (Refactoring Guru)

**No hace falta un patrón GoF nuevo.** Se evaluaron tres:

- Strategy (https://refactoring.guru/es/design-patterns/strategy) para la fuente de afinidades (config o tabla): hay
  una sola fuente (config, decidido en la spec), y Strategy pide al menos dos comportamientos intercambiables en uso.
- Chain of Responsibility (https://refactoring.guru/es/design-patterns/chain-of-responsibility) para los filtros del
  detector: el orden es fijo y todos se aplican siempre; es una consulta con `where`, no una cadena de manejadores.
- Facade (https://refactoring.guru/es/design-patterns/facade): ya existe y se **reutiliza**. `AgrupadorDeIncidentes`
  es la fachada que esconde a `Despachador`; el endpoint nuevo y el panel llaman a la fachada, nunca a `Despachador`.

Lo nuevo es un servicio sin estado (`DetectorDeAvisosRepetidos`) que devuelve un objeto de valor inmutable
(`AvisoRepetidoPropuesto`), y dos adaptadores finos que lo traducen a la forma de cada pantalla
(`PosibleMismoHecho` → `CandidatoDeMismoHechoData` para la consola; `OpcionesDePrincipal` → opciones del `Select` del
panel). No hay jerarquías ni interfaces.

## Tarea 1: configuración y afinidad de tipos

Archivos:
- `config/despacho.php` (modificar solo el bloque `mismo_hecho`, `:330-342`)
- `app/Support/Despacho/AfinidadDeTipos.php` (crear)
- `tests/Feature/Despacho/AfinidadDeTiposTest.php` (crear)

Qué cambiar:

1. En `config/despacho.php`, reemplazar el bloque `mismo_hecho` y su docblock por:
   ```php
   /*
    * Avisos repetidos (F3, spec 2026-11-24-avisos-repetidos) y «Posible mismo
    * hecho» (interruptor `sugerencia-de-mismo-hecho`): cuándo un aviso se
    * PROPONE para agruparlo con otro incidente abierto. Nunca se agrupa solo.
    *
    * `radio_m`: metros máximos entre los dos puntos. `ventana_min`: minutos
    * máximos entre la entrada de uno y la del otro. `maximo`: cuántas
    * propuestas se muestran. Con variable de entorno opcional: César pidió
    * que se ajustaran por despliegue.
    *
    * `afines`: grupos de códigos de tipo que se proponen entre sí (cada grupo
    * es simétrico). En config y no en una tabla: cambia muy rara vez, no hay
    * pantalla que la mantenga y así queda revisada en el PR. Todo código debe
    * existir en `TiposIncidenteSeeder` (lo vigila AfinidadDeTiposTest). VIF y
    * delito sexual no son afines de nada a propósito.
    *
    * Toda propuesta es además candidata de la agrupación (`agrupacion`, más
    * abajo): si alguien configura esto más ancho, manda lo más estrecho.
    */
   'mismo_hecho' => [
       'radio_m' => VariableDeEntorno::entero(env('DESPACHO_AVISOS_REPETIDOS_RADIO_M'), 200),
       'ventana_min' => VariableDeEntorno::entero(env('DESPACHO_AVISOS_REPETIDOS_VENTANA_MIN'), 30),
       'maximo' => VariableDeEntorno::entero(env('DESPACHO_AVISOS_REPETIDOS_MAXIMO'), 5),
       'afines' => [
           ['robo', 'hurto'],
           ['incendio_estructural', 'incendio_pastizal'],
           ['ruidos_molestos', 'consumo_via_publica'],
           ['arbol_o_cable_caido', 'dano_por_sismo'],
       ],
   ],
   ```
   (`VariableDeEntorno` ya está importado en ese archivo; compruébalo con `grep -n "use App\\\\Support\\\\VariableDeEntorno" config/despacho.php`.)
2. Crear `app/Support/Despacho/AfinidadDeTipos.php`:
   ```php
   <?php

   declare(strict_types=1);

   namespace App\Support\Despacho;

   use App\Models\TipoIncidente;

   /**
    * Qué tipos de incidente se proponen entre sí como el mismo hecho (F3).
    *
    * Sale de `config('despacho.mismo_hecho.afines')`: grupos de códigos, cada
    * uno simétrico. Un pánico nunca es afín de nada, aunque alguien lo ponga en
    * la config. Sin estado (Octane).
    */
   final class AfinidadDeTipos
   {
       /** @return list<string> los códigos afines a `$codigo`, sin él mismo */
       public static function codigosAfinesA(string $codigo): array
       {
           if ($codigo === TipoIncidente::CODIGO_PANICO_PATRULLA) {
               return [];
           }

           $afines = [];
           $grupos = config('despacho.mismo_hecho.afines', []);

           foreach (is_array($grupos) ? $grupos : [] as $grupo) {
               if (! is_array($grupo)) {
                   continue;
               }

               $codigos = array_values(array_filter($grupo, 'is_string'));

               if (in_array($codigo, $codigos, true)) {
                   array_push($afines, ...$codigos);
               }
           }

           return array_values(array_unique(array_diff($afines, [$codigo, TipoIncidente::CODIGO_PANICO_PATRULLA])));
       }

       /** @return list<int> los ids de los tipos afines al tipo `$tipoId`, sin él mismo */
       public function idsAfinesA(int $tipoId): array
       {
           $codigo = TipoIncidente::query()->whereKey($tipoId)->value('codigo');

           if (! is_string($codigo)) {
               return [];
           }

           $afines = self::codigosAfinesA($codigo);

           if ($afines === []) {
               return [];
           }

           return array_values(TipoIncidente::query()
               ->whereIn('codigo', $afines)
               ->pluck('id')
               ->map(fn (mixed $id): int => (int) $id)
               ->all());
       }
   }
   ```
3. Crear `tests/Feature/Despacho/AfinidadDeTiposTest.php`:
   ```php
   <?php

   declare(strict_types=1);

   use App\Models\TipoIncidente;
   use App\Support\Despacho\AfinidadDeTipos;
   use Database\Seeders\TiposIncidenteSeeder;
   use Illuminate\Foundation\Testing\RefreshDatabase;

   uses(RefreshDatabase::class);

   /** Evalúa `config/despacho.php` con las variables dadas (null = sin declarar) y devuelve el bloque `mismo_hecho`. */
   function mismoHechoConEntorno(array $variables): array
   {
       $antes = [];

       foreach ($variables as $nombre => $valor) {
           $antes[$nombre] = [$_SERVER[$nombre] ?? null, $_ENV[$nombre] ?? null, getenv($nombre)];

           if ($valor === null) {
               unset($_SERVER[$nombre], $_ENV[$nombre]);
               putenv($nombre);
           } else {
               $_SERVER[$nombre] = $_ENV[$nombre] = $valor;
               putenv("{$nombre}={$valor}");
           }
       }

       try {
           return (require config_path('despacho.php'))['mismo_hecho'];
       } finally {
           foreach ($antes as $nombre => [$server, $env, $getenv]) {
               $server === null ? $_SERVER = array_diff_key($_SERVER, [$nombre => 1]) : $_SERVER[$nombre] = $server;
               $env === null ? $_ENV = array_diff_key($_ENV, [$nombre => 1]) : $_ENV[$nombre] = $env;
               $getenv === false ? putenv($nombre) : putenv("{$nombre}={$getenv}");
           }
       }
   }

   it('por omisión propone a 200 m, 30 min y hasta 5', function () {
       $config = mismoHechoConEntorno([
           'DESPACHO_AVISOS_REPETIDOS_RADIO_M' => null,
           'DESPACHO_AVISOS_REPETIDOS_VENTANA_MIN' => null,
           'DESPACHO_AVISOS_REPETIDOS_MAXIMO' => null,
       ]);

       expect($config['radio_m'])->toBe(200)
           ->and($config['ventana_min'])->toBe(30)
           ->and($config['maximo'])->toBe(5);
   });

   it('los umbrales se ajustan con variables de entorno opcionales', function () {
       $config = mismoHechoConEntorno([
           'DESPACHO_AVISOS_REPETIDOS_RADIO_M' => '120',
           'DESPACHO_AVISOS_REPETIDOS_VENTANA_MIN' => '15',
           'DESPACHO_AVISOS_REPETIDOS_MAXIMO' => '3',
       ]);

       expect($config['radio_m'])->toBe(120)
           ->and($config['ventana_min'])->toBe(15)
           ->and($config['maximo'])->toBe(3);
   });

   it('una variable vacía o no numérica cae al valor por omisión', function () {
       $config = mismoHechoConEntorno([
           'DESPACHO_AVISOS_REPETIDOS_RADIO_M' => '',
           'DESPACHO_AVISOS_REPETIDOS_VENTANA_MIN' => 'media hora',
       ]);

       expect($config['radio_m'])->toBe(200)
           ->and($config['ventana_min'])->toBe(30);
   });

   it('la afinidad es simétrica y no incluye al propio tipo', function () {
       expect(AfinidadDeTipos::codigosAfinesA('robo'))->toBe(['hurto'])
           ->and(AfinidadDeTipos::codigosAfinesA('hurto'))->toBe(['robo'])
           ->and(AfinidadDeTipos::codigosAfinesA('vif'))->toBe([])
           ->and(AfinidadDeTipos::codigosAfinesA('no_existe'))->toBe([]);
   });

   it('un código en dos grupos suma los afines de los dos, sin repetir', function () {
       config()->set('despacho.mismo_hecho.afines', [['robo', 'hurto'], ['robo', 'vehiculo_abandonado', 'hurto']]);

       expect(AfinidadDeTipos::codigosAfinesA('robo'))->toBe(['hurto', 'vehiculo_abandonado']);
   });

   it('un pánico nunca es afín de nada, aunque la config lo diga', function () {
       config()->set('despacho.mismo_hecho.afines', [['robo', TipoIncidente::CODIGO_PANICO_PATRULLA]]);

       expect(AfinidadDeTipos::codigosAfinesA('robo'))->toBe([])
           ->and(AfinidadDeTipos::codigosAfinesA(TipoIncidente::CODIGO_PANICO_PATRULLA))->toBe([]);
   });

   it('una config mal formada no rompe nada', function () {
       config()->set('despacho.mismo_hecho.afines', ['robo', [1, 'robo', 'hurto'], null]);

       expect(AfinidadDeTipos::codigosAfinesA('robo'))->toBe(['hurto']);
   });

   it('resuelve los ids de los tipos afines con la base', function () {
       $this->seed(TiposIncidenteSeeder::class);
       $robo = TipoIncidente::query()->where('codigo', 'robo')->sole();
       $hurto = TipoIncidente::query()->where('codigo', 'hurto')->sole();

       expect(app(AfinidadDeTipos::class)->idsAfinesA($robo->id))->toBe([$hurto->id])
           ->and(app(AfinidadDeTipos::class)->idsAfinesA(999_999))->toBe([]);
   });

   it('todo código de la config de afines existe en el seeder de tipos', function () {
       $this->seed(TiposIncidenteSeeder::class);
       $codigos = collect(config('despacho.mismo_hecho.afines'))->flatten()->unique()->values();

       expect($codigos)->not->toBeEmpty()
           ->and(TipoIncidente::query()->whereIn('codigo', $codigos->all())->count())->toBe($codigos->count());
   });
   ```

Verificación:
```
bash $S/verificar.sh avisos-repetidos 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/AfinidadDeTiposTest.php'
bash $S/verificar.sh avisos-repetidos 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/AfinidadDeTiposTest.php'
```
El rojo se corre con el test creado y SIN la clase ni el bloque de config nuevos. Salida esperada del verde: todos pasan.

Commit: `git commit --only -m 'feat(despacho): umbrales y tipos afines de los avisos repetidos en config' -- config/despacho.php app/Support/Despacho/AfinidadDeTipos.php tests/Feature/Despacho/AfinidadDeTiposTest.php`

## Tarea 2: el detector de avisos repetidos

Archivos:
- `app/Services/Despacho/AvisoRepetidoPropuesto.php` (crear)
- `app/Services/Despacho/DetectorDeAvisosRepetidos.php` (crear)
- `tests/Feature/Despacho/DetectorDeAvisosRepetidosTest.php` (crear)

Qué cambiar:

1. `AvisoRepetidoPropuesto`:
   ```php
   <?php

   declare(strict_types=1);

   namespace App\Services\Despacho;

   use App\Models\Incidente;

   /**
    * Un incidente abierto que se PROPONE como el mismo hecho que un aviso (F3).
    * `incidente` viene con las columnas de `DetectorDeAvisosRepetidos::COLUMNAS`
    * y el tipo cargado: nada del reportante. `distanciaM` es null si se parecen
    * por la dirección escrita y no por el mapa.
    */
   final readonly class AvisoRepetidoPropuesto
   {
       public function __construct(
           public Incidente $incidente,
           public ?int $distanciaM,
           public bool $afin,
       ) {}
   }
   ```
2. `DetectorDeAvisosRepetidos` (sin estado, Octane):
   - `public const TOPE_DE_LA_CONSULTA = 200;`
   - `public const COLUMNAS = ['id', 'folio', 'tipo_incidente_id', 'estado', 'direccion', 'latitud', 'longitud', 'created_at', 'turno_origen_id', 'agrupado_en_id'];`
     (docblock: ni `descripcion` ni ninguna columna `reportante_*`; la propuesta no lleva datos personales del vecino).
   - `public function __construct(private readonly AfinidadDeTipos $afinidad) {}`
   - `public static function admitePropuesta(Incidente $aviso): bool`: `true` solo si `$aviso->estado->estaAbierto()`,
     `$aviso->agrupado_en_id === null`, `$aviso->turno_origen_id === null` y no es pánico por tipo. Para el tipo usa
     `$aviso->loadMissing('tipo')` y después `ReglaDelPanico::esPanico($aviso)`.
   - `/** @param list<int> $excluidos @return list<AvisoRepetidoPropuesto> */ public function proponer(Incidente $aviso, ?User $operador, array $excluidos = []): array`
     1. Si `! self::admitePropuesta($aviso)` o `$aviso->created_at === null`, devuelve `[]`.
     2. `$radio`, `$ventana`, `$maximo` = `(int) config('despacho.mismo_hecho.radio_m' | '.ventana_min' | '.maximo')`.
     3. `$tipos = array_values(array_unique([(int) $aviso->tipo_incidente_id, ...$this->afinidad->idsAfinesA((int) $aviso->tipo_incidente_id)]))`.
     4. La consulta, en este orden:
        ```php
        $consulta = AlcanceDeIncidentes::aplicar(Incidente::query(), $operador)
            ->select(self::COLUMNAS)
            ->with('tipo:id,codigo,nombre,grupo')
            ->whereKeyNot($aviso->id)
            ->whereNotIn('id', $excluidos)
            ->abiertos()
            ->whereNull('agrupado_en_id')
            ->whereNull('turno_origen_id')
            ->whereDoesntHave('tipo', fn (Builder $tipo): Builder => $tipo->where('codigo', TipoIncidente::CODIGO_PANICO_PATRULLA))
            ->whereBetween('created_at', [$creado->copy()->subMinutes($ventana), $creado->copy()->addMinutes($ventana)]);
        ```
        - Si el aviso tiene `latitud` y `longitud`: `->whereIn('tipo_incidente_id', $tipos)` y además
          ```php
          [$deltaLatitud, $deltaLongitud] = self::cajaAlrededor($latitud, $radio);
          $consulta->where(function (Builder $q) use (...): void {
              $q->where(fn (Builder $caja): Builder => $caja
                      ->whereBetween('latitud', [$latitud - $deltaLatitud, $latitud + $deltaLatitud])
                      ->whereBetween('longitud', [$longitud - $deltaLongitud, $longitud + $deltaLongitud]))
                  // Sin coordenadas, solo el mismo tipo (se compara la dirección escrita en PHP).
                  ->orWhere(fn (Builder $sin): Builder => $sin
                      ->where(fn (Builder $n): Builder => $n->whereNull('latitud')->orWhereNull('longitud'))
                      ->where('tipo_incidente_id', $aviso->tipo_incidente_id));
          });
          ```
        - Si no tiene coordenadas: `->where('tipo_incidente_id', $aviso->tipo_incidente_id)` (los afines exigen mapa).
        - Orden y tope: `->orderByRaw('ABS(TIMESTAMPDIFF(SECOND, created_at, ?))', [$creado->format('Y-m-d H:i:s')])->orderByDesc('id')->limit(self::TOPE_DE_LA_CONSULTA)`.
     5. Recorre `$consulta->get()`, pasa cada uno por `evaluar()`, junta los que no son null y corta al llegar a `$maximo`.
   - `private function evaluar(Incidente $aviso, Incidente $otro, int $radio): ?AvisoRepetidoPropuesto`:
     - `$mismoTipo = (int) $otro->tipo_incidente_id === (int) $aviso->tipo_incidente_id`.
     - Si los dos tienen latitud y longitud: `$distancia = (int) round(Geo::distanciaEnMetros(...))`; si `> $radio`, null.
     - Si no: si `! $mismoTipo`, null; si `Direccion::normalizar($aviso->direccion)` es `''` o distinta de la del otro,
       null; `$distancia = null`.
     - **Invariante** (comentario obligatorio): `if (! AgrupadorDeIncidentes::esCandidato($aviso, $otro)) return null;`
       Lo que se propone se puede agrupar, aunque la config de F3 sea más ancha que `despacho.agrupacion`.
     - `return new AvisoRepetidoPropuesto($otro, $distancia, ! $mismoTipo);`
   - `public function esPropuesta(Incidente $aviso, Incidente $otro, ?User $operador): bool`: `true` si `$otro->id` está en
     `proponer($aviso, $operador)`.
   - `private static function cajaAlrededor(float $latitud, int $radio): array` con la misma fórmula de
     `AgrupadorDeIncidentes.php:370-378` (copiar; no la hagas pública allá: ese archivo no se toca).
   - Imports: `App\Models\Incidente`, `App\Models\TipoIncidente`, `App\Models\User`, `App\Support\Despacho\AfinidadDeTipos`,
     `App\Support\Despacho\AlcanceDeIncidentes`, `App\Support\Direccion`, `App\Support\Geo`,
     `Illuminate\Database\Eloquent\Builder`. `ReglaDelPanico` y `AgrupadorDeIncidentes` están en el mismo namespace.
3. Crear `tests/Feature/Despacho/DetectorDeAvisosRepetidosTest.php`:
   ```php
   <?php

   declare(strict_types=1);

   use App\Enums\EstadoIncidente;
   use App\Enums\OrigenIncidente;
   use App\Models\Incidente;
   use App\Models\TipoIncidente;
   use App\Models\Turno;
   use App\Models\User;
   use App\Services\Despacho\AgrupadorDeIncidentes;
   use App\Services\Despacho\AvisoRepetidoPropuesto;
   use App\Services\Despacho\DetectorDeAvisosRepetidos;
   use App\Support\Roles;
   use Database\Seeders\RolesSeeder;
   use Database\Seeders\TiposIncidenteSeeder;
   use Illuminate\Foundation\Testing\RefreshDatabase;
   use Illuminate\Support\Facades\DB;

   uses(RefreshDatabase::class);

   /*
    * F3: cuando entra un aviso, se PROPONEN los incidentes abiertos del mismo
    * tipo o de uno afín, a menos de 200 m y 30 min. Nunca se agrupa solo.
    */
   beforeEach(function () {
       $this->seed(RolesSeeder::class);
       $this->seed(TiposIncidenteSeeder::class);
       $this->freezeTime();
       $this->operador = usuarioConRol(Roles::OPERADOR);
   });

   function detectorTipo(string $codigo): TipoIncidente
   {
       return TipoIncidente::query()->where('codigo', $codigo)->sole();
   }

   /** Un aviso a `$metrosAlNorte` del punto base, entrado hace `$minutos` minutos. */
   function detectorAviso(string $codigo, float $metrosAlNorte, int $minutos, array $extra = []): Incidente
   {
       return Incidente::factory()->create(array_merge([
           'tipo_incidente_id' => detectorTipo($codigo)->id,
           'origen' => OrigenIncidente::Ciudadano,
           'estado' => EstadoIncidente::SinConfirmar,
           'direccion' => 'Los Carrera 450',
           'latitud' => -34.0650000 + $metrosAlNorte / 111_320,
           'longitud' => -70.7250000,
           'created_at' => now()->subMinutes($minutos),
       ], $extra));
   }

   /** @return list<AvisoRepetidoPropuesto> */
   function detectorPropuestas(Incidente $aviso, ?User $operador): array
   {
       return app(DetectorDeAvisosRepetidos::class)->proponer($aviso->refresh(), $operador);
   }

   /** @return list<int> */
   function detectorIds(Incidente $aviso, ?User $operador): array
   {
       return array_map(fn (AvisoRepetidoPropuesto $p): int => (int) $p->incidente->id, detectorPropuestas($aviso, $operador));
   }

   it('propone un incidente abierto del mismo tipo dentro del radio y la ventana', function () {
       $previo = detectorAviso('robo', 120, 10);
       $nuevo = detectorAviso('robo', 0, 0);

       $propuestas = detectorPropuestas($nuevo, $this->operador);

       expect($propuestas)->toHaveCount(1)
           ->and($propuestas[0]->incidente->id)->toBe($previo->id)
           ->and($propuestas[0]->distanciaM)->toBe(120)
           ->and($propuestas[0]->afin)->toBeFalse();
   });

   it('propone un incidente de un tipo afín dentro del radio y la ventana', function () {
       $hurto = detectorAviso('hurto', 80, 5, ['estado' => EstadoIncidente::Asignado]);
       $nuevo = detectorAviso('robo', 0, 0);

       $propuestas = detectorPropuestas($nuevo, $this->operador);

       expect(array_map(fn ($p) => $p->incidente->id, $propuestas))->toBe([$hurto->id])
           ->and($propuestas[0]->afin)->toBeTrue();
   });

   it('no propone fuera del radio, ni del mismo tipo', function () {
       detectorAviso('robo', 250, 5);
       detectorAviso('hurto', 250, 5);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([]);
   });

   it('no propone fuera de la ventana de tiempo', function () {
       detectorAviso('robo', 10, 40);
       detectorAviso('hurto', 10, 31);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([]);
   });

   it('no propone otro tipo que no es afín, aunque esté al lado', function () {
       detectorAviso('vif', 10, 5);
       detectorAviso('ruidos_molestos', 10, 5);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([]);
   });

   it('no propone incidentes cerrados, ya agrupados ni borrados', function () {
       detectorAviso('robo', 10, 5, ['estado' => EstadoIncidente::Resuelto]);
       detectorAviso('robo', 10, 5, ['estado' => EstadoIncidente::Cancelado]);
       detectorAviso('robo', 10, 5)->delete();
       $principal = detectorAviso('robo', 30, 8);
       $agrupado = detectorAviso('robo', 10, 6);
       app(AgrupadorDeIncidentes::class)->agrupar($agrupado, $principal, $this->operador);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([$principal->id]);
   });

   it('no propone nada para un aviso cerrado o ya agrupado', function () {
       detectorAviso('robo', 10, 5);
       $cerrado = detectorAviso('robo', 0, 0, ['estado' => EstadoIncidente::Resuelto]);

       expect(detectorIds($cerrado, $this->operador))->toBe([])
           ->and(DetectorDeAvisosRepetidos::admitePropuesta($cerrado))->toBeFalse();
   });

   it('un pánico ni recibe propuestas ni se propone, por turno o por tipo', function () {
       $panicoTipo = TipoIncidente::factory()->create(['codigo' => TipoIncidente::CODIGO_PANICO_PATRULLA]);
       $turno = Turno::factory()->create();
       $panicoDeTurno = detectorAviso('robo', 10, 5, ['turno_origen_id' => $turno->id]);
       $panicoPorTipo = Incidente::factory()->create([
           'tipo_incidente_id' => $panicoTipo->id, 'estado' => EstadoIncidente::Pendiente,
           'latitud' => -34.0650, 'longitud' => -70.7250, 'created_at' => now()->subMinutes(3),
       ]);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([])
           ->and(detectorIds($panicoDeTurno, $this->operador))->toBe([])
           ->and(detectorIds($panicoPorTipo, $this->operador))->toBe([]);
   });

   it('gestión de riesgo no recibe propuestas fuera de su alcance, aunque sean afines', function () {
       // Una afinidad entre grupos, a propósito, para que la prueba sea sobre el alcance.
       config()->set('despacho.mismo_hecho.afines', [['incendio_estructural', 'robo']]);
       $gestor = usuarioConRol(Roles::GESTION_RIESGO);
       $robo = detectorAviso('robo', 20, 5);
       $otroIncendio = detectorAviso('incendio_estructural', 30, 6);
       $incendio = detectorAviso('incendio_estructural', 0, 0);

       expect(detectorIds($incendio, $gestor))->toBe([$otroIncendio->id])
           ->and(detectorIds($incendio, $this->operador))->toBe([$robo->id, $otroIncendio->id]);
   });

   it('los umbrales salen de la configuración', function () {
       config()->set('despacho.mismo_hecho.radio_m', 60);
       config()->set('despacho.mismo_hecho.ventana_min', 15);
       $dentro = detectorAviso('robo', 50, 10);
       detectorAviso('robo', 80, 10);
       detectorAviso('robo', 50, 20);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([$dentro->id]);
   });

   it('nunca propone lo que la agrupación rechazaría, aunque F3 esté configurado más ancho', function () {
       config()->set('despacho.agrupacion.radio_m', 100);
       detectorAviso('hurto', 150, 5);           // afín a 150 m: F3 sí, la agrupación no
       $mismoTipo = detectorAviso('robo', 150, 5); // mismo tipo: la agrupación lo acepta a cualquier distancia
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([$mismoTipo->id]);
   });

   it('ordena por cercanía en el tiempo y respeta el máximo', function () {
       config()->set('despacho.mismo_hecho.maximo', 2);
       detectorAviso('robo', 10, 25);
       $segundo = detectorAviso('robo', 10, 15);
       $primero = detectorAviso('robo', 10, 5);
       $nuevo = detectorAviso('robo', 0, 0);

       expect(detectorIds($nuevo, $this->operador))->toBe([$primero->id, $segundo->id]);
   });

   it('sin coordenadas solo propone el mismo tipo con la misma dirección escrita', function () {
       $misma = detectorAviso('robo', 0, 5);
       detectorAviso('hurto', 0, 5);
       detectorAviso('robo', 0, 5, ['direccion' => 'Los Carrera 999']);
       $nuevo = detectorAviso('robo', 0, 0, ['latitud' => null, 'longitud' => null, 'direccion' => '  los   CARRERA 450 ']);

       $propuestas = detectorPropuestas($nuevo, $this->operador);

       expect(array_map(fn ($p) => $p->incidente->id, $propuestas))->toBe([$misma->id])
           ->and($propuestas[0]->distanciaM)->toBeNull();
   });

   it('la propuesta no trae relato ni datos del reportante', function () {
       detectorAviso('robo', 10, 5, [
           'descripcion' => 'Relato ficticio de prueba',
           'reportante_telefono' => '+56900000000',
           'reportante_correo' => 'vecina@example.test',
       ]);
       $nuevo = detectorAviso('robo', 0, 0);

       $atributos = array_keys(detectorPropuestas($nuevo, $this->operador)[0]->incidente->getAttributes());

       expect($atributos)->toEqualCanonicalizing(DetectorDeAvisosRepetidos::COLUMNAS)
           ->and(collect($atributos)->filter(fn (string $c): bool => str_starts_with($c, 'reportante_') || $c === 'descripcion'))->toBeEmpty();
   });

   it('es una sola consulta acotada, sin una consulta por candidato', function () {
       $contar = function (Incidente $aviso): int {
           $n = 0;
           DB::listen(function () use (&$n): void {
               $n++;
           });
           detectorPropuestas($aviso, $this->operador);
           DB::flushQueryLog();

           return $n;
       };

       $uno = detectorAviso('robo', 0, 0);
       detectorAviso('robo', 10, 5);
       $conUno = $contar($uno);

       for ($i = 0; $i < 15; $i++) {
           detectorAviso($i % 2 === 0 ? 'robo' : 'hurto', 10 + $i, 1 + $i);
       }
       $conVarios = $contar($uno);

       expect($conVarios)->toBe($conUno);
   });

   it('la consulta de candidatos lleva la caja espacial y el tope en la base', function () {
       $nuevo = detectorAviso('robo', 0, 0);
       $consultas = [];
       DB::listen(function ($consulta) use (&$consultas): void {
           if (str_contains($consulta->sql, 'TIMESTAMPDIFF')) {
               $consultas[] = $consulta->sql;
           }
       });

       detectorPropuestas($nuevo, $this->operador);

       expect($consultas)->toHaveCount(1)
           ->and($consultas[0])->toContain('`latitud` between')
           ->and($consultas[0])->toContain('`longitud` between')
           ->and($consultas[0])->toContain('limit 200')
           ->and($consultas[0])->not->toContain('`descripcion`');
   });

   it('esPropuesta dice si un par es hoy una propuesta vigente', function () {
       $previo = detectorAviso('robo', 10, 5);
       $lejos = detectorAviso('robo', 900, 5);
       $nuevo = detectorAviso('robo', 0, 0);
       $detector = app(DetectorDeAvisosRepetidos::class);

       expect($detector->esPropuesta($nuevo, $previo, $this->operador))->toBeTrue()
           ->and($detector->esPropuesta($nuevo, $lejos, $this->operador))->toBeFalse();
   });
   ```
   Si `DB::listen` acumula listeners entre llamadas en el test de N+1, usa en su lugar
   `DB::enableQueryLog(); DB::flushQueryLog(); …; count(DB::getQueryLog())` dentro de `$contar` y deja el resto igual.
   En el test de alcance, el orden `[$robo->id, $otroIncendio->id]` es el de cercanía en el tiempo (5 y 6 min); no lo
   cambies.

Verificación:
```
bash $S/verificar.sh avisos-repetidos 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/DetectorDeAvisosRepetidosTest.php'
bash $S/verificar.sh avisos-repetidos 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/DetectorDeAvisosRepetidosTest.php'
bash $S/verificar.sh avisos-repetidos 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/AgrupadorDeIncidentesTest.php'
```

Commit: `git commit --only -m 'feat(despacho): detector de avisos repetidos con caja espacial, alcance y tipos afines' -- app/Services/Despacho/AvisoRepetidoPropuesto.php app/Services/Despacho/DetectorDeAvisosRepetidos.php tests/Feature/Despacho/DetectorDeAvisosRepetidosTest.php`

## Tarea 3: la ficha de la consola usa el detector

Archivos:
- `app/Support/Consola/PosibleMismoHecho.php` (modificar)
- `app/Data/Consola/Sala/CandidatoDeMismoHechoData.php` (modificar)
- `app/Http/Controllers/Consola/MismoHechoController.php` (modificar solo `descartar()`)
- `resources/js/consola/types/generated.d.ts` (regenerar, no a mano)
- `tests/Feature/Consola/PosibleMismoHechoTest.php` (modificar)
- `tests/Feature/Consola/DescartarMismoHechoTest.php` (modificar)
- `tests/Feature/Consola/FichaConMismoHechoTest.php` (modificar: `:58` fija `'ventana_min' => 60`)
- cualquier otro test PHP que fije `'ventana_min' => 60` en la salida de la ficha (búscalo, ver abajo)

Qué cambiar:

1. `CandidatoDeMismoHechoData`: el constructor queda, en este orden:
   `id`, `folio`, `?string $tipo`, `estado`, `estado_label`, `?string $direccion`, `creado_en`, `?int $distancia_m`,
   `bool $afin`. Docblock de `tipo`: «nombre del tipo; importa cuando es afín». De `afin`: «true si es de un tipo
   afín y no del mismo tipo».
2. `PosibleMismoHecho`:
   - Constructor: `public function __construct(private readonly DetectorDeAvisosRepetidos $detector) {}`.
   - `public const TOPE_DE_CANDIDATOS = DetectorDeAvisosRepetidos::TOPE_DE_LA_CONSULTA;` (lo usa un test).
   - `de(Incidente $incidente, ?User $operador = null): ?PosibleMismoHechoData`: null si el interruptor está apagado o
     `! DetectorDeAvisosRepetidos::admitePropuesta($incidente)`. `$operador ??= AlcanceDeIncidentes::usuario();`.
     Los descartes se leen igual que hoy (`:51-56`). Los candidatos son
     `$this->detector->proponer($incidente, $operador, $descartados)` mapeados a `CandidatoDeMismoHechoData`
     (`tipo: $p->incidente->tipo?->nombre`, `distancia_m: $p->distanciaM`, `afin: $p->afin`, el resto como hoy).
     `radio_m` y `ventana_min` salen de la config como hoy.
   - `esCandidato(Incidente $incidente, Incidente $otro, ?User $operador = null): bool` igual que hoy, pasando el operador.
   - Borrar `admiteSugerencia()` y `candidato()` (pasan al detector). Docblock de la clase: «Propone (F3) los
     incidentes abiertos del mismo tipo o de uno afín, cerca en el mapa y en el tiempo, dentro del alcance de quien
     mira. Nunca agrupa: agrupa una persona (MismoHechoController::agrupar).»
   - `ArmadorDeFicha` NO se toca: sigue llamando `de($incidente)` y el operador sale de la sesión.
3. `MismoHechoController::descartar()`: pasar `$autor` a `esCandidato($incidente, $otro, $autor)` y a
   `de($incidente, $autor)`. Nada más.
4. Regenerar `generated.d.ts` con el comando de la cabecera.
5. Tests que cambian (son cambios conscientes, listados en la spec):
   - `PosibleMismoHechoTest.php`, test «sugiere los avisos del mismo tipo…»: `$antes` pasa de `40` a `25` minutos;
     `'ventana_min' => 30`; cada candidato esperado agrega `'tipo' => 'Robo'` después de `folio` y `'afin' => false`
     al final; el `creado_en` de `$antes` pasa a `now()->subMinutes(25)`. Renombrarlo a «propone los avisos abiertos
     del mismo tipo, cercanos y recientes, del más nuevo al más viejo».
   - Test «no ofrece avisos cancelados ni borrados»: renombrar a «no ofrece avisos cerrados, agrupados ni borrados» y
     esperar `[]` (el Resuelto ya no se ofrece).
   - Agregar al final de `PosibleMismoHechoTest.php`:
     ```php
     it('ofrece los avisos abiertos de un tipo afín, marcados como afines', function () {
         Feature::activate('sugerencia-de-mismo-hecho');
         $hurto = TipoIncidente::factory()->create(['nombre' => 'Hurto', 'codigo' => 'hurto_ficticio']);
         $this->robo->forceFill(['codigo' => 'robo_ficticio'])->save();
         config()->set('despacho.mismo_hecho.afines', [['robo_ficticio', 'hurto_ficticio']]);
         $afin = avisoParaMismoHecho($hurto, 50, 5);
         $nuevo = avisoParaMismoHecho($this->robo, 0, 0);

         $candidatos = sugerenciaDe($nuevo)['candidatos'];

         expect(array_column($candidatos, 'id'))->toBe([$afin->id])
             ->and($candidatos[0]['tipo'])->toBe('Hurto')
             ->and($candidatos[0]['afin'])->toBeTrue();
     });

     it('la propuesta solo lleva datos del hecho, nada del vecino', function () {
         Feature::activate('sugerencia-de-mismo-hecho');
         avisoParaMismoHecho($this->robo, 20, 5, ['descripcion' => 'Relato ficticio de prueba', 'reportante_correo' => 'vecina@example.test']);
         $nuevo = avisoParaMismoHecho($this->robo, 0, 0);

         $candidato = sugerenciaDe($nuevo)['candidatos'][0];

         expect(array_keys($candidato))->toBe(['id', 'folio', 'tipo', 'estado', 'estado_label', 'direccion', 'creado_en', 'distancia_m', 'afin'])
             ->and(json_encode($candidato))->not->toContain('vecina@example.test')
             ->and(json_encode($candidato))->not->toContain('Relato ficticio');
     });
     ```
   - `DescartarMismoHechoTest.php`: en todo `assertExactJson`/expectativa con `'ventana_min' => 60`, poner `30`.
   - Busca otros: `grep -rn "ventana_min' => 60\|ventana_min\": 60\|'Resuelto'" tests/Feature/Consola tests/Feature/Despacho`.
     Si un test PHP de la ficha (`FichaDeIncidente*Test.php`, `ArmadorDeFicha*Test.php`) fija la forma de
     `mismo_hecho`, ajusta solo `ventana_min` y las dos claves nuevas; no cambies nada más de ese test.

Verificación:
```
bash $S/verificar.sh avisos-repetidos 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/PosibleMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/PosibleMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/DescartarMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/FichaConMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 3 'git diff --quiet origin/develop -- app/Support/Consola/ArmadorDeFicha.php app/Services/Despacho/Despachador.php app/Services/Despacho/AgrupadorDeIncidentes.php'
```
El rojo: los tests ya modificados, con `PosibleMismoHecho` todavía sin delegar.

Commit: `git commit --only -m 'feat(consola): la ficha propone avisos repetidos abiertos, afines y dentro del alcance' -- app/Support/Consola/PosibleMismoHecho.php app/Data/Consola/Sala/CandidatoDeMismoHechoData.php app/Http/Controllers/Consola/MismoHechoController.php resources/js/consola/types/generated.d.ts tests/Feature/Consola/PosibleMismoHechoTest.php tests/Feature/Consola/DescartarMismoHechoTest.php tests/Feature/Consola/FichaConMismoHechoTest.php` (más los otros tests que hayas ajustado).

## Tarea 4: agrupar desde la ficha, con confirmación

Archivos:
- `app/Data/Consola/Sala/AgrupacionDeMismoHechoData.php` (crear)
- `app/Http/Controllers/Consola/MismoHechoController.php` (agregar `agrupar()`)
- `routes/consola/mismo-hecho.php` (agregar una ruta)
- `config/ziggy.php` (agregar un nombre junto a `consola.sala.mismo_hecho.descartar`, `:111`)
- `resources/js/consola/types/generated.d.ts` (regenerar)
- `tests/Feature/Consola/AgruparMismoHechoTest.php` (crear)

Qué cambiar:

1. `AgrupacionDeMismoHechoData extends Data` con `int $principal_id`, `string $principal_folio`, `int $agrupado_id`,
   `string $agrupado_folio`. Docblock: solo folios e ids, nada del reportante.
2. Ruta, después de la de descartar:
   `Route::post('/sala/incidentes/{incidente}/mismo-hecho/{otro}/agrupar', [MismoHechoController::class, 'agrupar'])->name('sala.mismo_hecho.agrupar');`
   y `'consola.sala.mismo_hecho.agrupar',` en `config/ziggy.php`. Actualiza el comentario del archivo de rutas (ahora
   son dos acciones).
3. `MismoHechoController::agrupar(Request $request, Incidente $incidente, Incidente $otro, DetectorDeAvisosRepetidos $detector, AgrupadorDeIncidentes $agrupador): JsonResponse`, en este orden exacto:
   1. `abort_unless(Feature::active(PosibleMismoHecho::INTERRUPTOR), 404);`
   2. `Gate::authorize(Permisos::AGRUPAR_INCIDENTE);` y `$autor instanceof User` (403 si no).
   3. `Gate::authorize('view', $incidente); Gate::authorize('view', $otro);` (IDOR: antes de validar y de escribir).
   4. `$request->validate(['confirmado' => ['required', 'accepted']], ['confirmado.required' => 'Confirma la agrupación antes de enviarla.', 'confirmado.accepted' => 'Confirma la agrupación antes de enviarla.']);`
   5. `$incidente->loadMissing('tipo'); $otro->loadMissing('tipo');`
   6. Si `! $detector->esPropuesta($incidente, $otro, $autor)`: 409 `['mensaje' => 'Esa propuesta ya no está vigente.']`.
   7. `try { $principal = $agrupador->agruparEnLote([$incidente, $otro], $autor); } catch (AgrupacionInvalida $e) { return 409 ['mensaje' => $e->getMessage()]; }`
      (el lote deja de principal al más antiguo y nunca a un pánico; la auditoría la escribe `Despachador`).
   8. `$agrupado = (int) $principal->id === (int) $incidente->id ? $otro->refresh() : $incidente->refresh();` y responde
      200 con `new AgrupacionDeMismoHechoData(...)`.
   Docblock del método: el vector (un operador con `agrupar_incidente` que manda un `{otro}` que no puede ver) y por qué
   el corte va antes de validar.
4. Crear `tests/Feature/Consola/AgruparMismoHechoTest.php`:
   ```php
   <?php

   declare(strict_types=1);

   use App\Enums\EstadoIncidente;
   use App\Models\Incidente;
   use App\Models\TipoIncidente;
   use App\Models\Turno;
   use App\Models\User;
   use App\Support\Permisos;
   use App\Support\Roles;
   use Database\Seeders\RolesSeeder;
   use Illuminate\Foundation\Testing\RefreshDatabase;
   use Laravel\Pennant\Feature;
   use Spatie\Activitylog\Models\Activity;

   uses(RefreshDatabase::class);

   /*
    * F3: agrupar un aviso repetido desde la ficha. Lo decide una persona, con
    * confirmación explícita, y queda en la bitácora de despacho.
    */
   beforeEach(function () {
       $this->seed(RolesSeeder::class);
       conSegundoFactorSuperado();
       $this->freezeTime();
       Feature::activate('sugerencia-de-mismo-hecho');

       $this->operador = usuarioConRol(Roles::OPERADOR);
       $this->tipo = TipoIncidente::factory()->create(['nombre' => 'Robo']);
       $this->base = ['tipo_incidente_id' => $this->tipo->id, 'estado' => EstadoIncidente::SinConfirmar, 'latitud' => -34.065, 'longitud' => -70.725];
       $this->primero = Incidente::factory()->create($this->base + ['created_at' => now()->subMinutes(10)]);
       $this->nuevo = Incidente::factory()->create($this->base);
   });

   function urlDeAgruparMismoHecho(Incidente $incidente, Incidente $otro): string
   {
       return "/consola/sala/incidentes/{$incidente->id}/mismo-hecho/{$otro->id}/agrupar";
   }

   function agrupacionesRegistradas(): int
   {
       return Activity::query()->where('log_name', 'despacho')->where('description', 'agrupacion')->count();
   }

   it('con el interruptor apagado la ruta no existe', function () {
       Feature::deactivate('sugerencia-de-mismo-hecho');

       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertNotFound();

       expect($this->nuevo->refresh()->agrupado_en_id)->toBeNull();
   });

   it('sin confirmación no agrupa nada', function () {
       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero))
           ->assertUnprocessable()
           ->assertJsonValidationErrors(['confirmado' => 'Confirma la agrupación antes de enviarla.']);

       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => false])
           ->assertUnprocessable();

       expect($this->nuevo->refresh()->agrupado_en_id)->toBeNull()
           ->and($this->nuevo->estado)->toBe(EstadoIncidente::SinConfirmar)
           ->and(agrupacionesRegistradas())->toBe(0);
   });

   it('con confirmación agrupa en el más antiguo y deja el registro en la bitácora', function () {
       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertOk()
           ->assertExactJson([
               'principal_id' => $this->primero->id,
               'principal_folio' => $this->primero->folio,
               'agrupado_id' => $this->nuevo->id,
               'agrupado_folio' => $this->nuevo->folio,
           ]);

       $this->nuevo->refresh();
       $registro = Activity::query()->where('log_name', 'despacho')->where('description', 'agrupacion')->sole();

       expect($this->nuevo->agrupado_en_id)->toBe($this->primero->id)
           ->and($this->nuevo->estado)->toBe(EstadoIncidente::Cancelado)
           ->and($this->primero->refresh()->estado)->toBe(EstadoIncidente::SinConfirmar)
           ->and($registro->causer_id)->toBe($this->operador->id)
           ->and($registro->subject_id)->toBe($this->primero->id)
           ->and($registro->properties->get('agrupado_id'))->toBe($this->nuevo->id);
   });

   it('pedido desde el más antiguo, el principal sigue siendo el más antiguo', function () {
       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->primero, $this->nuevo), ['confirmado' => true])
           ->assertOk()
           ->assertJsonPath('principal_id', $this->primero->id)
           ->assertJsonPath('agrupado_id', $this->nuevo->id);
   });

   it('un pánico nunca queda de principal, ni pedido desde él ni hacia él', function () {
       $turno = Turno::factory()->create();
       $panico = Incidente::factory()->create($this->base + ['turno_origen_id' => $turno->id, 'estado' => EstadoIncidente::Pendiente, 'created_at' => now()->subMinutes(20)]);

       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $panico), ['confirmado' => true])
           ->assertConflict();
       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($panico, $this->nuevo), ['confirmado' => true])
           ->assertConflict();

       expect($this->nuevo->refresh()->agrupado_en_id)->toBeNull()
           ->and($panico->refresh()->estado)->toBe(EstadoIncidente::Pendiente)
           ->and(Incidente::query()->where('agrupado_en_id', $panico->id)->count())->toBe(0)
           ->and(agrupacionesRegistradas())->toBe(0);
   });

   it('un par que no es propuesta (lejos o ya cerrado) responde que ya no está vigente', function () {
       $lejos = Incidente::factory()->create(array_merge($this->base, ['latitud' => -34.2, 'created_at' => now()->subMinutes(5)]));
       $this->primero->forceFill(['estado' => EstadoIncidente::Resuelto])->save();

       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $lejos), ['confirmado' => true])
           ->assertConflict()
           ->assertExactJson(['mensaje' => 'Esa propuesta ya no está vigente.']);
       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertConflict();

       expect(agrupacionesRegistradas())->toBe(0);
   });

   it('fuera del alcance: sin poder ver el otro caso no se agrupa ni se dice nada de él (403)', function () {
       $sinVer = User::factory()->create();
       $sinVer->givePermissionTo(['access_panel_admin', Permisos::DESPACHAR_INCIDENTE, Permisos::AGRUPAR_INCIDENTE]);

       $respuesta = $this->actingAs($sinVer)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertForbidden();

       expect($respuesta->json())->not->toHaveKey('principal_folio')
           ->and((string) $respuesta->getContent())->not->toContain((string) $this->primero->folio)
           ->and($this->nuevo->refresh()->agrupado_en_id)->toBeNull()
           ->and(agrupacionesRegistradas())->toBe(0);
   });

   it('gestión de riesgo no agrupa desde la consola (403), ni siquiera dos emergencias', function () {
       $gestor = usuarioConRol(Roles::GESTION_RIESGO);

       $this->actingAs($gestor)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertForbidden();

       expect($this->nuevo->refresh()->agrupado_en_id)->toBeNull();
   });

   it('sin el permiso de agrupar responde 403', function () {
       $soloDespacha = User::factory()->create();
       $soloDespacha->givePermissionTo(['access_panel_admin', 'view_any_incidente', 'view_incidente', Permisos::DESPACHAR_INCIDENTE]);

       $this->actingAs($soloDespacha)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertForbidden();

       expect($this->nuevo->refresh()->agrupado_en_id)->toBeNull();
   });

   it('agrupar dos veces el mismo par no da error de servidor', function () {
       $this->actingAs($this->operador)->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])->assertOk();

       $this->actingAs($this->operador)
           ->postJson(urlDeAgruparMismoHecho($this->nuevo, $this->primero), ['confirmado' => true])
           ->assertConflict();

       expect(agrupacionesRegistradas())->toBe(1);
   });

   it('la ruta está en la lista blanca de Ziggy y lleva el limitador y el segundo factor de la consola', function () {
       $ruta = app('router')->getRoutes()->getByName('consola.sala.mismo_hecho.agrupar');

       expect(config('ziggy.only'))->toContain('consola.sala.mismo_hecho.agrupar')
           ->and($ruta)->not->toBeNull()
           ->and($ruta->gatherMiddleware())->toContain('throttle:consola', 'mfa');
   });
   ```
   Si `usuarioConRol(Roles::OPERADOR)` no alcanza para pasar la consola (403 en el test de confirmación), usa el mismo
   alta que `DescartarMismoHechoTest.php:30-31` y no toques nada más.

Verificación:
```
bash $S/verificar.sh avisos-repetidos 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/AgruparMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/AgruparMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/DescartarMismoHechoTest.php'
bash $S/verificar.sh avisos-repetidos 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/ConsolaExigeAutorizacionTest.php'
```
(Si `tests/Feature/Consola/ConsolaExigeAutorizacionTest.php` no existe, busca con
`grep -rln "ConsolaExigeAutorizacion" tests` el test que vigila que toda ruta de la consola tenga autorización y corre
ese archivo en su lugar.)

Commit: `git commit --only -m 'feat(consola): agrupar un aviso repetido desde la ficha, con confirmación y auditoría' -- app/Data/Consola/Sala/AgrupacionDeMismoHechoData.php app/Http/Controllers/Consola/MismoHechoController.php routes/consola/mismo-hecho.php config/ziggy.php resources/js/consola/types/generated.d.ts tests/Feature/Consola/AgruparMismoHechoTest.php`

## Tarea 5: botón «Agrupar…» con confirmación en la ficha

Archivos:
- `resources/js/consola/sala/tipos.ts` (agregar una línea al final)
- `resources/js/consola/components/sala/FichaDeIncidente.tsx` (modificar la sección «Posible mismo hecho» y su estado)
- `resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx` (ajustar dos expectativas de texto)
- `resources/js/consola/components/sala/FichaDeIncidente.agruparMismoHecho.test.tsx` (crear)

Qué cambiar:

1. `tipos.ts`: `export type AgrupacionDeMismoHecho = App.Data.Consola.Sala.AgrupacionDeMismoHechoData;`
2. `FichaDeIncidente`:
   - `const puedeAgrupar = usePermiso('agrupar_incidente');`
   - Estado nuevo, junto al de descartar: `confirmandoAgrupacion: number | null`, `agrupandoMismoHecho: number | null`;
     los dos vuelven a `null` al cambiar `id` (mismo `useEffect` que `setAvisoDeMismoHecho(null)`).
   - `agruparMismoHecho(otro)`: marca `agrupandoMismoHecho`, limpia el aviso, y hace
     `pedir<AgrupacionDeMismoHecho>(ruta('consola.sala.mismo_hecho.agrupar', { incidente: id, otro: otro.id }), { metodo: 'POST', cuerpo: { confirmado: true } })`.
     - Éxito: `setFicha` quita la fila de `otro` de `mismo_hecho.candidatos`; si `respuesta.agrupado_id === id` (el aviso
       de la ficha fue el que se cerró), deja `candidatos: []`. Aviso: `Listo: ${respuesta.agrupado_folio} quedó agrupado en ${respuesta.principal_folio}.`
       `confirmandoAgrupacion` vuelve a `null`.
     - Error: `{ texto: e instanceof ErrorDeSala ? e.message : 'No se pudo agrupar el aviso.', error: true }`; la fila
       se queda y `confirmandoAgrupacion` vuelve a `null`.
     - `finally`: `agrupandoMismoHecho` a `null`.
   - La condición que muestra la sección (`:168`) no cambia.
3. Componente `PosibleMismoHecho` (mismo archivo): props nuevas `puedeAgrupar: boolean`, `confirmando: number | null`,
   `agrupando: number | null`, `alPedirAgrupar(otro)`, `alConfirmarAgrupar(otro)`, `alCancelarAgrupar(otro)`.
   - Texto del párrafo: `{cuantos === 1 ? 'Hay otro aviso abierto' : `Hay ${cuantos} avisos abiertos`} del mismo tipo o de uno afín a menos de {radio_m} m y con menos de {ventana_min} min de diferencia. Es una propuesta: nada se agrupa sin que lo confirmes.`
   - En la fila, después de la distancia, si `otro.afin`: ` · tipo afín: ${otro.tipo ?? 'Sin tipo'}`. Si no es afín, el
     texto de la fila queda EXACTAMENTE como hoy (lo fija un test existente).
   - Botones de la fila cuando `confirmando !== otro.id`: «Ver ficha» (igual), y si `puedeAgrupar`, `Agrupar…` con
     `aria-label={`Agrupar con ${otro.folio}`}` y `data-agrupar={otro.id}`, que llama `alPedirAgrupar(otro)`; después
     «No es el mismo hecho» (igual).
   - Cuando `confirmando === otro.id`, en lugar de esos botones:
     `<p id={`confirmar-agrupar-${otro.id}`}>¿Agrupar con {otro.folio}? El aviso más antiguo queda de principal y el otro se cierra dentro de él.</p>`,
     `<Boton ref?>` «Sí, agrupar» con `aria-label={`Confirmar: agrupar con ${otro.folio}`}`,
     `aria-describedby={`confirmar-agrupar-${otro.id}`}`, `ocupado={agrupando === otro.id}`, que llama
     `alConfirmarAgrupar(otro)`; y «Cancelar» con `aria-label={`Cancelar la agrupación con ${otro.folio}`}`, que llama
     `alCancelarAgrupar(otro)`.
   - Foco (con `useLayoutEffect`, como el de descartar): al entrar en confirmación, el foco va a «Sí, agrupar»; al
     cancelar, vuelve al botón `[data-agrupar="<id>"]` de esa fila. Si `Boton` no reenvía `ref`, ubica el botón con
     `querySelector` dentro de la sección; no modifiques `Boton.tsx`.
   - Docblock del componente: reemplazar «acá no se une ni se cierra nada» por «acá no se agrupa nada sin la
     confirmación de una persona», y explicar por qué la confirmación es en la fila y no en otro `<dialog>` (la ficha ya
     es uno; un modal encima rompe la trampa de foco).
4. `FichaDeIncidente.mismoHecho.test.tsx`, test «muestra cada candidato…» (`:95-108`): la expectativa de párrafo pasa a
   `'Hay 2 avisos abiertos del mismo tipo o de uno afín a menos de 200 m y con menos de 60 min de diferencia'` y
   `'el sistema no une ni cierra nada'` pasa a `'nada se agrupa sin que lo confirmes'`. Nada más en ese archivo.
5. Crear `FichaDeIncidente.agruparMismoHecho.test.tsx`, copiando del archivo existente la cabecera de mocks
   (`:1-80`: `pedirMock`, `rutaFalsa`, `vi.mock` de ruta y api, `fichaCon`, `abrirFicha`, `seccion`, `beforeEach`) con
   UN cambio: el mock de permisos es
   `let permisos = new Set(['despachar_incidente', 'agrupar_incidente']); vi.mock('@/consola/lib/permisos', () => ({ usePermiso: (p: string) => permisos.has(p) }));`
   y el `beforeEach` restablece ese `Set`. Fixtures:
   ```ts
   const candidato = { id: 7, folio: '2026-000007', tipo: 'Robo', estado: 'asignado', estado_label: 'Asignado', direccion: 'Los Carrera 450', creado_en: '2026-11-18T14:05:00-03:00', distancia_m: 80, afin: false };
   const afin = { id: 9, folio: '2026-000009', tipo: 'Hurto', estado: 'sin_confirmar', estado_label: 'Por confirmar', direccion: 'Los Carrera 470', creado_en: '2026-11-18T14:10:00-03:00', distancia_m: 120, afin: true };
   const propuesta = { radio_m: 200, ventana_min: 30, candidatos: [candidato, afin] };
   ```
   Tests (dentro de `describe('FichaDeIncidente — agrupar un aviso repetido', …)`):
   ```ts
   it('marca el candidato afín con su tipo', async () => {
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();
       const filas = Array.from((seccion() as HTMLElement).querySelectorAll('li'));
       expect(filas[1]?.textContent).toContain('a 120 m · entró 18-11-2026 14:10 · tipo afín: Hurto');
       expect(filas[0]?.textContent).not.toContain('tipo afín');
   });

   it('«Agrupar…» pide confirmación en la fila y no envía nada todavía', async () => {
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();
       const llamadasAntes = pedirMock.mock.calls.length;

       fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'Agrupar con 2026-000007' }));

       const confirmar = await within(seccion() as HTMLElement).findByRole('button', { name: 'Confirmar: agrupar con 2026-000007' });
       expect(pedirMock.mock.calls.length).toBe(llamadasAntes);
       expect(confirmar.getAttribute('aria-describedby')).toBe('confirmar-agrupar-7');
       expect(document.getElementById('confirmar-agrupar-7')?.textContent).toContain('El aviso más antiguo queda de principal');
       await waitFor(() => expect(document.activeElement).toBe(confirmar));
   });

   it('confirmar envía la agrupación con confirmado, quita la fila, lo anuncia y deja el foco en el título', async () => {
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();
       pedirMock.mockResolvedValueOnce({ principal_id: 7, principal_folio: '2026-000007', agrupado_id: 9, agrupado_folio: '2026-000009' });

       fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'Agrupar con 2026-000007' }));
       fireEvent.click(await within(seccion() as HTMLElement).findByRole('button', { name: 'Confirmar: agrupar con 2026-000007' }));

       await waitFor(() => expect((seccion() as HTMLElement).querySelectorAll('li')).toHaveLength(1));
       expect(pedirMock).toHaveBeenLastCalledWith('/consola.sala.mismo_hecho.agrupar/1/7', { metodo: 'POST', cuerpo: { confirmado: true } });
       expect(within(seccion() as HTMLElement).getByRole('status').textContent).toBe('Listo: 2026-000009 quedó agrupado en 2026-000007.');
       await waitFor(() => expect(document.activeElement).toBe(document.getElementById('ficha-mismo-hecho')));
   });

   it('si el aviso de la ficha es el que se cerró, no quedan más propuestas', async () => {
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();
       pedirMock.mockResolvedValueOnce({ principal_id: 7, principal_folio: '2026-000007', agrupado_id: 1, agrupado_folio: '2026-000001' });

       fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'Agrupar con 2026-000007' }));
       fireEvent.click(await within(seccion() as HTMLElement).findByRole('button', { name: 'Confirmar: agrupar con 2026-000007' }));

       await waitFor(() => expect((seccion() as HTMLElement).querySelectorAll('li')).toHaveLength(0));
       expect(within(seccion() as HTMLElement).getByRole('status').textContent).toBe('Listo: 2026-000001 quedó agrupado en 2026-000007.');
   });

   it('cancelar vuelve atrás sin enviar y devuelve el foco a «Agrupar…»', async () => {
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();
       const llamadasAntes = pedirMock.mock.calls.length;

       fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'Agrupar con 2026-000007' }));
       fireEvent.click(await within(seccion() as HTMLElement).findByRole('button', { name: 'Cancelar la agrupación con 2026-000007' }));

       const agrupar = await within(seccion() as HTMLElement).findByRole('button', { name: 'Agrupar con 2026-000007' });
       expect(pedirMock.mock.calls.length).toBe(llamadasAntes);
       await waitFor(() => expect(document.activeElement).toBe(agrupar));
   });

   it('si el servidor lo rechaza, lo dice en texto como error y conserva la fila', async () => {
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();
       pedirMock.mockRejectedValueOnce(new ErrorDeSala(409, 'Esa propuesta ya no está vigente.', {}, null));

       fireEvent.click(within(seccion() as HTMLElement).getByRole('button', { name: 'Agrupar con 2026-000007' }));
       fireEvent.click(await within(seccion() as HTMLElement).findByRole('button', { name: 'Confirmar: agrupar con 2026-000007' }));

       const alerta = await within(seccion() as HTMLElement).findByRole('alert');
       expect(alerta.textContent).toBe('Error: Esa propuesta ya no está vigente.');
       expect((seccion() as HTMLElement).querySelectorAll('li')).toHaveLength(2);
   });

   it('sin el permiso de agrupar no hay botón «Agrupar…», pero sí la propuesta', async () => {
       permisos = new Set(['despachar_incidente']);
       pedirMock.mockResolvedValueOnce(fichaCon(propuesta));
       await abrirFicha();

       const bloque = seccion() as HTMLElement;
       expect(within(bloque).queryByRole('button', { name: /Agrupar con/ })).toBeNull();
       expect(within(bloque).getByRole('button', { name: 'No es el mismo hecho que 2026-000007' })).not.toBeNull();
   });
   ```
   (`vi.mock` se eleva: si `permisos` no es accesible dentro de la fábrica, decláralo con `vi.hoisted`, igual que
   `rutaFalsa` en el archivo existente.)

Verificación:
```
bash $S/verificar.sh avisos-repetidos 5 --rojo 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.agruparMismoHecho.test.tsx'
bash $S/verificar.sh avisos-repetidos 5 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.agruparMismoHecho.test.tsx'
bash $S/verificar.sh avisos-repetidos 5 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx'
bash $S/verificar.sh avisos-repetidos 5 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.test.tsx'
bash $S/verificar.sh avisos-repetidos 5 'npx tsc --noEmit'
```

Commit: `git commit --only -m 'feat(consola): botón Agrupar con confirmación en la propuesta de aviso repetido' -- resources/js/consola/sala/tipos.ts resources/js/consola/components/sala/FichaDeIncidente.tsx resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx resources/js/consola/components/sala/FichaDeIncidente.agruparMismoHecho.test.tsx`

## Tarea 6: el panel marca y preselecciona la propuesta

Archivos:
- `app/Filament/Resources/Incidentes/Tables/OpcionesDePrincipal.php` (crear)
- `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php` (modificar solo la acción `agrupar()` `:836-888`,
  y quitar `principalesSugeridos()`, `tiposDe()` y `etiquetaDePrincipal()` `:896-952`, que pasan a la clase nueva)
- `tests/Feature/Panel/OpcionesDePrincipalTest.php` (crear)

Qué cambiar:

1. `OpcionesDePrincipal` (final, sin estado):
   ```php
   /**
    * Las opciones del selector «Incidente principal» del panel (spec 2026-11-21 y F3 2026-11-24).
    *
    * Siguen siendo los candidatos de `AgrupadorDeIncidentes` (lo que SE PUEDE agrupar). Con el interruptor
    * `sugerencia-de-mismo-hecho` encendido, las propuestas de `DetectorDeAvisosRepetidos` van primero, con
    * «Posible aviso repetido» en la etiqueta, y la primera queda preseleccionada. Nunca se agrupa solo: el
    * operador igual tiene que apretar «Agrupar».
    *
    * @return array{opciones: array<int, string>, sugerido: int|null}
    */
   public static function para(Incidente $aviso, ?User $autor): array
   ```
   - `$candidatos = app(AgrupadorDeIncidentes::class)->candidatos($aviso);` (vacío → `['opciones' => [], 'sugerido' => null]`).
   - `$propuestas`: si `Feature::active(PosibleMismoHecho::INTERRUPTOR)`, `app(DetectorDeAvisosRepetidos::class)->proponer($aviso, $autor)`,
     y se queda solo con las que estén entre los candidatos (`$candidatos->contains('id', …)`); si no, `[]`.
   - Tipos con UNA consulta (lo que hoy hace `tiposDe()`), para candidatos y propuestas juntos.
   - Etiqueta base (la de hoy, `etiquetaDePrincipal()`): `"{$folio} · {$nombreDelTipo} · hace {$minutos} min"`.
   - Etiqueta de una propuesta: `"Posible aviso repetido: {base} · a {$distancia} m"`, o `"· misma dirección"` si la
     distancia es null.
   - Orden: primero las propuestas (en el orden del detector), después el resto de candidatos en su orden.
   - `sugerido`: el id de la primera propuesta, o null.
2. `IncidentesTable::agrupar()`: el `->schema(...)` pasa a calcular `OpcionesDePrincipal::para($record, self::autor())`
   UNA vez y usa `->options($opciones['opciones'])->default($opciones['sugerido'])`. El `helperText` agrega al final:
   «Las marcadas como "Posible aviso repetido" son del mismo tipo o de uno afín, cerca y recientes.». La validación de
   `->action()` (`$candidatos->contains('id', $principalId)`) **no cambia**. Actualiza el docblock de la acción.
3. Crear `tests/Feature/Panel/OpcionesDePrincipalTest.php`:
   ```php
   <?php

   declare(strict_types=1);

   use App\Enums\EstadoIncidente;
   use App\Enums\OrigenIncidente;
   use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
   use App\Filament\Resources\Incidentes\Tables\OpcionesDePrincipal;
   use App\Models\Incidente;
   use App\Models\TipoIncidente;
   use App\Support\Roles;
   use Database\Seeders\RolesSeeder;
   use Database\Seeders\TiposIncidenteSeeder;
   use Illuminate\Foundation\Testing\RefreshDatabase;
   use Laravel\Pennant\Feature;
   use Livewire\Livewire;

   uses(RefreshDatabase::class);

   beforeEach(function () {
       $this->seed(RolesSeeder::class);
       $this->seed(TiposIncidenteSeeder::class);
       conSegundoFactorSuperado();
       $this->freezeTime();
       $this->operador = usuarioConRol(Roles::OPERADOR);
   });

   function panelAviso(string $codigo, float $metrosAlNorte, int $minutos, array $extra = []): Incidente
   {
       return Incidente::factory()->create(array_merge([
           'tipo_incidente_id' => TipoIncidente::query()->where('codigo', $codigo)->sole()->id,
           'origen' => OrigenIncidente::Ciudadano,
           'estado' => EstadoIncidente::SinConfirmar,
           'latitud' => -34.0650000 + $metrosAlNorte / 111_320,
           'longitud' => -70.7270000,
           'created_at' => now()->subMinutes($minutos),
       ], $extra));
   }

   it('con el interruptor apagado las opciones son las de siempre y no hay preselección', function () {
       $lejano = panelAviso('robo', 2_000, 90);
       $nuevo = panelAviso('robo', 0, 0);
       $this->actingAs($this->operador);

       $opciones = OpcionesDePrincipal::para($nuevo, $this->operador);

       expect($opciones['sugerido'])->toBeNull()
           ->and($opciones['opciones'])->toBe([$lejano->id => "{$lejano->folio} · Robo · hace 90 min"]);
   });

   it('con el interruptor encendido la propuesta va primero, marcada y preseleccionada', function () {
       Feature::activate('sugerencia-de-mismo-hecho');
       $lejano = panelAviso('robo', 2_000, 3);   // candidato de la agrupación, no propuesta
       $cerca = panelAviso('hurto', 80, 10);     // afín, cerca y reciente: propuesta
       $nuevo = panelAviso('robo', 0, 0);
       $this->actingAs($this->operador);

       $opciones = OpcionesDePrincipal::para($nuevo, $this->operador);

       expect($opciones['sugerido'])->toBe($cerca->id)
           ->and(array_keys($opciones['opciones']))->toBe([$cerca->id, $lejano->id])
           ->and($opciones['opciones'][$cerca->id])->toBe("Posible aviso repetido: {$cerca->folio} · Hurto · hace 10 min · a 80 m")
           ->and($opciones['opciones'][$lejano->id])->toBe("{$lejano->folio} · Robo · hace 3 min");
   });

   it('gestión de riesgo no ve en el selector casos fuera de su alcance, aunque sean afines', function () {
       Feature::activate('sugerencia-de-mismo-hecho');
       config()->set('despacho.mismo_hecho.afines', [['incendio_estructural', 'robo']]);
       $gestor = usuarioConRol(Roles::GESTION_RIESGO);
       $robo = panelAviso('robo', 20, 5);
       $otroIncendio = panelAviso('incendio_estructural', 30, 6);
       $incendio = panelAviso('incendio_estructural', 0, 0);
       $this->actingAs($gestor);

       $opciones = OpcionesDePrincipal::para($incendio, $gestor);

       expect(array_keys($opciones['opciones']))->toBe([$otroIncendio->id])
           ->and($opciones['sugerido'])->toBe($otroIncendio->id)
           ->and(implode(' ', $opciones['opciones']))->not->toContain((string) $robo->folio);
   });

   it('gestión de riesgo no puede agrupar en un afín fuera de su alcance aunque mande el id a mano', function () {
       Feature::activate('sugerencia-de-mismo-hecho');
       config()->set('despacho.mismo_hecho.afines', [['incendio_estructural', 'robo']]);
       $gestor = usuarioConRol(Roles::GESTION_RIESGO);
       $robo = panelAviso('robo', 20, 5);
       $incendio = panelAviso('incendio_estructural', 0, 0);

       Livewire::actingAs($gestor)->test(ListIncidentes::class)
           ->callTableAction('agrupar', $incendio, data: ['principal_id' => $robo->id]);

       expect($incendio->refresh()->agrupado_en_id)->toBeNull()
           ->and($robo->refresh()->agrupados()->count())->toBe(0);
   });

   it('un pánico nunca aparece como principal en el selector', function () {
       Feature::activate('sugerencia-de-mismo-hecho');
       $panicoTipo = TipoIncidente::factory()->create(['codigo' => TipoIncidente::CODIGO_PANICO_PATRULLA, 'nombre' => 'Pánico']);
       $panico = Incidente::factory()->create([
           'tipo_incidente_id' => $panicoTipo->id, 'estado' => EstadoIncidente::Pendiente,
           'latitud' => -34.0650, 'longitud' => -70.7270, 'created_at' => now()->subMinutes(2),
       ]);
       $nuevo = panelAviso('robo', 0, 0);
       $this->actingAs($this->operador);

       expect(OpcionesDePrincipal::para($nuevo, $this->operador)['opciones'])->not->toHaveKey($panico->id);
   });

   it('el operador agrupa la propuesta desde el panel y queda auditado', function () {
       Feature::activate('sugerencia-de-mismo-hecho');
       $previo = panelAviso('robo', 50, 5);
       $nuevo = panelAviso('robo', 0, 0);

       Livewire::actingAs($this->operador)->test(ListIncidentes::class)
           ->callTableAction('agrupar', $nuevo, data: ['principal_id' => $previo->id]);

       expect($nuevo->refresh()->agrupado_en_id)->toBe($previo->id)
           ->and(\Spatie\Activitylog\Models\Activity::query()->where('description', 'agrupacion')->where('causer_id', $this->operador->id)->count())->toBe(1);
   });
   ```

Verificación:
```
bash $S/verificar.sh avisos-repetidos 6 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/OpcionesDePrincipalTest.php'
bash $S/verificar.sh avisos-repetidos 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/OpcionesDePrincipalTest.php'
bash $S/verificar.sh avisos-repetidos 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/AgruparIncidentesEnElPanelTest.php'
bash $S/verificar.sh avisos-repetidos 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/GestionDeRiesgoTest.php'
```

Commit: `git commit --only -m 'feat(panel): el selector de agrupar marca y preselecciona el aviso repetido propuesto' -- app/Filament/Resources/Incidentes/Tables/OpcionesDePrincipal.php app/Filament/Resources/Incidentes/Tables/IncidentesTable.php tests/Feature/Panel/OpcionesDePrincipalTest.php`

## Tarea final

1. Documentación, sin tocar `CHANGELOG.md`:
   - `docs/DESPLIEGUE.md`, sección «Sugerencia de "posible mismo hecho"» (`:1929`): agregar las tres variables
     opcionales (`DESPACHO_AVISOS_REPETIDOS_RADIO_M`, `..._VENTANA_MIN`, `..._MAXIMO`, con sus valores por omisión), que
     los afines salen de `config/despacho.php` y que con el interruptor encendido la ficha ofrece «Agrupar…».
2. Pint sobre los PHP tocados (lista exacta en el comando de abajo; si tocaste otro test PHP en la Tarea 3, agrégalo).

Verificación, cada comando por separado y uno a la vez:
```
bash $S/verificar.sh avisos-repetidos final 'bash .superpowers/minimax/avisos-repetidos/ci-verde.sh'
bash $S/verificar.sh avisos-repetidos final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh avisos-repetidos final 'docker run --rm -u 1000:1000 -v "$PWD":/app -w /app --entrypoint ./vendor/bin/pint seguridad-graneros-app:latest --test config/despacho.php config/ziggy.php routes/consola/mismo-hecho.php app/Support/Despacho/AfinidadDeTipos.php app/Services/Despacho/AvisoRepetidoPropuesto.php app/Services/Despacho/DetectorDeAvisosRepetidos.php app/Support/Consola/PosibleMismoHecho.php app/Data/Consola/Sala/CandidatoDeMismoHechoData.php app/Data/Consola/Sala/AgrupacionDeMismoHechoData.php app/Http/Controllers/Consola/MismoHechoController.php app/Filament/Resources/Incidentes/Tables/OpcionesDePrincipal.php app/Filament/Resources/Incidentes/Tables/IncidentesTable.php tests/Feature/Despacho/AfinidadDeTiposTest.php tests/Feature/Despacho/DetectorDeAvisosRepetidosTest.php tests/Feature/Consola/PosibleMismoHechoTest.php tests/Feature/Consola/DescartarMismoHechoTest.php tests/Feature/Consola/FichaConMismoHechoTest.php tests/Feature/Consola/AgruparMismoHechoTest.php tests/Feature/Panel/OpcionesDePrincipalTest.php'
bash $S/verificar.sh avisos-repetidos final 'npx tsc --noEmit'
bash $S/verificar.sh avisos-repetidos final 'npx vitest run resources/js/consola/components/sala/FichaDeIncidente.agruparMismoHecho.test.tsx resources/js/consola/components/sala/FichaDeIncidente.mismoHecho.test.tsx resources/js/consola/components/sala/FichaDeIncidente.test.tsx'
bash $S/verificar.sh avisos-repetidos final 'red-team-fuzzer .'
bash $S/verificar.sh avisos-repetidos final 'universal-pattern-detector --with-semgrep .'
```
Salida esperada: todos con código 0. PHPStan nivel 8 sin errores nuevos. Una salida 1 de los escáneres es un hallazgo
alto y se corrige. `ci-verde.sh` espera el CI del Xeon sobre el PR de esta rama (la suite completa corre ahí, no en
local); si sale 1 porque todavía no hay PR, deja ese resultado registrado y avisa: el push y el PR los hace el
arquitecto.

Commit: `git commit --only -m 'docs(despliegue): variables opcionales y afines de los avisos repetidos' -- docs/DESPLIEGUE.md`

## Notas de despliegue

- **Sin migraciones.** Los índices que usa la consulta ya existen (`[tipo_incidente_id, created_at]`,
  `[latitud, longitud]`).
- **Interruptor:** todo F3 sigue detrás de `sugerencia-de-mismo-hecho` (apagado por omisión, `config/features.php:182`).
  Con él apagado, el panel se comporta igual que hoy y la ficha no muestra la sección. Encender con
  `php artisan feature sugerencia-de-mismo-hecho encendida` (ver `docs/DESPLIEGUE.md:1942`).
- **Variables opcionales** (no hace falta declararlas): `DESPACHO_AVISOS_REPETIDOS_RADIO_M=200`,
  `DESPACHO_AVISOS_REPETIDOS_VENTANA_MIN=30`, `DESPACHO_AVISOS_REPETIDOS_MAXIMO=5`. Tras cambiarlas: `config:cache` y
  reiniciar app y worker (en este sistema un cambio solo de `.env` no recrea los contenedores).
- **Cambio visible para la central:** la ficha ya no ofrece avisos Resueltos ni ya agrupados, la ventana por omisión
  baja de 60 a 30 min, aparecen los tipos afines y el botón «Agrupar…» (solo con `agrupar_incidente`).
- **Ziggy:** se agrega `consola.sala.mismo_hecho.agrupar` a la lista blanca; hace falta el build de assets de la imagen
  (el CI lo hace).
- Gitflow: rama → PR a `develop` (en borrador hasta que la revisión apruebe) → release → `main`.

## Fuera de alcance

- Agrupar automáticamente, aunque la propuesta sea única y a 0 m.
- Persistir propuestas o calcularlas en un listener al crear el aviso; notificar por Reverb, Telegram o correo.
- Cambiar `AgrupadorDeIncidentes::candidatos()`/`esCandidato()`, `Despachador` (lo toca
  `feature/claude-aviso-proximidad-20261124`), `ArmadorDeFicha`, `SalaController` o `Geo` (ETA:
  `feature/claude-eta-patrulla-20261124`).
- Pantalla o tabla para administrar afinidades.
- Un indicador «posible repetido» por fila en la tabla del panel o en la cola de la sala (obligaría a una consulta por
  fila o a un precálculo).
- Deshacer una agrupación.
- `CHANGELOG.md` (lo consolida el coordinador).

PLAN_LISTO
