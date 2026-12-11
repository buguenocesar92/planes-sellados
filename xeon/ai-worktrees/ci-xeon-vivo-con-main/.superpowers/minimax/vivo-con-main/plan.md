# Plan: vivo-con-main — integrar origin/main en la rama viva del CI

Objetivo: la rama viva `feature/ci-prioridad-deploy-20261129` (checkout vivo del despachador) va 45 commits detrás de
`origin/main`, y `main` no tiene sus 27 commits propios: prioridad en caliente, rescate de ajustes en vivo y
préstamo de slots. Esta rama, `feature/vivo-con-main-20261201`, nace del vivo y le incorpora `origin/main` con un merge.
Queda así un árbol único que contiene las dos historias, para desplegarlo en la ventana y llevarlo luego a `main` por PR.

## Diagnóstico (con archivo y línea de la rama viva)

`git merge origin/main` deja tres archivos en conflicto. El resto se fusiona solo.

1. `despachador.sh`, un bloque de unas 65 líneas en el bucle principal, justo antes de `if (( ${#ORDEN[@]} > 0 && slots_servidos > 0 ))`.
   - **El vivo (HEAD)** reemplazó el bucle plano de reparto por `repartir_vuelta` (definida en `despachador.sh:930`,
     con reparto por niveles de prioridad) y, a continuación, por la publicación de la demanda restante:
     `restante`, `demanda_publicar`.
   - **main** conservó el bucle plano, pero le agregó `ult` (índice en ORDEN del último repo lanzado). La rotación
     pasó a ser `ROTACION_OFFSET=$(( (ROTACION_OFFSET + ult + 1) % ${#ORDEN[@]} ))`. Ese cambio está en el contexto
     fusionado, fuera del conflicto. Lo prueba el test «A4» de `tests/test-reparto-slots.bats` (commit f3d8a1e).
   - **Si se resuelve tomando solo HEAD**, `ult` queda sin definir y la rotación se rompe: con `set -u` aborta, sin
     él avanza mal. Si se toma solo main, se pierden la prioridad y la demanda publicada.
2. `release-main.sh`, tres bloques: el índice de comprobaciones de la línea 2, la lectura de `head_pr` y el `if` de fusión.
   - main es la versión más nueva: lee el head ANTES de verificar los checks (TOCTOU, #39), valida el sha con
     `^[0-9a-f]{40}$` y agrega `gate_head_intacto` y la validación de la URL del PR.
   - El vivo tiene la versión anterior del mismo endurecimiento.
3. `tests/test-release-main-checks.bats`: los dos lados agregaron el archivo (add/add). La versión de main trae el
   `gh` falso de los checks de main.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón nuevo. Es una resolución de merge: conserva la función `repartir_vuelta` del vivo y le agrega la global `ult` que main ya usa. Introducir un patrón cambiaría comportamiento fuera del alcance de la integración.

## Tarea 1 — resolver el merge

El constructor:
1. Corre `git merge --no-commit origin/main` en este worktree.
2. Resuelve los tres archivos como se indica abajo.
3. Agrega solo esos tres archivos con `git add -- <los 3>`. Es la única excepción a `git commit --only`, porque se trata de un merge en curso.
4. Commitea el merge: `git commit -m "merge: origin/main entra al vivo (prioridad en caliente + rotación por último lanzado + release-main de main)"`.

Resolución exacta de cada archivo:

- **`despachador.sh`.**
  - Conservar el lado HEAD del bloque: `repartir_vuelta`, el comentario y `restante`/`demanda_publicar`.
  - Poner el comentario de main sobre la rotación («La vuelta siguiente empieza por el repo siguiente al ULTIMO LANZADO…») en lugar del comentario de HEAD que dice «La ventana rota por los slots servidos…».
  - Además, en `repartir_vuelta`:
    - declarar `ult` como global inicializada en `ult=-1` junto a `slots_servidos=0` (no con `local`);
    - asignar `ult=$i` justo después de `slots_servidos=$(( slots_servidos + 1 ))`;
    - actualizar el comentario de cabecera de la función: «deja en las globales slots_servidos cuántas VMs pidió y ult el índice en ORDEN del último repo lanzado».
- **`release-main.sh`.**
  - Tomar el lado origin/main en los tres bloques.
  - Después, comprobar que los números de línea del comentario `INDICE DE COMPROBACIONES` coincidan con el archivo resultante (`grep -n`) y corregirlos si no.
- **`tests/test-release-main-checks.bats`.**
  - Tomar la versión de origin/main.
  - Si la versión HEAD (`git show HEAD:tests/test-release-main-checks.bats`) tiene algún `@test` cuyo nombre no esté en la de main, agregarlo adaptado al `gh` falso de main.

Verificación de la Tarea 1:
- Rojo, antes de resolver: no hace falta registrarlo con `--rojo`. El test A4 lo cubre main y el merge no puede quedar a medias.
- Verde:
  - `bash $S/verificar.sh vivo-con-main 1 '~/bin/carga-segura vcm-reparto -- bats tests/test-reparto-slots.bats tests/test-prioridad-conf.bats tests/test-release-main-checks.bats < /dev/null'`
  - Los tres archivos deben salir sin ningún `not ok`, y A4 debe pasar.

## Tarea 2 — suite completa y escáneres

- `bash $S/verificar.sh vivo-con-main final '~/bin/carga-segura vcm-bats -- bats tests/ < /dev/null'`
  - Se admiten SOLO estos 5 rojos de línea base, que dependen del host y fallan igual en la rama viva:
    - «config.sh sirve credenciales-graneros»
    - «--seco: el servicio lleva TimeoutStartSec=240 y no llama a systemctl»
    - «desde una ruta efimera se niega a instalar y no toca systemd»
    - «desde una ruta estable instala las dos unidades»
    - «si la unidad municipal no declara CI_SLOTS usa el de config.sh (7) y se niega»
  - Cualquier otro `not ok` se corrige.
- `bash $S/verificar.sh vivo-con-main final '~/bin/carga-segura vcm-desp -- bash tests/test-despachador.sh < /dev/null'`
- `bash $S/verificar.sh vivo-con-main final 'shellcheck despachador.sh release-main.sh'`
- `bash $S/verificar.sh vivo-con-main final 'red-team-fuzzer .'`
- `bash $S/verificar.sh vivo-con-main final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- No cambiar `CI_SLOTS` ni `CI_MEM_RESERVA_GB`, ni ningún valor de `config.sh` distinto del que deje el merge.
  `config.sh` NO está en conflicto. Si el merge automático cambia `CI_SLOTS`, se deja el valor del vivo (4) y se avisa en el commit.
- No tocar `prioridad.conf`, `lanzar-vm`, `instalar-host.sh`, unidades systemd ni `.githooks`.
- Prohibido usar o exportar `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO`. Todo lo pesado pasa por `~/bin/carga-segura`.
- No push, no PR, no desplegar, no reiniciar el despachador.

PLAN_LISTO
