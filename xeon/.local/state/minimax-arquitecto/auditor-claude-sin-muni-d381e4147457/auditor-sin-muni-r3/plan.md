# Plan: auditor-sin-muni-r3 (CI de hefesto-arcop-open-gen-auditor sin paquete municipal ni Xeon)

Repo: `Hefesto-spa/hefesto-arcop-open-gen-auditor` (entidad Hefesto). Zona SENSIBLE: paquete del panel ARCOP
(Ley 21.719). Este plan NO cambia ningún comportamiento del panel: solo la declaración de la dependencia, un
fixture de pruebas, la documentación de instalación y el workflow de CI.

Worktree: `~/ai-worktrees/auditor-claude-sin-muni`, rama `bugfix/claude-sin-muni-r2`, creada desde
`origin/bugfix/claude-sin-muni` (700233f, PR borrador #4: 3 commits sobre `origin/develop` 5a592b7).

## Datos de cliente: no

## Diagnóstico

- `develop` (= `main`) está rojo desde el 23-nov: su `composer.json` pide `muni-graneros/laravel-muni-shared`,
  paquete municipal al que Hefesto no tiene ni debe tener acceso. El PR #4 (esta base) ya migró el código a
  `hefesto/laravel-shared` (`Hefesto\Shared\...`), pero su CI cae en `composer install`.
- `composer.json:45`: `"url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git"` → «Repository not
  found». El repo se transfirió a `Hefesto-spa/hefesto-laravel-shared` (privado, tags `v0.1.0` y `v0.2.0`).
- `composer.json:9`: `"hefesto/laravel-shared": "^0.1"`. Existe `v0.1.0`, pero los paquetes hermanos ya
  fusionados (`hefesto-laravel-arcop-panel`, `hefesto-laravel-mfa`) piden `^0.2`; con `^0.1` un adoptante que
  instale este paquete junto a ellos no resuelve (en 0.x el caret no cruza la menor). Se verificó con
  `gh api repos/Hefesto-spa/hefesto-laravel-shared/git/trees/v0.2.0?recursive=1` que las 29 clases
  `Hefesto\Shared\...` que usan `src/` y `tests/` existen en `v0.2.0` (también en `v0.1.0`). Versión elegida:
  **`^0.2`** (resuelve a `v0.2.0`).
- **`v0.2.0` rompe a quien implementa `BuscaTitulares`**: agrega `comoSeBusca(): string` al contrato
  (`vendor/hefesto/laravel-shared/src/Privacidad/Contratos/BuscaTitulares.php`; CHANGELOG de shared 0.2.0,
  sección «Añadido»). `src/` no implementa el contrato (solo lo consume: `RecepcionController.php:76,208`,
  `ArcopPanelServiceProvider.php:29-30`) y no llama a `comoSeBusca`, pero el fixture
  `tests/Fixtures/BuscadorDeVecinos.php:10` sí lo implementa y con `v0.2.0` Pest muere con fatal al cargarlo
  (ver la sección de línea base al final). Se probó en una copia descartable: agregando solo ese método al
  fixture, Pest queda en 86 pasadas y 1 omitida. Los adoptantes también tienen que agregarlo: va en README y
  CHANGELOG. Se descartó quedarse en `^0.1`: no convive con los hermanos en `^0.2`, y `v0.2.0` además vuelve
  obligatoria la trazabilidad (`spatie/laravel-activitylog` pasa a dependencia dura).
- Patrón de la organización (`hefesto-laravel-arcop-panel`, `-mfa`, `-acceso`): repositorio
  `{"type":"vcs","url":"https://github.com/Hefesto-spa/hefesto-laravel-shared.git","no-api":true,"canonical":false}`
  y `COMPOSER_AUTH` con `secrets.HEFESTO_READ_TOKEN`. `HEFESTO_READ_TOKEN` es secreto **de la organización** y
  está visible para este repo (`gh api repos/Hefesto-spa/hefesto-arcop-open-gen-auditor/actions/organization-secrets`
  lista `COMPOSER_GH_TOKEN` y `HEFESTO_READ_TOKEN`; el repo no tiene secretos propios). No hay que crear nada.
- **Desvío deliberado del patrón: sin `"canonical": false`.** `hefesto/laravel-shared` no está en Packagist
  (`https://repo.packagist.org/p2/hefesto/laravel-shared.json` → 404) y el vendor `hefesto` no está reclamado ahí.
  Con `canonical: false` Composer también busca el paquete en Packagist y, si alguien publica un
  `hefesto/laravel-shared` 0.2.x más alto, lo prefiere (dependency confusion), en el CI y en el adoptante que
  copia el README. Con el valor por defecto (`canonical: true`) el repo vcs es la única fuente del paquete. Los
  hermanos que usan `canonical: false` quedan como aviso para César, fuera de este plan.
- **Dependabot.** `.github/dependabot.yml` abre PR de `composer` y `github-actions` contra `develop`. Los runs
  que dispara Dependabot solo reciben secretos de Dependabot: si `HEFESTO_READ_TOKEN` no existe como secreto
  de Dependabot (de la organización o del repo), su `composer install` cae y «CI listo» también. Antes el
  `runs-on` los mandaba al Xeon. No se pudo comprobar: `gh api orgs/Hefesto-spa/dependabot/secrets` y
  `repos/.../dependabot/secrets` responden 403 (falta `admin:org`/admin del repo). Queda como pendiente de
  César (ver `## Fuera de alcance`); no cambia este plan.
- `README.md:30-31`: el ejemplo de instalación que copia el adoptante apunta a `github.com/buguenocesar92/...`
  (este paquete y shared). Depende de la redirección de GitHub, que se pierde si el nombre se recrea.
  `README.md:17` documenta `hefesto/laravel-shared` `^0.1`.
- `.github/workflows/ci.yml:11`: `runs-on` condicional con `vars.RUNNER_CI`/`self-hosted`/`xeon-ci`. El Xeon se
  va (directiva del 4-dic): debe ser `ubuntu-24.04` fijo. Además: `uses:` por tag móvil (`@v4`, `@v2`), sin
  `permissions` de nivel superior, `checkout` sin `persist-credentials: false` y sin el job agregador «CI listo»
  que exige el ruleset de la organización.
- **composer.lock**: `.gitignore:18` lo excluye (paquete/library, «Exclusiones originales del paquete»). No se
  versiona y no hay nada que regenerar en el repo. El arquitecto instaló `vendor/` (ignorado por `.gitignore:2`)
  con el `composer.json` corregido de la Tarea 1 en un directorio aparte y lo movió al worktree:
  `hefesto/laravel-shared` quedó en `v0.2.0`; `symfony/yaml` y `symfony/process` están en `vendor/` como
  transitivas de `orchestra/testbench` (igual que en los repos hermanos, que no las declaran). El constructor NO
  necesita red.

## Patrones de diseño (Refactoring Guru)

No se propone ningún patrón. El cambio es de configuración (manifiesto de Composer, README y YAML de CI), un
método de un fixture y dos tests de política; no hay jerarquía de clases, variación de comportamiento ni
acoplamiento probado que justifique un patrón. Introducir uno sería *patternitis*.

## Tarea 1: la dependencia de shared apunta a Hefesto-spa con una versión real

Archivos (solo estos):
- `tests/RepositoriosEnLaOrganizacionTest.php` (nuevo, escrito primero)
- `tests/Fixtures/BuscadorDeVecinos.php`
- `composer.json`
- `README.md`
- `CHANGELOG.md`

Cambios exactos:
- `composer.json`: `require."hefesto/laravel-shared"` = `"^0.2"`; en `repositories."hefesto-shared"` solo cambia
  la `url` a `"https://github.com/Hefesto-spa/hefesto-laravel-shared.git"` (queda
  `{"type": "vcs", "url": "https://github.com/Hefesto-spa/hefesto-laravel-shared.git", "no-api": true}`, sin
  `canonical`: ver Diagnóstico). Nada más cambia en el archivo (mismo indentado de 4 espacios).
- `tests/Fixtures/BuscadorDeVecinos.php`: insertar una línea en blanco y este método entre la línea 27 (`}` de
  `encontrar()`) y la 28 (`}` de la clase). Sangría exacta: 4 espacios delante de `public function` y de las
  llaves, 8 delante del `return`, como `encontrar()` en las líneas 24-27. Nada más cambia en el fixture (el
  fixture busca por `nombre` y `documento`, líneas 14-16):

```php
    public function comoSeBusca(): string
    {
        return 'Nombre o documento del vecino.';
    }
```

- `README.md:30-31`: `buguenocesar92/hefesto-arcop-open-gen-auditor.git` →
  `Hefesto-spa/hefesto-arcop-open-gen-auditor.git` y `buguenocesar92/hefesto-laravel-shared.git` →
  `Hefesto-spa/hefesto-laravel-shared.git` (sin agregar `canonical`). `README.md:17`:
  `` **`hefesto/laravel-shared` `^0.1`** `` → `` **`hefesto/laravel-shared` `^0.2`** ``.
- `README.md`, sección «Lo que hay que enchufar», punto 2: insertar el párrafo siguiente (texto literal; las únicas
  barras invertidas son las dos del namespace de Spatie) después del párrafo «Si falta alguno…»
  (`README.md:116-117`): queda la línea en blanco 118, el párrafo nuevo y otra línea en blanco antes de
  `**3. Los tres permisos**`. No se toca el párrafo «Si falta alguno…»:

```markdown
Con `hefesto/laravel-shared` ^0.2, `BuscaTitulares` exige también `comoSeBusca(): string`: el texto de ayuda del buscador (cómo escribir lo que se busca). No puede ser vacío. Shared 0.2 trae además `spatie/laravel-activitylog` como dependencia obligatoria: publicar y correr su migración con `php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"` y `php artisan migrate`.
```

- `CHANGELOG.md`: insertar esta línea (texto literal, sin barras invertidas salvo las dos del namespace de Spatie)
  justo después de `CHANGELOG.md:12` (la viñeta existente que empieza con «- El paquete deja», bajo
  `### Cambiado` de `## Sin publicar`, que está en la línea 10), sin línea en blanco entre ellas:

```markdown
- `hefesto/laravel-shared` se declara `^0.2` desde `Hefesto-spa/hefesto-laravel-shared` (el repo de la cuenta personal ya no existe y el CI caía en `composer install`). **Rompe a los adoptantes**: su `BuscaTitulares` tiene que implementar `comoSeBusca(): string`, que shared 0.2 agregó al contrato, y shared 0.2 trae `spatie/laravel-activitylog` como dependencia obligatoria (publicar y correr su migración: `php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"` y `php artisan migrate`).
```

Test (completo, escribir primero):

```php
<?php

declare(strict_types=1);

/**
 * Los paquetes de Hefesto viven en la organización Hefesto-spa. El repo de shared ya no existe en la cuenta
 * personal (el CI caía en `composer install` con «Repository not found»), y Hefesto no depende nunca del
 * paquete municipal. La versión de shared es la misma menor que piden los paquetes hermanos: en 0.x el caret
 * no cruza la menor y `^0.1` no convive con `^0.2` en un mismo adoptante. Sin `canonical: false`: el paquete
 * no está en Packagist y el repo vcs tiene que ser su única fuente.
 */
function composerDelPaquete(): array
{
    return json_decode((string) file_get_contents(__DIR__.'/../composer.json'), true, flags: JSON_THROW_ON_ERROR);
}

it('declara shared desde la organización Hefesto-spa, sin cuenta personal', function () {
    $repos = composerDelPaquete()['repositories'] ?? [];

    expect($repos['hefesto-shared'] ?? null)->toBe([
        'type' => 'vcs',
        'url' => 'https://github.com/Hefesto-spa/hefesto-laravel-shared.git',
        'no-api' => true,
    ]);

    collect($repos)->where('type', 'vcs')->pluck('url')
        ->each(fn (string $url) => expect($url)->toStartWith('https://github.com/Hefesto-spa/'));
});

it('pide hefesto/laravel-shared ^0.2 y nunca el paquete municipal', function () {
    $composer = composerDelPaquete();

    expect($composer['require']['hefesto/laravel-shared'] ?? null)->toBe('^0.2')
        ->and(array_keys($composer['require'] + ($composer['require-dev'] ?? [])))
        ->each->not->toStartWith('muni-graneros/');
});

it('no apunta a la cuenta personal ni a muni-graneros en lo que el adoptante copia', function (string $archivo) {
    $texto = (string) file_get_contents(__DIR__.'/../'.$archivo);

    expect($texto)->not->toContain('github.com/buguenocesar92/')
        ->and($texto)->not->toContain('laravel-muni-shared');
})->with(['composer.json', 'README.md']);

it('el README documenta la misma versión de shared que pide el composer.json', function () {
    $readme = (string) file_get_contents(__DIR__.'/../README.md');

    expect($readme)->toContain('`hefesto/laravel-shared` `^0.2`')
        ->and($readme)->not->toContain('`hefesto/laravel-shared` `^0.1`')
        ->and($readme)->toContain('https://github.com/Hefesto-spa/hefesto-laravel-shared.git')
        ->and($readme)->toContain('comoSeBusca(): string');
});

it('README y CHANGELOG avisan lo que shared 0.2 exige al adoptante, sin barras de escape', function (string $archivo) {
    $texto = (string) file_get_contents(__DIR__.'/../'.$archivo);

    expect($texto)->toContain('comoSeBusca(): string')
        ->and($texto)->toContain('spatie/laravel-activitylog')
        ->and($texto)->toContain('--tag="activitylog-migrations"')
        ->and($texto)->not->toContain('\\`');
})->with(['README.md', 'CHANGELOG.md']);

/*
 * El paso `composer install` del CI corre con COMPOSER_AUTH (HEFESTO_READ_TOKEN) en su entorno. Un plugin o un
 * script de instalación declarado por el paquete correría en ese paso y podría leer el token: este candado obliga
 * a que agregar uno pase por una revisión explícita. Es una lista cerrada: Composer ejecuta también eventos como
 * pre-command-run o pre-package-install, así que no basta con prohibir algunos.
 */
it('composer install no ejecuta código del paquete: sin plugins extra y solo los scripts test y stan', function () {
    $composer = composerDelPaquete();

    expect(array_keys($composer['config']['allow-plugins'] ?? []))->toBe(['pestphp/pest-plugin'])
        ->and(array_keys($composer['scripts'] ?? []))->toEqualCanonicalizing(['stan', 'test']);
});
```

Rojo (antes de tocar `composer.json`, `README.md` y el fixture):
`~/bin/carga-segura auditor-t1 -- ./vendor/bin/pest tests/RepositoriosEnLaOrganizacionTest.php`
→ sale distinto de 0 con 7 pruebas fallidas y 1 pasada (el candado de plugins/scripts ya se cumple). El fatal
del fixture aparece solo en la suite completa.

Verde: el mismo comando sale 0 con 8 pruebas pasadas. Además, la suite completa
`~/bin/carga-segura auditor-t1-suite -- ./vendor/bin/pest` sale 0 con 94 pasadas y 1 omitida (la de MariaDB real
de `IndiceLineaDeTiempoTest.php:101`, omitida desde antes en SQLite).

Criterios de aceptación:
- El test anterior pasa tal cual (no se modifica).
- `python3 -c 'import json;json.load(open("composer.json"))'` sale 0.
- `git diff --numstat origin/bugfix/claude-sin-muni -- composer.json` imprime `2	2	composer.json`, y
  `git diff -U0 origin/bugfix/claude-sin-muni -- composer.json | grep -E '^[+-] '` imprime exactamente estas 4 líneas:

```text
-        "hefesto/laravel-shared": "^0.1",
+        "hefesto/laravel-shared": "^0.2",
-            "url": "https://github.com/buguenocesar92/hefesto-laravel-shared.git",
+            "url": "https://github.com/Hefesto-spa/hefesto-laravel-shared.git",
```
- `sed -n '12,13p' CHANGELOG.md | grep -c '^- '` imprime `2`.
- `git diff --numstat origin/bugfix/claude-sin-muni -- tests/Fixtures/BuscadorDeVecinos.php` imprime `5	0	…`:
  una línea en blanco y las 4 del método, insertadas entre la línea 27 (`}` de `encontrar`) y la 28 (`}` de la
  clase).

Formato: antes del commit, `~/bin/carga-segura auditor-pint-t1 -- ./vendor/bin/pint tests/RepositoriosEnLaOrganizacionTest.php tests/Fixtures/BuscadorDeVecinos.php`.
El ajuste de formato que haga Pint (espacios, comas finales, orden de imports) no cuenta como modificar el test,
siempre que no cambien las aserciones ni los datos de prueba.

Commit literal (`git commit --only -- tests/RepositoriosEnLaOrganizacionTest.php tests/Fixtures/BuscadorDeVecinos.php composer.json README.md CHANGELOG.md`):
`fix(composer): shared se pide ^0.2 desde Hefesto-spa porque el repo personal ya no existe y el CI caía; el fixture implementa comoSeBusca que exige shared 0.2`

Alcance: solo los cinco archivos listados. No tocar `src/`, `config/`, `resources/`, `routes/`, `database/`,
`apps/`, `packages/` ni `vendor/`.

## Tarea 2: CI en GitHub hospedado, acciones fijadas por SHA y «CI listo»

Archivos (solo estos):
- `tests/CiSinXeonTest.php` (nuevo, escrito primero)
- `.github/workflows/ci.yml`
- `CHANGELOG.md` (una línea)

`ci.yml` resultante: el archivo completo queda **exactamente** así (se elimina el comentario de `ci.yml:10`
sobre el Xeon; se conservan los de `ci.yml:27-28` y `ci.yml:33-34`; el de `ci.yml:18-20` cambia «secreto del
repositorio» por «secreto de la organización»):

```yaml
name: CI
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

# Solo lectura: ningún paso escribe en el repo con el GITHUB_TOKEN.
permissions:
  contents: read

jobs:
  test:
    name: Pint + PHPStan + Pest
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: '8.4'
          coverage: none
      # hefesto-laravel-shared es un repositorio `vcs` privado (ver
      # composer.json): sin credenciales composer no puede clonarlo. El token es
      # de SOLO LECTURA y vive como secreto de la organización; nunca en el archivo.
      - name: composer install
        env:
          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.HEFESTO_READ_TOKEN }}"}}'
        run: composer install --no-progress --prefer-dist
      - name: Pint (linter)
        run: ./vendor/bin/pint --test
      # Nivel 8 sin baseline: lo fija phpstan.neon. El README lo prometía desde
      # antes de que existiera el archivo, así que nadie lo estaba corriendo.
      - name: PHPStan
        run: ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
      - name: Pest
        run: ./vendor/bin/pest
      # Bloquea a propósito, sin `|| true`: este panel maneja el ciclo ARCOP
      # (Ley 21.719) y un aviso de seguridad suyo llega a cada adoptante.
      - name: Auditoría de dependencias (composer audit)
        run: composer audit --no-dev --format=plain

  ci-listo:
    name: CI listo
    if: always()
    needs: [test]
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions: {}
    steps:
      - name: Todos los jobs de CI terminaron en success o skipped
        env:
          RESULTADOS: ${{ join(needs.*.result, ' ') }}
        run: |
          for r in $RESULTADOS; do
            case "$r" in
              success|skipped) ;;
              *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
            esac
          done
```

SHA resueltos por el arquitecto con `gh api repos/<owner>/<action>/git/ref/tags/<tag>` (y desreferenciando el
tag anotado de setup-php con `git/tags/<sha>`): `actions/checkout` v7.0.1 →
`3d3c42e5aac5ba805825da76410c181273ba90b1`; `shivammathur/setup-php` 2.40.0 →
`eb7c497e18156a6bbabfef1d3a82760b9eda3962`. No cambiarlos: los criterios de aceptación los comprueban con
`grep -c`. El test compara solo `owner/repo` (y el SHA de 40 hex por regex) para que los PR semanales de
Dependabot `github-actions` (`.github/dependabot.yml:16-26`), que suben los SHA, no queden rojos.

`CHANGELOG.md`: insertar esta línea (texto literal) justo después de la línea que agregó la Tarea 1, sin línea en
blanco entre ellas:

```markdown
- El CI corre en GitHub hospedado (`ubuntu-24.04`), con acciones fijadas por SHA, permisos de solo lectura y el job agregador «CI listo».
```

Test (completo, escribir primero):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * El Xeon se va (directiva del 4-dic): todo job de CI corre en GitHub hospedado, en ubuntu-24.04 fijo, sin el
 * conmutador RUNNER_CI ni la etiqueta xeon-ci. «CI listo» agrupa los jobs de ci.yml y es el único check que exige
 * el ruleset de la organización: su `needs` nombra a todos los demás jobs y cae si alguno no terminó en success o
 * skipped. Las acciones van fijadas por SHA de 40 caracteres y el checkout no deja el token en .git/config.
 */
const CI_SIN_XEON_WORKFLOWS = ['ci.yml'];

// Los jobs de ci.yml: el de siempre más el agregador. Un job nuevo obliga a tocar esta lista.
const CI_SIN_XEON_JOBS = ['ci-listo', 'test'];

// Las acciones permitidas (owner/repo). El SHA no se fija aquí: Dependabot lo sube cada semana y el test anterior
// ya exige 40 hex. Una acción nueva obliga a tocar esta lista.
const CI_SIN_XEON_ACCIONES = [
    'actions/checkout',
    'shivammathur/setup-php',
];

// El paso canónico de «CI listo» (directiva del 4-dic), tal como queda en el `run` del YAML.
const CI_SIN_XEON_PASO = <<<'SH'
for r in $RESULTADOS; do
  case "$r" in
    success|skipped) ;;
    *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
  esac
done

SH;

function ciSinXeonJobs(): array
{
    return (array) (Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml')['jobs'] ?? []);
}

it('el repo solo tiene workflows de CI, ninguno de despliegue con runner propio', function () {
    $raiz = dirname(__DIR__).'/.github/workflows/';
    $archivos = array_map('basename', array_merge(glob($raiz.'*.yml') ?: [], glob($raiz.'*.yaml') ?: []));
    sort($archivos);

    expect($archivos)->toBe(CI_SIN_XEON_WORKFLOWS);
});

it('ci.yml tiene exactamente su job de siempre más «CI listo»', function () {
    $jobs = array_keys(ciSinXeonJobs());
    sort($jobs);

    expect($jobs)->toBe(CI_SIN_XEON_JOBS);
});

it('ningún workflow nombra RUNNER_CI, xeon-ci ni self-hosted, y todo job corre en ubuntu-24.04', function (string $archivo) {
    $texto = (string) file_get_contents(dirname(__DIR__).'/.github/workflows/'.$archivo);

    foreach (['RUNNER_CI', 'xeon-ci', 'self-hosted'] as $prohibido) {
        expect(str_contains($texto, $prohibido))->toBeFalse("{$archivo} nombra «{$prohibido}»");
    }

    $jobs = (array) (Yaml::parse($texto)['jobs'] ?? []);

    expect($jobs)->not->toBeEmpty();

    foreach ($jobs as $nombre => $job) {
        expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$archivo}: el job «{$nombre}» no corre en ubuntu-24.04");
    }
})->with(CI_SIN_XEON_WORKFLOWS);

it('toda acción va fijada por SHA de 40 caracteres y el checkout no persiste credenciales', function () {
    $usos = 0;

    foreach (ciSinXeonJobs() as $nombre => $job) {
        foreach ((array) ($job['steps'] ?? []) as $paso) {
            if (! isset($paso['uses'])) {
                continue;
            }
            $usos++;
            expect($paso['uses'])->toMatch('/^[A-Za-z0-9_.-]+\/[A-Za-z0-9_.-]+@[0-9a-f]{40}$/', "job «{$nombre}»: {$paso['uses']}");

            if (str_starts_with($paso['uses'], 'actions/checkout@')) {
                expect($paso['with']['persist-credentials'] ?? null)->toBeFalse("job «{$nombre}»: checkout sin persist-credentials: false");
            }
        }
    }

    expect($usos)->toBeGreaterThan(0);
});

it('las acciones son exactamente las permitidas', function () {
    $usadas = [];

    foreach (ciSinXeonJobs() as $job) {
        foreach ((array) ($job['steps'] ?? []) as $paso) {
            if (isset($paso['uses'])) {
                $usadas[] = strstr($paso['uses'], '@', true);
            }
        }
    }

    $usadas = array_values(array_unique($usadas));
    sort($usadas);

    expect($usadas)->toBe(CI_SIN_XEON_ACCIONES);
});

it('los permisos del workflow son de solo lectura', function () {
    $workflow = Yaml::parseFile(dirname(__DIR__).'/.github/workflows/ci.yml');

    expect($workflow['permissions'] ?? null)->toBe(['contents' => 'read']);
});

it('ci.yml tiene «CI listo» con if: always() y su needs es exactamente el resto de los jobs', function () {
    $jobs = ciSinXeonJobs();
    $listo = $jobs['ci-listo'] ?? null;

    expect($listo)->toBeArray('ci.yml no tiene el job «ci-listo»');

    $resto = array_values(array_diff(array_keys($jobs), ['ci-listo']));
    $needs = (array) ($listo['needs'] ?? []);
    sort($resto);
    sort($needs);

    expect($resto)->not->toBeEmpty()
        ->and($needs)->toBe($resto)
        ->and($listo['name'] ?? null)->toBe('CI listo')
        ->and($listo['if'] ?? null)->toBe('always()')
        ->and($listo['runs-on'] ?? null)->toBe('ubuntu-24.04')
        ->and($listo['timeout-minutes'] ?? null)->toBe(5)
        ->and($listo['permissions'] ?? null)->toBe([])
        ->and($listo['steps'] ?? [])->toHaveCount(1)
        ->and($listo['steps'][0]['env'] ?? null)->toBe(['RESULTADOS' => "\${{ join(needs.*.result, ' ') }}"])
        ->and($listo['steps'][0]['run'] ?? null)->toBe(CI_SIN_XEON_PASO);
});

it('el paso de «CI listo» pasa solo si todos los jobs terminaron en success o skipped', function (string $resultados, int $esperado) {
    $script = (string) (ciSinXeonJobs()['ci-listo']['steps'][0]['run'] ?? '');

    expect($script)->not->toBe('', 'ci.yml no tiene el paso de «CI listo»');

    // Como lo corre GitHub: bash --noprofile --norc -eo pipefail, con RESULTADOS en el entorno.
    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', '-c', $script], null, ['RESULTADOS' => $resultados]);
    $proceso->run();

    expect($proceso->getExitCode())->toBe($esperado, "RESULTADOS={$resultados}: ".$proceso->getOutput().$proceso->getErrorOutput());
})->with([
    'todos en success' => ['success success', 0],
    'success y skipped' => ['success skipped', 0],
    'todos en skipped' => ['skipped skipped', 0],
    'uno en failure' => ['success failure', 1],
    'uno en cancelled' => ['cancelled success', 1],
]);
```

Notas para el constructor:
- Usar `Symfony\Component\Process\Process`; **nunca** `proc_open`, `exec`, `shell_exec` ni `system` (red-team-fuzzer
  los marca).
- `symfony/yaml` y `symfony/process` ya están en `vendor/` (transitivas de testbench). No agregarlas a
  `composer.json` ni correr composer.
- El test usa `TestCase` vía `tests/Pest.php` (aplica a todo `tests/`); no tocar `Pest.php`.

Rojo (antes de tocar `ci.yml`):
`~/bin/carga-segura auditor-t2 -- ./vendor/bin/pest tests/CiSinXeonTest.php` → sale distinto de 0 con 10 pruebas
fallidas (jobs, runs-on, SHA, permisos, la estructura de «CI listo» y los 5 casos del paso) y 2 pasadas («solo
workflows de CI» y «acciones permitidas», que el `ci.yml` actual ya cumple).

Verde: el mismo comando sale 0 (12 pruebas: 6 simples, 1 con dataset de un workflow y 5 del dataset de resultados).

Criterios de aceptación:
- El test anterior pasa tal cual.
- `php -r 'require "vendor/autoload.php"; Symfony\Component\Yaml\Yaml::parseFile(".github/workflows/ci.yml");'` sale 0.
- `grep -nE 'RUNNER_CI|xeon|self-hosted' .github/workflows/ci.yml` no imprime nada.
- `sed -n '12,14p' CHANGELOG.md | grep -c '^- '` imprime `3`.
- `ls .github/workflows/` imprime solo `ci.yml`.
- `grep -c 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' .github/workflows/ci.yml` imprime `1`
  y `grep -c 'shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0' .github/workflows/ci.yml`
  imprime `1`.

Formato: antes del commit, `~/bin/carga-segura auditor-pint-t2 -- ./vendor/bin/pint tests/CiSinXeonTest.php`, con
la misma regla de la Tarea 1 (Pint puede ajustar formato, no aserciones ni datos).

Commit literal (`git commit --only -- tests/CiSinXeonTest.php .github/workflows/ci.yml CHANGELOG.md`):
`ci: corre en ubuntu-24.04 sin Xeon, con acciones fijadas por SHA y el agregador «CI listo» que exige el ruleset`

Alcance: solo los tres archivos listados.

## Restricciones del constructor

Constructor: sonnet headless, por decisión del coordinador (zona sensible: MiniMax no construye aquí).
- Sin red. No usar Docker, push, PR ni merge. No usar `git stash`, `reset`, `rebase`, `checkout`, `switch` ni
  `--amend`.
- Nunca `pkill` ni `killall`; si hay que detener un proceso, por PID.
- Nada de variables `*_OMITIR`, `--no-verify`, `SKIP_*` ni ninguna otra forma de saltar hooks. Si un hook bloquea,
  anotarlo en `verificacion.txt` y parar.
- No correr `composer install`, `composer update` ni `composer require`. `vendor/` ya está instalado y no se toca.
- No leer `.env` ni ningún archivo de credenciales.
- Solo los archivos listados en cada tarea. No editar este plan, `verificacion.txt` (solo anexar con
  `verificar.sh`) ni nada bajo `.superpowers/`.
- Commits con `git commit --only -- <rutas>`, mensaje literal de la tarea, en español, **sin** `Co-Authored-By` ni
  ninguna atribución a IA.
- Pest, PHPStan y Pint siempre por `~/bin/carga-segura <nombre> -- <comando>`.

## Verificación final

Desde el worktree, cada comando registrado con
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditor-sin-muni-r3 final '<comando>'`
(rutas absolutas dentro del comando: `verificar.sh` lo corre en un proceso hijo y una variable sin `export` llega
vacía):

1. `~/bin/carga-segura auditor-pest -- ./vendor/bin/pest` → sale 0 con 106 pasadas (las 86 de la línea base con
   el fixture corregido más las 20 nuevas) y solo la omitida de MariaDB.
2. `~/bin/carga-segura auditor-pint -- ./vendor/bin/pint --test` → sale 0.
3. `~/bin/carga-segura auditor-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → sale 0
   (nivel 8, sin baseline, según `phpstan.neon`).
4. `~/bin/carga-segura auditor-rtf -- red-team-fuzzer .` → sale 0 (salida 1 = hallazgo alto: se corrige).
5. `~/bin/carga-segura auditor-upd -- universal-pattern-detector --with-semgrep .` → sale 0.
6. `gitleaks git --redact --log-opts="5a592b7..HEAD" .` → sale 0 (rango: desde `origin/develop` del PR completo).
7. Sin atribución a IA: `bash -c "! git log --format=%B 5a592b7..HEAD | grep -iE 'co-authored-by|claude|generated with|anthropic|minimax|sonnet'"`
   → sale 0 (sobre los tres commits previos del PR la búsqueda ya no encuentra nada: ver la línea base).
8. Árbol limpio: `git status --porcelain` no imprime nada. `vendor/` lo ignora `.gitignore:2` y `.superpowers/` lo
   ignora `.git/info/exclude:28` (`git check-ignore -v` lo confirma).
9. Remoto (lo dispara el coordinador tras empujar la rama y actualizar el PR):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditor-sin-muni-r3 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-arcop-open-gen-auditor --intervalo 120'`
   → sale 0 con «CI listo» y «Pint + PHPStan + Pest» en verde (incluye `composer install` real contra
   `Hefesto-spa/hefesto-laravel-shared` con `HEFESTO_READ_TOKEN` y `composer audit`).

## Registro de evidencia y retomar (r3)

- Cada **Rojo** y cada **Verde** de las Tareas 1 y 2 se registra con
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" auditor-sin-muni-r3 <1|2> [--rojo] '<comando literal del plan>'`, en primer plano y con timeout de Bash de 7200000 ms. Un comando suelto, sin `verificar.sh`, no cuenta como evidencia.
- `tests/RepositoriosEnLaOrganizacionTest.php` puede existir **sin versionar**, como resto de la ronda r2 cortada. Se
  sobrescribe con el bloque literal de la Tarea 1 y se agrega al índice con `git add -- <ruta>` antes del
  `git commit --only -- …`, igual que cualquier archivo nuevo de las dos tareas (`tests/Fixtures/…`, `tests/CiSinXeonTest.php`).
- El bloque abierto de `auditor-sin-muni-r2` es la razón de este r3: no se toca.

## Respuesta a la crítica del r3 (6-dic)

1. Slug y título: **corregidos** (`auditor-sin-muni-r3` en todas las llamadas).
2. Evidencia de Rojo y Verde: **incorporada** en la sección anterior.
3. Test sin versionar: **incorporada** en la sección anterior.

## Fuera de alcance

- El PR #5 (`feature/adopcion-shared-1`), apilado sobre #4: se rebasa después, en otra tarea.
- La lógica del panel y cualquier cambio de comportamiento ARCOP (`src/`, `resources/`, `routes/`, `config/`,
  `database/`): nada de eso se toca. Mostrar `comoSeBusca()` como ayuda en la pantalla de recepción es una
  mejora posible del panel, no de este plan.
- `apps/gen-auditor` y `packages/arcop-open` (no los corre este CI).
- Las URLs históricas de `CHANGELOG.md` (enlaces a releases viejas en `muni-graneros`) y los planes viejos en
  `docs/superpowers/plans/`: son registro histórico, no instrucciones de instalación.
- Crear o rotar secretos: `HEFESTO_READ_TOKEN` ya existe como secreto de Actions de la organización visible
  para el repo.
- Dependabot con el repo vcs privado: (a) César crea `HEFESTO_READ_TOKEN` como secreto de Dependabot (requiere
  admin de la organización); sin él, el CI de los PR de Dependabot cae en `composer install`. (b) En otra tarea,
  `.github/dependabot.yml` necesita un bloque `registries:` (tipo `git`, `https://github.com`, con ese secreto)
  referenciado desde la entrada `composer`; sin él, Dependabot ni siquiera resuelve `composer.json` y no abre PR.
  Ninguna de las dos cambia los archivos de este plan.
- Exposición de `HEFESTO_READ_TOKEN`: en los PR de ramas internas, el paso `composer install` corre con
  `COMPOSER_AUTH` en su entorno (Pest no lo recibe); un PR que agregue `scripts` de instalación o un plugin en
  `allow-plugins` podría leer el token. La Tarea 1 agrega un candado en la suite para eso, pero el PR malicioso
  correría antes de la suite. Riesgo anterior a este plan. Aviso a César: que el token siga siendo de solo
  lectura y limitado a `hefesto-laravel-shared`.
- Quitar `"canonical": false` de los paquetes hermanos (`hefesto-laravel-arcop-panel`, `-mfa`, `-acceso`): aviso
  para César, otros repos.
- Publicar (push, PR, merge, tag): lo hace el coordinador.

## Línea base

Corrida por el arquitecto antes de sellar, en este worktree con `vendor/` instalado contra el `composer.json`
corregido (shared `v0.2.0`), sin tocar el código, todo por `~/bin/carga-segura`:

- `./vendor/bin/pest` → **rc=1** en 2 s: fatal al cargar `tests/Fixtures/BuscadorDeVecinos.php:10`
  (`class BuscadorDeVecinos implements BuscaTitulares`: falta `comoSeBusca()`). Es el rojo que corrige la Tarea 1.
- `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → rc=0, `[OK] No errors` (analiza solo `src/`).
- `./vendor/bin/pint --test` → rc=0, `passed`.
- Ensayo en una copia descartable con solo el método `comoSeBusca()` agregado al fixture: Pest rc=0,
  `Tests: 1 skipped, 86 passed (473 assertions)`.
- `git log --format=%B 5a592b7..HEAD | grep -iE 'co-authored-by|claude|generated with|anthropic|minimax|sonnet'`
  → sin coincidencias (rc=1) sobre los tres commits previos del PR.
- `ls .github/workflows/` → `ci.yml` (único workflow; por eso «solo workflows de CI» ya pasa en el rojo de la
  Tarea 2).
- `git check-ignore -v` → `.superpowers/` por `.git/info/exclude:28`; `vendor/` por `.gitignore:2`.
- SHA de las acciones (con red, por el arquitecto): `gh api repos/actions/checkout/git/ref/tags/v7.0.1 --jq .object.sha`
  → `3d3c42e5aac5ba805825da76410c181273ba90b1` (tag ligero, apunta al commit; `gh api repos/actions/checkout/commits/3d3c42e5aac5ba805825da76410c181273ba90b1 --jq .sha`
  lo confirma). `gh api repos/shivammathur/setup-php/git/ref/tags/2.40.0` → tag anotado `4424c9aab975…`;
  `gh api repos/shivammathur/setup-php/git/tags/4424c9aab975b57bd706ee5a39c6b4334d6e4f60 --jq '.tag+" "+.object.sha'`
  → `2.40.0 eb7c497e18156a6bbabfef1d3a82760b9eda3962`, y `.../commits/eb7c497e…` existe.
- `spatie/laravel-activitylog` instalado: 4.12.3; su README (`vendor/spatie/laravel-activitylog/README.md:105`)
  documenta `php artisan vendor:publish --provider="Spatie\Activitylog\ActivitylogServiceProvider" --tag="activitylog-migrations"`.
- `composer.json` actual: `config.allow-plugins` = solo `pestphp/pest-plugin`; `scripts` = `test` y `stan`.

## Nota r2 (arquitecto)

Mismo plan que `auditor-sin-muni` (sellado con la crítica de Opus de 6 rondas, la última sin objeciones). El slug cambia porque la primera corrida dejó un bloque abierto en `verificacion.txt`: carga-segura esperaba cola y se cortó por timeout de Bash. Se sella con `ARQ_CRITICA_PLAN=0` porque el contenido es idéntico.

PLAN_LISTO
