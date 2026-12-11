# Plan graduar-g3 — compuerta de `scaffold graduar`: registro 21.719, Pest, PHPStan, WCAG ejecutado y E2E aprobados, en un worktree desechable

Worktree `~/ai-worktrees/hefesto-graduar-g3` · rama `feature/graduar-g3` · base: `feature/graduar` con G1 integrado
(3cb03d1: `generador/Graduar/{OrigenMvp,Paso,ResultadoDePaso,ContextoDeGraduacion,EstadoDeGraduacion,
IdentidadDeGraduacion,EscrituraSegura,Caminos,ErrorDeGraduacion}.php` presentes).
Spec: `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` (§0 D3/D4, §6.2 fase 4, §6.2.1 contrato, §10 carril G3).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
El estado del arquitecto se indexa por la ruta del repo: sellar y verificar DESDE el worktree de G3.
Revisión 3 (29-nov): la compuerta corre TODO en un worktree desechable del commit probado y ejecuta ella misma la
auditoría WCAG (contrato de dev-8d). Integra también las decisiones del arquitecto que la revisión 2 dejó solo
anotadas (`HOME` aislado, sin sockets, `--salida` del registro). Planes anteriores: `graduar-g3.plan.v1.md` y
`graduar-g3.plan.v2.md`.

## Diagnóstico

- API real de G1 que G3 consume: `Paso::nombre()/ejecutar(ContextoDeGraduacion)` (`Paso.php:19-26`),
  `ResultadoDePaso::ok(array)/rechazo(string)` (`ResultadoDePaso.php:28-38`), `OrigenMvp::desde()` (lanza
  `ErrorDeGraduacion` con el motivo, `OrigenMvp.php:52`), `OrigenMvp::e2eAprobados()` (`list<{id,ruta,sha256}>`, con
  `ruta` relativa a la raíz que se le pasó, `OrigenMvp.php:99,183`), `ContextoDeGraduacion->origen->raiz`,
  `->dirGraduacion`, `->estado()` (`ContextoDeGraduacion.php:17-28`), `EstadoDeGraduacion::cargar(string $dir,
  IdentidadDeGraduacion)` y `->datosDe(string $paso): ?array` (null si el paso no está hecho,
  `EstadoDeGraduacion.php:46,139`), `IdentidadDeGraduacion::de(OrigenMvp, $motor, $modo)`,
  `Caminos::sinEnlace()/dentroDe()` (`Caminos.php:28,41`).
- `graduacion/` vive dentro del MVP y `ComandoGraduar` le escribe `.gitignore` = `"*\n!.gitignore\n"`
  (`generador/Consola/ComandoGraduar.php:293`): lo que la compuerta escribe en `graduacion/compuerta/` queda ignorado y
  no ensucia el árbol. Pero ese `.gitignore` SÍ se versiona: en la primera corrida está sin seguimiento y
  `git status --porcelain --untracked-files=all` lo muestra como `?? graduacion/.gitignore`. Como lo que se prueba es
  el commit (en un worktree), esa única línea se tolera en P2; cualquier otra es árbol sucio.
- **`EscrituraSegura` real solo tiene `escribir(string $ruta, string $contenido, ?string $temporal)` y
  `temporalUnico()`** (`EscrituraSegura.php:36,77`): niega enlaces en el archivo y en su directorio inmediato, pero no
  borra, no crea directorios y no comprueba «dentro del MVP» (eso lo hace `Caminos::dentroDe`). Para que todo lo que
  la compuerta crea o borra por su cuenta pase por ahí hay que **agregarle** `directorio()`, `borrar()` y
  `borrarArbol()` (Tarea 3; toca un archivo de G1).
- `OrigenMvp::verificarE2e` interpola el `id` sin validarlo (`OrigenMvp.php:142-145` solo exige string no vacío; lo
  interpola en `:149`, `:154`, `:159`, `:166`, `:173`, `:180`): un id con un RUT o un nombre termina en el motivo y
  en `estado.json`. `esSlug()` ya existe (`OrigenMvp.php:221-224`). Se corrige en `OrigenMvp` (Tarea 3).
  `OrigenMvp::leerJson` interpola la ruta absoluta en dos mensajes (`OrigenMvp.php:55,237,242`): la compuerta la
  recorta antes de propagar el mensaje (ver P3).
- **Worktree desechable (cambio de diseño, 29-nov).** En la v1 el proyecto graduado es el repo del MVP (spec §10),
  pero la compuerta ya no corre en el árbol del operador: crea `git worktree add --detach
  <mvp>/graduacion/compuerta/arbol <sha>` y corre todo ahí. El árbol del operador nunca se modifica, así que «árbol
  limpio» se mira una sola vez al inicio (para saber qué commit se prueba) y no hacen falta las re-verificaciones de
  HEAD y de árbol al final. Un worktree recién creado no trae nada ignorado: ni `vendor/` (`.gitignore:11`), ni
  `node_modules/`, ni `.env`, ni `public/build`. Hay que instalar y preparar dentro de él.
- `composer.json` de un proyecto generado declara repositorios `vcs` privados de Hefesto (`composer.json:99-111`:
  `hefesto-laravel-shared`, `-ui`, `-candados`): `composer install` en el worktree necesita credencial de GitHub, y con
  `HOME` aislado no ve el `auth.json` del operador. Va por `GRADUAR_COMPOSER_AUTH` → `COMPOSER_AUTH`, solo a esa
  orden y con `--no-scripts` (los scripts del MVP corren después, en otra orden, sin la credencial).
- Contrato de dev-8d, registro (`feature/registro-21719`, `app/Console/Commands/RegistroTratamiento.php`):
  `registro:tratamiento --estricto --formato=json --salida=<ruta .json relativa al proyecto>` escribe SOLO ese archivo
  (`:49,136`), crea la carpeta (`:125`), rechaza rutas absolutas, con `..` o que salgan del proyecto con código 2
  (`:57-61,221-236`), sale 1 si falta un obligatorio (`:77-81`) y **no lee la base de datos** (`:19`): no recibe
  `DB_URL`. La versión anterior del comando trataba `--salida` como carpeta: con una ruta `.json` deja un DIRECTORIO
  con ese nombre; así se detecta el comando viejo.
- Contrato de dev-8d, WCAG (`feature/wcag-ci`, `.github/workflows/accesibilidad.yml:122-176` y `e2e/`): el job hace
  `composer install`, `cp .env.example .env`, `MFA_SHOW_CODE=true`, `php artisan key:generate`, `npm ci`,
  `npm run build`, `php artisan migrate --force --seed`, y en `e2e/`: `npm ci`, `npx playwright install chromium`,
  `npm run test:wcag` (`playwright test --config wcag.config.ts`, `e2e/package.json`) y `npm run wcag:comprobar`
  (`node wcag/comprobar.ts`: sale 1 si no hay informe, si `commit` no es 40 hex o si `ok !== true`,
  `e2e/wcag/comprobar.ts:27-48`). El informe queda en `<proyecto>/storage/a11y/wcag-report.json`
  (`e2e/wcag/rutas.ts:14-20`) con `version: 1`, `estandar: 'WCAG22AA'`, `ok`, `commit`. El `commit` sale de
  `GITHUB_SHA` y, si no está, de `git -c core.fsmonitor=false rev-parse HEAD` con cwd `e2e/`
  (`e2e/wcag/informe.ts:251-259`, `consolidar.ts:38-40`): en el worktree, sin `GITHUB_SHA`, es el commit probado.
  El servidor lo levanta Playwright (`php ../artisan serve --port=<puerto de BASE_URL>`,
  `e2e/playwright.config.ts:42-46`) y **solo con `CI` definido se niega a reusar un servidor ya abierto**
  (`reuseExistingServer: !process.env.CI`): sin `CI=1` los E2E podrían correr contra un servidor del operador con otra
  base. Por eso `CI=1` va en todas las órdenes que abren navegador.
- La plantilla actual del scaffold tiene `testDir: './tests'` (`e2e/playwright.config.ts:10`); un MVP con esa config
  no cubre `e2e/recorridos` ni `e2e/api` y la compuerta lo rechaza (correcto: lo aprobado no se correría). Que la
  fábrica emita una config que los cubra es de dev-1b.
- G2 (`graduar-g2.plan.md`, paso `verificacion`) ya registra `['verificacion']['destino_sha256']` =
  `UrlPostgres::huella()` = `hash('sha256', strtolower("<host>:<puerto>/<base>"))`, puerto 5432 por omisión
  (plan G2 `:124-125,260-262`). G3 calcula la MISMA fórmula (todo en minúsculas, base incluida).
- Symfony Process `v8.1.10` ya está; no se agregan dependencias. Patrón del repo: orden en arreglo, sin shell, con
  timeout (`generador/Operaciones/EjecutarHerramienta.php:72`).
- **Process hereda TODO el entorno**: `vendor/symfony/process/Process.php:333` mezcla `$env` con `getDefaultEnv()`,
  y la única forma de quitar una variable heredada es pasarla con valor `false` (`Process.php:372`).
  `getDefaultEnv()` (`Process.php:1738-1742`) toma `getenv()` intersectado con `$_SERVER` más `$_ENV`: el test del
  ejecutor real debe fijar la variable en `putenv`, `$_ENV` y `$_SERVER` a la vez, o no la ve heredada y pasa en falso.
- Las suites del MVP son código del cliente: con una lista negra, `DATABASE_URL`, `CREDENTIALS_JSON` o
  `GRADUAR_ORIGEN_URL` (datos REALES, spec §6.1) le llegan. El ejecutor real usa **lista blanca**, y `HOME` no está en
  ella: la compuerta pasa uno propio (`graduacion/compuerta/home`) para que ese código no lea `~/.npmrc`, llaves ni
  `auth.json` del operador.
- Laravel deja que los parámetros de consulta de `DB_URL` pisen `host`/`port`/`database`
  (`ConfigurationUrlParser`: las opciones de la query se fusionan al final): `postgres://u@127.0.0.1/x_test?host=otro`
  conectaría a `otro`. La validación de la URL limita también la query.
- git en un repo ajeno puede ejecutar su `core.fsmonitor`: las órdenes git van con `-c core.fsmonitor=false`.
- Playwright JSON (docs oficiales): `PLAYWRIGHT_JSON_OUTPUT_FILE` = ruta del reporte con `--reporter=json`;
  estructura `config.rootDir`, `config.projects[]{testDir}`, `suites[]{file, specs[], suites[]}`,
  `specs[]{file, tests[]}`, `tests[]{status: expected|unexpected|flaky|skipped, results[]{status}}`. `spec.file` es
  relativo a `config.rootDir`: el cruce con `e2e_aprobados[].ruta` (relativa a la raíz del árbol) se hace por ruta
  absoluta normalizada.
- Tests del generador: Pest en `tests/Generador/**`, ayudas de G1 en `tests/Generador/Graduar/ayudas.php`
  (`Prueba::mvp()`, `Prueba::dir()`, `Prueba::modificarMvp()`, `Prueba::limpiar()`, se cargan con `require_once`),
  fixture `tests/Generador/fixtures/mvp-minimo/` (solo `mvp.json`, `scaffold.json` y
  `e2e/recorridos/alta-orden.spec.ts`; los tests agregan lo demás en la copia, el fixture no se toca). PHPStan 8
  analiza `generador`. Candados vigentes: `NingunCandadoUsaToContainConMensajeTest` (nunca
  `->not->toContain($x, $mensaje)`) y `LosTestsQueEjecutanHerramientasTest:31-39` (nada de
  `exec/shell_exec/passthru/system`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** La compuerta es UNA secuencia fija de órdenes y comprobaciones
  que deben pasar todas, en un orden que no varía ni se configura: métodos privados de `PasoCompuerta` en orden, con
  un `try/finally` que quita el worktree. Chain of Responsibility no calza (ningún eslabón «delega» el caso: todos
  deben aprobar) y una interfaz por comprobación agregaría indirección sin un segundo consumidor. La interfaz
  `Ejecutor` es una costura de prueba (inyección de dependencias), no un Strategy con variantes de negocio. El `Paso`
  (Command) ya lo puso G1. Si `PasoCompuerta` crece demasiado para PHPStan o para leerse, se puede partir en clases
  `final` internas del mismo namespace (p. ej. `ArbolDeCompuerta`, `AuditoriaWcag`): es extracción de clase, no un
  patrón, y el contrato observable (órdenes, motivos, datos) es el de abajo.

## Contrato

### Cambios en archivos de G1 (los únicos; Tarea 3)

`generador/Graduar/EscrituraSegura.php` — se agregan tres métodos estáticos entre `escribir()` (termina en `:74`) y
`temporalUnico()` (`:77`); `escribir()` no cambia:

```php
/** Crea $dir (UN nivel, 0700) si no existe. @throws ErrorDeGraduacion */
public static function directorio(string $dir, string $raiz): void;
// 1. Caminos::sinEnlace($dir, "el directorio «{$dir}»")
// 2. dirname($dir) no es directorio, o !Caminos::dentroDe(dirname($dir), $raiz) → ErrorDeGraduacion("el directorio «{$dir}» queda fuera del MVP.")
// 3. existe y no es directorio → ErrorDeGraduacion("«{$dir}» no es un directorio.")
// 4. si no existe: mkdir($dir, 0o700) (no recursivo); falla → ErrorDeGraduacion("no se pudo crear {$dir}.")
// 5. !Caminos::dentroDe($dir, $raiz) → mismo mensaje que 2

/** Borra el archivo si existe. Nunca sigue un enlace. @throws ErrorDeGraduacion */
public static function borrar(string $ruta, string $raiz): void;
// 1. Caminos::sinEnlace(dirname($ruta), "el directorio «…»") y Caminos::sinEnlace($ruta, "el archivo «{$ruta}»")
// 2. dirname($ruta) no es directorio → return (nada que borrar)
// 3. !Caminos::dentroDe(dirname($ruta), $raiz) → ErrorDeGraduacion("el archivo «{$ruta}» queda fuera del MVP.")
// 4. no existe → return; es directorio → ErrorDeGraduacion("«{$ruta}» no es un archivo.")
// 5. unlink falla → ErrorDeGraduacion("no se pudo borrar {$ruta}.")

/** Borra $dir con todo lo que tiene. Un enlace de adentro se QUITA, nunca se recorre. @throws ErrorDeGraduacion */
public static function borrarArbol(string $dir, string $raiz): void;
// 1. Caminos::sinEnlace(dirname($dir), "el directorio «…»") y Caminos::sinEnlace($dir, "el directorio «{$dir}»")
// 2. no existe → return; no es directorio → ErrorDeGraduacion("«{$dir}» no es un directorio.")
// 3. !Caminos::dentroDe($dir, $raiz), o realpath($dir) === realpath($raiz) → ErrorDeGraduacion("el directorio «{$dir}» queda fuera del MVP.")
// 4. RecursiveIteratorIterator(new RecursiveDirectoryIterator($dir, FilesystemIterator::SKIP_DOTS), CHILD_FIRST),
//    SIN FOLLOW_SYMLINKS: is_link o no-directorio → unlink; directorio → rmdir; al final rmdir($dir).
// 5. cualquier unlink/rmdir que falle → ErrorDeGraduacion("no se pudo borrar {$dir}.")
```

`generador/Graduar/OrigenMvp.php:142-145` — después del chequeo de string no vacío y ANTES de cualquier
interpolación (`:149`): `if (! self::esSlug($id)) { throw new ErrorDeGraduacion('id de E2E inválido'); }` (mensaje
EXACTO, sin el valor; `esSlug` = `/^[a-z0-9-]+$/`, `OrigenMvp.php:221-224`). Nada más cambia en `OrigenMvp`.

### Clases nuevas

Namespace `Generador\Graduar\Compuerta`, carpeta `generador/Graduar/Compuerta/`:

```php
interface Ejecutor {
    /** @param list<string> $cmd @param array<string,string> $env  variables explícitas (siempre llegan) */
    public function ejecutar(array $cmd, string $cwd, array $env, int $timeout): ResultadoDeEjecucion;
}
final readonly class ResultadoDeEjecucion {
    public const int TIEMPO_AGOTADO = 124;
    public function __construct(public int $codigo, public string $salida) {}
}
final readonly class EjecutorDeProcesos implements Ejecutor {
    /** Lo ÚNICO que el hijo hereda del proceso. Lista blanca. HOME y GITHUB_SHA NO están. */
    public const array HEREDABLES = ['PATH', 'LANG', 'LC_ALL', 'TZ', 'CI', 'NODE_OPTIONS', 'PLAYWRIGHT_BROWSERS_PATH'];
    // Sin constructor con parámetros. Symfony Process con $cmd en arreglo (nunca shell), $cwd, timeout en segundos.
    // Entorno del hijo = (heredadas cuyo nombre está EXACTO en HEREDABLES) + $env. Toda otra variable heredada se
    // pasa con valor false (Process.php:372). Candidatas = claves string de getenv() ∪ $_ENV ∪ $_SERVER.
    // $env gana sobre lo heredado y siempre llega, esté o no en HEREDABLES.
    // Timeout: captura ProcessTimedOutException → ResultadoDeEjecucion(124, 'tiempo agotado tras <N> s').
    // salida = stdout + stderr.
}
final readonly class UrlLocal {
    /** @param list<string> $sufijos  @throws ErrorDeGraduacion (el motivo nunca contiene la URL, el host ni la base) */
    public static function desde(#[\SensitiveParameter] ?string $url, string $variable, string $que, array $sufijos): self;
    public function huella(): string;                 // hash('sha256', strtolower("{$host}:{$puerto}/{$base}"))
    public function mismaBaseLocalQue(self $otra): bool; // mismo puerto y misma base (minúsculas); el host no cuenta: ambos son esta máquina
    public function url(): string;                    // la original, para DB_URL
    public function __debugInfo(): array;             // ['url' => '***']
}
final readonly class ReporteDePlaywright {
    public static function leer(string $ruta): ?self;          // null si no existe, es enlace, no es JSON o falta config.rootDir/suites
    /** @return 'verde'|'no-ejecutado'|'inestable'|'rojo' */
    public function estadoDe(string $rutaAbsoluta): string;
    /** @return list<string> rutas absolutas normalizadas de cada spec.file ejecutado (status ≠ skipped) */
    public function archivosEjecutados(): array;
    /** ¿algún config.projects[].testDir (o config.rootDir si no hay projects) es $dirAbsoluto o un ancestro suyo? */
    public function cubre(string $dirAbsoluto): bool;
}
final readonly class PasoCompuerta implements \Generador\Graduar\Paso {
    public function __construct(
        private Ejecutor $ejecutor,
        #[\SensitiveParameter] private ?string $urlDeVerificacion,
        #[\SensitiveParameter] private ?string $urlDeWcag,
        #[\SensitiveParameter] private ?string $composerAuth = null,
    );
    /** new EjecutorDeProcesos + getenv de GRADUAR_VERIFICACION_URL, GRADUAR_WCAG_DB_URL y GRADUAR_COMPOSER_AUTH (vacía o ausente → null) */
    public static function desdeEntorno(): self;
    public function nombre(): string;                         // 'compuerta-e2e'
    public function ejecutar(ContextoDeGraduacion $ctx): ResultadoDePaso;
}
```

**Normalización de rutas** (una sola función privada, usada en ambos lados del cruce): `realpath($p)` si existe; si
no, léxica (resuelve `.`/`..`, colapsa `/`, sin `/` final).

**`UrlLocal::desde($url, $variable, $que, $sufijos)`**, en este orden (motivos EXACTOS; `<VAR>` = `$variable`):
1. null o vacía → `falta <VAR> (<que>)`.
2. no calza `#^postgres(ql)?://#i` → `<VAR> no es una URL postgres://`.
3. `parse_url` falla, no hay `host` en la autoridad, el host (minúsculas) no es `127.0.0.1` ni `localhost`, o la
   query (`parse_str`) trae la clave `host` → `<VAR> debe ser local (127.0.0.1 o localhost)`. Sin sockets en la v1:
   `postgres:///base?host=/ruta` cae acá.
4. La query trae cualquier clave distinta de `sslmode` → `<VAR> trae parámetros no permitidos`.
5. Base = `path` sin la `/` inicial; debe calzar `/^[A-Za-z0-9_]+$/` y terminar en alguno de `$sufijos` → si no:
   `la base de <VAR> debe terminar en <sufijos unidos con « o »>`.
`huella()`: `$host` en minúsculas, `$puerto` = `port` de la URL o `5432`, todo el texto en minúsculas (fórmula de
`UrlPostgres::huella()` de G2). Los dos usos:
- verificación: `desde($url, 'GRADUAR_VERIFICACION_URL', 'base de verificación anonimizada', ['_verificacion', '_test'])`
  → motivo 5 `la base de GRADUAR_VERIFICACION_URL debe terminar en _verificacion o _test`;
- WCAG: `desde($url, 'GRADUAR_WCAG_DB_URL', 'base efímera de la auditoría WCAG', ['_test'])` → motivo 5
  `la base de GRADUAR_WCAG_DB_URL debe terminar en _test`.

**Dependencia con G2:** el paso `verificacion` registra `['verificacion']['destino_sha256']` (ya está en el plan de
G2). La compuerta lo lee con `$ctx->estado()->datosDe('verificacion')['verificacion']['destino_sha256']`. G3 no toca
G2 ni usa su `UrlPostgres` (carriles paralelos): sus tests registran ese dato a mano en el estado.

**`ReporteDePlaywright::estadoDe($abs)`**: specs de todas las suites (recursivo) cuya ruta normalizada de
`config.rootDir . '/' . spec.file` es igual a `$abs`. Sin specs, o todos sus tests `skipped` → `no-ejecutado`; algún
test `unexpected` o algún último `results[].status` distinto de `passed` (con test no skipped) → `rojo`; algún
`flaky` → `inestable`; todos `expected` con último resultado `passed` → `verde`. Un test `skipped` mezclado con otros
verdes → `no-ejecutado` (lo aprobado se corre entero).

### `PasoCompuerta::ejecutar`

Nombres usados abajo:
- `$raiz = $ctx->origen->raiz` (el árbol del operador: solo se le pregunta a git y se escribe en `graduacion/compuerta/`);
- `$compuerta = $ctx->dirGraduacion.'/compuerta'`, `$arbol = $compuerta.'/arbol'` (el worktree),
  `$home = $compuerta.'/home'`, `$reporte = $compuerta.'/playwright.json'`,
  `$registro = $arbol.'/graduacion/compuerta/registro-tratamiento.json'`,
  `$informe = $arbol.'/storage/a11y/wcag-report.json'`;
- `$G = ['git', '-c', 'core.fsmonitor=false']`;
- entornos (arreglos explícitos; lo demás lo decide la lista blanca del ejecutor; ninguno lleva `GITHUB_SHA`):
  - `$B = ['APP_ENV' => 'testing', 'HOME' => $home, 'npm_config_cache' => $home.'/.npm']`
  - `$N = $B + ['CI' => '1', 'APP_URL' => 'http://localhost:8001', 'BASE_URL' => 'http://localhost:8001', 'HEFESTO_ADMIN_VPN_ONLY' => 'false']`
  - `$W = $N + ['DB_URL' => <GRADUAR_WCAG_DB_URL>]` (preparación y auditoría WCAG)
  - `$V = $N + ['DB_URL' => <GRADUAR_VERIFICACION_URL>, 'PLAYWRIGHT_JSON_OUTPUT_FILE' => $reporte]` (E2E aprobados)
  - `$C = $B`, más `['COMPOSER_AUTH' => $composerAuth]` solo si `$composerAuth` no es null (solo `composer install`).

Reglas generales: se corta en el primer rechazo. Los motivos son EXACTOS; nunca incluyen la URL, el host, la base,
la credencial de Composer, rutas absolutas, salida de comandos ni valores de datos. Todo `ErrorDeGraduacion` de
`EscrituraSegura` se traduce al motivo fijo que se indica (su mensaje, que trae rutas, no se propaga). En todo motivo
con `(código N)` o `con código N`, si N es 124 se escribe `124: tiempo agotado` (p. ej. `pest en rojo (código 124:
tiempo agotado)`).

**Tabla de órdenes** (camino verde: 20 llamadas al `Ejecutor`, en este orden; los timeouts son parte del contrato):

| # | Clave | Orden | cwd | env | timeout s | Rechazo si código ≠ 0 |
|---|---|---|---|---|---|---|
| 1 | `p1` | `[...$G,'rev-parse','HEAD']` | `$raiz` | `[]` | 30 | `el MVP no es un repo git con commits` (también si la salida, con trim, no es 40 hex minúsculas) |
| 2 | `p2` | `[...$G,'status','--porcelain','--untracked-files=all']` | `$raiz` | `[]` | 30 | `git status falló (código N)` |
| 3 | `prune` | `[...$G,'worktree','prune']` | `$raiz` | `[]` | 60 | `git worktree prune falló (código N)` |
| 4 | `add` | `[...$G,'worktree','add','--detach',$arbol,<sha de p1>]` | `$raiz` | `[]` | 300 | `no se pudo crear el árbol de la compuerta (código N)` |
| 5 | `composer` | `['composer','install','--no-interaction','--prefer-dist','--no-progress','--no-scripts']` | `$arbol` | `$C` | 900 | `composer install falló (código N)` |
| 6 | `dump` | `['composer','run-script','post-autoload-dump']` | `$arbol` | `$B` | 300 | `composer post-autoload-dump falló (código N)` |
| 7 | `cp` | `['cp','.env.example','.env']` | `$arbol` | `$W` | 30 | `no se pudo preparar .env (código N)` |
| 8 | `key` | `[PHP_BINARY,'artisan','key:generate']` | `$arbol` | `$W` | 120 | `php artisan key:generate falló (código N)` |
| 9 | `npm-ci` | `['npm','ci']` | `$arbol` | `$W` | 900 | `npm ci falló (código N)` |
| 10 | `build` | `['npm','run','build']` | `$arbol` | `$W` | 900 | `npm run build falló (código N)` |
| 11 | `registro` | `[PHP_BINARY,'artisan','registro:tratamiento','--estricto','--formato=json','--salida=graduacion/compuerta/registro-tratamiento.json']` | `$arbol` | `$B` | 300 | `registro de tratamiento incompleto (código N)` |
| 12 | `pest` | `[PHP_BINARY,'-d','memory_limit=1G','vendor/bin/pest']` | `$arbol` | `$B` | 1800 | `pest en rojo (código N)` |
| 13 | `phpstan` | `[PHP_BINARY,'vendor/bin/phpstan','analyse','--memory-limit=1G','--no-progress']` | `$arbol` | `$B` | 900 | `phpstan en rojo (código N)` |
| 14 | `migrate` | `[PHP_BINARY,'artisan','migrate','--force','--seed']` | `$arbol` | `$W` | 900 | `no se pudo migrar la base de WCAG (código N)` |
| 15 | `e2e-npm-ci` | `['npm','ci']` | `$arbol.'/e2e'` | `$W` | 900 | `npm ci de e2e falló (código N)` |
| 16 | `pw-install` | `['npx','playwright','install','chromium']` | `$arbol.'/e2e'` | `$W` | 1800 | `no se pudo instalar Chromium de Playwright (código N)` |
| 17 | `test-wcag` | `['npm','run','test:wcag']` | `$arbol.'/e2e'` | `$W` | 1800 | `auditoría WCAG en rojo (test:wcag salió con código N)` |
| 18 | `comprobar` | `['npm','run','wcag:comprobar']` | `$arbol.'/e2e'` | `$W` | 120 | `informe WCAG rechazado (wcag:comprobar salió con código N)` |
| 19 | `e2e` | `['npx','playwright','test','recorridos','api','--reporter=json']` | `$arbol.'/e2e'` | `$V` | 1800 | ver «E2E aprobados» |
| 20 | `remove` | `[...$G,'worktree','remove','--force',$arbol]` | `$raiz` | `[]` | 300 | ver «Limpieza» |

Las órdenes WCAG (7-10 y 14-18) conservan entre sí el orden del job `a11y` de dev-8d; 11-13 van intercaladas porque
son baratas y cortan antes de bajar Chromium. `DB_URL` de verificación SOLO llega a la orden 19; Pest y PHPStan no
reciben ninguna `DB_URL` (ni heredada: la lista blanca no la deja pasar).

**Secuencia completa** (lo que no es una orden va entre las órdenes, en este lugar exacto):

- **P0 — URLs y estado** (sin llamadas):
  1. `$verif = UrlLocal::desde($urlDeVerificacion, 'GRADUAR_VERIFICACION_URL', …)` → su motivo.
  2. `datosDe('verificacion')` null → `el paso verificacion no está hecho: la compuerta prueba la base que ese paso
     cargó`; `['verificacion']['destino_sha256']` ausente o no string → `el paso verificacion no registró
     destino_sha256`; `!hash_equals(registrado, $verif->huella())` → `GRADUAR_VERIFICACION_URL no es la base que
     cargó el paso verificacion`.
  3. `$wcag = UrlLocal::desde($urlDeWcag, 'GRADUAR_WCAG_DB_URL', …)` → su motivo.
  4. `$wcag->mismaBaseLocalQue($verif)` → `GRADUAR_WCAG_DB_URL debe ser otra base que GRADUAR_VERIFICACION_URL`
     (la auditoría migra y siembra: nunca sobre la base que cargó G2; `localhost` y `127.0.0.1` son la misma máquina).
- **Orden 1 `p1`** → `$sha` (el commit probado: HEAD de este momento).
- **Orden 2 `p2`**: salida partida por líneas (`preg_split('/\R/', rtrim($salida))`, sin recortar el inicio de cada
  línea); se descartan las vacías y la línea exacta `?? graduacion/.gitignore`; si queda alguna → `árbol sucio: la
  compuerta prueba un commit`. Es la ÚNICA verificación de árbol limpio.
- **Lugar de trabajo** (sin llamadas salvo la condicional):
  1. `EscrituraSegura::directorio($compuerta, $raiz)`; lanza → `graduacion/compuerta no es un directorio seguro
     (enlace simbólico o fuera del MVP)`.
  2. `is_link($arbol)` o `is_link($home)` → mismo motivo.
  3. Restos de una corrida cortada: `EscrituraSegura::borrar($reporte, $raiz)` y
     `EscrituraSegura::borrarArbol($home, $raiz)`; lanzan → mismo motivo.
  4. Si `file_exists($arbol)`: orden `remove` (misma de la fila 20, ANTES de `prune`; es la única llamada
     condicional); si después `file_exists($arbol) || is_link($arbol)` → `quedó un árbol de compuerta anterior que no
     se pudo quitar`.
- **Orden 3 `prune`** (quita registros de worktrees cuyo directorio ya no existe).
- **Desde acá todo va dentro de `try { … } finally { Limpieza }`.**
- **Orden 4 `add`**; además del código: si después `!is_dir($arbol) || is_link($arbol) ||
  !Caminos::dentroDe($arbol, $raiz)` → `no se pudo crear el árbol de la compuerta (código N)` (N = el código, aunque sea 0).
- `EscrituraSegura::directorio($home, $raiz)`; lanza → el motivo «no es un directorio seguro».
- **P3 — E2E del commit** (sin llamadas): `OrigenMvp::desde($arbol)`; si lanza, el motivo es su mensaje pasado por
  `str_replace([$arbol.'/', $arbol], ['', 'el commit'], $mensaje)` (`e2e por re-aprobar: alta-orden`, `id de E2E
  inválido`, `falta mvp.json en el commit: no es un MVP de Hefesto.`). Su `e2eAprobados()` es `$aprobados` (rutas
  relativas a `$arbol`).
- **Órdenes 5 `composer` y 6 `dump`.**
- **`.env`** (sin shell): antes de la orden 7, `file_exists($arbol.'/.env') || is_link($arbol.'/.env')` → `el commit
  versiona .env: no se gradúa un commit con .env dentro`; `!is_file($arbol.'/.env.example') ||
  is_link($arbol.'/.env.example')` → `el commit no trae .env.example`. **Orden 7 `cp`.** Después:
  `is_link($arbol.'/.env') || !is_file($arbol.'/.env')` → `no se pudo preparar .env`; se lee, se aplica
  `preg_replace('/^MFA_SHOW_CODE=.*$/m', 'MFA_SHOW_CODE=true', $c, -1, $n)` y, si `$n === 0`, se agrega
  `"\nMFA_SHOW_CODE=true\n"` al final; se escribe con `EscrituraSegura::escribir($arbol.'/.env', $nuevo)`; lanza →
  `no se pudo preparar .env`.
- **Órdenes 8 `key`, 9 `npm-ci`, 10 `build`.**
- **Registro 21.719**: antes de la orden 11, `file_exists($arbol.'/graduacion/compuerta') ||
  is_link($arbol.'/graduacion/compuerta')` → `el commit versiona graduacion/compuerta` (el archivo que se lea lo tiene
  que haber escrito esta corrida). **Orden 11 `registro`.** Después, en orden: `is_dir($registro)` →
  `registro:tratamiento sin --salida` (comando viejo: trató la ruta como carpeta); no existe → `falta el registro de
  tratamiento`; `is_link($registro) || !Caminos::dentroDe($registro, $arbol)` → `el registro de tratamiento no es un
  archivo seguro (enlace simbólico o fuera del árbol)`; JSON inválido o `faltantes` no es lista → `el registro de
  tratamiento no cumple el contrato (faltantes[])`; `faltantes` con N > 0 → `registro de tratamiento con N faltantes`.
- **Órdenes 12 `pest` y 13 `phpstan`.**
- **WCAG ejecutado**: **orden 14 `migrate`**; `!Caminos::dentroDe($arbol.'/e2e', $arbol)` → `el commit no trae e2e/`;
  **órdenes 15 `e2e-npm-ci` y 16 `pw-install`**; `EscrituraSegura::borrar($informe, $raiz)` (un informe versionado no
  vale), lanza → `storage/a11y/wcag-report.json no es un archivo seguro (enlace simbólico o fuera del MVP)`;
  **órdenes 17 `test-wcag` y 18 `comprobar`** (se exige código 0 de las DOS; si 17 falla no se llama a 18). Después se
  lee `$informe`: no es archivo o es enlace → `la auditoría WCAG no dejó storage/a11y/wcag-report.json`; JSON
  inválido, `version !== 1`, `estandar !== 'WCAG22AA'` u `ok` no booleano → `storage/a11y/wcag-report.json no cumple
  el contrato`; `ok === false` → `WCAG 2.2 AA en rojo (ok: false)`; `commit` ausente o no string → `reporte WCAG sin
  commit`; `commit !== $sha` → `reporte WCAG de otro commit`.
- **E2E aprobados** (orden 19), en este orden:
  1. `$arbol/e2e/playwright.config.ts` no es archivo o es enlace → `la config de Playwright no cubre e2e/recorridos y
     e2e/api`, sin llamada a `npx playwright test`.
  2. Orden 19 `e2e`. Evaluación, en orden:
     a. código 124 → `e2e en rojo (playwright salió con código 124: tiempo agotado)`;
     b. `ReporteDePlaywright::leer($reporte)` null → si código ≠ 0: `e2e en rojo (playwright salió con código N)`;
        si código 0: `reporte de Playwright ilegible`;
     c. `!cubre(normalizada($arbol.'/e2e/recorridos'))`, o `$arbol/e2e/api` es directorio y `!cubre(...'/e2e/api')` →
        `la config de Playwright no cubre e2e/recorridos y e2e/api` (antes que el código: «sin tests» no debe leerse
        como rojo);
     d. código ≠ 0 → `e2e en rojo (playwright salió con código N)`;
     e. por cada `$aprobados` en orden, `estadoDe(normalizada($arbol.'/'.$ruta))`: `no-ejecutado` → `e2e aprobado no
        ejecutado: <id>`, `inestable` → `e2e aprobado inestable: <id>`, `rojo` → `e2e aprobado en rojo: <id>` (`<id>`
        ya validado como `[a-z0-9-]+` por `OrigenMvp`).
- **P6 — E2E aprobados intactos** (sin llamadas; en el worktree): `OrigenMvp::desde($arbol)` otra vez (re-verifica
  cada sha256: una suite pudo reescribir un spec aprobado mientras corría); lanza → su mensaje con el mismo
  `str_replace` de P3; `e2eAprobados() !== $aprobados` → `los E2E aprobados cambiaron durante la compuerta`.
- **`ok`** con datos exactos:
  `['compuerta_e2e' => ['commit' => $sha, 'resultado' => 'verde', 'suites' => <lista>, 'wcag' => ['fuente' => 'local-ejecutada']]]`,
  donde `suites` es, en este orden, `'registro-21719','pest','phpstan'`, luego `'api'` solo si `archivosEjecutados()`
  tiene alguno bajo `normalizada($arbol.'/e2e/api')`, `'playwright'` solo si tiene alguno bajo
  `normalizada($arbol.'/e2e/recorridos')`, y `'wcag'`. `suites` se calcula ANTES de la limpieza (después `$arbol` no
  existe y `realpath` ya no resuelve).

**Limpieza** (`finally`: TODOS los caminos desde la orden 4 — verde, cualquier rechazo, timeout y excepción del
ejecutor), siempre los tres pasos, en este orden, aunque uno falle:
1. `EscrituraSegura::borrar($reporte, $raiz)`; lanza → pendiente `no se pudo borrar el reporte de Playwright` (el
   reporte puede llevar stdout de pruebas: minimización, Ley 21.719).
2. `EscrituraSegura::borrarArbol($home, $raiz)`; lanza → pendiente `no se pudo borrar el HOME de la compuerta`.
3. Si `file_exists($arbol)`: orden 20 `remove` (su código no decide). Después, **siempre**: `file_exists($arbol) ||
   is_link($arbol)` → pendiente `no se pudo quitar el árbol de la compuerta`.
Si quedó algún pendiente, el resultado del paso pasa a ser el rechazo con el PRIMER pendiente en ese orden (aunque el
`try` haya dado verde: no se aprueba dejando un árbol con dependencias y `.env` en el disco). Si el `try` lanzó una
excepción que no es rechazo, la limpieza corre igual y la excepción se propaga. Si `add` falló sin crear el
directorio, no hay llamada `remove`.

## Tarea 1 — Ejecutor, ResultadoDeEjecucion y EjecutorDeProcesos (lista blanca, sin HOME)

Test `tests/Generador/Graduar/Compuerta/EjecutorDeProcesosTest.php` (Pest; solo `PHP_BINARY -r`, nada pesado):
- `EjecutorDeProcesos::HEREDABLES === ['PATH','LANG','LC_ALL','TZ','CI','NODE_OPTIONS','PLAYWRIGHT_BROWSERS_PATH']`.
- código propagado: `[PHP_BINARY,'-r','exit(3);']` → `codigo === 3`.
- sin shell: `[PHP_BINARY,'-r','echo $argv[1];','a;echo b']` → `salida === 'a;echo b'`.
- cwd: `[PHP_BINARY,'-r','echo getcwd();']` con cwd = un `sys_get_temp_dir()` único → salida igual a su `realpath`.
- salida reúne stderr: `fwrite(STDERR,"e");echo "o";` → la salida contiene `e` y `o`.
- timeout: `[PHP_BINARY,'-r','sleep(10);']` con timeout 1 → `codigo === ResultadoDeEjecucion::TIEMPO_AGOTADO` (124),
  salida `tiempo agotado tras 1 s`, y el `ejecutar` vuelve en menos de 5 s (medido con `hrtime`).
- entorno: en `beforeEach` fija con `putenv`, `$_ENV` y `$_SERVER` (las tres fuentes; ver Diagnóstico)
  `X_SECRETO_CUALQUIERA=s1`, `DATABASE_URL=postgres://real`, `GRADUAR_ORIGEN_URL=postgres://origen`,
  `GRADUAR_COMPOSER_AUTH=tok`, `AWS_ACCESS_KEY_ID=k`, `HEFESTO_PRUEBA_NEUTRA=n`, `GITHUB_SHA=` 40 veces `b`,
  `HOME=/home/operador-de-prueba`, `npm_config_cache=/home/operador-de-prueba/.npm`, `TZ=America/Santiago` y `CI=1`,
  y las restaura en `afterEach`. Con `new EjecutorDeProcesos` y la orden
  `[PHP_BINARY,'-r','echo json_encode(getenv());']` con
  `$env = ['DB_URL' => 'postgres://x', 'EXPLICITA_TOKEN' => 'v', 'TZ' => 'UTC']`, sobre `$hijo = json_decode(salida, true)`:
  - `array_key_exists` es `false` para `X_SECRETO_CUALQUIERA`, `DATABASE_URL`, `GRADUAR_ORIGEN_URL`,
    `GRADUAR_COMPOSER_AUTH`, `AWS_ACCESS_KEY_ID`, `HEFESTO_PRUEBA_NEUTRA`, `GITHUB_SHA`, `HOME` y `npm_config_cache`
    (una variable neutra tampoco pasa: es lista blanca; `HOME` del operador no llega);
  - `$hijo['CI'] === '1'`, `$hijo['DB_URL'] === 'postgres://x'`, `$hijo['EXPLICITA_TOKEN'] === 'v'`,
    `$hijo['TZ'] === 'UTC'` (lo explícito gana), `array_key_exists('PATH', $hijo) === true`;
  - cierre: `array_values(array_diff(array_keys($hijo), EjecutorDeProcesos::HEREDABLES, ['DB_URL','EXPLICITA_TOKEN'],
    ['PWD','OLDPWD','SHLVL','_'])) === []` (los cuatro últimos son los que puede agregar `/bin/sh` si Process lanza
    por shell; ninguna otra variable llega).
  Usar `toBeFalse()`/`toBeTrue()`/`toBe()`, nunca `not->toContain` con mensaje.
- `HOME` explícito sí llega: con `$env = ['HOME' => '/tmp/home-de-compuerta']` → `$hijo['HOME'] === '/tmp/home-de-compuerta'`.
- la lista blanca es por nombre exacto: `path_secreto` y `HOME_TOKEN` fijadas en el padre no llegan.

Verificación:
- `bash $S/verificar.sh graduar-g3 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta/EjecutorDeProcesosTest.php'`
- `bash $S/verificar.sh graduar-g3 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta/EjecutorDeProcesosTest.php'`

## Tarea 2 — ReporteDePlaywright y UrlLocal

Fixture `tests/Generador/fixtures/graduar-compuerta/playwright-reporte.json`: reporte JSON con la forma real de
Playwright (`config.rootDir`, `config.projects[].testDir`, `suites[].file`, `suites[].suites[]` anidadas,
`specs[].file`, `tests[].status`, `results[].status`) con `rootDir` y `projects[0].testDir` = marcador `__RAIZ__/e2e`
que el test reemplaza por la raíz temporal, y specs para `recorridos/alta-orden.spec.ts` (expected/passed) y
`api/ordenes.spec.ts` (expected/passed). Los demás casos se arman en el test con un ayudante
`reportePlaywright(string $rootDir, array $specs, ?array $testDirs = null): string` que escribe el JSON
(`$testDirs` null → un proyecto con `testDir` = `$rootDir`).

Test `tests/Generador/Graduar/Compuerta/ReporteDePlaywrightTest.php`, casos exactos:
- `leer()` de ruta inexistente, de `{no json`, de `{"suites":[]}` sin `config.rootDir`, y de un enlace simbólico a un
  reporte válido → `null`.
- fixture: `estadoDe(<raiz>/e2e/recorridos/alta-orden.spec.ts) === 'verde'`; `archivosEjecutados()` tiene las dos rutas.
- spec anidado dos niveles de `suites` se encuentra (`verde`).
- archivo ausente del reporte → `no-ejecutado`; todos sus tests `skipped` → `no-ejecutado`; uno `skipped` y otro
  `expected` → `no-ejecutado`.
- un test `flaky` (último resultado `passed`) → `inestable`.
- un test `unexpected` → `rojo`; un test `expected` cuyo último `results[].status` es `failed` → `rojo`.
- cruce por ruta absoluta: con `rootDir` = `<raiz>/e2e`, el aprobado `<raiz>/e2e/recorridos/alta-orden.spec.ts` calza
  con `spec.file` `recorridos/alta-orden.spec.ts`, y NO calza con un spec `otra/recorridos/alta-orden.spec.ts`.
- un archivo con todos los tests `skipped` no aparece en `archivosEjecutados()`.
- `cubre()`: proyecto con `testDir` `<raiz>/e2e` → `cubre(<raiz>/e2e/recorridos) === true` y `cubre(<raiz>/e2e/api) === true`;
  `testDir` `<raiz>/e2e/tests` (la plantilla actual) → ambos `false`; dos proyectos con `testDir`
  `<raiz>/e2e/recorridos` y `<raiz>/e2e/api` → ambos `true`; `testDir` `<raiz>/e2e/recorridos-viejos` →
  `cubre(<raiz>/e2e/recorridos) === false` (ancestro por componente de ruta, no por prefijo de texto); sin
  `config.projects` se usa `config.rootDir`.

Test `tests/Generador/Graduar/Compuerta/UrlLocalTest.php` (motivos con `toBe` sobre `getMessage()`). Con
`$v = fn (?string $u) => UrlLocal::desde($u, 'GRADUAR_VERIFICACION_URL', 'base de verificación anonimizada', ['_verificacion', '_test'])`
y `$w = fn (?string $u) => UrlLocal::desde($u, 'GRADUAR_WCAG_DB_URL', 'base efímera de la auditoría WCAG', ['_test'])`:
- `$v(null)` y `$v('')` → `falta GRADUAR_VERIFICACION_URL (base de verificación anonimizada)`;
  `$w(null)` → `falta GRADUAR_WCAG_DB_URL (base efímera de la auditoría WCAG)`.
- `$v('mysql://u:clave-x@127.0.0.1/a_test')` → `GRADUAR_VERIFICACION_URL no es una URL postgres://`;
  `$w('mariadb://u:clave-x@127.0.0.1/a_test')` → `GRADUAR_WCAG_DB_URL no es una URL postgres://`.
- `$v` de `postgres://u:clave-x@db.interna.invalid/a_test`, `postgres://u:clave-x@10.0.0.5/a_test`,
  `postgres://u:clave-x@127.0.0.1/a_test?host=db.interna.invalid`,
  `postgres://u:clave-x@127.0.0.1/a_test?host=/var/run/postgresql`, `postgres:///a_test?host=/var/run/postgresql`
  (socket: fuera de la v1) y `postgres:///a_test` → `GRADUAR_VERIFICACION_URL debe ser local (127.0.0.1 o localhost)`.
- `$v('postgres://u:clave-x@127.0.0.1/a_test?options=-c%20x')` y `...?port=6543` →
  `GRADUAR_VERIFICACION_URL trae parámetros no permitidos`.
- `$v` de `postgres://u:clave-x@127.0.0.1/taller`, `.../taller_verificacion_vieja`, `.../a-b_test` y sin base →
  `la base de GRADUAR_VERIFICACION_URL debe terminar en _verificacion o _test`;
  `$w('postgres://u:clave-x@127.0.0.1/taller_verificacion')` → `la base de GRADUAR_WCAG_DB_URL debe terminar en _test`.
- válidas: `$v('postgres://u:clave-x@127.0.0.1:5432/taller_verificacion')` →
  `huella() === hash('sha256', '127.0.0.1:5432/taller_verificacion')` y `url()` devuelve la original;
  `$v('postgresql://u@LOCALHOST/Taller_test?sslmode=disable')` → `hash('sha256', 'localhost:5432/taller_test')`
  (todo en minúsculas, puerto por omisión); `$w('POSTGRES://u@127.0.0.1:55432/wcag_test')` →
  `hash('sha256', '127.0.0.1:55432/wcag_test')`.
- `mismaBaseLocalQue`: `postgres://a@127.0.0.1/x_test` vs `postgres://b:otra@localhost:5432/X_test` → `true` (misma
  máquina, mismo puerto, misma base); vs `postgres://a@127.0.0.1:55432/x_test` → `false`; vs
  `postgres://a@127.0.0.1/y_test` → `false`.
- ningún mensaje de los rechazos contiene `clave-x`, `db.interna.invalid` ni `10.0.0.5`; `print_r` del objeto válido
  no contiene `clave-x` (`str_contains(...)` con `toBeFalse()`).

Verificación:
- `bash $S/verificar.sh graduar-g3 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta/ReporteDePlaywrightTest.php tests/Generador/Graduar/Compuerta/UrlLocalTest.php'`
- `bash $S/verificar.sh graduar-g3 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta'`

## Tarea 3 — G1: `EscrituraSegura::directorio/borrar/borrarArbol` e id de E2E validado

Únicos cambios a archivos de G1 (ver Contrato): `generador/Graduar/EscrituraSegura.php` (tres métodos nuevos tras
`:74`) y `generador/Graduar/OrigenMvp.php:142-145`.

Casos agregados a `tests/Generador/Graduar/EscrituraSeguraTest.php` (cada uno en una raíz temporal propia, con
`Prueba::dir()` de `ayudas.php`; `$fuera` = otro `Prueba::dir()`):
- `directorio($raiz.'/compuerta', $raiz)` lo crea con permisos `0700` (`fileperms & 0777`); llamarlo de nuevo no falla.
- `$raiz/compuerta` es enlace a `$fuera` → `ErrorDeGraduacion` cuyo mensaje contiene `enlace simbólico`, y `$fuera`
  sigue vacío.
- `$raiz/sub` es enlace a `$fuera`; `directorio($raiz.'/sub/compuerta', $raiz)` → mensaje contiene `fuera del MVP` y
  `$fuera/compuerta` no existe.
- `$raiz/compuerta` existe como archivo → mensaje contiene `no es un directorio`.
- `borrar($raiz.'/a.json', $raiz)` con el archivo presente lo borra; sin el archivo no lanza; con `dirname`
  inexistente (`$raiz/no/hay/a.json`) no lanza.
- `$raiz/a.json` es enlace a `$fuera/secreto.txt` → lanza (`enlace simbólico`) y `$fuera/secreto.txt` sigue existiendo
  con su contenido.
- `$raiz/sub` enlace a `$fuera`, `borrar($raiz.'/sub/secreto.txt', $raiz)` → lanza y el archivo de `$fuera` sigue.
- `$raiz/dentro` (directorio real) con `$raiz/dentro/x`; `borrar($fuera.'/x', $raiz)` con `$fuera/x` presente →
  mensaje contiene `fuera del MVP` y `$fuera/x` sigue.
- `borrar($raiz.'/dir', $raiz)` con `dir` directorio → mensaje contiene `no es un archivo`.
- `borrarArbol($raiz.'/home', $raiz)` con `home/.npm/_cacache/a` y `home/b.txt` → `file_exists($raiz.'/home') === false`;
  sin el directorio no lanza.
- `borrarArbol` no sigue enlaces de adentro: `$raiz/home/atajo` es enlace a `$fuera` (que tiene `secreto.txt`) y
  `$raiz/home/arch` es enlace a `$fuera/secreto.txt` → `home` desaparece y `$fuera/secreto.txt` sigue con su contenido.
- `$raiz/home` es enlace a `$fuera` → lanza (`enlace simbólico`) y `$fuera/secreto.txt` sigue.
- `borrarArbol($fuera, $raiz)` → mensaje contiene `fuera del MVP` y `$fuera/secreto.txt` sigue;
  `borrarArbol($raiz, $raiz)` → mensaje contiene `fuera del MVP` y `$raiz` sigue existiendo (nunca borra la raíz).
- `borrarArbol($raiz.'/a.json', $raiz)` con `a.json` archivo → mensaje contiene `no es un directorio`.

Casos agregados a `tests/Generador/Graduar/OrigenMvpTest.php` (con `Prueba::mvpModificado`):
- `e2e_aprobados[0].id = 'Juan Pérez 12.345.678-9'` → `ErrorDeGraduacion` con `getMessage() === 'id de E2E inválido'`.
- mismo id y además `ruta = '../afuera.spec.ts'` → mismo mensaje exacto (el id se valida antes que la ruta).
- `id = 'Alta-Orden'` (mayúsculas) y `id = 'alta_orden'` → `id de E2E inválido`.
- `id = ''` conserva el mensaje actual `mvp.json.e2e_aprobados inválido: cada recorrido necesita un id.`
- el fixture intacto (`alta-orden`) sigue cargando (caso existente, `OrigenMvpTest.php:35`).

Verificación:
- `bash $S/verificar.sh graduar-g3 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/EscrituraSeguraTest.php tests/Generador/Graduar/OrigenMvpTest.php'`
- `bash $S/verificar.sh graduar-g3 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`

## Tarea 4 — PasoCompuerta: URLs, commit, árbol limpio y ciclo de vida del worktree

Ayudante de test `tests/Generador/Graduar/Compuerta/EjecutorFalso.php` (`Tests\Generador\Graduar\Compuerta\EjecutorFalso
implements Ejecutor`): recibe una cola ordenada de `array{0: list<string>, 1: ResultadoDeEjecucion|Closure(list<string>,
string, array<string,string>): ResultadoDeEjecucion}`; en cada llamada compara la orden con la esperada (si difiere,
lanza `LogicException` con ambas órdenes y el test falla: así se valida la SECUENCIA EXACTA), registra
`{cmd, cwd, env, timeout}` en `llamadas` público y devuelve el resultado (el `Closure` permite escribir archivos como
lo haría la orden real). Llamada sin cola restante → `LogicException`. `agotada(): bool` dice si se consumió toda la
cola; cada caso lo comprueba con `toBeTrue()` (ni órdenes de más ni de menos).

Constantes de prueba: `SHA = str_repeat('a', 40)`;
URL de verificación `postgres://verif:clave-que-no-debe-salir@127.0.0.1:5432/taller_verificacion`;
URL de WCAG `postgres://wcag:clave-wcag-secreta@127.0.0.1:5432/taller_wcag_test`;
credencial de Composer `{"github-oauth":{"github.com":"token-composer-secreto"}}`.

Ayudante `mvpDeCompuerta(): array{raiz, dir, ctx}`: `Prueba::mvp()` (`require_once __DIR__.'/../ayudas.php'`), le
agrega a la COPIA `e2e/playwright.config.ts` (`export default { testDir: '.' };`), `e2e/api/ordenes.spec.ts` y
`.env.example` (`"APP_NAME=Taller\nMFA_SHOW_CODE=false\nDB_CONNECTION=pgsql\n"`); `$dir = $raiz.'/graduacion'`
(dentro del MVP, creado con `mkdir`); `$origen = OrigenMvp::desde($raiz)`;
`$estado = EstadoDeGraduacion::cargar($dir, IdentidadDeGraduacion::de($origen, 'postgres', 'verificacion'))`;
registra `$estado->registrar('verificacion', ResultadoDePaso::ok(['verificacion' => ['destino_sha256' =>
hash('sha256', '127.0.0.1:5432/taller_verificacion')]]))`; `new ContextoDeGraduacion($origen, $dir, 'postgres',
'verificacion', $estado)`. `afterEach(fn () => Prueba::limpiar())`.

Ayudante `escenarioVerde(string $raiz, string $dir): array<string, array{0: list<string>, 1: mixed}>`: mapa ORDENADO
con las 20 claves de la «Tabla de órdenes» y la orden exacta de cada fila. Respuestas (las no nombradas devuelven
`ResultadoDeEjecucion(0, '')`):
- `p1` → `(0, SHA."\n")`; `p2` → `(0, '')`.
- `add`: `Closure` que copia el contenido de `$raiz` a `$dir/compuerta/arbol` SALVO `graduacion/` (Symfony
  `Filesystem::mirror` con un `Finder` que excluye `graduacion`), como lo haría git con un commit que no versiona nada ahí.
- `cp`: `Closure` que copia `$cwd/.env.example` a `$cwd/.env`.
- `registro`: `Closure` que crea `$cwd/graduacion/compuerta/` y escribe ahí `registro-tratamiento.json` =
  `{"actividades":[],"faltantes":[]}`.
- `test-wcag`: `Closure` que escribe `$cwd/../storage/a11y/wcag-report.json` =
  `{"version":1,"estandar":"WCAG22AA","ok":true,"commit":"<SHA>"}` (crea la carpeta).
- `e2e`: `Closure` que escribe en `env['PLAYWRIGHT_JSON_OUTPUT_FILE']` un reporte con `rootDir` y `testDir` =
  `$dir/compuerta/arbol/e2e`, `recorridos/alta-orden.spec.ts` verde y `api/ordenes.spec.ts` verde.
- `remove`: `Closure` que borra `$dir/compuerta/arbol` (`Filesystem::remove`).
Ayudante `hasta(array $escenario, string $clave, mixed $respuesta): list<...>`: deja las entradas hasta `$clave`
inclusive (con su respuesta reemplazada), descarta las siguientes y, si `add` está entre las conservadas, agrega
`remove` al final (la limpieza corre igual). Los casos en que `add` NO crea el directorio arman la cola a mano
(`p1`, `p2`, `prune`, `add`), sin `remove`. `con(array $escenario, string $clave, mixed $respuesta)` reemplaza una
respuesta y conserva las 20. Los tests no usan git ni npm reales.

Test `tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php`, casos de esta tarea (motivos exactos con `toBe`;
salvo que se diga otra cosa el paso es `new PasoCompuerta($falso, <URL de verificación>, <URL de WCAG>, <credencial>)`):
- `nombre() === 'compuerta-e2e'`; `PasoCompuerta::desdeEntorno()` devuelve una instancia (no se ejecuta).
- P0, todos con `llamadas === []`: URL de verificación null → `falta GRADUAR_VERIFICACION_URL (base de verificación
  anonimizada)`; `mysql://x@127.0.0.1/a_test` → `GRADUAR_VERIFICACION_URL no es una URL postgres://`;
  `postgres://u:clave-que-no-debe-salir@db.interna.invalid/taller_verificacion` →
  `GRADUAR_VERIFICACION_URL debe ser local (127.0.0.1 o localhost)`;
  `postgres://u@127.0.0.1/taller` → `la base de GRADUAR_VERIFICACION_URL debe terminar en _verificacion o _test`;
  contexto SIN registrar `verificacion` → `el paso verificacion no está hecho: la compuerta prueba la base que ese
  paso cargó`; `verificacion` registrado como rechazo (`ResultadoDePaso::rechazo('x')`) → mismo motivo;
  registrado con `['verificacion' => ['conteos' => []]]` → `el paso verificacion no registró destino_sha256`;
  URL `postgres://verif:clave-que-no-debe-salir@127.0.0.1:5432/otra_verificacion` (válida, otra base) →
  `GRADUAR_VERIFICACION_URL no es la base que cargó el paso verificacion`; misma base con `localhost` en vez de
  `127.0.0.1` → mismo motivo.
- P0 de WCAG, con `llamadas === []`: URL de WCAG null → `falta GRADUAR_WCAG_DB_URL (base efímera de la auditoría
  WCAG)`; `postgres://wcag:clave-wcag-secreta@10.0.0.5/taller_wcag_test` → `GRADUAR_WCAG_DB_URL debe ser local
  (127.0.0.1 o localhost)`; `postgres://wcag@127.0.0.1/taller_wcag` → `la base de GRADUAR_WCAG_DB_URL debe terminar en
  _test`; con el estado registrando `hash('sha256', '127.0.0.1:5432/taller_test')`, verificación
  `postgres://v@127.0.0.1:5432/taller_test` y WCAG `postgres://w@localhost/taller_test` →
  `GRADUAR_WCAG_DB_URL debe ser otra base que GRADUAR_VERIFICACION_URL`.
- `p1` código 128 → `el MVP no es un repo git con commits`; `p1` código 0 con salida `no-es-sha` → mismo motivo
  (1 llamada).
- `p2` salida ` M app/Models/Orden.php` → `árbol sucio: la compuerta prueba un commit` y solo 2 llamadas; `p2` salida
  `?? storage/basura.txt` → mismo motivo; `p2` código 129 → `git status falló (código 129)`.
- `p2` con salida exacta `"?? graduacion/.gitignore\n"` NO es árbol sucio (camino verde completo → `ok === true`);
  con `"?? graduacion/.gitignore\n?? graduacion/otro.txt\n"` → `árbol sucio: la compuerta prueba un commit`.
- `p2` se llama UNA sola vez en el camino verde y `rev-parse` también (`count` de las llamadas cuya orden contiene
  `'status'` `=== 1`; ídem `'rev-parse'`): no hay re-verificación de árbol ni de HEAD al final.
- todas las órdenes git llevan `-c core.fsmonitor=false`, cwd `=== $raiz` y env `=== []` (aserción sobre `llamadas`
  del camino verde: `p1`, `p2`, `prune`, `add`, `remove`).
- `graduacion/compuerta` como enlace a un directorio fuera del MVP → `graduacion/compuerta no es un directorio seguro
  (enlace simbólico o fuera del MVP)`, 2 llamadas (`p1`, `p2`) y el directorio de afuera queda vacío;
  `graduacion/compuerta/arbol` como enlace a un directorio de afuera (con un archivo) → mismo motivo, 2 llamadas, sin
  orden `worktree` y el archivo de afuera sigue; `graduacion/compuerta/home` como enlace a afuera → mismo motivo;
  `graduacion/compuerta/playwright.json` como enlace a un archivo de afuera → mismo motivo y el archivo de afuera intacto.
- `graduacion/compuerta` y `graduacion/compuerta/home` se crean con permisos `0700` (el `Closure` de `composer` lo
  comprueba sobre `env['HOME']` mientras corre).
- `prune` código 1 → `git worktree prune falló (código 1)` (3 llamadas, sin `add` ni `remove`).
- `add` código 128 sin crear el directorio → `no se pudo crear el árbol de la compuerta (código 128)`, 4 llamadas y
  NINGUNA orden `remove`; `add` código 0 con un `Closure` que no crea nada → `no se pudo crear el árbol de la
  compuerta (código 0)`.
- la orden `add` es exactamente `['git','-c','core.fsmonitor=false','worktree','add','--detach',
  $dir.'/compuerta/arbol', SHA]` (el sha de `p1`, no `HEAD`), timeout 300.
- restos de una corrida cortada: con `$dir/compuerta/arbol/` (directorio real con un archivo),
  `$dir/compuerta/home/.npm/x` y un `$dir/compuerta/playwright.json` viejo dejados antes de correr, la cola es
  `p1`, `p2`, `remove` (su `Closure` borra el directorio), `prune`, `add`, … y el camino termina verde con 21
  llamadas; el `Closure` de `add` comprueba que en ese momento `home/.npm/x` y `playwright.json` ya no existen.
  Con un `remove` inicial que no borra nada → `quedó un árbol de compuerta anterior que no se pudo quitar` (3 llamadas).
- P3 en el worktree: el `Closure` de `add` copia el árbol y luego modifica
  `arbol/e2e/recorridos/alta-orden.spec.ts` → `e2e por re-aprobar: alta-orden`; cola `p1`,`p2`,`prune`,`add`,`remove`
  (no hay llamada a `composer`) y al terminar `file_exists($dir.'/compuerta/arbol') === false`.
- P3 lee el COMMIT, no el árbol del operador: el `Closure` de `add` copia el árbol sin `mvp.json` → motivo
  `=== 'falta mvp.json en el commit: no es un MVP de Hefesto.'` (sin ruta absoluta), aunque `$raiz/mvp.json` exista.
- P3 sin datos: el `Closure` de `add` deja en `arbol/mvp.json` `e2e_aprobados[0].id = 'Juan Pérez 12.345.678-9'` →
  motivo `=== 'id de E2E inválido'`; `str_contains(json_encode([$r->motivo, $r->datos]), '12.345.678-9')` es `false`;
  y tras `$ctx->estado()->registrar('compuerta-e2e', $r)`, `graduacion/estado.json` tampoco lo contiene.
- limpieza en un rechazo temprano: `composer` código 1 → `composer install falló (código 1)`, cola
  `p1`,`p2`,`prune`,`add`,`composer`,`remove`, y después `file_exists` es `false` para `$dir/compuerta/arbol` y
  `$dir/compuerta/home`.
- limpieza ante excepción: `composer` con un `Closure` que lanza `RuntimeException` →
  `expect(fn () => …)->toThrow(RuntimeException::class)`, la orden `remove` se llamó (última de `llamadas`) y
  `arbol` y `home` ya no existen.
- el worktree no se pudo quitar: `composer` código 1 y un `remove` que no borra nada → motivo `=== 'no se pudo quitar
  el árbol de la compuerta'` (gana sobre el rechazo de composer); en el camino verde con ese mismo `remove` →
  `ok === false` con ese motivo (no se aprueba dejando el árbol).
- el árbol del operador no se toca: en el camino verde, el listado recursivo de `$raiz` SIN `graduacion/` (rutas
  relativas + `sha256` de cada archivo) es idéntico antes y después de `ejecutar`, y `file_exists($raiz.'/.env')`,
  `$raiz.'/vendor'` y `$raiz.'/storage/a11y'` son `false`.

Verificación:
- `bash $S/verificar.sh graduar-g3 4 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php'`
- `bash $S/verificar.sh graduar-g3 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta'`

## Tarea 5 — PasoCompuerta: preparación del worktree, registro 21.719, Pest y PHPStan

Casos agregados a `PasoCompuertaTest.php` (en todos, la cola termina en `remove` y `agotada()` es `true`):
- **tabla de órdenes completa**: en el camino verde,
  `array_map(fn ($l) => [$l['cmd'], $l['cwd'], $l['timeout']], $falso->llamadas)` es EXACTAMENTE la «Tabla de
  órdenes» (20 filas, con `$arbol = $dir.'/compuerta/arbol'`): timeouts `30, 30, 60, 300, 900, 300, 30, 120, 900,
  900, 300, 1800, 900, 900, 900, 1800, 1800, 120, 1800, 300`; cwd `$raiz` en 1-4 y 20, `$arbol` en 5-14, `$arbol.'/e2e'`
  en 15-19.
- **entornos** (comparar con `toBe` tras `ksort` de ambos lados), con `$home = $dir.'/compuerta/home'`:
  - `$B` esperado `['APP_ENV' => 'testing', 'HOME' => $home, 'npm_config_cache' => $home.'/.npm']` en `dump`,
    `registro`, `pest` y `phpstan` (ninguna trae `DB_URL`: `array_key_exists('DB_URL', env) === false`);
  - `composer`: `$B + ['COMPOSER_AUTH' => '{"github-oauth":{"github.com":"token-composer-secreto"}}']`; con
    `composerAuth` null en el constructor → `$B` a secas (`array_key_exists('COMPOSER_AUTH', env) === false`);
    `COMPOSER_AUTH` no aparece en el env de NINGUNA otra orden;
  - `$W` esperado `$B + ['CI' => '1', 'APP_URL' => 'http://localhost:8001', 'BASE_URL' => 'http://localhost:8001',
    'HEFESTO_ADMIN_VPN_ONLY' => 'false', 'DB_URL' => <URL de WCAG>]` en `cp`, `key`, `npm-ci`, `build`, `migrate`,
    `e2e-npm-ci`, `pw-install`, `test-wcag` y `comprobar`;
  - ninguna orden lleva `GITHUB_SHA` en su env; la URL de verificación no aparece en el env de ninguna orden salvo `e2e`.
- `dump` código 2 → `composer post-autoload-dump falló (código 2)`; `composer` código 124 →
  `composer install falló (código 124: tiempo agotado)`.
- `.env`: el `Closure` de `add` deja `arbol/.env` (archivo) → `el commit versiona .env: no se gradúa un commit con
  .env dentro`, sin llamada a `cp`; `arbol/.env` como enlace a un archivo de afuera → mismo motivo y el archivo de
  afuera intacto; árbol sin `.env.example` → `el commit no trae .env.example`, sin llamada a `cp`; `cp` código 1 →
  `no se pudo preparar .env (código 1)`; `cp` código 0 con un `Closure` que no crea `.env` → `no se pudo preparar .env`.
- `MFA_SHOW_CODE`: el `Closure` de `key` lee `$cwd/.env` y es exactamente
  `"APP_NAME=Taller\nMFA_SHOW_CODE=true\nDB_CONNECTION=pgsql\n"` (reemplazo de la línea); con un `.env.example` sin
  esa línea (`"APP_NAME=Taller\n"`) el `.env` es `"APP_NAME=Taller\n\nMFA_SHOW_CODE=true\n"`; `$raiz/.env.example`
  del operador sigue igual.
- `key` código 1 → `php artisan key:generate falló (código 1)`; `npm-ci` código 1 → `npm ci falló (código 1)` y no hay
  llamada a `build`; `build` código 1 → `npm run build falló (código 1)` y no hay llamada a `registro`.
- registro: el `Closure` de `add` deja `arbol/graduacion/compuerta/registro-tratamiento.json` VIEJO con
  `{"actividades":[],"faltantes":[]}` → `el commit versiona graduacion/compuerta`, sin llamada a `registro`.
- registro con código 1 → `registro de tratamiento incompleto (código 1)` y no hay llamada a pest; código 124 →
  `registro de tratamiento incompleto (código 124: tiempo agotado)`; código 0 con un `Closure` que no escribe nada →
  `falta el registro de tratamiento`; `Closure` que crea `…/registro-tratamiento.json` como DIRECTORIO (con un
  `registro-tratamiento.json` adentro) → `registro:tratamiento sin --salida`; `Closure` que deja la ruta como enlace a
  un archivo de afuera con un registro válido → `el registro de tratamiento no es un archivo seguro (enlace simbólico
  o fuera del árbol)`; archivo `{"actividades":[]}` → `el registro de tratamiento no cumple el contrato
  (faltantes[])`; archivo con `"faltantes":[{"modelo":"App\\Models\\Cliente","campo":"rut","falta":["base_licitud"]}]`
  → `registro de tratamiento con 1 faltantes` y el motivo no contiene `Cliente` ni `rut`
  (`expect(str_contains(...))->toBeFalse()`).
- el registro se escribe en el worktree, no en el árbol del operador: en el camino verde
  `file_exists($raiz.'/docs/legal/registro-tratamiento.json') === false` y
  `file_exists($raiz.'/graduacion/compuerta/registro-tratamiento.json') === false`.
- `pest` código 1 → `pest en rojo (código 1)` y no hay llamada a phpstan; código 124 → `pest en rojo (código 124:
  tiempo agotado)`.
- `phpstan` código 1 → `phpstan en rojo (código 1)` y no hay llamada a `migrate`.

Verificación:
- `bash $S/verificar.sh graduar-g3 5 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php'`
- `bash $S/verificar.sh graduar-g3 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta'`

## Tarea 6 — PasoCompuerta: WCAG ejecutado, E2E aprobados, sha256 intactos y datos

Casos agregados a `PasoCompuertaTest.php`:
- camino verde completo → `ok === true`, `datos` EXACTOS `['compuerta_e2e' => ['commit' => SHA, 'resultado' => 'verde',
  'suites' => ['registro-21719','pest','phpstan','api','playwright','wcag'], 'wcag' => ['fuente' => 'local-ejecutada']]]`,
  20 llamadas en el orden de la tabla, y al terminar `file_exists` es `false` para `$dir/compuerta/arbol`,
  `$dir/compuerta/home` y `$dir/compuerta/playwright.json`.
- WCAG, órdenes: `migrate` código 1 → `no se pudo migrar la base de WCAG (código 1)` y no hay llamada a
  `e2e-npm-ci`; el `Closure` de `migrate` borra `arbol/e2e` (código 0) → `el commit no trae e2e/`, sin llamada a
  `e2e-npm-ci`; `arbol/e2e` reemplazado ahí mismo por un enlace a un directorio de afuera → mismo motivo;
  `e2e-npm-ci` código 1 →
  `npm ci de e2e falló (código 1)`; `pw-install` código 1 → `no se pudo instalar Chromium de Playwright (código 1)`;
  `test-wcag` código 1 → `auditoría WCAG en rojo (test:wcag salió con código 1)` y NO hay llamada a `comprobar`;
  `test-wcag` código 124 → `auditoría WCAG en rojo (test:wcag salió con código 124: tiempo agotado)`; `comprobar`
  código 1 → `informe WCAG rechazado (wcag:comprobar salió con código 1)` y no hay llamada a `e2e`.
- WCAG, el informe lo escribe ESTA corrida: el `Closure` de `add` deja un `arbol/storage/a11y/wcag-report.json`
  verde con `commit` SHA, y `test-wcag` no escribe nada (código 0) → `la auditoría WCAG no dejó
  storage/a11y/wcag-report.json`; el `Closure` de `test-wcag` comprueba que al correr el archivo ya no existe.
  `arbol/storage/a11y/wcag-report.json` como enlace a un archivo de afuera → `storage/a11y/wcag-report.json no es un
  archivo seguro (enlace simbólico o fuera del MVP)`, sin llamada a `test-wcag`, y el archivo de afuera intacto.
- WCAG, contenido (el `Closure` de `test-wcag` escribe cada variante; `comprobar` código 0): `{no json` →
  `storage/a11y/wcag-report.json no cumple el contrato`; `estandar` `WCAG21AA` → mismo; `version` 2 → mismo; `ok`
  `"true"` (string) → mismo; `ok:false` → `WCAG 2.2 AA en rojo (ok: false)`; sin `commit` → `reporte WCAG sin commit`;
  `commit` = 40 veces `b` → `reporte WCAG de otro commit`; el `Closure` deja el informe como enlace a un archivo de
  afuera con un informe verde → `la auditoría WCAG no dejó storage/a11y/wcag-report.json`.
- la orden `e2e` es exactamente `['npx','playwright','test','recorridos','api','--reporter=json']`, cwd
  `=== $dir.'/compuerta/arbol/e2e'`, timeout 1800, env (tras `ksort`) `=== $B + ['CI' => '1', 'APP_URL' =>
  'http://localhost:8001', 'BASE_URL' => 'http://localhost:8001', 'HEFESTO_ADMIN_VPN_ONLY' => 'false', 'DB_URL' =>
  <URL de verificación>, 'PLAYWRIGHT_JSON_OUTPUT_FILE' => $dir.'/compuerta/playwright.json']`; la URL de WCAG no
  aparece en ese env.
- árbol sin `e2e/playwright.config.ts` → `la config de Playwright no cubre e2e/recorridos y e2e/api` y no hay llamada
  a `e2e` (`npx playwright test`); con `arbol/e2e/playwright.config.ts` como enlace a un archivo de afuera → mismo
  motivo, sin llamada a `e2e`.
- reporte cuyo único proyecto tiene `testDir` = `$arbol/e2e/tests` (y `rootDir` igual), código 1 → `la config de
  Playwright no cubre e2e/recorridos y e2e/api` (gana sobre el código); mismo reporte con código 0 → mismo motivo;
  proyecto que cubre solo `$arbol/e2e/recorridos` existiendo `e2e/api/` → mismo motivo; ese mismo reporte con un
  árbol sin `e2e/api/` → ok con `suites === ['registro-21719','pest','phpstan','playwright','wcag']`.
- un `compuerta/playwright.json` viejo (verde) dejado antes de correr y un `Closure` de `e2e` que no escribe nada →
  `reporte de Playwright ilegible` (prueba que se borra el viejo).
- limpieza del reporte en todos los caminos — tras `ejecutar`, `file_exists($dir.'/compuerta/playwright.json') ===
  false` en: verde; código 1 con reporte escrito (`e2e en rojo (playwright salió con código 1)`); código 124 con
  reporte escrito (`e2e en rojo (playwright salió con código 124: tiempo agotado)`); `alta-orden` unexpected; config
  que no cubre; y un `Closure` que escribe el reporte y lanza `RuntimeException`
  (`expect(fn () => ...)->toThrow(RuntimeException::class)`; después el reporte, `arbol` y `home` no existen).
- el `Closure` de `e2e` deja en la ruta del reporte un enlace a un archivo de afuera (con un reporte verde válido) →
  rechazo con motivo `=== 'no se pudo borrar el reporte de Playwright'` (no se lee a través del enlace y el borrado
  final de un enlace lanza); el archivo de afuera sigue intacto y `arbol` igual se quitó (los tres pasos de la
  limpieza corren aunque uno falle).
- el `Closure` de `e2e` reemplaza `$dir/compuerta/home` por un enlace a un directorio de afuera (con un archivo) →
  motivo `=== 'no se pudo borrar el HOME de la compuerta'` y el archivo de afuera sigue.
- `e2e` con código 1 sin reporte → `e2e en rojo (playwright salió con código 1)`.
- reporte sin `alta-orden` → `e2e aprobado no ejecutado: alta-orden`; `alta-orden` skipped → mismo motivo;
  `alta-orden` flaky → `e2e aprobado inestable: alta-orden`; `alta-orden` unexpected con código 0 → `e2e aprobado en rojo:
  alta-orden`.
- cruce relativo a la raíz del WORKTREE: el aprobado `ruta = 'e2e/recorridos/alta-orden.spec.ts'` calza con el reporte
  `rootDir = $arbol/e2e` + `spec.file = 'recorridos/alta-orden.spec.ts'`; un reporte con `rootDir = $arbol` y
  `spec.file = 'e2e/recorridos/alta-orden.spec.ts'` también calza; un reporte con `rootDir = $raiz/e2e` (el árbol del
  operador) NO calza → `la config de Playwright no cubre e2e/recorridos y e2e/api`.
- reporte solo con recorridos ejecutados (el spec de `e2e/api` skipped) → ok y
  `suites === ['registro-21719','pest','phpstan','playwright','wcag']`.
- P6 (sha256 en el worktree): el `Closure` de `e2e` escribe el reporte verde y además modifica
  `arbol/e2e/recorridos/alta-orden.spec.ts` → `e2e por re-aprobar: alta-orden`; el `Closure` de `e2e` reescribe
  `arbol/mvp.json` agregando un segundo aprobado válido (`id` `baja-orden`, archivo nuevo con su sha256 correcto) →
  `los E2E aprobados cambiaron durante la compuerta`. Modificar el spec en `$raiz` (árbol del operador) durante la
  orden `e2e` NO cambia el resultado (verde): lo que se prueba es el commit.
- en todos los casos de las tareas 4, 5 y 6: `json_encode([$r->motivo, $r->datos])` no contiene
  `clave-que-no-debe-salir`, `clave-wcag-secreta`, `token-composer-secreto`, `127.0.0.1`, `taller_verificacion`,
  `taller_wcag_test` ni `$raiz` (dataset sobre los escenarios; `toBeFalse()` sobre `str_contains`).
- registrado en `EstadoDeGraduacion` (`$ctx->estado()->registrar('compuerta-e2e', $r)`), `graduacion/estado.json` no
  contiene `clave-que-no-debe-salir`, `clave-wcag-secreta` ni `token-composer-secreto`.
- candado: la fuente de `PasoCompuertaTest.php` y `ReporteDePlaywrightTest.php` no menciona `EjecutorDeProcesos`
  salvo en el caso de `desdeEntorno` (las suites reales nunca corren en los tests del generador):
  `substr_count(<fuente>, 'EjecutorDeProcesos') <= 1`.
- `GraduacionJson::validar` (G1) sobre `schemas/graduacion/ejemplo-aprobado.json` con `compuerta_e2e` y
  `commit` reemplazados por los `datos` del verde (y `commit` = SHA) da `[]` (la salida de G3, con `wcag.fuente`,
  cumple el contrato).

Verificación:
- `bash $S/verificar.sh graduar-g3 6 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/Compuerta/PasoCompuertaTest.php'`
- `bash $S/verificar.sh graduar-g3 6 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar'`

## Tarea final

- `bash $S/verificar.sh graduar-g3 final 'php -d memory_limit=2G vendor/bin/pest tests/Generador && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` registrados con `verificar.sh graduar-g3 final`.
- `ElGeneradorNoViajaNiContaminaTest` y `LosTestsDelGeneradorNoViajanTest` en verde (van en la suite de arriba); si
  exigen registrar `generador/Graduar/Compuerta` o `tests/Generador/fixtures/graduar-compuerta` en las exclusiones,
  hacerlo. `NingunCandadoUsaToContainConMensajeTest` y `LosTestsQueEjecutanHerramientasTest` en verde.
- De G1 solo se tocan `generador/Graduar/EscrituraSegura.php` (tres métodos nuevos, `escribir()` intacto),
  `generador/Graduar/OrigenMvp.php` (`:142-145`) y sus tests `EscrituraSeguraTest.php` / `OrigenMvpTest.php` (solo
  casos agregados). `git diff feature/graduar --stat` muestra únicamente esos cuatro, `generador/Graduar/Compuerta/`,
  `tests/Generador/Graduar/Compuerta/` y `tests/Generador/fixtures/graduar-compuerta/`, más exclusiones si las piden.
  El fixture `tests/Generador/fixtures/mvp-minimo/` no cambia.
- Ningún test del generador corre git, composer, npm ni Playwright reales: todo pasa por `EjecutorFalso`.
- Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Datos, anonimización, volcado y conteos (G2); aprobación del cliente y cifrado `age` (G4); MariaDB (G5).
- Conectar `PasoCompuerta::desdeEntorno()` en `ComandoGraduar::pasosPorOmision()`
  (`generador/Consola/ComandoGraduar.php:63-66`): lo hace la integración tras G2 (orden verificar-origen →
  verificacion → compuerta → corte). Ahí también se puede unificar `UrlLocal` con `UrlPostgres` de G2.
- **Corrida real de punta a punta.** No se probó aún `migrate --force --seed` + `test:wcag` con `pgsql`: el job
  `a11y` de dev-8d usa MariaDB. Si falla con Postgres, lo arregla la fábrica/dev-8d, no este carril. Tampoco se prueba
  acá la corrida real de las 20 órdenes (los tests usan `EjecutorFalso`): queda para la integración.
- Crear, vaciar o destruir la base efímera de WCAG (`GRADUAR_WCAG_DB_URL`): la entrega vacía el operador; la
  compuerta solo valida que sea local, `*_test` y distinta de la de verificación.
- Servicios que el proyecto necesite además de Postgres para servir páginas (la plantilla trae `CACHE_STORE=redis` y
  `REDIS_HOST=redis` en `.env.example`; el job de dev-8d los pisa por entorno): la compuerta pasa solo el entorno
  del contrato. Si el `.env.example` del MVP no sirve en local tal cual, lo ajusta la fábrica (dev-1b).
- Puerto `8001` ocupado en la máquina del operador (con `CI=1` Playwright no reusa el servidor y falla: es el
  comportamiento buscado), dependencias de sistema de Chromium (`--with-deps` pide root) y el bloqueo de Composer por
  avisos de seguridad (`policy.advisories.block`): un fallo ahí sale como el rechazo de esa orden.
- Aislar las suites del MVP más allá del entorno y del `HOME` propio (bwrap, usuario aparte, red cerrada): el código
  del MVP corre con el usuario del operador y puede leer por ruta absoluta lo que ese usuario lee. Riesgo residual
  anotado; mejora pendiente.
- Verificar el artefacto `wcag-report` del CI: ya no aplica, la compuerta ejecuta la auditoría
  (`wcag.fuente = local-ejecutada`).
- Cambiar la plantilla `e2e/playwright.config.ts` del scaffold/fábrica para que cubra `recorridos` y `api` (dev-1b).
- Escribir el CI del proyecto generado, el job `a11y`/WCAG, los scripts `test:wcag`/`wcag:comprobar` y el comando
  `registro:tratamiento` (dev-8d).
- Cobertura de pendientes `GRADUAR:` / `docs/graduacion.md` y tests de aislamiento desde RLS (fase 2, v2).
- `composer.json`/`composer.lock` (no se agregan dependencias); `ResultadoDeCompuerta` de §10 (la salida es el
  `ResultadoDePaso` de G1); `schemas/graduacion/v1.schema.json` (no se toca: admite la clave `wcag`).

## Decisiones del arquitecto (29-nov) y dónde quedaron

- `DB_URL` de verificación solo llega a los E2E aprobados (orden 19). Pest y PHPStan no reciben `DB_URL` (un
  `RefreshDatabase` vaciaría la base de G2). `registro:tratamiento` tampoco: no lee la base. → Tabla de órdenes.
- `HOME` NO se hereda: `graduacion/compuerta/home/` (0700) va como `HOME` y `npm_config_cache=<home>/.npm`; se borra
  en la limpieza. → `HEREDABLES`, `$B`, Limpieza, Tareas 1, 3 y 4.
- Sin sockets en la v1: solo `127.0.0.1` o `localhost`. → `UrlLocal`, Tarea 2.
- Registro con `--salida=graduacion/compuerta/registro-tratamiento.json` (confirmado por dev-8d: ruta `.json` =
  archivo, relativa al proyecto, no toca `docs/legal/`). En el worktree esa ruta es
  `<arbol>/graduacion/compuerta/…`; el comando viejo se detecta porque deja un directorio. → Tarea 5.
- **Worktree desechable**: todo corre en `graduacion/compuerta/arbol` (`git worktree add --detach`), se quita en
  `finally` y se comprueba que no quedó; árbol limpio se mira una vez; se conserva la re-verificación de los sha256
  de los E2E aprobados, en el worktree. → Secuencia, Limpieza, Tareas 4 y 6.
- **WCAG ejecutado** con el contrato del job `a11y` de dev-8d, contra `GRADUAR_WCAG_DB_URL`, exigiendo código 0 de
  `test:wcag` y `wcag:comprobar`, `ok === true` y `commit === <commit probado>`; `wcag.fuente = local-ejecutada`.
  → Tabla de órdenes 7-10 y 14-18, Tarea 6.
- Agregado por necesidad del worktree (no venía en el encargo; ver dudas en la entrega): `composer install` +
  `post-autoload-dump` (órdenes 5-6, `GRADUAR_COMPOSER_AUTH`), `git worktree prune` (orden 3), tolerancia de
  `?? graduacion/.gitignore` en P2 y `CI=1`/`BASE_URL` también en los E2E aprobados.
- La plantilla del scaffold (`e2e/playwright.config.ts:10`, `testDir: './tests'`) la ajusta la fábrica (dev-1b).

## Decisiones del arquitecto sobre las dudas de la revisión 3 (29-nov)

1. `GRADUAR_COMPOSER_AUTH` solo para `composer install --no-scripts` en el worktree: aprobado; nunca llega a otra orden.
2. Pest recibe la base EFÍMERA de WCAG (`DB_URL=<GRADUAR_WCAG_DB_URL>`), nunca la de verificación.
3. La base de WCAG se rehace en cada corrida: `php artisan migrate:fresh --force --seed` (es `*_test` y efímera).
4. Sin Redis en la compuerta: todas las órdenes PHP del worktree llevan `CACHE_STORE=array`, `SESSION_DRIVER=file`,
   `QUEUE_CONNECTION=sync`, y `DB_CONNECTION=pgsql` junto a `DB_URL`; el `.env.example` del MVP no se toca.
5. Orden de la revisión 3: aprobado.
6. Registro 21.719: la compuerta usa solo el código de salida de `--estricto` (mismo criterio que dev-8d) más la
   existencia del archivo de `--salida`; no se exige `faltantes` vacío.
7. Costo por corrida: aceptado; `PLAYWRIGHT_BROWSERS_PATH` del operador, si existe, se hereda (lista blanca).

PLAN_LISTO
