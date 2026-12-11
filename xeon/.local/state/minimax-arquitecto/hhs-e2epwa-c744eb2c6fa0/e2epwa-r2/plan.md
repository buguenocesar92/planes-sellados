# Plan e2epwa-r2: entregar las pruebas de la vista en vivo que quedaron sin commitear

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) en `~/Dev/worktrees/hhs-e2epwa`, rama `feature/e2epwa`, HEAD `f4fc3b7` (Tarea 1 del plan
`e2epwa`, ya commiteada: arnés `e2e/harness/serve.py`, `e2e/playwright.config.mjs`, `e2e/package.json`).

- `git status --short` → ` M e2e/README.md`, ` M e2e/harness/serve.py`, `?? e2e/tests/` (contiene
  `e2e/tests/live.spec.mjs` y `e2e/tests/vista-live.mjs`, escritos por el constructor del plan `e2epwa` el 23-nov a
  las 19:54-19:55, después del rojo de la Tarea 2). La ronda anterior se cortó sin verde, sin commit y sin revisión
  (`construccion-1.log` vacío; `.superpowers/minimax/e2epwa/verificacion.txt` termina en
  `### VERIFICAR fin tarea=2 rojo=1 exit=1` con «Cannot find module .../e2e/tests/vista-live.mjs»). No hay
  `revision-*.md`, así que no hay objeciones previas de revisión.
- El trabajo sin commitear es válido y se conserva tal cual:
  - `e2e/harness/serve.py:215-218` (diff de 5 líneas en `Go2rtcFalso._escuchar`, `serve.py:208-221`): cuenta solo
    las muestras PCM de la trama (`trama.samples * trama.layout.nb_channels * trama.format.bytes`) en vez de
    `b"".join(bytes(plano) for plano in trama.planes)` (versión de `f4fc3b7`), porque el decodificador Opus reserva
    el búfer del plano para la trama más larga posible. Hoy ningún test lo distingue: lo cubre el test nuevo de la
    Tarea 1 (`e2e/harness/test_serve.py`).
  - `e2e/tests/live.spec.mjs`: las 5 pruebas del plan `e2epwa`.
  - `e2e/tests/vista-live.mjs`: la vista de las pruebas (cliente del control del arnés, `RTCPeerConnection`
    envuelta para `getStats()`, registro de violaciones de CSP).
  - `e2e/README.md:58-105`: describe las pruebas y el «Defecto encontrado 1». El arquitecto actualizó hoy la última
    viñeta (antes «Decisión pendiente (arquitecto)»; ahora «Siguiente paso: … carril `micsilencio` … decide César»).
- Hashes de hoy (`git hash-object`), que la entrega debe conservar byte a byte (también en
  `.superpowers/minimax/e2epwa-r2/hashes.txt`, uno por línea, en este orden):
  - `e2e/tests/live.spec.mjs` → `48875ed6c1e1b3f1a49f2a352576598897e1e0e8`
  - `e2e/tests/vista-live.mjs` → `68b9bee2b22e08c82e19f237b5d2093ce7456190`
  - `e2e/harness/serve.py` → `1a6cb0fd4c4e9ac7945c6d83cbcf6ba2c7402c67`
  - `e2e/README.md` → `437847b22b912419c82e505898027e2dd6a23eab`
- Corrida de solo lectura del arquitecto hoy, en `e2e/`: `npx playwright test --reporter=line` → `5 passed (24.8s)`.
- Defecto real destapado (`web/js/mic.js`, `stopTalking()`/`applyInvariant()`: al soltar solo hace
  `track.enabled = false`, la pista sigue en el emisor y Chromium manda RTP de silencio ~1,7 kB/s). El plan `e2epwa`
  ordenaba no corregirlo en este carril sino marcarlo con `test.fail()` y anotarlo en el README: así está en
  `e2e/tests/live.spec.mjs:19-20` (`DEFECTO_SILENCIO`) y `:52-56` (el `test.fail` va **después** de todas las
  aserciones que sí se exigen: piso `owner`, audio sonoro recibido, sin sonido tras soltar).
- `e2e/playwright.config.mjs:8` cita `` (`tests/arnes.mjs`) ``, que no existe: el cliente del arnés quedó en
  `e2e/tests/vista-live.mjs`. Se corrige ese comentario (cambio de 1 línea).
- `e2e/harness/.venv` es un **directorio** ignorado (`git check-ignore -v` → `.gitignore:8:.venv/`).
- ruff sobre `serve.py` con la versión fijada de core (`services/core/pyproject.toml:20`, `ruff>=0.17,<0.18`) y la
  config de `e2e/harness/pyproject.toml` (reglas `E,F,I,UP,B,SIM,S`):
  `uv run --directory services/core --extra dev ruff check ../../e2e/harness/serve.py` → `All checks passed!`.
- El arquitecto dejó `.superpowers/minimax/e2epwa-r2/verde.sh` (exige un solo `test.fail(true, DEFECTO_SILENCIO)`,
  ningún `test.skip|fixme|only`, exit 0 y la línea `5 passed`).

### Respuesta a la crítica de opus

Ronda 1: hashes fijados; `5 passed` comprobable vía `verde.sh`; una sola forma de comando; comentario de
`playwright.config.mjs:8` corregido; ruff con versión de core; `.venv` directorio ignorado; pasos verificables;
`micsilencio` nombrado.

Ronda 2:
1. `$S` se define en el Paso 0 literal.
2. El Paso 3 exige que el diff de `playwright.config.mjs` sea exactamente 1 línea agregada y 1 quitada.
3. El Paso 6 verifica las rutas exactas del commit, el numstat del config, el asunto literal y la ausencia de
   atribución a IA.
4. Regla de `bloqueo.md` sin contradicción: se permite crear `bloqueo.md` (y `verificacion.txt` vía `verificar.sh`).
5. El arreglo de `serve.py` trae su test (`e2e/harness/test_serve.py`), con rojo contra la versión de `f4fc3b7` y
   verde contra la actual.
6. README actualizado por el arquitecto antes de sellar; hash regenerado (línea 4 de `hashes.txt`).

Ronda 3:
1. ruff: `S101` (assert en pytest) se ignora solo para `test_serve.py` con `--per-file-ignores`.
2. ruff corre en la Tarea 1 antes del commit, no solo en la final.
3. El rojo del Paso 5 exige que la salida contenga `assert 7680 == 1920` (falla del contador, no de import).

Ronda 4 (crítica de opus sobre la ronda 3, ya resuelta en este texto antes de re-sellar; comprobado el 10-dic):
1. `S101`: la crítica proponía `# noqa: S101`; el plan usa `--per-file-ignores "test_serve.py:S101"` en el ruff de
   la Tarea 1 y de la final. Comprobado con ruff 0.17.6 de core sobre una copia del `test_serve.py` literal junto al
   `pyproject.toml` del arnés: sin el flag → 2 × `S101` (exit 1); con el flag → `All checks passed!` (exit 0).
2. ruff antes del commit: ya está (Paso 5, «ruff antes del commit»), antes del Paso 7.
3. El rojo exige ahora `rc=1` de pytest **y** `assert 7680 == 1920` en la salida (comprobado: rc=1, línea
   `E       assert 7680 == 1920`; el verde contra el `serve.py` actual da `1 passed`). Todas las corridas con
   `--with` fijan `"pytest>=9.2,<10"`, como el dev de core (`services/core/pyproject.toml:18`).

Ronda 5 (comprobado el 10-dic con copias en el scratchpad, sin tocar el repo):
1. Paso 8: `sort` → `LC_ALL=C sort` (orden de bytes, `README.md` antes que `harness/`, independiente del locale).
2. Segundo test literal `test_cuenta_como_sonoras_solo_las_muestras_fuertes_de_la_trama`. Medido: contra el
   `serve.py` actual → `2 passed`; contra el de `f4fc3b7` → pytest rc=1 con `assert 7680 == 1920`; ruff 0.17.6 con
   `--per-file-ignores "test_serve.py:S101"` → `All checks passed!`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es entregar pruebas E2E ya escritas con dobles de prueba y un
  test unitario del doble; no hay tres casos ni acoplamiento probado que lo justifique.

## Reglas para el constructor

- TDD: los `--rojo` de la Tarea 1 van antes que sus verdes. Toda verificación va por `bash $S/verificar.sh e2epwa-r2
  <1|final> [--rojo] '<cmd>'`, que corre en la raíz del repo.
- **No se edita** `e2e/tests/*.mjs`, `e2e/harness/serve.py`, `e2e/README.md` ni `.superpowers/minimax/e2epwa-r2/*`,
  salvo crear `.superpowers/minimax/e2epwa-r2/bloqueo.md` (y `verificacion.txt`, que solo escribe `verificar.sh`).
  Los únicos cambios de contenido permitidos son: el reemplazo exacto del Paso 2 y crear `e2e/harness/test_serve.py`
  con el contenido literal del Paso 4. Si cualquier verificación falla, **no se edita nada más**: escribir
  `bloqueo.md` con la salida literal y parar.
- Prohibido tocar `web/`, `services/`, `.github/`, `deploy/`, `.gitignore`.
- Commit con `git -c core.fsmonitor=false add -- <rutas exactas>` (nunca `-A`) y
  `git -c core.fsmonitor=false commit --only -- <rutas>`; mensaje literal en español, sin `Co-Authored-By` ni
  atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`.
- Prohibido: Docker/podman, editar `verificacion.txt` a mano, `git stash`, `git reset --hard`, push, subir o exportar
  `CARGA_MAX*`, borrar `.venv`.
- Si un test es contradictorio con el plan, parar y reportar en `bloqueo.md`.

## Tarea 1: versionar las pruebas de la vista en vivo y probar el contador de audio del arnés

**Pasos**
0. `export S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"` (en la misma shell de todos los pasos).
1. Registrar el rojo de la entrega (las pruebas E2E no están versionadas).
2. En `e2e/playwright.config.mjs`, línea 8, reemplazar exactamente `` (`tests/arnes.mjs`) `` por
   `` (`tests/vista-live.mjs`) ``. Nada más en ese archivo.
3. Registrar los hashes de los cuatro archivos que se entregan sin cambios y el diff de 1 línea del config.
4. Crear `e2e/harness/test_serve.py` con este contenido literal:

   ```python
   """El go2rtc falso cuenta solo las muestras de la trama, no el búfer reservado del plano."""

   from __future__ import annotations

   import asyncio
   from types import SimpleNamespace

   from aiortc.mediastreams import MediaStreamError

   from serve import Go2rtcFalso


   class PistaFalsa:
       """Entrega una trama Opus decodificada con búfer sobredimensionado y luego termina."""

       def __init__(self, tramas: list[SimpleNamespace]) -> None:
           self._tramas = list(tramas)

       async def recv(self) -> SimpleNamespace:
           if not self._tramas:
               raise MediaStreamError
           return self._tramas.pop(0)


   def _trama_con_relleno() -> SimpleNamespace:
       # 960 muestras mono de 16 bits = 1920 bytes de silencio; el resto del plano (hasta 7680)
       # es basura no nula y fuerte, como el búfer que reserva el decodificador.
       usados = b"\x00\x00" * 960
       relleno = b"\xff\x7f" * ((7680 - len(usados)) // 2)
       return SimpleNamespace(
           samples=960,
           layout=SimpleNamespace(nb_channels=1),
           format=SimpleNamespace(bytes=2),
           planes=[usados + relleno],
       )


   def test_cuenta_solo_las_muestras_de_la_trama() -> None:
       falso = Go2rtcFalso(streams=frozenset({"entrada"}), usuario="u", clave="c")
       asyncio.run(falso._escuchar(PistaFalsa([_trama_con_relleno()])))
       assert falso.audio_bytes == 1920
       assert falso.audio_bytes_sonoros == 0


   def test_cuenta_como_sonoras_solo_las_muestras_fuertes_de_la_trama() -> None:
       usados = b"\xff\x7f" * 960
       trama = SimpleNamespace(
           samples=960,
           layout=SimpleNamespace(nb_channels=1),
           format=SimpleNamespace(bytes=2),
           planes=[usados + b"\x00\x00" * ((7680 - len(usados)) // 2)],
       )
       falso = Go2rtcFalso(streams=frozenset({"entrada"}), usuario="u", clave="c")
       asyncio.run(falso._escuchar(PistaFalsa([trama])))
       assert falso.audio_bytes == 1920
       assert falso.audio_bytes_sonoros == 1920
   ```
5. Registrar el rojo del test contra el `serve.py` de `f4fc3b7` y el verde contra el actual.
6. Correr la suite E2E en verde con `verde.sh`.
7. Commitear las seis rutas con el mensaje literal.
8. Registrar el verde de la entrega (rutas, hashes, diff del config, mensaje, árbol `e2e/` limpio).

**Tests de aceptación**
- `test_cuenta_solo_las_muestras_de_la_trama` (`e2e/harness/test_serve.py`): entrada, una trama con `samples=960`,
  1 canal, 2 bytes por muestra y un plano de 7680 bytes (1920 de silencio + 5760 de `0x7fff`); aserciones exactas
  `audio_bytes == 1920` y `audio_bytes_sonoros == 0`. **Rojo** con el `serve.py` de `f4fc3b7` (contaría 7680 y
  sonoros 7680); **verde** con el actual.
- `test_cuenta_como_sonoras_solo_las_muestras_fuertes_de_la_trama` (`e2e/harness/test_serve.py`): entrada, una trama
  con `samples=960`, 1 canal, 2 bytes y un plano de 7680 bytes (1920 de `0x7fff` + 5760 de ceros); aserciones exactas
  `audio_bytes == 1920` y `audio_bytes_sonoros == 1920` (fija la suma de sonoras: falla si se borran
  `serve.py:220-221` o se rompe `_pico`). **Rojo** con el `serve.py` de `f4fc3b7` (7680); **verde** con el actual.
- `abre la cámara con el enlace de Telegram`: 303 a `/live/entrada` sin token, cookies `Secure` de sesión y CSRF,
  `<video>` con cuadros, sin violaciones de CSP ni errores de consola. Regresión: verde hoy.
- `mantener para hablar transmite solo mientras se presiona`: piso `{holder:'owner', camera:'entrada'}`, sube
  `audio_bytes_audible` mientras se presiona, no sube tras soltar 1,5 s, piso sigue `owner`; la aserción
  `bytesSent` estable es `test.fail` por `DEFECTO_SILENCIO`. Regresión: verde hoy.
- `devolver al Bot cede el piso y arranca al agente`: piso `bot` y `sentinel/agent/control` con `action=start`.
- `colgar suelta el piso y cierra la conexión`: piso `idle`, `RTCPeerConnection` `closed`, vista «Desconectado».
- `con teclado: Tab llega al botón de hablar y Espacio sostenido transmite`: mismas aserciones que mouse.
- Entrega: `git ls-files --error-unmatch e2e/tests/live.spec.mjs e2e/tests/vista-live.mjs` → rojo hoy (exit 1),
  verde tras el commit.

**Verificación** (literal, en este orden):
- Paso 1: `bash $S/verificar.sh e2epwa-r2 1 --rojo 'git ls-files --error-unmatch e2e/tests/live.spec.mjs e2e/tests/vista-live.mjs'`
- Paso 3: `bash $S/verificar.sh e2epwa-r2 1 'git hash-object e2e/tests/live.spec.mjs e2e/tests/vista-live.mjs e2e/harness/serve.py e2e/README.md | diff - .superpowers/minimax/e2epwa-r2/hashes.txt && grep -q "tests/vista-live.mjs" e2e/playwright.config.mjs && ! grep -q "tests/arnes.mjs" e2e/playwright.config.mjs && test "$(git diff --numstat -- e2e/playwright.config.mjs | cut -f1,2)" = "$(printf "1\t1")"'`
- Paso 5, rojo (debe fallar **por la aserción del contador**, no por import o colección): `bash $S/verificar.sh e2epwa-r2 1 --rojo 'd="$(mktemp -d)" && git show f4fc3b7:e2e/harness/serve.py > "$d/serve.py" && cp e2e/harness/test_serve.py "$d/" && env -u VIRTUAL_ENV uv run --directory e2e/harness --with "pytest>=9.2,<10" pytest -q -p no:cacheprovider "$d/test_serve.py" > "$d/out.txt" 2>&1; rc=$?; cat "$d/out.txt"; ! { test "$rc" = 1 && grep -q "assert 7680 == 1920" "$d/out.txt"; }'`
  (con `--rojo`, el registro solo vale si el comando sale distinto de 0, y eso ocurre **solo** cuando pytest sale con
  1 (falló un test; 2/4 serían errores de colección o uso) **y** la salida contiene `assert 7680 == 1920`, la
  aserción del contador. Medido por el arquitecto el 10-dic: rc=1 y `E       assert 7680 == 1920`.)
- Paso 5, ruff antes del commit: `bash $S/verificar.sh e2epwa-r2 1 'env -u VIRTUAL_ENV uv run --directory services/core --extra dev ruff check --per-file-ignores "test_serve.py:S101" ../../e2e/harness/serve.py ../../e2e/harness/test_serve.py'`
- Paso 5, verde: `bash $S/verificar.sh e2epwa-r2 1 'env -u VIRTUAL_ENV uv run --directory e2e/harness --with "pytest>=9.2,<10" pytest -q -p no:cacheprovider test_serve.py'`
- Paso 6: `bash $S/verificar.sh e2epwa-r2 1 'sh .superpowers/minimax/e2epwa-r2/verde.sh'`
- Paso 8 (tras el commit): `bash $S/verificar.sh e2epwa-r2 1 'git rev-parse HEAD:e2e/tests/live.spec.mjs HEAD:e2e/tests/vista-live.mjs HEAD:e2e/harness/serve.py HEAD:e2e/README.md | diff - .superpowers/minimax/e2epwa-r2/hashes.txt && test -z "$(git status --porcelain -- e2e)" && test "$(git diff-tree --no-commit-id --name-only -r HEAD | LC_ALL=C sort | tr "\n" " ")" = "e2e/README.md e2e/harness/serve.py e2e/harness/test_serve.py e2e/playwright.config.mjs e2e/tests/live.spec.mjs e2e/tests/vista-live.mjs " && test "$(git diff --numstat HEAD~1 HEAD -- e2e/playwright.config.mjs | cut -f1,2)" = "$(printf "1\t1")" && ! git log -1 --format=%B | grep -qiE "co-authored-by|claude|generated" && git log -1 --format=%s | grep -qx "Agrega las pruebas de la vista en vivo en Chromium y corrige el contador de audio del arnés"'`

**Commit** (rutas: `e2e/tests/live.spec.mjs e2e/tests/vista-live.mjs e2e/harness/serve.py e2e/harness/test_serve.py e2e/README.md e2e/playwright.config.mjs`):
```
Agrega las pruebas de la vista en vivo en Chromium y corrige el contador de audio del arnés

Las cinco pruebas recorren el enlace de Telegram, mantener para hablar, devolver al Bot,
colgar y el teclado contra core real. El go2rtc falso contaba el búfer completo del plano
Opus en vez de las muestras de la trama; test_serve.py lo fija. El silencio que mic.js
sigue enviando al soltar queda como fallo esperado (test.fail) y se corrige en micsilencio.
```

## Tarea final

Si alguna falla, no se edita nada: `bloqueo.md` con la salida literal.

- `bash $S/verificar.sh e2epwa-r2 final 'sh .superpowers/minimax/e2epwa-r2/verde.sh'`
- `bash $S/verificar.sh e2epwa-r2 final 'env -u VIRTUAL_ENV uv run --directory e2e/harness --with "pytest>=9.2,<10" pytest -q -p no:cacheprovider test_serve.py'`
- `bash $S/verificar.sh e2epwa-r2 final 'npm --prefix web test'` (sin cambios en web/: debe seguir verde)
- `bash $S/verificar.sh e2epwa-r2 final 'env -u VIRTUAL_ENV uv run --directory services/core --extra dev pytest -q'`
- `bash $S/verificar.sh e2epwa-r2 final 'env -u VIRTUAL_ENV uv run --directory services/core --extra dev ruff check --per-file-ignores "test_serve.py:S101" ../../e2e/harness/serve.py ../../e2e/harness/test_serve.py'`
- `bash $S/verificar.sh e2epwa-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh e2epwa-r2 final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Corregir `web/js/mic.js` (desenganchar la pista al soltar con `replaceTrack(null)`, o aceptar el silencio):
  carril siguiente con slug `micsilencio`. El informe de cierre de este carril avisa a César de esa decisión.
- Agregar el E2E o `test_serve.py` al CI (`.github/workflows/`).
- Cambiar core, `web/`, sus validaciones; go2rtc real, Firefox y WebKit.

PLAN_LISTO
