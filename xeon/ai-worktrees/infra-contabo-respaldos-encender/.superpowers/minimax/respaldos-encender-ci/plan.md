# respaldos-encender-ci: los tests de la base admiten las claves de respaldos encendidas (CI de PR #71)

> Regla de César del 2-dic, 02:30: sin CI/CD en el Xeon. Local solo el test puntual por carga-segura; la suite
> completa la corre el CI del PR en GitHub.

## Diagnóstico (CI de #71 tras traer feature/hefesto-desplegar, 1bb58a3)
- respaldos-encender agregó a `group_vars/contabo/vars.yml` respaldos_activo, respaldos_restaurar_activo,
  respaldos_r2_bucket_lock_dias, respaldos_supabase_uuid y respaldos_repos_adicionales. Tres tests de la base
  comparaban vars contra la foto anterior o no cargaban las islas:
  - `tests/multi-servidor.bats` «sin SERVIDOR, vmi3479100 resuelve las mismas variables no secretas…» (~línea 151):
    falla por claves nuevas no admitidas.
  - `tests/hefesto-islas.bats` «migración: islas_lista después …» (dict `nuevas`, ~línea 174) y «barrido: los 27
    tests…» (~línea 196): respaldos-encender.bats y respaldos-inmutable.bats nombran vars.yml de contabo sin estar
    clasificados.
  - `tests/respaldos-adicionales-contabo.bats` test 4 «el uuid de Supabase…»: con vars_contabo entran las islas y la
    validación exige respaldos_restic_claves de isla-portal, isla-control e isla-calify.
- El cambio exacto está en `/home/cesar/ai-worktrees/_planes/infra-dev78/r71-directo.patch` (un archivo por tarea). Es la especificación: aplícalo tal cual con
  `git apply --include=<archivo> /home/cesar/ai-worktrees/_planes/infra-dev78/r71-directo.patch` en el paso verde, sin reformularlo.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. El cambio son aserciones de tests bats sobre datos declarativos (YAML/JSON): no hay
  jerarquías, objetos ni flujo que un patrón ordene. Se sigue el patrón local del repo: listas cerradas explícitas
  (como `mixtos`) y comparación contra un fixture con los cambios admitidos enumerados.

## Tarea 1: multi-servidor admite las claves de respaldos con sus valores exactos
Comando literal: `~/bin/carga-segura respaldos-encender-ci-t1 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f 'sin SERVIDOR, vmi3479100 resuelve' tests/multi-servidor.bats`
Rojo con el árbol actual (--rojo, debe salir ≠0); `git apply --include=tests/multi-servidor.bats`; verde (sale 0); commit.
Acepta: respaldos_activo True, respaldos_restaurar_activo True, respaldos_r2_bucket_lock_dias 30,
respaldos_supabase_uuid "PENDIENTE" asertados por valor, respaldos_repos_adicionales asertado como lista.

## Tarea 2: hefesto-islas: nuevas claves en la migración y lista cerrada sin_islas en el barrido
Comando literal: `~/bin/carga-segura respaldos-encender-ci-t2 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f 'migración: islas_lista después|barrido: los 27' tests/hefesto-islas.bats`
Rojo (--rojo, ≠0); `git apply --include=tests/hefesto-islas.bats`; verde; commit.
Acepta: `sin_islas="respaldos-encender respaldos-inmutable"` y cada archivo de esa lista no nombra islas_lista
(si lo nombra, el test falla con «<archivo> nombra islas_lista»).

## Tarea 3: respaldos-adicionales usa vars_contabo y trae las claves restic de las islas
Comando literal: `~/bin/carga-segura respaldos-encender-ci-t3 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats tests/respaldos-adicionales-contabo.bats`
Rojo (--rojo, ≠0); `git apply --include=tests/respaldos-adicionales-contabo.bats`; verde (5/5); commit.

## Final
1. `bash $S/verificar.sh respaldos-encender-ci final 'red-team-fuzzer .'`
2. `bash $S/verificar.sh respaldos-encender-ci final 'universal-pattern-detector --with-semgrep .'`
3. Lo corre el arquitecto, no el constructor:
   `bash $S/verificar.sh respaldos-encender-ci final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

## Fuera de alcance
- Código de roles y group_vars: no se tocan. Solo los tres archivos de test.
- Sin docker. No subir CARGA_MAX_*. El constructor NO corre dentro de carga-segura: cada test va envuelto una vez.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
