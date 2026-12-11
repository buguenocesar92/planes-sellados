# Plan graduar-g4 — corte de `scaffold graduar`: aprobación registrada del cliente y cifrado `age` del volcado a la clave de la isla

Worktree `~/ai-worktrees/hefesto-graduar-g4` · rama `feature/graduar-g4` · base: `feature/graduar` en `012a646` (G1, G2 y G3 integrados)
(hoy `feature/graduar` está en 68e2d53 con G1 y cambios sin commitear —`IdentidadDeGraduacion`—, y todavía no tiene
`generador/Graduar/Datos/`: no crear la rama antes de que G2 entre).
Spec: `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` (§0 D3, §6.2 fases 3 y 5, §6.2.1, §6.3, §10 carril G4).
Contratos que se consumen: G1 construido (`generador/Graduar/`: `Paso`, `ResultadoDePaso`, `ContextoDeGraduacion`,
`EstadoDeGraduacion`, `ErrorDeGraduacion`, `Caminos`, `EscrituraSegura`, `CorredorDeFases`, `DocumentoDeGraduacion`,
`GraduacionJson`, `ValidadorDeGraduacion`, `Generador\Consola\ComandoGraduar`) y plan G2 §Contrato (`PasoVolcadoCorte`,
`nombre() === 'volcar-datos'`, deja `graduacion/volcado.dump` en texto plano y `datos['volcado']['sha256'|'conteos']`;
`InformeDeDatos::registrar`).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- No existe nada de corte: `generador/Graduar/` tiene solo el núcleo de G1 y `ComandoGraduar::pasosPorOmision()`
  devuelve `[new PasoVerificarOrigen]` (`generador/Consola/ComandoGraduar.php:62-66`). G2 lo cambia a
  `pasosPorOmision(string $modo = 'verificacion')` con `verificar-origen`, `verificacion` y, en corte, `volcar-datos`.
- **Nombres y líneas reales de G1 (leídos en `~/ai-worktrees/hefesto-graduar`; usar estos):**
  - `ContextoDeGraduacion::__construct(OrigenMvp $origen, string $dirGraduacion, string $motor, string $modo,
    EstadoDeGraduacion $estado)` (`generador/Graduar/ContextoDeGraduacion.php:17-23`): **no lleva opciones del
    comando**; un `Paso` solo recibe el contexto, así que `--destinatario-age` y `--documento-aprobacion` tienen que
    viajar por él. El comando lo construye en `ComandoGraduar.php:129`.
  - `ResultadoDePaso::ok()` (`ResultadoDePaso.php:28-33`) **lanza** `ErrorDeGraduacion` si los datos traen algo que no
    sea escalar, null o arreglo (`:44-59`).
  - `CorredorDeFases::correr()` (`CorredorDeFases.php:83-118`): **un paso `hecho` no se vuelve a ejecutar**
    (`:92-98`, `if ($estado->hecho($nombre)) { … continue; }`); registra cada paso antes de correr el siguiente
    (`:100-101`), corta en el primer rechazo (`:104-108`) y junta los datos con `array_merge` superficial (`:95`,
    `:110`): un paso posterior que devuelve la clave `volcado` **reemplaza entera** la de uno anterior. Con eso, hoy
    una aprobación borrada o vencida entre dos corridas se seguiría dando por buena. `APORTES` (`:24-27`) no se toca.
  - `DocumentoDeGraduacion::armar()` (`DocumentoDeGraduacion.php:27-70`) parte de `$doc = $datos` (`:29`): **toda clave
    que devuelve un paso termina en `graduacion.json`**, que viaja a desplegar; incluso una clave `motivo`, `estado` o
    `version` devuelta por un paso llegaría al documento. G2 planea un `unset($doc['verificacion'])` puntual ahí.
  - `Caminos` (no `EscrituraSegura`) tiene `sinEnlace(string $ruta, string $que): void` (`Caminos.php:28-33`, **solo
    detecta enlaces simbólicos**, no enlaces duros) y `dentroDe(string $ruta, string $raiz): bool` (`:41-52`, compara
    `realpath`). `EscrituraSegura` tiene `escribir()` (`EscrituraSegura.php:36-74`) y `temporalUnico()` (`:77-80`).
  - El contrato vive en tres lados que un test ata entre sí: `GraduacionJson::CLAVES_REQUERIDAS_APROBADO`
    (`GraduacionJson.php:75-91`), la rama `aprobado` de `schemas/graduacion/v1.schema.json` (`required` `:279-295`,
    `properties` `:296-369`) y `tests/Generador/Graduar/GraduacionJsonTest.php:204` (`toEqualCanonicalizing`). Las
    reglas de forma están en `ValidadorDeGraduacion::erroresDeObjetos` (`ValidadorDeGraduacion.php:119-141`, mapa
    `campo => regla` en `:123-128`, que ya da `<campo>: es obligatorio para aprobar.` vía `faltaSiAprueba`, `:386-389`).
  - **El fixture del contrato es `schemas/graduacion/ejemplo-aprobado.json`** (lo leen
    `GraduacionJsonTest.php:35-41` y `schemas/test/graduacion.test.mjs:22`).
    `tests/Generador/fixtures/graduacion/valido.json` **no existe** en la base; si G3 lo creó al entrar, se actualiza igual.
  - `EstadoDeGraduacion::cargar($dir, IdentidadDeGraduacion $identidad)` (`EstadoDeGraduacion.php:46`) ata el estado
    a MVP + motor + **modo**: lo corrido en `verificacion` no se reutiliza en `corte`.
  - Si al crear la rama alguna firma o línea difiere de lo escrito acá, el constructor ajusta solo los nombres (no la
    semántica) y lo anota en el commit de la tarea.
- `OrigenMvp::$cliente` y `$slug` ya vienen validados como slug `[a-z0-9-]+` (`OrigenMvp.php:79-87`): se pueden usar
  para armar `islas/<slug>.age.pub` sin riesgo de salir del directorio. `OrigenMvp::$raiz` (`:36`) es la raíz del MVP.
- Destinatario de la isla (spec de desplegar, `~/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md:110,141-146`):
  `hefesto desplegar <c> --solo-preparar` genera el par y publica **solo el destinatario** en
  `islas/<slug>.age.pub` del repo infra-contabo; la privada vive en sops. `--aplicar` verifica `volcado.sha256`
  **sobre el archivo que copia** (el cifrado), descifra dentro de la isla y compara `volcado.conteos`.
- **La expresión regular del destinatario valida forma, no el checksum bech32.** Comprobado en el Xeon (age 1.3.1,
  29-nov): `printf '\0' | age -r age1qqqq…(58 q) -o /dev/null` sale **1** (`malformed recipient … invalid checksum`) y
  con un destinatario real de `age-keygen -y` sale **0**; `/dev/null` queda intacto. Sin una validación real antes de
  volcar, un destinatario con el checksum roto dejaría `volcado.dump` en claro en el disco.
- `age` 1.3.1 y `age-keygen` están en el host (`~/.local/bin`); no está verificado que el runner de CI los tenga. Por
  eso los casos con `age` real usan `markTestSkipped` con motivo (no `seOmitePorHerramientaAusente`, que **lanza en CI**,
  `tests/Pest.php:58-71`), igual que hizo G2 con `pg_dump`; cada regla tiene además un caso con binario de mentira.
- `graduacion/.gitignore` (`*` + `!.gitignore`, `ComandoGraduar.php:275`) ya deja fuera de git `volcado.dump`,
  `volcado.dump.age` y `aprobacion-cliente.json`: no se toca.
- No se agregan dependencias: Symfony Process y `ExecutableFinder` ya se usan en `PasoVerificarOrigen.php:7-8,44-60`.
- **Orden legal (D3):** los datos reales no deben ni siquiera volcarse sin la aprobación registrada, ni volcarse si el
  cifrado va a fallar por algo previsible. Por eso `aprobacion-cliente` y `preparar-cifrado` van **antes** de
  `volcar-datos` (G2), y `cifrado-age` inmediatamente después.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No** (más allá de reutilizar el **Command** `Paso` de G1, que ya existe).
  Son tres pasos y tres colaboradores pequeños sin variantes: una sola forma de aprobación, un solo cifrador (`age`) y
  una sola fuente de destinatario con dos rutas posibles (un `??`, no una Strategy). `PasoSiempre` es una **interfaz
  marcadora** sin métodos (una condición `instanceof` en el invocador), no un patrón nuevo ni una jerarquía. El reloj y
  el binario se inyectan por constructor para poder probar; nada justifica Template Method ni Adapter.

## Contrato (lo que consume el comando y lo que lee desplegar; nombres exactos)

### Cambios al núcleo de G1 (namespace `Generador\Graduar`)

```php
/** Marca un paso que se ejecuta en CADA corrida, aunque el estado lo dé por hecho. Sin métodos. */
interface PasoSiempre {}                                             // generador/Graduar/PasoSiempre.php

final class ContextoDeGraduacion {                                   // :17-23, dos parámetros opcionales al final
    public function __construct(OrigenMvp $origen, string $dirGraduacion, string $motor, string $modo,
        EstadoDeGraduacion $estado,
        public readonly ?string $destinatarioAge = null,             // ruta de --destinatario-age
        public readonly ?string $documentoAprobacion = null);        // ruta de --documento-aprobacion
}

final class DocumentoDeGraduacion {
    /** Las únicas claves que un paso puede aportar a graduacion.json (contrato §6.2.1). */
    public const array CLAVES_DE_FASES = ['mvp_origen', 'commit', 'volcado', 'compuerta_e2e', 'aprobacion_cliente'];
}

final class ValidadorDeGraduacion {
    public static function esFechaRfc3339(mixed $valor): bool;       // forma + fecha real
    public static function esRolDeAprobacion(mixed $valor): bool;    // /^[a-z]+(-[a-z]+)*$/ y hasta 64 caracteres
    /** @return list<string> */
    public static function erroresDeAprobacionDelCliente(mixed $valor): array;
}
```

- **`CorredorDeFases::correr` (`CorredorDeFases.php:92`)**: la condición pasa de `if ($estado->hecho($nombre))` a
  `if (! $paso instanceof PasoSiempre && $estado->hecho($nombre))`. Nada más: un `PasoSiempre` cae al camino normal
  (`:100-110`), así que su resultado nuevo **reemplaza** en el estado al anterior (un rechazo deja `ok: false`) y sus
  datos son los de esta corrida, no los guardados. El docblock de la clase (`:10-13`) lo dice.
- **`DocumentoDeGraduacion::armar` (`:29`)**: `$doc = $datos;` pasa a
  `$doc = array_intersect_key($datos, array_flip(self::CLAVES_DE_FASES));` (lista blanca). Si la base trae el
  `unset($doc['verificacion'])` de G2, se **reemplaza** por esto. `finalidad`, `verificacion`, `aprobacion_registro` y
  cualquier otra clave de un paso quedan solo en `graduacion/estado.json`; un paso tampoco puede pisar `estado`,
  `motivo`, `version`, `entidad`, `cliente`, `slug`, `imagen`, `plan`, `canal`, `modulos`, `puertos` ni `datos_personales`.
- **`aprobacion_cliente` en `graduacion/v1`** (acordado con dev-96, 29-nov; trazabilidad Ley 21.719, sin PII):
  exactamente `{"fecha": "<RFC 3339>", "rol": "<rol>", "referencia": "sha256:<64 hex>"}`. **Obligatorio si
  `estado == aprobado`**; en un `rechazado` puede faltar, pero si está tiene que estar bien.
  - `GraduacionJson::CLAVES_REQUERIDAS_APROBADO` (`GraduacionJson.php:75-91`) gana `'aprobacion_cliente'` al final.
  - `ValidadorDeGraduacion::erroresDeObjetos` (`:123-128`) gana la entrada
    `'aprobacion_cliente' => self::erroresDeAprobacionDelCliente(...)`. Errores, **texto exacto**, en este orden:
    1. no es arreglo, o es lista no vacía → `aprobacion_cliente: tiene que ser un objeto.` (y no sigue);
    2. sus claves no son exactamente `fecha`, `rol` y `referencia` (falta una o sobra cualquiera) →
       `aprobacion_cliente: solo admite fecha, rol y referencia.` (y no sigue);
    3. `fecha` no cumple `esFechaRfc3339` → `aprobacion_cliente.fecha: tiene que ser RFC 3339.`;
    4. `rol` no cumple `esRolDeAprobacion` → `aprobacion_cliente.rol: tiene que ser un rol en minúsculas y guiones.`;
    5. `referencia` no calza `/^sha256:[0-9a-f]{64}$/` → `aprobacion_cliente.referencia: tiene que ser «sha256:» y 64 hex.`
    Falta y el documento es `aprobado` → `aprobacion_cliente: es obligatorio para aprobar.` (lo da `faltaSiAprueba`).
  - `esFechaRfc3339`: string que calza `/^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?(Z|[+-]\d{2}:\d{2})$/` **y** es
    una fecha real (`2026-02-30T…` no lo es).
  - `schemas/graduacion/v1.schema.json`: propiedad nueva `aprobacion_cliente` (`type: object`,
    `additionalProperties: false`, `required: [fecha, rol, referencia]`; `fecha` con `pattern`
    `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?(Z|[+-]\d{2}:\d{2})$` —sin `format`, Ajv corre en `strict`—; `rol`
    con `pattern` `^[a-z]+(-[a-z]+)*$` y `maxLength: 64`; `referencia` con `pattern` `^sha256:[0-9a-f]{64}$`), y en la
    rama `aprobado` entra en `required` (`:279-295`) y en `properties` con `$ref` (`:296-369`).
  - `schemas/graduacion/ejemplo-aprobado.json` gana
    `"aprobacion_cliente": {"fecha": "2026-11-30T10:00:00-03:00", "rol": "representante-legal", "referencia": "sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"}`.
- **Dos reglas más de `graduacion/v1`, acordadas con dev-96 (29-nov):**
  - **Datos personales ⇒ plan.** Solo en un `aprobado` (en `ValidadorDeGraduacion::erroresDeAprobado`, `:150-164`):
    si `datos_personales.categorias` es una lista **no vacía** y `plan` no es `intermedio` ni `premium` → error exacto
    `con datos personales el plan no puede ser basico (Ley 21.719)`. No se aplica a un `rechazado`: `armar` pone
    `basico` por omisión (`DocumentoDeGraduacion.php:56`) y un rechazo tiene que poder escribirse
    (`GraduacionJson::escribir` valida antes de escribir, `GraduacionJson.php:124-127`). Con `categorias` vacía,
    `basico` sigue valiendo. Esquema: en la rama `aprobado`, un `if` (`datos_personales.categorias` con
    `minItems: 1`) / `then` (`plan` con `enum: [intermedio, premium]`); Ajv corre en `strict`, así que cada
    `required`/`minItems` anidado declara su `type` y sus `properties`, como ya hace la rama (`:296-369`).
  - **`mvp_origen.version` entero ≥ 1.** `ValidadorDeGraduacion::erroresDeMvpOrigen` (`:328-348`, hoy no mira
    `version`): si la clave está y no es `null`, tiene que ser `int >= 1` → `mvp_origen.version: tiene que ser un entero mayor o igual a 1.`;
    en un `aprobado` (`erroresDeAprobado`) es obligatoria y no puede ser `null`, con el mismo texto. Esquema: la
    propiedad general (`:61-73`) pasa a `anyOf [{type: integer, minimum: 1}, {type: null}]` y la de la rama
    `aprobado` (`:327-339`) a `{type: integer, minimum: 1}`, dentro de `required` junto a `repo` y `commit`.
    Para que un rechazo siga pudiendo escribirse, `PasoVerificarOrigen::ejecutar` (`PasoVerificarOrigen.php:38`)
    copia `version` solo si es `int >= 1`; si no, `null` (`OrigenMvp::desde` no valida `mvp.json.version`).
  - `schemas/graduacion/ejemplo-aprobado.json` pasa a `"plan": "intermedio"` (trae dos categorías); `version: 1` ya cumple.
  - Consecuencia: el fixture `tests/Generador/fixtures/mvp-minimo/mvp.json` declara categorías y `plan: basico`
    (`:47-52`); no se toca, pero cualquier caso que espere un `aprobado` con él tiene que pasar `--plan=intermedio`.
  - `CorredorDeFases::APORTES` **no cambia** (no altera el motivo `faltan pasos: …` de G1/G2): un `aprobado` sin
    `aprobacion_cliente` lo frena `GraduacionJson::validar` en `ComandoGraduar::documentoFinal` (`:201-208`).
- **`ComandoGraduar`**: opciones `--destinatario-age <ruta>` y `--documento-aprobacion <ruta>` (`VALUE_REQUIRED`,
  `configure()` `:68-77`), que `opciones()` (`:149-167`) devuelve y `:129` pasa al contexto. Con `--modo=verificacion`
  (o sin `--modo`) cada una es error de uso (código 2, en `errorDeUso()` `:281-304`, antes de crear `graduacion/`):
  `--destinatario-age solo aplica con --modo=corte.` / `--documento-aprobacion solo aplica con --modo=corte.`
  Que falte `--documento-aprobacion` en corte **no** es error de uso: lo rechaza el paso (así los casos de G2 con
  pasos inyectados no cambian).
- **`pasosPorOmision('corte')`, orden exacto:** `verificar-origen`, `verificacion`, `aprobacion-cliente`,
  `preparar-cifrado`, `volcar-datos`, `cifrado-age`. Si la compuerta de G3 (`compuerta-e2e`) ya está registrada, queda
  entre `verificacion` y `aprobacion-cliente`. `pasosPorOmision('verificacion')` no lleva ninguno de los tres de G4.

### Corte (namespace `Generador\Graduar\Corte`, carpeta `generador/Graduar/Corte/`; todo `final`, `declare(strict_types=1)`)

```php
final class AprobacionDelCliente {
    public const string ARCHIVO = 'aprobacion-cliente.json';
    public const int DIAS_DE_VIGENCIA = 30;
    public const int BYTES_MAX = 16384;
    /** @param array<mixed> $doc @return list<string> errores en orden fijo; vacío = válida */
    public static function validar(array $doc, string $clienteDelMvp, \DateTimeImmutable $ahora): array;
}

final class PasoAprobacionDelCliente implements Paso, PasoSiempre {  // nombre() === 'aprobacion-cliente'
    public function __construct(?\DateTimeImmutable $ahora = null);  // null => new DateTimeImmutable('now')
}

final readonly class DestinatarioAge {
    public const int BYTES_MAX = 1024;
    public string $clave;                                            // 'age1…' (pública)
    /** $dirIslas null => solo se niegan enlaces; si no, además el realpath tiene que quedar dentro de $dirIslas */
    public static function desdeArchivo(string $ruta, ?string $dirIslas = null): self;   // ErrorDeGraduacion con motivo exacto
    /** @param array<string,string|false> $entorno */
    public static function rutaPara(?string $opcion, array $entorno, string $slug): string; // ErrorDeGraduacion si no hay de dónde
    /** rutaPara + desdeArchivo con el $dirIslas que corresponde. @param array<string,string|false> $entorno */
    public static function resolver(?string $opcion, array $entorno, string $slug): self;
}

final class BorradoSeguro {
    public const string CON_ENLACES = 'volcado con enlaces: no se sobrescribe';
    public static function borrar(string $ruta): void;               // sobrescribe, fsync, unlink; ErrorDeGraduacion si no pudo
}

final class PasoPrepararCifrado implements Paso, PasoSiempre {       // nombre() === 'preparar-cifrado'
    /** @param null|array<string,string|false> $entorno null => getenv() */
    public function __construct(string $binario = 'age', ?array $entorno = null);
}

final class PasoCifradoAge implements Paso {                         // nombre() === 'cifrado-age'
    public const string PLANO = 'volcado.dump';
    public const string CIFRADO = 'volcado.dump.age';
    /** @param null|array<string,string|false> $entorno null => getenv() */
    public function __construct(string $binario = 'age', ?array $entorno = null, string $pasoDelVolcado = 'volcar-datos');
}
```

**`graduacion/aprobacion-cliente.json` (D3, Ley 21.719: quién por rol, cuándo, para qué, sobre qué documento).**
Lo escribe el operador a mano; no se versiona. El documento firmado se entrega aparte con `--documento-aprobacion`,
vive **fuera** del repo del MVP y graduar solo lo lee para calcular su sha256: nunca lo copia ni lo guarda.

```json
{"version":1,"cliente":"taller-perez","aprobado_por":{"rol":"representante-legal"},
 "fecha":"2026-11-30T10:00:00-03:00","finalidad":"Puesta en producción del sistema de órdenes del taller",
 "documento_sha256":"<64 hex en minúsculas>"}
```

`AprobacionDelCliente::validar` devuelve estos errores, **en este orden y con este texto exacto** (uno por regla rota):
1. claves de primer nivel distintas de las seis → `aprobacion-cliente.json: solo admite version, cliente, aprobado_por, fecha, finalidad y documento_sha256.`
   (no se repite el nombre de la clave sobrante: el motivo viaja en `graduacion.json`).
2. `version !== 1` (entero) → `aprobacion-cliente.json: version tiene que ser 1.`
3. `cliente !== $clienteDelMvp` → `aprobacion-cliente.json: cliente no coincide con el de mvp.json.`
4. `aprobado_por` no es objeto, no trae `rol` o trae **cualquier otra clave** (`nombre`, `correo`, `rut`, …) →
   `aprobacion-cliente.json: aprobado_por solo admite rol, sin nombre, correo ni RUT (Ley 21.719).`
5. `aprobado_por.rol` no cumple `ValidadorDeGraduacion::esRolDeAprobacion` (sin dígitos ni `@`: ni RUT ni correo) →
   `aprobacion-cliente.json: aprobado_por.rol tiene que ser un rol en minúsculas y guiones, como representante-legal.`
   (si falla la regla 4 no se evalúa la 5).
6. `fecha` no cumple `ValidadorDeGraduacion::esFechaRfc3339` →
   `aprobacion-cliente.json: fecha tiene que ser RFC 3339, como 2026-11-30T10:00:00-03:00.`
7. `fecha > $ahora` → `aprobacion-cliente.json: fecha está en el futuro.`
8. `fecha < $ahora - 30 días` (exactamente 30 días vale) → `aprobacion-cliente.json: fecha tiene más de 30 días, hay que pedir una aprobación nueva.`
   (7 y 8 solo si pasó la 6; se comparan instantes, no textos).
9. `finalidad` no es string, o `trim` vacío, o más de 500 caracteres → `aprobacion-cliente.json: finalidad tiene que ser un texto no vacío de hasta 500 caracteres.`
10. `finalidad` contiene `@` o algo con forma de RUT (`/\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]/`) →
    `aprobacion-cliente.json: finalidad no lleva correos ni RUT.`
11. `documento_sha256` no calza `/^[0-9a-f]{64}$/` → `aprobacion-cliente.json: documento_sha256 tiene que ser el sha256 de 64 hex en minúsculas del documento firmado.`
12. `documento_sha256` es el de un archivo vacío (`e3b0c442…b855`) → `aprobacion-cliente.json: documento_sha256 es el de un archivo vacío.`

**`PasoAprobacionDelCliente::ejecutar` — orden exacto** (nunca lanza: todo termina en `ResultadoDePaso`). Es
`PasoSiempre`: se revalida en cada corrida (aprobación borrada, cambiada o vencida entre dos corridas ⇒ rechazo).
1. `$ctx->modo !== 'corte'` → rechazo `la aprobación del cliente solo se exige con --modo=corte`.
2. Ruta `$ctx->dirGraduacion.'/aprobacion-cliente.json'`. Es enlace simbólico (`is_link`) →
   `graduacion/aprobacion-cliente.json es un enlace simbólico: graduar no lee la aprobación a través de enlaces`.
3. No es archivo → `falta graduacion/aprobacion-cliente.json: sin la aprobación registrada del cliente no viajan datos reales (Ley 21.719)`.
4. Pesa más de `BYTES_MAX` → `graduacion/aprobacion-cliente.json pesa demasiado: es un registro, no el documento`.
5. No decodifica a objeto JSON (lista o escalar también) → `graduacion/aprobacion-cliente.json no es un objeto JSON válido`.
6. `validar($doc, $ctx->origen->cliente, $ahora)` no vacío → rechazo con los errores unidos por un espacio.
7. Documento firmado, `$ruta = $ctx->documentoAprobacion` (la ruta **nunca** se repite en un motivo: puede llevar
   el nombre de una persona y el motivo viaja en `graduacion.json`):
   a. null o `''` → `falta --documento-aprobacion <ruta>: graduar comprueba el documento firmado contra documento_sha256`;
   b. `is_link($ruta)` → `el documento de aprobación es un enlace simbólico: graduar no lo lee a través de enlaces`;
   c. no es archivo → `no existe el documento de aprobación indicado en --documento-aprobacion`;
   d. `Caminos::dentroDe($ruta, $ctx->origen->raiz)` → `el documento de aprobación está dentro del repo del MVP: tiene que quedar fuera, no se versiona ni viaja`;
   e. `hash_file('sha256', $ruta)` es `false` → `no se puede leer el documento de aprobación`;
   f. `! hash_equals($doc['documento_sha256'], $hash)` → `el documento de aprobación no corresponde a documento_sha256 de aprobacion-cliente.json`.
8. `ok(['aprobacion_cliente' => ['fecha' => <fecha tal cual>, 'rol' => <aprobado_por.rol>, 'referencia' => 'sha256:'.<documento_sha256>],
   'aprobacion_registro' => ['finalidad' => trim(<finalidad>)]])` — exactamente esas dos claves y, dentro de
   `aprobacion_cliente`, exactamente esas tres en ese orden. `aprobacion_cliente` llega a `graduacion.json` (lista
   blanca); `aprobacion_registro` queda solo en `graduacion/estado.json`. El paso no escribe ni copia ningún archivo.

**`DestinatarioAge` (reglas exactas).** Graduar **nunca genera** el par ni escribe el destinatario; solo lo lee.
- `rutaPara($opcion, $entorno, $slug)`: si `$opcion` no es null ni vacía, esa ruta; si no, `GRADUAR_INFRA_CONTABO_DIR`
  del entorno (string no vacío) → `rtrim($dir, '/').'/islas/'.$slug.'.age.pub'`; si no hay ninguna →
  `falta el destinatario age de la isla: pasar --destinatario-age <ruta> o fijar GRADUAR_INFRA_CONTABO_DIR`.
- `resolver($opcion, $entorno, $slug)`: con `$opcion` (no null ni vacía) → `desdeArchivo($opcion, null)`; si no →
  `desdeArchivo(rutaPara(null, $entorno, $slug), rtrim($dir, '/').'/islas')`.
- `desdeArchivo($ruta, $dirIslas)`, en orden:
  - `is_link($ruta)` → `el destinatario age en «<ruta>» es un enlace simbólico: graduar no lo lee a través de enlaces`
    (con o sin `$dirIslas`; así un enlace no puede apuntar el cifrado a la clave de un tercero);
  - no es archivo → `no existe el destinatario age en «<ruta>»: lo publica hefesto desplegar <cliente> --solo-preparar`;
  - `$dirIslas !== null` y `! Caminos::dentroDe($ruta, $dirIslas)` (compara `realpath`: cubre un directorio
    intermedio enlazado hacia afuera) → `el destinatario age en «<ruta>» queda fuera de islas/ de GRADUAR_INFRA_CONTABO_DIR`;
  - pesa más de `BYTES_MAX` o no se puede leer → `el destinatario age en «<ruta>» no se puede leer`;
  - contenido: se quita **un** fin de línea final (`\n` o `\r\n`); vacío → `el destinatario age está vacío`;
  - contiene `AGE-SECRET-KEY-` → `eso es una clave privada age: a graduar solo se le entrega el destinatario público`
    (se evalúa antes que el resto; el contenido nunca se repite en el motivo);
  - queda algún `\n` o `\r` → `el destinatario age tiene que ser una sola línea age1…, sin comentarios`;
  - empieza con `#` → `el destinatario age trae un comentario: tiene que ser una sola línea age1…`;
  - no empieza con `age1` → `el destinatario age no empieza con age1`;
  - lo que sigue a `age1` contiene otro `1` (prefijo de plugin o post-cuántico: `age1pq1…`, `age1yubikey1…`) →
    `destinatario age no soportado: solo claves X25519 nativas (age1 y 58 caracteres)`;
  - no calza `/^age1[02-9ac-hj-np-z]{58}$/` (clave X25519 nativa, 62 caracteres bech32) →
    `el destinatario age no tiene la forma de una clave pública age`.
  La forma **no** prueba el checksum bech32: eso lo valida `age` de verdad en `preparar-cifrado`.

**`PasoPrepararCifrado::ejecutar` — orden exacto** (todo `ErrorDeGraduacion` y `Throwable` de Process termina en
`rechazo`). Es `PasoSiempre` y va **antes** de `volcar-datos`: un corte nunca deja `volcado.dump` en claro por un
fallo previsible del cifrado. No toca `graduacion/` ni escribe nada.
1. `$ctx->modo !== 'corte'` → `la preparación del cifrado solo corre con --modo=corte`.
2. `DestinatarioAge::resolver($ctx->destinatarioAge, $entorno, $ctx->origen->slug)` → su motivo.
3. `(new ExecutableFinder)->find($binario)` null (si `$binario` trae `/`, `is_executable`) →
   `falta age en el PATH: instalar age (https://age-encryption.org) en el host de corte`.
4. **Validación real:** `new Process([$age, '-r', $clave, '-o', '/dev/null'], null, null, "\0", 30)` — arreglo, nunca
   cadena de shell; cifra **un byte** a `/dev/null`. Salida ≠ 0 → `destinatario age inválido: age no lo acepta (código <n>)`
   (sin stderr en el motivo). Timeout u otro `Throwable` → `destinatario age inválido: no se pudo ejecutar age`.
5. `ok([])`.

**`BorradoSeguro::borrar($ruta)`.** En orden: `is_link($ruta)` → `ErrorDeGraduacion(self::CON_ENLACES)`; no es archivo
→ `ErrorDeGraduacion("no existe {$ruta}.")`; abre `r+b`; `fstat($manija)['nlink'] > 1` (se mira sobre la manija, no
sobre la ruta) → `fclose` y `ErrorDeGraduacion(self::CON_ENLACES)`. **En esos rechazos no se escribe ni se borra
nada**: con un enlace duro, sobrescribir destruiría también el otro archivo. Recién después: sobrescribe todo el largo
(`fstat`) con `random_bytes` en bloques de 1 MiB; `fflush` + `fsync`; `fclose`; `unlink`; si después `file_exists` →
`ErrorDeGraduacion("no se pudo borrar {$ruta}.")`. **Límite documentado en el docblock:** en SSD (nivelación de
desgaste), sistemas de archivos con copia en escritura o con diario (btrfs, ZFS, instantáneas) y respaldos, la
sobrescritura no garantiza que los bloques viejos desaparezcan; la garantía real es que el host de corte tenga el
disco cifrado y que `graduacion/` no esté en un volumen con instantáneas. Lo mismo va al runbook (comentario de clase).

**`PasoCifradoAge::ejecutar` — orden exacto** (todo `ErrorDeGraduacion` y `Throwable` de Process termina en `rechazo`):
1. `$ctx->modo !== 'corte'` → `el cifrado del volcado solo corre con --modo=corte`.
2. `$volcado = $ctx->estado()->datosDe($pasoDelVolcado)['volcado'] ?? null`; si no es arreglo con `sha256` de 64 hex y
   `conteos` arreglo → `falta el volcado de corte: el paso volcar-datos no terminó`.
3. `DestinatarioAge::resolver($ctx->destinatarioAge, $entorno, $ctx->origen->slug)` (se vuelve a leer: mismas reglas
   de enlaces y de `islas/`).
4. `(new ExecutableFinder)->find($binario)` null (si `$binario` trae `/`, `is_executable`) →
   `falta age en el PATH: instalar age (https://age-encryption.org) en el host de corte`.
5. `$plano = $dir/volcado.dump`, `$cifrado = $dir/volcado.dump.age`; `Caminos::sinEnlace` en ambos. Si `$plano` no existe:
   con `$cifrado` presente → `falta graduacion/volcado.dump y hay un volcado.dump.age sin registrar: borrar graduacion/estado.json y repetir el corte`;
   sin él → `falta graduacion/volcado.dump: borrar graduacion/estado.json y repetir el corte`.
   Si `stat($plano)['nlink'] > 1` → `volcado con enlaces: no se sobrescribe` (**antes** de cifrar: no se llama a `age`
   ni se toca ningún archivo).
6. `hash_file('sha256', $plano) !== $volcado['sha256']` → `graduacion/volcado.dump no es el que dejó el paso volcar-datos`.
7. `$tmp = EscrituraSegura::temporalUnico($cifrado)`;
   `new Process([$age, '-r', $clave, '-o', $tmp, $plano], $dir, null, null, 3600)` — **arreglo, nunca cadena de shell**;
   el destinatario es público, por eso puede ir en argv. Salida ≠ 0 o timeout: `@unlink($tmp)` y rechazo
   `age falló (código <n>): el volcado sigue en texto plano en graduacion/volcado.dump, corregir y reintentar`
   (sin stderr en el motivo).
8. `$tmp` debe existir, pesar > 0 y empezar con `age-encryption.org/v1` → si no: `@unlink($tmp)` y
   `age no dejó un archivo cifrado válido: el volcado sigue en texto plano en graduacion/volcado.dump`.
9. `chmod($tmp, 0o600)`, `rename($tmp, $cifrado)`, `$sha = hash_file('sha256', $cifrado)`.
10. `BorradoSeguro::borrar($plano)`; si lanza con `BorradoSeguro::CON_ENLACES` → rechazo con ese mismo texto; cualquier
    otro error → `no se pudo borrar graduacion/volcado.dump: borrarlo a mano antes de seguir` (el cifrado queda).
11. `ok(['volcado' => ['sha256' => $sha, 'formato' => 'pg_dump -Fc', 'motor_origen' => 'postgres',
    'motor_destino' => $ctx->motor, 'conteos' => $volcado['conteos']]])` — exactamente esas cinco claves (reemplaza
    la `volcado` de G2, que traía el sha256 del texto plano y `archivo`) — y
    `InformeDeDatos::registrar($dir, 'cifrado', ['archivo' => 'volcado.dump.age', 'sha256' => $sha, 'bytes' => filesize])`.

Riesgo que queda (va en el docblock): `preparar-cifrado` cubre lo previsible (sin `age`, sin destinatario, destinatario
que `age` no acepta), pero si el cifrado se rechaza igual en los pasos 3, 4, 7 u 8 (disco lleno, destinatario cambiado
entre pasos), el texto plano **queda** en `graduacion/` (0600, fuera de git) hasta que el operador corrija y
reintente: `volcar-datos` ya está `hecho` y no se repite.

## Preparación (no se commitea)

Fixtures nuevos en `tests/Generador/fixtures/graduar-corte/` (modo 100755 en git los dos scripts):
- `age-falla` (`#!/bin/sh`): busca el argumento que sigue a `-o`, escribe ahí `a-medias` y sale 7.
- `age-basura` (`#!/bin/sh`): escribe `esto-no-es-age` en el archivo de `-o` y sale 0.

Ayudas `tests/Generador/Graduar/Corte/ayudas.php` (con guarda `function_exists`, se cargan con `require_once`, como
`tests/Generador/Graduar/ayudas.php`, que también se requiere para `Prueba::mvp()` / `Prueba::dir()` / `Prueba::limpiar()`):
- `contextoDeCorte(string $modo = 'corte', string $motor = 'postgres', ?string $destinatario = null, ?string $documento = null): ContextoDeGraduacion`
  — `OrigenMvp::desde(Prueba::mvp())`, `dirGraduacion = <copia>/graduacion` (creado), estado con
  `EstadoDeGraduacion::cargar($dir, IdentidadDeGraduacion::de($origen, $motor, $modo))`.
- `DOCUMENTO_DE_PRUEBA`: `'documento firmado de prueba'`. `documentoFirmado(string $contenido = DOCUMENTO_DE_PRUEBA): string`
  — lo escribe en `Prueba::dir().'/aprobacion-firmada.pdf'` (**fuera** de la copia del MVP) y devuelve la ruta.
- `aprobacionValida(array $cambios = []): array` — el ejemplo de §Contrato con `fecha` `2026-11-30T10:00:00-03:00` y
  `documento_sha256` = `hash('sha256', DOCUMENTO_DE_PRUEBA)`, fusionado con `$cambios`.
- `AHORA` del carril: `new DateTimeImmutable('2026-12-01T12:00:00-03:00')`.
- `volcadoDePrueba(ContextoDeGraduacion $ctx, string $contenido = "PGDMP-prueba\n".str_repeat('fila;', 2000)): void`
  — escribe `graduacion/volcado.dump` (0600) y registra en el estado
  `registrar('volcar-datos', ResultadoDePaso::ok(['volcado' => ['archivo' => 'volcado.dump', 'sha256' => hash('sha256', $contenido),
  'formato' => 'pg_dump -Fc', 'motor_origen' => 'postgres', 'motor_destino' => 'postgres', 'conteos' => ['clientes' => 3, 'ordenes' => 3]]]))`.
- `DESTINATARIO_CON_FORMA`: `'age1'.str_repeat('q', 58)` — calza la forma y **tiene el checksum bech32 roto** (age
  1.3.1 lo rechaza con salida 1; comprobado en el Xeon).
- `destinatarioReal(): array{clave: string, identidad: string}` — `age-keygen -o <Prueba::dir()>/clave.txt` y
  `age-keygen -y` (Symfony Process, arreglo); el llamador ya comprobó que `age` y `age-keygen` están.
- `PasoEspia implements Paso` (nombre por constructor, por omisión `espia`; cuenta ejecuciones en `$veces`, guarda el
  último contexto en `$ctx` y, si recibe un `Closure`, lo llama con el contexto antes de devolver `ResultadoDePaso::ok()`).
- `PasoSiempreDePrueba implements Paso, PasoSiempre` (nombre `siempre`; `$veces`; devuelve los resultados de una lista
  que recibe por constructor, uno por ejecución).
- `SIN_AGE`: `'sin age y age-keygen en el PATH: el cifrado real no se probó'` (motivo de `markTestSkipped`).

Todos los casos trabajan sobre copias en `sys_get_temp_dir()`; `afterEach(fn () => Prueba::limpiar())`.

## Tarea 1 — Contrato: `aprobacion_cliente`, plan con datos personales y `mvp_origen.version` en `graduacion/v1`; lista blanca en `DocumentoDeGraduacion::armar`

Test `tests/Generador/Graduar/GraduacionJsonTest.php` (casos nuevos; `documentoDeGraduacionValido()` ya lee el ejemplo):
- El ejemplo (con `aprobacion_cliente` agregado) → `[]`, y
  `$doc['aprobacion_cliente'] === ['fecha' => '2026-11-30T10:00:00-03:00', 'rol' => 'representante-legal', 'referencia' => 'sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08']`.
- Aprobado sin `aprobacion_cliente` → `validar` es exactamente `['aprobacion_cliente: es obligatorio para aprobar.']`.
- Cada mutación del ejemplo da **exactamente un** error con el texto de §Contrato (dataset `[valor, mensaje]`):
  `aprobacion_cliente` = `'representante-legal'` y = `['a', 'b']` → regla 1; con clave extra `finalidad`, con clave
  extra `nombre`, y sin `rol` → regla 2; `fecha` `2026-11-30`, `2026-02-30T10:00:00Z` y `null` → regla 3;
  `rol` `Representante Legal`, `ana@correo-falso.cl` y `12345678-5` → regla 4; `referencia` de 64 hex **sin** `sha256:`,
  `sha256:` + 63 hex y `sha256:` + 64 hex en mayúsculas → regla 5.
- Rechazado (con `motivo`) sin `aprobacion_cliente` → `[]`; rechazado con `aprobacion_cliente` que trae `finalidad` →
  exactamente el error de la regla 2.
- **Datos personales ⇒ plan:** el ejemplo trae `plan === 'intermedio'` y da `[]`; con `plan` `premium` → `[]`; con
  `plan` `basico` → exactamente `['con datos personales el plan no puede ser basico (Ley 21.719)']`; con `plan`
  `basico` y `datos_personales.categorias` `[]` → `[]`; un `rechazado` (con `motivo`) con las dos categorías y `plan`
  `basico` → `[]`, y `GraduacionJson::escribir` lo escribe sin lanzar.
- **`mvp_origen.version`:** en el ejemplo, `version` `0`, `-1`, `'1'`, `'1.0.0'` y `1.5` → exactamente
  `['mvp_origen.version: tiene que ser un entero mayor o igual a 1.']`; `null` y la clave ausente → el mismo error
  único (aprobado); `7` → `[]`. En un `rechazado`: `mvp_origen` con `version` `null` o sin la clave → `[]`; con
  `version` `'1.0.0'` → ese error.
- `PasoVerificarOrigen` (caso nuevo en `tests/Generador/Graduar/ComandoGraduarTest.php` o donde G1/G2 prueben el
  paso): con `Prueba::mvpModificado` que deja `version` en `'1.0.0'`, los datos del paso traen
  `mvp_origen.version === null` y el `graduacion.json` rechazado se escribe; con el fixture intacto, `=== 1`.
- `in_array('aprobacion_cliente', GraduacionJson::CLAVES_REQUERIDAS_APROBADO, true)`; el caso existente de `:204`
  (esquema = constantes) sigue verde con el esquema actualizado.
- `esFechaRfc3339`: `true` para `2026-11-30T13:00:00Z` y `2026-11-30T10:00:00.250-03:00`; `false` para `2026-11-30 10:00:00`,
  `30/11/2026`, `20261130T100000Z`, `2026-02-30T10:00:00Z`, `null`. `esRolDeAprobacion`: `true` para `gerente` y
  `representante-legal`; `false` para `''`, `rol-`, `Gerente`, `str_repeat('a', 65)`.

Test `schemas/test/graduacion.test.mjs` (casos nuevos con Ajv): el ejemplo sigue válido; aprobado sin
`aprobacion_cliente` → inválido; con `aprobacion_cliente.finalidad` → inválido; con `referencia` sin `sha256:` →
inválido; el `rechazado` de `:26-33` (sin la clave) sigue válido. Reglas de dev-96: aprobado con `plan: "basico"` →
inválido; con `plan: "basico"` y `datos_personales.categorias: []` → válido; con `plan: "premium"` → válido; aprobado
con `mvp_origen.version` `0`, `"1"` y `null`, y sin la clave → inválido los cuatro; `rechazado` con
`mvp_origen: {repo, version: null}` → válido y con `version: "1.0.0"` → inválido; `rechazado` con dos categorías y
`plan: "basico"` → válido.

Test nuevo `tests/Generador/Graduar/DocumentoDeGraduacionTest.php` (`$mvp = ['slug' => 'taller-perez', 'cliente' => 'taller-perez']`):
- `DocumentoDeGraduacion::CLAVES_DE_FASES === ['mvp_origen', 'commit', 'volcado', 'compuerta_e2e', 'aprobacion_cliente']`.
- `armar($mvp, $datos, 'rechazado', 'm')` con `$datos` = las cinco claves de la lista (valores del ejemplo) más
  `'verificacion' => ['conteos' => ['clientes' => 3]]`, `'aprobacion_registro' => ['finalidad' => 'Puesta en producción del sistema']`
  y `'cualquier_cosa' => 1`: las cinco salen **idénticas** (`toBe`); `verificacion`, `aprobacion_registro` y
  `cualquier_cosa` no existen (`array_key_exists` false); `json_encode($doc)` no contiene `finalidad` ni `Puesta en producción`.
- Un paso no pisa el documento: `armar($mvp, ['estado' => 'rechazado', 'motivo' => 'colado', 'version' => 'otra',
  'entidad' => 'muni', 'cliente' => 'otro', 'imagen' => 'docker.io/malo/x', 'plan' => 'premium'], 'aprobado', null)` →
  `estado === 'aprobado'`, sin clave `motivo`, `version === 'graduacion/v1'`, `entidad === 'hefesto'`,
  `cliente === 'taller-perez'`, `imagen === 'ghcr.io/buguenocesar92/taller-perez'`, `plan === 'basico'`.
- Si algún caso de G1/G2 dependía de que una clave fuera de la lista llegara al documento, se corrige ese caso (no la
  lista) y se anota en el commit.

Verificación:
- `bash $S/verificar.sh graduar-g4 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/GraduacionJsonTest.php tests/Generador/Graduar/DocumentoDeGraduacionTest.php'`
- `bash $S/verificar.sh graduar-g4 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`
- `bash $S/verificar.sh graduar-g4 1 'test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test'`

## Tarea 2 — `PasoSiempre`, `CorredorDeFases` y `ContextoDeGraduacion`

Test `tests/Generador/Graduar/CorredorDeFasesTest.php` (casos nuevos; requiere `Corte/ayudas.php` para los dobles):
- `(new ReflectionClass(PasoSiempre::class))->isInterface()` y `getMethods() === []`.
- **Un `PasoSiempre` corre en cada corrida:** corredor `[$siempre, $espia]` con `$siempre` = `PasoSiempreDePrueba`
  que devuelve `ok(['x' => 1])` y luego `ok(['x' => 2])`; dos `correr()` seguidos sobre el **mismo** estado →
  `$siempre->veces === 2`, `$espia->veces === 1` (el paso normal `hecho` no se repite), la segunda corrida trae
  `datos['x'] === 2` y `$estado->datosDe('siempre') === ['x' => 2]` (datos frescos, no los guardados).
- **Un `PasoSiempre` que deja de pasar corta la reanudación:** `$siempre` devuelve `ok()` y luego
  `rechazo('ya no vale')`; segunda corrida → `resultados === ['siempre' => 'rechazo']`, `motivo === 'ya no vale'`,
  `$estado->hecho('siempre') === false` y `$espia->veces === 1`.
- Un paso normal ya `hecho` sigue sin repetirse (el caso existente de G1 no cambia).
- `new ContextoDeGraduacion($origen, $dir, 'postgres', 'corte', $estado)` (cinco argumentos) sigue funcionando, con
  `destinatarioAge === null` y `documentoAprobacion === null`; con los dos argumentos nombrados, los devuelve tal cual.

Verificación:
- `bash $S/verificar.sh graduar-g4 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/CorredorDeFasesTest.php'`
- `bash $S/verificar.sh graduar-g4 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`

## Tarea 3 — AprobacionDelCliente y PasoAprobacionDelCliente

Test `tests/Generador/Graduar/Corte/AprobacionDelClienteTest.php` (unidad; `validar(…, 'taller-perez', AHORA)`):
- `aprobacionValida()` → `[]`. También `[]` con `fecha` `2026-11-30T13:00:00Z`, con `2026-11-30T10:00:00.250-03:00`,
  con `fecha` exactamente `2026-12-01T12:00:00-03:00` (ahora) y con `2026-11-01T12:00:00-03:00` (30 días justos).
- Cada mutación da **exactamente un** error, con el texto exacto de §Contrato (dataset `[cambio, mensaje]`):
  clave extra `observaciones` → regla 1; `version` `"1"` (string) y `2` → regla 2; `cliente` `otro-cliente` → regla 3;
  `aprobado_por` = `{"rol":"representante-legal","nombre":"Ana Pérez"}`, = `{"rol":"gerente","correo":"ana@correo-falso.cl"}`,
  = `{"nombre":"Ana Pérez"}`, = `"representante-legal"` (string) → regla 4 (y el mensaje **no** contiene `Ana` ni `correo-falso`);
  `rol` `Representante Legal`, `ana@correo-falso.cl`, `12345678-5`, `''` → regla 5;
  `fecha` `2026-11-30`, `2026-11-30 10:00:00`, `30/11/2026`, `2026-02-30T10:00:00Z`, `20261130T100000Z`, `null` → regla 6;
  `fecha` `2026-12-01T12:00:01-03:00` y `2027-01-01T00:00:00Z` → regla 7;
  `fecha` `2026-11-01T11:59:59-03:00` y `2025-11-30T10:00:00-03:00` → regla 8;
  `finalidad` `''`, `'   '`, `str_repeat('x', 501)`, `123` → regla 9;
  `finalidad` `avisar a ana@correo-falso.cl` y `cliente 12.345.678-5` → regla 10;
  `documento_sha256` de 63 hex, en mayúsculas, con una `g`, `null` → regla 11; el sha256 de la cadena vacía → regla 12.
- Varias reglas rotas a la vez (`version` 2 + `cliente` distinto + `finalidad` vacía) → tres errores en el orden 2, 3, 9.

Test `tests/Generador/Graduar/Corte/PasoAprobacionDelClienteTest.php` (paso con `AHORA` inyectado; salvo que se diga
otra cosa, `contextoDeCorte(documento: documentoFirmado())` y `aprobacionValida()` escrita en `graduacion/`):
- `nombre() === 'aprobacion-cliente'` y el paso es `instanceof PasoSiempre`.
- **No corre en verificación:** `contextoDeCorte('verificacion')` con una aprobación válida escrita → `ok === false` y
  motivo exacto `la aprobación del cliente solo se exige con --modo=corte`.
- Sin archivo → motivo exacto del paso 3. Archivo que es enlace simbólico a un JSON válido fuera del temp → paso 2.
  Archivo de 20 000 bytes → paso 4. Contenido `{roto`, `[]` y `"texto"` → paso 5.
- **Válida** → `ok`, `datos === ['aprobacion_cliente' => ['fecha' => '2026-11-30T10:00:00-03:00', 'rol' => 'representante-legal',
  'referencia' => 'sha256:'.hash('sha256', DOCUMENTO_DE_PRUEBA)], 'aprobacion_registro' => ['finalidad' => 'Puesta en producción del sistema de órdenes del taller']]`
  (`toBe`: mismas claves y mismo orden); `datos['aprobacion_cliente']` pasa `ValidadorDeGraduacion::erroresDeAprobacionDelCliente` con `[]`.
- **Documento firmado** (motivos exactos del paso 7): sin `documento` en el contexto → 7a; `documento` = enlace
  simbólico al documento real → 7b; ruta inexistente → 7c; el documento copiado a `<copia del MVP>/docs/aprobacion.pdf`
  y a `<copia>/graduacion/aprobacion.pdf` → 7d en ambos; `documentoFirmado('otro contenido')` → 7f. En 7c, 7d y 7f el
  motivo **no** contiene la ruta ni `aprobacion-firmada`.
- **El documento nunca se copia ni se guarda:** tras el caso válido, el documento sigue en su ruta con el mismo
  sha256, bajo la copia del MVP no hay ningún archivo cuyo contenido contenga `documento firmado de prueba`, y
  `graduacion/` tiene exactamente los archivos que tenía antes de ejecutar el paso.
- `cliente` `otro-cliente` → motivo exacto de la regla 3; `aprobado_por` con `nombre` → motivo exacto de la regla 4, y ni
  el motivo ni ningún archivo bajo `graduacion/` distinto de `aprobacion-cliente.json` contiene `Ana Pérez`.
- Dos reglas rotas → motivo = los dos mensajes unidos por un espacio. Con una regla rota **y** sin documento → solo el
  motivo de la regla (el paso 6 corta antes del 7).
- Sin reloj inyectado (`new PasoAprobacionDelCliente`), una aprobación con `fecha` = ahora real menos una hora → `ok`.

Verificación:
- `bash $S/verificar.sh graduar-g4 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte/AprobacionDelClienteTest.php tests/Generador/Graduar/Corte/PasoAprobacionDelClienteTest.php'`
- `bash $S/verificar.sh graduar-g4 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte'`

## Tarea 4 — DestinatarioAge y BorradoSeguro

Test `tests/Generador/Graduar/Corte/DestinatarioAgeTest.php` (unidad; cada caso escribe su archivo en `Prueba::dir()`):
- `DESTINATARIO_CON_FORMA."\n"` → `clave === DESTINATARIO_CON_FORMA`; sin fin de línea y con `\r\n` final, igual.
- Motivos exactos de §Contrato: archivo ausente (el mensaje contiene la ruta y `--solo-preparar`); vacío y solo `\n` →
  vacío; dos líneas (`clave\nclave\n`) → una sola línea; `# isla taller-perez\n<clave>\n` → una sola línea;
  solo `# isla taller-perez\n` → comentario; `ssh-ed25519 AAAA…\n` → no empieza con age1; `age1corta\n` y
  `'age1'.str_repeat('b', 58)` (la `b` no es bech32) → forma; `'age1pq1'.str_repeat('q', 100)` y
  `'age1yubikey1'.str_repeat('q', 58)` → `destinatario age no soportado: …`;
  `'AGE-SECRET-KEY-1'.str_repeat('Q', 58)."\n"` → clave privada, y el mensaje **no** contiene `QQQQ`; archivo de 2000
  bytes → no se puede leer.
- **Enlaces (sin `$dirIslas`):** `desdeArchivo(<enlace simbólico a un destinatario válido>)` → motivo exacto de enlace
  simbólico; el archivo apuntado queda intacto.
- **Dentro de `islas/`:** con `<infra>/islas/taller-perez.age.pub` válido, `desdeArchivo($ruta, '<infra>/islas')` →
  `clave`; el mismo archivo como **enlace simbólico** dentro de `islas/` a un destinatario de `<otro>/` → enlace
  simbólico; `<infra>/islas/sub` enlace simbólico a `<otro>/` y ruta `<infra>/islas/sub/taller-perez.age.pub` (archivo
  real en `<otro>/`) → `queda fuera de islas/ de GRADUAR_INFRA_CONTABO_DIR`; `desdeArchivo('<infra>/taller-perez.age.pub', '<infra>/islas')`
  (archivo válido un nivel arriba) → el mismo motivo.
- `rutaPara('/x/isla.pub', ['GRADUAR_INFRA_CONTABO_DIR' => '/infra'], 'taller-perez') === '/x/isla.pub'`;
  `rutaPara(null, ['GRADUAR_INFRA_CONTABO_DIR' => '/infra/'], 'taller-perez') === '/infra/islas/taller-perez.age.pub'`;
  `rutaPara(null, [], 'taller-perez')`, `rutaPara('', ['GRADUAR_INFRA_CONTABO_DIR' => false], …)` y
  `rutaPara(null, ['GRADUAR_INFRA_CONTABO_DIR' => ''], …)` → `ErrorDeGraduacion` con el motivo exacto.
- `resolver`: con opción = archivo válido **fuera** de cualquier `islas/` y entorno `[]` → `clave` (la opción no exige
  `islas/`); con opción = enlace simbólico → enlace simbólico; con `null` y entorno apuntando a `<infra>` cuyo
  `islas/taller-perez.age.pub` es un enlace → enlace simbólico; con `null` y `<infra>/islas` enlazado **entero** a
  `<otro>/islas` con el archivo real allá → `clave` (el directorio de infra-contabo es del operador: se resuelve).

Test `tests/Generador/Graduar/Corte/BorradoSeguroTest.php` (unidad):
- Archivo de 3 MiB + 17 bytes con contenido conocido: tras `borrar`, `file_exists` es false.
- **Prueba de sobrescritura (sin enlaces duros):** el test abre antes una manija de lectura (`fopen($ruta, 'rb')`) al
  archivo, que contiene el marcador `ana.perez@correo-falso.cl`; tras `borrar($ruta)`, `$ruta` no existe y, leyendo
  desde el inicio por esa manija, se obtienen tantos bytes como el tamaño original y **no** contienen el marcador
  (demuestra que se sobrescribió antes del `unlink`).
- **Enlace duro:** `link($ruta, $otro)`; `borrar($ruta)` lanza `ErrorDeGraduacion` con mensaje exacto
  `volcado con enlaces: no se sobrescribe`; `$ruta` **sigue existiendo** y `file_get_contents($ruta)` y
  `file_get_contents($otro)` son **idénticos al original** byte a byte (no se tocó nada).
- **Enlace simbólico:** `borrar(<enlace a un archivo>)` → el mismo mensaje exacto; el enlace sigue ahí y el archivo
  apuntado queda intacto.
- Archivo vacío → se borra sin error. Ruta inexistente → `ErrorDeGraduacion`.

Verificación:
- `bash $S/verificar.sh graduar-g4 4 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte/DestinatarioAgeTest.php tests/Generador/Graduar/Corte/BorradoSeguroTest.php'`
- `bash $S/verificar.sh graduar-g4 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte'`

## Tarea 5 — PasoPrepararCifrado y PasoCifradoAge

Test `tests/Generador/Graduar/Corte/PasoPrepararCifradoTest.php`:
- `nombre() === 'preparar-cifrado'` y el paso es `instanceof PasoSiempre`.
- `contextoDeCorte('verificacion')` → motivo exacto `la preparación del cifrado solo corre con --modo=corte`.
- Sin `--destinatario-age` ni `GRADUAR_INFRA_CONTABO_DIR` (entorno `[]`) → motivo exacto de `rutaPara`. Con
  `islas/taller-perez.age.pub` que es enlace simbólico → motivo de enlace simbólico. Con `islas/otro-slug.age.pub`
  solamente → archivo ausente (se arma con el slug del MVP).
- Destinatario con forma válida y binario `age-que-no-existe` → `falta age en el PATH: …`.
- Binario `fixtures/graduar-corte/age-falla` → motivo exacto `destinatario age inválido: age no lo acepta (código 7)`.
  Binario `age-basura` (sale 0) → `ok` y `datos === []`.
- En **todos** los casos de este archivo `graduacion/` queda con exactamente los archivos que tenía antes (el paso no
  escribe nada: ni `volcado.dump`, ni `*.age`, ni `*.tmp`).
- **`age` real** (si `(new ExecutableFinder)->find('age')` o `find('age-keygen')` es null: `$this->markTestSkipped(SIN_AGE)`):
  `destinatarioReal()` → `ok`; `DESTINATARIO_CON_FORMA` (forma válida, checksum bech32 roto) → motivo exacto
  `destinatario age inválido: age no lo acepta (código 1)`.
- **El destinatario roto frena el corte antes de volcar** (mismo skip): `$volcar = new PasoEspia('volcar-datos',
  fn ($ctx) => volcadoDePrueba($ctx))`; `(new CorredorDeFases([new PasoPrepararCifrado('age', $entorno), $volcar,
  new PasoCifradoAge('age', $entorno)]))->correr($ctx, $ctx->estado())` con `islas/taller-perez.age.pub` =
  `DESTINATARIO_CON_FORMA` → `resultados === ['preparar-cifrado' => 'rechazo']`, `motivo` empieza con
  `destinatario age inválido`, `$volcar->veces === 0`, y **no existen** `graduacion/volcado.dump` ni
  `graduacion/volcado.dump.age`. El mismo caso con binario `age-falla` en `PasoPrepararCifrado` (sin skip) → mismas
  cuatro comprobaciones con `(código 7)`.

Test `tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php`:
- `nombre() === 'cifrado-age'` y el paso **no** es `instanceof PasoSiempre`.
- **No corre en verificación:** `contextoDeCorte('verificacion', destinatario válido)` + `volcadoDePrueba` → rechazo exacto
  `el cifrado del volcado solo corre con --modo=corte`; `volcado.dump` sigue igual byte a byte y no existe `volcado.dump.age`.
- Sin el paso `volcar-datos` en el estado → `falta el volcado de corte: el paso volcar-datos no terminó`.
- Sin `--destinatario-age` ni `GRADUAR_INFRA_CONTABO_DIR` (entorno inyectado `[]`) → motivo exacto de `rutaPara`.
- Con `GRADUAR_INFRA_CONTABO_DIR` = temp que tiene `islas/taller-perez.age.pub` de **dos líneas** → motivo de una sola línea;
  con `islas/otro-slug.age.pub` solamente → motivo de archivo ausente; con el archivo como enlace simbólico → enlace
  simbólico, y `volcado.dump` sigue intacto.
- Destinatario con forma válida pero binario `age-que-no-existe` → motivo exacto del paso 4; el texto plano sigue.
- Texto plano ausente, sin cifrado → motivo `falta graduacion/volcado.dump: …`; ausente con un `volcado.dump.age` puesto a
  mano → el motivo de «sin registrar». `volcado.dump` que es enlace simbólico → rechazo con `enlace simbólico`.
- **`volcado.dump` con enlace duro** (`link(volcado.dump, <Prueba::dir()>/copia)`, binario `age-basura`) → motivo exacto
  `volcado con enlaces: no se sobrescribe`; `volcado.dump` y la copia quedan **idénticos al original**, y no existe
  `volcado.dump.age` ni ningún `*.tmp` (no se llegó a llamar a `age`).
- `volcado.dump` modificado tras registrar el estado → `graduacion/volcado.dump no es el que dejó el paso volcar-datos`.
- Binario `fixtures/graduar-corte/age-falla` → motivo exacto con `código 7`; `volcado.dump` intacto; no existe
  `volcado.dump.age` ni ningún `*.tmp` en `graduacion/`.
- Binario `age-basura` → `age no dejó un archivo cifrado válido: …`; mismas tres comprobaciones.
- **Cifrado real** (skip con `SIN_AGE` si falta `age` o `age-keygen`): `destinatarioReal()` escrito en
  `<temp>/infra/islas/taller-perez.age.pub`; paso con entorno `['GRADUAR_INFRA_CONTABO_DIR' => '<temp>/infra']`,
  `motor` `postgres`. Se espera: `ok`; `datos === ['volcado' => ['sha256' => hash_file('sha256', graduacion/volcado.dump.age),
  'formato' => 'pg_dump -Fc', 'motor_origen' => 'postgres', 'motor_destino' => 'postgres', 'conteos' => ['clientes' => 3, 'ordenes' => 3]]]`
  (mismas claves, ni una más); ese sha256 es **distinto** del sha256 del texto plano; `volcado.dump` **ya no existe**;
  `volcado.dump.age` empieza con `age-encryption.org/v1`, tiene permisos `0600` y no contiene `PGDMP-prueba`;
  `age -d -i <identidad> -o <temp>/salida volcado.dump.age` sale 0 y `file_get_contents(salida) === $contenido`
  original; no quedan `*.tmp`; `graduacion/datos.json` tiene la clave `cifrado` con el mismo sha256.
- Mismo caso real pasando la ruta por `contextoDeCorte(destinatario: <ruta>)` y entorno `[]` → `ok` (la opción manda
  sobre el entorno: con `GRADUAR_INFRA_CONTABO_DIR` apuntando a un directorio vacío también da `ok`).
- Defensa en profundidad (mismo skip): `PasoCifradoAge` solo, con `DESTINATARIO_CON_FORMA` → rechazo que empieza con
  `age falló (código`, texto plano intacto.
- Candado `tests/Generador/Graduar/Corte/SinShellEnCorteTest.php` (unidad): ningún `generador/Graduar/Corte/*.php`
  contiene `shell_exec(`, `exec(`, `passthru(`, `system(`, `proc_open(`, `popen(`, `fromShellCommandline`, `echo `,
  `print_r(`, `var_dump(` ni `error_log(`.

Verificación:
- `bash $S/verificar.sh graduar-g4 5 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte/PasoPrepararCifradoTest.php tests/Generador/Graduar/Corte/PasoCifradoAgeTest.php tests/Generador/Graduar/Corte/SinShellEnCorteTest.php'`
- `bash $S/verificar.sh graduar-g4 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte'`
  (en el Xeon los casos reales **corren**: la salida no debe mostrar el skip de `age`; si lo muestra, revisar el PATH).

## Tarea 6 — Opciones y registro de los pasos en ComandoGraduar; reanudación

Test `tests/Generador/Graduar/Corte/PasosDeCorteRegistradosTest.php` (+ ajuste de `tests/Generador/Graduar/ComandoGraduarTest.php`
solo si un caso de G1/G2 cambia de motivo por el orden nuevo; se anota en el commit):
- Nombres de `ComandoGraduar::pasosPorOmision('verificacion')`: **no** contiene `aprobacion-cliente`, `preparar-cifrado`
  ni `cifrado-age`.
- Nombres de `pasosPorOmision('corte')`, quitando `compuerta-e2e` si está:
  `=== ['verificar-origen', 'verificacion', 'aprobacion-cliente', 'preparar-cifrado', 'volcar-datos', 'cifrado-age']`
  (`toBe`). Si `compuerta-e2e` está, su índice queda entre el de `verificacion` y el de `aprobacion-cliente`.
- Binario real: `bin/scaffold graduar <copia> --destinatario-age=/x/isla.pub` (modo por omisión) sale 2, stderr contiene
  `--destinatario-age solo aplica con --modo=corte` y no se crea `graduacion/`; lo mismo con
  `--documento-aprobacion=/x/a.pdf` y `--documento-aprobacion solo aplica con --modo=corte`; `bin/scaffold graduar --help`
  lista `--destinatario-age` y `--documento-aprobacion`.
- `CommandTester` con `[$espia]`, `--modo=corte --destinatario-age=/x/isla.pub --documento-aprobacion=/x/a.pdf` → el
  contexto que vio el espía tiene `destinatarioAge === '/x/isla.pub'` y `documentoAprobacion === '/x/a.pdf'`.
- **Sin aprobación no se vuelca:** `[new PasoAprobacionDelCliente, $espia]`, `--modo=corte`, **sin**
  `aprobacion-cliente.json`: sale 1, `graduacion.json` tiene `estado: rechazado` y `motivo` exacto del paso 3 de la
  aprobación, y `$espia->veces === 0`.
- **Sin documento no se vuelca:** mismos pasos, aprobación válida (fecha de hace una hora) y **sin**
  `--documento-aprobacion`: sale 1, `motivo` exacto del paso 7a, `$espia->veces === 0`.
- **`aprobacion_cliente` llega al documento y `finalidad` no:** `[new PasoAprobacionDelCliente]`, `--modo=corte
  --documento-aprobacion=<documentoFirmado()>`, aprobación válida con `fecha` = `$f` (hace una hora, `DATE_RFC3339`):
  `graduacion/graduacion.json` tiene `aprobacion_cliente === ['fecha' => $f, 'rol' => 'representante-legal',
  'referencia' => 'sha256:'.hash('sha256', DOCUMENTO_DE_PRUEBA)]` (`toBe`); el **texto** de `graduacion.json` no
  contiene `finalidad`, `aprobacion_registro`, `Puesta en producción` ni `documento_sha256`; `graduacion/estado.json`
  sí tiene `pasos.aprobacion-cliente.datos.aprobacion_registro.finalidad`. El documento queda `rechazado` con motivo
  exacto `faltan pasos: volcar-datos, compuerta-e2e` (`APORTES` real: no hay volcado ni compuerta en este caso).
- **Reanudación: la aprobación se revalida** (mismo `ComandoGraduar([new PasoAprobacionDelCliente, $espia])`, mismos
  argumentos de arriba, dos corridas sobre la misma copia): tras la primera, `$espia->veces === 1` y
  `estado.json` tiene `pasos.aprobacion-cliente.ok === true`. Se **borra** `graduacion/aprobacion-cliente.json`.
  Segunda corrida: sale 1, `graduacion.json` `estado: rechazado` con `motivo` exacto del paso 3 de la aprobación,
  sin clave `aprobacion_cliente`; `estado.json` tiene `pasos.aprobacion-cliente.ok === false`; `$espia->veces === 1`.
- **Reanudación: el documento se revalida:** igual que el caso anterior, pero entre las dos corridas se **reescribe el
  documento firmado** con `otro contenido` (la aprobación JSON queda): segunda corrida sale 1 con `motivo` exacto del
  paso 7f.

Verificación:
- `bash $S/verificar.sh graduar-g4 6 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Corte/PasosDeCorteRegistradosTest.php'`
- `bash $S/verificar.sh graduar-g4 6 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`

## Tarea final

- `bash $S/verificar.sh graduar-g4 final '~/bin/carga-segura graduar-g4 -- bash -c "php -d memory_limit=2G vendor/bin/pest tests/Generador && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"'`
- `bash $S/verificar.sh graduar-g4 final 'test -d schemas/node_modules || npm --prefix schemas ci --ignore-scripts; npm --prefix schemas test'`
- `bash $S/verificar.sh graduar-g4 final 'red-team-fuzzer .'` y `bash $S/verificar.sh graduar-g4 final 'universal-pattern-detector --with-semgrep .'`
  (salida 1 = hallazgo alto: se corrige).
- `ElGeneradorNoViajaNiContaminaTest` y `LosTestsDelGeneradorNoViajanTest` en verde (van en la suite de arriba); si exigen
  registrar `generador/Graduar/Corte`, `tests/Generador/Graduar/Corte` o `fixtures/graduar-corte`, hacerlo.
  `age-falla` y `age-basura` quedan con modo 100755 en git (`git ls-files -s` lo muestra).
- Tras construir, comprobar que no quedó ningún `clave.txt`, `*.age`, `aprobacion-firmada.pdf` ni `volcado.dump` de
  prueba dentro del worktree (`git status --short` limpio salvo lo commiteado) y que la skill del arquitecto no fue tocada.
- Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Copiar el volcado cifrado a la isla, descifrarlo, restaurarlo, comparar conteos y borrar allá (lo hace
  `hefesto desplegar --aplicar`, dev-96); generar el par `age` o escribir `islas/<slug>.age.pub` (`--solo-preparar`).
- El volcado mismo, los conteos y la copia de verificación (G2); Postgres→MariaDB y `mariadb-dump` (G5); la compuerta (G3).
- La copia del esquema `graduacion/v1` que publica infra-contabo (dev-96 la actualiza con el mismo `aprobacion_cliente`
  acordado el 29-nov); este carril solo toca la copia local `schemas/graduacion/`.
- **Firma criptográfica del cliente (riesgo residual, mejora pendiente).** `--documento-aprobacion` prueba que el
  operador tiene un archivo cuyo sha256 coincide con `documento_sha256`, no que el cliente lo firmó: un operador
  malicioso podría fabricar el JSON **y** el documento. Verificar una firma electrónica del cliente sobre el documento
  (o sobre el registro) queda pendiente; hasta entonces la garantía es de trazabilidad (rol, fecha, hash), no de
  autenticidad. Tampoco se guarda ningún dato que identifique a la persona que aprobó.
- `CorredorDeFases::APORTES` (no se agrega `aprobacion_cliente`: lo exige el validador del contrato).
- Recuperación automática de un corte interrumpido entre el cifrado y el registro del estado (se rechaza con
  instrucción manual); comprobar que el destinatario no cambió entre `preparar-cifrado` y `cifrado-age`.
- Destinatarios `age` que no sean X25519 nativos (plugins, post-cuánticos, `-R` con varios destinatarios, claves SSH).
- `ci.yml` y cualquier workflow, `composer.json`/`composer.lock` (sin dependencias nuevas), `tests/Pest.php`.

## Decisiones del arquitecto (29-nov), integradas

- `aprobacion_cliente: {fecha, rol, referencia}` obligatorio si `aprobado`, validador + esquema + ejemplo, y lista blanca en `armar` → Tarea 1.
- Reglas de dev-96: con datos personales el plan no puede ser `basico` (solo en `aprobado`) y `mvp_origen.version` entero ≥ 1; ejemplo a `plan: intermedio`, esquema alineado → Tarea 1.
- La aprobación se revalida siempre (`PasoSiempre` + `CorredorDeFases.php:92`) → Tarea 2; test de reanudación → Tarea 6.
- `--documento-aprobacion` fuera del repo, sha256 == `documento_sha256`, nunca se copia → Tareas 3 y 6; firma del cliente → Fuera de alcance.
- Destinatario sin enlaces y dentro de `islas/`; solo X25519 nativo («destinatario age no soportado») → Tarea 4.
- Paso `preparar-cifrado` con validación real de `age` antes de `volcar-datos` → Tarea 5; orden de corte → Tarea 6.
- Borrado seguro que rechaza enlaces duros y simbólicos sin tocar nada → Tareas 4 y 5.
- El paso de volcado de G2 se llama `volcar-datos` (`CorredorDeFases::APORTES`) → §Contrato y Tareas 5 y 6.
- `age` en el CI: los casos reales se saltan con motivo y cada regla tiene un caso con binario de mentira → Tarea 5.

- El fixture `tests/Generador/fixtures/mvp-minimo/mvp.json` pasa a `plan: intermedio` en este carril (trae categorías
  de datos personales); la regla del plan aplica solo a `estado == aprobado`.

## Integración de la compuerta (arquitecto, 29-nov)

G3 dejó `PasoCompuerta` (`compuerta-e2e`) construido pero sin conectar. Este carril lo conecta en
`ComandoGraduar::pasosPorOmision()` con este orden exacto:
- `--modo=verificacion`: `verificar-origen`, `verificacion`, `compuerta-e2e`.
- `--modo=corte`: `verificar-origen`, `verificacion`, `compuerta-e2e`, `aprobacion-cliente`, `preparar-cifrado`,
  `volcar-datos`, `cifrado-age`.
Test en `ComandoGraduarTest`: los nombres de `pasosPorOmision()` para cada modo, en ese orden exacto; y sin
`GRADUAR_WCAG_DB_URL` el modo verificación queda `rechazado` con el motivo de la compuerta (no con «faltan pasos»).

PLAN_LISTO
