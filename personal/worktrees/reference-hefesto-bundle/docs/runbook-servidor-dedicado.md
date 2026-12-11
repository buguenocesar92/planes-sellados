# Runbook: pasar un tenant a su servidor dedicado (prompt 16)

Entidad: **KraftDo SpA**. Spec y plan: `prompts-contabo/serie/diseno-16-dedicado/`. Decisiones aplicadas: defaults de
16-2 a 16-8 (`DECISIONES-PARA-CESAR.md` §5). **Regla:** nada de esto toca a los otros tenants del compartido; el
servidor nuevo es una isla aparte desde el primer comando. Ningún paso corre solo: cada uno lo lanza César.

## 0. Lo que se pide al cliente (16-1)

- Un VPS **a su nombre** y con su medio de pago, con acceso de administración para KraftDo (proveedor, IP pública,
  usuario inicial). Las credenciales iniciales se cargan con `sops edit`, nunca por chat ni correo.
- Un bucket R2 **a su nombre** para los respaldos y un token con permiso **solo sobre ese bucket**.
- Ventana de corte acordada (16-7: servicios detenidos con página de mantenimiento; Odoo no tiene modo solo lectura
  verificado).
- Si usa dominio propio: que apunte su DNS al dedicado en el corte (certificado por HTTP-01, excepción de 3-8).
- Anexo al contrato de encargo (L2): el proveedor del VPS y Cloudflare (R2) son encargados **del cliente**; KraftDo
  sigue siendo encargado con acceso de administración, y el anexo describe ese acceso. Lo revisa el abogado antes.

## 1. Aprovisionar el dedicado (infra-contabo, rama `feat/servidor-dedicado`)

1. `scripts/nuevo-servidor.sh <servidor> <ip> <n>` genera `inventario/<servidor>.yml` y `group_vars/<servidor>/vars.yml`
   con WireGuard propio `10.79.<n>.0/24` (16-2), SSH público solo para el primer apply y el proxy ensayado (16-3 a:
   Caddy en 80/443 + Traefik de Coolify en puertos locales). Imprime la regla de `.sops.yaml` que falta.
2. `age-keygen -o ~/.config/sops/age/infra-<servidor>.txt` (copia en Vaultwarden y offline), regla real en
   `.sops.yaml` y `sops edit group_vars/<servidor>/secretos.sops.yaml` (acceso inicial, R2 del cliente, restic nuevo).
3. `make check SERVIDOR=<servidor>` → `make apply SERVIDOR=<servidor>` (solo con OK de César) → `make verificar`.
   Después cerrar el SSH público (`fw_ssh_publico: false`, apply por `VIA=vpn`).
4. Coolify v4.3.23 con el runbook del ensayo (`runbook-ensayo-coolify.md`, huellas del instalador comparadas), sin
   conexión al Coolify del compartido. Rol `tenants_host` para el único tenant.
5. Monitoreo: el Uptime Kuma del compartido sondea el dedicado por WireGuard (README de infra-contabo, «Uptime Kuma del
   compartido vigilando un dedicado»). No se instala otro Kuma.

## 2. Secretos y render del tenant

1. Secretos (16-4): siguen en `tenants/<CLIENT_ID>/secretos.sops.env`.
   `scripts/reubicar/sops-dedicado.sh <CLIENT_ID> <clave pública age del dedicado>` agrega la regla de esa ruta con las
   dos claves y luego `sops updatekeys tenants/<CLIENT_ID>/secretos.sops.env`. Commit de ambos.
2. Render con topes del VPS: `scripts/render.sh <id> <slug> <plan> <dominio> --perfil dedicado --ram-mb <MiB> --cpus <n>`
   (regla en `planes/planes.yml`, `perfiles.dedicado`; se niega si el VPS deja algo por debajo del plan compartido).
3. Desplegar el compose en el Coolify del dedicado con los mismos secretos; arrancar una vez `wp-db` y `odoo-db` (crean
   sus datadirs con su dueño) y dejar **detenidos** WordPress y Odoo.
4. Chatwoot (16-6): la cuenta se queda en el Chatwoot compartido salvo que el cliente exija aislarla también.

## 3. Primera copia en caliente (16-5)

En el compartido, César instala la clave pública del dedicado (el host nunca la acepta por la petición):

```bash
sudo install -o root -g root -m 0644 dedicado.pub /etc/hefesto/reubicacion-age.<CLIENT_ID>.pub
```

Desde su equipo, por la VPN (`REUBICAR_SSH_COMPARTIDO=hefesto-ops@10.77.0.1`, llave autorizada para él):

```bash
scripts/reubicar/exportar.sh --ejecutar --id <CLIENT_ID> --salida-url ~/reubicar-url   # 0600, la URL nunca en pantalla
```

`export-tenant <id> reubicacion` arma una exportación **nueva** (nunca reutilizada) cifrada con age para la clave de
exportación de KraftDo y para la del dedicado; `export-link <id> <fecha> reubicacion` firma la URL de 15 min.
Para que el host suba al bucket y firme: cargar `tenants_host_exports_r2_{endpoint,bucket,access_key_id,secret_access_key}`
en sops y `make apply TAGS=tenants_host` (infra-contabo); y el operador deja en el host
`/etc/hefesto/reubicacion-age.<id>.pub` (un único destinatario `age1…`, de root, sin escritura para grupo ni otros).
Códigos de error nuevos de `export-tenant`: `sin_clave_destino`, `clave_destino_invalida`, `sin_credencial_r2_exports`,
`rclone_ausente`, `exportacion_fallida` (con `subida_fallida` dentro) y, en `export-link`, `enlace_fallido`.

En el dedicado, como root (`REUBICAR_EXPORTS_HOST` = host del bucket, `REUBICAR_AGE_CLAVE` = privada del dedicado):

```bash
scripts/reubicar/restaurar.sh --ejecutar --id <CLIENT_ID> --url-archivo /root/reubicar-url
```

Solo descarga del host configurado y de la ruta de ese tenant (anti-SSRF), trata el archivo como hostil (enlaces,
rutas con `..`, dispositivos, dispersos y tope de tamaño rechazados), carga los volcados (no hay modo datadir: ver más abajo) y
sincroniza WordPress y el filestore con el dueño de las carpetas del dedicado.

## 4. Verificación

`scripts/reubicar/verificar.sh manifiesto --id <CLIENT_ID> > origen.manifest` en el compartido y lo mismo en el dedicado
(antes de arrancar WordPress y Odoo), luego `verificar.sh comparar origen.manifest destino.manifest`: conteo por tabla,
hash de 100 filas por tabla y sha256 de cada archivo subido; falla con la primera diferencia.

## 5. Corte (16-7)

1. Ventana: en el compartido, página de mantenimiento en WordPress y Odoo detenido.
2. Segunda copia = exportación completa nueva (sección 3) → restaurar → verificar. Aunque WordPress y Odoo estén detenidos,
   las **bases siguen corriendo** en el origen y se exportan como volcado (no existe la exportación de datadirs).
3. **[PUNTO DE CONTROL]** mostrar a César la verificación completa **antes** de tocar el DNS.
4. Registro (por VPN, como admin; es lo que exige `relocate_cleanup`):

   ```sql
   BEGIN;
   INSERT INTO registry.servers (name, role, status, accepts_new_tenants, ram_total_mb, wireguard_ip, dedicated_tenant_id)
   SELECT '<servidor>', 'dedicated', 'active', false, <MiB>, '10.79.<n>.1', id FROM registry.tenants WHERE client_id = '<id>';
   INSERT INTO registry.audit_log (actor_type, actor_ref, tenant_id, client_id, action, subject_type, subject_id, before_state)
   SELECT 'admin', 'cesar', t.id, t.client_id, 'tenant.relocated', 'server', s.id, jsonb_build_object('server_id', t.server_id)
   FROM registry.tenants t, registry.servers s WHERE t.client_id = '<id>' AND s.name = '<servidor>';
   UPDATE registry.tenants SET server_id = (SELECT id FROM registry.servers WHERE name = '<servidor>') WHERE client_id = '<id>';
   COMMIT;
   ```

5. DNS: subdominio de la zona de Hefesto → los registros del tenant al IP del dedicado (mismo paso `dns` de n8n; token
   de Cloudflare con el alcance mínimo posible, NO VERIFICADO por registro). Dominio propio → lo cambia el cliente.
   Comprobar desde fuera cada host y el correo: **Resend sigue con la misma key SMTP del tenant**.
6. El tenant original queda **detenido, no borrado, ≥ 7 días**.

**Reversa** (mientras el original siga detenido y sin borrar): volver los registros DNS al compartido, arrancar el
servicio en el Coolify compartido, `UPDATE registry.tenants SET server_id = <compartido>`, retirar el dedicado
(`UPDATE registry.servers SET status = 'retired' WHERE name = '<servidor>'`: mientras siga activo y a nombre del tenant,
la guarda de n8n lo sigue tratando como dedicado) y registrar el motivo en `audit_log`. Lo escrito en el dedicado después del corte se pierde salvo que se exporte de vuelta.

## 6. Respaldos del dedicado

Rol `respaldos` al bucket R2 **del cliente**, repositorio restic propio (contraseña nueva en SOPS y Vaultwarden).
Restauración de prueba: `make respaldo-restaurar-prueba SERVIDOR=<servidor> REPO=servidor VIA=vpn`. Con la prueba
exitosa, César la registra (sin esto `relocate_cleanup` no purga los respaldos del compartido):

```sql
INSERT INTO registry.audit_log (actor_type, actor_ref, action, subject_type, subject_id)
SELECT 'admin', 'cesar', 'dedicated.restore_test_ok', 'server', id FROM registry.servers WHERE name = '<servidor>';
```

## 7. Limpieza del compartido: `relocate_cleanup` (workflow l)

Pasados 7 días desde el corte y con la prueba de restauración registrada, POST firmado a
`interno/reubicacion-limpieza` `{tenant_uuid}`. La primera vez responde `202 awaiting_approval` y manda a César el SQL
de aprobación (`relocate.cleanup_approved`, actor `admin`); con la aprobación, la run `relocate` borra **solo** el
servicio y el proyecto de Coolify, el disco del host y los respaldos del compartido, con `audit_log` por paso.

**Nunca** borra los registros DNS (apuntan al dedicado), la key SMTP de Resend (la usa el dedicado), el realm, la
cuenta de Chatwoot (16-6) ni los secretos del tenant: por eso no es la run `delete` de la cancelación. Fallos: cada
paso reintenta con backoff y, sin intentos, la run queda `failed` con alerta al admin (contrato del ejecutor); se
reanuda igual que cualquier run (README de n8n). Al cerrar, quitar `/etc/hefesto/reubicacion-age.<CLIENT_ID>.pub` del compartido
y borrar las exportaciones de reubicación del bucket (C1).

## 8. Orquestación con el dedicado

- **k** nunca ubica altas en un servidor `dedicated` (filtra `role = 'tenants'`).
- **f** excluye a los tenants de servidores dedicados: su plantilla se actualiza en su propio ciclo con el cliente.
- **j** incluye al tenant en la salud diaria y no lo cuenta en los discos del host compartido. Su RAM la vigila el Kuma
  del compartido y, con el ruteo por servidor encendido (abajo), también j por el despachador del dedicado con la copia
  `zz-metricas@<servidor>` (credencial mTLS propia del servidor, no una CA común: README de n8n, «Ruteo por servidor»).
  El disco del dedicado sigue siendo cosa de su host.
- **g**: cambiar a un plan `requires_dedicated` sigue siendo «alerta a César y fin».
- **b, c, d, d1, g, h, m (marca), el borrado del día 31 (02) y `zz-ejecutor`**: para un tenant en un servidor `dedicated` (o con
  uno activo registrado a su nombre) hacen «alerta a César y fin» antes de su primer efecto, porque `ops_dispatch_url`
  (y con él el Coolify del compartido) y Cloudflare son los del compartido: correo al admin, `audit_log` `dedicated.guard_blocked` sin datos
  personales, ninguna run ni llamada a Flow, Coolify, Cloudflare, Chatwoot o el despachador, y 409 `servidor_dedicado`
  en los webhooks del portal. `zz-ejecutor` cancela (`last_error = 'servidor_dedicado: …'`) cualquier run de ese tenant
  que no sea la `relocate` de l. Suspender por impago, cancelar, cambiar de plan, complementos, hibernar, despertar o
  reaplicar la marca de un dedicado se hace **a mano en el dedicado** y se registra igual en el registro (detalle: README de n8n, «Guarda del
  servidor dedicado»). La salida de esta regla, para suspender, reactivar, hibernar, despertar y la marca, es el ruteo
  por servidor (abajo), apagado por defecto.
- **Ruteo por servidor** (README de n8n, «Ruteo por servidor»). Con la bandera `hefesto.ruteo_por_servidor = on`, un
  tenant que ya está en su dedicado activo con las URL del servidor en el registro recibe por **su** despachador y su
  depósito (credenciales `ops-dispatch-mtls@<servidor>` y `secret-escrow-mtls@<servidor>`, nunca las del compartido; su
  Coolify lo usa su host con el token que solo él tiene, §6 opción a) lo que hacen b, c, m y `zz-ejecutor` con las runs `suspend`,
  `reactivate`, `hibernate`, `wake` y `brand_update`. Cancelar, el borrado del día 31, el enlace de exportación (d1),
  cambiar de plan (g) y los complementos (h) siguen con la guarda y a mano. Encenderlo para un servidor, en este orden:
  1. Migración 0012 del registro aplicada (`hefesto-registro/migraciones/0012_ruteo_por_servidor.sql`; la propuesta
     original, `docs/propuestas/registro-0012-ruteo-por-servidor.sql`, quedó superada: agrega las URL con CHECK de
     forma y las deja, junto con el nombre de un dedicado, solo a `registry_admin`; el SQL lo aplica César).
  2. En el dedicado, `make despachador-credenciales` (infra-contabo-tenants) con **su** CA; en n8n, las dos credenciales
     con el nombre `<credencial>@<servidor>`. El token del Coolify del dedicado va **solo** a su host
     (`tenants_host_coolify_token` en su sops, infra-contabo «Coolify por el host»), nunca a n8n.
  3. `scripts/n8n-ruta-servidor.sh <servidor> /tmp/ruta-<servidor>` y
     `FLOW_WEBHOOK_SEGMENTO=… scripts/n8n-importar.sh <contenedor> --publicar /tmp/ruta-<servidor>`; reiniciar n8n. Se
     repite después de cada cambio de `zz-ejecutor`, `zz-secretos` o la plantilla (las copias no se versionan).
  4. En el host del dedicado, registrar el servicio del tenant como suyo: `hefesto-deriva registrar <id> <uuid del
     servicio>` y el estado de la acción `coolify` (`/var/lib/hefesto/tenants/<id>/coolify-servicio`, `coolify-proyecto`
     y `coolify-slug`, root 0600; sin eso la acción responde `sin_servicio` y la guarda de deriva mata el servicio por
     `etiqueta_sin_registro`). Después, como `registry_admin`, registrar el servicio y el proyecto de Coolify del dedicado
     con `meta.server` (la copia solo cuenta esos; los del compartido quedan hasta `relocate_cleanup`) y escribir las URL
     del servidor:

     ```sql
     INSERT INTO registry.tenant_resources (tenant_id, kind, provider, external_id, name, meta)
     SELECT id, 'coolify_service', 'coolify', '<uuid del servicio en el Coolify del dedicado>', 'hf-' || client_id,
            jsonb_build_object('server', '<servidor>') FROM registry.tenants WHERE client_id = '<id>';
     -- (lo mismo con 'coolify_project')
     UPDATE registry.servers SET ops_dispatch_url = 'https://<host del despachador>:8443',
            escrow_url = 'https://<host del despachador>:8443'
      WHERE name = '<servidor>';
     ```
  5. Al final, `ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET hefesto.ruteo_por_servidor = 'on'`. Apagarlo
     (`RESET`) surte efecto en la consulta siguiente, sin reiniciar n8n.
- Fila para `INTEGRATION.md` (diseño 14): *servidor dedicado — n8n → `ops-dispatch` del dedicado por WireGuard; f
  excluido; Kuma del compartido; `relocate_cleanup` con política de fallos del ejecutor*.

## Roles de Postgres: migración de un tenant creado con la plantilla vieja

Desde la auditoría de host (hallazgo 11) la plantilla separa los roles: `POSTGRES_USER: postgres` es el superusuario
solo para inicializar el datadir (queda **sin clave**: solo entra por el socket local, con `docker exec`) y Odoo entra
como `odoo_app` (`NOSUPERUSER CREATEDB`, con la clave `ODOO_DB_PASSWORD`). Eso lo hace el script de inicialización de
`odoo-db`, que el entrypoint oficial corre **solo al crear el datadir**. Un tenant cuyo datadir se creó con la plantilla
vieja (`POSTGRES_USER: odoo`) conserva su superusuario `odoo` y no tiene `odoo_app`: con el compose nuevo Odoo no
conecta y `bootstrap` falla en `estado`. Antes de redesplegarlo con la plantilla nueva, en el host, como root, con
**Odoo detenido** y `odoo-db` corriendo:

```bash
ID=<CLIENT_ID>
C="$(docker ps -q --filter label=cl.hefesto.client_id=$ID --filter label=cl.hefesto.servicio=odoo-db)"
# 1. superusuario postgres sin clave y odoo_app con la clave de siempre (psql la lee del entorno del contenedor:
#    la plantilla vieja ya tenía POSTGRES_PASSWORD=${ODOO_DB_PASSWORD}). Se entra como el superusuario viejo odoo.
docker exec -i -u 70:70 "$C" psql -X -v ON_ERROR_STOP=1 -U odoo -d postgres <<'SQL'
\getenv clave POSTGRES_PASSWORD
CREATE ROLE postgres LOGIN SUPERUSER;
CREATE ROLE odoo_app LOGIN NOSUPERUSER NOCREATEROLE NOREPLICATION NOBYPASSRLS CREATEDB PASSWORD :'clave';
SQL
# 2. la base y sus objetos pasan a odoo_app. REASSIGN OWNED BY odoo no sirve: odoo es el superusuario de arranque
#    (dueño de los catálogos del sistema). Las secuencias van al final: las ligadas a una tabla cambian con ella.
docker exec -i -u 70:70 "$C" psql -X -v ON_ERROR_STOP=1 -U postgres -d "$ID" <<SQL
ALTER DATABASE "$ID" OWNER TO odoo_app;
SELECT format('ALTER %s public.%I OWNER TO odoo_app',
              CASE c.relkind WHEN 'S' THEN 'SEQUENCE' WHEN 'v' THEN 'VIEW' WHEN 'm' THEN 'MATERIALIZED VIEW' ELSE 'TABLE' END,
              c.relname)
  FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
 WHERE n.nspname = 'public' AND c.relkind IN ('r', 'p', 'v', 'm', 'S') AND pg_get_userbyid(c.relowner) = 'odoo'
 ORDER BY c.relkind = 'S' \gexec
SQL
# 3. el superusuario viejo ya no entra por la red (su clave era la misma que la de la aplicación)
docker exec -i -u 70:70 "$C" psql -X -v ON_ERROR_STOP=1 -U postgres -d postgres <<'SQL'
ALTER ROLE odoo PASSWORD NULL;
SQL
# 4. comprobar: odoo_app no es superusuario y no queda nada de public a nombre de odoo
docker exec -u 70:70 "$C" psql -X -At -U odoo_app -d postgres -c "SELECT rolsuper FROM pg_roles WHERE rolname = current_user"  # f
docker exec -u 70:70 "$C" psql -X -At -U postgres -d "$ID" -c "SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace WHERE n.nspname = 'public' AND pg_get_userbyid(c.relowner) = 'odoo'"  # 0
```

Después: render con la plantilla nueva, redesplegar y arrancar Odoo; `bootstrap <id> odoo` (idempotente) rechaza con
`rol_inseguro` si `odoo_app` quedó superusuario. Si `postgres` ya existía (paso 1 falla en `CREATE ROLE postgres`),
quitar esa línea y repetir. La extensión `pg_trgm` sigue a nombre de `odoo` (no se puede reasignar y no hace falta).
Fuera de este repo hay que cambiar también lo que se conecte como `odoo` en el host (respaldos con `pg_dump`,
`export-tenant` de infra-contabo): leer como `odoo_app` (dueño de la base) por el socket local.
`scripts/reubicar/verificar.sh` lee como `odoo_app`; para el ORIGEN de una reubicación todavía sin migrar,
`VERIFICAR_PG_USUARIO=odoo`. El **modo datadir se eliminó** de `restaurar.sh`: copiar el datadir de un origen traía su `postgresql.auto.conf`
(`archive_command`, `ALTER SYSTEM`), `pg_hba.conf` y `postgresql.conf`, que ejecuta o gobierna el servidor de bases del dedicado,
y se saltaba la revisión de volcados. Un manifest con bases en `datadir`, o un `archivos/wpdb|odoodb`, se rechaza; la exportación
para reubicar se hace con las bases corriendo (volcados, que pasan por `--sandbox`, la revisión del índice y `odoo_app`).

**Verificado en vivo (2026-10-04)** con las imágenes fijadas de la plantilla: `tests/vivo/restaurar-real.sh` (necesita docker y
red; no entra en `make test`) levanta Odoo 19 con los módulos del plan premium y WordPress + WooCommerce, exporta con los
mismos comandos que `export-tenant`, restaura con `restaurar.sh --ejecutar` en contenedores nuevos y comprueba que ambos
arrancan con los datos idénticos (mismas filas en las 568 tablas, mismo volcado de WordPress, mismos sha256 de los archivos).
La lista de `validar-pg-toc.py` se ajustó a lo que trae el índice real (cada tipo está documentado ahí) y `mariadb --sandbox`
existe en el cliente 11.8.9 y rechaza `\!` y `system` (sin él, los ejecuta). **Hallazgo para infra-contabo:** `export-tenant`
hace `pg_dump -U odoo`, pero el `odoo-db` de la plantilla actual no tiene rol `odoo` (solo `odoo_app` y `postgres` sin clave):
con una base nueva el volcado de Odoo falla con `role "odoo" does not exist` (`dump_odoo`). Hay que pasar a `-U odoo_app`
(o verificar que el despliegue migrado conserva el rol `odoo`).

**Revisión 2026-10-05 (hallazgos 6 y 7).** `validar-pg-toc.py` mira la *descripción* de cada entrada del índice, que en un
volcado hostil es texto libre: una entrada que dice `SEQUENCE` puede traer un `CREATE FUNCTION` (comprobado en vivo con
`tests/vivo/catalogo-odoo-real.sh`: el índice falsificado pasa la lista). Por eso `restaurar.sh`, después de `pg_restore`,
revisa el **catálogo real** de la base como `odoo_app` (`scripts/reubicar/catalogo-odoo.sql`: funciones, disparadores,
reglas, políticas, esquemas, extensiones, tipos, operadores, publicaciones, objetos grandes, ajustes de la base…) y que
los ajustes y las bases del rol `odoo_app` no hayan cambiado; si algo sobra (o la revisión falla) borra la base y rechaza
antes de copiar archivos. Verificado sin falsos positivos con `tests/vivo/restaurar-real.sh` (Odoo 19, 82 módulos).
`verificar.sh` corre como root sobre el disco del tenant: resuelve con `realpath` la carpeta del tenant y cada carpeta que
recorre (un enlace simbólico en el camino es error), recorre con `find -P -xdev`, abre cada archivo con `O_NOFOLLOW` y
todo tiene plazo (`VERIFICAR_TIMEOUT`, 1800 s por defecto).
Riesgo residual: lo que el SQL del volcado *ejecuta* durante el `pg_restore` corre como `odoo_app` en la base del tenant
(p. ej. cambiar la contraseña de `odoo_app`, que no se ve en el catálogo sin ser superusuario); no persiste como código.

## Pendiente antes del primer cliente real

- **Compuertas de `relocate_cleanup` (resuelto en el registro).** El corte, la prueba de restauración y la aprobación son
  filas de `audit_log` con `actor_type = 'admin'`; el registro ya las protege: el rol `registry_admin` y el trigger que
  rechaza `actor_type = 'admin'` si `current_user` no es miembro de ese rol están en
  `hefesto-registro/migraciones/0005_servidor_dedicado.sql` y `0006_endurecer_dedicado.sql` (líneas 33-35), igual que las
  guardas para crear un servidor `dedicated` y mover `tenants.server_id` a uno. Quedan como convención de operación:
  el SQL de este runbook se corre con ese rol, y `n8n_writer` nunca escribe esas filas (lo comprueba un test estático).
- Migración del registro (T1): ya aplicada en 0005: CHECK `NOT (role = 'dedicated' AND accepts_new_tenants)` y
  `dedicated_tenant_id` obligatorio con `role = 'dedicated'` (y prohibido en los demás).
- **Ruteo por servidor en n8n**: implementado y **apagado por defecto** (sección 8). Falta, para encenderlo: aplicar la
  migración 0012 del registro (`hefesto-registro/migraciones/0012_ruteo_por_servidor.sql`; antes `registro-0012-ruteo-por-servidor.sql`, superada), las credenciales del dedicado
  en n8n y sus copias importadas. Mientras siga apagado, b, c, d, d1, g, h, m, el borrado del día 31 y `zz-ejecutor` se
  niegan a actuar sobre un dedicado (guarda `dedicated.guard_blocked`) y la cobranza de un dedicado no corre sola: b no
  marca `past_due` ni programa la suspensión; César la sigue desde el aviso. Encendido, d, d1, g, h y el borrado siguen
  igual (a mano): la zona y el destino DNS por servidor y el dominio propio de un dedicado no están resueltos.
- Una llave SSH del equipo de César autorizada en el `command=` de `hefesto-ops` del compartido (hoy restringido a la
  red de n8n) para que `exportar.sh` pueda llamar a `export-tenant`.
- Un token Object Read & Write del bucket `hefesto-exports` (con regla de ciclo de vida), cargado en las variables
  `tenants_host_exports_r2_*` (subida y firma de `export-link`).
- Ensayo de aprovisionamiento (T4) y simulación completa con `demointerno` y un segundo tenant (T10) en la VM
  `ensayo`; la prueba real de DNS y certificado necesita un VPS chico que César apruebe (16-8).
