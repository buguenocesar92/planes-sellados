El código implementa la Tarea 2 a la Tarea 4 tal como pide el plan. La verificación registrada coincide con el diff y cubre todo lo que exige el plan. No hay cambios fuera de alcance, así que apruebo la ronda.

**Tarea 1: los tests**
- `HeadlessTokensPermisoPropioTest.php` y `HeadlessTokensAuditoriaTest.php` son literalmente los del plan. La única diferencia es el `use Spatie\Permission\PermissionRegistrar` que añadió Pint en `062b550`, y es solo estilo.
- En `PoliciesCubrenTodoTest.php` hay exactamente los dos cambios pedidos: el 4 pasa a 5 y el comentario dice ahora «80 con las cinco».
- El rojo de esta tarea está registrado en el slug r2 (CI run 46832522907, 12 fallidos, solo los tests nuevos), como explica el estado del plan r3. La verificación del r3 es `php -l` con salida 0.

**Tarea 2: policy y permiso propio**
- `app/Policies/HeadlessApiTokenPolicy.php` tiene solo `viewAny`, `create` y `update`. Los tres devuelven `can('manage_headless_api_token')` con el nombre entre comillas simples, y el docblock explica por qué existe y el aviso de `shield:generate`.
- `HeadlessApiTokenResource.php`:
  - `canViewAny()` usa ahora la policy y, si no hay usuario, niega el acceso.
  - `revoke` lleva su `->authorize()`.
  - Se borró `form()`, que ofrecía el comodín `'*'`, junto con sus cuatro `use` sin uso.
- `ListHeadlessApiTokens.php:26`: `issueToken` lleva su `->authorize()`. Las opciones no cambiaron y no queda ningún `view_any_user`.
- `config/filament-shield.php` suma el permiso a `custom_permissions` y el recurso a `resources.exclude`, importado con `use`, igual que las otras clases de ese archivo.
- `RolesSeeder.php` agrega el permiso a `$permissions` con su comentario, sin dárselo a `administrator`.
- La verificación muestra `php -l` y PHPStan acotado a los tres archivos de `app/`, sin errores y con salida 0. Era el comando corregido en r3.

**Tarea 3: auditoría**
- Emitir y revocar quedan en `activity('headless')` con quién lo hizo, sobre qué token, el evento y el prefijo.
- No se registra `plainTextToken`, `token_hash` ni el prefijo seguido de `_`.
- La verificación es `php -l` y PHPStan, con salida 0.

**Tarea 4: CHANGELOG**
- Hay una sección «### Seguridad» dentro de «## Sin publicar» con todo el contenido pedido. El `grep` sale con 0.

**Verificación final**
- Los dos escáneres sobre el diff salen con 0. `universal-pattern-detector` marca un hallazgo BAJO por largo de método en `getHeaderActions`; no es un defecto del plan ni de seguridad.
- El CI del PR #21 está todo en pass o skipping sobre `a67dac0`, que es el HEAD.

**Seguridad**
- Desaparece la escalada vía `view_any_user`.
- La autorización se vuelve a comprobar al ejecutar la acción, no solo al montarla, y hay tests de ese caso.
- No hay inyección, IDOR (la policy rige por permiso global, que es lo correcto para credenciales de máquina), SSRF ni secretos en el código.

Los únicos archivos extra son los planes en `.superpowers/`, que el plan prevé.

VEREDICTO: APROBADO
