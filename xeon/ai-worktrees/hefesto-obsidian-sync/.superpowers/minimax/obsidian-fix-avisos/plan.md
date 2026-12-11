# Plan obsidian-fix-avisos: `obsidian:sync` deja de tragarse los fallos en silencio

Rama `feature/obsidian-fix-avisos` (sale de `feature/obsidian-sync`). Worktree `/home/cesar/ai-worktrees/hefesto-obsidian-fix-avisos`.
Objetivo: que los fallos de git, de raíces, de manifiestos y de `gh` se informen como `advertencias` (JSON y texto),
que una ficha con git roto no pise la nota buena de la bóveda, y que `--estricto` falle si hay advertencias.

## Diagnóstico

Verificado leyendo el código en el HEAD `11346e7`.

1. **git fallido = ficha degradada que pisa la buena** — `generador/Obsidian/Inventario.php:267-306` (`git()`): ante
   excepción del proceso (`:295-299`, incluye el timeout de `:294`) o salida ≠ 0 (`:300-302`) devuelve `null`, igual que
   cuando no hay remoto o no hay commits. `leer()` (`:138-208`) usa ese `null` en `:140` (repo_github) y `:156` (último
   commit): la ficha sale sin `repo_github`, sin commit y con estado calculado sin fecha, y `EscritorDeBoveda` la escribe
   encima de la nota buena. Comprobado con git 2.53.0: sin remoto `remote get-url origin` sale **2**; repo sin commits
   `rev-parse --verify --quiet HEAD^{commit}` sale **1** sin salida, pero `log -1` sale **128** (igual que un repo
   corrupto). Con `.git/HEAD` corrupto, `remote get-url` y `rev-parse` salen **128**. El test lo demuestra: tras
   corromper `.git/HEAD`, la segunda `--apply` reescribe la nota y además la lista como huérfana.
   Con `--github`, `agregarRemotos()` (`:81-124`) sumaría la versión remota del mismo nombre si la local se omitiera
   (`$existentes` solo conoce las fichas, `:83-86`).
2. **Raíces** — `Inventario.php:42-48`: `! is_dir` → `continue`; `scandir` falso → `continue` (y sin `@`, el warning de
   `scandir` en un directorio 0000 se vuelve `ErrorException` bajo Pest). No se distingue si la raíz vino por `--raiz`
   (`ComandoObsidianSync.php:81-84`) o es la por defecto (`SincronizacionAutomatica.php:14,50-53`).
3. **Manifiestos** — `Inventario.php:321-332` (`archivo()`) lee hasta `TOPE_BYTES` (`:20`, 65536) sin avisar del
   truncado; `json()` (`:335-347`) devuelve `[]` ante `JsonException` sin avisar.
4. **FuenteGithubGh** — `generador/Obsidian/FuenteGithubGh.php:24-31` `catch (Throwable) { continue; }`;
   `:42-44` fallo de `gh auth token` → `[]`; `:53-55` fallo de `repo list` → `[]`; `:57-64` JSON inválido → `[]`;
   `:47` `-L 500` trunca sin aviso. La interfaz `FuenteGithub.php:8-12` solo tiene `repos()` y la implementa también el
   doble anónimo de `tests/Generador/ObsidianSyncTest.php:480`: no se le agrega un método (rompería el doble).
5. **Contrato** — `Resultado.php:35-51` no tiene `advertencias`; `ComandoObsidianSync.php:99-101` solo falla en
   estricto por hallazgos/conflictos/enlaces rotos; `imprimeEnTexto` (`:107-123`) no imprime avisos;
   `SincronizacionAutomatica.php:33-36` solo avisa conflictos. `SincronizadorDeBoveda.php:75-82` arma `$nombres` para
   las huérfanas solo con fichas y MOCs.

Verificación del rojo (hecha por el arquitecto antes de sellar): con el adjunto copiado a `tests/` contra `11346e7`,
`php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php` da **10 failed, 1 passed**, cada uno
por su causa (clave final `excede_presupuesto`, huérfana listada y nota pisada tras corromper HEAD, raíz explícita
inexistente con código 0, `ErrorException` de `scandir`, `advertencias` inexistente, método `advertencias()`
inexistente, texto sin `Advertencia:`, aviso del hook sin advertencias). El que pasa ya en rojo es «raíz explícita
ilegible»: hoy pasa por accidente (el warning de `scandir` sube como excepción y el comando la convierte en `ok=false`);
debe seguir pasando por la vía correcta (`ErrorDeUso`).
El arquitecto ya commiteó (antes de sellar) el único cambio a tests existentes: el contrato de claves de
`ObsidianSyncTest.php:179` y `ObsidianSyncEscritorTest.php:378` termina ahora en `'advertencias'`. Esos dos tests están
en rojo hasta la Tarea 4.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es acumular mensajes en una lista y distinguir códigos de salida; una
  interfaz pequeña (`ReportaAdvertencias`) para que la fuente de GitHub exponga sus avisos sin romper el doble de test no
  es un patrón, y no hay tres variantes ni acoplamiento probado que justifique Observer/Notification.

## Reglas para el constructor

- Archivos de producción permitidos: **solo** `generador/Obsidian/Inventario.php`, `generador/Obsidian/FuenteGithubGh.php`,
  `generador/Obsidian/SincronizadorDeBoveda.php`, `generador/Obsidian/Resultado.php`,
  `generador/Obsidian/SincronizacionAutomatica.php`, `generador/Consola/ComandoObsidianSync.php` y el archivo **nuevo**
  `generador/Obsidian/ReportaAdvertencias.php`.
- Test: `tests/Generador/ObsidianSyncAvisosTest.php` es **copia literal** del adjunto
  `.superpowers/minimax/obsidian-fix-avisos/ObsidianSyncAvisosTest.php.txt` (`cp`, sin editar; se verifica con `cmp`).
  No modificar ningún otro test (los dos ajustes de contrato ya están commiteados por el arquitecto).
- Ningún mensaje de advertencia incluye el token de `gh` ni la salida completa de git/gh: solo la primera línea no vacía
  de stderr, recortada.
- Commit por tarea con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español, sin atribución a IA.
- PHPStan nivel 8 y pint en verde. Los tests existentes `tests/Generador/ObsidianSync*.php` y
  `tests/Generador/Nucleo/ProvisionTest.php` deben seguir verdes.

## Tarea 1 — interfaz, contrato de `Resultado` y cableado en Sincronizador, Comando y hook

Archivos: `generador/Obsidian/ReportaAdvertencias.php` (nuevo), `Resultado.php`, `SincronizadorDeBoveda.php`,
`ComandoObsidianSync.php`, `SincronizacionAutomatica.php`, y copiar el test.

1. `cp .superpowers/minimax/obsidian-fix-avisos/ObsidianSyncAvisosTest.php.txt tests/Generador/ObsidianSyncAvisosTest.php`.
2. Nuevo:
   ```php
   namespace Generador\Obsidian;
   /** Componente que acumula avisos no fatales de la última operación. */
   interface ReportaAdvertencias
   {
       /** @return list<string> */
       public function advertencias(): array;
   }
   ```
3. `Resultado`: nuevo parámetro de constructor **al final** `public array $advertencias = []` (`@param list<string>`);
   `aArreglo()` agrega `'advertencias' => $this->advertencias` como **última** clave. `ok` sigue en `true`.
4. `SincronizadorDeBoveda::sincronizar(array $raices, ?Dominio $filtro, bool $aplicar, bool $estricto = false, bool $raicesExplicitas = false): Resultado`:
   - llama `$inventario->descubrir($raices, $raicesExplicitas)`;
   - a `$nombres` (huérfanas, `:75-82`) le suma `$inventario->omitidos()`;
   - pasa `advertencias: $inventario->advertencias()` al `Resultado`.
   - Las advertencias **no** bloquean la escritura (`$escrito` no cambia de regla).
5. `ComandoObsidianSync`:
   - `$explicitas = $raices !== [];` **antes** del fallback a `raicesPorDefecto` (`:81-84`), y se pasa como
     `raicesExplicitas` al sincronizador.
   - Estricto (`:99`): también falla si `$resultado->advertencias !== []`. Descripción de `--estricto`:
     `'Salir 1 si hay secretos/PII, conflictos, enlaces rotos o advertencias; con --apply no escribe si hay hallazgos'`.
   - `imprimeEnTexto`: tras las líneas de conflicto, una línea por advertencia: `'Advertencia: '.$advertencia`.
6. `SincronizacionAutomatica::trasGenerar`: después del bloque de conflictos, si `$resultado->advertencias !== []`,
   en el mismo `$err`: `'aviso: obsidian:sync dejó '.count($resultado->advertencias).' advertencia(s); corré `scaffold obsidian:sync` para verlas'`.
   Sigue pasando raíces **no** explícitas (default `false`).

Para que esta tarea compile antes de la 2, `Inventario` ya necesita `descubrir(array $raices, bool $raicesExplicitas = false)`,
`advertencias()` y `omitidos()` (pueden devolver `[]` aquí y llenarse en las tareas siguientes). `Inventario` deja de ser
`readonly` (pasa a `final class` con `private array $advertencias = []` y `private array $omitidos = []`, propiedades del
constructor `private readonly`) e implementa `ReportaAdvertencias`. `omitidos(): list<string>`. `descubrir()` vacía ambas
listas al empezar; `agregarRemotos()` agrega a ellas sin vaciarlas.

Verificación: `bash $S/verificar.sh obsidian-fix-avisos 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php --filter="clave advertencias"'`
→ 1 passed. Y `cmp tests/Generador/ObsidianSyncAvisosTest.php .superpowers/minimax/obsidian-fix-avisos/ObsidianSyncAvisosTest.php.txt` → sin salida.

Aceptación: el test «el JSON trae la clave advertencias…» verde; contrato de claves de los dos tests existentes verde.

## Tarea 2 — git: distinguir «no hay» de «falló» y proteger la nota existente

Archivo: `generador/Obsidian/Inventario.php`.

1. `git()` pasa a `private function git(string $dir, array $args, int ...$codigosNormales): ?string`:
   - excepción del proceso: `ProcessTimedOutException` → motivo `'tiempo agotado'`; cualquier otro `Throwable` → motivo
     `'no se pudo ejecutar git'`; lanza `\RuntimeException($motivo)`.
   - salida ≠ 0: si el código está en `$codigosNormales` → `return null`; si no, lanza `\RuntimeException(self::motivo($proceso->getErrorOutput(), $proceso->getExitCode()))`.
   - éxito: igual que hoy (`trim`, `null` si vacía).
   - `private static function motivo(string $stderr, ?int $codigo): string`: primera línea no vacía de `$stderr`
     (`preg_split('/\R/')`), `trim`, `Sanitizador::limpiar`, `mb_substr(…, 0, 160)`; si no hay línea →
     `'código '.($codigo ?? '?')`.
   - El entorno, las `-c` y el timeout de `:269-294` **no cambian**.
2. `leer()`: envuelve **todas** sus lecturas git en un `try { … } catch (\RuntimeException $e)`:
   - remoto: `$this->git($dir, ['remote', 'get-url', 'origin'], 2)`;
   - commits: primero `$this->git($dir, ['rev-parse', '--verify', '--quiet', 'HEAD^{commit}'], 1)`; solo si no es
     `null`, `$this->git($dir, ['log', '-1', '--format=%cs%x09%s'])` (sin códigos normales).
   - En el `catch`: `$this->omitidos[] = $nombre;`,
     `$this->advertencias[] = "{$nombre}: git falló ({$e->getMessage()}); se dejó la nota existente intacta";`
     y `return null` (la ficha no existe: no se renderiza, la nota de la bóveda no se toca).
   - Las lecturas git van **antes** de leer manifiestos (para no avisar de manifiestos de un repo omitido).
3. `agregarRemotos()`: `$existentes` también se siembra con `$this->omitidos` (un repo local con git roto no se
   reemplaza por su versión de GitHub).
4. Sincronizador (ya cableado en Tarea 1): los omitidos entran a `$nombres` y no salen como huérfanas.

Test: los dos `it('un repo con git roto …')` del adjunto.
Verificación: `bash $S/verificar.sh obsidian-fix-avisos 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php --filter="git roto"'` → 2 passed.

Aceptación: nota idéntica byte a byte tras la segunda `--apply`; `huerfanas` vacía; una advertencia que empieza con
`hefesto-rota: git falló (`, ≤ 260 caracteres, sin saltos de línea; `--estricto` sale 1; un repo sin commits sigue sin
avisar (test de la Tarea 1).

## Tarea 3 — raíces y manifiestos

Archivo: `generador/Obsidian/Inventario.php`.

1. `descubrir(array $raices, bool $raicesExplicitas = false)`, por cada raíz tras `partirRaiz`:
   - `! is_dir($ruta)`: explícita → `throw new ErrorDeUso("Raíz «{$raiz}»: {$ruta} no existe o no se puede leer.")`;
     por defecto → advertencia `"raíz {$ruta} no existe; se omitió"` y `continue`.
   - `$hijos = is_readable($ruta) ? @scandir($ruta) : false;` si `false`: explícita → mismo `ErrorDeUso`; por defecto →
     `"raíz {$ruta} no se puede leer; se omitió"` y `continue`.
2. Manifiestos: constante `private const MANIFIESTOS = ['composer.json', 'package.json', '.scaffold-meta.json', 'Cargo.toml', 'pyproject.toml', 'docker-compose.yml'];`.
   - `archivo()` pasa a método de instancia `archivo(string $dir, string $nombre, string $repo): ?string`; si el archivo
     se lee y `filesize($ruta) > self::TOPE_BYTES` y `$nombre` está en `MANIFIESTOS` → advertencia
     `"{$repo}: {$nombre} supera 64 KB; se leyó truncado"`. README/CLAUDE/AGENTS no avisan.
   - `json()` pasa a método de instancia `json(?string $texto, string $repo, string $archivo): array`; ante
     `JsonException`, avisa `"{$repo}: {$archivo} no es JSON válido; se ignoró"` **solo si**
     `strlen($texto) < self::TOPE_BYTES` (un truncado ya avisó; un solo aviso por archivo). Devuelve `[]` como hoy.
   - `$repo` es el nombre del directorio (`$nombre` de `leer()`).

Test: `it('una raíz …')` (3) y `it('un manifiesto sobre 64 KB …')` del adjunto.
Verificación: `bash $S/verificar.sh obsidian-fix-avisos 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php --filter="raíz|manifiesto"'` → 4 passed.

Aceptación: listas de advertencias exactas como en el test; raíz explícita inexistente/ilegible → `ok=false`, código 1,
error con la ruta.

## Tarea 4 — FuenteGithubGh con avisos por dueño y tope

Archivo: `generador/Obsidian/FuenteGithubGh.php`, y `Inventario::agregarRemotos`.

1. `final class FuenteGithubGh implements FuenteGithub, ReportaAdvertencias` (deja de ser `readonly`), con
   `private array $advertencias = []` y `advertencias(): array`. `repos()` vacía la lista al empezar.
2. Por dueño (orden de `$this->duenos`), mensajes **exactos**:
   - `gh auth token` no exitoso o salida vacía tras `trim` → `"github {$dueno}: gh no tiene token para la cuenta; se omitió"`.
   - `gh repo list` no exitoso → `"github {$dueno}: gh repo list falló ({$motivo}); se omitió"`; `$motivo`: primera línea
     no vacía de stderr, con **`str_replace($token, '[token]', …)` antes de todo**, `Sanitizador::limpiar`,
     `mb_substr(…, 0, 160)`; sin línea → `'código N'`.
   - JSON inválido o no lista → `"github {$dueno}: la respuesta de gh no es JSON válido; se omitió"`.
   - `count($datos) >= 500` → `"github {$dueno}: se alcanzó el tope de 500 repos; la lista puede estar incompleta"`
     (los repos se devuelven igual). Usar una constante `private const TOPE = 500` también en `-L`.
   - `catch (Throwable $e)` del bucle: `ProcessTimedOutException` → `"github {$dueno}: tiempo agotado; se omitió"`;
     otro → `"github {$dueno}: no se pudo ejecutar gh; se omitió"`. Nunca `$e->getMessage()` (puede traer la línea de
     comando).
3. `Inventario::agregarRemotos()`: tras `$fuente->repos()`, si `$fuente instanceof ReportaAdvertencias`, agrega sus
   advertencias a las propias.

Test: `it('FuenteGithubGh informa …')` y `it('las advertencias de GitHub llegan …')` del adjunto.
Verificación: `bash $S/verificar.sh obsidian-fix-avisos 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php --filter="GitHub|FuenteGithubGh"'` → 3 passed (el filtro también toma «git roto … versión de GitHub»).

Aceptación: 4 avisos exactos, 500 repos, ningún aviso ni JSON contiene el token.

## Tarea final — verificación completa

Todo con `bash $S/verificar.sh obsidian-fix-avisos final '<cmd>'`:
- `php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSync*.php tests/Generador/Nucleo/ProvisionTest.php` → todo verde (incluye texto/estricto y hook).
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `vendor/bin/pint --test generador tests/Generador` → sin cambios.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.
- `cmp tests/Generador/ObsidianSyncAvisosTest.php .superpowers/minimax/obsidian-fix-avisos/ObsidianSyncAvisosTest.php.txt` → salida 0.
- `git diff --stat feature/obsidian-sync...HEAD` → solo los archivos permitidos más los dos tests ajustados por el arquitecto.

## Fuera de alcance

- `Sanitizador`, `Clasificador`, `Configuracion`, `EscritorDeBoveda`, `AuditoriaDeBoveda`, `ValidadorDeEnlaces`,
  `RenderizadorDeFicha`, `CompiladorDeMocs`, `FuenteGithub.php` (la interfaz no cambia). Otro carril toca
  Escritor/Auditoría/Validador en paralelo.
- Que un repo omitido siga apareciendo en los MOCs: en la corrida con git roto su fila desaparece del MOC hasta que git
  vuelva a funcionar (la nota propia queda intacta y no se lista como huérfana). Aceptado.
- Que las advertencias bloqueen la escritura con `--apply --estricto`: no la bloquean (solo cambian el código de salida).
- Push, PR, CI.

Crítica externa: `ARQ_CRITICA_PLAN=0` — DeepSeek sin saldo (avisado por el orquestador del carril, 28-nov).

PLAN_LISTO
