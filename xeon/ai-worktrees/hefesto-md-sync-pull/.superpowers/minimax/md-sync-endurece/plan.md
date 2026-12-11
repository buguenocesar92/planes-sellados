# Plan md-sync-endurece — sin pull público de altas anónimas y sin oráculo de existencia anónimo

Worktree `~/ai-worktrees/hefesto-md-sync-pull` · rama `feature/md-sync-pull` · base `cc835d2`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico (auditoría del 27-nov, confirmado leyendo el código)

- **M-1.** `SyncEntityRegistry::pullMode` (`packages/hefesto-php/src/Declarativo/Sync/SyncEntityRegistry.php:84-112`)
  acepta `pull: public` en una entidad con `security.publicWritable: true` siempre que no tenga campos `pii`
  (`:107-110`). Un formulario público (contacto, denuncia) sin `pii` bien marcado queda con todas las altas de los
  demás descargables por cualquier anónimo vía `GET /api/v1/sync/pull`, incluidos los ids borrados (el pull quita el
  filtro de soft-delete, `SyncPullController.php:139`).
- **B-1.** En `SyncBatchProcessor::apply` (`SyncBatchProcessor.php:154-194`), un `create` anónimo autorizado por
  `anonymousAllowed` (`:269-272`, vía `authorized` `:243-247`) sobre un `record_id` que ya existe responde
  `record_exists` (`:170-172`): un anónimo puede preguntar si un id existe. Con usuario autenticado y permiso,
  `record_exists` se mantiene a propósito (test `SyncAuditoriaProcesadorTest.php:142`).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? **No.** Son dos validaciones puntuales.

## Contrato

- M-1: `pullMode` lanza `SyncMisconfigured` con un mensaje que contenga
  `public no admite una entidad publicWritable` cuando `$pull === 'public'` y `$manifest->security->publicWritable`.
  La comprobación va junto a la de `pii` (mismo bloque `PULL_PUBLIC`). `owned` y `shared` siguen permitidos con
  `publicWritable` (los filtra el dueño o la policy).
- B-1: en `apply`, si `$mutation->op === 'create'`, `$record !== null` y `$user === null`, la respuesta es
  `MutationResult::rejected($mutation->mutationId, 'forbidden')` (la misma que daría sin permiso), y no se anota en el
  libro nada que no se anote hoy para un rechazo. Con usuario, nada cambia.

## Tarea 1 — M-1: el registro rechaza `pull: public` sobre una entidad `publicWritable`

En `packages/hefesto-php/tests/Declarativo/Sync/SyncPullConfigTest.php`, agregar este test al final (copiar tal cual):

```php
it('M-1 rechaza pull public sobre una entidad publicWritable; owned y shared siguen permitidos', function () {
    $publica = self::variante('remate_cierre', 'RematePublicoEscribible', ['"publicWritable": false' => '"publicWritable": true']);

    expect(fn () => SyncEntityRegistry::fromConfig([
        ['manifest' => $publica, 'model' => RematePullCompartido::class, 'pull' => 'public'],
    ]))->toThrow(SyncMisconfigured::class, 'public no admite una entidad publicWritable');

    $registro = SyncEntityRegistry::fromConfig([
        ['manifest' => $publica, 'model' => RematePullCompartido::class, 'pull' => 'shared'],
    ]);
    expect($registro->findPullable('RematePublicoEscribible')?->pull)->toBe('shared');
});
```

Si `self::variante` exige que el texto reemplazado exista y `remate_cierre.ui.schema.json` tiene más de un
`"publicWritable": false` o lo escribe distinto, ajustar SOLO la clave del reemplazo al texto real del dorado
(`schemas/modulos/remate_cierre.ui.schema.json:13`) y anotarlo en `reporte.md`.

Verificación:
- `bash $S/verificar.sh md-sync-endurece 1 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncPullConfigTest.php'`
- `bash $S/verificar.sh md-sync-endurece 1 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync'`

## Tarea 2 — B-1: un anónimo no distingue un id existente

En `packages/hefesto-php/tests/Declarativo/Sync/SyncAuditoriaProcesadorTest.php`, agregar tras el bloque B-1 existente
(usa los helpers ya presentes `auditar`, `self::mutacion`, `self::ficha`; la entidad pública es la del dorado
`ficha_comercio`, cuyo nombre de entidad es el `entity` del manifiesto — usar el real si no es `FichaComercio`):

```php
it('B-1 un alta anónima sobre un id existente responde forbidden, no record_exists', function () {
    $primera = auditar([self::mutacion(30, 'FichaComercio', 'create', 7, self::ficha())], null);
    expect($primera[0]['status'])->toBe('applied');

    $segunda = auditar([self::mutacion(31, 'FichaComercio', 'create', 7, self::ficha(['sku' => 'XYZ-9999']))], null);

    expect($segunda[0]['status'])->toBe('rejected')
        ->and($segunda[0]['errors'])->toBe([['field' => '', 'rule' => 'forbidden']])
        ->and(DB::table('ficha_comercio')->count())->toBe(1)
        ->and(DB::table('ficha_comercio')->value('sku'))->toBe('ABC-1234');
});
```

Si la primera alta anónima no queda `applied` en este entorno de test por una razón ajena (p. ej. `require_policy`),
sembrar el registro con `DB::table('ficha_comercio')->insert(...)` usando las columnas que crea
`SyncTestCase::setUp` y conservar la aserción sobre la segunda; anotarlo en `reporte.md`. El test existente
«B-1 con permiso, la existencia se sigue informando» debe seguir en verde sin cambios.

Verificación:
- `bash $S/verificar.sh md-sync-endurece 2 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/SyncAuditoriaProcesadorTest.php'`
- `bash $S/verificar.sh md-sync-endurece 2 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest'`

## Tarea 3 — README

`packages/hefesto-php/README.md` (sección del pull/sync): una frase por cambio — `pull: public` no se admite con
`publicWritable`; un alta anónima sobre un id existente responde `forbidden`.

Verificación: `bash $S/verificar.sh md-sync-endurece 3 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Sync/ReadmeSyncTest.php && grep -n "publicWritable" README.md'`

## Tarea final

- `bash $S/verificar.sh md-sync-endurece final 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
  (si el paquete no tiene phpstan propio, correr el de la raíz: `vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test`).
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh … final`.
- Commits locales por tarea, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- B-2 de la auditoría (columna de dueño declarada como campo del manifiesto): no hay concepto de columna de dueño en
  el registro; queda documentado en el reporte del arquitecto, no se implementa.
- `SyncPullController.php`, el cliente móvil, data-py, la config del CI.
- Cualquier archivo fuera de `packages/hefesto-php/src/Declarativo/Sync/{SyncEntityRegistry,SyncBatchProcessor}.php`,
  los dos tests nombrados y `packages/hefesto-php/README.md`.

PLAN_LISTO
