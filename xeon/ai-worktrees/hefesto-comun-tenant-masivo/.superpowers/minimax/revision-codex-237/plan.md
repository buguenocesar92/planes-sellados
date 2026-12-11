# Pedido de revisión: PR #237 `feature/comun-tenant-update-masivo` (zona sensible: aislamiento por tenant)

Eres el revisor de otra casa. Esta rama la construyó Sonnet (Claude) y revisas tú (Codex), en solo lectura: no modifiques nada. Revisa el diff `792762d3..3b72633f` (código propio; `974b2d36` solo trae `origin/develop`, dependencias, por merge) contra el código real del repo y de `vendor/laravel/framework/src/Illuminate/Database/Eloquent/` (Laravel 13.45).

## Qué debe cumplir

Un modelo con `PerteneceATenant` (`presets/modulos/comun/src/Tenancy/PerteneceATenant.php`) no puede escribir fuera de su tenant por ninguna vía de Eloquent:
1. `TenantBuilder` (`presets/modulos/comun/src/Tenancy/TenantBuilder.php`):
   - Toda escritura sobre filas existentes (`update`, `delete` con y sin `onDelete`, `forceDelete`, `touch`, `increment`, `decrement`, `incrementEach`, `decrementEach`) queda limitada al tenant resuelto, aunque se quiten los scopes. Sin tenant resuelto, lanza `TenantNoResuelto`.
   - `tenant_id` en los valores lanza `TenantInmutable`. El nombre se normaliza (mayúsculas, calificado, entre comillas) y la regla también aplica a la columna de `touch` y de `increment`.
   - Los `insert`, `insertOrIgnore`, `insertGetId` (una fila) e `insertOrIgnoreReturning` completan el tenant o lanzan `TenantAjeno`/`TenantNoResuelto`, y validan todas las filas antes de escribir.
   - `upsert`, `updateOrInsert`, `updateFrom`, `truncate`, `insertUsing` e `insertOrIgnoreUsing` lanzan `EscrituraMasivaNoPermitida`.
2. `PerteneceATenant`:
   - `setKeysForSaveQuery` lanza `TenantAjeno` sobre una fila ajena, sin tenant o sin `tenant_id` original, haya o no eventos. Eso cubre `saveQuietly`, `deleteQuietly`, el `increment` de instancia y el UPDATE de `HasDeclarativeStateMachine::transition`.
   - `performInsertOrIgnore` valida el tenant en `saveOrIgnore`.
3. `LoteDeImportacionBuilder`: `delete` y `forceDelete` lanzan `LogicException`, así que el lote no se borra en masa ni con `deleteQuietly`.
4. `TenantArquitecturaTest`: el candado detecta `DB::table`/`->table` sobre tablas con el trait, `toBase()`/`getQuery()` seguidos de una escritura, y SQL crudo con literal.

## Busca

- Cualquier camino de Eloquent que todavía escriba en otro tenant o cambie `tenant_id`. Revisa `Model.php` y `Builder.php` completos: `newQueryWithoutScopes`, `push`, `touchOwners`, `saveMany` de relaciones, `forceDelete` de `SoftDeletes`, `restore` y `replicate`.
- Firmas que no calcen con las del padre (Laravel 13.45). Excepciones que filtren datos.
- Regresiones en `caja` y `comun`: el CI de este PR corre las suites en SQLite y MariaDB.
- Tests que pasen en falso.
- Las decisiones declaradas no se objetan: `saveQuietly`/`deleteQuietly` ajenos lanzan; sin tenant, las escrituras masivas lanzan `TenantNoResuelto`.

Fuera de alcance declarado: trigger de base de datos, SQL fuera de `presets/modulos/*/src` y `requerimientos` (su propio `TenantScope`, en otro carril).

Evidencia: `.superpowers/minimax/comun-tenant-update-masivo-r3/verificacion.txt` (Tarea 1) y `-r4/verificacion.txt` (Tareas 2 a 4 y final), con sus espejos idénticos.

Para cada hallazgo: qué, dónde (archivo:línea), por qué y corrección. Termina con una última línea exacta: `REVISION: APROBADO` o `REVISION: CAMBIOS`.
