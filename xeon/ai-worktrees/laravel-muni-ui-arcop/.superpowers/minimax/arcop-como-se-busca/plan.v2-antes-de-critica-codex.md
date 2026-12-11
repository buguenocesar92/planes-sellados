# Plan: arcop-como-se-busca (laravel-muni-ui)

Repo: `~/ai-worktrees/laravel-muni-ui-arcop` (rama `bugfix/claude-arcop-como-se-busca-20261129`, desde
`origin/develop` = `89602e9c73e0108dd05663a3a4054f1773034802`, versión publicada actual `v0.23.0`).
Entidad: muni. Paquete público, CI deshabilitado por diseño: **la verificación es local**.

**Depende de** `~/ai-worktrees/laravel-muni-shared-arcop` (plan hermano
`.superpowers/minimax/arcop-como-se-busca/plan.md` de ese worktree): la interfaz
`Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` tiene que estar commiteada ahí antes de la Tarea 1.

Objetivo: que el alta de solicitudes ARCOP no dé 500 con un buscador de titulares que cumple al pie de la letra
el contrato publicado `BuscaTitulares`; usar el texto del buscador si implementa `DescribeComoSeBusca` (o, como
transición hasta 0.24.0, si tiene `comoSeBusca()` y devuelve un string) y, si no, un texto por defecto; quitar la entrada del baseline de PHPStan que escondía el error.

## Diagnóstico

- `src/Filament/Privacidad/SolicitudResource.php:188` (en `origin/develop`; en el checkout principal, más viejo,
  es la 172):
  `->helperText(self::plugin()->buscador()->comoSeBusca())`.
- `src/Filament/Privacidad/PanelArcopPlugin.php:160` — `buscador(): BuscaTitulares` devuelve
  `Muni\Shared\Privacidad\Contratos\BuscaTitulares`, cuyo contrato (laravel-muni-shared
  `src/Privacidad/Contratos/BuscaTitulares.php:30-47`) declara solo `buscar()` y `encontrar()`. El método venía
  de la interfaz original de este repo (commit `1e8d45d`) y se perdió al bajar el contrato a shared; el alias
  deprecado `src/Filament/Privacidad/Contratos/BuscaTitulares.php:15` es `interface BuscaTitulares extends ContratoDelModulo {}`
  y tampoco lo declara.
- Por qué la suite no lo ve: el único buscador de prueba, `tests/Fixtures/BuscadorDeVecinos.php:43`, agrega
  `comoSeBusca()` por su cuenta. Un buscador que implemente solo el contrato da, al montar `CreateSolicitud`:
  `Error: Call to undefined method <Buscador>::comoSeBusca()` → 500 en `/arcop/solicitudes-arcop/create`.
- **Baseline de PHPStan: confirmado.** `phpstan-baseline.neon` (en `origin/develop` y en el checkout
  principal) tiene una sola entrada, la de este error:

  ```neon
  -
      message: '#^Call to an undefined method Muni\\Shared\\Privacidad\\Contratos\\BuscaTitulares\:\:comoSeBusca\(\)\.$#'
      identifier: method.notFound
      count: 1
      path: src/Filament/Privacidad/SolicitudResource.php
  ```

  y `phpstan.neon:2-9` la incluye (`- phpstan-baseline.neon`) con un comentario que la justifica. Es decir, PHPStan
  nivel 8 SÍ detecta el defecto y el baseline lo silencia.
- **Reproducido por el arquitecto (2026-11-29)**, sin tocar ningún repo:
  - PHPStan nivel 8 sin baseline sobre el `SolicitudResource.php` de este worktree (vendor del checkout
    principal, shared v1.16.0):
    ```
    188    Call to an undefined method
           Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca().
           🪪  method.notFound
    [ERROR] Found 1 error
    ```
  - Test desechable (fuera del repo) que monta `CreateSolicitud` con un buscador anónimo que implementa solo
    `BuscaTitulares`:
    ```
    FAILED … ViewException
    Call to undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares@anonymous::comoSeBusca()
    (View: …/storage/framework/views/….blade.php)
    at src/Filament/Privacidad/SolicitudResource.php:172
    ```
    El `Error` llega envuelto en `ViewException` (el `helperText` se evalúa al renderizar): en HTTP es un 500.
- Adoptantes que hoy implementan `comoSeBusca()` SIN interfaz (no existía): `discapacidad-graneros` y
  `seguridad-graneros` (`app/Privacidad/BuscadorDePersonas.php`). Para que NO pierdan su texto, el panel acepta
  además, como camino de **transición**, un buscador que tenga `comoSeBusca()` sin la interfaz
  (`method_exists`), con `is_string` sobre el resultado (PHPStan lo tipa como `mixed`). Ese camino se quita en
  la próxima menor (0.24.0). Ver «Cambio de diseño» al final. El scaffold lo cubre otra sesión (dev-66).
- Cómo consume este repo a shared: `composer.json` `require-dev` `"muni-graneros/laravel-muni-shared": "^1.16"`
  por un repositorio `vcs` (`repositories.muni-shared`, `https://github.com/muni-graneros/laravel-muni-shared.git`).
  `composer.lock` está en `.gitignore`. La versión 1.27.0 de shared aún no existe en el remoto (la etiqueta
  César), así que para probar en local se usa un archivo de composer **aparte y sin versionar** con un
  repositorio `path` hacia el worktree de shared; el commit final solo sube la restricción a `^1.27`.
- `instanceof` contra una interfaz que no existe en el `vendor` del adoptante (shared < 1.27) devuelve `false` sin
  cargar nada ni lanzar error en PHP: un sistema que actualice muni-ui sin actualizar shared ve el texto por
  defecto, no un 500.
- Commits: el `CLAUDE.md` de `origin/develop` no fija formato (solo pide `git commit --only -- <rutas>`). El
  historial mezcla prefijos y frases en español (`db86aba fix(arcop): el alta ARCOP vuelve a exigir el permiso
  de recepción con Filament 5.11`, `c750fd1 feat(filament): FiltroDeFecha…`, `97251de docs: FiltroDeFecha y
  versión 0.23.0`); este plan sigue los tres más recientes, con prefijo y descripción en español, sin atribución
  a IA.
- Push/tag: el `CLAUDE.md` de `origin/develop` de este repo no los reserva a nadie; manda la regla global (solo
  si la tarea lo pide). Este plan **no** empuja, no mergea ni etiqueta. (shared, en cambio, los reserva a César.)
- El alias deprecado `src/Filament/Privacidad/Contratos/BuscaTitulares.php:15` es una interfaz vacía: no
  extiende `DescribeComoSeBusca` ni declara `comoSeBusca()`. Implementarlo no da el texto propio; el CHANGELOG
  lo dice así. No se le agrega la interfaz: rompería con error fatal a quien lo implementa sin el método.
- Escáneres (verificado con `command -v` y `--help`, 2026-11-29): `/usr/local/bin/red-team-fuzzer
  [--base BASE] [--todo] [--json] [--informe] [ruta]` y `/usr/local/bin/universal-pattern-detector [--base BASE]
  [--todo] [--json] [--with-semgrep] [--semgrep-rules SEMGREP_RULES] [--max-smells MAX_SMELLS] [--conveniencia]
  [ruta]`.
- Pint: `pint.json` preset `laravel`; `composer.json` define `"lint": "pint --test"`. Plan B:
  `vendor/bin/pint --dirty`.

## Patrones de diseño (Refactoring Guru)

**No.** Es una comprobación de capacidad opcional (`instanceof` contra una interfaz de rol, más un
`method_exists` transitorio) con un texto por defecto: dos bifurcaciones en un método privado. Strategy o Null Object agregarían clases para un único
string; el texto por defecto es una constante, no un comportamiento intercambiable.

## Estado inicial (antes de la Tarea 1)

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
git status --short > .superpowers/minimax/arcop-como-se-busca/status-inicial.txt
cat .superpowers/minimax/arcop-como-se-busca/status-inicial.txt   # se espera vacío
# Prerrequisito: shared ya tiene la interfaz commiteada y su worktree limpio.
git -C ../laravel-muni-shared-arcop log --oneline -1 -- src/Privacidad/Contratos/DescribeComoSeBusca.php | grep .
test -z "$(git -C ../laravel-muni-shared-arcop status --short)"
test -d vendor || ~/bin/carga-segura arcop-ui-install -- composer install --no-interaction --no-progress
```

Si el prerrequisito de shared falla, NO seguir: reportar que falta construir el plan de shared.

## Tarea 1: consumir shared 1.27 (restricción en composer.json + instalación local por path, sin versionar)

Archivos versionados: `composer.json` (solo la restricción). Archivos locales SIN versionar (se borran en la
verificación final): `composer.arcop-local.json`, `composer.arcop-local.lock`.

1. En `composer.json`, `require-dev`: `"muni-graneros/laravel-muni-shared": "^1.16"` → `"^1.27"`. Nada más
   cambia en ese archivo (ni `repositories`, ni otros paquetes).
2. Generar el composer local con el repositorio `path` PRIMERO (composer usa el primer repositorio canónico que
   tiene el paquete; si el `vcs` va primero, solo ve hasta 1.26.0):

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
python3 - <<'PY'
import json
d = json.load(open('composer.json'))
local = {
    "muni-shared-local": {
        "type": "path",
        "url": "../laravel-muni-shared-arcop",
        "options": {"symlink": False, "versions": {"muni-graneros/laravel-muni-shared": "1.27.0"}},
    }
}
local.update(d.get("repositories", {}))
d["repositories"] = local
json.dump(d, open('composer.arcop-local.json', 'w'), indent=4, ensure_ascii=False)
PY
cp composer.lock composer.arcop-local.lock
COMPOSER=composer.arcop-local.json ~/bin/carga-segura arcop-ui-shared127 -- composer update muni-graneros/laravel-muni-shared --no-interaction --no-progress
```

Verificación y commit:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-como-se-busca 1 'test -f vendor/muni-graneros/laravel-muni-shared/src/Privacidad/Contratos/DescribeComoSeBusca.php && COMPOSER=composer.arcop-local.json composer show muni-graneros/laravel-muni-shared | grep -E "^versions : \* 1\.27\.0"'
bash $S/verificar.sh arcop-como-se-busca 1 'git show HEAD:composer.json > /tmp/claude-arcop-composer-antes.json && python3 -c "
import json
a = json.load(open(\"/tmp/claude-arcop-composer-antes.json\")); b = json.load(open(\"composer.json\"))
assert a[\"require-dev\"][\"muni-graneros/laravel-muni-shared\"] == \"^1.16\", a[\"require-dev\"]
assert b[\"require-dev\"][\"muni-graneros/laravel-muni-shared\"] == \"^1.27\", b[\"require-dev\"]
a[\"require-dev\"][\"muni-graneros/laravel-muni-shared\"] = \"^1.27\"
assert a == b, \"composer.json cambió más que la restricción de shared\"
print(\"composer.json: solo ^1.16 -> ^1.27\")
"; rc=$?; rm -f /tmp/claude-arcop-composer-antes.json; exit $rc'
bash $S/verificar.sh arcop-como-se-busca 1 '! grep -q "\"path\"" composer.json'
git -c core.fsmonitor= commit -m "chore(deps): exige laravel-muni-shared ^1.27 por la interfaz DescribeComoSeBusca" --only -- composer.json
```

## Tarea 2: el alta no da 500 sin `comoSeBusca()` y quita el baseline

Archivos:
- Crear `tests/Fixtures/BuscadorSinAyuda.php`
- Crear `tests/Fixtures/BuscadorConMetodoSinInterfaz.php` (el caso de discapacidad y seguridad hoy)
- Crear `tests/Fixtures/BuscadorConAyudaQueNoEsTexto.php` (el `is_string` del camino de transición)
- Modificar `tests/Fixtures/BuscadorDeVecinos.php` (agregar `DescribeComoSeBusca` al `implements`)
- Modificar `tests/PanelArcopTest.php` (agregar la sección nueva al FINAL del archivo; no tocar lo existente)
- Modificar `src/Filament/Privacidad/SolicitudResource.php`
- Borrar `phpstan-baseline.neon`; modificar `phpstan.neon` (quitar el include y su comentario)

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
 */
class BuscadorConMetodoSinInterfaz extends BuscadorSinAyuda
{
    public function comoSeBusca(): string
    {
        return 'Busca por RUT o por nombre, como en discapacidad.';
    }
}
```

`tests/Fixtures/BuscadorConAyudaQueNoEsTexto.php`:

```php
<?php

namespace Muni\Ui\Tests\Fixtures;

/**
 * Un `comoSeBusca()` sin la interfaz que no devuelve texto: el panel no puede
 * confiar en su tipo y tiene que caer al texto por defecto.
 */
class BuscadorConAyudaQueNoEsTexto extends BuscadorSinAyuda
{
    public function comoSeBusca(): ?string
    {
        return null;
    }
}
```

`tests/Fixtures/BuscadorDeVecinos.php`: agregar `use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;` y
cambiar `class BuscadorDeVecinos implements BuscaTitulares` por
`class BuscadorDeVecinos implements BuscaTitulares, DescribeComoSeBusca`. El método `comoSeBusca()` ya existe:
no cambia.

Al final de `tests/PanelArcopTest.php` (agregar `use Muni\Ui\Tests\Fixtures\BuscadorConAyudaQueNoEsTexto;`,
`use Muni\Ui\Tests\Fixtures\BuscadorConMetodoSinInterfaz;` y `use Muni\Ui\Tests\Fixtures\BuscadorSinAyuda;` en
orden alfabético junto a los demás `use` del archivo):

```php
// ─── Cómo se busca al titular es opcional ────────────────────────────────────

it('el alta abre con un buscador que solo cumple el contrato del módulo', function () {
    // El adoptante implementa BuscaTitulares tal como está publicado, sin
    // comoSeBusca(): antes esto era un 500 al abrir el formulario.
    Filament::getPanel('arcop')->getPlugin('panel-arcop')->titulares(new BuscadorSinAyuda);

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->assertOk()
        ->assertSee(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO);
});

it('el alta muestra cómo se busca cuando el buscador lo declara', function () {
    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->assertOk()
        ->assertSee('Busca por número de padrón o por nombre.')
        ->assertDontSee(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO);
});

it('mientras dure la transición respeta el comoSeBusca de un buscador sin la interfaz', function () {
    // Discapacidad y seguridad tienen el método pero no DescribeComoSeBusca.
    Filament::getPanel('arcop')->getPlugin('panel-arcop')->titulares(new BuscadorConMetodoSinInterfaz);

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->assertOk()
        ->assertSee('Busca por RUT o por nombre, como en discapacidad.')
        ->assertDontSee(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO);
});

it('un comoSeBusca sin la interfaz que no devuelve texto cae al texto por defecto', function () {
    Filament::getPanel('arcop')->getPlugin('panel-arcop')->titulares(new BuscadorConAyudaQueNoEsTexto);

    $this->actingAs($this->resolutora);

    livewire(CreateSolicitud::class)
        ->assertOk()
        ->assertSee(SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO);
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
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-rojo -- vendor/bin/pest tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo|de punta a punta"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-rojo-no-texto -- vendor/bin/pest tests/PanelArcopTest.php --filter="que no devuelve texto"'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-rojo-motivo -- vendor/bin/pest --colors=never tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo" 2>&1 | grep -qF "Call to undefined method Muni\Ui\Tests\Fixtures\BuscadorSinAyuda::comoSeBusca()"'
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-stan-rojo -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-stan-rojo-motivo -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G --error-format=raw 2>&1 | grep -qF "SolicitudResource.php:188:Call to an undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca()."'
```

Se espera: los dos tests filtrados fallan con `Call to undefined method Muni\Ui\Tests\Fixtures\BuscadorSinAyuda::comoSeBusca()`;
«que no devuelve texto» falla (la constante `AYUDA_DE_BUSQUEDA_POR_DEFECTO` aún no existe);
los tests «cuando el buscador lo declara» y «mientras dure la transición» pasan ya (son las regresiones que
protegen el texto propio del adoptante: el código viejo llama al método a ciegas);
PHPStan sin baseline falla con `Call to an undefined method Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca().`

### 2.3 Implementación mínima

En `src/Filament/Privacidad/SolicitudResource.php`:

1. `use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;` en orden alfabético junto a
   `use Muni\Shared\Privacidad\Contratos\BuscaTitulares;`.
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
     */
    private static function comoSeBuscaTitular(): string
    {
        $buscador = self::plugin()->buscador();

        if ($buscador instanceof DescribeComoSeBusca) {
            return $buscador->comoSeBusca();
        }

        // TRANSICIÓN: se quita en la próxima menor (0.24.0). Los buscadores
        // escritos antes de DescribeComoSeBusca (discapacidad, seguridad) ya
        // tienen comoSeBusca() sin la interfaz; se respeta su texto mientras
        // agregan el `implements`. Sin la interfaz el tipo de retorno no está
        // garantizado, por eso el is_string.
        if (method_exists($buscador, 'comoSeBusca')) {
            $texto = $buscador->comoSeBusca();

            if (is_string($texto)) {
                return $texto;
            }
        }

        return self::AYUDA_DE_BUSQUEDA_POR_DEFECTO;
    }
```

Nada más cambia en el recurso. Si PHPStan nivel 8 marca algo en este método, se corrige el código (nunca con
baseline, `ignoreErrors` ni `@phpstan-ignore`).

### 2.4 Verde y verificación de la tarea

```bash
cd ~/ai-worktrees/laravel-muni-ui-arcop
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-verde -- vendor/bin/pest tests/PanelArcopTest.php'
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-como-se-busca 2 'test ! -e phpstan-baseline.neon && ! grep -q baseline phpstan.neon && ! grep -rq "ignoreErrors" phpstan.neon'
bash $S/verificar.sh arcop-como-se-busca 2 'vendor/bin/pint --test src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorSinAyuda.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorConAyudaQueNoEsTexto.php tests/Fixtures/BuscadorDeVecinos.php tests/PanelArcopTest.php'
bash $S/verificar.sh arcop-como-se-busca 2 'grep -n "TRANSICIÓN: se quita en la próxima menor (0.24.0)" src/Filament/Privacidad/SolicitudResource.php'
bash $S/verificar.sh arcop-como-se-busca 2 '! grep -n "buscador()->comoSeBusca()" src/Filament/Privacidad/SolicitudResource.php'
```

Comprobar que el test detecta la vuelta atrás (sin commitear la reversión): restaurar temporalmente la línea
vieja, correr el rojo, y volver al arreglo.

```bash
cp src/Filament/Privacidad/SolicitudResource.php /tmp/claude-arcop-SolicitudResource.php
sed -i 's/->helperText(self::comoSeBuscaTitular())/->helperText(self::plugin()->buscador()->comoSeBusca())/' src/Filament/Privacidad/SolicitudResource.php
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-revertido -- vendor/bin/pest tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo"'
cp /tmp/claude-arcop-SolicitudResource.php src/Filament/Privacidad/SolicitudResource.php && rm /tmp/claude-arcop-SolicitudResource.php
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-verde2 -- vendor/bin/pest tests/PanelArcopTest.php --filter="solo cumple el contrato del módulo"'
# El camino de transición también está cubierto: sin él, el texto de discapacidad/seguridad se pierde.
cp src/Filament/Privacidad/SolicitudResource.php /tmp/claude-arcop-SolicitudResource.php
sed -i "s/if (method_exists(\$buscador, 'comoSeBusca')) {/if (false) {/" src/Filament/Privacidad/SolicitudResource.php
grep -q "if (false) {" src/Filament/Privacidad/SolicitudResource.php
bash $S/verificar.sh arcop-como-se-busca 2 --rojo '~/bin/carga-segura arcop-ui-sin-transicion -- vendor/bin/pest tests/PanelArcopTest.php --filter="mientras dure la transición"'
cp /tmp/claude-arcop-SolicitudResource.php src/Filament/Privacidad/SolicitudResource.php && rm /tmp/claude-arcop-SolicitudResource.php
bash $S/verificar.sh arcop-como-se-busca 2 '~/bin/carga-segura arcop-ui-verde3 -- vendor/bin/pest tests/PanelArcopTest.php'
```

**Plan B de Pint:** si `pint --test` falla, el constructor PUEDE aplicar el formato que Pint propone, sin
cambiar nada más: `vendor/bin/pint --dirty`, y vuelve a correr con `verificar.sh` el Pest de
`tests/PanelArcopTest.php`, PHPStan y `pint --test` antes de commitear.

Commit (los archivos nuevos se registran primero con `git add` explícito: `commit --only` no acepta rutas que
git todavía no sigue; el borrado de `phpstan-baseline.neon` sí lo toma `--only` porque el archivo está seguido):

```bash
git add -- tests/Fixtures/BuscadorSinAyuda.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorConAyudaQueNoEsTexto.php
git -c core.fsmonitor= commit -m "fix(arcop): el alta ARCOP no da 500 con un buscador que no declara cómo se busca

SolicitudResource llamaba a comoSeBusca(), que el contrato BuscaTitulares de laravel-muni-shared nunca
declaró, y el baseline de PHPStan escondía el error. Ahora el texto sale del buscador si implementa
DescribeComoSeBusca (shared 1.27) o, como transición hasta 0.24.0, si tiene el método sin la interfaz y
devuelve texto; si no, se muestra uno por defecto. Se borra el baseline: era su única entrada." --only -- src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorSinAyuda.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorConAyudaQueNoEsTexto.php tests/Fixtures/BuscadorDeVecinos.php tests/PanelArcopTest.php phpstan.neon phpstan-baseline.neon
```

## Tarea 3: CHANGELOG y documentación

Archivos: `CHANGELOG.md`, `README.md`, `docs/INVENTORY.md`.

1. `CHANGELOG.md`, bajo `## [Sin publicar]` (dejar el encabezado):

```markdown
Se publicará como **0.23.1** (corrección). Requiere `muni-graneros/laravel-muni-shared` **1.27.0** publicado
para que el buscador del sistema pueda declarar su texto; con una shared anterior no se rompe nada (se ve el
texto por defecto). Nada que republicar.

### Corregido

- El alta de solicitudes ARCOP daba **500** con un buscador de titulares que implementaba
  `Muni\Shared\Privacidad\Contratos\BuscaTitulares` tal como está publicado: el panel llamaba a `comoSeBusca()`,
  que el contrato no declara. Ahora la ayuda bajo el selector de titular sale del buscador si implementa
  la interfaz opcional `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` (laravel-muni-shared 1.27.0) y,
  si no, se muestra `SolicitudResource::AYUDA_DE_BUSQUEDA_POR_DEFECTO`.
- PHPStan ya no tiene baseline: su única entrada escondía este error.

### Obsoleto

- **Transición, se quita en la próxima menor (0.24.0):** un buscador que tiene `comoSeBusca()` pero NO
  implementa `DescribeComoSeBusca` (discapacidad y seguridad hoy) sigue mostrando su texto, siempre que el
  método devuelva un string. Desde 0.24.0 solo cuenta la interfaz.

### Qué hacer al subir

- Si tu buscador ya tenía un método `comoSeBusca()` (discapacidad, seguridad), agrégale
  `implements DescribeComoSeBusca` después de subir shared a 1.27, antes de muni-ui 0.24.0; hasta entonces su
  texto se sigue viendo.
- El alias deprecado `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` sigue siendo una interfaz vacía:
  implementarlo NO declara la ayuda ni exige `comoSeBusca()`. Se saca en la próxima mayor.
```

2. `README.md`, en la lista «Lo que el sistema adoptante tiene que poner de su lado», reemplazar el punto 3
   (`3. Un buscador que implemente `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares`.`) por:

```markdown
3. Un buscador que implemente `Muni\Shared\Privacidad\Contratos\BuscaTitulares`
   (el alias `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` está deprecado).
   Opcional: si además implementa `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca`
   (laravel-muni-shared ≥ 1.27), su `comoSeBusca()` es la ayuda bajo el selector de
   titular; si no, el panel muestra un texto por defecto. (Hasta 0.24.0, un
   `comoSeBusca()` sin la interfaz también se respeta, como transición.)
```

3. `docs/INVENTORY.md`, hallazgo 2 (la línea que empieza con `2. **\`SolicitudResource.php\` llama a un método`):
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
bash $S/verificar.sh arcop-como-se-busca 3 'sed -n "/## \[Sin publicar\]/,/## \[0.23.0\]/p" CHANGELOG.md > /tmp/claude-arcop-ui-sinpub.txt; grep -qF "DescribeComoSeBusca" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "se quita en la próxima menor (0.24.0)" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "interfaz vacía" /tmp/claude-arcop-ui-sinpub.txt && grep -qF "0.23.1" /tmp/claude-arcop-ui-sinpub.txt; rc=$?; rm -f /tmp/claude-arcop-ui-sinpub.txt; exit $rc'
bash $S/verificar.sh arcop-como-se-busca 3 'grep -qF "Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca" README.md && grep -qF "como transición" README.md && ! grep -qF "3. Un buscador que implemente \`Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares\`." README.md'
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
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-ui-pest -- vendor/bin/pest'
bash $S/verificar.sh arcop-como-se-busca final '~/bin/carga-segura arcop-ui-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=2G'
bash $S/verificar.sh arcop-como-se-busca final 'vendor/bin/pint --test'
bash $S/verificar.sh arcop-como-se-busca final "~/bin/carga-segura arcop-ui-rtf -- red-team-fuzzer --base $B ."
bash $S/verificar.sh arcop-como-se-busca final "~/bin/carga-segura arcop-ui-upd -- universal-pattern-detector --with-semgrep --base $B ."
# Sin baseline ni path repo en lo commiteado:
bash $S/verificar.sh arcop-como-se-busca final "test ! -e phpstan-baseline.neon && ! git show HEAD:composer.json | grep -q '\"path\"' && git show HEAD:composer.json | grep -F '\"muni-graneros/laravel-muni-shared\": \"^1.27\"'"
# El diff toca solo lo previsto:
bash $S/verificar.sh arcop-como-se-busca final "test \"\$(git diff --name-only $B..HEAD | sort | tr '\n' ' ')\" = 'CHANGELOG.md README.md composer.json docs/INVENTORY.md phpstan-baseline.neon phpstan.neon src/Filament/Privacidad/SolicitudResource.php tests/Fixtures/BuscadorConAyudaQueNoEsTexto.php tests/Fixtures/BuscadorConMetodoSinInterfaz.php tests/Fixtures/BuscadorDeVecinos.php tests/Fixtures/BuscadorSinAyuda.php tests/PanelArcopTest.php '"
# Borrar los archivos locales de la instalación por path y comparar el estado con el inicial:
rm -f composer.arcop-local.json composer.arcop-local.lock
bash $S/verificar.sh arcop-como-se-busca final 'git status --short > .superpowers/minimax/arcop-como-se-busca/status-final.txt; diff .superpowers/minimax/arcop-como-se-busca/status-inicial.txt .superpowers/minimax/arcop-como-se-busca/status-final.txt'
```

Nota para quien publique: `composer.json` exige `^1.27`, que solo resuelve desde el `vcs` cuando César empuje
el tag `v1.27.0` de laravel-muni-shared. Hasta entonces, un `composer install` limpio de esta rama falla al
resolver; la rama de muni-ui se integra DESPUÉS del tag de shared.

## Fuera de alcance

- Push, PR, tag `v0.23.1`, rama `release/0.23.1` y merge: no son parte de esta tarea (el `CLAUDE.md` de
  `origin/develop` no los reserva; los decide César y shared va primero).
- `hefesto-scaffold` / scaffold municipal (lo hace la sesión dev-66) y los sistemas adoptantes
  (`discapacidad-graneros`, `seguridad-graneros`: agregar `implements DescribeComoSeBusca` es tarea de cada uno).
- `PanelArcopPlugin` (no gana API pública nueva), el alias deprecado `Contratos/BuscaTitulares.php` y la
  página `AcreditarEdadArcop` de seguridad.
- Quitar el camino de transición `method_exists` (se hace en 0.24.0, otra tarea).
- Cualquier otro hallazgo de `docs/INVENTORY.md`, el CI, `~/.claude` y el arnés de la skill.

## Cambio de diseño (decisión del arquitecto, 2026-11-29)

La primera versión de este plan usaba SOLO `instanceof DescribeComoSeBusca`; con eso discapacidad-graneros y
seguridad-graneros (que tienen `comoSeBusca()` sin la interfaz) habrían perdido su texto en silencio. Decisión:
el texto se toma si el buscador implementa `DescribeComoSeBusca` **o** si `method_exists($buscador, 'comoSeBusca')`
y el resultado `is_string`; si no, la constante por defecto. El segundo camino es de transición: comentado como
tal en el código y anotado en el CHANGELOG como «se quita en la próxima menor (0.24.0)». Tests nuevos:
«mientras dure la transición…» (buscador con el método sin la interfaz muestra SU texto, con comprobación de
vuelta atrás) y «…que no devuelve texto…» (el `is_string`). PHPStan nivel 8 sin baseline sigue siendo obligatorio.

## Respuesta a la crítica

La crítica (`laravel-muni-shared-arcop/.superpowers/minimax/arcop-como-se-busca/critica-plan.md`) es del plan
hermano; el coordinador pidió aplicar aquí las que corresponden:

1. **`git add` de archivos nuevos:** antes del commit de la Tarea 2 se registran los tres fixtures nuevos con
   `git add --` explícito (las Tareas 1 y 3 solo modifican archivos ya seguidos).
2. **Rojo por mensaje exacto:** Pest busca `Call to undefined method Muni\Ui\Tests\Fixtures\BuscadorSinAyuda::comoSeBusca()`
   y PHPStan, con `--error-format=raw` (sin cortes de tabla), `SolicitudResource.php:188:Call to an undefined
   method Muni\Shared\Privacidad\Contratos\BuscaTitulares::comoSeBusca().`.
3. **Una verificación por archivo de documentación:** CHANGELOG, README e INVENTORY tienen cada uno su rojo
   previo y su verificación con `grep -q` encadenados por `&&`.
4. **CHANGELOG veraz sobre el alias:** «Qué hacer al subir» dice que el alias deprecado es una interfaz vacía
   que no declara la ayuda; el Diagnóstico explica por qué no se le agrega la interfaz.
5. **Estilo de commits:** se quitó la cita a un «§5» y a un «§6» (eran del `CLAUDE.md` del checkout
   principal, no del de `origin/develop`); el estilo sale del historial real (`db86aba`, `c750fd1`, `97251de`).
6. **Fuente del push/tag:** en este repo el `CLAUDE.md` de `origin/develop` no los reserva; en shared sí
   («Cómo se publica» punto 3 y «Qué NO hacer aquí»). Corregido en Diagnóstico y Fuera de alcance.
7. **Escáneres:** `command -v` y `--help` corridos; opciones reales en el Diagnóstico, y la verificación final
   las vuelve a comprobar antes de usarlas.
8. **Plan B de Pint:** `vendor/bin/pint --dirty` y se repiten Pest, PHPStan y `pint --test` antes de commitear.
9. **Número de adoptantes:** este plan no da cifras; nombra los dos sistemas afectados (discapacidad y
   seguridad).

PLAN_LISTO
