# Plan scaffold-rls-pivotes-tenant-r2 — cerrar los dos huecos del pivote de tenant y revisar la rama completa

- Repo: `Hefesto-spa/hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-141-emisores`, rama `fix/import-emisores-datos`.
- Fecha: 2026-12-10. Arquitecto: Opus (carril c05). Zona sensible (RLS, tenant, credenciales cifradas): la PR queda abierta, sin merge.
- **Base del sellado: `8b0321ca655caa2be13d2ec341715f1e7d660e09`** (= `git merge-base HEAD origin/develop`, medido hoy; `origin/develop` no avanzó desde entonces: `git rev-list --count 8b0321ca..origin/develop` = 0). Se sella con esa base a propósito: **ninguno de los 14 commits de la rama tiene un APROBADO de arquitecto** (ver Diagnóstico), así que la revisión de este slug cubre la rama entera, no solo la tarea nueva.
- **Sellado:** `sellar` escribe `git rev-parse HEAD` en `$STATE/base.txt` (`claude-arquitecto.sh:732`) y `revisar` lee la base solo de ahí (`:1138`). Para fijar `8b0321ca` sin mover HEAD (el worktree tiene un archivo sucio que se conserva), el arquitecto, justo después de `sellar` y antes de construir, corre `printf '%s\n' 8b0321ca655caa2be13d2ec341715f1e7d660e09 > ~/.local/state/minimax-arquitecto/hefesto-141-emisores-f7c8495eb1cf/scaffold-rls-pivotes-tenant-r2/base.txt`. Si vuelve a sellar, repite el `printf`; resellar borra las revisiones previas.
- Slug anterior: `scaffold-rls-pivotes-tenant` (sellado 8-dic, tareas 1-3 construidas, sin revisión de modelo). Este plan es su `r2`: no reescribe aquel.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) con `git -C /home/cesar/ai-worktrees/hefesto-141-emisores …`:

1. **La rama.** `git log --oneline origin/develop..HEAD` = 14 commits (`556f45ca` … `1c9ad3a5`), behind 0. `git diff --shortstat 8b0321ca HEAD` = 60 archivos, +4821/−81. Contiene, en este orden:
   - 2 commits del RLS r5 (`556f45ca`, `c641b673`, cherry-pick de `fix/rls-falla-cerrado-fk-tenant`; ese slug quedó CERRADO hoy como «cubierto por fix/import-emisores-datos»);
   - 6 commits de credenciales-r2 (`b7d783a3` … `6c4f763f`, cherry-pick de `fix/import-credenciales`; CERRADO hoy como cubierto);
   - 3 commits de `i141-fix-emisores-datos` (`c1d272ed`, `f52e5e11`, `af9b1f7f`);
   - 3 commits de `scaffold-rls-pivotes-tenant` (`791c57eb`, `49cd2e17`, `1c9ad3a5`).
   Ninguna de esas ramas tiene push ni PR (`gh pr list --head …` vacío). Esta PR es la única vía de integración y es atómica.
2. **Estado de revisión.** `claude-arquitecto.sh estado`: `scaffold-rls-pivotes-tenant` ronda 0 sin revisión; `i141-fix-emisores-datos` ronda 1 = `revision-1.md` **CAMBIOS** solo por compuertas mecánicas (sin modelo). RLS r5 y credenciales-r2: ronda 0. Nadie aprobó nada de la rama.
3. **Objeciones de `i141-fix-emisores-datos/revision-1.md` y cómo se resuelven aquí:**
   - (1) «la lista de 22 archivos contra `git merge-base HEAD origin/develop`» y (2) «`rev-list --count` = 3»: fallaban porque `origin/develop` no trae RLS r5 ni credenciales. **Resolución:** este plan no usa esos checks; su verificación usa la base fija `8b0321ca` y comprueba la lista de archivos de **esta** ronda contra `1c9ad3a5` (el HEAD de partida).
   - (3) «Tarea 0 sin verificación en verde»: aquel plan tenía una Tarea 0 que por diseño no se registraba. **Resolución:** este plan no tiene Tarea 0; todo lo que se verifica pasa por `verificar.sh`.
4. **«Tarea 4 en rojo» y el archivo sucio (`dirty=1`).** `git status` muestra modificado sin commitear `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` (+26/−1). Es trabajo de este mismo carril (no ajeno): el rojo quedó registrado como `tarea=4 rojo=1 exit=1` al final de `.superpowers/minimax/scaffold-rls-pivotes-tenant/verificacion.txt`, pero ese plan no tiene Tarea 4 (por eso se rehace aquí). El diff (instantánea en el blob `05840704937ce358bad6a223a212f0a743cf5433`) hace tres cosas:
   - cambia el test existente `un vínculo no se puede mover a otro tenant por la vía en masa` (`PivoteDelMismoTenantTest.php:318-327`) para que la consulta vaya a la tabla real `articulo_etiqueta` (`->getModel()->setTable('articulo_etiqueta')->newQuery()`), no a la tabla por defecto del modelo;
   - agrega `un vínculo no se puede mover a otro tenant por la vía de un upsert en masa` (`:341-349`) — **rojo hoy**: `Exception "Illuminate\Auth\Access\AuthorizationException" not thrown.` (línea 347);
   - agrega `la emisión rechaza un pivote cuyos extremos aislados tienen la clave de tenant del mismo tipo pero de anchos distintos` (`:351-362`) — **rojo hoy**: `Exception "Generador\Importador\Emisor\ErrorDeEmision" not thrown.` (línea 361).
   Medido hoy: `env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` → `Tests: 2 failed, 24 warnings (74 assertions)`. Los 24 avisos son `file_get_contents(…/.env): Failed to open stream` (el worktree no tiene `.env`): del entorno, no fallan la suite.
5. **Causa del hueco del upsert (y de sus parientes).** `generador/Importador/Emisor/AlcanceDeTenantEmitter.php:328-357` (`PIVOTE_CONSULTA`) emite `PivoteDeTenantBuilder`, que solo sobrescribe `update()`. En Laravel 13.45.0 (`composer.lock`), `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php` tiene otras escrituras en masa que van directo a `toBase()` sin pasar por `update()` de Eloquent: `upsert()` (`:1340`, si `$update` es null actualiza **todas** las columnas de la primera fila, tenant incluido), `touch()` (`:1367`), `increment()` (`:1398`), `decrement()` (`:1413`), `incrementEach()` (`:1427`) y `decrementEach()` (`:1441`). Cualquiera de ellas puede escribir la columna de tenant del vínculo y moverlo a otro tenant en SQLite/MariaDB (en PostgreSQL lo frena la RLS con `WITH CHECK`). Además la puerta `exigirColumnaDeTenantIntacta()` (`AlcanceDeTenantEmitter.php:272-277`) compara la clave **exacta** con `array_key_exists`: `'articulo_etiqueta.tenant_id'` o `'TENANT_ID'` (SQLite y MariaDB no distinguen mayúsculas en nombres de columna) la esquivan.
6. **Causa del hueco de anchos.** `generador/Importador/Emisor/MigracionPortableEmitter.php:357-380` (`campoDeTenant`) solo compara `$campo->tipo`; la columna del pivote se emite con el ancho del primer extremo (`columnaDeTenant`, `:383-395`: `string('{$n}', longitud ?? 255)` / enum con `largoDeEnum`). Si un extremo usa `string(36)` y el otro `string(64)`, el pivote queda con 36 y un tenant de 64 caracteres no cabe (o se trunca en MariaDB sin modo estricto): la FK compuesta y el `WITH CHECK` dejan de coincidir.
7. **Entorno.** `vendor/` y `schemas/typespec/node_modules/` existen. `data-py/.venv` NO está en el repo (movido a `/home/cesar/.local/state/hefesto-141-emisores/traslado/data-py-venv` para que `revisar` no se niegue por enlaces simbólicos fuera del repo): las pruebas de data-py usan `UV_PROJECT_ENVIRONMENT` apuntando ahí. No hay `pdo_pgsql` en este host: lo de PostgreSQL lo cubre la CI de GitHub.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos arreglos de causa: ampliar la misma puerta única que ya existe (`exigirColumnaDeTenantIntacta`) a las demás escrituras en masa del constructor de consultas, y comparar el ancho además del tipo. No hay tres variantes que justifiquen una abstracción nueva.

## Reglas para el constructor

- Lee primero `CLAUDE.md`, `AGENTS.md` y `.ai/rules/index.md` del repo (y las reglas cuyas globs cubran `generador/**` y `tests/**`).
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren con la raíz del worktree como directorio (`env -C /home/cesar/ai-worktrees/hefesto-141-emisores …`; no uses `cd`, un hook lo bloquea).
- **TDD obligatorio:** primero escribes los tests de la tarea, después `bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 1 --rojo '<comando>'` (tiene que salir 0, es decir, el test falla), después el código, después el verde sin `--rojo`.
- Un commit por tarea, con `git -c core.fsmonitor=false commit --only -- <rutas exactas>` y el mensaje literal del plan. Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `SKIP_PREPUSH`, sin `core.hooksPath`.
- **Prohibido:** Docker/podman, `gh`, `git push`, red (salvo la que use `uv` desde su caché), leer `.env` o credenciales, subir `CARGA_MAX*`, editar/mover/copiar `verificacion.txt` (solo lo escribe `verificar.sh`), `git reset --hard`, `git stash`, borrar ramas o worktrees, tocar `.github/`, `.githooks/`, `tests/Generador/fixtures/**`, `presets/**`, `schemas/**`, `data-py/**` o la skill. Nada de `@phpstan-ignore`, `ignoreErrors` ni `treatPhpDocTypesAsCertain`.
- Tests, PHPStan y escáneres solo por `~/bin/carga-segura <etiqueta> -- …`, de a uno, en serie. Si una verificación larga corre por la herramienta Bash, timeout de 3 600 000 ms o segundo plano; nunca la cortes a medias.
- Si `verificacion.txt` de este slug tiene un `### VERIFICAR inicio` sin `fin`, no lo toques: escribe `bloqueo.md` y PARA.
- Los tests de aceptación se copian **tal cual**. Si un test te parece contradictorio con otro o con el código, o un bloque «Antes» no aparece literal una sola vez, **para y escribe `bloqueo.md`** con el detalle. No adaptes nada.
- Solo se editan estos tres archivos: `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, `generador/Importador/Emisor/MigracionPortableEmitter.php`, `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`.

## Tarea 1 — La puerta del tenant del pivote cubre todas las escrituras en masa y el pivote rechaza claves de anchos distintos

**Pasos**

1. Comprueba el punto de partida: `git symbolic-ref HEAD` = `refs/heads/fix/import-emisores-datos`, `git rev-parse HEAD` = `1c9ad3a5…`, `git diff --cached --quiet` (índice limpio) y `git hash-object tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` = `05840704937ce358bad6a223a212f0a743cf5433` (el archivo con los cambios sin commitear del Diagnóstico 4). Si cualquiera difiere: `bloqueo.md` y PARA. Esos cambios **se conservan**: son parte de esta tarea y entran en su commit.
2. `tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php`: agrega **al final del archivo**, tal cual, los catorce tests del bloque «Tests nuevos» de abajo.
3. Rojo, dos veces y en este orden (los dos tienen que salir 0, es decir, el comando falla):
   - archivo entero: `bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 1 --rojo '~/bin/carga-segura r2-rojo-1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'`
   - solo los tests nuevos que deben estar en rojo (sin el de regresión ni los dos que ya estaban en rojo), para que el rojo discrimine: `bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 1 --rojo 'out="$(~/bin/carga-segura r2-rojo-1b -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped --filter="nombra la columna de tenant entre|incremento o decremento en masa|incremento en masa sobre|touch en masa|calificada o con otras|expresión cruda|updateOrInsert|updateFrom|crea un vínculo en otro tenant|no alcanza vínculos de otro tenant" tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php 2>&1)"; printf "%s\n" "$out"; ! printf "%s" "$out" | grep -qE "Tests: +10 failed"'` — sale 0 solo si **exactamente los diez** tests nuevos fallan (si el filtro no encontrara ninguno, no hay «10 failed» y el rojo no se registra).
4. `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, constante `PIVOTE` (la clase emitida `PivoteDeTenant`): reemplaza el método `exigirColumnaDeTenantIntacta` (`:264-277`, con su docblock) por los tres métodos del bloque «Código: PivoteDeTenant» de abajo. Motivo: una sola puerta que reconoce la columna de tenant aunque venga calificada con la tabla, entre comillas o con otras mayúsculas, y que acepta una lista de nombres (lo que necesitan upsert, increment y touch).
5. En el docblock de la clase `PivoteDeTenant` (`AlcanceDeTenantEmitter.php:239-240`), reemplaza estas dos líneas exactas:
   ```
    * Al actualizar, la columna de tenant no se puede cambiar. Solo cubre lo que pasa por Eloquent: un insert directo con
    * el query builder no dispara el hook.
   ```
   por estas tres (cada línea empieza con un espacio y ` * `, como el resto del docblock):
   ```
    * Al actualizar, la columna de tenant no se puede cambiar. Solo cubre lo que pasa por Eloquent: un insert directo
    * (toBase(), DB::table(), newPivotQuery() de la relación) no dispara el hook ni pasa por PivoteDeTenantBuilder; en
    * PostgreSQL lo frenan la RLS y las FK compuestas del pivote, en MariaDB y SQLite no.
   ```
6. Mismo archivo, constante `PIVOTE_CONSULTA` (`:328-357`): reemplaza el contenido completo del nowdoc (entre `<<<'PHP'` y `PHP;`) por el bloque «Código: PivoteDeTenantBuilder» de abajo. Motivo: `upsert`, `touch`, `increment`, `decrement`, `incrementEach` y `decrementEach` del constructor de Eloquent van a `toBase()` sin pasar por `update()`.
7. `generador/Importador/Emisor/MigracionPortableEmitter.php`, método `campoDeTenant` (`:357-380`): justo después del `if ($campo->tipo !== $propio->tipo) { throw … tipos distintos … }` (`:370-372`) agrega:
   ```php
            if ($this->columnaDeTenant($pivote, $campo) !== $this->columnaDeTenant($pivote, $propio)) {
                throw new ErrorDeEmision("Los dos extremos aislados del pivote {$pivote} tienen claves de tenant de anchos distintos.");
            }
   ```
   y en el docblock del método cambia `tienen que usar claves de tenant del mismo tipo.` por `tienen que usar claves de tenant del mismo tipo y del mismo ancho (la columna emitida tiene que ser idéntica).` Motivo: la columna del pivote se emite con el ancho del primer extremo; si el otro es más ancho, sus tenants no caben.
8. Formato: `vendor/bin/pint generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php` (solo esos tres).
9. Verde (ver «Verificación»). Commit.

**Código: PivoteDeTenant** (reemplaza `exigirColumnaDeTenantIntacta` y su docblock; va dentro del nowdoc `PIVOTE`, mismo sangrado de 4 espacios)

```php
    /**
     * La columna de tenant del vínculo no se escribe a mano: la pone el modelo con el tenant del contexto (hook
     * `creating`). Es la única puerta y la usan los caminos que podrían cambiarla: el evento `updating` del pivote
     * y su constructor de consultas, que cierra las escrituras en masa (por query builder no se disparan los
     * eventos del modelo).
     *
     * @param  array<mixed, mixed>  $columnas  las columnas del vínculo que se quieren escribir (nombre => valor)
     */
    public static function exigirColumnaDeTenantIntacta(array $columnas): void
    {
        self::exigirColumnasSinTenant(array_keys($columnas));
    }

    /**
     * Igual que exigirColumnaDeTenantIntacta, pero con una lista de nombres de columna (upsert, increment, touch).
     * Falla cerrada: un nombre que no es texto (una expresión cruda, una clave numérica) no se puede comprobar y se
     * rechaza.
     *
     * @param  array<mixed, mixed>  $nombres
     */
    public static function exigirColumnasSinTenant(array $nombres): void
    {
        foreach ($nombres as $nombre) {
            if (! is_string($nombre) || self::esLaColumnaDeTenant($nombre)) {
                throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
            }
        }
    }

    /**
     * Las filas que se insertan en masa (insert, insertOrIgnore, insertGetId, la parte que inserta de upsert y
     * updateOrInsert) tienen que traer la columna de tenant con el tenant actual. Es el mismo camino del modelo al
     * crear el vínculo (performInsert llama insert con la columna ya fijada por fijarTenant), así que attach, sync y
     * comoTenant siguen pasando.
     *
     * @param  array<mixed, mixed>  $filas  una fila (nombre => valor) o una lista de filas
     */
    public static function exigirFilasDelTenantActual(array $filas): void
    {
        if ($filas === []) {
            return; // un insert vacío no escribe nada (el padre devuelve true o 0)
        }
        $tenant = AlcanceDeTenant::tenantActual();
        if ($tenant === null) {
            throw new AuthorizationException('No hay tenant para el vínculo.');
        }
        $primera = reset($filas);
        $lista = is_array($primera) ? $filas : [$filas];
        foreach ($lista as $fila) {
            $valores = [];
            foreach (is_array($fila) ? $fila : [] as $columna => $valor) {
                if (! is_string($columna)) {
                    throw new AuthorizationException('No se puede crear un vínculo en otro tenant.');
                }
                if (self::esLaColumnaDeTenant($columna)) {
                    $valores[] = $valor;
                }
            }
            if (count($valores) !== 1 || ! is_scalar($valores[0]) || (string) $valores[0] !== $tenant) {
                throw new AuthorizationException('No se puede crear un vínculo en otro tenant.');
            }
        }
    }

    /**
     * Reconoce la columna de tenant aunque venga calificada con la tabla, entre comillas, con otras mayúsculas o
     * como ruta JSON (`tenant_id->x` escribe la columna entera).
     */
    private static function esLaColumnaDeTenant(string $columna): bool
    {
        $partes = explode('.', explode('->', $columna)[0]);
        $ultima = trim((string) end($partes), " \t\n\r\0\x0B\"`[]");

        return strcasecmp($ultima, AlcanceDeTenant::CLAVE) === 0;
    }
```

**Código: PivoteDeTenantBuilder** (contenido completo del nowdoc `PIVOTE_CONSULTA`)

```php
<?php

declare(strict_types=1);

namespace __ESPACIO__\Scopes;

use Closure;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Query\Builder as QueryBuilder;
use Illuminate\Support\Arr;
use Illuminate\Support\Collection;

/**
 * Consulta del pivote de tenant: las escrituras en masa del constructor de Eloquent no disparan los eventos del
 * modelo. Aquí se cierra la columna de tenant (update, upsert, touch, increment, decrement, incrementEach,
 * decrementEach, updateOrInsert y updateFrom la rechazan con la misma puerta que el evento `updating`) y se limitan
 * las actualizaciones y borrados en masa a las filas del tenant actual (sin tenant, fallan cerradas). Los inserts en
 * masa exigen la columna de tenant con el tenant actual (es el mismo camino del modelo en attach y sync);
 * insertUsing e insertOrIgnoreUsing fallan cerrados. No se validan los extremos (las claves foráneas de los extremos) de una
 * fila escrita en masa: eso lo hace el evento del modelo en attach/sync, y en PostgreSQL las FK compuestas. Lo que
 * se salta Eloquent (toBase(), DB::table(), newPivotQuery()) no pasa por aquí: en PostgreSQL lo frenan la RLS y las
 * FK compuestas.
 *
 * @template TModel of Model
 * @extends Builder<TModel>
 */
final class PivoteDeTenantBuilder extends Builder
{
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

    /**
     * @param  array<mixed, mixed>  $values
     */
    public function update(array $values): int
    {
        PivoteDeTenant::exigirColumnaDeTenantIntacta($values);
        $this->soloDelTenantActual();

        return parent::update($values);
    }

    public function delete(): mixed
    {
        $this->soloDelTenantActual();

        return parent::delete();
    }

    public function forceDelete(): mixed
    {
        $this->soloDelTenantActual();

        return parent::forceDelete();
    }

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

    /**
     * @param  array<mixed, mixed>|string|null  $column
     */
    public function touch($column = null): int|false
    {
        if ($column !== null) {
            PivoteDeTenant::exigirColumnasSinTenant(Arr::wrap($column));
        }
        $this->soloDelTenantActual();

        return parent::touch($column);
    }

    /**
     * @param  mixed  $column
     * @param  float|int  $amount
     * @param  array<mixed, mixed>  $extra
     */
    public function increment($column, $amount = 1, array $extra = []): int
    {
        PivoteDeTenant::exigirColumnasSinTenant([$column, ...array_keys($extra)]);
        $this->soloDelTenantActual();

        return parent::increment($column, $amount, $extra);
    }

    /**
     * @param  mixed  $column
     * @param  float|int  $amount
     * @param  array<mixed, mixed>  $extra
     */
    public function decrement($column, $amount = 1, array $extra = []): int
    {
        PivoteDeTenant::exigirColumnasSinTenant([$column, ...array_keys($extra)]);
        $this->soloDelTenantActual();

        return parent::decrement($column, $amount, $extra);
    }

    /**
     * @param  array<mixed, mixed>  $columns
     * @param  array<mixed, mixed>  $extra
     */
    public function incrementEach(array $columns, array $extra = []): int
    {
        PivoteDeTenant::exigirColumnasSinTenant([...array_keys($columns), ...array_keys($extra)]);
        $this->soloDelTenantActual();

        return parent::incrementEach($columns, $extra);
    }

    /**
     * @param  array<mixed, mixed>  $columns
     * @param  array<mixed, mixed>  $extra
     */
    public function decrementEach(array $columns, array $extra = []): int
    {
        PivoteDeTenant::exigirColumnasSinTenant([...array_keys($columns), ...array_keys($extra)]);
        $this->soloDelTenantActual();

        return parent::decrementEach($columns, $extra);
    }

    /**
     * Eloquent no tiene updateOrInsert: sin esto, __call lo manda al constructor base y la columna de tenant quedaría
     * abierta. Con valores calculados por una función no se sabe qué columnas escribe: falla cerrada.
     *
     * @param  array<mixed, mixed>  $attributes
     * @param  array<mixed, mixed>|callable  $values
     */
    public function updateOrInsert(array $attributes, array|callable $values = []): bool
    {
        if (! is_array($values)) {
            throw new AuthorizationException('No se puede mover un vínculo a otro tenant.');
        }
        PivoteDeTenant::exigirColumnaDeTenantIntacta($values);
        $this->soloDelTenantActual();
        if (! (clone $this)->where($attributes)->exists()) {
            PivoteDeTenant::exigirFilasDelTenantActual(array_merge($attributes, $values));
        }

        return $this->toBase()->updateOrInsert($attributes, $values);
    }

    /**
     * @param  array<mixed, mixed>  $values
     */
    public function updateFrom(array $values): int
    {
        PivoteDeTenant::exigirColumnaDeTenantIntacta($values);
        $this->soloDelTenantActual();

        return $this->toBase()->updateFrom($values);
    }

    /**
     * @param  array<mixed, mixed>  $values
     */
    public function insert(array $values): bool
    {
        PivoteDeTenant::exigirFilasDelTenantActual($values);

        return $this->toBase()->insert($values);
    }

    /**
     * @param  array<mixed, mixed>  $values
     */
    public function insertOrIgnore(array $values): int
    {
        PivoteDeTenant::exigirFilasDelTenantActual($values);

        return $this->toBase()->insertOrIgnore($values);
    }

    /**
     * Sin tipo de retorno: processInsertGetId puede devolver un id no numérico y con strict_types un `: int` lanzaría
     * TypeError.
     *
     * @param  array<mixed, mixed>  $values
     * @param  string|null  $sequence
     * @return int|string
     */
    public function insertGetId(array $values, $sequence = null)
    {
        PivoteDeTenant::exigirFilasDelTenantActual($values);

        return $this->toBase()->insertGetId($values, $sequence);
    }

    /**
     * @param  array<mixed, mixed>  $values
     * @param  array<mixed, mixed>  $returning
     * @param  array<mixed, mixed>|string|null  $uniqueBy
     * @return Collection<int, mixed>
     */
    public function insertOrIgnoreReturning(array $values, array $returning = ['*'], array|string|null $uniqueBy = null): Collection
    {
        PivoteDeTenant::exigirFilasDelTenantActual($values);

        return $this->toBase()->insertOrIgnoreReturning($values, $returning, $uniqueBy);
    }

    /**
     * Las filas salen de otra consulta y no se pueden comprobar: falla cerrada.
     *
     * @param  array<mixed, mixed>  $columns
     * @param  Closure|QueryBuilder|Builder<*>|string  $query
     */
    public function insertUsing(array $columns, $query): int
    {
        throw new AuthorizationException('No se puede crear un vínculo en otro tenant.');
    }

    /**
     * Las filas salen de otra consulta y no se pueden comprobar: falla cerrada.
     *
     * @param  array<mixed, mixed>  $columns
     * @param  Closure|QueryBuilder|Builder<*>|string  $query
     */
    public function insertOrIgnoreUsing(array $columns, $query): int
    {
        throw new AuthorizationException('No se puede crear un vínculo en otro tenant.');
    }
}
```

Regla extra: si al limitar `update`/`delete` al tenant actual cae un test que **ya estaba** en el archivo (attach,
sync, detach, `comoTenant`, actualizar el vínculo), `bloqueo.md` con el test y PARA; no se relaja el alcance.
Si PHPStan nivel 8 se queja de un tipo de retorno o de la firma frente a `Illuminate\Database\Eloquent\Builder` de Laravel 13.45.0, **no** se agrega `@phpstan-ignore`: se ajusta solo el docblock o el tipo de retorno a lo que declara el padre en `vendor/laravel/framework/src/Illuminate/Database/Eloquent/Builder.php`, sin cambiar el comportamiento, y se anota en el commit. Si eso no basta, `bloqueo.md` y PARA. (Este archivo se emite como texto: PHPStan del repo no lo analiza; lo analiza el job de CI «Proyecto generado» solo si un módulo de muestra tiene pivotes de tenant. Los tests de este plan sí lo cargan y ejecutan con PHP real.)

**Tests de aceptación**

Ya presentes en el archivo (Diagnóstico 4), se conservan tal cual:
- `un vínculo no se puede mover a otro tenant por la vía en masa` (modificado): regresión, verde hoy y después.
- `un vínculo no se puede mover a otro tenant por la vía de un upsert en masa`: **rojo hoy** (`AuthorizationException not thrown`), verde después.
- `la emisión rechaza un pivote cuyos extremos aislados tienen la clave de tenant del mismo tipo pero de anchos distintos`: **rojo hoy** (`ErrorDeEmision not thrown`), verde después.

Tests nuevos (se agregan al final del archivo, tal cual):

```php
it('un upsert en masa que nombra la columna de tenant entre las columnas a actualizar se rechaza', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $masivo = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->upsert([['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()]], ['articulo_id', 'etiqueta_id'], ['tenant_id' => 't-a']);

    expect($masivo)->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un upsert en masa que no actualiza la columna de tenant sí pasa', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());

    $legitimo = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->upsert([['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()]], ['articulo_id', 'etiqueta_id'], ['etiqueta_id']);

    $filas = $legitimo();

    expect($filas)->toBeInt()
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1)
        ->and(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un incremento o decremento en masa no puede mover el vínculo a otro tenant por sus columnas extra', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey());

    expect(fn () => $consulta()->increment('articulo_id', 0, ['tenant_id' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->decrement('articulo_id', 0, ['tenant_id' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b')
        ->and(DB::table('articulo_etiqueta')->value('articulo_id'))->toBe($this->articuloDeB->getKey());
});

it('un incremento en masa sobre la propia columna de tenant se rechaza', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey());

    expect(fn () => $consulta()->increment('tenant_id'))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->incrementEach(['tenant_id' => 1]))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->decrementEach(['tenant_id' => 1]))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un touch en masa sobre la columna de tenant se rechaza', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey());

    expect(fn () => $consulta()->touch('tenant_id'))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->touch(['etiqueta_id', 'tenant_id']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('la columna de tenant se reconoce aunque venga calificada o con otras mayúsculas', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey());

    expect(fn () => $consulta()->update(['TENANT_ID' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->update(['articulo_etiqueta.tenant_id' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->update(['tenant_id->a' => 'x']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un incremento con una expresión cruda como columna se rechaza', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey());

    expect(fn () => $consulta()->increment(DB::raw('tenant_id')))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un updateOrInsert en masa no puede mover el vínculo a otro tenant', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery();
    $clave = ['articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()];

    expect(fn () => $consulta()->updateOrInsert($clave, ['tenant_id' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(fn () => $consulta()->updateOrInsert($clave, fn () => ['tenant_id' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un insert o upsert en masa que crea un vínculo en otro tenant se rechaza', function () {
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery();
    $ajena = ['tenant_id' => 't-a', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()];
    $clave = ['articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()];

    expect(fn () => $consulta()->insert($ajena))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->insertOrIgnore([$ajena]))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->upsert([$ajena], ['articulo_id', 'etiqueta_id'], ['etiqueta_id']))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->updateOrInsert($clave, ['etiqueta_id' => $this->etiquetaDeB->getKey()]))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->insertOrIgnoreReturning([$ajena], ['articulo_id']))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->insertGetId($ajena))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->insertUsing(['tenant_id', 'articulo_id', 'etiqueta_id'], DB::table('articulo_etiqueta')->select(['tenant_id', 'articulo_id', 'etiqueta_id'])))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(fn () => $consulta()->insertOrIgnoreUsing(['tenant_id', 'articulo_id', 'etiqueta_id'], DB::table('articulo_etiqueta')->select(['tenant_id', 'articulo_id', 'etiqueta_id'])))
        ->toThrow(AuthorizationException::class, 'No se puede crear un vínculo en otro tenant.');
    expect(DB::table('articulo_etiqueta')->count())->toBe(0);
});

it('un insert en masa con la columna del tenant actual sí pasa', function () {
    $propia = ['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()];

    $hecho = PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery()->insert($propia);

    expect($hecho)->toBeTrue()
        ->and(PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery()->insert([]))->toBeTrue()
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1)
        ->and(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('una escritura en masa no alcanza vínculos de otro tenant', function () {
    // La fila de t-a se crea por la vía base (fuera del constructor del pivote): el test actúa como t-b.
    DB::table('articulo_etiqueta')->insert(['tenant_id' => 't-a', 'articulo_id' => $this->articuloDeA->getKey(), 'etiqueta_id' => $this->etiquetaDeA->getKey()]);
    $antes = (array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first();
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery();

    $consulta()->update(['etiqueta_id' => $this->etiquetaDeB->getKey()]);
    $consulta()->delete();
    expect(fn () => $consulta()->upsert([['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeA->getKey(), 'etiqueta_id' => $this->etiquetaDeA->getKey()]], ['articulo_id', 'etiqueta_id'], ['etiqueta_id' => $this->etiquetaDeB->getKey()]))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');

    expect((array) DB::table('articulo_etiqueta')->where('tenant_id', 't-a')->first())->toBe($antes)
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1);
});

it('actualizar o insertar un vínculo propio que ya existe sigue funcionando', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $clave = ['articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()];

    $hecho = PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery()->updateOrInsert($clave, []);

    expect($hecho)->toBeTrue()
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1)
        ->and(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('actualizar o insertar un vínculo propio que no existe lo crea en el tenant actual', function () {
    $fila = ['tenant_id' => 't-b', 'articulo_id' => $this->articuloDeB->getKey(), 'etiqueta_id' => $this->etiquetaDeB->getKey()];

    $hecho = PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')->newQuery()->updateOrInsert($fila, []);

    expect($hecho)->toBeTrue()
        ->and(DB::table('articulo_etiqueta')->count())->toBe(1)
        ->and(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});

it('un updateFrom en masa sobre la columna de tenant se rechaza', function () {
    $this->articuloDeB->etiquetas()->attach($this->etiquetaDeB->getKey());
    $consulta = fn () => PivoteDeTenant::query()->getModel()->setTable('articulo_etiqueta')
        ->newQuery()->where('articulo_id', $this->articuloDeB->getKey());

    expect(fn () => $consulta()->updateFrom(['tenant_id' => 't-a']))
        ->toThrow(AuthorizationException::class, 'No se puede mover un vínculo a otro tenant.');
    expect(DB::table('articulo_etiqueta')->value('tenant_id'))->toBe('t-b');
});
```

Rojo hoy (sin el código): el del upsert con `$update` asociativo (el upsert mueve la fila a `t-a`), el de increment/decrement (SQLite intenta escribir y no lanza `AuthorizationException`), el de la propia columna, el de touch, el de mayúsculas/calificada/ruta JSON, el de la expresión cruda, el de updateOrInsert (hoy `__call` lo manda al constructor base y mueve la fila) el de updateFrom (hoy SQLite escribe o lanza `LogicException`, nunca `AuthorizationException`) el de insert/upsert/updateOrInsert/insertOrIgnoreReturning/insertGetId/insertUsing que crea un vínculo en otro tenant (hoy se inserta) y el de la escritura en masa que alcanza vínculos de otro tenant (hoy el update reapunta y el delete borra la fila de `t-a`). Regresión adicional: `un insert en masa con la columna del tenant actual sí pasa`; attach, sync y `comoTenant` siguen cubiertos por los tests que ya estaban. El segundo rojo filtrado cubre solo los diez anteriores; las regresiones (`un insert en masa con la columna del tenant actual sí pasa`, `un upsert en masa que no actualiza la columna de tenant sí pasa` y los dos de «actualizar o insertar un vínculo propio») quedan fuera del filtro. Regresión (verde hoy y después): `un upsert en masa que no actualiza la columna de tenant sí pasa` y todos los tests que ya estaban en el archivo.

**Verificación**

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 1 '~/bin/carga-segura r2-verde-1 -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php'
```
Y el verde del filtro, que prueba que el regex encuentra los diez (en este worktree los tests que pasan se cuentan como `warnings` por el aviso de `.env`, por eso se suman `passed` y `warnings`):

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 1 'out="$(~/bin/carga-segura r2-verde-1b -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped --filter="nombra la columna de tenant entre|incremento o decremento en masa|incremento en masa sobre|touch en masa|calificada o con otras|expresión cruda|updateOrInsert|updateFrom|crea un vínculo en otro tenant|no alcanza vínculos de otro tenant" tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php 2>&1)"; rc=$?; printf "%s\n" "$out"; L="$(printf "%s" "$out" | grep -E "^ *Tests:")"; test $rc -eq 0 && ! printf "%s" "$L" | grep -qE "failed|risky|skipped|incomplete|todo" && test "$(printf "%s" "$L" | grep -oE "[0-9]+ (passed|warnings)" | awk "{s+=\$1} END{print s+0}")" = 10'
```

Salida esperada: `exit=0` en los dos; la línea `Tests:` no contiene `failed` (Pest muestra `N warnings` por el aviso `file_get_contents(.env)`, que es del entorno).

**Commit**

```bash
git -c core.fsmonitor=false commit --only -m "fix(importador): la puerta del tenant del pivote cierra update, upsert, touch, increment, decrement, updateOrInsert, updateFrom e insert, insertOrIgnore, insertGetId e insertOrIgnoreReturning en masa (el insert exige el tenant actual; insertUsing falla cerrado), limita update, delete, touch, increment y updateOrInsert en masa a las filas del tenant actual, reconoce la columna calificada, en mayúsculas, como ruta JSON o como expresión cruda (también en el evento updating), y la emisión rechaza claves de tenant de anchos distintos" -- generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php
```

## Tarea final — Verificación de la rama completa

Todos con `final`, en este orden, de a uno, después de la Tarea 1 (HEAD = 1 commit nuevo sobre `1c9ad3a5`):

```bash
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '~/bin/carga-segura r2-amplio -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/CredencialesEmisoresTest.php tests/Generador/Importador/Emisores/CredencialesModeloTest.php tests/Generador/Importador/Emisores/CredencialesTestModuloTest.php tests/Generador/Importador/Emisores/DestinoDelMismoTenantTest.php tests/Generador/Importador/Emisores/EdicionConCifradosTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php tests/Generador/Importador/Emisores/HashYTenantEmitterTest.php tests/Generador/Importador/Emisores/MigracionPortableEmitterTest.php tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php tests/Generador/Importador/Emisores/ModeloOcultaCifradosTest.php tests/Generador/Importador/Emisores/NombresYEsquemaTest.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php tests/Generador/Importador/Emisores/ReglasUiTest.php tests/Generador/Importador/Emisores/TenantFallaCerradoTest.php tests/Generador/Importador/Emisores/TestModuloEmitterTest.php tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/Importador/Emisores/PoliticaEmitterTest.php tests/Generador/Importador/CredencialesIrTest.php tests/Generador/Importador/EsquemasIrTest.php tests/Generador/Importador/ValidadorIrTest.php tests/Generador/Importador/ContratoIrTspTest.php tests/Generador/Importador/CompiladorTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '~/bin/carga-segura r2-phpstan -- env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'vendor/bin/pint --test generador/Importador tests/Generador/Importador'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '~/bin/carga-segura r2-datapy -- env -u PYTHONPATH UV_PROJECT_ENVIRONMENT=/home/cesar/.local/state/hefesto-141-emisores/traslado/data-py-venv uv run --offline --project data-py python -m pytest -q data-py/tests/importer/test_importer_credenciales.py data-py/tests/importer/test_importer_credenciales_nombres.py data-py/tests/importer/test_importer_openapi.py data-py/tests/importer/test_importer_security_tagger.py'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'env -u PYTHONPATH UV_PROJECT_ENVIRONMENT=/home/cesar/.local/state/hefesto-141-emisores/traslado/data-py-venv uv run --offline --project data-py ruff check data-py/src/hefesto_data/importer data-py/tests/importer'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'T="$(mktemp -d)" && trap "rm -rf $T" EXIT && SCAFFOLD_MODULOS_DIR="$T" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json >/dev/null && diff -r "$T/veterinaria" tests/Generador/fixtures/modulos/veterinaria'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'U="$(mktemp -d)" && trap "rm -rf $U" EXIT && SCAFFOLD_MODULOS_DIR="$U" php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json --reemplazar --json >/dev/null && for f in $(find tests/Generador/fixtures/emisores/academia -type f -printf "%P\n"); do cmp "$U/academia/$f" "tests/Generador/fixtures/emisores/academia/$f" || exit 1; done'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'test "$(git diff --name-only 1c9ad3a5 HEAD | LC_ALL=C sort | tr "\n" " ")" = "generador/Importador/Emisor/AlcanceDeTenantEmitter.php generador/Importador/Emisor/MigracionPortableEmitter.php tests/Generador/Importador/Emisores/PivoteDelMismoTenantTest.php "'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'test "$(git rev-list --count 1c9ad3a5..HEAD)" = 1'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '! git diff 8b0321ca HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '! git log --format=%B 8b0321ca..HEAD | grep -iE "co-authored-by|generated with"'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '~/bin/carga-segura r2-redteam -- red-team-fuzzer --base 8b0321ca .'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final '~/bin/carga-segura r2-patrones -- universal-pattern-detector --with-semgrep --base 8b0321ca .'
bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'test -z "$(git status --porcelain | grep -v "^?? .superpowers/")"'
```

Salida esperada: todos `exit=0`. Los escáneres analizan el diff de la rama entera contra `8b0321ca`: salida 1 = hallazgo alto en una línea que añade el diff → `bloqueo.md` con el hallazgo y PARA (no se corrige fuera de los tres archivos permitidos; el arquitecto decide). `ModulosPortablesTest.php` se excluye a propósito: sin `pdo_pgsql` se salta y `--fail-on-skipped` saldría 1; lo cubre la CI. `NombreDeCredencialTest.php` y los tests que llaman a `uv run --project data-py` sin entorno (`GuardiaReservadasTest`, `ComandoImportTest`, `ImportadorUniversalTest`) también quedan para la CI.

**Remoto (lo hace el arquitecto, no el constructor):** después del push y la PR a `develop`, `bash $S/verificar.sh scaffold-rls-pivotes-tenant-r2 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'` con HEAD = cabeza de la PR.

## Fuera de alcance

- Push, PR, CI remota, revisión y merge: los hace el arquitecto. **No hay merge** (zona sensible): la PR queda abierta para la confirmación de otra casa.
- **Lo que se salta Eloquent**: `toBase()`, `DB::table('…')` y `newPivotQuery()`/`newPivotStatement*()` de la relación `BelongsToMany` (devuelven el constructor **base**, no `PivoteDeTenantBuilder`). En MariaDB y SQLite (sin FK compuesta ni RLS) esas vías sí pueden crear, mover o borrar un vínculo de otro tenant; en PostgreSQL lo frenan la RLS con `WITH CHECK` y las FK compuestas. La defensa en MariaDB/SQLite es que el código generado solo enlaza por attach/sync/detach. Los inserts del propio constructor del pivote sí quedan cerrados en esta tarea (fila con el tenant actual).
- **Extremos ajenos en una escritura en masa del propio constructor del pivote** (vector concreto): en MariaDB y
  SQLite, `PivoteDeTenant::query()->insert(['tenant_id' => <actual>, 'articulo_id' => <de otro tenant>, …])`, o un
  `update(['etiqueta_id' => <de otro tenant>])` sobre una fila propia, crean o reapuntan un vínculo cruzado. El
  constructor no puede validar de forma genérica a qué tabla apunta cada clave foránea; lo hace el evento del modelo
  (attach/sync/`updating`) y, en PostgreSQL, las FK compuestas. Esta tarea cierra la columna de tenant y limita las
  escrituras a las filas del tenant actual; no cierra este vector. Seguimiento aparte.
- La misma comparación de anchos en las FK compuestas entre tablas aisladas (`MigracionPortableEmitter.php:97-101`, mensaje «tienen tipos distintos»): no es el pivote ni rompe el aislamiento; seguimiento aparte.
- Los fixtures dorados (`tests/Generador/fixtures/**`): no cambian; se comprueban con `diff -r`/`cmp`.
- El `.env` ausente del worktree y sus avisos `file_get_contents`.
- El rebase sobre un `develop` nuevo: hoy `develop` no avanzó; si avanza antes del merge, se rebasa y se repite esta verificación final.

## Crítica opus ronda 4 (10-dic): resolución

1. `insertOrIgnoreReturning` sobrescrito con la puerta y cubierto en el test de insert.
2. `soloDelTenantActual()` limita update, delete, forceDelete, touch, increment/decrement(Each), updateOrInsert
   (también su `exists()`) y updateFrom al tenant actual; test nuevo «una escritura en masa no alcanza vínculos de otro
   tenant»; filtros a 10. Los extremos ajenos en escrituras en masa quedan **explícitamente** fuera de alcance con su
   vector, y el docblock ya no promete «cierra las escrituras en masa».
3. Docblocks copiados del padre en `insertGetId` y `*Using`; `insertGetId` sin `: int`.
4. `insertGetId`, `insertUsing` e `insertOrIgnoreUsing` con aserción en el test.

## Crítica opus ronda 5 (10-dic): resolución

1. `upsert` con `$update` asociativo (valor fijo) se rechaza siempre: el `DO UPDATE` no lleva WHERE de tenant. Aserción
   agregada al test «no alcanza vínculos de otro tenant».
2. Dos tests de regresión del camino legítimo de `updateOrInsert` (existente y nuevo); nombres fuera del filtro.
3. Docblock de `PivoteDeTenant`: el insert del constructor ya no figura entre lo que se salta la puerta.
4. Docblock emitido sin nombres de columnas del test.
5. Nombres cortos con `use Closure`, `QueryBuilder` y `Collection` en el nowdoc.
6. «10 failed» y frase de regresiones corregidas.
7. `exigirFilasDelTenantActual([])` retorna sin error; aserción `insert([])` → `true`.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. Las siete objeciones de la ronda 5 se aplicaron arriba con la corrección literal que
propuso el crítico; quedan pendientes solo de que otro revisor las compruebe en el código:

- (1) es de seguridad, pero queda **cerrada en el plan** con la corrección exacta del crítico (rechazo de
  `$update` asociativo) y su aserción en un test que forma parte del rojo filtrado: si el constructor no la implementa,
  el test queda en rojo y la compuerta lo detiene.
- (5) parcial: se usan nombres cortos, pero **no** se agrega la verificación de Pint sobre los archivos emitidos (el
  repo no tiene un comando para emitir solo el pivote a un temporal sin inventarlo). Es formato: no afecta la
  seguridad ni los tests; si Pint de un proyecto generado reformatea, lo detecta el job «Proyecto generado» cuando un
  módulo de muestra tenga pivote.
- (2), (3), (4), (6) y (7): documentación, cobertura de regresión y comportamiento de borde, todos aplicados.

Zona sensible: la PR queda abierta sin merge; la revisión Opus y la confirmación de otra casa comprueban (1) en el código.

PLAN_LISTO
