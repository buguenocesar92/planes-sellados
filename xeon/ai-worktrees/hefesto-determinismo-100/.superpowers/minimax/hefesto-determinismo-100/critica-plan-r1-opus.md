**Crítica del plan `hefesto-determinismo-100`**

El plan tiene objeciones bloqueantes. Las más graves son tres:

- **El dueño del lock no funciona.** Sale de `pid@host`, y cada llamada a `estado.sh` tiene un pid distinto. `unlock` nunca reconoce al dueño y el lock queda vivo hasta su TTL.
- **`cuota.sh sync` no se puede hacer con `INCRBY`.** El plan pide guardar el valor absoluto, que es un `SET`, y las unidades de `semaforo.py` son decimales.
- **La segunda corrida de `run-all.sh` no prueba nada.** `aislar_entorno` vuelve a fijar `ARQ_SEMAFORO=0` en cada `setup`, así que las dos corridas son iguales.

Detalle, con la corrección exacta de cada punto:

1. **El dueño del lock no sobrevive entre llamadas (Tarea 1, §Locks, línea 54).** El dueño es `pid@host`, pero cada `estado.sh lock` y `estado.sh unlock` corre en un proceso nuevo con otro pid. Por eso `unlock` nunca coincide con el dueño. Además, es3/es4 no dicen cómo se simula un «dueño ajeno».
   **Corrección:** el dueño se toma de `ESTADO_DUENO` y, si no está, de `${PPID}@$(hostname)`. Valida contra `^[A-Za-z0-9@._-]{1,128}$` y sale con 64 si no calza. es1/es3 fijan `ESTADO_DUENO=a` y `ESTADO_DUENO=b`. Se agrega un test es3b: el mismo dueño, en dos procesos distintos, hace `lock` y después `unlock`, y el lock se libera.

2. **El lock en disco con `flock -n` es ambiguo (línea 55).** Un `flock` se suelta cuando el proceso termina, y `estado.sh` termina enseguida. **Corrección:** decir explícitamente que `flock` protege solo la sección crítica de leer y escribir `.meta`. El lock vigente es el `.meta` con `dueño expira_epoch`. «Vencido» significa `expira_epoch <= ahora`. La escritura es atómica (`mktemp` en el mismo directorio y luego `mv`).

3. **El contrato de contadores no sirve para `sync` (líneas 59-61 y 84).** Faltan tres cosas:
   - `INCRBY` solo acepta enteros, y `semaforo.py:251` puede imprimir decimales.
   - «Guarda el valor absoluto» es un `SET`, y no hay subcomando para eso.
   - No hay validación de `<unidades>`.

   **Corrección:** agregar `set <dominio> <unidades>`. `unidades` cumple `^[0-9]{1,15}$`; si no, sale con 64. `cuota.sh` redondea con `round()` antes de llamar. Se agrega un test es10: `incr personal 1.5` y `incr personal -3` salen con 64.

4. **El destino de las unidades `desconocido` no está definido.** `perfil` devuelve `desconocido` (línea 63), `estado.sh` rechaza todo dominio que no sea `personal` o `muni` (línea 61), y `daily-summary` reporta «desconocidos» (línea 137). No queda dicho dónde se guardan. **Corrección:** se acepta un tercer dominio interno `desconocido`, solo para `set` y `get`. `cuota.sh estado` lo muestra sin color.

5. **Choque de espacio de nombres en `$ARQ_GLOBAL/cuota/`.** Ese directorio ya lo usan `marcar_agotado`, `limpiar_agotado` y `en_enfriamiento` (`scripts/comun.sh:47-61`) para los enfriamientos por proveedor. **Corrección:** usar `$ARQ_GLOBAL/det/cuota/`, `$ARQ_GLOBAL/det/locks/` y `$ARQ_GLOBAL/det/rondas/`. Fijar en cada script nuevo el mismo valor por defecto de `comun.sh:33`: `ARQ_GLOBAL="${ARQ_GLOBAL:-${XDG_STATE_HOME:-$HOME/.local/state}/minimax-arquitecto}"`.

6. **La contraseña de Redis queda expuesta en la línea de comandos (I3, línea 51).** `redis-cli -u "$REDIS_URL"` deja la contraseña visible en `ps` para todo usuario del host, y es9 no puede detectarlo. **Corrección:** separar la contraseña de la URL, exportarla en `REDISCLI_AUTH` solo para el subproceso y pasar a `redis-cli` la URL sin credenciales. Usar `timeout 1 redis-cli …`, porque «menos de 1 s» no tiene flag propio. En `EVAL`, el dueño y la clave van como `KEYS` y `ARGV`, nunca interpolados en el script Lua.

7. **Los tests con Redis no tienen salida si Redis no sirve (líneas 68-73).**
   - No está verificado que `redis-cli -u` acepte `unix://`. Solo me consta el soporte de `redis://` y `rediss://`; puede que la versión instalada no lo admita.
   - No se dice qué hacer si `redis-server` no está instalado.
   - Por la Tarea 5, un `skip` no cuenta como verde.

   **Corrección:** el `setup` usa TCP en `127.0.0.1` con un puerto libre (`--port $((20000 + RANDOM % 20000)) --bind 127.0.0.1 --save ''`) y `REDIS_URL=redis://127.0.0.1:<puerto>`. Si `redis-server` no existe, `skip "redis-server no instalado"`. La Tarea 5 define que los `skip` se informan y no hacen fallar la salida (ver el punto 18).

8. **`perfil` se puede confundir de prefijo (línea 63).** Hay dos problemas:
   - Con el `realpath` por defecto falla una ruta inexistente como `$HOME/Dev/muni/x` (es7).
   - Un prefijo sin límite hace que `$HOME/Dev/municipal` cuente como `muni`.

   **Corrección:** usar `realpath -m` y comparar contra `"$base"` exacto o `"$base/"*`. Se agrega a es7 el caso `$HOME/Dev/munix` → `desconocido`.

9. **`semaforo.py` no reparte por `cwd` (Tarea 2, línea 84).** `calcular()` (`semaforo.py:217-237`) solo devuelve el total. `main()` además usa y escribe la caché `semaforo.json`, lo que impediría a `cu2` ver datos nuevos. Llamar a `estado.sh perfil` por cada entrada lanza miles de procesos.
   **Corrección:** crear `scripts/determinista/cuota_por_cwd.py`, que importa `_archivos`, `_dirs`, `_lineas` y `_cuenta_entrada` de `semaforo.py` (vía `sys.path`, compatible con `-I`), usa un solo `vistos` compartido, nunca llama a `main()` ni escribe caché, e imprime `cwd<TAB>unidades`. `cuota.sh` llama a `perfil` una vez por `cwd` distinto. Se agrega `ruff check` de ese archivo a la verificación de la Tarea 2.

10. **`semaforo-lib.sh` se contradice y toca la cadena de revisores (línea 87).** El plan contradice tres veces lo que se puede modificar:
    - La línea 87 dice «no cambia» y en la misma frase lo agrega a la lista de archivos que cambian.
    - I1 (línea 33) no incluye `semaforo-lib.sh`.
    - La verificación final (línea 171) sí lo incluye.

    Además, `semaforo_color` sale con `verde` en `semaforo-lib.sh:102-105` si `SEMAFORO_LIMITE_UNIDADES` está vacío, así que una línea puesta después de ese punto no tiene efecto con límites por dominio. Y `semaforo-lib.sh` filtra modelos revisores para `proveedores.sh` y `criticos.sh` (líneas 4-5), así que el cambio sí toca la cadena de revisores: la línea 16, «Zona sensible: no», es falsa.
    **Corrección:**
    - Agregar `scripts/contexto/semaforo-lib.sh` a I1.
    - Especificar el bloque exacto: va después de `ARQ_SEMAFORO_FORZAR` (línea 100) y antes de la guarda de la línea 102. Si `ARQ_SEMAFORO_DOMINIO=1`, se corre `bash "$SEMA_DIR/../determinista/cuota.sh" color "$(pwd)"` con `|| true`; si la salida es `verde`, `amarillo` o `rojo`, se imprime y se sale; si no, sigue el flujo actual (falla abierto).
    - Marcar la tarea como zona sensible, con `confirmar` de otra casa.

11. **cu4 puede pasar con código equivocado.** **Corrección:** fijar un límite global que dé `verde` (o vaciar `SEMAFORO_LIMITE_UNIDADES`) y `SEMAFORO_LIMITE_MUNI` que dé `rojo`, y exigir `rojo`. Se agregan dos casos: `ARQ_SEMAFORO_DOMINIO=1` con `cuota.sh` roto da `verde`, y `ARQ_SEMAFORO=0` da `verde`.

12. **`aislar.bash` sin la lista de variables nuevas (línea 33).** Si no se desarman, un `REDIS_URL` del entorno hace que la suite actual escriba en un Redis real. **Corrección:** agregar al `unset` de `tests/aislar.bash:16-25` estas variables: `REDIS_URL REDISCLI_AUTH ESTADO_DUENO ARQ_SEMAFORO_DOMINIO SEMAFORO_LIMITE_PERSONAL SEMAFORO_LIMITE_MUNI RONDA_VERIFICAR`. Cada `det-*.bats` llama a `aislar_entorno` y luego exporta `ARQ_GLOBAL="$BATS_TEST_TMPDIR/g"` y `XDG_STATE_HOME="$BATS_TEST_TMPDIR/s"`.

13. **No se sabe cómo `ronda.sh` encuentra `verificar.sh` (línea 121).** El test pone un `verificar.sh` falso «en el PATH», pero la Tarea 3 no dice si `ronda.sh` lo busca por PATH o por ruta absoluta. Con ruta absoluta, el falso nunca se usa. **Corrección:** `ronda.sh` usa `"${RONDA_VERIFICAR:-$K/scripts/verificar.sh}"`. Los tests usan el `verificar.sh` real en un repo git temporal, con `XDG_STATE_HOME` aislado, y un comando falso que cuenta sus ejecuciones en un archivo. Así se prueba la integración real.

14. **El código 75 está duplicado y faltan reglas en `ronda.sh` (líneas 100-104).** Seis huecos:
    - `verificar.sh` ya sale con 75 cuando hay otra verificación en curso (`verificar.sh:141-143`), y con 64 o 65 en otros casos. El freno también usa 75.
    - El plan no dice si esos códigos cuentan como intento.
    - No dice qué hacer si `estado.sh lock` devuelve 1.
    - No valida `slug` ni `tarea` antes de armar rutas, con riesgo de traversal en `$ARQ_GLOBAL/rondas/<slug>`.
    - No separa por repo.
    - `$WORK` no está definido.

    **Corrección:**
    - El freno sale con 76.
    - Los códigos 64, 65 y 75 de `verificar.sh` se propagan y no cuentan como intento.
    - Si el lock está ocupado, se reintenta 10 veces cada 0,2 s y después sale con 1.
    - `slug` y `tarea` se validan con las mismas expresiones de `verificar.sh:102-103` antes de tocar el disco.
    - El contador vive en `$ARQ_GLOBAL/det/rondas/<id-repo>/<slug>/<tarea>.n`, con el `id` calculado como en `verificar.sh:118`.
    - `WORK="$(git rev-parse --show-toplevel)/.superpowers/minimax/<slug>"`.
    - Se agregan tests de slug `../x` → 64 y de 75 de `verificar.sh` → no cuenta.

15. **El recorte de ro3 no está definido (líneas 102 y 124).** `verificar.sh` reenvía con `tee` las 500 líneas a stdout (`verificar.sh:175`). Además, `recortar.sh` aplicado a todo `verificacion.txt` imprime todos los bloques anteriores. **Corrección:** `ronda.sh` manda el stdout de `verificar.sh` a `/dev/null`, extrae con `awk` solo el último bloque `### VERIFICAR inicio … fin` de `verificacion.txt` a un temporal y llama a `recortar.sh <tmp> 35`. Con eso salen 38 líneas: 1+5+1+30+1.

16. **El freno lo puede desarmar el mismo constructor.** MiniMax corre con `bypassPermissions` y puede ejecutar `ronda.sh reset`. **Corrección:** `reset` anota una línea en `$ARQ_GLOBAL/det/rondas/resets.log`, con fecha, slug, tarea y usuario, y `paquete` incluye los resets. Se agrega a `## Fuera de alcance` o a la consigna del constructor que el constructor nunca ejecuta `reset`.

17. **`paquete` no dice de dónde sale `<base>` (línea 107).** **Corrección:** leer la base del archivo de `STATE` que escribe `claude-arquitecto.sh` (el plan debe nombrar ese archivo exacto, y lo comprueba un test). Si no existe, sale con 64; nunca se usa `HEAD~N`.

18. **`run-all.sh` repite la misma corrida (Tarea 5, línea 159).** `aislar_entorno` exporta `ARQ_SEMAFORO=0` en cada `setup` (`aislar.bash:38`), así que la corrida «con el semáforo encendido» es idéntica a la primera. La regla de los `skip` también es ambigua. **Corrección:** quitar la doble corrida, o hacer que `aislar.bash` respete `ARQ_SEMAFORO_SUITE` (`export ARQ_SEMAFORO="${ARQ_SEMAFORO_SUITE:-0}"`) y que `run-all.sh` lo fije, sabiendo que eso cambia los tests actuales. Además:
    - Contar con `bats --tap`: `not ok` es fallo y `# skip` es omitido.
    - La salida es 0 si no hay fallos; los omitidos se listan y no rompen.
    - Se incluye `tests/*.bats`.
    - Se agrega un test que inyecta un `.bats` que falla y exige salida distinta de 0.

19. **`det-invariantes.bats` no está asignado a ninguna tarea (líneas 31-39).** Además, el grep de `systemctl --user enable|start` siempre dará positivo en `instalar-timers.sh`, que tiene que imprimir esos comandos. **Corrección:** agregar una «Tarea 0» que cree `tests/det-invariantes.bats`, con verificación `bats $K/tests/det-invariantes.bats`, y excluir `instalar-timers.sh` de ese grep. Para ese archivo, exigir que esos comandos aparezcan solo dentro de un `cat <<'EOF'`. Incluir el chequeo de I1 con `git diff --name-only 7f7b9b1 -- <lista>` vacío.

20. **Las unidades systemd no son verificables tal como están (Tarea 4).** `systemd-analyze verify` falla si `ExecStart` apunta a un ejecutable que no existe, y con HOME temporal `%h` no existe. **Corrección:**
    - `ExecStart=/bin/bash %h/.claude/skills/minimax-con-arquitecto-claude/scripts/determinista/mant/<x>.sh`.
    - mt5 corre `systemd-analyze --user verify` sobre copias en las que `%h` se resuelve a HOME temporal con los scripts presentes.
    - `cuota-rollover.timer` usa `OnCalendar=*-*-* 23:55:00` y los de 15 min usan `OnCalendar=*:0/15`.
    - Dónde queda `daily-summary`: `$ARQ_GLOBAL/daily-summary.md`, no `.superpowers/…` (la línea 137 es ambigua).

21. **`simbolos-drift` no detecta el drift en todos los repos, y gitleaks no está acotado (línea 136).** `simbolos.sh` solo escribe el mapa si el repo ignora `.superpowers/`; si no, imprime por stdout (`simbolos.sh:11-13`), y en ese caso no hay nada con qué comparar. Además, `gitleaks --no-git` puede estar obsoleto según la versión, y no consta qué versión está instalada. Por último, la alerta no puede llevar el campo del secreto. **Corrección:**
    - Comparar el `sha256` del mapa anterior, guardado en `$ARQ_GLOBAL/det/simbolos/<id-repo>.sha`, con la salida nueva.
    - Antes de fijar el comando de gitleaks, comprobar la versión con `gitleaks version`.
    - La alerta lleva solo la cuenta y `archivo:línea:regla`, nunca `Secret` ni `Match`.
    - Si falta `rg`, mt3 hace `skip`.

22. **La verificación final está incompleta (líneas 165-171).** Faltan cuatro cosas:
    - `universal-pattern-detector --with-semgrep .`, obligatorio según CLAUDE.md.
    - `ruff` del `.py` nuevo.
    - `shellcheck` de `tests/run-all.sh`.
    - El chequeo de `git diff --name-only --diff-filter=M` no pasa por `verificar.sh`, así que no queda evidencia, y sus rutas no llevan el prefijo `skills/minimax-con-arquitecto-claude/`.

    **Corrección:** agregar `bash $S/verificar.sh … final 'diff <(git diff --name-only --diff-filter=M 7f7b9b1 | sort) <(printf "%s\n" skills/minimax-con-arquitecto-claude/SKILL.md skills/minimax-con-arquitecto-claude/scripts/contexto/semaforo-lib.sh skills/minimax-con-arquitecto-claude/tests/aislar.bash)'`, más las tres verificaciones que faltan.

23. **No se dice qué debe documentar `SKILL.md`.** Ninguna tarea lo cubre. **Corrección:** agregar una «Tarea 6» que documente en `SKILL.md`:
    - los subcomandos de `estado.sh`, `cuota.sh` y `ronda.sh`;
    - el código 76 del freno;
    - las variables nuevas;
    - que los timers no quedan activados.

    Verificación: `grep -q 'ronda.sh' SKILL.md && grep -q 'REDIS_URL' SKILL.md`.

CRITICA: OBJECIONES
