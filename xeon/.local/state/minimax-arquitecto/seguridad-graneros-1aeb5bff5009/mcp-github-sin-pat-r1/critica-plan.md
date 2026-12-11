Ya revisé el plan contra `.mcp.json`, `tests/Pest.php`, `phpunit.xml`, `tests/bootstrap.php`, `phpstan.neon`, `.gitignore` y el candado existente `tests/Unit/AllowlistDeGitleaksTest.php`. Lo comprobé:

- **`.mcp.json` actual:** coincide con lo que el plan describe (`.mcp.json:38-51`). Los cinco servidores tienen el orden que el plan supone. Ningún `args` actual activa el detector de clave de credencial, y el único hallazgo posible es la excepción `GITHUB_PERSONAL_ACCESS_TOKEN` de `github`. El test pasaría en verde.
- **Test unitario:** `tests/Pest.php:46-48` solo liga `TestCase` a `Feature`. `phpunit.xml:24` fija `DB_DATABASE=sistema_test`, así que `tests/bootstrap.php:23` no aborta, y PHPStan solo analiza `app/` (`phpstan.neon:6-7`). Un test en PHP puro corre sin `.env`.
- **Estado limpio:** `.superpowers/` (`.gitignore:45`) y `/vendor` (`.gitignore:11`) están ignorados. El `git status --porcelain` de la tarea final no lo ensucian ni `reporte.md` ni `vendor/`.
- **Rojos:** las comillas de las mutaciones con `php -r` están bien. Las ocho dejan expuesto el mensaje que se busca, porque el orden (a)→(e) hace que la primera aserción que falla sea la esperada.

No pude comprobar `git show 3f1cd335:.mcp.json` ni el commit `155fef5c` porque no tengo shell. Los rojos con salida 98 cubren el caso de que esa premisa sea falsa.

Objeciones:

1. **`--env-file=` se cuela.** El test 3 prohíbe solo el elemento exacto `--env-file`. La forma `--env-file=/ruta/al/archivo` en un solo elemento, que docker acepta, no la detecta el test 3. Tampoco la detecta el (e) del test 2, porque `env-file` no coincide con `TOKEN|PAT|SECRET|…`. Así se puede volver a meter el token en un archivo, que es justo lo que la PR elimina.
   **Corrección:** en el test 3, `$hayEnvFile = count(array_filter($args, fn ($a) => is_string($a) && ($a === '--env-file' || str_starts_with($a, '--env-file='))) ) > 0;` con `expect($hayEnvFile)->toBeFalse('github: --env-file en args')`. Agregar un rojo 9 que mute los args de `github` con `"--env-file="."/tmp/x"` y exija ese mensaje.

2. **Fallos por `TypeError` en vez de un mensaje claro.** Con `declare(strict_types=1)`, la forma obligatoria `preg_match($regex, $clave)` lanza `TypeError` en dos casos: si una clave de `env` es numérica (`{"123": "x"}` se decodifica con clave `int`) o si un elemento de `args` no es string. Además, si `parse_url` devuelve `false` (url mal formada), leer `['query']` da un warning y no un mensaje.
   **Corrección:**
   - Escribir `(string) $clave` en (a).
   - En (e), afirmar primero `expect(is_string($arg))->toBeTrue("<servidor>: argumento no textual en args")`.
   - En (d), afirmar primero `expect($partes !== false)->toBeTrue("<servidor>: url inválida")` y después revisar `query`/`user`/`pass` con `isset($partes['…'])`.

3. **Quedan secretos de otros proveedores sin detectar.** El objetivo es que el archivo «nunca vuelva a llevar un token», pero estos casos pasan:
   - Un valor de `env` con un secreto literal que no es de GitHub bajo una clave inocente, por ejemplo `"CTX": "ctx7sk-…"`.
   - Un elemento de `args` como `"--key", "<valor>"`, donde el valor va separado.
   - Un token en el path de `url` (`/mcp/<token>`).

   **Corrección**, para que no dependa de cada proveedor:
   - Exigir `empty($servidor['env'] ?? [])` en **todos** los servidores, como ya pasa hoy con `{}` o sin `env`. Si se quiere conservar `env` con valores, agregar un cuarto detector `mcpSinToken_tieneCadenaDeAltaEntropia` (`/[A-Za-z0-9_\-]{32,}/`) aplicado a los valores de `env`, a cada elemento de `args` y al path de `url`, con su caso sintético en el test 4 (`str_repeat('a1', 20)` coincide; `'ghcr.io/github/github-mcp-server:v1.11.0'`, `'@playwright/mcp@0.0.83'` y `'chrome-devtools-mcp@1.10.1'` no).
   - En cualquiera de las dos variantes, agregar un rojo que mute `playwright.env` con `["X" => "ctx7sk-".str_repeat("a", 32)]` y exija el mensaje correspondiente.

4. **El chequeo de mensaje del rojo 2 no prueba nada.** Exige `grep -q "mcp-github-muni"`, pero cuando la aserción falla, Collision imprime el fragmento de código fuente alrededor de la línea, y esa línea contiene el literal `toBe('mcp-github-muni')`. El grep acertaría aunque fallara otra aserción cercana.
   **Corrección:** exigir `grep -q "Failed asserting that two strings are identical"` y `grep -qF "+'docker'"` (la línea `actual` del diff). Eso solo sale de la comparación de `command`.

CRITICA: OBJECIONES
