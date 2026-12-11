# Plan: aprobación del responsable en los textos legales (portal-aprobacion-responsable)

## Datos de cliente: no

El plan no contiene datos de clientes ni de personas: solo textos de prueba sintéticos y rutas del repo.

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-aprobacion-responsable` · rama
`feature/aprobacion-responsable`, creada el 4-dic desde `origin/develop` (058e5d2). Integración: PR a `develop`,
**merge normal** (no squash), sin borrar la rama. Este `plan.md` no se versiona en el PR.

Origen: decisión de César (4-dic, vía Brain y dev-8e). Hoy el panel dice «Aprobado por abogado» y «Marcar
aprobación del abogado», pero quien aprueba es César como responsable. El panel debe decir «Aprobación del
responsable» y registrar **qué tipo de aprobador** dio la aprobación (abogado o responsable), con la misma
inmutabilidad que el resto de la aprobación. Debe entrar antes del despliegue del portal, en el mismo release.

Semántica que NO cambia: aprobado = `approved_by_lawyer_at` no nulo. La vista pública, la API pública,
`legal:verificar`, el candado del registro y `TextosLegales` siguen igual. **No se renombra ninguna columna**: la
migración es aditiva.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**. Siempre
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS`, `SKIP=` ni ninguna variable `*_OMITIR`.
- No leer `.env`. No tocar nada fuera de este worktree (ni la skill del arquitecto, ni `~/.local/state/`).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`**: si la cola no
  avanza, espera.
- No cambies dependencias. No cambies textos públicos (`lang/`, `resources/views/`, `config/asistente/`).
- Los tests de aceptación se copian **tal cual**; no se debilitan para que pasen. Los únicos tests existentes que se
  pueden tocar son los que este plan nombra, y solo como dice.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Si algo del plan es imposible, escribe `.superpowers/minimax/portal-aprobacion-responsable/bloqueo.md` con el
  motivo exacto y el error literal, y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más: sin `run`, `compose`, `network`, `inspect`, `logs` ni `exec` a otros
contenedores, y nunca `docker` invocado por ti directamente. La credencial que lee el guion nunca se imprime ni se
copia a `verificacion.txt`, logs o `reporte.md`.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, `ps`/`/proc` para mirar procesos ajenos, `printenv` de otros procesos, archivos de
  `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`.
- Prohibido editar a mano `verificacion.txt`; solo lo escribe `verificar.sh`. No se borra ni reescribe ninguna entrada.
- El motor de pruebas es el comando literal de cada `verificar.sh` de este plan. No hay alternativas.

## Régimen del 2-dic (manda sobre cualquier otro comando)

En local solo: tests de **un archivo** por `carga-segura`, el rojo y el verde de cada tarea, y Pint en modo
correctivo sobre los archivos tocados. Nada de suites por carpeta, suite completa, `phpstan`, `npm`, Playwright ni
E2E: lo cubre el CI del PR, que registra el arquitecto.

Comando de test del carril, por archivo (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>` abajo):

```
~/bin/carga-segura portal-aprobresp-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-aprobacion-responsable sistema_def_aprobresp_test <ARCHIVO>
```

`pest.sh` corre sobre MariaDB (los triggers existen) y con `--fail-on-incomplete --fail-on-skipped`. Ninguna línea
verde puede decir «(0 assertions)».

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada registro:
`bash $S/verificar.sh portal-aprobacion-responsable <N|final> [--rojo] '<comando literal>'`.

## Diagnóstico

(develop 058e5d2)

1. `app/Filament/Resources/LegalDocumentResource.php`:
   - `:69`: columna `IconColumn::make('approved_by_lawyer_at')->label('Aprobado por abogado')`.
   - `:82`: infolist `TextEntry::make('approved_by_lawyer_at')->label('Aprobado por abogado')`.
   - `:93`: acción `->label('Marcar aprobación del abogado')`.
   - `:97`: `->modalDescription('Confirma que el abogado aprobó EXACTAMENTE este texto …')`.
   - `:98-100`: el modal solo pide `nota`. `:104`: `$record->aprobar((string) $data['nota'], $autor)`.
   - `:105-107`: la auditoría `legal_document.approve` no dice quién aprobó.
   - Docblocks `:29-33` y `:89` hablan del abogado.
2. `app/Models/LegalDocument.php`:
   - `:52`: `CAMPOS_DE_APROBACION = ['approved_by_lawyer_at', 'approved_note', 'approved_by_user_id']`.
   - `:67-80` (`creating`) anula los campos de aprobación.
   - `:82-92` (`updating`) solo permite cambiar esos campos y solo si la fila no estaba aprobada.
   - `:98-109`: `aprobar(string $nota, ?int $porUsuario)`, sin tipo de aprobador.
3. `database/migrations/2026_10_06_140000_legal_documents_inmutable_en_la_base.php:22-31`: el trigger
   `legal_documents_sin_reescritura` congela fecha, nota y usuario de la aprobación; no conoce ninguna columna nueva.
   Su copia SQL de producción está en `docs/migraciones/2026-10-06-r5.sql:35`.
4. `tests/Feature/Seguridad/RevisionFinalR5RondaDosTest.php:50-63`: toda migración desde `2026_10_03` debe aparecer
   como `VALUES ('<nombre>'` en algún `docs/migraciones/*.sql` (producción no migra sola).
5. Llamadas a `aprobar()` que hay que actualizar: `tests/Pest.php:123` (helper `documentoLegal`),
   `tests/Feature/Seguridad/RevisionFinalR5Test.php:118`, `database/seeders/DemoPortalSeeder.php:75`.
   `tests/Feature/Admin/TextosLegalesPanelTest.php:54` llama a la acción solo con `nota`.
6. La API pública (`app/Support/ApiPublica/Recursos/DocumentosLegalesPublicos.php:56-66`) arma la respuesta campo
   por campo; no debe empezar a exponer el tipo de aprobador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una columna más con un enum respaldado (`BackedEnum` de PHP,
  como `app/Enums/CommandStatus.php`) y la misma regla de inmutabilidad existente. Un patrón no agregaría nada.

## Tarea 1: el tipo de aprobador en el modelo y en la base

Archivos: `app/Enums/TipoDeAprobador.php` (nuevo),
`database/migrations/2026_12_04_100000_add_approver_kind_to_legal_documents_table.php` (nuevo),
`docs/migraciones/2026-12-04-legal-approver-kind.sql` (nuevo), `app/Models/LegalDocument.php`, `tests/Pest.php`,
`tests/Feature/Seguridad/RevisionFinalR5Test.php`, `database/seeders/DemoPortalSeeder.php` y
`tests/Feature/Legal/AprobacionDelResponsableTest.php` (nuevo).

Criterios:
- `enum TipoDeAprobador: string` en `App\Enums`, con exactamente `Abogado = 'abogado'` y
  `Responsable = 'responsable'`, en ese orden; `etiqueta(): string` ('Abogado', 'Responsable') y
  `static opciones(): array<string, string>` (valor ⇒ etiqueta).
- Migración aditiva: `approver_kind` `string(20)`, `nullable`, después de `approved_by_user_id`. Sin renombrar ni
  borrar nada, sin relleno de filas. En MySQL/MariaDB, `DROP TRIGGER IF EXISTS legal_documents_sin_reescritura` y se
  vuelve a crear con lo mismo de hoy **más**:
  - dentro de la condición de fila ya aprobada: `OR NOT (NEW.approver_kind <=> OLD.approver_kind)` → `SIGNAL
    SQLSTATE '45000' SET MESSAGE_TEXT = 'legal_documents es inmutable'`;
  - un segundo `IF`: si `OLD.approved_by_lawyer_at IS NULL` y (se aprueba con `NEW.approver_kind` nulo o fuera de
    la lista, **o** queda sin aprobar con `NEW.approver_kind` no nulo) → `SIGNAL SQLSTATE '45000'
    SET MESSAGE_TEXT = 'legal_documents: tipo de aprobador invalido'`.
  - un tercer `IF`: si `OLD.approved_by_lawyer_at IS NULL`, `NEW.approved_by_lawyer_at IS NOT NULL` y
    `NEW.approved_note` es nulo o `TRIM(NEW.approved_note) = ''` → `SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT =
    'legal_documents: aprobacion sin nota'` (la misma obligación que `aprobar()`; el usuario puede ser nulo, como hoy
    en el seeder y los tests).
  - «Fuera de la lista» se compara **en binario**, para que `ABOGADO` o `'abogado '` (colación sin distinción de
    mayúsculas y con relleno de espacios) no pasen: `BINARY NEW.approver_kind NOT IN (BINARY 'abogado', BINARY
    'responsable')`.
  - Trigger nuevo `legal_documents_aprobador_al_insertar` `BEFORE INSERT`: si `NEW.approver_kind IS NOT NULL` y
    (`NEW.approved_by_lawyer_at IS NULL` o está fuera de la lista binaria) → mismo `SIGNAL` 'legal_documents: tipo de
    aprobador invalido'. Un `INSERT` directo de una fila aprobada con `approver_kind` nulo sigue siendo posible (igual
    que hoy un `INSERT` directo aprobado): es el estado de las filas anteriores a la migración y queda fuera del
    contrato de este carril; el modelo nunca lo produce porque `creating` anula la aprobación.
  - `down()`, en este orden: `DROP TRIGGER IF EXISTS legal_documents_aprobador_al_insertar`, `DROP TRIGGER IF EXISTS
    legal_documents_sin_reescritura`, recrear este último **exactamente** como está en `2026_10_06_140000`, y recién
    después `dropColumn('approver_kind')`.
  - Las filas aprobadas antes de esta migración quedan con `approver_kind` nulo y siguen inmutables (`NULL <=> NULL`).
- `docs/migraciones/2026-12-04-legal-approver-kind.sql`: mismo formato que
  `docs/migraciones/2026-11-17-contact-messages-email-index.sql` (cabecera, `CREATE TABLE IF NOT EXISTS migrations`,
  el SQL de la migración, el trigger entre `DELIMITER $$` y `DELIMITER ;` como en `2026-10-06-r5.sql:35`, y el
  `INSERT INTO migrations … VALUES ('2026_12_04_100000_add_approver_kind_to_legal_documents_table', @lote)`). El SQL
  de los dos triggers debe ser el mismo que el de la migración (lo comprueba un test de abajo).
- Modelo: `approver_kind` entra en `CAMPOS_DE_APROBACION`, en el `@property` (`TipoDeAprobador|null`), en `casts()`
  como `TipoDeAprobador::class`, y `creating` lo anula. `updating` lanza `LogicException` con un mensaje que contiene
  `tipo de aprobador` si la fila queda aprobada sin tipo, o sin aprobar con tipo; la regla «una aprobación no se
  deshace ni se reescribe» cubre la columna nueva sin cambios. `aprobar(string $nota, ?int $porUsuario,
  TipoDeAprobador $tipo)`: el tipo es obligatorio (sin valor por omisión) y se guarda en el mismo `update`.
  `aprobado()` no cambia.
- Llamadas existentes: `tests/Pest.php:123`, `RevisionFinalR5Test.php:118` y `DemoPortalSeeder.php:75` pasan
  `TipoDeAprobador::Responsable` como tercer argumento, y cada uno de esos tres archivos agrega
  `use App\Enums\TipoDeAprobador;`. Nada más cambia en ellos.

Test de aceptación: crear `tests/Feature/Legal/AprobacionDelResponsableTest.php` **tal cual**:

```php
<?php

use App\Enums\TipoDeAprobador;
use App\Models\LegalDocument;
use App\Support\Legal\TextosLegales;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

/**
 * Aprobación de textos legales con tipo de aprobador (4-dic): el panel registra si
 * aprobó el responsable o un abogado. Aprobado sigue siendo approved_by_lawyer_at no
 * nulo; el tipo es obligatorio al aprobar e inmutable después, en el modelo y en la base.
 */
uses(RefreshDatabase::class);

it('el tipo de aprobador solo admite abogado o responsable', function () {
    expect(array_map(fn (TipoDeAprobador $t): string => $t->value, TipoDeAprobador::cases()))->toBe(['abogado', 'responsable'])
        ->and(TipoDeAprobador::opciones())->toBe(['abogado' => 'Abogado', 'responsable' => 'Responsable']);
});

it('aprobar exige el tipo de aprobador y lo guarda', function () {
    $parametros = (new ReflectionMethod(LegalDocument::class, 'aprobar'))->getParameters();

    expect($parametros)->toHaveCount(3)
        ->and((string) $parametros[2]->getType())->toBe(TipoDeAprobador::class)
        ->and($parametros[2]->isOptional())->toBeFalse();

    $doc = documentoLegal('tos', aprobado: false);
    $doc->aprobar('Aprobado por el responsable en el panel', null, TipoDeAprobador::Responsable);

    expect($doc->refresh()->aprobado())->toBeTrue()
        ->and($doc->approver_kind)->toBe(TipoDeAprobador::Responsable);
});

it('una aprobación sin tipo, con un tipo desconocido o un tipo sin aprobación se rechaza en el modelo y en la base', function () {
    $doc = documentoLegal('tos', aprobado: false);

    expect(fn () => $doc->update(['approved_by_lawyer_at' => now(), 'approved_note' => 'x']))
        ->toThrow(LogicException::class, 'tipo de aprobador');

    $doc->refresh();

    expect(fn () => $doc->update(['approver_kind' => TipoDeAprobador::Abogado]))
        ->toThrow(LogicException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_by_lawyer_at' => now(), 'approved_note' => 'x']))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_by_lawyer_at' => now(), 'approved_note' => 'x', 'approver_kind' => 'notario']))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_by_lawyer_at' => now(), 'approved_note' => 'x', 'approver_kind' => 'ABOGADO']))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_by_lawyer_at' => now(), 'approved_note' => 'x', 'approver_kind' => 'abogado ']))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approver_kind' => 'responsable']))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_by_lawyer_at' => now(), 'approver_kind' => 'responsable']))
        ->toThrow(QueryException::class, 'sin nota')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approved_by_lawyer_at' => now(), 'approved_note' => '   ', 'approver_kind' => 'responsable']))
        ->toThrow(QueryException::class, 'sin nota');

    $doc->refresh();

    expect($doc->aprobado())->toBeFalse()
        ->and($doc->approver_kind)->toBeNull();
});

it('el tipo de aprobador es inmutable después de aprobar, en el modelo y en la base', function () {
    $doc = documentoLegal('tos', aprobado: false);
    $doc->aprobar('Aprobado por el responsable', null, TipoDeAprobador::Responsable);
    $doc->refresh();

    expect(fn () => $doc->update(['approver_kind' => TipoDeAprobador::Abogado]))->toThrow(LogicException::class);

    $doc->refresh();

    expect(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approver_kind' => 'abogado']))
        ->toThrow(QueryException::class, 'inmutable')
        ->and(fn () => DB::table('legal_documents')->where('id', $doc->id)->update(['approver_kind' => null]))
        ->toThrow(QueryException::class, 'inmutable')
        ->and(fn () => $doc->aprobar('otra vez', null, TipoDeAprobador::Abogado))
        ->toThrow(LogicException::class);

    expect($doc->refresh()->approver_kind)->toBe(TipoDeAprobador::Responsable);
});

it('una versión nueva nace sin aprobar ni tipo, aunque se lo pasen, y vuelve a cerrar el candado', function () {
    documentoLegal('privacy');
    documentoLegal('logo_notice');
    documentoLegal('tos', publicado: now()->subMinutes(5));

    expect(app(TextosLegales::class)->aprobados())->toBeTrue();

    $v2 = LegalDocument::query()->create([
        'kind' => 'tos',
        'version' => 'v2',
        'body_md' => "# tos\n\nVersión nueva.",
        'published_at' => now()->subMinute(),
        'approved_by_lawyer_at' => now(),
        'approver_kind' => 'responsable',
    ])->refresh();

    expect($v2->aprobado())->toBeFalse()
        ->and($v2->approver_kind)->toBeNull()
        ->and(app(TextosLegales::class)->vigente('tos')?->is($v2))->toBeTrue()
        ->and(app(TextosLegales::class)->aprobados())->toBeFalse()
        ->and(app(TextosLegales::class)->pendientes())->toBe(['tos']);
});

it('una fila aprobada antes de la migración (tipo nulo) sigue aprobada e inmutable', function () {
    $id = DB::table('legal_documents')->insertGetId([
        'kind' => 'tos',
        'version' => 'v1',
        'body_md' => 'texto heredado',
        'sha256' => hash('sha256', 'texto heredado'),
        'published_at' => now()->subDay(),
        'approved_by_lawyer_at' => now()->subHour(),
        'approved_note' => 'aprobación anterior a la migración',
        'approved_by_user_id' => null,
        'approver_kind' => null,
        'created_at' => now(),
        'updated_at' => now(),
    ]);
    $doc = LegalDocument::query()->findOrFail($id);

    expect($doc->aprobado())->toBeTrue()
        ->and($doc->approver_kind)->toBeNull()
        ->and(fn () => DB::table('legal_documents')->where('id', $id)->update(['approver_kind' => 'responsable']))
        ->toThrow(QueryException::class, 'inmutable')
        ->and(fn () => $doc->update(['approver_kind' => TipoDeAprobador::Responsable]))
        ->toThrow(LogicException::class);

    expect(LegalDocument::query()->findOrFail($id)->approver_kind)->toBeNull();
});

it('un INSERT directo no puede traer un tipo inválido ni un tipo sin aprobación', function () {
    $fila = fn (array $extra): array => [
        'kind' => 'tos', 'version' => 'v9', 'body_md' => 'x', 'sha256' => hash('sha256', 'x'),
        'published_at' => now(), 'created_at' => now(), 'updated_at' => now(), ...$extra,
    ];

    expect(fn () => DB::table('legal_documents')->insert($fila(['approver_kind' => 'responsable'])))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->insert($fila(['approved_by_lawyer_at' => now(), 'approved_note' => 'x', 'approver_kind' => 'notario'])))
        ->toThrow(QueryException::class, 'tipo de aprobador')
        ->and(fn () => DB::table('legal_documents')->insert($fila(['approved_by_lawyer_at' => now(), 'approved_note' => 'x', 'approver_kind' => 'Responsable'])))
        ->toThrow(QueryException::class, 'tipo de aprobador');

    expect(LegalDocument::query()->count())->toBe(0);
});

it('el SQL de producción trae la columna y los mismos triggers que la migración', function () {
    $sql = (string) file_get_contents(base_path('docs/migraciones/2026-12-04-legal-approver-kind.sql'));
    $migracion = (string) file_get_contents(base_path('database/migrations/2026_12_04_100000_add_approver_kind_to_legal_documents_table.php'));
    $normalizar = fn (string $s): string => (string) preg_replace('/\s+/', ' ', $s);

    expect($sql)->toContain("VALUES ('2026_12_04_100000_add_approver_kind_to_legal_documents_table'")
        ->toMatch('/alter table `?legal_documents`? add `?approver_kind`? varchar\(20\)/i')
        ->toContain('DROP TRIGGER IF EXISTS legal_documents_sin_reescritura')
        ->toContain('CREATE TRIGGER legal_documents_sin_reescritura')
        ->toContain('CREATE TRIGGER legal_documents_aprobador_al_insertar');

    foreach (['NOT (NEW.approver_kind <=> OLD.approver_kind)', "BINARY NEW.approver_kind NOT IN (BINARY 'abogado', BINARY 'responsable')", 'legal_documents: tipo de aprobador invalido', 'legal_documents: aprobacion sin nota'] as $fragmento) {
        expect($normalizar($sql))->toContain($fragmento)
            ->and($normalizar($migracion))->toContain($fragmento);
    }
});

it('la API pública no expone nada de la aprobación', function () {
    documentoLegal('tos');

    $contenido = mb_strtolower((string) $this->getJson('/api/v1/publico/resources/legal')->assertOk()->getContent());

    expect($contenido)->not->toContain('approver')
        ->not->toContain('aprobador')
        ->not->toContain('responsable')
        ->not->toContain('abogado');
});
```

Nota: `documentoLegal()` (helper de `tests/Pest.php`) aprueba con `TipoDeAprobador::Responsable` después de esta
tarea; `TextosLegales::pendientes()` es público (`app/Support/Legal/TextosLegales.php`).

Verificación:
- Rojo: `bash $S/verificar.sh portal-aprobacion-responsable 1 --rojo '<PEST tests/Feature/Legal/AprobacionDelResponsableTest.php>'`
  (falla: no existe `TipoDeAprobador`).
- Verde: `bash $S/verificar.sh portal-aprobacion-responsable 1 '<PEST tests/Feature/Legal/AprobacionDelResponsableTest.php>'` → 0.
- Verde de regresión, cada uno con su línea: `<PEST tests/Feature/Legal/TextosLegalesTest.php>`,
  `<PEST tests/Feature/Seguridad/RevisionFinalR5Test.php>`, `<PEST tests/Feature/Seguridad/RevisionFinalR5RondaDosTest.php>`
  (incluye el candado de `docs/migraciones`) y `<PEST tests/Feature/ApiPublica/LegalTest.php>` (lista exacta de
  atributos de la API) → 0.
- Commit con `--only --` los archivos de la tarea.

## Tarea 2: el panel dice «Aprobación del responsable» y pide el tipo

Archivos: `app/Filament/Resources/LegalDocumentResource.php` y `tests/Feature/Admin/TextosLegalesPanelTest.php`.

Criterios:
- `:69` columna y `:82` infolist: label `'Aprobación del responsable'`. `:93` acción: `'Marcar aprobación del
  responsable'`. `:97` descripción del modal: `'Confirma que EXACTAMENTE este texto (esta versión y esta huella) quedó
  aprobado, y por quién: el responsable o un abogado. No se puede deshacer: un cambio posterior es una versión
  nueva.'` Los docblocks `:29-33` y `:89` dejan de decir «abogado» como único aprobador.
- El modal agrega, antes de `nota`, `Select::make('tipo_aprobador')->label('Quién aprobó')
  ->options(TipoDeAprobador::opciones())->required()`, que rechaza valores fuera de las opciones.
- La acción llama `$record->aprobar((string) $data['nota'], $autor, TipoDeAprobador::from((string)
  $data['tipo_aprobador']))` y agrega `'aprobador' => <valor del tipo>` a los datos de `legal_document.approve`.
- El infolist agrega `TextEntry::make('approver_kind')->label('Tipo de aprobador')` con la etiqueta del enum y
  placeholder `'—'`.
- Test existente: en `tests/Feature/Admin/TextosLegalesPanelTest.php:54`, el `callAction` pasa además
  `'tipo_aprobador' => 'abogado'`. Es el único cambio permitido en los tests existentes de ese archivo.

Test de aceptación: agregar al final de `tests/Feature/Admin/TextosLegalesPanelTest.php` **tal cual** (y
`use App\Enums\TipoDeAprobador;` y
`use App\Filament\Resources\LegalDocumentResource\Pages\ListLegalDocuments;` arriba):

```php
it('el modal exige el tipo de aprobador y lo registra en la auditoría', function () {
    $tos = documentoLegal('tos', aprobado: false);

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->callAction('aprobar', ['nota' => 'Aprobado por el responsable en el panel'])
        ->assertHasActionErrors(['tipo_aprobador' => 'required']);

    expect($tos->refresh()->aprobado())->toBeFalse();

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->callAction('aprobar', ['nota' => 'Aprobado por el responsable en el panel', 'tipo_aprobador' => 'notario'])
        ->assertHasActionErrors(['tipo_aprobador']);

    expect($tos->refresh()->aprobado())->toBeFalse();

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->callAction('aprobar', ['nota' => 'Aprobado por el responsable en el panel', 'tipo_aprobador' => 'responsable'])
        ->assertHasNoActionErrors();

    expect($tos->refresh()->aprobado())->toBeTrue()
        ->and($tos->approver_kind)->toBe(TipoDeAprobador::Responsable)
        ->and(PortalAudit::query()->where('action', 'legal_document.approve')->sole()->data)
        ->toMatchArray(['tipo' => 'tos', 'version' => 'v1', 'aprobador' => 'responsable']);
});

it('el panel dice «Aprobación del responsable» y ya no habla del abogado', function () {
    $tos = documentoLegal('tos', aprobado: false);

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertActionHasLabel('aprobar', 'Marcar aprobación del responsable')
        ->assertSee('Aprobación del responsable')
        ->assertSee('Tipo de aprobador')
        ->assertDontSee('Aprobado por abogado')
        ->assertDontSee('aprobación del abogado');

    Livewire::actingAs($this->cesar)->test(ListLegalDocuments::class)
        ->assertSee('Aprobación del responsable')
        ->assertDontSee('Aprobado por abogado');
});

it('el modal explica qué se confirma y ofrece responsable y abogado', function () {
    $tos = documentoLegal('tos', aprobado: false);

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->mountAction('aprobar')
        ->assertActionMounted('aprobar')
        ->assertMountedActionModalSee('Confirma que EXACTAMENTE este texto (esta versión y esta huella) quedó aprobado, y por quién: el responsable o un abogado.')
        ->assertMountedActionModalSee('Quién aprobó')
        ->assertMountedActionModalDontSee('Confirma que el abogado aprobó');
});

it('también se puede registrar la aprobación de un abogado', function () {
    $tos = documentoLegal('tos', aprobado: false);

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->callAction('aprobar', ['nota' => 'Aprobado por la abogada X por correo', 'tipo_aprobador' => 'abogado'])
        ->assertHasNoActionErrors();

    expect($tos->refresh()->aprobado())->toBeTrue()
        ->and($tos->approver_kind)->toBe(TipoDeAprobador::Abogado)
        ->and(PortalAudit::query()->where('action', 'legal_document.approve')->sole()->data)->toMatchArray(['aprobador' => 'abogado']);
});

it('una versión aprobada muestra quién la aprobó y no ofrece aprobar de nuevo', function () {
    $tos = documentoLegal('tos');

    Livewire::actingAs($this->cesar)->test(ViewLegalDocument::class, ['record' => $tos->getRouteKey()])
        ->assertActionHidden('aprobar')
        ->assertSee('Responsable');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh portal-aprobacion-responsable 2 --rojo '<PEST tests/Feature/Admin/TextosLegalesPanelTest.php>'`.
- Verde: `bash $S/verificar.sh portal-aprobacion-responsable 2 '<PEST tests/Feature/Admin/TextosLegalesPanelTest.php>'` → 0.
- Commit con `--only -- app/Filament/Resources/LegalDocumentResource.php tests/Feature/Admin/TextosLegalesPanelTest.php`.

## Verificación final (la registras tú, salvo el CI)

- `bash $S/verificar.sh portal-aprobacion-responsable final './vendor/bin/pint --format agent app/Enums/TipoDeAprobador.php app/Models/LegalDocument.php app/Filament/Resources/LegalDocumentResource.php database/migrations/2026_12_04_100000_add_approver_kind_to_legal_documents_table.php database/seeders/DemoPortalSeeder.php tests/Pest.php tests/Feature/Legal/AprobacionDelResponsableTest.php tests/Feature/Admin/TextosLegalesPanelTest.php tests/Feature/Seguridad/RevisionFinalR5Test.php'`
  → 0, y `git status --porcelain` sin cambios después (Pint en modo correctivo). Si Pint cambia algo, commit aparte
  con `--only --` esos archivos y se repite la línea hasta que no cambie nada.
- `bash $S/verificar.sh portal-aprobacion-responsable final '~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh portal-aprobacion-responsable final '~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .'` → 0.
- El arquitecto abre el PR a `develop` y registra el CI de GitHub con `ci-github.sh` (PHPStan y suite completa).

## Fuera de alcance

- Renombrar `approved_by_lawyer_at` u otra columna, o rellenar el tipo de aprobaciones anteriores.
- Textos públicos (`resources/views/sitio/legal.blade.php`, pie, `lang/`), mensajes de `legal:verificar`
  (`app/Console/Commands/VerificarTextosLegales.php`), `CargarBorradoresLegales` y los docblocks fuera del recurso y
  del modelo: no cambian de semántica en este carril.
- Rechazar por `INSERT` directo una fila aprobada con `approver_kind` nulo o sin nota (estado de las filas anteriores a
  la migración; el modelo nunca lo produce). El trigger `BEFORE INSERT` de este carril solo cubre el tipo.
- Validar al guardar los textos de `site_contents` (carril aparte del panel).

## Crítica del plan (excepción de Brain, 4-dic)

DeepSeek y Copilot en enfriamiento; gemini fuera de la cadena por regla de Brain (4-dic: agy desde el arnés rota el
token de César). Crítica de Codex (`codex exec -s read-only`, log sha256 697fb0cb5e0763060def55f8566c960950703a62e65894df4db6f3d0793495a5): 7 objeciones, todas
incorporadas antes de sellar:
1. `down()` en orden: triggers nuevos fuera, trigger viejo recreado, columna al final.
2. Test explícito de una fila aprobada antes de la migración (tipo nulo, inmutable).
3. Trigger: nota obligatoria al aprobar, comparación binaria del tipo, `BEFORE INSERT` para el tipo; el INSERT
   directo aprobado con tipo nulo queda explícitamente fuera de alcance.
4. Test de API sin «approver/aprobador/responsable/abogado» y regresión de `ApiPublica/LegalTest.php`.
5. Test de la descripción del modal (`mountAction`) y de la aprobación como abogado.
6. Imports de `TipoDeAprobador` explícitos en los tres archivos existentes.
7. Test que exige en el SQL de producción la columna y los mismos fragmentos de trigger que la migración.

Veredicto literal de Codex: «CRITICA: OBJECIONES». Sellado con `ARQ_CRITICA_PLAN=0` por la excepción de Brain;
agy sin sesión, 4-dic.

PLAN_LISTO
