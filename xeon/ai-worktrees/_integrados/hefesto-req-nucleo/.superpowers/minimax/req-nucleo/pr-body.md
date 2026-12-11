## Qué trae

Núcleo de dominio del módulo `requerimientos` (carril R2 del spec `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md`), en `presets/modulos/requerimientos/`:

- Seis migraciones portables (`req_correlativos`, `req_requerimientos`, `req_versiones`, `req_clarificaciones`, `req_trazas`, `req_eventos`), probadas en MariaDB 11 y PostgreSQL 17.
- Modelos y enums. Aislamiento por tenant con global scope que falla cerrado, más un test de IDOR entre tenants. Correlativo `REQ-YYYY-NNNN` por tenant y año, reservado con `FOR UPDATE`.
- `ValidadorTransiciones` (adaptador sobre `hefesto.statemachine/v1`) más la máquina del requerimiento. Pasa los 21 casos de conformidad y las 11 máquinas inválidas de `feature/sm-contrato`.
- `ProbanzaRequerimientoService`: sello SHA-256 sobre JSON canónico, verificación y adendas N.x que no tocan la versión sellada.
- `RequerimientoTransiciones`:
  - No se puede aprobar mientras haya clarificaciones bloqueantes pendientes.
  - La emergencia exige MFA reciente y motivo, y vence a las 24 h.
  - La bitácora es append-only y guarda la IP solo como HMAC.
  - El comando `requerimientos:vencer-emergencias` corre cada 5 minutos.
- `RequerimientoPolicy`: acotada al tenant. Nadie puede borrar, y lo sellado se cambia solo por adenda.

Los tests viven en `tests/Generador/Modulos/Requerimientos/` (no viajan a los proyectos generados). Son 38 en total.

## Pendiente (fuera de este PR)

- `manifest.json` y `module verify`/`module add` (carril `import-ir-contrato`).
- Reemplazar el adaptador por `TransitionValidator` (carril `sm-php`).
- `tests/Feature/MigracionesPortablesTest.php::tablasDe()` usa `getTableListing()` sin esquema. En MariaDB eso lista todas las bases, así que da un falso rojo cuando `sistema_test` tiene tablas. No se corrige acá.
- `viewAny` deja listar a quien tiene `create_requerimiento`. El panel (R5) debe filtrar por `solicitante_id`.

Revisión: Opus, ronda 2 APROBADO.
