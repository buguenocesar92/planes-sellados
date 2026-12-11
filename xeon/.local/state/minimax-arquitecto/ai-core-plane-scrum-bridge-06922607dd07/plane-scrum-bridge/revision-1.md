## Revisión: plane-scrum-bridge, ronda 1

Comparé el diff contra el plan sellado. Lo implementado cumple casi todo el contrato; hay una sola desviación que pide cambios.

**Lo que está bien:**
- **Tests:** los cinco archivos de test embebidos en el plan (`fake_plane.py`, config, cliente, ops, sla) son idénticos a sus bloques. Los de CVE y CLI los revisé yo mismo y también coinciden.
- **Verificaciones:** `verificacion.txt` muestra rojo y luego verde en las seis tareas, con los conteos esperados (27, 49, 58, 15, 18 y 34). La verificación final da 644 passed, `All checks passed!` y 0 hallazgos altos en los dos escáneres. Es coherente con el diff y con los tests.
- **Alcance:** cada commit toca solo los archivos de su tarea. No hay `Co-Authored-By` ni cambios en `muni_ops_watcher.py`, `cve_watcher.py`, `muni_healer.py`, `telegram_bot.py` ni `conftest.py`.
- **Seguridad:**
  - El host sale solo del archivo 0600 y se valida contra la lista cerrada; las rutas quedan acotadas al workspace, sin proxies ni redirecciones.
  - El token tiene `repr=False` y los errores se relanzan con `from None`. El token de `gh` va solo por `env_extra`.
  - Del `inspect` se toman solo los campos permitidos (nunca `Config.Env`), con `redactar` y luego `html.escape`.
  - Los nombres de contenedor se validan antes de llegar a docker. `personal` falla sin abrir archivos ni crear estado, y el aviso de Telegram nunca va al chat personal.
  - `XEON-DAEMONS.md` no trae valores de secretos.
- **Cron:** solo se agenda con `plane-muni.env` en 0600, la instalación es idempotente y `JOBS` queda intacto.

**Cambio requerido:**

1. `ops_scrum_bridge.py:436-443` (`_pasar_a_revision`): no cumple la regla del contrato «El mapa se guarda **después de cada escritura exitosa en Plane** (no al final), para no repetir transiciones».
   - **Qué pasa:** se hacen tres escrituras seguidas (`enlazar`, `comentar` y `actualizar` a In Review) y el mapa se guarda una sola vez, al final.
   - **Cómo falla:** si la segunda o la tercera lanza `ErrorPlane`, la corrida siguiente vuelve a hacer `enlazar` y deja un enlace duplicado en el work item, porque los enlaces no llevan `external_id`. También repite el comentario `:pr`. Que falle a mitad de camino es realista: con `TOPE_PETICIONES=40` por corrida, 6 peticiones de `preparar`, hasta 10 CVE creados a 2 peticiones cada uno, más Ops, el tope se puede alcanzar justo en esta secuencia.
   - **Corrección esperada:**
     - Justo después de `cliente.enlazar(...)`: asignar `entrada["pr"] = {"repo": repo_f, "numero": numero, "url": url}` y llamar a `mapa.guardar()`. Antes del enlace, saltarse `enlazar` si `entrada.get("pr", {}).get("numero") == numero`.
     - Tras `cliente.comentar(...)`: asignar `entrada["pr_comentado"] = True` y llamar a `mapa.guardar()`. Saltarse `comentar` si ese indicador ya está.
     - Después: `actualizar` a In Review, `entrada["estado"] = "In Review"` y `mapa.guardar()`.
   - **Test que lo pruebe:** agregar a `tests/test_ops_scrum_bridge_cve.py` uno donde `cliente.actualizar` lanza `ErrorPlane` una vez, con monkeypatch y en la corrida que detecta el PR. La corrida siguiente debe terminar con `fake.nombre_estado(item_id) == "In Review"`, `len(fake.enlaces) == 1` y exactamente un comentario con `external_id` que termina en `":pr"`.

VEREDICTO: CAMBIOS
