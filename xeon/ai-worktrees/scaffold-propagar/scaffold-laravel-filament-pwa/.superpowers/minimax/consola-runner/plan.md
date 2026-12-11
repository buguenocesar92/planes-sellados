# Plan: el workflow «Consola» del preset elige runner igual que `ci.yml`

## Diagnóstico
`presets/inertia-react/archivos/.github/workflows/consola.yml` (job `consola`, clave `runs-on`, hoy `ubuntu-latest`)
ignora la variable de repositorio `RUNNER_CI`. Los jobs de `.github/workflows/ci.yml` (línea 46, job `tests`, y los
jobs `seguridad` y `e2e`) usan una expresión que manda el job a las VMs efímeras del Xeon cuando `RUNNER_CI == 'xeon'`
y a `ubuntu-latest` en PR desde forks. En la cuenta municipal los runners de GitHub no arrancan (límite de gasto), así
que en un sistema generado con `RUNNER_CI=xeon` el job «Consola» queda en cola para siempre mientras «CI» corre.
inventario-graneros ya lo corrigió en su copia con la misma expresión de `ci.yml`; el scaffold debe traer lo mismo para
que el archivo no diverja en el próximo `scaffold propagar`.

Desde el commit 5bfe94c el job instala PHP con setup-php y corre `composer install`, igual que «Pint + Pest» de
`ci.yml`, que ya corre en esas VMs.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar el valor de una clave YAML por la expresión que ya usa `ci.yml`, con su prueba.

## Tarea 1 — Prueba roja y `runs-on` de `consola.yml`

Archivos (y solo estos):
- `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php` (agregar UNA prueba al final; no tocar las existentes)
- `presets/inertia-react/archivos/.github/workflows/consola.yml`

### 1a. Prueba (agregarla tal cual al final del archivo, ANTES de tocar el YAML)

```php
it('elige runner con la misma expresión que ci.yml', function () {
    // En la cuenta municipal los runners de GitHub no arrancan: con RUNNER_CI=xeon
    // el CI corre en las VMs efímeras del Xeon. Si este workflow se queda en
    // `ubuntu-latest`, su job espera en cola para siempre mientras «CI» pasa.
    // Misma expresión, carácter por carácter: incluye la salida a GitHub para
    // las PR desde forks, que nunca deben tocar el runner propio.
    $ci = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    $consola = Yaml::parseFile(base_path('presets/inertia-react/archivos/.github/workflows/consola.yml'));

    $esperado = $ci['jobs']['tests']['runs-on'];

    expect($esperado)->toBeString()
        ->toContain("vars.RUNNER_CI == 'xeon'")
        ->toContain('github.event.pull_request.head.repo.full_name == github.repository');

    expect($consola['jobs']['consola']['runs-on'])->toBe($esperado);
    expect($consola['jobs']['consola']['timeout-minutes'] ?? null)->toBe(30);
});
```

Registrar el rojo (debe fallar solo la prueba nueva):

    bash $S/verificar.sh consola-runner 1 --rojo '~/bin/carga-segura consola-runner -- ./vendor/bin/pest tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php'

### 1b. Cambio en `consola.yml`
En el job `consola`:
- `runs-on:` pasa a ser EXACTAMENTE el valor de `.github/workflows/ci.yml` línea 46 (copiar el literal completo, sin
  comillas añadidas, igual que allí).
- Agregar debajo `timeout-minutes: 30` (como los jobs de `ci.yml`).
- Encima de `runs-on`, un comentario breve en español: mismo criterio que `ci.yml` (Xeon si `RUNNER_CI` vale `xeon`,
  GitHub si no; las PR desde forks van siempre a GitHub) y que volver a GitHub es borrar la variable, sin tocar el archivo.
No cambiar nada más: ni pasos, ni `on:`, ni `permissions:`, ni `concurrency:`.

### Verificación

    bash $S/verificar.sh consola-runner 1 '~/bin/carga-segura consola-runner -- ./vendor/bin/pest tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php tests/Generador/Nucleo/WorkflowsDePresetsSoloLecturaTest.php'

Salida esperada: 6 pruebas pasan, 0 fallan.

    bash $S/verificar.sh consola-runner final './vendor/bin/pint --test tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php'
    bash $S/verificar.sh consola-runner final '~/bin/carga-segura consola-runner -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh consola-runner final 'red-team-fuzzer .'
    bash $S/verificar.sh consola-runner final 'universal-pattern-detector --with-semgrep .'

Todas con código de salida 0. (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.)

### Criterios de aceptación
- La prueba nueva está tal cual y pasa; estaba en rojo antes del cambio (registrado con `--rojo`). Las 4 pruebas previas del archivo siguen intactas y en verde.
- Un solo commit local, en español y sin atribución a ninguna IA:
  `git commit --only -m "El workflow de la consola elige runner como ci.yml" -- presets/inertia-react/archivos/.github/workflows/consola.yml tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php`
  con cuerpo de 2-3 líneas con el porqué.
- Árbol limpio al terminar. NO hacer push.

## Fuera de alcance
- Publicar, tocar el PR #200 o fusionar (lo hace el arquitecto).
- `ci.yml` y demás workflows del árbol base; `.githooks`; archivos de entorno.
- Registrar el workflow en el despachador del Xeon o tocar ci-xeon.
- inventario-graneros u otro repo generado.

PLAN_LISTO
