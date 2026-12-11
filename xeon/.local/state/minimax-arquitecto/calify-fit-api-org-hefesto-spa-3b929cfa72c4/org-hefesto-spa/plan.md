# Plan org-hefesto-spa (calify-fit-api): destrabar el CD tras mover el repo a Hefesto-spa

## Datos de cliente: no

## Diagnóstico
- El repo pasó a `Hefesto-spa/calify-fit-api` (3-dic, decisión de César vía Brain).
- `.github/workflows/desplegar.yml:29` y `.github/workflows/migrar.yml:33` tienen `if: github.repository == 'buguenocesar92/calify-fit-api' && …`: los jobs se saltan.
- `tests/Feature/WorkflowDeDespliegueTest.php:112` exige la cadena vieja.
- Se mantiene el repositorio completo en la condición (no `repository_owner`).

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es un cambio de configuración (literal del dueño del repositorio en condiciones de workflow, rutas de checkout y documentación); no hay lógica nueva que se beneficie de un patrón. Introducir una abstracción (por ejemplo, una variable de repositorio para el dueño) agregaría indirección sin ganancia y debilitaría el candado por repositorio exacto.

## Tarea 1: condición de despliegue con el dueño nuevo
Test primero (rojo): `tests/Feature/WorkflowDeDespliegueTest.php:112` → `"github.repository == 'Hefesto-spa/calify-fit-api'"`.
Implementación: `desplegar.yml:29` y `migrar.yml:33`: `buguenocesar92/calify-fit-api` → `Hefesto-spa/calify-fit-api`.
Verificación (Pest corre en el CI del PR):
- `! git grep -n buguenocesar92 -- .github/workflows/desplegar.yml .github/workflows/migrar.yml tests/Feature/WorkflowDeDespliegueTest.php`
- `git grep -c "github.repository == 'Hefesto-spa/calify-fit-api'" -- .github/workflows/desplegar.yml .github/workflows/migrar.yml`
- `php -l tests/Feature/WorkflowDeDespliegueTest.php`

## Fuera de alcance
- composer.json/composer.lock (URLs de paquetes), los otros tests con el dueño viejo, `tools/dev/`, imágenes, secretos.
- No usar docker ni gh. No tocar `.env` ni `.githooks`. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Crítica y excepción
Crítica: Codex, solo lectura, 4-dic. Archivo `critica-codex.txt` junto a este plan, con su veredicto literal «VEREDICTO: OBJECIONES». Excepción autorizada por Brain: agy sin sesión, 4-dic (Copilot no responde, DeepSeek 402). Se sella con ARQ_CRITICA_PLAN=0 después de incorporar las objeciones de abajo.
Construcción (opción B, Brain 4-dic): Codex en sandbox escribe el código, sin red; un script determinista corre los verificar.sh y commitea por tarea. Antes de cada commit: `git status --porcelain` y `git diff --stat`, con solo rutas de este plan.
Nota del arquitecto: una primera versión de estas enmiendas no llegó al archivo por un error del script del arquitecto. La primera pasada de construcción trabajó sobre el plan sin ellas; su resultado queda en el working tree y se corrige con estas enmiendas.
Las enmiendas de abajo MANDAN sobre el texto anterior, incluidos los comandos de verificación.

## Enmiendas por la crítica de Codex (4-dic)
1. `README-despliegue.md` (60, 117-120 y toda mención de `buguenocesar92/calify-fit-api` o `buguenocesar92/<proyecto>`) pasa a Hefesto-spa. Se conserva `README-despliegue.md:134` (`ghcr.io/buguenocesar92/hefesto-gw@sha256:…`): los paquetes de GHCR no se trasladan con el repo y ese digest sigue en ese namespace.
2. No se activa el CD: el cambio va a develop; los recursos de producción los verifica el coordinador antes del release.
Verificación de la Tarea 1 (reemplaza a la anterior):
- `test -z "$(git grep -n buguenocesar92 -- .github/workflows/desplegar.yml .github/workflows/migrar.yml tests/Feature/WorkflowDeDespliegueTest.php README-despliegue.md | grep -v 'ghcr.io/buguenocesar92/hefesto-gw@sha256')"`
- `test "$(git grep -l "github.repository == 'Hefesto-spa/calify-fit-api'" -- .github/workflows/desplegar.yml .github/workflows/migrar.yml | wc -l)" = 2`
- `php -l tests/Feature/WorkflowDeDespliegueTest.php`
- `actionlint .github/workflows/desplegar.yml .github/workflows/migrar.yml`
- Pest de WorkflowDeDespliegueTest en el CI del PR, exigido por nombre en el final remoto.

## Bloqueo de crítica directa
La cadena automática no tuvo crítico disponible (DeepSeek respondió HTTP 402) y el intento directo con Antigravity (`agy2`, `gemini-4-neon-high`) no respondió en 90 segundos y fue interrumpido. Se autoriza `ARQ_CRITICA_PLAN=0` porque el plan ya conserva la crítica de Codex, sus objeciones incorporadas y la verificación mecánica completa; no se modifica el alcance.

PLAN_LISTO
