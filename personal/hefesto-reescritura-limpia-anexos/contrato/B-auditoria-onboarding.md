# Contrato B — Auditoría y Onboarding de `hefesto/laravel-shared`

Fase de sala limpia. Este contrato sale **solo de los consumidores** (refs remotas, vía `git show` /
`git grep`). No se leyó el paquete, ningún `vendor/` ni `~/Dev/muni`.

## 0. Fuentes y alcance

| Repo | Ref | ¿Usa símbolos de esta área? |
|---|---|---|
| calify-fit-api | origin/develop | Sí |
| hefesto-scaffold | origin/develop | Sí (es el origen; los demás son copias) |
| hefesto-cotizador | origin/develop | Sí |
| cas-graneros | origin/develop | Sí |
| hefesto-laravel-mfa | origin/develop | No (0 coincidencias) |
| hefesto-laravel-ui | origin/main | No (0 coincidencias) |

**Los cuatro consumidores son idénticos en todo lo de esta área.** Se compararon los hashes de blob de
`app/Policies/RolePolicy.php`, `app/Filament/Resources/ActivityResource.php`, `ActivityResource/Pages/ListActivities.php`,
`OnboardingTourResource.php`, las tres páginas de onboarding, `app/Models/OnboardingTour.php`,
`config/filament-shield.php`, `app/Http/Controllers/OnboardingController.php`, la migración de onboarding y los tests
`PoliciesDelPanelTest.php` y `PoliciesDeOnboardingTest.php`: el mismo blob en los cuatro. Por eso las líneas que se citan
abajo son de calify-fit-api, y valen igual para los otros tres (en `AppServiceProvider.php` solo cambia el número de línea,
que se indica por repo).

En el scaffold no hay plantillas ni stubs aparte que nombren estos símbolos (`tools/`, `presets/`, `stubs/`): el proyecto
generado es una copia del propio `app/` del scaffold. El único preset que toca el área es
`presets/inertia-react/archivos/app/Http/Controllers/Consola/EventosController.php:68`, que llama
`Gate::authorize('viewAny', Activity::class)`: esa llamada resuelve contra la `ActivityPolicy` del paquete (ver B2).

Versiones fijadas en el `composer.lock` de calify-fit-api (para saber contra qué APIs se escribe):
`filament/filament v5.11.0`, `bezhansalleh/filament-shield 4.2.0`, `spatie/laravel-activitylog 4.12.3`,
`spatie/laravel-permission 7.4.2`; `hefesto/laravel-shared v0.1.0`.

La entrada `suggest` del paquete en ese `composer.lock` (metadatos de Composer, no implementación) confirma que el
diseño es de **dependencias opcionales**:
- `filament/filament` → «Para Auditoria\Pages\ListActivitiesBase y Onboarding\Pages\*Base … NO es una dependencia dura».
- `spatie/laravel-activitylog` → «Para Auditoria\ActivityPolicy … opcional».
- `spatie/laravel-permission` → «Para Auditoria\RolePolicy … opcional».

`require` lleva solo `illuminate/*` (^11|^12|^13), `laravel/prompts` y `php ^8.3`. **La reescritura tiene que conservar
esto:** cargar el resto del paquete sin Filament, sin activitylog ni sin permission instalados no puede fallar (autoload
perezoso: las clases de esta área solo se tocan si el consumidor las referencia).

### ¿De quién es cada pieza? (determinado)

| Pieza | Dueño | Evidencia |
|---|---|---|
| Modelo `OnboardingTour` | **Consumidor** (`App\Models\OnboardingTour`) | `app/Models/OnboardingTour.php`; `OnboardingTourResource.php:10,31` |
| Modelos `OnboardingStep`, `OnboardingProgress` | **Consumidor** | `app/Models/OnboardingStep.php`, `app/Models/OnboardingProgress.php` |
| Tablas `onboarding_tours`, `onboarding_steps`, `onboarding_progress` | **Consumidor** (migración propia) | `database/migrations/2026_06_07_000001_create_onboarding_system_tables.php` |
| `OnboardingTourResource` (form, tabla, relation managers, acción «Previsualizar») | **Consumidor** | `app/Filament/Resources/OnboardingTourResource.php` |
| `StepsRelationManager`, `ProgressRelationManager` | **Consumidor** | `app/Filament/Resources/OnboardingTourResource/RelationManagers/*` |
| `OnboardingStepPolicy`, `OnboardingProgressPolicy` | **Consumidor** | `app/Policies/OnboardingStepPolicy.php`, `app/Policies/OnboardingProgressPolicy.php` |
| `OnboardingController`, `OnboardingToursSeeder`, JS/CSS del tour | **Consumidor** | `app/Http/Controllers/OnboardingController.php`, `database/seeders/OnboardingToursSeeder.php`, `public/js/onboarding.js` |
| `ActivityResource` (tabla, `canViewAny`, `canCreate`) | **Consumidor** | `app/Filament/Resources/ActivityResource.php` |
| Modelo `Activity` y tabla `activity_log` | **spatie/laravel-activitylog** (migración publicada en el consumidor) | `ActivityResource.php:10`; `database/migrations/2026_06_02_124830_create_activity_log_table.php` |
| Modelo `Role` y tablas de permisos | **spatie/laravel-permission** | `OnboardingTourResource.php:24`; `database/migrations/2026_06_01_164859_create_permission_tables.php` |
| `OnboardingTourPolicy`, `ActivityPolicy`, `RolePolicy` | **Paquete** | ver B1–B4 |
| Páginas base `ListActivitiesBase`, `ListOnboardingToursBase`, `CreateOnboardingTourBase`, `EditOnboardingTourBase` | **Paquete** | ver B5–B8 |

Conclusión: **el paquete no trae ni modelos, ni migraciones, ni tablas, ni Resources de esta área.** Solo trae tres
policies y cuatro páginas base. Consecuencia directa: `Onboarding\OnboardingTourPolicy` no puede tipar su parámetro de
registro con `App\Models\OnboardingTour` (el paquete no conoce el namespace del consumidor). Ver B3.

`docs/PAQUETE-COMPARTIDO.md` del consumidor dice «el onboarding se queda en `app/`: `hefesto/laravel-shared` no lo
trae». Es cierto para los modelos y el Resource, pero **ya está desactualizado** respecto de la policy y las páginas.
No es asunto del paquete, pero conviene avisarle a César.

---

## Convenciones de permisos que el consumidor fija (aplican a las tres policies)

- `config/filament-shield.php` (Shield v4):
  `permissions.separator = '_'`, `permissions.case = 'snake'`; `resources.subject = 'model'`. Los nombres son
  `<accion_snake>_<modelo_snake>`: `view_any_activity`, `update_onboarding_tour`, `view_any_role`. **Nunca** el
  formato por defecto de v4 (`ViewAny:Activity`), ni el de v3 con `::` (`view_any_onboarding::tour`), que la migración
  `2026_07_17_190321_migrar_nombres_permisos_shield_v4.php` renombró a `_`.
- `policies.methods` (líneas 61–64): `viewAny, view, create, update, delete, deleteAny, restore, forceDelete,
  forceDeleteAny, restoreAny, replicate, reorder` (12). `single_parameter_methods`: `viewAny, create, deleteAny,
  forceDeleteAny, restoreAny, reorder` (solo reciben al usuario); los otros seis reciben usuario **y** registro.
- `resources.manage` (líneas 86–95): para `RoleResource` Shield genera **solo** `viewAny, view, create, update, delete`.
- `super_admin.define_via_gate = true` + `intercept_gate = 'before'`: el rol `super_admin` pasa por un `Gate::before`
  que registra Shield. **Las policies del paquete no tienen que reconocer `super_admin` ni ningún otro rol.** Lo
  prueba `PoliciesDelPanelTest.php:120-133` («eso viene del rol, no de la policy»).
- Regla del ecosistema (comentarios de `AppServiceProvider.php` y `RolePolicy.php`): en Filament, **un modelo sin
  policy queda ABIERTO**. Que una policy exista y niegue sin permiso es la propiedad de seguridad central del área.

Mapeo de método a prefijo de permiso, deducido de los tests (`PoliciesDelPanelTest.php:37-45`, `72-87`):

| Método | Prefijo |
|---|---|
| viewAny | `view_any_` |
| view | `view_` |
| create | `create_` |
| update | `update_` |
| delete | `delete_` |
| deleteAny | `delete_any_` |
| restore | `restore_` |
| restoreAny | `restore_any_` |
| forceDelete | `force_delete_` |
| forceDeleteAny | `force_delete_any_` |
| replicate | `replicate_` |
| reorder | `reorder_` |

(El dataset de `UserPolicy`, en `PoliciesDelPanelTest.php:72-87`, fija los 12 con el sufijo `_user`. Para las policies
del paquete los tests solo ejercitan `viewAny/create/update/delete`; extender el mapeo a los 12 es [INFERIDO].)

---

## B1. `Hefesto\Shared\Auditoria\RolePolicy`

### 1. Ubicaciones de uso
- `calify-fit-api|hefesto-scaffold|hefesto-cotizador|cas-graneros : app/Policies/RolePolicy.php:7`
  `use Hefesto\Shared\Auditoria\RolePolicy as RolePolicyCompartida;`
- ídem `:25` `class RolePolicy extends RolePolicyCompartida {}`
- `tests/Feature/PoliciesCubrenTodoTest.php:4,95-101` (excluye la fachada del barrido por reflexión, y dice en `:154`
  que la policy aporta «doce métodos»).
- `tests/Feature/PoliciesDelPanelTest.php:157-161` (dataset `'roles' => [Role::class, 'role']`), `:183-192`.

### 2. Superficie usada
- **Herencia:** `App\Policies\RolePolicy` extiende la base sin cuerpo: no sobreescribe nada ni define propiedades.
  La base **no puede ser `final`** y tiene que funcionar heredada sin configuración.
- **Registro:** no lo hace el consumidor a mano. Lo hace Shield (`register_role_policy => true`), que busca la ruta
  fija `app/Policies/RolePolicy.php` y registra `App\Policies\RolePolicy` para el modelo de rol de Spatie
  (comentario de `app/Policies/RolePolicy.php:9-24`). El paquete **no** tiene que registrar nada.
- **Modelo:** `Spatie\Permission\Models\Role` (los tests llaman `allows('update', new Role)`).
- **Métodos:** 12, los de `policies.methods` (dice «sus doce métodos» `PoliciesCubrenTodoTest.php:154`). Los tests
  ejercitan `viewAny`, `create` (clase) y `update`, `delete` (instancia).
- **Permisos esperados (sembrados por los tests):** `view_any_role`, `create_role`, `update_role`, `delete_role`
  (`PoliciesDelPanelTest.php:41-45` + sufijo `role`). Shield genera además `view_role` (manage del RoleResource).
- **Sin roles hardcodeados:** «delega en los permisos que Shield genera, sin hardcodear ningún rol»
  (`app/Policies/RolePolicy.php:22-23`).

### 3. Comportamiento esperado
- Cada método consulta **un único** permiso de Spatie, `<prefijo del método>role`, sobre el usuario autenticado, y
  devuelve su resultado booleano.
- Sin el permiso, `false`; con él, `true`. Un permiso no abre la puerta de otro: tener `view_any_activity` no da
  `viewAny`, `create` ni `update` sobre roles (`PoliciesDelPanelTest.php:183-192`).
- Los métodos con registro aceptan una instancia de `Role` y deciden **solo** por permiso, no por el contenido del
  registro (el barrido de `PoliciesCubrenTodoTest.php` pasa instancias vacías).
- `super_admin` lo resuelve el `Gate::before` de Shield, no esta clase.
- [INFERIDO] Parámetro de usuario tipado como `Illuminate\Foundation\Auth\User` (alias `AuthUser`), igual que las
  policies locales del consumidor (`OnboardingStepPolicy.php:8`). Para que `PoliciesCubrenTodoTest` lo reconociera
  antes de excluirlo, el primer parámetro tiene que ser no-builtin y `is_a(…, Authenticatable::class)`: un tipo como
  `Authorizable` o `Authenticatable` también sirve.
- [INFERIDO] El parámetro de registro se tipa contra `Spatie\Permission\Models\Role` o, mejor, contra el contrato
  `Spatie\Permission\Contracts\Role`, para no romper si el consumidor cambia `permission.models.role`.
- [DUDA] **Los 7 métodos fuera del `manage` de Shield** (`deleteAny, restore, restoreAny, forceDelete,
  forceDeleteAny, replicate, reorder`): Shield no genera esos permisos para roles. Si se mapean igual
  (`delete_any_role`, …), quedan siempre en `false` salvo para `super_admin`, que es lo seguro. La alternativa
  (reutilizar `delete_role` en `deleteAny`, por ejemplo) no la pide ningún consumidor. Recomendación: mapeo uniforme
  y falla cerrada. Hay que confirmarlo con César.
- [DUDA] El texto «delega en los permisos que Shield genera» puede leerse como que la clave del permiso se calcula
  con la configuración de Shield en tiempo de ejecución (separador y caja) en vez de fijarse como `snake` + `_`. Hoy
  los cuatro consumidores usan `snake` + `_`. Calcularla con Shield metería a Shield como dependencia, y no figura ni
  en `require` ni en `suggest`. Recomendación: literal `snake` + `_`, documentado.

### 4. Casos de aceptación (caja negra)
1. Con `App\Policies\RolePolicy extends RolePolicy` registrada para `Role`, un usuario sin permisos →
   `Gate::forUser($u)->allows('viewAny', Role::class)` = false; ídem `create` (clase), `update` y `delete` (con `new Role`).
2. Un usuario con exactamente `view_any_role` → `viewAny` = true; `create` = false; `delete(new Role)` = false.
3. Usuario con `create_role` → `create` true. Con `update_role` → `update(new Role)` true. Con `delete_role` →
   `delete(new Role)` true.
4. Usuario con `view_any_activity` (permiso de otro recurso) → `viewAny`, `create` y `update(new Role)` sobre Role = false.
5. Usuario con el rol `super_admin` y `define_via_gate` de Shield activo → todas true (lo da Shield; con
   `define_via_gate` apagado, la policy sola tiene que devolver **false**: no reconoce roles).
6. Los 12 métodos existen, son públicos, no son estáticos y su primer parámetro es el usuario. Cada uno devuelve
   false sin permiso.
7. Una subclase vacía (`class X extends RolePolicy {}`) se comporta igual que la base.
8. Cargar `RolePolicy` con `spatie/laravel-permission` instalado no da error. Con el paquete sin permission instalado,
   el resto del paquete arranca igual: el provider no referencia esta clase.

---

## B2. `Hefesto\Shared\Auditoria\ActivityPolicy`

### 1. Ubicaciones de uso
- `app/Providers/AppServiceProvider.php` — `use` + `Gate::policy(Activity::class, ActivityPolicy::class);`
  - calify-fit-api `:44` / `:310`
  - hefesto-scaffold `:25` / `:275`
  - hefesto-cotizador `:31` / `:302`
  - cas-graneros `:26` / `:276`
  (`Activity` = `Spatie\Activitylog\Models\Activity`, import en `AppServiceProvider.php:62` de calify.)
- `presets/inertia-react/archivos/app/Http/Controllers/Consola/EventosController.php:68` (scaffold):
  `Gate::authorize('viewAny', Activity::class);` (el comentario de `:64` dice `App\Policies\ActivityPolicy`, pero ya
  no existe: resuelve la del paquete).
- Tests: `tests/Feature/PoliciesDeOnboardingTest.php:55-60,111-116`; `tests/Feature/PoliciesDelPanelTest.php:157-181`;
  los de la consola del preset (`ConsolaExigeAutorizacionTest.php:92,156`, `PropsCompartidasSinPiiTest.php:260-281`, etc.)
  siembran `view_any_activity`.

### 2. Superficie usada
- **Registro:** explícito, `Gate::policy(Activity::class, ActivityPolicy::class)`. No se hereda ni se extiende.
- **Modelo:** `Spatie\Activitylog\Models\Activity`.
- **Métodos ejercitados:** `viewAny` (clase), `create` (clase), `update` (instancia), `delete` (instancia).
- **Permisos:** `view_any_activity`, `create_activity`, `update_activity`, `delete_activity`
  (`PoliciesDelPanelTest.php:158`, sufijo `activity`; `PoliciesDeOnboardingTest.php:34`).
- Ojo: el Resource **no** usa la policy para `viewAny`. `ActivityResource::canViewAny()` consulta
  `can('view_any_activity')` de forma directa (`ActivityResource.php:33-40`) y `canCreate()` devuelve `false`
  (`:42-45`). La policy la usan `Gate::authorize` en la consola Inertia y Filament en las comprobaciones por registro.

### 3. Comportamiento esperado
- `viewAny`: true si y solo si el usuario tiene `view_any_activity` (`PoliciesDeOnboardingTest.php:111-116`).
- `create`, `update`, `delete`: true si y solo si el usuario tiene `create_activity`, `update_activity` y
  `delete_activity` respectivamente (`PoliciesDelPanelTest.php:172-181` lo **exige** con permiso).
- [INFERIDO] Los 12 métodos de `policies.methods` con el mapeo uniforme `<prefijo>activity`. Shield genera los 12
  permisos para `ActivityResource`, porque no está en `manage`.
- `Gate::getPolicyFor(Activity::class)` tiene que devolver no-null tras el registro (`PoliciesDeOnboardingTest.php:55-60`).
- Sin roles hardcodeados. `super_admin` vía Shield.
- [DUDA, riesgo de integridad] El contrato del consumidor **exige** que `update` y `delete` sobre registros de
  auditoría se concedan a quien tenga `update_activity` o `delete_activity`. Para una bitácora con valor legal
  (Ley 21.719, trazabilidad) lo correcto sería negarlas siempre: inmutable, ni siquiera `super_admin`. Hoy no
  ocurre nada porque el Resource no ofrece edición ni borrado (`toolbarActions([])`, sin página edit), pero cualquiera
  que tenga el permiso, o `super_admin`, podría editar o borrar por otra vía que consulte la policy. Si se cambia a
  «siempre false», `PoliciesDelPanelTest` «con permiso, cada policy del panel deja pasar» se rompe en los cuatro
  consumidores. **Esto lo decide César**: o se respeta el test tal cual, o se cambia el test en los consumidores a la vez.
  Además, el `Gate::before` de Shield le daría igual a `super_admin` la edición y el borrado.

### 4. Casos de aceptación (caja negra)
1. Tras `Gate::policy(Activity::class, ActivityPolicy::class)`, `Gate::getPolicyFor(Activity::class)` es una
   instancia de `ActivityPolicy`.
2. Usuario sin permisos → `viewAny`, `create` (clase), `update(new Activity)` y `delete(new Activity)` = false.
3. Usuario con solo `view_any_activity` → `viewAny` true; `create`, `update` y `delete` false.
4. Usuario con `create_activity` → `create` true; con `update_activity` → `update(new Activity)` true; con
   `delete_activity` → `delete(new Activity)` true (salvo que César decida la inmutabilidad, ver DUDA).
5. Usuario con `view_any_onboarding_tour` → `viewAny` sobre Activity false.
6. `Gate::forUser($u)->authorize('viewAny', Activity::class)` sin permiso lanza `AuthorizationException`, que
   Laravel responde con 403 (lo que espera `ConsolaExigeAutorizacionTest`).
7. Permiso dado tras crear al usuario: con `$u->fresh()`, `viewAny` cambia de false a true (la policy no cachea nada
   por su cuenta).

---

## B3. `Hefesto\Shared\Onboarding\OnboardingTourPolicy`

### 1. Ubicaciones de uso
- `app/Providers/AppServiceProvider.php` — `use` + `Gate::policy(OnboardingTour::class, OnboardingTourPolicy::class);`
  - calify-fit-api `:45` / `:317`
  - hefesto-scaffold `:26` / `:282`
  - hefesto-cotizador `:32` / `:309`
  - cas-graneros `:27` / `:283`
  (`OnboardingTour` = `App\Models\OnboardingTour`, del consumidor.)
- Tests: `tests/Feature/PoliciesDelPanelTest.php:157-181` (dataset `'recorridos guiados' => [OnboardingTour::class, 'onboarding_tour']`).

### 2. Superficie usada
- **Registro:** explícito contra un modelo **del consumidor**. El comentario de `AppServiceProvider` (calify `:312-316`)
  dice que el `App\Policies\OnboardingTourPolicy` local «se borró al adoptar» la del paquete.
- **Métodos ejercitados:** `viewAny`, `create` (clase), `update`, `delete` (instancia `new OnboardingTour`).
- **Permisos:** `view_any_onboarding_tour`, `create_onboarding_tour`, `update_onboarding_tour`,
  `delete_onboarding_tour`. El Resource además usa `DeleteBulkAction` (`OnboardingTourResource.php:108-112`), y
  Filament consulta `deleteAny` para eso, así que hace falta `delete_any_onboarding_tour` [INFERIDO].
- Permisos hermanos que el consumidor usa en sus propias policies de pasos y progreso:
  `view_any_onboarding_tour` y `update_onboarding_tour` (`OnboardingStepPolicy.php`, `OnboardingProgressPolicy.php`).
  Tienen que conservar **exactamente** esos nombres para que la policy del tour y las de pasos y progreso sean coherentes.

### 3. Comportamiento esperado
- Cada método consulta `<prefijo>onboarding_tour` y devuelve el booleano. Los 12 métodos [INFERIDO], con el mismo mapeo.
- **Independiente del modelo:** el parámetro de registro no puede tiparse con `App\Models\OnboardingTour`.
  Recomendación: `Illuminate\Database\Eloquent\Model` o sin tipo. En ningún caso un tipo de clase que el consumidor no
  tenga [INFERIDO].
- Decide solo por permiso: no mira `role`, `system` ni `active` del tour.
- Sin roles hardcodeados.
- [DUDA, fuera del paquete] `OnboardingController.php:35,132` consulta `view_any_onboarding::tour` (nombre v3) y no
  `view_any_onboarding_tour`. Tras la migración de nombres ese permiso no existe, así que la previsualización por
  `tour_id` y la consulta del progreso ajeno quedan solo para `super_admin`. Es un bug del consumidor en los cuatro
  repos y no afecta al contrato del paquete. Reportarlo.

### 4. Casos de aceptación (caja negra)
1. `Gate::policy(App\Models\OnboardingTour::class, OnboardingTourPolicy::class)` y `getPolicyFor` no-null.
2. Usuario sin permisos → `viewAny`, `create` (clase), `update(new OnboardingTour)` y `delete(new OnboardingTour)` = false.
3. Con `view_any_onboarding_tour` → `viewAny` true; `update` y `delete` false.
4. Con `create_onboarding_tour` → `create` true. Con `update_onboarding_tour` → `update(tour)` true. Con
   `delete_onboarding_tour` → `delete(tour)` true.
5. Con `delete_any_onboarding_tour` → `deleteAny` (clase) true; sin él, false.
6. Registrada contra un modelo cualquiera de prueba (p. ej. `class TourDePrueba extends Model`), la policy funciona
   igual: no depende del namespace `App\Models`.
7. Con el permiso v3 `view_any_onboarding::tour` (y sin el v4) → `viewAny` false. Solo vale el nombre con `_`.

---

## B4. Comportamiento común a las tres policies

- No guardan estado y se pueden construir sin argumentos: `new $clase` en `PoliciesCubrenTodoTest.php:124` (se
  hacía con RolePolicy antes de excluirla).
- [INFERIDO] Usan `Illuminate\Auth\Access\HandlesAuthorization` como las locales. No es obligatorio: los métodos que
  aporta el trait no tienen como primer parámetro un usuario, y el barrido del consumidor ya los filtra
  (`PoliciesCubrenTodoTest.php:41-50`).
- Devuelven `bool` y no `Response`. `PoliciesCubrenTodoTest` exige `toBeTrue()` y `toBeFalse()` estrictos.
- Usuario no autenticado: Laravel deniega antes de llamar a la policy si el parámetro de usuario no es nullable. Se
  mantiene **no** nullable (falla cerrada).

Casos comunes:
- C1. Para cada policy y cada método público de autorización: usuario sin permisos → `false` estricto.
- C2. Para cada policy: usuario con todos los permisos `<prefijo><sufijo>` de los 12 métodos → `true` estricto en los 12.
- C3. Ningún método consulta un rol por nombre. Por ejemplo, un usuario con el rol `administrator` y sin permisos → false.

---

## B5. `Hefesto\Shared\Auditoria\Pages\ListActivitiesBase`

### 1. Ubicaciones de uso
- `app/Filament/Resources/ActivityResource/Pages/ListActivities.php:6,8` (los 4 repos):
  `class ListActivities extends ListActivitiesBase { protected static string $resource = ActivityResource::class; }`
- Ruta: `ActivityResource::getPages()` → `'index' => ListActivities::route('/')` (`ActivityResource.php:75-80`);
  slug `auditoria`, o sea `/admin/auditoria`.

### 2. Superficie usada
- **Herencia:** la subclase **solo** define `protected static string $resource`. Todo lo demás (tabla, columnas,
  filtros, permisos) lo pone el Resource del consumidor.
- Uso implícito: el método estático `::route('/')`, heredado de la página de Filament.
- La propiedad se declara como `protected static string $resource`. La base tiene que ser compatible con esa
  redeclaración: no puede declararla con otro tipo (`?string`) ni con otra visibilidad.

### 3. Comportamiento esperado
- [INFERIDO] Página de listado de Filament 5 (`Filament\Resources\Pages\ListRecords`), abstracta o concreta sin
  `$resource`, que solo muestra la tabla que define `ActivityResource::table()`.
- [INFERIDO] **Sin acciones de cabecera**: ni «Crear», ni importar, ni exportar. La auditoría es de solo lectura
  («Visor de auditoría (solo lectura)», `ActivityResource.php:12-14`; `canCreate() = false`; `toolbarActions([])`).
  Aunque `canCreate=false` ya oculta un `CreateAction`, la base no tiene que agregarlo.
- [INFERIDO] Ninguna acción por fila de editar o borrar la agrega la base (el Resource no define `recordActions`).
- [DUDA] Si la base aporta algo más: título traducido («Auditoría»), un orden por defecto, carga ansiosa de `causer`
  para evitar N+1 (la tabla usa `causer.name`), pestañas por `log_name`, o excluir el canal `consulta_bitacora` del
  preset Inertia. Ningún consumidor lo revela. Recomendación mínima: sin acciones de cabecera. Si se añade eager
  loading de `causer`, mejor ponerlo en la base: es invisible y evita el N+1.

### 4. Casos de aceptación
1. Una subclase que solo fija `$resource = ActivityResource::class` compila, se registra en el panel y
   `ListActivities::route('/')` devuelve una `PageRegistration` válida.
2. `getHeaderActions()` de la página = `[]` (o, si trae alguna, ninguna es `CreateAction` ni modifica datos).
3. Usuario con `access_panel_admin` y `view_any_activity` → GET `/admin/auditoria` = 200 y lista las filas de
   `activity_log`. Sin `view_any_activity` → 403 (lo da `ActivityResource::canViewAny`, no la base, pero la base no
   puede saltárselo: no sobrescribe `canAccess` ni `authorizeAccess`).
4. Con N actividades de N causantes distintos, renderizar la lista no hace N consultas a `users` [DUDA: solo si se
   decide meter la carga ansiosa en la base].

---

## B6. `Hefesto\Shared\Onboarding\Pages\ListOnboardingToursBase`

### 1. Ubicaciones de uso
- `app/Filament/Resources/OnboardingTourResource/Pages/ListOnboardingTours.php:6,8` (4 repos):
  solo `protected static string $resource = OnboardingTourResource::class;`
- Ruta: `'index' => ListOnboardingTours::route('/')` (`OnboardingTourResource.php:125`); slug `onboarding-tours`.

### 2. Superficie usada
- Igual que B5: herencia con `$resource` como única personalización.

### 3. Comportamiento esperado
- [INFERIDO] Extiende `ListRecords` de Filament 5.
- [INFERIDO] Acción de cabecera **«Crear»** (`Filament\Actions\CreateAction`). El Resource tiene página `create`
  (`OnboardingTourResource.php:126`) y en Filament 5 el botón de crear de un listado lo pone la página, no el Resource.
  Sin esa acción no habría forma visible de llegar a `/create`. Esa acción respeta `OnboardingTourPolicy::create`, o
  sea `create_onboarding_tour`.
- [DUDA] Si la etiqueta es «Nuevo tour» o la de Filament por defecto («Crear tour», que sale del `$modelLabel = 'tour'`).

### 4. Casos de aceptación
1. Subclase con solo `$resource` → página registrable, `route('/')` válida.
2. `getHeaderActions()` contiene exactamente una `CreateAction`.
3. Usuario con `view_any_onboarding_tour` y sin `create_onboarding_tour` → la lista carga (200) y el botón Crear no se ve.
4. Usuario con ambos permisos → el botón Crear se ve y navega a `/admin/onboarding-tours/create`.

---

## B7. `Hefesto\Shared\Onboarding\Pages\CreateOnboardingTourBase`

### 1. Ubicaciones de uso
- `app/Filament/Resources/OnboardingTourResource/Pages/CreateOnboardingTour.php:6,8` (4 repos), solo `$resource`.
- Ruta: `'create' => CreateOnboardingTour::route('/create')` (`OnboardingTourResource.php:126`).

### 2. Superficie usada
- Herencia con `$resource` como única personalización. El formulario sale de `OnboardingTourResource::form()`:
  campos `name, system, role, surface, active`.

### 3. Comportamiento esperado
- [INFERIDO] Extiende `Filament\Resources\Pages\CreateRecord`.
- [INFERIDO] Tras crear, **redirige a la página de edición** del registro recién creado, no al listado. Los pasos se
  gestionan con `StepsRelationManager`, que solo aparece en `edit` (`getRelations()`), así que redirigir a `edit` es
  lo que hace usable el alta. [DUDA] No hay test del consumidor que lo pruebe; el comportamiento por defecto de
  Filament (ir al listado) también es aceptable. Decidir.
- [INFERIDO] Respeta `OnboardingTourPolicy::create`: sin `create_onboarding_tour`, GET `/create` = 403.
- La restricción única `(system, role, surface)` de la tabla (`…create_onboarding_system_tables.php:22`) la impone la
  BD. [DUDA] Si la base valida duplicados antes de insertar para mostrar un error en el campo, en vez de un error SQL.
  Ningún consumidor lo pide.

### 4. Casos de aceptación
1. Subclase con solo `$resource` → registrable.
2. Usuario con `create_onboarding_tour` envía `name="Tour X", system="default", role="user", surface="panel",
   active=true` → existe la fila en `onboarding_tours` y la respuesta redirige a `/admin/onboarding-tours/{id}/edit`
   (o al índice, según la decisión de la DUDA).
3. Usuario sin `create_onboarding_tour` → 403 al abrir `/create`.
4. Enviar sin `name` → error de validación en `name` y ninguna fila creada (lo da el formulario del Resource; la base
   no lo anula).

---

## B8. `Hefesto\Shared\Onboarding\Pages\EditOnboardingTourBase`

### 1. Ubicaciones de uso
- `app/Filament/Resources/OnboardingTourResource/Pages/EditOnboardingTour.php:6,8` (4 repos), solo `$resource`.
- Ruta: `'edit' => EditOnboardingTour::route('/{record}/edit')` (`OnboardingTourResource.php:127`).
- La acción de fila `EditAction::make()` del Resource lleva acá (`OnboardingTourResource.php:105`).

### 2. Superficie usada
- Herencia con `$resource`. Aloja los relation managers `StepsRelationManager` y `ProgressRelationManager` del
  consumidor, que ya están autorizados por `OnboardingStepPolicy` y `OnboardingProgressPolicy`.

### 3. Comportamiento esperado
- [INFERIDO] Extiende `Filament\Resources\Pages\EditRecord`.
- [INFERIDO] Acción de cabecera **«Eliminar»** (`DeleteAction`), autorizada por `OnboardingTourPolicy::delete`, es
  decir `delete_onboarding_tour`. Borrar un tour arrastra pasos y progreso por `cascadeOnDelete`. [DUDA] Si la base
  añade también una acción «Previsualizar» en la cabecera, como la de la tabla
  (`window.onboardingPreview(id)`, `OnboardingTourResource.php:98-103`). Ningún consumidor lo revela.
- [INFERIDO] Respeta `update`: sin `update_onboarding_tour`, GET `/{record}/edit` = 403.
- [DUDA] Si al guardar redirige al índice o se queda en la edición. El defecto de Filament es quedarse.

### 4. Casos de aceptación
1. Subclase con solo `$resource` → registrable; `route('/{record}/edit')` válida.
2. Usuario con `update_onboarding_tour` cambia `active` a false y guarda → la fila queda con `active=0`.
3. Usuario sin `update_onboarding_tour` → 403 en `/{id}/edit`.
4. `getHeaderActions()` contiene una `DeleteAction`. Un usuario con `update_` y sin `delete_onboarding_tour` no la ve.
   Con ambos permisos, ejecutarla borra el tour y sus pasos y progreso (cascada de la BD) y redirige al índice.
5. Los relation managers del consumidor se renderizan en la página de edición. La base no sobrescribe
   `getRelationManagers()` ni filtra relaciones.

---

## B9. Lo que el paquete NO debe traer (para no chocar con los consumidores)

- No registra policies por su cuenta (`Gate::policy`) en su service provider. Los consumidores registran
  `ActivityPolicy` y `OnboardingTourPolicy` a mano, y Shield registra `RolePolicy` a través de la fachada. Que el paquete
  las registrara además sería inocuo para `Activity`, pero para `OnboardingTour` no puede (no conoce el modelo).
  [INFERIDO]
- No publica ni ejecuta migraciones de onboarding ni de auditoría. Las tablas ya existen en el consumidor con la
  restricción única `(system, role, surface)`, y una segunda migración chocaría.
- No define modelos `OnboardingTour`, `OnboardingStep` ni `OnboardingProgress`, ni Resources.
- No exige Filament, activitylog ni permission en `require` (siguen en `suggest`).

## Dependencias externas necesarias

| Dependencia | Para | Tipo |
|---|---|---|
| `filament/filament` ^5 (consumidores en v5.11.0) | B5–B8 (`ListRecords`, `CreateRecord`, `EditRecord`, `Filament\Actions\CreateAction` y `DeleteAction`) | `suggest` / `require-dev` para los tests |
| `spatie/laravel-permission` ^7 (7.4.2) | B1 (modelo y contrato `Role`); permisos en los tests de B1–B3 | `suggest` / `require-dev` |
| `spatie/laravel-activitylog` ^4 (4.12.3) | B2 (modelo `Activity`) | `suggest` / `require-dev` |
| `illuminate/auth` | `HandlesAuthorization`, `Gate` | ya en `require` |
| `bezhansalleh/filament-shield` 4.x | **No** lo necesita el paquete. Solo explica el registro de `RolePolicy` y el `Gate::before` de `super_admin` en el consumidor | ninguna |

Verificar en la documentación oficial de Filament 5 antes de escribir B5–B8: (a) que `protected static string $resource`
sigue siendo la declaración en `Filament\Resources\Pages\Page` (la redeclaración del consumidor tiene que ser
compatible); (b) los nombres de `getHeaderActions()` y `getRedirectUrl()`; (c) que el botón Crear del listado sigue en
la página y no en el Resource.

## Riesgos detectados (aunque no se preguntaron)

1. **Bitácora editable o borrable por permiso** (B2): el contrato actual exige que `update_activity` y
   `delete_activity` concedan. Va contra la trazabilidad de la Ley 21.719. Lo decide César.
2. **Nombre v3 en `OnboardingController`** (`:35`, `:132`, en los 4 repos): `view_any_onboarding::tour` ya no
   existe. Falla cerrada, así que no es una fuga, pero la previsualización y el progreso ajeno quedan solo para
   `super_admin`.
3. **Documentación vieja**: `docs/PAQUETE-COMPARTIDO.md` dice que el onboarding no viene del paquete.
4. **La fachada `app/Policies/RolePolicy.php` no se puede borrar** (Shield la busca por ruta). Si la reescritura
   renombra o mueve `Auditoria\RolePolicy`, los cuatro consumidores quedan con un `extends` roto y fatal al arrancar,
   y si alguien «arregla» borrando la fachada, el Resource de Roles queda ABIERTO. El FQCN `Hefesto\Shared\Auditoria\RolePolicy`
   es contrato duro, igual que los otros seis FQCN de esta área.
