## Revisión 3 — contenido-exportador

Las compuertas mecánicas pasan y el código cumple el contrato de la instantánea, pero queda un criterio de la Tarea 3 sin cumplir y un hueco en la barrera del slug.

**Verificación contrastada con el diff:**
- Tareas 1, 2 y 3 en verde (10, 27 y 5 tests), con salida 0; el rojo previo está en `verificacion-archivo-1.txt`.
- Suite completa: 894 pasan, 26 omitidos, 1 risky, salida 0. `PoliciesCubrenTodoTest`, `ArquitecturaDelPanelTest` y `NingunPermisoHuerfanoTest` aparecen en verde; `MigracionesPortablesTest` queda en el tramo de `verificacion.txt` que no leí, cubierto solo por los totales.
- PHPStan sin errores, Pint sin diferencias, búsqueda de claves privadas vacía.
- Los tres cambios a tests (hora fija en UTC, conteo 4→5 de policies, renombre del helper) coinciden con `decision-arquitecto.md` y no tocan aserciones.

**Seguridad revisada a mano:**
- Los mensajes de `FirmanteEd25519` no incluyen el contenido de la clave, y `contenido:generar-clave` solo imprime la pública.
- La clave se crea con `fopen('x')` y `0600`, y su ruta por omisión está cubierta por `/storage/app/*` en `.gitignore`.
- El exportador parte de `RECURSOS` y arma las rutas solo con hora y hash, sin entrada externa.
- `disableToolbarButtons(['attachFiles'])` corta la subida también en servidor: `saveUploadedFileAttachment` devuelve `null` (`HasFileAttachments.php:93`).
- No hay IDOR: todo el acceso pasa por `CasoPolicy`.

### Cambios pedidos

1. **`database/seeders/RolesSeeder.php:125-137` — `administrator` no recibe los permisos de `Caso`.**
   - Qué está mal: el plan exige que `administrator` reciba `view_any_caso`, `view_caso`, `create_caso`, `update_caso`, `delete_caso` y `delete_any_caso`. `permisosDeAdministrador()` solo junta `getPages()` y `getWidgets()`, y el diff no toca el seeder. Hoy solo `super_admin` puede entrar a Casos. Ningún test lo detecta, porque `NingunPermisoHuerfanoTest` tampoco mira recursos.
   - Corrección: sumar esos seis nombres a `$permisos` antes del `Permission::whereIn(...)` de la línea 137, como constante del seeder. No van en `SOLO_SUPER_ADMIN`.
   - Test: archivo nuevo `tests/Feature/Contenido/PermisosDeCasoTest.php`, con el mismo `beforeEach` de `NingunPermisoHuerfanoTest.php:32-44`. Debe afirmar que `Role::findByName('administrator', 'web')->hasPermissionTo(...)` es verdadero para los seis y falso para el rol `user`. Así también queda probado que los nombres que genera Shield coinciden con los de `CasoPolicy`.
   - Verificación: registrar rojo y verde con `verificar.sh`, y volver a correr la suite completa.

2. **`app/Models/Caso.php:33` — el patrón del slug acepta un salto de línea final.**
   - Qué está mal: en PCRE, `$` casa antes de un `\n` final, así que `"caso\n"` pasa la barrera y llegaría a la instantánea como slug. El contrato no lo admite.
   - Corrección: `private const PATRON_SLUG = '/^[a-z0-9]+(-[a-z0-9]+)*$/D';`.
   - Test: en un archivo nuevo, sin tocar `CasoTest.php`, por ejemplo `tests/Feature/Contenido/CasoSlugEstrictoTest.php`. Debe afirmar que `Caso::factory()->create(['slug' => "caso\n"])` lanza `DomainException`.

3. **`tests/Feature/Contenido/ExportadorDeInstantaneaTest.php` — posible cambio sin commitear.**
   - Qué está mal: el estado de git al inicio de esta sesión lo mostraba como `MM`, aunque `sin-commit.txt` está vacío y el contenido coincide con el commit 487762b. No pude ejecutar git para aclararlo.
   - Corrección: confirmar con `git status` que el árbol queda limpio. Si hay diferencia real, commitearla con `git commit --only -- <ruta>` o descartarla si es solo formato.

### Observaciones que no bloquean

- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` corrieron contra `d24686e`, es decir, 3 archivos de test y 0 archivos respectivamente. El código nuevo de `app/` no pasó por ellos; la cobertura de seguridad de esta ronda es mi lectura manual.
- **Orden de escritura** (`ExportadorDeInstantanea.php:60-61`): `actual.sig` se escribe después de `actual.json`. El directorio de la instantánea sí queda completo antes del puntero, que es lo que protege el plan. La ventana entre puntero y firma existe en cualquier orden y le toca al plan de publicación.
- **Ruta de la clave:** la ruta por omisión queda dentro de la raíz del disco `local`, que tiene `'serve' => true` y es el mismo disco de las instantáneas. Solo se sirve con URL firmada, pero conviene que en producción `CONTENIDO_CLAVE_PRIVADA_ARCHIVO` apunte fuera de `storage/app/private`. Es decisión del plan, no del constructor.

VEREDICTO: CAMBIOS
