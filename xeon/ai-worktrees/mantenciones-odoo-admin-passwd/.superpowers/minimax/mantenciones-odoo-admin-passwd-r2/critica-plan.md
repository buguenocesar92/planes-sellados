## Crítica del plan `mantenciones-odoo-admin-passwd-r2`

No encontré nada que bloquee el plan. Lo comparé con `docs/INSTALACION.md`, `tests/test_odoo_conf_seguro.py`, `compose/render_odoo_conf.py`, `Makefile`, `pyproject.toml` y `verificar.sh`.

**Lo que comprobé:**
- **Los textos a reemplazar existen tal cual en los archivos:**
  - `INSTALACION.md:21`: el ancla del paso 1.
  - `INSTALACION.md:30`: la línea del paso 2.
  - `INSTALACION.md:56`: la línea del paso 3; la siguiente, `` `db` (`pg_isready`) verde. ``, está en `:57`.
  - `INSTALACION.md:65-67`: las tres líneas del paso 4.
  - `render_odoo_conf.py:4`: la frase con «copiada» repetida.
- **La suite tiene 22 tests:** 6 en `PlantillaConf`, 8 en `ComposeOdoo`, 7 en `Renderizador` y 1 en `Documentacion`. Agregar aserciones a un test que ya existe no cambia el conteo, así que `Ran 22 tests` está bien.
- **El rojo de la Tarea 1 es real.** La primera aserción nueva (`"Odoo rechaza sus operaciones"`) falla con el documento actual, y como todas están en el mismo test el resultado es exactamente `FAILED (failures=1)`. Con `--rojo`, `verificar.sh:181-184` sale 0 solo si el comando falla. El `! { … }` del plan devuelve 1 justo en el estado rojo que se espera. El `|| exit 0` de ruff hace que el rojo no se acepte si el lint falla. La lógica es correcta.
- **La comprobación de la Tarea 1** busca con `grep -c` tres cadenas, cada una en su propia línea del test, así que el resultado esperado de 3 es correcto.
- **El verde de la Tarea 2:**
  - `rc=$?` después de `out=$(…)` captura el código del unittest.
  - `--numstat` con `1\t1` limita el cambio a una sola línea de `render_odoo_conf.py`.
  - `git diff --check HEAD` se corre antes del commit, como corresponde.
  - El repo no configura ruff, así que E501 no aplica y acortar la línea 4 no puede romper el lint.
- **Los textos nuevos cumplen las aserciones:** cada cadena que buscan los tests queda en una sola línea, y las líneas nuevas miden menos de 80 columnas (la más larga, unas 77).
- **Seguridad:** no se manejan secretos ni hay inyección, IDOR ni SSRF; solo cambian documentación y tests. Sobre el fondo: en Odoo, `check_db_management_enabled` lanza `AccessDenied` en las operaciones de bases cuando `list_db` es falso. Por eso el texto nuevo («Odoo rechaza sus operaciones… es la barrera si alguien reactiva `list_db`») es correcto y corrige una afirmación falsa. Las líneas 48-51 de `odoo/service/db.py` no las pude comprobar porque Odoo no está en el repo. El constructor no las necesita, y el documento cita el archivo sin números de línea.

**Observaciones menores (no bloquean):**
1. **El mensaje del commit de la Tarea 2 promete más de lo que hace.** Dice «líneas a 80 columnas», pero siguen pasando de 80 la tabla en `INSTALACION.md:51`, el comando en `:62` y el healthcheck en `:155`. La línea 4 del docstring queda en unas 100 columnas. Corrección: cambiar el mensaje por «… y cortes de línea en §1 y §2», o agregar en `## Fuera de alcance` «líneas 51, 62 y 155 de INSTALACION.md (tabla y comandos) siguen >80».
2. **`assertIn("GitHub App de Coolify", texto)` no exige que esté en §0.** Pasaría aunque la frase apareciera en cualquier otra parte del documento. Si se quiere fijar el lugar: `self.assertIn("GitHub App de Coolify", texto.split("## 1.", 1)[0])`. Es opcional; el plan ya dice dónde insertarla.
3. **La aserción de `"HTTP service (werkzeug) running"` ya pasa hoy** (`INSTALACION.md:56`). Sirve como protección contra regresiones, no como motor del rojo, y eso está bien.

CRITICA: SIN_OBJECIONES
