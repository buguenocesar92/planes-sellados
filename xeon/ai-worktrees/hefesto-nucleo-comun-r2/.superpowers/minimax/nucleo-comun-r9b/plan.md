## Datos de cliente: no

# nucleo-comun-r9b: los 6 hallazgos de la revisión de Codex sobre #212 (tenant del outbox, mensajes sin handler, PII en excepciones, correo con espacios, fixture cifrado, fila de otro tenant)

## Diagnóstico (léelo primero)

**Por qué r9b.** nucleo-comun-r9 corrió el 4-dic entre las 11:14 y las 11:17. El paso 0, el rojo de la Tarea 1 (2 fallos por su motivo) y su verde salieron bien, pero el commit lo frenó el PHPStan del pre-commit: `TenantDelMensaje::tenantActual()` declaraba `?string`, como pedía el plan, y nunca devuelve null (`return.unusedType`). Fue un error del plan. El trabajo sin commitear de r9 quedó guardado en `/home/cesar/ai-worktrees/_planes/apartado-comun-r9-t1.diff`, el árbol volvió a `aed9a113` y el bloqueo quedó como `../nucleo-comun-r9/bloqueo-plan-phpstan-unusedtype-1117.md`. r9b es el mismo plan con la firma corregida. La crítica de Codex de r9 sigue incorporada abajo; la de r9b va en el anexo.

Codex revisó en solo lectura todo el código propio de #212 hasta 31e5cb19 (pedido `.superpowers/minimax/revision-codex-212/plan.md`, salida `revision-codex.txt`, 4-dic 10:58) y respondió `REVISION: CAMBIOS` con 6 hallazgos. El arquitecto los comprobó contra el código de `aed9a113`; los 6 son reales:

1. **Una fila de otro tenant se puede modificar y su transición queda en el historial del tenant equivocado.** `packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:64` actualiza con `newModelQuery()`, que no aplica los scopes globales. Si alguien carga una fila con `withoutGlobalScopes()`, la transición la modifica aunque sea de otro tenant, y `presets/modulos/comun/src/Estados/RegistrarTransicion.php:23` registra el historial con el tenant **actual**. La causa de fondo está en comun: `PerteneceATenant` (`presets/modulos/comun/src/Tenancy/PerteneceATenant.php:47-51`) solo impide **cambiar** el `tenant_id` en `updating`; no impide guardar ni borrar una fila cuyo tenant no es el resuelto. **Corrección:** en comun, `updating` y `deleting` lanzan `TenantAjeno` (subclase nueva de `ViolacionDeTenant`) si el `tenant_id` original de la fila no es el tenant resuelto. Así la transición se revierte dentro de su transacción (`save()` lanza, el `catch` de la línea 78 restaura el atributo y relanza) y no se despacha `StateTransitioned`. El paquete `hefesto-php` no se toca: es genérico y no sabe de tenants.
2. **El outbox no ejecuta los handlers con el tenant del mensaje.** `presets/modulos/comun/src/Outbox/Outbox.php:98-101` llama a los handlers con el resolutor que tenga el proceso. En modo membresía, un worker sin usuario resuelve `null`: el handler no ve ni crea nada. Con otro contexto, vería el tenant equivocado. **Corrección:** cada entrega corre con un resolutor fijo al `tenantId` del mensaje (`TenantDelMensaje`, nuevo), y el anterior se restaura en un `finally`.
3. **Un mensaje sin handler se marca entregado.** En `Outbox.php:98-110`, si no hay handlers para el tipo, el `foreach` no hace nada y se escribe `entregado_en`: el mensaje se pierde. **Corrección:** sin handler, cuenta como intento fallido (`registrarFallo`), con «sin handler» en `ultimo_error`. Al llegar a `comun.outbox.intentos_max` queda `fallido_en`, como cualquier fallo.
4. **Las excepciones del índice ciego llevan el dato personal.** `presets/modulos/comun/src/Busqueda/IndiceDeBusqueda.php:68` («RUT inválido: «…».») y `:89` («Teléfono no reconocido: «…».») interpolan el valor recibido. Además, la de RUT encadena la excepción de `Rut::parse`, que también puede llevarlo. **Corrección:** mensajes fijos sin el valor (`RUT inválido.` y `Teléfono no reconocido.`) y sin encadenar la excepción previa en el caso del RUT.
5. **El correo normalizado conserva los espacios internos.** `IndiceDeBusqueda.php:57` usa `mb_strtolower(trim($valor))`. «Ana @Ejemplo.cl» y «ana@ejemplo.cl» dan hashes distintos. **Corrección:** quitar todo espacio en blanco, también los internos (`preg_replace('/\s+/u', '', $valor)`), y después pasar a minúsculas.
6. **El fixture de búsqueda guarda la PII en claro.** `tests/Generador/Modulos/Comun/Fixtures/ModeloDePrueba.php:44-49` solo castea `monto` y `cantidad`. `rut` y `correo` van en claro, así que un test de búsqueda pasaría aunque la PII no se cifrara. **Corrección:** `rut` y `correo` con `CifradoCast`, más un test que lee la fila cruda y comprueba que el RUT y el correo no aparecen.

Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

## Crítica para sellar: Codex, 4-dic (agy sin sesión, 4-dic)

Brain autorizó el 4-dic, mientras agy siga sin sesión y Copilot sin cuota, sellar con una crítica de Codex registrada y `ARQ_CRITICA_PLAN=0`. La salida completa está en `critica-codex.txt`, junto a este plan, y su veredicto literal en el anexo del final.

1. **`Tests: N failed (` no admite warnings.** Corregida: todos los rojos aceptan `failed(, N warnings?)? (`.
2. **Un fallo de infraestructura pasaría el rojo.** Corregida: cada rojo exige también la aserción que falla (formatos comprobados en `vendor/pestphp/pest/src/Expectations/OppositeExpectation.php:819-823`: `Expecting … not to contain …`; `Exception "X" not thrown.`; y los `Failed asserting that…` de PHPUnit) y rechaza `ParseError`, `Call to undefined`, `SQLSTATE`, `no such table`, `MissingAppKey` y `Fatal error`.
3. **`git diff --quiet` no ve archivos nuevos.** Corregida: los rojos usan `git status --porcelain --untracked-files=all -- <carpeta>`, que sí los ve (`TenantDelMensaje.php`, `TenantAjeno.php`).
4. **Escrituras masivas del query builder.** Fuera de alcance, con el motivo en «Fuera de alcance»: sin `withoutGlobalScopes` el `TenantScope` ya las acota, y el candado sobre `withoutGlobalScopes` es el carril `comun-tenant-update-masivo`.
5. **Eventos after-commit de una transacción externa.** Fuera de alcance, con el motivo en «Fuera de alcance»: la entrega corre fuera de toda transacción. Queda escrito en el docblock.
6. **El test de cifrado no prueba que sea un cifrado.** Corregida: exige `CifradoCast::estaCifrado` (`vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php:115`) en las dos columnas.
7. **UTF-8 inválido daba un correo vacío.** Corregida: lanza `Correo no reconocido.`, con su test.
8. **`ultimo_error` guarda el mensaje del handler.** Fuera de alcance, con el motivo en «Fuera de alcance»; el contrato queda escrito en el docblock de `alRecibir`.

## Crítica de r9b: Codex, 4-dic (agy sin sesión, 4-dic)

Veredicto literal en el anexo del final.

1. **El paso 0 falla sin `APP_KEY`.** No aplica: el script de la opción B exporta una `APP_KEY` nueva antes de cada comando (regla de arriba), y el paso 0 de r9 salió con 0. PHPStan corre con `env -u APP_KEY` a propósito: no la necesita.
2. **`commit --only` no toma archivos nuevos.** No aplica: el script hace `git add` de las rutas de la tarea antes del commit. En r9, el pre-commit recibió `TenantDelMensaje.php` ya staged.
3. **`estaCifrado` no valida el MAC.** Corregida: el test de la Tarea 3 también descifra las dos columnas crudas con `CifradoCast::descifrar` y compara con el texto original.
4. **El test de la Tarea 2 solo buscaba fragmentos.** Corregida: exige los mensajes exactos (`RUT inválido.` y `Teléfono no reconocido.`) y `getPrevious()` nulo.
5. **El test de la transición no prueba que no se despache el evento.** Corregida: `Event::fake([StateTransitioned::class])` y `Event::assertNotDispatched(StateTransitioned::class)`.
6. **Escrituras masivas sin scope.** Fuera de alcance, como en r9 (ver «Fuera de alcance»).
7. **`ultimo_error` del outbox.** Fuera de alcance, como en r9: el contrato técnico requiere decidir dónde va el detalle.
8. **`procesarPendientes` dentro de una transacción externa.** Fuera de alcance. La guarda propuesta (rechazar con `DB::transactionLevel() > 0`) rompería todos los tests de comun, que corren dentro de la transacción del arnés (`tests/Generador/Modulos/Comun/Arranque.php:84-92`). Transportar el tenant en `StateTransitioned` toca el paquete genérico. Va en su propio carril.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. `TenantDelMensaje` es una implementación más de la interfaz `ResolutorDeTenant` que ya existe, como `TenantFijo`. Lo demás son guardas y mensajes.

## Reglas duras para el constructor (zona sensible: tenant y PII. Construye **Codex** por la opción B: escribe solo código, en `workspace-write`; el script corre los `verificar.sh` y commitea. Revisa Claude, no Codex)

- Tocas solo las rutas de cada tarea.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. El pre-commit del repo corre. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.
- El script exporta una `APP_KEY` nueva antes de cada comando (`CifradoCast` la necesita). `verificar.sh` registra el comando, no el entorno.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-comun-r9b 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor aed9a113 HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: el outbox entrega con el tenant del mensaje y no da por entregado un mensaje sin handler

Rutas: `presets/modulos/comun/src/Outbox/Outbox.php`, `presets/modulos/comun/src/Outbox/TenantDelMensaje.php` (nuevo), `tests/Generador/Modulos/Comun/OutboxTest.php`.

**Tests (primero; no toques el código todavía).** Agrega `use Hefesto\Modulos\Comun\Tenancy\ResolutorDeTenant;` a los `use` de `OutboxTest.php` y estos tres casos al final:

```php
it('el handler corre con el tenant del mensaje y luego vuelve el resolutor anterior', function () {
    Queue::fake();
    $o = app(Outbox::class);
    $vistos = [];
    $o->alRecibir('documento.emitido', function () use (&$vistos) {
        $vistos[] = app(ResolutorDeTenant::class)->tenantActual();
    });
    $o->publicar('documento.emitido', []);
    Arranque::conTenant('B');
    $o->publicar('documento.emitido', []);
    Arranque::conTenant(null);
    expect($o->procesarPendientes())->toBe(2);
    sort($vistos);
    expect($vistos)->toBe(['A', 'B'])
        ->and(app(ResolutorDeTenant::class)->tenantActual())->toBeNull();
});

it('si el handler falla vuelve igual el resolutor anterior', function () {
    Queue::fake();
    $o = app(Outbox::class);
    $o->alRecibir('caja.cerrada', fn () => throw new RuntimeException('sin red'));
    $o->publicar('caja.cerrada', []);
    Arranque::conTenant('Z');
    $o->procesarPendientes();
    expect(app(ResolutorDeTenant::class)->tenantActual())->toBe('Z');
});

it('un mensaje sin handler no se marca entregado y cuenta como intento fallido', function () {
    config(['comun.outbox.intentos_max' => 2]);
    Queue::fake();
    $o = app(Outbox::class);
    $id = $o->publicar('pedido.sin_consumidor', []);
    $o->procesarPendientes();
    $f = DB::table('com_outbox')->where('id', $id)->first();
    expect($f->entregado_en)->toBeNull()
        ->and((int) $f->intentos)->toBe(1)
        ->and($f->fallido_en)->toBeNull()
        ->and($f->ultimo_error)->toContain('sin handler');
    $o->procesarPendientes();
    expect(DB::table('com_outbox')->where('id', $id)->value('fallido_en'))->not->toBeNull()
        ->and(DB::table('com_outbox')->where('id', $id)->value('entregado_en'))->toBeNull();
});
```

**Implementación.**
- `presets/modulos/comun/src/Outbox/TenantDelMensaje.php`: `final readonly class TenantDelMensaje implements ResolutorDeTenant`, con constructor `public function __construct(private string $tenant) {}` y `tenantActual(): string` (sin `?`: la interfaz admite un retorno más estrecho, y PHPStan nivel 8 rechaza `?string` con `return.unusedType` porque nunca devuelve null) que devuelve `$this->tenant`. Docblock de una línea: es el resolutor con el que corre un handler del outbox.
- En `Outbox::entregar`:
  - toma `$handlers = $this->handlers[$mensaje->tipo] ?? [];`;
  - si `$handlers === []`, llama a `$this->registrarFallo($mensaje->id, (int) $fila->intentos + 1, new RuntimeException('Mensaje sin handler para «'.$mensaje->tipo.'».'))` y retorna;
  - si hay handlers, guarda `$anterior = app(ResolutorDeTenant::class);` y registra `app()->instance(ResolutorDeTenant::class, new TenantDelMensaje($mensaje->tenantId));`. Recorre los handlers dentro del `try` actual y restaura con `app()->instance(ResolutorDeTenant::class, $anterior);` en un `finally`. El `catch` y el marcado de `entregado_en` quedan como están.
- Actualiza el docblock de `procesarPendientes`: cada handler corre con el tenant de su mensaje; un mensaje sin handler cuenta como intento fallido; se llama fuera de toda transacción, y un handler que abra su propia transacción la confirma dentro del tenant del mensaje.
- En el docblock de `alRecibir`, una línea: las excepciones de un handler se guardan en `ultimo_error`, así que su mensaje no lleva datos personales.
- `use RuntimeException;` donde haga falta.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-comun-r9b 1 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Outbox)" || { echo "Outbox tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/OutboxTest.php --filter "tenant del mensaje y luego|mensaje sin handler" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +2 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qF "Failed asserting that two arrays are identical." "$o.l" && grep -qE "Failed asserting that .* is null[.]" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.OutboxTest > it el handler corre con el tenant del mensaje y luego vuelve el resolutor anterior" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.OutboxTest > it un mensaje sin handler no se marca entregado y cuenta como intento fallido" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-comun-r9b 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/OutboxTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r9b 1 './vendor/bin/pint --test presets/modulos/comun/src/Outbox tests/Generador/Modulos/Comun/OutboxTest.php'
```

Criterios de aceptación:
- **Rojo** (tests escritos, `Outbox` sin tocar ni archivos nuevos en `src/Outbox`): exactamente 2 fallos, los dos casos por nombre, con sus aserciones («two arrays are identical»: el handler vio `null`; «… is null»: el mensaje sin handler quedó entregado). No vale un fallo de sintaxis, de base de datos ni de `APP_KEY`. «si el handler falla vuelve igual…» pasa ya en HEAD: es una guarda y no está en el filtro.
- **Verde:** todo `OutboxTest.php` sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint:** sale con 0.

Commit: `fix(comun): el outbox entrega con el tenant del mensaje y un mensaje sin handler no se da por entregado`

## Tarea 2: el índice ciego no pone el dato en sus excepciones y el correo pierde todo espacio

Rutas: `presets/modulos/comun/src/Busqueda/IndiceDeBusqueda.php`, `tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php`.

**Tests (primero).** Agrega al final de `IndiceDeBusquedaTest.php`:

```php
it('normaliza el correo sin ningun espacio, tambien los internos', function () {
    expect(IndiceDeBusqueda::normalizar('correo', " Ana @Ejemplo .CL\t"))->toBe('ana@ejemplo.cl');
});

it('el error de un dato invalido no lleva el dato: mensaje fijo y sin excepcion previa', function (string $normalizador, string $valor, string $mensaje) {
    try {
        IndiceDeBusqueda::normalizar($normalizador, $valor);
    } catch (InvalidArgumentException $e) {
        expect($e->getMessage())->toBe($mensaje)
            ->and($e->getPrevious())->toBeNull();

        return;
    }

    throw new RuntimeException('normalizar debía lanzar InvalidArgumentException');
})->with([
    'rut' => ['rut', '11.111.111-2', 'RUT inválido.'],
    'telefono' => ['telefono', '9 8765 432', 'Teléfono no reconocido.'],
]);

it('un correo con UTF-8 invalido se rechaza con un mensaje fijo', function () {
    expect(fn () => IndiceDeBusqueda::normalizar('correo', "ana\xC3\x28@ejemplo.cl"))
        ->toThrow(InvalidArgumentException::class, 'Correo no reconocido.');
});
```

**Implementación** en `IndiceDeBusqueda.php`:
- `'correo' => self::correo($valor)`, con `private static function correo(string $valor): string`: `$sinEspacios = preg_replace('/\s+/u', '', $valor);` si es `null` (UTF-8 inválido) lanza `new InvalidArgumentException('Correo no reconocido.')`; si no, devuelve `mb_strtolower($sinEspacios)`.
- En `rut()`: `throw new InvalidArgumentException('RUT inválido.');`, sin `$e` como previa. El `catch (NucleoException)` se queda, sin variable si no se usa: `catch (NucleoException)`.
- En `telefono()`: `throw new InvalidArgumentException('Teléfono no reconocido.');`.
- En el docblock de `normalizar`, una línea: los mensajes de error nunca llevan el valor recibido, porque es un dato personal.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-comun-r9b 2 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Busqueda)" || { echo "Busqueda tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php --filter "ningun espacio|dato invalido|UTF-8 invalido" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +4 failed(, [0-9]+ warnings?)? \(" "$o.l" && test "$(grep -cF "Failed asserting that two strings are identical." "$o.l")" -ge 3 && grep -qE "InvalidArgumentException. not thrown" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.IndiceDeBusquedaTest > it un correo con UTF-8 invalido" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.IndiceDeBusquedaTest > it normaliza el correo sin ningun espacio" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.IndiceDeBusquedaTest > it el error de un dato invalido no lleva el dato" "$o.l")" = 2 && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-comun-r9b 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r9b 2 './vendor/bin/pint --test presets/modulos/comun/src/Busqueda tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php'
```

Criterios de aceptación:
- **Rojo:** exactamente 4 fallos, por nombre y con sus aserciones: el del correo con espacios («two strings are identical»), los dos del dataset (mensaje distinto del fijo: «two strings are identical», tres veces contando el del correo) y el del UTF-8 inválido (`Exception "InvalidArgumentException" not thrown`).
- **Verde:** todo `IndiceDeBusquedaTest.php` sale con 0. El caso existente «rechaza RUT inválido, teléfono raro y normalizador desconocido» sigue pasando.
- **Pint:** sale con 0.

Commit: `fix(comun): el índice ciego no expone el dato en sus errores y el correo se normaliza sin espacios internos`

## Tarea 3: el fixture de búsqueda cifra el RUT y el correo

Rutas: `tests/Generador/Modulos/Comun/Fixtures/ModeloDePrueba.php`, `tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php`.

**Test (primero; no toques el fixture todavía).** Agrega `use Hefesto\Shared\Privacidad\CifradoCast;` y `use Illuminate\Support\Facades\DB;` a los `use` de `IndiceDeBusquedaTest.php` (si no están) y este caso al final:

```php
it('el RUT y el correo quedan cifrados en la base y se encuentran por el indice', function () {
    $m = ModeloDePrueba::create(['rut' => '22.222.222-2', 'correo' => 'pepa@ejemplo.cl']);
    $crudo = DB::table('com_pruebas')->where('id', $m->id)->first(['rut', 'correo']);
    expect($crudo->rut)->not->toContain('22.222.222')->not->toContain('22222222')
        ->and($crudo->correo)->not->toContain('pepa')
        ->and(CifradoCast::estaCifrado((string) $crudo->rut))->toBeTrue()
        ->and(CifradoCast::estaCifrado((string) $crudo->correo))->toBeTrue()
        ->and(CifradoCast::descifrar($crudo->rut))->toBe('22.222.222-2')
        ->and(CifradoCast::descifrar($crudo->correo))->toBe('pepa@ejemplo.cl')
        ->and(ModeloDePrueba::query()->buscarPor('rut', '22222222-2')->pluck('id')->all())->toBe([$m->id])
        ->and(ModeloDePrueba::query()->buscarPor('correo', 'PEPA@ejemplo.cl')->pluck('id')->all())->toBe([$m->id])
        ->and($m->fresh()->rut)->toBe('22.222.222-2')
        ->and($m->fresh()->correo)->toBe('pepa@ejemplo.cl');
});
```

**Implementación** en `ModeloDePrueba.php`: agrega `'rut' => CifradoCast::class` y `'correo' => CifradoCast::class` a `casts()`, con `use Hefesto\Shared\Privacidad\CifradoCast;`. Ajusta el docblock de la clase: el RUT y el correo van cifrados, como en una isla real.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-comun-r9b 3 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- tests/Generador/Modulos/Comun/Fixtures)" || { echo "el fixture tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-rojo3 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php --filter "quedan cifrados" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.IndiceDeBusquedaTest > it el RUT y el correo quedan cifrados en la base" "$o.l" && grep -qE "Expecting .22[.]222[.]222-2. not to contain .22[.]222[.]222.[.]" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-comun-r9b 3 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-verde3 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r9b 3 './vendor/bin/pint --test tests/Generador/Modulos/Comun/Fixtures/ModeloDePrueba.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php'
```

Criterios de aceptación:
- **Rojo:** 1 fallo, por nombre, y la aserción que falla es la del RUT en claro (Pest: `Expecting '22.222.222-2' not to contain '22.222.222'.`). El test además exige `CifradoCast::estaCifrado` en las dos columnas.
- **Verde:** `IndiceDeBusquedaTest`, `TenantTest` e `HistorialDeTransicionesTest` (los que usan el fixture) salen con 0.
- **Pint:** sale con 0.

Commit: `test(comun): el fixture de búsqueda cifra el RUT y el correo, y un test lo comprueba en la fila cruda`

## Tarea 4: una fila de otro tenant no se guarda ni se borra (y su transición se revierte sin historial)

Rutas: `presets/modulos/comun/src/Tenancy/PerteneceATenant.php`, `presets/modulos/comun/src/Tenancy/TenantAjeno.php` (nuevo), `tests/Generador/Modulos/Comun/TenantTest.php`, `tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php`.

**Tests (primero).** En `TenantTest.php`, agrega `use Hefesto\Modulos\Comun\Tenancy\TenantAjeno;` y al final:

```php
it('una fila de otro tenant traida sin scope no se puede guardar ni borrar', function () {
    Arranque::conTenant('A');
    $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAB1');
    expect(fn () => $ajena->update(['correo' => 'a@ejemplo.cl']))->toThrow(TenantAjeno::class)
        ->and(fn () => $ajena->delete())->toThrow(TenantAjeno::class);
    $fila = DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAB1')->first(['tenant_id', 'correo']);
    expect($fila->tenant_id)->toBe('B')->and($fila->correo)->toBeNull();
});

it('una fila propia se guarda y se borra como siempre', function () {
    Arranque::conTenant('A');
    $propia = ModeloDePrueba::query()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1');
    $propia->update(['correo' => 'a@ejemplo.cl']);
    expect(ModeloDePrueba::query()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1')->correo)->toBe('a@ejemplo.cl');
    $propia->delete();
    expect(DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAA1')->exists())->toBeFalse();
});

it('sin tenant resuelto tampoco se guarda una fila traida sin scope', function () {
    Arranque::conTenant(null);
    $fila = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1');
    expect(fn () => $fila->update(['correo' => 'x@ejemplo.cl']))->toThrow(TenantAjeno::class);
});
```

En `HistorialDeTransicionesTest.php`, agrega `use Hefesto\Modulos\Comun\Tenancy\TenantAjeno;`, `use Hefesto\StateMachine\StateTransitioned;` y `use Illuminate\Support\Facades\Event;`, y al final:

```php
it('una transicion sobre una fila de otro tenant se rechaza y no deja historial', function () {
    Arranque::conTenant('B');
    $m = ModeloDePrueba::create([]);
    Arranque::conTenant('A');
    $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail($m->id);
    Event::fake([StateTransitioned::class]);
    expect(fn () => $ajena->transition('emitir', new TransitionContext))->toThrow(TenantAjeno::class);
    expect(DB::table('com_pruebas')->where('id', $m->id)->value('estado'))->toBe('borrador')
        ->and(DB::table('com_transiciones')->count())->toBe(0)
        ->and($ajena->estado)->toBe('borrador');
    Event::assertNotDispatched(StateTransitioned::class);
});
```

**Implementación.**
- `presets/modulos/comun/src/Tenancy/TenantAjeno.php`: `final class TenantAjeno extends ViolacionDeTenant {}`. Docblock: se lanza al guardar o borrar una fila cuyo tenant no es el resuelto.
- En `PerteneceATenant::bootPerteneceATenant`, después del chequeo de `TenantInmutable` en `updating` (que queda primero y tal cual), y en un `static::deleting` nuevo: si `$model->getOriginal('tenant_id') !== app(ResolutorDeTenant::class)->tenantActual()`, lanza `new TenantAjeno('El registro pertenece a otro tenant.')`. Sin tenant resuelto (`null`) también lanza: falla cerrado. El mensaje no lleva ningún tenant ni id.
- En el docblock del trait, una viñeta: en `updating` y `deleting`, una fila de otro tenant (traída con `withoutGlobalScopes`) lanza `TenantAjeno`.
- No toques `packages/hefesto-php` ni `RegistrarTransicion.php`: con esta guarda, la transición sobre una fila ajena se revierte dentro de su transacción y `StateTransitioned` no se despacha.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-comun-r9b 4 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-rojo4 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php --filter "otro tenant traida sin scope|sin tenant resuelto tampoco|transicion sobre una fila de otro tenant" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +3 failed(, [0-9]+ warnings?)? \(" "$o.l" && test "$(grep -cE "not thrown[.]" "$o.l")" -ge 3 && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantTest > it una fila de otro tenant traida sin scope no se puede guardar ni borrar" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantTest > it sin tenant resuelto tampoco se guarda una fila traida sin scope" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.HistorialDeTransicionesTest > it una transicion sobre una fila de otro tenant se rechaza y no deja historial" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-comun-r9b 4 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9b-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r9b 4 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh nucleo-comun-r9b 4 './vendor/bin/pint --test presets/modulos/comun/src tests/Generador/Modulos/Comun'
```

Criterios de aceptación:
- **Rojo:** exactamente 3 fallos, por nombre. «una fila propia se guarda y se borra como siempre» pasa ya en HEAD: es una guarda y no está en el filtro. Los tres fallan porque la escritura ajena no lanza (`… not thrown.`). El rojo admite que `TenantAjeno` todavía no exista (Pest lo trata como mensaje esperado y falla igual); no admite errores de sintaxis, de base de datos ni de `APP_KEY`.
- **Verde:** la suite de comun, con los mismos archivos que nucleo-comun-r8c, sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **PHPStan y pint:** salen con 0.

Commit: `fix(comun): una fila de otro tenant no se guarda ni se borra, y su transición se revierte sin historial`

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r9b final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r9b final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-comun-r9b final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/nucleo-comun-r2` (PR #212), en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh nucleo-comun-r9b final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR.

## Revisión

Zona sensible (tenant y PII). Construye Codex por la opción B, así que no revisa Codex. Revisa Claude (`ARQUITECTO_CADENA=claude,claude-api`, `ARQ_REPLAN_AUTO=0`). Copilot no tiene cuota mensual (402) y Gemini no tiene sesión (agy sin sesión, 4-dic). Después, Codex vuelve a revisar en solo lectura todo #212 contra su pedido de revisión, para cerrar su `REVISION: CAMBIOS`.

## Fuera de alcance

- `packages/hefesto-php` (`HasDeclarativeStateMachine::newModelQuery`): el paquete es genérico. La guarda de tenant va en comun (Tarea 4).
- Escrituras masivas con `withoutGlobalScopes()->…->update()/delete()` del query builder: no disparan eventos. Sin `withoutGlobalScopes`, el `TenantScope` ya acota esas escrituras al tenant resuelto, y `TenantArquitecturaTest` prohíbe el update masivo de `tenant_id`. Quitar el scope es una decisión explícita de quien escribe el código. Un candado de arquitectura sobre `withoutGlobalScopes` en los módulos va en su propio carril (`comun-tenant-update-masivo`, ya en cola).
- Eventos after-commit de una transacción **externa** a la entrega: `procesarPendientes` corre desde un job o un comando, fuera de toda transacción. Un handler que abra su propia transacción la confirma dentro del contexto del mensaje, así que sus eventos after-commit ven ese tenant. Queda escrito en el docblock de `procesarPendientes` (Tarea 1).
- El texto de `ultimo_error` del outbox: hoy guarda la excepción del handler, y los handlers son código de la aplicación. Que un handler no ponga datos personales en sus excepciones queda escrito en el docblock de `alRecibir` (Tarea 1). Separar el error operativo del detalle requiere decidir dónde se guarda ese detalle; va en su propio carril si Brain lo pide.
- El modo de entrega del outbox (lotes, orden, concurrencia entre workers).
- Otros normalizadores del índice.
- La rama de caja (#226): integra este cambio por merge y su CI lo comprueba. Si algún test de caja guarda una fila de otro tenant a propósito, va en un carril de caja.

## Anexo: veredicto literal de Codex (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `b6c743c33580b53cee85ad9981b06ff6db0d004d78f8c5df65d6b4d0ba950bac`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
Encontré estas objeciones reales:

1. **El Paso 0 falla tal como está escrito.**  
   **Dónde:** plan:44, 50; `verificar.sh:167-175`.  
   **Por qué:** `verificar.sh` no genera ni exporta `APP_KEY`; `carga-segura` tampoco. En este checkout `APP_KEY` está ausente. El chequeo `test -n "${APP_KEY:-}"` falla antes de empezar.  
   **Corrección:** eliminar ese chequeo del Paso 0 o exportar explícitamente una clave temporal antes de cada comando que use `CifradoCast`. El comando PHPStan de plan:286 además hace `env -u APP_KEY`, contradiciendo la regla general.

2. **El commit indicado no incluye archivos nuevos sin staging.**  
   **Dónde:** plan:43; `TenantDelMensaje.php` y `TenantAjeno.php`.  
   **Por qué:** `git commit --only -- <ruta>` rechaza una ruta aún no conocida por Git; comprobado con `git commit --dry-run`.  
   **Corrección:** hacer `git add -- <archivos nuevos y modificados>` antes del commit, manteniendo `commit --only`.

3. **El test de cifrado aún puede pasar con un payload que no sea cifrado válido.**  
   **Dónde:** plan:195-209; `vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php:108-133`.  
   **Por qué:** `CifradoCast::estaCifrado()` solo verifica que exista un JSON Base64 con `iv`, `value` y `mac`; no valida el MAC ni descifra. Un cast defectuoso que escriba esa forma pasaría el test.  
   **Corrección:** además de `estaCifrado`, llamar a `CifradoCast::descifrar($crudo->rut/correo)` y comprobar el texto original; eso fuerza la validación criptográfica.

4. **El test de PII en excepciones comprueba solo fragmentos y no fija el contrato completo.**  
   **Dónde:** test propuesto de plan:146-163; código actual `IndiceDeBusqueda.php:68-69, 89-90`.  
   **Por qué:** una implementación podría incluir otro fragmento del RUT/teléfono —por ejemplo, “termina en 2”— y pasar porque solo se buscan `111` y `8765`. Tampoco se exige que la excepción RUT no tenga `getPrevious()`.  
   **Corrección:** comprobar mensajes exactos (`RUT inválido.`, `Teléfono no reconocido.`) y exigir `getPrevious()` nulo en el caso del RUT.

5. **La prueba de transición no demuestra que no se despache el evento.**  
   **Dónde:** plan:266-275; `packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:78-84`; `StateTransitioned.php:10-16`.  
   **Por qué:** solo se comprueba que `com_transiciones` quede vacío. Un `StateTransitioned` despachado pero diferido por `ShouldDispatchAfterCommit` podría no haber escrito todavía el historial y dejar el test en verde.  
   **Corrección:** usar `Event::fake([StateTransitioned::class])` y `Event::assertNotDispatched(StateTransitioned::class)`.

6. **La corrección de tenant no cubre escrituras directas o masivas.**  
   **Dónde:** plan:318; `PerteneceATenant.php:50-54`; `TenantArquitecturaTest.php:16-27`.  
   **Por qué:** `withoutGlobalScopes()->where(...)->update/delete()` y `DB::table(...)->update/delete()` no disparan eventos y siguen pudiendo modificar o borrar filas ajenas. El test de arquitectura solo prohíbe actualizar masivamente `tenant_id`, no cualquier escritura cruzada.  
   **Corrección:** o limitar explícitamente el contrato a operaciones Eloquent por instancia, o añadir un carril de protección para escrituras sin scope y tests que cubran `update/delete`.

7. **El docblock no evita PII en `ultimo_error`.**  
   **Dónde:** plan:320; `Outbox.php:114-126`; migración `0002_create_com_outbox_table.php:20-22`.  
   **Por qué:** las excepciones de handlers siguen guardándose con su mensaje completo. Un handler que incluya RUT, correo o payload sensible deja esa información en una tabla durable; documentar que no debe hacerlo no es una protección técnica.  
   **Corrección:** persistir un código/mensaje operativo redactado y enviar el detalle únicamente al canal de logging aprobado; añadir un test con una excepción que contenga PII.

8. **La premisa de que `procesarPendientes()` siempre corre fuera de transacción no está impuesta por el código.**  
   **Dónde:** plan:319; `DespacharOutbox.php:22-25`, `ProcesarOutbox.php:16-20`.  
   **Por qué:** `procesarPendientes()` es público y puede invocarse dentro de una transacción externa. En ese caso, un evento `afterCommit` puede ejecutarse después del `finally` que restaura el resolutor, y `RegistrarTransicion.php:23-27` podría registrar con tenant nulo o equivocado.  
   **Corrección:** rechazar explícitamente la ejecución con una transacción externa, o transportar el tenant en el evento en vez de depender del estado global del contenedor.

CRITICA: OBJECIONES
````

PLAN_LISTO
