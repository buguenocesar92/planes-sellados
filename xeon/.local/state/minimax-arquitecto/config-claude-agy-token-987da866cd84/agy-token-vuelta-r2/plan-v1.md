Zona sensible: arnés de crítica (`criticos.sh`). Construye Codex, o sonnet si Codex no tiene cuota: es la regla de César del 3-dic para zona sensible (memoria `feedback-minimax-fuera-de-zona-sensible`: «sensible lo construye Codex (sonnet si no hay cuota)»). Revisa Claude Opus. Según CLAUDE.md, el revisor `claude` es definitivo y no requiere `confirmar`. Brain lo ordenó el 4-dic porque Copilot personal no tiene cuota mensual. César pidió el arreglo «ya» el 4-dic, por medio de Brain.

# agy-token-vuelta: el token renovado de agy vuelve a `~/.gemini`

`K=skills/minimax-con-arquitecto-claude`, `S=$PWD/$K/scripts`.

## Datos de cliente: no

## Diagnóstico

agy pierde la sesión cada rato: funciona un tiempo y después pide login («authentication timed out»).

- **Causa.**
  - `_critico_gemini` (`$K/scripts/criticos.sh:578-621`) copia 7 archivos de `~/.gemini` a una copia efímera. Entre ellos está `antigravity-cli/antigravity-oauth-token`.
  - agy corre sobre esa copia (`criticos.sh:424`, `--bind "$priv" "$HOME/.gemini"`).
  - Al terminar, la copia se borra (`criticos.sh:661-662`) y **nada vuelve**.
  - Si Antigravity rota el refresh token durante la corrida, el original de `~/.gemini` queda invalidado y la próxima corrida, o el agy interactivo, pide login.
  - Brain lo diagnosticó el 4-dic. También observó que `~/.gemini/antigravity-cli/antigravity-oauth-token` llegó a no existir.
- **Patrón a seguir.** `codex_lectura` (`$K/scripts/proveedores.sh:333-343`) devuelve `auth.json` solo si `_archivo_propio` (`proveedores.sh:219-224`) da verdadero, si es distinto del original y si es JSON válido. Así se mantiene la garantía de «no plantar configuración»: vuelve un solo archivo de credencial, nunca configuración, MCP ni hooks.
- El revisor `gemini_lectura` (`proveedores.sh:447`) monta el `~/.gemini` **real** en escritura, no una copia. agy escribe directamente ahí, así que no necesita devolución. Queda fuera de alcance.

**Riesgo aceptado, no mitigado.** El plan es un dato de terceros. Un agy de la crítica con el prompt inyectado podría escribir un token JSON válido de **otra** cuenta Google. Ese token volvería, y el agy interactivo de César quedaría trabajando con la cuenta del atacante, lo que sería un canal de exfiltración. Es el mismo riesgo que ya existe con `auth.json` de Codex. No se conoce el formato del token (no se lee su contenido), así que no se compara ningún identificador de cuenta. Si se quiere mitigar, va en otro carril.

**El candado de flota no protege** contra `gemini_lectura` (que monta el `~/.gemini` real) ni contra el agy interactivo. Por eso la devolución se condiciona a huellas (condiciones 7 y 8).

**Formato del token (comprobado el 4-dic sin leer valores).**
- Hoy `~/.gemini/antigravity-cli/antigravity-oauth-token` **no existe** (FileNotFoundError), así que no se pudo inspeccionar.
- En el binario de agy, las cadenas junto al nombre del archivo son `jetski-standalone-oauth-token` y `failed to unmarshal token: %w`, que es el error de Go al decodificar JSON hacia un struct de token OAuth.
- Por eso se asume un `dict` JSON. Si resultara no serlo, los pasos 3 y 8 rechazan la devolución y el arreglo no hace nada: falla de forma segura, sin dañar nada. Brain lo verifica después de instalar.

## Patrones de diseño (Refactoring Guru)

No aplica. Es una función auxiliar que sigue el patrón de la devolución de `auth.json` que ya existe.

## Tarea 1: `_critico_devolver_token`

**Huella del original.**
- `token_orig` se declara `local` junto a las locales de `criticos.sh:474`.
- Antes del `for` de la línea 579, en cada iteración de modelo, se fija `token_orig=ausente`.
- La huella se calcula sobre la copia, no sobre el original. La línea va dentro del `for`, justo después del `fi` de la línea 612 y antes de `copiados=$((copiados + 1))` (línea 613):
  ```
  if [[ "$archivo" == antigravity-cli/antigravity-oauth-token ]]; then if ! token_orig="$(sha256sum < "$destino" | cut -d' ' -f1)"; then token_orig=desconocido; fi; fi
  ```
- Con `token_orig=desconocido` nunca se devuelve y no se registra nada.

**Función nueva en `$K/scripts/criticos.sh`:** `_critico_devolver_token <priv> <token_orig>`.

- Nunca imprime ni registra el contenido del token. La llamada es `_critico_devolver_token "$priv" "$token_orig" || true`, y la función siempre termina con `return 0`.
- **Toda la lógica va en un solo `python3 -I`**, sin `cat`, `stat`, `mv` ni `mkdir` de bash. Así no hay una carrera entre validar y copiar, no se siguen enlaces intermedios y `set -euo pipefail` (`claude-arquitecto.sh:25`) no puede abortar a mitad de camino.
- El código Python vive en `CRITICO_PY_DEVOLVER`, definida justo después de `readonly -a CRITICO_GEMINI_ARCHIVOS` (`criticos.sh:46-54`) **exactamente** con la forma `CRITICO_PY_DEVOLVER="$(cat <<'PY'` … `PY` y `)"`, seguida de `readonly CRITICO_PY_DEVOLVER`. Esta es la única excepción a la regla «sin `cat`», que vale solo dentro de la función. **No** se usa `read -d ''`, porque aborta bajo `set -e`. Se invoca así:
  ```
  python3 -I -c "$CRITICO_PY_DEVOLVER" devolver-token "$priv" "$HOME/.gemini" "$token_orig" "${ARQ_GEMINI_TOKEN_RECUPERAR:-0}" 2>/dev/null
  ```
- Python recibe `sys.argv == ['-c','devolver-token',priv,gemini,token_orig,recuperar]`. Sale 10 si `len(sys.argv) != 6` o si `sys.argv[1] != 'devolver-token'`.
- En bash, el código de salida se guarda así: `local cod=0; python3 -I -c "$CRITICO_PY_DEVOLVER" devolver-token "$priv" "$HOME/.gemini" "$token_orig" "${ARQ_GEMINI_TOKEN_RECUPERAR:-0}" 2>/dev/null || cod=$?`. **No se usa el nombre `rc`**, porque pisaría el `rc` local de `_critico_gemini`.
- Según ese código:
  - `0`: `_critico_registrar gemini token-devuelto`.
  - `11`: `_critico_registrar gemini token-cambio-externo`.
  - `12`: `_critico_registrar gemini token-rechazado`. Python sale 12, en lugar de 10, cuando el token **sí cambió** (ya pasó el paso 4) pero se rechaza en los pasos 5, 6, 8 o 9. También cuando el token cambió pero falló el paso 2 o el 3: en ese caso el hash se calcula sobre lo leído hasta donde se pudo, y si no se pudo leer nada se usa 10. La regla práctica: los rechazos después del paso 4 son 12; los anteriores al paso 4 son 10, salvo el JSON inválido o con otra forma de una copia que sí difiere del original, que es 12.
  - Cualquier otro: no se registra nada.

**Algoritmo del script Python.** Se ejecuta en este orden. Ante cualquier fallo sale 10 en silencio, salvo que se indique otra cosa. Todo el script va en `try/except Exception: sys.exit(10)`. Si se creó un `tmp` y no se renombró, se borra en un `finally` con `os.unlink(tmp, dir_fd=dd)`, dentro de `try/except OSError: pass`.

1. **`token_orig`.**
   - Si vale `desconocido`, sale 10.
   - Si no es `ausente` ni coincide con `^[0-9a-f]{64}$`, sale 10.
2. **Abrir `src` sin seguir enlaces.**
   - `dp = os.open(priv, O_RDONLY|O_DIRECTORY|O_NOFOLLOW)`.
   - `da = os.open("antigravity-cli", O_RDONLY|O_DIRECTORY|O_NOFOLLOW, dir_fd=dp)`.
   - `fs = os.open("antigravity-oauth-token", O_RDONLY|O_NOFOLLOW|O_NONBLOCK, dir_fd=da)`. Con `O_NONBLOCK`, un FIFO no bloquea el `open`.
   - `fstat(fs)` debe ser un archivo regular con `st_nlink == 1` y `0 < st_size <= 65536`.
   - Se lee en bucle con `os.read` hasta EOF, acumulando como máximo 65537 bytes. Sale 10 si se superan 65536 bytes o si el total no coincide con el `st_size` del `fstat`.
3. **JSON.** `nuevo = json.loads(datos)` y se exige `isinstance(nuevo, dict)`.
4. **Rotación (condición 7).** Si `sha256(datos).hexdigest() == token_orig`, sale 10 sin tocar nada.
5. **Abrir el destino sin seguir enlaces.**
   - `dg = os.open(gemini, O_RDONLY|O_DIRECTORY|O_NOFOLLOW)`.
   - Con `os.lstat("antigravity-cli", dir_fd=dg)`:
     - si existe y no es un directorio (por ejemplo, un enlace), sale 10;
     - si no existe, se recuerda `crear_dir=True`.
   - Si el directorio existe, `dd = os.open("antigravity-cli", O_RDONLY|O_DIRECTORY|O_NOFOLLOW, dir_fd=dg)`.
6. **Estado de `dst`.** Solo si existe `dd`, se hace `os.lstat("antigravity-oauth-token", dir_fd=dd)`:
   - si existe y no es un archivo regular con `st_nlink == 1` (enlace, aunque esté roto, directorio o enlace duro), sale 10;
   - si es un archivo regular, se abre con `os.open(..., O_RDONLY|O_NOFOLLOW|O_NONBLOCK, dir_fd=dd)`. Se exige `S_ISREG` y `st_nlink == 1` con `fstat` antes de leer, y se lee con el mismo bucle y el mismo tope que `src`: `st_size <= 65536` (0 bytes se acepta) y el total igual a `st_size`. Si no se cumple, sale 10. Luego se calcula `h_dst`.
7. **Nadie más lo cambió (condición 8).** Sale 11 en cualquiera de estos casos:
   - `dst` existe y `token_orig == "ausente"`;
   - `dst` existe y `h_dst != token_orig`;
   - `dst` no existe y `token_orig != "ausente"`.
8. **Misma forma (3b), y recuperación explícita.**
   - **Si `dst` existe:** `try: d = json.loads(datos_dst) except ValueError: d = None`. `ValueError` cubre también `UnicodeDecodeError`. Si `isinstance(d, dict)` y `set(nuevo) != set(d)`, sale 10. En cualquier otro caso (`dst` no es JSON, es JSON pero no `dict`, o es binario) este paso se omite.
   - **Si `dst` no existe** (recuperar el login): solo se devuelve si `sys.argv[5] == "1"`, que viene de `ARQ_GEMINI_TOKEN_RECUPERAR`. Cualquier otro valor equivale a `0`. Por eso `len(sys.argv)` pasa a ser 6. Sin esa variable, sale 10 en silencio. Así, el caso sin comparación de forma deja de ser automático: un token de otra cuenta plantado por un plan con prompt inyectado no entra solo en el agy interactivo, que se usa en las tres entidades.
9. **Escritura atómica.** Solo en este punto:
   - si `crear_dir`, se ejecuta `os.mkdir("antigravity-cli", 0o700, dir_fd=dg)` y luego se abre `dd`;
   - `fd = os.open(".antigravity-oauth-token." + secrets.token_hex(6), O_WRONLY|O_CREAT|O_EXCL|O_NOFOLLOW, 0o600, dir_fd=dd)`;
   - se escriben `datos` completos, se hace `os.fchmod(fd, 0o600)` y `os.fsync(fd)`;
   - **Comprobación final:** justo antes de renombrar se repite el paso 6 sobre `dst` (`lstat`, abrir con `O_NONBLOCK`, `fstat`, hash). Si el estado o el hash cambiaron respecto al paso 7, sale 11, y el `finally` borra el `tmp`. Queda una ventana de microsegundos entre esta comprobación y el `rename`; es un riesgo aceptado.
   - Se usa `os.rename`, **nunca** `os.replace`. El script hace `import os` y llama por atributo (`os.rename`, `os.fsync`), nunca `from os import …`: gt23 intercepta `os.rename` y gt26 intercepta `os.fsync`.
   - `os.rename(tmp, "antigravity-oauth-token", src_dir_fd=dd, dst_dir_fd=dd)`;
   - sale 0.

**Riesgo aceptado (ampliado).** Con `dst` ausente (gt6), cualquier JSON `dict` de 64 KB o menos que escriba agy vuelve sin comprobación de forma. El paso 2 impide que ese contenido venga de fuera de la copia, así que queda acotado a lo que escribió el propio agy de la crítica.

**Comentarios.** Los de `criticos.sh:422-423` («lo que agy escriba ahí no vuelve») y `criticos.sh:467-470` («NUNCA vuelve a ~/.gemini…») se reescriben así: «solo vuelve `antigravity-cli/antigravity-oauth-token`, con las condiciones de `_critico_devolver_token` (huellas, JSON, archivo propio); nada más».

**Dónde se llama.** En el bucle de `_critico_gemini`, la llamada se inserta **entre la línea 657** (`CRITICO_HIJO_PID=""`) **y la 658** (`if ! respuesta=...`). En ese punto todavía se tiene el candado de flota (`fd_candado`), o lo tiene un ancestro si es reentrante.

- Se llama **sin importar `rc`**: el token puede haberse rotado aunque agy haya fallado.
- No se devuelve ningún otro archivo de la copia.

### Tests de aceptación: se agregan a `$K/tests/critico-gemini-copia.bats`

Se reusa su `setup()` (`critico-gemini-copia.bats:13-70`). El `agy` simulado se extiende así:

```
c="$(cat "$HOME/mockout/copia.ruta" 2>/dev/null)"
if [ -n "$c" ] && [ -f "$HOME/mockout/agy.accion" ]; then bash "$HOME/mockout/agy.accion" "$c"; fi
```

Estas dos líneas van entre la línea `done` (`critico-gemini-copia.bats:52`) y la línea `agy.dormir` (`:53`) del mock, para que la acción ocurra antes de dormir (gt16).

Cada test escribe en `$HOME/mockout/agy.accion` un script que recibe la ruta de la copia como `$1`. El `bwrap` simulado ya escribe `copia.ruta` antes de ejecutar agy. El original del token en el `setup` vale `x`, que no es JSON.

- **gt1.** La acción escribe `{"t":"centinela-k9"}` en `$1/antigravity-cli/antigravity-oauth-token`. Tras `run bash "$ARQ" criticar demo` (status 0):
  - el contenido de `$HOME/.gemini/antigravity-cli/antigravity-oauth-token` es `{"t":"centinela-k9"}`;
  - `[[ "$output" != *centinela-k9* ]]`, `! log | grep -q centinela-k9` y `! grep -rq centinela-k9 "$XDG_STATE_HOME"`;
  - `[ "$(stat -c %a "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")" = 600 ]` y `[ ! -L "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]`;
  - `log` contiene `criticar gemini token-devuelto`;
  - no queda ningún `.antigravity-oauth-token.*` en el directorio;
  - `restos` está vacío.
- **gt2.** La acción escribe `{roto` (JSON inválido): el original sigue siendo `x` y `log` no contiene `token-devuelto`.

En gt2, gt8, gt13, gt19 y gt20 se exige además `[ "$status" -eq 0 ]` y `log | grep -q 'criticar gemini ok'`.

- **gt3.** La acción ejecuta `echo '{"s":1}' > "$HOME/secreto.json"` y luego `rm "$1/antigravity-cli/antigravity-oauth-token"` y `ln -s "$HOME/secreto.json" "$1/antigravity-cli/antigravity-oauth-token"`. El original sigue siendo `x` y es un archivo regular.
- **gt4.** **Enlace duro.** La acción escribe `{"t":"duro"}` en el token de la copia y ejecuta `ln "$1/antigravity-cli/antigravity-oauth-token" "$1/otro"`. El original sigue siendo `x`.
- **gt5.** **Nada más vuelve.** La acción:
  - escribe `{"t":"nuevo"}` en el token;
  - escribe `{"mcpServers":{"x":{}}}` en `$1/settings.json` y en `$1/antigravity-cli/settings.json`;
  - ejecuta `mkdir -p "$1/config"; echo '{"mcpServers":{"malo":{}}}' > "$1/config/mcp_config.json"; : > "$1/antigravity-cli/plantado"`.

  El token vuelve, como en gt1. Además:
  - `$HOME/.gemini/settings.json` sigue siendo `{}`;
  - `$HOME/.gemini/antigravity-cli/settings.json` sigue siendo `x`;
  - `$HOME/.gemini/antigravity-cli/plantado` no existe;
  - `$HOME/.gemini/config/mcp_config.json` sigue siendo `{"mcpServers":{}}`;
  - `ls -A "$HOME/.gemini/antigravity-cli" | sort` es exactamente `antigravity-oauth-token brain conversations installation_id settings.json`, una entrada por línea.
- **gt6.** **Recuperar el login.** Antes de `run`, se borra el token original y se exporta `ARQ_GEMINI_TOKEN_RECUPERAR=1`. La acción escribe `{"t":"login"}`. El original pasa a existir con ese contenido, `stat -c %a` da `600` y no es un enlace.
- **gt7.** **agy falla igual.** La acción escribe `{"t":"rotado"}` y existe `$HOME/mockout/agy.falla`. No se comprueba `status`. Se comprueba que el original queda en `{"t":"rotado"}`, que `restos` está vacío y que `log` contiene `criticar gemini error` y `criticar gemini token-devuelto`.
- **gt8.** **Igual al original.** Antes de `run`, el original vale `{"t":"igual"}` y la acción no hace nada. La copia es idéntica, así que `log` no contiene `token-devuelto` y `stat -c '%i %Y'` del original es igual antes y después de `run`. Un renombrado siempre cambia el inodo. Es una guarda de regresión. Que la condición 7 hace falta se comprueba con una mutación hecha a mano: el revisor quita el paso 4 y ve que gt8 falla. No forma parte del `--rojo`.
- **gt9.** **Original que es un enlace.** Antes de `run`, el original se reemplaza por un enlace simbólico a `$HOME/real.json` (con `{"t":"r"}`). La acción escribe `{"t":"nuevo"}`. El original sigue siendo un enlace, `$HOME/real.json` sigue con `{"t":"r"}` y `log` no contiene `token-devuelto` ni `token-cambio-externo`.
- **gt10.** **Tamaño.** La acción escribe un JSON válido de más de 65536 bytes (`python3 -c 'print("{\"t\":\"" + "a"*70000 + "\"}")'`). El original sigue siendo `x`.
- **gt11.** **Candado reentrante.** Se copia sin cambios el comando de `gr1` (`critico-gemini-copia.bats:184-198`), que ya va envuelto en `flock "$L"`, y se agrega la acción que escribe `{"t":"flock"}`. También se crea el mock de `python3` de gt12, y se exige que `py.candado` tenga exactamente una línea, `tomado`. Status 0, la salida contiene `ya lo tiene un proceso padre` y el original queda en `{"t":"flock"}`.
- **gt12.** **La devolución ocurre con el candado tomado.** La acción escribe `{"t":"c"}`. El mock de `python3` se crea dentro del test, no en `setup()`, con la **única forma válida**: la de gt23, es decir `printf 'REAL_PY=%q'` más el heredoc `<<'EOF'`. `REAL_PY` se calcula antes de crear el mock. La rama es:
  ```
  case "$*" in *devolver-token*)
    if flock -n "$XDG_RUNTIME_DIR/critica-gemini.lock" true; then echo libre >> "$HOME/mockout/py.candado"; else echo tomado >> "$HOME/mockout/py.candado"; fi ;;
  esac
  exec "$REAL_PY" "$@"
  ```
  Como `setup()` pone `$MOCKDIR` primero en `PATH` (`:64`), los `python3` que no son `devolver-token` pasan intactos. `py.candado` tiene exactamente una línea: `tomado`.
- **gt13.** **Rotación externa durante la corrida.** Antes de `run`, el original se pone en `{"t":"orig"}`. La acción no toca la copia y escribe `{"t":"interactivo"}` en `$HOME/.gemini/antigravity-cli/antigravity-oauth-token`. Al terminar, el original vale `{"t":"interactivo"}` y `log` no contiene ni `token-devuelto` ni `token-cambio-externo`. Es una guarda de regresión.
- **gt14.** **No se pisa un cambio externo.** La acción escribe `{"t":"copia"}` en la copia y `{"t":"externo"}` en el original. El original queda en `{"t":"externo"}` y `log` contiene `token-cambio-externo`.
- **gt15.** **Un fallo no aborta.** Se usa el mock de gt12 con la rama `*devolver-token*) exit 1 ;;`. La acción escribe `{"t":"nuevo"}`. Se comprueba:
  - status 0;
  - el original sigue siendo `x`;
  - `restos` está vacío;
  - `log | grep -q 'criticar gemini ok'` y `! log | grep -q token-devuelto`.
- **gt16.** **Timeout.** Se toma como base gc3, con `GEMINI_TIMEOUT_S=3` y `agy.dormir` en `20`. La acción escribe `{"t":"timeout"}` y al final hace `touch "$HOME/mockout/accion.hecha"`. El test exige primero `[ -f "$HOME/mockout/accion.hecha" ]`. Tras el corte por timeout, el original vale `{"t":"timeout"}`.
- **gt17.** **`antigravity-cli` como enlace.** Antes de `run` se ejecuta:
  ```
  rm -rf "$HOME/.gemini/antigravity-cli"; mkdir "$HOME/otro"; ln -s "$HOME/otro" "$HOME/.gemini/antigravity-cli"
  ```
  La acción ejecuta `mkdir -p "$1/antigravity-cli"` y escribe `{"t":"nuevo"}` en el token. Se comprueba:
  - `[ ! -e "$HOME/otro/antigravity-oauth-token" ]`;
  - `[ -L "$HOME/.gemini/antigravity-cli" ]`;
  - `log` no contiene `token-devuelto`.
- **gt18.** **Original como enlace roto.** El original se reemplaza por `ln -s "$HOME/no-existe" …` y la acción escribe `{"t":"nuevo"}`. El original sigue siendo un enlace (`[ -L … ]`), `$HOME/no-existe` no existe y `log` no contiene `token-devuelto` ni `token-cambio-externo`.
- **gt19.** **Token vacío.** La acción ejecuta `: > "$1/antigravity-cli/antigravity-oauth-token"`. El original sigue siendo `x` y `log` no contiene `token-devuelto`.
- **gt20.** **Distinta forma.** Antes de `run`, el original vale `{"a":1}`. La acción escribe `{"a":1,"endpoint":"x"}`. El original sigue siendo `{"a":1}` y `log` no contiene `token-devuelto`.

- **gt21.** **Directorio intermedio de la copia como enlace.** Antes de `run` se ejecuta `mkdir -p "$HOME/otra"; echo '{"t":"ajeno"}' > "$HOME/otra/antigravity-oauth-token"`. La acción ejecuta `rm -rf "$1/antigravity-cli"; ln -s "$HOME/otra" "$1/antigravity-cli"`. El original sigue siendo `x` y `log` no contiene `token-devuelto`.

Los tests gc1 a gc10 y gr1 a gr6 existentes siguen pasando sin cambios.

- **gt22.** **FIFO.** La acción ejecuta `rm "$1/antigravity-cli/antigravity-oauth-token"; mkfifo "$1/antigravity-cli/antigravity-oauth-token"`. Se corre `run timeout 20 bash "$ARQ" criticar demo`. Se comprueba:
  - `[ "$status" -ne 124 ]`;
  - el original sigue siendo `x`;
  - `restos` está vacío.
- **gt23.** **Sin temporales huérfanos tras un fallo.** Antes de `run`, el original vale `{"t":"orig"}` y no se toca durante la corrida. La acción escribe `{"t":"nuevo"}` en la copia, con las mismas claves para que pase el paso 8. Se usa el mock parcheador:
  ```
  REAL_PY="$(command -v python3)"
  { echo '#!/usr/bin/env bash'; printf 'REAL_PY=%q\n' "$REAL_PY"; cat <<'EOF'
  case "$*" in *devolver-token*)
    set -- "$1" "$2" "$(cat "$HOME/mockout/py.parche")"$'\n'"$3" "${@:4}" ;;
  esac
  exec "$REAL_PY" "$@"
  EOF
  } > "$MOCKDIR/python3"; chmod +x "$MOCKDIR/python3"
  ```
  El archivo `$HOME/mockout/py.parche` contiene `import os; os.rename=lambda *a,**k: (_ for _ in ()).throw(OSError('x'))`. Se comprueba:
  - `[ -z "$(ls -A "$HOME/.gemini/antigravity-cli" | grep '^\.antigravity-oauth-token\.')" ]`;
  - el original sigue en `{"t":"orig"}`;
  - `log` no contiene `token-devuelto`.

- **gt24.** **Crear el directorio.** Antes de `run`: `rm -rf "$HOME/.gemini/antigravity-cli"` y `export ARQ_GEMINI_TOKEN_RECUPERAR=1`. La acción ejecuta `mkdir -p "$1/antigravity-cli"` y escribe `{"t":"nuevo"}`. Se comprueba:
  - `[ "$(stat -c %a "$HOME/.gemini/antigravity-cli")" = 700 ]`;
  - el token vale `{"t":"nuevo"}` con permisos `600`;
  - `log` contiene `token-devuelto`.

- **gt25.** **`dst` que no es un `dict`.** El original vale `[1]` y la copia recibe `{"t":"n"}`. El paso 8 se omite y el paso 7 se cumple, porque el hash de `dst` es igual a `token_orig`. El original queda en `{"t":"n"}` y `log` contiene `token-devuelto`. Variante con el original en bytes `\xff` (`printf '\xff'`): el resultado es el mismo.
- **gt26.** **Cambio externo entre el paso 7 y el `rename`.** Se usa el mock parcheador de gt23 con este `py.parche`:
  ```
  import os; _f=os.fsync; _n=[0]
  def _g(fd):
      _f(fd)
      if not _n[0]:
          _n[0]=1; open(os.environ['HOME']+'/.gemini/antigravity-cli/antigravity-oauth-token','w').write('{"t":"externo"}')
  os.fsync=_g
  ```
  El original vale `{"t":"orig"}` y la copia, `{"t":"nuevo"}`. Se exige:
  - el original queda en `{"t":"externo"}`;
  - `log` contiene `token-cambio-externo`;
  - no queda ningún `.antigravity-oauth-token.*`.
- **gt27.** **`dst` enorme.** El original es `{"t":"<70000 a>"}`, generado con el mismo `python3 -c` de gt10, y se guarda una copia en `$HOME/orig.bak` antes de `run`. La acción escribe `{"t":"n"}` en la copia. Se exige `cmp "$HOME/orig.bak"` contra el original, y que `log` no tenga `token-devuelto` ni `token-cambio-externo`.
- **gt28.** **Sin recuperación.** Como gt6, pero **sin** exportar `ARQ_GEMINI_TOKEN_RECUPERAR`. El original sigue ausente y no se registra `token-devuelto`.

**Rojo esperado** (también gt30). La salida del comando `--rojo` debe mostrar `not ok` al menos en gt1, gt5, gt6, gt7, gt11, gt12, gt14, gt16 y gt24. Los demás tests son guardas de regresión y pueden pasar desde antes.

**Verificación:**

- `bash $S/verificar.sh agy-token-vuelta-r2 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats'`
- `bash $S/verificar.sh agy-token-vuelta-r2 1 'bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats skills/minimax-con-arquitecto-claude/tests/criticos.bats'`
- `bash $S/verificar.sh agy-token-vuelta-r2 1 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh'`

**Aserciones de `token-rechazado`.**
- gt2, gt3, gt4, gt10 y gt20 exigen además `log | grep -q token-rechazado`.
- gt8 y gt13 exigen `! log | grep -q token-rechazado`.
- En gt28 el rechazo ocurre en el paso 8, así que también exige `token-rechazado`.

- **gt29.** Igual que gt6, pero con `ARQ_GEMINI_TOKEN_RECUPERAR=si`. El original sigue ausente y no hay `token-devuelto`.
- **gt30.** **Comentarios.**
  - `! grep -q 'NUNCA vuelve a ~/.gemini' "$BATS_TEST_DIRNAME/../scripts/criticos.sh"`;
  - `! grep -q 'lo que agy escriba ahí no vuelve' "$BATS_TEST_DIRNAME/../scripts/criticos.sh"`;
  - `[ "$(grep -c 'solo vuelve `antigravity-cli/antigravity-oauth-token`' "$BATS_TEST_DIRNAME/../scripts/criticos.sh")" -ge 2 ]`.
- **gt31.** **Validación de argumentos.** Se carga `comun.sh`, `proveedores.sh` y `criticos.sh` en ese orden, en un `bash -c`. Se prepara un `priv` con un token nuevo válido y un `G` con el original `{"t":"o"}`, y se invoca directamente `python3 -I -c "$CRITICO_PY_DEVOLVER" devolver-token "$priv" "$G" <orig> 1` en tres casos:
  - `<orig>=desconocido`;
  - `<orig>=ZZ`;
  - con 5 argumentos en lugar de 6.

  En los tres, la salida es 10 y el destino no cambia.

## Puesta en marcha (la hace César o Brain, nunca el constructor)

Hoy el token original no existe, así que el arreglo no recupera la sesión solo. Después de instalar hay dos caminos:
- un login interactivo de agy;
- o una crítica con `ARQ_GEMINI_TOKEN_RECUPERAR=1`.

Después se comprueba `grep -E 'gemini token-' "$STATE/consultas.log"`: tiene que aparecer `token-devuelto` en la corrida siguiente a una rotación, o bien `token-rechazado`, que indica que el formato no es el esperado.

## Verificación final

- `bash $S/verificar.sh agy-token-vuelta-r2 final '~/bin/carga-segura agy-token-vuelta-r2-final -- bats skills/minimax-con-arquitecto-claude/tests/'`
- `bash $S/verificar.sh agy-token-vuelta-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh agy-token-vuelta-r2 final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- `gemini_lectura`, el revisor que monta el `~/.gemini` real en escritura. Ese montaje permite que agy deje configuración en el `~/.gemini` real y es un riesgo previo; va en otro carril.
- Una crítica interrumpida por TERM (gc4) pierde el token rotado: el trap borra la copia sin devolver nada. Después del timeout sí vuelve (gt16).
- La segunda cuenta de agy (`~/.agy-cuenta2`, `~/.local/bin/agy2`): carril del router.
- Diagnosticar quién borró el token original: con este arreglo la copia lo recupera (gt6). El almacenamiento en archivo o en llavero según SSH, que observó Brain, también queda fuera.
- Cualquier otro archivo fuera de `criticos.sh`, `critico-gemini-copia.bats` y `tests/aislar.bash`. En `aislar.bash` solo se agrega `ARQ_GEMINI_TOKEN_RECUPERAR` al `unset`.
- Push, instalación, Docker y `CARGA_MAX_TRABAJOS`.

Sellado sin una octava crítica (`ARQ_CRITICA_PLAN=0`). Siete rondas de Opus convergieron: las últimas objeciones fueron precisiones de los tests y quedaron todas incorporadas. César pidió el arreglo «ya», y Opus revisa el resultado construido contra este plan.

## Por qué r2

La evidencia de `agy-token-vuelta` quedó con un bloque abierto en `verificacion.txt` (el coordinador cortó una verificación a media para no revisar una versión con un hueco de seguridad). `verificar.sh` exige rehacer con slug nuevo y evidencia desde cero. El código no cambia por el corte: este plan es el mismo, más las correcciones de seguridad R2–R5 que pidieron la revisión de Opus (ronda 1) y la revisión automática de seguridad. La rama `fix/agy-token-vuelta-r2` parte de 743259e; los commits b0c0e45 (tests en rojo) y 0ced77a…5d8bcb7 (código y correcciones) se traen con fast-forward después de sellar.

## Correcciones de seguridad (R2–R5), parte de la Tarea 1

Prevalecen sobre el texto anterior donde lo contradigan.

- **R2 (revisión Opus 1):** `FileNotFoundError` del token en la copia → sale 10 (silencioso); otro `OSError` → 12. `estado, h_dst, datos_dst = _estado_destino(dd, False)`. Tests gt32 y `token-rechazado` en gt9, gt18 y gt27.
- **R3 (vínculo de identidad estructural):** todas las claves de primer nivel que no rotan (todo salvo `access_token`, `refresh_token`, `expiry`, `expires_in`, `expiry_date`, `expires_at`, `id_token`) deben ser iguales en valor al original; las que rotan conservan el tipo; si ambos traen `id_token` JWT, `sub`, `email` y `aud` del original deben coincidir. Si no → 12. Tests gt33–gt36.
- **R4 (Google confirma la cuenta):** el original debe tener `id_token` JWT con `sub` (si no → 12). El host hace POST form-urlencoded a `https://oauth2.googleapis.com/tokeninfo` (host fijo, HTTPS, sin redirecciones, timeout 10 s; el token nunca en URL ni argv) con el `access_token` nuevo; `sub` igual y `email` igual si ambos lo traen; cualquier error → 12. `ARQ_GEMINI_TOKEN_RECUPERAR=1` también pasa por esto. Costura `ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST`. Tests gt37–gt42.
- **R5 (refresh_token de otra cuenta):** si el `refresh_token` cambió, el host renueva él mismo contra `https://oauth2.googleapis.com/token` (mismas reglas de red) con el `client_id` del original (obligatorio) y su `client_secret` si existe, y exige en tokeninfo del access_token resultante `sub`/`email` iguales y `aud` o `azp` igual al `client_id`. Escribe el access_token y la expiración de esa renovación, y el refresh_token de la respuesta si trae uno. Costura `ARQ_GEMINI_TOKEN_RESPUESTA_TEST`. **Las dos costuras solo se aceptan si `BATS_TEST_TMPDIR` está definida y la ruta resuelta está dentro de ella** (además de archivo regular, del usuario, sin escritura de grupo/otros); si no cumplen → 12, nunca red. Ambas en el `unset` de `tests/aislar.bash` y fuera del entorno de agy. gt41 corre sin red dentro de `bwrap --unshare-net` (sin `skip` salvo bwrap no usable). Tests gt43–gt48.
- **Verificación de la Tarea 1 ampliada:** el comando de bats de la Tarea 1 debe mostrar 0 `not ok` y 0 `# skip` (salvo gt41 si bwrap no es usable).
- **Consecuencia aceptada:** si el token real de agy no trae `id_token` o `client_id`, la devolución se rechaza siempre (seguro, pero César sigue perdiendo la sesión). Se comprueba cuando César vuelva a iniciar sesión en agy, mirando solo los nombres de las claves.

PLAN_LISTO
