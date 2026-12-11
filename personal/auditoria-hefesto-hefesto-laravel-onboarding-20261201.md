# Auditoría hefesto-laravel-onboarding (1-dic-2026)

Rama y commit auditados: `origin/main` @ `507b072` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-onboarding`) ·
Stack: paquete Laravel 11–13, PHP ^8.3, Filament ^5.10.1 opcional, spatie/laravel-permission opcional ·
Qué hace: tours de onboarding (tours, pasos, progreso por usuario) con API de 3 rutas, recurso Filament y 2 relation managers ·
Toca: auth (autorización de API y panel) sí / cobro no / datos personales sí (nombre y correo de usuarios en el progreso).

Alcance leído: `src/` completo (provider, controlador, 3 modelos, 3 policies, recurso Filament, 3 páginas, 2 relation
managers), `config/onboarding.php`, la migración, `tests/TestCase.php` y partes de `tests/Http/OnboardingControllerTest.php`,
barrido de secretos en el historial (`git log --all -p`, sin coincidencias).
No se leyó / no aplica: el JS del tour (driver.js) y las vistas: **el paquete no publica vistas ni JS**; viven en los
sistemas consumidores, que no están en `~/Dev/personal` (búsqueda de `pre_action_selector|onboardingPreview` en
`~/Dev/personal` sin resultados) y no se buscaron en otras entidades. No se ejecutó nada (ni suite ni PHPStan).

## Hallazgos

### [MEDIA] M-1 `pre_action_selector` sin restricción: quien edita pasos hace que el tour pulse cualquier botón en el navegador de otros
- Categoría: seguridad
- Dónde: `src/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php:51-55` (campo libre,
  solo `maxLength(255)`; el helperText declara que «el tour pulsará» ese selector) → `src/Http/Controllers/OnboardingController.php:113-114`
  (se sirve tal cual, sin validar ni filtrar) → JS del consumidor (fuera del repo). Igual para `element_selector` (113).
- Vector: un usuario con `update_onboarding_tour` (permiso de contenido, no de administración) crea en el tour del rol
  administrador (superficie `panel`, que según `OnboardingController.php:104-105` arranca solo al abrir el panel) un paso
  con `pre_action_selector` apuntando a un botón de acción del panel (p. ej. el de una acción de borrado o de cambio de rol)
  y un segundo paso que apunta al botón de confirmación del modal. Cuando el administrador abre el panel, el tour hace los
  clics con su sesión: es una acción forzada (tipo CSRF por UI) que cruza la frontera «editor de contenido → administrador».
  El escapado de `title`/`description` no lo cubre porque no es XSS: es un selector que el JS usa para `click()`.
- Verificado: parcialmente. Confirmado por lectura que el paquete acepta y sirve cualquier selector; el comportamiento
  `click()` sale del helperText del propio paquete. No se leyó el JS consumidor.
- Test que lo reproduce (Pest, en `tests/Http/OnboardingControllerTest.php`; hoy pasa en verde demostrando el defecto,
  tras el arreglo debe fallar el `assertJsonPath`):
```php
it('no sirve pre_action_selector que no sea un ancla data-tour', function () {
    $admin = usuarioConPermiso('view_any_onboarding_tour'); // helper equivalente al de la suite
    $tour = tourDePanel('administrador');
    $tour->steps()->create([
        'order' => 2,
        'title' => 'Paso',
        'description' => 'x',
        'element_selector' => '.fi-modal button[type="submit"]',
        'pre_action_selector' => 'button[wire\\:click*="delete"]',
        'position' => 'bottom',
    ]);

    $this->actingAs($admin)
        ->getJson('/api/onboarding/tour?system=default&surface=panel')
        ->assertOk()
        ->assertJsonPath('steps.1.pre_action_selector', null); // hoy devuelve el selector arbitrario
});
```
- Arreglo sugerido: restringir ambos selectores a una lista blanca de forma `^\[data-tour="[a-z0-9_-]{1,64}"\]$`
  (regla `regex` en el formulario y filtro en el controlador antes de servir, null si no cumple); en el JS consumidor,
  pulsar solo elementos con `data-tour-action` explícito y nunca botones dentro de modales de confirmación.

### [BAJA] B-1 Tours con `surface` nula se sirven a cualquier rol en `app`/`hub`, pero `complete()` los rechaza
- Categoría: seguridad (divulgación acotada) + defecto funcional
- Dónde: `src/Http/Controllers/OnboardingController.php:64-65` (`orWhereNull('surface')`) y `76-77` (`$base()->first()`
  sin filtro de rol ni `orderBy`) frente a `OnboardingController.php:240` (`is_string($tour->surface)` exige superficie no
  nula). El formulario permite superficie vacía: `OnboardingTourResource.php:99-102` (sin `required`).
- Vector: cualquier usuario autenticado del sistema pide `GET /api/onboarding/tour?system=default&surface=app` (la
  superficie la elige el cliente) y recibe un tour de superficie nula aunque sea del rol `administrador`, con sus textos y
  selectores (mapa de la UI de administración). Al terminarlo, `POST /complete` responde 403, así que el tour se le vuelve
  a mostrar en cada carga. Con varios candidatos, `first()` sin orden hace la elección no determinista.
- Test que lo reproduce:
```php
it('no sirve en app un tour de superficie nula de otro rol', function () {
    $tour = OnboardingTour::create([
        'name' => 'Admin', 'system' => 'default', 'role' => 'administrador', 'surface' => null, 'active' => true,
    ]);
    $tour->steps()->create(['order' => 1, 'title' => 'Roles', 'description' => 'x', 'position' => 'bottom']);
    $comun = crearUsuario('comun@example.test'); // sin roles

    $this->actingAs($comun)
        ->getJson('/api/onboarding/tour?system=default&surface=app')
        ->assertJsonPath('tour', null); // hoy devuelve el tour del administrador

    $this->actingAs($comun)
        ->postJson('/api/onboarding/complete', ['tour_id' => $tour->id])
        ->assertForbidden(); // coherente con lo anterior: servir y completar deben coincidir
});
```
- Arreglo sugerido: en la 2ª regla de `tour()` filtrar `where('surface', $surface)` estricto (sin `orWhereNull`) y
  añadir `orderBy('id')`; o bien que `puedeCompletar()` reciba la superficie pedida. Una sola función de elegibilidad
  usada por las tres acciones.

### [BAJA] B-2 Un permiso de lectura autoriza escribir el progreso de otros usuarios
- Categoría: seguridad
- Dónde: `src/Http/Controllers/OnboardingController.php:166-168` (`puedeAdministrar` = `view_any_onboarding_tour`,
  `config/onboarding.php:55`) frente a `src/Policies/OnboardingProgressPolicy.php:42-50` (en el panel, borrar progreso
  exige `update_onboarding_tour`).
- Vector: un rol de solo consulta del panel (tiene `view_any_onboarding_tour` para ver la lista) hace
  `POST /api/onboarding/reset {tour_id, user_id: <cualquiera>}` y borra el progreso de cualquier usuario, cosa que en el
  panel se le niega. Impacto bajo (el tour reaparece), pero es una escalada de lectura a escritura.
- Test que lo reproduce:
```php
it('resetear a otro exige el permiso de edición, no el de listado', function () {
    $lector = usuarioConPermiso('view_any_onboarding_tour'); // sin update_onboarding_tour
    $victima = crearUsuario('victima@example.test');
    $tour = tourDePanel();
    OnboardingProgress::create(['user_id' => $victima->id, 'tour_id' => $tour->id, 'completed' => true]);

    $this->actingAs($lector)
        ->postJson('/api/onboarding/reset', ['tour_id' => $tour->id, 'user_id' => $victima->id]);

    expect(OnboardingProgress::where('user_id', $victima->id)->exists())->toBeTrue(); // hoy false
});
```
- Arreglo sugerido: separar dos permisos: previsualizar (`view_any_onboarding_tour`) y resetear a terceros
  (`Gate::allows('update', $tour)` o `delete` sobre `OnboardingProgress`), alineado con la policy.

### [BAJA] B-3 Oráculo de existencia por validación antes de autorizar
- Categoría: seguridad
- Dónde: `src/Http/Controllers/OnboardingController.php:156` (`exists:users,id` se evalúa antes de comprobar
  `puedeAdministrar`, línea 166) y `129`/`155` (`exists:onboarding_tours,id` antes de `puedeCompletar`).
- Vector: un usuario sin permisos envía `reset` con `user_id` secuenciales: 422 = no existe, 200 = existe; enumera
  los ids de usuario. Con `tour_id`, distingue tours inexistentes (422) de tours ajenos o inactivos (403).
- Test que lo reproduce:
```php
it('un usuario común no distingue ids de usuario existentes', function () {
    $comun = crearUsuario('comun@example.test');
    $tour = OnboardingTour::create(['name' => 'App', 'system' => 'default', 'role' => 'x', 'surface' => 'app', 'active' => true]);

    $existe = $this->actingAs($comun)->postJson('/api/onboarding/reset', ['tour_id' => $tour->id, 'user_id' => $comun->id]);
    $noExiste = $this->actingAs($comun)->postJson('/api/onboarding/reset', ['tour_id' => $tour->id, 'user_id' => 999999]);

    expect($existe->status())->toBe($noExiste->status()); // hoy 200 vs 422
});
```
- Arreglo sugerido: validar `user_id` como `integer` y comprobar existencia solo si `puedeAdministrar`; en `tour_id`,
  devolver 404 uniforme para inexistente y no elegible.

### [BAJA] B-4 Correo de todos los usuarios visible con el permiso de listado, sin traza de acceso (Ley 21.719)
- Categoría: seguridad / datos personales
- Dónde: `src/Filament/Resources/OnboardingTourResource/RelationManagers/ProgressRelationManager.php:32-33` gobernado por
  `src/Policies/OnboardingProgressPolicy.php:22-30` (`view_any_onboarding_tour`).
- Vector: cualquiera con el permiso de listar tours ve nombre y correo de cada usuario que abrió un tour; para saber si
  alguien completó una guía basta el nombre. No hay registro de quién consultó esos datos.
- Test que lo reproduce:
```php
it('la columna de correo no se ofrece a quien solo lista tours', function () {
    $lector = usuarioConPermiso('view_any_onboarding_tour');
    $tour = tourDePanel();
    OnboardingProgress::create(['user_id' => crearUsuario('dato@example.test')->id, 'tour_id' => $tour->id, 'completed' => true]);

    Livewire::actingAs($lector)
        ->test(ProgressRelationManager::class, ['ownerRecord' => $tour, 'pageClass' => EditOnboardingTour::class])
        ->assertTableColumnDoesNotExist('user.email'); // hoy existe
});
```
  (Ojo: `Livewire::test` se salta el middleware; este test solo prueba la columna, no la autorización de la ruta.)
- Arreglo sugerido: quitar la columna de correo (minimización) o condicionarla a un permiso propio, y registrar la
  consulta si el sistema consumidor ya tiene bitácora de accesos.

## Por confirmar
- **XSS por `tour.name`**: `OnboardingController.php:94-96` devuelve `name`/`role`/`system` sin escapar (solo se escapan
  `title`/`description`). Si el JS consumidor pone el nombre del tour en `innerHTML` (p. ej. como título del popover o
  del botón «Ver tour»), quien tenga `create_onboarding_tour` inyecta script en todos. Revisar el JS de cada consumidor.
- **Configuración publicada en los consumidores**: el defecto (`config/onboarding.php:136`) trae `mfa` y `throttle`, pero
  un sistema que publicó una versión anterior de `onboarding.php` conserva su stack viejo (p. ej. `['web','auth']`), y el
  `mergeConfigFrom` no lo corrige (fusión superficial). Verificar `onboarding.rutas.middleware` en cada consumidor.
- **CSRF**: las rutas cuelgan de `api/onboarding` dentro del grupo `web`; si un consumidor exceptúa `api/*` en
  `validateCsrfTokens(except: …)`, `/complete` y `/reset` quedan sin CSRF. No verificable desde el paquete.
- **`Gate::before` de los consumidores**: el permiso efectivo lo decide cada sistema; uno que devuelva `true` para un
  rol amplio abre M-1 y B-2 a ese rol.
- **Doble escapado**: si el JS consumidor también escapa, los textos se verán con `&amp;`. Funcional, no seguridad.

## Lo que está bien (breve)
- IDOR de progreso cerrado: `complete`/`reset` toman `user_id` de la sesión (`OnboardingController.php:138, 164`), solo el
  administrador cambia el destinatario, y `puedeCompletar()` exige elegibilidad del tour (con tests en la suite).
- Policies registradas explícitamente para los tres modelos (`HefestoOnboardingServiceProvider.php:69-78`): evita el
  «sin policy, todo autorizado» de Filament 5. Tipado `Foundation\Auth\User` falla cerrado si el usuario no lo extiende.
- Escapado de `title`/`description` en el servidor (`OnboardingController.php:111-112`), sin interruptor.
- Rutas en grupo `web` (sesión + CSRF) con `auth`, `mfa` y `throttle:60,1` por defecto; si `mfa` no existe en el
  consumidor, la ruta falla cerrada (500) en lugar de abrirse.
- Mass assignment: ninguna escritura usa `$request->all()`; `updateOrCreate` recibe valores del servidor; los formularios
  de Filament no exponen `tour_id` ni `user_id`.
- Rendimiento: `steps_count` con `counts()`, columnas `user.*` con relación (Filament las precarga), tablas paginadas,
  índices `(system, role, active)`, `(tour_id, order)` y único `(user_id, tour_id)`. Sin N+1 visibles por lectura.
- Accesibilidad: el paquete no publica vistas ni JS; el foco atrapado, `Esc` y `prefers-reduced-motion` del tour son
  responsabilidad del JS de cada consumidor y no se auditaron. La acción «Previsualizar» solo interpola un id entero.
- Sin secretos en el árbol ni en el historial (barrido por patrón).

## Contagio
Solo aquí, en lo que pude ver: en `~/Dev/personal` no hay consumidores del tour (ni `pre_action_selector` ni
`onboardingPreview` en JS/Blade). Los «siete sistemas» que cita el código no se buscaron por estar fuera de la entidad
auditada; M-1, B-1 y B-2 deberían revisarse en ellos con su propio alcance.
