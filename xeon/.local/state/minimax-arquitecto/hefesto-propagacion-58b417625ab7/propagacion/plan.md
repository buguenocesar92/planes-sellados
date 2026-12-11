# Plan `propagacion` — `scaffold upgrade --to`: propagar el scaffold a proyectos generados

Spec: `docs/superpowers/specs/2026-11-28-propagacion-design.md` (leerla entera antes de empezar: la tabla de
decisiones por archivo, las rutas protegidas y la sección Seguridad son contrato).
Repo: hefesto-scaffold (Hefesto). Worktree: `/home/cesar/ai-worktrees/hefesto-propagacion`, rama
`feature/propagacion` desde `origin/develop` a62d497.

## Diagnóstico

- `generador/Consola/ComandoUpgrade.php:12-24`: `upgrade` solo delega en
  `AegisControlPlane::upgrade()` y exige `--dry-run`. No toca archivos.
- `generador/ControlPlane/AegisControlPlane.php:247-284`: compara versiones de presets contra
  `.scaffold-meta.json` clave `versiones`, que nadie escribe (`Meta::escribir` escribe `opcionales`,
  `generador/Generacion/Meta.php:38-51`). **No se modifica** (compatibilidad; lo prueba
  `tests/Generador/AegisControlPlaneTest.php:85-102`).
- `generador/Generacion/Meta.php:31-61`: `new` ya deja la marca de origen: `.scaffold-meta.json`
  (`scaffold.commit`, `entidad`, …) y `scaffold.json` (manifiesto final). `Meta::leer` (`:64-78`) la lee.
  Es la marca que usa el comando nuevo; no se inventa otro formato.
- `generador/Consola/ComandoNew.php:128-134`: `new --desde=… --no-up --no-git --no-assets
  --skip-port-availability-check` genera sin Docker, git, npm ni chequeo de puertos: es como se regeneran
  base y destino.
- `generador/Consola/Aplicacion.php:31`: `new ComandoUpgrade` sin argumentos. **No se toca**: el
  constructor nuevo de `ComandoUpgrade` tiene todos sus parámetros opcionales.
- `generador/Consola/ComandoAdd.php:107`: corre git sin neutralizar. Fuera de alcance (anotado).
- `git merge-file -p -L proyecto -L base -L scaffold <p> <b> <n>` funciona fuera de un repo; sale con el
  número de conflictos (0 = limpio, 1..127 = conflictos, ≥128 o negativo = error). Comprobado en este host
  (git 2.53.0).

Carriles paralelos: no tocar nada de `observabilidad`, `registro-21719` ni `wcag-ci`. Este plan **no
modifica archivos compartidos** (`Aplicacion.php`, catálogo): todo lo nuevo vive en
`generador/Propagacion/`, más `ComandoUpgrade.php`, sus tests y una entrada en `CHANGELOG.md`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Hay dos puntos de inyección (`Regenerador`,
  `Publicador`) con una implementación real cada uno y un doble en los tests: es inyección de dependencias
  para poder probar sin red, no un Strategy con tres o más variantes. La decisión por archivo es una tabla
  con un `match`, no amerita State ni Chain of Responsibility.

## Contrato común (vale para todas las tareas)

Namespace `Generador\Propagacion`, directorio `generador/Propagacion/`. `declare(strict_types=1)`, clases
`final`, PHPStan nivel 8 sin `ignoreErrors` nuevos ni `@phpstan-ignore`. Mensajes al usuario en español.
Ningún proceso por shell: siempre `Symfony\Component\Process\Process` con lista de argumentos.

**Todo git** (del proyecto, del scaffold, `merge-file`) va con, como mínimo:
`git -c core.fsmonitor=false -c core.hooksPath=/dev/null -c commit.gpgsign=false …`, y entorno
`GIT_NO_LAZY_FETCH=1`, `GIT_TERMINAL_PROMPT=0`. `commit` y `push` llevan además `--no-verify`.

Los tests de aceptación son **copia literal** de los adjuntos (`cmp` en la verificación final). No se
editan. Se copian a `tests/Generador/Propagacion/<Nombre>.php`.

## Tarea 1 — Núcleo: decisión por archivo y fusión de tres vías

Archivos nuevos:

- `generador/Propagacion/ErrorDePropagacion.php`: `final class ErrorDePropagacion extends \RuntimeException {}`.
- `generador/Propagacion/Git.php`: `final class Git` con
  `public const array NEUTRALIZAR = ['-c', 'core.fsmonitor=false', '-c', 'core.hooksPath=/dev/null', '-c', 'commit.gpgsign=false'];`
  `public const array ENTORNO = ['GIT_NO_LAZY_FETCH' => '1', 'GIT_TERMINAL_PROMPT' => '0'];`
  y `public static function proceso(?string $dir, array $argumentos, string $git = 'git', ?float $timeout = 120): Process`
  que arma `[$git, ...NEUTRALIZAR, (-C $dir si no es null), ...$argumentos]` con `ENTORNO`. La usan todas
  las tareas.
- `generador/Propagacion/Accion.php`: `enum Accion: string` con exactamente
  `Actualizar='actualizar'`, `Fusionar='fusionar'`, `Crear='crear'`, `Borrar='borrar'`,
  `Conflicto='conflicto'`, `RevisarAMano='revisar-a-mano'`, `Excluido='excluido'`, y
  `public function esConflicto(): bool` (true solo para `Conflicto` y `RevisarAMano`).
- `generador/Propagacion/Cambio.php`:
  `final readonly class Cambio { public function __construct(public string $ruta, public Accion $accion, public ?string $contenido = null, public ?string $motivo = null, public ?int $modo = null) {} }`
  `contenido` = lo que se escribe (no null para Actualizar/Fusionar/Crear/Conflicto; null en el resto).
  `motivo` = texto en español para RevisarAMano y Excluido. `modo` = permisos (`fileperms & 0777`) del
  archivo del destino para Crear/Actualizar.
- `generador/Propagacion/FusionDeTresVias.php`:
  `public function __construct(private readonly string $git = 'git')` y
  `/** @return array{contenido: string, conflicto: bool} */ public function fusionar(string $proyecto, string $base, string $nuevo): array`.
  Escribe los tres contenidos a archivos temporales (`tempnam(sys_get_temp_dir(), …)`, borrados en
  `finally`), corre `merge-file -p -L proyecto -L base -L scaffold <p> <b> <n>` vía `Git::proceso(null, …)`.
  Código 0 → limpio; 1..127 → conflicto (contenido con marcas); otro → `ErrorDePropagacion`.
  Sin `--diff3`.
- `generador/Propagacion/Propagador.php`:
  `public function __construct(private readonly FusionDeTresVias $fusion)`;
  `/** @return list<Cambio> */ public function planificar(string $dirBase, string $dirNuevo, string $dirProyecto): array`;
  `/** @param list<Cambio> $cambios */ public function aplicar(array $cambios, string $dirProyecto): void`.

Reglas de `planificar` (la tabla de la spec, sección Diseño punto 4, es la referencia):

1. Recorre **solo** archivos regulares de `$dirBase` y `$dirNuevo` (recursivo, sin seguir enlaces; los
   enlaces simbólicos de los árboles generados se ignoran). Rutas relativas con `/`. Unión de las dos listas,
   ordenada con `sort($rutas, SORT_STRING)`.
2. Silenciosas (no producen `Cambio`): ruta que empieza con `.git/`, `vendor/`, `node_modules/`, o es
   exactamente `.scaffold-meta.json` o `scaffold.json`.
3. Si base == destino (contenido idéntico, o ausentes los dos) → nada.
4. Protegidas → `Excluido` (contenido null, motivo): `.env` y cualquier `.env.*` salvo `.env.example`;
   prefijo `storage/`; `database/*.sqlite`; `composer.lock`; `package-lock.json`; y los patrones de
   `<dirProyecto>/.scaffold-upgrade-ignore` (una línea por patrón, `trim`, vacías y las que empiezan con
   `#` se ignoran; patrón que termina en `/` = prefijo de directorio; si no, `fnmatch($patron, $ruta)`).
   **Nunca se lee el contenido del proyecto en una ruta protegida.**
5. Si algún componente de la ruta dentro de `$dirProyecto` (directorios padre o el propio archivo) es un
   enlace simbólico → `RevisarAMano`.
6. Si cualquiera de los tres contenidos presentes contiene `"\0"` y hace falta fusionar → `RevisarAMano`.
7. El resto, según la tabla: proyecto == destino → nada; proyecto == base → `Actualizar`/`Crear`/`Borrar`;
   proyecto ausente con base presente → `RevisarAMano` (no se recrea); scaffold borró y el proyecto lo
   modificó → `RevisarAMano`; ambos cambiaron → `FusionDeTresVias` (base vacía si no existía) →
   `Fusionar` o `Conflicto`.

`aplicar`: Actualizar/Fusionar/Crear/Conflicto escriben `contenido` (crea directorios padre 0755);
Actualizar/Crear aplican `modo` si no es null; Borrar hace `unlink`; RevisarAMano y Excluido no tocan
nada. Antes de escribir o borrar, vuelve a comprobar que la ruta no tiene `..`, no es absoluta y no pasa
por un enlace simbólico (si falla, `ErrorDePropagacion`).

Test (copia literal): `.superpowers/minimax/propagacion/adjuntos/PropagadorTest.php.txt` →
`tests/Generador/Propagacion/PropagadorTest.php`.

Verificación:

```

## Bloqueo de crítica alternativa — 2026-12-11

La cadena de críticos no respondió (copilot y deepseek fueron omitidos por falta de la
declaración de datos de cliente; la llamada directa a Antigravity cuenta 2 con
`gemini-4-neon-high` quedó sin respuesta y fue interrumpida tras varios intervalos).
Se continúa con la revisión sellada existente, sin ampliar el alcance ni incorporar
datos de clientes.
bash $S/verificar.sh propagacion 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PropagadorTest.php'   # antes del código
bash $S/verificar.sh propagacion 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PropagadorTest.php'
```

Esperado: 15 tests en verde.

Criterios: los 15 tests pasan sin tocarlos; ningún archivo protegido se lee ni se escribe; commit local
`git commit --only -- generador/Propagacion tests/Generador/Propagacion/PropagadorTest.php`.

## Tarea 2 — Regenerar desde el scaffold y publicar con `gh`

Archivos nuevos:

- `generador/Propagacion/Regenerador.php`:
  ```php
  interface Regenerador
  {
      /** SHA de 40 hex de la ref en el repo del scaffold; ErrorDePropagacion si es inválida o no existe. */
      public function resolver(string $ref): string;

      /**
       * Genera el proyecto con el scaffold en $sha y devuelve el directorio del árbol generado,
       * siempre dentro de $trabajo (un directorio vacío que el llamador crea y borra).
       *
       * @param array<string, mixed> $manifiesto contenido de scaffold.json del proyecto
       */
      public function generar(string $sha, array $manifiesto, string $trabajo): string;
  }
  ```
- `generador/Propagacion/RegeneradorDesdeGit.php` implements `Regenerador`:
  `public function __construct(private readonly string $raizScaffold, private readonly string $git = 'git', private readonly string $php = PHP_BINARY)`.
  - `resolver`: rechaza `''`, lo que empieza con `-` y lo que no cumpla `^[A-Za-z0-9._\/@{}^~-]+$`
    **antes** de llamar a git; luego `rev-parse --verify --quiet --end-of-options <ref>^{commit}` en
    `raizScaffold`; si falla, `ErrorDePropagacion` cuyo mensaje incluye la ref.
  - `generar`: exige `$sha` con `^[0-9a-f]{40}$` (si no, `ErrorDePropagacion`, sin llamar a git).
    1. `git archive --format=tar -o <trabajo>/scaffold-<sha12>.tar <sha>` y `tar -xf … -C <trabajo>/scaffold-<sha12>`
       (después borra el `.tar`). Nada de `git worktree` ni `checkout`: el repo del scaffold no cambia.
    2. Si `<raizScaffold>/vendor` es un directorio: `cp -al <raiz>/vendor <copia>/vendor`; si falla,
       `cp -a`. El vendor original no se modifica.
    3. Escribe `<trabajo>/manifiesto-<sha12>.json` = `$manifiesto` con `destino` = `<trabajo>/gen-<sha12>`
       (creado) y `post` = `{docker:false, git:false, assets:false, github:false}`.
    4. Corre `[$php, <copia>/bin/scaffold, 'new', '--desde=<json>', '--no-up', '--no-git', '--no-assets', '--skip-port-availability-check']`
       con cwd `<copia>`, timeout 1800 s y el entorno heredado + `Git::ENTORNO`. Si sale ≠ 0,
       `ErrorDePropagacion` con la salida de error (últimos 2000 bytes).
    5. Devuelve el único subdirectorio de `<trabajo>/gen-<sha12>`; si no hay exactamente uno,
       `ErrorDePropagacion`.
- `generador/Propagacion/Publicador.php`:
  ```php
  interface Publicador
  {
      /** Empuja $rama a origin y abre el PR con la cuenta $cuenta. Devuelve la URL del PR. */
      public function publicar(string $proyecto, string $rama, string $titulo, string $cuerpo, string $cuenta): string;
  }
  ```
- `generador/Propagacion/PublicadorGh.php` implements `Publicador`:
  `public function __construct(private readonly string $gh = 'gh', private readonly string $git = 'git')`.
  1. Valida **antes de cualquier proceso**: `$cuenta` con `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,38})$`; `$rama`
     con `^[A-Za-z0-9._\/-]+$` y que no empiece con `-`. Si no, `ErrorDePropagacion`.
  2. Token: `[$gh, 'auth', 'token', '--user', $cuenta]`; salida `trim`; vacío o error → `ErrorDePropagacion`.
     **Nunca** `gh auth switch`.
  3. Push: `Git::proceso($proyecto, ['push', '--no-verify', 'origin', "refs/heads/{$rama}:refs/heads/{$rama}"])`.
  4. Cuerpo a un archivo temporal (borrado en `finally`); `[$gh, 'pr', 'create', '--head', $rama, '--title', $titulo, '--body-file', <archivo>]`
     con cwd `$proyecto` y entorno heredado + `GH_TOKEN=<token>`, `GH_PROMPT_DISABLED=1`. Devuelve la última
     línea no vacía de la salida.
  5. Todo mensaje de error reemplaza cada aparición del token por `[token]`. El token nunca se imprime.

Test (copia literal): `.superpowers/minimax/propagacion/adjuntos/RegeneradorYPublicadorTest.php.txt` →
`tests/Generador/Propagacion/RegeneradorYPublicadorTest.php`.

Verificación:

```
bash $S/verificar.sh propagacion 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/RegeneradorYPublicadorTest.php'
bash $S/verificar.sh propagacion 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/RegeneradorYPublicadorTest.php'
```

Esperado: 8 tests en verde. Ninguno sale a la red (el `gh` es un script falso y `origin` es un bare local).

Criterios: tests sin tocar; el repo del scaffold de prueba queda con su copia de trabajo intacta y sin
worktrees nuevos; commit local por tarea con `git commit --only -- <rutas>`.

## Tarea 3 — `ComandoUpgrade`: dry-run, `--branch` y `--pr`

Archivos:

- `generador/Propagacion/RepositorioGit.php`: operaciones sobre el repo del proyecto, todas con
  `Git::proceso`: `estaLimpio(): bool` (`status --porcelain` vacío), `ramaActual(): string`
  (`symbolic-ref --short HEAD`; HEAD separado → `ErrorDePropagacion`), `existeRama(string): bool`,
  `crearRama(string)` (`switch -c`), `cambiarA(string)` (`switch`), `borrarRama(string)` (`branch -D`),
  `descartarCambios()` (`reset --hard -q HEAD` y `clean -fdq`), y
  `commitear(string $mensaje, list<string> $rutas): string` (`add -A -- <rutas>`, luego
  `commit --no-verify -q -m <mensaje>`, devuelve `rev-parse HEAD`). Si `--proyecto` no es un repo git,
  `ErrorDePropagacion`.
- `generador/Consola/ComandoUpgrade.php` (modificar):
  - `public function __construct(private readonly ?Regenerador $regenerador = null, private readonly ?Publicador $publicador = null)`
    que llama a `parent::__construct()`. Los defaults se crean en `execute`:
    `new RegeneradorDesdeGit(dirname(__DIR__, 2))` y `new PublicadorGh`.
  - Opciones nuevas: `--to=<ref>`, `--base=<ref>`, `--branch`, `--pr`, `--cuenta=<usuario-gh>`.
    `--dry-run` sigue existiendo. Descripción del comando actualizada (propaga el scaffold como rama/PR).
  - **Modo heredado**: sin `--to`, `--base`, `--branch` ni `--pr`, el comportamiento es byte a byte el de hoy
    (`$this->render($this->control($input)->upgrade(...))`; sin `--dry-run` la `InvalidArgumentException`
    sale tal cual, sin capturar).
  - **Modo propagación** (alguna de las opciones nuevas presente; `--to` es obligatoria en este modo):
    1. Validaciones previas, sin escribir nada: `--dry-run` + `--branch` → error; `--pr` sin `--branch` →
       error; `--pr` sin `--cuenta` → error que menciona `--cuenta`.
    2. Lee `.scaffold-meta.json` (`Meta::leer`) y `scaffold.json`; valida el manifiesto con
       `Manifiesto::desdeArray`; si `meta.entidad` ≠ `manifiesto.entidad` → error que menciona «entidad»,
       **antes** de regenerar nada.
    3. Base = `--base` o `meta.scaffold.commit`; si falta o no es un SHA de 40 hex y no hay `--base` →
       error que menciona `--base`. `base` y `to` se pasan por `Regenerador::resolver`.
    4. Con `--branch`: `RepositorioGit::estaLimpio()` o error que dice «limpio»; la rama es
       `scaffold/upgrade-<primeros 12 del sha destino>`; si ya existe → error.
    5. Directorio de trabajo `sys_get_temp_dir()/scaffold-upgrade-<hex aleatorio>`, borrado en `finally`.
       Regenera base y destino (en ese orden) con el array de `scaffold.json`. `Propagador::planificar`.
    6. Sin `--branch` (dry-run): no escribe nada en el proyecto.
    7. Con `--branch` y plan sin acciones que escriban o borren: no crea rama (`branch: null`).
       Si hay: `crearRama`, `aplicar`, actualiza en `.scaffold-meta.json` solo `scaffold.commit` = sha
       destino (el resto de claves se conserva; mismas flags JSON que `Meta`), `commitear` con mensaje
       `Actualiza el scaffold de <base12> a <to12>` + lista de rutas con conflicto o revisar-a-mano, y
       `cambiarA(<rama original>)`. Si algo lanza después de `crearRama`: `descartarCambios`,
       `cambiarA(original)`, `borrarRama`, y relanza.
    8. Con `--pr`: tras el commit, `Publicador::publicar(realpath del proyecto, rama, 'Actualiza el scaffold a <to12>', cuerpo, cuenta)`.
       El cuerpo lista los archivos por acción (rutas y acción, nunca contenidos), los conflictos a resolver,
       los `excluido`, y si `composer.lock` o `package-lock.json` están entre los excluidos, pide
       regenerarlos.
    9. Salida JSON (y la base para la salida humana): `command:'upgrade'`, `project`, `ok:true`,
       `dry_run` (bool), `base`, `to` (SHA completos), `branch` (string|null), `files` (lista de
       `{ruta, accion, motivo}` en el orden del plan), `conflicts` (cantidad con `esConflicto()`), `pr`
       (string|null), `message`. La salida humana lista una línea por archivo con acción y ruta.
    10. `ErrorDeUso`, `ErrorDePropagacion` y `ErrorDeGeneracion` se capturan: mensaje a la salida de error
        si la salida es `ConsoleOutputInterface`, si no a `$output`; código 1. Ningún mensaje incluye el
        contenido de `.env`.
- `CHANGELOG.md`: entrada bajo `## Sin publicar` describiendo `upgrade --to/--branch/--pr` y la marca
  (`.scaffold-meta.json` `scaffold.commit` + `entidad`, `scaffold.json`).

Test (copia literal): `.superpowers/minimax/propagacion/adjuntos/ComandoUpgradePropagaTest.php.txt` →
`tests/Generador/Propagacion/ComandoUpgradePropagaTest.php`.

Verificación:

```
bash $S/verificar.sh propagacion 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/ComandoUpgradePropagaTest.php'
bash $S/verificar.sh propagacion 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/ComandoUpgradePropagaTest.php tests/Generador/AegisControlPlaneTest.php'
```

Esperado: 12 tests de la tarea + los de `AegisControlPlaneTest` en verde.

## Verificación final

Todo lo pesado por `~/bin/carga-segura <nombre> -- <cmd>`, registrado con `verificar.sh … final`:

```
bash $S/verificar.sh propagacion final 'php -d memory_limit=1G vendor/bin/pest tests/Generador --exclude-group lento'
bash $S/verificar.sh propagacion final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh propagacion final './vendor/bin/pint --test generador/Propagacion generador/Consola/ComandoUpgrade.php tests/Generador/Propagacion'
bash $S/verificar.sh propagacion final 'red-team-fuzzer .'
bash $S/verificar.sh propagacion final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh propagacion final 'cmp .superpowers/minimax/propagacion/adjuntos/PropagadorTest.php.txt tests/Generador/Propagacion/PropagadorTest.php && cmp .superpowers/minimax/propagacion/adjuntos/RegeneradorYPublicadorTest.php.txt tests/Generador/Propagacion/RegeneradorYPublicadorTest.php && cmp .superpowers/minimax/propagacion/adjuntos/ComandoUpgradePropagaTest.php.txt tests/Generador/Propagacion/ComandoUpgradePropagaTest.php'
```

## Fuera de alcance

- Modificar `AegisControlPlane::upgrade()`, `Meta.php`, `ComandoNew.php`, `ComandoAdd.php`,
  `Aplicacion.php`, el catálogo o cualquier archivo de los carriles `observabilidad`, `registro-21719`,
  `wcag-ci`.
- Push, PR real, CI o `gh auth switch` durante la construcción (el código de `--pr` existe; no se ejecuta
  contra GitHub).
- Propagación en lote, resolución automática de conflictos, fusión de locks, detección de renombres,
  heurística de base para proyectos sin `scaffold.commit`.
- Correr la generación real del scaffold en los tests (lenta y con red en inertia-react): solo dobles y el
  scaffold de juguete de la Tarea 2.
- Editar los tests de aceptación o este plan.

PLAN_LISTO
