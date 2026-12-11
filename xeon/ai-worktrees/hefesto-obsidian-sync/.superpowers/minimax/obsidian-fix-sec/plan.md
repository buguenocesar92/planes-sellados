# Plan obsidian-fix-sec: endurecer Inventario y Sanitizador de `obsidian:sync`

Rama `feature/obsidian-fix-sec` (sale de `feature/obsidian-sync`). Worktree `/home/cesar/ai-worktrees/hefesto-obsidian-fix-sec`.
Objetivo: cerrar cinco fallas de seguridad del generador de fichas de la bóveda Obsidian: RCE por lazy fetch de git,
fuga del cuerpo de una llave privada, patrones de secretos/PII que faltan, UTF-8 inválido que vacía el texto y anula la
auditoría, y marcadores `HEFESTO:AUTO` inyectables que rompen la idempotencia del escritor.

## Diagnóstico

Verificado leyendo el código en el HEAD `3671648`.

1. **RCE por lazy fetch** — `generador/Obsidian/Inventario.php:266-272` (`git()`): el `Process` se lanza con
   `-c core.fsmonitor=false -c core.hooksPath=/dev/null -c log.showSignature=false` y el entorno
   `GIT_TERMINAL_PROMPT/GIT_OPTIONAL_LOCKS/GIT_CONFIG_NOSYSTEM`, pero **sin** `GIT_NO_LAZY_FETCH=1` ni
   `protocol.allow=never`. Un `.git` hostil con `core.repositoryformatversion=1`, `extensions.partialClone=origin`,
   `remote.origin.promisor=true`, una URL `ssh://` y `core.sshCommand=<cmd>`, al que se le borra el objeto del commit de
   HEAD, ejecuta `<cmd>` en `git log -1` (`Inventario.php:155`). Reproducido a mano con git 2.53.0: sin protección se
   crea la marca; con `GIT_NO_LAZY_FETCH=1 -c protocol.allow=never` no. Además Symfony Process hereda el entorno del
   padre (`vendor/symfony/process/Process.php:1738-1745`, `getDefaultEnv`): un `GIT_DIR`/`GIT_WORK_TREE`/`GIT_CONFIG_*`
   del proceso padre redirige o reconfigura el git del inventario (el test de GIT_DIR lo demuestra: hoy la ficha de
   `app-propia` sale con el asunto del repo ajeno). En Symfony Process una variable se anula pasando `false`.
2. **Cuerpo de llave privada** — `Inventario.php:428-456` (`primerParrafo`): la lista de prefijos de `:443` descarta la
   línea ```` ``` ```` y `-----BEGIN`/`-----END` (prefijo `---`), pero las líneas base64 del cuerpo no tienen prefijo y se
   juntan como «primer párrafo». El patrón `llave_privada` de `Sanitizador.php:16` exige `-----BEGIN`, así que el cuerpo
   pasa entero a `## Propósito`. `reglas()` (`Inventario.php:493-500`) ya lleva el estado `$enBloqueDeCodigo`;
   `primerParrafo` no.
3. **Patrones faltantes** — `generador/Obsidian/Sanitizador.php:15-24` (`PATRONES`, usado por `limpiar` `:26-37` y
   `hallazgos` `:40-59`): no hay JWT, `sk_/rk_ live/test`, `AIza`, `glpat-`, `xox[a-z]-` (solo `[baprs]`), token de bot
   de Telegram, `Bearer`, `ASIA`; `rut` (`:22`) exige guion; `telefono` (`:23`) exige `56`; `credencial` (`:19`) exige un
   valor sin espacios de 8+ (con `password = "con espacios"` no redacta nada); `dsn` (`:18`) corta en el primer `@`
   (`user:p@ss@host` deja `ss` fuera de la redacción).
4. **UTF-8 inválido** — `Sanitizador.php:19` (`credencial`, flag `/u`): con bytes inválidos `preg_replace_callback`
   devuelve `null`, el `(string)` de `:29` lo vuelve `''` y `limpiar()` borra todo el texto. En `hallazgos()` `:45`
   `preg_match_all` devuelve `false`, `false < 1` es verdadero y el patrón se salta: la auditoría no ve la credencial.
   `Inventario::unaLinea` (`:518-521`, `/u`) tiene el mismo efecto aguas abajo.
5. **Marcadores** — `EscritorDeBoveda.php:16,18` define `<!-- HEFESTO:AUTO-START -->` / `<!-- HEFESTO:AUTO-END -->`.
   `RenderizadorDeFicha.php:57,97` escribe el propósito y el asunto del commit dentro del bloque. Un asunto o un README con
   el marcador deja dos INICIO/FIN en la ficha: la segunda corrida `--apply` reporta `actualizar=1` (verificado con el test).
   `Sanitizador::limpiar` es el punto común por el que pasan propósito, asunto, descripción, reglas y metadatos del
   scaffold: neutralizar ahí `<!--` y `-->` cierra la inyección sin tocar el escritor (que está fuera de alcance: lo toca
   otro carril).

Verificación del rojo (hecha por el arquitecto antes de sellar): copiando el adjunto a `tests/` contra el HEAD actual,
`php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncSeguridadTest.php` da **20 failed**, cada uno por su
causa (marca RCE creada, asunto ajeno, cuerpo base64 en la ficha, tokens sin redactar, `''` con UTF-8 inválido,
`<!--` presente, `actualizar=1`). El control positivo del test de RCE demuestra que el fixture es hostil de verdad.
El aviso `WARN ... .env` de pest es del entorno (no hay `.env` en el worktree), no del test.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa (variables de entorno, un estado de bloque de
  código, regex en una tabla existente y una normalización previa); la tabla `PATRONES` ya es la estructura adecuada y no
  hay acoplamiento probado que justificar.

## Reglas para el constructor

- Archivos de producción permitidos: **solo** `generador/Obsidian/Inventario.php` y `generador/Obsidian/Sanitizador.php`.
- Test: `tests/Generador/ObsidianSyncSeguridadTest.php` es **copia literal** del adjunto
  `.superpowers/minimax/obsidian-fix-sec/ObsidianSyncSeguridadTest.php.txt` (`cp`, sin editar; se verifica con `cmp`).
  No modificar ningún otro test. Los tests existentes `tests/Generador/ObsidianSync*.php` deben seguir verdes.
- No tocar la skill, `.superpowers/` (salvo `verificacion.txt` vía `verificar.sh`), ni EscritorDeBoveda,
  SincronizadorDeBoveda, Resultado, ComandoObsidianSync, SincronizacionAutomatica, Clasificador, FuenteGithubGh.
- Commits en español, uno por tarea, con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`.
  Sin `Co-Authored-By` ni atribución a IA. Sin push.
- Registrar cada verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh obsidian-fix-sec <N|final> [--rojo] '<cmd>'`.

## Tarea 1 — git del inventario sin lazy fetch ni entorno heredado

Archivos: `tests/Generador/ObsidianSyncSeguridadTest.php` (copia literal del adjunto), `generador/Obsidian/Inventario.php`.

1. `cp .superpowers/minimax/obsidian-fix-sec/ObsidianSyncSeguridadTest.php.txt tests/Generador/ObsidianSyncSeguridadTest.php`
2. Rojo: `verificar.sh obsidian-fix-sec 1 --rojo "php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncSeguridadTest.php --filter='hostil|GIT_DIR'"`
3. En `Inventario::git()` (`:266-272`), el comando y el entorno quedan exactamente así (el orden de `-c` da igual):

```php
$proceso = new Process(
    ['git', '-c', 'core.fsmonitor=false', '-c', 'core.hooksPath=/dev/null', '-c', 'log.showSignature=false', '-c', 'protocol.allow=never', '-C', $dir, ...$args],
    null,
    [
        'GIT_TERMINAL_PROMPT' => '0',
        'GIT_OPTIONAL_LOCKS' => '0',
        'GIT_CONFIG_NOSYSTEM' => '1',
        'GIT_NO_LAZY_FETCH' => '1',
        // Symfony Process hereda el entorno del padre: `false` anula la variable en el hijo.
        'GIT_DIR' => false,
        'GIT_WORK_TREE' => false,
        'GIT_INDEX_FILE' => false,
        'GIT_COMMON_DIR' => false,
        'GIT_OBJECT_DIRECTORY' => false,
        'GIT_ALTERNATE_OBJECT_DIRECTORIES' => false,
        'GIT_CONFIG' => false,
        'GIT_CONFIG_PARAMETERS' => false,
        'GIT_CONFIG_COUNT' => false,
        'GIT_SSH' => false,
        'GIT_SSH_COMMAND' => false,
    ],
);
```

   Actualizar el docblock de la clase (`:13-16`) para mencionar que git corre sin lazy fetch, sin transportes y sin
   entorno git heredado. Si PHPStan se queja del tipo del array de entorno, anotar `/** @var array<string, string|false> $entorno */`.
4. Verde: `verificar.sh obsidian-fix-sec 1 "php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncSeguridadTest.php --filter='hostil|GIT_DIR'"` → `2 passed`.
5. Commit: test + Inventario.php, mensaje p. ej. «fix(obsidian): git del inventario sin lazy fetch ni entorno heredado».

Criterios: la marca RCE no aparece tras `obsidian:sync`; el control positivo (git sin protección) sí la crea; con
`GIT_DIR` del padre apuntando a otro repo, la ficha muestra el asunto propio.

## Tarea 2 — el propósito salta bloques de código y red de seguridad base64/hex

Archivos: `generador/Obsidian/Inventario.php`, `generador/Obsidian/Sanitizador.php`.

1. Rojo: `verificar.sh obsidian-fix-sec 2 --rojo "php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncSeguridadTest.php --filter='bloques de código|red de seguridad'"`
2. `Inventario::primerParrafo` (`:428-456`): llevar un estado `$enBloque` como `reglas()`. Una línea cuyo `trim` empieza
   con ```` ``` ```` (o `~~~`) alterna el estado y se salta; mientras `$enBloque` es verdadero toda línea se salta
   (incluidas las vacías, que **no** cierran el párrafo). Si se abre un bloque con el párrafo ya iniciado, el párrafo
   termina ahí (igual que hoy con los demás prefijos). Quitar ```` ``` ```` de la lista de prefijos de `:443` (lo cubre el
   estado).
3. `Sanitizador::PATRONES`: añadir **al final** (lo menos específico va último) el tipo `secreto_codificado`:

```php
'secreto_codificado' => '/(?<![A-Za-z0-9+\/=])(?=[A-Za-z0-9+\/]*\d)(?=[A-Za-z0-9+\/]*[A-Za-z])[A-Za-z0-9+\/]{40,}={0,2}(?![A-Za-z0-9+\/=])/',
```

   (Base64 o hex continuo de 40+ sin espacios, con al menos un dígito y una letra; `-`, `_`, `.` y `~` cortan la cadena,
   así que rutas como `~/Dev/personal/hefesto-scaffold` y versiones no se tocan.)
4. Verde: mismo filtro sin `--rojo` → `2 passed`. Además `php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php` verde.
5. Commit: «fix(obsidian): el propósito salta bloques de código y se redactan cadenas codificadas largas».

## Tarea 3 — patrones de secretos y PII que faltaban

Archivo: `generador/Obsidian/Sanitizador.php`.

1. Rojo: `verificar.sh obsidian-fix-sec 3 --rojo "php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncSeguridadTest.php --filter='tokens de proveedores|RUT sin guion|teléfono|contraseña entre comillas|DSN'"`
2. Patrones (prototipados por el arquitecto contra los casos del test; se pueden ajustar si el test sigue verde y la
   semántica es la misma). El orden de `PATRONES` se conserva: llave_privada, token, dsn, credencial, correo, ip_privada,
   rut, telefono, secreto_codificado.

```php
'token' => '/\b(?:sk-[A-Za-z0-9_-]{20,}|[sr]k_(?:live|test)_[A-Za-z0-9]{16,}|gh[pousr]_[A-Za-z0-9]{20,}|github_pat_[A-Za-z0-9_]{20,}|glpat-[A-Za-z0-9_-]{20,}|(?:AKIA|ASIA)[0-9A-Z]{16}|AIza[0-9A-Za-z_-]{35}|xox[a-z]-[A-Za-z0-9-]{10,}|eyJ[A-Za-z0-9_-]{10,}\.eyJ[A-Za-z0-9_-]{10,}\.[A-Za-z0-9_-]{10,}|\d{8,10}:AA[0-9A-Za-z_-]{30,})|\bBearer\s+(?!\[REDACTADO:)\S{20,}/',
'dsn' => '/\b[a-z][a-z0-9+.-]*:\/\/[^\s\/:@]+:[^\s\/]*@/i',
'credencial' => '/\b[\w.-]*(?:api[_-]?key|secret|token|passw(?:or)?d|contrase(?:ñ|n)a|clave)[\w.-]*\s*[:=]\s*(?:"[^"\n]+"|\'[^\'\n]+\'|[^\s"\']{8,})/iu',
'rut' => '/\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b|\bR\.?U\.?T\.?\s*:?\s*\d{7,8}[\dkK]\b/i',
'telefono' => '/(?<!\d)(?:\+?56\s?)?9\s?\d{4}\s?\d{4}(?!\d)/',
```

   Contratos: `limpiar` sigue siendo idempotente (`limpiar(limpiar(x)) === limpiar(x)`) y `hallazgos(limpiar(x)) === []`
   (por eso el `Bearer` no vuelve a casar con un `[REDACTADO:…]`); un número de 9 dígitos sin contexto «RUT» y que no
   empieza con 9 no se redacta.
3. Verde: mismo filtro → `13 passed`. `tests/Generador/ObsidianSyncTest.php` sigue verde.
4. Commit: «fix(obsidian): el sanitizador cubre tokens de proveedores, RUT sin guion, móviles y claves con espacios».

## Tarea 4 — UTF-8 inválido y marcadores del bloque automático

Archivo: `generador/Obsidian/Sanitizador.php`.

1. Rojo: `verificar.sh obsidian-fix-sec 4 --rojo "php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncSeguridadTest.php --filter='UTF-8|neutraliza|idempotencia del escritor'"`
2. Normalización: un método privado `normalizar(string $texto): string` que devuelve `mb_scrub($texto, 'UTF-8')` si
   `! mb_check_encoding($texto, 'UTF-8')`, y el texto tal cual si no. Se llama al **inicio** de `limpiar()` y de
   `hallazgos()`.
3. Marcadores: al **final** de `limpiar()`, después de los patrones:
   `str_replace(['<!--', '-->'], ['&lt;!--', '--&gt;'], $texto)`. Es idempotente (`&lt;!--` no contiene `<!--`).
   `hallazgos()` no cambia (no debe marcar los comentarios HTML humanos de la bóveda).
   Docblock de la clase: mencionar que neutraliza comentarios HTML para que el texto de un repo no pueda abrir ni cerrar
   el bloque `HEFESTO:AUTO`.
4. Verde: mismo filtro → `3 passed`.
5. Commit: «fix(obsidian): el sanitizador tolera UTF-8 inválido y neutraliza marcadores del bloque automático».

## Tarea final — verificación completa

Todos con `verificar.sh obsidian-fix-sec final '<cmd>'`, en verde:

- `cmp tests/Generador/ObsidianSyncSeguridadTest.php .superpowers/minimax/obsidian-fix-sec/ObsidianSyncSeguridadTest.php.txt`
- `php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncAjustesTest.php tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncSeguridadTest.php tests/Generador/Nucleo/ProvisionTest.php`
- `./vendor/bin/phpstan analyse --memory-limit=2G`
- `vendor/bin/pint --test generador tests/Generador/ObsidianSyncSeguridadTest.php`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

Criterio: `git diff --stat feature/obsidian-sync...HEAD` lista solo `generador/Obsidian/Inventario.php`,
`generador/Obsidian/Sanitizador.php`, `tests/Generador/ObsidianSyncSeguridadTest.php` y los archivos de
`.superpowers/minimax/obsidian-fix-sec/` que commiteó el arquitecto. Nada sin commitear en esas rutas.

## Fuera de alcance

- Cualquier otro archivo de producción: EscritorDeBoveda, SincronizadorDeBoveda, Resultado, ComandoObsidianSync,
  SincronizacionAutomatica (otro carril en paralelo), Clasificador, FuenteGithubGh, RenderizadorDeFicha, advertencias.
- Cambiar los tests existentes o sus expectativas.
- Validar rutas/URLs del README más allá de la redacción; push, PR o CI.
- Detección de secretos en archivos distintos de los ya leídos por el inventario.

PLAN_LISTO
