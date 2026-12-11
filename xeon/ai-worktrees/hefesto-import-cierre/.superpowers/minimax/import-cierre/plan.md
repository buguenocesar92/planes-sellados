# Plan: cierre de `scaffold import` (step-up MFA sin bypass y tests del importador fuera de los proyectos)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import-cierre`, rama `feature/import-cierre` (desde
`feature/scaffold-import` con los carriles 1-6b integrados y aprobados).

## Diagnóstico

1. **Bypass del step-up MFA para super_admin (seguridad).** `generador/Importador/Emisor/FilamentResourceEmitter.php:40`
   emite `if ($exigeMfa && ! (Gate::has('step-up-mfa') && Gate::allows('step-up-mfa')))`. `Gate::allows` pasa por los
   callbacks `Gate::before`; Shield registra uno que devuelve `true` para super_admin. Resultado: si el proyecto define
   el gate `step-up-mfa` (y lo hará, porque sin él nadie puede hacer la transición), un super_admin pasa la
   transición marcada `requires_step_up_mfa` **sin** step-up. El comentario del bloque (líneas 26-28) cree resolverlo
   con `Gate::has`, pero eso solo cubre el caso «gate no definido».
   - Corrección: invocar directamente el callback del gate, que no pasa por `before`/`after`:
     ```php
     $verificacion = Gate::abilities()['step-up-mfa'] ?? null;
     $usuario = auth()->user();
     if ($exigeMfa && ! ($verificacion !== null && $usuario !== null && $verificacion($usuario) === true)) {
     ```
     (`Illuminate\Auth\Access\Gate::abilities()` devuelve los callbacks definidos con `define`; verificar en
     `vendor/laravel/framework/src/Illuminate/Auth/Access/Gate.php` y, si `define` con string `Clase@metodo` guarda
     algo no invocable, normalizarlo con `is_callable` y fallar cerrado.)
   - Actualizar el comentario del bloque para que explique por qué no se usa `Gate::allows`.
2. **Tests del importador que viajarían a proyectos generados.** El carril 6b excluyó `data-py/src/hefesto_data/importer`
   y `data-py/tests/importer` de la copia del preset polars, pero el carril 3 dejó sus tests en la raíz de
   `data-py/tests/`: `test_importer_api.py`, `test_importer_ir_validation.py`, `test_importer_overlay.py`,
   `test_importer_security_tagger.py`, `test_importer_synthesizer.py`, `test_cli_import_ir.py`, `test_readme_importer.py`
   y el helper `importer_resumenes.py`. En un proyecto generado (sin el código del importador) el CI con
   `--all-extras` los recogería y fallaría al importar.
   - Corrección: moverlos con `git mv` a `data-py/tests/importer/` (que ya está excluido), ajustar sus imports del helper
     y cualquier ruta relativa (p. ej. `Path(__file__).parents[N]` hacia `schemas/` o al corpus), y revisar si
     `data-py/tests/conftest.py` sigue teniendo sentido: si su único propósito era ignorar esos tests cuando falta el
     extra, moverlo también a `data-py/tests/importer/conftest.py` (fusionándolo con el que ya existe ahí, sin perder
     comportamiento).
3. **Fallos previos, fuera de alcance (se informan, no se tocan):** `tests/Feature/MigracionesPortablesTest` en MariaDB
   (`migrate:reset` deja tablas de la app), semgrep `tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:41,45`
   y 7 avisos de `composer audit` (league/csv y symfony). Ninguno lo toca esta rama.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una corrección puntual en una plantilla emitida y un
  movimiento de archivos de test.

## Tarea 1: step-up MFA sin bypass por Gate::before

Archivos: `generador/Importador/Emisor/FilamentResourceEmitter.php`, los dorados que incluyan ese bloque
(`grep -rln "step-up-mfa" tests/Generador/fixtures`), `generador/Importador/Emisor/TestModuloEmitter.php` (el test emitido
del módulo suma el caso super_admin) y su dorado, `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`, y el
módulo versionado `presets/modulos/veterinaria/` regenerado con el comando real:
`./scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --slug=veterinaria --reemplazar --json`
(si el módulo versionado se generó con otras opciones, usar las mismas que dejó el carril 6b; ver su `manifest.json`).

Test primero — agregar a `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php` (usar los helpers que ya tiene
el archivo, `uiCargarVeterinaria()` y `uiUsuario()`, y el registro de Paciente que usen sus tests de transición; si el
nombre de un helper difiere, adaptar SOLO la preparación):

```php
it('super_admin con Gate::before no salta el step-up MFA de una transición que lo exige', function () {
    uiCargarVeterinaria();
    Gate::before(fn () => true);                       // lo que hace Shield con super_admin
    Gate::define('step-up-mfa', fn (): bool => false); // el step-up NO se completó

    $this->actingAs(uiUsuario(superAdmin: true));
    $motivo = PacienteResource::ejecutarTransicion(uiPacienteEn('hospitalizado'), 'hospitalizado', 'alta', true);

    expect($motivo)->toBe('Esta transición exige verificación reforzada (step-up MFA) y no se completó.');
});

it('con el step-up completado la transición pasa la verificación reforzada', function () {
    uiCargarVeterinaria();
    Gate::define('step-up-mfa', fn (): bool => true);

    $this->actingAs(uiUsuario(superAdmin: true));
    $motivo = PacienteResource::ejecutarTransicion(uiPacienteEn('hospitalizado'), 'hospitalizado', 'alta', true);

    expect($motivo)->not->toBe('Esta transición exige verificación reforzada (step-up MFA) y no se completó.');
});
```

`uiPacienteEn(string $estado)` es un helper nuevo en ese archivo si no existe uno equivalente: devuelve un `Paciente`
(modelo real emitido) sin persistir, con el campo de estado en `$estado`, sin tocar base de datos. Si `ejecutarTransicion`
llega a `save()` en el segundo test, basta con que el motivo no sea el del MFA: no se exige que la transición se guarde.

Además, en el test emitido por `TestModuloEmitter` (el del módulo instalado), agregar el mismo caso super_admin con
`Gate::before(fn () => true)` y `step-up-mfa` en `false` ⇒ transición denegada.

Verificación (cada una con `verificar.sh`, número 1):
1. `--rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/CargaRealRecursoTest.php'` antes del arreglo.
2. Después: `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → salida 0.
3. `php bin/scaffold module verify veterinaria --json` → `"ok": true`.
4. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
5. `./vendor/bin/pint --test generador tests/Generador/Importador presets/modulos` → passed.

## Tarea 2: tests del importador dentro de `data-py/tests/importer/`

Archivos: los ocho de la sección 2 del diagnóstico (con `git mv`), `data-py/tests/conftest.py` según corresponda, y
`tests/Generador/ImportadorNoViajaAProyectosTest.php` (del carril 6b) con un caso nuevo.

Test primero — agregar a `tests/Generador/ImportadorNoViajaAProyectosTest.php`:

```php
it('ningún test del importador vive fuera de data-py/tests/importer', function () {
    $fuera = [];
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('data-py/tests'), FilesystemIterator::SKIP_DOTS));
    foreach ($iterador as $archivo) {
        $ruta = str_replace(base_path('data-py/tests').'/', '', $archivo->getPathname());
        if (str_starts_with($ruta, 'importer/') || ! str_ends_with($ruta, '.py')) {
            continue;
        }
        if (str_contains((string) file_get_contents($archivo->getPathname()), 'hefesto_data.importer')) {
            $fuera[] = $ruta;
        }
    }

    expect($fuera)->toBe([]);
});
```

Verificación (número 2):
1. `--rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/ImportadorNoViajaAProyectosTest.php'` antes de mover.
2. Después, el mismo → salida 0.
3. Desde `data-py/` con `UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/import-cierre`:
   `uv sync --locked --all-extras`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy`,
   `uv run bandit -q -r src`, `uv run pytest` → todo salida 0 y el mismo número de tests que antes de mover (anotarlo).
4. `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` → salida 0.

## Tarea 3: escáneres

- `verificar.sh import-cierre 3 'red-team-fuzzer .'` y `verificar.sh import-cierre 3 'universal-pattern-detector --with-semgrep .'`, y los mismos con `final`.

## Reglas para el constructor

- Registrar cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-cierre <N|final> [--rojo] '<comando>'`, siempre con su número.
- Commit por tarea con `git commit --only -- <rutas>` (los movimientos con `git mv`), mensaje en español, sin atribución a IA.
- Nunca push, merge, stash ni cambio de rama. Nunca `data-py/.venv`.
- Antes de terminar, volver a correr todas las verificaciones sobre el último commit.

## Fuera de alcance

- Los tres fallos previos de la sección 3 del diagnóstico.
- Cualquier otro cambio en emisores, parsers o comandos.

PLAN_LISTO
