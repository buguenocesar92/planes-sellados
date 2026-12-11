# Plan `rescate-contrato-b` v3 (carril 1 de «Rescatar mi sitio», parte B de 2): correcciones de la revisión 2

Repo: `hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-rescate-contrato`, rama `feature/rescate-contrato`, último commit `6e655b93`. Entidad: **solo Hefesto**.

Spec: `docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` (§7.1 T4, §7.4, §7.7, §13 fila 1, §16.3, §16.5).

**Aviso sobre `[REPETIDO]`:** `revision-2.md` no tiene ningún ítem marcado `[REPETIDO]`. El único ítem de la revisión 1 (Tarea 6 sin verde) quedó resuelto. Este plan corrige los cuatro ítems nuevos de la revisión 2 y su nota no bloqueante.

**No pude ejecutar nada:** esta sesión no tiene shell. Todo lo que sigue sale de leer el código en `6e655b93` y el `vendor/` del paquete. Los rojos y verdes los registra el constructor.

**Orden de ejecución para el constructor:** 1.2 → 2.1 → 3.1 → 5.1 → Tarea 6. Las Tareas 1 a 5 ya están construidas y aprobadas salvo esas cuatro subsecciones. **No se reescribe nada más.**

---

## Diagnóstico

Todas las rutas son relativas a `packages/hefesto-rescate/`.

**Estado de la rama.** Tareas 1 a 6 construidas (commits `21addc65`, `d94a8a31`, `8d3fa116`, `5494d021`, `2f3e2ca0`, `6e655b93`). Según la revisión 2: 428 tests de Pest en verde, PHPStan sin errores, Node sin fallos, gitleaks y escáneres limpios.

**Ítem 1 de la revisión 2: lo gratis que cede se pierde con un worker por omisión.**
- `tests/Feature/ColasTest.php:41-48`: `trabajar()` pasa `'--tries' => 0`, que el plan no traía. El comentario del propio test reconoce que sin ese flag el trabajo gratis va a `failed_jobs` sin ejecutarse.
- `src/Colas/CedeAnteElPago.php:28-31`: ceder es `release(5)`, y cada vez que el worker vuelve a tomar el trabajo cuenta un intento.
- `src/Colas/TrabajoDeRescate.php:17-45`: el trait no declara intentos, así que manda el `--tries` del worker (1 por omisión).
- `vendor/laravel/framework/src/Illuminate/Queue/Worker.php:730-747`: con `maxTries === 0` el trabajo nunca falla por intentos; con 1, el segundo intento va a `failJob`.
- `Worker.php:811-827`: `maxExceptions` cuenta solo excepciones reales, no las veces que el trabajo se suelta.
- `vendor/laravel/framework/src/Illuminate/Queue/Queue.php:183-185` y `:238-247`: el payload toma `maxTries` del método `tries()` del trabajo, y `maxExceptions` y `failOnTimeout` de sus propiedades públicas.
- La Tarea 3 no tiene marca `rojo=1` en `verificacion.txt`.

**Ítem 2: el `catch` del panel atrapa una excepción que nunca llega.**
- `src/Panel/Paginas/VerRescate.php:17` y `:144`: atrapa `Hefesto\StateMachine\TransitionDenied`.
- `src/Maquina/MaquinaRescate.php:79` y `:106`: `aplicar` siempre la convierte en `Hefesto\Rescate\Maquina\TransicionNoPermitida`. Un rechazo de la máquina sale como error 500.
- Caso que lo reproduce sin carrera: `src/Maquina/DefinicionDeLaMaquina.php:21` y `:122-124`. `resolver_bloqueo__X` solo existe para las etapas de `BLOQUEABLES`. Un rescate `bloqueado` con `estado_previo = 'plan_listo'` muestra la acción (`VerRescate.php:72`) y la máquina la rechaza.

**Ítem 3: el resultado de validar la credencial no es atómico.**
- `src/Jobs/ValidarCredencial.php:39-57`: lee el rescate sin candado, emite `credencial_validada` (`:54`) y recién después llama a `aplicar('iniciar_extraccion')` (`:57`).
- `src/Eventos/RegistroDeEventos.php:53-62`: `registrarHecho` abre y cierra su propia transacción, así que el evento queda confirmado aunque `aplicar` falle después.
- En el rechazo (`ValidarCredencial.php:48-49`), `credencial_rechazada` puede quedar sin su `credencial_borrada`.
- `src/Comandos/Despachador.php:76-84`: `consultaDelRescate()` ya existe, es pública y estática, y lee con candado.

**Ítem 4: un nonce repetido en carrera responde con el código equivocado.**
- `src/Verificacion/VerificadorDePrueba.php:302-315`: `exists()` y luego `insert()`, sin atrapar el choque de clave primaria.
- `src/Comandos/Despachador.php:201-202`: `verificar` corre dentro de la transacción de `crear_rescate`.
- `Despachador.php:139-148`: la `UniqueConstraintViolationException` sube al `catch` genérico y responde 409 `idempotencia_reutilizada` en vez de 422 `prueba_repetida`.

**Nota no bloqueante de la revisión 2.**
- `src/Http/Controladores/LlaveCredencialesController.php:18-21` no atrapa `CustodiaMalConfigurada`: el GET responde 500 y no 503.
- `src/Http/Respuestas.php:17` ya tiene `Respuestas::error(int $http, string $codigo)`.

**Reutilizable para los tests.**
- `tests/Pest.php:27-73`: helpers `rescate()`, `sobre()`, `comando()` y `llamar()`.
- `vendor/filament/notifications/src/Testing/TestsNotifications.php:17-24`: `Notification::assertNotified(string)` existe.
- `src/Modelos/Rescate.php:124-130` y `:148`: `insumos_completos` nace en `false` y tiene cast booleano.

## Patrones de diseño (Refactoring Guru)

**Sí**, y es el mismo que ya está construido; las correcciones de esta ronda no agregan ninguno.

- Patrón: **Adapter**. Las interfaces `PuertaDeRed` y `DominioRegistrable` aíslan el motor de `hefesto-red-segura` (carril 2), que aún no existe. Aquí hay dobles en los tests y un enlace por omisión que falla cerrado.
- Regla de conveniencia: conveniente cuando hay llamadas directas a APIs externas (Http::, Guzzle, curl_, fetch(, axios, requests) incrustadas en controladores o vistas/componentes y el proyecto NO tiene ya su propia capa HTTP. Si esa capa ya existe, no conviene: reutilízala. Aquí la capa (`ClienteHttpSeguro`) es la del carril 2: el motor solo llama a la interfaz.
- Enlace oficial: https://refactoring.guru/es/design-patterns/adapter
- Las cuatro correcciones son un `catch`, una transacción, un método y dos propiedades en un trait: no ameritan patrón. Si `universal-pattern-detector` propone Strategy, DTO o Command en hallazgos BAJO, se anotan en `reporte.md` y no se siguen.

---

## Tarea 1: Endurecimiento del despachador, prueba Ed25519, dominio registrable y alta del rescate

**Estado: CUMPLIDA en `21addc65` (+`c667a630`). No se reescribe. Solo se ejecuta la subsección 1.2.**

Lo que ya existe (contrato vigente, no tocar):
- `DatosDeEvento::validar` para `vista_previa_gratis_lista` y `tope_ia_alcanzado`, llamado por `MaquinaRescate::aplicar` antes de la transacción.
- `Despachador::consultaDelRescate()` con candado y relectura dentro de la transacción.
- Opcionales con `sometimes` + `filled`, `TextoAcotado` para `motivo`, y modificador `D` en toda regex.
- Columna `version` con `ConstructorDeRescate`.
- `AlmacenDeNonces::comprobar` al arrancar.
- `VerificadorDePrueba` con sus nueve pasos y códigos.
- `crear_rescate` y `renovar_verificacion` fuera de `NO_DISPONIBLES`.
- Tests: `tests/Feature/EndurecimientoTest.php`, `tests/Feature/PruebaDeVerificacionTest.php` y `schemas/test/rescate-eventos-emitidos.test.mjs`, tal como están en `6e655b93`.

Desviaciones aceptadas por la revisión 2, que pasan a ser parte del plan:
- La PSL de prueba devuelve `null` cuando el host es el sufijo mismo (`PruebaDeVerificacionTest.php:26-31`).
- Tabla `rescate_dominios` y modelo `RescateDominio`, que cierran la carrera de «un diagnóstico por dominio».
- El test Node de eventos emitidos solo exige el directorio cuando el paquete tiene `vendor`.

### 1.2 Corrección: el nonce repetido en carrera responde `prueba_repetida`

Archivos a modificar: `tests/Feature/PruebaDeVerificacionTest.php` y `src/Verificacion/VerificadorDePrueba.php`. Ningún otro.

**Paso 1.** En `tests/Feature/PruebaDeVerificacionTest.php`, agrega estos dos `use` junto a los demás, en el mismo cambio que agrega el test (el hook de Pint borra un `use` sin usar):
```php
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Support\Facades\DB;
```
Agrega este test **al final del archivo**, sin tocar los existentes:
```php
it('un nonce que otro comando gasta entre la comprobación y la inserción responde prueba_repetida, no idempotencia_reutilizada', function (): void {
    $nonce = bin2hex(random_bytes(16));
    $id = (string) Str::ulid();
    [$p, $kid] = prueba($id, ['nonce' => $nonce]);

    // Simula la carrera: justo después del SELECT que comprueba el nonce, «otro comando» lo inserta.
    $yaInsertado = false;
    DB::listen(function (QueryExecuted $consulta) use (&$yaInsertado, $nonce): void {
        $sql = strtolower($consulta->sql);
        if ($yaInsertado || ! str_starts_with($sql, 'select') || ! str_contains($sql, 'rescate_nonces_prueba')) {
            return;
        }
        $yaInsertado = true;
        DB::table('rescate_nonces_prueba')->insert(['nonce' => $nonce, 'rescate_id' => (string) Str::ulid(), 'usado_en' => now()]);
    });

    comando(sobre('crear_rescate', $id, ['prueba' => $p, 'kid' => $kid]))
        ->assertStatus(422)->assertJsonPath('error.codigo', 'prueba_repetida');
    expect($yaInsertado)->toBeTrue()->and(Rescate::query()->find($id))->toBeNull();
});
```

**Paso 2 (rojo).** Corre, sin tocar todavía `src/`:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 1 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact tests/Feature/PruebaDeVerificacionTest.php'
```
Salida esperada: falla **solo** el test nuevo, con estado 409 en lugar de 422.

**Paso 3.** En `src/Verificacion/VerificadorDePrueba.php`:
- Agrega `use Illuminate\Database\UniqueConstraintViolationException;`.
- Reemplaza el cuerpo de `guardarNonce` (líneas 302-315) por:
```php
    private function guardarNonce(string $nonce, string $rescateId): void
    {
        $tabla = DB::connection()->table('rescate_nonces_prueba');

        if ($tabla->where('nonce', $nonce)->exists()) {
            throw new PruebaRechazada('prueba_repetida');
        }

        try {
            DB::connection()->table('rescate_nonces_prueba')->insert([
                'nonce' => $nonce,
                'rescate_id' => $rescateId,
                'usado_en' => now(),
            ]);
        } catch (UniqueConstraintViolationException) {
            // Otro comando gastó el mismo nonce entre la comprobación y la inserción.
            throw new PruebaRechazada('prueba_repetida');
        }
    }
```
El docblock del método se conserva.

**Paso 4 (verde).** La orden completa de la Tarea 1, con esta cadena exacta:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 1 'rm -rf packages/hefesto-rescate/build/eventos-emitidos && cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && cd ../.. && node --test schemas/test/rescate-eventos-emitidos.test.mjs'
```
Salida esperada: Pest sin `failed`, `[OK] No errors`, `# fail 0`, código 0.

**Paso 5.** `git commit --only -- packages/hefesto-rescate -m "fix(rescate): el nonce repetido en carrera responde prueba_repetida y no idempotencia_reutilizada"`

Criterios de aceptación (los de la Tarea 1 no cambian):
- `vista_previa_gratis_lista` y `tope_ia_alcanzado` nunca salen sin sus datos, y el evento emitido valida contra el schema.
- Los manejadores leen el rescate con candado dentro de la transacción. En SQLite solo se prueba el orden secuencial y la consulta compilada.
- `null`, `""` y `"x\n"` en opcionales dan 422. `motivo` admite `""` con el largo comprobado de forma explícita.
- Toda transición actualiza `version`.
- Fuera de `testing`, sin store de nonces compartido la app no arranca.
- Ninguna prueba se acepta sin firma Ed25519 válida de un `kid` vigente. El dominio es siempre el registrable. Sin PSL, 503.
- **Nuevo:** un nonce que choca en la inserción responde 422 `prueba_repetida`, nunca 409 `idempotencia_reutilizada`.

---

## Tarea 2: Custodia de la clave del cliente (§7.4)

**Estado: CUMPLIDA en `d94a8a31` (+`17381ebc`, `6879a2a4`). No se reescribe. Solo se ejecuta la subsección 2.1.**

Lo que ya existe (no tocar):
- `CredencialDeOrigen`, `ResultadoDeValidacion`, `PuertaDeRed`, `PuertaDeRedNoConfigurada`, `Custodia` (`llavePublica`, `abrir`, `guardar`, `usar`, `borrar`) y `CustodiaMalConfigurada`.
- La ruta `llave-credenciales`, el schema con `base_de_datos_odoo` y los fixtures.
- `tests/Feature/CustodiaTest.php` tal como está en `6e655b93`.

Desviaciones aceptadas que pasan a ser parte del plan:
- `BaseDeDatosOdoo` como regla implícita en lugar de `sometimes` + `required_if`.
- `Filesystem::deleteDirectory` en el `afterEach` en lugar de `exec('rm -rf')`.
- `cancelar` destruye la llave antes de `aplicar`.

### 2.1 Corrección: `ValidarCredencial` atómico y `llave-credenciales` con 503

Archivos a modificar: `tests/Feature/CustodiaTest.php`, `src/Jobs/ValidarCredencial.php` y `src/Http/Controladores/LlaveCredencialesController.php`. Ningún otro.

**Paso 1.** En `tests/Feature/CustodiaTest.php`, agrega `use Illuminate\Support\Facades\Queue;` junto a los demás `use`, en el mismo cambio. Agrega estos tres tests **al final del archivo**:
```php
it('si el rescate ya no espera la credencial, el trabajo no la manda al origen ni emite nada', function (): void {
    Queue::fake();
    $r = rescate('esperando_credencial');
    entregar($r, $this->secreto)->assertStatus(202);
    Queue::assertPushed(ValidarCredencial::class);
    Rescate::query()->whereKey($r->id)->update(['estado' => 'suspendido', 'estado_previo' => 'esperando_credencial']);

    app()->call([new ValidarCredencial($r->id), 'handle']);

    expect($this->puerta->vistas)->toBe([])
        ->and(RescateEvento::query()->whereIn('tipo', ['credencial_validada', 'credencial_rechazada', 'credencial_borrada'])->count())->toBe(0)
        ->and($r->fresh()->estado)->toBe('suspendido')
        ->and($r->fresh()->credencial_cifrada)->not->toBeNull();
});

it('si el rescate cambia mientras se valida la clave, el resultado no se registra a medias', function (array $cambio, string $resultado): void {
    $r = rescate('esperando_credencial');
    app()->instance(PuertaDeRed::class, new class($cambio, ResultadoDeValidacion::from($resultado)) implements PuertaDeRed
    {
        /** @param array<string, mixed> $cambio */
        public function __construct(private array $cambio, private ResultadoDeValidacion $resultado) {}

        public function validarCredencial(Rescate $rescate, CredencialDeOrigen $credencial): ResultadoDeValidacion
        {
            // Otro comando gana la carrera mientras el origen responde.
            Rescate::query()->whereKey($rescate->id)->update($this->cambio);

            return $this->resultado;
        }
    });

    entregar($r, $this->secreto)->assertStatus(202);

    expect(RescateEvento::query()->whereIn('tipo', ['credencial_validada', 'credencial_rechazada', 'credencial_borrada'])->count())->toBe(0)
        ->and($r->fresh()->estado)->toBe($cambio['estado'] ?? 'esperando_credencial')
        ->and($r->fresh()->insumos_completos)->toBeFalse()
        ->and(is_file($this->dir.'/datos/'.$r->id.'.key'))->toBeTrue();
})->with([
    'suspendido, clave válida' => [['estado' => 'suspendido', 'estado_previo' => 'esperando_credencial'], 'valida'],
    'suspendido, clave rechazada' => [['estado' => 'suspendido', 'estado_previo' => 'esperando_credencial'], 'no_autoriza'],
    'otra clave entregada, clave válida' => [['credencial_cifrada' => base64_encode('otro-cifrado')], 'valida'],
    'otra clave entregada, clave rechazada' => [['credencial_cifrada' => base64_encode('otro-cifrado')], 'no_autoriza'],
]);

it('con la custodia mal configurada la llave responde 503, no 500', function (): void {
    config(['rescate.custodia.kid' => null]);
    llamar('GET', '/rescate/v1/llave-credenciales')->assertStatus(503)->assertJsonPath('error.codigo', 'motor_no_configurado');
});
```

**Paso 2 (rojo).**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 2 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact tests/Feature/CustodiaTest.php'
```
Salida esperada: fallan los seis casos nuevos (uno, cuatro del dataset y uno) y ninguno de los anteriores.

**Paso 3.** En `src/Jobs/ValidarCredencial.php`:
- Agrega `use Hefesto\Rescate\Comandos\Despachador;` y `use Illuminate\Support\Facades\DB;`.
- Reemplaza el método `handle` completo (líneas 37-58) por:
```php
    public function handle(PuertaDeRed $puerta, Custodia $custodia, MaquinaRescate $maquina, RegistroDeEventos $registro): void
    {
        $rescate = Rescate::query()->find($this->rescateId);

        // Si el rescate ya no espera la credencial, la clave no sale hacia el origen.
        if ($rescate === null || $rescate->estado !== 'esperando_credencial' || $rescate->credencial_cifrada === null) {
            return;
        }

        $cifradoValidado = $rescate->credencial_cifrada;

        // La llamada al origen queda fuera de la transacción.
        $resultado = $custodia->usar(
            $rescate,
            fn (CredencialDeOrigen $credencial): ResultadoDeValidacion => $puerta->validarCredencial($rescate, $credencial),
        );

        DB::connection($rescate->getConnectionName())->transaction(function () use ($rescate, $cifradoValidado, $resultado, $custodia, $maquina, $registro): void {
            $actual = Despachador::consultaDelRescate($this->rescateId, $rescate->getConnectionName())->first();

            // Se relee con candado: si el rescate cambió o llegó otra clave, este resultado ya no vale.
            if ($actual === null || $actual->estado !== 'esperando_credencial' || $actual->credencial_cifrada === null || $actual->credencial_cifrada !== $cifradoValidado) {
                return;
            }

            if ($resultado !== ResultadoDeValidacion::Valida) {
                // Una clave rechazada no sirve: se informa y se destruye, las dos cosas o ninguna.
                $registro->registrarHecho($actual, TipoEvento::CredencialRechazada, ['motivo' => $resultado->value]);
                $custodia->borrar($actual, 'rechazo');

                return;
            }

            $registro->registrarHecho($actual, TipoEvento::CredencialValidada, []);

            $actual->insumos_completos = true;
            $maquina->aplicar($actual, 'iniciar_extraccion');
        });
    }
```
- No cambies el constructor, los traits ni el docblock de la clase.

**Paso 4.** En `src/Http/Controladores/LlaveCredencialesController.php`:
- Agrega `use Hefesto\Rescate\Custodia\CustodiaMalConfigurada;`.
- Reemplaza el cuerpo de `__invoke` por:
```php
        try {
            return Respuestas::json(200, $custodia->llavePublica() + ['algoritmo' => 'x25519-sealedbox']);
        } catch (CustodiaMalConfigurada) {
            return Respuestas::error(503, 'motor_no_configurado');
        }
```

**Paso 5 (verde).** La orden completa de la Tarea 2, con esta cadena exacta:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 2 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && cd ../.. && node --test schemas/test/rescate.test.mjs'
```
Salida esperada: Pest sin `failed`, `[OK] No errors`, `# fail 0`, código 0.

**Paso 6.** `git commit --only -- packages/hefesto-rescate -m "fix(rescate): la validación de la credencial registra su resultado en una sola transacción y la llave responde 503 sin custodia"`

Criterios de aceptación (los de la Tarea 2 no cambian):
- Un solo custodio. La llave de datos vive fuera de la base y de los respaldos.
- El borrado deja constancia y el archivo no existe.
- Odoo sin base se rechaza en el schema, en las reglas y en el value object.
- La clave nunca llega a un log, a una excepción ni a la cola.
- **Nuevo:** `credencial_validada` nunca queda emitida sin que el rescate pase a `extrayendo`, y `credencial_rechazada` nunca queda sin su `credencial_borrada`.
- **Nuevo:** si el rescate no está en `esperando_credencial`, la clave no se envía al origen.
- **Nuevo:** `GET /rescate/v1/llave-credenciales` responde 503 `motor_no_configurado` con la custodia mal configurada.

---

## Tarea 3: Colas estrictas (§16.5), `GET /cola` y acciones de César (T4)

**Estado: CUMPLIDA en `8d3fa116`, con un defecto. No se reescribe. Solo se ejecuta la subsección 3.1.**

Lo que ya existe (no tocar):
- `CedeAnteElPago`, que recibe el comando y usa `$comando->job`.
- `ColaController`, `AccionesDeCesar`, `AccionDeCesar` y `tests/Feature/AccionesDeCesarTest.php`.
- `tests/Fixtures/TrabajoDePrueba.php`.

### 3.1 Corrección: lo gratis que cede no se pierde, sin depender de los flags del worker

Archivos a modificar: `tests/Feature/ColasTest.php` y `src/Colas/TrabajoDeRescate.php`. **No** se toca `CedeAnteElPago.php` ni `TrabajoDePrueba.php`.

**Paso 1.** En `tests/Feature/ColasTest.php`:

a) Agrega `use Illuminate\Support\Facades\DB;` junto a los demás `use`.

b) Reemplaza la función `trabajar` completa (líneas 41-48, comentario incluido) por esto, **sin** `--tries`:
```php
function trabajar(string $cola): void
{
    Artisan::call('queue:work', ['connection' => 'database', '--queue' => $cola, '--once' => true, '--stop-when-empty' => true]);
}
```

c) Agrega estos dos tests **después** del test `§16.5: con 3 gratis encolados…` y antes del de `GET /cola`:
```php
it('el trabajo declara por sí mismo sus intentos: soltarse no los gasta y no depende de los flags del worker', function (): void {
    encolar(rescate('preparando_vista_previa_gratis'), 'g1');

    $carga = json_decode((string) DB::table('jobs')->value('payload'), true, 512, JSON_THROW_ON_ERROR);
    expect($carga['maxTries'])->toBe(0)
        ->and($carga['maxExceptions'])->toBe(1)
        ->and($carga['failOnTimeout'])->toBeTrue();
});

it('un trabajo gratis que cede dos veces ante el pago no se pierde: se ejecuta después y failed_jobs queda vacío', function (): void {
    $gratis = rescate('preparando_vista_previa_gratis');
    $pago = rescate('extrayendo');
    encolar($gratis, 'g1');
    encolar($pago, 'p1');

    trabajar('rescate-gratis');            // cede por primera vez
    $this->travel(6)->seconds();
    trabajar('rescate-gratis');            // cede por segunda vez
    $this->travel(6)->seconds();

    expect(Cache::get('orden', []))->toBe([])
        ->and(DB::table('failed_jobs')->count())->toBe(0)
        ->and(DB::table('jobs')->where('queue', 'rescate-gratis')->count())->toBe(1);

    trabajar('rescate-pago');
    trabajar('rescate-gratis');

    expect(Cache::get('orden'))->toBe(['p1', 'g1'])
        ->and(DB::table('failed_jobs')->count())->toBe(0)
        ->and(DB::table('jobs')->count())->toBe(0);
});
```
La aserción `['p1', 'g2', 'g3', 'g1']` del test `§16.5` **no se cambia**.

**Paso 2 (rojo).** Sin tocar todavía `src/`:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 3 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact tests/Feature/ColasTest.php'
```
Salida esperada: fallan tres tests (el `§16.5`, que pierde `g1`, y los dos nuevos). Esta es la marca roja que le faltaba a la Tarea 3.

**Paso 3.** En `src/Colas/TrabajoDeRescate.php`, dentro del trait y justo después de la propiedad `$rescateId`, agrega exactamente:
```php
    /** @var int Las excepciones reales que el trabajo tolera antes de ir a `failed_jobs`. */
    public int $maxExceptions = 1;

    /** @var bool Un trabajo que agota su tiempo falla: no vuelve a la cola para siempre. */
    public bool $failOnTimeout = true;

    /**
     * Sin tope de intentos: soltarse para ceder ante el pago cuenta como intento,
     * y con el tope por omisión del worker el trabajo gratis iría a `failed_jobs`
     * sin ejecutarse. El tope real lo ponen `$maxExceptions` y `$failOnTimeout`.
     */
    public function tries(): int
    {
        return 0;
    }
```
Va como **método** `tries()` y no como propiedad `$tries`: `Queue::getJobTries` (`Queue.php:238-247`) usa el método cuando existe. No agregues `retryUntil`.

**Paso 4 (verde).** La orden completa de la Tarea 3, con esta cadena exacta:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 3 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && cd ../.. && node --test schemas/test/rescate.test.mjs'
```
Salida esperada: Pest sin `failed`, `[OK] No errors`, `# fail 0`, código 0.

Si el test del payload falla porque una clave no existe en el payload de la versión instalada, lee `vendor/laravel/framework/src/Illuminate/Queue/Queue.php` método `createObjectPayload` y usa el nombre de clave que aparezca ahí. La aserción (0, 1, true) no cambia. Anótalo en `reporte.md`.

**Paso 5.** Edita `.superpowers/minimax/rescate-contrato-b/reporte.md` (no se commitea si está ignorado):
- Reemplaza la frase «Con la corrección el orden exacto del plan (p1, g2, g3, g1) se cumple sin relajarlo» por: «El orden exacto del plan solo se cumplía porque el test pasaba `--tries 0`, que el plan no traía. Corregido en la ronda 3: `trabajar()` vuelve a ser el del plan y el trait `TrabajoDeRescate` declara `tries() = 0`, `maxExceptions = 1` y `failOnTimeout = true`.»
- Reemplaza la línea «no se registró una marca `--rojo` para la Tarea 3…» por: «T3: la marca `--rojo` se registró en la ronda 3 con `ColasTest.php`.»

**Paso 6.** `git commit --only -- packages/hefesto-rescate -m "fix(rescate): el trabajo gratis que cede ante el pago no gasta intentos ni depende de los flags del worker"`

Criterios de aceptación (los de la Tarea 3 no cambian):
- Lo gratis nunca empieza mientras haya pago en cola.
- `GET /cola` no filtra datos ajenos.
- Cada acción de César queda en `rescate_acciones_cesar`.
- **Nuevo:** un trabajo gratis que cede cualquier número de veces termina ejecutándose con el worker por omisión (sin `--tries`), y `failed_jobs` queda vacío.
- **Nuevo:** `ColasTest::trabajar()` es idéntico al del plan original, sin `--tries`.

---

## Tarea 4: CI del paquete y manifiesto de la app host de la isla `rescate`

**Estado: CUMPLIDA en `5494d021`. No se toca nada.**

Lo que existe: tres pasos en `.github/workflows/ci.yml` con `working-directory: packages/hefesto-rescate`, `host/scaffold.json`, `tests/Feature/CiDelPaqueteTest.php` y `schemas/test/rescate-host.test.mjs`.

Criterios de aceptación (sin cambios):
- Los pasos de `hefesto-php` quedan intactos.
- No se usa el vendor de la raíz.
- El manifiesto valida contra `presets/esquema.json`.

Su verificación se repite en la Tarea 6.

---

## Tarea 5: Panel Filament mínimo para César

**Estado: CUMPLIDA en `2f3e2ca0`. No se reescribe. Solo se ejecuta la subsección 5.1.**

Lo que ya existe (no tocar):
- `RescatePlugin` (policy registrada en `register()`, desviación aceptada), `RescatePolicy`, `RescateResource`, `ListRescates` y `VerRescate`.
- `tests/Panel/PanelTestCase.php`, `PanelDePrueba.php`, `UsuarioDePrueba.php`, `ProveedorLocal.php` y `tests/Panel/PanelTest.php` con sus seis tests.
- `parada-ui.md`.

La **parada obligatoria** sigue vigente: el plugin no se registra en ninguna app host ni panel real. Las capturas las toma el arquitecto.

### 5.1 Corrección: un rechazo de la máquina avisa con el texto fijo en vez de dar 500

Archivos a modificar: `tests/Panel/PanelTest.php` y `src/Panel/Paginas/VerRescate.php`. Ningún otro.

**Paso 1.** En `tests/Panel/PanelTest.php`, agrega estos dos `use` junto a los demás, en el mismo cambio:
```php
use Filament\Notifications\Notification;
use Hefesto\Rescate\Modelos\AccionDeCesar;
```
Agrega este test **al final del archivo**:
```php
it('si la máquina rechaza la acción, la ficha avisa con el texto fijo y no revienta', function (): void {
    entrar(true);
    // Bloqueado sin una etapa a la que volver: la acción se ve (el estado es bloqueado) y la máquina la rechaza.
    $r = rescate('bloqueado', ['estado_previo' => 'plan_listo', 'codigo_bloqueo' => 'api_no_responde']);

    Livewire::test(VerRescate::class, ['record' => $r->getKey()])
        ->assertActionVisible('resolver_bloqueo')
        ->callAction('resolver_bloqueo');

    Notification::assertNotified('No se pudo aplicar la acción');
    expect($r->fresh()->estado)->toBe('bloqueado')
        ->and(AccionDeCesar::query()->where('rescate_id', $r->id)->count())->toBe(0);
});
```

**Paso 2 (rojo).**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 5 --rojo 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact tests/Panel/PanelTest.php'
```
Salida esperada: falla **solo** el test nuevo, con `Hefesto\Rescate\Maquina\TransicionNoPermitida` sin atrapar.

**Paso 3.** En `src/Panel/Paginas/VerRescate.php`, dos cambios y nada más:
- Línea 17: reemplaza `use Hefesto\StateMachine\TransitionDenied;` por `use Hefesto\Rescate\Maquina\TransicionNoPermitida;`.
- Línea 144: reemplaza `} catch (TransitionDenied|\InvalidArgumentException) {` por `} catch (TransicionNoPermitida|\InvalidArgumentException) {`.

**Paso 4 (verde).** La orden completa de la Tarea 5, con esta cadena exacta:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 5 'cd packages/hefesto-rescate && composer install --no-interaction --no-progress --prefer-dist && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && test -s /home/cesar/ai-worktrees/hefesto-rescate-contrato/.superpowers/minimax/rescate-contrato-b/parada-ui.md'
```
Salida esperada: Pest sin `failed`, `[OK] No errors`, código 0.

**Paso 5.** `git commit --only -- packages/hefesto-rescate -m "fix(rescate): la ficha de César avisa cuando la máquina rechaza la acción en vez de dar error 500"`

Criterios de aceptación (los de la Tarea 5 no cambian):
- Policy presente. Sin la habilidad no se ve ni en el menú.
- Solo lectura más las acciones T4.
- El outbox se muestra sin `datos`.
- WCAG: los estados se leen por texto, las acciones tienen etiqueta y el modal es el de Filament.
- **Nuevo:** cuando la máquina rechaza una acción, la ficha muestra «No se pudo aplicar la acción», no lanza y no escribe en `rescate_acciones_cesar`.

---

## Tarea 6: Verificación final sobre el último commit

El revisor exige que **todas** las verificaciones estén en verde sobre el último commit. Se corren **una tras otra, nunca en paralelo**, con estas cadenas exactas y en este orden.

**Paso 1 (Pint primero, porque puede generar un commit):**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'cd packages/hefesto-rescate && vendor/bin/pint && vendor/bin/pint --test'
```
Si Pint cambió archivos: `git commit --only -- packages/hefesto-rescate -m "style(rescate): pint"`.

**Paso 2 (las cinco tareas, de nuevo, sobre ese commit):**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 1 'rm -rf packages/hefesto-rescate/build/eventos-emitidos && cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && cd ../.. && node --test schemas/test/rescate-eventos-emitidos.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 2 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && cd ../.. && node --test schemas/test/rescate.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 3 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && cd ../.. && node --test schemas/test/rescate.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 4 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact tests/Feature/CiDelPaqueteTest.php && cd ../.. && node --test schemas/test/rescate-host.test.mjs && python3 -c "import yaml,sys; yaml.safe_load(open(\".github/workflows/ci.yml\"))" && git diff --stat -- .github/workflows/ci.yml'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b 5 'cd packages/hefesto-rescate && composer install --no-interaction --no-progress --prefer-dist && php -d memory_limit=1G vendor/bin/pest --compact && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress && test -s /home/cesar/ai-worktrees/hefesto-rescate-contrato/.superpowers/minimax/rescate-contrato-b/parada-ui.md'
```

**Paso 3 (el resto de `final`):**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'cd packages/hefesto-rescate && vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'cd packages/hefesto-rescate && php -d memory_limit=1G vendor/bin/pest --compact'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'npm ci --prefix schemas --ignore-scripts --no-audit --no-fund >/dev/null && node --test schemas/test/*.test.mjs'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'for d in src tests config routes database resources host; do gitleaks dir --redact --no-banner packages/hefesto-rescate/$d || exit 1; done && gitleaks dir --redact --no-banner schemas/rescate'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-contrato-b final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada:
- Pint sin cambios pendientes.
- PHPStan: `[OK] No errors`.
- Pest: sin `failed` y **al menos 438 tests** (428 + 1 + 6 + 2 + 1).
- Node: `# fail 0`.
- gitleaks: `no leaks found`.
- Escáneres con salida 0. Una salida 1 es un hallazgo alto: se corrige, no se ignora.

Criterios de aceptación:
- Todo en verde y registrado después del último commit.
- Las tareas 1, 2, 3 y 5 tienen marca `rojo=1` de esta ronda.
- Si una verificación obliga a corregir código, se commitea y se repiten **todas** las órdenes de esta tarea desde el Paso 1.

---

## Reglas para el constructor

- **TDD por subsección:** test → rojo con `--rojo` → cambio mínimo → verde → commit local con `git commit --only -- <rutas>`. Sin push y sin ninguna atribución a una IA.
- Los fragmentos de este plan se pegan **tal cual**. Si un test del plan falla después de aplicar el fragmento de código, no cambies la aserción: deja el detalle en `bloqueo.md`.
- Las verificaciones van en serie. Las cadenas de comando son literales: un espacio distinto es otro par para la compuerta.
- Ya corres dentro de `carga-segura`: no la anides. Nada en `/tmp`; los tests usan `packages/hefesto-rescate/build/`.
- **No** se edita: `packages/hefesto-php`, el `composer.json` ni el `phpstan.neon` de la raíz, `tests/Generador/*`, ningún workflow, `HasDeclarativeStateMachine`, la skill del arquitecto, ni ningún archivo de `packages/hefesto-rescate` que este plan no nombre en una subsección.
- Dependencias: ninguna nueva.
- Secretos: ningún literal de llave, token ni clave. Las llaves de los tests se generan en cada test. La clave del cliente nunca entra en un log, una excepción, una cola ni un evento.
- `declare(strict_types=1);`, clases `final`, PHPStan nivel 8 sin baseline ni `@phpstan-ignore`. Toda regex con anclas lleva `D`.
- Octane: ningún estado por petición en estáticos.
- Antes de cerrar cada subsección, revisa que los docblocks nuevos no tengan ideogramas CJK.
- UI: no se cambia ninguna vista. La parada de la Tarea 5 sigue vigente.

## Cambios al plan

- **Ningún criterio de aceptación existente cambia.** Solo se agregan los marcados «Nuevo» en las Tareas 1, 2, 3 y 5.
- **Formato:** las Tareas 1 a 5 ya no repiten sus tests completos ni la lista de archivos. Están en el repo en `6e655b93` y quedan congeladas. Solo se escriben completos los tests nuevos.
- **Desviaciones aceptadas por la revisión 2** quedan incorporadas, para que plan y código coincidan: PSL de prueba corregida, `BaseDeDatosOdoo`, policy en `register()`, `rescate_dominios`, el test Node condicionado a `vendor` y `Filesystem::deleteDirectory`.
- **Ítem 2, test distinto al que propuso el revisor.** El revisor pedía mover el rescate por fuera y luego llamar a `callAction('resolver_bloqueo')`. Por lectura del código, en la petición siguiente Livewire relee el registro, la acción queda oculta (`VerRescate.php:72`) y Filament no la ejecuta, así que ese test pasaría igual antes y después del arreglo. No lo ejecuté. Lo reemplazo por un rescate `bloqueado` con `estado_previo = 'plan_listo'`, donde la acción es visible y la máquina la rechaza. Por eso la bitácora queda con cero filas y no con una.
- **Ítem 3, se agrega una condición.** Además de las tres que pidió el revisor, el resultado se descarta si `credencial_cifrada` cambió durante la validación. `credencialEntregada` (`Despachador.php:587-622`) admite una segunda entrega en `esperando_credencial`, y sin esa condición se marcaría como validada una clave que nadie validó.
- **Ítem 4, test más fuerte.** El revisor dijo que la carrera no se puede simular en SQLite y propuso insertar el nonce a mano antes. Eso lo ataja el `exists()` y no llega al `catch` nuevo. El test del plan inserta el nonce con `DB::listen` justo después del `SELECT`, y así sí falla antes del arreglo.
- **Ítem 1, tres precisiones sobre lo que pidió el revisor.**
  - `tries` va como método `tries()` y no como propiedad, porque es lo que `Queue::getJobTries` lee sin ambigüedad con el valor 0.
  - Se agrega `failOnTimeout = true`, porque con intentos ilimitados un trabajo que siempre agota su tiempo volvería a la cola para siempre.
  - Se agrega un test del payload que fija los tres valores.
- **Nota no bloqueante incorporada:** el 503 de `llave-credenciales`, con su test, en la subsección 2.1.
- **Tarea 6:** ahora repite también las verificaciones de las Tareas 1 a 5 después del último commit, y Pint va primero.

## Fuera de alcance

- **Integración del panel en la app host** (registrar el plugin, el permiso Shield en `RolesSeeder`, el test de menú de la host), la generación real de la isla con `scaffold new --desde=packages/hefesto-rescate/host/scaffold.json` y su despliegue: solo con el visto bueno de César sobre las capturas, en un plan aparte.
- **Carril 2** (`packages/hefesto-red-segura`): las implementaciones reales de `PuertaDeRed` y `DominioRegistrable`, la reverificación del TXT y nftables.
- **Carril 4**: guardar respuestas de preguntas, `csv_entregado`, los hashes de WP, el borrado a los 30 días y la purga.
- **Carril 5**: `CostGuard` y la reutilización.
- **Carril 6**: `registrar_corte_listo`, `confirmar_reversion`, el borrado de la clave antes de `corte_verificado`, la vitrina y el borrado verificado del gratis.
- En la app host: `HEFESTO_RESCATE_NONCE_STORE=redis`, el store `redis` y la configuración de Horizon (supervisor de pago y supervisor gratis de un proceso).
- Bitácora HMAC encadenada de §9.4.
- Pruebas bajo carga real en Postgres (`FOR UPDATE`, carrera de nonces) y el UPDATE X → X en MariaDB: SQLite no las reproduce. Quedan pendientes para la isla y se informan en `reporte.md`.
- Un tope de tiempo (`retryUntil`) para los trabajos gratis que ceden: hoy esperan mientras haya pago en cola. Si César quiere un máximo de espera, va en un plan aparte.
- Cualquier cambio en `CedeAnteElPago`, `AccionesDeCesar`, `Custodia`, `MaquinaRescate`, `Despachador`, schemas, fixtures, migraciones o `ci.yml`.

PLAN_LISTO
