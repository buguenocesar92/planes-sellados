# Plan: dejar verde la unión de Filament 5.12.2 con la fase 1

Rama: `feature/fase1-filament-5-12-2` (`4e16a8e`), unión sin conflictos de `feature/importar-casos` (`5144738`) y
`feature/filament-5-12-2-seguridad` (`c740280`). Cada rama está aprobada por separado.

## Diagnóstico

Sobre la unión la suite da 942 en verde y **1 fallo**:

- `tests/Feature/MfaProtegeAccionesTest.php:201` — «verificado el segundo factor, la acción real del panel sí pasa»
  espera 200 y recibe 302. El usuario de `snapshotDeSesionSinVerificar()` (`:167-183`) no tiene TOTP configurado, y la
  fase 1 lo hace obligatorio en el panel (`app/Providers/Filament/AdminPanelProvider.php`,
  `multiFactorAuthentication(..., isRequired: true)`). Con Livewire 4.4.10 el middleware persistente de la ruta
  `/admin/usuarios` se reaplica de verdad en la actualización, así que la petición acaba en la redirección a configurar
  el TOTP. Es el mismo caso que ya resolvió `conAppDeAutenticacion()` (`tests/Pest.php`) en las demás pruebas del panel.
- La hipótesis hay que **comprobarla antes de corregir**: la redirección debe apuntar a
  `Filament::getPanel('admin')->getSetUpRequiredMultiFactorAuthenticationUrl()`. Si apunta a otro lado, no se corrige
  nada y se reporta con la salida literal.

## Patrones de diseño (Refactoring Guru)

No. Es un ajuste de preparación de una prueba tras unir dos ramas.

## Tarea 1 — La contraprueba de MFA entra con TOTP configurado

1. Comprobar la hipótesis (sin commitear): temporalmente, en la prueba de `:193-202`, imprimir o afirmar la cabecera
   `Location` de la respuesta y confirmar que es la URL de configuración del TOTP. Dejar constancia en el reporte.
2. Corrección, solo en la prueba «verificado el segundo factor, la acción real del panel sí pasa»: el usuario de esa
   prueba debe tener TOTP configurado mediante `conAppDeAutenticacion()`. La forma preferida es que
   `snapshotDeSesionSinVerificar()` acepte un parámetro opcional (por omisión, el comportamiento actual) y que solo esa
   prueba lo pida. La aserción `assertOk()` de `:201` y todas las demás aserciones del archivo quedan intactas.
3. Añadir en el mismo archivo una prueba nueva que fije el comportamiento encontrado:

```php
it('verificado el código pero sin TOTP configurado, la acción del panel manda a configurarlo', function () {
    $snapshot = snapshotDeSesionSinVerificar();

    session()->put('auth.two_factor_verified', true);

    actualizacionLivewireDesde($snapshot, '/admin/usuarios')
        ->assertRedirect(Filament::getPanel('admin')->getSetUpRequiredMultiFactorAuthenticationUrl());
});
```

   (con el `use Filament\Facades\Filament;` que haga falta).

Rojo (antes del paso 2):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/MfaProtegeAccionesTest.php`
→ falla 1.

Verde: el mismo comando → todo en verde, 8 pruebas.

## Tarea final — Verificación completa

La registra el arquitecto con `verificar.sh fase1-filament-union final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `docker compose exec -T app sh -c 'composer audit --locked --no-interaction'` → 0.
5. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
6. `git status --porcelain` vacío.

## Reglas para el constructor

- Commits en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -- <rutas>`. Sin push ni PR. No
  tocar ninguna otra rama.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias ni correr Composer.
- No correr la suite completa, PHPStan sobre todo el árbol ni los escáneres. Las verificaciones van en primer plano con
  `verificar.sh fase1-filament-union 1 [--rojo] '<comando literal>'`.
- No borrar pruebas ni cambiar aserciones existentes. No tocar código de `app/`. No tocar la skill, este plan ni
  `verificacion.txt`. No levantar ni recrear contenedores. No usar variables `CARGA_*`.
- Lo que no se pueda cumplir va a `.superpowers/minimax/fase1-filament-union/reporte.md` con evidencia.

## Fuera de alcance

- Cambios en el código de la aplicación, push, PR, fusión a `develop` o `main`.

PLAN_LISTO
