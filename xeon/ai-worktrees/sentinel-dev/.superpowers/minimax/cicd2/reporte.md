# Reporte cicd2 — el CI corre solo en el Xeon

Plan: `.superpowers/minimax/cicd2/plan.md` (una sola tarea). Evidencia cruda con códigos de salida
reales: `.superpowers/minimax/cicd2/verificacion.txt`.

## Qué se implementó

Tarea 1 — `.github/workflows/ci.yml` y `scripts/tests/ci_workflow.bats`:

- `push` dispara solo en `main` y `develop`; `pull_request` y `workflow_dispatch` sin cambios.
- Los cinco jobs (`servicios`, `deploy`, `web`, `scripts`, `gate`) fijan la línea exacta
  `runs-on: [self-hosted, xeon-ci]` y llevan, justo antes, el `if` que salta la PR cuando el
  repositorio de origen no es el propio.
- `gate` conserva `!cancelled()`, combinado con el guard de fork en una sola línea.
- La cabecera sobre el runner se reescribió: en el archivo no queda ni `ubuntu-latest` ni
  `RUNNER_CI`.
- El juego de etiquetas en runtime es el mismo que antes (`self-hosted` + `xeon-ci`): el despachador
  del Xeon sigue viendo exactamente la misma etiqueta.

## Ronda de corrección (revision-2)

La revisión pidió CAMBIOS: las aserciones negativas del archivo de tests no comprobaban nada.

### El defecto

En `scripts/tests/ci_workflow.bats` había tres líneas con la forma `! grep -q … "$WF"`. Con
`set -e` de bats, un comando negado con `!` no dispara la salida por error: la línea queda en rojo
solo si es la **última** del cuerpo del test. Como `:82` y `:83` estaban seguidas de otra
aserción, y `:57` en medio del test, ninguna de las tres fallaba cuando lo que se buscaba estaba
presente. El efecto real: el criterio «cero `ubuntu-latest` en el workflow» no lo verificaba
ningún test — un `ubuntu-latest` en un comentario pasaba en verde.

Comprobado con un `.bats` aparte, fuera del repo: con el patrón presente, la forma `! grep`
deja el test en verde y la forma `run ! grep` lo deja en rojo.

### La corrección

Las tres líneas pasan a la forma que el propio archivo ya usaba en el resto (`run ! grep …`):

| Línea | Antes | Después |
|---|---|---|
| `:57` | `! grep -qF "feature/**" "$WF"` | `run ! grep -qF "feature/**" "$WF"` |
| `:82` | `! grep -q 'ubuntu-latest' "$WF"` | `run ! grep -q 'ubuntu-latest' "$WF"` |
| `:83` | `! grep -q 'RUNNER_CI' "$WF"` | `run ! grep -q 'RUNNER_CI' "$WF"` |

`:83` ya funcionaba por ser la última del test, pero se cambia igual por consistencia: si mañana
alguien agrega una línea después, seguiría comprobando. El resto del archivo no cambió.

### Comprobación (mutación a mano, revertida)

Para probar que los tests ahora sí detectan, se rompió `ci.yml` a mano y se corrió la suite:

| Mutación | Resultado | Registro |
|---|---|---|
| `# ubuntu-latest` en la cabecera | test 9 en rojo, en la línea 82 (`expected nonzero exit code!`) | `verificar.sh cicd2 1 --rojo` → exit 1 real |
| `# feature/**` bajo `concurrency:` | test 6 en rojo, en la línea 57 (`expected nonzero exit code!`) | `verificar.sh cicd2 1 --rojo` → exit 1 real |

Las dos mutaciones se revirtieron: `git diff -- .github/workflows/ci.yml` queda vacío y el workflow
vuelve a ser byte a byte el de `808e5dd`. La segunda mutación no la pedía la revisión; se hizo
para no dejar sin comprobar la otra de las dos aserciones corregidas.

### El riesgo que dejó la revisión, verificado

La revisión dejó anotado que, en una PR desde un fork, todos los jobs se saltan —`gate` incluido—
y GitHub cuenta un job saltado como «Success» en los checks obligatorios. Con lo verificado:

- **El repo no tiene protección de rama en `main`**: `gh api repos/buguenocesar92/hefesto-home-sentinel/branches/main/protection`
  responde `404 Branch not protected`. No hay check obligatorio que un job saltado pueda dar por
  cumplido.
- **El tren de merge ya excluye los forks**, con un filtro duro anterior a cualquier check:
  `~/Dev/scripts/ci-xeon-personal/tren.sh:111` marca `isCrossRepository` como «viene de un fork:
  nunca entra al tren». No es que la PR de fork entre verde al tren: no entra.
- **El CD no depende de una PR**: `scripts/cd_deploy.sh` exige la corrida de **push** del commit en
  `main`, y en un push los jobs nunca se saltan (el guard de fork solo aplica al evento
  `pull_request`).

El riesgo queda acotado a una regla futura de checks obligatorios: si alguna vez se exige `gate`
como check obligatorio, esa regla debería además exigir que la PR venga del propio repositorio,
porque un job saltado cuenta como aprobado. No es un cambio que este plan pida, así que no se
tocó nada. Queda para el arquitecto decidir si se acepta el riesgo de forma explícita.

## Desviaciones del texto literal del plan, con su motivo

1. **Una aserción más en `scripts/tests/ci_workflow.bats`.** Además de los dos tests que el plan
   reemplaza, la aserción `grep -qF 'if: ${{ !cancelled() }}'` del test de `gate` tuvo que cambiar:
   el plan exige combinar esa condición con el guard de fork en una sola línea, así que la línea
   anterior ya no existe en el workflow. Ahora apunta a la línea combinada. El resto del archivo no
   cambió, y el test de las ramas conserva la comprobación de `pull_request_target`.
2. **Archivo nuevo `.github/actionlint.yaml`.** Con `runs-on` literal, actionlint valida la etiqueta
   `xeon-ci` y la daba por desconocida; antes estaba escondida dentro de un `fromJSON`, que
   actionlint no lee. El plan exige `actionlint` limpio, y la etiqueta se declara como runner
   propio. El `verificacion.txt` deja ver el intento en rojo por esto antes del arreglo.
3. **La forma `run !` en las tres aserciones negativas**, pedido por `revision-2`. El plan traía el
   defecto en sus tests literales.

## Verificación

Códigos reales en `.superpowers/minimax/cicd2/verificacion.txt`.

| Fase | Comando | Código |
|---|---|---|
| Rojo (tarea 1, implementación original) | `bats scripts/tests/ci_workflow.bats` | 1 (3 tests en rojo) |
| Rojo (comprobación `ubuntu-latest`, línea 82) | `bats scripts/tests/ci_workflow.bats` | 1 (test 9 en rojo) |
| Rojo (comprobación `feature/**`, línea 57) | `bats scripts/tests/ci_workflow.bats` | 1 (test 6 en rojo) |
| Verde (tarea 1) | `bats scripts/tests && actionlint .github/workflows/ci.yml && shellcheck scripts/*.sh` | 0 |
| Final | suite + actionlint + shellcheck | 0 |
| Final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| Final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 0 BAJO) |

35 tests de bats en verde, `actionlint` sin hallazgos y `shellcheck` limpio.

## Fuera de alcance respetado

No se tocaron los jobs, las acciones fijadas por SHA, el CD ni la variable de repositorio
`RUNNER_CI` (sigue en `xeon`; el workflow ya no la lee). En esta ronda solo cambió
`scripts/tests/ci_workflow.bats`: el workflow quedó byte a byte como estaba.

No hay `bloqueo.md`: el plan se cumple entero y el riesgo anotado por la revisión está verificado
y acotado, sin requerir replanificar.
