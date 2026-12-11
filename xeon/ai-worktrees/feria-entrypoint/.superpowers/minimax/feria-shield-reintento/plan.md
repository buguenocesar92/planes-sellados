# Plan: feria-shield-reintento

Repo: `feria-graneros` (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/feria-entrypoint`, rama
`bugfix/claude-shield-generate-reintento-20261206`, base `d2f175f` (origin/develop).
Decisión de César (2026-12-06): en el arranque de producción `shield:generate` no puede fallar en silencio.
Se quita el `|| true`, se reintenta UNA vez con log claro y, si el reintento también falla, el arranque se corta
(exit ≠ 0) diciendo qué falló.

Zona sensible: sí (entrypoint de producción)

## Docker permitido: no

## Datos de cliente: no

## Historial de crítica

- Primer sellado (2026-12-06): OBJECIONES de Opus en `critica-plan.md` de este slug y del gemelo
  (`lic-shield-reintento`), mismo diseño. Todas aplicadas en los dos planes:
  1. Doble de `sleep` que no servía en el ash de busybox (`make test` corre en la imagen Alpine): ahora se
     inyecta como función de shell tras `set -e`, con aserción de que la inyección ocurrió, y el test acepta
     `SHELL_DE_PRUEBA="busybox sh"`. Se registra una corrida con busybox (1.5). Medido: 4/4 con dash y con busybox.
  2. Cifras de aserciones como criterio de parada: quitadas. Se exige solo el recuento de tests.
  3. (c) exige que el `Permission denied` de AMBOS intentos llegue a stderr (2 apariciones).
  4. (b) exige `<paso>: listo al segundo intento`.
  5. Los avisos de reintento y de aborto se comprueban contra stderr (`errores`), no contra la salida mezclada.
  6. El aborto exige `Falló dos veces: <paso>` con el nombre del paso: «permisos de Shield» solo pasaba siempre
     porque el script ya lo imprime en el `echo "🛡  Generando permisos de Shield…"`.
  7. `.superpowers/` ignorado: paso registrado `git check-ignore` antes del commit (1.9).
  8. Prosa de 1.1 corregida (el primer caso lee el texto; los tres siguientes ejecutan).
- Segundo sellado (2026-12-06): OBJECIONES de Opus (6), todas aplicadas:
  1. La espera tiene que ir ENTRE los dos intentos: `assertEsperaCortaUnaVez` comprueba por orden de líneas en
     `llamadas` que el `sleep` va después del primer `shield:generate` y antes del segundo.
  2. (c) exige exactamente `exit 1` (`assertSame(1, …)`), no cualquier ≠ 0.
  3. (b) exige que NO aparezca `Falló dos veces` en stderr y busca el `✅` en stdout (clave `normal`).
  4. Formato: el `CLAUDE.md` del repo (`:200-201`) prohíbe `pint --test` y manda `vendor/bin/pint --format agent`.
     1.8 usa eso; criterio: exit 0 (si reformatea, se acepta).
  5. Inventario reproducible de los tests que leen el entrypoint, registrado antes de 1.6 (paso 1.6a).
  6. `reporte.md` lleva una sección obligatoria «Riesgo de despliegue».
- Mutantes medidos por el arquitecto con el cambio aplicado (cada uno revertido; ocho): stderr silenciado en el
  primer intento → 1 fallo; avisos a stdout → 2 fallos; sin la línea `✅` → 1 fallo; aborto sin el nombre del paso
  → 1 fallo; espera ANTES del primer intento → 3 fallos; `exit 2` al abortar → 1 fallo; `✅` a stderr → 1 fallo;
  aviso de aborto tras un reintento exitoso → 1 fallo. El test los detecta todos.

## Diagnóstico

1. `docker/docker-entrypoint.prod.sh:92` corre
   `como_app php artisan shield:generate --all --option=permissions --panel=feria --no-interaction || true`.
   El `|| true` se traga cualquier salida ≠ 0: un fallo de permisos (usuario `www-data` sin escritura, base que
   rechaza el INSERT, configuración rota) deja arrancar el contenedor sin permisos nuevos y sin que el log lo marque
   como error.
2. Contexto del script (leído completo):
   - `set -e` en `:9` (sin `-u`). Shebang `#!/bin/sh` (en la imagen es ash de Alpine, por `su-exec`; los tests corren
     con `sh` del host, dash en Ubuntu).
   - `como_app()` en `:14-16`: `su-exec "$APP_USER" "$@"`.
   - Estilo de log: `echo` con emoji al principio (`⏳`, `🔎`, `🛡`, `👥`, `⚠️`).
     Los errores van a stderr con `❌` y `exit 1`: es el patrón del bucle de MariaDB (`:65-75`, tope de 60
     intentos, imprime el último error con `printf … | tail -n 20 >&2`). La función nueva sigue ese estilo.
   - Después de Shield sigue `como_app php artisan db:seed --class=PermisosRolesSeeder --force` (`:98`), sin
     `|| true`: con `set -e` un fallo ahí ya corta el arranque.
   - `database/seeders/PermisosRolesSeeder.php:33` y `app/Console/Commands/ProvisionProduccion.php:42` también llaman
     `Artisan::call('shield:generate', …)` sin mirar el código de salida. Ver «Fuera de alcance».

3. Candados existentes que leen este entrypoint y que el cambio NO puede romper:
   - `tests/Feature/CiPruebaLasPoliciesDelRepoTest.php:53-74`: TODA línea no comentada con `shield:generate` tiene que
     llevar `--option=permissions`. Por eso la invocación nueva va en una línea y el texto de la función no nombra
     `shield:generate`.
   - `tests/Feature/ArranqueDeProduccionTest.php:82-88`: el bucle `until salida=$(como_app php artisan db:show 2>&1); do`.
   - `tests/Unit/MigracionesNuncaSolasTest.php`: el script no migra, solo `migrate:status`.
   - `tests/Unit/MitigacionPhp2ShellTest.php`: `--max-requests=100` en el `octane:start`.
   - `tests/Feature/AuditoriaDeDependenciasBloqueaTest.php`: el motivo escrito junto a `policy.advisories.block false`.
   - `tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` solo nombra el entrypoint en un comentario y necesita
     base de datos con permisos sembrados: no se corre en local; no depende del texto del script.
   - Ninguno de estos ejecuta el entrypoint de producción: hasta hoy nadie probaba su comportamiento.

## Diseño

- Una función nueva `con_un_reintento "<paso>" <comando…>` justo debajo de `como_app()`: intenta; si falla, escribe a
  stderr `⚠️  Falló: <paso>. Se reintenta una vez en 5 segundos...`, `sleep 5` (fijo), segundo intento; si pasa
  escribe `✅ <paso>: listo al segundo intento.`; si falla escribe a stderr
  `❌ Falló dos veces: <paso>. Se aborta el arranque; el error del comando está justo arriba.` y `exit 1`.
- La salida del comando NO se redirige: el error real (p. ej. `Permission denied`) queda en el log del contenedor.
- La invocación queda en UNA línea (los candados que buscan `shield:generate` línea a línea la siguen viendo con
  `--option=permissions`):
  `con_un_reintento "generar los permisos de Shield (panel feria)" como_app php artisan shield:generate --all --option=permissions --panel=feria --no-interaction`
- `if "$@"` desactiva `set -e` dentro del intento a propósito (así se puede reintentar); `exit 1` dentro de la
  función termina el script entero. Sin bucles, una sola espera de 5 s.

## Patrones de diseño (Refactoring Guru)

- **¿Amerita un patrón? No.** Es una función de shell de 15 líneas con un reintento fijo y un solo consumidor. Un
  Strategy para la política de reintentos o un Decorator sobre el comando serían ceremonia sin beneficio.

## Entorno

- **Sin `.env`** (el harness no deja crearlo y no hace falta: `tests/Unit` no arranca Laravel). No leas, crees ni
  edites ningún `.env`.
- **Sin Docker** (`## Docker permitido: no`), sin `gh`, sin red, sin push ni PR. No toques `.githooks/`.
- No borres nada en `/tmp` (el test limpia solo su propio directorio temporal en `tearDown`).
- **`/tmp` sin inodos.** El 2026-12-06 `/tmp` llegó al 100 % de inodos (`df -i /tmp`) por trabajo ajeno, y el test
  falla de forma espuria porque no puede crear su directorio temporal (medido en el gemelo: 10 fallos falsos en la no
  regresión). Antes de 1.2 corre `df -i /tmp`; si `IUse%` es 100 %, prefija cada comando de Pest con
  `TMPDIR=/home/cesar/.cache/feria-shield-reintento-tmp` (créalo con `mkdir -p`; el test usa `sys_get_temp_dir()`) y
  anótalo en `reporte.md`. Si ni así puedes correr comandos, `bloqueo.md` y PARA. No borres nada en `/tmp`.
- `vendor/` ya está instalado en el worktree (lo dejó el arquitecto; está ignorado por git). Si faltara:
  `PATH=/tmp/pest-privado-develop-verde/bin:$PATH /tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer/composer install --no-interaction --no-scripts --no-progress -d /home/cesar/ai-worktrees/feria-entrypoint`.
- PHP: `/tmp/pest-privado-develop-verde/bin/php` (8.5.13). Todos los comandos llevan
  `PATH=/tmp/pest-privado-develop-verde/bin:$PATH`.
- Rutas absolutas; nunca encadenes un cambio de directorio con `&&` (lo bloquea un hook). `verificar.sh` ya corre en
  la raíz del repo (la ubica con `git rev-parse --show-toplevel`, así que lánzalo con el directorio actual en `/home/cesar/ai-worktrees/feria-entrypoint`);
  para git fuera de `verificar.sh` usa `git -C /home/cesar/ai-worktrees/feria-entrypoint`.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- `verificacion.txt` es de solo anexar. Reporte: `/home/cesar/ai-worktrees/feria-entrypoint/.superpowers/minimax/feria-shield-reintento/reporte.md`.
  Bloqueo: `/home/cesar/ai-worktrees/feria-entrypoint/.superpowers/minimax/feria-shield-reintento/bloqueo.md` (escríbelo y PARA ante cualquier desviación de las
  cifras de abajo, un hook que bloquea o un escáner con salida ≠ 0).
- Alcance cerrado: solo `docker/docker-entrypoint.prod.sh`, `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php`
  (nuevo) y `CHANGELOG.md`.

## Tarea 1: un reintento para shield:generate en el arranque de producción

### 1.1 Test nuevo: `tests/Unit/EntrypointDeProduccionReintentaShieldTest.php`

Créalo con EXACTAMENTE este contenido. El primer caso lee el texto del script; los tres siguientes EJECUTAN una copia
del entrypoint real de principio a fin (hasta el `exec` de Octane) con `/app` reescrito a un directorio temporal,
dobles primero en el PATH de `su-exec` (descarta el usuario y ejecuta el resto) y `php` (anota cada llamada;
`shield:generate` falla las primeras `FALLOS_SHIELD` veces con un `Permission denied` a stderr), y `sleep`
reemplazado por una función de shell inyectada tras `set -e` (anota y no duerme; en el ash de busybox `sleep` es un
comando interno y un doble en el PATH no se usaría). Intérprete: `sh`, o el de `SHELL_DE_PRUEBA` (p. ej.
`busybox sh`). Mismo patrón que `tests/Unit/EntrypointDeDesarrolloNoTocaProduccionTest.php` (Symfony Process con
arreglo, sin shell intermedio).

```php
<?php

declare(strict_types=1);

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;
use Symfony\Component\Process\Process;

/**
 * El entrypoint de PRODUCCIÓN genera los permisos de Shield en cada arranque.
 * Hasta este candado la orden terminaba en `|| true`: si fallaba (permisos del
 * usuario de la app, base que no acepta escrituras, configuración rota) el
 * contenedor arrancaba igual, sin permisos nuevos y sin que nada lo dijera.
 *
 * Ahora se intenta, si falla se reintenta UNA vez tras una espera corta y fija,
 * y si vuelve a fallar el arranque se corta (salida ≠ 0) diciendo qué falló.
 *
 * El primer caso lee el texto del script; los tres siguientes EJECUTAN una
 * copia con `/app` apuntando a un directorio temporal, dobles de `su-exec` y
 * `php` primero en el PATH y `sleep` reemplazado por una función de shell
 * inyectada en la copia (en el ash de busybox `sleep` es un comando interno y
 * un doble en el PATH no se usaría; una función sí, en dash y en ash). El doble
 * de `php` hace fallar `shield:generate` las veces que pida FALLOS_SHIELD.
 *
 * Intérprete: `sh` del sistema; con SHELL_DE_PRUEBA="busybox sh" se prueba con
 * el ash de busybox, el shell de la imagen Alpine.
 */
class EntrypointDeProduccionReintentaShieldTest extends TestCase
{
    private const SCRIPT = __DIR__.'/../../docker/docker-entrypoint.prod.sh';

    /** El nombre del paso que el entrypoint le da a la generación de permisos. */
    private const PASO = 'generar los permisos de Shield (panel feria)';

    /** Tope para la espera entre intentos: «corta» no puede ser un minuto. */
    private const ESPERA_MAXIMA_SEGUNDOS = 10;

    private string $raiz = '';

    protected function tearDown(): void
    {
        if ($this->raiz !== '' && is_dir($this->raiz)) {
            (new Process(['rm', '-rf', $this->raiz]))->run();
        }

        parent::tearDown();
    }

    public function test_el_script_ya_no_silencia_shield_generate_con_or_true(): void
    {
        $lineas = array_values(array_filter(
            $this->lineasDeCodigo(),
            static fn (string $linea): bool => str_contains($linea, 'shield:generate'),
        ));

        $this->assertCount(1, $lineas, 'Se esperaba exactamente una orden `shield:generate` en el entrypoint de producción.');
        $this->assertDoesNotMatchRegularExpression(
            '/\|\|\s*true/',
            $lineas[0],
            'shield:generate sigue terminando en `|| true`: un fallo pasa en silencio.'
        );
    }

    public function test_si_shield_generate_pasa_a_la_primera_sigue_con_un_solo_intento(): void
    {
        $corrida = $this->ejecutar(0);

        $this->assertSame(0, $corrida['codigo'], "El entrypoint dejó de arrancar:\n".$corrida['salida']);
        $this->assertSame(1, $this->cuantas('shield:generate', $corrida['llamadas']), "Se esperaba un solo intento:\n".$corrida['llamadas']);
        $this->assertSame(0, $this->cuantas('sleep ', $corrida['llamadas']), 'Sin fallo no hay espera.');
        $this->assertStringNotContainsString('Se reintenta', $corrida['salida']);
        $this->assertSigueHastaOctane($corrida);
    }

    public function test_si_falla_el_primer_intento_reintenta_una_vez_y_sigue(): void
    {
        $corrida = $this->ejecutar(1);

        $this->assertSame(0, $corrida['codigo'], "Un fallo pasajero no puede cortar el arranque:\n".$corrida['salida']);
        $this->assertSame(2, $this->cuantas('shield:generate', $corrida['llamadas']), "Se esperaban dos intentos:\n".$corrida['llamadas']);
        $this->assertStringContainsString('Falló: '.self::PASO.'. Se reintenta una vez', $corrida['errores'], 'El aviso de reintento tiene que ir a stderr y nombrar el paso.');
        $this->assertStringContainsString(self::PASO.': listo al segundo intento', $corrida['normal'], 'El éxito del reintento tiene que verse en el log, por stdout.');
        $this->assertStringNotContainsString('Falló dos veces', $corrida['errores'], 'Un reintento exitoso no puede anunciar un aborto.');
        $this->assertEsperaCortaUnaVez($corrida['llamadas']);
        $this->assertSigueHastaOctane($corrida);
    }

    public function test_si_fallan_los_dos_intentos_el_arranque_se_corta_diciendo_que_fallo(): void
    {
        $corrida = $this->ejecutar(2);

        $this->assertSame(1, $corrida['codigo'], "Dos fallos seguidos tienen que cortar el arranque con exit 1:\n".$corrida['salida']);
        $this->assertSame(2, $this->cuantas('shield:generate', $corrida['llamadas']), "Un reintento, no más:\n".$corrida['llamadas']);
        $this->assertEsperaCortaUnaVez($corrida['llamadas']);
        $this->assertStringContainsString('Falló dos veces: '.self::PASO, $corrida['errores'], 'El mensaje de aborto tiene que ir a stderr y decir QUÉ falló.');
        $this->assertSame(
            2,
            substr_count($corrida['errores'], 'Permission denied (doble de prueba)'),
            'La salida de error de AMBOS intentos tiene que quedar en el log, no tragada.'
        );
        $this->assertStringNotContainsString('db:seed', $corrida['llamadas'], 'Tras el aborto no puede seguir sembrando roles.');
        $this->assertStringNotContainsString('octane:start', $corrida['llamadas'], 'Tras el aborto no puede levantar Octane.');
    }

    /**
     * @param  array{salida: string, normal: string, errores: string, llamadas: string, codigo: int|null}  $corrida
     */
    private function assertSigueHastaOctane(array $corrida): void
    {
        $this->assertStringContainsString('octane:start', $corrida['llamadas'], "No llegó a levantar Octane:\n".$corrida['llamadas']);
        $this->assertLessThan(
            strpos($corrida['llamadas'], 'db:seed'),
            strrpos($corrida['llamadas'], 'shield:generate'),
            'Los permisos de Shield tienen que generarse antes de sembrar los roles.'
        );
    }

    private function assertEsperaCortaUnaVez(string $llamadas): void
    {
        $this->assertSame(1, preg_match_all('/^sleep (\d+)$/m', $llamadas, $esperas), "Se esperaba exactamente una espera entre intentos:\n".$llamadas);
        $this->assertGreaterThan(0, (int) $esperas[1][0]);
        $this->assertLessThanOrEqual(self::ESPERA_MAXIMA_SEGUNDOS, (int) $esperas[1][0], 'La espera entre intentos tiene que ser corta.');

        // La espera va ENTRE los dos intentos: ni antes del primero ni después del segundo.
        $lineas = explode("\n", trim($llamadas));
        $intentos = array_keys(array_filter($lineas, static fn (string $linea): bool => str_contains($linea, 'shield:generate')));
        $espera = array_key_first(array_filter($lineas, static fn (string $linea): bool => str_starts_with($linea, 'sleep ')));
        $this->assertCount(2, $intentos, "Se esperaban dos intentos:\n".$llamadas);
        $this->assertGreaterThan($intentos[0], $espera, 'La espera tiene que ir después del primer intento.');
        $this->assertLessThan($intentos[1], $espera, 'La espera tiene que ir antes del segundo intento.');
    }

    private function cuantas(string $aguja, string $llamadas): int
    {
        return substr_count($llamadas, $aguja);
    }

    /**
     * Las líneas que son código: los comentarios nombran las órdenes en prosa.
     *
     * @return list<string>
     */
    private function lineasDeCodigo(): array
    {
        return array_values(array_filter(
            explode("\n", (string) file_get_contents(self::SCRIPT)),
            static fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
        ));
    }

    /**
     * Ejecuta una copia del entrypoint con `/app` en un directorio temporal ya
     * «instalado» (vendor) y los dobles en su lugar.
     *
     * @return array{salida: string, normal: string, errores: string, llamadas: string, codigo: int|null}
     */
    private function ejecutar(int $fallosShield): array
    {
        $this->raiz = sys_get_temp_dir().'/entrypoint-prod-'.bin2hex(random_bytes(6));
        $app = $this->raiz.'/app';
        $bin = $this->raiz.'/bin';
        $llamadas = $this->raiz.'/llamadas';
        $intentos = $this->raiz.'/intentos-shield';

        foreach (['vendor', 'public', 'storage', 'bootstrap'] as $directorio) {
            mkdir($app.'/'.$directorio, 0o755, true);
        }
        mkdir($bin, 0o755, true);

        $dobles = [
            // Baja de privilegios simulada: descarta el usuario y ejecuta el resto.
            'su-exec' => ['shift', 'exec "$@"'],
            // Anota la llamada; `shield:generate` falla las primeras FALLOS_SHIELD veces.
            'php' => [
                'echo "php $*" >> '.escapeshellarg($llamadas),
                'case "$*" in',
                '  *shield:generate*)',
                '    echo x >> '.escapeshellarg($intentos),
                '    if [ "$(wc -l < '.escapeshellarg($intentos).')" -le "$FALLOS_SHIELD" ]; then',
                '      echo "SQLSTATE[42000]: Permission denied (doble de prueba)" >&2',
                '      exit 1',
                '    fi',
                '    ;;',
                'esac',
                'exit 0',
            ],
        ];

        foreach ($dobles as $nombre => $cuerpo) {
            file_put_contents($bin.'/'.$nombre, "#!/bin/sh\n".implode("\n", $cuerpo)."\n");
            chmod($bin.'/'.$nombre, 0o755);
        }

        $script = (string) preg_replace(
            '#(?<=[\s"\'=>(:])/app(?=[/\s"\';]|$)#m',
            $app,
            (string) file_get_contents(self::SCRIPT),
        );

        // La espera se anota y no se duerme: el test no puede tardar. Va como
        // función de shell justo después de `set -e`, porque en ash `sleep` es un
        // comando interno y un doble en el PATH no se usaría.
        $script = (string) preg_replace(
            '/^set -e$/m',
            "set -e\nsleep() { echo \"sleep \$*\" >> ".escapeshellarg($llamadas).'; }',
            $script,
            1,
        );
        $this->assertStringContainsString("\nsleep() {", $script, 'No se pudo inyectar el doble de `sleep`: el script ya no tiene `set -e` en su propia línea.');

        file_put_contents($this->raiz.'/docker-entrypoint.prod.sh', $script);

        $interprete = explode(' ', (string) (getenv('SHELL_DE_PRUEBA') ?: 'sh'));

        $proceso = new Process([...$interprete, $this->raiz.'/docker-entrypoint.prod.sh'], $app, [
            'PATH' => $bin.':'.(getenv('PATH') ?: '/usr/bin:/bin'),
            'FALLOS_SHIELD' => (string) $fallosShield,
        ], null, 30);
        $proceso->run();

        return [
            'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
            'normal' => $proceso->getOutput(),
            'errores' => $proceso->getErrorOutput(),
            'llamadas' => is_file($llamadas) ? (string) file_get_contents($llamadas) : '',
            'codigo' => $proceso->getExitCode(),
        ];
    }
}
```

### 1.2 Rojo (antes de tocar el script)

```bash
bash $S/verificar.sh feria-shield-reintento 1 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php --colors=never'
```

Recuento exacto esperado (medido por el arquitecto sobre `d2f175f`, con dash y con busybox): **`3 failed, 1 passed`**.
El criterio es el recuento de tests; el de aserciones no es criterio de parada.
- Falla `el script ya no silencia shield generate con or true` (la línea termina en `|| true`).
- Falla `si falla el primer intento reintenta una vez y sigue` con `Failed asserting that 1 is identical to 2`.
- Falla `si fallan los dos intentos el arranque se corta diciendo que fallo` con `Failed asserting that 0 is identical to 1`.
- Pasa `si shield generate pasa a la primera sigue con un solo intento`.

Comprueba la cifra: `command grep -cE 'Tests: +3 failed, 1 passed \(' /home/cesar/ai-worktrees/feria-entrypoint/.superpowers/minimax/feria-shield-reintento/verificacion.txt`
tiene que dar `1`. Cualquier otra cifra → `bloqueo.md` y PARA.

### 1.3 Implementación mínima en `docker/docker-entrypoint.prod.sh`

Reemplazo A. Reemplaza exactamente (aparece una vez):

```sh
como_app() {
    su-exec "$APP_USER" "$@"
}
```

por:

```sh
como_app() {
    su-exec "$APP_USER" "$@"
}

# Un paso del arranque que NO puede fallar en silencio. Se intenta; si falla, se
# reintenta UNA vez tras una espera corta y fija (un tropiezo pasajero de la base
# al arrancar); si vuelve a fallar, se corta el arranque diciendo qué falló. La
# salida del comando queda en el log tal cual: un fallo de permisos tiene que verse.
con_un_reintento() {
    paso="$1"
    shift
    if "$@"; then
        return 0
    fi
    echo "⚠️  Falló: $paso. Se reintenta una vez en 5 segundos..." >&2
    sleep 5
    if "$@"; then
        echo "✅ $paso: listo al segundo intento."
        return 0
    fi
    echo "❌ Falló dos veces: $paso. Se aborta el arranque; el error del comando está justo arriba." >&2
    exit 1
}
```

Reemplazo B. Reemplaza exactamente (aparece una vez):

```sh
como_app php artisan shield:generate --all --option=permissions --panel=feria --no-interaction || true
```

por:

```sh
con_un_reintento "generar los permisos de Shield (panel feria)" como_app php artisan shield:generate --all --option=permissions --panel=feria --no-interaction
```

No cambies nada más del script.

### 1.4 Verde

```bash
bash $S/verificar.sh feria-shield-reintento 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php --colors=never'
```

Esperado (medido): **`4 passed`** sin `failed`, exit 0. Compruébalo con
`command grep -cE 'Tests: +4 passed \(' /home/cesar/ai-worktrees/feria-entrypoint/.superpowers/minimax/feria-shield-reintento/verificacion.txt` ≥ 1.

### 1.5 El shell de la imagen: sintaxis y test con el ash de busybox

```bash
bash $S/verificar.sh feria-shield-reintento 1 'sh -n docker/docker-entrypoint.prod.sh && busybox sh -n docker/docker-entrypoint.prod.sh && echo SINTAXIS_OK'
bash $S/verificar.sh feria-shield-reintento 1 'SHELL_DE_PRUEBA="busybox sh" PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php --colors=never'
```

Esperado: `SINTAXIS_OK` y **`4 passed`** sin `failed` con busybox (medido), ambos exit 0. Es la ruta de `make test`,
que corre la suite dentro de la imagen Alpine.

### 1.6a Inventario de los tests que leen el entrypoint (registrado antes de 1.6)

```bash
bash $S/verificar.sh feria-shield-reintento 1 'git grep --untracked -l docker-entrypoint.prod.sh -- tests | sort && test "$(git grep --untracked -l docker-entrypoint.prod.sh -- tests | sort | tr "\n" " ")" = "tests/Feature/ArranqueDeProduccionTest.php tests/Feature/AuditoriaDeDependenciasBloqueaTest.php tests/Feature/CiPruebaLasPoliciesDelRepoTest.php tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php tests/Unit/EntrypointDeProduccionReintentaShieldTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/MitigacionPhp2ShellTest.php "'
```

Esperado (medido con el test nuevo ya creado): exit 0 con exactamente esta lista: los cinco archivos de 1.6 que no son
el test nuevo, `tests/Feature/ShieldGenerateEscribeLasMismasClavesTest.php` (excluido de 1.6: solo nombra el
entrypoint en un comentario y necesita base con permisos sembrados) y el test nuevo. `--untracked` hace falta porque
el test nuevo aún no está en el índice. Cualquier archivo extra o faltante → `bloqueo.md` y PARA (habría un candado
que la no regresión no corre).

### 1.6 No regresión (todos los tests que leen este entrypoint)

```bash
bash $S/verificar.sh feria-shield-reintento 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/MitigacionPhp2ShellTest.php tests/Feature/CiPruebaLasPoliciesDelRepoTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/AuditoriaDeDependenciasBloqueaTest.php --colors=never'
```

Esperado (medido con el cambio aplicado): **`41 passed`** sin `failed`, exit 0. Compruébalo con
`command grep -cE 'Tests: +41 passed \(' /home/cesar/ai-worktrees/feria-entrypoint/.superpowers/minimax/feria-shield-reintento/verificacion.txt` ≥ 1. Sin el test nuevo, la base da `37 passed` (medido): el cambio no rompe ninguno de los 37.

### 1.7 CHANGELOG.md

Reemplaza exactamente (aparece una vez):

```text
### 2026-12-06 · Dependencias
```

por:

```text
### 2026-12-06 · Arranque de producción

- **`shield:generate` ya no falla en silencio al arrancar.** Terminaba en `|| true`: un fallo (permisos, base,
  configuración) dejaba arrancar el contenedor sin permisos nuevos y sin aviso. Ahora se reintenta una vez tras
  5 s con el aviso en el log y, si vuelve a fallar, el arranque sale con error diciendo qué paso falló
  (`con_un_reintento` en `docker/docker-entrypoint.prod.sh`). Candado: `EntrypointDeProduccionReintentaShieldTest`,
  que ejecuta el entrypoint con dobles de `su-exec`, `php` y `sleep`.
  **Al desplegar:** si el contenedor `app` queda reiniciándose con «Falló dos veces: generar los permisos de
  Shield», el error real está justo arriba en `docker compose logs app`.

### 2026-12-06 · Dependencias
```

### 1.8 Formato (registrado ANTES del commit)

El `CLAUDE.md` del repo (`:200-201`) prohíbe `pint --test` y manda formatear con `vendor/bin/pint --format agent`:

```bash
bash $S/verificar.sh feria-shield-reintento 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --format agent tests/Unit/EntrypointDeProduccionReintentaShieldTest.php'
```

Criterio único: exit 0. Salida real medida: `{"tool":"pint","result":"passed"}` y el archivo sin cambios. Si Pint
reformatea el test, se acepta (manda el contenido, no los espacios); en ese caso vuelve a correr 1.4 antes del
commit. El pre-commit (`.githooks/pre-commit`) también pasa Pint sobre lo staged.

### 1.9 Commit

Antes, registra que la carpeta del slug está ignorada (medido: `IGNORADO`; lo cubre `.superpowers/` en `info/exclude` del repo común):

```bash
bash $S/verificar.sh feria-shield-reintento 1 'git check-ignore -q .superpowers/minimax/feria-shield-reintento/verificacion.txt && echo IGNORADO'
```

Si no imprime `IGNORADO`, en 1.10 usa `git status --porcelain -- . ":!.superpowers"` en vez de `git status --porcelain`.

```bash
git -C /home/cesar/ai-worktrees/feria-entrypoint add -- tests/Unit/EntrypointDeProduccionReintentaShieldTest.php
PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -C /home/cesar/ai-worktrees/feria-entrypoint -c core.fsmonitor=false commit --only -m "Shield en el arranque de producción: un reintento y, si falla, se corta

shield:generate terminaba en '|| true': un fallo de permisos dejaba arrancar el
contenedor sin permisos nuevos y sin aviso. Ahora se reintenta una vez tras 5 s
con log claro y, si vuelve a fallar, el arranque sale con error diciendo qué
paso falló. Test que ejecuta el entrypoint con dobles de su-exec, php y sleep." -- docker/docker-entrypoint.prod.sh tests/Unit/EntrypointDeProduccionReintentaShieldTest.php CHANGELOG.md
```

(`git add` antes porque `--only` no acepta archivos sin rastrear.) Sin saltarte hooks (nada de `--no-verify`,
`core.hooksPath=/dev/null` ni `*_OMITIR`), sin atribución a una IA. Si un hook bloquea → `bloqueo.md` y PARA.

### 1.10 Controles post-commit

```bash
bash $S/verificar.sh feria-shield-reintento 1 'test -z "$(git status --porcelain)" && git show --stat --format=%s HEAD && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "CHANGELOG.md docker/docker-entrypoint.prod.sh tests/Unit/EntrypointDeProduccionReintentaShieldTest.php "'
```

Esperado: árbol limpio (`.superpowers/` está ignorado, comprobado en 1.9; `vendor/` y `bootstrap/cache/*.php` también)
y exactamente los 3 archivos en el commit; exit 0.

## Verificación final

```bash
bash $S/verificar.sh feria-shield-reintento final 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/MitigacionPhp2ShellTest.php tests/Feature/CiPruebaLasPoliciesDelRepoTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/AuditoriaDeDependenciasBloqueaTest.php --colors=never'
bash $S/verificar.sh feria-shield-reintento final 'test "$(git diff --name-only d2f175f..HEAD | sort | tr "\n" " ")" = "CHANGELOG.md docker/docker-entrypoint.prod.sh tests/Unit/EntrypointDeProduccionReintentaShieldTest.php " && git diff --name-only d2f175f..HEAD'
bash $S/verificar.sh feria-shield-reintento final 'red-team-fuzzer --base d2f175f .'
bash $S/verificar.sh feria-shield-reintento final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base d2f175f .'
```

Esperado: `41 passed` sin `failed` (criterio: recuento de tests, no de aserciones); exactamente los 3 archivos; escáneres con exit 0 (medido por el arquitecto con el cambio
sin commitear: `red-team-fuzzer` 2 archivos, `0 ALTO, 0 MEDIO`; `universal-pattern-detector` `0 ALTO, 0 MEDIO, 0 BAJO`).
Salida ≠ 0 de cualquier escáner → `bloqueo.md` con la salida y PARA (no lo arregles fuera de alcance).

Al terminar, escribe `/home/cesar/ai-worktrees/feria-entrypoint/.superpowers/minimax/feria-shield-reintento/reporte.md`: hash del commit, cifras rojo/verde/no regresión
copiadas de `verificacion.txt`, salida de los escáneres, lo que haya quedado pendiente y, OBLIGATORIA, esta sección
tal cual:

```text
## Riesgo de despliegue

Aviso a César: un fallo de `shield:generate` ahora corta el arranque. Antes terminaba en `|| true`; si hoy falla en
silencio en producción, el próximo arranque deja el contenedor `app` en bucle de reinicio con «Falló dos veces:
generar los permisos de Shield (panel feria)». Antes de desplegar hay que buscar en los logs actuales de producción
(`docker compose logs app`) la salida de `shield:generate` y confirmar que hoy termina sin error.
```

Un `reporte.md` sin esa sección no cierra la tarea.

## Fuera de alcance

- `database/seeders/PermisosRolesSeeder.php:33-38` llama `Artisan::call('shield:generate', …)` sin mirar el código de
  salida. No se toca: `Illuminate\Console\Application` se construye con `setCatchExceptions(false)`
  (`vendor/laravel/framework/src/Illuminate/Console/Application.php:76`), así que una excepción (p. ej. PDO
  «permission denied») sí se propaga, `db:seed` sale ≠ 0 y `set -e` corta el arranque en `:98`. Solo un retorno
  ≠ 0 sin excepción quedaría tragado, y tras este cambio el seeder solo corre si la generación del entrypoint ya
  pasó. Endurecerlo (exigir `=== 0`) es otro slug si César lo quiere.
- `app/Console/Commands/ProvisionProduccion.php:42`: mismo caso, comando manual que el entrypoint no invoca.
- El entrypoint de DESARROLLO `docker-entrypoint.sh:74` también tiene `shield:generate … || true`: es
  desarrollo y no lo pidió César; no se toca.
- `filament:optimize || true` (`docker/docker-entrypoint.prod.sh:108` en la base): no son
  permisos; quedan como están.
- SC2145 de shellcheck en el `echo "⚡ … $@"` del script: previo, no se toca.
- Push, PR, merge, despliegue, Docker.

## Crítica del plan

- **El doble de `sleep` es una función inyectada en la copia del script.** Depende de que el script tenga `set -e`
  en su propia línea; si alguien lo cambia, el test falla en la aserción de la inyección (no en silencio).
- **`SHELL_DE_PRUEBA` se parte por espacios.** Es una variable de prueba, no de producción; no hay entrada externa.
- **Un reintento fijo de 5 s.** Un fallo de permisos real no se arregla esperando: el reintento es para un tropiezo
  pasajero. El peor caso suma ~5 s a un arranque que igual va a fallar; aceptable.
- **Ahora un fallo corta el arranque.** Es lo pedido: un contenedor que antes arrancaba a medias queda en reinicio con
  el error en el log. Si producción hoy depende sin saberlo del `|| true` (shield:generate fallando siempre y nadie
  mirando), el próximo despliegue lo va a mostrar. El aviso a César queda obligatorio en `reporte.md` («Riesgo de
  despliegue»).
- **`/tmp` sin inodos el día del plan.** Ajeno a este cambio, pero hace fallar el test de forma espuria; el plan da el
  `TMPDIR` alternativo en «Entorno».
- **`universal-pattern-detector` analizó 0 archivos** en la medición (no cubre `.sh` ni el test sin commitear). Su
  verde aporta poco aquí; la cobertura real es el test que ejecuta el script.
- Los casos (a)-(c) ejecutan el script real, no una función extraída: prueban también que la invocación usa la
  función y que el orden Shield → seeder → Octane se mantiene.

PLAN_LISTO
