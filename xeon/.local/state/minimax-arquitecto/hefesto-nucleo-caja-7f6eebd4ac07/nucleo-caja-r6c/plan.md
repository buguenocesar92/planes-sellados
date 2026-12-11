## Datos de cliente: no

# nucleo-caja-r6c: el destino de un cobro importado o de un reembolso se revalida bajo el tenant, el lote no se borra y los tests de fiado cuentan las llamadas

## Diagnóstico (léelo primero)

**Por qué r6c.** nucleo-caja-r6b corrió el 4-dic entre las 03:28 y las 03:34.
- El rojo de la Tarea 1 salió distinto de 0, pero 2 de sus casos («anular un cobro de otro tenant» y «esperado e ingresosDeSesion no aceptan una sesión de otro tenant») fallaban por `CajaDesconocida` y no por el defecto. El plan abría la caja `'caja-b'` en el tenant B, y `RegistroDeCajasDePrueba` solo conoce `caja-1` y `caja-2` (`tests/Generador/Modulos/Caja/Fixtures/RegistroDeCajasDePrueba.php:11`).
- El verde, con la implementación de Codex, falló por esos mismos 2 casos; los otros 7 pasaron.
- Codex se quedó sin cuota en la corrección, y no se commiteó nada.

r6c abre `'caja-2'` en el tenant B y rehace toda la evidencia desde cero. Nada más cambia. El trabajo sin commitear de r6b quedó guardado en `~/ai-worktrees/_planes/apartado-caja-r6b/`, como referencia: el constructor lo vuelve a escribir.


**Por qué r6b.** Es el mismo carril que nucleo-caja-r6, que no llegó a commitear nada:
- El script de construcción del arquitecto (opción B) murió por un timeout mientras el rojo de la Tarea 1 esperaba turno en `carga-segura`, y al morir cerró el pipe de salida. `verificar.sh` murió por SIGPIPE antes de escribir el `fin`, y dejó un bloque abierto en `verificacion.txt` de r6. `verificar.sh` exige rehacer con otro slug y evidencia desde cero.
- Los rojos en el sitio de las Tareas 3 y 4 salían distinto de 0 también cuando la mutación no se aplicaba (por ejemplo, si pint cambió la forma de la línea), o cuando el archivo tenía cambios sin commitear. Era un rojo vacío, sin correr Pest. En r6b, esos dos casos salen con 0, así que `verificar.sh --rojo` los rechaza. El mismo error apareció en nucleo-comun-r8: pint normalizó `new ClassLoader()` a `new ClassLoader;`.
- El resto del plan, incluidas las respuestas a la crítica de Codex de r6, no cambia.


- La crítica post hoc de Codex (3-dic, `.superpowers/minimax/nucleo-caja-r4/critica-codex.txt`) encontró defectos en lo que ya está construido (`0af1383e`). El arquitecto los verificó leyendo el código.
- **IDOR de escritura (prioridad, dev-8e).** `Caja::importarCobro` (`presets/modulos/caja/src/Caja.php:492-549`) revalida el lote (`lotePersistido`, `:870-880`), pero **no el destino**.
  - Usa `$destino->getMorphClass()` y `$destino->getKey()` tal como llegan (`:511-512`, `:521-522`).
  - Un `Cobrable` cargado bajo el tenant B se importa sin error bajo el tenant A. Queda un `Cobro` del tenant A que apunta al documento de B.
  - `Caja::reembolsar` (`:315-345`) tampoco recarga el destino: usa `$s->destino` para `admiteCobro`, `pagadoNeto` y `sesionDelCobro`. Combinado con lo anterior, A puede importar un abono contra el documento de B y después reembolsarlo en efectivo desde una caja de A.
  - `cobrar` sí revalida: `$s->destino->newQuery()->lockForUpdate()->findOrFail(...)` en `:221`, y `newQuery()` aplica el scope de tenant.
- **Causante huérfano.** `LoteDeImportacion` (`presets/modulos/caja/src/Models/LoteDeImportacion.php`) se puede borrar con `delete()`. Si se borra, `activity_log.causer_id` de sus cobros apunta a nada.
- **Test débil.** `CuentaCorrienteFalsa::cargar` (`tests/Generador/Modulos/Caja/Fixtures/CuentaCorrienteFalsa.php:31-42`) descarta los duplicados por origen. Los casos de r4 «el reintento… no vuelve a cobrar ni a cargar» y «la misma clave con otro payload…» (`CreditoClienteTest.php:113-133`) pasarían aunque `cargar` se llamara dos veces.
- **Hueco de cobertura.** Ningún test prueba `crearLote` sin actor (`Caja.php:465-482`).
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Crítica para sellar: Codex, 4-dic (agy sin sesión, 4-dic)

Brain autorizó el 4-dic, mientras agy siga sin sesión, Copilot sin respuesta y DeepSeek con 402, sellar con una crítica de Codex registrada y `ARQ_CRITICA_PLAN=0`. La salida completa de la crítica de r6 está en `../nucleo-caja-r6/critica-codex.txt`. La de r6b va en `critica-codex.txt`, junto a este plan, con su veredicto literal en el anexo del final. Las 10 objeciones quedan así:

1. **`MetodosRevalidanModelosTest.php` fuera de la lista de archivos.** Corregida: está en la lista.
2. **El test de arquitectura no carga `Caja`.** Corregida: lleva `beforeEach(fn () => Arranque::registrarAutoload());` (`tests/Generador/Modulos/Caja/Arranque.php:35`).
3. **El test de arquitectura acepta revalidaciones inútiles; `cobrar` sigue usando `$s->destino` después de la consulta.** Corregida:
   - un parámetro modelo se acepta solo si se **reasigna** con su versión persistida: `$x = $this->…Persistido($x…)`;
   - en una solicitud con destino, `$s->destino` puede aparecer **una sola vez** en el cuerpo, en la línea que lo revalida;
   - se quitó la alternativa `newQuery()`, que dejaba pasar una consulta muerta;
   - los tipos unión e intersección se recorren.

   Por eso `cobrar` pasa también a `destinoPersistido`, igual que `reembolsar`: valida medios y `admiteCobro` sobre la fila persistida, y el destino de otro tenant falla con la misma `LogicException` en vez de `ModelNotFoundException`. Ningún test existente espera `ModelNotFoundException`: el arquitecto lo buscó el 4-dic.
4. **El rojo de la instancia falsa podía fallar por columnas vacías.** Corregida: el falso es un `clone` del cobro real con solo `monto` cambiado.
5. **Conteo de la Tarea 2.** Corregida: el archivo termina con 11 casos (9 de la Tarea 1 y 2 de la Tarea 2; r6b sumó el del reintento).
6. **`$S` sin definir.** Corregida: las reglas duras y el paso 0 lo definen con su ruta absoluta.
7. **APP_KEY.** Corregida: cada bloque de comandos que corre Pest empieza con su `export APP_KEY=…`. El valor no queda en `verificacion.txt`, porque `verificar.sh` registra el comando, no el entorno.
8. **Borrado masivo o silencioso del lote.** Respondida sin cambio de código: `deleting` no cubre `query()->delete()` ni `deleteQuietly()`. «Fuera de alcance» ahora dice explícitamente que la invariante «el lote no se borra» **no queda cerrada** hasta `comun-tenant-update-masivo`.
9. **Carrera de sobre-reembolso.** Mitigada: `reembolsar` y `cobrar` vuelven a leer el destino con `lockForUpdate` dentro de la transacción idempotente, antes de calcular `pagadoNeto` o `saldoPendiente`. En MariaDB y Postgres esa lectura bloqueante serializa dos reembolsos del mismo destino. La prueba concurrente necesita una base real y va en `nucleo-caja-r7`, que ya la tenía en su alcance; SQLite no la puede reproducir.
10. **Modelo falsificado del mismo tenant.** Corregida: un caso nuevo pasa a `esperado` un `clone` de la sesión propia con otra `apertura` y exige la apertura persistida.

## Crítica de r6b: Codex, 4-dic (agy sin sesión, 4-dic)

La salida completa está en `critica-codex.txt`, junto a este plan, y su veredicto literal en el anexo del final. Las 9 objeciones quedan así:

1. **El lote se puede borrar de forma masiva o silenciosa.** Se acota el objetivo. La Tarea 2 se llama ahora «el lote no se borra por `delete()` de instancia», y «Fuera de alcance» dice que la invariante completa la cierra `comun-tenant-update-masivo`.
2. **`Cobrable` no exige el scope de tenant.** Corregida con una guarda. Hoy la única implementación es `tests/Generador/Modulos/Caja/Fixtures/CobrableDePrueba.php`, y usa `PerteneceATenant`; el arquitecto lo comprobó el 4-dic. La Tarea 4 suma un caso de arquitectura: toda clase de `presets/modulos` o de `tests/Generador/Modulos` que implemente `Cobrable` usa `PerteneceATenant`, y tiene que existir al menos una.
3. **Semántica de idempotencia.** Se decide **fallar cerrado**: el reintento de una operación cuyo destino ya no es visible bajo el tenant lanza la `LogicException` y no devuelve el resultado guardado, porque devolverlo expondría un destino que el tenant ya no ve. Es la misma posición que ya tiene `lotePersistido` en `importarCobro`, fuera de `idempotente` desde r4. Un caso nuevo de la Tarea 1 lo prueba.
4. **«No escribe nada» sin comprobar todos los efectos.** Corregida: los casos de reembolsar, cobrar y anular contra otro tenant comparan también `activity_log` y `com_solicitudes` antes y después.
5. **El test de arquitectura acepta una revalidación inútil.** Respondida: la regla textual es la barrera barata. La conducta la prueban los casos de instancias falsificadas (anular con un `clone` de otro monto, esperado con un `clone` de otra apertura) y los de otro tenant: si un helper no aplica el scope o el resultado no se usa, fallan ellos.
6. **El paso 0 no ve archivos sin seguimiento.** Corregida: usa `test -z "$(git status --short)"`.
7. **`$S` en bloques separados.** Corregida: cada bloque de comandos empieza con `S=…`. Los ejecuta un script del arquitecto que exporta `S`.
8. **El verde de la Tarea 2 sin `--fail-on-incomplete`.** No aplica: el comando ya lo lleva.
9. **Datos contaminados por el IDOR.** No aplica: el módulo de caja vive solo en `feature/nucleo-caja`, sin PR ni release (ni en develop ni en main), así que ningún proyecto generado tiene filas históricas. No hay nada que sanear.

## Crítica de r6c: Codex, 4-dic (agy sin sesión, 4-dic)

La salida completa está en `critica-codex.txt`, junto a este plan, y su veredicto literal en el anexo del final. Las 4 objeciones quedan así:

1. **La guarda de `Cobrable` no mira `app/` ni `packages/`, ni los proyectos generados.** Corregida de dos formas:
   - el caso de arquitectura de la Tarea 4 recorre también `app/` y `packages/`;
   - `destinoPersistido` exige en tiempo de ejecución que la clase del destino use `PerteneceATenant` y, si no, falla cerrado con `LogicException('El destino del cobro no aplica el scope de tenant')` **antes** de consultar. Así queda cubierto también un vertical de un proyecto generado. Un caso nuevo de la Tarea 1 lo prueba con una clase anónima sin el trait.
2. **Nada prueba que `cobrar` y `reembolsar` usen el destino persistido después de revalidarlo**, porque los casos de otro tenant fallan antes. Corregida con dos casos de la Tarea 1 con un `clone` del destino propio:
   - `cobrar` con el destino persistido en `estado='anulado'` y el clon en `abierto`: tiene que lanzar `CobroNoAdmitido` y no escribir;
   - `reembolsar` con el destino persistido que solo admite `transferencia` y el clon con `medios=null`: un reembolso en efectivo tiene que lanzar `MedioNoPermitido` y no escribir.
3. **«El lote no se borra» queda incompleta.** Ya estaba acotada en r6b (título de la Tarea 2 y «Fuera de alcance»). Se suma una **condición de entrega**: `feature/nucleo-caja` no se fusiona a develop antes de que `comun-tenant-update-masivo` esté en develop.
4. **Pint no corre, y los rojos se validan solo por el código de salida.**
   - Pint: no aplica. El fallo del phar es del sandbox de solo lectura del crítico, que no puede descomprimir en temporales. El arquitecto corrió `./vendor/bin/pint --version` en este worktree el 4-dic, fuera del sandbox: `Pint 1.30.5`, rc=0. Las líneas de pint las corre el script del arquitecto, no Codex.
   - Rojos: corregida. Los cuatro rojos guardan la salida de Pest en un temporal, la muestran, le quitan los colores ANSI y salen distinto de 0 **solo** si el conteo de `Tests:` es el esperado, sin `passed` ni `warning` cuando todos deben fallar, y aparecen los mensajes del defecto. Si no, imprimen `el rojo no falla por el defecto esperado` y salen con 0, así que `verificar.sh --rojo` lo rechaza. La comprobación de la Tarea 1 se probó el 4-dic contra la salida real del rojo de r6b: rechaza esa salida (fallaba por `CajaDesconocida`) y acepta la misma salida sin esos dos casos.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es un método privado de revalidación, igual que `lotePersistido`, más un hook `deleting` en un modelo.

## Reglas duras para el constructor (zona sensible: construye Codex con `codex exec -s workspace-write`, no MiniMax; revisa Gemini, porque Copilot comparte proveedor con Codex)

- Tocas solo:
  - `presets/modulos/caja/src/Caja.php`;
  - `presets/modulos/caja/src/Models/LoteDeImportacion.php`;
  - `tests/Generador/Modulos/Caja/Fixtures/CuentaCorrienteFalsa.php`;
  - `tests/Generador/Modulos/Caja/CreditoClienteTest.php`, solo en los dos casos nombrados;
  - el archivo nuevo `tests/Generador/Modulos/Caja/DestinoYLoteTest.php`;
  - el archivo nuevo `tests/Generador/Modulos/Caja/MetodosRevalidanModelosTest.php`.
- Antes de todo: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Cada bloque de comandos con Pest empieza con `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`: una clave nueva por bloque, solo en el entorno. No crees ni leas `.env`. PHPStan corre con `env -u APP_KEY`.
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- `verificacion.txt` y su espejo **solo se anexan**: nunca se borran, se mueven ni se regeneran. Si un comando no da el resultado esperado (también si lo transcribiste mal), escribe bloqueo.md con la salida y PARA.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. El pre-commit del repo (`.githooks/pre-commit`: gitleaks, pint y PHPStan sobre lo staged, sin Docker) corre. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
test -f "$S/verificar.sh" || { echo "falta $S/verificar.sh"; exit 2; }
bash $S/verificar.sh nucleo-caja-r6c 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -z "$(git status --short)"'
```

Tiene que salir con 0. Si sale con otro código, escribe bloqueo.md y PARA. No configures `core.hooksPath` por tu cuenta. El arquitecto comprobó el 3-dic que este worktree devuelve `.githooks`.

## Tarea 1: el destino se revalida bajo el tenant al importar y al reembolsar

Archivo nuevo `tests/Generador/Modulos/Caja/DestinoYLoteTest.php`, con `declare(strict_types=1);`. Usa los mismos `use` y el mismo `beforeEach` que `ImportacionConCausanteTest.php`:
- `Arranque::preparar()`;
- `Comun::conTenant('A')`;
- `Arranque::conUsuario()`.

Agrega estos `use`:
- `Hefesto\Modulos\Caja\Solicitudes\SolicitudDeReembolso`;
- `Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro`;
- `Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado`.

No declares funciones globales: `cobro()`, `efectivo()`, `fiado()` e `importarDePrueba()` ya existen en otros archivos.

```php
it('importar con un destino de otro tenant falla cerrado y no escribe nada (IDOR)', function () {
    Comun::conTenant('B');
    $deB = CobrableDePrueba::create(['total' => 9000]);
    Comun::conTenant('A');
    $lote = app(Caja::class)->crearLote('csv');
    $antes = DB::table('activity_log')->where('description', 'caja.importar')->count();

    expect(fn () => app(Caja::class)->importarCobro($lote, $deB, TipoCobro::Abono, Dinero::clp(7000), Medio::Desconocido,
        null, Naturaleza::Ingreso, now()->subYear(), 'imp-destino-b'))
        ->toThrow(LogicException::class, 'El destino del cobro no existe');
    expect(DB::table('caj_cobros')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('description', 'caja.importar')->count())->toBe($antes)
        ->and(DB::table('com_solicitudes')->where('clave', 'like', '%imp-destino-b%')->count())->toBe(0);
});

it('importar con un destino que no existe falla con el mismo mensaje', function () {
    $lote = app(Caja::class)->crearLote('csv');
    $fantasma = new CobrableDePrueba(['total' => 9000]);

    expect(fn () => app(Caja::class)->importarCobro($lote, $fantasma, TipoCobro::Abono, Dinero::clp(7000), Medio::Desconocido,
        null, Naturaleza::Ingreso, now()->subYear(), 'imp-fantasma'))
        ->toThrow(LogicException::class, 'El destino del cobro no existe');
    expect(DB::table('caj_cobros')->count())->toBe(0);
});

it('reembolsar contra un destino de otro tenant falla cerrado y no escribe nada', function () {
    Comun::conTenant('B');
    $deB = CobrableDePrueba::create(['total' => 9000]);
    Comun::conTenant('A');
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');

    $log = DB::table('activity_log')->count();
    $solicitudes = DB::table('com_solicitudes')->count();

    expect(fn () => $caja->reembolsar(new SolicitudDeReembolso(
        destino: $deB, monto: Dinero::clp(100), medio: Medio::Efectivo, referencia: null,
        motivo: 'prueba', claveIdempotencia: 'reemb-b', caja: 'caja-1',
    )))->toThrow(LogicException::class, 'El destino del cobro no existe');
    expect(DB::table('caj_cobros')->count())->toBe(0)
        ->and(DB::table('activity_log')->count())->toBe($log)
        ->and(DB::table('com_solicitudes')->count())->toBe($solicitudes)
        ->and($caja->esperado($caja->sesionAbierta('caja-1'))->clp)->toBe(0);
});

it('cobrar con un destino de otro tenant falla cerrado con el mismo mensaje', function () {
    Comun::conTenant('B');
    $deB = CobrableDePrueba::create(['total' => 9000]);
    Comun::conTenant('A');
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');

    $log = DB::table('activity_log')->count();
    $solicitudes = DB::table('com_solicitudes')->count();

    expect(fn () => $caja->cobrar(new SolicitudDeCobro(destino: $deB, monto: Dinero::clp(100),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(100))], claveIdempotencia: 'cob-b', caja: 'caja-1')))
        ->toThrow(LogicException::class, 'El destino del cobro no existe');
    expect(DB::table('caj_cobros')->count())->toBe(0)
        ->and(DB::table('activity_log')->count())->toBe($log)
        ->and(DB::table('com_solicitudes')->count())->toBe($solicitudes);
});

it('el reintento de un cobro cuyo destino ya no existe falla cerrado y no devuelve el resultado guardado', function () {
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $destino = CobrableDePrueba::create(['total' => 500]);
    $s = new SolicitudDeCobro(destino: $destino, monto: Dinero::clp(500),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(500))], claveIdempotencia: 'reintento-sin-destino', caja: 'caja-1');
    $caja->cobrar($s);
    $destino->delete();

    expect(fn () => $caja->cobrar($s))->toThrow(LogicException::class, 'El destino del cobro no existe');
    expect(DB::table('caj_cobros')->count())->toBe(1);
});

it('cobrar usa el destino persistido, no el estado de la instancia recibida', function () {
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $real = CobrableDePrueba::create(['total' => 500, 'estado' => 'anulado']);
    $falso = (clone $real)->forceFill(['estado' => 'abierto']);
    $log = DB::table('activity_log')->count();

    expect(fn () => $caja->cobrar(new SolicitudDeCobro(destino: $falso, monto: Dinero::clp(100),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(100))], claveIdempotencia: 'cob-falso', caja: 'caja-1')))
        ->toThrow(CobroNoAdmitido::class);
    expect(DB::table('caj_cobros')->count())->toBe(0)
        ->and(DB::table('activity_log')->count())->toBe($log);
});

it('reembolsar usa el destino persistido, no los medios de la instancia recibida', function () {
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $real = CobrableDePrueba::create(['total' => 500, 'medios' => ['transferencia']]);
    $caja->cobrar(new SolicitudDeCobro(destino: $real, monto: Dinero::clp(500),
        pagos: [new PagoSolicitado(Medio::Transferencia, Dinero::clp(500), 'ref-1')], claveIdempotencia: 'cob-transf', caja: 'caja-1'));
    $falso = (clone $real)->forceFill(['medios' => null]);

    expect(fn () => $caja->reembolsar(new SolicitudDeReembolso(
        destino: $falso, monto: Dinero::clp(100), medio: Medio::Efectivo, referencia: null,
        motivo: 'prueba', claveIdempotencia: 'reemb-falso', caja: 'caja-1',
    )))->toThrow(MedioNoPermitido::class);
    expect(DB::table('caj_cobros')->count())->toBe(1)
        ->and($caja->esperado($caja->sesionAbierta('caja-1'))->clp)->toBe(0);
});

it('cobrar con un destino sin PerteneceATenant falla cerrado: su newQuery no aplicaría el scope', function () {
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $sinTenant = new class(['id' => 'sin-tenant', 'total' => 100]) extends Model implements Cobrable
    {
        protected $table = 'caj_pruebas_cobrables';

        protected $guarded = [];

        public function saldoPendiente(Naturaleza $naturaleza): Dinero
        {
            return Dinero::clp(100);
        }

        public function admiteCobro(TipoCobro $tipo, Naturaleza $naturaleza): bool
        {
            return true;
        }

        /** @return list<Medio> */
        public function mediosPermitidos(): array
        {
            return [Medio::Efectivo];
        }
    };

    expect(fn () => $caja->cobrar(new SolicitudDeCobro(destino: $sinTenant, monto: Dinero::clp(100),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(100))], claveIdempotencia: 'cob-sin-tenant', caja: 'caja-1')))
        ->toThrow(LogicException::class, 'El destino del cobro no aplica el scope de tenant');
    expect(DB::table('caj_cobros')->count())->toBe(0);
});
```

Estos tres casos suman los `use` de `Hefesto\Modulos\Caja\Contratos\Cobrable`, `Hefesto\Modulos\Caja\Excepciones\CobroNoAdmitido`, `Hefesto\Modulos\Caja\Excepciones\MedioNoPermitido` e `Illuminate\Database\Eloquent\Model`, si no están. La clase anónima no usa `PerteneceATenant` a propósito; el caso de arquitectura de la Tarea 4 no la ve, porque busca `class Nombre … implements`.

**Barrido (dev-8e).** El arquitecto revisó todos los métodos públicos de `Caja` (`Caja.php:64-561`) que reciben un modelo, un `Cobrable` o una solicitud desde afuera:

| Método | Recibe | Estado hoy | Este r6 |
|---|---|---|---|
| `cobrar` | `SolicitudDeCobro->destino` | revalida en `:221`, pero valida medios y `admiteCobro` y llama a `sesionDelCobro` con `$s->destino` | `destinoPersistido`, como `reembolsar` |
| `reembolsar` | `SolicitudDeReembolso->destino` | **no** revalida | `destinoPersistido` |
| `importarCobro` | `LoteDeImportacion`, `Cobrable` | lote sí, destino **no** | `destinoPersistido` |
| `anularCobro` | `Cobro` (`:387`) | **no** revalida: usa monto, medio, destino y cliente de la instancia recibida | `cobroPersistido`, dentro de la closure y con `lockForUpdate` |
| `esperado`, `ingresosDeSesion` | `SesionCaja` (`:146`, `:561`) | **no** revalida: usa `$sesion->id` y `$sesion->apertura` de la instancia | `sesionPersistida` |
| `pagadoNeto` | `Cobrable` (`:297`) | solo lectura, sobre `Cobro::query()` con scope | sin cambio, excepción declarada en el test de arquitectura (va en el camino caliente de `saldoPendiente`) |

En `anularCobro`, una instancia de `Cobro` de otro tenant, o una armada en memoria con el id de un cobro propio y otro `monto`, hoy produce una anulación con esos datos. Si el medio es crédito, además abona la cuenta del cliente que trae la instancia (`revertirCredito`).

`Comun` no tiene métodos públicos de dominio que reciban un modelo, solo casts y el scope: queda fuera.

Agrega a `DestinoYLoteTest.php` (más `use Hefesto\Modulos\Caja\Models\Cobro;` y `use Hefesto\Modulos\Caja\Models\SesionCaja;`):

```php
it('anular un cobro de otro tenant falla cerrado y no escribe nada', function () {
    Comun::conTenant('B');
    $cajaB = app(Caja::class);
    $cajaB->abrirSesion('caja-2', Dinero::clp(0), 'ab');
    $cobroB = $cajaB->cobrar(new SolicitudDeCobro(destino: CobrableDePrueba::create(['total' => 500]), monto: Dinero::clp(500),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(500))], claveIdempotencia: 'cb', caja: 'caja-2'))->cobros[0];
    Comun::conTenant('A');
    $antes = DB::table('caj_cobros')->count();
    $log = DB::table('activity_log')->count();
    $solicitudes = DB::table('com_solicitudes')->count();

    expect(fn () => app(Caja::class)->anularCobro($cobroB, 'prueba', 'anular-b'))
        ->toThrow(LogicException::class, 'El cobro no existe');
    expect(DB::table('caj_cobros')->count())->toBe($antes)
        ->and(DB::table('activity_log')->count())->toBe($log)
        ->and(DB::table('com_solicitudes')->count())->toBe($solicitudes);
});

it('anular usa el cobro persistido, no los datos de la instancia recibida', function () {
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $real = $caja->cobrar(new SolicitudDeCobro(destino: CobrableDePrueba::create(['total' => 500]), monto: Dinero::clp(500),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(500))], claveIdempotencia: 'c1', caja: 'caja-1'))->cobros[0];
    $falso = (clone $real)->forceFill(['monto' => Dinero::clp(99999)]);

    $anulacion = $caja->anularCobro($falso, 'prueba', 'anular-falso', 'caja-1');
    expect($anulacion->monto->clp)->toBe(500)
        ->and($caja->esperado($caja->sesionAbierta('caja-1'))->clp)->toBe(0);
});

it('esperado e ingresosDeSesion no aceptan una sesión de otro tenant', function () {
    Comun::conTenant('B');
    $sesionB = app(Caja::class)->abrirSesion('caja-2', Dinero::clp(12345), 'ab2');
    Comun::conTenant('A');

    expect(fn () => app(Caja::class)->esperado($sesionB))->toThrow(LogicException::class, 'La sesión de caja no existe')
        ->and(fn () => app(Caja::class)->ingresosDeSesion($sesionB))->toThrow(LogicException::class, 'La sesión de caja no existe');
});

it('esperado usa la apertura persistida, no la de la instancia recibida', function () {
    $caja = app(Caja::class);
    $sesion = $caja->abrirSesion('caja-1', Dinero::clp(1000), 'a1');
    $falsa = (clone $sesion)->forceFill(['apertura' => Dinero::clp(999999)]);

    expect($caja->esperado($falsa)->clp)->toBe(1000);
});
```

Implementación de lo que suma el barrido, junto a `lotePersistido`:
- **`private function cobroPersistido(Cobro $cobro, bool $bloquear = false): Cobro`**: hace `Cobro::query()->whereKey($cobro->getKey())`, con `->lockForUpdate()` si `$bloquear`, y `->first()`. Si la clave es `null` o la consulta no devuelve nada, lanza `LogicException('El cobro no existe')`. En `anularCobro`, la **primera** línea de la closure es `$cobro = $this->cobroPersistido($cobro, true);`. La entrada idempotente queda con `$cobro->id`, el id recibido.
- **`private function sesionPersistida(SesionCaja $sesion): SesionCaja`**: igual, sin bloqueo, con el mensaje `La sesión de caja no existe`. La primera línea de `esperado` y de `ingresosDeSesion` se escribe **exactamente** así, porque el rojo de la Tarea 4 la busca: `$sesion = $this->sesionPersistida($sesion);`.

Si la firma real de `abrirSesion`, `SolicitudDeReembolso` o `SolicitudDeCobro` no calza con lo escrito arriba, ajusta **solo** los argumentos con nombre y dilo en el commit. Las aserciones no cambian.

**Implementación en `Caja.php`.**
- **Método nuevo** `private function destinoPersistido(Cobrable $destino, bool $bloquear = false): Cobrable`, junto a `lotePersistido`:
  - **primero**, si `PerteneceATenant::class` (`Hefesto\Modulos\Comun\Tenancy\PerteneceATenant`) no está en `class_uses_recursive($destino)` → `LogicException('El destino del cobro no aplica el scope de tenant')`, sin consultar;
  - si la clave es `null` → `LogicException('El destino del cobro no existe')`;
  - si no, `$destino->newQuery()->whereKey($clave)`, con `->lockForUpdate()` si `$bloquear`, y `->first()`; `newQuery()` aplica el scope de tenant;
  - si el resultado es `null` o no es `Cobrable`, la misma `LogicException` con el mismo mensaje (no revela si existe en otro tenant);
  - devuelve la instancia persistida.
- **`importarCobro`:** `$destino = $this->destinoPersistido($destino);` justo después de `$lote = $this->lotePersistido($lote);` y antes de `idempotente(...)`.
- **`reembolsar`:**
  - `$destino = $this->destinoPersistido($s->destino);` justo después de `$this->exigirMotivo(...)` y de la validación del monto, antes de `exigirMediosAdmitidos`;
  - la closure recibe `$destino` por `use`, y su **primera** línea es `$destino = $this->destinoPersistido($destino, true);`, que bloquea la fila antes de `pagadoNeto`;
  - todas las lecturas de `$s->destino` del método y de la closure pasan a `$destino`: `exigirMediosAdmitidos`, `admiteCobro`, `pagadoNeto`, `sesionDelCobro`, `destino_tipo`, `destino_id` y la auditoría. `$s->destino` queda escrito una sola vez, en la primera revalidación;
  - `entradaDeReembolso($s)` queda igual, porque la clave del destino es la misma.
- **`cobrar`:** lo mismo.
  - `$destino = $this->destinoPersistido($s->destino);` antes de `exigirMediosAdmitidos`.
  - La primera línea de la closure es `$destino = $this->destinoPersistido($destino, true);`, que reemplaza a la línea `:221` (`newQuery()->lockForUpdate()->findOrFail`).
  - El `instanceof Cobrable` que la sigue se va, porque `destinoPersistido` ya lo exige.
  - `admiteCobro`, `saldoPendiente`, `sesionDelCobro`, `destino_tipo`, `destino_id` y la auditoría usan `$destino`.
  - `entradaDeCobro($s)` queda igual.

Verificación. Primero escribe los tests y corre el rojo, **antes** de tocar `Caja.php`. Después implementa y corre el verde.

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"
bash $S/verificar.sh nucleo-caja-r6c 1 --rojo 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/DestinoYLoteTest.php --filter "destino|reembolsar|cobrar con|anular|esperado" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +12 failed \(" "$o.l" && grep -qF "El reembolso supera lo pagado" "$o.l" && grep -qF "No query results for model" "$o.l" && grep -qF "99999 is identical to 500." "$o.l" && grep -qF "999999 is identical to 1000." "$o.l" && grep -qF "CobroNoAdmitido\" not thrown" "$o.l" && grep -qF "MedioNoPermitido\" not thrown" "$o.l" && ! grep -qE "CajaDesconocida|Unknown named parameter|Call to undefined|Class \"[^\"]+\" not found" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-caja-r6c 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/DestinoYLoteTest.php --filter "destino|reembolsar|cobrar con|anular|esperado" --fail-on-skipped --fail-on-incomplete'
```

Criterios de aceptación:
- **Rojo:** sale distinto de 0 y fallan los 12 casos, cada uno por su motivo (el propio comando lo comprueba):
  - importar (dos casos), anular (dos), esperado/ingresos de otro tenant y esperado falsificado: importan, anulan o calculan sin lanzar, o devuelven el valor de la instancia;
  - reembolsar contra otro tenant lanza `ReembolsoSuperaLoPagado` en vez de la `LogicException`;
  - cobrar contra otro tenant y cobrar sin `PerteneceATenant` lanzan `ModelNotFoundException` en vez de la `LogicException`;
  - el reintento sin destino devuelve el resultado guardado en vez de lanzar;
  - cobrar y reembolsar con el clon falsificado cobran o reembolsan sin lanzar (`CobroNoAdmitido`/`MedioNoPermitido` not thrown).

  Si el comando imprime `el rojo no falla por el defecto esperado`, `verificar.sh` lo rechaza: escribe bloqueo.md con la salida y PARA.
- **Verde:** sale con 0, con los 12 casos sin `failed`, `skipped` ni `incomplete`.

Commit: `fix(caja): importar, reembolsar, anular y los totales de sesión revalidan su modelo bajo el tenant de la petición`.

## Tarea 2: el lote no se borra por `delete()` de instancia y crearLote sin actor falla cerrado

Agrega al final de `DestinoYLoteTest.php`. Suma estos `use`, si no están:
- `Hefesto\Modulos\Caja\Contratos\ActorDeCaja`;
- `Hefesto\Modulos\Caja\Excepciones\ActorDeCajaNoDisponible`;
- `Tests\Generador\Modulos\Caja\Fixtures\ActorFijo`;
- `Hefesto\Modulos\Caja\Models\LoteDeImportacion`.

```php
it('un lote de importación no se borra: es el causante de sus cobros', function () {
    $lote = app(Caja::class)->crearLote('csv');
    expect(fn () => $lote->delete())->toThrow(LogicException::class, 'Un lote de importación no se borra');
    expect(LoteDeImportacion::query()->whereKey($lote->getKey())->exists())->toBeTrue();
});

it('crearLote sin actor falla cerrado y no escribe nada', function () {
    app()->instance(ActorDeCaja::class, new ActorFijo(null));
    $antes = DB::table('activity_log')->count();

    expect(fn () => app(Caja::class)->crearLote('csv'))->toThrow(ActorDeCajaNoDisponible::class);
    expect(DB::table('caj_lotes_importacion')->count())->toBe(0)
        ->and(DB::table('activity_log')->count())->toBe($antes);
});
```

**Implementación.** En `LoteDeImportacion` agrega `protected static function booted(): void` con `static::deleting(fn () => throw new \LogicException('Un lote de importación no se borra: es el causante de sus cobros'));`. El trait `PerteneceATenant` usa su propio `bootPerteneceATenant`, así que `booted` no lo pisa: compruébalo con la suite de caja completa. No implementes `SoftDeletes`.

Verificación. Los tests van primero y el rojo corre antes de tocar el modelo:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"
bash $S/verificar.sh nucleo-caja-r6c 2 --rojo 'o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/DestinoYLoteTest.php --filter "no se borra" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed \(" "$o.l" && grep -qF "Exception \"LogicException\" not thrown." "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-caja-r6c 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/DestinoYLoteTest.php --fail-on-skipped --fail-on-incomplete'
```

Criterios de aceptación:
- El rojo sale distinto de 0 porque `delete()` no lanzó.
- El verde sale con 0: los 14 casos del archivo pasan. El caso «sin actor» puede pasar ya en el rojo: fija una conducta que existe, y por eso no va en el filtro del rojo.

Commit: `fix(caja): el lote de importación no se borra y crearLote sin actor queda probado`.

## Tarea 3: los tests de fiado cuentan las llamadas a cargar

**En `CuentaCorrienteFalsa`:**
- agrega la propiedad pública `public int $llamadasACargar = 0;`;
- haz `++$this->llamadasACargar;` como **primera** línea de `cargar()`, antes de la deduplicación.

**En `CreditoClienteTest.php`**, y solo en estos dos casos:
- «el reintento de un fiado con la misma clave y el mismo payload no vuelve a cobrar ni a cargar»: agrega `->and($cc->llamadasACargar)->toBe(1)`;
- «la misma clave con otro payload se rechaza y no cobra ni carga»: agrega `expect($cc->llamadasACargar)->toBe(1);` al final.

Verificación. El rojo se hace **en el sitio**: duplica temporalmente la llamada a `cargar` de `Caja.php:265` y restáurala con `trap`. El código restaurado tiene que estar ya commiteado (Tarea 1).

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"
bash $S/verificar.sh nucleo-caja-r6c 3 --rojo 'git diff --quiet HEAD -- presets/modulos/caja/src/Caja.php || { echo "Caja.php tiene cambios sin commitear: no se muta"; exit 0; }; trap "git checkout HEAD -- presets/modulos/caja/src/Caja.php" EXIT; sed -i "s/^\( *\)app(CuentaCorriente::class)->cargar((string) \$s->clienteId, \$pago->monto, \$cobro);/&\n\1app(CuentaCorriente::class)->cargar((string) \$s->clienteId, \$pago->monto, \$cobro);/" presets/modulos/caja/src/Caja.php && test "$(grep -c "cargar((string) \$s->clienteId, \$pago->monto, \$cobro);" presets/modulos/caja/src/Caja.php)" = 2 || { echo "la mutación no se aplicó: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-rojo3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php --filter "reintento de un fiado|misma clave con otro payload" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +2 failed \(" "$o.l" && test "$(grep -cF "Failed asserting that 2 is identical to 1." "$o.l")" = 2 && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-caja-r6c 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-verde3 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r6c 3 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh nucleo-caja-r6c 3 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- **Rojo:** sale distinto de 0 en los dos casos, por `llamadasACargar` igual a 2 en vez de 1. Antes de este r6, con la llamada duplicada, esos casos pasaban: esa es la debilidad que se corrige. Después del rojo, `Caja.php` queda como en HEAD.
- **Suite de caja completa:** sale con 0, sin saltos y con más de 217 aserciones (r4 dio 217).
- **PHPStan y pint:** salen con 0.

Commit: `test(caja): los fiados cuentan las llamadas a cargar, no solo los cargos deduplicados`.

## Tarea 4: test de arquitectura para que el próximo método público no repita el hueco

Archivo nuevo: `tests/Generador/Modulos/Caja/MetodosRevalidanModelosTest.php`. Lleva `declare(strict_types=1);` y los `use` de `Hefesto\Modulos\Caja\Caja`, `Hefesto\Modulos\Caja\Contratos\Cobrable`, `Illuminate\Database\Eloquent\Model` y `Tests\Generador\Modulos\Caja\Arranque`. No prepara la base: solo registra el autoload del módulo.

```php
beforeEach(fn () => Arranque::registrarAutoload());

it('todo método público de Caja que recibe un modelo, un Cobrable o una solicitud con destino lo revalida bajo el tenant', function () {
    $excepciones = ['pagadoNeto' => 'solo lectura sobre Cobro::query() con scope; camino caliente de saldoPendiente'];
    $ref = new ReflectionClass(Caja::class);
    $lineas = file($ref->getFileName());
    $faltan = [];
    foreach ($ref->getMethods(ReflectionMethod::IS_PUBLIC) as $m) {
        if ($m->getDeclaringClass()->getName() !== Caja::class || $m->isConstructor() || isset($excepciones[$m->getName()])) {
            continue;
        }
        $cuerpo = implode('', array_slice($lineas, $m->getStartLine() - 1, $m->getEndLine() - $m->getStartLine() + 1));
        foreach ($m->getParameters() as $p) {
            $t = $p->getType();
            $tipos = $t instanceof ReflectionUnionType || $t instanceof ReflectionIntersectionType ? $t->getTypes() : [$t];
            $clases = collect($tipos)
                ->filter(fn ($n) => $n instanceof ReflectionNamedType && ! $n->isBuiltin())
                ->map(fn (ReflectionNamedType $n) => $n->getName());
            $var = '\$'.$p->getName();
            if ($clases->contains(fn (string $c) => is_a($c, Model::class, true) || is_a($c, Cobrable::class, true))) {
                // Se reasigna con la versión persistida: una consulta cuyo resultado no se usa no cuenta.
                $ok = preg_match('/'.$var.'\s*=\s*\$this->\w+Persistid[oa]\(\s*'.$var.'\b/', $cuerpo) === 1;
            } elseif ($clases->contains(fn (string $c) => property_exists($c, 'destino'))) {
                // El destino de la solicitud se lee una sola vez, en la línea que lo revalida.
                $ok = preg_match('/\$\w+\s*=\s*\$this->\w+Persistid[oa]\(\s*'.$var.'->destino\b/', $cuerpo) === 1
                    && preg_match_all('/'.$var.'->destino\b/', $cuerpo) === 1;
            } else {
                continue;
            }
            if (! $ok) {
                $faltan[] = $m->getName().'($'.$p->getName().')';
            }
        }
    }

    expect($faltan)->toBe([]);
});

it('toda clase que implementa Cobrable usa PerteneceATenant, así su newQuery aplica el scope', function () {
    $raiz = dirname(__DIR__, 4);
    $archivos = [];
    foreach (['presets/modulos', 'tests/Generador/Modulos', 'app', 'packages'] as $dir) {
        foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz.'/'.$dir, FilesystemIterator::SKIP_DOTS)) as $f) {
            if ($f->getExtension() === 'php') {
                $archivos[] = $f->getPathname();
            }
        }
    }
    $implementan = array_values(array_filter($archivos,
        fn (string $a) => preg_match('/\bclass\s+\w+[^{]*\bimplements\b[^{]*\bCobrable\b/', (string) file_get_contents($a)) === 1));
    $sinTenant = array_values(array_filter($implementan,
        fn (string $a) => preg_match('/^\s*use\s+PerteneceATenant\s*;/m', (string) file_get_contents($a)) !== 1));

    expect($implementan)->not->toBeEmpty('no se encontró ninguna implementación de Cobrable: el barrido no está mirando donde debe')
        ->and($sinTenant)->toBe([]);
});
```

El segundo caso no usa `base_path()` ni la fachada `File`: el archivo no prepara la aplicación, solo registra el autoload. La raíz del repo es `dirname(__DIR__, 4)`.

La excepción de `pagadoNeto` queda escrita en el test con su motivo. No agregues otras: si un método nuevo no pasa, se corrige el método.

Verificación. El rojo se hace **en el sitio**: quita temporalmente la revalidación de las dos lecturas de sesión, restáurala con `trap` y aborta si `Caja.php` tiene cambios sin commitear. Después corren el verde, la suite de caja completa, PHPStan y pint:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"
bash $S/verificar.sh nucleo-caja-r6c 4 --rojo 'git diff --quiet HEAD -- presets/modulos/caja/src/Caja.php || { echo "Caja.php tiene cambios sin commitear: no se muta"; exit 0; }; trap "git checkout HEAD -- presets/modulos/caja/src/Caja.php" EXIT; sed -i "/^ *\$sesion = \$this->sesionPersistida(\$sesion);$/d" presets/modulos/caja/src/Caja.php && test "$(grep -c "sesionPersistida(\$sesion);" presets/modulos/caja/src/Caja.php)" = 0 || { echo "la mutación no se aplicó: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-rojo4 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/MetodosRevalidanModelosTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed, 1 (passed|warning) \(" "$o.l" && grep -qF "esperado(\$sesion)" "$o.l" && grep -qF "ingresosDeSesion(\$sesion)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-caja-r6c 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r6c-verde4 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r6c 4 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh nucleo-caja-r6c 4 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- El rojo sale distinto de 0: falla el primer caso, y la lista de `$faltan` muestra `esperado($sesion)` e `ingresosDeSesion($sesion)`. El segundo caso pasa. `Caja.php` queda como en HEAD.
- El verde de la suite de caja completa sale con 0, sin saltos. PHPStan y pint salen con 0.

Commit: `test(caja): todo método público que recibe un modelo lo revalida bajo el tenant (arquitectura)`.

## Verificación final

- `bash $S/verificar.sh nucleo-caja-r6c final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-caja-r6c final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-caja-r6c final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Hoy `feature/nucleo-caja` no tiene rama remota ni PR. El repo está en la org Hefesto-spa desde el 4-dic, con CI en runners hosted de la org. Tras la revisión, el arquitecto publica la rama y abre el PR en draft (número `P`). Después corre:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
gh pr checks P -R Hefesto-spa/hefesto-scaffold --json name,bucket -q '[.[] | select(.bucket != "pass" and (.bucket != "skipping" or (.name != "Firma Cosign keyless" and .name != "Provenance y attestation SBOM")))] | length' | grep -qx 0 && for j in "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"; do test "$(gh pr checks P -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
```

- **Jobs obligatorios:** los seis del `for`, cada uno en `pass` por su nombre exacto.
- **Pueden quedar en `skipping`:** solo «Firma Cosign keyless» y «Provenance y attestation SBOM», porque no corren en los PR.

## Revisión

Zona sensible: dinero, tenant e IDOR. Construye Codex y revisa Gemini (Copilot comparte proveedor con Codex). Confirma otra casa, distinta de la que criticó. Va junto con nucleo-caja, r2, r3 y r4.

## Fuera de alcance

- **Borrado masivo o silencioso** (`LoteDeImportacion::query()->delete()`, `deleteQuietly()`): no dispara `deleting`. La invariante «el lote no se borra» **no queda cerrada** con este r6: solo cubre `delete()` sobre la instancia. La cierra el carril `comun-tenant-update-masivo`, en el Builder de los modelos con tenant. **Condición de entrega:** `feature/nucleo-caja` no se fusiona a develop antes de que `comun-tenant-update-masivo` esté en develop.
- **Prueba concurrente del sobre-reembolso:** el bloqueo de este r6 la mitiga, pero la prueba necesita MariaDB o Postgres y va en `nucleo-caja-r7`.
- **Creación del lote sin pasar por `Caja::crearLote`:** es una convención, con la guarda de texto de r4, no un control en tiempo de ejecución. La autorización real es `caja.importar` en `crearLote`.
- **`tests/Generador/Modulos/Caja/Arranque.php:46`** (el ClassLoader con `vendorDir`): lo corrige `nucleo-caja-r5`.

## Anexo: veredicto literal de Codex sobre r6c (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `9f4dbb2b7ad0299342e972eedfb64d865c4e0b2bef811dc2a90dd3c29945f00d`. Las objeciones están incorporadas arriba, en «Crítica de r6c».

````text
Encontré estas objeciones reales:

1. **La guarda de `Cobrable` no cubre las implementaciones reales del proyecto generado.**  
   Dónde: Tarea 4, segundo test; solo recorre `presets/modulos` y `tests/Generador/Modulos`. El contrato está destinado también a verticales (`presets/modulos/caja/src/Contratos/Cobrable.php:14-20`, `presets/modulos/caja/README.md:48`).  
   Por qué: una implementación en `app/` o `packages/` sin `PerteneceATenant` pasaría el test, y `destinoPersistido()` usaría `newQuery()` sin scope tenant, dejando vivo el IDOR.  
   Corrección: escanear también `app/`, `packages/` y el código generado, o imponer/verificar explícitamente el scope en todas las implementaciones.

2. **Los tests no prueban que `cobrar` y `reembolsar` usen el destino persistido después de revalidarlo.**  
   Dónde: Tarea 1 y Tarea 4; código actual `Caja.php:217-232` y `Caja.php:328-337`.  
   Por qué: los casos cross-tenant fallarán en la revalidación externa y nunca entrarán a la closure. El test arquitectónico solo busca texto; no detecta necesariamente que luego se use `$s->destino`.  
   Corrección: agregar clones del mismo destino con atributos falsificados: por ejemplo, `cobrar` con `estado='anulado'` y `reembolsar` con medios alterados, verificando que se use la fila persistida y que no haya efectos indebidos.

3. **La invariante “el lote no se borra” queda incompleta.**  
   Dónde: Tarea 2 y “Fuera de alcance”.  
   Por qué: el hook `deleting` solo cubre `delete()` de instancia; `query()->delete()` y `deleteQuietly()` siguen pudiendo dejar `activity_log.causer_id` huérfano. El propio plan lo reconoce, pero el título y la aceptación pueden interpretarse como una garantía completa.  
   Corrección: incorporar la protección masiva antes de cerrar la invariante, o limitar explícitamente el objetivo y bloquear la entrega hasta que exista el carril `comun-tenant-update-masivo`.

4. **La verificación de Pint no corre en este checkout.**  
   Dónde: Tarea 3 línea 360 y Tarea 4 línea 445 (`./vendor/bin/pint --test ...`).  
   Por qué: `./vendor/bin/pint --help` falla actualmente con `phar error: Cannot open temporary file for decompressing .../vendor/laravel/pint/builds/pint`; por tanto esos pasos fallarían antes de verificar el código. Además, los rojos de Tarea 3/4 solo se consideran válidos por código de salida (`verificar.sh:181-184`), así que un fallo de entorno puede parecer un rojo correcto.  
   Corrección: reparar primero la ejecución del phar/temporales y hacer que los rojos validen también el mensaje o los tests esperados, no solo `exit != 0`.

CRITICA: OBJECIONES
````

PLAN_LISTO
