# desplegar-asistente-portal: ASISTENTE_APAGADO del portal tras traer main a feature/hefesto-desplegar (PR #66)

> Regla de César del 2-dic, 02:30: sin CI/CD en el Xeon. Local solo el test puntual por carga-segura; la suite
> completa la corre el CI del PR en GitHub.

## Diagnóstico
- El merge de origin/main (d9bd6a8, padres 2c24f92 y 65fff12) chocó en `group_vars/contabo/vars.yml`: main (#68)
  agregó `ASISTENTE_APAGADO: "true"` al env del portal dentro de `islas_lista`, y esta rama ya no tiene `islas_lista`
  en vars.yml (las islas viven en `islas/*.yml`). La resolución lo llevó a `islas/portal.yml`, env, después de
  `APP_ENV: production`. Hunk revisable con `git diff 2c24f92 d9bd6a8 -- islas/portal.yml`.
- `tests/hefesto-islas.bats` «migración: islas_lista después …» comparaba contra el fixture
  `tests/fixtures/migracion/islas-lista-a318168.json` y fallaba en el CI de #66 (línea 161). El commit 637d5b2
  compara contra el fixture más ese único cambio (lista cerrada), con jq.
- Ambos cambios ya están commiteados. Base de este slug: d9bd6a8 (la revisión ve 637d5b2; el hunk del merge se lee
  con el diff de arriba).

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. El cambio son aserciones de tests bats sobre datos declarativos (YAML/JSON): no hay
  jerarquías, objetos ni flujo que un patrón ordene. Se sigue el patrón local del repo: listas cerradas explícitas
  (como `mixtos`) y comparación contra un fixture con los cambios admitidos enumerados.

## Tarea 1: el portal lleva ASISTENTE_APAGADO y la migración solo admite ese cambio
Ya implementada (islas/portal.yml en d9bd6a8 y tests/hefesto-islas.bats en 637d5b2). No reescribas nada.
Comando literal (mismo para rojo y verde):
`~/bin/carga-segura desplegar-asistente-portal-t1 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f 'migración: islas_lista después' tests/hefesto-islas.bats`
1. Rojo: `git checkout 2c24f92 -- islas/portal.yml` (portal sin ASISTENTE_APAGADO, test en HEAD) y
   `bash $S/verificar.sh desplegar-asistente-portal 1 --rojo '<comando literal>'`. Debe salir distinto de 0.
2. `git checkout HEAD -- islas/portal.yml` y `bash $S/verificar.sh desplegar-asistente-portal 1 '<comando literal>'`.
   Debe salir 0. `git status` limpio al terminar; nunca commitees el estado de 2c24f92.

## Final
1. `bash $S/verificar.sh desplegar-asistente-portal final 'red-team-fuzzer .'`
2. `bash $S/verificar.sh desplegar-asistente-portal final 'universal-pattern-detector --with-semgrep .'`
3. Lo corre el arquitecto, no el constructor (el CI de #66 queda rojo hasta integrar desplegar-smoke-argv):
   `bash $S/verificar.sh desplegar-asistente-portal final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

## Fuera de alcance
- El rojo de `tests/hefesto-desplegar.bats:387` (smoke argv contra string): lo cierra el carril desplegar-smoke-argv.
- Cualquier otro archivo. Sin docker. No subir CARGA_MAX_*. El constructor NO corre dentro de carga-segura.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO
