# Plan: el CI no deja el token de Composer en disco — atencionvecino

Rama `bugfix/claude-ci-composer-auth-20261127` desde `origin/develop`, en el worktree `/home/cesar/ai-worktrees/atencionvecino-ci-composer`.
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
.github/workflows/ci.yml:100:        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # v2
.github/workflows/ci.yml:120:      # repositorios privados: sin esto, `composer install` responde 404 y el
.github/workflows/ci.yml:130:          TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}
.github/workflows/ci.yml:133:              composer config --global github-oauth.github.com "$TOKEN"
.github/workflows/ci.yml:139:        run: composer install --no-interaction --prefer-dist --no-progress
.github/workflows/imagen.yml:115:            composer_gh_token=${{ secrets.COMPOSER_GH_TOKEN }}
```

Línea base medida por el arquitecto:
- El test de aceptación copiado sobre la base da 3 fallos.
- `actionlint` sale 0.
- Estos tests que leen workflows pasan en la base: tests/Unit/DespliegueTrasCiTest.php tests/Unit/DespliegueVuelveAtrasTest.php tests/Unit/DockerComposeDesarrolloTest.php tests/Unit/FrankenPhpYOctaneTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenDeProduccionTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/RedServiciosOpcionalTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/WorkflowRunRamaRealTest.php.

## Patrones de diseño (Refactoring Guru)

No. Es un cambio de configuración declarativa (YAML de GitHub Actions) más un test de lectura: no hay código de
aplicación ni comportamiento polimórfico donde un patrón reduzca acoplamiento.

## Tarea 1: test de aceptación (rojo)

Crear `tests/Unit/CiSinTokenEnDiscoTest.php` con **exactamente** este contenido:

```php
<?php

declare(strict_types=1);

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;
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
 * - `${{ secrets.COMPOSER_GH_TOKEN }}` dentro de un `run:` mete el valor del
 *   secreto en el texto del script que el runner guarda en disco.
 *
 * Ahora el token llega a Composer por `COMPOSER_AUTH`, solo en los pasos que
 * lo usan, y setup-php recibe `GITHUB_TOKEN` vacío. Es el mismo patrón que el
 * scaffold (#183). Los archivos que se preparan para `secret-files` de BuildKit
 * y los `build-args`/`secrets` de `docker/build-push-action` quedan fuera: son
 * otro mecanismo y no los toca este cambio.
 */
class CiSinTokenEnDiscoTest extends TestCase
{
    private const RAIZ = __DIR__.'/../..';

    private const COMPOSER_AUTH = "\${{ format('{{\"github-oauth\":{{\"github.com\":\"{0}\"}}}}', secrets.COMPOSER_GH_TOKEN || github.token) }}";

    /**
     * @return list<array{0: string, 1: string, 2: array<string, mixed>}> [workflow, job, paso]
     */
    private function pasos(): array
    {
        $pasos = [];
        foreach (glob(self::RAIZ.'/.github/workflows/*.y*ml') ?: [] as $ruta) {
            $yaml = (array) Yaml::parseFile($ruta);
            foreach ((array) ($yaml['jobs'] ?? []) as $job => $definicion) {
                foreach ((array) ($definicion['steps'] ?? []) as $paso) {
                    $pasos[] = [basename($ruta), (string) $job, (array) $paso];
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
    private function runSinComentarios(array $paso): string
    {
        return implode("\n", array_filter(
            explode("\n", (string) ($paso['run'] ?? '')),
            fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
        ));
    }

    /** @param  array<string, mixed>  $paso */
    private function donde(string $archivo, string $job, array $paso): string
    {
        return "{$archivo} › {$job} › ".($paso['name'] ?? $paso['uses'] ?? '?');
    }

    public function test_ningun_paso_guarda_el_token_de_composer_ni_lo_interpola_en_el_script(): void
    {
        $pasos = $this->pasos();
        $this->assertNotEmpty($pasos);

        foreach ($pasos as [$archivo, $job, $paso]) {
            $run = $this->runSinComentarios($paso);
            $donde = $this->donde($archivo, $job, $paso);

            $this->assertSame(0, preg_match('/\bcomposer\s+(global\s+)?config\s+(--global|-g)\b/', $run), "{$donde}: configuración global de Composer");
            $this->assertSame(0, preg_match('/\bcomposer\s+(global\s+)?config\b[^\n]*github-oauth/', $run), "{$donde}: guarda el token con composer config");
            $this->assertFalse(str_contains($run, 'secrets.COMPOSER_GH_TOKEN'), "{$donde}: el secreto se interpola en el texto del script");
        }
    }

    public function test_setup_php_no_recibe_ningun_token_porque_lo_escribiria_en_auth_json(): void
    {
        $encontrados = 0;

        foreach ($this->pasos() as [$archivo, $job, $paso]) {
            if (! str_starts_with((string) ($paso['uses'] ?? ''), 'shivammathur/setup-php@')) {
                continue;
            }
            $encontrados++;
            $donde = $this->donde($archivo, $job, $paso);
            $env = (array) ($paso['env'] ?? []);

            $this->assertArrayHasKey('GITHUB_TOKEN', $env, "{$donde}: falta env GITHUB_TOKEN vacío");
            $this->assertSame('', $env['GITHUB_TOKEN'], "{$donde}: GITHUB_TOKEN debe ser ''");
            $this->assertArrayNotHasKey('COMPOSER_TOKEN', $env, "{$donde}: COMPOSER_TOKEN se escribe en auth.json");
            $this->assertArrayNotHasKey('github-token', (array) ($paso['with'] ?? []), "{$donde}: github-token se escribe en auth.json");
        }

        $this->assertGreaterThan(0, $encontrados);
    }

    public function test_cada_paso_que_baja_paquetes_con_composer_recibe_el_token_solo_por_composer_auth(): void
    {
        $conCredencial = 0;

        foreach ($this->pasos() as [$archivo, $job, $paso]) {
            if (preg_match('/\bcomposer\s+(global\s+)?(install|update|require|create-project)\b/', $this->runSinComentarios($paso)) !== 1) {
                continue;
            }
            $conCredencial++;
            $donde = $this->donde($archivo, $job, $paso);
            $env = (array) ($paso['env'] ?? []);

            $this->assertArrayHasKey('COMPOSER_AUTH', $env, "{$donde}: llama a Composer sin COMPOSER_AUTH");
            $this->assertSame(self::COMPOSER_AUTH, $env['COMPOSER_AUTH'], "{$donde}: COMPOSER_AUTH distinto del esperado");
            $this->assertArrayNotHasKey('COMPOSER_GH_TOKEN', $env, "{$donde}: el token crudo no va en el entorno de Composer");
            $this->assertArrayNotHasKey('TOKEN', $env, "{$donde}: el token crudo no va en el entorno de Composer");
        }

        $this->assertGreaterThan(0, $conCredencial);
    }
}
```

Commit local: `git -c core.fsmonitor= commit --only -- tests/Unit/CiSinTokenEnDiscoTest.php`. Usa el tipo `test:` si el
`CLAUDE.md` del repo lo admite y, si no, `chore(ci):`. El mensaje va en español y sin ninguna atribución a IA.

Verificación:
1. `--rojo`: `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/phpunit --colors=never tests/Unit/CiSinTokenEnDiscoTest.php` (debe fallar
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
1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/phpunit --colors=never tests/Unit/CiSinTokenEnDiscoTest.php`
2. `actionlint -shellcheck= -ignore 'label ".+" is unknown' .github/workflows/*.yml`
3. `! grep -rn "composer config --global" .github/workflows`
4. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/phpunit --colors=never tests/Unit/DespliegueTrasCiTest.php tests/Unit/DespliegueVuelveAtrasTest.php tests/Unit/DockerComposeDesarrolloTest.php tests/Unit/FrankenPhpYOctaneTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenDeProduccionTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/RedServiciosOpcionalTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/WorkflowRunRamaRealTest.php`

## Final

Registrar con `final`:
1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

Antes de terminar, volver a correr todas las verificaciones sobre el último commit.

## Fuera de alcance

- PHPStan: atencionvecino no lo tiene instalado (no está en `vendor/bin`), y agregarlo es otro cambio.

- Rotar `COMPOSER_GH_TOKEN` o purgar cachés (lo decide César).
- El Dockerfile, los archivos para `secret-files` de BuildKit y `docker/build-push-action`.
- Push, PR, CI y releases.
- Tests que fallan en la base por el entorno local (Alpine sin bash ni extensión yaml): `tests/Unit/DespliegueSinServiciosCentralesTest.php`.

PLAN_LISTO
