# Plan dte-d0: spike de contrato con el sandbox de OpenFactura (descartable)

- **Repo y rama:** `hefesto-scaffold`, rama `spike/dte-d0` desde `origin/develop` (8eb0f18b). **Esta rama nunca se mergea**: es un spike.
- **Spec:** `docs/superpowers/specs/2026-12-04-dte-design.md` §6 (rama `feature/dte-spec`, 07ec788c) y R2 `2026-11-29-dte-intercambiable-design.md` §3. César autorizó el spike D0 el 4-dic (vía Brain y dev-8e).
- **Zona sensible:** credenciales de un proveedor tributario. Construye **Codex**, revisa **Opus** y confirma **Copilot**. Constructor y confirmador son ambos GPT, y el informe de cierre lo dirá.
- **Crítica del plan:** agy sin sesión, 4-dic. Copilot y DeepSeek tampoco están disponibles. Se registra una crítica de Codex y se sella con `ARQ_CRITICA_PLAN=0`. El veredicto literal va al final de este plan.

## Objetivo

Construir una herramienta descartable que corre **solo en GitHub Actions**, dentro del environment `dte-sandbox`. Llama al sandbox de OpenFactura (`https://dev-api.haulmer.com`), graba cada par petición/respuesta y **redacta** cada fixture antes de que salga del job. Si queda un secreto literal o un RUT sin redactar, el job falla y no publica nada.

La herramienta no la corre nadie en el Xeon ni en una máquina local con credenciales: los tests del redactor corren en local sin red y sin secretos.

## Diagnóstico

- Harness de verificación: `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. `red-team-fuzzer` y `universal-pattern-detector` están en el PATH del Xeon. `python3` trae `yaml`. PHP local 8.4.

- No existe `tools/dte-spike/` en develop. La herramienta parte de cero.
- Política de workflows (`tools/security/check-workflow-policy.sh`, que corre en `.github/workflows/supply-chain.yml:29`): exige `permissions:` en la raíz, acciones fijadas por SHA de 40 caracteres, nada de `pull_request_target` ni de instaladores `curl | sh`.
- SHA ya fijados en el repo:
  - `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (`supply-chain.yml`).
  - `actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2` (`supply-chain.yml:62`).
- `workflow_dispatch` solo dispara si el workflow existe en la rama por omisión (`main`), y este workflow no debe llegar a `main`. Por eso el disparador es `push` a `spike/dte-d0`. El environment con revisor requerido hace que cada run espere la aprobación de César.
- El runner `ubuntu-24.04` trae PHP 8.3 con `curl` y `json`. No hace falta `setup-php`.
- Lo que se sabe de la API está en la spec §3 y en R2 §3. Cabecera `apikey`. Emisión: `POST /v2/dte/document` con JSON en formato SII (`dte.Encabezado`, `dte.Detalle`) y una lista `response` de salidas (`XML`, `PDF`, `TIMBRE`, `FOLIO`). Ejemplo con cabecera `Idempotency-Key`. Límites de 3 req/s y 100 req/min; el 429 trae «Try again in X seconds». La ruta de estado y descarga está sin confirmar: solo hay una forma vista en un SDK de 2021, `GET /v2/dte/document/{rut}/{tipo}/{folio}/{valor}`.

## Fuera de alcance

- Código de producto: nada en `presets/`, `packages/`, `app/` ni `tests/` del repo.
- Bsale.
- `git push`, crear el environment o cargar secretos. Lo hace el arquitecto después de comprobar que el environment existe con su revisor, y César carga los valores.
- Cambiar otros workflows o la política.
- Usar Docker. No hay `## Docker permitido`.
- Subir `CARGA_MAX_*` o rodear `~/bin/carga-segura`.
- Editar este plan, `verificacion.txt` (solo se anexa) o la skill del arquitecto.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Reglas para el constructor

- El valor de una credencial nunca se imprime, nunca se escribe en un archivo y nunca entra a un mensaje de excepción. El script la lee de `getenv()` y la usa solo en la cabecera `apikey` de curl.
- Prohibidos `var_dump`, `print_r` y `curl_setopt(CURLOPT_VERBOSE, true)` en la herramienta.
- El host es una constante de clase, `const HOST = 'https://dev-api.haulmer.com';`. Ningún `getenv`, `$argv` ni archivo cambia el host. Sin redirecciones (`CURLOPT_FOLLOWLOCATION` en `false`), con TLS verificado, y timeouts de 5 s para conectar y 30 s en total.
- `peticion.ruta` también pasa por `texto()`: la ruta de estado lleva el RUT emisor.
- Las respuestas que no son JSON, XML ni texto (por `Content-Type`, p. ej. `application/pdf`) **nunca** se guardan: solo `[BINARIO tipo=<content-type> sha256=<hex> bytes=<n>]`.
- Los datos de receptor que el spike envía son ficticios: RUT `66666666-6` (el genérico de «consumidor final» del SII), «Receptor de prueba», «Giro de prueba», «Dirección de prueba», «Santiago».

## Patrones de diseño (Refactoring Guru)

**No.** Es un script descartable de una sola pasada con una clase de funciones puras (`Redactor`), y un patrón sería ceremonia. El orden fijo de los casos es una lista de datos, no un Command: no hay deshacer, ni cola, ni historial (<https://refactoring.guru/design-patterns/command>, «Aplicabilidad»: cuando se quiere parametrizar, encolar o deshacer operaciones).

## Tarea 1: `Redactor` y sus tests

**Archivos:** `tools/dte-spike/Redactor.php` y `tools/dte-spike/tests/redactor_test.php`. Los tests son PHP plano, sin Composer ni Pest, porque la herramienta corre sin `vendor/`.

Contrato de `Redactor` (`declare(strict_types=1);`, sin namespace, `final class Redactor`):

- `__construct(array $secretos)`. Recibe una lista de strings. Ignora los vacíos. Lanza `InvalidArgumentException` si alguno no vacío mide menos de 8 caracteres: con uno tan corto se borraría texto legítimo. El mensaje del error no incluye el valor.
- `texto(string $s): string`. Aplica, en este orden:
  1. cada secreto literal → `[SECRETO]`;
  2. bloque `<CAF ...>…</CAF>` (multilínea, incluye `RSASK`/`RSAPK`) → `<CAF>[CAF]</CAF>`;
  3. `<TED ...>…</TED>` → `<TED>[TIMBRE]</TED>`;
  4. `<Signature ...>…</Signature>` → `<Signature>[FIRMA]</Signature>`;
  5. `<RSASK>…</RSASK>` → `<RSASK>[LLAVE]</RSASK>`, y cualquier bloque PEM `-----BEGIN …PRIVATE KEY-----` … `-----END …PRIVATE KEY-----` (multilínea) → `[LLAVE]`;
  6. RUT con o sin puntos (`/\b\d{1,2}(?:\.?\d{3}){2}-[\dkK]\b/`) → `[RUT]`.
- `cuerpoJson(string $json): string`.
  - Si el JSON no es válido, devuelve `texto($json)`.
  - Si es válido, lo recorre recursivamente:
    - clave `TIMBRE` con string → `"[TIMBRE]"`;
    - clave `PDF` con string → `"[PDF sha256=<hex del base64 decodificado> bytes=<largo decodificado>]"`;
    - clave `XML` con string base64 que decodifica a texto que empieza por `<` → reemplaza el valor por `texto(xml decodificado)`, ya legible;
    - **cualquier otra** hoja string de 40 caracteres o más que sea base64 válido (`base64_decode($v, true) !== false`) y decodifique a algo que empiece por `%PDF` → mismo resumen que `PDF`; si decodifica a algo que empieza por `<` → `texto(decodificado)`;
    - cualquier otra hoja string → `texto()`.
  - Devuelve el JSON con `JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES`.
- `cuerpo(string $cuerpo, ?string $contentType): string`. Si el tipo (sin parámetros, en minúsculas) es `application/json` o termina en `+json` → `cuerpoJson()`; si empieza por `text/` o es `application/xml` → `texto()`; si es nulo o cualquier otro → `"[BINARIO tipo=<tipo o desconocido> sha256=<hex> bytes=<n>]"`.
- `fixture(string $caso, string $fase, string $metodo, string $ruta, array $cabecerasPeticion, string $cuerpoPeticion, int $status, array $cabecerasRespuesta, string $cuerpoRespuesta, ?string $contentTypeRespuesta, int $duracionMs): string`. Arma el JSON de la fixture (forma de la Tarea 2, paso 4) aplicando `texto()` a `ruta`, `cabeceras()` a ambas cabeceras, `cuerpo(…, 'application/json')` al cuerpo de la petición y `cuerpo(…, $contentTypeRespuesta)` al de la respuesta. **`spike.php` escribe las fixtures solo a través de este método.**
- `cabeceras(array $h): array`. Recibe `nombre => valor` y devuelve solo `content-type`, `retry-after`, `x-ratelimit-limit`, `x-ratelimit-remaining`, `x-ratelimit-reset` e `idempotency-key`, en minúsculas y con el valor pasado por `texto()`. `apikey`, `authorization` y `access_token` no salen nunca, en ninguna variante de mayúsculas.
- `static buscarRemanentes(string $dir, array $secretos): ?string`. Recorre recursivamente los archivos de `$dir` y devuelve la ruta relativa del primero que contenga: un secreto literal no vacío; un RUT (regex del paso 6); una etiqueta sensible abierta que no siga con `[` (`/<(TED|CAF|Signature|RSASK|FRMT|FRMA|SignatureValue)\b[^>]*>(?!\[)/`); o `PRIVATE KEY`. También devuelve la ruta de cualquier enlace simbólico que encuentre. Si no encuentra ninguno, devuelve `null`. Nunca devuelve ni imprime el valor encontrado.

Test de aceptación completo (`tools/dte-spike/tests/redactor_test.php`). Se escribe tal cual. Primero se corre en rojo (sin `Redactor.php`) y después en verde:

```php
<?php
declare(strict_types=1);

require __DIR__ . '/../Redactor.php';

$fallos = 0;
function ok(bool $c, string $nombre): void {
    global $fallos;
    if ($c) { echo "ok   {$nombre}\n"; return; }
    $fallos++; echo "FALLO {$nombre}\n";
}

$secreto = 'clave-de-prueba-1234567890';
$secreto2 = 'otra-clave-fase-b-0987654321';
$r = new Redactor([$secreto, '', $secreto2]);
ok(! str_contains($r->texto("a {$secreto2} b"), $secreto2), 'redacta también el segundo secreto');

// 1. secreto literal
ok(! str_contains($r->texto("apikey={$secreto};"), $secreto), 'borra el secreto literal');
ok(str_contains($r->texto("x {$secreto} y"), '[SECRETO]'), 'pone [SECRETO]');

// 2. secretos cortos rechazados sin mostrar el valor
try { new Redactor(['corto']); ok(false, 'rechaza secreto corto'); }
catch (InvalidArgumentException $e) { ok(! str_contains($e->getMessage(), 'corto'), 'rechaza secreto corto sin mostrarlo'); }

// 3. RUT con y sin puntos
$t = $r->texto('RUTEmisor 76.123.456-7 y RUTRecep 12345678-K y 9876543-2');
ok(! preg_match('/\d{7,8}-[\dkK]|\d{1,2}\.\d{3}\.\d{3}-/', $t), 'redacta RUT con y sin puntos');
ok(substr_count($t, '[RUT]') === 3, 'tres RUT reemplazados');

// 4. bloques XML
$xml = "<DTE><TED version=\"1.0\"><DD><RE>76123456-7</RE></DD><FRMT algoritmo=\"SHA1withRSA\">QUJD</FRMT></TED>"
     . "<CAF version=\"1.0\"><DA><RSAPK><M>AAA</M></RSAPK></DA><FRMA>BBB</FRMA></CAF><RSASK>-----BEGIN RSA PRIVATE KEY-----\nZZZ\n-----END RSA PRIVATE KEY-----</RSASK>"
     . "<Signature xmlns=\"http://www.w3.org/2000/09/xmldsig#\"><SignatureValue>CCC</SignatureValue></Signature></DTE>";
$x = $r->texto($xml);
ok(str_contains($x, '<TED>[TIMBRE]</TED>') && ! str_contains($x, 'QUJD'), 'redacta el TED');
ok(str_contains($x, '<CAF>[CAF]</CAF>') && ! str_contains($x, 'AAA'), 'redacta el CAF');
ok(str_contains($x, '<Signature>[FIRMA]</Signature>') && ! str_contains($x, 'CCC'), 'redacta la firma');
ok(str_contains($x, '<RSASK>[LLAVE]</RSASK>') && ! str_contains($x, 'ZZZ') && ! str_contains($x, 'PRIVATE KEY') && ! str_contains($x, '-----'), 'redacta la llave privada entera');
$pem = $r->texto("a\n-----BEGIN PRIVATE KEY-----\nQQQ\n-----END PRIVATE KEY-----\nb");
ok($pem === "a\n[LLAVE]\nb", 'redacta un PEM suelto');

// 5. cuerpo JSON
$pdf = base64_encode('%PDF-1.4 contenido 76123456-7');
$json = json_encode([
    'FOLIO' => 123,
    'TIMBRE' => base64_encode('timbre'),
    'PDF' => $pdf,
    'XML' => base64_encode($xml),
    'anidado' => ['Receptor' => ['RUTRecep' => '12.345.678-5', 'apikey' => $secreto]],
]);
$j = $r->cuerpoJson($json);
$d = json_decode($j, true);
ok($d['FOLIO'] === 123, 'conserva el folio');
ok($d['TIMBRE'] === '[TIMBRE]', 'redacta TIMBRE');
ok(str_starts_with($d['PDF'], '[PDF sha256=' . hash('sha256', base64_decode($pdf))) && str_contains($d['PDF'], 'bytes=' . strlen(base64_decode($pdf)) . ']'), 'resume el PDF con su hash y largo');
ok(str_contains($d['XML'], '<TED>[TIMBRE]</TED>') && ! str_contains($d['XML'], 'QUJD'), 'decodifica y redacta el XML');
ok($d['anidado']['Receptor']['RUTRecep'] === '[RUT]', 'redacta RUT anidado');
ok(! str_contains($j, $secreto), 'no deja el secreto en el JSON');
ok($r->cuerpoJson('no es json 76.123.456-7') === 'no es json [RUT]', 'JSON inválido se trata como texto');
$otro = json_decode($r->cuerpoJson(json_encode(['documento' => base64_encode('%PDF-1.7 ' . str_repeat('x', 60)), 'adjunto' => base64_encode($xml)])), true);
ok(str_starts_with($otro['documento'], '[PDF sha256='), 'resume un PDF en base64 bajo cualquier clave');
ok(str_contains($otro['adjunto'], '<TED>[TIMBRE]</TED>') && ! str_contains($otro['adjunto'], 'QUJD'), 'redacta un XML en base64 bajo cualquier clave');

// 5c. fixture completa
$fx = json_decode($r->fixture('11-estado-json', 'fase-a', 'GET', '/v2/dte/document/76123456-7/33/10/json', ['apikey' => $secreto, 'Idempotency-Key' => 'k'], '', 200, ['Content-Type' => 'application/pdf', 'X-Otra' => '1'], '%PDF-1.4 76123456-7', 'application/pdf', 15), true);
ok($fx['peticion']['ruta'] === '/v2/dte/document/[RUT]/33/10/json', 'la ruta de la fixture queda redactada');
ok(! array_key_exists('apikey', $fx['peticion']['cabeceras']), 'la fixture no lleva la apikey');
ok(str_starts_with($fx['respuesta']['cuerpo'], '[BINARIO tipo=application/pdf '), 'el cuerpo binario de la fixture se resume');
ok($fx['caso'] === '11-estado-json' && $fx['fase'] === 'fase-a' && $fx['respuesta']['status'] === 200 && $fx['duracion_ms'] === 15, 'la fixture conserva sus metadatos');

// 5b. cuerpo por content-type
$bin = '%PDF-1.4 binario 76123456-7';
ok($r->cuerpo($bin, 'application/pdf') === '[BINARIO tipo=application/pdf sha256=' . hash('sha256', $bin) . ' bytes=' . strlen($bin) . ']', 'un PDF binario nunca se guarda');
ok(str_starts_with($r->cuerpo('x', null), '[BINARIO tipo=desconocido '), 'sin content-type se trata como binario');
ok($r->cuerpo('{"a":"76.123.456-7"}', 'application/json; charset=utf-8') === json_encode(['a' => '[RUT]'], JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES), 'JSON con parámetros va por cuerpoJson');
ok($r->cuerpo('<a>76123456-7</a>', 'application/xml') === '<a>[RUT]</a>', 'XML va por texto');

// 6. cabeceras
$h = $r->cabeceras(['apikey' => $secreto, 'authorization' => 'Bearer x', 'access_token' => 'y', 'ApiKey' => $secreto, 'APIKEY' => $secreto2, 'AUTHORIZATION' => 'Bearer x', 'Authorization' => 'Bearer x', 'Access_Token' => 'y', 'Content-Type' => 'application/json', 'Retry-After' => '40', 'X-Otra' => 'z', 'Idempotency-Key' => "k-{$secreto}"]);
$claves = array_keys($h); sort($claves);
ok($claves === ['content-type', 'idempotency-key', 'retry-after'], 'devuelve exactamente las permitidas, en minúsculas');
ok(($h['content-type'] ?? null) === 'application/json' && ($h['retry-after'] ?? null) === '40', 'conserva los valores permitidos');
ok(($h['idempotency-key'] ?? null) === 'k-[SECRETO]', 'redacta un secreto dentro de una cabecera permitida');
ok(! str_contains(json_encode($h), $secreto) && ! str_contains(json_encode($h), $secreto2), 'ninguna cabecera lleva un secreto');

// 7. buscarRemanentes
$dir = sys_get_temp_dir() . '/dte-spike-test-' . bin2hex(random_bytes(4));
mkdir($dir . '/sub', 0700, true);
file_put_contents($dir . '/limpio.json', '{"RUT":"[RUT]"}');
ok(Redactor::buscarRemanentes($dir, [$secreto]) === null, 'directorio limpio da null');
file_put_contents($dir . '/sub/sucio.json', "x {$secreto} x");
$hallado = Redactor::buscarRemanentes($dir, [$secreto]);
ok($hallado === 'sub/sucio.json', 'encuentra el secreto remanente por ruta relativa');
unlink($dir . '/sub/sucio.json');
file_put_contents($dir . '/rut.txt', 'quedó 11.111.111-1');
ok(Redactor::buscarRemanentes($dir, [$secreto]) === 'rut.txt', 'encuentra un RUT remanente');
unlink($dir . '/rut.txt');
foreach (['<TED version="1.0"><DD>', '<CAF version="1.0">', '<RSASK>abc', 'x PRIVATE KEY x', '<SignatureValue>abc', '<FRMT algoritmo="SHA1withRSA">abc', '<FRMA algoritmo="SHA1withRSA">abc'] as $i => $marca) {
    file_put_contents($dir . "/m{$i}.xml", $marca);
    ok(Redactor::buscarRemanentes($dir, [$secreto]) === "m{$i}.xml", "encuentra la marca sensible {$i}");
    unlink($dir . "/m{$i}.xml");
}
file_put_contents($dir . '/ok.xml', '<TED>[TIMBRE]</TED><CAF>[CAF]</CAF><RSASK>[LLAVE]</RSASK>');
ok(Redactor::buscarRemanentes($dir, [$secreto]) === null, 'las marcas ya redactadas no cuentan');
symlink('/etc/hostname', $dir . '/enlace');
ok(Redactor::buscarRemanentes($dir, [$secreto]) === 'enlace', 'un enlace simbólico cuenta como remanente');
unlink($dir . '/enlace');
array_map('unlink', glob($dir . '/*')); rmdir($dir . '/sub'); rmdir($dir);

echo $fallos === 0 ? "TODO OK\n" : "{$fallos} FALLO(S)\n";
exit($fallos === 0 ? 0 : 1);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh dte-d0 1 --rojo 'php tools/dte-spike/tests/redactor_test.php'`. Falla porque no existe `Redactor.php`.
- Verde: `bash $S/verificar.sh dte-d0 1 'php tools/dte-spike/tests/redactor_test.php'`. Sale 0 con `TODO OK`.

## Tarea 2: `spike.php`

**Archivo:** `tools/dte-spike/spike.php`. Uso: `php tools/dte-spike/spike.php <dir-salida>`.

Comportamiento:

1. Lee de `getenv()` cuatro variables:
   - `OPENFACTURA_DEV_APIKEY`;
   - `OPENFACTURA_DEV_EMISOR_JSON`, el bloque `Emisor` en formato SII como JSON;
   - `OPENFACTURA_RESELLER_SANDBOX_APIKEY`;
   - `OPENFACTURA_RESELLER_SANDBOX_EMISOR_JSON`.

   Si falta **cualquiera** de las dos de la fase A, imprime `Falta configurar la fase A en el environment dte-sandbox` y sale con 2. La fase B corre solo si sus dos variables están presentes; si falta una sola, sale con 2 con `Fase B incompleta en el environment dte-sandbox`; si faltan las dos, escribe en el resumen `fase B: omitida (sin credencial)`. Los mensajes nunca nombran ni muestran valores. **Todas** estas validaciones (directorio, fase A, completitud de fase B) ocurren antes de la primera petición de red.
   **Directorio de salida:** `<dir-salida>` debe ser una ruta relativa de un solo segmento (`/^[a-z0-9][a-z0-9-]*$/`, nunca `.`, `..` ni con `/`), que **no exista** antes de correr. El script la crea con `mkdir(..., 0700)` y solo borra esa carpeta, y solo si la creó él. Si no cumple, imprime `Directorio de salida inválido` y sale con 4 sin tocar nada. Este chequeo va **antes** que el de las variables.
2. Construye `new Redactor([todas las keys no vacías])`.
3. Por fase (`fase-a`, `fase-b`), ejecuta los casos en este orden, con 400 ms entre peticiones salvo en el caso de ráfaga:
   - `01-emitir-33`: factura afecta, una línea, neto 10000, IVA 1900, total 11900. `response: ["XML","PDF","TIMBRE","FOLIO"]`. Usa una `Idempotency-Key` UUID v4 nueva, que se guarda como K1.
   - `02-repetir-33-misma-clave`: el mismo cuerpo con K1.
   - `03-misma-clave-otro-total`: K1 con neto 20000, IVA 3800 y total 23800.
   - `04-emitir-34`: exenta, `MntExe` 5000.
   - `05-emitir-39`: boleta afecta sin receptor (o con el receptor genérico si la API lo exige; registrar cuál funcionó). Total 11900 con IVA incluido.
   - `06-emitir-41`: boleta exenta, `MntExe` 5000.
   - `07-emitir-61`: nota de crédito que anula el folio del caso 01: `Referencia` con `TpoDocRef` 33, `FolioRef` = folio del 01, `CodRef` 1 y `RazonRef` «Anulación spike». Si el 01 no devolvió folio, se omite y el resumen lo dice.
   - `08-validacion-4xx`: cuerpo sin `Encabezado`.
   - `09-key-invalida`: cabecera `apikey: spike-key-invalida-000000`, que no es secreta.
   - `10-rafaga`: 5 peticiones del cuerpo del caso 08 sin pausa. Se graba cada respuesta (`10a`…`10e`) para ver el 429.
   - `11-estado-*`: con el folio del 01, `GET /v2/dte/document/{RUTEmisor}/33/{folio}/{valor}` para `valor` en `status`, `json`, `pdf` y `xml`. Se graba cada respuesta, aunque sea 404: es un hallazgo.
4. Cada caso escribe `<dir>/<fase>/<caso>.json` con esta forma:

   ```json
   {"caso": "...", "fase": "...", "peticion": {"metodo": "...", "ruta": "<redactada con texto()>", "cabeceras": {...redactadas...}, "cuerpo": <redactado>}, "respuesta": {"status": 200, "cabeceras": {...redactadas...}, "cuerpo": <redactado>}, "duracion_ms": 123}
   ```

   - Los cuerpos pasan por `cuerpo($cuerpo, $contentType)`: el de la petición con `application/json` y el de la respuesta con el `Content-Type` que devolvió el servidor.
   - Las cabeceras pasan por `cabeceras()`.
   - Los errores de curl se graban como `"error_curl": <código numérico>`, sin el mensaje.
5. Al final escribe `<dir>/resumen.md` con una tabla de caso, status, duración y una nota corta. La nota no copia cuerpos.
6. Llama a `Redactor::buscarRemanentes($dir, $keys)`. Si encuentra algo, borra `$dir` completo, imprime `Redacción incompleta en <ruta relativa>; no se publica nada` y sale con 3.
7. Sale 0 si se completó la fase A, aunque haya respuestas 4xx o 5xx. **Esto es deliberado:** el spike explora, y esas respuestas son su resultado. Lo que se esperaba de cada caso (repetición = mismo folio, otro total con la misma clave = rechazo, 08 = 4xx, 09 = 401/403, ráfaga = 429) va en la nota del resumen como `esperado: … / observado: …`, y la comparación la hace el informe D0, no el exit code.
8. Las únicas salidas a stdout/stderr son mensajes fijos de este plan más `caso <nombre>: <status>`. No se imprime ningún cuerpo, cabecera, ruta ni excepción de curl.

Test de aceptación estático (`tools/dte-spike/tests/spike_test.php`), escrito tal cual. Se corre en rojo antes de `spike.php` y en verde después. Las llamadas reales no se prueban en local: no hay red ni secretos fuera del environment.

```php
<?php
declare(strict_types=1);

$fallos = 0;
function ok(bool $c, string $nombre): void {
    global $fallos;
    if ($c) { echo "ok   {$nombre}\n"; return; }
    $fallos++; echo "FALLO {$nombre}\n";
}

$spike = __DIR__ . '/../spike.php';
ok(is_file($spike), 'existe spike.php');
$src = is_file($spike) ? file_get_contents($spike) : '';
ok(str_contains($src, "const HOST = 'https://dev-api.haulmer.com';"), 'host constante');
ok(preg_match_all('/https?:\/\//', $src) === 1, 'ninguna otra URL en el script');
ok(substr_count($src, 'self::HOST') >= 1 || substr_count($src, 'static::HOST') >= 1, 'las rutas se construyen sobre la constante HOST');
ok(str_contains($src, '->fixture('), 'las fixtures se escriben con Redactor::fixture');
ok(! preg_match('/\$argv\[[2-9]\]|file_get_contents\(\s*\$argv/', $src), 'ningún argumento ni archivo aporta datos de conexión');
ok(! preg_match('/getenv\(\s*[\'"][A-Z_]*(URL|HOST)/', $src), 'ninguna variable define el host');
ok(! preg_match('/var_dump|print_r|var_export|CURLOPT_VERBOSE|curl_error|getMessage\(/', $src), 'sin volcados, curl verboso ni mensajes de excepción');
foreach (['CURLOPT_FOLLOWLOCATION\s*=>\s*false', 'CURLOPT_SSL_VERIFYPEER\s*=>\s*true', 'CURLOPT_SSL_VERIFYHOST\s*=>\s*2', 'CURLOPT_CONNECTTIMEOUT\s*=>\s*5\b', 'CURLOPT_TIMEOUT\s*=>\s*30\b', 'CURLOPT_PROTOCOLS\s*=>\s*CURLPROTO_HTTPS'] as $op) {
    ok(preg_match('/' . $op . '/', $src) === 1, "opción curl {$op}");
}

$php = PHP_BINARY;
$correr = function (array $env, string $dir) use ($php, $spike): int {
    $base = ['PATH' => getenv('PATH') ?: '/usr/bin:/bin'];
    $p = proc_open([$php, $spike, $dir], [1 => ['pipe', 'w'], 2 => ['pipe', 'w']], $pipes, sys_get_temp_dir(), $base + $env);
    $salida = stream_get_contents($pipes[1]) . stream_get_contents($pipes[2]);
    $code = proc_close($p);
    foreach ($env as $v) { ok(! str_contains($salida, $v), 'la salida no muestra valores del entorno'); }
    return $code;
};
$tmp = sys_get_temp_dir();
$a = ['OPENFACTURA_DEV_APIKEY' => 'clave-falsa-0000000000', 'OPENFACTURA_DEV_EMISOR_JSON' => '{"RUTEmisor":"[RUT]"}'];

// directorio de salida
foreach (['.', '..', '/tmp/x', 'a/b', ''] as $malo) {
    ok($correr($a, $malo) === 4, "rechaza el directorio '{$malo}' con 4");
}
$existente = 'dte-d0-existe-' . bin2hex(random_bytes(3));
mkdir($tmp . '/' . $existente); file_put_contents($tmp . '/' . $existente . '/no-borrar', 'x');
ok($correr($a, $existente) === 4 && is_file($tmp . '/' . $existente . '/no-borrar'), 'no reutiliza ni borra un directorio existente');
unlink($tmp . '/' . $existente . '/no-borrar'); rmdir($tmp . '/' . $existente);

// variables
$d = 'dte-d0-vars-' . bin2hex(random_bytes(3));
ok($correr([], $d) === 2, 'sin fase A sale 2');
ok($correr(['OPENFACTURA_DEV_APIKEY' => $a['OPENFACTURA_DEV_APIKEY']], $d . 'b') === 2, 'falta el emisor de la fase A: sale 2');
ok($correr(['OPENFACTURA_DEV_EMISOR_JSON' => $a['OPENFACTURA_DEV_EMISOR_JSON']], $d . 'c') === 2, 'falta la key de la fase A: sale 2');
ok($correr($a + ['OPENFACTURA_RESELLER_SANDBOX_APIKEY' => 'clave-falsa-1111111111'], $d . 'e') === 2, 'fase B incompleta: sale 2');
foreach (['', 'b', 'c', 'e'] as $suf) { if (is_dir($tmp . '/' . $d . $suf)) { rmdir($tmp . '/' . $d . $suf); } }

echo $fallos === 0 ? "TODO OK\n" : "{$fallos} FALLO(S)\n";
exit($fallos === 0 ? 0 : 1);
```

Nota: en los casos que salen con 2, el script ya creó el directorio vacío (el chequeo del directorio va primero). El test lo limpia. No se hace ninguna llamada de red: las validaciones salen antes.

**Verificación**, sin red ni secretos:

- Rojo: `bash $S/verificar.sh dte-d0 2 --rojo 'php tools/dte-spike/tests/spike_test.php'`
- Verde: `bash $S/verificar.sh dte-d0 2 'php -l tools/dte-spike/spike.php && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/redactor_test.php'`

## Tarea 3: workflow

**Archivo:** `.github/workflows/dte-spike-d0.yml`, exactamente con este contenido:

```yaml
name: DTE spike D0 (descartable)

# Solo en la rama del spike. Nunca llega a develop ni a main.
on:
  push:
    branches: [spike/dte-d0]

permissions:
  contents: read

concurrency:
  group: dte-spike-d0
  cancel-in-progress: false

jobs:
  spike:
    name: Spike OpenFactura sandbox
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    environment: dte-sandbox
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - name: Tests del redactor y del spike
        run: php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php
      - name: Spike
        env:
          OPENFACTURA_DEV_APIKEY: ${{ secrets.OPENFACTURA_DEV_APIKEY }}
          OPENFACTURA_DEV_EMISOR_JSON: ${{ secrets.OPENFACTURA_DEV_EMISOR_JSON }}
          OPENFACTURA_RESELLER_SANDBOX_APIKEY: ${{ secrets.OPENFACTURA_RESELLER_SANDBOX_APIKEY }}
          OPENFACTURA_RESELLER_SANDBOX_EMISOR_JSON: ${{ secrets.OPENFACTURA_RESELLER_SANDBOX_EMISOR_JSON }}
        run: php tools/dte-spike/spike.php out
      - name: Publicar fixtures redactadas
        if: success()
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: dte-d0-fixtures
          path: out/
          retention-days: 7
          if-no-files-found: error
```

**Verificación:**

- `bash $S/verificar.sh dte-d0 3 'tools/security/check-workflow-policy.sh'`
- `bash $S/verificar.sh dte-d0 3 'python3 -c "import yaml,sys; d=yaml.safe_load(open(\".github/workflows/dte-spike-d0.yml\")); j=d[\"jobs\"][\"spike\"]; assert j[\"environment\"]==\"dte-sandbox\"; assert d[True][\"push\"][\"branches\"]==[\"spike/dte-d0\"]; print(\"ok\")"'`

## Verificación final

- `bash $S/verificar.sh dte-d0 final 'php tools/dte-spike/tests/redactor_test.php && php tools/dte-spike/tests/spike_test.php && tools/security/check-workflow-policy.sh'`
- `bash $S/verificar.sh dte-d0 final '{ git diff --name-only --no-renames 8eb0f18b..HEAD; git status --porcelain --untracked-files=all --no-renames | cut -c4-; git diff --name-only --no-renames 8eb0f18b; } | sort -u | grep -v -E "^(tools/dte-spike/|\.github/workflows/dte-spike-d0\.yml$|\.superpowers/)" | wc -l | grep -qx 0'`. Ningún archivo fuera del alcance, commiteado o no.
- `bash $S/verificar.sh dte-d0 final 'red-team-fuzzer . --base 8eb0f18b; universal-pattern-detector --with-semgrep . --base 8eb0f18b'`

## Después de aprobar (lo hace el arquitecto, no el constructor)

1. `gh api repos/Hefesto-spa/hefesto-scaffold/environments/dte-sandbox` debe mostrar a César como revisor requerido, la rama `spike/dte-d0` como única permitida y «prevent self-review» desactivado solo si César es quien empuja. Si el environment no existe, **no se hace push**: GitHub lo crearía sin protección.
2. Riesgo aceptado y mitigado: cualquiera con push al repo podría cambiar `spike.php` o el workflow en esa rama y un run aprobado correría ese código con las credenciales. Mitigaciones: (a) solo el arquitecto empuja a `spike/dte-d0`, y en el mismo mensaje en que pide a César aprobar el run le pasa el SHA exacto del commit aprobado por la revisión; César aprueba solo si el run muestra ese SHA; (b) las keys de la fase A son públicas de desarrollo con CAF simulado; la de la fase B es de sandbox; (c) los `*_EMISOR_JSON` van como **secrets**, no `vars`, para que queden enmascarados en el log.
3. Push de `spike/dte-d0`. El run queda esperando la aprobación de César.
4. Con el artefacto descargado: revisar a mano que no queden secretos, llevar las fixtures a `feature/dte-spec` en `tests/Generador/Modulos/Dte/fixtures/openfactura/` y escribir el informe D0.

PLAN_LISTO


## Crítica de Codex (ronda 1, 4-dic): veredicto literal

agy sin sesión, 4-dic. Copilot y DeepSeek no disponibles: crítica registrada de Codex y sellado con `ARQ_CRITICA_PLAN=0`.

1. **Verificaciones no ejecutables** (`plan.md:167-168, 211-212, 266-273`): `$S` no está definido y el repo no contiene `verificar.sh`; sin contexto externo se intenta ejecutar `/verificar.sh`. Además, `yaml` y los analizadores externos no están declarados como dependencias.  
   **Corrección:** definir/proveer el harness o reemplazarlo por comandos reproducibles del repo.

2. **El chequeo de alcance omite archivos no trackeados** (`plan.md:272`). `git diff` no ve nuevos archivos fuera del alcance, por lo que el comando puede pasar aunque exista un `evil.php` no trackeado.  
   **Corrección:** combinar `git diff --name-only` con `git status --porcelain --untracked-files=all` y validar ambos contra la whitelist.

3. **Referencia de línea incorrecta** (`plan.md:17`): la política se ejecuta en `supply-chain.yml:29`, no en `:19` (`:19` es el nombre del job). Los SHAs sí coinciden con `supply-chain.yml:27` y `:62`.  
   **Corrección:** cambiar la referencia a `supply-chain.yml:29`.

4. **Variables incompatibles con la spec** (`plan.md:176-180`): el plan introduce `OPENFACTURA_*_EMISOR_JSON`, mientras la spec fijada en `docs/superpowers/specs/2026-12-04-dte-design.md:125-130` define `*_RUT_EMISOR`.  
   **Corrección:** usar los nombres/formatos de la spec o actualizarla y fijar explícitamente esa decisión.

5. **El test de cabeceras puede aceptar una fuga** (`plan.md:132-136`): solo comprueba que no existan las claves minúsculas; una implementación podría devolver `AUTHORIZATION` o `ApiKey` y pasar. Tampoco prueba que un secreto en una cabecera permitida sea redactado.  
   **Corrección:** comparar el conjunto exacto de claves devuelto, probar todas las variantes de mayúsculas y poner el secreto como valor de `Idempotency-Key`.

6. **El test de llave privada es insuficiente** (`plan.md:103-111`): solo verifica que desaparezca `PRIVATE KEY`; podría quedar el material `ZZZ`.  
   **Corrección:** afirmar `<RSASK>[LLAVE]</RSASK>` y que no queden ni `ZZZ`, ni encabezados, ni pies PEM.

7. **La comprobación de seguridad del host es estática y opcional** (`plan.md:151-159`): si falta `spike.php`, el test pasa; además basta con dejar una constante o comentario muerto para satisfacerlo. No verifica que se use realmente, ni `$argv`, TLS, `CURLOPT_SSL_VERIFYHOST` o los timeouts.  
   **Corrección:** hacer que la ausencia falle y probar las opciones efectivamente construidas mediante una capa de transporte inyectable o una inspección estructural robusta.

8. **La ruta de estado filtra el RUT** (`plan.md:195-204`). `peticion.ruta` contiene `/v2/dte/document/{RUTEmisor}/...`, pero el plan solo exige redactar cabeceras y cuerpos. `buscarRemanentes()` detectará el RUT y borrará la salida, o, si se omite esa detección, el artefacto lo expondrá.  
   **Corrección:** guardar una ruta redactada (`[RUT]`) y probar la fixture completa, incluida la ruta.

9. **Los PDF descargados pueden quedar íntegros** (`plan.md:202, 195`). `cuerpoJson()` solo resume un campo JSON llamado `PDF`; una respuesta HTTP `application/pdf` cae en el camino de JSON inválido y `texto()` puede conservar el binario/documento completo.  
   **Corrección:** tratar respuestas binarias por `Content-Type`, almacenando únicamente hash y tamaño; nunca guardar el cuerpo PDF.

10. **El detector de remanentes no cubre todos los secretos** (`plan.md:70, 206`): solo busca secretos literales y RUT. No detecta CAF, TED, firmas, `RSASK`, PEM ni datos sensibles codificados en base64; tampoco inspecciona el log del job.  
    **Corrección:** imponer una política fail-closed para XML/binary y escanear marcadores sensibles, variantes codificadas y todos los mensajes antes de publicarlos.

11. **El workflow ejecuta código no confiable con credenciales** (`plan.md:214-262`). Cualquier push a `spike/dte-d0` puede modificar `spike.php` o el propio workflow; la aprobación del environment no garantiza que el commit aprobado sea benigno. Además, `vars.*` no queda enmascarado como secreto.  
    **Corrección:** proteger la rama, restringir quién puede hacer push, exigir revisión del SHA exacto antes de aprobar y mover cualquier JSON sensible a secretos enmascarados.

12. **Los casos de API no son realmente tests de aceptación** (`plan.md:182-207`): no se exige que la repetición conserve el resultado, que el total distinto sea rechazado, que `09` devuelva 401/403, que `08` devuelva 4xx o que la ráfaga produzca 429. El propio plan permite salir 0 ante cualquier 4xx/5xx.  
    **Corrección:** separar exploración de aceptación y afirmar los resultados esperados; al menos probar cada variable obligatoria ausente por separado.

13. **La salida destructiva carece de guardas** (`plan.md:206`): ante un remanente se borra `$dir` completo, y el CLI acepta cualquier ruta, incluso `.` o una ruta amplia.  
    **Corrección:** exigir un directorio creado por el proceso, rechazar symlinks/rutas raíz y borrar solo un destino validado.

CRITICA: OBJECIONES
tokens used
120.534
1. **Verificaciones no ejecutables** (`plan.md:167-168, 211-212, 266-273`): `$S` no está definido y el repo no contiene `verificar.sh`; sin contexto externo se intenta ejecutar `/verificar.sh`. Además, `yaml` y los analizadores externos no están declarados como dependencias.  
   **Corrección:** definir/proveer el harness o reemplazarlo por comandos reproducibles del repo.

2. **El chequeo de alcance omite archivos no trackeados** (`plan.md:272`). `git diff` no ve nuevos archivos fuera del alcance, por lo que el comando puede pasar aunque exista un `evil.php` no trackeado.  
   **Corrección:** combinar `git diff --name-only` con `git status --porcelain --untracked-files=all` y validar ambos contra la whitelist.

3. **Referencia de línea incorrecta** (`plan.md:17`): la política se ejecuta en `supply-chain.yml:29`, no en `:19` (`:19` es el nombre del job). Los SHAs sí coinciden con `supply-chain.yml:27` y `:62`.  
   **Corrección:** cambiar la referencia a `supply-chain.yml:29`.

4. **Variables incompatibles con la spec** (`plan.md:176-180`): el plan introduce `OPENFACTURA_*_EMISOR_JSON`, mientras la spec fijada en `docs/superpowers/specs/2026-12-04-dte-design.md:125-130` define `*_RUT_EMISOR`.  
   **Corrección:** usar los nombres/formatos de la spec o actualizarla y fijar explícitamente esa decisión.

5. **El test de cabeceras puede aceptar una fuga** (`plan.md:132-136`): solo comprueba que no existan las claves minúsculas; una implementación podría devolver `AUTHORIZATION` o `ApiKey` y pasar. Tampoco prueba que un secreto en una cabecera permitida sea redactado.  
   **Corrección:** comparar el conjunto exacto de claves devuelto, probar todas las variantes de mayúsculas y poner el secreto como valor de `Idempotency-Key`.

6. **El test de llave privada es insuficiente** (`plan.md:103-111`): solo verifica que desaparezca `PRIVATE KEY`; podría quedar el material `ZZZ`.  
   **Corrección:** afirmar `<RSASK>[LLAVE]</RSASK>` y que no queden ni `ZZZ`, ni encabezados, ni pies PEM.

7. **La comprobación de seguridad del host es estática y opcional** (`plan.md:151-159`): si falta `spike.php`, el test pasa; además basta con dejar una constante o comentario muerto para satisfacerlo. No verifica que se use realmente, ni `$argv`, TLS, `CURLOPT_SSL_VERIFYHOST` o los timeouts.  
   **Corrección:** hacer que la ausencia falle y probar las opciones efectivamente construidas mediante una capa de transporte inyectable o una inspección estructural robusta.

8. **La ruta de estado filtra el RUT** (`plan.md:195-204`). `peticion.ruta` contiene `/v2/dte/document/{RUTEmisor}/...`, pero el plan solo exige redactar cabeceras y cuerpos. `buscarRemanentes()` detectará el RUT y borrará la salida, o, si se omite esa detección, el artefacto lo expondrá.  
   **Corrección:** guardar una ruta redactada (`[RUT]`) y probar la fixture completa, incluida la ruta.

9. **Los PDF descargados pueden quedar íntegros** (`plan.md:202, 195`). `cuerpoJson()` solo resume un campo JSON llamado `PDF`; una respuesta HTTP `application/pdf` cae en el camino de JSON inválido y `texto()` puede conservar el binario/documento completo.  
   **Corrección:** tratar respuestas binarias por `Content-Type`, almacenando únicamente hash y tamaño; nunca guardar el cuerpo PDF.

10. **El detector de remanentes no cubre todos los secretos** (`plan.md:70, 206`): solo busca secretos literales y RUT. No detecta CAF, TED, firmas, `RSASK`, PEM ni datos sensibles codificados en base64; tampoco inspecciona el log del job.  
    **Corrección:** imponer una política fail-closed para XML/binary y escanear marcadores sensibles, variantes codificadas y todos los mensajes antes de publicarlos.

11. **El workflow ejecuta código no confiable con credenciales** (`plan.md:214-262`). Cualquier push a `spike/dte-d0` puede modificar `spike.php` o el propio workflow; la aprobación del environment no garantiza que el commit aprobado sea benigno. Además, `vars.*` no queda enmascarado como secreto.  
    **Corrección:** proteger la rama, restringir quién puede hacer push, exigir revisión del SHA exacto antes de aprobar y mover cualquier JSON sensible a secretos enmascarados.

12. **Los casos de API no son realmente tests de aceptación** (`plan.md:182-207`): no se exige que la repetición conserve el resultado, que el total distinto sea rechazado, que `09` devuelva 401/403, que `08` devuelva 4xx o que la ráfaga produzca 429. El propio plan permite salir 0 ante cualquier 4xx/5xx.  
    **Corrección:** separar exploración de aceptación y afirmar los resultados esperados; al menos probar cada variable obligatoria ausente por separado.

13. **La salida destructiva carece de guardas** (`plan.md:206`): ante un remanente se borra `$dir` completo, y el CLI acepta cualquier ruta, incluso `.` o una ruta amplia.  
    **Corrección:** exigir un directorio creado por el proceso, rechazar symlinks/rutas raíz y borrar solo un destino validado.

CRITICA: OBJECIONES

### Cómo se incorporó cada objeción

1. Se agregó la definición de `$S` y de las herramientas en el Diagnóstico. El harness es el de la skill, no del repo.
2. El chequeo de alcance final suma `git status --porcelain --untracked-files=all`.
3. Línea corregida a `supply-chain.yml:29`.
4. La spec pasó a `*_EMISOR_JSON` como secret (`feature/dte-spec`, fee6c60b).
5. El test de cabeceras compara el conjunto exacto de claves, prueba variantes de mayúsculas y lleva un secreto dentro de `Idempotency-Key`.
6. El test exige `<RSASK>[LLAVE]</RSASK>`, sin `ZZZ` ni guiones PEM, y prueba un PEM suelto.
7. Nuevo `spike_test.php` (Tarea 2): falla si falta `spike.php` y exige `self::HOST .`, una sola URL, verificación TLS (peer y host), timeouts, `CURLPROTO_HTTPS` y nada de `curl_error`/`getMessage(`. Sigue siendo estático: se acepta para un spike descartable, y el host lo cubre además el código revisado por Opus.
8. `peticion.ruta` pasa por `texto()`.
9. Nuevo `Redactor::cuerpo()` por `Content-Type`: un binario nunca se guarda, solo su hash y su largo. El base64 de un PDF o un XML bajo cualquier clave JSON también se redacta.
10. `buscarRemanentes` también detecta etiquetas sensibles sin redactar, `PRIVATE KEY` y enlaces simbólicos. El log del job solo recibe mensajes fijos (Tarea 2, paso 8).
11. Los `*_EMISOR_JSON` pasan a secrets. Riesgo de rama documentado y mitigado: solo el arquitecto empuja, y César aprueba solo el SHA revisado.
12. **No se acepta convertir los casos en aserciones:** el spike explora y su resultado es justamente lo que el proveedor responde. Lo esperado frente a lo observado queda en el resumen y en el informe D0. Sí se acepta probar por separado cada variable obligatoria ausente (en `spike_test.php`).
13. El directorio de salida es un segmento relativo nuevo, creado por el script. Se rechazan `.`, `..`, rutas con `/` y directorios existentes (salida 4, con test).


## Crítica de Codex (ronda 2, 4-dic): veredicto literal

1. `redactor_test.php` solo usa un secreto no vacío. Una implementación que redacte únicamente `$secretos[0]` pasa, pero filtraría la credencial de la fase B.

2. El test de cabeceras no incluye las formas canónicas minúsculas `apikey`, `authorization` y `access_token`. Una implementación que filtre solo las variantes concretas listadas podría filtrar el test y dejar escapar esas claves.

3. `buscarRemanentes()` no prueba `<FRMT>...</FRMT>` ni `<FRMA>...</FRMA>` aislados: aparecen dentro de TED/CAF, que ya ocultan el defecto. Un detector que omita esas etiquetas pasa y podría publicar material sensible.

4. `spike_test.php` descarta stdout y stderr (`stream_get_contents()` sin comprobarlos). Un `spike.php` que imprima credenciales, excepciones o valores de entorno puede pasar todas las pruebas de seguridad.

5. La incorporación de la objeción 7 quedó incompleta: el host y las opciones cURL siguen verificándose solo por texto. Código muerto, comentarios o una ruta real construida desde `$argv`, un archivo u otro entorno podrían pasar. Además, exigir literalmente `self::HOST .` puede rechazar una implementación correcta que primero asigne la constante a una variable.

6. La corrección de la ruta redactada no quedó cubierta por ningún test. El `spike_test.php` nunca ejecuta una fase válida ni inspecciona una fixture; una implementación puede guardar el RUT sin redactar y pasar el test estático.

7. La corrección del chequeo de alcance aún puede evadirse con un rename staged de un archivo permitido a uno externo: `git status` produce `tools/dte-spike/a -> evil.php`, y el filtro solo valida el prefijo inicial permitido.

CRITICA: OBJECIONES

### Cómo se incorporó

1. Hay un segundo secreto (`$secreto2`) con su propio test, y se usa en las cabeceras.
2. El test de cabeceras incluye `apikey`, `authorization` y `access_token` en minúsculas.
3. `FRMT` y `FRMA` sueltos son marcas que `buscarRemanentes` debe encontrar.
4. `spike_test.php` comprueba que stdout y stderr no muestren ningún valor del entorno.
5. Se acepta que la verificación sea estática, por ser un spike descartable revisado por Opus. Se relaja el literal (`self::HOST` o `static::HOST`) y se agregan dos chequeos: ningún `$argv` adicional ni archivo aporta datos de conexión, y las fixtures se escriben con `->fixture(`.
6. Nuevo `Redactor::fixture()` con test: la ruta queda redactada, no va la apikey y el binario se resume. `spike.php` escribe solo a través de ese método.
7. El chequeo de alcance usa `--no-renames` en `status` y `diff`, y suma lo que está en stage.

Sellado con `ARQ_CRITICA_PLAN=0` tras dos rondas. No hay tercera ronda: las objeciones que quedan son de grado y están mitigadas por la revisión de Opus y por la ejecución en el environment con aprobación de César.
