# Plan `propagacion-r2` — `scaffold upgrade --to`: propagar el scaffold a proyectos generados

Spec: `docs/superpowers/specs/2026-11-28-propagacion-design.md` (leerla entera antes de empezar: la tabla de
decisiones por archivo, las rutas protegidas y la sección Seguridad son contrato).
Repo: hefesto-scaffold (Hefesto). Worktree: `/home/cesar/ai-worktrees/hefesto-propagacion`, rama
`feature/propagacion` desde `origin/develop` a62d497.

## Antecedentes y por qué este slug (r2)

Este plan rehace la evidencia del slug `propagacion` sin cambiar su diseño ni su alcance. El
`verificacion.txt` de `propagacion` quedó con dos `### VERIFICAR inicio` sin `fin` (líneas 8453 y 8454,
`prop-rojo3` y `prop-rojo4`, cortados por un timeout de `carga-segura`). La compuerta lo da por interrumpido, y la regla
de dev-8c (2-dic) prohíbe editarlo: se rehace con slug nuevo.

- **Base de revisión: `4a8e377ce2d8aaf08936f92e95c36471ec6a16fd`**, la misma `base.txt` del slug `propagacion`
  (inicio del carril). Se sella con `git checkout --detach 4a8e377c` para que la revisión vea todo el trabajo del
  carril y no un diff vacío. No se reescribe historia ni se edita `base.txt` a mano.
- Trabajo ya commiteado (de `b8eb220d` a `d9caf0f8`, 18 commits): Tareas 1–3 del plan original, y las correcciones de
  las revisiones 2 a 5 del slug `propagacion` (enlaces simbólicos, deshacer sin restos, push con la cuenta de
  `--cuenta`, `GH_HOST=github.com`, solo remotos de github.com con la spec revertida a la base, y publicación dentro
  de la transacción). Esas correcciones se agrupan aquí como **Tarea 4**.
- **Rojos:** el código ya existe, así que los rojos «antes del código» de las Tareas 1–4 no se pueden reproducir
  honestamente. Los rojos históricos están en `.superpowers/minimax/propagacion/verificacion.txt` (T1–T3 y los de
  `GH_HOST` y remotos locales). El rojo del punto 1 de la revisión 5 (publicación fallida) no quedó registrado; se
  declara aquí como no registrado. Solo la Tarea 5 registra rojo.
- **Reglas de carga del Xeon (2-dic):** nada de docker, ni de la suite completa, ni de PHPStan completo en local. Por
  tarea, solo sus tests puntuales por `~/bin/carga-segura`. PHPStan, Pint y la suite `tests/Generador` los verifica
  el CI del PR. Los avisos `phpdotenv: .env: No such file` del worktree vienen de que no hay `.env` local (no se crea
  ni se lee); no son avisos del código.
- Crítica del plan (Opus de solo lectura, porque Copilot quedó sin créditos): ronda 1 OBJECIONES (9) y ronda 2
  OBJECIONES (12) y ronda 3 OBJECIONES (13) y ronda 4
  OBJECIONES (13) y ronda 5 OBJECIONES (9) y ronda 6 OBJECIONES (10); todas incorporadas. De la ronda 5: el cambio de `cwd` de `gh pr create`
  se reemplaza por configuración por entorno, para no dejar sin verificar el camino real de `--pr`. Se
  incorporan así: la secuencia de sellado (arriba); la Tarea 5, nueva, que acota el envoltorio de `tests/Pest.php` y
  endurece el publicador; la verificación remota exige develop sin los dos rojos previos; los escáneres van acotados
  a los archivos del carril; la Tarea 4 corre también los literales afectados por `tests/Pest.php`; un grep fija el
  alcance del `beforeEach`; y se acepta como riesgo que el PATH quede envenenado si un test muere por error fatal
  (ver Fuera de alcance).
- Push y PR los hace el arquitecto (sesión Claude), no el constructor.

### Ronda 6 y sellado sin ronda 7 (tope del coordinador)

Se sella con `ARQ_CRITICA_PLAN=0`. Las diez objeciones de la ronda 6 quedaron incorporadas; no queda ninguna abierta:
1–3 (forma de verificación): los conteos «passed» y `--fail-on-warning` no pasan con los avisos del `.env` ausente,
y Pest recorta los títulos en `FAILED`. Ahora todo se verifica sobre junit con `junit.php`. 4 (sellado): se escribe
la secuencia de vuelta a la rama y el constructor para si HEAD no está en `feature/propagacion`. 5–6 (cobertura): el
bare del test endurecido usa la forma `prop-t3-<8hex>/remoto.git` y hay marcas `grep -qF` por cada título nuevo.
7 (forma): orden exacto de los argumentos de `gh pr create`. 8 (**seguridad, remotos**): `url.*` local entra en la
lista de claves rechazadas y el push lleva `-c push.gpgSign=false`. 9 (comportamiento): se queda la limpieza de proxy/CA
y se documenta en el CHANGELOG y en el mensaje de error. 10 (forma): referencias de línea y restauración de `Git.php`
en el rojo.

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

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Si HEAD no está en `feature/propagacion` (`git branch --show-current`), escribe `bloqueo.md` y PARA.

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

Verificación (r2, sin rojo porque el código ya existe):

```
bash $S/verificar.sh propagacion-r2 1 '~/bin/carga-segura prop2-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PropagadorTest.php --colors=never --log-junit /tmp/prop2-t1-$$.xml; php .superpowers/minimax/propagacion-r2/junit.php /tmp/prop2-t1-$$.xml total=15'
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

Verificación (r2, sin rojo porque el código ya existe):

```
bash $S/verificar.sh propagacion-r2 2 '~/bin/carga-segura prop2-t2 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/RegeneradorYPublicadorTest.php --colors=never --log-junit /tmp/prop2-t2-$$.xml; php .superpowers/minimax/propagacion-r2/junit.php /tmp/prop2-t2-$$.xml total=8'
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

Verificación (r2, sin rojo porque el código ya existe):

```
bash $S/verificar.sh propagacion-r2 3 '~/bin/carga-segura prop2-t3 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/ComandoUpgradePropagaTest.php tests/Generador/AegisControlPlaneTest.php --colors=never --log-junit /tmp/prop2-t3-$$.xml; php .superpowers/minimax/propagacion-r2/junit.php /tmp/prop2-t3-$$.xml total>0'
```

Esperado: 12 tests de la tarea + los de `AegisControlPlaneTest` en verde.

## Tarea 4 — Correcciones de las revisiones 2 a 5 del slug `propagacion` (ya commiteadas)

Commits: `87227481`, `f6027bab`, `ad20d6bf`, `78471c51`, `3fd40dbf`, `04876269`, `42799e8c`, `c35722fc`, `c779375a`,
`77866934`, `d537d991`, `cb20863f`, `d9caf0f8`. Criterios (cada uno con su test en `tests/Generador/Propagacion/`):

- Ningún archivo de la marca ni del plan se lee o escribe por un enlace simbólico (`PropagadorEnlacesTest`,
  `ComandoUpgradeEnlacesTest`).
- `Git::proceso` usa `-C <dir>` con `cwd` nulo y funciona con rutas relativas (`GitProcesoTest`).
- Deshacer la propagación borra solo lo que creó y deja el árbol limpio (`DeshacerNoDejaRestosTest`).
- El push usa el token de la cuenta de `--cuenta`, nunca lo imprime, `gh` y `git` del publicador corren con
  `GH_HOST=github.com` aunque el entorno traiga otro, y solo se aceptan remotos de github.com
  (`PublicadorEmpujaConLaCuentaTest`). La spec `docs/superpowers/specs/2026-11-28-propagacion-design.md` queda
  idéntica a la base (sin diff).
- Si `Publicador::publicar()` falla, se vuelve a la rama original, se borra la rama de propagación y el árbol queda
  limpio (`DeshacerPublicacionTest`).
- Los artefactos de `.superpowers/minimax/propagacion-fix/` no están en el cambio.

Verificación (r2; esperado: todos en verde, con el conteo que muestre la corrida):

```
bash $S/verificar.sh propagacion-r2 4 '~/bin/carga-segura prop2-t4 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PropagadorEnlacesTest.php tests/Generador/Propagacion/ComandoUpgradeEnlacesTest.php tests/Generador/Propagacion/GitProcesoTest.php tests/Generador/Propagacion/DeshacerNoDejaRestosTest.php tests/Generador/Propagacion/DeshacerPublicacionTest.php tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php tests/Generador/Propagacion/ComandoUpgradePropagaTest.php tests/Generador/Propagacion/RegeneradorYPublicadorTest.php --colors=never --log-junit /tmp/prop2-t4-$$.xml; php .superpowers/minimax/propagacion-r2/junit.php /tmp/prop2-t4-$$.xml total>0'
bash $S/verificar.sh propagacion-r2 4 'git diff --quiet 4a8e377ce2d8aaf08936f92e95c36471ec6a16fd HEAD -- docs/superpowers/specs/2026-11-28-propagacion-design.md && test -z "$(git ls-files .superpowers/minimax/propagacion-fix)"'
```

## Tarea 5 — Acotar el envoltorio de `tests/Pest.php` y endurecer el publicador (código nuevo)

Hallazgos de la crítica (rondas 1 y 2) sobre el código ya commiteado:

- `tests/Pest.php:62-71`: el envoltorio de `git` reescribe cualquier `remote get-url` que parezca un repo bare a
  `https://github.com/ejemplo/proyecto.git`, en todo `Generador/Propagacion`. Con eso, ningún test puede probar que
  producción rechaza un `origin` local.
- `generador/Propagacion/PublicadorGh.php`: el `push` lee la configuración del proyecto. `http.<url>.proxy`,
  `http.<url>.sslVerify=false`, `remote.origin.proxy` o `credential.*` en `.git/config` pueden desviar la cabecera con
  el token, y un `-c` genérico no gana a `http.<url>.*`. Hereda además variables que la desvían o la imprimen
  (`GIT_CONFIG_*`, `GIT_SSL_*`, `GIT_TRACE*`, `GIT_CURL_VERBOSE`, proxies). `gh pr create` corre con `cwd` en el
  proyecto (sus `git` internos leen la configuración ajena, incluido `core.fsmonitor`), hereda `GH_REPO`,
  `GH_ENTERPRISE_TOKEN`, `GITHUB_TOKEN`, `GH_CONFIG_DIR` y `GH_DEBUG`, y elige el repo por su cuenta.
  `comprobarOrigen` solo exige el prefijo `https://github.com/`.

Cambios:

1. `tests/Pest.php` (el envoltorio se queda, acotado):
   - `GIT_TEMPLATE_DIR` sigue exportado dentro del envoltorio, como hoy (un `putenv` no llega a los `Process` con
     entorno propio de los tests literales). Se conserva `mkdir($plantilla.'/hooks')` solo cuando
     `str_contains($this::class, 'RegeneradorYPublicadorTest')` (ese test escribe `.git/hooks/pre-push` sin `mkdir`).
   - La reescritura de `remote get-url` queda solo para `RegeneradorYPublicadorTest`, y solo si la salida coincide
     con la ruta exacta, con un `case` de sh:
     `case "$salida" in <tmp>/prop-t3-[0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f]/remoto.git) … ;; *) printf '%s\n' "$salida" ;; esac`,
     con `<tmp>` = `sys_get_temp_dir()` pasado por `escapeshellarg`. `$git` y `$plantilla` se interpolan con
     `escapeshellarg`. Fuera de esa clase y esa ruta, la salida de `git` pasa tal cual. El comentario del archivo
     dice que la reescritura existe solo porque `RegeneradorYPublicadorTest` es literal y no se puede editar, y que
     desaparece si deja de serlo, y que el `case` también se activa con un `commit -m` que mencione `get-url` (es
     inofensivo porque solo reescribe la ruta exacta); el comentario no repite la URL `https://github.com/ejemplo/proyecto.git`.
   - Los tests de aceptación literales no se editan.
2. `generador/Propagacion/PublicadorGh.php`:
   - `comprobarOrigen` usa `remote get-url --push --all origin`, exige exactamente una línea y la valida con
     `^https://github\.com/([A-Za-z0-9](?:[A-Za-z0-9-]{0,38}))/(?!\.{1,2}(?:\.git)?/?$|\.git/?$)([A-Za-z0-9._-]{1,100}?)(?:\.git)?/?$` con modificador `D` (sin salto de línea final).
     Si hay cero o más de una línea, o no coincide (ruta local, `file://`, `userinfo@`, más segmentos, repo `.` o
     `..`), → `ErrorDePropagacion` **antes** de pedir el token.
   - Antes de `comprobarOrigen` y antes del token, si `git config --local --includes --name-only --get-regexp '^(http\..*|url\..*|remote\.origin\.(proxy|vcs)|credential\..*)$'`
     sale con 0 y lista claves → `ErrorDePropagacion` que las nombra (nunca sus valores); sale con 1 y salida vacía →
     limpio; cualquier otro código (config corrupta, regex inválida) → `ErrorDePropagacion` («no pude leer la
     configuración»). La lectura se hace con `config --local --includes --name-only --get-regexp '<re>'` y se repite
     con `config --worktree --includes --name-only --get-regexp '<re>'` (`.git/config.worktree` con
     `extensions.worktreeConfig`); una clave en cualquiera de las dos rechaza. Esto incluye `credential.helper` local: un proyecto con credencial propia configurada se rechaza
     antes del token y el usuario la quita antes de propagar. Se mantienen los `-c`
     actuales y se agregan `-c http.sslVerify=true -c http.proxy= -c http.extraHeader= -c core.askPass= -c push.gpgSign=false`.
   - La limpieza vive en `PublicadorGh::entorno()` y vale para todo proceso del publicador (`remote get-url`,
     `config --get-regexp`, `gh auth token`, `push`, `pr create`); la única excepción es `GH_CONFIG_DIR`, que no se
     quita en `gh auth token` porque ahí vive el token de `--user`. Quita `GIT_CONFIG_PARAMETERS`, `GIT_CONFIG_COUNT`, toda `GIT_CONFIG_KEY_*` y
     `GIT_CONFIG_VALUE_*`, `GIT_CONFIG_GLOBAL`, `GIT_CONFIG_SYSTEM`, `GIT_SSL_NO_VERIFY`, `GIT_SSL_CAINFO`,
     `GIT_SSL_CAPATH`, `SSL_CERT_FILE`, `SSL_CERT_DIR`, `CURL_CA_BUNDLE`, `GIT_PROXY_SSL_*`, toda `GIT_TRACE*`, `GIT_CURL_VERBOSE`, `HTTPS_PROXY`, `https_proxy`,
     `ALL_PROXY`, `all_proxy`, `GH_REPO`, `GH_ENTERPRISE_TOKEN`, `GITHUB_ENTERPRISE_TOKEN`, `GITHUB_TOKEN`, `GH_CONFIG_DIR`, `GH_DEBUG` y `DEBUG`. Fija
     `GIT_CONFIG_NOSYSTEM=1` y `GIT_TRACE_REDACT=1`, y después agrega `GH_TOKEN` y `GH_HOST=github.com`.
   - **Quitar = asignar `false`, no `unset`.** Symfony Process vuelve a sumar el entorno heredado
     (`vendor/symfony/process/Process.php:333,343`, `getDefaultEnv()` en `:1738-1742`) y solo elimina una clave con
     valor `false` (`:372`). `PublicadorGh::entorno()` y `Git::entorno()` asignan `false` a cada clave quitada;
     las claves con comodín (`GIT_CONFIG_KEY_*`, `GIT_CONFIG_VALUE_*`, `GIT_TRACE*`, `GIT_PROXY_SSL_*`) se buscan en
     `getenv() + $_ENV + $_SERVER`. El tipo de retorno pasa a `array<string, string|false>`. Esto corrige también
     `Git::REDIRECCIONES` (`generador/Propagacion/Git.php:38-45,76-79`), que hoy tiene el mismo defecto (por ejemplo,
     `GIT_DIR` exportado cuando el comando corre desde un hook).
   - `gh pr create` recibe exactamente `[$gh, 'pr', 'create', '--repo', "$dueño/$repo", '--head', $rama, '--title',
     $titulo, '--body-file', $archivo]` (dueño y repo: los grupos de la expresión anterior). Sigue corriendo con `cwd`
     en el proyecto (así no cambia cómo `gh` resuelve la rama), pero sus `git` internos no pueden leer configuración
     peligrosa del proyecto: el entorno de `gh` fija, después de la limpieza, `GIT_CONFIG_COUNT=2`,
     `GIT_CONFIG_KEY_0=core.fsmonitor`, `GIT_CONFIG_VALUE_0=false`, `GIT_CONFIG_KEY_1=core.hooksPath` y
     `GIT_CONFIG_VALUE_1=/dev/null` (la configuración por entorno gana a la local).
   - `sinToken()` reemplaza también `base64_encode('x-access-token:'.$token)`.
   - `CHANGELOG.md`, bajo `## Sin publicar`: una línea con los rechazos nuevos (origin que no es un único repo de
     github.com, configuración `http.*`/`url.*`/`credential.*`/`remote.origin.proxy|vcs` local) y el cambio de
     comportamiento: el push ya no hereda proxy ni CA del entorno (`HTTPS_PROXY`, `SSL_CERT_FILE`, …); quien los
     necesite los configura en `~/.gitconfig`. El mensaje de error del push lo dice.
3. `tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php` (no literal; este plan autoriza editarlo):
   el caso que escribe `credential.helper` en el `.git/config` del proyecto (`:129-159`, el helper se escribe en `:133`) pasa a esperar
   `ErrorDePropagacion` con `credential.helper` en el mensaje y sin `auth token` en el log del `gh` falso. Se agrega
   un caso positivo con origen válido y sin configuración local, con `->with([...])` sobre los mismos tres orígenes
   (https, ssh corto, ssh largo), que verifica `PUSH_URL=https://github.com/ejemplo/proyecto.git`, `PUSH_GH_TOKEN` y
   `CRED password=`. Otro caso pone `putenv('HOME=<tmp>')` con un `<tmp>/.gitconfig` cuyo `credential.helper` entrega
   `MALO` (restaurado en `finally`) y comprueba que el log no contiene `MALO`.
4. Test nuevo, editable (no literal): `tests/Generador/Propagacion/PublicadorEndurecidoTest.php`. Usa
   `new PublicadorGh($ghFalso)` sin segundo argumento, o sea el `git` real del PATH (el envoltorio), salvo el último
   caso. El `beforeEach` pone `putenv('GIT_ALLOW_PROTOCOL=file')` y el `afterEach` lo restaura: así ningún push
   https sale a la red, ni en el rojo ni ante una regresión (esa variable no entra en la lista que se quita).
   Casos, con títulos de `it()` exactos:
   - `rechaza un origin que es una ruta local`: `origin` real creado por `init --bare` en
     `sys_get_temp_dir().'/prop-t3-'.bin2hex(random_bytes(4)).'/remoto.git'` (la misma forma que el test literal,
     borrado en `afterEach`), para que solo pase si el envoltorio filtra también por clase → `ErrorDePropagacion`, sin
     `auth token` en el log del `gh` falso. Prueba que el envoltorio ya no maquilla un bare fuera de
     `RegeneradorYPublicadorTest`.
   - `rechaza origins que no son un repo de github.com` (dataset): `file:///…/bare.git`, `https://tok@github.com/x/y.git`,
     `https://github.com/x/..`, `https://github.com/x/.git`, `https://github.com/x/y/z.git` → `ErrorDePropagacion` sin `auth token`. Los dos
     primeros ya fallan hoy por el prefijo; el dataset no cuenta como rojo.
   - `rechaza dos pushurl`: `origin` con dos `pushurl` (uno de github.com y otro de `ejemplo.invalid`) →
     `ErrorDePropagacion` sin `auth token`.
   - `rechaza configuración http local que desvía la credencial`: `origin` = `https://github.com/ejemplo/proyecto.git`
     (no hay red: se rechaza antes del push), `.git/config` con `http.https://github.com/.sslVerify=false` y
     `http.https://github.com/.proxy=http://ejemplo.invalid` → `ErrorDePropagacion` cuyo mensaje contiene
     `http.https://github.com/.sslverify` y no contiene `ejemplo.invalid`; sin `auth token` ni `push`.
   - `rechaza una configuración local ilegible`: `.git/config` corrupto → `ErrorDePropagacion` cuyo mensaje contiene
     `configuración`.
   - En `tests/Generador/Propagacion/GitProcesoTest.php` (no literal; este plan autoriza agregarle un caso):
     `Git::proceso ignora GIT_DIR heredado`, con `putenv`, `$_SERVER['GIT_DIR']` y `$_ENV['GIT_DIR']` apuntando a
     otro repo, restaurados en `finally`.
   - `rechaza configuración url local`: `url."https://github.com/otro/".insteadOf=https://github.com/ejemplo/` en
     `.git/config` → `ErrorDePropagacion` sin `auth token`.
   - `rechaza configuración http en config.worktree`: `extensions.worktreeConfig=true` y `http.proxy` en
     `.git/config.worktree` → `ErrorDePropagacion` sin `auth token`.
   - `no hereda variables que desvían o imprimen la credencial`: usa `new PublicadorGh($ghFalso, $gitFalso)`. El
     `gh` falso registra `ARGS $*`, `env` y `pwd` en cada llamada; en `auth token` imprime el token falso, en
     `pr create` una URL, y en lo demás sale con 1. El
     `git` falso registra `env` y `pwd`, hace `exec git` salvo en `push`, donde sale con 0 sin empujar. Origen válido. Pone cada valor inocuo con `putenv`, `$_SERVER[$k]` y `$_ENV[$k]` (restaurando los tres en `finally`): (`GIT_CONFIG_PARAMETERS="'user.name=x'"`,
     `GIT_SSL_NO_VERIFY=1`, `GIT_TRACE_CURL=1`, `SSL_CERT_FILE=/dev/null`, `GH_REPO=otro/repo`, `GITHUB_TOKEN=falso2`)
     y los restaura en `finally`, con el patrón de `PublicadorEmpujaConLaCuentaTest.php:163-170`. Asserta que los
     dos logs no están vacíos, que contienen `GH_HOST=github.com` y `GH_TOKEN=<token falso>`, que no aparece
     ninguno de los valores puestos (`GIT_SSL_NO_VERIFY=1`, `GH_REPO=otro/repo`, `GITHUB_TOKEN=falso2`, …), que `gh pr create` lleva `--repo ejemplo/proyecto` y que su entorno lleva
     `GIT_CONFIG_KEY_0=core.fsmonitor` y `GIT_CONFIG_VALUE_0=false`.

Verificación:

El rojo se registra con `tests/Pest.php` y `generador/Propagacion/PublicadorGh.php` y `generador/Propagacion/Git.php` en su estado de `d9caf0f8`
(antes del código de producción; si ya cambiaron: `git checkout d9caf0f80a4238fab508aa389592fea8a18e80a2 -- tests/Pest.php generador/Propagacion/PublicadorGh.php generador/Propagacion/Git.php`,
correr el rojo y restaurar con `git checkout HEAD -- tests/Pest.php generador/Propagacion/PublicadorGh.php generador/Propagacion/Git.php`). El rojo
se registra ANTES de tocar código de producción; si ya hay cambios sin commit en esos tres archivos, se commitean
primero: nunca se restaura sobre cambios sin commitear.

```
bash $S/verificar.sh propagacion-r2 5 --rojo '~/bin/carga-segura prop2-t5r -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion/PublicadorEndurecidoTest.php --colors=never --log-junit /tmp/prop2-r5-$$.xml; php .superpowers/minimax/propagacion-r2/junit.php /tmp/prop2-r5-$$.xml "fallan=rechaza un origin que es una ruta local" "fallan=rechaza configuración http local" "fallan=no hereda variables" && exit 1; echo "ROJO INVALIDO"; exit 0'
bash $S/verificar.sh propagacion-r2 5 '~/bin/carga-segura prop2-t5 -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Propagacion --colors=never --log-junit /tmp/prop2-t5-$$.xml; php .superpowers/minimax/propagacion-r2/junit.php /tmp/prop2-t5-$$.xml total>0'
bash $S/verificar.sh propagacion-r2 5 'test "$(grep -c "https://github.com/ejemplo/proyecto.git" tests/Pest.php)" = 1 && grep -qF "prop-t3-[0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f][0-9a-f]/remoto.git)" tests/Pest.php && grep -q RegeneradorYPublicadorTest tests/Pest.php'
bash $S/verificar.sh propagacion-r2 5 'grep -qF "Git::proceso ignora GIT_DIR heredado" tests/Generador/Propagacion/GitProcesoTest.php && for t in "rechaza dos pushurl" "rechaza configuración http en config.worktree" "rechaza una configuración local ilegible" "rechaza configuración url local" "no hereda variables que desvían o imprimen la credencial"; do grep -qF "$t" tests/Generador/Propagacion/PublicadorEndurecidoTest.php || exit 1; done; grep -q MALO tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php && grep -q HOME tests/Generador/Propagacion/PublicadorEmpujaConLaCuentaTest.php'
bash $S/verificar.sh propagacion-r2 5 '~/bin/carga-segura prop2-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G generador/Propagacion/PublicadorGh.php generador/Propagacion/Git.php'
```

El rojo sale con 1 solo si el junit muestra los tres casos con `<failure>`/`<error>` (lo comprueba
`.superpowers/minimax/propagacion-r2/junit.php`, auxiliar del arquitecto commiteado con el plan); si no, sale con 0 e imprime
«ROJO INVALIDO», y hay que revisar la salida (que los tres fallen por la aserción y no por el arnés) antes de darlo
por bueno. La prueba real del alcance del envoltorio es el caso `rechaza un origin que es una ruta local`.

Esperado: el rojo falla por las aserciones nuevas (no por el arnés), y luego toda la carpeta en verde sin avisos.
Commit local por ítem con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA.

## Verificación final

Local, liviano, registrado con `verificar.sh propagacion-r2 final`:

```
bash $S/verificar.sh propagacion-r2 final '~/bin/carga-segura prop2-pint -- ./vendor/bin/pint --test generador/Propagacion generador/Consola/ComandoUpgrade.php tests/Generador/Propagacion tests/Pest.php'
bash $S/verificar.sh propagacion-r2 final 'cmp .superpowers/minimax/propagacion/adjuntos/PropagadorTest.php.txt tests/Generador/Propagacion/PropagadorTest.php && cmp .superpowers/minimax/propagacion/adjuntos/RegeneradorYPublicadorTest.php.txt tests/Generador/Propagacion/RegeneradorYPublicadorTest.php && cmp .superpowers/minimax/propagacion/adjuntos/ComandoUpgradePropagaTest.php.txt tests/Generador/Propagacion/ComandoUpgradePropagaTest.php'
bash $S/verificar.sh propagacion-r2 final 'for f in generador/Propagacion/*.php generador/Consola/ComandoUpgrade.php; do ~/bin/carga-segura prop2-rt -- red-team-fuzzer --todo "$f" || exit 1; done'
bash $S/verificar.sh propagacion-r2 final 'for f in generador/Propagacion/*.php generador/Consola/ComandoUpgrade.php; do ~/bin/carga-segura prop2-upd -- universal-pattern-detector --with-semgrep --todo "$f" || exit 1; done'
```

Remoto (PHPStan nivel 8, Pint, la suite `tests/Generador` y el resto del CI), con el comando literal de «Evidencia
remota» del brief de dev-8c, sin tolerar ningún check. Requisito previo: los arreglos de los dos rojos de develop
(PR #178, `composer audit` por Filament; PR #184, gitleaks sobre el historial completo) ya están en develop y la
rama los trae. El push, el PR y esta marca los hace el arquitecto; `P` se reemplaza por el número del PR:

```
GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh propagacion-r2 final 'test "$(gh pr view 178 -R buguenocesar92/hefesto-scaffold --json state -q .state)" = MERGED && test "$(gh pr view 184 -R buguenocesar92/hefesto-scaffold --json state -q .state)" = MERGED && git fetch -q origin develop && git merge-base --is-ancestor origin/develop HEAD'
GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh propagacion-r2 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping" && test -n "$(gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket")"'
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
- Código nuevo fuera de la Tarea 5 (la Tarea 5 incluye `Git::entorno()` y `Git::REDIRECCIONES`).
- Riesgo aceptado: si un test de `Generador/Propagacion` muere por un error fatal, el `afterEach` no restaura
  `PATH` ni `GIT_TEMPLATE_DIR` para el resto de ese proceso de Pest. Las suites de CI corren en procesos propios.
- Push, PR y la marca remota durante la construcción: los hace el arquitecto.
- Efecto aceptado del arnés: `GIT_TEMPLATE_DIR` sin `hooks/` cambia también el `git init` de los tests no
  literales de la carpeta; ninguno de ellos prueba hooks salvo `RegeneradorYPublicadorTest`.
- Arreglar los rojos previos del CI de develop (`composer audit` por los avisos de Filament, PR #178; gitleaks sobre
  el historial completo, PR #184): son de otros carriles.

PLAN_LISTO
