Revisé el plan contra el repo y no encontré objeciones que bloqueen.

**Lo que comprobé:**

- **Diagnóstico.** Las líneas que cita el plan coinciden con el repo:
  - En `compose/odoo.conf`, las líneas 5-8 y la 29 llevan los literales `${...}`, y la 25 tiene `logfile`.
  - En `compose/docker-compose.yaml`, la línea 27 tiene `ADMIN_PASSWD`, la 30 monta el archivo, la 31-32 publica `8069:8069` y la 2 dice "Pegar este contenido".
  - La línea 12 del `Makefile` solo corre `mappings.test_import`.
  - `.github/workflows/tests.yml` instala `pyyaml==6.0.3` antes de `make test`, así que el nuevo test puede importar `yaml` en la CI.
- **Rojo de la Tarea 1.** Conté los tests a mano y sale exactamente `Ran 22 tests` con `FAILED (failures=13, errors=8)`:
  - **8 errores:** los 7 tests de `Renderizador` fallan al cargar el script en `setUp`, porque aún no existe. El octavo es el test del Dockerfile, que tampoco existe.
  - **13 fallos:** 5 en `PlantillaConf` (`test_gestor_de_bases_cerrado` ya pasa, porque `list_db = False` está en `odoo.conf:9`), 7 en `ComposeOdoo` y 1 en `Documentacion`.
  - La negación del comando `--rojo` es coherente con lo que dice el plan.
- **Runbook.** Todos los números de línea que cita el plan para `docs/INSTALACION.md` son correctos. Eso incluye las 28-29, 30-33, 43, 48, 50-54 y 83, y la inserción tras la 22. Cada `assertIn` y `assertNotIn` de `Documentacion` se cumple con los reemplazos indicados. La numeración de §1 queda 1 a 5 sin saltos.
- **Renderizador:**
  - Las regex van ancladas por línea y no reconocen un marcador que esté dentro de un comentario `;`.
  - El reemplazo usa una lambda, así que una clave no puede inyectar referencias del tipo `\1`.
  - `POSTGRES_DB` se valida con `fullmatch`, que rechaza el nombre `tenant\n`.
  - Ningún mensaje de error incluye el valor de la clave.
  - Rechaza un `ODOO_RC` que apunte a la plantilla, incluso a través de un symlink.
  - Escribe `$ODOO_RC` con permisos 0600 y saca la clave del entorno antes del `execv`.
- **Docker y Coolify:**
  - La imagen oficial trae `/entrypoint.sh`. Su `check_config` usa los valores del entorno cuando `db_user` y `db_password` faltan en el conf.
  - El `.dockerignore` deja fuera el `.env` de Coolify, que queda en el mismo contexto de build `.`.
  - La sintaxis YAML de `${ADMIN_PASSWD:?ADMIN_PASSWD requerido}` es válida.
  - No hay configuración de ruff en `pyproject.toml`, así que rigen las reglas por defecto y el código propuesto las cumple.
- **Seguridad.** No queda puerto publicado ni clave en el repo, y `env.example` deja la clave vacía. La ventana en que `admin` tiene la clave `admin` está declarada y mitigada en el runbook.

**Observaciones que no bloquean (no exigen cambios en el plan):**

1. **La clave sigue visible para quien abra una terminal.** `ADMIN_PASSWD` sale del entorno del proceso Odoo, pero sigue en la configuración del contenedor. Cualquiera con terminal en Coolify o acceso a `docker inspect` la ve. El docstring es correcto porque habla solo del proceso Odoo. Conviene que el informe de cierre lo diga.
2. **Datos demo en el `-i base`.** No pude verificar si Odoo 19 carga datos demo por defecto con `-i base` desde la línea de comandos. Hay que confirmarlo en la checklist del primer despliegue y, si los carga, agregar el flag que corresponda a esa versión. No propongo el flag sin confirmarlo.
3. **Problemas que ya estaban, fuera del alcance de este plan:**
   - La línea 136 del runbook usa `pg_isready` dentro del contenedor de Odoo, que probablemente no lo trae.
   - Los nombres de volumen de §6 no coinciden con `odoo-db` y `odoo-web-data`.

   Convendría sumarlos al PR de docs que el plan ya deja pendiente.

CRITICA: SIN_OBJECIONES
