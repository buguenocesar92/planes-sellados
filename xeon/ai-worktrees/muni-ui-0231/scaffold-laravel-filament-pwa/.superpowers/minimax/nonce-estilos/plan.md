# Plan: candado del nonce en los `<style>` de muni-ui (rescate del PR #186)

Rama `feature/candado-nonce-estilos-20261130`, base `origin/develop` (`51d13a1`). Worktree:
`/home/cesar/ai-worktrees/muni-ui-0231/scaffold-laravel-filament-pwa`.

## Diagnóstico

- El PR #186 (cerrado sin fusionar el 2026-11-30, reemplazado por el #205) traía
  `tests/Feature/EstilosDeMuniUiConNonceTest.php`: comprueba que todo `<style>` en línea que imprimen los
  componentes `<x-muni::…>` lleva el nonce de la petición. `develop` no tiene esa prueba
  (`git ls-tree -r origin/develop tests | grep -i nonce` solo da `NonceCompartidoTest`, `NonceNoSeRegalaTest` y
  `NoncePorPeticionTest`, que miran la cabecera y Vite, no los `<style>` del paquete).
- El scaffold ya está en `laravel-muni-ui` `^0.23.1` (`composer.json:28`), que incluye el nonce desde la 0.20.1.
  Se espera que la prueba PASE tal cual: es un candado de caracterización, no un arreglo.
- La prueba usa `/admin/componentes` (`tests/Feature/MuestrarioDeComponentesTest.php:33`) y
  `conSegundoFactorSuperado()` (`tests/Pest.php:67`), que existen en `develop`.

## Entorno

- `vendor/` ya está instalado en este worktree con el lock de `develop` (muni-ui v0.23.1, mfa v1.26.3, shared
  v1.27.0). No correr `composer update`. Si `composer install` hiciera falta: `php ~/ai-worktrees/dev26/composer/composer.phar install`.
- `tests/Feature` usa MariaDB y Redis: levantar efímeros propios en los puertos 33981 (MariaDB, usuario `sistema`,
  clave `sistema_pw`, base `sistema_test`) y 33982 (Redis), con nombres `nonce-estilos-db` y `nonce-estilos-redis`,
  y usar el envoltorio `~/ai-worktrees/_pruebas-muni-ui/pest` (en adelante `<pest>`). Retirar los contenedores al terminar.
- Todo comando pesado por `~/bin/carga-segura nonce -- <cmd>`, uno a la vez; esperar la cola, no cancelar.
  **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`.
- No leer archivos de entorno reales; no tocar `.githooks`; temporales en `~/ai-worktrees/_pruebas-muni-ui/tmp`, nunca en `/tmp`.
- Para una misma verificación, siempre el MISMO texto de comando en `verificar.sh`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una sola prueba de caracterización; no hay estructura nueva.

## Tarea 1 — Agregar el candado

Crear `tests/Feature/EstilosDeMuniUiConNonceTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Vite;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/**
 * Candado de muni-ui 0.20.1: los <style> en línea que imprimen los componentes
 * <x-muni::…> llevan el nonce de la petición (el de Vite, que NonceParaVite
 * comparte con la cabecera).
 *
 * La política del panel deja los estilos en 'self' + 'unsafe-inline' (ver
 * PoliticaBase): un nonce en style-src haría que el navegador ignorara
 * 'unsafe-inline' y rompiera los estilos de Filament. Por eso la cabecera no
 * declara nonce de estilos y el candado se ata al nonce de Vite de la misma
 * petición. Aun así, el nonce en los <style> de muni-ui es lo que los mantiene
 * vivos el día que el panel endurezca style-src.
 */
it('todo <style> en línea de muni-ui lleva el nonce de la petición', function () {
    conSegundoFactorSuperado();

    $superAdmin = User::factory()->create();
    $superAdmin->assignRole(Role::create(['name' => 'super_admin', 'guard_name' => 'web']));

    $respuesta = $this->actingAs($superAdmin)->get('/admin/componentes')->assertOk();

    $nonce = Vite::cspNonce();
    expect($nonce)->not->toBeEmpty('la petición no generó nonce');

    $etiquetas = [];
    preg_match_all('/<style\b([^>]*)>(.*?)<\/style>/is', (string) $respuesta->getContent(), $etiquetas, PREG_SET_ORDER);

    $deMuni = array_values(array_filter($etiquetas, static fn (array $e): bool => str_contains($e[2], 'muni')));

    expect($deMuni)->not->toBeEmpty('el muestrario no imprime ningún <style> de muni-ui');

    foreach ($deMuni as $etiqueta) {
        expect($etiqueta[1])->toContain('nonce="'.$nonce.'"');
    }
});
```

**Sin rojo previo, a propósito:** el comportamiento ya existe en el paquete instalado y `vendor/` no se edita, así
que no hay forma legítima de ver esta prueba fallar primero. No inventar un rojo.

**Si la prueba FALLA:** no tocar las aserciones, ni `app/`, ni `vendor/`, ni la política CSP. Escribir
`.superpowers/minimax/nonce-estilos/bloqueo.md` con la salida literal de Pest y, por cada `<style>` de muni-ui sin
nonce, los primeros 200 caracteres de su contenido (para ubicar el componente). Terminar sin commit: es un hallazgo
de seguridad del paquete y lo decide el arquitecto.

Verificación (todas con salida 0):

    bash $S/verificar.sh nonce-estilos 1 '~/bin/carga-segura nonce -- <pest> tests/Feature/EstilosDeMuniUiConNonceTest.php tests/Feature/MuestrarioDeComponentesTest.php tests/Feature/NonceCompartidoTest.php tests/Feature/NonceNoSeRegalaTest.php tests/Feature/NoncePorPeticionTest.php'
    bash $S/verificar.sh nonce-estilos final '~/bin/carga-segura nonce -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh nonce-estilos final './vendor/bin/pint --test tests/Feature/EstilosDeMuniUiConNonceTest.php'
    bash $S/verificar.sh nonce-estilos final 'red-team-fuzzer .'
    bash $S/verificar.sh nonce-estilos final 'universal-pattern-detector --with-semgrep .'

(`<pest>` se escribe con su ruta real, `~/ai-worktrees/_pruebas-muni-ui/pest`. Si Pint pide un cambio de estilo,
aplicarlo solo a ese archivo sin cambiar aserciones y repetir la primera verificación y Pint.)

Commit único, local: `git add -N tests/Feature/EstilosDeMuniUiConNonceTest.php` y
`git commit --only -- tests/Feature/EstilosDeMuniUiConNonceTest.php` con el mensaje:

    test(muni-ui): candado del nonce en los <style> de los componentes

    El PR #186 traía esta prueba y se cerró reemplazado por el #205, que no la
    incluyó. Sin ella nada avisa si una versión del paquete vuelve a imprimir
    un <style> sin el nonce de la petición.

Sin atribución a IA en el commit.

## Fuera de alcance

- `composer.json`, `composer.lock`, `vendor/`, `app/`, `config/`, la política CSP y cualquier otra prueba.
- `tests/Feature/MuniUiAlDiaTest.php` del PR #186: lo cubre `tests/Generador/ElTemaPublicadoEsElDelPaqueteDeInterfazTest.php`.
- README, CHANGELOG, CLAUDE.md y `docs/`.
- Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
