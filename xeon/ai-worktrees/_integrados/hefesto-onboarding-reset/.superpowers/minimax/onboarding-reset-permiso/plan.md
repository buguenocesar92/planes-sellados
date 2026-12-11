# Plan: permisos del onboarding con los nombres de Shield v4 y la policy

Rama `fix/onboarding-reset-permiso`, base `origin/develop` a62d497a. Entidad Hefesto.

## Diagnóstico

- `app/Http/Controllers/OnboardingController.php:35` y `:132` usan `$user->can('view_any_onboarding::tour')`, que es el formato de Shield v3. La migración `database/migrations/2026_07_17_190321_migrar_nombres_permisos_shield_v4.php` (líneas 7–8) renombró todos los permisos al formato v4 (`view_any_onboarding_tour`). Por eso hoy nadie más que `super_admin` (Gate::before) pasa esos chequeos:
  - `tour()` (línea 35): la previsualización por `tour_id` no funciona para un administrador que no es super_admin.
  - `reset()` (línea 132): el defecto real es de diseño, no de nombre. Borrar el progreso de OTRO usuario es una escritura, pero se autoriza con un permiso de lectura (`view_any`). Si alguien corrigiera solo el nombre, cualquier rol con solo lectura del panel de onboarding podría borrar progreso ajeno.
- `app/Policies/OnboardingProgressPolicy.php` ya define la regla correcta: `viewAny` → `view_any_onboarding_tour` (línea 24) y `deleteAny` → `update_onboarding_tour` (línea 49).
- Tests actuales en `tests/Feature/OnboardingControllerTest.php:125-170`: solo prueban con `super_admin` y con un rol sin permisos. No cubren a un rol intermedio.

## Patrones de diseño (Refactoring Guru)

No se introduce ningún patrón. Se delega la autorización a la Policy existente: el controlador deja de repetir nombres de permiso en duro y usa `can('<habilidad>', OnboardingProgress::class)`.

## Tarea 1: autorizar con la policy y exigir escritura para resetear a otro

Cambios en `app/Http/Controllers/OnboardingController.php`:
- Línea 35: `$user->can('view_any_onboarding::tour')` → `$user->can('viewAny', OnboardingTour::class)`. Previsualizar un tour se autoriza sobre el tour, no sobre el progreso, que tiene datos personales. La policy registrada en `AppServiceProvider.php:282` (`vendor/hefesto/laravel-shared/src/Onboarding/OnboardingTourPolicy.php:34`) usa el mismo permiso `view_any_onboarding_tour`.
- Línea 132: `$user->can('view_any_onboarding::tour')` → `$user->can('deleteAny', OnboardingProgress::class)`.
- El comportamiento ante un usuario sin permiso no cambia: se ignora `user_id` y se resetea el progreso propio. Así el test existente de la línea 146 sigue verde.

Tests de aceptación: agregar al final de `tests/Feature/OnboardingControllerTest.php`, tal cual. Usa `Spatie\Permission\Models\Permission`; agrega el `use` si falta.

```php
it('un rol con solo permiso de lectura NO puede resetear el progreso de otro usuario', function () {
    Permission::findOrCreate('view_any_onboarding_tour', 'web');
    $this->testRole->givePermissionTo('view_any_onboarding_tour');
    $otro = User::factory()->create();
    OnboardingProgress::create(['user_id' => $otro->id, 'tour_id' => $this->tour->id, 'completed' => true, 'completed_at' => now()]);
    OnboardingProgress::create(['user_id' => $this->user->id, 'tour_id' => $this->tour->id, 'completed' => true, 'completed_at' => now()]);

    $this->actingAs($this->user)
        ->postJson(route('onboarding.reset'), ['tour_id' => $this->tour->id, 'user_id' => $otro->id])
        ->assertOk();

    expect(OnboardingProgress::where('user_id', $otro->id)->where('tour_id', $this->tour->id)->exists())->toBeTrue();
    expect(OnboardingProgress::where('user_id', $this->user->id)->where('tour_id', $this->tour->id)->exists())->toBeFalse();
});

it('un usuario sin ningun rol NO puede resetear el progreso de otro usuario', function () {
    $sinRol = User::factory()->create();
    $otro = User::factory()->create();
    OnboardingProgress::create(['user_id' => $otro->id, 'tour_id' => $this->tour->id, 'completed' => true, 'completed_at' => now()]);

    $this->actingAs($sinRol)
        ->postJson(route('onboarding.reset'), ['tour_id' => $this->tour->id, 'user_id' => $otro->id])
        ->assertOk();

    expect(OnboardingProgress::where('user_id', $otro->id)->where('tour_id', $this->tour->id)->exists())->toBeTrue();
});

it('un rol con permiso de escritura del onboarding SÍ puede resetear el progreso de otro usuario', function () {
    Permission::findOrCreate('update_onboarding_tour', 'web');
    $this->testRole->givePermissionTo('update_onboarding_tour');
    $otro = User::factory()->create();
    OnboardingProgress::create(['user_id' => $otro->id, 'tour_id' => $this->tour->id, 'completed' => true, 'completed_at' => now()]);

    $this->actingAs($this->user)
        ->postJson(route('onboarding.reset'), ['tour_id' => $this->tour->id, 'user_id' => $otro->id])
        ->assertOk();

    expect(OnboardingProgress::where('user_id', $otro->id)->where('tour_id', $this->tour->id)->exists())->toBeFalse();
});

it('un rol con permiso de lectura del onboarding puede previsualizar un tour por id', function () {
    Permission::findOrCreate('view_any_onboarding_tour', 'web');
    $this->testRole->givePermissionTo('view_any_onboarding_tour');

    $this->actingAs($this->user)
        ->getJson(route('onboarding.tour', ['tour_id' => $this->tour->id]))
        ->assertOk()
        ->assertJsonPath('tour.id', $this->tour->id);
});

it('el controlador del onboarding no usa nombres de permiso de Shield v3', function () {
    $codigo = file_get_contents(app_path('Http/Controllers/OnboardingController.php'));
    expect($codigo)->not->toContain('::tour');
});
```

Si `tour()` no responde con la forma `tour.id`, el constructor NO cambia el test: mira la respuesta real del método (líneas 20-95) y, si la clave es distinta, lo anota en `verificacion.txt` para el revisor. No edita el test para hacerlo pasar.

Verificación (con `bash $S/verificar.sh onboarding-reset-permiso 1 '<comando>'`):
- Rojo previo: `--rojo './vendor/bin/pest tests/Feature/OnboardingControllerTest.php'`, ya con los tests agregados y antes de tocar el controlador. Debe fallar en los tests nuevos 3, 4 y 5 (escritura, previsualizar y nombres v3). Los tests nuevos 1 y 2 (solo lectura y sin rol) pasan ya en rojo, y es lo esperado: protegen contra corregir solo el nombre del permiso.
- `./vendor/bin/pest tests/Feature/OnboardingControllerTest.php`
- `./vendor/bin/pint --test app/Http/Controllers/OnboardingController.php tests/Feature/OnboardingControllerTest.php`
- `./vendor/bin/phpstan analyse --memory-limit=2G`

Verificación final (`final`): `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

Commit: `git commit --only -m "fix(onboarding): autoriza con la policy; resetear a otro exige escritura, no lectura" -- app/Http/Controllers/OnboardingController.php tests/Feature/OnboardingControllerTest.php`. Sin Co-Authored-By ni atribución a IA.

## Fuera de alcance

- Otros controladores o policies.
- La migración de nombres de Shield.
- Push.
- La suite completa: necesita MariaDB. Si el test de Feature necesita base y no hay MariaDB local, levántala con `~/bin/carga-segura` como en req-mejoras, con un contenedor propio y la contraseña por entorno, nunca escrita en la línea de comando.
- Exportar o subir `CARGA_MAX_*`.
- Leer `.env`.
- La enumeración de ids que ya existía: `exists:users,id` (línea 124) responde 422 o 200 según el id exista. Va en otro carril.

Crítica: zona sensible (permisos). La hizo un subagente Opus de solo lectura el 1-dic, con veredicto APTO, y sus 4 ajustes ya están incorporados: `OnboardingTour` en `:35`, el progreso propio en el test 1, el test de usuario sin rol y la nota sobre el rojo esperado. Se sella con ARQ_CRITICA_PLAN=0 porque DeepSeek no tiene saldo y la crítica con Gemini todavía no está en la skill.

PLAN_LISTO
