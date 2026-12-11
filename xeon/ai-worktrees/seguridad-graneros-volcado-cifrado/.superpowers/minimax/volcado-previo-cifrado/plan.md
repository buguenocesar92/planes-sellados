# Plan: el respaldo previo a migrar de seguridad-graneros se escribe cifrado con age

## Datos de cliente: no

Rama `feature/claude-volcado-previo-cifrado-20261206`, creada desde `origin/develop` (3f1cd335), en el worktree
`/home/cesar/ai-worktrees/seguridad-graneros-volcado-cifrado`. Slug: `volcado-previo-cifrado`.
Zona sensible (`.github/workflows/`): la aprobación del revisor queda provisional hasta `confirmar`.
Revisión r5: incorpora las críticas de las rondas 1, 2 y 3 de `critica-plan.md` y la ronda 4 de `critica-otra-casa.md` (ver «Objeciones atendidas», «Objeciones descartadas» y «Respuesta a la crítica ronda 3/4»). El
diseño es el mismo en plataforma-graneros, control-acceso-graneros, dispositivos-graneros y seguridad-graneros.

## Objetivo

El paso «Desplegar y verificar» de `.github/workflows/imagen.yml` vuelca la base antes de migrar a `respaldos/seguridad-graneros-AAAAMMDD-HHMMSS.sql`
**en claro** (datos personales, Ley 21.719). Tiene que quedar cifrado con el criterio del respaldo nocturno
(`plataforma-graneros/deploy/respaldos/lib-respaldo.sh`, `volcar_y_cifrar`):

- carpeta propia `respaldos/previo-despliegue/` (relativa al checkout, `RUTA_DESPLIEGUE`);
- la contraseña se resuelve como el nocturno (`lib-respaldo.sh:126-128`: `MARIADB_ROOT_PASSWORD_FILE` si existe, si no
  `MARIADB_ROOT_PASSWORD`) y viaja por `MYSQL_PWD` exportada; `mariadb-dump -uroot --single-transaction --routines
  --events --databases "$MARIADB_DATABASE" --add-drop-database` (nunca `-p`; `--events` como el nocturno, `:130`; el
  volcado trae su `CREATE DATABASE`/`USE`, que `restaurar-graneros.sh` necesita para cargarlo);
- `| awk` que deja pasar todo y falla si la última línea no es `-- Dump completed on` `| gzip -6 |
  age -r "$CLAVE_AGE" -o "$PARCIAL"`, con `set -euo pipefail` dentro del bloque;
- `CLAVE_AGE` = clave **pública** literal de `plataforma-graneros/deploy/respaldos/lib-respaldo.sh:7`
  (`age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn`), con un comentario que diga de dónde sale;
- antes de volcar, `command -v age` con `::error::Falta age …` y el PATH (falla cerrado y dice la causa);
- se escribe a `<destino>.sql.gz.age.parcial` con `age -o` (**nunca** con `>`) y solo si todo salió bien se renombra a
  `respaldos/previo-despliegue/seguridad-graneros-AAAAMMDD-HHMMSS.sql.gz.age`;
- si el volcado sale con error, sin marca de cierre o vacío, si gzip o age fallan, o si el `.parcial` pesa menos de
  512 bytes (`tam_minimo` de `lib-respaldo.sh` para MariaDB), el despliegue se corta con `::error::` y no queda ningún
  archivo (`trap … EXIT` borra el `.parcial`; `INT`/`TERM` salen por `exit 143` para que corra). Los `.parcial`
  huérfanos de más de 60 minutos se podan antes de volcar. No se descifra en el VPS;
- `umask 077` en el subshell, archivo final `640`, `respaldos/` y la carpeta propia `700` (también cuando esta vez no
  hay base que respaldar);
- retención de 37 días sobre `previo-despliegue/seguridad-graneros-*.sql.gz.age`. Se **conserva** la poda de los `.sql` heredados a 37 días (`find respaldos -maxdepth 1 … 'seguridad-graneros-*.sql' -mtime +37 -delete`): ya existía y quitarla dejaría los volcados en claro para siempre.
- el aviso de `volver_atras` da el comando completo de restauración (`restaurar-graneros.sh $(id -un) --archivo …
  --contenedor … --motor mariadb --detener …`), y la documentación del repo deja de describir el volcado en claro.

## Diagnóstico (archivo:línea)

- `.github/workflows/imagen.yml:784-814`: bloque de respaldo. `:798` `DB_CONTENEDOR="seguridad-graneros-app-mariadb"`;
  `:805` `DUMP=…sql`; `:806-808` `docker exec -i … 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" …' > "$DUMP"`
  (**en claro**, contraseña en `-p`); `:809` `chmod 600`; `:810` poda `seguridad-graneros-*.sql` a 37 días.
- `:709`: aviso «restaurar la base es un paso MANUAL con el respaldo de esta corrida.»; `:782` `trap volver_atras EXIT`
  (antes del respaldo: el aviso usa `${PREVIO:-respaldos/previo-despliegue}`); `:817`
  `APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE pull app worker reverb`; `:842` `migrate:status`; `:976` `migrate`.
- Restauración: `plataforma-graneros/deploy/respaldos/restaurar-graneros.sh:232-234` carga con `mariadb -uroot` sin
  elegir base: hace falta `--databases … --add-drop-database`. `islas.conf:10` tiene `app-seguridad` (contenedor y
  detener coinciden con los del aviso), pero el aviso los pasa explícitos igual, como en los otros repos.
- `docs/RESPALDOS.md:214-215`: «(`respaldos/seguridad-graneros-<fecha>.sql`): son otro respaldo, en claro en el host».
  `docs/DESPLIEGUE.md:262-276`: párrafo «Respaldo del despliegue … lleva los datos de los vecinos en claro …» con la
  limpieza manual de los `.sql`.
- `tests/Unit/WorkflowDeDespliegueTest.php:64-81` extrae el bloque con
  `/if \[ -n "\$\(docker ps -q.*?\n\s*fi\n/s` y exige `chmod 600`: se actualiza.
- `tests/Feature/DespliegueVuelveAtrasTest.php`: doble de `docker` en `:103-133` (`$baseQueResponde` `:103`, uso
  `:130`), chmod de dobles `:164`, caso `'respaldo' => fallaSi 'mariadb-dump', baseCorriendo true` en `:374`. Hoy el
  caso `respaldo` con el bloque nuevo pasaría por falta de `age` en el CI, no por el fallo del volcado; y ningún caso
  prueba el camino sano con base corriendo. El dataset `:359-375` solo exige código ≠ 0, «sigue sirviendo» y la marca
  vieja: no distingue si el corte vino del volcado o de la falta de `age`. Todos sus `->skip` son por
  `sinBashParaElDespliegue()` (`:27-30`): sin `--fail-on-skipped`, un entorno sin bash da «0 fallidos» sin probar nada.
- Hoy el contenedor recibe `MARIADB_ROOT_PASSWORD` (`docker-compose.yml:219`, `docker-compose.prod.yml:272`), no
  `_FILE`; se resuelve igual que el nocturno para que el respaldo previo no se caiga si algún día pasa a `_FILE`.
- `CHANGELOG.md:6` `## [Sin publicar]`, con `### Seguridad` en `:118`; `tests/Unit/ChangelogTest.php` exige que
  `[Sin publicar]` siga arriba. `.gitignore:114` ya tiene `/respaldos/`.
- `imagen.yml:793-797`: comentario «El dump lleva los datos de los vecinos en claro: se crea en 600 (y la carpeta en
  700)…» justo encima del bloque; se reemplaza (y un test exige que la frase no quede).
- Referencia (plataforma-graneros, origin/develop): `deploy/respaldos/lib-respaldo.sh:7` (clave pública), `:43-61`
  (marca de cierre), `:69-74` (`tam_minimo` 512), `:118-130` (`MYSQL_PWD`), `:241-270` (`volcar_y_cifrar`);
  `:126-130` (contraseña desde `MARIADB_ROOT_PASSWORD_FILE` o `MARIADB_ROOT_PASSWORD`, `--events`);
  `restaurar-graneros.sh:70-76,86-94` (`--archivo/--contenedor/--motor/--detener`), `:146-148` (exige la marca de
  cierre; `:144` es el descifrado), `:232-234` (carga sin elegir base); `deploy/respaldos/notebook/preparar-origen-en-vps.sh:16,86` (los `.age` son 640).
- **Camino de restauración en el workflow: no existe.** `volver_atras` vuelve imagen y checkout; la base se restaura a
  mano desde el equipo (la clave privada no está en el VPS). Este plan no lo automatiza (ver «Fuera de alcance»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una tubería de shell dentro de un paso de workflow (volcado →
  marca de cierre → compresión → cifrado → renombre atómico). No hay tipos ni variantes que intercambiar.

## Tarea 1: el respaldo previo se cifra con age

Archivos que se tocan: `.github/workflows/imagen.yml`, `docs/RESPALDOS.md`, `docs/DESPLIEGUE.md`, `CHANGELOG.md`, `.gitignore` (solo el comentario de `:111-113`), `tests/Unit/VolcadoPrevioCifradoTest.php`, `tests/Unit/WorkflowDeDespliegueTest.php`, `tests/Feature/DespliegueVuelveAtrasTest.php`. Nada más.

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
const VOLCADO_CIFRADO_WORKFLOW = '.github/workflows/imagen.yml';

const VOLCADO_CIFRADO_SERVICIO = 'seguridad-graneros';

const VOLCADO_CIFRADO_CONTENEDOR = 'seguridad-graneros-app-mariadb';

// La primera línea del paso que tiene que ir DESPUÉS del respaldo.
const VOLCADO_CIFRADO_DESPUES = '$COMPOSE pull app worker reverb';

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
    expect($flujo)->not->toContain('lleva los datos de los vecinos en claro');

    // Dentro del bloque no hay NINGUNA redirección de salida a archivo (salvo
    // /dev/null): el cifrado escribe con «age -o», nunca con «>».
    $redirecciones = array_filter(
        explode("\n", volcadoCifradoBloqueSinComentarios()),
        // Primero se quitan las redirecciones a /dev/null (>, 2>, &>, >>); lo que quede con
        // «>» seguido de algo que no sea «&» (1>, 2>, &>, >>, <> incluidos) es una fuga.
        fn (string $l): bool => preg_match(
            '/(?<!-)>\s*[^&\s]/',
            (string) preg_replace('/(?:[0-9]|&)?>>?\s*\/dev\/null/', '', $l),
        ) === 1,
    );
    expect(array_values($redirecciones))->toBe([]);
});

it('(b) la tubería usa pipefail, la marca de cierre, gzip y age -r con la clave del nocturno; sin -p', function (): void {
    $bloque = volcadoCifradoBloqueSinComentarios();

    expect($bloque)->toMatch('/set -[a-z]*o pipefail/')
        // La contraseña se resuelve como el nocturno (lib-respaldo.sh) y viaja por MYSQL_PWD.
        ->and($bloque)->toContain('if [ -n "${MARIADB_ROOT_PASSWORD_FILE:-}" ]; then MYSQL_PWD="$(cat "$MARIADB_ROOT_PASSWORD_FILE")"; else MYSQL_PWD="${MARIADB_ROOT_PASSWORD:-}"; fi; export MYSQL_PWD; mariadb-dump -uroot')
        ->and($bloque)->not->toContain('-p"$MARIADB_ROOT_PASSWORD"')
        ->and($bloque)->toContain('--routines --events --databases "$MARIADB_DATABASE"')
        // Las trampas: EXIT borra el .parcial; INT/TERM salen por exit 143 para que EXIT corra.
        ->and($bloque)->toContain('trap \'rm -f "$PARCIAL"\' EXIT')
        ->and($bloque)->toContain("trap 'exit 143' INT TERM")
        ->and($bloque)->toMatch('/^\s*umask 077\s*$/m')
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
            ->and($r['bitacora'])->toMatch('/^mariadb-dump -uroot --single-transaction --routines --events --databases muni --add-drop-database MYSQL_PWD=falsa$/m')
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
            ->and($linea)->toContain('--detener seguridad-graneros-app-frankenphp,seguridad-graneros-app-worker,seguridad-graneros-app-worker-lento,seguridad-graneros-app-reverb')
            ->and($linea)->toContain('plataforma-graneros/docs/RESPALDOS.md');
    }
});

it('la carpeta respaldos/ del checkout nunca se versiona', function (): void {
    $lineas = array_map('trim', file(dirname(__DIR__, 2).'/.gitignore') ?: []);

    expect(array_values(array_intersect(['/respaldos/', 'respaldos/', '/respaldos'], $lineas)))->not->toBeEmpty()
        ->and(implode("\n", $lineas))->not->toContain('volcados EN CLARO')
        ->and(implode("\n", $lineas))->toContain('cifrados con age');
});

it('la documentación y el CHANGELOG describen el respaldo cifrado', function (): void {
    $raiz = dirname(__DIR__, 2);
    $respaldos = (string) file_get_contents("$raiz/docs/RESPALDOS.md");
    $despliegue = (string) file_get_contents("$raiz/docs/DESPLIEGUE.md");
    expect($respaldos)->toContain('.sql.gz.age')
        ->and($respaldos)->not->toContain('en claro en el host')
        ->and($despliegue)->toContain('respaldos/previo-despliegue/seguridad-graneros-<fecha>.sql.gz.age')
        ->and($despliegue)->not->toContain('lleva los datos de los vecinos en claro')
        ->and((string) file_get_contents("$raiz/CHANGELOG.md"))->toContain('.sql.gz.age');
});
```

Rojo antes de tocar el workflow, la documentación y `.gitignore` (16 fallos: el test de `.gitignore` cae por «volcados EN CLARO»):

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 --rojo './vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php'
```

### Implementación exigida

En `.github/workflows/imagen.yml` reemplazar el bloque de respaldo — desde la línea `DB_CONTENEDOR="…-app-mariadb"` hasta el `fi` que cierra el `else … se omite el respaldo`, inclusive — por exactamente este bloque (sangría de 10
espacios, como el resto del `run:`). Las dos marcas aparecen una sola vez en el archivo:

```bash
          # --- respaldo previo: inicio ---
          # Clave PÚBLICA de age (cifra, no descifra): la misma CLAVE_AGE de
          # plataforma-graneros/deploy/respaldos/lib-respaldo.sh. La privada NO
          # está en el VPS: el respaldo no se puede abrir acá, y así debe ser.
          CLAVE_AGE="age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn"
          DB_CONTENEDOR="seguridad-graneros-app-mariadb"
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
                  find "$PREVIO" -maxdepth 1 -type f -name 'seguridad-graneros-*.parcial' -mmin +60 -delete
                  DESTINO="${PREVIO}/seguridad-graneros-$(date +%Y%m%d-%H%M%S).sql.gz.age"
                  PARCIAL="${DESTINO}.parcial"
                  trap 'rm -f "$PARCIAL"' EXIT
                  trap 'exit 143' INT TERM
                  # La contraseña por MYSQL_PWD (con -p se ve en ps), resuelta como el
                  # nocturno: MARIADB_ROOT_PASSWORD_FILE si existe. --databases y
                  # --add-drop-database: el volcado trae su CREATE DATABASE/USE, que
                  # restaurar-graneros.sh necesita para cargarlo.
                  # El awk deja pasar todo y falla si la última línea no es la marca
                  # de cierre de mariadb-dump (volcado truncado que salió con 0).
                  if ! docker exec -i "$DB_CONTENEDOR" sh -c \
                         'if [ -n "${MARIADB_ROOT_PASSWORD_FILE:-}" ]; then MYSQL_PWD="$(cat "$MARIADB_ROOT_PASSWORD_FILE")"; else MYSQL_PWD="${MARIADB_ROOT_PASSWORD:-}"; fi; export MYSQL_PWD; mariadb-dump -uroot --single-transaction --routines --events --databases "$MARIADB_DATABASE" --add-drop-database' \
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
                  find "$PREVIO" -maxdepth 1 -type f -name 'seguridad-graneros-*.sql.gz.age' -mtime +37 -delete
                  # Los .sql en claro de antes de este cambio siguen saliendo a los 37 días.
                  find respaldos -maxdepth 1 -type f -name 'seguridad-graneros-*.sql' -mtime +37 -delete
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

Comentario de `imagen.yml:793-797` (encima del bloque), reemplazar las cinco líneas

```text
          # El dump lleva los datos de los vecinos en claro: se crea en 600 (y la
          # carpeta en 700) para que ningún otro usuario del servidor lo lea, y se
          # podan los de más de 37 días, el plazo decidido para los respaldos
          # (docs/privacidad/decisiones-del-municipio.md). El `umask` va dentro
          # de un subshell para no cambiar los permisos del resto del despliegue.
```

por

```text
          # El dump lleva los datos de los vecinos: se cifra con age antes de
          # tocar disco, en 640 dentro de una carpeta 700, y se podan los de más
          # de 37 días, el plazo decidido para los respaldos
          # (docs/privacidad/decisiones-del-municipio.md). El `umask` va dentro
          # de un subshell para no cambiar los permisos del resto del despliegue.
```

Aviso de restauración en `.github/workflows/imagen.yml`: reemplazar el texto

`restaurar la base es un paso MANUAL con el respaldo de esta corrida."`

por

`restaurar la base es un paso MANUAL con el respaldo cifrado de esta corrida, desde el equipo (aquí no se descifra): copiar el .sql.gz.age más nuevo de ${PREVIO:-respaldos/previo-despliegue} con ssh graneros sudo -u $(id -un) cat <ruta> > <copia> y correr restaurar-graneros.sh $(id -un) --archivo <copia> --contenedor seguridad-graneros-app-mariadb --motor mariadb --detener seguridad-graneros-app-frankenphp,seguridad-graneros-app-worker,seguridad-graneros-app-worker-lento,seguridad-graneros-app-reverb (plataforma-graneros/docs/RESPALDOS.md)."`

`tests/Unit/WorkflowDeDespliegueTest.php` (líneas 64-81), tres reemplazos exactos:

1. `it('deja el respaldo de la base en 600 y lo poda a los 37 días'` pasa a
   `it('deja el respaldo de la base cifrado, en 640, y lo poda a los 37 días'`.
2. `    preg_match('/if \[ -n "\$\(docker ps -q.*?\n\s*fi\n/s', $script, $respaldo);` pasa a
   `    preg_match('/# --- respaldo previo: inicio ---.*?# --- respaldo previo: fin ---/s', $script, $respaldo);`
3. Las aserciones

```php
        ->toContain('mariadb-dump')
        ->toContain('umask 077')
        ->toContain('chmod 600')
        ->toMatch('/find respaldos\b[^\n]*-name \'seguridad-graneros-\*\.sql\'[^\n]*-mtime \+37[^\n]*-delete/');
```

   pasan a

```php
        ->toContain('docker ps -q')
        ->toContain('mariadb-dump')
        ->toContain('| age -r "$CLAVE_AGE" -o "$PARCIAL"')
        ->toContain('umask 077')
        ->toContain('chmod 640')
        ->not->toContain('chmod 600')
        ->toMatch('/find "\$PREVIO"[^\n]*-name \'seguridad-graneros-\*\.sql\.gz\.age\'[^\n]*-mtime \+37[^\n]*-delete/')
        ->toMatch('/find respaldos\b[^\n]*-name \'seguridad-graneros-\*\.sql\'[^\n]*-mtime \+37[^\n]*-delete/');
```

`tests/Feature/DespliegueVuelveAtrasTest.php`, cuatro cambios exactos:

(A) Justo después de la línea 103 (`    $baseQueResponde = $baseCorriendo ? '*"ps -q"*) echo contenedor ;;' : '';`) agregar:

```php
    // El volcado de la base trae su marca de cierre, como el mariadb-dump de verdad.
    $volcadoQueResponde = $baseCorriendo ? '*"mariadb-dump"*) printf -- "-- MariaDB dump\n"; head -c 6000 /dev/urandom | base64; echo "-- Dump completed on 2026-12-06" ;;' : '';
```

(B) En el `case "\$*" in` del doble de `docker` (línea 130), agregar `  $volcadoQueResponde` en la línea
inmediatamente anterior a `  $baseQueResponde` (en un `case` gana el primer patrón que calza: así la llamada
`docker exec -i … mariadb-dump …` recibe un volcado con marca de cierre).

(C) Antes del `foreach` de la línea 164, agregar el doble de `age`, y sumarlo al `foreach`:

```php
    // age: «cifra» copiando lo que recibe a -o. En el CI de GitHub no está
    // instalado: sin este doble, el caso «respaldo» pasaría por falta de age.
    file_put_contents("$bin/age", "#!/bin/bash\necho \"age \$*\" >> '$bitacora'\no=''\nwhile [ \$# -gt 0 ]; do case \"\$1\" in -o) o=\"\$2\"; shift 2 ;; *) shift ;; esac; done\ncat > \"\$o\"\n");
    foreach (['docker', 'git', 'sleep', 'curl', 'age'] as $falso) {
```

(D) Después del dataset que termina con `'respaldo' => [['fallaSi' => 'mariadb-dump', 'baseCorriendo' => true]],`
y su `]);` (línea 374-375), y antes de `it('si falla la construcción rehace transcriptor y vision, …`, agregar:

```php
it('con la base corriendo respalda cifrado y sigue desplegando', function () {
    $r = desplegarConDoblesDeDocker(baseCorriendo: true);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toContain('exec -i seguridad-graneros-app-mariadb')
        ->and($r['bitacora'])->toMatch('/^age -r age1\S+ -o \S+\.sql\.gz\.age\.parcial$/m')
        // El respaldo va antes de bajar la imagen nueva.
        ->and(strpos($r['bitacora'], 'age -r'))->toBeLessThan(strpos($r['bitacora'], 'pull app worker reverb'));
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('si falla el volcado corta por el volcado, no por falta de age, antes de bajar la imagen', function () {
    $r = desplegarConDoblesDeDocker(fallaSi: 'mariadb-dump', baseCorriendo: true, redisVivo: 'vigente');

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('Falló el respaldo cifrado previo a migrar')
        ->and($r['salida'])->not->toContain('Falta age')
        ->and($r['bitacora'])->toMatch('/^age -r age1\S+ -o /m')
        ->and($r['bitacora'])->not->toContain('pull app');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

Con (A)-(C) el caso `'respaldo'` vuelve a probar lo que dice: el doble de `docker` hace fallar el `exec` del volcado
(`fallaSi 'mariadb-dump'`), `age` existe, y el corte viene del volcado, no de la falta de `age`. El segundo test de (D)
lo comprueba explícitamente (mensaje del volcado, sin «Falta age», `age` sí llamado y sin `pull app`): si el doble de
`age` faltara, ese test pasa a rojo.

Documentación:

`docs/RESPALDOS.md:214-215`: reemplazar

```markdown
- El simulacro no restaura los volcados del despliegue (`respaldos/seguridad-graneros-<fecha>.sql`):
  son otro respaldo, en claro en el host. Se puede sumar después como segunda fuente.
```

por

```markdown
- El simulacro no restaura los volcados del despliegue
  (`respaldos/previo-despliegue/seguridad-graneros-<fecha>.sql.gz.age`): son otro respaldo, cifrado con la
  misma clave pública que el nocturno, que se restaura desde el equipo con `restaurar-graneros.sh`. Se puede
  sumar después como segunda fuente. Los `.sql` en claro de antes del cifrado siguen hasta la poda de 37 días.
```

`docs/DESPLIEGUE.md:262-276`: reemplazar el párrafo «**Respaldo del despliegue.** …» y su bloque `bash` por

````markdown
**Respaldo del despliegue.** El `mariadb-dump` que `desplegar` hace antes de
tocar nada va cifrado con age (la clave pública del respaldo nocturno de
plataforma-graneros) a `respaldos/previo-despliegue/seguridad-graneros-<fecha>.sql.gz.age`,
en `RUTA_DESPLIEGUE`: `640` dentro de una carpeta `700`, y en cada despliegue se
borran los de **más de 37 días**, el plazo decidido para los respaldos
(`docs/privacidad/decisiones-del-municipio.md`). Si el volcado, su marca de
cierre, gzip o age fallan, o falta `age` en el runner, el despliegue se corta. En
el VPS no se puede descifrar: se copia al equipo con
`ssh graneros sudo -u app-seguridad cat <ruta> > copia.sql.gz.age` (la carpeta es 700
de la isla, `scp` no la lee) y se restaura con
`restaurar-graneros.sh app-seguridad --archivo <copia> --contenedor seguridad-graneros-app-mariadb --motor mariadb --detener seguridad-graneros-app-frankenphp,seguridad-graneros-app-worker,seguridad-graneros-app-worker-lento,seguridad-graneros-app-reverb`
(plataforma-graneros/docs/RESPALDOS.md). Los `.sql` en claro de antes del
cifrado siguen en `respaldos/` y la poda de 37 días los alcanza; borrarlos antes
lo decide César. Para verlos sin abrirlos, como el usuario de la isla:

```bash
ls -l /srv/app-seguridad/repo/respaldos/seguridad-graneros-*.sql
```
````

`CHANGELOG.md`: dentro de `## [Sin publicar]`, como primer punto de `### Seguridad` (línea 118), agregar:

```markdown
- **El respaldo previo a migrar se escribe cifrado con age.** El volcado que `desplegar` hace antes de tocar nada
  quedaba en claro en el VPS (Ley 21.719). Ahora va por `mariadb-dump | gzip | age -r <clave pública del nocturno>`
  a `respaldos/previo-despliegue/seguridad-graneros-<fecha>.sql.gz.age`, en 640 dentro de una carpeta 700
  (solo la isla lo lee), con la contraseña por `MYSQL_PWD`, la marca de cierre comprobada y falla cerrada si falta `age`.
```

`.gitignore`: la regla `/respaldos/` (`:114`) no se toca. Solo se reemplaza el comentario de `:111-113` (hoy dice
«Son volcados EN CLARO…», falso tras este cambio) por estas tres líneas exactas:

```
# Respaldos de la base que deja el despliegue antes de reemplazar la imagen,
# cifrados con age (los .sql en claro heredados siguen ahí hasta su poda de 37 días).
# Datos de denuncias y patrullaje (Ley 21.719): viven en el servidor y no salen de ahí.
```

Formato: `./vendor/bin/pint tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php` antes del commit (no `pint --test`: la guía del repo pide no correrlo).

Verde: 16 passed, 0 skipped, 0 failed (el número de aserciones no es criterio):

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 './vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php'
```

`tests/Feature/DespliegueVuelveAtrasTest.php` es Feature y arranca la aplicación: con el `vendor/` copiado a este
worktree no arranca (`Class "Muni\Mfa\Support\VariableDeEntorno" not found`, `config/muni-mfa.php:25`), ni antes ni
después del cambio. Su lógica es bash puro, así que se corre localmente como copia temporal en `tests/Unit` con
`base_path()` reemplazado por la ruta del worktree (la copia se borra en el mismo comando y **no** se commitea).
Criterio: 0 failed y 0 skipped (`--fail-on-skipped`: sin bash todo se omitiría y daría un verde falso); los `!`
(warnings de `@file_get_contents` sobre archivos que el caso no crea) ya están en `develop` y no cuentan:

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 'sed "s#base_path(\([^)]*\))#'"'"'$PWD/'"'"'.\1#g" tests/Feature/DespliegueVuelveAtrasTest.php > tests/Unit/DvatLocalTmpTest.php; ./vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/DvatLocalTmpTest.php; c=$?; rm -f tests/Unit/DvatLocalTmpTest.php; exit $c'
```

El Feature real corre en GitHub (`ci-github.sh`) sobre el commit publicado.

Commit: primero `git add -- tests/Unit/VolcadoPrevioCifradoTest.php` (es nuevo: `commit --only` no acepta rutas que
git no conoce), después `git -c core.fsmonitor=false commit --only -- .github/workflows/imagen.yml docs/RESPALDOS.md docs/DESPLIEGUE.md CHANGELOG.md .gitignore tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php` con mensaje en español, p. ej. «Cifra con age el
respaldo previo a migrar: el volcado quedaba en claro en el VPS (Ley 21.719)».

## Verificación final

```bash
bash $S/verificar.sh volcado-previo-cifrado final './vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenBaseMunicipalTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/WorkflowSincronizarApkTest.php tests/Unit/ChangelogTest.php'
bash $S/verificar.sh volcado-previo-cifrado final './vendor/bin/pint tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php && git diff --exit-code -- tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php'
bash $S/verificar.sh volcado-previo-cifrado final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/imagen.yml'
bash $S/verificar.sh volcado-previo-cifrado final 'sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" .github/workflows/imagen.yml | shellcheck -S warning -s bash -'
bash $S/verificar.sh volcado-previo-cifrado final 'sed "s#base_path(\([^)]*\))#'"'"'$PWD/'"'"'.\1#g" tests/Feature/DespliegueVuelveAtrasTest.php > tests/Unit/DvatLocalTmpTest.php; ./vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/DvatLocalTmpTest.php; c=$?; rm -f tests/Unit/DvatLocalTmpTest.php; exit $c'
bash $S/verificar.sh volcado-previo-cifrado final 'red-team-fuzzer .'
bash $S/verificar.sh volcado-previo-cifrado final 'universal-pattern-detector --with-semgrep .'
```

- `DespliegueVuelveAtrasTest` cambia en esta tarea: su corrida local (copia temporal en `tests/Unit`, borrada en el
  mismo comando) se repite aquí con `--fail-on-skipped`; criterio 0 failed, 0 skipped.
- `red-team-fuzzer` y `universal-pattern-detector`: salida 1 = hallazgo alto, se corrige (no se ignora ni se rodea).
  Son escáneres estáticos: no prueban ausencia de vulnerabilidades.

- Todo con el PHP del host (no en el contenedor de desarrollo: Alpine no trae bash y los tests de comportamiento se
  omitirían; `--fail-on-skipped` lo convierte en rojo).
- Solo tests Unit que leen el workflow: los Feature no arrancan con el `vendor/` copiado a este worktree (desfasado del
  `composer.lock`), y corren en GitHub con `ci-github.sh` sobre el commit publicado.
- `actionlint` va con `-shellcheck=`: con shellcheck integrado se cuelga en el Xeon; el shellcheck del bloque va aparte.
  El `-ignore` cubre solo las etiquetas propias de runner, que ya fallan igual en `develop`.

## Pendiente para el coordinador / César (no lo hace el constructor)

1. **PATH del runner (verificado 2026-12-06, solo lectura, `ps` y `/proc/<pid>/environ` en el VPS):** el runner de `app-seguridad` corre como ese usuario (`ps`:
   `/srv/app-seguridad/runner/bin/Runner.Listener run`, hijo de `run-helper.sh`; no es unidad systemd del sistema).
   PATH del Listener `/usr/local/bin:/usr/bin:/bin`; `.path` de los jobs empieza por `/usr/local/bin:/usr/bin:…`.
   `RUTA_DESPLIEGUE` es `/srv/app-seguridad/repo` (su `respaldos/` ya está en 700, distinta del `~/respaldos` 750 del
   nocturno). Inventario de metadatos: 38 `seguridad-graneros-<fecha>.sql` y **1 `pre-release-<fecha>.sql`** en
   `repo/respaldos`; este último no lo alcanza ninguna poda (no calza con `seguridad-graneros-*.sql`): entra en la
   decisión de César del punto 2.
   `age` está en `/usr/local/bin/age` (root, 755) y `gzip` en `/usr/bin/gzip`. Si se reinstala el runner, volver a
   mirar `<runner>/.path`: sin `/usr/local/bin`, todo despliegue con base corriendo se corta («Falta age»).
2. Inventariar en el VPS, sin abrirlos, los `.sql` en claro que quedan: `ls -l <RUTA_DESPLIEGUE>/respaldos/seguridad-graneros-*.sql`
   (nombres, tamaños, permisos). Decidir si se borran ya o se dejan a la poda de 37 días.
3. `plataforma-graneros/deploy/respaldos/islas.conf:10` (verificado en el worktree `plataforma-graneros-volcado-cifrado`)
   tampoco detiene `seguridad-graneros-app-worker-lento`: su columna 5 es
   `seguridad-graneros-app-frankenphp,seguridad-graneros-app-worker,seguridad-graneros-app-reverb`. Una restauración
   con `islas.conf` (sin `--detener` explícito) dejaría Horizon lento escribiendo en MariaDB durante el `DROP DATABASE`.
   Corregirlo en plataforma-graneros con su propio slug (este repo no lo toca).
4. `plataforma-graneros/deploy/respaldos/islas.conf` de `main` no tiene `app-accesos` ni `app-dispositivos` (develop
  sí). El aviso pasa los flags explícitos, así que restaurar no depende de eso.

## Fuera de alcance

- Borrar o cifrar los volcados `.sql` en claro que ya existen en el VPS: espera el OK de César.
- Restauración automática en `volver_atras`: no existe hoy y no se agrega.
- Subir el volcado a R2 o cambiar el nombre al formato del nocturno. Ojo: el `.sql.gz.age` de `previo-despliegue`
  queda **solo en el disco del VPS** (el notebook copia `/*/respaldos/*.age` del primer nivel, `respaldo-pull.sh:55-61`,
  y R2 solo sube el nocturno), igual que los `.sql` de hoy: no darlo por respaldado fuera del servidor.
- Push, PR y merge: los hace el coordinador.

## Objeciones atendidas (critica-plan.md, ronda 1)

1. Restauración falla (`restaurar-graneros.sh:231` sin base) → `--databases … --add-drop-database` y aviso con el
   comando completo (`--contenedor/--motor/--detener`).
2. Falta la marca de cierre → `awk` en la tubería (sale 3 sin `-- Dump completed on`). No se usa `tee >(tail …)` +
   `wait $!`: dentro de una tubería la sustitución de proceso no deja `$!` (probado) y dejaría una carrera.
3. El caso `falla` pasaba por el piso de tamaño → el doble en modo `falla` escribe el volcado completo **con** marca
   de cierre (6 KB) y sale 2: solo `pipefail` puede cortarlo.
4. 600 → 640: **descartada** (ver «Objeciones descartadas»).
5. El caso `'respaldo'` de `DespliegueVuelveAtrasTest.php:374` pasaba por falta de `age` → doble de `age` en ese test,
   respuesta del volcado con marca de cierre, y caso nuevo «con la base corriendo respalda cifrado y sigue desplegando».
6. `age` en el PATH sin verificar → `command -v age` con `::error::Falta age`, test con PATH sin age, y comprobación del
   PATH del servicio del runner en «Pendiente para el coordinador».
7. Documentación desmentida → la tarea edita `docs/RESPALDOS.md:214-215`, `docs/DESPLIEGUE.md:262-276` y `CHANGELOG.md`
   (`### Seguridad` dentro de `[Sin publicar]`, respetando `ChangelogTest`), con test que exige el texto nuevo.
8. `.parcial` huérfano → `trap 'exit 143' INT TERM` y poda de `*.parcial` de más de 60 minutos.
9. `-p` → `MYSQL_PWD`, con test.
10. Pint → `./vendor/bin/pint <archivos>` sobre los PHP tocados y, en la verificación final,
    `pint <archivos> && git diff --exit-code -- <archivos>` (no `pint --test`: `CLAUDE.md:245` del repo pide no
    correrlo).

## Objeciones atendidas (critica-plan.md, ronda 2)

1. 640 en carpeta 700 / el notebook no llega a `previo-despliegue` → **parcial**: la justificación del notebook era
   falsa y se quitó del CHANGELOG y de «Objeciones descartadas»; el 640 se mantiene (ver abajo).
2. Comentario viejo «en claro … se crea en 600» (`:793-797`) → se reemplaza (texto exacto en la tarea) y el test (a)
   exige que «lleva los datos de los vecinos en claro» no quede en el workflow.
3. **[nueva]** Piso de 512 bytes sin test → modo `minimo` del doble (solo la marca de cierre: pasa el `awk`, sale de
  gzip y age con ~100 bytes) y caso «el volcado cifrado pesa menos de 512 bytes» que exige «El respaldo cifrado pesa».
  Probado: borrando el `if [ "$TAMANO" -lt 512 ]` ese caso pasa a rojo.
4. **[nueva]** `$(id -un)` puede no ser la isla → **descartada** (ver abajo).
5. **[nueva]** `scp` no lee la carpeta 700 → el aviso (los 4 repos) y `DESPLIEGUE.md` dicen
   `ssh graneros sudo -u $(id -un) cat <ruta> > <copia>`, como `lib-respaldo.sh:107-112`; el test del aviso lo exige.
6. **[nueva]** Ruta `/srv/app-seguridad/repo` sin verificar → **descartada** (ver abajo).
7. **[nueva]** Conteo de aserciones → el criterio es «16 passed, 0 skipped, 0 failed».
- También, comunes a los 4: `git add` antes de `commit --only` (archivo nuevo), `pint <archivos> && git diff
  --exit-code`, y `RuntimeException` si falta una herramienta al armar el PATH sin age.

## Objeciones descartadas

- **640 y no 600** (seguridad r1/r2, dispositivos r1). Se mantiene 640 porque es lo que fija el encargo del
  coordinador y es el modo de los `.age` del nocturno. No se justifica con el notebook: con la carpeta en 700 nadie
  más que la isla entra, y el notebook no copia `previo-despliegue` (`respaldo-pull.sh:55-61` trae solo el primer
  nivel de `respaldos/`). En la práctica equivale a 600; el `.parcial` nace 600 (`umask 077`) y solo se abre a 640 ya
  completo y verificado. Si el coordinador prefiere 600, es cambiar `chmod 640` y las aserciones `'640'`.
- **`$(id -un)` no sería la isla (r2-4).** Verificado en el VPS: el runner corre como `app-seguridad`
  (`pgrep -u app-seguridad -f "Runner.Listener run"`), así que en el aviso `$(id -un)` se expande a `app-seguridad`,
  la columna 1 de `islas.conf:10`. Se conserva para que el bloque sea idéntico en las 4 islas.
- **La ruta `/srv/app-seguridad/repo` no está verificada (r2-6).** Verificado: `/srv/app-seguridad/repo` existe y
  tiene `respaldos/` (700, del usuario de la isla) con los volcados del despliegue; ya era la ruta del texto anterior
  de `DESPLIEGUE.md`.

## Respuesta a la crítica ronda 3

Verificado contra el worktree (`3f1cd335`) y, para el nocturno, contra plataforma-graneros (origin/develop).

1. **Aceptada.** `--fail-on-skipped` (y `--colors=never`) en la corrida local de `DvatLocalTmpTest.php`; criterio
   «0 failed, 0 skipped». Todos los `->skip` de `DespliegueVuelveAtrasTest.php` dependen de `sinBashParaElDespliegue()`
   (`:27-30`), así que la bandera solo convierte en rojo el «sin bash».
2. **Aceptada.** Test nuevo en (D) «si falla el volcado corta por el volcado, no por falta de age…». Comprobado en el
   doble: `fallaSi` corta la llamada a `docker` antes del `case` (`:123-124`), así que el `exec` del volcado sale 1, el
   `awk` sale 3, `age` (doble de (C)) sí se llama y el bloque imprime «Falló el respaldo cifrado previo a migrar»;
   `pull app worker reverb` (`imagen.yml:817`) no llega a correr.
3. **Aceptada.** `strpos(age -r) < strpos(pull app worker reverb)` en el test del camino sano.
4. **Aceptada.** `(b)` exige `trap 'rm -f "$PARCIAL"' EXIT`, `trap 'exit 143' INT TERM` y además `umask 077` en línea
   propia (misma laguna que objetó la crítica r3 de control-acceso). El conteo sigue en 16 (aserciones dentro de tests
   existentes); el rojo sigue en 15.
5. **Aceptada (se implementa, no se manda a «Fuera de alcance»).** `lib-respaldo.sh:126-130` resuelve
   `MARIADB_ROOT_PASSWORD_FILE` y vuelca con `--events`. El `sh -c` del bloque replica esa resolución y agrega
   `--events`; `(b)` y la regex de la bitácora en `(d)` se ajustan (el doble exporta `MARIADB_ROOT_PASSWORD=falsa`, así
   que la bitácora sigue registrando `MYSQL_PWD=falsa`). Hoy el compose usa `MARIADB_ROOT_PASSWORD`
   (`docker-compose.yml:219`), así que el comportamiento actual no cambia. Nota: esto se aparta del texto del plan
   hermano de dispositivos (ya sellado); los otros repos pueden recibir el mismo ajuste en una ronda aparte.
6. **Aceptada.** El comando local de `DespliegueVuelveAtrasTest` se repite en «Verificación final», que además suma
   `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (paso 4 del flujo).
7. **Aceptada.** El punto 10 de «ronda 1» ya no dice `pint --test`.
- Citas corregidas de paso: `restaurar-graneros.sh:146-148` (marca de cierre; `:144` es el descifrado) y `:232-234`
  (carga).
- Sin cambio: `640` en carpeta `700` (no lo objeta la ronda 3; sigue en «Objeciones descartadas», fijado por el
  encargo del coordinador). Si César prefiere 600, es cambiar `chmod 640` y las aserciones `'640'`.

## Respuesta a la crítica ronda 4

Verificado contra el worktree (`3f1cd335`).

1. **Aceptada.** `docker-compose.prod.yml:147-148` define `worker-lento` (`seguridad-graneros-app-worker-lento`), corre
   `horizon --environment=production-lento` (`:171`) con `DB_CONNECTION=mariadb`/`DB_HOST=db` (`:205-210`). El
   `--detener` del aviso de `imagen.yml`, el de `docs/DESPLIEGUE.md` y la aserción del test del aviso pasan a
   `…-frankenphp,…-worker,…-worker-lento,…-reverb`. El rojo de ese test no cambia (el workflow todavía no tiene el
   aviso nuevo). `islas.conf:10` de plataforma tiene la misma omisión: va a «Pendiente para el coordinador» punto 3.
2. **Aceptada.** `.gitignore:111-113` dice «Son volcados EN CLARO». Ningún test del repo lee ese comentario (solo
   `bootstrap/cache/.gitignore` y la regla `/respaldos/`), así que se reemplaza el comentario (texto exacto en la tarea),
   `.gitignore` entra en «Archivos que se tocan» y en el `commit --only`, y el test «la carpeta respaldos/ del checkout
   nunca se versiona» exige además que no diga «volcados EN CLARO» y sí «cifrados con age». Con eso ese test también
   falla en el rojo: el rojo pasa de 15 a 16 fallos; el verde sigue en 16 passed. El comando del rojo gana
   `--colors=never`.
3. **Extensión (no objetada aquí, misma laguna que la crítica r4 de control-acceso y la r5 de discapacidad).** El filtro
   de redirecciones de `(a)` descartaba la línea entera si llevaba `>/dev/null` (`… > "$PARCIAL" 2>/dev/null` pasaba) y
   excluía `[0-9&<>]` antes de `>` (`2> f`, `&> f`, `1> f`, `<> f` pasaban). Ahora quita primero las redirecciones a
   `/dev/null` y busca `(?<!-)>\s*[^&\s]` en lo que queda. Probado con PHP sobre esos seis casos (todos detectados),
   sobre `2>&1` y `>/dev/null 2>&1` (no detectados) y sobre las 3 líneas con `>` del bloque exigido (ninguna detectada),
   así que el verde del bloque correcto no cambia. Nota: el plan modelo de plataforma
   (`grep -vE '>[[:space:]]*/dev/null'`, su l. 328) tiene la misma laguna; queda para el coordinador.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan, la crítica ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.

PLAN_LISTO
