# Anexo: estado de las dos objeciones de la revisión 2 (preparado para la ronda 3)

Fecha: 2026-12-11. Carril: `vig-sin-camara`. Worktree: `~/ai-worktrees/vigilancia-ia-sin-camara`.
Rama: `fix/vig-sin-camara`. Base del slug: `f3a79c0`. Commit revisado en la ronda 2: `cc1bb92`. HEAD: `6f58a6b`.

Este anexo no cambia el plan sellado ni la evidencia: `verificacion.txt` es de solo anexar y lo escribió
`verificar.sh`. Solo deja por escrito cómo quedó cada objeción de
`.superpowers/minimax/vig-sin-camara/revision-2.md` y dónde está la prueba.

## Objeción 1 — «el CI de GitHub falla en el commit de la tarea»

**Causa real.** El job «Pruebas · Python 3.11» no arrancó ni un paso (0 pasos, 2-3 s) en ninguno de los
cuatro runs de esta rama, ni en el de `main`. La anotación del check run es idéntica en todos:

> The job was not started because recent account payments have failed or your spending limit needs to be
> increased. Please check the 'Billing & plans' section in your settings

Es la facturación de GitHub Actions de la cuenta `buguenocesar92`: el job no llegó a `checkout`, así que
no ejecutó ni una línea del diff. No lo arregla el código y no es culpa de este carril.

Pruebas de que el rojo es de la cuenta y no del diff (registradas en `verificacion.txt`, tarea `final`):

- Job 149518525715 (PR #3 sobre `cc1bb92`): la anotación de arriba.
- Job 149543508254 (`main`, merge `1468777`): la misma anotación. Que `main` falle igual es la prueba.
- Último run verde: 46444688664 (merge del PR #2, 30-nov), anterior al problema de facturación.

**Consecuencia honesta.** `ci-github.sh` no puede salir en verde: el check existe, sale `failure` y no
ejecuta nada. No hay forma de registrar un verde de GitHub mientras la cuenta no tenga Actions facturado.

**Evidencia que lo reemplaza** (decisión de César del 10-dic-2026, documentada en
`compuerta-apagada-20261210.md`): la CI local con el MISMO entorno que `.github/workflows/ci.yml`
(Python 3.11, `shellcheck-py==0.11.0.1`, `VIG_CI_PYTHON=python bash scripts/ci.sh .` y
`shellcheck scripts/*.sh`), registrada en `verificacion.txt` con `final` y salida 0 sobre el HEAD actual:
206 + 70 tests en verde, shellcheck sin hallazgos. Las versiones (Python 3.11.15, shellcheck-py
0.11.0.1) también están registradas.

## Objeción 2 — «hay un secreto en texto plano en la evidencia»

**Causa raíz corregida.** El `dict(os.environ, ...)` de `tests/test_infra.py` hacía que pytest volcara el
entorno de la sesión en el traceback. Lo corrigió el carril gemelo `vig-sin-camara-r2` (plan en
`.superpowers/minimax/vig-sin-camara-r2/plan.md`, revisión en
`.superpowers/minimax/vig-sin-camara-r2/revision-1.md`, veredicto APROBADO) y está en el commit `6f58a6b`:
entorno mínimo explícito (`PATH`, `HOME` y lo que el test pide) más un test candado que impide volver a
copiar `os.environ`.

**Valor filtrado.** Ya no está en la evidencia: se redactó el 10-dic-2026 con autorización de César
(`redaccion-secreto-20261210.md`; 7 ocurrencias en el archivo del repo y 7 en el espejo del estado, que
siguen byte a byte idénticos). El escaneo de valores de secreto está registrado en `verificacion.txt`
(`final`, salida 0).

**Pendiente (César, fuera del alcance del constructor).** Rotar `ANTHROPIC_AUTH_TOKEN`: estuvo en texto
plano en disco y lo leyó el prompt de un revisor externo; redactar no lo invalida. Los mismos
`dict(os.environ, ...)` que quedan en `tests/test_cicd.py` y `tests/test_cd_github.py` están previstos
para otro slug.

## Nota sobre la verificación 8 del plan (`git diff --exit-code f3a79c0 -- tests/`)

La verificación 8 de la Tarea 1 se registró en verde cuando el árbol todavía no tenía el arreglo del
secreto (`verificacion.txt`, bloque de las líneas 1433-1434). Hoy el único commit posterior al revisado
(`cc1bb92`) es `6f58a6b`, que toca únicamente `tests/test_infra.py`; está registrado en `verificacion.txt`
como `final`. El alcance de este plan (`scripts/levantar-stack.sh`, `deploy/vigilancia-ia.service`,
`README.md`) no cambió desde `cc1bb92`: el contrato de la Tarea 1 se volvió a comprobar sobre el HEAD
actual y salió en verde.

## Un bloque en rojo de esta ronda, explicado

El primer escaneo de secretos registrado en esta ronda usaba un patrón demasiado amplio
(`ANTHROPIC_|OPENAI_|GH_TOKEN|...` seguido de `:` o `=`) y salió con 1: el propio texto del comando
registrado por `verificar.sh` contiene `GH_TOKEN=`. No era el valor de un secreto, era el nombre de una
variable en la línea de la marca. El escaneo correcto (el mismo del carril r2, que exige el valor de 20 o
más caracteres) sale con 0 y está registrado después. `verificacion.txt` es de solo anexar: el bloque rojo
se queda y se explica acá.

## Compuerta de entrega

`ARQ_COMPUERTA_ENTREGA=0` para esta ronda, con el mismo motivo y la misma autorización de César del 10-dic
que dejó `compuerta-apagada-20261210.md`: la compuerta rechaza el carril por el bloque de `ci-github.sh`
(exit=1), que no puede salir en verde mientras la cuenta no tenga Actions facturado.
