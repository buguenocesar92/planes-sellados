# Plan f2-req-exportar — `requerimientos:exportar` con huella y firma verificadas

Carril F2 de la fábrica de MVP (solo Hefesto; nada de `entidad: muni`). Spec aprobada:
`/home/cesar/ai-worktrees/_prompts/spec-fabrica.md` §1 (líneas 88-93), §2 paso 1 (99-100), §6 (217-224) y decisiones
del arquitecto 4 (265-266) y 9 (282-284). Rama `feature/fabrica-f2-req-exportar`, sobre `feature/req-api` (b346090).

Objetivo: el módulo `presets/modulos/requerimientos` gana el comando
`php artisan requerimientos:exportar REQ-AAAA-NNNN --salida=<dir> [--tenant=<id>]`, que escribe `requerimiento.json` y
`requerimiento.comprobante.json`. Esos dos archivos son la **única** entrada de `scaffold mvp` (F3): la fábrica nunca
lee la base del portal. El comando verifica la huella SHA-256 y la firma (por `kid`, contra las claves públicas
publicadas) **antes** de tocar el disco, y escribe de forma atómica.

## Diagnóstico

1. **No existe ninguna exportación.** `presets/modulos/requerimientos/src/RequerimientosServiceProvider.php:70` registra
   tres comandos (`VencerEmergencias`, `SincronizarTrazas`, `VerificarComprobante`); ninguno escribe la especificación.
2. **La firma actual es simétrica y no sirve para «claves públicas».**
   `presets/modulos/requerimientos/src/Comprobante/FirmaDeComprobante.php:76-79` firma con `hash_hmac('sha256', …)` y
   verifica con la misma clave secreta (`:61-71`). Un HMAC no tiene clave pública: quien verifica puede firmar. La spec
   (decisión 9, líneas 282-284) y el contrato de F1
   (`/home/cesar/ai-worktrees/hefesto-f1-catalogo/schemas/mvp/v1.schema.json`, `$defs.requerimiento.kid`: «Identificador
   de la clave pública con que se firmó el comprobante») piden verificación con clave pública. **Decisión de este plan:**
   el comprobante de exportación se firma con **Ed25519** (`ext-sodium`, presente en el host PHP 8.4.28 y en la imagen
   `hefesto-scaffold-app:release-20261122`, PHP 8.5.13) con una clave **propia de la exportación**. La firma HMAC del
   portal no se toca.
3. **El comprobante actual solo sale en `desplegado_auditado`.**
   `presets/modulos/requerimientos/src/Http/Portal/ComprobanteController.php:30` y `:50` devuelven 409 antes de ese
   estado, y su contenido (`:77-96`) incluye `trazas` de GitHub. La fábrica exporta desde `aprobado_solicitante`
   (spec línea 92-93 y decisión 4): hace falta un comprobante de exportación propio, sin trazas (minimización).
4. **La huella cubre un snapshot canónico, no el modelo.**
   `presets/modulos/requerimientos/src/Probanza/ProbanzaRequerimientoService.php:22` (`CAMPOS_SELLADOS`), `:29-56`
   (`snapshot`, agrega `clarificaciones`), `:61-67` (`canonico`: claves ordenadas recursivamente, listas en su orden,
   `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION`), `:72-75` (`huella`) y `:110-130`
   (`verificar`: modelo, última versión y su snapshot deben dar la misma huella). Para que F3 pueda **recalcular** el
   SHA-256, `requerimiento.json` tiene que llevar ese snapshot tal cual (bloque `sellado`), escrito con
   `JSON_PRESERVE_ZERO_FRACTION` (si `1.0` se vuelve `1`, la huella cambia: ver
   `presets/modulos/requerimientos/src/Models/Requerimiento.php:134-142`).
5. **La consola no tiene tenant y el código no es único global.**
   `presets/modulos/requerimientos/src/Tenancy/TenantScope.php:24-28` devuelve cero filas sin tenant resuelto, y
   `presets/modulos/requerimientos/database/migrations/0002_create_req_requerimientos_table.php:32` hace único
   `(tenant_id, codigo)`: el mismo `REQ-2026-0001` existe en dos tenants. El comando busca `withoutGlobalScopes()` y
   exige `--tenant` cuando el código es ambiguo.
6. **PII y secretos.** `descripcion_original` está cifrada y fuera del sello
   (`presets/modulos/requerimientos/src/Models/Requerimiento.php:85`, `ProbanzaRequerimientoService.php:16-18`): no se
   exporta. El snapshot sí trae `solicitante_id` (entero interno, sin nombre ni correo); va porque sin él la huella no
   se puede recalcular. Nada más del solicitante sale.
7. **Estados exportables** (`presets/modulos/requerimientos/src/Enums/EstadoRequerimiento.php:13-17`):
   `aprobado_solicitante`, `en_construccion`, `desplegado_auditado`. `borrador`, `en_clarificacion`,
   `emergencia_fast_track` y `regularizacion_vencida` no se exportan.
8. **Cómo se prueba acá.** Los tests del módulo viven en `tests/Generador/Modulos/Requerimientos/` y arrancan con
   `Arranque::preparar()` (`tests/Generador/Modulos/Requerimientos/Arranque.php:37-58`). Este carril tiene su runner
   propio, con bases desechables que no comparte con req-api:
   - `bash .superpowers/minimax/f2-req-exportar/preparar.sh` → deja `vendor/` (sincroniza el del worktree hermano
     `~/ai-worktrees/hefesto-req-api` solo si `composer.lock` es idéntico; reanudable). Ya está corrido.
   - `bash .superpowers/minimax/f2-req-exportar/pest.sh <ruta|flags>` → Pest dentro de la imagen del scaffold, MariaDB
     en `127.0.0.1:33627` y PostgreSQL en `127.0.0.1:54627` (contenedores `f2-exp-*`).
   - Línea base en HEAD (b346090), corrida por el arquitecto el 29-nov:
     `bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos` → **242 pasan, 4 se saltan (humo), 1301 aserciones, salida 0**.
   - `bash .superpowers/minimax/f2-req-exportar/limpiar.sh` detiene los contenedores al terminar.

### Contrato de salida (lo consume `scaffold mvp`, F3)

`requerimiento.json` — claves exactas y en este orden:

```json
{
  "formato": "hefesto.requerimiento-exportado/v1",
  "codigo": "REQ-2026-0012",
  "tenant": "taller-perez",
  "cliente": "taller-perez",
  "estado": "aprobado_solicitante",
  "version": "1.0",
  "hash_integridad_sha256": "<64 hex>",
  "aprobado_en": "2026-11-29T10:00:00+00:00",
  "sellado": { "…": "snapshot_json de la última versión, sin tocar" }
}
```

- `sellado` = `snapshot_json` de la **última** `RequerimientoVersion`, solo después de que
  `ProbanzaRequerimientoService::verificar()` dio `true`. Sus claves son `CAMPOS_SELLADOS` + `clarificaciones`.
- `cliente` = `tenant_id` (el módulo no tiene otra noción de cliente; ver «Dudas» en el reporte del arquitecto).
- Regla de verificación: `sha256(canonico(sellado)) === hash_integridad_sha256`.

`requerimiento.comprobante.json` — claves exactas y en este orden:

```json
{
  "comprobante": {
    "formato": "hefesto.requerimiento-comprobante/v1",
    "codigo": "REQ-2026-0012",
    "tenant": "taller-perez",
    "cliente": "taller-perez",
    "estado": "aprobado_solicitante",
    "version_actual": "1.0",
    "hash_integridad_sha256": "<64 hex>",
    "aprobado_en": "2026-11-29T10:00:00+00:00",
    "verificado": true,
    "emitido_en": "2026-11-29T10:00:00+00:00"
  },
  "alg": "Ed25519",
  "kid": "exp-2026-11",
  "firma": "<base64 de 64 bytes>"
}
```

- `firma` = `base64( sodium_crypto_sign_detached( ProbanzaRequerimientoService::canonico(comprobante), clave_secreta ) )`.
- Ambos archivos se escriben con
  `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR`
  y un salto de línea final.

Claves públicas publicadas — `presets/modulos/requerimientos/config/requerimientos-claves.json` (se actualiza por PR;
nace **vacío**, así que hasta que César publique una clave toda exportación falla cerrada con `kid_desconocido`):

```json
{ "formato": "hefesto.requerimientos-claves/v1", "claves": [ { "kid": "exp-2026-11", "alg": "Ed25519", "clave_publica": "<base64 de 32 bytes>" } ] }
```

Configuración nueva en `presets/modulos/requerimientos/config/requerimientos.php` (bloque `exportacion`, después de
`comprobante`):

```php
    // Exportación para la fábrica de MVP. Firma Ed25519 con clave propia: la semilla (32 bytes en base64) va en
    // .env y nunca se versiona; las claves públicas se publican por PR en config/requerimientos-claves.json.
    'exportacion' => [
        'clave_privada' => env('REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA'),
        'kid' => env('REQUERIMIENTOS_EXPORTACION_KID'),
        // Ruta local del archivo de claves públicas. null → config/requerimientos-claves.json del módulo.
        'claves_publicas' => env('REQUERIMIENTOS_EXPORTACION_CLAVES_PUBLICAS'),
    ],
```

Motivos de rechazo (código estable; la consola imprime `Exportación rechazada [<motivo>]: <texto corto>` y sale con 1):
`codigo_invalido`, `salida_invalida`, `salida_ocupada`, `no_encontrado`, `tenant_ambiguo`, `no_exportable`,
`no_sellado`, `huella_no_calza`, `sin_clave`, `claves_publicas_ilegibles`, `kid_desconocido`, `firma_invalida`,
`formato_invalido`, `comprobante_no_corresponde`, `escritura_fallida`.

**Orden de las comprobaciones del comando** (los tests dependen de esta precedencia):
1. código (`~^REQ-[0-9]{4}-[0-9]{4}\z~`) → `codigo_invalido`;
2. ruta de salida → `salida_invalida` / `salida_ocupada`;
3. búsqueda (`withoutGlobalScopes()`, filtrada por `--tenant` si viene) → `no_encontrado` / `tenant_ambiguo`;
4. estado → `no_exportable`; 5. `hash_integridad_sha256` nulo o sin versión → `no_sellado`;
6. `ProbanzaRequerimientoService::verificar()` falso → `huella_no_calza`;
7. semilla o kid inválidos → `sin_clave`; 8. archivo de claves → `claves_publicas_ilegibles`;
9. se arman los dos JSON en memoria, se firma, y **esos mismos bytes** pasan por
   `VerificadorDeExportado::verificar()` contra las claves publicadas → `kid_desconocido` / `firma_invalida` / …;
10. recién entonces se escribe → `escritura_fallida`.

Hasta el paso 9 inclusive el comando **no crea ni modifica nada** en el disco.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un comando lineal (validar, armar, firmar, verificar, escribir)
  con un único algoritmo de firma y un único destino; no hay tres variantes concretas ni acoplamiento probado que
  justifiquen Strategy, Template Method ni Chain of Responsibility. Clases pequeñas con una responsabilidad bastan.

## Tarea 1 — Claves públicas y verificador del exportado (puros, sin Laravel ni red)

Es el contrato que reutiliza (o reimplementa) F3. No toca la base ni el disco de salida.

**Archivos**
- Crear `presets/modulos/requerimientos/src/Exportacion/ExportacionRechazada.php`
- Crear `presets/modulos/requerimientos/src/Exportacion/ClavesPublicas.php`
- Crear `presets/modulos/requerimientos/src/Exportacion/VerificadorDeExportado.php`
- Crear `presets/modulos/requerimientos/config/requerimientos-claves.json` con exactamente
  `{"formato": "hefesto.requerimientos-claves/v1", "claves": []}` (formateado con sangría de 4, salto final).
- Crear `tests/Generador/Modulos/Requerimientos/Exportacion/VerificadorDeExportadoTest.php` (abajo, completo).

**Firmas exactas** (namespace `Hefesto\Modulos\Requerimientos\Exportacion`, `declare(strict_types=1)`, clases `final`):

```php
final class ExportacionRechazada extends \RuntimeException
{
    public function __construct(public readonly string $motivo, string $mensaje) { parent::__construct($mensaje); }
}

final class ClavesPublicas
{
    public const FORMATO = 'hefesto.requerimientos-claves/v1';
    /** @throws ExportacionRechazada motivo `claves_publicas_ilegibles` */
    public static function desdeArchivo(string $ruta): self;
    /** @throws ExportacionRechazada motivo `claves_publicas_ilegibles` */
    public static function desdeJson(string $json): self;
    /** Clave pública cruda (32 bytes) o null si el kid no está publicado. */
    public function clave(string $kid): ?string;
    /** @return list<string> */
    public function kids(): array;
}

final class VerificadorDeExportado
{
    public const FORMATO_REQUERIMIENTO = 'hefesto.requerimiento-exportado/v1';
    public const FORMATO_COMPROBANTE = 'hefesto.requerimiento-comprobante/v1';
    public const ESTADOS_EXPORTABLES = ['aprobado_solicitante', 'en_construccion', 'desplegado_auditado'];
    /**
     * @return array{codigo: string, sha256: string, kid: string}
     * @throws ExportacionRechazada
     */
    public static function verificar(string $requerimientoJson, string $comprobanteJson, ClavesPublicas $claves): array;
}
```

**Reglas**
- `ClavesPublicas::desdeArchivo`: rechaza (`claves_publicas_ilegibles`) si la ruta contiene `://` (ningún *stream
  wrapper*: ni `http://`, ni `data://`, ni `phar://`), si no es archivo regular legible, o si pesa más de 65 536 bytes.
  Nunca abre la ruta antes de esas comprobaciones.
- `desdeJson`: exige objeto con `formato === FORMATO` y `claves` lista; cada entrada con `kid`
  (`~^[A-Za-z0-9._-]{1,40}\z~`), `alg === 'Ed25519'` y `clave_publica` base64 **estricto** de exactamente 32 bytes. Una
  entrada inválida o un `kid` repetido rechaza el archivo entero (falla cerrado). Lista vacía es válida.
- `VerificadorDeExportado::verificar`, en este orden:
  1. Forma → `formato_invalido`: ambos decodifican (`json_decode(..., true, 64, JSON_THROW_ON_ERROR)`) a objeto.
     Requerimiento: `formato === FORMATO_REQUERIMIENTO`; `codigo` calza `~^REQ-[0-9]{4}-[0-9]{4}\z~`; `tenant`,
     `cliente`, `estado`, `version` cadenas no vacías; `hash_integridad_sha256` calza `~^[0-9a-f]{64}\z~`; `sellado`
     arreglo asociativo. Comprobante: `comprobante` arreglo asociativo con `formato === FORMATO_COMPROBANTE`;
     `alg === 'Ed25519'`; `kid` con el patrón de kid; `firma` cadena.
  2. `$claves->clave($kid) === null` → `kid_desconocido`.
  3. Firma → `firma_invalida`: `base64_decode($firma, true)` debe dar exactamente 64 bytes (comprobarlo **antes** de
     llamar a sodium, que lanza si el largo no calza) y
     `sodium_crypto_sign_verify_detached($firma, ProbanzaRequerimientoService::canonico($comprobante), $publica)` debe
     ser `true`.
  4. Huella → `huella_no_calza`: `hash_equals($hash, ProbanzaRequerimientoService::huella($sellado))`.
  5. Correspondencia → `comprobante_no_corresponde`: `comprobante.codigo/tenant/cliente/estado/hash_integridad_sha256`
     iguales a los del requerimiento; `comprobante.version_actual === version`; `sellado.codigo === codigo`;
     `sellado.tenant_id === tenant`; `comprobante.verificado === true`; `estado` ∈ `ESTADOS_EXPORTABLES`.
  Devuelve `['codigo' => …, 'sha256' => hash_integridad_sha256, 'kid' => …]` (lo que F3 copia a `mvp.json`).
- Ninguna de las tres clases usa `config()`, `env()`, `Http`, `curl`, sockets ni la clave de la aplicación. Los mensajes
  de las excepciones no incluyen material de claves ni el contenido de los archivos.

**Test de aceptación (escribirlo primero, tal cual)** —
`tests/Generador/Modulos/Requerimientos/Exportacion/VerificadorDeExportadoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Exportacion\ClavesPublicas;
use Hefesto\Modulos\Requerimientos\Exportacion\ExportacionRechazada;
use Hefesto\Modulos\Requerimientos\Exportacion\VerificadorDeExportado;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Tests\Generador\Modulos\Requerimientos\Arranque;

const F2V_KID = 'exp-2026-11';
const F2V_JSON = JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR;

/**
 * Arma los dos documentos de un exportado válido. `$ajuste` cambia los arreglos ANTES de firmar.
 *
 * @return array{0: string, 1: string}
 */
function f2vDocumentos(string $par, ?callable $ajuste = null, string $kid = F2V_KID): array
{
    $sellado = [
        'codigo' => 'REQ-2026-0012', 'tenant_id' => 'taller-perez', 'departamento' => 'Ventas', 'solicitante_id' => 7,
        'sistema_destino' => 'taller', 'canal_origen' => 'portal_web', 'descripcion_anonimizada' => 'Agenda de horas del taller',
        'especificacion_json' => ['titulo' => 'Agenda', 'prioridad' => 1.0, 'modulos' => ['login-mfa']],
        'borrador_tsp' => 'model Hora { id: int32; }', 'es_emergencia' => false,
        'clarificaciones' => [['eje_tecnico' => 'rbac', 'pregunta' => '¿Quién agenda?', 'respuesta' => 'Recepción', 'tipo' => 'texto']],
    ];
    $hash = ProbanzaRequerimientoService::huella($sellado);
    $requerimiento = [
        'formato' => 'hefesto.requerimiento-exportado/v1', 'codigo' => 'REQ-2026-0012', 'tenant' => 'taller-perez',
        'cliente' => 'taller-perez', 'estado' => 'aprobado_solicitante', 'version' => '1.0',
        'hash_integridad_sha256' => $hash, 'aprobado_en' => '2026-11-29T10:00:00+00:00', 'sellado' => $sellado,
    ];
    $comprobante = [
        'formato' => 'hefesto.requerimiento-comprobante/v1', 'codigo' => 'REQ-2026-0012', 'tenant' => 'taller-perez',
        'cliente' => 'taller-perez', 'estado' => 'aprobado_solicitante', 'version_actual' => '1.0',
        'hash_integridad_sha256' => $hash, 'aprobado_en' => '2026-11-29T10:00:00+00:00', 'verificado' => true,
        'emitido_en' => '2026-11-29T10:00:00+00:00',
    ];
    if ($ajuste !== null) {
        [$requerimiento, $comprobante] = $ajuste($requerimiento, $comprobante);
    }
    $firma = base64_encode(sodium_crypto_sign_detached(
        ProbanzaRequerimientoService::canonico($comprobante),
        sodium_crypto_sign_secretkey($par),
    ));

    return [
        json_encode($requerimiento, F2V_JSON)."\n",
        json_encode(['comprobante' => $comprobante, 'alg' => 'Ed25519', 'kid' => $kid, 'firma' => $firma], F2V_JSON)."\n",
    ];
}

/**
 * @param  array<string, string>  $porKid  kid => clave pública cruda
 */
function f2vClaves(array $porKid): ClavesPublicas
{
    $claves = [];
    foreach ($porKid as $kid => $publica) {
        $claves[] = ['kid' => (string) $kid, 'alg' => 'Ed25519', 'clave_publica' => base64_encode($publica)];
    }

    return ClavesPublicas::desdeJson(json_encode(['formato' => 'hefesto.requerimientos-claves/v1', 'claves' => $claves], JSON_THROW_ON_ERROR));
}

function f2vMotivo(callable $fn): string
{
    try {
        $fn();
    } catch (ExportacionRechazada $e) {
        return $e->motivo;
    }

    return 'sin_rechazo';
}

/**
 * Reescribe un documento ya firmado (alteración posterior a la firma).
 */
function f2vAlterar(string $json, callable $cambio): string
{
    return json_encode($cambio(json_decode($json, true, 64, JSON_THROW_ON_ERROR)), F2V_JSON)."\n";
}

beforeEach(function () {
    Arranque::registrarAutoload();
    $this->par = sodium_crypto_sign_seed_keypair(str_repeat("\x07", 32));
    $this->publica = sodium_crypto_sign_publickey($this->par);
    $this->otroPar = sodium_crypto_sign_seed_keypair(str_repeat("\x09", 32));
    $this->claves = f2vClaves([F2V_KID => $this->publica]);
});

it('acepta un exportado íntegro y devuelve lo que F3 copia a mvp.json', function () {
    [$req, $comp] = f2vDocumentos($this->par);
    $hash = json_decode($req, true, 64, JSON_THROW_ON_ERROR)['hash_integridad_sha256'];

    expect(VerificadorDeExportado::verificar($req, $comp, $this->claves))
        ->toBe(['codigo' => 'REQ-2026-0012', 'sha256' => $hash, 'kid' => F2V_KID])
        ->and($hash)->toMatch('/^[0-9a-f]{64}$/');
});

it('rechaza la especificación alterada después de sellar: huella_no_calza', function (callable $cambio) {
    [$req, $comp] = f2vDocumentos($this->par);
    $req = f2vAlterar($req, $cambio);

    expect(f2vMotivo(fn () => VerificadorDeExportado::verificar($req, $comp, $this->claves)))->toBe('huella_no_calza');
})->with([
    'borrador_tsp cambiado' => [fn (array $r) => array_replace_recursive($r, ['sellado' => ['borrador_tsp' => 'model Otra {}']])],
    'módulo agregado' => [function (array $r) {
        $r['sellado']['especificacion_json']['modulos'][] = 'pagos';

        return $r;
    }],
    '1.0 vuelto 1' => [function (array $r) {
        $r['sellado']['especificacion_json']['prioridad'] = 1;

        return $r;
    }],
    'clarificación cambiada' => [function (array $r) {
        $r['sellado']['clarificaciones'][0]['respuesta'] = 'Cualquiera';

        return $r;
    }],
]);

it('rechaza la firma que no calza: firma_invalida', function (callable $preparar) {
    [$req, $comp, $claves] = $preparar($this);

    expect(f2vMotivo(fn () => VerificadorDeExportado::verificar($req, $comp, $claves)))->toBe('firma_invalida');
})->with([
    'comprobante alterado tras firmar' => [function ($t) {
        [$req, $comp] = f2vDocumentos($t->par);
        $comp = f2vAlterar($comp, function (array $c) {
            $c['comprobante']['estado'] = 'desplegado_auditado';

            return $c;
        });

        return [$req, $comp, $t->claves];
    }],
    'huella recalculada en ambos archivos sin la clave' => [function ($t) {
        [$req, $comp] = f2vDocumentos($t->par);
        $nueva = '';
        $req = f2vAlterar($req, function (array $r) use (&$nueva) {
            $r['sellado']['borrador_tsp'] = 'model Colada {}';
            $nueva = ProbanzaRequerimientoService::huella($r['sellado']);
            $r['hash_integridad_sha256'] = $nueva;

            return $r;
        });
        $comp = f2vAlterar($comp, function (array $c) use (&$nueva) {
            $c['comprobante']['hash_integridad_sha256'] = $nueva;

            return $c;
        });

        return [$req, $comp, $t->claves];
    }],
    'firmado con otra clave bajo el mismo kid' => [function ($t) {
        [$req, $comp] = f2vDocumentos($t->otroPar);

        return [$req, $comp, $t->claves];
    }],
    'firma que no es base64' => [function ($t) {
        [$req, $comp] = f2vDocumentos($t->par);

        return [$req, f2vAlterar($comp, fn (array $c) => [...$c, 'firma' => '%%% no base64 %%%']), $t->claves];
    }],
    'firma de largo incorrecto' => [function ($t) {
        [$req, $comp] = f2vDocumentos($t->par);

        return [$req, f2vAlterar($comp, fn (array $c) => [...$c, 'firma' => base64_encode('corta')]), $t->claves];
    }],
    'firma vacía' => [function ($t) {
        [$req, $comp] = f2vDocumentos($t->par);

        return [$req, f2vAlterar($comp, fn (array $c) => [...$c, 'firma' => '']), $t->claves];
    }],
]);

it('rechaza un kid que no está publicado: kid_desconocido', function () {
    [$req, $comp] = f2vDocumentos($this->par);

    expect(f2vMotivo(fn () => VerificadorDeExportado::verificar($req, $comp, f2vClaves(['otro-kid' => $this->publica]))))->toBe('kid_desconocido')
        ->and(f2vMotivo(fn () => VerificadorDeExportado::verificar($req, $comp, f2vClaves([]))))->toBe('kid_desconocido');

    [$req2, $comp2] = f2vDocumentos($this->par, null, 'kid-nuevo');
    expect(f2vMotivo(fn () => VerificadorDeExportado::verificar($req2, $comp2, $this->claves)))->toBe('kid_desconocido');
});

it('rechaza un comprobante bien firmado que no corresponde al requerimiento', function (callable $ajuste) {
    [$req, $comp] = f2vDocumentos($this->par, $ajuste);

    expect(f2vMotivo(fn () => VerificadorDeExportado::verificar($req, $comp, $this->claves)))->toBe('comprobante_no_corresponde');
})->with([
    'otro código' => [fn (array $r, array $c) => [$r, [...$c, 'codigo' => 'REQ-2026-0099']]],
    'otra huella' => [fn (array $r, array $c) => [$r, [...$c, 'hash_integridad_sha256' => str_repeat('a', 64)]]],
    'otra versión' => [fn (array $r, array $c) => [$r, [...$c, 'version_actual' => '1.1']]],
    'otro tenant en el comprobante' => [fn (array $r, array $c) => [$r, [...$c, 'tenant' => 'otro']]],
    'tenant que no es el sellado' => [fn (array $r, array $c) => [[...$r, 'tenant' => 'otro'], [...$c, 'tenant' => 'otro']]],
    'código que no es el sellado' => [fn (array $r, array $c) => [[...$r, 'codigo' => 'REQ-2026-0099'], [...$c, 'codigo' => 'REQ-2026-0099']]],
    'otro cliente' => [fn (array $r, array $c) => [$r, [...$c, 'cliente' => 'otro']]],
    'estado no exportable' => [fn (array $r, array $c) => [[...$r, 'estado' => 'borrador'], [...$c, 'estado' => 'borrador']]],
    'emergencia sin regularizar' => [fn (array $r, array $c) => [[...$r, 'estado' => 'emergencia_fast_track'], [...$c, 'estado' => 'emergencia_fast_track']]],
    'sin verificar' => [fn (array $r, array $c) => [$r, [...$c, 'verificado' => false]]],
]);

it('rechaza documentos con otra forma: formato_invalido', function (callable $preparar) {
    [$req, $comp] = $preparar(f2vDocumentos($this->par));

    expect(f2vMotivo(fn () => VerificadorDeExportado::verificar($req, $comp, $this->claves)))->toBe('formato_invalido');
})->with([
    'requerimiento que no es JSON' => [fn (array $d) => ['{roto', $d[1]]],
    'comprobante que no es JSON' => [fn (array $d) => [$d[0], '']],
    'requerimiento lista' => [fn (array $d) => ['[1,2]', $d[1]]],
    'sin sellado' => [fn (array $d) => [f2vAlterar($d[0], fn (array $r) => array_diff_key($r, ['sellado' => 1])), $d[1]]],
    'sellado lista' => [fn (array $d) => [f2vAlterar($d[0], fn (array $r) => [...$r, 'sellado' => ['a', 'b']]), $d[1]]],
    'formato de requerimiento ajeno' => [fn (array $d) => [f2vAlterar($d[0], fn (array $r) => [...$r, 'formato' => 'otro/v1']), $d[1]]],
    'huella que no es hex' => [fn (array $d) => [f2vAlterar($d[0], fn (array $r) => [...$r, 'hash_integridad_sha256' => 'XYZ']), $d[1]]],
    'código con traversal' => [fn (array $d) => [f2vAlterar($d[0], fn (array $r) => [...$r, 'codigo' => '../REQ-2026-0012']), $d[1]]],
    'algoritmo simétrico' => [fn (array $d) => [$d[0], f2vAlterar($d[1], fn (array $c) => [...$c, 'alg' => 'HS256'])]],
    'sin algoritmo' => [fn (array $d) => [$d[0], f2vAlterar($d[1], fn (array $c) => array_diff_key($c, ['alg' => 1]))]],
    'kid con barra' => [fn (array $d) => [$d[0], f2vAlterar($d[1], fn (array $c) => [...$c, 'kid' => '../kid'])]],
    'sin firma' => [fn (array $d) => [$d[0], f2vAlterar($d[1], fn (array $c) => array_diff_key($c, ['firma' => 1]))]],
    'comprobante sin cuerpo' => [fn (array $d) => [$d[0], f2vAlterar($d[1], fn (array $c) => [...$c, 'comprobante' => 'texto'])]],
    'formato de comprobante ajeno' => [fn (array $d) => [$d[0], f2vAlterar($d[1], function (array $c) {
        $c['comprobante']['formato'] = 'otro/v1';

        return $c;
    })]],
]);

it('las claves públicas fallan cerradas ante un archivo dudoso', function () {
    $dir = sys_get_temp_dir().'/f2v-'.bin2hex(random_bytes(6));
    mkdir($dir, 0700);
    $buena = ['kid' => F2V_KID, 'alg' => 'Ed25519', 'clave_publica' => base64_encode($this->publica)];
    $escribir = function (string $nombre, mixed $contenido) use ($dir): string {
        file_put_contents($dir.'/'.$nombre, is_string($contenido) ? $contenido : json_encode($contenido, JSON_THROW_ON_ERROR));

        return $dir.'/'.$nombre;
    };
    $doc = fn (array $claves, string $formato = 'hefesto.requerimientos-claves/v1'): array => ['formato' => $formato, 'claves' => $claves];
    try {
        $valido = json_encode($doc([$buena]), JSON_THROW_ON_ERROR);
        $malas = [
            'no existe' => $dir.'/no-existe.json',
            'directorio' => $dir,
            'json roto' => $escribir('roto.json', '{'),
            'otro formato' => $escribir('formato.json', $doc([$buena], 'otro/v1')),
            'claves no es lista' => $escribir('mapa.json', ['formato' => 'hefesto.requerimientos-claves/v1', 'claves' => ['a' => $buena]]),
            'clave de 31 bytes' => $escribir('corta.json', $doc([[...$buena, 'clave_publica' => base64_encode(str_repeat('a', 31))]])),
            'clave no base64' => $escribir('nob64.json', $doc([[...$buena, 'clave_publica' => '%%%']])),
            'algoritmo ajeno' => $escribir('alg.json', $doc([[...$buena, 'alg' => 'RS256']])),
            'kid inválido' => $escribir('kid.json', $doc([[...$buena, 'kid' => "exp\n1"]])),
            'kid repetido' => $escribir('dup.json', $doc([$buena, $buena])),
            'demasiado grande' => $escribir('grande.json', $doc([[...$buena, 'nota' => str_repeat('x', 70000)]])),
            'wrapper data con contenido válido' => 'data://text/plain;base64,'.base64_encode($valido),
            'wrapper http' => 'http://169.254.169.254/claves.json',
            'wrapper file' => 'file://'.$escribir('ok.json', $valido),
        ];
        foreach ($malas as $caso => $ruta) {
            expect(f2vMotivo(fn () => ClavesPublicas::desdeArchivo($ruta)))->toBe('claves_publicas_ilegibles', $caso);
        }

        $ok = ClavesPublicas::desdeArchivo($dir.'/ok.json');
        expect($ok->kids())->toBe([F2V_KID])
            ->and($ok->clave(F2V_KID))->toBe($this->publica)
            ->and($ok->clave('otro'))->toBeNull();

        $vacio = ClavesPublicas::desdeArchivo($escribir('vacio.json', $doc([])));
        expect($vacio->kids())->toBe([])->and($vacio->clave(F2V_KID))->toBeNull();
    } finally {
        array_map('unlink', glob($dir.'/*') ?: []);
        rmdir($dir);
    }
});

it('el archivo de claves del módulo es válido y nace vacío', function () {
    $ruta = base_path(Arranque::RUTA_MODULO.'/config/requerimientos-claves.json');

    expect(is_file($ruta))->toBeTrue()
        ->and(ClavesPublicas::desdeArchivo($ruta)->kids())->toBe([]);
});

it('el verificador no usa red, configuración ni la clave de la aplicación', function () {
    $base = base_path(Arranque::RUTA_MODULO.'/src/Exportacion');
    foreach (['ExportacionRechazada.php', 'ClavesPublicas.php', 'VerificadorDeExportado.php'] as $archivo) {
        $codigo = (string) file_get_contents($base.'/'.$archivo);
        foreach (['Http', 'curl', 'fsockopen', 'stream_socket', 'http://', 'https://', 'app.key', 'config(', 'env('] as $vetado) {
            expect($codigo)->not->toContain($vetado, $archivo.' contiene '.$vetado);
        }
    }
});
```

**Verificación** (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`)
- Rojo antes del código:
  `bash $S/verificar.sh f2-req-exportar 1 --rojo 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion/VerificadorDeExportadoTest.php'`
  → falla (clases inexistentes).
- Verde: el mismo comando sin `--rojo` → `Tests: … passed`, 0 fallos, salida 0.
- `bash $S/verificar.sh f2-req-exportar 1 '~/bin/carga-segura f2-exp-stan -- vendor/bin/phpstan analyse -c .superpowers/minimax/f2-req-exportar/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos'`
  → `[OK] No errors`.

**Criterios de aceptación**
- El test pasa completo sin modificarlo.
- Orden de motivos exactamente el descrito (forma → kid → firma → huella → correspondencia).
- Sin `config()`, `env()`, red ni `app.key` en `src/Exportacion/{ExportacionRechazada,ClavesPublicas,VerificadorDeExportado}.php`.
- Commit local: `git commit --only -m "feat(requerimientos): verificador del exportado y claves públicas Ed25519" -- <rutas de la tarea>`.

## Tarea 2 — Comando `requerimientos:exportar` (estados, sello, huella, firma y kid)

**Archivos**
- Crear `presets/modulos/requerimientos/src/Consola/ExportarRequerimiento.php` (comando).
- Crear en `presets/modulos/requerimientos/src/Exportacion/` las clases internas que hagan falta (nombres libres;
  sugeridos: `FirmaDeExportacion` —lee la semilla y el kid de la configuración y firma— y `ExportadorDeRequerimiento`
  —arma los dos documentos—).
- Modificar `presets/modulos/requerimientos/config/requerimientos.php`: agregar el bloque `exportacion` del diagnóstico.
- Modificar `presets/modulos/requerimientos/src/RequerimientosServiceProvider.php:70`: sumar el comando a
  `$this->commands([...])`. Nada más en ese archivo.
- Crear `tests/Generador/Modulos/Requerimientos/Exportacion/EscenarioExportacion.php` (soporte, abajo, completo).
- Crear `tests/Generador/Modulos/Requerimientos/Exportacion/ExportarRequerimientoTest.php` (abajo, completo).

**Contrato del comando**
- Firma: `requerimientos:exportar {codigo : Código REQ-AAAA-NNNN} {--salida= : Directorio de destino (ruta absoluta)} {--tenant= : Tenant dueño del requerimiento, obligatorio si el código se repite}`.
- Sale con 0 e imprime `Exportado <codigo> en <dir> (kid <kid>)`; ante cualquier rechazo sale con 1 e imprime
  `Exportación rechazada [<motivo>]: <texto corto>`. Nunca imprime la semilla, la firma, el contenido exportado ni la
  traza de una excepción.
- Sigue el **orden de comprobaciones** del diagnóstico. En esta tarea la validación de la ruta (paso 2) se limita a:
  `--salida` ausente o vacía → `salida_invalida`. El endurecimiento de la ruta y la escritura atómica son la Tarea 3;
  acá basta crear el directorio si no existe (`mkdir`, modo `0700`) y escribir los dos archivos con modo `0600`.
- Búsqueda: `Requerimiento::query()->withoutGlobalScopes()->where('codigo', $codigo)`, más
  `->where('tenant_id', $tenant)` si viene `--tenant`. 0 filas → `no_encontrado`; más de una → `tenant_ambiguo`.
  El comando **no** usa `ResolutorDeTenant` (la consola no tiene tenant).
- `sellado` sale de `snapshot_json` de la última `RequerimientoVersion` (`withoutGlobalScope('tenant')`,
  `orderByDesc('id')`), y solo tras `ProbanzaRequerimientoService::verificar($r) === true`.
- Semilla: `base64_decode($clave, true)` debe dar exactamente `SODIUM_CRYPTO_SIGN_SEEDBYTES` (32) bytes; kid con
  `~^[A-Za-z0-9._-]{1,40}\z~`. Si no, `sin_clave`. Parámetros de clave con `#[SensitiveParameter]`.
- Claves públicas: ruta de `config('requerimientos.exportacion.claves_publicas')` si es cadena no vacía; si no,
  `dirname(__DIR__, 2).'/config/requerimientos-claves.json'` (el archivo del módulo).
- Antes de escribir, los bytes exactos de los dos archivos pasan por `VerificadorDeExportado::verificar()`; si lanza,
  se informa su motivo y **no se crea nada** (ni el directorio).
- Sin red: ninguna clase nueva usa `Http`, `curl` ni sockets, y el comando no acepta URL, host ni puerto.
- No se exporta `descripcion_original`, ni nombre o correo del solicitante, ni trazas de GitHub, ni valores de
  configuración.

**Soporte de tests (crear tal cual)** — `tests/Generador/Modulos/Requerimientos/Exportacion/EscenarioExportacion.php`:

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos\Exportacion;

use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

/**
 * Escenario de los tests de exportación: un requerimiento sellado y aprobado, un par Ed25519 fijo,
 * su clave pública publicada en un archivo temporal y un directorio de trabajo propio del test.
 */
final class EscenarioExportacion
{
    public const KID = 'exp-2026-11';

    public const ARCHIVOS = ['requerimiento.comprobante.json', 'requerimiento.json'];

    public const DESCRIPCION_ORIGINAL = 'Bloquear 8 puestos de Juan Pérez por conteo';

    public static function preparar(object $test): void
    {
        ArranquePortal::preparar($test);
        Carbon::setTestNow('2026-11-29 10:00:00');
        Http::preventStrayRequests();
        Http::fake();

        $test->u = ArranquePortal::solicitante();
        $test->r = self::sellado($test, 'aprobado_solicitante');

        $test->semilla = str_repeat("\x07", 32);
        $test->publica = sodium_crypto_sign_publickey(sodium_crypto_sign_seed_keypair($test->semilla));
        $base = sys_get_temp_dir().'/f2-exportar-'.bin2hex(random_bytes(6));
        mkdir($base, 0700);
        $test->base = (string) realpath($base);
        $test->claves = $test->base.'/claves.json';
        self::publicar($test->claves, [self::KID => $test->publica]);
        $test->salida = $test->base.'/salida';

        config()->set('requerimientos.exportacion.clave_privada', base64_encode($test->semilla));
        config()->set('requerimientos.exportacion.kid', self::KID);
        config()->set('requerimientos.exportacion.claves_publicas', $test->claves);

        // La consola no tiene tenant: el comando no puede depender del resolutor.
        $test->tenant = null;
    }

    public static function cerrar(object $test): void
    {
        Carbon::setTestNow();
        if (isset($test->base) && is_string($test->base)) {
            self::borrar($test->base);
        }
    }

    /**
     * Crea un requerimiento del tenant indicado, lo sella y lo deja en `$estado`.
     *
     * @param  array<string, mixed>  $extra
     */
    public static function sellado(object $test, string $estado, string $tenant = 'muni-a', array $extra = []): Requerimiento
    {
        $anterior = $test->tenant ?? null;
        $test->tenant = $tenant;
        try {
            $r = ArranquePortal::requerimientoDe($test->u, array_merge([
                'descripcion_original' => self::DESCRIPCION_ORIGINAL,
                'descripcion_anonimizada' => 'Bloquear puestos por conteo',
                'especificacion_json' => ['titulo' => 'Bloqueo de puestos', 'prioridad' => 1.0, 'modulos' => ['login-mfa', 'arcop']],
                'borrador_tsp' => 'model Puesto { id: int32; }',
            ], $extra));
            RequerimientoClarificacion::query()->create([
                'requerimiento_id' => $r->id, 'eje_tecnico' => 'rbac', 'pregunta' => '¿Quién bloquea?', 'tipo' => 'texto',
                'opciones_json' => [], 'bloqueante' => true, 'respuesta' => 'La jefatura de Rentas',
            ]);
            app(ProbanzaRequerimientoService::class)->sellar($r, $test->u->id);
            DB::table('req_requerimientos')->where('id', $r->id)->update(['estado' => $estado]);

            return Requerimiento::query()->withoutGlobalScopes()->findOrFail($r->id);
        } finally {
            $test->tenant = $anterior;
        }
    }

    /**
     * @param  array<string, string>  $porKid  kid => clave pública cruda
     */
    public static function publicar(string $ruta, array $porKid): void
    {
        $claves = [];
        foreach ($porKid as $kid => $publica) {
            $claves[] = ['kid' => (string) $kid, 'alg' => 'Ed25519', 'clave_publica' => base64_encode($publica)];
        }
        file_put_contents($ruta, json_encode(['formato' => 'hefesto.requerimientos-claves/v1', 'claves' => $claves], JSON_THROW_ON_ERROR));
    }

    /**
     * @param  array<string, mixed>  $extra
     * @return array{0: int, 1: string}
     */
    public static function exportar(string $codigo, ?string $salida, array $extra = []): array
    {
        $parametros = array_merge(['codigo' => $codigo], $salida === null ? [] : ['--salida' => $salida], $extra);
        $salidaCmd = Artisan::call('requerimientos:exportar', $parametros);

        return [$salidaCmd, Artisan::output()];
    }

    /**
     * @return list<string>
     */
    public static function listar(string $dir): array
    {
        if (! is_dir($dir) || is_link($dir)) {
            return [];
        }
        $entradas = array_values(array_diff(scandir($dir) ?: [], ['.', '..']));
        sort($entradas);

        return $entradas;
    }

    /**
     * @return array<string, mixed>
     */
    public static function leer(string $ruta): array
    {
        return json_decode((string) file_get_contents($ruta), true, 64, JSON_THROW_ON_ERROR);
    }

    public static function borrar(string $ruta): void
    {
        if (is_link($ruta) || is_file($ruta)) {
            unlink($ruta);

            return;
        }
        if (! is_dir($ruta)) {
            return;
        }
        chmod($ruta, 0700);
        foreach (array_diff(scandir($ruta) ?: [], ['.', '..']) as $entrada) {
            self::borrar($ruta.'/'.$entrada);
        }
        rmdir($ruta);
    }
}
```

**Test de aceptación (escribirlo primero, tal cual)** —
`tests/Generador/Modulos/Requerimientos/Exportacion/ExportarRequerimientoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Exportacion\ClavesPublicas;
use Hefesto\Modulos\Requerimientos\Exportacion\VerificadorDeExportado;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Exportacion\EscenarioExportacion as E;
use Tests\Generador\Modulos\Requerimientos\Portal\ArranquePortal;

beforeEach(fn () => E::preparar($this));
afterEach(fn () => E::cerrar($this));

it('exporta la especificación sellada y su comprobante firmado', function () {
    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(0)
        ->and($texto)->toContain('Exportado '.$this->r->codigo)->toContain('(kid '.E::KID.')')
        ->and(E::listar($this->salida))->toBe(E::ARCHIVOS);

    $req = E::leer($this->salida.'/requerimiento.json');
    $comp = E::leer($this->salida.'/requerimiento.comprobante.json');
    $hash = $this->r->hash_integridad_sha256;
    $aprobado = $this->r->aprobado_en->toIso8601String();

    expect(array_keys($req))->toBe(['formato', 'codigo', 'tenant', 'cliente', 'estado', 'version', 'hash_integridad_sha256', 'aprobado_en', 'sellado'])
        ->and($req['formato'])->toBe('hefesto.requerimiento-exportado/v1')
        ->and($req['codigo'])->toBe($this->r->codigo)
        ->and($req['tenant'])->toBe('muni-a')
        ->and($req['cliente'])->toBe('muni-a')
        ->and($req['estado'])->toBe('aprobado_solicitante')
        ->and($req['version'])->toBe('1.0')
        ->and($req['hash_integridad_sha256'])->toBe($hash)
        ->and($req['aprobado_en'])->toBe($aprobado);

    $clavesSelladas = [...ProbanzaRequerimientoService::CAMPOS_SELLADOS, 'clarificaciones'];
    sort($clavesSelladas);
    $clavesExportadas = array_keys($req['sellado']);
    sort($clavesExportadas);
    expect($clavesExportadas)->toBe($clavesSelladas)
        ->and(ProbanzaRequerimientoService::huella($req['sellado']))->toBe($hash)
        ->and($req['sellado']['especificacion_json']['prioridad'])->toBe(1.0)
        ->and($req['sellado']['borrador_tsp'])->toBe('model Puesto { id: int32; }')
        ->and($req['sellado']['clarificaciones'])->toBe([
            ['eje_tecnico' => 'rbac', 'pregunta' => '¿Quién bloquea?', 'respuesta' => 'La jefatura de Rentas', 'tipo' => 'texto'],
        ]);

    expect(array_keys($comp))->toBe(['comprobante', 'alg', 'kid', 'firma'])
        ->and($comp['alg'])->toBe('Ed25519')
        ->and($comp['kid'])->toBe(E::KID)
        ->and($comp['comprobante'])->toBe([
            'formato' => 'hefesto.requerimiento-comprobante/v1',
            'codigo' => $this->r->codigo,
            'tenant' => 'muni-a',
            'cliente' => 'muni-a',
            'estado' => 'aprobado_solicitante',
            'version_actual' => '1.0',
            'hash_integridad_sha256' => $hash,
            'aprobado_en' => $aprobado,
            'verificado' => true,
            'emitido_en' => now()->toIso8601String(),
        ]);
    $firma = base64_decode($comp['firma'], true);
    expect($firma)->toBeString()
        ->and(strlen((string) $firma))->toBe(64)
        ->and(sodium_crypto_sign_verify_detached((string) $firma, ProbanzaRequerimientoService::canonico($comp['comprobante']), $this->publica))->toBeTrue();

    $verificado = VerificadorDeExportado::verificar(
        (string) file_get_contents($this->salida.'/requerimiento.json'),
        (string) file_get_contents($this->salida.'/requerimiento.comprobante.json'),
        ClavesPublicas::desdeArchivo($this->claves),
    );
    expect($verificado)->toBe(['codigo' => $this->r->codigo, 'sha256' => $hash, 'kid' => E::KID]);

    Http::assertNothingSent();
});

it('escribe JSON legible, con 1.0 conservado, permisos 0600 y sin datos de más', function () {
    expect(E::exportar($this->r->codigo, $this->salida)[0])->toBe(0);

    $crudoReq = (string) file_get_contents($this->salida.'/requerimiento.json');
    $crudoComp = (string) file_get_contents($this->salida.'/requerimiento.comprobante.json');

    expect($crudoReq)->toContain('"prioridad": 1.0')->toContain('¿Quién bloquea?')->toEndWith("}\n")
        ->and($crudoComp)->toEndWith("}\n")
        ->and(fileperms($this->salida.'/requerimiento.json') & 0777)->toBe(0600)
        ->and(fileperms($this->salida.'/requerimiento.comprobante.json') & 0777)->toBe(0600)
        ->and(fileperms($this->salida) & 0777)->toBe(0700);

    $vetados = array_filter([
        'descripcion_original', 'Juan Pérez', (string) $this->u->email, (string) $this->u->name,
        base64_encode($this->semilla), str_repeat('k', 40), (string) config('app.key'), 'github', 'http://', 'https://',
    ], fn (string $v): bool => $v !== '');
    expect(count($vetados))->toBeGreaterThanOrEqual(9);
    foreach ([$crudoReq, $crudoComp] as $crudo) {
        foreach ($vetados as $vetado) {
            expect($crudo)->not->toContain($vetado);
        }
    }
});

it('exporta los tres estados aprobados y ninguno más', function (string $estado, int $esperado, ?string $motivo) {
    DB::table('req_requerimientos')->where('id', $this->r->id)->update(['estado' => $estado]);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe($esperado);
    if ($motivo === null) {
        expect(E::listar($this->salida))->toBe(E::ARCHIVOS)
            ->and(E::leer($this->salida.'/requerimiento.json')['estado'])->toBe($estado)
            ->and(E::leer($this->salida.'/requerimiento.comprobante.json')['comprobante']['estado'])->toBe($estado);
    } else {
        expect($texto)->toContain('['.$motivo.']')
            ->and(file_exists($this->salida))->toBeFalse();
    }
})->with([
    'aprobado_solicitante' => ['aprobado_solicitante', 0, null],
    'en_construccion' => ['en_construccion', 0, null],
    'desplegado_auditado' => ['desplegado_auditado', 0, null],
    'borrador' => ['borrador', 1, 'no_exportable'],
    'en_clarificacion' => ['en_clarificacion', 1, 'no_exportable'],
    'emergencia_fast_track' => ['emergencia_fast_track', 1, 'no_exportable'],
    'regularizacion_vencida' => ['regularizacion_vencida', 1, 'no_exportable'],
]);

it('no exporta un requerimiento sin sellar aunque su estado diga aprobado', function () {
    $this->tenant = 'muni-a';
    $sinSello = ArranquePortal::requerimientoDe($this->u, ['descripcion_anonimizada' => 'Sin sello']);
    $this->tenant = null;
    DB::table('req_requerimientos')->where('id', $sinSello->id)->update(['estado' => 'aprobado_solicitante']);

    [$codigoSalida, $texto] = E::exportar($sinSello->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[no_sellado]')
        ->and(file_exists($this->salida))->toBeFalse();
});

it('no exporta si la huella ya no calza con lo sellado', function (callable $alterar) {
    $alterar($this->r->id);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[huella_no_calza]')
        ->and(file_exists($this->salida))->toBeFalse();
})->with([
    'borrador_tsp cambiado en la base' => [fn (int $id) => DB::table('req_requerimientos')->where('id', $id)->update(['borrador_tsp' => 'model Colado {}'])],
    'especificación cambiada en la base' => [fn (int $id) => DB::table('req_requerimientos')->where('id', $id)->update(['especificacion_json' => '{"titulo":"Otra"}'])],
    'huella del requerimiento cambiada' => [fn (int $id) => DB::table('req_requerimientos')->where('id', $id)->update(['hash_integridad_sha256' => str_repeat('0', 64)])],
    'huella de la versión cambiada' => [fn (int $id) => DB::table('req_versiones')->where('requerimiento_id', $id)->update(['sha256' => str_repeat('0', 64)])],
    'snapshot de la versión cambiado' => [fn (int $id) => DB::table('req_versiones')->where('requerimiento_id', $id)->update(['snapshot_json' => '{"codigo":"REQ-2026-0001"}'])],
    'clarificación cambiada en la base' => [fn (int $id) => DB::table('req_clarificaciones')->where('requerimiento_id', $id)->update(['respuesta' => 'Cualquiera'])],
]);

it('no exporta si la firma no verifica contra la clave pública publicada', function () {
    $otra = sodium_crypto_sign_publickey(sodium_crypto_sign_seed_keypair(str_repeat("\x09", 32)));
    E::publicar($this->claves, [E::KID => $otra]);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[firma_invalida]')
        ->and(file_exists($this->salida))->toBeFalse();
});

it('no exporta con un kid que no está publicado', function (callable $publicar) {
    $publicar($this);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[kid_desconocido]')
        ->and(file_exists($this->salida))->toBeFalse();
})->with([
    'publicada bajo otro kid' => [fn ($t) => E::publicar($t->claves, ['otro-kid' => $t->publica])],
    'sin claves publicadas' => [fn ($t) => E::publicar($t->claves, [])],
    'archivo del módulo, que nace vacío' => [fn ($t) => config()->set('requerimientos.exportacion.claves_publicas', null)],
]);

it('no exporta si el archivo de claves públicas no se puede leer', function (callable $ruta) {
    config()->set('requerimientos.exportacion.claves_publicas', $ruta($this));

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[claves_publicas_ilegibles]')
        ->and(file_exists($this->salida))->toBeFalse();
    Http::assertNothingSent();
})->with([
    'no existe' => [fn ($t) => $t->base.'/no-existe.json'],
    'url http' => [fn ($t) => 'http://169.254.169.254/claves.json'],
    'wrapper file' => [fn ($t) => 'file://'.$t->claves],
]);

it('sin semilla o kid válidos no firma ni escribe', function (mixed $clave, mixed $kid) {
    config()->set('requerimientos.exportacion.clave_privada', $clave);
    config()->set('requerimientos.exportacion.kid', $kid);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[sin_clave]')
        ->and(file_exists($this->salida))->toBeFalse();
    if (is_string($clave) && $clave !== '') {
        expect($texto)->not->toContain($clave);
    }
})->with([
    'sin semilla' => [null, E::KID],
    'semilla vacía' => ['', E::KID],
    'semilla de 31 bytes' => [base64_encode(str_repeat('a', 31)), E::KID],
    'semilla de 64 bytes' => [base64_encode(str_repeat('a', 64)), E::KID],
    'semilla que no es base64' => ['%%% no es base64 %%%', E::KID],
    'sin kid' => [base64_encode(str_repeat("\x07", 32)), null],
    'kid con salto de línea' => [base64_encode(str_repeat("\x07", 32)), "exp\n1"],
    'kid de 41 caracteres' => [base64_encode(str_repeat("\x07", 32)), str_repeat('k', 41)],
]);

it('no usa la clave HMAC del comprobante del portal', function () {
    config()->set('requerimientos.comprobante.clave', null);
    config()->set('requerimientos.comprobante.kid', null);

    expect(E::exportar($this->r->codigo, $this->salida)[0])->toBe(0);
});

it('rechaza códigos mal formados o inexistentes', function (string $codigo, string $motivo) {
    [$codigoSalida, $texto] = E::exportar($codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('['.$motivo.']')
        ->and(file_exists($this->salida))->toBeFalse();
})->with([
    'corto' => ['REQ-1', 'codigo_invalido'],
    'con salto de línea' => ["REQ-2026-0001\n", 'codigo_invalido'],
    'con traversal' => ['../REQ-2026-0001', 'codigo_invalido'],
    'con comodín SQL' => ['REQ-2026-%%%%', 'codigo_invalido'],
    'minúsculas' => ['req-2026-0001', 'codigo_invalido'],
    'no existe' => ['REQ-2099-9999', 'no_encontrado'],
]);

it('exige --salida', function () {
    [$codigoSalida, $texto] = E::exportar($this->r->codigo, null);

    expect($codigoSalida)->toBe(1)->and($texto)->toContain('[salida_invalida]');

    [$codigoVacio, $textoVacio] = E::exportar($this->r->codigo, '');
    expect($codigoVacio)->toBe(1)->and($textoVacio)->toContain('[salida_invalida]');
});

it('resuelve el tenant por opción y nunca mezcla tenants', function () {
    $gemelo = E::sellado($this, 'aprobado_solicitante', 'muni-b', [
        'codigo' => $this->r->codigo, 'borrador_tsp' => 'model DelOtroTenant {}',
    ]);
    expect($gemelo->codigo)->toBe($this->r->codigo)->and($gemelo->tenant_id)->toBe('muni-b');

    [$ambiguo, $texto] = E::exportar($this->r->codigo, $this->salida);
    expect($ambiguo)->toBe(1)
        ->and($texto)->toContain('[tenant_ambiguo]')
        ->and(file_exists($this->salida))->toBeFalse();

    [$ajeno, $textoAjeno] = E::exportar($this->r->codigo, $this->salida, ['--tenant' => 'muni-z']);
    expect($ajeno)->toBe(1)
        ->and($textoAjeno)->toContain('[no_encontrado]')
        ->and(file_exists($this->salida))->toBeFalse();

    expect(E::exportar($this->r->codigo, $this->salida, ['--tenant' => 'muni-b'])[0])->toBe(0);
    $req = E::leer($this->salida.'/requerimiento.json');
    expect($req['tenant'])->toBe('muni-b')
        ->and($req['sellado']['tenant_id'])->toBe('muni-b')
        ->and($req['sellado']['borrador_tsp'])->toBe('model DelOtroTenant {}')
        ->and($req['hash_integridad_sha256'])->toBe($gemelo->hash_integridad_sha256);
});

it('el comando está registrado y su código no abre red ni lee la clave de la aplicación', function () {
    expect(array_keys(Artisan::all()))->toContain('requerimientos:exportar');

    $base = base_path(Arranque::RUTA_MODULO.'/src');
    $archivos = [...(glob($base.'/Exportacion/*.php') ?: []), $base.'/Consola/ExportarRequerimiento.php'];
    expect(count($archivos))->toBeGreaterThanOrEqual(4);
    foreach ($archivos as $archivo) {
        $codigo = (string) file_get_contents($archivo);
        foreach (['Http::', 'curl_', 'fsockopen', 'stream_socket', 'http://', 'https://', 'app.key', 'ResolutorDeTenant', 'descripcion_original'] as $vetado) {
            expect($codigo)->not->toContain($vetado, basename($archivo).' contiene '.$vetado);
        }
    }
    $comando = (string) file_get_contents($base.'/Consola/ExportarRequerimiento.php');
    expect($comando)->not->toContain('--url')->not->toContain('--host');
});
```

**Verificación**
- Rojo: `bash $S/verificar.sh f2-req-exportar 2 --rojo 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion/ExportarRequerimientoTest.php'`
  → falla (comando inexistente).
- Verde: `bash $S/verificar.sh f2-req-exportar 2 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion'`
  → 0 fallos (incluye el test de la Tarea 1).
- `bash $S/verificar.sh f2-req-exportar 2 '~/bin/carga-segura f2-exp-stan -- vendor/bin/phpstan analyse -c .superpowers/minimax/f2-req-exportar/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos'`
  → `[OK] No errors`.

**Criterios de aceptación**
- Los dos archivos de test pasan sin modificarlos; `EscenarioExportacion.php` queda tal cual.
- Precedencia de motivos igual a la del diagnóstico; ningún rechazo deja el directorio de salida creado.
- `ComprobanteFirmaTest.php` y el resto de la suite siguen verdes: no se toca `FirmaDeComprobante`,
  `ComprobanteController`, `routes/` ni el OpenAPI.
- Commit local: `git commit --only -m "feat(requerimientos): comando requerimientos:exportar con huella y firma verificadas" -- <rutas de la tarea>`.

## Tarea 3 — Ruta de salida segura y escritura atómica

**Archivos**
- Crear `presets/modulos/requerimientos/src/Exportacion/SalidaSegura.php` (nombre sugerido) y usarlo desde el comando.
- Modificar `presets/modulos/requerimientos/src/Consola/ExportarRequerimiento.php` (solo para delegar la validación y
  la escritura).
- Crear `tests/Generador/Modulos/Requerimientos/Exportacion/ExportarSalidaSeguraTest.php` (abajo, completo).

**Reglas de la ruta** (paso 2 del orden; todas antes de consultar la base y sin crear nada):
1. Cadena no vacía, sin byte NUL, que empieza con `/` (ruta absoluta; nada relativo al directorio actual), sin `://`.
   La comprobación del NUL va **antes** de cualquier función de sistema de archivos (PHP lanza `ValueError` con NUL).
2. Ningún segmento es `..` ni `.` (se separa por `/`; los `/` repetidos y el `/` final se normalizan).
3. El directorio padre existe, es directorio y **no pasa por enlaces simbólicos**: `realpath($padre) === $padre`
   normalizado.
4. `--salida` no es un enlace simbólico (`is_link`). Si existe, tiene que ser un directorio.
5. Dentro de `--salida`, si existe `requerimiento.json` o `requerimiento.comprobante.json` —como archivo, directorio
   **o enlace, aunque esté roto** (`file_exists($p) || is_link($p)`)— → `salida_ocupada`. No hay `--force`: nunca se
   sobrescribe.
   Todo lo demás de las reglas 1-4 → `salida_invalida`.
6. Un directorio existente con otros archivos (p. ej. `notas.txt`) es válido; no se tocan.

**Escritura atómica** (paso 10):
- Si `--salida` no existe se crea con `mkdir($salida, 0700)` **no recursivo**.
- Los dos archivos se escriben completos en un directorio de preparación dentro de `--salida`
  (`.requerimiento-exportando-<16 hex aleatorios>`, modo `0700`), abiertos con `fopen($ruta, 'xb')` (creación
  exclusiva: no sigue enlaces ni pisa nada), `chmod 0600`, `fflush` y cierre comprobando cada retorno.
- Se publican con `link($preparado, $final)` (falla si el destino existe; **prohibido** `rename()`, `copy()` o
  `file_put_contents()` sobre la ruta final): primero `requerimiento.json` y al final
  `requerimiento.comprobante.json`, que es la marca de exportación completa.
- Ante cualquier fallo: se borra lo que este comando alcanzó a publicar, se borra el directorio de preparación, se
  borra `--salida` solo si lo creó este comando, y se informa `escritura_fallida` (o `salida_ocupada` si el `link`
  falló porque el destino apareció). El directorio de preparación se borra siempre (`finally`).
- Resultado observable: tras un rechazo no queda **ningún** archivo nuevo; tras un éxito quedan exactamente los dos
  archivos (más lo que ya había).

**Test de aceptación (escribirlo primero, tal cual)** —
`tests/Generador/Modulos/Requerimientos/Exportacion/ExportarSalidaSeguraTest.php`:

```php
<?php

declare(strict_types=1);

use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Exportacion\EscenarioExportacion as E;

beforeEach(fn () => E::preparar($this));
afterEach(fn () => E::cerrar($this));

it('rechaza rutas relativas, con traversal o con caracteres de control', function (callable $ruta) {
    $salida = $ruta($this);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[salida_invalida]')
        ->and(E::listar($this->base))->toBe(['claves.json']);
})->with([
    'relativa' => [fn ($t) => 'f2-salida-relativa'],
    'relativa con punto' => [fn ($t) => './f2-salida-relativa'],
    'traversal en medio' => [fn ($t) => $t->base.'/a/../salida'],
    'traversal al final' => [fn ($t) => $t->base.'/salida/..'],
    'traversal hacia fuera' => [fn ($t) => $t->base.'/../f2-fuera-'.basename($t->base)],
    'segmento punto' => [fn ($t) => $t->base.'/./salida'],
    'byte nulo' => [fn ($t) => $t->base."/sal\0ida"],
    'esquema file' => [fn ($t) => 'file://'.$t->base.'/salida'],
    'esquema php' => [fn ($t) => 'php://temp'],
    'padre inexistente' => [fn ($t) => $t->base.'/no/existe'],
]);

it('una ruta relativa no escribe en el directorio actual', function () {
    E::exportar($this->r->codigo, 'f2-salida-relativa');

    expect(file_exists(getcwd().'/f2-salida-relativa'))->toBeFalse()
        ->and(file_exists(base_path('f2-salida-relativa')))->toBeFalse()
        ->and(file_exists(dirname($this->base).'/f2-fuera-'.basename($this->base)))->toBeFalse();
});

it('rechaza enlaces simbólicos en la salida o en su ruta', function () {
    $real = $this->base.'/real';
    mkdir($real, 0700);
    symlink($real, $this->base.'/enlace');

    [$directo, $texto] = E::exportar($this->r->codigo, $this->base.'/enlace');
    expect($directo)->toBe(1)->and($texto)->toContain('[salida_invalida]');

    [$porPadre, $textoPadre] = E::exportar($this->r->codigo, $this->base.'/enlace/sub');
    expect($porPadre)->toBe(1)->and($textoPadre)->toContain('[salida_invalida]');

    symlink($this->base.'/todavia-no-existe', $this->base.'/roto');
    [$roto, $textoRoto] = E::exportar($this->r->codigo, $this->base.'/roto');
    expect($roto)->toBe(1)->and($textoRoto)->toContain('[salida_invalida]');

    expect(E::listar($real))->toBe([])
        ->and(file_exists($this->base.'/todavia-no-existe'))->toBeFalse();
});

it('rechaza una salida que es un archivo', function () {
    file_put_contents($this->salida, 'soy un archivo');

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[salida_invalida]')
        ->and(file_get_contents($this->salida))->toBe('soy un archivo');
});

it('nunca sobrescribe un archivo existente', function (string $existente, string $otro) {
    mkdir($this->salida, 0700);
    file_put_contents($this->salida.'/'.$existente, 'previo');

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[salida_ocupada]')
        ->and(file_get_contents($this->salida.'/'.$existente))->toBe('previo')
        ->and(file_exists($this->salida.'/'.$otro))->toBeFalse()
        ->and(E::listar($this->salida))->toBe([$existente]);
})->with([
    'ya está la especificación' => ['requerimiento.json', 'requerimiento.comprobante.json'],
    'ya está el comprobante' => ['requerimiento.comprobante.json', 'requerimiento.json'],
]);

it('no sigue un enlace puesto con el nombre de un archivo de salida', function (string $nombre) {
    mkdir($this->salida, 0700);
    symlink($this->base.'/fuera.json', $this->salida.'/'.$nombre);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[salida_ocupada]')
        ->and(file_exists($this->base.'/fuera.json'))->toBeFalse()
        ->and(is_link($this->salida.'/'.$nombre))->toBeTrue()
        ->and(E::listar($this->salida))->toBe([$nombre]);
})->with(['requerimiento.json', 'requerimiento.comprobante.json']);

it('exportar dos veces al mismo directorio deja intacta la primera exportación', function () {
    expect(E::exportar($this->r->codigo, $this->salida)[0])->toBe(0);
    $antes = [
        hash_file('sha256', $this->salida.'/requerimiento.json'),
        hash_file('sha256', $this->salida.'/requerimiento.comprobante.json'),
    ];

    [$segunda, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($segunda)->toBe(1)
        ->and($texto)->toContain('[salida_ocupada]')
        ->and([
            hash_file('sha256', $this->salida.'/requerimiento.json'),
            hash_file('sha256', $this->salida.'/requerimiento.comprobante.json'),
        ])->toBe($antes)
        ->and(E::listar($this->salida))->toBe(E::ARCHIVOS);
});

it('acepta un directorio existente y no toca lo que ya había', function () {
    mkdir($this->salida, 0700);
    file_put_contents($this->salida.'/notas.txt', 'del operador');

    expect(E::exportar($this->r->codigo, $this->salida.'/')[0])->toBe(0)
        ->and(E::listar($this->salida))->toBe(['notas.txt', 'requerimiento.comprobante.json', 'requerimiento.json'])
        ->and(file_get_contents($this->salida.'/notas.txt'))->toBe('del operador');
});

it('crea el directorio con 0700, los archivos con 0600 y no deja restos de preparación', function () {
    expect(E::exportar($this->r->codigo, $this->salida)[0])->toBe(0)
        ->and(E::listar($this->salida))->toBe(E::ARCHIVOS)
        ->and(fileperms($this->salida) & 0777)->toBe(0700)
        ->and(fileperms($this->salida.'/requerimiento.json') & 0777)->toBe(0600)
        ->and(fileperms($this->salida.'/requerimiento.comprobante.json') & 0777)->toBe(0600)
        ->and(E::listar($this->base))->toBe(['claves.json', 'salida']);
});

it('si no puede escribir, no deja nada a medias', function () {
    mkdir($this->salida, 0700);
    chmod($this->salida, 0500);

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);
    chmod($this->salida, 0700);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toMatch('/\[(escritura_fallida|salida_invalida)\]/')
        ->and(E::listar($this->salida))->toBe([]);
})->skip(fn () => function_exists('posix_geteuid') && posix_geteuid() === 0, 'root ignora los permisos del directorio');

it('un rechazo posterior a validar la ruta tampoco crea el directorio', function () {
    config()->set('requerimientos.exportacion.kid', 'kid-sin-publicar');

    [$codigoSalida, $texto] = E::exportar($this->r->codigo, $this->salida);

    expect($codigoSalida)->toBe(1)
        ->and($texto)->toContain('[kid_desconocido]')
        ->and(file_exists($this->salida))->toBeFalse()
        ->and(E::listar($this->base))->toBe(['claves.json']);
});

it('la ruta se valida antes de consultar la base y de firmar', function () {
    config()->set('requerimientos.exportacion.clave_privada', null);

    [$codigoSalida, $texto] = E::exportar('REQ-2099-9999', 'relativa');

    expect($codigoSalida)->toBe(1)->and($texto)->toContain('[salida_invalida]');
});

it('la escritura final es exclusiva: sin rename, copy ni file_put_contents', function () {
    $base = base_path(Arranque::RUTA_MODULO.'/src');
    $codigo = '';
    foreach ([...(glob($base.'/Exportacion/*.php') ?: []), $base.'/Consola/ExportarRequerimiento.php'] as $archivo) {
        $codigo .= (string) file_get_contents($archivo);
    }

    expect(preg_match('/(?<![A-Za-z_])link\(/', $codigo))->toBe(1)
        ->and($codigo)->toContain("'xb'")
        ->not->toContain('rename(')
        ->not->toContain('copy(')
        ->not->toContain('file_put_contents(')
        ->not->toContain('File::put')
        ->not->toContain('Storage::');
});
```

**Verificación**
- Rojo: `bash $S/verificar.sh f2-req-exportar 3 --rojo 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion/ExportarSalidaSeguraTest.php'`
  → falla (rutas inseguras aceptadas o archivos sobrescritos).
- Verde: `bash $S/verificar.sh f2-req-exportar 3 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion'`
  → 0 fallos (los tres archivos de test).
- `bash $S/verificar.sh f2-req-exportar 3 '~/bin/carga-segura f2-exp-stan -- vendor/bin/phpstan analyse -c .superpowers/minimax/f2-req-exportar/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos'`
  → `[OK] No errors`.

**Criterios de aceptación**
- El test pasa sin modificarlo y los de las Tareas 1 y 2 siguen verdes.
- Ninguna función de sistema de archivos recibe la ruta antes de las reglas 1 y 2.
- Tras cualquier rechazo, el árbol bajo el directorio del test queda igual que antes de correr el comando.
- Commit local: `git commit --only -m "feat(requerimientos): salida segura y escritura atómica de la exportación" -- <rutas de la tarea>`.

## Tarea 4 — Documentación y cierre

**Archivos**
- Modificar `presets/modulos/requerimientos/README.md`: sección nueva `## Exportación para la fábrica de MVP`, antes de
  `## Pendiente`. Sin tocar las demás secciones.
- Crear `tests/Generador/Modulos/Requerimientos/Exportacion/ExportarDocumentacionTest.php` (abajo, completo).

**Contenido obligatorio de la sección** (redacción libre, en español, sin secretos ni claves reales de ejemplo):
- el comando y sus tres parámetros; los dos archivos que escribe y que son la única entrada de `scaffold mvp`;
- los estados exportables y que las emergencias sin regularizar no se exportan;
- las tres variables (`REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA`, `REQUERIMIENTOS_EXPORTACION_KID`,
  `REQUERIMIENTOS_EXPORTACION_CLAVES_PUBLICAS`) y que la semilla va solo en `.env`;
- cómo generar el par sin dejar la semilla en el historial del shell, y cómo publicar la clave pública por PR en
  `config/requerimientos-claves.json`; rotación: publicar la clave nueva, cambiar semilla y kid, **conservar** las
  claves públicas anteriores (verifican lo ya exportado);
- que es Ed25519 y distinta de la clave HMAC del comprobante del portal; que falla cerrado (`kid_desconocido`,
  `firma_invalida`, `huella_no_calza`) y no escribe nada;
- la regla de verificación (`sha256` de la forma canónica de `sellado`; firma sobre la forma canónica de
  `comprobante`) y la tabla de motivos de rechazo;
- qué datos viajan: sin `descripcion_original`, sin nombre ni correo; `solicitante_id` es un identificador interno que
  forma parte del sello (Ley 21.719: minimización); el comando no hace peticiones de red;
- reglas de `--salida` (absoluta, sin `..`, sin enlaces, nunca sobrescribe).

**Test de aceptación (escribirlo primero, tal cual)** —
`tests/Generador/Modulos/Requerimientos/Exportacion/ExportarDocumentacionTest.php`:

```php
<?php

declare(strict_types=1);

use Tests\Generador\Modulos\Requerimientos\Arranque;

it('el README documenta la exportación, sus claves y su fallo cerrado', function () {
    $readme = (string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/README.md'));

    foreach ([
        '## Exportación para la fábrica de MVP',
        'requerimientos:exportar',
        '--salida',
        '--tenant',
        'requerimiento.json',
        'requerimiento.comprobante.json',
        'REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA',
        'REQUERIMIENTOS_EXPORTACION_KID',
        'REQUERIMIENTOS_EXPORTACION_CLAVES_PUBLICAS',
        'config/requerimientos-claves.json',
        'Ed25519',
        'aprobado_solicitante',
        'en_construccion',
        'desplegado_auditado',
        'kid_desconocido',
        'firma_invalida',
        'huella_no_calza',
        'salida_ocupada',
        'salida_invalida',
        'solicitante_id',
        'descripcion_original',
        'Ley 21.719',
    ] as $texto) {
        expect($readme)->toContain($texto);
    }
    expect(mb_strtolower($readme))->toContain('falla cerrado')
        ->and(strpos($readme, '## Exportación para la fábrica de MVP'))->toBeLessThan(strpos($readme, '## Pendiente'));
});

it('la configuración declara la exportación solo por variables de entorno', function () {
    $config = (string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/config/requerimientos.php'));

    expect($config)->toContain("'exportacion' => [")
        ->toContain("env('REQUERIMIENTOS_EXPORTACION_CLAVE_PRIVADA')")
        ->toContain("env('REQUERIMIENTOS_EXPORTACION_KID')")
        ->toContain("env('REQUERIMIENTOS_EXPORTACION_CLAVES_PUBLICAS')")
        ->toContain("env('REQUERIMIENTOS_COMPROBANTE_KEY')");

    $cargada = require base_path(Arranque::RUTA_MODULO.'/config/requerimientos.php');
    expect(array_keys($cargada['exportacion']))->toBe(['clave_privada', 'kid', 'claves_publicas']);
});

it('el archivo de claves versionado no trae ninguna clave todavía', function () {
    $claves = json_decode((string) file_get_contents(base_path(Arranque::RUTA_MODULO.'/config/requerimientos-claves.json')), true, 8, JSON_THROW_ON_ERROR);

    expect($claves)->toBe(['formato' => 'hefesto.requerimientos-claves/v1', 'claves' => []]);
});
```

**Verificación** (todas con `verificar.sh`; las de cierre con la etiqueta `final`)
- Rojo: `bash $S/verificar.sh f2-req-exportar 4 --rojo 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion/ExportarDocumentacionTest.php'`.
- Verde: `bash $S/verificar.sh f2-req-exportar 4 'bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos/Exportacion'` → 0 fallos.
- `bash $S/verificar.sh f2-req-exportar final '~/bin/carga-segura f2-exp-suite -- bash .superpowers/minimax/f2-req-exportar/pest.sh tests/Generador/Modulos/Requerimientos'`
  → 0 fallos; los tests previos siguen en 242 pasan y 4 saltados, más los nuevos.
- `bash $S/verificar.sh f2-req-exportar final '~/bin/carga-segura f2-exp-stan -- vendor/bin/phpstan analyse -c .superpowers/minimax/f2-req-exportar/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos'`
  → `[OK] No errors`.
- `bash $S/verificar.sh f2-req-exportar final 'vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos'`
  → `passed` (si falla, correr `vendor/bin/pint` solo sobre los archivos de este plan y repetir).
- `bash $S/verificar.sh f2-req-exportar final 'red-team-fuzzer .'` → salida 0.
- `bash $S/verificar.sh f2-req-exportar final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- Al terminar: `bash .superpowers/minimax/f2-req-exportar/limpiar.sh`.

**Criterios de aceptación**
- El test de documentación pasa sin modificarlo; la suite completa del módulo, PHPStan nivel 8 y Pint en verde.
- `git status --short` limpio salvo lo ignorado; `git diff --name-only <commit del plan>..HEAD` (el commit `docs(f2): plan de requerimientos:exportar`) solo lista rutas de
  «Archivos permitidos».
- Commit local: `git commit --only -m "docs(requerimientos): exportación para la fábrica de MVP" -- <rutas de la tarea>`.

## Archivos permitidos

Solo estas rutas pueden aparecer en el diff del constructor:

- `presets/modulos/requerimientos/src/Exportacion/*.php` (nuevos)
- `presets/modulos/requerimientos/src/Consola/ExportarRequerimiento.php` (nuevo)
- `presets/modulos/requerimientos/src/RequerimientosServiceProvider.php` (solo la lista de comandos, línea 70)
- `presets/modulos/requerimientos/config/requerimientos.php` (solo el bloque `exportacion`)
- `presets/modulos/requerimientos/config/requerimientos-claves.json` (nuevo)
- `presets/modulos/requerimientos/README.md` (solo la sección nueva)
- `tests/Generador/Modulos/Requerimientos/Exportacion/VerificadorDeExportadoTest.php` (nuevo)
- `tests/Generador/Modulos/Requerimientos/Exportacion/EscenarioExportacion.php` (nuevo)
- `tests/Generador/Modulos/Requerimientos/Exportacion/ExportarRequerimientoTest.php` (nuevo)
- `tests/Generador/Modulos/Requerimientos/Exportacion/ExportarSalidaSeguraTest.php` (nuevo)
- `tests/Generador/Modulos/Requerimientos/Exportacion/ExportarDocumentacionTest.php` (nuevo)
- `.superpowers/minimax/f2-req-exportar/verificacion.txt`, `bloqueo.md` y `reporte.md` (evidencia del constructor)

Si un test del plan resulta imposible de cumplir tal como está escrito, **no se edita el test**: se escribe
`bloqueo.md` con el error literal y se sigue con las tareas independientes.

## Fuera de alcance

- `GET /api/requerimientos/v1/claves` (publicar las claves por HTTP, spec decisión 9): toca `routes/portal.php`, el
  OpenAPI y `ContratoOpenApiTest`; va en un carril propio. Acá las claves se publican solo por archivo versionado.
- `scaffold mvp`, `ComandoMvp`, `generador/`, `schemas/` y `config/requerimientos-claves.json` **del scaffold** (F3).
- La firma HMAC del comprobante del portal: `src/Comprobante/*`, `src/Consola/VerificarComprobante.php`,
  `src/Http/Portal/ComprobanteController.php` y `tests/.../Portal/ComprobanteFirmaTest.php` no se tocan.
- Migraciones, modelos, enums, máquina de estados, políticas, rutas, vistas, OpenAPI y `portal/`.
- Campo `cliente` propio, `padre_codigo`/`tipo` de observaciones (F6) y la clarificación de eje `modulos`.
- Generar o commitear claves reales, tocar `.env*`, `composer.json`/`composer.lock`, `phpstan.neon`, `phpunit.xml`.
- Opción `--force`/sobrescritura, exportación por lotes, salida a stdout, compresión o cifrado del exportado.
- Otros planes bajo `.superpowers/minimax/` y los scripts de este (`pest.sh`, `preparar.sh`, `limpiar.sh`,
  `phpstan-modulo.neon`, `plan.md`).
- Push, PR, merge y cualquier cosa de `entidad: muni`.

PLAN_LISTO
