# import-ci-uv — el job «Pint + Pest» de ci.yml instala uv para los tests del importador

Repo: hefesto-scaffold, rama `feature/scaffold-import` (PR #141), worktree actual. Solo commits locales.

## Diagnóstico
- `.github/workflows/ci.yml:23-162` (job `tests`, «Pint + Pest») corre toda la suite Pest (`:162`) y no instala `uv`.
- `tests/Pest.php:58-70` (`seOmitePorHerramientaAusente`) con `CI=true` lanza «En CI falta «uv»» en vez de omitir. Lo usan,
  entre otros, `OrigenYPuenteTest` (~:223), `ComandoImportTest` (~:111) y los e2e de `ImportadorUniversalTest`.
  Resultado esperado en el CI: Pest rojo.
- `data-py.yml:48-52` ya instala uv con `astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3`,
  `version: "0.13.8"`.
- `ci.yml` también viaja a los proyectos generados, que no llevan el importador (se excluye al copiar data-py), así que
  ahí el paso no debe correr.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es un cambio de configuración o un endurecimiento puntual (un paso de CI, una condición de filtro y tests).
Introducir una abstracción (Strategy para filtros, Template Method para workflows) agregaría indirección sin un segundo caso
que la justifique. Se sigue el estilo existente del archivo.

## Tarea 1 — paso «Instalar uv» en el job tests
En `ci.yml`, job `tests`, inmediatamente antes del paso `- name: Pest` (`:161`), agregar:
```yaml
      # Los tests del importador (scaffold import) llaman a data-py con `uv run --locked --extra importer`;
      # en CI no se omiten (tests/Pest.php), así que uv tiene que estar. Misma versión y pin que data-py.yml.
      # Los proyectos generados no traen el importador: ahí el paso no corre.
      - name: Instalar uv
        if: hashFiles('data-py/src/hefesto_data/importer/**') != ''
        uses: astral-sh/setup-uv@68559e99cc807c1eb7e9238fd43a15bba460eec2 # v10.3.3
        with:
          version: "0.13.8"
          enable-cache: true
          cache-dependency-glob: data-py/uv.lock
```
Test de aceptación nuevo `tests/Generador/Importador/CiInstalaUvTest.php` (rojo antes del cambio):
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/** El job «Pint + Pest» corre los tests del importador, que en CI exigen uv (tests/Pest.php). */
function pasosDelJob(string $workflow, string $job): array
{
    $yaml = Yaml::parseFile(dirname(__DIR__, 3).'/.github/workflows/'.$workflow);

    return $yaml['jobs'][$job]['steps'];
}

it('instala uv antes de Pest con el mismo pin y versión que data-py.yml', function (): void {
    $pasos = pasosDelJob('ci.yml', 'tests');
    $nombres = array_map(fn (array $p): string => (string) ($p['name'] ?? ''), $pasos);
    $iUv = array_search('Instalar uv', $nombres, true);
    $iPest = array_search('Pest', $nombres, true);

    expect($iUv)->toBeInt()->and($iPest)->toBeInt()->and($iUv)->toBeLessThan($iPest);

    $referencia = collect(pasosDelJob('data-py.yml', 'calidad'))->firstWhere('name', 'Instalar uv');
    expect($referencia)->not->toBeNull()
        ->and($pasos[$iUv]['uses'])->toBe($referencia['uses'])
        ->and($pasos[$iUv]['with']['version'])->toBe($referencia['with']['version']);
});

it('el paso de uv solo corre donde existe el importador', function (): void {
    $paso = collect(pasosDelJob('ci.yml', 'tests'))->firstWhere('name', 'Instalar uv');

    expect($paso['if'] ?? null)->toBe("hashFiles('data-py/src/hefesto_data/importer/**') != ''");
});
```
El job de `data-py.yml` es `calidad`.
Si `symfony/yaml` no está disponible en `require-dev`, usar el parser YAML que ya usen otros tests del repo
(buscar `Yaml::parse` en `tests/`); no agregar dependencias.

Verificación:
- rojo: `bash $S/verificar.sh import-ci-uv 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/CiInstalaUvTest.php'`
- verde: `bash $S/verificar.sh import-ci-uv 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/CiInstalaUvTest.php'`
- `bash $S/verificar.sh import-ci-uv 1 'actionlint .github/workflows/ci.yml'` (si actionlint no está, registrar
  `python3 -c "import yaml; yaml.safe_load(open(\".github/workflows/ci.yml\"))"`).

## Tarea 2 — cierre
Una suite a la vez, todas salida 0, cada una con `bash $S/verificar.sh import-ci-uv 2 '<cmd>'` y luego `final`:
- `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` (confirma que el ci.yml de los proyectos generados
  sigue pasando sus candados y comparaciones).
- `./vendor/bin/phpstan analyse --memory-limit=2G`
- `php vendor/bin/pint --test generador tests`
- Simulación de CI de los tests del importador: `CI=true php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador`
  con uv en el PATH (debe pasar; prueba que con uv presente no hay otra herramienta faltante).

## Fuera de alcance
Otros jobs y workflows, `data-py.yml`, cambiar `seOmitePorHerramientaAusente`, Trivy. Nunca push, PR ni CI.

PLAN_LISTO
