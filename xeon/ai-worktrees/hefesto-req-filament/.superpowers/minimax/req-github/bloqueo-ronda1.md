# Bloqueo — req-github, Tarea 1

Construcción detenida en la Tarea 1. Hay dos puntos del plan que no se pueden cumplir tal como están
escritos. Ninguno es del código de producción: uno es un test de aceptación y el otro es una regla de
PHPStan contra el contrato de `config/requerimientos.php`.

## 1. Un test de `GitHubClienteTest.php` no puede pasar con ninguna implementación

Test: `it('una rama inexistente devuelve null y un error de GitHub no filtra el token ni el cuerpo')`
(plan.md:463-482).

El test llama primero a `EscenarioGitHub::github()` (que registra un `Http::fake(closure)` que **siempre**
devuelve una respuesta) y después a
`Http::fake(['api.github.com/*' => Http::response([...], 401)])` esperando que el 401 reemplace al primero.

En el Laravel instalado (v13.42.0) los fakes se **apilan**, no se reemplazan, y gana el primero que
devuelve algo:

- `vendor/laravel/framework/src/Illuminate/Http/Client/Factory.php:351` — `fake()` hace
  `$this->stubCallbacks = $this->stubCallbacks->merge(...)`.
- `vendor/laravel/framework/src/Illuminate/Http/Client/PendingRequest.php:1823-1832` — el handler hace
  `->map->__invoke(...)->filter()->first()`.

Resultado: la segunda llamada a `shaDeRama(..., 'develop')` sigue respondiendo 200 con el sha `bbbb…`, no se
lanza `GitHubNoDisponible` y el test falla en `expect($error)->not->toBeNull()` (línea 80 del test).

Salida real (está en `verificacion.txt`, tarea 1, verde): `Tests: 1 failed, 18 passed (39 assertions)`.

Comprobado con un test desechable (ya borrado, no quedó en el repo):

- con el orden del plan, la segunda llamada devuelve `bbbb…` (el 401 nunca se aplica);
- con **solo** el fake 401 (sin `EscenarioGitHub::github()` antes), el cliente lanza
  `GitHubNoDisponible` con `status === 401`, mensaje con «401», sin token, sin «Bad credentials» y sin
  `getPrevious()`. Es decir: la implementación cumple la intención del test.

Arreglos posibles (los decide el arquitecto; no toqué el test):

- partir el test en dos (uno con `EscenarioGitHub::github()` para el 404 → `null`, otro solo con el fake 401), o
- antes del segundo fake, reiniciar la fábrica: `Http::swap(new \Illuminate\Http\Client\Factory);`
  seguido de `Http::preventStrayRequests();`.

Con cualquiera de los dos el total esperado de la tarea cambia (19 → 20 si se parte en dos).

## 2. PHPStan no puede dar `[OK] No errors` con el `config/requerimientos.php` del contrato

El contrato (plan.md:65-73) pide `env('REQUERIMIENTOS_GITHUB_*')` en
`presets/modulos/requerimientos/config/requerimientos.php`. Ese archivo no está en el `config/` de la
aplicación, y larastan lo marca:

```
vendor/bin/phpstan analyse -c .superpowers/minimax/req-github/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos
  :12, :13, :15, :16  Called 'env' outside of the config directory which returns null when the config is cached, use 'config'.
                      🪪 larastan.noEnvCallsOutsideOfConfig
 [ERROR] Found 4 errors
```

Son los únicos 4 errores; el resto del código de la Tarea 1 pasa nivel 8. El plan prohíbe a la vez
`@phpstan-ignore`, baseline nuevo y tocar `phpstan.neon` / `phpstan-modulo.neon` (plan.md:1076 y 1093-1094),
así que el paso 3 de la verificación final es inalcanzable. Es el mismo caso que `phpstan.neon` ya
resuelve para `presets/rust-wasm/archivos/config` con un `excludePaths`.

Salidas posibles (decisión del arquitecto): excluir `presets/modulos/requerimientos/config` en
`phpstan.neon` o en `phpstan-modulo.neon`, o permitir un `ignoreErrors` acotado a ese identificador y esa ruta.

## Estado en que quedó el repo

- **Sin commit.** La Tarea 1 no está en verde, así que no se commiteó nada. HEAD sigue en `fc4266e`.
- En el árbol de trabajo, sin commitear:
  - `presets/modulos/requerimientos/config/requerimientos.php` (modificado: clave `github`)
  - `presets/modulos/requerimientos/src/GitHub/{RepoGitHub,ReposPermitidos,GitHubNoDisponible,ClienteGitHub}.php`
  - `tests/Generador/Modulos/Requerimientos/Soporte/EscenarioGitHub.php` (copiado textual del plan)
  - `tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php` (copiado textual del plan)
- `verificacion.txt` tiene el rojo de la tarea 1 (`exit=1`, 19 failed) y la corrida posterior (`exit=1`,
  1 failed / 18 passed).
- Pint sobre el módulo y los tests: `passed`.
- Tareas 2 a 5: **no empezadas**.
- Los contenedores `req-github-mariadb-test` y `req-github-pgsql-test` siguen levantados para la ronda siguiente.
