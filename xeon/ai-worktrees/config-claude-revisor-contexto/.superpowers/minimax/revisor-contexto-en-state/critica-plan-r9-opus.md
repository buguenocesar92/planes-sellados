Revisé el plan contra el código real. Casi todas sus referencias son correctas: `claude-arquitecto.sh:632`, `:629-631`, `:686`, `:1130-1135`, `:1241`; `proveedores.sh:79/117/528`, `:718-736`; `_copilot_redactar` en `proveedores.sh:598`; `git_seguro` en `:641-653`; `minimax-construye.sh:17`; `SKILL.md:45`; y los helpers `arg_de`, `arg_tras`, `args`, `estado`, `crear_clave` y `con_trabajo`. También es correcto el razonamiento de ra4: con el mismo tamaño solo cambia el mtime, así que git compara el contenido y pasa por el filtro `clean`. Hay una objeción bloqueante y una menor.

1. **El test ra2 depende del entorno y fallará en GitHub. Bloqueante.**
   - **Problema:** en `tests/claude-arquitecto.bats:31`, `WORK="$REPO/.superpowers/minimax/demo"` está dentro del repo de prueba, y ese repo no tiene `.gitignore`. Cuando se genera `status.txt` ya existen dos archivos sin rastrear del propio flujo:
     - `$WORK/plan.md`, que deja `planificar` (se comprueba en `:104`);
     - `$WORK/verificacion.txt`, que deja `con_trabajo` (`:49`).
   - **Consecuencia:** con `--untracked-files=all`, el conteo sale `4`, no `2`. Además, esta suite no aísla `HOME` (`aislar.bash` no lo toca, a diferencia de `respaldo.bats:73`). Si el `core.excludesFile` global de quien la corre ignora `.superpowers/`, el conteo da `2` y el test pasa en local. En el runner de GitHub, sin esa exclusión, da `4` y el test falla.
   - **Corrección exacta en ra2:** antes de `revisar`, fijar `export GIT_CONFIG_GLOBAL=/dev/null` y `printf '.superpowers/\n' > "$REPO/.git/info/exclude"`. Esto deja el conteo determinista. La alternativa es calcular el esperado dentro del test: `esperado="$(git -C "$REPO" status --porcelain=v1 --untracked-files=all | grep -c '^?? ')"` y después `grep -qxF "# $esperado archivos sin rastrear (nombres omitidos)" "$s/status.txt"`, además de `[ "$esperado" -ge 2 ]`. En los dos casos se mantienen las aserciones `run -1` que comprueban que no aparecen nombres ni RUT.

2. **`status.txt` empieza con una línea vacía cuando no hay cambios rastreados. Menor.**
   - **Problema:** en el paso 2 de la Tarea 2, `grep -v '^?? ' <<<"$crudo_status"` con `crudo_status` vacío emite una línea vacía. Ningún test falla por esto, pero el archivo queda con una primera línea espuria.
   - **Corrección exacta:** reemplazar `{ grep -v '^?? ' <<<"$crudo_status" || true; }` por `{ [[ -z "$crudo_status" ]] || grep -v '^?? ' <<<"$crudo_status" || true; }`.

CRITICA: OBJECIONES
