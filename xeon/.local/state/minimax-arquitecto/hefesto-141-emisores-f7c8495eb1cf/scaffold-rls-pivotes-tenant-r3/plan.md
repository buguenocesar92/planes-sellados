# Plan scaffold-rls-pivotes-tenant-r3 — agrupar los where del pivote, cerrar el upsert con columnas y destrabar el push

- Repo: `Hefesto-spa/hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-141-emisores`, rama `fix/import-emisores-datos`.
- Fecha: 2026-12-10. Arquitecto: Opus. Zona sensible (RLS, tenant): la PR queda abierta, sin merge.
- Slug anterior: `scaffold-rls-pivotes-tenant-r2` (APROBADO por Opus en `revision-1.md`, publicación bloqueada en su
  `bloqueo.md`). Este plan es su `r3`: no reescribe aquel.
- **Base del sellado: `3f36100f`** = HEAD actual. El arquitecto ya hizo el merge normal de `origin/develop`
  (`f61ce626`, Laravel 13.46) sobre `27111a7e` y corrió `composer install` (vendor = 13.46.0). La revisión de este
  slug cubre solo lo que agregan las tres tareas; lo anterior ya tiene APROBADO.

## Datos de cliente: no

## Diagnóstico

Medido hoy con `git -C /home/cesar/ai-worktrees/hefesto-141-emisores …` y el código en `3f36100f`:

1. **Hueco A — `soloDelTenantActual()` no agrupa los where del llamador.**
   `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:425-434` (nowdoc `PIVOTE_CONSULTA`) hace
   `$this->where($this->qualifyColumn(AlcanceDeTenant::CLAVE), $tenant)` al final de los `wheres` existentes. Con un
   `orWhere` previo, `->where('articulo_id', A)->orWhere('articulo_id', B)->delete()` compila
   `articulo_id = A OR (articulo_id = B AND tenant_id = ?)`: la fila de A **de otro tenant** se borra o se actualiza
   (update, delete, forceDelete, touch, increment*, decrement*, updateFrom y el `exists()` de updateOrInsert).
   `Eloquent\Builder::applyScopes()` solo anida los where cuando hay scopes globales, y el pivote no tiene ninguno.
   Además `forceDelete()` de Laravel 13.46 (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php:1565-1568`)
   es `$this->query->delete()`, sin `applyScopes`: por eso la corrección es agrupar a mano sobre `$this->getQuery()`
   (que es `$this->query`), no registrar un scope global.
2. **Hueco B — `upsert()` con `$update` en lista.** `AlcanceDeTenantEmitter.php:470-490` admite `$update` en lista de
   nombres si ninguno es la columna de tenant, y `exigirFilasDelTenantActual` solo mira las filas que se insertan. El
   `DO UPDATE` / `ON DUPLICATE KEY UPDATE` se aplica a la fila **que choca**, sin WHERE de tenant; en MariaDB el choque
   lo decide cualquier índice único (se ignora `$uniqueBy`), así que esa fila puede ser de otro tenant y recibe los
   valores excluidos. `vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4487` convierte
   `$update === []` en un `insert` simple: esa es la única forma de upsert que no puede escribir una fila ajena.
   Decisión: el upsert del pivote solo admite `$update === []`; `null` y cualquier lista o mapa no vacío se rechazan.
   El código generado no usa upsert (attach/sync/detach van por `insert`/`delete`).
3. **Push bloqueado por gitleaks.** El pre-push (`.githooks/pre-push:150-170`) llama a
   `~/Dev/scripts/strix-guard/strix-guard secreto "<sha> --not --remotes=origin" .`, que corre gitleaks con la config
   neutra `~/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml` (no lee el `.gitleaks.toml` del repo, que sí
   excluye `tests/`) sobre **cada commit no publicado**. Medido hoy: sale `rc=2` con dos `generic-api-key` en
   `tests/Generador/Importador/Emisores/CredencialesModeloTest.php:154` (entropías 3.62 y 3.57 de
   `'clave-sintetica-123'` y `'otra-sintetica-456'`), introducidos en el commit
   `d34ec432d207a3bc75d44086b28309af76048e98` (ancestro de HEAD, en ninguna rama remota).
   - Cambiar el valor en el árbol arregla el archivo, pero el commit `d34ec432` sigue en el rango que se escanea y la
     rama no se reescribe (sin rebase ni force-push). gitleaks lee `.gitleaksignore` de la raíz del repo escaneado
     (strix-guard hace `cd "$repo"`): es el mecanismo **ya documentado** del repo (`.gitleaksignore:1-10`, con
     «Cualquier huella nueva entra aquí con su justificación escrita») y su lista exacta la fija
     `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`. Se agrega la huella de ese commit con su
     justificación y se actualiza el test que fija la lista. No se toca `.gitleaks.toml` ni la allowlist del operador.
4. **Línea base (hoy, vendor 13.46.0):** `env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest
   tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php
   tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php` → todo verde (los avisos son `file_get_contents(.env)`:
   el worktree no tiene `.env`; no fallan la suite).
5. **Fixtures dorados:** ningún módulo de muestra tiene pivote de tenant: `PIVOTE_CONSULTA` no aparece en
   `tests/Generador/fixtures/**`; no cambian.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**: son dos correcciones locales en la misma clase emitida y un cambio de datos
  de prueba.

## Reglas para el constructor

- Lee primero `CLAUDE.md`, `AGENTS.md` y `.ai/rules/index.md` del repo.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Comandos con `env -C /home/cesar/ai-worktrees/hefesto-141-emisores …`; nunca `cd`.
- **TDD:** tests primero, `bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 <N> --rojo '<cmd>'` (el comando debe fallar), código, verde sin `--rojo`, commit.
- Un commit por tarea: `git -C /home/cesar/ai-worktrees/hefesto-141-emisores -c core.fsmonitor=false commit --only -m "<mensaje literal>" -- <rutas exactas>`. Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `SKIP_PREPUSH`, sin `core.hooksPath`.
- **Prohibido:** Docker/podman, `gh`, `git push`, `composer` (ya está instalado), leer `.env`, editar `verificacion.txt`, `reset --hard`, `stash`, borrar ramas, tocar `.gitleaks.toml`, `.githooks/`, `~/Dev/scripts/strix-guard/**`, `tests/Generador/fixtures/**`. Nada de `@phpstan-ignore`, `ignoreErrors`, `treatPhpDocTypesAsCertain`.
- Tests y escáneres por `~/bin/carga-segura <etiqueta> -- …`, en serie; timeout Bash 3 600 000 ms; no cortes una verificación a medias.
- Los bloques «Antes» deben aparecer literal una sola vez. Si no, o si un test contradice otro: escribe `bloqueo.md` y PARA.
- Solo se editan: `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`, `tests/Generador/Importador/Emisores/CredencialesModeloTest.php`, `.gitleaksignore`, `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`.

## Tarea 1 — Las escrituras en masa del pivote agrupan los where del llamador antes del tenant

**Test (agregar al final de `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`, tal cual):**

```php

it('una escritura en masa con orWhere no alcanza vínculos de otro tenant', function () {
    // La fila de t-a se crea por la vía base: el test actúa como t-b. El primer where casa con la fila ajena; sin
    // agrupar, el tenant quedaría solo en la rama del orWhere: `a OR (b AND tenant)`.
    DB::table('articulo_etiqueta')->insert(['tenant_id' => 't-a', 'articulo_id' => $this->articuloDeA->getKey(), 'etiqueta_id' => $this->etiquetaDeA->getKey()]);
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $antes = (array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first();
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery()
        ->where('articulo_id', $this->articuloDeA->getKey())
        ->orWhere('articulo_id', $this->articuloDeB->getKey());

    $consulta()->update(['etiqueta_id' => $this->etiquetaDeB->getKey()]);
    expect((array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first())->toBe($antes);

    // Sin agrupar, el exists() de updateOrInsert casaría la fila de t-a por la rama `articulo_id = A` y la
    // reapuntaría; agrupado, no casa nada y el insert exige el tenant actual.
    expect(fn () => $consulta()->updateOrInsert(['articulo_id' => $this->articuloDeA->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()], ['etiqueta_id' => $this->etiquetaDeB->getKey()]))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect((array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first())->toBe($antes);

    $consulta()->delete();
    expect((array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first())->toBe($antes)
        ->and(DB::table('articulo_etiqueta')->where('tenant_id', 't-b')->count())->toBe(0);

    $consulta()->forceDelete();
    expect((array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first())->toBe($antes)
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1);
});
```

**Rojo** (hoy el update reapunta la fila de t-a):

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 1 --rojo '~/bin/carga-segura r3-t1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php --filter="con orWhere no alcanza"'
```

**Código** — en `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, reemplazar:

Antes:
```php
    /**
     * Limita la escritura en masa a las filas del tenant actual (el pivote no tiene scope global de tenant). Sin
     * tenant, falla cerrada.
     */
    private function soloDelTenantActual(): static
    {
        $tenant = AlcanceDeTenant::tenantActual();
        if ($tenant === null) {
            throw new AuthorizationException('No hay tenant para el vínculo.');
        }
        $this->where($this->qualifyColumn(AlcanceDeTenant::CLAVE), $tenant);

        return $this;
    }
```

Después:
```php
    /**
     * Limita la escritura en masa a las filas del tenant actual (el pivote no tiene scope global de tenant). Las
     * condiciones del llamador se agrupan antes de agregar la del tenant: sin el grupo, un orWhere previo dejaría
     * `a OR (b AND tenant)` y alcanzaría filas de otro tenant. Se agrupa sobre la consulta base porque forceDelete
     * no aplica scopes. Sin tenant, falla cerrada.
     */
    private function soloDelTenantActual(): static
    {
        $tenant = AlcanceDeTenant::tenantActual();
        if ($tenant === null) {
            throw new AuthorizationException('No hay tenant para el vínculo.');
        }
        $consulta = $this->getQuery();
        if ($consulta->wheres !== []) {
            $grupo = $consulta->forNestedWhere();
            $grupo->wheres = $consulta->wheres;
            $grupo->bindings['where'] = $consulta->bindings['where'];
            $consulta->wheres = [];
            $consulta->bindings['where'] = [];
            $consulta->addNestedWhereQuery($grupo);
        }
        $this->where($this->qualifyColumn(AlcanceDeTenant::CLAVE), $tenant);

        return $this;
    }
```

**Verde:**

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 1 '~/bin/carga-segura r3-t1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```

**Formato** (antes del commit; Pint solo toca formato):

```bash
env -C /home/cesar/ai-worktrees/hefesto-141-emisores vendor/bin/pint generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 1 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```

**Commit:**

```bash
git -C /home/cesar/ai-worktrees/hefesto-141-emisores -c core.fsmonitor=false commit --only -m "fix(importador): las escrituras en masa del pivote agrupan los where del llamador antes del tenant, para que un orWhere no alcance vínculos de otro tenant" -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
```

## Tarea 2 — El upsert del pivote solo se admite sin columnas que actualizar

**Tests.** En `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`:

(a) Reemplazar:

Antes:
```php
it('un upsert en masa que no actualiza la columna de tenant sí pasa', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $legitimo = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->upsert([['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()]], ['articulo_id', 'etiqueta_id'], ['etiqueta_id']);
```

Después:
```php
it('un upsert en masa sin columnas que actualizar inserta el vínculo en el tenant actual', function () {
    $legitimo = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->upsert([['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()]], ['articulo_id', 'etiqueta_id'], []);
```

(b) Reemplazar (en el test «un insert o upsert en masa que crea un vínculo en otro tenant se rechaza»):

Antes:
```php
    expect(fn () => $consulta()->upsert([$ajena], ['articulo_id', 'etiqueta_id'], ['etiqueta_id']))
```

Después:
```php
    expect(fn () => $consulta()->upsert([$ajena], ['articulo_id', 'etiqueta_id'], []))
```

(c) Agregar al final del archivo, tal cual:

```php

it('un upsert en masa con columnas que actualizar se rechaza aunque no toquen la columna de tenant', function () {
    // El DO UPDATE / ON DUPLICATE KEY UPDATE se aplica a la fila que choca y no lleva WHERE de tenant; en MariaDB
    // choca con cualquier índice único. Solo se admite upsert sin columnas que actualizar (Laravel lo hace insert).
    DB::table('articulo_etiqueta')->insert(['tenant_id' => 't-a', 'articulo_id' => $this->articuloDeA->getKey(), 'etiqueta_id' => $this->etiquetaDeA->getKey()]);
    $antes = (array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first();
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery();
    $fila = ['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeA->getKey(), 'etiqueta_id' => $this->etiquetaDeA->getKey()];

    expect(fn () => $consulta()->upsert([$fila], ['articulo_id', 'etiqueta_id'], ['articulo_id']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->upsert([$fila], ['articulo_id', 'etiqueta_id'], ['etiqueta_id']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect((array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first())->toBe($antes)
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1);
});
```

**Rojo** (hoy la lista `['articulo_id']` pasa la guarda y no lanza):

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 2 --rojo '~/bin/carga-segura r3-t2 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php --filter="con columnas que actualizar se rechaza"'
```

**Código** — en `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, reemplazar:

Antes:
```php
    /**
     * Sin $update, Eloquent actualiza todas las columnas de la primera fila (la de tenant incluida). Con $update solo
     * se admiten nombres de columna (copian el valor excluido), nunca valores fijos: ver el comentario del bucle.
     *
     * @param  array<mixed, mixed>  $values
     * @param  array<mixed, mixed>|string  $uniqueBy
     * @param  array<mixed, mixed>|null  $update
     */
    public function upsert(array $values, $uniqueBy, $update = null): int
    {
        if ($update === null) {
            $primera = reset($values);
            PivoteDeTenant::exigirColumnasSinTenant(is_array($primera) ? array_keys($primera) : array_keys($values));
        } else {
            foreach ($update as $clave => $valor) {
                // Una clave de texto fija un valor arbitrario en la fila que choca, y el DO UPDATE / ON DUPLICATE KEY
                // UPDATE no lleva WHERE de tenant: podría reapuntar un vínculo de otro tenant. Solo se admite copiar
                // el valor excluido (clave entera), que sobre las columnas del conflicto no cambia nada.
                if (! is_int($clave)) {
                    throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
                }
                PivoteDeTenant::exigirColumnasSinTenant([$valor]);
            }
        }
        PivoteDeTenant::exigirFilasDelTenantActual($values);

        return parent::upsert($values, $uniqueBy, $update);
    }
```

Después:
```php
    /**
     * Solo se admite sin columnas que actualizar (`$update === []`): Laravel lo convierte en un insert, que exige el
     * tenant actual. Sin $update (todas las columnas) o con cualquier lista, el DO UPDATE / ON DUPLICATE KEY UPDATE
     * se aplica a la fila que choca, que no lleva WHERE de tenant y en MariaDB puede chocar por cualquier índice
     * único: podría escribir un vínculo de otro tenant. Falla cerrada.
     *
     * @param  array<mixed, mixed>  $values
     * @param  array<mixed, mixed>|string  $uniqueBy
     * @param  array<mixed, mixed>|null  $update
     */
    public function upsert(array $values, $uniqueBy, $update = null): int
    {
        if ($update !== []) {
            throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
        }
        PivoteDeTenant::exigirFilasDelTenantActual($values);

        return parent::upsert($values, $uniqueBy, $update);
    }
```

y en el docblock de la clase `PivoteDeTenantBuilder` (mismo archivo), reemplazar:

Antes:
```php
 * modelo. Aquí se cierra la columna de tenant (update, upsert, touch, increment, decrement, incrementEach,
 * decrementEach, updateOrInsert y updateFrom la rechazan con la misma puerta que el evento `updating`) y se limitan
 * las actualizaciones y borrados en masa a las filas del tenant actual (sin tenant, fallan cerradas). Los inserts en
```

Después:
```php
 * modelo. Aquí se cierra la columna de tenant (update, touch, increment, decrement, incrementEach, decrementEach,
 * updateOrInsert y updateFrom la rechazan con la misma puerta que el evento `updating`) y se limitan las
 * actualizaciones y borrados en masa a las filas del tenant actual; las condiciones del llamador se agrupan antes de
 * la del tenant (sin tenant, fallan cerradas). El upsert solo se admite sin columnas que actualizar ($update === []),
 * que Laravel convierte en insert. Los inserts en
```

**Verde:**

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 2 '~/bin/carga-segura r3-t2 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```

**Formato:**

```bash
env -C /home/cesar/ai-worktrees/hefesto-141-emisores vendor/bin/pint generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 2 'vendor/bin/pint --test generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```

**Commit:**

```bash
git -C /home/cesar/ai-worktrees/hefesto-141-emisores -c core.fsmonitor=false commit --only -m "fix(importador): el upsert del pivote solo se admite sin columnas que actualizar, porque la fila que choca puede ser de otro tenant y el DO UPDATE no lleva su WHERE" -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
```

## Tarea 3 — El test de credenciales usa valores de baja entropía y el commit histórico queda justificado en .gitleaksignore

**Test.** En `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`, reemplazar:

Antes:
```php
/**
 * .gitleaksignore silencia SOLO el fixture falso del test de redacción de obsidian-sync (1-dic). Cualquier huella
 * nueva tiene que entrar con su justificación, no a escondidas: este test fija la lista exacta.
 */
it('el .gitleaksignore solo contiene las tres huellas del fixture de obsidian-sync, con su justificación', function () {
```

Después:
```php
/**
 * .gitleaksignore silencia SOLO el fixture falso del test de redacción de obsidian-sync (1-dic) y el valor sintético
 * del test de credenciales del importador en el commit d34ec432 (10-dic). Cualquier huella nueva tiene que entrar con
 * su justificación, no a escondidas: este test fija la lista exacta.
 */
it('el .gitleaksignore solo contiene las huellas justificadas del fixture de obsidian-sync y del test de credenciales', function () {
```

y reemplazar:

Antes:
```php
    expect(implode("\n", $comentarios))->toContain('obsidian-sync')->toContain('fixture');
```

Después:
```php
    expect(implode("\n", $comentarios))->toContain('obsidian-sync')->toContain('fixture')->toContain('d34ec432');
```

y reemplazar:

Antes:
```php
        '6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282',
    ]);
```

Después:
```php
        '6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282',
        'd34ec432d207a3bc75d44086b28309af76048e98:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154',
    ]);
```

**Rojo** (los dos deben fallar; se registran por separado):

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 --rojo '~/bin/carga-segura r3-t3 -- vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 --rojo 'gitleaks dir -c /home/cesar/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml --no-banner --redact tests/Generador/Importador/Emisores/CredencialesModeloTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 --rojo '/home/cesar/Dev/scripts/strix-guard/strix-guard secreto "HEAD --not --remotes=origin" .'
```

**Código.**

(a) En `tests/Generador/Importador/Emisores/CredencialesModeloTest.php` (test «en una base real la credencial se
recupera, no se serializa y falla cerrado ante un valor sin cifrar», líneas 152-163): sustituir **todas** las
apariciones de `'clave-sintetica-123'` por `'aaaa-aaaa-aaaa'` (4: líneas 154, 157, 158, 160) y de
`'otra-sintetica-456'` por `'bbbb-bbbb-bbbb'` (2: líneas 154, 159), y reemplazar:

Antes:
```php
        ->and($integracion->toJson())->not->toContain('sintetica');
```

Después:
```php
        ->and($integracion->toJson())->not->toContain('aaaa-aaaa-aaaa')->not->toContain('bbbb-bbbb-bbbb');
```

Después de esto `grep -c sintetica tests/Generador/Importador/Emisores/CredencialesModeloTest.php` debe dar `0`.

(b) Agregar al final de `.gitleaksignore`, tal cual (con la línea en blanco inicial):

```text

# Valor sintético del test de credenciales del importador (commit d34ec432, CredencialesModeloTest.php:154): un texto
# inventado que el test cifra y descifra, no una credencial. El valor del árbol ya es de baja entropía; esta huella
# cubre solo ese commit del historial, que la rama no reescribe. Revisado el 10-dic de 2026.
d34ec432d207a3bc75d44086b28309af76048e98:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154
```

**Verde:**

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 '~/bin/carga-segura r3-t3 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 'gitleaks dir -c /home/cesar/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml --no-banner --redact tests/Generador/Importador/Emisores/CredencialesModeloTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 '/home/cesar/Dev/scripts/strix-guard/strix-guard secreto "HEAD --not --remotes=origin" .'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 '! grep -q sintetica tests/Generador/Importador/Emisores/CredencialesModeloTest.php'
```

**Formato:**

```bash
env -C /home/cesar/ai-worktrees/hefesto-141-emisores vendor/bin/pint tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 'vendor/bin/pint --test tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php'
```

**Commit:**

```bash
git -C /home/cesar/ai-worktrees/hefesto-141-emisores -c core.fsmonitor=false commit --only -m "test(importador): el test de credenciales usa valores de baja entropía y .gitleaksignore justifica la huella del commit d34ec432, para que el escaneo de secretos del push no confunda un dato de prueba con una credencial" -- .gitleaksignore tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php
```

Después del commit, repetir el escaneo con HEAD nuevo:

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 3 '/home/cesar/Dev/scripts/strix-guard/strix-guard secreto "HEAD --not --remotes=origin" .'
```

## Tarea final — Verificación

Todos con `final`, en este orden, de a uno, después de las tres tareas:

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final '~/bin/carga-segura r3-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/TestModuloEmitterTest.php tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/Importador/Emisores/PoliticaEmitterTest.php tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/Importador/ContratoIrTspTest.php tests/Generador/Importador/CompiladorTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final '~/bin/carga-segura r3-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'vendor/bin/pint --test generador/Importador tests/Generador/Importador tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(find tests/Generador/fixtures/emisores/academia -type f -printf "%P\n"); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'test "$(git diff --name-only 3f36100f HEAD | LC_ALL=C sort | tr "\n" " ")" = ".gitleaksignore generador/Importador/Emisor/AlcanceDeTenantEmitter.php tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'test "$(git rev-list --count 3f36100f..HEAD)" = 3'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'D="$(git diff 3f36100f HEAD)" && test -n "$D" && ! printf "%s\n" "$D" | grep -qE "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'L="$(git log --format=%B 3f36100f..HEAD)" && test -n "$L" && ! printf "%s\n" "$L" | grep -qiE "co-authored-by|generated with"'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final '/home/cesar/Dev/scripts/strix-guard/strix-guard secreto "HEAD --not --remotes=origin" .'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final '~/bin/carga-segura r3-redteam -- red-team-fuzzer --base 3f36100f .'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final '~/bin/carga-segura r3-patrones -- universal-pattern-detector --with-semgrep --base 3f36100f .'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'test -z "$(git status --porcelain | grep -v "^?? .superpowers/")"'
```

Salida esperada: todos `exit=0`. Si un escáner sale 1 con un hallazgo alto en una línea que añade el diff:
`bloqueo.md` con el hallazgo y PARA. `ModulosPortablesTest.php` (PostgreSQL) y los tests que necesitan `uv` quedan
para la CI de GitHub.

**Remoto (lo hace el arquitecto):** push, PR a `develop` y
`bash $S/verificar.sh scaffold-rls-pivotes-tenant-r3 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`.

## Fuera de alcance

- Push, PR, CI remota, revisión y merge (zona sensible: la PR queda abierta, sin merge).
- Lo que se salta Eloquent (`toBase()`, `DB::table()`, `newPivotQuery()`) y los extremos ajenos en escrituras en masa
  sobre MariaDB/SQLite: siguen fuera de alcance, como en el r2.
- Reescribir el historial para sacar `d34ec432` (rebase, force-push): no se hace; la huella justificada lo cubre.
- `.gitleaks.toml`, la allowlist del operador en strix-guard y el hook pre-push: no se tocan.
- Fixtures dorados: no cambian.

## Crítica opus ronda 1 (10-dic): resolución

1. Aplicada (reformulada en la ronda 2, punto 3): los controles con `!` ya no pueden quedar en verde si `git` falla.
2. Aplicada: Pint antes de cada commit y `pint --test` registrado en cada tarea.
3. Aplicada: `! grep -q sintetica …` registrado en el verde de la Tarea 3.
4. Aplicada: el docblock de `PivoteDeTenantBuilder` se actualiza en la Tarea 2 con un par Antes/Después literal.
5. **No aplicada, con motivo técnico.** El pivote de prueba solo tiene `tenant_id`, `articulo_id` y `etiqueta_id`, las
   tres con FK y `foreign_key_constraints => true` en SQLite. `touch(['etiqueta_id'])` escribe una fecha en
   `etiqueta_id` de la fila **propia** (que sí casa) y rompe la FK con `QueryException` antes de poder observar la fila
   ajena; `increment('articulo_id', 0)` sobre un uuid hace lo mismo cuando el uuid empieza por dígito (aritmética de
   SQLite sobre texto); `updateFrom` lanza `LogicException` en SQLite
   (`vendor/laravel/framework/src/Illuminate/Database/Query/Builder.php:4436-4437`: solo PostgreSQL lo compila).
   Los tres pasan por el mismo `soloDelTenantActual()` que el test ejercita con update, updateOrInsert, delete y
   forceDelete (este último por `$this->query`, el camino más directo). Un test que dependa de un error de FK no
   discrimina el hueco. (Ronda 2: updateOrInsert sí se puede probar sin romper FK; se agregó.)

## Crítica opus ronda 2 (10-dic): resolución

1. **Falso positivo.** Medido hoy: `gitleaks version` → `8.30.1` (`/home/cesar/.local/bin/gitleaks`), que tiene `dir`.
   Medido también: `gitleaks dir -c /home/cesar/Dev/scripts/strix-guard/lib/gitleaks-defaults.toml --no-banner --redact
   tests/Generador/Importador/Emisores/CredencialesModeloTest.php` → `leaks found: 2`, exit 1 (el rojo discrimina).
   Se conserva.
2. Aplicada: el test de la Tarea 1 cubre el `exists()` de updateOrInsert con atributos `(articuloDeA, etiquetaDeB)`,
   que no casan con la fila propia de t-b.
3. Aplicada: los dos controles con `!` capturan primero la salida (`D="$(git diff …)" && test -n "$D" && ! printf … | grep -q`),
   así un `git` que falla deja el control en rojo; el de atribución usa `3f36100f..HEAD` (la base sellada).

PLAN_LISTO
