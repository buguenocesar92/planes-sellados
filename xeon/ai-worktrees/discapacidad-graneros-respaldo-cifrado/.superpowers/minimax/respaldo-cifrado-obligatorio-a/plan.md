# Plan A: el respaldo previo a migrar de discapacidad-graneros es obligatorio y sale SIEMPRE cifrado con age

## Datos de cliente: no

Rama `feature/claude-respaldo-cifrado-obligatorio-20261206`, creada desde `origin/develop` (`2be9fde`), en el worktree
`/home/cesar/ai-worktrees/discapacidad-graneros-respaldo-cifrado`. Slug: `respaldo-cifrado-obligatorio-a`.
**Sensible: sí.** Zona sensible (`.github/workflows/`, respaldo de datos de salud): la aprobación del revisor queda provisional hasta `confirmar`.

Viene de partir `respaldo-cifrado-obligatorio` (tres rondas de crítica de Opus) en dos planes que se sellan aparte:

- **A (este):** el respaldo previo a migrar es obligatorio: falla si falta `age`, cifra con `gzip | age -r <pública>`,
  no tiene ningún camino en claro, y un test prueba que **este paso nunca deja un volcado nuevo en claro**:
  ni `.sql`/`.sql.gz`/`.parcial`/`.tmp-*`, ni el dato personal legible, ni en éxito ni en ningún fallo. Los volcados en
  claro **heredados** que ya están en el VPS no los borra ni los prueba este plan: van en «Fuera de alcance», con el
  inventario y el OK de César.
- **B (`respaldo-cifrado-obligatorio-b`):** verificación de la marca de cierre en el flujo (FIFO), el aviso de
  restauración del rollback, el README y el CHANGELOG. Va **después** de A, en la misma rama.

Este repo no tiene respaldo nocturno propio: el nocturno vive en `plataforma-graneros` (`deploy/respaldos/lib-respaldo.sh`)
y ya cifra con age. Lo «obligatorio» de A es el respaldo previo a migrar del job `deploy`.

**A no se publica sola.** Si A llega a `develop` sin B, el README y el aviso del rollback siguen describiendo la
restauración con `openssl … RESPALDO_CLAVE`, que no abre un `.sql.gz.age`. El PR lleva los dos commits.

## Objetivo

Hoy el paso «Deploy on VPS» del job `deploy` de `.github/workflows/ci-cd.yml` vuelca la base a un temporal **en claro**
y lo cifra con `openssl … -pass env:RESPALDO_CLAVE` **solo si** `RESPALDO_CLAVE` está en el `.env` materializado desde
SOPS. Si no está, copia el volcado a `respaldos/siredic-AAAAMMDD-HHMMSS.sql` **en claro** (datos de SALUD, Ley 21.719)
con un simple `::warning::`. Decisión de César: en producción el respaldo FALLA si no puede cifrar con la clave
pública de age; nada de texto claro ni de openssl.

- si falta `age` o `gzip` en el PATH del runner, el despliegue falla con un `::error::` que nombra la herramienta (un
  caso de test para cada una);
- `docker compose exec -T db sh -c '… mariadb-dump … --add-drop-database --databases "$MARIADB_DATABASE"' | gzip -6 |
  age -r "$CLAVE_AGE" -o "$PARCIAL"` dentro de un subshell con `set -euo pipefail` y `umask 077`;
- `CLAVE_AGE` es la clave **pública** literal de `plataforma-graneros/deploy/respaldos/lib-respaldo.sh:7`
  (`age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn`), con un comentario que diga de dónde sale;
- se escribe a `<destino>.parcial` (con `age -o`, **nunca** con `>`), y solo si todo salió bien se mueve a
  `respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age`;
- si el volcado, gzip o age fallan, o si el `.parcial` pesa menos de 512 bytes, el DESPLIEGUE FALLA con `::error::` y
  no queda ningún archivo (el `trap` del subshell borra el `.parcial`). No se descifra en el VPS: la clave privada no
  está ahí, y así debe seguir;
- permisos `600` del archivo final (los mismos que hoy, `ci-cd.yml:864`; nadie lee por grupo), carpeta `700`;
- retención: se conservan las **7 últimas** copias del sistema (política vigente), contando los `siredic-*.sql.gz.age`
  nuevos y los heredados `siredic-*.sql` / `siredic-*.sql.enc`, que así salen solos;
- se elimina toda dependencia de `RESPALDO_CLAVE` y `openssl` en el workflow.

gzip y age corren en el host; `mariadb-dump` sigue dentro del contenedor `db`.

## Diagnóstico (archivo:línea)

Líneas sobre `origin/develop` `2be9fde`.

- `.github/workflows/ci-cd.yml:660` `set -euo pipefail` y `:668` `umask 077` al principio del `run:` del paso
  «Deploy on VPS» (`:649`), job `deploy` (`:605`, `runs-on: [self-hosted, vps]` `:613`). Es el `set -e` del paso el que
  hace que un subshell que falla corte el despliegue: el test arma su preámbulo con esas mismas líneas, leídas del workflow.
- `.github/workflows/ci-cd.yml:751-767` (comentario `:751` hasta la línea en blanco `:767`): lectura de `RESPALDO_CLAVE`
  desde el `.env` (`sed -n 's/^RESPALDO_CLAVE=//p'`), quitado de comillas, `export` y `::add-mask::`. Desaparece entero.
- `.github/workflows/ci-cd.yml:776`: `DESTINO=""` declarado antes (el rollback `:1032` y el resumen `:1063` lo leen
  con `${DESTINO:-…}`). Se mantiene; el bloque nuevo le asigna el nombre `.sql.gz.age` en el shell principal.
- `.github/workflows/ci-cd.yml:805-871`: bloque «2. Respaldo ANTES de tocar nada». `:819-824` `volcado_integro`;
  `:832-836` `TEMPORAL=respaldos/.tmp-*.sql` **en claro** + `trap limpiar_temporales EXIT` (los únicos `trap` del
  script); `:841` `mariadb-dump … > "$TEMPORAL"` sin `--databases`; `:848-858` rama openssl; `:859-863` **rama en claro**
  (`::warning::Sin secret RESPALDO_CLAVE` + `cp "$TEMPORAL" "$DESTINO"`); `:864` `chmod 600`; `:868-870` retención de 7;
  `:871` `echo "respaldo: …"`.
- `plataforma-graneros/deploy/respaldos/restaurar-graneros.sh:231` carga con `mariadb -uroot` **sin nombrar la base**:
  un volcado sin `--databases` (sin `CREATE DATABASE`/`USE`) daría `ERROR 1046 No database selected` al restaurar. Con
  `--add-drop-database --databases` la restauración deja la base como estaba antes de migrar.
- `.gitignore:96` ya ignora `/respaldos/`.
- Tests que fijan el formato viejo (se reemplazan, no se relajan): `tests/Feature/Seguridad/DespliegueConRespaldoTest.php`
  `:37-44` (exige `openssl enc … RESPALDO_CLAVE`), `:46-55` (exige `-- Dump completed on` y `openssl enc -d`), `:105-113`
  (exige la lectura de `RESPALDO_CLAVE` y su `add-mask`). el test «el README explica cómo aplicar una migración en producción» (`:157-164`, aserción
  «La clave del respaldo vive SOLO en SOPS» en `:163`) NO se toca en A: el README cambia en B.
- **Integridad del volcado en A:** `volcado_integro` (que leía el volcado en claro en disco) desaparece. En A lo cubren
  `pipefail` (un OOM-kill o una conexión caída salen ≠ 0) y el piso de 512 bytes. La marca de cierre en flujo (un
  `mariadb-dump` que sale 0 truncado) la agrega B.
- `vars.RUTA_DESPLIEGUE` vale `/srv/app-inclusion/repo` (`gh variable get`): los respaldos previos quedan en
  `/srv/app-inclusion/repo/respaldos/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una tubería de shell dentro de un paso de workflow (volcado →
  compresión → cifrado → renombre atómico). No hay jerarquía de tipos ni variantes que intercambiar.

## Tarea 1: el respaldo previo se cifra con age, es obligatorio y no queda camino en claro

Antes de cualquier comando de este plan: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Archivos que se tocan: `.github/workflows/ci-cd.yml`, `tests/Unit/RespaldoPrevioCifradoTest.php` (nuevo),
`tests/Feature/Seguridad/DespliegueConRespaldoTest.php`. Nada más.

Preparación: **ya hecha por el arquitecto**. `vendor/` es copia real (no enlace) del de
`/home/cesar/ai-worktrees/disc-shared-1273`, cuyo `composer.lock` tiene el mismo `content-hash` que esta rama
(`6c18adce…`). `vendor/` está en `.gitignore`. Correr tests de Feature crea un `graneros_test` (SQLite) en la raíz: no
se commitea (el `commit --only` lo deja fuera) y se borra al final.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`tests/Unit/RespaldoPrevioCifradoTest.php` (Unit: no arranca la base de datos):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Exception\ProcessTimedOutException;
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

// El script es bash (corre en el runner del VPS). Si el entorno local no trae bash
// o gzip se omiten los de comportamiento; en el CI (CI definida) nunca se omiten.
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
 * @param  'ok'|'vacio'|'falla'|'minimo'  $modoDump
 * @param  'ok'|'falla'  $modoAge
 * @param  bool  $sembrar  deja antes respaldos viejos (cifrados y heredados) y uno ajeno
 * @param  ''|'age'|'gzip'  $falta  herramienta que no está en NINGÚN lado del PATH
 * @param  bool  $carpetaAbierta  deja antes respaldos/ en 0755 (como podría estar en el VPS)
 * @return array{codigo: int, salida: string, bitacora: string, clave: string, respaldos: string, dir: string}
 */
function respaldoCifradoCorrer(string $modoDump = 'ok', string $modoAge = 'ok', bool $sembrar = false, string $falta = '', bool $carpetaAbierta = false): array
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
    mkdir("$dir/tmp", 0777, true);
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
    // escribe la mitad con el dato personal y sale 2; «minimo» trae cabecera y
    // cierre pero queda bajo el piso de 512 bytes.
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
echo '-- Dump completed on 2026-12-06 12:00:00'
SH);
    // age: exige -r y escribe una cabecera de age y el cuerpo TRANSFORMADO (base64),
    // a -o o a stdout: así un archivo que solo está comprimido no pasa por cifrado.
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
base64 -w0
SH);
    // openssl: si el bloque lo llamara, queda en la bitácora (no debe).
    file_put_contents("$bin/openssl", "#!/usr/bin/env bash\necho \"openssl \$*\" >> \"\$BITACORA\"\nexit 1\n");
    foreach (['docker', 'mariadb-dump', 'age', 'openssl'] as $falso) {
        chmod("$bin/$falso", 0755);
    }
    $sistema = "$dir/sistema";
    if ($falta !== '') {
        // Sin esa herramienta en NINGÚN lado del PATH, aunque el equipo la traiga en
        // /usr/bin: solo los dobles y enlaces a las demás herramientas que usa el bloque.
        if (is_file("$bin/$falta")) {
            unlink("$bin/$falta");
        }
        mkdir($sistema);
        foreach (['bash', 'sh', 'env', 'cat', 'head', 'base64', 'gzip', 'mkdir', 'chmod', 'find', 'date', 'stat', 'mv', 'sort', 'cut', 'tail', 'xargs', 'rm', 'du', 'tee', 'mkfifo', 'grep'] as $herramienta) {
            if ($herramienta === $falta) {
                continue;
            }
            $ruta = trim((string) shell_exec('command -v '.escapeshellarg($herramienta)));
            if ($ruta !== '') {
                symlink($ruta, "$sistema/$herramienta");
            }
        }
    }

    if ($carpetaAbierta) {
        // El umask 077 del preámbulo crearía la carpeta en 700 aunque faltara el
        // chmod: solo una carpeta que YA existe abierta prueba que el bloque la cierra.
        mkdir($respaldos, 0755, true);
        chmod($respaldos, 0755);
    }

    if ($sembrar) {
        if (! is_dir($respaldos)) {
            mkdir($respaldos, 0700, true);
        }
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
        'PATH' => $falta !== '' ? "$bin:$sistema" : "$bin:".getenv('PATH'),
        'HOME' => $dir,
        // Todo temporal que el bloque cree cae dentro de $dir, donde se revisa.
        'TMPDIR' => "$dir/tmp",
        'BITACORA' => "$dir/bitacora",
        'CLAVE_RECIBIDA' => "$dir/clave-recibida",
        'CENTINELA' => RESPALDO_CIFRADO_CENTINELA,
        'MODO_DUMP' => $modoDump,
        'MODO_AGE' => $modoAge,
        // Si el bloque todavía leyera la clave simétrica, que la encuentre vacía.
        'RESPALDO_CLAVE' => '',
    ]);
    try {
        $proceso->setTimeout(60)->run();
    } catch (ProcessTimedOutException $e) {
        respaldoCifradoLimpiar($dir);
        throw new RuntimeException('el bloque de respaldo se colgó a los 60 s: '.$proceso->getOutput().$proceso->getErrorOutput(), 0, $e);
    }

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

/** Lo que daría `zcat` sobre $datos ('' si no son gzip o están corruptos). */
function respaldoCifradoZcat(string $datos): string
{
    if (! str_starts_with($datos, "\x1f\x8b")) {
        return '';
    }
    // Un gzip cortado avisa; ese aviso no es el resultado de la prueba.
    set_error_handler(fn (): bool => true);
    try {
        $salida = gzdecode($datos);
    } finally {
        restore_error_handler();
    }

    return $salida === false ? '' : $salida;
}

/**
 * Recorre TODO el directorio temporal de la corrida (no solo respaldos/, también
 * el directorio de trabajo y TMPDIR) y exige que el único archivo que el bloque
 * pudo dejar sea un siredic-*.sql.gz.age nuevo con cabecera de age, y que el dato
 * personal no se lea en ningún archivo: ni en crudo ni descomprimido con gzip
 * (zcat), tampoco el cuerpo que sigue a la cabecera. Solo se excluye el arnés.
 *
 * @param  array{dir: string, respaldos: string}  $r
 */
function respaldoCifradoSinNadaEnClaro(array $r): void
{
    $arnes = ['bin', 'sistema', 'respaldo.sh', 'bitacora', 'clave-recibida'];
    $iterador = new RecursiveIteratorIterator(
        new RecursiveDirectoryIterator($r['dir'], FilesystemIterator::SKIP_DOTS),
        RecursiveIteratorIterator::SELF_FIRST,
    );
    foreach ($iterador as $entrada) {
        /** @var SplFileInfo $entrada */
        $relativa = substr($entrada->getPathname(), strlen($r['dir']) + 1);
        if (in_array(explode('/', $relativa)[0], $arnes, true) || $entrada->isDir()) {
            continue;
        }
        expect(preg_match('#^trabajo/respaldos/'.RESPALDO_CIFRADO_PREFIJO.'-\d{8}-\d{6}\.sql\.gz\.age$#', $relativa))
            ->toBe(1, "archivo nuevo que no es el respaldo cifrado: $relativa");
        $crudo = (string) file_get_contents($entrada->getPathname());
        $cuerpo = substr($crudo, (int) strpos($crudo, "---\n") + 4);
        expect(substr($crudo, 0, 21))->toBe('age-encryption.org/v1', "sin cabecera de age: $relativa")
            ->and($crudo)->not->toContain(RESPALDO_CIFRADO_CENTINELA)
            ->and(respaldoCifradoZcat($crudo))->not->toContain(RESPALDO_CIFRADO_CENTINELA)
            ->and(respaldoCifradoZcat($cuerpo))->not->toContain(RESPALDO_CIFRADO_CENTINELA);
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

    // Y nadie lo apaga entre el principio del paso y el bloque: un `set +e` ahí
    // haría que se migre sin respaldo, y el arnés (que solo copia esas dos
    // líneas) no lo vería.
    $flujo = respaldoCifradoWorkflow();
    $paso = (int) strpos($flujo, '- name: Deploy on VPS');
    $tramo = substr($flujo, $paso, (int) strpos($flujo, RESPALDO_CIFRADO_INICIO) - $paso);
    expect($tramo)->not->toMatch('/^\s*set\s+(\+[a-z]*[eu]|\+o\s+(errexit|pipefail|nounset))\b/m');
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
    // /dev/null): el cifrado escribe con «age -o», nunca con «>». Se quitan SOLO
    // las redirecciones a /dev/null (con o sin descriptor, `>` o `>>`); el resto
    // de la línea se sigue mirando. `1>`, `2>`, `&>` y `<>` a archivo también
    // cuentan: el `>` vale con cualquier carácter delante salvo `-` (`->`).
    $redirige = fn (string $l): bool => preg_match('/(?<!-)>\s*[^&\s]/', (string) preg_replace('/(?:[0-9]|&)?>>?\s*\/dev\/null/', '', $l)) === 1;
    // El filtro se prueba a sí mismo: si alguien lo afloja, este control se pone rojo.
    foreach (['x 1> respaldos/v.tmp', 'x 2> respaldos/err.log', 'x &> respaldos/v.tmp', 'x <> respaldos/v.tmp', 'x >> respaldos/v', 'x > "$P" 2>/dev/null', 'x >/dev/null; date > respaldos/marca'] as $mala) {
        expect($redirige($mala))->toBeTrue("el filtro no ve la redirección de «{$mala}»");
    }
    foreach (['command -v "$b" >/dev/null || exit 1', 'x 2>/dev/null', 'x &>/dev/null', 'x >>/dev/null', 'x >/dev/null 2>&1', 'echo y >&2'] as $buena) {
        expect($redirige($buena))->toBeFalse("el filtro marca de más «{$buena}»");
    }
    $redirecciones = array_filter(explode("\n", respaldoCifradoBloqueSinComentarios()), $redirige);
    expect(array_values($redirecciones))->toBe([]);

    // Ni otras formas de copiar el volcado a disco: tee, cp, dd, install. El único
    // mv es el renombre del .parcial cifrado a su nombre final.
    expect(preg_match_all('/(^|[\s|;&(])(tee|cp|dd|install)\s/m', respaldoCifradoBloqueSinComentarios()))->toBe(0)
        ->and(substr_count(respaldoCifradoBloqueSinComentarios(), 'mv '))->toBe(1);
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

it('(b) el volcado trae CREATE DATABASE para que restaurar-graneros.sh lo cargue', function (): void {
    // restaurar-graneros.sh carga con «mariadb -uroot» sin nombrar la base.
    expect(respaldoCifradoBloqueSinComentarios())->toContain('--add-drop-database --databases "$MARIADB_DATABASE"');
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
            // En el directorio de trabajo no queda nada junto a respaldos/.
            ->and(array_values(array_diff(scandir(dirname($r['respaldos'])) ?: [], ['.', '..'])))->toBe(['respaldos'])
            ->and(substr((string) file_get_contents($r['respaldos'].'/'.$archivos[0]), 0, 21))->toBe('age-encryption.org/v1')
            ->and($r['bitacora'])->toMatch('/^mariadb-dump .*--single-transaction/m')
            ->and($r['bitacora'])->toMatch('/^mariadb-dump .*--add-drop-database --databases muni$/m')
            // -T: el runner no tiene TTY; sin él `docker compose exec` falla o mezcla la salida.
            ->and($r['bitacora'])->toMatch('/^docker compose exec -T db /m')
            ->and($r['bitacora'])->not->toContain('openssl')
            ->and($r['clave'])->toBe(RESPALDO_CIFRADO_CLAVE);
        respaldoCifradoSinNadaEnClaro($r);
    } finally {
        respaldoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => respaldoCifradoSinBash() && getenv('CI') === false, 'sin bash o gzip en este entorno (en el CI no se salta: falla)');

it('(d) una carpeta respaldos/ que ya existía abierta queda en 700', function (): void {
    $r = respaldoCifradoCorrer(carpetaAbierta: true);
    try {
        expect($r['codigo'])->toBe(0, $r['salida'])
            ->and(decoct(fileperms($r['respaldos']) & 0777))->toBe('700');
    } finally {
        respaldoCifradoLimpiar($r['dir']);
    }
})->skip(fn (): bool => respaldoCifradoSinBash() && getenv('CI') === false, 'sin bash o gzip en este entorno (en el CI no se salta: falla)');

it('(d) corta el despliegue y no deja archivo si falla el volcado, sale vacío o bajo el piso, o falla o falta age o gzip', function (string $modoDump, string $modoAge, string $motivo, string $falta = ''): void {
    $r = respaldoCifradoCorrer($modoDump, $modoAge, false, $falta);
    try {
        expect($r['codigo'])->not->toBe(0, "salió 0 con dump=$modoDump age=$modoAge")
            ->and($r['salida'])->toContain('::error::')
            // Cada camino de fallo dice POR QUÉ no se desplegó.
            ->and($r['salida'])->toContain($motivo)
            ->and($r['salida'])->not->toContain('DESTINO_FINAL=')
            ->and(respaldoCifradoArchivos($r['respaldos']))->toBe([]);
        respaldoCifradoSinNadaEnClaro($r);
    } finally {
        respaldoCifradoLimpiar($r['dir']);
    }
})->with([
    'mariadb-dump falla a mitad' => ['falla', 'ok', 'Falló el respaldo cifrado'],
    'el volcado sale vacío' => ['vacio', 'ok', 'bytes'],
    'el volcado trae cierre pero pesa menos de 512 bytes' => ['minimo', 'ok', 'bytes'],
    'age falla' => ['ok', 'falla', 'Falló el respaldo cifrado'],
    'falta age en el runner' => ['ok', 'ok', 'Falta «age»', 'age'],
    'falta gzip en el runner' => ['ok', 'ok', 'Falta «gzip»', 'gzip'],
])->skip(fn (): bool => respaldoCifradoSinBash() && getenv('CI') === false, 'sin bash o gzip en este entorno (en el CI no se salta: falla)');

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
})->skip(fn (): bool => respaldoCifradoSinBash() && getenv('CI') === false, 'sin bash o gzip en este entorno (en el CI no se salta: falla)');

it('la carpeta respaldos/ del checkout nunca se versiona', function (): void {
    $lineas = array_map('trim', file(dirname(__DIR__, 2).'/.gitignore') ?: []);

    expect(array_values(array_intersect(['/respaldos/', 'respaldos/', '/respaldos'], $lineas)))->not->toBeEmpty();
});
```

Rojo antes de tocar el workflow:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 --rojo './vendor/bin/pest --colors=never tests/Unit/RespaldoPrevioCifradoTest.php'
```

**El rojo vale solo si** Pest informa **17 tests: 16 fallidos y 1 aprobado** («la carpeta respaldos/ del checkout
nunca se versiona»). Los fallos tienen que ser aserciones o el `RuntimeException` «faltan las marcas», **nunca**
`ParseError`, `Error`, «Cannot redeclare» ni un timeout. Si no es así, detenerse y reportar.
El arquitecto lo corrió sobre una copia de `2be9fde` (`git checkout-index` a un directorio aparte, con `vendor` copiado):
`Tests: 16 failed, 1 passed (8 assertions)`. Los casos «falta age» y «falta gzip» no dependen de lo que traiga el
equipo: el arnés arma un PATH con solo los dobles y enlaces a las demás herramientas que usa el bloque. Los casos de
comportamiento se saltan solo fuera del CI y solo si falta bash o gzip; con `CI` definida, nunca.

### Implementación exigida

**1. Quitar la clave simétrica.** En `.github/workflows/ci-cd.yml` borrar entero el bloque `:751-767` (guiarse por el
texto, no por el número): desde `# ── La clave del respaldo sale del MISMO .env, no de un secret ───────` hasta
`[ -z "$RESPALDO_CLAVE" ] || echo "::add-mask::$RESPALDO_CLAVE"` inclusive, más la línea en blanco que lo sigue.
`DESTINO=""` de `:776` se queda.

**2. Reemplazar el respaldo.** Reemplazar `:805-871` (desde `# ── 2. Respaldo ANTES de tocar nada ───…` hasta
`echo "respaldo: $DESTINO ($(du -h "$DESTINO" | cut -f1))"` inclusive) por este bloque, **tal cual** (sangría de 10
espacios como el resto del `run:`; cada marca aparece una sola vez en el archivo):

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
          for b in age gzip; do
              command -v "$b" >/dev/null || { echo "::error::Falta «$b» en el runner del VPS: sin él no hay respaldo cifrado. No se despliega."; exit 1; }
          done
          mkdir -p respaldos
          chmod 700 respaldos
          # Restos de una corrida que murió de un SIGKILL: los .tmp-* son volcados
          # EN CLARO del formato anterior; los .parcial, cifrados a medias.
          find respaldos -maxdepth 1 \( -name '.tmp-*' -o -name 'siredic-*.parcial' \) -mmin +60 -delete || true
          # DESTINO se asigna en el shell principal: el rollback y el resumen lo leen.
          DESTINO="respaldos/siredic-$(date +%Y%m%d-%H%M%S).sql.gz.age"
          (
              set -euo pipefail
              umask 077
              PARCIAL="${DESTINO}.parcial"
              trap 'rm -f "$PARCIAL"' EXIT
              # pipefail: si mariadb-dump muere a mitad (OOM, conexión caída),
              # `docker compose exec` devuelve su código y la tubería falla aunque
              # gzip y age hayan cerrado bien. --databases trae CREATE DATABASE y
              # USE: restaurar-graneros.sh carga con `mariadb -uroot` sin base.
              if ! docker compose exec -T db sh -c 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot --single-transaction --routines --events --add-drop-database --databases "$MARIADB_DATABASE"' \
                   | gzip -6 \
                   | age -r "$CLAVE_AGE" -o "$PARCIAL"; then
                  echo "::error::Falló el respaldo cifrado previo a migrar: no se despliega."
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

Reglas del bloque: ninguna redirección `>` a archivo salvo `>/dev/null` y `2>/dev/null`; tampoco `tee`, `cp`, `dd` ni
`install`; el único `mv` es `mv "$PARCIAL" "$DESTINO"`; ningún comentario ni `echo`
con el carácter `>` (por eso el anuncio es `== … ==` y no `==> …`: el test lo leería como redirección); el subshell
`( … )` va como comando suelto (no dentro de `if`, `||` ni `&&`) para que su fallo corte el paso con el
`set -euo pipefail` del script. No volver a poner un `trap … EXIT` en el script principal. El aviso del rollback
(`:1032`) **no** se toca en A.

**3. Tests existentes** (`tests/Feature/Seguridad/DespliegueConRespaldoTest.php`). Reemplazos exactos; el resto del
archivo no se toca.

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
it('el respaldo se verifica antes de podar los anteriores', function () use ($ci): void {
    $yml = $ci();
    $posicionPiso = strpos($yml, '"$TAMANO" -lt 512');
    $posicionRenombre = strpos($yml, 'mv "$PARCIAL" "$DESTINO"');
    $posicionPoda = strpos($yml, 'tail -n +8 | xargs -r rm -f');

    expect($yml)
        ->toContain('"$TAMANO" -lt 512')             // volcado vacío
        ->and($posicionPiso)->toBeInt()
        ->and($posicionRenombre)->toBeInt()
        ->and($posicionPiso)->toBeLessThan($posicionRenombre)
        ->and($posicionRenombre)->toBeLessThan($posicionPoda);
});
```

(El chequeo de `-- Dump completed on` vuelve en B, con la marca de cierre en flujo. El `pipefail` del paso lo exige el
Unit test, que arma el script con las líneas reales del paso.)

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

**4. Formato:** `vendor/bin/pint --dirty --format agent` (solo formato; ninguna aserción se toca), y luego

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pint --test tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

Todos los tests del repo que leen el workflow (8 archivos hoy: los 3 de arriba más `E2eBloqueaElDespliegueTest`,
`StrixCredencialDeSiembraTest`, `RedisAutenticadoTest`, `EntornoDeProduccionDelDespliegueTest` y
`AuditoriaDeDependenciasBloqueaTest`), en local:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 'grep -rlZ "ci-cd.yml" tests | xargs -0 ./vendor/bin/pest --colors=never'
```

Esperado: `Tests: 59 warnings, 27 passed`, código 0 (sobre `2be9fde`, `59 warnings, 10 passed`: ninguno fallaba antes).
**Si falla un test fuera de los tres archivos de esta tarea, detenerse y reportar; no editarlo.**

Verde:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a 1 './vendor/bin/pest --colors=never tests/Unit/RespaldoPrevioCifradoTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/PlataformaPhpRealTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

Esperado (lo obtuvo el arquitecto en la copia con esta implementación): `Tests: 15 warnings, 27 passed`, código 0 (17 del Unit nuevo).
Los «warnings» de `DespliegueConRespaldoTest.php` son de PHPUnit y ya están en `develop`. El arquitecto comprobó además
que el test discrimina (mutantes): sin el `set -euo pipefail` de `:660` salen 5 rojos; sin el piso de 512 bytes, 2;
con un `set +e` justo antes de la marca de inicio, 1; con `… >/dev/null; date > respaldos/marca` en una línea del
bloque, 6. Tras la r2 de A: verde `16 passed` en el Unit; rojo sobre `2be9fde` 15 fallidos y 1 aprobado; sin `gzip` en el
`for b in …` del bloque, el caso «falta gzip» sale rojo. Tras la r3: sin `chmod 700 respaldos`, el caso «carpeta que
ya existía abierta» sale rojo (1). Tras la r4: con `| tee "respaldos/../copia" |` en la tubería salen 6 rojos (el (a)
estático y los cinco de comportamiento que revisan todo el directorio de la corrida); cambiando `age -r … -o` por
`dd of="$PARCIAL"` (archivo solo comprimido) salen 4. El verde sigue en `17 passed` sin avisos, y el rojo sobre
`2be9fde` sigue en 16 fallidos y 1 aprobado. La r4 solo toca el test Unit; los conteos de los comandos de 4 y 8
archivos no cambian y no se volvieron a correr. Tras la r5 (filtro de redirecciones y `-T`): el número de tests no
cambia (17) y el rojo sigue en 16 fallidos y 1 aprobado, porque las aserciones nuevas van dentro del (a) y del (d)
sano, que ya fallaban sobre `2be9fde`. El filtro nuevo se probó aislado con `php` contra el filtro anterior: marca
`1> f`, `2> f`, `&> f` y `<> f` (el anterior no) y no marca ninguna línea con `>` del bloque exigido. El arnés
completo no se volvió a correr en la r5: si el verde no da `17 passed`, detenerse y reportar.

Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/ci-cd.yml tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php`
con mensaje en español, p. ej. «Respaldo previo a migrar obligatorio y cifrado con age: sin RESPALDO_CLAVE quedaba en
claro en el VPS (Ley 21.719)».

## Verificación final

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pest --colors=never tests/Unit/RespaldoPrevioCifradoTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/PlataformaPhpRealTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/ci-cd.yml'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" .github/workflows/ci-cd.yml | shellcheck -S warning -s bash -'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'grep -rn -e "RESPALDO_CLAVE" -e "openssl enc" .github; rc=$?; [ "$rc" -eq 1 ]'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'grep -rln -e "==> respaldo de la base" -e "volcado_integro" -e "chmod 600 \"\$DESTINO\"" tests --exclude=RespaldoPrevioCifradoTest.php; rc=$?; [ "$rc" -eq 1 ]'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final 'grep -rlZ "ci-cd.yml" tests | xargs -0 ./vendor/bin/pest --colors=never'
bash $S/verificar.sh respaldo-cifrado-obligatorio-a final './vendor/bin/pint --test tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

El arquitecto corrió los siete sobre la copia con esta implementación: todos salen 0. (El grep de `README.md`, `docs` y
`.ai` va en B: en A el README todavía nombra `RESPALDO_CLAVE`.) `actionlint` va con `-shellcheck=` (con shellcheck
integrado se cuelga en el Xeon de 72 núcleos); el shellcheck del bloque se corre aparte. Las suites completas siguen corriendo en GitHub sobre el
commit publicado (`ci-github.sh`).

## Prerrequisito del merge a `main` (lo hace el coordinador)

Confirmar que el runner de la isla `app-inclusion` resuelve `age`, `gzip` (y `mkfifo`, que agrega B) **con el PATH de
su servicio**: el `.path` del runner, no el de una sesión SSH interactiva. El runner es uno por isla y tiene su propio
usuario (`ci-cd.yml:666`). `age` se verificó en `/usr/local/bin` solo para el runner de seguridad-graneros. Si no los
resuelve, el primer despliegue a `main` se corta a propósito con `::error::Falta «age»…`: se ajusta el runner antes del
merge. El informe de cierre lo dice.

Además, por la clave pública fija (crítica r3-1 de A):

- (a) **Ya hecho por el arquitecto** (sobre `plataforma-graneros` `0187c98`): en `deploy/` nada redefine `CLAVE_AGE`.
  Solo está el valor por defecto `CLAVE_AGE="${CLAVE_AGE:-age1ur5…}"` de `lib-respaldo.sh:7`. `restaurar-graneros.sh:208`
  y `tests/integracion.sh:36` la cambian para sus pruebas. El coordinador repite la búsqueda en los units, timers y
  cron **instalados en el VPS** (no versionados), porque ahí podría haber un `CLAVE_AGE` distinto, y anota el
  resultado en el informe.
- (b) **César** confirma, desde el equipo donde está la llave, que `age-keygen -y <llave privada>` da exactamente
  `age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn`. Ni el constructor ni el coordinador leen la llave.
- (c) Antes del merge, una prueba de punta a punta: cifrar un volcado de prueba (sin datos reales) con esta clave y
  abrirlo con `plataforma-graneros/docs/RESPALDOS.md`. Hoy el respaldo se descifra y se revisa en `ci-cd.yml:853-854`;
  A quita esa comprobación (la privada no está en el VPS). Sin esta prueba, una clave equivocada recién se notaría el
  día de restaurar.

## Fuera de alcance

- Todo lo de B: marca de cierre en flujo (FIFO), aviso del rollback `:1032`, README, CHANGELOG.
- **Pendiente: volcados en claro heredados (riesgo visible, Ley 21.719).** El test de A prueba que el paso no deja
  ninguno nuevo; los que ya existen no los toca. En `/srv/app-inclusion/repo/respaldos/` pueden quedar
  `siredic-*.sql` en claro hasta que la retención de 7 copias los saque, y eso puede tardar meses si se despliega poco.
  Los `.tmp-*` (volcados en claro del formato anterior) no entran a la retención: los borra la limpieza previa del
  bloque (`find respaldos -maxdepth 1 \( -name '.tmp-*' … \) -mmin +60 -delete`), así que los de más de 60 minutos
  quedan hasta que corra el primer despliegue con este cambio.
  El arquitecto no verificó qué hay (VPS solo por VPN). El informe de cierre y el aviso a César deben decirlo
  explícitamente. También deben dar el inventario de solo lectura
  `ls -l /srv/app-inclusion/repo/respaldos/siredic-*.sql /srv/app-inclusion/repo/respaldos/.tmp-*` y pedir su OK para
  borrarlos ya. Borrarlos no es parte de este plan.
- Quitar `RESPALDO_CLAVE` de `secretos-graneros/inclusion/produccion.enc.env` (SOPS): **no se quita** mientras quede
  algún `siredic-*.sql.enc` en el VPS (es la única forma de abrirlos); después lo decide César.
- Restauración automática en el rollback, subir el volcado a R2 o cambiar el nombre al formato del nocturno.
- Sincronizar `CLAVE_AGE` con plataforma-graneros de forma automática. Queda escrita a mano: si plataforma-graneros
  rota la clave de age, hay que cambiar también esta línea, o los respaldos previos quedarán cifrados para una privada
  descartada. El informe de cierre lo dice (y B puede anotarlo en el README).
- Push, PR y merge: los hace el coordinador, con A y B juntos.

## Objeciones descartadas

Vienen del plan original `respaldo-cifrado-obligatorio` (críticas r1 a r3), repartidas entre A y B:

- **r1-3, ruta del `scp`:** la que propuso la crítica, `/srv/app-inclusion/respaldos/`, es la carpeta del nocturno.
  `RUTA_DESPLIEGUE` es `/srv/app-inclusion/repo`. Aplica en B, donde está el README.
- **r1, ampliar el grep a `tests/`:** fallaría siempre, porque los tests nuevos nombran `RESPALDO_CLAVE` y
  `openssl enc` en aserciones negativas. En A el grep cubre `.github`; en B, `.github`, `README.md`, `docs` y `.ai`.
- **r2-1, un test aparte en el Feature test para el `set -e`:** el Unit test exige las líneas reales del paso antes del
  bloque, y el arnés arma su preámbulo con ellas (comprobado con un mutante: 5 rojos). La aserción débil
  `toContain('set -euo pipefail')` del Feature test se quita con el reemplazo (2): las cadenas de los jobs de Trivy y de
  bats la satisfacían igual.
- **r2-5, 640 frente a 600:** se usa 600, lo que hay hoy (`ci-cd.yml:864`). Los planes hermanos usan 640 sin citar
  ningún lector por grupo: lo decide el coordinador.
- **r3-1:** aplicada. El rojo y el verde de este plan se corrieron de verdad, y la línea de aceptación del rojo exige
  conteos y tipos de fallo exactos. Además, el caso «falta age» dejó de saltarse en equipos con `/usr/bin/age`: el
  PATH del arnés se arma sin ningún `age`.
- **r3-3:** aplicada. Un timeout del arnés limpia `$dir` y lanza un `RuntimeException` con la salida del bloque.
- **Crítica r1 de A (dos huecos de test):** las dos se aplicaron tal cual. Al test «fija set -euo pipefail» se le
  agregó que no haya ningún `set +e`/`+u`/`+o errexit|pipefail|nounset` entre el inicio del paso y el bloque (el
  `set +e` de `:898` queda después). El filtro de (a) ahora quita solo las redirecciones a `/dev/null` y sigue
  mirando el resto de la línea. El riesgo de la clave escrita a mano va a «Fuera de alcance». El test de B se
  sincronizó con estos cambios para no deshacerlos al reemplazar el archivo.
- **Crítica r2 de A:** las dos se aplicaron. El objetivo ya no promete «ningún `.sql` en claro» en general, sino lo
  que el test prueba: que este paso no deja ninguno nuevo. Los heredados quedan como pendiente en «Fuera de alcance». Se
  agregó el caso «falta gzip», simétrico al de age (el arnés recibe `$falta` = `age` o `gzip`).
- **Crítica r4 de A (copia fuera de `respaldos/` y compresión que pasaba por cifrado):** aplicada.
  `respaldoCifradoSinNadaEnClaro($r)` recorre todo el directorio de la corrida, con un `TMPDIR` propio dentro, y
  el único archivo que admite es el `siredic-*.sql.gz.age` nuevo, con cabecera `age-encryption.org/v1`. El dato no
  puede aparecer ni en crudo ni con zcat, tampoco en el cuerpo que sigue a la cabecera. El `age` falso ahora escribe
  el cuerpo en base64, así que un archivo solo comprimido ya no pasa. El caso sano exige que junto a `respaldos/` no
  quede nada, y el (a) veta `tee`, `cp`, `dd` e `install` con un único `mv`. El zcat del arnés solo descomprime si
  ve la firma de gzip y silencia su propio aviso: un `@gzdecode` dejaba un «warning» de PHPUnit en el verde.
- **Crítica r3 de A:** las cuatro se aplicaron. (1) La clave fija: búsqueda de `CLAVE_AGE` ya hecha en el repo,
  más la confirmación de César y la prueba de punta a punta como prerrequisito del merge. (2) El caso «carpeta que ya
  existía abierta» (`$carpetaAbierta`) prueba el `chmod 700`. El `chmod 600` del archivo no se puede probar igual:
  `age -o` crea el archivo bajo el `umask 077` del propio subshell, así que el `chmod` es redundante a propósito, y
  el Feature test fija su texto. (3) Los 8 archivos que leen el workflow corren en local, con la regla de detenerse.
  (4a) La cita del test del README es `:157-164`. (4b) En el CI los casos de comportamiento nunca se saltan.
- **r3-2 y r3-4:** aplicadas en «Prerrequisito del merge» y «Fuera de alcance». **r3-5** (CHANGELOG) va en B.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto. Sin `composer install`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes (fuera de los reemplazos
  exactos que este plan indica); si un test parece equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.

## Respuesta a la crítica ronda 5

Crítica de otra casa (Gemini vía agy), ronda 5 de A: 2 de fondo y 2 de forma. Se aplican las cuatro.

- **1 (fondo, aceptada).** El filtro del (a) excluía `[0-9&<>]` delante de `>`, así que `1> f`, `2> f`, `&> f` y `<> f`
  pasaban. Comprobado con `php` sobre líneas de muestra: el filtro anterior da 0 en las cuatro, el nuevo 1, y ninguno
  marca `>/dev/null`, `2>/dev/null`, `&>/dev/null`, `>>/dev/null`, `>/dev/null 2>&1` ni `>&2`. Se adopta la regex
  propuesta, con `>>?` en el borrado de `/dev/null` (así `>>/dev/null` no deja un `>` suelto), y el test se prueba a
  sí mismo con muestras que debe marcar y que no debe marcar: aflojar la regex vuelve a poner el (a) en rojo.
- **2 (fondo, aceptada).** El doble de `docker` solo mira `exec` y `-c`; quitar `-T` no rompía ningún test. El caso
  sano exige ahora `^docker compose exec -T db ` en la bitácora del doble.
- **3 (forma, aceptada).** `tests/Feature/Seguridad/DespliegueConRespaldoTest.php`: los dos tests empiezan en `:37` y
  `:46` (el siguiente, en `:57`). Citas corregidas a `:37-44` y `:46-55`.
- **4 (forma, aceptada).** La retención solo cuenta `siredic-*.sql.gz.age`, `siredic-*.sql` y `siredic-*.sql.enc`; los
  `.tmp-*` los borra el `find … -mmin +60 -delete` del inicio del bloque. «Fuera de alcance» lo dice así.
- **De paso (mismo defecto que la objeción 4 de B):** los dos `! grep …` de la verificación final daban verde con un
  error de `grep` (salida 2 negada a 0). Ahora exigen salida exactamente 1. Los comandos de Pest llevan
  `--colors=never`.

Decisiones pendientes de César: ninguna nueva (siguen las del «Prerrequisito del merge»).

PLAN_LISTO
