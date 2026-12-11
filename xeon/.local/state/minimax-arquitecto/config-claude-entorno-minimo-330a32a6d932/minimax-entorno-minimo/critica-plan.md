Revisé el plan contra `minimax-construye.sh`, `comun.sh`, `verificar.sh`, `proveedores.sh`, `claude-arquitecto.sh:640-652`, `tests/aislar.bash`, `tests/minimax-construye.bats` y `~/.local/bin/claude-switch`. Las referencias de línea que cita el plan son correctas. Por ejemplo: `minimax-construye.sh:89/:93/:101-107`, `proveedores.sh:126-138/144/189-209`, `verificar.sh:118`, `claude-switch:84/96-108`, y hay 21 tests en `minimax-construye.bats`. Los números de Landlock también son correctos (syscalls 444/445/446, `NET_CONNECT_TCP=2`, `RULE_NET_PORT=2`, scopes 1 y 2, structs de 24 y 16 bytes). Las objeciones son estas:

1. **Una escritura del lanzador fuera del sandbox se puede redirigir mediante un symlink en el log, después de la corrida.** El plan solo revisa que `$LOG` no sea symlink antes de lanzar (`:89`, mc28). Pero después de cada corrida, el lanzador anexa al `$LOG` las líneas `entorno mínimo: AVISO toca configuración ejecutable: <rutas>`. Si la ronda rota de cuenta, también vuelve a abrirlo con `tee -a "$LOG"` (`minimax-construye.sh:106`, dentro del `while`). Mientras corre, el constructor puede reemplazar `$WORK/construccion-N.log` por un symlink a `~/.bashrc`. Como las rutas del aviso son nombres de archivo que elige el atacante, el texto anexado puede ser algo como `$(curl …|sh)`, y eso es ejecución de código fuera del sandbox.
   - **Corrección:** abrir el log una sola vez, afuera y antes del `while` (`exec {logfd}>>"$LOG"` después de comprobar que no es symlink), y escribir siempre por `>&$logfd`, también el `tee` (`tee /dev/fd/$logfd`).
   - **Test mc28b:** el mock de `claude-switch` reemplaza el log por un symlink a `$BATS_TEST_TMPDIR/victima` y commitea `package.json`. El lanzador sale y `victima` no cambia.
   - Además, las rutas que se escriben en el aviso deben ir escapadas con `printf %q`.

2. **El `die "punteros de git alterados"` deja el `commondir` plantado en disco.** En un repo normal (`g == c`), `$c` se monta con escritura y el constructor puede crear `.git/commondir` apuntando a un directorio del repo que tenga un `config` malicioso, por ejemplo con `core.fsmonitor`. El plan lo detecta (mc25) pero no lo neutraliza. El siguiente `git` del coordinador fuera del sandbox ejecutaría ese código, y es un `git` sin endurecer: `comun.sh:139` `git rev-parse` o el `revisar` de turno.
   - **Corrección:** antes del `die`, mover `$g/commondir` (y cualquier puntero que cambió) a `$STATE/cuarentena/<n>/`.
   - **Ajustar mc25:** además del `die`, afirmar `[ ! -e "$REPO/.git/commondir" ]` y que el archivo esté en `$STATE/cuarentena/`.

3. **Lo que se detiene con `die "toca configuración ejecutable"` queda commiteado y activo.** Con un `.claude/settings.json` o un `.mcp.json` commiteado, el siguiente `claude-arquitecto.sh revisar` lanza `claude -p` con `cd "$REPO"` (`proveedores.sh:55-66`, sin `--setting-sources`). Eso carga los hooks del proyecto fuera del sandbox. El plan solo pone en cuarentena lo no versionado.
   - **Corrección:** antes de ese `die`, guardar `git format-patch "$HEAD_ANTES"..HEAD` en `$STATE/cuarentena/<n>/` y hacer `_git_lanzador reset --hard "$HEAD_ANTES"`. Así lo commiteado sale del árbol y el trabajo queda recuperable como parche.
   - **Ajustar mc27:** afirmar que después `.mcp.json` no existe en el repo y que el parche existe en la cuarentena.

4. **La cuarentena de «código ignorado ejecutable» bloquea cualquier build Laravel o Python normal.** Pest y PHPUnit crean `.phpunit.cache/` o `.phpunit.result.cache`, y los tests de feature crean `storage/framework/views/*.php`. Python crea `__pycache__/`, `.pytest_cache/` y `.ruff_cache/`. Todo eso está ignorado en el `.gitignore` por defecto de Laravel. Con el alcance definido en la línea 146, más mc29b, cada corrida que ejecute un test termina en `die`, y el objetivo («MiniMax construye en zona sensible») queda inutilizable en los repos reales.
   - **Corrección:** definir la lista `ENTORNO_MINIMO_CACHES_REGENERABLES=(.phpunit.cache .phpunit.result.cache storage/framework/views storage/framework/cache storage/framework/sessions storage/framework/testing .pytest_cache .ruff_cache)` más todo `__pycache__/`. Después de cada corrida, lo nuevo o cambiado bajo esas rutas se **borra** (`rm -rf`, sin seguir symlinks) en vez de hacer `die`.
   - **Cambiar mc29b:** `storage/framework/views/x.php` nuevo → sale 0 y el archivo ya no existe.
   - **Test mc29c:** `bootstrap/cache/x.php` nuevo → `die` y cuarentena.

5. **Los archivos no versionados y no ignorados quedan fuera de toda comprobación.** El inventario usa `ls-files -o -i` y el `git status` solo genera avisos. Un `tests/Pwn.php` sin trackear queda en disco: Pest lo ejecuta en cualquier corrida del coordinador fuera del sandbox, y como no está commiteado, `revisar` tampoco lo ve.
   - **Corrección:** el inventario y la cuarentena cubren `ls-files -z -o --exclude-standard` (no versionados, ignorados o no), con las mismas excepciones (`$WORK` y `storage/logs/`).
   - **Test mc29d:** el mock crea `tests/Pwn.php` sin commitear → sale 1 y el archivo queda en cuarentena.

6. **Las credenciales de `.git/config` quedan a la vista.** `$c/config` se monta en solo lectura, pero se puede leer. Ahí suelen estar `remote.*.url` con `user:token@`, `http.*.extraheader` (el que deja `actions/checkout`) o `credential.*`. Esto contradice el título del plan («sin credenciales a la vista»).
   - **Corrección:** en `entorno_minimo_bwrap`, `die "entorno mínimo: credenciales en la config de git"` si `/usr/bin/git config -f "$c/config" --get-regexp '^(remote\..*\.url|http\..*extraheader|credential\..*)$'` devuelve un URL con `@` antes del host, algún `extraheader` o alguna clave `credential.`. Se lee solo la clave, nunca el valor en el log.
   - **Test em33:** `remote.origin.url=https://x:secreto-tok@github.com/a/b` → `entorno_minimo_ejecutar` sale 1 y no imprime `secreto-`.

7. **Los symlinks de `$HOME` hacia fuera de `$HOME` destapan su destino.** `--tmpfs "$HOME"` oculta el enlace, pero si `~/Dev`, `~/ai-worktrees`, `~/.config` o `~/ObsidianVaultEcosistema` apuntan a otro disco (`/data/...`, `/datos/...`), el destino sigue visible por la raíz montada por partes. En ese caso, la cuarta prueba de humo (`ls ~/Dev`) pasaría aunque el directorio estuviera expuesto. No lo pude verificar sin shell; hay que comprobarlo.
   - **Corrección:** en el paso 2, para cada entrada de `$HOME` hasta 2 niveles (`find "$HOME" -maxdepth 2 -type l`) cuyo `readlink -f` quede fuera de `$HOME` y fuera de los tmpfs, agregar `--tmpfs <destino>` si es directorio o `--ro-bind /dev/null <destino>` si es archivo. Excepción: los destinos de herramientas que se montan en el paso 4.
   - **Cuarta prueba de humo:** además de `~/Dev`, revisar `"$(readlink -f ~/Dev)"` y `"$(readlink -f ~/ai-worktrees)"`.
   - **Test em1c:** `$HOME/Dev2` como enlace a `$BASE_EM/fuera/` con `secreto-fuera` → la sonda no lo muestra.

8. **El «resto de `/` legible» se acepta sin medirlo.** `/opt`, `/etc` y `/var` pueden tener `.env` o llaves legibles por el usuario (ci-xeon y otros servicios del host). El plan ya recorre esas raíces buscando sockets.
   - **Corrección:** en el mismo `find` del paso 9, agregar `-type f -readable \( -name .env -o -name '*.env' -o -name '*.key' -o -name '*.pem' -o -name 'keys.txt' -o -name '*credentials*' \)` y taparlos con `--ro-bind /dev/null`.
   - **Test em8c:** con `ENTORNO_MINIMO_RAICES_SOCKETS=("$BASE_EM/var")` y `$BASE_EM/var/x.env`, `BWRAP_MINIMO` contiene `--ro-bind /dev/null $BASE_EM/var/x.env`.

9. **La firma de `entorno_minimo_env` es ambigua.** El plan la declara como `entorno_minimo_env <cfgdir> <plan>`, pero el PATH saneado tiene que descartar «las entradas dentro de `$repo`» (línea 55), y la función no recibe `repo`.
   - **Corrección:** firma `entorno_minimo_env <repo> <cfgdir> <plan>`, y actualizar el paso 3 de `entorno_minimo_ejecutar` y em31.

10. **No queda claro cómo se separan los argumentos en `entorno_minimo_ejecutar`.** El paso 4 usa `"$cmd" "${@:2}"` sin decir qué se desplazó antes.
    - **Corrección explícita:** `local repo="$1" keyfile="$2" plan="$3" state="$4"; [[ "$5" == -- ]] || return 1; shift 5`. Después, `cmd` sale de `$1` y los argumentos son `"${@:2}"`.
    - **Test em34:** con una sonda que lleva argumentos (`-- printf '%s|' a 'b c'`), la salida es `a|b c|`.

11. **El test em3 pasa aunque `GH_TOKEN` se filtre.** No exporta `GH_TOKEN` ni crea `hosts.yml`, así que `gh auth token` sale distinto de 0 en cualquier caso.
    - **Corrección:** em3 exporta `GH_TOKEN=secreto-gh3` y crea `$HOME/.config/gh/hosts.yml` con `oauth_token: secreto-gh3b` antes del `run`.

12. **El test em23 no prueba lo que dice.** Al reemplazar el lanzador de Landlock por uno que sale 1, ya falla la sonda de `entorno_minimo_disponible`, así que el test ejercita «bwrap no disponible» y no «Landlock falla al ejecutar».
    - **Corrección:** el lanzador falso imprime `entorno-minimo-ok` si `$1 == /bin/echo` y sale 1 en cualquier otro caso. El test afirma que la salida contiene `entorno mínimo:`, que `$REPO/no-debe` no existe y que la salida **no** contiene `bwrap no disponible`.

13. **El plan se contradice sobre mc22.** La línea 62 dice que mc22 afirma `--ro-bind /usr /usr` en vez de `--ro-bind / /`, pero la línea 302 sigue exigiendo `--ro-bind / /`.
    - **Corrección:** en la línea 302, reemplazar `--ro-bind / /` por `--ro-bind /usr /usr` y agregar «y no contiene la secuencia `--ro-bind / /`».

14. **Los filtros `--filter "mc2[2-9]"` dependen de nombres de test que el plan no fija.** Si los nombres no llevan el ID, el filtro no encuentra ningún test.
    - **Corrección:** cada `@test` nuevo empieza con su ID y dos puntos (`@test "mc22: …"`, `@test "em1: …"`).
    - Para que «no encontró ningún test» no pase como rojo válido, el comando del rojo debe afirmar el conteo: `bats --count --filter 'mc2[2-9]' … | grep -qx 11 && bats --filter …`.

15. **Faltan herramientas que CLAUDE.md exige verificar en local.** CLAUDE.md pide `ruff` y `tsc --noEmit` en local. `ruff` y `uv` (normalmente en `~/.local/bin`) no están en `ENTORNO_MINIMO_HERRAMIENTAS`, así que no van a existir dentro y MiniMax no podrá verificar repos Python.
    - **Corrección:** agregar `ruff uv shellcheck` al arreglo y a la tercera prueba de humo.

16. **`_git_lanzador` y `FILTROS_NEUTROS` no tienen ubicación ni momento definidos.** `minimax-construye.sh:59` ya ejecuta `git -C "$REPO" branch` antes de cualquier punto que el plan nombre.
    - **Corrección:** definir `_git_lanzador`, y calcular `FILTROS_NEUTROS` una sola vez, inmediatamente después de `iniciar` (`:19`). Reemplazar `:59` por `_git_lanzador branch --show-current`.

17. **La comprobación de ancestro de la skill solo cubre la ruta resuelta.** El paso 10 aplica el `exit 1` solo a `realpath -m "$SCRIPT_DIR/.."`, pero también monta la ruta sin resolver (que en producción es `~/.claude/skills/…`).
    - **Corrección:** aplicar la misma comprobación (no ser `$HOME`, ni ancestro de `$HOME`, ni ancestro de `$state`) también a `$SCRIPT_DIR/..` sin resolver.

CRITICA: OBJECIONES
