Reescribo el plan completo: las tareas 1–3 quedan como cumplidas y los seis ítems repetidos pasan a ser las tareas 4–9, cada una con fragmento exacto, test completo y comando de comprobación. No pude ejecutar nada en esta sesión (solo lectura), así que los tests nuevos están razonados contra el código de `f67f402`, no corridos.

# S0b: el constructor aislado sale a internet solo por un proxy que niega la red local (plan v3)

Spec: Hefesto Studio, carril S0 (`docs/superpowers/specs/2026-11-28-hefesto-studio-design.md`). Slug: `s0b-red-filtrada`. Rama: `feature/s0b-red-filtrada`. HEAD de referencia: `f67f402`.

**Para el constructor, antes de empezar:**

- Las tareas 1, 2 y 3 ya están hechas y aprobadas. No se tocan.
- Las rondas 1 y 2 fallaron porque no se cambió ninguna línea de los seis defectos de la revisión. Esta vez el trabajo son las tareas 4 a 9, en ese orden, una por commit.
- Los números de línea son los de `f67f402` y se corren después de cada tarea: ubica cada bloque por su texto.
- Abreviaturas usadas abajo:
  - `PY` = `skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py`
  - `SH` = `skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh`
  - `BATS` = `skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats`
  - `S` = `~/.claude/skills/minimax-con-arquitecto-claude/scripts`
- Procedimiento fijo de cada tarea 4–9:
  1. Pega el test al final de `BATS`, tal cual está escrito aquí.
  2. Corre `bash $S/verificar.sh s0b-red-filtrada <N> --rojo '<comando de verificación>'`. Tiene que fallar.
  3. Aplica el cambio de código exacto.
  4. Corre `bash $S/verificar.sh s0b-red-filtrada <N> '<comando de verificación>'`. Tiene que salir 0.
  5. Corre `bats skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats`. Tiene que salir 0.
  6. Haz el commit con `git commit --only -- <rutas de la tarea> -m "<mensaje en español>"`, sin atribución a IA.

## Diagnóstico

Lo que ya existe (tareas 1–3, commits `0c41d46` a `f67f402`):

- `PY` implementa la regla `decidir`, el proxy `CONNECT`, la bitácora, `PR_SET_PDEATHSIG` y `--probar-destino`.
- `SH:134-141` valida `ARQ_CONSTRUCTOR_RED`; `SH:435-509` arma el modo `filtrada`.
- `BATS` tiene 39 tests; `SKILL.md` documenta el modo.

Los seis defectos abiertos (revisión 2, todos `[REPETIDO]`):

1. **Carrera en el tope de túneles.** `PY:426` comprueba `self.tuneles >= LIMITE_TUNELES`, pero `PY:442` incrementa recién después del `await asyncio.open_connection()` de `PY:435`. Con N pedidos simultáneos hacia destinos lentos, todos pasan la comprobación.
2. **Inactividad por sentido, no por túnel.** `PY:463` aplica `wait_for(lector.read(), TIEMPO_INACTIVO)` en cada `_copiar`. Una descarga larga sin subida corta el sentido cliente→destino a los 300 s y `PY:474` cierra el socket del destino, aunque el túnel tenga tráfico.
3. **Bitácora inyectable.** `PY:411` corta la línea de pedido solo por `\r\n`, `PY:419` toma `partes[1]` y `PY:344` lo escribe sin sanear. Un `\n` suelto en el objetivo crea líneas físicas falsas.
4. **`socat` sin canonicalizar y sustituido en el texto.** `SH:442` usa `command -v`, que devuelve una ruta relativa tal cual. `SH:476` la pega sin comillas dentro del guion de `bash -c` (`SH:475`), así que un espacio rompe el arranque y un `;` inyecta comandos.
5. **Bitácora que falla en silencio.** `PY:319-323`: si `ARQ_CONSTRUCTOR_RED_LOG` está definida y `open` falla, el `except OSError: pass` cae a stderr y la traza se pierde.
6. **Máscaras bajo `/run` mal reconstruidas.** `SH:466` agrega `--ro-bind` y el destino pero omite el origen, lo que desalinea los argumentos de bwrap. Además `SH:505-506` emite las máscaras antes de `--bind "$dir" /run/arq-proxy`, y el diseño las exige al final.

Datos que condicionan los tests:

- `_mascaras_secretos` (`proveedores.sh:144-187`) solo genera rutas bajo `$HOME` y `$REPO`, nunca bajo `/run`. El test de la tarea 9 redefine esa función dentro del test para forzar una máscara bajo `/run`.
- El `/tmp` del sandbox es un tmpfs (`SH:233`), así que un binario bajo `$BATS_TEST_TMPDIR` no existe adentro. El HOME de prueba vive bajo `tests/.tmp` y sí se ve adentro (`BATS:76`).
- El proxy no registra las conexiones vacías (`PY:406-409`), así que la sonda de arranque de `socat` no agrega líneas a la bitácora.

## Diseño (vigente; aclarados los puntos 3, 4, 7 y 8)

Los puntos 1, 2, 5, 6, 9, 10 y 11 del plan v2 no cambian y ya están implementados. Los aclarados quedan así:

- **3. Orden de montajes en `filtrada`:** después de `"${mont[@]}"` va exactamente `--unshare-net --tmpfs /run --bind <dir> /run/arq-proxy` y después las máscaras cuyo destino empieza por `/run/`, cada una con todos sus argumentos (`--tmpfs <dir>` o `--ro-bind <origen> <destino>`).
- **4. Arranque dentro del sandbox:** la ruta de `socat` se canonicaliza fuera con `realpath -e` y tiene que ser absoluta, archivo regular y ejecutable. Entra al guion como argumento posicional `"$1"`; el texto del guion es constante.
- **7. Límites:**
  - El cupo de 64 se reserva sin ningún `await` entre la comprobación y el incremento, y se libera en un `finally` que cubre también el 502.
  - Los 300 s de inactividad son del túnel completo: una sola marca de actividad compartida por los dos sentidos.
- **8. Bitácora:**
  - Una línea física por pedido.
  - La autoridad se escribe saneada: todo carácter fuera de `!`..`~`, y también `\`, pasa a `\xNN`; se recorta a 255 caracteres.
  - Una línea de pedido con caracteres de control (`< 0x20` o `0x7f`) recibe `400` y se registra `denegado:formato`.
  - Si `ARQ_CONSTRUCTOR_RED_LOG` está definida y no se puede abrir, el proxy sale 1 antes de crear el socket, y `aislar-constructor.sh` sale 1 sin correr el comando.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son seis correcciones puntuales en un proxy de una función y en un script de shell; no hay comportamiento intercambiable ni jerarquía que un patrón ordene.

## Tarea 1: `proxy-constructor.py` y su regla de destino — CUMPLIDA, NO TOCAR

Hecha en `0c41d46`. Criterio de aceptación (sin cambios): los tres tests `proxy: la regla de destino…`, `proxy: solo el puerto 443 exacto…` y `proxy: las direcciones del propio host…` (`BATS:354-393`) pasan. No se modifican ni se borran.

## Tarea 2: modo `ARQ_CONSTRUCTOR_RED=filtrada` — CUMPLIDA, NO TOCAR

Hecha en `0c41d46`, `31e043f`, `a5c3a56` y `f67f402`. Criterio de aceptación (sin cambios): los doce tests `red filtrada: …`, `red: valores inválidos…` y `red completa explícita…` (`BATS:409-515`) pasan. No se modifican ni se borran. Las tareas 7 y 9 cambian código de esta zona; esos doce tests tienen que seguir en verde.

## Tarea 3: documentación — CUMPLIDA, NO TOCAR

Hecha en `e9bdf31`. Comprobación: `grep -q 'ARQ_CONSTRUCTOR_RED' skills/minimax-con-arquitecto-claude/SKILL.md && grep -q 'filtrada' skills/minimax-con-arquitecto-claude/SKILL.md` sale 0.

## Tarea 4: el cupo de 64 túneles se reserva antes de cualquier `await` (ítem 1)

Archivos: `PY`, `BATS`.

**Paso 1 — test (pegar al final de `BATS`):**

```bash
# ------------------------------------------------------------------ revisión 2 (S0b)

@test "proxy: el túnel 65 recibe 503 aunque los 64 anteriores sigan conectando" {
  _corto
  run python3 - "$SCRIPTS/proxy-constructor.py" "$TMPDIR" <<'PY'
import asyncio, importlib.util, os, sys

spec = importlib.util.spec_from_file_location("proxy_constructor", sys.argv[1])
mod = importlib.util.module_from_spec(spec)
spec.loader.exec_module(mod)

async def main():
    soltar = asyncio.Event()

    async def conexion_lenta(*_a, **_k):
        await soltar.wait()
        raise OSError("sin destino")

    mod.asyncio.open_connection = conexion_lenta
    ruta = os.path.join(sys.argv[2], "c.sock")
    proxy = mod.Proxy(ruta, os.getppid())
    servidor = asyncio.create_task(proxy.servir())
    for _ in range(100):
        if os.path.exists(ruta):
            break
        await asyncio.sleep(0.05)
    pedido = b"CONNECT 1.1.1.1:443 HTTP/1.1\r\n\r\n"
    clientes = []
    for _ in range(mod.LIMITE_TUNELES):
        lector, escritor = await asyncio.open_unix_connection(ruta)
        escritor.write(pedido)
        await escritor.drain()
        clientes.append((lector, escritor))
    for _ in range(100):
        if proxy.tuneles == mod.LIMITE_TUNELES:
            break
        await asyncio.sleep(0.05)
    print("reservados", proxy.tuneles)
    lector, escritor = await asyncio.open_unix_connection(ruta)
    escritor.write(pedido)
    await escritor.drain()
    linea = await asyncio.wait_for(lector.readline(), 5)
    print("extra", linea.decode().split()[1])
    soltar.set()
    for lector, _escritor in clientes:
        linea = await asyncio.wait_for(lector.readline(), 5)
        assert b" 502 " in linea, linea
    for _ in range(100):
        if proxy.tuneles == 0:
            break
        await asyncio.sleep(0.05)
    print("liberados", proxy.tuneles)
    proxy._terminar()
    await asyncio.wait_for(servidor, 5)

asyncio.run(main())
PY
  [ "$status" -eq 0 ]
  [[ "$output" == *"reservados 64"* ]]
  [[ "$output" == *"extra 503"* ]]
  [[ "$output" == *"liberados 0"* ]]
}
```

**Paso 2 — cambio en `PY`, método `_pedido`.** Reemplaza este bloque (hoy `PY:426-430`):

```python
        if self.tuneles >= LIMITE_TUNELES:
            await self.responder(escritor, 503, "Service Unavailable")
            return

        await self._tunel(lector, escritor, destino)
```

por:

```python
        if self.tuneles >= LIMITE_TUNELES:
            await self.responder(escritor, 503, "Service Unavailable")
            return

        # El cupo se reserva ACÁ, sin ningún await entre la comprobación y el incremento,
        # y se libera siempre (también si la conexión al destino falla con 502).
        self.tuneles += 1
        try:
            await self._tunel(lector, escritor, destino)
        finally:
            self.tuneles -= 1
```

**Paso 3 — cambio en `PY`, método `_tunel`.** Borra la línea `self.tuneles += 1` (hoy `PY:442`) y la línea `self.tuneles -= 1` (hoy `PY:451`). El `try:` y el `finally:` de `_tunel` se quedan; el `finally` conserva el cierre de `escritor_destino`.

**Verificación:**

- `bats -f 'el túnel 65' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, última línea `1 test, 0 failures`.
- `grep -c 'self.tuneles += 1' skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py` → `1`.

**Aceptación:** el test pasa; `self.tuneles += 1` aparece una sola vez y está en `_pedido`, sin `await` entre el `if` y el incremento.

**Commit:** `git commit --only -- skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats -m "fix(s0b): el cupo de túneles se reserva antes de conectar"`

## Tarea 5: la inactividad de 300 s es del túnel entero (ítem 2)

Archivos: `PY`, `BATS`.

**Paso 1 — test (pegar al final de `BATS`):**

```bash
@test "proxy: el tráfico en un solo sentido mantiene el túnel y el silencio total lo cierra" {
  _corto
  run python3 - "$SCRIPTS/proxy-constructor.py" "$TMPDIR" <<'PY'
import asyncio, importlib.util, os, sys

spec = importlib.util.spec_from_file_location("proxy_constructor", sys.argv[1])
mod = importlib.util.module_from_spec(spec)
spec.loader.exec_module(mod)
mod.TIEMPO_INACTIVO = 1

async def main():
    async def destino(_lector, escritor):
        for _ in range(8):                 # 2,4 s de bajada, sin nada de subida
            escritor.write(b"x")
            await escritor.drain()
            await asyncio.sleep(0.3)
        await asyncio.sleep(10)            # después calla, con la conexión abierta

    falso = await asyncio.start_server(destino, "127.0.0.1", 0)
    puerto = falso.sockets[0].getsockname()[1]
    conectar = asyncio.open_connection

    async def al_falso(*_a, **_k):
        return await conectar("127.0.0.1", puerto)

    mod.asyncio.open_connection = al_falso
    ruta = os.path.join(sys.argv[2], "i.sock")
    proxy = mod.Proxy(ruta, os.getppid())
    servidor = asyncio.create_task(proxy.servir())
    for _ in range(100):
        if os.path.exists(ruta):
            break
        await asyncio.sleep(0.05)
    lector, escritor = await asyncio.open_unix_connection(ruta)
    escritor.write(b"CONNECT 1.1.1.1:443 HTTP/1.1\r\n\r\n")
    await escritor.drain()
    cabecera = await asyncio.wait_for(lector.readuntil(b"\r\n\r\n"), 5)
    assert b" 200 " in cabecera, cabecera
    datos = await asyncio.wait_for(lector.readexactly(8), 6)
    print("recibidos", len(datos))
    fin = await asyncio.wait_for(lector.read(1), 4)
    print("cerrado" if fin == b"" else "abierto")
    proxy._terminar()
    await asyncio.wait_for(servidor, 5)
    falso.close()

asyncio.run(main())
PY
  [ "$status" -eq 0 ]
  [[ "$output" == *"recibidos 8"* ]]
  [[ "$output" == *"cerrado"* ]]
}
```

**Paso 2 — cambio en `PY`.** Reemplaza los métodos `_tunel` y `_copiar` enteros (desde `async def _tunel` hasta el final de `_copiar`, hoy `PY:432-476`, ya sin los contadores que quitó la tarea 4) por exactamente esto:

```python
    async def _tunel(self, lector, escritor, destino) -> None:
        """Abre el túnel hacia el destino (la dirección ya está validada) y copia.

        El cupo lo reserva y lo libera _pedido. La inactividad es del túnel ENTERO: los
        dos sentidos comparten una marca de actividad y un vigilante cierra todo cuando
        pasan TIEMPO_INACTIVO segundos sin tráfico en ninguno de los dos."""
        try:
            lector_destino, escritor_destino = await asyncio.wait_for(
                asyncio.open_connection(str(destino), 443), TIEMPO_CONEXION
            )
        except (OSError, asyncio.TimeoutError):
            await self.responder(escritor, 502, "Bad Gateway")
            return

        tareas = []
        try:
            escritor.write(b"HTTP/1.1 200 Connection established\r\n\r\n")
            await escritor.drain()
            actividad = [asyncio.get_running_loop().time()]
            vigilante = asyncio.ensure_future(self._vigilar_inactividad(actividad))
            copias = {
                asyncio.ensure_future(self._copiar(lector, escritor_destino, actividad)),
                asyncio.ensure_future(self._copiar(lector_destino, escritor, actividad)),
            }
            tareas = [vigilante, *copias]
            pendientes = set(copias)
            while pendientes and not vigilante.done():
                _hechas, pendientes = await asyncio.wait(
                    pendientes | {vigilante}, return_when=asyncio.FIRST_COMPLETED
                )
                pendientes.discard(vigilante)
        finally:
            for tarea in tareas:
                tarea.cancel()
            if tareas:
                await asyncio.gather(*tareas, return_exceptions=True)
            try:
                escritor_destino.close()
            except (ConnectionError, OSError):
                pass

    @staticmethod
    async def _vigilar_inactividad(actividad: list) -> None:
        """Termina cuando pasan TIEMPO_INACTIVO segundos desde la última actividad."""
        bucle = asyncio.get_running_loop()
        while True:
            resta = actividad[0] + TIEMPO_INACTIVO - bucle.time()
            if resta <= 0:
                return
            await asyncio.sleep(resta)

    @staticmethod
    async def _copiar(lector, escritor, actividad: list) -> None:
        """Copia un sentido del túnel y anota la actividad en la marca compartida."""
        bucle = asyncio.get_running_loop()
        try:
            while True:
                datos = await lector.read(65536)
                if not datos:
                    break
                actividad[0] = bucle.time()
                escritor.write(datos)
                await escritor.drain()
        except (ConnectionError, OSError):
            pass
        finally:
            try:
                escritor.close()
            except (ConnectionError, OSError):
                pass
```

No cambies el valor de `TIEMPO_INACTIVO = 300` (`PY:48`). El test lo baja a 1 asignando el global del módulo; por eso `_vigilar_inactividad` lo lee en cada vuelta y no lo recibe como valor por omisión de un parámetro.

**Verificación:**

- `bats -f 'un solo sentido' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, `1 test, 0 failures`.
- `grep -c 'wait_for(lector.read' skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py` → `0`.
- `bats -f 'el túnel 65' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0 (la tarea 4 sigue en verde).

**Aceptación:** el test pasa; no queda ningún timeout por sentido; `TIEMPO_INACTIVO` sigue en 300.

**Commit:** mismas dos rutas, `-m "fix(s0b): la inactividad se mide sobre el túnel entero, no por sentido"`

## Tarea 6: la bitácora no se puede falsificar (ítem 3)

Archivos: `PY`, `BATS`.

**Paso 1 — test (pegar al final de `BATS`):**

```bash
@test "red filtrada: un objetivo con salto de línea deja una sola línea en la bitácora" {
  _corto
  export ARQ_CONSTRUCTOR_RED_LOG="$BATS_TEST_TMPDIR/red.log"
  ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- bash -c \
    'exec 3<>/dev/tcp/127.0.0.1/3128; printf "CONNECT x\n1999-01-01T00:00:00+00:00\t1.1.1.1:443\tpermitido HTTP/1.1\r\n\r\n" >&3; head -1 <&3'
  [[ "$output" == *" 400"* ]]
  [ "$(wc -l < "$ARQ_CONSTRUCTOR_RED_LOG")" -eq 1 ]
  grep -q 'denegado:formato$' "$ARQ_CONSTRUCTOR_RED_LOG"
  grep -q 'x\\x0a1999' "$ARQ_CONSTRUCTOR_RED_LOG"
  run grep -c '^1999-01-01' "$ARQ_CONSTRUCTOR_RED_LOG"
  [ "$output" = 0 ]
}
```

**Paso 2 — cambio en `PY`, constante.** Debajo de la línea `TOPE_RUTA_SOCKET = 100 …` (hoy `PY:49`) agrega:

```python
LIMITE_AUTORIDAD_BITACORA = 255  # caracteres de la autoridad que se escriben en la bitácora
```

**Paso 3 — cambio en `PY`, función nueva.** Justo antes de `class Proxy:` (hoy `PY:328`) agrega:

```python
def sanear_para_bitacora(texto: str) -> str:
    """La autoridad tal como se escribe: recortada y sin nada que parta la línea.

    Todo carácter fuera del ASCII imprimible sin espacio («!» a «~»), y la barra
    invertida, se escribe como \\xNN: una autoridad nunca agrega una línea ni un campo."""
    return "".join(
        c if "!" <= c <= "~" and c != "\\" else f"\\x{ord(c):02x}"
        for c in texto[:LIMITE_AUTORIDAD_BITACORA]
    )
```

**Paso 4 — cambio en `PY`, método `registrar`.** Reemplaza la línea (hoy `PY:344`):

```python
            self.bitacora.write(f"{marca} {autoridad} {veredicto}\n")
```

por:

```python
            self.bitacora.write(f"{marca} {sanear_para_bitacora(autoridad)} {veredicto}\n")
```

**Paso 5 — cambio en `PY`, método `_pedido`.** Reemplaza estas dos líneas (hoy `PY:411-412`):

```python
        linea = datos.split(b"\r\n", 1)[0].decode("latin-1")
        partes = linea.split(" ")
```

por:

```python
        linea = datos.split(b"\r\n", 1)[0].decode("latin-1")
        partes = linea.split(" ")
        if any(ord(c) < 0x20 or ord(c) == 0x7F for c in linea):
            # Un control en la línea de pedido (LF o CR sueltos, tabuladores…) es un pedido
            # malformado: 400, y una sola línea en la bitácora con el objetivo escapado.
            self.registrar(partes[1] if len(partes) > 1 else "", "denegado:formato")
            await self.responder(escritor, 400, "Bad Request")
            return
```

Este `if` queda antes del `if len(partes) < 2 or partes[0] != "CONNECT":`.

**Verificación:**

- `bats -f 'salto de línea' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, `1 test, 0 failures`.
- `bats -f 'nunca cabeceras' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0 (el test anterior de la bitácora no se rompe).

**Aceptación:** el test pasa; `registrar` siempre pasa la autoridad por `sanear_para_bitacora`.

**Commit:** mismas dos rutas, `-m "fix(s0b): la bitácora escapa la autoridad y rechaza controles en el pedido"`

## Tarea 7: `socat` canonicalizado y pasado como argumento, no dentro del guion (ítem 4)

Archivos: `SH`, `BATS`.

**Paso 1 — tests (pegar al final de `BATS`):**

```bash
@test "red filtrada: ARQ_SOCAT relativa se resuelve a una ruta absoluta" {
  _corto
  cd "$BATS_TEST_TMPDIR"
  ln -s "$(command -v socat)" mi-socat
  ARQ_SOCAT=./mi-socat ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- bash -c 'echo corrio'
  [ "$status" -eq 0 ]; [[ "$output" == *corrio* ]]
}

@test "red filtrada: una ruta de socat con espacios y metacaracteres no inyecta comandos" {
  _corto
  d="$HOME/publico/a b;touch INYECTADO;x"
  mkdir -p "$d"
  cp "$(command -v socat)" "$d/socat"
  ARQ_SOCAT="$d/socat" ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- bash -c 'echo corrio'
  [ "$status" -eq 0 ]; [[ "$output" == *corrio* ]]
  [ ! -e "$R/INYECTADO" ]
}
```

En los dos, `corrio` solo aparece si el reenvío de `socat` arrancó dentro del sandbox: el guion no ejecuta el comando si el puerto 3128 no responde.

**Paso 2 — cambio en `SH`, resolución de `socat`.** Reemplaza estas tres líneas (hoy `SH:442-444`):

```bash
    socat_abs="$(command -v -- "${ARQ_SOCAT:-socat}" 2>/dev/null || true)"
    [[ -n "$socat_abs" && -x "$socat_abs" ]] \
      || { _aislar_error "falta socat (${ARQ_SOCAT:-socat}): el modo filtrado no se puede armar"; return 1; }
```

por:

```bash
    socat_abs="$(command -v -- "${ARQ_SOCAT:-socat}" 2>/dev/null || true)"
    # command -v devuelve una ruta relativa tal cual: se canonicaliza y se exige absoluta.
    if [[ -n "$socat_abs" ]]; then
      socat_abs="$(realpath -e -- "$socat_abs" 2>/dev/null || true)"
    fi
    [[ "$socat_abs" == /* && -f "$socat_abs" && -x "$socat_abs" ]] \
      || { _aislar_error "falta socat (${ARQ_SOCAT:-socat}): el modo filtrado no se puede armar"; return 1; }
```

**Paso 3 — cambio en `SH`, el guion.** Reemplaza el bloque que va desde el comentario `# El guion del sandbox:` hasta la línea `guion="${guion//%SOCAT%/$socat_abs}"` inclusive (hoy `SH:470-476`) por:

```bash
    # El guion del sandbox: socat reenvía 127.0.0.1:3128 al socket del proxy y, cuando el
    # reenvío está listo, exec del comando (así el código de salida es el del comando).
    # El texto es CONSTANTE y va entre comillas simples: lo expande el bash de adentro. La
    # ruta de socat entra como argumento posicional ($1), nunca dentro del texto: un nombre
    # con espacios o metacaracteres no puede romper el arranque ni inyectar comandos.
    # shellcheck disable=SC2016
    local guion='"$1" TCP-LISTEN:3128,bind=127.0.0.1,reuseaddr,fork UNIX-CONNECT:/run/arq-proxy/p.sock & for _ in $(seq 50); do (exec 3<>/dev/tcp/127.0.0.1/3128) 2>/dev/null && break; sleep 0.1; done; (exec 3<>/dev/tcp/127.0.0.1/3128) 2>/dev/null || { echo "aislar-constructor: el reenvío al proxy no arrancó" >&2; exit 1; }; shift; exec "$@"'
```

**Paso 4 — cambio en `SH`, la invocación.** En la llamada a bwrap del modo filtrado, reemplaza la línea (hoy `SH:508`):

```bash
        env -i "${ent[@]}" bash -c "$guion" _ "$@"
```

por:

```bash
        env -i "${ent[@]}" bash -c "$guion" _ "$socat_abs" "$@"
```

**Verificación:**

- `bats -f 'ARQ_SOCAT relativa' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, `1 test, 0 failures`.
- `bats -f 'metacaracteres' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, `1 test, 0 failures`.
- `grep -c '%SOCAT%' skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh` → `0`.
- `bats -f 'red filtrada' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0 (incluye `sin socat falla cerrado` y `el proxy muere … exit 7`).
- `shellcheck skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh` → salida 0, sin texto.

**Aceptación:** los dos tests pasan; la cadena `%SOCAT%` no existe en `SH`; `socat_abs` solo aparece en su resolución y como argumento posicional de `bash -c`.

**Commit:** `git commit --only -- skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats -m "fix(s0b): socat se canonicaliza y entra al guion como argumento"`

## Tarea 8: una bitácora que no se puede abrir falla cerrado (ítem 5)

Archivos: `PY`, `BATS`.

**Paso 1 — test (pegar al final de `BATS`):**

```bash
@test "red filtrada: si la bitácora no se puede abrir, falla cerrado y el comando no corre" {
  _corto
  export ARQ_CONSTRUCTOR_RED_LOG="$BATS_TEST_TMPDIR/no-existe/red.log"
  # El proxy solo: sale 1 antes de crear el socket (timeout: hoy se queda sirviendo).
  run timeout 5 python3 "$SCRIPTS/proxy-constructor.py" --socket "$TMPDIR/p.sock"
  [ "$status" -eq 1 ]; [[ "$output" == *bitácora* ]]
  [ ! -e "$TMPDIR/p.sock" ]
  # Por el sandbox: salida 1 y el comando no corre.
  ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- bash -c 'echo corrio'
  [ "$status" -eq 1 ]; [[ "$output" != *corrio* ]]
  # Control positivo: con una ruta que sí se puede abrir, corre.
  export ARQ_CONSTRUCTOR_RED_LOG="$BATS_TEST_TMPDIR/red.log"
  ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- bash -c 'echo corrio'
  [ "$status" -eq 0 ]; [[ "$output" == *corrio* ]]
}
```

**Paso 2 — cambio en `PY`, función `abrir_bitacora`.** Reemplázala entera (hoy `PY:315-323`) por:

```python
def abrir_bitacora(ruta: str):
    """La bitácora del proxy: el archivo si ARQ_CONSTRUCTOR_RED_LOG está, si no stderr.
    Nunca cabeceras ni contenido: solo la autoridad pedida y el veredicto.

    Si la ruta está definida y no se puede abrir, lanza OSError: perder la traza en
    silencio no es aceptable (main sale 1 antes de crear el socket)."""
    if ruta:
        return open(ruta, "a", buffering=1, encoding="utf-8")
    return sys.stderr
```

**Paso 3 — cambio en `PY`, función `main`.** Reemplaza la línea (hoy `PY:568`):

```python
    proxy = Proxy(argumentos.socket, padre_inicial)
```

por:

```python
    try:
        proxy = Proxy(argumentos.socket, padre_inicial)
    except OSError as error:
        print(
            f"proxy-constructor: no se pudo abrir la bitácora de ARQ_CONSTRUCTOR_RED_LOG: {error.strerror}",
            file=sys.stderr,
        )
        return 1
```

No hay que tocar `SH`: su bucle de espera (`SH:496-504`) ya sale 1 si el proxy muere sin crear el socket.

**Verificación:**

- `bats -f 'la bitácora no se puede abrir' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, `1 test, 0 failures`.
- `python3 -m py_compile skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py` → salida 0.

**Aceptación:** el test pasa; `abrir_bitacora` no tiene ningún `except`.

**Commit:** rutas `PY` y `BATS`, `-m "fix(s0b): una bitácora que no abre detiene el proxy en vez de perder la traza"`

## Tarea 9: las máscaras bajo `/run` van completas y después del bind del proxy (ítem 6)

Archivos: `SH`, `BATS`.

**Paso 1 — test (pegar al final de `BATS`):**

```bash
@test "red filtrada: una máscara bajo /run va completa y después del bind del proxy" {
  _corto
  # Un archivo real y con contenido del /run del host (fuera de lo que ya se tapa).
  f=""
  for x in /run/systemd/resolve/resolv.conf /run/systemd/resolve/stub-resolv.conf /run/utmp /run/motd.dynamic; do
    if [ -f "$x" ] && [ -r "$x" ] && [ -s "$x" ]; then f=$x; break; fi
  done
  if [ -z "$f" ]; then
    f=$(find /run -maxdepth 3 -type f -readable -size +0 -not -path '/run/user/*' -not -path '/run/dbus/*' 2>/dev/null | head -1)
  fi
  [ -n "$f" ]
  # Control positivo: con red completa y las máscaras de siempre, el archivo tiene contenido.
  run ejecutar_constructor_aislado "$R" -- bash -c "[ -s '$f' ] && echo con-contenido || echo sin-contenido"
  [[ "$output" == *con-contenido* ]]
  # Se fuerza una máscara de archivo bajo /run (las reales solo cuelgan de HOME y del repo).
  _mascaras_secretos() { MASCARAS=(--ro-bind /dev/null "$f"); }
  ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- \
    bash -c "echo corrio; [ -e '$f' ] && echo existe; [ -s '$f' ] && echo con-contenido; true"
  [ "$status" -eq 0 ]
  [[ "$output" == *corrio* ]]            # el comando corrió: bwrap recibió argumentos alineados
  [[ "$output" == *existe* ]]            # la máscara se volvió a poner encima del tmpfs de /run
  [[ "$output" != *con-contenido* ]]     # y su contenido no se lee
  # Orden: la máscara va DESPUÉS de --bind <dir> /run/arq-proxy.
  export ARGS_BWRAP="$BATS_TEST_TMPDIR/args"
  printf '%s\n' '#!/usr/bin/env bash' 'printf "%s\n" "$@" > "$ARGS_BWRAP"' > "$BATS_TEST_TMPDIR/bwrap-args"
  chmod +x "$BATS_TEST_TMPDIR/bwrap-args"
  ARQ_BWRAP="$BATS_TEST_TMPDIR/bwrap-args" ARQ_CONSTRUCTOR_RED=filtrada run ejecutar_constructor_aislado "$R" -- true
  [ "$status" -eq 0 ]
  n_proxy=$(grep -n -x -F '/run/arq-proxy' "$ARGS_BWRAP" | tail -1 | cut -d: -f1)
  n_masc=$(grep -n -x -F "$f" "$ARGS_BWRAP" | tail -1 | cut -d: -f1)
  [ -n "$n_proxy" ]; [ -n "$n_masc" ]
  [ "$n_masc" -gt "$n_proxy" ]
  [ "$(sed -n "$((n_masc - 2))p" "$ARGS_BWRAP")" = --ro-bind ]
  [ "$(sed -n "$((n_masc - 1))p" "$ARGS_BWRAP")" = /dev/null ]
}
```

Si ninguno de los candidatos existe y el `find` no devuelve nada, agrega a la lista otro archivo real de `/run` con contenido. No conviertas el test en `skip`.

**Paso 2 — cambio en `SH`, el bucle de `mascaras_run`.** Reemplaza el bucle `for (( j = 0; …` completo, hasta su `done` (hoy `SH:463-468`), por:

```bash
    for (( j = 0; j < ${#MASCARAS[@]}; j++ )); do
      case "${MASCARAS[j]}" in
        --tmpfs)
          # --tmpfs <dir>: dos argumentos.
          if [[ "${MASCARAS[j+1]}" == /run/* ]]; then
            mascaras_run+=(--tmpfs "${MASCARAS[j+1]}")
          fi
          j=$(( j + 1 )) ;;
        --ro-bind)
          # --ro-bind <origen> <destino>: TRES argumentos (sin el origen bwrap se desalinea).
          if [[ "${MASCARAS[j+2]}" == /run/* ]]; then
            mascaras_run+=(--ro-bind "${MASCARAS[j+1]}" "${MASCARAS[j+2]}")
          fi
          j=$(( j + 2 )) ;;
      esac
    done
```

**Paso 3 — cambio en `SH`, el orden en la llamada a bwrap.** Reemplaza estas dos líneas (hoy `SH:505-506`):

```bash
      "$bwrap" "${mont[@]}" --unshare-net --tmpfs /run \
        ${mascaras_run[@]+"${mascaras_run[@]}"} --bind "$dir" /run/arq-proxy \
```

por:

```bash
      "$bwrap" "${mont[@]}" --unshare-net --tmpfs /run --bind "$dir" /run/arq-proxy \
        ${mascaras_run[@]+"${mascaras_run[@]}"} \
```

Las líneas siguientes (`--chdir "$repo_real" -- \` y `env -i … bash -c "$guion" _ "$socat_abs" "$@"`) quedan como las dejó la tarea 7.

**Paso 4 — comentario.** En el comentario de dos líneas que está encima de `local -a mascaras_run=()` (hoy `SH:459-460`), agrega una tercera línea: `# Van al FINAL, después del bind del proxy: ningún montaje posterior las deshace.`

**Verificación:**

- `bats -f 'una máscara bajo /run' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0, `1 test, 0 failures`.
- `bats -f 'los sockets unix del /run' skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → salida 0.
- `shellcheck skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh` → salida 0, sin texto.

**Aceptación:** el test pasa; en `SH` la rama `--ro-bind` agrega tres elementos; `--bind "$dir" /run/arq-proxy` está en la misma línea que `--tmpfs /run` y antes de `mascaras_run`.

**Commit:** rutas `SH` y `BATS`, `-m "fix(s0b): las máscaras bajo /run van completas y después del bind del proxy"`

## Verificación final

Cada comando va con `bash $S/verificar.sh s0b-red-filtrada final '<comando>'`:

- `bats --count skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` → `46` (39 que había más 7 nuevos).
- `bats skills/minimax-con-arquitecto-claude/tests/` → salida 0.
- `bats --formatter tap skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats | grep -c '# skip' | grep -qx 0` → salida 0.
- `shellcheck skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh` → salida 0.
- `python3 -m py_compile skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py` → salida 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.

## Cambios al plan

- Ningún criterio de aceptación de las tareas 1, 2 y 3 cambió; sus tests siguen tal cual.
- Se agregan las tareas 4 a 9, una por cada ítem `[REPETIDO]` de la revisión 2. Antes esos ítems no tenían tarea propia ni test en el plan; ahora cada una trae fragmento exacto, test completo y comando de comprobación.
- Los puntos 3, 4, 7 y 8 del diseño quedan aclarados. No son criterios nuevos: son la lectura del plan v2 que hizo la revisión.
- El test del timeout (tarea 5) baja `TIEMPO_INACTIVO` asignando el global del módulo desde el propio test. No se agrega ninguna variable de entorno de prueba al proxy.
- El test de la tarea 9 redefine `_mascaras_secretos` dentro del test en vez de usar `ARQ_API_KEY_FILE`, como sugería la revisión. Esa variable no entra en `MASCARAS` (`SH:287-290` la tapa aparte), así que no ejercitaría el código defectuoso.

## Archivos permitidos

- `skills/minimax-con-arquitecto-claude/scripts/aislar-constructor.sh`
- `skills/minimax-con-arquitecto-claude/scripts/proxy-constructor.py`
- `skills/minimax-con-arquitecto-claude/tests/aislar-constructor.bats` (solo agregar los 7 tests al final)

## Fuera de alcance

- Modificar o borrar cualquiera de los 39 tests existentes, `tests/aislar.bash`, `proveedores.sh` o `SKILL.md`. Documentar en `SKILL.md` que la bitácora falla cerrado queda para otra ronda.
- Cambiar la regla `decidir`, los valores de los límites (64, 300 s, 15 s, 8 KiB) o el formato de la bitácora más allá del escapado de la autoridad.
- Encender `filtrada` por omisión o en `minimax-construye.sh`: lo enciende el runner de Studio (S2).
- Lista blanca de hosts, usuario aparte (`hefesto-runner`) y reglas nftables.
- La skill viva en `~/.config-claude` y `~/.claude/skills`: no se tocan (el merge lo decide César).
- Push, PR o merge.

PLAN_LISTO
