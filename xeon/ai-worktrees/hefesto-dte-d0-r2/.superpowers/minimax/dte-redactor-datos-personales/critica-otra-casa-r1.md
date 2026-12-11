revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T18:11:34-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-redactor-datos-personales/plan.md
---
Revisión de [plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md) contrastada contra [Redactor.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/Redactor.php), [spike.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/spike.php), [redactor_test.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/tests/redactor_test.php), [spike_test.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/tests/spike_test.php), [folio_test.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/tests/folio_test.php) y [dte-spike-d0.yml](file:///home/cesar/.cache/agy1.BCcJt3/.github/workflows/dte-spike-d0.yml).

Todas las referencias `archivo:línea` del plan coinciden con el código actual y los comandos de verificación son sintácticamente válidos. Sin embargo, hay objeciones de **FONDO** (riesgos de fuga en zona sensible y huecos en los tests de aceptación):

### Objeciones de FONDO

1. **Riesgo de seguridad — `str_ireplace` y `stripos` son solo ASCII y filtran datos con tildes/`ñ` en distinto caso ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L57-L59)):**
   - El contrato exige `str_ireplace` en `texto()` y `stripos` en `buscarRemanentes()`. En PHP ambas funciones ignoran mayúsculas/minúsculas únicamente en ASCII.
   - En DTE chilenos (SII/OpenFactura) es habitual recibir `RznSoc`, `GiroEmis`, `DirOrigen` o `CmnaOrigen` en mayúsculas (`COMERCIAL PÉREZ & HIJOS LIMITADA`, `ÑUÑOA`, `FERRETERÍA`) aunque el secreto JSON los tenga en formato título (o viceversa). `str_ireplace('Pérez', ..., 'PÉREZ')` no reemplaza nada y `stripos('PÉREZ', 'Pérez')` devuelve `false`: el dato personal sale al artefacto y la barrera `buscarRemanentes()` no lo detecta.
   - El test de aceptación ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L101)) solo prueba ASCII puro (`'av. siempre viva 742'`) y no detecta este fallo.
   - **Cambio requerido:** usar coincidencia insensible a mayúsculas UTF-8 (`preg_replace('/'.preg_quote($v, '/').'/iu', '[DATO_EMISOR]', $s) ?? $s` en `texto()`, y `mb_stripos($contenido, $v, 0, 'UTF-8') !== false` en `buscarRemanentes()`), y agregar un caso con tildes/`ñ` en mayúsculas al test.

2. **Riesgo de seguridad — `buscarRemanentes()` no comprueba variantes escapadas para XML (`htmlspecialchars`) ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L55-L59)):**
   - `__construct()` guarda la variante `htmlspecialchars($v, ENT_XML1 | ENT_QUOTES, 'UTF-8')` para redactar entidades XML (`&amp;`, `&apos;`, `&quot;`), pero el contrato de `buscarRemanentes()` solo busca los strings crudos de `$datosPersonales` (pasados por `trim`).
   - Si un dato del emisor con `&` o comillas quedara sin redactar en un XML (p. ej. `Comercial Pérez &amp; Hijos Limitada`), `buscarRemanentes()` fallaría abierto y devolvería `null`.
   - **Cambio requerido:** aplicar la misma normalización de variantes (cruda + `htmlspecialchars(..., ENT_XML1 | ENT_QUOTES, 'UTF-8')`) en `buscarRemanentes()` y añadir una aserción en `redactor_test.php` que compruebe la detección de un remanente XML-escapado.

3. **Riesgo de seguridad — `Redactor::cuerpo()` no convierte `ISO-8859-1` a UTF-8 en respuestas `application/xml` / `text/*` ([Redactor.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/Redactor.php#L70-L72)):**
   - `redactarJson()` ya convierte XML base64 en `ISO-8859-1` (codificación estándar de los DTE del SII) a UTF-8 antes de llamar a `$this->texto()` ([Redactor.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/Redactor.php#L218-L222), [Redactor.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/Redactor.php#L235-L239)).
   - En cambio, `cuerpo()` pasa `$cuerpo` directamente a `texto()` cuando el `Content-Type` es `application/xml` o `text/*` (como puede ocurrir en `11-estado-xml`, [spike.php](file:///home/cesar/.cache/agy1.BCcJt3/tools/dte-spike/spike.php#L162-L170)). Con datos personales acentuados o con `ñ`, los bytes `ISO-8859-1` no coinciden con `$this->datosPersonales` (UTF-8); luego `fixture()` sustituye el byte inválido por `` (`JSON_INVALID_UTF8_SUBSTITUTE`) dejando el texto personal legible en `out/` (p. ej. `Comercial Prez & Hijos Limitada`) y evitando también la detección en `buscarRemanentes()`.
   - **Cambio requerido:** convertir a UTF-8 desde `ISO-8859-1` en `cuerpo()` cuando `! mb_check_encoding($cuerpo, 'UTF-8')` antes de llamar a `texto()`, y cubrirlo en el test de aceptación.

4. **Test de aceptación que no prueba lo que dice ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L108-L110)):**
   - La línea 110 (`ok(Redactor::buscarRemanentes($dirE, [$secreto]) === null, 'sin datos del emisor se comporta como antes');`) corre después de sobrescribir `f.json` con `'{"RznSoc":"[DATO_EMISOR]"}'` (ya limpio). Ese archivo da `null` con o sin `$datosEmisor`, por lo que la aserción es tautológica.
   - **Cambio requerido:** ejecutar esa aserción mientras `f.json` contiene `'quedó Av. Siempre Viva 742'` (inmediatamente después de la línea 107) para demostrar que omitir el tercer argumento no dispara el chequeo de datos personales.

5. **Huecos de cobertura en el test de aceptación frente al contrato ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L56-L59), [plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L82-L112)):**
   - **Orden por largo descendente en bytes:** ningún valor en `$emisor` es subcadena de otro; una implementación que omita ordenar pasa el test pero puede redactar parcialmente cuando un campo contiene a otro (p. ej. comuna `'Rancagua'` dentro de dirección `'Av. Rancagua 742'`).
   - **Umbral `< 3` caracteres en `buscarRemanentes()`:** `$datosEmisor` contiene `'ab'`, pero `f.json` en la línea 108 no incluye `'ab'`; si `buscarRemanentes()` omite el filtro `mb_strlen >= 3`, el test igual pasa.

### Objeciones de FORMA

1. **Orden de reemplazo en `Redactor::texto()` ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L57)):** ejecutar el bucle de `$this->datosPersonales` después de los bloques criptográficos (`CAF`, `TED`, `Signature`, `RSASK`, `PRIVATE KEY`) y `RUT_PATTERN` evita que un valor corto del emisor (p. ej. `CAF`, `TED`, `KEY`) altere delimitadores de esas regex y mantiene `RUTEmisor` normalizado como `[RUT]` igual que el resto de RUTs.
2. **Persistencia de `$S` entre pasos ([plan.md](file:///home/cesar/.cache/agy1.BCcJt3/.superpowers/minimax/dte-redactor-datos-personales/plan.md#L117)):** el paso 0 hace `export S=...`, pero si el constructor ejecuta comandos en subshells independientes, `$S` no persistirá en los pasos posteriores; conviene aclarar que se comparte sesión o definir `S` en cada invocación si se abre un shell nuevo.

CRITICA: OBJECIONES
--- rc=0
