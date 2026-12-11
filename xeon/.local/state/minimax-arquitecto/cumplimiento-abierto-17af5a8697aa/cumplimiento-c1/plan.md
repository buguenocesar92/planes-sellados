# Plan cumplimiento-c1 — bitácora sellada: forma canónica, cadena por inquilino, inmutabilidad en base y verificación con punto de rotura

Repo `~/Dev/personal/cumplimiento-abierto` · rama `feature/cumplimiento-c1`, creada desde `develop` **con C0 ya integrado**.
**Depende de `cumplimiento-c0`:** no se construye hasta que C0 esté aprobado e integrado (usa su `composer.json`,
`tests/TestCase.php`, `tests/Soporte/ConexionDePrueba.php`, la guardia, el flujo de CI y la caja). Este plan se
selló antes de construir C0: **al crear la rama hay que volver a sellarlo** para que `base.txt` apunte al
`develop` que ya trae C0, y correr entonces los comandos `--rojo`.
Spec: `~/ai-worktrees/hefesto-cumplimiento-spec/docs/superpowers/specs/2026-11-29-modulo-cumplimiento-design.md`
(commit 6d8c27b; §6.2, §9.1, §10 carril C1, §11 criterios 2, 6, 7 y 8).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

**Sala limpia.** El contrato es este plan. La construcción corre dentro de la caja de C0
(`privado/sala-limpia/caja.sh <repo> -- …`); el constructor no abre nada fuera del repo y no recibe ninguna
fuente. Si algo no cuadra, se anota en `bloqueo.md`.

## Diagnóstico

- Tras C0 el repo tiene el esqueleto del paquete y **ninguna** tabla, migración ni clase de dominio:
  `database/migrations/` solo trae `.gitkeep` y `src/` solo `ProveedorDeCumplimiento.php`.
- La bitácora es la base de todo lo demás (firma C2, ARCOP C4, evidencia C5, incidentes C6): cada operación del
  módulo asienta en ella dentro de su propia transacción. Lo que este carril fija —forma canónica, eslabón,
  tablas— **no se puede cambiar después** sin romper cadenas ya escritas; por eso lleva vectores dorados.
- **Diseño comprobado por el arquitecto el 29-nov, sobre SQLite 3.46, MariaDB 11.8.9 y Postgres 17** (con
  sentencias sueltas, no con el código de este carril):
  - Los ocho triggers de §Contrato se crean y se comportan igual en los tres motores: rechazan `UPDATE` y
    `DELETE` de asientos, la inserción de un asiento que no enlaza con la cabeza de **su** inquilino, la cabeza
    que no nace en la génesis, la cabeza que no avanza exactamente al asiento siguiente y el borrado de cabezas.
  - **`TRUNCATE`:** en Postgres lo rechaza un trigger de sentencia. **En MariaDB no existe trigger de
    `TRUNCATE`** (se ejecutó y vació la tabla): ahí la única defensa es que el rol de la aplicación no tenga el
    privilegio `DROP`. Con los permisos de §Contrato, en ambos motores el rol asienta normalmente y se le niega
    `UPDATE`, `DELETE`, `TRUNCATE`, `DROP TRIGGER`, `ALTER TABLE`, `DROP TABLE` y `CREATE TABLE`.
  - El algoritmo de anexado de §Contrato (leer la cabeza con bloqueo; si no existe, crearla e intentar de
    nuevo) dejó **cadenas lineales de 100 asientos con 20 procesos a la vez**, incluida la carrera de
    nacimiento del inquilino. En MariaDB hubo 26 reintentos por interbloqueo en 200 inserciones y ninguno pasó
    de 10 intentos; en Postgres, cero. Por eso la transacción reintenta hasta 10 veces.
  - `migrate:fresh` en Postgres borra las tablas pero **no las funciones**: las funciones de trigger se crean
    con `CREATE OR REPLACE FUNCTION`.
- `json_encode` de PHP con `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_LINE_TERMINATORS`
  produce exactamente los bytes de la forma canónica de §Contrato una vez ordenadas las claves (comprobado en
  los casos de los vectores, incluidos `U+007F` y `U+2028` literales). El constructor puede apoyarse en eso o
  escribir el codificador a mano; lo que manda son los vectores.
- **Vectores dorados: los calculó el arquitecto** con una implementación de referencia independiente y están
  junto a este plan, en `.superpowers/minimax/cumplimiento-c1/vectores-bitacora-v1.json` (6499 bytes, solo
  ASCII, sha256 `66bb383d9f3721c62bfd8c1ee9b3da1eefe76747bdc674c461aa37e591a5c37c`). **No se regeneran ni se
  editan**: se copian byte a byte a `resources/vectores/bitacora-v1.json`. Si la implementación no los
  reproduce, está mal la implementación.
- Con una colación que no distingue mayúsculas, dos inquilinos `Acme` y `acme` compartirían cadena: el
  identificador de inquilino se restringe a minúsculas.
- En MariaDB toda sentencia DDL confirma la transacción en curso. Los tests que quitan y reponen triggers no
  pueden ir dentro de una transacción de prueba: los tests de base de este carril usan `DatabaseMigrations`
  (migran de cero en cada caso), no `RefreshDatabase`.
- Límite que queda y que se documenta, no se disimula: **sin ancla externa (C2), quien controle la base con
  privilegios de administración puede quitar los triggers y reescribir la cola de la cadena y su cabeza de forma
  coherente, y la verificación no lo nota.** Hay un test que lo deja escrito.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí: Strategy**, solo para las sentencias de trigger por motor.
- Patrón: Strategy. `TriggersDeBitacora` instala y retira los mismos ocho triggers con SQL distinto en tres
  motores (SQLite, MariaDB, Postgres): una interfaz `SentenciasDeMotor` con una implementación por motor,
  elegida por el nombre del driver.
- Regla de conveniencia: conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas, o hay un mapa
  de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta. Aquí son tres motores y cada rama
  son ocho sentencias.
- Enlace oficial: https://refactoring.guru/es/design-patterns/strategy
- Lo demás no lleva patrón: la forma canónica es una función pura, la bitácora tiene una sola implementación
  (la interfaz `Bitacora` existe para que los carriles siguientes la reciban por contrato, no por variantes) y el
  verificador es un recorrido.

## Contrato (nombres exactos)

### Forma canónica (`CumplimientoAbierto\Canonico`)

```php
final class ValorNoCanonico extends \InvalidArgumentException {}
final class FormaCanonica {
    public const int PROFUNDIDAD_MAXIMA = 8;
    public const int ENTERO_MAXIMO = 9007199254740991;          // 2^53 - 1
    /** @throws ValorNoCanonico */
    public static function codificar(mixed $valor): string;
}
```

Reglas (`docs/bitacora.md` las repite en prosa; cualquier otra implementación tiene que dar los mismos bytes):
1. **Tipos admitidos:** cadena, entero y arreglo. Se rechazan `float` (también `1.0`), `bool`, `null`, objetos y
   recursos.
2. **Entero:** entre `-ENTERO_MAXIMO` y `ENTERO_MAXIMO`; en decimal, sin ceros a la izquierda.
3. **Cadena:** tiene que ser UTF-8 válido; se normaliza a NFC (`\Normalizer::normalize(…, \Normalizer::FORM_C)`)
   y se escribe entre comillas dobles con estos escapes y ningún otro: `\"`, `\\`, `\b`, `\f`, `\n`, `\r`, `\t`,
   y los demás caracteres menores que `U+0020` como `\u00xx` con hexadecimal en minúsculas. Todo lo demás va
   literal en UTF-8, incluidos `/`, `U+007F` y `U+2028`.
4. **Arreglo vacío:** siempre `{}`. No existen listas vacías (se omite la clave).
5. **Lista** (`array_is_list` y no vacía): `[v1,v2,…]`, en su orden.
6. **Mapa** (cualquier otro arreglo): todas las claves son cadenas que casan `/^[a-z][a-z0-9_]{0,63}$/D` (una
   clave entera u otra forma se rechaza); se escribe `{"k1":v1,"k2":v2,…}` con las claves **ordenadas por bytes**
   (`sort(…, SORT_STRING)`).
7. Sin espacios ni saltos entre elementos. Un valor dentro de más de `PROFUNDIDAD_MAXIMA` contenedores se rechaza.
8. El mensaje de `ValorNoCanonico` dice qué regla falló y **nunca** repite el valor.

### Dominio (`CumplimientoAbierto\Bitacora`; todo `final`, `declare(strict_types=1)`)

```php
final class DatoDeBitacoraInvalido extends \InvalidArgumentException {}

final readonly class Inquilino {                     // identificador opaco; /^[a-z0-9][a-z0-9_-]{0,63}$/D
    public string $id;
    public static function de(string $id): self;     // DatoDeBitacoraInvalido('inquilino: identificador no válido.')
}

final readonly class AsientoNuevo {                  // lo que pide quien asienta; valida en el constructor
    public const int METADATOS_BYTES_MAX = 4096;
    /** @param array<string, mixed> $metadatos */
    public function __construct(public string $tipo, public string $actor, public string $objeto, public array $metadatos = []);
}

final readonly class Asiento {                       // un asiento ya sellado
    public const int VERSION = 1;
    /** @param array<string, mixed> $metadatos */
    public function __construct(public string $inquilino, public int $secuencia, public int $version,
        public string $instante, public string $tipo, public string $actor, public string $objeto,
        public array $metadatos, public string $hashAnterior, public string $hash);
    public function canonico(): string;              // FormaCanonica del mapa de ocho claves de abajo
}

final class Eslabon {
    public const string GENESIS = '0000000000000000000000000000000000000000000000000000000000000000';
    public const string SEPARADOR = "\n";
    public static function hash(string $hashAnterior, string $canonico): string;   // sha256 hex en minúsculas
}

interface Bitacora {
    public function asentar(Inquilino $inquilino, AsientoNuevo $asiento): Asiento;
}

final class BitacoraEnBase implements Bitacora {
    public const int INTENTOS = 10;
    public function __construct(\Illuminate\Database\ConnectionInterface $base, \Psr\Clock\ClockInterface $reloj);
}

final class RelojDelSistema implements \Psr\Clock\ClockInterface { public function now(): \DateTimeImmutable; } // UTC

enum MotivoDeRotura: string {
    case FaltaAsiento = 'falta_asiento';
    case EnlaceRoto = 'enlace_roto';
    case AsientoIlegible = 'asiento_ilegible';
    case HashNoCoincide = 'hash_no_coincide';
    case CabezaAusente = 'cabeza_ausente';
    case CabezaNoCoincide = 'cabeza_no_coincide';
}

final readonly class ResultadoDeVerificacion {
    public function __construct(public bool $integra, public int $asientos,       // asientos verificados sin rotura
        public ?int $primeraSecuenciaRota = null, public ?MotivoDeRotura $motivo = null);
}

final class VerificadorDeCadena {
    public const int LOTE = 100;
    public function __construct(\Illuminate\Database\ConnectionInterface $base);
    public function verificar(Inquilino $inquilino): ResultadoDeVerificacion;
    /** @return list<string> identificadores con cabeza o con asientos, en orden; tal como están en la base */
    public function inquilinos(): array;
}
```

**Validación de `AsientoNuevo`** (lanza `DatoDeBitacoraInvalido`; el mensaje nombra el campo y **nunca** el valor):
- `tipo`: `/^[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)*$/D` y hasta 64 caracteres → si no, `asiento: tipo no es válido.`
- `actor` y `objeto`: referencia opaca `/^[a-z][a-z0-9_]{0,31}:[A-Za-z0-9_-]{1,95}$/D` → `asiento: actor no es válido.` /
  `asiento: objeto no es válido.`
- `metadatos`: es `[]` o un **mapa** (una lista en la raíz no vale) y `FormaCanonica::codificar(['metadatos' =>
  $metadatos])` lo acepta (se valida **envuelto**, como va dentro del asiento: así la profundidad cuenta desde
  donde de verdad queda y `asentar` nunca recibe algo que después no puede sellar) → si no,
  `asiento: metadatos no es válido.`; **toda cadena
  hoja**, a cualquier profundidad, casa `/^[A-Za-z0-9_.:-]{1,128}$/D` y **no** casa
  `/^\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]$/D` (forma de RUT) → si no, `asiento: metadatos.<ruta> no es un valor tipificado.`
  (`<ruta>` son las claves separadas por punto, con el índice en las listas: `metadatos.conteo.alta`,
  `metadatos.reglas.1`); su forma canónica mide hasta `METADATOS_BYTES_MAX` bytes → si no,
  `asiento: metadatos supera 4096 bytes.`
  Con esto un asiento solo puede llevar huellas, códigos y referencias: ni texto libre, ni correos, ni RUT.
  No es una prueba de ausencia de datos personales: `docs/bitacora.md` lo dice.

**Forma canónica de un asiento** (`Asiento::canonico()`): el mapa
`{actor, inquilino, instante, metadatos, objeto, secuencia, tipo, version}` (ocho claves; `metadatos` es el mapa
anidado; `secuencia` y `version` son enteros). **Eslabón:** `hash = sha256(hash_anterior . "\n" . canonico)`, en
hexadecimal en minúsculas; el primer asiento de un inquilino tiene `hash_anterior = GENESIS` y `secuencia = 1`.
**Instante:** el del reloj, en UTC, con formato `Y-m-d\TH:i:s.u\Z` (27 caracteres, microsegundos siempre).

### Tablas (`database/migrations/2026_11_29_000001_crear_bitacora.php`; nombres en `Base\Tablas`)

| Tabla | Columnas |
|---|---|
| `bitacora_cabezas` | `inquilino_id` `string(64)` **clave primaria** · `secuencia` `unsignedBigInteger` · `hash` `char(64)` |
| `bitacora_asientos` | `inquilino_id` `string(64)` · `secuencia` `unsignedBigInteger` · `version` `unsignedSmallInteger` · `instante` `char(27)` · `tipo` `string(64)` · `actor` `string(128)` · `objeto` `string(128)` · `metadatos` `text` (la forma canónica del mapa) · `hash_anterior` `char(64)` · `hash` `char(64)` · **clave primaria `(inquilino_id, secuencia)`** |

Sin `id` autoincremental, sin `timestamps`, sin `softDeletes`. `up()` crea las tablas y llama a
`TriggersDeBitacora::instalar`; `down()` llama a `retirar` y borra las tablas. Tablas y triggers van en la
**misma** conexión: la de `config('cumplimiento.bitacora.conexion')` (nula ⇒ la conexión por omisión), con
`Schema::connection(…)` y `DB::connection(…)`.

### Inmutabilidad en base (`CumplimientoAbierto\Bitacora\Base`)

```php
final class Tablas { public const string ASIENTOS = 'bitacora_asientos'; public const string CABEZAS = 'bitacora_cabezas'; }
final class MensajesDeTrigger {                       // ASCII; el test los busca en el mensaje de la excepción
    public const string ASIENTO_NO_SE_MODIFICA = 'bitacora: los asientos no se modifican';
    public const string ASIENTO_NO_SE_BORRA    = 'bitacora: los asientos no se borran';
    public const string ASIENTO_NO_ENLAZA      = 'bitacora: el asiento no enlaza con la cabeza de su inquilino';
    public const string CABEZA_NACE_EN_GENESIS = 'bitacora: una cabeza nace en la genesis';
    public const string CABEZA_SOLO_AVANZA     = 'bitacora: la cabeza solo avanza al asiento siguiente';
    public const string CABEZA_NO_SE_BORRA     = 'bitacora: las cabezas no se borran';
    public const string NO_SE_TRUNCA           = 'bitacora: las tablas de la bitacora no se truncan';
}
interface SentenciasDeMotor {                         // Strategy
    /** @return list<string> */ public function instalar(): array;
    /** @return list<string> */ public function retirar(): array;
}
final class SentenciasSqlite implements SentenciasDeMotor {}
final class SentenciasMariadb implements SentenciasDeMotor {}
final class SentenciasPgsql implements SentenciasDeMotor {}
final class TriggersDeBitacora {             // recibe Connection (no la interfaz): getDriverName() solo existe ahí
    public static function instalar(\Illuminate\Database\Connection $base): void;
    public static function retirar(\Illuminate\Database\Connection $base): void;   // idempotente
}
```

`TriggersDeBitacora` elige por `getDriverName()`: `sqlite`, `mariadb`, `pgsql`. Cualquier otro (también `mysql`,
que no se prueba) → `\RuntimeException('bitacora: motor no soportado.')`.

Los ocho triggers (nombre exacto; en Postgres cada uno llama a la función `<nombre>_fn`, creada con
`CREATE OR REPLACE FUNCTION`; todos `BEFORE`, por fila salvo los de `TRUNCATE`):

| Trigger | Tabla y evento | Rechaza con… | Cuando |
|---|---|---|---|
| `bitacora_asientos_bu` | asientos, `UPDATE` | `ASIENTO_NO_SE_MODIFICA` | siempre |
| `bitacora_asientos_bd` | asientos, `DELETE` | `ASIENTO_NO_SE_BORRA` | siempre |
| `bitacora_asientos_bi` | asientos, `INSERT` | `ASIENTO_NO_ENLAZA` | no existe una cabeza con `inquilino_id = NEW.inquilino_id`, `secuencia = NEW.secuencia - 1` y `hash = NEW.hash_anterior` |
| `bitacora_cabezas_bi` | cabezas, `INSERT` | `CABEZA_NACE_EN_GENESIS` | `NEW.secuencia <> 0` o `NEW.hash <> GENESIS` |
| `bitacora_cabezas_bu` | cabezas, `UPDATE` | `CABEZA_SOLO_AVANZA` | cambia `inquilino_id`, o `NEW.secuencia <> OLD.secuencia + 1`, o no existe un asiento con ese inquilino, `secuencia = NEW.secuencia` y `hash = NEW.hash` |
| `bitacora_cabezas_bd` | cabezas, `DELETE` | `CABEZA_NO_SE_BORRA` | siempre |
| `bitacora_asientos_bt` | asientos, `TRUNCATE` (**solo Postgres**, por sentencia) | `NO_SE_TRUNCA` | siempre |
| `bitacora_cabezas_bt` | cabezas, `TRUNCATE` (**solo Postgres**, por sentencia) | `NO_SE_TRUNCA` | siempre |

Forma del rechazo por motor (comprobada): SQLite `SELECT RAISE(ABORT, '<mensaje>') [WHERE NOT (…)]`; MariaDB
`SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = '<mensaje>'` (con `IF … THEN … END IF` dentro de `BEGIN … END`
cuando hay condición); Postgres `RAISE EXCEPTION '<mensaje>'` en una función `plpgsql` que, si no rechaza,
devuelve `NEW`. En **MariaDB**, la consulta `EXISTS` del trigger `bitacora_asientos_bi` sobre la cabeza termina
en `LOCK IN SHARE MODE` (lee la cabeza vigente y no la instantánea de una transacción que ya había leído;
comprobado: con eso 200 inserciones concurrentes siguen dando cadenas lineales). Las sentencias se ejecutan con
`$base->unprepared(…)`, una por llamada. Los mensajes y la
génesis entran al SQL **desde las constantes** (son literales propios, sin entrada externa).

**Rol de la aplicación** (documentación de despliegue, con test): `database/roles/mariadb.sql` y
`database/roles/pgsql.sql`, con los marcadores `{{usuario}}` y `{{base}}`, una sentencia por línea:
- MariaDB: `GRANT SELECT, INSERT ON {{base}}.bitacora_asientos TO '{{usuario}}'@'%';` y
  `GRANT SELECT, INSERT, UPDATE ON {{base}}.bitacora_cabezas TO '{{usuario}}'@'%';`
- Postgres: `GRANT USAGE ON SCHEMA public TO {{usuario}};`, `GRANT SELECT, INSERT ON bitacora_asientos TO {{usuario}};`
  y `GRANT SELECT, INSERT, UPDATE ON bitacora_cabezas TO {{usuario}};`
Nada más: sin `DELETE`, `DROP`, `ALTER`, `TRIGGER`, `TRUNCATE` ni propiedad de las tablas.

### `BitacoraEnBase::asentar` — orden exacto

Todo dentro de `$base->transaction(function () { … }, self::INTENTOS)` (reintenta ante interbloqueo cuando es la
transacción exterior; anidada en la transacción de quien llama, el interbloqueo sube y reintenta el de afuera):
1. Leer la cabeza del inquilino con bloqueo: `table(CABEZAS)->where('inquilino_id', $id)->lockForUpdate()->first()`.
2. Si no hay cabeza: `insertOrIgnore(['inquilino_id' => $id, 'secuencia' => 0, 'hash' => Eslabon::GENESIS])` y
   **volver a leerla con bloqueo**. Si sigue sin haber, `\RuntimeException('bitacora: no se pudo crear la cabeza.')`.
3. `secuencia = cabeza.secuencia + 1`; `hashAnterior = cabeza.hash`; `instante` del reloj; construir el `Asiento`
   y su `hash` con `Eslabon::hash($hashAnterior, $asiento->canonico())`.
4. Insertar la fila del asiento (`metadatos` = `FormaCanonica::codificar($metadatos)`).
5. Actualizar la cabeza `where inquilino_id = $id and secuencia = <la leída>` a la secuencia y el hash nuevos; si
   no afecta exactamente una fila, `\RuntimeException('bitacora: la cabeza cambió durante el asiento.')`.
6. Devolver el `Asiento`.

**Asentar dentro de la transacción de quien llama** (así lo usarán los carriles siguientes), cuando esa
transacción ya leyó y otra sesión asentó en medio (comprobado el 29-nov): en MariaDB 11.8 (con
`innodb_snapshot_isolation` encendido, su valor por omisión) el motor corta con «Record has changed since last
read», y en Postgres con `REPEATABLE READ`, con el estado `40001`; Laravel reconoce ambos como error de
concurrencia (`Illuminate\Database\ConcurrencyErrorDetector::causedByConcurrencyError`) y **reintenta quien
abrió la transacción exterior**. En Postgres con el aislamiento por omisión y en MariaDB con esa variable
apagada, el asiento entra. Lo que **nunca** debe salir en ese caso es `ASIENTO_NO_ENLAZA`.

Toda consulta usa parámetros enlazados; el identificador del inquilino ya viene validado por `Inquilino`.
`char(64)` en Postgres rellena con espacios: al leer `hash` se compara con `rtrim` o se convierte a cadena exacta.

### `VerificadorDeCadena::verificar` — orden exacto

Recorre los asientos del inquilino por `secuencia` ascendente **en lotes de `LOTE`** (por clave: `secuencia >`
la última vista; nunca carga la cadena entera). Lleva `esperada = 1` y `anterior = GENESIS`. Por cada fila:
1. `fila.secuencia !== esperada` → rota en `esperada`, `FaltaAsiento`.
2. `fila.hash_anterior !== anterior` → rota en `esperada`, `EnlaceRoto`.
3. `metadatos` no decodifica a un arreglo (`json_decode` asociativo con `JSON_THROW_ON_ERROR`), o
   `FormaCanonica::codificar(<decodificado>) !== <texto guardado>`, o el asiento no se puede poner en forma
   canónica → rota en `esperada`, `AsientoIlegible`.
4. `Eslabon::hash(anterior, canonico) !== fila.hash` → rota en `esperada`, `HashNoCoincide`.
5. Si pasa: `anterior = fila.hash`, `esperada++`.
En cuanto una fila rompe, devuelve `integra: false`, `asientos: esperada - 1`, esa secuencia y ese motivo.
Al terminar, con `ultima = esperada - 1`, mira la cabeza:

| Cabeza | Resultado |
|---|---|
| No hay cabeza y `ultima === 0` | íntegra, 0 asientos |
| No hay cabeza y `ultima > 0` | rota en `ultima`, `CabezaAusente` |
| `cabeza.secuencia > ultima` | **Primero se reanuda el recorrido** desde `secuencia > ultima` (alguien pudo asentar mientras se verificaba). Si la reanudación trae filas, se verifican con las mismas reglas y se vuelve a mirar la cabeza. Si no trae ninguna (faltan asientos al final): rota en `ultima + 1`, `CabezaNoCoincide` |
| `cabeza.secuencia < ultima` (hay asientos más allá de la cabeza) | rota en `cabeza.secuencia + 1`, `CabezaNoCoincide` |
| Misma secuencia y `cabeza.hash !== anterior` | rota en `ultima` (1 si `ultima === 0`), `CabezaNoCoincide` |
| Misma secuencia y mismo hash | íntegra, `ultima` asientos |

En las roturas de cabeza `asientos` es `ultima`. La comparación con la última ancla es de C2.
La cabeza se lee **después** de los asientos: como el asiento y el avance de cabeza se confirman juntos, una
cabeza leída después nunca puede quedar por detrás de asientos ya vistos salvo por manipulación; y una cabeza por
delante solo es rotura si la reanudación no encuentra las filas que faltan. Así una verificación que corre
mientras otros asientan no da una rotura falsa.

### Comando, evento y registro

- `CumplimientoAbierto\Bitacora\Eventos\CadenaRota` (`final readonly`): `__construct(public string $inquilino,
  public int $secuencia, public string $motivo)`.
- `CumplimientoAbierto\Bitacora\Consola\VerificarBitacora`, firma
  `cumplimiento:bitacora-verificar {inquilino? : Identificador del inquilino} {--todos : Verifica todas las cadenas}`.
  Exactamente uno de los dos; ambos o ninguno → mensaje `Indica un inquilino o --todos.` y **sale 2**. Un
  identificador no válido como argumento → `inquilino: identificador no válido.` y sale 2.
  Por cada cadena, una línea: `<id>: integra (<n> asientos)` o `<id>: ROTA en la secuencia <s> (<motivo>)`.
  Con `--todos` recorre `VerificadorDeCadena::inquilinos()`; un identificador de la base que `Inquilino::de`
  rechaza se informa `(inquilino ilegible): ROTA` y cuenta como rota. Por cada cadena rota despacha
  `CadenaRota`; para un identificador ilegible el evento es
  `new CadenaRota('(inquilino ilegible)', 0, 'inquilino_ilegible')` (el identificador de la base no viaja ni a
  la salida ni al evento). **Sale 0 si todas están íntegras, 1 si alguna está rota.** El comando recibe el
  `VerificadorDeCadena` del contenedor.
- `ProveedorDeCumplimiento`: registra la migración (ya carga el directorio), el comando (solo en consola) y el
  enlace `Bitacora::class` → `new BitacoraEnBase(<conexión>, new RelojDelSistema)`, y
  `VerificadorDeCadena::class` con la misma conexión. La conexión es
  `$app['db']->connection(config('cumplimiento.bitacora.conexion'))`; `config/cumplimiento.php` gana
  `'bitacora' => ['conexion' => env('CUMPLIMIENTO_BITACORA_CONEXION')]` (nulo ⇒ la conexión por omisión) y
  `.env.example` gana `CUMPLIMIENTO_BITACORA_CONEXION=` con su comentario. No se enlaza `ClockInterface` en el
  contenedor (es del anfitrión). No se programa ninguna tarea: la periodicidad la pone el anfitrión.

## Preparación (no se commitea)

- Motores de prueba levantados por quien lanza la construcción, igual que en C0 (MariaDB 11.8 en
  `127.0.0.1:33906`, Postgres 17 en `127.0.0.1:35932`, clave `pruebas`, base `cumplimiento_pruebas`). Conexión
  rechazada = bloqueo de entorno (`bloqueo.md`), no se cambia el test.
- Prefijos de los comandos de motor (los mismos de C0):
  - MariaDB: `CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas`
  - Postgres: `PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas`
- **Sin omisiones en motores reales:** las corridas de MariaDB y Postgres llevan `--fail-on-skipped`. En SQLite
  se omiten, con motivo escrito, solo los casos marcados «solo motores» (concurrencia y rol de aplicación).
- `tests/Pest.php` gana exactamente esta línea: `pest()->use(DatabaseMigrations::class)->in('Integracion/Bitacora');`
  (`Illuminate\Foundation\Testing\DatabaseMigrations`). **Sin** un segundo `extend(TestCase::class)`: la carpeta
  ya lo hereda de `->in('Integracion')` y Pest 4.7 aborta con «already uses the test case» si se repite
  (comprobado). Los tests de `tests/Unidad/` no arrancan la aplicación.
- Ayudas en `tests/Soporte/` (namespace `CumplimientoAbierto\Pruebas\Soporte`):
  - `RelojFijo implements ClockInterface`: `__construct(string $instante)`; `now()` devuelve ese instante y, si
    se llamó a `avanzar(int $microsegundos)`, lo corrido.
  - `Cadenas::sembrar(Bitacora $bitacora, string $inquilino, int $n): void` — `n` asientos de tipo
    `prueba.sembrado`, actor `sistema:sembrador`, objeto `prueba:<i>`, metadatos `['indice' => <i>]`.
  - `Manipulador::sinTriggers(\Illuminate\Database\Connection $base, \Closure $hacer): void` — `TriggersDeBitacora::retirar`,
    ejecuta, y `instalar` en un `finally`. Es lo que haría alguien con privilegios de administración.
  - `anexar.php` (guion de consola, no test): `php tests/Soporte/anexar.php <inquilino> <n>`; arma la conexión
    con `Illuminate\Database\Capsule\Manager` y `ConexionDePrueba::configuracion()`, y asienta `n` veces con
    `BitacoraEnBase` y `RelojDelSistema` (tipo `prueba.concurrente`, actor `sistema:proceso-<pid>`, objeto
    `prueba:<i>`). Sale 0, o 1 con el mensaje de la excepción.
- Datos de prueba siempre sintéticos: inquilinos `inquilino-a`, `inquilino-b`; nada con forma de dato real.

## Tarea 1 — Forma canónica y vectores dorados

Crea `src/Canonico/`, copia los vectores a `resources/vectores/bitacora-v1.json` (`cp`, sin abrirlos con un
editor) y escribe `docs/bitacora.md` (español): las ocho reglas de la forma canónica, el eslabón, la génesis, el
formato del instante y dónde están los vectores.

Test `tests/Unidad/Canonico/FormaCanonicaTest.php`:
- `hash_file('sha256', 'resources/vectores/bitacora-v1.json') === '66bb383d9f3721c62bfd8c1ee9b3da1eefe76747bdc674c461aa37e591a5c37c'`
  y es byte a byte igual a `.superpowers/minimax/cumplimiento-c1/vectores-bitacora-v1.json` si ese archivo existe.
- **Vectores `formas`** (dataset, uno por entrada; hay siete: `vacio`, `orden`, `anidado`, `escapes`, `unicode`,
  `nfc`, `limites`): `bin2hex(FormaCanonica::codificar($entrada)) === $canonico_hex` y
  `hash('sha256', codificar($entrada)) === $sha256`. El archivo se lee con
  `json_decode(…, true, 64, JSON_THROW_ON_ERROR)`.
- Casos escritos a mano (`toBe`): `codificar([])` → `{}`; `codificar(['b' => 1, 'a' => 'x', 'a_1' => -7, 'a0' => 0])`
  → `{"a":"x","a0":0,"a_1":-7,"b":1}`; `codificar(['l' => [3, 1, 2]])` → `{"l":[3,1,2]}` (una lista no se
  ordena); `codificar(['m' => []])` → `{"m":{}}`; `codificar('a/b')` → `"a/b"`; `codificar(0)` → `0`;
  `codificar(-12)` → `-12`.
- Literales: `bin2hex(codificar("a\x7fb"))` es `22617f6222`; `bin2hex(codificar("a\u{2028}b"))` es
  `2261e280a86222`; `codificar("\x01\x1f")` es `"\u0001\u001f"` (seis caracteres por escape, hexadecimal en
  minúsculas).
- NFC: `codificar("cafe\u{0301}") === codificar("caf\u{00e9}")`.
- Idempotencia: para cada vector, `codificar(json_decode(codificar($entrada), true, 64, JSON_THROW_ON_ERROR))`
  es igual a `codificar($entrada)`.
- Rechazos (dataset; cada uno lanza `ValorNoCanonico`): `1.5`, `1.0`, `null`, `true`, `false`,
  `new \stdClass`, `['a' => null]`, `['a' => 1.5]`, `['A' => 1]`, `['a-b' => 1]`, `['1a' => 1]`, `['' => 1]`,
  `['ñ' => 1]`, `[1 => 'x']`, `['a' => 1, 5 => 2]`, `str_repeat('a', 65)` como clave, `9007199254740992`,
  `-9007199254740992`, `"\xff"` y `['a' => "\xc3\x28"]`.
- Profundidad (ayuda local `anidar(mixed $valor, int $n)`: envuelve `$n` veces en `['a' => …]`): `anidar(1, 8)`
  no lanza; `anidar(1, 9)` lanza; `anidar([], 8)` no lanza y su forma canónica termina en `{}` seguido de ocho
  `}`; `anidar([], 9)` lanza (un arreglo vacío también es un valor: cuenta los contenedores que lo rodean).
- El mensaje no repite el valor: `codificar(['a' => "secreto-de-prueba\xff"])` lanza y el mensaje no contiene
  `secreto`; `codificar(['a' => 1.5])` lanza y el mensaje no contiene `1.5`; `codificar(['Clave-Rara' => 1])`
  lanza y el mensaje no contiene `Clave-Rara`.
- `docs/bitacora.md` contiene `NFC`, `GENESIS` o `génesis`, `resources/vectores/bitacora-v1.json` y `sha256`.

Verificación:
- `bash $S/verificar.sh cumplimiento-c1 1 --rojo 'vendor/bin/pest tests/Unidad/Canonico'`
- `bash $S/verificar.sh cumplimiento-c1 1 'vendor/bin/pest tests/Unidad/Canonico tests/Higiene tests/Herramientas'`

## Tarea 2 — Dominio puro: inquilino, asiento y eslabón

Crea `Inquilino`, `DatoDeBitacoraInvalido`, `AsientoNuevo`, `Asiento`, `Eslabon`, `RelojDelSistema`, la interfaz
`Bitacora` (sin implementación todavía; `Cadenas` la usa en su firma) y las ayudas `RelojFijo` y `Cadenas`.

Test `tests/Unidad/Bitacora/DominioTest.php`:
- `Inquilino::de('inquilino-a')->id === 'inquilino-a'`; valen también `a`, `0`, `a_b-1` y una cadena de 64
  caracteres. Lanzan `DatoDeBitacoraInvalido` con mensaje exacto `inquilino: identificador no válido.`: `''`,
  `'Acme'`, `'a b'`, `'-a'`, `'_a'`, `'ñandu'`, `'a.b'`, `"a'; drop table x; --"`, `"a\n"`, y una de 65 caracteres.
- `AsientoNuevo` válido: `new AsientoNuevo('arcop.solicitud_recibida', 'operador:op-7f3a', 'solicitud:s-0001',
  ['derecho' => 'acceso', 'regla_version' => 3])` no lanza; sus propiedades son las entregadas.
- Rechazos con mensaje exacto (dataset): `tipo` `''`, `'Arcop.x'`, `'arcop..x'`, `'arcop.'`, `'arcop x'`,
  `str_repeat('a', 65)` → `asiento: tipo no es válido.`; `actor` `'operador'`, `'operador:'`, `':x'`,
  `'Operador:x'`, `'operador:ana perez'`, `'operador:ana@example.com'`, `'operador:'.str_repeat('a', 96)` →
  `asiento: actor no es válido.`; los mismos en `objeto` → `asiento: objeto no es válido.`
- Metadatos, mensaje exacto: `['a' => 1.5]`, `['A' => 1]`, una lista en la raíz (`['a', 'b']`) y un mapa con un
  entero dentro de ocho mapas anidados (ya envuelto serían nueve) → `asiento: metadatos no es válido.`; con siete
  mapas anidados no lanza;
  `['nota' => 'texto libre con espacios']` → `asiento: metadatos.nota no es un valor tipificado.`;
  `['c' => ['correo' => 'ana@example.com']]` → `asiento: metadatos.c.correo no es un valor tipificado.`;
  `['reglas' => ['r1', 'no vale']]` → `asiento: metadatos.reglas.1 no es un valor tipificado.`;
  `['titular' => '12.345.678-5']` y `['titular' => '11111111-1']` → `asiento: metadatos.titular no es un valor tipificado.`;
  `['v' => str_repeat('a', 129)]` → `asiento: metadatos.v no es un valor tipificado.`; `['v' => '']` → el mismo.
  En todos, el mensaje **no** contiene el valor ofensivo (`ana@`, `12.345`, `texto libre`).
- Tamaño: metadatos con 40 claves `k00`…`k39` de valor `str_repeat('a', 128)` → `asiento: metadatos supera 4096 bytes.`;
  con 20 de esas claves no lanza.
- `Eslabon::GENESIS` son 64 ceros; `Eslabon::SEPARADOR === "\n"`;
  `Eslabon::hash(Eslabon::GENESIS, '{}') === hash('sha256', str_repeat('0', 64)."\n{}")`.
- **Vectores `cadena`** (los tres asientos del archivo, inquilino `inquilino-a`): para cada uno,
  `(new Asiento('inquilino-a', $secuencia, 1, $instante, $tipo, $actor, $objeto, $metadatos, $hash_anterior, $hash))->canonico() === $canonico`
  y `Eslabon::hash($hash_anterior, $canonico) === $hash`; el `hash_anterior` del primero es `GENESIS` y el de
  cada uno es el `hash` del anterior; el `hash` del tercero es `cadena.cabeza.hash`
  (`d7eabdacc3d5ec57803eec98a53c96bd54d05ac759a2e54d63eb2b1f13bdd914`).
- `Asiento` y `AsientoNuevo` son `final` y `readonly` (reflexión); asignar una propiedad lanza `\Error`.
- `(new RelojDelSistema)->now()->getTimezone()->getName()` es `UTC`. `RelojFijo('2026-01-01T00:00:00.000000Z')`
  devuelve ese instante y, tras `avanzar(1_250_000)`, `2026-01-01T00:00:01.250000Z` con el formato del contrato.

Verificación:
- `bash $S/verificar.sh cumplimiento-c1 2 --rojo 'vendor/bin/pest tests/Unidad/Bitacora'`
- `bash $S/verificar.sh cumplimiento-c1 2 'vendor/bin/pest tests/Unidad tests/Higiene tests/Herramientas'`

## Tarea 3 — Tablas e inmutabilidad en base, en los tres motores

Crea la migración, `Base\Tablas`, `Base\MensajesDeTrigger`, `Base\SentenciasDeMotor` con sus tres
implementaciones, `Base\TriggersDeBitacora`, `database/roles/mariadb.sql`, `database/roles/pgsql.sql`, la ayuda
`Manipulador` y la línea de `tests/Pest.php`. Agrega la clave `bitacora.conexion` a `config/cumplimiento.php` y
su variable a `.env.example` (y actualiza el test de C0 que fija la lista de variables: ahora son ocho). Borra
`database/migrations/.gitkeep`.

Test `tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php` — **todo con SQL directo** (`DB::table(…)` y
`DB::statement`), sin `BitacoraEnBase`, para probar la base y no la aplicación. Ayuda local `fila(string $inq,
int $sec, string $anterior, string $hash): array` que arma una fila de asiento completa con valores fijos, y
`H1`, `H2` = `str_repeat('1', 64)`, `str_repeat('2', 64)`. Cada rechazo se comprueba con
`toThrow(QueryException::class, <constante de MensajesDeTrigger>)` **y** con que la tabla quedó igual:
- Cabeza con `secuencia 5` → `CABEZA_NACE_EN_GENESIS`; con `secuencia 0` y `hash` `H1` → la misma; con
  `secuencia 0` y `GENESIS` → entra.
- Asiento `secuencia 2` sin asiento 1 → `ASIENTO_NO_ENLAZA`; `secuencia 1` con `hash_anterior` `H2` → la misma;
  asiento de un inquilino **sin cabeza** → la misma; `secuencia 1` con `GENESIS` → entra.
- Con el asiento 1 dentro y la cabeza aún en 0: insertar el asiento 2 → `ASIENTO_NO_ENLAZA` (la cabeza no avanzó).
- Cabeza de 0 a 2 → `CABEZA_SOLO_AVANZA`; de 0 a 1 con un hash que no es el del asiento 1 → la misma; cambiar
  `inquilino_id` de una cabeza → la misma; de 0 a 1 con el hash del asiento 1 → avanza; repetir ese mismo
  `UPDATE` (de 1 a 1) → `CABEZA_SOLO_AVANZA`.
- **Aislamiento en base:** con `inquilino-a` en secuencia 1 (hash `H1`) e `inquilino-b` recién nacido: mover la
  cabeza de `inquilino-b` a secuencia 1 con `H1` → `CABEZA_SOLO_AVANZA` (ese asiento es de otro inquilino);
  insertar para `inquilino-b` un asiento de secuencia 2 con `hash_anterior` `H1` → `ASIENTO_NO_ENLAZA`.
- `UPDATE` de cualquier columna de un asiento (se prueban `tipo`, `metadatos`, `hash`, `secuencia`,
  `inquilino_id`, una por caso) → `ASIENTO_NO_SE_MODIFICA`. `DELETE` de un asiento, con y sin `WHERE` →
  `ASIENTO_NO_SE_BORRA`. `DELETE` de una cabeza → `CABEZA_NO_SE_BORRA`.
- `TRUNCATE`: en `pgsql`, truncar cada tabla → `NO_SE_TRUNCA` y las filas siguen. En `sqlite` y `mariadb` el
  mismo caso comprueba, **sin** `markTestSkipped`, que `(new SentenciasSqlite)->instalar()` y
  `(new SentenciasMariadb)->instalar()` tienen seis sentencias y ninguna contiene `TRUNCATE` (ahí lo cubre el
  rol), y que `(new SentenciasPgsql)->instalar()` tiene dieciséis (ocho funciones y ocho triggers).
- La sentencia de `bitacora_asientos_bi` de `(new SentenciasMariadb)->instalar()` contiene
  `LOCK IN SHARE MODE`; ninguna de `SentenciasSqlite` ni de `SentenciasPgsql` lo contiene.
- `TriggersDeBitacora::retirar` dos veces seguidas no lanza; tras `retirar`, un `UPDATE` de un asiento pasa; tras
  `instalar`, vuelve a rechazarse. `Manipulador::sinTriggers` repone los triggers aunque el cierre lance.
- `migrate:fresh` dos veces seguidas en el mismo caso (`$this->artisan('migrate:fresh')`) no lanza (funciones de
  Postgres con `OR REPLACE`) y deja los triggers activos.
- Con un driver que no es ninguno de los tres (un doble de Mockery de `Illuminate\Database\Connection` cuyo
  `getDriverName()` devuelve `mysql`), `TriggersDeBitacora::instalar` lanza `bitacora: motor no soportado.` y
  no llama a `unprepared`.

Test `tests/Integracion/Bitacora/RolDeAplicacionTest.php` — **solo motores** (en `sqlite`:
`markTestSkipped('rol de aplicación: solo con MariaDB o Postgres')`). Con la conexión de pruebas
(administradora) crea el usuario `cumpl_app` con una clave generada en el test (`bin2hex(random_bytes(12))`),
aplica las sentencias del archivo de su motor (reemplazando los marcadores) y abre una segunda conexión
`pruebas_app` con ese usuario. En `afterEach` cierra esa conexión y borra el usuario (MariaDB
`DROP USER IF EXISTS`; Postgres `DROP OWNED BY` y `DROP ROLE`, si existe):
- Con `pruebas_app`, la secuencia válida en SQL directo (cabeza en génesis, asiento 1, cabeza a 1) **funciona**.
- Con `pruebas_app`, cada una lanza `QueryException` y no cambia nada: `UPDATE` y `DELETE` de un asiento,
  `DELETE` de una cabeza, `TRUNCATE` de cada tabla, `DROP TRIGGER bitacora_asientos_bu` (en Postgres, `… ON
  bitacora_asientos`), `ALTER TABLE bitacora_asientos ADD COLUMN x INT`, en Postgres además
  `ALTER TABLE bitacora_asientos DISABLE TRIGGER ALL`, `DROP TABLE bitacora_asientos` y `CREATE TABLE otra (x INT)`.
- Los dos archivos de `database/roles/` no contienen `DELETE`, `DROP`, `ALTER`, `TRIGGER`, `TRUNCATE`, `ALL` ni
  `GRANT OPTION` (sin distinguir mayúsculas), y tienen exactamente las sentencias de §Contrato.

Verificación:
- `bash $S/verificar.sh cumplimiento-c1 3 --rojo 'vendor/bin/pest tests/Integracion/Bitacora/InmutabilidadEnBaseTest.php tests/Integracion/Bitacora/RolDeAplicacionTest.php'`
- `bash $S/verificar.sh cumplimiento-c1 3 'vendor/bin/pest tests/Integracion tests/Unidad'`
- `bash $S/verificar.sh cumplimiento-c1 3 'CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c1 3 'PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`

## Tarea 4 — Asentar: única vía de escritura, aislamiento por inquilino y concurrencia

Crea `BitacoraEnBase`, `tests/Soporte/anexar.php` y, en el proveedor, el enlace de `Bitacora::class` de
§Contrato (la interfaz ya existe desde la Tarea 2).

Test `tests/Integracion/Bitacora/AsentarTest.php` (bitácora = `new BitacoraEnBase(DB::connection(), $reloj)`
con `RelojFijo('2026-01-01T00:00:00.000000Z')`, salvo donde se diga):
- **Reproduce los vectores:** asentando en `inquilino-a` los tres asientos del archivo de vectores, con el reloj
  puesto en el `instante` de cada uno, cada `Asiento` devuelto tiene la `secuencia`, el `hash_anterior` y el
  `hash` del vector; la fila guardada tiene esos mismos valores, `version` 1, `instante` de 27 caracteres y
  `metadatos` igual a `FormaCanonica::codificar` de los metadatos; la cabeza queda en `secuencia 3` con
  `d7eabdacc3d5ec57803eec98a53c96bd54d05ac759a2e54d63eb2b1f13bdd914`.
- El primer asiento de un inquilino crea su cabeza; el instante guardado sale del reloj y en UTC: con
  `RelojFijo('2026-06-01T12:00:00.500000-04:00')` la fila guarda `2026-06-01T16:00:00.500000Z`.
- **Aislamiento:** intercalando `a, b, a, b, a`, `inquilino-a` queda con secuencias 1–3 e `inquilino-b` con 1–2;
  el primer asiento de cada uno tiene `hash_anterior === GENESIS`; el `hash_anterior` de cada asiento es el
  `hash` del asiento previo **de su mismo inquilino**; asentar en `b` no cambia la fila de cabeza de `a`
  (comparada antes y después). El mismo contenido asentado como primer asiento en `a` y en `b`, con el mismo
  instante, da **hashes distintos** (el inquilino entra en la forma canónica).
- **Transacción:** si el asiento se hace dentro de `DB::transaction` y después se lanza una excepción, no queda
  ni el asiento ni el avance de cabeza. Con un reloj doble que lanza en `now()`, `asentar` lanza y las dos
  tablas quedan exactamente como estaban (mismo número de filas y misma cabeza).
- **Sin vía de escritura alternativa** (reflexión y texto de `src/`): `Bitacora` declara exactamente un método,
  `asentar`, cuyo primer parámetro es de tipo `Inquilino`; ningún archivo de `src/` fuera de `src/Bitacora/`
  contiene `bitacora_asientos` ni `bitacora_cabezas`; en `src/Bitacora/` ningún archivo contiene `->delete(`,
  `->truncate(`, `extends Model` ni `DB::`; `->update(` aparece una sola vez, en `BitacoraEnBase.php`.
- El contenedor resuelve `Bitacora::class` a `BitacoraEnBase`.
- **Conexión configurada:** el test registra `database.connections.pruebas_2` como copia de
  `database.connections.pruebas`, fija `cumplimiento.bitacora.conexion` en `pruebas_2`, migra ahí
  (`$this->artisan('migrate', ['--database' => 'pruebas_2'])`) y resuelve `Bitacora::class` de nuevo
  (`app()->forgetInstance`). Con `DB::listen` anotando `connectionName` de cada consulta durante un `asentar`:
  se oyó al menos una y **todas** son de `pruebas_2`.
- **Asiento anidado tras una lectura** (solo motores; en `sqlite`
  `markTestSkipped('transacción anidada con otra sesión: solo con MariaDB o Postgres')`): con `inquilino-a` en
  secuencia 1 y una segunda conexión `pruebas_2` (copia de la configuración), la conexión `pruebas` abre una
  transacción y lee la cabeza; por `pruebas_2` se asienta el 2; por `pruebas`, dentro de esa transacción, se
  asienta. Resultado admitido: o el asiento entra con secuencia 3, o lanza una excepción para la que
  `(new ConcurrencyErrorDetector)->causedByConcurrencyError($e)` es verdadero (se mira también `getPrevious()`).
  En ningún caso el mensaje contiene `MensajesDeTrigger::ASIENTO_NO_ENLAZA`. Tras deshacer la transacción, la
  cadena de `inquilino-a` tiene 2 o 3 asientos lineales y la cabeza coincide.
- El mismo caso, **solo en `mariadb`** (en `pgsql` el caso comprueba el nombre del driver y termina con una
  aserción trivial, sin `markTestSkipped`): la conexión `pruebas` ejecuta antes
  `SET SESSION innodb_snapshot_isolation = OFF`; resultado exigido: el asiento **entra con secuencia 3** y, al
  confirmar, la cadena tiene 3 asientos lineales.
- **Lo que la base rechaza no se traga:** con tres asientos en `inquilino-a`, se inserta a mano (con
  `Manipulador::sinTriggers`) un asiento de secuencia 4 sin mover la cabeza; el siguiente `asentar` lanza
  `QueryException` (choca con la clave primaria), la cabeza sigue en 3 y no hay asiento 5.

Test `tests/Integracion/Bitacora/ConcurrenciaTest.php` — **solo motores** (en `sqlite`:
`markTestSkipped('concurrencia: solo con MariaDB o Postgres')`):
- **Cien inserciones concurrentes dejan una cadena lineal:** 20 procesos (`Symfony\Component\Process\Process`,
  `[PHP_BINARY, 'tests/Soporte/anexar.php', 'inquilino-c', '5']`, lanzados todos con `start()` antes de esperar
  a ninguno, tiempo límite 120 s) sobre un inquilino **que aún no existe**. Todos salen 0. Quedan exactamente
  100 asientos con secuencias 1…100 sin repetir ni saltar; cada `hash_anterior` es el `hash` del anterior; la
  cabeza está en 100 con el hash del último; y, recalculando cada eslabón en el test con `Asiento::canonico` y
  `Eslabon::hash` a partir de las filas, todos los `hash` guardados coinciden.
- Dos inquilinos a la vez (10 procesos × 5 para `inquilino-d` y 10 × 5 para `inquilino-e`, intercalados): cada
  uno queda con 50 asientos lineales y ninguna fila de uno enlaza con un hash del otro.

Verificación:
- `bash $S/verificar.sh cumplimiento-c1 4 --rojo 'vendor/bin/pest tests/Integracion/Bitacora/AsentarTest.php tests/Integracion/Bitacora/ConcurrenciaTest.php'`
- `bash $S/verificar.sh cumplimiento-c1 4 'vendor/bin/pest'`
- `bash $S/verificar.sh cumplimiento-c1 4 'CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c1 4 'PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`

## Tarea 5 — Verificación de la cadena y tests de manipulación

Crea `MotivoDeRotura`, `ResultadoDeVerificacion` y `VerificadorDeCadena`, y en el proveedor el enlace de
`VerificadorDeCadena::class` con la misma conexión configurada que `Bitacora::class`.

Test `tests/Integracion/Bitacora/VerificarCadenaTest.php`. Base de cada caso: `Cadenas::sembrar` deja
`inquilino-a` con 6 asientos e `inquilino-b` con 4. Toda manipulación se hace con SQL directo dentro de
`Manipulador::sinTriggers` (lo que haría alguien con privilegios de administración). Cada caso comprueba el
resultado **completo** de `verificar` (`integra`, `asientos`, `primeraSecuenciaRota`, `motivo`):
- Sin tocar nada: `a` → íntegra, 6; `b` → íntegra, 4. Inquilino sin nada → íntegra, 0.
- **Editar** (criterio 7: informa la secuencia exacta) — un caso por columna del asiento 4 de `a`: `tipo`,
  `actor`, `objeto`, `instante`, `version`, y `metadatos` cambiado a otro mapa canónico → rota en 4,
  `HashNoCoincide`, `asientos` 3. `hash` del asiento 4 cambiado a `H1` → rota en 4, `HashNoCoincide`.
  `hash_anterior` del asiento 4 cambiado a `H1` → rota en 4, `EnlaceRoto`.
- `metadatos` del asiento 4 cambiado a `{"indice": 4}` (mismo contenido, con un espacio), a `{roto` y a
  `{"indice":4.0}` → rota en 4, `AsientoIlegible`, en los tres.
- **Editar recalculando el hash del propio asiento** (asiento 4 con otro `tipo` y su `hash` recalculado con
  `Eslabon`): rota en 5, `EnlaceRoto`, `asientos` 4 (el asiento alterado quedó coherente; lo delata el siguiente).
- **Borrar:** el asiento 4 → rota en 4, `FaltaAsiento`, `asientos` 3. El asiento 1 → rota en 1, `FaltaAsiento`,
  `asientos` 0. El último (6) → rota en 6, `CabezaNoCoincide`, `asientos` 5. Todos los asientos de `a` → rota en
  1, `CabezaNoCoincide`, `asientos` 0.
- **Reordenar:** intercambiar las `secuencia` de los asientos 3 y 5 (pasando por un valor temporal) → rota en 3,
  `EnlaceRoto`, `asientos` 2. Intercambiar **todo el contenido salvo `secuencia`** entre 3 y 5 → rota en 3,
  `EnlaceRoto`, `asientos` 2.
- **Insertar por fuera:** un asiento 7 bien enlazado y con hash correcto pero sin mover la cabeza → rota en 7,
  `CabezaNoCoincide`, `asientos` 7. Un asiento 7 con hash inventado → rota en 7, `HashNoCoincide`.
- **Cabeza:** cabeza de `a` cambiada a secuencia 6 con `H1` → rota en 6, `CabezaNoCoincide`; cabeza borrada →
  rota en 6, `CabezaAusente`, `asientos` 6; cabeza retrocedida a 4 con el hash del asiento 4 → rota en 5,
  `CabezaNoCoincide`.
- **Trasplante entre inquilinos:** reemplazar los asientos de `b` por copias de los cuatro primeros de `a` con
  `inquilino_id` cambiado (y su cabeza puesta en el hash del cuarto) → `b` rota en 1, `HashNoCoincide`; `a`
  sigue íntegra.
- **Aislamiento de la verificación:** tras cualquier manipulación de `a`, `verificar(b)` sigue íntegra con 4; y
  al revés. Con `DB::enableQueryLog()`, toda consulta de `verificar(a)` sobre las tablas de la bitácora lleva
  `inquilino_id` en su `where` y su único valor enlazado de inquilino es `inquilino-a`.
- **Lotes:** con 250 asientos en `a` (más que dos lotes) → íntegra, 250; alterado el 201 → rota en 201,
  `asientos` 200; y el registro de consultas muestra más de una lectura de asientos (no una sola con todo).
- **Límite conocido, escrito como test** (nombre del caso: `sin ancla externa, reescribir la cola y la cabeza de
  forma coherente no se detecta`): con privilegios de administración, se borran los asientos 5 y 6 de `a`, se
  inserta un asiento 5 nuevo con su hash bien calculado y se pone la cabeza en él → `verificar(a)` da **íntegra**
  con 5. El caso lleva un comentario que remite a `docs/bitacora.md` y a C2.
- `VerificadorDeCadena::inquilinos()` devuelve `['inquilino-a', 'inquilino-b']`; tras borrar la cabeza de `b`
  sigue devolviendo ambos (los saca de las dos tablas).
- **Asentar mientras se verifica no es una rotura:** con `DB::connection()->beforeExecuting(…)` y una bandera,
  justo **antes** de que se ejecute el primer `select` sobre `bitacora_cabezas` durante `verificar(a)`, el
  gancho asienta un asiento más en `inquilino-a` (una sola vez, por la misma conexión; la bandera se levanta
  antes de asentar para que las consultas del propio asiento no lo repitan). Así la cabeza que lee el
  verificador es 7 con `ultima` 6 en cualquier implementación: sin reanudación daría una rotura falsa en 7; el
  resultado exigido es **íntegra con 7**.
- **Conexión configurada del verificador:** igual que en `AsentarTest`: con `cumplimiento.bitacora.conexion`
  en `pruebas_2` (migrada), `app(VerificadorDeCadena::class)->verificar(…)` solo consulta por `pruebas_2`
  (`DB::listen`: se oyó al menos una consulta y todas son de esa conexión).
- `docs/bitacora.md` gana una sección de límites que contiene `ancla`, `TRUNCATE`, `database/roles`,
  `datos personales` y `SQLite`: **SQLite es solo para correr la suite sin servicios**; ahí
  `INSERT OR REPLACE` reemplaza una fila sin disparar los triggers de borrado, así que no da la inmutabilidad de
  MariaDB y Postgres y no es un motor admitido para una instalación real.

Verificación:
- `bash $S/verificar.sh cumplimiento-c1 5 --rojo 'vendor/bin/pest tests/Integracion/Bitacora/VerificarCadenaTest.php'`
- `bash $S/verificar.sh cumplimiento-c1 5 'vendor/bin/pest'`
- `bash $S/verificar.sh cumplimiento-c1 5 'CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c1 5 'PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`

## Tarea 6 — Comando de verificación, evento de rotura y motores en el CI

Crea `Eventos\CadenaRota`, `Consola\VerificarBitacora`, su registro en el proveedor, el trabajo `motores` del
flujo de CI y las frases de los README.

Test `tests/Integracion/Bitacora/ComandoVerificarTest.php` (mismas cadenas sembradas; `Event::fake([CadenaRota::class])`):
- `cumplimiento:bitacora-verificar inquilino-a` → sale 0 y la salida contiene `inquilino-a: integra (6 asientos)`;
  no se despacha `CadenaRota`.
- Con el asiento 4 de `a` alterado: sale 1; la salida contiene
  `inquilino-a: ROTA en la secuencia 4 (hash_no_coincide)`; se despacha **un** `CadenaRota` con
  `inquilino === 'inquilino-a'`, `secuencia === 4`, `motivo === 'hash_no_coincide'`.
- `--todos` con `a` rota y `b` íntegra: sale 1; la salida contiene las dos líneas; un solo evento. Con ambas
  íntegras: sale 0. Sin ninguna cadena: sale 0 y no imprime líneas de cadena.
- `--todos` con una cabeza cuyo `inquilino_id` se cambió a `Raro Id` (con `Manipulador`): sale 1 y la salida
  contiene `(inquilino ilegible): ROTA`; **no** contiene `Raro Id`; se despacha exactamente un `CadenaRota` por
  ese identificador, con `inquilino === '(inquilino ilegible)'`, `secuencia === 0` y
  `motivo === 'inquilino_ilegible'`.
- Sin argumento ni `--todos`, y con ambos → sale 2 y la salida contiene `Indica un inquilino o --todos.`
- Argumento `Acme` → sale 2 y la salida contiene `inquilino: identificador no válido.`
- El comando figura en `Artisan::all()`.
- **Conexión configurada:** con `cumplimiento.bitacora.conexion` en `pruebas_2` (copia de la configuración,
  migrada como en `AsentarTest`), `cumplimiento:bitacora-verificar --todos` solo consulta por `pruebas_2` según
  `DB::listen` (al menos una consulta oída; ninguna de otra conexión).

Test `tests/Higiene/FlujoDeCiTest.php` (se actualiza el de C0): los trabajos pasan a ser exactamente `calidad`,
`secretos`, `dco` y `motores`. `motores`: `runs-on` `ubuntu-24.04`; `strategy.fail-fast === false`;
`strategy.matrix.motor === ['mariadb', 'pgsql']`; `services` tiene `mariadb` (imagen `mariadb:11.8`, puerto
`33906:3306`) y `postgres` (imagen `postgres:17-alpine`, puerto `35932:5432`), ambos con `options` que contiene
`--health-cmd`; el paso de PHP declara `extensions` con `pdo_mysql` y `pdo_pgsql`; algún paso tiene
`env.CUMPLIMIENTO_PRUEBAS_MOTOR === '${{ matrix.motor }}'` y `env.CUMPLIMIENTO_PRUEBAS_CLAVE === 'pruebas'`, y
su `run` contiene `vendor/bin/pest tests/Integracion --fail-on-skipped`; el puerto entra por `env` desde la
matriz (`include` con `puerto: '33906'` y `puerto: '35932'`). Siguen valiendo todas las reglas de C0 (SHA,
`permissions`, sin `secrets.`, sin `${{` en `run`).

Test `tests/Higiene/DocumentosTest.php` (se amplía): `README.md` contiene `without an external anchor` y
`README.es.md` contiene `sin un ancla externa`; ambos contienen `docs/bitacora.md`.

Verificación:
- `bash $S/verificar.sh cumplimiento-c1 6 --rojo 'vendor/bin/pest tests/Integracion/Bitacora/ComandoVerificarTest.php tests/Higiene/FlujoDeCiTest.php tests/Higiene/DocumentosTest.php'`
- `bash $S/verificar.sh cumplimiento-c1 6 'vendor/bin/pest && actionlint .github/workflows/ci.yml && php bin/guardia-publicacion'`

## Tarea final

- `bash $S/verificar.sh cumplimiento-c1 final '~/bin/carga-segura cumplimiento-c1 -- bash -c "composer validate --strict && vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test && composer audit"'`
- `bash $S/verificar.sh cumplimiento-c1 final '~/bin/carga-segura cumplimiento-c1-mariadb -- env CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb CUMPLIMIENTO_PRUEBAS_PUERTO=33906 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
- `bash $S/verificar.sh cumplimiento-c1 final '~/bin/carga-segura cumplimiento-c1-pgsql -- env PHP_INI_SCAN_DIR=:/home/cesar/.config/php84-pgsql CUMPLIMIENTO_PRUEBAS_MOTOR=pgsql CUMPLIMIENTO_PRUEBAS_PUERTO=35932 CUMPLIMIENTO_PRUEBAS_CLAVE=pruebas vendor/bin/pest tests/Integracion --fail-on-skipped'`
  (en las dos corridas de motor la salida **no** muestra ningún caso omitido y sí los de `ConcurrenciaTest` y
  `RolDeAplicacionTest`).
- `bash $S/verificar.sh cumplimiento-c1 final 'php bin/guardia-publicacion && privado/bin/guardia-privada && actionlint .github/workflows/ci.yml'`
- `bash $S/verificar.sh cumplimiento-c1 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh cumplimiento-c1 final 'universal-pattern-detector --with-semgrep .'`
  (salida 1 = hallazgo alto: se corrige).
- PHPStan sigue en nivel 8, sin `ignoreErrors` ni línea base.
- `resources/vectores/bitacora-v1.json` conserva el sha256 del diagnóstico; `git status --short` limpio salvo
  lo commiteado; no queda el usuario `cumpl_app` en ningún motor; `git remote` no imprime nada; la skill del
  arquitecto no fue tocada.
- Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Firma de la cabeza, recibos, claves, anclaje y comparación con la última ancla (C2). El límite que eso deja
  queda documentado y con su test.
- Resolución del inquilino por petición, ámbitos globales, Policies, guards y API (C3). Aquí el inquilino llega
  explícito, como objeto `Inquilino`.
- Lectura paginada o exportación de la cadena para clientes (C2/C5), y cualquier modelo Eloquent de la bitácora.
- Programar la verificación diaria y abrir un incidente al detectar una rotura (C6): aquí solo se despacha `CadenaRota`.
- Referencias HMAC de titulares, tabla de correspondencia y supresión (C4).
- Crear el rol de base de datos en una instalación real: `database/roles/` es documentación con test, no un
  comando de despliegue.
- Soporte de `mysql` y de cualquier otro motor. SQLite queda solo para la suite sin servicios (límite documentado).
- Cambiar los vectores dorados, la forma canónica o el eslabón después de este carril.
- Publicar, agregar un remoto o tocar GitHub (C15). Usar `docker` o `sudo` desde el constructor.

PLAN_LISTO
