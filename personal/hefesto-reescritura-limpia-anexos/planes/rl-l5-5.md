# Plan rl-l5-5: reescribir los bloques del panel que el control de similitud marcó

## Diagnóstico

El arquitecto corrió `jscpd` (≥ 40 tokens) entre este panel y bases de código externas que el constructor no ve. Fuera
de listas de `use` y cabeceras, quedaron estos bloques con la misma FORMA:

1. `src/ArcopPanelServiceProvider.php:51-64`: tres llamadas `$this->publishes([...], '<tag>')` seguidas (config, vistas, css).
2. `src/ArcopPanelServiceProvider.php:26-31`: dos bloques `if (! $this->app->bound(X::class)) { $this->app->bind(X::class, static fn () => throw ...); }`.
3. `resources/views/partes/paginacion.blade.php:10-15`: el recorrido `@foreach ($elements ...)` / `is_array($elemento)` /
   `$pagina === $paginator->currentPage()` (es la forma de la plantilla de paginación de Laravel).
4. `tests/database/migrations/2026_01_01_000000_crear_tablas_de_prueba.php:19-36`: las tablas `personas_prueba` y
   `solicitudes_ajenas` con las mismas columnas en el mismo orden.

Política: cualquier bloque idéntico se reescribe. Nombres públicos (tags de publicación, rutas, permisos, claves de
config, textos visibles) NO cambian; cambia la forma.

## Patrones de diseño (Refactoring Guru)

**No.** Cambios de forma sin cambio de comportamiento; la suite existente es la red.

## Tarea 1: Proveedor sin bloques repetidos

Archivo: `src/ArcopPanelServiceProvider.php`.

1. Reemplaza las tres llamadas a `publishes` por un recorrido sobre una constante privada de la clase:
   ```php
   /** Etiqueta de publicación => [ruta relativa dentro del paquete, función que da el destino]. */
   private const PUBLICABLES = [
       'arcop-panel-config' => ['config/arcop-panel.php', 'config'],
       'arcop-panel-views' => ['resources/views', 'vistas'],
       'arcop-panel-css' => ['resources/css/arcop-panel.css', 'css'],
   ];
   ```
   y un método privado `destinoDe(string $tipo): string` con un `match` que devuelva
   `config_path('arcop-panel.php')`, `resource_path('views/vendor/arcop-panel')` y
   `public_path('vendor/arcop-panel/arcop-panel.css')` respectivamente. El recorrido hace
   `$this->publishes([__DIR__.'/../'.$origen => $this->destinoDe($tipo)], $etiqueta);`. Mismas etiquetas y destinos
   exactos que hoy. Si la migración opcional de debajo también se publica con `publishes`, inclúyela en la misma tabla.
2. Reemplaza los dos bloques `if (! bound) bind(... throw ...)` por un método privado
   `private function exigirAlAdoptante(string $contrato, \Closure $falta): void` que haga
   `$this->app->bindIf($contrato, static fn () => throw $falta());` y dos llamadas:
   `$this->exigirAlAdoptante(BuscaTitulares::class, AdoptanteIncompleto::faltaElBuscador(...));` y la equivalente para el
   verificador. Usa `bindIf` (enlaza solo si no hay enlace previo, igual que hoy). Comprueba en el vendor que `bindIf`
   existe en el contenedor de Laravel 12/13 antes de usarlo.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-5 1 "test \$(grep -c 'this->publishes(' src/ArcopPanelServiceProvider.php) -eq 1 && ! grep -n 'app->bound(' src/ArcopPanelServiceProvider.php && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest"`
(los tests de empaquetado y de adoptante incompleto existentes deben seguir pasando sin cambios).
Commit: `git commit --only -- src/ArcopPanelServiceProvider.php`.

## Tarea 2: Paginación desde `linkCollection()`

Archivo: `resources/views/partes/paginacion.blade.php`.

Reescribe el recorrido de páginas usando `$paginator->linkCollection()` (método de `LengthAwarePaginator`; cada
elemento trae `url`, `label` y `active`; compruébalo en
`vendor/laravel/framework/src/Illuminate/Pagination/LengthAwarePaginator.php`). Omite el primer y el último elemento de
esa colección (son «anterior» y «siguiente», que la vista ya pinta por su cuenta si lo hace hoy; si la vista actual no
pinta anterior/siguiente, decide lo mínimo para conservar exactamente lo que muestran los tests existentes). Para cada
elemento: si `url` es null, `<li><span aria-hidden="true">{{ $l['label'] }}</span></li>`; si `active`,
el mismo marcado que hoy tiene la página actual (incluido su `aria-current="page"` si existe); si no, el enlace con el
mismo marcado que hoy. Conserva clases `.arcop-*`, atributos aria y textos visibles. Ya no debe aparecer `$elements`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-5 2 "! grep -n 'elements' resources/views/partes/paginacion.blade.php && grep -q 'linkCollection' resources/views/partes/paginacion.blade.php && vendor/bin/pest"`
(los tests de bandeja/paginación existentes pasan sin cambios).
Commit: `git commit --only -- resources/views/partes/paginacion.blade.php`.

## Tarea 3: Tablas de prueba con otra forma

Archivo: `tests/database/migrations/2026_01_01_000000_crear_tablas_de_prueba.php` (y solo si hace falta, los fixtures que
lean esas columnas).

- `personas_prueba`: mismas columnas y tipos, en este orden: `id`, `documento`, `fecha_nacimiento`, `nombre`,
  `telefono`, `correo`, `timestamps`.
- `solicitudes_ajenas`: renómbrala a `registros_ajenos_prueba` y su columna `nombre` a `titulo`; actualiza todo uso en
  `tests/` (`git grep -n solicitudes_ajenas tests` y el modelo de fixture que la use), sin cambiar lo que asertan los
  tests.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-5 3 "! git grep -n solicitudes_ajenas -- tests && vendor/bin/pest"`
Commit: `git commit --only -- tests` (solo las rutas que cambiaste).

## Tarea 4: CHANGELOG 1.0.0 y checkout sin credenciales persistidas

Archivos: `CHANGELOG.md`, `.github/workflows/ci.yml`.

1. `CHANGELOG.md`: bajo la cabecera existente, una sección `## [1.0.0] - Sin publicar` con viñetas que resuman, sin
   inventar nada que no esté en el repo: panel ARCOP reescrito desde cero; las rutas `arcop.*` bajo `privacidad/`; los
   tres permisos `arcop.ver`, `arcop.recibir`, `arcop.resolver`; los frenos por cubeta (búsqueda, paso 2 y registro);
   la dependencia de `hefesto/laravel-shared` con la restricción EXACTA que hoy declara `composer.json` (léela allí).
2. `.github/workflows/ci.yml`: a cada paso `actions/checkout` agrégale `with: persist-credentials: false` (si ya tiene
   `with:`, solo la clave). Motivo: el CI corre en hardware propio y el token del checkout no debe quedar en
   `.git/config` para los pasos que ejecutan código del PR.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-5 4 "test \$(grep -c 'persist-credentials: false' .github/workflows/ci.yml) -eq \$(grep -c 'actions/checkout' .github/workflows/ci.yml) && grep -q '1.0.0' CHANGELOG.md && grep -q 'arcop.resolver' CHANGELOG.md"`
Commit: `git commit --only -- CHANGELOG.md .github/workflows/ci.yml`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-5 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

Nombres públicos, textos visibles, rutas, permisos, config y cualquier otro archivo.

PLAN_LISTO
