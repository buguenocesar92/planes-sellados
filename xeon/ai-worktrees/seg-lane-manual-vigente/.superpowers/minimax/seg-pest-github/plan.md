# seg-pest-github — El job de Pest entra en el tope en runners de GitHub (2 vCPU)

Worktree `/home/cesar/ai-worktrees/seg-ci-github`, rama `fix/ci-en-github`, base = HEAD (seg-ci-github ya aprobado y confirmado). Sin push.

## Diagnóstico

Con `RUNNER_CI=github`, el job `tests` («Pint + Pest») del PR #409 (run 46818719708, job 143248403269) corrió en `ubuntu-latest`. Para un repo privado ese runner es de 2 vCPU, así que el paso «Pest» queda en `procesos=2` (`.github/workflows/ci.yml` ~405).

El paso «Pest» arrancó a las 05:47:23 y GitHub lo canceló a las 06:16:00, por el tope `timeout-minutes: ${{ vars.RUNNER_CI == 'xeon' && 50 || 30 }}` (`ci.yml:263`). No hubo ningún test fallido: el log muestra puntos hasta el último minuto, cada vez más espaciados, porque estaba en la cola de los archivos lentos (demo).

`tests/Feature/TopeDelJobDePestEnElCiTest.php:13-23` exige hoy que GitHub tenga ≤ 30. Ese supuesto venía de runners de 4 vCPU (comentario en `ci.yml:255-262`) y ya no vale.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es un valor de configuración y su test de contrato.

## Docker permitido

Solo para la base y Redis de prueba, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Tarea 1 — Tope de 55 minutos en GitHub

**Cambios:**
- En `ci.yml`, job `tests`: `timeout-minutes: ${{ vars.RUNNER_CI == 'xeon' && 50 || 55 }}`.
- Actualizar el comentario de `ci.yml:255-262` con la medición nueva: el 2-dic, en `ubuntu-latest` (2 vCPU, repo privado de la organización), Pest pasó los 28 minutos sin fallos y lo cortó el tope de 30.
- No cambiar la cantidad de procesos ni otros jobs.

**Test** (actualizar `TopeDelJobDePestEnElCiTest.php`):
- En el Xeon, al menos 50 (sin cambio).
- En GitHub, entre 50 y 60, ambos inclusive. Sigue acotado: nunca sin tope ni por encima de 60.
- Actualizar el mensaje y el docblock con el motivo.

**Verificación** (el rojo primero, con el test actualizado antes de tocar `ci.yml`):
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-pest-github 1 [--rojo] '~/bin/carga-segura seg-cigh-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-github tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php'`

Commit: `ci(pest): tope de 55 minutos en runners de GitHub de 2 vCPU; con 30 la suite se cortaba sin fallos`.

## Verificación final

- `verificar.sh seg-pest-github final '~/bin/carga-segura seg-cigh-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-ci-github tests/Feature/TopeDelJobDePestEnElCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/ReleaseSinRepetirLaSuiteTest.php'`
- `verificar.sh seg-pest-github final 'red-team-fuzzer .'`
- `verificar.sh seg-pest-github final 'universal-pattern-detector --with-semgrep --todo tests/Feature/TopeDelJobDePestEnElCiTest.php'`

Sin suite completa, Playwright, PHPStan completo ni builds en local.

Reglas:
- `verificacion.txt` es de solo anexar.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.

## Fuera de alcance

- Repartir Pest en shards o en una matriz.
- Runners más grandes.
- Otros jobs.
- Push, PR y merge.

PLAN_LISTO
