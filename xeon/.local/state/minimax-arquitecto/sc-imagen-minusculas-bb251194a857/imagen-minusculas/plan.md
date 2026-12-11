# Plan: la imagen del despliegue va en minúsculas (scaffold)

## Objetivo
Tras el release #216, el workflow «Despliegue» de main (b23ebfca) murió en «Construir la imagen» con
`invalid tag "ghcr.io/Graneros-Municipalidad/scaffold-laravel-filament-pwa:latest": repository name must be lowercase`.
Ese desplegar.yml también lo heredan los sistemas generados. Se aplica el mismo arreglo que ya está en
paginaweb-graneros (develop) y ferias-api-graneros: `IMAGEN` se calcula en minúsculas con un paso que escribe en
`GITHUB_ENV`, sin cambiar nada más del despliegue.

## Diagnóstico
- `.github/workflows/desplegar.yml:38` (`env:` global) y `:211` (`env:` del paso «Desplegar y verificar» del job
  `desplegar`) usan `IMAGEN: ghcr.io/${{ github.repository }}`.
- `construir` usa `${{ env.IMAGEN }}` (`:124-125`, `:139`, `:153`, `:163-164`). `desplegar` usa `$IMAGEN` en su
  script (`:249` en adelante).
- Una variable escrita en `GITHUB_ENV` queda como `env.IMAGEN` y como `$IMAGEN` en los pasos siguientes del MISMO job.
- `tests/Feature/WorkflowDeDespliegueTest.php:52-56` prohíbe que el workflow diga `graneros`, `paginaweb` o
  `municipal`: el comentario nuevo es genérico.

## Patrones de diseño (Refactoring Guru)
No aplica: es un ajuste de workflow, el mismo de paginaweb-graneros.

## Entorno
- PHP: envoltorio `/tmp/pest-privado-develop-verde/bin/php` (8.5). Todo `php`, `composer` y `git commit` va con
  `PATH=/tmp/pest-privado-develop-verde/bin:$PATH`.
- Al empezar, `PATH=/tmp/pest-privado-develop-verde/bin:$PATH composer install --no-interaction`. Las credenciales
  de Composer son las del usuario y no se imprimen. Si falla por autenticación: `bloqueo.md` y detenerse. Nunca
  copiar `vendor/`.
- Sin Docker. Los tests de abajo leen YAML: no necesitan base de datos.

## Reglas para el constructor
- Sin push ni PR. No tocar `.env`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Commit con `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Si un archivo es nuevo, antes `git add -N <archivo>`. Mensaje en español y sin atribución a IA. Nunca `--no-verify`.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh imagen-minusculas <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar: si un comando sale mal, se corrige y se repite EL MISMO comando.
- No se quita ni se debilita ninguna aserción existente. Si un test existente depende de la posición de un paso
  (por ejemplo, «el primer paso de construir es Exigir CI verde») o del literal viejo, se actualiza para exigir lo
  mismo con el paso nuevo delante, y se anota en `reporte.md` con el porqué.
- Prohibido subir `CARGA_MAX_*` y usar `pkill -f`.

## Tarea 1: `IMAGEN` se calcula en minúsculas en los dos jobs

### Test de aceptación
Archivo nuevo `tests/Unit/ImagenEnMinusculasTest.php`:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

// Si el dueño del repositorio tiene mayúsculas, github.repository las trae
// y buildx rechaza el nombre: la imagen se nombra en minúsculas.

function flujoDeDespliegue(): array
{
    return Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');
}

it('ningún env: arma la imagen con github.repository tal cual', function (): void {
    $texto = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');

    expect($texto)->not->toContain('ghcr.io/${{ github.repository }}');
});

it('ningún env: global, de job ni de paso declara IMAGEN', function (): void {
    $flujo = flujoDeDespliegue();
    $con = [];
    if (array_key_exists('IMAGEN', $flujo['env'] ?? [])) {
        $con[] = 'env global';
    }
    foreach ($flujo['jobs'] as $nombre => $job) {
        if (array_key_exists('IMAGEN', $job['env'] ?? [])) {
            $con[] = "job {$nombre}";
        }
        foreach ($job['steps'] ?? [] as $i => $paso) {
            if (array_key_exists('IMAGEN', $paso['env'] ?? [])) {
                $con[] = "{$nombre}, paso {$i}";
            }
        }
    }

    // Un env: de paso o de job tapa lo escrito en GITHUB_ENV.
    expect($con)->toBe([]);
});

it('construir y desplegar fijan IMAGEN en minúsculas antes de usarla', function (string $job): void {
    $pasos = flujoDeDespliegue()['jobs'][$job]['steps'];

    $fija = null;
    $primerUso = null;
    foreach ($pasos as $i => $paso) {
        $texto = json_encode($paso, JSON_UNESCAPED_SLASHES);
        if ($fija === null && str_contains((string) ($paso['run'] ?? ''), 'IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}')) {
            $fija = $i;
            continue;
        }
        if ($primerUso === null && (str_contains($texto, 'env.IMAGEN') || str_contains($texto, '${IMAGEN}') || str_contains($texto, '$IMAGEN'))) {
            $primerUso = $i;
        }
    }

    expect($fija)->not->toBeNull("{$job}: falta el paso que fija IMAGEN en minúsculas")
        ->and($primerUso)->not->toBeNull("{$job}: no se encontró dónde se usa IMAGEN")
        ->and($fija)->toBe(0)
        ->and($pasos[$fija])->not->toHaveKey('if')
        ->and($fija)->toBeLessThan($primerUso)
        ->and($pasos[$fija]['shell'] ?? null)->toBe('bash')
        ->and($pasos[$fija]['run'])->toContain('>> "$GITHUB_ENV"');
})->with(['construir', 'desplegar']);
```

### Cambio
En `.github/workflows/desplegar.yml`:
1. Quitar `IMAGEN: ghcr.io/${{ github.repository }}` del `env:` global (`:38`). `SHA` se queda.
2. Quitar `IMAGEN: ghcr.io/${{ github.repository }}` del `env:` del paso «Desplegar y verificar» (`:211`).
3. En el índice 0 de `steps` de los dos jobs (en `construir`, antes de «Exigir CI verde para este commit»; en
   `desplegar`, antes de «Desplegar y verificar»), sin `if:` ni `working-directory`:
```yaml
      # Si el dueño del repositorio tiene mayúsculas, github.repository las trae
      # y buildx rechaza el nombre: la imagen va en minúsculas.
      - name: Nombre de la imagen en minúsculas
        shell: bash
        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"
```
4. Correr todos los tests que leen workflows (lista de abajo). Un fallo de entorno en `tests/Generador/**` se anota
   en `bloqueo.md` sin tocar el paso para esquivarlo. Un fallo por otra causa también va a `bloqueo.md`.

### Verificación
- Rojo, con el test escrito y ANTES de editar el workflow:
  `verificar.sh imagen-minusculas 1 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/ImagenEnMinusculasTest.php --fail-on-skipped'`.
  Tienen que fallar los 4 tests: el literal, los `env:`, `construir` y `desplegar`.
- Verde: el mismo comando, sin `--rojo`.
- Los que leen workflows:
  `verificar.sh imagen-minusculas 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest --fail-on-skipped tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/AssetsDeFilamentEnLaImagenTest.php tests/Feature/ComposerEnElBuildTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/LimpiezaGhcrTest.php'`.
  Sin fallos ni omitidos.
- Pint: primero `PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint tests/Unit/ImagenEnMinusculasTest.php` (sin registrar), después
  `verificar.sh imagen-minusculas 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --test tests/Unit/ImagenEnMinusculasTest.php'`.
- actionlint sin hallazgos nuevos respecto de develop:
  `verificar.sh imagen-minusculas 1 'timeout 120 bash .superpowers/minimax/imagen-minusculas/actionlint-sin-nuevos.sh'`.

### Commit
`fix(cd): la imagen del despliegue se nombra en minúsculas`, con `.github/workflows/desplegar.yml`,
`tests/Unit/ImagenEnMinusculasTest.php` y los tests existentes que se hayan ajustado.

## Verificación final
- `verificar.sh imagen-minusculas final 'red-team-fuzzer --base origin/develop .'`
- `verificar.sh imagen-minusculas final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `.superpowers/minimax/imagen-minusculas/reporte.md` con lo hecho, los tests ajustados con su porqué y
  `git log --oneline origin/develop..HEAD`.

## Fuera de alcance
El resto de los workflows, el Dockerfile y el script de despliegue.

## Crítica del plan
Se sella con `ARQ_CRITICA_PLAN=0`: es el mismo plan que se criticó y aprobó para paginaweb-graneros
(`imagen-minusculas-r2`, Opus) y su CI salió en verde. Codex no tiene cuota hasta las ~15:49 y gemini está vetado.

PLAN_LISTO
