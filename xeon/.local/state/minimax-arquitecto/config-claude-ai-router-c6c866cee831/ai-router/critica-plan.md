Revisé el plan contra el código. Casi todas las referencias archivo:línea coinciden con el código real: `comun.sh:45-89`, `criticos.sh:42/313-334/373/484-487/615-621/650-653/674-678`, `proveedores.sh:147-151/434-461/713-747/890-931/980-1010`, `claude-arquitecto.sh:81-86` y `bin/copilot-worker:26/62/75-85/135/160-166`. Aun así quedan defectos que un implementador que sigue el plan al pie de la letra reproduciría.

1. **Contradicción en las guardas de Copilot: `copilot2:` no se ejecutaría en worktrees.** La línea 240 dice que las guardas de `criticos.sh:313-334` «quedan fuera del bucle, con sus `return`». Eso incluye el paso 2 (`criticos.sh:322-327`), que llama `_copilot_cuenta` sin `COPILOT_CUENTA`. Esa función solo mira `realpath "$REPO"` (`proveedores.sh:721-728`), así que en un worktree fuera de `~/Dev` devuelve 1. La crítica entonces sale con 6 antes de llegar a `copilot2:`. La línea 249 hace lo mismo en el caso `copilot` de `consultar` («se omite»). La crítica 9 #5 pide evaluar la guarda por destino, pero ni deroga esas dos líneas ni trae un test para el crítico.
   - **Corrección:** fuera del bucle de `_critico_copilot` quedan solo el veto por entidad (313-320) y la guarda del worker (329-334). La guarda de cuenta (322-327) entra al bucle: `copilot:` exige `_copilot_cuenta` distinta de vacío y de `muni-graneros`; `copilot2:` exige `_router_repo_personal`. Lo mismo vale para el caso `copilot` de `consultar` (línea 249).
   - **Test:** repetir el test de la crítica 9 #5 también con `bash "$ARQ" sellar demo` (crítico) en el worktree `$BATS_TEST_TMPDIR/wt`, sin `COPILOT_CUENTA` exportada. Debe afirmar que el worker recibe `COPILOT_CUENTA=cbuguenom3lla`.

2. **`agy2:` en el revisor puede usar la cuenta 1 sin que nadie lo note.** El plan promete «Nunca usa en silencio la cuenta 1». En la crítica eso se cumple: `$HOME` y `/run` van en tmpfs (`criticos.sh:416,421`). En el revisor no: `gemini_lectura` monta toda la raíz en solo lectura (`proveedores.sh:193-208`, `_raiz_por_partes`). Quedan visibles `/run/user/<uid>` (bus de sesión y llavero) y `~/.local/share` y `~/.cache` de la cuenta 1. Solo se tapan `~/.gemini` y `~/.config/antigravity`, por la crítica 9 #4. El Test A solo revisa argumentos de bwrap, así que pasaría aunque agy autentique con la cuenta 1. Si eso ocurre, el router cree que rota cuentas y una pausa de `agy2:` se atribuye a la cuenta equivocada.
   - **Corrección:** con `agy2`, `gemini_lectura` agrega `--tmpfs "$HOME"` y `--tmpfs /run` (más el `resolv.conf`, como en `criticos.sh:416-419`) justo después de `RAIZ`. Recién después monta `$REPO`, `$STATE` y `priv2`, y luego las máscaras.
   - **Test:** con agy2, los índices de `--tmpfs $HOME` y de `--tmpfs /run` en los argumentos de bwrap son menores que el índice del `--ro-bind $REPO`.
   - **Alternativa:** dejar `agy2:` fuera del revisor hasta la prueba en vivo.

3. **El test de `core.fsmonitor` (crítica 8 #5) pasa aunque falte la protección.** `git rev-parse --git-common-dir` y `--show-toplevel` no ejecutan el hook de fsmonitor: Git solo lo consulta al refrescar el índice (`status`, `diff`, `add`). El testigo no aparecería ni quitando `-c core.fsmonitor=false`.
   - **Corrección:** eliminar ese test, o reemplazarlo por una comprobación de forma declarada como tal: `grep -c -- '-c core.fsmonitor=false rev-parse' scripts/router.sh` mayor o igual a 1.
   - En el plan, quitar la frase que lo presenta como prueba de comportamiento.

4. **`_router_repo_personal` no tiene archivo asignado y su criterio es ambiguo.** La crítica 7 #5 dice «toplevel o git-common-dir»; la crítica 8 #5 da solo el comando del common-dir. Además, los tests 28-31 de la Tarea 1 la necesitan, pero el plan no dice dónde se define.
   - **Corrección:** se define en `router.sh` (Tarea 1). El criterio único es: `c="$(git -C "$REPO" -c core.fsmonitor=false rev-parse --path-format=absolute --git-common-dir)"`, luego `realpath -e -- "$c"`, y el resultado debe estar bajo `realpath -e -- "$HOME/Dev/personal"` seguido de `/`. Sin la condición del toplevel. Sin `REPO`, o si algún `realpath` falla, sale 1.

5. **No está claro cómo crear el directorio del estado cuando falta `~/.cache` (test 14).** La línea 75 dice «se intenta `mkdir`; solo si lo creó, `chmod 700`». Un `mkdir` sin `-p` falla si `~/.cache` no existe, y con `-p` no se puede saber si lo creó.
   - **Corrección:** `if [[ ! -e "$dir" ]]; then mkdir -p -- "$dir" && chmod 700 -- "$dir"; fi`, dentro del subshell con `umask 077`. Después vienen las comprobaciones `-O`, `! -L` y sin escritura para grupo ni otros. Si `$dir` existe y no es directorio, sale 2.

6. **`ARQ_ENFRIAMIENTO_MIN=0` cambia de sentido sin que el plan lo diga.** `comun.sh:39` documenta «0 desactiva el enfriamiento». Con el router, 0 desactiva cuota y sesión, pero no `agotado`. Además, el aviso «una sola vez» de `sesion` depende de que exista una entrada vigente, así que con 0 se repetiría en cada llamada.
   - **Corrección:** decirlo en SKILL.md y en el comentario de `comun.sh:39`.
   - **Tests:** con `ARQ_ENFRIAMIENTO_MIN=0`, `cuota` no pausa y `agotado` sí pausa.

7. **Una respuesta vacía de agy podría contar como éxito.** La línea 169 acepta `rc==0` y `status=="SUCCESS"`, pero no revisa el tipo de `.result.response`. Si llega `null` o un objeto, `jq -r` imprime `null` y el revisor recibe «null» como si fuera una revisión.
   - **Corrección:** el éxito exige además `(.result.response|type)=="string"` y que no esté vacía. Si no se cumple, rc 1 con el error `respuesta vacía de agy`.
   - **Test:** el mock emite `{"event":"result","result":{"status":"SUCCESS","response":null}}` con exit 0; `consultar` registra `error`, no `ok`.

8. **No está definido a qué stream va el NDJSON de agy en `gemini_lectura`.** La crítica 6 #12 crea `agy-in.*` y `agy-texto.*`, pero no dice dónde se captura la salida de agy.
   - **Corrección:** capturar stdout en `mktemp "$STATE/agy-out.XXXXXX"` (600), borrarlo junto con los otros dos, e incluir `agy-out.*` en el test de «no quedan temporales».

9. **«SIN CUOTA: próximo» (crítica 6 #10) es ambiguo.** «Todos los destinos de un tipo» no dice si el tipo es el proveedor o la clase de pausa.
   - **Corrección:** se emite al terminar el bucle de un proveedor (`gemini` o `copilot`) en `consultar` y en cada crítico, solo si todos sus destinos se saltaron por pausa. Se calcula con `router_proxima_liberacion` sobre esa lista.
   - **Test:** también en el crítico Gemini, no solo en el revisor.

10. **La ruta de `gh-student2` en el worker no es fija como dice el plan.** La línea 433 afirma «la ruta es fija», pero `$HOME/.config/gh-student2` depende de `HOME`, que viene del entorno. El worker, en cambio, fija `MUNI_REAL` por diseño (`copilot-worker:21-22`).
    - **Corrección:** `GH2_DIR="${COPILOT_GH2_DIR_TEST:-/home/cesar/.config/gh-student2}"`, con el override usado solo por el test, igual que `COPILOT_DEV_RAIZ` (línea 24). El test de la Tarea 4 exporta ese override en lugar de depender de `HOME`.
    - O bien quitar «fija» del texto y aceptar `HOME` de forma explícita.

11. **Riesgo legal no cubierto.** El plan registra el riesgo de usar varias cuentas para eludir límites. No registra otro: los nombres `*-student2` y `cbuguenom3lla` sugieren que son cuentas educativas, y si es así, sus términos suelen prohibir uso comercial. Hefesto es una empresa.
    - **Corrección:** antes de sellar, confirmar con César si son cuentas de estudiante y anotar la decisión en «Segundas cuentas».
    - Mientras no se resuelva, limitar las segundas cuentas a la entidad `personal`, sin `hefesto`.

CRITICA: OBJECIONES
