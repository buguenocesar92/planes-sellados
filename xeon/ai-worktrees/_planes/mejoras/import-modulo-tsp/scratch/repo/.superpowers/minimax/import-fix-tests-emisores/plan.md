# Plan: los tests de los carriles 4 y 5 conviven en un mismo proceso de Pest

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import`, rama `feature/scaffold-import` (carriles 1-5 integrados).

## Diagnóstico

- `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` muere con
  `Cannot redeclare class App\Modulos\Veterinaria\Models\AtencionClinica` (previously declared in
  `tests/Generador/fixtures/emisores-ui/modelos-minimos.php:32`). Cada carril pasaba solo; al integrarlos chocan.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php:26-47` (`uiCargarVeterinaria`, carril 5) hace
  `require_once` de `tests/Generador/fixtures/emisores-ui/modelos-minimos.php`, que declara modelos **falsos** con
  los mismos FQCN que los reales.
- `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:33-54` (`emisoresInstalar`, carril 4) emite los
  modelos **reales** con `EmisoresDeDatos::predeterminados()` y hace `require_once` de cada uno.
- Los dos parten del mismo IR (`tests/Generador/fixtures/ir/validos/veterinaria.json`).
- Ahora que los dos carriles existen, el recurso emitido debe cargarse contra los modelos reales: probar el recurso
  contra modelos falsos esconde incompatibilidades entre carriles.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es mover un helper de test a un archivo compartido y quitar
  un fixture duplicado.

## Tarea 1: un único cargador de modelos reales

Archivos:
- Mover `emisoresInstalar(string $nombre): array` **sin cambiar su cuerpo ni su firma** desde
  `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php` a
  `tests/Generador/Importador/Emisores/ApoyoEmisores.php` (que ya incluye `EmisoresDeDatosTest.php` con
  `require_once`). Si ese movimiento necesita `use` en `ApoyoEmisores.php`, agregarlos ahí.
- `tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`: `require_once __DIR__.'/ApoyoEmisores.php';` y,
  en `uiCargarVeterinaria()`, reemplazar `require_once base_path('tests/Generador/fixtures/emisores-ui/modelos-minimos.php');`
  por `emisoresInstalar('veterinaria');` (carga trait, scope, middleware y modelos reales una sola vez por proceso).
- Borrar `tests/Generador/fixtures/emisores-ui/modelos-minimos.php`. Si otro archivo lo referencia
  (`grep -rn modelos-minimos tests generador`), cambiarlo igual.
- Si algún test de `CargaRealRecursoTest.php` dependía del comportamiento de un modelo mínimo (p. ej. un modelo sin
  scope de tenant), ajustar **solo la preparación** del test (usuario con `tenant_id`, `Auth::login` o config de
  conexión sqlite como hace `EmisoresDeDatosTest.php:64-75`), nunca debilitar una aserción. Si una aserción no puede
  cumplirse con los modelos reales, eso es un defecto de integración entre carriles: detenerse y escribirlo en
  `bloqueo.md` con el test y el motivo exacto.

Test de aceptación (nuevo) — `tests/Generador/Importador/Emisores/ConvivenciaDeEmisoresTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ApoyoEmisores.php';
require_once __DIR__.'/ayuda-emisores-ui.php';

use App\Filament\Resources\Modulos\Veterinaria\PacienteResource;
use App\Modulos\Veterinaria\Models\Paciente;

it('el recurso emitido y los modelos reales se cargan juntos en un mismo proceso', function () {
    emisoresInstalar('veterinaria');
    uiCargarVeterinaria();

    $modelo = new ReflectionClass(Paciente::class);

    expect(class_exists(PacienteResource::class, false))->toBeTrue()
        ->and($modelo->getFileName())->toContain('/emisores-datos-')
        ->and(PacienteResource::getModel())->toBe(Paciente::class)
        ->and(file_exists(base_path('tests/Generador/fixtures/emisores-ui/modelos-minimos.php')))->toBeFalse();
});
```

Verificación (cada una con `verificar.sh`, en este orden; todas salida 0 salvo el rojo):
1. `--rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador'` antes del cambio (registra el fatal).
2. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores` → verde, sin `FatalException`.
   (El directorio completo `tests/Generador/Importador` corre sin `FatalException`, pero conserva un fallo
   preexistente y ajeno, `relations_objeto.json` en `ValidadorIrTest`, que corrige la Tarea 1 del carril
   `import-cli-e2e`; se registra igual como evidencia, sin exigirle salida 0.)
3. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/CargaRealRecursoTest.php tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php` y la misma con el orden de archivos invertido → ambas verdes.
4. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
5. `./vendor/bin/pint --test tests/Generador/Importador` → passed.

Criterios: ningún test existente pierde aserciones; el directorio `tests/Generador/Importador` corre entero en un
proceso; el fixture de modelos falsos ya no existe.

## Tarea 2: escáneres

- `verificar.sh import-fix-tests-emisores 2 'red-team-fuzzer .'` y `verificar.sh import-fix-tests-emisores 2 'universal-pattern-detector --with-semgrep .'`, y los mismos con `final`.

## Reglas para el constructor

- Registrar cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-fix-tests-emisores <N|final> [--rojo] '<comando>'`.
- Commit con `git commit --only -- <rutas>` (incluye el borrado con `git rm`), mensaje en español, sin atribución a IA.
- Nunca push, merge, stash ni cambio de rama. No tocar `generador/` ni los emisores: solo tests.

## Fuera de alcance

- Cualquier cambio en emisores, validadores o comandos.

PLAN_LISTO
