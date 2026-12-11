# Plan: lic-shield-reintento

Repo: `licencias-graneros` (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/lic-entrypoint`, rama
`bugfix/claude-shield-generate-reintento-20261206`, base `5700752` (origin/develop).
Decisión de César (2026-12-06): en el arranque de producción `shield:generate` no puede fallar en silencio.
Se quita el `|| true`, se reintenta UNA vez con log claro y, si el reintento también falla, el arranque se corta
(exit ≠ 0) diciendo qué falló.

Zona sensible: sí (entrypoint de producción)

## Docker permitido: no

## Datos de cliente: no

## Historial de crítica

- Primer sellado (2026-12-06): OBJECIONES de Opus en `critica-plan.md` de este slug y del gemelo
  (`feria-shield-reintento`), mismo diseño. Todas aplicadas en los dos planes:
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
- Mutantes medidos por el arquitecto con el cambio aplicado (cada uno revertido): stderr silenciado en el primer
  intento → 1 fallo; avisos a stdout → 2 fallos; sin la línea `✅` → 1 fallo; aborto sin el nombre del paso →
  1 fallo. El test los detecta todos.

## Diagnóstico

1. `docker/docker-entrypoint.prod.sh:78` corre
   `como_app php artisan shield:generate --all --option=permissions --panel=admin --no-interaction || true`.
   El `|| true` se traga cualquier salida ≠ 0: un fallo de permisos (usuario `www-data` sin escritura, base que
   rechaza el INSERT, configuración rota) deja arrancar el contenedor sin permisos nuevos y sin que el log lo marque
   como error.
2. Contexto del script (leído completo):
   - `set -e` en `:9` (sin `-u`). Shebang `#!/bin/sh` (en la imagen es ash de Alpine, por `su-exec`; los tests corren
     con `sh` del host, dash en Ubuntu).
   - `como_app()` en `:14-16`: `su-exec "$APP_USER" "$@"`.
   - Estilo de log: `echo` con emoji al principio (`⏳`, `🔎`, `🛡`, `👥`, `⚠️`).
     Hoy el script no tiene ningún `❌` ni escribe a stderr: el bucle de MariaDB (`:57-60`) no tiene tope y tira la
     salida a `/dev/null`. La función nueva usa el estilo del gemelo feria-graneros (`❌` + `>&2` + `exit 1`).
   - Después de Shield sigue `como_app php artisan db:seed --class=PermisosRolesSeeder --force` (`:84`), sin
     `|| true`: con `set -e` un fallo ahí ya corta el arranque.
   - Después del seeder viene `guias:indexar || true` (`:87`), otro `|| true`, pero no es de permisos.
   - `database/seeders/PermisosRolesSeeder.php:32-37` (lo corre `:84`) y `app/Console/Commands/ProvisionEnvironment.php:34-46`
     también llaman `Artisan::call('shield:generate', …)` sin mirar el código de salida. Evaluado: fuera de alcance
     (ver «Fuera de alcance» con el motivo).

3. Candados existentes que leen este entrypoint y que el cambio NO puede romper:
   - `tests/Unit/MigracionesNuncaSolasTest.php`: el script no migra, solo `migrate:status`.
   - `tests/Unit/MitigacionPhp2ShellTest.php`: `--max-requests=100` en el `octane:start`.
   - `tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php`: el motivo escrito junto a
     `policy.advisories.block false`. Hoy da 3 `warnings` (previos, también en la base; no son fallos).
   - `tests/Unit/EntrypointDeDesarrolloNoTocaProduccionTest.php` ejecuta el entrypoint de DESARROLLO, no el de
     producción; se corre igual como no regresión y es el patrón que sigue el test nuevo.
   - A diferencia de feria, licencias no tiene un candado que exija `--option=permissions` en el entrypoint; la
     invocación nueva lo conserva igual.
   - Ninguno ejecuta el entrypoint de producción: hasta hoy nadie probaba su comportamiento.

## Diseño

- Una función nueva `con_un_reintento "<paso>" <comando…>` justo debajo de `como_app()`: intenta; si falla, escribe a
  stderr `⚠️  Falló: <paso>. Se reintenta una vez en 5 segundos...`, `sleep 5` (fijo), segundo intento; si pasa
  escribe `✅ <paso>: listo al segundo intento.`; si falla escribe a stderr
  `❌ Falló dos veces: <paso>. Se aborta el arranque; el error del comando está justo arriba.` y `exit 1`.
- La salida del comando NO se redirige: el error real (p. ej. `Permission denied`) queda en el log del contenedor.
- La invocación queda en UNA línea (los candados que buscan `shield:generate` línea a línea la siguen viendo con
  `--option=permissions`):
  `con_un_reintento "generar los permisos de Shield (panel admin)" como_app php artisan shield:generate --all --option=permissions --panel=admin --no-interaction`
- `if "$@"` desactiva `set -e` dentro del intento a propósito (así se puede reintentar); `exit 1` dentro de la
  función termina el script entero. Sin bucles, una sola espera de 5 s.

## Patrones de diseño (Refactoring Guru)

- **¿Amerita un patrón? No.** Es una función de shell de 15 líneas con un reintento fijo y un solo consumidor. Un
  Strategy para la política de reintentos o un Decorator sobre el comando serían ceremonia sin beneficio.

## Entorno

- **Sin `.env`** (el harness no deja crearlo y no hace falta: `tests/Unit` no arranca Laravel). No leas, crees ni
  edites ningún `.env`.
- **Sin Docker** (no hay línea `## Docker permitido`), sin `gh`, sin red, sin push ni PR. No toques `.githooks/`.
- No borres nada en `/tmp` (el test limpia solo su propio directorio temporal en `tearDown`).
- `vendor/` ya está instalado en el worktree (lo dejó el arquitecto; está ignorado por git). Si faltara:
  `PATH=/tmp/pest-privado-develop-verde/bin:$PATH /tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer/composer install --no-interaction --no-scripts --no-progress -d /home/cesar/ai-worktrees/lic-entrypoint`.
- PHP: `/tmp/pest-privado-develop-verde/bin/php` (8.5.13). Todos los comandos llevan
  `PATH=/tmp/pest-privado-develop-verde/bin:$PATH`.
- Rutas absolutas; nunca encadenes un cambio de directorio con `&&` (lo bloquea un hook). `verificar.sh` ya corre en
  la raíz del repo (la ubica con `git rev-parse --show-toplevel`, así que lánzalo con el directorio actual en `/home/cesar/ai-worktrees/lic-entrypoint`);
  para git fuera de `verificar.sh` usa `git -C /home/cesar/ai-worktrees/lic-entrypoint`.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- `verificacion.txt` es de solo anexar. Reporte: `/home/cesar/ai-worktrees/lic-entrypoint/.superpowers/minimax/lic-shield-reintento/reporte.md`.
  Bloqueo: `/home/cesar/ai-worktrees/lic-entrypoint/.superpowers/minimax/lic-shield-reintento/bloqueo.md` (escríbelo y PARA ante cualquier desviación de las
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
    private const PASO = 'generar los permisos de Shield (panel admin)';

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
        $this->assertStringContainsString(self::PASO.': listo al segundo intento', $corrida['salida'], 'El éxito del reintento tiene que verse en el log.');
        $this->assertEsperaCortaUnaVez($corrida['llamadas']);
        $this->assertSigueHastaOctane($corrida);
    }

    public function test_si_fallan_los_dos_intentos_el_arranque_se_corta_diciendo_que_fallo(): void
    {
        $corrida = $this->ejecutar(2);

        $this->assertNotSame(0, $corrida['codigo'], "Dos fallos seguidos no pueden dejar arrancar el contenedor:\n".$corrida['salida']);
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
     * @param  array{salida: string, errores: string, llamadas: string, codigo: int|null}  $corrida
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
     * @return array{salida: string, errores: string, llamadas: string, codigo: int|null}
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
            'errores' => $proceso->getErrorOutput(),
            'llamadas' => is_file($llamadas) ? (string) file_get_contents($llamadas) : '',
            'codigo' => $proceso->getExitCode(),
        ];
    }
}
```

### 1.2 Rojo (antes de tocar el script)

```bash
bash $S/verificar.sh lic-shield-reintento 1 --rojo 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php --colors=never'
```

Recuento exacto esperado (medido por el arquitecto sobre `5700752`, con dash y con busybox): **`3 failed, 1 passed`**.
El criterio es el recuento de tests; el de aserciones no es criterio de parada.
- Falla `el script ya no silencia shield generate con or true` (la línea termina en `|| true`).
- Falla `si falla el primer intento reintenta una vez y sigue` con `Failed asserting that 1 is identical to 2`.
- Falla `si fallan los dos intentos el arranque se corta diciendo que fallo` con `Failed asserting that 0 is not identical to 0`.
- Pasa `si shield generate pasa a la primera sigue con un solo intento`.

Comprueba la cifra: `command grep -cE 'Tests: +3 failed, 1 passed \(' /home/cesar/ai-worktrees/lic-entrypoint/.superpowers/minimax/lic-shield-reintento/verificacion.txt`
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
como_app php artisan shield:generate --all --option=permissions --panel=admin --no-interaction || true
```

por:

```sh
con_un_reintento "generar los permisos de Shield (panel admin)" como_app php artisan shield:generate --all --option=permissions --panel=admin --no-interaction
```

No cambies nada más del script.

### 1.4 Verde

```bash
bash $S/verificar.sh lic-shield-reintento 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php --colors=never'
```

Esperado (medido): **`4 passed`** sin `failed`, exit 0. Compruébalo con
`command grep -cE 'Tests: +4 passed \(' /home/cesar/ai-worktrees/lic-entrypoint/.superpowers/minimax/lic-shield-reintento/verificacion.txt` ≥ 1.

### 1.5 El shell de la imagen: sintaxis y test con el ash de busybox

```bash
bash $S/verificar.sh lic-shield-reintento 1 'sh -n docker/docker-entrypoint.prod.sh && busybox sh -n docker/docker-entrypoint.prod.sh && echo SINTAXIS_OK'
bash $S/verificar.sh lic-shield-reintento 1 'SHELL_DE_PRUEBA="busybox sh" PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php --colors=never'
```

Esperado: `SINTAXIS_OK` y **`4 passed`** sin `failed` con busybox (medido), ambos exit 0. Es la ruta de `make test`,
que corre la suite dentro de la imagen Alpine.

### 1.6 No regresión (todos los tests que leen este entrypoint)

```bash
bash $S/verificar.sh lic-shield-reintento 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/MitigacionPhp2ShellTest.php tests/Unit/EntrypointDeDesarrolloNoTocaProduccionTest.php tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php --colors=never'
```

Esperado (medido con el cambio aplicado): **`3 warnings, 24 passed`** sin `failed`, exit 0. Compruébalo con
`command grep -cE 'Tests: +(3 warnings, )?24 passed \(' /home/cesar/ai-worktrees/lic-entrypoint/.superpowers/minimax/lic-shield-reintento/verificacion.txt` ≥ 1. Sin el test nuevo, la base da `3 warnings, 20 passed` (medido): los 3 warnings son previos
(`AuditoriaDeDependenciasBloqueaTest`, también en la base) y el cambio no rompe ninguno de los 20.

### 1.7 CHANGELOG.md

Ubícalo por TEXTO, no por número de línea (origin/develop se revisó el 2026-12-06 y seguía en `5700752`, sin
cambios en `CHANGELOG.md`; si al construir develop avanzó, el ancla de texto sigue valiendo). Reemplaza exactamente
(aparece una vez; es el comienzo de la línea, no la línea entera):

```text
- **Seguridad (2026-12-01): pre-acción del tour.**
```

por:

```text
- **Arranque de producción (2026-12-06): `shield:generate` ya no falla en silencio.** Terminaba en `|| true`: un fallo (permisos, base, configuración) dejaba arrancar el contenedor sin permisos nuevos y sin aviso. Ahora se reintenta una vez tras 5 s con el aviso en el log y, si vuelve a fallar, el arranque sale con error diciendo qué paso falló (`con_un_reintento` en `docker/docker-entrypoint.prod.sh`). Candado `EntrypointDeProduccionReintentaShieldTest`, que ejecuta el entrypoint con dobles de `su-exec`, `php` y `sleep`. **Al desplegar:** si el contenedor `app` queda reiniciándose con «Falló dos veces: generar los permisos de Shield», el error real está justo arriba en el log del contenedor.
- **Seguridad (2026-12-01): pre-acción del tour.**
```

Mismo formato que las entradas vecinas (una viñeta por línea, sin subtítulo de fecha).

### 1.8 Formato (registrado ANTES del commit)

```bash
bash $S/verificar.sh lic-shield-reintento 1 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pint --test tests/Unit/EntrypointDeProduccionReintentaShieldTest.php'
```

Esperado (medido): `{"tool":"pint","result":"passed"}`, exit 0.

### 1.9 Commit

Antes, registra que la carpeta del slug está ignorada (medido: `IGNORADO`; lo cubre `/.superpowers/` en `.gitignore:51`):

```bash
bash $S/verificar.sh lic-shield-reintento 1 'git check-ignore -q .superpowers/minimax/lic-shield-reintento/verificacion.txt && echo IGNORADO'
```

Si no imprime `IGNORADO`, en 1.10 usa `git status --porcelain -- . ":!.superpowers"` en vez de `git status --porcelain`.

```bash
git -C /home/cesar/ai-worktrees/lic-entrypoint add -- tests/Unit/EntrypointDeProduccionReintentaShieldTest.php
PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -C /home/cesar/ai-worktrees/lic-entrypoint -c core.fsmonitor=false commit --only -m "Shield en el arranque de producción: un reintento y, si falla, se corta

shield:generate terminaba en '|| true': un fallo de permisos dejaba arrancar el
contenedor sin permisos nuevos y sin aviso. Ahora se reintenta una vez tras 5 s
con log claro y, si vuelve a fallar, el arranque sale con error diciendo qué
paso falló. Test que ejecuta el entrypoint con dobles de su-exec, php y sleep." -- docker/docker-entrypoint.prod.sh tests/Unit/EntrypointDeProduccionReintentaShieldTest.php CHANGELOG.md
```

(`git add` antes porque `--only` no acepta archivos sin rastrear.) Sin saltarte hooks (nada de `--no-verify`,
`core.hooksPath=/dev/null` ni `*_OMITIR`), sin atribución a una IA. Si un hook bloquea → `bloqueo.md` y PARA.

### 1.10 Controles post-commit

```bash
bash $S/verificar.sh lic-shield-reintento 1 'test -z "$(git status --porcelain)" && git show --stat --format=%s HEAD && test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "CHANGELOG.md docker/docker-entrypoint.prod.sh tests/Unit/EntrypointDeProduccionReintentaShieldTest.php "'
```

Esperado: árbol limpio (`.superpowers/` está ignorado, comprobado en 1.9; `vendor/` y `bootstrap/cache/*.php` también)
y exactamente los 3 archivos en el commit; exit 0.

## Verificación final

```bash
bash $S/verificar.sh lic-shield-reintento final 'PATH=/tmp/pest-privado-develop-verde/bin:$PATH php vendor/bin/pest tests/Unit/EntrypointDeProduccionReintentaShieldTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/MitigacionPhp2ShellTest.php tests/Unit/EntrypointDeDesarrolloNoTocaProduccionTest.php tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php --colors=never'
bash $S/verificar.sh lic-shield-reintento final 'test "$(git diff --name-only 5700752..HEAD | sort | tr "\n" " ")" = "CHANGELOG.md docker/docker-entrypoint.prod.sh tests/Unit/EntrypointDeProduccionReintentaShieldTest.php " && git diff --name-only 5700752..HEAD'
bash $S/verificar.sh lic-shield-reintento final 'red-team-fuzzer --base 5700752 .'
bash $S/verificar.sh lic-shield-reintento final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base 5700752 .'
```

Esperado: `3 warnings, 24 passed` sin `failed` (criterio: recuento de tests, no de aserciones); exactamente los 3 archivos; escáneres con exit 0 (medido por el arquitecto con el cambio
sin commitear: `red-team-fuzzer` 2 archivos, `0 ALTO, 0 MEDIO`; `universal-pattern-detector` `0 ALTO, 0 MEDIO, 0 BAJO`).
Salida ≠ 0 de cualquier escáner → `bloqueo.md` con la salida y PARA (no lo arregles fuera de alcance).

Al terminar, escribe `/home/cesar/ai-worktrees/lic-entrypoint/.superpowers/minimax/lic-shield-reintento/reporte.md`: hash del commit, cifras rojo/verde/no regresión
copiadas de `verificacion.txt`, salida de los escáneres y lo que haya quedado pendiente.

## Fuera de alcance

- `database/seeders/PermisosRolesSeeder.php:32-37` llama `Artisan::call('shield:generate', …)` sin mirar el código de
  salida, y lo corre el entrypoint en `:84` con `set -e`. No se toca: `Illuminate\Console\Application` se construye
  con `setCatchExceptions(false)` (`vendor/laravel/framework/src/Illuminate/Console/Application.php:76`), así que una
  excepción (p. ej. PDO «permission denied») sí se propaga, `db:seed` sale ≠ 0 y `set -e` corta el arranque. Solo un
  retorno ≠ 0 sin excepción quedaría tragado, y tras este cambio el seeder solo corre si la generación del
  entrypoint ya pasó (es una segunda pasada idempotente). Endurecerlo (exigir `=== 0` y lanzar) es otro slug si
  César lo quiere; tocaría también la suite (el seeder lo usan muchos tests).
- `app/Console/Commands/ProvisionEnvironment.php:34-46` (`env:provision`): mismo caso, pero es un comando manual; ni
  el entrypoint de producción ni los workflows lo invocan (grep en `docker/`, `docker-entrypoint.sh`, `.github/`).
  Además ignora el retorno de los dos `db:seed` de `:50-51`. Fuera de alcance.
- El bucle de MariaDB sin tope (`:57-60`) que feria ya corrigió: otro slug.
- El entrypoint de DESARROLLO `docker-entrypoint.sh:91` también tiene `shield:generate … || true`: es
  desarrollo y no lo pidió César; no se toca.
- `filament:optimize || true` (`docker/docker-entrypoint.prod.sh:97` en la base) y `guias:indexar || true` (`:87`): no son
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
  mirando), el próximo despliegue lo va a mostrar. Avisar a César al publicar.
- **`universal-pattern-detector` analizó 0 archivos** en la medición (no cubre `.sh` ni el test sin commitear). Su
  verde aporta poco aquí; la cobertura real es el test que ejecuta el script.
- Los casos (a)-(c) ejecutan el script real, no una función extraída: prueban también que la invocación usa la
  función y que el orden Shield → seeder → Octane se mantiene.

PLAN_LISTO
