Revisé el diff contra el plan sellado y no encontré nada que corregir. El ítem de la ronda anterior quedó corregido.

**El ítem de la revisión anterior (`.git` como FIFO): corregido**
- `src/xeon_rc/paneles.py:84-90`: el archivo se abre con `O_RDONLY | O_NONBLOCK | O_NOFOLLOW` y el tipo se comprueba con `fstat` sobre el descriptor ya abierto (`S_ISREG`). Una FIFO devuelve `False` sin bloquear, y como el tipo se mira después de abrir, no queda ventana para cambiar el archivo entre la comprobación y la lectura.
- `tests/test_paneles_raices.py:524-543`: el test nuevo crea una FIFO real con un tiempo límite de 5 s y exige que la respuesta sea `False`. En `verificacion.txt` primero falla por bloqueo (`se bloqueó con .git como FIFO`, exit 1) y después del arreglo pasa: 86 tests en el lote de la tarea 2 y 415 en la suite completa. El rojo quedó anotado como `tarea=1` por error de etiqueta; no afecta la evidencia.

**Criterios de aceptación**
- **XRC-1 (email y rutas fuera del aviso):**
  - `_mensaje` y `_escribir_reporte` ya no reciben el email ni escriben `cwd`.
  - Del reporte solo se manda el nombre del archivo (`reporte.name`), no la ruta.
  - Los nombres de sesión y ventana pasan por `_nombre`, que deja `?` si no son un nombre simple.
  - Los tests son los del plan, sin cambios.
- **XRC-2 (solo paneles de Hefesto):**
  - **Primera pasada:** `_primera_pasada` filtra con `panel_permitido` antes de capturar la pantalla o teclear nada.
  - **Reintentos:** `_reintentar` saca de pendientes el panel que se fue fuera de las raíces y lo cuenta.
  - **Conteo:** `fuera_de_alcance` es el último campo y también sale en `a_dict()`.
  - **Rutas vetadas:** `~/Dev/muni` y `~/Dev/muni-kit` se rechazan aunque se configuren.
  - **Worktrees:** cuentan por la ruta real de su `gitdir`.
  - **Sin procesos:** la función no ejecuta procesos y no lanza errores, porque NUL, `ValueError` y `StopIteration` están capturados.
- **Configuración:** `traspaso_roots` toma su valor por omisión normalizado cuando viene vacío o solo con espacios, y una raíz vacía en medio da `ValueError`. `conftest.py` quedó actualizado.
- **Documentación:** el README y el CHANGELOG traen lo pedido, y la verificación devolvió `docs-ok`.

**Verificación final según `verificacion.txt`:** 415 tests en verde, `ruff check` y `ruff format --check` limpios. `red-team-fuzzer` no dio hallazgos. `universal-pattern-detector` dio solo dos avisos BAJOS de estilo (tamaño de archivo y acoplamiento), sin impacto de seguridad.

**Alcance:** no se tocaron `.env.example`, `deploy/`, `install.sh`, `bot.py` ni `cli.py`. Lo único que va más allá del plan son los tests de NUL y FIFO, que salieron de las revisiones anteriores. No hay secretos ni correos reales: los tests usan `ejemplo.cl` y `tmp_path`.

VEREDICTO: APROBADO
