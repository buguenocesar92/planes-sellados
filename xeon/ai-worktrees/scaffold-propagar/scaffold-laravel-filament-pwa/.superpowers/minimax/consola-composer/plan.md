# Plan: el workflow «Consola» del preset instala `vendor/` antes de `npm ci`

## Diagnóstico
`presets/inertia-react/archivos/.github/workflows/consola.yml:64-92` (job `consola`, «TypeScript + Vitest + build»)
hace checkout → Setup Node → `npm ci` → `npx tsc --noEmit` → `npm run test:js` → `npm run build`, sin PHP ni
`composer install`. En los sistemas generados cuyo CSS/JS importa desde `vendor/muni-graneros/laravel-muni-ui`
(inventario-graneros: `resources/css/terreno.css:40`, `resources/js/echo.js:16`) el job falla porque `vendor/` no
existe en el runner. Reportado por las sesiones dev-74/dev-08.

El árbol base ya resuelve lo mismo en `.github/workflows/ci.yml`, job `e2e`: «Setup PHP» (líneas 248-258, acción
`shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962`, `GITHUB_TOKEN: ''`) y «Instalar dependencias PHP»
(líneas 267-284, `COMPOSER_AUTH` con `secrets.COMPOSER_GH_TOKEN || github.token`), antes de `npm ci` (línea 308).

Los workflows de presets no los cubre `tests/Feature/HigieneDeWorkflowsTest.php` (solo `.github/workflows/*.yml`,
líneas 13-24); los cubre `tests/Generador/Nucleo/WorkflowsDePresetsSoloLecturaTest.php`, que solo mira permisos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar dos pasos a un YAML y una prueba; un arreglo de causa no es un patrón.

## Tarea 1 — Prueba roja y arreglo de `consola.yml`

Archivos (y solo estos):
- NUEVO `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php`
- `presets/inertia-react/archivos/.github/workflows/consola.yml`

### 1a. Prueba (escribirla tal cual, ANTES de tocar el YAML)

```php
<?php

use Symfony\Component\Yaml\Yaml;

/**
 * El workflow «Consola» que pone el preset inertia-react compila el frontend de
 * un sistema generado. Ese frontend importa CSS y JS desde `vendor/` (los
 * paquetes de interfaz municipales): sin `composer install` antes de `npm ci`,
 * `tsc` y Vite no resuelven esas importaciones y el job falla en el runner,
 * que parte sin `vendor/`.
 */

/** @return list<array<string, mixed>> */
function pasosDelWorkflowDeConsola(): array
{
    $yaml = Yaml::parseFile(base_path('presets/inertia-react/archivos/.github/workflows/consola.yml'));

    return array_values($yaml['jobs']['consola']['steps']);
}

/** @return array<string, mixed> */
function pasoSetupPhpDelCi(): array
{
    $ci = Yaml::parseFile(base_path('.github/workflows/ci.yml'));

    foreach ($ci['jobs']['e2e']['steps'] as $paso) {
        if (str_starts_with((string) ($paso['uses'] ?? ''), 'shivammathur/setup-php@')) {
            return $paso;
        }
    }

    throw new RuntimeException('ci.yml › e2e ya no trae setup-php');
}

/**
 * @param  list<array<string, mixed>>  $pasos
 * @param  callable(array<string, mixed>): bool  $es
 */
function posicionDelPaso(array $pasos, callable $es): ?int
{
    foreach ($pasos as $i => $paso) {
        if ($es($paso)) {
            return $i;
        }
    }

    return null;
}

it('instala PHP y vendor/ antes de npm ci', function () {
    $pasos = pasosDelWorkflowDeConsola();

    $php = posicionDelPaso($pasos, fn (array $p) => str_starts_with((string) ($p['uses'] ?? ''), 'shivammathur/setup-php@'));
    $composer = posicionDelPaso($pasos, fn (array $p) => str_contains((string) ($p['run'] ?? ''), 'composer install'));
    $npm = posicionDelPaso($pasos, fn (array $p) => trim((string) ($p['run'] ?? '')) === 'npm ci');

    expect($php)->not->toBeNull('falta el paso de setup-php');
    expect($composer)->not->toBeNull('falta el paso de composer install');
    expect($npm)->not->toBeNull('falta el paso de npm ci');

    expect($php)->toBeLessThan($composer, 'setup-php va antes de composer install');
    expect($composer)->toBeLessThan($npm, 'composer install va antes de npm ci');
});

it('composer install no corre scripts y recibe el token sin escribirlo en disco', function () {
    $pasos = pasosDelWorkflowDeConsola();
    $paso = $pasos[posicionDelPaso($pasos, fn (array $p) => str_contains((string) ($p['run'] ?? ''), 'composer install'))];

    // Sin scripts: `post-autoload-dump` corre artisan, y este job no tiene
    // archivo de entorno, ni clave, ni base de datos. Solo hace falta vendor/.
    expect($paso['name'])->toBe('Instalar dependencias PHP');
    expect($paso['run'])->toContain('composer config policy.advisories.block false')
        ->toContain('composer install --no-interaction --prefer-dist --no-progress --no-scripts');

    expect($paso['env']['COMPOSER_AUTH'] ?? '')
        ->toContain('github-oauth')
        ->toContain('secrets.COMPOSER_GH_TOKEN || github.token');
});

it('usa el mismo setup-php que ci.yml, clavado a un commit y sin token en auth.json', function () {
    $pasos = pasosDelWorkflowDeConsola();
    $paso = $pasos[posicionDelPaso($pasos, fn (array $p) => str_starts_with((string) ($p['uses'] ?? ''), 'shivammathur/setup-php@'))];
    $delCi = pasoSetupPhpDelCi();

    expect($paso['uses'])->toMatch('/@[0-9a-f]{40}$/')->toBe($delCi['uses']);
    expect($paso['with']['php-version'])->toBe($delCi['with']['php-version']);
    expect($paso['with']['extensions'])->toBe($delCi['with']['extensions']);
    expect($paso['with']['coverage'] ?? null)->toBe('none');

    // setup-php escribe GITHUB_TOKEN en $COMPOSER_HOME/auth.json salvo que venga vacío.
    expect(array_key_exists('GITHUB_TOKEN', $paso['env'] ?? []))->toBeTrue();
    expect((string) $paso['env']['GITHUB_TOKEN'])->toBe('');
});

it('las acciones de terceros de los workflows de presets van clavadas a un commit', function () {
    $workflows = glob(base_path('presets/*/archivos/.github/workflows/*.yml')) ?: [];

    expect($workflows)->not->toBeEmpty();

    foreach ($workflows as $ruta) {
        $nombre = substr($ruta, strlen(base_path()) + 1);
        preg_match_all('/^\s*(?:-\s*)?uses:\s*([^\s#]+)/m', (string) file_get_contents($ruta), $usos);

        foreach ($usos[1] as $uso) {
            if (str_starts_with($uso, 'actions/') || str_starts_with($uso, './')) {
                continue;
            }

            expect($uso)->toMatch('/@[0-9a-f]{40}$/', "{$nombre}: «{$uso}» no está clavada a un commit");
        }
    }
});
```

Registrar el rojo (las tres primeras pruebas deben fallar; la cuarta pasa):

    bash $S/verificar.sh consola-composer 1 --rojo '~/bin/carga-segura consola-composer -- ./vendor/bin/pest tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php'

### 1b. Arreglo en `consola.yml`

Entre el paso `actions/checkout` y «Setup Node.js», insertar dos pasos, copiados de `.github/workflows/ci.yml`
(job `e2e`) con estas diferencias y nada más:

1. `- name: Setup PHP` — idéntico al de ci.yml líneas 248-258: mismo `uses` con su sha y comentario `# 2.40.0 (v2)`,
   `env: GITHUB_TOKEN: ''` con su comentario, `with:` `php-version`, `extensions`, `coverage: none`, `tools: composer:v2`.
2. `- name: Instalar dependencias PHP` — `env: COMPOSER_AUTH:` EXACTAMENTE la misma expresión de ci.yml línea 274
   (copiar el literal, con sus comillas dobles simples escapadas); `run: |` con
   `composer config policy.advisories.block false` y
   `composer install --no-interaction --prefer-dist --no-progress --no-scripts`.
   Comentario en español encima explicando: (a) por qué hace falta vendor/ (el CSS/JS del sistema importa desde los
   paquetes de interfaz en vendor/), (b) por qué `--no-scripts` (post-autoload-dump corre artisan y este job no tiene
   entorno ni base), (c) que el token va por COMPOSER_AUTH y no queda en disco.
   NO agregar caché de Composer ni otros pasos.

Actualizar además los comentarios que quedan falsos:
- El comentario del paso «Tipos (tsc --noEmit)» dice «este job no tiene PHP»: reescribirlo a que el job instala PHP
  solo para tener vendor/ y sigue sin regenerar tipos (eso lo vigila TiposGeneradosAlDiaTest en la suite Pest).
- En la cabecera, en «Qué comprueba», añadir una línea breve sobre el `composer install` previo.
No cambiar `on:`, `permissions:`, `concurrency:`, `runs-on`, ni los pasos de Node. No tocar `.github/workflows/*`
del árbol base, ni `.githooks`, ni ningún otro archivo.

### Verificación

    bash $S/verificar.sh consola-composer 1 '~/bin/carga-segura consola-composer -- ./vendor/bin/pest tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php tests/Generador/Nucleo/WorkflowsDePresetsSoloLecturaTest.php'

Salida esperada: 5 pruebas pasan, 0 fallan.

    bash $S/verificar.sh consola-composer final './vendor/bin/pint --test tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php'
    bash $S/verificar.sh consola-composer final '~/bin/carga-segura consola-composer -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh consola-composer final 'red-team-fuzzer .'
    bash $S/verificar.sh consola-composer final 'universal-pattern-detector --with-semgrep .'

Todas con código de salida 0. (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.)

### Criterios de aceptación
- La prueba nueva existe tal cual está escrita arriba y pasa; estaba en rojo antes del cambio del YAML (registrado con `--rojo`).
- `consola.yml` sigue siendo YAML válido, con `permissions: contents: read` y sin permisos por job.
- Un solo commit local, en español y sin atribución a ninguna IA:
  `git commit --only -m "El workflow de la consola instala vendor antes de npm ci" -- presets/inertia-react/archivos/.github/workflows/consola.yml tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php`
  con cuerpo de 2-3 líneas que diga el porqué (los sistemas cuyo CSS/JS importa de vendor fallaban en el build).
- Árbol limpio al terminar (`git status --short` vacío, salvo `.superpowers/`).

## Fuera de alcance
- Traer `origin/develop`, publicar la rama, abrir el PR o fusionar (lo hace el arquitecto después).
- Propagar el arreglo a inventario-graneros u otro repo generado.
- Cambiar el runner (`runs-on`), agregar caché, o tocar `ci.yml` y demás workflows del árbol base.
- Leer o modificar archivos de entorno y `.githooks`.

PLAN_LISTO
