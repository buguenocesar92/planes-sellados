# Plan: ci-pr-token-mismo-repo (portafolio-backend, Hefesto, zona sensible: CI y credenciales)

Rama `fix/ci-pr-token-mismo-repo`, worktree `~/ai-worktrees/portafolio-backend-ci-token`, base `develop` (`6ea8958`).
Constructor: Codex. Si Codex no tiene cuota, sonnet, declarado en `reporte.md`. Revisa una casa distinta de la que construyó.

## Datos de cliente: no

## Docker permitido

Solo `./tools/dev/test-aislado.sh`, envuelto en `~/bin/carga-segura` y de a una corrida a la vez: corre Pest en un `docker run --rm` contra el Postgres del stack que ya está corriendo.

No se permite:
- `docker compose up/down/restart` ni `docker stop/rm`;
- tocar contenedores ajenos;
- subir `CARGA_MAX_TRABAJOS`;
- anidar `carga-segura`.

## Diagnóstico

- Todo PR contra develop falla en CI antes de llegar a Pint, PHPStan o Pest: #1, #11, #12 y #13.
  - El error es `composer install` con `The "https://api.github.com/repos/buguenocesar92/hefesto-laravel-shared/zipball/…" file could not be downloaded (HTTP/2 404)`.
  - Lo mismo pasa con `hefesto-laravel-ui` y `hefesto-laravel-candados`, porque los tres son repositorios privados.
- En `.github/workflows/ci.yml`, los jobs `tests` (pasos en `:112-143`) y `e2e` (pasos en `:291-322`) tienen dos pasos de instalación cada uno:
  - uno «confiable» (`if: github.event_name != 'pull_request'`) que sí recibe `secrets.COMPOSER_GH_TOKEN`;
  - otro «PR sin secretos» (`if: github.event_name == 'pull_request'`) que nunca lo recibe.
- Como ese CI solo corre en `pull_request` y en push a `main` (`:7-11`), ningún PR recibe el token y todos fallan.
- **El secreto existe:** `COMPOSER_GH_TOKEN` es un secreto de la organización Hefesto-spa visible para este repositorio. Lo comprobó el arquitecto con `gh api repos/Hefesto-spa/portafolio-backend/actions/organization-secrets`, mirando solo los nombres.
  - El repositorio no tiene secretos propios ni secretos de Dependabot.
- `calify-fit-api` resolvió esto mismo en `a3cb897` (develop): `ci.yml:112-135` y `:272-292`, con el candado `tests/Feature/CiInstalaConTokenAcotadoTest.php`.
  - El checkout principal `~/Dev/personal/calify-fit-api` está atrasado; la referencia vale contra `origin/develop`.
  - Este plan toma de calify solo la condición del token: «no es PR, o es PR desde este mismo repositorio».
  - El mecanismo de credencial **no** se copia: se conserva el de portafolio, `COMPOSER_AUTH` exportado en el shell del paso. No escribe `auth.json` en disco ni pone el token en el argv, así que no hace falta un `trap` ni un `rm -f` que pueda borrar credenciales ajenas de un runner no efímero.
- **El riesgo sube y se acepta.**
  - Sube frente a actores con escritura pero sin permiso `workflows`, como apps, bots o PAT de grano fino con `contents: write`. Hasta ahora no podían llegar al token. Con este cambio les basta tocar `composer.json`, o código PHP que corra en `package:discover`, y abrir un PR desde el mismo repositorio.
  - Quien sí tiene permiso `workflows` ya podía leer el secreto editando `ci.yml` y lanzándolo con `workflow_dispatch` (`ci.yml:7`).
  - Un fork no recibe el token nunca.
  - Es el mismo vector que se aceptó en `calify-fit-api`: en un PR del mismo repositorio, `composer install` ejecuta los scripts de `composer.json` de la rama (`post-autoload-dump` → `artisan package:discover`) con `COMPOSER_AUTH` en el entorno.

## Patrones de diseño (Refactoring Guru)

No aplica: es configuración de CI más una prueba de esa configuración.

## Cómo se registra la evidencia

Cada comando de «Rojo», «Verificación» y «Verificación final» se ejecuta tal cual, en serie, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- rojo: `bash $S/verificar.sh ci-pr-token-mismo-repo 1 --rojo '<comando>'`;
- verificación: `bash $S/verificar.sh ci-pr-token-mismo-repo 1 '<comando>'`;
- final: `bash $S/verificar.sh ci-pr-token-mismo-repo final '<comando>'`.

Ningún comando lleva comillas simples por dentro. `verificacion.txt` es de solo anexar.

## Tarea 1: un solo paso de instalación, con el token acotado al mismo repositorio

**Cambio en `.github/workflows/ci.yml`.** Afecta solo a los jobs `tests` y `e2e`.

- En cada job, los dos pasos de instalación se reemplazan por uno solo, **sin `if:`**:
  - en `tests` se llama exactamente `Instalar dependencias`;
  - en `e2e` se llama exactamente `Instalar dependencias PHP`.
- Su `env` es exactamente:
  ```yaml
  COMPOSER_GH_TOKEN: ${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}
  ```
- Su `run: |` es **literal**, el mismo en los dos jobs:
  ```bash
  if [ -n "$COMPOSER_GH_TOKEN" ]; then
      # shellcheck disable=SC2155
      export COMPOSER_AUTH="$(jq -cn --arg t "$COMPOSER_GH_TOKEN" '{"github-oauth":{"github.com":$t}}')"
  else
      echo "::error::Falta COMPOSER_GH_TOKEN: hefesto/laravel-shared, -ui y -candados son repositorios privados y sin token no se pueden descargar."
      exit 1
  fi
  # La instalación no decide sobre avisos (Composer advisories): el paso explícito `composer audit`
  # posterior debe bloquear el merge y mostrar el paquete afectado.
  composer config policy.advisories.block false
  composer install --no-interaction --prefer-dist --no-progress
  # La caché de `vendor` se guarda al terminar el job: si el token quedó dentro (p. ej. en el remoto
  # de un paquete instalado desde source), el paso falla y la caché no se guarda. -q no imprime la
  # coincidencia en el log; -F no interpreta el token como regex.
  if [ -n "$COMPOSER_GH_TOKEN" ] && grep -rqF -- "$COMPOSER_GH_TOKEN" vendor; then
      echo "::error::El token de Composer quedó dentro de vendor: no se guarda la caché."
      exit 1
  fi
  ```
- Se **borran** los comentarios de `ci.yml:112-113` y `:291-292` («Las PR ejecutan código controlado por la rama. Nunca reciben el token…»), porque desde este cambio son falsos.
- En su lugar, arriba de `- name:`, van comentarios con el porqué:
  - la línea literal `# El token de Composer llega a las ramas de este repositorio, PR incluidas, y nunca a un fork.` (en la base no existe; comprobado);
  - viaja en `COMPOSER_AUTH`, en el entorno del shell del paso, sin escribirse en disco;
  - los PR de Dependabot no reciben secretos de Actions, así que fallan con el `::error::` hasta que César decida (ver «Fuera de alcance»).
- **No se usa** `composer config --global github-oauth…`, ni `trap`, ni `rm -f` de `auth.json`.
- **El paso `Pest` (`:162-173`) no cambia:** sigue recibiendo el token solo fuera de los PR.
- Nada más de `ci.yml` cambia, y no se tocan otros workflows.
- Cambio de comportamiento que se anota en `reporte.md`: un push a `main` o un `workflow_dispatch` sin el secreto antes mostraba un `::notice::` y seguía; ahora falla con el `::error::`. Es lo correcto, porque los paquetes son privados.

**Cambio en `tools/ci/probar-auth-composer.sh`.** Su punto 3 (`:128-139`) cuenta los pasos que declaran el token y hoy solo reconoce dos formas (`:35` y `:43`).
- Agregar debajo de `declara_token_cond` (`:43`) la variable:
  ```bash
  # La declaración acotada al mismo repositorio: el token llega a los PR de ramas de
  # este repositorio y nunca a un fork.
  declara_token_mismo_repo="COMPOSER_GH_TOKEN: \${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}"
  ```
- En el bucle del punto 3, contarla igual que `d_cond`, con una variable `d_repo`, y sumarla a `declara_total`.
- Actualizar el comentario del punto 3 (`:126-127`) para que diga «las tres formas».
- Ajustar el encabezado (`:17-23`), que dice que el token «llega vacío en las PR». Debe decir que en los pasos de instalación el token llega a los PR del mismo repositorio y nunca a un fork, y que en el resto llega vacío en las PR.
- Nada más del script cambia. Ya imprime errores de `awk` porque busca `generador.yml` e `integracion-nucleo.yml`, que no existen en este repositorio, pero sale con 0 y «auth OK»; el arquitecto lo comprobó. Eso queda fuera de alcance.

**Prueba nueva, literal:** `tests/Feature/CiTokenDeComposerSoloMismoRepoTest.php`. Antes de escribirla, este comando no debe encontrar nada: `command grep -rnE "function (pasoDeInstalacionDelCi|workflowDelCiDeTokens)|const (PASOS_DE_INSTALACION_DEL_CI|EXPRESION_TOKEN_MISMO_REPO|EXPRESION_TOKEN_FUERA_DE_PR)" tests/`.

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * CI en rojo en todo PR (4-dic-2026): hefesto/laravel-shared, -ui y -candados son
 * repositorios privados y el paso «PR sin secretos» instalaba sin token, así que
 * composer moría con 404 antes de Pint, PHPStan o Pest. El token llega ahora a los
 * PR de ramas de este mismo repositorio y nunca a un fork, por COMPOSER_AUTH en el
 * entorno del paso, sin escribirse en disco.
 */
const PASOS_DE_INSTALACION_DEL_CI = ['tests' => 'Instalar dependencias', 'e2e' => 'Instalar dependencias PHP'];

const EXPRESION_TOKEN_MISMO_REPO = "\${{ (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && secrets.COMPOSER_GH_TOKEN || '' }}";

const EXPRESION_TOKEN_FUERA_DE_PR = "\${{ github.event_name != 'pull_request' && secrets.COMPOSER_GH_TOKEN || '' }}";

function workflowDelCiDeTokens(): array
{
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));

    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow;
}

/** @return list<array<string, mixed>> */
function pasoDeInstalacionDelCi(string $job): array
{
    return array_values(array_filter(
        workflowDelCiDeTokens()['jobs'][$job]['steps'],
        fn (array $paso): bool => str_starts_with((string) ($paso['name'] ?? ''), 'Instalar dependencias')
            && str_contains((string) ($paso['run'] ?? ''), 'composer install')
            && ! array_key_exists('working-directory', $paso),
    ));
}

it('«tests» y «e2e» instalan el proyecto en un solo paso que corre en todos los eventos', function (string $job) {
    $pasos = pasoDeInstalacionDelCi($job);

    expect($pasos)->toHaveCount(1, "«{$job}» debe tener un único paso de instalación del proyecto")
        ->and($pasos[0]['name'])->toBe(PASOS_DE_INSTALACION_DEL_CI[$job])
        ->and(array_key_exists('if', $pasos[0]))->toBeFalse("la instalación de «{$job}» no puede saltarse en pull_request");
})->with(array_keys(PASOS_DE_INSTALACION_DEL_CI));

it('un PR desde un fork nunca recibe el token de composer y sin token la instalación se corta', function (string $job) {
    $paso = pasoDeInstalacionDelCi($job)[0];
    $run = (string) $paso['run'];

    $error = strpos($run, '::error::Falta COMPOSER_GH_TOKEN');
    $instala = strpos($run, 'composer install');

    expect($paso['env']['COMPOSER_GH_TOKEN'] ?? null)->toBe(EXPRESION_TOKEN_MISMO_REPO, "«{$job}» entrega el token con otra condición")
        ->and($error)->not->toBeFalse("«{$job}» no avisa cuando falta el token")
        ->and($error)->toBeLessThan($instala);

    $tramo = substr($run, 0, $instala);
    $else = strrpos(substr($tramo, 0, $error), 'else');
    $siToken = strpos($tramo, 'if [ -n "$COMPOSER_GH_TOKEN" ]; then');
    $corte = strpos($tramo, 'exit 1', $error);

    expect($siToken)->not->toBeFalse("«{$job}»: falta el if del token")
        ->and($else)->not->toBeFalse("«{$job}»: el aviso no está en la rama else del token")
        ->and($siToken)->toBeLessThan($else)
        ->and($corte)->not->toBeFalse("«{$job}»: el aviso no corta la instalación con exit 1")
        ->and(preg_match('/^\s*fi\s*$/m', substr($tramo, $error, $corte - $error)))->toBe(0, "«{$job}»: el exit 1 está fuera de la rama del aviso");
})->with(array_keys(PASOS_DE_INSTALACION_DEL_CI));

it('ningún paso entrega el token a un pull_request salvo la instalación acotada', function () {
    $workflow = workflowDelCiDeTokens();

    expect(str_contains(json_encode($workflow['env'] ?? []) ?: '', 'secrets.COMPOSER_GH_TOKEN'))->toBeFalse('el workflow expone el token a todos los jobs');

    $todo = json_encode($workflow, JSON_UNESCAPED_SLASHES) ?: '';
    expect(str_contains($todo, 'toJSON(secrets)'))->toBeFalse('el workflow vuelca todos los secretos')
        ->and(preg_match('/secrets\s*\[/', $todo))->toBe(0, 'el workflow lee secretos por índice');

    foreach ($workflow['jobs'] as $nombre => $job) {
        expect($job['secrets'] ?? null)->not->toBe('inherit', "{$nombre} hereda todos los secretos");

        $sinPasos = $job;
        unset($sinPasos['steps']);

        expect(str_contains(json_encode($sinPasos) ?: '', 'secrets.COMPOSER_GH_TOKEN'))->toBeFalse("{$nombre} usa el token fuera de un paso");

        foreach ($job['steps'] ?? [] as $paso) {
            if (! str_contains(json_encode($paso, JSON_UNESCAPED_SLASHES) ?: '', 'secrets.COMPOSER_GH_TOKEN')) {
                continue;
            }

            $valor = (string) ($paso['env']['COMPOSER_GH_TOKEN'] ?? '');
            $esInstalacion = ($paso['name'] ?? null) === (PASOS_DE_INSTALACION_DEL_CI[$nombre] ?? false);
            $permitido = $esInstalacion ? $valor === EXPRESION_TOKEN_MISMO_REPO : $valor === EXPRESION_TOKEN_FUERA_DE_PR;
            $copia = $paso;
            unset($copia['env']['COMPOSER_GH_TOKEN']);
            $otraReferencia = str_contains(json_encode($copia, JSON_UNESCAPED_SLASHES) ?: '', 'secrets.COMPOSER_GH_TOKEN');

            expect($permitido && ! $otraReferencia)
                ->toBeTrue("{$nombre}: «".($paso['name'] ?? '?').'» entrega el token a un pull_request o lo lee por otra vía');
        }
    }
});

it('ci.yml ya no promete que las PR nunca reciben el token y explica la regla nueva', function () {
    $texto = (string) file_get_contents(base_path('.github/workflows/ci.yml'));

    expect(str_contains($texto, 'Nunca reciben el token'))->toBeFalse('quedó el comentario falso sobre el token en las PR')
        ->and(substr_count($texto, 'El token de Composer llega a las ramas de este repositorio, PR incluidas, y nunca a un fork.'))->toBe(2);
});

it('la credencial de composer viaja por COMPOSER_AUTH y no se escribe en disco', function (string $job) {
    $run = (string) pasoDeInstalacionDelCi($job)[0]['run'];

    expect(str_contains($run, 'export COMPOSER_AUTH='))->toBeTrue("«{$job}» no pasa la credencial por COMPOSER_AUTH")
        ->and(str_contains($run, 'composer config --global github-oauth'))->toBeFalse("«{$job}» escribe la credencial en el auth.json global")
        ->and(strpos($run, 'export COMPOSER_AUTH='))->toBeLessThan(strpos($run, 'composer install'))
        ->and(str_contains($run, 'grep -rqF -- "$COMPOSER_GH_TOKEN" vendor'))->toBeTrue("«{$job}» perdió la guardia del token en vendor")
        ->and(strpos($run, 'grep -rqF -- "$COMPOSER_GH_TOKEN" vendor'))->toBeGreaterThan(strpos($run, 'composer install'));
})->with(array_keys(PASOS_DE_INSTALACION_DEL_CI));
```

**Rojo.** Se corre antes de cambiar `ci.yml`. Fallan las pruebas 1, 2, 3 y 4 (la del comentario). La 3 falla porque el paso «push/manual confiable» declara `${{ secrets.COMPOSER_GH_TOKEN }}` sin condición. La última, la de `COMPOSER_AUTH`, pasa antes y protege la guardia de `vendor`.

```
~/bin/carga-segura pb-ci-rojo -- env TEST_AISLADO_MOTOR=postgres ./tools/dev/test-aislado.sh ci_token tests/Feature/CiTokenDeComposerSoloMismoRepoTest.php
```

**Verificación:**

```
~/bin/carga-segura pb-ci-1 -- env TEST_AISLADO_MOTOR=postgres ./tools/dev/test-aislado.sh ci_token tests/Feature/CiTokenDeComposerSoloMismoRepoTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php
```

```
~/bin/carga-segura pb-ci-auth -- bash tools/ci/probar-auth-composer.sh
```

```
~/bin/carga-segura pb-ci-pint -- ./vendor/bin/pint --test
```

`probar-auth-composer.sh` tiene que terminar con `auth OK` y salir con 0. Pint revisa el árbol entero, como el CI; en la base pasa limpio, comprobado.

**Commit:** con `git commit --only -- .github/workflows/ci.yml tools/ci/probar-auth-composer.sh tests/Feature/CiTokenDeComposerSoloMismoRepoTest.php` y el mensaje `fix(ci): el token de composer llega a los PR del mismo repositorio y nunca a un fork`. Sin push: lo hace el arquitecto después de la revisión.

## Fuera de alcance

- **Los PR de Dependabot.** No reciben secretos de Actions y el repositorio no tiene secretos de Dependabot, así que con este cambio caen en el `::error::`. Hoy ya fallan con 404, así que no es una regresión. Cargar el token también en Dependabot lo expondría a código de terceros (plugins y scripts de un paquete actualizado) durante `composer install`. Lo decide César.
- Crear o rotar el secreto `COMPOSER_GH_TOKEN`. Recomendaciones a César, que también van en `reporte.md`:
  - que el secreto sea un PAT de grano fino con solo `contents: read` sobre `hefesto-laravel-shared`, `-ui` y `-candados`;
  - que revise qué apps o bots tienen escritura en `Hefesto-spa/portafolio-backend`.
- El chequeo «Verificar versiones fijadas del núcleo» de `supply-chain.yml`, que tiene dev-9c en el scaffold.
- El paso `Pest` y cualquier otro workflow.

## Verificación final

```
~/bin/carga-segura pb-ci-final -- env TEST_AISLADO_MOTOR=postgres ./tools/dev/test-aislado.sh ci_token tests/Feature tests/Unit
~/bin/carga-segura pb-ci-pintf -- ./vendor/bin/pint --test
~/bin/carga-segura pb-ci-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura pb-ci-rtf -- red-team-fuzzer --base 6ea8958 .
~/bin/carga-segura pb-ci-upd -- universal-pattern-detector --with-semgrep .
```

`phpstan.neon` analiza solo `app` y `tools`. PHPStan protege que nada más se rompa, pero no cuenta como evidencia sobre la prueba nueva. `red-team-fuzzer` (con `--base`) y `universal-pattern-detector` están en el PATH; el arquitecto lo comprobó.

**Cierre remoto (lo hace el arquitecto, no el constructor):**
1. Después del APROBADO, el arquitecto hace push de la rama y abre un PR hacia `develop`.
2. El criterio es el run de `ci.yml` cuyo `headSha` es el HEAD. En ese run, `Pint + Pest › Instalar dependencias` y `Playwright E2E › Instalar dependencias PHP` tienen que terminar con `success`.
3. Lo demás del job se informa aparte, porque puede fallar por causas ajenas.

## Respuesta a la crítica del plan (Opus, cuarta)

Se aceptan las 4 objeciones:

1. El riesgo sube frente a actores sin permiso `workflows` y se acepta, con recomendaciones a César.
2. El paso `Pest` tiene que tener la expresión exacta.
3. Hay una prueba con el comentario literal nuevo, que aparece dos veces, y con la ausencia del comentario falso.
4. El `else` queda atado al `if` del token.

## Respuesta a la crítica del plan (Opus, tercera)

Se aceptan las 6 objeciones:

1. El `run` es literal y se borran los comentarios que quedan falsos.
2. La prueba 3 rechaza `toJSON(secrets)`, `secrets[…]` y `secrets: inherit`.
3. El riesgo está justificado con el argumento correcto y el vector aceptado.
4. La verificación final corre `tests/Feature tests/Unit`.
5. El rojo dice que fallan las pruebas 1, 2 y 3.
6. Se ajusta también el encabezado de `probar-auth-composer.sh`.

## Respuesta a la crítica del plan (Opus, segunda)

Se aceptan las 6 objeciones y la nota:

1. `probar-auth-composer.sh` reconoce la tercera forma de declarar el token y entra en la verificación.
2. Se corre Pint sobre el árbol en la verificación y en la verificación final.
3. La prueba 2 exige que el `::error::` esté en la rama `else`, seguido de un `exit 1` dentro de esa misma rama.
4. La prueba 4 exige que se conserve la guardia del token en `vendor`, después de la instalación.
5. La comprobación previa cubre todas las funciones y constantes globales de la prueba.
6. El cierre remoto exige los dos jobs.

Nota: el cambio de comportamiento en push y manual se anota en `reporte.md`.

## Respuesta a la crítica del plan (Opus, primera)

Se aceptan las 9 objeciones:

1. Filtro por nombre y sin `working-directory`.
2. `::error::` antes de `composer install`.
3. Referencia a calify fijada en `a3cb897`.
4. Se conserva `COMPOSER_AUTH` y no se escribe nada en disco.
5. Dependabot queda en «Fuera de alcance» como decisión de César.
6. El comentario de avisos va pegado a `policy.advisories.block`.
7. La prueba 3 recorre cada paso serializado.
8. Se comprobó el secreto de la organización y el cierre es explícito.
9. Se corrigieron los rangos de línea y se aclaró qué cubre PHPStan.

PLAN_LISTO
