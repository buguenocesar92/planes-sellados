# workflow-token-sha-r3 — ci.yml excluye el grupo bancos al exigir `--fail-on-skipped`

Repo `hefesto-laravel-ui`, rama `bugfix/claude-workflow-token-sha` (PR #27). **Base: `eaa5283`** (lo construido por
`workflow-token-sha-r2`, aprobado en lo local). **Zona sensible** (CI con token). Construye **Codex** con la opción B:
un script determinista corre los `verificar.sh` y hace el commit. Revisa **Opus**. Rige la excepción de César del
4-dic (Copilot 402, Gemini sin cuota); la confirmación queda pendiente con Gemini.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- El CI del PR #27 sobre `eaa5283` (run 47316923316, job «Pint + PHPStan + Pest») salió 1: `31 skipped, 1665 passed`.
- Los saltados son las pruebas de navegador. Sin `.venv-a11y` no hay navegador, y la prueba lo dice: «la verificación
  se salta, no se da por hecha».
- Las 25 clases saltadas están todas en el grupo `bancos`, que corre con navegador real en `bancos-navegador.yml`.
- `ci.yml:60` ahora corre `./vendor/bin/pest --fail-on-incomplete --fail-on-skipped`. Esa línea la dejó así
  `workflow-token-sha-r2` y estaba mal planificada: un salto esperado hace caer el job.
- La verificación final local de r2 ya excluía el grupo (`--exclude-group=bancos`), pero en el Xeon hay `.venv-a11y`
  y por eso no saltó nada. Defecto del plan, no del constructor.
- Antes de r2, `ci.yml` corría Pest sin banderas: el grupo `bancos` se saltaba igual, solo que sin fallar. Excluirlo
  no le quita cobertura al CI.

Los bancos (run 47316923216) cayeron en `BotonEstadosNavegadorTest`, «con Livewire real: el doble clic…», por un
`TimeoutError` de 15 s. Es el flake conocido del #21 y no tiene que ver con este cambio: 579 de 580 pasaron. Va en
su propio carril (estabilizar la espera). Acá solo se vuelve a correr el job.

## Patrones de diseño (Refactoring Guru)

No aplica: es una línea de configuración de CI y su candado.

## Tarea 1 — ci.yml excluye el grupo bancos

**Archivos:** `.github/workflows/ci.yml` y `tests/WorkflowsSegurosTest.php`. Nada más.

1. **Primero el test (rojo).** En `tests/WorkflowsSegurosTest.php`, en el dataset del test
   `it('Pest corre en un solo paso, con su comando exacto, …')`, la línea
   `    'ci.yml' => ['ci.yml', 'Pest', './vendor/bin/pest --fail-on-incomplete --fail-on-skipped'],`
   pasa a ser
   `    'ci.yml' => ['ci.yml', 'Pest', './vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped'],`

   En el mismo test, después de `->and(trim((string) $conPest[0]['run']))->toBe($comando);`, agregar la aserción de
   que el paso no está condicionado (un `if: false` lo apagaría sin que el texto cambie):
   ```php
       expect(array_key_exists('if', $conPest[0]))->toBeFalse("{$archivo}: el paso de Pest no puede llevar condición.");
   ```

   Rojo:
   `bash $S/verificar.sh workflow-token-sha-r3 1 --rojo 'vendor/bin/pest tests/WorkflowsSegurosTest.php --fail-on-incomplete --fail-on-skipped'`
   → sale distinto de 0.

   Forma exacta del rojo (no es un `--rojo`: comprueba la forma y sale 0):
   `bash $S/verificar.sh workflow-token-sha-r3 1 'set -o pipefail; ! vendor/bin/pest tests/WorkflowsSegurosTest.php --filter="Pest corre en un solo paso" --colors=never --fail-on-incomplete --fail-on-skipped > /tmp/wtoken-r3-rojo.txt; grep -E "Tests: +1 failed, 1 passed" /tmp/wtoken-r3-rojo.txt && grep -F -- "--exclude-group=bancos" /tmp/wtoken-r3-rojo.txt'`
   → exit 0. Falla solo el caso `ci.yml` y el de `bancos-navegador.yml` pasa.

2. **Después el workflow.** En `.github/workflows/ci.yml`, el paso `name: Pest` pasa de
   `run: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped` a
   `run: ./vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped`.
   Inmediatamente antes de la línea `- name: Pest`, con la misma sangría, agregar el comentario:
   `# El grupo bancos necesita navegador real: corre en bancos-navegador.yml. Acá se saltaría y --fail-on-skipped lo haría caer.`

### Verdes

- `bash $S/verificar.sh workflow-token-sha-r3 1 'vendor/bin/pest tests/WorkflowsSegurosTest.php tests/BancosDeNavegadorEnCiTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-r3 1 'vendor/bin/pint --test tests/WorkflowsSegurosTest.php'` → exit 0.

Commit (lo hace el script):
`git -c core.fsmonitor=false commit -m "fix(ci): ci.yml excluye el grupo bancos al exigir --fail-on-skipped; esos corren con navegador en su workflow" --only -- .github/workflows/ci.yml tests/WorkflowsSegurosTest.php`

## Verificación final

- `bash $S/verificar.sh workflow-token-sha-r3 final '~/bin/carga-segura wtoken-r3 -- vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped'`
  → exit 0. Es lo que corre `ci.yml`. Fuera del grupo `bancos`, ninguna prueba depende de `.venv-a11y`: las 25
  clases que saltaron en el CI están todas en `bancos`, así que el resultado no depende de que el Xeon tenga el venv.
- `bash $S/verificar.sh workflow-token-sha-r3 final 'git diff --quiet HEAD && test "$(git rev-list --count eaa5283..HEAD)" = 1 && test "$(git diff --name-only eaa5283 HEAD | tr "\n" " ")" = ".github/workflows/ci.yml tests/WorkflowsSegurosTest.php "'`
  → exit 0.
- `bash $S/verificar.sh workflow-token-sha-r3 final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")"'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-r3 final 'red-team-fuzzer .'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-r3 final 'universal-pattern-detector --with-semgrep .'` → exit 0.
- `bash $S/verificar.sh workflow-token-sha-r3 final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/workflow-token-sha-r3/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'` → exit 0.
- Remota. La corre el arquitecto, con el PR #27 empujado.
  - Este cambio no toca los `paths` de `bancos-navegador.yml`, así que el push no dispara los bancos. Antes de la
    verificación, el arquitecto corre
    `gh workflow run bancos-navegador.yml -R Hefesto-spa/hefesto-laravel-ui --ref bugfix/claude-workflow-token-sha`,
    sobre la cabeza exacta.
  - Si los bancos vuelven a caer por el flake conocido, relanza ese job una sola vez.
  - `final-remoto.sh` vive en el host del arquitecto: el crítico no lo ve, porque su sandbox tapa `~/Dev`.
  - El script exige `headRefOid = HEAD`, que el PR no venga de un fork, «Bancos de navegador» exactamente una vez y
    con bucket `pass` (`skipping` no cuenta como pass), y un run de bancos con `headSha = HEAD`.
  `bash $S/verificar.sh workflow-token-sha-r3 final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh 27 bugfix/claude-workflow-token-sha "Generated autoload files"'`
  → `FINAL-REMOTO OK`.

## Criterios de aceptación

- El rojo falla solo en el caso `ci.yml`.
- `ci.yml` y el candado tienen el comando exacto; los bancos siguen corriendo en su workflow.
- Ningún `(0 assertions)`; un solo commit con los dos archivos.

## Prohibiciones

- No tocar `bancos-navegador.yml`, `vendor/`, `composer.*`, la skill ni los hooks. No leer `.env`. No subir `CARGA_MAX`.
- Nunca `--no-verify`, `SKIP_PREPUSH_TESTS` ni `HUMAN_OVERRIDE`.

## Objeciones de la crítica de Codex (4-dic)

Incorporadas:
1. La línea citada pasa a ser `ci.yml:60`.
2. El rojo comprueba su forma exacta: `1 failed, 1 passed`, y el fallo es el de `ci.yml`.
3. Los bancos se disparan a mano sobre la cabeza.
5. Se agregan los dos escáneres.
6. El test exige que el paso de Pest no tenga `if`.

Declarada:

4. El script existe en el host del arquitecto y ya exige `headRefOid` y el bucket `pass`. Que el job de `ci.yml` no
   esté apagado lo prueba el check «Pint + PHPStan + Pest» en `pass`.

## Fuera de alcance

- Estabilizar `BotonEstadosNavegadorTest` (carril propio).
- Runners hospedados y `COMPOSER_GH_TOKEN` (carril `runners-hospedados`).

## Veredicto literal de la crítica de Codex (agy sin sesión, 4-dic)

Copia de `critica-codex.txt`. Las objeciones se responden en «Respuesta a la crítica de Codex (4-dic)».

```text
# Crítica de Codex (manual, codex_lectura aislado)
fecha: 2026-12-04T07:46:44-03:00
slug: workflow-token-sha-r3
plan: /home/cesar/ai-worktrees/hefesto-laravel-ui-workflow-token/.superpowers/minimax/workflow-token-sha-r3/plan.md
sha256 del plan criticado: 2588e7d10846d8de5de658cca0bcab03f1092a5ec8e8b5a1e5ad0412a10903f0
HEAD del repo: eaa52833b392a4249c6147fd140e2ebedc582297
rc de codex_lectura: 0
----
1. **Referencia de línea incorrecta.** `.superpowers/minimax/workflow-token-sha-r3/plan.md:18` afirma que el Pest está en `.github/workflows/ci.yml:53`, pero esa línea es `npm ci`; el comando está en `.github/workflows/ci.yml:60`. Corrige la referencia a la línea 60.

2. **El rojo no demuestra que falle solo `ci.yml`.** `plan.md:43-45` usa `verificar.sh --rojo`, cuyo contrato acepta cualquier salida distinta de cero (`verificar.sh:181-184`). Una falla de arranque con `(0 assertions)` también lo validaría. Usa un filtro explícito para el dataset `ci.yml`, verifica que el dataset de bancos pase y comprueba la salida/caso fallido.

3. **El workflow de bancos no se dispara con los cambios planeados.** `.github/workflows/bancos-navegador.yml:10-49` no incluye `.github/workflows/ci.yml` ni `tests/WorkflowsSegurosTest.php` en `paths`. Por tanto, el commit previsto puede no crear ninguna corrida de bancos. Añade esos archivos a `paths`, o fuerza `workflow_dispatch` sobre la rama exacta antes de la verificación remota; ajusta la prohibición de modificar ese workflow.

4. **La verificación remota requerida está rota e incompleta.** `plan.md:70-73` invoca `/home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh`, que no existe en el entorno. Además, el comando no pasa el SHA de HEAD ni expresa que el job `bancos` deba terminar `success` y no `skipped`; el helper disponible (`ci-github.sh:164-173`) considera `skipped` verde y tampoco valida `headRefOid`. Sustituye la dependencia por un verificador existente o define uno que exija `headRefOid == HEAD`, job `bancos` completado y conclusión `success`, rechazando `skipped`/`neutral`.

5. **Faltan verificaciones obligatorias de la compuerta.** El plan cambia archivos no documentales, pero `plan.md:61-73` no ejecuta `red-team-fuzzer .` ni `universal-pattern-detector --with-semgrep .`; la compuerta los exige para cambios de código (`comprobar-entrega.sh:169-183`). Añade ambos comandos literales, con salida esperada 0.

6. **El test de aceptación puede pasar con Pest deshabilitado.** `tests/WorkflowsSegurosTest.php:97-103` solo inspecciona el nombre y el texto de `run`; una implementación con `if: false` en el paso o en el job seguiría pasando. Añade aserciones sobre las condiciones del paso/job y sobre la ejecución efectiva del job, o cubre esto mediante la comprobación remota.

CRITICA: OBJECIONES
1. **Referencia de línea incorrecta.** `.superpowers/minimax/workflow-token-sha-r3/plan.md:18` afirma que el Pest está en `.github/workflows/ci.yml:53`, pero esa línea es `npm ci`; el comando está en `.github/workflows/ci.yml:60`. Corrige la referencia a la línea 60.

2. **El rojo no demuestra que falle solo `ci.yml`.** `plan.md:43-45` usa `verificar.sh --rojo`, cuyo contrato acepta cualquier salida distinta de cero (`verificar.sh:181-184`). Una falla de arranque con `(0 assertions)` también lo validaría. Usa un filtro explícito para el dataset `ci.yml`, verifica que el dataset de bancos pase y comprueba la salida/caso fallido.

3. **El workflow de bancos no se dispara con los cambios planeados.** `.github/workflows/bancos-navegador.yml:10-49` no incluye `.github/workflows/ci.yml` ni `tests/WorkflowsSegurosTest.php` en `paths`. Por tanto, el commit previsto puede no crear ninguna corrida de bancos. Añade esos archivos a `paths`, o fuerza `workflow_dispatch` sobre la rama exacta antes de la verificación remota; ajusta la prohibición de modificar ese workflow.

4. **La verificación remota requerida está rota e incompleta.** `plan.md:70-73` invoca `/home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh`, que no existe en el entorno. Además, el comando no pasa el SHA de HEAD ni expresa que el job `bancos` deba terminar `success` y no `skipped`; el helper disponible (`ci-github.sh:164-173`) considera `skipped` verde y tampoco valida `headRefOid`. Sustituye la dependencia por un verificador existente o define uno que exija `headRefOid == HEAD`, job `bancos` completado y conclusión `success`, rechazando `skipped`/`neutral`.

5. **Faltan verificaciones obligatorias de la compuerta.** El plan cambia archivos no documentales, pero `plan.md:61-73` no ejecuta `red-team-fuzzer .` ni `universal-pattern-detector --with-semgrep .`; la compuerta los exige para cambios de código (`comprobar-entrega.sh:169-183`). Añade ambos comandos literales, con salida esperada 0.

6. **El test de aceptación puede pasar con Pest deshabilitado.** `tests/WorkflowsSegurosTest.php:97-103` solo inspecciona el nombre y el texto de `run`; una implementación con `if: false` en el paso o en el job seguiría pasando. Añade aserciones sobre las condiciones del paso/job y sobre la ejecución efectiva del job, o cubre esto mediante la comprobación remota.

CRITICA: OBJECIONES
```

PLAN_LISTO
