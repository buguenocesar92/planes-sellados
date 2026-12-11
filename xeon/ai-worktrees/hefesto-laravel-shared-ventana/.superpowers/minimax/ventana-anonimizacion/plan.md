# ventana-anonimizacion — la anonimización no deja una marca más fina que el día junto al ref de grupo

Repo `hefesto-laravel-shared`, rama `bugfix/claude-ventana-anonimizacion` desde `origin/develop`. **Base: `6026f8f`.**
**Zona sensible:** privacidad, Ley 21.719.

Decisiones de dev-8e del 4-dic:
- Construye **sonnet**, como fallback declarado: Codex está sin cuota hasta las 10:48.
- Opus puede revisar antes para adelantar cambios.
- La aprobación que cuenta es la de **Codex**, después de las 10:48, sobre el diff completo `6026f8f..PR`. Es final por
  la excepción de César del 4-dic. Sin Codex no se fusiona.
- El arreglo entra a develop y sale como la **0.3.0**, en un release nuevo. El tag sobre `9ae2369` no se crea.

**Decisión de César (vía Brain):** truncar a **día** `resuelta_en` de las solicitudes de supresión y
`personas.updated_at` de la persona anonimizada, en este mismo carril y con test.

**Diseño de dev-9e, adoptado:** la truncación vive dentro de `desvincular()`, no en cada llamador.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

Los fixtures son sintéticos: `PersonaDePrueba`, con RUT y nombres inventados.

## Crítica del plan

DeepSeek respondió HTTP 402 (sin saldo), así que la crítica la hizo **Opus**, por `claude-arquitecto.sh criticar`
(log en `~/ai-worktrees/_logs/critica-ventana-deepseek.log`). Tuvo 5 objeciones y las 5 están incorporadas:

1. Un test exige que el instante se fije **antes de `acoger()`**: es el test 1b2.
2. `desde` se normaliza a la zona de la app (Tarea 2.1) y tiene su test, el 1c3.
3. Todo comando con `--filter` exige el número exacto de tests aprobados (`grep "Tests: +N passed"`).
4. Los conteos del rojo son exactos.
5. `updated_at` de la propia solicitud entra en el alcance, junto con `resuelta_en`, por la decisión de César.

Hubo una **segunda crítica (Opus)** sobre la versión con truncado (log en
`~/ai-worktrees/_logs/critica-ventana-2.log`). Tuvo 9 objeciones y las 9 están incorporadas:

1. **Grave.** Se trunca **solo en las filas que reciben el ref** (`created_at < $ventana`) y nunca `created_at`. Si
   no, una fila nacida dentro de la anonimización caería con `created_at` a las 00:00, por debajo de la ventana, y
   recibiría el ref. Lo cubre el test de guarda 3c.
2. 1c2 empieza con `$this->freezeSecond();`.
3. 3a y 3b fijan la hora en 13:37:21 para no depender de la medianoche.
4. `$historia` de 1a se filtra por `titular_type`.
5. Hay un piso: el valor truncado nunca queda antes del `created_at` de su fila. Evita «resuelta antes de recibida»
   cuando la solicitud o la persona nacieron el mismo día. Lo cubre el test 3d.
6. El plan ya no afirma `use` que no existen. Cada `use` nuevo se nombra explícitamente.
7. El comentario de 3b dice qué cubre hoy en la retención.
8. El docblock del contrato avisa del orden y de `touch()` después del commit.
9. El truncado interpreta el valor crudo en la zona de la app.

Hubo una **tercera crítica (Opus)** (log en `~/ai-worktrees/_logs/critica-ventana-3.log`). Tuvo 6 objeciones y las 6
están incorporadas:

1. `truncarAlDia()` recibe la `Connection` concreta, porque `Query\Builder::getConnection()` es una interfaz sin
   `getSchemaBuilder()`. PHPStan corre en los verdes de las Tareas 2 y 3.
2. El docblock, el CHANGELOG y `modulo.md` dicen que quien llame `desvincular()` directo tiene que pasar `desde`.
3. Se corrige qué cubre 3c: no puede detectar un orden equivocado, porque el piso lo enmascara.
4. Los commits los hace el constructor.
5. 3a y 3d usan una fecha fija, para no caer en el cambio de horario de Chile.
6. Los `use` se dicen en forma afirmativa.

## Diagnóstico

1. **El síntoma.** CI de main sobre `9ae2369`, run 47328083472, job «Pest sobre MariaDB»: falla
   `tests/Privacidad/AnonimizacionDelGrafoTest.php:523`, con `privacidad_bitacora.created_at`, `ocurrido_en` y
   `updated_at` en el instante de la anonimización. El mismo árbol pasó en el PR #19, run 47327286794.
2. **La ventana está mal ubicada.** `Bitacora.php:288` la calcula dentro de `desvincular()`:
   `$ventana = now()->startOfSecond();`. Las líneas `:338-340` dan el ref a toda fila con `created_at < $ventana`.
   - `AplicarRetencion.php:315-373` escribe antes, en la misma transacción, `anonimizar()` (`personas.updated_at` = S)
     y la evidencia `retencion.aplicada` con titular, con `created_at` = S.
   - `Supresiones.php:294-329` escribe `acoger()`, que pone `solicitud.acogida` en bitácora, `resuelta_en` y
     `updated_at` de la solicitud (`Solicitudes.php:194-205`), y además `anonimizar()` y `supresion.aplicada`.
   - Si la transacción cruza de segundo antes de `desvincular()`, lo escrito en S recibe el ref. Con eso, «persona
     ANONIMIZADO → `updated_at` → fila del mismo segundo → ref → todas las filas huérfanas» queda abierta.
3. **Aun con la ventana bien puesta queda una segunda llave.** Las filas creadas **antes** de la anonimización
   reciben el ref, y es correcto que lo reciban. Pero la anonimización les **actualiza** columnas de instante:
   - `resuelta_en` y `updated_at` de la solicitud de supresión;
   - `revocado_en` de un consentimiento, si se revoca en el flujo;
   - en la persona, `updated_at` y cualquier `*_en` o `deleted_at` que escriba `anonimizar()`.

   Ref + instante preciso compartido con la persona es la misma llave. César decidió truncar esos instantes a día.
4. **Viene de antes.** `v0.2.0` ya tiene la misma ventana interna (`git show v0.2.0:src/Privacidad/Bitacora.php`,
   línea 271) y el mismo orden en los dos llamadores (`AplicarRetencion.php:298, 346, 354` y
   `Supresiones.php:283, 295, 301`). **La 0.2.0 publicada ya tenía la fuga.**
5. **Tipos y claves.** Todas las tablas de `Bitacora::TABLAS` tienen `id` como clave primaria (`$table->id()` en
   sus migraciones). Las columnas congeladas por trigger están en `InmutabilidadEnBaseDeDatos::COLUMNAS`; para
   `privacidad_bitacora` son `ocurrido_en` y `created_at`, y no se tocan. Las tablas de `TABLAS` usan la conexión
   por omisión; la persona, la suya propia (`$titular->getConnection()`).

## Patrones de diseño (Refactoring Guru)

No aplica. Son dos cambios dentro de `desvincular()`, que ya es el único punto de barrido:
- el instante de corte lo da quien llama;
- un paso privado más del mismo barrido.

Un patrón documentado no agrega nada a eso.

## Tarea 1 — Rojos de la ventana (solo tests)

**Archivos:** `tests/Privacidad/AnonimizacionDelGrafoTest.php`, `tests/Privacidad/SupresionArcopTest.php` y
`tests/Privacidad/BitacoraDesvincularTest.php`.
- Solo se agregan tests al final de cada archivo; no se modifica ningún test existente.
- **No se agrega ningún `use` en la Tarea 1.** Los tests nuevos solo usan clases que ya importa su archivo:
  - `AnonimizacionDelGrafoTest`: `EntradaBitacora`, `DB` y `AplicarRetencion`;
  - `SupresionArcopTest`: `EntradaBitacora`, `DB`, `RegistroDeEvidencia` y `Supresiones`;
  - `BitacoraDesvincularTest`: `EntradaBitacora`, `DB`, `RegistroDeEvidencia` y `Bitacora`.

**1a. Al final de `tests/Privacidad/AnonimizacionDelGrafoTest.php`**, tal cual:

```php
it('la evidencia de la retención queda sin ref aunque desvincular() empiece en el segundo siguiente', function () {
    // Rojo determinista de la fuga que CI vio de forma intermitente en MariaDB
    // (run 47328083472): en cuanto se escribe la evidencia de la anonimización,
    // el reloj avanza un segundo, como cuando la transacción cruza de segundo.
    EntradaBitacora::created(function (EntradaBitacora $entrada): void {
        if ($entrada->evento === 'retencion.aplicada') {
            $this->travel(1)->seconds();
        }
    });

    app(AplicarRetencion::class)->ejecutar(simulacion: false);

    $evidencia = DB::table('privacidad_bitacora')->where('evento', 'retencion.aplicada')->sole();
    // La historia sembrada dos meses antes, ya desvinculada: sigue agrupada bajo un único ref.
    $historia = DB::table('privacidad_bitacora')
        ->where('titular_type', $this->titular->getMorphClass())
        ->whereNull('titular_id')
        ->where('created_at', '<', now()->subMonth())
        ->pluck('titular_ref');

    expect($evidencia->titular_id)->toBeNull()
        ->and($evidencia->titular_ref)->toBeNull()
        ->and($historia)->not->toBeEmpty()
        ->and($historia->contains(null))->toBeFalse()
        ->and($historia->unique()->count())->toBe(1);
});
```

**1b y 1b2. Al final de `tests/Privacidad/SupresionArcopTest.php`**, tal cual:

```php
it('la evidencia de la supresión queda sin ref aunque desvincular() empiece en el segundo siguiente', function () {
    $this->travelTo(now()->subDays(3));
    app(RegistroDeEvidencia::class)->registrar('ficha.consultada', ['pantalla' => 'detalle'], $this->titular);
    $this->travelBack();

    EntradaBitacora::created(function (EntradaBitacora $entrada): void {
        if ($entrada->evento === 'supresion.aplicada') {
            $this->travel(1)->seconds();
        }
    });

    app(Supresiones::class)->aplicar($this->solicitud, 'Se acoge: ninguna finalidad vigente exige conservar estos datos.');

    $evidencia = DB::table('privacidad_bitacora')->where('evento', 'supresion.aplicada')->sole();
    $historia = DB::table('privacidad_bitacora')->where('evento', 'ficha.consultada')->sole();

    expect($evidencia->titular_id)->toBeNull()
        ->and($evidencia->titular_ref)->toBeNull()
        // Lo anterior al instante sí se agrupa: la desvinculación normal no se rompe.
        ->and($historia->titular_id)->toBeNull()
        ->and($historia->titular_ref)->not->toBeNull();
});

it('lo que escribe acoger() dentro de la supresión queda sin ref aunque el reloj cruce de segundo después', function () {
    // El instante se fija al entrar a la transacción, ANTES de acoger(): si se
    // fijara después, la fila solicitud.acogida —escrita con titular— recibiría
    // el ref cuando la transacción cruza de segundo entre acoger() y registrar().
    $this->travelTo(now()->subDays(3));
    app(RegistroDeEvidencia::class)->registrar('ficha.consultada', ['pantalla' => 'detalle'], $this->titular);
    $this->travelBack();

    EntradaBitacora::created(function (EntradaBitacora $entrada): void {
        if ($entrada->evento === 'solicitud.acogida') {
            $this->travel(1)->seconds();
        }
    });

    app(Supresiones::class)->aplicar($this->solicitud, 'Se acoge: ninguna finalidad vigente exige conservar estos datos.');

    expect(DB::table('privacidad_bitacora')->where('evento', 'solicitud.acogida')->sole()->titular_ref)->toBeNull()
        ->and(DB::table('privacidad_bitacora')->where('evento', 'supresion.aplicada')->sole()->titular_ref)->toBeNull()
        ->and(DB::table('privacidad_bitacora')->where('evento', 'ficha.consultada')->sole()->titular_ref)->not->toBeNull();
});
```

**1c, 1c2 y 1c3. Al final de `tests/Privacidad/BitacoraDesvincularTest.php`** (su `beforeEach` siembra historia 3
días antes), tal cual:

```php
it('con un instante explícito, lo escrito desde ese instante queda sin ref aunque la llamada llegue segundos después', function () {
    $instante = now()->startOfSecond();
    app(RegistroDeEvidencia::class)->registrar('ficha.consultada', ['pantalla' => 'detalle'], $this->titular);
    $this->travel(5)->seconds();

    app(Bitacora::class)->desvincular($this->titular, desde: $instante);

    $nueva = DB::table('privacidad_bitacora')->where('evento', 'ficha.consultada')->sole();
    $anteriores = DB::table('privacidad_bitacora')
        ->whereIn('evento', ['solicitud.registrada', 'solicitud.acogida'])
        ->whereNull('titular_id')
        ->pluck('titular_ref');

    expect($nueva->titular_id)->toBeNull()
        ->and($nueva->titular_ref)->toBeNull()
        ->and($anteriores)->toHaveCount(2)
        ->and($anteriores->contains(null))->toBeFalse()
        ->and($anteriores->unique()->count())->toBe(1);
});

it('sin instante explícito, la ventana sigue siendo el segundo en curso', function () {
    // Congelado: si el reloj cruzara de segundo entre registrar y desvincular,
    // este test caería de forma intermitente por la misma razón que el bug.
    $this->freezeSecond();
    app(RegistroDeEvidencia::class)->registrar('ficha.consultada', ['pantalla' => 'detalle'], $this->titular);

    app(Bitacora::class)->desvincular($this->titular);

    expect(DB::table('privacidad_bitacora')->where('evento', 'ficha.consultada')->value('titular_ref'))->toBeNull()
        ->and(DB::table('privacidad_bitacora')->where('evento', 'solicitud.acogida')->value('titular_ref'))->not->toBeNull();
});

it('un instante explícito en otra zona horaria marca el mismo segundo, no horas después', function () {
    // El binding se formatea 'Y-m-d H:i:s' sin convertir zona: un instante en
    // otra zona, sin normalizar, correría la ventana horas.
    expect(now()->getTimezone()->getName())->not->toBe('Asia/Tokyo');

    $instante = now()->startOfSecond();
    app(RegistroDeEvidencia::class)->registrar('ficha.consultada', ['pantalla' => 'detalle'], $this->titular);
    $this->travel(5)->seconds();

    app(Bitacora::class)->desvincular($this->titular, desde: $instante->copy()->setTimezone('Asia/Tokyo'));

    expect(DB::table('privacidad_bitacora')->where('evento', 'ficha.consultada')->value('titular_ref'))->toBeNull()
        ->and(DB::table('privacidad_bitacora')->where('evento', 'solicitud.acogida')->value('titular_ref'))->not->toBeNull();
});
```

### Rojo

El filtro `"segundo siguiente|instante explícito|cruce de segundo"` ejecuta **6** tests: 1a, 1b, 1b2, 1c, 1c2 y 1c3.
Fallan **5**: 1a, 1b y 1b2 porque la evidencia o la acogida reciben ref; 1c y 1c3 porque `desvincular()` no acepta
`desde`. **1c2 pasa**: es la red de compatibilidad.

- `bash $S/verificar.sh ventana-anonimizacion 1 --rojo 'vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/BitacoraDesvincularTest.php --filter="segundo siguiente|instante explícito|cruce de segundo" --fail-on-incomplete --fail-on-skipped'` → sale distinto de 0.
- Forma exacta (no es `--rojo`: comprueba la forma y sale 0):
  `bash $S/verificar.sh ventana-anonimizacion 1 'set -o pipefail; ! vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/BitacoraDesvincularTest.php --filter="segundo siguiente|instante explícito|cruce de segundo" --colors=never --fail-on-incomplete --fail-on-skipped > /tmp/ventana-rojo1.txt; grep -E "Tests: +5 failed, 1 passed" /tmp/ventana-rojo1.txt && grep -q "Unknown named parameter \$desde" /tmp/ventana-rojo1.txt'`
  → exit 0.

Commit (lo hace el constructor, tras los verdes verificados de la tarea):
`git -c core.fsmonitor=false commit -m "test(privacidad): rojos deterministas de la ventana de anonimización (evidencia, acogida y desde explícito)" --only -- tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/BitacoraDesvincularTest.php`

## Tarea 2 — La ventana la fija quien anonimiza, al entrar a la transacción

**Archivos:** `src/Privacidad/Bitacora.php`, `src/Privacidad/AplicarRetencion.php` y `src/Privacidad/Supresiones.php`.

1. **`Bitacora::desvincular()`.**
   - La firma pasa a `public function desvincular(Model $titular, ?CarbonInterface $desde = null): ResultadoDesvinculacion`.
   - Se agregan `use Carbon\CarbonInterface;` y `use Illuminate\Support\Carbon;`. En la Tarea 3 se agrega además
     `use Illuminate\Database\Connection;`. `Builder` ya está importado (`Bitacora.php:14`) y se reutiliza.
     `InmutabilidadEnBaseDeDatos` está en el mismo namespace, así que no lleva `use`.
   - La línea 288 pasa a:
     `$ventana = ($desde !== null ? Carbon::instance($desde)->setTimezone(now()->getTimezone()) : now())->startOfSecond();`
     (`Carbon::instance()` copia, así que no muta el objeto del llamador).
   - En el docblock va el `@param` y una frase: la ventana la fija quien anonimiza, antes de escribir la primera fila
     del flujo. Calculada acá, una transacción que cruza de segundo le da el ref a su propia evidencia
     (run 47328083472).
   - Y esta frase, literal: «Quien llame `desvincular()` directo tiene que capturar `$instante = now()` antes de
     escribir la primera fila de la anonimización (incluido `anonimizar()`) y pasar `desde: $instante`. Sin `desde`,
     ni la ventana ni el truncado cubren lo escrito antes del segundo en curso.»
   - El comentario de las líneas 280-287 se actualiza.
2. **`AplicarRetencion`.**
   - La **primera sentencia** de la closure de `DB::transaction` (línea 315), antes de `purgarDatosSensibles()`, es
     `$instante = now();`.
   - La línea 373 pasa a `$this->bitacora->desvincular($titular, desde: $instante)`.
   - El comentario de las líneas 331-338 se corrige: la ventana es ese `$instante`.
3. **`Supresiones::aplicar()`.**
   - La **primera sentencia** de la closure de la línea 295, antes de `acoger()`, es `$instante = now();`.
   - La línea 329 pasa a `return $this->bitacora->desvincular($titular, desde: $instante);`.

### Verdes

- `bash $S/verificar.sh ventana-anonimizacion 2 'set -o pipefail; vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/BitacoraDesvincularTest.php --filter="segundo siguiente|instante explícito|cruce de segundo" --colors=never --fail-on-incomplete --fail-on-skipped | tee /tmp/ventana-verde2.txt; grep -E "Tests: +6 passed" /tmp/ventana-verde2.txt'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 2 'vendor/bin/pest tests/Privacidad --fail-on-incomplete'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 2 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 2 'vendor/bin/pint --test src/Privacidad/Bitacora.php src/Privacidad/AplicarRetencion.php src/Privacidad/Supresiones.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/BitacoraDesvincularTest.php'` → exit 0.

Commit (lo hace el constructor, tras los verdes verificados de la tarea):
`git -c core.fsmonitor=false commit -m "seguridad(privacidad): la ventana de desvincular la fija quien anonimiza, al entrar a la transacción; la evidencia ya no recibe el ref si la transacción cruza de segundo" --only -- src/Privacidad/Bitacora.php src/Privacidad/AplicarRetencion.php src/Privacidad/Supresiones.php`

## Tarea 3 — Truncar a día los instantes que deja la anonimización (decisión de César)

**Archivos:**
- `tests/Privacidad/SupresionArcopTest.php`
- `tests/Privacidad/AnonimizacionDelGrafoTest.php`
- `src/Privacidad/Bitacora.php`
- `src/Privacidad/Contratos/TitularDeDatos.php` (solo el docblock)
- `CHANGELOG.md`
- `docs/privacidad/modulo.md`
- `stubs/privacidad/eipd.md`

### Tests primero (rojo)

**3a, 3c y 3d. Al final de `tests/Privacidad/SupresionArcopTest.php`.** Hoy este archivo no importa `Carbon`,
`Schema` ni `Bitacora`. Se agregan, en orden alfabético entre los existentes:
- `use Hefesto\Shared\Privacidad\Bitacora;`
- `use Illuminate\Support\Carbon;`
- `use Illuminate\Support\Facades\Schema;`

Los tres se usan en los tests nuevos. Tal cual:

```php
it('ninguna marca más fina que el día enlaza a la persona anonimizada con su solicitud de supresión', function () {
    // Decisión de César del 4-dic: resuelta_en de la solicitud y updated_at de la
    // persona quedan al día. Con la hora exacta, «persona ANONIMIZADO → updated_at
    // → solicitud resuelta ese mismo segundo → ref» reabre el caso completo.
    // Un día con una sola supresión igual enlaza: eso lo evalúa la EIPD.
    // Fecha y hora fijas: a las 00:00:00 la aserción H:i:s pasaría antes del
    // arreglo, y el día del cambio de horario de Chile las 00:00 no existen.
    $this->travelTo(Carbon::parse('2026-06-10 13:37:21'));
    $base = now();
    $this->travelTo($base->copy()->subYears(2));
    $persona = PersonaDePrueba::create([
        'nombre' => 'Tomás Ibarra',
        'documento' => '33.333.333-3',
        'fecha_nacimiento' => now()->subYears(30)->toDateString(),
    ]);
    $this->travelTo($base->copy()->subDays(3));
    $solicitud = app(Solicitudes::class)->registrar(
        $persona,
        TipoDeSolicitud::Supresion,
        'Quiero que borren mis datos.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );
    $this->travelTo($base);

    app(Supresiones::class)->aplicar($solicitud, 'Se acoge: ninguna finalidad vigente exige conservar estos datos.');

    $marcasDe = function (string $tabla, int|string $id): array {
        $columnas = collect(Schema::getColumns($tabla))
            ->filter(fn (array $c): bool => in_array(strtolower((string) $c['type_name']), ['datetime', 'timestamp', 'timestamptz', 'datetimetz'], true))
            ->pluck('name');
        $fila = (array) DB::table($tabla)->where('id', $id)->first();

        return $columnas->map(fn (string $c) => $fila[$c] ?? null)->filter()
            ->map(fn ($v) => Carbon::parse($v)->format('Y-m-d H:i:s'))->values()->all();
    };

    $finasCompartidas = array_values(array_filter(
        array_intersect($marcasDe('personas_de_prueba', $persona->getKey()), $marcasDe('privacidad_solicitudes', $solicitud->getKey())),
        fn (string $marca): bool => ! str_ends_with($marca, ' 00:00:00'),
    ));
    $fila = DB::table('privacidad_solicitudes')->where('id', $solicitud->getKey())->first();

    expect($finasCompartidas)->toBe([])
        ->and(Carbon::parse($fila->resuelta_en)->format('H:i:s'))->toBe('00:00:00')
        ->and(Carbon::parse($fila->updated_at)->format('H:i:s'))->toBe('00:00:00')
        ->and(Carbon::parse(DB::table('personas_de_prueba')->where('id', $persona->getKey())->value('updated_at'))->format('H:i:s'))->toBe('00:00:00')
        // La agrupación se conserva: la solicitud es anterior a la anonimización.
        ->and($fila->titular_ref)->not->toBeNull()
        // Lo anterior a la anonimización no se toca.
        ->and(Carbon::parse($fila->created_at)->format('H:i:s'))->not->toBe('00:00:00');
});

it('una solicitud nacida dentro de la anonimización no recibe el ref ni ve truncado su created_at', function () {
    // Con `desde`, una fila nacida dentro de la anonimización queda sin ref y con
    // created_at intacto. No detecta un orden equivocado del truncado (el piso lo
    // enmascara): eso lo sostienen el código (created_at excluido, truncado solo
    // en filas con created_at < ventana) y la revisión.
    $this->travelTo(now()->setTime(13, 37, 21));
    $instante = now()->startOfSecond();
    $nacida = app(Solicitudes::class)->registrar(
        $this->titular,
        TipoDeSolicitud::Acceso,
        'Quiero saber qué datos tienen de mí.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );
    $creada = DB::table('privacidad_solicitudes')->where('id', $nacida->getKey())->value('created_at');
    $this->travel(5)->seconds();

    app(Bitacora::class)->desvincular($this->titular, desde: $instante);

    $fila = DB::table('privacidad_solicitudes')->where('id', $nacida->getKey())->first();

    expect($fila->titular_id)->toBeNull()
        ->and($fila->titular_ref)->toBeNull()
        ->and($fila->created_at)->toBe($creada);
});

it('una solicitud recibida y resuelta el mismo día en que se recibió no queda resuelta antes de recibida', function () {
    // Piso del truncado: nunca antes del created_at de la fila, que es un hecho
    // de negocio anterior a la anonimización (supresión presencial resuelta en el acto).
    $this->travelTo(Carbon::parse('2026-06-10 09:15:00'));
    $persona = PersonaDePrueba::create([
        'nombre' => 'Inés Carrasco',
        'documento' => '44.444.444-4',
        'fecha_nacimiento' => now()->subYears(50)->toDateString(),
    ]);
    $this->travelTo(Carbon::parse('2026-06-10 09:40:10'));
    $solicitud = app(Solicitudes::class)->registrar(
        $persona,
        TipoDeSolicitud::Supresion,
        'Quiero que borren mis datos.',
        new ResultadoVerificacion(true, 'cedula_presencial'),
    );
    $this->travelTo(Carbon::parse('2026-06-10 13:37:21'));

    app(Supresiones::class)->aplicar($solicitud, 'Se acoge: ninguna finalidad vigente exige conservar estos datos.');

    $fila = DB::table('privacidad_solicitudes')->where('id', $solicitud->getKey())->first();
    $deLaPersona = DB::table('personas_de_prueba')->where('id', $persona->getKey())->first();

    expect(Carbon::parse($fila->resuelta_en)->format('H:i:s'))->toBe('09:40:10')
        ->and(Carbon::parse($fila->resuelta_en)->gte(Carbon::parse($fila->recibida_en)))->toBeTrue()
        ->and(Carbon::parse($fila->updated_at)->gte(Carbon::parse($fila->created_at)))->toBeTrue()
        ->and(Carbon::parse($deLaPersona->updated_at)->format('H:i:s'))->toBe('09:15:00');
});
```

**3b. Al final de `tests/Privacidad/AnonimizacionDelGrafoTest.php`** (usa su `beforeEach` y `columnasDeFecha()`). El
archivo ya importa `Carbon` (`Illuminate\Support\Carbon`); no se agrega ningún `use`. El test, tal cual:

```php
it('ninguna marca más fina que el día enlaza a la persona anonimizada con una fila que lleva su ref', function () {
    // Qué cubre hoy en la retención: updated_at de la persona. Ninguna fila con
    // ref recibe hoy un instante dentro del flujo de retención; la intersección
    // queda como guarda para cuando alguna lo haga (p. ej. revocar dentro del flujo).
    $this->travelTo(now()->setTime(13, 37, 21));
    app(AplicarRetencion::class)->ejecutar(simulacion: false);

    $persona = (array) DB::table('personas_de_prueba')->where('id', $this->titular->getKey())->first();
    $deLaPersona = collect(['created_at', 'updated_at', 'tratamiento_iniciado_en'])
        ->map(fn (string $c) => $persona[$c] ?? null)->filter()
        ->map(fn ($v) => Carbon::parse($v)->format('Y-m-d H:i:s'))->all();

    $delModulo = [];
    foreach (columnasDeFecha() as $tabla => $columnas) {
        foreach (DB::table($tabla)->whereNotNull('titular_ref')->get() as $fila) {
            foreach ($columnas as $columna) {
                if ($fila->{$columna} !== null) {
                    $delModulo[] = Carbon::parse($fila->{$columna})->format('Y-m-d H:i:s');
                }
            }
        }
    }

    $finasCompartidas = array_values(array_filter(
        array_intersect($deLaPersona, $delModulo),
        fn (string $marca): bool => ! str_ends_with($marca, ' 00:00:00'),
    ));

    // La persona del beforeEach nació hoy a la hora real de la corrida: el piso
    // del truncado puede dejar su updated_at en su created_at en vez de 00:00.
    $actualizada = Carbon::parse($persona['updated_at']);

    expect($delModulo)->not->toBeEmpty()
        ->and($finasCompartidas)->toBe([])
        ->and($actualizada->format('H:i:s'))->not->toBe('13:37:21')
        ->and(in_array($actualizada->format('Y-m-d H:i:s'), [
            $actualizada->copy()->startOfDay()->format('Y-m-d H:i:s'),
            Carbon::parse($persona['created_at'])->format('Y-m-d H:i:s'),
        ], true))->toBeTrue();
});
```

**Rojo de la Tarea 3.** El filtro `"más fina que el día|nacida dentro|mismo día en que se recibió"` ejecuta 4 tests:
- **fallan 3** (3a, 3b y 3d): hoy los instantes guardan la hora exacta;
- **pasa 3c**: comprueba que con `desde` una fila nacida dentro queda sin ref y con `created_at` intacto, y tiene que
  seguir en verde después.

- `bash $S/verificar.sh ventana-anonimizacion 3 --rojo 'vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php --filter="más fina que el día|nacida dentro|mismo día en que se recibió" --fail-on-incomplete --fail-on-skipped'` → sale distinto de 0.
- `bash $S/verificar.sh ventana-anonimizacion 3 'set -o pipefail; ! vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php --filter="más fina que el día|nacida dentro|mismo día en que se recibió" --colors=never --fail-on-incomplete --fail-on-skipped > /tmp/ventana-rojo3.txt; grep -E "Tests: +3 failed, 1 passed" /tmp/ventana-rojo3.txt'` → exit 0.

### Código

En `src/Privacidad/Bitacora.php`:

1. Una constante y un método privado:

```php
    /** Tipos de columna que guardan un instante (no una fecha sola), en los motores soportados. */
    private const TIPOS_INSTANTE = ['datetime', 'timestamp', 'timestamptz', 'datetimetz'];

    /**
     * Trunca al día los instantes que la anonimización dejó en estas filas.
     *
     * Decisión de César del 4-dic: una fila que conserva el ref de grupo (o la
     * persona anonimizada misma) no puede llevar la hora exacta en que se
     * anonimizó, porque esa hora la comparten y es la llave del caso. Solo se
     * tocan los valores escritos dentro de la anonimización —entre la ventana y
     * ahora—: los anteriores son hechos de negocio, y los posteriores (un plazo
     * futuro) no son de este instante.
     *
     * Nunca toca `created_at`: decide de qué lado de la ventana cae una fila
     * (InmutabilidadEnBaseDeDatos, «created_at SÍ está congelada»). Y se llama
     * solo sobre las filas que reciben el ref (created_at < ventana): truncar una
     * nacida dentro de la anonimización la bajaría de la ventana y le daría el ref.
     * Las columnas que el motor congela (InmutabilidadEnBaseDeDatos::COLUMNAS)
     * tampoco se tocan.
     *
     * Piso: el valor truncado nunca queda antes del created_at de su fila. Una
     * solicitud recibida y resuelta el mismo día no puede figurar resuelta antes
     * de recibida; el created_at es un hecho anterior a la anonimización.
     *
     * El valor crudo se interpreta en la zona de la app, igual que `desde`.
     */
    private function truncarAlDia(Connection $conexion, Builder $filas, string $tabla, CarbonInterface $ventana, string $clave = 'id'): void
    {
        $congeladas = InmutabilidadEnBaseDeDatos::COLUMNAS[$tabla] ?? [];
        $todas = collect($conexion->getSchemaBuilder()->getColumns($tabla));
        $tieneCreatedAt = $todas->contains(fn (array $c): bool => $c['name'] === 'created_at');
        $columnas = $todas
            ->filter(fn (array $c): bool => in_array(strtolower((string) $c['type_name']), self::TIPOS_INSTANTE, true))
            ->pluck('name')
            ->reject(fn (string $c): bool => $c === 'created_at' || in_array($c, $congeladas, true));
        $zona = now()->getTimezone();
        $ahora = now();

        foreach ($columnas as $columna) {
            $tocadas = (clone $filas)
                ->where($columna, '>=', $ventana)
                ->where($columna, '<=', $ahora)
                ->get($tieneCreatedAt ? [$clave, $columna, 'created_at'] : [$clave, $columna]);

            foreach ($tocadas as $fila) {
                $alDia = Carbon::parse($fila->{$columna}, $zona)->startOfDay();
                $piso = $tieneCreatedAt && $fila->created_at !== null ? Carbon::parse($fila->created_at, $zona) : null;

                (clone $filas)->where($clave, $fila->{$clave})->update([
                    $columna => $piso !== null && $piso->gt($alDia) ? $piso : $alDia,
                ]);
            }
        }
    }
```

   Se agrega `use Illuminate\Database\Connection;`. `Builder` ya está importado (`Bitacora.php:14`) y se reutiliza.
   `InmutabilidadEnBaseDeDatos` está en el mismo namespace, así que no lleva `use`. Si PHPStan nivel 8 pide un tipo
   en el closure de `getColumns()`, se ajusta el phpdoc del closure; nunca se agrega un `ignoreErrors`.

2. **En el `foreach (self::TABLAS …)` de `desvincular()`**, justo después de `purgarRutasJson(...)` y antes de
   `suprimirArchivos(...)`, mientras `titular_id` sigue puesto, va
   `$this->truncarAlDia(DB::connection(), $delTitular()->where('created_at', '<', $ventana), $tabla, $ventana);`.
   Solo las filas que van a recibir el ref.
3. **Después del `foreach`**, antes del `if ($afectadas > 0)`, va la persona:

```php
            // La persona misma: anonimizar() le acaba de escribir updated_at (y
            // quizás deleted_at u otro *_en) en este instante. Su created_at es
            // anterior y queda intacto (piso incluido).
            $this->truncarAlDia(
                $titular->getConnection(),
                $titular->getConnection()->table($titular->getTable())->where($titular->getKeyName(), $titular->getKey()),
                $titular->getTable(),
                $ventana,
                $titular->getKeyName(),
            );
```

4. **En `src/Privacidad/Contratos/TitularDeDatos.php`**, en el docblock de `anonimizar()`, una frase:
   `desvincular()` trunca al día los instantes escritos en la anonimización, tanto en la fila del titular como en las
   tablas del módulo. Para que eso funcione, `anonimizar()` escribe la fila del titular **dentro** de la transacción
   y **antes** de `desvincular()`. Un `touch()` u observer que la estampe después (por ejemplo, tras el commit)
   devuelve la hora exacta. Si `anonimizar()` escribe en **otras** tablas (hijas del sistema), no debe dejar ahí la
   hora exacta: el módulo no las conoce.
5. **En `CHANGELOG.md`**, en `## [Sin publicar]` → `### Seguridad` (línea 10), como **primer** ítem:
   `- La anonimización (retención y supresión ARCOP) ya no deja la hora exacta junto al ref de grupo. La evidencia del propio instante (\`retencion.aplicada\`, \`supresion.aplicada\`, \`solicitud.acogida\`) podía recibir el \`titular_ref\` si la transacción cruzaba de segundo, y las filas que lo reciben (por ejemplo, \`resuelta_en\` y \`updated_at\` de la solicitud de supresión), igual que \`updated_at\` de la persona, guardaban la hora de la anonimización. Con eso se enlazaban todas las filas huérfanas del caso con la persona anonimizada. Ahora la ventana la fija quien anonimiza (\`Bitacora::desvincular(desde:)\`) y \`desvincular()\` trunca al día esos instantes. Quien llame \`desvincular()\` directo tiene que capturar \`$instante = now()\` antes de escribir la primera fila de la anonimización (incluido \`anonimizar()\`) y pasar \`desde: $instante\`; sin \`desde\`, ni la ventana ni el truncado cubren lo escrito antes del segundo en curso. Riesgo residual, decidido por César el 4-dic: un día con una sola anonimización todavía enlaza por la fecha; se documenta en la EIPD y no se cierra más fuerte (ver docs/privacidad/modulo.md, «Límites declarados»). Afectaba a la 0.2.0.`

6. **En `docs/privacidad/modulo.md`**, en `## Límites declarados (leer antes de adoptar)`, como **último** ítem de la
   lista:
   `- **La fecha de la anonimización enlaza si ese día hubo una sola.** Desde la 0.3.0 la anonimización no deja la hora exacta junto al ref de grupo: \`desvincular()\` trunca al día los instantes que escribe (\`resuelta_en\` y \`updated_at\` de la solicitud de supresión, \`updated_at\` de la persona). Pero si en un día se anonimizó a una sola persona, la fecha sigue uniendo su registro con el caso huérfano. César dijo, 4-dic: ese riesgo residual se documenta en la EIPD de cada sistema y no se cierra más fuerte. Cada sistema lo registra en su EIPD (ver \`stubs/privacidad/eipd.md\`, sección 4). Quien llame \`desvincular()\` directo (por ejemplo desde «eliminar mi cuenta») tiene que pasar \`desde: $instante\`, capturado antes de \`anonimizar()\`: sin eso no hay truncado ni ventana para lo escrito antes.`
7. **En `stubs/privacidad/eipd.md`**, en la tabla de la sección 4, una fila nueva al final:
   `| Reidentificación de un caso anonimizado por la fecha de la anonimización, cuando ese día se anonimizó a una sola persona (riesgo residual aceptado; César dijo, 4-dic) | Baja | Medio | El módulo trunca al día los instantes de la anonimización (0.3.0); no deja la hora exacta junto al ref de grupo | \`Bitacora::desvincular()\`; docs/privacidad/modulo.md, «Límites declarados» |`
   Si la tabla tiene una fila de ejemplo o un marcador, la fila nueva va después de esa fila; la forma de las otras
   filas no cambia.

### Verdes

- `bash $S/verificar.sh ventana-anonimizacion 3 'grep -qF "desde: \$instante" CHANGELOG.md && grep -qF "desde: \$instante" docs/privacidad/modulo.md'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 3 'grep -q "César dijo, 4-dic" docs/privacidad/modulo.md && grep -q "César dijo, 4-dic" stubs/privacidad/eipd.md && grep -q "decidido por César el 4-dic" CHANGELOG.md'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 3 'set -o pipefail; vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php --filter="más fina que el día|nacida dentro|mismo día en que se recibió" --colors=never --fail-on-incomplete --fail-on-skipped | tee /tmp/ventana-verde3.txt; grep -E "Tests: +4 passed" /tmp/ventana-verde3.txt'` → exit 0.
- Repetición ×5, para no confundir el arreglo con suerte de reloj. El filtro ejecuta **12** tests:
  - los 6 de la Tarea 1;
  - los 4 de la Tarea 3;
  - «el identificador de grupo no viaja junto al instante de la anonimización» (AnonimizacionDelGrafoTest);
  - «la referencia no codifica el instante de la anonimización» (BitacoraDesvincularTest).

  `bash $S/verificar.sh ventana-anonimizacion 3 'set -o pipefail; for i in 1 2 3 4 5; do vendor/bin/pest tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php tests/Privacidad/BitacoraDesvincularTest.php --filter="segundo siguiente|instante explícito|cruce de segundo|más fina que el día|nacida dentro|mismo día en que se recibió|instante de la anonimización" --colors=never --fail-on-incomplete --fail-on-skipped > /tmp/ventana-rep.txt || exit 1; grep -qE "Tests: +12 passed" /tmp/ventana-rep.txt || exit 1; done'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 3 'vendor/bin/pest tests/Privacidad --fail-on-incomplete'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 3 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion 3 'vendor/bin/pint --test src/Privacidad/Bitacora.php src/Privacidad/Contratos/TitularDeDatos.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php'` → exit 0.

Commit (lo hace el constructor, tras los verdes verificados de la tarea):
`git -c core.fsmonitor=false commit -m "seguridad(privacidad): desvincular() trunca al día los instantes de la anonimización en la persona y en las filas con ref (decisión del 4-dic)" --only -- src/Privacidad/Bitacora.php src/Privacidad/Contratos/TitularDeDatos.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/SupresionArcopTest.php CHANGELOG.md docs/privacidad/modulo.md stubs/privacidad/eipd.md`

## Verificación final

- `bash $S/verificar.sh ventana-anonimizacion final '~/bin/carga-segura ventana -- vendor/bin/pest --fail-on-incomplete'` → exit 0.
  Sin `--fail-on-skipped` en local, porque sin MariaDB ni PostgreSQL se saltan por motor (aceptado por dev-8e el
  4-dic). En el CI remoto cada salto corre en su job.
- `bash $S/verificar.sh ventana-anonimizacion final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion final 'red-team-fuzzer .'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion final 'universal-pattern-detector --with-semgrep .'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion final 'git diff --quiet HEAD && test "$(git rev-list --count 6026f8f..HEAD)" = 3 && test "$(git diff --name-only 6026f8f HEAD | tr "\n" " ")" = "CHANGELOG.md docs/privacidad/modulo.md src/Privacidad/AplicarRetencion.php src/Privacidad/Bitacora.php src/Privacidad/Contratos/TitularDeDatos.php src/Privacidad/Supresiones.php stubs/privacidad/eipd.md tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/BitacoraDesvincularTest.php tests/Privacidad/SupresionArcopTest.php "'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers" ":!vendor")"'` → exit 0.
- `bash $S/verificar.sh ventana-anonimizacion final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/ventana-anonimizacion/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'` → exit 0.
- **Remota.** La corre el arquitecto después del push y del PR a develop:
  `bash $S/verificar.sh ventana-anonimizacion final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/evidencia-estricta.sh Hefesto-spa/hefesto-laravel-shared "$(gh pr list -R Hefesto-spa/hefesto-laravel-shared --head bugfix/claude-ventana-anonimizacion --json number -q ".[0].number")" "Pest sobre MariaDB" "Pest sobre PostgreSQL" "Pint + PHPStan + Pest"'`
  → `EVIDENCIA ESTRICTA OK`. Los tests nuevos corren en los tres motores, incluidos los tipos `timestamp` de MariaDB
  y PostgreSQL.

## Criterios de aceptación

- Los rojos fallan antes con la forma exacta y pasan después; la repetición pasa 5 de 5 con el número exacto.
- `desvincular()` sin `desde` conserva la ventana del segundo en curso; la red de compatibilidad sigue en verde.
- Los dos llamadores fijan el instante como primera sentencia de su transacción.
- `resuelta_en` y `updated_at` de la solicitud de supresión, y `updated_at` de la persona, quedan al día, con piso
  en el `created_at` de su fila. Lo anterior a la anonimización no se toca. `created_at` nunca se trunca. Con `desde`, una
  fila nacida dentro de la anonimización queda sin ref y con `created_at` intacto (3c).
- Tres commits. Ningún `(0 assertions)`. Ningún test existente modificado.

## Prohibiciones

- No modificar tests existentes, `vendor/`, `composer.*`, `.github/`, la skill ni los hooks.
- No leer `.env`. No subir `CARGA_MAX`. No usar Docker.
- Nunca `--no-verify`, `SKIP_PREPUSH_TESTS` ni `HUMAN_OVERRIDE`.
- Si un test existente cae con el arreglo, **no se toca**: se escribe `bloqueo.md` con el nombre del test y la
  salida, y se PARA.

## Fuera de alcance (declarado para el coordinador)

- **Datos ya escritos en instalaciones con 0.2.0.** Las filas que ya recibieron el ref con la hora exacta siguen así.
  Remediarlas exige un comando que lleve `titular_ref` a NULL, y esa columna es de una sola escritura
  (`InmutabilidadEnBaseDeDatos::COLUMNAS_UNA_SOLA_VEZ`). Haría falta quitar el trigger y reponerlo en un `finally`,
  con test de que se repone aunque falle el UPDATE (aporte (b) de dev-9e). Es un carril aparte si dev-8e o César lo
  piden.
- **Tablas hijas del sistema consumidor** que toque `anonimizar()`. El módulo no las conoce; queda documentado en el
  contrato (Tarea 3.4).
- **Un día con una sola anonimización sigue enlazando.** César decidió el 4-dic documentarlo en la EIPD y no cerrarlo
  más fuerte; queda escrito en la Tarea 3 (CHANGELOG, `modulo.md` y stub de EIPD).
- El test risky de `correo:probar` y el `--fail-on-skipped` del CI de shared van en el carril de CI estricto.

PLAN_LISTO
