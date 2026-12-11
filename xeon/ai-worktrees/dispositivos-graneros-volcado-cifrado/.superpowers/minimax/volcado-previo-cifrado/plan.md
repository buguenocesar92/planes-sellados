# Plan: el respaldo previo a migrar de dispositivos-graneros se escribe cifrado con age

## Datos de cliente: no

Rama `feature/claude-volcado-previo-cifrado-20261206`, creada desde `origin/develop` (0938b67), en el worktree
`/home/cesar/ai-worktrees/dispositivos-graneros-volcado-cifrado`. Slug: `volcado-previo-cifrado`.
Zona sensible (`.github/workflows/`): la aprobación del revisor queda provisional hasta `confirmar`.
Revisión r3: incorpora las críticas de las rondas 1 y 2 de `critica-plan.md` (ver «Objeciones atendidas» y «Objeciones descartadas»). El
diseño es el mismo en plataforma-graneros, control-acceso-graneros, dispositivos-graneros y seguridad-graneros.

## Objetivo

El paso «Desplegar y verificar» de `.github/workflows/desplegar.yml` vuelca la base antes de migrar a `respaldos/dispositivos-graneros-AAAAMMDD-HHMMSS.sql`
**en claro** (datos personales, Ley 21.719). Tiene que quedar cifrado con el criterio del respaldo nocturno
(`plataforma-graneros/deploy/respaldos/lib-respaldo.sh`, `volcar_y_cifrar`):

- carpeta propia `respaldos/previo-despliegue/` (relativa al checkout, `RUTA_DESPLIEGUE`);
- `MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot … --databases "$MARIADB_DATABASE" --add-drop-database`
  (nunca `-p`; el volcado trae su `CREATE DATABASE`/`USE`, que `restaurar-graneros.sh` necesita para cargarlo);
- `| awk` que deja pasar todo y falla si la última línea no es `-- Dump completed on` `| gzip -6 |
  age -r "$CLAVE_AGE" -o "$PARCIAL"`, con `set -euo pipefail` dentro del bloque;
- `CLAVE_AGE` = clave **pública** literal de `plataforma-graneros/deploy/respaldos/lib-respaldo.sh:7`
  (`age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn`), con un comentario que diga de dónde sale;
- antes de volcar, `command -v age` con `::error::Falta age …` y el PATH (falla cerrado y dice la causa);
- se escribe a `<destino>.sql.gz.age.parcial` con `age -o` (**nunca** con `>`) y solo si todo salió bien se renombra a
  `respaldos/previo-despliegue/dispositivos-graneros-AAAAMMDD-HHMMSS.sql.gz.age`;
- si el volcado sale con error, sin marca de cierre o vacío, si gzip o age fallan, o si el `.parcial` pesa menos de
  512 bytes (`tam_minimo` de `lib-respaldo.sh` para MariaDB), el despliegue se corta con `::error::` y no queda ningún
  archivo (`trap … EXIT` borra el `.parcial`; `INT`/`TERM` salen por `exit 143` para que corra). Los `.parcial`
  huérfanos de más de 60 minutos se podan antes de volcar. No se descifra en el VPS;
- `umask 077` en el subshell, archivo final `640`, `respaldos/` y la carpeta propia `700` (también cuando esta vez no
  hay base que respaldar);
- retención de 37 días sobre `previo-despliegue/dispositivos-graneros-*.sql.gz.age`. Se **conserva** la poda de los `.sql` heredados a 37 días (`find respaldos -maxdepth 1 … 'dispositivos-graneros-*.sql' -mtime +37 -delete`): ya existía y quitarla dejaría los volcados en claro para siempre.
- el aviso de `volver_atras` da el comando completo de restauración (`restaurar-graneros.sh $(id -un) --archivo …
  --contenedor … --motor mariadb --detener …`), y la documentación del repo deja de describir el volcado en claro.

## Diagnóstico (archivo:línea)

- `.github/workflows/desplegar.yml:461-494`: bloque de respaldo. `:478` `DB_CONTENEDOR="dispositivos-graneros-app-mariadb"`;
  `:485` `DUMP="respaldos/dispositivos-graneros-$(date …).sql"`; `:486-488`
  `docker exec -i … 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" …' > "$DUMP"` (**en claro**, contraseña en `-p`);
  `:489` `chmod 600`; `:490` poda `dispositivos-graneros-*.sql` a 37 días.
- `:589`: aviso «Restaurar la base es MANUAL, con el respaldo de esta corrida (respaldos/).»; `:617`
  `trap volver_atras EXIT`; `:499` `$COMPOSE pull app worker` (lo primero que va después); `:646` `migrate:status`.
- Restauración: `plataforma-graneros/deploy/respaldos/restaurar-graneros.sh:231-233` carga con `mariadb -uroot` sin
  elegir base (hecho para el nocturno `--all-databases`): un volcado de una base sin `--databases` falla con «No
  database selected». `islas.conf` de **develop** tiene `app-dispositivos` (`:15`), el de **main** no (`:7-14`): el
  aviso pasa `--contenedor/--motor/--detener` explícitos (`restaurar-graneros.sh:70-76,86-94`) para no depender de eso.
- `README-despliegue.md:23-27` (paso 3): «en `respaldos/` con permisos 600 y poda a los 37 días».
- `tests/Unit/WorkflowDeDespliegueTest.php:155-171` exige `chmod 600` y la poda de `.sql`: se actualiza.
  `tests/Unit/DespliegueVuelveAtrasTest.php`: su doble de `docker` no responde a `ps`, el respaldo se omite y no cambia.
- `CHANGELOG.md:10` `## Sin publicar`. `.gitignore` no ignora `respaldos/` (`:61` ignora `.superpowers/`).
- `tests/Unit/VersionDeFrankenphpTest.php` ya falla en `develop` sin este cambio: queda fuera de la verificación local.
- `desplegar.yml:473-477`: comentario «El dump lleva los teléfonos inscritos y sus responsables en claro: se crea en
  600 (y la carpeta en 700)…» justo encima del bloque; se reemplaza (y un test exige que «se crea en 600» no quede).
- Referencia (plataforma-graneros, origin/develop): `deploy/respaldos/lib-respaldo.sh:7` (clave pública), `:43-61`
  (marca de cierre), `:69-74` (`tam_minimo` 512), `:118-130` (`MYSQL_PWD`), `:241-270` (`volcar_y_cifrar`);
  `restaurar-graneros.sh:70-76,86-94` (`--archivo/--contenedor/--motor/--detener`), `:144` (exige la marca de cierre),
  `:231-233` (carga sin elegir base); `deploy/respaldos/notebook/preparar-origen-en-vps.sh:16,86` (los `.age` son 640).
- **Camino de restauración en el workflow: no existe.** `volver_atras` vuelve imagen y checkout; la base se restaura a
  mano desde el equipo (la clave privada no está en el VPS). Este plan no lo automatiza (ver «Fuera de alcance»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una tubería de shell dentro de un paso de workflow (volcado →
  marca de cierre → compresión → cifrado → renombre atómico). No hay tipos ni variantes que intercambiar.

## Tarea 1: el respaldo previo se cifra con age

Archivos que se tocan: `.github/workflows/desplegar.yml`, `README-despliegue.md`, `CHANGELOG.md`, `.gitignore`, `tests/Unit/VolcadoPrevioCifradoTest.php`, `tests/Unit/WorkflowDeDespliegueTest.php`. Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Unit/VolcadoPrevioCifradoTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * El respaldo previo a migrar de «Desplegar y verificar» se escribe CIFRADO con
 * age, como el respaldo nocturno de plataforma-graneros
 * (deploy/respaldos/lib-respaldo.sh): mariadb-dump | marca de cierre | gzip |
 * age -r <clave pública>. El volcado lleva datos personales (Ley 21.719) y antes
 * quedaba en claro en el VPS.
 *
 * Se ejecuta el bash real del bloque, delimitado en el workflow por
 * «# --- respaldo previo: inicio ---» y «# --- respaldo previo: fin ---», con
 * `docker`, `mariadb-dump` y `age` falsos en el PATH (sin Docker, sin red y sin
 * la clave privada, que nunca está en el VPS).
 */
const VOLCADO_CIFRADO_WORKFLOW = '.github/workflows/desplegar.yml';

const VOLCADO_CIFRADO_SERVICIO = 'dispositivos-graneros';

const VOLCADO_CIFRADO_CONTENEDOR = 'dispositivos-graneros-app-mariadb';

// La primera línea del paso que tiene que ir DESPUÉS del respaldo.
const VOLCADO_CIFRADO_DESPUES = '$COMPOSE pull app worker';

// Clave PÚBLICA de age: la CLAVE_AGE de plataforma-graneros/deploy/respaldos/lib-respaldo.sh.
const VOLCADO_CIFRADO_CLAVE = 'age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn';

const VOLCADO_CIFRADO_CENTINELA = 'VECINO-CENTINELA-SIN-CIFRAR';

const VOLCADO_CIFRADO_INICIO = '# --- respaldo previo: inicio ---';

const VOLCADO_CIFRADO_FIN = '# --- respaldo previo: fin ---';

// El script es bash (corre en el runner del VPS). La imagen de desarrollo es
// Alpine y no lo trae: ahí se omiten los de comportamiento. Por eso el verde se
// exige con --fail-on-skipped y con el PHP del host.
function volcadoCifradoSinBash(): bool
{
    return (new Process(['sh', '-c', 'command -v bash && command -v gzip']))->run() !== 0;
}

function volcadoCifradoWorkflow(): string
{
    return (string) file_get_contents(dirname(__DIR__, 2).'/'.VOLCADO_CIFRADO_WORKFLOW);
}

/** El `run:` del paso «Desplegar y verificar» del job `desplegar`. */
function volcadoCifradoPaso(): string
{
    $flujo = Yaml::parse(volcadoCifradoWorkflow());
    foreach ($flujo['jobs']['desplegar']['steps'] ?? [] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) ($paso['run'] ?? '');
        }
    }

    return '';
}

/** Las líneas del bloque delimitado, marcas incluidas ('' si no está). */
function volcadoCifradoBloque(): string
{
    $bloque = [];
    $dentro = false;
    foreach (explode("\n", volcadoCifradoWorkflow()) as $linea) {
        if (str_contains($linea, VOLCADO_CIFRADO_INICIO)) {
            $dentro = true;
        }
        if ($dentro) {
            $bloque[] = $linea;
        }
        if ($dentro && str_contains($linea, VOLCADO_CIFRADO_FIN)) {
            return implode("\n", $bloque)."\n";
        }
    }

    return '';
}

/** El bloque sin comentarios de línea completa ni comentarios finales « #…». */
function volcadoCifradoBloqueSinComentarios(): string
{
    $salida = [];
    foreach (explode("\n", volcadoCifradoBloque()) as $linea) {
        if (preg_match('/^\s*#/', $linea) === 1) {
            continue;
        }
        $salida[] = (string) preg_replace('/\s#.*$/', '', $linea);
    }

    return implode("\n", $salida);
}

/**
 * Corre el bloque con dobles en un directorio temporal.
 *
 * @param  'ok'|'vacio'|'minimo'|'falla'|'cortado'  $modoDump  falla: todo el volcado, con cierre, y sale 2; cortado: sin la marca de cierre, sale 0
 * @param  'ok'|'falla'|'ausente'  $modoAge
 * @param  bool  $sembrar  deja antes respaldos viejos y nuevos, propios y ajenos, y un .parcial huérfano
 * @return array{codigo: int, salida: string, bitacora: string, previo: string, heredado: string, dir: string}
 */
function volcadoCifradoCorrer(string $modoDump = 'ok', string $modoAge = 'ok', bool $sembrar = false, bool $baseCorriendo = true): array
{
    $bloque = volcadoCifradoBloque();
    if ($bloque === '') {
        throw new RuntimeException('faltan las marcas «'.VOLCADO_CIFRADO_INICIO.'» / «'.VOLCADO_CIFRADO_FIN.'» en '.VOLCADO_CIFRADO_WORKFLOW);
    }

    $dir = sys_get_temp_dir().'/volcado-cifrado-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    $trabajo = "$dir/trabajo";
    mkdir($bin, 0777, true);
    mkdir($trabajo, 0777, true);
    $heredado = "$trabajo/respaldos";
    $previo = "$heredado/previo-despliegue";

    file_put_contents("$dir/respaldo.sh", "set -euo pipefail\n".$bloque);

    // docker: `ps` responde que la base corre (salvo $baseCorriendo = false);
    // `exec … sh -c '<cmd>'` corre <cmd> acá, donde `mariadb-dump` es el doble.
    file_put_contents("$bin/docker", <<<'SH'
#!/usr/bin/env bash
echo "docker $*" >> "$BITACORA"
if [[ " $* " == *" ps "* ]]; then
  [ "${MODO_BASE:-corriendo}" = ausente ] || echo cafe0001
  exit 0
fi
if [[ " $* " == *" exec "* ]]; then
  cmd=""; prev=""
  for a in "$@"; do [ "$prev" = "-c" ] && cmd="$a"; prev="$a"; done
  [ -n "$cmd" ] || exit 0
  MARIADB_ROOT_PASSWORD=falsa MARIADB_DATABASE=muni exec sh -c "$cmd"
fi
exit 0
SH);
    // mariadb-dump: 6 KB incompresibles para superar el piso de tamaño. Anota
    // sus argumentos y si recibió MYSQL_PWD.
    file_put_contents("$bin/mariadb-dump", <<<'SH'
#!/usr/bin/env bash
echo "mariadb-dump $* MYSQL_PWD=${MYSQL_PWD:-}" >> "$BITACORA"
[ "${MODO_DUMP:-ok}" = vacio ] && exit 0
[ "${MODO_DUMP:-ok}" = minimo ] && { echo '-- Dump completed on 2026-12-06 12:00:00'; exit 0; }
echo '-- MariaDB dump 10.11'
echo "INSERT INTO vecinos VALUES ('$CENTINELA');"
head -c 6000 /dev/urandom | base64
[ "${MODO_DUMP:-ok}" = cortado ] && exit 0
echo '-- Dump completed on 2026-12-06 12:00:00'
[ "${MODO_DUMP:-ok}" = falla ] && exit 2
exit 0
SH);
    // age: exige -r, anota sus argumentos y escribe una cabecera de age más lo
    // que recibe, a -o o a la salida estándar.
    file_put_contents("$bin/age", <<<'SH'
#!/usr/bin/env bash
echo "age $*" >> "$BITACORA"
if [ "${MODO_AGE:-ok}" = falla ]; then cat > /dev/null; exit 1; fi
r=""; o=""
while [ $# -gt 0 ]; do
  case "$1" in
    -r) r="$2"; shift 2 ;;
    -o) o="$2"; shift 2 ;;
    *) shift ;;
  esac
done
[ -n "$r" ] || { echo 'age: falta -r' >&2; exit 64; }
[ -n "$o" ] && exec > "$o"
printf 'age-encryption.org/v1\n-> X25519 falso\n---\n'
cat
SH);
    foreach (['docker', 'mariadb-dump', 'age'] as $falso) {
        chmod("$bin/$falso", 0755);
    }

    $ruta = "$bin:".getenv('PATH');
    if ($modoAge === 'ausente') {
        // Un PATH con solo las herramientas del bloque y de los dobles: age
        // puede estar instalado en /usr/bin de quien corre el test.
        unlink("$bin/age");
        mkdir("$dir/sistema");
        foreach (['bash', 'sh', 'env', 'awk', 'gzip', 'date', 'mkdir', 'chmod', 'find', 'mv', 'rm', 'stat', 'cat', 'head', 'base64'] as $herramienta) {
            $donde = trim((string) shell_exec('command -v '.escapeshellarg($herramienta)));
            if ($donde === '') {
                throw new RuntimeException("falta $herramienta en el PATH del host");
            }
            symlink($donde, "$dir/sistema/$herramienta");
        }
        $ruta = "$bin:$dir/sistema";
    }

    if ($sembrar) {
        mkdir($previo, 0755, true);
        chmod($heredado, 0755);
        $viejo = (int) strtotime('2020-01-01 00:00:00');
        touch("$previo/".VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql.gz.age', $viejo);
        touch("$previo/".VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql.gz.age.parcial', $viejo);
        touch("$previo/otro-servicio-20200101-000000.sql.gz.age", $viejo);
        touch("$previo/".VOLCADO_CIFRADO_SERVICIO.'-20991231-000000.sql.gz.age');
        touch("$heredado/".VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql', $viejo);
    }

    $proceso = new Process(['bash', "$dir/respaldo.sh"], $trabajo, [
        'PATH' => $ruta,
        'HOME' => $dir,
        'BITACORA' => "$dir/bitacora",
        'CENTINELA' => VOLCADO_CIFRADO_CENTINELA,
        'MODO_DUMP' => $modoDump,
        'MODO_AGE' => $modoAge,
        'MODO_BASE' => $baseCorriendo ? 'corriendo' : 'ausente',
        'COMPOSE' => 'docker compose',
    ]);
    $proceso->setTimeout(60)->run();

    return [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'bitacora' => is_file("$dir/bitacora") ? (string) file_get_contents("$dir/bitacora") : '',
        'previo' => $previo,
        'heredado' => $heredado,
        'dir' => $dir,
    ];
}

/** @return list<string> rutas de los archivos bajo $dir (recursivo), ordenadas */
function volcadoCifradoArchivos(string $dir): array
{
    if (! is_dir($dir)) {
        return [];
    }
    $rutas = [];
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($dir, FilesystemIterator::SKIP_DOTS)) as $archivo) {
        if ($archivo->isFile()) {
            $rutas[] = $archivo->getPathname();
        }
    }
    sort($rutas);

    return $rutas;
}

/** Nada en claro ni a medias: ningún .sql nuevo, .sql.gz, .parcial ni .cola, y el dato personal ilegible. */
function volcadoCifradoSinNadaEnClaro(string $dir): void
{
    foreach (volcadoCifradoArchivos($dir) as $ruta) {
        if (basename($ruta) === VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql') {
            continue; // heredado sembrado por el test de retención
        }
        expect($ruta)->not->toMatch('/\.(sql|sql\.gz|parcial|cola)$/', "quedó en claro o a medias: $ruta")
            ->and((string) file_get_contents($ruta))->not->toContain(VOLCADO_CIFRADO_CENTINELA);
    }
}

function volcadoCifradoLimpiar(string $dir): void
{
    (new Process(['rm', '-rf', $dir]))->run();
}

it('el bloque de respaldo previo está delimitado una vez y va antes de bajar la imagen y migrar', function (): void {
    $flujo = volcadoCifradoWorkflow();
    $paso = volcadoCifradoPaso();
    $fin = strpos($paso, VOLCADO_CIFRADO_FIN);

    expect(substr_count($flujo, VOLCADO_CIFRADO_INICIO))->toBe(1)
        ->and(substr_count($flujo, VOLCADO_CIFRADO_FIN))->toBe(1)
        ->and(volcadoCifradoBloque())->toContain('mariadb-dump -uroot')
        ->and($fin)->not->toBeFalse('el bloque no está en «Desplegar y verificar»')
        ->and(strpos($paso, VOLCADO_CIFRADO_DESPUES))->toBeGreaterThan((int) $fin)
        ->and(strpos($paso, 'php artisan migrate'))->toBeGreaterThan((int) $fin);
});

it('(a) ningún volcado se escribe a un archivo que no termine en .age', function (): void {
    $flujo = volcadoCifradoWorkflow();

    // Ni nombres de respaldo .sql ni redirecciones a .sql/.sql.gz en todo el workflow.
    expect($flujo)->not->toMatch('/=\s*"[^"\n]*\.sql"/')
        ->and($flujo)->not->toMatch('/>\s*"[^"\n]*\.sql(\.gz)?"/')
        ->and($flujo)->not->toMatch('/>\s*[^"\s&]+\.sql(\.gz)?(\s|$)/m');

    // El único mariadb-dump que escribe está dentro del bloque.
    expect(str_replace(volcadoCifradoBloque(), '', $flujo))->not->toContain('mariadb-dump -u');

    // Ningún comentario sigue diciendo que el volcado queda en claro.
    expect($flujo)->not->toContain('se crea en 600');

    // Dentro del bloque no hay NINGUNA redirección de salida a archivo (salvo
    // /dev/null): el cifrado escribe con «age -o», nunca con «>».
    $redirecciones = array_filter(
        explode("\n", volcadoCifradoBloqueSinComentarios()),
        fn (string $l): bool => preg_match('/(^|[^0-9&<>-])>\s*[^&\s]/', $l) === 1
            && preg_match('/>\s*\/dev\/null/', $l) !== 1,
    );
    expect(array_values($redirecciones))->toBe([]);
});

it('(b) la tubería usa pipefail, la marca de cierre, gzip y age -r con la clave del nocturno; sin -p', function (): void {
    $bloque = volcadoCifradoBloqueSinComentarios();

    expect($bloque)->toMatch('/set -[a-z]*o pipefail/')
        ->and($bloque)->toContain('MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot')
        ->and($bloque)->not->toContain('-p"$MARIADB_ROOT_PASSWORD"')
        // restaurar-graneros.sh carga sin elegir base: el volcado trae su CREATE DATABASE/USE.
        ->and($bloque)->toContain('--databases "$MARIADB_DATABASE" --add-drop-database')
        ->and($bloque)->toContain('-- Dump completed on')
        ->and($bloque)->toMatch('/\|\s*gzip(\s|$)/')
        ->and($bloque)->toMatch('/\|\s*age -r "\$CLAVE_AGE" -o "\$PARCIAL"/')
        ->and($bloque)->toContain('command -v age')
        ->and($bloque)->toContain('CLAVE_AGE="'.VOLCADO_CIFRADO_CLAVE.'"')
        // El comentario dice de dónde sale la clave.
        ->and(volcadoCifradoBloque())->toContain('lib-respaldo.sh');
});

it('(c) la retención de 37 días poda los .sql.gz.age del servicio en su carpeta propia', function (): void {
    expect(volcadoCifradoBloqueSinComentarios())
        ->toContain('PREVIO="${PWD}/respaldos/previo-despliegue"')
        ->toMatch('/find "\$PREVIO" -maxdepth 1 -type f -name \''.preg_quote(VOLCADO_CIFRADO_SERVICIO, '/').'-\*\.sql\.gz\.age\' -mtime \+37 -delete/');
});

it('(d) un respaldo sano deja solo un .sql.gz.age en 640, escrito al .parcial y renombrado', function (): void {
    $r = volcadoCifradoCorrer();
    try {
        $archivos = volcadoCifradoArchivos($r['heredado']);

        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($archivos)->toHaveCount(1)
            ->and($archivos[0] ?? '')->toMatch('#^'.preg_quote($r['previo'], '#').'/'.preg_quote(VOLCADO_CIFRADO_SERVICIO, '#').'-\d{8}-\d{6}\.sql\.gz\.age$#')
            ->and(decoct(fileperms($archivos[0]) & 0777))->toBe('640')
            ->and(decoct(fileperms($r['previo']) & 0777))->toBe('700')
            ->and(decoct(fileperms($r['heredado']) & 0777))->toBe('700')
            ->and(substr((string) file_get_contents($archivos[0]), 0, 21))->toBe('age-encryption.org/v1')
            ->and($r['bitacora'])->toMatch('/^age -r '.VOLCADO_CIFRADO_CLAVE.' -o .*\.sql\.gz\.age\.parcial$/m')
            ->and($r['bitacora'])->toMatch('/^mariadb-dump -uroot .*--single-transaction.*--databases muni --add-drop-database MYSQL_PWD=falsa$/m')
            ->and($r['bitacora'])->not->toContain('-pfalsa');
        volcadoCifradoSinNadaEnClaro($r['heredado']);
    } finally {
        volcadoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => volcadoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('(d) corta el despliegue y no deja archivo si el volcado falla, sale cortado, vacío o diminuto, o age falla o falta', function (string $modoDump, string $modoAge): void {
    $r = volcadoCifradoCorrer($modoDump, $modoAge);
    try {
        expect($r['codigo'])->not->toBe(0, "salió 0 con dump=$modoDump age=$modoAge")
            ->and($r['salida'])->toContain('::error::')
            ->and(volcadoCifradoArchivos($r['heredado']))->toBe([]);
        volcadoCifradoSinNadaEnClaro($r['heredado']);
        if ($modoDump === 'minimo') {
            // Trae la marca de cierre: solo el piso de 512 bytes lo puede cortar.
            expect($r['salida'])->toContain('El respaldo cifrado pesa');
        }
        if ($modoAge === 'ausente') {
            expect($r['salida'])->toContain('Falta age')
                ->and($r['bitacora'])->not->toContain('mariadb-dump');
        }
    } finally {
        volcadoCifradoLimpiar($r['dir']);
    }
})->with([
    'mariadb-dump sale con error (pipefail)' => ['falla', 'ok'],
    'el volcado sale sin la marca de cierre' => ['cortado', 'ok'],
    'el volcado sale vacío' => ['vacio', 'ok'],
    'el volcado cifrado pesa menos de 512 bytes' => ['minimo', 'ok'],
    'age falla' => ['ok', 'falla'],
    'age no está en el PATH' => ['ok', 'ausente'],
])->skip(fn (): bool => volcadoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('(c) la retención borra lo propio de más de 37 días y los .parcial huérfanos; los .sql heredados viejos también', function (): void {
    $r = volcadoCifradoCorrer(sembrar: true);
    try {
        $nombres = array_map('basename', volcadoCifradoArchivos($r['heredado']));

        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($nombres)->not->toContain(VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql.gz.age')
            ->and($nombres)->not->toContain(VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql.gz.age.parcial')
            ->and($nombres)->toContain(VOLCADO_CIFRADO_SERVICIO.'-20991231-000000.sql.gz.age')
            ->and($nombres)->toContain('otro-servicio-20200101-000000.sql.gz.age');
        // Los .sql heredados (en claro) siguen saliendo a los 37 días, como antes.
        expect($nombres)->not->toContain(VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql');
    } finally {
        volcadoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => volcadoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('sin base corriendo no vuelca, sigue y deja respaldos/ en 700', function (): void {
    $r = volcadoCifradoCorrer(sembrar: true, baseCorriendo: false);
    try {
        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($r['bitacora'])->not->toContain('mariadb-dump')
            ->and(decoct(fileperms($r['heredado']) & 0777))->toBe('700')
            ->and(decoct(fileperms($r['previo']) & 0777))->toBe('700');
    } finally {
        volcadoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => volcadoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('el aviso de restauración manual da el comando completo para el .sql.gz.age', function (): void {
    preg_match_all('/^.*restaurar la base es.*$/mi', volcadoCifradoWorkflow(), $m);

    expect($m[0])->not->toBeEmpty();
    foreach ($m[0] as $linea) {
        expect($linea)->toContain('.sql.gz.age')
            ->and($linea)->toContain('sudo -u $(id -un) cat')
            ->and($linea)->toContain('restaurar-graneros.sh $(id -un) --archivo')
            ->and($linea)->toContain('--contenedor '.VOLCADO_CIFRADO_CONTENEDOR)
            ->and($linea)->toContain('--motor mariadb')
            ->and($linea)->toContain('--detener dispositivos-graneros-app-frankenphp,dispositivos-graneros-app-worker')
            ->and($linea)->toContain('plataforma-graneros/docs/RESPALDOS.md');
    }
});

it('la carpeta respaldos/ del checkout nunca se versiona', function (): void {
    $lineas = array_map('trim', file(dirname(__DIR__, 2).'/.gitignore') ?: []);

    expect(array_values(array_intersect(['/respaldos/', 'respaldos/', '/respaldos'], $lineas)))->not->toBeEmpty();
});

it('la documentación y el CHANGELOG describen el respaldo cifrado', function (): void {
    $raiz = dirname(__DIR__, 2);
    $guia = (string) file_get_contents("$raiz/README-despliegue.md");
    expect($guia)->toContain('respaldos/previo-despliegue/')
        ->and($guia)->toContain('.sql.gz.age')
        ->and($guia)->not->toContain('en `respaldos/` con permisos 600')
        ->and((string) file_get_contents("$raiz/CHANGELOG.md"))->toContain('.sql.gz.age');
});
```

Rojo antes de tocar el workflow y la documentación (16 fallos):

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 --rojo './vendor/bin/pest --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php'
```

### Implementación exigida

En `.github/workflows/desplegar.yml` reemplazar el bloque de respaldo — desde la línea `DB_CONTENEDOR="…-app-mariadb"` hasta el `fi` que cierra el `else … se omite el respaldo`, inclusive — por exactamente este bloque (sangría de 10
espacios, como el resto del `run:`). Las dos marcas aparecen una sola vez en el archivo:

```bash
          # --- respaldo previo: inicio ---
          # Clave PÚBLICA de age (cifra, no descifra): la misma CLAVE_AGE de
          # plataforma-graneros/deploy/respaldos/lib-respaldo.sh. La privada NO
          # está en el VPS: el respaldo no se puede abrir acá, y así debe ser.
          CLAVE_AGE="age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn"
          DB_CONTENEDOR="dispositivos-graneros-app-mariadb"
          # Carpeta propia: nunca se mezcla con otros *.age de respaldos/ (el
          # nocturno rota los de su carpeta a los 7 días).
          PREVIO="${PWD}/respaldos/previo-despliegue"
          # La carpeta se cierra aunque esta vez no haya base que respaldar.
          if [ -d respaldos ]; then chmod 700 respaldos; fi
          if [ -d "$PREVIO" ]; then chmod 700 "$PREVIO"; fi
          if [ -n "$(docker ps -q --filter "name=^${DB_CONTENEDOR}$" --filter status=running 2>/dev/null || true)" ]; then
              echo "📦 Respaldando la base de datos (cifrado con age)..."
              (
                  set -euo pipefail
                  umask 077
                  command -v age >/dev/null 2>&1 \
                    || { echo "::error::Falta age en el PATH del runner (${PATH}): no se puede cifrar el respaldo. No se despliega."; exit 1; }
                  mkdir -p "$PREVIO"
                  chmod 700 respaldos "$PREVIO"
                  # Restos de una corrida cancelada (cifrados, pero nadie más los poda).
                  find "$PREVIO" -maxdepth 1 -type f -name 'dispositivos-graneros-*.parcial' -mmin +60 -delete
                  DESTINO="${PREVIO}/dispositivos-graneros-$(date +%Y%m%d-%H%M%S).sql.gz.age"
                  PARCIAL="${DESTINO}.parcial"
                  trap 'rm -f "$PARCIAL"' EXIT
                  trap 'exit 143' INT TERM
                  # La contraseña por MYSQL_PWD (con -p se ve en ps). --databases y
                  # --add-drop-database: el volcado trae su CREATE DATABASE/USE, que
                  # restaurar-graneros.sh necesita para cargarlo.
                  # El awk deja pasar todo y falla si la última línea no es la marca
                  # de cierre de mariadb-dump (volcado truncado que salió con 0).
                  if ! docker exec -i "$DB_CONTENEDOR" sh -c \
                         'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot --single-transaction --routines --databases "$MARIADB_DATABASE" --add-drop-database' \
                       | LC_ALL=C awk '{ print } NF { ultima = $0 } END { exit (ultima ~ /^-- Dump completed on/ ? 0 : 3) }' \
                       | gzip -6 \
                       | age -r "$CLAVE_AGE" -o "$PARCIAL"; then
                      echo "::error::Falló el respaldo cifrado previo a migrar (volcado, marca de cierre, gzip o age): no se despliega."
                      exit 1
                  fi
                  TAMANO="$(stat -c %s "$PARCIAL" 2>/dev/null || echo 0)"
                  if [ "$TAMANO" -lt 512 ]; then
                      echo "::error::El respaldo cifrado pesa ${TAMANO} bytes: el volcado salió vacío. No se despliega."
                      exit 1
                  fi
                  chmod 640 "$PARCIAL"
                  mv "$PARCIAL" "$DESTINO"
                  find "$PREVIO" -maxdepth 1 -type f -name 'dispositivos-graneros-*.sql.gz.age' -mtime +37 -delete
                  # Los .sql en claro de antes de este cambio siguen saliendo a los 37 días.
                  find respaldos -maxdepth 1 -type f -name 'dispositivos-graneros-*.sql' -mtime +37 -delete
              )
          else
              echo "::warning::No hay base previa corriendo (${DB_CONTENEDOR}); se omite el respaldo."
          fi
          # --- respaldo previo: fin ---
```

Reglas del bloque: ninguna redirección `>` a archivo (solo `>/dev/null`/`2>/dev/null`); el subshell `( … )` va como
comando suelto (no dentro de `if`, `||` ni `&&`) para que su fallo corte el paso; `PREVIO` se define fuera del subshell
porque lo usa el aviso de `volver_atras`. No usar `tee >(…)` para la marca de cierre (la sustitución de proceso dentro
de una tubería no deja `$!` que esperar); el `awk` no escribe nada en claro a disco.

Comentario de `desplegar.yml:473-477` (encima del bloque), reemplazar las cinco líneas

```text
          # El dump lleva los teléfonos inscritos y sus responsables en claro: se
          # crea en 600 (y la carpeta en 700) para que ningún otro usuario del
          # servidor lo lea, y se podan los de más de 37 días, el mismo plazo que
          # el resto de las islas municipales. El `umask` va dentro de un subshell
          # para no cambiar los permisos del resto del despliegue.
```

por

```text
          # El dump lleva los teléfonos inscritos y sus responsables: se cifra con
          # age antes de tocar disco, en 640 dentro de una carpeta 700, y se podan
          # los de más de 37 días, el mismo plazo que el resto de las islas
          # municipales. El `umask` va dentro de un subshell para no cambiar los
          # permisos del resto del despliegue.
```

Aviso de restauración en `.github/workflows/desplegar.yml`: reemplazar el texto

`Restaurar la base es MANUAL, con el respaldo de esta corrida (respaldos/)."`

por

`Restaurar la base es MANUAL, con el respaldo cifrado de esta corrida, desde el equipo (aquí no se descifra): copiar el .sql.gz.age más nuevo de ${PREVIO:-respaldos/previo-despliegue} con ssh graneros sudo -u $(id -un) cat <ruta> > <copia> y correr restaurar-graneros.sh $(id -un) --archivo <copia> --contenedor dispositivos-graneros-app-mariadb --motor mariadb --detener dispositivos-graneros-app-frankenphp,dispositivos-graneros-app-worker (plataforma-graneros/docs/RESPALDOS.md)."`

`tests/Unit/WorkflowDeDespliegueTest.php` (líneas 155-171), dos reemplazos exactos:

1. El título `'respalda la base por el nombre fijo del contenedor, en 600 y con poda'` pasa a
   `'respalda la base por el nombre fijo del contenedor, cifrada en 640 y con poda'`.
2. Las dos líneas

```php
        ->toContain('chmod 600')
        ->toMatch('/find respaldos\b[^\n]*-name \'dispositivos-graneros-\*\.sql\'[^\n]*-mtime \+37[^\n]*-delete/')
```

   pasan a

```php
        ->toContain('chmod 640')
        ->toContain('| age -r "$CLAVE_AGE" -o "$PARCIAL"')
        ->toMatch('/find "\$PREVIO"[^\n]*-name \'dispositivos-graneros-\*\.sql\.gz\.age\'[^\n]*-mtime \+37[^\n]*-delete/')
        ->toMatch('/find respaldos\b[^\n]*-name \'dispositivos-graneros-\*\.sql\'[^\n]*-mtime \+37[^\n]*-delete/')
```

El resto del test (`DB_CONTENEDOR=…`, `docker ps -q --filter …`, `docker exec -i "$DB_CONTENEDOR"`, `mariadb-dump`,
`umask 077`, `not->toContain('backup:run')`, `not->toContain('$COMPOSE ps')`) no se toca: el bloque nuevo lo cumple.

Documentación:

`README-despliegue.md:25` (paso 3 de la lista numerada): en esa línea, el texto
`en \`respaldos/\` con permisos 600 y poda a los 37 días.` se reemplaza por el bloque de abajo. La primera línea
sigue en la misma línea, después de «compose), »; **cada línea de continuación lleva 3 espacios de sangría**, como
`:24-27`; y «Si la migración sale mal, esto es lo que permite volver. …» sigue a continuación, sin cambios:

```markdown
cifrado con age (la clave pública del respaldo nocturno de plataforma-graneros) en
   `respaldos/previo-despliegue/dispositivos-graneros-AAAAMMDD-HHMMSS.sql.gz.age`, en 640
   dentro de una carpeta 700, con poda a los 37 días. Si el volcado, su marca de cierre,
   gzip o age fallan, o falta `age` en el runner, el despliegue se corta. Se restaura desde
   el equipo con `restaurar-graneros.sh` (`--contenedor dispositivos-graneros-app-mariadb
   --motor mariadb --detener dispositivos-graneros-app-frankenphp,dispositivos-graneros-app-worker`):
   en el VPS no se puede descifrar.
```

`CHANGELOG.md`: bajo `## Sin publicar` (línea 10), antes de la primera `###`, agregar:

```markdown
### Respaldo previo a migrar cifrado (2026-12-06)

- El volcado que el despliegue hace antes de migrar ya no queda en claro (Ley 21.719): va por
  `mariadb-dump | gzip | age -r <clave pública del nocturno>` a
  `respaldos/previo-despliegue/dispositivos-graneros-AAAAMMDD-HHMMSS.sql.gz.age` (640 dentro de una carpeta 700:
  solo la isla lo lee). Contraseña por `MYSQL_PWD`, marca de cierre comprobada y falla cerrada si falta `age`. Los `.sql` en claro de antes siguen saliendo con la poda de 37 días.
```

`.gitignore`: agregar al final una línea `/respaldos/`.

Formato: `./vendor/bin/pint tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php` antes del commit (no `pint --test`: la guía del repo pide no correrlo).

Verde: 16 passed, 0 skipped, 0 failed (el número de aserciones no es criterio):

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 './vendor/bin/pest --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php'
```

Commit: primero `git add -- tests/Unit/VolcadoPrevioCifradoTest.php` (es nuevo: `commit --only` no acepta rutas que
git no conoce), después `git -c core.fsmonitor=false commit --only -- .github/workflows/desplegar.yml README-despliegue.md CHANGELOG.md .gitignore tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php` con mensaje en español, p. ej. «Cifra con age el
respaldo previo a migrar: el volcado quedaba en claro en el VPS (Ley 21.719)».

## Verificación final

```bash
bash $S/verificar.sh volcado-previo-cifrado final './vendor/bin/pest --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/DespliegueVuelveAtrasTest.php tests/Unit/DespliegueRecreaSiCambianSecretosTest.php tests/Unit/DespliegueTrasElCiTest.php tests/Unit/AclDeRedisDelDespliegueTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowPublicarApkTest.php tests/Unit/WorkflowRunRamaRealTest.php'
bash $S/verificar.sh volcado-previo-cifrado final './vendor/bin/pint tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php && git diff --exit-code -- tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php'
bash $S/verificar.sh volcado-previo-cifrado final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/desplegar.yml'
bash $S/verificar.sh volcado-previo-cifrado final 'sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" .github/workflows/desplegar.yml | shellcheck -S warning -s bash -'
```

- Todo con el PHP del host (no en el contenedor de desarrollo: Alpine no trae bash y los tests de comportamiento se
  omitirían; `--fail-on-skipped` lo convierte en rojo).
- Solo tests Unit que leen el workflow: los Feature no arrancan con el `vendor/` copiado a este worktree (desfasado del
  `composer.lock`), y corren en GitHub con `ci-github.sh` sobre el commit publicado.
- `actionlint` va con `-shellcheck=`: con shellcheck integrado se cuelga en el Xeon; el shellcheck del bloque va aparte.
  El `-ignore` cubre solo las etiquetas propias de runner, que ya fallan igual en `develop`.

## Pendiente para el coordinador / César (no lo hace el constructor)

1. **PATH del runner (verificado 2026-12-06, solo lectura, `ps` y `/proc/<pid>/environ` en el VPS):** el runner de `app-dispositivos` corre como ese usuario (`ps`:
   `/srv/app-dispositivos/runner/bin/Runner.Listener run`, hijo de `run-helper.sh`; no es unidad systemd del sistema).
   PATH del Listener `/usr/local/bin:/usr/bin:/bin`; `.path` de los jobs empieza por `/usr/local/bin:/usr/bin:…`.
   `RUTA_DESPLIEGUE` es `/srv/app-dispositivos/repo` (su `respaldos/` ya está en 700, distinta del `~/respaldos` 750
   del nocturno).
   `age` está en `/usr/local/bin/age` (root, 755) y `gzip` en `/usr/bin/gzip`. Si se reinstala el runner, volver a
   mirar `<runner>/.path`: sin `/usr/local/bin`, todo despliegue con base corriendo se corta («Falta age»).
2. Inventariar en el VPS, sin abrirlos, los `.sql` en claro que quedan: `ls -l <RUTA_DESPLIEGUE>/respaldos/dispositivos-graneros-*.sql`
   (nombres, tamaños, permisos). Decidir si se borran ya o se dejan a la poda de 37 días.
3. `plataforma-graneros/deploy/respaldos/islas.conf` de `main` no tiene `app-accesos` ni `app-dispositivos` (develop
  sí). El aviso pasa los flags explícitos, así que restaurar no depende de eso.

## Fuera de alcance

- Borrar o cifrar los volcados `.sql` en claro que ya existen en el VPS: espera el OK de César.
- Restauración automática en `volver_atras`: no existe hoy y no se agrega.
- Subir el volcado a R2 o cambiar el nombre al formato del nocturno. Ojo: el `.sql.gz.age` de `previo-despliegue`
  queda **solo en el disco del VPS** (el notebook copia `/*/respaldos/*.age` del primer nivel, `respaldo-pull.sh:55-61`,
  y R2 solo sube el nocturno), igual que los `.sql` de hoy: no darlo por respaldado fuera del servidor.
- Push, PR y merge: los hace el coordinador.

## Objeciones atendidas (critica-plan.md, ronda 1)

1. La restauración falla con este volcado e `islas.conf` no tiene la isla → `--databases … --add-drop-database`, y el
   aviso da el comando completo con `--contenedor/--motor mariadb/--detener`. Matiz verificado: `islas.conf` de
   develop sí tiene `app-dispositivos` (`:15`); el de main no. Con los flags explícitos da igual.
2. Contraseña por `-p` → `MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot`; el test prohíbe `-p"$MARIADB_ROOT_PASSWORD"`
   y comprueba en la bitácora del doble que llegó `MYSQL_PWD` y no `-pfalsa`.
3. 600 → 640: **descartada** (ver «Objeciones descartadas»).
4. `.parcial` huérfano y trampa solo `EXIT` → `trap 'exit 143' INT TERM` (para que corra la de `EXIT`) y poda de
   `dispositivos-graneros-*.parcial` de más de 60 minutos antes de volcar; test de retención con un `.parcial` viejo.
5. Marca de cierre → `awk` en la tubería; casos `cortado` y `falla` (volcado completo con código 2).
6. Pint → `./vendor/bin/pint` sobre los PHP tocados antes del commit y `pint --test` en la verificación final.
7. El test del aviso solo pedía `.sql.gz.age` → ahora exige `restaurar-graneros.sh $(id -un) --archivo`,
   `--contenedor dispositivos-graneros-app-mariadb`, `--motor mariadb`, `--detener <lista exacta>` y la referencia a
   `plataforma-graneros/docs/RESPALDOS.md`.

## Objeciones atendidas (critica-plan.md, ronda 2)

1. Comentario viejo «en claro … se crea en 600» sobre el bloque → se reemplaza (texto exacto en la tarea) y el test
   (a) exige `not->toContain('se crea en 600')` en el workflow.
2. **[nueva]** Conteo de aserciones no comprobable → el criterio es «16 passed, 0 skipped, 0 failed».
3. **[nueva]** Reemplazo en el README rompe la lista → se indica la línea (`:25`), que sigue tras «compose), » y la
   sangría de 3 espacios de cada continuación.
4. **[nueva]** `pint --test` contra la guía → `pint <archivos> && git diff --exit-code -- <archivos>`.
5. **[nueva]** `symlink` con ruta vacía → `throw new RuntimeException("falta $herramienta en el PATH del host")`.
- Además, común a los 4: **[nueva]** Piso de 512 bytes sin test → modo `minimo` del doble (solo la marca de cierre: pasa el `awk`, sale de
  gzip y age con ~100 bytes) y caso «el volcado cifrado pesa menos de 512 bytes» que exige «El respaldo cifrado pesa».
  Probado: borrando el `if [ "$TAMANO" -lt 512 ]` ese caso pasa a rojo.

## Objeciones descartadas

- **640 y no 600** (seguridad r1/r2, dispositivos r1). Se mantiene 640 porque es lo que fija el encargo del
  coordinador y es el modo de los `.age` del nocturno. No se justifica con el notebook: con la carpeta en 700 nadie
  más que la isla entra, y el notebook no copia `previo-despliegue` (`respaldo-pull.sh:55-61` trae solo el primer
  nivel de `respaldos/`). En la práctica equivale a 600; el `.parcial` nace 600 (`umask 077`) y solo se abre a 640 ya
  completo y verificado. Si el coordinador prefiere 600, es cambiar `chmod 640` y las aserciones `'640'`.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan, la crítica ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.

PLAN_LISTO
