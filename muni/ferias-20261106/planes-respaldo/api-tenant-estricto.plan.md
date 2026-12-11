# Plan: modo estricto de tenant en la API (apagado por defecto)

Worktree `/home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107` (rama `feature/claude-api-tenant-estricto-20261107`
desde origin/develop). PHP 8.5: tests `TEST_AISLADO_IMAGEN=ferias-api-graneros-app:latest bash tools/dev/test-aislado.sh estricto <rutas>`,
PHPStan con `--entrypoint php`, Pint `test-aislado.sh estricto --pint`; commits con `PATH=/tmp/php85-path:$PATH`.
Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-tenant-estricto <N|final> [--rojo] '<cmd>'`.
Commits `git commit --only -- <rutas>`, español, sin atribución a IA. No hagas push. Si falta `vendor/`, `composer install`
en el contenedor (`--entrypoint composer`).

## Diagnóstico

Deuda registrada (RUNBOOK, «tenant en modo compatibilidad»): la API acepta ferias/espejos/usuarios sin tenant. Este slug
agrega el interruptor `FERIAS_TENANT_ESTRICTO` (por defecto `false`) para rechazarlos una vez hecho el backfill. Es la
Tarea 4 del plan `vp-listado-ferias-tenant` (copiada abajo); con el interruptor apagado el comportamiento actual no cambia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es un interruptor de configuración en comprobaciones existentes.

## Tarea 1 — API: `FERIAS_TENANT_ESTRICTO` rechaza ferias, espejos y usuarios sin tenant [API]

Worktree `/home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107`. Archivos: `config/ferias.php`,
`.env.example`, `app/Ferias/FormularioSinFeria.php`, `app/Ferias/AccesoAFeria.php`, `app/Ferias/UsuarioOperativo.php`,
`app/Ferias/Firebase/DirectorioUsuariosFirestore.php`, test nuevo `tests/Unit/Ferias/TenantEstrictoTest.php`.
`PermisosFerias` y `tests/Fakes/*` no se tocan.

Contratos:
- `config/ferias.php` tras `tenant_id`:
  `'tenant_estricto' => VariableDeEntorno::interruptor(env('FERIAS_TENANT_ESTRICTO'), false),` con comentario
  «Modo estricto: rechaza ferias, espejos y usuarios sin municipioId/tenantId. Se enciende después del backfill y del
  preflight --estricto en verde». `.env.example` tras :236: `# FERIAS_TENANT_ESTRICTO=false`.
- `FormularioSinFeria::feriaDelTenant(array ...$documentos): bool`: con `config('ferias.tenant_estricto') === true`,
  un documento sin ningún campo de tenant no nulo (`tenantId`/`municipioId` ausentes o `null`) ⇒ `false`. Lo demás igual.
- `AccesoAFeria::opera(?array $usuario, string $feriaId, ?array $feria = null): bool`: con estricto, tras normalizar
  vacíos a ausentes, usuario sin `municipioId` ni `tenantId` ⇒ `false` (también cuando `$feria === null`; ya no
  hereda `FERIAS_TENANT_ID`), y feria leída sin tenant (`municipioId` y `tenantId` ausentes, `null` o `''`) ⇒ `false`,
  para cualquier rol. Sin estricto, comportamiento idéntico al actual.
- `UsuarioOperativo::desdeFirebase(string $uid, array $documento, ?string $tenantId = null, bool $tenantEstricto = false): ?self`:
  con `$tenantEstricto` y sin tenant declarado (`$documentoTenant === null`) ⇒ `null`.
- `DirectorioUsuariosFirestore::buscar`: pasa `tenantEstricto: config('ferias.tenant_estricto') === true`.

Test nuevo (completo; falla antes: la clave de config no existe y el parámetro con nombre `tenantEstricto` tampoco):

```php
<?php

// tests/Unit/Ferias/TenantEstrictoTest.php — aceptación vp-listado-ferias-tenant T4; no modificar sin el arquitecto.

declare(strict_types=1);

use App\Ferias\AccesoAFeria;
use App\Ferias\Firebase\DirectorioUsuariosFirestore;
use App\Ferias\FormularioSinFeria;
use App\Ferias\UsuarioOperativo;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function (): void {
    config()->set('ferias.tenant_id', 'municipio-graneros');
});

it('el modo estricto viene apagado por omisión y se lee de FERIAS_TENANT_ESTRICTO como interruptor', function (): void {
    expect(config('ferias.tenant_estricto'))->toBeFalse()
        ->and(file_get_contents(config_path('ferias.php')))
        ->toContain("'tenant_estricto' => VariableDeEntorno::interruptor(env('FERIAS_TENANT_ESTRICTO'), false)")
        ->and(file_get_contents(base_path('.env.example')))->toContain('# FERIAS_TENANT_ESTRICTO=false');
});

it('feriaDelTenant: sin estricto la feria sin tenant pertenece; con estricto no', function (): void {
    config()->set('ferias.tenant_estricto', false);
    expect(FormularioSinFeria::feriaDelTenant(['nombre' => 'A']))->toBeTrue()
        ->and(FormularioSinFeria::feriaDelTenant(['nombre' => 'A'], ['municipioId' => 'municipio-graneros']))->toBeTrue();

    config()->set('ferias.tenant_estricto', true);
    expect(FormularioSinFeria::feriaDelTenant(['nombre' => 'A']))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => null, 'tenantId' => null]))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => '']))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => 'municipio-graneros']))->toBeTrue()
        ->and(FormularioSinFeria::feriaDelTenant(['tenantId' => ' Municipio-Graneros ']))->toBeTrue()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => 'municipio-graneros'], ['nombre' => 'espejo sin tenant']))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => 'otro']))->toBeFalse();
});

it('AccesoAFeria: con estricto, ni usuario ni feria sin tenant operan', function (): void {
    $admin = ['rol' => 'admin', 'activo' => true];
    $adminConTenant = $admin + ['municipioId' => 'municipio-graneros'];
    $devsConTenant = ['rol' => 'devs', 'activo' => true, 'tenantId' => 'municipio-graneros'];
    $feriaSin = ['nombre' => 'A'];
    $feriaCon = ['nombre' => 'B', 'municipioId' => 'municipio-graneros'];

    config()->set('ferias.tenant_estricto', false);
    expect(AccesoAFeria::opera($admin, 'f1', $feriaCon))->toBeTrue()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', $feriaSin))->toBeTrue()
        ->and(AccesoAFeria::opera($admin, 'f1'))->toBeTrue();

    config()->set('ferias.tenant_estricto', true);
    expect(AccesoAFeria::opera($admin, 'f1', $feriaCon))->toBeFalse()
        ->and(AccesoAFeria::opera($admin, 'f1'))->toBeFalse()
        ->and(AccesoAFeria::opera($admin + ['municipioId' => ''], 'f1', $feriaCon))->toBeFalse()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', $feriaSin))->toBeFalse()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', ['nombre' => 'C', 'municipioId' => '', 'tenantId' => null]))->toBeFalse()
        ->and(AccesoAFeria::opera($devsConTenant, 'f1', $feriaSin))->toBeFalse()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', $feriaCon))->toBeTrue()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1'))->toBeTrue()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', ['nombre' => 'D', 'municipioId' => 'otro']))->toBeFalse();
});

it('UsuarioOperativo: con estricto, un usuario sin tenant no es operativo', function (): void {
    $doc = ['uid' => 'u1', 'rol' => 'admin', 'activo' => true];

    expect(UsuarioOperativo::desdeFirebase('u1', $doc, 'municipio-graneros'))->not->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc, 'municipio-graneros', tenantEstricto: true))->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc + ['municipioId' => ''], 'municipio-graneros', tenantEstricto: true))->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc + ['municipioId' => 'municipio-graneros'], 'municipio-graneros', tenantEstricto: true)?->tenantId)->toBe('municipio-graneros')
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc + ['tenantId' => 'municipio-graneros'], 'municipio-graneros', tenantEstricto: true)?->tenantId)->toBe('municipio-graneros');
});

it('DirectorioUsuariosFirestore aplica la bandera de la config', function (): void {
    $repo = new RepositorioFeriasEnMemoria;
    $repo->usuarios['u-sin'] = ['rol' => 'admin', 'activo' => true];
    $repo->usuarios['u-con'] = ['rol' => 'admin', 'activo' => true, 'municipioId' => 'municipio-graneros'];
    $directorio = new DirectorioUsuariosFirestore($repo);

    config()->set('ferias.tenant_estricto', false);
    expect($directorio->buscar('u-sin'))->not->toBeNull();

    config()->set('ferias.tenant_estricto', true);
    expect($directorio->buscar('u-sin'))->toBeNull()
        ->and($directorio->buscar('u-con'))->not->toBeNull();
});
```
(Si `RepositorioFeriasEnMemoria::usuario()` no inyecta `uid` en el documento, agrega `'uid' => '<id>'` a los dos
documentos sembrados; es el único ajuste permitido.)

Verificación (con el prefijo `cd /home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107 && …`):
- `verificar.sh vp-listado-ferias-tenant 4 --rojo '… && ./vendor/bin/pest tests/Unit/Ferias/TenantEstrictoTest.php'` → falla.
- `verificar.sh vp-listado-ferias-tenant 4 '… && ./vendor/bin/pest tests/Unit/Ferias tests/Feature/Ferias tests/Feature/Sanctum'` → verde.
- `verificar.sh vp-listado-ferias-tenant 4 '… && ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0 errores.

Criterios: con `FERIAS_TENANT_ESTRICTO` sin definir, ningún test existente cambia (incluidos
`TenantDelUsuarioTest`, `ConfiguracionFeriaTenantLegadoTest`, `PermisosFeriasContratoTest`).


## Tarea 2 — Verificación final

`final`: suite completa, PHPStan completo, Pint, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`.
Con `FERIAS_TENANT_ESTRICTO` sin definir, toda la suite actual sigue verde.

## Fuera de alcance

Panel y reglas (slug `vp-listado-ferias-tenant`); encender el modo estricto en producción.

PLAN_LISTO
