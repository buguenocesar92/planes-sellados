## Datos de cliente: no

# nucleo-comun-r9c: Tarea 4 de r9b (fila de otro tenant), con la clave del índice en sus tests; resto de los 6 hallazgos de la revisión de Codex sobre #212 (tenant del outbox, mensajes sin handler, PII en excepciones, correo con espacios, fixture cifrado, fila de otro tenant)

## Diagnóstico (léelo primero)

**Por qué r9c.** nucleo-comun-r9b corrió el 4-dic entre las 11:26 y las 11:39. Las Tareas 1, 2 y 3 quedaron en verde y commiteadas (`bde7e04a`, `e0a5d5de`, `986ff605`). El rojo de la Tarea 4 lo rechazó su propio comando, con razón: en `TenantTest`, dos casos fallaban con `blind_index_key_missing` y no por la guarda de tenant. `TenantTest` no configura la clave del índice ciego, y `TieneCamposBuscables` calcula el hash en `saving`, que corre antes que `updating`. Así que `update(['correo' => …])` lanzaba antes de llegar a la guarda, y lo mismo habría pasado en el verde, también en la guarda «fila propia». Fue un error del plan. Los tests sin commitear quedaron en `/home/cesar/ai-worktrees/_planes/apartado-comun-r9b-t4.diff`, el árbol volvió a `986ff605` y el bloqueo quedó como `../nucleo-comun-r9b/bloqueo-plan-t4-clave-indice-1139.md`. r9c es la Tarea 4 de r9b, y los tres casos de `TenantTest` configuran la clave del índice. El diagnóstico de abajo sigue valiendo; las Tareas 1 a 3 ya están hechas.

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

## Crítica de r9c: Codex, 4-dic (agy sin sesión, 4-dic)

Veredicto literal en el anexo del final.

1. **Falla abierta sin `tenant_id` cargado o con tenant vacío.** Corregida: la guarda usa `getRawOriginal` y lanza si el tenant resuelto es nulo o vacío, o si el original no es un string no vacío. Hay tests del `select` parcial y del tenant vacío.
2. **`saveQuietly`, `updateQuietly` y `deleteQuietly` saltan los eventos.** Fuera de alcance (ver «Fuera de alcance»).
3. **No se fija el contrato de `TenantAjeno`.** Corregida: los tests exigen el mensaje exacto y que herede de `ViolacionDeTenant`.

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
bash $S/verificar.sh nucleo-comun-r9c 4 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 986ff605 HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 4: una fila de otro tenant no se guarda ni se borra (y su transición se revierte sin historial)

Rutas: `presets/modulos/comun/src/Tenancy/PerteneceATenant.php`, `presets/modulos/comun/src/Tenancy/TenantAjeno.php` (nuevo), `tests/Generador/Modulos/Comun/TenantTest.php`, `tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php`.

**Tests (primero).** En `TenantTest.php`, agrega `use Hefesto\Modulos\Comun\Busqueda\IndiceDeBusqueda;` y `use Hefesto\Modulos\Comun\Tenancy\TenantAjeno;` (`ViolacionDeTenant` ya está importado), y al final estos cuatro casos. Cada uno configura la clave del índice ciego en su primera línea: `correo` es buscable, y sin clave el `saving` de `TieneCamposBuscables` lanza antes que la guarda de tenant.

```php
it('una fila de otro tenant traida sin scope no se puede guardar ni borrar', function () {
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('t', 32))]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    Arranque::conTenant('A');
    $ajena = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAB1');
    expect(fn () => $ajena->update(['correo' => 'a@ejemplo.cl']))->toThrow(TenantAjeno::class, 'El registro pertenece a otro tenant.')
        ->and(fn () => $ajena->delete())->toThrow(TenantAjeno::class, 'El registro pertenece a otro tenant.')
        ->and(new TenantAjeno('x'))->toBeInstanceOf(ViolacionDeTenant::class);
    $fila = DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAB1')->first(['tenant_id', 'correo']);
    expect($fila->tenant_id)->toBe('B')->and($fila->correo)->toBeNull();
});

it('una fila propia se guarda y se borra como siempre', function () {
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('t', 32))]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    Arranque::conTenant('A');
    $propia = ModeloDePrueba::query()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1');
    $propia->update(['correo' => 'a@ejemplo.cl']);
    expect(ModeloDePrueba::query()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1')->correo)->toBe('a@ejemplo.cl');
    $propia->delete();
    expect(DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAA1')->exists())->toBeFalse();
});

it('sin tenant resuelto tampoco se guarda una fila traida sin scope', function (?string $tenant) {
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('t', 32))]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    Arranque::conTenant($tenant);
    $fila = ModeloDePrueba::withoutGlobalScopes()->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAA1');
    expect(fn () => $fila->update(['correo' => 'x@ejemplo.cl']))->toThrow(TenantAjeno::class);
})->with(['nulo' => [null], 'vacio' => ['']]);

it('una fila traida sin tenant_id en el select tampoco se guarda', function () {
    config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('t', 32))]]);
    app()->forgetInstance(IndiceDeBusqueda::class);
    Arranque::conTenant('A');
    $parcial = ModeloDePrueba::withoutGlobalScopes()->select(['id', 'estado', 'rut', 'rut_hash', 'correo', 'correo_hash'])->findOrFail('01JAAAAAAAAAAAAAAAAAAAAAB1');
    expect(fn () => $parcial->update(['correo' => 'a@ejemplo.cl']))->toThrow(TenantAjeno::class);
    expect(DB::table('com_pruebas')->where('id', '01JAAAAAAAAAAAAAAAAAAAAAB1')->value('correo'))->toBeNull();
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
- En `PerteneceATenant::bootPerteneceATenant`, después del chequeo de `TenantInmutable` en `updating` (que queda primero y tal cual), y en un `static::deleting` nuevo: toma `$original = $model->getRawOriginal('tenant_id')` y `$actual = app(ResolutorDeTenant::class)->tenantActual()`, y lanza `new TenantAjeno('El registro pertenece a otro tenant.')` si `$actual` es `null` o `''`, si `$original` no es un string no vacío (por ejemplo, porque la fila se trajo con un `select` sin `tenant_id`) o si `$original !== $actual`. Falla cerrado. El mensaje no lleva ningún tenant ni id.
- En el docblock del trait, una viñeta: en `updating` y `deleting`, una fila de otro tenant (traída con `withoutGlobalScopes`) lanza `TenantAjeno`.
- No toques `packages/hefesto-php` ni `RegistrarTransicion.php`: con esta guarda, la transición sobre una fila ajena se revierte dentro de su transacción y `StateTransitioned` no se despacha.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh nucleo-comun-r9c 4 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/comun/src/Tenancy)" || { echo "Tenancy tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9c-rojo4 -- ./vendor/bin/pest tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php --filter "otro tenant traida sin scope|sin tenant resuelto tampoco|sin tenant_id en el select|transicion sobre una fila de otro tenant" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +5 failed(, [0-9]+ warnings?)? \(" "$o.l" && test "$(grep -cE "not thrown[.]" "$o.l")" -ge 5 && ! grep -qF "blind_index_key_missing" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantTest > it una fila de otro tenant traida sin scope no se puede guardar ni borrar" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Comun.TenantTest > it sin tenant resuelto tampoco se guarda una fila traida sin scope" "$o.l")" = 2 && grep -qE "FAILED +Tests.Generador.Modulos.Comun.TenantTest > it una fila traida sin tenant_id en el select tampoco se guarda" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Comun.HistorialDeTransicionesTest > it una transicion sobre una fila de otro tenant se rechaza y no deja historial" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh nucleo-comun-r9c 4 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura nc9c-suite -- ./vendor/bin/pest tests/Generador/Modulos/Comun/CantidadRangoTest.php tests/Generador/Modulos/Comun/DineroYCantidadTest.php tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php tests/Generador/Modulos/Comun/HistorialDeTransicionesTest.php tests/Generador/Modulos/Comun/IdempotenciaTest.php tests/Generador/Modulos/Comun/IndiceDeBusquedaTest.php tests/Generador/Modulos/Comun/OutboxTest.php tests/Generador/Modulos/Comun/ParidadRegexpReplaceTest.php tests/Generador/Modulos/Comun/TenantArquitecturaTest.php tests/Generador/Modulos/Comun/TenantTest.php tests/Generador/Modulos/Comun/ArranqueNoDesplazaAComposerTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-comun-r9c 4 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh nucleo-comun-r9c 4 './vendor/bin/pint --test presets/modulos/comun/src tests/Generador/Modulos/Comun'
```

Criterios de aceptación:
- **Rojo:** exactamente 5 fallos, por nombre (el del dataset cuenta dos: tenant nulo y vacío). «una fila propia se guarda y se borra como siempre» pasa ya en HEAD: es una guarda y no está en el filtro. Los cinco fallan porque la escritura ajena no lanza (`… not thrown.`). El rojo admite que `TenantAjeno` todavía no exista (Pest lo trata como mensaje esperado y falla igual); no admite errores de sintaxis, de base de datos ni de `APP_KEY`.
- **Verde:** la suite de comun, con los mismos archivos que nucleo-comun-r8c, sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **PHPStan y pint:** salen con 0.

Commit: `fix(comun): una fila de otro tenant no se guarda ni se borra, y su transición se revierte sin historial`

## Verificación final

- `bash $S/verificar.sh nucleo-comun-r9c final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-comun-r9c final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-comun-r9c final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/nucleo-comun-r2` (PR #212), en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh nucleo-comun-r9c final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR.

## Revisión

Zona sensible (tenant y PII). Construye Codex por la opción B, así que no revisa Codex. Revisa Claude (`ARQUITECTO_CADENA=claude,claude-api`, `ARQ_REPLAN_AUTO=0`). Copilot no tiene cuota mensual (402) y Gemini no tiene sesión (agy sin sesión, 4-dic). Después, Codex vuelve a revisar en solo lectura todo #212 contra su pedido de revisión, para cerrar su `REVISION: CAMBIOS`.

## Fuera de alcance

- `saveQuietly`, `updateQuietly` y `deleteQuietly`: se saltan los eventos a propósito, igual que `withoutGlobalScopes`. El candado de arquitectura sobre esas APIs en los módulos va con `comun-tenant-update-masivo`.

- `packages/hefesto-php` (`HasDeclarativeStateMachine::newModelQuery`): el paquete es genérico. La guarda de tenant va en comun (Tarea 4).
- Escrituras masivas con `withoutGlobalScopes()->…->update()/delete()` del query builder: no disparan eventos. Sin `withoutGlobalScopes`, el `TenantScope` ya acota esas escrituras al tenant resuelto, y `TenantArquitecturaTest` prohíbe el update masivo de `tenant_id`. Quitar el scope es una decisión explícita de quien escribe el código. Un candado de arquitectura sobre `withoutGlobalScopes` en los módulos va en su propio carril (`comun-tenant-update-masivo`, ya en cola).
- Eventos after-commit de una transacción **externa** a la entrega: `procesarPendientes` corre desde un job o un comando, fuera de toda transacción. Un handler que abra su propia transacción la confirma dentro del contexto del mensaje, así que sus eventos after-commit ven ese tenant. Queda escrito en el docblock de `procesarPendientes` (Tarea 1).
- El texto de `ultimo_error` del outbox: hoy guarda la excepción del handler, y los handlers son código de la aplicación. Que un handler no ponga datos personales en sus excepciones queda escrito en el docblock de `alRecibir` (Tarea 1). Separar el error operativo del detalle requiere decidir dónde se guarda ese detalle; va en su propio carril si Brain lo pide.
- El modo de entrega del outbox (lotes, orden, concurrencia entre workers).
- Otros normalizadores del índice.
- La rama de caja (#226): integra este cambio por merge y su CI lo comprueba. Si algún test de caja guarda una fila de otro tenant a propósito, va en un carril de caja.

## Anexo: veredicto literal de Codex (4-dic, agy sin sesión, 4-dic)

Archivo `critica-codex.txt`, sha256 `e49cb62964fa3bcca1da4c1b506da2dade32516e249446ad185d8655db221a97`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
Encontré estas objeciones reales:

1. **La guarda puede fallar abierto si `tenant_id` no fue seleccionado.**  
   **Dónde:** plan, implementación, línea 127; `PerteneceATenant.php:50-54`; `HasAttributes.php:2123-2142`.  
   **Por qué:** `getOriginal('tenant_id')` devuelve `null` si la columna no está cargada. Con `withoutGlobalScopes()->select(['id', 'estado'])` y tenant actual `null`, la comparación `null !== null` es falsa y `save()` puede modificar la fila ajena. Además, `TenantScope` considera `null` y `''` como “sin tenant” (`TenantScope.php:24-28`). Los tests siempre cargan todas las columnas.  
   **Corrección:** fallar si el tenant actual es `null`/vacío o si el original no contiene un `tenant_id` válido; usar `getRawOriginal()` y comprobar presencia. Añadir tests con `select()` parcial y tenant vacío.

2. **`saveQuietly`, `updateQuietly` y `deleteQuietly` evitan la protección.**  
   **Dónde:** plan, implementación, líneas 127-129; Laravel `Model.php:1216-1223`, `1404-1406`, `1834-1836`.  
   **Por qué:** la solución depende exclusivamente de eventos `updating`/`deleting`, pero esas APIs ejecutan el guardado dentro de `withoutEvents()`. Una fila cargada sin scopes puede cruzar tenants mediante esas operaciones; los tests solo cubren `update()` y `delete()`.  
   **Corrección:** ejecutar la validación desde una ruta no suprimible (`save`/`delete`) o sobrescribir explícitamente las variantes `quietly`; añadir cobertura para ambas.

3. **Los tests no protegen el contrato de seguridad de `TenantAjeno`.**  
   **Dónde:** plan, líneas 82-85, 104 y 117; implementación, línea 127.  
   **Por qué:** solo se verifica la clase de excepción. Una implementación podría incluir el tenant o el ID de la fila en el mensaje y todos los tests pasarían, aunque el propio plan exige que no se filtren esos datos. Tampoco se comprueba que herede de `ViolacionDeTenant`, pese a que los hermanos sí lo verifican en `TenantTest.php:94-96`.  
   **Corrección:** afirmar mensaje exacto (`El registro pertenece a otro tenant.`), ausencia de tenant/ID y `toBeInstanceOf(ViolacionDeTenant::class)`.

No encontré un problema de sintaxis con los flags de Pest usados.

CRITICA: OBJECIONES
````

PLAN_LISTO
