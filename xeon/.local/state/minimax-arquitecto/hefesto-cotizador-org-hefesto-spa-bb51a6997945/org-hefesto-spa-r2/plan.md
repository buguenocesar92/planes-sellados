# Plan org-hefesto-spa (hefesto-cotizador): destrabar el CD tras mover el repo a Hefesto-spa

## Datos de cliente: no

## Diagnóstico
- El repo pasó a `Hefesto-spa/hefesto-cotizador` (3-dic, decisión de César vía Brain).
- `.github/workflows/desplegar.yml:53` y `.github/workflows/migrar.yml:43` tienen `if: github.repository == 'buguenocesar92/hefesto-cotizador' && …`; los comentarios de `desplegar.yml:50` y `migrar.yml:41` nombran al dueño viejo.
- No hay test que fije la condición: se agrega uno en bash.
- Se mantiene el repositorio completo en la condición (no `repository_owner`).

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es un cambio de configuración (literal del dueño del repositorio en condiciones de workflow, rutas de checkout y documentación); no hay lógica nueva que se beneficie de un patrón. Introducir una abstracción (por ejemplo, una variable de repositorio para el dueño) agregaría indirección sin ganancia y debilitaría el candado por repositorio exacto.

## Tarea 1: condición de despliegue con el dueño nuevo
Test primero (rojo): crear `tools/security/check-deploy-owner.test.sh` (ejecutable, `set -euo pipefail`) que, para `desplegar.yml` y `migrar.yml`, falle si el archivo no contiene `github.repository == 'Hefesto-spa/hefesto-cotizador'` o si contiene `buguenocesar92`, e imprima `ok` al pasar.
Implementación: en ambos workflows, `buguenocesar92/hefesto-cotizador` → `Hefesto-spa/hefesto-cotizador` (condición y comentarios).
Verificación:
- `bash tools/security/check-deploy-owner.test.sh`
- `bash tools/security/check-workflow-runners.test.sh`

## Fuera de alcance
- composer.json/composer.lock, `tools/repos-locales.php`, `tools/usar-paquete-compartido.php`, `check-composer-token*`, imágenes, secretos.
- No usar docker ni gh. No tocar `.env` ni `.githooks`. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Crítica y excepción
Crítica: Codex, solo lectura, 4-dic. Archivo `critica-codex.txt` junto a este plan, con su veredicto literal «VEREDICTO: OBJECIONES». Excepción autorizada por Brain: agy sin sesión, 4-dic (Copilot no responde, DeepSeek 402). Se sella con ARQ_CRITICA_PLAN=0 después de incorporar las objeciones de abajo.
Construcción (opción B, Brain 4-dic): Codex en sandbox escribe el código, sin red; un script determinista corre los verificar.sh y commitea por tarea. Antes de cada commit: `git status --porcelain` y `git diff --stat`, con solo rutas de este plan.
Nota del arquitecto: una primera versión de estas enmiendas no llegó al archivo por un error del script del arquitecto. La primera pasada de construcción trabajó sobre el plan sin ellas; su resultado queda en el working tree y se corrige con estas enmiendas.
Las enmiendas de abajo MANDAN sobre el texto anterior, incluidos los comandos de verificación.

## Enmiendas por la crítica de Codex (4-dic)
1. NO se crea `tools/security/check-deploy-owner.test.sh`; si existe en el working tree, se borra. En su lugar se endurece el test existente `tests/Feature/WorkflowDeDespliegueTest.php:116-130`: con el YAML parseado, exige en cada job de `desplegar.yml` y `migrar.yml` la condición `if` completa con `github.repository == 'Hefesto-spa/hefesto-cotizador'` (no acepta cualquier dueño). Ese test ya corre en `ci.yml`.
2. `.github/actionlint.yaml` agrega `isla-hefestocotizador` a `self-hosted-runner.labels`.
3. `README-despliegue.md:53` pasa a `Hefesto-spa/<proyecto>`; el texto de 111-113 se ajusta a «repositorio generado (hefesto-cotizador)».
4. No se activa el CD: el cambio va a develop.
Verificación de la Tarea 1 (reemplaza a la anterior):
- `grep -q "Hefesto-spa/hefesto-cotizador" tests/Feature/WorkflowDeDespliegueTest.php && ! git grep -n buguenocesar92/hefesto-cotizador -- .github/workflows`
- `! git grep -n buguenocesar92 -- .github/workflows README-despliegue.md`
- `test ! -e tools/security/check-deploy-owner.test.sh`
- `test "$(git grep -l "github.repository == 'Hefesto-spa/hefesto-cotizador'" -- .github/workflows/desplegar.yml .github/workflows/migrar.yml | wc -l)" = 2`
- `php -l tests/Feature/WorkflowDeDespliegueTest.php`
- `actionlint .github/workflows/desplegar.yml .github/workflows/migrar.yml`
- `bash tools/security/check-workflow-runners.test.sh`

## Re-evidencia (4-dic)
Slug solo de evidencia: el código ya está commiteado en la rama; las verificaciones de org-hefesto-spa se rehacen aquí con los comandos vigentes de las enmiendas, porque el registro anterior conserva comandos reemplazados en rojo. Sin cambios de código.

PLAN_LISTO
