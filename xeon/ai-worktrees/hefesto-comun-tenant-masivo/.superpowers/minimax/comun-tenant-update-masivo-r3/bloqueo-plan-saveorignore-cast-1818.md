# bloqueo comun-tenant-update-masivo-r3 (opción B)

Codex escribió bloqueo.md

```
# Bloqueo: Tarea 2, los dos casos de `saveOrIgnore`

## Qué falla
- `TenantEscriturasMasivasTest.php:142` (C7, otro tenant) y `:149` (D2, sin tenant) esperan `TenantAjeno` / `TenantNoResuelto` y reciben `InvalidArgumentException`.

## Causa (no es el código del carril)
- Los dos casos hacen `(new ModeloDePrueba)->forceFill(filaNueva(...))`, y `filaNueva` trae `'monto' => 0, 'cantidad' => 0` como enteros.
- `ModeloDePrueba` castea `monto` con `DineroCast` y `cantidad` con `CantidadCast` (`tests/Generador/Modulos/Comun/Fixtures/ModeloDePrueba.php`).
- `DineroCast::set` (`presets/modulos/comun/src/Dinero/DineroCast.php:48-50`) lanza `InvalidArgumentException('DineroCast: sólo se acepta un Dinero, no un número suelto.')` dentro de `forceFill`, **antes** de llamar a `saveOrIgnore`. No se llega a `PerteneceATenant::performInsertOrIgnore`, que ya está escrito como pide el plan (`filaDelTenant` sobre `getAttributes()` y `LogicException` si el builder no es `TenantBuilder`).
- Los casos de query builder (`insert`, `insertOrIgnore`, etc.) sí pasan porque no aplican casts.

## Por qué no lo corrijo
- Arreglarlo exige cambiar el test (fuera de lo permitido: no se tocan tests ni aserciones) o `DineroCast`/`CantidadCast`/el fixture (fuera de la lista de archivos permitidos).
- La única vía dentro de los archivos permitidos sería sobrescribir `setAttribute` en `PerteneceATenant` para validar el tenant al asignar cualquier atributo. Cambia la semántica del trait (rompería tests que asignan `tenant_id` ajeno para probar `TenantInmutable` en `updating`, y modelos nuevos armados antes de resolver el tenant). Es una decisión de diseño que el plan no toma.

## Corrección propuesta para el arquitecto
En los dos casos de `saveOrIgnore`, no pasar `monto`/`cantidad` como enteros. Por ejemplo:
`(new ModeloDePrueba)->forceFill(['id' => '01JAAAAAAAAAAAAAAAAAAAAAC7', 'tenant_id' => 'B', 'estado' => 'borrador'])->saveOrIgnore()`
(y lo mismo para D2 sin `tenant_id`). Las columnas `monto`/`cantidad` no se escriben porque el rechazo ocurre antes del SQL.
Alternativa: `filaNueva(...)` con `'monto' => Dinero::clp(0), 'cantidad' => Cantidad::desdeMilesimas(0)` solo en esos dos casos.

```
