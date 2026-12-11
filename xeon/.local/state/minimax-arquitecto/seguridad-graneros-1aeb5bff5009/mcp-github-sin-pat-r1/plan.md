# Plan: mcp-github-sin-pat-r1 — candado para que `.mcp.json` nunca vuelva a llevar un token (PR #431)

Worktree `/home/cesar/ai-worktrees/mcp-wrapper/seguridad-graneros`. Rama `chore/claude-mcp-github-wrapper-20261206`
(HEAD `1da7fb91`, base `3f1cd335`), la de la PR #431 a `develop`. **Zona sensible** (manejo de credenciales): la
aprobación de Opus (cadena `claude`, fijada por César para el barrido del 10-dic, no la `copilot→…` por omisión) queda provisional hasta la confirmación de Gemini (agy cuenta 2). El merge lo hace el arquitecto.

## Datos de cliente: no

## Diagnóstico

1. **Qué cambia la PR #431.** Un solo commit (`1da7fb91`) que solo toca `.mcp.json`: el servidor `github` dejaba de
   leer el PAT desde la variable `GH_PAT_MUNI` (`origin/develop:.mcp.json:52`,
   `"GITHUB_PERSONAL_ACCESS_TOKEN": "${GH_PAT_MUNI}"`, alimentada por `.envrc`, ignorado en `.gitignore:108`) porque
   ese PAT fue revocado. Ahora lo lanza el envoltorio `mcp-github-muni` (`/home/cesar/bin/mcp-github-muni`, fuera del
   repo, en el `PATH` por `~/.profile:20-21`), que saca el token de `gh auth token --user muni-graneros` en el momento y
   hace `exec "$@"` del `docker run ... -e GITHUB_PERSONAL_ACCESS_TOKEN -e GITHUB_READ_ONLY=1
   ghcr.io/github/github-mcp-server:v1.11.0` original. El token ya no vive en ningún archivo.
2. **Por qué la CI de la PR está roja.** Solo falla `Pest + Vitest (4/8)` (run 47690614378, 6-dic):
   `Tests\Feature\Publico\TextosDeLaConsultaTest > el registro de cambios explica el canje y su ajuste en el panel`.
   No lo causa `.mcp.json`: el test leía una ventana fija de 6.000 caracteres de `CHANGELOG.md` y la entrada del canje
   quedó fuera; el mismo shard falló en `develop` (`3f1cd335`, la base de esta rama). Lo arregló `155fef5c`
   («test(changelog): la ventana del registro de cambios no corta la entrada del canje», 10-dic) en `develop`
   (`tests/Feature/Publico/TextosDeLaConsultaTest.php:25-37` en `origin/develop`). La rama está 9 commits atrás de
   `develop`; el `update-branch` que hace el arquitecto tras la aprobación trae el arreglo. Este plan no lo toca.
3. **Lo que falta en la PR.** Ningún test impide que `.mcp.json` vuelva a interpolar un token (`${GH_PAT_...}`) o a
   declararlo en un bloque `env`. Es una regresión de seguridad plausible (otro asistente que «arregla» el MCP copiando
   la forma vieja) y el repo ya tiene candados de configuración de este estilo en `tests/Unit/`
   (p. ej. `tests/Unit/AllowlistDeGitleaksTest.php`), que son PHP puro sin `TestCase` (`tests/Pest.php:48` liga
   `TestCase` solo a `Feature`).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es un test de configuración de un archivo JSON.

## Reglas para el constructor

- Trabajas en la rama `chore/claude-mcp-github-wrapper-20261206` (ya activa). No cambies de rama, no hagas push, no
  abras PR, no hagas merge, no hagas `update-branch` ni merges de `develop`: lo hace el arquitecto.
- Sin Docker y sin `carga-segura`. `COMPOSER_AUTH` ya viene en tu entorno: no lo imprimas ni lo escribas en ningún
  archivo.
- Registra cada verificación SOLO con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh
  mcp-github-sin-pat-r1 <N|final> [--rojo] '<comando>'`. Nunca edites ni trunques `verificacion.txt`. Si `verificar.sh`
  sale 65 o 75, escribe `bloqueo.md` en este directorio y para.
- Commits en español con `git commit --only -- <rutas>`. Sin `--no-verify`, sin `core.hooksPath=/dev/null`, sin
  variables `*_OMITIR`, sin `SKIP_PREPUSH`, sin `Co-Authored-By` ni atribución a una IA. Si un hook rechaza el commit,
  guarda su salida en `bloqueo.md` y para; nunca reformatees a ciegas ni saltes el hook (Pint sí puedes correrlo sobre
  el archivo nuevo si el hook lo pide: `vendor/bin/pint tests/Unit/McpSinTokenEnArchivoTest.php`).
- **No modifiques `.mcp.json`** ni ningún otro archivo distinto del test nuevo.
- Si un comando o un test del plan resulta contradictorio con lo que ves, para y escribe `bloqueo.md` con el comando,
  la salida y el motivo. No adaptes el plan. No corras `claude-arquitecto.sh`. No edites este plan.

## Tarea 0 — Dependencias para correr Pest en local

`vendor/` no existe en este worktree. El arquitecto midió el host antes de sellar (10-dic): `php -v` → 8.4.28 y
`composer check-platform-reqs --lock` → rc=0, todas las extensiones `success`. Igual, antes de instalar, comprueba la plataforma:
`php -r 'exit(PHP_VERSION_ID >= 80400 ? 0 : 1);' && composer check-platform-reqs --lock`. Si falla, escribe
`bloqueo.md` y para. Después corre `composer install --no-interaction --no-progress --no-scripts` (respeta
`composer.lock`). **Prohibido** `composer update`, `--ignore-platform-req*` y cambiar `composer.json`/`composer.lock`.
No se commitea nada: `vendor/` está ignorado. Si falla por autenticación o red, escribe `bloqueo.md` con la salida (sin
el token) y para.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 0 'php -r "exit(PHP_VERSION_ID >= 80400 ? 0 : 1);" && composer check-platform-reqs --lock && test -x vendor/bin/pest && git diff --quiet -- composer.json composer.lock'
```

Salida esperada: `exit=0`.

## Tarea 1 — Candado `tests/Unit/McpSinTokenEnArchivoTest.php`

Archivo nuevo, PHP puro con `declare(strict_types=1);`, sin `TestCase` ni base de datos, con un docblock corto en
español (qué protege y por qué: el PAT revocado del 6-dic y el envoltorio `mcp-github-muni`, que saca el token de
`gh auth token --user muni-graneros`). **Sin rutas de `/home`** ni nombres de máquina en el archivo. Lee
`dirname(__DIR__, 2).'/.mcp.json'` con `json_decode(..., true, 512, JSON_THROW_ON_ERROR)`.

Los detectores son **exactamente tres funciones globales con nombre** del mismo archivo (sin closures en variables, que
no se ven dentro de `it()` sin `use`), envueltas en `if (! function_exists(...))`:
`mcpSinToken_esClaveDeCredencial(string $texto): bool`, `mcpSinToken_tieneInterpolacion(string $texto): bool` y
`mcpSinToken_tieneLiteralDeToken(string $texto): bool`. Cada regex se escribe **una sola vez**, dentro de su función, y
los tests 2, 3 y 4 llaman a esas funciones (ninguna regex aparece dos veces en el archivo):

- **Clave de credencial** — `/TOKEN|(?<![A-Za-z])PAT(?![A-Za-z])|SECRET|PASSWORD|API[-_]?KEY|CREDENTIAL/i`. Con el
  lookaround, `GH_PAT_MUNI` y `PAT` caen y `PATH`, `NODE_PATH` o `PLAYWRIGHT_BROWSERS_PATH` no.
- **Interpolación de variable** — `/\$\{|\$[A-Za-z_]/`. Hoy `.mcp.json` no interpola nada, así que cualquier `${…}`
  o `$NOMBRE` (sea cual sea el nombre: `${GH_MUNI}`, `${CTX7}`) es hallazgo; un token no puede colarse con un nombre
  de variable inocente.
- **Literal con forma de token de GitHub** — `/\b(ghp|gho|ghu|ghs|ghr)_[A-Za-z0-9]{20,}\b|\bgithub_pat_[A-Za-z0-9_]{20,}\b/`.

**Tests de aceptación** (los cuatro en el mismo archivo, con estos nombres exactos):

- `it('el .mcp.json es JSON válido y declara el servidor de GitHub')`: decodifica sin excepción y
  `$config['mcpServers']['github']` existe y es un arreglo.
- `it('ningún servidor MCP lleva un token en el archivo')`: para **cada** servidor `$nombre` de `mcpServers`, **en el
  orden del archivo, y dentro de cada servidor en este orden: (a), (a2), (b), (c), (d), (e)**: (a) si
  tiene `env`, ninguna de sus claves (convertidas con `(string) $clave`) coincide con el detector de clave de credencial;
  (a2) `env` no existe o está vacío (`expect(empty($servidor['env'] ?? []))->toBeTrue("<servidor>: env no vacío")`):
  ningún servidor necesita hoy valores en `env`, así que un secreto bajo una clave inocente tampoco pasa; (b) el servidor re-serializado con
  `json_encode($servidor, JSON_UNESCAPED_SLASHES)` no coincide con el detector de interpolación ni con el de literal de
  token; (c) si tiene `headers`, está vacío
  (`expect(empty($servidor['headers'] ?? []))->toBeTrue("<servidor>: headers no vacío")`); (d) si tiene `url`, primero `expect($partes !== false)->toBeTrue("<servidor>: url inválida")` y después
  `parse_url` no devuelve `query`, `user` ni `pass` (con `isset($partes['…'])`)
  (mensaje `"<servidor>: credencial en url"`); (e) cada elemento de `args` es texto (`expect(is_string($arg))->toBeTrue("<servidor>: argumento no textual en args")`)
  y ninguno coincide (la única excepción es el
  elemento exacto `'GITHUB_PERSONAL_ACCESS_TOKEN'` **y solo en el servidor `github`**) con el detector de clave de credencial (mensaje
  `"<servidor>: credencial en args"`). El mensaje de falla dice solo el nombre del servidor y el tipo de hallazgo («clave de credencial en env: <clave>»,
  «interpolación de variable», «literal con forma de token de GitHub»); **nunca** imprime el texto encontrado ni el
  valor. **Forma obligatoria de las aserciones**: `expect(preg_match($regex, $texto) === 1)->toBeFalse("<servidor>: <tipo>")`
  y `expect((bool) preg_match($regex, $clave))->toBeFalse("<servidor>: clave de credencial en env: <clave>")`.
  **Prohibido** `toMatch`, `toContain`, `toBe` o `toEqual` sobre el texto del servidor o sobre un valor de `env`/`headers`:
  Pest imprimiría el texto (y el posible secreto) en el log de la CI.
- `it('el servidor de GitHub toma el token de gh y queda en solo lectura')`: `github.command === 'mcp-github-muni'`;
  `github.args[0] === 'docker'`; `github.args` contiene la secuencia `'-e', 'GITHUB_READ_ONLY=1'` (dos elementos
  consecutivos) y una imagen que empieza por `ghcr.io/github/github-mcp-server:v` (versión fijada, no `latest`); contiene el elemento
  exacto `'GITHUB_PERSONAL_ACCESS_TOKEN'` (el nombre, que docker toma del entorno) y ningún elemento empieza por
  `GITHUB_PERSONAL_ACCESS_TOKEN=`, ni es `--env-file`, ni empieza por `--env-file=`
  (`expect($hayEnvFile)->toBeFalse('github: --env-file en args')`); y
  `github` no tiene clave `env` o, si la tiene, está vacía. **La primera aserción del test es `expect($github['command'] ?? null)->toBe('mcp-github-muni')`**; el resto son
  **booleanas con mensaje fijo**
  (`expect(empty($github['env'] ?? []))->toBeTrue('github: env no vacío')`,
  `expect(in_array('GITHUB_PERSONAL_ACCESS_TOKEN', $args, true))->toBeTrue('github: falta el nombre de la variable')`,
  `expect($hayAsignacion)->toBeFalse('github: GITHUB_PERSONAL_ACCESS_TOKEN= en args')`, etc.). **Prohibido** `toBe`,
  `toEqual`, `toContain` o `toMatchArray` sobre `env` o `args`; `command` sí puede compararse con
  `toBe('mcp-github-muni')`.
- `it('los detectores reconocen tokens y no confunden PATH')`: con entradas sintéticas armadas **por concatenación,
  nunca como literal** (un literal `ghp_…` dispararía gitleaks y el push protection): `'ghp_'.str_repeat('A', 36)` y
  `'github_pat_'.str_repeat('A', 30)` → el detector de literal coincide; `'${GH_'.'PAT_MUNI}'`, `'$'.'{GH_MUNI}'` y `'$'.'GH_MUNI'` → el de
  interpolación coincide; `'ghcr.io/github/github-mcp-server:v1.11.0'` y `'GITHUB_READ_ONLY=1'` → el de interpolación
  no coincide; las claves `GITHUB_PERSONAL_ACCESS_TOKEN` y `GH_PAT_MUNI` →
  el de clave coincide; `PATH`, `NODE_PATH` y `PLAYWRIGHT_BROWSERS_PATH` → el de clave no coincide; `'--api-'.'key=x'` → el de clave coincide; `'--autoConnect'` → el de clave no coincide.

**Verificación**

Rojo — con el `.mcp.json` de `develop` (`3f1cd335`, el que interpola `${GH_PAT_MUNI}`), después de escribir el test y
antes de commitear. Cada comando restaura `.mcp.json` y, si la restauración falla, sale con 99 (no cuenta como rojo
válido; si ves 99, escribe `bloqueo.md` y para).

Control (debe salir 0 aun con el archivo viejo: el test 1 no depende del token):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 'git show 3f1cd335:.mcp.json > .mcp.json; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="declara el servidor de GitHub" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -qE "Tests:\s+1 passed" || exit 98; exit $rc'
```

Rojos. Cada uno captura la salida de Pest y exige el mensaje de la aserción esperada: si el test falla por otra causa
(`Error`, `TypeError`, filtro mal escrito) el comando sale con 98, que también es bloqueo (`bloqueo.md` y paras).

1. Archivo viejo, test 2 (la clave `GITHUB_PERSONAL_ACCESS_TOKEN` en `env` del servidor `github`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'git show 3f1cd335:.mcp.json > .mcp.json; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "github: clave de credencial en env" || exit 98; exit $rc'
```

2. Archivo viejo, test 3 (`command` es `docker`, no `mcp-github-muni`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'git show 3f1cd335:.mcp.json > .mcp.json; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="toma el token de gh" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "Failed asserting" || exit 98; printf "%s\n" "$out" | grep -q "Failed asserting that two strings are identical" || exit 98; printf "%s\n" "$out" | grep -qE "(Type)?Error:" && exit 98; exit $rc'
```

3. Mutación del archivo actual: se agrega `GITHUB_PERSONAL_ACCESS_TOKEN=${GH_MUNI}` a los `args` del servidor `github`
   (generado con `php -r` y concatenación, sin escribir el literal en el plan ni en el repo):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); array_splice($c["mcpServers"]["github"]["args"],1,0,["-e","GITHUB_PERSONAL_ACCESS_TOKEN=$"."{GH_MUNI}"]); file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "github: interpolación de variable" || exit 98; exit $rc'
```

4. Mutación: literal con forma de token en los `args` de `playwright`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["playwright"]["args"][]="ghp_".str_repeat("A",36); file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "playwright: literal con forma de token de GitHub" || exit 98; exit $rc'
```

5. Mutación: credencial en la `url` de `context7`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["context7"]["url"]="https://mcp.context7.com/mcp?k"."ey=x"; file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "context7: credencial en url" || exit 98; exit $rc'
```

6. Mutación: `headers` en `context7`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["context7"]["headers"]=["X-Trace"=>"1"]; file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "context7: headers no vacío" || exit 98; exit $rc'
```

7. Mutación: argumento con forma de credencial en `chrome-devtools`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["chrome-devtools"]["args"][]="--api-"."key=x"; file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "chrome-devtools: credencial en args" || exit 98; exit $rc'
```

8. Mutación: el nombre `GITHUB_PERSONAL_ACCESS_TOKEN` en los `args` de `playwright` (la excepción vale solo para `github`).

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["playwright"]["args"][]="GITHUB_PERSONAL_"."ACCESS_TOKEN"; file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "playwright: credencial en args" || exit 98; exit $rc'
```

9. Mutación: `--env-file=` en los `args` de `github`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["github"]["args"][]="--env-file="."/tmp/x"; file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="toma el token de gh" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "github: --env-file en args" || exit 98; exit $rc'
```

10. Mutación: un secreto bajo una clave inocente en `env` de `playwright`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 --rojo 'php -r '"'"'$f=".mcp.json"; $c=json_decode(file_get_contents($f),true,512,JSON_THROW_ON_ERROR); $c["mcpServers"]["playwright"]["env"]=["X"=>"ctx7sk-".str_repeat("a",32)]; file_put_contents($f,json_encode($c,JSON_PRETTY_PRINT|JSON_UNESCAPED_SLASHES)."\n");'"'"'; out=$(vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php --filter="ningún servidor MCP" 2>&1); rc=$?; git checkout HEAD -- .mcp.json || exit 99; git diff --quiet HEAD -- .mcp.json || exit 99; printf "%s\n" "$out" | grep -q "playwright: env no vacío" || exit 98; exit $rc'
```

Salida esperada de los diez: distinta de 0, de 98 y de 99.

Verde — con el `.mcp.json` de la rama:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 1 'set -o pipefail; git diff --quiet HEAD -- .mcp.json && vendor/bin/pest --colors=never tests/Unit/McpSinTokenEnArchivoTest.php 2>&1 | tee /dev/stderr | grep -qE "Tests:\s+4 passed \("'
```

Salida esperada: `exit=0`, `Tests: 4 passed`.

**Commit**: `git commit --only -- tests/Unit/McpSinTokenEnArchivoTest.php` con el mensaje
«test(mcp): candado para que .mcp.json no vuelva a llevar un token».

## Tarea final — Escáneres y estado limpio

1. Comprueba que no queda nada sin commitear fuera de `vendor/` (ignorado).
2. Corre los dos escáneres con `verificar.sh`. Si uno sale distinto de 0, anota en `reporte.md` la salida literal y si
   el hallazgo cae en `tests/Unit/McpSinTokenEnArchivoTest.php`. **Solo un hallazgo en ese archivo es bloqueo**
   (`bloqueo.md` y paras); un hallazgo en otro archivo (preexistente de la rama o de `develop`) lo decide el arquitecto y
   tú sigues con el resto de la verificación. Si el hallazgo en el test nuevo apunta **solo** a las líneas de los
   detectores (las regex) o a las entradas armadas por concatenación (`'ghp_'.str_repeat(…)`), anótalo en
   `reporte.md` con archivo:línea y regla, y sigue; solo bloquea un literal completo con forma de token.
3. Escribe `.superpowers/minimax/mcp-github-sin-pat-r1/reporte.md` (commit, salidas, desvíos). No lo commitees.

**Verificación**

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 final 'test -z "$(git status --porcelain)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 final 'universal-pattern-detector --with-semgrep .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mcp-github-sin-pat-r1 final 'test "$(git diff --name-only 1da7fb91 HEAD)" = "tests/Unit/McpSinTokenEnArchivoTest.php" && test "$(git rev-list --count 1da7fb91..HEAD)" = 1'
```

Salida esperada: `exit=0` en el 1.º y el 4.º; los escáneres según el punto 2.

**Después del constructor (lo hace el arquitecto):** `revisar` con Opus (cadena `ARQUITECTO_CADENA=claude` fijada por César para el barrido del 10-dic), confirmación de Gemini por agy cuenta 2 con `--model gemini-…` explícito (zona sensible: otra casa), push, `update-branch`
de la PR #431 (trae `155fef5c`, el arreglo del shard 4/8), y `ci-github.sh` sobre el SHA resultante. Sin CI verde no
hay merge.

## Fuera de alcance

- Cambiar `.mcp.json`, el envoltorio `/home/cesar/bin/mcp-github-muni` o los otros 22 repos que usan el mismo patrón.
- `TextosDeLaConsultaTest` y el shard 4/8: los arregla `155fef5c` en `develop`.
- Acotar los permisos del token de `gh` (es el token completo de la cuenta; la mitigación vigente es
  `GITHUB_READ_ONLY=1` en el servidor MCP). Queda anotado para César.
- `composer update`, `vendor/` en el commit, cualquier cosa sobre `main`.

## Respuesta a la crítica de la ronda 1

Aplicadas 1-7 (lookaround para `PATH`, rojo por test con `--filter` y salida 99 si falla la restauración, 4.º test de
detectores con entradas por concatenación, conteo `Tests: 4 passed`, chequeo de plataforma antes de `composer install`,
comprobaciones de texto por servidor sin imprimir el hallazgo, criterio para hallazgos ajenos de los escáneres). La 8
no aplica: la cadena de revisión de este barrido la fijó César el 10-dic (`ARQUITECTO_CADENA=claude` con Opus, y
confirmación de Gemini por agy cuenta 2 en zona sensible); queda escrito en la cabecera.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (logs en `/tmp/claude-1000/s/077576683779/scratchpad/seg-prs/sellar-431-{1..5}.log`). De la
5.ª se aplicaron: 1 (`--env-file=` y rojo 9), 2 (`(string) $clave`, `args` no textual, `url` inválida), 3 en su variante
simple (`env` vacío en todos los servidores, (a2), y rojo 10) y 4 (el rojo 2 exige «Failed asserting that two strings
are identical», que solo sale de la comparación de `command`; el resto de aserciones son booleanas). Queda **menor y
fuera de alcance**: un valor separado tras `--key` en `args` y un token en el path de una `url` (exigiría un detector de
entropía con falsos positivos sobre nombres de paquetes versionados). Ninguna objeción pendiente es de seguridad del
cambio de la PR (que solo cambia `.mcp.json` y ya quita el token del archivo) ni hace un test imposible o trivial.

## Respuesta a la crítica de la ronda 4

Aplicadas las 6: cinco rojos más por mutación (literal, `url`, `headers`, `args`, y el nombre de la variable fuera de
`github`) con su mensaje exigido; mensaje fijo de (c); tres funciones globales con nombre, cada regex una sola vez;
excepción de (e) solo para `github`; primera aserción del test 3 sobre `command` y el rojo 2 exige `mcp-github-muni`;
docblock sin rutas de `/home`.

## Respuesta a la crítica de la ronda 3

Aplicadas las 4: aserciones booleanas con mensaje fijo también en el test 3; orden de evaluación fijado ((a)→(e), en el
orden del archivo). El arquitecto confirmó `3f1cd335:.mcp.json`: antes de `github` están `laravel-boost`, `context7`
(`url` sin query ni usuario), `playwright` y `chrome-devtools` (`env: {}`), sin `$`, sin `headers` y sin argumentos con
forma de credencial, así que el primer mensaje del rojo 1 es el de `github` (a). Control con `Tests: 1 passed`.
Comprobaciones (d) `url` sin credencial y (e) `args` sin credencial, con `API[-_]?KEY`, y sus casos sintéticos.

## Respuesta a la crítica de la ronda 2

Aplicadas las 7: interpolación de cualquier variable (`${` o `$letra`) y `headers` vacío; `GITHUB_PERSONAL_ACCESS_TOKEN`
solo como nombre en `args`, sin `=` ni `--env-file`; forma obligatoria de las aserciones sin imprimir el texto; rojos
que exigen el mensaje esperado (98 si no); plataforma medida por el arquitecto (PHP 8.4.28, `check-platform-reqs` rc=0);
criterio para hallazgos de los escáneres sobre las regex del propio test; `pipefail` en el verde; rojo por mutación del
archivo actual. Fuera de alcance: el token clásico de 40 hex (choca con SHA de git fijados en el archivo).

PLAN_LISTO
