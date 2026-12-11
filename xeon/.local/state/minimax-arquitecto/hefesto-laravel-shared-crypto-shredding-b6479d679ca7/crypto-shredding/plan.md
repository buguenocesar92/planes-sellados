# crypto-shredding: borrado criptográfico por tenant sobre EncryptedSeguro

> Carril aprobado por César el 6-dic (vía dev-8e). Sale como **0.5.0** de `hefesto-laravel-shared`, rama
> `feature/claude-crypto-shredding` (HEAD `c81c193`, la 0.4.0 del PR #21).
>
> **Los tests los escribe el constructor**, en rojo primero, a partir de los criterios numerados de cada tarea. El
> revisor comprueba que cada criterio tenga su test y que ese test falle si se quita la implementación.
>
> **Sellado:** `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar crypto-shredding`, más la crítica de Copilot
> cuenta 2 por `/home/cesar/Dev/reports/personal/herramientas/copilot2.sh`. Ni DeepSeek ni Copilot por el arnés.
> (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.)

## Zona sensible: sí (cifrado y datos personales)

Lo construye **Codex o sonnet, nunca MiniMax**, y lo revisa **otra casa** que la que construye (ni Codex si construyó
Codex, ni Copilot si Codex construyó: comparten proveedor GPT).

## Datos de cliente: no

Repo `hefesto-laravel-shared`. Los tests usan solo datos inventados (tenants `tenant-a`, `tenant-b`, textos aleatorios).
Ningún dato real, ninguna clave real.

Depende de: shared #21 (0.4.0) fusionado en develop. **Primer paso del constructor, antes de leer nada más:**
`git fetch origin` y, si `git merge-base --is-ancestor c81c193 origin/develop` sale distinto de 0, escribir `bloqueo.md`
con «shared #21 (0.4.0) no está en develop» y **PARAR**. Si sale 0: `git merge origin/develop` (merge, nunca rebase;
mensaje en español). Si el merge deja conflictos, `bloqueo.md` con los archivos en conflicto y PARAR.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

Todas las rutas de abajo son relativas a la raíz del repo
`/home/cesar/ai-worktrees/hefesto-laravel-shared-crypto-shredding`. Los comandos de verificación se corren desde ahí.

## Diagnóstico

Verificado contra el código de `c81c193` (antes del merge de develop; los números de línea pueden moverse unas líneas
tras el merge: el constructor busca por el nombre del símbolo).

- **El cast hoy.** `src/Casts/EncryptedSeguro.php`:
  - `get()` (`:51-77`) descifra con la facade `Crypt::decryptString($value)` (`:58`), es decir con la clave de la app
    (`APP_KEY` más `APP_PREVIOUS_KEYS`). Si lanza `DecryptException` (`:59`): en la columna tolerante avisa, emite
    `CifradoIlegible(tolerante: true)` y devuelve el crudo (`:63-72`); si no, emite `CifradoIlegible` y lanza
    `CifradoIlegibleException` (`:74-75`).
  - `set()` (`:137-144`) devuelve `Crypt::encryptString($value)`; `null` y `''` pasan sin cifrar (`:139-141`).
  - El constructor (`:33-46`) solo acepta la opción `tolerante` (`OPCION_TOLERANTE`, `:24`); cualquier otra lanza
    `InvalidArgumentException('Opción desconocida de EncryptedSeguro: "%s". La única es "%s".')`
    (`:36-42`). El test `tests/Casts/EncryptedSeguroTest.php:215-218` comprueba solo el prefijo
    `Opción desconocida de EncryptedSeguro: "x".`
  - `columnasDe()` (`:85-96`) y `esTolerante()` (`:99-108`, parte las opciones con `explode(',')`) ya aceptan varias
    opciones separadas por coma. `esLegible()` (`:115-132`) usa `Crypt`.
  - El payload actual es el del Encrypter de Laravel: base64 de un JSON `{iv, value, mac, tag}`. **No lleva `key_id` ni
    versión.** Un payload base64 nunca contiene `:`, así que un prefijo `hfs2:` no puede confundirse con un v1.
  - Eventos y excepción existentes: `src/Casts/CifradoIlegible.php` (evento) y
    `src/Casts/CifradoIlegibleException.php` (extiende `DecryptException`).
- **`CifradoCast`** (`src/Privacidad/CifradoCast.php:83-86` `cifrar()`, `:94-105` `descifrar()`) usa
  `Model::currentEncrypter()`, la misma clave única. Es el cast del texto libre del módulo de privacidad y **no** entra
  en este plan.
- **Una clave única por app impide borrar los datos de un solo tenant:** destruir `APP_KEY` destruye a todos.
- **`AuditarCifradoCommand`** (`src/Console/AuditarCifradoCommand.php`): firma `:21`
  (`--modelo=* --json`); lee con `getConnection()->table()->chunkById(500, …, $clave)` sin hidratar (`:72-96`);
  clasifica con `EncryptedSeguro::esLegible` y `CifradoCast::estaCifrado` (`:85-91`); el JSON es
  `{version:1, total_ilegibles, columnas[], avisos[]}` (`:114-119`) con las claves por columna en el orden
  `modelo, tabla, columna, tolerante, con_valor, ilegibles, texto_plano, cifrado_ajeno` (`:99-108`); sale 0 si
  `total === 0`, 1 si hay ilegibles, 2 (`self::INVALID`) por uso inválido (`:32`, `:42`, `:123`, `:147`, `:152`).
  `tests/Console/AuditarCifradoCommandTest.php` compara el JSON con `toBe([...])` **exacto** en dos tests
  (`:78-112` y `:179-189`): la Tarea 3 los actualiza.
- **Provider** (`src/HefestoSharedServiceProvider.php`):
  - `register()` (`:32-75`) fusiona configs con `mergeConfigFrom` (`:58-62`) y enlaza contratos con `$this->app->bind`
    (`RegistroDeEvidencia` → `BitacoraEnBaseDeDatos` en `:66-69`, `ResuelveTitularesVencidos` → `NingunTitularVencido`
    en `:71-74`);
  - `boot()` (`:77`) carga las migraciones con `loadMigrationsFrom(__DIR__.'/../database/migrations')` (`:91`), publica
    configs en `runningInConsole()` (`:93-113`) y registra los comandos en la lista de `:119-128`. (Líneas sobre
    `c81c193`; si la base cambia, el constructor las ubica por el símbolo.)
- **Bitácora.** `src/Privacidad/Contratos/RegistroDeEvidencia.php` (`registrar(string $evento, array $datos, ?Model
  $titular = null)`), implementada por `BitacoraEnBaseDeDatos::registrar()` (`src/Privacidad/BitacoraEnBaseDeDatos.php:13-28`),
  que escribe `EntradaBitacora::create([...'user_id' => Auth::id()...])`. `Bitacora::registrarConstancia(string
  $evento, array $datos)` (`src/Privacidad/Bitacora.php:750-760`) la llama y **pone `user_id` en null** de lo recién
  escrito; es el punto que ya usa `AplicarRetencion.php:278`. `Bitacora` se construye con
  `RegistroDeEvidencia` (`:236`), así que `app(Bitacora::class)` funciona. La tabla es `privacidad_bitacora`
  (`database/migrations/2026_08_13_000002_create_privacidad_bitacora_table.php:16-26`): `evento` es un `string` libre, sin
  lista cerrada. `Bitacora::desvincular()` usa como ref `Str::random(32)` (`Bitacora.php:279`), que no sirve acá porque
  tiene que ser **repetible** (ver Decisión 8). Los tests fijan `config('privacidad.sistema')` con `config([...])`.
- **Migraciones y convención de nombres.** `database/migrations/` usa `AAAA_MM_DD_NNNNNN_descripcion.php`, clase anónima
  `return new class extends Migration`, con `up()` y `down()`. Las más recientes: `2026_09_02_000001_cifrar_el_texto_libre_del_modulo.php`
  y `2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora.php`. Las nuevas son
  `2026_12_10_000001_create_cifrado_claves_table.php` y `2026_12_10_000002_create_cifrado_tenants_table.php`. `tests/TestCase.php` (`defineEnvironment`, `:75-111`) usa
  `AES-256-CBC` como cifrado de la app en los tests y SQLite en memoria; con `HEFESTO_MARIADB_HOST` o
  `HEFESTO_PGSQL_HOST` cambia de motor. `tests/Pest.php:18-21` define `intento(Closure)`, que envuelve en savepoint lo
  que se espera rechazado (PostgreSQL aborta la transacción entera ante un error SQL).
- **No hay tenants en los paquetes.** El único sistema multi-tenant es `hefesto-portal`:
  `/home/cesar/Dev/personal/hefesto-portal/app/Registry/TenantContext.php:18-44` (clase `TenantContext`; el uuid se
  normaliza a minúsculas en `:36`, y se construye solo desde la membresía, `:12-17`);
  `app/Http/Middleware/ResolverTenantContext.php` y el scope `AcotadoAlTenant` (lo usan
  `app/Models/OutboundCommand.php`, `AssistantQuery.php` y `TenantMembership.php`). `hefesto-scaffold` no tiene
  multitenancy (`/home/cesar/Dev/personal/hefesto-scaffold/config/filament-shield.php:28`: `'tenant_model' => null`).
- **Consumidores con copia local del cast** (no usan el del paquete):
  `/home/cesar/Dev/personal/hefesto-portal/app/Casts/EncryptedSeguro.php` (58 líneas; `get()` en `:34-47` devuelve el
  valor **crudo** si falla el descifrado, `:42-44`; `set()` en `:50-57`). Lo usan `RegistrationDraft`, `OutboundCommand`,
  `Prospect`, `AssistantQuery`, `TenantMembership` y `LogoGeneration` en `app/Models/`. `recordatorios`
  (`WaitlistSignup`) tiene otra copia; **la cita del borrador a `WaitlistSignup` no se verificó** (el archivo no está
  en `/home/cesar/Dev` a profundidad 4): no se cita en el código ni en la documentación. Migrar esas apps al cast del
  paquete es un carril por app, fuera de este plan.
- **El portal resuelve tenant por `tenant_uuid`** (`OutboundCommand.php:26` `@property string|null $tenant_uuid`). El
  `ResolutorDeTenant` de ese carril leerá ese atributo; acá solo se documenta.

## Decisión

### Decisiones de César (6-dic, vía dev-8e), ya incorporadas

- **D1.** Leer un dato destruido lanza `DatoDestruido` por omisión. Con `TOLERANTE` devuelve `null` y emite el evento
  `DatoDestruidoLeido`.
- **D2.** Respaldos: se retienen 30 días. El borrado criptográfico de un tenant se declara **completo a los 30 días** de
  `destruida_en`. `auditar --json` informa, por clave destruida, `completo_en` = `destruida_en` + N días, con N leído de
  `config('hefesto.cifrado.retencion_respaldos_dias')` (por omisión 30), y el `estado` `pendiente_respaldos` o
  `completo`. Va escrito en `docs/privacidad/modulo.md`, en la EIPD y en el CHANGELOG. **`completo` solo dice que venció
  el plazo configurado; no prueba que los respaldos se hayan eliminado** (crítica de otra casa del 9-dic). Los docs y la
  EIPD lo dicen con la frase literal «completo significa que venció el plazo de retención configurado, no que se
  comprobó la eliminación de los respaldos». La EIPD agrega en su apartado de aplicabilidad un campo (e): **evidencia de
  la política efectiva de retención de respaldos** (dónde se configura, quién la verifica y con qué registro). El
  paquete no puede verificar respaldos ajenos: eso lo aporta el responsable.
- **D3.** Sin KMS externo, **pero se deja la interfaz** `AlmacenDeClaves`, con una sola implementación de producción (la
  tabla). El almacén en memoria es solo de tests. No se implementa ningún adaptador de KMS.

### 1. Formato del payload

`hfs2:<key_id>:<payload>`, sin espacios, en una sola línea.

- `hfs2` es la `alg_version` 2: **AES-256-GCM** del Encrypter de Laravel con la DEK (la clave de datos) del tenant.
  Siempre `aes-256-gcm` con una DEK de 32 bytes, **sea cual sea** el `app.cipher` de la app (los tests corren con
  `AES-256-CBC`; la DEK no depende de eso).
- `<key_id>` es un ULID en minúsculas, 26 caracteres: `strtolower((string) Illuminate\Support\Str::ulid())`. El `(string)` de un ULID sale en mayúsculas (Crockford); sin `strtolower` no cumple la regex. Es el mismo patrón de `HasUlids::newUniqueId()` de Laravel.
- `<payload>` es `(new Encrypter($dek, 'aes-256-gcm'))->encryptString($claro)`: base64, sin `:`.
- El único reconocedor del formato es `CifradoPorTenant::partes(string $crudo): ?array{keyId: string, payload: string}`
  con la regex **exacta** `/\Ahfs2:([0-9a-hjkmnp-tv-z]{26}):([A-Za-z0-9+\/]+={0,2})\z/D`; devuelve `null` si no calza (el
  alfabeto Crockford excluye `i`, `l`, `o`, `u`). `CifradoPorTenant::esV2(mixed $crudo): bool` es
  `is_string($crudo) && str_starts_with($crudo, 'hfs2:')`. Un valor que empieza con `hfs2:` pero no calza la regex es
  **ilegible** (no v1).
- Un valor **sin** prefijo `hfs2:` es `alg_version` 1: el formato actual, con la clave de la app. Se sigue leyendo, y
  `hefesto:cifrado:recifrar` lo migra.

### 2. Tablas `cifrado_claves` y `cifrado_tenants`

Migración `database/migrations/2026_12_10_000001_create_cifrado_claves_table.php`, clase anónima, `up()` y
`down()` (`Schema::dropIfExists('cifrado_claves')`):

| Columna | Tipo | Notas |
|---|---|---|
| `key_id` | `string(26)`, **primary** | ULID minúsculas |
| `tenant` | `string(191)`, **not null** | identificador opaco del tenant, tal cual lo devuelve el resolutor |
| `tenant_activo` | `string(191)`, **nullable**, **unique** | igual a `tenant` mientras la clave está `activa`; `NULL` en `retirada` y `destruida`. Es el candado de «una sola clave activa por tenant» sin índices parciales (MariaDB no los tiene; los NULL no chocan entre sí en los tres motores) |
| `material` | `text`, **nullable** | la DEK envuelta con la KEK (Decisión 4); `NULL` al destruirse |
| `alg_version` | `unsignedTinyInteger`, not null, default 2 | |
| `estado` | `string(16)`, not null, default `activa` | `activa`, `retirada` o `destruida` |
| `creada_en` | `dateTime`, not null | UTC (ver abajo) |
| `destruida_en` | `dateTime`, nullable | UTC |

Índices (nombres fijos): `cifrado_claves_tenant_index` sobre `tenant`; `cifrado_claves_tenant_estado_index` sobre
`(tenant, estado)`; `cifrado_claves_tenant_activo_unique` sobre `tenant_activo`; la primaria sobre `key_id`. Sin
`timestamps()` ni `softDeletes()` ni claves foráneas.

- **Colación.** Los identificadores de tenant distinguen mayúsculas (`Acme` ≠ `acme`): una colación `_ci` destruiría las
  claves de otro tenant. En MariaDB y MySQL (`in_array(Schema::getConnection()->getDriverName(), ['mariadb','mysql'])`)
  `tenant` y `tenant_activo` llevan `->collation('utf8mb4_bin')`; en SQLite y PostgreSQL no se toca (ya distinguen).
  Los tenants con espacios en los extremos se rechazan (Decisión 3), porque `utf8mb4_bin` es PAD SPACE.
- **Fechas.** `creada_en` y `destruida_en` se guardan **siempre en UTC** como `now()->utc()->format('Y-m-d H:i:s')` y se
  leen con `CarbonImmutable::parse($valor, 'UTC')`. Son `dateTime` y no `timestamp` a propósito: el `timestamp` de MariaDB
  convierte según la zona de la sesión.
- El `tenant` en claro queda en la fila destruida: es el marcador que impide reutilizar el tenant (regla 6). Debe ser un
  identificador opaco (uuid, id), nunca un nombre ni un dato personal. Va a la EIPD.

**Tabla `cifrado_tenants`** (serializa por tenant la creación, la rotación y la destrucción de claves; cierra la carrera
entre crear o rotar y destruir). Migración `database/migrations/2026_12_10_000002_create_cifrado_tenants_table.php`,
clase anónima, `up()` y `down()` (`Schema::dropIfExists('cifrado_tenants')`; no toca `cifrado_claves`):

| Columna | Tipo | Notas |
|---|---|---|
| `tenant` | `string(191)`, **primary** | el mismo identificador opaco de `cifrado_claves.tenant`. En MariaDB y MySQL lleva `->collation('utf8mb4_bin')` (misma condición de driver que en `cifrado_claves`); en SQLite y PostgreSQL no se toca |
| `destruido_en` | `dateTime`, nullable | UTC. No nulo = el tenant fue destruido: es terminal (R3) |
| `created_at`, `updated_at` | `dateTime`, nullable | UTC (`now()->utc()->format('Y-m-d H:i:s')`); `dateTime` y no `timestamp` por la misma razón de zona horaria |

Sin claves foráneas. La fila nace con `destruido_en` nulo la primera vez que alguien crea, rota o destruye claves de ese
tenant.

**Regla normativa de serialización por tenant.** Crear la clave activa (`claveActiva` cuando no existe), `rotar` y
`destruir` hacen, dentro de **una misma** `DB::transaction($cb, 3)` (Laravel reintenta ante un deadlock):
1. `insertOrIgnore` de la fila del tenant en `cifrado_tenants`;
2. `select` de esa fila con `lockForUpdate()`;
3. la operación.
Todo eso vive en el método protegido `AlmacenEnBaseDeDatos::bloquearTenant(string $tenant): object`, que devuelve la fila
bloqueada. Si `destruido_en` no es nulo, crear o rotar lanzan `DatoDestruido::alCrearClave()` y no escriben en
`cifrado_claves`; `destruir` no se detiene por eso (destruye lo que quede sin destruir). **Leer no toma el candado**
(`clave`, `clavesDe`, `tenantDestruido`, `clavesDestruidas`): le basta el estado `destruida` de la clave. `claveActiva`
tiene un camino rápido: lee la activa **sin candado** (`filaActiva`) y, si existe, la devuelve (un tenant destruido no
tiene activa, porque `destruir` anula `tenant_activo`); solo si no existe entra a la transacción con candado y **vuelve a
leer** `filaActiva` antes de crear, porque otro proceso pudo ganar.
<!-- DUDA: la instrucción dice que «obtener o crear la clave activa» hace insertOrIgnore + lockForUpdate + operación en una transacción. Se interpreta que el camino rápido de lectura (activa ya existente) no toma el candado, en línea con «leer no toma el candado»; solo crear lo toma. Si el arquitecto quiere el candado también al devolver una activa existente, se quita el camino rápido y el criterio T1.23 (parte «la lectura no lo toma») cambia. -->

**Regla normativa de concurrencia por motor** (como en la bitácora: no se exige `BEGIN IMMEDIATE`, ni un mutex
persistente, ni un test con dos conexiones reales para SQLite):
- En SQLite, `lockForUpdate()` no tiene efecto, pero el motor serializa los escritores: si dos conexiones leen y la segunda
  intenta escribir, recibe `SQLITE_BUSY`; no bifurca.
- **El índice único `tenant_activo` de `cifrado_claves` es la última barrera** contra dos activas del mismo tenant en los
  tres motores, incluso si el candado fallara (Tarea 1, criterio 8).
- La garantía en SQLite es «falla, no bifurca». SQLite es el motor de desarrollo y de tests, no de producción: el candado
  `FOR UPDATE` es el mecanismo de MariaDB y PostgreSQL.
- No se agrega un test con dos conexiones: es frágil y bloquea la suite. Las carreras se prueban intercalando operaciones
  con `DB::listen` (Tarea 2, criterio 28).

### 3. Contratos (`src/Cifrado/`, namespace `Hefesto\Shared\Cifrado`)

```php
interface ResolutorDeTenant
{
    /** El tenant del modelo, o null si no se puede resolver (en una columna por_tenant, escribir lanza TenantNoResuelto). */
    public function tenantDe(\Illuminate\Database\Eloquent\Model $modelo): ?string;
}

interface AlmacenDeClaves
{
    /** La clave activa del tenant; la crea si el tenant no tiene ninguna. @throws \Hefesto\Shared\Casts\DatoDestruido si el tenant está destruido */
    public function claveActiva(string $tenant): ClaveDeTenant;

    /** Cualquier clave por su key_id (activa, retirada o destruida), o null si no existe. */
    public function clave(string $keyId): ?ClaveDeTenant;

    /** Todas las claves del tenant, la más nueva primero (creada_en desc, key_id desc). @return list<ClaveDeTenant> */
    public function clavesDe(string $tenant): array;

    /** La activa pasa a retirada y nace una nueva activa. @throws \DomainException si no tiene clave activa; @throws \Hefesto\Shared\Casts\DatoDestruido si el tenant está destruido */
    public function rotar(string $tenant): ClaveDeTenant;

    /** Destruye TODAS las claves del tenant que no lo estén. Devuelve cuántas destruyó (0 si ya estaban). */
    public function destruir(string $tenant): int;

    /** true si el tenant tiene al menos una clave `destruida`. */
    public function tenantDestruido(string $tenant): bool;

    /** Todas las claves destruidas, la más reciente primero. @return list<ClaveDeTenant> */
    public function clavesDestruidas(): array;
}
```

- Cada tarea agrega a la interfaz solo lo que sus tests ejercitan: la Tarea 1 declara `claveActiva`, `clave` y
  `clavesDe`; la Tarea 2, `destruir`, `tenantDestruido` y `clavesDestruidas`; la Tarea 3, `rotar`. Las dos
  implementaciones (tabla y memoria) las siguen. La serialización por tenant (`insertOrIgnore` + `lockForUpdate`, Decisión
  2) entra con `claveActiva` en la Tarea 1; la comprobación de `destruido_en` y su escritura, con `destruir` en la Tarea 2;
  `rotar` las trae completas en la Tarea 3.
- **Validación de tenant** (`Cifrado\Tenant::validar(mixed $tenant): string`, clase `final` con método estático): debe ser
  `string`, UTF-8 válido, de 1 a 191 caracteres (`mb_strlen`), igual a su `trim()` y sin caracteres de control
  (`/\p{C}/u`). Si no, `InvalidArgumentException('Tenant inválido.')` (el mensaje **no** incluye el valor). La llaman el
  servicio `CifradoPorTenant` y **todos** los métodos de `AlmacenEnBaseDeDatos` que reciben un tenant (defensa doble).
- `Cifrado\ClaveDeTenant` (`final`): propiedades públicas `readonly` `string $keyId`, `string $tenant`, `string $estado`,
  `int $algVersion`, `CarbonImmutable $creadaEn`, `?CarbonImmutable $destruidaEn`; constantes `ACTIVA`, `RETIRADA`,
  `DESTRUIDA`. **La DEK no es una propiedad de instancia:** no hay `private readonly ?string $dek` ni parámetro
  promovido `dek`. Se guarda en un `private static \WeakMap` de la clase (inicializado de forma perezosa, porque un
  `new` no vale como valor por omisión de una propiedad), con el objeto `ClaveDeTenant` como llave; se libera cuando el
  objeto se destruye. `dek(): string` la lee de ahí y lanza `LogicException('Clave destruida.')` si no hay DEK (clave
  destruida, `null`). Así `var_export`, `(array) $clave`, `print_r`, `var_dump` y `json_encode` no la ven. **Nunca** se
  filtra: se mantiene `__debugInfo()` (devuelve las demás propiedades y `'dek' => '[oculta]'`) y `__serialize()` lanza
  `LogicException`; sin `JsonSerializable`. Ningún servicio, singleton o no, la guarda en una propiedad: se pide al
  almacén en cada operación y se descarta (regla 7).
- `Cifrado\ResolutorSinTenant` (`final`): devuelve siempre `null`. Es el binding por omisión, así que declarar
  `por_tenant` sin enlazar otro resolutor falla en la primera escritura (`TenantNoResuelto`, Decisión 6).
- `Cifrado\AlmacenEnBaseDeDatos` (no `final`, para que un test lo extienda): la implementación por omisión, sobre
  `DB::table('cifrado_claves')` de la conexión por omisión. **Sin caché ni memorización** de claves ni de DEK
  (regla 7) y sin propiedades estáticas. Expone el método protegido `bloquearTenant(string $tenant): object` (Decisión 2).
- `Cifrado\CifradoPorTenant` (`final`, se resuelve con `app(CifradoPorTenant::class)`; recibe `ResolutorDeTenant` y
  `AlmacenDeClaves` por constructor): la lógica del formato, usada por el cast, `recifrar` y `auditar`. Métodos:
  `cifrar(Model $modelo, string $atributo, string $claro): string`,
  `descifrar(Model $modelo, string $atributo, string $crudo): string`, `partes`, `esV2` y, en la Tarea 3,
  `reescribir(Model $modelo, string $atributo, string $crudo): array{resultado: string, valor: ?string}`.

### 4. Registro en el provider y binding por omisión

En `HefestoSharedServiceProvider`:

- `register()`: `$this->mergeConfigFrom(__DIR__.'/../config/cifrado.php', 'hefesto.cifrado');`,
  `$this->app->bind(ResolutorDeTenant::class, ResolutorSinTenant::class);` y
  `$this->app->bind(AlmacenDeClaves::class, AlmacenEnBaseDeDatos::class);`. `bind` y no `singleton`: sin estado
  compartido entre llamadas. Tampoco `scoped`: ni `AlmacenDeClaves` ni `CifradoPorTenant` conservan una `ClaveDeTenant` entre
  operaciones (R7; Tarea 1, criterio 24).
- `boot()`: en el bloque `runningInConsole()` un `publishes` de `config/cifrado.php` → `config_path('cifrado.php')` con
  el tag `cifrado-config`; los comandos nuevos se agregan a la lista de `$this->commands([...])`.
- `config/cifrado.php` (nuevo): `return ['retencion_respaldos_dias' => (int) env('HEFESTO_CIFRADO_RETENCION_RESPALDOS_DIAS', 30)];`
  con un comentario que explique D2. La clave completa es `hefesto.cifrado.retencion_respaldos_dias`. Un adoptante sustituye
  el resolutor con `$this->app->bind(ResolutorDeTenant::class, MiResolutor::class)` en su propio provider, y el almacén
  igual. Sin un resolutor enlazado, una columna `por_tenant` falla al escribir (`TenantNoResuelto`).

### 5. Envoltura de la DEK con la KEK

La **KEK es la clave de la app** (`Crypt`). Al crear una clave:
`$dek = Encrypter::generateKey('aes-256-gcm')` (32 bytes) y
`material = Crypt::encryptString(base64_encode($dek))`. Al leerla:
`base64_decode(Crypt::decryptString($material), true)`; si el resultado no es `string` de **exactamente 32 bytes**, o si
`Crypt` lanza `DecryptException`, la clave es ilegible (regla 4). Se usa `Crypt` y no `CifradoCast` para que
`APP_PREVIOUS_KEYS` funcione igual que con los datos v1. **Límite declarado:** al rotar `APP_KEY`, las filas de
`cifrado_claves` siguen envueltas con la clave anterior hasta que se reenvuelvan; mientras tanto la clave anterior tiene
que seguir en `APP_PREVIOUS_KEYS`, o todos los datos v2 quedan ilegibles. Reenvolver el `material` es otro carril (ver
Fuera de alcance).
(Decisión del arquitecto, revisable por César: reenvolver el `material` no entra en 0.5.0. Hasta que exista ese carril, `UPGRADING.md` y `modulo.md` exigen conservar la clave anterior en `APP_PREVIOUS_KEYS` mientras existan claves de `cifrado_claves` envueltas con ella.)

### 6. Reglas normativas del cast y del servicio

El cast se activa por columna: `EncryptedSeguro::POR_TENANT` (`self::class.':por_tenant'`) y
`EncryptedSeguro::POR_TENANT_TOLERANTE` (`self::class.':por_tenant,tolerante'`). El constructor acepta las opciones
`tolerante` y `por_tenant`, en cualquier orden, sin repetir; cualquier otra lanza `InvalidArgumentException` cuyo mensaje
empieza **exactamente** con `Opción desconocida de EncryptedSeguro: "%s".` (lo que sigue lista las dos opciones).
Constantes nuevas: `OPCION_POR_TENANT = 'por_tenant'`. Métodos estáticos nuevos: `esPorTenant(Model $modelo, string
$columna): bool` y `columnasPorTenantDe(Model $modelo): list<string>`.

**Escritura** (`set`, solo si la columna es `por_tenant`; `null` y `''` pasan sin cifrar, como hoy):
1. Se pide el tenant al resolutor. Si devuelve `null`: se lanza `Casts\TenantNoResuelto`, **no se escribe nada** y
   **no se crea ninguna clave**. Ya no se cifra en v1 sin tenant, y **no hay opt-out en 0.5.0**: un modelo sin tenant
   no declara `por_tenant` y usa el `EncryptedSeguro` normal. Si devuelve un `string`:
   `$tenant = Tenant::validar(...)` (R6).
2. Si `AlmacenDeClaves::tenantDestruido($tenant)`: `DatoDestruido::alEscribir(...)` (regla 6).
3. Si no: `'hfs2:'.$clave->keyId.':'.(new Encrypter($clave->dek(), 'aes-256-gcm'))->encryptString($claro)` con
   `$clave = AlmacenDeClaves::claveActiva($tenant)`. Si `claveActiva` lanza `DatoDestruido` (el tenant se destruyó entre
   la comprobación del paso 2 y la creación: Decisión 2), el cast lo traduce a `DatoDestruido::alEscribir(...)` con el
   modelo, el atributo y la clave primaria. La clave no se guarda en ningún lado: se usa y se descarta (R7).
Una columna **no** `por_tenant` escribe siempre v1. `TenantNoResuelto` es solo de la escritura: leer un v1
existente sigue funcionando.

**Lectura** (`get`), en este orden. Todo lo que no sea un caso explícito de abajo falla cerrado:
1. `null` o `''`: se devuelve tal cual.
2. Si el valor **no** es `esV2`: camino v1 de hoy (`Crypt::decryptString`), sin cambios, en columnas `por_tenant` o no.
3. Valor `esV2` en una columna **no** `por_tenant`: ilegible (`CifradoIlegible` + `CifradoIlegibleException`; con
   `TOLERANTE`, el crudo con aviso, como hoy). **No se consulta el almacén.**
4. Valor `esV2` en columna `por_tenant`: `partes()`; `null` → ilegible.
5. `AlmacenDeClaves::clave($keyId)`; `null` → ilegible.
6. **Tenant cruzado:** `$esperado = resolutor->tenantDe($modelo)`. Si `$esperado === null` o
   `$esperado !== $clave->tenant` (comparación estricta, sin normalizar mayúsculas) → `TenantCruzadoException`.
   **Va antes** de mirar si la clave está destruida (para no revelar a un tercero que un tenant fue destruido).
   `TOLERANTE` **no** lo enmascara: lanza siempre.
7. Clave `destruida` → `DatoDestruido::alLeer(...)`. El cast emite `DatoDestruidoLeido` y: sin tolerancia, relanza; con
   `TOLERANTE`, devuelve `null` (nunca el crudo).
8. Se obtiene la DEK (Decisión 5) y se descifra el payload con `aes-256-gcm`. Cualquier `DecryptException` (DEK
   ilegible, payload manipulado, MAC inválido) → ilegible, igual que hoy.

**Reglas fijas:**
- **R1.** Un `key_id` de otro tenant distinto al del modelo lanza la excepción de tenant cruzado (IDOR por copiar
  ciphertext entre filas). Un valor v1 **no** tiene esa protección (no lleva tenant): `recifrar` existe para migrarlo.
- **R2.** `DatoDestruido` y `TenantCruzadoException` **no** extienden `DecryptException`: ningún `catch
  (DecryptException)` de un llamador (ni el modo tolerante) los enmascara.
- **R3.** Un tenant destruido es terminal: no se escribe más ni se crea otra clave con ese identificador (`claveActiva`
  y `rotar` lanzan `DatoDestruido`, también cuando la destrucción ocurre entre la lectura y la creación: Decisión 2). Reutilizar un identificador de tenant destruido exige un identificador nuevo.
- **R4.** Ningún mensaje de excepción, log, evento ni bitácora contiene el valor en claro, la DEK, el `material` ni el
  identificador del tenant. Pueden llevar `modelo`, `atributo`, la clave primaria del modelo (como `CifradoIlegible`
  hoy) y el `key_id`. Excepción: la salida estándar de `destruir-tenant`, que es para el operador, lleva el tenant en la
  línea `DESTRUIDO` y ningún material de clave (Decisión 8). La `referencia` de la destrucción la escribe el
  operador, pero `destruir-tenant` solo la acepta en formato ASCII opaco y la rechaza si es igual al tenant o lo contiene
  (Decisión 8); la documentación pide además que no sea un dato personal.
- **R5.** Quien destruye un tenant **no destruye los valores v1**: siguen legibles con la clave de la app. Antes de
  destruir hay que dejar en 0 los v1 de ese tenant con `hefesto:cifrado:recifrar --tenant=`; `destruir-tenant` lo
  advierte siempre y `recifrar` informa `sin_proteger` (Tarea 3).
- **R6.** Si el resolutor devuelve un valor que `Tenant::validar` rechaza, se lanza `InvalidArgumentException` (no se
  cae a v1). Si devuelve `null`, se lanza `TenantNoResuelto` (tampoco se cae a v1).
- **R7.** No se memoriza nada: ni la DEK ni la fila de la clave sobreviven a la llamada. Una caché dejaría legible un
  dato después de destruido en un worker de larga vida. El costo (una consulta y un descifrado de la KEK por lectura de
  un valor v2) se declara en la documentación. `ClaveDeTenant` no se cachea ni se guarda en propiedades de servicios
  singleton ni estáticas (la única estática es el `WeakMap` privado de `ClaveDeTenant`, que guarda la DEK con el objeto como llave y la libera con él): cada operación de cifrado o descifrado la pide al almacén y la descarta. **La garantía es solo
  sobre datos en reposo:** un proceso que ya tenía la clave en memoria (una operación en curso, un volcado de memoria,
  código del adoptante que la conservó) puede descifrar hasta reiniciarse. `destruir-tenant` imprime la instrucción de
  reiniciar los procesos de larga vida (Octane, Horizon, colas) y la documentación la repite.
- **R8.** Atributos asignados antes que el tenant: el cast resuelve el tenant **al asignar**. Si el resolutor lo saca
  del propio modelo, `new Ficha(['dato' => 'x', 'tenant' => 'a'])` asigna el `dato` antes de que exista el tenant: el
  resolutor devuelve `null` y se lanza `TenantNoResuelto` (ya no queda un v1). Nunca se escribe una fila. Si el tenant
  ya estaba destruido, el orden correcto (`['tenant' => 'a', 'dato' => 'x']`) lanza `DatoDestruido`. La documentación
  sigue diciendo que se asigna primero el tenant.

### 7. Excepciones y evento nuevos (`src/Casts/`)

- `Casts\DatoDestruido` (`final`, extiende `RuntimeException`). Propiedades públicas `readonly` `?string $modelo`,
  `?string $atributo`, `int|string|null $clave`, `?string $keyId`. Constructores estáticos `alLeer(string $modelo,
  string $atributo, int|string|null $clave, string $keyId): self`, `alEscribir(string $modelo, string $atributo,
  int|string|null $clave): self` y `alCrearClave(): self` (lo lanza el almacén al crear o rotar claves de un tenant
  destruido; `modelo`, `atributo`, `clave` y `keyId` nulos). Mensajes (literales, con `sprintf`): lectura `Dato destruido por borrado criptográfico:
  %s::$%s (clave %s, key_id %s).`; escritura `No se puede escribir %s::$%s (clave %s): el tenant fue destruido.` La clave
  `null` se muestra como `sin clave`, como en `CifradoIlegibleException`. Mensaje de `alCrearClave`, literal: `El tenant
  fue destruido: no se crean ni rotan claves.`
  <!-- DUDA: la instrucción pide que crear o rotar sobre un tenant destruido lancen `DatoDestruido`, pero el plan decía `DomainException` (R3, interfaz, T2.17, T2.19, T3.2) y `DatoDestruido` solo tenía constructores con modelo y atributo. Se resuelve con `DatoDestruido::alCrearClave()` (propiedades `?string`) y se reemplaza `DomainException` por `DatoDestruido` solo en el caso «tenant destruido»; `DomainException` queda para «rotar sin clave activa». Si el arquitecto prefiere otra clase, cambia R3, la interfaz y esos criterios. -->
- `Casts\TenantCruzadoException` (`final`, extiende `RuntimeException`). Propiedades `modelo`, `atributo`, `clave`,
  `keyId`. Mensaje literal: `La clave %s de %s::$%s (clave %s) no pertenece al tenant del modelo.`
  (`key_id`, `modelo`, `atributo`, clave primaria).
- `Casts\TenantNoResuelto` (`final`, extiende `RuntimeException`). Se lanza al escribir en una columna `por_tenant`
  cuando el resolutor devuelve `null`. Sin propiedades. Mensaje **fijo**, sin valores: `No se pudo resolver el tenant
  para una columna por_tenant.` No extiende `DecryptException` (R2). Lo traduce a ese mensaje y nada más: no incluye
  modelo, atributo, clave ni valor.
- `Casts\DatoDestruidoLeido` (`final`, evento): `modelo`, `atributo`, `clave`, `keyId`. Sin el valor. Se emite en cada
  lectura de un dato destruido, con o sin tolerancia.

### 8. Destruir, y el evento `cifrado.tenant_destruido`

`AlmacenEnBaseDeDatos::destruir(string $tenant): int` ejecuta **todo dentro de `DB::transaction`**, con la serialización
por tenant de la Decisión 2 (`$ahora` se calcula **una sola vez** por llamada, en UTC):
1. `bloquearTenant($tenant)`: `insertOrIgnore` de la fila en `cifrado_tenants` y su `select … lockForUpdate()`.
2. Selecciona con `lockForUpdate()` las filas del tenant en `cifrado_claves` con `estado <> 'destruida'`.
3. Por **cada** fila, dos `UPDATE` en este orden: (a) `material` = `base64_encode(random_bytes(max(64, strlen($material))))`
   (bytes aleatorios; mismo tipo `text`); (b) `material = NULL`, `estado = 'destruida'`, `tenant_activo = NULL`,
   `destruida_en = $ahora`. Ambos acotados por `key_id`.
4. Si destruyó al menos una fila: `UPDATE cifrado_tenants SET destruido_en = $ahora, updated_at = $ahora WHERE tenant = ?
   AND destruido_en IS NULL` (el primer instante manda). Con 0 filas no toca `destruido_en`.
5. Devuelve el número de filas destruidas. La fila de la clave **no se borra**: el `key_id`, el `tenant` y `destruida_en`
   quedan como rastro.
Honestidad técnica (va a la EIPD): el segundo `UPDATE` es el que importa; sobrescribir antes es una buena práctica que no
garantiza el borrado físico (undo/WAL/binlog pueden conservar versiones anteriores). Lo que protege esas copias es que
el `material` siempre estuvo envuelto con la KEK, y que los respaldos vencen (D2).

Comando `hefesto:cifrado:destruir-tenant {tenant} {--confirmar} {--referencia=}` (`src/Console/DestruirTenantCommand.php`):
- **`--referencia=` es obligatoria:** el contrato, ticket u orden que respalda la destrucción. Es un identificador
  **opaco en ASCII**, sin espacios ni texto libre: debe calzar `/^[A-Za-z0-9][A-Za-z0-9._:\/-]{0,63}$/`. Además se
  rechaza si, comparando sin mayúsculas (`mb_strtolower`), es **igual** al tenant, **contiene** el tenant cuando este
  tiene 4 caracteres o más, o **tiene un segmento igual al tenant** para cualquier largo: se parte la referencia por
  `/[._:\/-]/` y se rechaza si algún segmento es igual al tenant. Así `TKT-abc-1` se rechaza para el tenant `abc`. El
  límite que queda, «un tenant de menos de 4 caracteres pegado a otro texto, como `TKTabc1`, no se detecta», se declara
  en la documentación con esas palabras. Si falta o es inválida, el comando sale **2** sin tocar nada, con un mensaje que nombra
  `--referencia` y **no incluye ni el valor ni el tenant**.
- **Códigos de salida:** **0** destruido, o el tenant ya estaba destruido (mensaje `El tenant ya estaba destruido.`);
  **1** no se destruyó nada porque el tenant no tiene claves (`El tenant no tiene claves.`) o porque el operador no
  confirmó en producción; **2** uso inválido (tenant que `Tenant::validar` rechaza, `--referencia` ausente o inválida, o
  falta `--confirmar`; el mensaje de esto último contiene `--confirmar`).
- Orden: validar tenant → validar `--referencia` → **siempre** imprimir (`warn`) `Verificar que no hay retenciones legales
  vigentes sobre los datos de este tenant.` → exigir `--confirmar` → si `clavesDe($tenant) === []` salir 1 → si todas están
  destruidas salir 0 → **siempre** imprimir la advertencia literal `Solo se destruyen los datos cifrados con el formato
  hfs2; los valores v1 siguen legibles con la clave de la app. Correr antes hefesto:cifrado:recifrar --tenant=<tenant>.`
  (con `warn`) → si `$this->laravel->environment('production')`, pedir `$this->ask('Escribe de nuevo el tenant para
  confirmar la destrucción irreversible')` y comparar con `hash_equals($tenant, (string) $respuesta)`; si no coincide (o
  no hay respuesta, por ejemplo con `--no-interaction`), salir 1 sin tocar nada → destruir. El aviso de retenciones sale
  **antes** de cualquier pregunta de confirmación.
- **La evidencia tiene que compartir la transacción** (crítica de otra casa del 9-dic). Antes de pedir confirmación y
  de tocar nada, el comando comprueba dos cosas: que `app(RegistroDeEvidencia::class)` sea una instancia de
  `BitacoraEnBaseDeDatos` (el binding del paquete, que escribe con `EntradaBitacora` por Eloquent), y que la conexión de
  `EntradaBitacora` (`(new EntradaBitacora)->getConnectionName() ?? config('database.default')`) sea la misma que usa el
  almacén para `cifrado_claves`. Si alguna falla, sale **2** sin destruir, con el mensaje fijo `La bitácora no comparte la
  transacción de la destrucción; no se destruyó nada.`. Así la destrucción nunca queda sin evidencia, ni la evidencia sin
  destrucción. Un adoptante que sustituyó el contrato tiene que destruir con el binding del paquete.
- **Evento de bitácora**, dentro de la **misma** transacción de `destruir` (si escribirlo falla, la destrucción vuelve
  atrás): el comando abre `DB::transaction(function () { $n = $almacen->destruir($tenant); if ($n > 0)
  app(Bitacora::class)->registrarConstancia('cifrado.tenant_destruido', [...]); })`. `datos` tiene **exactamente** las
  claves `ref`, `referencia` (el texto de `--referencia`), `claves_destruidas` (int) y `retencion_respaldos_dias` (int,
  de la config). **Nada de tenant en claro ni `key_id`.** `registrarConstancia` deja `user_id` en `NULL` y sin titular.
  Con `n == 0` no se escribe evento.
- **Salida de una destrucción exitosa** (`n > 0`; con «ya estaba destruido» no se imprime nada de esto), en este orden:
  1. La línea `DESTRUIDO <tenant> <key_ids> <fecha ISO>`: un solo espacio entre campos; `<key_ids>` son los `key_id` de
     las claves que quedaron `destruida` con el `destruida_en` más reciente (todas las de esta ejecución comparten
     instante), ordenados ascendente y unidos con `,` sin espacios; `<fecha ISO>` es ese `destruida_en` como
     `Y-m-d\TH:i:s\Z` (UTC). **No contiene ningún material de clave** (ni DEK, ni `material`, ni sus codificaciones).
  2. Un `warn` que pide guardar esa línea **fuera de la base** (el ticket o el registro de operaciones), porque sirve para
     repetir la destrucción después de restaurar un respaldo.
  3. Un `warn` con el procedimiento posterior a una restauración: «después de restaurar cualquier respaldo, volver a
     correr `hefesto:cifrado:destruir-tenant` para cada línea DESTRUIDO registrada desde la fecha del respaldo».
  4. Un `warn` que dice que hay que **reiniciar los procesos de larga vida** (Octane, Horizon, colas): un proceso que ya
     tenía la clave en memoria puede descifrar hasta reiniciarse (R7).
- **No se integra con `Supresiones::aplicar()`.** La supresión del módulo de privacidad es **por titular** (flujo ARCOP);
  esto es **por tenant**. La destrucción por tenant no reemplaza el flujo ARCOP de supresión por titular, y antes de
  destruir el responsable verifica que no hay obligaciones legales de conservación (por eso el aviso de retenciones y la
  `--referencia`). Ningún código de `Supresiones` llama a este comando ni a `AlmacenDeClaves::destruir`.
- **`ref`** = `Hefesto\Shared\Cifrado\RefDeTenant::de(string $tenant): string` (`final`, estático):
  `hash_hmac('sha256', 'hefesto.cifrado.tenant.v1:'.$tenant, $clave)` con `$clave` = los **bytes crudos** de
  `config('app.key')` (se quita el prefijo `base64:` y se decodifica con `base64_decode($x, true)`; si `app.key` está
  vacío o no decodifica, `RuntimeException('APP_KEY no configurada.')`). Resultado: 64 caracteres hex en minúsculas. Es
  repetible (el mismo tenant da el mismo `ref`, útil para correlacionar con `auditar`) y no reversible sin la clave de la
  app. Rotar `APP_KEY` cambia el `ref` de futuras destrucciones: se declara.

### 9. Recifrar y auditar

`hefesto:cifrado:recifrar {--modelo=*} {--tenant=} {--lote=500} {--json}` (`src/Console/RecifrarCifradoCommand.php`):
- Solo las columnas **`por_tenant`** (`EncryptedSeguro::columnasPorTenantDe`). Lee con
  `$modelo->getConnection()->table($tabla)->orderBy…chunkById($lote, …, $clave)` (select `*`), y construye para cada fila
  `Model::withoutEvents(fn () => $modelo->newFromBuilder((array) $fila))` **solo para que el resolutor lea sus
  atributos**; nunca lee un atributo con cast (no dispara `CifradoIlegible` ni `DatoDestruidoLeido`).
- Por cada valor no vacío llama a `CifradoPorTenant::reescribir()` y cuenta por columna el `resultado`:
  `recifrados`, `sin_cambio`, `destruidos`, `sin_tenant`, `sin_proteger`, `ilegibles`, `cruzados`, `concurrentes`.
  Reglas de `reescribir`: tenant `null` → `sin_tenant`; v1 legible con tenant destruido → `sin_proteger`; v1 legible →
  cifrar con la clave activa (`recifrados`); v2 con clave de otro tenant → `cruzados`; v2 destruida → `destruidos`; v2 con
  clave `activa` y legible → `sin_cambio`; v2 con clave `retirada` y legible → `recifrados`; todo lo ilegible →
  `ilegibles`. Las excepciones las traduce `reescribir` a ese `resultado`: **no** salen del servicio.
- Escritura con **compare-and-swap**: `UPDATE tabla SET col = ? WHERE pk = ? AND <col igual byte a byte a ?>` con el valor
  crudo leído; si afecta 0 filas, `concurrentes`. La comparación es **byte a byte, sin depender de la colación de la
  columna** del adoptante: en MariaDB/MySQL `CAST(col AS BINARY) = CAST(? AS BINARY)`, en SQLite `col = ? COLLATE BINARY` y en
  PostgreSQL `col COLLATE "C" = ?` (colación determinista: igualdad byte a byte). Una colación `_ci` o con PAD SPACE daría por igual un valor que difiere
  en mayúsculas o espacios finales y el comando pisaría una escritura concurrente. Sin hidratar ni guardar el modelo.
- `--tenant=X` procesa solo las filas cuyo tenant resuelto es `X`; con `--tenant` inválido sale 2.
- **Códigos:** 0 si `ilegibles + cruzados + concurrentes + sin_proteger + sin_tenant === 0`; 1 si no (un v1 sin tenant
  resoluble no se puede proteger, así que cuenta como problema); 2 por uso inválido (sin
  `--modelo`, una clase que no es modelo instanciable, un modelo **sin** columnas `por_tenant`, `--lote` < 1 o no
  entero). Con `--json`: un solo documento `{version:1, total_problemas, columnas:[{modelo, tabla, columna, recifrados,
  sin_cambio, destruidos, sin_tenant, sin_proteger, ilegibles, cruzados, concurrentes}], avisos:[]}`; en uso inválido no
  imprime JSON.
- Es idempotente: una segunda corrida deja los valores **byte a byte** iguales.

`hefesto:cifrado:auditar` (cambios sobre `AuditarCifradoCommand`):
- Por columna agrega `por_tenant` (bool), `v1` (int: valores legibles en formato v1), `v2` (mapa `key_id → cantidad` de
  valores v2 legibles) y `destruidos` (mapa `key_id → cantidad`). Un v2 con clave destruida **no** es ilegible y no suma
  a `total_ilegibles` ni cambia el código de salida. Un v2 en una columna no `por_tenant`, con `key_id` desconocido,
  con la DEK ilegible o con el payload manipulado **sí** es ilegible y cuenta en `cifrado_ajeno`. La auditoría **no**
  comprueba el tenant cruzado (no hidrata modelos): lo hace `recifrar` (`cruzados`).
- Documento: `{version:1, total_ilegibles, columnas:[…], claves_destruidas:[…], avisos:[…]}` (`claves_destruidas` va
  **entre** `columnas` y `avisos`). El orden de las claves de cada columna es **fijo**:
  `modelo, tabla, columna, tolerante, por_tenant, con_valor, v1, v2, ilegibles, texto_plano, cifrado_ajeno, destruidos`.
  `claves_destruidas` es una lista de `{key_id, destruida_en, completo_en, estado}` con las fechas en
  `Y-m-d\TH:i:s\Z` (UTC), tomada de `AlmacenDeClaves::clavesDestruidas()` (todas, sin tenant en claro).
  `completo_en` = `destruida_en` + N días (N = `hefesto.cifrado.retencion_respaldos_dias`); `estado` = `completo` si
  `now() >= completo_en` (incluida la igualdad) y `pendiente_respaldos` si no. Los mapas vacíos salen `[]` en JSON.
- N tiene que ser un entero ≥ 1: si no (`0`, negativo, no numérico), `auditar` sale **2** con un mensaje que nombra
  `hefesto.cifrado.retencion_respaldos_dias`, sin documento JSON (fallar cerrado: no declarar «completo» con un plazo
  inválido).
- Texto: la línea por columna existente **no cambia**; **se agrega** una línea `  v1: %d, v2: %d, destruidos: %d` solo si
  la columna es `por_tenant` o tiene `v2`/`destruidos` > 0; y, al final, una línea por clave destruida
  `clave destruida %s: %s (completo el %s)`. Los códigos de salida 0/1/2 no cambian.

### 10. Motores y reglas de los tests

- Los tests corren en SQLite en local y en MariaDB y PostgreSQL en CI (`.github/workflows/ci.yml`). Nada de lo que
  prueban se puede saltar en un motor: **no hay `skip` declarados en este plan (cuenta: 0)**. Lo que depende del motor va
  dentro del mismo test, bajo un `if (in_array(DB::getDriverName(), ['mariadb', 'mysql'], true))`, no como `skip`.
- Cualquier escritura que se espera rechazada por el motor va envuelta con `intento(fn () => ...)` de `tests/Pest.php`.
- Las funciones auxiliares de los archivos de test van con prefijo `cs` (`csFicha()`, `csTablas()`…) porque Pest las
  declara globales: dos archivos que definan la misma función rompen toda la suite.
- Fixtures compartidos (los crea la Tarea 1, namespace `Hefesto\Shared\Tests\Cifrado\Fixtures`, en `tests/Cifrado/Fixtures/`):
  - `ResolutorPorColumna implements ResolutorDeTenant`: devuelve `$modelo->getAttributes()['tenant'] ?? null` como string
    o `null`. Nunca lee atributos con cast.
  - `AlmacenEnMemoria implements AlmacenDeClaves`: guarda las claves en un `array`, genera la DEK con
    `Encrypter::generateKey('aes-256-gcm')`, el `key_id` con `strtolower((string) Str::ulid())`, y cuenta sus llamadas en una
    propiedad pública `int $llamadas`. Respeta las mismas reglas (una activa por tenant, `DatoDestruido::alCrearClave()` si el tenant
    está destruido, `DomainException` si `rotar` no tiene activa…). Se amplía en cada tarea con los métodos que la interfaz gane.
- Toda invocación de `hefesto:cifrado:destruir-tenant` en los tests lleva `'--referencia' => 'TICKET-1234'`, salvo los
  criterios que prueban su ausencia o su validación (Tarea 2, criterio 22).
- En los tests, las fichas se crean **asignando `tenant` antes que `dato`** (R8): con el orden inverso el resolutor
  `ResolutorPorColumna` devuelve `null` y el cast lanza `TenantNoResuelto`. Solo los criterios que prueban R8 usan el
  orden inverso a propósito.
- Tabla de prueba de los tests del cast: `fichas_por_tenant` (`id`, `tenant` string nullable, `dato` text nullable, `nota`
  text nullable), creada en `beforeEach` con `Schema::dropIfExists` + `Schema::create`, y un modelo anónimo con
  `$timestamps = false`, `$guarded = []` y `$casts = ['dato' => EncryptedSeguro::POR_TENANT, 'nota' =>
  EncryptedSeguro::POR_TENANT_TOLERANTE]`. En cada test: `app()->bind(ResolutorDeTenant::class,
  ResolutorPorColumna::class)` y `config(['privacidad.sistema' => 'pruebas'])`.

## Patrones de diseño (Refactoring Guru)

- **Strategy** (https://refactoring.guru/es/design-patterns/strategy) para `AlmacenDeClaves`.
  - Regla de conveniencia: hay variantes reales del mismo algoritmo, que se eligen en tiempo de ejecución. Las variantes
    son la tabla (producción), el almacén en memoria (tests) y un KMS externo futuro (Vault u otro).
  - Decisión de César (D3): se mantiene la interfaz sin adaptador KMS. Hoy la justifican **dos implementaciones reales**
    (tabla y memoria), que comparten una suite de contrato (Tarea 1, criterio 2), y deja abierto un KMS futuro sin
    refactorizar el cast.
- No se agrega ningún otro patrón. `CifradoPorTenant` es un servicio con un solo caso de uso por método; no se extrae
  una jerarquía.

## Paso previo: dependencias

El worktree no trae `vendor/`, y sin él fallan todos los `vendor/bin/pest|phpstan|pint`. Después del merge de develop
(arriba) y antes de la Tarea 1:
`bash $S/verificar.sh crypto-shredding 0 '~/bin/carga-segura cs-deps -- composer install --no-progress --prefer-dist'`.
Si da 401 o 404, el constructor anota en `bloqueo.md` el paquete y el error y **para**; ante cualquier otro fallo, escribe
`bloqueo.md` con la salida y **para**.

## Tarea 1: formato v2, almacén de claves y cast por tenant

**Archivos nuevos:** `database/migrations/2026_12_10_000001_create_cifrado_claves_table.php`,
`database/migrations/2026_12_10_000002_create_cifrado_tenants_table.php`, `config/cifrado.php`,
`src/Cifrado/{ResolutorDeTenant,AlmacenDeClaves,ClaveDeTenant,AlmacenEnBaseDeDatos,ResolutorSinTenant,CifradoPorTenant,Tenant}.php`, `src/Casts/TenantNoResuelto.php`,
`tests/Cifrado/Fixtures/{ResolutorPorColumna,AlmacenEnMemoria}.php`, `tests/Cifrado/AlmacenDeClavesTest.php`,
`tests/Cifrado/EncryptedSeguroPorTenantTest.php`.
**Archivos editados:** `src/Casts/EncryptedSeguro.php` (opción `por_tenant`, constantes, `columnasPorTenantDe`,
`esPorTenant`, lectura/escritura v2 sin los pasos 6 y 7 de la regla de lectura, que son de la Tarea 2),
`src/HefestoSharedServiceProvider.php` (config y bindings de la Decisión 4).

Alcance de la Tarea 1 en la lectura: pasos 1 a 5 y 8 de la Decisión 6 (formato, ilegibles, activa/retirada). Los pasos
6 (tenant cruzado) y 7 (destruida) los agrega la Tarea 2 con su test en rojo antes.

**Criterios** (cada uno con su test, escrito en rojo antes del código):

`tests/Cifrado/AlmacenDeClavesTest.php`:
1. **Esquema.** La tabla `cifrado_claves` existe con **exactamente** las columnas `key_id, tenant, tenant_activo,
   material, alg_version, estado, creada_en, destruida_en` (`Schema::getColumnListing`, comparado como conjunto);
   `tenant` es no nulo y `tenant_activo`, `material` y `destruida_en` son nulos permitidos (`Schema::getColumns`,
   campo `nullable`). Los índices (`Schema::getIndexes`) incluyen: uno primario con `['key_id']`; uno único con
   `['tenant_activo']`; uno no único con `['tenant']`; uno no único con `['tenant', 'estado']` (se comparan las
   columnas, no los nombres, que en MariaDB y PostgreSQL cambian la primaria). Falla si falta el índice único (dos activas
   por tenant) o si `material` fuera `NOT NULL` (la destrucción no podría anularlo).
2. **Suite de contrato, con un dataset `['base de datos', 'memoria']`** (la implementación `AlmacenEnBaseDeDatos` y la
   `AlmacenEnMemoria`): `claveActiva('tenant-a')` devuelve una `ClaveDeTenant` con `estado === 'activa'`, `tenant ===
   'tenant-a'`, `algVersion === 2`, `keyId` que calza `/^[0-9a-hjkmnp-tv-z]{26}$/` y `strlen($clave->dek()) === 32`;
   una **segunda** llamada devuelve el **mismo** `keyId` (una implementación que crea una clave por llamada falla);
   `claveActiva('tenant-b')` devuelve otro `keyId`; `clave($keyId)` devuelve una clave con el mismo `keyId`, `tenant` y
   `dek()`; `clave('0123456789abcdefghjkmnpqrs')` y `clave('basura')` devuelven `null` (sin lanzar); `clavesDe('tenant-a')`
   tiene 1 elemento y `clavesDe('no-existe')` es `[]`.
3. **Mayúsculas y minúsculas son tenants distintos**, en los tres motores (un `utf8mb4_unicode_ci` los fusionaría):
   `claveActiva('Acme')` y `claveActiva('acme')` devuelven `keyId` distintos y `clavesDe('acme')` tiene 1 elemento. Dentro
   del mismo test, bajo `if (in_array(DB::getDriverName(), ['mariadb', 'mysql'], true))`, además
   `information_schema.COLUMNS.COLLATION_NAME` es `utf8mb4_bin` para `tenant` y para `tenant_activo` de `cifrado_claves`,
   filtrando por `TABLE_SCHEMA = DATABASE()`.
4. **Validación de tenant** (dataset: `''`, `' a'`, `'a '`, `"a\n"`, 192 caracteres, `"\xC3("` (UTF-8 inválido)):
   `claveActiva($x)` y `clavesDe($x)` de **ambas** implementaciones lanzan `InvalidArgumentException` con mensaje `Tenant
   inválido.` que **no** contiene el valor probado, y no insertan fila. 191 caracteres (`str_repeat('ñ', 191)`) **pasa**
   (se mide con `mb_strlen`). Falla si la validación es solo `!== ''`.
5. **Material envuelto, no en claro** (solo `AlmacenEnBaseDeDatos`): tras `claveActiva('tenant-a')`, la fila cruda
   (`DB::table('cifrado_claves')->first()`) tiene `material` que **no** es la DEK, **no** es `base64_encode($dek)` y no
   contiene ninguna de las dos; `base64_decode(Crypt::decryptString($fila->material), true) === $clave->dek()`; un
   `new Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC')` con otra clave **no** puede descifrarlo
   (`DecryptException`); `estado = 'activa'`, `tenant_activo = 'tenant-a'`, `alg_version = 2`, `destruida_en` nulo y
   `creada_en` igual al instante congelado con `travelTo('2026-12-10 12:00:00')` (`'2026-12-10 12:00:00'`). Falla si se
   guarda la DEK en claro o con otra envoltura.
6. **La DEK no se filtra desde `ClaveDeTenant`:** con una clave activa, `print_r($clave, true)`,
   `ob_start(); var_dump($clave)`, `json_encode($clave)`, `var_export($clave, true)` y `print_r((array) $clave, true)`
   **no** contienen la DEK cruda, ni `bin2hex($dek)`, ni `base64_encode($dek)`; `serialize($clave)` lanza
   `LogicException`; `$clave->dek()` devuelve los 32 bytes. Además, `(new
   ReflectionClass(ClaveDeTenant::class))->getProperties()` no tiene **ninguna propiedad no estática** cuyo nombre
   contenga `'dek'` (la DEK vive en el `WeakMap` estático privado). Falla si la DEK es una propiedad de instancia
   (pública, privada o promovida) o si `__debugInfo` la incluye.
7. **Una sola activa por tenant, a nivel del motor:** un `DB::table('cifrado_claves')->insert()` directo de una segunda
   fila con el mismo `tenant_activo`, envuelto en `intento(...)`, lanza `Illuminate\Database\UniqueConstraintViolationException`
   (o `QueryException`) en los tres motores; en cambio dos filas con `tenant_activo` NULL (retiradas) **sí** se pueden
   insertar. Falla si el índice único no existe o no admite NULL repetidos.
8. **Pérdida de carrera recuperada:** con una subclase anónima de `AlmacenEnBaseDeDatos` que sobrescribe el método
   protegido `filaActiva(string $tenant): ?object` para devolver `null` la **primera** vez y delegar a `parent::` las
   siguientes, y con una clave activa ya insertada por `claveActiva('tenant-a')` de otra instancia, `claveActiva('tenant-a')`
   de la subclase devuelve esa **misma** clave (mismo `keyId`) y la tabla sigue con **una** fila (bajo el candado de la
   Decisión 2, la relectura la encuentra y no inserta). **Variante:** con la subclase devolviendo `null` las **dos**
   primeras veces (la relectura bajo el candado también), la inserción choca con el índice único y se recupera releyendo,
   dentro de un `DB::transaction` anidado (savepoint) para no abortar la transacción de PostgreSQL; mismo resultado. Falla
   si la excepción del índice sube al llamador o si crea una segunda activa.

`tests/Cifrado/EncryptedSeguroPorTenantTest.php` (con el resolutor `ResolutorPorColumna` y el almacén por omisión salvo
que se diga otro):
9. **Formato de escritura.** Guardar `dato = '12.345.678-5'` en una ficha con `tenant = 'tenant-a'` deja en la columna
   cruda un valor que calza `/\Ahfs2:[0-9a-hjkmnp-tv-z]{26}:[A-Za-z0-9+\/]+={0,2}\z/D`; su `key_id` existe en
   `cifrado_claves` con `tenant = 'tenant-a'` y `estado = 'activa'`; el valor crudo no contiene `12.345.678-5`; y
   `$ficha->fresh()->dato === '12.345.678-5'`. Falla si el prefijo o el orden de las partes es otro.
10. **El payload va con la DEK, no con la clave de la app.** Con `$dek = $almacen->claveActiva('tenant-a')->dek()`:
    `(new Encrypter($dek, 'aes-256-gcm'))->decryptString($payload) === '12.345.678-5'` y `Crypt::decryptString($payload)`
    lanza `DecryptException`. Falla si se cifra con la clave de la app o con la DEK en CBC.
11. **Misma clave, IV nuevo:** dos escrituras del mismo texto para el mismo tenant dan el **mismo** `key_id`, **payloads
    distintos** y exactamente **1** fila en `cifrado_claves`.
12. **Aislamiento de claves:** `tenant-a` y `tenant-b` obtienen `key_id` distintos, y el payload de A **no** se puede
    descifrar con la DEK de B (`DecryptException`). Falla si todos los tenants comparten clave.
13. **Draft 2, v1 se sigue leyendo.** Un valor escrito con `Crypt::encryptString('viejo')` insertado crudo en la columna
    `por_tenant` de una ficha con `tenant = 'tenant-a'` se lee `'viejo'`, y `cifrado_claves` sigue **vacía** (leer no crea
    claves).
14. **Draft 3, tenant no resuelto falla cerrado.** Con el resolutor devolviendo `null` (`tenant = null`), guardar
    `'x'` en una columna `por_tenant` lanza `Casts\TenantNoResuelto` (mensaje exacto `No se pudo resolver el tenant para
    una columna por_tenant.`, sin el valor), la fila **no** se guarda (la tabla `fichas_por_tenant` queda sin filas) y
    `cifrado_claves` sigue **vacía**. `TenantNoResuelto` no extiende `DecryptException`. Falla si se cifra en v1 sin
    tenant o si se crea una clave.
15. **`null` y `''` pasan sin cifrar** y sin tocar el almacén: con `AlmacenEnMemoria` enlazado, guardar `null` y `''` en
    una ficha con tenant deja `NULL` y `''` en la base y `$almacen->llamadas === 0`.
16. **Draft 4, la DEK no sale por logs, eventos ni excepciones.** Con `config(['logging.default' => 'null'])`, un
    listener de `MessageLogged` y un `Event::listen('*', …)` que acumula `print_r($payload, true)` de cada evento, se
    ejecuta: guardar y leer un valor v2; leer un v2 con payload manipulado en la columna **tolerante** (aviso + evento
    `CifradoIlegible`); y capturar el mensaje de `CifradoIlegibleException` de una lectura estricta. El acumulado
    (logs + eventos + mensajes) **no** contiene la DEK cruda, `bin2hex`, `base64_encode`, el `material` crudo ni el
    texto en claro `'12.345.678-5'`. Falla si algún `Log::warning` o evento incluye el valor o la clave.
17. **Binding por omisión y Strategy.** `app(AlmacenDeClaves::class)` es una `AlmacenEnBaseDeDatos`;
    `config('hefesto.cifrado.retencion_respaldos_dias') === 30`. Con `app()->bind(AlmacenDeClaves::class, fn () =>
    $memoria)` (la `AlmacenEnMemoria`), guardar un valor con tenant escribe `hfs2:<key_id del almacén en memoria>:…`, se
    lee igual y `cifrado_claves` queda **vacía**: el cast usa el contrato, no la tabla. Falla si el cast instancia la
    tabla directamente.
18. **Opciones del cast.** `EncryptedSeguro::POR_TENANT === EncryptedSeguro::class.':por_tenant'` y
    `POR_TENANT_TOLERANTE === EncryptedSeguro::class.':por_tenant,tolerante'`; `new EncryptedSeguro('por_tenant',
    'tolerante')` y `new EncryptedSeguro('tolerante', 'por_tenant')` no lanzan; `new EncryptedSeguro('tolerant')` sigue
    lanzando `InvalidArgumentException` con el prefijo `Opción desconocida de EncryptedSeguro: "tolerant".`;
    `EncryptedSeguro::columnasPorTenantDe($modelo)` devuelve solo `['dato', 'nota']` de un modelo que además tiene una
    columna `EncryptedSeguro::class` plana, mientras `columnasDe` devuelve las tres; `esPorTenant` y `esTolerante`
    responden bien para `por_tenant,tolerante`. Falla si la columna plana aparece como por tenant.
19. **Un v2 en una columna que no es `por_tenant` falla cerrado y sin tocar el almacén.** Con la `AlmacenEnMemoria`
    enlazada, leer un `hfs2:…` válido de una columna `EncryptedSeguro::class` lanza `CifradoIlegibleException`, emite
    `CifradoIlegible`, y `$almacen->llamadas === 0`. Falla si la lectura descifra igual (un cast sin `por_tenant` no debe
    resolver claves).
20. **Fallar cerrado ante lo que no se entiende** (dataset, columna `por_tenant`, tenant `tenant-a`): `'hfs2:'`,
    `'hfs2:abc:xx'`, `'hfs2::AAAA'`, `'hfs2:'.str_repeat('0', 26).':AAAA'` (key_id inexistente), el mismo prefijo en
    mayúsculas `'HFS2:...'` (eso **no** es v2: cae al camino v1 y también lanza `CifradoIlegibleException`), un valor v2
    válido al que se le cambia un carácter del payload, y un v2 válido cuyo `material` en la tabla se reemplazó por
    `'basura'`: todos lanzan `CifradoIlegibleException` y emiten `CifradoIlegible` (nunca un `TypeError` ni el crudo). Un
    `material` que descifra pero no es base64 de 32 bytes (`Crypt::encryptString(base64_encode('corta'))`) también.
21. **Resolutor inválido no degrada a v1 (R6).** Un resolutor que devuelve `''`, `' a'` o 192 caracteres hace que
    guardar en una columna `por_tenant` lance `InvalidArgumentException` y **no** deje un valor v1 en la fila. Falla si
    el cast cae a `Crypt` ante un tenant mal formado.

`tests/Cifrado/AlmacenDeClavesTest.php` (continuación; serialización por tenant, Decisión 2):
22. **Esquema y `down()` de `cifrado_tenants`.** La tabla existe con **exactamente** las columnas `tenant, destruido_en,
    created_at, updated_at` (conjunto); `tenant` es no nulo y `destruido_en` admite nulos (`Schema::getColumns`); hay un
    índice primario con `['tenant']`. Con `$m = require __DIR__.'/../../database/migrations/2026_12_10_000002_create_cifrado_tenants_table.php'`:
    `$m->down()` deja `Schema::hasTable('cifrado_tenants') === false` y `cifrado_claves` intacta; `$m->up()` la recrea con
    las mismas columnas (el test la deja recreada). Bajo `if (in_array(DB::getDriverName(), ['mariadb', 'mysql'], true))`,
    `COLLATION_NAME` de `tenant` es `utf8mb4_bin`. Dos `insertOrIgnore` con `'Acme'` y `'acme'` dejan **2** filas en los
    tres motores. Falla si no hay `down()` o si la primaria no distingue mayúsculas.
23. **Candado por tenant al crear; leer no lo toma.** Con `DB::listen` que registra `[sql, DB::transactionLevel()]`,
    `AlmacenEnBaseDeDatos::claveActiva('tenant-nuevo')` (tenant sin claves) emite, **en este orden y siempre con nivel ≥ 1**:
    (a) un `insert` con `ignore`, `or ignore` u `on conflict do nothing` sobre `cifrado_tenants`; (b) un `select` sobre
    `cifrado_tenants` que, bajo `if (in_array(DB::getDriverName(), ['mariadb', 'mysql', 'pgsql'], true))`, termina en `for
    update`; (c) un `select` sobre `cifrado_claves` (la relectura bajo el candado); (d) el `insert` en `cifrado_claves`.
    Una **segunda** llamada (camino rápido), `clave($keyId)` y `clavesDe('tenant-nuevo')` no emiten **ninguna** consulta
    sobre `cifrado_tenants` y ninguna con nivel de transacción ≥ 1. En SQLite el motor serializa (`SQLITE_BUSY`) y no se agrega un test
    con dos conexiones. Falla si el candado se toma fuera de la transacción, después de leer las claves, o si leer lo toma.

`tests/Cifrado/EncryptedSeguroPorTenantTest.php` (continuación; R7):
24. **La `ClaveDeTenant` no se retiene (R7); la garantía es solo sobre datos en reposo.** (a) `app()->isShared(AlmacenDeClaves::class)`,
    `isShared(ResolutorDeTenant::class)` e `isShared(CifradoPorTenant::class)` son `false` (el almacén no es singleton ni
    `scoped`) y dos `app(AlmacenDeClaves::class)` son instancias **distintas**. (b) Por reflexión, ninguna clase de
    `src/Cifrado` ni `Casts\EncryptedSeguro` declara propiedades estáticas, salvo el `private static \WeakMap` de `ClaveDeTenant` (la DEK, ligada a la vida de su
    objeto), y ninguna, salvo `ClaveDeTenant`, declara una
    propiedad de tipo `ClaveDeTenant`, `array`, `mixed` o sin tipo. (c) Con `AlmacenEnMemoria` enlazada, tras escribir un
    valor, **leerlo dos veces** (con la misma instancia del modelo y con otra) aumenta `$almacen->llamadas` en cada
    lectura: el cast pide la clave al almacén en cada operación. Falla si una caché o una propiedad guarda la clave.

`tests/Cifrado/EncryptedSeguroPorTenantTest.php` (continuación; sin resolutor enlazado):
25. **Sin binding propio, `por_tenant` falla al escribir.** Sin enlazar `ResolutorPorColumna` ni ningún otro (este test
    **no** hace el `app()->bind(ResolutorDeTenant::class, …)` del `beforeEach`): `app(ResolutorDeTenant::class)` es una
    `ResolutorSinTenant`, y guardar `'x'` en una ficha con `tenant = 'tenant-a'` lanza `TenantNoResuelto`. La tabla
    `fichas_por_tenant` queda sin filas (ningún valor v1) y `cifrado_claves` sigue vacía. Falla si el binding por
    omisión cifra en v1 sin tenant.

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
- Rojo, tras escribir los tests y **antes** del código:
  `bash $S/verificar.sh crypto-shredding 1 --rojo '~/bin/carga-segura cs-t1 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Cifrado/AlmacenDeClavesTest.php tests/Cifrado/EncryptedSeguroPorTenantTest.php'`
- Verde, con la regresión de los casts y de `auditar`:
  `bash $S/verificar.sh crypto-shredding 1 '~/bin/carga-segura cs-t1 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Cifrado tests/Casts tests/Console/AuditarCifradoCommandTest.php'`

**Commit** (primero `git -c core.fsmonitor=false add -- <rutas nuevas>`, porque `--only` exige rutas conocidas):
`git -c core.fsmonitor=false commit -m "Formato hfs2, almacén de claves por tenant y cast por_tenant" --only -- database/migrations/2026_12_10_000001_create_cifrado_claves_table.php database/migrations/2026_12_10_000002_create_cifrado_tenants_table.php config/cifrado.php src/Cifrado src/Casts/TenantNoResuelto.php src/Casts/EncryptedSeguro.php src/HefestoSharedServiceProvider.php tests/Cifrado`

## Tarea 2: lectura de lo destruido, aislamiento entre tenants y destrucción

**Archivos nuevos:** `src/Casts/{DatoDestruido,TenantCruzadoException,DatoDestruidoLeido}.php`,
`src/Cifrado/RefDeTenant.php`, `src/Console/DestruirTenantCommand.php`, `tests/Cifrado/DestruirTenantTest.php`,
`tests/Cifrado/RefDeTenantTest.php`, `tests/Cifrado/BorradoCriptograficoPropiedadTest.php`.
**Archivos editados:** `src/Casts/EncryptedSeguro.php` (pasos 6 y 7 de la lectura, evento, escritura con tenant
destruido), `src/Cifrado/{CifradoPorTenant,AlmacenDeClaves,AlmacenEnBaseDeDatos}.php`,
`tests/Cifrado/Fixtures/AlmacenEnMemoria.php`, `src/HefestoSharedServiceProvider.php` (el comando).

**Criterios** (en todos los tests de esta tarea el comando lleva `--referencia=TICKET-1234`, salvo el criterio 22):

`tests/Cifrado/DestruirTenantTest.php`:
1. **Draft T2.1: lo destruido lanza `DatoDestruido` y lo demás se sigue leyendo.** Dos fichas de `tenant-a` y una de
   `tenant-b` con valores v2. `artisan('hefesto:cifrado:destruir-tenant', ['tenant' => 'tenant-a', '--confirmar' => true])`
   sale 0. Leer `dato` de cualquier ficha de A lanza `Hefesto\Shared\Casts\DatoDestruido`, que **no** es
   `CifradoIlegibleException` ni `DecryptException` (`not->toBeInstanceOf`); con `Event::fake([DatoDestruidoLeido::class,
   CifradoIlegible::class])` se despacha `DatoDestruidoLeido` con el `modelo`, `atributo`, `clave` y `keyId` correctos y
   **no** `CifradoIlegible`. La de B devuelve su texto. Falla si la clave destruida cae en `CifradoIlegible` o si B se
   ve afectado.
2. **Draft T2.1, tolerante:** con `EncryptedSeguro::POR_TENANT_TOLERANTE` (columna `nota`), leer un dato de A destruido
   devuelve **`null`** (no el crudo `hfs2:…`), emite `DatoDestruidoLeido`, y el aviso `AVISO_TOLERANTE` **no** se escribe
   (no es un ilegible). Falla si devuelve el crudo.
3. **El mensaje no filtra nada (R4):** el mensaje de `DatoDestruido` es exactamente `Dato destruido por borrado
   criptográfico: <modelo>::$dato (clave <id>, key_id <key_id>).` con los valores reales, y **no** contiene el texto en
   claro ni `'tenant-a'`.
4. **Draft T2.2: IDOR por copia de ciphertext entre tenants.** Con la ficha A (tenant-a) y la ficha B (tenant-b), se copia
   con `DB::table()->update()` el valor crudo de A a la fila de B. Leer `dato` de B lanza `TenantCruzadoException` con el
   mensaje literal de la Decisión 7, que no contiene el texto de A ni `'tenant-a'` ni `'tenant-b'`. B con su propio valor
   sigue leyéndose, y A también. Falla si la lectura devuelve el texto de A (una implementación que solo verifica que
   la clave exista).
5. **Tenant cruzado con modelo sin tenant:** copiar el crudo de A a una ficha con `tenant = null`: leer lanza
   `TenantCruzadoException`. Y si cambia el atributo `tenant` de la ficha A en memoria a `'tenant-b'` (sin guardar) y se
   lee de nuevo desde su crudo, también.
6. **La excepción de tenant cruzado no la enmascara la tolerancia:** la misma copia hacia la columna `nota`
   (`POR_TENANT_TOLERANTE`) lanza `TenantCruzadoException`, no devuelve el crudo ni `null`.
7. **Tenant cruzado va antes de destruido:** tras destruir A, copiar su crudo a la fila de B y leer lanza
   `TenantCruzadoException` (**no** `DatoDestruido`) y no se despacha `DatoDestruidoLeido`. Falla si el orden de las
   comprobaciones está invertido (revela que A fue destruido).
8. **Draft T2.3: la fila de la clave queda como rastro.** Con `travelTo('2026-12-10 12:00:00')` y la destrucción de A:
   la fila de su clave sigue existiendo con el **mismo** `key_id`, `destruida_en = '2026-12-10 12:00:00'`, `material`
   `NULL`, `estado = 'destruida'`, `tenant_activo` `NULL` y `tenant = 'tenant-a'`. La de B no cambió (`material` no nulo,
   `estado = 'activa'`). La fila de `cifrado_tenants` de `tenant-a` tiene `destruido_en = '2026-12-10 12:00:00'`. Falla si
   se borra la fila o queda `material`.
9. **Sobrescritura y anulación, en ese orden.** Con `DB::listen` se capturan los `UPDATE` sobre `cifrado_claves`: por
   cada clave destruida hay **exactamente dos**; el primero (`set "material" = ?` sin `destruida_en`) lleva un binding
   string no nulo, distinto del `material` original, de **al menos 64** caracteres y que no es `base64_encode($dek)`; el
   segundo (`destruida_en` en el SQL) lleva `material = null`. Falla si se anula sin sobrescribir.
10. **Atomicidad.** Un listener de `DB::listen` que lanza `RuntimeException('simulada')` cuando ve el **segundo** `UPDATE`
    de la clave hace que `destruir-tenant` falle; después, la fila conserva su `material` **original** (idéntico byte a
    byte al de antes), `estado = 'activa'` y `destruida_en` nulo; no hay entrada `cifrado.tenant_destruido` en
    `privacidad_bitacora`; `cifrado_tenants.destruido_en` sigue nulo; y el dato de A se sigue leyendo. Falla si la sobrescritura o el evento quedaron fuera de la
    transacción.
11. **Draft T2.4: sin `--confirmar`.** `destruir-tenant tenant-a` sin la opción sale **2**, imprime un mensaje que
    contiene `--confirmar`, y no cambia nada (el `material` intacto, el dato legible, sin entrada de bitácora).
12. **Uso inválido.** Un tenant `''`, `' a'` o de 192 caracteres sale 2 sin tocar la base. Un tenant sin claves
    (`'no-existe'`) con `--confirmar` sale **1** con `El tenant no tiene claves.` y no escribe bitácora.
13. **Confirmación interactiva en producción.** Con `$this->app->detectEnvironment(fn () => 'production')` y `--confirmar`:
    (a) la respuesta correcta a la pregunta `Escribe de nuevo el tenant para confirmar la destrucción irreversible`
    (`expectsQuestion(..., 'tenant-a')`) destruye y sale 0; (b) una respuesta equivocada (`'tenant-b'`) sale 1 sin
    tocar nada; (c) con `--no-interaction` sale 1 sin tocar nada. Fuera de producción **no** se hace la pregunta (el
    test no declara `expectsQuestion` y pasa). Falla si en producción alcanza con `--confirmar`.
14. **Advertencia de los v1 (R5):** la salida de una destrucción exitosa contiene literalmente `siguen legibles con la
    clave de la app` y `hefesto:cifrado:recifrar --tenant=tenant-a`.
15b. **Evidencia fuera de la transacción → no destruye.** Con `app()->bind(RegistroDeEvidencia::class, fn () => new class implements RegistroDeEvidencia { public function registrar(string $evento, array $datos, ?Model $titular = null): void {} })`, `destruir-tenant tenant-a --confirmar --referencia=TICKET-1234` sale **2** con `La bitácora no comparte la transacción de la destrucción; no se destruyó nada.`; el `material` de la clave de `tenant-a` queda intacto, `estado = 'activa'`, `cifrado_tenants.destruido_en` nulo y no hay entrada nueva en `privacidad_bitacora`. Falla si el comando destruye con un registro de evidencia sustituido.
15. **Draft T2.5: el evento de bitácora.** Tras destruir A (con `config(['privacidad.sistema' => 'pruebas',
    'hefesto.cifrado.retencion_respaldos_dias' => 30])` y un usuario autenticado con `Auth::setUser(new
    GenericUser(['id' => 77]))`), hay **una** fila en `privacidad_bitacora` con `evento = 'cifrado.tenant_destruido'`,
    `user_id` `NULL` (aunque `Auth::id()` era 77), `titular_type` y `titular_id` nulos; sus `datos` decodificados tienen
    **exactamente** las claves `ref`, `referencia`, `claves_destruidas` y `retencion_respaldos_dias`, con
    `referencia === 'TICKET-1234'`, `claves_destruidas === 1` y `retencion_respaldos_dias === 30`; `ref === RefDeTenant::de('tenant-a')`; y el JSON de **toda la fila** no contiene
    `tenant-a`. Falla si el tenant aparece en claro, si se guarda `Str::random` en vez del HMAC o si `user_id` queda
    con el usuario.
16. **Idempotencia.** Una segunda corrida (con `travelTo` un día después) sale 0 con `El tenant ya estaba destruido.`,
    **no** agrega otra entrada de bitácora y `destruida_en` sigue siendo el primero.
17. **Escribir en un tenant destruido (R3).** Tras destruir A, guardar una ficha nueva con `tenant = 'tenant-a'` lanza
    `DatoDestruido` (mensaje `No se puede escribir <modelo>::$dato (clave sin clave): el tenant fue destruido.`), no
    inserta filas en `cifrado_claves`, y `app(AlmacenDeClaves::class)->claveActiva('tenant-a')` lanza `DatoDestruido` (mensaje `El tenant fue destruido: no se
    crean ni rotan claves.`).
18. **El resto no se toca:** destruir `'acme'` deja intacta la clave de `'Acme'` (`material` no nulo, `estado =
    'activa'`) y su dato legible, en los tres motores (colación binaria); destruir A no cambia las claves de B, y B puede
    seguir escribiendo.
19. **Contrato en las dos implementaciones** (dataset base de datos y memoria, mismo estilo que la Tarea 1, criterio 2):
    `destruir('tenant-a')` devuelve el número de claves destruidas, `tenantDestruido('tenant-a')` pasa a `true`,
    `tenantDestruido('tenant-b')` es `false`, `clave($keyId)` de la destruida devuelve `estado = 'destruida'` y su
    `dek()` lanza `LogicException`, `clavesDestruidas()` la lista, y `claveActiva('tenant-a')` lanza `DatoDestruido` (con `modelo` y `atributo` nulos).
    `destruir()` repetido devuelve 0.

`tests/Cifrado/RefDeTenantTest.php`:
20. `RefDeTenant::de('tenant-a')` es de 64 caracteres hex en minúsculas, es **igual** a
    `hash_hmac('sha256', 'hefesto.cifrado.tenant.v1:tenant-a', $bytes)` con `$bytes` = `base64_decode(substr(config('app.key'),
    7), true)`, es **distinto** de `hash('sha256', 'tenant-a')`, de `hash('sha256', 'hefesto.cifrado.tenant.v1:tenant-a')`
    y de `RefDeTenant::de('tenant-b')`; es repetible; y cambia si se sustituye `config(['app.key' => 'base64:'.base64_encode(random_bytes(32))])`.
    Con `app.key` vacío lanza `RuntimeException`. Falla si se usa un hash sin clave (reversible por diccionario) o la
    clave equivocada.

`tests/Cifrado/BorradoCriptograficoPropiedadTest.php`:
21. **Propiedad (Draft, Verificación final):** 200 valores aleatorios alternando entre `tenant-a` y `tenant-b`
    (`Str::random(24)` más variantes con `ñ`, emoji y saltos de línea, generados con `random_bytes` para que no
    colisionen). Los primeros 100 se escriben antes, se **destruye A en el medio** con el comando y los otros 100 se
    escriben después (los de A lanzan `DatoDestruido` y se cuentan). Se afirma: (a) **todo** valor de A guardado antes se
    lee con `DatoDestruido`; (b) **todo** valor de B, antes y después, se lee exacto; (c) escanear **todas** las columnas de
    `fichas_por_tenant`, `cifrado_claves` y `privacidad_bitacora` (como JSON) no encuentra **ningún** valor en claro de A ni
    de B (todos van cifrados); (d) para cada crudo de A, ni `Crypt::decryptString` ni `Encrypter(<DEK de B>)` lo descifran
    (`DecryptException`); (e) ninguna clave de A tiene `material`. Falla si la destrucción no hace ilegibles todos los
    de A o si deja algo de A recuperable.

`tests/Cifrado/DestruirTenantTest.php` (continuación; decisiones tras la crítica de la otra casa):
22. **Sin `--referencia`, o con una inválida, no se destruye.** `destruir-tenant tenant-a --confirmar` sin la opción, y
    con `--referencia=` vacía, `' x'`, `'texto libre'` (con espacios), `'ñ-1'` (no ASCII), `'-x'` (no empieza con
    alfanumérico), de 65 caracteres (`str_repeat('A', 65)`), con un salto de línea, `--referencia=tenant-a` (igual al
    tenant), `--referencia=TENANT-A` (igual sin mayúsculas) y `--referencia=TKT-tenant-a-1` (contiene el tenant, que
    tiene 4 caracteres o más), sale **2** (distinto de 0), imprime un mensaje que contiene `--referencia` y **no**
    contiene el valor probado ni `'tenant-a'`, y no cambia nada: `material` intacto, `estado = 'activa'`,
    `cifrado_tenants.destruido_en` nulo, el dato legible y **ninguna entrada de bitácora**. En cambio
    `--referencia=TICKET-1234` sigue funcionando (sale 0 y destruye), y una referencia de 64 caracteres
    (`str_repeat('A', 64)`) sobre otro tenant también. Con un tenant de menos de 4 caracteres (`abc`) se rechazan
    `--referencia=ABC` (igualdad) y `--referencia=TKT-abc-1` y `--referencia=OF.ABC` (segmento igual), las dos con salida 2,
    y `--referencia=TKTabc1` pasa (límite declarado). Falla si la referencia es opcional, si acepta texto libre o si
    no compara contra el tenant.
23. **La referencia queda en el evento.** Con `--referencia=OFICIO-77` sobre `tenant-b` (y `TICKET-1234` sobre `tenant-a`),
    cada entrada `cifrado.tenant_destruido` tiene `datos['referencia']` igual a la suya y `datos['ref']` igual a
    `RefDeTenant::de(<su tenant>)`. Falla si la referencia es fija o se pierde.
24. **Aviso de retenciones legales antes de confirmar.** La salida de una destrucción contiene literalmente `Verificar que no
    hay retenciones legales vigentes sobre los datos de este tenant`. En producción, con `Artisan::call('hefesto:cifrado:destruir-tenant',
    [..., '--no-interaction' => true])` (sin respuesta a la confirmación: sale 1 sin tocar nada), `Artisan::output()` ya
    contiene el aviso: se imprimió **antes** de pedir la confirmación. Falla si el aviso sale después de la pregunta o solo
    tras destruir.
25. **Línea `DESTRUIDO` para el operador.** Con `travelTo('2026-12-10 12:00:00')`, `tenant-a` con una clave activa y otra
    `retirada` (insertada directo con `DB::table('cifrado_claves')->insert()`, porque `rotar` es de la Tarea 3), tras
    destruir la salida tiene **una** línea que calza `/^DESTRUIDO tenant-a (?<ids>[0-9a-hjkmnp-tv-z]{26}(,[0-9a-hjkmnp-tv-z]{26})*) 2026-12-10T12:00:00Z$/m`,
    con `ids` igual a **todos** los `key_id` de A, ordenados ascendente y unidos con `,` sin espacios. La salida contiene
    `fuera de la base`, y **no** contiene la DEK cruda, `bin2hex($dek)`, `base64_encode($dek)`, el `material` original
    (leído antes de destruir) ni el texto en claro de los datos. La segunda corrida (criterio 16), el caso sin
    `--confirmar` y el de producción sin confirmar **no** imprimen `DESTRUIDO `. Falla si el formato difiere en un
    carácter o si la salida trae material de clave.
26. **Procesos de larga vida.** La salida de una destrucción exitosa contiene literalmente `reiniciar los procesos de larga
    vida` y `Octane`. Un proceso que leyó antes de destruir y lee después (misma app, nueva lectura) lanza `DatoDestruido`
    (no hay caché: R7).
27. **Restaurar un respaldo anterior reactiva las claves (límite declarado) y el procedimiento lo corrige.** Se copian las
    filas de `cifrado_claves` y `cifrado_tenants` de A, se destruye A con el comando (guardando la línea `DESTRUIDO` de la
    salida) y se simula la restauración reescribiendo esas filas copiadas (`DB::table()->update()` por `key_id` y por
    `tenant`): los datos de A **vuelven a leerse** (documenta el límite). Luego, con `travelTo` un día después, se vuelve a
    correr `destruir-tenant tenant-a --confirmar --referencia=TICKET-1234`, como indica la línea guardada: sale 0, imprime
    una nueva línea `DESTRUIDO` con los **mismos** `key_id`, leer lanza `DatoDestruido`, hay **dos** entradas
    `cifrado.tenant_destruido` y `cifrado_tenants.destruido_en` es el segundo instante. Falla si la segunda corrida trata
    al tenant como ya destruido sin destruir.
28. **Carrera: destrucción entre la lectura y la creación.** Con un `DB::listen` que, **una sola vez**, tras la primera
    consulta `select` sobre `cifrado_claves` que menciona `tenant_activo` (la lectura de la activa del camino rápido, que
    da vacío para un tenant sin claves) hace, con **otra instancia** de `AlmacenEnBaseDeDatos`, `claveActiva('tenant-a')` y
    luego `destruir('tenant-a')`, la llamada original `claveActiva('tenant-a')` lanza `DatoDestruido`; en `cifrado_claves`
    hay **una** fila de A (la del gancho), con `estado = 'destruida'`, y **ninguna** con `tenant_activo` no nulo;
    `cifrado_tenants.destruido_en` no es nulo. El test comprueba que el gancho se disparó. **Variante por el cast:** con una
    subclase anónima de `AlmacenEnBaseDeDatos` que sobrescribe `tenantDestruido` para devolver siempre `false` (la
    comprobación previa del cast ocurrió antes de la destrucción) y A ya destruido, guardar una ficha de A lanza
    `DatoDestruido` con el mensaje `No se puede escribir <modelo>::$dato (clave sin clave): el tenant fue destruido.` y no
    se agrega ninguna clave. Falla si la creación gana la carrera y deja una activa en un tenant destruido, o si el cast no
    traduce el mensaje.
29. **Orden y transacción del candado en `destruir`.** Con `DB::listen` que registra `[sql, DB::transactionLevel()]`,
    `AlmacenEnBaseDeDatos::destruir('tenant-a')` (una clave activa) emite **en este orden y siempre con nivel ≥ 1**: (a)
    un `insert` con `ignore`, `or ignore` u `on conflict do nothing` sobre `cifrado_tenants`; (b) un `select` sobre
    `cifrado_tenants` que, bajo `if (in_array(DB::getDriverName(), ['mariadb', 'mysql', 'pgsql'], true))`, termina en `for
    update`; (c) el `select` sobre `cifrado_claves` (con `for update` bajo el mismo `if`); (d) los dos `update` de
    `cifrado_claves`; (e) el `update` de `cifrado_tenants` con `destruido_en`. En SQLite el motor serializa (`SQLITE_BUSY`):
    no se agrega un test con dos conexiones. Falla si el candado se toma fuera de la transacción o después de leer las
    claves.

**Verificación:**
- Rojo:
  `bash $S/verificar.sh crypto-shredding 2 --rojo '~/bin/carga-segura cs-t2 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Cifrado/DestruirTenantTest.php tests/Cifrado/RefDeTenantTest.php tests/Cifrado/BorradoCriptograficoPropiedadTest.php'`
- Verde:
  `bash $S/verificar.sh crypto-shredding 2 '~/bin/carga-segura cs-t2 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Cifrado tests/Casts tests/Console/AuditarCifradoCommandTest.php'`

**Commit** (con `git -c core.fsmonitor=false add -- <rutas nuevas>` antes):
`git -c core.fsmonitor=false commit -m "Destruir un tenant: borrado criptográfico, tenant cruzado y evento de bitácora" --only -- src/Casts src/Cifrado src/Console/DestruirTenantCommand.php src/HefestoSharedServiceProvider.php tests/Cifrado`

## Tarea 3: recifrar, rotar y auditar

**Archivos nuevos:** `src/Console/RecifrarCifradoCommand.php`, `tests/Cifrado/RecifrarCifradoCommandTest.php`,
`tests/Cifrado/RotacionDeClavesTest.php`, `tests/Cifrado/AuditarCifradoPorTenantTest.php`.
**Archivos editados:** `src/Cifrado/{AlmacenDeClaves,AlmacenEnBaseDeDatos,CifradoPorTenant}.php`, `tests/Cifrado/Fixtures/AlmacenEnMemoria.php`,
`src/Console/AuditarCifradoCommand.php`, `src/HefestoSharedServiceProvider.php` (el comando) y
`tests/Console/AuditarCifradoCommandTest.php` (**solo** los dos `toBe([...])` de `:87-112` y `:183-189`: se les agregan
`por_tenant`, `v1`, `v2`, `destruidos` y `claves_destruidas`, en el orden de la Decisión 9. Ninguna otra edición de ese
archivo). En el primer test los valores nuevos son: columna `dato` → `por_tenant => false`, `v1 => 1`, `v2 => []`,
`destruidos => []`; columna `nota` → `por_tenant => false`, `v1 => 0`, `v2 => []`, `destruidos => []`; y
`claves_destruidas => []` entre `columnas` y `avisos`. En el segundo, `claves_destruidas => []`.

**Criterios:**

`tests/Cifrado/RotacionDeClavesTest.php`:
1. **Draft T3.2: rotar.** Con un valor v2 escrito para `tenant-a` y `travelTo` distinto antes de rotar:
   `$almacen->rotar('tenant-a')` devuelve una clave `activa` con otro `keyId`; la anterior queda `estado = 'retirada'` y
   `tenant_activo = NULL` (fila cruda); `clavesDe('tenant-a')` lista primero la nueva; hay **una sola** activa. El valor
   escrito antes de rotar **se sigue leyendo**, y uno escrito después lleva el `key_id` nuevo. En las dos implementaciones
   (dataset). Falla si rotar deja dos activas o si la retirada deja de leer.
2. **Rotar sin clave activa** (un tenant sin claves, o solo con retiradas) lanza `DomainException`; **rotar un tenant
   destruido** lanza `DatoDestruido` (`El tenant fue destruido: no se crean ni rotan claves.`) y no inserta ninguna clave.
   En las dos implementaciones (dataset).
3. **Destruir tras rotar alcanza a todas:** con una clave retirada y una activa de `tenant-a`, `destruir('tenant-a')`
   devuelve 2 y leer un valor escrito con la **retirada** lanza `DatoDestruido`. Falla si solo se destruye la activa.

`tests/Cifrado/RecifrarCifradoCommandTest.php` (modelo `fichas_por_tenant` con las columnas `dato` y `nota`):
4. **Draft T3.1: v1 a v2 e idempotencia.** 5 filas v1 de `tenant-a` y 3 de `tenant-b` (cifradas con `Crypt` e insertadas
   crudas). `recifrar --modelo=<clase> --json` sale 0; todas las columnas con valor empiezan con `hfs2:`; cada valor se
   lee igual que antes; el JSON da `recifrados` igual al total de valores. Se guarda el crudo de todas las filas; una
   **segunda** corrida da `recifrados = 0`, `sin_cambio` = total y el crudo es **byte a byte idéntico**. Falla si es
   no idempotente (un recifrado cambia el IV).
5. **Sin tenant:** una fila con `tenant = null` y valor v1 queda **intacta** (crudo idéntico), cuenta en `sin_tenant` y
   hace que `recifrar` salga **1** (`sin_tenant` suma al código de salida, como `ilegibles`, `cruzados`, `concurrentes`
   y `sin_proteger`). Sin esa fila, el mismo escenario sale 0. Falla si `sin_tenant` no cambia el código.
6. **Retiradas.** Con valores de A escritos con la clave 1, `rotar('tenant-a')` y `recifrar`: los valores pasan a la clave
   2 (`key_id` nuevo en el prefijo, legibles), la clave 1 sigue `retirada` (no destruida), y una segunda corrida es
   `sin_cambio`. Los de la clave activa no se tocan en la primera corrida (crudo idéntico).
7. **`--tenant=`:** `recifrar --tenant=tenant-a` migra solo las filas de A; las de B conservan su crudo **byte a byte**.
   `--tenant=' x'` sale 2.
8. **Destruidos, cruzados e ilegibles.** Con una fila de A destruida, otra con el crudo de A copiado a B, y otra con
   `'basura'`: el comando sale **1**, el JSON da `destruidos = 1`, `cruzados = 1`, `ilegibles = 1`, `recifrados = 0`, y
   los tres crudos quedan **idénticos**. Falla si recifrar intenta descifrar lo destruido o reescribe lo cruzado.
9. **v1 de un tenant destruido (R5):** una fila v1 de un tenant que ya se destruyó **no** se puede proteger: el JSON da
   `sin_proteger = 1`, el crudo queda idéntico y sale 1.
10. **Compare-and-swap:** un resolutor de prueba (clase anónima enlazada para este test) que, la primera vez que
    `tenantDe` se llama para la fila 1, **actualiza la columna `dato` de esa fila en la base** con otro valor v1 distinto,
    simula una escritura concurrente. `recifrar` cuenta `concurrentes = 1`, sale 1, y la fila conserva el valor de la
    escritura concurrente (no la pisa). Falla si el `UPDATE` no compara el valor leído. **Variante de colación** (en los
    tres motores; en MariaDB la columna `dato` de la tabla del test se declara con `utf8mb4_unicode_ci`): la escritura
    concurrente cambia **solo las mayúsculas** del valor leído (el mismo crudo con `strtoupper`). Se exige `concurrentes = 1` y que la fila conserve el valor en mayúsculas. Falla si el CAS
    usa la colación de la columna.
11. **No hidrata ni emite:** con `Event::fake([CifradoIlegible::class, DatoDestruidoLeido::class])`, una corrida sobre
    filas legibles, destruidas e ilegibles no despacha ninguno de los dos.
12. **Uso inválido, sale 2 y sin JSON:** sin `--modelo`; una clase que no existe o que no es un modelo; un modelo **sin**
    columnas `por_tenant` (solo `EncryptedSeguro::class`); `--lote=0`; `--lote=abc`.
13. **Por lotes:** con `--lote=2` sobre 5 filas, `DB::listen` ve consultas con `limit 2` y ninguna sin límite sobre
    `fichas_por_tenant`, y el resultado es el mismo que con el lote por omisión.
14. **R8, falla cerrado:** `Ficha::create(['dato' => 'x', 'tenant' => 'tenant-a'])` (dato **antes** que tenant) lanza
    `TenantNoResuelto` y **no deja ninguna fila** en `fichas_por_tenant` ni ninguna clave en `cifrado_claves`. Con el orden
    correcto (`['tenant' => 'tenant-a', 'dato' => 'x']`) guarda un `hfs2:` y se lee `'x'`. Falla si el orden inverso
    produce un v1.
15. **Rotar `APP_KEY` sin `previous_keys` es ilegible, no destruido:** tras escribir un v2, `Crypt::swap(new
    Encrypter(Encrypter::generateKey('AES-256-CBC'), 'AES-256-CBC'))` hace que leerlo lance `CifradoIlegibleException`
    (no `DatoDestruido`); con `previousKeys([$vieja])` en el nuevo encrypter, se lee. Falla si una KEK perdida se
    confunde con un borrado.

`tests/Cifrado/AuditarCifradoPorTenantTest.php`:
16. **Draft T3.3: conteos por columna.** Con modelo `fichas_por_tenant`: 2 valores v1 (columna `dato`), 3 v2 con la clave de
    A y 1 con la de B, y 2 de A destruidos (`DatoDestruido`): `auditar --modelo=<clase> --json` da para `dato`
    `por_tenant = true`, `v1 = 2`, `v2 = [<keyA> => 1, <keyB> => 1]` (solo los legibles que correspondan), `destruidos =
    [<keyA> => 2]`, `ilegibles = 0`; `total_ilegibles = 0` y sale **0**. Los destruidos **no** son ilegibles. Falla si
    cuenta los destruidos como ilegibles.
17. **Lo ilegible sigue siendo ilegible:** un v2 con `key_id` desconocido, uno con el payload manipulado y uno en una
    columna **no** `por_tenant` cuentan en `ilegibles` y en `cifrado_ajeno`; sale 1. Un v2 con `material` corrupto
    también.
18. **D2, fechas con el reloj congelado.** Se destruye A con `travelTo('2026-12-10 12:00:00')`. Con
    `travelTo('2027-01-08 12:00:00')` (29 días después) `claves_destruidas[0]` es `{key_id, destruida_en:
    '2026-12-10T12:00:00Z', completo_en: '2027-01-09T12:00:00Z', estado: 'pendiente_respaldos'}`; con `travelTo('2027-01-10
    12:00:00')` (31 días) es `estado = 'completo'`; con `travelTo('2027-01-09 12:00:00')` (exactamente 30 días) es
    `completo`. Con `config(['hefesto.cifrado.retencion_respaldos_dias' => 7])` y 29 días después, `completo` y
    `completo_en = '2026-12-17T12:00:00Z'`. Falla si el plazo está fijo en el código o si la igualdad cuenta como pendiente.
19. **Plazo inválido (fallar cerrado):** con `retencion_respaldos_dias` en `0`, `-5` y `'abc'`, `auditar` sale 2, el mensaje
    contiene `hefesto.cifrado.retencion_respaldos_dias` y la salida no es un documento JSON.
20. **Sin tenant en claro:** el documento JSON de `auditar` (con A destruida) no contiene `'tenant-a'` ni `'tenant-b'`
    ni ningún valor en claro.
21. **Texto:** la salida de texto de una columna `por_tenant` contiene la línea `  v1: 2, v2: 2, destruidos: 2`
    (con los conteos del escenario) y una línea `clave destruida <key_id>: pendiente_respaldos (completo el
    2027-01-09T12:00:00Z)`; en un modelo **sin** `por_tenant` y sin v2 esa línea no aparece (se comprueba con
    `doesntExpectOutputToContain('v1:')`).
22. **Regresión:** `tests/Console/AuditarCifradoCommandTest.php` pasa **completo** con los dos `toBe` actualizados.

`tests/Cifrado/RotacionDeClavesTest.php` (continuación; Decisión 2):
23. **Orden, transacción y atomicidad del candado en `rotar`** (`AlmacenEnBaseDeDatos`). Con `DB::listen` que registra
    `[sql, DB::transactionLevel()]`, `rotar('tenant-a')` emite, **en este orden y siempre con nivel ≥ 1**: (a) el `insert`
    con `ignore`/`or ignore`/`on conflict do nothing` sobre `cifrado_tenants`; (b) el `select` sobre `cifrado_tenants`
    (`for update` bajo `if (in_array(DB::getDriverName(), ['mariadb', 'mysql', 'pgsql'], true))`); (c) el `update` que
    retira la activa (`tenant_activo = NULL`); (d) el `insert` de la nueva. Un listener que lanza `RuntimeException` al ver
    el `insert` de la nueva deja la anterior **activa** y sin clave nueva (rollback: nunca queda el tenant sin activa).
    Falla si el candado se toma fuera de la transacción o si retirar y crear no son atómicos.

`tests/Cifrado/RecifrarCifradoCommandTest.php` (continuación; R8 tras destruir):
24. **R8 con el tenant destruido no deja nada legible.** Tras destruir `tenant-a` con el comando, `new Ficha(['dato' =>
    'x', 'tenant' => 'tenant-a'])` lanza `TenantNoResuelto` (el `dato` se asigna antes de que exista el tenant) y `new
    Ficha(['tenant' => 'tenant-a', 'dato' => 'x'])` lanza `DatoDestruido` (mensaje `No se puede escribir …: el tenant
    fue destruido.`). En ambos casos no queda ninguna fila en `fichas_por_tenant` (ni siquiera con `save()` posterior,
    porque la asignación ya lanzó), ningún valor v1 legible (ninguna columna sin prefijo `hfs2:` que `Crypt::decryptString`
    descifre) y `cifrado_claves` conserva solo la clave destruida de A. Falla si el orden inverso escribe un v1 de un
    tenant destruido.

**Verificación:**
- Rojo:
  `bash $S/verificar.sh crypto-shredding 3 --rojo '~/bin/carga-segura cs-t3 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Cifrado/RotacionDeClavesTest.php tests/Cifrado/RecifrarCifradoCommandTest.php tests/Cifrado/AuditarCifradoPorTenantTest.php tests/Console/AuditarCifradoCommandTest.php'`
- Verde:
  `bash $S/verificar.sh crypto-shredding 3 '~/bin/carga-segura cs-t3 -- vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Cifrado tests/Casts tests/Console'`

**Commit** (con `git -c core.fsmonitor=false add -- <rutas nuevas>` antes):
`git -c core.fsmonitor=false commit -m "Recifrar, rotar claves y auditar el cifrado por tenant" --only -- src/Cifrado src/Console src/HefestoSharedServiceProvider.php tests/Cifrado tests/Console/AuditarCifradoCommandTest.php`

## Tarea 4: documentación

**Archivos:** `CHANGELOG.md`, `UPGRADING.md`, `docs/privacidad/modulo.md` y `stubs/privacidad/eipd.md`.

**Criterios:**
1. **`CHANGELOG.md`, sección `[Sin publicar]`.** El archivo hoy tiene ahí la 0.4.0 (cabecera «Próxima versión:
   **0.4.0**»). Se **agrega** una subsección `### Borrado criptográfico por tenant (0.5.0)` dentro de `[Sin publicar]` y
   se cambia la cabecera a «Próximas versiones: **0.4.0** y **0.5.0**». Si tras el merge de develop la 0.4.0 ya está
   publicada (existe `## [0.4.0]` y `[Sin publicar]` ya no la contiene), se escribe en cambio la cabecera «Próxima
   versión: **0.5.0**» y la subsección va en `[Sin publicar]` sin tocar `[0.4.0]`.
   La elección entre las dos formas es mecánica: si después del merge existe la línea `## [0.4.0]`, va la segunda; si no, la primera.
   Contenido:
   - «Añadido»: el formato `hfs2:<key_id>:<payload>`, la tabla `cifrado_claves`, las interfaces `ResolutorDeTenant` y
     `AlmacenDeClaves`, la opción `EncryptedSeguro::POR_TENANT`, las excepciones `DatoDestruido`,
     `TenantCruzadoException` y `TenantNoResuelto`, el evento `DatoDestruidoLeido`, los comandos `hefesto:cifrado:destruir-tenant` (con `--referencia=` obligatoria, en formato ASCII opaco, y la línea `DESTRUIDO`) y
     `hefesto:cifrado:recifrar`, la tabla `cifrado_tenants` (serializa por tenant crear, rotar y destruir), la config `hefesto.cifrado.retencion_respaldos_dias` y los campos nuevos de
     `hefesto:cifrado:auditar --json` (`por_tenant`, `v1`, `v2`, `destruidos`, `claves_destruidas`).
   - «Añadido» también: escribir en una columna `por_tenant` sin tenant resuelto lanza `TenantNoResuelto` (falla cerrado:
     no se escribe v1 ni se crea clave; no hay opt-out en 0.5.0, un modelo sin tenant no declara `por_tenant`); una
     columna `por_tenant` sin resolutor enlazado falla al escribir.
   - «Requiere migrate»: crea `cifrado_claves` y `cifrado_tenants`; sin ellas el cast `por_tenant` no funciona.
   - «Cambiado»: el JSON de `auditar` gana campos (aditivo; `version` sigue en 1); un `hfs2:` en una columna sin
     `por_tenant` es ilegible.
   - «Sin cambios incompatibles»: una columna sin `por_tenant` se comporta como en la 0.4.0. **No** se usa la marca
     `**Rompe:**` (no hay ruptura).
   - D2: el borrado criptográfico se declara **completo a los 30 días** de `destruida_en` (config
     `hefesto.cifrado.retencion_respaldos_dias`, estados `pendiente_respaldos` y `completo`).
   - Límites declarados (una línea cada uno): respaldos; KEK = clave de la app; los v1 no se destruyen; datos fuera del
     sistema; índices ciegos; el `tenant` en claro en `cifrado_claves`; un tenant destruido es terminal; restaurar un respaldo anterior
     reactiva las claves destruidas (con el procedimiento posterior a la restauración); un proceso que ya tenía la clave en
     memoria puede descifrar hasta reiniciarse (la garantía es solo sobre datos en reposo); la destrucción por tenant no
     reemplaza el flujo ARCOP de supresión por titular.
2. **`UPGRADING.md`:** nueva sección `## De 0.4.0 a 0.5.0: borrado criptográfico por tenant` (arriba de la de 0.3.x a
   0.4.0). Pasos: (1) `php artisan migrate` (tablas `cifrado_claves` y `cifrado_tenants`); (2) implementar `ResolutorDeTenant` y enlazarlo
   en el provider del sistema (con esta frase literal: una columna por_tenant sin resolutor enlazado falla al escribir,
   con `TenantNoResuelto`; un modelo sin tenant no declara `por_tenant` y usa el `EncryptedSeguro` normal); (3) migrar la **copia local** del cast (el portal y `recordatorios` hoy devuelven el valor
   crudo ante un fallo: ver `app/Casts/EncryptedSeguro.php`) al del paquete: ese carril es por app; (4) declarar
   `EncryptedSeguro::POR_TENANT` en las columnas, **asignando el tenant antes que el dato** (R8; si no, `TenantNoResuelto`); (5) `php artisan
   hefesto:cifrado:recifrar --modelo=… --json` hasta que `sin_proteger`, `sin_tenant`, `ilegibles`, `cruzados` y `concurrentes` den 0;
   (6) `hefesto:cifrado:auditar --json` para ver `v1`, `v2` y `destruidos`; (7) **antes de destruir** un tenant:
   `recifrar --tenant=` hasta `v1 = 0` para ese tenant; (8) `hefesto:cifrado:destruir-tenant <tenant> --confirmar --referencia=<contrato, ticket u orden>`
   (irreversible; la referencia es obligatoria, de formato ASCII opaco (`/^[A-Za-z0-9][A-Za-z0-9._:\/-]{0,63}$/`, nunca el tenant ni texto libre) y queda en la bitácora; antes, verificar que no hay retenciones legales
   vigentes; en producción pide repetir el tenant) y guardar **fuera de la base** la línea `DESTRUIDO` que imprime; (9)
   **reiniciar los procesos de larga vida** (Octane, Horizon, colas) después de destruir; (10) no retirar
   `APP_PREVIOUS_KEYS` mientras haya `cifrado_claves.material` envuelto con la clave anterior; (11) después de restaurar
   cualquier respaldo, volver a correr `hefesto:cifrado:destruir-tenant` para cada línea DESTRUIDO registrada desde la
   fecha del respaldo.
3. **`docs/privacidad/modulo.md`:** sección nueva `## Borrado criptográfico por tenant`, antes de «Límites declarados»,
   con: el formato `hfs2`, `cifrado_claves`, cómo declarar la columna (asignando primero el tenant, R8), el resolutor (con la frase literal «una columna por_tenant sin resolutor enlazado falla al escribir», la excepción `TenantNoResuelto` y que un modelo sin tenant no declara `por_tenant`), los comandos con sus códigos de
   salida (0, 1, 2, tal como la Decisión 8 y 9; `recifrar` sale 1 también si hay `sin_tenant`; `destruir-tenant` con `--referencia=` obligatoria y de formato ASCII opaco, el aviso de retenciones
   legales, la línea `DESTRUIDO` y la instrucción de reiniciar los procesos de larga vida), la tabla `cifrado_tenants`, el evento `cifrado.tenant_destruido` con su `ref` (HMAC-SHA256 con la
   clave de la app) y la regla de que lleva `referencia`, `claves_destruidas` y `retencion_respaldos_dias` pero **no** el tenant,
   `auditar` y los estados `pendiente_respaldos` y `completo`, la excepción `DatoDestruido` y el evento
   `DatoDestruidoLeido`, y el costo de rendimiento (una consulta y un descifrado de la KEK por valor v2 leído; sin
   caché a propósito). **En la sección «Límites declarados»** (`## Límites declarados (leer antes de adoptar)`) se agregan
   los cuatro límites del borrador: los respaldos conservan el `material` hasta que vencen (**completo a los 30 días**);
   la KEK es la clave de la app; los datos que ya salieron (exportaciones, correos, logs) no se borran; los índices
   ciegos o hashes derivados del dato en claro siguen ahí. Se agregan también, con estas palabras: «restaurar un respaldo anterior reactiva las claves destruidas» y
   «después de restaurar cualquier respaldo, volver a correr `hefesto:cifrado:destruir-tenant` para cada línea DESTRUIDO
   registrada desde la fecha del respaldo»; «un proceso que ya tenía la clave en memoria puede descifrar hasta reiniciarse»
   con la instrucción de «reiniciar los procesos de larga vida»; que la garantía es solo sobre **datos en reposo**; y «la
   destrucción por tenant no reemplaza el flujo ARCOP de supresión por titular; antes de destruir, el responsable verifica
   que no hay obligaciones legales de conservación». Y en «Comandos» (`## Comandos`) las dos líneas
   `php artisan hefesto:cifrado:destruir-tenant <tenant> --confirmar --referencia=<ref>` y `php artisan hefesto:cifrado:recifrar
   --modelo='App\Models\Ficha' --json`. Debe decir, literalmente, «los valores v1 siguen legibles con la clave de la app».
4. **`stubs/privacidad/eipd.md`:** una fila nueva en la tabla de la sección 4 (riesgos) para «Datos personales
   recuperables tras una solicitud de supresión de un tenant completo»: medida mitigadora = borrado criptográfico por
   tenant (`hfs2`, `hefesto:cifrado:destruir-tenant`), evidencia = evento `cifrado.tenant_destruido` y
   `hefesto:cifrado:auditar --json`; con los límites declarados (respaldos, **completo a los 30 días**; KEK = clave de
   la app; datos fuera del sistema; índices ciegos; v1 sin recifrar; el `tenant` queda en claro en `cifrado_claves`, que
   debe ser opaco; el borrado físico no está garantizado por el motor; restaurar un respaldo anterior reactiva las claves destruidas,
   con el procedimiento «después de restaurar cualquier respaldo, volver a correr `hefesto:cifrado:destruir-tenant` para
   cada línea DESTRUIDO registrada desde la fecha del respaldo»; la garantía es solo sobre datos en reposo y un proceso que
   ya tenía la clave en memoria puede descifrar hasta reiniciarse; y la destrucción por tenant no reemplaza el flujo ARCOP
   de supresión por titular: antes de destruir, el responsable verifica que no hay obligaciones legales de conservación).
   Y una viñeta en la sección 5.1. Y, debajo de la tabla de riesgos, un apartado `### Aplicabilidad legal de la destrucción
   por tenant (la completa el responsable)` (el título va en una sola línea física) con cuatro campos para llenar: (a) **quién determina** la base de licitud de
   la supresión o de la retención (el responsable del tratamiento, no el paquete); (b) **excepciones legales de
   conservación** que aplican a ese tenant (tributarias, laborales, judiciales u otras), con su fuente; (c) si el
   tratamiento requiere una **evaluación de impacto previa** según la Ley 21.719, y dónde está; (d) la **evidencia** del
   proceso: la `--referencia` usada, la línea `DESTRUIDO` guardada fuera de la base y el evento
   `cifrado.tenant_destruido`. El apartado dice literalmente: «El comando no constituye por sí solo cumplimiento de la Ley
   21.719: la decisión de suprimir y su base legal son del responsable». No se citan números de artículo.

**Verificación:** los `grep` del CHANGELOG corren solo sobre la sección `[Sin publicar]`, y los de los otros archivos
buscan literales que solo puede traer este cambio:
`bash $S/verificar.sh crypto-shredding 4 'U=$(awk "/^## \[Sin publicar\]/{f=1;next}/^## \[/{f=0}f" CHANGELOG.md) && echo "$U" | grep -qF "Borrado criptográfico por tenant" && echo "$U" | grep -qF "cifrado_claves" && echo "$U" | grep -qF "hefesto:cifrado:destruir-tenant" && echo "$U" | grep -qF "hefesto:cifrado:recifrar" && echo "$U" | grep -qF "hefesto.cifrado.retencion_respaldos_dias" && echo "$U" | grep -qF "DatoDestruido" && echo "$U" | grep -qF "TenantCruzadoException" && echo "$U" | grep -qF "hfs2:" && echo "$U" | grep -qF "Requiere migrate" && echo "$U" | grep -qF "completo a los 30 días" && echo "$U" | grep -qF "pendiente_respaldos" && echo "$U" | grep -qF "Sin cambios incompatibles" && ! echo "$U" | grep -qF "**Rompe:**" && grep -qF "## De 0.4.0 a 0.5.0" UPGRADING.md && grep -qF "ResolutorDeTenant" UPGRADING.md && grep -qF "una columna por_tenant sin resolutor enlazado falla al escribir" UPGRADING.md && grep -qF "una columna por_tenant sin resolutor enlazado falla al escribir" docs/privacidad/modulo.md && echo "$U" | grep -qF "TenantNoResuelto" && grep -qF "TenantNoResuelto" UPGRADING.md && grep -qF "EncryptedSeguro::POR_TENANT" UPGRADING.md && grep -qF "hefesto:cifrado:recifrar" UPGRADING.md && grep -qF "APP_PREVIOUS_KEYS" UPGRADING.md && grep -qF "asignando el tenant antes que el dato" UPGRADING.md && grep -qF "## Borrado criptográfico por tenant" docs/privacidad/modulo.md && grep -qF "hefesto:cifrado:destruir-tenant" docs/privacidad/modulo.md && grep -qF "cifrado.tenant_destruido" docs/privacidad/modulo.md && grep -qF "retencion_respaldos_dias" docs/privacidad/modulo.md && grep -qF "completo a los 30 días" docs/privacidad/modulo.md && grep -qF "pendiente_respaldos" docs/privacidad/modulo.md && grep -qF "siguen legibles con la clave de la app" docs/privacidad/modulo.md && grep -qF "HMAC-SHA256" docs/privacidad/modulo.md && grep -qF "DatoDestruidoLeido" docs/privacidad/modulo.md && grep -qF "índices ciegos" docs/privacidad/modulo.md && grep -qF "cifrado.tenant_destruido" stubs/privacidad/eipd.md && grep -qF "hefesto:cifrado:destruir-tenant" stubs/privacidad/eipd.md && grep -qF "completo a los 30 días" stubs/privacidad/eipd.md && grep -qF "hfs2" stubs/privacidad/eipd.md && grep -qF "índices ciegos" stubs/privacidad/eipd.md && grep -qF "KEK" stubs/privacidad/eipd.md && echo "$U" | grep -qF "restaurar un respaldo anterior reactiva las claves destruidas" && echo "$U" | grep -qF "un proceso que ya tenía la clave en memoria puede descifrar hasta reiniciarse" && echo "$U" | grep -qF "cifrado_tenants" && echo "$U" | grep -qF "DESTRUIDO" && echo "$U" | grep -qF -e "--referencia" && grep -qF "después de restaurar cualquier respaldo, volver a correr" UPGRADING.md && grep -qF "reiniciar los procesos de larga vida" UPGRADING.md && grep -qF "cifrado_tenants" UPGRADING.md && grep -qF -e "--referencia" UPGRADING.md && grep -qF "después de restaurar cualquier respaldo, volver a correr" docs/privacidad/modulo.md && grep -qF "restaurar un respaldo anterior reactiva las claves destruidas" docs/privacidad/modulo.md && grep -qF "un proceso que ya tenía la clave en memoria puede descifrar hasta reiniciarse" docs/privacidad/modulo.md && grep -qF "reiniciar los procesos de larga vida" docs/privacidad/modulo.md && grep -qF "destrucción por tenant no reemplaza el flujo ARCOP de supresión por titular" docs/privacidad/modulo.md && grep -qF "datos en reposo" docs/privacidad/modulo.md && grep -qF "DESTRUIDO" docs/privacidad/modulo.md && grep -qF "cifrado_tenants" docs/privacidad/modulo.md && grep -qF -e "--referencia" docs/privacidad/modulo.md && grep -qF "después de restaurar cualquier respaldo, volver a correr" stubs/privacidad/eipd.md && grep -qF "restaurar un respaldo anterior reactiva las claves destruidas" stubs/privacidad/eipd.md && grep -qF "destrucción por tenant no reemplaza el flujo ARCOP de supresión por titular" stubs/privacidad/eipd.md && grep -qF "datos en reposo" stubs/privacidad/eipd.md && grep -qF "### Aplicabilidad legal de la destrucción por tenant (la completa el responsable)" stubs/privacidad/eipd.md && grep -qF "El comando no constituye por sí solo cumplimiento de la Ley 21.719: la decisión de suprimir y su base legal son del responsable" stubs/privacidad/eipd.md && grep -qF "completo significa que venció el plazo de retención configurado, no que se comprobó la eliminación de los respaldos" docs/privacidad/modulo.md && grep -qF "completo significa que venció el plazo de retención configurado, no que se comprobó la eliminación de los respaldos" stubs/privacidad/eipd.md && grep -qF "evidencia de la política efectiva de retención de respaldos" stubs/privacidad/eipd.md && grep -qF "un tenant de menos de 4 caracteres pegado a otro texto, como" docs/privacidad/modulo.md'`

**Commit:**
`git -c core.fsmonitor=false commit -m "Documentar el borrado criptográfico por tenant (0.5.0)" --only -- CHANGELOG.md UPGRADING.md docs/privacidad/modulo.md stubs/privacidad/eipd.md`

## Verificación final

La suite completa del paquete tiene tests saltados que ya existen en la base (los de motor en
`tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php` y `PublicacionConcurrenteEnMariaDbTest.php`): **no** se corre
local con `--fail-on-skipped`. Local se corren los archivos de este carril, que no tienen ningún skip.

- Focal, todo el carril y su regresión:
  `bash $S/verificar.sh crypto-shredding final '~/bin/carga-segura cs-final -- vendor/bin/pest --colors=never --fail-on-incomplete --fail-on-skipped tests/Cifrado tests/Casts tests/Console'`
- PHPStan:
  `bash $S/verificar.sh crypto-shredding final '~/bin/carga-segura cs-final-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress'`
- Pint:
  `bash $S/verificar.sh crypto-shredding final '~/bin/carga-segura cs-final -- vendor/bin/pint --test'`
- `composer audit`:
  `bash $S/verificar.sh crypto-shredding final '~/bin/carga-segura cs-final -- composer audit --no-dev --format=plain'`
- Escáneres estáticos sobre el diff (salida 1 = hallazgo alto, se corrige):
  `bash $S/verificar.sh crypto-shredding final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh crypto-shredding final 'universal-pattern-detector --with-semgrep .'`.
- **CI remota (la corre el arquitecto, no el constructor).** Con el commit publicado en una rama de PR en borrador, con
  `ci-github.sh`; los jobs SQLite, `test-mariadb` y `test-pgsql` de `ci.yml` tienen que quedar en verde. Skips por job:
  **base de `origin/develop` + 0** (este carril no declara ningún skip). La base se lee con
  `bash $S/verificar.sh crypto-shredding final 'RUN=$(gh run list --workflow ci.yml --branch develop --status success --commit "$(git merge-base HEAD origin/develop)" --limit 1 --json databaseId --jq ".[0].databaseId") && test -n "$RUN" && L=$(gh run view "$RUN" --log | sed "s/\x1b\[[0-9;]*m//g" | grep -E "Tests:[[:space:]]+[0-9]" | cut -f1,3) && echo "$L" && test "$(echo "$L" | wc -l)" -ge 3'`
  y el run del PR con el mismo comando sustituyendo la selección por `--commit "$(git rev-parse HEAD)"`. La comparación la hace un script del arquitecto que no se edita ni se commitea:
  `bash $S/verificar.sh crypto-shredding final 'bash .superpowers/minimax/crypto-shredding/check-skips.sh "$(git merge-base HEAD origin/develop)" "$(git rev-parse HEAD)"'`.
  Para cada job toma el número `skipped` del resumen `Tests:` de Pest (0 si no aparece) y sale 0 solo si hay al menos 3
  jobs y cada uno tiene los mismos skipped que la base. Como los criterios de motor no declaran skip, un criterio de
  MariaDB o PostgreSQL que quedara en skipped sube el número de su job y el script falla. Los criterios de
  motor (colación `utf8mb4_bin` y tenants `Acme`/`acme`, el índice único y la pérdida de carrera, el candado por tenant con su `for update` (T1.23, T2.29, T3.23), los
  `UPDATE` de la destrucción) tienen que **correr** en MariaDB y PostgreSQL, no quedar en skipped. Lo comprueba el arquitecto en el log
  del job.

## Límites declarados (van a docs, a la EIPD y al CHANGELOG)

- **Respaldos:** conservan el `material` de la clave hasta que vencen. El borrado criptográfico de un tenant es completo
  a los 30 días de `destruida_en` (D2); `auditar` lo informa por clave.
- **La KEK es la clave de la app:** quien la tiene, junto con un respaldo anterior a la destrucción, recupera la DEK.
- **Los datos que ya salieron del sistema** (exportaciones, correos, logs) no se borran con esto.
- **Índices ciegos o hashes** derivados del dato en claro siguen ahí. No hay índice ciego del RUT en el paquete; si una
  app lo tiene, debe borrarlo aparte.
- **Los valores v1 no se destruyen** (R5): hay que recifrar antes.
- **Rotar `APP_KEY`** exige conservar la clave anterior en `APP_PREVIOUS_KEYS` mientras haya `material` envuelto con ella.
- **Tenant en claro en `cifrado_claves` y `cifrado_tenants`** (identificador opaco) y **`ref` de la bitácora ligado a la `APP_KEY` vigente**.
- **El motor puede conservar versiones anteriores** (undo, WAL, binlog) de las filas sobrescritas; la garantía descansa
  en la KEK y en el vencimiento de los respaldos, no en el borrado físico.
- **El tenant se resuelve al asignar** el atributo (R8): hay que asignar primero el tenant; si no, se lanza
  `TenantNoResuelto` y no se escribe nada. Una columna `por_tenant` sin resolutor enlazado falla al escribir.
- **Respaldo anterior restaurado:** restaurar un respaldo anterior reactiva las claves destruidas (el borrado criptográfico
  no sobrevive a la restauración). Procedimiento: `destruir-tenant` imprime una línea `DESTRUIDO <tenant> <key_ids> <fecha
  ISO>` que el operador guarda **fuera de la base**; después de restaurar cualquier respaldo, volver a correr
  `hefesto:cifrado:destruir-tenant` para cada línea DESTRUIDO registrada desde la fecha del respaldo.
- **Solo datos en reposo:** un proceso que ya tenía la clave en memoria puede descifrar hasta reiniciarse. Después de
  destruir hay que reiniciar los procesos de larga vida (Octane, Horizon, colas).
- **No reemplaza el flujo ARCOP:** la destrucción por tenant no reemplaza el flujo ARCOP de supresión por titular; antes de
  destruir, el responsable verifica que no hay obligaciones legales de conservación. Por eso `--referencia=` es obligatoria
  y queda en la bitácora.

## Objeciones rechazadas (con razón escrita)

- **Bloquear la lectura y la destrucción mientras queden valores v1** (crítica de otra casa del 9-dic, objeción 1). El
  arquitecto lo rechaza. Leer v1 es lo que permite migrar: sin eso, todo dato previo a 0.5.0 sería ilegible hasta
  correr `recifrar`. Además, `destruir-tenant` no conoce los modelos del adoptante, así que no puede contar sus v1. Lo
  que el plan sí garantiza: escribir ya nunca produce v1 (TenantNoResuelto); `destruir-tenant` imprime siempre la
  advertencia de que los v1 siguen legibles y manda a correr antes `recifrar --tenant=<tenant>`; y `recifrar` sale 1
  mientras quede un `sin_tenant` o un `sin_proteger`. El procedimiento documentado exige `recifrar --tenant=<tenant>` con
  salida 0 antes de destruir. La garantía es solo sobre `hfs2` y así se declara.

## Fuera de alcance

- Un opt-out para cifrar en v1 cuando el tenant no se resuelve: no existe en 0.5.0 (un modelo sin tenant no declara
  `por_tenant`).
- Migrar el portal y recordatorios del cast local al del paquete: un carril por app, después de la 0.5.0.
- Multitenancy en el scaffold.
- Borrar respaldos.
- Un adaptador de KMS (D3): la interfaz `AlmacenDeClaves` queda, sin adaptador.
- Reenvolver el `material` de `cifrado_claves` con la `APP_KEY` nueva tras rotarla (carril aparte).
- Un comando para rotar claves: la rotación es la API `AlmacenDeClaves::rotar()`, documentada.
- Migrar `Privacidad\CifradoCast` (texto libre del módulo) a claves por tenant.
- Integrar `destruir-tenant` con `Supresiones::aplicar()`: la supresión es por titular y esto es por tenant.
- Reiniciar automáticamente los procesos de larga vida: el comando solo lo indica.
- Un mecanismo que reaplique solo las destrucciones tras restaurar un respaldo: el operador lo hace con las líneas
  `DESTRUIDO` guardadas.
- Hacer `git push`, abrir el PR, mergear a `develop` o a `main`, crear tags o publicar la versión: lo hace el
  arquitecto o el publicador después de la revisión.
- Docker (no hay `## Docker permitido`: las suites de MariaDB y PostgreSQL corren en GitHub).
- Editar `plan.md`, `plan-borrador.md`, `verificacion.txt` (solo se anexa con `verificar.sh`) o el arnés.

## Sellado

Sellado con crítica externa: `/home/cesar/ai-worktrees/hefesto-laravel-shared-crypto-shredding/.superpowers/minimax/crypto-shredding/critica-otra-casa.md`. La hace Copilot cuenta 2 sobre esta versión del plan. César autorizó esta mecánica de forma temporal (vía dev-8e, 6-dic): `ARQ_CRITICA_PLAN=0` solo se usa si esa crítica no trae objeciones de fondo.

PLAN_LISTO
