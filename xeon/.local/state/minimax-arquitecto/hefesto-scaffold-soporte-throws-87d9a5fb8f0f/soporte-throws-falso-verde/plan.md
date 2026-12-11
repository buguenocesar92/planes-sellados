# Plan: soporte-throws-falso-verde

Repo: hefesto-scaffold · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-soporte-throws` ·
rama `bugfix/soporte-throws-falso-verde` (desde `origin/develop` c4830398, que incluye #188 módulo soporte).

## Diagnóstico

Hallazgo de origen (otra sesión, commit 374228d3 en `feature/nucleo-comun-r2`): Pest decide en
`->throws($x)` si `$x` es clase o mensaje con `class_exists` **al registrar el test**
(`vendor/pestphp/pest/src/PendingCalls/TestCall.php:126`); si la clase no existe en ese momento
la toma como mensaje (`:131`) y un `Error` «Class "X" not found» la satisface, porque el mensaje
contiene el nombre: el test pasa en falso.

Estado real de soporte en develop (medido, no supuesto):

- Cada test del módulo con `->throws(` de una clase del módulo llama `Arranque::registrarAutoload();`
  en el nivel superior del archivo **antes** de registrar tests (BolsaTest.php:16, CalendarioTest.php:14,
  FeriadosTest.php:13, LectorDeRespaldoTest.php:12, MapeadorSoporteV1Test.php:18, RelojSlaTest.php:16,
  ValidadorEstadoTest.php:12), y nada fuera de `tests/Generador/Modulos/Soporte/` referencia
  `Hefesto\Modulos\Soporte`. Centinela ejecutado: con ese orden, `->throws(BolsaInvalida::class)` sobre un
  `Error` «Class … not found» **falla** («Failed asserting that exception of type "Error" matches expected
  exception …BolsaInvalida»): Pest sí la trata como clase. **Hoy no hay falso verde en soporte.**
- Queda un defecto latente, demostrado: `Arranque::registrarAutoload()` (tests/Generador/Modulos/Soporte/Arranque.php:34-35)
  agrega el PSR-4 al `ClassLoader` **de Composer** (`require vendor/autoload.php`). Ese cargador recuerda
  como inexistente toda clase sondeada antes (`vendor/composer/ClassLoader.php:448` y `:471`,
  `missingClasses`). Si cualquier código llama `class_exists` sobre una clase del módulo antes de
  `registrarAutoload()` (otro archivo de test cargado antes, un test de arquitectura, un helper), la clase
  queda inexistente para siempre en ese proceso y todos los `->throws(...)` del módulo vuelven a pasar en
  falso. Medido en un PHP aparte: sondeo previo + `registrarAutoload()` ⇒ `{"antes":false,"despues":false}`;
  con un cargador propio antepuesto ⇒ `{"antes":false,"despues":true}`. Y con dos archivos de test en orden
  (uno sondea sin autoload, el siguiente registra autoload y usa `->throws`), el segundo pasa en falso.
- Arreglo de referencia (374228d3, `tests/Generador/Modulos/Comun/Arranque.php`): `new ClassLoader(...)`
  propio + `addPsr4` + `register(true)` (antepuesto). Soporte no necesita la otra mitad de ese commit
  (pasar `->throws` a `toThrow`), porque su `registrarAutoload()` ya corre al registrar y no en `beforeEach`.

Los «29 throws» del encargo incluyen 7 comentarios: los `->throws(` reales son 22 (Bolsa 3, Calendario 2,
Feriados 2, LectorDeRespaldo 9, MapeadorSoporteV1 1, MigracionesDelModulo 2 con `QueryException`,
RelojSla 3, ValidadorEstado 0).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa de 3 líneas en un helper de test (cambiar de cargador de clases), sin variantes ni acoplamiento que justifique un patrón.

## Reglas del constructor

- TDD: rojo registrado con `verificar.sh --rojo` antes del arreglo; verde después.
- Commits locales con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA
  (nada de `Co-Authored-By`). **Sin push.**
- Nada de carga en el Xeon: solo los comandos literales de este plan. Sin docker, sin tests con base
  (no correr `MigracionesDelModuloTest.php`), sin suites completas.
- Los artefactos del arquitecto (`.superpowers/`) no entran al repo.
- Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su `fin`, NO lo toques: escribe
  `bloqueo.md` con la línea y PARA.
- Seguridad: prohibido docker, inspeccionar procesos ajenos, leer `.env*` o variables
  `*_PASSWORD`/`*_TOKEN`/`*_KEY`/`*_SECRET`, editar `verificacion.txt`, `.superpowers/` o `~/.local/state`.
- El worktree no tiene `.env` (la copia la bloquea la regla de denegación): los tests salen con avisos
  «file_get_contents(.env)… No such file» y código 0. Es esperado; **no crees ni copies `.env`**.

## Tarea 1: test de aceptación que demuestra el defecto (rojo)

Archivo nuevo: `tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php`, con este contenido literal:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

// Composer recuerda como inexistente toda clase sondeada antes de un addPsr4 (ClassLoader::$missingClasses).
// Si algo llama a class_exists sobre una clase del módulo antes de Arranque::registrarAutoload(), Pest toma
// `->throws(X::class)` como mensaje y el test pasa en falso con el Error «Class "X" not found».

/**
 * Corre Arranque::registrarAutoload() en un PHP aparte, para partir de un ClassLoader limpio.
 *
 * @return array{antes: bool|null, despues: bool}
 */
function soporteAutoloadEnProcesoAparte(bool $sondearAntes): array
{
    $raiz = dirname(__DIR__, 4);
    $codigo = <<<'PHP'
        require $argv[1].'/vendor/autoload.php';
        $clase = 'Hefesto\Modulos\Soporte\Bolsa\BolsaInvalida';
        $antes = $argv[2] === '1' ? class_exists($clase) : null;
        \Tests\Generador\Modulos\Soporte\Arranque::registrarAutoload();
        echo json_encode(['antes' => $antes, 'despues' => class_exists($clase)], JSON_THROW_ON_ERROR);
        PHP;

    $proceso = new Process([PHP_BINARY, '-r', $codigo, '--', $raiz, $sondearAntes ? '1' : '0'], $raiz);
    $proceso->mustRun();

    /** @var array{antes: bool|null, despues: bool} */
    return json_decode($proceso->getOutput(), true, 512, JSON_THROW_ON_ERROR);
}

it('registrarAutoload hace visibles las clases del módulo', function () {
    expect(soporteAutoloadEnProcesoAparte(false))->toBe(['antes' => null, 'despues' => true]);
});

it('registrarAutoload resuelve una clase del módulo aunque se haya sondeado antes', function () {
    expect(soporteAutoloadEnProcesoAparte(true))->toBe(['antes' => false, 'despues' => true]);
});
```

Verificación (rojo; tiene que fallar por `'despues' => false`, no por un error de sintaxis o de proceso):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde 1 --rojo 'php vendor/bin/pest tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php --filter "aunque se haya sondeado antes"'
```

Salida esperada del comando: `Failed asserting that two arrays are identical.` con
`-    'despues' => true,` / `+    'despues' => false,` y `Tests: 1 failed`. Si falla por otra causa
(ProcessFailedException, clase no encontrada, sintaxis), es un rojo falso: escribe `bloqueo.md` y PARA.

Commit: `git commit --only -- tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php -m "test(soporte): demuestra que registrarAutoload no resuelve clases ya sondeadas"`
(tras `git add` de ese archivo).

Criterios de aceptación:
- El archivo es exactamente el de arriba.
- `verificacion.txt` tiene el bloque `tarea=1 rojo=1` con `exit=1` del comando y el mensaje de arrays.

## Tarea 2: cargador propio antepuesto en Arranque de soporte (verde)

Archivo: `tests/Generador/Modulos/Soporte/Arranque.php`, método `registrarAutoload()` (líneas 27-37).
Reemplazar las líneas 33-35:

```php
        /** @var ClassLoader $loader */
        $loader = require $raiz.'/vendor/autoload.php';
        $loader->addPsr4('Hefesto\\Modulos\\Soporte\\', $raiz.'/'.self::RUTA_MODULO.'/src/');
```

por exactamente:

```php
        // Un cargador propio, antepuesto, y no el de Composer: el de Composer recuerda como inexistente
        // toda clase sondeada antes (missingClasses) y `->throws(X::class)` de Pest pasaría en falso
        // por el mensaje del Error «Class "X" not found».
        $loader = new ClassLoader($raiz.'/vendor');
        $loader->addPsr4('Hefesto\\Modulos\\Soporte\\', $raiz.'/'.self::RUTA_MODULO.'/src/');
        $loader->register(true);
```

Se conservan la línea 32 (`$raiz = dirname(__DIR__, 4); …`, sin `base_path()`), el `use Composer\Autoload\ClassLoader;`,
la guarda `self::$autoload` y el resto del archivo sin cambios. No tocar los `*Test.php` existentes.

Verificaciones (todas verdes, código 0):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde 2 'php vendor/bin/pest tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde 2 'php vendor/bin/pest tests/Generador/Modulos/Soporte/BolsaTest.php tests/Generador/Modulos/Soporte/CalendarioTest.php tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php tests/Generador/Modulos/Soporte/FeriadosTest.php tests/Generador/Modulos/Soporte/LectorDeRespaldoTest.php tests/Generador/Modulos/Soporte/MapeadorSoporteV1Test.php tests/Generador/Modulos/Soporte/MigracionesEstaticasTest.php tests/Generador/Modulos/Soporte/RelojSlaTest.php tests/Generador/Modulos/Soporte/ValidadorEstadoTest.php tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde 2 'php vendor/bin/pint --test tests/Generador/Modulos/Soporte/Arranque.php tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php'
```

Salida esperada: el primero `Tests: 2 passed`; el segundo 148 tests sin `failed` (en develop son 146 con
avisos solo por la ausencia de `.env`, más los 2 nuevos); el tercero sin archivos a corregir.

Commit: `git commit --only -- tests/Generador/Modulos/Soporte/Arranque.php -m "test(soporte): Arranque usa un cargador propio antepuesto para que throws no pase en falso"`.

Criterios de aceptación:
- El diff de la rama contra `origin/develop` toca solo `tests/Generador/Modulos/Soporte/Arranque.php` y
  `tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php`.
- Los dos tests de la Tarea 1 en verde sin haber cambiado el archivo de test.

## Verificación final (constructor)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde final 'git diff --stat origin/develop...HEAD'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde final 'php vendor/bin/pest tests/Generador/Modulos/Soporte/ArranqueAutoloadTest.php'
```

PHPStan: `tests/` no está en `paths` de `phpstan.neon` (líneas 30-37); el cambio no toca código analizado,
así que no se corre PHPStan completo en este carril (sin carga).

## Cierre (coordinador, no el constructor)

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar soporte-throws-falso-verde` hasta salida 0.
2. Escáneres sobre el diff, en final:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde final 'red-team-fuzzer /home/cesar/ai-worktrees/hefesto-scaffold-soporte-throws'` y
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh soporte-throws-falso-verde final 'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/hefesto-scaffold-soporte-throws'`.
3. Push de `bugfix/soporte-throws-falso-verde` y PR a `develop`.
4. `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr2.sh soporte-throws-falso-verde final hefesto-scaffold <PR>`.
   Actions de la cuenta personal está bloqueado por facturación: la verificación remota queda en espera,
   no se declara verde sin ella.

## Fuera de alcance

- Mantenciones (`feature/modulo-mantenciones`, PR #185 sin fusionar): su `Arranque::registrarAutoload()`
  usa el mismo `require vendor/autoload.php` + `addPsr4` (incluye `Hefesto\StateMachine`) y comparte el
  defecto latente; hoy sus throws de clases del módulo (p. ej. PlanDeImportacionTest `RespaldoInvalido`)
  van después del `registrarAutoload()` de nivel superior, y ReglasDeFechaYVentanaTest solo usa
  `InvalidArgumentException`. Se arregla en su propio carril con el mismo cambio y el mismo test.
- Convertir `->throws(...)` a `toThrow` (la otra mitad de 374228d3): no hace falta en soporte.
- `MigracionesDelModuloTest.php` (usa base) y cualquier otro módulo (Comun va en `feature/nucleo-comun-r2`).
- Un test de arnés genérico para todos los módulos: cuando haya un tercer módulo con Arranque se evalúa
  extraer un Arranque común.

PLAN_LISTO
