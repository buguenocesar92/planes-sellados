# Auditoría hefesto-registro (1-dic-2026)
Rama y commit auditados: `origin/main` · `8b69ea3` (2026-10-17, «Isla control: compose de producción rootless y workflow de despliegue manual») · Stack: PostgreSQL 17 (SQL de migraciones), bash (`bin/migrar`), Docker Compose rootless (Postgres, n8n 2.41.5, HAProxy, Caddy), tests bats · Qué hace: esquema del registro de tenants de Hefesto (tenants, planes, cobros, pagos Flow, auditoría encadenada) y la isla `control` que lo sirve · Toca: auth (roles de BD, pg_hba) sí / cobro sí / datos personales sí (RUT, correo, teléfono, razón social)
Alcance leído: `isla-control/` completo (compose, pg_hba, haproxy, Caddyfile, init, env de ejemplo), cabecera de `desplegar.yml`, `migraciones/0001` (tablas con PII, vistas del portal, GRANT), `0002` (vistas del Estudio), índice de GRANT/VIEW de todas las migraciones, README. Búsqueda de secretos en el historial (`git log -p`): sin coincidencias.
No se leyó: cuerpo de los triggers de dinero (0009, 0013, 0016, 0018), `audit_log_chain`/`audit_log_verify` (0008), funciones de anonimización (0010), `bin/migrar` en detalle, tests bats. Los workflows de n8n (verificación de firma de Flow y del puente) viven en `hefesto-bundle`, fuera de este repo. No hay interfaz: sin sección de accesibilidad.

## Hallazgos

### [MEDIA] R1 Sin RLS: `portal_reader` lee las filas de TODOS los tenants; el aislamiento depende solo del portal
- Categoría: seguridad
- Dónde: `migraciones/0001_esquema.sql:810-857` (vistas `v_portal_*` sin filtro), `:898-900` (GRANT a `portal_reader`), `:915-925` (RLS comentado como «opcional»); `migraciones/0002_portal_estudio.sql:71-100` (prospectos, cobros únicos y pagos de prospectos, también sin filtro).
- Vector: el portal conecta como un solo rol (`portal_reader`) y filtra en Laravel por el tenant del usuario. Cualquier fallo en el portal (IDOR en un `tenant_uuid`/`charge_uuid`, una consulta sin `where`, inyección SQL) devuelve datos de otros clientes: estado de suscripción, montos y estado de pagos, cobros únicos, subdominios y `referral_code` de cada tenant (este último permite autoasignarse referidos ajenos si el portal lo acepta de entrada). La base no pone una segunda barrera aunque el diseño ya la previó.
- Test que lo reproduce (bats, mismo estilo que `tests/50_roles.bats`):
  ```bash
  @test "portal_reader no ve tenants ajenos sin fijar el tenant de la sesión" {
    run psql_como portal_reader -Atc "SELECT count(*) FROM registry.v_portal_tenants"
    [ "$status" -eq 0 ]
    # Hoy devuelve el total de tenants sembrados (>1). Con RLS por app.tenant_uuid debe ser 0.
    [ "$output" -eq 0 ]
  }
  ```
- Arreglo sugerido: activar RLS en las tablas base con política `tenant_uuid = current_setting('app.tenant_uuid', true)::uuid` (y vistas `security_invoker` o `security_barrier` con el filtro), y que el portal haga `SET LOCAL app.tenant_uuid` por transacción.

### [MEDIA] R2 RUT, correo, teléfono y razón social en texto plano en la base y en sus respaldos
- Categoría: seguridad (datos personales, Ley 21.719)
- Dónde: `migraciones/0001_esquema.sql:223-228` (`tenants.legal_name`, `rut`, `contact_email`, `contact_phone`; el propio comentario remite a «PREGUNTAS.md sobre cifrado a nivel de columna», decisión abierta), `:414-415` (`prospects.contact_email`, `display_name`); `:877` (`n8n_writer` con `SELECT` de todas las tablas).
- Vector: la minimización por GRANT de columna (0010, 0011, 0018) es buena, pero no cubre: (a) `n8n_writer`, que lee todo y vive en n8n, el servicio expuesto a internet por webhooks; un n8n comprometido lee la PII de todos los clientes; (b) los volcados del host por socket `peer` (`pg_hba.conf:19`) salen con la PII en claro; (c) cualquier superusuario. No hay seudonimización para el RUT (p. ej. HMAC para búsqueda + cifrado para el valor).
- Test que lo reproduce (bats):
  ```bash
  @test "el RUT no se guarda en claro" {
    psql_super -c "INSERT INTO registry.tenants (...) VALUES (..., '12345678-5', ...)"   # con los NOT NULL del fixture
    run psql_super -Atc "SELECT count(*) FROM registry.tenants WHERE rut = '12345678-5'"
    [ "$output" -eq 0 ]   # hoy da 1
  }
  ```
- Arreglo sugerido: cifrar `rut`/`contact_phone`/`contact_email` en la aplicación que escribe (n8n/portal, clave fuera de la BD) y guardar un HMAC del RUT para búsqueda; mientras tanto, confirmar que los respaldos van cifrados (restic) y documentarlo como base de licitud/medida.

### [BAJA] R3 `pg_hba`: cualquier rol, incluido el superusuario `postgres`, puede entrar por TCP desde la red `datos`
- Categoría: seguridad (endurecimiento)
- Dónde: `isla-control/db/pg_hba.conf:22` (`host all all all scram-sha-256`); red `datos` compartida con n8n (`docker-compose.prod.yml:78,203`).
- Vector: si n8n se compromete (historial de CVE de RCE en n8n; el contenedor está en `datos` y en `salida`), el atacante puede intentar autenticarse como `postgres`, `registry_admin`-login u `ops_reader` contra `db:5432`. Las claves son ≥24 caracteres (init lo exige), así que el riesgo práctico es bajo, pero el comentario del archivo dice «TCP: sólo n8n» y la regla no lo impone.
- Test que lo reproduce (bats, `tests/isla/10_compose.bats`, estático):
  ```bash
  @test "pg_hba no deja al superusuario entrar por TCP" {
    run grep -E '^host\s+all\s+(all|postgres)\s' isla-control/db/pg_hba.conf
    [ "$status" -ne 0 ]   # hoy encuentra la línea 22
  }
  ```
- Arreglo sugerido: reemplazar la línea 22 por `host <n8n_db> <n8n_app> samenet scram-sha-256`, `host hefesto_registry n8n_writer samenet scram-sha-256`, `host hefesto_registry <admin_login> 127.0.0.1/32 scram-sha-256` y `host all all all reject`.

### [BAJA] R4 Llaves foráneas consultadas por el portal sin índice
- Categoría: rendimiento
- Dónde: `migraciones/0001_esquema.sql:428-429` (`one_time_charges.tenant_id`, `prospect_id`), `:448` (`payments.prospect_id`), `:590-591` (`provisioning_steps.tenant_id`/`run_id`, salvo que exista un UNIQUE no leído), `:501` (`referrals.referrer_tenant_id`). PostgreSQL no indexa FK solo.
- Vector: las vistas `v_portal_one_time_charges`, `v_portal_prospect_payments` y `v_portal_provisioning` filtran por esos campos; con pocos tenants no se nota, con miles son seq scans por petición del portal (y `statement_timeout = 5s` de `portal_reader` los convertiría en errores).
- Test que lo reproduce (bats):
  ```bash
  @test "v_portal_one_time_charges usa índice por tenant" {
    run psql_super -Atc "EXPLAIN SELECT * FROM registry.v_portal_one_time_charges WHERE tenant_uuid = gen_random_uuid()"
    [[ "$output" != *"Seq Scan on one_time_charges"* ]]
  }
  ```
  (requiere `SET enable_seqscan = off` o datos suficientes para que el planificador elija el índice.)
- Arreglo sugerido: migración nueva con `CREATE INDEX` sobre esas columnas (parciales `WHERE … IS NOT NULL` en las anulables).

## Por confirmar
- Verificación de firma y anti-reenvío de los webhooks públicos (`Caddyfile:33` — Flow por segmento de 8–64 caracteres y el puente WooCommerce/Chatwoot por UUID de tenant): la puerta solo filtra forma; la autenticación real está en los workflows de `hefesto-bundle`. Si el puente no verifica la firma del origen (WooCommerce manda `X-WC-Webhook-Signature`, Chatwoot no firma por omisión), cualquiera que conozca un UUID de tenant puede inyectar eventos. Revisar en `hefesto-bundle`.
- `N8N_PROXY_HOPS: "2"` (`docker-compose.prod.yml:150`): correcto si la cadena es exactamente vps-ingress → Caddy; si hay un salto más o menos, n8n tomaría una IP de `X-Forwarded-For` falsificable (afecta a cualquier throttle por IP en n8n).
- Que los respaldos (`peer` por socket) se cifren antes de salir del host: no está en este repo.

## Lo que está bien (breve)
- Contenedores `read_only`, `cap_drop: ALL`, `no-new-privileges`, imágenes fijadas por digest, límites de CPU/memoria/pids; todo publicado solo en la IP del puente.
- `pg_hba` sustituye el `trust` local de la imagen; `portal_reader` solo por socket y solo a `hefesto_registry`, sin TLS justificado por estar en el mismo host.
- Caddy filtra sobre la URI cruda (cierra el bypass por `%2e%2e`), solo POST, cuerpo acotado, y la puerta interna exige la forma de la firma HMAC.
- n8n endurecido: sin nodos Code/ExecuteCommand/SSH/archivos, lista blanca de nodos, `N8N_BLOCK_ENV_ACCESS_IN_NODE`, sin paquetes de comunidad.
- Init: claves por `\getenv` (no en la línea de comandos), validación de nombres, revocación de logins humanos retirados, `CONNECT` fuera de `PUBLIC`.
- Dinero inmutable por triggers, un pago pendiente por fase (índices únicos parciales), auditoría encadenada con hash y ancla externa, GRANT por columna que saca la PII de `ops_reader`/`registry_admin`. Sin secretos en el árbol ni en el historial.
