# seg-ci-timeout-pest — el job «Pint + Pest» tiene 50 min en el Xeon

Rama `feature/ci-timeout-pest-xeon` desde `origin/develop` @ `59442a3e`. Sin push (lo hace el arquitecto).

## Diagnóstico

- `.github/workflows/ci.yml:261`: el job `tests` («Pint + Pest») declara `timeout-minutes: ${{ vars.RUNNER_CI == 'xeon' && 35 || 30 }}`.
- Con el Xeon cargado (carga ~30) el job pasó los 35 min y GitHub lo canceló sin ningún test fallido: #381 tres veces (29-nov), #374 una vez (job 141465833870, 19:42→20:18Z, 35 min exactos).
- El job de E2E (`ci.yml:501`) ya usa `${{ vars.RUNNER_CI == 'xeon' && 50 || 40 }}` por la misma razón (VM del Xeon rinde la mitad por hilo).
- Ningún test fija hoy el valor del job `tests`: `tests/Feature/PuertaDeAccesibilidadCiTest.php:81` solo exige que cada job declare un tope acotado (entero o `${{ … && N || M }}`). Nada impide que alguien lo baje de nuevo a 35.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: un número del workflow y un test que lo fija.

## Tarea 1 — Test que fija el tope del job `tests` en el Xeon

Archivo nuevo `tests/Feature/TopeDelJobDePestEnElCiTest.php` (usa `jobsDelCiDelSistema()` de `tests/Feature/PuertaDeAccesibilidadCiTest.php:25`, que Pest ya carga en la suite; si al correr solo este archivo la función no existe, leer el YAML igual que ella con `Symfony\Component\Yaml\Yaml::parseFile(base_path('.github/workflows/ci.yml'))` dentro del propio test, sin declarar otra función global con el mismo nombre):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * Con el Xeon cargado, «Pint + Pest» pasó los 35 minutos y GitHub lo canceló
 * sin ningún test fallido (#381 tres veces y #374 una, el 2026-11-29). Un job
 * cancelado deja el PR sin verde y obliga a relanzarlo a mano. El job de E2E ya
 * tiene 50 en el Xeon por la misma razón.
 */
it('el job de Pest tiene al menos 50 minutos en el Xeon y sigue acotado en GitHub', function () {
    /** @var array<string, mixed> $workflow */
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    $tope = $workflow['jobs']['tests']['timeout-minutes'] ?? null;

    expect($tope)->toBeString();
    expect(preg_match('/^\$\{\{\s*vars\.RUNNER_CI\s*==\s*\'xeon\'\s*&&\s*(\d+)\s*\|\|\s*(\d+)\s*\}\}$/', (string) $tope, $m))
        ->toBe(1, 'El tope del job «tests» dejó de ser `${{ vars.RUNNER_CI == \'xeon\' && N || M }}`: '.var_export($tope, true));
    expect((int) $m[1])->toBeGreaterThanOrEqual(50, 'En el Xeon el job «tests» necesita al menos 50 minutos.');
    expect((int) $m[2])->toBeLessThanOrEqual(30, 'En GitHub el job «tests» no necesita más de 30 minutos.');
});
```

Verificación (desde la raíz del worktree):
- ANTES del cambio del workflow (rojo): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-ci-timeout-pest 1 --rojo '~/bin/carga-segura seg-timeout-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-timeout tests/Feature/TopeDelJobDePestEnElCiTest.php'`
- Después de la Tarea 2, el mismo comando sin `--rojo` (verde), registrado como tarea 1.

## Tarea 2 — Subir el tope del job `tests` a 50 en el Xeon

`.github/workflows/ci.yml:261`: `timeout-minutes: ${{ vars.RUNNER_CI == 'xeon' && 50 || 30 }}`. Actualizar la última oración del comentario de arriba (líneas 254-260) para que diga que con el Xeon cargado el job llegó a 35 min y GitHub lo canceló sin tests fallidos (#381 y #374, 2026-11-29), y que 50 iguala al job de E2E. Nada más cambia en el workflow.

Verificación:
- `verificar.sh seg-ci-timeout-pest 2 '~/bin/carga-segura seg-timeout-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-timeout tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php'`
- `verificar.sh seg-ci-timeout-pest 2 'python3 -c "import yaml,sys; yaml.safe_load(open(\".github/workflows/ci.yml\"))"'`

Commits: Tarea 1 y 2 en un solo commit (el test sin el cambio queda rojo): `git commit --only -m "CI: Pint + Pest tiene 50 min en el Xeon; con el host cargado se cancelaba a los 35 sin tests fallidos" -- .github/workflows/ci.yml tests/Feature/TopeDelJobDePestEnElCiTest.php`.

## Verificación final

`verificar.sh seg-ci-timeout-pest final` con: el comando de la Tarea 2 (los dos tests de CI), `~/bin/carga-segura seg-timeout-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G tests/Feature/TopeDelJobDePestEnElCiTest.php`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. No hace falta la suite completa: el cambio no toca código de la app.

## Fuera de alcance

Cualquier otro job o timeout del workflow, otros workflows, código de la app, R9. Push, PR, merge.

## Crítica del plan

Plan mecánico (un número del workflow y un test); se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
