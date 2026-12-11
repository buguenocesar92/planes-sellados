# Plan org-hefesto-spa (hefesto-registro): destrabar el CD tras mover el repo a Hefesto-spa

## Datos de cliente: no

## Diagnóstico
- El repo pasó a `Hefesto-spa/hefesto-registro` (3-dic, decisión de César vía Brain).
- `.github/workflows/desplegar.yml:46` tiene `if: github.repository == 'buguenocesar92/hefesto-registro' && …`: el job se salta desde la transferencia.
- `tests/isla/30_workflow_desplegar.bats:113` exige `buguenocesar92/hefesto-registro` en la condición.
- Se mantiene el repositorio completo en la condición (no `repository_owner`).

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es un cambio de configuración (literal del dueño del repositorio en condiciones de workflow, rutas de checkout y documentación); no hay lógica nueva que se beneficie de un patrón. Introducir una abstracción (por ejemplo, una variable de repositorio para el dueño) agregaría indirección sin ganancia y debilitaría el candado por repositorio exacto.

## Tarea 1: condición de despliegue con el dueño nuevo
Test primero (rojo): `tests/isla/30_workflow_desplegar.bats:113` → `grep -Fq "github.repository == 'Hefesto-spa/hefesto-registro'"`. Si el mismo test tiene otra comprobación del dueño, se ajusta igual.
Implementación: `desplegar.yml:46`: `buguenocesar92/hefesto-registro` → `Hefesto-spa/hefesto-registro`; el resto de la condición no cambia.
Verificación:
- `bats tests/isla/30_workflow_desplegar.bats`
- `! git grep -n buguenocesar92 -- .github/workflows tests/isla/30_workflow_desplegar.bats`

## Fuera de alcance
- Otros archivos con el dueño viejo, composer, imágenes, secretos, environments y runners.
- No usar docker ni gh. No tocar `.env` ni `.githooks`. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Crítica y excepción
Crítica: Codex, solo lectura, 4-dic. Archivo `critica-codex.txt` junto a este plan, con su veredicto literal «VEREDICTO: OBJECIONES». Excepción autorizada por Brain: agy sin sesión, 4-dic (Copilot no responde, DeepSeek 402). Se sella con ARQ_CRITICA_PLAN=0 después de incorporar las objeciones de abajo.
Construcción (opción B, Brain 4-dic): Codex en sandbox escribe el código, sin red; un script determinista corre los verificar.sh y commitea por tarea. Antes de cada commit: `git status --porcelain` y `git diff --stat`, con solo rutas de este plan.
Nota del arquitecto: una primera versión de estas enmiendas no llegó al archivo por un error del script del arquitecto. La primera pasada de construcción trabajó sobre el plan sin ellas; su resultado queda en el working tree y se corrige con estas enmiendas.
Las enmiendas de abajo MANDAN sobre el texto anterior, incluidos los comandos de verificación.

## Enmiendas por la crítica de Codex (4-dic)
1. En `desplegar.yml`, antes del `fetch origin` (≈81-85): si `$ISLA_REPO` ya existe, `git -C "$ISLA_REPO" remote set-url origin "git@github.com:${GITHUB_REPOSITORY}.git"`. El bats comprueba que esa línea esté y que vaya antes del fetch.
2. El cambio va a develop y no activa ningún despliegue; la verificación operativa la hace el coordinador antes del release.
3. El bats compara por igualdad la condición `if` completa del job (el texto exacto actual, cambiando solo el dueño).
4. `README.md:8` pasa a `Hefesto-spa/hefesto-registro`.
5. El objetivo `test-isla` del `Makefile` corre también `bats tests/isla/30_workflow_desplegar.bats`.
Verificación de la Tarea 1 (reemplaza a la anterior):
- `bats tests/isla/30_workflow_desplegar.bats`
- `! git grep -n buguenocesar92 -- .github/workflows tests/isla/30_workflow_desplegar.bats README.md`
- `grep -q 30_workflow_desplegar Makefile`

## Re-evidencia (4-dic)
Slug solo de evidencia: el código ya está commiteado en la rama; las verificaciones de org-hefesto-spa se rehacen aquí con los comandos vigentes de las enmiendas, porque el registro anterior conserva comandos reemplazados en rojo. Sin cambios de código.

PLAN_LISTO
