# Pedido de revisión: PR #248 `fix/controller-base-authorizes` (zona sensible: autorización)

Revisas en solo lectura, como otra casa: construyó Sonnet. El diff a revisar es `5ede6e46..141c1f22`, que trae `app/Http/Controllers/Controller.php` y `tests/Feature/ControllerBaseTest.php`. El plan sellado está en `.superpowers/minimax/scaffold-controller-authorizes/plan.md`, y la evidencia en `verificacion.txt` del mismo directorio.

## Qué debe cumplir

- `App\Http\Controllers\Controller` usa `AuthorizesRequests` y `ValidatesRequests` de Laravel 13 (los dos están en `vendor/laravel/framework/src/Illuminate/Foundation/`).
- `$this->authorize()` denegado responde 403, no 500. `$this->validate()` fallido responde 422, no 500.
- El test falla sin el fix: lo prueba el rojo de `verificacion.txt`.

## Busca

- Colisiones de los métodos de los traits (`authorize`, `authorizeForUser`, `validate`, `validateWith`, `authorizeResource`, `parseAbilityAndArguments`…) con métodos o propiedades de los controladores que extienden la clase base, en `app/` y en `presets/**/app/Http/Controllers`.
- Tests que pasen en falso, y rutas de prueba que se filtren a otros tests.
- Algún efecto en la seguridad: por ejemplo, un controlador que ahora resuelva `validate` de otra forma.

Las decisiones declaradas no se objetan: `authorizeResource()` queda fuera de alcance.

Para cada hallazgo: qué, dónde (archivo:línea), por qué y corrección. Termina con una última línea exacta: `REVISION: APROBADO` o `REVISION: CAMBIOS`.
