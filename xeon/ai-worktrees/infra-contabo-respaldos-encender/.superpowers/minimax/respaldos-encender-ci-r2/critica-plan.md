He revisado el plan de `respaldos-encender-ci-r2` contra el código y la skill. Encontré seis objeciones; dos son de fondo (la 1 y la 2). No pude ejecutar git (solo lectura), así que no pude ver los archivos de `e92440b`. Lo que el plan afirma sobre los hunks de ellos lo comprobé solo por partes, con el worktree `infra-contabo-registro-tls`.

**Lo que sí cuadra con el código:**
- Las tres aserciones de `forget_argv` existen tal como las describe la Tarea 2 (`tests/respaldos-inmutable.bats:84`, `:91`, `:96`).
- La línea `local … consulta … manifiesto` coincide (`roles/respaldos/files/hefesto-restauracion:169`), y el bloque de `comparar_exactos` son 5 líneas (`:207-211`).
- `cargar_backend` (`roles/respaldos/files/respaldo:103-107`), `general.env.j2:5-6`, el set `nuevas` (`tests/hefesto-islas.bats:178-179`) y `sin_islas` (`:202`) son como dice el Diagnóstico.
- Existen todos los archivos y nombres de test que filtra la Tarea 3.
- `.superpowers/` está en `.gitignore:12`, así que el `status --porcelain` del paso 5 no se ensucia.

## Objeciones

1. **La excepción de «rojos de base» de la Tarea 3 no la acepta la compuerta.** En `comprobar-entrega.sh:143-150` (regla 3), el último bloque `rojo=0` de cada par (tarea, comando) tiene que salir con 0. Que el comando 6 o el 7 salga rojo bajo `verificar.sh … 3 '…'` deja el par en rojo, y la regla 4 (`:160-166`) además marca «Tarea 3 sin verificación en verde». La compuerta no lee `rojos-base.md`, así que el constructor cumpliría el plan y `revisar` rechazaría igual.
   **Corrección:** correr primero los comandos 6 y 7 **fuera** de `verificar.sh`.
   - Si salen verdes, registrarlos con `verificar.sh`.
   - Si alguno sale rojo, escribir `bloqueo.md` y parar, para que el arquitecto replanifique con un filtro `bats -f` que excluya por nombre exacto los rojos de base comprobados.
   - Quitar la frase «salvo rojos de base documentados en `rojos-base.md`» de los criterios de aceptación.

2. **La base para comparar se arma con `git archive`, y eso da falsos «rojos de base».** El paso «Rojo de base» (la línea del `mktemp`/`git archive`) produce un árbol sin `.git`. Los tests que miran lo versionado (`git -C "$RAIZ" …`, `ls-files`) fallan en ese árbol por la falta de `.git`, no por el código. Entre los ocho de ellos puede haber varios así (`estructura.bats`, `documentacion-desfasada.bats`). Una regresión real de la fusión pasaría por rojo de base. El plan solo dice «anótalo», que no lo resuelve. Además, `mktemp -d /tmp/claude-1000/r71-base.XXXXXX` falla si ese directorio padre no existe.
   **Corrección:** usar `git -C <ruta> worktree add --detach "$(mktemp -d)/base" e92440b4941c554ff139ea2af997daa21f8e6b6a`, correr ahí los tests con el mismo `PATH`, y al final `git -C <ruta> worktree remove --force <dir>`. Esto no cambia la rama del carril; permitirlo explícitamente en «Prohibido».

3. **La evidencia de la PR (paso 4b) pasa aunque `gh` falle o no haya checks.** `test -z "$(gh pr checks … -q …)"` descarta el código de salida de `gh`. Con un error de red o autenticación, con «no checks reported» o con los checks aún pendientes (`gh` sale con 8), la salida queda vacía y el test da verde. Tampoco exige que `Tests (bats)` exista y esté en `pass`.
   **Corrección:**
   ```
   c=$(gh pr checks 71 -R Hefesto-spa/infra-contabo --json name,bucket) && test "$(jq "[.[]|select(.name==\"Tests (bats)\" and .bucket==\"pass\")]|length" <<<"$c")" -eq 1 && test -z "$(jq -r ".[]|select(.bucket!=\"pass\" and (.bucket!=\"skipping\" or .name==\"Tests (bats)\"))|.name" <<<"$c")" && test "$(jq length <<<"$c")" -ge 3
   ```
   Se suma la comparación de `headRefOid` que ya trae el plan.

4. **Falta qué hacer si un escáner falla por código que trae la fusión.** La regla 5 (`comprobar-entrega.sh:169-184`) exige `red-team-fuzzer` con salida 0, porque cambian archivos que no son `.md`. Ahora el escaneo de `.` incluye los 107 commits de ellos, y la Tarea final no dice qué hacer si sale 1.
   **Corrección:** si `red-team-fuzzer .` sale distinto de 0, correrlo fuera de `verificar.sh` sobre el worktree de base de la objeción 2. Si el hallazgo también está en `e92440b`, escribir `bloqueo.md` y parar. Nunca tocar código de ellos para silenciarlo.

5. **El alcance de la revisión no está garantizado.** El paso 5 dice que el revisor mira solo `git show --cc <merge>`. Pero `revisar` y la compuerta comparan contra la base sellada (`cambiados.txt` = diff desde la base, `comprobar-entrega.sh:13-14`). Esa base es `81f2158`, así que el revisor recibe también los cambios de los 107 commits, en zona sensible y con `ARQUITECTO_CADENA=claude`. Eso puede reventar el contexto o producir CAMBIOS sobre código ajeno.
   **Corrección:** declarar en «Fuera de alcance» que los hallazgos sobre archivos que no son los 6 en conflicto ni `tests/respaldos-inmutable.bats` no son de esta ronda. Pegar en el plan la salida de `git diff --stat 81f2158 e92440b` para que el revisor sepa qué viene de la base.

6. **Hay pasos ambiguos para un constructor literal.**
   - (a) Los `git -C …` con puntos suspensivos (pasos 1, 3 y 5 de la Tarea 1, y el commit de la Tarea 2): escribir la ruta completa.
   - (b) La comprobación del paso 3 dice «desde la raíz del worktree» usando sustitución de procesos, mientras las reglas prohíben `cd`. Escribirla como `env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender bash -c 'diff <(…) <(…)'`.
   - (c) En el hunk de `.PHONY`, «las líneas 1, 2 y 3 quedan como las de ELLOS»: las líneas 1-2 no están en conflicto. Decir «la tercera línea queda exactamente igual a la de `e92440b`» y dar su texto literal, que en `infra-contabo-registro-tls/Makefile:50` es `	tenants-host-quitar purgas-pendientes purga-aprobar escrow-traer despachador-credenciales bundle-empaquetar empaquetar isla-secretos isla-secreto-pegar instalar-chequeo-xeon \`.

CRITICA: OBJECIONES
