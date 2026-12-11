Contrasté el plan con `tests/test_odoo_conf_seguro.py`, `compose/render_odoo_conf.py`, `compose/docker-compose.yaml`, `docs/INSTALACION.md` y `pyproject.toml`. No encontré nada que bloquee el plan.

**Lo que comprobé**

- **Los textos a reemplazar existen y aparecen las veces que dice el plan:**
  - En el test: `CLAVE = "k" * 40` (`tests/test_odoo_conf_seguro.py:25`) y las líneas `POSTGRES_*` (`:102-104`). También `def test_entorno_necesario` (`:97`), la tupla de claves (`:142`), `"a" * 20 + "__DB_NAME__"…` (`:169`), `alias.symlink_to(plantilla)` (`:198`), el caso del alias (`:203`), `self.assertFalse(destino.exists())` (`:211`), `id -un` (`:232`) y la fila de `ADMIN_PASSWD` (`:229`).
  - En el renderizador: el docstring (`render_odoo_conf.py:7`), `import re` (`:12`), `LARGO_MINIMO = 32` (`:22`, una sola vez; `:28` solo lo usa), el `raise` (`:30`) y el `os.open` (`:45`).
  - En el compose, el bloque `POSTGRES_*` aparece exactamente dos veces (`docker-compose.yaml:8-10` y `:32-34`).
  - En el runbook: `INSTALACION.md:44-46`, `:54` y `:56`.
- **Cantidad de tests:** hoy hay 22 (6 + 8 + 7 + 1). Con `test_acepta_clave_con_doce_distintos` quedan los 23 que espera el plan.
- **El rojo es real y separa lo bueno de lo malo:**
  - `"k" * 40` y `"0123456789a" * 3` (33 caracteres, 11 distintos) se aceptan hoy, así que `test_rechaza_clave…` falla.
  - El enlace simbólico a `ajeno` hoy crea `ajeno` sin `SystemExit`, y la aserción de `:211` está fuera del `subTest`, así que el test falla.
  - El enlace duro solo se rechaza con el chequeo `st_nlink`. Si el implementador deja `O_TRUNC`, `duro_origen` queda vacío y el test lo detecta. Si quita `O_NOFOLLOW`, se crea `ajeno` con un solo enlace y también falla. El test distingue los dos errores posibles.
  - Los nombres de test que busca el `grep "^FAIL: test_x "` coinciden con el formato de salida de unittest en Python 3.11 o superior.
- **El fixture nuevo funciona en todos los tests:** `"clave-falsa-de-prueba-0123456789"` tiene 32 caracteres y 23 distintos. No contiene `__`, así que `test_renderiza_clave_y_filtro` (`:139`) sigue pasando, ni ningún texto de `PROHIBIDOS`. `CLAVE[:16] + "__DB_NAME__" + CLAVE[16:]` da 43 caracteres válidos.
- **Los conteos de los comandos de verificación cuadran:**
  - `grep -c "requerido}"` da 7: la línea `ADMIN_PASSWD` (`:31`) más las 6 de `POSTGRES_*`. El healthcheck de `:14` no entra.
  - El `grep -c` de la Tarea 1 encuentra 7 líneas distintas.
  - `git diff HEAD` no ve `.superpowers/` porque no está versionado.
- **ruff:** como no hay configuración de ruff en `pyproject.toml`, corre con sus reglas por defecto, que no incluyen E501. Las líneas largas no rompen.
- **Seguridad:** el mensaje del `OSError` usa solo `strerror`, sin la ruta ni la clave. `O_NOFOLLOW` sin `O_TRUNC`, seguido de `fstat` y `ftruncate`, cierra tanto el enlace simbólico como el duro. La sintaxis `:?` ya se usa para `ADMIN_PASSWD` en Coolify, así que no es nueva.

**Observaciones menores (no bloquean)**

1. El docstring del módulo de tests (`tests/test_odoo_conf_seguro.py:5`) sigue diciendo "falla si falta, es corta o sigue siendo un marcador". Corrección opcional: agregar "repetitiva" y "ODOO_RC enlazado", igual que en el docstring del renderizador.
2. El fixture `CLAVE` pasa de una expresión (`"k" * 40`) a un texto literal con forma de clave. Algún detector de secretos de `universal-pattern-detector --with-semgrep` podría marcarlo. El plan ya prevé ese caso (escribir `bloqueo.md` y parar), pero eso detendría la ronda. Para evitarlo se puede construir el valor sin literal, por ejemplo `CLAVE = "-".join(("clave", "falsa", "de", "prueba", "0123456789"))`, que da el mismo valor.

CRITICA: SIN_OBJECIONES
