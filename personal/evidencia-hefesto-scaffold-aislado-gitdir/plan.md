# Plan: test-aislado monta el git de un worktree (solo lectura) y el test de gitkeep se salta con motivo

Repo: `hefesto-scaffold`, worktree `/tmp/ai-worktrees/hefesto-scaffold-aislado-gitdir`, rama
`fix/test-aislado-gitdir-worktree` desde `origin/develop` (`84da62e`).

## Diagnóstico

- `tools/dev/test-aislado.sh:213` lanza Pest con `docker run "${comun[@]}" --network …`, y `comun`
  (`tools/dev/test-aislado.sh:132-134`) monta SOLO el checkout en `/app` (más vendor/build del principal si hace
  falta). En un git worktree, `/app/.git` es un ARCHIVO `gitdir: <repo>/.git/worktrees/<nombre>`: esa ruta absoluta
  del host no existe dentro del contenedor, así que todo `git` que corra un test falla con 128.
- Reproducido (21-nov, este worktree, imagen con git `calify-fit-api-runnerci:local`):
  `TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=calify-fit-api-runnerci:local tools/dev/test-aislado.sh aislwt tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php`
  → `6 failed`, exit 1, en `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php:27` (`check-ignore` devuelve 128,
  no 1). En el host el mismo archivo da `6 passed`.
- `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php:17-19`: si no hay `git` o no hay `.git`, hace `return;` y el
  test queda VERDE sin comprobar nada. calify-fit-api (#29) agregó además un `return;` cuando `git rev-parse` falla:
  verde de mentira. Con `GIT_DIR=/nonexistente ./vendor/bin/pest tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php`
  hoy da `6 failed` (no dice por qué).
- `tools/dev/test-aislado.sh:54` ya llama `git rev-parse --git-common-dir` dentro de `$(dirname "$(…)")`; en un
  proyecto generado con `--no-git` falla, imprime `fatal: …` y SIGUE (el estado es el de `dirname`). El código nuevo
  NO puede romper eso: un `x="$(git …)"` suelto bajo `set -e` cortaría el script en un checkout sin git.
- Ninguna imagen del scaffold trae git (`hefesto-php-runtime:local`, `hefesto-scaffold-app:*`: `git: not found`);
  `calify-fit-api-runnerci:local` (Hefesto, misma base PHP 8.5) sí trae git y bash. Por eso la prueba real en
  contenedor usa esa imagen.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa en un script de bash (montar dos rutas
  más cuando `--git-dir` difiere de `--git-common-dir`) y cambiar tres `return` por `markTestSkipped`; no hay tres
  casos concretos ni acoplamiento que justifique un patrón.

## Tarea 1: test-aislado detecta el worktree y monta su git en solo lectura

Archivos: `tools/dev/test-aislado.sh` (modificar) y `tests/Generador/TestAisladoGitDelWorktreeTest.php` (nuevo,
EXACTAMENTE el contenido de abajo; no se cambia ni una aserción).

### Test (escribirlo primero, debe fallar antes del cambio)

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\File;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

/**
 * `tools/dev/test-aislado.sh` desde un git worktree REAL (git de verdad) con `docker`
 * FALSO antepuesto al PATH: ningún contenedor real. En un worktree `.git` es un archivo
 * `gitdir: <repo>/.git/worktrees/<n>` cuya ruta no existe dentro del contenedor, y todo
 * `git` de un test falla. El script monta en SOLO LECTURA el git-common-dir y el gitdir
 * del worktree en sus MISMAS rutas absolutas, y nada más. Desde un checkout normal (o
 * sin git) no monta nada nuevo.
 */
afterEach(function (): void {
    foreach ($GLOBALS['aislado_wt_tmp'] ?? [] as $dir) {
        File::deleteDirectory($dir);
    }
    $GLOBALS['aislado_wt_tmp'] = [];
});

/** @return array<string, string|false> */
function aisladoWtEntornoGit(string $home): array
{
    return [
        'HOME' => $home,
        'GIT_CONFIG_GLOBAL' => '/dev/null',
        'GIT_CONFIG_NOSYSTEM' => '1',
        'GIT_DIR' => false,
        'GIT_WORK_TREE' => false,
        'GIT_COMMON_DIR' => false,
        'GIT_INDEX_FILE' => false,
    ];
}

function aisladoWtGit(string $cwd, string $home, string ...$args): void
{
    $p = new Process([
        'git', '-c', 'core.fsmonitor=false', '-c', 'core.hooksPath=/dev/null',
        '-c', 'user.name=prueba', '-c', 'user.email=prueba@example.invalid',
        '-c', 'init.defaultBranch=main', '-c', 'commit.gpgsign=false', ...$args,
    ], $cwd, aisladoWtEntornoGit($home));
    $p->mustRun();
}

/**
 * Repo principal real con el script versionado y un worktree real de él.
 *
 * @return array{tmp: string, principal: string, wt: string, bin: string, log: string, corriendo: string, comun: string, gitdir: string}
 */
function aisladoWtEscenario(string $nombrePrincipal = 'principal'): array
{
    $tmp = (string) realpath(sys_get_temp_dir()).'/aislado-wt-'.bin2hex(random_bytes(6));
    $GLOBALS['aislado_wt_tmp'][] = $tmp;
    $principal = $tmp.'/'.$nombrePrincipal;
    $wt = $tmp.'/wt';
    $bin = $tmp.'/bin';
    mkdir($principal.'/tools/dev', 0777, true);
    mkdir($bin, 0777, true);

    copy(base_path('tools/dev/test-aislado.sh'), $principal.'/tools/dev/test-aislado.sh');
    chmod($principal.'/tools/dev/test-aislado.sh', 0755);
    file_put_contents($principal.'/docker-compose.yml', <<<'YAML'
        services:
          app:
            container_name: proyecto-wt-app-frankenphp
          db:
            container_name: proyecto-wt-app-mariadb
        YAML);
    file_put_contents($principal.'/.gitignore', "/vendor/\n/.env\n");

    aisladoWtGit($principal, $tmp, 'init', '-q');
    aisladoWtGit($principal, $tmp, 'add', '-A');
    aisladoWtGit($principal, $tmp, 'commit', '-q', '-m', 'base');
    aisladoWtGit($principal, $tmp, 'worktree', 'add', '-q', '-b', 'rama-wt', $wt);

    // vendor/ propio (no versionado) en los dos checkouts: así el script no monta el del principal.
    foreach ([$principal, $wt] as $checkout) {
        mkdir($checkout.'/vendor', 0777, true);
        file_put_contents($checkout.'/vendor/autoload.php', '<?php');
    }

    file_put_contents($bin.'/docker', <<<'SH'
        #!/usr/bin/env bash
        printf 'docker\x1f' >> "$FAKE_LOG"; printf '%s\x1f' "$@" >> "$FAKE_LOG"; printf '\n' >> "$FAKE_LOG"
        case "$1" in
            inspect)
                imagen="$(awk -v n="$2" '$1 == n { print $2 }' "$FAKE_RUNNING")"
                [ -n "$imagen" ] || exit 1
                case "$*" in
                    *Config.Image*) echo "$imagen" ;;
                    *Networks*) echo "red_falsa" ;;
                esac
                ;;
            ps) cat "$FAKE_RUNNING" ;;
            exec) case "$*" in *printenv*) echo "valor-falso" ;; esac ;;
            run) ;;
            *) exit 1 ;;
        esac
        SH);
    chmod($bin.'/docker', 0755);

    $esc = [
        'tmp' => $tmp, 'principal' => $principal, 'wt' => $wt, 'bin' => $bin,
        'log' => $tmp.'/llamadas.log', 'corriendo' => $tmp.'/corriendo.txt',
        'comun' => $principal.'/.git', 'gitdir' => $principal.'/.git/worktrees/wt',
    ];
    file_put_contents($esc['log'], '');
    file_put_contents($esc['corriendo'], "proyecto-wt-app-frankenphp proyecto-wt-app:1\nproyecto-wt-app-mariadb mariadb:11\n");

    return $esc;
}

/**
 * @param  array{tmp: string, principal: string, wt: string, bin: string, log: string, corriendo: string, comun: string, gitdir: string}  $esc
 * @return array{code: int|null, err: string, llamadas: list<list<string>>}
 */
function aisladoWtCorre(array $esc, string $checkout): array
{
    file_put_contents($esc['log'], '');
    $proceso = new Process(
        ['bash', $checkout.'/tools/dev/test-aislado.sh', 'prueba', '--filter=algo'],
        $checkout,
        array_merge(aisladoWtEntornoGit($esc['tmp']), [
            // git REAL (no hay git falso en bin/), docker falso.
            'PATH' => $esc['bin'].':/usr/local/bin:/usr/bin:/bin',
            'TMPDIR' => $esc['tmp'],
            'FAKE_LOG' => $esc['log'],
            'FAKE_RUNNING' => $esc['corriendo'],
            'TEST_AISLADO_DB' => false,
            'TEST_AISLADO_IMAGEN' => false,
            'TEST_AISLADO_MOTOR' => false,
        ]),
    );
    $proceso->run();

    $llamadas = [];
    foreach (array_filter(explode("\n", (string) file_get_contents($esc['log']))) as $linea) {
        $partes = explode("\x1f", $linea);
        array_pop($partes);
        $llamadas[] = $partes;
    }

    return ['code' => $proceso->getExitCode(), 'err' => $proceso->getErrorOutput(), 'llamadas' => $llamadas];
}

/**
 * @param  list<list<string>>  $llamadas
 * @return list<string>|null
 */
function aisladoWtLlamada(array $llamadas, string $subcomando): ?array
{
    foreach ($llamadas as $llamada) {
        if (($llamada[0] ?? null) === 'docker' && ($llamada[1] ?? null) === $subcomando) {
            return $llamada;
        }
    }

    return null;
}

/**
 * Los valores de cada `-v` del `docker run`, en orden.
 *
 * @param  list<string>  $run
 * @return list<string>
 */
function aisladoWtVolumenes(array $run): array
{
    $volumenes = [];
    foreach ($run as $i => $argumento) {
        if ($argumento === '-v' && isset($run[$i + 1])) {
            $volumenes[] = $run[$i + 1];
        }
    }

    return $volumenes;
}

function aisladoWtSinHerramientas(): bool
{
    return ! is_executable('/bin/bash') || (new ExecutableFinder)->find('git') === null;
}

it('desde un worktree real monta en solo lectura el git-common-dir y el gitdir del worktree en sus mismas rutas, y nada más', function (): void {
    $esc = aisladoWtEscenario();
    expect(trim((string) file_get_contents($esc['wt'].'/.git')))->toBe('gitdir: '.$esc['gitdir'])
        ->and(is_dir($esc['gitdir']))->toBeTrue();

    $r = aisladoWtCorre($esc, $esc['wt']);

    expect($r['code'])->toBe(0, $r['err']);
    $run = aisladoWtLlamada($r['llamadas'], 'run');
    expect($run)->not->toBeNull();
    expect(aisladoWtVolumenes($run))->toBe([
        $esc['wt'].':/app',
        $esc['comun'].':'.$esc['comun'].':ro',
        $esc['gitdir'].':'.$esc['gitdir'].':ro',
    ]);
    expect(end($run))->toBe('--filter=algo');
})->skip(fn (): bool => aisladoWtSinHerramientas(), 'necesita bash y git en el host');

it('desde el checkout normal no monta nada más que el checkout en /app', function (): void {
    $esc = aisladoWtEscenario();

    $r = aisladoWtCorre($esc, $esc['principal']);

    expect($r['code'])->toBe(0, $r['err']);
    $run = aisladoWtLlamada($r['llamadas'], 'run');
    expect($run)->not->toBeNull();
    expect(aisladoWtVolumenes($run))->toBe([$esc['principal'].':/app']);
    foreach ($run as $argumento) {
        expect($argumento)->not->toContain('/.git');
    }
})->skip(fn (): bool => aisladoWtSinHerramientas(), 'necesita bash y git en el host');

it('en un directorio sin git (proyecto generado con --no-git) sigue corriendo y no monta git', function (): void {
    $esc = aisladoWtEscenario();
    $sinGit = $esc['tmp'].'/sin-git';
    mkdir($sinGit.'/tools/dev', 0777, true);
    mkdir($sinGit.'/vendor', 0777, true);
    copy($esc['principal'].'/tools/dev/test-aislado.sh', $sinGit.'/tools/dev/test-aislado.sh');
    copy($esc['principal'].'/docker-compose.yml', $sinGit.'/docker-compose.yml');
    file_put_contents($sinGit.'/vendor/autoload.php', '<?php');

    $r = aisladoWtCorre($esc, $sinGit);

    expect($r['code'])->toBe(0, $r['err']);
    $run = aisladoWtLlamada($r['llamadas'], 'run');
    expect($run)->not->toBeNull();
    expect(aisladoWtVolumenes($run))->toBe([$sinGit.':/app']);
})->skip(fn (): bool => aisladoWtSinHerramientas(), 'necesita bash y git en el host');

it('falla cerrado, sin tocar la base ni lanzar el contenedor, si la ruta del git lleva ":" (docker -v no la monta)', function (): void {
    $esc = aisladoWtEscenario('repo:raro');

    $r = aisladoWtCorre($esc, $esc['wt']);

    expect($r['code'])->toBe(1)
        ->and($r['err'])->toContain('No monto el git del worktree')
        ->and($r['err'])->toContain($esc['comun'])
        ->and(aisladoWtLlamada($r['llamadas'], 'run'))->toBeNull()
        ->and(aisladoWtLlamada($r['llamadas'], 'exec'))->toBeNull();
})->skip(fn (): bool => aisladoWtSinHerramientas(), 'necesita bash y git en el host');

it('falla cerrado si el gitdir del worktree ya no existe', function (): void {
    $esc = aisladoWtEscenario();
    File::deleteDirectory($esc['gitdir']);

    $r = aisladoWtCorre($esc, $esc['wt']);

    expect($r['code'])->toBe(1)
        ->and($r['err'])->toContain('No monto el git del worktree')
        ->and($r['err'])->toContain($esc['wt'].'/.git')
        ->and(aisladoWtLlamada($r['llamadas'], 'run'))->toBeNull()
        ->and(aisladoWtLlamada($r['llamadas'], 'exec'))->toBeNull();
})->skip(fn (): bool => aisladoWtSinHerramientas(), 'necesita bash y git en el host');
```

### Cambio en `tools/dev/test-aislado.sh`

1. Insertar este bloque EXACTO justo antes de la línea
   `# ── base de datos y red del stack (solo Pest las necesita) ─────────────────────` (hoy `:162`), es decir, después
   del bloque `--pint` (que NO cambia) y antes de cualquier `docker inspect`/`docker exec` de la base:

```bash
# ── git de un worktree (solo Pest) ─────────────────────────────────────────────
# En un worktree `.git` es un ARCHIVO `gitdir: <repo>/.git/worktrees/<n>`: esa ruta del
# host no existe dentro del contenedor y todo `git` de un test falla. Se montan en SOLO
# LECTURA el git-common-dir y el gitdir del worktree en sus MISMAS rutas absolutas, y
# nada más del host. En un checkout normal los dos son "$raiz/.git" (ya va con /app) y
# no se agrega nada; sin git (generado con --no-git) tampoco. git corre con fsmonitor y
# hooks neutralizados: no ejecuta nada del repo.
montaje_git=()
git_host=(git -C "$raiz" -c core.fsmonitor=false -c core.hooksPath=/dev/null)
fallar_git() { echo "No monto el git del worktree: $1" >&2; exit 1; }
# `.git` ARCHIVO que git no reconoce = worktree con su gitdir borrado o movido: se
# falla cerrado en vez de correr la suite con un git roto dentro del contenedor.
if [ -f "$raiz/.git" ] && ! "${git_host[@]}" rev-parse --git-dir >/dev/null 2>&1; then
    fallar_git "$raiz/.git es un archivo pero git no lo reconoce (¿se borró su gitdir? prueba git worktree prune)"
fi
if git_comun="$("${git_host[@]}" rev-parse --path-format=absolute --git-common-dir 2>/dev/null)" \
    && git_propio="$("${git_host[@]}" rev-parse --path-format=absolute --git-dir 2>/dev/null)" \
    && [ "$git_propio" != "$git_comun" ]; then
    for ruta in "$git_comun" "$git_propio"; do
        case "$ruta" in /*) ;; *) fallar_git "la ruta no es absoluta: $ruta" ;; esac
        case "$ruta" in *:* | *,*) fallar_git "la ruta lleva ':' o ',' y docker -v no la monta bien: $ruta" ;; esac
        [ -d "$ruta" ] || fallar_git "no existe el directorio $ruta"
    done
    case "$git_propio/" in
        "$git_comun"/worktrees/*) ;;
        *) fallar_git "$git_propio no está dentro de $git_comun/worktrees/" ;;
    esac
    montaje_git=(-v "$git_comun:$git_comun:ro" -v "$git_propio:$git_propio:ro")
fi
```

2. En el `exec docker run` final de Pest (hoy `:213`), insertar `"${montaje_git[@]}"` justo después de
   `"${comun[@]}"`: `exec docker run "${comun[@]}" "${montaje_git[@]}" --network "$red" "${tty[@]}" \`. Nada más de
   esa invocación cambia.
3. En el comentario de cabecera, sección «Qué hace», agregar una viñeta de una o dos líneas: desde un worktree monta
   en solo lectura su git-common-dir y su gitdir en las mismas rutas (para que `git` funcione en los tests); en un
   checkout normal no monta nada más.
4. NO cambiar `:54` (`principal=…`), el bloque `--js`, el bloque `--pint`, `comun`, ni los mensajes existentes.

### Verificación

- Rojo (antes del cambio del script, con el test ya escrito):
  `bash $S/verificar.sh aislado-gitdir 1 --rojo './vendor/bin/pest tests/Generador/TestAisladoGitDelWorktreeTest.php'`
  → el test 1 (y el 4) fallan; `verificar.sh` sale 0 porque el comando falló.
- Verde:
  `bash $S/verificar.sh aislado-gitdir 1 './vendor/bin/pest tests/Generador/TestAisladoGitDelWorktreeTest.php tests/Generador/TestAisladoSimuladoTest.php tests/Generador/TestAisladoViajaAlProyectoTest.php'`
  → `exit=0`, 0 failed (5 nuevos + los existentes en verde).
- `bash $S/verificar.sh aislado-gitdir 1 'bash -n tools/dev/test-aislado.sh && shellcheck -S error tools/dev/test-aislado.sh'`
  → `exit=0`. (`-S error` y no `warning`: en `origin/develop` ya hay un SC2054 preexistente en la línea del
  `--tmpfs …uid=…,gid=…` del vendor, que es correcto y no se toca. Comprobado por el arquitecto: el bloque nuevo
  aplicado sobre el script pasa `bash -n` y no agrega avisos de shellcheck.)

### Criterios de aceptación

- Los 5 tests nuevos en verde; `TestAisladoSimuladoTest` y `TestAisladoViajaAlProyectoTest` siguen en verde sin
  tocarlos.
- Desde un checkout normal el `docker run` de Pest tiene exactamente los mismos `-v` que antes.
- Solo se montan el git-common-dir y el gitdir del worktree, en `:ro`; ninguna otra ruta del home.

## Tarea 2: LosGitkeepDeStorageNoSeIgnoranTest se salta con motivo cuando git no funciona

Archivos: `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php` (modificar) y
`tests/Generador/GitkeepSinGitSeSaltaTest.php` (nuevo, EXACTAMENTE este contenido).

### Test (escribirlo primero)

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

/**
 * `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php` viaja al proyecto generado y
 * corre en contenedores donde git puede no funcionar (sin binario, sin `.git`, o un
 * worktree cuyo gitdir no está montado). En ese caso NO puede quedar verde sin haber
 * comprobado nada: se salta con un motivo que lo dice.
 */
it('sin un git que funcione, el test de gitkeep se salta con motivo en vez de pasar ni fallar', function (): void {
    $proceso = new Process(
        [PHP_BINARY, base_path('vendor/bin/pest'), 'tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php', '--colors=never', '--display-skipped'],
        base_path(),
        ['GIT_DIR' => sys_get_temp_dir().'/no-existe-'.bin2hex(random_bytes(6))],
    );
    $proceso->setTimeout(300);
    $proceso->run();
    $salida = $proceso->getOutput().$proceso->getErrorOutput();

    expect($proceso->getExitCode())->toBe(0, $salida)
        ->and($salida)->toMatch('/Tests:\s+6 skipped/')
        ->and($salida)->not->toContain('passed')
        ->and($salida)->not->toContain('failed')
        ->and($salida)->toContain('git no funciona');
});
```

### Cambio en `tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php`

Reemplazar las líneas 17-19 (el `if (… find('git') === null || … .git …) { return; }`) por EXACTAMENTE esto; la
primera aserción (sobre el `.gitignore`) y el `check-ignore --no-index` de después no cambian:

```php
    if ((new ExecutableFinder)->find('git') === null) {
        test()->markTestSkipped("git no está instalado en este entorno: no se comprobó si git ignora {$carpeta}/.gitkeep.");
    }
    if (! is_dir(base_path('.git')) && ! is_file(base_path('.git'))) {
        test()->markTestSkipped("base_path() no es un checkout de git (no hay .git): no se comprobó si git ignora {$carpeta}/.gitkeep.");
    }
    $repositorio = new Process(['git', '-c', 'core.fsmonitor=false', 'rev-parse', '--is-inside-work-tree'], base_path());
    $repositorio->run();
    if (! $repositorio->isSuccessful()) {
        test()->markTestSkipped('git no funciona en '.base_path().' ('.trim($repositorio->getErrorOutput()).'). '
            .'Si es un worktree dentro de un contenedor, falta montar su git-common-dir (tools/dev/test-aislado.sh lo hace). '
            ."No se comprobó si git ignora {$carpeta}/.gitkeep.");
    }
```

### Verificación

- Rojo: `bash $S/verificar.sh aislado-gitdir 2 --rojo './vendor/bin/pest tests/Generador/GitkeepSinGitSeSaltaTest.php'`
  (hoy el subproceso da `6 failed`).
- Verde: `bash $S/verificar.sh aislado-gitdir 2 './vendor/bin/pest tests/Generador/GitkeepSinGitSeSaltaTest.php tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php'`
  → `exit=0`; el archivo Feature, en el host con git, da `6 passed` (no skipped).

### Criterios de aceptación

- Con git funcionando el test comprueba de verdad (6 passed); sin git, 6 skipped con motivo; nunca verde sin
  comprobar.

## Tarea 3: prueba real en contenedor desde este worktree + CHANGELOG

Archivos: `CHANGELOG.md` (solo una entrada en `## Sin publicar`, sección `### Corregido` o equivalente: qué cambió y
qué tiene que traerse un sistema ya generado: el bloque de `test-aislado.sh` y el skip honesto del test de gitkeep).

Contenedores de prueba propios de este carril (ya corren): `hefesto-aislwt-pruebas-mariadb` y
`hefesto-aislwt-pruebas-redis` (red `hefesto-aislwt-net`, alias `db` y `redis`). NO usar ningún otro contenedor de base
y NUNCA los `scaffold-laravel-filament-pwa-*`, `calify-*` ni `hefesto-portal-*`.

### Verificación (esto es el punto del carril: git funciona DENTRO del contenedor desde un worktree)

- `bash $S/verificar.sh aislado-gitdir 3 'TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=calify-fit-api-runnerci:local tools/dev/test-aislado.sh aislwt tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php --colors=never --display-skipped'`
  → `exit=0` y `Tests:    6 passed` (NO skipped). Antes del cambio esto daba `6 failed`.
- `bash $S/verificar.sh aislado-gitdir 3 'TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh aislwt tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php --colors=never --display-skipped'`
  → `exit=0`, `6 skipped` con el motivo «git no está instalado» (esa imagen no trae git).

## Verificación final

- `bash $S/verificar.sh aislado-gitdir final './vendor/bin/pest --testsuite=Generador'` → `exit=0`, 0 failed.
- `bash $S/verificar.sh aislado-gitdir final 'TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh aislwt --testsuite=Unit'` → `exit=0`.
- `bash $S/verificar.sh aislado-gitdir final 'TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh aislwt --testsuite=Feature'` → `exit=0`, 0 failed.
- `bash $S/verificar.sh aislado-gitdir final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → `exit=0`.
- `bash $S/verificar.sh aislado-gitdir final 'TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh aislwt --pint --test'` → `exit=0`.
- `bash $S/verificar.sh aislado-gitdir final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh aislado-gitdir final 'universal-pattern-detector --with-semgrep .'` → `exit=0`.
- Proyecto generado. El token va solo en el entorno del comando, nunca impreso ni escrito; cuenta `buguenocesar92`;
  nunca `gh auth switch`:
  ```bash
  G=/tmp/ai-worktrees/gen-aislwt; rm -rf "$G"; mkdir -p "$G"
  COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user buguenocesar92)\"}}" php bin/scaffold new "Aislwt Prueba" "$G" --shared=hefesto --no-up --no-git --no-assets
  ```
  Si el generado no trae `vendor/`, `composer -d $P install --no-interaction --no-progress` con el mismo
  `COMPOSER_AUTH` en el entorno. Registrar:
  `bash $S/verificar.sh aislado-gitdir final 'P=/tmp/ai-worktrees/gen-aislwt/aislwt-prueba; grep -q "montaje_git" $P/tools/dev/test-aislado.sh && grep -q "markTestSkipped" $P/tests/Feature/LosGitkeepDeStorageNoSeIgnoranTest.php && test ! -e $P/tests/Generador/TestAisladoGitDelWorktreeTest.php && TEST_AISLADO_DB=hefesto-aislwt-pruebas-mariadb TEST_AISLADO_IMAGEN=hefesto-php-runtime:local $P/tools/dev/test-aislado.sh aislgen'`
  → `exit=0`, 0 failed (el generado es `--no-git`: el test de gitkeep sale skipped con motivo, y el script nuevo NO
  debe cortar por falta de git). Si el directorio del slug no es `aislwt-prueba`, ajustar `P` y dejarlo escrito en
  `verificacion.txt`.
- `git status --porcelain` limpio al terminar (salvo `.superpowers/`, ignorado).

## Fuera de alcance

- `~/Dev/personal/calify-fit-api` y cualquier otro proyecto ya generado (el arquitecto lo adopta en otra rama).
- El bloque `--js`, el bloque `--pint`, `principal=` (`:54`), la deducción de contenedores y las credenciales.
- Agregar git a ninguna imagen, Dockerfile, workflows de CI, `composer.json`/`composer.lock`, la skill del arquitecto.
- `CandadosDelEcosistemaTest` (no usa git; su WARN viene de candados que se omiten a propósito).
- Submódulos (`.git` archivo hacia `<super>/.git/modules/<x>`: ahí `--git-dir` == `--git-common-dir`, no se monta
  nada y dentro del contenedor el test de gitkeep se salta con motivo).

## Notas del arquitecto (riesgo aceptado y crítica)

- Montar el git-common-dir expone al contenedor de pruebas, en solo lectura, `config`, objetos y metadatos de los
  demás worktrees del mismo repo. Es el mismo código y el mismo usuario que ya corre en el host; no se monta nada
  fuera de ese `.git`. Si un remoto llevara un token en la URL, también quedaría legible: los remotos de Hefesto
  son SSH/https sin credencial embebida.
- Crítica externa: DeepSeek sin saldo (rc=6) y Codex sin cuota (22-nov 04:58); la hizo el arquitecto. Hallazgo
  propio corregido antes de re-sellar: un worktree con el gitdir borrado hacía que `rev-parse` fallara y el bloque
  lo tratara como «sin git»; ahora un `.git` archivo que git no reconoce falla cerrado.

PLAN_LISTO
