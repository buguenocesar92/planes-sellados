Revisé el diff, el plan, `log.txt`, `verificacion.txt` y el `verificar.sh` actual. Pido cambios por dos problemas en `verificar.sh`: el primero justo en el defecto que la tarea venía a corregir, el segundo una regresión.

**Lo que cumple el plan**
- **Tests:** `tests/verificar-senales.bats` coincide con el contenido exacto del plan.
- **Tarea 2:** `minimax-construye.sh:85-89` valida y exporta como pide el criterio. El test nuevo de `minimax-construye.bats` comprueba el valor por omisión, el cambio a 1200000 y el rechazo de `abc` sin lanzar `claude`. No se modificó ningún test existente.
- **Tarea 3:** el párrafo de `SKILL.md` trae literal `ARQ_BASH_TIMEOUT_MS` y `128+n`.
- **Alcance:** los archivos tocados están todos dentro de lo permitido.
- **`verificacion.txt` cuadra con el diff:**
  - Tarea 1 tiene su rojo.
  - El primer verde falló por el aviso SC2034 de `i`. El código actual usa `for _` y el segundo verde salió 0.
  - Las tres verificaciones finales salieron 0.
- **Seguridad:** nada de inyección nueva, ni secretos, ni SSRF.

**CAMBIOS**

1. **Una señal recién después del `inicio` sigue dejando el bloque abierto** (`skills/minimax-con-arquitecto-claude/scripts/verificar.sh:165-201`).
   - **Qué pasa:** la línea `inicio` se anexa en la 165, pero los `trap` de TERM, INT y HUP recién se instalan en las 199-201. Entre medio corren dos `mktemp`, que son procesos externos. Una señal en ese hueco mata el script con la acción por omisión y deja un `inicio` sin `fin`, que bloquea el slug con 65.
   - **Efecto en los tests:** también los vuelve intermitentes. `esperar_inicio` manda `kill` apenas ve el `inicio`, así que vs1, vs2 y vs3 pueden caer justo en ese hueco.
   - **Corrección:** crear `finc` y `pidc`, definir `_interrumpido` e instalar los tres `trap` **antes** de la línea 165. En `_interrumpido`, si la señal llega antes de lanzar la tubería (`pipe_pid` vacío y `pidc` sin PID), no esperar el PID: anexar de inmediato la línea `| verificar.sh: interrumpido por señal <NOMBRE>` y el `fin` con `exit=128+n`, y salir con `128+n`.

2. **`verificar.sh` puede quedar colgado y sin poder matarse salvo con SIGKILL** (`skills/minimax-con-arquitecto-claude/scripts/verificar.sh:184-194`).
   - **Qué pasa:** `_interrumpido` empieza ignorando TERM, INT y HUP, manda un único `kill -TERM` al grupo y luego hace `wait "$pipe_pid"` sin límite de tiempo.
   - **Cuándo cuelga:** si el comando ignora o atrapa TERM, o si `pidc` sigue vacío al pasar el segundo de espera (entonces no se mata nada), el script se queda esperando a que el comando termine solo, ignorando más señales. Es una regresión: antes, TERM sí lo mataba.
   - **Además, no cumple el criterio 1** de la Tarea 1: «termina el comando en curso».
   - **Corrección:** después del `kill -TERM -- -$gid`, esperar como máximo unos 5 segundos a que `pipe_pid` termine (por ejemplo, un bucle con `kill -0 "$pipe_pid"` y `sleep 0.1`). Si sigue vivo, mandar `kill -KILL -- "-$gid"`, y también `kill -KILL "$pipe_pid"` si `gid` quedó vacío. Recién entonces hacer `wait`. Agregar a `verificar-senales.bats` un test, en un archivo o test nuevo, porque el archivo actual no se modifica: un comando `trap '' TERM; sleep 30` que recibe TERM debe cerrar el bloque con `exit=143` en menos de unos 10 segundos.

3. **Nit, no bloquea** (`skills/minimax-con-arquitecto-claude/scripts/verificar.sh:204`).
   - **Qué pasa:** `setsid` sin `-w` hace fork y vuelve de inmediato si quien lo llama es líder de su grupo de procesos. En ese caso `finc` guardaría el 0 del padre de `setsid`, no el código real del comando.
   - **Por qué hoy no pasa:** dentro de un script no interactivo el subshell no es líder de grupo, así que no ocurre. Pero el diseño es frágil.
   - **Corrección:** usar `setsid -w bash -c …`.

VEREDICTO: CAMBIOS
