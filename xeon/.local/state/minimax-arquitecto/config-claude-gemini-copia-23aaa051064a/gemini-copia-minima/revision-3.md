Revisé todo el diff desde `e24892b`, los dos ítems de la ronda 1 que la ronda 2 dio por corregidos y el commit nuevo `19d9516`, y contrasté `verificacion.txt` con el diff. No encontré nada que bloquee la aprobación.

**Ítems de la ronda 1: siguen corregidos**
- `criticos.sh:171` manda el aviso de candado ocupado a stderr (`>&2`).
- `criticos.sh:74,77,87` usan `${arr[@]+"${arr[@]}"}`. Un arreglo vacío ya no deja un elemento vacío ni provoca un `rm -rf -- ""`.

**Tarea 1, criterio por criterio (`criticos.sh`)**
1. **Lista permitida:** `readonly` con exactamente los 7 archivos. Se salta un archivo que es enlace y también `antigravity-cli` si es enlace. Usa `cp -p` y `chmod 600`. Cada `mkdir`, `cp` y `chmod` va dentro de `if !` y, si falla, borra la copia, suelta el candado, registra `error` y hace `continue 2`.
2. **Cero archivos copiados:** borra la copia, suelta el candado, registra `sin-credencial` y sale con `return 6`.
3. **Directorio:** `mktemp -d` con la época en el nombre y `chmod 700` explícito. Si fallan, lo maneja sin abortar.
4. **Hijo en segundo plano:**
   - Lanza `( exec {fd_candado}>&-; exec timeout … ) &`, guarda el PID y hace `wait || rc=$?`.
   - `$salida` es un `mktemp` 0600 fuera de la copia y queda registrado como temporal.
   - Copia, salida y candado se liberan antes de procesar el resultado.
   - Los traps EXIT/INT/TERM/HUP se instalan una sola vez por proceso y salen con 130/143/129.
   - No hay otros traps que se pisen: el único es el de `verificar.sh`, que corre en otro proceso. `criticar_plan` se llama en el proceso principal, sin `$(...)`.
5. **Barrido:** un resto con época se borra si tiene más de 7200 s. Uno sin época solo se borra por `-cmin +120`, nunca por mtime. Ignora enlaces y filtra por `-user $(id -u)`.
6. **Candado:** se toma después de la comprobación de enfriamiento y antes de `mktemp`. Si no se puede abrir, registra `error` y sigue. La espera se valida con `^[0-9]+$` y por defecto es 900. Si vence: cierra el descriptor, avisa por stderr, registra `ocupado` y sale con `return 6`. El descriptor se cierra en todas las salidas y el hijo no lo hereda.
7. **Cabecera** actualizada.

**Ajustes a tests existentes y Tarea 2**
- Los cambios en `tests/criticos.bats` y `tests/aislar.bash` son exactos. Además, `aislar.bash` ahora termina con salto de línea, cosa inocua.
- `SKILL.md` documenta los 7 archivos, los modos 700/600, el trap, el barrido, `critica-gemini.lock`, el resultado `ocupado` en `consultas.log` y la fila de `GEMINI_CANDADO_ESPERA_S`.

**Evidencia en `verificacion.txt`**
- El rojo de la Tarea 1 está antes del código y sale 1.
- La suite completa (423 tests, incluido shellcheck) sale 0. La última corrida es posterior a `19d9516`.
- La verificación de la Tarea 2 y los 3 comandos finales salen 0. El de alcance confirma que solo se tocaron los 5 archivos permitidos.
- Todo coincide con el diff.

**Seguridad:** no hay secretos, inyección, IDOR ni SSRF. Una copia ya no puede traer contenido de fuera de `~/.gemini` a través de un enlace, y el candado no entra al sandbox.

**Dos desvíos del plan que acepto, con su porqué**
- **`19d9516` modifica `critico-gemini-copia.bats`**, que el plan declaraba "contenido exacto, no se modifica". El cambio solo endurece gc9: el mock anota los enlaces de la copia y si aparece el contenido de un archivo de fuera, y gc9 pasa a exigir la lista exacta. El gc9 original pasaba también con el `cp -a` viejo, porque el mock solo listaba archivos regulares; o sea, no probaba el criterio 1. El constructor no debilitó el test, corrigió un defecto del plan.
- **Se corrió una verificación que el plan no pedía**, con un worktree temporal en `~/ai-worktrees/gc9-base-e24892b`, fuera del worktree permitido. Sirvió para demostrar que el gc9 nuevo detecta el código viejo, y el worktree se borró al terminar. Igual queda anotado como desvío de proceso.

**Riesgo residual (no bloquea):** `GEMINI_TIMEOUT_S` acepta hasta 99999 s (`claude-arquitecto.sh:87`). Si alguien lo sube por encima de 7200 s, el barrido de otra crítica podría borrar una copia que todavía está en uso. Con el valor por defecto (1800 s, más 900 s de espera del candado) no pasa.

VEREDICTO: APROBADO
