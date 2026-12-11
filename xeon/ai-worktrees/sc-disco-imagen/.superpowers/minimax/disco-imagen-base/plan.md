# Plan: la imagen base cabe en el runner hospedado de GitHub

## Objetivo
El release #216 (develop→main, Laravel 13.44.1, CVE-2026-142610) y develop d6e1507d tienen rojo el job
«Construir, probar y escanear» de `.github/workflows/imagen-base.yml`. El runner hospedado de GitHub se queda
sin disco. Hasta el 29-nov ese job corría en el Xeon y pasaba. Desde el 2-dic el CI va en GitHub (orden de César:
«nada de carga en este xeon … todo por github»). Hay que liberar disco antes de construir, sin tocar nada más.

## Diagnóstico
- Corridas 47311299691 (develop, 4-dic 09:57) y job 145115681466 (PR #216): falla la anotación
  `System.IO.IOException: No space left on device : '/home/runner/actions-runner/cached/…/_diag/Worker_….log'`.
- Historial: «Imagen base» pasó el 23, 26, 27 y 29-nov (en el Xeon) y falla el 2 y el 4-dic (`ubuntu-latest`).
- `imagen-base.yml:35-53`: el job `construir` corre `tools/dev/imagen-base.sh all`, que construye, prueba y escanea
  con Trivy. Necesita más que los ~14 GB libres de un runner estándar.
- El job `publicar` (`:55` en adelante) también construye: aplica la misma limpieza.

## Patrones de diseño (Refactoring Guru)
No aplica: es un paso de workflow.

## Entorno
- PHP 8.5 por el envoltorio `/tmp/pest-privado-develop-verde/bin/php`. Todo `php`, `composer` y `git commit` va con
  `PATH=/tmp/pest-privado-develop-verde/bin:$PATH`.
- Al empezar, `PATH=/tmp/pest-privado-develop-verde/bin:$PATH composer install --no-interaction`. Las credenciales
  de Composer son las del usuario y no se imprimen. Si falla por autenticación: `bloqueo.md` y detenerse.
  Nunca copiar `vendor/`.
- Sin Docker.

## Reglas para el constructor
- Sin push ni PR. No tocar `.env`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Commit con `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -- <rutas>`.
  Si un archivo es nuevo, antes `git add -N <archivo>`. Mensaje en español y sin atribución a IA. Nunca `--no-verify`.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh disco-imagen-base <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar: si un comando sale mal, se corrige y se repite EL MISMO comando.
- No se quita ni se debilita ninguna aserción existente.
- Prohibido subir `CARGA_MAX_*` y usar `pkill -f`.

## Tarea 1: liberar disco antes de construir, solo en el runner hospedado

### Test de aceptación
Archivo nuevo `tests/Feature/ImagenBaseLiberaDiscoTest.php`:
```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

// El runner hospedado de GitHub trae ~14 GB libres y la imagen base (construir +
// probar + Trivy) no cabe: «No space left on device» desde que el CI dejó el Xeon.

it('los jobs que construyen la imagen base liberan disco antes de preparar buildx, solo en GitHub', function (string $job): void {
    $flujo = Yaml::parseFile(base_path('.github/workflows/imagen-base.yml'));
    $pasos = $flujo['jobs'][$job]['steps'];

    $libera = null;
    $buildx = null;
    foreach ($pasos as $i => $paso) {
        if ($libera === null && ($paso['name'] ?? '') === 'Liberar disco del runner hospedado') {
            $libera = $i;
        }
        if ($buildx === null && str_starts_with((string) ($paso['uses'] ?? ''), 'docker/setup-buildx-action@')) {
            $buildx = $i;
        }
    }

    expect($libera)->not->toBeNull("{$job}: falta el paso que libera disco")
        ->and($buildx)->not->toBeNull()
        ->and($libera)->toBeLessThan($buildx)
        ->and($pasos[$libera]['if'] ?? null)->toBe("runner.environment == 'github-hosted'")
        ->and($pasos[$libera])->not->toHaveKey('uses');

    $run = (string) $pasos[$libera]['run'];
    expect($run)->toContain('set -euo pipefail')
        ->and($run)->toMatch('#^\s*sudo rm -rf\b[^\n]*\s/usr/share/dotnet\b#m')
        ->and($run)->toMatch('#^\s*sudo rm -rf\b[^\n]*\s/usr/local/lib/android\b#m')
        ->and(substr_count($run, 'df -h /'))->toBe(2);
})->with(['construir', 'publicar']);
```

### Cambio
En `.github/workflows/imagen-base.yml`, en los jobs `construir` y `publicar`, agregar justo antes de «Preparar la
construcción» (`docker/setup-buildx-action`) este paso. No se usa una acción de terceros: es `run` propio.
```yaml
      # El runner hospedado trae ~14 GB libres y la imagen base (construir, probar y
      # escanear con Trivy) no cabe. Se borran SDK que este job no usa. En el Xeon no corre.
      - name: Liberar disco del runner hospedado
        if: runner.environment == 'github-hosted'
        run: |
          set -euo pipefail
          df -h /
          sudo rm -rf /usr/share/dotnet /usr/local/lib/android /opt/ghc /usr/local/.ghcup /opt/hostedtoolcache/CodeQL
          sudo docker image prune --all --force
          df -h /
```
Además, en `construir`, justo después de «Construir, probar y escanear»:
```yaml
      - name: Disco al terminar
        if: always() && runner.environment == 'github-hosted'
        run: |
          df -h /
          docker system df
```
Después, correr los tests que leen workflows con la lista
`grep -rlE 'imagen-base\.yml|\.github/workflows' tests --include=*.php | grep -v ImagenBaseLiberaDiscoTest | sort -u`.
Un fallo de entorno en `tests/Generador/**` se anota en `bloqueo.md`: no se cambia el paso para esquivarlo.
Si alguno falla por el paso nuevo (por ejemplo, porque exige `set -euo pipefail`, un orden de pasos o que todo `run` sea de una
línea), se ajusta el paso nuevo para cumplirlo. El test existente no se toca. Si eso no alcanza: `bloqueo.md`.

### Verificación
- Rojo, con el test escrito y ANTES de editar el workflow:
  `verificar.sh disco-imagen-base 1 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/ImagenBaseLiberaDiscoTest.php --fail-on-skipped'`
  Tienen que fallar los 2 casos.
- Verde: el mismo comando, sin `--rojo`.
- Los que leen workflows:
  `verificar.sh disco-imagen-base 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Feature/ImagenBaseLiberaDiscoTest.php <lista literal del grep>'`.
  Sin fallos. Si alguno se omite, se anota su mensaje.
- Antes, formatear con `PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint tests/Feature/ImagenBaseLiberaDiscoTest.php` (sin registrar). Después:
  `verificar.sh disco-imagen-base 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --test tests/Feature/ImagenBaseLiberaDiscoTest.php'`
- actionlint sin hallazgos nuevos (en develop ya hay 2 SC2155 que no son de esta tarea):
  `verificar.sh disco-imagen-base 1 'bash .superpowers/minimax/disco-imagen-base/actionlint-sin-nuevos.sh'`

### Commit
`fix(ci): la imagen base libera disco en el runner hospedado antes de construir` con
`.github/workflows/imagen-base.yml` y `tests/Feature/ImagenBaseLiberaDiscoTest.php`.

## Verificación final
- `verificar.sh disco-imagen-base final 'red-team-fuzzer --base origin/develop .'`
- `verificar.sh disco-imagen-base final 'universal-pattern-detector --with-semgrep --base origin/develop .'`
- `reporte.md` con lo hecho y `git log --oneline origin/develop..HEAD`.

## Criterio del arquitecto después de publicar
En el PR, el job «Construir, probar y escanear» tiene que salir en verde y mostrar los dos `df -h` y el «Disco al
terminar». Si sigue fallando por disco, se escribe `bloqueo.md` con esas salidas y no se toca `imagen-base.sh` ni el
driver de buildx sin replanificar.

## Fuera de alcance
- `tools/dev/imagen-base.sh`, el Dockerfile y el resto de los workflows.
- Volver a llevar el job al Xeon.

## Respuesta a la crítica (opus, ronda 1)
Apliqué las 5 objeciones:
1. la lista de tests sin duplicar el archivo nuevo;
2. aserciones sobre lo que el paso ejecuta de verdad;
3. el paso «Disco al terminar» y un plan B en `bloqueo.md`;
4. `base_path`;
5. Pint antes de `--test`.

Se sella con `ARQ_CRITICA_PLAN=0`, porque Codex no tiene cupo muni y gemini está vetado por el problema del token.

PLAN_LISTO
