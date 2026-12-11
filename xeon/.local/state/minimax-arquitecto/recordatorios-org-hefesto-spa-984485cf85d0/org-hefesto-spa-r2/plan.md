# Plan org-hefesto-spa (recordatorios): nombre de imagen en minúsculas tras mover el repo a Hefesto-spa

## Datos de cliente: no

## Diagnóstico
- El repo pasó a `Hefesto-spa/recordatorios` (3-dic, decisión de César vía Brain).
- `.github/workflows/desplegar.yml:22` (`env.IMAGEN`) y `:121` usan `ghcr.io/${{ github.repository }}` = `ghcr.io/Hefesto-spa/recordatorios`. Docker rechaza mayúsculas en el nombre: la publicación falla.
- La imagen nueva debe quedar en `ghcr.io/hefesto-spa/recordatorios`. La vieja (`ghcr.io/buguenocesar92/recordatorios`) no se toca.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es un cambio de configuración (literal del dueño del repositorio en condiciones de workflow, rutas de checkout y documentación); no hay lógica nueva que se beneficie de un patrón. Introducir una abstracción (por ejemplo, una variable de repositorio para el dueño) agregaría indirección sin ganancia y debilitaría el candado por repositorio exacto.

## Tarea 1: nombre de imagen en minúsculas
Test primero (rojo): crear `tests/workflow-imagen-minusculas.test.sh` (ejecutable, `set -euo pipefail`) que falle si `.github/workflows/desplegar.yml` contiene `ghcr.io/${{ github.repository }}` o no contiene `ghcr.io/hefesto-spa/recordatorios`, e imprima `ok` al pasar.
Implementación: en `desplegar.yml:22` y `:121`, `IMAGEN: ghcr.io/hefesto-spa/recordatorios` (literal en minúsculas). Revisar que ningún otro paso del archivo arme el nombre con `github.repository`; si lo hay, mismo cambio.
Verificación:
- `bash tests/workflow-imagen-minusculas.test.sh`
- `python3 -c "import yaml;yaml.safe_load(open('.github/workflows/desplegar.yml'))"`

## Fuera de alcance
- Publicar la imagen, cambiar consumidores, borrar la imagen vieja, secretos.
- No usar docker ni gh. No tocar `.env` ni `.githooks`. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Crítica y excepción
Crítica: Codex, solo lectura, 4-dic. Archivo `critica-codex.txt` junto a este plan, con su veredicto literal «VEREDICTO: OBJECIONES». Excepción autorizada por Brain: agy sin sesión, 4-dic (Copilot no responde, DeepSeek 402). Se sella con ARQ_CRITICA_PLAN=0 después de incorporar las objeciones de abajo.
Construcción (opción B, Brain 4-dic): Codex en sandbox escribe el código, sin red; un script determinista corre los verificar.sh y commitea por tarea. Antes de cada commit: `git status --porcelain` y `git diff --stat`, con solo rutas de este plan.
Nota del arquitecto: una primera versión de estas enmiendas no llegó al archivo por un error del script del arquitecto. La primera pasada de construcción trabajó sobre el plan sin ellas; su resultado queda en el working tree y se corrige con estas enmiendas.
Las enmiendas de abajo MANDAN sobre el texto anterior, incluidos los comandos de verificación.

## Enmiendas por la crítica de Codex (4-dic)
1. Rollback: el valor guardado del despliegue anterior (≈159-160) pasa a ser la referencia completa de la imagen (`<imagen>:<sha>`). El rollback (≈211-214) usa esa referencia tal cual; si el valor guardado es solo un SHA (formato viejo), usa `ghcr.io/buguenocesar92/recordatorios:<sha>`, que sigue existiendo.
2. NO se crea `tests/workflow-imagen-minusculas.test.sh`; si existe en el working tree, se borra. La aserción va en `tests/Feature/WorkflowDeDespliegueTest.php` (Pest, ya existe y corre en CI): parsea el YAML y exige `env.IMAGEN === 'ghcr.io/hefesto-spa/recordatorios'` a nivel de workflow y en el job de ≈121, sin `github.repository` en ninguna referencia de imagen, y la lógica de rollback del punto 1.
3. Login a GHCR en el job de despliegue antes de `docker compose pull` (≈174), con `docker/login-action` fijado por SHA y `secrets.GITHUB_TOKEN`, y `permissions: packages: read` en ese job. No se crea ningún secreto. No se toca `runs-on` (el runner `despliegue` es otro carril).
Verificación de la Tarea 1 (reemplaza a la anterior):
- `grep -q "ghcr.io/hefesto-spa/recordatorios" tests/Feature/WorkflowDeDespliegueTest.php && ! grep -q 'ghcr.io/${{ github.repository }}' .github/workflows/desplegar.yml`
- `test ! -e tests/workflow-imagen-minusculas.test.sh`
- `grep -q "packages: read" .github/workflows/desplegar.yml && grep -q "docker/login-action" .github/workflows/desplegar.yml`
- `php -l tests/Feature/WorkflowDeDespliegueTest.php`
- `actionlint -ignore 'label "despliegue" is unknown' .github/workflows/desplegar.yml` (la etiqueta viene de antes y no se toca runs-on)

## Re-evidencia (4-dic)
Slug solo de evidencia: el código ya está commiteado en la rama; las verificaciones de org-hefesto-spa se rehacen aquí con los comandos vigentes de las enmiendas, porque el registro anterior conserva comandos reemplazados en rojo. Sin cambios de código.

PLAN_LISTO
