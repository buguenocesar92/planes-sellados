# Plan: contexto-presupuesto (r2)

Seis piezas aditivas para ahorrar contexto y cuota de Claude y para separar la identidad de git por carpeta. Viven en la skill `minimax-con-arquitecto-claude`: repo `~/.config-claude`, rama `feature/contexto-presupuesto`, base `f74ca1e`.

- **Origen:** pedido de César del 7-dic, que rescata piezas de los documentos «Arquitectura Operativa… (Max Ceiling)» y «Prompt Maestro…» y descarta el resto.
- **r2:** corrige las 14 objeciones de la crítica de opus r1 (`critica-plan.md`) y agrega las piezas 5 y 6.

Rutas relativas a `skills/minimax-con-arquitecto-claude/` (en adelante `$K`).

## Datos de cliente: no

Solo código de la skill. El semáforo lee únicamente `timestamp`, `message.id`, `requestId`, `message.model` y `message.usage` de los transcripts. Nunca lee `message.content`.

**Zona sensible: sí.** Cambia la elección de proveedor de la cadena de revisores y de críticos. MiniMax construye solo con la autorización de César para esta skill. Revisa otra casa: Codex desde el 10-dic, o agy directo.

## Diagnóstico

- Las cadenas de revisores y de críticos (`proveedores.sh:775-830`, `criticos.sh:38,269-290`) llaman a Claude, y a opus por defecto (`_claude_modelos`, `proveedores.sh:40-45`), sin mirar cuánto Claude se gastó en el día. Opus no converge como crítico y agota la cuota.
- El constructor recibe el plan completo, sin un brief corto sellado (`minimax-construye.sh:46-57`).
- El revisor lee `verificacion.txt` completo (`claude-arquitecto.sh:686,1218`), con logs de cientos de líneas.
- No hay mapa de símbolos ni exclusiones de indexación por repo.
- La identidad de git es global: un commit en `~/Dev/muni` puede salir con la identidad personal.

## Patrones de diseño (Refactoring Guru)

**¿Amerita un patrón?** No. Son filtros y transformaciones de texto con funciones puras. El semáforo filtra la lista ANTES de la cadena que ya existe (Chain of Responsibility en `criticos.sh` y `proveedores.sh`), sin cambiar su forma.

- T1 a T3 y T5 no ameritan patrón: son funciones puras de filtro y transformación de texto.
- T4 tampoco lo amerita: es un filtro de lista que se aplica ANTES de la cadena que ya existe (Chain of Responsibility en `criticos.sh` y `proveedores.sh`), sin cambiar su forma.
- T6 no amerita patrón: es un archivo de configuración que se genera.

## Invariantes (de César; cada una con su test en `tests/contexto-invariantes.bats`)

- **I1.** No se crea, modifica ni borra ningún `CLAUDE.md`, ningún `.claude/settings.json`, `~/Dev/scripts/sesion`, `.git/hooks/*` ni `core.hooksPath`. Tampoco se tocan `strix-guard`, `verificar.sh` ni `carga-segura`. Las únicas modificaciones a archivos existentes son las listadas en «Archivos existentes que cambian».
- **I2.** Ningún script nuevo hace `merge`, `push`, `gh pr`, `git tag`, `git branch -d`, `worktree remove` ni `worktree prune`.
- **I3.** Ningún script nuevo contiene `MINIMAX_API_KEY=`, `GH_TOKEN=`, `ANTHROPIC_AUTH_TOKEN=` ni escribe valores de entorno a disco.
- **I4.** No hay `rsync`, `cp -r` ni `git archive` entre `~/Dev/personal` y `~/Dev/muni`.
- **I5.** No se tocan `~/.bashrc` ni `~/.zshrc`. Tampoco el valor por defecto de `cadena_defecto`, `CRITICOS_DEFECTO`, `_claude_modelos` ni `CLAUDE_ARQUITECTO_MODEL`: el semáforo solo FILTRA en tiempo de ejecución. No hay integración con ChatGPT y Copilot no cuenta como disponible (es lo que ya hace el enfriamiento por 402).
- **I6.** Con `ARQ_SEMAFORO=0`, el comportamiento es idéntico a `f74ca1e` (se prueba en la verificación final, no dentro de un `@test`).
- **I7.** `~/.gitconfig` y `~/.gitconfig-muni` solo se escriben con `identidad-git.sh --aplicar --ok-cesar`. Esa ejecución NO es parte de la construcción: la hace César, o el coordinador con el OK de César escrito.

Test de invariantes (`ii1` a `ii4`): sobre `$K/scripts/contexto/*` y `$K/plantillas/*`.
- `ii1` corre `grep -nE '(>|tee|cp |mv |sed -i|install )[^#]*(CLAUDE\.md|settings\.json|\.bashrc|\.zshrc|\.git/hooks)'`.
- `ii2` busca `hooksPath|rsync|git (push|merge|tag|branch -d)|gh pr|worktree (remove|prune)`.
- `ii3` busca `(MINIMAX_API_KEY|GH_TOKEN|ANTHROPIC_AUTH_TOKEN)=`.
- `ii4` exige que `git diff --name-only f74ca1e` contenga solo archivos nuevos más los 4 de «Archivos existentes que cambian».

Cada uno debe dar 0 coincidencias o sobrantes.

## Archivos existentes que cambian (y nada más)

1. `scripts/proveedores.sh`: filtro del semáforo en la rama `claude)` y en `claude-api)` (T4).
2. `scripts/criticos.sh`: filtro en `_critico_opus` y el mensaje en `criticar_plan` (T4).
3. `scripts/claude-arquitecto.sh`: `sellar` copia el brief a `$STATE`, imprime el mensaje específico del semáforo y prepara la salida recortada para `revisar` (T2, T4 y T5).
4. `scripts/minimax-construye.sh`: hace `source` de `scripts/contexto/prompt-brief.sh` y antepone el brief (T2).
5. `tests/calidad.bats`: shellcheck también sobre `scripts/contexto/*.sh`.

## Tarea 1: `scripts/contexto/claudeignore.sh`

`claudeignore.sh [--aplicar] <repo>`:
- Sin `--aplicar` imprime las líneas que faltan y no escribe nada.
- Con `--aplicar` ANEXA un bloque delimitado por `# >>> contexto-presupuesto` y `# <<< contexto-presupuesto` con solo las líneas ausentes.
- Si el archivo no termina en `\n`, antepone uno.
- Si `<repo>/.claudeignore` es un enlace simbólico, o `<repo>` no es un directorio, sale 4 y no escribe nada.
- Nunca reescribe ni reordena las líneas previas.

Lista fija (21 líneas): `vendor/`, `node_modules/`, `target/`, `dist/`, `build/`, `.next/`, `coverage/`, `storage/`, `bootstrap/cache/`, `*.log`, `*.sqlite*`, `*.dump`, `*.zip`, `*.tar*`, `*.min.js`, `*.min.css`, `*.map`, `package-lock.json`, `pnpm-lock.yaml`, `composer.lock`, `Cargo.lock`.

El script imprime, y `SKILL.md` documenta en su sección nueva «Contexto y presupuesto», esta advertencia: Claude Code no tiene `.claudeignore` oficial. El archivo lo usan `simbolos.sh` y los humanos. Para bloquear lecturas de verdad está `permissions.deny`, que no se toca (I1).

Tests (`tests/contexto-claudeignore.bats`):
- **ci1:** sin archivo, la simulación imprime 21 líneas y no lo crea.
- **ci2:** con `vendor/` y `secreto/` previos, las conserva en su posición y agrega 20 líneas.
- **ci3:** un segundo `--aplicar` no cambia el sha256.
- **ci4:** fuera del archivo no cambia nada (lista con `find -newer` vacía).
- **ci5:** un `.claudeignore` que es symlink sale 4 y el destino del symlink no cambia.
- **ci6:** un archivo sin salto final queda con `secreto/\n# >>>`.

Verificación: `bats $K/tests/contexto-claudeignore.bats`

## Tarea 2: brief corto, sellado

- **Plantilla:** `$K/plantillas/ACTIVE_BRIEF.md`, de 35 líneas o menos, con las secciones Objetivo (3 líneas o menos), Archivos acotados (8 o menos), Invariantes, No tocar, y Estado y siguiente paso. Se resuelve con `$(dirname "${BASH_SOURCE[0]}")/../../plantillas`.
- **`scripts/contexto/brief.sh`:**
  - `nuevo <slug>` crea `.superpowers/minimax/<slug>/BRIEF.md`. Si ya existe, no lo toca y sale 0.
  - `ver <slug>` lo imprime con su conteo de líneas y sale 3 si pasa de 35.
- **Sellado:** `sellar` copia `BRIEF.md`, si existe, a `$STATE/brief.md` (igual que el plan) y rechaza con salida 3 si pasa de 35 líneas.
- **Lectura en la construcción:** `minimax-construye.sh` lee SOLO `$STATE/brief.md`, nunca el de `$WORK`, que el constructor puede editar.
- **Armado del prompt:** la función `_armar_prompt_brief <prompt> <archivo-brief>` vive en `scripts/contexto/prompt-brief.sh` y `minimax-construye.sh` la carga con `source`. La variable es `brief_slug`, para no chocar con `BRIEF`, que ya existe (`:46`). El brief entra delimitado como dato: `<brief-sellado>…</brief-sellado>`, seguido de la línea «Si el brief contradice plan.md, manda plan.md.».
- **Mecanismo `sesion`:** sin cambios. `SKILL.md` sugiere `sesion tomar . "$(head -n1 BRIEF.md)"` a mano.

Tests (`tests/contexto-brief.bats`):
- **br1:** la plantilla tiene 35 líneas o menos y las 5 secciones.
- **br2:** `nuevo` sobre un brief existente no cambia el sha256.
- **br3:** `ver` sale 3 con un brief de 36 líneas.
- **br4:** `_armar_prompt_brief` con brief devuelve el prompt más el bloque delimitado y la línea de precedencia; sin archivo devuelve el prompt idéntico byte a byte.
- **br5:** `sellar` con un `BRIEF.md` de 36 líneas sale 3; con 20 líneas deja `$STATE/brief.md` igual al original (usa el arnés de sellado que ya usan `criticos.bats` y `claude-arquitecto.bats`, con los críticos falsos).

Verificación: `bats $K/tests/contexto-brief.bats`

## Tarea 3: `scripts/contexto/simbolos.sh`

`simbolos.sh <repo>`:
- Si falta `rg`, sale 3 con un mensaje.
- Usa `--ignore-file <repo>/.claudeignore` si existe y no es symlink, y excluye siempre `vendor`, `node_modules`, `target` y `.git`.
- Regex por tipo:
  - **PHP:** `^\s*((public|protected|private|abstract|final|static)\s+)*(function|class|interface|trait|enum)\s+\w+`, en `*.php`.
  - **TS/JS:** `^\s*export\s+(default\s+)?(async\s+)?(function|class|interface|type|const)\s+\w+`, en `*.ts`, `*.tsx`, `*.js` y `*.jsx`.
  - **Rust:** `^\s*pub(\([^)]*\))?\s+(async\s+)?(fn|struct|enum|trait)\s+\w+`, en `*.rs`.
  - **TypeSpec:** `^\s*(model|op|interface|namespace)\s+\w+`, SOLO en `*.tsp`.
- Formato `ruta:línea: firma`, con `sort` y después `head -n 299`.
- **Salida:** escribe `.superpowers/simbolos.map` solo si `git -C <repo> check-ignore -q .superpowers/simbolos.map` da 0; si no, escribe a stdout.
- Sin timers ni hooks (I1 e I2).

Tests (`tests/contexto-simbolos.bats`):
- **sy1:** un `.php` (con un `function` sin visibilidad), un `.ts`, un `.rs` y un `.tsp` dan una firma de cada uno.
- **sy2:** lo que está en `vendor/` y en una ruta de `.claudeignore` no aparece.
- **sy3:** con 1.000 funciones, salen 299 líneas o menos.
- **sy4:** `git status --porcelain` no cambia, salvo el `.map` ignorado.
- **sy5:** la salida está ordenada antes del recorte (el primero alfabético siempre aparece).
- **sy6:** sin `rg` en el PATH, sale 3.
- **sy7:** un `interface` en un `.ts` no se reporta como TypeSpec.

Verificación: `bats $K/tests/contexto-simbolos.bats`

## Tarea 4: semáforo de presupuesto de Claude

### `scripts/contexto/semaforo.sh` (usa `python3 -I`, solo la biblioteca estándar)

**Fuente de datos:** los `*.jsonl` bajo `SEMAFORO_DIRS`, separados por `:`. Por defecto `~/.claude/projects` y `${CLAUDE_CONFIG_DIR}/projects` si existe.
- Se deduplica por `realpath` de archivo y por `(message.id, requestId)`.
- Cuentan solo las entradas `type=assistant` cuyo `timestamp` (UTC ISO), convertido a America/Santiago con `zoneinfo`, cae en la fecha local de hoy.
- Se saltan los archivos con `mtime` anterior a las 00:00 locales.
- Las líneas corruptas se saltan.

**Cálculo de unidades:** se suman `input_tokens + output_tokens + cache_creation_input_tokens + 0,1·cache_read_input_tokens` y se multiplican por el peso del modelo. El peso se decide por subcadena de `message.model`:

| `message.model` contiene | Peso |
|---|---|
| `opus` | ×5 |
| `sonnet` | ×1 |
| `haiku` | ×0,2 |
| cualquier otro (`fable`, etc.) | ×1, anotado en `desconocidos` |

**Color:** con `SEMAFORO_LIMITE_UNIDADES` vacío, sale VERDE y lo avisa por stderr: no hay un límite oficial que se pueda consultar, y el porcentaje es contra el presupuesto que fija César.
- Amarillo: 50 a 79 %.
- Rojo: 80 % o más.

**Caché:** `$ARQ_GLOBAL/semaforo.json` guarda SOLO `{fecha, unidades, calculado}`, con 5 min de vigencia. El color y el porcentaje se recalculan siempre con el límite vigente.

**Interfaz:** `semaforo.sh estado` imprime `<color> <pct> <unidades>/<límite>` y sale 0 en verde, 10 en amarillo y 11 en rojo. Si falla python o la lectura, imprime `desconocido` y sale 0: falla ABIERTO, porque el semáforo no debe tumbar la cadena.

### Conexión (I5: solo filtra)

**Llamada:** siempre como `color="$(semaforo_color)"`, con una función envoltorio que hace `… || true` y lee el color de la primera palabra. Así nunca hay `set -e` en el llamador. Con `ARQ_SEMAFORO=0`, `ARQ_SEMAFORO_FORZAR` (verde, amarillo o rojo) funciona solo en los tests.

**`proveedores.sh`, rama `claude)`:**
- En amarillo y rojo se descarta todo modelo cuyo nombre contenga `opus`, y queda el revisor sonnet.
- En rojo, además, se salta `claude` entero y también `claude-api)`, SALVO que `CADENA_FORZADA` esté definida (`confirmar`). En ese caso solo se baja de opus a sonnet y se anota `semaforo-rojo-forzada`.
- Línea del log: `"$(date -Iseconds) $tipo claude-$modelo semaforo-<color>"`.

**`criticos.sh`:**
- `_critico_opus` en amarillo o rojo no llama a Claude, registra la línea con la clave `claude-<modelo>` y vuelve 6.
- `criticar_plan`, si todos devuelven «no disponible» y alguno fue por el semáforo, imprime «sin crítico disponible: semáforo <color> (usa una crítica de otra casa o ARQ_SEMAFORO=0)».

**`claude-arquitecto.sh sellar`:** para un `rc` distinto de 0 o 2, si `consultas.log` de esta corrida trae `semaforo-`, imprime ese mensaje en lugar del genérico (`:1350-1353`).

### Tests (`tests/contexto-semaforo.bats`, HOME temporal y jsonl sintéticos)

- **se1:** 10 opus y 10 sonnet de 1.000 tokens hoy dan 60.000 unidades. Un registro con `timestamp` 02:30Z de hoy, que en Santiago es ayer, no cuenta.
- **se2:** un secreto en `message.content` no aparece en la salida ni en `semaforo.json`.
- **se3:** límite 100.000 → amarillo y sale 10; luego límite 70.000 en la misma ventana de caché → rojo y sale 11.
- **se4:** amarillo, con mock de `claude_nativo`: solo se llama con sonnet y el log tiene la línea exacta.
- **se5:** rojo: ni `claude_nativo` ni `claude-api` se llaman y el mock de codex sí. Rojo con `CADENA_FORZADA=claude`: se llama sonnet y el log dice `semaforo-rojo-forzada`.
- **se6:** amarillo: `_critico_opus` sale 6 sin llamar a claude, y `sellar` con todos los críticos fuera sale distinto de 0 con el mensaje.
- **se7:** las mismas 10 líneas repetidas por bloque (el mismo `message.id` y `requestId`) y el mismo archivo por dos rutas cuentan una vez.
- **se8:** con una línea rota y un modelo `claude-fable-x`, la cuenta sigue sin error y `desconocidos` es 1.
- **se9:** con python que falla (PATH con un `python3` falso), sale `desconocido` y 0, y la cadena sigue normal.

Verificación: `bats $K/tests/contexto-semaforo.bats`

## Tarea 5: recorte de salida para el revisor

`scripts/contexto/recortar.sh <archivo> [n=35]`:
- Por cada bloque de `verificacion.txt` (delimitado por las cabeceras que escribe `verificar.sh`), conserva la cabecera, la línea de código de salida, las primeras 5 líneas y las últimas `n-5`, con el marcador `[… K líneas omitidas: ver verificacion.txt completo]`.
- No modifica el original: `verificacion.txt` es de solo anexar.

En `revisar`, antes de armar el prompt, se genera `$STATE/verificacion-recortada.txt`. La línea `:1218` agrega: «Resumen recortado en $STATE/verificacion-recortada.txt; el completo sigue en $WORK/verificacion.txt para cualquier duda». `ROL_REVISOR` no cambia. El chequeo `:1130` sigue mirando el original.

Tests (`tests/contexto-recortar.bats`):
- **rc1:** un bloque de 200 líneas queda en 35 más el marcador, con la cabecera y la línea del rc intactas.
- **rc2:** un bloque de 10 líneas no cambia.
- **rc3:** el sha256 del original no cambia.
- **rc4:** con 3 bloques, cada uno se recorta por separado.

Verificación: `bats $K/tests/contexto-recortar.bats`

## Tarea 6: identidad de git por carpeta (REQUIERE EL OK PREVIO DE CÉSAR PARA APLICAR)

`scripts/contexto/identidad-git.sh`:
- **Sin argumentos:** solo diagnóstico. Imprime el `user.name` y `user.email` efectivos (`git -C <repo> config --get user.email`) de una muestra de repos de `~/Dev/muni` y de `~/Dev/personal`, y lo que cambiaría. No escribe nada.
- **`--aplicar --ok-cesar`:**
  1. Crea `~/.gitconfig-muni`, con permisos 600, con `user.name` y `user.email` que se pasan por argumento (`--nombre`, `--correo`). Nunca deduce el correo ni lo escribe en el plan.
  2. Respalda `~/.gitconfig` en `~/.gitconfig.bak-AAAAMMDD-HHMMSS`.
  3. Con `git config --global --add includeIf.gitdir:~/Dev/muni/.path ~/.gitconfig-muni`, agrega la línea SOLO si no existe. Es idempotente.
  4. No toca ninguna otra clave del `~/.gitconfig`, ni credenciales, `sshCommand` o `hooksPath` (I1).
- Sin `--ok-cesar`, sale 5 con «requiere OK de César».

Tests (`tests/contexto-identidad-git.bats`, con `HOME` temporal):
- **ig1:** el diagnóstico no cambia ningún archivo del HOME temporal.
- **ig2:** sin `--ok-cesar` sale 5.
- **ig3:** con OK, un repo bajo `$HOME/Dev/muni/x` resuelve el correo municipal y uno bajo `$HOME/Dev/personal/y` mantiene el global.
- **ig4:** un segundo `--aplicar` no duplica el `includeIf`.
- **ig5:** el resto de las claves previas del `.gitconfig` temporal sigue igual (diff solo en la sección agregada) y existe el `.bak`.

Verificación: `bats $K/tests/contexto-identidad-git.bats`

**Aplicación real:** después de aprobar y fusionar, César corre el script con su nombre y su correo municipal. Va fuera de este plan.

## Verificación final

```
bash $S/verificar.sh contexto-presupuesto final 'ARQ_SEMAFORO=0 bats skills/minimax-con-arquitecto-claude/tests/'
bash $S/verificar.sh contexto-presupuesto final 'bats skills/minimax-con-arquitecto-claude/tests/'
bash $S/verificar.sh contexto-presupuesto final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/contexto/*.sh'
bash $S/verificar.sh contexto-presupuesto final 'red-team-fuzzer .'
```

Este repo no tiene CI en GitHub: la suite local es la compuerta.

## Rollback

- **Opción 1:** `git revert` del rango.
- **Opción 2, sin tocar código:** `ARQ_SEMAFORO=0`. El brief y el recorte son pasivos.
- **`.claudeignore`:** se borra el bloque entre las marcas.
- **Identidad de git:** se restaura `~/.gitconfig.bak-*`, o `git config --global --unset includeIf.gitdir:~/Dev/muni/.path`, y se borra `~/.gitconfig-muni`.

## Fuera de alcance

- Del instalador hefesto-hive: `mm`/`carch`/`copus` en el shell, `CLAUDE.md` compacto, hooks de `settings.json` (DLP/watchdog), `tmux-hive`/dag/autopilot, `hefesto-ops` (push, release, deploy y sync-muni), codegen, test-gate, timers systemd, git hooks y Redis/Valkey.
- Cambiar el modelo o la cadena por defecto.
- Integración con ChatGPT.
- La aplicación real de T6.

## Correcciones r3 (VINCULANTES: mandan sobre el texto de arriba; detalle en critica-plan.md r2, ítems 1 a 20)

1. Archivos existentes que cambian, 7 en total:
   - `proveedores.sh`
   - `criticos.sh`
   - `claude-arquitecto.sh`
   - `minimax-construye.sh`
   - `tests/calidad.bats`
   - `SKILL.md`
   - `tests/aislar.bash`
2. `tests/aislar.bash`:
   - agrega al `unset` `ARQ_SEMAFORO`, `ARQ_SEMAFORO_FORZAR`, `SEMAFORO_DIRS` y `SEMAFORO_LIMITE_UNIDADES`;
   - `aislar_entorno` exporta `ARQ_SEMAFORO=0`;
   - `contexto-semaforo.bats` exporta en su `setup` `ARQ_SEMAFORO=1` y `SEMAFORO_DIRS="$BATS_TEST_TMPDIR/proj"`.
3. «De esta corrida» se resuelve así: en `sellar` (`:1343`) se guarda `n0=$(wc -l < "$STATE/consultas.log" 2>/dev/null || echo 0)` antes de `criticar_plan`. Después se busca con `tail -n +"$((n0+1))" "$STATE/consultas.log" | grep -m1 -o 'semaforo-[a-z-]*'`.
4. En `_critico_opus` el registro es exactamente `_critico_registrar opus semaforo-<color>`. se6 comprueba `grep -qE ' criticar opus semaforo-amarillo$'`.
5. En `proveedores.sh`, ramas `claude)` y `claude-api)`: por cada modelo descartado se hace `echo "$(date -Iseconds) $tipo $clave semaforo-<color>" >> "$STATE/consultas.log"; continue`, con `$clave` de la rama (`claude-<m>` o `claude-api-<m>`).
6. se5:
   - `ARQ_API_KEY_FILE="$BATS_TEST_TMPDIR/k.key"` con `chmod 600` y contenido falso;
   - `ARQUITECTO_CADENA=claude,claude-api,copilot`, con el mock de `copilot-worker` de `criticos.bats:19-34`;
   - el mock `claude` no recibe ninguna invocación y `consultas.log` tiene `claude-api-sonnet semaforo-rojo`.
7. se4 usa el mock binario `claude` en el PATH: la única invocación lleva `--model sonnet` y el log calza `^[0-9T:+-]+ revision claude-opus semaforo-amarillo$`.
8. Precedencia: `ARQ_SEMAFORO=0` da verde siempre e ignora FORZAR. Si no, manda `ARQ_SEMAFORO_FORZAR` ∈ {verde, amarillo, rojo}. Si no, se calcula. Se borra «solo en los tests».
9. `semaforo_color()` vive en `scripts/contexto/semaforo-lib.sh`, que se carga con `source "$SCRIPT_DIR/contexto/semaforo-lib.sh"` en `proveedores.sh` y en `criticos.sh`.
10. Con `SEMAFORO_LIMITE_UNIDADES` vacío, `semaforo_color` devuelve verde sin llamar a python ni escribir nada. El aviso sale solo en `semaforo.sh estado`.
11. se1: las 20 entradas usan `usage={"input_tokens":1000}` (el resto en 0), con fechas relativas a hoy en America/Santiago generadas en el `setup`.
12. `sellar_plan` agrega `"$STATE/brief.md"` a su `rm -f` (`:700-704`) antes de copiar.
13. br6: con el mock `claude-switch` de `minimax-construye.bats:15-22`, el prompt contiene el brief de `$STATE` y no el texto distinto de `$WORK/BRIEF.md`.
14. En `minimax-construye.sh`: `local brief_sellado="$STATE/brief.md"; prompt="$(_armar_prompt_brief "$prompt" "$brief_sellado")"`.
15. br5 usa `ARQ_CRITICA_PLAN=0` y el helper `plan()` de `criticos.bats`, que trae «Datos de cliente» y la sección de patrones.
16. Formato del recorte (T5), por bloque `### VERIFICAR inicio … ` / `### VERIFICAR fin … exit=N` (`verificar.sh:165,179`):
   - queda en exactamente `n+3` líneas: la línea de inicio, las 5 primeras del cuerpo, `[… K líneas omitidas: ver verificacion.txt completo]`, las últimas `n-5` y la línea de fin;
   - un bloque sin fin se recorta igual y lleva `[bloque sin fin]`;
   - lo que está fuera de los bloques se copia tal cual;
   - rc1 comprueba exactamente 38 líneas y `K=165` con un cuerpo de 200.
17. sy3 exige exactamente 299 líneas. ig3 hace `unset GIT_CONFIG_GLOBAL XDG_CONFIG_HOME` y exporta `GIT_CONFIG_NOSYSTEM=1` en el `setup`.
18. `ii4` deja de ser un `@test` y pasa a la verificación final: `git diff --name-only --diff-filter=M f74ca1e`, que tiene que ser exactamente la lista del punto 1.
19. `simbolos.sh` sale 4 si `<repo>/.superpowers` o `<repo>/.superpowers/simbolos.map` es un symlink, crea el directorio con `mkdir -p` y lleva el test sy8.
20. Revisión en zona sensible: si revisa Copilot, confirma Claude (`confirmar`) o agy directo; Codex solo si Copilot no participó. Hoy los dos Copilot están sin cuota, así que revisa agy directo o Codex (10-dic) y confirma Claude.

Nota de sellado: César autorizó el 7-dic, en CEREBRO, «corregir lo de fondo y sellar»: después de r2, el sellado se hace con estas correcciones incorporadas y la crítica r2 adjunta (critica-plan.md). La compuerta antes de fusionar sigue siendo la revisión de otra casa.

## Correcciones r4 (VINCULANTES; vienen de la confirmación de Gemini, confirmacion-gemini.md)

1. `identidad-git.sh`:
   - rechaza `--nombre` y `--correo` vacíos o que empiecen por `-`, con salida 64;
   - toda llamada a `git config` lleva `--` antes de la clave y el valor;
   - la escritura de `~/.gitconfig-muni` encadena `user.name && user.email`; si alguna falla, borra el archivo incompleto y sale con un código distinto de 0;
   - tests nuevos ig6 (`--correo=--edit` sale 64 y no escribe nada) e ig7 (con un `git` falso que falla en `user.email`, queda sin `~/.gitconfig-muni` y la salida es distinta de 0).
2. El semáforo falla ABIERTO si falta la librería:
   - `proveedores.sh` y `criticos.sh` cargan `semaforo-lib.sh` con `source` condicional, al estilo de `minimax-cuentas.sh` en `proveedores.sh:34-37`;
   - cada uso de `semaforo_color` o `semaforo_filtrar_modelos` va protegido con `declare -F`; si no existe la función, se trata como verde;
   - test se10: con `semaforo-lib.sh` renombrado, la cadena `claude` corre normal con opus y sale 0.
3. se1 calcula la fecha local con `TZ=America/Santiago date +%F`, y la hora 02:30Z se arma sobre esa fecha. Test de regresión: correr se1 con `faketime` o `TZ` forzado a las 22:00 de Santiago.
4. Cambios de forma, sin test nuevo:
   - `_semaforo_unidades` revisa el código de salida de python3 y, si falla, sigue como «desconocido»;
   - `semaforo.sh estado` llama a python una sola vez;
   - los comentarios dicen «anexa» el brief, no «antepone»;
   - el PATH de sy6 se arma con un directorio temporal que solo tiene los binarios necesarios.

## Correcciones r5 (VINCULANTES; de confirmacion-gemini-r4.md)

1. **Carga del semáforo (falla abierto):** en `proveedores.sh` y `criticos.sh` se carga con `[[ -r "$f" ]] && source "$f" || true`, nunca con un `source` incondicional.
2. **Filtro de modelos:** en las ramas `claude)` y `claude-api)`, `modelos=("${SEMAFORO_MODELOS[@]}")` se asigna solo si `declare -F semaforo_filtrar_modelos >/dev/null && semaforo_filtrar_modelos …` sale 0; si no, quedan los modelos sin filtrar.
3. **Test se10 ampliado, bajo `set -euo pipefail`**, con dos variantes:
   - (a) un `semaforo-lib.sh` que hace `return 1` al cargarse;
   - (b) un `semaforo-lib.sh` con chmod 000 (si corre como root, se salta con `skip` y el motivo).

   En las dos, la cadena `claude` sigue y llama con opus.
4. **Cambios de forma:**
   - `_ahora_estable` y su comentario tienen que decir lo mismo;
   - `_semaforo_unidades` usa `|| rc=$?`;
   - ig6 agrega los casos con `--nombre` (`--nombre=--edit` sale 64);
   - `semaforo.sh estado` respeta `ARQ_SEMAFORO_FORZAR` también cuando no hay límite.

## r6: pendientes REALES de r5 (no se aplicaron en 72e59ed; verificado con git show)

En 72e59ed solo se aplicó r5.4, la parte de `semaforo.sh estado`. FALTAN, y son obligatorios en esta ronda:
- **r5.1:** `proveedores.sh:26-28` y `criticos.sh:43-45` siguen con `[[ -f ]]` y un `source` sin `|| true`. Tienen que quedar en `[[ -r "$f" ]] && source "$f" || true`.
- **r5.2:** `proveedores.sh:806-807` y `:867-868` asignan los modelos sin mirar el código de salida del filtro. La asignación va solo si `semaforo_filtrar_modelos` sale 0.
- **r5.3:** se10 (`contexto-semaforo.bats:263`) tiene que agregar las variantes `return 1` y chmod 000, las dos bajo `set -euo pipefail`.
- **r5.4, el resto:**
  - (a) `_ahora_estable` tiene que coincidir con su comentario;
  - (b) `|| rc=$?` en `_semaforo_unidades`;
  - (c) ig6 con `--nombre=--edit`.

**Para el revisor:** compara cada uno de estos puntos con el código de la cabeza, no solo con el diff de la ronda.

**Para el constructor:** no hagas push a ningún remoto, tampoco al remoto local (I2).

PLAN_LISTO
