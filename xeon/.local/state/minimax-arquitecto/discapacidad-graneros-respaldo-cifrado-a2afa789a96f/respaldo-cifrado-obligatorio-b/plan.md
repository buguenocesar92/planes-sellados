# Plan B: el respaldo previo verifica su marca de cierre en el flujo, y la documentación apunta a la restauración con age

## Datos de cliente: no

Rama `feature/claude-respaldo-cifrado-obligatorio-20261206` (la misma de A), worktree
`/home/cesar/ai-worktrees/discapacidad-graneros-respaldo-cifrado`. Slug: `respaldo-cifrado-obligatorio-b`.
**Sensible: sí. Depende de A.** Zona sensible (`.github/workflows/`, respaldo de datos de salud): la aprobación del revisor queda provisional hasta `confirmar`.

Segunda mitad de `respaldo-cifrado-obligatorio`, que se partió en dos. **Depende de A**
(`respaldo-cifrado-obligatorio-a`): parte del commit de A, con el bloque `# --- respaldo previo: inicio/fin ---` ya
cifrando con age y el test `tests/Unit/RespaldoPrevioCifradoTest.php` de A en verde. A y B van juntos en el mismo PR:
sin B, el README y el aviso del rollback describen una restauración con openssl que no abre un `.sql.gz.age`.

## Objetivo

1. **Marca de cierre en el flujo.** Con A, un `mariadb-dump` que sale 0 pero corta el volcado (sin
   `-- Dump completed on`) pasa como bueno, y recién lo rechaza `restaurar-graneros.sh:144` al restaurar, cuando ya es
   tarde. B porta la verificación de cola de `volcar_y_cifrar` (`plataforma-graneros/deploy/respaldos/lib-respaldo.sh:243-257`,
   `cierre_valido` `:56-60`). Se hace con un FIFO y un `tail -c 200` en segundo plano, al que se espera con `wait`.
   No se usa `tee >(…)`: la sustitución de proceso no se puede esperar y deja una carrera al leer la cola. El SQL
   completo nunca toca el disco sin cifrar: solo los 200 bytes de cola, que borra el `trap`. Si falta la marca, o si el
   `tail` falla, el despliegue falla con un `::error::` propio. El runner además tiene que tener `mkfifo`, `tee` y `tail`
   (sin ellos el FIFO se quedaría esperando a su otra punta); si la tubería falla, el `tail` de la cola se termina con
   `kill` antes de esperarlo, para que nunca se cuelgue.
2. **Documentación.** El aviso del rollback y el README remiten a `plataforma-graneros/docs/RESPALDOS.md`
   (`restaurar-graneros.sh app-inclusion --archivo …`, desde el equipo, con la clave privada que nunca va al VPS). El
   README deja de nombrar `RESPALDO_CLAVE` y `openssl`. El CHANGELOG registra el cambio y cómo abrir un `.sql.enc` heredado.

## Diagnóstico (archivo:línea)

Líneas de `.github/workflows/ci-cd.yml` sobre `origin/develop` `2be9fde`. Tras A se corren unas 20 hacia arriba: guiarse
por el texto.

- Bloque de A entre `# --- respaldo previo: inicio ---` y `# --- respaldo previo: fin ---`: tubería
  `docker compose exec … | gzip -6 | age -r "$CLAVE_AGE" -o "$PARCIAL"`, piso de 512 bytes, `chmod 600`, `mv`. No mira
  la marca de cierre. El orden del chequeo en B es: tubería → `wait` de la cola → piso de 512 bytes → marca de cierre.
  Así, un volcado vacío sigue fallando por «bytes» (como en A) y uno grande sin cierre falla por «truncado».
- `ci-cd.yml:1032` (de `2be9fde`): aviso «Restaurar la base es un paso MANUAL con el respaldo de esta corrida
  (${DESTINO:-…}); el procedimiento está en el README, «Despliegue» → «Volver atrás a mano».»
- `README.md:138-142` (paso 3 del despliegue: «cifrado con la `RESPALDO_CLAVE`… Si esa clave no está, el respaldo se
  hace igual, en claro»), `README.md:260-291` (restauración con `openssl enc -d … RESPALDO_CLAVE`, el recuadro «La clave
  del respaldo vive SOLO en SOPS» y la lista de variables que nombra `RESPALDO_CLAVE`). `README.md:260-277` es el
  procedimiento para abrir un `.sql.enc` heredado; el CHANGELOG lo cita por `2be9fde`, el commit de merge del PR #155.
- `tests/Feature/Seguridad/DespliegueConRespaldoTest.php`: el test «el respaldo se verifica antes de podar los
  anteriores» (dejado por A) y el test «el README explica cómo aplicar una migración en producción» (`:157-164`, aserción «La clave
  del respaldo vive SOLO en SOPS» en `:163` de `2be9fde`) cambian.
- `CHANGELOG.md:5` `## Sin publicar`, con entradas `### Seguridad (AAAA-MM-DD): …` (`:7`).
- `plataforma-graneros/deploy/respaldos/islas.conf:9`: este sistema es la isla `app-inclusion`
  (`restaurar-graneros.sh app-inclusion --archivo <archivo>.sql.gz.age`, `plataforma-graneros/docs/RESPALDOS.md:70-85`).
- `vars.RUTA_DESPLIEGUE` vale `/srv/app-inclusion/repo` (`gh variable get`). El `scp` del README usa esa ruta
  literal, no `$RUTA_DESPLIEGUE` (no existe en el equipo) ni `/srv/app-inclusion/respaldos/` (es la carpeta del nocturno).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: se agrega una etapa `tee` y una comprobación a una tubería de shell,
  y se cambia texto de documentación. No hay tipos ni variantes que intercambiar.

## Tarea 1: el volcado se verifica por su marca de cierre y la documentación remite a la restauración con age

Antes de cualquier comando de este plan: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Comprobar primero que A está aplicado:
`git log --oneline -3` muestra el commit de A, y `grep -c "# --- respaldo previo: inicio ---" .github/workflows/ci-cd.yml`
da `1`. Si no, detenerse y reportar.

Archivos que se tocan: `.github/workflows/ci-cd.yml`, `README.md`, `CHANGELOG.md`,
`tests/Unit/RespaldoPrevioCifradoTest.php`, `tests/Feature/Seguridad/DespliegueConRespaldoTest.php`. Nada más.

Preparación: la de A (`vendor/` ya está; no hace falta nada más).

### Test de aceptación (escribirlo PRIMERO, tal cual)

Reemplazar el archivo COMPLETO `tests/Unit/RespaldoPrevioCifradoTest.php` por el de abajo. Respecto del de A, este
archivo agrega lo siguiente y no quita ni relaja ninguna aserción de A:

- el modo `truncado` del doble de `mariadb-dump`;
- el caso «truncado» en el dataset de fallos;
- el test «(b) se verifica la marca de cierre…»;
- la excepción de redirección para la línea exacta del `tail` de la cola;
- `.cola` y `.fifo` entre los restos prohibidos;
- los tests del aviso del rollback y del README;
- el mensaje propio de cuelgue del FIFO en el timeout;
- (r5 de B) los dobles rotos de `tail` (falla al leer la cola) y `tee` (sale sin abrir el FIFO) con el parámetro
  `$roto`, y los casos «falta mkfifo», «falta tee» y «falta tail» en el dataset de fallos;
- (r5 de A) el filtro de redirecciones que también ve `1>`, `2>`, `&>` y `<>`, probado contra sí mismo, y el `-T` de
  `docker compose exec` en el caso sano.

Conserva todo lo endurecido en A: preámbulo leído del paso real, ningún `set +e` antes del bloque, filtro de
`/dev/null` que solo quita la redirección y sigue mirando la línea, casos «falta age» y «falta gzip», carpeta que ya
existía abierta, casos de comportamiento que en el CI nunca se saltan y (r4 de A) la revisión de todo el directorio de
la corrida, con cabecera de age, zcat y veto de `tee`/`cp`/`dd`/`install`. En B ese veto admite exactamente un
`| tee "$FIFO"`. El arquitecto lo derivó del archivo de A con
un script, y el diff entre ambos solo contiene lo propio de B.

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
 * @param  'ok'|'vacio'|'falla'|'truncado'|'minimo'  $modoDump
 * @param  'ok'|'falla'  $modoAge
 * @param  bool  $sembrar  deja antes respaldos viejos (cifrados y heredados) y uno ajeno
 * @param  ''|'age'|'gzip'|'mkfifo'|'tee'|'tail'  $falta  herramienta que no está en NINGÚN lado del PATH
 * @param  bool  $carpetaAbierta  deja antes respaldos/ en 0755 (como podría estar en el VPS)
 * @param  ''|'tail'|'tee'  $roto  `tail` que falla al leer la cola, o `tee` que sale sin abrir el FIFO
 * @return array{codigo: int, salida: string, bitacora: string, clave: string, respaldos: string, dir: string}
 */
function respaldoCifradoCorrer(string $modoDump = 'ok', string $modoAge = 'ok', bool $sembrar = false, string $falta = '', bool $carpetaAbierta = false, string $roto = ''): array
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
    if ($roto === 'tail') {
        // Falla SOLO al leer la cola (`-c`): vacía el FIFO para no dejar colgado al
        // `tee` y sale 1. Con otros argumentos (la retención, `-n +8`) delega en el
        // tail real, quitando $bin (el primer elemento) del PATH.
        file_put_contents("$bin/tail", <<<'SH'
#!/usr/bin/env bash
echo "tail $*" >> "$BITACORA"
if [ "${1:-}" = -c ]; then cat > /dev/null; exit 1; fi
PATH="${PATH#*:}" exec tail "$@"
SH);
        chmod("$bin/tail", 0755);
    }
    if ($roto === 'tee') {
        // Sale 1 sin abrir el FIFO: el `tail` de la cola queda bloqueado esperando
        // un escritor. El bloque tiene que terminarlo; si solo lo espera, se cuelga
        // y el timeout de abajo lo denuncia.
        file_put_contents("$bin/tee", <<<'SH'
#!/usr/bin/env bash
echo "tee $*" >> "$BITACORA"
exit 1
SH);
        chmod("$bin/tee", 0755);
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
        throw new RuntimeException('el bloque de respaldo se colgó (¿FIFO sin lector o sin escritor?): '.$proceso->getOutput().$proceso->getErrorOutput(), 0, $e);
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
    // /dev/null y la cola de 200 bytes que verifica el cierre): el cifrado
    // escribe con «age -o», nunca con «>».
    // Se quitan SOLO las redirecciones a /dev/null (con o sin descriptor, `>` o
    // `>>`); el resto de la línea se sigue mirando. `1>`, `2>`, `&>` y `<>` a
    // archivo también cuentan: el `>` vale con cualquier carácter delante salvo `-`.
    $redirige = fn (string $l): bool => preg_match('/(?<!-)>\s*[^&\s]/', (string) preg_replace('/(?:[0-9]|&)?>>?\s*\/dev\/null/', '', $l)) === 1;
    // El filtro se prueba a sí mismo: si alguien lo afloja, este control se pone rojo.
    foreach (['x 1> respaldos/v.tmp', 'x 2> respaldos/err.log', 'x &> respaldos/v.tmp', 'x <> respaldos/v.tmp', 'x >> respaldos/v', 'x > "$P" 2>/dev/null', 'x >/dev/null; date > respaldos/marca'] as $mala) {
        expect($redirige($mala))->toBeTrue("el filtro no ve la redirección de «{$mala}»");
    }
    foreach (['command -v "$b" >/dev/null || exit 1', 'x 2>/dev/null', 'x &>/dev/null', 'x >>/dev/null', 'x >/dev/null 2>&1', 'echo y >&2'] as $buena) {
        expect($redirige($buena))->toBeFalse("el filtro marca de más «{$buena}»");
    }
    $redirecciones = array_filter(
        explode("\n", respaldoCifradoBloqueSinComentarios()),
        fn (string $l): bool => $redirige($l) && trim($l) !== 'tail -c 200 < "$FIFO" > "$COLA" &',
    );
    expect(array_values($redirecciones))->toBe([]);

    // Ni otras formas de copiar el volcado a disco: tee, cp, dd, install. El único
    // tee permitido es el que alimenta el FIFO de la cola; el único mv, el renombre
    // del .parcial cifrado a su nombre final.
    expect(substr_count(respaldoCifradoBloqueSinComentarios(), '| tee "$FIFO"'))->toBe(1)
        ->and(preg_match_all('/(^|[\s|;&(])(tee|cp|dd|install)\s/m', str_replace('| tee "$FIFO"', '', respaldoCifradoBloqueSinComentarios())))->toBe(0)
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

it('(b) se verifica la marca de cierre del volcado en el flujo, sin SQL en claro en disco', function (): void {
    $bloque = respaldoCifradoBloqueSinComentarios();

    // La cola sale del flujo por un FIFO; se espera al tail (y su fallo corta)
    // ANTES de leerla. `wait "$PID_COLA" || true` de la rama de error no cuenta.
    $espera = strpos($bloque, 'if ! wait "$PID_COLA"; then');
    $cierre = strpos($bloque, "grep -qF -- '-- Dump completed on' \"\$COLA\"");
    expect($bloque)->toMatch('/\|\s*tee "\$FIFO"/')
        ->and($espera)->toBeInt()
        ->and($cierre)->toBeInt()
        ->and($espera < $cierre)->toBeTrue('el wait del tail tiene que ir antes de leer la cola')
        // Si la tubería falla, el tail se termina antes de esperarlo: nunca se cuelga.
        ->and($bloque)->toContain('kill "$PID_COLA"');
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

it('(d) corta el despliegue y no deja archivo si falla el volcado, sale vacío, truncado o bajo el piso, falla age, falta una herramienta o falla la cola', function (string $modoDump, string $modoAge, string $motivo, string $falta = '', string $roto = ''): void {
    $r = respaldoCifradoCorrer($modoDump, $modoAge, false, $falta, roto: $roto);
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
    'el volcado sale 0 pero truncado (sin marca de cierre)' => ['truncado', 'ok', 'truncado'],
    'el volcado trae cierre pero pesa menos de 512 bytes' => ['minimo', 'ok', 'bytes'],
    'age falla' => ['ok', 'falla', 'Falló el respaldo cifrado'],
    'falta age en el runner' => ['ok', 'ok', 'Falta «age»', 'age'],
    'falta gzip en el runner' => ['ok', 'ok', 'Falta «gzip»', 'gzip'],
    'falta mkfifo en el runner' => ['ok', 'ok', 'Falta «mkfifo»', 'mkfifo'],
    'falta tee en el runner' => ['ok', 'ok', 'Falta «tee»', 'tee'],
    'falta tail en el runner' => ['ok', 'ok', 'Falta «tail»', 'tail'],
    'tail falla al leer la cola' => ['ok', 'ok', 'No se pudo leer la cola', '', 'tail'],
    'tee sale sin abrir el FIFO (no se cuelga)' => ['ok', 'ok', 'Falló el respaldo cifrado', '', 'tee'],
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

Rojo, con A ya aplicado:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 --rojo './vendor/bin/pest --colors=never tests/Unit/RespaldoPrevioCifradoTest.php'
```

**El rojo vale solo si** Pest informa **26 tests: 10 fallidos y 16 aprobados**. Los 10 fallidos son estos, y fallan por
aserción:

- «(a) ningún volcado se escribe a un archivo que no termine en .age» (exige el `| tee "$FIFO"` que A no tiene);
- «(b) se verifica la marca de cierre del volcado en el flujo…»;
- el caso del dataset «el volcado sale 0 pero truncado (sin marca de cierre)»;
- los casos del dataset «falta mkfifo», «falta tee» y «falta tail» (el `for b in age gzip` de A no los nombra: con
  `mkfifo` o `tee` ausentes el bloque de A sale 0; sin `tail` la retención de A sale 127 sin `::error::` y deja el
  `.age`);
- los casos «tail falla al leer la cola» y «tee sale sin abrir el FIFO» (el bloque de A no usa ninguno de los dos y
  sale 0);
- «el aviso de restauración manual remite…»;
- «el README ya no documenta…».

Ningún fallo puede ser `ParseError`, `Error`, «Cannot redeclare» ni un timeout. Si no es así, detenerse y reportar.
El arquitecto lo corrió sobre una copia de `2be9fde` con A aplicado: `Tests: 5 failed, 16 passed (90 assertions)`. Con B aplicado, el Unit da `21 passed`.
Tras la r5 de B (cinco casos nuevos) el esperado pasa a `10 failed, 16 passed` y, con B aplicado, `26 passed`; esos
conteos se derivaron de la lectura de ambos bloques y **no se volvieron a correr**: si no coinciden, detenerse y
reportar. Mutantes esperados: sin el bloque `if ! wait "$PID_COLA"`, rojos el (b) del cierre y «tail falla al leer la
cola» (el mensaje sería el de truncado); sin `mkfifo`, `tee` o `tail` en el `for`, rojo su caso; sin el `kill` de la
rama de error, «tee sale sin abrir el FIFO» se cuelga hasta el timeout de 60 s del arnés y falla con su
`RuntimeException`.

### Implementación exigida

**1. Bloque con verificación de cierre.** En `.github/workflows/ci-cd.yml`, reemplazar TODO lo que hay desde
`# --- respaldo previo: inicio ---` hasta `# --- respaldo previo: fin ---` (ambas marcas incluidas) por este bloque,
**tal cual** (sangría de 10 espacios):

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
          for b in age gzip mkfifo tee tail; do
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
                  # Si tee murió sin abrir el FIFO, el tail sigue esperando un
                  # escritor: se termina antes de esperarlo, o el paso se cuelga.
                  kill "$PID_COLA" 2>/dev/null || true
                  wait "$PID_COLA" 2>/dev/null || true
                  echo "::error::Falló el respaldo cifrado previo a migrar: no se despliega."
                  exit 1
              fi
              if ! wait "$PID_COLA"; then
                  echo "::error::No se pudo leer la cola del volcado. No se despliega."
                  exit 1
              fi
              # Por debajo de 512 bytes solo hay cabecera de age y un gzip vacío
              # (el mismo piso de lib-respaldo.sh para MariaDB).
              TAMANO="$(stat -c %s "$PARCIAL" 2>/dev/null || echo 0)"
              if [ "$TAMANO" -lt 512 ]; then
                  echo "::error::El respaldo cifrado pesa ${TAMANO} bytes: el volcado salió vacío. No se despliega."
                  exit 1
              fi
              # Un mariadb-dump que sale 0 con el volcado cortado no trae el cierre.
              if ! grep -qF -- '-- Dump completed on' "$COLA"; then
                  echo "::error::El volcado salió truncado (sin «-- Dump completed on»). No se despliega."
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

Reglas del bloque: el `kill` + `wait` de la rama de error y el `if ! wait "$PID_COLA"; then` del camino feliz (antes del
`grep` de la cola) no se quitan ni se reordenan. Ninguna redirección `>` a archivo salvo `>/dev/null`, `2>/dev/null` y la línea exacta
`tail -c 200 < "$FIFO" > "$COLA" &`; no usar `tee >(…)`; el único `tee` es `| tee "$FIFO"` y no hay `cp`, `dd` ni
`install`; el único `mv` es `mv "$PARCIAL" "$DESTINO"`; ningún comentario ni `echo` con el carácter `>`; el subshell
`( … )` va como comando suelto; no poner un `trap … EXIT` en el script principal. El orden piso → cierre no se cambia:
el test espera «bytes» para el volcado vacío y «truncado» para el que no trae cierre.

**2. Aviso del rollback.** Reemplazar
`Restaurar la base es un paso MANUAL con el respaldo de esta corrida (${DESTINO:-(no se generó)}); el procedimiento está en el README, «Despliegue» → «Volver atrás a mano»."`
por
`Restaurar la base es un paso MANUAL con el respaldo cifrado de esta corrida (${DESTINO:-(no se generó)}), que se descifra FUERA del VPS: ver plataforma-graneros/docs/RESPALDOS.md (isla app-inclusion)."`

**3. README.**

- El paso 3 del despliegue, desde `3. **Respalda la base** antes de tocar nada: `mariadb-dump` a `respaldos/`, cifrado con`
  hasta `   en claro y con un aviso: contiene datos de salud (Ley 21.719).` inclusive, se reemplaza por:

```markdown
3. **Respalda la base** antes de tocar nada: `mariadb-dump | gzip | age` a
   `respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age`, cifrado con la clave **pública** del
   respaldo nocturno de plataforma-graneros, `600` y con retención de las 7 últimas
   copias. Si falta `age` en el runner, el volcado o el cifrado fallan, o el volcado
   sale vacío o truncado (sin su marca de cierre), **no se despliega**: no hay camino
   en claro (son datos de salud, Ley 21.719).
```

- Desde `Restaurar un respaldo cifrado (el sistema se baja antes; restaurar sobre una app` hasta
  `de entorno cifrado en SOPS, no de GitHub Secrets.` inclusive, se reemplaza por:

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

  Los comandos van con sangría de 4 espacios y no como bloque ```` ```bash ````. El test «los comandos del runbook
  llevan el override de producción» exige `COMPOSE_FILE` en todo bloque `bash` de «Despliegue» que nombre
  `docker compose`. Este bloque no lo nombra, pero así queda fuera de su alcance.

**4. CHANGELOG.** En `CHANGELOG.md`, justo después de `## Sin publicar` y su línea en blanco, antes de la primera
entrada `### Seguridad (2026-12-05)…`, agregar:

```markdown
### Seguridad (2026-12-06): el respaldo previo a migrar sale siempre cifrado con age

- El job `deploy` vuelca la base con `mariadb-dump --databases | gzip | age -r <clave pública>` a
  `respaldos/siredic-AAAAMMDD-HHMMSS.sql.gz.age` (600, carpeta 700). Antes, sin `RESPALDO_CLAVE` en el
  `.env`, el volcado quedaba **en claro** en el VPS con un simple aviso. Ahora, si falta `age`, el volcado
  falla, sale truncado o vacío, o el cifrado falla, **no se despliega**. Se restaura desde el equipo con
  `plataforma-graneros/docs/RESPALDOS.md` (isla `app-inclusion`); la clave privada nunca va al VPS.
- `RESPALDO_CLAVE` se mantiene en SOPS mientras quede algún `siredic-*.sql.enc` en el VPS: la retención
  (7 copias) los irá sacando. Para abrir uno heredado, ver «Restaurar un respaldo cifrado» en
  `git show 2be9fde:README.md` (líneas 260-277; `2be9fde` es el commit de merge del PR #155).
```

**5. Tests existentes** (`tests/Feature/Seguridad/DespliegueConRespaldoTest.php`). Reemplazos exactos sobre lo que dejó A.

(1) Reemplazar

```php
it('el respaldo se verifica antes de podar los anteriores', function () use ($ci): void {
    $yml = $ci();
    $posicionPiso = strpos($yml, '"$TAMANO" -lt 512');
```

por

```php
it('el respaldo se verifica de punta a punta antes de podar los anteriores', function () use ($ci): void {
    $yml = $ci();
    $posicionCierre = strpos($yml, "grep -qF -- '-- Dump completed on' \"\$COLA\"");
    $posicionPiso = strpos($yml, '"$TAMANO" -lt 512');
```

y, en el mismo test, reemplazar

```php
        ->toContain('"$TAMANO" -lt 512')             // volcado vacío
        ->and($posicionPiso)->toBeInt()
```

por

```php
        ->toContain('"$TAMANO" -lt 512')             // volcado vacío
        ->toContain('-- Dump completed on')          // volcado que sale 0 pero truncado
        ->and($posicionCierre)->toBeInt()
        ->and($posicionCierre)->toBeLessThan($posicionRenombre)
        ->and($posicionPiso)->toBeInt()
```

(2) En el test `'el README explica cómo aplicar una migración en producción'`, reemplazar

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

**6. Formato:** `vendor/bin/pint --dirty --format agent` (solo formato), y luego

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 './vendor/bin/pint --test tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

Todos los tests del repo que leen el workflow (los 8 archivos de A), en local:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 'grep -rlZ "ci-cd.yml" tests | xargs -0 ./vendor/bin/pest --colors=never'
```

Esperado: `Tests: 59 warnings, 36 passed`, código 0 (31 antes de la r5; los 5 casos nuevos son del Unit). **Si falla un test fuera de los cinco archivos de esta tarea,
detenerse y reportar; no editarlo.**

Verde:

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b 1 './vendor/bin/pest --colors=never tests/Unit/RespaldoPrevioCifradoTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/PlataformaPhpRealTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

Esperado: `Tests: 15 warnings, 36 passed`, código 0 (26 del Unit; el arquitecto obtuvo `31 passed` con 21 del Unit antes de la r5). Los
«warnings» son de PHPUnit y ya están en `develop`. Sin el chequeo de cierre, el test da 2 rojos (mutante comprobado).

Commit: `git -c core.fsmonitor=false commit --only -- .github/workflows/ci-cd.yml README.md CHANGELOG.md tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php`
con mensaje en español, p. ej. «Verifica la marca de cierre del respaldo previo sin dejar SQL en claro y documenta la
restauración con age».

## Verificación final

```bash
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final './vendor/bin/pest --colors=never tests/Unit/RespaldoPrevioCifradoTest.php tests/Unit/RedisReinicioEnCiTest.php tests/Unit/PlataformaPhpRealTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/ci-cd.yml'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final 'sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" .github/workflows/ci-cd.yml | shellcheck -S warning -s bash -'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final 'rutas=(.github README.md docs); [ -e .ai ] && rutas+=(.ai); grep -rn -e "RESPALDO_CLAVE" -e "openssl enc" "${rutas[@]}"; rc=$?; [ "$rc" -eq 1 ]'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final 'grep -rlZ "ci-cd.yml" tests | xargs -0 ./vendor/bin/pest --colors=never'
bash $S/verificar.sh respaldo-cifrado-obligatorio-b final './vendor/bin/pint --test tests/Unit/RespaldoPrevioCifradoTest.php tests/Feature/Seguridad/DespliegueConRespaldoTest.php'
```

El arquitecto corrió los seis sobre la copia con A y B aplicados: todos salen 0. (`CHANGELOG.md` nombra
`RESPALDO_CLAVE` a propósito y no entra en el grep.)

## Prerrequisito del merge a `main` (lo hace el coordinador)

El mismo de A, ahora con `mkfifo`, `tee` y `tail`. El runner de `app-inclusion` tiene que resolver `age`, `gzip`, `mkfifo`, `tee` y `tail` con el
PATH de su servicio (el `.path` del runner). Si no, se ajusta el runner antes del merge. El informe de cierre lo dice.
Siguen valiendo los prerrequisitos de la clave de A: búsqueda de `CLAVE_AGE` en el VPS, confirmación de César con
`age-keygen -y` y la prueba de punta a punta.

## Fuera de alcance

- Lo de A (cifrado obligatorio, `--databases`, retención, comprobación de herramientas): ya está en A.
- Volcados en claro heredados, `RESPALDO_CLAVE` en SOPS: ver «Fuera de alcance» de A. El informe de cierre repite el
  aviso a César, con el inventario de solo lectura
  (`ls -l /srv/app-inclusion/repo/respaldos/siredic-*.sql /srv/app-inclusion/repo/respaldos/.tmp-*`).
- Restauración automática en el rollback, subir el volcado a R2 o cambiar el nombre al formato del nocturno.
- Push, PR y merge: los hace el coordinador, con A y B juntos.

## Objeciones descartadas

Ver la sección de A: es la misma historia (r1 a r3) y está repartida. Las que tocan B:

- **r1-2, `tee >(tail …)` como en `lib-respaldo.sh:245`:** se porta la verificación, pero con FIFO y `wait`, por la
  carrera de la sustitución de proceso. Probado en bash: el caso sano deja solo el `.age`; truncado, volcado que falla
  y age que falla salen con 1, sin restos y sin cuelgue.
- **r1-3, ruta del `scp`:** `/srv/app-inclusion/repo/respaldos/`, no la carpeta del nocturno.
- **Sincronización con A (r1 a r3 de A):** el test de B lleva todo lo endurecido en A; ver la nota del test de aceptación.
- **r3-5:** aplicada. La entrada del CHANGELOG nombra `2be9fde` como el commit de merge del PR #155.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto. Sin `composer install`.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes (fuera de los reemplazos
  exactos que este plan indica); si un test parece equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.

## Respuesta a la crítica ronda 5

Crítica de otra casa (Gemini vía agy), ronda 5 de B: 4 de fondo. Se aplican las cuatro. B queda sincronizado con la r5
de A (filtro de redirecciones probado contra sí mismo, `-T` en el caso sano, `--colors=never`).

- **1 (fondo, aceptada).** `toContain('wait "$PID_COLA"')` lo satisfacía la rama de error (`wait "$PID_COLA" || true`).
  El (b) del cierre exige ahora `if ! wait "$PID_COLA"; then` **antes** del `grep` de la cola (por posición), y el
  arnés recibe `$roto = 'tail'`: un `tail` que vacía el FIFO y sale 1 solo con `-c` (la retención usa el real). Caso
  nuevo «tail falla al leer la cola», con motivo `No se pudo leer la cola`; sin el bloque del `wait`, el mismo caso
  daría el mensaje de truncado y queda rojo.
- **2 (fondo, aceptada).** `$falta` admite `mkfifo` y el dataset trae «falta mkfifo en el runner».
- **3 (fondo, aceptada).** Es real: simulado en bash con el bloque extraído de este plan y un `tee` que sale 1 sin
  abrir el FIFO, el bloque **sin** `kill` se colgó hasta el `timeout 15` (salida 124); con
  `kill "$PID_COLA" 2>/dev/null || true` antes del `wait` de la rama de error sale 1 con
  `::error::Falló el respaldo cifrado…` y sin restos. La misma simulación dio el caso sano (solo el `.age`) y el `tail`
  roto (`::error::No se pudo leer la cola…`, sin restos). El `for` comprueba también `tee` y `tail`; casos nuevos
  «falta tee», «falta tail» y «tee sale sin abrir el FIFO (no se cuelga)» (`$roto = 'tee'`). El filtro nuevo de
  redirecciones, pasado por `php` sobre el bloque, solo marca la línea exceptuada del `tail` de la cola.
- **4 (fondo, aceptada).** `! grep …` convertía un error de `grep` (salida 2) en verde. Hoy `.ai`, `docs`,
  `README.md` y `.github` existen en el worktree, pero el comando exige ahora salida exactamente 1 e incluye `.ai`
  solo si existe.
- Conteos: el rojo pasa a `26 tests: 10 failed, 16 passed` y el verde a `26 passed` en el Unit (36 en los comandos de
  4 y de 8 archivos). Se derivaron leyendo los dos bloques y no se volvieron a correr con Pest; si no coinciden,
  detenerse y reportar.

Decisiones pendientes de César: ninguna nueva. El prerrequisito del runner suma `tee` y `tail` (coreutils, casi
seguro presentes), y lo comprueba el coordinador.

PLAN_LISTO
