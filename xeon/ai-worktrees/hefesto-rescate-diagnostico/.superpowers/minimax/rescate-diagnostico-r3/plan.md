# rescate-diagnostico-r3 — PHPStan nivel 8 del paquete hefesto-rescate y evidencia completa desde cero

## Datos de cliente: no

Repo: `Hefesto-spa/hefesto-scaffold`, worktree `/home/cesar/ai-worktrees/hefesto-rescate-diagnostico`,
rama `feature/rescate-diagnostico`. Continúa `rescate-diagnostico-r2` (no se reescribe).

## Diagnóstico

Medido hoy (2026-12-10) sobre HEAD `fb9f15fc`.

1. **Por qué hay r3.** `revisar rescate-diagnostico-r2` ronda 2 salió `CAMBIOS` por compuerta mecánica:
   «verificacion.txt no coincide con el registro de verificar.sh … rehaz con un slug r2 y evidencia desde cero».
   Causa medida: `verificacion.txt` (477 360 bytes, 31 bloques) tiene 19 bloques del 2-dic anteriores a la
   existencia del espejo; el espejo (`~/.local/state/minimax-arquitecto/hefesto-rescate-diagnostico-7ca9a920045b/rescate-diagnostico-r2/verificacion.espejo`,
   167 165 bytes, 12 bloques, creado 2026-12-10 14:52) es **sufijo exacto** del archivo
   (`cmp <(tail -c 167165 verificacion.txt) espejo` = iguales). No hubo edición a mano: es evidencia legada.
   La regla de la compuerta manda rehacer la evidencia con slug nuevo: este plan lo hace.
2. **Revisión 1 de r2 (CAMBIOS, Opus) — 4 ítems, ya corregidos en los commits `42dcf0ac`, `821f7147`, `77caef4a`, `fb9f15fc`.**
   El arquitecto leyó el diff `54cd1575..fb9f15fc` (6 archivos, +59/−6) y coincide con lo pedido:
   - Ítem 1 `src/Jobs/DiagnosticarRescate.php:72`: condición `=== null || ->lte(now())` (falla cerrado). Tests nuevos en `TrabajoDeDiagnosticoTest.php`.
   - Ítem 2 `src/Jobs/DiagnosticarRescate.php:134-136`: `fallar()` sin motivo borra la fila con `motivo_fallo` viejo. Test nuevo.
   - Ítem 3 `src/Diagnostico/Diagnosticador.php:269-271`: `marcarTope('urls_sitemap')` antes del `break`. Test nuevo en `DiagnosticadorLimitesTest.php`.
   - Ítem 4 `src/Diagnostico/LectorDeSitemap.php:79-82`: rechaza `"\0"`. Caso «xxe en UTF-16LE sin BOM» en `ReglasTest.php`.
   Este plan **no** los toca; los re-verifica en verde (Tarea 2) para que la evidencia quede completa bajo r3.
3. **PHPStan nivel 8 falla hoy (rojo real; el CI lo corre en `.github/workflows/ci.yml:239-241`, `working-directory: packages/hefesto-rescate`, `vendor/bin/phpstan analyse -c phpstan.neon`).**
   Comando (el del CI): `env -C packages/hefesto-rescate vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress --error-format=raw` → rc=1, 3 errores (medido también con 1G: mismos 3):
   - `src/Consola/DiagnosticarPendientes.php:28` `argument.type`: `chunkById()` espera `callable(Illuminate\Support\Collection<int, stdClass>, int)` y recibe `Closure(Illuminate\Database\Eloquent\Collection): void`. (El paquete no usa Larastan: `composer.json` solo trae `phpstan/phpstan ^2.1`; PHPStan resuelve `chunkById` contra `Query\Builder`.)
   - `src/Diagnostico/Diagnosticador.php:76` `function.alreadyNarrowedType`: `is_array($a)` siempre verdadero (el modelo declara `@property list<array<string, mixed>>|null $hosts_medios_aprobados`, `src/Modelos/Rescate.php:55`, cast `'array'` en `:147`).
     Con datos fuera de ese `@property` (un elemento que no sea array) el closure tipado pasa de devolver `''` a lanzar `TypeError`; equivale a lo que ya hace `ClienteDeOrigen::hostsDe()` (`src/Red/ClienteDeOrigen.php:44`, indexa `$aprobado['host']` sin comprobar) en la misma ejecución, así que no es una regresión observable. El constructor **no** debe parar por esto.
     Cobertura medida: ningún test llama a `Diagnosticador::diagnosticar()` con `hosts_medios_aprobados` no vacío (`grep -rln hosts_medios_aprobados tests` → solo `tests/Feature/AccionesDeCesarTest.php` y `tests/Feature/Red/ClienteDeOrigenTest.php`, que no pasan por el diagnosticador). Por eso la Tarea 1 agrega un test en `tests/Feature/Diagnostico/DiagnosticadorTest.php`.
   - `src/Diagnostico/Diagnosticador.php:418` `booleanAnd.leftAlwaysTrue`: `$completo = $completo && count($lista) < 100;` dentro de `if ($n === 1)`, donde `$completo` vale `true`: se inicializa en `:405`, solo `:411` (seguido de `break`) lo baja antes, y `:422` va después en la misma iteración.
4. Pendiente de revision-1 «no lo debe MiniMax» (CI remoto, decisiones de `motivo_fallo` y presupuesto de URLs): sigue fuera de alcance; el CI remoto lo corre el coordinador al publicar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres correcciones de tipos puntuales y una re-verificación; un arreglo de causa no es un patrón.

## Reglas para el constructor

- Trabaja en `/home/cesar/ai-worktrees/hefesto-rescate-diagnostico`. Sin `cd`: `git -C`, `env -C`, rutas absolutas.
- Toda verificación con `env -C /home/cesar/ai-worktrees/hefesto-rescate-diagnostico bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-diagnostico-r3 <N|final> [--rojo] '<comando>'`. El rojo primero (`--rojo`) donde la tarea lo pida.
- Un commit por tarea con código: `git -C <repo> commit --only -- <rutas>` y el mensaje literal de la tarea. Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`.
- Prohibido: Docker, editar `verificacion.txt` a mano, tocar `plan.md`/`revision-*.md`, `git reset --hard`, push, PR, borrar ramas o worktrees, subir `CARGA_MAX`, `@phpstan-ignore*`, baseline, `assert()` o `@var` en línea para callar a PHPStan.
- No tocar ningún archivo fuera de los 3 listados en la Tarea 1.
- Si un test es contradictorio o PHPStan pide algo que cambia comportamiento, parar y reportar.

## Tarea 1 — PHPStan nivel 8 en verde sin cambiar qué se encola ni qué se diagnostica

**Pasos**
Archivos (los únicos 3): `packages/hefesto-rescate/src/Diagnostico/Diagnosticador.php`, `packages/hefesto-rescate/src/Consola/DiagnosticarPendientes.php`, `packages/hefesto-rescate/tests/Feature/Diagnostico/DiagnosticadorTest.php`.

1. Registrar el rojo: `verificar.sh rescate-diagnostico-r3 1 --rojo 'env -C packages/hefesto-rescate vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'` (hoy sale 1 → el registro sale 0). Es el comando exacto del CI (`ci.yml:239-241`).
1b. Agregar al final de `packages/hefesto-rescate/tests/Feature/Diagnostico/DiagnosticadorTest.php` este test (regresión de la línea 76; pasa hoy y debe seguir pasando):
   ```php
   it('un host de medios aprobado no se anota como medios_en_host_externo', function () {
       [$res, $t] = rddDiagnosticar('wordpress.example', atributos: ['hosts_medios_aprobados' => [['host' => 'CDN.Fotos-Externas.example']]], archivo: 'wordpress-medios-aprobados');

       expect($res->diagnostico['gaps'])->toBe([])
           ->and($res->diagnostico['limites_alcanzados'])->toBe([])
           ->and($res->diagnostico['conteos']['medios'])->toBe(rddC(2, 'rest_publico'))
           ->and($res->diagnostico['conteos']['medios_bytes_estimados'])->toBe(rddC(409600, 'muestreo_head'))
           ->and($t->pedidas())->toBe([
               'GET https://wordpress.example/',
               'GET https://wordpress.example/wp-json/',
               'GET https://wordpress.example/wp-sitemap.xml',
               'GET https://wordpress.example/wp-sitemap-posts-page-1.xml',
               'GET https://wordpress.example/wp-sitemap-posts-post-1.xml',
               'GET https://wordpress.example/wp-json/wp/v2/pages?per_page=1&_fields=id',
               'GET https://wordpress.example/wp-json/wp/v2/posts?per_page=1&_fields=id',
               'GET https://wordpress.example/wp-json/wp/v2/categories?per_page=1&_fields=id',
               'GET https://wordpress.example/wp-json/wp/v2/media?per_page=20&_fields=source_url',
               'HEAD https://wordpress.example/wp-content/uploads/2025/01/vitrina.jpg',
               'GET https://wordpress.example/nosotros/',
               'GET https://wordpress.example/contacto/',
               'GET https://wordpress.example/productos-del-dia/',
               'GET https://wordpress.example/2025/01/pan-de-pascua/',
               'GET https://wordpress.example/2025/02/marraquetas/',
           ]);
   });
   ```
   La lista de peticiones es la misma de `DiagnosticadorTest.php:98-114` (las 15): el HEAD al CDN aprobado lo rechaza
   `ClienteHttpSeguro` antes del transporte, así que no aparece. Si al correrlo la lista real difiere, **para** y escribe
   `bloqueo.md` con la lista real; no ajustes la aserción.
   Base: el fixture `wordpress.example` produce hoy exactamente `[['codigo' => 'medios_en_host_externo', 'parametros' => ['host' => 'cdn.fotos-externas.example', 'cantidad' => 2]]]` (`DiagnosticadorTest.php:83`); aprobar ese host (en mayúsculas, para cubrir el `strtolower`) debe dejar `gaps` vacío; `$hostsDeMedios` se usa en `Diagnosticador.php:358` (muestreo HEAD de medios) y en `:581` (gaps); con el CDN aprobado se intenta un HEAD a `cdn.fotos-externas.example` que la red de fixtures rechaza (`PeticionRechazada` → `null` en `SondaDeOrigen::pedir()`), sin cortar el diagnóstico. El par (test de `:83` sin aprobación + este con aprobación) distingue el caso sin pasos manuales. (Nota, no criterio: mutar `$a['host']` por `''` debería hacer fallar el test nuevo.)
2. `packages/hefesto-rescate/src/Diagnostico/Diagnosticador.php:76`: reemplazar el closure por
   `static fn (array $a): string => strtolower((string) ($a['host'] ?? ''))`
   (el tipo ya lo garantiza el `@property` del modelo y `ClienteDeOrigen::hostsDe` (`src/Red/ClienteDeOrigen.php:43-45`) ya asume arrays). No tocar el resto de la línea.
3. `packages/hefesto-rescate/src/Diagnostico/Diagnosticador.php:418`: cambiar `$completo = $completo && count($lista) < 100;` por `$completo = count($lista) < 100;` (equivalente: en esa rama `$completo` siempre vale `true`).
4. `packages/hefesto-rescate/src/Consola/DiagnosticarPendientes.php:26-32`: recorrer solo los ids sin pasar por `Eloquent\Collection`, por ejemplo:
   ```php
   Rescate::query()
       ->whereIn('estado', ['creado', 'diagnosticando'])
       ->orderBy('id')
       ->pluck('id')
       ->each(static function (mixed $id): void {
           DiagnosticarRescate::dispatch((string) $id);
       });
   ```
   y quitar el `use Illuminate\Database\Eloquent\Collection;` que queda sin uso. Cambio declarado: se pasa de paginar de a 100 (`chunkById`) a una sola consulta de ids; se encolan los mismos ids en el mismo orden. Se acepta porque solo se cargan los ids (cadenas cortas), no modelos; el orden `orderBy('id')` es el mismo que usaba `chunkById`. Es la **única** forma permitida. Si PHPStan la sigue objetando, parar, escribir `bloqueo.md` con la salida literal y no buscar alternativas.

**Tests de aceptación**
- Rojo hoy: el comando PHPStan del paso 1 (rc=1, 3 errores).
- Verde tras el cambio: el mismo comando sale 0 en `verificacion.txt` (único criterio).
- Regresión (deben quedar verdes):
  - `tests/Feature/Diagnostico/TrabajoDeDiagnosticoTest.php` (líneas 48-49 corren `rescate:diagnosticar-pendientes` dos veces; línea 59, el schedule): cubre `DiagnosticarPendientes`.
  - `tests/Feature/Diagnostico/DiagnosticadorTest.php` «WooCommerce 9.4…» (`:137`, peticiones `:169-170`): cubre la línea 418.
  - `tests/Feature/Diagnostico/DiagnosticadorTest.php` «un host de medios aprobado no se anota como medios_en_host_externo» (nuevo, paso 1b): cubre la línea 76.

**Verificación**
- `verificar.sh rescate-diagnostico-r3 1 'env -C packages/hefesto-rescate vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'` → exit 0.
- `verificar.sh rescate-diagnostico-r3 1 '~/bin/carga-segura rescate-diagnostico-r3-t1 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/TrabajoDeDiagnosticoTest.php tests/Feature/Diagnostico/DiagnosticadorTest.php'` → exit 0.

- Pint (el CI corre `./vendor/bin/pint --test`, `ci.yml:153-154`, y cubre `packages/`): `verificar.sh rescate-diagnostico-r3 1 'env -C packages/hefesto-rescate vendor/bin/pint --test src/Diagnostico/Diagnosticador.php src/Consola/DiagnosticarPendientes.php tests/Feature/Diagnostico/DiagnosticadorTest.php'` → exit 0. Si falla, corre el mismo comando sin `--test` y repite la verificación.
- El test nuevo existe y corre: `verificar.sh rescate-diagnostico-r3 1 '~/bin/carga-segura rescate-diagnostico-r3-t1 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/DiagnosticadorTest.php --filter="un host de medios aprobado" --fail-on-empty-test-suite'` → exit 0.

**Commit**: `fix(rescate): PHPStan nivel 8 en verde sin cambiar qué se encola (tipos de hosts de medios, chunk de pendientes y condición siempre cierta)`

## Tarea 2 — Evidencia verde desde cero de r2 (sin código)

**Pasos**: correr, en este orden, cada comando con `verificar.sh rescate-diagnostico-r3 2 '<cmd>'`. No hay rojo: el código ya existe (commits `54cd1575` y los 4 de la revisión 1); se registra la evidencia que la compuerta no aceptó del r2.
1. `~/bin/carga-segura rescate-diagnostico-r3-t2 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/RedDePruebaTest.php`
2. `~/bin/carga-segura rescate-diagnostico-r3-t2 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/PaginaYPlataformaTest.php`
3. `~/bin/carga-segura rescate-diagnostico-r3-t2 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/ReglasTest.php`
4. `~/bin/carga-segura rescate-diagnostico-r3-t2 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/DiagnosticadorLimitesTest.php`
(El comando Node de `schemas/` se movió a la Tarea final: lee `packages/hefesto-rescate/build/`, que solo es fiable justo después de la suite completa con `build/` borrado.)

5. `~/bin/carga-segura rescate-diagnostico-r3-t2 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/ReglasTest.php --filter="UTF-16LE sin BOM" --fail-on-empty-test-suite`
6. `~/bin/carga-segura rescate-diagnostico-r3-t2 -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/DiagnosticadorLimitesTest.php --filter="hallazgo 2: si el tope se llena justo al terminar un hijo" --fail-on-empty-test-suite`

**Tests de aceptación**: los 6 comandos salen 0 (todos son regresión; ninguno es rojo hoy). Deben aparecer en verde, entre otros, el caso «xxe en UTF-16LE sin BOM» (ReglasTest) y el del índice de 2 hijos con `maxUrlsSitemap: 4000` (DiagnosticadorLimitesTest).

**Verificación**: los 6 bloques `tarea=2` con `exit=0` en `verificacion.txt`.

**Commit**: ninguno (no hay cambios de código).

## Tarea final

Con `verificar.sh rescate-diagnostico-r3 final '<cmd>'`, todos exit 0:
1. `rm -rf packages/hefesto-rescate/build && ~/bin/carga-segura rescate-diagnostico-r3-tfinal -- env -C packages/hefesto-rescate php -d memory_limit=1G vendor/bin/pest tests/Feature/Diagnostico/DiagnosticadorTest.php` (regenera `build/diagnosticos-emitidos/`, incluido `wordpress-medios-aprobados.json`; la suite completa la corre el CI de la PR).
1b. `~/bin/carga-segura rescate-diagnostico-r3-tfinal -- env -C schemas node --test test/rescate-diagnosticos-emitidos.test.mjs test/rescate.test.mjs` (valida los JSON recién emitidos; el de eventos depende de otro test PHP ajeno a esta rama y lo cubre el CI).
2. `env -C packages/hefesto-rescate vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress`
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep packages/hefesto-rescate/src/Diagnostico/Diagnosticador.php` y, como comando aparte, `universal-pattern-detector --with-semgrep packages/hefesto-rescate/src/Consola/DiagnosticarPendientes.php` (ambos exit 0).
5. `test -z "$(git status --porcelain -- packages schemas)"` (sin cambios sin commitear en código; `.superpowers/` queda fuera a propósito).

## Fuera de alcance

- Mezclar `develop` en la rama, push, PR y CI remoto: los hace el coordinador tras el APROBADO.
- La suite completa del paquete y del repo, y `rescate-eventos-emitidos.test.mjs`: los corre el CI de la PR (regla de César: suites completas en GitHub).
- Las decisiones abiertas de revision-1 de r2 (`motivo_fallo` hacia el portal; reinicio del presupuesto de URLs al reintentar).
- Cualquier otro archivo del paquete o del repo.

## Crítica ronda 3 (Opus, 10-dic): 3 objeciones, incorporadas

(1) diagnóstico de `$hostsDeMedios` (`:358` y `:581`) y aserciones de `medios_bytes_estimados` y de las 15 peticiones
exactas en el test de 1b; (2) cambio de `chunkById` a una consulta de ids declarado, título y commit «sin cambiar qué
se encola»; (3) la mutación de `$a['host']` queda como nota, fuera de los tests de aceptación.

## Sellado forzado (César, 10-dic, ronda extra)

Crítica ronda 4 (Opus): 5 objeciones, todas de forma o comprobaciones adicionales; ninguna cambia el diseño ni la
seguridad. Todas aplicadas:
1. Suite completa local → la Tarea final corre solo `DiagnosticadorTest.php` y los dos `.mjs` que dependen de él; la suite
   completa queda para el CI de la PR («Fuera de alcance»).
2. Pint → verificación `pint --test` sobre los 3 archivos en la Tarea 1.
3. Tests que podrían no existir → filtros con `--fail-on-empty-test-suite` (test nuevo en la Tarea 1; «UTF-16LE sin BOM»
   y «hallazgo 2…» con `maxUrlsSitemap: 4000` en la Tarea 2).
4. Frase falsa sobre `$completo` → corregida (`:411` con `break`, `:422` después).
5. Justificación del paso 4 → reemplazada por la verdadera (solo ids, mismo orden).

PLAN_LISTO
