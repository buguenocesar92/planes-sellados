# Crítica post-arquitecto: plan `arnes-endurecido` (T0–T9)

Fecha: 2026-12-01 · Crítico: Opus, solo lectura · Plan: `/home/cesar/ai-worktrees/config-claude-arnes/.superpowers/minimax/arnes-endurecido/plan.md`
Código: `skills/minimax-con-arquitecto-claude/` en el worktree (HEAD `5dca840`, árbol limpio).

Lo que comprobé, además de leer el plan:
- Las referencias archivo:línea contra el código.
- La máscara de bwrap con el bwrap real 0.11.1 y la misma lista de montajes. Usé un socket falso propio, sin Docker:
  `--ro-bind /dev/null` sobre un socket deja un dispositivo de caracteres en su lugar. `/var/run/docker.sock` también
  queda tapado porque `/var/run` es un enlace a `/run`.
- Si se podía escapar por `/proc/<pid-externo>/root`. Desde dentro del bwrap dio `Permission denied`, así que esa vía
  queda cerrada en esta medición.
- `/run/user` solo muestra `1000` y no hay ningún `docker.sock` rootless visible. `containerd.sock` es `root:root 660`.
  No hay `dockerd` escuchando en 2375 ni en 2376.

## Objeciones (por gravedad)

### 1. El registro (T5) y los comandos fijados (T6) fallan abiertos si se borra un archivo
- `plan.md:1059-1063`: «sin registro → no hace nada». `$STATE` vive bajo `/home`, y el constructor lo puede escribir
  (también con T8, que hace `--bind /home`). Le basta un `rm $STATE/verificacion.ledger` para editar
  `verificacion.txt` a gusto. Además, `verificar.sh` lee `ARQ_LEDGER` del entorno del propio constructor
  (`plan.md:1030`): con `ARQ_LEDGER=0` nunca se crea el registro.
- `plan.md:1261,1271`: Regla 7 «si se pasa y se puede leer», y se pasa «solo si el archivo existe». Un `rm` o un
  `chmod 000` de `$STATE/comandos.tsv` la apaga. Si se corrompe, `comprobar-entrega.sh` sale con un código distinto de
  0 y de 1, y `claude-arquitecto.sh:1120-1125` sigue al modelo (falla abierto a propósito).
- Esto contradice el propio límite que declara el plan (`plan.md:1064-1065`, «la cadena detecta ediciones torpes»):
  borrar un archivo es la edición más torpe que hay y no se detecta.
- Arreglo: que `revisar` decida con SU entorno, el del arquitecto, que el constructor no controla. Con `ARQ_LEDGER=1`
  o `ARQ_COMANDOS_FIJOS=1` en `revisar`, que falte o no se pueda leer `verificacion.ledger` o `comandos.tsv`, con
  `verificacion.txt` no vacío, tiene que ser un motivo de compuerta (falla cerrado). También faltan tests de
  «registro borrado» y «comandos.tsv borrado o ilegible».

### 2. T8: la excepción de Docker se puede escalar editando el plan sellado, y el test que la cubre no prueba nada
- La excepción se lee de `$STATE/plan.md`, y está bien (`plan.md:1544`). Pero ese archivo se puede escribir desde
  dentro del sandbox. Un constructor le agrega `## Docker permitido` y la corrida siguiente arranca sin máscara.
  Encima, el revisor recibe «docker permitido por plan» (`plan.md:1566-1568`), así que el abuso parece legítimo.
- El test `plan.md:1647-1653` («solo en la copia del repo no sirve») se cumple solo:
  `minimax-construye.sh:23` restaura `$WORK/plan.md` desde `$STATE` antes de cualquier comprobación. Pasaría igual si
  la implementación leyera `$WORK/plan.md`.
- Arreglo barato que no cambia lo que decidió César: agregar `--ro-bind "$STATE/plan.md"`, y también
  `ronda-sellado.txt` y `comandos.tsv`, dentro del mismo bwrap. Son archivos, no un sandbox general, y el registro
  puede seguir escribiéndose. Si no se hace, al menos documentarlo como residuo en `SKILL.md`.
- Otras vías de escape que el plan no documenta ni prueba. `plan.md:1575` solo nombra `systemd-run --user`, y faltan:
  - el servidor tmux externo, porque `/tmp/tmux-1000` va montado: `tmux new-window -d '…'` corre fuera del mount
    namespace;
  - `crontab` y `at`;
  - `systemctl --user` por D-Bus;
  - `ssh localhost`.
- Huecos de cobertura:
  - Todos los tests fijan `ARQ_DOCKER_SOCKETS="$SOCK"` (`plan.md:1601`). La lista por omisión y el deduplicado por
    `realpath` (`/var/run` → `/run`) no se prueban. Hace falta un test con un enlace y el socket real en la misma
    lista, que espere una sola máscara.
  - Si ninguna ruta de la lista existe, no se tapa nada y no se avisa. Debería avisar, o abortar si
    `docker_permitido=0`.
  - Falta `--die-with-parent`, que no es un `--unshare`. Sin él, matar `minimax-construye.sh` deja al constructor
    huérfano.
  - Lo bueno: un bwrap que no arranca aborta (`plan.md:1562-1564`) y el test `plan.md:1664-1671` lo prueba.
    `DOCKER_HOST` se borra y su test es correcto. `DOCKER_CONTEXT` no tiene test.

### 3. T0: el orden de clasificación deja que un 2056 caiga en `limite_ritmo`
- La regla 2 (`plan.md:204`, `c` contiene `rate_limit`) va antes que la regla 3 (2056). El cuerpo 2062 del propio plan
  trae `"type":"rate_limit_error"` (`plan.md:332`), y un 429 compatible con Anthropic suele traer ese `type`.
- Si el cuerpo real del 2056 también lo trae, el agotamiento del plan queda como `limite_ritmo`:
  - nunca se enfría la cuenta;
  - se esperan 15+30+60+120 = 225 s por cuenta, en cada `elegir_cuenta` y en cada una de las ~40 sesiones, contra una
    cuenta que no va a volver en una hora.
- Los tests del 2056 (`plan.md:316`, `:341`, `:392`) usan cuerpos sin ese `type`, así que no lo detectan. El cuerpo
  crudo del 2056 no está verificado: en los logs solo aparece el texto que pinta la CLI.
- Arreglo: que los códigos explícitos manden sobre las palabras sueltas. El orden queda así:
  1. `(2056)` o «usage limit» → `limite_plan`;
  2. `(2062)` o `(1039)` → `limite_ritmo`;
  3. `402`, 1008 o «insufficient» → `sin_saldo`;
  4. `rate_limit` y cualquier otro 429 → `limite_ritmo`.

  Más un test 2056 con `"type":"rate_limit_error"`. Las reglas fijas pedidas se mantienen: 2062/1039 → ritmo,
  2056 → plan, 402/1008 → sin saldo, y el ritmo nunca llama a `marcar_agotado` (`plan.md:224,231`).
- Hueco funcional: después de un fallo se clasifica solo con una sonda nueva (`plan.md:246`). La CLI ya reintenta los
  429 por su cuenta, así que cuando sale la ventana TPM suele haber pasado: la sonda da `ok` y se termina con
  «fallo del constructor» en vez de relanzar. Conviene mirar también el evento `result` del `.jsonl` del intento,
  buscando `(2062)` o `(1039)`.
- Si el ritmo persiste en todas las cuentas, sale con 6 y motivo «ninguna cuenta con saldo» (`plan.md:229,240`). El
  rótulo es falso y los orquestadores leen 6 como falta de saldo.

### 4. La línea «fin rc= motivo= cuenta=» no está garantizada ante señales
- Solo se atrapan `INT` y `TERM` (`plan.md:234`). Falta `HUP` (`tmux kill-session`, cierre de la terminal) y, por
  completitud, `QUIT`.
- Mientras corre la tubería en primer plano, bash no ejecuta el trap hasta que termina el hijo. Un `kill <pid>` del
  script deja al constructor trabajando y la línea `fin` se demora horas. Arreglo: lanzar la tubería en segundo plano y
  hacer `wait`, o matar el grupo de procesos desde el trap.
- No se fija DÓNDE se instala el trap. Los `die` anteriores (slug, `iniciar`, `:21`, `:53-57`) pueden salir sin
  línea, y con motivo «interrumpido» quedan mal rotulados.
- Ningún test envía una señal. Falta un test con un `claude-switch` que haga `sleep` y un `kill -TERM` al script, que
  espere `fin rc=143 motivo=señal TERM`.

### 5. T7 contradice a T1: el texto del modelo entra en la auditoría por el `.log`
- T1 escribe en `construccion-N.log` el texto del modelo (`· texto <120>`) y el `.result` completo
  (`plan.md:496-498`).
- T7 audita TODAS las líneas del `.log` (`plan.md:1412`). Una frase del modelo como «no usaré docker exec», «nice» o
  «DB_PASSWORD» cuenta como hallazgo, que es justo lo que el test del `.jsonl` (`plan.md:1514-1525`) dice que no debe
  pasar. Con `ARQ_AUDITORIA_BLOQUEA=1` eso son rechazos falsos.
- Arreglo: auditar solo las líneas `tool_use` del `.jsonl` y las líneas `· Bash …` del `.log`, más un test con
  `· texto … docker exec` en el `.log`.
- Además, la ERE de `docker` no ve `docker compose exec`, `docker container exec` ni
  `curl --unix-socket /run/docker.sock`, y la de environ no ve `/proc/self/environ` ni `/proc/$PID/environ`. La
  auditoría es informativa, pero conviene ampliarla.

### 6. T3: un test de aceptación contradice el mensaje que manda el plan
- `plan.md:890` exige `[[ "$output" == *"sin veredicto"* ]]`, en minúsculas. El mensaje que fija el plan
  (`plan.md:817`) es `REVISIÓN SIN VEREDICTO (…)`, y el glob de bash distingue mayúsculas.
- `revisar` no imprime el texto de la revisión: imprime `REVISION: <ruta>` (`claude-arquitecto.sh:1209`). El texto
  del mock tampoco llega a `$output`.
- Resultado: el test no puede pasar con el mensaje especificado. El constructor va a escribir `bloqueo.md` o va a
  inventar un mensaje. Hay que alinear uno de los dos antes de sellar.

## Objeciones menores

- **T0** `plan.md:399-403`: el test de valores inválidos solo prueba que no se evalúan. No prueba que se usen 4 y 15.
  El tope de relanzamientos por ritmo (`plan.md:248`) no tiene test.
- **T0** `plan.md:250-252`: deja al constructor elegir entre dos diseños («Elige una»). Es mejor fijarlo.
- **T3** `plan.md:810`: el contenido de la revisión puede traer `</revision>` y romper el delimitado. Hay que
  escaparlo o neutralizarlo.
- **T5** `plan.md:1035`: el arranque copia el `verificacion.txt` previo y lo da por bueno. Las marcas falsificadas
  antes de activar el registro quedan selladas. Conviene documentarlo.
- **T6** solo tiene sentido con T5 encendido: sin registro, se puede escribir a mano un bloque con `cmd=<literal>` y
  `exit=0`. Conviene documentarlo.
- **T2**: las referencias están bien. Sigue el riesgo de que un test existente dependa implícitamente del reinicio de
  rondas al sellar: no lo encontré con grep, pero no ejecuté la suite.

## Referencias archivo:línea

Todas coinciden. Revisé:
- `minimax-construye.sh`: `:23`, `:35-42`, `:86`, `:89`, `:96-98`, `:99`, `:101-106`, `:107-114`.
- `minimax-cuentas.sh`: `:10-13`, `:106-113` (el bloque 429/2056), `:150-152`.
- `claude-arquitecto.sh`: `:80`, `:682-713`, `:707-711`, `:994-1001`, `:1018-1042`, `:1065`, `:1105`, `:1204-1205`,
  `:1262`.
- `proveedores.sh`: `:190-209`, `:536`, `:621`, `:653-655`, `:675-677`, `:701-702`, `:746`, `:895`.
- `verificar.sh`: `:77,83,87`. `comprobar-entrega.sh`: `:91`, `:112`, `:132`. `comun.sh`: `:33`, `:45-49`,
  `:135-145`, `:154-159`.
- `SKILL.md`: `:45`, `:134`, `:256`. `aislar.bash`: `:16-24`.
- Tests: `claude-arquitecto.bats:195-208` (con `:202`), `respaldo.bats:808-810` y `:1095-1096`,
  `copilot-contexto.bats:210`, `:288` y `:322`.

## Verificación por tarea y tests existentes

- T0–T9 tienen cada una su comando rojo y su comando verde con `verificar.sh`, y hay un bloque final.
- Las modificaciones de tests existentes se limitan a las tres autorizadas, y sus números de línea son correctos.
- No encontré otro test existente que haya que tocar: el de argumentos prohibidos (`minimax-construye.bats:67-69`)
  sigue valiendo con `--output-format` y `--verbose`.

CRITICA: OBJECIONES
