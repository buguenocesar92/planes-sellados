# Plan: el respaldo previo a migrar de control-acceso-graneros se escribe cifrado con age

## Datos de cliente: no

Rama `feature/claude-volcado-previo-cifrado-20261206`, creada desde `origin/develop` (d6df328), en el worktree
`/home/cesar/ai-worktrees/control-acceso-graneros-volcado-cifrado`. Slug: `volcado-previo-cifrado`.
Zona sensible (`.github/workflows/`): la aprobación del revisor queda provisional hasta `confirmar`.
Revisión r7: incorpora las críticas de las rondas 1, 2 y 3 de `critica-plan.md`, la ronda 4 de `critica-otra-casa.md`
y la auditoría MiniMax del 7-dic (`~/Dev/reports/auditoria-minimax-planes-muni-7dic.md`, §1) como ronda 6
(ver «Objeciones atendidas», «Objeciones descartadas» y «Respuesta a la crítica ronda 3/4», «… ronda 6» y «Respuesta a la crítica Opus ronda 6»). El
diseño es el mismo en plataforma-graneros, control-acceso-graneros, dispositivos-graneros y seguridad-graneros.

## Objetivo

El paso «Desplegar y verificar» de `.github/workflows/imagen.yml` vuelca la base antes de migrar a `respaldos/control-acceso-graneros-AAAAMMDD-HHMMSS.sql`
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
  `respaldos/previo-despliegue/control-acceso-graneros-AAAAMMDD-HHMMSS.sql.gz.age`;
- si el volcado sale con error, sin marca de cierre o vacío, si gzip o age fallan, o si el `.parcial` pesa menos de
  512 bytes (`tam_minimo` de `lib-respaldo.sh` para MariaDB), el despliegue se corta con `::error::` y no queda ningún
  archivo (`trap … EXIT` borra el `.parcial`; `INT`/`TERM` salen por `exit 143` para que corra). Los `.parcial`
  huérfanos de más de 60 minutos se podan antes de volcar. No se descifra en el VPS;
- `umask 077` en el subshell, archivo final `640`, `respaldos/` y la carpeta propia `700` (también cuando esta vez no
  hay base que respaldar);
- retención de 37 días sobre `previo-despliegue/control-acceso-graneros-*.sql.gz.age`. **No** se agrega poda de los `.sql` heredados: este workflow nunca los podó y borrarlos espera la decisión de César (el test lo fija: el `.sql` viejo sigue ahí).
- el aviso de `volver_atras` da el comando completo de restauración (`restaurar-graneros.sh $(id -un) --archivo …
  --contenedor … --motor mariadb --detener …`), y la documentación del repo deja de describir el volcado en claro.

## Diagnóstico (archivo:línea)

- `.github/workflows/imagen.yml:524-534`: bloque de respaldo. `:526` `if [ -n "$($COMPOSE ps -q db …)" ]`; `:528`
  `mkdir -p respaldos` sin `umask` (la carpeta y el volcado quedan con el umask del servicio); `:529-531`
  `$COMPOSE exec -T db sh -c 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" …' > "respaldos/control-acceso-graneros-$(date …).sql"`:
  **en claro**, con la contraseña en `-p` (visible en `ps` del contenedor). No hay `chmod` ni poda: los volcados se
  acumulan sin plazo.
- `:494`: aviso de `volver_atras` «restaurar la base es un paso MANUAL con el respaldo de esta corrida.» (no dice dónde
  ni cómo). `:517` `trap volver_atras EXIT` va ANTES del respaldo, por eso el aviso usa `${PREVIO:-respaldos/previo-despliegue}`.
  `:522` `git reset --hard "$SHA"`; `:537` `APP_IMAGE=… $COMPOSE pull app worker` (lo primero que debe ir después);
  `:550` `migrate:status`; `:561` `migrate`.
- `:218` `for binario in curl su-exec supervisord mariadb-dump` (chequeo de la imagen): es la primera aparición de
  `mariadb-dump` en el archivo, así que `tests/Feature/Seguridad/MigracionesNoAutomaticasEnProduccionTest.php:64`
  (`strpos($yml, 'mariadb-dump')`) no prueba que el respaldo vaya antes de migrar. El test nuevo lo prueba sobre el
  bloque delimitado.
- `docs/WIKI.md:701-702`: «El respaldo de BD anterior al despliegue queda en `respaldos/`, fuera del árbol versionado.»
  Hoy es falso: `.gitignore` no ignora `respaldos/` (un `git add -A` en el VPS lo versionaría).
- `CHANGELOG.md:3` `## [Unreleased]`.
- **Hoy este repo no despliega**: `imagen.yml:265-270` («Este sistema NO se instala en el VPS … Su variable
  RUTA_DESPLIEGUE no existe (a propósito)») y el job exige `vars.RUTA_DESPLIEGUE != ''` (`:318-319`). En el VPS no hay
  runner de control-acceso (`ps` 2026-12-06: hay de accesos, escaneo, ferias, dispositivos, inclusion, atencion, web,
  seguridad, inventario y rrhh). El cambio queda latente y protege el día que se habilite.
- Referencia (plataforma-graneros, origin/develop): `deploy/respaldos/lib-respaldo.sh:7` (clave pública), `:43-61`
  (marca de cierre), `:69-74` (`tam_minimo` 512), `:118-130` (`MYSQL_PWD`), `:241-270` (`volcar_y_cifrar`);
  `restaurar-graneros.sh:65` (clave por defecto `~/.config/age/respaldos-graneros.key`), `:70-76,86-94`
  (`--archivo/--contenedor/--motor/--detener`), `:143` (`age -d -i "$CLAVE" < "$ARCHIVO" | gzip -dc` para MariaDB;
  `:135` es el de SQLite), `:146-148` (exige la marca de cierre), `:232-234` (carga sin elegir base);
  `deploy/respaldos/notebook/preparar-origen-en-vps.sh:16,86` (los `.age` son 640).
- **Camino de restauración en el workflow: no existe.** `volver_atras` vuelve imagen y checkout; la base se restaura a
  mano desde el equipo (la clave privada no está en el VPS). Este plan no lo automatiza (ver «Fuera de alcance»).
- **La reversa no está documentada ni ensayada en este repo** (auditoría MiniMax r6-1, verificado): `docs/WIKI.md` y
  `CHANGELOG.md` no traen ningún `age -d`; el plan r5 solo exigía que el aviso nombrara `restaurar-graneros.sh`, que
  vive en otro repo. Nadie había abierto nunca un `.sql.gz.age` producido por este bloque. La r6 agrega a
  `docs/WIKI.md` una reversa literal delimitada (`age -d -i` → marca de cierre → carga) y la ejecuta en el test sobre un
  volcado de prueba sin datos reales, con identidades generadas por `age-keygen` dentro del test.
- `docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt:103-110` (crítica Opus r6-1, verificado): sus comentarios
  dicen que el deploy respalda con `mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" … > respaldos/control-acceso-graneros-<fecha>.sql`
  y mandan a «respaldar antes con el mismo criterio»: tras este cambio es falso y recetaría el volcado en claro con `-p`.
- **Nada impide versionar una clave privada de age** (r6-3, verificado): `git grep -l -I -i -e 'AGE-SECRET-KEY-1'` en el
  worktree sale 1 (no hay ninguna hoy), pero ningún test lo fija.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una tubería de shell dentro de un paso de workflow (volcado →
  marca de cierre → compresión → cifrado → renombre atómico). No hay tipos ni variantes que intercambiar.

## Tarea 1: el respaldo previo se cifra con age

Archivos que se tocan: `.github/workflows/imagen.yml`, `docs/WIKI.md`, `CHANGELOG.md`, `.gitignore`, `docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt` (solo sus comentarios l.103-110), `tests/Unit/VolcadoPrevioCifradoTest.php`. Nada más.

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

const VOLCADO_CIFRADO_SERVICIO = 'control-acceso-graneros';

const VOLCADO_CIFRADO_CONTENEDOR = 'control-acceso-graneros-app-mariadb';

// La primera línea del paso que tiene que ir DESPUÉS del respaldo.
const VOLCADO_CIFRADO_DESPUES = '$COMPOSE pull app worker';

// Clave PÚBLICA de age: la CLAVE_AGE de plataforma-graneros/deploy/respaldos/lib-respaldo.sh.
const VOLCADO_CIFRADO_CLAVE = 'age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn';

const VOLCADO_CIFRADO_CENTINELA = 'VECINO-CENTINELA-SIN-CIFRAR';

const VOLCADO_CIFRADO_INICIO = '# --- respaldo previo: inicio ---';

const VOLCADO_CIFRADO_FIN = '# --- respaldo previo: fin ---';

// La reversa documentada en docs/WIKI.md (bloque bash delimitado por estas marcas).
const VOLCADO_CIFRADO_WIKI = 'docs/WIKI.md';

const VOLCADO_CIFRADO_REVERSA_INICIO = '# --- reversa volcado previo: inicio ---';

const VOLCADO_CIFRADO_REVERSA_FIN = '# --- reversa volcado previo: fin ---';

const VOLCADO_CIFRADO_MARCA = '-- Dump completed on 2026-12-06 12:00:00';

// El script es bash (corre en el runner del VPS). La imagen de desarrollo es
// Alpine y no lo trae: ahí se omiten los de comportamiento. Por eso el verde se
// exige con --fail-on-skipped y con el PHP del host.
function volcadoCifradoSinBash(): bool
{
    return (new Process(['sh', '-c', 'command -v bash && command -v gzip']))->run() !== 0;
}

// La prueba en seco de la reversa usa el age y el age-keygen reales con
// identidades generadas en el test (nunca la clave de César). Sin ellos se
// omite, y --fail-on-skipped lo vuelve rojo.
function volcadoCifradoSinAge(): bool
{
    return (new Process(['sh', '-c', 'command -v bash && command -v gzip && command -v age && command -v age-keygen']))->run() !== 0;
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

/** Las líneas entre dos marcas de $texto, marcas incluidas ('' si no están). */
function volcadoCifradoEntre(string $texto, string $inicio, string $fin): string
{
    $bloque = [];
    $dentro = false;
    foreach (explode("\n", $texto) as $linea) {
        if (str_contains($linea, $inicio)) {
            $dentro = true;
        }
        if ($dentro) {
            $bloque[] = $linea;
        }
        if ($dentro && str_contains($linea, $fin)) {
            return implode("\n", $bloque)."\n";
        }
    }

    return '';
}

/** Las líneas del bloque delimitado del workflow, marcas incluidas ('' si no está). */
function volcadoCifradoBloque(): string
{
    return volcadoCifradoEntre(volcadoCifradoWorkflow(), VOLCADO_CIFRADO_INICIO, VOLCADO_CIFRADO_FIN);
}

/** La reversa de docs/WIKI.md, marcas incluidas ('' si no está). */
function volcadoCifradoReversa(): string
{
    $wiki = (string) file_get_contents(dirname(__DIR__, 2).'/'.VOLCADO_CIFRADO_WIKI);

    return volcadoCifradoEntre($wiki, VOLCADO_CIFRADO_REVERSA_INICIO, VOLCADO_CIFRADO_REVERSA_FIN);
}

/**
 * Una identidad de age DE PRUEBA, generada acá (nunca la clave real).
 *
 * @return array{privada: string, publica: string}
 */
function volcadoCifradoIdentidad(string $dir, string $nombre): array
{
    $privada = "$dir/$nombre.txt";
    (new Process(['age-keygen', '-o', $privada]))->mustRun();
    $publica = trim((new Process(['age-keygen', '-y', $privada]))->mustRun()->getOutput());
    if (! str_starts_with($publica, 'age1')) {
        throw new RuntimeException("age-keygen -y no devolvió una clave pública: $publica");
    }

    return ['privada' => $privada, 'publica' => $publica];
}

/** Escribe $volcado comprimido y cifrado para $publica en $archivo, con el age real. */
function volcadoCifradoCifrar(string $volcado, string $publica, string $archivo): void
{
    (new Process(['bash', '-c', 'set -euo pipefail; gzip -6 | age -r "$1" -o "$2"', 'cifrar', $publica, $archivo]))
        ->setInput($volcado)
        ->mustRun();
}

/**
 * Corre la reversa de docs/WIKI.md tal cual, con un docker falso que guarda en
 * $dir/cargado.sql lo que la carga le manda por `exec -i` (la «base»).
 *
 * @return array{codigo: int, salida: string, bitacora: string, cargado: ?string, restos: list<string>}
 */
function volcadoCifradoRestaurar(string $dir, string $archivo, string $clave): array
{
    $reversa = volcadoCifradoReversa();
    if ($reversa === '') {
        throw new RuntimeException('faltan las marcas «'.VOLCADO_CIFRADO_REVERSA_INICIO.'» / «'.VOLCADO_CIFRADO_REVERSA_FIN.'» en '.VOLCADO_CIFRADO_WIKI);
    }

    $bin = "$dir/bin-reversa";
    $tmp = "$dir/tmp-reversa";
    @mkdir($bin, 0777, true);
    @mkdir($tmp, 0777, true);
    @unlink("$dir/cargado.sql");
    @unlink("$dir/bitacora-reversa");
    file_put_contents("$dir/reversa.sh", $reversa);
    file_put_contents("$bin/docker", <<<'SH'
#!/usr/bin/env bash
echo "docker $*" >> "$BITACORA"
if [[ " $* " == *" exec "* ]]; then cat > "$CARGADO"; fi
exit 0
SH);
    chmod("$bin/docker", 0755);

    $proceso = new Process(['bash', "$dir/reversa.sh"], $dir, [
        'PATH' => "$bin:".getenv('PATH'),
        'HOME' => $dir,
        'TMPDIR' => $tmp,
        'ARCHIVO' => $archivo,
        'CLAVE' => $clave,
        'BITACORA' => "$dir/bitacora-reversa",
        'CARGADO' => "$dir/cargado.sql",
        // Process hereda el entorno del padre: sin esto, un CONTENEDOR exportado por quien corre el test rompe la bitácora.
        'CONTENEDOR' => false,
    ]);
    $proceso->setTimeout(60)->run();

    return [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'bitacora' => is_file("$dir/bitacora-reversa") ? (string) file_get_contents("$dir/bitacora-reversa") : '',
        'cargado' => is_file("$dir/cargado.sql") ? (string) file_get_contents("$dir/cargado.sql") : null,
        'restos' => volcadoCifradoArchivos($tmp),
    ];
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
 * @param  ?string  $destinatarioReal  clave pública DE PRUEBA: usa el age real (sin el doble) y la pone en lugar de la del nocturno
 * @return array{codigo: int, salida: string, bitacora: string, previo: string, heredado: string, dir: string}
 */
function volcadoCifradoCorrer(string $modoDump = 'ok', string $modoAge = 'ok', bool $sembrar = false, bool $baseCorriendo = true, ?string $destinatarioReal = null): array
{
    $bloque = volcadoCifradoBloque();
    if ($bloque === '') {
        throw new RuntimeException('faltan las marcas «'.VOLCADO_CIFRADO_INICIO.'» / «'.VOLCADO_CIFRADO_FIN.'» en '.VOLCADO_CIFRADO_WORKFLOW);
    }
    if ($destinatarioReal !== null) {
        // Se cifra para la identidad de prueba: la privada del nocturno no existe acá.
        $bloque = str_replace('CLAVE_AGE="'.VOLCADO_CIFRADO_CLAVE.'"', 'CLAVE_AGE="'.$destinatarioReal.'"', $bloque, $reemplazos);
        if ($reemplazos !== 1) {
            throw new RuntimeException("la clave del nocturno aparece $reemplazos veces como CLAVE_AGE en el bloque (se esperaba 1)");
        }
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
    if ($destinatarioReal !== null) {
        unlink("$bin/age"); // el PATH del host trae el age real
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
        // Higiene: que el entorno de quien corre el test no se cuele en el bloque.
        'CLAVE_AGE' => false,
        'PREVIO' => false,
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
        ->and($bloque)->toContain('MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot')
        ->and($bloque)->not->toContain('-p"$MARIADB_ROOT_PASSWORD"')
        // restaurar-graneros.sh carga sin elegir base: el volcado trae su CREATE DATABASE/USE.
        ->and($bloque)->toContain('--databases "$MARIADB_DATABASE" --add-drop-database')
        ->and($bloque)->toContain('-- Dump completed on')
        ->and($bloque)->toMatch('/\|\s*gzip(\s|$)/')
        ->and($bloque)->toMatch('/\|\s*age -r "\$CLAVE_AGE" -o "\$PARCIAL"/')
        ->and($bloque)->toContain('command -v age')
        // Sin umask el .parcial nace 644 mientras se escribe (el chmod 640 final lo tapa).
        ->and($bloque)->toMatch('/^\s*umask 077\s*$/m')
        // Sin la trampa INT/TERM una cancelación deja el .parcial (la de EXIT no corre).
        ->and($bloque)->toContain("trap 'rm -f \"\$PARCIAL\"' EXIT")
        ->and($bloque)->toContain("trap 'exit 143' INT TERM")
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

it('(c) la retención borra lo propio de más de 37 días y los .parcial huérfanos; los .sql heredados no se tocan', function (): void {
    $r = volcadoCifradoCorrer(sembrar: true);
    try {
        $nombres = array_map('basename', volcadoCifradoArchivos($r['heredado']));

        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($nombres)->not->toContain(VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql.gz.age')
            ->and($nombres)->not->toContain(VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql.gz.age.parcial')
            ->and($nombres)->toContain(VOLCADO_CIFRADO_SERVICIO.'-20991231-000000.sql.gz.age')
            ->and($nombres)->toContain('otro-servicio-20200101-000000.sql.gz.age');
        // Este workflow nunca podó los .sql heredados: borrarlos espera decisión de César.
        expect($nombres)->toContain(VOLCADO_CIFRADO_SERVICIO.'-20200101-000000.sql');
    } finally {
        volcadoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => volcadoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('sin base corriendo no vuelca, sigue y deja respaldos/ en 700', function (): void {
    // Con respaldos/ ya existente (sembrado en 755) y sin él (primer despliegue): en ambos quedan en 700.
    foreach ([true, false] as $sembrar) {
        $r = volcadoCifradoCorrer(sembrar: $sembrar, baseCorriendo: false);
        try {
            expect($r['codigo'])->toBe(0, $r['salida'])
                ->and($r['bitacora'])->not->toContain('mariadb-dump')
                ->and(is_dir($r['previo']))->toBeTrue('sembrar='.var_export($sembrar, true))
                ->and(decoct(fileperms($r['heredado']) & 0777))->toBe('700')
                ->and(decoct(fileperms($r['previo']) & 0777))->toBe('700');
        } finally {
            volcadoCifradoLimpiar($r['dir']);
        }
    }
})->skip(fn (): bool => volcadoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('el aviso de restauración manual da el comando completo para el .sql.gz.age', function (): void {
    preg_match_all('/^.*restaurar la base es.*$/mi', volcadoCifradoWorkflow(), $m);

    expect($m[0])->not->toBeEmpty();
    foreach ($m[0] as $linea) {
        expect($linea)->toContain('.sql.gz.age')
            ->and($linea)->toContain('sudo -u $(id -un) cat')
            ->and($linea)->toContain('restaurar-graneros.sh $(id -un) --archivo COPIA_LOCAL')
            ->and($linea)->not->toMatch('/<[a-z]+>/i') // sin marcadores <…> que el shell leería como redirección
            ->and($linea)->toContain('--contenedor '.VOLCADO_CIFRADO_CONTENEDOR)
            ->and($linea)->toContain('--motor mariadb')
            ->and($linea)->toContain('--detener control-acceso-graneros-app-frankenphp,control-acceso-graneros-app-worker')
            ->and($linea)->toContain('plataforma-graneros/docs/RESPALDOS.md');

        // El primer comando se EJECUTA (ssh y sudo falsos): la copia local queda con el contenido remoto.
        expect(preg_match("/(ssh graneros '[^']+' > COPIA_LOCAL)/", $linea, $c))->toBe(1, $linea);
        $dir = sys_get_temp_dir().'/volcado-aviso-'.bin2hex(random_bytes(4));
        mkdir($dir, 0777, true);
        try {
            file_put_contents("$dir/remoto.sql.gz.age", 'contenido-remoto');
            $orden = str_replace(['$(id -un)', 'RUTA_VPS', 'COPIA_LOCAL'], ['usuario', "$dir/remoto.sql.gz.age", "$dir/copia.sql.gz.age"], $c[1]);
            $p = new Process(['bash', '-c', 'ssh() { shift; bash -c "$1"; }; sudo() { shift 2; "$@"; }; '.$orden]);
            $p->run();
            expect($p->getExitCode())->toBe(0, $p->getErrorOutput().$orden)
                ->and((string) file_get_contents("$dir/copia.sql.gz.age"))->toBe('contenido-remoto');
        } finally {
            (new Process(['rm', '-rf', $dir]))->run();
        }
    }
});

it('la carpeta respaldos/ del checkout nunca se versiona', function (): void {
    $lineas = array_map('trim', file(dirname(__DIR__, 2).'/.gitignore') ?: []);

    expect(array_values(array_intersect(['/respaldos/', 'respaldos/', '/respaldos'], $lineas)))->not->toBeEmpty();
});

it('la documentación y el CHANGELOG describen el respaldo cifrado', function (): void {
    $raiz = dirname(__DIR__, 2);
    $wiki = (string) file_get_contents("$raiz/docs/WIKI.md");
    $changelog = (string) file_get_contents("$raiz/CHANGELOG.md");
    expect($wiki)->toContain('respaldos/previo-despliegue/control-acceso-graneros-AAAAMMDD-HHMMSS.sql.gz.age')
        ->and($wiki)->toContain('restaurar-graneros.sh')
        ->and($wiki)->not->toContain('queda en `respaldos/`, fuera del árbol versionado')
        // Constancia escrita: el previo no tiene copia fuera del servidor.
        ->and($wiki)->toContain('solo en el disco del VPS')
        // La reversa a mano no se apunta a producción en caliente (usa --add-drop-database).
        ->and($wiki)->toContain('NO la ejecutes contra la base de producción')
        ->and($wiki)->toContain('Se prefiere restaurar-graneros.sh')
        ->and(substr_count($wiki, VOLCADO_CIFRADO_REVERSA_INICIO))->toBe(1)
        ->and(substr_count($wiki, VOLCADO_CIFRADO_REVERSA_FIN))->toBe(1)
        ->and(volcadoCifradoReversa())->toContain('age -d -i "$CLAVE" -o "$TRABAJO/volcado.sql.gz" "$ARCHIVO"')
        ->and($changelog)->toContain('.sql.gz.age')
        ->and($changelog)->toContain('age -d -i');
});

it('la documentación de migraciones ya no receta el volcado en claro ni con -p', function (): void {
    $raiz = dirname(__DIR__, 2);
    $doc = (string) file_get_contents("$raiz/docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt");
    // -F: texto literal. Ningún archivo versionado de docs/ trae la contraseña en -p.
    $proceso = new Process(['git', 'grep', '-l', '-I', '-F', '-e', '-p"$MARIADB_ROOT_PASSWORD"', '--', 'docs'], $raiz);
    $proceso->run();

    expect($proceso->getExitCode())->toBe(1, "docs/ recetea mariadb-dump con -p:\n".$proceso->getOutput().$proceso->getErrorOutput())
        ->and($doc)->toContain('respaldos/previo-despliegue/control-acceso-graneros-<fecha>.sql.gz.age')
        ->and($doc)->toContain('MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot')
        ->and($doc)->toContain('| gzip -6 | age -r')
        ->and($doc)->not->toContain('> respaldos/control-acceso-graneros-<fecha>.sql');
});

it('ningún archivo versionado trae una clave privada de age', function (): void {
    // El patrón se arma en ejecución para que este archivo no se encuentre a sí mismo.
    // -l: si aparece, el fallo nombra el archivo, nunca imprime la clave.
    $proceso = new Process(['git', 'grep', '-l', '-I', '-i', '-e', 'AGE-SECRET-'.'KEY-1', '--', '.'], dirname(__DIR__, 2));
    $proceso->run();

    // git grep: 1 = ninguna coincidencia; 0 = hay una; >1 = error (también rojo).
    expect($proceso->getExitCode())->toBe(1, "git grep encontró una clave privada de age o falló:\n".$proceso->getOutput().$proceso->getErrorOutput());
});

it('prueba en seco: lo que escribe el bloque del workflow se descifra con age -d y se restaura con la reversa de la WIKI', function (): void {
    $llaves = sys_get_temp_dir().'/volcado-reversa-'.bin2hex(random_bytes(4));
    mkdir($llaves, 0700, true);
    $r = null;
    try {
        $id = volcadoCifradoIdentidad($llaves, 'prueba');
        // El bloque real, con gzip y age reales, cifrando para la identidad de prueba.
        $r = volcadoCifradoCorrer(destinatarioReal: $id['publica']);
        $archivos = volcadoCifradoArchivos($r['heredado']);

        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($archivos)->toHaveCount(1)
            ->and(substr((string) file_get_contents($archivos[0]), 0, 21))->toBe('age-encryption.org/v1');
        volcadoCifradoSinNadaEnClaro($r['heredado']);

        $rev = volcadoCifradoRestaurar($llaves, $archivos[0], $id['privada']);

        expect($rev['codigo'])->toBe(0, $rev['salida'])
            ->and($rev['bitacora'])->toBe('docker exec -i '.VOLCADO_CIFRADO_CONTENEDOR.' sh -c MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb -uroot'."\n")
            ->and($rev['cargado'])->not->toBeNull('la reversa no cargó nada')
            ->and((string) $rev['cargado'])->toStartWith('-- MariaDB dump')
            ->and((string) $rev['cargado'])->toContain("INSERT INTO vecinos VALUES ('".VOLCADO_CIFRADO_CENTINELA."');")
            ->and(rtrim((string) $rev['cargado']))->toEndWith(VOLCADO_CIFRADO_MARCA)
            // Lo descifrado vive en un temporal 700 del equipo y se borra al salir.
            ->and($rev['restos'])->toBe([]);
    } finally {
        if ($r !== null) {
            volcadoCifradoLimpiar($r['dir']);
        }
        volcadoCifradoLimpiar($llaves);
    }
})->skip(fn (): bool => volcadoCifradoSinAge(), 'sin bash, gzip, age o age-keygen en este entorno');

it('prueba en seco: la reversa falla y no toca la base si el descifrado falla o el volcado está incompleto', function (string $caso): void {
    $dir = sys_get_temp_dir().'/volcado-reversa-'.bin2hex(random_bytes(4));
    mkdir($dir, 0700, true);
    try {
        $buena = volcadoCifradoIdentidad($dir, 'buena');
        $ajena = volcadoCifradoIdentidad($dir, 'ajena');
        // Volcado de prueba: datos inventados, ni una fila real.
        $volcado = "-- MariaDB dump 10.11\nCREATE DATABASE IF NOT EXISTS `muni`;\nINSERT INTO vecinos VALUES ('"
            .VOLCADO_CIFRADO_CENTINELA."');\n-- ".bin2hex(random_bytes(3000))."\n"
            .($caso === 'volcado sin marca de cierre' ? '' : VOLCADO_CIFRADO_MARCA."\n");
        $archivo = "$dir/control-acceso-graneros-20261206-120000.sql.gz.age";
        volcadoCifradoCifrar($volcado, $buena['publica'], $archivo);

        // Antes de romperlo, la misma copia SÍ se restaura con la identidad buena
        // (así el rojo de abajo es por el caso, no por un archivo mal hecho).
        if ($caso !== 'volcado sin marca de cierre') {
            $control = volcadoCifradoRestaurar($dir, $archivo, $buena['privada']);
            expect($control['codigo'])->toBe(0, $control['salida'])
                ->and($control['cargado'])->toBe($volcado);
        }

        $bytes = (string) file_get_contents($archivo);
        $clave = $buena['privada'];
        match ($caso) {
            'identidad equivocada' => $clave = $ajena['privada'],
            // Un byte del final del cuerpo cifrado: falla la autenticación de age.
            'archivo corrupto' => file_put_contents($archivo, substr_replace($bytes, chr(ord($bytes[strlen($bytes) - 20]) ^ 0xFF), -20, 1)),
            'archivo truncado' => file_put_contents($archivo, substr($bytes, 0, -100)),
            'volcado sin marca de cierre' => null,
        };

        $rev = volcadoCifradoRestaurar($dir, $archivo, $clave);

        expect($rev['codigo'])->not->toBe(0, "la reversa salió 0 con $caso")
            ->and($rev['bitacora'])->not->toContain('exec')
            ->and($rev['cargado'])->toBeNull()
            ->and($rev['restos'])->toBe([]);
        if ($caso === 'volcado sin marca de cierre') {
            expect($rev['salida'])->toContain('El volcado está truncado: no se toca la base.');
        } else {
            expect($rev['salida'])->toContain('age: error:');
        }
    } finally {
        volcadoCifradoLimpiar($dir);
    }
})->with([
    'identidad equivocada',
    'archivo corrupto',
    'archivo truncado',
    'volcado sin marca de cierre',
])->skip(fn (): bool => volcadoCifradoSinAge(), 'sin bash, gzip, age o age-keygen en este entorno');
```

Rojo antes de tocar el workflow y la documentación: **22 failed, 1 passed** (23 tests). Los 16 de r5 caen como antes; el
ciclo completo cae por «faltan las marcas «# --- respaldo previo: inicio ---»…» (no hay bloque que correr) y los 4 casos
de la reversa caen por «faltan las marcas «# --- reversa volcado previo: inicio ---» … en docs/WIKI.md» (la WIKI no trae
la reversa); el test de la documentación de migraciones cae porque `git grep` sale 0 (el `.sql.txt` aún receta `-p`). Si alguno cae por otra razón (falta `age-keygen`, `mustRun` de `age -r`), detenerse y reportarlo: no es el
rojo esperado. El que pasa es «ningún archivo versionado trae una clave privada de age»: es una guarda de regresión
(hoy `git grep` sale 1); el arquitecto comprobó en un repo descartable que `git grep -l -I -i -e <patrón>` sale 0 con
el archivo versionado y 1 si no está versionado.

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 --rojo './vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php'
```

### Implementación exigida

En `.github/workflows/imagen.yml` reemplazar el bloque de respaldo — desde la línea `if [ -n "$($COMPOSE ps -q db 2>/dev/null || true)" ]; then` (`:526`) hasta su `fi` (`:534`), inclusive; el comentario «Respaldo antes de tocar nada…» de `:524-525` se conserva arriba — por exactamente este bloque (sangría de 10
espacios, como el resto del `run:`). Las dos marcas aparecen una sola vez en el archivo:

```bash
          # --- respaldo previo: inicio ---
          # Clave PÚBLICA de age (cifra, no descifra): la misma CLAVE_AGE de
          # plataforma-graneros/deploy/respaldos/lib-respaldo.sh. La privada NO
          # está en el VPS: el respaldo no se puede abrir acá, y así debe ser.
          CLAVE_AGE="age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn"
          # Carpeta propia: nunca se mezcla con otros *.age de respaldos/ (el
          # nocturno rota los de su carpeta a los 7 días).
          PREVIO="${PWD}/respaldos/previo-despliegue"
          # Las carpetas existen y quedan en 700 aunque esta vez no haya base que
          # respaldar (primer despliegue, sin respaldos/ previo).
          (umask 077; mkdir -p "$PREVIO")
          chmod 700 respaldos "$PREVIO"
          if [ -n "$($COMPOSE ps -q db 2>/dev/null || true)" ]; then
              echo "📦 Respaldando la base de datos (cifrado con age)..."
              (
                  set -euo pipefail
                  umask 077
                  command -v age >/dev/null 2>&1 \
                    || { echo "::error::Falta age en el PATH del runner (${PATH}): no se puede cifrar el respaldo. No se despliega."; exit 1; }
                  mkdir -p "$PREVIO"
                  chmod 700 respaldos "$PREVIO"
                  # Restos de una corrida cancelada (cifrados, pero nadie más los poda).
                  find "$PREVIO" -maxdepth 1 -type f -name 'control-acceso-graneros-*.parcial' -mmin +60 -delete
                  DESTINO="${PREVIO}/control-acceso-graneros-$(date +%Y%m%d-%H%M%S).sql.gz.age"
                  PARCIAL="${DESTINO}.parcial"
                  trap 'rm -f "$PARCIAL"' EXIT
                  trap 'exit 143' INT TERM
                  # La contraseña por MYSQL_PWD (con -p se ve en ps). --databases y
                  # --add-drop-database: el volcado trae su CREATE DATABASE/USE, que
                  # restaurar-graneros.sh necesita para cargarlo.
                  # El awk deja pasar todo y falla si la última línea no es la marca
                  # de cierre de mariadb-dump (volcado truncado que salió con 0).
                  if ! $COMPOSE exec -T db sh -c \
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
                  find "$PREVIO" -maxdepth 1 -type f -name 'control-acceso-graneros-*.sql.gz.age' -mtime +37 -delete
              )
          else
              echo "⚠️  No hay base previa corriendo; se omite el respaldo."
          fi
          # --- respaldo previo: fin ---
```

Reglas del bloque: ninguna redirección `>` a archivo (solo `>/dev/null`/`2>/dev/null`); el subshell `( … )` es el
**cuerpo** del `if [ -n "$($COMPOSE ps -q db …)" ]`, nunca su condición ni parte de un `||`/`&&`: así su código de
salida es el del paso y `bash -e` lo corta (no sacarlo del `if`: el `else` «no hay base previa» correría siempre);
`PREVIO` se define fuera del subshell
porque lo usa el aviso de `volver_atras`. No usar `tee >(…)` para la marca de cierre (la sustitución de proceso dentro
de una tubería no deja `$!` que esperar); el `awk` no escribe nada en claro a disco.

Aviso de restauración en `.github/workflows/imagen.yml`: reemplazar el texto

`restaurar la base es un paso MANUAL con el respaldo de esta corrida."`

por

`restaurar la base es un paso MANUAL con el respaldo cifrado de esta corrida, desde el equipo (aquí no se descifra): elegir el .sql.gz.age más nuevo de ${PREVIO:-respaldos/previo-despliegue} (RUTA_VPS) y bajarlo a un archivo del equipo (COPIA_LOCAL) con: ssh graneros 'sudo -u $(id -un) cat RUTA_VPS' > COPIA_LOCAL ; luego correr restaurar-graneros.sh $(id -un) --archivo COPIA_LOCAL --contenedor control-acceso-graneros-app-mariadb --motor mariadb --detener control-acceso-graneros-app-frankenphp,control-acceso-graneros-app-worker (plataforma-graneros/docs/RESPALDOS.md)."`

Documentación:

`docs/WIKI.md:701-702`: reemplazar la frase
`El respaldo de` / `BD anterior al despliegue queda en \`respaldos/\`, fuera del árbol versionado.` por:

````markdown
El respaldo de
BD anterior al despliegue queda cifrado con age (la clave pública del respaldo
nocturno) en `respaldos/previo-despliegue/control-acceso-graneros-AAAAMMDD-HHMMSS.sql.gz.age`,
en 640 dentro de una carpeta 700, y se poda a los 37 días; `respaldos/` está en
`.gitignore`. Se restaura desde el equipo con `restaurar-graneros.sh` de
plataforma-graneros (`--contenedor control-acceso-graneros-app-mariadb --motor mariadb
--detener control-acceso-graneros-app-frankenphp,control-acceso-graneros-app-worker`):
en el VPS no se puede descifrar.

Ese archivo queda **solo en el disco del VPS**: el notebook copia solo el primer
nivel de `respaldos/` de la isla y R2 solo recibe el respaldo nocturno. Es un
punto de retorno de corto plazo para una migración fallida; la copia fuera del
servidor es la del nocturno (hasta 24 horas más vieja).

Reversa a mano (equivalente a `restaurar-graneros.sh`, que además respalda lo
actual y detiene la app): en el equipo con la clave privada, con la copia
traída del VPS en `ARCHIVO` y el docker de la isla al alcance (por ejemplo
`DOCKER_HOST=ssh://graneros`). Descifra con `age -d -i` y verifica la marca de
cierre ANTES de tocar la base; lo descifrado vive en un temporal 700 que se
borra al salir. El test `tests/Unit/VolcadoPrevioCifradoTest.php` ejecuta este
mismo bloque en seco, con una identidad de prueba de `age-keygen`.

**Producción: NO la ejecutes contra la base de producción en caliente.** El volcado lleva
`--add-drop-database`: con la app y el worker sirviendo borra y recarga la base sin
respaldo de lo actual. Se prefiere restaurar-graneros.sh (respalda lo actual y detiene
la app). Si se usa la reversa a mano, antes detener `control-acceso-graneros-app-frankenphp`
y `control-acceso-graneros-app-worker` y respaldar lo actual, o apuntarla a una base
descartable con `CONTENEDOR`.

```bash
# --- reversa volcado previo: inicio ---
set -euo pipefail
: "${ARCHIVO:?ruta de la copia local del .sql.gz.age}"
CLAVE="${CLAVE:-$HOME/.config/age/respaldos-graneros.key}"
CONTENEDOR="${CONTENEDOR:-control-acceso-graneros-app-mariadb}"
TRABAJO="$(mktemp -d)"
chmod 700 "$TRABAJO"
trap 'rm -rf "$TRABAJO"' EXIT
# 1. Descifrar ANTES de tocar la base (queda comprimido, solo en este equipo).
age -d -i "$CLAVE" -o "$TRABAJO/volcado.sql.gz" "$ARCHIVO"
# 2. Descomprime entero y exige la marca de cierre como ÚLTIMA línea no vacía
#    (el mismo criterio del awk del workflow).
gzip -dc "$TRABAJO/volcado.sql.gz" \
    | LC_ALL=C awk 'NF { ultima = $0 } END { exit (ultima ~ /^-- Dump completed on/ ? 0 : 3) }' \
    || { echo "El volcado está truncado: no se toca la base." >&2; exit 1; }
# 3. Cargar (el volcado trae su CREATE DATABASE/USE).
gzip -dc "$TRABAJO/volcado.sql.gz" \
    | docker exec -i "$CONTENEDOR" sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb -uroot'
# --- reversa volcado previo: fin ---
```
````

El bloque de la reversa va en la WIKI dentro de su propio bloque de código `bash`, tal cual (el test lo extrae por sus marcas y
lo ejecuta). Probado por el arquitecto (7-dic, age v1.3.1, identidades de `age-keygen`, docker falso): restaura el
volcado completo con la identidad buena; con identidad ajena, un byte cambiado o 100 bytes menos, `age` sale con
`age: error:` y no se llama a docker; sin marca de cierre sale con «El volcado está truncado» y no se llama a docker;
en todos los casos el temporal queda vacío; `shellcheck -S warning -s bash` rc=0. Ojo: en el resto de la WIKI no
escribir el prefijo literal de una clave privada de age (el test de `git grep` lo rechazaría).

`docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt:103-110` (solo comentarios; no tocar el SQL): reemplazar las
líneas desde `#    El deploy automático de este repo respalda antes` hasta `#    canónico de discapacidad).` (las que
citan `mariadb-dump -u root -p…` y `> respaldos/…sql`) por:

```text
#    El deploy automático de este repo respalda antes de bajar la imagen nueva, y solo
#    si ya hay un contenedor `db` corriendo (ver .github/workflows/imagen.yml, paso
#    "Desplegar y verificar"), CIFRADO con age (clave pública del respaldo nocturno):
#      MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot --single-transaction \
#        --routines --databases "$MARIADB_DATABASE" --add-drop-database \
#        | gzip -6 | age -r "$CLAVE_AGE" -o respaldos/previo-despliegue/control-acceso-graneros-<fecha>.sql.gz.age
#    (CLAVE_AGE: la de imagen.yml; nunca la contraseña en -p, nunca el volcado en claro.)
#    Si se aplica esto a mano fuera del flujo normal, respaldar antes con ese mismo
#    criterio y dejar el archivo en respaldos/previo-despliegue/ (700).
```

(Se quita la mención de `--triggers`: el bloque del workflow no la usa.)

`CHANGELOG.md`: bajo `## [Unreleased]` (línea 3), antes de la primera `###`, agregar:

```markdown
### Seguridad (2026-12-06): respaldo previo a migrar cifrado

- El volcado que el despliegue hace antes de migrar ya no queda en claro: va por
  `mariadb-dump | gzip | age -r <clave pública del nocturno>` a
  `respaldos/previo-despliegue/control-acceso-graneros-AAAAMMDD-HHMMSS.sql.gz.age` (640, carpeta 700, 37 días).
  Si el volcado, su marca de cierre, gzip o age fallan, o falta `age`, el despliegue se corta. Los `.sql` en claro
  de antes siguen en `respaldos/` hasta que se decida borrarlos.
- Ese respaldo queda solo en el disco del VPS (no va al notebook ni a R2). Se abre en el equipo con
  `age -d -i <clave privada> -o <temporal> <archivo>` o con `restaurar-graneros.sh`; la reversa completa está en
  `docs/WIKI.md` y el test la ensaya en seco con una identidad de prueba. Un test impide versionar una clave privada
  de age.
```

`.gitignore`: agregar al final una línea `/respaldos/`.

Formato: `./vendor/bin/pint tests/Unit/VolcadoPrevioCifradoTest.php` antes del commit (no `pint --test`: la guía del repo pide no correrlo).

Verde: 23 passed, 0 skipped, 0 failed (el número de aserciones no es criterio). Requiere `age` y `age-keygen` en el
PATH del host (hoy en `~/.local/bin`, age v1.3.1); si faltan, los 5 de la reversa se omiten y `--fail-on-skipped` da
rojo: detenerse y reportarlo, no instalar nada ni quitar el flag.

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 './vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php'
```

Commit: primero `git add -- tests/Unit/VolcadoPrevioCifradoTest.php` (es nuevo: `commit --only` no acepta rutas que
git no conoce), después `git -c core.fsmonitor=false commit --only -- .github/workflows/imagen.yml docs/WIKI.md CHANGELOG.md .gitignore docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt tests/Unit/VolcadoPrevioCifradoTest.php` con mensaje en español, p. ej. «Cifra con age el
respaldo previo a migrar: el volcado quedaba en claro en el VPS (Ley 21.719)».

## Verificación final

```bash
bash $S/verificar.sh volcado-previo-cifrado final './vendor/bin/pest --colors=never --fail-on-skipped tests/Unit/VolcadoPrevioCifradoTest.php tests/Unit/CiSinXeonTest.php tests/Unit/ImagenDeProduccionTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/WorkflowVerificacionDespliegueTest.php'
bash $S/verificar.sh volcado-previo-cifrado final './vendor/bin/pint tests/Unit/VolcadoPrevioCifradoTest.php && git diff --exit-code -- tests/Unit/VolcadoPrevioCifradoTest.php'
bash $S/verificar.sh volcado-previo-cifrado final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/imagen.yml'
bash $S/verificar.sh volcado-previo-cifrado final 'sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" .github/workflows/imagen.yml | shellcheck -S warning -s bash -'
bash $S/verificar.sh volcado-previo-cifrado final 'sed -n "/# --- reversa volcado previo: inicio ---/,/# --- reversa volcado previo: fin ---/p" docs/WIKI.md | shellcheck -S warning -s bash -'
bash $S/verificar.sh volcado-previo-cifrado final 'red-team-fuzzer .'
bash $S/verificar.sh volcado-previo-cifrado final 'universal-pattern-detector --with-semgrep .'
```

- Escáneres (paso 4 del flujo): salida 1 = hallazgo alto, se corrige, no se ignora. No prueban ausencia de
  vulnerabilidades.

- Todo con el PHP del host (no en el contenedor de desarrollo: Alpine no trae bash y los tests de comportamiento se
  omitirían; `--fail-on-skipped` lo convierte en rojo).
- Solo tests Unit que leen el workflow: los Feature no arrancan con el `vendor/` copiado a este worktree (desfasado del
  `composer.lock`), y corren en GitHub con `ci-github.sh` sobre el commit publicado.
- `actionlint` va con `-shellcheck=`: con shellcheck integrado se cuelga en el Xeon; el shellcheck del bloque va aparte.
  El `-ignore` cubre solo las etiquetas propias de runner, que ya fallan igual en `develop`.

## Pendiente para el coordinador / César (no lo hace el constructor)

1. **PATH del runner (verificado 2026-12-06, solo lectura, `ps` y `/proc/<pid>/environ` en el VPS):** no hay runner de control-acceso en el VPS (el repo no
   despliega). **Antes de definir `RUTA_DESPLIEGUE`**: instalar el runner como las demás islas (usuario `app-<isla>`,
   `RUTA_DESPLIEGUE=/srv/<isla>/repo`), comprobar que su `.path` incluye `/usr/local/bin` y que `id -un` del runner es
   el nombre de la isla en `islas.conf` (el aviso usa `$(id -un)` como primer argumento de `restaurar-graneros.sh`; si
   no coincide, poner el literal en el aviso y en su aserción).
   `age` está en `/usr/local/bin/age` (root, 755) y `gzip` en `/usr/bin/gzip`. Si se reinstala el runner, volver a
   mirar `<runner>/.path`: sin `/usr/local/bin`, todo despliegue con base corriendo se corta («Falta age»).
2. Inventariar en el VPS, sin abrirlos, los `.sql` en claro que quedan: `ls -l <RUTA_DESPLIEGUE>/respaldos/control-acceso-graneros-*.sql`
   (nombres, tamaños, permisos). Decidir si se borran ya o se les agrega poda (este workflow nunca los podó).
3. `plataforma-graneros/deploy/respaldos/islas.conf` de `main` no tiene `app-accesos` ni `app-dispositivos` (develop
  sí). El aviso pasa los flags explícitos, así que restaurar no depende de eso.
4. **Clave privada fuera del VPS (r6-3, solo lectura):** antes de definir `RUTA_DESPLIEGUE`, comprobar que en el VPS no
   hay ninguna clave privada de age: `ssh graneros 'sudo grep -rlI -e "AGE-SECRET-KEY-1" /srv /home /root /etc 2>/dev/null; echo rc=$?'`
   debe listar nada (rc=1). `-l`: si aparece, nombra el archivo, no imprime la clave. Si aparece, tratarla como
   comprometida y rotar el par del nocturno (decisión de César).
5. **Decisión de César (r6-2): copia fuera del VPS del respaldo previo.** Hoy queda solo en el disco del VPS
   (`respaldo-pull.sh:55-61` incluye solo `/*/respaldos/*.age`; el previo está en `/srv/<isla>/repo/respaldos/previo-despliegue/`).
   Opciones: (a) dejarlo así —punto de retorno de corto plazo, la copia externa es el nocturno de hasta 24 h antes—
   y es lo que documenta la WIKI; (b) un plan hermano en plataforma-graneros que agregue
   `--include='/*/repo/respaldos/previo-despliegue/*.age'` al pull. No bloquea este plan: el repo hoy no despliega.
6. **Ensayo real de la reversa, una vez, con la clave de César** (no lo puede hacer nadie más: la clave privada solo
   está en su equipo): al habilitar el despliegue, traer el primer `.sql.gz.age` real y correr la reversa de la WIKI
   contra una base descartable (no la de producción). El test solo prueba el mecanismo con una identidad de prueba;
   no prueba que la clave de `~/.config/age/respaldos-graneros.key` corresponda a la pública del bloque.

## Fuera de alcance

- Borrar o cifrar los volcados `.sql` en claro que ya existen en el VPS: espera el OK de César.
- Podar los `.sql` heredados: este workflow nunca los podó; agregarlo es la misma decisión de César.
- Cambiar `$COMPOSE ps -q db` por el nombre fijo del contenedor (como en dispositivos y seguridad).
- Restauración automática en `volver_atras`: no existe hoy y no se agrega.
- Subir el volcado a R2 o cambiar el nombre al formato del nocturno. Ojo: el `.sql.gz.age` de `previo-despliegue`
  queda **solo en el disco del VPS** (el notebook copia `/*/respaldos/*.age` del primer nivel, `respaldo-pull.sh:55-61`,
  y R2 solo sube el nocturno), igual que los `.sql` de hoy: no darlo por respaldado fuera del servidor. Desde r6 la
  WIKI y el CHANGELOG lo dicen; la decisión de sacarlo del VPS es el pendiente 5.
- Instalar `age` en `.github/workflows/ci.yml`: en la suite de GitHub (`ci.yml:127`, `pest` sin `--fail-on-skipped`)
  los 5 tests de la reversa se omiten si el runner no trae `age`; el verde que vale es el local con `--fail-on-skipped`.
- Ensayar la reversa con la clave real: es el pendiente 6 de César.
- Push, PR y merge: los hace el coordinador.

## Objeciones atendidas (critica-plan.md, ronda 1)

1. Nada prueba el orden respaldo → migrar (`MigracionesNoAutomaticasEnProduccionTest.php:64` encuentra primero el
   `mariadb-dump` de `:218`) → test «el bloque … va antes de bajar la imagen y migrar» sobre el bloque delimitado: marcas
   una sola vez, dentro de «Desplegar y verificar», y `$COMPOSE pull app worker` y `php artisan migrate` después.
2. Verde con tests omitidos → todo comando de verde lleva `--fail-on-skipped` y corre con el PHP del host (bash y gzip
   presentes), no en el contenedor Alpine.
3. Documentación desmentida y lista «Nada más» → la tarea edita `docs/WIKI.md:701-702`, `CHANGELOG.md` y `.gitignore`
   (`/respaldos/`), y un test exige el texto nuevo y que la frase vieja ya no esté.
4. Falta la marca de cierre → `awk` en la tubería que deja pasar todo y sale 3 si la última línea no es
   `-- Dump completed on`; casos `cortado` (sin marca, sale 0) y `falla` (volcado completo, sale 2) en el test.
5. `age` fuera del PATH del servicio → `command -v age` con `::error::Falta age … (${PATH})`, caso de test con un PATH
   sin age (el volcado ni se intenta), y comprobación previa al merge en «Pendiente para el coordinador».
6. Constante `VOLCADO_CIFRADO_PODA_HEREDADOS` con rama muerta → eliminada; el test fija sin condición que el `.sql`
   heredado se conserva.
7. Volcados en claro ya en el VPS sin acción pendiente; `chmod 700` solo si hay base → `chmod 700` de `respaldos/` y de
   la carpeta propia **fuera** del `if` (test «sin base corriendo … 700»); inventario y decisión en «Pendiente».
8. Regla «ningún comentario con `>`» sin test → eliminada del plan.

## Objeciones atendidas (critica-plan.md, ronda 2)

1. **[nueva]** `chmod 700 respaldos` cortaría la copia del notebook → **descartada** (ver abajo).
2. **[nueva]** `chmod 600` de los `.sql` heredados → **descartada** (ver abajo).
3. **[nueva]** Piso de 512 bytes sin test → modo `minimo` del doble (solo la marca de cierre: pasa el `awk`, sale de
  gzip y age con ~100 bytes) y caso «el volcado cifrado pesa menos de 512 bytes» que exige «El respaldo cifrado pesa».
  Probado: borrando el `if [ "$TAMANO" -lt 512 ]` ese caso pasa a rojo.
4. `commit --only` con archivo nuevo → `git add -- tests/Unit/VolcadoPrevioCifradoTest.php` antes del commit.
5. El repo hoy no despliega → anotado en el Diagnóstico (`imagen.yml:265-270,318-319`) y los pendientes pasan a
   «antes de definir `RUTA_DESPLIEGUE`».
6. **[nueva]** `$(id -un)` puede no ser la isla → en las islas que despliegan está verificado que sí (el runner corre
   como `app-<isla>`); acá no hay runner: queda como condición en el pendiente 1.
7. **[nueva]** `pint --test` contra la guía del repo → `pint <archivos> && git diff --exit-code -- <archivos>`.

## Objeciones descartadas

- **640 y no 600** (seguridad r1/r2, dispositivos r1). Se mantiene 640 porque es lo que fija el encargo del
  coordinador y es el modo de los `.age` del nocturno. No se justifica con el notebook: con la carpeta en 700 nadie
  más que la isla entra, y el notebook no copia `previo-despliegue` (`respaldo-pull.sh:55-61` trae solo el primer
  nivel de `respaldos/`). En la práctica equivale a 600; el `.parcial` nace 600 (`umask 077`) y solo se abre a 640 ya
  completo y verificado. Si el coordinador prefiere 600, es cambiar `chmod 640` y las aserciones `'640'`.
- **`chmod 700 respaldos` cortaría la copia del notebook (r2-1).** En el VPS, `RUTA_DESPLIEGUE` es
  `/srv/<isla>/repo` y su `respaldos/` es otra carpeta que el `~/respaldos` del nocturno (`/srv/<isla>/respaldos`):
  verificado en dispositivos y seguridad (`repo/respaldos` en 700, `~/respaldos` en 750 con los `.age` nocturnos), y
  esas islas ya dejaban `repo/respaldos` en 700 antes de este cambio. control-acceso no tiene isla todavía; el
  pendiente 1 pide seguir ese mismo esquema al crearla.
- **`chmod 600` de los `.sql` heredados (r2-2).** Su premisa es que `respaldos/` quede legible por el grupo (objeción
  1), y queda en 700. Además este repo nunca desplegó: no hay `.sql` heredados que cerrar.

## Respuesta a la crítica ronda 3

Las tres objeciones se verificaron contra el plan y el flujo; se aceptan las tres.

1. **Faltan los escáneres** (aceptada). El paso 4 del flujo (`~/.claude/CLAUDE.md`) exige `red-team-fuzzer .` y
   `universal-pattern-detector --with-semgrep .` con `verificar.sh`; los dos están instalados en `/usr/local/bin`. Se
   agregan al final de «Verificación final», en ese orden, con la nota de salida 1.
2. **`umask 077` sin test** (aceptada). El bloque exigido lo trae en su propia línea (subshell, tras `set -euo
   pipefail`); el test (b) ahora exige `toMatch('/^\s*umask 077\s*$/m')`.
3. **Trampas sin test estático** (aceptada). El test (b) exige `trap 'rm -f "$PARCIAL"' EXIT` y
   `trap 'exit 143' INT TERM`, textos idénticos a los del bloque exigido. Son aserciones dentro de un `it` existente:
   el rojo sigue en 16 fallos y el verde en 16 passed.

Además, de la crítica r3 del plan hermano de plataforma-graneros (misma referencia): las citas de
`restaurar-graneros.sh` se corrigen a `:144` descifra, `:146-148` marca de cierre y `:232-234` carga (antes `:144`
y `:231-233`). Permisos 640: la ronda 3 no los objeta; se mantienen (ver «Objeciones descartadas»).

## Respuesta a la crítica ronda 4

Verificado contra el worktree (`d6df328`) y con `shellcheck 0.11.0` del host.

1. **SC2154 por `COMPOSE` — falso positivo, no se agrega `# shellcheck disable`.** ShellCheck no emite SC2154 para
   variables en MAYÚSCULAS (las asume de entorno). Probado: el bloque exigido de este plan, extraído con el mismo
   `sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p"` y pasado a
   `shellcheck -S warning -s bash -`, sale con **rc=0**; el mismo patrón con una variable en minúsculas (`$composex`)
   sí da `SC2154 (warning)` y rc=1. `COMPOSE` se define en `imagen.yml:376`, fuera del bloque, y eso no afecta.
   El plan modelo de plataforma tampoco lleva esa directiva. Si el constructor viera SC2154 con otra versión de
   shellcheck, se detiene y lo reporta (no agrega `-e` ni `disable`).
2. **Aceptada.** El filtro de `(a)` descartaba la línea entera si llevaba `>/dev/null` (`… > "$PARCIAL" 2>/dev/null`
   pasaba) y además excluía `[0-9&<>]` antes de `>` (`2> f`, `&> f`, `1> f`, `<> f` pasaban; la corrección propuesta
   por la crítica conservaba esa segunda laguna). Ahora quita primero las redirecciones a `/dev/null` y busca
   `(?<!-)>\s*[^&\s]` en lo que queda. Probado con PHP: detecta `x > "$PARCIAL" 2>/dev/null`, `2> err.log`, `&> f`,
   `1>f`, `>> f` y `<> f`; no detecta `2>&1` ni `>/dev/null 2>&1`; sobre las 3 líneas con `>` del bloque exigido
   no detecta ninguna, así que el verde no cambia y el rojo sigue en 16 fallos (el test cae antes por el bloque
   ausente). Nota: el plan modelo de plataforma (`grep -vE '>[[:space:]]*/dev/null'`, su l. 328) tiene la misma
   laguna; queda para el coordinador.
- De paso: los tres comandos `pest` ganan `--colors=never`.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan, la crítica ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.
- Los tests de la reversa usan solo identidades de `age-keygen` creadas en el temporal del test. Nunca leer, copiar
  ni nombrar en un test `~/.config/age/` ni ninguna clave real.

## Respuesta a la auditoría MiniMax (ronda 6)

Fuente: `~/Dev/reports/auditoria-minimax-planes-muni-7dic.md` §1. Cada objeción se verificó contra el worktree
(`d6df328`) y contra `plataforma-graneros` `origin/develop` (`b926743`) antes de aceptarla.

1. **[FONDO] La reversa no documenta `age -d` ni está probada en seco — aceptada.** Verificado: ni el plan r5 ni
   `docs/WIKI.md` ni `CHANGELOG.md` traen un `age -d`; el único está en otro repo (`restaurar-graneros.sh:143`, no `:144`
   como decía r5: corregido en el Diagnóstico). Se agrega: (i) la reversa literal delimitada en `docs/WIKI.md`
   (`age -d -i "$CLAVE" -o …` → marca de cierre → carga), (ii) el test «prueba en seco: lo que escribe el bloque del
   workflow se descifra con age -d y se restaura…» que corre el bloque REAL del workflow con `gzip` y `age` reales
   cifrando para una identidad generada con `age-keygen` en el test, y luego la reversa REAL de la WIKI con un docker
   falso, exigiendo que la «base» reciba el volcado entero con su marca de cierre; (iii) el test con dataset de 4
   casos que exige salida ≠ 0, ningún `docker exec` y temporal vacío con identidad equivocada, archivo corrupto,
   archivo truncado y volcado sin marca de cierre, con un control previo que restaura la misma copia sana (el rojo es
   por el caso, no por un archivo mal armado). Sin datos reales: el volcado de prueba es inventado. Probado a mano por
   el arquitecto con age v1.3.1 (ver nota bajo el bloque de la WIKI).
2. **[FONDO] El `.sql.gz.age` previo no tiene copia fuera del VPS — hecho verificado; se acepta como constancia escrita,
   no como cambio de este plan.** `respaldo-pull.sh:55-61` incluye solo `/*/respaldos/*.age` y el previo vive en
   `<RUTA_DESPLIEGUE>/respaldos/previo-despliegue/`. Sacarlo del VPS cambia el pull del notebook (otro repo,
   plataforma-graneros) y este repo hoy no despliega (`imagen.yml:265-270`). La r6 lo deja dicho en la WIKI («solo en
   el disco del VPS», exigido por el test de documentación) y en el CHANGELOG, y la decisión queda como pendiente 5 de
   César. La premisa «único punto de retorno» es parcial: el nocturno de R2 es la copia externa de hasta 24 h antes.
3. **[MEDIA] No se verifica la ausencia de clave privada — aceptada.** Test «ningún archivo versionado trae una clave
   privada de age» (`git grep -l -I -i`, exige rc=1 exacto: 0 = hallazgo y >1 = error son rojo; `-l` para no imprimir
   la clave). Hoy sale 1 en el worktree, así que es una guarda de regresión y está verde en el rojo (declarado arriba).
   Para el VPS, pendiente 4 (solo lectura). No se revisa «la imagen del runner»: el runner de esta isla no existe.
4. **[FORMA] Regla del subshell contradictoria — aceptada (trivial).** La regla decía «comando suelto, no dentro de
   `if`», pero el bloque lo pone como cuerpo del `if`. Se reescribe: el subshell es el cuerpo del `if`, nunca su
   condición ni parte de `||`/`&&`. El bloque exigido no cambia.

Conteo: 22 tests (16 de r5 + ciclo completo + 4 casos de la reversa + clave privada). Rojo 21 failed / 1 passed;
verde 22 passed, 0 skipped. Archivos que se tocan: los mismos cinco.

## Respuesta a la crítica Opus ronda 6

Verificado contra el worktree (`d6df328`).

1. **[FONDO] Documentación que describe el volcado en claro — aceptada.** Cierto:
   `docs/migraciones/2026-09-05-cifrar-texto-libre-privacidad.sql.txt:103-110` receta `mariadb-dump -u root -p"…" … >
   respaldos/control-acceso-graneros-<fecha>.sql` y «respaldar antes con el mismo criterio»; la lista cerrada impedía corregirlo.
   Se agrega ese archivo (solo comentarios) a la lista, al `commit --only` y al Diagnóstico, con el texto de reemplazo literal,
   y el test «la documentación de migraciones ya no receta el volcado en claro ni con -p» (`git grep -F` de `-p"$MARIADB_ROOT_PASSWORD"`
   en `docs/` debe salir 1, más aserciones sobre el texto nuevo). Conteo: 23 tests; rojo 22 failed / 1 passed; verde 23 passed.
   Los otros `.sql.txt` (`2026-09-02-…:10`, `…-05-…:11`) solo dicen «BACKUP PREVIO (mariadb-dump)» sin receta: no se tocan.
2. **[FORMA] Reversa destructiva sin aviso de producción — aceptada.** `docker-compose.yml:123` es el contenedor por defecto y el
   volcado trae `--add-drop-database`. La WIKI agrega el párrafo «NO la ejecutes contra la base de producción en caliente… Se prefiere
   restaurar-graneros.sh…» y el test de documentación exige esas dos frases.
3. **[FORMA] Entorno heredado — aceptada.** `Process` hereda el entorno; se pasa `'CONTENEDOR' => false` en
   `volcadoCifradoRestaurar` y `'CLAVE_AGE' => false`, `'PREVIO' => false` en `volcadoCifradoCorrer`.
4. **[FORMA] Falta shellcheck de la reversa — aceptada.** Línea nueva en «Verificación final» (`sed … docs/WIKI.md | shellcheck -S warning -s bash -`).
5. **[FORMA] Dos criterios de «volcado completo» — aceptada.** La reversa usa ahora el mismo `awk` (última línea no vacía) en lugar de
   `tail -c 300`; mismo mensaje, así que los 4 casos del dataset no cambian. El arquitecto debe repetir el ensayo manual de la
   reversa y su `shellcheck` tras este cambio (no se hizo aquí: este asistente solo edita el plan).

Falsos positivos: ninguno.

## Respuesta a la crítica Copilot 2 ronda 6

Verificado contra el worktree (`d6df328`).

1. **[FONDO] Carpetas no garantizadas sin base — aceptada.** Cierto: `imagen.yml:526-531` solo hace `mkdir -p respaldos` dentro
   del `if`, y el bloque r6 repetía el patrón (`if [ -d … ]; then chmod`), de modo que en un primer despliegue sin `respaldos/`
   no se creaba nada aunque el plan promete «también cuando no hay base»; el test sembraba (`sembrar: true`, que crea
   `respaldos/previo-despliegue`, 755) y no ejercía ese caso. Ahora el bloque hace `(umask 077; mkdir -p "$PREVIO")` y
   `chmod 700 respaldos "$PREVIO"` fuera del `if` (con `set -e` del paso, un fallo corta el despliegue), y el test «sin base
   corriendo…» corre los dos casos (`sembrar` true y false) y exige que `previo` exista y ambos queden en 700.
2. **[FONDO] Aviso de restauración no ejecutable — aceptada.** Cierto: `<ruta>`/`<copia>` convivían con el `>` de la redirección
   y no se distinguía la ruta del VPS de la copia local. El aviso usa ahora `RUTA_VPS` y `COPIA_LOCAL` (sin `<>`), entrecomilla
   el comando remoto (`ssh graneros 'sudo -u $(id -un) cat RUTA_VPS' > COPIA_LOCAL`, el `>` lo interpreta el shell del equipo) y
   el segundo comando usa `--archivo COPIA_LOCAL`. El test exige ese texto, prohíbe marcadores `<…>` y EJECUTA el primer comando
   con `ssh`/`sudo` falsos y archivos temporales, comprobando que la copia queda con el contenido remoto. El segundo comando
   (`restaurar-graneros.sh`) vive en otro repo y sigue sin ejecutarse aquí.

Los cambios son aserciones dentro de `it` existentes: el conteo no cambia (23 tests; rojo 22 failed / 1 passed; verde 23 passed)
y la lista cerrada y el `commit --only` tampoco. El arquitecto debe repetir el `shellcheck` del bloque exigido tras este cambio
(este asistente solo edita el plan). Falsos positivos: ninguno.

PLAN_LISTO
