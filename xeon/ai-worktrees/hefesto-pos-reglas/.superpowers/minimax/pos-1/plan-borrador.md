# Plan (BORRADOR): POS del núcleo, carril `pos-1` (identidad, doble llave, ejecutor, bitácora, autorización y mostrador compartido)

> Borrador del arquitecto de apoyo, 1-dic-2026. No sellado. Se sella cuando `comun` y `caja` estén en `develop`
> y el arquitecto titular resuelva las contradicciones listadas al final de la respuesta que acompaña este archivo.

Spec: `docs/superpowers/specs/2026-12-01-modulo-pos-design.md` de la rama `feature/cotizaciones-pos-spec` @ `177d8be5`
(§3.1, §4 R-AUT y R-PIN, §6, §10, §12 fila POS-1, Anexo A.0, A.1, A.2, A.3, A.5). Entidad Hefesto.
Base: `origin/develop` **con** `pos-reglas`, `comun` (planes `nucleo-comun`) y `caja` (plan `nucleo-caja`) fusionados.
Rama `feature/pos-1`, worktree `~/ai-worktrees/hefesto-pos-1` (fuera de `/tmp`).

## Diagnóstico

- **Alcance que fija la spec.** §12 (`spec:1023`) pone en POS-1: esqueleto, `pos_cajas`, `pos_asignaciones`,
  `pos_pines`, `pos_autorizaciones`, `pos_operaciones`, `EjecutorDeOperaciones`, `EscenarioPos`, «primera tarea: el
  test de contrato en rojo», aislamiento (A.2), identidad y POS-02 (A.3) **y** el mostrador compartido R-PIN
  (`pos_terminales`, `pos_terminal_sesiones`, `pos_cajeros_habilitados`, cajero activo en el ejecutor, A.5). Por eso
  este plan crea **ocho** tablas, no cinco. D14 (`spec:1125-1136`) agrega «reautenticación NIST… se construye en POS-1».
- **El piso del contrato no cabe en POS-1.** A.1 (`spec:1349-1359`) exige descubrir `AbrirSesion`, `RegistrarVenta`,
  `AnularVenta`, `RegistrarMovimientoManual`, `SolicitarCierre`, `CerrarSesion` y `CerrarConDiferencia`, y
  `spec:1368-1388` exige las 12 transiciones mapeadas. Pero §12 asigna venta a POS-2, sesión/movimientos/cierre a
  POS-3 y anulación/devoluciones a POS-4, y esas operaciones dependen de `documentos`, `articulos`, `inventario` y
  `clientes`, que no son dependencias de POS-1. **Resolución de este plan:** el piso entra al test en el carril que
  crea cada operación. El test lleva dos listas explícitas (`pisoPendientePos()` y `transicionesPendientesPos()`),
  cada entrada con su carril; el test **falla** si una operación pendiente ya existe sin haberse movido al piso, y si
  una transición queda sin operación y fuera de la lista. Cuando ambas listas queden vacías (POS-4), el test es
  idéntico en efecto al de la spec. `AbrirSesion` sí entra en POS-1 (ver siguiente punto).
- **`AbrirSesion` se adelanta de POS-3 a POS-1.** A.0 (`spec:1228-1231`) exige que `EscenarioPos` tenga «una sesión
  abierta en A por $cajeroA» creada «por el ejecutor», y `HabilitarCajero`/R-PIN necesitan una sesión. Sin
  `AbrirSesion` no hay escenario. POS-3 conserva movimientos, cierre ciego y la máquina `sesion-caja-pos`.
- **A.2, A.3 y A.5 son casi enteros HTTP o de venta.** A.2 (`spec:1560-1628`) usa `pos.ventas.*`, `pos.terminal`,
  `pos.clientes.buscar`, `Venta` y `Documento`; A.3 (`spec:1661-1691`) mide ventas; `IdentidadPosTest`
  (`spec:1708-1722`) usa `route('login')` y una columna `users.tecnico` que no existe
  (`database/migrations/0001_01_01_000000_create_users_table.php:14-27`); A.5 (`spec:1928-2034`) usa
  `pos.terminal.activar` y `pos.ventas.store` con cookie. POS-1 no crea rutas (la spec no le asigna controladores),
  así que transcribe **a nivel de dominio** lo que no depende de ventas ni de HTTP: aislamiento por tenant y caja,
  esquema sin JSON, cambio de rol con anterior/nuevo, y los ocho casos de A.5 contra el ejecutor. Las versiones HTTP
  las escribe el carril que crea cada ruta (POS-2 ventas, POS-8 backoffice, POS-9 terminal).
- **A.1 se adapta en cinco puntos mecánicos** (sin cambiar lógica): `uses(RefreshDatabase::class)` (`spec:1307`) no
  sirve en el generador porque migra antes de registrar el módulo (`tests/Generador/Modulos/Requerimientos/Arranque.php`
  de `origin/feature/req-nucleo`, docblock de la clase); se usa `Arranque::prepararConBase()`. El dataset se evalúa al
  recolectar, antes de que exista la app, así que el autoload se registra con la ruta del repo (`dirname(__DIR__, 4)`).
  `Espera` (`spec:1508`) no existe en POS-1: la guardia se prueba con `Autorizacion`. `Hefesto\Modulos\Clientes\CuentaCorriente`
  (`spec:1277`) no existe con ese FQCN: los planes fijan el contrato `Hefesto\Modulos\Caja\Contratos\CuentaCorriente`
  (`nucleo-caja/plan.md:93-96`) y la implementación `Hefesto\Modulos\Clientes\CuentaCorriente\CuentaCorriente`. La
  prueba de rutas (`spec:1516-1529`) no puede exigir «no vacío» sin rutas: exige el trío en las que haya.
  Los helpers globales se renombran (`ejecutorPos`, `ultimaOperacionPos`) para no chocar con otros módulos.
- **`ultimaOperacion()` por `id` no es determinista.** `orderByDesc('id')` sobre ULID (`spec:1346`) no ordena dentro del
  mismo milisegundo. Se agrega `pos_operaciones.secuencia` (entero por tenant, `unique(tenant_id, secuencia)`), que
  además serializa la cadena de hash; los tests ordenan por `secuencia`.
- **Contratos de `comun` (sellados, `nucleo-comun/plan.md`):** `PerteneceATenant` (`:72-75`, más la enmienda
  `:607-614`: `tenant_id` fuera de la asignación masiva e inmutable), `ResolutorDeTenant::tenantActual(): ?string`
  (`:71`), `TenantNoResuelto` (`:71`), `Arranque::conTenant(?string)` (`:80`), `Dinero::clp(int)` y `->clp`
  (`:170-176`), `Idempotencia::ejecutar(string $clave, array $entrada, \Closure $operacion): array` con
  `ClaveIdempotenciaReutilizada` (`:340-347`), config `comun.indice.{actual,claves}` (`:60-63`). `com_transiciones`
  no tiene `autorizador_id` (`:511-519`): PC-7 sigue pendiente y el autorizador vive solo en `pos_operaciones`
  (permitido por `spec:1023`).
- **Contratos de `caja` (sellados, `nucleo-caja/plan.md`):** `RegistroDeCajas` con `existe(string $caja): bool` y
  `nombre(string $caja): string` (`:72`); sin registro enlazado `abrirSesion` lanza `CajaDesconocida`. El plan **no
  fija el FQCN** del contrato; por la convención de `src/Contratos/` (`:83-96`) se asume
  `Hefesto\Modulos\Caja\Contratos\RegistroDeCajas` y el constructor lo confirma contra el código de caja ya fusionado
  (si difiere, ajusta solo el `use`). `AutorizaCaja::puede(?Authenticatable $usuario, string $habilidad): bool`
  (`:83`), enlazado por omisión a `DenegarTodo` con `bindIf` (`:80,84`) y usado por `Gate::define` de
  `Habilidades::TODAS = ['caja.abrir','caja.cerrar','caja.cobrar','caja.anular_cobro','caja.movimiento']` (`:81-82`).
  `AutorizaCaja` **no recibe la caja**: expresa solo la llave global; la asignación vigente la impone el ejecutor.
  `Caja::abrirSesion(string $caja, Dinero $apertura, string $claveIdempotencia): SesionCaja` guarda
  `usuario_id = (string) auth()->id()` y exige usuario autenticado (`:230-234`); `CajaYaAbierta` («Ya hay una caja
  abierta»), unicidad por `abierta_clave` (`:105-109`); el estado de la sesión es **derivado** (`abierta|cerrada`),
  sin columna (`:109`), y `cerrarSesion` cierra directo (`:241-244`).
- **No existe plantilla `TenantRole` en el código.** §6 (`spec:539-546`) dice que las habilidades son Gates asignadas a
  roles de U2 «con una plantilla `TenantRole`, como en cotizaciones §6», pero `TenantRole` es un catálogo de la
  plataforma U2 que no está en `origin/develop` (grep sin resultados) ni en los planes de piezas. Este plan define el
  punto de enchufe `Contratos\HabilidadesDeTenant` que falla cerrado (`SinHabilidades`) y que U2 enlazará.
- **PHPStan no analiza `tests/`** (`phpstan.neon:28-36`). La interfaz de la spec
  `ejemploValido(EscenarioPos $e)` (`spec:605`) haría que `presets/` dependa de una clase de `Tests\…`
  (`class.notFound` a nivel 8). Se usa una interfaz de producción `Contratos\EscenarioDePrueba` que `EscenarioPos`
  implementa.
- **La interfaz de la spec no alcanza para el ejecutor.** `spec:601-616` no trae clave de idempotencia, sesión, objeto
  ni monto, y el ejecutor debe escribirlos en la bitácora y atar la autorización a «operación, objeto y monto»
  (`spec:459`). Se agregan `sesionCajaId()`, `claveIdempotencia()`, `objetoTipo()`, `objetoId()`, `monto()`,
  `autorizacionId()` y `operacionAutorizable()` (la autorización de A.4 se pide como `'retiro'` o `'descuento'`, que no
  coinciden con el `nombre()` de la operación).
- **Idempotencia anidada.** Si el ejecutor y `Caja::abrirSesion` usaran la misma clave en `com_solicitudes`, la
  interior insertaría primero y la exterior chocaría con otra huella (`ClaveIdempotenciaReutilizada`). El ejecutor usa
  `'pos.'.$op->nombre().':'.$clave`; la operación pasa la clave cruda a la pieza.
- **`ip_hash` es `char(64)`** (`spec:99`) pero `BlindIndex` produce `v{n}:` + 64 hex (`nucleo-comun/plan.md:24`), 67
  caracteres, y `IndiceDeBusqueda` solo acepta los normalizadores `rut|correo|telefono` (`:255-259`). Se calcula
  `hash_hmac('sha256', "pos.ip\0".$ip, <clave actual de comun.indice>)` (misma clave que `BlindIndex`, como pide
  `spec:951`), 64 hex.
- **Molde y base:** `pos-reglas` dejó `tests/Generador/Modulos/Pos/Arranque.php` sin base de datos
  (`pos-reglas/plan.md:164-170`), `ReglaDePosIncumplida` como `final` (`:59`) y `CadenaDeBitacora` pura con
  `CAMPOS`, `hash()` y `primeraRota()` (`:697-712`), anunciando que POS-1 le agrega la lectura de la tabla.
  `AutorizacionPropia` debe ser a la vez `ReglaDePosIncumplida` (A.4, `spec:1839-1841`) y su propia clase (A.5,
  `spec:2032-2033`): se quita `final` a `ReglaDePosIncumplida`.
- `App\Models\User` tiene id entero y `LogsActivity` (`app/Models/User.php:20-23`); `activity_log` existe
  (`database/migrations/2026_06_02_124830_create_activity_log_table.php`). `tests/Pest.php:16-18` extiende
  `TestCase` en `Generador`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **Sí**: **Command**.
- Enlace oficial: https://refactoring.guru/es/design-patterns/command
- Regla de conveniencia (catálogo de `claude-arquitecto.sh patron command`): «Conveniente cuando un método supera las
  50 líneas: extrae la operación a un método privado o a un comando.» Aplicabilidad del sitio que se cumple:
  «Utiliza el patrón Command cuando quieras parametrizar objetos con operaciones».
- Casos concretos (≥3): `AbrirSesion`, `HabilitarCajero`, `RevocarCajero`, `OtorgarAutorizacion`,
  `ActivarCajeroConPin` y `DesbloquearPin` en este carril, y 12 más en POS-2 a POS-5. Cada una es un objeto
  (`OperacionDeCaja`) con toda la información de la solicitud; un único invocador (`EjecutorDeOperaciones`) le aplica
  igual tenant, actor, doble llave, PIN, autorización, idempotencia, transacción y bitácora. Sin el comando, el
  ejecutor sería un `match` por operación de cientos de líneas. La spec ya lo exige (`spec:569`, `spec:599-616`).
- No se introduce ningún otro patrón: `HabilidadesDeTenant` y `TerminalActual` son puntos de inyección de un solo caso.

## Global

- Namespace `Hefesto\Modulos\Pos\`, carpeta `presets/modulos/pos/`. Tests en `tests/Generador/Modulos/Pos/`
  (namespace `Tests\Generador\Modulos\Pos\…`; soporte en `Soporte/`, fixtures de operación en `Fixtures/`).
- Todo `final` salvo `ReglaDePosIncumplida`; `declare(strict_types=1)`; PHP ^8.4. Montos en `int` CLP en la bitácora y
  en las autorizaciones; hacia `caja` siempre `Dinero::clp()`.
- Migraciones `presets/modulos/pos/database/migrations/000N_create_pos_*_table.php`, portables (SQLite, MariaDB,
  Postgres): ULID `id`, `string('tenant_id', 64)->index()`, timestamps. **Sin claves foráneas hacia otros módulos**
  (`caj_*`, `inv_*`, `users`): solo índices; la integridad la garantiza el código (orden de migración entre módulos y
  módulos opcionales como `inventario`).
- Mensajes en español exactos como en este plan (los tests comparan texto).
- PIN: siempre `#[\SensitiveParameter]` en todo parámetro que lo reciba; nunca en logs, excepciones, bitácora,
  `activity_log` ni huella de idempotencia.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore`; toda propiedad, parámetro o retorno `array` con su forma en
  PHPDoc (`list<…>`, `array<string, …>`, `array{…}`). Pint en verde.
- Commits en español, uno por tarea, `git commit --only -- <rutas>`, **sin atribución a IA**.
- Carga: todo lo pesado por `~/bin/carga-segura` (ya está en los comandos). **No definir ni subir `CARGA_MAX_TRABAJOS`,
  `CARGA_MAX_HOLGADO` ni ninguna variable `CARGA_*`.** Nunca `pkill -f`.
- **Prohibido:** `docker`, `podman` o cualquier inspección de contenedores; inspeccionar procesos ajenos (`ps e`,
  `/proc/<pid>/environ|cmdline`); leer `.env`, `auth.json`, `*.key`, `~/.config/*` con claves o volcar `env`/`printenv`;
  **editar `verificacion.txt` a mano** (solo lo escribe `bash $S/verificar.sh`); tocar `packages/`, `core-rs/`,
  `schemas/`, los módulos `comun` y `caja` (sus fallas se reportan, no se parchan aquí) o el repo `hefesto-pos`;
  crear rutas, controladores o pantallas.
- **Motor de pruebas fijo:** SQLite en memoria (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`), exactamente como en
  los comandos. Si algo parece exigir MariaDB, Postgres o Redis: detenerse y escribir
  `.superpowers/minimax/pos-1/bloqueo.md` con el error literal.
- Si falta `vendor/`: `~/bin/carga-segura composer install --no-interaction --no-progress` antes de la Tarea 1 (no
  cuenta como tarea). No copiar `vendor/` de otro worktree.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los tests son **copia literal** de este plan.
- No editar nada bajo `~/.claude`, `~/.config-claude` ni el estado del arquitecto.

## Tarea 1 — Contrato A.1 en rojo, esquema de ocho tablas, modelos con guardia y `EscenarioPos` base

**Archivos:**
- `tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php`: el test de contrato **literal** de abajo. En esta
  tarea solo se registra su rojo; pasa a verde en la Tarea 5.
- `tests/Generador/Modulos/Pos/Arranque.php` (se amplía; `preparar()` conserva su contrato para los tests puros):
  - `registrarAutoload(?string $raiz = null): void` (una vez; `$raiz ?? base_path()`): con
    `require $raiz.'/vendor/autoload.php'` hace `addPsr4` de `Hefesto\Modulos\Pos\` → `presets/modulos/pos/src/`,
    `Hefesto\Modulos\Comun\` → `presets/modulos/comun/src/`, `Hefesto\Modulos\Caja\` → `presets/modulos/caja/src/` y
    `Hefesto\{Chile,Core,Crypto,StateMachine}\` → `packages/hefesto-php/src/{…}/`;
  - `preparar(): void`: `registrarAutoload()` y registra `ComunServiceProvider`, `CajaServiceProvider` y
    `PosServiceProvider`, en ese orden. Sin migraciones;
  - `prepararConBase(): void`: `preparar()`; `config(['comun.indice.actual' => 1, 'comun.indice.claves' => [1 => base64_encode(str_repeat('p', 32))]])`;
    si no existe `pos_operaciones`, `migrate:fresh --force` con `--path` = `database/migrations`,
    `presets/modulos/comun/database/migrations`, `tests/Generador/Modulos/Comun/fixtures/migrations`,
    `presets/modulos/caja/database/migrations`, `tests/Generador/Modulos/Caja/fixtures/migrations` y
    `presets/modulos/pos/database/migrations` (lanza `\RuntimeException` con `Artisan::output()` si falla); abre
    `DB::beginTransaction()` y la revierte en `beforeApplicationDestroyed` (como req-nucleo);
    `\Tests\Generador\Modulos\Comun\Arranque::conTenant('T1')`.
- Migraciones en `presets/modulos/pos/database/migrations/`:
  - `0001_create_pos_cajas_table.php`: `string codigo 20`, `string nombre 120`, `string bodega_id 26 nullable`,
    `boolean activa default true`, `integer umbral_descuento_bps default 1000`, `bigInteger umbral_diferencia default 1000`,
    `bigInteger umbral_devolucion default 20000`, `bigInteger umbral_retiro default 0`; `unique(tenant_id, codigo)`.
  - `0002_create_pos_asignaciones_table.php`: `ulid caja_id` (índice), `unsignedBigInteger user_id`, `string rol 16`,
    `timestamp vigente_desde`, `timestamp vigente_hasta nullable`, `unsignedBigInteger otorgada_por`;
    `unique(tenant_id, caja_id, user_id)`.
  - `0003_create_pos_pines_table.php`: `unsignedBigInteger user_id`, `string pin_hash 255`, `unsignedTinyInteger intentos default 0`,
    `timestamp bloqueado_hasta nullable`, `timestamp rotado_en`; `unique(tenant_id, user_id)`.
  - `0004_create_pos_autorizaciones_table.php`: `ulid caja_id`, `string operacion 64`, `unsignedBigInteger solicitante_id`,
    `unsignedBigInteger autorizador_id`, `string objeto_tipo 64 nullable`, `string objeto_id 64 nullable`,
    `bigInteger monto nullable`, `text motivo nullable` (`CifradoCast`), `timestamp expira_en`, `timestamp usada_en nullable`;
    índice `(tenant_id, caja_id)`.
  - `0005_create_pos_operaciones_table.php`: `ulid caja_id`, `ulid sesion_caja_id nullable`, `string operacion 64`,
    `unsignedBigInteger actor_id` (NOT NULL), `unsignedBigInteger autorizador_id nullable`, `string clave_idempotencia 191 nullable`,
    `string objeto_tipo 64 nullable`, `string objeto_id 64 nullable`, `bigInteger monto nullable`, `string resultado 16`,
    `string codigo_error 64 nullable`, `char ip_hash 64`, `char hash_anterior 64`, `char hash 64`, `timestamp ocurrio_en`,
    `unsignedBigInteger secuencia`; `unique(tenant_id, secuencia)`, índices `(tenant_id, caja_id)` y `(tenant_id, sesion_caja_id)`.
    Si `DB::getDriverName() === 'pgsql'`: función y trigger `pos_operaciones_inmutable` `BEFORE UPDATE OR DELETE`
    que hace `RAISE EXCEPTION 'pos_operaciones solo admite INSERT'` (`down()` los borra). Solo lo ejercita el CI.
  - `0006_create_pos_terminales_table.php`: `ulid caja_id`, `string nombre 120`, `char token_hash 64` (unique),
    `unsignedBigInteger registrado_por`, `timestamp revocado_en nullable`.
  - `0007_create_pos_terminal_sesiones_table.php`: `ulid terminal_id`, `ulid sesion_caja_id`, `unsignedBigInteger user_id`,
    `timestamp login_mfa_en`, `timestamp reautenticado_en`, `timestamp vence_en`, `boolean activo default false`,
    `string activo_clave 26 nullable`, `timestamp ultima_actividad_en nullable`, `unsignedTinyInteger intentos_pin default 0`,
    `timestamp pin_bloqueado_hasta nullable`; `unique(tenant_id, terminal_id, user_id)` y
    `unique(tenant_id, activo_clave)` (= `terminal_id` mientras `activo`, `null` si no: «una activa por terminal»
    portable, mismo mecanismo que `abierta_clave` de caja).
  - `0008_create_pos_cajeros_habilitados_table.php`: `ulid sesion_caja_id`, `unsignedBigInteger user_id`,
    `unsignedBigInteger habilitado_por`, `timestamp habilitado_en`, `timestamp revocado_en nullable`;
    `unique(tenant_id, sesion_caja_id, user_id)`.
- Modelos en `presets/modulos/pos/src/Models/`, todos con `HasUlids`, `PerteneceATenant`, `$guarded = ['id']` y casts
  explícitos (ids de usuario `integer`, montos `integer`, fechas `immutable_datetime`, `rol` → `RolCaja`, `activa`/`activo`
  `boolean`): `Caja` (tabla `pos_cajas`), `Asignacion`, `Pin` (`$hidden = ['pin_hash']`), `Autorizacion`
  (`motivo` → `\Hefesto\Shared\Casts\CifradoCast`), `Operacion`, `Terminal` (`$hidden = ['token_hash']`),
  `TerminalSesion` (tabla `pos_terminal_sesiones`), `CajeroHabilitado`.
- `src/Ejecucion/ContextoDeEjecucion.php`: `final class` con contador estático de profundidad;
  `/** @template T @param \Closure(): T $f @return T */ public static function ejecutar(\Closure $f): mixed` (incrementa,
  ejecuta, decrementa en `finally`) y `public static function activo(): bool`.
- `src/Ejecucion/SoloDesdeElEjecutor.php` (trait): `bootSoloDesdeElEjecutor()` registra `saving` y `deleting` que lanzan
  `OperacionSinEjecutor` si `! ContextoDeEjecucion::activo()`. Lo usan **`Autorizacion`, `Operacion` y `CajeroHabilitado`**
  (los transaccionales de POS-1; POS-2+ lo suman a `Venta`, `Espera`, etc.). `Caja`, `Asignacion`, `Pin`, `Terminal` y
  `TerminalSesion` son de configuración o de sesión de dispositivo y los escriben servicios (§6, `spec:586-589`).
- `Operacion::booted()`: `updating` y `deleting` lanzan `\LogicException('La bitácora no se modifica')`.
- `src/Excepciones/OperacionSinEjecutor.php`: `final class … extends \LogicException`, mensaje por omisión
  «Las operaciones de caja solo se escriben desde el ejecutor».
- `tests/Generador/Modulos/Pos/Soporte/EscenarioPos.php` (`final class`, namespace `Tests\Generador\Modulos\Pos\Soporte`),
  base de A.0 (las Tareas 2, 4, 5 y 6 la amplían):
  - propiedades públicas `string $tenant`, `Caja $cajaA`, `Caja $cajaB`, `User $cajeroA`, `User $supervisorA`,
    `User $supervisor2A`, `User $adminA` (`App\Models\User`, `Hefesto\Modulos\Pos\Models\Caja`);
  - `static crear(string $tenant = 'T1'): self`: `Comun\Arranque::conTenant($tenant)`; crea `Caja` `A` («Caja A») y
    `B` («Caja B»); crea los cuatro usuarios con `User::factory()->create()` y sus `Asignacion` vigentes en A
    (`vigente_desde = now()->subDay()`, `otorgada_por = adminA`): cajero, supervisor, supervisor, administrador;
  - `usuarioCon(RolCaja $rol, string $cajaId, bool $vencida = false, bool $sinHabilidad = false): User` (vencida:
    desde −2 días, hasta −1 día; `$sinHabilidad` se guarda en `private array $sinHabilidad` `array<int, true>`);
  - `usuarioSinAsignacion(): User`; `otraCajaQue(string $cajaId): string`;
  - `filasDeNegocio(): array` (`array<string, int>`): conteo con `DB::table()` de `pos_cajas`, `pos_asignaciones`,
    `pos_pines`, `pos_autorizaciones`, `pos_terminales`, `pos_terminal_sesiones`, `pos_cajeros_habilitados`,
    `caj_sesiones`, `caj_movimientos`, `caj_cobros` y `com_solicitudes`;
  - `como(User $u, \Closure $f): mixed`: `conTenant($this->tenant)`, `Auth::guard('web')->setUser($u)`, devuelve `$f()` y
    en `finally` `Auth::guard('web')->forgetUser()`.
- `presets/modulos/pos/README.md`: sección «POS-1» (tablas, ejecutor, bitácora encadenada, PIN, mostrador compartido) e
  instalación manual (migraciones, PSR-4, provider, requiere `comun` y `caja`).
- `CHANGELOG.md`: entrada en la sección sin publicar.

### Test de contrato — `tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\CuentaCorriente as ContratoCuentaCorriente;
use Hefesto\Modulos\Clientes\CuentaCorriente\CuentaCorriente;
use Hefesto\Modulos\Documentos\Documentos;
use Hefesto\Modulos\Inventario\Inventario;
use Hefesto\Modulos\Pos\Atributos\Transicion;
use Hefesto\Modulos\Pos\Contratos\OperacionDeCaja;
use Hefesto\Modulos\Pos\Ejecucion\EjecutorDeOperaciones;
use Hefesto\Modulos\Pos\Ejecucion\RegistroDeOperaciones;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionInvalida;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionRequerida;
use Hefesto\Modulos\Pos\Excepciones\OperacionSinEjecutor;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Operaciones\AbrirSesion;
use Hefesto\Modulos\Pos\Operaciones\ActivarCajeroConPin;
use Hefesto\Modulos\Pos\Operaciones\DesbloquearPin;
use Hefesto\Modulos\Pos\Operaciones\HabilitarCajero;
use Hefesto\Modulos\Pos\Operaciones\OtorgarAutorizacion;
use Hefesto\Modulos\Pos\Operaciones\RevocarCajero;
use Hefesto\Modulos\Pos\PosServiceProvider;
use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Route;
use Spatie\Activitylog\Models\Activity;
use Symfony\Component\Finder\Finder;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

/**
 * Piso de la spec (§6) que todavía no existe. Cada carril, en el commit que crea la operación,
 * la saca de aquí y la agrega al piso del primer test. Vacía en POS-4.
 *
 * @return array<class-string, string>
 */
function pisoPendientePos(): array
{
    return [
        'Hefesto\\Modulos\\Pos\\Operaciones\\RegistrarVenta' => 'POS-2',
        'Hefesto\\Modulos\\Pos\\Operaciones\\RegistrarMovimientoManual' => 'POS-3',
        'Hefesto\\Modulos\\Pos\\Operaciones\\SolicitarCierre' => 'POS-3',
        'Hefesto\\Modulos\\Pos\\Operaciones\\CerrarSesion' => 'POS-3',
        'Hefesto\\Modulos\\Pos\\Operaciones\\CerrarConDiferencia' => 'POS-3',
        'Hefesto\\Modulos\\Pos\\Operaciones\\AnularVenta' => 'POS-4',
    ];
}

/**
 * Transiciones de las tres máquinas que todavía no tienen operación. Vacía en POS-4.
 *
 * @return array<string, string>
 */
function transicionesPendientesPos(): array
{
    return [
        'devolucion-pos.autorizar' => 'POS-4',
        'devolucion-pos.emitir' => 'POS-4',
        'devolucion-pos.rechazar' => 'POS-4',
        'devolucion-pos.solicitar_autorizacion' => 'POS-4',
        'sesion-caja-pos.cerrar' => 'POS-3',
        'sesion-caja-pos.cerrar_con_diferencia' => 'POS-3',
        'sesion-caja-pos.recontar' => 'POS-3',
        'sesion-caja-pos.solicitar_cierre' => 'POS-3',
        'venta-pos.anular' => 'POS-4',
        'venta-pos.devolver_parcial' => 'POS-4',
        'venta-pos.devolver_total' => 'POS-4',
        'venta-pos.emitir' => 'POS-2',
    ];
}

function directorioDelModuloPos(): string
{
    return dirname((string) (new ReflectionClass(PosServiceProvider::class))->getFileName());
}

/** @return list<class-string<OperacionDeCaja>> */
function operacionesDeCajaDescubiertas(): array
{
    Arranque::registrarAutoload(dirname(__DIR__, 4));
    $encontradas = [];
    foreach ((new Finder)->files()->in(directorioDelModuloPos())->name('*.php') as $archivo) {
        $clase = 'Hefesto\\Modulos\\Pos\\'.str_replace(['/', '.php'], ['\\', ''], $archivo->getRelativePathname());
        if (! class_exists($clase)) {
            continue;
        }
        $reflexion = new ReflectionClass($clase);
        if ($reflexion->isInstantiable() && $reflexion->implementsInterface(OperacionDeCaja::class)) {
            $encontradas[] = $clase;
        }
    }
    sort($encontradas);

    return $encontradas;
}

dataset('operaciones_de_caja', function () {
    $ops = operacionesDeCajaDescubiertas();

    return array_combine($ops, array_map(fn (string $c) => [$c], $ops));
});

function ejecutorPos(): EjecutorDeOperaciones
{
    return app(EjecutorDeOperaciones::class);
}

function ultimaOperacionPos(): Operacion
{
    return Operacion::query()->orderByDesc('secuencia')->firstOrFail();
}

it('descubre el piso de POS-1 y el resto del piso de la spec sigue pendiente con su carril', function () {
    expect(operacionesDeCajaDescubiertas())->toContain(
        AbrirSesion::class,
        HabilitarCajero::class,
        RevocarCajero::class,
        OtorgarAutorizacion::class,
        ActivarCajeroConPin::class,
        DesbloquearPin::class,
    );
    foreach (pisoPendientePos() as $clase => $carril) {
        expect(class_exists($clase))->toBeFalse("{$clase} ya existe: muévala al piso en el commit de {$carril}");
    }
    expect(count(pisoPendientePos()) + 1)->toBe(7); // los 7 de la spec: 6 pendientes + AbrirSesion
});

it('toda operacion descubierta esta en el registro y viceversa', function () {
    $registradas = RegistroDeOperaciones::todas();
    sort($registradas);

    expect($registradas)->toBe(operacionesDeCajaDescubiertas());
});

it('cada transicion de las maquinas tiene a lo sumo una operacion y las que no tienen estan pendientes', function () {
    $transiciones = [];
    foreach (glob(dirname(directorioDelModuloPos()).'/resources/statemachine/*.machine.json') ?: [] as $archivo) {
        $maquina = json_decode((string) file_get_contents($archivo), true, flags: JSON_THROW_ON_ERROR);
        foreach ($maquina['transitions'] as $t) {
            $transiciones[] = basename($archivo, '.machine.json').'.'.$t['name'];
        }
    }

    $mapeadas = [];
    foreach (operacionesDeCajaDescubiertas() as $clase) {
        foreach ((new ReflectionClass($clase))->getAttributes(Transicion::class) as $atributo) {
            $t = $atributo->newInstance();
            $mapeadas[] = $t->maquina.'.'.$t->transicion;
        }
    }
    $pendientes = array_keys(transicionesPendientesPos());
    $todas = [...$mapeadas, ...$pendientes];
    sort($transiciones);
    sort($todas);

    expect($transiciones)->toHaveCount(12)
        ->and($mapeadas)->toBe(array_values(array_unique($mapeadas)))
        ->and(array_values(array_intersect($mapeadas, $pendientes)))->toBe([])
        ->and($todas)->toBe($transiciones);
});

it('sin usuario autenticado no ejecuta ni escribe nada', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    Auth::guard('web')->forgetUser();
    $antes = $e->filasDeNegocio();
    $bitacora = Operacion::query()->count();

    expect(fn () => ejecutorPos()->ejecutar($op))->toThrow(AuthenticationException::class);
    expect($e->filasDeNegocio())->toBe($antes)
        ->and(Operacion::query()->count())->toBe($bitacora);
})->with('operaciones_de_caja');

it('rechaza sin asignacion, en otra caja, con asignacion vencida o sin la habilidad', function (string $clase, string $caso) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $usuario = match ($caso) {
        'sin_asignacion' => $e->usuarioSinAsignacion(),
        'otra_caja' => $e->usuarioCon($op->rolMinimo(), $e->otraCajaQue($op->cajaId())),
        'vencida' => $e->usuarioCon($op->rolMinimo(), $op->cajaId(), vencida: true),
        'sin_habilidad' => $e->usuarioCon($op->rolMinimo(), $op->cajaId(), sinHabilidad: true),
    };
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($usuario, fn () => ejecutorPos()->ejecutar($op)))
        ->toThrow(AuthorizationException::class);

    $fila = ultimaOperacionPos();
    expect($e->filasDeNegocio())->toBe($antes)
        ->and($fila->resultado)->toBe('rechazada')
        ->and($fila->actor_id)->toBe($usuario->getKey())
        ->and($fila->caja_id)->toBe($op->cajaId());
})->with('operaciones_de_caja')->with(['sin_asignacion', 'otra_caja', 'vencida', 'sin_habilidad']);

it('rechaza un rol por debajo del minimo', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $inferior = $op->rolMinimo()->inferior();

    if ($inferior === null) {
        expect($op->rolMinimo())->toBe(RolCaja::Cajero);

        return;
    }
    $usuario = $e->usuarioCon($inferior, $op->cajaId());
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($usuario, fn () => ejecutorPos()->ejecutar($op)))
        ->toThrow(AuthorizationException::class);
    expect($e->filasDeNegocio())->toBe($antes);
})->with('operaciones_de_caja');

it('requiereCajeroHabilitado: solo el titular o un cajero habilitado ejecuta; soloTitular: solo el titular', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);

    if (! $op->requiereCajeroHabilitado() && ! $op->soloTitular()) {
        expect($op->requiereCajeroHabilitado())->toBeFalse();

        return;
    }
    $otro = $e->usuarioCon($op->rolMinimo(), $op->cajaId());
    if ($op->soloTitular()) {
        $e->habilitarEnTerminal($otro); // habilitado, pero no titular
    }
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($otro, fn () => ejecutorPos()->ejecutar($op)))
        ->toThrow(AuthorizationException::class);
    expect($e->filasDeNegocio())->toBe($antes);
})->with('operaciones_de_caja');

it('exige una autorizacion vigente y propia de la operacion cuando corresponde', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $actor = $e->actorValido($op);

    if (! $op->requiereAutorizacion()) {
        expect($op->requiereAutorizacion())->toBeFalse();

        return;
    }
    $antes = $e->filasDeNegocio();

    expect(fn () => $e->como($actor, fn () => ejecutorPos()->ejecutar($op->conAutorizacion(null))))
        ->toThrow(AutorizacionRequerida::class);
    $ajena = $e->autorizacionAjena($op, $e->supervisor2A);
    expect(fn () => $e->como($actor, fn () => ejecutorPos()->ejecutar($op->conAutorizacion($ajena))))
        ->toThrow(AutorizacionInvalida::class);
    expect($e->filasDeNegocio())->toBe($antes);
})->with('operaciones_de_caja');

it('con usuario valido deja actor, caja y autorizador en la bitacora y en activity_log', function (string $clase) {
    $e = EscenarioPos::crear();
    $op = $clase::ejemploValido($e);
    $actor = $e->actorValido($op);

    $resultado = $e->como($actor, fn () => ejecutorPos()->ejecutar($op));

    $fila = ultimaOperacionPos();
    expect($resultado->ok)->toBeTrue()
        ->and($fila->resultado)->toBe('ok')
        ->and($fila->operacion)->toBe($op->nombre())
        ->and($fila->actor_id)->toBe($actor->getKey())
        ->and($fila->caja_id)->toBe($op->cajaId())
        ->and($fila->tenant_id)->toBe($e->tenant)
        ->and(app(CadenaDeBitacora::class)->verificar($e->tenant))->toBeTrue();
    if ($op->requiereAutorizacion()) {
        expect($fila->autorizador_id)->not->toBeNull()->not->toBe($actor->getKey());
    }

    $actividad = Activity::query()->orderByDesc('id')->firstOrFail();
    expect($actividad->causer_id)->toBe($actor->getKey())
        ->and($actividad->properties->get('caja_id'))->toBe($op->cajaId());
})->with('operaciones_de_caja');

it('escribir un modelo transaccional del pos fuera del ejecutor lanza OperacionSinEjecutor', function () {
    $e = EscenarioPos::crear();

    expect(fn () => Autorizacion::query()->create([
        'caja_id' => $e->cajaA->getKey(),
        'operacion' => 'retiro',
        'solicitante_id' => $e->cajeroA->getKey(),
        'autorizador_id' => $e->supervisorA->getKey(),
        'monto' => 10000,
        'expira_en' => now()->addSeconds(120),
    ]))->toThrow(OperacionSinEjecutor::class);
});

it('toda ruta pos que exista lleva auth, sesion acotada, mfa y throttle', function () {
    // POS-1 no crea rutas; el «no vacío» de la spec (A.1) entra con la primera ruta pos.* (POS-2 o POS-9).
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn ($r) => str_starts_with((string) $r->getName(), 'pos.'));

    foreach ($rutas as $ruta) {
        $mw = collect($ruta->gatherMiddleware())->filter(fn ($m) => is_string($m));
        $nombre = (string) $ruta->getName();
        expect($mw->contains(fn ($m) => $m === 'auth' || str_starts_with($m, 'auth:')))->toBeTrue("{$nombre} sin auth")
            ->and($mw->contains('sesion.acotada'))->toBeTrue("{$nombre} sin sesion.acotada")
            ->and($mw->contains('mfa'))->toBeTrue("{$nombre} sin mfa")
            ->and($mw->contains(fn ($m) => str_starts_with($m, 'throttle:')))->toBeTrue("{$nombre} sin throttle");
    }
    expect(true)->toBeTrue();
});

arch('las operaciones de caja son finales e implementan el contrato')
    ->expect('Hefesto\Modulos\Pos\Operaciones')
    ->classes()
    ->toImplement(OperacionDeCaja::class)
    ->toBeFinal();

arch('solo Operaciones e Importacion usan los servicios de escritura de las piezas')
    ->expect('Hefesto\Modulos\Pos')
    ->not->toUse([Caja::class, Inventario::class, ContratoCuentaCorriente::class, CuentaCorriente::class, Documentos::class])
    ->ignoring(['Hefesto\Modulos\Pos\Operaciones', 'Hefesto\Modulos\Pos\Importacion']);
```

### Test de aceptación de la tarea — `tests/Generador/Modulos/Pos/EsquemaPosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\OperacionSinEjecutor;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Caja;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('crea las ocho tablas de POS-1 con id, tenant y marcas de tiempo', function () {
    foreach (['pos_cajas', 'pos_asignaciones', 'pos_pines', 'pos_autorizaciones', 'pos_operaciones', 'pos_terminales', 'pos_terminal_sesiones', 'pos_cajeros_habilitados'] as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue($tabla)
            ->and(Schema::hasColumns($tabla, ['id', 'tenant_id', 'created_at', 'updated_at']))->toBeTrue($tabla);
    }
    expect(Schema::hasColumns('pos_operaciones', ['caja_id', 'sesion_caja_id', 'operacion', 'actor_id', 'autorizador_id', 'clave_idempotencia', 'objeto_tipo', 'objeto_id', 'monto', 'resultado', 'codigo_error', 'ip_hash', 'hash_anterior', 'hash', 'ocurrio_en', 'secuencia']))->toBeTrue()
        ->and(Schema::hasColumns('pos_terminal_sesiones', ['terminal_id', 'sesion_caja_id', 'user_id', 'login_mfa_en', 'reautenticado_en', 'vence_en', 'activo', 'activo_clave', 'ultima_actividad_en', 'intentos_pin', 'pin_bloqueado_hasta']))->toBeTrue()
        ->and(Schema::hasColumns('pos_autorizaciones', ['caja_id', 'operacion', 'solicitante_id', 'autorizador_id', 'objeto_tipo', 'objeto_id', 'monto', 'motivo', 'expira_en', 'usada_en']))->toBeTrue();
});

it('ninguna tabla pos guarda json y el unico text es el motivo cifrado', function () {
    $permitidos = ['pos_autorizaciones.motivo'];
    $tablas = collect(Schema::getTables())->pluck('name')->filter(fn ($t) => str_starts_with($t, 'pos_'));

    expect($tablas)->toHaveCount(8);
    foreach ($tablas as $tabla) {
        foreach (Schema::getColumns($tabla) as $columna) {
            $tipo = strtolower($columna['type_name']);
            expect(in_array($tipo, ['json', 'jsonb'], true))->toBeFalse("{$tabla}.{$columna['name']} es JSON");
            if (in_array($tipo, ['text', 'mediumtext', 'longtext'], true)) {
                expect($permitidos)->toContain("{$tabla}.{$columna['name']}");
            }
        }
    }
});

it('el escenario crea dos cajas con sus umbrales y cuatro usuarios asignados en A', function () {
    $e = EscenarioPos::crear();
    $a = Caja::query()->findOrFail($e->cajaA->getKey());

    expect(Caja::query()->pluck('codigo')->sort()->values()->all())->toBe(['A', 'B'])
        ->and($a->tenant_id)->toBe('T1')
        ->and([$a->umbral_descuento_bps, $a->umbral_diferencia, $a->umbral_devolucion, $a->umbral_retiro])->toBe([1000, 1000, 20000, 0])
        ->and(Asignacion::query()->where('caja_id', $e->cajaA->getKey())->count())->toBe(4)
        ->and(Asignacion::query()->where('user_id', $e->cajeroA->getKey())->sole()->rol)->toBe(RolCaja::Cajero)
        ->and(Asignacion::query()->where('user_id', $e->adminA->getKey())->sole()->rol)->toBe(RolCaja::Administrador)
        ->and($e->otraCajaQue($e->cajaA->getKey()))->toBe($e->cajaB->getKey());
});

it('usuarioCon crea asignaciones vencidas y usuarioSinAsignacion no tiene ninguna', function () {
    $e = EscenarioPos::crear();
    $vencido = $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey(), vencida: true);
    $sin = $e->usuarioSinAsignacion();

    $asignacion = Asignacion::query()->where('user_id', $vencido->getKey())->sole();
    expect($asignacion->caja_id)->toBe($e->cajaB->getKey())
        ->and($asignacion->vigente_hasta->isPast())->toBeTrue()
        ->and(Asignacion::query()->where('user_id', $sin->getKey())->exists())->toBeFalse();
});

it('las cajas de otro tenant no se ven y sin tenant no se ve nada', function () {
    EscenarioPos::crear('T1');
    $t2 = EscenarioPos::crear('T2');

    Comun::conTenant('T1');
    expect(Caja::query()->count())->toBe(2)
        ->and(Caja::query()->find($t2->cajaA->getKey()))->toBeNull()
        ->and(Asignacion::query()->where('caja_id', $t2->cajaA->getKey())->count())->toBe(0);

    Comun::conTenant(null);
    expect(Caja::query()->count())->toBe(0)
        ->and(Asignacion::query()->count())->toBe(0);
});

it('el codigo de caja es unico por tenant y el tenant del cuerpo se ignora', function () {
    EscenarioPos::crear();

    $c = Caja::query()->create(['tenant_id' => 'OTRO', 'codigo' => 'C', 'nombre' => 'Caja C']);
    expect($c->tenant_id)->toBe('T1');
    expect(fn () => Caja::query()->create(['codigo' => 'A', 'nombre' => 'Otra A']))
        ->toThrow(UniqueConstraintViolationException::class);
});

it('los modelos transaccionales no se escriben fuera del ejecutor', function () {
    $e = EscenarioPos::crear();

    expect(fn () => Autorizacion::query()->create(['caja_id' => $e->cajaA->getKey(), 'operacion' => 'retiro', 'solicitante_id' => 1, 'autorizador_id' => 2, 'expira_en' => now()]))
        ->toThrow(OperacionSinEjecutor::class);
    expect(fn () => CajeroHabilitado::query()->create(['sesion_caja_id' => str_repeat('A', 26), 'user_id' => 1, 'habilitado_por' => 2, 'habilitado_en' => now()]))
        ->toThrow(OperacionSinEjecutor::class);
    expect(fn () => Operacion::query()->create(['caja_id' => $e->cajaA->getKey(), 'operacion' => 'x', 'actor_id' => 1, 'resultado' => 'ok']))
        ->toThrow(OperacionSinEjecutor::class);
});
```

### Pasos

1. Rojo del contrato: `bash $S/verificar.sh pos-1 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
2. Rojo de la tarea: `bash $S/verificar.sh pos-1 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/EsquemaPosTest.php'`
3. Implementar.
4. Verde: `bash $S/verificar.sh pos-1 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/EsquemaPosTest.php'`
5. Sin regresión de `pos-reglas`: `bash $S/verificar.sh pos-1 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos --exclude-group=__ninguno__ --filter="Maquinas|Totales|Devolucion|Caja|Cadena|Origen|Esquema"'`
6. PHPStan completo: `bash $S/verificar.sh pos-1 1 '~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
7. Commit: `test(pos): contrato de operaciones de caja en rojo; feat(pos): ocho tablas, modelos con guardia y escenario base`.

**Criterios:** el contrato queda en rojo por clases inexistentes (no por error de sintaxis); los 7 tests de esquema en
verde; los 6 archivos de `pos-reglas` siguen verdes.

## Tarea 2 — Doble llave: habilidades, `AutorizaCaja`, `RegistroDeCajas` y asignaciones

**Archivos:**
- `src/Habilidades.php`: `final class Habilidades { public const array TODAS = ['pos.vender', 'pos.mover_efectivo', 'pos.cerrar_con_diferencia', 'pos.devolver', 'pos.autorizar', 'pos.fiado.limite', 'pos.reportes.ver', 'pos.reportes.costos', 'pos.exportar', 'pos.cajas.gestionar']; }`.
- `src/Contratos/HabilidadesDeTenant.php`: `interface HabilidadesDeTenant { public function tiene(\Illuminate\Contracts\Auth\Authenticatable $usuario, string $habilidad): bool; }`.
  Docblock: es el enchufe de la plantilla `TenantRole` de U2 (owner → administrador, manager → supervisor,
  seller → cajero, D9); mientras U2 no lo enlace, niega todo.
- `src/Integracion/SinHabilidades.php`: implementa `HabilidadesDeTenant`, devuelve `false`.
- `src/Integracion/AutorizacionPos.php`: `implements \Hefesto\Modulos\Caja\Contratos\AutorizaCaja`;
  `puede(?Authenticatable $usuario, string $habilidad): bool` = `$usuario !== null && ! EsTecnico::es($usuario) && app(HabilidadesDeTenant::class)->tiene($usuario, $habilidad)`.
- `src/Integracion/EsTecnico.php`: `final class EsTecnico { public static function es(Authenticatable $u): bool }` =
  `$u instanceof Model && $u->getAttribute('tecnico') !== null` (la columna la agrega el importador en POS-7; sin ella,
  nadie es técnico).
- `src/Integracion/RegistroDeCajasPos.php`: `implements \Hefesto\Modulos\Caja\Contratos\RegistroDeCajas`;
  `existe(string $caja): bool` = `Caja::query()->whereKey($caja)->where('activa', true)->exists()` (con `TenantScope`);
  `nombre(string $caja): string` = el `nombre`, o `\Hefesto\Modulos\Caja\Excepciones\CajaDesconocida` si no existe.
- `src/Cajas/Asignaciones.php`:
  - `vigente(Authenticatable $usuario, string $cajaId): ?RolCaja` (asignación del tenant con `vigente_desde <= now()` y
    `vigente_hasta` null o futura);
  - `asignar(Caja $caja, Authenticatable $usuario, RolCaja $rol, Authenticatable $otorgadaPor, ?\DateTimeInterface $desde = null, ?\DateTimeInterface $hasta = null): Asignacion`:
    crea o actualiza la fila única; escribe `activity('pos')->causedBy($otorgadaPor)->withProperties(['caja_id', 'usuario_id', 'anterior' => rol anterior o 'ninguno', 'nuevo'])->log('pos.gestionar_asignacion')`
    y, dentro de `ContextoDeEjecucion::ejecutar`, una fila de bitácora `operacion = 'gestionar_asignacion'`, actor
    `otorgadaPor`, `objeto_tipo = 'usuario'`, `objeto_id = (string) id`, `resultado = 'ok'` (usa `Bitacora::registrar`
    de la Tarea 3; en esta tarea `Bitacora` se crea con lo mínimo que exige el test y la Tarea 3 la completa).
- `src/PosServiceProvider.php`: en `register()`, además de lo de `pos-reglas`: lanza
  `\LogicException('pos necesita los módulos comun y caja')` si falta `\Hefesto\Modulos\Comun\Tenancy\PerteneceATenant`
  o `\Hefesto\Modulos\Caja\Caja`; `bindIf(HabilidadesDeTenant::class, SinHabilidades::class)`;
  `bind(AutorizaCaja::class, AutorizacionPos::class)`; `bind(RegistroDeCajas::class, RegistroDeCajasPos::class)`;
  `singleton(Asignaciones::class)`. En `boot()`: `Gate::define($h, fn ($u) => app(AutorizaCaja::class)->puede($u, $h))`
  para cada `Habilidades::TODAS`.
- `config/pos.php`: agrega `'autorizacion_segundos' => 120, 'pin_intentos' => 5, 'pin_bloqueo_minutos' => 15,
  'reautenticacion_minutos' => 60, 'bloqueo_inactividad_s' => 120, 'autorizables' => ['descuento', 'retiro', 'anular_venta', 'devolucion']`.
- `tests/Generador/Modulos/Pos/Soporte/HabilidadesDePrueba.php`: implementa `HabilidadesDeTenant`; concede toda
  habilidad `caja.*` y `pos.*` salvo a los ids en `private array $negados` (`array<int, true>`); `negar(int $id): void`.
- `EscenarioPos::crear()`: si `HabilidadesDeTenant` no está enlazada a un `HabilidadesDePrueba`, enlaza uno
  (`app()->instance`); `usuarioCon(..., sinHabilidad: true)` llama a `negar()`.

### Test de aceptación — `tests/Generador/Modulos/Pos/DobleLlaveTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Caja\Caja as ServicioCaja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Contratos\RegistroDeCajas;
use Hefesto\Modulos\Caja\Excepciones\CajaDesconocida;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Pos\Cajas\Asignaciones;
use Hefesto\Modulos\Pos\Contratos\HabilidadesDeTenant;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Habilidades;
use Hefesto\Modulos\Pos\Integracion\AutorizacionPos;
use Hefesto\Modulos\Pos\Integracion\SinHabilidades;
use Hefesto\Modulos\Pos\Models\Operacion;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Gate;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('pos enlaza AutorizaCaja y declara sus habilidades; sin plantilla de roles niega todo', function () {
    $u = User::factory()->create();

    expect(app(AutorizaCaja::class))->toBeInstanceOf(AutorizacionPos::class)
        ->and(app(HabilidadesDeTenant::class))->toBeInstanceOf(SinHabilidades::class)
        ->and(Gate::forUser($u)->allows('pos.vender'))->toBeFalse()
        ->and(Gate::forUser($u)->allows('caja.abrir'))->toBeFalse();
    foreach (Habilidades::TODAS as $h) {
        expect(Gate::has($h))->toBeTrue($h);
    }
});

it('con la plantilla la misma llave concede pos y caja, salvo sin habilidad o al usuario tecnico', function () {
    $e = EscenarioPos::crear();
    $sin = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey(), sinHabilidad: true);
    $tecnico = User::factory()->create()->forceFill(['tecnico' => 'importado']);

    expect(Gate::forUser($e->cajeroA)->allows('pos.vender'))->toBeTrue()
        ->and(Gate::forUser($e->cajeroA)->allows('caja.abrir'))->toBeTrue()
        ->and(Gate::forUser($sin)->allows('pos.vender'))->toBeFalse()
        ->and(Gate::forUser($sin)->allows('caja.abrir'))->toBeFalse()
        ->and(Gate::forUser($tecnico)->allows('pos.vender'))->toBeFalse()
        ->and(Gate::forUser($tecnico)->allows('caja.abrir'))->toBeFalse();
});

it('la asignacion vigente da el rol; vencida, futura, de otra caja o de otro tenant no', function () {
    $e = EscenarioPos::crear();
    $a = app(Asignaciones::class);
    $futuro = User::factory()->create();
    $a->asignar($e->cajaA, $futuro, RolCaja::Cajero, $e->adminA, desde: now()->addDay());

    expect($a->vigente($e->cajeroA, $e->cajaA->getKey()))->toBe(RolCaja::Cajero)
        ->and($a->vigente($e->adminA, $e->cajaA->getKey()))->toBe(RolCaja::Administrador)
        ->and($a->vigente($e->cajeroA, $e->cajaB->getKey()))->toBeNull()
        ->and($a->vigente($e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey(), vencida: true), $e->cajaA->getKey()))->toBeNull()
        ->and($a->vigente($futuro, $e->cajaA->getKey()))->toBeNull();

    EscenarioPos::crear('T2');
    Comun::conTenant('T2');
    expect($a->vigente($e->cajeroA, $e->cajaA->getKey()))->toBeNull();
});

it('cambiar un rol de caja deja anterior y nuevo, con actor y sin pii', function () {
    $e = EscenarioPos::crear();
    $cajero = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    app(Asignaciones::class)->asignar($e->cajaA, $cajero, RolCaja::Supervisor, $e->adminA);

    $fila = Operacion::query()->where('operacion', 'gestionar_asignacion')->orderByDesc('secuencia')->firstOrFail();
    $props = Activity::query()->where('description', 'pos.gestionar_asignacion')->latest('id')->firstOrFail()->properties->toArray();
    expect(app(Asignaciones::class)->vigente($cajero, $e->cajaA->getKey()))->toBe(RolCaja::Supervisor)
        ->and($fila->actor_id)->toBe($e->adminA->getKey())
        ->and($fila->objeto_tipo)->toBe('usuario')
        ->and($fila->objeto_id)->toBe((string) $cajero->getKey())
        ->and($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and($props)->toMatchArray(['anterior' => 'cajero', 'nuevo' => 'supervisor'])
        ->and((string) json_encode($props))->not->toContain($cajero->email)->not->toContain($cajero->name);
});

it('el registro de cajas conoce solo las cajas activas del tenant y caja abre solo sobre ellas', function () {
    $e = EscenarioPos::crear();
    $t2 = EscenarioPos::crear('T2');
    Comun::conTenant('T1');
    $e->cajaB->forceFill(['activa' => false])->save();
    $registro = app(RegistroDeCajas::class);

    expect($registro->existe($e->cajaA->getKey()))->toBeTrue()
        ->and($registro->nombre($e->cajaA->getKey()))->toBe('Caja A')
        ->and($registro->existe($e->cajaB->getKey()))->toBeFalse()
        ->and($registro->existe($t2->cajaA->getKey()))->toBeFalse()
        ->and($registro->existe('no-existe'))->toBeFalse();
    expect(fn () => $registro->nombre($t2->cajaA->getKey()))->toThrow(CajaDesconocida::class);

    Auth::guard('web')->setUser($e->cajeroA);
    expect(fn () => app(ServicioCaja::class)->abrirSesion($t2->cajaA->getKey(), Dinero::clp(0), 'x-otro-tenant'))
        ->toThrow(CajaDesconocida::class);
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/DobleLlaveTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/DobleLlaveTest.php tests/Generador/Modulos/Pos/EsquemaPosTest.php'`
4. PHPStan: `bash $S/verificar.sh pos-1 2 '~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Commit: `feat(pos): doble llave con habilidades de tenant que fallan cerradas, registro de cajas y asignaciones auditadas`.

## Tarea 3 — `EjecutorDeOperaciones`, contrato `OperacionDeCaja` y bitácora encadenada

**Archivos:**
- `src/Contratos/OperacionDeCaja.php` (la de `spec:601-616`, ampliada; ver Diagnóstico):
```php
interface OperacionDeCaja
{
    /** Fábrica obligatoria: una instancia válida sobre el escenario de prueba. */
    public static function ejemploValido(EscenarioDePrueba $e): static;
    public function nombre(): string;                 // 'abrir_sesion', 'habilitar_cajero', …
    public function cajaId(): string;                 // resuelta desde un modelo del servidor, nunca del request
    public function sesionCajaId(): ?string;
    public function habilidad(): string;              // Gate de P-11 o pos.*
    public function rolMinimo(): RolCaja;
    public function requiereCajeroHabilitado(): bool; // titular o cajero habilitado en la sesión (R-CAJ-A)
    public function soloTitular(): bool;              // cierre y arqueo: solo el titular
    public function requiereAutorizacion(): bool;     // calculado con los umbrales de la caja
    public function operacionAutorizable(): string;   // 'retiro', 'descuento', 'anular_venta', … (R-AUT)
    public function autorizacionId(): ?string;
    public function conAutorizacion(?string $autorizacionId): static; // devuelve un clon
    public function claveIdempotencia(): string;
    public function objetoTipo(): ?string;
    public function objetoId(): ?string;
    public function monto(): ?int;
    public function aplicar(ContextoDeOperacion $ctx): Resultado;
}
```
- `src/Contratos/EscenarioDePrueba.php`: `caja(string $codigo): Caja`, `sesionA(): SesionCaja`,
  `titularA(): Authenticatable`, `supervisor(): Authenticatable`, `nuevoCajero(string $codigo): Authenticatable`
  (asignado vigente, sin habilitar), `habilitadoEnTerminal(): Authenticatable` (nuevo cajero de A habilitado en la
  sesión y, desde la Tarea 6, con ingreso MFA en el terminal de A), `terminalA(): Terminal`. Docblock: solo lo
  implementa el soporte de pruebas.
- `src/Contratos/VerificaPin.php` (lo usan las Tareas 4 y 6): `usuarioDelPin(Authenticatable $actor): Authenticatable`,
  `pin(): string`, `terminalDelPin(): ?Terminal`, `validarAntesDelPin(ContextoDeOperacion $ctx): void`.
- `src/Atributos/Transicion.php`: `#[\Attribute(\Attribute::TARGET_CLASS | \Attribute::IS_REPEATABLE)] final class Transicion { public function __construct(public string $maquina, public string $transicion) {} }`.
- `src/Ejecucion/Resultado.php`: `final readonly class Resultado(bool $ok, ?string $objetoTipo = null, ?string $objetoId = null, array $datos = [])`
  (`array<string, int|string|bool|null>`), `aArray(): array{ok: bool, objeto_tipo: ?string, objeto_id: ?string, datos: array<string, int|string|bool|null>}`
  y `static desdeArray(array $a): self`.
- `src/Ejecucion/ContextoDeOperacion.php`: `final readonly class` con `string $tenant`, `Authenticatable $actor`,
  `RolCaja $rol`, `Caja $caja`, `?SesionCaja $sesion`, `bool $esTitular`, `bool $esHabilitado`, `?Autorizacion $autorizacion`;
  `conAutorizacion(Autorizacion $a): self`.
- `src/Ejecucion/RegistroDeOperaciones.php`: `final class` con `public const array OPERACIONES` (`list<class-string<OperacionDeCaja>>`)
  y `public static function todas(): array` (`list<class-string<OperacionDeCaja>>`). En esta tarea la lista es vacía; las
  Tareas 4, 5 y 6 agregan las suyas.
- `src/Ejecucion/ResolutorDeActor.php`: `actual(): ?Authenticatable` = `Auth::guard('web')->user()` (la Tarea 6 agrega
  el terminal).
- `src/Seguridad/HuellaDeIp.php`: `de(?string $ip): string` = `hash_hmac('sha256', "pos.ip\0".($ip ?? ''), $clave)`, con
  `$clave = base64_decode(config('comun.indice.claves')[config('comun.indice.actual')] ?? '', true)`; si no son 32 bytes,
  `\LogicException('Falta la clave de índice de comun para ip_hash')`.
- `src/Ejecucion/Bitacora.php`: `registrar(array $f): Operacion` (`$f` = `array{caja_id: string, sesion_caja_id: ?string, operacion: string, actor_id: int, autorizador_id: ?int, clave_idempotencia: ?string, objeto_tipo: ?string, objeto_id: ?string, monto: ?int, resultado: 'ok'|'rechazada', codigo_error: ?string}`):
  exige `ContextoDeEjecucion::activo()` (si no, `OperacionSinEjecutor`); toma la última fila del tenant por `secuencia`
  con `lockForUpdate`; `hash_anterior` = su `hash` o `CadenaDeBitacora::GENESIS`; `secuencia` = +1; `ip_hash` =
  `HuellaDeIp::de(request()->ip())`; `ocurrio_en` = `now('UTC')` a segundos, guardado como `Y-m-d H:i:s`; `hash` =
  `CadenaDeBitacora::hash($anterior, Bitacora::canonica($fila))`. `public static function canonica(array|Operacion $f): array`
  arma los 14 `CAMPOS` con `ocurrio_en` como `str_replace(' ', 'T', $crudo).'Z'` (sobre `getRawOriginal` al leer),
  `monto` como `int|null` y `actor_id`/`autorizador_id` como vienen (la cadena los vuelve texto).
- `src/Seguridad/CadenaDeBitacora.php` (se amplía, sin cambiar lo de `pos-reglas`): `verificar(string $tenant): bool` =
  `primeraRota(...) === null` sobre las filas del tenant (sin `TenantScope`, `where('tenant_id', $tenant)`,
  `orderBy('secuencia')`, `lazy()`), cada una como `Bitacora::canonica($fila) + ['hash' => …, 'hash_anterior' => …]`.
- `src/Excepciones/AutorizacionRequerida.php` («Esta operación requiere autorización de un supervisor»),
  `AutorizacionInvalida.php` («La autorización no es válida para esta operación»): `final … extends ReglaDePosIncumplida`.
  `src/Excepciones/ReglaDePosIncumplida.php`: **se quita `final`** (nada más cambia).
- `src/Ejecucion/EjecutorDeOperaciones.php`: `ejecutar(OperacionDeCaja $op): Resultado`. Orden (§6, `spec:569-593`):
  0. si `ContextoDeEjecucion::activo()`: `\LogicException('El ejecutor no se anida')`;
  1. **tenant**: `ResolutorDeTenant::tenantActual()`; null → `TenantNoResuelto`, sin fila;
  2. **actor**: `ResolutorDeActor::actual()`; null → `AuthenticationException`, sin fila. `EsTecnico::es($actor)` →
     rechazo 403;
  3. **caja del objeto**: `Caja::query()->findOrFail($op->cajaId())` (otro tenant → `ModelNotFoundException`, sin fila).
     Sesión: si `sesionCajaId()` no es null, `SesionCaja::query()->findOrFail()` y su `caja` debe ser la de la op (si
     no, `ModelNotFoundException`); si es null y la op exige habilitado o titular, la sesión abierta de esa caja (sin
     ella, rechazo por regla «No hay una caja abierta»). `esTitular` = `sesion.usuario_id === (string) actor id`;
     `esHabilitado` = fila de `CajeroHabilitado` de esa sesión y usuario con `revocado_en` null;
  4. **asignación vigente y permiso**: `Asignaciones::vigente()` null, `Gate::forUser($actor)->denies($op->habilidad())`,
     `! $rol->alMenos($op->rolMinimo())`, `requiereCajeroHabilitado() && ! (esTitular || esHabilitado)` o
     `soloTitular() && ! esTitular` → rechazo 403;
  5. **autorización**: si la op implementa `VerificaPin`, `validarAntesDelPin($ctx)` (un `AuthorizationException` →
     rechazo 403) y `ServicioDePin::verificar(...)` (Tarea 4). Si `requiereAutorizacion()`: `autorizacionId()` null →
     rechazo `AutorizacionRequerida`; prevalidación sin bloqueo (Tarea 4) → rechazo `AutorizacionInvalida`;
  6. **idempotencia y efecto**: `Idempotencia::ejecutar('pos.'.$op->nombre().':'.$op->claveIdempotencia(), $huella, fn () => DB::transaction(...))`,
     con `$huella = ['op' => nombre, 'caja' => cajaId, 'sesion' => sesionCajaId, 'objeto_tipo', 'objeto_id', 'monto', 'autorizacion' => autorizacionId]`
     (nunca el PIN). Dentro de la transacción y de `ContextoDeEjecucion::ejecutar`: consume la autorización (Tarea 4);
     `Auth::guard('web')->setUser($actor)` (restaura el anterior en `finally`, para que `caja` registre como usuario y
     causer al actor validado, también en el terminal); `$r = $op->aplicar($ctx)`; `Bitacora::registrar` con
     `resultado = 'ok'`; `activity('pos')->causedBy($actor)->withProperties(['caja_id', 'sesion_caja_id', 'operacion', 'objeto_tipo', 'objeto_id', 'monto'])->log('pos.'.$op->nombre())`;
     devuelve `$r->aArray()`. Una repetición con la misma clave y huella devuelve `Resultado::desdeArray` sin filas nuevas.
  - **Rechazo** (`AuthorizationException`, `ReglaDePosIncumplida` y subclases, lanzados en 2-5 o por `aplicar`): tras el
    rollback, en `DB::transaction` propia y `ContextoDeEjecucion::ejecutar`, **una** fila `resultado = 'rechazada'` con
    el actor, la caja, `operacion = $op->nombre()` y `codigo_error` ∈ `sin_permiso`, `autorizacion_requerida`,
    `autorizacion_invalida`, `regla`; luego relanza la misma excepción. Un 403 se lanza como `AuthorizationException`.
  - El ejecutor no se llama dentro de una transacción del llamador (documentarlo): si el llamador revierte, la fila
    rechazada se perdería.
- `PosServiceProvider::register()`: `singleton(EjecutorDeOperaciones::class)`, `singleton(Bitacora::class)`,
  `singleton(ResolutorDeActor::class)`.
- `tests/Generador/Modulos/Pos/Fixtures/OperacionDePrueba.php` (`final`, implementa `OperacionDeCaja`; **no** está en
  `src/`, así que el contrato no la descubre): constructor
  `(string $cajaId, string $clave, RolCaja $rolMinimo = RolCaja::Cajero, bool $requiereAutorizacion = false, ?int $monto = null, bool $fallar = false, bool $requiereHabilitado = false, bool $soloTitular = false, ?string $sesionCajaId = null)`;
  `nombre()` `'prueba'`, `habilidad()` `'pos.vender'`, `operacionAutorizable()` `'prueba'`, `objetoTipo()` `'prueba'`,
  `objetoId()` null; `aplicar()` crea un `CajeroHabilitado` (`sesion_caja_id` = `$ctx->sesion?->getKey() ?? str_repeat('A', 26)`,
  `user_id` = `random_int(900000, 999999)`, `habilitado_por` = actor), si `$fallar` lanza
  `ReglaDePosIncumplida('Regla de prueba incumplida')` y devuelve `new Resultado(true, 'prueba', null, ['actor_id' => (int) auth()->id()])`.
  `ejemploValido()` = `new self($e->caja('A')->getKey(), (string) Str::ulid())`.
- `EscenarioPos::ejecutar(OperacionDeCaja $op): Resultado` (= `app(EjecutorDeOperaciones::class)->ejecutar($op)`) y la
  implementación de `EscenarioDePrueba` (`caja()`, `titularA()`, `supervisor()`; el resto llega en las Tareas 5 y 6 y
  hasta entonces lanza `\LogicException('disponible desde la Tarea N')`).

### Test de aceptación — `tests/Generador/Modulos/Pos/EjecutorTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Idempotencia\ClaveIdempotenciaReutilizada;
use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Pos\Ejecucion\ContextoDeEjecucion;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\OperacionSinEjecutor;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Fixtures\OperacionDePrueba;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

function opDePrueba(EscenarioPos $e, mixed ...$args): OperacionDePrueba
{
    return new OperacionDePrueba($e->cajaA->getKey(), (string) Str::ulid(), ...$args);
}

function efectosDePrueba(): int
{
    return CajeroHabilitado::query()->where('user_id', '>=', 900000)->count();
}

it('sin usuario autenticado lanza AuthenticationException y no escribe nada', function () {
    $e = EscenarioPos::crear();
    $op = opDePrueba($e);
    Auth::guard('web')->forgetUser();
    $antes = $e->filasDeNegocio();
    $bitacora = Operacion::query()->count();

    expect(fn () => $e->ejecutar($op))->toThrow(AuthenticationException::class);
    expect(Operacion::query()->count())->toBe($bitacora)->and($e->filasDeNegocio())->toBe($antes);
});

it('sin tenant resuelto no ejecuta ni escribe', function () {
    $e = EscenarioPos::crear();
    $op = opDePrueba($e);
    $total = DB::table('pos_operaciones')->count();
    Auth::guard('web')->setUser($e->cajeroA);
    Comun::conTenant(null);

    expect(fn () => $e->ejecutar($op))->toThrow(TenantNoResuelto::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total);
});

it('cada falla de la doble llave da 403 con una sola fila rechazada', function (string $caso) {
    $e = EscenarioPos::crear();
    $op = opDePrueba($e, rolMinimo: RolCaja::Supervisor);
    $usuario = match ($caso) {
        'sin_asignacion' => $e->usuarioSinAsignacion(),
        'otra_caja' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey()),
        'vencida' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey(), vencida: true),
        'sin_habilidad' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey(), sinHabilidad: true),
        'rol_inferior' => $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey()),
        'tecnico' => $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey())->forceFill(['tecnico' => 'importado']),
    };
    $antes = $e->filasDeNegocio();
    $bitacora = Operacion::query()->count();

    expect(fn () => $e->como($usuario, fn () => $e->ejecutar($op)))->toThrow(AuthorizationException::class);

    $fila = Operacion::query()->orderByDesc('secuencia')->firstOrFail();
    expect(Operacion::query()->count())->toBe($bitacora + 1)
        ->and($e->filasDeNegocio())->toBe($antes)
        ->and($fila->resultado)->toBe('rechazada')
        ->and($fila->codigo_error)->toBe('sin_permiso')
        ->and($fila->operacion)->toBe('prueba')
        ->and($fila->actor_id)->toBe($usuario->getKey())
        ->and($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and(app(CadenaDeBitacora::class)->verificar('T1'))->toBeTrue();
})->with(['sin_asignacion', 'otra_caja', 'vencida', 'sin_habilidad', 'rol_inferior', 'tecnico']);

it('una caja de otro tenant da 404 sin escribir en ningun tenant', function () {
    $t1 = EscenarioPos::crear('T1');
    $op = opDePrueba($t1);
    $t2 = EscenarioPos::crear('T2');
    $total = DB::table('pos_operaciones')->count();

    expect(fn () => $t2->como($t2->supervisorA, fn () => $t2->ejecutar($op)))->toThrow(ModelNotFoundException::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total);
});

it('con usuario valido deja la fila ok encadenada, la huella de ip y activity_log sin pii', function () {
    $e = EscenarioPos::crear();

    $r = $e->como($e->cajeroA, fn () => $e->ejecutar(opDePrueba($e, monto: 1590)));

    $fila = Operacion::query()->orderByDesc('secuencia')->firstOrFail();
    expect($r->ok)->toBeTrue()
        ->and($r->datos['actor_id'])->toBe($e->cajeroA->getKey())
        ->and($fila->resultado)->toBe('ok')
        ->and($fila->operacion)->toBe('prueba')
        ->and($fila->actor_id)->toBe($e->cajeroA->getKey())
        ->and($fila->caja_id)->toBe($e->cajaA->getKey())
        ->and($fila->tenant_id)->toBe('T1')
        ->and($fila->monto)->toBe(1590)
        ->and($fila->ip_hash)->toMatch('/\A[0-9a-f]{64}\z/')
        ->and($fila->ip_hash)->not->toBe(hash('sha256', '127.0.0.1'))
        ->and(app(CadenaDeBitacora::class)->verificar('T1'))->toBeTrue();

    $actividad = Activity::query()->where('description', 'pos.prueba')->latest('id')->firstOrFail();
    expect($actividad->causer_id)->toBe($e->cajeroA->getKey())
        ->and(array_keys($actividad->properties->toArray()))
        ->toEqualCanonicalizing(['caja_id', 'sesion_caja_id', 'operacion', 'objeto_tipo', 'objeto_id', 'monto']);
});

it('una regla incumplida en aplicar revierte el efecto y deja una fila rechazada', function () {
    $e = EscenarioPos::crear();
    $bitacora = Operacion::query()->count();

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(opDePrueba($e, fallar: true))))
        ->toThrow(ReglaDePosIncumplida::class, 'Regla de prueba incumplida');

    $fila = Operacion::query()->orderByDesc('secuencia')->firstOrFail();
    expect(efectosDePrueba())->toBe(0)
        ->and(Operacion::query()->count())->toBe($bitacora + 1)
        ->and($fila->resultado)->toBe('rechazada')
        ->and($fila->codigo_error)->toBe('regla');
});

it('la misma clave no repite el efecto ni la fila; otra huella con la misma clave se rechaza', function () {
    $e = EscenarioPos::crear();
    $clave = (string) Str::ulid();
    $op = new OperacionDePrueba($e->cajaA->getKey(), $clave, monto: 100);
    $bitacora = Operacion::query()->count();

    $r1 = $e->como($e->cajeroA, fn () => $e->ejecutar($op));
    $r2 = $e->como($e->cajeroA, fn () => $e->ejecutar($op));

    expect($r2)->toEqual($r1)
        ->and(Operacion::query()->count())->toBe($bitacora + 1)
        ->and(efectosDePrueba())->toBe(1);
    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(new OperacionDePrueba($e->cajaA->getKey(), $clave, monto: 200))))
        ->toThrow(ClaveIdempotenciaReutilizada::class);
});

it('la cadena verifica y detecta una fila alterada por fuera del modelo', function () {
    $e = EscenarioPos::crear();
    foreach ([100, 200, 300] as $monto) {
        $e->como($e->cajeroA, fn () => $e->ejecutar(opDePrueba($e, monto: $monto)));
    }
    expect(app(CadenaDeBitacora::class)->verificar('T1'))->toBeTrue();

    DB::table('pos_operaciones')->where('operacion', 'prueba')->where('monto', 200)->update(['monto' => 2000]);

    expect(app(CadenaDeBitacora::class)->verificar('T1'))->toBeFalse();
});

it('la bitacora no se modifica ni se borra, ni siquiera desde el ejecutor', function () {
    $e = EscenarioPos::crear();
    $e->como($e->cajeroA, fn () => $e->ejecutar(opDePrueba($e)));
    $fila = Operacion::query()->orderByDesc('secuencia')->firstOrFail();

    expect(fn () => $fila->update(['monto' => 1]))->toThrow(OperacionSinEjecutor::class);
    expect(fn () => ContextoDeEjecucion::ejecutar(fn () => $fila->update(['monto' => 1])))
        ->toThrow(LogicException::class, 'La bitácora no se modifica');
    expect(fn () => ContextoDeEjecucion::ejecutar(fn () => $fila->delete()))
        ->toThrow(LogicException::class, 'La bitácora no se modifica');
});

it('el ejecutor no se anida', function () {
    $e = EscenarioPos::crear();

    expect(fn () => $e->como($e->cajeroA, fn () => ContextoDeEjecucion::ejecutar(fn () => $e->ejecutar(opDePrueba($e)))))
        ->toThrow(LogicException::class, 'El ejecutor no se anida');
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/EjecutorTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/EjecutorTest.php tests/Generador/Modulos/Pos/DobleLlaveTest.php tests/Generador/Modulos/Pos/CadenaDeBitacoraTest.php'`
4. PHPStan: `bash $S/verificar.sh pos-1 3 '~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Commit: `feat(pos): ejecutor único de operaciones de caja con doble llave, idempotencia y bitácora encadenada`.

**Criterios:** `CadenaDeBitacoraTest` de `pos-reglas` sigue verde sin cambios; ninguna fila rechazada ni ok sale del
ejecutor sin `ip_hash`, `hash_anterior`, `hash` y `secuencia`.

## Tarea 4 — PIN Argon2id, `OtorgarAutorizacion` y consumo de la autorización (R-AUT)

**Archivos:**
- `src/Seguridad/ServicioDePin.php`:
  - `fijar(Authenticatable $u, #[\SensitiveParameter] string $pin): Pin`: exige `/\A\d{6}\z/` (si no,
    `ReglaDePosIncumplida('El PIN debe tener 6 dígitos')`); `pin_hash = Hash::driver('argon2id')->make($pin)`, `intentos = 0`,
    `bloqueado_hasta = null`, `rotado_en = now()`; `activity('pos')->causedBy($u)->withProperties(['usuario_id'])->log('pos.pin_rotado')`;
  - `verificar(Authenticatable $u, #[\SensitiveParameter] string $pin, ?TerminalSesion $enTerminal, array $bitacora): void`
    (`$bitacora` = caja, sesión, operación, actor y clave para las filas). Los contadores son los de `$enTerminal`
    (`intentos_pin`, `pin_bloqueado_hasta`; R-PIN) o, si es null, los de `pos_pines` (`intentos`, `bloqueado_hasta`;
    R-AUT). En una `DB::transaction` **propia** y `ContextoDeEjecucion::ejecutar` (para que sobrevivan al rechazo):
    - bloqueado (`*_bloqueado_hasta` futuro) → fila `operacion = <op>`, `resultado = 'rechazada'`, `codigo_error = 'pin_bloqueado'`,
      y lanza `PinBloqueado`;
    - sin `Pin` o `Hash::driver('argon2id')->check()` falso → `intentos + 1`, fila `operacion = 'pin_fallido'`
      (`rechazada`, `codigo_error = 'pin_incorrecto'`, `objeto_tipo = 'usuario'`, `objeto_id` = id del dueño del PIN);
      al llegar a `config('pos.pin_intentos')`, `bloqueado_hasta = now() + pos.pin_bloqueo_minutos`, `intentos = 0` y una
      fila `operacion = 'pin_bloqueado'`; lanza `PinIncorrecto`;
    - correcto → no escribe nada aquí.
  - `registrarExito(Authenticatable $u, ?TerminalSesion $enTerminal, array $bitacora): void` (lo llama el ejecutor dentro
    de la transacción del efecto): pone en cero los contadores y escribe la fila `operacion = 'pin_ok'`.
  - `desbloquear(Authenticatable $u, ?TerminalSesion $enTerminal): void` (lo usa `DesbloquearPin`, Tarea 6).
  - Nunca escribe el PIN, su hash ni su largo en filas, actividad, logs ni mensajes.
- `src/Excepciones/PinIncorrecto.php` (`final … extends ReglaDePosIncumplida`, «PIN incorrecto»),
  `PinBloqueado.php` (`final … extends \DomainException`, «PIN bloqueado; pida a un supervisor que lo desbloquee»;
  el HTTP de POS-9 lo traduce a 423), `AutorizacionPropia.php` (`final … extends ReglaDePosIncumplida`, constructor sin
  argumentos con «Otro supervisor debe autorizar»).
- `src/Operaciones/OtorgarAutorizacion.php` (`final`, implementa `OperacionDeCaja` y `VerificaPin`):
  - `public static function para(string $operacion, ?string $objetoId, ?int $monto, Authenticatable $solicitante, #[\SensitiveParameter] string $pin, ?Caja $caja = null, ?string $clave = null, ?string $motivo = null): self`.
    Si `$caja` es null: la del `TerminalActual` (Tarea 6) o la de la sesión abierta donde `$solicitante` es titular o
    habilitado; si no hay, `ReglaDePosIncumplida('No hay caja para autorizar')` (en `para`, sin fila). `$clave` null →
    `Str::ulid()`;
  - `nombre()` `'otorgar_autorizacion'`, `habilidad()` `'pos.autorizar'`, `rolMinimo()` Supervisor, los demás
    booleanos `false`, `objetoTipo()` `'autorizacion_de'`, `objetoId()` = `$objetoId`, `monto()` = `$monto`;
  - `usuarioDelPin($actor)` = `$actor` (el PIN es del autorizador, que es quien ejecuta); `terminalDelPin()` null;
    `validarAntesDelPin()` no hace nada;
  - `aplicar()`: `$operacion` ∉ `config('pos.autorizables')` → `ReglaDePosIncumplida('Esa operación no se autoriza')`;
    solicitante sin asignación vigente en la caja → `ReglaDePosIncumplida('El solicitante no opera en esta caja')`;
    solicitante = actor y `config('pos.autoautorizacion')` falso → `AutorizacionPropia` (cubre «el PIN del cajero
    activo nunca autoriza sus propias operaciones»); crea la `Autorizacion` (`expira_en = now() + pos.autorizacion_segundos`);
    si fue autoautorización, escribe además la fila `operacion = 'autoautorizacion'`; devuelve
    `Resultado(true, 'autorizacion', $id)`;
  - `ejemploValido($e)` = `para('retiro', null, 10000, solicitante: $e->titularA(), pin: '246810', caja: $e->caja('A'))`.
- `EjecutorDeOperaciones`, paso 5 y efecto (completa lo de la Tarea 3):
  - `VerificaPin`: `ServicioDePin::verificar($op->usuarioDelPin($actor), $op->pin(), <TerminalSesion del dueño del PIN en terminalDelPin() o null>, …)`;
    en el efecto, `registrarExito()` antes de `aplicar()`;
  - autorización: válida solo si existe en el tenant, `caja_id` = la de la op, `operacion` = `operacionAutorizable()`,
    `objeto_id` = `objetoId()` (null con null), `monto` = `monto()`, `solicitante_id` = actor, `usada_en` null y
    `expira_en` futura, y `autorizador_id` ≠ actor salvo `pos.autoautorizacion`. Se prevalida antes de la transacción y
    se revalida con `lockForUpdate` dentro; al consumir, `usada_en = now()` y la fila de la op lleva `autorizador_id`.
- `RegistroDeOperaciones::OPERACIONES`: agrega `OtorgarAutorizacion`.
- `EscenarioPos`: `crear()` fija los PIN con `ServicioDePin::fijar` (cajeroA `135790`, supervisorA `246810`,
  supervisor2A `975310`, adminA `112233`; `usuarioCon` `135790`) y los guarda en `private array $pines`
  (`array<int, string>`); `pinDe(User $u): string`;
  `autorizacion(string $operacion, ?string $objetoId, ?int $monto, User $solicitante, ?User $autorizador = null): string`
  (como `$autorizador ?? supervisorA`, ejecuta `OtorgarAutorizacion::para(…, pin: pinDe(autorizador), caja: cajaA)` y
  devuelve `objetoId`); `autorizacionAjena(OperacionDeCaja $op, User $autorizador): string` (para
  `operacionAutorizable()` con `monto() + 1`, o `1` si es null).

### Test de aceptación — `tests/Generador/Modulos/Pos/AutorizacionTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionInvalida;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionPropia;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionRequerida;
use Hefesto\Modulos\Pos\Excepciones\PinBloqueado;
use Hefesto\Modulos\Pos\Excepciones\PinIncorrecto;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Models\Pin;
use Hefesto\Modulos\Pos\Operaciones\OtorgarAutorizacion;
use Hefesto\Modulos\Pos\Seguridad\ServicioDePin;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Fixtures\OperacionDePrueba;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(function () {
    Arranque::prepararConBase();
    config(['pos.autorizables' => [...config('pos.autorizables'), 'prueba']]);
});

function otorgarPos(EscenarioPos $e, User $autorizador, string $pin, User $solicitante, string $operacion = 'retiro', ?int $monto = 10000): mixed
{
    return $e->como($autorizador, fn () => $e->ejecutar(
        OtorgarAutorizacion::para($operacion, null, $monto, solicitante: $solicitante, pin: $pin, caja: $e->cajaA)
    ));
}

it('el pin se guarda con argon2id, nunca en claro, y exige seis digitos', function () {
    $e = EscenarioPos::crear();
    $hash = Pin::query()->where('user_id', $e->supervisorA->getKey())->sole()->pin_hash;

    expect($hash)->toStartWith('$argon2id$')->not->toContain('246810');
    foreach (['12345', '1234567', 'abcdef', "123456\n", ' 123456'] as $malo) {
        expect(fn () => app(ServicioDePin::class)->fijar($e->cajeroA, $malo))
            ->toThrow(ReglaDePosIncumplida::class, 'El PIN debe tener 6 dígitos');
    }
});

it('un supervisor otorga una autorizacion de 120 segundos atada a operacion, objeto y monto', function () {
    $this->freezeSecond();
    $e = EscenarioPos::crear();

    $r = otorgarPos($e, $e->supervisorA, '246810', $e->cajeroA);

    $aut = Autorizacion::query()->findOrFail($r->objetoId);
    expect($aut->operacion)->toBe('retiro')
        ->and($aut->monto)->toBe(10000)
        ->and($aut->objeto_id)->toBeNull()
        ->and($aut->solicitante_id)->toBe($e->cajeroA->getKey())
        ->and($aut->autorizador_id)->toBe($e->supervisorA->getKey())
        ->and($aut->caja_id)->toBe($e->cajaA->getKey())
        ->and($aut->usada_en)->toBeNull()
        ->and($aut->expira_en->format('Y-m-d H:i:s'))->toBe(now()->addSeconds(120)->format('Y-m-d H:i:s'))
        ->and(Operacion::query()->where('operacion', 'otorgar_autorizacion')->sole()->actor_id)->toBe($e->supervisorA->getKey())
        ->and(Operacion::query()->where('operacion', 'pin_ok')->count())->toBe(1);
});

it('nadie se autoriza a si mismo: Otro supervisor debe autorizar', function () {
    $e = EscenarioPos::crear();

    expect(fn () => otorgarPos($e, $e->supervisorA, '246810', $e->supervisorA))
        ->toThrow(AutorizacionPropia::class, 'Otro supervisor debe autorizar');
    expect(new AutorizacionPropia)->toBeInstanceOf(ReglaDePosIncumplida::class)
        ->and(Autorizacion::query()->count())->toBe(0)
        ->and(Operacion::query()->orderByDesc('secuencia')->firstOrFail()->resultado)->toBe('rechazada');
});

it('un cajero no otorga autorizaciones y una operacion no autorizable se rechaza', function () {
    $e = EscenarioPos::crear();

    expect(fn () => otorgarPos($e, $e->cajeroA, '135790', $e->supervisorA))->toThrow(AuthorizationException::class);
    expect(fn () => otorgarPos($e, $e->supervisorA, '246810', $e->cajeroA, operacion: 'abrir_sesion'))
        ->toThrow(ReglaDePosIncumplida::class, 'Esa operación no se autoriza');
});

it('cinco pin errados bloquean quince minutos aunque despues sea el correcto', function () {
    $this->freezeSecond();
    $e = EscenarioPos::crear();

    foreach (range(1, 5) as $_) {
        expect(fn () => otorgarPos($e, $e->supervisorA, '000000', $e->cajeroA))->toThrow(PinIncorrecto::class, 'PIN incorrecto');
    }
    expect(fn () => otorgarPos($e, $e->supervisorA, '246810', $e->cajeroA))->toThrow(PinBloqueado::class);
    expect(Operacion::query()->where('operacion', 'pin_fallido')->count())->toBe(5)
        ->and(Operacion::query()->where('operacion', 'pin_bloqueado')->count())->toBe(1)
        ->and(Autorizacion::query()->count())->toBe(0);

    $this->travel(16)->minutes();
    expect(otorgarPos($e, $e->supervisorA, '246810', $e->cajeroA)->ok)->toBeTrue()
        ->and(Pin::query()->where('user_id', $e->supervisorA->getKey())->sole()->intentos)->toBe(0);
});

it('la operacion que requiere autorizacion la exige vigente, propia, de su monto y de un solo uso', function () {
    $this->freezeSecond();
    $e = EscenarioPos::crear();
    $op = fn (?string $aut) => (new OperacionDePrueba($e->cajaA->getKey(), (string) Str::ulid(), requiereAutorizacion: true, monto: 568))->conAutorizacion($aut);
    $ejecutar = fn (OperacionDePrueba $o) => $e->como($e->cajeroA, fn () => $e->ejecutar($o));

    expect(fn () => $ejecutar($op(null)))->toThrow(AutorizacionRequerida::class);
    $malas = [
        $e->autorizacion('retiro', null, 568, $e->cajeroA),
        $e->autorizacion('prueba', null, 900, $e->cajeroA),
        $e->autorizacion('prueba', null, 568, $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey())),
        (string) Str::ulid(),
    ];
    foreach ($malas as $mala) {
        expect(fn () => $ejecutar($op($mala)))->toThrow(AutorizacionInvalida::class);
    }
    expect(Operacion::query()->where('codigo_error', 'autorizacion_requerida')->count())->toBe(1)
        ->and(Operacion::query()->where('codigo_error', 'autorizacion_invalida')->count())->toBe(4);

    $buena = $e->autorizacion('prueba', null, 568, $e->cajeroA);
    $ejecutar($op($buena));
    expect(Operacion::query()->where('operacion', 'prueba')->where('resultado', 'ok')->sole()->autorizador_id)->toBe($e->supervisorA->getKey())
        ->and(Autorizacion::query()->findOrFail($buena)->usada_en)->not->toBeNull();
    expect(fn () => $ejecutar($op($buena)))->toThrow(AutorizacionInvalida::class);

    $vencida = $e->autorizacion('prueba', null, 568, $e->cajeroA);
    $this->travel(121)->seconds();
    expect(fn () => $ejecutar($op($vencida)))->toThrow(AutorizacionInvalida::class);
});

it('con pos.autoautorizacion el supervisor se autoriza y la bitacora lo marca', function () {
    config(['pos.autoautorizacion' => true]);
    $e = EscenarioPos::crear();

    expect(otorgarPos($e, $e->supervisorA, '246810', $e->supervisorA)->ok)->toBeTrue()
        ->and(Operacion::query()->where('operacion', 'autoautorizacion')->count())->toBe(1);
});

it('el pin no queda en la bitacora, en activity_log, en las autorizaciones ni en los logs', function () {
    $mensajes = [];
    Event::listen(MessageLogged::class, function (MessageLogged $m) use (&$mensajes) {
        $mensajes[] = $m->message.json_encode($m->context);
    });
    $e = EscenarioPos::crear();

    try {
        otorgarPos($e, $e->supervisorA, '864201', $e->cajeroA);
    } catch (PinIncorrecto) {
    }
    otorgarPos($e, $e->supervisorA, '246810', $e->cajeroA);

    $todo = Operacion::query()->get()->toJson()
        .Activity::query()->where('description', 'like', 'pos.%')->get()->toJson()
        .DB::table('pos_autorizaciones')->get()->toJson()
        .implode('', $mensajes);
    expect($todo)->not->toContain('864201')->not->toContain('246810')->not->toContain('$argon2id$');
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/AutorizacionTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/AutorizacionTest.php tests/Generador/Modulos/Pos/EjecutorTest.php'`
4. PHPStan: `bash $S/verificar.sh pos-1 4 '~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Commit: `feat(pos): PIN Argon2id con bloqueo y autorizaciones de uso único, 120 s, atadas a operación, objeto y monto`.

## Tarea 5 — `AbrirSesion`, `HabilitarCajero`, `RevocarCajero`, escenario completo, contrato en verde y aislamiento

**Archivos:**
- `src/Operaciones/AbrirSesion.php` (`final`): `para(Caja $caja, int $fondo, string $clave): self`; `nombre()`
  `'abrir_sesion'`; `habilidad()` `'caja.abrir'`; `rolMinimo()` Cajero; booleanos `false`; `cajaId()` = id del modelo;
  `sesionCajaId()` null; `objetoTipo()` `'sesion_caja'`; `monto()` = `$fondo`. `aplicar()`: `$fondo < 0` →
  `ReglaDePosIncumplida('Importe inválido')`; el actor ya es titular de otra sesión abierta del tenant (cualquier caja)
  → `ReglaDePosIncumplida('Ya tiene una caja abierta en otra caja')`; `app(\Hefesto\Modulos\Caja\Caja::class)->abrirSesion($cajaId, Dinero::clp($fondo), $clave)`,
  traduciendo `CajaYaAbierta` a `ReglaDePosIncumplida('Ya hay una caja abierta')`; devuelve
  `Resultado(true, 'sesion_caja', $sesion->getKey())`. `ejemploValido($e)` = `para($e->caja('B'), 20000, ulid)`.
- `src/Operaciones/HabilitarCajero.php` (`final`): `para(SesionCaja $sesion, Authenticatable $usuario, string $clave): self`;
  `nombre()` `'habilitar_cajero'`; `habilidad()` `'pos.vender'`; `rolMinimo()` Cajero; booleanos `false`;
  `cajaId()` = `$sesion->caja`; `sesionCajaId()` = id; objeto `('usuario', (string) id)`. `aplicar()`: actor que no es
  titular ni supervisor o superior → `AuthorizationException('Solo el titular o un supervisor habilita cajeros')`;
  usuario sin asignación vigente en la caja → `ReglaDePosIncumplida('El usuario no tiene asignación vigente en esta caja')`;
  crea o reactiva (`revocado_en = null`) la fila `CajeroHabilitado`. `ejemploValido($e)` = `para($e->sesionA(), $e->nuevoCajero('A'), ulid)`.
- `src/Operaciones/RevocarCajero.php` (`final`): igual firma; `nombre()` `'revocar_cajero'`; mismo permiso; pone
  `revocado_en = now()` y desactiva su `TerminalSesion` de esa sesión si existe (`activo = false`, `activo_clave = null`);
  si no estaba habilitado → `ReglaDePosIncumplida('El usuario no está habilitado en esta sesión')`.
  `ejemploValido($e)` = `para($e->sesionA(), $e->habilitadoEnTerminal(), ulid)`.
- `RegistroDeOperaciones::OPERACIONES`: agrega las tres.
- `EscenarioPos`: `crear()` abre la sesión de A **por el ejecutor** (`como(cajeroA, ejecutar(AbrirSesion::para(cajaA, 20000, ulid)))`);
  `sesionA(): SesionCaja`; `nuevoCajero(string $codigo)`; `habilitarEnTerminal(User $u): void` (por ahora solo
  `HabilitarCajero` como cajeroA; la Tarea 6 suma el ingreso MFA); `habilitadoEnTerminal()` (nuevo cajero de A +
  `habilitarEnTerminal`); `actorValido(OperacionDeCaja $op): User`: si implementa `VerificaPin` y `rolMinimo()` ≥
  Supervisor → `supervisorA`; si `sesionCajaId()` es la de A → `cajeroA` (titular); si no, `usuarioCon(rolMinimo(), cajaId())`.

### Test de aceptación — `tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\ReglaDePosIncumplida;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Operaciones\AbrirSesion;
use Hefesto\Modulos\Pos\Operaciones\HabilitarCajero;
use Hefesto\Modulos\Pos\Operaciones\RevocarCajero;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('la apertura con fondo 20000 deja al titular en una sesion de la caja del pos y una fila con monto', function () {
    $e = EscenarioPos::crear();
    $s = $e->sesionA();
    $fila = Operacion::query()->where('operacion', 'abrir_sesion')->where('resultado', 'ok')->sole();

    expect($s->caja)->toBe($e->cajaA->getKey())
        ->and($s->usuario_id)->toBe((string) $e->cajeroA->getKey())
        ->and($s->apertura->clp)->toBe(20000)
        ->and($s->cerrada_en)->toBeNull()
        ->and($fila->actor_id)->toBe($e->cajeroA->getKey())
        ->and($fila->monto)->toBe(20000)
        ->and($fila->objeto_id)->toBe($s->getKey());
});

it('segunda apertura en la misma caja: Ya hay una caja abierta', function () {
    $e = EscenarioPos::crear();
    $otro = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());

    expect(fn () => $e->como($otro, fn () => $e->ejecutar(AbrirSesion::para($e->cajaA, 0, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'Ya hay una caja abierta');
    expect(Operacion::query()->orderByDesc('secuencia')->firstOrFail()->only(['resultado', 'actor_id']))
        ->toBe(['resultado' => 'rechazada', 'actor_id' => $otro->getKey()]);
});

it('un usuario no abre dos cajas y el fondo no es negativo', function () {
    $e = EscenarioPos::crear();
    Asignacion::query()->create(['caja_id' => $e->cajaB->getKey(), 'user_id' => $e->cajeroA->getKey(), 'rol' => RolCaja::Cajero, 'vigente_desde' => now()->subDay(), 'otorgada_por' => $e->adminA->getKey()]);
    $cajeroB = $e->usuarioCon(RolCaja::Cajero, $e->cajaB->getKey());

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(AbrirSesion::para($e->cajaB, 0, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'Ya tiene una caja abierta en otra caja');
    expect(fn () => $e->como($cajeroB, fn () => $e->ejecutar(AbrirSesion::para($e->cajaB, -1, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'Importe inválido');
});

it('abrir con un usuario asignado solo a la caja B sobre la caja A da 403', function () {
    $e = EscenarioPos::crear();
    $soloB = $e->usuarioCon(RolCaja::Cajero, $e->cajaB->getKey());

    expect(fn () => $e->como($soloB, fn () => $e->ejecutar(AbrirSesion::para($e->cajaA, 0, (string) Str::ulid()))))
        ->toThrow(AuthorizationException::class);
});

it('el titular y un supervisor habilitan; un cajero habilitado no habilita a otro', function () {
    $e = EscenarioPos::crear();
    $b = $e->nuevoCajero('A');
    $c = $e->nuevoCajero('A');
    $d = $e->nuevoCajero('A');

    $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $b, (string) Str::ulid())));
    $e->como($e->supervisorA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $c, (string) Str::ulid())));

    expect(CajeroHabilitado::query()->where('sesion_caja_id', $e->sesionA()->getKey())->whereNull('revocado_en')->pluck('user_id')->sort()->values()->all())
        ->toBe(collect([$b->getKey(), $c->getKey()])->sort()->values()->all())
        ->and(Operacion::query()->where('operacion', 'habilitar_cajero')->where('resultado', 'ok')->count())->toBe(2);
    expect(fn () => $e->como($b, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $d, (string) Str::ulid()))))
        ->toThrow(AuthorizationException::class);
});

it('no se habilita a quien no tiene asignacion vigente en la caja', function () {
    $e = EscenarioPos::crear();
    $vencido = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey(), vencida: true);

    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $vencido, (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'El usuario no tiene asignación vigente en esta caja');
});

it('revocar deja revocado_en, se puede volver a habilitar y todo queda en la bitacora', function () {
    $e = EscenarioPos::crear();
    $b = $e->habilitadoEnTerminal();

    $e->como($e->cajeroA, fn () => $e->ejecutar(RevocarCajero::para($e->sesionA(), $b, (string) Str::ulid())));
    $fila = CajeroHabilitado::query()->where('user_id', $b->getKey())->sole();
    expect($fila->revocado_en)->not->toBeNull();

    $e->como($e->cajeroA, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $b, (string) Str::ulid())));
    expect(CajeroHabilitado::query()->where('user_id', $b->getKey())->sole()->revocado_en)->toBeNull()
        ->and(Operacion::query()->where('operacion', 'revocar_cajero')->count())->toBe(1);
    expect(fn () => $e->como($e->cajeroA, fn () => $e->ejecutar(RevocarCajero::para($e->sesionA(), $e->nuevoCajero('A'), (string) Str::ulid()))))
        ->toThrow(ReglaDePosIncumplida::class, 'El usuario no está habilitado en esta sesión');
});
```

### Test de aceptación — `tests/Generador/Modulos/Pos/PosAislamientoTest.php` (A.2 sin ventas)

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Comun\Tenancy\TenantNoResuelto;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Models\Asignacion;
use Hefesto\Modulos\Pos\Models\Autorizacion;
use Hefesto\Modulos\Pos\Models\Caja;
use Hefesto\Modulos\Pos\Models\CajeroHabilitado;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Operaciones\HabilitarCajero;
use Hefesto\Modulos\Pos\Seguridad\CadenaDeBitacora;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Database\Eloquent\ModelNotFoundException;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Comun\Arranque as Comun;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

it('una sesion de otro tenant da 404 y no deja filas en ninguno', function () {
    $t1 = EscenarioPos::crear('T1');
    $op = HabilitarCajero::para($t1->sesionA(), $t1->nuevoCajero('A'), (string) Str::ulid());
    $t2 = EscenarioPos::crear('T2');
    $total = DB::table('pos_operaciones')->count();

    expect(fn () => $t2->como($t2->supervisorA, fn () => $t2->ejecutar($op)))->toThrow(ModelNotFoundException::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total)
        ->and(DB::table('pos_cajeros_habilitados')->count())->toBe(0);
});

it('sin tenant resuelto las consultas dan cero filas y el ejecutor no escribe', function () {
    $e = EscenarioPos::crear();
    $op = HabilitarCajero::para($e->sesionA(), $e->nuevoCajero('A'), (string) Str::ulid());
    $total = DB::table('pos_operaciones')->count();
    Auth::guard('web')->setUser($e->cajeroA);
    Comun::conTenant(null);

    expect(Caja::query()->count())->toBe(0)
        ->and(Asignacion::query()->count())->toBe(0)
        ->and(Operacion::query()->count())->toBe(0)
        ->and(Autorizacion::query()->count())->toBe(0)
        ->and(CajeroHabilitado::query()->count())->toBe(0);
    expect(fn () => $e->ejecutar($op))->toThrow(TenantNoResuelto::class);
    expect(DB::table('pos_operaciones')->count())->toBe($total);
});

it('un objeto de otra caja del mismo tenant sin asignacion da 403 con la caja del objeto', function () {
    $e = EscenarioPos::crear();
    $supervisorB = $e->usuarioCon(RolCaja::Supervisor, $e->cajaB->getKey());

    expect(fn () => $e->como($supervisorB, fn () => $e->ejecutar(HabilitarCajero::para($e->sesionA(), $e->nuevoCajero('A'), (string) Str::ulid()))))
        ->toThrow(AuthorizationException::class);
    expect(Operacion::query()->orderByDesc('secuencia')->firstOrFail()->only(['resultado', 'caja_id', 'actor_id']))
        ->toBe(['resultado' => 'rechazada', 'caja_id' => $e->cajaA->getKey(), 'actor_id' => $supervisorB->getKey()]);
});

it('la cadena es por tenant: alterar T2 no rompe T1', function () {
    $t1 = EscenarioPos::crear('T1');
    $t2 = EscenarioPos::crear('T2');

    DB::table('pos_operaciones')->where('tenant_id', 'T2')->update(['monto' => 1]);

    expect(app(CadenaDeBitacora::class)->verificar('T1'))->toBeTrue()
        ->and(app(CadenaDeBitacora::class)->verificar('T2'))->toBeFalse()
        ->and(DB::table('pos_operaciones')->where('tenant_id', 'T1')->max('secuencia'))->toBe(DB::table('pos_operaciones')->where('tenant_id', 'T1')->count());
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php tests/Generador/Modulos/Pos/PosAislamientoTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/SesionYHabilitacionTest.php tests/Generador/Modulos/Pos/PosAislamientoTest.php'`
4. Contrato en verde: `bash $S/verificar.sh pos-1 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
   (`ActivarCajeroConPin` y `DesbloquearPin` aún no existen: el primer test del contrato sigue rojo en esta tarea y
   pasa en la Tarea 6. El resto del archivo debe estar verde; el constructor lo comprueba con
   `--filter="registro|transicion|sin usuario|rechaza|rol por debajo|requiereCajeroHabilitado|exige una|usuario valido|OperacionSinEjecutor|ruta|arch"`
   en un `verificar.sh pos-1 5` aparte.)
5. PHPStan: `bash $S/verificar.sh pos-1 5 '~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
6. Commit: `feat(pos): apertura de sesión por el ejecutor, cajeros habilitados con titular único y aislamiento por tenant y caja`.

## Tarea 6 — Mostrador compartido R-PIN: terminal, ingreso MFA, cajero activo, activación y desbloqueo

**Archivos:**
- `src/Mostrador/Mostrador.php`:
  - `registrarTerminal(Caja $caja, string $nombre, Authenticatable $registradoPor): array` (`array{terminal: Terminal, secreto: string}`):
    `secreto` = `rtrim(strtr(base64_encode(random_bytes(32)), '+/', '-_'), '=')`; guarda `token_hash = hash('sha256', $secreto)`;
    activity `pos.terminal_registrado` (sin secreto). La cookie `httpOnly` firmada la pone POS-9;
  - `revocarTerminal(Terminal $t): void` (`revocado_en = now()`, desactiva sus entradas);
  - `terminalPorSecreto(#[\SensitiveParameter] string $secreto): ?Terminal` (busca por `hash('sha256')`, compara con
    `hash_equals`, ignora revocados);
  - `registrarIngreso(Terminal $t, Authenticatable $u, \DateTimeInterface $loginMfaEn): TerminalSesion` (lo llamará el
    listener de login MFA de POS-9): exige sesión abierta en la caja del terminal
    (`ReglaDePosIncumplida('La caja del terminal no está abierta')`) y asignación vigente del usuario
    (`AuthorizationException`); crea o actualiza la fila única con `sesion_caja_id`, `login_mfa_en`,
    `reautenticado_en = $loginMfaEn`, `vence_en = $loginMfaEn + pos.reautenticacion_minutos`, `ultima_actividad_en = now()`;
    **solo** la deja `activo` si el terminal no tiene otra activa vigente;
  - `cajeroActivo(Terminal $t): ?Authenticatable`: la entrada `activo` del terminal, no revocado, con `vence_en` futuro,
    `sesion_caja_id` = la sesión abierta actual de la caja, `ultima_actividad_en` dentro de `pos.bloqueo_inactividad_s`,
    y el usuario titular o habilitado vigente; si algo falla, `null` (terminal bloqueado: pide PIN).
- `src/Mostrador/TerminalActual.php` (singleton): `fijar(?Terminal $t): void`, `terminal(): ?Terminal`. Lo fija el
  middleware de POS-9 desde la cookie; en POS-1 solo los tests.
- `ResolutorDeActor::actual()`: sin usuario web → null; con `TerminalActual` fijado → `Mostrador::cajeroActivo()` (null
  si revocado, vencido o inactivo); sin terminal → el usuario web. Tras un efecto ok en terminal, el ejecutor actualiza
  `ultima_actividad_en` de la entrada activa.
- `src/Operaciones/ActivarCajeroConPin.php` (`final`, `OperacionDeCaja` + `VerificaPin`):
  `para(Terminal $terminal, Authenticatable $usuario, #[\SensitiveParameter] string $pin, string $clave): self` (resuelve
  la sesión abierta de la caja del terminal o lanza `ReglaDePosIncumplida('La caja del terminal no está abierta')`);
  `nombre()` `'cambio_cajero'`; `habilidad()` `'pos.vender'`; `rolMinimo()` Cajero; `requiereCajeroHabilitado()` `true`;
  objeto `('usuario', (string) id)`; `usuarioDelPin()` = `$usuario`; `terminalDelPin()` = `$terminal`;
  `validarAntesDelPin()`: sin entrada vigente del usuario en ese terminal y en esa sesión (`vence_en` futuro), sin
  asignación vigente, o ni titular ni habilitado → `AuthorizationException('El usuario no puede activarse en este terminal')`;
  `aplicar()`: deja activa la entrada del usuario (`activo = true`, `activo_clave = terminal_id`, las demás
  `activo = false`/`null`) y `ultima_actividad_en = now()`. La sesión de caja **no** cambia.
  `ejemploValido($e)` = `para($e->terminalA(), $e->habilitadoEnTerminal(), '135790', ulid)`.
- `src/Operaciones/DesbloquearPin.php` (`final`): `para(Authenticatable $usuario, Terminal $terminal, string $clave): self`;
  `nombre()` `'pin_desbloqueado'`; `habilidad()` `'pos.autorizar'`; `rolMinimo()` Supervisor; booleanos `false`;
  objeto `('usuario', id)`; `aplicar()`: `ServicioDePin::desbloquear($usuario, <su TerminalSesion en ese terminal>)`
  (contadores del terminal y de `pos_pines` a cero). `ejemploValido($e)` = `para($e->habilitadoEnTerminal(), $e->terminalA(), ulid)`.
- `RegistroDeOperaciones::OPERACIONES`: agrega las dos (quedan las seis de POS-1).
- `PosServiceProvider::register()`: `singleton(TerminalActual::class)`, `singleton(Mostrador::class)`.
- `EscenarioPos`: `crear()` registra el terminal de A (`Mostrador::registrarTerminal(cajaA, 'Mostrador 1', adminA)`,
  guarda el secreto) y el ingreso de cajeroA (queda activo); `terminalA(): Terminal`; `secretoTerminalA(): string`;
  `habilitarEnTerminal()` suma `registrarIngreso(terminalA, $u, now())`; `enTerminal(\Closure $f): mixed` (fija
  `TerminalActual` con el terminal de A y lo limpia en `finally`).

### Test de aceptación — `tests/Generador/Modulos/Pos/MostradorCompartidoTest.php` (A.5 a nivel de dominio)

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Pos\Enums\RolCaja;
use Hefesto\Modulos\Pos\Excepciones\AutorizacionPropia;
use Hefesto\Modulos\Pos\Excepciones\PinBloqueado;
use Hefesto\Modulos\Pos\Excepciones\PinIncorrecto;
use Hefesto\Modulos\Pos\Models\Operacion;
use Hefesto\Modulos\Pos\Models\TerminalSesion;
use Hefesto\Modulos\Pos\Mostrador\Mostrador;
use Hefesto\Modulos\Pos\Operaciones\ActivarCajeroConPin;
use Hefesto\Modulos\Pos\Operaciones\DesbloquearPin;
use Hefesto\Modulos\Pos\Operaciones\OtorgarAutorizacion;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Auth\AuthenticationException;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Tests\Generador\Modulos\Pos\Arranque;
use Tests\Generador\Modulos\Pos\Fixtures\OperacionDePrueba;
use Tests\Generador\Modulos\Pos\Soporte\EscenarioPos;

beforeEach(fn () => Arranque::prepararConBase());

function activarPos(EscenarioPos $e, User $u, string $pin): mixed
{
    return $e->como($e->cajeroA, fn () => $e->ejecutar(ActivarCajeroConPin::para($e->terminalA(), $u, $pin, (string) Str::ulid())));
}

function activoEnTerminalA(EscenarioPos $e): ?int
{
    return TerminalSesion::query()->where('terminal_id', $e->terminalA()->getKey())->where('activo', true)->value('user_id');
}

it('cambio de cajero sin cerrar la sesion', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    expect(activoEnTerminalA($e))->toBe($e->cajeroA->getKey());

    activarPos($e, $b, '135790');

    expect($e->sesionA()->fresh()->cerrada_en)->toBeNull()
        ->and(activoEnTerminalA($e))->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'cambio_cajero')->where('resultado', 'ok')->exists())->toBeTrue()
        ->and(Operacion::query()->where('operacion', 'pin_ok')->exists())->toBeTrue();
});

it('en el terminal el actor es el cajero activo, no el dueno de la cookie de sesion', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    activarPos($e, $b, '135790');

    $r = $e->como($e->cajeroA, fn () => $e->enTerminal(fn () => $e->ejecutar(
        new OperacionDePrueba($e->cajaA->getKey(), (string) Str::ulid(), requiereHabilitado: true)
    )));

    expect($r->datos['actor_id'])->toBe($b->getKey())
        ->and(Operacion::query()->where('operacion', 'prueba')->sole()->actor_id)->toBe($b->getKey())
        ->and(Activity::query()->where('description', 'pos.prueba')->sole()->causer_id)->toBe($b->getKey());
});

it('solo el titular: un supervisor habilitado y activo recibe 403 en una operacion soloTitular', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Supervisor, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);
    activarPos($e, $b, '135790');

    expect(fn () => $e->como($e->cajeroA, fn () => $e->enTerminal(fn () => $e->ejecutar(
        new OperacionDePrueba($e->cajaA->getKey(), (string) Str::ulid(), soloTitular: true)
    ))))->toThrow(AuthorizationException::class);
});

it('cinco fallos bloquean en ese terminal y un supervisor desbloquea', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    foreach (range(1, 5) as $_) {
        expect(fn () => activarPos($e, $b, '000000'))->toThrow(PinIncorrecto::class);
    }
    expect(fn () => activarPos($e, $b, '135790'))->toThrow(PinBloqueado::class); // bloqueado aunque el PIN sea correcto
    expect(Operacion::query()->where('operacion', 'pin_bloqueado')->count())->toBe(1)
        ->and(activoEnTerminalA($e))->toBe($e->cajeroA->getKey());

    $e->como($e->supervisorA, fn () => $e->ejecutar(DesbloquearPin::para($b, $e->terminalA(), (string) Str::ulid())));
    activarPos($e, $b, '135790');
    expect(activoEnTerminalA($e))->toBe($b->getKey());
});

it('el pin nunca queda en logs ni en la bitacora', function () {
    $mensajes = [];
    Event::listen(MessageLogged::class, function (MessageLogged $m) use (&$mensajes) {
        $mensajes[] = $m->message.json_encode($m->context);
    });
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    try {
        activarPos($e, $b, '864201');
    } catch (PinIncorrecto) {
    }

    $bitacora = Operacion::query()->get()->toJson().Activity::query()->where('description', 'like', 'pos.%')->get()->toJson().implode('', $mensajes);
    expect($bitacora)->not->toContain('864201')->not->toContain('$argon2id$');
});

it('sin asignacion no se activa con pin', function () {
    $e = EscenarioPos::crear();
    $sin = $e->usuarioSinAsignacion();

    expect(fn () => activarPos($e, $sin, '135790'))->toThrow(AuthorizationException::class);
    expect(activoEnTerminalA($e))->toBe($e->cajeroA->getKey());
});

it('sin login mfa previo en el terminal no se activa con pin', function () {
    $e = EscenarioPos::crear();
    $c = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey()); // asignado, pero nunca entró en este terminal
    $e->como($e->cajeroA, fn () => $e->ejecutar(\Hefesto\Modulos\Pos\Operaciones\HabilitarCajero::para($e->sesionA(), $c, (string) Str::ulid())));

    expect(fn () => activarPos($e, $c, '135790'))->toThrow(AuthorizationException::class);
});

it('la entrada vence a la hora sin reautenticar', function () {
    $e = EscenarioPos::crear();
    $b = $e->usuarioCon(RolCaja::Cajero, $e->cajaA->getKey());
    $e->habilitarEnTerminal($b);

    $this->travel(61)->minutes();

    expect(fn () => activarPos($e, $b, '135790'))->toThrow(AuthorizationException::class);
});

it('el terminal se bloquea a los dos minutos sin uso y un terminal revocado no opera', function () {
    $e = EscenarioPos::crear();
    $op = fn () => new OperacionDePrueba($e->cajaA->getKey(), (string) Str::ulid(), requiereHabilitado: true);

    $this->travel(3)->minutes();
    expect(fn () => $e->como($e->cajeroA, fn () => $e->enTerminal(fn () => $e->ejecutar($op()))))
        ->toThrow(AuthenticationException::class);

    activarPos($e, $e->cajeroA, '135790'); // reactiva con PIN tras la inactividad
    expect($e->como($e->cajeroA, fn () => $e->enTerminal(fn () => $e->ejecutar($op())))->ok)->toBeTrue();

    app(Mostrador::class)->revocarTerminal($e->terminalA());
    expect(fn () => $e->como($e->cajeroA, fn () => $e->enTerminal(fn () => $e->ejecutar($op()))))
        ->toThrow(AuthenticationException::class);
});

it('el pin del cajero activo no autoriza sus propias operaciones', function () {
    $e = EscenarioPos::crear();
    $sup = $e->supervisorA;
    $e->habilitarEnTerminal($sup);
    activarPos($e, $sup, '246810');

    expect(fn () => $e->como($e->cajeroA, fn () => $e->enTerminal(fn () => $e->ejecutar(
        OtorgarAutorizacion::para('descuento', null, 900, solicitante: $sup, pin: '246810', caja: $e->cajaA)
    ))))->toThrow(AutorizacionPropia::class);
});

it('el terminal se reconoce por su secreto y nunca guarda el secreto en claro', function () {
    $e = EscenarioPos::crear();
    $m = app(Mostrador::class);

    expect($m->terminalPorSecreto($e->secretoTerminalA())?->getKey())->toBe($e->terminalA()->getKey())
        ->and($m->terminalPorSecreto('otro-secreto'))->toBeNull()
        ->and($e->terminalA()->fresh()->getRawOriginal('token_hash'))->toBe(hash('sha256', $e->secretoTerminalA()));
});
```

### Pasos

1. Rojo: `bash $S/verificar.sh pos-1 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/MostradorCompartidoTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh pos-1 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/MostradorCompartidoTest.php'`
4. Contrato completo en verde: `bash $S/verificar.sh pos-1 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos/OperacionesDeCajaContratoTest.php'`
5. PHPStan: `bash $S/verificar.sh pos-1 6 '~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
6. Commit: `feat(pos): mostrador compartido con cajero activo validado por el servidor, PIN por terminal y desbloqueo`.

**Criterios:** el contrato corre sus casos sobre las seis operaciones de POS-1; ninguna operación nueva queda fuera de
`RegistroDeOperaciones`.

## Verificación final

Cada una con `bash $S/verificar.sh pos-1 final '<comando>'`, en este orden y todas en verde:

1. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Pos`
2. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest tests/Generador/Modulos/Comun tests/Generador/Modulos/Caja`
3. `~/bin/carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
4. `./vendor/bin/pint --test presets/modulos/pos tests/Generador/Modulos/Pos`
5. `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura ./vendor/bin/pest --testsuite=Generador`
6. `~/bin/carga-segura red-team-fuzzer .`
7. `~/bin/carga-segura universal-pattern-detector --with-semgrep .`

Si el paso 5 falla en un test que ya fallaba en la base sin este cambio, se demuestra en un `git worktree` temporal
de la base y se anota con `verificar.sh`; no se arregla aquí. MariaDB, Postgres (trigger de `pos_operaciones`) y la
concurrencia real de `lockForUpdate` las ejercita el CI del PR.

## Fuera de alcance

- Rutas, controladores, middleware de cookie de terminal, Inertia y la versión HTTP de A.2, A.3 y A.5 (POS-2 ventas,
  POS-8 backoffice, POS-9 terminal). Con ellas: «toda ruta pos lleva auth, sesion.acotada, mfa y throttle» con
  aserción de no vacío, throttle de PIN por ruta, `423` de `PinBloqueado` y el tope de 8 h de sesión del POS.
- Reautenticación NIST a nivel de guard (D14): aquí solo la vigencia de 1 h de la entrada del terminal; el tope de
  sesión de 8 h y la reautenticación de la sesión web van con las rutas (POS-9). **Contradice D14** («se construye en
  POS-1»): queda señalado para el arquitecto titular.
- `RegistrarVenta`, `AnularVenta`, `RegistrarMovimientoManual`, `SolicitarCierre`, `CerrarSesion`, `CerrarConDiferencia`
  y las 12 transiciones (POS-2, POS-3, POS-4); `Venta`, `Espera` y demás modelos transaccionales.
- `EscenarioPos` con artículos, cliente y `venta()` (A.0): llegan con POS-2 (`articulos`, `documentos`, `clientes`).
- `EsquemaNormalizadoTest` de consultas constantes y respuesta del terminal (POS-02 con ventas), `IdentidadPosTest`
  del usuario técnico con login (POS-7 crea el usuario `importado`; POS-9 el login).
- `pos:verificar-bitacora` programado y retención/seudonimización de 6 años (D11): POS-10.
- La plantilla `TenantRole` de U2: aquí solo el enchufe `HabilidadesDeTenant`.
- Copia de los tests a `tests/Feature/Modulos/Pos/` (viajan al proyecto): cuando haya instalación del módulo.
- Cambios en `comun`, `caja`, `packages/`, `schemas/` o el repo `hefesto-pos`; `schemas/catalogo-modulos/v1.json`.

PLAN_LISTO
