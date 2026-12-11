# Insumo: endurecer al constructor sin romper planes con docker (2026-12-01)

Solo lectura. Base: worktree `~/ai-worktrees/config-claude-arnes`, skill `skills/minimax-con-arquitecto-claude/`
(abrevio `S=scripts`). No se tocó `~/.config-claude/hooks/`. Lo marcado (medido) lo corrí; (sin probar) es inferencia.

## 1. Cómo se lanza el constructor hoy
- `S/minimax-construye.sh:88` hace `cd "$REPO"`; `:101-106` lanza
  `MINIMAX_KEY_FILE=... claude-switch minimax -p "$prompt" --append-system-prompt --permission-mode ${MINIMAX_PERMISOS:-bypassPermissions} --settings $DENEGAR_SENSIBLES --max-turns 150 | tee -a $LOG`.
- El entorno es el del llamador entero (sin `env -i`). Solo se exportan la identidad git (`:82-83`) y, por `claude-switch`
  (`~/.local/bin/claude-switch:50-62,105-109`), `ANTHROPIC_BASE_URL/AUTH_TOKEN/CUSTOM_HEADERS` y los modelos. Termina en `exec claude`.
- **No hay bwrap ni ningún sandbox.** `SKILL.md:134` dice expresamente «No añadir un sandbox al constructor» y `:45`
  «sandbox desactivado en automode». Esta propuesta revierte parcialmente esa decisión de César: hay que pedírsela.
- Único freno: `denegar-sensibles.json` (solo reglas `Read/Edit` de secretos; nada de `docker`, `nice`, `systemd-run`).
- Código bwrap existente (reusable): `S/proveedores.sh:19` (`ARQ_BWRAP`), `:111-185` (`MASCARAS`, `_mascaras_secretos`),
  `:190-209` (`_raiz_por_partes <--ro-bind|--dev-bind>`, evita `/mnt` y `/media`), `:226-330` (`codex_lectura`:
  `--tmpfs ~/Dev`, `--ro-bind $STATE`, `--ro-bind $comun` del worktree, máscaras al final «ganan sobre todo»),
  validación `S/claude-arquitecto.sh:72-74`. Gemini lo repite en `:433-436`.
- **carga-segura** (`~/bin/carga-segura:185`): `systemd-run --user --scope --unit=... -p MemoryHigh.. -p CPUWeight=20 nice -n 15 env PATH=... "$@"`.
  La skill **no menciona carga-segura en ningún script** (grep vacío en `S/*.sh` y hooks): hoy solo la exige la memoria de César, nada la hace cumplir.

### ¿bwrap rompe systemd-run / D-Bus? (medido)
- `bwrap --dev-bind / / ... systemd-run --user --scope -- true` con `/run/user/1000` visible: **rc=0, funciona**.
- Con `--unshare-pid` (lo que usa el revisor Codex, `proveedores.sh:288`): **falla** «Failed to connect to user scope bus».
  Con `--tmpfs /run/user/1000` también falla. Regla: el constructor va **sin `--unshare-pid`** y con `/run/user/1000` intacto.
- `/proc/<pid-fuera>/root/run/docker.sock` desde dentro: «Permission denied» (medido), así que no hay escape por /proc con la máscara.
- **Límite honesto:** con el bus de usuario accesible, `systemd-run --user -- docker ...` arranca un servicio FUERA del
  mount namespace, con el grupo docker. La máscara frena el accidente (`docker inspect` a ciegas), no a un constructor
  que se lo proponga. `xdg-dbus-proxy` está instalado (`/usr/bin/xdg-dbus-proxy`) pero no filtra por tipo de unidad
  (scope vs service), así que no cierra el hueco. Se cierra con auditoría (sección 7) y la regla deny sobre `systemd-run`.

## 2. Docker hoy y cómo quitárselo al constructor (medido)
- `id`: `cesar` está en `984(docker)`, `27(sudo)`, `993(kvm)`. `/var/run/docker.sock` -> `/run/docker.sock`, `root docker 660`.
  Docker 29.10.1 **rootful**. No hay `/run/user/1000/docker.sock` y `DOCKER_HOST` está vacío: no hay rootless en la sesión.
  `/run/containerd/containerd.sock` es `root root 660` (no accesible al usuario). `sudo -n` pide contraseña. dockerd sin `hosts`
  TCP en `/etc/docker/daemon.json`, nadie escucha 2375/2376: no hay vía TCP; un cliente en contenedor necesita el socket.
- Quitar el grupo suplementario es imposible sin sudo (no se puede `setgroups` sin privilegio). Se enmascara la ruta:
  - `--ro-bind /dev/null /run/docker.sock` (medido: queda «character special file 666»; conectar da error). Hay que usar la
    ruta real `/run/docker.sock`: `--tmpfs /var/run/docker.sock` falla («Can't mkdir», es un symlink). Enmascarar también
    `/run/user/1000/docker.sock` y `/run/podman/podman.sock` solo si existen (patrón `[[ -S ... ]] &&` como `:150-154`).
  - `unset DOCKER_HOST DOCKER_CONTEXT DOCKER_CERT_PATH` y `--ro-bind /dev/null ~/.docker/config.json` (ya está en `:154`).
  - Sin `docker` en el sandbox, opcional: shim `docker` en PATH que imprime «docker no permitido en este plan» y sale 77
    (mensaje claro en vez de «permission denied» críptico; no es seguridad).
- **AppArmor** (`kernel.apparmor_restrict_unprivileged_userns=1`, medido): el bwrap EXTERNO funciona (perfil `bwrap` en
  `/etc/apparmor.d/bwrap-userns-restrict`) pero sus hijos quedan bajo `unpriv_bwrap`: un bwrap anidado falla
  («No permissions to create a new namespace», medido). El revisor lo resolvió así (`proveedores.sh:226-250`): un solo
  bwrap externo y el programa DENTRO sin sandbox propio (`codex -s danger-full-access`); además existe
  `/etc/apparmor.d/codex-bwrap` solo para el bwrap empaquetado de Codex. Consecuencias para el constructor:
  (1) nada de sandbox anidado dentro (Claude Code con `sandbox` propio desactivado, ya lo está);
  (2) **Chromium/Playwright de los tests E2E no puede crear userns dentro** (usar `--no-sandbox`, que ya usan los CI; riesgo de
  planes con Playwright: probar uno antes de activar); (3) Podman/rootless-builders tampoco.
- Receta de montaje (deny-list, no allow-list, para no romper nada legítimo): `--dev-bind` de la raíz con `_raiz_por_partes --dev-bind`
  (rw: el constructor escribe en `$HOME`, repo, caches de composer/npm) y, DESPUÉS, las capas que ganan:
  `--ro-bind /dev/null /run/docker.sock`, `--ro-bind $STATE $STATE`, `--ro-bind $ARQ_GLOBAL $ARQ_GLOBAL`,
  `--ro-bind $S $S` (los scripts de la skill: así no repite el incidente de `proveedores.sh` editado), `--ro-bind ~/bin/carga-segura`,
  y `_mascaras_secretos` (ya tapa `~/.config/minimax`, `~/.ssh`...; ojo: la key la lee `claude-switch` ANTES de entrar al
  sandbox, así que no hace falta exponerla).
  **Excepción obligada:** `$STATE` en solo lectura choca con `verificar.sh` si quisiera escribir ahí (sección 5; se resuelve con un monitor externo).
  `$WORK/verificacion.txt` sigue rw (lo escribe `verificar.sh`).

## 3. Opt-in por plan: `## Docker permitido`
Lectura en `sellar_plan` (`claude-arquitecto.sh:686`), que ya guarda `$STATE/plan.md`; el constructor lee SIEMPRE `$STATE/plan.md`
(`minimax-construye.sh:21,53`), nunca el `$WORK/plan.md` editable. El flag se calcula desde la copia sellada, no del entorno:
`comprobar-docker.sh --mostrar $STATE/plan.md` (mismo patrón que `comprobar-patrones.sh --mostrar`, `:53`).
Formato de la sección (líneas `- compose: <ruta relativa>` / `- cmd: <comando exacto>`; sin sección = sin docker).
- **Opción (a): sin máscara cuando la sección existe.** Simple (10 líneas), cero riesgo de romper un plan con docker, pero el
  constructor recupera `inspect`/`exec` ajenos: el incidente de hoy se repetiría en esos planes.
- **Opción (b): wrapper `docker` restringido.** Máscara siempre + `$S/docker-plan` en el PATH del constructor, que corre FUERA del
  sandbox: `docker-plan compose -f <archivo de la allowlist> up|down|ps|logs|run --rm` y rechaza `inspect`, `exec`,
  `cp`, `run --privileged|-v /|--pid=host|--network=host|--user root`, `-H`, `--context`, y contenedores que no lleven la etiqueta
  `com.docker.compose.project=<proyecto del plan>`. Problema: el wrapper tiene que correr fuera del bwrap para ver el socket,
  y eso exige un canal (FIFO/socket Unix en `$STATE`) y un broker; los tests de los planes llaman `docker compose` directo desde
  Pest/Make, no desde el PATH, así que el wrapper no los intercepta salvo que el PATH se imponga. Mucha pieza.
- **Recomendación: (a) acotada, en dos fases.** Fase 1: `## Docker permitido` desbloquea el socket (opción a) pero el constructor
  corre con **deny rules** en el `--settings` del plan: `Bash(docker inspect:*)`, `Bash(docker exec:*)`, `Bash(docker run --privileged:*)`,
  `Bash(docker cp:*)`, `Bash(docker ps -a:*)` con variantes `Bash(*docker inspect*)` (generadas desde `denegar-sensibles.json` +
  un `denegar-docker.json` mezclado en un settings temporal en `$WORK`... o directo en `$STATE`), y la auditoría de la sección 7
  rechaza en `revisar` cualquier `docker` fuera de la allowlist literal. Fase 2 (solo si hay reincidencia): broker (b).
  Por qué: la seguridad real la da el sellado (el plan, no el constructor, decide) + la auditoría; el wrapper (b) cuesta 10 veces más y
  tiene sus propios bypass. Planes sin sección: máscara total (el caso del incidente).

## 4. Segundo incidente (portafolio-backend)
### (a) Evidencia firmada / append-only (verificacion.txt)
Hoy (`verificar.sh:77,83,87`): `printf >> verificacion.txt` por bloque, el repo-file es la única copia, sin firma. El constructor
(mismo usuario, `Edit/Write`/sed) puede borrar o reescribir cualquier bloque; la compuerta (`claude-arquitecto.sh:1098-1109`,
`comprobar-entrega.sh:62-120`) confía en lo que lee.
- **Cadena de hash** (detecta ediciones aunque no impide): cada línea `### VERIFICAR fin ... exit=N chain=<sha256>` donde
  `chain = sha256(chain_anterior + "\n" + bloque completo desde su inicio)`; `chain_0 = sha256(slug + base.txt)`. Líneas extra
  tras `exit=N` son seguras: el awk de `comprobar-entrega.sh:89-96` toma `exit=[^ ]+` y descarta el resto.
- **Copia en el estado** que el constructor no pueda escribir: un archivo `$STATE/verificacion.cadena` (una línea por bloque:
  `tarea cmd_sha exit chain`). Si el constructor corre en el bwrap con `$STATE` en solo lectura, `verificar.sh` no puede
  anexar ahí. Solución: **monitor externo** lanzado por `minimax-construye.sh` (fuera del bwrap, antes de `:101`): bucle de
  0,5 s (no hay `inotifywait`) que copia a `$STATE/verificacion.ledger` los bytes nuevos de `$WORK/verificacion.txt` y, si el
  prefijo ya copiado cambió o el archivo encogió, escribe `ALTERADO <fecha> <byte>` en `$STATE/verificacion.alterado`. Al
  terminar el constructor (trap EXIT) hace una última pasada. Un bloque borrado en <0,5 s tras escribirse se escapa; uno
  anterior no.
- **`revisar`** (`claude-arquitecto.sh` justo antes de `:1098`): si existe `.alterado`, o si `$STATE/verificacion.ledger` no es
  prefijo de `$WORK/verificacion.txt`, o la cadena no recalcula: motivo «verificacion.txt divergente del registro sellado
  (bloque en línea N): re-corre las verificaciones» y `CAMBIOS` mecánico (sale 2, sin gastar modelo), igual que el resto de
  compuertas. Si no existe `.ledger` (build previo o flag off) la regla se omite (compat).
- Límite: sin sandbox el constructor puede escribir en `$STATE` (mismo usuario). Con bwrap + `--ro-bind $STATE` y el monitor
  fuera, no. Una HMAC con clave no ayuda: `verificar.sh` correría dentro y la leería.

### (b) Comando fijado contra el plan sellado
Hoy la compuerta indexa por `tarea\x1fcmd` LITERAL (`comprobar-entrega.sh:112`) pero **nunca compara con el plan**: la Regla 4
(`:132-149`) solo exige que cada `## Tarea N` tenga ALGÚN bloque con `rojo=0, exit=0` (`verde_tarea[$tarea]`), y el último
bloque gana (`:115`). Resultado (por lectura): `verificar.sh demo 3 'true'` satisface la Tarea 3; un comando «equivalente»
(`pest --filter=A` en vez del `pest` completo, `phpstan` con otro nivel, un `grep` del test) también pasa, y un cambio
literal solo se nota si el modelo revisor lo contrasta a mano. Propuesta:
1. En `sellar_plan` extraer del plan sellado el comando de verificación de cada tarea (`**Verificación:** \`cmd\`` o el bloque
   etiquetado; se necesita un formato canónico: línea `Verificación: <cmd>` bajo cada `## Tarea N`) a
   `$STATE/comandos.tsv` con `tarea<TAB>sha256(cmd normalizado: espacios colapsados)<TAB>cmd`.
2. `verificar.sh` calcula el hash del `cmd_linea` y lo escribe en la marca de inicio (`... cmd=... sha=...`); NO decide (corre
   dentro del sandbox, sin acceso fiable al estado).
3. `comprobar-entrega.sh` recibe un 5.º argumento `comandos.tsv` (opcional, compat) y rechaza: «Tarea N verificada con un comando
   que no está en el plan (sha ...)» si el último bloque verde de la tarea no coincide con ninguno de los hashes de su tarea;
   y «Tarea N: falta el comando literal del plan» si ninguno de los bloques lo contiene. `final` y los escáneres quedan fuera.
4. Comandos adicionales (extra) siguen permitidos; lo que se exige es que **el del plan haya corrido en verde**.
Compat: sin `comandos.tsv` (plan sellado antes) la regla se omite; con flag `ARQ_COMANDOS_SELLADOS=0|1|auto`.

### (c) nice/ionice y systemd-run fuera de carga-segura
- Hecho: `carga-segura` ya usa `nice -n 15` y `CPUWeight=20` por dentro, y su log `~/.local/state/carga-segura.log` registra
  cada arranque; no existe ninguna comprobación en la skill de que un comando pesado haya pasado por ella.
- (1) **Pin del comando (b)**: si el plan escribe el comando como `~/bin/carga-segura <nombre> -- pest ...`, el comando literal
  lleva carga-segura y un `nice pest` no coincide: ya no pasa la compuerta. Es la medida principal.
- (2) **Auditoría de la transcripción** (sección 7): con `stream-json` cada `tool_use` de Bash queda en el log; `revisar` escanea
  `\b(nice|ionice|chrt|taskset|systemd-run|setpriority|cpulimit)\b` en comandos que no empiezan con `carga-segura` y los reporta
  como motivo mecánico. Detecta aunque el constructor use rutas absolutas o `env nice`.
- (3) **Deny rules** en `--settings`: `Bash(nice:*)`, `Bash(ionice:*)`, `Bash(systemd-run:*)`, `Bash(*/nice *)`, `Bash(env nice*)`. Se
  evaden con `bash -c` o scripts: sirve como roce, no como muro.
- (4) **Shim de PATH** `$S/shims/{nice,ionice,systemd-run,chrt,taskset}` delante en el PATH del constructor: salen 77 con mensaje
  «usa ~/bin/carga-segura <nombre> -- <cmd>». `carga-segura` fija `PATH=/usr/bin:/bin` para sus decisiones (`:21`) y usa rutas
  absolutas (`SYSTEMD_RUN=/usr/bin/systemd-run`, `:26`), así que NO se ve afectada; su hijo hereda `PATH_LLAMADOR` y llamaría
  al shim solo en `nice` anidado (`-p ... nice -n 15` va por PATH=/usr/bin, no se afecta). Evadible con `/usr/bin/nice`; por eso
  va junto con (2). Bajo bwrap se puede además `--ro-bind /dev/null /usr/bin/nice` (y ionice): bloqueo real, pero rompe
  cualquier herramienta legítima que lo llame (composer, npm); no recomendado.
- Recomendación: (1)+(2) obligatorios, (4) como ayuda amistosa, (3) opcional.

### (d) Qué modelo respondió realmente
Hoy `minimax-construye.sh:106` pasa `-p` en texto plano; el log solo tiene la salida final. Con `claude -p --output-format stream-json --verbose`
(opciones presentes en `claude --help`, medido) cada evento `assistant` trae `message.model` (el modelo que devolvió la API) y el
evento `system/init` y el `result` traen el modelo configurado y `modelUsage` por modelo (sin probar con MiniMax: gasta cuota;
su endpoint compatible debería devolver su propio `model`; si devuelve el alias pedido, solo sabremos el alias). Propuesta:
- Agregar `--output-format stream-json --verbose` detrás de flag `MINIMAX_REGISTRO_JSON=1`; escribir `$WORK/construccion-N.jsonl`
  y generar el `.log` legible con `jq -r` (texto del assistant), conservando el contrato actual del log y de `tee` (`:106`).
- Extraer a `$STATE/modelos-construccion-N.txt` (fuera del repo) `jq -r 'select(.type=="assistant")|.message.model' | sort | uniq -c` y
  mostrarlo en el informe de cierre; `revisar` avisa si el modelo observado difiere del esperado (`$MODELO` de `claude-switch`).
- Mismo jsonl sirve para la auditoría de (c) y de docker (`tool_use` con `input.command`). Una sola mejora cubre tres incidentes.

## 5. Compatibilidad hacia atrás (20+ sesiones)
Todo detrás de variables con **defecto 0** y se enciende por fases; el estado lo congela `sellar`:
| Variable | Defecto fase 0 | Fase 1 | Efecto |
|---|---|---|---|
| `ARQ_CONSTRUCTOR_AISLADO` | 0 | 1 | envuelve `claude-switch` en bwrap con máscara docker, `$STATE`/skill en ro |
| `ARQ_EVIDENCIA_SELLADA` | 0 | 1 | monitor + cadena + regla en `revisar` |
| `ARQ_COMANDOS_SELLADOS` | 0 | auto | exige que corra el comando del plan (si hay `comandos.tsv`) |
| `MINIMAX_REGISTRO_JSON` | 0 | 1 | stream-json + auditoría |
- Validación como las del `:60-75` (`$ERRE_BOOL`) para cada una. Añadir a `tests/aislar.bash` (`unset`) para que las suites no las hereden.
- **Builds en vuelo:** no se re-sella nada. Las variables se leen en cada `minimax-construye.sh`/`revisar`; sin `.ledger` ni
  `comandos.tsv` las reglas nuevas se omiten (no hay base para comparar). Un constructor ya lanzado no tiene bwrap ni monitor
  y `revisar` no lo castiga. Los planes sellados no cambian: `## Docker permitido` ausente + flag on = máscara; hay que avisar a
  quien tenga un plan docker ya sellado (solución: añadir la sección y re-sellar, o `ARQ_CONSTRUCTOR_AISLADO=0` en esa corrida).
- Archivos de la skill son una copia viva: los cambios van a la rama del worktree y se integran con un solo merge; `~/.config-claude/hooks/` no se toca.
- Orden de despliegue: (1) `MINIMAX_REGISTRO_JSON` (solo observa); (2) cadena + monitor; (3) comandos sellados; (4) bwrap con docker enmascarado;
  (5) deny rules. Cada paso se activa en `~/.config-claude/env` o por llamada, no global, antes del cambio de defecto.

## 6. Tests bats (estilo de `tests/verificar.bats`, `minimax-construye.bats`, `codex-aislado.bats`)
`tests/constructor-aislado.bats` (mock de `claude-switch` como en `minimax-construye.bats:13-24`, `ARQ_BWRAP` real):
- `aislado: el socket de docker aparece como dispositivo y no conecta` (`stat -c %F /run/docker.sock` = `character special file`).
- `aislado: DOCKER_HOST no llega al constructor` (el mock imprime `env`; ausente).
- `aislado: el plan con "## Docker permitido" deja el socket visible` y `... sin la sección lo tapa`.
- `aislado: no puede escribir $STATE ni los scripts de la skill` (`touch` falla con «Read-only file system»).
- `aislado: systemd-run --user --scope funciona dentro` (`skip` si no hay bus) y `no se usa --unshare-pid`.
- `aislado: sin ARQ_CONSTRUCTOR_AISLADO el lanzamiento es el de siempre` (los args del mock no cambian).
`tests/verificar.bats` (añadir): `la marca fin lleva chain=` , `la cadena cambia si se altera un bloque anterior`, `el hash del cmd va en inicio`.
`tests/evidencia-sellada.bats`: `revisar rechaza si verificacion.txt perdió un bloque` (borrar con sed → salida 2 y motivo
«divergente»), `acepta si solo se anexó`, `sin .ledger la regla se omite`, `el monitor registra ALTERADO al encoger el archivo`.
`tests/comprobar-entrega.bats` (añadir): `rechaza la tarea verificada con "true"`, `rechaza un comando distinto del plan`,
`acepta el comando del plan más extras`, `sin comandos.tsv no cambia el comportamiento previo`, `normaliza espacios`.
`tests/auditoria-comandos.bats`: `nice fuera de carga-segura se reporta`, `carga-segura nice interno no se reporta`,
`docker inspect fuera de la allowlist se reporta`, `jsonl sin Bash no da falsos positivos`, `modelos-construccion registra el model del evento assistant`.
Correr un archivo a la vez (`bats tests/<archivo>.bats`); no usar claude-arquitecto/minimax-construye reales.

## 7. Pendientes, riesgos y decisiones para César
1. Revertir «no añadir sandbox al constructor» (`SKILL.md:134`, `:45`): propuesta acotada a docker/estado/skill, manteniendo `bypassPermissions`.
2. Residual: `systemd-run --user` escapa del bwrap (acceso al bus); mitigación = auditoría + deny, no muro. Un constructor hostil queda fuera de alcance.
3. Chromium/Playwright dentro del bwrap: probar un plan E2E antes de activar (userns anidado denegado por AppArmor).
4. `$STATE` ro + monitor externo es la única forma de que la copia sellada sea de verdad inaccesible; sin bwrap la cadena solo detecta ediciones torpes.
5. Formato canónico de «Verificación: <cmd>» en el plan: hay que fijarlo en el SKILL y en `comprobar-patrones`-style para el extractor; planes antiguos quedan exentos.
6. Sin probar: valores reales de `message.model` con MiniMax, y la medición del monitor de 0,5 s bajo carga (usar `carga-segura`).
