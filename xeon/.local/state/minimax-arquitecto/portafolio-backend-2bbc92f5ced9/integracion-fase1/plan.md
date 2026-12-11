# Plan: unir los carriles aprobados de la fase 1 en una rama de integración

Rama: `feature/integracion-fase1`, creada desde `feature/perimetro-totp` (`bb2019b`). Se le fusiona
`feature/contenido-exportador` (`376ddba`). **No se toca `develop`**: la pantalla de casos espera a César.

## Diagnóstico

Los dos carriles salen de `develop` (`6ea8958`) y se aprobaron por separado. Juntos chocan en tres puntos:

- `.env.example:281` — conflicto de contenido real al fusionar: `perimetro-totp` añade el bloque `BIND_HOST` y
  `contenido-exportador` añade el bloque `CONTENIDO_*` en el mismo lugar. Hay que conservar **los dos bloques**.
- `tests/Feature/Contenido/CasoResourceTest.php:15-24` — el helper `usuarioDeContenidoCon()` entra al panel solo con
  la marca `auth.two_factor_verified`. Con TOTP obligatorio (`app/Providers/Filament/AdminPanelProvider.php`,
  `multiFactorAuthentication(..., isRequired: true)`), Filament redirige a configurar la app y `assertOk()` falla.
  Mismo caso que resolvió `conAppDeAutenticacion()` en `tests/Pest.php:82`.
- `tests/Feature/EsquemaDiagramaTest.php` (constante `ESQUEMA`) y `tests/Feature/PoliciesCubrenTodoTest.php:106` —
  cada rama las ajustó por su lado; la fusión automática debe dejar ambas ediciones (columnas de TOTP en `users` y
  tabla `casos`; conteo 5). Si git no lo resuelve solo, se conservan las dos.

## Patrones de diseño (Refactoring Guru)

No. Es una fusión de dos ramas ya aprobadas: no se introduce diseño nuevo ni abstracción alguna.

## Tarea 1 — Fusionar y dejar verdes las pruebas de ambos carriles

1. En `feature/integracion-fase1`: `git merge --no-ff feature/contenido-exportador`. Resolver `.env.example`
   conservando ambos bloques (primero `BIND_HOST`, línea en blanco, luego `CONTENIDO_*`), sin marcadores. Mensaje del
   commit de fusión: «Une contenido-exportador y perimetro-totp en la rama de integración».
2. Añadir este archivo nuevo, tal cual, `tests/Feature/Contenido/CasosConTotpTest.php`:

```php
<?php

use App\Filament\Resources\CasoResource;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Permission;

uses(RefreshDatabase::class);

function usuarioDeCasos(): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', 'view_any_caso'] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return $usuario;
}

it('con TOTP configurado y permiso, la lista de casos responde', function () {
    $this->actingAs(conAppDeAutenticacion(usuarioDeCasos()));

    $this->get(CasoResource::getUrl('index'))->assertOk();
});

it('sin TOTP configurado, la lista de casos no se muestra: manda a configurarlo', function () {
    $this->actingAs(usuarioDeCasos());

    $this->get(CasoResource::getUrl('index'))->assertRedirect();
});
```

3. En `tests/Feature/Contenido/CasoResourceTest.php`, la **única** edición permitida: dentro de
   `usuarioDeContenidoCon()`, envolver el usuario con `conAppDeAutenticacion($usuario)` antes de devolverlo. Ninguna
   aserción cambia.
4. Si otra prueba existente falla por la unión, se corrige el **código** si es un defecto real; si es solo que la
   prueba entra al panel sin TOTP, se usa `conAppDeAutenticacion()` sin tocar aserciones, y se anota en el reporte.

Rojo (antes del paso 3, tras la fusión):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/CasoResourceTest.php`
→ falla.

Verde:
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido tests/Feature/Seguridad tests/Feature/EsquemaDiagramaTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/EnvExampleCompletoTest.php`
→ todo en verde, incluidos los dos casos de `CasosConTotpTest`.

Commit de los pasos 2 a 4 aparte del de fusión.

## Tarea final — Verificación completa

La registra el arquitecto con `verificar.sh integracion-fase1 final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
5. `git status --porcelain` vacío.

## Reglas para el constructor

- Commits en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit ...`. Sin push ni PR. No tocar `develop`,
  `feature/perimetro-totp` ni `feature/contenido-exportador`.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias.
- No correr la suite completa, PHPStan ni los escáneres. Las verificaciones van en primer plano con `verificar.sh`.
- No borrar pruebas ni cambiar aserciones existentes. No tocar la skill, este plan ni `verificacion.txt`.
- No levantar, recrear ni borrar contenedores o volúmenes.
- Lo que no se pueda cumplir va a `.superpowers/minimax/integracion-fase1/reporte.md` con evidencia.

## Fuera de alcance

- Fusionar a `develop` o a `main`, push y PR.
- Cualquier funcionalidad nueva.

PLAN_LISTO
