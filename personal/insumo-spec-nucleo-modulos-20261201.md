# Insumo para specs de módulos de negocio en el núcleo (cotizaciones, POS)

Fecha: 2026-12-01 · Entidad: Hefesto · Solo lectura. Repo: `~/Dev/personal/hefesto-scaffold`.
Refs: `origin/develop` = `a62d497a` (R); `feature/req-nucleo` = `94ed15a7`; `feature/scaffold-import` = `61c0f551`.
Citas `ref:ruta`. Lo que no verifiqué lo marco **[I]** (inferencia). No ejecuté nada.

## 0. Lo esencial antes de escribir

1. **`origin/develop` no tiene ningún módulo de negocio ni tenant.** `git grep tenant R -- app database/migrations` da 0 hits.
   Clientes, catálogo, caja, PDF y cotización no existen (confirma `~/Dev/reports/personal/mvp-a-nucleo-inventario-20261201.md` §0).
2. **La spec de «piezas comunes» de dev-2c aún no existe**: `feature/nucleo-piezas-comunes-spec` (worktree
   `~/ai-worktrees/hefesto-piezas-comunes`) está en `a62d497a`, sin commits ni archivos. Lo más cercano es la tabla P1–P8
   del inventario (`mvp-a-nucleo-inventario-20261201.md` §2.1, citada en §4 abajo). Alinear con dev-2c antes de fijar nombres.
3. **Hay dos formatos de módulo incompatibles entre sí** (`req-nucleo` a mano; `veterinaria` generado por `import`) y dos
   formas de tenant distintas. La spec debe elegir una (§1.4).
4. **PHP no llama a Rust.** Paridad por vectores con un port PHP nativo (`packages/hefesto-php`); Wasm solo para navegador.
   El port PHP **no tiene** `dte`, `indices`, `merkle`, `vault` (§2.1).
5. **El spec paraguas «plataforma unificada»** ya fija contratos de catálogo, órdenes, derechos, aceptaciones y cobro
   (`feature/plataforma-unificada-spec`, §4). Un módulo de negocio no debe redefinirlos.

## 1. Formato de módulo `presets/modulos/<slug>/`

### 1.1 `requerimientos` (feature/req-nucleo, a mano)

```
presets/modulos/requerimientos/
├── README.md
├── config/requerimientos.php
├── database/migrations/0001_create_req_correlativos_table.php … 0006_create_req_eventos_table.php
├── resources/statemachine/requerimiento.machine.json     (hefesto.statemachine/v1)
└── src/                                                   (namespace Hefesto\Modulos\Requerimientos\)
    ├── RequerimientosServiceProvider.php
    ├── Models/ Policies/ Enums/ Excepciones/
    ├── Maquina/ (MaquinaRequerimiento, ValidadorTransiciones, ValidadorMaquinaJson)
    ├── Transiciones/ (RequerimientoTransiciones, TransicionEjecutada, TransicionRechazada)
    ├── Tenancy/ (ResolutorDeTenant, TenantDesdeUsuario, TenantScope, TenantNoResuelto)
    ├── Probanza/ Codigos/ Consola/
tests/Generador/Modulos/Requerimientos/*Test.php + Arranque.php   (tests NO viajan al proyecto)
```

- Sin `preset.json`: el registro de presets lo ignora (`feature/req-nucleo:presets/modulos/requerimientos/README.md`).
  Vive bajo `presets/`, que no viaja a los proyectos generados.
- Migraciones numeradas `NNNN_create_<prefijo>_<tabla>_table.php`, orden topológico por FK, **portables MariaDB y PostgreSQL**;
  el provider NO las carga: «en un proyecto se copian a `database/migrations`» (README, tabla Layout).
- Provider: `mergeConfigFrom`, `singletonIf(ResolutorDeTenant::class, TenantDesdeUsuario::class)`, `bindIf(ValidadorTransiciones::class, …)`,
  `Gate::policy`, comando y `Schedule` (`RequerimientosServiceProvider.php`, `register()`/`boot()`).
- Tenant: interfaz `ResolutorDeTenant::tenantActual(): ?string`; `TenantScope` falla cerrado (`whereRaw('1 = 0')` sin tenant).
- Máquina: JSON `hefesto.statemachine/v1` con `allowedRoles`, `requiresStepUpMfa`, `auditReasonRequired`, `emitEvent`.
  **Pero** valida con su propio `ValidadorMaquinaJson` (254 líneas), no con `Hefesto\StateMachine\TransitionValidator`;
  el README lo deja como pendiente («reemplazar … por un adaptador sobre `TransitionValidator`, carril `sm-php`»).
- **Pendiente declarado**: `module add` y su `manifest.json` (README «Pendiente»). Spec de origen:
  `feature/req-nucleo:docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md`; plan: `.superpowers/minimax/req-nucleo/plan.md`.
- Tests: Pest, con `Arranque::preparar()` propio (autoload del módulo + provider + migra y envuelve en transacción);
  `vendor/bin/pest tests/Generador/Modulos/Requerimientos`. Fixtures `tests/Generador/fixtures/statemachine/{conformance,invalid-machines}.json`.

### 1.2 `veterinaria` (feature/scaffold-import, PR #141, generado por `scaffold import`)

```
presets/modulos/veterinaria/
├── manifest.json            (slug, version, ir_sha256, generador "scaffold-import/1", requires_presets, arcop{}, archivos{ruta: sha256})
├── modulo.ir.json           (fuente de verdad: schemas/ir/modulo-ir-v1.schema.json)
├── modulo.tsp               (vista TypeSpec derivada)
├── app/Modulos/Veterinaria/{Models,Policies,Scopes/AlcanceDeTenant.php,Concerns/HashDeBusqueda.php,Http/Middleware/FijarTenantEnPostgres.php}
├── app/Filament/Resources/Modulos/Veterinaria/{Paciente,AtencionClinica}Resource(+Pages)
├── data-py/veterinaria/{__init__,models,router,schema_polars}.py     (solo si el proyecto tiene data-py)
├── database/migrations/0001_create_vet_pacientes_table.php, 0002_create_vet_atenciones_table.php
└── tests/Feature/Modulos/Veterinaria/{MigracionesTest,ModuloTest}.php
```

- Namespace `App\Modulos\<Modulo>\…` (vive en el árbol `app/` del proyecto), a diferencia de `Hefesto\Modulos\…` de requerimientos.
- Todo es **generado y verificado byte a byte**: `module verify` compara cada archivo con el SHA-256 de `manifest.json`;
  «no editar a mano» (cabecera de cada archivo, `Paciente.php`).
- Entidad: `HasUuids`, `SoftDeletes`, tabla con prefijo (`vet_`), `tenant_id` uuid, PII `text` + `*_hash char(64)` indexado,
  `EncryptedSeguro` en `casts()`, constantes `ARCOP`, `HASH_DE_BUSQUEDA` (`rut_cl`, `phone_cl`), `VALORES`, `TRANSICIONES`
  (`Paciente.php`). RLS de Postgres en la migración (`ENABLE/FORCE ROW LEVEL SECURITY`, política con `current_setting('app.tenant_id')`).
- **La máquina de estados está como constantes PHP** (`ESTADOS`, `TRANSICIONES`, `puedeTransicionar`), no como
  `*.machine.json` ni con `hefesto-statemachine`.
- `AlcanceDeTenant` toma `tenant_id` del **usuario autenticado** (`Auth::user()->tenant_id`) y falla cerrado; pero `User` en develop
  no tiene `tenant_id` (R:app/Models/User.php, sin hits).

### 1.3 Cómo se habilita o genera

| Acción | Comando / mecanismo | Fuente |
|---|---|---|
| Generar un módulo desde un origen (SQL, Prisma, Django, OpenAPI…) | `scaffold import <origen> [--slug --name --module-version --dry-run --solo-ir --desde-ir=modulo.ir.json --reemplazar --json]` | `scaffold-import:generador/Consola/ComandoImport.php:40-49` |
| Listar / verificar / instalar | `scaffold module {list\|verify\|add} <slug> --proyecto=<ruta> [--json]` | `scaffold-import:generador/Consola/ComandoModule.php:33-62` |
| Qué hace `module add` | exige módulo íntegro, árbol git limpio, copia por manifiesto; migraciones → `database/migrations/<fecha>_<slug>_<NNNN>_create_<tabla>_table.php`; `app/` y `tests/` tal cual; `data-py/` solo si existe; `modulo.tsp`/`modulo.ir.json` se quedan en el preset; mismo `version` ya instalado = no-op, otra versión = error («no actualiza»); registra en `Meta` del proyecto | `ComandoModule.php:183-260` |
| Módulo a mano (`requerimientos`) | **no hay `module add`**; el manifiesto de import exige `generador: "scaffold-import/1"` | README de req-nucleo |
| Habilitar en runtime | **no hay registro automático**: el provider de `requerimientos` hay que registrarlo; en veterinaria el Resource Filament vive en `app/` y Filament lo descubre | **[I]** no vi un `ModuleManager` |

### 1.4 Decisión que la spec debe tomar

Tres puntos que hoy divergen y que un módulo de negocio hereda: (a) `Hefesto\Modulos\X\` + provider (a mano) vs `App\Modulos\X\` generado;
(b) tenant por `ResolutorDeTenant` inyectable vs `Auth::user()->tenant_id` + RLS Postgres; (c) máquina JSON vs constantes PHP.
El spec paraguas pide que el valor del tenant sea un **ULID de organización emitido por Central** y deja el nombre de columna libre
(`plataforma-unificada-design.md` §5.2, C3). Recomendación **[I]**: módulo a mano al estilo `requerimientos` (con provider, `ResolutorDeTenant`,
máquina JSON + `HasDeclarativeStateMachine`), y que `import` solo genere lo mecánico.

## 2. APIs públicas del núcleo en `origin/develop`

### 2.1 Crate `hefesto-chile` (`core-rs/crates/hefesto-chile/src/`) y cómo lo llama PHP

**Sin E/S ni `unsafe`; todo en pesos CLP enteros (`i64`), cantidades en milésimas, tasas en puntos base** (`core-rs/README.md`, «La regla de hefesto-chile»).

| Módulo | API pública (Rust) |
|---|---|
| `rut.rs` | `clean`, `normalize`, `format`, `compute_dv(body)->Option<char>`, `validate`, `validate_strict`, `MAX_BODY_DIGITS=10`, `struct Rut` (`FromStr`; `body()`, `dv()`, `canonical()`, `dotted()`), `RutError` |
| `iva.rs` | `IVA_BPS=1900`, `from_net(net, rate_bps)->Result<Breakdown,AmountError>`, `from_gross(total, rate_bps)`, `Breakdown`, `AmountError` |
| `dte.rs` | `enum DteType` (33, 34, 39, 41, 43, 46, 52, 56, 61, 110–112; `code()`, `is_exempt_only()`), `Totals{net,exempt,vat,total,rate_bps}`, `check_totals(kind,&Totals)->Vec<TotalsError>`, `check_totals_with_mode(..., AmountsMode)`, `GROSS_VAT_TOLERANCE=1`. **Solo cuadratura**, no emite ni firma |
| `sale.rs` | `line_total(unit_price: i64, quantity: Decimal)`, `breakdown_from_gross_lines(lines, rate_bps)`, `allocate(total, weights)->Result<Vec<i64>,AllocationError>` (reparto por mayor resto) |
| `checkout.rs` | `line_total_milli(unit_price, quantity_milli)`, `sale_totals(&[i64], discount)->SaleTotals{subtotal,discount,total}`, `check_payments(total,&[tenders])`, `change_due(total, received)`, `portion(amount, part_milli, whole_milli)`; errores `SaleTotalsError{Negative,Overflow,DiscountExceedsSubtotal}`, `PaymentError` |
| `indices.rs` | `to_clp(amount: Decimal, unit_value: Decimal)->i64` (UF/UTM; el valor del día entra como parámetro) |

**Cómo lo llama PHP: port PHP nativo, no FFI ni Wasm.** `packages/hefesto-php/README.md:7`: «No hay FFI, extensión nativa ni Wasm: es código
PHP … atado al crate por los vectores canónicos `core-rs/vectores/v1/*.json`»; `docs/superpowers/arquitectura/nucleo-v6.md:482`: «hoy no hay llamada de PHP a Rust»
(el puente FFI L8 está «no construido», `nucleo-v6.md:634`). Paquete `hefesto/php` (`packages/hefesto-php/composer.json`: PHP `^8.4`, `illuminate ^13`):

| Clase PHP | Métodos (estáticos) |
|---|---|
| `Hefesto\Chile\Rut` | `parse`, `tryParse`, `clean`, `normalize`, `format`, `validate`, `validateStrict`, `computeDv`; instancia `body/dv/canonical/dotted` |
| `Hefesto\Chile\Iva` | `fromNet(int $net, int $rateBps=1900): Breakdown`, `fromGross(...)`; `IVA_BPS` |
| `Hefesto\Chile\Sale` | `breakdownFromGrossLines(array $lineTotals, int $rateBps)`, `allocate(int $total, array $weights): array`, `mulDivRem` |
| `Hefesto\Chile\Checkout` | `lineTotal(int $unitPrice, int $quantityMilli)`, `saleTotals(array, int $discount): SaleTotals`, `checkPayments`, `changeDue`, `portion`; `MILLI=1000` |
| Errores | `Hefesto\Core\NucleoException(NucleoError::…)` (p. ej. `NegativeAmount`, `Overflow`) |

- **No existe port PHP de `dte` (cuadratura), `indices` (UF/UTM), `merkle`, `vault`, `aead`**: `src/Chile/` solo trae Breakdown, Checkout, Iva, Rut, Sale, SaleTotals.
  Para cotizaciones en UF o cuadratura DTE habría que portarlos con vectores, o llamar al Wasm (`@hefesto/core-wasm`, solo front).
- **La raíz `hefesto/scaffold` NO depende de `hefesto/php`** a propósito (`phpstan.neon`, bloque `ignoreErrors`: `PaqueteDelNucleoNoViajaTest`: «el composer.json viaja y `packages/` no»).
  Un proyecto generado necesita declarar `hefesto/php` explícitamente **[I: no vi el aplicador que lo haga]**.
- Provider: `Hefesto\Core\NucleoServiceProvider` registra `KeyRing`, `BlindIndex`, `StepUpMfaGate` (falla cerrado, `DenyAllStepUpMfaGate`) y `ChileProvider` de Faker.
- Wasm: `core-rs/crates/hefesto-wasm-bindings/src/{chile,checkout,crypto,statemachine,bom}.rs`; preset `rust-wasm` copia el workspace pero **no** conecta Rust con Laravel salvo `config/hashing.php` (Argon2id).
- Además: `hefesto-bom` (expansión BOM y solver de carrito, útil para cotizaciones con composición) en `core-rs/crates/hefesto-bom/src/{expand,solve}.rs`.

### 2.2 `hefesto-statemachine`

- Rust: `validate_transition(machine_json, current_state, action, payload_json, context_json) -> Result<String, StateMachineError>`;
  `Machine::from_json`; `Context`, `Outcome`, `DenialCode`, `MIN_REASON_CHARS=10`, `MAX_INPUT_BYTES=1 MiB` (`core-rs/crates/hefesto-statemachine/src/{lib,model,validate}.rs`).
- Declaración: JSON `hefesto.statemachine/v1` con claves `format, machine (PascalCase), field, initial, states, final, transitions[]`;
  transición: `name, from[], to, guard[{field,op,value}], allowedRoles, requiresStepUpMfa, auditReasonRequired, emitEvent`
  (`packages/hefesto-php/src/StateMachine/Machine.php:26-30`). Ejemplo completo: `feature/req-nucleo:…/requerimiento.machine.json`;
  más fixtures `tests/Generador/fixtures/statemachine/*` y `schemas/statemachine/` (según `CLAUDE.md` de R).
- PHP: `Hefesto\StateMachine\{Machine::fromFile/fromJson, TransitionValidator::validate(Machine,$state,$action,array $payload,TransitionContext), TransitionContext(roles, mfaFresh, reason), TransitionResult, TransitionDenied, StateTransitioned}`.
  Trait `HasDeclarativeStateMachine` (`stateMachinePath()` abstracto; `canTransition(action, ctx)`; `transition(action, ctx)` atómico: transacción + UPDATE condicionado al estado de origen + evento `StateTransitioned` after-commit). Filament: `StateMachineActions::for(Model::class, Closure $contextResolver)` genera las acciones (motivo, confirmación, step-up).
- Lo usa quien: modelo Eloquent con el trait + JSON. Los módulos existentes **no lo usan aún** (§1).

### 2.3 `hefesto-crypto` y PII cifrada

- Rust (`core-rs/crates/hefesto-crypto/src/`): `vault` (`generate_dek`, `wrap_dek/unwrap_dek`, `password_kek`, `recovery_kek`, `seal_record/open_record/rotate_record`, `rewrap`, generaciones anti-rollback `check_generation/next_generation`);
  `blind_index::compute(key,key_version,context,value)->"v{n}:{hex}"` y `matches` (tiempo constante); `merkle::{leaf_hash, root, proof, verify}`; `aead::{seal,open}` (AES-256-GCM, `OVERHEAD=29`); `password`, `recovery`.
- PHP: **solo** `Hefesto\Crypto\BlindIndex` (`compute(context,value)`, `candidates(context,value)` para rotación, `matches`, `computeWith/matchesWith`) y `KeyRing(current, keys)` con `fromConfig(config('nucleo.blind_index'))`. Versiones de clave hasta 65 535.
- Columna PII cifrada: cast **`Hefesto\Shared\Casts\EncryptedSeguro`** (paquete `hefesto/laravel-shared`, `src/Casts/EncryptedSeguro.php`, `CastsAttributes<string|null,string|null>`).
  Patrón de veterinaria: columna `text` cifrada + columna `<campo>_hash char(64)` indexada para búsqueda exacta; `$hidden` los hashes (`scaffold-import:…/Models/Paciente.php`, migración 0001).
  Existe también `Privacidad\CifradoCast` y `CategoriasDatoCast` (`laravel-shared/src/Privacidad/`) **[I: no leí su semántica]**.
- Riesgo: hash de búsqueda de veterinaria (`HashDeBusqueda`, normalización `rut_cl`/`phone_cl`) y `BlindIndex` del núcleo son **dos mecanismos distintos**; elegir uno para P1 (clientes).

### 2.4 `app/Models/Persona.php` y `Privacidad/BuscadorDePersonas`

- `App\Models\Persona extends Model implements Hefesto\Shared\Privacidad\Contratos\TitularDeDatos`; SoftDeletes; fillable `nombre_completo, nombres, apellidos, tipo_documento, nro_documento, documento_acreditado, telefono, email, fecha_nacimiento, direccion`;
  columnas **generadas por la base** `nro_documento_norm`, `telefono_norm`; `scopePorDocumento(string)`. **No usa `EncryptedSeguro`** (campos en claro) y modela al «vecino» municipal:
  es una pieza heredada de Graneros (permitido portar, ver CLAUDE.md global, excepción 2026-11-23), no un cliente comercial. Limpiar muni (vecino/sector) antes de reutilizarla como P1.
- `App\Privacidad\BuscadorDePersonas implements BuscaTitulares`: `buscar(string $termino): array` (máx. 15), `encontrar(int|string $clave)`, `comoSeBusca(): string`.
- `App\Contracts\PersonaResolverInterface`: `findByRut`, `existsByRut`, `getSource`; DTO `App\DTOs\PersonaDTO`; impl. `Services/PersonaResolver/{Local,Api}PersonaResolver`.
- `TitularDeDatos` (laravel-shared): `titularNombre()`, `titularDocumento()`, `exportarDatosPersonales(): array`, `purgarDatosSensibles()`, `anonimizar()`, `camposRectificables()`, `fechaNacimientoTitular()`. **Todo modelo con datos de un titular (cliente) debería implementarla** para entrar al ciclo ARCOP.

### 2.5 Auditoría

- `spatie/laravel-activitylog ^4.12` (composer.json R). `App\Models\User` usa `LogsActivity`. Visor: `App\Filament\Resources\ActivityResource`
  (solo lectura, slug `auditoria`, grupo «Administración», permiso Shield `view_any_activity`) sobre `Spatie\Activitylog\Models\Activity`.
  Base reutilizable en `laravel-shared`: `Auditoria\{ActivityPolicy, RolePolicy, Pages\ListActivitiesBase}`.
- Para un módulo: añadir `LogsActivity` al modelo (la config de qué loguear es por modelo). **No hay bitácora sellada/HMAC en el núcleo**; existe en `laravel-shared` (`Privacidad\Bitacora`, `BitacoraInmutable`, `BitacoraEnBaseDeDatos`, `InmutabilidadEnBaseDeDatos`) y el módulo Cumplimiento la extiende (spec §6–8).
- Permisos: Filament Shield (`bezhansalleh/filament-shield ~4.2.0`); CLAUDE.md de R obliga a registrar páginas/widgets nuevos en Shield.

### 2.6 Outbox

- Solo **dos** outbox y ninguno es genérico:
  1. Servidor: `App\Models\HeadlessRebuildOutbox` (tabla `headless_rebuild_outbox`; estados `pending/processing/delivered/failed`; campos `event_id, resource, action, record_key, payload, attempts, available_at, locked_at, delivered_at, delivered_channels, last_error`),
     job `Services/HeadlessApi/ProcessRebuildOutbox` (ShouldQueue), comando `RebuildOutboxCommand`. Sirve a «rebuild de sitio Astro/Cloudflare», no a eventos de negocio.
  2. Cliente móvil/offline: `packages/hefesto-mobile-ui/src/outbox/engine.ts`.
- Para eventos de dominio (`emitEvent` de la máquina → `StateTransitioned`) **no hay bus ni outbox transaccional** en develop. Si cotización→venta→DTE necesita entrega fiable, es pieza nueva (el spec DTE R2 define su propia cola/idempotencia: `ServicioDte`).

### 2.7 Ley 21.719 (ya existe, en paquetes, no en `app/`)

En `hefesto/laravel-shared` (`origin/develop`, tags v0.1.0/v0.2.0; composer R pide `^0.1`, `laravel-ui` pide `^0.2`: ver §5 riesgo de versiones):

| Capacidad | Pieza |
|---|---|
| Registro de tratamiento (RAT) | comando `privacidad:rat {--json}` (`Privacidad/Console/ExportarRatCommand.php`); modelos `Finalidad`, `Encargado`, `BaseLicitud`, `CategoriaDato` |
| Export al titular | `ExportacionDeDatos::paraTitular(TitularDeDatos)`, `paraSolicitud(Solicitud)`, `comoJson(...)`; `Ciclo/EntregaDeCopia` |
| Supresión / ARCOP | `Supresiones`, `EvaluacionDeSupresion` (`SupresionNoProcede`, retención legal), `PropagaSupresion::propagar(TitularDeDatos,string $documento)`, `PropagaRectificacion`, `Rectificaciones`, `Solicitudes`, `PlazoLegal`, `TipoDeSolicitud`, `Bloqueos` |
| Consentimientos, brechas, retención | `Consentimientos`, `Brechas`, `AplicarRetencion` + `privacidad:aplicar-retencion` |
| Evidencia | contrato `RegistroDeEvidencia::registrar(evento, datos, ?Model titular)` |
| Panel | `hefesto/laravel-arcop-panel` (Blade, Laravel 12/13) y plugin Filament `PanelArcopPlugin` + `SolicitudResource` en `hefesto/laravel-ui` |
| Diagnóstico | `privacidad:diagnostico` |

- El módulo `import` declara en `manifest.json` un mapa `arcop` por campo (`exportable`, `erasable: anonymize|purge|retain_legal`) — **ese es el contrato por campo que un módulo debe aportar** (`veterinaria/manifest.json`, constante `ARCOP` del modelo).
- Spec Cumplimiento (`feature/cumplimiento-spec`) amplía a bitácora sellada, controles e incidentes; hoy solo borrador sin código.
- Un módulo de negocio debe: implementar `TitularDeDatos` en su entidad-persona (cliente), declarar `ARCOP` por campo, registrar su `Finalidad` y base de licitud, y definir retención tributaria (documentos DTE/boletas tienen retención legal; **no anonimizables** sin tratarlo: señalar en la spec).

## 3. Frontend

### 3.1 Preset `inertia-react` (`R:presets/inertia-react/`, doc `R:docs/FRONTEND-INERTIA-REACT.md`)

- Se activa con `./scaffold new … --frontend=inertia-react` (aplicador `tools/aplicar-frontend-inertia-react.php`); **no es una rama del árbol base**: copia `archivos/`.
  Hoy es **solo la «consola de operador» bajo `/consola`**, no la app pública.
- Layout que añade: `routes/consola.php`; `app/Http/Controllers/Consola/{Escritorio,Eventos}Controller.php`; `app/Http/Middleware/{HandleInertiaRequests,SinCacheParaAutenticados}.php`;
  `app/Data/Consola/{EventoData,IndicadorData,UsuarioDeConsolaData}.php`; `app/Providers/TypeScriptTransformerServiceProvider.php`;
  `resources/views/consola.blade.php`; `resources/js/consola/{app.tsx, pages/*.tsx, components/ui/{Boton,Campo,Marco,Modal,Tabla,SelectorDeTema}.tsx, lib/{permisos,ruta,tema}.ts, types/{generated.d.ts,inertia.d.ts}}`; `vite.config.js`, `vitest.config.ts`, `tsconfig.json`; tests `tests/Feature/Consola/*`.
- Páginas: `resources/js/consola/pages/<Nombre>.tsx` renderizadas con `Inertia::render('<Nombre>', EventoData::collect(...)...)`; ruta con el trío `auth`, `sesion.acotada`, `mfa` (`routes/consola.php`, cabecera).
- **Tipos TS generados, nunca a mano**: `spatie/laravel-data` (`Data` classes) + `spatie/laravel-typescript-transformer`; el provider escribe `resources/js/consola/types/generated.d.ts` con `GlobalNamespaceWriter` (`TypeScriptTransformerServiceProvider.php:37-38`).
  Tests que lo garantizan: `PropsDeLaConsolaSonDataTest`, `TiposGeneradosAlDiaTest`, `PropsCompartidasSinPiiTest`. Regla: Eloquent nunca viaja a Inertia sin Data class (ver `EventoData::fromActivity`, que descarta `properties`/`causer_id`).
- Versiones (doc §8, 2026-09-11): `inertiajs/inertia-laravel ^3.3`, `tightenco/ziggy ^2.6`, `spatie/laravel-data ^4.23`, `spatie/laravel-typescript-transformer ^3.3`, `@inertiajs/react ^3.7`, `@inertiajs/vite ^3.7`, `react ^19.2`, `@vitejs/plugin-react ^6.1`, `vitest ^4.1`.
- PHPStan: `presets/inertia-react/archivos/app` entra al análisis, pero `Data/`, `TypeScriptTransformerServiceProvider.php` y `HandleInertiaRequests.php` van en `excludePaths` (paquetes no instalados en el scaffold); lo cubren los tests del proyecto generado.
- Regla global: nunca React dentro de Livewire/Filament; una página es Inertia completa o Blade/Livewire completa. Los POS/cotizador públicos irían como **app Inertia**; el backoffice como **Filament**.

### 3.2 `hefesto-laravel-ui` (paquete `hefesto/laravel-ui`)

- Provider `HefestoUiServiceProvider`: `Blade::anonymousComponentPath(resources/views/components, 'hefesto')` → componentes Blade anónimos con prefijo `hefesto` (`<x-hefesto::button>`, `data-table`, `kpi`, `modal`, `field`, `pii`, `calendar`, `agenda-horas`, `app-shell`, `empty-state`, `error-summary`, `formulario-tramite`, `otp-input`, …). Son **Blade/Alpine, no React**: no sirven en la app Inertia, donde hay componentes propios (`components/ui/*.tsx`).
- Filament: `Hefesto\Ui\Filament\HefestoPanel` (plugin de tema) + `resources/css/hefesto-ui-filament.css`, publicado con `vendor:publish --tag=hefesto-ui-filament` (script `post-update-cmd` de `composer.json` R). Para Filament requiere `filament/filament ^5.12.2` (R pide `^5.10.1`).
- Plugin ARCOP: `Filament/Privacidad/PanelArcopPlugin` + `SolicitudResource`.

## 4. Specs existentes relevantes (revisar todas las ramas)

`origin/develop` solo trae 2 specs: `2026-11-26-cierres-aceleracion-design.md` y `2026-11-26-motor-declarativo-design.md`. **Todo lo demás está en ramas:**

| Spec | Rama | Ruta | Relación |
|---|---|---|---|
| Plataforma unificada (paraguas: cuenta, panel, catálogo, derechos, órdenes) | `feature/plataforma-unificada-spec` | `docs/superpowers/specs/2026-11-30-plataforma-unificada-design.md` | Define Central, tenant ULID, OIDC, plan/derechos. Aprobadas D1–D8 (30-nov); solo D8b abierta |
| Contratos comunes (anexo) | ídem | `…-plataforma-unificada-contratos-design.md` | §1 catálogo de productos, §2 orden de alta, §4 aceptaciones, §5 **Derechos** (`Unavailable` se niega), §6 cobro mínimo (manda R1) |
| Cobro recurrente R1 (Oneclick+Fintoc) | `feature/cobro-dte-spec` | `…2026-11-29-cobro-recurrente-design.md` | Consume `ServicioDte`; solo spec |
| DTE intercambiable R2 | ídem | `…2026-11-29-dte-intercambiable-design.md` | Módulo `presets/modulos/dte`; puerto `EmisorDte` (adaptadores OpenFactura/Bsale/Falso); **consumidores usan `ServicioDte::solicitarEmision/Anulacion`**, no el puerto. **Es lo que POS necesita para boleta** |
| Cuenta de cliente U7 (preset `cuenta-cliente`) | `feature/cuenta-cliente-al-nucleo-spec` | `…2026-11-29-cuenta-cliente-al-nucleo-design.md` | Guard `customer`; hoy solo spec |
| Equipo e invitaciones U2 / errores y rescate U6 | `feature/nucleo-u2-u6-spec` | `…nucleo-equipo-e-invitaciones-design.md`, `…nucleo-errores-y-rescate-design.md` | Roles Dueño/Encargado/Vendedor, `SeatLimit` |
| Notificaciones in-app U1 | `feature/nucleo-notificaciones-inapp` | `…nucleo-notificaciones-inapp-design.md` | Para avisos de cotización enviada/aceptada |
| Módulo Cumplimiento | `feature/cumplimiento-spec` | `…2026-11-29-modulo-cumplimiento-design.md` | ARCOP, bitácora sellada, `Capacidades` |
| Módulo requerimientos | `feature/req-nucleo` (y `fabrica-f2-req-exportar`) | `…2026-11-26-modulo-requerimientos-design.md` | Define el formato de módulo y el patrón de tenant |
| Fábrica de MVP y catálogo de módulos | `feature/fabrica-f1-catalogo` / `fabrica-mvp-spec` | `…2026-11-28-fabrica-mvp-design.md` | «catálogo de módulos componibles»; `mvp.json`, `graduacion.json` |
| Hefesto Studio | `feature/hefesto-studio-spec` | `…2026-11-28-hefesto-studio-design.md` | Studio con tenant compartido + RLS |
| Servicios gestionados | `feature/servicios-gestionados-spec` | `…2026-11-30-servicios-gestionados-design.md` | Licencias: no copiar AGPL/GPL al núcleo |
| Motor declarativo (UI por manifiesto) | `origin/develop` | `…2026-11-26-motor-declarativo-design.md` | Manifiestos `*.ui.schema.json`, 3 dorados (`remate_cierre`, `onboarding_hogar`, `ficha_comercio`) |
| **Piezas comunes (dev-2c)** | `feature/nucleo-piezas-comunes-spec` | **vacía** (== develop) | Pendiente |
| spec-veterinaria / spec-arriendos | `feature/spec-veterinaria-nucleo`, `feature/spec-arriendos-nucleo` | vacías (== develop) | Otras sesiones en paralelo; coordinar |

**No existe spec** de clientes, catálogo, caja, PDF, cotizaciones ni POS. Material previo (informes, no specs):
- `~/Dev/reports/personal/mvp-a-nucleo-inventario-20261201.md` §2: **P1 clientes/contactos** (RUT, `EncryptedSeguro`+hash, tenant) · **P2 catálogo y precios** (IVA, listas por cliente) · **P3 pagos manuales y caja** (abono, reembolso, sesión de caja, cuadratura) · P4 inventario · P5 agenda · **P6 documento imprimible (PDF servidor)** · P7 importador estado JSON→tablas · **P8 ciclos de vida como máquinas**. Orden propuesto: P1+P8+P7, luego **Cotizaciones (M)**, luego **POS (L)**.
- Fuente de reglas de cotización: `mvp/cotizaciones-supabase-odoo` (estados Borrador→Enviada→Aceptada/Rechazada/Anulada, descuento por línea, impuesto configurable, vigencia, duplicar). Fuente POS: `~/Dev/personal/hefesto-pos` (`lib/pos.ts`, `advanced.ts`, `recovery.ts`; 3 suites de tests que pasan a casos de aceptación).
- `~/Dev/reports/personal/adecuacion-pos-spec-v2026.11.md` (14-nov, **desactualizado**: su arquitectura Astro+Wasm por REST precede a la decisión del paraguas, que pone el POS como isla Laravel; usar solo su radiografía del código).
- Ejemplo de cotización por BOM: `~/Dev/reports/personal/hefesto-scaffold-bom-quoter-cotizacion-riego-ejemplo.json`; cotizador existente `~/Dev/personal/hefesto-cotizador`.

Restricciones del paraguas que afectan a cualquier módulo de negocio (`plataforma-unificada-design.md`):
- §5.3: **el sistema de cliente de pago es una isla de un solo tenant** (una isla por organización); Central es el único multi-tenant. Un módulo de negocio corre en isla: su `tenant_id` es el ULID de la organización pero no hay mezcla de clientes en la base. Conviene que el aislamiento por filtro/RLS sea de defensa en profundidad y no el único control.
- §5.5 + anexo §5: topes/planes llegan por contrato de **Derechos** (se consultan, no viajan en el token). Un módulo no debe codificar límites propios (`SeatLimit`, topes de POS por plan).
- §5.2: login por OIDC contra Central (preset `cuenta-cliente` modo `ingreso: central`); rol del token: Dueño/Encargado/Vendedor.
- Dinero: pesos enteros y milésimas; **nunca float** (regla de `hefesto-chile`).

## 5. Convenciones

- **Nombres**: código, variables y commits en inglés según CLAUDE.md global, **pero el repo usa español en dominio** (`Paciente`, `Requerimiento`, `AlcanceDeTenant`, tablas `vet_pacientes`, `req_requerimientos`; mensajes de commit en español). Seguir el patrón vigente: clases y tablas del dominio en español con prefijo corto por módulo (`req_`, `vet_`, sugerir `cot_`, `pos_`), migraciones `NNNN_create_<tabla>_table.php`, namespace del módulo, `declare(strict_types=1)`, `final class` donde se puede.
- **Tests**: Pest 4 (`pestphp/pest ^4.7`, `pest-plugin-livewire ^4.1`, phpunit ^12). Módulos a mano: `tests/Generador/Modulos/<Modulo>/` con `Arranque`; módulos instalados: `tests/Feature/Modulos/<Modulo>/`. Rojo→verde por tarea. Paridad con Rust por **vectores** `core-rs/vectores/v1/*.json`. Desde un worktree: `tools/dev/test-aislado.sh <nombre> [args pest]` (`CLAUDE.md` R, «Cómo se comprueba»). Portabilidad MariaDB/PostgreSQL se prueba con `PORTABILIDAD_MARIADB_*` / `PORTABILIDAD_PGSQL_*`.
- **PHPStan**: nivel **8** con Larastan `^3.10` (`phpstan.neon`, `level: 8`); `paths: app, tools, generador, presets, presets/inertia-react/archivos/app`. Un módulo bajo `presets/` **entra al análisis** (por `paths: presets`).
- **Pint** (`laravel/pint ^1.13`).
- **Versiones** (`composer.json` / `package.json` de `origin/develop`): PHP `^8.4`; `laravel/framework ^13.0` (lock a 29-nov: v13.42.0 según spec U2); `filament/filament ^5.10.1` (v5.11.0 en lock); Livewire 4.4.8 (por spec U2, **[I]** no leí el lock); `filament-shield ~4.2.0`; `spatie/laravel-activitylog ^4.12`; `spatie/laravel-backup ^10`; `spatie/laravel-csp ^3.28`; `laravel/octane ^2.15`; `laravel/pennant ^1.26` (flags); `barryvdh/laravel-dompdf ^3.1` (**ya está: base natural para P6 PDF**); `hefesto/laravel-shared ^0.1`, `hefesto/laravel-ui ^0.1`, `hefesto/laravel-candados ^0.1` (dev).
  Node: `vite ^8.3.8`, `tailwindcss ^4.3`, `@tailwindcss/vite ^4.3.5`, `laravel-vite-plugin ^3.2.1`. Inertia 3 / React 19.2 solo al aplicar el preset (§3.1). Python solo `data-py`.
- **Riesgo de versiones**: la raíz pide `hefesto/laravel-ui ^0.1` pero `laravel-ui` develop exige `laravel-shared ^0.2` y `filament ^5.12.2`; hay una rama `feature/filament-5-12-2-seguridad`. Verificar con `composer.lock` antes de fijar versiones en la spec.
- **Seguridad/UX que la spec debe heredar** (reglas globales): PII con `EncryptedSeguro`, throttle/CSRF/idempotencia en endpoints públicos (`Http/Middleware/AccionIdempotente` de laravel-shared, útil para venta y emisión DTE), WCAG 2.2 AA, accesibilidad de la caja a 44×44.
- Flujo de trabajo: plan sellado en `.superpowers/minimax/<slug>/plan.md`; commit con `git commit --only -- <rutas>`; sin atribución a IA.

## 6. Huecos a resolver en las specs (resumen)

| # | Hueco | Dónde decidir |
|---|---|---|
| 1 | Formato de módulo único (`Hefesto\Modulos\` + provider vs `App\Modulos\` generado) y `module add` para módulos a mano | spec de dev-2c |
| 2 | Tenant: `ResolutorDeTenant` vs `Auth::user()->tenant_id`; `User` sin `tenant_id`; valor = ULID de Central | dev-2c + paraguas §5.2/§5.3 |
| 3 | Máquina de cotización/venta: JSON `hefesto.statemachine/v1` + `HasDeclarativeStateMachine` (recomendado) | cada módulo |
| 4 | Cliente (P1): `Persona` municipal (en claro) vs entidad nueva con `EncryptedSeguro` + hash; `BlindIndex` vs `HashDeBusqueda` | P1 |
| 5 | Port PHP faltante: `dte` (cuadratura), `indices` (UF/UTM para cotizar en UF) | pieza común o plan propio con vectores |
| 6 | Bus de eventos / outbox transaccional (cotización aceptada → venta → DTE → notificación) | pieza común; R2 define `ServicioDte`, U1 notificaciones |
| 7 | Retención legal de documentos tributarios frente a ARCOP `erasable` | cada módulo + Cumplimiento |
| 8 | PDF servidor (`dompdf` ya presente) y marca/plantilla por entidad (`entidad: hefesto`; nunca escudo ni formato muni) | P6 |
| 9 | Caja: cuadratura de efectivo y devoluciones sin referencia en `hefesto-chile` (solo `check_payments`, `change_due`, `portion`) | P3 |
| 10 | Licencias: no portar AGPL/GPL (Dolibarr, LibreDTE…) como código o esquema | inventario §3.1 |
