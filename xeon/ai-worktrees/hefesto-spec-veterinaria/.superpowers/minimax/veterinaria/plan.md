# Plan: módulo `veterinaria` del núcleo (§1.5 de la expansión Hefesto)

Spec: `docs/superpowers/specs/2026-12-01-modulo-veterinaria-design.md` (revisión 2, commits `3bee0eb8` y `60e428a1` de
`feature/spec-veterinaria-nucleo`). Contrato §1.0: `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`
de `feature/nucleo-piezas-comunes-spec` `6783e35c`, anexos B, C y D (solo lectura). Entidad Hefesto, cuenta
`buguenocesar92`. Base del diagnóstico: `origin/develop` `a62d497a`.

**Dónde se construye.** No en esta rama de spec. Cuando la Tarea 0 pase sobre `origin/develop`, se crea
`feature/modulo-veterinaria` desde `origin/develop` en `~/ai-worktrees/hefesto-modulo-veterinaria`, se copia este plan a
`.superpowers/minimax/veterinaria/plan.md` de ese worktree, se commitea y se sella ahí (el estado del arquitecto se
indexa por la ruta del repo).

## Diagnóstico

**Lo que hay en la base (`a62d497a`).**
- `presets/modulos/` no existe. El molde de módulo escrito a mano es `presets/modulos/requerimientos/` de
  `origin/feature/req-nucleo` (`src/`, `database/migrations/000N_*`, `resources/statemachine/*.machine.json`, provider
  con `mergeConfigFrom`/`singletonIf`). Sus tests (`tests/Generador/Modulos/Requerimientos/Arranque.php`) registran el
  PSR-4 en runtime, corren `migrate:fresh --path=[database/migrations, <módulo>]` y abren una transacción por test; el de
  `comun` (plan `nucleo-comun`, Tarea 1, en `hefesto-piezas-comunes/.superpowers/minimax/nucleo-comun/plan.md:76-80`)
  repite el patrón y agrega `conTenant()`.
- Panel de un módulo: plugin Filament (`origin/feature/req-filament:presets/modulos/requerimientos/src/Filament/RequerimientosPlugin.php:28-31`)
  montado en las pruebas con `ArranquePanel` (`.../tests/Generador/Modulos/Requerimientos/Filament/ArranquePanel.php`):
  permisos Shield `view_any_<modelo>`, `Filament::getPanel('admin')->plugin(...)`, tenant controlado por el test.
  El panel es el `AdminPanelProvider` existente, ya con `->spa()` (`app/Providers/Filament/AdminPanelProvider.php:86`).
- Máquinas: `HasDeclarativeStateMachine::transition()` (`packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:48`)
  valida con `TransitionContext{roles, mfaFresh, reason}` (`TransitionContext.php:14-26`) y lanza `TransitionDenied`
  con `$e->result->code` ∈ `TransitionErrorCode` (`TransitionErrorCode.php:10-15`: `unknown_transition`,
  `invalid_from`, `role_denied`, `step_up_required`, `reason_required`, `guard_failed`). Despacha `StateTransitioned`
  (l.84) *after commit*. El esquema prohíbe estados finales en `from` (`schemas/statemachine/statemachine.schema.json:5`).
  `Machine` expone `machine`, `field`, `initial`, `states`, `final`, `transitions` (`Machine.php:38-43`).
- **`super_admin` salta cualquier Gate**: `config/filament-shield.php:32-42` registra `Gate::before` → `true`. Por eso
  el acceso clínico no es Gate sino `AccesoClinico` por rol (spec §0.6, §5.5).
- **Step-up MFA**: `app/Http/Middleware/TwoFactorAuthentication.php:42` solo guarda `auth.two_factor_verified`
  (booleano, sin hora). El módulo usa `auth.mfa_confirmado_en` (timestamp) y, mientras nadie lo escriba, rechaza las
  transiciones con step-up (falla cerrado; spec §8).
- Usuarios: `App\Models\User` usa `HasRoles` de spatie (`app/Models/User.php:18,23`) y tiene factory.
- Dependencias de composer ya presentes: `barryvdh/laravel-dompdf` (`composer.json:17`), `bezhansalleh/filament-shield`
  (:18), `filament/filament ^5.10.1` (:19), `hefesto/laravel-shared` (:20, `CifradoCast`), `spatie/laravel-activitylog`
  (:28), `pestphp/pest ^4.7` (:43). **No** está `spatie/laravel-data` en la raíz: los datos para el mostrador son una
  clase `readonly` simple (las Data classes del portal van al plan posterior).
- Pruebas: `phpunit.xml:31` fuerza `DB_DATABASE=sistema_test`; en local (sin docker por la pausa de carga) se corre con
  `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`. El CI tiene PostgreSQL 17 como servicio y las variables
  `PORTABILIDAD_PGSQL_*`/`PORTABILIDAD_MARIADB_*` (`.github/workflows/ci.yml:49-58,76-81`). El usuario `sistema` del
  servicio es `POSTGRES_USER`, o sea **superusuario**, que salta la RLS: las pruebas de RLS cambian a un rol sin
  privilegios con `SET LOCAL ROLE`.
- Índice ciego: `IndiceDeBusqueda` de `comun` solo normaliza `rut`, `correo` y `telefono` (plan `nucleo-comun`,
  Tarea 3, l.251-258) y lanza ante otro normalizador. El microchip y la IP necesitan su propio hash: el módulo usa
  `Hefesto\Crypto\BlindIndex::compute` (`packages/hefesto-php/src/Crypto/BlindIndex.php:14`) con el mismo `KeyRing`
  de `config('comun.indice')`.
- Registro 21.719: `#[Tratamiento]` está en `origin/feature/registro-21719:app/Privacidad/Registro/Tratamiento.php:25`
  (campos `campos, categoria, finalidad, baseLicitud, conservacion, destinatarios, medidas, formato`), `BaseDeLicitud`
  (`BaseDeLicitud.php:20-25`: `Contrato`, `ObligacionLegal`, `Consentimiento`, `InteresLegitimo`…) y el comando
  `registro:tratamiento --estricto --directorio= --namespace= --salida=` (`app/Console/Commands/RegistroTratamiento.php:30-35`).
  **No está en develop**: es precondición (Tarea 0).
- `#141` (`origin/feature/scaffold-import`) trae un fixture en `presets/modulos/veterinaria/` (`modulo.ir.json`,
  `"source_stack": "nodejs-prisma"`). Si entra con ese slug, ocupa la carpeta de este módulo: precondición D-141a.

**Lo que el módulo consume de §1.0 (todavía no está en develop; la Tarea 0 lo comprueba).**

| Pieza | Símbolos | Nombre supuesto (FQCN) |
|---|---|---|
| `comun` | tenant, índice, historial | `Hefesto\Modulos\Comun\Tenancy\{ResolutorDeTenant,PerteneceATenant,TenantNoResuelto}`, `…\Busqueda\TieneCamposBuscables`, `…\Estados\{HistorialDeEstados,Transicion}`, `…\ComunServiceProvider` |
| `comun` (V9) | `ExtensionesDeRecurso::registrar(string $recurso, string $punto, Closure $f)` | `Hefesto\Modulos\Comun\Filament\ExtensionesDeRecurso` |
| `nucleo-comun-rls` (V6) | `Rls::habilitar(string $tabla)`, `FijarContextoDeTenant`, `hefesto_tenant_actual()` | `Hefesto\Modulos\Comun\Rls\{Rls,FijarContextoDeTenant}` |
| `clientes` (V4, V7, V8) | `Cliente`, `FuenteDeDatosDelCliente`, `Clientes::registrarFuente()`, `unique(tenant_id, customer_id)`, `com_transiciones.actor_tipo`, `ClienteResource` | `Hefesto\Modulos\Clientes\Models\Cliente`, `…\Clientes\Privacidad\FuenteDeDatosDelCliente`, `…\Clientes\Clientes`, `…\Clientes\Filament\Resources\ClienteResource`; tabla `cli_clientes` |
| `agenda` (V1–V3) | `Recurso`, `Jornada`, `Servicio`, `Cita`, `Agenda::reservar(SolicitudDeReserva)`, `Disponibilidad::paraServicio`, `config('agenda.maquina_cita')`, `config('agenda.estados_que_bloquean')`, `ServicioResource`, página de agenda | `Hefesto\Modulos\Agenda\Models\{Recurso,Jornada,Servicio,Cita}`, `…\Agenda\{Agenda,SolicitudDeReserva,Disponibilidad}`; tablas `age_recursos`, `age_servicios`, `age_citas` |
| `importador` (P7, anexo B P6, anexo D P-7/P-8) | `Mapeador` (`formato()`, `dependeDe()`), `Importador::registrar(Mapeador)`, `importar:estado <archivo> --formato= [--ejecutar] [--seudonimizar] [--aprobacion=] [--rut-invalido=prospecto]`, `imp_origenes`, `imp_corridas`, `version` alias de `schemaVersion` | `Hefesto\Modulos\Importador\{Importador,Mapeador}` |
| `documentos` (V5) | `Impresor::pdf(string $vista, array $datos, ?string $urlQr = null): PdfGenerado{bytes, sha256}`, `ArchivoEmitido` (`origen` morph, `ruta`, `sha256`, `emitido_en`) | `Hefesto\Modulos\Documentos\Impresion\{Impresor,PdfGenerado}`, `…\Documentos\Models\ArchivoEmitido` |

**Regla de ajuste de nombres.** Si al construir el FQCN real de un símbolo de la tabla (o el nombre de una tabla de
otra pieza) difiere del supuesto, el constructor ajusta **solo** los `use` y los nombres de tabla en código y tests, y
lo anota en el commit. Si difiere una **firma** o una semántica (parámetros, tipo de retorno, que `reservar` no reciba
una `SolicitudDeReserva`, que `Impresor::pdf` no devuelva bytes y sha256), se detiene: salida de bloqueo, sin inventar
un adaptador. El arquitecto re-planifica.

**Decisiones de este plan que la spec deja al constructor o que precisan la spec** [A]:
- Unicidad de vacunas aplicadas: columna `clave_unica string(200) nullable` que el modelo mantiene en `saving`
  (`"{mascota_id}|{nombre normalizado}|{Y-m-d}"` si `estado=aplicada`, si no `null`) con `unique(tenant_id, clave_unica)`.
  Es la misma forma en los tres motores (varios NULL no chocan) y evita SQL crudo; reemplaza la columna generada / el
  índice parcial de la spec §5.11.
- Los CHECK de la migración 011 del MVP pasan a validación en `EsquemaVacunacion::saving` (el schema builder no los
  hace de forma portable).
- Inmutabilidad de la bitácora en base: `REVOKE UPDATE, DELETE` por comando (spec §5.7), no trigger.
- RUT de la demo: fijos y ficticios (`11.111.111-1`, `22.222.222-2`, `12.345.678-5`); no hay faker chileno en develop.
- MVP leído en `35c7762` (la spec citaba `2e4411f`; las líneas citadas coinciden por muestreo).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Ningún caso llega al umbral de una regla de conveniencia del catálogo:
- **Strategy** no: el único `match` por tipo es el de `AccesoClinico` sobre la matriz de `config`, que es un dato y no
  una familia de algoritmos; la vigencia tiene 5 resultados de una sola fórmula, no estrategias intercambiables.
- **Observer** no: las transiciones ya usan el sistema de eventos de Laravel (`StateTransitioned` + listener de
  `comun`); la bitácora se llama explícitamente desde `LectorDeFicha` porque tiene que fallar cerrado, cosa que un
  observador asíncrono no garantiza.
- **Adapter** no: `FuenteDeDatosDelCliente` y `Impresor` son contratos de §1.0 que el módulo implementa o llama
  directamente; no hay una interfaz ajena que traducir. Si una firma real no calza, la regla es detenerse, no adaptar.

## Global

- Namespace `Hefesto\Modulos\Veterinaria\`, carpeta `presets/modulos/veterinaria/`, tablas `vet_*`, ULID, `tenant_id
  string(64)` indexado vía `PerteneceATenant`. Tests en `tests/Generador/Modulos/Veterinaria/` (namespace
  `Tests\Generador\Modulos\Veterinaria`).
- PHPStan nivel 8 completo, sin baseline nuevo ni `@phpstan-ignore`. Pint en las rutas del módulo y sus tests.
- Commits en español, `git commit --only -- <rutas>`, sin atribución a IA ni `Co-Authored-By`.
- Carga: no anidar `~/bin/carga-segura` dentro de los comandos de `verificar.sh`; **prohibido** subir
  `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`; nunca `pkill -f`; nada de docker en local.
  Si falta `vendor/`: `~/bin/carga-segura composer install --no-interaction --no-progress` una vez, fuera de las tareas.
- Prefijo de Pest local: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`. Las pruebas de PostgreSQL y MariaDB se
  saltan sin `PORTABILIDAD_*_HOST` y corren en el CI del PR.
- No se modifica ningún archivo de `presets/modulos/{comun,clientes,agenda,documentos,importador}`, `packages/` ni `app/` salvo lo
  que una tarea nombra. No se toca el arnés de revisión (`~/.claude/skills/**`).
- Lo que no está decidido aquí ni en la spec no lo decide el constructor: se detiene y lo reporta.

### Arnés de pruebas (se crea en la Tarea 1 y lo usan todas)

`tests/Generador/Modulos/Veterinaria/Arranque.php`, `final class Arranque`:
- `RUTA_MODULO = 'presets/modulos/veterinaria'`, `RUTA_MIGRACIONES = RUTA_MODULO.'/database/migrations'`,
  `MIGRACION_BITACORA = RUTA_MIGRACIONES.'/0012_create_vet_accesos_ficha_table.php'`.
- `TABLAS = ['vet_perfiles_tutor','vet_profesionales','vet_mascotas','vet_perfiles_servicio','vet_citas','vet_consultas','vet_enmiendas','vet_controles','vet_prescripciones','vet_esquemas_vacunacion','vet_vacunas','vet_accesos_ficha']`.
- `registrarAutoload()`: llama a `registrarAutoload()` del `Arranque` de `comun`, `clientes`, `agenda`, `documentos` e
  `importador` (cada pieza trae el suyo; la Tarea 0 lo comprueba) y agrega el PSR-4 `Hefesto\Modulos\Veterinaria\` → `src/`.
- `rutasDeMigracion(): list<string>`: `database/migrations` + `RUTA_MIGRACIONES` de las cinco piezas + la del módulo.
- `preparar()`: autoload; `config(['comun.tenant.modo' => 'fijo', 'comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('k', 32))], 'mfa.enabled' => false])`;
  registra los providers de las cinco piezas y `VeterinariaServiceProvider`; `migrate:fresh --path=rutasDeMigracion()`
  si falta `vet_mascotas`; prepara la conexión `bitacora` (abajo); abre la transacción de la conexión por omisión
  **igual que** `Illuminate\Foundation\Testing\DatabaseTransactions::beginDatabaseTransaction` (instancia
  `db.transactions` con un `DatabaseTransactionsManager` y `setTransactionManager`), para que los eventos *after commit*
  (`StateTransitioned`) se despachen dentro del test; en `beforeApplicationDestroyed` revierte y borra las filas de
  `vet_accesos_ficha` en `bitacora` con el query builder (no con Eloquent: el modelo es inmutable).
- Conexión `bitacora`: si el driver por omisión es `sqlite`, `database.connections.bitacora` = sqlite `:memory:` aparte
  y se corre `migrate --database=bitacora --path=MIGRACION_BITACORA` si falta la tabla; si no, copia de la configuración
  de la conexión por omisión (misma base, otra sesión). `config(['veterinaria.bitacora.conexion' => 'bitacora'])`.
- `conTenant(?string $tenant)`: `app()->instance(ResolutorDeTenant::class, …)` con una clase anónima.
- `conexionPortable(string $motor): ?string` (`'MariaDB'|'PostgreSQL'`), copia de `conexionDelModulo()` de
  `MigracionesDelModuloTest.php` de req-nucleo, con conexiones `vet_portabilidad_mariadb`/`vet_portabilidad_pgsql`;
  exige que la base termine en `_test`.
- `migrarEn(string $conexion)`: `migrate:fresh --database=$conexion --path=rutasDeMigracion() --force` si falta
  `vet_mascotas` en esa conexión.

`tests/Generador/Modulos/Veterinaria/Escenario.php`, `final class Escenario`, solo con las APIs reales de las piezas
(nunca `DB::table()->insert` sobre tablas de otro módulo). Firmas fijas:
- `usuario(string ...$roles): User` — `User::factory()->create()`, `Role::findOrCreate($rol, 'web')`, `assignRole`, `fresh()`.
- `tutor(array $atributos = []): Cliente` — `tipo=persona`, `nombre='Tutora Demo'`, `rut='11.111.111-1'`,
  `correo='tutora@demo.invalid'`, `telefono='+56911111111'`, mezclado con `$atributos`.
- `mascota(?Cliente $tutor = null, array $atributos = []): Mascota` — `nombre='Firulais'`, `especie=canino`,
  `raza='Mestizo'`, `sexo=macho`, `fecha_nacimiento='2024-01-15'`, `peso_kg=12.5`, `color='café'`, `microchip=null`,
  `esterilizado=false`; crea el tutor si no viene.
- `profesional(?User $usuario = null, string $rut = '12.345.678-5'): Profesional` — `Recurso` activo con jornadas
  de 08:00 a 20:00 los 7 días, y `Profesional(recurso_id, user_id, rut, registro_profesional='MV-0001')`.
- `servicio(Profesional $habilitado, int $duracion = 30, int $buffer = 0, bool $vacunacion = false): Servicio` —
  `Servicio` de agenda habilitado para el recurso del profesional + `PerfilServicio(bloque_vacunacion)`.
- `esquema(array $atributos = []): EsquemaVacunacion` — `especie=canino`, `nombre_vacuna='Óctuple'`, `dosis_numero=1`,
  `edad_minima_meses=2`, `intervalo_meses=1`, `refuerzo_meses=null`, `fuente='Esquema de ejemplo'`, `verificado=false`, `activo=true`.
- `consulta(Mascota $m, Profesional $p, array $a = []): Consulta` — textos de ejemplo, `fecha=now()`, `estado=abierta`.
- `prescripcion(Mascota $m, Profesional $p, array $a = []): Prescripcion` — `medicamento='Amoxicilina 250 mg'`,
  `dosis='1 comprimido'`, `via=oral`, `frecuencia='cada 12 horas'`, `duracion_dias=7`, `indicaciones='Con comida'`, `fecha=now()`.
- `vacuna(Mascota $m, Profesional $p, array $a = []): Vacuna` — `nombre_vacuna='Óctuple'`, `fecha_aplicacion=today()`, `estado=aplicada`.
- `conMfaReciente(): void` — `session(['auth.mfa_confirmado_en' => now()->getTimestamp()])`.
- `codigoDeRechazo(Closure $f): ?TransitionErrorCode` — ejecuta `$f`; devuelve `$e->result->code` de un `TransitionDenied`, o null.
- `accesos(): Builder` — `AccesoFicha::query()` (sobre la conexión `bitacora`, con el scope de tenant).

Comandos (siempre con la ruta completa; la compuerta indexa por tarea y comando literal):
- `V=bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria` es solo una abreviatura de
  lectura: en los pasos se escribe completo.
- PHPStan de cada tarea: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria <N> './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`.
- Pint de cada tarea: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria <N> './vendor/bin/pint --test presets/modulos/veterinaria tests/Generador/Modulos/Veterinaria'`.

## Tarea 0 — Precondición: las piezas de §1.0 y las dependencias fuera de §1.0 están en la base

No se implementa nada. Se crea solo el test. **Si sale rojo, la construcción se detiene** (salida de bloqueo) y se
reporta la lista de lo que falta; el constructor no escribe ninguna pieza ni un sustituto.

### Test — `tests/Generador/Modulos/Veterinaria/PrecondicionesTest.php`

```php
<?php

declare(strict_types=1);

/*
 * Tarea 0 del plan veterinaria. Si sale rojo, no se construye nada: falta una pieza de §1.0
 * (anexo C de 2026-12-01-nucleo-piezas-comunes-design.md) o una dependencia de fuera de §1.0.
 */

const VET_PIEZAS = [
    'comun' => ['presets/modulos/comun/src', 'tests/Generador/Modulos/Comun/Arranque.php'],
    'clientes' => ['presets/modulos/clientes/src', 'tests/Generador/Modulos/Clientes/Arranque.php'],
    'agenda' => ['presets/modulos/agenda/src', 'tests/Generador/Modulos/Agenda/Arranque.php'],
    'documentos' => ['presets/modulos/documentos/src', 'tests/Generador/Modulos/Documentos/Arranque.php'],
    'importador' => ['presets/modulos/importador/src', 'tests/Generador/Modulos/Importador/Arranque.php'],
];

const VET_SIMBOLOS = [
    'comun: PerteneceATenant' => ['presets/modulos/comun/src', '/\btrait\s+PerteneceATenant\b/'],
    'comun: ResolutorDeTenant' => ['presets/modulos/comun/src', '/\binterface\s+ResolutorDeTenant\b/'],
    'comun: TieneCamposBuscables' => ['presets/modulos/comun/src', '/\btrait\s+TieneCamposBuscables\b/'],
    'comun: HistorialDeEstados' => ['presets/modulos/comun/src', '/\btrait\s+HistorialDeEstados\b/'],
    'comun: ExtensionesDeRecurso' => ['presets/modulos/comun/src', '/\bclass\s+ExtensionesDeRecurso\b/'],
    'comun: ExtensionesDeRecurso::registrar' => ['presets/modulos/comun/src', '/static\s+function\s+registrar\s*\(\s*string\s+\$recurso\s*,\s*string\s+\$punto/'],
    'nucleo-comun-rls: Rls' => ['presets/modulos/comun/src', '/\bclass\s+Rls\b/'],
    'nucleo-comun-rls: Rls::habilitar' => ['presets/modulos/comun/src', '/static\s+function\s+habilitar\s*\(\s*string\s+\$tabla/'],
    'nucleo-comun-rls: FijarContextoDeTenant' => ['presets/modulos/comun/src', '/\bclass\s+FijarContextoDeTenant\b/'],
    'nucleo-comun-rls: hefesto_tenant_actual()' => ['presets/modulos/comun', '/hefesto_tenant_actual\s*\(/'],
    'clientes: Cliente' => ['presets/modulos/clientes/src', '/\bclass\s+Cliente\b/'],
    'clientes: FuenteDeDatosDelCliente' => ['presets/modulos/clientes/src', '/\binterface\s+FuenteDeDatosDelCliente\b/'],
    'clientes: registrarFuente' => ['presets/modulos/clientes/src', '/function\s+registrarFuente\s*\(/'],
    'clientes: unique(tenant_id, customer_id)' => ['presets/modulos/clientes/database/migrations', '/unique\(\s*\[\s*[\'"]tenant_id[\'"]\s*,\s*[\'"]customer_id[\'"]\s*\]/'],
    'clientes: com_transiciones.actor_tipo' => ['presets/modulos/clientes/database/migrations', '/actor_tipo/'],
    'clientes: el recurso Cliente consulta ExtensionesDeRecurso' => ['presets/modulos/clientes/src', '/ExtensionesDeRecurso::/'],
    'agenda: Agenda::reservar(SolicitudDeReserva)' => ['presets/modulos/agenda/src', '/function\s+reservar\s*\(\s*SolicitudDeReserva\b/'],
    'agenda: SolicitudDeReserva' => ['presets/modulos/agenda/src', '/\bclass\s+SolicitudDeReserva\b/'],
    'agenda: Disponibilidad::paraServicio' => ['presets/modulos/agenda/src', '/function\s+paraServicio\s*\(/'],
    'agenda: lockForUpdate al reservar' => ['presets/modulos/agenda/src', '/lockForUpdate\s*\(/'],
    'agenda: config maquina_cita' => ['presets/modulos/agenda/config', '/[\'"]maquina_cita[\'"]/'],
    'agenda: config estados_que_bloquean' => ['presets/modulos/agenda/config', '/[\'"]estados_que_bloquean[\'"]/'],
    'agenda: máquina común de cita' => ['presets/modulos/agenda/resources/statemachine/cita.machine.json', '/"en_atencion"/'],
    'agenda: los recursos consultan ExtensionesDeRecurso' => ['presets/modulos/agenda/src', '/ExtensionesDeRecurso::/'],
    'documentos: Impresor::pdf' => ['presets/modulos/documentos/src', '/function\s+pdf\s*\(\s*string\s+\$vista/'],
    'documentos: PdfGenerado' => ['presets/modulos/documentos/src', '/\bclass\s+PdfGenerado\b/'],
    'documentos: ArchivoEmitido' => ['presets/modulos/documentos/src', '/\bclass\s+ArchivoEmitido\b/'],
    'importador: Mapeador' => ['presets/modulos/importador/src', '/\binterface\s+Mapeador\b/'],
    'importador: Importador::registrar' => ['presets/modulos/importador/src', '/function\s+registrar\s*\(\s*Mapeador\b/'],
    'importador: dependeDe (anexo D P-8)' => ['presets/modulos/importador/src', '/function\s+dependeDe\s*\(/'],
    'importador: comando importar:estado' => ['presets/modulos/importador/src', '/importar:estado/'],
    'importador: --rut-invalido (anexo B P6)' => ['presets/modulos/importador/src', '/rut-invalido/'],
    'importador: version como alias de schemaVersion (anexo B P6)' => ['presets/modulos/importador/src', '/[\'"]version[\'"]/'],
    'hefesto/php: HasDeclarativeStateMachine' => ['packages/hefesto-php/src/StateMachine', '/\btrait\s+HasDeclarativeStateMachine\b/'],
    'hefesto/php: StateTransitioned con el modelo' => ['packages/hefesto-php/src/StateMachine/StateTransitioned.php', '/\$modelType\b/'],
    'registro 21.719: #[Tratamiento]' => ['app/Privacidad/Registro/Tratamiento.php', '/final\s+readonly\s+class\s+Tratamiento\b/'],
    'registro 21.719: registro:tratamiento' => ['app/Console/Commands', '/registro:tratamiento/'],
];

it('cada pieza de §1.0 tiene su código y su Arranque de pruebas', function (string $codigo, string $arranque) {
    expect(is_dir(base_path($codigo)))->toBeTrue("Falta {$codigo}")
        ->and(is_file(base_path($arranque)))->toBeTrue("Falta {$arranque}");
    expect((string) file_get_contents(base_path($arranque)))
        ->toMatch('/function\s+registrarAutoload\s*\(/')
        ->toMatch('/RUTA_MIGRACIONES/');
})->with(VET_PIEZAS);

it('el contrato expone el símbolo', function (string $ruta, string $regex) {
    $abs = base_path($ruta);
    expect(file_exists($abs))->toBeTrue("No existe {$ruta}");
    $archivos = is_dir($abs)
        ? iterator_to_array(new RecursiveIteratorIterator(new RecursiveDirectoryIterator($abs, FilesystemIterator::SKIP_DOTS)), false)
        : [new SplFileInfo($abs)];
    $hallado = false;
    foreach ($archivos as $archivo) {
        if ($archivo->isFile() && in_array($archivo->getExtension(), ['php', 'json'], true)
            && preg_match($regex, (string) file_get_contents($archivo->getPathname())) === 1) {
            $hallado = true;
            break;
        }
    }
    expect($hallado)->toBeTrue("No está en la base: {$regex} en {$ruta}");
})->with(VET_SIMBOLOS);

it('la carpeta del módulo no es el fixture de #141 (D-141a)', function () {
    $carpeta = base_path('presets/modulos/veterinaria');
    if (! is_dir($carpeta)) {
        expect(true)->toBeTrue();

        return;
    }
    expect(is_file($carpeta.'/modulo.ir.json'))->toBeFalse('presets/modulos/veterinaria trae el modulo.ir.json de #141');
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($carpeta, FilesystemIterator::SKIP_DOTS)) as $archivo) {
        expect((string) file_get_contents($archivo->getPathname()))
            ->not->toContain('nodejs-prisma', $archivo->getPathname().' es del fixture de #141');
    }
});
```

### Pasos
1. Crear solo el test. Verificar (debe salir verde; **no hay rojo**):
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 0 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/PrecondicionesTest.php'`
2. Si sale rojo: no seguir. Reportar los casos rojos como bloqueo, con el commit de develop usado.
3. Commit: `test(veterinaria): precondición de piezas comunes y dependencias del módulo`.

## Tarea 1 — Esqueleto, migraciones y modelos con tenant, cifrado e índices

**Archivos:**
- `presets/modulos/veterinaria/README.md`: qué trae, dependencias (`comun` con `nucleo-comun-rls`, `clientes`, `agenda`,
  `documentos`, `importador`, `hefesto/php`, registro 21.719), instalación manual (copiar migraciones, PSR-4, provider,
  `->plugin(VeterinariaPlugin::make())` en el panel), comandos y variables. La cita legal es «Ley 19.628 sobre protección
  de datos personales, en su texto modificado por la Ley 21.719» (nunca la 19.628 sola).
- `config/veterinaria.php`:
```php
return [
    'vacunas' => ['ventana_por_vencer_dias' => 30],
    'bitacora' => [
        'conexion' => env('VETERINARIA_BITACORA_CONEXION', 'bitacora'),
        'conexion_purga' => env('VETERINARIA_BITACORA_CONEXION_PURGA'), // null = la misma de la bitácora
        'retencion_anios' => 5,                                           // §10-1, conservador
    ],
    'mfa_reciente_minutos' => 10,
    'cancelacion_tutor_horas' => 24,                                      // §10-6
    'receta_vigencia_por_omision_dias' => 30,                             // §10-13
    'mostrador' => false,                                                 // O4: el POS se conecta en su plan
    'roles' => ['administrador', 'profesional', 'recepcion', 'mostrador'],
    'capacidades' => [
        'ficha.ver' => ['profesional'],
        'ficha.escribir' => ['profesional'],
        'ficha.exportar' => ['profesional'],
        'vacunas.aplicar' => ['profesional'],
        'vacunas.ver_lote' => ['profesional'],
        'esquemas.editar' => ['administrador', 'profesional'],
        'esquemas.verificar' => ['profesional'],                          // §10-11
        'bitacora.ver' => ['administrador'],
        'calendario.ver' => ['administrador', 'profesional', 'recepcion', 'mostrador'],
        'citas.gestionar' => ['administrador', 'profesional', 'recepcion'],
        'mostrador.dispensar' => ['mostrador', 'profesional'],
        'receta.emitir' => ['profesional'],
        'carnet.emitir' => ['profesional', 'recepcion'],                  // §10-18
    ],
];
```
- `src/VeterinariaServiceProvider.php`: `mergeConfigFrom`; `loadViewsFrom(resources/views, 'veterinaria')`; lanza
  `\LogicException('veterinaria necesita comun, clientes, agenda y documentos')` si falta alguna clase base de la
  tabla del diagnóstico. Las tareas siguientes le agregan comandos, la máquina de cita y los registros.
- `src/Enums/`: `Especie` (canino, felino, equino, pequenos_mamiferos, ave, reptil, otro), `Sexo` (macho, hembra,
  desconocido), `ViaAdministracion` (oral, subcutanea, intramuscular, intravenosa, topica, oftalmica, otica, otra),
  `VigenciaVacuna` (vigente, por_vencer, atrasada, sin_proxima, anulada; `etiqueta()` en español y `requiereAviso()`),
  `AccionFicha` (ver, escribir, exportar, denegado). Todos `string`-backed.
- `src/Excepciones/RegistroInmutable.php` (`\LogicException`), `MascotaFallecida.php` (`\DomainException`).
- `src/Busqueda/HashVeterinario.php`: `hash(string $contexto, string $valor): string` y `candidatos(...)` con
  `new BlindIndex(KeyRing::fromConfig(['current' => config('comun.indice.actual'), 'keys' => config('comun.indice.claves')]))`;
  normaliza `vet_mascotas.microchip` a mayúsculas sin espacios ni guiones; `vet_accesos_ficha.ip` sin normalizar.
- Migraciones `database/migrations/0001_create_vet_perfiles_tutor_table.php` … `0012_create_vet_accesos_ficha_table.php`
  en el orden de `Arranque::TABLAS`, con las columnas y tipos de la spec §5.2 y §5.11, más:
  - `vet_perfiles_tutor.cliente_id` FK `cli_clientes` y `unique(tenant_id, cliente_id)`;
  - `vet_profesionales`: `recurso_id` FK `age_recursos` `unique`, `user_id` FK `users` nullable, `rut` `text`
    **nullable** (Tarea 12: profesional importado con RUT inválido), `rut_hash` y `unique(tenant_id, rut_hash)`;
  - `vet_mascotas.cliente_id` FK `cli_clientes` `restrictOnDelete`, `estado string(20) default 'activa'`,
    `unique(tenant_id, microchip_hash)`, índice `(tenant_id, nombre)`;
  - `vet_perfiles_servicio.servicio_id` FK `age_servicios` `unique`;
  - `vet_citas.cita_id` FK `age_citas` `unique`, `mascota_id` FK;
  - `vet_consultas.estado default 'abierta'`, `vet_controles.estado default 'pendiente'`,
    `vet_prescripciones.estado default 'emitida'`, `vet_vacunas.estado default 'aplicada'`;
  - `vet_vacunas.clave_unica string(200) nullable` y `unique(tenant_id, clave_unica)`;
  - `vet_esquemas_vacunacion`: `unique(tenant_id, especie, nombre_vacuna, dosis_numero)`;
  - `vet_accesos_ficha`: `mascota_id string(26) nullable` **sin FK**, índice `(tenant_id, mascota_id, created_at)`,
    `created_at` sin `updated_at`;
  - textos cifrados en columnas `text`; nada de `enum()`, `after()` ni `DB::statement`;
  - cada `up()` termina con `Rls::habilitar('<tabla>')`; cada `down()` hace `dropIfExists`.
- `src/Models/*` (12 modelos de la spec §5.1): `HasUlids`, `PerteneceATenant`, `$guarded = ['id', 'tenant_id']`,
  casts `CifradoCast` en las columnas de la spec §5.2, enums, fechas `date`/`immutable_datetime` según §5.11.
  `Profesional` usa `TieneCamposBuscables` con `['rut' => 'rut']`. `Mascota` mantiene `microchip_hash` en `saving` con
  `HashVeterinario` y trae `scopeConMicrochip(Builder, string)`. `Vacuna` calcula `clave_unica` en `saving` (nombre con
  `Str::lower(Str::ascii(trim()))`). `AccesoFicha::getConnectionName()` = `config('veterinaria.bitacora.conexion')`,
  `const UPDATED_AT = null`. Relaciones: `Mascota` → `tutor` (Cliente), `consultas`, `controles`, `prescripciones`,
  `vacunas`, `citas` (CitaVeterinaria); `CitaVeterinaria` → `cita` (Cita de agenda), `mascota`; `Profesional` →
  `recurso`, `usuario`; `Consulta` → `enmiendas`.
- Arnés: `tests/Generador/Modulos/Veterinaria/Arranque.php` y `Escenario.php` (sección «Arnés de pruebas»).

### Test — `tests/Generador/Modulos/Veterinaria/ModelosYTenantTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Veterinaria\Enums\Especie;
use Hefesto\Modulos\Veterinaria\Models\AccesoFicha;
use Hefesto\Modulos\Veterinaria\Models\Consulta;
use Hefesto\Modulos\Veterinaria\Models\Control;
use Hefesto\Modulos\Veterinaria\Models\Enmienda;
use Hefesto\Modulos\Veterinaria\Models\Mascota;
use Hefesto\Modulos\Veterinaria\Models\Prescripcion;
use Hefesto\Modulos\Veterinaria\Models\Vacuna;
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
});

it('crea las doce tablas vet_ con tenant_id y las columnas de la spec', function () {
    foreach (Arranque::TABLAS as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue("Falta {$tabla}")
            ->and(Schema::hasColumn($tabla, 'tenant_id'))->toBeTrue("{$tabla} sin tenant_id");
    }
    expect(Schema::hasColumns('vet_mascotas', ['cliente_id', 'nombre', 'especie', 'raza', 'sexo', 'fecha_nacimiento', 'peso_kg', 'altura_cm', 'color', 'microchip', 'microchip_hash', 'esterilizado', 'estado', 'fecha_fallecimiento']))->toBeTrue()
        ->and(Schema::hasColumns('vet_vacunas', ['mascota_id', 'esquema_id', 'profesional_id', 'cita_id', 'nombre_vacuna', 'fecha_aplicacion', 'proxima_dosis_en', 'lote', 'laboratorio', 'estado', 'motivo_anulacion', 'observaciones', 'clave_unica']))->toBeTrue()
        ->and(Schema::hasColumns('vet_accesos_ficha', ['actor_tipo', 'actor_id', 'mascota_id', 'accion', 'recurso', 'motivo', 'ip_hash', 'user_agent', 'created_at']))->toBeTrue()
        ->and(Schema::hasColumn('vet_accesos_ficha', 'updated_at'))->toBeFalse()
        ->and(Schema::hasColumn('vet_vacunas', 'proxima_dose_en'))->toBeFalse();
});

it('una mascota toma el tenant de la petición y otra clínica no la ve', function () {
    $m = Escenario::mascota();
    expect($m->tenant_id)->toBe('clinica-a');
    Arranque::conTenant('clinica-b');
    expect(Mascota::query()->find($m->id))->toBeNull()
        ->and(Mascota::query()->count())->toBe(0);
});

it('sin tenant no se lee nada y crear lanza TenantNoResuelto', function () {
    $tutor = Escenario::tutor();
    Arranque::conTenant(null);
    expect(Mascota::query()->count())->toBe(0);
    Mascota::create(['cliente_id' => $tutor->id, 'nombre' => 'Michi', 'especie' => Especie::Felino]);
})->throws(TenantNoResuelto::class);

it('el microchip y el texto clínico quedan cifrados en la columna cruda', function () {
    $m = Escenario::mascota(null, ['microchip' => '985112003456789']);
    $c = Escenario::consulta($m, Escenario::profesional(), ['diagnostico' => 'Otitis externa bilateral']);
    expect(DB::table('vet_mascotas')->where('id', $m->id)->value('microchip'))->not->toContain('985112003456789')
        ->and(DB::table('vet_consultas')->where('id', $c->id)->value('diagnostico'))->not->toContain('Otitis')
        ->and($m->fresh()->microchip)->toBe('985112003456789')
        ->and($c->fresh()->diagnostico)->toBe('Otitis externa bilateral')
        ->and(DB::table('vet_mascotas')->where('id', $m->id)->value('microchip_hash'))->toStartWith('v1:');
});

it('se busca la mascota por microchip exacto, con o sin espacios', function () {
    $m = Escenario::mascota(null, ['microchip' => '985 112 003 456 789']);
    expect(Mascota::query()->conMicrochip('985112003456789')->sole()->id)->toBe($m->id);
});

it('el microchip es único por clínica y no entre clínicas', function () {
    Escenario::mascota(null, ['microchip' => '985112003456789']);
    Arranque::conTenant('clinica-b');
    Escenario::mascota(null, ['microchip' => '985112003456789']);
    expect(Mascota::query()->count())->toBe(1);
    Arranque::conTenant('clinica-a');
    Escenario::mascota(null, ['microchip' => '985112003456789']);
})->throws(QueryException::class);

it('el RUT del profesional va cifrado y es único por clínica', function () {
    $p = Escenario::profesional();
    expect(DB::table('vet_profesionales')->where('id', $p->id)->value('rut'))->not->toContain('12345678')
        ->and(DB::table('vet_profesionales')->where('id', $p->id)->value('rut_hash'))->not->toBeNull();
    Escenario::profesional();
})->throws(QueryException::class);

it('la ficha no usa SoftDeletes', function () {
    foreach ([Consulta::class, Control::class, Prescripcion::class, Vacuna::class, Enmienda::class, AccesoFicha::class] as $clase) {
        expect(class_uses_recursive($clase))->not->toHaveKey(SoftDeletes::class);
    }
});

it('dos vacunas aplicadas iguales chocan y una anulada libera la clave', function () {
    $m = Escenario::mascota();
    $p = Escenario::profesional();
    $v = Escenario::vacuna($m, $p, ['nombre_vacuna' => 'Óctuple', 'fecha_aplicacion' => '2026-05-10']);
    expect(fn () => Escenario::vacuna($m, $p, ['nombre_vacuna' => 'octuple ', 'fecha_aplicacion' => '2026-05-10']))
        ->toThrow(QueryException::class);
    $v->update(['estado' => 'anulada', 'motivo_anulacion' => 'Registrada en la mascota equivocada']);
    expect($v->fresh()->clave_unica)->toBeNull();
    Escenario::vacuna($m, $p, ['nombre_vacuna' => 'Óctuple', 'fecha_aplicacion' => '2026-05-10']);
    expect(Vacuna::query()->count())->toBe(2);
});

it('vet_citas.cita_id es único y la bitácora no tiene FK a la mascota', function () {
    expect(collect(Schema::getIndexes('vet_citas'))->contains(fn (array $i) => $i['unique'] && $i['columns'] === ['cita_id']))->toBeTrue()
        ->and(collect(Schema::getForeignKeys('vet_accesos_ficha'))->pluck('columns')->flatten()->all())->not->toContain('mascota_id');
});
```

### Test — `tests/Generador/Modulos/Veterinaria/MigracionesDelModuloTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Veterinaria\Arranque;

it('las migraciones del módulo corren y se revierten en el motor', function (string $motor) {
    Arranque::registrarAutoload();
    $conexion = Arranque::conexionPortable($motor);
    if ($conexion === null) {
        test()->markTestSkipped("Sin host para {$motor} (PORTABILIDAD_*_HOST): corre en el CI.");
    }
    try {
        expect(Artisan::call('migrate:fresh', ['--database' => $conexion, '--path' => Arranque::rutasDeMigracion(), '--force' => true]))
            ->toBe(0, Artisan::output());
        $tablas = DB::connection($conexion)->getSchemaBuilder()->getTableListing(
            DB::connection($conexion)->getDriverName() === 'pgsql' ? 'public' : DB::connection($conexion)->getDatabaseName(), false);
        expect(array_values(array_diff(Arranque::TABLAS, $tablas)))->toBe([]);
        expect(Artisan::call('migrate:reset', ['--database' => $conexion, '--path' => Arranque::rutasDeMigracion(), '--force' => true]))
            ->toBe(0, Artisan::output());
    } finally {
        DB::purge($conexion);
    }
})->with(['MariaDB', 'PostgreSQL']);

it('cada migración del módulo habilita la RLS y no usa construcciones de un solo motor', function () {
    $archivos = glob(base_path(Arranque::RUTA_MIGRACIONES.'/*.php')) ?: [];
    expect($archivos)->toHaveCount(12);
    foreach ($archivos as $archivo) {
        $codigo = (string) file_get_contents($archivo);
        expect(preg_match('/^\d{4}_create_vet_[a-z_]+_table\.php$/', basename($archivo)))->toBe(1)
            ->and($codigo)->toMatch('/Rls::habilitar\(\s*[\'"]vet_[a-z_]+[\'"]\s*\)/')
            ->and(preg_match('/DB::(statement|unprepared)\s*\(|->enum\(|->after\(/', $codigo))->toBe(0, basename($archivo));
    }
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/ModelosYTenantTest.php tests/Generador/Modulos/Veterinaria/MigracionesDelModuloTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/ModelosYTenantTest.php tests/Generador/Modulos/Veterinaria/MigracionesDelModuloTest.php'`
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 1 './vendor/bin/pint --test presets/modulos/veterinaria tests/Generador/Modulos/Veterinaria'`
6. Commit: `feat(veterinaria): modelos y migraciones del módulo con tenant, cifrado y RLS`.

## Tarea 2 — RLS en PostgreSQL que falla cerrado y comando que detecta un rol que la salta

**Archivos:**
- `src/Consola/VerificarRls.php`: `veterinaria:verificar-rls {--conexion=}` (por omisión la conexión por omisión).
  - Fuera de `pgsql`: imprime «veterinaria:verificar-rls solo aplica a PostgreSQL» y sale 0.
  - En `pgsql`, sale 1 con «El rol <rol> salta la RLS: <motivo>» si `current_user` es `rolsuper` o `rolbypassrls`
    (`pg_roles`), o si es dueño de alguna tabla `vet_*` (`pg_tables.tableowner`), o si alguna tabla `vet_*` no tiene
    `relrowsecurity`. Si no, imprime «RLS en orden para <rol>» y sale 0.
- El provider registra el comando.

### Test local — `tests/Generador/Modulos/Veterinaria/VerificarRlsTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Tests\Generador\Modulos\Veterinaria\Arranque;

beforeEach(fn () => Arranque::preparar());

it('veterinaria:verificar-rls existe y no aplica fuera de PostgreSQL', function () {
    expect(array_keys(Artisan::all()))->toContain('veterinaria:verificar-rls');
    expect(Artisan::call('veterinaria:verificar-rls'))->toBe(0)
        ->and(Artisan::output())->toContain('solo aplica a PostgreSQL');
});
```

### Test PostgreSQL (CI) — `tests/Generador/Modulos/Veterinaria/RlsPostgresTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Veterinaria\Arranque;

beforeEach(function () {
    Arranque::registrarAutoload();
    $this->pg = Arranque::conexionPortable('PostgreSQL');
    if ($this->pg === null) {
        test()->markTestSkipped('Sin PORTABILIDAD_PGSQL_HOST: la RLS se prueba en el CI con PostgreSQL.');
    }
    Arranque::migrarEn($this->pg);
    $c = DB::connection($this->pg);
    $c->statement("DO \$\$ BEGIN IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'vet_app_prueba') THEN CREATE ROLE vet_app_prueba NOLOGIN NOSUPERUSER NOBYPASSRLS; END IF; END \$\$");
    $c->statement('GRANT USAGE ON SCHEMA public TO vet_app_prueba');
    foreach (Arranque::TABLAS as $tabla) {
        $c->statement("GRANT SELECT, INSERT, UPDATE ON {$tabla} TO vet_app_prueba");
    }
    $c->beginTransaction();
    foreach (['clinica-a', 'clinica-b'] as $tenant) {
        $c->table('vet_esquemas_vacunacion')->insert([
            'id' => (string) Str::ulid(), 'tenant_id' => $tenant, 'especie' => 'canino', 'nombre_vacuna' => 'Óctuple',
            'dosis_numero' => 1, 'edad_minima_meses' => 2, 'intervalo_meses' => 1, 'verificado' => false, 'activo' => true,
        ]);
    }
    $c->statement('SET LOCAL ROLE vet_app_prueba');
});

afterEach(function () {
    if (($this->pg ?? null) !== null) {
        $c = DB::connection($this->pg);
        while ($c->transactionLevel() > 0) {
            $c->rollBack();
        }
        DB::purge($this->pg);
    }
});

it('sin contexto de tenant el rol de la app no ve filas (falla cerrado)', function () {
    expect(DB::connection($this->pg)->table('vet_esquemas_vacunacion')->count())->toBe(0);
});

it('con contexto ve solo su clínica, y dos contextos seguidos no se mezclan', function () {
    $c = DB::connection($this->pg);
    $c->select("select set_config('hefesto.tenant_id', 'clinica-a', true)");
    expect($c->table('vet_esquemas_vacunacion')->pluck('tenant_id')->all())->toBe(['clinica-a']);
    $c->select("select set_config('hefesto.tenant_id', 'clinica-b', true)");
    expect($c->table('vet_esquemas_vacunacion')->pluck('tenant_id')->all())->toBe(['clinica-b']);
});

it('no modifica filas de otra clínica', function () {
    $c = DB::connection($this->pg);
    $c->select("select set_config('hefesto.tenant_id', 'clinica-a', true)");
    expect($c->table('vet_esquemas_vacunacion')->where('tenant_id', 'clinica-b')->update(['activo' => false]))->toBe(0);
});

it('no inserta filas de otra clínica', function () {
    $c = DB::connection($this->pg);
    $c->select("select set_config('hefesto.tenant_id', 'clinica-a', true)");
    $c->table('vet_esquemas_vacunacion')->insert([
        'id' => (string) Str::ulid(), 'tenant_id' => 'clinica-b', 'especie' => 'felino', 'nombre_vacuna' => 'Triple felina',
        'dosis_numero' => 1, 'edad_minima_meses' => 2, 'intervalo_meses' => 1, 'verificado' => false, 'activo' => true,
    ]);
})->throws(QueryException::class, 'row-level security');

it('sin contexto tampoco inserta', function () {
    DB::connection($this->pg)->table('vet_esquemas_vacunacion')->insert([
        'id' => (string) Str::ulid(), 'tenant_id' => 'clinica-a', 'especie' => 'felino', 'nombre_vacuna' => 'Triple felina',
        'dosis_numero' => 1, 'edad_minima_meses' => 2, 'intervalo_meses' => 1, 'verificado' => false, 'activo' => true,
    ]);
})->throws(QueryException::class, 'row-level security');

it('las doce tablas vet_ tienen RLS habilitada', function () {
    $filas = DB::connection($this->pg)->select("select relname, relrowsecurity from pg_class where relkind = 'r' and relname like 'vet\\_%'");
    expect(collect($filas)->where('relrowsecurity', false)->pluck('relname')->all())->toBe([])
        ->and(count($filas))->toBe(count(Arranque::TABLAS));
});

it('veterinaria:verificar-rls falla con un rol que salta la RLS y pasa con el rol de la app', function () {
    $c = DB::connection($this->pg);
    $c->statement('RESET ROLE');
    expect(Artisan::call('veterinaria:verificar-rls', ['--conexion' => $this->pg]))->toBe(1)
        ->and(Artisan::output())->toContain('salta la RLS');
    $c->statement('SET LOCAL ROLE vet_app_prueba');
    expect(Artisan::call('veterinaria:verificar-rls', ['--conexion' => $this->pg]))->toBe(0, Artisan::output());
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/VerificarRlsTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/VerificarRlsTest.php tests/Generador/Modulos/Veterinaria/RlsPostgresTest.php'`
   (en local `RlsPostgresTest` sale *skipped*; el CI del PR lo corre con PostgreSQL y **tiene** que pasar antes del merge).
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 2`.
5. Commit: `feat(veterinaria): RLS que falla cerrado en PostgreSQL y comando que detecta un rol que la salta`.

## Tarea 3 — Máquinas de estado y contexto de transición

**Archivos:**
- `resources/statemachine/{cita,mascota,consulta,control,prescripcion,vacuna}.machine.json`, `hefesto.statemachine/v1`,
  `field` `estado`, con los estados y transiciones de la spec §5.3 (revisión 2). Precisiones:
  - `cita` (`machine` `Cita`): estados `pendiente, confirmada, en_atencion, completada, cancelada, no_asistio`; inicial
    `pendiente`; finales `completada, cancelada, no_asistio`; `cancelar` admite `recepcion, profesional, tutor, sistema` con `auditReasonRequired`.
  - `mascota` (`Mascota`): `inactivar`/`reactivar` para `profesional, recepcion, administrador`;
    `registrar_fallecimiento` para `profesional, administrador`, `auditReasonRequired`.
  - `consulta` (`Consulta`): `cerrar` (`profesional`, `sistema`), `anular` (`profesional`, `auditReasonRequired`).
  - `control` (`Control`): `cumplir` (`profesional`, `sistema`), `anular` (`profesional`, `auditReasonRequired`).
  - `prescripcion` (`Prescripcion`): `dispensar` (`mostrador, profesional`), `anular` desde `emitida`/`dispensada`
    (`profesional`, `auditReasonRequired`); final solo `anulada`.
  - `vacuna` (`Vacuna`): `anular` (`profesional`, `auditReasonRequired`, `requiresStepUpMfa`).
- `Mascota`, `Consulta`, `Control`, `Prescripcion`, `Vacuna`: `HasDeclarativeStateMachine` + `HistorialDeEstados`.
- `src/Ficha/ContextoDeTransicion.php`: `static para(?Authenticatable $actor, ?string $motivo = null): TransitionContext`.
  - `$actor === null` → roles `['sistema']`.
  - Si no, los roles del usuario (`getRoleNames()`) ∩ `config('veterinaria.roles')` (el `super_admin` no entra).
  - `mfaFresh` = el actor es `auth()->user()` **y** `session('auth.mfa_confirmado_en')` es un entero no más antiguo que
    `config('veterinaria.mfa_reciente_minutos')` minutos.
- Provider, en `register()`: `config(['agenda.maquina_cita' => <ruta absoluta de cita.machine.json>])`.

### Test — `tests/Generador/Modulos/Veterinaria/MaquinasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Veterinaria\Ficha\ContextoDeTransicion;
use Hefesto\StateMachine\Machine;
use Hefesto\StateMachine\TransitionErrorCode;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
});

it('las seis máquinas son hefesto.statemachine/v1 válidas', function () {
    foreach (['cita', 'mascota', 'consulta', 'control', 'prescripcion', 'vacuna'] as $nombre) {
        expect(Machine::fromFile(base_path("presets/modulos/veterinaria/resources/statemachine/{$nombre}.machine.json"))->field)->toBe('estado');
    }
});

it('la máquina de cita reemplaza la común y conserva los estados que bloquean', function () {
    $ruta = (string) config('agenda.maquina_cita');
    expect(realpath($ruta))->toBe(realpath(base_path('presets/modulos/veterinaria/resources/statemachine/cita.machine.json')));
    $maquina = Machine::fromFile($ruta);
    expect(array_values(array_diff((array) config('agenda.estados_que_bloquean'), $maquina->states)))->toBe([])
        ->and($maquina->states)->toEqualCanonicalizing(['pendiente', 'confirmada', 'en_atencion', 'completada', 'cancelada', 'no_asistio']);
});

it('mascota: recepción inactiva y reactiva; el fallecimiento exige rol y motivo; fallecida es final', function () {
    $m = Escenario::mascota();
    $recepcion = Escenario::usuario('recepcion');
    $m->transition('inactivar', ContextoDeTransicion::para($recepcion));
    expect($m->fresh()->estado)->toBe('inactiva');
    $m->transition('reactivar', ContextoDeTransicion::para($recepcion));
    expect(Escenario::codigoDeRechazo(fn () => $m->transition('registrar_fallecimiento', ContextoDeTransicion::para($recepcion, 'Insuficiencia renal terminal'))))
        ->toBe(TransitionErrorCode::RoleDenied);
    $prof = Escenario::usuario('profesional');
    expect(Escenario::codigoDeRechazo(fn () => $m->transition('registrar_fallecimiento', ContextoDeTransicion::para($prof))))
        ->toBe(TransitionErrorCode::ReasonRequired);
    $m->transition('registrar_fallecimiento', ContextoDeTransicion::para($prof, 'Insuficiencia renal terminal'));
    expect($m->fresh()->estado)->toBe('fallecida')
        ->and(Escenario::codigoDeRechazo(fn () => $m->transition('reactivar', ContextoDeTransicion::para($prof))))
        ->toBe(TransitionErrorCode::InvalidFrom);
});

it('consulta: solo el profesional cierra y anular exige motivo', function () {
    $c = Escenario::consulta(Escenario::mascota(), Escenario::profesional());
    expect(Escenario::codigoDeRechazo(fn () => $c->transition('cerrar', ContextoDeTransicion::para(Escenario::usuario('recepcion')))))
        ->toBe(TransitionErrorCode::RoleDenied);
    $prof = Escenario::usuario('profesional');
    expect(Escenario::codigoDeRechazo(fn () => $c->transition('anular', ContextoDeTransicion::para($prof))))
        ->toBe(TransitionErrorCode::ReasonRequired);
    $c->transition('cerrar', ContextoDeTransicion::para($prof));
    expect($c->fresh()->estado)->toBe('cerrada');
});

it('control y prescripción siguen sus máquinas', function () {
    $m = Escenario::mascota();
    $p = Escenario::profesional();
    $prof = Escenario::usuario('profesional');
    $control = \Hefesto\Modulos\Veterinaria\Models\Control::create([
        'mascota_id' => $m->id, 'consulta_id' => Escenario::consulta($m, $p)->id, 'profesional_id' => $p->id,
        'fecha' => now(), 'descripcion' => 'Revisar piel',
    ]);
    $control->transition('cumplir', ContextoDeTransicion::para($prof));
    expect($control->fresh()->estado)->toBe('cumplido');

    $receta = Escenario::prescripcion($m, $p);
    $receta->transition('dispensar', ContextoDeTransicion::para(Escenario::usuario('mostrador')));
    expect(Escenario::codigoDeRechazo(fn () => $receta->transition('anular', ContextoDeTransicion::para(Escenario::usuario('mostrador'), 'Error de digitación'))))
        ->toBe(TransitionErrorCode::RoleDenied);
    $receta->transition('anular', ContextoDeTransicion::para($prof, 'Error de digitación en la dosis'));
    expect($receta->fresh()->estado)->toBe('anulada');
});

it('vacuna: anular exige MFA de los últimos 10 minutos', function () {
    $prof = Escenario::usuario('profesional');
    $v = Escenario::vacuna(Escenario::mascota(), Escenario::profesional($prof));
    $this->actingAs($prof);
    $anular = fn () => $v->transition('anular', ContextoDeTransicion::para($prof, 'Lote retirado por el laboratorio'));
    expect(Escenario::codigoDeRechazo($anular))->toBe(TransitionErrorCode::StepUpRequired);
    session(['auth.mfa_confirmado_en' => now()->subMinutes(11)->getTimestamp()]);
    expect(Escenario::codigoDeRechazo($anular))->toBe(TransitionErrorCode::StepUpRequired);
    session(['auth.mfa_confirmado_en' => now()->subMinutes(2)->getTimestamp()]);
    $anular();
    expect($v->fresh()->estado)->toBe('anulada')
        ->and($v->fresh()->clave_unica)->toBeNull();
});

it('el MFA de otro usuario no sirve', function () {
    $prof = Escenario::usuario('profesional');
    $this->actingAs(Escenario::usuario('profesional'));
    Escenario::conMfaReciente();
    expect(ContextoDeTransicion::para($prof)->mfaFresh)->toBeFalse();
});

it('super_admin no tiene rol clínico y sin actor el rol es sistema', function () {
    $sa = Escenario::usuario('super_admin');
    $c = Escenario::consulta(Escenario::mascota(), Escenario::profesional());
    expect(ContextoDeTransicion::para($sa)->roles)->toBe([])
        ->and(Escenario::codigoDeRechazo(fn () => $c->transition('cerrar', ContextoDeTransicion::para($sa))))->toBe(TransitionErrorCode::RoleDenied)
        ->and(ContextoDeTransicion::para(null)->roles)->toBe(['sistema']);
});

it('cada transición queda en com_transiciones con el motivo cifrado', function () {
    $c = Escenario::consulta(Escenario::mascota(), Escenario::profesional());
    $c->transition('anular', ContextoDeTransicion::para(Escenario::usuario('profesional'), 'Abierta por error en otra mascota'));
    $t = $c->historialDeEstados()->sole();
    expect($t->accion)->toBe('anular')
        ->and($t->hacia)->toBe('anulada')
        ->and((string) DB::table('com_transiciones')->where('id', $t->id)->value('motivo'))->not->toContain('otra mascota');
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/MaquinasTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/MaquinasTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 3`.
5. Commit: `feat(veterinaria): máquinas de estado de cita, mascota, ficha y vacunas con roles y MFA reciente`.

## Tarea 4 — Ficha clínica: acceso por rol, consultas, enmiendas, controles y prescripciones

**Archivos:**
- `src/Ficha/AccesoClinico.php`: `puede(?Authenticatable $u, string $capacidad): bool` con
  `config('veterinaria.capacidades')` y `hasAnyRole`; **no** consulta `Gate` (§0.6). Capacidad desconocida →
  `\InvalidArgumentException`. `exigir(...)` lanza `Illuminate\Auth\Access\AuthorizationException`.
  `profesionalDe(User $u): Profesional` (el del usuario en el tenant; si no hay, `AuthorizationException`).
- `src/Ficha/RegistrarConsulta.php`: `registrar(User $autor, Mascota $m, array $datos): Consulta` — exige
  `ficha.escribir`; valida `motivo_consulta` requerido y `cita_id` (si viene) con `Validaciones::citaDeLaMascota`.
- `src/Ficha/AgregarEnmienda.php`: `agregar(User $autor, Consulta $c, string $texto): Enmienda` — exige
  `ficha.escribir`; texto de 10 a 5000 caracteres; solo sobre consultas `cerrada`.
- `src/Ficha/RegistrarControl.php` y `RegistrarPrescripcion.php`: `registrar(User, Mascota, array)`; `consulta_id`
  opcional validado con `Validaciones::consultaDeLaMascota`.
- `src/Ficha/Validaciones.php`: `consultaDeLaMascota(Mascota $m, ?string $id): ?Consulta` y
  `citaDeLaMascota(Mascota $m, ?string $id): ?CitaVeterinaria`: `null` → `null`; si no, `where('mascota_id', $m->id)->findOrFail($id)`
  (el scope de tenant ya filtra la clínica): `ModelNotFoundException` → 404.
- `Consulta` lanza `RegistroInmutable` en `updating` si el estado original era `cerrada` o `anulada` (salvo el propio
  cambio de estado de la máquina); `Enmienda` lanza `RegistroInmutable` en `updating` y `deleting`.

### Test — `tests/Generador/Modulos/Veterinaria/FichaClinicaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Veterinaria\Excepciones\RegistroInmutable;
use Hefesto\Modulos\Veterinaria\Ficha\AccesoClinico;
use Hefesto\Modulos\Veterinaria\Ficha\AgregarEnmienda;
use Hefesto\Modulos\Veterinaria\Ficha\ContextoDeTransicion;
use Hefesto\Modulos\Veterinaria\Ficha\RegistrarConsulta;
use Hefesto\Modulos\Veterinaria\Ficha\RegistrarControl;
use Hefesto\Modulos\Veterinaria\Ficha\RegistrarPrescripcion;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->prof = Escenario::usuario('profesional');
    $this->profesional = Escenario::profesional($this->prof);
    $this->mascota = Escenario::mascota();
});

it('solo el profesional ve y escribe la ficha; ni administrador ni super_admin', function () {
    $acceso = app(AccesoClinico::class);
    expect($acceso->puede($this->prof, 'ficha.ver'))->toBeTrue()
        ->and($acceso->puede(Escenario::usuario('administrador'), 'ficha.ver'))->toBeFalse()
        ->and($acceso->puede(Escenario::usuario('super_admin'), 'ficha.ver'))->toBeFalse()
        ->and($acceso->puede(Escenario::usuario('recepcion'), 'ficha.escribir'))->toBeFalse()
        ->and($acceso->puede(null, 'ficha.ver'))->toBeFalse()
        ->and($acceso->puede(Escenario::usuario('administrador'), 'bitacora.ver'))->toBeTrue();
});

it('recepción no registra consultas', function () {
    app(RegistrarConsulta::class)->registrar(Escenario::usuario('recepcion'), $this->mascota, ['motivo_consulta' => 'Tos']);
})->throws(AuthorizationException::class);

it('el profesional registra una consulta a su nombre con el texto cifrado', function () {
    $c = app(RegistrarConsulta::class)->registrar($this->prof, $this->mascota, [
        'motivo_consulta' => 'Tos seca hace tres días', 'diagnostico' => 'Traqueobronquitis',
    ]);
    expect($c->profesional_id)->toBe($this->profesional->id)
        ->and($c->estado)->toBe('abierta')
        ->and($c->fresh()->diagnostico)->toBe('Traqueobronquitis');
});

it('una consulta cerrada no se edita: se corrige con enmiendas que tampoco se editan', function () {
    $c = app(RegistrarConsulta::class)->registrar($this->prof, $this->mascota, ['motivo_consulta' => 'Control anual']);
    $c->transition('cerrar', ContextoDeTransicion::para($this->prof));
    expect(fn () => $c->fresh()->update(['diagnostico' => 'Cambiado después']))->toThrow(RegistroInmutable::class);
    $e = app(AgregarEnmienda::class)->agregar($this->prof, $c->fresh(), 'El peso correcto es 24,8 kg, no 28,4 kg.');
    expect($c->fresh()->enmiendas()->count())->toBe(1)
        ->and(fn () => $e->update(['texto' => 'otra cosa distinta']))->toThrow(RegistroInmutable::class)
        ->and(fn () => $e->delete())->toThrow(RegistroInmutable::class);
});

it('no se enmienda una consulta abierta', function () {
    $c = app(RegistrarConsulta::class)->registrar($this->prof, $this->mascota, ['motivo_consulta' => 'Control anual']);
    app(AgregarEnmienda::class)->agregar($this->prof, $c, 'Texto de enmienda suficiente.');
})->throws(\DomainException::class);

it('IDOR: un control no se cuelga de la consulta de otra mascota del mismo tutor', function () {
    $otra = Escenario::mascota($this->mascota->tutor, ['nombre' => 'Michi', 'especie' => 'felino']);
    $consultaAjena = Escenario::consulta($otra, $this->profesional);
    app(RegistrarControl::class)->registrar($this->prof, $this->mascota, [
        'consulta_id' => $consultaAjena->id, 'fecha' => now(), 'descripcion' => 'Revisar',
    ]);
})->throws(ModelNotFoundException::class);

it('IDOR: una prescripción no se cuelga de una consulta de otra clínica', function () {
    Arranque::conTenant('clinica-b');
    $ajena = Escenario::consulta(Escenario::mascota(), Escenario::profesional(Escenario::usuario('profesional')));
    Arranque::conTenant('clinica-a');
    app(RegistrarPrescripcion::class)->registrar($this->prof, $this->mascota, [
        'consulta_id' => $ajena->id, 'medicamento' => 'Amoxicilina', 'dosis' => '1', 'via' => 'oral', 'frecuencia' => 'c/12 h',
    ]);
})->throws(ModelNotFoundException::class);

it('el historial de una mascota no trae consultas de otra del mismo tutor', function () {
    $otra = Escenario::mascota($this->mascota->tutor, ['nombre' => 'Michi', 'especie' => 'felino']);
    Escenario::consulta($otra, $this->profesional, ['diagnostico' => 'Gastritis']);
    Escenario::consulta($this->mascota, $this->profesional, ['diagnostico' => 'Sano']);
    expect($this->mascota->consultas()->get()->pluck('diagnostico')->all())->toBe(['Sano']);
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/FichaClinicaTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/FichaClinicaTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 4`.
5. Commit: `feat(veterinaria): ficha clínica con acceso por rol, enmiendas inmutables y FK validadas por relación`.

## Tarea 5 — Vacunas: cálculo de dosis, vigencia, aplicación con avisos, esquemas y calendario

**Archivos:**
- `src/Vacunas/CalculadorDeProximaDosis.php` con `CarbonImmutable` (corrige el MVP, `VacunaController.php:92-95`):
  `calcular(EsquemaVacunacion $e, CarbonImmutable $aplicacion): ?CarbonImmutable` (refuerzo manda sobre intervalo;
  ambos 0/null → null), `sumarMeses(CarbonImmutable $f, int $meses): CarbonImmutable` (sin desborde:
  `addMonthsNoOverflow`), `edadMinimaComoFecha(EsquemaVacunacion $e, CarbonImmutable $nacimiento): CarbonImmutable`.
- `src/Vacunas/CalculadorDeVigencia.php`: `deProximaDosis(?CarbonInterface $proxima, CarbonInterface $hoy): VigenciaVacuna`
  (compara por día; `proxima < hoy` → atrasada; `proxima ≤ hoy + ventana` → por_vencer; null → sin_proxima) y
  `deVacuna(Vacuna $v, CarbonInterface $hoy)` (anulada → `Anulada`).
- `EsquemaVacunacion::saving` valida (los CHECK del MVP 011): `dosis_numero ≥ 1`, `edad_minima_meses ≥ 0`,
  `intervalo_meses ≥ 0`, `refuerzo_meses` null o ≥ 1; si no, `\InvalidArgumentException`.
- `src/Vacunas/GestionarEsquemas.php`: `marcarVerificado(User $u, EsquemaVacunacion $e): void` — exige
  `esquemas.verificar` (§10-11).
- `src/Vacunas/AplicarVacuna.php`: `aplicar(User $autor, Mascota $m, array $datos, list<string> $avisosAceptados = []): Vacuna`.
  - Exige `vacunas.aplicar`. Mascota `fallecida` → `MascotaFallecida`.
  - `esquema_id` opcional: se busca con el scope (otra clínica → `ModelNotFoundException`); si la especie no coincide →
    `ValidationException` en `esquema_id` (bloquea, R-V3).
  - Con esquema: `nombre_vacuna` se copia y `proxima_dosis_en` se calcula. Sin esquema: `nombre_vacuna` requerido y
    `proxima_dosis_en` la ingresa el profesional.
  - Avisos (no bloquean, R-V3): `edad_menor_a_minima`, `esquema_no_verificado`, `edad_desconocida`. Si hay avisos no
    aceptados → `Vacunas\AvisosPendientes` (con `->avisos`) y no se guarda. Con los avisos aceptados, guarda y escribe
    por cada uno `activity()->performedOn($vacuna)->causedBy($autor)->log('aviso aceptado: <código>')`.
- `src/Vacunas/CalendarioDeMascota.php`: `para(User $u, Mascota $m, CarbonImmutable $hoy): array{aplicadas: list<array>, pendientes: list<array>}`.
  - Exige `calendario.ver`. `aplicadas`: las vacunas `aplicada` con `nombre_vacuna`, `fecha_aplicacion`,
    `proxima_dosis_en`, `vigencia` (de la **última** aplicada de ese nombre); `lote` y `laboratorio` **solo** si el
    usuario tiene `vacunas.ver_lote` (si no, las claves no existen).
  - `pendientes` (R-V4): esquemas activos de la especie no aplicados (por `esquema_id`) y con la edad mínima cumplida;
    sin `fecha_nacimiento`, todos con `edad_desconocida => true`.

### Test — `tests/Generador/Modulos/Veterinaria/CalculadoresDeVacunasTest.php` (transcribe los 11 + 8 casos del MVP)

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Enums\VigenciaVacuna;
use Hefesto\Modulos\Veterinaria\Models\EsquemaVacunacion;
use Hefesto\Modulos\Veterinaria\Vacunas\CalculadorDeProximaDosis;
use Hefesto\Modulos\Veterinaria\Vacunas\CalculadorDeVigencia;
use Tests\Generador\Modulos\Veterinaria\Arranque;

beforeEach(fn () => Arranque::preparar());

$esquema = fn (int $intervalo, ?int $refuerzo = null, int $edadMinima = 2): EsquemaVacunacion => new EsquemaVacunacion([
    'especie' => 'canino', 'nombre_vacuna' => 'Vacuna de prueba', 'dosis_numero' => 1,
    'edad_minima_meses' => $edadMinima, 'intervalo_meses' => $intervalo, 'refuerzo_meses' => $refuerzo,
    'verificado' => false, 'activo' => true,
]);

it('calcula la próxima dosis como el MVP', function (int $intervalo, ?int $refuerzo, string $aplicada, ?string $esperada) use ($esquema) {
    $r = CalculadorDeProximaDosis::calcular($esquema($intervalo, $refuerzo), CarbonImmutable::parse($aplicada));
    expect($r?->format('Y-m-d'))->toBe($esperada);
})->with([
    'intervalo normal' => [3, null, '2026-01-15', '2026-04-15'],
    '31 de enero + 1 mes = 28 de febrero' => [1, null, '2026-01-31', '2026-02-28'],
    'bisiesto = 29 de febrero' => [1, null, '2028-01-31', '2028-02-29'],
    '30 de noviembre + 1 mes = 30 de diciembre' => [1, null, '2026-11-30', '2026-12-30'],
    '31 de diciembre + 1 mes = 31 de enero siguiente' => [1, null, '2026-12-31', '2027-01-31'],
    'el refuerzo manda sobre el intervalo' => [3, 12, '2026-03-10', '2027-03-10'],
    'un refuerzo menor también manda' => [12, 6, '2026-03-10', '2026-09-10'],
    'sin intervalo ni refuerzo no hay próxima' => [0, null, '2026-01-15', null],
]);

it('la edad mínima se traduce a fecha', function () use ($esquema) {
    expect(CalculadorDeProximaDosis::edadMinimaComoFecha($esquema(3, null, 8), CarbonImmutable::parse('2026-05-20'))->format('Y-m-d'))
        ->toBe('2027-01-20');
});

it('el ajuste de fin de mes no se arrastra al salto siguiente', function () {
    $primero = CalculadorDeProximaDosis::sumarMeses(CarbonImmutable::parse('2026-01-31'), 1);
    expect($primero->format('Y-m-d'))->toBe('2026-02-28')
        ->and(CalculadorDeProximaDosis::sumarMeses($primero, 1)->format('Y-m-d'))->toBe('2026-03-28');
});

it('sumar cero meses no cambia la fecha', function () {
    expect(CalculadorDeProximaDosis::sumarMeses(CarbonImmutable::parse('2026-01-15'), 0)->format('Y-m-d'))->toBe('2026-01-15');
});

it('deriva la vigencia como el MVP (hoy = 2026-06-15)', function (?string $proxima, string $hoy, VigenciaVacuna $esperada, bool $aviso) {
    $v = CalculadorDeVigencia::deProximaDosis($proxima === null ? null : CarbonImmutable::parse($proxima), CarbonImmutable::parse($hoy));
    expect($v)->toBe($esperada)->and($v->requiereAviso())->toBe($aviso);
})->with([
    'lejana: vigente' => ['2026-12-01', '2026-06-15', VigenciaVacuna::Vigente, false],
    'dentro de la ventana: por vencer' => ['2026-07-01', '2026-06-15', VigenciaVacuna::PorVencer, true],
    'vencida: atrasada' => ['2026-03-01', '2026-06-15', VigenciaVacuna::Atrasada, true],
    'el mismo día no está atrasada' => ['2026-06-15', '2026-06-15', VigenciaVacuna::PorVencer, true],
    'sin próxima' => [null, '2026-06-15', VigenciaVacuna::SinProxima, false],
    'ignora la hora del día' => ['2026-06-15 00:00:00', '2026-06-15 23:59:59', VigenciaVacuna::PorVencer, true],
]);

it('la ventana por vencer es configurable', function () {
    config(['veterinaria.vacunas.ventana_por_vencer_dias' => 7]);
    expect(CalculadorDeVigencia::deProximaDosis(CarbonImmutable::parse('2026-06-20'), CarbonImmutable::parse('2026-06-15')))
        ->toBe(VigenciaVacuna::PorVencer);
});

it('cada vigencia tiene etiqueta en español y existe la anulada', function () {
    foreach (VigenciaVacuna::cases() as $estado) {
        expect($estado->etiqueta())->not->toBe('')->toMatch('/^[\p{Latin}\p{Zs}]+$/u');
    }
    expect(VigenciaVacuna::tryFrom('anulada'))->toBe(VigenciaVacuna::Anulada);
});
```

### Test — `tests/Generador/Modulos/Veterinaria/VacunasTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Ficha\ContextoDeTransicion;
use Hefesto\Modulos\Veterinaria\Vacunas\AplicarVacuna;
use Hefesto\Modulos\Veterinaria\Vacunas\AvisosPendientes;
use Hefesto\Modulos\Veterinaria\Vacunas\CalendarioDeMascota;
use Hefesto\Modulos\Veterinaria\Vacunas\GestionarEsquemas;
use Hefesto\Modulos\Veterinaria\Excepciones\MascotaFallecida;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Support\Facades\DB;
use Illuminate\Validation\ValidationException;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->travelTo(CarbonImmutable::parse('2026-06-15 10:00', 'America/Santiago'));
    $this->prof = Escenario::usuario('profesional');
    Escenario::profesional($this->prof);
    $this->mascota = Escenario::mascota(null, ['fecha_nacimiento' => '2026-01-10']); // 5 meses
});

it('aplica con esquema verificado: copia el nombre y calcula la próxima dosis', function () {
    $e = Escenario::esquema(['nombre_vacuna' => 'Óctuple', 'intervalo_meses' => 1, 'verificado' => true]);
    $v = app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['esquema_id' => $e->id, 'fecha_aplicacion' => '2026-06-15', 'lote' => 'L-1', 'laboratorio' => 'Lab']);
    expect($v->nombre_vacuna)->toBe('Óctuple')
        ->and($v->proxima_dosis_en->format('Y-m-d'))->toBe('2026-07-15');
});

it('bloquea si la especie del esquema no coincide', function () {
    $e = Escenario::esquema(['especie' => 'felino', 'verificado' => true]);
    app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['esquema_id' => $e->id, 'fecha_aplicacion' => '2026-06-15']);
})->throws(ValidationException::class);

it('avisa sin bloquear: sin aceptar no guarda, aceptando guarda y deja el aviso en activity_log', function () {
    $e = Escenario::esquema(['edad_minima_meses' => 8, 'verificado' => false]);
    try {
        app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['esquema_id' => $e->id, 'fecha_aplicacion' => '2026-06-15']);
        $this->fail('Debía pedir aceptar los avisos');
    } catch (AvisosPendientes $x) {
        expect($x->avisos)->toEqualCanonicalizing(['edad_menor_a_minima', 'esquema_no_verificado']);
    }
    expect($this->mascota->vacunas()->count())->toBe(0);
    app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['esquema_id' => $e->id, 'fecha_aplicacion' => '2026-06-15'], ['edad_menor_a_minima', 'esquema_no_verificado']);
    expect($this->mascota->vacunas()->count())->toBe(1)
        ->and(DB::table('activity_log')->where('description', 'aviso aceptado: esquema_no_verificado')->count())->toBe(1);
});

it('sin esquema exige el nombre y toma la próxima dosis ingresada', function () {
    $v = app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['nombre_vacuna' => 'Antirrábica', 'fecha_aplicacion' => '2026-06-15', 'proxima_dosis_en' => '2027-06-15']);
    expect($v->esquema_id)->toBeNull()->and($v->proxima_dosis_en->format('Y-m-d'))->toBe('2027-06-15');
});

it('IDOR: un esquema de otra clínica no existe', function () {
    Arranque::conTenant('clinica-b');
    $ajeno = Escenario::esquema(['verificado' => true]);
    Arranque::conTenant('clinica-a');
    app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['esquema_id' => $ajeno->id, 'fecha_aplicacion' => '2026-06-15']);
})->throws(ModelNotFoundException::class);

it('recepción no aplica vacunas y una mascota fallecida no recibe vacunas', function () {
    expect(fn () => app(AplicarVacuna::class)->aplicar(Escenario::usuario('recepcion'), $this->mascota, ['nombre_vacuna' => 'X', 'fecha_aplicacion' => '2026-06-15']))
        ->toThrow(AuthorizationException::class);
    $this->mascota->transition('registrar_fallecimiento', ContextoDeTransicion::para($this->prof, 'Insuficiencia renal terminal'));
    app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota->fresh(), ['nombre_vacuna' => 'X', 'fecha_aplicacion' => '2026-06-15']);
})->throws(MascotaFallecida::class);

it('solo un profesional verifica un esquema; el administrador no', function () {
    $e = Escenario::esquema();
    expect(fn () => app(GestionarEsquemas::class)->marcarVerificado(Escenario::usuario('administrador'), $e))->toThrow(AuthorizationException::class);
    app(GestionarEsquemas::class)->marcarVerificado($this->prof, $e);
    expect($e->fresh()->verificado)->toBeTrue();
});

it('los CHECK del MVP se validan al guardar el esquema', function () {
    Escenario::esquema(['dosis_numero' => 0]);
})->throws(\InvalidArgumentException::class);

it('el calendario lista pendientes por edad y oculta lote y laboratorio a recepción', function () {
    $a = Escenario::esquema(['nombre_vacuna' => 'Óctuple', 'edad_minima_meses' => 2, 'verificado' => true]);
    Escenario::esquema(['nombre_vacuna' => 'Antirrábica', 'edad_minima_meses' => 6, 'verificado' => true]);
    Escenario::esquema(['nombre_vacuna' => 'Triple felina', 'especie' => 'felino', 'verificado' => true]);
    app(AplicarVacuna::class)->aplicar($this->prof, $this->mascota, ['esquema_id' => $a->id, 'fecha_aplicacion' => '2026-06-01', 'lote' => 'L-77', 'laboratorio' => 'Lab Demo']);
    $hoy = CarbonImmutable::parse('2026-06-15');

    $completo = app(CalendarioDeMascota::class)->para($this->prof, $this->mascota, $hoy);
    expect($completo['aplicadas'][0]['lote'])->toBe('L-77')
        ->and($completo['aplicadas'][0]['vigencia'])->toBe(\Hefesto\Modulos\Veterinaria\Enums\VigenciaVacuna::PorVencer)
        ->and($completo['pendientes'])->toBe([]); // la antirrábica pide 6 meses y la mascota tiene 5

    $recepcion = app(CalendarioDeMascota::class)->para(Escenario::usuario('recepcion'), $this->mascota, $hoy);
    expect($recepcion['aplicadas'][0])->not->toHaveKey('lote')->not->toHaveKey('laboratorio');
});

it('sin fecha de nacimiento el calendario muestra todo como edad desconocida', function () {
    $m = Escenario::mascota(null, ['fecha_nacimiento' => null, 'nombre' => 'Sin fecha']);
    Escenario::esquema(['nombre_vacuna' => 'Antirrábica', 'edad_minima_meses' => 6]);
    $cal = app(CalendarioDeMascota::class)->para($this->prof, $m, CarbonImmutable::parse('2026-06-15'));
    expect($cal['pendientes'])->toHaveCount(1)->and($cal['pendientes'][0]['edad_desconocida'])->toBeTrue();
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/CalculadoresDeVacunasTest.php tests/Generador/Modulos/Veterinaria/VacunasTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/CalculadoresDeVacunasTest.php tests/Generador/Modulos/Veterinaria/VacunasTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 5`.
5. Commit: `feat(veterinaria): vacunas con próxima dosis sin desborde, vigencia derivada, avisos y calendario`.

## Tarea 6 — `AccesoFicha`: bitácora de lecturas y denegaciones que falla cerrado

**Archivos:**
- `src/Ficha/BitacoraDeFicha.php`: `registrar(?Authenticatable $actor, ?string $mascotaId, AccionFicha $accion, string $recurso, ?string $motivo = null): void`.
  - `$recurso` ∈ `historial|consulta|control|prescripcion|vacuna|calendario|pdf|exportacion` (otro → `\InvalidArgumentException`).
  - Escribe con `AccesoFicha` en la conexión `config('veterinaria.bitacora.conexion')`, dentro de
    `DB::connection(<esa>)->transaction(...)`; en `pgsql`, primero `select set_config('hefesto.tenant_id', ?, true)`
    con el tenant del resolutor. Fuera de la transacción de la petición: un rollback de la conexión principal no la borra.
  - `actor_tipo` = `$actor?->getMorphClass()`, `actor_id` = clave como string; `ip_hash` = `HashVeterinario` con
    contexto `vet_accesos_ficha.ip` sobre `request()->ip()` (null sin IP); `user_agent` truncado a 240.
  - Si la escritura falla lanza `Ficha\BitacoraNoDisponible` (envuelve la causa). **Nunca** `report()` y seguir.
- `AccesoFicha`: `updating` y `deleting` lanzan `RegistroInmutable`.
- `src/Ficha/LectorDeFicha.php`: `historial(User $u, Mascota $m): Collection` (consultas con enmiendas),
  `consulta(User $u, Consulta $c): Consulta`, `calendarioCompleto(User $u, Mascota $m, CarbonImmutable $hoy): array`.
  Si `AccesoClinico::puede($u, 'ficha.ver')` es falso: registra `denegado` y lanza `AuthorizationException`. Si es
  verdadero: registra `ver` **antes** de devolver; si la bitácora falla, la excepción sube y no se devuelve nada.
- `RegistrarConsulta`, `AgregarEnmienda`, `RegistrarControl`, `RegistrarPrescripcion` y `AplicarVacuna` registran
  `escribir` al guardar y `denegado` cuando niegan.
- `src/Consola/PurgarBitacora.php`: `veterinaria:purgar-bitacora` — borra con el query builder (no con Eloquent) en
  `config('veterinaria.bitacora.conexion_purga') ?? config('veterinaria.bitacora.conexion')` las filas con
  `created_at` anterior a `now()->subYears(retencion_anios)`; imprime el conteo. El provider lo programa a diario.
- `src/Consola/PermisosBitacora.php`: `veterinaria:permisos-bitacora {rol}` — en `pgsql` y `mariadb`/`mysql` ejecuta
  `REVOKE UPDATE, DELETE ON vet_accesos_ficha FROM <rol>` (rol validado con `/^[a-z_][a-z0-9_]{0,62}$/`, si no sale 2);
  en sqlite imprime que no aplica y sale 0.

### Test — `tests/Generador/Modulos/Veterinaria/BitacoraDeFichaTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Enums\AccionFicha;
use Hefesto\Modulos\Veterinaria\Excepciones\RegistroInmutable;
use Hefesto\Modulos\Veterinaria\Ficha\BitacoraNoDisponible;
use Hefesto\Modulos\Veterinaria\Ficha\LectorDeFicha;
use Hefesto\Modulos\Veterinaria\Ficha\RegistrarConsulta;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->prof = Escenario::usuario('profesional');
    $this->profesional = Escenario::profesional($this->prof);
    $this->mascota = Escenario::mascota();
    Escenario::consulta($this->mascota, $this->profesional, ['diagnostico' => 'Sano']);
});

it('una lectura permitida queda registrada con actor, mascota y recurso', function () {
    $h = app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    expect($h)->toHaveCount(1);
    $a = Escenario::accesos()->sole();
    expect($a->accion)->toBe(AccionFicha::Ver)
        ->and($a->recurso)->toBe('historial')
        ->and($a->mascota_id)->toBe($this->mascota->id)
        ->and($a->actor_id)->toBe((string) $this->prof->id)
        ->and($a->actor_tipo)->toBe($this->prof->getMorphClass())
        ->and($a->tenant_id)->toBe('clinica-a');
});

it('una lectura denegada queda registrada aunque la transacción de la petición se revierta', function () {
    $recepcion = Escenario::usuario('recepcion');
    DB::beginTransaction();
    try {
        app(LectorDeFicha::class)->historial($recepcion, $this->mascota);
        $this->fail('Recepción no lee la ficha');
    } catch (AuthorizationException) {
        DB::rollBack();
    }
    expect(Escenario::accesos()->where('accion', AccionFicha::Denegado)->count())->toBe(1);
});

it('si la bitácora no se puede escribir, la ficha no se entrega', function () {
    config(['database.connections.bitacora_rota' => ['driver' => 'sqlite', 'database' => '/nonexistent/vet/bitacora.sqlite', 'prefix' => '']]);
    config(['veterinaria.bitacora.conexion' => 'bitacora_rota']);
    $entregado = null;
    expect(function () use (&$entregado) {
        $entregado = app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    })->toThrow(BitacoraNoDisponible::class);
    expect($entregado)->toBeNull();
});

it('las escrituras de ficha también quedan en la bitácora', function () {
    app(RegistrarConsulta::class)->registrar($this->prof, $this->mascota, ['motivo_consulta' => 'Vómitos']);
    expect(Escenario::accesos()->where('accion', AccionFicha::Escribir)->where('recurso', 'consulta')->count())->toBe(1);
});

it('la bitácora no se edita ni se borra desde el modelo', function () {
    app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    $a = Escenario::accesos()->sole();
    expect(fn () => $a->update(['motivo' => 'x']))->toThrow(RegistroInmutable::class)
        ->and(fn () => $a->delete())->toThrow(RegistroInmutable::class);
});

it('la IP se guarda como hash y no en claro', function () {
    $this->app['request']->server->set('REMOTE_ADDR', '203.0.113.9');
    app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    expect((string) Escenario::accesos()->sole()->ip_hash)->toStartWith('v1:')->not->toContain('203.0.113.9');
});

it('otra clínica no ve la bitácora de esta', function () {
    app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    Arranque::conTenant('clinica-b');
    expect(Escenario::accesos()->count())->toBe(0);
});

it('la purga borra solo lo más antiguo que la retención', function () {
    $this->travelTo(CarbonImmutable::parse('2020-01-10'));
    app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    $this->travelTo(CarbonImmutable::parse('2023-01-10'));
    app(LectorDeFicha::class)->historial($this->prof, $this->mascota);
    $this->travelTo(CarbonImmutable::parse('2026-06-15'));
    expect(Artisan::call('veterinaria:purgar-bitacora'))->toBe(0);
    expect(Escenario::accesos()->count())->toBe(1);
});

it('permisos-bitacora rechaza un nombre de rol inyectado', function () {
    expect(Artisan::call('veterinaria:permisos-bitacora', ['rol' => 'app; DROP TABLE users']))->toBe(2);
});
```

### Test PostgreSQL (CI) — `tests/Generador/Modulos/Veterinaria/BitacoraPostgresTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Veterinaria\Arranque;

it('tras permisos-bitacora el rol de la app inserta pero no borra ni edita la bitácora', function () {
    Arranque::registrarAutoload();
    $pg = Arranque::conexionPortable('PostgreSQL');
    if ($pg === null) {
        test()->markTestSkipped('Sin PORTABILIDAD_PGSQL_HOST: corre en el CI.');
    }
    Arranque::migrarEn($pg);
    $c = DB::connection($pg);
    $c->statement("DO \$\$ BEGIN IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'vet_app_prueba') THEN CREATE ROLE vet_app_prueba NOLOGIN NOSUPERUSER NOBYPASSRLS; END IF; END \$\$");
    $c->statement('GRANT USAGE ON SCHEMA public TO vet_app_prueba');
    $c->statement('GRANT SELECT, INSERT, UPDATE, DELETE ON vet_accesos_ficha TO vet_app_prueba');
    expect(Artisan::call('veterinaria:permisos-bitacora', ['rol' => 'vet_app_prueba', '--conexion' => $pg]))->toBe(0, Artisan::output());
    $c->beginTransaction();
    try {
        $c->statement('SET LOCAL ROLE vet_app_prueba');
        $c->select("select set_config('hefesto.tenant_id', 'clinica-a', true)");
        $id = (string) Str::ulid();
        $c->table('vet_accesos_ficha')->insert(['id' => $id, 'tenant_id' => 'clinica-a', 'accion' => 'ver', 'recurso' => 'historial', 'created_at' => now()]);
        expect(fn () => $c->table('vet_accesos_ficha')->where('id', $id)->delete())
            ->toThrow(QueryException::class, 'permission denied');
    } finally {
        while ($c->transactionLevel() > 0) {
            $c->rollBack();
        }
        DB::purge($pg);
    }
});
```
(`veterinaria:permisos-bitacora` acepta también `--conexion=`.)

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/BitacoraDeFichaTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/BitacoraDeFichaTest.php tests/Generador/Modulos/Veterinaria/BitacoraPostgresTest.php tests/Generador/Modulos/Veterinaria/FichaClinicaTest.php tests/Generador/Modulos/Veterinaria/VacunasTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 6`.
5. Commit: `feat(veterinaria): bitácora de accesos a la ficha que registra denegaciones y falla cerrado`.

## Tarea 7 — Citas del staff sobre la agenda común

**Archivos:**
- `src/Citas/AgendarCitaVeterinaria.php`:
  - `agendar(User $actor, Mascota $m, Servicio $s, Recurso $r, CarbonImmutable $inicio, ?string $motivo = null): CitaVeterinaria`.
    Exige `citas.gestionar`; mascota `fallecida` → `MascotaFallecida` (R-V7); `inactiva` se admite para el staff
    (spec §5.11). En una transacción: arma la `SolicitudDeReserva` con recurso, servicio, `cliente_id` =
    `$m->cliente_id`, fecha y hora de `$inicio` en `America/Santiago`; llama a `Agenda::reservar` (el traslape y el
    `lockForUpdate` son de `agenda`); crea `CitaVeterinaria(cita_id, mascota_id, motivo)`. Si `reservar` lanza, no
    queda nada.
  - `desdeIds(User $actor, array $datos): CitaVeterinaria` con `mascota_id`, `servicio_id`, `recurso_id`, `inicio`,
    `motivo`: resuelve cada id con el scope de tenant (`findOrFail`); el recurso tiene que ser de un `Profesional` de la
    clínica (`Profesional::where('recurso_id', …)->firstOrFail()`). Es la entrada que usa el panel: ninguna FK llega
    sin pasar por aquí.
- `src/Citas/TransicionarCita.php`: `aplicar(?User $actor, CitaVeterinaria $cv, string $accion, ?string $motivo = null): void`
  → `$cv->cita->transition($accion, ContextoDeTransicion::para($actor, $motivo))`.
- `src/Citas/PoliticaDeCancelacion.php`: `tutorPuedeCancelar(CitaVeterinaria $cv, CarbonImmutable $ahora): bool` —
  estado `pendiente` o `confirmada` y faltan al menos `config('veterinaria.cancelacion_tutor_horas')` horas (§10-6).
  La usa el portal (plan posterior); aquí se prueba el dominio.
- `CitaVeterinaria::scopeDelBloqueDeVacunacion(Builder $q, bool $vacunacion)` por el `PerfilServicio` del servicio de la cita.

### Test — `tests/Generador/Modulos/Veterinaria/CitasTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Citas\AgendarCitaVeterinaria;
use Hefesto\Modulos\Veterinaria\Citas\PoliticaDeCancelacion;
use Hefesto\Modulos\Veterinaria\Citas\TransicionarCita;
use Hefesto\Modulos\Veterinaria\Excepciones\MascotaFallecida;
use Hefesto\Modulos\Veterinaria\Ficha\ContextoDeTransicion;
use Hefesto\Modulos\Veterinaria\Models\CitaVeterinaria;
use Hefesto\StateMachine\TransitionErrorCode;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->travelTo(CarbonImmutable::parse('2026-12-01 09:00', 'America/Santiago'));
    $this->recepcion = Escenario::usuario('recepcion');
    $this->prof = Escenario::usuario('profesional');
    $this->profesional = Escenario::profesional($this->prof);
    $this->servicio = Escenario::servicio($this->profesional, 30, 0, false);
    $this->mascota = Escenario::mascota();
    $this->agendar = fn (string $hora, $mascota = null) => app(AgendarCitaVeterinaria::class)->agendar(
        $this->recepcion, $mascota ?? $this->mascota, $this->servicio, $this->profesional->recurso,
        CarbonImmutable::parse("2026-12-02 {$hora}", 'America/Santiago'), 'Control general');
});

it('agenda sobre la Cita de agenda con el tutor de la mascota y la extensión 1:1', function () {
    $cv = ($this->agendar)('10:00');
    expect($cv->cita)->not->toBeNull()
        ->and($cv->cita->cliente_id)->toBe($this->mascota->cliente_id)
        ->and($cv->cita->estado)->toBe('pendiente')
        ->and($cv->fresh()->motivo)->toBe('Control general');
});

it('no traslapa al mismo profesional y no deja la extensión huérfana', function () {
    ($this->agendar)('10:00');
    expect(fn () => ($this->agendar)('10:15'))->toThrow(\Throwable::class);
    expect(CitaVeterinaria::query()->count())->toBe(1);
    ($this->agendar)('10:30');
    expect(CitaVeterinaria::query()->count())->toBe(2);
});

it('una mascota fallecida no recibe citas; una inactiva sí, desde el staff', function () {
    $this->mascota->transition('inactivar', ContextoDeTransicion::para($this->recepcion));
    expect(($this->agendar)('11:00', $this->mascota->fresh()))->toBeInstanceOf(CitaVeterinaria::class);
    $this->mascota->fresh()->transition('registrar_fallecimiento', ContextoDeTransicion::para($this->prof, 'Insuficiencia renal terminal'));
    ($this->agendar)('12:00', $this->mascota->fresh());
})->throws(MascotaFallecida::class);

it('mostrador no agenda', function () {
    app(AgendarCitaVeterinaria::class)->agendar(Escenario::usuario('mostrador'), $this->mascota, $this->servicio,
        $this->profesional->recurso, CarbonImmutable::parse('2026-12-02 10:00', 'America/Santiago'));
})->throws(AuthorizationException::class);

it('IDOR: servicio, recurso o mascota de otra clínica no existen', function (string $campo) {
    Arranque::conTenant('clinica-b');
    $profB = Escenario::profesional(Escenario::usuario('profesional'));
    $ajenos = ['mascota_id' => Escenario::mascota()->id, 'servicio_id' => Escenario::servicio($profB)->id, 'recurso_id' => $profB->recurso_id];
    Arranque::conTenant('clinica-a');
    $datos = ['mascota_id' => $this->mascota->id, 'servicio_id' => $this->servicio->id, 'recurso_id' => $this->profesional->recurso_id,
        'inicio' => '2026-12-02 10:00', 'motivo' => 'Control'];
    $datos[$campo] = $ajenos[$campo];
    app(AgendarCitaVeterinaria::class)->desdeIds($this->recepcion, $datos);
})->with(['mascota_id', 'servicio_id', 'recurso_id'])->throws(ModelNotFoundException::class);

it('cancelar exige motivo y queda en el historial; atender sin consulta pasa de pendiente a completada', function () {
    $cv = ($this->agendar)('10:00');
    expect(Escenario::codigoDeRechazo(fn () => app(TransicionarCita::class)->aplicar($this->recepcion, $cv, 'cancelar')))
        ->toBe(TransitionErrorCode::ReasonRequired);
    app(TransicionarCita::class)->aplicar($this->recepcion, $cv, 'cancelar', 'La tutora avisó por teléfono');
    expect($cv->cita->fresh()->estado)->toBe('cancelada');

    $otra = ($this->agendar)('11:00');
    app(TransicionarCita::class)->aplicar($this->prof, $otra, 'atender');
    expect($otra->cita->fresh()->estado)->toBe('completada');
});

it('el tutor cancela solo con 24 horas de antelación (configurable)', function () {
    $cv = ($this->agendar)('10:00'); // 2026-12-02 10:00
    $politica = app(PoliticaDeCancelacion::class);
    expect($politica->tutorPuedeCancelar($cv, CarbonImmutable::parse('2026-12-01 09:59', 'America/Santiago')))->toBeTrue()
        ->and($politica->tutorPuedeCancelar($cv, CarbonImmutable::parse('2026-12-01 10:01', 'America/Santiago')))->toBeFalse();
    config(['veterinaria.cancelacion_tutor_horas' => 2]);
    expect($politica->tutorPuedeCancelar($cv, CarbonImmutable::parse('2026-12-02 07:30', 'America/Santiago')))->toBeTrue();
});

it('filtra las citas por bloque de vacunación', function () {
    ($this->agendar)('10:00');
    $vacunacion = Escenario::servicio($this->profesional, 10, 0, true);
    app(AgendarCitaVeterinaria::class)->agendar($this->recepcion, $this->mascota, $vacunacion, $this->profesional->recurso,
        CarbonImmutable::parse('2026-12-02 15:00', 'America/Santiago'));
    expect(CitaVeterinaria::query()->delBloqueDeVacunacion(true)->count())->toBe(1)
        ->and(CitaVeterinaria::query()->delBloqueDeVacunacion(false)->count())->toBe(1);
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 7 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/CitasTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 7 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/CitasTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 7`.
5. Commit: `feat(veterinaria): citas del staff sobre la agenda común, sin traslape y con IDOR cerrado`.

## Tarea 8 — Receta y carnet de vacunas en PDF con `Impresor` y `ArchivoEmitido`

**Archivos:**
- `resources/views/documentos/receta.blade.php` y `carnet_vacunas.blade.php` (vistas `veterinaria::documentos.*`,
  HTML simple para dompdf; leyenda fija «Indicación veterinaria. No constituye receta retenida ni documento
  tributario.»; el emisor lo pone `Impresor`).
- `src/Documentos/RecetaParaImprimir.php`: `desde(Prescripcion $p): array` con exactamente las claves
  `mascota` (`nombre`, `especie`), `tutor` (`nombre`), `profesional` (`nombre`, `registro`), `medicamento`, `dosis`,
  `via`, `frecuencia`, `duracion_dias`, `indicaciones`, `fecha`. **Sin** diagnóstico, examen ni evolución.
- `src/Documentos/CarnetParaImprimir.php`: `desde(User $u, Mascota $m, CarbonImmutable $hoy): array` con `mascota`,
  `tutor` y el calendario de `CalendarioDeMascota::para` (sin lote para quien no tiene `vacunas.ver_lote`).
- `src/Documentos/EmitirReceta.php`: `emitir(User $u, Prescripcion $p): ArchivoEmitido` — exige `receta.emitir`;
  `anulada` → `\DomainException`; `Impresor::pdf('veterinaria::documentos.receta', RecetaParaImprimir::desde($p))`;
  archiva en `ArchivoEmitido` con `origen` = la prescripción; registra en la bitácora `ver`/`pdf` (denegado si niega).
  `desdeId(User $u, string $id)` resuelve con el scope (`findOrFail`).
- `src/Documentos/EmitirCarnet.php`: `emitir(User $u, Mascota $m): ArchivoEmitido` — exige `carnet.emitir` (§10-18),
  `origen` = la mascota, bitácora `ver`/`pdf`.

### Test — `tests/Generador/Modulos/Veterinaria/DocumentosTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Documentos\CarnetParaImprimir;
use Hefesto\Modulos\Veterinaria\Documentos\EmitirCarnet;
use Hefesto\Modulos\Veterinaria\Documentos\EmitirReceta;
use Hefesto\Modulos\Veterinaria\Documentos\RecetaParaImprimir;
use Hefesto\Modulos\Veterinaria\Enums\AccionFicha;
use Hefesto\Modulos\Veterinaria\Ficha\ContextoDeTransicion;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->prof = Escenario::usuario('profesional');
    $this->profesional = Escenario::profesional($this->prof);
    $this->mascota = Escenario::mascota();
    $this->receta = Escenario::prescripcion($this->mascota, $this->profesional, ['medicamento' => 'Amoxicilina 250 mg']);
});

it('la receta lleva solo lo que el tutor necesita', function () {
    $datos = RecetaParaImprimir::desde($this->receta);
    expect(array_keys($datos))->toEqualCanonicalizing(['mascota', 'tutor', 'profesional', 'medicamento', 'dosis', 'via', 'frecuencia', 'duracion_dias', 'indicaciones', 'fecha'])
        ->and($datos['medicamento'])->toBe('Amoxicilina 250 mg');
    $html = view('veterinaria::documentos.receta', $datos)->render();
    expect($html)->toContain('Amoxicilina 250 mg')->toContain('No constituye receta retenida');
});

it('emite la receta como PDF archivado e inmutable, con su hash, y queda en la bitácora', function () {
    $archivo = app(EmitirReceta::class)->emitir($this->prof, $this->receta);
    expect($archivo->sha256)->toMatch('/^[0-9a-f]{64}$/')
        ->and($archivo->origen->is($this->receta))->toBeTrue()
        ->and(Escenario::accesos()->where('recurso', 'pdf')->where('accion', AccionFicha::Ver)->count())->toBe(1);
});

it('recepción no emite recetas y queda la denegación', function () {
    expect(fn () => app(EmitirReceta::class)->emitir(Escenario::usuario('recepcion'), $this->receta))->toThrow(AuthorizationException::class);
    expect(Escenario::accesos()->where('accion', AccionFicha::Denegado)->count())->toBe(1);
});

it('una receta anulada no se imprime', function () {
    $this->receta->transition('anular', ContextoDeTransicion::para($this->prof, 'Error de digitación en la dosis'));
    app(EmitirReceta::class)->emitir($this->prof, $this->receta->fresh());
})->throws(\DomainException::class);

it('IDOR: la receta de otra clínica no existe', function () {
    Arranque::conTenant('clinica-b');
    $ajena = Escenario::prescripcion(Escenario::mascota(), Escenario::profesional(Escenario::usuario('profesional')));
    Arranque::conTenant('clinica-a');
    app(EmitirReceta::class)->desdeId($this->prof, $ajena->id);
})->throws(ModelNotFoundException::class);

it('el carnet de recepción no trae lote ni laboratorio', function () {
    Escenario::vacuna($this->mascota, $this->profesional, ['lote' => 'LOTE-SECRETO-1', 'laboratorio' => 'Lab Demo']);
    $hoy = CarbonImmutable::now();
    $html = view('veterinaria::documentos.carnet_vacunas', CarnetParaImprimir::desde(Escenario::usuario('recepcion'), $this->mascota, $hoy))->render();
    expect($html)->toContain('Óctuple')->not->toContain('LOTE-SECRETO-1');
    $archivo = app(EmitirCarnet::class)->emitir(Escenario::usuario('recepcion'), $this->mascota);
    expect($archivo->origen->is($this->mascota))->toBeTrue();
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 8 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/DocumentosTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 8 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/DocumentosTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 8`.
5. Commit: `feat(veterinaria): receta y carnet de vacunas en PDF con el impresor común y archivo inmutable`.

## Tarea 9 — Mostrador: dispensación y aviso de receta para el POS

La venta no tiene tablas en este módulo (spec O4): la hace el POS (§1.2) sobre `articulos`, `documentos`, `caja` e
`inventario`. Este módulo entrega lo que el POS consumirá; conectarlo es del plan del POS.

**Archivos:**
- `src/Mostrador/PrescripcionParaMostrador.php`: `final readonly class` con `id`, `medicamento`, `dosis`, `estado`;
  `static desde(User $u, Prescripcion $p): self` — exige `mostrador.dispensar` y registra `ver`/`prescripcion` en la
  bitácora (denegado si niega).
- `src/Mostrador/DispensarPrescripcion.php`: `dispensar(User $u, Prescripcion $p): PrescripcionParaMostrador` —
  transición `dispensar` con `ContextoDeTransicion::para($u)`.
- `src/Mostrador/AvisoDeReceta.php`: `faltantes(Mascota $m, list<string> $articulosConReceta, CarbonImmutable $hoy): list<string>`
  (R-V6, §10-5 y §10-13): devuelve los nombres de artículo que no tienen una prescripción `emitida` vigente
  (`fecha + (duracion_dias ?? receta_vigencia_por_omision_dias) ≥ hoy`) cuyo medicamento coincida por texto
  normalizado (`Str::lower(Str::ascii())`, sin espacios repetidos; coincide si uno contiene al otro). Solo avisa: nunca lanza.
- `src/Veterinaria.php`: `static mostradorActivo(): bool` = `(bool) config('veterinaria.mostrador')`.

### Test — `tests/Generador/Modulos/Veterinaria/MostradorTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Mostrador\AvisoDeReceta;
use Hefesto\Modulos\Veterinaria\Mostrador\DispensarPrescripcion;
use Hefesto\Modulos\Veterinaria\Mostrador\PrescripcionParaMostrador;
use Hefesto\Modulos\Veterinaria\Veterinaria;
use Illuminate\Auth\Access\AuthorizationException;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->profesional = Escenario::profesional(Escenario::usuario('profesional'));
    $this->mascota = Escenario::mascota();
});

it('el mostrador ve solo medicamento, dosis y estado, y dispensa', function () {
    $p = Escenario::prescripcion($this->mascota, $this->profesional, ['indicaciones' => 'Dato clínico reservado']);
    $mostrador = Escenario::usuario('mostrador');
    $vista = PrescripcionParaMostrador::desde($mostrador, $p);
    expect(array_keys(get_object_vars($vista)))->toBe(['id', 'medicamento', 'dosis', 'estado']);
    $r = app(DispensarPrescripcion::class)->dispensar($mostrador, $p);
    expect($r->estado)->toBe('dispensada')
        ->and(Escenario::accesos()->where('recurso', 'prescripcion')->count())->toBeGreaterThanOrEqual(1);
});

it('recepción no ve prescripciones en el mostrador', function () {
    PrescripcionParaMostrador::desde(Escenario::usuario('recepcion'), Escenario::prescripcion($this->mascota, $this->profesional));
})->throws(AuthorizationException::class);

it('avisa por cada artículo con receta sin prescripción vigente que lo nombre', function () {
    $this->travelTo(CarbonImmutable::parse('2026-06-15'));
    Escenario::prescripcion($this->mascota, $this->profesional, ['medicamento' => 'Amoxicilina 250 mg', 'fecha' => '2026-06-10', 'duracion_dias' => 7]);
    Escenario::prescripcion($this->mascota, $this->profesional, ['medicamento' => 'Meloxicam', 'fecha' => '2026-05-01', 'duracion_dias' => null]);
    $hoy = CarbonImmutable::parse('2026-06-15');
    expect(app(AvisoDeReceta::class)->faltantes($this->mascota, ['AMOXICILINA 250 MG x 10 comp', 'Meloxicam gotas', 'Prednisona'], $hoy))
        ->toBe(['Meloxicam gotas', 'Prednisona']); // Meloxicam sin duración: 30 días desde el 1-may, vencida
    expect(app(AvisoDeReceta::class)->faltantes($this->mascota, ['Meloxicam gotas'], CarbonImmutable::parse('2026-05-20')))->toBe([])
        ->and(app(AvisoDeReceta::class)->faltantes($this->mascota, ['Amoxicilina'], CarbonImmutable::parse('2026-06-18')))->toBe(['Amoxicilina']);
});

it('el gancho del POS viene apagado por omisión', function () {
    expect(Veterinaria::mostradorActivo())->toBeFalse();
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 9 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/MostradorTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 9 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/MostradorTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 9`.
5. Commit: `feat(veterinaria): dispensación en mostrador y aviso de receta para el POS`.

## Tarea 10 — Panel Filament del staff con extensiones de las piezas

Sigue `blade-livewire-design` (Filament 5, `->spa()` del `AdminPanelProvider`). Nada de React aquí.

**Archivos:**
- `src/Filament/VeterinariaPlugin.php` (como `RequerimientosPlugin`): id `veterinaria`; recursos `MascotaResource`,
  `EsquemaVacunacionResource`, `ProfesionalResource`, `AccesoFichaResource`; página `CalendarioDeVacunas`. En `boot()`
  registra con `ExtensionesDeRecurso::registrar`:
  - `(ClienteResource::class, 'relaciones', fn () => [MascotasRelationManager::class])` y
    `(ClienteResource::class, 'pestanas', …)` con «Perfil del tutor» (`comuna`, aviso de privacidad informado y versión);
  - `(ServicioResource::class, 'campos', …)` con el `Toggle` «Bloque de vacunación» sobre `PerfilServicio`;
  - `(<página de agenda>::class, 'columnas', …)` con la columna «Mascota» y el filtro por bloque.
- `src/Policies/{Mascota,EsquemaVacunacion,Profesional}Policy.php` con los permisos `view_any_mascota`,
  `view_mascota`, `create_mascota`, `update_mascota`, `view_any_esquema_vacunacion`, `update_esquema_vacunacion`,
  `view_any_profesional`, `update_profesional`; registradas por el provider.
- `MascotaResource`: lista (nombre, especie, tutor, estado; búsqueda por nombre en claro y por microchip exacto con
  `conMicrochip`), páginas `index`, `create`, `edit`, `view`. Formularios: toda FK por `Select` con opciones del scope
  de tenant; `cliente_id` con búsqueda exacta por RUT o correo de `clientes`. Acciones de transición con
  `StateMachineActions::for(Mascota::class, fn ($r) => ContextoDeTransicion::para(auth()->user()))`.
  Relation managers: `ConsultasRelationManager` (con enmiendas en su vista), `ControlesRelationManager`,
  `PrescripcionesRelationManager`, `VacunasRelationManager`, `CitasRelationManager`. Los cuatro primeros:
  `canViewForRecord` = `AccesoClinico::puede(auth()->user(), 'ficha.ver')`, y la consulta de la tabla pasa por
  `LectorDeFicha` (así cada apertura queda en la bitácora). Escribir usa los servicios de las Tareas 4 a 8; ningún
  formulario guarda un modelo clínico directo.
- `EsquemaVacunacionResource`: editar con `esquemas.editar`; acción «Marcar verificado» visible solo con
  `esquemas.verificar` (`GestionarEsquemas`). Aviso visible «Esquema de ejemplo, no verificado» cuando `verificado=false`.
- `ProfesionalResource` sobre `Profesional` + su `Recurso` (nombre, registro, especialidad, usuario).
- `AccesoFichaResource`: solo `index`; `canAccess()` = `AccesoClinico::puede(user, 'bitacora.ver')` **y** MFA
  reciente (mismo criterio que `ContextoDeTransicion`); filtros por actor, mascota, acción y fecha; sin crear, editar ni borrar.
- `CalendarioDeVacunas` (página): atrasadas y por vencer de toda la clínica, con `calendario.ver`; sin lote.
- Textos en español; etiquetas y errores descritos en texto (WCAG 2.2 AA).

### Test — `tests/Generador/Modulos/Veterinaria/Filament/PanelVeterinariaTest.php`

`tests/Generador/Modulos/Veterinaria/Filament/ArranquePanel.php` replica el de req-filament: `preparar(object $test, string $tenant = 'clinica-a')`
(llama a `Arranque::preparar()`, tenant controlado por `$test->tenant`, crea los permisos de las policies y
`access_panel_admin`, monta `VeterinariaPlugin` en el panel `admin`, registra rutas, `Filament::setCurrentPanel`) y
`usuario(array $permisos = [], array $roles = []): User`.

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Agenda\Filament\Resources\ServicioResource;
use Hefesto\Modulos\Clientes\Filament\Resources\ClienteResource;
use Hefesto\Modulos\Veterinaria\Enums\AccionFicha;
use Hefesto\Modulos\Veterinaria\Filament\Resources\AccesoFichaResource;
use Hefesto\Modulos\Veterinaria\Filament\Resources\EsquemaVacunacionResource;
use Hefesto\Modulos\Veterinaria\Filament\Resources\MascotaResource;
use Hefesto\Modulos\Veterinaria\Filament\Resources\MascotaResource\Pages\ViewMascota;
use Hefesto\Modulos\Veterinaria\Filament\Resources\MascotaResource\RelationManagers\ConsultasRelationManager;
use Tests\Generador\Modulos\Veterinaria\Escenario;
use Tests\Generador\Modulos\Veterinaria\Filament\ArranquePanel;

use function Pest\Livewire\livewire;

beforeEach(function () {
    ArranquePanel::preparar($this);
    $this->profesional = Escenario::profesional(Escenario::usuario('profesional'));
    $this->mascota = Escenario::mascota();
    Escenario::consulta($this->mascota, $this->profesional, ['diagnostico' => 'Dermatitis atópica']);
});

it('sin permiso no entra a mascotas y con permiso sí', function () {
    $this->actingAs(ArranquePanel::usuario())->get(MascotaResource::getUrl('index'))->assertForbidden();
    $this->actingAs(ArranquePanel::usuario(['view_any_mascota'], ['recepcion']))->get(MascotaResource::getUrl('index'))->assertOk();
});

it('una mascota de otra clínica da 404 incluso a super_admin', function () {
    $this->tenant = 'clinica-b';
    $ajena = Escenario::mascota();
    $this->tenant = 'clinica-a';
    $this->actingAs(ArranquePanel::usuario([], ['super_admin']))
        ->get(MascotaResource::getUrl('view', ['record' => $ajena]))->assertNotFound();
});

it('la pestaña clínica la ve el profesional, no el administrador ni el super_admin', function () {
    $ver = fn () => ConsultasRelationManager::canViewForRecord($this->mascota, ViewMascota::class);
    $this->actingAs(ArranquePanel::usuario(['view_mascota'], ['administrador']));
    expect($ver())->toBeFalse();
    $this->actingAs(ArranquePanel::usuario([], ['super_admin']));
    expect($ver())->toBeFalse();
    $this->actingAs(ArranquePanel::usuario(['view_mascota'], ['profesional']));
    expect($ver())->toBeTrue();
});

it('el administrador ve la mascota sin texto clínico', function () {
    $this->actingAs(ArranquePanel::usuario(['view_any_mascota', 'view_mascota'], ['administrador']))
        ->get(MascotaResource::getUrl('view', ['record' => $this->mascota]))
        ->assertOk()->assertSee('Firulais')->assertDontSee('Dermatitis atópica');
});

it('abrir las consultas desde el panel queda en la bitácora', function () {
    $this->actingAs(ArranquePanel::usuario(['view_mascota'], ['profesional']));
    livewire(ConsultasRelationManager::class, ['ownerRecord' => $this->mascota, 'pageClass' => ViewMascota::class])
        ->assertOk()->assertSee('Dermatitis atópica');
    expect(Escenario::accesos()->where('accion', AccionFicha::Ver)->where('recurso', 'historial')->count())->toBeGreaterThanOrEqual(1);
});

it('las transiciones de la mascota aparecen como acciones según el rol', function () {
    $this->actingAs(ArranquePanel::usuario(['view_mascota'], ['profesional']));
    livewire(ViewMascota::class, ['record' => $this->mascota->getKey()])->assertActionVisible('registrar_fallecimiento');
    $this->actingAs(ArranquePanel::usuario(['view_mascota'], ['recepcion']));
    livewire(ViewMascota::class, ['record' => $this->mascota->getKey()])->assertActionHidden('registrar_fallecimiento');
});

it('la bitácora la ve solo el administrador con MFA reciente, y no se edita', function () {
    $url = AccesoFichaResource::getUrl('index');
    $this->actingAs(ArranquePanel::usuario([], ['profesional']))->get($url)->assertForbidden();
    $admin = ArranquePanel::usuario([], ['administrador']);
    $this->actingAs($admin)->get($url)->assertForbidden();
    $this->actingAs($admin)->withSession(['auth.mfa_confirmado_en' => now()->getTimestamp()])->get($url)->assertOk();
    expect(array_keys(AccesoFichaResource::getPages()))->toBe(['index']);
});

it('marcar un esquema como verificado es solo del profesional', function () {
    $e = Escenario::esquema();
    $this->actingAs(ArranquePanel::usuario(['view_any_esquema_vacunacion', 'update_esquema_vacunacion'], ['administrador']));
    livewire(EsquemaVacunacionResource\Pages\EditEsquemaVacunacion::class, ['record' => $e->getKey()])->assertActionHidden('marcar_verificado');
    $this->actingAs(ArranquePanel::usuario(['view_any_esquema_vacunacion', 'update_esquema_vacunacion'], ['profesional']));
    livewire(EsquemaVacunacionResource\Pages\EditEsquemaVacunacion::class, ['record' => $e->getKey()])
        ->assertActionVisible('marcar_verificado')->callAction('marcar_verificado');
    expect($e->fresh()->verificado)->toBeTrue();
});

it('las extensiones aparecen en los recursos de clientes y agenda sin copiarlos', function () {
    $this->actingAs(ArranquePanel::usuario([], ['super_admin']));
    $this->get(ClienteResource::getUrl('edit', ['record' => $this->mascota->tutor]))->assertOk()->assertSee('Mascotas');
    $servicio = Escenario::servicio($this->profesional);
    $this->get(ServicioResource::getUrl('edit', ['record' => $servicio]))->assertOk()->assertSee('Bloque de vacunación');
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 10 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/Filament'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 10 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/Filament'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 10`.
5. Commit: `feat(veterinaria): panel del staff con ficha protegida, bitácora y extensiones de clientes y agenda`.

## Tarea 11 — Ley 21.719: fuente de datos del cliente, supresión que conserva la ficha disociada y registro de tratamiento

**Archivos:**
- `src/Privacidad/FuenteVeterinaria.php` implementa `FuenteDeDatosDelCliente`; el provider la registra con
  `Clientes::registrarFuente()` en `boot()`.
  - `clave(): string` = `'veterinaria'`.
  - `exportar(Cliente $c): array` = `['perfil' => {comuna, aviso_privacidad_version, aviso_informado_en}|null,
    'mascotas' => [{nombre, especie, raza, sexo, fecha_nacimiento, microchip, color, estado,
    'citas' => [{inicio, estado, motivo}], 'vacunas' => [{nombre_vacuna, fecha_aplicacion, proxima_dosis_en, estado}],
    'prescripciones' => [{fecha, medicamento, dosis, via, frecuencia, duracion_dias, estado}]}]]`, descifrado. Sin
    texto de consultas (la ficha completa se exporta aparte, con step-up). Registra `exportar`/`exportacion` en la
    bitácora por cada mascota, con actor `auth()->user()` o null.
  - `suprimir(Cliente $c, string $fundamento): void`, en la transacción que abre `clientes`: borra
    `vet_perfiles_tutor`; por cada mascota pone `nombre = 'Mascota '.<8 hex de HashVeterinario(contexto
    vet_mascotas.seudonimo, id)>` (determinista), `microchip`, `microchip_hash` y `color` en null; cancela con
    `TransicionarCita` (actor null = `sistema`) las citas futuras en estados que bloquean, con motivo «Supresión de datos
    personales» (§10-17); **no** toca consultas, controles, prescripciones, vacunas, enmiendas ni bitácora. Si algo
    falla, lanza (y `clientes` revierte todo).
- Atributos `#[Tratamiento]` (`App\Privacidad\Registro\Tratamiento`) en `PerfilTutor`, `Profesional`, `Mascota`,
  `CitaVeterinaria`, `Consulta`, `Enmienda`, `Control`, `Prescripcion`, `Vacuna` y `AccesoFicha`, con `categoria`,
  `finalidad`, `baseLicitud` y `conservacion` de la tabla de la spec §5.7 (contrato para ficha y tutor, interés
  legítimo para la bitácora con su ponderación en `finalidad`, contrato para profesionales). Conservación de ficha:
  «Conservada disociada; plazo legal por confirmar (spec §10-1)».

### Test — `tests/Generador/Modulos/Veterinaria/PrivacidadTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Veterinaria\Citas\AgendarCitaVeterinaria;
use Hefesto\Modulos\Veterinaria\Enums\AccionFicha;
use Hefesto\Modulos\Veterinaria\Models\Consulta;
use Hefesto\Modulos\Veterinaria\Models\PerfilTutor;
use Hefesto\Modulos\Veterinaria\Privacidad\FuenteVeterinaria;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Veterinaria\Arranque;
use Tests\Generador\Modulos\Veterinaria\Escenario;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->travelTo(CarbonImmutable::parse('2026-12-01 09:00', 'America/Santiago'));
    $this->prof = Escenario::usuario('profesional');
    $this->profesional = Escenario::profesional($this->prof);
    $this->tutor = Escenario::tutor();
    PerfilTutor::create(['cliente_id' => $this->tutor->id, 'comuna' => 'Ñuñoa', 'aviso_privacidad_version' => 'v1', 'aviso_informado_en' => now()]);
    $this->mascota = Escenario::mascota($this->tutor, ['microchip' => '985112003456789', 'color' => 'café']);
    Escenario::consulta($this->mascota, $this->profesional, ['diagnostico' => 'Otitis']);
    Escenario::prescripcion($this->mascota, $this->profesional, ['medicamento' => 'Amoxicilina 250 mg']);
    Escenario::vacuna($this->mascota, $this->profesional);
});

it('la exportación del cliente trae el bloque veterinaria descifrado y queda en la bitácora', function () {
    $datos = $this->tutor->exportarDatosPersonales();
    expect($datos)->toHaveKey('veterinaria');
    $m = $datos['veterinaria']['mascotas'][0];
    expect($m['nombre'])->toBe('Firulais')
        ->and($m['microchip'])->toBe('985112003456789')
        ->and($m['prescripciones'][0]['medicamento'])->toBe('Amoxicilina 250 mg')
        ->and($m['vacunas'])->toHaveCount(1)
        ->and($m)->not->toHaveKey('consultas')
        ->and(Escenario::accesos()->where('accion', AccionFicha::Exportar)->count())->toBe(1);
});

it('suprimir borra el perfil, seudonimiza la mascota y conserva la ficha disociada', function () {
    $antes = Consulta::query()->count();
    app(FuenteVeterinaria::class)->suprimir($this->tutor, 'Solicitud ARCOP del titular');
    $m = $this->mascota->fresh();
    expect(PerfilTutor::query()->count())->toBe(0)
        ->and($m->nombre)->toMatch('/^Mascota [0-9a-f]{8}$/')
        ->and($m->microchip)->toBeNull()->and($m->microchip_hash)->toBeNull()->and($m->color)->toBeNull()
        ->and($m->especie->value)->toBe('canino')
        ->and(Consulta::query()->count())->toBe($antes);
    app(FuenteVeterinaria::class)->suprimir($this->tutor, 'Solicitud ARCOP del titular');
    expect($this->mascota->fresh()->nombre)->toBe($m->nombre); // determinista e idempotente
});

it('suprimir cancela las citas futuras activas con rol sistema', function () {
    $cv = app(AgendarCitaVeterinaria::class)->agendar(Escenario::usuario('recepcion'), $this->mascota,
        Escenario::servicio($this->profesional), $this->profesional->recurso, CarbonImmutable::parse('2026-12-03 10:00', 'America/Santiago'));
    app(FuenteVeterinaria::class)->suprimir($this->tutor, 'Solicitud ARCOP del titular');
    expect($cv->cita->fresh()->estado)->toBe('cancelada')
        ->and(DB::table('com_transiciones')->where('modelo_id', $cv->cita_id)->where('accion', 'cancelar')->value('actor_rol'))->toBe('sistema');
});

it('la fuente queda registrada en clientes con la clave veterinaria', function () {
    expect(app(FuenteVeterinaria::class)->clave())->toBe('veterinaria');
});

it('registro:tratamiento --estricto sale 0 con los modelos del módulo', function () {
    $salida = 'storage/framework/testing/rat-veterinaria.json';
    expect(Artisan::call('registro:tratamiento', [
        '--estricto' => true, '--formato' => 'json',
        '--directorio' => 'presets/modulos/veterinaria/src/Models',
        '--namespace' => 'Hefesto\\Modulos\\Veterinaria\\Models',
        '--salida' => $salida,
    ]))->toBe(0, Artisan::output());
    @unlink(base_path($salida));
});

it('ningún texto del módulo cita la Ley 19.628 sin la 21.719', function () {
    $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('presets/modulos/veterinaria'), FilesystemIterator::SKIP_DOTS));
    foreach ($it as $archivo) {
        foreach (file($archivo->getPathname()) ?: [] as $n => $linea) {
            if (str_contains($linea, '19.628')) {
                expect($linea)->toContain('21.719', $archivo->getPathname().':'.($n + 1));
            }
        }
    }
});

it('ni el historial ni activity_log guardan PII del tutor', function () {
    app(FuenteVeterinaria::class)->suprimir($this->tutor, 'Solicitud ARCOP del titular');
    $log = DB::table('activity_log')->pluck('properties')->implode(' ').DB::table('com_transiciones')->pluck('motivo')->implode(' ');
    expect($log)->not->toContain('Tutora Demo')->not->toContain('11.111.111')->not->toContain('985112003456789');
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 11 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/PrivacidadTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 11 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/PrivacidadTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 11`.
5. Commit: `feat(veterinaria): exportación y supresión por la fuente del cliente, ficha disociada y registro de tratamiento`.

## Tarea 12 — Migración desde el MVP con el importador «estado JSON → tablas» (orden de César, 1-dic)

**Por qué y qué.** «Pasar los MVPs con código custom a Hefesto». El MVP de veterinaria no tiene datos reales (spec
§7), así que esta tarea prueba el camino de punta a punta con el escenario del seeder del MVP, para que el día que una
clínica traiga datos el importador ya funcione. El MVP es Laravel + PostgreSQL, no un estado JSON: el fixture es el
volcado de su seeder llevado al formato de estado del importador.

**Diagnóstico propio de la tarea** (MVP `~/Dev/personal/mvp/hefesto-app-veterinaria`, solo lectura, `35c7762`):
- `api/database/seeders/ClinicaDeEjemploSeeder.php`: 1 tutor (l.158-170), 1 profesional (l.99-108), 6 tipos de
  atención (l.137-144), 2 mascotas (l.173-210), 7 esquemas (l.225-233), 3 vacunas (l.262-311), 2 consultas, 2 controles
  y 1 prescripción (l.346-411), 2 citas (l.413-452), 4 usuarios (l.111-133), 3 productos y 1 venta (l.454-522).
- **Los dos RUT del seeder son inválidos**: tutor `12.345.678-9` (el DV correcto es 5) y profesional `15.555.555-5`
  (el DV correcto es 6). Es justo el caso del anexo B P6.
- La columna del MVP se llama `proxima_dose_en` (spec §5.2): el mapeador la traduce a `proxima_dosis_en`.
- Usuarios: no se importan (la identidad es del núcleo, U2). Productos y ventas: no se importan aquí (van con el POS y
  `articulos`). El precio de los tipos de atención tampoco (va con `articulos`). El informe los lista como omitidos.

**Archivos:**
- `tests/Generador/Modulos/Veterinaria/fixtures/mvp/clinica-de-ejemplo.json` — **exactamente** este contenido
  (fechas fijadas para el test; correos llevados a `@demo.invalid`):

```json
{
  "format": "hefesto-veterinaria",
  "version": 1,
  "origen": "hefesto-app-veterinaria ClinicaDeEjemploSeeder (35c7762), fechas fijadas al 2026-12-01",
  "state": {
    "tutores": [
      {"id": "tut-1", "rut": "12.345.678-9", "nombres": "Javiera", "apellidos": "Muñoz", "telefono": "+56987654321", "correo": "javiera.munoz@demo.invalid", "direccion": "Av. Siempre Viva 742", "comuna": "Ñuñoa", "activo": true}
    ],
    "profesionales": [
      {"id": "pro-1", "nombre": "Dra. Camila Rios", "rut": "15.555.555-5", "registro_profesional": "EJEMPLO-NO-VERIFICADO", "especialidad": "Medicina de animales pequeños", "activo": true}
    ],
    "tipos_atencion": [
      {"id": "ta-1", "nombre": "Consulta general", "duracion_minutos": 30, "bloque_vacunacion": false, "precio": 25000},
      {"id": "ta-2", "nombre": "Control de seguimiento", "duracion_minutos": 15, "bloque_vacunacion": false, "precio": 12000},
      {"id": "ta-3", "nombre": "Vacunación", "duracion_minutos": 10, "bloque_vacunacion": true, "precio": 15000},
      {"id": "ta-4", "nombre": "Desparasitación", "duracion_minutos": 10, "bloque_vacunacion": true, "precio": 14000},
      {"id": "ta-5", "nombre": "Cirugía menor", "duracion_minutos": 60, "bloque_vacunacion": false, "precio": 85000},
      {"id": "ta-6", "nombre": "Urgencia", "duracion_minutos": 45, "bloque_vacunacion": false, "precio": 45000}
    ],
    "mascotas": [
      {"id": "mas-1", "tutor_id": "tut-1", "nombre": "Firulais", "especie": "canino", "raza": "Mestizo", "sexo": "macho", "fecha_nacimiento": "2022-12-01", "peso_kg": 24.8, "altura_cm": 58.0, "color": "Café con manchas blancas", "microchip": "985112003456789", "esterilizado": true, "activo": true},
      {"id": "mas-2", "tutor_id": "tut-1", "nombre": "Michi", "especie": "felino", "raza": "Europeo común", "sexo": "hembra", "fecha_nacimiento": "2024-12-01", "peso_kg": 4.3, "altura_cm": 25.0, "color": "Gris atigrado", "microchip": null, "esterilizado": true, "activo": true}
    ],
    "esquemas_vacunacion": [
      {"id": "esq-1", "especie": "canino", "nombre_vacuna": "Vacuna polivalente (ejemplo)", "dosis_numero": 1, "edad_minima_meses": 8, "intervalo_meses": 3, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true},
      {"id": "esq-2", "especie": "canino", "nombre_vacuna": "Vacuna polivalente (ejemplo)", "dosis_numero": 2, "edad_minima_meses": 3, "intervalo_meses": 3, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true},
      {"id": "esq-3", "especie": "canino", "nombre_vacuna": "Vacuna polivalente (ejemplo)", "dosis_numero": 3, "edad_minima_meses": 6, "intervalo_meses": 12, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true},
      {"id": "esq-4", "especie": "canino", "nombre_vacuna": "Antiparasitario (ejemplo)", "dosis_numero": 1, "edad_minima_meses": 2, "intervalo_meses": 3, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true},
      {"id": "esq-5", "especie": "felino", "nombre_vacuna": "Vacuna polivalente felina (ejemplo)", "dosis_numero": 1, "edad_minima_meses": 8, "intervalo_meses": 3, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true},
      {"id": "esq-6", "especie": "felino", "nombre_vacuna": "Vacuna polivalente felina (ejemplo)", "dosis_numero": 2, "edad_minima_meses": 4, "intervalo_meses": 3, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true},
      {"id": "esq-7", "especie": "felino", "nombre_vacuna": "Vacuna polivalente felina (ejemplo)", "dosis_numero": 3, "edad_minima_meses": 6, "intervalo_meses": 12, "refuerzo_meses": null, "verificado": false, "fuente": "EJEMPLO DE LA SEMILLA. No proviene de ninguna fuente oficial.", "activo": true}
    ],
    "vacunas": [
      {"id": "vac-1", "mascota_id": "mas-1", "esquema_id": "esq-2", "profesional_id": "pro-1", "fecha_aplicacion": "2026-07-01", "proxima_dose_en": "2026-10-01", "lote": "LOTE-DEMO-0001", "laboratorio": "Laboratorio de ejemplo", "estado": "aplicada"},
      {"id": "vac-2", "mascota_id": "mas-1", "esquema_id": "esq-3", "profesional_id": "pro-1", "fecha_aplicacion": "2025-08-01", "proxima_dose_en": "2026-08-01", "lote": "LOTE-DEMO-0002", "laboratorio": "Laboratorio de ejemplo", "estado": "aplicada"},
      {"id": "vac-3", "mascota_id": "mas-2", "esquema_id": "esq-6", "profesional_id": "pro-1", "fecha_aplicacion": "2026-08-01", "proxima_dose_en": "2026-11-01", "lote": "LOTE-DEMO-GATO-0001", "laboratorio": "Laboratorio de ejemplo", "estado": "aplicada"}
    ],
    "consultas": [
      {"id": "con-1", "mascota_id": "mas-1", "profesional_id": "pro-1", "fecha": "2026-07-01T10:00:00-04:00", "motivo_consulta": "Control general anual", "examen_fisico": "Temperatura 38,4 °C. FC 92. Pulmones limpios.", "diagnostico": "SANO. Sin hallazgos.", "tratamiento": "Desparasitación interna y externa.", "evolucion": "Peso estable. Buen estado general."},
      {"id": "con-2", "mascota_id": "mas-2", "profesional_id": "pro-1", "fecha": "2026-08-01T11:00:00-04:00", "motivo_consulta": "No come desde ayer", "examen_fisico": "Temperatura 38,9 °C. Abdomen sensible a la palpación.", "diagnostico": "Gastritis aguda, probable cambio de alimento.", "tratamiento": "Dieta blanda 3 días. Antiemético por 2 días.", "evolucion": "Continuar con dieta y control en 5 días."}
    ],
    "controles": [
      {"id": "ctl-1", "mascota_id": "mas-1", "consulta_id": "con-1", "profesional_id": "pro-1", "fecha": "2026-07-01T10:30:00-04:00", "descripcion": "Revisar piel y estado del pelaje.", "proximo_control_en": "2027-01-01", "cumplido": false},
      {"id": "ctl-2", "mascota_id": "mas-2", "consulta_id": "con-2", "profesional_id": "pro-1", "fecha": "2026-08-01T11:30:00-04:00", "descripcion": "Control de la dieta y del síntoma.", "proximo_control_en": "2026-08-06", "cumplido": true}
    ],
    "prescripciones": [
      {"id": "pre-1", "mascota_id": "mas-2", "consulta_id": "con-2", "profesional_id": "pro-1", "fecha": "2026-08-01T11:15:00-04:00", "medicamento": "Antiemético de ejemplo", "dosis": "Media dosis por toma", "via": "Oral", "frecuencia": "Cada 8 horas", "duracion_dias": 2, "indicaciones": "Mezclar con algo de comida.", "estado": "emitida"}
    ],
    "citas": [
      {"id": "cit-1", "mascota_id": "mas-1", "tutor_id": "tut-1", "profesional_id": "pro-1", "tipo_atencion_id": "ta-3", "inicio": "2026-12-02T10:00:00-03:00", "fin": "2026-12-02T10:10:00-03:00", "estado": "confirmada", "motivo": "Vacunación anual"},
      {"id": "cit-2", "mascota_id": "mas-2", "tutor_id": "tut-1", "profesional_id": "pro-1", "tipo_atencion_id": "ta-1", "inicio": "2026-12-03T16:30:00-03:00", "fin": "2026-12-03T17:00:00-03:00", "estado": "pendiente", "motivo": "Control del peso y del apetito"}
    ]
  }
}
```

- `src/Importacion/MapeadorVeterinariaMvp.php` implementa `Mapeador` de `importador` para `formato()` =
  `'hefesto-veterinaria'`; el provider lo registra con `Importador::registrar()`. Implementa los métodos del contrato
  real; la semántica es esta, sin más:

| Colección (orden por `dependeDe`) | Destino | Reglas |
|---|---|---|
| `tutores` | `Cliente` (`tipo=persona`, `nombre` = `nombres + ' ' + apellidos`, `rut`, `correo`, `telefono`, `direccion`) + `PerfilTutor(comuna)` | el RUT inválido lo resuelve el importador (P6: rechazo por omisión; con `--rut-invalido=prospecto`, `rut` null). Usa el mapeador `customers` de `clientes` si el contrato lo permite; si no, `Cliente::create` |
| `profesionales` | `Recurso(nombre, activo)` + `Profesional(recurso_id, rut, registro_profesional, especialidad)`, `user_id` null | RUT inválido: misma política que el tutor (rechazo, o `rut` null con `prospecto`) |
| `tipos_atencion` | `Servicio(nombre, duracion = duracion_minutos, buffer = 0)` habilitado para todos los recursos importados + `PerfilServicio(bloque_vacunacion)` | `precio` se omite y se informa |
| `mascotas` | `Mascota` | `tutor_id` por `imp_origenes`; `activo=false` → `estado=inactiva` |
| `esquemas_vacunacion` | `EsquemaVacunacion` | tal cual |
| `vacunas` | `Vacuna` | `proxima_dose_en` → `proxima_dosis_en`; `nombre_vacuna` del esquema; sin pasar por `AplicarVacuna` (no hay avisos en datos históricos) |
| `consultas` | `Consulta` | `estado=cerrada`, `cerrada_en = fecha` (son pasadas; quedan inmutables) |
| `controles` | `Control` | `cumplido` → `estado` `cumplido`/`pendiente` |
| `prescripciones` | `Prescripcion` | `via` al enum en minúsculas (`Oral` → `oral`; desconocida → `otra`) |
| `citas` | `Cita` de agenda (con el modelo, **no** con `Agenda::reservar`: el MVP no tiene jornadas y la cita ya existía) + `CitaVeterinaria` | `cliente_id` del tutor; estado: `en_curso` → `en_atencion`, `atendida` → `completada`, el resto igual; `servicio` por `tipo_atencion_id` |

  Toda referencia se resuelve por `imp_origenes`; una que no resuelve rechaza la corrida sin escribir. Nada de PII en el
  informe ni en `activity_log` (índice y colección, nunca el valor).

### Test — `tests/Generador/Modulos/Veterinaria/ImportacionDesdeMvpTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Clientes\Models\Cliente;
use Hefesto\Modulos\Veterinaria\Models\CitaVeterinaria;
use Hefesto\Modulos\Veterinaria\Models\Consulta;
use Hefesto\Modulos\Veterinaria\Models\Control;
use Hefesto\Modulos\Veterinaria\Models\EsquemaVacunacion;
use Hefesto\Modulos\Veterinaria\Models\Mascota;
use Hefesto\Modulos\Veterinaria\Models\PerfilServicio;
use Hefesto\Modulos\Veterinaria\Models\PerfilTutor;
use Hefesto\Modulos\Veterinaria\Models\Prescripcion;
use Hefesto\Modulos\Veterinaria\Models\Profesional;
use Hefesto\Modulos\Veterinaria\Models\Vacuna;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Veterinaria\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
    $this->travelTo(CarbonImmutable::parse('2026-12-01 09:00', 'America/Santiago'));
    $this->archivo = base_path('tests/Generador/Modulos/Veterinaria/fixtures/mvp/clinica-de-ejemplo.json');
    $this->conteos = fn (): array => [
        'clientes' => Cliente::query()->count(), 'perfiles' => PerfilTutor::query()->count(),
        'profesionales' => Profesional::query()->count(), 'perfiles_servicio' => PerfilServicio::query()->count(),
        'mascotas' => Mascota::query()->count(), 'esquemas' => EsquemaVacunacion::query()->count(),
        'vacunas' => Vacuna::query()->count(), 'consultas' => Consulta::query()->count(),
        'controles' => Control::query()->count(), 'prescripciones' => Prescripcion::query()->count(),
        'citas' => CitaVeterinaria::query()->count(),
    ];
    $this->esperado = ['clientes' => 1, 'perfiles' => 1, 'profesionales' => 1, 'perfiles_servicio' => 6, 'mascotas' => 2,
        'esquemas' => 7, 'vacunas' => 3, 'consultas' => 2, 'controles' => 2, 'prescripciones' => 1, 'citas' => 2];
});

it('el fixture es el estado del MVP con version como alias de schemaVersion', function () {
    $json = json_decode((string) file_get_contents($this->archivo), true, flags: JSON_THROW_ON_ERROR);
    expect($json['format'])->toBe('hefesto-veterinaria')
        ->and($json)->toHaveKey('version')->not->toHaveKey('schemaVersion')
        ->and($json['state']['vacunas'][0])->toHaveKey('proxima_dose_en');
});

it('el ensayo sin --ejecutar informa y no escribe nada', function () {
    expect(Artisan::call('importar:estado', ['archivo' => $this->archivo, '--formato' => 'hefesto-veterinaria']))->toBe(0, Artisan::output());
    expect(Mascota::query()->count())->toBe(0);
});

it('con RUT inválido y sin política de prospecto la corrida no escribe y no filtra el RUT', function () {
    Artisan::call('importar:estado', ['archivo' => $this->archivo, '--formato' => 'hefesto-veterinaria', '--ejecutar' => true, '--seudonimizar' => true]);
    $salida = Artisan::output();
    expect(Mascota::query()->count())->toBe(0)
        ->and($salida)->toContain('rechaz')
        ->and($salida)->not->toContain('12.345.678-9')->not->toContain('15.555.555-5');
});

it('importa de punta a punta como prospecto, con conteos, cifrado y traducción de columnas, y es idempotente', function () {
    $args = ['archivo' => $this->archivo, '--formato' => 'hefesto-veterinaria', '--ejecutar' => true,
        '--seudonimizar' => true, '--rut-invalido' => 'prospecto'];
    expect(Artisan::call('importar:estado', $args))->toBe(0, Artisan::output());
    expect(($this->conteos)())->toBe($this->esperado);

    $tutor = Cliente::query()->sole();
    expect($tutor->rut)->toBeNull()
        ->and($tutor->nombre)->not->toBe('Javiera Muñoz')                           // --seudonimizar
        ->and(Profesional::query()->sole()->rut)->toBeNull();

    $gato = Mascota::query()->where('nombre', 'Michi')->sole();
    $consulta = Consulta::query()->where('mascota_id', $gato->id)->sole();
    expect($consulta->estado)->toBe('cerrada')
        ->and((string) DB::table('vet_consultas')->where('id', $consulta->id)->value('diagnostico'))->not->toContain('Gastritis')
        ->and((string) DB::table('vet_mascotas')->where('nombre', 'Firulais')->value('microchip'))->not->toContain('985112003456789')
        ->and(Vacuna::query()->where('mascota_id', $gato->id)->sole()->proxima_dosis_en->format('Y-m-d'))->toBe('2026-11-01')
        ->and(Control::query()->where('mascota_id', $gato->id)->sole()->estado)->toBe('cumplido')
        ->and(Prescripcion::query()->sole()->via->value)->toBe('oral')
        ->and(PerfilServicio::query()->where('bloque_vacunacion', true)->count())->toBe(2)
        ->and(CitaVeterinaria::query()->get()->map(fn ($c) => $c->cita->estado)->sort()->values()->all())->toBe(['confirmada', 'pendiente'])
        ->and(CitaVeterinaria::query()->first()->cita->cliente_id)->toBe($tutor->id);

    expect(Artisan::call('importar:estado', $args))->toBe(0, Artisan::output());
    expect(($this->conteos)())->toBe($this->esperado);
});

it('lo importado queda en la clínica de la petición y no en otra', function () {
    Artisan::call('importar:estado', ['archivo' => $this->archivo, '--formato' => 'hefesto-veterinaria', '--ejecutar' => true,
        '--seudonimizar' => true, '--rut-invalido' => 'prospecto']);
    Arranque::conTenant('clinica-b');
    expect(Mascota::query()->count())->toBe(0);
});
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 12 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/ImportacionDesdeMvpTest.php'`
2. Crear el fixture tal cual e implementar el mapeador.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 12 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/ImportacionDesdeMvpTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 12`.
5. Commit: `feat(veterinaria): importación del estado del MVP con el importador común, probada con su seeder`.

## Tarea 13 — Seeder demo

**Archivos:**
- `presets/modulos/veterinaria/database/seeders/VeterinariaDemoSeeder.php`
  (`Hefesto\Modulos\Veterinaria\Database\Seeders`, PSR-4 agregado en el README y en el `Arranque`):
  - en `production` lanza `\RuntimeException('El seeder demo no corre en producción')`;
  - usa el tenant del resolutor; idempotente (busca por `correo` exacto del `Cliente` y por `rut` del profesional);
  - crea: usuario `profesional@demo.invalid` con rol `profesional`, profesional «Dra. Demo Ficticia» (RUT
    `22.222.222-2`, registro `DEMO-NO-VERIFICADO`) con jornadas lun–sáb 09:00–19:00; servicios «Consulta general»
    (30 min) y «Vacunación» (10 min, bloque de vacunación); tutora «Tutora Demo» (`tutora@demo.invalid`, RUT
    `11.111.111-1`, `+56911111111`) con perfil; mascotas «Firulais» (canino) y «Michi» (felino); 2 esquemas por especie
    con nombre terminado en «(ejemplo)», `verificado=false` y fuente «Ejemplo de demostración. No es un protocolo
    médico.»; una consulta cerrada para Firulais.

### Test — `tests/Generador/Modulos/Veterinaria/SeederDemoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Clientes\Models\Cliente;
use Hefesto\Modulos\Veterinaria\Database\Seeders\VeterinariaDemoSeeder;
use Hefesto\Modulos\Veterinaria\Models\EsquemaVacunacion;
use Hefesto\Modulos\Veterinaria\Models\Mascota;
use Hefesto\Modulos\Veterinaria\Models\Profesional;
use Tests\Generador\Modulos\Veterinaria\Arranque;

beforeEach(function () {
    Arranque::preparar();
    Arranque::conTenant('clinica-a');
});

it('siembra la demo una sola vez, con datos ficticios y esquemas no verificados', function () {
    $this->seed(VeterinariaDemoSeeder::class);
    $this->seed(VeterinariaDemoSeeder::class);
    expect(Cliente::query()->count())->toBe(1)
        ->and(Cliente::query()->sole()->correo)->toEndWith('@demo.invalid')
        ->and(Profesional::query()->count())->toBe(1)
        ->and(Mascota::query()->pluck('nombre')->sort()->values()->all())->toBe(['Firulais', 'Michi'])
        ->and(EsquemaVacunacion::query()->count())->toBe(4)
        ->and(EsquemaVacunacion::query()->where('verificado', true)->count())->toBe(0)
        ->and(EsquemaVacunacion::query()->pluck('nombre_vacuna')->every(fn ($n) => str_ends_with($n, '(ejemplo)')))->toBeTrue();
});

it('no corre en producción', function () {
    app()->detectEnvironment(fn () => 'production');
    $this->seed(VeterinariaDemoSeeder::class);
})->throws(\RuntimeException::class);
```

### Pasos
1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 13 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/SeederDemoTest.php'`
2. Implementar.
3. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria 13 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria/SeederDemoTest.php'`
4. PHPStan y Pint como en la Tarea 1, con `veterinaria 13`.
5. Commit: `feat(veterinaria): seeder demo idempotente con datos ficticios`.

## Verificación final

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Modulos/Veterinaria'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria final './vendor/bin/pint --test presets/modulos/veterinaria tests/Generador/Modulos/Veterinaria'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria final 'red-team-fuzzer .'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh veterinaria final 'universal-pattern-detector --with-semgrep .'`

Las pruebas de MariaDB y PostgreSQL (`MigracionesDelModuloTest`, `RlsPostgresTest`, `BitacoraPostgresTest`) salen
*skipped* en local y corren en el CI del PR, donde **tienen** que pasar antes del merge. La revisión visual del panel
(escritorio y móvil, claro y oscuro, teclado, contraste) la hace el arquitecto con `revisor-a11y` después de construir;
no es parte de la construcción.

## Fuera de alcance

- **Portal del tutor (T1–T6, Inertia + React + TS) y landing Blade**: van a un plan posterior, **después de la parada
  con César** (spec §5.6), con U7 como precondición. Aquí solo queda el dominio que el portal usará
  (`PoliticaDeCancelacion`, `Disponibilidad::paraServicio` y `Agenda::reservar` de agenda, `CalendarioDeMascota`).
- Conectar `AvisoDeReceta` y `DispensarPrescripcion` al gancho «antes de vender» del POS (plan del POS, §1.2).
- Recordatorios por WhatsApp (carril V8, tras R7) y tipos de notificación U1.
- Escribir `auth.mfa_confirmado_en` al confirmar el segundo factor (paquete MFA); mientras tanto, las transiciones con
  step-up y la bitácora en el panel se rechazan.
- `module add` y la instalación en el proyecto de una clínica (D-141b); el README documenta la instalación manual.
- Importar productos, ventas y usuarios del MVP (POS, `articulos`, U2); adjuntos clínicos; multi-sucursal.
- Modificar las piezas de §1.0, `packages/`, el arnés de revisión, docker, el navegador, subir `CARGA_MAX_*`, `pkill -f`.
- Las preguntas de negocio de la spec §10 se construyen con su valor conservador; las que son configurables están en
  `config/veterinaria.php` (retención, ventana por vencer, antelación de cancelación, vigencia por omisión de la
  receta, matriz de capacidades, mostrador).

PLAN_LISTO
