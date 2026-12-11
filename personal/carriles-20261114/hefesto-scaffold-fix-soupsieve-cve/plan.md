# Plan sellado — Carril `fix-soupsieve-cve`: subir `soupsieve` a 4.0.0 en el preset `python-fastapi`

- **Repo:** `hefesto-scaffold` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`).
- **Worktree:** `/tmp/ai-worktrees/hefesto-scaffold-claude-fix-soupsieve-cve` · **Rama:** `bugfix/claude-soupsieve-cve` · **Base:** `origin/develop` (`0169748`).
- **Constructor:** Claude Sonnet sin interfaz. **Revisión:** `ARQUITECTO_CADENA=codex,gemini`.

## Diagnóstico

1. El job «Trivy (vulnerabilidades)» de `.github/workflows/ci.yml` falla hoy en **todos** los PR hacia `develop` (corrida 43540121123 del 2026-11-13): `Total: 1 (HIGH: 1)` en dos archivos del preset, `presets/python-fastapi/archivos/services/automation/requirements.txt` y `…/uv.lock`. La vulnerabilidad es CVE-2026-126190 en `soupsieve` 3.0.4 (denegación de servicio de tiempo polinomial en el combinador descendiente), con arreglo en la 4.0.0. No la introdujo ningún PR: la base de datos de Trivy la incorporó después de la última corrida verde.
2. `soupsieve` es dependencia transitiva de `beautifulsoup4` (`pyproject.toml:7`, `beautifulsoup4>=4.13,<5`). Está fijada en tres archivos generados: `uv.lock`, `requirements.txt:199` (`soupsieve==3.0.4`) y `requirements-dev.txt:417`.
3. `uv.lock` es la fuente de resolución y los dos `requirements*.txt` son exportaciones exactas (`README.md:32-34`); la cabecera de `requirements.txt` trae el comando que lo generó: `uv export --locked --no-dev --format requirements-txt --output-file requirements.txt`. La cabecera de `requirements-dev.txt` trae el suyo: se usa **ese mismo comando**, leído del archivo, no uno inventado.
4. El CI del preset (`…/.github/workflows/python-fastapi.yml:36-51`) instala con `--require-hashes` desde `requirements-dev.txt` y corre `pytest`, `ruff`, `mypy`, `bandit` y `pip-audit --strict`.
5. `tests/Generador/PythonFastApiPresetTest.php` afirma que existen los tres archivos y que `requirements-dev.txt` fija varias dependencias; no fija la versión de `soupsieve`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es una actualización de una dependencia transitiva en archivos generados; no hay diseño que introducir.

## Reglas para el constructor (valen para todas las tareas)

- Un commit por tarea con `git commit --only -- <rutas>`, mensaje en español con el porqué. **Sin `Co-Authored-By` ni atribución a IA.** Nunca saltarse los hooks. No se reescribe historia.
- Solo se tocan `uv.lock`, `requirements.txt` y `requirements-dev.txt` del preset `python-fastapi`, `tests/Generador/PythonFastApiPresetTest.php` y `CHANGELOG.md`. **No se editan a mano los archivos generados:** se regeneran con `uv`.
- No se cambia `pyproject.toml` salvo que `uv` no pueda resolver `soupsieve>=4.0.0` con los rangos actuales; en ese caso, `bloqueo.md` con el error literal de `uv` (no se relajan rangos por cuenta propia).
- Ninguna otra dependencia debe cambiar de versión. Si `uv lock --upgrade-package soupsieve` mueve otra, se revisa el diff y se deja constancia en el mensaje del commit de cuáles y por qué; si mueve más de `soupsieve` y sus propias dependencias, `bloqueo.md`.
- Registrar cada verificación con `bash $S/verificar.sh fix-soupsieve-cve <N|final> [--rojo] '<comando>'` (`$S` = `$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- Tests PHP: `TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh soupsieve <args>` contra el stack propio de Hefesto (`hefesto-scaffold-app-mariadb`). Prohibido fijar `TEST_AISLADO_DB` o usar cualquier otro contenedor: si el de Hefesto no corre, `bloqueo.md`. Si falta `vendor/`: `composer install --no-interaction`.
- No hacer `push`, PR ni merge. No tocar `.superpowers/` (salvo `bloqueo.md`), `~/.claude` ni `~/.config-claude`.

## Tarea 1

**Test candado: el preset no vuelve a fijar un `soupsieve` vulnerable.**

Archivo: `tests/Generador/PythonFastApiPresetTest.php`. Agregar al final este test (se escribe primero y debe salir en rojo):

```php
it('el cascarón B no fija un soupsieve vulnerable (CVE-2026-126190)', function (): void {
    $base = base_path('presets/python-fastapi/archivos/services/automation');

    foreach (['requirements.txt', 'requirements-dev.txt'] as $archivo) {
        $contenido = (string) file_get_contents($base.'/'.$archivo);
        expect(preg_match('/^soupsieve==(\d+\.\d+(?:\.\d+)?)\s/m', $contenido, $m))
            ->toBe(1, "{$archivo} ya no fija soupsieve: revisar si beautifulsoup4 cambió de dependencia");
        expect(version_compare($m[1], '4.0.0', '>='))
            ->toBeTrue("{$archivo} fija soupsieve {$m[1]}; la CVE-2026-126190 se corrige en 4.0.0");
    }

    $lock = (string) file_get_contents($base.'/uv.lock');
    expect(preg_match('/name = "soupsieve"\s+version = "(\d+\.\d+(?:\.\d+)?)"/', $lock, $m))
        ->toBe(1, 'uv.lock ya no resuelve soupsieve');
    expect(version_compare($m[1], '4.0.0', '>='))
        ->toBeTrue("uv.lock resuelve soupsieve {$m[1]}; la CVE-2026-126190 se corrige en 4.0.0");
});
```

Verificación:
- Rojo: `bash $S/verificar.sh fix-soupsieve-cve 1 --rojo 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh soupsieve tests/Generador/PythonFastApiPresetTest.php'`
- Salida esperada del rojo: al menos 1 fallo, con el mensaje «fija soupsieve 3.0.4».

Criterios de aceptación: el test falla por la versión (no por sintaxis ni porque no encuentre el patrón); los demás tests del archivo siguen pasando. Commit solo del archivo de test.

## Tarea 2

**Regenerar el bloqueo y las dos exportaciones con `soupsieve` 4.0.0 o superior.**

Archivos: `presets/python-fastapi/archivos/services/automation/uv.lock`, `requirements.txt`, `requirements-dev.txt`, y `CHANGELOG.md` (una entrada en la sección de cambios sin publicar, siguiendo el formato de las entradas vecinas).

Pasos, dentro de `presets/python-fastapi/archivos/services/automation/`:
1. `uv lock --upgrade-package soupsieve`.
2. Regenerar `requirements.txt` con el comando exacto de su cabecera, y `requirements-dev.txt` con el comando exacto de la suya.
3. `git diff --stat` y `git diff -- uv.lock | grep '^[-+]name\|^[-+]version'`: confirmar que solo cambió `soupsieve` (y, si las tiene, sus dependencias nuevas).

Verificación (verde):
- `bash $S/verificar.sh fix-soupsieve-cve 2 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh soupsieve tests/Generador/PythonFastApiPresetTest.php'` — todos los tests del archivo pasan.
- `bash $S/verificar.sh fix-soupsieve-cve 2 'cd presets/python-fastapi/archivos/services/automation && uv lock --check && uv run --locked --group dev pytest && uv run --locked --group dev ruff check . && uv run --locked --group dev mypy && uv run --locked --group dev bandit -q -r app && uv run --locked --group dev pip-audit --strict -r requirements-dev.txt'` — todo en 0. (Si el grupo de desarrollo se llama distinto en `pyproject.toml`, usar el nombre real.)
- `bash $S/verificar.sh fix-soupsieve-cve 2 'T=$(docker images --format "{{.Repository}}:{{.Tag}}" | grep -m1 -E "^(ghcr.io/)?aquasec(urity)?/trivy:") && docker run --rm -v "$PWD":/src:ro "$T" fs --scanners vuln --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 /src/presets/python-fastapi'` — `Total: 0`. (Usa la imagen de Trivy que ya está en el equipo; si no hay ninguna, se omite este paso y se deja dicho en el informe: lo comprueba el CI.)

Criterios de aceptación: el test de la Tarea 1 pasa; la suite del preset pasa con las dependencias nuevas; `pip-audit --strict` no reporta nada; el diff de `uv.lock` solo mueve `soupsieve` y sus dependencias.

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh fix-soupsieve-cve final 'TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh soupsieve tests/Generador/PythonFastApiPresetTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php'
bash $S/verificar.sh fix-soupsieve-cve final './vendor/bin/pint --test'
bash $S/verificar.sh fix-soupsieve-cve final 'red-team-fuzzer .'
bash $S/verificar.sh fix-soupsieve-cve final 'universal-pattern-detector --with-semgrep .'
```

Los cuatro tienen que salir 0. `git status --short` limpio.

## Fuera de alcance

- Actualizar cualquier otra dependencia del preset.
- Agregar `trivy image` al CI (hoy solo corre `trivy fs`).
- Las imágenes sin digest del preset (`python:3.12.9-slim`).
- `push`, PR y merge.

PLAN_LISTO
