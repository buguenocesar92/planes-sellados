# hefesto-scaffold · req-nucleo (carril R2 del módulo requerimientos)

Fecha: 2026-11-27 · Rama `feature/req-nucleo` · PR #145 a develop · Revisión Opus: ronda 2 APROBADO (salida 0).

## Qué quedó

Está en `presets/modulos/requerimientos/`, bajo el namespace `Hefesto\Modulos\Requerimientos\`. Los tests están en `tests/Generador/Modulos/Requerimientos/` (38).

| Pieza | Ruta / clase |
|---|---|
| Migraciones | `database/migrations/0001…0006_create_req_*_table.php` (MariaDB 11 + PostgreSQL 17) |
| Modelos | `Models\Requerimiento`, `RequerimientoVersion`, `RequerimientoClarificacion`, `RequerimientoTraza`, `RequerimientoEvento` |
| Enums | `Enums\EstadoRequerimiento`, `CanalOrigen`, `EjeTecnico`, `TipoPregunta` |
| Tenant | `Tenancy\ResolutorDeTenant` (interfaz), `TenantDesdeUsuario`, `TenantScope` (falla cerrado), `TenantNoResuelto` |
| Correlativo | `Codigos\GeneradorDeCodigo::siguiente(tenant, fecha)` (`FOR UPDATE`) |
| Máquina | `resources/statemachine/requerimiento.machine.json`, `Maquina\ValidadorTransiciones` (Adapter), `ValidadorMaquinaJson`, `MaquinaRequerimiento`, `ResultadoTransicion`, `MaquinaInvalida` |
| Sello | `Probanza\ProbanzaRequerimientoService` (`snapshot`, `canonico`, `huella`, `sellar`, `verificar`, `crearAdenda`), `YaSellado`, `NoSellado`, `RequerimientoSellado` |
| Transiciones | `Transiciones\RequerimientoTransiciones::ejecutar($r, $accion, $actor, $motivo, $ip)` / `ejecutarComoSistema`, `payload()`; evento `TransicionEjecutada`; `TransicionRechazada($codigo, $detalle)` |
| Comando | `Consola\VencerEmergencias` → `requerimientos:vencer-emergencias`, cada 5 min, `lazyById(config('requerimientos.vencer_lote', 200))` |
| Policy | `Policies\RequerimientoPolicy` (`view_any_requerimiento`, `create_requerimiento`, `update_requerimiento`; delete siempre false) |
| Provider | `RequerimientosServiceProvider` (bindings, comando, schedule, policy) |

## Para los carriles siguientes

- **R4 (GitHub):**
  - Escuchar `TransicionEjecutada` con `transicion === 'construir'` para abrir la rama.
  - Escribir en `req_trazas` (`RequerimientoTraza`).
  - `desplegar` exige una traza con `github_pr_number` y `estado_ci === 'mergeado'`. Ejecutarlo con `ejecutarComoSistema($r, 'desplegar')`.
- **R5 (Filament):**
  - Usar `RequerimientoPolicy` y agregar los permisos Shield con esos nombres.
  - `Requerimiento::porVencer(24)` sirve para la alerta de emergencias.
  - `RequerimientoEvento` alimenta la línea de tiempo.
  - **La lista de un solicitante debe filtrarse por `solicitante_id`**: `viewAny` también deja pasar a quien tiene `create_requerimiento`.
- **R6 (API/portal):**
  - Crear con `Requerimiento::create` (tenant y código salen solos) y registrar las preguntas con `clarificaciones()->create`.
  - Avanzar con `RequerimientoTransiciones` (`analizar`, `aprobar`, `activar_emergencia` exige el gate `step-up-mfa`).
  - El comprobante sale de `ProbanzaRequerimientoService::verificar` y `versiones()`.

## Pendiente

- `tests/Feature/MigracionesPortablesTest.php::tablasDe()` (línea 71) usa `getTableListing()` sin esquema. En MariaDB eso lista todas las bases y da un falso rojo cuando `sistema_test` tiene tablas. Se reproduce sin el módulo, con `EscritorioTest`. No se corrigió en este carril.
- `manifest.json` y `module verify`/`add` (carril import-ir-contrato) y el `TransitionValidator` oficial (carril sm-php).
- El plan quedó versionado en `.superpowers/minimax/req-nucleo/plan.md` (forzado, porque `.superpowers/` está en el gitignore).
