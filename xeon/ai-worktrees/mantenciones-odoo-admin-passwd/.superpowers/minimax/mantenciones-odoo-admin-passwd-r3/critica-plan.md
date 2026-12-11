## Crítica de `mantenciones-odoo-admin-passwd-r3/plan.md`

No encontré objeciones que bloqueen el plan. Contrasté cada paso con el código:

**Tarea 1**
- **Total de tests:** la suite tiene hoy 22: `PlantillaConf` 6, `ComposeOdoo` 8, `Renderizador` 7 y `Documentacion` 1 (`tests/test_odoo_conf_seguro.py:50-240`). El "Ran 22 tests" es correcto.
- **Punto de inserción:** el ancla existe (`tests/test_odoo_conf_seguro.py:232`, `self.assertIn("id -un", texto)`).
- **Rojo con un solo fallo:** la primera aserción nueva falla, porque `` `admin` / `admin` `` está en `docs/INSTALACION.md:73`. La prueba se corta ahí y queda exactamente `FAILED (failures=1)`.
- **Lógica del rojo:** `--rojo` exige que el comando falle (`verificar.sh:181-185`). Por eso `ruff … || exit 0` hace fallar la verificación roja si ruff marca algo.
- **Conteo del `grep -c`:** el `-eq 6` cuadra. Coinciden tres líneas con `getpass.getpass(` y una con cada uno de `base.user_admin`, `env.cr.commit()` y `vacío`. Ninguna línea actual del test coincide con esos patrones.
- **Largo de líneas:** el `pyproject.toml` no configura ruff, así que E501 no está activo y la línea larga del `assertLess` no rompe el lint.

**Tarea 2**
- **Bloques a reemplazar:** existen tal cual: §1 paso 5 en `docs/INSTALACION.md:40-42` y §2 paso 4 en `docs/INSTALACION.md:73-78`.
- **Las siete aserciones nuevas pasan:**
  - `:8069` deja de aparecer en §1, así que su primera aparición queda después de `getpass.getpass(`.
  - Las aserciones que ya estaban siguen pasando: `mantenciones.hefesto.cl:8069`, `ADMIN_PASSWD requerido` (`:43`) y `--no-http`.
- **Referencias internas:** `§2 paso 4` en `docs/INSTALACION.md:107` y "Se asigna en §2 paso 5" siguen correctas.
- **`odoo shell` con `-d`, `--no-http` y `env.cr.commit()`:**
  - El `commit` hace falta, porque el shell de Odoo deshace la transacción al salir.
  - `--no-http` evita abrir el puerto aunque `compose/odoo.conf:15` tenga `workers = 4`.
  - `db_host = db` sale de la conf y el usuario y la clave de Postgres van explícitos, porque `docker exec` no pasa por `/entrypoint.sh`.
- **Superficie expuesta:** el compose no publica puertos (`compose/docker-compose.yaml:37`). Con el dominio vacío no hay ruta pública mientras la clave sigue en `admin`.
- **Filtro de `git diff`:** `.superpowers/` está sin seguimiento, así que no entra en `git diff HEAD --name-only`. La CI (`.github/workflows/tests.yml`) no tiene lint de Markdown que choque con las líneas largas del comando.

**Observaciones menores (no bloquean):**

1. **Frase confusa en el plan, línea 97.** Dice "no cambian" dos veces: "Las dos líneas siguientes, que no cambian, son (…) no cambian." Corrección: «Las dos líneas siguientes (`` `ADMIN_PASSWD requerido` o el log… `` y `` menos de 32 caracteres`, corrige… ``) se mantienen.»
2. **Mismas opciones que el paso 3.** Al comando `odoo shell` le conviene agregar `--workers 0 --max-cron-threads 0`, igual que el paso 3 (`docs/INSTALACION.md:66`). Así no pasa por `PreforkServer` con `workers = 4`. Hoy funciona porque `--no-http` evita abrir el puerto y `stop=True` no lanza workers, pero sería más robusto y coherente.
3. **El `assert` de la clave se puede desactivar.** Si alguien arranca el intérprete con `PYTHONOPTIMIZE`, el `assert` desaparece y se pierden el mínimo de 16 caracteres y la confirmación. En la imagen `odoo:19.0` eso no pasa por defecto, así que es un riesgo bajo.

CRITICA: SIN_OBJECIONES
