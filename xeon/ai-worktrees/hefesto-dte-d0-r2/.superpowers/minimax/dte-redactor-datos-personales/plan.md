# Plan dte-redactor-datos-personales (ronda 15):

- **Sellado con crítica externa:** `.superpowers/minimax/dte-redactor-datos-personales/critica-otra-casa.md` (Copilot cuenta 3, ronda 14). **Sellado por decisión del coordinador dev-8e (9-dic):** el ciclo de codificaciones se corta aquí; hex, URL-encoding y compresión quedan como riesgo residual, porque el spike corre solo en el sandbox y con la aprobación de César. La solución de fondo es el slug aparte `dte-redactor-lista-blanca`. el redactor del spike DTE D0 quita los datos personales del emisor

- **Repo y rama:** `hefesto-scaffold`, rama local `spike/dte-d0-r2` (worktree `/home/cesar/ai-worktrees/hefesto-dte-d0-r2`). Se publica en `refs/heads/spike/dte-d0` (PR #230, «NO FUSIONAR — solo CI del spike»).
- **Construcción BLOQUEADA hasta que `dte-d0-ci` esté construido.** El workflow actual (`.github/workflows/dte-spike-d0.yml:4-6`) todavía se dispara con `push`. El paso 0 lo comprueba con `cmp` y PARA si el workflow no es el que deja `dte-d0-ci`. **Depende de `dte-d0-ci`.** Este slug se construye **después** de `dte-d0-ci`, sobre su commit. El plan se selló con la base `3f9835da67aa3268ad77e34e016612a046ebbdfb`. **Antes de construir**, si `HEAD` ya no es esa base porque `dte-d0-ci` está construido, el arquitecto vuelve a sellar este mismo plan, sin cambios, para que la base sea el `HEAD` vigente. Las verificaciones usan `HEAD~1` y no un SHA fijo.
- **Ronda 15**, por decisión de dev-8e sobre la crítica r14:
  - la cuarta vista cubre Base64URL: los fragmentos con `-` o `_` pasan por `strtr($t, '-_', '+/')` antes de decodificarse, y tiene su test;
  - hex, URL-encoding y compresión quedan como riesgo residual, porque ni el SII ni OpenFactura usan esas codificaciones.
- **Ronda 14:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r13.md`): el base64 partido en varias líneas. La cuarta vista revisa además las secuencias base64 del contenido compactado: sin saltos de línea, ni escapados ni reales, sin espacios y con `\/` convertido en `/`. Tiene su test.
- **Ronda 13:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r12.md`):
  - la cuarta vista decodifica secuencias base64 desde 4 caracteres (`Ana` da `QW5h`), con un test;
  - la construcción queda bloqueada de forma explícita hasta que esté `dte-d0-ci`;
  - se define qué cuenta como confirmación de agy.
- **Ronda 12:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r11.md`): un dato codificado en base64 dentro de un JSON válido. El detector agrega una cuarta vista, que decodifica cada secuencia base64 del contenido y busca el dato en ella. Si lo encuentra, falla cerrado. Solo toca el detector, así que no hay falsos positivos.
- **Ronda 11**, por decisión de dev-8e (9-dic) sobre la crítica r10 (`critica-otra-casa-r10.md`, base64 dentro de un JSON inválido): **opción A**. Un JSON inválido ya no pasa por `texto()` y se guarda solo como resumen, `[JSON_INVALIDO sha256=… bytes=…]`. Así falla cerrado para todo, también para el hueco preexistente de RUT, CAF y TED en base64. Se pierde ver el contenido de las respuestas malformadas del sandbox, y dev-8e lo acepta: si hace falta depurar, se mira a mano con la aprobación de César.
- **Ronda 10:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r9.md`):
  - `RUTEmisor` entra a `CAMPOS_PERSONALES`, así que un RUT numérico también se busca;
  - el detector revisa además el contenido con los escapes `\uXXXX` decodificados y normalizado a NFC. Con eso falla cerrado ante un dato escapado en NFD o con caja mixta, y ese límite deja de existir.
- **Ronda 9:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r8.md`):
  - los campos personales numéricos (por ejemplo un `Telefono` cargado como número) se buscan como texto, y si quedan en `out/` el detector falla cerrado;
  - el filtro del fuzzer acepta solo el `EXEC_VARIABLE` conocido de `spike_test.php:45`;
  - se agrega la comprobación de que `red-team-fuzzer` está instalado.

  El escape `\u` con caja mixta sigue como límite declarado.
- **Ronda 8**, por decisión de dev-8e (9-dic) sobre la crítica r7 (`critica-otra-casa-r7.md`):
  1. **NFD no es riesgo aceptado.** Todo se normaliza a NFC con `Normalizer::normalize`: el valor buscado y el contenido, antes de comparar. Si falta la extensión `intl`, el detector falla cerrado, y hay un test para ese caso.
  2. **Los valores de menos de 3 caracteres son riesgo residual aceptado** por el coordinador dev-8e (9-dic). En valores tan cortos los falsos positivos destruirían el artefacto, y el spike corre solo con la aprobación de César y contra el sandbox.
  3. Los artefactos de corridas anteriores no existen. Verificado con `gh api`: 3 corridas `cancelled` y 0 artefactos.
- **Ronda 7:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r6.md`):
  - el cableado de `spike.php` se verifica sobre el código sin comentarios (`php -w`), con `cableado.sh` del directorio de estado. El arquitecto lo probó: verde con el cambio, rojo en la base y rojo con la llamada comentada;
  - el caso del archivo ilegible se reporta como omitido cuando corre como root.
- **Ronda 6:** atiende la crítica de Copilot cuenta 3 (`critica-otra-casa-r5.md`):
  - declara como riesgos aceptados los valores no `string` y la normalización NFD, con su razón;
  - el test del archivo ilegible ya no depende de que corra como root.
- **Ronda 5:** aplica las objeciones de Copilot cuenta 3 (`critica-otra-casa-r4.md`):
  - el detector falla cerrado si no puede leer un archivo;
  - busca también en el contenido con las entidades XML decodificadas (`&#xE9;`, `&#233;`, `&amp;`);
  - el cableado de `spike.php` se fija con conteos exactos;
  - el umbral de 3 caracteres queda como riesgo aceptado y declarado.
- **Ronda 4:** aplica las objeciones de Copilot cuenta 3 (`critica-otra-casa-r3.md`):
  - una compuerta antes de construir y antes del push: el workflow tiene que ser idéntico al que deja `dte-d0-ci` (solo `workflow_dispatch`), para que el push no dispare el spike;
  - un test de `/` escapado;
  - la redacción del contrato de variantes, corregida.
- **Ronda 3:** aplica las 2 objeciones de fondo de Copilot cuenta 2 (`critica-otra-casa-r2.md`). La primera son las variantes JSON con `\uXXXX`, en minúsculas y en mayúsculas, y con `/` escapado. La segunda es `Redactor::datosDeLasFases()`, que junta las dos fases en una sola llamada probada.
- **Ronda 2:** aplica las 5 objeciones de fondo y las 2 de forma de agy cuenta 1 (`critica-otra-casa-r1.md`): comparación UTF-8 sin distinguir mayúsculas, variantes XML y JSON también en `buscarRemanentes`, conversión ISO-8859-1 en `texto()`, test no tautológico, orden y umbral cubiertos, los datos se redactan después de los RUT y `$S` en una misma shell. El arquitecto probó el test sobre una implementación de referencia en una copia aparte: da `TODO OK`. Además, cada regla rota a propósito (`str_ireplace`, sin orden, `stripos`, sin umbral, sin ISO, sin variante XML, sin variante JSON) hace fallar al menos un caso.
- **Origen:** la última objeción de Copilot cuenta 2 a `dte-d0-ci` (`../dte-d0-ci/critica-otra-casa.md`), que dev-8e dejó como precondición para volver a correr el spike (6-dic). Es el slug que pidió dev-8e.
- **Variable de la skill:** el paso 0 de la Tarea 1 la exporta.

## Roles

- **Zona sensible: sí.** Son datos personales de terceros (Ley 21.719) que salen en un artefacto de GitHub Actions.
- **Construye Codex** el 10-dic, por decisión de dev-8e. Se lanza desde el worktree con `codex exec "Ejecuta la Tarea 1 de .superpowers/minimax/dte-redactor-datos-personales/plan.md al pie de la letra; no hagas push" < /dev/null > .superpowers/minimax/dte-redactor-datos-personales/construccion.log 2>&1`. MiniMax no construye y `minimax-construye.sh` no se usa.
- **Revisa Opus**, porque construyó Codex. `confirmar` lo da otra casa que no sea Codex, porque Codex comparte proveedor con Copilot: agy cuenta 1 **directo**, nunca por el arnés.
- **Sellado:** crítica de otra casa (Copilot cuenta 2 con `copilot2.sh`, o agy cuenta 1 directo), guardada en `critica-otra-casa.md`.

## Datos de cliente: no

Los tests arman datos ficticios al correr. El emisor real del sandbox solo existe en los secretos de `dte-sandbox`, que esta tarea no lee ni usa.

## Diagnóstico

- `spike.php:29-32` lee `OPENFACTURA_DEV_EMISOR_JSON` y `OPENFACTURA_RESELLER_SANDBOX_EMISOR_JSON`. Cada fase convierte su JSON en el arreglo `$emisor` (`spike.php:347-352`, `emisor()`) y lo mete en el DTE que envía (`spike.php:86-102`). Por eso el nombre (`RznSoc`), el giro, el domicilio, la comuna, el teléfono o el correo del emisor salen en las peticiones y en las respuestas (XML y JSON).
- `Redactor::texto` (`Redactor.php:34-47`) solo quita secretos, `CAF`, `TED`, `Signature`, `RSASK`, PEM y RUT. Todo lo demás pasa tal cual a las fixtures de `out/`.
- `Redactor::buscarRemanentes` (`Redactor.php:144-190`) es la última barrera antes de publicar (`spike.php:72-79`: si encuentra algo, borra `out/` y sale con 3). Tampoco busca datos del emisor.
- El workflow publica `out/` como artefacto (`.github/workflows/dte-spike-d0.yml:36-43`). Resultado: con el spike encendido, los datos personales del emisor quedarían en un artefacto de GitHub durante 7 días.
- **Solución:** los valores de texto del JSON del emisor se tratan como datos que nunca deben salir, igual que los secretos:
  - `texto()` los reemplaza por `[DATO_EMISOR]`;
  - `buscarRemanentes()` falla cerrado si queda alguno.

  Puede pasar que se redacte de más (por ejemplo, la comuna del emisor si coincide con otra). Se acepta, porque es un spike.
- **Riesgo residual aceptado por el coordinador dev-8e (9-dic): el umbral de 3 caracteres.** En valores tan cortos, los falsos positivos destruirían el artefacto, y el spike corre solo con la aprobación de César y contra el sandbox. Un valor del emisor de 1 o 2 caracteres (por ejemplo un código de región `VI` o un `CL`) no se redacta ni se busca como remanente. Si se redactara, borraría esas letras en cualquier parte del texto (`CL` dentro de `CLP`, `XML` o una URL) y dejaría las fixtures inservibles. Un dato de 2 caracteres no identifica por sí solo a una persona. El nombre, el giro, el domicilio, la comuna, el teléfono y el correo, que son los que sí la identifican, tienen siempre 3 caracteres o más. **Esto no es cobertura total de los valores del emisor:** es la cobertura de los que lo identifican.
- **Valores numéricos del emisor (ronda 9):** los campos que identifican a una persona tienen tipo texto en el esquema del DTE del SII: `RznSoc`, `GiroEmis`, `Telefono`, `CorreoEmisor`, `DirOrigen`, `CmnaOrigen` y `CiudadOrigen`. Aun así, si uno de esos campos llega como número en el secreto (por ejemplo, `"Telefono": 56912345678`), `datosDelEmisor()` lo convierte a texto y se busca igual. En un JSON, `redactarJson()` no redacta números, así que ese valor quedaría en `out/` como número. Lo detiene `buscarRemanentes()`, que lo encuentra y falla cerrado (el spike borra `out/` y sale con 3). Los demás numéricos son códigos y no se buscan (`Acteco`, `CdgSIISucur`): si se buscaran, `Acteco` haría fallar siempre al detector.
- **NFC frente a NFD: cubierto (ronda 8).** Todo se normaliza a NFC antes de comparar (contrato, punto 5). Sin `intl`, el detector falla cerrado.
- PHPStan del spike está hoy en `ERRORES_DTE_SPIKE=0`. Lo comprobó el arquitecto con `$STAN`, definido abajo.

**Comandos:**
- `$STAN` = `bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh`. Sale con 0 si no hay errores, con 1 si los hay y con 3 si no corrió. Imprime `ERRORES_DTE_SPIKE=n`.
- `$PINT` = `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint` (`Pint 1.30.5`, la misma versión que `laravel/pint` en el `composer.lock` de la rama).

## Patrones de diseño (Refactoring Guru)

No aplica. Son una lista más de valores a redactar dentro de una clase que ya existe; no hay estructura nueva. Evaluado contra el catálogo (https://refactoring.guru/design-patterns/catalog): ningún patrón tiene una regla de conveniencia que se cumpla aquí.

## Fuera de alcance

- `.github/workflows/dte-spike-d0.yml`, que es de `dte-d0-ci`, y cualquier otro workflow.
- Correr el spike: **nunca** se lanza `gh workflow run` ni se dispara a mano.
- Cambiar el contenido del DTE que se envía al sandbox. El emisor sigue saliendo **hacia** OpenFactura; lo que no debe salir son las fixtures de `out/`.
- El aviso de PHP de `redactor_test.php:167` (`unlink` de un directorio).
- Cualquier error nuevo de `$STAN` fuera de los archivos de esta tarea se anota en `.superpowers/minimax/dte-redactor-datos-personales/bloqueo.md`, y ahí se PARA.

## Tarea 1: datos del emisor redactados y buscados como remanentes

**Cambian exactamente tres archivos** (en `redactor_test.php`: el bloque nuevo y la línea existente del JSON inválido): `tools/dte-spike/Redactor.php`, `tools/dte-spike/spike.php` y `tools/dte-spike/tests/redactor_test.php`.

**Contrato de `Redactor`:**
0. Un método nuevo `private static function variantesDatosPersonales(array $datosPersonales): array`, con `@param  array<int, mixed>  $datosPersonales` y `@return  list<string>`. Lo usan el constructor y `buscarRemanentes()`, así los dos buscan exactamente lo mismo.
   - Toma cada elemento que sea `string` y cuyo `trim` tenga al menos 3 caracteres (`mb_strlen($v, 'UTF-8')`). Los demás se ignoran sin lanzar.
   - De cada valor válido `$v` (ya con `trim`) agrega estas variantes:
     - `$v`;
     - `htmlspecialchars($v, ENT_XML1 | ENT_QUOTES, 'UTF-8')`, que es como queda escapado en un XML;
     - las variantes JSON: para cada `$w` de `[$v, mb_strtoupper($v, 'UTF-8'), mb_strtolower($v, 'UTF-8')]` y cada juego de banderas de `[JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES, JSON_UNESCAPED_SLASHES, 0]`, si `json_encode($w, $banderas)` no da `false`, ese texto sin la primera ni la última comilla (`substr(..., 1, -1)`). Cubre el dato dentro de un JSON cuando lleva `"` o `\`, cuando trae los caracteres no ASCII escapados (`P\u00e9rez`, `P\u00c9REZ`) y cuando trae `/` escapado.
     - **Límite declarado:** `/iu` compara sin distinguir caja los caracteres, pero no sabe que `\u00c9` (É) y `\u00e9` (é) son la misma letra: para él son textos distintos (`c` frente a `e`). Por eso las variantes JSON se generan también desde `mb_strtoupper` y `mb_strtolower`. `texto()` no redacta un dato escapado como `\uXXXX` que mezcla caja de otra forma (por ejemplo `p\u00c9rez`), pero el detector lo encuentra con la tercera vista (punto 5) y falla cerrado.
   - Devuelve la lista sin repetidos (`array_values(array_unique(...))`) y ordenada de mayor a menor largo en bytes (`usort` con `strlen($b) <=> strlen($a)`).
1. `public function __construct(array $secretos, array $datosPersonales = [])`. El docblock agrega `@param  array<int, mixed>  $datosPersonales`. Los secretos se tratan igual que hoy. Guarda `self::variantesDatosPersonales($datosPersonales)` en una propiedad privada nueva `/** @var list<string> */ private array $datosPersonales`.
2. `texto()` cambia en dos puntos:
   - **Primera instrucción del método:** `if (! mb_check_encoding($s, 'UTF-8')) { $s = mb_convert_encoding($s, 'UTF-8', 'ISO-8859-1'); }`. Es la misma conversión que ya hace `redactarJson()` (`Redactor.php:218-222`). Cubre el XML en ISO-8859-1 del SII que llega por `cuerpo()` (`Redactor.php:70-72`) como `application/xml` o `text/*`. Sin esto, un dato con tilde o `ñ` no coincidiría y `fixture()` lo dejaría legible con el carácter inválido sustituido.
   - **Al final**, después de los bloques `CAF`, `TED`, `Signature`, `RSASK`, la llave PEM **y** el reemplazo de `RUT_PATTERN`, reemplaza cada valor de `$this->datosPersonales`, en el orden de la lista, por `[DATO_EMISOR]` con `$s = preg_replace('/'.preg_quote($valor, '/').'/iu', '[DATO_EMISOR]', $s) ?? $s;`. Así el `return` actual de `preg_replace(self::RUT_PATTERN, ...)` pasa a ser una asignación a `$s`, y el método termina en `return $s;`.
   - El orden importa por dos razones. Primero, el `RUTEmisor` queda como `[RUT]`, igual que los demás RUT. Segundo, un dato corto del emisor (por ejemplo `TED`) no rompe las expresiones de los bloques criptográficos.
   - La bandera `u` hace que mayúsculas y minúsculas se comparen en UTF-8 (`PÉREZ` = `Pérez`, `ÑUÑOA` = `Ñuñoa`). `str_ireplace` no sirve porque solo ignora la caja en ASCII.
3. `public static function datosDelEmisor(array $emisor): array`, con `@param  array<mixed>  $emisor` y `@return  list<string>`. Devuelve todos los valores `string` del arreglo, recorriéndolo de forma recursiva (también los anidados en sub-arreglos), en orden de recorrido. No incluye booleanos, `null` ni claves. Los enteros y flotantes se excluyen salvo que su clave esté en la constante nueva `private const CAMPOS_PERSONALES = ['RUTEmisor', 'RznSoc', 'GiroEmis', 'Telefono', 'CorreoEmisor', 'DirOrigen', 'CmnaOrigen', 'CiudadOrigen'];`. En ese caso se incluyen convertidos con `(string)`.
3b. `public static function datosDeLasFases(string $emisorFaseA, ?string $emisorFaseB): array`, con `@return  list<string>`. Hace `json_decode(..., true)` de cada JSON. Si el resultado no es un arreglo, lo toma como `[]`, igual que `DteSpike::emisor()` (`spike.php:347-352`). Si `$emisorFaseB` es `null`, la fase B aporta `[]`. Devuelve `array_values(array_merge(self::datosDelEmisor($a), self::datosDelEmisor($b)))`. Así el cableado de las dos fases queda en una sola llamada, que se prueba en `redactor_test.php`. En `spike.php`, que no tiene un test que lo ejecute con red, el cableado se fija con la verificación de `grep` de abajo. Esa verificación exige la línea exacta de `datosDeLasFases` con las dos fases, la línea exacta del constructor y la de `buscarRemanentes` con `$datosEmisor`, y además que `new Redactor(`, `Redactor::buscarRemanentes(` y `datosDeLasFases` aparezcan una sola vez y `$datosEmisor` exactamente 3 veces.
4. `public static function buscarRemanentes(string $dir, array $secretos, array $datosPersonales = []): ?string`. El docblock agrega `@param  array<int, mixed>  $datosPersonales`.
   - Al principio calcula `$variantes = self::variantesDatosPersonales($datosPersonales);`.
   - **Falla cerrado si no puede leer un archivo:** el `if ($contenido === false) { continue; }` actual (`Redactor.php:164-168`) pasa a devolver la ruta relativa del archivo (`return str_replace(DIRECTORY_SEPARATOR, '/', $relativa);`). Un archivo que no se pudo revisar no se publica.
   - Justo después del chequeo de secretos (`Redactor.php:170-174`), devuelve la ruta relativa del archivo si alguna de las variantes aparece en `$contenido` **o** en `html_entity_decode($contenido, ENT_XML1 | ENT_QUOTES, 'UTF-8')`. Compara con `mb_stripos(..., $variante, 0, 'UTF-8') !== false`. No se usa `stripos`, que solo ignora la caja en ASCII. La segunda búsqueda detecta un dato escrito con referencias numéricas XML (`P&#xE9;rez`, `P&#233;rez`). `texto()` no las redacta, pero el detector impide publicar: el spike borra `out/` y sale con 3, o sea, falla cerrado.

5. **Normalización NFC (ronda 8).** Para esto se agregan dos cosas:
   - una propiedad `/** @internal Solo para tests: simula que falta la extensión intl. */ public static bool $simularSinIntl = false;`;
   - un método `private static function hayIntl(): bool`, que devuelve `! self::$simularSinIntl && class_exists(\Normalizer::class)`.

   Con eso:
   - `variantesDatosPersonales()`: si `hayIntl()`, cada `$v`, ya con `trim`, se pasa a NFC (`\Normalizer::normalize($v, \Normalizer::FORM_C)`; si da `false`, se deja `$v` sin normalizar) **antes** de generar sus variantes.
   - `texto()`: justo después de la conversión ISO-8859-1, si `hayIntl()` y `$this->datosPersonales !== []`, hace `$n = \Normalizer::normalize($s, \Normalizer::FORM_C); $s = $n === false ? '[TEXTO_NO_NORMALIZABLE]' : $n;`. El caso `false` falla cerrado.
   - `buscarRemanentes()`: si `$variantes !== []` y `! self::hayIntl()`, devuelve `'[sin-intl]'` antes de recorrer el directorio. El spike lo trata como un remanente: borra `out/` y sale con 3.
   - Con `$variantes !== []`, `buscarRemanentes()` también normaliza a NFC, antes de compararlos, `$contenido` y su versión con las entidades decodificadas. Si alguno da `false`, devuelve la ruta relativa del archivo (falla cerrado).
   - **Tercera vista del contenido (ronda 10).** Con `$variantes !== []`, `buscarRemanentes()` compara las variantes también contra el contenido con los escapes JSON `\uXXXX` decodificados: `preg_replace_callback('/\\\\u([0-9a-fA-F]{4})/', static fn (array $m): string => mb_chr((int) hexdec($m[1]), 'UTF-8') ?: '', $contenido)`, después normalizado a NFC (si da `false` o `null`, devuelve la ruta: falla cerrado). Así detecta el dato escapado en NFD o con caja mixta (`P\u00C9rez`, `Jose\u0301`) aunque `texto()` no lo haya redactado.
   - Con `$datosPersonales` vacío, nada de esto corre: el comportamiento es el de hoy.
   - **Cuarta vista del contenido (ronda 12).** Con `$variantes !== []`, después de las tres vistas anteriores, `buscarRemanentes()` recorre cada secuencia de `preg_match_all('/[A-Za-z0-9+\/]{4,}={0,2}/', $contenido, $m)` y, además, cada secuencia que da la misma expresión sobre el contenido compactado `$compacto = preg_replace('/\s+/', '', str_replace(['\\r', '\\n', '\\/'], ['', '', '/'], $contenido))`. Ahí `'\\n'` es el texto literal barra-n que deja `json_encode`. Si `preg_replace` da `null`, devuelve la ruta (falla cerrado). Así un base64 partido en líneas (`chunk_split`) se vuelve a juntar antes de decodificarlo. **Base64URL (ronda 15):** las dos expresiones usan `'/[A-Za-z0-9+\/_-]{4,}={0,2}/'`, y cada fragmento pasa por `strtr($t, '-_', '+/')` antes de `base64_decode($t, true)`. **Riesgo residual (dev-8e, 9-dic):** el dato codificado en hex, URL-encoding o comprimido no se detecta. Si `preg_match_all` devuelve `false`, devuelve la ruta (falla cerrado). Para cada `$t`, si `base64_decode($t, true)` da un `string`:
     - si no es UTF-8 válido, lo convierte desde ISO-8859-1;
     - si `hayIntl()`, lo normaliza a NFC, y si eso da `false`, devuelve la ruta;
     - si contiene alguna variante (`mb_stripos(..., 'UTF-8')`) en ese texto o en su `html_entity_decode(..., ENT_XML1 | ENT_QUOTES, 'UTF-8')`, devuelve la ruta relativa.

     Es solo detección, no redacción: si el dato llegó en base64, el spike borra `out/` y sale con 3.
   - Un dato en NFD o con caja mixta escapado como `\uXXXX` dentro de un JSON inválido no lo redacta `texto()`, pero el detector lo encuentra con la tercera vista y falla cerrado: no se publica.

6. **`cuerpoJson()` con JSON inválido (ronda 11).** El `return $this->texto($json);` de `Redactor.php:53-55` pasa a ser `return '[JSON_INVALIDO sha256='.hash('sha256', $json).' bytes='.strlen($json).']';`. El contenido no se guarda: solo su huella y su largo, igual que un binario (`Redactor.php:75`).

**Cambio literal en el test existente (ronda 11):** en `tools/dte-spike/tests/redactor_test.php`, la línea
```php
ok($r->cuerpoJson('no es json 76.123.456-7') === 'no es json [RUT]', 'JSON inválido se trata como texto');
```
se reemplaza por
```php
ok($r->cuerpoJson('no es json 76.123.456-7') === '[JSON_INVALIDO sha256='.hash('sha256', 'no es json 76.123.456-7').' bytes=23]', 'JSON inválido se guarda solo como resumen');
```

**Cambios literales en `spike.php`:**
- Estas dos líneas (`spike.php:52-53`):
  ```php
          try {
              $redactor = new Redactor([$faseAKey, $faseBKey ?? '']);
  ```
  se reemplazan por:
  ```php
          $datosEmisor = Redactor::datosDeLasFases($faseAEmisor, $faseBEmisor);

          try {
              $redactor = new Redactor([$faseAKey, $faseBKey ?? ''], $datosEmisor);
  ```
- La línea `        $remanente = Redactor::buscarRemanentes($dir, [$faseAKey, $faseBKey ?? '']);` pasa a ser `        $remanente = Redactor::buscarRemanentes($dir, [$faseAKey, $faseBKey ?? ''], $datosEmisor);`.

**Test de aceptación.** En `tools/dte-spike/tests/redactor_test.php`, inmediatamente **antes** de la línea `$n = fallos();`, se agrega este bloque literal (más una línea en blanco antes y otra después):
```php
// 8. datos personales del emisor
$emisor = [
    'RUTEmisor' => '76.123.456-7',
    'RznSoc' => 'Comercial Pérez & Hijos Limitada',
    'GiroEmis' => 'Venta al por menor de ferretería',
    'DirOrigen' => 'Av. Siempre Viva 742',
    'CmnaOrigen' => 'Rancagua',
    'Acteco' => 620200,
    'Contacto' => ['Telefono' => '+56 9 1234 5678', 'Correo' => 'contacto@perez.example'],
    'Corto' => 'ab',
];
$datosEmisor = Redactor::datosDelEmisor($emisor);
ok(in_array('Comercial Pérez & Hijos Limitada', $datosEmisor, true) && in_array('+56 9 1234 5678', $datosEmisor, true) && in_array('contacto@perez.example', $datosEmisor, true), 'extrae los textos del emisor, también los anidados');
ok(! in_array(620200, $datosEmisor, true) && ! in_array('620200', $datosEmisor, true), 'no extrae números que son códigos');
$fonoNumerico = Redactor::datosDelEmisor(['Telefono' => 56912345678, 'Acteco' => 620200]);
ok($fonoNumerico === ['56912345678'], 'extrae como texto un campo personal cargado como número');
ok(Redactor::datosDelEmisor(['RUTEmisor' => 761234567]) === ['761234567'], 'extrae como texto un RUT del emisor cargado como número');
$dirN = sys_get_temp_dir().'/dte-spike-numero-'.bin2hex(random_bytes(4));
mkdir($dirN, 0700);
file_put_contents($dirN.'/f.json', (new Redactor([$secreto], $fonoNumerico))->cuerpoJson('{"Telefono":56912345678}'));
ok(Redactor::buscarRemanentes($dirN, [$secreto], $fonoNumerico) === 'f.json', 'un teléfono numérico que quedó en el JSON hace fallar cerrado al detector');
unlink($dirN.'/f.json');
rmdir($dirN);
$rp = new Redactor([$secreto], $datosEmisor);
$xmlEmisor = '<Emisor><RznSoc>'.htmlspecialchars('Comercial Pérez & Hijos Limitada', ENT_XML1 | ENT_QUOTES, 'UTF-8').'</RznSoc><DirOrigen>Av. Siempre Viva 742</DirOrigen><CmnaOrigen>Rancagua</CmnaOrigen></Emisor>';
$te = $rp->texto($xmlEmisor);
ok(! str_contains($te, 'Pérez') && ! str_contains($te, 'Siempre Viva') && ! str_contains($te, 'Rancagua') && substr_count($te, '[DATO_EMISOR]') === 3, 'redacta nombre, domicilio y comuna del emisor, también con & escapado en XML');
$je = json_decode($rp->cuerpoJson(json_encode(['Encabezado' => ['Emisor' => $emisor]], JSON_UNESCAPED_UNICODE) ?: ''), true);
ok($je['Encabezado']['Emisor']['RznSoc'] === '[DATO_EMISOR]' && $je['Encabezado']['Emisor']['GiroEmis'] === '[DATO_EMISOR]' && $je['Encabezado']['Emisor']['Contacto']['Correo'] === '[DATO_EMISOR]' && $je['Encabezado']['Emisor']['Acteco'] === 620200, 'redacta los datos del emisor dentro del JSON y conserva los números');
ok($je['Encabezado']['Emisor']['RUTEmisor'] === '[RUT]', 'el RUT del emisor queda como [RUT], igual que los demás RUT');
ok($rp->texto('av. siempre viva 742') === '[DATO_EMISOR]', 'no depende de mayúsculas');
ok($rp->texto('VENTA AL POR MENOR DE FERRETERÍA') === '[DATO_EMISOR]', 'no depende de mayúsculas con tildes');
ok((new Redactor([$secreto], ['Ñuñoa']))->texto('COMUNA ÑUÑOA') === 'COMUNA [DATO_EMISOR]', 'no depende de mayúsculas con ñ');
$isoEmisor = mb_convert_encoding('<RznSoc>'.htmlspecialchars(mb_strtoupper('Comercial Pérez & Hijos Limitada', 'UTF-8'), ENT_XML1 | ENT_QUOTES, 'UTF-8').'</RznSoc>', 'ISO-8859-1', 'UTF-8');
ok($rp->cuerpo($isoEmisor, 'application/xml') === '<RznSoc>[DATO_EMISOR]</RznSoc>', 'redacta un XML en ISO-8859-1, en mayúsculas y con & escapado');
ok((new Redactor([$secreto], ['Rancagua', 'Av. Rancagua 742']))->texto('Av. Rancagua 742') === '[DATO_EMISOR]', 'redacta primero el valor más largo');
ok((new Redactor([$secreto], ['Dice "hola"']))->texto('{"a":"Dice \"hola\""') === '{"a":"[DATO_EMISOR]"', 'redacta un dato con comillas escapado como JSON dentro de un texto');
$b64 = base64_encode('<Emisor><RznSoc>Comercial Pérez &amp; Hijos Limitada</RznSoc></Emisor>');
$invalido = '{"XML":"'.$b64.'"';
$resumen = $rp->cuerpoJson($invalido);
ok($resumen === '[JSON_INVALIDO sha256='.hash('sha256', $invalido).' bytes='.strlen($invalido).']' && ! str_contains($resumen, $b64), 'un JSON inválido con un XML en base64 se guarda solo como resumen, sin el contenido');
ok((new Redactor([$secreto], ['Of. 3/B Torre Norte']))->texto('{"a":"Of. 3\/B Torre Norte","b":"OF. 3\/B TORRE NORTE"') === '{"a":"[DATO_EMISOR]","b":"[DATO_EMISOR]"', 'redacta un dato con / escapado dentro de un texto');
ok((new Redactor([$secreto], ['Pérez Ltda']))->texto('{"a":"P\u00e9rez Ltda","b":"P\u00c9REZ LTDA"') === '{"a":"[DATO_EMISOR]","b":"[DATO_EMISOR]"', 'redacta un dato con la tilde escapada como \\u, en su forma y en mayúsculas, dentro de un texto');
$fases = Redactor::datosDeLasFases('{"RznSoc":"Emisor Fase A"}', '{"RznSoc":"Emisor Fase B","Contacto":{"Correo":"b@fase.example"}}');
ok($fases === ['Emisor Fase A', 'Emisor Fase B', 'b@fase.example'], 'junta los datos de las dos fases');
ok(Redactor::datosDeLasFases('{"RznSoc":"Emisor Fase A"}', null) === ['Emisor Fase A'] && Redactor::datosDeLasFases('no es json', '{"RznSoc":"Emisor Fase B"}') === ['Emisor Fase B'], 'sin fase B o con JSON inválido aporta vacío');
ok((new Redactor([$secreto], $fases))->texto('Emisor Fase B') === '[DATO_EMISOR]', 'redacta los datos de la fase B');
ok($rp->texto('ab') === 'ab', 'ignora textos de menos de 3 caracteres');
$nfd = \Normalizer::normalize('JOSÉ MUÑOZ', \Normalizer::FORM_D);
ok($nfd !== 'JOSÉ MUÑOZ' && (new Redactor([$secreto], ['José Muñoz']))->texto('firma '.$nfd) === 'firma [DATO_EMISOR]', 'redacta un dato en NFD aunque se buscó en NFC');
ok((new Redactor([$secreto], [\Normalizer::normalize('José Muñoz', \Normalizer::FORM_D)]))->texto('firma JOSÉ MUÑOZ') === 'firma [DATO_EMISOR]', 'redacta un dato en NFC aunque se buscó en NFD');
ok((new Redactor([$secreto]))->texto('Av. Siempre Viva 742') === 'Av. Siempre Viva 742', 'sin datos del emisor no cambia nada');
$dirE = sys_get_temp_dir().'/dte-spike-emisor-'.bin2hex(random_bytes(4));
mkdir($dirE, 0700);
file_put_contents($dirE.'/f.json', 'quedó Av. Siempre Viva 742');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un dato del emisor remanente');
ok(Redactor::buscarRemanentes($dirE, [$secreto]) === null, 'sin datos del emisor se comporta como antes');
file_put_contents($dirE.'/f.json', 'quedó VENTA AL POR MENOR DE FERRETERÍA');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un remanente en mayúsculas con tildes');
file_put_contents($dirE.'/f.json', '<RznSoc>'.htmlspecialchars('Comercial Pérez & Hijos Limitada', ENT_XML1 | ENT_QUOTES, 'UTF-8').'</RznSoc>');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un remanente escapado para XML');
file_put_contents($dirE.'/f.json', '{"Corto":"ab"}');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === null, 'ignora remanentes de menos de 3 caracteres');
file_put_contents($dirE.'/f.json', '{"RznSoc":"COMERCIAL P\u00c9REZ & HIJOS LIMITADA"');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un remanente con la tilde escapada como \\u en mayúsculas');
file_put_contents($dirE.'/f.json', '{"Dir":"OF. 3\/B TORRE NORTE"}');
ok(Redactor::buscarRemanentes($dirE, [$secreto], ['Of. 3/B Torre Norte']) === 'f.json', 'encuentra un remanente con / escapado');
file_put_contents($dirE.'/f.json', '<RznSoc>Comercial P&#xE9;rez &amp; Hijos Limitada</RznSoc>');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un remanente con referencia numérica XML hexadecimal');
file_put_contents($dirE.'/f.json', '<RznSoc>COMERCIAL P&#201;REZ &amp; HIJOS LIMITADA</RznSoc>');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un remanente con referencia numérica XML decimal en mayúsculas');
file_put_contents($dirE.'/f.json', '{"ok":true}');
chmod($dirE.'/f.json', 0000);
clearstatcache();
if (is_readable($dirE.'/f.json')) {
    echo "omitido: un archivo que no se puede leer no se publica (corre como root y chmod no impide leer)\n";
} else {
    ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'un archivo que no se puede leer no se publica');
}
chmod($dirE.'/f.json', 0600);
file_put_contents($dirE.'/f.json', '{"RznSoc":"[DATO_EMISOR]"}');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === null, 'el dato ya redactado no cuenta');
file_put_contents($dirE.'/f.json', '{"Firma":"'.\Normalizer::normalize('José Muñoz', \Normalizer::FORM_D).'"}');
ok(Redactor::buscarRemanentes($dirE, [$secreto], ['José Muñoz']) === 'f.json', 'encuentra un remanente en NFD');
file_put_contents($dirE.'/f.json', '{"a":"Jose\u0301 Mun\u0303oz"');
ok(Redactor::buscarRemanentes($dirE, [$secreto], ['José Muñoz']) === 'f.json', 'encuentra un remanente en NFD escapado como \\u en un JSON inválido');
file_put_contents($dirE.'/f.json', '{"a":"JOS\u00C9 mu\u00f1oz"');
ok(Redactor::buscarRemanentes($dirE, [$secreto], ['José Muñoz']) === 'f.json', 'encuentra un remanente escapado como \\u con caja mixta entre letras no ASCII');
file_put_contents($dirE.'/f.json', json_encode(['Nota' => base64_encode('contacto: Av. Siempre Viva 742')]) ?: '');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un dato del emisor codificado en base64 dentro de un JSON válido');
file_put_contents($dirE.'/f.json', json_encode(['Nota' => base64_encode(mb_convert_encoding('<RznSoc>COMERCIAL PÉREZ &amp; HIJOS LIMITADA</RznSoc>', 'ISO-8859-1', 'UTF-8'))]) ?: '');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un dato en base64 que trae XML en ISO-8859-1');
file_put_contents($dirE.'/f.json', json_encode(['Nota' => base64_encode('nada personal aquí, solo texto')]) ?: '');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === null, 'un base64 sin datos del emisor no cuenta');
file_put_contents($dirE.'/f.json', '{"x":"'.base64_encode('Ana').'"}');
ok(base64_encode('Ana') === 'QW5h' && Redactor::buscarRemanentes($dirE, [$secreto], ['Ana']) === 'f.json', 'encuentra un dato de 3 caracteres codificado en base64 de 4');
file_put_contents($dirE.'/f.json', json_encode(['XML' => chunk_split(base64_encode('<Emisor><Relleno>'.str_repeat('x', 120).'</Relleno><DirOrigen>Av. Siempre Viva 742</DirOrigen></Emisor>'), 76, "\r\n")], JSON_PRETTY_PRINT) ?: '');
ok(Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un dato en un base64 partido en líneas dentro de un JSON');
$b64url = rtrim(strtr(base64_encode('ÿÿAv. Siempre Viva 742'), '+/', '-_'), '=');
file_put_contents($dirE.'/f.json', '{"t":"'.$b64url.'"}');
ok($b64url === 'w7_Dv0F2LiBTaWVtcHJlIFZpdmEgNzQy' && Redactor::buscarRemanentes($dirE, [$secreto], $datosEmisor) === 'f.json', 'encuentra un dato en Base64URL');
Redactor::$simularSinIntl = true;
ok(Redactor::buscarRemanentes($dirE, [$secreto], ['Otro Dato']) === '[sin-intl]', 'sin la extensión intl, el detector falla cerrado');
ok(Redactor::buscarRemanentes($dirE, [$secreto]) === null, 'sin intl y sin datos del emisor, el detector se comporta como antes');
Redactor::$simularSinIntl = false;
unlink($dirE.'/f.json');
rmdir($dirE);
```

**Pasos.** Todos se corren desde `/home/cesar/ai-worktrees/hefesto-dte-d0-r2`, de a uno y en orden. Todos van en la **misma sesión de shell**, para que `$S` del paso 0 siga definido. Si se abre una shell nueva, antes de seguir se vuelve a ejecutar `export S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.

0. Ejecutar `export S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts && test -x "$S/verificar.sh" && test -z "$(git status --porcelain --untracked-files=no)" && cmp -s .github/workflows/dte-spike-d0.yml /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/dte-spike-d0.esperado.yml`. El `cmp` comprueba que `dte-d0-ci` ya está construido: el workflow solo corre con `workflow_dispatch`, así que un push no dispara el spike. Si falla, escribir el motivo en `.superpowers/minimax/dte-redactor-datos-personales/bloqueo.md` y PARAR.
1. Agregar **solo** el bloque del test y reemplazar la línea existente del JSON inválido (las dos cosas, en `redactor_test.php`).
2. **Rojo:** `bash $S/verificar.sh dte-redactor-datos-personales 1 --rojo 'php tools/dte-spike/tests/redactor_test.php'`. Tiene que fallar porque `datosDelEmisor` no existe.
3. Implementar el contrato de `Redactor` y los dos cambios de `spike.php`.
4. Comprobar Pint y correrlo: `test "$(/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --version)" = "Pint 1.30.5" && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint tools/dte-spike/Redactor.php tools/dte-spike/spike.php tools/dte-spike/tests/redactor_test.php`.
5. Commit: `git -c core.fsmonitor=false commit --only -m "El redactor del spike DTE D0 quita los datos personales del emisor y los busca como remanentes" -- tools/dte-spike/Redactor.php tools/dte-spike/spike.php tools/dte-spike/tests/redactor_test.php`.
   - Sin variables `*_OMITIR` y sin `--no-verify`.
   - Sin `Co-Authored-By` ni ninguna atribución a una IA.
   - Si un hook falla, anotar su mensaje literal en `bloqueo.md` y PARAR.

**Verificaciones verdes**, después del commit, de a una y literales:
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'test "$(sha256sum /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-redactor-datos-personales/cableado.sh | cut -d" " -f1)" = a364103b92f840b2a47b1b05c1cd1b9c91dea1aed3b005c76f61bfd886497af1 && bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-redactor-datos-personales/cableado.sh tools/dte-spike/spike.php'`. Debe imprimir `CABLEADO_OK`. Comprueba sobre el código ya sin comentarios (`php -w`) que las tres llamadas (`datosDeLasFases` con las dos fases, el constructor y `buscarRemanentes` con `$datosEmisor`) aparecen una sola vez, y que no hay otro `new Redactor(` ni otro `buscarRemanentes(`.
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'php tools/dte-spike/tests/redactor_test.php | grep -c "^omitido:" | grep -qx 0'`: el constructor corre como usuario normal, así que el caso del archivo ilegible tiene que ejecutarse.
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'php tools/dte-spike/tests/redactor_test.php | tail -1 | grep -qxF "TODO OK" && php tools/dte-spike/tests/spike_test.php && php tools/dte-spike/tests/folio_test.php'`
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'bash /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-r6/stan-d0.sh'`. Debe imprimir `ERRORES_DTE_SPIKE=0`.
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'for f in tools/dte-spike/Redactor.php tools/dte-spike/spike.php tools/dte-spike/tests/redactor_test.php; do php -l $f || exit 1; done && /home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --test tools/dte-spike/Redactor.php tools/dte-spike/spike.php tools/dte-spike/tests/redactor_test.php'`
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "tools/dte-spike/Redactor.php tools/dte-spike/spike.php tools/dte-spike/tests/redactor_test.php " && test "$(git log -1 --format=%s)" = "El redactor del spike DTE D0 quita los datos personales del emisor y los busca como remanentes" && ! git log -1 --format=%B | grep -qiE "co-authored-by|generated with|claude|anthropic|codex|openai"'`
- `bash $S/verificar.sh dte-redactor-datos-personales 1 'F=tools/dte-spike/spike.php; grep -qxF "        \$datosEmisor = Redactor::datosDeLasFases(\$faseAEmisor, \$faseBEmisor);" $F && test "$(grep -c "datosDeLasFases" $F)" = 1 && grep -qF "new Redactor([\$faseAKey, \$faseBKey ?? '"'"''"'"'], \$datosEmisor);" $F && grep -qF "Redactor::buscarRemanentes(\$dir, [\$faseAKey, \$faseBKey ?? '"'"''"'"'], \$datosEmisor);" $F && test "$(grep -c "new Redactor(" $F)" = 1 && test "$(grep -c "Redactor::buscarRemanentes(" $F)" = 1 && test "$(grep -o "\$datosEmisor" $F | wc -l)" = 3 && grep -qF "[DATO_EMISOR]" tools/dte-spike/Redactor.php && grep -qF "// 8. datos personales del emisor" tools/dte-spike/tests/redactor_test.php && ! grep -nE "phpstan-ignore|@var [^*]*\\\$" tools/dte-spike/Redactor.php tools/dte-spike/spike.php | grep -v "@var list<string>"'`
- `bash $S/verificar.sh dte-redactor-datos-personales final 'git diff HEAD~1 HEAD | gitleaks stdin --no-banner --redact --config /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/gitleaks-default.toml'`
- `bash $S/verificar.sh dte-redactor-datos-personales final 'red-team-fuzzer . --base HEAD~1 --json | python3 -c "import json,sys; d=json.load(sys.stdin); h=[x for x in d[\"hallazgos\"] if x.get(\"severidad\")==\"ALTO\" and not (x.get(\"id\")==\"EXEC_VARIABLE\" and x.get(\"archivo\")==\"tools/dte-spike/tests/spike_test.php\" and x.get(\"linea\")==45)]; print(h); sys.exit(1 if h else 0)"'`. El único ALTO aceptado es el `EXEC_VARIABLE` conocido de `tools/dte-spike/tests/spike_test.php:45` (el `proc_open` con arreglo, aceptado desde `dte-d0-r5`). Lo comprobó el arquitecto el 9-dic: es el único ALTO que reporta. `red-team-fuzzer` es la herramienta del ecosistema que está en `/usr/local/bin/red-team-fuzzer`, fuera del repo. Antes de esta verificación se corre `command -v red-team-fuzzer`, que debe imprimir esa ruta; si no, se anota en `bloqueo.md` y se PARA.

**Reglas para el constructor:**
- `bloqueo.md` va **siempre** en `.superpowers/minimax/dte-redactor-datos-personales/bloqueo.md`, que está ignorado por git. Es la única excepción a la regla de no tocar otros archivos.
- No toca este plan ni `verificacion.txt` a mano. No toca ningún archivo fuera de los tres de la tarea.
- No hace push ni dispara workflows.
- Las llamadas a `verificar.sh` van **de a una**, nunca en paralelo.
- Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su fin, no lo toca: escribe `bloqueo.md` con la línea y PARA.

## Cierre (no lo hace el constructor)

1. **Revisión.** La construcción no la revisa Codex, porque comparte proveedor con Copilot, que criticó el plan. La revisa Claude o Gemini:
   1. `bash $S/claude-arquitecto.sh revisar dte-redactor-datos-personales` con Opus (`ARQUITECTO_CADENA=claude CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus`). **Cuenta como aprobación solo con rc=0.**
   2. **Confirmación de otra casa**, porque es zona sensible. La da agy directo, nunca por el arnés: cuenta 1 con `agy1.sh`, o cuenta 2 con `agy2.sh` y `AGY2_MODEL=gemini-*`. Se guarda en `.superpowers/minimax/dte-redactor-datos-personales/confirmacion-agy.md`. **Solo cuenta como confirmación si se cumplen las dos condiciones:**
      - la cabecera dice `casa=Google/Gemini` y, si es la cuenta 2, `modelo=gemini-…`;
      - la última línea no vacía es exactamente `VEREDICTO: APROBADO`.

      Si no se cumplen, no hay push.
2. Push:
   1. `git fetch origin spike/dte-d0 && test "$(git rev-parse origin/spike/dte-d0)" = "$(git rev-parse HEAD~1)" && cmp -s .github/workflows/dte-spike-d0.yml /home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/dte-spike-d0.esperado.yml && git diff --quiet origin/spike/dte-d0 HEAD -- .github/workflows/dte-spike-d0.yml`. Si falla, PARAR y avisar a dev-8e. Con esto el push no puede disparar el spike: en el remoto y en `HEAD`, el workflow ya solo corre con `workflow_dispatch`.
   2. `git push origin HEAD:refs/heads/spike/dte-d0`, sin `--force`.
   3. Confirmar que el push no disparó el spike: `gh run list -R Hefesto-spa/hefesto-scaffold --workflow dte-spike-d0.yml --commit "$(git rev-parse HEAD)" --json databaseId --jq length` debe dar `0`.
3. `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$(git rev-parse HEAD)" --intervalo 120` debe dar rc=0.
4. Mandar el hito a dev-8e. El PR #230 **no se fusiona**. Con esto queda cumplida la precondición «redactor de `out/`» para volver a correr el spike. La otra precondición, la protección de `dte-sandbox`, la resuelve César.

PLAN_LISTO
