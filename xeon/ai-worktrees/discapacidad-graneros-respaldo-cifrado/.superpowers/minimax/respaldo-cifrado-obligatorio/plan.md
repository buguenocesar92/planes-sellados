# Plan: el respaldo previo a migrar de discapacidad-graneros sale SIEMPRE cifrado con age

## Datos de cliente: no

Rama `feature/claude-respaldo-cifrado-obligatorio-20261206`, creada desde `origin/develop` (`2be9fde`), en el worktree
`/home/cesar/ai-worktrees/discapacidad-graneros-respaldo-cifrado`. Slug: `respaldo-cifrado-obligatorio`.
Zona sensible (`.github/workflows/`, respaldo de datos de salud): la aprobación del revisor queda provisional hasta `confirmar`.

## Objetivo

Hoy el paso «Deploy on VPS» del job `deploy` de `.github/workflows/ci-cd.yml` vuelca la base a un temporal **en claro**
y lo cifra con `openssl … -pass env:RESPALDO_CLAVE` **solo si** `RESPALDO_CLAVE` está en el `.env` materializado desde
SOPS. Si no está, copia el volcado a `respaldos/siredic-AAAAMMDD-HHMMSS.sql` **en claro** (datos de SALUD, Ley 21.719)
con un simple `::warning::`. Tiene que quedar igual que el respaldo nocturno de plataforma-graneros
(`deploy/respaldos/lib-respaldo.sh`, `volcar_y_cifrar`) y que el diseño ya planificado en los otros cuatro repos
(seguridad-graneros `volcado-previo-cifrado`):

- `docker compose exec -T db sh -c '… mariadb-dump … --add-drop-database --databases "$MARIADB_DATABASE"' | tee "$FIFO"
  | gzip -6 | age -r "$CLAVE_AGE" -o "$PARCIAL"` dentro de un subshell con `set -euo pipefail` y `umask 077`.
  `--databases` es obligatorio: así el volcado trae `CREATE DATABASE`/`USE` y lo carga `restaurar-graneros.sh`, que
  ejecuta `mariadb -uroot` **sin nombrar la base** (`plataforma-graneros/deploy/respaldos/restaurar-graneros.sh:231`);
- se verifica la marca de cierre `-- Dump completed on` en los últimos 200 bytes del flujo, igual que `volcar_y_cifrar`
  (`lib-respaldo.sh:243-257`, `cierre_valido` `:56-60`), pero con un FIFO y un `tail` en segundo plano al que se espera
  con `wait` (sin carrera con la sustitución de proceso). El SQL completo nunca toca el disco sin cifrar: solo los 200
  bytes de cola, que el `trap` borra;
- `CLAVE_AGE` es la clave **pública** literal de `plataforma-graneros/deploy/respaldos/lib-respaldo.sh:7`
  (`age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn`), con un comentario que diga de dónde sale;
- se escribe a `<destino>.parcial` (con `age -o`, **nunca** con `>`), y solo si todo salió bien se mueve a
  `respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age`;
- si el volcado, gzip o age fallan, si falta la marca de cierre, o si el `.parcial` pesa menos de 512 bytes, el
  DESPLIEGUE FALLA con `::error::` y no queda ningún archivo (el `trap` del subshell borra `.parcial`, `.fifo` y `.cola`). **No existe ningún camino en claro ni con
  warning.** No se descifra en el VPS: la clave privada no está ahí, y así debe seguir;
- permisos `600` del archivo final (los mismos que hoy, `ci-cd.yml:864`; nadie lee por grupo), carpeta `700`;
- retención: se conservan las **7 últimas** copias del sistema (política vigente de este repo), contando los
  `siredic-*.sql.gz.age` nuevos y los heredados `siredic-*.sql` / `siredic-*.sql.enc`, que así salen solos;
- se elimina toda dependencia de `RESPALDO_CLAVE` y `openssl` en el workflow y en el README;
- el aviso de restauración manual del rollback y el README remiten a `plataforma-graneros/docs/RESPALDOS.md`
  (`restaurar-graneros.sh app-inclusion --archivo …`, desde el equipo, con la clave privada que nunca va al VPS).

`age` está en `/usr/local/bin/age` y `gzip` en `/usr/bin/gzip` en el VPS (verificado por el coordinador para el
runner de seguridad-graneros; el runner `[self-hosted, vps]` de este repo es el mismo host). gzip y age corren en el
host; `mariadb-dump` sigue dentro del contenedor `db`.

## Diagnóstico (archivo:línea)

Líneas sobre `origin/develop` `2be9fde` (el pedido citaba `:751-771`; el bloque real está más abajo).

- `.github/workflows/ci-cd.yml:660` `set -euo pipefail` y `:668` `umask 077` al principio del `run:` del paso
  «Deploy on VPS» (`:649`), job `deploy` (`:605`, `runs-on: [self-hosted, vps]` `:613`).
- `.github/workflows/ci-cd.yml:751-767` (comentario de cabecera `:751` hasta la línea en blanco `:767`): lectura de
  `RESPALDO_CLAVE` desde el `.env` (`sed -n 's/^RESPALDO_CLAVE=//p'`), quitado de comillas, `export` y `::add-mask::`.
  Desaparece entero.
- `.github/workflows/ci-cd.yml:776`: `DESTINO=""` declarado antes (el rollback `:1032` y el resumen `:1063` lo leen
  con `${DESTINO:-…}`). Se mantiene; el bloque nuevo le asigna el nombre `.sql.gz.age` en el shell principal.
- `.github/workflows/ci-cd.yml:805-871`: bloque «2. Respaldo ANTES de tocar nada». `:807` comentario «se cifra si
  existe RESPALDO_CLAVE»; `:819-824` `volcado_integro` (cabecera/cierre); `:832-836` `TEMPORAL=respaldos/.tmp-*.sql`
  **en claro** + `trap limpiar_temporales EXIT` del script principal; `:841` `docker compose exec -T db … mariadb-dump
  … > "$TEMPORAL"`; `:848-858` rama openssl; `:859-863` **rama en claro** (`::warning::Sin secret RESPALDO_CLAVE` +
  `cp "$TEMPORAL" "$DESTINO"`); `:864` `chmod 600`; `:868-870` retención de 7 por conteo; `:871` `echo "respaldo: …"`.
- `.github/workflows/ci-cd.yml:1032`: aviso «Restaurar la base es un paso MANUAL con el respaldo de esta corrida
  (${DESTINO:-…}); el procedimiento está en el README…».
- `.github/workflows/ci-cd.yml:835-836`: los únicos `trap` del script; al quitarlos no queda ningún trap principal.
- `.gitignore:96` ya ignora `/respaldos/`.
- `README.md:138-142` (paso 3 del despliegue: «cifrado con la RESPALDO_CLAVE… Si esa clave no está, el respaldo se
  hace igual, en claro»), `README.md:260-291` (restauración con `openssl enc -d … RESPALDO_CLAVE`, el recuadro
  «La clave del respaldo vive SOLO en SOPS» y la lista de variables que nombra `RESPALDO_CLAVE`).
- Tests que fijan el formato viejo (se reemplazan, no se relajan): `tests/Feature/Seguridad/DespliegueConRespaldoTest.php`
  `:38-45` (exige `openssl enc … RESPALDO_CLAVE` y `chmod 600`), `:47-56` (exige `-- Dump completed on` y `openssl enc -d`),
  `:105-113` (exige la lectura de `RESPALDO_CLAVE` y su `add-mask`), `:150-157` (README «La clave del respaldo vive SOLO
  en SOPS»). Los demás tests del archivo (orden respaldo→migración por `strpos('mariadb-dump')`, `docker compose up -d db`
  antes del respaldo, compuerta de migraciones) siguen valiendo sin cambios.
- `plataforma-graneros/deploy/respaldos/islas.conf:9`: este sistema es la isla `app-inclusion`
  (`restaurar-graneros.sh app-inclusion --archivo <archivo>.sql.gz.age`, `plataforma-graneros/docs/RESPALDOS.md:70-85`).
- `ci-cd.yml:841` vuelca hoy UNA base sin `--databases` (sin `CREATE DATABASE`/`USE`). Con el README viejo funcionaba
  porque restauraba con `mariadb -uroot "$MARIADB_DATABASE"`; con `restaurar-graneros.sh:231` (`mariadb -uroot` a
  secas) daría `ERROR 1046 No database selected`. Por eso el bloque nuevo usa `--add-drop-database --databases`: la
  restauración deja la base exactamente como estaba antes de migrar (borra tablas que la migración fallida creó).
- **Verificación de integridad:** `volcado_integro` (que leía el volcado en claro en disco) se reemplaza por la
  verificación de cola en flujo de `lib-respaldo.sh:243-257`, más `pipefail` (un OOM-kill o una conexión caída salen
  ≠ 0) y el piso de 512 bytes. Un `mariadb-dump` que sale 0 con el volcado truncado lo ataja la marca de cierre, no
  recién `restaurar-graneros.sh:144` cuando ya es tarde.
- `vars.RUTA_DESPLIEGUE` de este repo vale `/srv/app-inclusion/repo` (leído con `gh variable get`): los respaldos
  previos quedan en `/srv/app-inclusion/repo/respaldos/`, distinto de la carpeta del nocturno
  (`/srv/app-inclusion/respaldos/`, `RESPALDOS.md:82`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de una tubería de shell dentro de un paso de
  workflow (volcado → compresión → cifrado → renombre atómico). No hay jerarquía de tipos ni variantes que
  intercambiar; un patrón solo agregaría indirección a un bloque de 40 líneas.

## Tarea 1: el respaldo previo se cifra con age y no queda camino en claro

Antes de cualquier comando de este plan: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Archivos que se tocan: `.github/workflows/ci-cd.yml`, `README.md`, `CHANGELOG.md`,
`tests/Unit/RespaldoPrevioCifradoTest.php` (nuevo), `tests/Feature/Seguridad/DespliegueConRespaldoTest.php`. Nada más.

Preparación: **ya hecha por el arquitecto**. `vendor/` es copia real (no enlace) del de
`/home/cesar/ai-worktrees/disc-shared-1273`, cuyo `composer.lock` tiene el mismo `content-hash` que esta rama
(`6c18adce…`). El `vendor` del clon principal NO sirve (está en un commit viejo, sin `spatie/laravel-passkeys`, y el
`tests/bootstrap.php` arranca Laravel hasta para los Unit). `vendor/` está en `.gitignore`. Correr tests de Feature
crea un `graneros_test` (SQLite) en la raíz: no se commitea (el `commit --only` ya lo deja fuera) y se borra al final.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Unit/RespaldoPrevioCifradoTest.php` (Unit: no arranca Laravel ni base de datos):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

/**
 * El respaldo previo a migrar del job «deploy» se escribe SIEMPRE cifrado con
 * age, igual que el respaldo nocturno de plataforma-graneros
 * (deploy/respaldos/lib-respaldo.sh): mariadb-dump | gzip | age -r <clave pública>.
 * La base guarda datos de SALUD (Ley 21.719). Antes, sin RESPALDO_CLAVE en el
 * .env, el volcado quedaba EN CLARO en el VPS con un simple warning.
 *
 * Se ejecuta el bash real del bloque, delimitado en el workflow por
 * «# --- respaldo previo: inicio ---» y «# --- respaldo previo: fin ---», con
 * `docker`, `mariadb-dump` y `age` falsos en el PATH (sin Docker, sin red y sin
 * la clave privada, que nunca está en el VPS).
 */
const RESPALDO_CIFRADO_WORKFLOW = '.github/workflows/ci-cd.yml';

const RESPALDO_CIFRADO_PREFIJO = 'siredic';

// Clave PÚBLICA de age: la CLAVE_AGE de plataforma-graneros/deploy/respaldos/lib-respaldo.sh.
const RESPALDO_CIFRADO_CLAVE = 'age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn';

const RESPALDO_CIFRADO_CENTINELA = 'VECINO-CENTINELA-SIN-CIFRAR';

const RESPALDO_CIFRADO_INICIO = '# --- respaldo previo: inicio ---';

const RESPALDO_CIFRADO_FIN = '# --- respaldo previo: fin ---';

// Copias que conserva la retención (política vigente del repo: las 7 últimas).
const RESPALDO_CIFRADO_CONSERVA = 7;

// El script es bash (corre en el runner del VPS). Si el entorno no trae bash o
// gzip se omiten los de comportamiento; en el CI corren.
function respaldoCifradoSinBash(): bool
{
    return (new Process(['sh', '-c', 'command -v bash && command -v gzip']))->run() !== 0;
}

function respaldoCifradoWorkflow(): string
{
    return (string) file_get_contents(dirname(__DIR__, 2).'/'.RESPALDO_CIFRADO_WORKFLOW);
}

/** Las líneas del bloque delimitado, marcas incluidas ('' si no está). */
function respaldoCifradoBloque(): string
{
    $bloque = [];
    $dentro = false;
    foreach (explode("\n", respaldoCifradoWorkflow()) as $linea) {
        if (str_contains($linea, RESPALDO_CIFRADO_INICIO)) {
            $dentro = true;
        }
        if ($dentro) {
            $bloque[] = $linea;
        }
        if ($dentro && str_contains($linea, RESPALDO_CIFRADO_FIN)) {
            return implode("\n", $bloque)."\n";
        }
    }

    return '';
}

/** El bloque sin comentarios de línea completa ni comentarios finales « #…». */
function respaldoCifradoBloqueSinComentarios(): string
{
    $salida = [];
    foreach (explode("\n", respaldoCifradoBloque()) as $linea) {
        if (preg_match('/^\s*#/', $linea) === 1) {
            continue;
        }
        $salida[] = (string) preg_replace('/\s#.*$/', '', $linea);
    }

    return implode("\n", $salida);
}

/**
 * Las líneas `set -euo pipefail` y `umask 077` del `run:` del paso «Deploy on
 * VPS» que están ANTES del bloque ('' si el paso o el bloque no están).
 */
function respaldoCifradoPreambulo(): string
{
    $flujo = respaldoCifradoWorkflow();
    $paso = strpos($flujo, '- name: Deploy on VPS');
    $inicio = strpos($flujo, RESPALDO_CIFRADO_INICIO);
    if ($paso === false || $inicio === false || $paso > $inicio) {
        return '';
    }
    $lineas = array_values(array_filter(
        array_map('trim', explode("\n", substr($flujo, $paso, $inicio - $paso))),
        fn (string $l): bool => in_array($l, ['set -euo pipefail', 'umask 077'], true),
    ));

    return $lineas === [] ? '' : implode("\n", $lineas)."\n";
}

/**
 * Corre el bloque con dobles en un directorio temporal.
 *
 * @param  'ok'|'vacio'|'falla'|'truncado'|'minimo'  $modoDump
 * @param  'ok'|'falla'|'ausente'  $modoAge  «ausente»: sin doble de age y PATH solo con /usr/bin:/bin
 * @param  bool  $sembrar  deja antes respaldos viejos (cifrados y heredados) y uno ajeno
 * @return array{codigo: int, salida: string, bitacora: string, clave: string, respaldos: string, dir: string}
 */
function respaldoCifradoCorrer(string $modoDump = 'ok', string $modoAge = 'ok', bool $sembrar = false): array
{
    $bloque = respaldoCifradoBloque();
    if ($bloque === '') {
        throw new RuntimeException('faltan las marcas «'.RESPALDO_CIFRADO_INICIO.'» / «'.RESPALDO_CIFRADO_FIN.'» en '.RESPALDO_CIFRADO_WORKFLOW);
    }

    $dir = sys_get_temp_dir().'/respaldo-cifrado-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    $trabajo = "$dir/trabajo";
    mkdir($bin, 0777, true);
    mkdir($trabajo, 0777, true);
    $respaldos = "$trabajo/respaldos";

    // El preámbulo sale del paso REAL («Deploy on VPS»), no se escribe a mano: si
    // alguien borra su `set -euo pipefail`, el subshell que falla ya no corta el
    // script y los casos de fallo se ponen rojos.
    file_put_contents("$dir/respaldo.sh", respaldoCifradoPreambulo().$bloque."echo \"DESTINO_FINAL=\$DESTINO\"\n");

    // docker: `compose exec … sh -c '<cmd>'` corre <cmd> en este mismo equipo,
    // donde `mariadb-dump` es el doble de abajo.
    file_put_contents("$bin/docker", <<<'SH'
#!/usr/bin/env bash
echo "docker $*" >> "$BITACORA"
if [[ " $* " == *" exec "* ]]; then
  cmd=""; prev=""
  for a in "$@"; do [ "$prev" = "-c" ] && cmd="$a"; prev="$a"; done
  [ -n "$cmd" ] || exit 0
  MARIADB_ROOT_PASSWORD=falsa MARIADB_DATABASE=muni exec sh -c "$cmd"
fi
exit 0
SH);
    // mariadb-dump: 6 KB incompresibles para superar el piso de tamaño; «falla»
    // escribe la mitad con el dato personal y sale 2; «truncado» sale 0, pasa el
    // piso de tamaño, pero no escribe la marca de cierre; «minimo» trae cabecera
    // y cierre pero queda bajo el piso de 512 bytes.
    file_put_contents("$bin/mariadb-dump", <<<'SH'
#!/usr/bin/env bash
echo "mariadb-dump $*" >> "$BITACORA"
case "${MODO_DUMP:-ok}" in
  vacio) exit 0 ;;
  falla) echo '-- MariaDB dump 10.11'; echo "INSERT INTO vecinos VALUES ('$CENTINELA');"; exit 2 ;;
  minimo) echo '-- MariaDB dump 10.11'; echo '-- Dump completed on 2026-12-06 12:00:00'; exit 0 ;;
esac
echo '-- MariaDB dump 10.11'
echo "INSERT INTO vecinos VALUES ('$CENTINELA');"
head -c 6000 /dev/urandom | base64
[ "${MODO_DUMP:-ok}" = truncado ] && exit 0
echo '-- Dump completed on 2026-12-06 12:00:00'
SH);
    // age: exige -r y escribe una cabecera de age más lo que recibe, a -o o a stdout.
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
echo "$r" > "$CLAVE_RECIBIDA"
[ -n "$o" ] && exec > "$o"
printf 'age-encryption.org/v1\n-> X25519 falso\n---\n'
cat
SH);
    // openssl: si el bloque lo llamara, queda en la bitácora (no debe).
    file_put_contents("$bin/openssl", "#!/usr/bin/env bash\necho \"openssl \$*\" >> \"\$BITACORA\"\nexit 1\n");
    foreach (['docker', 'mariadb-dump', 'age', 'openssl'] as $falso) {
        chmod("$bin/$falso", 0755);
    }
    if ($modoAge === 'ausente') {
        unlink("$bin/age");
    }

    if ($sembrar) {
        mkdir($respaldos, 0700, true);
        $base = (int) strtotime('2020-01-01 00:00:00');
        // Heredados del formato anterior, los más viejos.
        touch("$respaldos/".RESPALDO_CIFRADO_PREFIJO.'-20190101-000000.sql', $base - 7200);
        touch("$respaldos/".RESPALDO_CIFRADO_PREFIJO.'-20190101-000001.sql.enc', $base - 3600);
        // Ocho cifrados, uno por minuto.
        for ($i = 1; $i <= 8; $i++) {
            touch(sprintf('%s/%s-20200101-00%02d00.sql.gz.age', $respaldos, RESPALDO_CIFRADO_PREFIJO, $i), $base + 60 * $i);
        }
        // De otro sistema: la retención no lo toca.
        touch("$respaldos/otro-sistema-20190101-000000.sql.gz.age", $base - 7200);
    }

    $proceso = new Process(['bash', "$dir/respaldo.sh"], $trabajo, [
        'PATH' => $modoAge === 'ausente' ? "$bin:/usr/bin:/bin" : "$bin:".getenv('PATH'),
        'HOME' => $dir,
        'BITACORA' => "$dir/bitacora",
        'CLAVE_RECIBIDA' => "$dir/clave-recibida",
        'CENTINELA' => RESPALDO_CIFRADO_CENTINELA,
        'MODO_DUMP' => $modoDump,
        'MODO_AGE' => $modoAge,
        // Si el bloque todavía leyera la clave simétrica, que la encuentre vacía.
        'RESPALDO_CLAVE' => '',
    ]);
    $proceso->setTimeout(60)->run();

    $leer = fn (string $ruta): string => is_file($ruta) ? (string) file_get_contents($ruta) : '';

    return [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'bitacora' => $leer("$dir/bitacora"),
        'clave' => trim($leer("$dir/clave-recibida")),
        'respaldos' => $respaldos,
        'dir' => $dir,
    ];
}

/** @return list<string> nombres de archivo (sin ruta) bajo $dir, ordenados */
function respaldoCifradoArchivos(string $dir): array
{
    if (! is_dir($dir)) {
        return [];
    }
    $nombres = array_values(array_filter(scandir($dir) ?: [], fn (string $n): bool => is_file("$dir/$n")));
    sort($nombres);

    return $nombres;
}

/** Ningún .sql/.sql.gz/.parcial/.cola/.fifo/.tmp nuevo y el dato personal ilegible en toda la carpeta. */
function respaldoCifradoSinNadaEnClaro(string $dir): void
{
    $nombres = is_dir($dir) ? array_values(array_diff(scandir($dir) ?: [], ['.', '..'])) : [];
    foreach ($nombres as $nombre) {
        expect($nombre)->not->toMatch('/(\.(sql|sql\.gz|sql\.enc|parcial|cola|fifo|dec)$|^\.tmp-)/', "quedó en claro o a medias: $nombre");
    }
    foreach (respaldoCifradoArchivos($dir) as $nombre) {
        expect($nombre)->not->toMatch('/(\.(sql|sql\.gz|sql\.enc|parcial|cola|fifo|dec)$|^\.tmp-)/', "quedó en claro o a medias: $nombre")
            ->and((string) file_get_contents("$dir/$nombre"))->not->toContain(RESPALDO_CIFRADO_CENTINELA);
    }
}

function respaldoCifradoLimpiar(string $dir): void
{
    (new Process(['rm', '-rf', $dir]))->run();
}

it('el bloque de respaldo previo está delimitado una sola vez y contiene el volcado', function (): void {
    $flujo = respaldoCifradoWorkflow();

    expect(substr_count($flujo, RESPALDO_CIFRADO_INICIO))->toBe(1)
        ->and(substr_count($flujo, RESPALDO_CIFRADO_FIN))->toBe(1)
        ->and(respaldoCifradoBloque())->toContain('mariadb-dump -u')
        ->and(respaldoCifradoBloque())->toContain('MYSQL_PWD=');
});

it('el paso «Deploy on VPS» fija set -euo pipefail y umask 077 antes del respaldo', function (): void {
    // Sin el set -e del paso real, un subshell de respaldo que falla no corta el despliegue.
    expect(respaldoCifradoPreambulo())->toContain("set -euo pipefail\n")
        ->and(respaldoCifradoPreambulo())->toContain("umask 077\n");
});

it('(a) ningún volcado se escribe a un archivo que no termine en .age', function (): void {
    $flujo = respaldoCifradoWorkflow();

    // Ni nombres de respaldo .sql ni redirecciones a .sql/.sql.gz en todo el workflow.
    expect($flujo)->not->toMatch('/=\s*"[^"\n]*\.sql"/')
        ->and($flujo)->not->toMatch('/>\s*"[^"\n]*\.sql(\.gz)?"/')
        ->and($flujo)->not->toMatch('/>\s*[^"\s&]+\.sql(\.gz)?(\s|$)/m')
        ->and($flujo)->not->toMatch('/>\s*"\$TEMPORAL"/');

    // El único mariadb-dump que escribe está dentro del bloque.
    $fuera = str_replace(respaldoCifradoBloque(), '', $flujo);
    expect($fuera)->not->toContain('mariadb-dump -u');

    // Dentro del bloque no hay NINGUNA redirección de salida a archivo (salvo
    // /dev/null y la cola de 200 bytes que verifica el cierre): el cifrado
    // escribe con «age -o», nunca con «>».
    $redirecciones = array_filter(
        explode("\n", respaldoCifradoBloqueSinComentarios()),
        fn (string $l): bool => preg_match('/(^|[^0-9&<>-])>\s*[^&\s]/', $l) === 1
            && preg_match('/>\s*\/dev\/null/', $l) !== 1
            && trim($l) !== 'tail -c 200 < "$FIFO" > "$COLA" &',
    );
    expect(array_values($redirecciones))->toBe([]);
});

it('(b) la tubería usa pipefail, gzip y age -r con la clave pública del respaldo nocturno', function (): void {
    $bloque = respaldoCifradoBloqueSinComentarios();

    expect($bloque)->toMatch('/set -[a-z]*o pipefail/')
        ->and($bloque)->toMatch('/\|\s*gzip(\s|$)/')
        ->and($bloque)->toMatch('/\|\s*age -r "\$CLAVE_AGE" -o "\$PARCIAL"/')
        ->and($bloque)->toContain('CLAVE_AGE="'.RESPALDO_CIFRADO_CLAVE.'"')
        // El comentario dice de dónde sale la clave.
        ->and(respaldoCifradoBloque())->toContain('lib-respaldo.sh');
});

it('(b) el volcado trae CREATE DATABASE y se verifica su cierre en el flujo', function (): void {
    $bloque = respaldoCifradoBloqueSinComentarios();

    // restaurar-graneros.sh carga con «mariadb -uroot» sin nombrar la base.
    expect($bloque)->toContain('--add-drop-database --databases "$MARIADB_DATABASE"')
        // La cola sale del flujo por un FIFO; se espera al tail antes de leerla.
        ->and($bloque)->toMatch('/\|\s*tee "\$FIFO"/')
        ->and($bloque)->toContain('wait "$PID_COLA"')
        ->and($bloque)->toContain("grep -qF -- '-- Dump completed on' \"\$COLA\"");
});

it('(b) no queda ningún camino en claro: ni RESPALDO_CLAVE, ni openssl, ni el warning de «SIN cifrar»', function (): void {
    $flujo = respaldoCifradoWorkflow();

    expect($flujo)->not->toContain('RESPALDO_CLAVE')
        ->and($flujo)->not->toContain('openssl enc')
        ->and($flujo)->not->toContain('SIN cifrar')
        ->and($flujo)->not->toContain('cp "$TEMPORAL"');
});

it('(c) la retención conserva las 7 últimas copias del sistema, cifradas o heredadas', function (): void {
    expect(respaldoCifradoBloqueSinComentarios())
        ->toMatch('/find respaldos -maxdepth 1 [^\n]*-name \''.RESPALDO_CIFRADO_PREFIJO.'-\*\.sql\.gz\.age\'/')
        ->toContain('tail -n +'.(RESPALDO_CIFRADO_CONSERVA + 1).' | xargs -r rm -f');
});

it('(d) un respaldo sano deja solo un .sql.gz.age en 600, sin nada en claro', function (): void {
    $r = respaldoCifradoCorrer();
    try {
        $archivos = respaldoCifradoArchivos($r['respaldos']);

        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($archivos)->toHaveCount(1)
            ->and($archivos[0])->toMatch('/^'.RESPALDO_CIFRADO_PREFIJO.'-\d{8}-\d{6}\.sql\.gz\.age$/')
            ->and($r['salida'])->toContain('DESTINO_FINAL=respaldos/'.$archivos[0])
            ->and(decoct(fileperms($r['respaldos'].'/'.$archivos[0]) & 0777))->toBe('600')
            ->and(decoct(fileperms($r['respaldos']) & 0777))->toBe('700')
            ->and(substr((string) file_get_contents($r['respaldos'].'/'.$archivos[0]), 0, 21))->toBe('age-encryption.org/v1')
            ->and($r['bitacora'])->toMatch('/^mariadb-dump .*--single-transaction/m')
            ->and($r['bitacora'])->toMatch('/^mariadb-dump .*--add-drop-database --databases muni$/m')
            ->and($r['bitacora'])->not->toContain('openssl')
            ->and($r['clave'])->toBe(RESPALDO_CIFRADO_CLAVE);
        respaldoCifradoSinNadaEnClaro($r['respaldos']);
    } finally {
        respaldoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => respaldoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('(d) corta el despliegue y no deja archivo si falla el volcado, sale vacío, truncado o bajo el piso, o falla o falta age', function (string $modoDump, string $modoAge, string $motivo): void {
    if ($modoAge === 'ausente' && (is_file('/usr/bin/age') || is_file('/bin/age'))) {
        $this->markTestSkipped('este equipo trae age en /usr/bin o /bin: no se puede simular su ausencia');
    }
    $r = respaldoCifradoCorrer($modoDump, $modoAge);
    try {
        expect($r['codigo'])->not->toBe(0, "salió 0 con dump=$modoDump age=$modoAge")
            ->and($r['salida'])->toContain('::error::')
            // Cada camino de fallo dice POR QUÉ no se desplegó.
            ->and($r['salida'])->toContain($motivo)
            ->and($r['salida'])->not->toContain('DESTINO_FINAL=')
            ->and(respaldoCifradoArchivos($r['respaldos']))->toBe([]);
        respaldoCifradoSinNadaEnClaro($r['respaldos']);
    } finally {
        respaldoCifradoLimpiar($r['dir']);
    }
})->with([
    'mariadb-dump falla a mitad' => ['falla', 'ok', 'Falló el respaldo cifrado'],
    'el volcado sale vacío' => ['vacio', 'ok', 'truncado'],
    'el volcado sale 0 pero truncado (sin marca de cierre)' => ['truncado', 'ok', 'truncado'],
    'el volcado trae cierre pero pesa menos de 512 bytes' => ['minimo', 'ok', 'bytes'],
    'age falla' => ['ok', 'falla', 'Falló el respaldo cifrado'],
    'falta age en el runner' => ['ok', 'ausente', 'Falta «age»'],
])->skip(fn (): bool => respaldoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('(c) la retención deja las 7 copias más nuevas del sistema y no toca las ajenas', function (): void {
    $r = respaldoCifradoCorrer(sembrar: true);
    try {
        $archivos = respaldoCifradoArchivos($r['respaldos']);
        $propios = array_values(array_filter($archivos, fn (string $n): bool => str_starts_with($n, RESPALDO_CIFRADO_PREFIJO.'-')));

        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and($propios)->toHaveCount(RESPALDO_CIFRADO_CONSERVA)
            // Los heredados (en claro y openssl) eran los más viejos: salen.
            ->and($archivos)->not->toContain(RESPALDO_CIFRADO_PREFIJO.'-20190101-000000.sql')
            ->and($archivos)->not->toContain(RESPALDO_CIFRADO_PREFIJO.'-20190101-000001.sql.enc')
            // De los 8 cifrados sembrados quedan los 6 más nuevos, más el de esta corrida.
            ->and($archivos)->not->toContain(RESPALDO_CIFRADO_PREFIJO.'-20200101-000100.sql.gz.age')
            ->and($archivos)->not->toContain(RESPALDO_CIFRADO_PREFIJO.'-20200101-000200.sql.gz.age')
            ->and($archivos)->toContain(RESPALDO_CIFRADO_PREFIJO.'-20200101-000300.sql.gz.age')
            ->and($archivos)->toContain(RESPALDO_CIFRADO_PREFIJO.'-20200101-000800.sql.gz.age')
            ->and($archivos)->toContain('otro-sistema-20190101-000000.sql.gz.age');
    } finally {
        respaldoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => respaldoCifradoSinBash(), 'sin bash o gzip en este entorno');

it('el aviso de restauración manual remite a dónde se descifra el respaldo', function (): void {
    preg_match_all('/^.*Restaurar la base es.*$/mi', respaldoCifradoWorkflow(), $m);

    expect($m[0])->not->toBeEmpty();
    foreach ($m[0] as $linea) {
        expect($linea)->toContain('cifrado')
            ->and($linea)->toContain('plataforma-graneros/docs/RESPALDOS.md');
    }
});

it('el README ya no documenta la clave simétrica ni el respaldo en claro', function (): void {
    $readme = (string) file_get_contents(dirname(__DIR__, 2).'/README.md');

    expect($readme)->not->toContain('RESPALDO_CLAVE')
        ->and($readme)->not->toContain('openssl enc -d')
        ->and($readme)->toContain('.sql.gz.age')
        ->and($readme)->toContain('plataforma-graneros/docs/RESPALDOS.md')
        ->and($readme)->toContain('restaurar-graneros.sh app-inclusion');
});

it('la carpeta respaldos/ del checkout nunca se versiona', function (): void {
    $lineas = array_map('trim', file(dirname(__DIR__, 2).'/.gitignore') ?: []);

    expect(array_values(array_intersect(['/respaldos/', 'respaldos/', '/respaldos'], $lineas)))->not->toBeEmpty();
});
```

Rojo antes de tocar el workflow (sobre `2be9fde` se esperan 18 casos: 17 fallos y solo «la carpeta respaldos/» en
verde; con la implementación de abajo pasan los 18. El caso «falta age» se salta si el equipo trae `age` en `/usr/bin`
o `/bin`. La r1 se probó con Pest. La tubería con FIFO de la r2 se probó aparte en bash con dobles: sano → solo el
`.age`; truncado, volcado que falla y age que falla → código 1, sin restos ni cuelgue. La r3 no se volvió a correr):

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 --rojo './vendor/bin/pest tests/Unit/RespaldoPrevioCifradoTest.php'
```

### Implementación exigida

**1. Quitar la clave simétrica.** En `.github/workflows/ci-cd.yml` borrar entero el bloque de `:751-767` (guiarse por
el texto, no por el número), desde `# ── La clave del respaldo sale del MISMO .env, no de un secret ───────` hasta
`[ -z "$RESPALDO_CLAVE" ] || echo "::add-mask::$RESPALDO_CLAVE"` inclusive, más la línea en blanco que lo sigue, para no
dejar dos seguidas. `DESTINO=""` de `:776` se queda.

**2. Reemplazar el respaldo.** Reemplazar `:805-871` (desde `# ── 2. Respaldo ANTES de tocar nada ───…` hasta
`echo "respaldo: $DESTINO ($(du -h "$DESTINO" | cut -f1))"` inclusive) por este bloque, **tal cual** (misma sangría de
10 espacios que el resto del `run:`; cada marca aparece una sola vez en el archivo):

```bash
          # --- respaldo previo: inicio ---
          # ── 2. Respaldo ANTES de tocar nada ──────────────────────────────────
          # La base guarda datos de SALUD de vecinos (Ley 21.719): el volcado sale
          # SIEMPRE cifrado con age, en 600 dentro de una carpeta 700. No hay
          # camino en claro: si el volcado o el cifrado fallan, no se despliega.
          # La contraseña viaja por MYSQL_PWD y no por -p, que se ve en `ps`.
          # Clave PÚBLICA de age (cifra, no descifra): la misma CLAVE_AGE de
          # plataforma-graneros/deploy/respaldos/lib-respaldo.sh. La privada NO
          # está en el VPS: el respaldo no se puede abrir acá, y así debe ser.
          # Se restaura desde el equipo: plataforma-graneros/docs/RESPALDOS.md.
          CLAVE_AGE="age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn"
          echo "== respaldo de la base de datos (cifrado con age) =="
          # Cada isla tiene su runner y su PATH: si falta una herramienta, que el
          # log diga cuál, en vez del error genérico de la tubería.
          for b in age gzip mkfifo; do
              command -v "$b" >/dev/null || { echo "::error::Falta «$b» en el runner del VPS: sin él no hay respaldo cifrado. No se despliega."; exit 1; }
          done
          mkdir -p respaldos
          chmod 700 respaldos
          # Restos de una corrida que murió de un SIGKILL: los .tmp-* son volcados
          # EN CLARO del formato anterior; los .parcial, cifrados a medias; los
          # .cola y .fifo, la verificación de cierre.
          find respaldos -maxdepth 1 \( -name '.tmp-*' -o -name 'siredic-*.parcial' -o -name 'siredic-*.cola' -o -name 'siredic-*.fifo' \) -mmin +60 -delete || true
          # DESTINO se asigna en el shell principal: el rollback y el resumen lo leen.
          DESTINO="respaldos/siredic-$(date +%Y%m%d-%H%M%S).sql.gz.age"
          (
              set -euo pipefail
              umask 077
              PARCIAL="${DESTINO}.parcial"
              FIFO="${DESTINO}.fifo"
              COLA="${DESTINO}.cola"
              trap 'rm -f "$PARCIAL" "$FIFO" "$COLA"' EXIT
              # Cola del volcado (200 bytes, solo la marca de cierre), igual que
              # volcar_y_cifrar de lib-respaldo.sh pero con FIFO y `wait`: el SQL
              # completo nunca toca el disco sin cifrar.
              mkfifo "$FIFO"
              tail -c 200 < "$FIFO" > "$COLA" &
              PID_COLA=$!
              # pipefail: si mariadb-dump muere a mitad (OOM, conexión caída),
              # `docker compose exec` devuelve su código y la tubería falla aunque
              # gzip y age hayan cerrado bien. --databases trae CREATE DATABASE y
              # USE: restaurar-graneros.sh carga con `mariadb -uroot` sin base.
              if ! docker compose exec -T db sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot --single-transaction --routines --events --add-drop-database --databases "$MARIADB_DATABASE"' \
                   | tee "$FIFO" \
                   | gzip -6 \
                   | age -r "$CLAVE_AGE" -o "$PARCIAL"; then
                  wait "$PID_COLA" || true
                  echo "::error::Falló el respaldo cifrado previo a migrar: no se despliega."
                  exit 1
              fi
              if ! wait "$PID_COLA"; then
                  echo "::error::No se pudo leer la cola del volcado. No se despliega."
                  exit 1
              fi
              # Un mariadb-dump que sale 0 con el volcado cortado no trae el cierre.
              if ! grep -qF -- '-- Dump completed on' "$COLA"; then
                  echo "::error::El volcado salió truncado (sin «-- Dump completed on»). No se despliega."
                  exit 1
              fi
              # Por debajo de 512 bytes solo hay cabecera de age y un gzip vacío
              # (el mismo piso de lib-respaldo.sh para MariaDB).
              TAMANO="$(stat -c %s "$PARCIAL" 2>/dev/null || echo 0)"
              if [ "$TAMANO" -lt 512 ]; then
                  echo "::error::El respaldo cifrado pesa ${TAMANO} bytes: el volcado salió vacío. No se despliega."
                  exit 1
              fi
              chmod 600 "$PARCIAL"
              mv "$PARCIAL" "$DESTINO"
          )
          # Retención: recién ACÁ, con el respaldo de esta vuelta ya escrito. Podar
          # antes deja al sistema sin copias si este volcado falla. Se conservan
          # las 7 últimas; los heredados (.sql en claro y .sql.enc de openssl)
          # entran a la misma cuenta y van saliendo solos.
          find respaldos -maxdepth 1 \( -name 'siredic-*.sql.gz.age' -o -name 'siredic-*.sql' -o -name 'siredic-*.sql.enc' \) -printf '%T@ %p\n' \
            | sort -rn | cut -d' ' -f2- | tail -n +8 | xargs -r rm -f
          echo "respaldo: $DESTINO ($(du -h "$DESTINO" | cut -f1))"
          # --- respaldo previo: fin ---
```

Reglas del bloque: ninguna redirección `>` a archivo salvo `>/dev/null`, `2>/dev/null` y la línea exacta
`tail -c 200 < "$FIFO" > "$COLA" &` (no usar `tee >(…)`: la sustitución de proceso no se puede esperar con `wait`
desde fuera de la tubería y deja una carrera al leer la cola); ningún comentario ni `echo` con el carácter
`>` (por eso el anuncio es `== … ==` y no el `==> …` del resto del script: el test lo leería como redirección);
el subshell `( … )` va como comando suelto (no dentro de `if`, `||` ni `&&`) para que su fallo corte el paso con el
`set -euo pipefail` del script. No volver a poner un `trap … EXIT` en el script principal.

**3. Aviso del rollback** (`:1032`): reemplazar
`Restaurar la base es un paso MANUAL con el respaldo de esta corrida (${DESTINO:-(no se generó)}); el procedimiento está en el README, «Despliegue» → «Volver atrás a mano»."`
por
`Restaurar la base es un paso MANUAL con el respaldo cifrado de esta corrida (${DESTINO:-(no se generó)}), que se descifra FUERA del VPS: ver plataforma-graneros/docs/RESPALDOS.md (isla app-inclusion)."`

**4. README.**

- `README.md:138-142` (paso 3) se reemplaza por:

```markdown
3. **Respalda la base** antes de tocar nada: `mariadb-dump | gzip | age` a
   `respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age`, cifrado con la clave **pública** del
   respaldo nocturno de plataforma-graneros, `600` y con retención de las 7 últimas
   copias. Si el volcado o el cifrado fallan, o el volcado sale vacío o truncado (sin
   su marca de cierre), **no se despliega**: no hay camino en claro (son datos de
   salud, Ley 21.719).
```

- `README.md:260-291`, desde `Restaurar un respaldo cifrado (el sistema se baja antes; …` hasta
  `de entorno cifrado en SOPS, no de GitHub Secrets.` inclusive (el bloque `bash` con `RESPALDO_CLAVE`/`openssl`,
  la nota del `case`, el recuadro «La clave del respaldo vive SOLO en SOPS» y el párrafo de variables), se reemplaza por:

```markdown
Restaurar un respaldo (el sistema se baja antes; restaurar sobre una app sirviendo
deja escrituras a medias). El respaldo previo a migrar se cifra con la clave
**pública** de age del respaldo nocturno: en el VPS no se puede abrir, porque la
privada nunca está ahí. Se restaura **desde el equipo**, con la VPN arriba, como
cualquier respaldo de la isla `app-inclusion` (procedimiento completo en
`plataforma-graneros/docs/RESPALDOS.md`):

    scp graneros:/srv/app-inclusion/repo/respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age .
    bash deploy/respaldos/restaurar-graneros.sh app-inclusion --archivo siredic-AAAAMMDD-HHMMSS.sql.gz.age

(desde el checkout de `plataforma-graneros`; `/srv/app-inclusion/repo` es el `RUTA_DESPLIEGUE`
de este sistema, no la carpeta del respaldo nocturno). Nunca copies la clave privada al VPS.

Variables y secretos que usa el job: `vars.RUTA_DESPLIEGUE` (checkout en el VPS),
`vars.APLICAR_MIGRACIONES` y el `GITHUB_TOKEN` del propio run para bajar la imagen de
GHCR. Todo lo demás —credenciales y `PUERTO_ISLA`— sale del archivo de entorno cifrado
en SOPS, no de GitHub Secrets.
```

  (Los comandos van con sangría de 4 espacios y no como bloque ```` ```bash ````: el test «los comandos del runbook
  llevan el override de producción» exige `COMPOSE_FILE` en todo bloque `bash` de «Despliegue» que nombre
  `docker compose`; este no lo nombra, pero así no queda en su alcance.) El test nuevo exige que en el README no quede
  ninguna mención de `RESPALDO_CLAVE` ni de `openssl enc -d`.

#### Test existente a actualizar (en la misma tarea, mismo commit)

`tests/Feature/Seguridad/DespliegueConRespaldoTest.php`. Reemplazos exactos; el resto del archivo no se toca.

(1) Reemplazar el test COMPLETO

```php
it('el deploy respalda la base cifrada antes de tocar la imagen', function () use ($ci): void {
    expect($ci())
        ->toContain('mariadb-dump')
        ->toContain('MYSQL_PWD=')
        ->toContain('openssl enc -aes-256-cbc -pbkdf2 -pass env:RESPALDO_CLAVE')
        ->toContain('chmod 600')
        ->toContain('tail -n +8 | xargs -r rm -f');
});
```

por

```php
it('el deploy respalda la base cifrada antes de tocar la imagen', function () use ($ci): void {
    expect($ci())
        ->toContain('mariadb-dump')
        ->toContain('MYSQL_PWD=')
        // Cifrado asimétrico con la clave pública del respaldo nocturno: la
        // privada no está en el VPS y no hay rama en claro.
        ->toContain('| age -r "$CLAVE_AGE" -o "$PARCIAL"')
        ->toContain('chmod 600 "$PARCIAL"')
        ->toContain('tail -n +8 | xargs -r rm -f')
        ->not->toContain('openssl enc');
});
```

(2) Reemplazar el test COMPLETO

```php
it('el respaldo se verifica de punta a punta antes de podar los anteriores', function () use ($ci): void {
    $yml = $ci();
    $posicionVerificacion = strpos($yml, '-- Dump completed on');
    $posicionPoda = strpos($yml, 'tail -n +8 | xargs -r rm -f');

    expect($yml)
        ->toContain('-- Dump completed on')          // volcado cortado a la mitad
        ->toContain('openssl enc -d')                // el cifrado descifra a algo íntegro
        ->and($posicionVerificacion)->toBeLessThan($posicionPoda);
});
```

por

```php
it('el respaldo se verifica de punta a punta antes de podar los anteriores', function () use ($ci): void {
    $yml = $ci();
    $posicionCierre = strpos($yml, "grep -qF -- '-- Dump completed on' \"\$COLA\"");
    $posicionPiso = strpos($yml, '"$TAMANO" -lt 512');
    $posicionRenombre = strpos($yml, 'mv "$PARCIAL" "$DESTINO"');
    $posicionPoda = strpos($yml, 'tail -n +8 | xargs -r rm -f');

    expect($yml)
        ->toContain('set -euo pipefail')             // mariadb-dump cortado a la mitad corta la tubería
        ->toContain('-- Dump completed on')          // volcado que sale 0 pero truncado
        ->toContain('"$TAMANO" -lt 512')             // volcado vacío
        ->and($posicionCierre)->toBeInt()
        ->and($posicionCierre)->toBeLessThan($posicionRenombre)
        ->and($posicionPiso)->toBeLessThan($posicionRenombre)
        ->and($posicionRenombre)->toBeLessThan($posicionPoda);
});
```

(3) Reemplazar el test COMPLETO

```php
it('la clave del respaldo tiene una sola fuente y no se filtra al log', function () use ($ci): void {
    expect($ci())
        // Nada de secrets de GitHub: son de solo escritura, y una segunda copia
        // puede derivar de la de SOPS (se cifraría con una y se restauraría con otra).
        ->not->toContain('secrets.RESPALDO_CLAVE')
        ->toContain("sed -n 's/^RESPALDO_CLAVE=//p'")
        // Al no venir de `secrets.*`, GitHub no la enmascara sola.
        ->toContain('::add-mask::$RESPALDO_CLAVE');
});
```

por

```php
it('el respaldo no depende de una clave simétrica ni tiene camino en claro', function () use ($ci): void {
    expect($ci())
        // La clave es PÚBLICA y literal (la de lib-respaldo.sh de plataforma-graneros):
        // no hay secreto que leer, enmascarar ni perder.
        ->toContain('CLAVE_AGE="age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn"')
        ->not->toContain('RESPALDO_CLAVE')
        ->not->toContain('SIN cifrar');
});
```

(4) En el test `'el README explica cómo aplicar una migración en producción'`, reemplazar

```php
        // Los GitHub Secrets son de solo escritura: si la clave viviera ahí,
        // ningún respaldo cifrado se podría descifrar jamás.
        ->toContain('La clave del respaldo vive SOLO en SOPS');
```

por

```php
        // El respaldo se descifra fuera del VPS, con el procedimiento del nocturno.
        ->toContain('plataforma-graneros/docs/RESPALDOS.md');
```

Las aserciones nuevas son al menos tan estrictas como las viejas en lo que siguen cubriendo.

Verde:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 './vendor/bin/pest tests/Unit/RespaldoPrevioCifradoTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/PlataformaPhpRealTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

(`DespliegueConRespaldoTest.php` sale con «warnings» de PHPUnit y código 0: es el estado de `develop`, no un fallo.)

**5. CHANGELOG.** En `CHANGELOG.md`, bajo `## Sin publicar`, **antes** de la primera entrada `### Seguridad (2026-12-05)…`,
agregar (mismo estilo que las entradas vecinas):

```markdown
### Seguridad (2026-12-06): el respaldo previo a migrar sale siempre cifrado con age

- El job `deploy` vuelca la base con `mariadb-dump --databases | gzip | age -r <clave pública>` a
  `respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age` (600, carpeta 700). Antes, sin `RESPALDO_CLAVE` en el
  `.env`, el volcado quedaba **en claro** en el VPS con un simple aviso. Ahora, si falta `age`, el volcado
  falla, sale truncado o vacío, o el cifrado falla, **no se despliega**. Se restaura desde el equipo con
  `plataforma-graneros/docs/RESPALDOS.md` (isla `app-inclusion`); la clave privada nunca va al VPS.
- `RESPALDO_CLAVE` se mantiene en SOPS mientras quede algún `siredic-*.sql.enc` en el VPS: la retención
  (7 copias) los irá sacando. Para abrir uno heredado, ver «Restaurar un respaldo cifrado» en
  `git show 2be9fde:README.md` (líneas 260-277).
```

Formato: `vendor/bin/pint --dirty --format agent`, y luego

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio 1 './vendor/bin/pint --test tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

Si Pint reformatea el test de aceptación, solo cambia el formato: ninguna aserción se toca.

Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/ci-cd.yml README.md CHANGELOG.md tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php`
con mensaje en español, p. ej. «Cifra siempre con age el respaldo previo a migrar: sin RESPALDO_CLAVE quedaba en
claro en el VPS (Ley 21.719)».

## Verificación final

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio final './vendor/bin/pest tests/Unit/RespaldoPrevioCifradoTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/PlataformaPhpRealTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/ci-cd.yml'
bash $S/verificar.sh respaldo-cifrado-obligatorio final 'sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" .github/workflows/ci-cd.yml | shellcheck -S warning -s bash -'
bash $S/verificar.sh respaldo-cifrado-obligatorio final '! grep -rn -e "RESPALDO_CLAVE" -e "openssl enc" .github README.md docs .ai'
bash $S/verificar.sh respaldo-cifrado-obligatorio final '! grep -rln -e "==> respaldo de la base" -e "volcado_integro" -e "chmod 600 \"\$DESTINO\"" tests --exclude=RespaldoPrevioCifradoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio final './vendor/bin/pint --test tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

(El arquitecto corrió ese grep sobre `2be9fde`: sale 1, ningún otro test exige el texto viejo.)

- El resto de `tests/Feature` que lee el workflow (`E2eBloqueaElDespliegueTest.php`,
  `EntornoDeProduccionDelDespliegueTest.php`, `RedisAutenticadoTest.php`) corre en GitHub sobre el commit publicado
  (`ci-github.sh`). En local `tests/Feature/Seguridad` tiene 81 fallos que ya están en `develop` (dependen de la base);
  el arquitecto comprobó que con este cambio la lista de fallos es idéntica. No se corre `tests/Feature` entero en local.
- `actionlint` va con `-shellcheck=` (con shellcheck integrado se cuelga en el Xeon de 72 núcleos); el shellcheck del
  bloque se corre aparte.

## Fuera de alcance

- Borrar los `siredic-*.sql` / `.sql.enc` que pueda haber en `/srv/app-inclusion/repo/respaldos/` del VPS: la
  retención los irá sacando; borrarlos de una vez espera el OK de César. El arquitecto **no** verificó qué hay hoy en
  esa carpeta (VPS solo por VPN; fuera de esta tarea): el plan asume que puede haber `.sql` en claro y `.sql.enc`.
- Quitar `RESPALDO_CLAVE` de `secretos-graneros/inclusion/produccion.enc.env` (SOPS): **no se quita** mientras quede
  algún `siredic-*.sql.enc` en el VPS (es la única forma de abrirlos); después lo decide César.
- El README deja de documentar cómo abrir un `.sql.enc` heredado. Lo remite la entrada del `CHANGELOG.md` (paso 5,
  versionada en el repo), y el informe de cierre lo repite.
- Restauración automática en el rollback, subir el volcado a R2 o cambiar el nombre al formato del nocturno.
- Push, PR y merge: los hace el coordinador.

## Objeciones descartadas

Crítica r1 (`critica-plan.md`). Las objeciones 1, 2, 4 y 5 se aplicaron completas. Se descartó en parte:

- **Objeción 3, ruta propuesta.** Es cierto que `$RUTA_DESPLIEGUE` no existe en el equipo, pero la ruta que propone la
  crítica, `/srv/app-inclusion/respaldos/`, es la carpeta del respaldo **nocturno** (`RESPALDOS.md:82`), no la de
  este job. `gh variable get RUTA_DESPLIEGUE` da `/srv/app-inclusion/repo`, y el bloque escribe en `respaldos/`
  relativo a ese checkout. Por eso el README usa `/srv/app-inclusion/repo/respaldos/`.
- **Nota final, ampliar el grep a `tests/`.** No sirve: los tests nuevos y los reemplazados contienen `RESPALDO_CLAVE`
  y `openssl enc` a propósito, dentro de aserciones negativas (`->not->toContain(...)`). El grep fallaría siempre. Se
  amplió a `docs` y `.ai`, que hoy no tienen ninguna mención (verificado: grep sale 1). Un grep del repo entero, sin
  `vendor` ni `.git`, encontró `RESPALDO_CLAVE` solo en `ci-cd.yml`, `README.md` y `DespliegueConRespaldoTest.php`.
- **Objeción 2, forma de la corrección.** Se porta la verificación de cola, pero no con `tee >(tail …)` como en
  `lib-respaldo.sh:245`. La sustitución de proceso nace dentro de la tubería y no se puede esperar con `wait`, así
  que leer la cola tiene una carrera. Se usa un FIFO con `tail` en segundo plano y `wait "$PID_COLA"`, que es
  determinista.

Crítica r2: las nueve objeciones se aplicaron. Hay dos matices:

- **Objeción 1, test aparte en el Feature test.** No se agrega. El Unit test exige que el `run:` real de «Deploy
  on VPS» tenga `set -euo pipefail` y `umask 077` antes de la marca de inicio. Además, el arnés arma su preámbulo
  con esas mismas líneas leídas del workflow, así que un tercer test repetiría la misma comprobación. La aserción
  débil `toContain('set -euo pipefail')` del Feature test (2) se deja: no estorba.
- **Objeción 5, 640.** El 640 venía de los planes hermanos (por ejemplo `control-acceso-graneros`
  `volcado-previo-cifrado/plan.md:24`), que tampoco citan a ningún lector por grupo. Se vuelve a 600, que es lo que
  hay hoy en `ci-cd.yml:864`. Los otros repos quedan con 640: lo decide el coordinador.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto. Sin `composer install`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes (fuera de los reemplazos
  exactos que este plan indica); si un test parece equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.

PLAN_LISTO
