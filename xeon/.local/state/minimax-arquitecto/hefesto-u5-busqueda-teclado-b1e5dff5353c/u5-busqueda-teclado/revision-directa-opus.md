# Revisión directa (Opus) — PR #195 `u5-busqueda-teclado`

## Alcance

- Repo: `Hefesto-spa/hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-u5-busqueda-teclado`.
- Head: `acda181917d1f76e010be145e7ef111ca80f6045`. Base: merge-base `f61ce626158a9d61df99ef662441d9800709bc9e` (origin/develop).
- 23 archivos, +2143/−6. Se leyó el diff completo de `app/`, `resources/`, `public/` y los 6 archivos de tests, más el
  código del que depende: `UserPolicy`, `GuardaDeRolAdministrador`, `AsignacionDeRol`, `HasGlobalSearch` de Filament
  5.12.4, el modal `x-hefesto::modal` (`vendor/hefesto/laravel-ui`), el modal de Filament y `PoliticaDelPanel` (CSP).
- Versiones (composer.lock): Laravel 13.46.0, Filament 5.12.4, Livewire 4.4.10, spatie/laravel-permission 7.4.2, PHP ^8.4.

## Lo que se ejecutó

- `node --test tests/js/atajos.test.cjs`: 14/14 en verde.
- PHPStan (configuración del repo) sobre `app/Actions/Users`, `app/Support/Csv`, `UserResource`,
  `OnboardingTourResource` y `AdminPanelProvider`: sin errores.
- `php artisan test --filter='SafeCsv|AccionesDeUsuarios|BusquedaGlobal|AtajosDelPanel|UserResourceAccionesMasivas'`:
  22 pasan y 41 fallan, todas con `SQLSTATE[HY000] [2002] Connection refused` (no hay MariaDB local y la revisión no
  usa Docker). **Los tests Pest con base de datos no quedaron verificados en local**: falta la evidencia de CI
  (`ci-github.sh` sobre el head).

## Verificación de los puntos pedidos

- **Autorización de «Asignar rol» y escalada de privilegios**: no hay hallazgo. `AssignRoleToUsers::handle`
  (`app/Actions/Users/AssignRoleToUsers.php:54-60`) valida que el rol exista con guard `web` y que esté en
  `grantableRoles($actor)` (solo los roles que el actor ya tiene, o todos si es super_admin). Después autoriza cada
  registro con `Gate::forUser($actor)->allows('update', $user)` (`:68`). `UserPolicy::update`
  (`app/Policies/UserPolicy.php:34-49`) exige `update_user` y le niega a un delegado tanto su propia cuenta como la de
  un super_admin. Por debajo sigue `GuardaDeRolAdministrador::antesDeAsignar` (`app/Support/GuardaDeRolAdministrador.php:40-58`)
  en el pivote. Un delegado no puede asignarse super_admin: no lo tiene, no puede tocar su propia cuenta y el pivote
  lo bloquea. El botón solo aparece con `update_user` (`UserResource.php:208`). Filament no deja montar una acción
  oculta, y aunque se forzara, el dominio vuelve a autorizar. No hay IDOR: Filament resuelve los registros
  seleccionados con la consulta de la tabla, y el dominio autoriza cada uno.
- **Inyección de fórmulas en el CSV**: bien resuelta. `SafeCsv::cell` (`app/Support/Csv/SafeCsv.php:35`) antepone
  `'` cuando la celda empieza, tras espacios opcionales, por `= + - @`, o cuando empieza por tab/CR/LF. `fputcsv` con
  `;` encierra entre comillas los separadores y saltos de línea, así que una fórmula no puede colarse a media celda.
- **Fugas de PII en la exportación**: las columnas son una lista cerrada (nombre, correo, roles, fecha), en
  `ExportUsersToCsv.php:209-214`. El correo es dato personal, pero quien exporta ya lo ve en la tabla. La auditoría
  guarda solo ids y conteos (`:218-221`).
- **Búsqueda global**: solo busca por `name` y `email` (`UserResource.php:78-81`). La URL del resultado depende de
  `canEdit($record)` (`:105-108`), y Filament descarta los resultados sin URL
  (`vendor/filament/filament/src/Resources/Resource/Concerns/HasGlobalSearch.php:145-149`). Auditoría y tokens quedan
  fuera por declaración explícita (`ActivityResource.php:32`, `HeadlessApiTokenResource.php:37`). Ningún hash, token
  ni columna oculta entra a la búsqueda, y el detalle (correo y roles) lo escapa Filament.
- **XSS en la hoja de atajos**: no hay vector. `{{ $inicio }}` va escapado (`resources/views/filament/atajos.blade.php:10`);
  el `src` del script pasa por `e()` (`AdminPanelProvider.php:172`). `irAlInicio` exige el mismo origen
  (`public/js/atajos.js:186-196`) y el script no usa `innerHTML` ni `eval`. Tampoco hay problema de CSP: `script-src`
  del panel no lleva nonce (`app/Support/Csp/PoliticaDelPanel.php:19-21`) y el script es del mismo origen.
- **Choques con campos de texto**: `esCampoEditable` cubre `INPUT`/`TEXTAREA`/`SELECT`, contenteditable, los roles
  `textbox`/`combobox`/`searchbox`/`spinbutton` y sus ancestros. El intérprete se bloquea con Ctrl/Meta/Alt (y por
  tanto con AltGr), con IME, con teclas repetidas, con `defaultPrevented` y con cualquier `[role=dialog]` visible
  (`public/js/atajos.js:40-48`). Los modales de Filament llevan `role="dialog"` y `x-show`
  (`vendor/filament/support/resources/views/components/modal/index.blade.php:154-177`), así que la comprobación funciona.
- **WCAG 2.2 AA**: los atajos de una tecla se pueden apagar con una casilla persistente (2.1.4). El modal del kit
  atrapa el foco, cierra con Esc, devuelve el foco a quien lo abrió y lleva `aria-modal` y `aria-labelledby`
  (`modal.blade.php:153-166`). Las teclas tienen texto para lector de pantalla y la tabla lleva `caption`/`th scope`.
  La casilla mide 24×24 con foco visible. **No se verificó en navegador** (contraste por píxel, claro/oscuro).

## Hallazgos

No hay hallazgos de severidad alta ni media.

1. **Baja — la búsqueda global de usuarios limita antes de filtrar por permiso.** `UserResource.php:65` fija
   `$globalSearchResultsLimit = 8`, y Filament aplica `->limit()` antes de descartar los resultados sin URL
   (`HasGlobalSearch.php:139-149`). Para un delegado, si entre los 8 primeros que coinciden hay super_admins o su
   propia cuenta, ve menos de 8 resultados (o ninguno) aunque existan cuentas editables más abajo. No filtra datos:
   esconde de más. La corrección limpia es excluir en `getGlobalSearchEloquentQuery()` las cuentas que el actor no
   puede editar, en vez de depender solo de la URL.
2. **Baja — el nombre del super_admin no es el mismo en todas partes.** `UserPolicy::update`/`delete`
   (`app/Policies/UserPolicy.php:39,47,62`) usa `'super_admin'` escrito a mano, mientras que `AssignRoleToUsers`
   (`:97-100`) y `GuardaDeRolAdministrador` leen `filament-shield.super_admin.name`. En un sistema donde ese rol se
   llame «administrador», la policy dejaría que un delegado tocara cuentas de administración, y la acción masiva se
   apoya en esa policy. Es anterior a la PR, pero la PR suma un camino nuevo que depende de ella.
3. **Baja — el candado de búsqueda no cubre los recursos de plugins.** `BusquedaGlobalDeRecursosTest.php:304` filtra
   solo `App\Filament\Resources\`. `RoleResource` de Shield declara `$recordTitleAttribute = 'name'`
   (`vendor/bezhansalleh/filament-shield/src/Resources/Roles/RoleResource.php:42`), así que ya era buscable (protegido
   por su policy) sin pasar por el candado. Por eso el spec se equivoca al decir que «⌘K no busca nada» (§1).
4. **Baja — la exportación carga toda la selección antes de aplicar el tope.** Con «seleccionar todo» sobre una tabla
   grande, Filament hidrata todos los registros seleccionados y recién después `ExportUsersToCsv.php:188-194` rechaza
   por pasar de 1.000. Es un riesgo de memoria y tiempo que solo puede provocar un usuario autorizado.
5. **Baja — dos tests prueban menos de lo que dicen.**
   - `AccionesDeUsuariosTest.php:195` («omite las cuentas que quien exporta no puede ver una por una») usa un actor sin
     `view_user`. Como `UserPolicy::view` no mira el registro (`UserPolicy.php:18-21`), la omisión es todo o nada y el
     caso «una por una» no se ejercita.
   - `BusquedaGlobalTest.php:178-186` busca «reservado» con ActivityResource, que tampoco era buscable antes de la PR
     (no tiene título). La aserción útil es `canGloballySearch() === false`; la búsqueda no prueba nada adicional.
6. **Baja — UX.** `crearRegistro` solo encuentra la creación cuando es un enlace `a[href$="/create"]` en `.fi-header`
   (`public/js/atajos.js:156`), así que «C» no hace nada en los recursos que crean desde un modal. El botón «Atajos» se
   oculta bajo 1024 px (`public/css/panel.css:765`): con una tablet y teclado físico, la hoja sigue abriéndose con «?».

## Zona sensible

**Sí.** La PR toca permisos y roles (asignación masiva de roles, autorización por policy), datos personales
(exportación CSV con correo y búsqueda global sobre usuarios) y la exposición de credenciales (decide dejar fuera los
tokens de servicio). Una aprobación de Copilot quedaría como provisional y la confirma otra casa.

## Pendiente de evidencia

- Suite Pest con base de datos y PHPStan completo en CI sobre `acda181`. En local, 41 tests no corrieron por falta de
  MariaDB.
- Verificación en vivo de la hoja de atajos: capturas en claro/oscuro, recorrido por teclado y contraste.

VEREDICTO: APROBADO
