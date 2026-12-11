# Hallazgo del constructor (no corregido: el plan exige copiar el código tal cual)

Commit `27111a7e`, `generador/Importador/Emisor/AlcanceDeTenantEmitter.php`, nowdoc `PIVOTE_CONSULTA`,
`PivoteDeTenantBuilder::soloDelTenantActual()`:

```php
$this->where($this->qualifyColumn(AlcanceDeTenant::CLAVE), $tenant);
```

El predicado de tenant se agrega con AND al final de los `wheres` del llamador, sin agrupar. Con un `orWhere` previo:

```php
PivoteDeTenant::query()->where('articulo_id', $x)->orWhere('etiqueta_id', $y)->delete();
// WHERE articulo_id = ? OR etiqueta_id = ? AND tenant_id = ?   →   a OR (b AND tenant)
```

las filas que casan con `a` de **otro tenant** se borran/actualizan (update, delete, forceDelete, touch, increment*,
decrement*, updateFrom, y el `exists()` de updateOrInsert). `Eloquent\Builder::applyScopes()` (vendor :1648) solo
anida los wheres del llamador cuando hay scopes globales, y el pivote no tiene ninguno, así que no lo salva.

Lo detectó el hook `security-guidance` (HIGH) tras el commit. Corrección sugerida: registrar el tenant como scope
global del builder (`$this->withGlobalScope('tenant-pivote', fn ($q) => $q->where(…, $tenant))`, así applyScopes
anida los wheres previos) o envolver los wheres existentes en un grupo anidado antes de agregar el de tenant. Test
sugerido: `->where('articulo_id', <de A>)->orWhere('etiqueta_id', <de B>)->delete()` actuando como t-b no debe tocar
la fila de t-a. Decide el arquitecto (re-plan).

## Hallazgo 2 (MEDIO, mismo hook, tras el cierre): la guarda del upsert con `$update` en lista es incompleta

`PivoteDeTenantBuilder::upsert()` acepta `$update` en lista de nombres (`['col']`) si ninguno es la columna de tenant,
y `exigirFilasDelTenantActual` solo mira las filas que se insertan. Pero el `DO UPDATE` / `ON DUPLICATE KEY UPDATE`
se aplica a la fila **que choca**, que puede ser de otro tenant, y no lleva WHERE de tenant:

- si `$update` nombra una columna que **no** está en `$uniqueBy` (p. ej. `upsert([...], ['etiqueta_id'], ['articulo_id'])`),
  se copia el valor excluido sobre la fila ajena y se reapunta un vínculo de otro tenant;
- en MariaDB/MySQL `$uniqueBy` se ignora: el choque lo decide cualquier índice único, así que ni siquiera restringir
  `$update` a `$uniqueBy` lo cierra del todo.

La premisa del comentario del bucle («copiar el valor excluido sobre las columnas del conflicto no cambia nada») solo
vale si cada columna de `$update` está en `$uniqueBy` y el motor respeta `$uniqueBy`. Corrección sugerida por el hook:
exigir `is_string($valor) && in_array($valor, Arr::wrap($uniqueBy), true)` y `AlcanceDeTenant::CLAVE ∈ $uniqueBy`
(el choque solo puede ser con una fila del mismo tenant), o rechazar todo `upsert` con `$update` no vacío. Lo más
simple y cerrado: rechazar `$update` no vacío (el código generado no lo usa; attach/sync no pasan por upsert).
Test sugerido: fila de t-a creada por la vía base; actuando como t-b, `upsert([[t-b, articuloDeA, etiquetaDeA]],
['etiqueta_id'], ['articulo_id'])` debe lanzar AuthorizationException y dejar la fila de t-a intacta.

Ojo al elegir: rechazar todo `$update` no vacío rompe el test de regresión del plan «un upsert en masa que no
actualiza la columna de tenant sí pasa» (usa `['etiqueta_id']` con `etiqueta_id ∈ $uniqueBy`); restringir a
`$uniqueBy` + exigir la clave de tenant en `$uniqueBy` también lo rompe (su `$uniqueBy` no incluye `tenant_id`).
Cualquiera de las dos correcciones exige cambiar ese test en el re-plan.
