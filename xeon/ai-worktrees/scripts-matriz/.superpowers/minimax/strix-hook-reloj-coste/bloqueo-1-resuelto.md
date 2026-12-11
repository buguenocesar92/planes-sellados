# Bloqueos del plan strix-hook-reloj-coste

## 1. Fallo PREEXISTENTE en `secreto-gate.bats` (no lo causa este plan)

La verificación final del plan pide que toda la suite `bats` quede en `ok`. Queda
**un test en rojo que ya estaba rojo antes de tocar nada**:

```
not ok 88 secreto: sin rango tiene el MISMO alcance que el oraculo de gitleaks
# (in test file strix-guard/tests/secreto-gate.bats, line 204)
#   `[ "$(hallazgos_informe "$(informe_del_gate "$d")")" -eq "$n_oraculo" ]' failed
```

**Evidencia de que es preexistente**: se reprodujo en un worktree limpio del
commit `e107b57` (inmediatamente anterior a este plan) y falla igual:

```
git -C /home/cesar/Dev/scripts worktree add --detach /tmp/strix-base-e107b57 e107b57
cd /tmp/strix-base-e107b57 && bats -f "MISMO alcance que el oraculo" strix-guard/tests/secreto-gate.bats
# => not ok 1 secreto: sin rango tiene el MISMO alcance que el oraculo de gitleaks
```

**Causa medida** (reproducida con el mismo fixture sintético de la suite, en
`/tmp/parity-repro`, sin imprimir ningún valor):

| | hallazgos |
|---|---|
| oráculo `gitleaks detect --source .` (gitleaks 8.30.1) | **2** (`private-key`, `slack-bot-token`) |
| gate `strix-guard secreto` | **3** (los dos de arriba + la clave AWS) |

El gate tiene sus **propios** patrones además de gitleaks: `PATRONES_SECRETO`
en `strix-guard/strix-guard:190` incluye `AKIA[0-9A-Z]{16}`, que sí casa con la
clave sintética del fixture; la regla `aws-access-token` de gitleaks 8.30.1 no
dispara sobre ese valor. Es deriva entre los patrones del gate y las reglas
actuales de gitleaks, **no** un defecto del hook `post-commit`.

**Por qué no lo arreglo aquí**: el plan pone `strix-guard/strix-guard` fuera de
alcance (cambiar su sha256 rompe los pins `da34f9b8…` de la flota) y el fix es
decidir si el gate debe delegar en gitleaks o mantener sus propias reglas
(eso es un cambio de política de seguridad, con sus propios tests). Queda
reportado para que el arquitecto lo ajuste o lo asigne aparte.

Los otros **98 tests** de `strix-guard/tests/hooks-regression.bats`,
`strix-guard/tests/strix-guard.bats` y `strix-guard/tests/secreto-gate.bats`
pasan (1 `skip` por conflicto real con `setup-ai-gitflow.sh`, preexistente).

## 2. Desviación menor en el test nuevo del reloj (Tarea 1)

El plan propone el test "post-commit: el reloj externo supera al interno en 5
minutos" disparando **dos veces sobre el mismo repo**. El hook serializa los
escaneos **por repo** (`flock` sobre `$(git rev-parse --git-common-dir)/strix-guard-post-commit.lock`,
y el hijo en segundo plano hereda el fd), así que la segunda invocación puede
encontrar el lock tomado y salir sin escribir nada: una carrera, no un fallo
real del reloj.

Se implementó **igual contrato, con dos repos** (`repo_real reloj-externo` y
`repo_real reloj-externo-segundos`): la segunda aserción sigue comprobando que
un reloj de 90 s da un externo de 390 s. El test queda determinista.
