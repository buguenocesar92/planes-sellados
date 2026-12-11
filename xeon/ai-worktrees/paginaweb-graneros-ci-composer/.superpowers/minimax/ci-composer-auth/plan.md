# Plan: el CI no deja el token de Composer en disco — paginaweb-graneros

Rama `bugfix/claude-ci-composer-auth-20261127` desde `origin/develop`, en el worktree `/home/cesar/ai-worktrees/paginaweb-graneros-ci-composer`.
**Solo local:** commits locales, sin push, PR ni CI.

## Diagnóstico

El CI guarda el token de los paquetes privados con `composer config --global github-oauth.github.com`, que lo escribe en
`$COMPOSER_HOME/auth.json` del runner. Ahí queda legible para todos los pasos y acciones de terceros que vienen después
en el mismo job. Además, `shivammathur/setup-php` escribe `github.token` en ese mismo archivo si recibe `GITHUB_TOKEN`, y
algunos pasos interpolan `${{ secrets.COMPOSER_GH_TOKEN }}` en el texto del script, que el runner guarda en disco.

El scaffold ya lo corrigió en el #183: el token entra a Composer por `COMPOSER_AUTH`, solo en el `env` de cada paso que
descarga paquetes, y setup-php recibe `GITHUB_TOKEN: ''`. Para ver la referencia aprobada:
`git -C /home/cesar/Dev/muni/scaffold-laravel-filament-pwa -c core.fsmonitor= show origin/develop:.github/workflows/ci.yml`.

Líneas afectadas en este repo (`archivo:línea`):

```
.github/workflows/ci.yml:119:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/ci.yml:143:          COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN || secrets.GITHUB_TOKEN }}
.github/workflows/ci.yml:146:          composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"
.github/workflows/ci.yml:148:          composer install --no-interaction --prefer-dist --no-progress || (sleep 15 && composer install --no-interaction --prefer-dist --no-
.github/workflows/ci.yml:150:      # composer install corre `filament:upgrade` (post-autoload-dump), que vuelve
.github/workflows/ci.yml:161:              echo "::error::composer install republicó assets distintos de los versionados: correr «php artisan filament:assets» y commitear
.github/workflows/ci.yml:374:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
.github/workflows/ci.yml:392:          COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN || secrets.GITHUB_TOKEN }}
.github/workflows/ci.yml:395:          composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"
.github/workflows/ci.yml:397:          composer install --no-interaction --prefer-dist --no-progress || (sleep 15 && composer install --no-interaction --prefer-dist --no-
.github/workflows/desplegar.yml:141:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # v2
.github/workflows/desplegar.yml:155:          COMPOSER_AUTH: '{"github-oauth":{"github.com":"${{ secrets.COMPOSER_GH_TOKEN }}"}}'
.github/workflows/desplegar.yml:156:        run: composer install --no-dev --no-scripts --no-interaction --prefer-dist --quiet
.github/workflows/desplegar.yml:163:          TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}
```

Línea base medida por el arquitecto:
- El test de aceptación copiado sobre la base da 3 fallos.
- `actionlint` sale 0.
- Estos tests que leen workflows pasan en la base: tests/Feature/CiE2eBloqueaEnPushAMainTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/NingunJobFijoEnGithubTest.php tests/Feature/PaquetePrivadoEnCiYDespliegueTest.php tests/Feature/ShieldNoReescribeLasPoliciesTest.php tests/Unit/ComposeProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/PlatformDePhpEnComposerTest.php tests/Unit/RedisSobreviveAlReinicioTest.php.

## Patrones de diseño (Refactoring Guru)

No. Es un cambio de configuración declarativa (YAML de GitHub Actions) más un test de lectura: no hay código de
aplicación ni comportamiento polimórfico donde un patrón reduzca acoplamiento.

## Tarea 1: test de aceptación (rojo)

Crear `tests/Unit/CiSinTokenEnDiscoTest.php` con **exactamente** este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El CI no deja el token de Composer (ni el de GitHub) en disco ni en el
 * código del script.
 *
 * - `composer config --global github-oauth.github.com` escribía el token en
 *   `$COMPOSER_HOME/auth.json`, legible por cada paso y acción de terceros que
 *   corriera después en el mismo job.
 * - `shivammathur/setup-php` escribe por su cuenta `github.token` en ese mismo
 *   archivo si recibe `GITHUB_TOKEN`.
 * - `TOKEN="${{ secrets.COMPOSER_GH_TOKEN }}"` mete el valor del secreto en el
 *   texto del script que el runner guarda en disco.
 *
 * Ahora el token llega a Composer por `COMPOSER_AUTH`, solo en los pasos que
 * lo usan, y setup-php recibe `GITHUB_TOKEN` vacío. Es el mismo patrón que el
 * scaffold (#183). Los archivos que se preparan para `secret-files` de BuildKit
 * quedan fuera: son otro mecanismo y no los toca este cambio.
 */
const COMPOSER_AUTH_DEL_CI = "\${{ format('{{\"github-oauth\":{{\"github.com\":\"{0}\"}}}}', secrets.COMPOSER_GH_TOKEN || github.token) }}";

/**
 * @return list<array{0: string, 1: string, 2: array<string, mixed>}> [workflow, job, paso]
 */
function pasosDelCiConComposer(): array
{
    $pasos = [];
    foreach (glob(dirname(__DIR__, 2).'/.github/workflows/*.y*ml') ?: [] as $ruta) {
        $yaml = Yaml::parseFile($ruta);
        foreach ($yaml['jobs'] ?? [] as $job => $definicion) {
            foreach ($definicion['steps'] ?? [] as $paso) {
                $pasos[] = [basename($ruta), (string) $job, $paso];
            }
        }
    }

    return $pasos;
}

/**
 * El `run:` sin las líneas de comentario de shell.
 *
 * @param  array<string, mixed>  $paso
 */
function runDelPasoSinComentarios(array $paso): string
{
    return implode("\n", array_filter(
        explode("\n", (string) ($paso['run'] ?? '')),
        fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
    ));
}

/** @param  array<string, mixed>  $paso */
function pasoLlamaAComposerConRed(array $paso): bool
{
    return preg_match(
        '/\bcomposer\s+(global\s+)?(install|update|require|create-project)\b/',
        runDelPasoSinComentarios($paso),
    ) === 1;
}

it('ningún paso guarda el token de Composer ni lo interpola en el script', function () {
    $pasos = pasosDelCiConComposer();
    expect($pasos)->not->toBeEmpty();

    foreach ($pasos as [$archivo, $job, $paso]) {
        $run = runDelPasoSinComentarios($paso);
        $donde = "{$archivo} › {$job} › ".($paso['name'] ?? $paso['uses'] ?? '?');

        expect(preg_match('/\bcomposer\s+(global\s+)?config\s+(--global|-g)\b/', $run))
            ->toBe(0, "{$donde}: configuración global de Composer")
            ->and(preg_match('/\bcomposer\s+(global\s+)?config\b[^\n]*github-oauth/', $run))
            ->toBe(0, "{$donde}: guarda el token con composer config")
            ->and(str_contains($run, 'secrets.COMPOSER_GH_TOKEN'))
            ->toBeFalse("{$donde}: el secreto se interpola en el texto del script");
    }
});

it('setup-php no recibe ningún token, porque si lo recibe lo escribe en auth.json', function () {
    $encontrados = 0;

    foreach (pasosDelCiConComposer() as [$archivo, $job, $paso]) {
        if (! str_starts_with((string) ($paso['uses'] ?? ''), 'shivammathur/setup-php@')) {
            continue;
        }
        $encontrados++;
        $donde = "{$archivo} › {$job} › ".($paso['name'] ?? 'setup-php');

        expect($paso['env'] ?? [])->toHaveKey('GITHUB_TOKEN', message: "{$donde}: falta env GITHUB_TOKEN vacío")
            ->and($paso['env']['GITHUB_TOKEN'] ?? null)->toBe('', "{$donde}: GITHUB_TOKEN debe ser ''")
            ->and($paso['env'] ?? [])->not->toHaveKey('COMPOSER_TOKEN', message: "{$donde}: COMPOSER_TOKEN se escribe en auth.json")
            ->and($paso['with'] ?? [])->not->toHaveKey('github-token', message: "{$donde}: github-token se escribe en auth.json");
    }

    expect($encontrados)->toBeGreaterThan(0);
});

it('cada paso que baja paquetes con Composer recibe el token solo por COMPOSER_AUTH', function () {
    $conCredencial = 0;

    foreach (pasosDelCiConComposer() as [$archivo, $job, $paso]) {
        if (! pasoLlamaAComposerConRed($paso)) {
            continue;
        }
        $conCredencial++;
        $donde = "{$archivo} › {$job} › ".($paso['name'] ?? '?');
        $env = $paso['env'] ?? [];

        expect($env)->toHaveKey('COMPOSER_AUTH', message: "{$donde}: llama a Composer sin COMPOSER_AUTH")
            ->and($env['COMPOSER_AUTH'] ?? null)->toBe(COMPOSER_AUTH_DEL_CI, "{$donde}: COMPOSER_AUTH distinto del esperado")
            ->and($env)->not->toHaveKey('COMPOSER_GH_TOKEN', message: "{$donde}: el token crudo no va en el entorno de Composer");
    }

    expect($conCredencial)->toBeGreaterThan(0);
});
```

Commit local: `git -c core.fsmonitor= commit --only -- tests/Unit/CiSinTokenEnDiscoTest.php`. Usa el tipo `test:` si el
`CLAUDE.md` del repo lo admite y, si no, `chore(ci):`. El mensaje va en español y sin ninguna atribución a IA.

Verificación:
1. `--rojo`: `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiSinTokenEnDiscoTest.php` (debe fallar
   antes de la tarea 2).
2. `/home/cesar/ai-worktrees/dev26/php85 -l tests/Unit/CiSinTokenEnDiscoTest.php`
3. `/home/cesar/ai-worktrees/dev26/php85 vendor/bin/pint --test tests/Unit/CiSinTokenEnDiscoTest.php`

## Tarea 2: workflows con `COMPOSER_AUTH`

Cambios en cada archivo de `.github/workflows/` que aparece en el diagnóstico:

1. **Cada paso `shivammathur/setup-php`:** agregar `env: GITHUB_TOKEN: ''`, conservando otras claves de `env` si las
   hay. No pasar `github-token` ni `COMPOSER_TOKEN`.
2. **Cada paso cuyo `run` llama a `composer install|update|require|create-project`** (incluido
   `reintentar-red.sh composer install` y los `|| (sleep 15 && composer install …)`): agregar al `env` del paso
   `COMPOSER_AUTH: '${{ format(''{{"github-oauth":{{"github.com":"{0}"}}}}'', secrets.COMPOSER_GH_TOKEN || github.token) }}'`
   (exactamente así; es el valor del scaffold) y quitar `COMPOSER_GH_TOKEN` de ese `env`.
3. **Borrar el bloque `if [ -n "$TOKEN" ] … composer config --global github-oauth.github.com … fi`** y la asignación
   `TOKEN="${{ secrets.COMPOSER_GH_TOKEN }}"`. Si el paso queda sin nada útil, quitarlo entero y pasar su `env` útil al
   paso que instala. Lo demás se conserva: `composer config policy.advisories.block false` y los reintentos.
4. **Comentarios:** actualizar los que describen el `--global` para que digan que el token viaja por `COMPOSER_AUTH` y
   no se escribe en disco. Un comentario por bloque, en español.
5. **No tocar** los pasos que preparan un archivo para `secret-files` de BuildKit ni los `docker/build-push-action`.

Si un test existente del repo afirma el patrón viejo, ajustarlo al nuevo y mencionarlo en el commit.

Commit local con `fix(ci):` y solo las rutas de los workflows y tests tocados.

Verificación:
1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/CiSinTokenEnDiscoTest.php`
2. `actionlint -shellcheck= -ignore 'label ".+" is unknown' .github/workflows/*.yml`
3. `! grep -rn "composer config --global" .github/workflows`
4. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/CiE2eBloqueaEnPushAMainTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/NingunJobFijoEnGithubTest.php tests/Feature/PaquetePrivadoEnCiYDespliegueTest.php tests/Feature/ShieldNoReescribeLasPoliciesTest.php tests/Unit/ComposeProduccionTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/PlatformDePhpEnComposerTest.php tests/Unit/RedisSobreviveAlReinicioTest.php`

## Final

Registrar con `final`:
1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
2. `red-team-fuzzer .`
3. `universal-pattern-detector --with-semgrep .`

Antes de terminar, volver a correr todas las verificaciones sobre el último commit.

## Fuera de alcance

- Rotar `COMPOSER_GH_TOKEN` o purgar cachés (lo decide César).
- El Dockerfile, los archivos para `secret-files` de BuildKit y `docker/build-push-action`.
- Push, PR, CI y releases.
- Tests que fallan en la base por el entorno local (Alpine sin bash ni extensión yaml): `tests/Unit/CredencialesDeDesarrolloTest.php`.

PLAN_LISTO
