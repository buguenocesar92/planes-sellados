# Plan md-integracion — Fase 6: prueba integrada y pipeline Aegis del motor declarativo

Worktree: `~/ai-worktrees/hefesto-md-integracion` · rama `feature/md-integracion` desde `feature/motor-declarativo` (e6b6042,
los seis carriles fusionados y aprobados). Fuente de verdad: `docs/superpowers/specs/2026-11-26-motor-declarativo-design.md`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

- Los seis runtimes prueban los vectores **cada uno por su lado**; nada demuestra que el mismo manifiesto dé la misma
  salida en Rust/Wasm, Python y PHP en una sola corrida, ni que los tres rechacen un manifiesto adulterado.
- `./scaffold test` no tiene `--all`: `generador/Consola/ComandoTest.php:14-22` solo llama a
  `AegisControlPlane::test()` (`generador/ControlPlane/AegisControlPlane.php:52-71`), que detecta pest/npm/pytest/playwright
  en la raíz y nada del núcleo políglota (`core-rs/`, `data-py/`, `packages/*`, `core-rs/npm/*`, esquemas UI).
  `runPlans` (`AegisControlPlane.php:237-251`) corre todo con `cwd = proyecto` y no admite otro directorio.
- `packages/hefesto-astro-ui` y `packages/hefesto-mobile-ui` no tienen CI (los workflows existentes no los nombran).
- La app raíz (Filament `^5.10.1`) no depende de `hefesto/php`: el trait `Hefesto\Declarativo\Filament\HasDeclarativeSchema`
  (`packages/hefesto-php/src/Declarativo/Filament/HasDeclarativeSchema.php:22-115`) solo se prueba dentro del paquete.
  `composer.json` raíz tiene solo repositorios `vcs` (hefesto-shared/ui/candados).
- APIs reales a usar (no inventar otras):
  - PHP: `Manifest::fromFile(string)`, `Manifest::verify(string): bool`, `Validator::validate(Manifest, mixed, string $now, bool $partial): ValidationOutcome` (`->valid`, `->errors` lista de `['field'=>,'rule'=>]`), excepción `Hefesto\Declarativo\ManifestTampered`.
  - Python: `hefesto_crud.manifest.load_manifest/parse_manifest/verify_manifest`, `ManifestTampered`; `hefesto_crud.validator.validate(manifest, payload, *, now, partial) -> Outcome`.
  - Wasm: `core-rs/npm/validator-wasm/dist/hefesto_validator_wasm.js` con `initSync({module})` y `validatePayload(manifestJson, payloadJson, now, partial): string` (ver `core-rs/npm/validator-wasm/test/cargar.mjs`).
- Observado por el arquitecto: `vendor/bin/pest` del paquete PHP pasó (926 tests) con `php -d zend.assertions=1 vendor/bin/pest`; usar siempre esa forma.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es cableado de pruebas y de un comando: un arnés que invoca tres runtimes y una lista de planes de prueba más; no hay tres variantes de comportamiento intercambiable que justifiquen Strategy ni jerarquías nuevas.

## Tarea 1 — `./scaffold test --all` (núcleo políglota)

Archivos: `generador/ControlPlane/AegisControlPlane.php`, `generador/Consola/ComandoTest.php`, `tests/Generador/AegisControlPlaneTest.php` (agregar casos).

Contrato:
- `public function test(bool $all = false, ?callable $buscarBinario = null): array` — sin `$all`, idéntico a hoy.
- `public function planesDePrueba(bool $all, ?callable $buscarBinario = null): array` devuelve
  `['plans' => list<array{name: string, command: list<string>, cwd?: string}>, 'skipped' => list<array{name: string, reason: string}>]`.
  `$buscarBinario(string): ?string` por defecto es `$this->binary(...)`. `test()` usa `planesDePrueba()` y agrega `skipped` a su salida.
- `runPlans` acepta la clave opcional `cwd` (relativa al proyecto; se rechaza si contiene `..` o empieza con `/`).
- Con `$all = true` se agregan, en este orden y solo si el archivo existe (si falta el binario va a `skipped` con `reason = "falta <binario>"`):
  1. `esquemas-ui`: `tools/compilar-esquemas-ui.mjs` + `node` → `['node','tools/compilar-esquemas-ui.mjs','--check','--json']`.
  2. `cargo`: `core-rs/Cargo.toml` + `cargo` → `['cargo','test','--workspace','--locked']`, `cwd = 'core-rs'`.
  3. `node:<paquete>` por cada `core-rs/npm/<paquete>/package.json` cuyo `test/` tenga `*.test.mjs` + `node` → `['node','--test', ...archivos relativos ordenados]`, `cwd = 'core-rs/npm/<paquete>'` (la lista se expande en PHP con `glob`; nunca vía shell).
  4. `data-py`: `data-py/pyproject.toml` + `uv` → `['uv','run','--frozen','pytest']`, `cwd = 'data-py'`.
  5. `npm:<paquete>` por cada `packages/<paquete>/package.json` con script `test` + `npm` → `['npm','test']`, `cwd = 'packages/<paquete>'`.
  6. `pest:<paquete>` por cada `packages/<paquete>/vendor/bin/pest` + `php` → `['php','-d','zend.assertions=1','vendor/bin/pest']`, `cwd = 'packages/<paquete>'`.
  7. `paridad`: `tools/motor-declarativo/paridad.mjs` (Tarea 2) + `node` → `['node','tools/motor-declarativo/paridad.mjs','--json']`.
- `ComandoTest` agrega `->addOption('all', null, InputOption::VALUE_NONE, 'Incluye el núcleo políglota: esquemas UI, core-rs, Wasm, data-py, packages y paridad')`.

Tests (escribir primero, en `tests/Generador/AegisControlPlaneTest.php`):

```php
function proyectoPoliglotaTemporal(): string
{
    $dir = proyectoAegisTemporal();
    foreach (['tools', 'core-rs/npm/validator-wasm/test', 'data-py', 'packages/hefesto-astro-ui', 'packages/hefesto-php/vendor/bin', 'tools/motor-declarativo'] as $sub) {
        mkdir($dir.'/'.$sub, 0755, true);
    }
    file_put_contents($dir.'/tools/compilar-esquemas-ui.mjs', '');
    file_put_contents($dir.'/core-rs/Cargo.toml', "[workspace]\n");
    file_put_contents($dir.'/core-rs/npm/validator-wasm/package.json', '{}');
    file_put_contents($dir.'/core-rs/npm/validator-wasm/test/b.test.mjs', '');
    file_put_contents($dir.'/core-rs/npm/validator-wasm/test/a.test.mjs', '');
    file_put_contents($dir.'/core-rs/npm/validator-wasm/test/cargar.mjs', '');
    file_put_contents($dir.'/data-py/pyproject.toml', '');
    file_put_contents($dir.'/packages/hefesto-astro-ui/package.json', '{"scripts":{"test":"vitest run"}}');
    file_put_contents($dir.'/packages/hefesto-php/vendor/bin/pest', '');
    file_put_contents($dir.'/tools/motor-declarativo/paridad.mjs', '');

    return $dir;
}

it('test sin --all no agrega planes del núcleo políglota', function (): void {
    $dir = proyectoPoliglotaTemporal();
    try {
        $nombres = array_column((new AegisControlPlane($dir))->planesDePrueba(false, fn (string $b): string => '/usr/bin/'.$b)['plans'], 'name');
        expect($nombres)->not->toContain('cargo')->not->toContain('data-py')->not->toContain('paridad');
    } finally {
        (new Filesystem)->remove($dir);
    }
});

it('test --all agrega el núcleo políglota en orden, con cwd y archivos expandidos en PHP', function (): void {
    $dir = proyectoPoliglotaTemporal();
    try {
        $r = (new AegisControlPlane($dir))->planesDePrueba(true, fn (string $b): string => '/usr/bin/'.$b);
        $porNombre = array_column($r['plans'], null, 'name');
        $nucleo = array_values(array_filter(array_column($r['plans'], 'name'), static fn (string $n): bool => in_array($n, ['esquemas-ui', 'cargo', 'node:validator-wasm', 'data-py', 'npm:hefesto-astro-ui', 'pest:hefesto-php', 'paridad'], true)));
        expect($nucleo)->toBe(['esquemas-ui', 'cargo', 'node:validator-wasm', 'data-py', 'npm:hefesto-astro-ui', 'pest:hefesto-php', 'paridad'])
            ->and($porNombre['cargo']['cwd'])->toBe('core-rs')
            ->and($porNombre['cargo']['command'])->toBe(['cargo', 'test', '--workspace', '--locked'])
            ->and($porNombre['node:validator-wasm']['command'])->toBe(['node', '--test', 'test/a.test.mjs', 'test/b.test.mjs'])
            ->and($porNombre['data-py']['command'])->toBe(['uv', 'run', '--frozen', 'pytest'])
            ->and($porNombre['pest:hefesto-php']['command'])->toBe(['php', '-d', 'zend.assertions=1', 'vendor/bin/pest'])
            ->and($porNombre['paridad']['command'])->toBe(['node', 'tools/motor-declarativo/paridad.mjs', '--json'])
            ->and($r['skipped'])->toBe([]);
    } finally {
        (new Filesystem)->remove($dir);
    }
});

it('test --all deja en skipped lo que no tiene binario, sin fallar', function (): void {
    $dir = proyectoPoliglotaTemporal();
    try {
        $r = (new AegisControlPlane($dir))->planesDePrueba(true, fn (string $b): ?string => $b === 'cargo' || $b === 'uv' ? null : '/usr/bin/'.$b);
        expect(array_column($r['plans'], 'name'))->not->toContain('cargo')->not->toContain('data-py')
            ->and($r['skipped'])->toContain(['name' => 'cargo', 'reason' => 'falta cargo'])
            ->and($r['skipped'])->toContain(['name' => 'data-py', 'reason' => 'falta uv']);
    } finally {
        (new Filesystem)->remove($dir);
    }
});

it('runPlans rechaza un cwd que escapa del proyecto', function (): void {
    $dir = proyectoAegisTemporal();
    try {
        $metodo = new ReflectionMethod(AegisControlPlane::class, 'runPlans');
        expect(fn () => $metodo->invoke(new AegisControlPlane($dir), 'test', [['name' => 'x', 'command' => ['true'], 'cwd' => '../fuera']], ''))
            ->toThrow(InvalidArgumentException::class);
    } finally {
        (new Filesystem)->remove($dir);
    }
});
```

Verificación:
```
bash $S/verificar.sh md-integracion 1 --rojo 'vendor/bin/pest tests/Generador/AegisControlPlaneTest.php'
bash $S/verificar.sh md-integracion 1 'vendor/bin/pest tests/Generador/AegisControlPlaneTest.php && ./scaffold test --help | grep -q -- "--all"'
```
Salida esperada: pest sin fallos; `--all` aparece en la ayuda. Criterios: sin `--all` el comportamiento y la salida JSON previos no cambian (salvo la clave nueva `skipped`, siempre presente, `[]` cuando no aplica).

## Tarea 2 — Arnés de paridad entre runtimes (`tools/motor-declarativo/paridad.mjs`)

Archivos nuevos: `tools/motor-declarativo/paridad.mjs`, `tools/motor-declarativo/runtime-php.php`, `data-py/src/hefesto_crud/paridad.py`, `tools/motor-declarativo/test/paridad.test.mjs`.

Protocolo común de cada runtime (un proceso por runtime, entrada por **stdin**, salida por stdout):
- Entrada: `{"manifests": {"<nombre>": "<texto exacto del .ui.schema.json>"}, "cases": [{"id","manifest","payload","now","partial"}]}`.
- Salida: `{"runtime": "<rust-wasm|python|php>", "results": {"<id>": {"valid": bool, "errors": [{"field","rule"}]}}}`.
  Si un manifiesto no pasa el candado, todo caso que lo use da `{"valid": false, "errors": [{"field": "", "rule": "manifest_tampered"}]}` (mismo código que `validate_json` de Rust).
- Rust/Wasm corre dentro del propio `paridad.mjs` (import del `dist/` como `cargar.mjs`; si `dist/` no existe, error claro pidiendo `bash core-rs/npm/validator-wasm/scripts/build.sh`).
- Python: `uv run --frozen --directory data-py python -m hefesto_crud.paridad`.
- PHP: `php tools/motor-declarativo/runtime-php.php` (usa `packages/hefesto-php/vendor/autoload.php`).

`paridad.mjs`:
- Lee los tres manifiestos de `schemas/modulos/*.ui.schema.json` y `core-rs/vectores/v1/ui_validacion.json`.
- Corrida 1 (vectores): los 61 casos; exige que **los tres** runtimes den exactamente el `out` del vector **y** sean idénticos entre sí.
- Corrida 2 (candado): cada manifiesto con un byte alterado en un `label` (sin recalcular el hash) + el primer caso de su módulo; los tres deben dar `manifest_tampered`.
- `--json`: imprime `{"ok": bool, "runtimes": [...], "cases": 61, "tampered_cases": 3, "mismatches": [{"id","runtime","expected","got"}]}`; sale 0 solo si `mismatches` está vacío. Sin `--json`, resumen legible.
- Los subprocesos se lanzan con `spawn` y argumentos en arreglo (nunca shell), con timeout de 120 s cada uno.

Test (escribir primero) `tools/motor-declarativo/test/paridad.test.mjs`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { execFileSync, spawnSync } from 'node:child_process';
import { fileURLToPath } from 'node:url';

const raiz = fileURLToPath(new URL('../../../', import.meta.url));

test('los tres runtimes dan la misma salida que los 61 vectores y rechazan manifiestos adulterados', () => {
  const salida = execFileSync('node', ['tools/motor-declarativo/paridad.mjs', '--json'], { cwd: raiz, encoding: 'utf8', timeout: 600_000 });
  const r = JSON.parse(salida);
  assert.equal(r.ok, true, JSON.stringify(r.mismatches, null, 2));
  assert.deepEqual([...r.runtimes].sort(), ['php', 'python', 'rust-wasm']);
  assert.equal(r.cases, 61);
  assert.equal(r.tampered_cases, 3);
  assert.deepEqual(r.mismatches, []);
});

test('un runtime que se desvía hace fallar el arnés (inyección por variable de entorno de prueba)', () => {
  const p = spawnSync('node', ['tools/motor-declarativo/paridad.mjs', '--json'], {
    cwd: raiz, encoding: 'utf8', timeout: 600_000,
    env: { ...process.env, HEFESTO_PARIDAD_SABOTEAR: 'python:ui_validacion-0002' },
  });
  assert.equal(p.status, 1);
  const r = JSON.parse(p.stdout);
  assert.equal(r.ok, false);
  assert.ok(r.mismatches.some((m) => m.id === 'ui_validacion-0002' && m.runtime === 'python'));
});
```

`HEFESTO_PARIDAD_SABOTEAR=<runtime>:<id>` solo la interpreta `paridad.mjs` (reemplaza el resultado de ese runtime para ese caso por `{"valid": true, "errors": []}` **después** de recibirlo), para probar que la comparación muerde; documentarlo en el encabezado del archivo.

Verificación:
```
bash $S/verificar.sh md-integracion 2 --rojo 'node --test tools/motor-declarativo/test/paridad.test.mjs'
bash $S/verificar.sh md-integracion 2 'bash core-rs/npm/validator-wasm/scripts/build.sh && (cd packages/hefesto-php && composer install --no-interaction --quiet) && node --test tools/motor-declarativo/test/paridad.test.mjs'
```
Salida esperada: `# pass 2`, `# fail 0`. Criterios: ningún runtime se salta; ruff/mypy limpios sobre `hefesto_crud/paridad.py` (`cd data-py && uv run ruff check && uv run mypy`).

## Tarea 3 — Filament 5 contra los manifiestos compilados reales (dentro de `packages/hefesto-php`)

**Re-plan v2 (bloqueo válido del constructor):** el candado `tests/Generador/PaqueteDelNucleoNoViajaTest.php:24-37` prohíbe que el
`composer.json` raíz dependa de `hefesto/php` o declare repositorios `path` (`packages/` no viaja al proyecto generado ni a la imagen:
`Exclusiones::delArbolBase`, `.dockerignore:69`). **No se toca `composer.json`/`composer.lock` raíz ni ese candado.**

Archivo nuevo: `packages/hefesto-php/tests/Declarativo/Filament/ContratoCompiladoTest.php` (+ fixtures de Resource bajo
`packages/hefesto-php/tests/Declarativo/Filament/Fixtures/` si no existen equivalentes reutilizables). Los manifiestos se leen de
`dirname(__DIR__, 5).'/schemas/modulos/<slug>.ui.schema.json'` (los compilados reales del repo, **no** copias), y el test falla con
mensaje claro si el archivo no existe. Los 6 casos son los del plan v1 (carga de `remate_cierre` con sus 5 campos en orden, validación
de servidor con `declarativeValidateOrFail`, Wizard de 3 pasos para `onboarding_hogar`, casts `EncryptedSeguro`, step-up que falla
cerrado con `DenyAllStepUpMfaGate`, `ManifestTampered` ante una edición a mano), con `Schema::make(new FormularioFalso)` (componente
Livewire mínimo ya usado en los tests del paquete) porque en Filament 5.10 `getComponents()` sin Livewire lanza `TypeError`.

Verificación:
```
bash $S/verificar.sh md-integracion 3 --rojo 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest tests/Declarativo/Filament/ContratoCompiladoTest.php'
bash $S/verificar.sh md-integracion 3 'cd packages/hefesto-php && php -d zend.assertions=1 vendor/bin/pest && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && cd ../.. && git diff --exit-code e6b6042 -- composer.json'
```
Salida esperada: suite del paquete verde con los 6 casos nuevos; PHPStan sin errores; `composer.json`/`composer.lock` raíz sin cambios.

## Tarea 4 — CI de los paquetes TypeScript y de la paridad

Archivo nuevo: `.github/workflows/motor-declarativo.yml`, siguiendo el patrón de `.github/workflows/esquemas-ui.yml` y `core-wasm.yml` (acciones fijadas por SHA copiados de esos archivos, `runs-on` igual que ellos, permisos `contents: read`, se omite con `::notice::` si el paquete no existe en el checkout).
- Job `paquetes-ts` (matriz `hefesto-astro-ui`, `hefesto-mobile-ui`): `npm ci`, `npm test`, `npx tsc --noEmit`, `npm audit --audit-level=high` en `packages/<p>`.
- Job `paridad`: toolchain Rust + wasm32 + `wasm-bindgen-cli 0.2.130` (mismos pasos que `core-wasm.yml`), `uv` y PHP 8.4 (mismo método que los workflows existentes que ya los instalan; si ninguno instala PHP+uv, usar `shivammathur/setup-php` y `astral-sh/setup-uv` fijados por SHA real verificado con `gh api`), `bash core-rs/npm/validator-wasm/scripts/build.sh`, `composer install` en `packages/hefesto-php`, `node --test tools/motor-declarativo/test/paridad.test.mjs`.
- Agregar al candado existente de workflows (`tests/Generador/CiDelNucleoTest.php`) un caso que exija que `motor-declarativo.yml` contenga `paridad.test.mjs` y la matriz con ambos paquetes.

Verificación:
```
bash $S/verificar.sh md-integracion 4 'vendor/bin/pest tests/Generador/CiDelNucleoTest.php && python3 -c "import yaml,sys; yaml.safe_load(open(\".github/workflows/motor-declarativo.yml\"))"'
```

## Tarea 5 — Pipeline Aegis en verde y cierre

Correr, en este orden, y registrar con verificar.sh:
```
bash $S/verificar.sh md-integracion final './scaffold test --all --json'
bash $S/verificar.sh md-integracion final './scaffold lint --strict --json'
bash $S/verificar.sh md-integracion final './scaffold security --sbom --sast --sca --json'
bash $S/verificar.sh md-integracion final 'red-team-fuzzer .'
bash $S/verificar.sh md-integracion final 'universal-pattern-detector --with-semgrep .'
```
- `test --all` debe salir 0 con `skipped: []` en este host (cargo, uv, node, npm, php están instalados).
- `security` debe salir 0 **después de la Tarea 6**. Si `lint --strict` o `security` salen distinto de 0: corregir todo hallazgo en archivos del motor (`schemas/`, `tools/compilar-esquemas-ui.mjs`, `tools/motor-declarativo/`, `core-rs/crates/hefesto-validator*`, `core-rs/npm/validator-wasm/`, `data-py/src/hefesto_crud/`, `packages/hefesto-astro-ui/`, `packages/hefesto-mobile-ui/`, `packages/hefesto-php/src/Declarativo/`). Si el rojo restante es preexistente (también falla en `origin/develop`, comprobado con un worktree `--detach` de origin/develop en `~/ai-worktrees/` y el mismo comando) o es una herramienta ausente en el host, escribirlo en `.superpowers/minimax/md-integracion/reporte.md` con la evidencia (comando, exit, extracto) **y** en `bloqueo.md`, sin tocar código ajeno al motor.
- README: sección «Motor declarativo» en `README.md` raíz (5–15 líneas) con los comandos `schema:compile`, `schema:verify`, `test --all` y `node tools/motor-declarativo/paridad.mjs`, enlazando a la spec.

## Tarea 6 — Rojo preexistente de `security` (también rojo en origin/develop 83a43b8)

Evidencia del constructor: `./scaffold security --sast --sca --json` sale 1 en origin/develop por (a) `composer audit`: 7 avisos en
5 paquetes del `composer.lock` raíz — `symfony/routing` (CVE-2026-133746, CVE-2026-133754), `symfony/http-kernel` (CVE-2026-133743),
`symfony/mailer` (CVE-2026-133751, CVE-2026-133755), `symfony/html-sanitizer` (CVE-2026-133756), todos corregidos en **8.1.12**, y
`league/csv` (corregido en 9.29.1); (b) semgrep `php.lang.security.injection.tainted-filename` en
`app/Support/Despliegue/SecretosDeArchivo.php:41,45`.

1. Dependencias: `composer update symfony/routing symfony/http-kernel symfony/mailer symfony/html-sanitizer league/csv --with-dependencies --no-interaction`.
   Criterio: `composer audit --locked` sale 0; en `git diff composer.lock` solo cambian paquetes `symfony/*` y `league/csv` (parches, sin
   saltos de versión menor fuera de lo necesario). Si 8.1.12 no existe aún en Packagist, escribirlo en `bloqueo.md` con la salida exacta.
2. `SecretosDeArchivo`: endurecer la contención con `realpath`: tras el filtro actual, `$real = realpath($ruta)`; si `$real === false` o
   `! str_starts_with($real, rtrim(realpath($directorio) ?: $directorio, '/').'/')` → la misma `RuntimeException` de archivo ausente o
   ilegible (sin revelar contenido); leer `$real`, no `$ruta`. Tras eso, si semgrep sigue marcando (es taint de `getenv`, ya contenido),
   anotar `// nosemgrep: php.lang.security.injection.tainted-filename.tainted-filename -- ruta contenida por realpath bajo /run/secrets/`
   en las dos líneas. Tests primero en el test existente de la clase (búscalo con `git grep -l SecretosDeArchivo tests`):

```php
it('rechaza un enlace simbólico dentro del directorio que apunta fuera', function (): void {
    $dir = sys_get_temp_dir().'/secretos-'.bin2hex(random_bytes(4)).'/';
    mkdir($dir);
    $fuera = tempnam(sys_get_temp_dir(), 'fuera');
    file_put_contents($fuera, 'no-es-secreto');
    symlink($fuera, $dir.'clave');
    $_SERVER['CLAVE_FILE'] = $dir.'clave';
    try {
        expect(fn () => SecretosDeArchivo::cargar($dir))->toThrow(RuntimeException::class, 'CLAVE_FILE');
        expect($_SERVER)->not->toHaveKey('CLAVE');
    } finally {
        unset($_SERVER['CLAVE_FILE']);
        @unlink($dir.'clave'); @unlink($fuera); @rmdir($dir);
    }
});
```
   (Los casos existentes del test deben seguir verdes.)

Verificación:
```
bash $S/verificar.sh md-integracion 6 --rojo 'vendor/bin/pest --filter=SecretosDeArchivo'
bash $S/verificar.sh md-integracion 6 'composer audit --locked && vendor/bin/pest --filter=SecretosDeArchivo && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'
```

## Fuera de alcance

- Servidor `POST /api/v1/sync/batch`, app Tauri real, plugins nativos, `hefesto/laravel-mfa` real.
- Agregar dependencias o repositorios al `composer.json` raíz (la Tarea 6 solo actualiza `composer.lock`) o tocar el candado `PaqueteDelNucleoNoViajaTest`.
- Cambiar la semántica del contrato, los manifiestos dorados o los vectores.
- Integrar `@hefesto/astro-ui` al preset `astro-react` (queda para otra tarea).
- Push, PR o merge.

PLAN_LISTO
