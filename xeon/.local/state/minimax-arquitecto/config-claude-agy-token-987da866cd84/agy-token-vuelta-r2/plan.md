## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:219-236` define `_NoRedirect`, pero `_tokeninfo` crea el opener con `build_opener(_NoRedirect())`; `urllib` hereda `HTTPS_PROXY`/`ALL_PROXY` del entorno.
- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:256-272` repite el mismo problema para `/token`.
- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:350-359,528-530` incluye `ARQ_GEMINI_TOKEN_RECUPERAR` en el contrato Python.
- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:401-437` rechaza con código 12 cuando falta el destino; por tanto la recuperación documentada nunca funciona.
- Los tests actuales ya establecen el comportamiento seguro de rechazo en `critico-gemini-copia.bats:361-370`, `:637-647` y `:724-733`; deben conservarse y dejar de sugerir que la variable habilita recuperación.
- La validación R2–R5 existente, incluidos `gt32`–`gt48`, se conserva sin cambios funcionales.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección localizada de seguridad en una función existente; no introduce una familia de objetos intercambiables ni reduce una complejidad que justifique un patrón.

## Cambios al plan

La revisión permite eliminar completamente la recuperación cuando falta el destino. Se adopta esa alternativa porque no existe una identidad confiable en `~/.gemini` con la que validar un token recién creado. Por tanto:

- `ARQ_GEMINI_TOKEN_RECUPERAR` deja de formar parte del contrato de producción.
- Un destino ausente siempre se rechaza con código interno 12 y nunca crea `antigravity-cli`.
- Se mantienen los criterios de seguridad R2–R5 para destinos existentes.
- El criterio anterior que esperaba recuperar un login ausente queda reemplazado por el rechazo verificable; `gt6`, `gt24` y `gt29` lo prueban.

## Tarea 1: Aislar las llamadas OAuth y eliminar la recuperación no verificable

Archivos exactos:

- Modificar `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`.
- Modificar `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`.
- Modificar `skills/minimax-con-arquitecto-claude/tests/aislar.bash`.

### Test primero

En `critico-gemini-copia.bats`, conservar `gt6` y `gt24` con estos cuerpos completos, eliminando sus `export ARQ_GEMINI_TOKEN_RECUPERAR=1`:

```bash
@test "gt6: token ausente en el destino se rechaza y no se crea" {
  rm "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"
  cat > "$HOME/mockout/agy.accion" <<'EOF'
printf '%s' '{"t":"login-test"}' > "$1/antigravity-cli/antigravity-oauth-token"
EOF
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]
  log | grep -q token-rechazado
  ! log | grep -q login-test
}
```

```bash
@test "gt24: directorio antigravity-cli ausente se rechaza y no se crea" {
  rm -rf "$HOME/.gemini/antigravity-cli"
  cat > "$HOME/mockout/agy.accion" <<'EOF'
mkdir -p "$1/antigravity-cli"
printf '%s' '{"t":"login-test"}' > "$1/antigravity-cli/antigravity-oauth-token"
EOF
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]
  log | grep -q token-rechazado
  ! log | grep -q login-test
}
```

Reemplazar `gt29` por este test de regresión de compatibilidad: aunque un llamador antiguo exporte la variable, la implementación no debe leerla:

```bash
@test "gt29: ARQ_GEMINI_TOKEN_RECUPERAR no habilita una recuperación insegura" {
  rm "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"
  export ARQ_GEMINI_TOKEN_RECUPERAR=1
  cat > "$HOME/mockout/agy.accion" <<'EOF'
printf '%s' '{"t":"login-test"}' > "$1/antigravity-cli/antigravity-oauth-token"
EOF
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]
  log | grep -q token-rechazado
  ! log | grep -q login-test
}
```

Añadir después de `preparar_renovacion` este helper completo para detectar un uso real del proxy:

```bash
proxy_hostil_no_usado() {
  local puerto="$HOME/mockout/proxy.puerto"
  local usado="$HOME/mockout/proxy.usado"
  local real_py pid puerto_real rc

  real_py="$(command -p -v python3)"
  "$real_py" - "$puerto" "$usado" <<'PY' &
import socket
import sys

puerto, usado = sys.argv[1:3]
with socket.socket() as servidor:
    servidor.bind(("127.0.0.1", 0))
    servidor.listen(1)
    with open(puerto, "w", encoding="ascii") as salida:
        salida.write(str(servidor.getsockname()[1]))
    servidor.settimeout(12)
    try:
        conexion, _ = servidor.accept()
    except socket.timeout:
        raise SystemExit(0)
    with conexion:
        with open(usado, "w", encoding="ascii") as salida:
            salida.write("usado")
PY
  pid=$!

  for _ in $(seq 1 100); do
    [ -s "$puerto" ] && break
    sleep 0.01
  done
  [ -s "$puerto" ] || {
    kill "$pid" 2>/dev/null || true
    wait "$pid" 2>/dev/null || true
    return 1
  }

  puerto_real="$(cat "$puerto")"
  export HTTPS_PROXY="http://127.0.0.1:$puerto_real"
  export ALL_PROXY="http://127.0.0.1:$puerto_real"
  export HTTP_PROXY="http://127.0.0.1:$puerto_real"
  unset NO_PROXY no_proxy

  run bash "$ARQ" criticar demo
  rc=$status

  kill "$pid" 2>/dev/null || true
  wait "$pid" 2>/dev/null || true

  [ "$rc" -eq 0 ]
  [ ! -e "$usado" ]
  ! [[ "$output" == *rotado-test* ]]
  ! log | grep -q rotado-test
}
```

Añadir estos dos tests completos:

```bash
@test "gt49: tokeninfo no usa HTTPS_PROXY ni ALL_PROXY" {
  preparar_identidad
  unset ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST ARQ_GEMINI_TOKEN_RESPUESTA_TEST
  original=$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")
  cat > "$HOME/mockout/agy.accion" <<EOF
printf '%s' '{"access_token":"rotado-test","id_token":"$ID_TOKEN"}' > "\$1/antigravity-cli/antigravity-oauth-token"
EOF
  proxy_hostil_no_usado
  [ "$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")" = "$original" ]
}
```

```bash
@test "gt50: renovación en /token no usa HTTPS_PROXY ni ALL_PROXY" {
  preparar_renovacion
  unset ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST ARQ_GEMINI_TOKEN_RESPUESTA_TEST
  original=$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")
  cat > "$HOME/mockout/agy.accion" <<EOF
printf '%s' '{"access_token":"rotado-test","refresh_token":"refresh-test-2","client_id":"c1","expires_in":10,"id_token":"$ID_TOKEN"}' > "\$1/antigravity-cli/antigravity-oauth-token"
EOF
  proxy_hostil_no_usado
  [ "$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")" = "$original" ]
}
```

### Cambios de implementación

1. En `criticos.sh`, añadir `import ssl` junto a los imports existentes.

2. Después de `_NoRedirect` y antes de `_tokeninfo`, añadir exactamente:

```python
def _abridor_google():
    return urllib.request.build_opener(
        urllib.request.ProxyHandler({}),
        urllib.request.HTTPSHandler(context=ssl.create_default_context()),
        _NoRedirect(),
    )
```

3. Sustituir ambas apariciones de:

```python
abridor = urllib.request.build_opener(_NoRedirect())
```

por:

```python
abridor = _abridor_google()
```

Debe quedar una llamada en `_tokeninfo` y otra en `_respuesta_token_real`. `ProxyHandler({})` es obligatorio para ignorar proxies del entorno; `HTTPSHandler(context=ssl.create_default_context())` es obligatorio para TLS verificado; `_NoRedirect()` debe conservarse.

4. Cambiar el contrato de argumentos de `CRITICO_PY_DEVOLVER`:

```python
if len(sys.argv) != 8 or sys.argv[1] != "devolver-token":
    sys.exit(10)

priv = sys.argv[2]
gemini = sys.argv[3]
token_orig = sys.argv[4]
respuesta_test = sys.argv[5]
respuesta_token_test = sys.argv[6]
bats_tmpdir = sys.argv[7]
```

Eliminar por completo la variable Python `recuperar`.

5. Cambiar la llamada Bash de `_critico_devolver_token` a:

```bash
python3 -I -c "$CRITICO_PY_DEVOLVER" devolver-token \
  "$priv" "$HOME/.gemini" "$token_orig" \
  "${ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST:-}" \
  "${ARQ_GEMINI_TOKEN_RESPUESTA_TEST:-}" \
  "${BATS_TEST_TMPDIR:-}" 2>/dev/null || cod=$?
```

No debe aparecer `ARQ_GEMINI_TOKEN_RECUPERAR` en `criticos.sh`.

6. En el bloque que abre el destino, reemplazar la lógica de `crear_dir` por rechazo inmediato:

```python
dg = os.open(gemini, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW)
try:
    directorio = os.lstat("antigravity-cli", dir_fd=dg)
except FileNotFoundError:
    sys.exit(12)
if not stat.S_ISDIR(directorio.st_mode):
    sys.exit(12)

dd = os.open(
    "antigravity-cli",
    os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW,
    dir_fd=dg,
)
estado, h_dst, datos_dst = _estado_destino(dd, False)
if estado == 2:
    sys.exit(12)
```

Después de validar que `token_orig == "ausente"` o que el hash coincide, exigir:

```python
if estado != 1:
    sys.exit(12)
```

Eliminar el bloque de creación:

```python
if crear_dir:
    os.mkdir(...)
    dd = os.open(...)
```

No crear nunca `antigravity-cli` durante la devolución.

7. En `tests/aislar.bash:21`, quitar `ARQ_GEMINI_TOKEN_RECUPERAR` del `unset`. El test `gt29` lo exporta explícitamente para demostrar que producción lo ignora.

### Verificación exacta

```bash
bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats -f 'gt(6|24|29|49|50)'
```

Salida esperada: cinco líneas `ok`, código de salida `0`, ninguna línea `not ok`.

```bash
bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats
```

Salida esperada: todos los tests existentes y nuevos pasan; `0` líneas `not ok`; `0` líneas `# skip`, salvo que el entorno no pueda ejecutar `bwrap` en `gt41`.

```bash
grep -Fq 'urllib.request.ProxyHandler({})' skills/minimax-con-arquitecto-claude/scripts/criticos.sh
grep -Fq 'urllib.request.HTTPSHandler(context=ssl.create_default_context())' skills/minimax-con-arquitecto-claude/scripts/criticos.sh
test "$(grep -c 'abridor = _abridor_google()' skills/minimax-con-arquitecto-claude/scripts/criticos.sh)" -eq 2
! grep -q 'ARQ_GEMINI_TOKEN_RECUPERAR' skills/minimax-con-arquitecto-claude/scripts/criticos.sh
```

Salida esperada: código `0` y ninguna salida.

```bash
shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh
git diff --check
```

Salida esperada: código `0` y salida vacía.

### Criterios de aceptación

- Ninguna solicitud a Google usa `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` ni `NO_PROXY`.
- Las dos rutas OAuth usan `_abridor_google()`, TLS verificado y redirecciones bloqueadas.
- Un proxy hostil no recibe ninguna conexión en `gt49` ni `gt50`.
- `ARQ_GEMINI_TOKEN_RECUPERAR` no aparece en el código de producción ni modifica el resultado.
- Si falta el token original o `antigravity-cli`, no se crea nada y se registra `token-rechazado`.
- `gt32`–`gt48` y el resto de la suite conservan su comportamiento.
- Ningún token sintético aparece en stdout ni en `consultas.log`.
- Solo se modifican los tres archivos indicados y el diff permanece por debajo de 20 KB.

## Fuera de alcance

- `gemini_lectura` y cualquier montaje de `~/.gemini` real en escritura.
- Cambiar las validaciones R2–R5 ya implementadas.
- Cambiar endpoints, scopes, formato OAuth o almacenamiento de credenciales.
- Añadir una identidad alternativa desde `oauth_creds.json` o `google_accounts.json`.
- Modificar el comportamiento de otros críticos.
- Push, instalación, despliegue, Docker, cuentas adicionales de agy y `CARGA_MAX_TRABAJOS`.
- Leer archivos de credenciales, `.env`, llaves, certificados o valores secretos.

PLAN_LISTO
## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:219-236` define `_NoRedirect`, pero `_tokeninfo` crea el opener con `build_opener(_NoRedirect())`; `urllib` hereda `HTTPS_PROXY`/`ALL_PROXY` del entorno.
- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:256-272` repite el mismo problema para `/token`.
- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:350-359,528-530` incluye `ARQ_GEMINI_TOKEN_RECUPERAR` en el contrato Python.
- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:401-437` rechaza con código 12 cuando falta el destino; por tanto la recuperación documentada nunca funciona.
- Los tests actuales ya establecen el comportamiento seguro de rechazo en `critico-gemini-copia.bats:361-370`, `:637-647` y `:724-733`; deben conservarse y dejar de sugerir que la variable habilita recuperación.
- La validación R2–R5 existente, incluidos `gt32`–`gt48`, se conserva sin cambios funcionales.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección localizada de seguridad en una función existente; no introduce una familia de objetos intercambiables ni reduce una complejidad que justifique un patrón.

## Cambios al plan

La revisión permite eliminar completamente la recuperación cuando falta el destino. Se adopta esa alternativa porque no existe una identidad confiable en `~/.gemini` con la que validar un token recién creado. Por tanto:

- `ARQ_GEMINI_TOKEN_RECUPERAR` deja de formar parte del contrato de producción.
- Un destino ausente siempre se rechaza con código interno 12 y nunca crea `antigravity-cli`.
- Se mantienen los criterios de seguridad R2–R5 para destinos existentes.
- El criterio anterior que esperaba recuperar un login ausente queda reemplazado por el rechazo verificable; `gt6`, `gt24` y `gt29` lo prueban.

## Tarea 1: Aislar las llamadas OAuth y eliminar la recuperación no verificable

Archivos exactos:

- Modificar `skills/minimax-con-arquitecto-claude/scripts/criticos.sh`.
- Modificar `skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats`.
- Modificar `skills/minimax-con-arquitecto-claude/tests/aislar.bash`.

### Test primero

En `critico-gemini-copia.bats`, conservar `gt6` y `gt24` con estos cuerpos completos, eliminando sus `export ARQ_GEMINI_TOKEN_RECUPERAR=1`:

```bash
@test "gt6: token ausente en el destino se rechaza y no se crea" {
  rm "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"
  cat > "$HOME/mockout/agy.accion" <<'EOF'
printf '%s' '{"t":"login-test"}' > "$1/antigravity-cli/antigravity-oauth-token"
EOF
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]
  log | grep -q token-rechazado
  ! log | grep -q login-test
}
```

```bash
@test "gt24: directorio antigravity-cli ausente se rechaza y no se crea" {
  rm -rf "$HOME/.gemini/antigravity-cli"
  cat > "$HOME/mockout/agy.accion" <<'EOF'
mkdir -p "$1/antigravity-cli"
printf '%s' '{"t":"login-test"}' > "$1/antigravity-cli/antigravity-oauth-token"
EOF
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]
  log | grep -q token-rechazado
  ! log | grep -q login-test
}
```

Reemplazar `gt29` por este test de regresión de compatibilidad: aunque un llamador antiguo exporte la variable, la implementación no debe leerla:

```bash
@test "gt29: ARQ_GEMINI_TOKEN_RECUPERAR no habilita una recuperación insegura" {
  rm "$HOME/.gemini/antigravity-cli/antigravity-oauth-token"
  export ARQ_GEMINI_TOKEN_RECUPERAR=1
  cat > "$HOME/mockout/agy.accion" <<'EOF'
printf '%s' '{"t":"login-test"}' > "$1/antigravity-cli/antigravity-oauth-token"
EOF
  run bash "$ARQ" criticar demo
  [ "$status" -eq 0 ]
  [ ! -e "$HOME/.gemini/antigravity-cli/antigravity-oauth-token" ]
  log | grep -q token-rechazado
  ! log | grep -q login-test
}
```

Añadir después de `preparar_renovacion` este helper completo para detectar un uso real del proxy:

```bash
proxy_hostil_no_usado() {
  local puerto="$HOME/mockout/proxy.puerto"
  local usado="$HOME/mockout/proxy.usado"
  local real_py pid puerto_real rc

  real_py="$(command -p -v python3)"
  "$real_py" - "$puerto" "$usado" <<'PY' &
import socket
import sys

puerto, usado = sys.argv[1:3]
with socket.socket() as servidor:
    servidor.bind(("127.0.0.1", 0))
    servidor.listen(1)
    with open(puerto, "w", encoding="ascii") as salida:
        salida.write(str(servidor.getsockname()[1]))
    servidor.settimeout(12)
    try:
        conexion, _ = servidor.accept()
    except socket.timeout:
        raise SystemExit(0)
    with conexion:
        with open(usado, "w", encoding="ascii") as salida:
            salida.write("usado")
PY
  pid=$!

  for _ in $(seq 1 100); do
    [ -s "$puerto" ] && break
    sleep 0.01
  done
  [ -s "$puerto" ] || {
    kill "$pid" 2>/dev/null || true
    wait "$pid" 2>/dev/null || true
    return 1
  }

  puerto_real="$(cat "$puerto")"
  export HTTPS_PROXY="http://127.0.0.1:$puerto_real"
  export ALL_PROXY="http://127.0.0.1:$puerto_real"
  export HTTP_PROXY="http://127.0.0.1:$puerto_real"
  unset NO_PROXY no_proxy

  run bash "$ARQ" criticar demo
  rc=$status

  kill "$pid" 2>/dev/null || true
  wait "$pid" 2>/dev/null || true

  [ "$rc" -eq 0 ]
  [ ! -e "$usado" ]
  ! [[ "$output" == *rotado-test* ]]
  ! log | grep -q rotado-test
}
```

Añadir estos dos tests completos:

```bash
@test "gt49: tokeninfo no usa HTTPS_PROXY ni ALL_PROXY" {
  preparar_identidad
  unset ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST ARQ_GEMINI_TOKEN_RESPUESTA_TEST
  original=$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")
  cat > "$HOME/mockout/agy.accion" <<EOF
printf '%s' '{"access_token":"rotado-test","id_token":"$ID_TOKEN"}' > "\$1/antigravity-cli/antigravity-oauth-token"
EOF
  proxy_hostil_no_usado
  [ "$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")" = "$original" ]
}
```

```bash
@test "gt50: renovación en /token no usa HTTPS_PROXY ni ALL_PROXY" {
  preparar_renovacion
  unset ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST ARQ_GEMINI_TOKEN_RESPUESTA_TEST
  original=$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")
  cat > "$HOME/mockout/agy.accion" <<EOF
printf '%s' '{"access_token":"rotado-test","refresh_token":"refresh-test-2","client_id":"c1","expires_in":10,"id_token":"$ID_TOKEN"}' > "\$1/antigravity-cli/antigravity-oauth-token"
EOF
  proxy_hostil_no_usado
  [ "$(cat "$HOME/.gemini/antigravity-cli/antigravity-oauth-token")" = "$original" ]
}
```

### Cambios de implementación

1. En `criticos.sh`, añadir `import ssl` junto a los imports existentes.

2. Después de `_NoRedirect` y antes de `_tokeninfo`, añadir exactamente:

```python
def _abridor_google():
    return urllib.request.build_opener(
        urllib.request.ProxyHandler({}),
        urllib.request.HTTPSHandler(context=ssl.create_default_context()),
        _NoRedirect(),
    )
```

3. Sustituir ambas apariciones de:

```python
abridor = urllib.request.build_opener(_NoRedirect())
```

por:

```python
abridor = _abridor_google()
```

Debe quedar una llamada en `_tokeninfo` y otra en `_respuesta_token_real`. `ProxyHandler({})` es obligatorio para ignorar proxies del entorno; `HTTPSHandler(context=ssl.create_default_context())` es obligatorio para TLS verificado; `_NoRedirect()` debe conservarse.

4. Cambiar el contrato de argumentos de `CRITICO_PY_DEVOLVER`:

```python
if len(sys.argv) != 8 or sys.argv[1] != "devolver-token":
    sys.exit(10)

priv = sys.argv[2]
gemini = sys.argv[3]
token_orig = sys.argv[4]
respuesta_test = sys.argv[5]
respuesta_token_test = sys.argv[6]
bats_tmpdir = sys.argv[7]
```

Eliminar por completo la variable Python `recuperar`.

5. Cambiar la llamada Bash de `_critico_devolver_token` a:

```bash
python3 -I -c "$CRITICO_PY_DEVOLVER" devolver-token \
  "$priv" "$HOME/.gemini" "$token_orig" \
  "${ARQ_GEMINI_TOKENINFO_RESPUESTA_TEST:-}" \
  "${ARQ_GEMINI_TOKEN_RESPUESTA_TEST:-}" \
  "${BATS_TEST_TMPDIR:-}" 2>/dev/null || cod=$?
```

No debe aparecer `ARQ_GEMINI_TOKEN_RECUPERAR` en `criticos.sh`.

6. En el bloque que abre el destino, reemplazar la lógica de `crear_dir` por rechazo inmediato:

```python
dg = os.open(gemini, os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW)
try:
    directorio = os.lstat("antigravity-cli", dir_fd=dg)
except FileNotFoundError:
    sys.exit(12)
if not stat.S_ISDIR(directorio.st_mode):
    sys.exit(12)

dd = os.open(
    "antigravity-cli",
    os.O_RDONLY | os.O_DIRECTORY | os.O_NOFOLLOW,
    dir_fd=dg,
)
estado, h_dst, datos_dst = _estado_destino(dd, False)
if estado == 2:
    sys.exit(12)
```

Después de validar que `token_orig == "ausente"` o que el hash coincide, exigir:

```python
if estado != 1:
    sys.exit(12)
```

Eliminar el bloque de creación:

```python
if crear_dir:
    os.mkdir(...)
    dd = os.open(...)
```

No crear nunca `antigravity-cli` durante la devolución.

7. En `tests/aislar.bash:21`, quitar `ARQ_GEMINI_TOKEN_RECUPERAR` del `unset`. El test `gt29` lo exporta explícitamente para demostrar que producción lo ignora.

### Verificación exacta

```bash
bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats -f 'gt(6|24|29|49|50)'
```

Salida esperada: cinco líneas `ok`, código de salida `0`, ninguna línea `not ok`.

```bash
bats skills/minimax-con-arquitecto-claude/tests/critico-gemini-copia.bats
```

Salida esperada: todos los tests existentes y nuevos pasan; `0` líneas `not ok`; `0` líneas `# skip`, salvo que el entorno no pueda ejecutar `bwrap` en `gt41`.

```bash
grep -Fq 'urllib.request.ProxyHandler({})' skills/minimax-con-arquitecto-claude/scripts/criticos.sh
grep -Fq 'urllib.request.HTTPSHandler(context=ssl.create_default_context())' skills/minimax-con-arquitecto-claude/scripts/criticos.sh
test "$(grep -c 'abridor = _abridor_google()' skills/minimax-con-arquitecto-claude/scripts/criticos.sh)" -eq 2
! grep -q 'ARQ_GEMINI_TOKEN_RECUPERAR' skills/minimax-con-arquitecto-claude/scripts/criticos.sh
```

Salida esperada: código `0` y ninguna salida.

```bash
shellcheck -x skills/minimax-con-arquitecto-claude/scripts/criticos.sh
git diff --check
```

Salida esperada: código `0` y salida vacía.

### Criterios de aceptación

- Ninguna solicitud a Google usa `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` ni `NO_PROXY`.
- Las dos rutas OAuth usan `_abridor_google()`, TLS verificado y redirecciones bloqueadas.
- Un proxy hostil no recibe ninguna conexión en `gt49` ni `gt50`.
- `ARQ_GEMINI_TOKEN_RECUPERAR` no aparece en el código de producción ni modifica el resultado.
- Si falta el token original o `antigravity-cli`, no se crea nada y se registra `token-rechazado`.
- `gt32`–`gt48` y el resto de la suite conservan su comportamiento.
- Ningún token sintético aparece en stdout ni en `consultas.log`.
- Solo se modifican los tres archivos indicados y el diff permanece por debajo de 20 KB.

## Fuera de alcance

- `gemini_lectura` y cualquier montaje de `~/.gemini` real en escritura.
- Cambiar las validaciones R2–R5 ya implementadas.
- Cambiar endpoints, scopes, formato OAuth o almacenamiento de credenciales.
- Añadir una identidad alternativa desde `oauth_creds.json` o `google_accounts.json`.
- Modificar el comportamiento de otros críticos.
- Push, instalación, despliegue, Docker, cuentas adicionales de agy y `CARGA_MAX_TRABAJOS`.
- Leer archivos de credenciales, `.env`, llaves, certificados o valores secretos.

PLAN_LISTO
