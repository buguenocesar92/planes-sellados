# Plan md-astro-ci — el workflow del proyecto prepara el motor antes de compilar

Rama `feature/md-astro-ci` (base `01b7977`, sale de `feature/md-astro-preset`), worktree
`/home/cesar/ai-worktrees/hefesto-md-astro-ci`. Entidad: Hefesto.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del worktree.
El worktree ya tiene `vendor/` y `.env` (copias reales, ignoradas por git): no hay preparación.

Objetivo: en un proyecto con **los dos** presets (`astro-react` y `motor-declarativo`), su workflow
`.github/workflows/astro-cloudflare-pages.yml` instala el toolchain de Rust y `wasm-bindgen-cli` 0.2.130 con el método
de `core-wasm.yml` y corre `npm run motor:preparar` antes de `npm ci`. Sin el motor, ese workflow queda byte a byte
como hoy. Segundo punto, sólo documental: cómo llega `/api/v1/*` al backend por el túnel.

Reglas para quien construye:

- Los bloques de este plan son EXACTOS (los tests comparan cadenas y bytes). Los archivos nuevos van completos; los
  cambios a archivos existentes van como `git diff`: aplícalos tal cual, a mano o con `git apply`.
- No se toca nada de `presets/astro-react/`, `tools/aplicar-frontend-astro-react.php`, `generador/`, `.github/` ni
  `tools/security/`. El criterio final lo comprueba con `git diff --stat`.
- TDD por tarea: test primero (rojo registrado), implementación mínima, verde registrado, commit local con
  `git commit --only -- <rutas>` (los archivos nuevos se agregan antes con `git add -- <rutas exactas>`; nunca
  `git add -A`). Mensajes en español, sin ninguna atribución a una IA. Sin push, PR ni CI remoto.
- No tocar el arnés de revisión (`~/.claude/skills/...`), `base.txt` ni este plan.
- Nada de enlaces simbólicos que salgan del repo ni `data-py/.venv`. Los tests crean sus proyectos en
  `sys_get_temp_dir()` y los borran en `afterEach`; no dejar nada más en `/tmp`.

## Diagnóstico

Leído en el worktree (`01b7977`) y comprobado en un prototipo desechable fuera del repo (27-nov): con los cambios de
este plan, `vendor/bin/pest tests/Generador` da 660 casos (los 645 de hoy más 15), PHPStan completo sin errores,
Pint en verde, `red-team-fuzzer` 0 ALTO/0 MEDIO y `universal-pattern-detector` sale 0.

1. **El workflow del proyecto no prepara el motor.**
   `presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml:48-50` hace `npm ci` y `:61`/`:78`
   compilan, sin Rust ni `motor:preparar`. Con el motor, `frontend-astro/package.json` depende de
   `file:../packages/hefesto-astro-ui` y `file:../core-rs/npm/validator-wasm` (`tools/aplicar-motor-en-astro.php:28-31`),
   que no versionan su `dist/`: `astro build` no resuelve la isla. El script que los compila ya existe
   (`tools/aplicar-motor-en-astro.php:25`, `motor:preparar`) y exige `wasm-bindgen` 0.2.130 en el PATH
   (`core-rs/npm/validator-wasm/scripts/build.sh:8-14`) y el destino wasm32 (`build.sh:20-21`). Lo dejó anotado el
   carril anterior en `presets/motor-declarativo/CLAUDE-motor-astro.md:9`.
2. **El método de toolchain a reutilizar** está en `.github/workflows/core-wasm.yml:65-88`: paso «Toolchain de Rust y
   destino wasm32» (`:67-79`, `working-directory: core-rs`, `tools/ci/instalar-rustup.sh` si no hay rustup,
   `rustup toolchain install` con la versión de `core-rs/rust-toolchain.toml`, `rustup target add
   wasm32-unknown-unknown`) y paso «wasm-bindgen-cli 0.2.130» (`:86-89`, `cargo install --locked --version 0.2.130
   wasm-bindgen-cli`). Ninguno usa una acción (`uses:`). `tools/ci/instalar-rustup.sh:26-28` agrega
   `~/.cargo/bin` a `GITHUB_PATH`, así que los pasos siguientes encuentran `cargo` y `wasm-bindgen`. Candados que ya lo
   vigilan: `tests/Generador/CiDelNucleoTest.php:156-171` y `:277-283`.
3. **Lo que esos pasos necesitan ya viaja al proyecto.** `tools/ci/instalar-rustup.sh` va en el árbol base
   (`generador/Operaciones/Exclusiones.php:127-167` sólo excluye de `tools/` el compilador de esquemas, el arnés del
   motor y guiones de `tools/dev/`); `core-rs/` completo, con `rust-toolchain.toml` y `Cargo.lock`, lo copia `rust-wasm`
   (`presets/rust-wasm/Preset.php:22-26`), que el motor requiere (`presets/motor-declarativo/preset.json:7`).
   `cargo build` corre desde `core-rs/npm/validator-wasm/` (`npm --prefix`), y rustup encuentra
   `core-rs/rust-toolchain.toml` subiendo directorios.
4. **Cómo llega el workflow al proyecto, y por qué NO se resuelve con un paso condicional en astro-react.**
   `tools/aplicar-frontend-astro-react.php:37` y `:63-90` copian `presets/astro-react/archivos/` entero, workflow
   incluido (`:181` lo exige). Un paso `if:` por existencia de `schemas/modulos` + `core-rs/npm/validator-wasm` dentro
   de esa plantilla se descarta por tres razones:
   - cambia la plantilla para todos: sin el motor el workflow dejaría de ser byte a byte el de hoy, que es un requisito;
   - `tests/Generador/AplicarMotorEnAstroTest.php:100-122` ya fija que astro-react no sabe del motor
     (`presets/astro-react/Preset.php` y su aplicador no contienen la palabra `motor`);
   - la condición es falsa en un caso real: `rust-wasm` sin el motor también deja `schemas/modulos/` y
     `core-rs/npm/validator-wasm/` (`presets/rust-wasm/Preset.php:22-31`), y ahí `motor:preparar` no existe.
   Tampoco sirve que el motor traiga su propio workflow completo (`CopiarArchivo`) ni un job nuevo: sería una segunda
   copia del despliegue que deriva de la de astro-react, y un job aparte no comparte disco con el que hace `npm ci`.
   **Decisión: lo hace el preset `motor-declarativo`, en la herramienta que ya conecta el motor con Astro**
   (`tools/aplicar-motor-en-astro.php`), que decide AL APLICAR (el frontend ya está en disco:
   `generador/Generacion/Planificador.php:25-38` aplica el frontend antes que los opcionales, y `scaffold add` llega a
   un proyecto que ya lo eligió). Inserta un bloque de pasos antes del paso «Instalar dependencias de frontend-astro».
5. **Dónde viven los pasos.** En un archivo propio, `presets/motor-declarativo/ci/astro-pasos-del-motor.yml`: un trozo
   de `steps:` con la sangría del workflow, que la herramienta inserta como texto. No puede ir en
   `presets/motor-declarativo/astro/` (la herramienta copia ese árbol entero al proyecto, `tools/aplicar-motor-en-astro.php:203-226`,
   y `tests/Generador/ArchivosDelMotorEnAstroTest.php:19-38` fija sus cinco archivos) ni bajo un `.github/workflows/`
   del preset: `tests/Generador/PlantillasDeWorkflowsDePresetsTest.php:42-54` descubre por esa ruta y `:57-63` exige
   `jobs`, y `tools/security/check-workflow-policy.sh:45-50` exige `^permissions:` (`:18`); un trozo de pasos no es un
   workflow. Symfony YAML no analiza una secuencia sangrada suelta: los tests la analizan bajo una clave
   (`"pasos:\n".$texto`), comprobado.
6. **Los candados de política no ven el workflow resultante** (no es una plantilla en disco). Se le aplican en el test
   nuevo: las mismas reglas de `PlantillasDeWorkflowsDePresetsTest.php:92-141` y `:164-168` sobre el texto generado, y
   además `tools/security/check-workflow-policy.sh <proyecto>` ejecutado sobre el proyecto (acepta la raíz como `$1`,
   `:5-6`; comprobado: aprueba el proyecto con el motor y rechaza una acción sin SHA).
7. **El límite de tiempo no alcanza.** El job tiene `timeout-minutes: 10` (`astro-cloudflare-pages.yml:38`);
   `core-wasm.yml:31` usa 30 para lo mismo (`cargo install` de la CLI más el build en release). La herramienta lo sube a
   30 y nunca baja uno mayor, igual que hace con el presupuesto (`tools/aplicar-motor-en-astro.php:260-263`).
8. **Los disparadores no miran al motor.** `astro-cloudflare-pages.yml:8` y `:17` sólo listan `frontend-astro/**` (más
   túnel y el propio workflow): un manifiesto editado en `schemas/modulos/` no recompila el sitio ni pasa por la PR,
   aunque `loadManifest` lo verifica en compilación. Se agregan `schemas/modulos/**`, `packages/hefesto-astro-ui/**` y
   `core-rs/**` después de cada `frontend-astro/**`.
9. **Permisos y secretos.** El workflow declara `contents: read` y `deployments: write` (`:26-28`, lo necesita la
   publicación en Pages). Los pasos del motor no piden permisos, no usan `${{ }}` ni secretos y corren igual en una PR
   (el build de PR ya corre sin secretos, `:52-63`). No se cambia `permissions`.
10. **La comprobación del preset no mira el workflow.** `presets/motor-declarativo/Preset.php:123-145`
    (`comprobarAstro`) valida archivos, `package.json` y lock. Se le suma: si el workflow existe, tiene que correr
    `npm run motor:preparar`.
11. **Versión.** La ficha está en 1.1.0 (`presets/motor-declarativo/preset.json:6`) y los tests atan «el preset cambió
    lo que hace: su versión sube» (`tests/Generador/PresetMotorDeclarativoEnAstroTest.php:94` y `:215`,
    `tests/Generador/PresetMotorDeclarativoTest.php:133` y `:442`). Sube a 1.2.0.
12. **El envío del formulario no tiene ruta al backend.** La isla envía a una ruta relativa (origen de Cloudflare Pages,
    estático); el túnel versionado enruta sólo `^/api/v1(?:/.*)?$` a `http://app:8000`
    (`presets/astro-react/archivos/cloudflared/config.yml:6-9`) para el compilador, con Service Token de Access y Bearer
    `read:ssg` (`presets/astro-react/archivos/docker-compose.tunnel.yml:8-17`, `presets/astro-react/CLAUDE-astro.md`).
    `presets/motor-declarativo/CLAUDE-motor-astro.md:10` lo menciona en una línea. Se documenta el patrón en esa misma
    sección (es la que llega al `CLAUDE.md` del proyecto), sin implementar nada.
13. **Límite conocido de la sección de CLAUDE.md:** la herramienta la anexa sólo si el encabezado no está
    (`tools/aplicar-motor-en-astro.php:273-275`). Un proyecto que ya la tenga conserva el texto viejo. El motor aún no
    está publicado en `develop`, así que no hay proyectos en esa situación; no se agrega lógica de reemplazo.

## Patrones de diseño (Refactoring Guru)

**No.** El cambio es una inserción de texto por ancla dentro de un aplicador procedural que ya existe (una función
pura de 14 líneas y tres constantes), más un archivo de datos. No hay variantes, jerarquías ni familias de objetos que
un patrón ordene: una operación genérica «parchear workflow» (Strategy/Template Method) para un solo workflow y un solo
preset sería abstracción sin segundo uso. `universal-pattern-detector` deja un aviso BAJO que ya existía
(`operaciones()` del preset, 66 líneas, lista declarativa): no se refactoriza. `tools/aplicar-motor-en-astro.php` queda
en 349 líneas, bajo el umbral de 350 del detector; no agregar líneas fuera de las de este plan.

## Tarea 1: Los pasos de CI del motor y la herramienta que los inserta en el workflow

**Archivos:** crear `tests/Generador/WorkflowDeAstroConElMotorTest.php` y
`presets/motor-declarativo/ci/astro-pasos-del-motor.yml`; modificar `tools/aplicar-motor-en-astro.php`.

**Contrato de la herramienta** (todo se decide ANTES de escribir nada, como el resto de la herramienta):

| Estado de `.github/workflows/astro-cloudflare-pages.yml` en el proyecto | Qué hace | Salida |
|---|---|---|
| no existe `frontend-astro/package.json` | nada (ya era así) | 0 |
| el workflow no existe | conecta el frontend, no crea workflow; informa `…: no existe, no hay workflow que preparar` | 0 |
| ya contiene `npm run motor:preparar` | no lo toca (segunda aplicación, o cableado a mano); informa `…: ya corría «npm run motor:preparar», no se tocó` | 0 |
| contiene exactamente una vez la línea `      - name: Instalar dependencias de frontend-astro` | inserta el bloque de pasos justo antes; agrega las tres rutas del motor después de cada `      - "frontend-astro/**"` (si aún no están); sube a 30 todo `    timeout-minutes: N` menor que 30; informa `…: prepara el motor …` | 0 |
| no contiene esa línea, o la contiene más de una vez | no escribe NADA en el proyecto; el mensaje nombra el workflow, el paso, el archivo de pasos y la orden | 1 |

El resultado con la plantilla de hoy es exactamente: plantilla + bloque + rutas (en `push` y en `pull_request`) +
`timeout-minutes: 30`. La herramienta sigue sin lanzar procesos ni usar la red, y no repite el texto de los pasos: los
lee de su archivo.

**1.1 Test primero.** Crear `tests/Generador/WorkflowDeAstroConElMotorTest.php` con este contenido exacto:

`````php
<?php

declare(strict_types=1);

use Generador\Operaciones\CopiarArbol;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Finder\Finder;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * Con astro-react y motor-declarativo juntos, el workflow DEL PROYECTO
 * (.github/workflows/astro-cloudflare-pages.yml) tiene que compilar los dos paquetes «file:»
 * del motor antes de «npm ci». Lo deja así tools/aplicar-motor-en-astro.php, insertando los
 * pasos de presets/motor-declarativo/ci/astro-pasos-del-motor.yml. Sin el motor el workflow
 * es el de astro-react, byte a byte. El workflow que resulta no es una plantilla que el
 * candado de plantillas descubra: acá se le aplica la misma política.
 */
const PREFIJO_WORKFLOW_MOTOR_ASTRO = 'workflow-motor-astro-';

const WORKFLOW_DE_ASTRO = '.github/workflows/astro-cloudflare-pages.yml';

const PASOS_DEL_MOTOR_EN_CI = 'presets/motor-declarativo/ci/astro-pasos-del-motor.yml';

const PASO_DE_NPM_CI = 'Instalar dependencias de frontend-astro';

const NOMBRES_DE_LOS_PASOS_DEL_MOTOR = [
    'Toolchain de Rust y destino wasm32',
    'wasm-bindgen-cli 0.2.130',
    'Preparar el motor declarativo (@hefesto/astro-ui y validador Wasm)',
];

const RUTAS_DEL_MOTOR_EN_EL_WORKFLOW = "      - \"schemas/modulos/**\"\n      - \"packages/hefesto-astro-ui/**\"\n      - \"core-rs/**\"\n";

function proyectoConWorkflowDeAstro(): string
{
    $destino = sys_get_temp_dir().'/'.PREFIJO_WORKFLOW_MOTOR_ASTRO.bin2hex(random_bytes(4));
    mkdir($destino, 0o755, true);
    touch($destino.'/artisan');
    copy(base_path('CLAUDE.md'), $destino.'/CLAUDE.md');
    copy(base_path('.env.example'), $destino.'/.env.example');
    (new Process([PHP_BINARY, base_path('tools/aplicar-frontend-astro-react.php'), $destino, 'hefesto']))->mustRun();

    foreach (['packages/hefesto-astro-ui', 'core-rs/npm/validator-wasm'] as $paquete) {
        mkdir($destino.'/'.$paquete, 0o755, true);
        copy(base_path($paquete.'/package.json'), $destino.'/'.$paquete.'/package.json');
    }
    mkdir($destino.'/schemas/modulos', 0o755, true);
    foreach (glob(base_path('schemas/modulos/*.ui.schema.json')) ?: [] as $manifiesto) {
        copy($manifiesto, $destino.'/schemas/modulos/'.basename($manifiesto));
    }

    return $destino;
}

function aplicarElMotorAlProyectoConWorkflow(string $destino): Process
{
    $proceso = new Process([PHP_BINARY, base_path('tools/aplicar-motor-en-astro.php'), $destino], base_path(), null, null, 60);
    $proceso->run();

    return $proceso;
}

function huellaDelProyectoConWorkflow(string $directorio): string
{
    $huella = hash_init('sha256');
    foreach (Finder::create()->files()->in($directorio)->ignoreDotFiles(false)->sortByName() as $archivo) {
        hash_update($huella, $archivo->getRelativePathname()."\0".$archivo->getContents()."\0");
    }

    return hash_final($huella);
}

function plantillaDelWorkflowDeAstro(): string
{
    return (string) file_get_contents(base_path('presets/astro-react/archivos/'.WORKFLOW_DE_ASTRO));
}

function textoDeLosPasosDelMotor(): string
{
    return (string) file_get_contents(base_path(PASOS_DEL_MOTOR_EN_CI));
}

/** @return list<array<string, mixed>> */
function pasosDelMotorEnCi(): array
{
    // El archivo es un trozo de `steps:` con la sangría del workflow: se analiza bajo una clave.
    $pasos = Yaml::parse("pasos:\n".textoDeLosPasosDelMotor())['pasos'] ?? null;
    expect($pasos)->toBeArray();

    return array_values($pasos);
}

/** @return array<mixed> */
function workflowDeAstroParseado(string $texto): array
{
    $workflow = Yaml::parse($texto);
    expect($workflow)->toBeArray()->toHaveKey('jobs');

    return $workflow;
}

/** @return list<array<string, mixed>> */
function pasosDelWorkflowDeAstro(string $texto): array
{
    return array_values(workflowDeAstroParseado($texto)['jobs']['build-and-deploy']['steps']);
}

/**
 * @param  list<array<string, mixed>>  $pasos
 * @return list<string>
 */
function nombresDeLosPasos(array $pasos): array
{
    return array_map(fn (array $paso): string => (string) ($paso['name'] ?? ''), $pasos);
}

/** La política de PlantillasDeWorkflowsDePresetsTest y de tools/security/check-workflow-policy.sh, sobre un texto. */
function exigirPoliticaDeWorkflows(string $texto, string $cual): void
{
    $workflow = workflowDeAstroParseado($texto);
    $sinComentarios = (string) preg_replace('/^\s*#.*$/m', '', $texto);

    expect(preg_match('/^permissions:/m', $texto))->toBe(1, "{$cual}: sin permissions: por defecto")
        ->and($sinComentarios)->not->toMatch('/permissions:\s*(read-all|write-all)\b/')
        ->and($sinComentarios)->not->toMatch('/\b(curl|wget)\b[^\n|]*\|\s*(sudo\s+)?(ba|da|z)?sh\b/')
        ->and($sinComentarios)->not->toMatch('/\b(ba|da|z)?sh\s*<\(\s*(curl|wget)\b/')
        ->and(str_contains($sinComentarios, 'pull_request_target'))->toBeFalse("{$cual}: usa pull_request_target")
        ->and(str_contains($sinComentarios, 'sh.rustup.rs'))->toBeFalse("{$cual}: instala rustup con el instalador remoto")
        ->and(str_contains($sinComentarios, 'dtolnay/rust-toolchain'))->toBeFalse("{$cual}: instala Rust con una acción en vez del método de core-wasm");

    preg_match_all('/^\s*-?\s*uses:\s*(\S+)/m', $sinComentarios, $usos);
    expect($usos[1])->not->toBe([], "{$cual}: no encontré ninguna acción que revisar");
    foreach ($usos[1] as $uso) {
        expect($uso)->toMatch('/@[0-9a-f]{40}$/', "{$cual}: la acción {$uso} no está fijada por SHA de 40 caracteres");
    }

    foreach ($workflow['jobs'] as $job => $definicion) {
        expect($definicion['runs-on'] ?? null)->toBe('ubuntu-24.04', "{$cual}, job {$job}: runs-on debe ser ubuntu-24.04")
            ->and($definicion['timeout-minutes'] ?? null)->toBeInt("{$cual}, job {$job}: sin timeout-minutes")
            ->and($definicion)->not->toHaveKey('container')
            ->and($definicion)->not->toHaveKey('services');
    }
}

afterEach(function (): void {
    foreach (glob(sys_get_temp_dir().'/'.PREFIJO_WORKFLOW_MOTOR_ASTRO.'*') ?: [] as $ruta) {
        (new Filesystem)->remove($ruta);
    }
});

it('los pasos de CI del motor son los de core-wasm, sin acciones, condiciones ni secretos', function (): void {
    $pasos = pasosDelMotorEnCi();
    $texto = textoDeLosPasosDelMotor();
    $deCoreWasm = [];
    foreach (Yaml::parseFile(base_path('.github/workflows/core-wasm.yml'))['jobs']['wasm']['steps'] as $paso) {
        $deCoreWasm[(string) ($paso['name'] ?? '')] = $paso;
    }

    expect(nombresDeLosPasos($pasos))->toBe(NOMBRES_DE_LOS_PASOS_DEL_MOTOR);

    // EXACTAMENTE el método de core-wasm.yml: si allá cambia, este candado obliga a cambiarlo acá.
    foreach ([0, 1] as $i) {
        $original = $deCoreWasm[NOMBRES_DE_LOS_PASOS_DEL_MOTOR[$i]] ?? null;
        expect($original)->toBeArray('core-wasm.yml ya no tiene el paso «'.NOMBRES_DE_LOS_PASOS_DEL_MOTOR[$i].'»')
            ->and($pasos[$i]['run'])->toBe($original['run'])
            ->and($pasos[$i]['working-directory'])->toBe('core-rs')
            ->and($original['working-directory'])->toBe('core-rs');
    }
    expect($pasos[0]['run'])->toContain('bash "$GITHUB_WORKSPACE/tools/ci/instalar-rustup.sh"')
        ->toContain('rustup toolchain install --profile minimal')
        ->toContain('rustup target add wasm32-unknown-unknown')
        ->and($pasos[1]['run'])->toBe('cargo install --locked --version 0.2.130 wasm-bindgen-cli')
        ->and($pasos[2]['run'])->toBe('npm run motor:preparar')
        ->and($pasos[2]['working-directory'])->toBe('frontend-astro');

    foreach ($pasos as $paso) {
        expect(array_keys($paso))->toBe(['name', 'working-directory', 'run'], "el paso «{$paso['name']}» sólo lleva name, working-directory y run");
    }

    // Corren igual en una PR: nada de secretos, expresiones ni acciones de terceros.
    foreach (['${{', 'secrets.', 'uses:', 'sudo ', 'sh.rustup.rs', 'dtolnay/rust-toolchain', 'pull_request_target', "\t", "\r"] as $prohibido) {
        expect(str_contains($texto, $prohibido))->toBeFalse("los pasos de CI del motor contienen «{$prohibido}»");
    }
    expect($texto)->not->toMatch('/\b(curl|wget)\b/')
        ->and(str_starts_with($texto, "      # >>> motor-declarativo: preparar el motor antes de «npm ci»\n"))->toBeTrue()
        ->and(str_ends_with($texto, "      # <<< motor-declarativo\n\n"))->toBeTrue('el bloque termina con su marca y una línea en blanco, para separar del paso que sigue');

    // No es una plantilla de workflow ni un archivo de la integración: nadie lo copia tal cual.
    expect(file_exists(base_path('presets/motor-declarativo/astro/'.WORKFLOW_DE_ASTRO)))->toBeFalse()
        ->and(is_dir(base_path('presets/motor-declarativo/archivos')))->toBeFalse();
});

it('lo que esos pasos necesitan viaja al proyecto: el instalador de rustup y el toolchain fijado', function (): void {
    $coreRs = array_values(array_filter(
        operacionesDelPreset('rust-wasm'),
        fn (object $operacion): bool => $operacion instanceof CopiarArbol && $operacion->hacia() === 'core-rs',
    ));

    expect(is_file(base_path('tools/ci/instalar-rustup.sh')))->toBeTrue()
        ->and(elArbolBaseDejaAfuera('tools/ci/instalar-rustup.sh'))->toBeFalse('el árbol base dejó afuera tools/ci/instalar-rustup.sh: el workflow no podría instalar rustup')
        ->and(is_file(base_path('core-rs/rust-toolchain.toml')))->toBeTrue()
        ->and($coreRs)->toHaveCount(1)
        ->and($coreRs[0]->exclusiones()->dejaAfuera('rust-toolchain.toml'))->toBeFalse()
        ->and($coreRs[0]->exclusiones()->dejaAfuera('npm/validator-wasm/scripts/build.sh'))->toBeFalse();
});

it('con el motor, el workflow instala el toolchain y prepara el motor antes de npm ci, en ese orden', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    $plantilla = plantillaDelWorkflowDeAstro();
    expect((string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO))->toBe($plantilla);

    $proceso = aplicarElMotorAlProyectoConWorkflow($destino);
    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput().$proceso->getOutput())
        ->and($proceso->getOutput())->toContain(WORKFLOW_DE_ASTRO.': prepara el motor');

    $texto = (string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO);
    $antes = pasosDelWorkflowDeAstro($plantilla);
    $despues = pasosDelWorkflowDeAstro($texto);
    $nombres = nombresDeLosPasos($despues);
    $npmCi = array_search(PASO_DE_NPM_CI, $nombres, true);

    // Los tres pasos, juntos y en orden, inmediatamente antes de «npm ci»; lo demás, igual y en su orden.
    expect($npmCi)->toBe(5)
        ->and(array_slice($nombres, 2, 3))->toBe(NOMBRES_DE_LOS_PASOS_DEL_MOTOR)
        ->and(array_slice($despues, 2, 3))->toBe(pasosDelMotorEnCi())
        ->and([...array_slice($despues, 0, 2), ...array_slice($despues, 5)])->toBe($antes)
        ->and($nombres[1])->toBe('Configurar Node.js 22');

    // Todo paso que compila el sitio va después de preparar el motor.
    $compilan = array_keys(array_filter($despues, fn (array $paso): bool => str_contains((string) ($paso['run'] ?? ''), 'npm run build')));
    expect($compilan)->toBe([6, 7]);

    // Byte a byte: la plantilla más el bloque, las rutas del motor y el límite de tiempo. Nada más.
    $esperado = str_replace(
        ["      - name: Instalar dependencias de frontend-astro\n", "      - \"frontend-astro/**\"\n", "    timeout-minutes: 10\n"],
        [textoDeLosPasosDelMotor()."      - name: Instalar dependencias de frontend-astro\n", "      - \"frontend-astro/**\"\n".RUTAS_DEL_MOTOR_EN_EL_WORKFLOW, "    timeout-minutes: 30\n"],
        $plantilla,
    );
    expect($texto)->toBe($esperado);

    $workflow = workflowDeAstroParseado($texto);
    $original = workflowDeAstroParseado($plantilla);
    $on = $workflow['on'] ?? $workflow[true] ?? null;
    $rutas = ['frontend-astro/**', 'schemas/modulos/**', 'packages/hefesto-astro-ui/**', 'core-rs/**', 'cloudflared/**', 'docker-compose.tunnel.yml', WORKFLOW_DE_ASTRO];
    expect($on['push']['paths'])->toBe($rutas)
        ->and($on['pull_request']['paths'])->toBe($rutas)
        ->and($on['push']['branches'])->toBe(['main'])
        ->and($workflow['jobs']['build-and-deploy']['timeout-minutes'])->toBe(30)
        // El motor no pide ningún permiso nuevo ni toca la concurrencia.
        ->and($workflow['permissions'])->toBe($original['permissions'])
        ->and($workflow['permissions']['contents'])->toBe('read')
        ->and($workflow['concurrency'])->toBe($original['concurrency'])
        ->and(array_keys($workflow['jobs']))->toBe(['build-and-deploy']);
});

it('el workflow con el motor cumple la política de workflows del repo', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    expect(aplicarElMotorAlProyectoConWorkflow($destino)->getExitCode())->toBe(0);
    $texto = (string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO);

    expect($texto)->toContain('npm run motor:preparar');
    exigirPoliticaDeWorkflows(plantillaDelWorkflowDeAstro(), 'la plantilla de astro-react');
    exigirPoliticaDeWorkflows($texto, 'el workflow con el motor');

    // Los pasos del motor no reciben secretos: los secretos siguen sólo donde ya estaban.
    $conSecretos = fn (string $workflow): array => array_values(array_filter(
        nombresDeLosPasos(array_filter(pasosDelWorkflowDeAstro($workflow), fn (array $paso): bool => str_contains(json_encode($paso, JSON_THROW_ON_ERROR), 'secrets.'))),
    ));
    expect($conSecretos($texto))->toBe($conSecretos(plantillaDelWorkflowDeAstro()))
        ->and(array_intersect($conSecretos($texto), NOMBRES_DE_LOS_PASOS_DEL_MOTOR))->toBe([]);
});

it('el candado tools/security/check-workflow-policy.sh aprueba el proyecto con el motor', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    expect(aplicarElMotorAlProyectoConWorkflow($destino)->getExitCode())->toBe(0);
    expect((string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO))->toContain('cargo install --locked --version 0.2.130 wasm-bindgen-cli');

    $politica = new Process([(string) (new ExecutableFinder)->find('bash'), base_path('tools/security/check-workflow-policy.sh'), $destino], base_path(), null, null, 60);
    $politica->run();

    expect($politica->getExitCode())->toBe(0, $politica->getErrorOutput().$politica->getOutput())
        ->and($politica->getOutput())->toContain('Política de workflows OK');

    // Y detecta lo que tiene que detectar sobre ese mismo proyecto: una acción sin fijar.
    $ruta = $destino.'/'.WORKFLOW_DE_ASTRO;
    file_put_contents($ruta, (string) preg_replace('/(actions\/checkout)@[0-9a-f]{40}/', '$1@v7', (string) file_get_contents($ruta)));
    $politica = new Process([(string) (new ExecutableFinder)->find('bash'), base_path('tools/security/check-workflow-policy.sh'), $destino], base_path(), null, null, 60);
    $politica->run();
    expect($politica->getExitCode())->toBe(1)
        ->and($politica->getErrorOutput())->toContain('action sin SHA inmutable');
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('bash') === null ? 'bash' : null), 'el candado de política es un script de bash');

it('sin el motor, el workflow del proyecto es byte a byte el del preset astro-react', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    $plantilla = plantillaDelWorkflowDeAstro();

    expect((string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO))->toBe($plantilla)
        ->and(hash_file('sha256', $destino.'/'.WORKFLOW_DE_ASTRO))->toBe(hash_file('sha256', base_path('presets/astro-react/archivos/'.WORKFLOW_DE_ASTRO)));

    // La plantilla de astro-react no sabe del motor: ni pasos condicionales ni Rust.
    foreach (['motor', 'cargo', 'rustup', 'wasm', 'schemas/modulos', 'hashFiles'] as $ajeno) {
        expect(str_contains($plantilla, $ajeno))->toBeFalse("la plantilla de astro-react menciona «{$ajeno}»");
    }
    expect(workflowDeAstroParseado($plantilla)['jobs']['build-and-deploy']['timeout-minutes'])->toBe(10)
        ->and(nombresDeLosPasos(pasosDelWorkflowDeAstro($plantilla))[2])->toBe(PASO_DE_NPM_CI);
});

it('aplicarla dos veces deja el workflow igual y no toca uno que ya corre motor:preparar', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    expect(aplicarElMotorAlProyectoConWorkflow($destino)->getExitCode())->toBe(0);
    $primera = (string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO);

    $segunda = aplicarElMotorAlProyectoConWorkflow($destino);
    expect($segunda->getExitCode())->toBe(0, $segunda->getErrorOutput())
        ->and($segunda->getOutput())->toContain(WORKFLOW_DE_ASTRO.': ya corría «npm run motor:preparar», no se tocó')
        ->and((string) file_get_contents($destino.'/'.WORKFLOW_DE_ASTRO))->toBe($primera)
        ->and(substr_count($primera, 'npm run motor:preparar'))->toBe(1)
        ->and(substr_count($primera, '"schemas/modulos/**"'))->toBe(2);

    // Quien lo cableó a mano (a su manera) conserva su workflow tal cual.
    $aMano = proyectoConWorkflowDeAstro();
    $propio = str_replace('        run: npm ci --no-audit --no-fund', "        run: |\n          npm run motor:preparar\n          npm ci --no-audit --no-fund", plantillaDelWorkflowDeAstro());
    file_put_contents($aMano.'/'.WORKFLOW_DE_ASTRO, $propio);

    $proceso = aplicarElMotorAlProyectoConWorkflow($aMano);
    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput())
        ->and((string) file_get_contents($aMano.'/'.WORKFLOW_DE_ASTRO))->toBe($propio);
});

it('no baja un límite de tiempo que el proyecto ya subió', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    $ruta = $destino.'/'.WORKFLOW_DE_ASTRO;
    file_put_contents($ruta, str_replace('    timeout-minutes: 10', '    timeout-minutes: 45', plantillaDelWorkflowDeAstro()));

    expect(aplicarElMotorAlProyectoConWorkflow($destino)->getExitCode())->toBe(0);

    $workflow = workflowDeAstroParseado((string) file_get_contents($ruta));
    expect($workflow['jobs']['build-and-deploy']['timeout-minutes'])->toBe(45)
        ->and(array_slice(nombresDeLosPasos(pasosDelWorkflowDeAstro((string) file_get_contents($ruta))), 2, 3))->toBe(NOMBRES_DE_LOS_PASOS_DEL_MOTOR);
});

it('un workflow sin el paso de npm ci esperado detiene la herramienta antes de escribir nada', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    $ruta = $destino.'/'.WORKFLOW_DE_ASTRO;
    file_put_contents($ruta, str_replace('- name: '.PASO_DE_NPM_CI, '- name: Instalar', plantillaDelWorkflowDeAstro()));
    $antes = huellaDelProyectoConWorkflow($destino);

    $proceso = aplicarElMotorAlProyectoConWorkflow($destino);

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput())->toContain(WORKFLOW_DE_ASTRO)
        ->and($proceso->getErrorOutput())->toContain('«'.PASO_DE_NPM_CI.'»')
        ->and($proceso->getErrorOutput())->toContain(PASOS_DEL_MOTOR_EN_CI)
        ->and($proceso->getErrorOutput())->toContain('npm run motor:preparar')
        ->and(huellaDelProyectoConWorkflow($destino))->toBe($antes, 'la herramienta escribió en el proyecto antes de fallar')
        ->and(is_file($destino.'/frontend-astro/.npmrc'))->toBeFalse();

    // Dos pasos con ese nombre tampoco: no se adivina cuál es.
    $repetido = proyectoConWorkflowDeAstro();
    $ancla = '      - name: '.PASO_DE_NPM_CI."\n";
    file_put_contents($repetido.'/'.WORKFLOW_DE_ASTRO, str_replace($ancla, $ancla."        if: false\n".$ancla, plantillaDelWorkflowDeAstro()));
    expect(aplicarElMotorAlProyectoConWorkflow($repetido)->getExitCode())->toBe(1);
});

it('sin workflow de Cloudflare Pages conecta el frontend igual y no crea ninguno', function (): void {
    $destino = proyectoConWorkflowDeAstro();
    unlink($destino.'/'.WORKFLOW_DE_ASTRO);

    $proceso = aplicarElMotorAlProyectoConWorkflow($destino);

    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput())
        ->and($proceso->getOutput())->toContain(WORKFLOW_DE_ASTRO.': no existe, no hay workflow que preparar')
        ->and(file_exists($destino.'/'.WORKFLOW_DE_ASTRO))->toBeFalse()
        ->and(is_file($destino.'/frontend-astro/src/pages/motor/[modulo].astro'))->toBeTrue();
});

it('la herramienta sigue sin lanzar procesos ni tocar la red, y lee los pasos de su preset', function (): void {
    $fuente = (string) file_get_contents(base_path('tools/aplicar-motor-en-astro.php'));

    expect(preg_match('/\b(exec|shell_exec|passthru|system|popen|proc_open)\s*\(/', $fuente))->toBe(0)
        ->and(preg_match('/\b(curl_|fsockopen|stream_socket_client)|https?:\/\//', $fuente))->toBe(0)
        ->and($fuente)->toContain("__DIR__.'/../".PASOS_DEL_MOTOR_EN_CI."'")
        // Los pasos viven en UN archivo: la herramienta no los repite.
        ->and(str_contains($fuente, 'cargo install'))->toBeFalse()
        ->and(str_contains($fuente, 'rustup '))->toBeFalse();
});
`````

Registrar el rojo (con sólo el test escrito):

```bash
bash $S/verificar.sh md-astro-ci 1 --rojo 'vendor/bin/pest tests/Generador/WorkflowDeAstroConElMotorTest.php'
# Esperado: 9 failed, 2 passed (pasan «lo que esos pasos necesitan viaja al proyecto» y «sin el motor, el workflow
# del proyecto es byte a byte el del preset astro-react», que son candados de lo que ya existe) → verificar.sh sale 0
```

**1.2 Crear `presets/motor-declarativo/ci/astro-pasos-del-motor.yml`** con este contenido exacto (seis espacios de
sangría, empieza en la marca `# >>>` y termina con la marca `# <<<` seguida de UNA línea en blanco; los `run` de los dos
primeros pasos son copia literal de `.github/workflows/core-wasm.yml:70-79` y `:89`, y el test los compara):

`````yaml
      # >>> motor-declarativo: preparar el motor antes de «npm ci»
      # @hefesto/astro-ui y @hefesto/validator-wasm son dependencias «file:» que no versionan su
      # dist/: se compilan acá. Mismo método que .github/workflows/core-wasm.yml: la versión del
      # compilador la fija core-rs/rust-toolchain.toml y, sin rustup, se instala con
      # tools/ci/instalar-rustup.sh (versión fija y sha256 fijado en el repo). Ningún paso
      # recibe secretos: corren igual en una PR.
      - name: Toolchain de Rust y destino wasm32
        working-directory: core-rs
        run: |
          set -euo pipefail
          if ! command -v rustup >/dev/null 2>&1; then
            # Runner sin rustup (VM del Xeon): instalador fijado y verificado por sha256 en el repo.
            bash "$GITHUB_WORKSPACE/tools/ci/instalar-rustup.sh"
            export PATH="$HOME/.cargo/bin:$PATH"
          fi
          rustup toolchain install --profile minimal --component clippy,rustfmt --no-self-update
          rustup target add wasm32-unknown-unknown
          cargo --version

      # La versión de la CLI tiene que coincidir con la del crate wasm-bindgen (=0.2.130).
      # working-directory: core-rs, para que cargo use el toolchain que fija
      # core-rs/rust-toolchain.toml y no el que el runner traiga por defecto.
      - name: wasm-bindgen-cli 0.2.130
        working-directory: core-rs
        run: cargo install --locked --version 0.2.130 wasm-bindgen-cli

      - name: Preparar el motor declarativo (@hefesto/astro-ui y validador Wasm)
        working-directory: frontend-astro
        run: npm run motor:preparar
      # <<< motor-declarativo

`````

**1.3 Modificar `tools/aplicar-motor-en-astro.php`** con este diff exacto (docblock, seis constantes, la función
`workflowConElMotor()`, la ruta de los pasos, la decisión antes de escribir, el paso 12 nuevo y la línea del reporte;
los pasos 12 y 13 viejos pasan a ser 13 y 14):

`````diff
diff --git a/tools/aplicar-motor-en-astro.php b/tools/aplicar-motor-en-astro.php
index c442c74..409089b 100644
--- a/tools/aplicar-motor-en-astro.php
+++ b/tools/aplicar-motor-en-astro.php
@@ -7,7 +7,8 @@ declare(strict_types=1);
  * (astro-react y motor-declarativo): copia la página /motor/<modulo>/, su isla React y su hoja
  * de estilos, declara @hefesto/astro-ui y @hefesto/validator-wasm como dependencias «file:»
  * (en package.json y en package-lock.json), los anota como código propio en
- * third-party-licenses.json, sube performance-budget.json lo que pesa el validador Wasm y
+ * third-party-licenses.json, sube performance-budget.json lo que pesa el validador Wasm,
+ * hace que .github/workflows/astro-cloudflare-pages.yml prepare el motor antes de «npm ci» y
  * anexa su sección a CLAUDE.md.
  *
  * Uso: php tools/aplicar-motor-en-astro.php <proyecto>
@@ -24,6 +25,23 @@ const ENCABEZADO_DE_CLAUDE = '## Motor declarativo en el frontend Astro';
 
 const PREPARAR = 'npm --prefix ../packages/hefesto-astro-ui ci --no-audit --no-fund && npm --prefix ../packages/hefesto-astro-ui run build && npm --prefix ../core-rs/npm/validator-wasm run build';
 
+const WORKFLOW = '.github/workflows/astro-cloudflare-pages.yml';
+
+/** Si el workflow ya la trae (la puso esta herramienta o alguien a mano), no se toca. */
+const ORDEN_DE_PREPARAR = 'npm run motor:preparar';
+
+/** El paso de «npm ci» del workflow de astro-react: los pasos del motor van justo antes. */
+const ANCLA_DEL_WORKFLOW = "      - name: Instalar dependencias de frontend-astro\n";
+
+/** La línea de `paths:` que el workflow repite en push y en pull_request. */
+const RUTA_DEL_FRONTEND = "      - \"frontend-astro/**\"\n";
+
+/** Lo que el sitio compila además de frontend-astro/ cuando tiene el motor. */
+const RUTAS_DEL_MOTOR = "      - \"schemas/modulos/**\"\n      - \"packages/hefesto-astro-ui/**\"\n      - \"core-rs/**\"\n";
+
+/** Instalar wasm-bindgen-cli y compilar el validador no caben en los 10 minutos de astro-react. */
+const MINUTOS_CON_EL_MOTOR = 30;
+
 /** Paquete npm => carpeta del proyecto, relativa a frontend-astro/. */
 const PAQUETES = [
     '@hefesto/astro-ui' => '../packages/hefesto-astro-ui',
@@ -87,6 +105,22 @@ function escribirJson(string $ruta, stdClass $datos): void
     file_put_contents($ruta, json_encode($datos, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)."\n");
 }
 
+/** El workflow con el motor: sus pasos antes de «npm ci», sus rutas en cada `paths:` y más tiempo (nunca menos). */
+function workflowConElMotor(string $workflow, string $pasos): string
+{
+    $workflow = str_replace(ANCLA_DEL_WORKFLOW, $pasos.ANCLA_DEL_WORKFLOW, $workflow);
+
+    if (! str_contains($workflow, '"schemas/modulos/**"')) {
+        $workflow = str_replace(RUTA_DEL_FRONTEND, RUTA_DEL_FRONTEND.RUTAS_DEL_MOTOR, $workflow);
+    }
+
+    return (string) preg_replace_callback(
+        '/^(    timeout-minutes: )(\d+)$/m',
+        fn (array $m): string => $m[1].max((int) $m[2], MINUTOS_CON_EL_MOTOR),
+        $workflow,
+    );
+}
+
 // ---------------------------------------------------------------------------
 // 1) Argumentos
 // ---------------------------------------------------------------------------
@@ -101,6 +135,7 @@ if ($dest === '' || ! is_dir($dest)) {
 // ---------------------------------------------------------------------------
 $origen = __DIR__.'/../presets/motor-declarativo/astro';
 $rutaSeccion = __DIR__.'/../presets/motor-declarativo/CLAUDE-motor-astro.md';
+$rutaPasos = __DIR__.'/../presets/motor-declarativo/ci/astro-pasos-del-motor.yml';
 
 if (! is_dir($origen)) {
     morir("No encuentro los archivos de la integración en {$origen}");
@@ -195,6 +230,24 @@ $overrides = seccionDeJson($licencias, 'overrides', 'frontend-astro/third-party-
 
 $seccionDeClaude = (string) file_get_contents($rutaSeccion);
 
+// El workflow de despliegue: null si no hay nada que escribirle.
+$rutaWorkflow = $dest.'/'.WORKFLOW;
+$workflowConMotor = null;
+
+if (is_file($rutaWorkflow)) {
+    $workflow = (string) file_get_contents($rutaWorkflow);
+
+    if (! str_contains($workflow, ORDEN_DE_PREPARAR)) {
+        if (! is_file($rutaPasos)) {
+            morir("No encuentro los pasos de CI del motor en {$rutaPasos}");
+        }
+        if (substr_count($workflow, ANCLA_DEL_WORKFLOW) !== 1) {
+            morir(WORKFLOW.' no tiene exactamente un paso «Instalar dependencias de frontend-astro»: no sé dónde preparar el motor. Agrégale a mano, antes de «npm ci», los pasos de presets/motor-declarativo/ci/astro-pasos-del-motor.yml del scaffold (terminan en «'.ORDEN_DE_PREPARAR.'») y vuelve a aplicar.');
+        }
+        $workflowConMotor = workflowConElMotor($workflow, (string) file_get_contents($rutaPasos));
+    }
+}
+
 // ---------------------------------------------------------------------------
 // 7) Copiar el árbol de la integración sobre el proyecto (incluye el .npmrc)
 // ---------------------------------------------------------------------------
@@ -265,7 +318,14 @@ foreach (PRESUPUESTO as $clave => $minimo) {
 escribirJson($rutaPresupuesto, $presupuesto);
 
 // ---------------------------------------------------------------------------
-// 12) CLAUDE.md del proyecto
+// 12) El workflow de Cloudflare Pages prepara el motor antes de «npm ci»
+// ---------------------------------------------------------------------------
+if ($workflowConMotor !== null) {
+    file_put_contents($rutaWorkflow, $workflowConMotor);
+}
+
+// ---------------------------------------------------------------------------
+// 13) CLAUDE.md del proyecto
 // ---------------------------------------------------------------------------
 $rutaClaude = $dest.'/CLAUDE.md';
 $claude = is_file($rutaClaude) ? (string) file_get_contents($rutaClaude) : '';
@@ -275,10 +335,15 @@ if (! str_contains($claude, ENCABEZADO_DE_CLAUDE)) {
 }
 
 // ---------------------------------------------------------------------------
-// 13) Reporte
+// 14) Reporte
 // ---------------------------------------------------------------------------
 echo "   archivos del motor declarativo copiados a frontend-astro/: {$copiados}\n";
 echo '   dependencias file: '.implode(' y ', array_keys(PAQUETES))." en package.json y package-lock.json\n";
 echo "   antes de «npm ci», dentro de frontend-astro/: npm run motor:preparar\n";
+echo '   '.WORKFLOW.': '.match (true) {
+    $workflowConMotor !== null => 'prepara el motor (Rust, wasm-bindgen-cli 0.2.130 y motor:preparar) antes de «npm ci»',
+    is_file($rutaWorkflow) => 'ya corría «'.ORDEN_DE_PREPARAR.'», no se tocó',
+    default => 'no existe, no hay workflow que preparar',
+}."\n";
 
 exit(0);
`````

**Verificación:**

```bash
bash $S/verificar.sh md-astro-ci 1 'vendor/bin/pest tests/Generador/WorkflowDeAstroConElMotorTest.php tests/Generador/AplicarMotorEnAstroTest.php tests/Generador/ArchivosDelMotorEnAstroTest.php tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PlantillasDeWorkflowsDePresetsTest.php'
# Esperado: 59 passed, 0 failed (el caso del grupo lento corre o se salta con su motivo de entorno)
bash $S/verificar.sh md-astro-ci 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# Esperado: [OK] No errors
bash $S/verificar.sh md-astro-ci 1 'vendor/bin/pint --test tools/aplicar-motor-en-astro.php tests/Generador/WorkflowDeAstroConElMotorTest.php'
# Esperado: {"result":"passed"} (o PASS)
```

**Criterios:** los 11 casos del test nuevo en verde; los tests existentes de la herramienta y del preset siguen en
verde sin haberlos tocado; `wc -l tools/aplicar-motor-en-astro.php` da 349; la herramienta no contiene `cargo install`,
`rustup `, `Process`, `exec(`, `proc_open(` ni `http`. Commit:
`feat(motor-declarativo): el workflow de Cloudflare Pages del proyecto prepara el motor antes de npm ci`
(`git add -- presets/motor-declarativo/ci/astro-pasos-del-motor.yml tests/Generador/WorkflowDeAstroConElMotorTest.php`
y luego `git commit --only -- presets/motor-declarativo/ci/astro-pasos-del-motor.yml tests/Generador/WorkflowDeAstroConElMotorTest.php tools/aplicar-motor-en-astro.php`).

## Tarea 2: El preset exige el workflow cableado, sube de versión y documenta CI y túnel

**Archivos:** modificar `tests/Generador/PresetMotorDeclarativoEnAstroTest.php`,
`tests/Generador/PresetMotorDeclarativoTest.php`, `tests/Generador/ArchivosDelMotorEnAstroTest.php`,
`presets/motor-declarativo/Preset.php`, `presets/motor-declarativo/preset.json` y
`presets/motor-declarativo/CLAUDE-motor-astro.md`.

**Contrato:**

- `comprobarAstro()` devuelve además un error si `.github/workflows/astro-cloudflare-pages.yml` existe y no contiene
  `npm run motor:preparar`. Si el workflow no existe, no es un error.
- Ficha: `version` 1.2.0; la descripción dice que el workflow del proyecto queda preparando el motor. `requiere`,
  `incompatibleCon` e `idempotente` no cambian. La lista de operaciones no cambia (sigue siendo la última).
- La sección de `CLAUDE.md`: la viñeta **CI** describe lo que el workflow hace; la viñeta **Envío desde el sitio
  público** remite a una subsección nueva `### Enrutar /api/v1/* al backend por el túnel`, que es sólo un patrón (sin
  hostnames, credenciales ni pasos de despliegue). La sección conserva UN solo encabezado `## ` (la herramienta lo usa
  para no anexarla dos veces).

**2.1 Tests primero.** Aplicar estos tres diffs exactos.

`tests/Generador/PresetMotorDeclarativoEnAstroTest.php` (el `use` de Yaml, la versión en dos lugares, tres casos nuevos
antes del caso de `scaffold add` y una aserción más dentro de ese caso):

`````diff
diff --git a/tests/Generador/PresetMotorDeclarativoEnAstroTest.php b/tests/Generador/PresetMotorDeclarativoEnAstroTest.php
index dde03b8..18459b9 100644
--- a/tests/Generador/PresetMotorDeclarativoEnAstroTest.php
+++ b/tests/Generador/PresetMotorDeclarativoEnAstroTest.php
@@ -14,6 +14,7 @@ use Symfony\Component\Filesystem\Filesystem;
 use Symfony\Component\Finder\Finder;
 use Symfony\Component\Process\ExecutableFinder;
 use Symfony\Component\Process\Process;
+use Symfony\Component\Yaml\Yaml;
 
 require_once __DIR__.'/Nucleo/ayudas.php';
 
@@ -91,7 +92,7 @@ it('la conexión con Astro es la última operación del preset y envuelve a su h
         ->and($conexion->argumentos())->toBe(['{destino}'])
         ->and($conexion->describir())->toContain('frontend-astro/')
         ->and(is_file(base_path($conexion->script())))->toBeTrue()
-        ->and($ficha->version)->toBe('1.1.0', 'el preset cambió lo que hace: su versión sube a 1.1.0')
+        ->and($ficha->version)->toBe('1.2.0', 'el preset cambió lo que hace: su versión sube a 1.2.0')
         ->and($ficha->idempotente)->toBeFalse()
         // astro-react no es un requisito: el motor sirve igual a un proyecto Livewire o Inertia.
         ->and($ficha->requiere)->toBe(['rust-wasm', 'polars'])
@@ -195,6 +196,89 @@ it('la comprobación pasa sin frontend Astro y exige la conexión completa cuand
     expect(fn () => conexionDelMotorConAstro($conAstro)->verificar($conAstro))->toThrow(ErrorDeOperacion::class, 'package-lock.json');
 });
 
+it('con los dos presets el workflow del proyecto instala el toolchain y prepara el motor antes de compilar', function (): void {
+    $proyecto = proyectoParaMotorYAstro(conAstro: true);
+    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
+    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);
+
+    $texto = (string) file_get_contents($proyecto->ruta('.github/workflows/astro-cloudflare-pages.yml'));
+    $workflow = Yaml::parse($texto);
+    expect($workflow)->toBeArray()->toHaveKey('jobs');
+    $pasos = array_values($workflow['jobs']['build-and-deploy']['steps']);
+    $posicion = function (string $fragmento) use ($pasos): int {
+        foreach ($pasos as $i => $paso) {
+            if (str_contains((string) ($paso['run'] ?? ''), $fragmento)) {
+                return $i;
+            }
+        }
+
+        return -1;
+    };
+
+    $toolchain = $posicion('rustup toolchain install --profile minimal');
+    $wasmBindgen = $posicion('cargo install --locked --version 0.2.130 wasm-bindgen-cli');
+    $preparar = $posicion('npm run motor:preparar');
+    $npmCi = $posicion('npm ci --no-audit --no-fund');
+    $build = $posicion('npm run build');
+
+    expect($toolchain)->toBeGreaterThan(0)
+        ->and($wasmBindgen)->toBe($toolchain + 1)
+        ->and($preparar)->toBe($toolchain + 2)
+        ->and($npmCi)->toBe($toolchain + 3)
+        ->and($build)->toBeGreaterThan($npmCi)
+        ->and($pasos[$toolchain]['run'])->toContain('bash "$GITHUB_WORKSPACE/tools/ci/instalar-rustup.sh"')
+        ->and($pasos[$toolchain]['working-directory'])->toBe('core-rs')
+        ->and($pasos[$wasmBindgen]['working-directory'])->toBe('core-rs')
+        ->and($pasos[$preparar]['working-directory'])->toBe('frontend-astro')
+        ->and($workflow['permissions']['contents'])->toBe('read')
+        ->and($workflow['jobs']['build-and-deploy']['runs-on'])->toBe('ubuntu-24.04')
+        ->and($workflow['jobs']['build-and-deploy']['timeout-minutes'])->toBe(30);
+
+    // Toda acción sigue fijada por SHA y los pasos del motor no suman ninguna.
+    preg_match_all('/^\s*-?\s*uses:\s*(\S+)/m', (string) preg_replace('/^\s*#.*$/m', '', $texto), $usos);
+    $plantilla = (string) file_get_contents(base_path('presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml'));
+    expect($usos[1])->toHaveCount(substr_count($plantilla, ' uses: '));
+    foreach ($usos[1] as $uso) {
+        expect($uso)->toMatch('/@[0-9a-f]{40}$/', "la acción {$uso} no está fijada por SHA de 40 caracteres");
+    }
+
+    // Lo que esos pasos usan existe en el proyecto, cada cosa de su preset.
+    foreach (['core-rs/rust-toolchain.toml', 'core-rs/Cargo.lock', 'core-rs/npm/validator-wasm/scripts/build.sh', 'packages/hefesto-astro-ui/package-lock.json', 'packages/hefesto-astro-ui/tsconfig.build.json'] as $archivo) {
+        expect(is_file($proyecto->ruta($archivo)))->toBeTrue("falta {$archivo}: el workflow no podría preparar el motor");
+    }
+    expect(json_decode((string) file_get_contents($proyecto->ruta('frontend-astro/package.json')), true, 512, JSON_THROW_ON_ERROR)['scripts']['motor:preparar'])
+        ->toContain('npm --prefix ../packages/hefesto-astro-ui ci')
+        ->toContain('npm --prefix ../core-rs/npm/validator-wasm run build');
+});
+
+it('con astro-react y sin el motor el workflow del proyecto queda byte a byte como el del preset', function (): void {
+    $proyecto = proyectoParaMotorYAstro(conAstro: true);
+    $plantilla = base_path('presets/astro-react/archivos/.github/workflows/astro-cloudflare-pages.yml');
+    expect(hash_file('sha256', $proyecto->ruta('.github/workflows/astro-cloudflare-pages.yml')))->toBe(hash_file('sha256', $plantilla));
+
+    // rust-wasm trae core-rs/ y los manifiestos, pero no es el motor: el workflow no cambia.
+    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
+
+    expect(hash_file('sha256', $proyecto->ruta('.github/workflows/astro-cloudflare-pages.yml')))->toBe(hash_file('sha256', $plantilla))
+        ->and(str_contains((string) file_get_contents($plantilla), 'motor'))->toBeFalse();
+});
+
+it('la comprobación exige que el workflow del proyecto prepare el motor, si el proyecto tiene workflow', function (): void {
+    $proyecto = proyectoParaMotorYAstro(conAstro: true);
+    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
+    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);
+    $ruta = $proyecto->ruta('.github/workflows/astro-cloudflare-pages.yml');
+    expect(fn () => conexionDelMotorConAstro($proyecto)->verificar($proyecto))->not->toThrow(ErrorDeOperacion::class);
+
+    // Alguien quitó el paso: «npm ci» ya no encontraría el dist/ de los paquetes.
+    file_put_contents($ruta, str_replace('npm run motor:preparar', 'true', (string) file_get_contents($ruta)));
+    expect(fn () => conexionDelMotorConAstro($proyecto)->verificar($proyecto))->toThrow(ErrorDeOperacion::class, 'astro-cloudflare-pages.yml no corre «npm run motor:preparar»');
+
+    // Sin workflow no hay CI que preparar: la conexión del frontend sigue siendo válida.
+    unlink($ruta);
+    expect(fn () => conexionDelMotorConAstro($proyecto)->verificar($proyecto))->not->toThrow(ErrorDeOperacion::class);
+});
+
 it('scaffold add motor-declarativo conecta el frontend de un proyecto que ya tenía astro-react', function (): void {
     $git = (string) (new ExecutableFinder)->find('git');
     $registro = Registro::desdeDirectorio(base_path('presets'));
@@ -212,7 +296,8 @@ it('scaffold add motor-declarativo conecta el frontend de un proyecto que ya ten
     expect($add->getExitCode())->toBe(0, $add->getErrorOutput().$add->getOutput())
         ->and(is_file($proyecto->ruta('frontend-astro/src/pages/motor/[modulo].astro')))->toBeTrue()
         ->and(json_decode((string) file_get_contents($proyecto->ruta('frontend-astro/package.json')), true)['dependencies']['@hefesto/astro-ui'])->toBe('file:../packages/hefesto-astro-ui')
-        ->and(Meta::leer($proyecto->destino)['opcionales']['motor-declarativo'])->toBe('1.1.0');
+        ->and(substr_count((string) file_get_contents($proyecto->ruta('.github/workflows/astro-cloudflare-pages.yml')), 'npm run motor:preparar'))->toBe(1)
+        ->and(Meta::leer($proyecto->destino)['opcionales']['motor-declarativo'])->toBe('1.2.0');
 })->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'add exige git');
 
 it('con los dos presets el frontend instala, compila y pasa todas sus validaciones', function (): void {
`````

`tests/Generador/PresetMotorDeclarativoTest.php` (la versión en dos lugares y cuatro textos que la ficha debe mencionar):

`````diff
diff --git a/tests/Generador/PresetMotorDeclarativoTest.php b/tests/Generador/PresetMotorDeclarativoTest.php
index 5976fde..7dd48b1 100644
--- a/tests/Generador/PresetMotorDeclarativoTest.php
+++ b/tests/Generador/PresetMotorDeclarativoTest.php
@@ -130,7 +130,7 @@ it('la ficha lo declara opcional, sobre rust-wasm y polars, y cuenta lo que trae
     expect($ficha->tipo)->toBe('opcional')
         ->and($ficha->requiere)->toBe(['rust-wasm', 'polars'])
         ->and($ficha->incompatibleCon)->toBe([])
-        ->and($ficha->version)->toBe('1.1.0')
+        ->and($ficha->version)->toBe('1.2.0')
         // Envuelve tools/sincronizar-lock-composer.php: lo exige ContratosDePresetsTest.
         ->and($ficha->idempotente)->toBeFalse();
 
@@ -138,6 +138,7 @@ it('la ficha lo declara opcional, sobre rust-wasm y polars, y cuenta lo que trae
         'schemas/', 'tools/compilar-esquemas-ui.mjs', 'tools/motor-declarativo', 'packages/hefesto-php', 'packages/hefesto-astro-ui', 'packages/hefesto-mobile-ui',
         'esquemas-ui.yml', 'motor-declarativo.yml', 'hefesto/php', 'composer.lock', '.dockerignore', 'Dockerfile', 'rust-wasm', 'polars', 'composer', 'npm ci --prefix schemas',
         'astro-react', 'frontend-astro/', 'src/pages/motor/[modulo].astro', '@hefesto/astro-ui', '@hefesto/validator-wasm', 'npm run motor:preparar',
+        '.github/workflows/astro-cloudflare-pages.yml', 'core-rs/rust-toolchain.toml', 'cargo install --locked --version 0.2.130 wasm-bindgen-cli', '30 minutos',
     ] as $esperado) {
         expect(str_contains($ficha->descripcion, $esperado))->toBeTrue("la ficha de motor-declarativo no menciona {$esperado}");
     }
@@ -439,7 +440,7 @@ it('scaffold add motor-declarativo exige rust-wasm y polars, y con ellos lo apli
         ->and(is_file($conNucleo->ruta('tools/compilar-esquemas-ui.mjs')))->toBeTrue()
         ->and(is_file($conNucleo->ruta('packages/hefesto-php/composer.json')))->toBeTrue()
         ->and(array_keys(Meta::leer($conNucleo->destino)['opcionales']))->toBe(['rust-wasm', 'polars', 'motor-declarativo'])
-        ->and(Meta::leer($conNucleo->destino)['opcionales']['motor-declarativo'])->toBe('1.1.0')
+        ->and(Meta::leer($conNucleo->destino)['opcionales']['motor-declarativo'])->toBe('1.2.0')
         ->and(json_decode((string) file_get_contents($conNucleo->ruta(Meta::MANIFIESTO)), true)['opcionales'])->toBe(['rust-wasm', 'polars', 'motor-declarativo'])
         ->and(LocksDeDependencias::composerSinSincronizar($conNucleo->destino, ['hefesto/php']))->toBe([]);
 })->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'add exige git');
`````

`tests/Generador/ArchivosDelMotorEnAstroTest.php` (un caso nuevo antes del de la licencia):

`````diff
diff --git a/tests/Generador/ArchivosDelMotorEnAstroTest.php b/tests/Generador/ArchivosDelMotorEnAstroTest.php
index c63be2a..1116468 100644
--- a/tests/Generador/ArchivosDelMotorEnAstroTest.php
+++ b/tests/Generador/ArchivosDelMotorEnAstroTest.php
@@ -107,6 +107,37 @@ it('la sección de CLAUDE.md dice lo que el proyecto tiene que saber', function
     }
 });
 
+it('la sección dice que el workflow ya prepara el motor y cómo llega /api/v1 al backend por el túnel', function (): void {
+    $seccion = (string) file_get_contents(base_path('presets/motor-declarativo/CLAUDE-motor-astro.md'));
+
+    // CI: lo que el workflow hace hoy, no lo que le faltaba.
+    foreach (['core-rs/rust-toolchain.toml', 'tools/ci/instalar-rustup.sh', 'cargo install --locked --version 0.2.130 wasm-bindgen-cli', '30 minutos', '`schemas/modulos/**`', '`packages/hefesto-astro-ui/**`', '`core-rs/**`', '«Instalar dependencias de frontend-astro»'] as $esperado) {
+        expect(str_contains($seccion, $esperado))->toBeTrue("la sección de CLAUDE.md no menciona {$esperado}");
+    }
+    expect(str_contains($seccion, 'todavía no corre'))->toBeFalse('la sección sigue diciendo que el workflow no prepara el motor');
+
+    // El túnel: sólo documentado, con las piezas que el proyecto ya trae y sus límites.
+    expect(substr_count($seccion, "\n### Enrutar `/api/v1/*` al backend por el túnel\n"))->toBe(1)
+        ->and(substr_count($seccion, "\n## "))->toBe(1, 'la sección tiene un solo encabezado de nivel 2: la herramienta lo usa para no anexarla dos veces');
+    [, $tunel] = explode("\n### Enrutar `/api/v1/*` al backend por el túnel\n", $seccion);
+    foreach ([
+        'no despliega ni configura', 'cloudflared/config.yml', '^/api/v1(?:/.*)?$', 'http://app:8000', 'docker-compose.tunnel.yml', 'Pages Function', 'safeRelativePath',
+        'SSRF', 'CF-Access-Client-Id', 'CF-Access-Client-Secret', 'flow.submitEndpoint', 'read:ssg', 'EnsureVpnOrTunnelAccess', 'throttle', 'ShouldQueue',
+        'Ley 21.719', 'Cache-Control: no-store', "connect-src 'self'",
+    ] as $esperado) {
+        expect(str_contains($tunel, $esperado))->toBeTrue("la guía del túnel no menciona {$esperado}");
+    }
+    // Es un patrón, no una receta con credenciales ni hostnames reales.
+    expect(preg_match('/https:\/\/|\.pages\.dev|\.cfargotunnel\.com|[A-Za-z0-9_-]{32,}/', $tunel))->toBe(0);
+
+    // El ingress que la guía cita es el que el preset astro-react versiona.
+    $ingress = (string) file_get_contents(base_path('presets/astro-react/archivos/cloudflared/config.yml'));
+    expect($ingress)->toContain('- path: ^/api/v1(?:/.*)?$')
+        ->and($ingress)->toContain('service: http://app:8000')
+        ->and($ingress)->toContain('- service: http_status:404')
+        ->and(is_file(base_path('presets/astro-react/archivos/docker-compose.tunnel.yml')))->toBeTrue();
+});
+
 it('@hefesto/astro-ui declara su licencia: sin ella el lock del frontend no pasa check-licenses', function (): void {
     $package = json_decode((string) file_get_contents(base_path('packages/hefesto-astro-ui/package.json')), true, 512, JSON_THROW_ON_ERROR);
     $lock = json_decode((string) file_get_contents(base_path('packages/hefesto-astro-ui/package-lock.json')), true, 512, JSON_THROW_ON_ERROR);
`````

Registrar el rojo (con los tres tests editados y el preset sin tocar):

```bash
bash $S/verificar.sh md-astro-ci 2 --rojo 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/ArchivosDelMotorEnAstroTest.php --exclude-group=lento'
# Esperado: 6 failed, 26 passed → verificar.sh sale 0. Fallan: la ficha (versión y textos), los dos casos de
# `scaffold add` (versión en la meta), «la conexión con Astro es la última operación…» (versión), «la comprobación
# exige que el workflow…» y «la sección dice que el workflow ya prepara el motor…». Los dos casos nuevos del workflow
# con los presets reales ya pasan: los hizo verdes la Tarea 1; quedan como candado de punta a punta.
```

**2.2 Modificar `presets/motor-declarativo/Preset.php`** con este diff exacto:

`````diff
diff --git a/presets/motor-declarativo/Preset.php b/presets/motor-declarativo/Preset.php
index 130e50f..0385a96 100644
--- a/presets/motor-declarativo/Preset.php
+++ b/presets/motor-declarativo/Preset.php
@@ -30,7 +30,8 @@ use Generador\Registro\PresetBase;
  *
  * Si el proyecto tiene `frontend-astro/` (eligió el frontend astro-react), además lo conecta:
  * tools/aplicar-motor-en-astro.php le suma la página /motor/<modulo>/, su isla React y las
- * dependencias `file:` del motor; sin frontend Astro esa operación no hace nada.
+ * dependencias `file:` del motor, y hace que .github/workflows/astro-cloudflare-pages.yml las
+ * compile antes de «npm ci»; sin frontend Astro esa operación no hace nada.
  *
  * Requiere `rust-wasm` (el validador y los vectores con los que se comprueba la paridad) y
  * `polars` (`hefesto_crud`, el runtime Python que el arnés ejecuta).
@@ -47,6 +48,8 @@ return new class extends PresetBase
         'frontend-astro/src/pages/motor/[modulo].astro',
     ];
 
+    private const string WORKFLOW_DE_ASTRO = '.github/workflows/astro-cloudflare-pages.yml';
+
     private const array PAQUETES_EN_ASTRO = [
         '@hefesto/astro-ui' => 'file:../packages/hefesto-astro-ui',
         '@hefesto/validator-wasm' => 'file:../core-rs/npm/validator-wasm',
@@ -114,7 +117,7 @@ return new class extends PresetBase
                 script: 'tools/aplicar-motor-en-astro.php',
                 argumentos: ['{destino}'],
                 comprobar: self::comprobarAstro(...),
-                descripcion: 'tools/aplicar-motor-en-astro.php: si el proyecto tiene frontend-astro/, sumarle la página /motor/<modulo>/, su isla React y las dependencias file: del motor; sin frontend Astro no hace nada',
+                descripcion: 'tools/aplicar-motor-en-astro.php: si el proyecto tiene frontend-astro/, sumarle la página /motor/<modulo>/, su isla React y las dependencias file: del motor, y hacer que .github/workflows/astro-cloudflare-pages.yml prepare el motor antes de npm ci; sin frontend Astro no hace nada',
             ),
         ];
     }
@@ -140,6 +143,11 @@ return new class extends PresetBase
                 return "frontend-astro/package-lock.json no trae {$nombre}: «npm ci» va a fallar.";
             }
         }
+        // Un proyecto puede no tener el workflow (lo borró): ahí no hay CI que preparar.
+        $workflow = $p->ruta(self::WORKFLOW_DE_ASTRO);
+        if (is_file($workflow) && ! str_contains((string) file_get_contents($workflow), 'npm run motor:preparar')) {
+            return self::WORKFLOW_DE_ASTRO.' no corre «npm run motor:preparar» antes de «npm ci»: el CI del proyecto va a fallar por no encontrar el dist/ de los paquetes del motor.';
+        }
 
         return null;
     }
`````

**2.3 Modificar `presets/motor-declarativo/preset.json`** con este diff exacto (la versión, y la frase de
`motor:preparar` de la descripción, que ahora termina contando qué queda haciendo el workflow):

`````diff
diff --git a/presets/motor-declarativo/preset.json b/presets/motor-declarativo/preset.json
index 1db761f..9fda196 100644
--- a/presets/motor-declarativo/preset.json
+++ b/presets/motor-declarativo/preset.json
@@ -1,9 +1,9 @@
 {
     "nombre": "motor-declarativo",
     "titulo": "Motor declarativo multi-lenguaje",
-    "descripcion": "Lleva al proyecto el motor declarativo completo, para sistemas que describen sus pantallas una sola vez y las sirven desde varios runtimes. Copia a schemas/ el contrato TypeSpec con su compilador (tools/compilar-esquemas-ui.mjs) y los tres módulos de ejemplo, que son además los fixtures de conformidad; el arnés de paridad (tools/motor-declarativo); los tres paquetes packages/hefesto-php, packages/hefesto-astro-ui y packages/hefesto-mobile-ui, sin vendor/, node_modules/ ni dist/; y los workflows esquemas-ui.yml y motor-declarativo.yml. Agrega hefesto/php al composer.json del proyecto como repositorio path y sincroniza composer.lock: exige composer en el PATH, con red y credenciales de los repositorios privados, al generar o al hacer add. Ajusta .dockerignore y Dockerfile del proyecto para que la imagen encuentre el paquete. Si el proyecto tiene el frontend astro-react, conecta el motor con frontend-astro/: agrega la página src/pages/motor/[modulo].astro (una ruta /motor/<modulo>/ por manifiesto, verificado en compilación), la isla React MotorModulo.tsx hidratada con client:visible, las dependencias file: @hefesto/astro-ui y @hefesto/validator-wasm con su package-lock.json y un .npmrc con install-links, los declara como código propio en third-party-licenses.json y sube performance-budget.json lo que pesa el validador Wasm (953 941 bytes); antes de npm ci hay que correr npm run motor:preparar, que exige Rust y wasm-bindgen-cli. Sin astro-react no toca nada de eso. Requiere rust-wasm (el validador y sus vectores) y polars (hefesto_crud, que usa el arnés de paridad). No instala nada: npm ci --prefix schemas y composer install en packages/hefesto-php los corre quien lo use. Sin este preset el proyecto no recibe ninguna de estas piezas.",
+    "descripcion": "Lleva al proyecto el motor declarativo completo, para sistemas que describen sus pantallas una sola vez y las sirven desde varios runtimes. Copia a schemas/ el contrato TypeSpec con su compilador (tools/compilar-esquemas-ui.mjs) y los tres módulos de ejemplo, que son además los fixtures de conformidad; el arnés de paridad (tools/motor-declarativo); los tres paquetes packages/hefesto-php, packages/hefesto-astro-ui y packages/hefesto-mobile-ui, sin vendor/, node_modules/ ni dist/; y los workflows esquemas-ui.yml y motor-declarativo.yml. Agrega hefesto/php al composer.json del proyecto como repositorio path y sincroniza composer.lock: exige composer en el PATH, con red y credenciales de los repositorios privados, al generar o al hacer add. Ajusta .dockerignore y Dockerfile del proyecto para que la imagen encuentre el paquete. Si el proyecto tiene el frontend astro-react, conecta el motor con frontend-astro/: agrega la página src/pages/motor/[modulo].astro (una ruta /motor/<modulo>/ por manifiesto, verificado en compilación), la isla React MotorModulo.tsx hidratada con client:visible, las dependencias file: @hefesto/astro-ui y @hefesto/validator-wasm con su package-lock.json y un .npmrc con install-links, los declara como código propio en third-party-licenses.json y sube performance-budget.json lo que pesa el validador Wasm (953 941 bytes); antes de npm ci hay que correr npm run motor:preparar, que exige Rust y wasm-bindgen-cli, y el workflow .github/workflows/astro-cloudflare-pages.yml del proyecto queda haciéndolo: se le insertan, antes de npm ci, los pasos de toolchain de core-wasm.yml (rustup fijado por core-rs/rust-toolchain.toml y cargo install --locked --version 0.2.130 wasm-bindgen-cli) y npm run motor:preparar, sube su límite a 30 minutos y se dispara también con schemas/modulos, packages/hefesto-astro-ui y core-rs. Sin astro-react no toca nada de eso. Requiere rust-wasm (el validador y sus vectores) y polars (hefesto_crud, que usa el arnés de paridad). No instala nada: npm ci --prefix schemas y composer install en packages/hefesto-php los corre quien lo use. Sin este preset el proyecto no recibe ninguna de estas piezas.",
     "tipo": "opcional",
-    "version": "1.1.0",
+    "version": "1.2.0",
     "requiere": ["rust-wasm", "polars"],
     "incompatibleCon": [],
     "idempotente": false
`````

**2.4 Reemplazar `presets/motor-declarativo/CLAUDE-motor-astro.md`** por este contenido exacto (empieza con una línea
en blanco, como hoy; sólo cambian las viñetas **CI** y **Envío desde el sitio público**, y se agrega la subsección
final):

`````markdown

## Motor declarativo en el frontend Astro

Este proyecto tiene `--frontend=astro-react` y el opcional `motor-declarativo`: el sitio renderiza formularios, tablas y flujos desde `schemas/modulos/*.ui.schema.json` sin escribir un componente por pantalla.

- **Ruta**: `frontend-astro/src/pages/motor/[modulo].astro` genera `/motor/<modulo>/` por cada manifiesto (`remate_cierre.ui.schema.json` → `/motor/remate_cierre/`). `src/lib/motor-manifiestos.ts` los lee en compilación y `loadManifest` verifica el candado `schema_sha256`: un manifiesto editado a mano detiene `astro build`. Un recurso de Filament con slug `motor` chocaría con esta ruta: no lo uses.
- **Isla**: `src/components/react/MotorModulo.tsx`, hidratada con `client:visible`. Manifiesto con `flow` → `<HefestoFlow />`, que envía sólo a `flow.submitEndpoint`. Sin `flow` → `<HefestoTable />` (pásale `filas`), o `<HefestoForm />` si le das `endpoint`. Toda ruta de envío pasa por `safeRelativePath`: relativa al propio origen o no se envía.
- **Dependencias**: `@hefesto/astro-ui` (`file:../packages/hefesto-astro-ui`) y `@hefesto/validator-wasm` (`file:../core-rs/npm/validator-wasm`), copiadas por `install-links=true` (`frontend-astro/.npmrc`). Ninguna versiona su `dist/`: corre `npm run motor:preparar` dentro de `frontend-astro/` **antes** de `npm ci`, y de nuevo (más `npm ci`) cada vez que cambie un paquete. Exige Rust con `wasm32-unknown-unknown` y `wasm-bindgen-cli` 0.2.130.
- **CI**: `.github/workflows/astro-cloudflare-pages.yml` prepara el motor antes de `npm ci`, con el mismo método que `core-wasm.yml`: el toolchain de Rust que fija `core-rs/rust-toolchain.toml` (si el runner no trae rustup lo instala `tools/ci/instalar-rustup.sh`, verificado por sha256), `cargo install --locked --version 0.2.130 wasm-bindgen-cli` y `npm run motor:preparar`. Esos pasos no reciben secretos y corren igual en una PR. Por eso el job tiene 30 minutos en vez de 10 y también se dispara con cambios en `schemas/modulos/**`, `packages/hefesto-astro-ui/**` y `core-rs/**`. Si el workflow ya corría `npm run motor:preparar` no se toca; si le falta el paso «Instalar dependencias de frontend-astro», `scaffold add motor-declarativo` se detiene sin escribir y dice qué agregar a mano.
- **Envío desde el sitio público**: la isla hace `fetch` a una ruta relativa, o sea al origen de Cloudflare Pages, que es estático: sin un proxy del mismo origen el envío no llega al backend. No está implementado; el patrón está abajo, en «Enrutar `/api/v1/*` al backend por el túnel».
- **CSP**: el sitio es estático y no hay nonce por petición, así que la isla no pasa `cspNonce` y los archivos del motor no usan `style=` ni `<script>`/`<style>` en línea. Si activas una CSP, `script-src` necesita `'wasm-unsafe-eval'` para el validador. El foco visible y `prefers-reduced-motion` los da `design-system.css`.
- **Presupuesto**: el validador pesa 953 941 bytes (329 737 con gzip) y sólo se descarga cuando la isla de un formulario entra en pantalla. Por eso `performance-budget.json` sube `maxSingleAssetBytes` a 1 048 576, `maxTotalBytes` a 1 765 376 y `maxDocumentBytes` a 204 800; el presupuesto de JavaScript no cambia.
- **Licencias**: los dos paquetes son código propio (`UNLICENSED`) y están en `overrides` de `third-party-licenses.json`.
- **Datos personales**: `<HefestoTable />` no muestra campos `encrypt` y `<HefestoFlow />` no guarda en `sessionStorage` campos `pii` ni `encrypt`; aun así el servidor proyecta las filas antes de enviarlas (Ley 21.719).

### Enrutar `/api/v1/*` al backend por el túnel

Este preset **no despliega ni configura nada de esto**: es el patrón a seguir antes de recibir datos reales, con las piezas que el proyecto ya trae.

1. **El túnel no cambia.** `cloudflared/config.yml` ya enruta sólo `^/api/v1(?:/.*)?$` a `http://app:8000` y responde `404` a todo lo demás; `docker-compose.tunnel.yml` levanta el sidecar `cloudflared` sin abrir puertos entrantes y deja `/admin` sólo por VPN. No agregues reglas de ingress para el formulario ni publiques otro prefijo.
2. **Proxy del mismo origen en Cloudflare Pages.** Una Pages Function (o un Worker con ruta en el mismo hostname del sitio) recibe `/api/v1/*` y lo reenvía al hostname del túnel. La isla no cambia: sigue enviando a una ruta relativa y `safeRelativePath` sigue rechazando cualquier URL absoluta.
3. **El destino no lo decide el navegador.** El hostname del túnel sale de una variable del proyecto de Pages, nunca de la petición (SSRF). El proxy agrega `CF-Access-Client-Id` y `CF-Access-Client-Secret` desde secretos de Pages: el visitante nunca los ve y no van en el JavaScript del sitio.
4. **Lista cerrada.** El proxy deja pasar sólo el método y las rutas que declaran los manifiestos (`flow.submitEndpoint`, por ejemplo `POST /api/v1/households/onboarding`) y responde `404` al resto; no reenvía cookies ni la cabecera `Authorization` del visitante, limita el tamaño del cuerpo y no sigue redirecciones.
5. **Credenciales distintas de las del compilador.** El Service Token y el Bearer `read:ssg` del build son de sólo lectura y viven en los secretos de GitHub Actions: no se reutilizan. El envío usa su propio Service Token de Access y su propia habilidad en el backend.
6. **El endpoint lo escribe el proyecto.** El scaffold sólo publica lectura (`/api/v1/schema`, `/api/v1/resources/*`). La ruta de envío se crea detrás de `EnsureVpnOrTunnelAccess`, vuelve a validar contra el manifiesto (la validación del navegador es sólo ayuda), aplica `throttle` y encola el trabajo (`ShouldQueue`).
7. **Abuso.** Con el proxy el endpoint queda, de hecho, abierto a cualquier visitante: límite de peticiones en Cloudflare y en Laravel, y una prueba anti-abuso con alternativa accesible (sin CAPTCHA sólo visual).
8. **Datos personales (Ley 21.719).** El proxy no registra ni guarda en caché el cuerpo (`Cache-Control: no-store`) y sólo reenvía los campos del manifiesto; el backend cifra los campos `encrypt`.
9. **CSP.** El envío es al mismo origen: `connect-src 'self'` alcanza; no hace falta abrir el hostname del túnel en la política.
`````

**Verificación:**

```bash
bash $S/verificar.sh md-astro-ci 2 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/ArchivosDelMotorEnAstroTest.php tests/Generador/WorkflowDeAstroConElMotorTest.php tests/Generador/AplicarMotorEnAstroTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php'
# Esperado: 59 passed, 0 failed (el caso del grupo lento corre o se salta con su motivo de entorno)
bash $S/verificar.sh md-astro-ci 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# Esperado: [OK] No errors
bash $S/verificar.sh md-astro-ci 2 'vendor/bin/pint --test presets/motor-declarativo/Preset.php tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/ArchivosDelMotorEnAstroTest.php'
# Esperado: {"result":"passed"} (o PASS)
```

**Criterios:** verde; la operación de Astro sigue siendo la última del preset; la guía del túnel no contiene URL
absolutas, hostnames ni nada con forma de credencial (el test lo comprueba) y no promete nada que el preset no haga.
Commit: `feat(motor-declarativo): el preset exige el workflow cableado y documenta CI y el envío por el túnel`
(`git commit --only --` con las seis rutas de esta tarea).

## Tarea 3: Verificación final

Sin código nuevo. Si algo falla, se corrige dentro del alcance de las tareas 1 y 2 y se repite. Cada comando se
registra DOS veces, con la etiqueta `final` y con el número de tarea `3` (la compuerta de revisión busca ambas marcas),
en serie:

```bash
for T in final 3; do
  bash $S/verificar.sh md-astro-ci $T 'vendor/bin/pest tests/Generador'
  bash $S/verificar.sh md-astro-ci $T './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
  bash $S/verificar.sh md-astro-ci $T 'red-team-fuzzer .'
  bash $S/verificar.sh md-astro-ci $T 'universal-pattern-detector --with-semgrep .'
  bash $S/verificar.sh md-astro-ci $T 'bash tools/security/check-workflow-policy.sh'
  bash $S/verificar.sh md-astro-ci $T 'test "$(git diff --stat 01b7977 -- presets/astro-react tools/aplicar-frontend-astro-react.php generador .github tools/security | wc -l)" = 0'
done
```

**Salida esperada:**

- `vendor/bin/pest tests/Generador`: 660 passed, 1 risky, 0 failed (el `risky` es
  `CiDelNucleoTest > cada excepción del conmutador nombra un job que existe`, que ya estaba). Si el entorno no tiene
  cargo/wasm-bindgen/red, el caso del grupo `lento` se salta con su motivo y el total de aprobados baja en uno.
- PHPStan: `[OK] No errors`.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO, sale 0. El código nuevo no usa `proc_open(` ni `exec(`; los tests lanzan
  procesos sólo con `Symfony\Component\Process\Process` y argumentos en arreglo, como el resto de `tests/Generador`.
- `universal-pattern-detector --with-semgrep .`: sale 0; a lo sumo el aviso BAJO que ya existía por `operaciones()`.
- `check-workflow-policy.sh`: `Política de workflows OK…`.
- El `git diff --stat` contra la base sobre lo que no se toca: 0 líneas.

**Criterios de cierre:** todo lo anterior; `git status` limpio salvo `vendor/`, `.env` y `.superpowers/` (ignorados);
dos commits locales (tareas 1 y 2) sobre `01b7977`; ningún enlace simbólico creado por este carril ni
`data-py/.venv`; en `/tmp` no queda ningún directorio `workflow-motor-astro-*`, `motor-en-astro-*` ni
`presets-motor-astro-*`. Escribir
`.superpowers/minimax/md-astro-ci/reporte.md` con los commits, la tabla de verificaciones (salida real) y si el caso
lento corrió o se saltó.

## Fuera de alcance

- Despliegue real a Cloudflare Pages, crear el proyecto de Pages, sus variables o secretos.
- Configurar el túnel, Cloudflare Access, Service Tokens, la Pages Function o el Worker del proxy, y el endpoint de
  envío en el backend: sólo queda documentado el patrón.
- `git push`, PR, merge, tags y cualquier CI remoto (GitHub o Xeon). Tampoco correr el workflow generado.
- Cambiar `presets/astro-react/` (su plantilla de workflow incluida), `tools/aplicar-frontend-astro-react.php`,
  `generador/`, los workflows del scaffold (`.github/`) o `tools/security/check-workflow-policy.sh`.
- Caché de cargo en el workflow del proyecto, imagen `hefesto-kernel-build` o cualquier método de toolchain distinto
  del de `core-wasm.yml`.
- Reemplazar la sección de `CLAUDE.md` en proyectos que ya la tengan (diagnóstico 13) y migrar proyectos ya generados.
- Ampliar el caso del grupo `lento` o ejecutar los pasos de CI de verdad dentro de un test.
- CHANGELOG, bóveda y documentación fuera de `presets/motor-declarativo/`.

PLAN_LISTO
