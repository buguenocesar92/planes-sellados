# Plan: arcop-como-se-busca (laravel-muni-ui)

Repo: `~/ai-worktrees/laravel-muni-ui-arcop` (rama `bugfix/claude-arcop-como-se-busca-20261129`, desde
`origin/develop` = `89602e9c73e0108dd05663a3a4054f1773034802`, versión publicada actual `v0.23.0`).
Entidad: muni. Paquete público, CI deshabilitado por diseño: **la verificación es local**.

**Depende de** `~/ai-worktrees/laravel-muni-shared-arcop` (rama `bugfix/claude-arcop-como-se-busca-20261129`,
ya construida y aprobada: commits `8093b3b` —la interfaz— y `12d193b` —documentación—, HEAD
`12d193b10d18a45faf0e3fbbeb7b9176d9dc15be`). La interfaz es
`Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca`. El tag `v1.27.0` de shared **no existe todavía**: lo
pone César.

Objetivo: que el alta de solicitudes ARCOP no dé 500 con un buscador de titulares que cumple al pie de la letra
el contrato publicado `BuscaTitulares`; usar el texto del buscador si implementa `DescribeComoSeBusca` (o, como
transición hasta 0.24.0, si tiene un `comoSeBusca()` público y devuelve un texto) y, si no, un texto por
defecto; quitar la entrada del baseline de PHPStan que escondía el error.

## Diagnóstico

- `src/Filament/Privacidad/SolicitudResource.php:188` (verificado en este worktree):
  `->helperText(self::plugin()->buscador()->comoSeBusca())`, dentro de `Select::make('titular_id')` (186-195).
- `src/Filament/Privacidad/PanelArcopPlugin.php:160` — `buscador(): BuscaTitulares` devuelve
  `Muni\Shared\Privacidad\Contratos\BuscaTitulares`, cuyo contrato (laravel-muni-shared
  `src/Privacidad/Contratos/BuscaTitulares.php`) declara solo `buscar()` y `encontrar()`. El método venía
  de la interfaz original de este repo (commit `1e8d45d`) y se perdió al bajar el contrato a shared; el alias
  deprecado `src/Filament/Privacidad/Contratos/BuscaTitulares.php:15` es `interface BuscaTitulares extends ContratoDelModulo {}`
  y tampoco lo declara.
- Por qué la suite no lo ve: el único buscador de prueba, `tests/Fixtures/BuscadorDeVecinos.php:43`, agrega
  `comoSeBusca()` por su cuenta (implementa el alias deprecado, sin ninguna interfaz que lo declare). Un
  buscador que implemente solo el contrato da, al montar `CreateSolicitud`:
  `Error: Call to undefined method <Buscador>::comoSeBusca()` → 500 en `/arcop/solicitudes-arcop/create`.
- **Baseline de PHPStan: confirmado.** `phpstan-baseline.neon` tiene una sola entrada, la de este error:

  ```neon
  -
      message: '#^Call to an undefined method Muni\\Shared\\Privacidad\\Contratos\\BuscaTitulares\:\:comoSeBusca\(\)\.$#'
      identifier: method.notFound
      count: 1
      path: src/Filament/Privacidad/SolicitudResource.php
  ```

  y `phpstan.neon:2-9` la incluye (`- phpstan-baseline.neon`) con un comentario de 6 líneas que la justifica.
  PHPStan nivel 8 SÍ detecta el defecto y el baseline lo silencia. `phpstan.neon` analiza solo `src`.
- **Reproducido por el arquitecto (2026-11-29)**, sin tocar ningún repo: PHPStan nivel 8 sin baseline da
  `188  Call to an undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca().`, y un test
  desechable que monta `CreateSolicitud` con un buscador que implementa solo `BuscaTitulares` falla con
  `ViewException: Call to undefined method …::comoSeBusca()` (el `helperText` se evalúa al renderizar: en HTTP
  es un 500).
- Adoptantes que hoy implementan `comoSeBusca()` SIN interfaz (no existía): `discapacidad-graneros` y
  `seguridad-graneros` (`app/Privacidad/BuscadorDePersonas.php`). Para que NO pierdan su texto, el panel acepta
  además, como camino de **transición**, un buscador que tenga `comoSeBusca()` sin la interfaz. Ese camino se
  quita en la próxima menor (0.24.0). Ver «Cambio de diseño» al final. El scaffold lo cubre otra sesión (dev-66).
- **Hechos de PHP comprobados (PHP 8.4.28, `php -r`, 2026-11-29)** — llamando desde un método estático de OTRA
  clase, que es la situación de `SolicitudResource`:

  | `comoSeBusca()` del buscador | `method_exists` | `is_callable([$o, 'comoSeBusca'])` |
  |---|---|---|
  | público | true | true |
  | `protected` | **true** | false |
  | `private` | **true** | false |
  | no existe, pero la clase tiene `__call` | false | **true** |

  `method_exists` solo dejaría pasar un método protegido (`Error: Call to protected method …` → otro 500) e
  `is_callable` solo dejaría pasar la magia de `__call` (un Mockery o un decorador, que no «tienen» el método).
  El camino de transición usa `method_exists($o, 'comoSeBusca') && (new ReflectionMethod($o, 'comoSeBusca'))->isPublic()`,
  comprobado con `php -r` sobre las mismas clases: verdadero SOLO para el método público (falso para
  `protected`, `private`, protegido heredado y `__call`). Además `(new stdClass) instanceof No\Existe\Interfaz`
  da `false` sin cargar nada ni lanzar error: con shared < 1.27 (la interfaz no existe en el `vendor` del
  adoptante) el `instanceof` es falso y el sistema ve el camino de transición o el texto por defecto, no un 500.
- **Hechos de Filament comprobados en `vendor/` (filament/forms y filament/schemas `v5.12.2`, livewire `v4.4.10`,
  pest `v4.7.8`, pest-plugin-livewire `v4.1.0`, según `composer.lock`):**
  - `vendor/filament/forms/src/Components/Concerns/HasHelperText.php:15-32`: `helperText()` arma el schema
    «below content» con `Text::make($content)` y le pone `id="{id-del-campo}-helper-text"`; si el contenido es
    `blank()` (`null`, `''`, solo espacios) **no renderiza nada**: el campo queda sin ayuda. Por eso un texto en
    blanco también tiene que caer al texto por defecto.
  - `vendor/filament/forms/src/Components/Field.php:300-320` (`getDescriptionIds()`) incluye ese id, y
    `Select.php:2106-2120`, para un select **buscable** (no nativo, el caso de `titular_id`), lo publica en el
    atributo `data-select-accessibility` (JSON con `aria-describedby`) de un `<div class="fi-hidden">`; el JS
    lo copia al control. En un select nativo sale como atributo `aria-describedby` directo.
  - `vendor/filament/schemas/src/Components/Text.php:236`: el contenido se imprime con `e($content)`. Un texto
    con HTML del adoptante sale escapado; no hay XSS hoy, y este plan lo fija con un test.
  - Livewire: `Testable::html()` (`SupportTesting/Testable.php:131`), `assertSee($values, $escape = true)`
    busca en TODO el HTML del componente: no prueba que el texto sea la ayuda del selector de titular.
- Cómo consume este repo a shared: `composer.json` lo declara en **`require-dev`**
  (`"muni-graneros/laravel-muni-shared": "^1.16"`), igual que `filament/filament`: el paquete base son componentes
  Blade (`require` trae solo `php`, `illuminate/support` e `illuminate/view`) y el módulo ARCOP es opcional; hay
  adoptantes que no usan shared ni Filament 5 (personas-graneros, según el `CLAUDE.md` del repo). Por lo tanto
  **subir `require-dev` a `^1.27` no obliga a ningún adoptante**: solo fija contra qué se prueba este repo. El
  repositorio es `vcs` (`repositories.muni-shared`). `composer.lock` está en `.gitignore`; el de este worktree
  y `vendor/composer/installed.json` dicen shared `v1.26.0` (`ad8c0884757fd27b51312f0d002c97b3dd3b8011`, que es
  el commit del tag `v1.26.0` en el worktree de shared).
- Entre `v1.26.0` y el HEAD de shared (`git diff --stat v1.26.0..HEAD`) `src/` cambia solo en
  `Contratos/DescribeComoSeBusca.php` (nuevo, 23 líneas) y un párrafo de docblock en `Contratos/BuscaTitulares.php`.
  El autoload de shared es PSR-4 (`Muni\Shared\` → `src/`) más `src/helpers.php`; en este `vendor` no hay
  classmap de shared. Por eso se puede **cambiar el directorio del paquete en `vendor/` por el árbol de
  `v1.26.0`** y correr tests sin reinstalar nada (la «pata 1.26» de la Tarea 2).
- Para probar en local contra la shared 1.27 que aún no tiene tag se usa un archivo de composer **aparte y sin
  versionar** con un repositorio `path` hacia el worktree de shared (con `symlink: false`, copia), fijado a la
  versión `1.27.0`. Lo que se prueba queda atado a un commit real: se compara `vendor/…/src` byte a byte con
  `git archive HEAD` del worktree de shared y se anota el SHA. El commit final solo sube la restricción.
- Commits: el `CLAUDE.md` del repo no fija formato (solo pide `git commit --only -- <rutas>`). El historial
  mezcla prefijos y frases en español (`db86aba fix(arcop): …`, `c750fd1 feat(filament): FiltroDeFecha…`,
  `97251de docs: FiltroDeFecha y versión 0.23.0`); este plan sigue ese estilo, sin atribución a IA.
- Push/tag: el `CLAUDE.md` de este repo no los reserva a nadie; manda la regla global (solo si la tarea lo
  pide). Este plan **no** empuja, no mergea ni etiqueta. (shared, en cambio, los reserva a César.)
- El alias deprecado `src/Filament/Privacidad/Contratos/BuscaTitulares.php:15` es una interfaz vacía: no
  extiende `DescribeComoSeBusca` ni declara `comoSeBusca()`. Implementarlo no da el texto propio; el CHANGELOG
  lo dice así. No se le agrega la interfaz: rompería con error fatal a quien lo implementa sin el método.
- Escáneres (verificado con `command -v` y `--help`, 2026-11-29): `/usr/local/bin/red-team-fuzzer
  [--base BASE] [--todo] [--json] [--informe] [ruta]` y `/usr/local/bin/universal-pattern-detector [--base BASE]
  [--todo] [--json] [--with-semgrep] [--semgrep-rules SEMGREP_RULES] [--max-smells MAX_SMELLS] [--conveniencia]
  [ruta]`.
- Pint: `pint.json` preset `laravel` (pint `v1.32.3`); `composer.json` define `"lint": "pint --test"`. El índice
  y el árbol son compartidos con otras sesiones (`CLAUDE.md` del repo): Pint se corre SOLO sobre la lista
  explícita de archivos de la tarea, nunca con `--dirty`.
- `git status --short` de este worktree está vacío hoy; `.superpowers/` está excluido por `.git/info/exclude`.
- Herramientas del plan: `jq` (las expresiones de la Tarea 1 se corrieron contra este `composer.json`) y `php`.
  No se usa `python3` en línea: en la sesión del arquitecto el hook lo bloquea.
- **Qué validó el arquitecto de esta versión y qué no (2026-11-29).** Validado fuera del repo: `php -l` de los
  cuatro fixtures, del bloque de tests y del método; `bash -n` de todos los bloques; el script del contrato
  contra el worktree de shared (sale 0); `ayudaDelSelectorDeTitular()` contra un HTML modelado sobre el
  `vendor` de Filament (texto propio, sin ayuda, no anunciada, HTML escapado); los cuatro `sed` de mutación y
  sus `grep -q` sobre una copia del método; la tabla de PHP. **No se pudo ejecutar** (la cola de
  `carga-segura` estuvo saturada toda la sesión: 8 trabajos con cupo 4): Pest contra el HTML real del alta,
  PHPStan nivel 8 sobre el método nuevo y el `composer update` por repositorio `path` (este último viene tal
  cual de la versión anterior del plan). Por eso el helper tiene un margen acotado en la Tarea 2 y la Tarea 1
  dice qué hacer si composer no resuelve.

## Patrones de diseño (Refactoring Guru)

**No.** Es una comprobación de capacidad opcional (`instanceof` contra una interfaz de rol, más un
`method_exists` transitorio) con un texto por defecto: dos bifurcaciones y una validación en un método privado.
Strategy o Null Object agregarían clases para un único string; el texto por defecto es una constante, no un
comportamiento intercambiable.

## Estado inicial (antes de la Tarea 1)

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
git status --short > .superpowers/minimax/arcop-como-se-busca/status-inicial.txt
cat .superpowers/minimax/arcop-como-se-busca/status-inicial.txt   # se espera vacío
test ! -s .superpowers/minimax/arcop-como-se-busca/status-inicial.txt
# Prerrequisito: shared tiene la interfaz commiteada (los dos commits aprobados), su worktree limpio y el tag
# v1.26.0 a mano para la pata de compatibilidad.
git -C ../laravel-muni-shared-arcop merge-base --is-ancestor 8093b3b HEAD
git -C ../laravel-muni-shared-arcop merge-base --is-ancestor 12d193b HEAD
git -C ../laravel-muni-shared-arcop log --oneline -1 -- src/Privacidad/Contratos/DescribeComoSeBusca.php | grep .
test -z "$(git -C ../laravel-muni-shared-arcop status --short)"
test "$(git -C ../laravel-muni-shared-arcop rev-parse 'v1.26.0^{commit}')" = ad8c0884757fd27b51312f0d002c97b3dd3b8011
test -d vendor || ~/bin/carga-segura arcop-ui-install -- composer install --no-interaction --no-progress
```

Si alguna línea del prerrequisito de shared falla, NO seguir: reportar cuál.

## Tarea 1: probar contra shared 1.27 (restricción de `require-dev` + instalación local por path, sin versionar)

Archivos versionados: `composer.json` (solo la restricción de `require-dev`; shared NO pasa a `require`).
Archivos locales SIN versionar (se borran en la verificación final): `composer.arcop-local.json`,
`composer.arcop-local.lock`.

1. En `composer.json`, `require-dev`: `"muni-graneros/laravel-muni-shared": "^1.16"` → `"^1.27"`. Nada más
   cambia en ese archivo (ni `require`, ni `repositories`, ni otros paquetes).
2. Generar el composer local con el repositorio `path` PRIMERO (composer usa el primer repositorio canónico que
   tiene el paquete; si el `vcs` va primero, solo ve hasta 1.26.0):

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
jq --indent 4 '.repositories = ({"muni-shared-local": {type: "path", url: "../laravel-muni-shared-arcop", options: {symlink: false, versions: {"muni-graneros/laravel-muni-shared": "1.27.0"}}}} + .repositories)' composer.json > composer.arcop-local.json
jq -e '.repositories | keys_unsorted == ["muni-shared-local", "muni-shared"]' composer.arcop-local.json
cp composer.lock composer.arcop-local.lock
COMPOSER=composer.arcop-local.json ~/bin/carga-segura arcop-ui-shared127 -- composer update muni-graneros/laravel-muni-shared --no-interaction --no-progress
```

3. Script desechable que comprueba el CONTRATO que quedó en `vendor/` (no basta con que el archivo exista):

```bash
cat > /tmp/claude-arcop-contrato.php <<'PHP'
<?php

require 'vendor/autoload.php';

function falla(string $motivo): never
{
    fwrite(STDERR, "contrato de shared: $motivo\n");
    exit(1);
}

$nombre = 'Muni\\Shared\\Privacidad\\Contratos\\DescribeComoSeBusca';
interface_exists($nombre) || falla("no existe la interfaz $nombre");

$interfaz = new ReflectionClass($nombre);
$archivo = realpath('vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/DescribeComoSeBusca.php');
$interfaz->isInterface() || falla('no es una interfaz');
$interfaz->getFileName() === $archivo || falla('se cargó desde '.$interfaz->getFileName());
$interfaz->getInterfaceNames() === [] || falla('extiende otra interfaz: '.implode(', ', $interfaz->getInterfaceNames()));

$metodos = array_map(fn (ReflectionMethod $m): string => $m->getName(), $interfaz->getMethods());
$metodos === ['comoSeBusca'] || falla('métodos: '.implode(', ', $metodos));

$metodo = $interfaz->getMethod('comoSeBusca');
$metodo->getNumberOfParameters() === 0 || falla('comoSeBusca() recibe parámetros');
$retorno = $metodo->getReturnType();
($retorno instanceof ReflectionNamedType && $retorno->getName() === 'string' && ! $retorno->allowsNull())
    || falla('comoSeBusca() no devuelve string');

echo "Muni\\Shared\\Privacidad\\Contratos\\DescribeComoSeBusca::comoSeBusca(): string — ok\n";
PHP
```

Verificación y commit:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
P=.superpowers/minimax/arcop-como-se-busca
# 1. Namespace, método, parámetros y tipo de retorno de la interfaz instalada:
bash $S/verificar.sh arcop-como-se-busca 1 'php /tmp/claude-arcop-contrato.php'
# 2. Lo instalado es 1.27.0 y es, byte a byte, el src/ del commit real de shared (no un árbol sucio):
bash $S/verificar.sh arcop-como-se-busca 1 'test "$(jq -r ".packages[] | select(.name == \"muni-graneros/laravel-muni-shared\") | .version" vendor/composer/installed.json)" = "1.27.0"'
bash $S/verificar.sh arcop-como-se-busca 1 'rm -rf /tmp/claude-arcop-shared-head && mkdir /tmp/claude-arcop-shared-head && git -C ../laravel-muni-shared-arcop archive HEAD src | tar -x -C /tmp/claude-arcop-shared-head && diff -r /tmp/claude-arcop-shared-head/src vendor/muni-graneros/laravel-muni-shared/src; rc=$?; rm -rf /tmp/claude-arcop-shared-head; exit $rc'
# 3. La referencia Git real que se probó queda anotada (contiene los dos commits aprobados):
bash $S/verificar.sh arcop-como-se-busca 1 'git -C ../laravel-muni-shared-arcop merge-base --is-ancestor 8093b3b HEAD && git -C ../laravel-muni-shared-arcop merge-base --is-ancestor 12d193b HEAD && test -z "$(git -C ../laravel-muni-shared-arcop status --short)" && git -C ../laravel-muni-shared-arcop rev-parse HEAD > .superpowers/minimax/arcop-como-se-busca/shared-ref.txt && grep -E "^[0-9a-f]{40}$" .superpowers/minimax/arcop-como-se-busca/shared-ref.txt'
# 4. composer.json cambió SOLO la restricción de require-dev, y no lleva el repositorio path:
bash $S/verificar.sh arcop-como-se-busca 1 'test "$(git show HEAD:composer.json | jq -r ".\"require-dev\".\"muni-graneros/laravel-muni-shared\"")" = "^1.16" && test "$(jq -r ".\"require-dev\".\"muni-graneros/laravel-muni-shared\"" composer.json)" = "^1.27" && test "$(jq -r ".require | has(\"muni-graneros/laravel-muni-shared\")" composer.json)" = "false" && test "$(git show HEAD:composer.json | jq -S "del(.\"require-dev\".\"muni-graneros/laravel-muni-shared\")" | md5sum)" = "$(jq -S "del(.\"require-dev\".\"muni-graneros/laravel-muni-shared\")" composer.json | md5sum)"'
bash $S/verificar.sh arcop-como-se-busca 1 '! grep -q "\"path\"" composer.json'
rm -f /tmp/claude-arcop-contrato.php
git -c core.fsmonitor= commit -m "chore(deps): prueba contra laravel-muni-shared ^1.27 por la interfaz DescribeComoSeBusca

Es require-dev: no obliga a ningún adoptante. Probado contra laravel-muni-shared $(cat $P/shared-ref.txt)
(rama bugfix/claude-arcop-como-se-busca-20261129, todavía sin el tag v1.27.0)." --only -- composer.json
```

Si `composer update` no resuelve `1.27.0` desde el repositorio `path`, NO forzar nada (ni `--ignore-platform-reqs`
ni editar `vendor/` a mano): reportar la salida de composer.

## Tarea 2: el alta no da 500 sin `comoSeBusca()` y quita el baseline

Archivos:
- Crear `tests/Fixtures/BuscadorSinAyuda.php`
- Crear `tests/Fixtures/BuscadorConMetodoSinInterfaz.php` (el caso de discapacidad y seguridad hoy; el texto es
  configurable para probar `null`, vacío, espacios y un no-texto)
- Crear `tests/Fixtures/BuscadorConMetodoProtegido.php` (la comprobación de visibilidad)
- Crear `tests/Fixtures/BuscadorQueDescribe.php` (implementa `DescribeComoSeBusca`; texto configurable)
- Modificar `tests/PanelArcopTest.php` (agregar un helper y la sección nueva al FINAL del archivo; no tocar lo
  existente salvo los `use`)
- Modificar `src/Filament/Privacidad/SolicitudResource.php`
- Borrar `phpstan-baseline.neon`; modificar `phpstan.neon` (quitar el include y su comentario)

`tests/Fixtures/BuscadorDeVecinos.php` **no se toca**: es el buscador por defecto del panel de prueba y tiene
exactamente la forma de un adoptante de hoy (método sin interfaz). Dejarlo así permite correr la suite del
panel contra shared 1.26, donde `implements DescribeComoSeBusca` sería un error fatal al cargar la clase.

### 2.1 Tests (PRIMERO)

`tests/Fixtures/BuscadorSinAyuda.php`:

```php
<?php

namespace Muni\Ui\Tests\Fixtures;

use Illuminate\Database\Eloquent\Model;
use Muni\Shared\Privacidad\Contratos\BuscaTitulares;
use Muni\Shared\Privacidad\Contratos\TitularDeDatos;

/**
 * Un buscador que cumple el contrato del módulo AL PIE DE LA LETRA y nada más:
 * no dice cómo se busca. Con él el alta ARCOP daba 500, porque el panel llamaba
 * a `comoSeBusca()`, que el contrato nunca declaró.
 */
class BuscadorSinAyuda implements BuscaTitulares
{
    /** @return array<int|string, string> */
    public function buscar(string $termino): array
    {
        return (new BuscadorDeVecinos)->buscar($termino);
    }

    public function encontrar(int|string $clave): (Model&TitularDeDatos)|null
    {
        return Vecino::query()->whereKey($clave)->first();
    }
}
```

`tests/Fixtures/BuscadorConMetodoSinInterfaz.php`:

```php
<?php

namespace Muni\Ui\Tests\Fixtures;

/**
 * Como los buscadores de discapacidad y seguridad hoy: tienen `comoSeBusca()`
 * pero no implementan `DescribeComoSeBusca` (no existía). El panel respeta su
 * texto mientras dure la transición (se quita en muni-ui 0.24.0).
 *
 * Sin la interfaz nada garantiza el tipo de retorno: por eso el texto es
 * configurable y puede no ser un texto.
 */
class BuscadorConMetodoSinInterfaz extends BuscadorSinAyuda
{
    public function __construct(private readonly mixed $ayuda = 'Busca por RUT o por nombre, como en discapacidad.') {}

    public function comoSeBusca(): mixed
    {
        return $this->ayuda;
    }
}
```

`tests/Fixtures/BuscadorConMetodoProtegido.php`:

```php
<?php

namespace Muni\Ui\Tests\Fixtures;

/**
 * Tiene un `comoSeBusca()` que el panel NO puede llamar. `method_exists()` dice
 * que sí existe; invocarlo desde `SolicitudResource` es un `Error` (otro 500).
 */
class BuscadorConMetodoProtegido extends BuscadorSinAyuda
{
    protected function comoSeBusca(): string
    {
        return 'Este texto no se puede leer desde el panel.';
    }
}
```

`tests/Fixtures/BuscadorQueDescribe.php`:

```php
<?php

namespace Muni\Ui\Tests\Fixtures;

use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;

/**
 * El buscador que declara cómo se busca con la interfaz opcional de
 * laravel-muni-shared 1.27. Solo carga con shared ≥ 1.27.
 */
class BuscadorQueDescribe extends BuscadorSinAyuda implements DescribeComoSeBusca
{
    public function __construct(private readonly string $ayuda = 'Busca por número de padrón.') {}

    public function comoSeBusca(): string
    {
        return $this->ayuda;
    }
}
```

En `tests/PanelArcopTest.php`:

- Agregar, en orden alfabético junto a los demás `use` del archivo:
  `use Muni\Shared\Privacidad\Contratos\BuscaTitulares;`,
  `use Muni\Ui\Tests\Fixtures\BuscadorConMetodoProtegido;`,
  `use Muni\Ui\Tests\Fixtures\BuscadorConMetodoSinInterfaz;`,
  `use Muni\Ui\Tests\Fixtures\BuscadorQueDescribe;` y `use Muni\Ui\Tests\Fixtures\BuscadorSinAyuda;`.
  (Un `use` no carga la clase: el archivo sigue cargando con shared 1.26.)
- Agregar al FINAL del archivo:

```php
// ─── Cómo se busca al titular es opcional ────────────────────────────────────

/**
 * La ayuda que el formulario asocia al selector de titular, leída del HTML.
 *
 * `assertSee()` no alcanza: encuentra el texto en cualquier parte de la página.
 * Acá se busca el nodo `…titular_id-helper-text` que Filament pone bajo el
 * campo y se comprueba que el selector lo anuncie con `aria-describedby` (en un
 * select buscable viaja en el JSON de `data-select-accessibility`).
 *
 * @return array{texto: string, marcado: string, anunciada: bool}|null null si el campo no tiene ayuda
 */
function ayudaDelSelectorDeTitular(string $html): ?array
{
    $documento = new DOMDocument;
    $previo = libxml_use_internal_errors(true);
    $documento->loadHTML('<?xml encoding="UTF-8">'.$html);
    libxml_clear_errors();
    libxml_use_internal_errors($previo);

    $xpath = new DOMXPath($documento);
    $nodos = [];

    foreach ($xpath->query('//*[@id]') ?: [] as $nodo) {
        if ($nodo instanceof DOMElement && str_ends_with($nodo->getAttribute('id'), 'titular_id-helper-text')) {
            $nodos[] = $nodo;
        }
    }

    if ($nodos === []) {
        return null;
    }

    if (count($nodos) > 1) {
        throw new LogicException('Hay más de una ayuda para el selector de titular.');
    }

    $id = $nodos[0]->getAttribute('id');
    $descripciones = [];

    foreach ($xpath->query('//*[@aria-describedby]') ?: [] as $elemento) {
        if ($elemento instanceof DOMElement) {
            $descripciones[] = $elemento->getAttribute('aria-describedby');
        }
    }

    foreach ($xpath->query('//*[@data-select-accessibility]') ?: [] as $elemento) {
        if ($elemento instanceof DOMElement) {
            $atributos = json_decode($elemento->getAttribute('data-select-accessibility'), true);
            $descripciones[] = is_array($atributos) ? (string) ($atributos['aria-describedby'] ?? '') : '';
        }
    }

    $anunciada = false;

    foreach ($descripciones as $ids) {
        if (in_array($id, preg_split('/\s+/', trim($ids)) ?: [], true)) {
            $anunciada = true;
        }
    }

    return [
        'texto' => trim($nodos[0]->textContent),
        'marcado' => (string) $documento->saveHTML($nodos[0]),
        'anunciada' => $anunciada,
    ];
}

/** El alta ARCOP montada con el buscador que se le pase, y la ayuda de su selector de titular. */
function ayudaDelAltaCon(BuscaTitulares $buscador): ?array
{
    Filament::getPanel('arcop')->getPlugin('panel-arcop')->titulares($buscador);

    return ayudaDelSelectorDeTitular(livewire(CreateSolicitud::class)->assertOk()->html());
}

it('el alta abre con un buscador que solo cumple el contrato del módulo', function () {
    // El adoptante implementa BuscaTitulares tal como está publicado, sin
    // comoSeBusca(): antes esto era un 500 al abrir el formulario.
    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorSinAyuda);

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO)
        ->and($ayuda['anunciada'] ?? null)->toBeTrue();
});

it('el alta muestra cómo se busca cuando el buscador implementa DescribeComoSeBusca', function () {
    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorQueDescribe('Busca por número de padrón.'));

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe('Busca por número de padrón.')
        ->and($ayuda['anunciada'] ?? null)->toBeTrue();
});

it('un DescribeComoSeBusca que devuelve un texto en blanco cae al texto por defecto', function (string $ayuda) {
    // Filament no renderiza un helperText en blanco: el campo quedaría sin ayuda.
    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorQueDescribe($ayuda));

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO)
        ->and($ayuda['anunciada'] ?? null)->toBeTrue();
})->with([
    'vacío' => [''],
    'solo espacios' => ["  \n\t "],
]);

it('mientras dure la transición respeta el comoSeBusca de un buscador sin la interfaz', function () {
    // Discapacidad y seguridad tienen el método pero no DescribeComoSeBusca.
    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorConMetodoSinInterfaz);

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe('Busca por RUT o por nombre, como en discapacidad.')
        ->and($ayuda['anunciada'] ?? null)->toBeTrue();
});

it('un comoSeBusca sin la interfaz que no devuelve un texto útil cae al texto por defecto', function (mixed $ayuda) {
    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorConMetodoSinInterfaz($ayuda));

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO)
        ->and($ayuda['anunciada'] ?? null)->toBeTrue();
})->with([
    'null' => [null],
    'vacío' => [''],
    'solo espacios' => ['   '],
    'un número' => [123],
]);

it('un comoSeBusca protegido, que el panel no puede llamar, cae al texto por defecto', function () {
    // method_exists() dice que el método existe; llamarlo sería otro 500.
    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorConMetodoProtegido);

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO)
        ->and($ayuda['anunciada'] ?? null)->toBeTrue();
});

it('el texto del buscador se muestra como texto plano, nunca como HTML', function () {
    // El texto lo escribe el adoptante: si un día sale de configuración o de
    // una base de datos, no puede inyectar marcado en el panel.
    $texto = '<b>Busca</b> por RUT <script>alert(1)</script><img src=x onerror=alert(2)>';

    $this->actingAs($this->resolutora);

    $ayuda = ayudaDelAltaCon(new BuscadorQueDescribe($texto));

    expect($ayuda)->not->toBeNull()
        ->and($ayuda['texto'] ?? null)->toBe($texto)
        ->and($ayuda['anunciada'] ?? null)->toBeTrue()
        ->and($ayuda['marcado'] ?? '')->not->toContain('<b>')
        ->and($ayuda['marcado'] ?? '')->not->toContain('<script')
        ->and($ayuda['marcado'] ?? '')->not->toContain('<img')
        ->and($ayuda['marcado'] ?? '')->toContain('&lt;b&gt;Busca&lt;/b&gt;');

    livewire(CreateSolicitud::class)->assertDontSeeHtml('<script>alert(1)</script>');
});

it('con el buscador sin ayuda se puede recibir una solicitud de punta a punta', function () {
    Filament::getPanel('arcop')->getPlugin('panel-arcop')->titulares(new BuscadorSinAyuda);
    $vecina = vecino();

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->fillForm([
            'titular_id' => $vecina->id,
            'tipo' => TipoDeSolicitud::Acceso->value,
            'detalle' => 'Pide copia íntegra de sus datos.',
            'credencial' => (string) $vecina->padron,
            'solicitante' => Solicitante::Titular->value,
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    expect(Solicitud::where('titular_type', $vecina->getMorphClass())
        ->where('titular_id', $vecina->getKey())
        ->count())->toBe(1);
});
```

Son 8 `it` y 12 casos (2 + 4 por los datasets). Los helpers `ayudaDelSelectorDeTitular()` y `ayudaDelAltaCon()`
los usa solo este archivo (regla de `tests/Pest.php`: lo compartido entre archivos va a `tests/Helpers/`).

**Margen del constructor sobre el helper** (y solo sobre él): si al correr el rojo «implementa
DescribeComoSeBusca» o «mientras dure la transición» NO pasan con el código viejo porque el helper no encuentra
el nodo o el `aria-describedby` en el HTML real, el constructor ajusta SOLO la forma de localizarlos dentro de
`ayudaDelSelectorDeTitular()` (volcando `->html()` a `/tmp/claude-arcop-alta.html` para mirarlo y borrándolo
después), sin relajar lo que el helper garantiza: el texto se lee del nodo de ayuda del campo `titular_id` (no
de toda la página) y `anunciada` solo es `true` si el selector referencia ese id. Lo deja anotado en el reporte.

### 2.2 Rojo (comprobado por nombre) — tests y PHPStan

Primero borrar el baseline y su include (es parte del rojo: muestra que PHPStan ve el defecto):

- `rm phpstan-baseline.neon` (sin `git rm`: el índice es compartido; el commit `--only` registra el borrado).
- En `phpstan.neon`, borrar las líneas desde `    # UN error pre-existente, ajeno a esta tarea:` hasta
  `    - phpstan-baseline.neon` inclusive (el comentario de 6 líneas y el include). Queda:

```neon
includes:
    - vendor/larastan/larastan/extension.neon

parameters:
    level: 8
    ...
```

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
# Ya pasan con el código viejo (son las regresiones que protegen el texto propio y el escapado):
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-ya-pasan -- vendor/bin/pest --colors=never tests/PanelArcopTest.php --filter="implementa DescribeComoSeBusca|mientras dure la transición|como texto plano" 2>&1 | grep -E "Tests: +3 passed"'
# Fallan, cada uno por su motivo:
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-rojo -- vendor/bin/pest tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo|de punta a punta"'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-rojo-motivo -- vendor/bin/pest --colors=never tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo" 2>&1 | grep -qF "Call to undefined method Muni\Ui\Tests\Fixtures\BuscadorSinAyuda::comoSeBusca()"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-rojo-protegido -- vendor/bin/pest tests/PanelArcopTest.php --filter="comoSeBusca protegido"'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-rojo-protegido-motivo -- vendor/bin/pest --colors=never tests/PanelArcopTest.php --filter="comoSeBusca protegido" 2>&1 | grep -qF "Call to protected method Muni\Ui\Tests\Fixtures\BuscadorConMetodoProtegido::comoSeBusca()"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-rojo-en-blanco -- vendor/bin/pest tests/PanelArcopTest.php --filter="texto en blanco cae"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-rojo-no-texto -- vendor/bin/pest tests/PanelArcopTest.php --filter="no devuelve un texto útil"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-stan-rojo -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-stan-rojo-motivo -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G --error-format=raw 2>&1 | grep -qF "SolicitudResource.php:188:Call to an undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca()."'
```

Se espera: «solo cumple el contrato» y «de punta a punta» fallan con
`Call to undefined method Muni\Ui\Tests\Fixtures\BuscadorSinAyuda::comoSeBusca()`; «comoSeBusca protegido» con
`Call to protected method …BuscadorConMetodoProtegido::comoSeBusca()`; «texto en blanco» y «no devuelve un texto
útil» fallan (el campo queda sin ayuda, o un `TypeError`/la constante `AYUDA_DE_BUSQUEDA_POR_DEFECTO` aún no
existe); PHPStan sin baseline falla con
`Call to an undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca().`

### 2.3 Implementación mínima

En `src/Filament/Privacidad/SolicitudResource.php`:

1. `use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;` en orden alfabético, entre
   `use Muni\Shared\Privacidad\Contratos\BuscaTitulares;` (línea 32) y
   `use Muni\Shared\Privacidad\Contratos\PropagaSupresion;`.
2. Constante pública justo después de `class SolicitudResource extends Resource {`, antes de
   `protected static ?string $model`:

```php
    /**
     * La ayuda bajo el selector de titular cuando el buscador del adoptante no
     * dice por qué datos busca ({@see DescribeComoSeBusca} es opcional). No
     * nombra ningún campo: el panel no conoce el esquema del adoptante.
     */
    public const AYUDA_DE_BUSQUEDA_POR_DEFECTO = 'Escribe un dato del titular registrado en este sistema para buscarlo.';
```

3. Línea 188: `->helperText(self::plugin()->buscador()->comoSeBusca())` →
   `->helperText(self::comoSeBuscaTitular())`.
4. Método privado inmediatamente antes del docblock de `public static function buscarTitulares`:

```php
    /**
     * El texto de ayuda del selector de titular: el del buscador si lo declara,
     * y si no, el texto por defecto. `BuscaTitulares` no exige `comoSeBusca()` y
     * llamarlo a ciegas era un 500 en el alta con un buscador que cumplía el
     * contrato. Con laravel-muni-shared < 1.27 la interfaz no existe y el
     * `instanceof` da falso sin error.
     *
     * Un texto en blanco también cae al texto por defecto: Filament no
     * renderiza un `helperText` vacío y el campo quedaría sin ayuda. El texto
     * va a `helperText()` como string, así que Filament lo escapa.
     */
    private static function comoSeBuscaTitular(): string
    {
        $buscador = self::plugin()->buscador();
        $texto = null;

        if ($buscador instanceof DescribeComoSeBusca) {
            $texto = $buscador->comoSeBusca();
        } elseif (method_exists($buscador, 'comoSeBusca') && (new ReflectionMethod($buscador, 'comoSeBusca'))->isPublic()) {
            // TRANSICIÓN: se quita en la próxima menor (0.24.0). Los buscadores
            // escritos antes de DescribeComoSeBusca (discapacidad, seguridad) ya
            // tienen comoSeBusca() sin la interfaz; se respeta su texto mientras
            // agregan el `implements`. method_exists() solo no alcanza: también
            // es verdadero para un método protegido o privado, e invocarlo desde
            // acá sería otro 500. Sin la interfaz el tipo de retorno no está
            // garantizado, por eso el is_string de abajo.
            $texto = $buscador->comoSeBusca();
        }

        return is_string($texto) && trim($texto) !== '' ? $texto : self::AYUDA_DE_BUSQUEDA_POR_DEFECTO;
    }
```

5. `use ReflectionMethod;` en orden alfabético, entre
   `use Muni\Ui\Filament\Privacidad\SolicitudResource\Pages\ListSolicitudes;` y
   `use Symfony\Component\HttpFoundation\StreamedResponse;` (el archivo ya importa así las clases globales:
   `use Throwable;`).

Nada más cambia en el recurso. La visibilidad se comprueba con reflexión y no con `is_callable()` a propósito:
`method_exists()` ya estrecha el tipo de `$buscador` para PHPStan y un `is_callable()` sobre el mismo método,
antes o después, arriesga un «always true» de nivel 8 que no se pudo sondear; `ReflectionMethod::isPublic()`
no depende del ámbito de la llamada ni de `__call`. Si PHPStan nivel 8 marca algo en este método, se corrige
el código conservando las tres garantías (interfaz primero; transición solo con un método público real; texto
en blanco o no-texto → por defecto) — nunca con baseline, `ignoreErrors` ni `@phpstan-ignore`.

### 2.4 Verde y verificación de la tarea

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
ARCHIVOS="src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorSinAyuda.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorConMetodoProtegido.php tests/Fixtures/BuscadorQueDescribe.php tests/PanelArcopTest.php"
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-verde -- vendor/bin/pest tests/PanelArcopTest.php'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-verde-nuevos -- vendor/bin/pest --colors=never tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo|implementa DescribeComoSeBusca|texto en blanco cae|mientras dure la transición|no devuelve un texto útil|comoSeBusca protegido|como texto plano|de punta a punta" 2>&1 | grep -E "Tests: +12 passed"'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-como-se-busca 2 'test ! -e phpstan-baseline.neon && ! grep -q baseline phpstan.neon && ! grep -rq "ignoreErrors" phpstan.neon && ! grep -q "phpstan-ignore" src/Filament/Privacidad/SolicitudResource.php'
bash $S/verificar.sh arcop-como-se-busca 2 "vendor/bin/pint --test $ARCHIVOS"
bash $S/verificar.sh arcop-como-se-busca 2 'grep -n "TRANSICIÓN: se quita en la próxima menor (0.24.0)" src/Filament/Privacidad/SolicitudResource.php'
bash $S/verificar.sh arcop-como-se-busca 2 '! grep -n "buscador()->comoSeBusca()" src/Filament/Privacidad/SolicitudResource.php'
```

**Plan B de Pint:** si `pint --test` falla, el constructor PUEDE aplicar el formato que Pint propone, SOLO
sobre la lista de archivos de la tarea (nunca `--dirty` ni sin argumentos: el árbol es compartido):
`vendor/bin/pint $ARCHIVOS`, y vuelve a correr con `verificar.sh` el Pest de `tests/PanelArcopTest.php`, PHPStan
y `pint --test $ARCHIVOS`. Si Pint reescribe alguna de las líneas que usan los `sed` de abajo, el `grep -q`
que sigue a cada `sed` falla: en ese caso se adapta el patrón del `sed`, no el código.

Comprobar que cada test detecta la vuelta atrás (sin commitear ninguna reversión): se muta el recurso, se
corre el rojo y se restaura. Cada mutación se confirma con un `grep -q` antes de correr.

```bash
R=src/Filament/Privacidad/SolicitudResource.php
# 1. La línea vieja: vuelve el 500.
cp $R /tmp/claude-arcop-SolicitudResource.php
sed -i 's/->helperText(self::comoSeBuscaTitular())/->helperText(self::plugin()->buscador()->comoSeBusca())/' $R
grep -q 'helperText(self::plugin()->buscador()->comoSeBusca())' $R
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-revertido -- vendor/bin/pest tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo"'
cp /tmp/claude-arcop-SolicitudResource.php $R
# 2. Sin el camino de transición: el texto de discapacidad/seguridad se pierde.
sed -i "s/} elseif (method_exists(\$buscador, 'comoSeBusca') \&\& .*->isPublic()) {/} elseif (false) {/" $R
grep -q '} elseif (false) {' $R
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-sin-transicion -- vendor/bin/pest tests/PanelArcopTest.php --filter="mientras dure la transición"'
cp /tmp/claude-arcop-SolicitudResource.php $R
# 3. Sin la comprobación de visibilidad: el método protegido vuelve a dar 500.
sed -i "s/ \&\& (new ReflectionMethod(\$buscador, 'comoSeBusca'))->isPublic()//" $R
grep -q "} elseif (method_exists(\$buscador, 'comoSeBusca')) {" $R
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-sin-visibilidad -- vendor/bin/pest tests/PanelArcopTest.php --filter="comoSeBusca protegido"'
cp /tmp/claude-arcop-SolicitudResource.php $R
# 4. Sin el descarte del texto en blanco: el campo queda sin ayuda.
sed -i "s/return is_string(\$texto) \&\& trim(\$texto) !== '' ? /return is_string(\$texto) ? /" $R
grep -q 'return is_string($texto) ? $texto : self::AYUDA_DE_BUSQUEDA_POR_DEFECTO;' $R
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-sin-trim -- vendor/bin/pest tests/PanelArcopTest.php --filter="texto en blanco cae"'
cp /tmp/claude-arcop-SolicitudResource.php $R && rm /tmp/claude-arcop-SolicitudResource.php
bash $S/verificar.sh arcop-como-se-busca 2 "git diff --quiet -- $R; test \$? -eq 1 && grep -q 'isPublic()) {' $R && grep -q \"trim(\\\$texto) !== ''\" $R && grep -q 'helperText(self::comoSeBuscaTitular())' $R"
```

**Pata de compatibilidad con shared 1.26** (la interfaz `DescribeComoSeBusca` NO existe). Ronda 2, por el
bloqueo de las 21:43: el entorno no deja usar `mv` ni el borrado recursivo sobre `vendor/`. Por eso la pata se
hace EN SITIO y sin directorios temporales.

Entre `v1.26.0` y el HEAD de shared solo cambian dos archivos de `src/`: `BuscaTitulares.php` está modificado y
`DescribeComoSeBusca.php` es nuevo. El arquitecto lo verificó con
`git diff --stat v1.26.0..HEAD -- src composer.json`. Además, `vendor/composer/autoload_classmap.php` no tiene
clases de shared (usa psr-4).

El procedimiento:
1. Sobrescribir `src/` con el árbol del tag.
2. Borrar con `rm` simple (sin `-r` ni `-f`) ese único archivo nuevo.
3. Correr las pruebas.
4. Restaurar sobrescribiendo con el árbol de HEAD.

No se reinstala nada con composer y no se usa `mv` ni `rm -r`.

Los tests que usan `BuscadorQueDescribe` no entran en esta pata, porque su clase no puede cargar sin la interfaz.
Entran los 8 casos que puede vivir un adoptante con shared 1.26.

```bash
V=vendor/muni-graneros/laravel-muni-shared
# Precondición: vendor/ tiene el src/ del HEAD de shared. Si no, bloqueo.md y parar.
bash $S/verificar.sh arcop-como-se-busca 2 'for f in $(git -c core.fsmonitor= -C ../laravel-muni-shared-arcop ls-files src); do cmp -s ../laravel-muni-shared-arcop/$f vendor/muni-graneros/laravel-muni-shared/$f || { echo "DISTINTO $f"; exit 1; }; done'
# Bajar a 1.26:
git -c core.fsmonitor= -C ../laravel-muni-shared-arcop archive v1.26.0 src | tar -x -C $V
rm $V/src/Privacidad/Contratos/DescribeComoSeBusca.php
bash $S/verificar.sh arcop-como-se-busca 2 'test ! -e vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/DescribeComoSeBusca.php && test -f vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/BuscaTitulares.php && php -r "require \"vendor/autoload.php\"; exit(interface_exists(\"Muni\\\\Shared\\\\Privacidad\\\\Contratos\\\\DescribeComoSeBusca\") ? 1 : 0);"'
# Con shared 1.26: sin error, texto por defecto para quien no tiene el método y texto propio en la transición.
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-shared126 -- vendor/bin/pest --colors=never tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo|mientras dure la transición|no devuelve un texto útil|comoSeBusca protegido|de punta a punta" 2>&1 | grep -E "Tests: +8 passed"'
# Y el resto del panel (lo que ya existía, con BuscadorDeVecinos) sigue verde con 1.26:
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-shared126-resto -- vendor/bin/pest tests/PanelArcopTest.php --filter="lista las solicitudes|lo pone el adoptante|recibe una solicitud acreditando|sin permiso de recepción"'
# Restaurar el HEAD de shared SIEMPRE, aunque lo anterior haya fallado (vuelve a crear el archivo borrado):
git -c core.fsmonitor= -C ../laravel-muni-shared-arcop archive HEAD src | tar -x -C $V
bash $S/verificar.sh arcop-como-se-busca 2 'test -f vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/DescribeComoSeBusca.php && for f in $(git -c core.fsmonitor= -C ../laravel-muni-shared-arcop ls-files src); do cmp -s ../laravel-muni-shared-arcop/$f vendor/muni-graneros/laravel-muni-shared/$f || { echo "DISTINTO $f"; exit 1; }; done && test "$(find vendor/muni-graneros/laravel-muni-shared/src -type f | wc -l)" -eq "$(git -c core.fsmonitor= -C ../laravel-muni-shared-arcop ls-files src | wc -l)"'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-verde-final -- vendor/bin/pest tests/PanelArcopTest.php'
```

Si la pata 1.26 falla, primero se restaura `vendor/` con la línea `git archive HEAD src | tar -x` de «Restaurar»
y después se corrige. Si el entorno deniega también este bloque, se escribe `bloqueo.md` con el comando exacto
que fue denegado.

Commit (los archivos nuevos se registran primero con `git add` explícito: `commit --only` no acepta rutas que
git todavía no sigue; el borrado de `phpstan-baseline.neon` sí lo toma `--only` porque el archivo está seguido).
Antes, comprobar que el árbol no tiene NADA fuera de la tarea (ni lo que Pint pudiera haber tocado):

```bash
bash $S/verificar.sh arcop-como-se-busca 2 'test "$(git status --porcelain | cut -c4- | LC_ALL=C sort | tr "\n" " ")" = "composer.arcop-local.json composer.arcop-local.lock phpstan-baseline.neon phpstan.neon src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorConMetodoProtegido.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorQueDescribe.php tests/Fixtures/BuscadorSinAyuda.php tests/PanelArcopTest.php "'
git add -- tests/Fixtures/BuscadorSinAyuda.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorConMetodoProtegido.php tests/Fixtures/BuscadorQueDescribe.php
git -c core.fsmonitor= commit -m "fix(arcop): el alta ARCOP no da 500 con un buscador que no declara cómo se busca

SolicitudResource llamaba a comoSeBusca(), que el contrato BuscaTitulares de laravel-muni-shared nunca
declaró, y el baseline de PHPStan escondía el error. Ahora el texto sale del buscador si implementa
DescribeComoSeBusca (shared 1.27) o, como transición hasta 0.24.0, si tiene el método público sin la
interfaz; un método protegido, un texto en blanco o algo que no es texto caen al texto por defecto.
Probado también contra shared 1.26, donde la interfaz no existe. Se borra el baseline: era su única
entrada." --only -- src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorSinAyuda.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorConMetodoProtegido.php tests/Fixtures/BuscadorQueDescribe.php tests/PanelArcopTest.php phpstan.neon phpstan-baseline.neon
```

## Tarea 3: CHANGELOG y documentación

Archivos: `CHANGELOG.md`, `README.md`, `docs/INVENTORY.md`.

1. `CHANGELOG.md`, bajo `## [Sin publicar]` (dejar el encabezado):

```markdown
Se publicará como **0.23.1** (corrección). **No exige subir `muni-graneros/laravel-muni-shared`**: este paquete
la declara solo en `require-dev` y el panel funciona con la shared que ya tenga el sistema. Con shared
**1.27.0 o posterior** el buscador puede implementar la interfaz opcional `DescribeComoSeBusca`; con una
anterior no se rompe nada (se ve el texto del camino de transición o el texto por defecto). Nada que
republicar.

### Corregido

- El alta de solicitudes ARCOP daba **500** con un buscador de titulares que implementaba
  `Muni\Shared\Privacidad\Contratos\BuscaTitulares` tal como está publicado: el panel llamaba a `comoSeBusca()`,
  que el contrato no declara. Ahora la ayuda bajo el selector de titular sale del buscador si implementa
  la interfaz opcional `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` (laravel-muni-shared 1.27.0) y,
  si no, se muestra `SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO`.
- Un `comoSeBusca()` que devuelve un texto vacío o solo espacios ya no deja el selector sin ayuda: se muestra
  el texto por defecto. El texto se muestra siempre como texto plano (escapado), nunca como HTML.
- PHPStan ya no tiene baseline: su única entrada escondía este error.

### Obsoleto

- **Transición, se quita en la próxima menor (0.24.0):** un buscador que tiene un `comoSeBusca()` público pero
  NO implementa `DescribeComoSeBusca` (discapacidad y seguridad hoy) sigue mostrando su texto, siempre que el
  método devuelva un texto no vacío. Desde 0.24.0 solo cuenta la interfaz.

### Qué hacer al subir

- Si tu buscador ya tenía un método `comoSeBusca()` (discapacidad, seguridad), agrégale
  `implements DescribeComoSeBusca` después de subir shared a 1.27, antes de muni-ui 0.24.0; hasta entonces su
  texto se sigue viendo.
- El alias deprecado `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` sigue siendo una interfaz vacía:
  implementarlo NO declara la ayuda ni exige `comoSeBusca()`. Se saca en la próxima mayor.
```

2. `README.md`, en la lista «Lo que el sistema adoptante tiene que poner de su lado» (línea 443), reemplazar el
   punto 3 (`3. Un buscador que implemente `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares`.`) por:

```markdown
3. Un buscador que implemente `Muni\Shared\Privacidad\Contratos\BuscaTitulares`
   (el alias `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` está deprecado).
   Opcional: si además implementa `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca`
   (existe desde laravel-muni-shared 1.27; este paquete no obliga a subirla), su
   `comoSeBusca()` es la ayuda bajo el selector de titular, como texto plano; si no
   la implementa, o devuelve un texto vacío, el panel muestra un texto por defecto.
   (Hasta 0.24.0, un `comoSeBusca()` público sin la interfaz también se respeta,
   como transición.)
```

3. `docs/INVENTORY.md`, hallazgo 2 (línea 2108, la que empieza con `2. **\`SolicitudResource.php\` llama a un método`):
   agregar al final de ese párrafo la frase
   ` **Resuelto** en la rama bugfix/claude-arcop-como-se-busca-20261129: interfaz opcional \`DescribeComoSeBusca\` (laravel-muni-shared 1.27.0), \`method_exists\` de transición hasta 0.24.0, texto por defecto y baseline eliminado.`

Rojo antes de editar (uno por archivo), verificación después (una por archivo, cada una con sus propios
`grep -q` encadenados con `&&`) y commit:

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
# ANTES de editar:
bash $S/verificar.sh arcop-como-se-busca 3 --rojo 'sed -n "/## \[Sin publicar\]/,/## \[0.23.0\]/p" CHANGELOG.md | grep -qF "DescribeComoSeBusca"'
bash $S/verificar.sh arcop-como-se-busca 3 --rojo 'grep -qF "DescribeComoSeBusca" README.md'
bash $S/verificar.sh arcop-como-se-busca 3 --rojo 'grep -qF "DescribeComoSeBusca" docs/INVENTORY.md'
# DESPUÉS de editar:
bash $S/verificar.sh arcop-como-se-busca 3 'sed -n "/## \[Sin publicar\]/,/## \[0.23.0\]/p" CHANGELOG.md > /tmp/claude-arcop-ui-sinpub.txt; grep -qF "DescribeComoSeBusca" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "se quita en la próxima menor (0.24.0)" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "interfaz vacía" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "0.23.1" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "No exige subir" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "require-dev" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "texto plano" /tmp/claude-arcop-ui-sinpub.txt && ! grep -qF "Requiere \`muni-graneros/laravel-muni-shared\`" /tmp/claude-arcop-ui-sinpub.txt; rc=$?; rm -f /tmp/claude-arcop-ui-sinpub.txt; exit $rc'
bash $S/verificar.sh arcop-como-se-busca 3 'grep -qF "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" README.md && grep -qF "como transición" README.md && grep -qF "no obliga a subirla" README.md && ! grep -qF "3. Un buscador que implemente \`Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares\`." README.md'
bash $S/verificar.sh arcop-como-se-busca 3 'grep -qF "**Resuelto** en la rama bugfix/claude-arcop-como-se-busca-20261129" docs/INVENTORY.md && grep -qF "DescribeComoSeBusca" docs/INVENTORY.md'
git -c core.fsmonitor= commit -m "docs(arcop): DescribeComoSeBusca en el README, el inventario y el CHANGELOG (0.23.1)" --only -- CHANGELOG.md README.md docs/INVENTORY.md
```

## Verificación final

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
B=89602e9c73e0108dd05663a3a4054f1773034802
# Los escáneres existen y aceptan --base (verificado por el arquitecto; se repite por si cambiaron):
bash $S/verificar.sh arcop-como-se-busca final 'command -v red-team-fuzzer && red-team-fuzzer --help | grep -qF -- "--base" && command -v universal-pattern-detector && universal-pattern-detector --help | grep -qF -- "--base" && universal-pattern-detector --help | grep -qF -- "--with-semgrep"'
# vendor/ quedó en shared 1.27 (la pata 1.26 se restauró):
bash $S/verificar.sh arcop-como-se-busca final 'test -f vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/DescribeComoSeBusca.php'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-ui-pest -- vendor/bin/pest'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-ui-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-como-se-busca final 'vendor/bin/pint --test'
bash $S/verificar.sh arcop-como-se-busca final "~/bin/carga-segura arcop-ui-rtf -- red-team-fuzzer --base $B ."
bash $S/verificar.sh arcop-como-se-busca final "~/bin/carga-segura arcop-ui-upd -- universal-pattern-detector --with-semgrep --base $B ."
# Sin baseline ni path repo en lo commiteado; shared sigue en require-dev:
bash $S/verificar.sh arcop-como-se-busca final "test ! -e phpstan-baseline.neon && ! git show HEAD:composer.json | grep -q '\"path\"' && git show HEAD:composer.json | grep -F '\"muni-graneros/laravel-muni-shared\": \"^1.27\"' && test \"\$(git show HEAD:composer.json | jq -r '.require | has(\"muni-graneros/laravel-muni-shared\")')\" = false"
# El diff toca solo lo previsto:
bash $S/verificar.sh arcop-como-se-busca final "test \"\$(git diff --name-only $B..HEAD | LC_ALL=C sort | tr '\n' ' ')\" = 'CHANGELOG.md README.md composer.json docs/INVENTORY.md phpstan-baseline.neon phpstan.neon src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorConMetodoProtegido.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorQueDescribe.php tests/Fixtures/BuscadorSinAyuda.php tests/PanelArcopTest.php '"
# Borrar los archivos locales de la instalación por path y comparar el estado con el inicial:
rm -f composer.arcop-local.json composer.arcop-local.lock
bash $S/verificar.sh arcop-como-se-busca final 'git status --short > .superpowers/minimax/arcop-como-se-busca/status-final.txt; diff .superpowers/minimax/arcop-como-se-busca/status-inicial.txt .superpowers/minimax/arcop-como-se-busca/status-final.txt'
```

Si `vendor/bin/pint --test` (repo entero) marca archivos AJENOS a esta tarea, no se formatean: se reporta la
lista y se deja constancia de que `pint --test` sobre los archivos de la tarea pasa.

Nota para quien publique: `composer.json` (`require-dev`) pide `^1.27`, que solo resuelve desde el `vcs` cuando
César empuje el tag `v1.27.0` de laravel-muni-shared. Hasta entonces, un `composer install` limpio de esta rama
falla al resolver; la rama de muni-ui se integra DESPUÉS del tag de shared. Lo que este plan probó es el commit
anotado en `.superpowers/minimax/arcop-como-se-busca/shared-ref.txt` con la versión `1.27.0` fijada a mano en
un repositorio `path`: **no es el tag**. Tras el tag, antes de integrar: `composer update
muni-graneros/laravel-muni-shared` (sin `COMPOSER=`), comprobar que
`vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/DescribeComoSeBusca.php` es idéntico al de
ese commit y volver a correr `vendor/bin/pest tests/PanelArcopTest.php` y PHPStan. `vendor/` de este worktree
queda con shared 1.27 instalada por path y el `composer.lock` local (sin versionar) sigue diciendo 1.26.0.

## Fuera de alcance

- Push, PR, tag `v0.23.1`, rama `release/0.23.1` y merge: no son parte de esta tarea (el `CLAUDE.md` de este
  repo no los reserva; los decide César y shared va primero).
- Mover `muni-graneros/laravel-muni-shared` a `require` (o agregarla a `suggest`): cambiaría las dependencias
  de TODOS los adoptantes, incluidos los que no usan el módulo ARCOP; no es una corrección de parche.
- `hefesto-scaffold` / scaffold municipal (lo hace la sesión dev-66) y los sistemas adoptantes
  (`discapacidad-graneros`, `seguridad-graneros`: agregar `implements DescribeComoSeBusca` es tarea de cada uno).
- `PanelArcopPlugin` (no gana API pública nueva), el alias deprecado `Contratos/BuscaTitulares.php`, el fixture
  `tests/Fixtures/BuscadorDeVecinos.php` (pasa a la interfaz cuando se quite la transición) y la página
  `AcreditarEdadArcop` de seguridad.
- Quitar el camino de transición `method_exists` (se hace en 0.24.0, otra tarea).
- Una matriz de CI con dos versiones de shared: el CI de este repo está deshabilitado por diseño; la pata 1.26
  es local y está en la Tarea 2.
- Cualquier otro hallazgo de `docs/INVENTORY.md`, el CI, `~/.claude` y el arnés de la skill.

## Cambio de diseño (decisión del arquitecto, 2026-11-29)

La primera versión de este plan usaba SOLO `instanceof DescribeComoSeBusca`; con eso discapacidad-graneros y
seguridad-graneros (que tienen `comoSeBusca()` sin la interfaz) habrían perdido su texto en silencio. Decisión,
que se mantiene: el texto se toma si el buscador implementa `DescribeComoSeBusca` **o**, como transición, si
`method_exists($buscador, 'comoSeBusca')` y el resultado `is_string`; si no, la constante por defecto. El
segundo camino está comentado como transición en el código y anotado en el CHANGELOG como «se quita en la
próxima menor (0.24.0)». Tras la crítica de Codex la decisión no cambia, se endurece: el `method_exists` va
acompañado de `ReflectionMethod::isPublic()` (un método protegido no se llama) y el `is_string` de `trim(...) !== ''` (un texto
en blanco no deja el campo sin ayuda), y ese descarte vale también para el camino de la interfaz. PHPStan
nivel 8 sin baseline sigue siendo obligatorio.

## Respuesta a la crítica

Crítica de Codex a este plan (`critica-plan.md`, 2026-11-29T19:31:59-03:00, ocho objeciones; el archivo las trae
dos veces, son las mismas). La versión criticada quedó en `plan.v2-antes-de-critica-codex.md`, que conserva
además la respuesta a la ronda anterior (la crítica del plan hermano de shared).

1. **Verificación de shared insuficiente / versión simulada — ACEPTADA en lo verificable, RECHAZADA en un
   punto.** Aceptado: la Tarea 1 ya no se conforma con que el archivo exista. Un script con reflexión comprueba
   el namespace, que es una interfaz, que su único método es `comoSeBusca()`, sin parámetros y con retorno
   `string` no nulo, y que se cargó desde `vendor/`; `diff -r` compara `vendor/…/src` con `git archive HEAD` del
   worktree de shared (commit real, no árbol sucio); se exige que HEAD contenga `8093b3b` y `12d193b` y se anota
   el SHA en `shared-ref.txt` y en el mensaje del commit. Rechazado: «no aceptar una versión local simulada».
   El tag `v1.27.0` no existe y solo César lo pone (shared le reserva push y tag); esperar al tag bloquearía la
   corrección de un 500. La versión `1.27.0` del repositorio `path` es el único modo de resolver `^1.27` hoy;
   queda declarado como tal y la nota de publicación exige repetir la comprobación contra el tag real.
2. **`method_exists()` y los métodos protegidos — ACEPTADA.** Comprobado con `php -r` (tabla del Diagnóstico):
   `method_exists` es verdadero para `protected`/`private`. Se conserva el `method_exists` (decisión de diseño) y
   se le suma la segunda corrección que propone la crítica, la reflexión pública:
   `method_exists($buscador, 'comoSeBusca') && (new ReflectionMethod($buscador, 'comoSeBusca'))->isPublic()`.
   No se usa `is_callable`: depende del ámbito, es verdadero con `__call` y junto a `method_exists` arriesga un
   «always true» de PHPStan. Fixture `BuscadorConMetodoProtegido`, test que exige el texto por defecto, rojo
   comprobado por el mensaje `Call to protected method …` y mutación que quita la comprobación.
3. **Cadena vacía o solo espacios — ACEPTADA.** Confirmado en `HasHelperText.php:19-21` (`blank()` → no
   renderiza nada). La salida se valida con `is_string($texto) && trim($texto) !== ''` (equivale a
   `filled(trim())` sin depender del helper de Laravel) en los DOS caminos, interfaz y transición. Tests con
   datasets (`''`, espacios; y `null`, `''`, espacios, `123` en la transición) y mutación que quita el `trim`.
4. **`assertSee()` no prueba que sea el helper del selector — ACEPTADA.** Todos los tests nuevos leen la ayuda
   con `ayudaDelSelectorDeTitular()`: el nodo `…titular_id-helper-text` del HTML y la referencia a su id en el
   `aria-describedby` del selector (en este select buscable, dentro de `data-select-accessibility`,
   `Select.php:2106-2120`). Vale para el texto propio y para el texto por defecto. El helper se escribió contra
   el código de Filament 5.12.2 del `vendor`; si el HTML real difiere, el constructor tiene margen acotado para
   ajustar cómo localiza el nodo, no lo que garantiza.
5. **Compatibilidad con shared 1.26 sin probar — ACEPTADA.** «Pata de compatibilidad» en la Tarea 2: se cambia
   el paquete de `vendor/` por el árbol del tag `v1.26.0` (sin la interfaz), se corren 8 casos del panel
   (contrato a secas → texto por defecto y sin error; transición; protegido; no-texto; alta de punta a punta)
   más una muestra de los tests que ya existían, y se restaura 1.27 comprobando el `diff -r`. Para que eso sea
   posible `BuscadorDeVecinos` ya no se toca (con `implements DescribeComoSeBusca` no cargaría en 1.26) y la
   interfaz se prueba con un fixture aparte, `BuscadorQueDescribe`. Rechazada solo la forma «matriz de CI»: el
   CI de este paquete está deshabilitado por diseño.
6. **`^1.27` en `require-dev` no obliga a los adoptantes — ACEPTADA, por la segunda opción.** Se mantiene
   `require-dev` (el módulo ARCOP es opcional, igual que Filament; pasar shared a `require` cambiaría las
   dependencias de todos los adoptantes en un parche) y se corrige la documentación: el CHANGELOG dice «No exige
   subir `muni-graneros/laravel-muni-shared`», el README «este paquete no obliga a subirla», el mensaje del
   commit de la Tarea 1 pasa de «exige» a «prueba contra», y la verificación comprueba que shared NO está en
   `require` y que el CHANGELOG no dice «Requiere».
7. **`pint --dirty` puede tocar cambios ajenos — ACEPTADA.** Plan B: `vendor/bin/pint $ARCHIVOS` (la lista de
   la tarea). Antes del commit de la Tarea 2 se compara `git status --porcelain` con la lista exacta de rutas
   esperadas; la verificación final ya comparaba `git diff --name-only` y el estado inicial/final. El `pint
   --test` del repo entero de la verificación final es de solo lectura; si marca archivos ajenos se reportan,
   no se formatean.
8. **Falta una regresión contra XSS — ACEPTADA.** Test «el texto del buscador se muestra como texto plano,
   nunca como HTML»: un `comoSeBusca()` con `<b>`, `<script>` e `<img onerror>`; se exige que el texto del nodo
   de ayuda sea la cadena literal, que su marcado no tenga esas etiquetas y sí la versión escapada, y
   `assertDontSeeHtml`. Pasa ya con el código viejo (Filament escapa en `Text.php:236`): es una regresión, no un
   arreglo, y así lo dice el paso de rojo. El CHANGELOG y el README dicen «texto plano».

> Crítica del plan (29-nov): codex con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
