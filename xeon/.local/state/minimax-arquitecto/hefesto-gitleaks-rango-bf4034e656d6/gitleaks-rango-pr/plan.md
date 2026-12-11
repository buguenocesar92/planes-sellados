# Plan: limitar gitleaks a HEAD y retirar el artefacto de planificación

## Diagnóstico

- La corrección funcional del rango ya está implementada: el job `secretos` conserva `fetch-depth: 0`, mantiene el escaneo del árbol de trabajo y ejecuta el historial con `--log-opts=HEAD` en `.github/workflows/ci.yml:447-477`.
- El contrato está cubierto por tres casos Pest: exige `HEAD`, prohíbe `--all`, conserva el historial completo y mantiene `gitleaks dir` en `tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php:31-58`. Sigue el patrón existente de parsear el workflow con `Symfony\Component\Yaml\Yaml` de `tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php:18-26`.
- Las tres excepciones exactas del fixture están documentadas en `.gitleaksignore:1-13` y fijadas como lista cerrada por `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php:9-23`.
- Las tareas funcionales ya están comprometidas: `586b847b` contiene el workflow y su test; `61c15ede` contiene `.gitleaksignore` y su test. Los cinco tests relacionados ejecutan 25 aserciones con código de salida `0`; `actionlint`, Pint y ambos modos de gitleaks también terminan con código `0`.
- El único defecto restante es el señalado en ambas revisiones: `.superpowers/minimax/gitleaks-rango-pr/plan.md:1-189` continúa agregado al diff de la rama, aunque no es un entregable. `revision-1.md:1` lo marcó por primera vez y `revision-2.md:1` lo marca como `[REPETIDO]`.
- Ese archivo no existe en `origin/develop`; fue introducido por cuatro commits de planificación (`ee95a781`, `e58e39f3`, `61857d09` y `3192f018`). Por ello, revertir solamente `3192f018` no resuelve el defecto: hay que eliminar del índice y del árbol el archivo completo mediante su ruta exacta.
- El diff autorizado mide aproximadamente 6.2 KB y contiene cuatro rutas. El diff actual contiene una quinta ruta no autorizada:

```text
.github/workflows/ci.yml
.gitleaksignore
.superpowers/minimax/gitleaks-rango-pr/plan.md
tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
```

- Versiones comprobadas en el repositorio: Laravel `13.42.0`, Pest `4.7.8`, Symfony YAML `8.1.11`, gitleaks `8.30.1` y actionlint `1.7.7`.

## Patrones de diseño (Refactoring Guru)

**No** — son una configuración de CI, dos tests de contrato y la eliminación de un artefacto fuera de alcance; introducir una abstracción o patrón de objetos sería sobrediseño.

## Tarea 1: Conservar el escaneo de historial limitado a HEAD

**Estado:** cumplida en `586b847b`. No volver a crear, reformatear ni modificar sus archivos.

**Archivos exactos:**

- Conservar sin cambios: `.github/workflows/ci.yml`.
- Conservar sin cambios: `tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php`.
- No crear archivos adicionales.

**Contrato que debe permanecer:**

```yaml
- name: Buscar credenciales en el árbol de trabajo
  run: gitleaks dir . --no-banner --redact --config .gitleaks.toml

- name: Buscar credenciales en el historial
  run: gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD
```

El checkout del job `secretos` debe continuar usando:

```yaml
with:
  fetch-depth: 0
```

La expresión regular que fija el contrato es exactamente:

```regex
/--log-opts[= ]["\']?HEAD["\']?(\s|$)/
```

### Test completo existente

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * Sin --log-opts, `gitleaks git` recorre `git log --all`: con fetch-depth 0 eso incluye ramas remotas ajenas y un
 * hallazgo en cualquiera de ellas rompe «Secretos (gitleaks)» en todos los PR. HEAD (el merge ref en un PR, la punta
 * de develop/main en un push) es el rango que hay que proteger.
 */
function pasosDelJobSecretos(): array
{
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    expect($workflow['jobs'] ?? [])->toHaveKey('secretos', message: 'ci.yml no tiene el job «secretos» (gitleaks)');

    return array_values($workflow['jobs']['secretos']['steps'] ?? []);
}

function pasoQueCorre(string $fragmento): ?array
{
    foreach (pasosDelJobSecretos() as $paso) {
        if (str_contains((string) ($paso['run'] ?? ''), $fragmento)) {
            return $paso;
        }
    }

    return null;
}

it('el escaneo de historial de gitleaks se limita a lo alcanzable desde HEAD', function () {
    $paso = pasoQueCorre('gitleaks git');
    expect($paso)->not->toBeNull('el job «secretos» ya no corre «gitleaks git»');

    $run = (string) $paso['run'];
    expect(preg_match('/--log-opts[= ]["\']?HEAD["\']?(\s|$)/', $run))->toBe(1, 'falta --log-opts=HEAD: sin él gitleaks escanea todas las ramas remotas')
        ->and($run)->not->toContain('--all')
        ->and($run)->toContain('--redact')
        ->and($run)->toContain('--config .gitleaks.toml');
});

it('el checkout del job «secretos» sigue trayendo el historial completo', function () {
    $checkout = null;
    foreach (pasosDelJobSecretos() as $paso) {
        if (str_starts_with((string) ($paso['uses'] ?? ''), 'actions/checkout@')) {
            $checkout = $paso;
        }
    }

    expect($checkout)->not->toBeNull('el job «secretos» no hace checkout')
        ->and($checkout['with']['fetch-depth'] ?? null)->toBe(0, 'sin fetch-depth 0 un push a develop/main dejaría de escanear la historia completa de HEAD');
});

it('el escaneo del árbol de trabajo no cambia', function () {
    $paso = pasoQueCorre('gitleaks dir .');
    expect($paso)->not->toBeNull('se perdió el paso «gitleaks dir .»')
        ->and((string) $paso['run'])->toContain('--config .gitleaks.toml');
});
```

### Verificación exacta

No intentar reconstruir una fase roja: el cambio ya está comprometido. Ejecutar solamente:

```bash
./vendor/bin/pest tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
actionlint -ignore 'SC2016' .github/workflows/ci.yml
gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD
./vendor/bin/pint --test tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
```

**Salida esperada:**

- Pest: código `0`, tres tests sin `FAIL` ni `ERROR`.
- actionlint: código `0` y salida estándar vacía.
- gitleaks: código `0` y `no leaks found`.
- Pint: código `0` y resultado `passed`.

### Criterios de aceptación

- `gitleaks git` contiene exactamente un rango `--log-opts=HEAD`.
- El comando no contiene `--all`.
- `--redact` y `--config .gitleaks.toml` permanecen.
- `fetch-depth: 0` permanece.
- `gitleaks dir .` permanece.
- No aparece ningún diff nuevo en los dos archivos de esta tarea.

## Tarea 2: Conservar la lista cerrada del fixture de obsidian-sync

**Estado:** cumplida en `61c15ede`. No volver a crear, reformatear ni modificar sus archivos.

**Archivos exactos:**

- Conservar sin cambios: `.gitleaksignore`.
- Conservar sin cambios: `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`.
- No modificar `.gitleaks.toml`.

**Contrato que debe permanecer:**

Después de los comentarios justificativos, `.gitleaksignore` debe contener exactamente estas tres huellas, en este orden, sin cuarta entrada:

```text
b468743705fcd81885405c7f167068d78ccb37d2:.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt:generic-api-key:289
73eee3eb1c9511afd94477157d1b4b1c23324ac3:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:289
6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282
```

### Test completo existente

```php
<?php

declare(strict_types=1);

/**
 * .gitleaksignore silencia SOLO el fixture falso del test de redacción de obsidian-sync (1-dic). Cualquier huella
 * nueva tiene que entrar con su justificación, no a escondidas: este test fija la lista exacta.
 */
it('el .gitleaksignore solo contiene las tres huellas del fixture de obsidian-sync, con su justificación', function () {
    $ruta = base_path('.gitleaksignore');
    expect(is_file($ruta))->toBeTrue('falta .gitleaksignore');

    $lineas = array_map('trim', file($ruta, FILE_IGNORE_NEW_LINES));
    $comentarios = array_values(array_filter($lineas, fn (string $l) => str_starts_with($l, '#')));
    $huellas = array_values(array_filter($lineas, fn (string $l) => $l !== '' && ! str_starts_with($l, '#')));

    expect(implode("\n", $comentarios))->toContain('obsidian-sync')->toContain('fixture');
    expect($huellas)->toBe([
        'b468743705fcd81885405c7f167068d78ccb37d2:.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt:generic-api-key:289',
        '73eee3eb1c9511afd94477157d1b4b1c23324ac3:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:289',
        '6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282',
    ]);
});
```

### Verificación exacta

No intentar reconstruir una fase roja: el cambio ya está comprometido. Ejecutar:

```bash
./vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
gitleaks git . --no-banner --redact --config .gitleaks.toml
./vendor/bin/pint --test tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
```

**Salida esperada:**

- Pest: código `0`, un test sin `FAIL` ni `ERROR`.
- gitleaks: código `0` y `no leaks found` después de escanear todas las refs disponibles.
- Pint: código `0` y resultado `passed`.

### Criterios de aceptación

- `.gitleaksignore` contiene únicamente las tres huellas previstas, además de comentarios y líneas vacías.
- Los comentarios contienen `obsidian-sync` y `fixture`.
- Un escaneo sin `--log-opts` termina sin hallazgos.
- `.gitleaks.toml` no cambia.
- No aparece ningún diff nuevo en los dos archivos de esta tarea.

## Tarea 3: Eliminar del diff el plan versionado fuera de alcance

**Estado:** pendiente y `[REPETIDO]`. Esta es la única tarea que debe producir un commit nuevo.

**Archivo exacto a eliminar:**

- Eliminar solamente: `.superpowers/minimax/gitleaks-rango-pr/plan.md`.

**Archivos que no deben tocarse:**

- No modificar ninguno de los cuatro archivos de las tareas 1 y 2.
- No tocar el plan externo usado como entrada por el coordinador:
  `/home/cesar/.local/state/minimax-arquitecto/hefesto-gitleaks-rango-bf4034e656d6/gitleaks-rango-pr/plan.md`.
- No borrar `.superpowers/minimax/gitleaks-rango-pr/` recursivamente.
- No usar comodines.
- No usar `git revert 3192f018`: ese commit no es el único que introdujo el archivo.
- No hacer `rebase`, `reset`, `amend`, `squash` ni reescribir los commits cumplidos.

### Test de aceptación completo

Este contrato ejecutable sustituye un nuevo archivo de test: agregar otro test versionado ampliaría el diff que precisamente debe quedar limitado a cuatro rutas.

Ejecutar este bloque desde la raíz del repositorio:

```bash
actual="$(git diff --name-only origin/develop...HEAD)"
expected="$(printf '%s\n' \
    '.github/workflows/ci.yml' \
    '.gitleaksignore' \
    'tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php' \
    'tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php')"

if [ "$actual" != "$expected" ]; then
    printf '%s\n' 'ERROR: el diff no contiene exactamente los cuatro archivos autorizados.' >&2
    printf '%s\n' 'Diff actual:' >&2
    printf '%s\n' "$actual" >&2
    exit 1
fi

printf '%s\n' 'OK: diff limitado a los cuatro archivos autorizados.'
```

### Pasos TDD mecánicos

1. Ejecutar el bloque anterior antes de cambiar nada.

   **Salida esperada en rojo:** código `1`; la lista actual contiene la línea adicional:

   ```text
   .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

2. Confirmar que no hay cambios locales previos:

   ```bash
   test -z "$(git status --porcelain)"
   ```

   **Salida esperada:** ninguna; código `0`. Si no da `0`, detenerse y no mezclar cambios ajenos.

3. Desde `/home/cesar/ai-worktrees/hefesto-gitleaks-rango`, eliminar únicamente la ruta versionada exacta:

   ```bash
   git rm -- .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

   **Salida esperada:**

   ```text
   rm '.superpowers/minimax/gitleaks-rango-pr/plan.md'
   ```

4. Comprobar la eliminación preparada:

   ```bash
   git diff --cached --name-status -- .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

   **Salida esperada exacta:**

   ```text
   D	.superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

5. Antes del commit, verificar que ninguna ruta funcional quedó modificada en el árbol o índice por esta tarea:

   ```bash
   git diff --name-only
   git diff --cached --name-only
   ```

   **Salida esperada:**

   - El primer comando no imprime nada.
   - El segundo imprime únicamente `.superpowers/minimax/gitleaks-rango-pr/plan.md`.

6. Crear un commit que contenga solamente esa eliminación:

   ```bash
   git commit --only -m "chore: retira del cambio el plan interno de gitleaks" -- .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

   **Salida esperada:** código `0` y resumen con `1 file changed, 129 deletions(-)` y `delete mode 100644` (el plan versionado tenía 129 líneas en 8f8c925f; corrección del arquitecto a pedido de revision-4).

7. Volver a ejecutar el bloque completo del test de aceptación.

   **Salida esperada exacta en verde:**

   ```text
   OK: diff limitado a los cuatro archivos autorizados.
   ```

8. Confirmar que el archivo ya no existe ni en el filesystem ni en `HEAD`:

   ```bash
   test ! -e .superpowers/minimax/gitleaks-rango-pr/plan.md
   test -z "$(git ls-tree -r --name-only HEAD -- .superpowers/minimax/gitleaks-rango-pr/plan.md)"
   ```

   **Salida esperada:** ninguna; ambos comandos con código `0`.

9. Ejecutar la regresión final sin modificar archivos:

   ```bash
   ./vendor/bin/pest \
     tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php \
     tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php \
     tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php

   actionlint -ignore 'SC2016' .github/workflows/ci.yml

   gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD

   gitleaks git . --no-banner --redact --config .gitleaks.toml

   ./vendor/bin/pint --test \
     tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php \
     tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php

   git status --porcelain
   ```

   **Salida esperada:**

   - Pest: código `0`, cinco tests y 25 aserciones, sin `FAIL` ni `ERROR`.
   - actionlint: código `0`, sin salida.
   - Ambos escaneos: código `0` y `no leaks found`.
   - Pint: código `0` y resultado `passed`.
   - `git status --porcelain`: salida vacía.

10. Comprobar el tamaño final:

```bash
git diff origin/develop...HEAD -- \
  .github/workflows/ci.yml \
  .gitleaksignore \
  tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php \
  tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php | wc -c
```

**Salida esperada con el contenido actual:** `6203`, por debajo del límite de 20 KB.

### Criterios de aceptación

- `.superpowers/minimax/gitleaks-rango-pr/plan.md` no existe en el filesystem ni en el árbol de `HEAD`.
- El plan externo bajo `/home/cesar/.local/state/minimax-arquitecto/` permanece intacto.
- `git diff --name-only origin/develop...HEAD` devuelve exactamente las cuatro rutas autorizadas.
- El commit de corrección contiene únicamente la eliminación del plan versionado.
- Las tareas 1 y 2 conservan sus pruebas verdes.
- El árbol de trabajo queda limpio.
- No se reescribe la historia de la rama.

## Fuera de alcance

- Modificar el contenido funcional ya aprobado de `.github/workflows/ci.yml`, `.gitleaksignore` o sus dos tests.
- Modificar `.gitleaks.toml`.
- Corregir el SC2016 preexistente de otro job.
- Cambiar `fetch-depth`, `runs-on`, `RUNNER_CI`, otros jobs o workflows.
- Modificar `.githooks/pre-commit`.
- Borrar o reescribir ramas `feature/obsidian-*`.
- Rotar credenciales: las excepciones registradas son huellas del fixture, no valores que deban recuperarse o inspeccionarse.
- Leer archivos de entorno, llaves, certificados, credenciales o archivos cifrados.
- Tocar plantillas del generador para otras aplicaciones.
- Crear documentación, tests o archivos adicionales.
- Revertir, reordenar, compactar o reescribir los commits ya cumplidos.

PLAN_LISTO
# Plan: limitar gitleaks a HEAD y retirar el artefacto de planificación

## Diagnóstico

- La corrección funcional del rango ya está implementada: el job `secretos` conserva `fetch-depth: 0`, mantiene el escaneo del árbol de trabajo y ejecuta el historial con `--log-opts=HEAD` en `.github/workflows/ci.yml:447-477`.
- El contrato está cubierto por tres casos Pest: exige `HEAD`, prohíbe `--all`, conserva el historial completo y mantiene `gitleaks dir` en `tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php:31-58`. Sigue el patrón existente de parsear el workflow con `Symfony\Component\Yaml\Yaml` de `tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php:18-26`.
- Las tres excepciones exactas del fixture están documentadas en `.gitleaksignore:1-13` y fijadas como lista cerrada por `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php:9-23`.
- Las tareas funcionales ya están comprometidas: `586b847b` contiene el workflow y su test; `61c15ede` contiene `.gitleaksignore` y su test. Los cinco tests relacionados ejecutan 25 aserciones con código de salida `0`; `actionlint`, Pint y ambos modos de gitleaks también terminan con código `0`.
- El único defecto restante es el señalado en ambas revisiones: `.superpowers/minimax/gitleaks-rango-pr/plan.md:1-189` continúa agregado al diff de la rama, aunque no es un entregable. `revision-1.md:1` lo marcó por primera vez y `revision-2.md:1` lo marca como `[REPETIDO]`.
- Ese archivo no existe en `origin/develop`; fue introducido por cuatro commits de planificación (`ee95a781`, `e58e39f3`, `61857d09` y `3192f018`). Por ello, revertir solamente `3192f018` no resuelve el defecto: hay que eliminar del índice y del árbol el archivo completo mediante su ruta exacta.
- El diff autorizado mide aproximadamente 6.2 KB y contiene cuatro rutas. El diff actual contiene una quinta ruta no autorizada:

```text
.github/workflows/ci.yml
.gitleaksignore
.superpowers/minimax/gitleaks-rango-pr/plan.md
tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
```

- Versiones comprobadas en el repositorio: Laravel `13.42.0`, Pest `4.7.8`, Symfony YAML `8.1.11`, gitleaks `8.30.1` y actionlint `1.7.7`.

## Patrones de diseño (Refactoring Guru)

**No** — son una configuración de CI, dos tests de contrato y la eliminación de un artefacto fuera de alcance; introducir una abstracción o patrón de objetos sería sobrediseño.

## Tarea 1: Conservar el escaneo de historial limitado a HEAD

**Estado:** cumplida en `586b847b`. No volver a crear, reformatear ni modificar sus archivos.

**Archivos exactos:**

- Conservar sin cambios: `.github/workflows/ci.yml`.
- Conservar sin cambios: `tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php`.
- No crear archivos adicionales.

**Contrato que debe permanecer:**

```yaml
- name: Buscar credenciales en el árbol de trabajo
  run: gitleaks dir . --no-banner --redact --config .gitleaks.toml

- name: Buscar credenciales en el historial
  run: gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD
```

El checkout del job `secretos` debe continuar usando:

```yaml
with:
  fetch-depth: 0
```

La expresión regular que fija el contrato es exactamente:

```regex
/--log-opts[= ]["\']?HEAD["\']?(\s|$)/
```

### Test completo existente

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * Sin --log-opts, `gitleaks git` recorre `git log --all`: con fetch-depth 0 eso incluye ramas remotas ajenas y un
 * hallazgo en cualquiera de ellas rompe «Secretos (gitleaks)» en todos los PR. HEAD (el merge ref en un PR, la punta
 * de develop/main en un push) es el rango que hay que proteger.
 */
function pasosDelJobSecretos(): array
{
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    expect($workflow['jobs'] ?? [])->toHaveKey('secretos', message: 'ci.yml no tiene el job «secretos» (gitleaks)');

    return array_values($workflow['jobs']['secretos']['steps'] ?? []);
}

function pasoQueCorre(string $fragmento): ?array
{
    foreach (pasosDelJobSecretos() as $paso) {
        if (str_contains((string) ($paso['run'] ?? ''), $fragmento)) {
            return $paso;
        }
    }

    return null;
}

it('el escaneo de historial de gitleaks se limita a lo alcanzable desde HEAD', function () {
    $paso = pasoQueCorre('gitleaks git');
    expect($paso)->not->toBeNull('el job «secretos» ya no corre «gitleaks git»');

    $run = (string) $paso['run'];
    expect(preg_match('/--log-opts[= ]["\']?HEAD["\']?(\s|$)/', $run))->toBe(1, 'falta --log-opts=HEAD: sin él gitleaks escanea todas las ramas remotas')
        ->and($run)->not->toContain('--all')
        ->and($run)->toContain('--redact')
        ->and($run)->toContain('--config .gitleaks.toml');
});

it('el checkout del job «secretos» sigue trayendo el historial completo', function () {
    $checkout = null;
    foreach (pasosDelJobSecretos() as $paso) {
        if (str_starts_with((string) ($paso['uses'] ?? ''), 'actions/checkout@')) {
            $checkout = $paso;
        }
    }

    expect($checkout)->not->toBeNull('el job «secretos» no hace checkout')
        ->and($checkout['with']['fetch-depth'] ?? null)->toBe(0, 'sin fetch-depth 0 un push a develop/main dejaría de escanear la historia completa de HEAD');
});

it('el escaneo del árbol de trabajo no cambia', function () {
    $paso = pasoQueCorre('gitleaks dir .');
    expect($paso)->not->toBeNull('se perdió el paso «gitleaks dir .»')
        ->and((string) $paso['run'])->toContain('--config .gitleaks.toml');
});
```

### Verificación exacta

No intentar reconstruir una fase roja: el cambio ya está comprometido. Ejecutar solamente:

```bash
./vendor/bin/pest tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
actionlint -ignore 'SC2016' .github/workflows/ci.yml
gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD
./vendor/bin/pint --test tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php
```

**Salida esperada:**

- Pest: código `0`, tres tests sin `FAIL` ni `ERROR`.
- actionlint: código `0` y salida estándar vacía.
- gitleaks: código `0` y `no leaks found`.
- Pint: código `0` y resultado `passed`.

### Criterios de aceptación

- `gitleaks git` contiene exactamente un rango `--log-opts=HEAD`.
- El comando no contiene `--all`.
- `--redact` y `--config .gitleaks.toml` permanecen.
- `fetch-depth: 0` permanece.
- `gitleaks dir .` permanece.
- No aparece ningún diff nuevo en los dos archivos de esta tarea.

## Tarea 2: Conservar la lista cerrada del fixture de obsidian-sync

**Estado:** cumplida en `61c15ede`. No volver a crear, reformatear ni modificar sus archivos.

**Archivos exactos:**

- Conservar sin cambios: `.gitleaksignore`.
- Conservar sin cambios: `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`.
- No modificar `.gitleaks.toml`.

**Contrato que debe permanecer:**

Después de los comentarios justificativos, `.gitleaksignore` debe contener exactamente estas tres huellas, en este orden, sin cuarta entrada:

```text
b468743705fcd81885405c7f167068d78ccb37d2:.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt:generic-api-key:289
73eee3eb1c9511afd94477157d1b4b1c23324ac3:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:289
6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282
```

### Test completo existente

```php
<?php

declare(strict_types=1);

/**
 * .gitleaksignore silencia SOLO el fixture falso del test de redacción de obsidian-sync (1-dic). Cualquier huella
 * nueva tiene que entrar con su justificación, no a escondidas: este test fija la lista exacta.
 */
it('el .gitleaksignore solo contiene las tres huellas del fixture de obsidian-sync, con su justificación', function () {
    $ruta = base_path('.gitleaksignore');
    expect(is_file($ruta))->toBeTrue('falta .gitleaksignore');

    $lineas = array_map('trim', file($ruta, FILE_IGNORE_NEW_LINES));
    $comentarios = array_values(array_filter($lineas, fn (string $l) => str_starts_with($l, '#')));
    $huellas = array_values(array_filter($lineas, fn (string $l) => $l !== '' && ! str_starts_with($l, '#')));

    expect(implode("\n", $comentarios))->toContain('obsidian-sync')->toContain('fixture');
    expect($huellas)->toBe([
        'b468743705fcd81885405c7f167068d78ccb37d2:.superpowers/minimax/obsidian-fix-clasif/ObsidianSyncTest.php.txt:generic-api-key:289',
        '73eee3eb1c9511afd94477157d1b4b1c23324ac3:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:289',
        '6067e15ba25e3f846a6ec3334ecb22e76bcecd21:.superpowers/minimax/obsidian-sync/ObsidianSyncTest.php.txt:generic-api-key:282',
    ]);
});
```

### Verificación exacta

No intentar reconstruir una fase roja: el cambio ya está comprometido. Ejecutar:

```bash
./vendor/bin/pest tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
gitleaks git . --no-banner --redact --config .gitleaks.toml
./vendor/bin/pint --test tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php
```

**Salida esperada:**

- Pest: código `0`, un test sin `FAIL` ni `ERROR`.
- gitleaks: código `0` y `no leaks found` después de escanear todas las refs disponibles.
- Pint: código `0` y resultado `passed`.

### Criterios de aceptación

- `.gitleaksignore` contiene únicamente las tres huellas previstas, además de comentarios y líneas vacías.
- Los comentarios contienen `obsidian-sync` y `fixture`.
- Un escaneo sin `--log-opts` termina sin hallazgos.
- `.gitleaks.toml` no cambia.
- No aparece ningún diff nuevo en los dos archivos de esta tarea.

## Tarea 3: Eliminar del diff el plan versionado fuera de alcance

**Estado:** pendiente y `[REPETIDO]`. Esta es la única tarea que debe producir un commit nuevo.

**Archivo exacto a eliminar:**

- Eliminar solamente: `.superpowers/minimax/gitleaks-rango-pr/plan.md`.

**Archivos que no deben tocarse:**

- No modificar ninguno de los cuatro archivos de las tareas 1 y 2.
- No tocar el plan externo usado como entrada por el coordinador:
  `/home/cesar/.local/state/minimax-arquitecto/hefesto-gitleaks-rango-bf4034e656d6/gitleaks-rango-pr/plan.md`.
- No borrar `.superpowers/minimax/gitleaks-rango-pr/` recursivamente.
- No usar comodines.
- No usar `git revert 3192f018`: ese commit no es el único que introdujo el archivo.
- No hacer `rebase`, `reset`, `amend`, `squash` ni reescribir los commits cumplidos.

### Test de aceptación completo

Este contrato ejecutable sustituye un nuevo archivo de test: agregar otro test versionado ampliaría el diff que precisamente debe quedar limitado a cuatro rutas.

Ejecutar este bloque desde la raíz del repositorio:

```bash
actual="$(git diff --name-only origin/develop...HEAD)"
expected="$(printf '%s\n' \
    '.github/workflows/ci.yml' \
    '.gitleaksignore' \
    'tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php' \
    'tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php')"

if [ "$actual" != "$expected" ]; then
    printf '%s\n' 'ERROR: el diff no contiene exactamente los cuatro archivos autorizados.' >&2
    printf '%s\n' 'Diff actual:' >&2
    printf '%s\n' "$actual" >&2
    exit 1
fi

printf '%s\n' 'OK: diff limitado a los cuatro archivos autorizados.'
```

### Pasos TDD mecánicos

1. Ejecutar el bloque anterior antes de cambiar nada.

   **Salida esperada en rojo:** código `1`; la lista actual contiene la línea adicional:

   ```text
   .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

2. Confirmar que no hay cambios locales previos:

   ```bash
   test -z "$(git status --porcelain)"
   ```

   **Salida esperada:** ninguna; código `0`. Si no da `0`, detenerse y no mezclar cambios ajenos.

3. Desde `/home/cesar/ai-worktrees/hefesto-gitleaks-rango`, eliminar únicamente la ruta versionada exacta:

   ```bash
   git rm -- .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

   **Salida esperada:**

   ```text
   rm '.superpowers/minimax/gitleaks-rango-pr/plan.md'
   ```

4. Comprobar la eliminación preparada:

   ```bash
   git diff --cached --name-status -- .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

   **Salida esperada exacta:**

   ```text
   D	.superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

5. Antes del commit, verificar que ninguna ruta funcional quedó modificada en el árbol o índice por esta tarea:

   ```bash
   git diff --name-only
   git diff --cached --name-only
   ```

   **Salida esperada:**

   - El primer comando no imprime nada.
   - El segundo imprime únicamente `.superpowers/minimax/gitleaks-rango-pr/plan.md`.

6. Crear un commit que contenga solamente esa eliminación:

   ```bash
   git commit --only -m "chore: retira del cambio el plan interno de gitleaks" -- .superpowers/minimax/gitleaks-rango-pr/plan.md
   ```

   **Salida esperada:** código `0` y resumen con `1 file changed, 129 deletions(-)` y `delete mode 100644` (el plan versionado tenía 129 líneas en 8f8c925f; corrección del arquitecto a pedido de revision-4).

7. Volver a ejecutar el bloque completo del test de aceptación.

   **Salida esperada exacta en verde:**

   ```text
   OK: diff limitado a los cuatro archivos autorizados.
   ```

8. Confirmar que el archivo ya no existe ni en el filesystem ni en `HEAD`:

   ```bash
   test ! -e .superpowers/minimax/gitleaks-rango-pr/plan.md
   test -z "$(git ls-tree -r --name-only HEAD -- .superpowers/minimax/gitleaks-rango-pr/plan.md)"
   ```

   **Salida esperada:** ninguna; ambos comandos con código `0`.

9. Ejecutar la regresión final sin modificar archivos:

   ```bash
   ./vendor/bin/pest \
     tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php \
     tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php \
     tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php

   actionlint -ignore 'SC2016' .github/workflows/ci.yml

   gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD

   gitleaks git . --no-banner --redact --config .gitleaks.toml

   ./vendor/bin/pint --test \
     tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php \
     tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php

   git status --porcelain
   ```

   **Salida esperada:**

   - Pest: código `0`, cinco tests y 25 aserciones, sin `FAIL` ni `ERROR`.
   - actionlint: código `0`, sin salida.
   - Ambos escaneos: código `0` y `no leaks found`.
   - Pint: código `0` y resultado `passed`.
   - `git status --porcelain`: salida vacía.

10. Comprobar el tamaño final:

```bash
git diff origin/develop...HEAD -- \
  .github/workflows/ci.yml \
  .gitleaksignore \
  tests/Feature/GitleaksEscaneaSoloDesdeHeadTest.php \
  tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php | wc -c
```

**Salida esperada con el contenido actual:** `6203`, por debajo del límite de 20 KB.

### Criterios de aceptación

- `.superpowers/minimax/gitleaks-rango-pr/plan.md` no existe en el filesystem ni en el árbol de `HEAD`.
- El plan externo bajo `/home/cesar/.local/state/minimax-arquitecto/` permanece intacto.
- `git diff --name-only origin/develop...HEAD` devuelve exactamente las cuatro rutas autorizadas.
- El commit de corrección contiene únicamente la eliminación del plan versionado.
- Las tareas 1 y 2 conservan sus pruebas verdes.
- El árbol de trabajo queda limpio.
- No se reescribe la historia de la rama.

## Fuera de alcance

- Modificar el contenido funcional ya aprobado de `.github/workflows/ci.yml`, `.gitleaksignore` o sus dos tests.
- Modificar `.gitleaks.toml`.
- Corregir el SC2016 preexistente de otro job.
- Cambiar `fetch-depth`, `runs-on`, `RUNNER_CI`, otros jobs o workflows.
- Modificar `.githooks/pre-commit`.
- Borrar o reescribir ramas `feature/obsidian-*`.
- Rotar credenciales: las excepciones registradas son huellas del fixture, no valores que deban recuperarse o inspeccionarse.
- Leer archivos de entorno, llaves, certificados, credenciales o archivos cifrados.
- Tocar plantillas del generador para otras aplicaciones.
- Crear documentación, tests o archivos adicionales.
- Revertir, reordenar, compactar o reescribir los commits ya cumplidos.

PLAN_LISTO

## Enmienda del arquitecto (2-dic): chequeo de plan.md en gitleaks-rango-pr

Resuelve el bloqueo de la Tarea 3. El criterio «`plan.md` no existe en el filesystem ni en el árbol de HEAD» queda así: **`plan.md` no está versionado**, es decir, `git ls-tree -r --name-only HEAD -- .superpowers/minimax/gitleaks-rango-pr/plan.md` y `git ls-files -- .superpowers/minimax/gitleaks-rango-pr/plan.md` salen vacíos. La copia local en `.superpowers/` está ignorada por `.gitignore` y la usa el coordinador: no se borra y no es motivo de CAMBIOS. El paso 8 se verifica con esos dos comandos en lugar de `test ! -e`.

## Enmienda del arquitecto (2-dic, regla «sin carga en el Xeon»)

Orden de César (2-dic 02:30): en el Xeon solo se construye código; la verificación pesada la hace el CI del PR en GitHub. Esta enmienda manda sobre cualquier comando de verificación anterior del plan:

1. **Tests con base de datos (Feature con `RefreshDatabase`) no se ejecutan localmente.** SQLite en memoria no sirve en este repo (`database/migrations/2026_08_18_120000_create_personas_table.php` usa `REGEXP_REPLACE` en columnas generadas) y Docker sigue prohibido. Se escriben literales tal como el plan los fija y se commitean; su rojo y su verde los da el CI del PR (MariaDB 11). El paso «rojo» local de esos tests se omite y no es motivo de bloqueo.
2. **Verificación local por tarea**, siempre con `verificar.sh <slug> <N> '<comando>'` y por `~/bin/carga-segura`:
   - `php -l <archivo>` de cada archivo PHP tocado en la tarea;
   - `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress <archivos PHP tocados en la tarea>` (solo esos archivos);
   - los tests Unit sin base de datos de la tarea, si existen: `./vendor/bin/pest <archivo de test>`.
   Prohibido localmente: la suite completa, PHPStan sobre todo el repo, E2E/Playwright, `npm run build`, Docker, `composer update` salvo que la tarea sea justamente actualizar dependencias, y subir `CARGA_MAX*`.
3. **El constructor no hace push ni abre PR.** La evidencia final la registra el carril: empuja la rama, abre o actualiza el PR a `develop` y anexa `verificar.sh <slug> final 'gh pr checks <N> --watch --fail-fast --interval 300 -R buguenocesar92/hefesto-scaffold'`. Un verde exige todos los checks en pass/skipping y `headRefOid` igual al HEAD revisado.
4. **Si el CI del PR falla**, el carril deja el log de los jobs fallidos en `.superpowers/minimax/<slug>/ci-fallo.txt`. En la ronda siguiente el constructor lo lee primero y corrige la causa; no se edita `verificacion.txt` a mano (solo se anexa con verificar.sh).
5. Los criterios de aceptación de fondo del plan no cambian: solo cambia dónde se ejecutan los tests.

## Crítica directa y decisión de cierre (11-dic-2026)

Antigravity (`gemini-4-neon-high`) verificó el estado real y encontró que `HEAD` (`cc7c7b2a`) ya es ancestro de `origin/develop` (`74e71d32`), por lo que `git diff --name-only origin/develop...HEAD` está vacío. También verificó que la eliminación de la Tarea 3 ya fue ejecutada en `43d9f41c` y que `plan.md` ya no está en el árbol de `HEAD`. El plan está desactualizado para este worktree y su test final no puede dar verde.

Decisión: no ejecutar la Tarea 3, no crear otro commit y cerrar el carril como ya integrado. Se sella con `ARQ_CRITICA_PLAN=0` porque la cadena automática no pudo responder (código 6) y la crítica directa sí dejó verificado el bloqueo de estado.
