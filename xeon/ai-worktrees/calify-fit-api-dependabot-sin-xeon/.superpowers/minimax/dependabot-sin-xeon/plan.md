# Plan revisado: `dependabot-sin-xeon`

Estado auditado: el worktree está limpio. Las tareas 1 y 2 ya están implementadas en `f5a93b0`, `ff24110` y `b9f794f`; se conservan. La única corrección pendiente corresponde a la revisión repetida.

## Diagnóstico

- Los diez jobs afectados ya eliminan el atajo `github.actor == 'dependabot[bot]'` y usan únicamente `vars.RUNNER_CI == 'xeon'`: [ci.yml:30](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:30), [ci.yml:176](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:176), [ci.yml:211](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:211), [ci.yml:411](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:411), [imagen.yml:39](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/imagen.yml:39), [preview.yml:23](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/preview.yml:23) y [supply-chain.yml:25](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/supply-chain.yml:25), `:41`, `:80`, `:109`.

- La política ya está integrada en [check-workflow-policy.sh:52-55](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-policy.sh:52).

- La revisión-1 ya fue corregida: el validador aplica una lista permitida incondicional y rechaza valores arbitrarios o multilínea en [check-workflow-runners.sh:41-51](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:41). Sus pruebas cubren expresiones indirectas, `custom-runner`, claves alteradas y YAML multilínea en [check-workflow-runners.test.sh:60-110](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.test.sh:60).

- La revisión-2 sigue pendiente: [check-workflow-runners.sh:25](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:25) acepta cualquier `ubuntu-*`, y [check-workflow-runners.sh:47-48](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:47) lo permite. Debe aceptarse únicamente `ubuntu-24.04`.

- El candado Pest ya refleja la expresión canónica en [tests/Pest.php:71-73](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tests/Pest.php:71) y la documentación de Dependabot ya fue actualizada en [CiInstalaConTokenAcotadoTest.php:23-30](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tests/Feature/CiInstalaConTokenAcotadoTest.php:23).

Las verificaciones actuales pasan, pero no prueban `ubuntu-22.04`, `ubuntu-24.04-arm` ni `ubuntu-latest`.

## Patrones de diseño (Refactoring Guru)

**No.** Es una política lineal de lista permitida en Bash/YAML; introducir Strategy, Chain of Responsibility u otro patrón añadiría indirección sin comportamientos intercambiables.

## Cambios al plan

La revisión repetida no cambia los criterios de aceptación: solo hace explícita la etiqueta hospedada permitida. Se reemplaza la expresión regular `ubuntu-*` por la comparación literal `ubuntu-24.04` y se agregan casos negativos para impedir regresiones.

## Tarea 1: política de runners y eliminación del atajo de Dependabot — cumplida

Archivos ya modificados y que no deben reescribirse:

- `.github/workflows/ci.yml`
- `.github/workflows/imagen.yml`
- `.github/workflows/preview.yml`
- `.github/workflows/supply-chain.yml`
- `tools/security/check-workflow-policy.sh`
- `tools/security/check-workflow-runners.sh`
- `tools/security/check-workflow-runners.test.sh`

El resultado requerido ya existe: los workflows usan la expresión canónica, el validador rechaza formas no permitidas y la política está cableada al CI.

Verificación exacta:

```bash
bash tools/security/check-workflow-runners.test.sh
bash tools/security/check-workflow-policy.sh
```

Salida esperada:

```text
check-workflow-runners.test.sh: OK
Política de runners OK: sin atajo de dependabot al Xeon y sin runners propios fuera de RUNNER_CI.
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

Criterios de aceptación:

- No aparece `github.actor == 'dependabot[bot]'` en los workflows.
- La expresión canónica sigue siendo idéntica en los diez jobs.
- `[self-hosted, isla-*]` continúa permitido para despliegues.
- Las formas multilínea y los runners indirectos continúan rechazados.

## Tarea 2: candado Pest de la expresión canónica — cumplida

Archivos ya modificados y que no deben reescribirse:

- `tests/Pest.php`
- `tests/Feature/CiInstalaConTokenAcotadoTest.php`

La constante `RUNNER_CI_XEON_O_GITHUB` ya coincide byte por byte con los workflows y la documentación ya indica que Dependabot cae a GitHub.

Verificación exacta:

```bash
! grep -rn "dependabot\[bot\]" tests/
php -l tests/Pest.php
php -l tests/Feature/CiInstalaConTokenAcotadoTest.php
```

Salida esperada:

```text
No output
No syntax errors detected in tests/Pest.php
No syntax errors detected in tests/Feature/CiInstalaConTokenAcotadoTest.php
```

Criterios de aceptación:

- Ningún test exige el antiguo atajo de Dependabot.
- La constante contiene exactamente la expresión canónica.
- Ambos archivos pasan `php -l`.

## Tarea 3: restringir Ubuntu a `ubuntu-24.04`

Archivos exactos:

- `tools/security/check-workflow-runners.sh`
- `tools/security/check-workflow-runners.test.sh`

### Test TDD completo

En [check-workflow-runners.test.sh](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.test.sh), conservar todo el contenido existente y añadir inmediatamente después del caso `hospedado`:

```bash
caso ubuntu_2204 'ubuntu-22.04'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_2204"

caso ubuntu_arm 'ubuntu-24.04-arm'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_arm"

caso ubuntu_latest 'ubuntu-latest'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_latest"
```

Primera verificación, antes de modificar el validador:

```bash
bash tools/security/check-workflow-runners.test.sh
```

Resultado esperado: salida distinta de cero, porque el validador actual acepta esos tres valores. Debe aparecer un mensaje con esta forma:

```text
FALLO: .../ubuntu_2204: se esperaba salida 1 y fue 0.
```

### Cambio exacto del validador

En [check-workflow-runners.sh:25](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:25), reemplazar:

```bash
hospedado='^ubuntu-[0-9]+\.[0-9]+(-arm)?$'
```

por:

```bash
hospedado='ubuntu-24.04'
```

En [check-workflow-runners.sh:47](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:47), reemplazar la condición:

```bash
elif [[ "$valor" != "$canonica" && ! "$valor" =~ $hospedado && ! "$valor" =~ $isla ]]; then
```

por:

```bash
elif [[ "$valor" != "$canonica" && "$valor" != "$hospedado" && ! "$valor" =~ $isla ]]; then
```

En [check-workflow-runners.sh:48](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:48), reemplazar únicamente el texto de la lista permitida:

```text
(expresión canónica, ubuntu-*, [self-hosted, isla-*])
```

por:

```text
(expresión canónica, ubuntu-24.04, [self-hosted, isla-*])
```

Actualizar también el comentario de [check-workflow-runners.sh:5-6](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:5):

```bash
# es una lista permitida incondicional: expresión canónica, ubuntu-24.04 o
# [self-hosted, isla-*]; todo otro valor falla.
```

No modificar la expresión canónica, la expresión `isla`, el análisis de multilínea ni los workflows.

### Verificación verde

```bash
bash tools/security/check-workflow-runners.test.sh
bash tools/security/check-workflow-policy.sh
shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh tools/security/check-workflow-policy.sh
actionlint .github/workflows/ci.yml .github/workflows/imagen.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml
git diff --check
```

Salida esperada:

```text
check-workflow-runners.test.sh: OK
Política de runners OK: sin atajo de dependabot al Xeon y sin runners propios fuera de RUNNER_CI.
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

`ShellCheck`, `actionlint` y `git diff --check` deben terminar con código `0` y sin salida adicional.

Criterios de aceptación:

- Se acepta exactamente `ubuntu-24.04`.
- Se rechazan `ubuntu-22.04`, `ubuntu-24.04-arm` y `ubuntu-latest`.
- Se siguen aceptando la expresión canónica y `[self-hosted, isla-*]`.
- Se siguen rechazando `custom-runner`, `inputs.runner`, `matrix.os`, YAML multilínea y el atajo de Dependabot.
- El diff queda limitado a `check-workflow-runners.sh` y `check-workflow-runners.test.sh`, con menos de 20 KB.

## Fuera de alcance

- No tocar nuevamente los diez `runs-on` de los workflows.
- No modificar `tests/Pest.php` ni `tests/Feature/CiInstalaConTokenAcotadoTest.php`.
- No cambiar los runners de despliegue `[self-hosted, isla-calify]`.
- No modificar `origin/main`, Docker, Laravel, Octane, dependencias, `composer.lock` ni `package-lock.json`.
- No instalar paquetes ni acceder a `.env`, llaves, certificados, tokens o archivos de credenciales.
- No ampliar la política a otros repositorios, presets o infraestructura.
- No crear documentación adicional.

PLAN_LISTO
# Plan revisado: `dependabot-sin-xeon`

Estado auditado: el worktree está limpio. Las tareas 1 y 2 ya están implementadas en `f5a93b0`, `ff24110` y `b9f794f`; se conservan. La única corrección pendiente corresponde a la revisión repetida.

## Diagnóstico

- Los diez jobs afectados ya eliminan el atajo `github.actor == 'dependabot[bot]'` y usan únicamente `vars.RUNNER_CI == 'xeon'`: [ci.yml:30](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:30), [ci.yml:176](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:176), [ci.yml:211](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:211), [ci.yml:411](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/ci.yml:411), [imagen.yml:39](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/imagen.yml:39), [preview.yml:23](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/preview.yml:23) y [supply-chain.yml:25](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/.github/workflows/supply-chain.yml:25), `:41`, `:80`, `:109`.

- La política ya está integrada en [check-workflow-policy.sh:52-55](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-policy.sh:52).

- La revisión-1 ya fue corregida: el validador aplica una lista permitida incondicional y rechaza valores arbitrarios o multilínea en [check-workflow-runners.sh:41-51](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:41). Sus pruebas cubren expresiones indirectas, `custom-runner`, claves alteradas y YAML multilínea en [check-workflow-runners.test.sh:60-110](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.test.sh:60).

- La revisión-2 sigue pendiente: [check-workflow-runners.sh:25](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:25) acepta cualquier `ubuntu-*`, y [check-workflow-runners.sh:47-48](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:47) lo permite. Debe aceptarse únicamente `ubuntu-24.04`.

- El candado Pest ya refleja la expresión canónica en [tests/Pest.php:71-73](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tests/Pest.php:71) y la documentación de Dependabot ya fue actualizada en [CiInstalaConTokenAcotadoTest.php:23-30](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tests/Feature/CiInstalaConTokenAcotadoTest.php:23).

Las verificaciones actuales pasan, pero no prueban `ubuntu-22.04`, `ubuntu-24.04-arm` ni `ubuntu-latest`.

## Patrones de diseño (Refactoring Guru)

**No.** Es una política lineal de lista permitida en Bash/YAML; introducir Strategy, Chain of Responsibility u otro patrón añadiría indirección sin comportamientos intercambiables.

## Cambios al plan

La revisión repetida no cambia los criterios de aceptación: solo hace explícita la etiqueta hospedada permitida. Se reemplaza la expresión regular `ubuntu-*` por la comparación literal `ubuntu-24.04` y se agregan casos negativos para impedir regresiones.

## Tarea 1: política de runners y eliminación del atajo de Dependabot — cumplida

Archivos ya modificados y que no deben reescribirse:

- `.github/workflows/ci.yml`
- `.github/workflows/imagen.yml`
- `.github/workflows/preview.yml`
- `.github/workflows/supply-chain.yml`
- `tools/security/check-workflow-policy.sh`
- `tools/security/check-workflow-runners.sh`
- `tools/security/check-workflow-runners.test.sh`

El resultado requerido ya existe: los workflows usan la expresión canónica, el validador rechaza formas no permitidas y la política está cableada al CI.

Verificación exacta:

```bash
bash tools/security/check-workflow-runners.test.sh
bash tools/security/check-workflow-policy.sh
```

Salida esperada:

```text
check-workflow-runners.test.sh: OK
Política de runners OK: sin atajo de dependabot al Xeon y sin runners propios fuera de RUNNER_CI.
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

Criterios de aceptación:

- No aparece `github.actor == 'dependabot[bot]'` en los workflows.
- La expresión canónica sigue siendo idéntica en los diez jobs.
- `[self-hosted, isla-*]` continúa permitido para despliegues.
- Las formas multilínea y los runners indirectos continúan rechazados.

## Tarea 2: candado Pest de la expresión canónica — cumplida

Archivos ya modificados y que no deben reescribirse:

- `tests/Pest.php`
- `tests/Feature/CiInstalaConTokenAcotadoTest.php`

La constante `RUNNER_CI_XEON_O_GITHUB` ya coincide byte por byte con los workflows y la documentación ya indica que Dependabot cae a GitHub.

Verificación exacta:

```bash
! grep -rn "dependabot\[bot\]" tests/
php -l tests/Pest.php
php -l tests/Feature/CiInstalaConTokenAcotadoTest.php
```

Salida esperada:

```text
No output
No syntax errors detected in tests/Pest.php
No syntax errors detected in tests/Feature/CiInstalaConTokenAcotadoTest.php
```

Criterios de aceptación:

- Ningún test exige el antiguo atajo de Dependabot.
- La constante contiene exactamente la expresión canónica.
- Ambos archivos pasan `php -l`.

## Tarea 3: restringir Ubuntu a `ubuntu-24.04`

Archivos exactos:

- `tools/security/check-workflow-runners.sh`
- `tools/security/check-workflow-runners.test.sh`

### Test TDD completo

En [check-workflow-runners.test.sh](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.test.sh), conservar todo el contenido existente y añadir inmediatamente después del caso `hospedado`:

```bash
caso ubuntu_2204 'ubuntu-22.04'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_2204"

caso ubuntu_arm 'ubuntu-24.04-arm'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_arm"

caso ubuntu_latest 'ubuntu-latest'
esperar 1 'fuera de vars.RUNNER_CI' "$tmp/ubuntu_latest"
```

Primera verificación, antes de modificar el validador:

```bash
bash tools/security/check-workflow-runners.test.sh
```

Resultado esperado: salida distinta de cero, porque el validador actual acepta esos tres valores. Debe aparecer un mensaje con esta forma:

```text
FALLO: .../ubuntu_2204: se esperaba salida 1 y fue 0.
```

### Cambio exacto del validador

En [check-workflow-runners.sh:25](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:25), reemplazar:

```bash
hospedado='^ubuntu-[0-9]+\.[0-9]+(-arm)?$'
```

por:

```bash
hospedado='ubuntu-24.04'
```

En [check-workflow-runners.sh:47](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:47), reemplazar la condición:

```bash
elif [[ "$valor" != "$canonica" && ! "$valor" =~ $hospedado && ! "$valor" =~ $isla ]]; then
```

por:

```bash
elif [[ "$valor" != "$canonica" && "$valor" != "$hospedado" && ! "$valor" =~ $isla ]]; then
```

En [check-workflow-runners.sh:48](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:48), reemplazar únicamente el texto de la lista permitida:

```text
(expresión canónica, ubuntu-*, [self-hosted, isla-*])
```

por:

```text
(expresión canónica, ubuntu-24.04, [self-hosted, isla-*])
```

Actualizar también el comentario de [check-workflow-runners.sh:5-6](/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.sh:5):

```bash
# es una lista permitida incondicional: expresión canónica, ubuntu-24.04 o
# [self-hosted, isla-*]; todo otro valor falla.
```

No modificar la expresión canónica, la expresión `isla`, el análisis de multilínea ni los workflows.

### Verificación verde

```bash
bash tools/security/check-workflow-runners.test.sh
bash tools/security/check-workflow-policy.sh
shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh tools/security/check-workflow-policy.sh
actionlint .github/workflows/ci.yml .github/workflows/imagen.yml .github/workflows/preview.yml .github/workflows/supply-chain.yml
git diff --check
```

Salida esperada:

```text
check-workflow-runners.test.sh: OK
Política de runners OK: sin atajo de dependabot al Xeon y sin runners propios fuera de RUNNER_CI.
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

`ShellCheck`, `actionlint` y `git diff --check` deben terminar con código `0` y sin salida adicional.

Criterios de aceptación:

- Se acepta exactamente `ubuntu-24.04`.
- Se rechazan `ubuntu-22.04`, `ubuntu-24.04-arm` y `ubuntu-latest`.
- Se siguen aceptando la expresión canónica y `[self-hosted, isla-*]`.
- Se siguen rechazando `custom-runner`, `inputs.runner`, `matrix.os`, YAML multilínea y el atajo de Dependabot.
- El diff queda limitado a `check-workflow-runners.sh` y `check-workflow-runners.test.sh`, con menos de 20 KB.

## Fuera de alcance

- No tocar nuevamente los diez `runs-on` de los workflows.
- No modificar `tests/Pest.php` ni `tests/Feature/CiInstalaConTokenAcotadoTest.php`.
- No cambiar los runners de despliegue `[self-hosted, isla-calify]`.
- No modificar `origin/main`, Docker, Laravel, Octane, dependencias, `composer.lock` ni `package-lock.json`.
- No instalar paquetes ni acceder a `.env`, llaves, certificados, tokens o archivos de credenciales.
- No ampliar la política a otros repositorios, presets o infraestructura.
- No crear documentación adicional.

PLAN_LISTO
