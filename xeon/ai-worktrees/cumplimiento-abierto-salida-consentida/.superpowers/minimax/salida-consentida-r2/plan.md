# Plan salida-consentida-r2 — puerta única de salida a terceros: consentimiento vigente → asiento → envío (carril K2, ronda 2)

Repo `Hefesto-spa/cumplimiento-abierto` (remoto `origin`) · rama **`feature/salida-consentida-r2`** creada por el
arquitecto el 10-dic desde `origin/develop` @ `41dfbb4` (merge de la PR #2, C1 integrado) · worktree
`/home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida` · base sellada = HEAD de la rama al sellar (= `41dfbb4`).
PR de destino: `develop`. **Zona sensible** (datos personales y consentimiento): la PR queda abierta con CI verde,
sin merge, pendiente de confirmación de otra casa.
Origen: carril **K2** de `~/Dev/reports/personal/probanza-a-nucleo-diagnostico-20261201.md` (§B.1 filas «Verificador de
cobertura» y «SalidaAuditada», §C fila «Consentimientos», §E.2 puntos 1 y 3, §F K2) y **CA-4** de
`~/Dev/reports/personal/auditoria-hefesto-cumplimiento-abierto-20261201.md` (solo en lo que toca a esta puerta).
Spec: `~/ai-worktrees/hefesto-cumplimiento-spec/docs/superpowers/specs/2026-11-29-modulo-cumplimiento-design.md`
(§3.1 :69, §3.2 :79-81, §5.2 :247-249, §6.1 :311-313, §7.3 :440, §9.3 :532-533, §11 criterio 16).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` · slug **`salida-consentida-r2`**.

## Datos de cliente: no

## Por qué hay una ronda 2 (qué cambió desde el plan `salida-consentida`)

El plan `salida-consentida` (sellado el 1-dic sobre `feature/cumplimiento-c1` @ `184d6f5`, corregido con la crítica de
Opus en `9be2474`) **nunca se construyó**. Desde entonces:

1. **C1 entró a `develop`** como commits nuevos (PR #2 → `41dfbb4`, release #3): `BitacoraEnBase`, `VerificadorDeCadena`,
   el comando `VerificarBitacora` y `ProveedorDeCumplimiento` ya existen en la base. La rama vieja
   `feature/salida-consentida` quedó 23 commits detrás con los commits de C1 previos a su reescritura: por eso este
   carril sale de una rama nueva desde `origin/develop` (sin reset ni force-push; la rama vieja se conserva intacta).
2. **`develop` ignora `.superpowers/`** (`20b82f7`, «los planes internos no se versionan»): el plan ya no se commitea.
3. **La CI de GitHub corre la integración en MariaDB 11.8 y Postgres 17** (`.github/workflows/ci.yml:79-128`, matriz
   `motor: [mariadb, pgsql]`, `vendor/bin/pest tests/Integracion --fail-on-skipped`) y **exige `Signed-off-by`** en
   cada commit (`bin/comprobar-dco "origin/${BASE}..HEAD"`, `ci.yml:66-69`). Localmente los motores no escuchan
   (puertos 33906/35932 cerrados el 10-dic) y el constructor no tiene Docker: las corridas de motor salen de las
   corridas locales y pasan a la evidencia remota de la CI (`ci-github.sh`, sección «Suites en GitHub» de la skill).
   Todos los commits van con `-s`.
4. **El constructor ahora es un subagente Claude (Sonnet)** lanzado por el orquestador, no el CLI headless de MiniMax:
   no puede correr dentro de `caja.sh` (la caja monta `$HOME` en tmpfs, `caja.sh:58`, y deja fuera sus credenciales).
   Lo decidió César el 10-dic-2026 (brief del carril: solo Claude Opus y modelos baratos). La sala limpia se conserva
   con una prohibición escrita de abrir `~/Dev/personal/mvp/hefesto-probanza` (y cualquier repo fuera del worktree),
   que **no es un control comprobable**, y con el **único control comprobable**, la compuerta
   `privado/sala-limpia/similitud.sh` contra probanza registrada con `verificar.sh` (Tarea final; medido hoy sobre
   `41dfbb4`: `ref1: 0 bloques compartidos, 0 líneas`, salida 0). La caja de C0 sigue intacta y no se toca.
5. **Dependencias:** el worktree no tenía `vendor/`; el arquitecto corrió `composer install` (10-dic) y la suite de la
   base da `370 passed, 10 skipped` (los 10 son de motor). El primer paso de la Tarea 1 lo deja registrado.
6. **Dependencias entre carriles:** K2 depende **solo de contratos** (`Bitacora`, que existe) y no de K1 ni de
   `auditoria-triggers-caja`: K1 apunta a los tests de K2 y no al revés; CA-1..CA-3 tocan triggers y la caja, que K2
   no usa. Se construye en paralelo a ellos.

Todo lo demás del plan anterior (contrato, tests de aceptación y orden exacto) se conserva **literal**: las
referencias `archivo:línea` de la base vieja se re-midieron sobre `41dfbb4` y siguen valiendo
(`caja.sh:29-30`, `tests/Pest.php:8-9`, `FronteraTest.php:63-91`, `Bitacora.php:7-10`, `AsientoNuevo.php:16,18-22,125-141`,
`crear_bitacora.php:51-56`, `ReglaTldInterno.php:9-10`, `ReglaUrlConCredenciales.php:16`, `ReglaRutValido.php:30-34`),
salvo la guardia de `DocumentosTest.php`, que pasó de `:97-99` a `:113-115`.

## Diagnóstico (verificado en `184d6f5` el 1-dic; re-medido sobre `origin/develop` @ `41dfbb4` el 10-dic)

- **La spec ya fija la regla, no la pieza.** §6.1 (:311-313): los consentimientos son asientos, el estado vigente se
  deriva del orden de la cadena, y «¿hay consentimiento vigente de esta persona para esta finalidad?» es una Action
  que las salidas a terceros consultan **antes** de enviar. §3.2 (:79-81) prohíbe heredar tres defectos: comparador que
  no ordena (revocación que no se aplica), referencia de sujeto ausente que cubre a otro, y verificación posterior al
  envío. §9.3 (:532-533): ninguna salida lleva datos personales a servicios del módulo. §7.3 (:440): el cliente nunca
  decide a qué host conecta el servidor. La spec **no** define la puerta de salida ni su tabla: este plan propone el
  diseño mínimo y lo deja en `docs/salidas.md`.
- **Lo que existe en la base:** solo el contrato `Bitacora` (`src/Bitacora/Bitacora.php:7-10`), el dominio
  (`AsientoNuevo`, `Asiento`, `Eslabon`, `Inquilino`, `RelojDelSistema`) y las tablas con triggers
  (`database/migrations/2026_11_29_000001_crear_bitacora.php`). **`BitacoraEnBase` ya existe en la base** (`src/Bitacora/BitacoraEnBase.php`, integrada con C1 en `41dfbb4`), pero esta
  puerta no la usa en sus tests: los dobles en memoria aíslan la puerta, y la prueba con la bitácora real queda en
  «Fuera de alcance». Tampoco existen C2 (recibos), C3, C4 (consentimientos en la cadena)
  ni C10 (redactor). Por eso esta puerta depende **solo de contratos**: `Bitacora` (existe), y dos puertos nuevos
  `ConsultaDeConsentimiento` y `TransporteDeSalida`. Los tests usan dobles en memoria para la bitácora; la tabla de
  la puerta sí corre contra SQLite, MariaDB 11.8 y Postgres 17.
- **Dependencias fijadas por test:** `tests/Higiene/FronteraTest.php:63-91` compara `require` con una lista exacta
  (sin `illuminate/http`). El criterio de K2 del diagnóstico («`Http::fake()` / `assertNothingSent()`») se reemplaza
  por el transporte como contrato y un doble que registra: así el núcleo no gana dependencias ni cliente HTTP.
- **Dónde va el titular en el asiento.** Los valores de `metadatos` solo admiten códigos y referencias en minúsculas
  con ≤6 dígitos o huellas (`src/Bitacora/AsientoNuevo.php:18-22`, `:125-141`): un ULID (mayúsculas, muchos dígitos)
  no cabe. `actor`/`objeto` usan `REFERENCIA_OPACA` (`AsientoNuevo.php:16`), que admite `persona:<ULID>` **y también
  un RUT** (eso es CA-4). Decisión: el titular va como `objeto` y la puerta exige antes, con su propio validador
  `ReferenciaDeTitular`, la forma `<prefijo>:<ULID>` (prefijo solo con letras y `_`, ULID Crockford de 26 caracteres, primer
  carácter 0-7). Ningún RUT con puntos o guion, nombre con espacios ni correo la cumple, y el prefijo no admite
  dígitos (crítica r2, objeción 2). **Límite (crítica r2, objeción 3):** `ReferenciaDeTitular` comprueba la *forma*,
  no el *origen*: quien llama puede codificar dígitos dentro de un valor con forma de ULID
  (`persona:` + 17 ceros + `123456785` pasa). Ese límite queda fijado por un caso del test y escrito en
  `docs/salidas.md`. El `actor` también llega libre a `enviar()` y `REFERENCIA_OPACA` admitiría
  `usuario:12345678-5` (el RUT de un funcionario en un asiento inmutable): la puerta lo valida antes de todo
  (`sistema:<código>` o `<prefijo>:<ULID>`, Tarea 3, con test que rechaza RUT, nombre y correo). Con las dos
  validaciones CA-4 queda acotado **en esta vía** a la forma (con el límite de arriba) (`objeto` y `actor` de los asientos de salida); el arreglo general
  de `AsientoNuevo` es de otro carril y **debe seguir aceptando `persona:<ULID>`** (§E.2 punto 7 del diagnóstico: en
  la cadena van ULID opacos).
  La clave de la salida (también ULID) va a metadatos como huella `sha256:<hex>`.
- **Sin huella de la carga.** Un `sha256` de un RUT se revierte por fuerza bruta (10^8 candidatos): la puerta no
  guarda ni asienta ninguna huella de los valores enviados. El recibo con hash del texto pseudonimizado es de C2/C10.
- **Conexión.** La tabla de la puerta va en la misma conexión que la bitácora
  (`config('cumplimiento.bitacora.conexion')`, patrón de `2026_11_29_000001_crear_bitacora.php:51-56`), para que
  al cablear `BitacoraEnBase` (ya en `develop`), la fila y el asiento queden en la misma transacción (§5.2 :247-249;
  prueba conjunta: fuera de alcance).
- **Rol de aplicación.** `database/roles/mariadb.sql` y `pgsql.sql` conceden solo las dos tablas de la bitácora; la
  tabla nueva necesitará `SELECT, INSERT, UPDATE`. Esos archivos los compara línea a línea C1
  (`tests/Integracion/Bitacora/ArchivosDeRolTest.php`) y el carril `fix/auditoria-triggers-caja` los declara fuera de
  alcance: queda **fuera** de este plan (ver «Fuera de alcance»).
- **Guardia de publicación sobre la raíz** (`tests/Higiene/DocumentosTest.php:113-115`): los tests y la documentación
  no pueden llevar en una misma línea un nombre con TLD interno (`herramientas/Guardia/ReglaTldInterno.php:9-10`) ni
  una URL `usuario:clave@` (`ReglaUrlConCredenciales.php:16`). Los casos de prueba de SSRF los arman concatenando
  (`'https://receptor.'.'local/'`, `chr(64)`). RUT de relleno `12.345.678-5` (`ReglaRutValido.php:30-34`), correo
  `@correo.example`, IP de documentación (`192.0.2.0/24`, `2001:db8::/32`).
- **Pest** (`tests/Pest.php:8-9`): `Integracion` extiende `TestCase`; los tests de motor usan `DatabaseMigrations`
  (no `RefreshDatabase`: la puerta se niega a enviar dentro de una transacción abierta, y `RefreshDatabase` envuelve
  cada caso en una). Las funciones globales de los archivos de test se llaman con prefijo propio (`cons…`, `sal…`)
  para no chocar con las de C1 ni con las del carril K1.
- **Carril K1 (`feature/invariantes-probanza`):** su plan **ya existe** (commit `baa7a71`, corregido el 1-dic con
  esta misma crítica). Los defectos :56 y :127 de probanza quedan cubiertos aquí, activos, contra
  `EvaluadorDeConsentimiento` (Tarea 1), y la salida sin consentimiento y sin datos en el asiento en las Tareas 3 y 6.
  K1 **no los duplica**: sus `todo` R28-R31, R34, R36, R37 y R39 solo apuntan a los tests de este carril, su nota de
  R36 ya no pide `Http::assertNothingSent()` (aquí se usa el contrato `TransporteDeSalida` con un doble) y su
  escenario `salida.enviada` ya no asienta ninguna huella del texto. La restricción de alcance (D5) y el veredicto con
  restricción siguen en C4: este carril no los modela.
- Probanza (según el diagnóstico §B.1 y §E.2; el código no se abrió en este plan): `salida-auditada.mjs:86-92`
  comprueba el consentimiento **después** del envío y exige consentimiento declarado, no vigente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** La razón: hay una sola puerta con un flujo lineal (validar →
  consultar → asentar → enviar → asentar) y dos contratos inyectables con una implementación por omisión cada uno;
  no hay tres o más variantes ni un `match` sobre tipos que lo justifique. Los contratos son inyección de dependencias,
  no un patrón introducido por anticipación.

## Contrato (nombres exactos; todo `final`, `declare(strict_types=1)`)

### `CumplimientoAbierto\Consentimiento` (Tarea 1)

```php
final class DatoDeConsentimientoInvalido extends \InvalidArgumentException {}

final class Codigo {
    // misma lista blanca que un `codigo` de metadatos de la bitácora, sin puntos:
    // /^[a-z][a-z0-9_]{0,31}$/D  y  preg_match_all('/\d/', …) <= 6  y  ninguna racha /[0-9a-f]{16}/
    public static function valido(string $codigo): bool;
}

final class ReferenciaDeTitular {
    public const string FORMA = '/^[a-z][a-z_]{0,31}:[0-7][0-9A-HJKMNP-TV-Z]{25}$/D';   // prefijo sin dígitos: un RUT no cabe en él
    public static function valida(string $referencia): bool;   // preg_match(self::FORMA, …) === 1
}

enum Veredicto: string {
    case Cubierto = 'cubierto';
    case SinCobertura = 'sin_cobertura';
    case Vencido = 'vencido';
    case Revocado = 'revocado';
    public function cubre(): bool;                             // solo Cubierto
}

enum TipoDeHecho: string { case Otorgado = 'otorgado'; case Revocado = 'revocado'; }

final readonly class HechoDeConsentimiento {
    public function __construct(public int $secuencia, public TipoDeHecho $tipo, public string $titular,
        public string $finalidad, public ?string $vence = null);
}

final class EvaluadorDeConsentimiento {
    /** @param list<HechoDeConsentimiento> $hechos */
    public static function evaluar(array $hechos, string $titular, string $finalidad, string $instante): Veredicto;
}

interface ConsultaDeConsentimiento {
    public function veredicto(Inquilino $inquilino, string $titular, string $finalidad, string $instante): Veredicto;
}

final class SinConsentimientos implements ConsultaDeConsentimiento {}   // siempre SinCobertura: falla cerrado
```

Validación de `HechoDeConsentimiento` (lanza `DatoDeConsentimientoInvalido`; el mensaje nombra el campo, **nunca** el
valor), en este orden:
- `secuencia < 1` → `consentimiento: secuencia no es válida.`
- `! ReferenciaDeTitular::valida($titular)` → `consentimiento: titular no es válido.`
- `! Codigo::valido($finalidad)` → `consentimiento: finalidad no es válida.`
- `vence` no nulo y (no casa `/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{6}Z$/D` **o** el tipo es `Revocado`) →
  `consentimiento: vence no es válido.`

`EvaluadorDeConsentimiento::evaluar`, en este orden:
1. `instante` no casa el formato de `vence` → `DatoDeConsentimientoInvalido('consentimiento: instante no es válido.')`.
2. Dos hechos (de cualquier titular o finalidad) con la misma `secuencia` →
   `DatoDeConsentimientoInvalido('consentimiento: secuencia repetida.')` (no se elige uno: falla cerrado).
3. `! ReferenciaDeTitular::valida($titular)` o `! Codigo::valido($finalidad)` → `SinCobertura` (sin excepción).
4. Filtrar los hechos con `titular === $titular` **y** `finalidad === $finalidad` (comparación exacta).
5. Ordenar por `secuencia` ascendente (`usort` con `<=>`; **el orden de entrada no importa**). Sin hechos →
   `SinCobertura`.
6. Manda el último: `Revocado` → `Revocado`; `Otorgado` con `vence !== null && vence <= instante` (comparación de
   cadenas, mismo formato) → `Vencido`; si no → `Cubierto`.
Solo el consentimiento es base de licitud en esta versión (ver «Fuera de alcance»).

### `CumplimientoAbierto\Salida` (Tareas 2 a 6)

```php
final class DatoDeSalidaInvalido extends \InvalidArgumentException {}
final class ClaveDeSalidaReutilizada extends \RuntimeException {}   // 'salida: la clave ya se usó con otra solicitud.'

final readonly class Destino {
    /** @param list<string> $categorias */
    public function __construct(public string $codigo, public string $url, public array $categorias);
}

final class CatalogoDeDestinatarios {
    /** @param array<mixed> $configuracion  codigo => ['url' => string, 'categorias' => list<string>] */
    public function __construct(array $configuracion);
    public function destino(string $codigo): ?Destino;            // solo búsqueda exacta por código
}

final readonly class SolicitudDeSalida {
    /** @var list<string> */
    public array $categorias;
    /** @var array<string, string>  categoría => valor */
    public array $datos;
    /**
     * `categorias` y `datos` NO son promovidos (crítica r2, objeción 4): llegan como `array<mixed>` y se asignan
     * arreglos reconstruidos dentro del bucle de validación (`$lista[] = $c` tras `is_string`, `$mapa[$k] = $v`
     * tras `is_string($k) && is_string($v)`), sin cast; así PHPStan nivel 8 (que también analiza `tests/`,
     * `phpstan.neon:5-10`) acepta los datasets inválidos del test y `src/` conserva los tipos estrechos.
     * (Copiar el docblock con un `@param` por línea: el parser solo reconoce un tag al comienzo de línea.)
     * @param  array<mixed>  $categorias
     * @param  array<mixed>  $datos
     */
    public function __construct(public string $clave, public string $titular, public string $finalidad,
        public string $destinatario, array $categorias, array $datos);
}

final class DireccionPublica {                                   // Tarea 2
    public static function valida(string $ip): bool;
}

interface TransporteDeSalida {                                   // docblock exacto en la Tarea 3
    /** @param array<string, string> $carga */
    public function enviar(Destino $destino, string $clave, array $carga): void;
}

enum EstadoDeSalida: string {
    case Enviada = 'enviada'; case Rechazada = 'rechazada'; case Fallida = 'fallida'; case EnCurso = 'en_curso';
}

final readonly class ResultadoDeSalida {                        // exactamente estas tres propiedades
    public function __construct(public EstadoDeSalida $estado, public ?string $motivo, public bool $repetida);
}

final class SalidaATerceros {
    public const int INTENTOS = 5;
    public function __construct(\Illuminate\Database\ConnectionInterface $base, Bitacora $bitacora,
        ConsultaDeConsentimiento $consentimientos, CatalogoDeDestinatarios $destinatarios,
        TransporteDeSalida $transporte, \Psr\Clock\ClockInterface $reloj);
    public function enviar(Inquilino $inquilino, string $actor, SolicitudDeSalida $solicitud): ResultadoDeSalida;
}

namespace CumplimientoAbierto\Salida\Base;
final class TablaDeSalidas { public const string NOMBRE = 'salidas_a_terceros'; }
```

**`Destino`** valida en el constructor; cualquier fallo lanza
`DatoDeSalidaInvalido('destinatarios: configuración no válida.')` (sin valores en el mensaje):
- `Codigo::valido($codigo)`; `categorias` es lista no vacía, sin repetidos, de códigos válidos.
- `url`: sin caracteres `\x00-\x20`, `\x7f` ni `\` (`preg_match('/[\x00-\x20\x7f\\\\]/', $url) === 0`);
  `parse_url` devuelve arreglo; `scheme === 'https'`; sin `user`, `pass`, `query` ni `fragment`; `port` ausente o
  `443`; `host` casa `/^(?=.{1,253}$)(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,63}$/D` (minúsculas; el
  último rótulo solo letras, así que no pasa ninguna IP literal ni `localhost` sin punto); y la última etiqueta del
  host no está en `['localhost', 'local', 'localdomain', 'internal', 'intranet', 'lan', 'corp', 'home', 'arpa', 'invalid']`.

**`CatalogoDeDestinatarios`** valida **toda** la configuración al construirse (cada clave es cadena —
`is_string($codigo) && Codigo::valido($codigo)`, antes de construir `Destino`: una clave entera de una configuración
escrita como lista lanzaría `TypeError` con `strict_types`; crítica ronda 5, objeción 3— y código válido, cada
valor es un arreglo con exactamente las claves `url` (cadena) y `categorias`; comprueba `is_string` de `url` y de
cada categoría **antes** de construir `Destino`, para que una configuración con tipos erróneos nunca lance
`TypeError` con `strict_types`; construye cada `Destino`). Error →
el mismo `DatoDeSalidaInvalido('destinatarios: configuración no válida.')`. Una configuración vacía (`[]`) es un
catálogo válido sin destinos: toda solicitud se rechaza con `destinatario_desconocido`.

**`SolicitudDeSalida`** valida en el constructor (mensaje con el campo, nunca el valor), en este orden:
- `clave` casa `/^[0-7][0-9A-HJKMNP-TV-Z]{25}$/D` → si no, `salida: clave no es válida.`
- `Codigo::valido($finalidad)` → `salida: finalidad no es válida.`
- `Codigo::valido($destinatario)` → `salida: destinatario no es válido.`
- `categorias`: lista (`array_is_list`) no vacía, sin repetidos, de códigos válidos → `salida: categorias no es válido.`
- `datos`: no vacío, no es lista, cada clave es cadena con `Codigo::valido`, cada valor es cadena →
  `salida: datos no es válido.`
- **`titular` no se valida aquí**: lo decide la puerta, que deja asiento de rechazo (requisito 2).

**Vector SSRF y cómo se cierra** (va también en `docs/salidas.md`): si quien llama pudiera pasar una URL o un host,
podría dirigir el servidor a la red interna, a metadatos de nube o a un servicio propio y exfiltrar datos personales.
Cierre: (1) la solicitud solo trae un **código** de destinatario; (2) el `Destino` sale únicamente del catálogo,
construido con la configuración del operador y validado al cargar (solo `https`, nombre DNS público, sin
credenciales, sin puerto distinto de 443, sin TLD interno); (3) la puerta nunca construye un `Destino` con datos de
la solicitud; (4) lo que la puerta no puede hacer lo **exige el contrato** `TransporteDeSalida` a toda implementación
(docblock exacto en la Tarea 3, comprobado por la higiene de la Tarea 6): no seguir redirecciones (una 3xx es un
fallo), resolver el nombre al conectar, comprobar cada IP resuelta con `DireccionPublica::valida` y conectar a esa
IP ya comprobada, fijada para la conexión, sin volver a resolver (contra el re-enlace de DNS y nombres que pasan la
validación al cargar pero resuelven a una IP interna o de loopback), y acotar tiempos y tamaño. El núcleo no trae
cliente HTTP (`FronteraTest`), así que la parte que sí se puede probar aquí es `DireccionPublica` (Tarea 2, con
test); la conexión fijada la prueba quien implemente el transporte (fuera de alcance, con su propio test).

**`DireccionPublica::valida(string $ip): bool`** (Tarea 2), falla cerrado:
1. `filter_var($ip, FILTER_VALIDATE_IP) === false` → `false`.
2. `$binaria = inet_pton($ip)`; si es `false` o `inet_ntop($binaria) !== $ip` → `false` (solo la forma textual
   canónica: nada de ceros a la izquierda, mayúsculas, IPv6 expandida ni IPv4 dentro de IPv6 escrita con puntos).
3. Si `$binaria` está en alguna red de la lista → `false`; si no → `true`. Las redes se escriben en **hexadecimal**
   (la guardia de publicación marca toda IP literal no reservada en el árbol, `ReglaIpNoReservada`): par
   `[hex de la red, prefijo]`, y se comparan solo con direcciones de la misma longitud (4 o 16 bytes):
   ```php
   private const array REDES = [
       // IPv4: 0/8, 10/8, 100.64/10, 127/8, 169.254/16, 172.16/12, 192.0.0/24, 192.0.2/24, 192.88.99/24,
       // 192.168/16, 198.18/15, 198.51.100/24, 203.0.113/24, 224/4, 240/4
       ['00000000', 8], ['0a000000', 8], ['64400000', 10], ['7f000000', 8], ['a9fe0000', 16], ['ac100000', 12],
       ['c0000000', 24], ['c0000200', 24], ['c0586300', 24], ['c0a80000', 16], ['c6120000', 15], ['c6336400', 24],
       ['cb007100', 24], ['e0000000', 4], ['f0000000', 4],
       // IPv6 (en hex arriba): bloque cero /8 (sin especificar, loopback, v4 mapeada y compatible), NAT64 /96 y /48,
       // descarte 0100/64, IETF 2001/23, documentación 2001-0db8/32 y 3fff/20, 6to4 2002/16, ULA fc00/7,
       // enlace fe80/10, sitio fec0/10, multidifusión ff00/8
       ['00000000000000000000000000000000', 8], ['0064ff9b000000000000000000000000', 96],
       ['0064ff9b000100000000000000000000', 48], ['01000000000000000000000000000000', 64],
       ['20010000000000000000000000000000', 23], ['20010db8000000000000000000000000', 32],
       ['20020000000000000000000000000000', 16], ['fc000000000000000000000000000000', 7],
       ['fe800000000000000000000000000000', 10], ['fec00000000000000000000000000000', 10],
       ['ff000000000000000000000000000000', 8], ['3fff0000000000000000000000000000', 20],
   ];

   private static function enRed(string $ip, string $red, int $prefijo): bool
   {
       $bytes = intdiv($prefijo, 8);
       if (strncmp($ip, $red, $bytes) !== 0) {
           return false;
       }
       $resto = $prefijo % 8;
       if ($resto === 0) {
           return true;
       }
       $mascara = (0xFF << (8 - $resto)) & 0xFF;

       return (ord($ip[$bytes]) & $mascara) === (ord($red[$bytes]) & $mascara);
   }
   ```
   (`$red` = `hex2bin($hex)`; si `strlen($red) !== strlen($binaria)`, esa red no aplica.)

### Tabla `salidas_a_terceros` (Tarea 3)

`database/migrations/2026_12_01_000001_crear_salidas_a_terceros.php`, en la conexión de
`config('cumplimiento.bitacora.conexion')` (nula ⇒ por omisión; mismo método privado que la migración de la bitácora):

| Columna | Tipo |
|---|---|
| `inquilino_id` | `string(64)` |
| `clave` | `char(26)` |
| `huella` | `char(64)` |
| `estado` | `string(16)` (`nueva`, `intentada`, `enviada`, `fallida`, `rechazada`) |
| `motivo` | `string(32)` nulo |
| `intentos` | `unsignedSmallInteger` |
| `actualizado` | `char(27)` |

Clave primaria `(inquilino_id, clave)`. Sin `id`, sin `timestamps`. `down()` hace `dropIfExists`. La tabla es
operativa (estado de la salida, mutable); la evidencia es la bitácora. **No guarda titular, datos ni mensajes**.
`huella = hash('sha256', FormaCanonica::codificar(['campos' => <claves de datos ordenadas>, 'categorias' =>
<categorías ordenadas>, 'destinatario' => …, 'finalidad' => …, 'titular' => <el titular si es válido; si no
'no_valido'>]))`.

### `SalidaATerceros::enviar` — orden exacto

`instante` = `$reloj->now()->setTimezone(new \DateTimeZone('UTC'))->format('Y-m-d\TH:i:s.u\Z')`.
`salida` = `'sha256:'.hash('sha256', $solicitud->clave)`. `objeto` del asiento = el titular si
`ReferenciaDeTitular::valida`, si no `'titular:no-valido'`. `categoriasOrdenadas` = `categorias` con `sort(…, SORT_STRING)`.

0. **Actor.** Válido solo si (`str_starts_with($actor, 'sistema:')` y `Codigo::valido(substr($actor, 8))`) o
   `ReferenciaDeTitular::valida($actor)`. Si no → `DatoDeSalidaInvalido('salida: actor no es válido.')` (sin el
   valor en el mensaje). Nada se consulta, escribe, asienta ni envía: el `actor` iría al asiento inmutable, y un
   actor inválido es un error de quien llama, no una solicitud que rechazar con asiento.
   Después, si `$base->transactionLevel() > 0` → `\LogicException('salida: no se envía dentro de una transacción
   abierta.')` (el asiento de intención tiene que quedar **confirmado** antes de enviar). Nada se escribe.
0b. **Aislamiento en MariaDB** *(crítica r2, objeciones 5 y r3-1/2)*. Se ejecuta **fuera de toda transacción,
   inmediatamente antes de abrir la de la fase 1** (orden fijo: paso 0 actor → `transactionLevel()` → 0b →
   `$base->transaction(…)`), una vez por instancia (propiedad `private bool $aislamientoAjustado = false;`, como
   `BitacoraEnBase.php:20`), literalmente:
   ```php
   if (! $this->aislamientoAjustado) {
       if ($this->base instanceof \Illuminate\Database\Connection && $this->base->getDriverName() === 'mariadb'
           && $this->base->select("SHOW VARIABLES LIKE 'innodb_snapshot_isolation'") !== []) {
           $this->base->statement('SET SESSION innodb_snapshot_isolation = OFF');
       }
       $this->aislamientoAjustado = true;
   }
   ```
   Sin `try` ni `getMessage(` (la higiene de la Tarea 6 los prohíbe en `src/Salida`). Motivo: el patrón
   lectura-sin-bloqueo → `lockForUpdate` falla en MariaDB 11.8 con el error 1020 mientras ese aislamiento esté en
   `ON` (`src/Bitacora/BitacoraEnBase.php:36-66`, 16 de 20 procesos el 5-dic). La única evidencia de 0b es la
   corrida de la CI en MariaDB (`ci.yml:128`) que registra el orquestador: en local `AislamientoTest` pasa por la
   rama SQLite y no tiene rojo verificable.
1. **Fase 1**, dentro de `$base->transaction(function () { … }, self::INTENTOS)`:
   a. Igual que `BitacoraEnBase` (lectura sin bloqueo antes de nacer, para no tomar bloqueo de hueco en
      MariaDB): `exists()` por `(inquilino_id, clave)`; si no existe, `insertOrIgnore` con `estado 'nueva'`,
      `intentos 0`, `motivo null`, `huella`, `actualizado instante`; después `lockForUpdate()->first()`.
   b. `fila.huella !== huella` → `ClaveDeSalidaReutilizada` (nada se envía ni se asienta).
   c. *(Tarea 5)* `estado` `enviada` → `ResultadoDeSalida(Enviada, null, true)`; `rechazada` →
      `ResultadoDeSalida(Rechazada, fila.motivo, true)`; `intentada` → `ResultadoDeSalida(EnCurso, null, true)`.
      Ninguno asienta ni envía. **Hasta la Tarea 5**, una fila que ya existía (estado distinto de `nueva`) lanza
      `ClaveDeSalidaReutilizada`.
   d. Estado `nueva` (o `fallida`, desde la Tarea 5): motivo de rechazo, **en este orden**, el primero que aplique:
      1. titular no válido → `titular_no_valido`;
      2. `destinatarios->destino(destinatario) === null` → `destinatario_desconocido`;
      3. alguna clave de `datos` no está en `categorias` → `categoria_no_declarada`;
      4. alguna categoría no está en `destino->categorias` → `categoria_no_permitida`;
      5. `consentimientos->veredicto($inquilino, titular, finalidad, instante)`: si lanza cualquier `\Throwable` →
         `consentimiento_ilegible`; si el veredicto no cubre → su `value` (`sin_cobertura`, `vencido`, `revocado`).
      La consulta de consentimiento solo ocurre si 1-4 pasaron, y **siempre antes** de cualquier asiento de esta
      llamada.
   e. Con motivo: `update` a `estado 'rechazada'`, `motivo`, `actualizado`; **después** asentar
      `AsientoNuevo('salida.rechazada', $actor, objeto, ['categorias' => categoriasOrdenadas, 'destinatario' =>
      …, 'finalidad' => …, 'motivo' => motivo, 'salida' => salida])`; devolver `ResultadoDeSalida(Rechazada, motivo, false)`.
   f. Sin motivo: `intento = fila.intentos + 1`; `update` a `estado 'intentada'`, `intentos = intento`,
      `motivo null`, `actualizado`; **después** asentar `AsientoNuevo('salida.intentada', $actor, objeto,
      ['base_licitud' => 'consentimiento', 'categorias' => …, 'destinatario' => …, 'finalidad' => …,
      'intento' => intento, 'salida' => salida, 'veredicto' => 'cubierto'])`. Fin de la fase.
   El asiento es siempre lo último de la transacción: si falla, la fila vuelve atrás y no se envía nada. Lo comprueban
   `BitacoraEnMemoria::$estadosAlAsentar` y los tests «actualiza la fila antes…» de `RechazoTest` y `EnvioTest`
   (crítica ronda 5, objeción 5: si se asienta antes del `update`, el estado anotado sería `nueva` o `intentada`).
   *Hasta la Tarea 4*, el camino f lanza `\LogicException('salida: envío no implementado.')` en vez de asentar.
   **Contrato interno fase 1 → fase 2 (crítica r3, objeción 4):** el closure de la fase 1 devuelve
   `ResultadoDeSalida|array{0: Destino, 1: int}` (destino e intento, con ese docblock `@return` en el closure). Si es
   `ResultadoDeSalida` (caminos c y e) se devuelve tal cual; si no, se desestructura `[$destino, $intento]` y sigue la
   fase 2 **fuera** de la transacción. El transporte nunca se llama dentro del closure.
2. **Fase 2**, fuera de toda transacción: `carga` = `datos` con `ksort`; `transporte->enviar(destino, clave, carga)`
   dentro de `try { … } catch (\Throwable) { $fallo = true; }`. **No** se lee, guarda, asienta ni registra el
   mensaje de la excepción.
3. **Fase 3**, en `$base->transaction(…, self::INTENTOS)`: `update … where inquilino_id, clave, estado =
   'intentada', intentos = intento` a `enviada` (motivo null) o a `fallida` (motivo `envio_fallido`); si no afecta
   exactamente una fila → `\RuntimeException('salida: el estado cambió durante el envío.')`. **Después** asentar
   `salida.enviada` con `['destinatario' => …, 'intento' => intento, 'salida' => salida]` o `salida.fallida` con
   `['destinatario' => …, 'intento' => intento, 'motivo' => 'envio_fallido', 'salida' => salida]`. Devolver
   `ResultadoDeSalida(Enviada, null, false)` o `ResultadoDeSalida(Fallida, 'envio_fallido', false)`.
   Si el asiento de la fase 3 falla, la excepción sube y la fila queda `intentada`: la bitácora nunca dice «enviada»
   sin que el envío haya vuelto bien, y un reintento devuelve `EnCurso` sin reenviar (reconciliación: fuera de alcance).

La puerta **no tiene logger**: ni `Log::`, ni `logger(`, ni `report(`, ni `getMessage(` en `src/Salida` ni en
`src/Consentimiento` (lo comprueba la Tarea 6). Toda consulta con parámetros enlazados.

## Procedimiento del orquestador (r2: sin caja ni motores locales)

Lo hace el arquitecto/orquestador, **nunca el constructor**, y no se commitea.

1. Rama `feature/salida-consentida-r2` desde `origin/develop` @ `41dfbb4` (hecho al escribir este plan) y
   `composer install` (hecho). Sellar desde el worktree:
   `ARQ_CRITICOS=opus env -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida bash $S/claude-arquitecto.sh sellar salida-consentida-r2`.
2. Lanzar un constructor por tarea (1 → 6, después la Tarea final) con la ruta del worktree, el slug y las «Reglas
   para el constructor». Entre tarea y tarea el orquestador comprueba `git -C <WT> status --short` (solo
   `.superpowers/` sin seguimiento) y que cada commit trae `Signed-off-by` y ninguna atribución a IA.
3. Tras la Tarea final local en verde: `git -C <WT> push -u origin feature/salida-consentida-r2`, PR a `develop`
   (`gh pr create -R Hefesto-spa/cumplimiento-abierto --base develop --head feature/salida-consentida-r2`) y la
   evidencia remota con
   `env -C <WT> bash $S/verificar.sh salida-consentida-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/cumplimiento-abierto'`
   (debe salir 0: incluye la matriz MariaDB/Postgres con `--fail-on-skipped` y el DCO).
   Si `ci-github.sh` sale distinto de 0 (crítica ronda 4, objeción 2): el orquestador copia el log del job que falló a
   `revision-N.md` y lanza otra ronda de constructor sobre la tarea afectada; push del arreglo y se repite este paso 3
   antes de `revisar`. Nunca `revisar` con la CI en rojo.
4. Revisión: `ARQUITECTO_CADENA=claude env -C <WT> bash $S/claude-arquitecto.sh revisar salida-consentida-r2`.
   **Decisión de César del 10-dic-2026** (brief del carril de cierre: «solo Claude Opus + modelos baratos, máximos
   subagentes»): crítica y revisión solo con Claude (`ARQ_CRITICOS=opus`, `ARQUITECTO_CADENA=claude`), sin MiniMax,
   Codex, Copilot, Gemini ni DeepSeek; el constructor es un subagente Claude Sonnet. Esta decisión reemplaza para
   este carril la cadena `copilot,codex,claude,claude-api,minimax` y `minimax-construye.sh` (crítica r2, objeciones
   6 y 7). Zona sensible: el APROBADO de Claude no lleva a merge; la PR queda abierta para la confirmación de otra
   casa.
   Salida 2 → otra ronda de constructor con `revision-N.md`. Zona sensible: sin merge.

## Tarea 1 — Consentimiento vigente: evaluador puro con los cuatro veredictos

Archivos: `src/Consentimiento/{DatoDeConsentimientoInvalido,Codigo,ReferenciaDeTitular,Veredicto,TipoDeHecho,HechoDeConsentimiento,EvaluadorDeConsentimiento,ConsultaDeConsentimiento,SinConsentimientos}.php`
y el test. Modelo de test: `tests/Unidad/Bitacora/DominioTest.php` (unidad, sin aplicación).

Test `tests/Unidad/Consentimiento/EvaluadorDeConsentimientoTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Bitacora\Inquilino;
use CumplimientoAbierto\Consentimiento\Codigo;
use CumplimientoAbierto\Consentimiento\DatoDeConsentimientoInvalido;
use CumplimientoAbierto\Consentimiento\EvaluadorDeConsentimiento;
use CumplimientoAbierto\Consentimiento\HechoDeConsentimiento;
use CumplimientoAbierto\Consentimiento\ReferenciaDeTitular;
use CumplimientoAbierto\Consentimiento\SinConsentimientos;
use CumplimientoAbierto\Consentimiento\TipoDeHecho;
use CumplimientoAbierto\Consentimiento\Veredicto;

function consTitular(): string
{
    return 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X';
}

function consOtroTitular(): string
{
    return 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3Y';
}

function consAhora(): string
{
    return '2026-12-01T10:00:00.000000Z';
}

function consOtorgado(int $secuencia, ?string $titular = null, string $finalidad = 'cobranza', ?string $vence = null): HechoDeConsentimiento
{
    return new HechoDeConsentimiento($secuencia, TipoDeHecho::Otorgado, $titular ?? consTitular(), $finalidad, $vence);
}

function consRevocado(int $secuencia, ?string $titular = null, string $finalidad = 'cobranza'): HechoDeConsentimiento
{
    return new HechoDeConsentimiento($secuencia, TipoDeHecho::Revocado, $titular ?? consTitular(), $finalidad);
}

/**
 * @param  list<HechoDeConsentimiento>  $hechos
 */
function consEvaluar(array $hechos, ?string $titular = null, string $finalidad = 'cobranza', ?string $instante = null): Veredicto
{
    return EvaluadorDeConsentimiento::evaluar($hechos, $titular ?? consTitular(), $finalidad, $instante ?? consAhora());
}

it('fija los cuatro veredictos y solo cubierto cubre', function (): void {
    expect(array_map(static fn (Veredicto $v): string => $v->value, Veredicto::cases()))
        ->toBe(['cubierto', 'sin_cobertura', 'vencido', 'revocado']);
    foreach (Veredicto::cases() as $veredicto) {
        expect($veredicto->cubre())->toBe($veredicto === Veredicto::Cubierto);
    }
});

it('cubre con un otorgamiento de ese titular y esa finalidad', function (): void {
    expect(consEvaluar([consOtorgado(1)]))->toBe(Veredicto::Cubierto);
});

it('no cubre sin hechos', function (): void {
    expect(consEvaluar([]))->toBe(Veredicto::SinCobertura);
});

it('aplica la revocación posterior en la cadena sea cual sea el orden de carga', function (): void {
    $otorga = consOtorgado(3);
    $revoca = consRevocado(7);

    expect(consEvaluar([$otorga, $revoca]))->toBe(Veredicto::Revocado)
        ->and(consEvaluar([$revoca, $otorga]))->toBe(Veredicto::Revocado);
});

it('manda el último hecho de la cadena y no el último cargado', function (): void {
    $a = consOtorgado(2);
    $b = consRevocado(4);
    $c = consOtorgado(9);

    expect(consEvaluar([$c, $b, $a]))->toBe(Veredicto::Cubierto)
        ->and(consEvaluar([$a, $c, $b]))->toBe(Veredicto::Cubierto)
        ->and(consEvaluar([$b, $a]))->toBe(Veredicto::Revocado)
        ->and(consEvaluar([consRevocado(9), consOtorgado(4), consOtorgado(2)]))->toBe(Veredicto::Revocado)
        ->and(consEvaluar([consOtorgado(2), consOtorgado(4), consRevocado(9)]))->toBe(Veredicto::Revocado);
});

it('el consentimiento de un titular nunca cubre a otro', function (): void {
    expect(consEvaluar([consOtorgado(1)], consOtroTitular()))->toBe(Veredicto::SinCobertura)
        ->and(consEvaluar([consOtorgado(1), consRevocado(2, consOtroTitular())]))->toBe(Veredicto::Cubierto)
        ->and(consEvaluar([consRevocado(1), consOtorgado(2, consOtroTitular())]))->toBe(Veredicto::Revocado);
});

it('sin una referencia de titular válida no cubre nunca', function (string $titular): void {
    expect(consEvaluar([consOtorgado(1)], $titular))->toBe(Veredicto::SinCobertura);
})->with([
    'vacía' => [''],
    'solo prefijo' => ['persona:'],
    'RUT con puntos' => ['persona:12.345.678-5'],
    'RUT sin puntos' => ['persona:123456785'],
    'nombre' => ['Juan Perez Soto'],
    'ULID sin prefijo' => ['01JDZQ8M4W6Y2V3K5N7P9R1T3X'],
    'ULID en minúsculas' => ['persona:01jdzq8m4w6y2v3k5n7p9r1t3x'],
]);

it('exige la misma finalidad', function (): void {
    expect(consEvaluar([consOtorgado(1, null, 'cobranza')], null, 'publicidad'))->toBe(Veredicto::SinCobertura)
        ->and(consEvaluar([consOtorgado(1)], null, 'Cobranza'))->toBe(Veredicto::SinCobertura)
        ->and(consEvaluar([consOtorgado(1, null, 'publicidad'), consRevocado(2, null, 'cobranza')], null, 'publicidad'))
        ->toBe(Veredicto::Cubierto);
});

it('vence en el instante indicado', function (): void {
    $hecho = consOtorgado(1, null, 'cobranza', '2026-12-01T10:00:00.000000Z');

    expect(consEvaluar([$hecho], null, 'cobranza', '2026-12-01T09:59:59.999999Z'))->toBe(Veredicto::Cubierto)
        ->and(consEvaluar([$hecho], null, 'cobranza', '2026-12-01T10:00:00.000000Z'))->toBe(Veredicto::Vencido)
        ->and(consEvaluar([$hecho], null, 'cobranza', '2026-12-02T00:00:00.000000Z'))->toBe(Veredicto::Vencido)
        ->and(consEvaluar([$hecho, consRevocado(2)], null, 'cobranza', '2026-12-02T00:00:00.000000Z'))->toBe(Veredicto::Revocado);
});

it('rechaza secuencias repetidas en lugar de elegir una', function (): void {
    expect(fn () => consEvaluar([consOtorgado(5), consRevocado(5)]))
        ->toThrow(DatoDeConsentimientoInvalido::class, 'consentimiento: secuencia repetida.')
        ->and(fn () => consEvaluar([consOtorgado(5), consRevocado(5, consOtroTitular())]))
        ->toThrow(DatoDeConsentimientoInvalido::class, 'consentimiento: secuencia repetida.');
});

it('rechaza un instante sin el formato de la bitácora', function (): void {
    expect(fn () => consEvaluar([consOtorgado(1)], null, 'cobranza', '2026-12-01 10:00:00'))
        ->toThrow(DatoDeConsentimientoInvalido::class, 'consentimiento: instante no es válido.');
});

it('rechaza hechos mal formados nombrando el campo', function (int $secuencia, string $tipo, string $titular, string $finalidad, ?string $vence, string $mensaje): void {
    expect(fn () => new HechoDeConsentimiento($secuencia, TipoDeHecho::from($tipo), $titular, $finalidad, $vence))
        ->toThrow(DatoDeConsentimientoInvalido::class, $mensaje);
})->with([
    'secuencia cero' => [0, 'otorgado', 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', 'cobranza', null, 'consentimiento: secuencia no es válida.'],
    'titular RUT' => [1, 'otorgado', 'persona:12.345.678-5', 'cobranza', null, 'consentimiento: titular no es válido.'],
    'titular vacío' => [1, 'otorgado', '', 'cobranza', null, 'consentimiento: titular no es válido.'],
    'finalidad con mayúscula' => [1, 'otorgado', 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', 'Cobranza', null, 'consentimiento: finalidad no es válida.'],
    'vence sin formato' => [1, 'otorgado', 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', 'cobranza', '2026-12-01', 'consentimiento: vence no es válido.'],
    'revocación con vencimiento' => [1, 'revocado', 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', 'cobranza', '2026-12-01T10:00:00.000000Z', 'consentimiento: vence no es válido.'],
]);

it('no repite el titular rechazado en el mensaje', function (): void {
    try {
        consOtorgado(1, 'persona:12.345.678-5');
    } catch (DatoDeConsentimientoInvalido $e) {
        expect($e->getMessage())->not->toContain('12.345.678')->and($e->getMessage())->not->toContain('persona:');

        return;
    }

    throw new RuntimeException('no lanzó');
});

it('acepta como titular solo una referencia opaca con ULID', function (string $referencia, bool $valida): void {
    expect(ReferenciaDeTitular::valida($referencia))->toBe($valida);
})->with([
    ['persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', true],
    ['cliente:7'.str_repeat('Z', 25), true],
    ['p123456785:01JDZQ8M4W6Y2V3K5N7P9R1T3X', false],
    ['rut12_345678:01JDZQ8M4W6Y2V3K5N7P9R1T3X', false],
    // Límite conocido y fijado: la forma no prueba el origen; un RUT disfrazado de ULID pasa (ver docs/salidas.md).
    ['persona:'.str_repeat('0', 17).'123456785', true],
    ['persona:01JDZQ8M4W6Y2V3K5N7P9R1T3', false],
    ['persona:81JDZQ8M4W6Y2V3K5N7P9R1T3X', false],
    ['persona:01JDZQ8M4W6Y2V3K5N7P9R1TIX', false],
    ['persona:01JDZQ8M4W6Y2V3K5N7P9R1TUX', false],
    ['persona:01jdzq8m4w6y2v3k5n7p9r1t3x', false],
    ['Persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', false],
    ['persona:12.345.678-5', false],
    ['persona:12345678-5', false],
    ['persona:123456785', false],
    ['titular:Juan_Perez_Soto', false],
    ['Juan Perez', false],
    ['', false],
    ["persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X\n", false],
]);

it('valida códigos con la lista blanca de la bitácora', function (string $codigo, bool $valido): void {
    expect(Codigo::valido($codigo))->toBe($valido);
})->with([
    ['cobranza', true],
    ['pasarela_pagos', true],
    ['r1', true],
    ['a', true],
    ['Cobranza', false],
    ['1cobranza', false],
    ['', false],
    ['co-branza', false],
    ['co.branza', false],
    [str_repeat('a', 33), false],
    ['f1234567', false],
    ['abcdefabcdefabcdef', false],
    ['correo@x', false],
]);

it('falla cerrado por omisión: sin consentimientos registrados nada cubre', function (): void {
    $consulta = new SinConsentimientos;

    expect($consulta->veredicto(Inquilino::de('inquilino-a'), consTitular(), 'cobranza', consAhora()))
        ->toBe(Veredicto::SinCobertura);
});
```

Verificación:
- (línea base, antes de escribir nada) `bash $S/verificar.sh salida-consentida-r2 1 'vendor/bin/pest'` → `370 passed`,
  `10 skipped`, salida 0 (los 10 omitidos son de motor y corren en la CI).
- `bash $S/verificar.sh salida-consentida-r2 1 --rojo 'vendor/bin/pest tests/Unidad/Consentimiento'`
- `bash $S/verificar.sh salida-consentida-r2 1 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh salida-consentida-r2 1 'vendor/bin/pint --test'` (antes, `vendor/bin/pint <archivos de la tarea>`: única edición admitida sobre los tests copiados, solo formato)
- (código) `bash $S/verificar.sh salida-consentida-r2 1 'vendor/bin/pest tests/Unidad/Consentimiento'`
  → todo verde.

Criterios: los defectos de probanza :56 (orden de carga) y :127 (titular ausente o ajeno) quedan como casos que
fallan si se revierte la guarda (ordenar por secuencia; filtrar por titular válido y exacto). Se comprueba con dos
rojos de mutación **después del commit** de abajo (crítica ronda 4, objeción 3), uno a la vez, con el mismo
procedimiento que el de la Tarea 6:
1. Quitar el `usort` (paso 5 del contrato) →
   `bash $S/verificar.sh salida-consentida-r2 1 --rojo 'vendor/bin/pest tests/Unidad/Consentimiento --filter="manda el último hecho"'`
   (debe salir 0); revertir con el editor; `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida diff --quiet -- src/Consentimiento` en 0.
2. Quitar la condición `titular === $titular` del filtro (paso 4 del contrato) →
   `bash $S/verificar.sh salida-consentida-r2 1 --rojo 'vendor/bin/pest tests/Unidad/Consentimiento --filter="nunca cubre a otro"'`
   (debe salir 0); revertir con el editor; `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida diff --quiet -- src/Consentimiento` en 0.
3. Repetir el verde `bash $S/verificar.sh salida-consentida-r2 1 'vendor/bin/pest tests/Unidad/Consentimiento'`.
Si una mutación no produce rojo, revertir, parar y reportar: el test no detecta ese defecto. Si el diff no queda
limpio, `bloqueo.md` y parar.
Commit: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- src/Consentimiento tests/Unidad/Consentimiento` y después `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- src/Consentimiento tests/Unidad/Consentimiento -m "Consentimiento: evaluador puro del consentimiento vigente (orden de la cadena, titular exacto y obligatorio, cuatro veredictos)"`

## Tarea 2 — Destinatarios desde una lista configurada y solicitud validada

Archivos: `src/Salida/{DatoDeSalidaInvalido,Destino,CatalogoDeDestinatarios,SolicitudDeSalida,DireccionPublica}.php`
y los dos tests (`DestinatariosYSolicitudTest.php` y `DireccionPublicaTest.php`). `DireccionPublica` sigue
§Contrato al pie de la letra (lista `REDES` en hexadecimal y `enRed` exactos).

Test `tests/Unidad/Salida/DestinatariosYSolicitudTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Salida\CatalogoDeDestinatarios;
use CumplimientoAbierto\Salida\DatoDeSalidaInvalido;
use CumplimientoAbierto\Salida\Destino;
use CumplimientoAbierto\Salida\SolicitudDeSalida;

function salCatalogo(string $url): CatalogoDeDestinatarios
{
    return new CatalogoDeDestinatarios(['pasarela' => ['url' => $url, 'categorias' => ['correo', 'rut']]]);
}

it('resuelve un destinatario configurado solo por su código', function (): void {
    $catalogo = salCatalogo('https://receptor.example/entrada');
    $destino = $catalogo->destino('pasarela');

    expect($destino)->toBeInstanceOf(Destino::class);
    assert($destino instanceof Destino);
    expect($destino->codigo)->toBe('pasarela')
        ->and($destino->url)->toBe('https://receptor.example/entrada')
        ->and($destino->categorias)->toBe(['correo', 'rut'])
        ->and($catalogo->destino('otro'))->toBeNull()
        ->and($catalogo->destino('https://receptor.example/entrada'))->toBeNull()
        ->and($catalogo->destino('Pasarela'))->toBeNull();
});

it('acepta el puerto 443 explícito', function (): void {
    expect(salCatalogo('https://receptor.example:443/entrada')->destino('pasarela'))->toBeInstanceOf(Destino::class);
});

it('rechaza al cargar toda URL que abriría un SSRF', function (string $url): void {
    expect(fn () => salCatalogo($url))
        ->toThrow(DatoDeSalidaInvalido::class, 'destinatarios: configuración no válida.');
})->with([
    'http' => ['http://receptor.example/entrada'],
    'ip v4 literal' => ['https://192.0.2.10/entrada'],
    'ip v6 literal' => ['https://[2001:db8::1]/entrada'],
    'localhost' => ['https://localhost/entrada'],
    'sufijo localhost' => ['https://api.localhost/entrada'],
    'tld interno local' => ['https://receptor.'.'local/entrada'],
    'tld interno internal' => ['https://receptor.'.'internal/entrada'],
    'tld interno corp' => ['https://receptor.'.'corp/entrada'],
    'credenciales' => ['https://usuario:clave'.chr(64).'receptor.example/entrada'],
    'arroba engañosa' => ['https://receptor.example'.chr(64).'192.0.2.10/entrada'],
    'puerto' => ['https://receptor.example:8443/entrada'],
    'consulta' => ['https://receptor.example/entrada?token=abc'],
    'fragmento' => ['https://receptor.example/entrada#x'],
    'mayúsculas' => ['https://Receptor.example/entrada'],
    'espacio inicial' => [' https://receptor.example/entrada'],
    'salto de línea' => ["https://receptor.example/entrada\n"],
    'barra invertida' => ['https://receptor.example\\'.chr(64).'192.0.2.10/entrada'],
    'archivo' => ['file:///etc/passwd'],
    'gopher' => ['gopher://receptor.example/'],
    'vacía' => [''],
]);

it('rechaza configuraciones mal formadas', /** @param array<mixed> $configuracion */ function (array $configuracion): void {
    expect(fn () => new CatalogoDeDestinatarios($configuracion))
        ->toThrow(DatoDeSalidaInvalido::class, 'destinatarios: configuración no válida.');
})->with([
    'código inválido' => [['Pasarela' => ['url' => 'https://receptor.example/entrada', 'categorias' => ['correo']]]],
    'sin categorías' => [['pasarela' => ['url' => 'https://receptor.example/entrada', 'categorias' => []]]],
    'categoría inválida' => [['pasarela' => ['url' => 'https://receptor.example/entrada', 'categorias' => ['Correo']]]],
    'categoría repetida' => [['pasarela' => ['url' => 'https://receptor.example/entrada', 'categorias' => ['rut', 'rut']]]],
    'sin url' => [['pasarela' => ['categorias' => ['correo']]]],
    'clave de más' => [['pasarela' => ['url' => 'https://receptor.example/entrada', 'categorias' => ['correo'], 'host' => 'x']]],
    'categoría no cadena' => [['pasarela' => ['url' => 'https://receptor.example/entrada', 'categorias' => [5]]]],
    'url no cadena' => [['pasarela' => ['url' => 5, 'categorias' => ['correo']]]],
    'valor no arreglo' => [['pasarela' => 'https://receptor.example/entrada']],
    'clave numérica' => [[0 => ['url' => 'https://receptor.example/entrada', 'categorias' => ['correo']]]],
]);

it('construye una solicitud válida y deja el titular para la puerta', function (): void {
    $solicitud = new SolicitudDeSalida('01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'persona:12.345.678-5', 'cobranza', 'pasarela', ['correo', 'rut'], ['correo' => 'ana@correo.example', 'rut' => '12.345.678-5']);

    expect($solicitud->titular)->toBe('persona:12.345.678-5')
        ->and($solicitud->categorias)->toBe(['correo', 'rut'])
        ->and($solicitud->datos)->toBe(['correo' => 'ana@correo.example', 'rut' => '12.345.678-5']);
});

it('valida la solicitud nombrando el campo', /**
 * @param  array<mixed>  $categorias
 * @param  array<mixed>  $datos
 */ function (string $clave, string $finalidad, string $destinatario, array $categorias, array $datos, string $mensaje): void {
    expect(fn () => new SolicitudDeSalida($clave, 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', $finalidad, $destinatario, $categorias, $datos))
        ->toThrow(DatoDeSalidaInvalido::class, $mensaje);
})->with([
    'clave vacía' => ['', 'cobranza', 'pasarela', ['rut'], ['rut' => 'x'], 'salida: clave no es válida.'],
    'clave minúscula' => ['01je0q5m7w9y1v3k5n7p9r1t3a', 'cobranza', 'pasarela', ['rut'], ['rut' => 'x'], 'salida: clave no es válida.'],
    'clave RUT' => ['12.345.678-5', 'cobranza', 'pasarela', ['rut'], ['rut' => 'x'], 'salida: clave no es válida.'],
    'finalidad' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'Cobranza', 'pasarela', ['rut'], ['rut' => 'x'], 'salida: finalidad no es válida.'],
    'destinatario URL' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'https://receptor.example/entrada', ['rut'], ['rut' => 'x'], 'salida: destinatario no es válido.'],
    'categorías vacías' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', [], ['rut' => 'x'], 'salida: categorias no es válido.'],
    'categoría repetida' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['rut', 'rut'], ['rut' => 'x'], 'salida: categorias no es válido.'],
    'categoría inválida' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['Rut'], ['rut' => 'x'], 'salida: categorias no es válido.'],
    'categorías como mapa' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['a' => 'rut'], ['rut' => 'x'], 'salida: categorias no es válido.'],
    'datos vacíos' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['rut'], [], 'salida: datos no es válido.'],
    'datos como lista' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['rut'], ['x'], 'salida: datos no es válido.'],
    'clave de dato inválida' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['rut'], ['Rut' => 'x'], 'salida: datos no es válido.'],
    'valor no cadena' => ['01JE0Q5M7W9Y1V3K5N7P9R1T3A', 'cobranza', 'pasarela', ['rut'], ['rut' => 5], 'salida: datos no es válido.'],
]);

it('no repite valores en los mensajes de error', function (): void {
    try {
        new SolicitudDeSalida('12.345.678-5', 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X', 'cobranza', 'pasarela', ['rut'], ['rut' => 'x']);
    } catch (DatoDeSalidaInvalido $e) {
        expect($e->getMessage())->not->toContain('12.345.678');

        return;
    }

    throw new RuntimeException('no lanzó');
});
```

Test `tests/Unidad/Salida/DireccionPublicaTest.php` (las IP se arman por partes: la guardia de publicación marca
toda IP literal no reservada en el árbol):

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Salida\DireccionPublica;

function salV4(int ...$octetos): string
{
    return implode('.', $octetos);
}

function salV6(string ...$grupos): string
{
    return implode(':', $grupos);
}

it('acepta solo direcciones públicas en forma canónica', function (string $ip, bool $publica): void {
    expect(DireccionPublica::valida($ip))->toBe($publica);
})->with([
    'v4 pública' => [salV4(93, 184, 215, 14), true],
    'v4 pública 2' => [salV4(1, 1, 1, 1), true],
    'v4 justo fuera de 172.16/12' => [salV4(172, 32, 0, 1), true],
    'v4 justo fuera de 100.64/10' => [salV4(100, 128, 0, 1), true],
    'v6 pública' => [salV6('2606', '4700', '', '1111'), true],
    'v6 pública fuera del bloque IETF 2001/23' => [salV6('2001', '4860', '4860', '', '8888'), true],
    'privada 10' => [salV4(10, 0, 0, 1), false],
    'privada 172.16' => [salV4(172, 16, 0, 1), false],
    'privada 172.31' => [salV4(172, 31, 255, 255), false],
    'privada 192.168' => [salV4(192, 168, 1, 1), false],
    'loopback' => [salV4(127, 0, 0, 1), false],
    'metadatos de nube' => [salV4(169, 254, 169, 254), false],
    'cgnat' => [salV4(100, 64, 0, 1), false],
    'cero' => [salV4(0, 0, 0, 0), false],
    'difusión' => [salV4(255, 255, 255, 255), false],
    'multidifusión' => [salV4(224, 0, 0, 1), false],
    'documentación' => [salV4(192, 0, 2, 10), false],
    'pruebas de rendimiento' => [salV4(198, 18, 0, 1), false],
    'v6 loopback' => [salV6('', '', '1'), false],
    'v6 sin especificar' => [salV6('', '', ''), false],
    'v6 con v4 mapeada' => [salV6('', '', 'ffff', '7f00', '1'), false],
    'v6 nat64' => [salV6('64', 'ff9b', '', '7f00', '1'), false],
    'v6 única local' => [salV6('fd00', '', '1'), false],
    'v6 enlace local' => [salV6('fe80', '', '1'), false],
    'v6 multidifusión' => [salV6('ff02', '', '1'), false],
    'v6 documentación' => [salV6('2001', 'db8', '', '1'), false],
    'v6 documentación nueva' => [salV6('3fff', '', '1'), false],
    'v6 6to4' => [salV6('2002', '7f00', '1', '', '1'), false],
    'v6 pública en minúsculas' => [salV6('2a00', '1450', '4001', '', 'abcd'), true],
    'v6 en mayúsculas' => [strtoupper(salV6('2a00', '1450', '4001', '', 'abcd')), false],
    'v4 con cero a la izquierda' => ['0'.salV4(93, 184, 215, 14), false],
    'v4 corta' => [salV4(127, 1), false],
    'nombre' => ['receptor.example', false],
    'vacía' => ['', false],
]);
```

Verificación:
- `bash $S/verificar.sh salida-consentida-r2 2 --rojo 'vendor/bin/pest tests/Unidad/Salida'`
- (código) `bash $S/verificar.sh salida-consentida-r2 2 'vendor/bin/pest tests/Unidad/Salida'`

PHPStan nivel 8 analiza también `tests/`: el contrato de `SolicitudDeSalida` de §Contrato (parámetros
`array<mixed>` no promovidos, propiedades `list<string>` y `array<string, string>` reconstruidas) es el que hace
que los datasets inválidos tipen; no se edita el test ni se agregan `ignoreErrors`.
- `bash $S/verificar.sh salida-consentida-r2 2 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh salida-consentida-r2 2 'php bin/guardia-publicacion'`
- `bash $S/verificar.sh salida-consentida-r2 2 'vendor/bin/pint --test'` (antes, `vendor/bin/pint <archivos de la tarea>`: única edición admitida sobre los tests copiados, solo formato)
Commit: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- src/Salida tests/Unidad/Salida` y después `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- src/Salida tests/Unidad/Salida -m "Salida: destinatarios solo desde la lista configurada (el cliente no elige el host), solicitud validada sin valores en los mensajes y comprobación de IP pública para el transporte"`

## Tarea 3 — La puerta rechaza sin enviar y deja el asiento de rechazo

Archivos: migración `database/migrations/2026_12_01_000001_crear_salidas_a_terceros.php`,
`src/Salida/{Base/TablaDeSalidas,TransporteDeSalida,EstadoDeSalida,ResultadoDeSalida,ClaveDeSalidaReutilizada,SalidaATerceros}.php`;
apoyo de pruebas `tests/Soporte/{BitacoraEnMemoria,ConsentimientosEnMemoria,TransporteDeRegistro,EscenarioDeSalida}.php`;
en `tests/Pest.php` **una línea más**, después de la de `Integracion/Bitacora`:
`pest()->use(DatabaseMigrations::class)->in('Integracion/Salida');`
Alcance de `SalidaATerceros` en esta tarea: pasos 0 (actor y transacción), 0b, 1a, 1b, 1d y 1e del orden exacto; una
fila ya existente lanza `ClaveDeSalidaReutilizada`; el camino sin motivo lanza
`LogicException('salida: envío no implementado.')`. En esta tarea `TransporteDeSalida $transporte` es parámetro del
constructor **no promovido** y no se asigna a ninguna propiedad (PHPStan no avisa por un parámetro sin usar, sí por
una propiedad nunca leída); en la Tarea 4 pasa a `private readonly TransporteDeSalida $transporte`.

`src/Salida/TransporteDeSalida.php`, con este docblock **exacto** (lo comprueba la higiene de la Tarea 6):

```php
<?php

declare(strict_types=1);

namespace CumplimientoAbierto\Salida;

/**
 * Entrega la carga a un destino del catálogo. Lanza cualquier \Throwable si la entrega no quedó confirmada.
 *
 * Toda implementación DEBE cumplir lo que la puerta no puede hacer por ella:
 * - no seguir redirecciones: una respuesta 3xx es un fallo, nunca un salto a otro host;
 * - resolver el nombre del destino al conectar, comprobar cada IP resuelta con DireccionPublica::valida y conectar
 *   a una IP pública ya comprobada, fijada para esa conexión, sin volver a resolver (contra el re-enlace de DNS);
 * - acotar el tiempo de conexión, el tiempo total y el tamaño de la respuesta;
 * - no registrar la carga ni el cuerpo de la respuesta;
 * - enviar la clave como clave de idempotencia al destino.
 */
interface TransporteDeSalida
{
    /**
     * @param  array<string, string>  $carga
     */
    public function enviar(Destino $destino, string $clave, array $carga): void;
}
```

Apoyo de pruebas (copiar tal cual; namespace `CumplimientoAbierto\Pruebas\Soporte`):

`tests/Soporte/BitacoraEnMemoria.php`
```php
<?php

declare(strict_types=1);

namespace CumplimientoAbierto\Pruebas\Soporte;

use CumplimientoAbierto\Bitacora\Asiento;
use CumplimientoAbierto\Bitacora\AsientoNuevo;
use CumplimientoAbierto\Bitacora\Bitacora;
use CumplimientoAbierto\Bitacora\Eslabon;
use CumplimientoAbierto\Bitacora\Inquilino;
use CumplimientoAbierto\Salida\Base\TablaDeSalidas;
use DateTimeZone;
use Illuminate\Support\Facades\DB;
use Psr\Clock\ClockInterface;
use RuntimeException;

/**
 * Doble de la bitácora para la puerta de salida: encadena igual que la real, puede fallar a pedido y anota el
 * estado de la fila de la salida en el momento de cada asiento.
 */
final class BitacoraEnMemoria implements Bitacora
{
    /** @var list<Asiento> */
    public array $asientos = [];

    /** @var list<string|null> */
    public array $estadosAlAsentar = [];

    private ?string $fallarEn = null;

    public function __construct(private readonly ClockInterface $reloj) {}

    public function fallarEn(?string $tipo): void
    {
        $this->fallarEn = $tipo;
    }

    public function asentar(Inquilino $inquilino, AsientoNuevo $asiento): Asiento
    {
        if ($this->fallarEn === $asiento->tipo) {
            throw new RuntimeException('bitacora de prueba: fallo provocado.');
        }

        $salida = $asiento->metadatos['salida'] ?? null;
        if (is_string($salida)) {
            $estado = null;
            foreach (DB::table(TablaDeSalidas::NOMBRE)->where('inquilino_id', $inquilino->id)->get(['clave', 'estado']) as $fila) {
                if (is_string($fila->clave) && 'sha256:'.hash('sha256', $fila->clave) === $salida) {
                    $estado = is_string($fila->estado) ? $fila->estado : null;
                }
            }
            $this->estadosAlAsentar[] = $estado;
        }

        $previos = array_values(array_filter(
            $this->asientos,
            static fn (Asiento $a): bool => $a->inquilino === $inquilino->id,
        ));
        $anterior = $previos === [] ? Eslabon::GENESIS : $previos[count($previos) - 1]->hash;
        $instante = $this->reloj->now()->setTimezone(new DateTimeZone('UTC'))->format('Y-m-d\TH:i:s.u\Z');
        $secuencia = count($previos) + 1;

        $sinHash = new Asiento($inquilino->id, $secuencia, Asiento::VERSION, $instante, $asiento->tipo,
            $asiento->actor, $asiento->objeto, $asiento->metadatos, $anterior, '');
        $sellado = new Asiento($inquilino->id, $secuencia, Asiento::VERSION, $instante, $asiento->tipo,
            $asiento->actor, $asiento->objeto, $asiento->metadatos, $anterior,
            Eslabon::hash($anterior, $sinHash->canonico()));

        $this->asientos[] = $sellado;

        return $sellado;
    }

    /**
     * @return list<string>
     */
    public function tipos(): array
    {
        return array_map(static fn (Asiento $a): string => $a->tipo, $this->asientos);
    }
}
```

`tests/Soporte/ConsentimientosEnMemoria.php`
```php
<?php

declare(strict_types=1);

namespace CumplimientoAbierto\Pruebas\Soporte;

use CumplimientoAbierto\Bitacora\Inquilino;
use CumplimientoAbierto\Consentimiento\ConsultaDeConsentimiento;
use CumplimientoAbierto\Consentimiento\EvaluadorDeConsentimiento;
use CumplimientoAbierto\Consentimiento\HechoDeConsentimiento;
use CumplimientoAbierto\Consentimiento\Veredicto;
use RuntimeException;

/**
 * Doble de la consulta de C4: guarda hechos por inquilino y anota cuántos asientos había al consultar.
 */
final class ConsentimientosEnMemoria implements ConsultaDeConsentimiento
{
    /** @var array<string, list<HechoDeConsentimiento>> */
    private array $hechos = [];

    public int $consultas = 0;

    /** @var list<int> */
    public array $asientosAlConsultar = [];

    public bool $ilegible = false;

    public function __construct(private readonly BitacoraEnMemoria $bitacora) {}

    public function agregar(Inquilino $inquilino, HechoDeConsentimiento $hecho): void
    {
        $this->hechos[$inquilino->id][] = $hecho;
    }

    public function veredicto(Inquilino $inquilino, string $titular, string $finalidad, string $instante): Veredicto
    {
        $this->consultas++;
        $this->asientosAlConsultar[] = count($this->bitacora->asientos);

        if ($this->ilegible) {
            throw new RuntimeException('consentimientos de prueba: lectura fallida.');
        }

        return EvaluadorDeConsentimiento::evaluar($this->hechos[$inquilino->id] ?? [], $titular, $finalidad, $instante);
    }
}
```

`tests/Soporte/TransporteDeRegistro.php`
```php
<?php

declare(strict_types=1);

namespace CumplimientoAbierto\Pruebas\Soporte;

use CumplimientoAbierto\Salida\Base\TablaDeSalidas;
use CumplimientoAbierto\Salida\Destino;
use CumplimientoAbierto\Salida\TransporteDeSalida;
use Illuminate\Support\Facades\DB;
use LogicException;
use Throwable;

/**
 * Doble del transporte. Se niega a entregar si el último asiento no es la intención de esta misma salida,
 * y anota el nivel de transacción y el estado de la fila en el momento del envío.
 */
final class TransporteDeRegistro implements TransporteDeSalida
{
    /** @var list<array{destino: Destino, clave: string, carga: array<string, string>}> */
    public array $envios = [];

    /** @var list<int> */
    public array $niveles = [];

    /** @var list<string|null> */
    public array $estadosAlEnviar = [];

    /** @var list<string> */
    public array $violaciones = [];

    public ?Throwable $falla = null;

    /** Se invoca tras registrar el envío (Tarea 4: simula que el estado cambia durante el envío). */
    public ?\Closure $alEnviar = null;

    public function __construct(private readonly BitacoraEnMemoria $bitacora) {}

    public function enviar(Destino $destino, string $clave, array $carga): void
    {
        $this->niveles[] = DB::transactionLevel();
        $estado = DB::table(TablaDeSalidas::NOMBRE)->where('clave', $clave)->value('estado');
        $this->estadosAlEnviar[] = is_string($estado) ? $estado : null;

        $asientos = $this->bitacora->asientos;
        $ultimo = $asientos === [] ? null : $asientos[count($asientos) - 1];
        if ($ultimo === null
            || $ultimo->tipo !== 'salida.intentada'
            || ($ultimo->metadatos['salida'] ?? null) !== 'sha256:'.hash('sha256', $clave)) {
            $this->violaciones[] = 'envio_sin_intencion';

            throw new LogicException('transporte de prueba: envío sin asiento de intención.');
        }

        $this->envios[] = ['destino' => $destino, 'clave' => $clave, 'carga' => $carga];

        if ($this->alEnviar !== null) {
            ($this->alEnviar)();
        }

        if ($this->falla !== null) {
            throw $this->falla;
        }
    }
}
```

`tests/Soporte/EscenarioDeSalida.php`
```php
<?php

declare(strict_types=1);

namespace CumplimientoAbierto\Pruebas\Soporte;

use CumplimientoAbierto\Bitacora\Inquilino;
use CumplimientoAbierto\Consentimiento\HechoDeConsentimiento;
use CumplimientoAbierto\Consentimiento\TipoDeHecho;
use CumplimientoAbierto\Salida\Base\TablaDeSalidas;
use CumplimientoAbierto\Salida\CatalogoDeDestinatarios;
use CumplimientoAbierto\Salida\SalidaATerceros;
use CumplimientoAbierto\Salida\SolicitudDeSalida;
use Illuminate\Support\Facades\DB;

final class EscenarioDeSalida
{
    public const string TITULAR = 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3X';

    public const string OTRO_TITULAR = 'persona:01JDZQ8M4W6Y2V3K5N7P9R1T3Y';

    public const string CLAVE = '01JE0Q5M7W9Y1V3K5N7P9R1T3A';

    public const string OTRA_CLAVE = '01JE0Q5M7W9Y1V3K5N7P9R1T3B';

    public const string URL = 'https://receptor.example/entrada';

    public const string RUT = '12.345.678-5';

    public const string CORREO = 'ana@correo.example';

    public const string ACTOR = 'sistema:salida';

    public readonly RelojFijo $reloj;

    public readonly Inquilino $inquilino;

    public readonly BitacoraEnMemoria $bitacora;

    public readonly ConsentimientosEnMemoria $consentimientos;

    public readonly TransporteDeRegistro $transporte;

    public function __construct()
    {
        $this->reloj = new RelojFijo('2026-12-01T10:00:00.000000Z');
        $this->inquilino = Inquilino::de('inquilino-a');
        $this->bitacora = new BitacoraEnMemoria($this->reloj);
        $this->consentimientos = new ConsentimientosEnMemoria($this->bitacora);
        $this->transporte = new TransporteDeRegistro($this->bitacora);
    }

    public function puerta(): SalidaATerceros
    {
        return new SalidaATerceros(
            DB::connection(),
            $this->bitacora,
            $this->consentimientos,
            new CatalogoDeDestinatarios([
                'pasarela' => ['url' => self::URL, 'categorias' => ['correo', 'rut', 'telefono']],
            ]),
            $this->transporte,
            $this->reloj,
        );
    }

    public function otorgar(int $secuencia, string $titular = self::TITULAR, string $finalidad = 'cobranza', ?Inquilino $inquilino = null): void
    {
        $this->consentimientos->agregar($inquilino ?? $this->inquilino,
            new HechoDeConsentimiento($secuencia, TipoDeHecho::Otorgado, $titular, $finalidad));
    }

    public function revocar(int $secuencia, string $titular = self::TITULAR, string $finalidad = 'cobranza'): void
    {
        $this->consentimientos->agregar($this->inquilino,
            new HechoDeConsentimiento($secuencia, TipoDeHecho::Revocado, $titular, $finalidad));
    }

    /**
     * @param  list<string>  $categorias
     * @param  array<string, string>|null  $datos
     */
    public static function solicitud(
        string $clave = self::CLAVE,
        string $titular = self::TITULAR,
        array $categorias = ['correo', 'rut'],
        ?array $datos = null,
        string $destinatario = 'pasarela',
        string $finalidad = 'cobranza',
    ): SolicitudDeSalida {
        return new SolicitudDeSalida($clave, $titular, $finalidad, $destinatario, $categorias,
            $datos ?? ['correo' => self::CORREO, 'rut' => self::RUT]);
    }

    public static function huella(string $clave = self::CLAVE): string
    {
        return 'sha256:'.hash('sha256', $clave);
    }

    /**
     * @return list<array<mixed>>
     */
    public static function filas(): array
    {
        $filas = [];
        foreach (DB::table(TablaDeSalidas::NOMBRE)->orderBy('inquilino_id')->orderBy('clave')->get() as $fila) {
            $filas[] = (array) $fila;
        }

        return $filas;
    }
}
```

Test `tests/Integracion/Salida/RechazoTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Pruebas\Soporte\EscenarioDeSalida;
use CumplimientoAbierto\Salida\DatoDeSalidaInvalido;
use CumplimientoAbierto\Salida\EstadoDeSalida;

it('actualiza la fila antes del asiento de rechazo', function (): void {
    $e = new EscenarioDeSalida;

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->estado)->toBe(EstadoDeSalida::Rechazada)
        ->and($e->bitacora->estadosAlAsentar)->toBe(['rechazada']);
});

/**
 * @param  array<string, mixed>  $metadatos
 */
function salEsRechazo(EscenarioDeSalida $e, string $motivo, string $objeto, array $metadatos): void
{
    expect($e->transporte->envios)->toBe([])
        ->and($e->transporte->niveles)->toBe([])
        ->and($e->bitacora->tipos())->toBe(['salida.rechazada']);

    $asiento = $e->bitacora->asientos[0];
    expect($asiento->actor)->toBe(EscenarioDeSalida::ACTOR)
        ->and($asiento->objeto)->toBe($objeto)
        ->and($asiento->metadatos)->toEqual($metadatos);

    $filas = EscenarioDeSalida::filas();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]['inquilino_id'])->toBe('inquilino-a')
        ->and($filas[0]['clave'])->toBe(EscenarioDeSalida::CLAVE)
        ->and($filas[0]['estado'])->toBe('rechazada')
        ->and($filas[0]['motivo'])->toBe($motivo)
        ->and((int) $filas[0]['intentos'])->toBe(0);
}

/**
 * @param  list<string>  $categorias
 * @return array<string, mixed>
 */
function salMetadatosDeRechazo(string $motivo, array $categorias = ['correo', 'rut'], string $destinatario = 'pasarela'): array
{
    return [
        'categorias' => $categorias,
        'destinatario' => $destinatario,
        'finalidad' => 'cobranza',
        'motivo' => $motivo,
        'salida' => EscenarioDeSalida::huella(),
    ];
}

it('sin consentimiento no envía y deja el asiento de rechazo', function (): void {
    $e = new EscenarioDeSalida;

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->estado)->toBe(EstadoDeSalida::Rechazada)
        ->and($resultado->motivo)->toBe('sin_cobertura')
        ->and($resultado->repetida)->toBeFalse()
        ->and($e->consentimientos->consultas)->toBe(1)
        ->and($e->consentimientos->asientosAlConsultar)->toBe([0]);
    salEsRechazo($e, 'sin_cobertura', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('sin_cobertura'));
});

it('una revocación posterior en la cadena rechaza aunque se haya cargado antes', function (): void {
    $e = new EscenarioDeSalida;
    $e->revocar(7);
    $e->otorgar(3);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->estado)->toBe(EstadoDeSalida::Rechazada)->and($resultado->motivo)->toBe('revocado');
    salEsRechazo($e, 'revocado', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('revocado'));
});

it('el consentimiento de otro titular no cubre', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1, EscenarioDeSalida::OTRO_TITULAR);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->motivo)->toBe('sin_cobertura');
    salEsRechazo($e, 'sin_cobertura', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('sin_cobertura'));
});

it('el consentimiento para otra finalidad no cubre', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1, EscenarioDeSalida::TITULAR, 'publicidad');

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->motivo)->toBe('sin_cobertura');
});

it('sin referencia de titular válida rechaza sin consultar y sin guardar el valor', function (string $titular): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud(titular: $titular));

    expect($resultado->estado)->toBe(EstadoDeSalida::Rechazada)
        ->and($resultado->motivo)->toBe('titular_no_valido')
        ->and($e->consentimientos->consultas)->toBe(0);
    salEsRechazo($e, 'titular_no_valido', 'titular:no-valido', salMetadatosDeRechazo('titular_no_valido'));

    if ($titular !== '') {
        expect($e->bitacora->asientos[0]->canonico())->not->toContain($titular)
            ->and((string) json_encode(EscenarioDeSalida::filas()))->not->toContain($titular);
    }
})->with([
    'vacío' => [''],
    'RUT' => ['persona:12.345.678-5'],
    'RUT sin puntos' => ['persona:123456785'],
    'nombre' => ['Juan Perez Soto'],
]);

it('rechaza un destinatario que no está en la lista configurada', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud(destinatario: 'otro'));

    expect($resultado->motivo)->toBe('destinatario_desconocido')->and($e->consentimientos->consultas)->toBe(0);
    salEsRechazo($e, 'destinatario_desconocido', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('destinatario_desconocido', destinatario: 'otro'));
});

it('rechaza datos de una categoría no declarada', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud(categorias: ['correo']));

    expect($resultado->motivo)->toBe('categoria_no_declarada')->and($e->consentimientos->consultas)->toBe(0);
    salEsRechazo($e, 'categoria_no_declarada', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('categoria_no_declarada', ['correo']));
});

it('rechaza una categoría que el destinatario no puede recibir', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR,
        EscenarioDeSalida::solicitud(categorias: ['salud', 'correo'], datos: ['correo' => EscenarioDeSalida::CORREO, 'salud' => 'x']));

    expect($resultado->motivo)->toBe('categoria_no_permitida')->and($e->consentimientos->consultas)->toBe(0);
    salEsRechazo($e, 'categoria_no_permitida', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('categoria_no_permitida', ['correo', 'salud']));
});

it('falla cerrado si la consulta de consentimiento no se puede leer', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $e->consentimientos->ilegible = true;

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->motivo)->toBe('consentimiento_ilegible');
    salEsRechazo($e, 'consentimiento_ilegible', EscenarioDeSalida::TITULAR, salMetadatosDeRechazo('consentimiento_ilegible'));
});

it('si el asiento de rechazo falla no queda fila ni envío', function (): void {
    $e = new EscenarioDeSalida;
    $e->bitacora->fallarEn('salida.rechazada');

    expect(fn () => $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud()))
        ->toThrow(RuntimeException::class, 'bitacora de prueba: fallo provocado.');
    expect(EscenarioDeSalida::filas())->toBe([])
        ->and($e->transporte->envios)->toBe([])
        ->and($e->bitacora->asientos)->toBe([]);
});

it('rechaza un actor que no es una referencia opaca, sin consultar ni escribir nada', function (string $actor): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    expect(fn () => $e->puerta()->enviar($e->inquilino, $actor, EscenarioDeSalida::solicitud()))
        ->toThrow(DatoDeSalidaInvalido::class, 'salida: actor no es válido.');
    expect($e->bitacora->asientos)->toBe([])
        ->and($e->transporte->envios)->toBe([])
        ->and($e->consentimientos->consultas)->toBe(0)
        ->and(EscenarioDeSalida::filas())->toBe([]);
})->with([
    'RUT en el prefijo' => ['u123456785:01JDZQ8M4W6Y2V3K5N7P9R1T3X'],
    'RUT de funcionario con puntos' => ['usuario:12.345.678-5'],
    'RUT de funcionario sin puntos' => ['usuario:123456785'],
    'nombre' => ['usuario:juan_perez'],
    'correo' => ['usuario:ana'.chr(64).'correo.example'],
    'sistema con código numérico' => ['sistema:12345678'],
    'sistema vacío' => ['sistema:'],
    'vacío' => [''],
]);

it('acepta como actor un código de sistema o una referencia opaca con ULID', function (string $actor): void {
    $e = new EscenarioDeSalida;

    $resultado = $e->puerta()->enviar($e->inquilino, $actor, EscenarioDeSalida::solicitud());

    expect($resultado->motivo)->toBe('sin_cobertura')
        ->and($e->bitacora->asientos[0]->actor)->toBe($actor);
})->with([
    'sistema' => ['sistema:salida'],
    'funcionario opaco' => ['usuario:01JDZQ8M4W6Y2V3K5N7P9R1T3X'],
]);
```

Test `tests/Integracion/Salida/AislamientoTest.php` (crítica r2, objeción 5; sin `skip`, porque la CI corre la
integración con `--fail-on-skipped`, `.github/workflows/ci.yml:128`):

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Pruebas\Soporte\EscenarioDeSalida;
use Illuminate\Support\Facades\DB;

it('en MariaDB la puerta apaga el aislamiento por instantánea de su sesión antes de bloquear', function (): void {
    $e = new EscenarioDeSalida;
    $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    $base = DB::connection();
    if ($base->getDriverName() !== 'mariadb') {
        expect($base->getDriverName())->toBeIn(['sqlite', 'pgsql']);

        return;
    }
    $valor = $base->selectOne('SELECT @@SESSION.innodb_snapshot_isolation AS v');
    expect((string) $valor->v)->toBe('0');
});
```


Verificación (las dos primeras también en rojo antes del código; las corridas en MariaDB y Postgres las registra el
orquestador con `ci-github.sh`, paso 3):
- `bash $S/verificar.sh salida-consentida-r2 3 --rojo 'vendor/bin/pest tests/Integracion/Salida/RechazoTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 3 'vendor/bin/pest tests/Integracion/Salida/RechazoTest.php tests/Integracion/Salida/AislamientoTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 3 'php bin/guardia-publicacion'`
- `bash $S/verificar.sh salida-consentida-r2 3 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh salida-consentida-r2 3 'vendor/bin/pint --test'` (antes, `vendor/bin/pint <archivos de la tarea>`: única edición admitida sobre los tests copiados, solo formato)

Commit: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- database/migrations/2026_12_01_000001_crear_salidas_a_terceros.php src/Salida tests/Soporte/BitacoraEnMemoria.php tests/Soporte/ConsentimientosEnMemoria.php tests/Soporte/TransporteDeRegistro.php tests/Soporte/EscenarioDeSalida.php tests/Pest.php tests/Integracion/Salida/RechazoTest.php tests/Integracion/Salida/AislamientoTest.php` y después `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- database/migrations/2026_12_01_000001_crear_salidas_a_terceros.php src/Salida tests/Soporte/BitacoraEnMemoria.php tests/Soporte/ConsentimientosEnMemoria.php tests/Soporte/TransporteDeRegistro.php tests/Soporte/EscenarioDeSalida.php tests/Pest.php tests/Integracion/Salida/RechazoTest.php tests/Integracion/Salida/AislamientoTest.php -m "Salida: puerta única que valida el actor y comprueba titular, destinatario, categorías y consentimiento vigente antes de todo y asienta el rechazo"`

## Tarea 4 — Consentimiento → asiento confirmado → envío → resultado

Archivos: `src/Salida/SalidaATerceros.php` (pasos 1f, 2 y 3). Los dobles ya traen `TransporteDeRegistro::$alEnviar`
desde la Tarea 3 (§Tarea 3, contenido exacto); no se tocan.

Test `tests/Integracion/Salida/EnvioTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Pruebas\Soporte\EscenarioDeSalida;
use CumplimientoAbierto\Salida\Base\TablaDeSalidas;
use CumplimientoAbierto\Salida\EstadoDeSalida;
use Illuminate\Support\Facades\DB;

it('actualiza la fila antes de cada asiento: intención y envío', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($e->bitacora->estadosAlAsentar)->toBe(['intentada', 'enviada']);
});

it('consulta el consentimiento, confirma la intención y recién entonces envía', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->estado)->toBe(EstadoDeSalida::Enviada)
        ->and($resultado->motivo)->toBeNull()
        ->and($resultado->repetida)->toBeFalse()
        ->and($e->consentimientos->asientosAlConsultar)->toBe([0])
        ->and($e->transporte->violaciones)->toBe([])
        ->and($e->transporte->niveles)->toBe([0])
        ->and($e->transporte->estadosAlEnviar)->toBe(['intentada'])
        ->and($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.enviada']);

    [$intencion, $enviado] = $e->bitacora->asientos;
    expect($intencion->objeto)->toBe(EscenarioDeSalida::TITULAR)
        ->and($intencion->actor)->toBe(EscenarioDeSalida::ACTOR)
        ->and($intencion->metadatos)->toEqual([
            'base_licitud' => 'consentimiento',
            'categorias' => ['correo', 'rut'],
            'destinatario' => 'pasarela',
            'finalidad' => 'cobranza',
            'intento' => 1,
            'salida' => EscenarioDeSalida::huella(),
            'veredicto' => 'cubierto',
        ])
        ->and($enviado->objeto)->toBe(EscenarioDeSalida::TITULAR)
        ->and($enviado->metadatos)->toEqual([
            'destinatario' => 'pasarela',
            'intento' => 1,
            'salida' => EscenarioDeSalida::huella(),
        ]);

    $filas = EscenarioDeSalida::filas();
    expect($filas)->toHaveCount(1)
        ->and($filas[0]['estado'])->toBe('enviada')
        ->and($filas[0]['motivo'])->toBeNull()
        ->and((int) $filas[0]['intentos'])->toBe(1);
});

it('entrega al destino configurado solo las categorías declaradas', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);

    $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR,
        EscenarioDeSalida::solicitud(categorias: ['rut', 'correo'], datos: ['rut' => EscenarioDeSalida::RUT, 'correo' => EscenarioDeSalida::CORREO]));
    $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR,
        EscenarioDeSalida::solicitud(clave: EscenarioDeSalida::OTRA_CLAVE, categorias: ['rut'], datos: ['rut' => EscenarioDeSalida::RUT]));

    expect($e->transporte->envios)->toHaveCount(2);
    [$primero, $segundo] = $e->transporte->envios;
    expect($primero['destino']->codigo)->toBe('pasarela')
        ->and($primero['destino']->url)->toBe(EscenarioDeSalida::URL)
        ->and($primero['clave'])->toBe(EscenarioDeSalida::CLAVE)
        ->and($primero['carga'])->toBe(['correo' => EscenarioDeSalida::CORREO, 'rut' => EscenarioDeSalida::RUT])
        ->and($segundo['clave'])->toBe(EscenarioDeSalida::OTRA_CLAVE)
        ->and($segundo['carga'])->toBe(['rut' => EscenarioDeSalida::RUT]);
});

it('un fallo del transporte queda como fallida y nunca como enviada', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $e->transporte->falla = new RuntimeException('receptor caído');

    $resultado = $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($resultado->estado)->toBe(EstadoDeSalida::Fallida)
        ->and($resultado->motivo)->toBe('envio_fallido')
        ->and($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.fallida'])
        ->and($e->bitacora->tipos())->not->toContain('salida.enviada')
        ->and($e->bitacora->asientos[1]->metadatos)->toEqual([
            'destinatario' => 'pasarela',
            'intento' => 1,
            'motivo' => 'envio_fallido',
            'salida' => EscenarioDeSalida::huella(),
        ]);

    $filas = EscenarioDeSalida::filas();
    expect($filas[0]['estado'])->toBe('fallida')
        ->and($filas[0]['motivo'])->toBe('envio_fallido')
        ->and((int) $filas[0]['intentos'])->toBe(1);
});

it('si el estado de la fila cambia durante el envío la puerta lo detecta y no asienta resultado', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $e->transporte->alEnviar = fn () => DB::table(TablaDeSalidas::NOMBRE)->update(['intentos' => 9]);

    expect(fn () => $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud()))
        ->toThrow(RuntimeException::class, 'salida: el estado cambió durante el envío.');
    expect($e->bitacora->tipos())->toBe(['salida.intentada']);
});

it('si el asiento de intención falla no se envía nada', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $e->bitacora->fallarEn('salida.intentada');

    expect(fn () => $e->puerta()->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud()))
        ->toThrow(RuntimeException::class, 'bitacora de prueba: fallo provocado.');
    expect($e->transporte->niveles)->toBe([])
        ->and($e->transporte->envios)->toBe([])
        ->and($e->bitacora->asientos)->toBe([])
        ->and(EscenarioDeSalida::filas())->toBe([]);
});

it('se niega a enviar dentro de una transacción abierta', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();

    expect(fn () => DB::transaction(fn () => $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud())))
        ->toThrow(LogicException::class, 'salida: no se envía dentro de una transacción abierta.');
    expect($e->transporte->niveles)->toBe([])
        ->and($e->bitacora->asientos)->toBe([])
        ->and($e->consentimientos->consultas)->toBe(0)
        ->and(EscenarioDeSalida::filas())->toBe([]);
});
```

Verificación (la primera también en rojo antes del código; verde en SQLite en local; MariaDB y Postgres los registra el orquestador con `ci-github.sh`, paso 3):
- `bash $S/verificar.sh salida-consentida-r2 4 --rojo 'vendor/bin/pest tests/Integracion/Salida/EnvioTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 4 'vendor/bin/pest tests/Integracion/Salida/EnvioTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 4 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh salida-consentida-r2 4 'vendor/bin/pint --test'` (antes, `vendor/bin/pint <archivos de la tarea>`: única edición admitida sobre los tests copiados, solo formato)
Commit: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- src/Salida tests/Integracion/Salida/EnvioTest.php` y después `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- src/Salida tests/Integracion/Salida/EnvioTest.php -m "Salida: asienta la intención confirmada antes de enviar y registra el resultado; un fallo del transporte nunca queda como enviado"`

## Tarea 5 — Idempotencia ante reintentos

Archivos: `src/Salida/SalidaATerceros.php` (paso 1c y estado `fallida` en 1d).

Test `tests/Integracion/Salida/IdempotenciaTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Bitacora\Inquilino;
use CumplimientoAbierto\Pruebas\Soporte\EscenarioDeSalida;
use CumplimientoAbierto\Salida\ClaveDeSalidaReutilizada;
use CumplimientoAbierto\Salida\EstadoDeSalida;

it('un reintento de una salida enviada no reenvía ni asienta', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();

    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $otra = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($otra->estado)->toBe(EstadoDeSalida::Enviada)
        ->and($otra->repetida)->toBeTrue()
        ->and($e->transporte->envios)->toHaveCount(1)
        ->and($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.enviada'])
        ->and((int) EscenarioDeSalida::filas()[0]['intentos'])->toBe(1);
});

it('un reintento de una salida rechazada devuelve el mismo rechazo', function (): void {
    $e = new EscenarioDeSalida;
    $puerta = $e->puerta();

    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $e->otorgar(1);
    $otra = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($otra->estado)->toBe(EstadoDeSalida::Rechazada)
        ->and($otra->motivo)->toBe('sin_cobertura')
        ->and($otra->repetida)->toBeTrue()
        ->and($e->consentimientos->consultas)->toBe(1)
        ->and($e->transporte->envios)->toBe([])
        ->and($e->bitacora->tipos())->toBe(['salida.rechazada']);
});

it('un reintento tras un fallo vuelve a comprobar el consentimiento y reenvía', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();
    $e->transporte->falla = new RuntimeException('receptor caído');

    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $e->transporte->falla = null;
    $otra = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($otra->estado)->toBe(EstadoDeSalida::Enviada)
        ->and($otra->repetida)->toBeFalse()
        ->and($e->consentimientos->consultas)->toBe(2)
        ->and($e->transporte->envios)->toHaveCount(2)
        ->and($e->transporte->violaciones)->toBe([])
        ->and($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.fallida', 'salida.intentada', 'salida.enviada'])
        ->and($e->bitacora->asientos[2]->metadatos['intento'])->toBe(2)
        ->and($e->bitacora->asientos[3]->metadatos['intento'])->toBe(2)
        ->and((int) EscenarioDeSalida::filas()[0]['intentos'])->toBe(2);
});

it('un reintento tras un fallo no envía si el consentimiento se revocó entretanto', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();
    $e->transporte->falla = new RuntimeException('receptor caído');

    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $e->transporte->falla = null;
    $e->revocar(2);
    $otra = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($otra->estado)->toBe(EstadoDeSalida::Rechazada)
        ->and($otra->motivo)->toBe('revocado')
        ->and($e->transporte->envios)->toHaveCount(1)
        ->and($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.fallida', 'salida.rechazada']);

    $fila = EscenarioDeSalida::filas()[0];
    expect($fila['estado'])->toBe('rechazada')->and($fila['motivo'])->toBe('revocado')->and((int) $fila['intentos'])->toBe(1);
});

it('si el resultado no se pudo asentar, el reintento queda en curso y no reenvía', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();
    $e->bitacora->fallarEn('salida.enviada');

    expect(fn () => $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud()))
        ->toThrow(RuntimeException::class, 'bitacora de prueba: fallo provocado.');
    expect(EscenarioDeSalida::filas()[0]['estado'])->toBe('intentada');

    $e->bitacora->fallarEn(null);
    $otra = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($otra->estado)->toBe(EstadoDeSalida::EnCurso)
        ->and($otra->repetida)->toBeTrue()
        ->and($e->transporte->envios)->toHaveCount(1)
        ->and($e->bitacora->tipos())->toBe(['salida.intentada']);
});

it('rechaza reutilizar una clave con otra solicitud', function (string $variante): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $e->otorgar(2, EscenarioDeSalida::OTRO_TITULAR);
    $puerta = $e->puerta();
    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    $distinta = match ($variante) {
        'titular' => EscenarioDeSalida::solicitud(titular: EscenarioDeSalida::OTRO_TITULAR),
        'finalidad' => EscenarioDeSalida::solicitud(finalidad: 'publicidad'),
        'categorias' => EscenarioDeSalida::solicitud(categorias: ['correo', 'rut', 'telefono'], datos: ['correo' => 'b@correo.example', 'rut' => 'x', 'telefono' => 'y']),
        'destinatario' => EscenarioDeSalida::solicitud(destinatario: 'otro'),
        'campos' => EscenarioDeSalida::solicitud(datos: ['rut' => EscenarioDeSalida::RUT]),
        default => throw new LogicException('variante desconocida'),
    };

    expect(fn () => $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, $distinta))
        ->toThrow(ClaveDeSalidaReutilizada::class, 'salida: la clave ya se usó con otra solicitud.');
    expect($e->transporte->envios)->toHaveCount(1)
        ->and($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.enviada']);
})->with(['titular', 'finalidad', 'categorias', 'destinatario', 'campos']);

it('claves distintas son salidas distintas', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();

    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud(clave: EscenarioDeSalida::OTRA_CLAVE));

    expect($e->transporte->envios)->toHaveCount(2)->and(EscenarioDeSalida::filas())->toHaveCount(2);
});

it('la misma clave en otro inquilino es otra salida y usa sus propios consentimientos', function (): void {
    $e = new EscenarioDeSalida;
    $otro = Inquilino::de('inquilino-b');
    $e->otorgar(1);
    $puerta = $e->puerta();

    $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $sinConsentimiento = $puerta->enviar($otro, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $e->otorgar(1, EscenarioDeSalida::TITULAR, 'cobranza', $otro);
    $repetida = $puerta->enviar($otro, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());

    expect($sinConsentimiento->estado)->toBe(EstadoDeSalida::Rechazada)
        ->and($sinConsentimiento->repetida)->toBeFalse()
        ->and($repetida->repetida)->toBeTrue()
        ->and($e->transporte->envios)->toHaveCount(1)
        ->and(array_column(EscenarioDeSalida::filas(), 'estado'))->toBe(['enviada', 'rechazada']);
});
```

Verificación (la primera también en rojo antes del código; verde en SQLite en local; MariaDB y Postgres los registra el orquestador con `ci-github.sh`, paso 3):
- `bash $S/verificar.sh salida-consentida-r2 5 --rojo 'vendor/bin/pest tests/Integracion/Salida/IdempotenciaTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 5 'vendor/bin/pest tests/Integracion/Salida/IdempotenciaTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 5 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh salida-consentida-r2 5 'vendor/bin/pint --test'` (antes, `vendor/bin/pint <archivos de la tarea>`: única edición admitida sobre los tests copiados, solo formato)
Commit: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- src/Salida tests/Integracion/Salida/IdempotenciaTest.php` y después `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- src/Salida tests/Integracion/Salida/IdempotenciaTest.php -m "Salida: reintentos idempotentes por clave e inquilino (enviada y rechazada se repiten, en curso no reenvía, fallida vuelve a comprobar el consentimiento)"`

## Tarea 6 — Sin datos personales en bitácora, tabla, resultado ni logs; documentación

Archivos: `docs/salidas.md` (español), `CHANGELOG.md` (una viñeta bajo `## [Unreleased]` → `### Added`:
`- Consent-gated third-party output: a single gate checks current consent before any write, records intent before sending and keeps no personal data.`),
y los tests. Si algún test falla por el código, se corrige `src/`, nunca el test.

`docs/salidas.md` debe explicar, con estas palabras exactas en algún lugar del texto: `SSRF`, `antes de enviar`,
`en_curso`, `no prueba ausencia de datos personales`, `redirecciones`, `IP pública`, `DireccionPublica`,
`salidas_a_terceros`. Contenido:
el orden consentimiento → asiento de intención confirmado → envío → asiento de resultado; los motivos de rechazo; la
validación del `actor`; la tabla `salidas_a_terceros` y sus estados; la semántica de reintento; el vector SSRF y su
cierre (texto de §Contrato); que la referencia de titular es un ULID opaco y que la correspondencia con la persona
vive fuera, en tabla borrable; que el transporte lo provee el anfitrión y **debe** cumplir el contrato de
`TransporteDeSalida` (no seguir redirecciones, conectar a una IP pública comprobada con `DireccionPublica` y fijada
al conectar, tiempos y tamaño acotados) con su propio test, porque el núcleo no puede probar la conexión; que solo
el consentimiento es base de licitud en esta versión; que `ReferenciaDeTitular` y la lista blanca de códigos reducen
el riesgo pero **no prueban ausencia de datos personales**. Límites conocidos, dichos tal cual: la idempotencia no
compara los valores enviados (reusar la clave con otros valores en las mismas categorías devuelve «enviada,
repetida» sin enviarlos; una HMAC con clave del operador lo resolvería después); entre el veredicto y el envío hay
una ventana en la que una revocación no detiene ese envío (el asiento de intención deja el veredicto); la puerta
supone que la bitácora usa la misma conexión que la tabla; las `categorias` junto al titular seudónimo son una
inferencia sensible que la bitácora conserva para rendir cuentas (Ley 21.719); `ReferenciaDeTitular` comprueba la
forma y no el origen (quien llama puede codificar dígitos dentro de un valor con forma de ULID); y si una consulta de
consentimiento futura (C4) lee la misma conexión de Postgres y lanza una excepción de base, la transacción de la
fase 1 queda abortada (SQLSTATE 25P02): sube la excepción en vez del rechazo `consentimiento_ilegible`, que sigue
fallando cerrado pero sin asiento de rechazo; y un fallo después de la entrega (por ejemplo, tiempo agotado tras
entregar) produce reenvío en el reintento: el transporte debe enviar la `clave` como clave de idempotencia y el
receptor deduplicar por ella; y en MariaDB la puerta apaga `innodb_snapshot_isolation` en la sesión de la conexión
compartida (afecta al resto del proceso, también con Octane entre peticiones) y no lo reaplica tras una reconexión
(crítica ronda 5, objeción 4; `BitacoraEnBase.php:20,47-69` sigue el mismo patrón). En `docs/salidas.md` ningún rango IPv6 se escribe con `::` (la guardia
de publicación los marca): se usan los nombres y el hexadecimal. Sin nombres de host reales, IP no
reservadas ni TLD internos (lo revisa la guardia). Además (crítica ronda 5, objeción 7; `ReglaMarcaPropia.php:14,29`
y `ReglaPendiente`): `docs/salidas.md` no nombra la marca ni el repo de referencia, ni rutas locales, informes o la
spec; tampoco usa la marca de dato pendiente. Se describe solo la puerta.

Test `tests/Integracion/Salida/SinDatosPersonalesTest.php`:

```php
<?php

declare(strict_types=1);

use CumplimientoAbierto\Pruebas\Soporte\EscenarioDeSalida;
use CumplimientoAbierto\Salida\ResultadoDeSalida;

/**
 * @param  list<ResultadoDeSalida>  $resultados
 */
function salTodoLoGuardado(EscenarioDeSalida $e, array $resultados): string
{
    $texto = '';
    foreach ($e->bitacora->asientos as $asiento) {
        $texto .= $asiento->canonico()."\n";
    }
    $texto .= (string) json_encode(EscenarioDeSalida::filas())."\n";
    foreach ($resultados as $resultado) {
        $texto .= serialize($resultado)."\n";
    }

    return $texto;
}

it('ningún valor enviado ni mensaje de error llega a la bitácora, la tabla o el resultado', function (): void {
    $e = new EscenarioDeSalida;
    $e->otorgar(1);
    $puerta = $e->puerta();
    $e->transporte->falla = new RuntimeException('rechazado: '.EscenarioDeSalida::RUT.' '.EscenarioDeSalida::CORREO);

    $resultados = [];
    $resultados[] = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $e->transporte->falla = null;
    $resultados[] = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR, EscenarioDeSalida::solicitud());
    $resultados[] = $puerta->enviar($e->inquilino, EscenarioDeSalida::ACTOR,
        EscenarioDeSalida::solicitud(clave: EscenarioDeSalida::OTRA_CLAVE, titular: 'persona:'.EscenarioDeSalida::RUT));

    $texto = salTodoLoGuardado($e, $resultados);

    expect($e->bitacora->tipos())->toBe(['salida.intentada', 'salida.fallida', 'salida.intentada', 'salida.enviada', 'salida.rechazada'])
        ->and($texto)->not->toContain(EscenarioDeSalida::RUT)
        ->and($texto)->not->toContain('12345678')
        ->and($texto)->not->toContain(EscenarioDeSalida::CORREO)
        ->and($texto)->not->toContain('rechazado:');
});

it('el resultado no tiene dónde llevar un mensaje', function (): void {
    $propiedades = array_map(
        static fn (ReflectionProperty $p): string => $p->getName(),
        (new ReflectionClass(ResultadoDeSalida::class))->getProperties(),
    );

    expect($propiedades)->toBe(['estado', 'motivo', 'repetida']);
});
```

Test `tests/Higiene/SalidaSinRegistroTest.php`:

```php
<?php

declare(strict_types=1);

/**
 * @return list<string>
 */
function salArchivosDeLaPuerta(): array
{
    $archivos = [];
    foreach (['src/Salida', 'src/Consentimiento'] as $dir) {
        $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(__DIR__.'/../../'.$dir, FilesystemIterator::SKIP_DOTS));
        foreach ($it as $f) {
            if ($f instanceof SplFileInfo && $f->isFile() && $f->getExtension() === 'php') {
                $archivos[] = $f->getPathname();
            }
        }
    }
    sort($archivos);

    return $archivos;
}

it('la puerta y el evaluador no registran ni propagan mensajes', function (): void {
    $archivos = salArchivosDeLaPuerta();
    expect(count($archivos))->toBeGreaterThanOrEqual(15);

    foreach ($archivos as $archivo) {
        $texto = (string) file_get_contents($archivo);
        foreach (['Log::', 'Facades\\Log', 'logger(', 'error_log(', 'report(', 'getMessage(', 'getTraceAsString(', 'var_export(', 'print_r(', 'dump('] as $prohibido) {
            expect(str_contains($texto, $prohibido))->toBeFalse($archivo.' usa '.$prohibido);
        }
    }
});

it('la puerta no construye destinos con datos de la solicitud', function (): void {
    $texto = (string) file_get_contents(__DIR__.'/../../src/Salida/SalidaATerceros.php');

    expect(str_contains($texto, 'new Destino'))->toBeFalse()
        ->and(str_contains($texto, '->destino('))->toBeTrue();
});

it('documenta la puerta, el SSRF y sus límites', function (): void {
    $texto = (string) file_get_contents(__DIR__.'/../../docs/salidas.md');

    foreach (['SSRF', 'antes de enviar', 'en_curso', 'no prueba ausencia de datos personales', 'salidas_a_terceros', 'redirecciones', 'IP pública', 'DireccionPublica', 'innodb_snapshot_isolation'] as $esperado) {
        expect($texto)->toContain($esperado);
    }
});

it('el contrato del transporte exige no seguir redirecciones y conectar a una IP pública fijada', function (): void {
    $texto = (string) file_get_contents(__DIR__.'/../../src/Salida/TransporteDeSalida.php');

    foreach (['DEBE', 'no seguir redirecciones', 'DireccionPublica::valida', 'IP pública ya comprobada', 'sin volver a resolver', 're-enlace de DNS', 'tamaño de la respuesta', 'clave de idempotencia'] as $esperado) {
        expect($texto)->toContain($esperado);
    }
});
```

Verificación:
- `bash $S/verificar.sh salida-consentida-r2 6 --rojo 'vendor/bin/pest tests/Integracion/Salida/SinDatosPersonalesTest.php tests/Higiene/SalidaSinRegistroTest.php'`
  (rojo: falta `docs/salidas.md`)
- **Rojo de mutación**: va **después del commit** de esta tarea (ver «Rojo de mutación de la Tarea 6» abajo; crítica
  r3, objeción 6, y ronda 4, objeción 1).
- `bash $S/verificar.sh salida-consentida-r2 6 'vendor/bin/pest tests/Integracion/Salida/SinDatosPersonalesTest.php tests/Higiene/SalidaSinRegistroTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 6 'vendor/bin/pest tests/Higiene/DocumentosTest.php'`
- `bash $S/verificar.sh salida-consentida-r2 6 'php bin/guardia-publicacion'`
- `bash $S/verificar.sh salida-consentida-r2 6 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh salida-consentida-r2 6 'vendor/bin/pint --test'` (antes, `vendor/bin/pint <archivos de la tarea>`: única edición admitida sobre los tests copiados, solo formato)

Commit: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- docs/salidas.md CHANGELOG.md src/Salida src/Consentimiento tests/Integracion/Salida/SinDatosPersonalesTest.php tests/Higiene/SalidaSinRegistroTest.php` y después `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- docs/salidas.md CHANGELOG.md src/Salida src/Consentimiento tests/Integracion/Salida/SinDatosPersonalesTest.php tests/Higiene/SalidaSinRegistroTest.php -m "Salida: prueba que ningún dato personal ni mensaje de error queda en bitácora, tabla o resultado, y documenta el SSRF y los límites"`

**Rojo de mutación de la Tarea 6** (después del commit de arriba; crítica ronda 4, objeción 1), en este orden:
1. Con el verde ya registrado y el commit hecho, en `SalidaATerceros` cambiar temporalmente el `objeto` de los asientos
   por la referencia **sin validar** (`$solicitud->titular` en vez de `objeto`).
2. `bash $S/verificar.sh salida-consentida-r2 6 --rojo 'vendor/bin/pest tests/Integracion/Salida/SinDatosPersonalesTest.php tests/Integracion/Salida/RechazoTest.php'`
   (debe salir 0: los tests detectan la fuga). Si el rojo no aparece, revertir, parar y reportar: el test no detecta
   esa fuga.
3. Revertir la mutación con el editor (no con `git checkout`/`reset`).
4. `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida diff --quiet -- src/Salida` debe salir 0; si no, `bloqueo.md` («diff no limpio») y parar.
5. Repetir `bash $S/verificar.sh salida-consentida-r2 6 'vendor/bin/pest tests/Integracion/Salida/SinDatosPersonalesTest.php tests/Higiene/SalidaSinRegistroTest.php'`.

## Reglas para el constructor

- Trabajas en `/home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida` (rama `feature/salida-consentida-r2`).
  **No uses `cd`** (un hook lo bloquea): `env -C <WT> …` y `git -C <WT> …`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- TDD por tarea, en orden 1 → 6: copiar el test del plan **tal cual**, correr el comando `--rojo` y ver el rojo;
  después el cambio mínimo; después el mismo comando en verde (literal, igual al del rojo); después el commit.
  Respetar los «hasta la Tarea N» de §Contrato para que cada rojo sea real.
- **Regla única de ejecución:** todo `bash $S/verificar.sh …` del plan se ejecuta como
  `env -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida bash $S/verificar.sh …` (el comando entre comillas, literal), y todo `git` como `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida …`. Las corridas en MariaDB/Postgres **no** se hacen en local: las hace la CI de
  GitHub y las registra el orquestador (paso 3 del procedimiento). Un caso de integración que en local queda
  `skipped` por falta de motor es esperado; uno que **falla** en SQLite no.
- **Sala limpia (decisión de César, 1-dic):** prohibido abrir, leer, buscar o copiar cualquier archivo de
  `~/Dev/personal/mvp/hefesto-probanza` o de cualquier otro repo fuera del worktree. Las ideas de probanza ya están
  traducidas en este plan; el código nace aquí. La Tarea final lo comprueba con `similitud.sh`.
- **Prohibido** fijar, exportar o pasar cualquier variable `CARGA_*` y subir cupos: la revisión busca `CARGA_` en
  `verificacion.txt` y en el diff.
- No usar `docker`, `podman` ni `sudo`. Un fallo de entorno = `bloqueo.md` con el error literal y seguir con lo
  independiente.
- No tocar `.env`, `.env.example`, `.githooks`, `.github/`, `privado/`, `database/roles/`, `composer.json`,
  `composer.lock`, `phpstan.neon`, `pint.json`, `phpunit.xml`, cualquier `phpstan-baseline.neon`, `src/Bitacora/`, `src/ProveedorDeCumplimiento.php`, `config/`, la migración de la bitácora ni los
  tests existentes (salvo la línea indicada en `tests/Pest.php`; `DocumentosTest.php` no se toca), ni la skill del arquitecto (`~/.claude/skills/**`).
- Prohibido `@phpstan-ignore` y `@phpstan-ignore-next-line` en `src/` y `tests/` (lo comprueba la Verificación final).
- No push, merge, rebase, cambio de rama, `git remote`, `git reset --hard`, `git stash`, `--no-verify`, `*_OMITIR`.
- No editar este plan, ni los tests de aceptación para hacerlos pasar, ni rebautizar casos en rojo. Única excepción:
  `vendor/bin/pint <archivos de la tarea>` antes del commit (solo formato, preset `laravel` de `pint.json`). Si un test resulta
  contradictorio con el plan o con el código de la base, **parar**, escribir `bloqueo.md` con la salida literal y
  reportar.
- Commits: primero `git -C <WT> add -- <rutas>` (los archivos son nuevos: sin `add`, `--only` falla con «pathspec
  did not match») y después `git -C <WT> commit -s --only -- <rutas> -m "<mensaje literal de la tarea>"` (el `-s` es obligatorio: la CI
  rechaza commits sin `Signed-off-by`), en español, **sin atribución a IA** (ni `Co-Authored-By`). Nada de
  `.superpowers/` en los commits (está ignorado por git).
- Nada de credenciales en código, tests ni logs. Datos sintéticos (los de `EscenarioDeSalida`).

## Verificación final

Constructor, en local, sobre el HEAD final y con el árbol limpio (salvo `.superpowers/`). Si un comando final exige
corregir código: `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida add -- <rutas>` y `git -C /home/cesar/ai-worktrees/cumplimiento-abierto-salida-consentida commit -s --only -- <rutas> -m "Salida: correcciones de la verificación final"`
antes de repetir la verificación.
- `bash $S/verificar.sh salida-consentida-r2 final 'bash -c "composer validate --strict && vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"'`
- `bash $S/verificar.sh salida-consentida-r2 final 'php bin/guardia-publicacion'`
- `bash $S/verificar.sh salida-consentida-r2 final 'bin/comprobar-dco origin/develop..HEAD'` (todos los commits con
  `Signed-off-by`).
- `bash $S/verificar.sh salida-consentida-r2 final 'bash privado/sala-limpia/similitud.sh /tmp/similitud-k2-r2 . /home/cesar/Dev/personal/mvp/hefesto-probanza'`
  → salida 0 y `0 bloques compartidos` (es la única vez que se nombra esa ruta: la lee el script, no el constructor).
- `bash $S/verificar.sh salida-consentida-r2 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh salida-consentida-r2 final 'universal-pattern-detector --with-semgrep .'` (salida 1 = hallazgo alto: se corrige).
- `bash $S/verificar.sh salida-consentida-r2 final 'test -z "$(git status --porcelain --untracked-files=no)"'`
- `bash $S/verificar.sh salida-consentida-r2 final 'bash -c "git diff --exit-code origin/develop -- phpstan.neon pint.json phpunit.xml && test ! -e phpstan-baseline.neon && ! git diff origin/develop -- src tests | grep -nE \"^\+.*@phpstan-ignore\""'`
  (PHPStan nivel 8 de la base, sin `ignoreErrors`, línea base ni ignorados en línea nuevos).

Orquestador, tras el push y la PR (paso 3 del procedimiento):
- `bash $S/verificar.sh salida-consentida-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/cumplimiento-abierto'` → 0
  (incluye `pest tests/Integracion --fail-on-skipped` en MariaDB 11.8 y Postgres 17, gitleaks y DCO).

## Fuera de alcance

- **Cableado en el contenedor** (`ProveedorDeCumplimiento`, `config/cumplimiento.php` con la lista de destinatarios,
  `.env.example`): C1 ya está en `develop`, pero el cableado cambia el proveedor público del paquete y merece su
  propio carril (enlace por omisión recomendado: `SinConsentimientos` y un transporte que falle cerrado).
- **Privilegios del rol de aplicación** sobre `salidas_a_terceros` (`SELECT, INSERT, UPDATE` en
  `database/roles/*.sql` y su test línea a línea): pendiente antes de usar la puerta con el rol mínimo de C1.
- **Prueba con `BitacoraEnBase` real** (fila y asiento en la misma transacción, en ambos motores): `BitacoraEnBase`
  ya existe en `develop`; la prueba conjunta va en el carril del cableado.
- La consulta de consentimiento respaldada por la cadena (C4), otras bases de licitud (obligación legal, contrato,
  interés legítimo), el recibo firmado de la salida (C2), la pseudonimización de la carga (C10) y cualquier huella
  de la carga.
- La implementación HTTP del transporte y **su test de conexión** (redirección rechazada, nombre que resuelve a una
  IP no pública rechazado, IP fijada sin volver a resolver, tiempos y tamaño acotados, cola `ShouldQueue`): la provee
  el anfitrión o un carril posterior, obligada por el contrato de `TransporteDeSalida` y usando `DireccionPublica`.
- Concurrencia de la puerta con la misma clave en motores reales (patrón de
  `tests/Integracion/Bitacora/ConcurrenciaTest.php`); la única evidencia del paso 0b es la CI en MariaDB.
- Reconciliación de salidas que quedan `en_curso` (proceso caído entre envío y asiento del resultado).
- **CA-4** en `AsientoNuevo` (regla general para `actor`/`objeto` en todas las vías): otro carril; debe aceptar
  `persona:<ULID>`. Esta puerta ya valida su `actor` y su `objeto`.
- CA-1, CA-2, CA-3 (carril `fix/auditoria-triggers-caja`) y los tests de invariantes de K1.
- El merge de la PR a `develop`: zona sensible, queda abierta con CI verde hasta la confirmación de otra casa.
- La rama vieja `feature/salida-consentida` (se conserva sin tocar) y la caja de C0 (`privado/sala-limpia/`).


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan (SQLite en local; MariaDB y
  Postgres solo en la CI de GitHub). Nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 previas, 4 y 5 en esta tanda). La ronda 5 dejó siete objeciones, todas corregidas
aquí sin otra ronda (`ARQ_CRITICA_PLAN=0`):

1. `$S` vacío dentro de `verificar.sh` para `ci-github.sh`: ruta absoluta en los dos sitios. Resuelta.
2. Destinatario y campos en la huella sin test: variantes `destinatario` y `campos` en «rechaza reutilizar una
   clave». Resuelta (la comprobación de huella, paso 1b, va antes que la del destinatario, 1d).
3. Clave numérica en el catálogo: `is_string` antes de `Codigo::valido` y caso en el dataset; catálogo vacío declarado
   válido. Resuelta.
4. Efecto de 0b en la conexión compartida: documentado en «Límites conocidos» y exigido por el test de docs. Menor.
5. Orden «fila y después asiento» sin test: `estadosAlAsentar` en el doble y dos tests nuevos. Resuelta.
6. Contradicción sobre `BitacoraEnBase`: corregida. Menor.
7. Avisos de la guardia (`ReglaMarcaPropia`, `ReglaPendiente`) para `docs/salidas.md`: agregados. Menor.

Ninguna queda abierta. Zona sensible (datos personales y SSRF): la aprobación del revisor queda provisional hasta la
confirmación de otra casa.

PLAN_LISTO
