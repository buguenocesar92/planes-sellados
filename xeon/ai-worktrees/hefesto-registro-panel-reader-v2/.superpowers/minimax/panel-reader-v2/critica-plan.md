No encontré nada que bloquee el plan: contrastado con el código, cada paso, ruta, número de línea y conteo que da se cumple.

**Lo que comprobé:**

- **Migración 0021:**
  - Copia la 0019 casi línea por línea (`migraciones/0019_rol_sembrador.sql:43-89`). El bloque `DO` y el `SET ROLE` funcionan dentro del envoltorio de `bin/migrar:126-130`.
  - `v_panel_tenants` usa el mismo `JOIN` interno que `v_portal_tenants` (`0001_esquema.sql:812-817`). `tenants.plan_id` es `NOT NULL` (`0001:220`), así que el panel no pierde filas.
- **Tests de `tests/99_rol_panel.bats`:**
  - Todo lo que nombran existe:
    - las columnas `rut` y `contact_email` (`0001:226-227`)
    - las tablas `payments`, `prospects` y `audit_log`
    - la función `registry.is_registry_admin()` (`0005:61-65`)
    - las 12 vistas
  - `public` no tiene `USAGE` para `PUBLIC` (`0001:60`).
  - pgcrypto está en `registry` (`0001:65`) y la 0019 le quitó el `EXECUTE` a `PUBLIC`. El test de funciones sobre `registry` y `public` no da un falso rojo.
  - `TEMP` ya salió de `PUBLIC` (`0011:41`).
  - `bin/migrar estado` imprime exactamente `aplicada   <versión>` (`bin/migrar:251`).
- **Un rol y una vista nuevos no rompen otros tests:**
  - `50_roles.bats:78-83` incluye `v_panel_tenants` y exige que `portal_reader` sea rechazado. La migración lo cumple.
  - `60_portal_estudio.bats:221-230` (permisos por defecto) sigue en verde: los `ALTER DEFAULT PRIVILEGES … REVOKE` no crean entradas nuevas, igual que en la 0019.
  - El resto de los tests filtran por nombre de rol o de vista.
- **Conteos:**
  - La suite tiene 299 tests hoy; con los 14 nuevos son 313.
  - `tests/isla/10_compose.bats` pasa de 27 a 33 tests.
  - `tests/isla/20_arranque.bats` pasa de 20 a 21 tests.
- **`control-init.sh`:**
  - Las validaciones nuevas van después de `:65-66`. El test `20_arranque.bats:216-223` (clave inválida de `portal_reader`) sigue fallando con su propio mensaje.
  - El simulador de init corre sin red y con un `psql` falso. Los cuatro mensajes que esperan los tests coinciden con `error()`, `clave_valida()` y las líneas `:40` y `:43`.
  - Las líneas nuevas no disparan los `grep` de `10_compose.bats:242-243` y `:248`.
- **Compose y ejemplo de entorno:** con la línea nueva del ejemplo se cumple `10_compose.bats:233-236` («toda variable del compose está en el ejemplo»). El ejemplo deja la clave vacía, como exige `:221`.
- **Seguridad:**
  - La vista no trae datos personales.
  - Nada se concede a `PUBLIC` ni con `WITH GRANT OPTION`.
  - Los mensajes nombran la variable, nunca su valor.
  - Las claves viajan por `\getenv`, no por la línea de comandos.
  - Que el rol no pueda entrar hasta que se integre el carril `registro-tls` está dicho en el plan y es coherente con `isla-control/db/pg_hba.conf` (fijado en `10_compose.bats:158-159`).

**Dos notas que no bloquean:**

1. «Docker permitido» prohíbe `docker ps`, pero `tests/correr.sh:22` lo ejecuta por dentro. Como el plan autoriza ese script tal cual, no es un conflicto real. Si se quiere evitar que un constructor literal se detenga, basta con agregar «(salvo el que hace `correr.sh` internamente)».
2. Init solo rechaza que la clave del panel repita la de `portal_reader`. Rechazar también las de `n8n_writer`, `ops_reader` y `DB_ROOT_PASSWORD` sería más robusto, pero el contrato no lo pide.

CRITICA: SIN_OBJECIONES
