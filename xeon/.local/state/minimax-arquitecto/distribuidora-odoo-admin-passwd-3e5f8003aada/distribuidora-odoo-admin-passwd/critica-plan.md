Revisé el plan contra los archivos reales: `compose/docker-compose.yaml`, `compose/odoo.conf`, `compose/env.example`, `Makefile`, `docs/INSTALACION.md`, `.github/workflows/tests.yml` y `tests/`. No encontré objeciones que bloqueen el plan.

**Lo que comprobé:**
- **Diagnóstico:** las líneas citadas coinciden con el código. `odoo.conf:5-8` y `:29` tienen `${...}` literales y `logfile` en la `:25`. `docker-compose.yaml:27` pasa `ADMIN_PASSWD` al entorno, `:30` monta el conf y `:31-32` publica `8069:8069`. `Makefile:11-12` y `env.example:11` también coinciden.
- **Conteo de tests:** son 22 en total (6 + 8 + 7 + 1). En rojo esperaba 8 errores: los 7 del renderizador fallan al cargar `RENDER` en `setUp`, y el del Dockerfile falla porque el archivo no existe. Fallan 13 y uno pasa, `list_db = False`, que ya está bien hoy. Eso cuadra con `failures=13, errors=8`.
- **Verde:** el contenido exacto de `render_odoo_conf.py` y de la plantilla cumple cada aserción:
  - la plantilla no lleva `__` fuera de los marcadores;
  - `fullmatch` rechaza `"tenant\n"`;
  - una clave que contiene `__DB_NAME__` no se altera, porque la regex está anclada a su línea;
  - los casos de `ODOO_RC` que apuntan a la plantilla o a un alias de ella se rechazan con `realpath`.
- **CI:** usa Python 3.11 e instala `pyyaml` antes de `make test`, y `tests/__init__.py` existe, así que `tests.test_odoo_conf_seguro` se puede importar. El contrato de `tests/test_ci_workflow.py` no se ve afectado.
- **Reemplazos en `docs/INSTALACION.md`:** los rangos (23-24, 33-38, 48, 55-61 y 93) coinciden con el original, y cada cadena que exige `Documentacion` aparece en el texto nuevo.
- **Imagen oficial:** `ENTRYPOINT /entrypoint.sh`, `USER odoo` y `ODOO_RC` sobrescribible por el entorno, que el entrypoint usa para decidir qué inyecta. Que `os.environ.pop` quite la variable del `execv` es correcto, porque modifica el entorno de C.

**Dos observaciones menores, ninguna bloquea:**
1. **Contraseña de Postgres visible como argumento:** al quitar `db_user` y `db_password` del conf, el entrypoint oficial pasa `--db_password` en la línea de comandos. Cualquier proceso del contenedor puede leerla en `/proc/*/cmdline`. Es comportamiento de la imagen oficial y el mismo usuario `odoo` ya puede leer el conf 0600, así que el riesgo marginal es bajo. Renderizar también esas dos claves en el conf 0600 sería una mejora futura, no una corrección.
2. **Sin `db_name`:** los hilos de cron recorren todas las bases del usuario de Postgres. Hoy solo hay una, así que no tiene efecto práctico.

CRITICA: SIN_OBJECIONES
