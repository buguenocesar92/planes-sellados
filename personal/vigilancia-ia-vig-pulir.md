# vigilancia-ia — vig-pulir

**Fecha:** 2026-11-22 · **Rama:** `fix/pulir` (worktree `/tmp/ai-worktrees/vig-pulir`) · **Base:** `820bbb3`
**Alcance:** solo `detector/`. Plan sellado `vig-pulir`: pendientes menores del panel y ruido del primer arranque.

## Qué se cambió

1. **El primer arranque ya no avisa.** El registro de revocaciones (`data/revoked_sessions.json`) se crea al primer
   cierre de sesión, así que al instalar no existe. `_leer_revocadas` (`detector/vigilancia/web.py:87`) capturaba
   `FileNotFoundError` dentro del `except (OSError, ValueError)` y registraba un `WARNING` que tapaba los avisos
   reales. Ahora `FileNotFoundError` se captura antes y devuelve `None` sin registrar nada; los demás errores
   (permisos, bytes inválidos, JSON ilegible) conservan su aviso.
2. **El hover del botón primario se ve.** `.boton:hover` solo cambiaba `border-color` a `--acento`, y
   `.boton-primario` ya tenía ese borde y ese fondo: el botón «Entrar» no cambiaba nada al pasar el mouse. Se agrega
   el token `--acento-hover` (`#08488a` claro, `#a9d3ff` oscuro) y la regla `.boton-primario:hover` que cambia fondo
   y borde; el texto conserva `--acento-contraste` (9.12:1 en claro, 12.23:1 en oscuro).
3. **El campo del token se asocia al error.** El `<input id="token">` lleva `aria-describedby="error-acceso"` y
   `mostrarError`/`ocultarError` en `app.js` marcan y desmarcan `aria-invalid` en el campo (WCAG 3.3.1 / 4.1.2).

Tests nuevos: `test_primer_arranque_sin_registro_no_avisa` (`test_web.py`),
`test_boton_primario_cambia_al_pasar_el_mouse_con_contraste` y `test_campo_token_se_asocia_al_error` (`test_app_js.py`).

## Evidencia

- Suite completa: **134 tests en verde** (132 al inicio; 2 nuevos).
- Fases rojas registradas antes de cada implementación (`verificacion.txt`, con el código de salida real).
- `ruff check .`: sin observaciones.
- `red-team-fuzzer`: 0 alto/medio. `universal-pattern-detector --with-semgrep`: 0 alto/medio (3 bajos, todos
  preexistentes: `web.py` es un archivo grande y `create_app` ya superaba el umbral antes de este cambio).
  Ambos escáneres se corrieron además con `--base 820bbb3` para cubrir el diff completo de la rama.
- Comprobación en vivo del panel (Chromium, claro y oscuro, escritorio y móvil): hover `#0b5cad → #08488a` en claro y
  `#7fbcff → #a9d3ff` en oscuro; tras un login fallido el campo queda con `aria-invalid="true"` y el mensaje
  «Token incorrecto…» visible y descrito por el campo; tras el login correcto el atributo se retira.
- Revisión de arquitecto: **APROBADO** (`revision-1.md`, Gemini, salida 0).

## Desviación del plan (menor, resuelta)

El test del plan usaba el alias `re.S`; ruff (FURB167) lo marca y el repositorio estaba limpio antes del cambio.
Se usó `re.DOTALL`, que es la misma bandera: la aserción no cambia.

## Fuera de alcance (no tocado)

`deploy/`, `scripts/`, `docker-compose.yml`, `mediamtx.yml`, `.env`, `detector/vigilancia/tvbox.py`. No se
reconstruyó la imagen ni se reinició el stack (lo hace el arquitecto al integrar). Push y merge no forman parte del
objetivo: la rama queda local y commiteada.
