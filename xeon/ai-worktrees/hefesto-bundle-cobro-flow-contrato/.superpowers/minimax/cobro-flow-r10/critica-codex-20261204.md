# Crítica Codex (codex exec -s read-only), 4-dic, r10 — veredicto literal

No ejecuté tests ni accedí a la red.

1. `.superpowers/minimax/cobro-flow-r10/plan.md:7` referencia `.superpowers/minimax/cobro-flow-r10/critica-codex-20261204.md`, pero ese archivo no existe.  
   Corrección: crear el artefacto antes de `PLAN_LISTO` o eliminar la afirmación.

2. La prueba de `.superpowers/minimax/cobro-flow-r10/plan.md:69-86` no prueba “dueño el usuario de n8n”: el `docker` falso ejecuta `sh` localmente y solo comprueba contenido, modo y argumentos. Tampoco valida el usuario efectivo de `tests/n8n/harness.sh:293`.  
   Corrección: añadir una prueba runtime que compruebe dentro del contenedor `id -u`, propietario/modo de `/tmp/creds.json` e importación exitosa.

3. `.superpowers/minimax/cobro-flow-r10/plan.md:16-18` afirma que `docker cp` conserva el UID del runner, pero el código (`tests/n8n/harness.sh:325-327`) no demuestra esa semántica; la prueba tampoco inspecciona UID/GID.  
   Corrección: verificar explícitamente `stat -c '%u:%g %a'` dentro del contenedor y formular el diagnóstico como “propietario distinto de n8n” si eso es lo observado.

4. La verificación verde (`.superpowers/minimax/cobro-flow-r10/plan.md:96-97`) solo ejecuta tests estáticos, `shellcheck` y `bash -n`; la verificación local final (`:110`) excluye `tests/n8n`. El comportamiento que se corrige solo se valida remotamente después del push (`:118-122`).  
   Corrección: añadir una verificación final runtime del harness, filtrada al contrato Flow, con salida TAP y código 0 esperados.

5. Hay una dependencia de entrega no cerrada: `.superpowers/minimax/cobro-flow-r10/plan.md:34` prohíbe al constructor hacer push, pero `:118` presupone que la rama ya fue publicada.  
   Corrección: añadir un handoff explícito al coordinador/arquitecto y una precondición que documente quién publica y cuándo se ejecuta la comprobación remota.

6. El control de alcance (`.superpowers/minimax/cobro-flow-r10/plan.md:102-103`) cuenta commits desde `7b18e6c`, pero no comprueba que ese commit sea ancestro de `HEAD` ni que el diff de `tests/n8n/harness.sh` sea exactamente la sustitución prevista.  
   Corrección: añadir `git merge-base --is-ancestor 7b18e6c HEAD` y una comparación exacta del hunk.

7. Con `set -euo pipefail` (`tests/n8n/harness.sh:22`), si falla `import:credentials` (`:327`), la eliminación inmediata de `:328` se omite; la limpieza depende exclusivamente del trap externo. Además, `/tmp/creds.json` es un nombre predecible.  
   Corrección: proteger la limpieza con un `trap`/bloque `if` y usar una ruta temporal aleatoria, o documentar y verificar explícitamente el aislamiento del contenedor desechable.

CRITICA: OBJECIONES
