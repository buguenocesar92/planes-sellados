# Aislamiento por tenant

Qué aísla el portal, dónde, y qué queda por decidir.

## 1. Los datos del portal: aislamiento de aplicación

La base del portal es **MariaDB 11.8** (`DB_CONNECTION=mariadb`,
`docker-compose.yml`). MariaDB **no tiene Row-Level Security**: no existe una
barrera en la base que separe a un tenant de otro. El aislamiento lo pone la
aplicación, y por eso está en un solo lugar:

- `app/Models/Concerns/AcotadoAlTenant.php`: el scope `delTenant()` (y
  `delTenantUuid()`), que califica la columna `tenant_uuid`.
- Todo modelo cuya tabla tiene columna `tenant_uuid` usa el trait:
  `BrandDraft`, `BrandPreference`, `LogoGeneration`, `AssistantQuery`,
  `OutboundCommand`, `TenantMembership`.
- El `TenantContext` sale de la **membresía** del usuario
  (`app/Http/Middleware/ResolverTenantContext`), nunca de un parámetro del
  request: por eso un usuario no puede pedir el estado de otro tenant
  cambiando un uuid en la URL.

Estas pruebas lo vigilan:

- `AislamientoPorTenantTest` comprueba el scope existente y que ningún modelo con
  columna `tenant_uuid` se quede sin el trait.
- `AislamientoDeModelosTest` prueba el scope en los seis modelos y su falla
  cerrada ante un uuid inválido.
- `ConsultasPorTenantTest` exige que ninguna consulta filtre `tenant_uuid` a
  mano.
- `App/AislamientoEntreTenantsTest` cubre las vías HTTP que leen, siguen o
  modifican datos entre tenants.
- `N8n/CobroDeOtroTenantTest` impide que un comando de otro tenant mueva un
  pedido de Estudio.

### Qué pasa sin tenant

Las rutas dan 404 (`ResolverTenantContext::exigido`), `TenantContext` no se
construye sin uuid válido y `delTenantUuid()` con una entrada inválida devuelve
cero filas. Una consulta que **no** use el scope devuelve todo; por eso existe
la prueba de arquitectura que prohíbe los `where` de `tenant_uuid` escritos a
mano.

`studio_requests` (`owner_tenant_uuid`) y `uploads` (`owner_kind`/`owner_ref`)
no usan el trait: se acotan por `user_id` y por membresía
(`EstudioController::delUsuario`, `Upload::perteneceA`).

## 2. Los datos del registro: aislamiento en la base (propuesto)

El **registro** (`hefesto-registro`, otro repositorio) es PostgreSQL 17 y es
la fuente de verdad del estado de cada tenant (suscripción, pagos, alta). Ahí
sí se puede aislar en la base.

La propuesta está en `database/registry/politicas-rls.sql`, con el SQL
ejecutable. Tres cosas que se corrigieron sobre el borrador original, todas
verificadas en PostgreSQL 17.11 (contenedor desechable
`hefesto-portal-app-registry-test`, base de pruebas aparte, sin tocar
`hefesto_registry`):

1. **El RLS va en las tablas base, no en las vistas.** PostgreSQL rechaza RLS
   sobre vistas:
   ```
   ERROR:  ALTER action ENABLE ROW SECURITY cannot be performed on relation "v_portal_tenants"
   DETAIL:  This operation is not supported for views.
   ```
   La forma correcta es `ALTER TABLE registry.tenants ENABLE ROW LEVEL SECURITY`
   más `ALTER VIEW ... SET (security_invoker = true)` (PostgreSQL 15+), que es
   lo que hace que la política se aplique a **quien consulta** y no al dueño de
   la vista.
2. **La política falla cerrada.** `current_setting('app.tenant_uuid', true)::uuid`
   revienta con `invalid input syntax for type uuid: ""` cuando el parámetro
   quedó vacío. Con `nullif(current_setting(...), '')::uuid` devuelve cero
   filas.
3. **El precio del `security_invoker`:** `portal_reader` necesita SELECT en las
   tablas base que las vistas tocan (si no, `permission denied for table
   plans`). Eso cambia el modelo de permisos y deja columnas al alcance del
   rol que hoy no ve. El registro ya lo advirtió en su propio esquema.

Comprobado de punta a punta con dos tenants: con el tenant A declarado se ve
sólo A, con el B sólo B, y sin declarar ninguno, cero filas; con la política
desactivada, el mismo rol ve los dos.

### Lo que la propuesta no cubre

`v_portal_one_time_charges` queda aislada solo por el filtro del portal para
cobros únicos de tenants; cubrir también los cobros de prospectos requiere una
política propia. `v_portal_prospect_payments` es de prospectos y no tiene tenant
que declarar. `v_portal_catalog_plans` es el catálogo público de planes y no
contiene datos de tenant. Estas tres vistas están declaradas como `SIN
POLÍTICA` en `database/registry/politicas-rls.sql`.

El SQL **no está aplicado en ningún entorno**: hoy el aislamiento del registro
es solo el filtro `tenant_uuid = ?` del portal.

### Lo que el portal ya hace para que esto funcione

`PgRegistryReader` declara el tenant **por transacción** antes de cada lectura
con tenant (`set_config('app.tenant_uuid', ?, true)`; `SET LOCAL` no admite
parámetros). Hoy eso no cambia lo que se ve —las consultas ya filtran por
`tenant_uuid = ?`—: deja la puerta lista para el día que la política se
active, sin tocar el SQL de cada consulta.

El catálogo de planes y el listado de **todos** los tenants van sin tenant a
propósito.

### Lo que falta decidir (es del registro, no del portal)

- **El modelo de permisos**: dar SELECT en las tablas base, o rehacer las
  vistas para que no expongan más columnas de las que ya exponen.
- **El listado de todos los tenants** (`tenantsParaPanel()`): con la política
  puesta, `portal_reader` vería sólo el suyo. Ese camino necesita otro rol
  (`ops_reader` ya existe, sólo lectura, por VPN) o una política aparte. No se
  resuelve con un GUC que cualquiera pueda poner.
- **Cuándo se aplica**: el registro lo tiene anotado en su `PREGUNTAS.md`
  como decisión de la fase 4B.

El portal **no ejecuta** este SQL: su rol no tiene DDL sobre el registro.

## 3. La conexión al registro

- `REGISTRY_SSLMODE` vale `verify-full` por defecto en producción (`prefer` en
  desarrollo, donde el registro de pruebas no tiene TLS). Sin verificación del
  servidor, el tráfico —que incluye el estado de tenants y de pagos— viajaría
  sin que nadie compruebe contra quién está hablando.
- `REGISTRY_PASSWORD` es obligatoria en producción: sin ella el rol
  `portal_reader` no se autentica.
- En producción, con cualquiera de las dos mal, **la aplicación no arranca**
  (`app/Support/Seguridad/ArranqueDeProduccion.php`,
  `tests/Feature/Arranque/RegistroEndurecidoTest.php`).

## 4. Lo que NO se hizo, y por qué

| Lo que pedía el plan | Qué se hizo |
|---|---|
| RLS sobre las tablas del portal | **Imposible**: la base es MariaDB, que no tiene RLS. El aislamiento es de aplicación (§1). |
| RLS del registro | Entregado como propuesta ejecutable y verificada, para que la aplique el dueño del registro (§2). El portal no tiene DDL ahí. |
| Reescribir las migraciones para que corran en PostgreSQL | **No**: la base del portal es MariaDB y las migraciones ya aplicadas no se tocan (reescribirlas rompe las instalaciones existentes sin ganar nada). La ruta PostgreSQL del portal es el REGISTRO, que tiene su propio repositorio y sus propias migraciones. |
| `hefesto/laravel-shared` para la auditoría | **Bloqueado**: `v0.2.0` no está publicada (los clones locales sólo tienen `v0.1.0`). Ver §5. |
