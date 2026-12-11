Ya leí el plan, las dos revisiones y el código actual de `generador/Graduar`; ahora escribo el plan reescrito.

# Plan graduar-g1 (re-plan v3) — núcleo de `scaffold graduar`: cierre de la revisión 2

Worktree `~/ai-worktrees/hefesto-graduar` · rama `feature/graduar` · base: HEAD `09ac4ea`.
Spec: `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` (§0, §6.2.1, §10).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

**Reglas para el constructor (valen para todas las tareas):**

- Las Tareas 1, 2 y 3 están **CUMPLIDAS**: no se rehacen ni se tocan sus archivos, salvo lo que las Tareas 4 a 7 indican línea por línea.
- Orden de trabajo: Tarea 4 → 5 → 6 → 7 → final.
- En cada tarea: (a) pegar el test, (b) correr el comando `--rojo` y ver que FALLA, (c) aplicar el cambio de código, (d) correr el mismo comando sin `--rojo` y ver que pasa, (e) `vendor/bin/pint --dirty`, (f) commit.
- Los `verificar.sh` se corren **de a uno, nunca en paralelo**.
- El comando rojo y el verde de una tarea son la **misma cadena exacta**.
- Commit por tarea con `git add <rutas nuevas>` y luego `git commit --only -m "<mensaje>" -- <rutas>`. Mensajes en español, sin atribución a IA. Sin push.
- Si agregás un `use`, va en el mismo edit que el código que lo usa (el hook de Pint borra imports sin usar).

## Diagnóstico

Lo que hay hoy en HEAD `09ac4ea` y por qué falla la revisión 2:

1. **[REPETIDO] `generador/Graduar/EstadoDeGraduacion.php:61`** — la condición es `if ($disco['identidad'] !== null && $disco['identidad'] !== $identidad->huella)`.
   - El `!== null` hace que un `estado.json` sin `identidad` (o con una que no es string, que `leerDelDisco` convierte a `null` en la línea 123) conserve sus `pasos`.
   - El repo del MVP lo arma el cliente: un `graduacion/estado.json` con pasos `ok: true` y sin identidad saltaría las fases de datos y compuerta.
2. **[REPETIDO] `generador/Graduar/IdentidadDeGraduacion.php:37-55`** — la huella solo junta `raiz`, `slug`, `cliente`, `mvp.version`, los E2E, motor y modo.
   - No lleva el HEAD del MVP ni el contenido de `mvp.json` y `scaffold.json`.
   - Un commit nuevo, o un cambio en `modulos`, deja `verificar-origen` como «hecho» y `graduacion.json` sale con el `mvp_origen.commit` viejo.
   - El HEAD se calcula hoy en `PasoVerificarOrigen::commitEn()` (`generador/Graduar/PasoVerificarOrigen.php:44-60`), que es `private`: la identidad no lo puede usar.
3. **`generador/Graduar/DocumentoDeGraduacion.php:38-47`** — `cliente` y `slug` se copian con `texto()`, que acepta cualquier string no vacío.
   - Con `slug: "Taller-Perez"`, `OrigenMvp::desde` rechaza (`OrigenMvp.php:80-82`), pero el documento de rechazo lleva ese slug.
   - `GraduacionJson::escribir` lo declara inválido (`ValidadorDeGraduacion.php:68-70`) y `graduacion.json` no se escribe.
4. **[REPETIDO] `generador/Consola/ComandoGraduar.php:98` y `:144`** — `new CorredorDeFases($this->pasos)` (que valida los nombres) se ejecuta dentro de `correrFases()`.
   - Eso ocurre después de `preparar()` (línea 98) y de `EstadoDeGraduacion::cargar()` (línea 141).
   - Con una lista inválida ya quedaron creados `graduacion/`, `.gitignore` y `estado.json`.
   - Además `IdentidadDeGraduacion::de()` (línea 138) está fuera del `try`.
   - El test `tests/Generador/Graduar/CorredorDeFasesTest.php:36-43` no prueba nada: `hecho('Contador')` es falso con o sin validación.

Contexto que sigue valiendo:

- Los comandos viven en `generador/Consola/` y se registran en `generador/Consola/Aplicacion.php:17-34`.
- `Generador\` es autoload-dev (`composer.json:56-58`).
- Los tests son Pest en `tests/Generador/**`, con ayudas en `tests/Generador/Graduar/ayudas.php` (`Prueba`, `identidadDePrueba()`, `FalsoPaso`).
- No se agregan dependencias.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí: Command** (`Paso`, ya implementado; invocador `CorredorDeFases`).
- Las fases de graduar comparten interfaz; el invocador las ejecuta en orden, las registra y las reanuda. G2-G4 agregan pasos sin tocar el comando.
- **Regla de conveniencia:** más de tres operaciones con ciclo de vida común (ejecutar, saltar si ya está hecha, registrar resultado).
- Enlace oficial: https://refactoring.guru/es/design-patterns/command
- Este re-plan no agrega patrones. `CommitDelMvp` (Tarea 5) es una función extraída, no un patrón. Si `universal-pattern-detector` sugiere Strategy/DTO en hallazgos BAJO, se anotan en `reporte.md` y no se siguen.

## Contrato vigente (lo que G2, G3 y G4 consumen)

Igual al del plan anterior (namespace `Generador\Graduar`), con estas firmas ya reales en el código:

```php
final class EstadoDeGraduacion {
    public static function cargar(string $dirGraduacion, IdentidadDeGraduacion $identidad): self;
    public function hecho(string $paso): bool;
    /** @return array<string,mixed>|null */ public function datosDe(string $paso): ?array;
    public function registrar(string $paso, ResultadoDePaso $r): void;
}
final readonly class IdentidadDeGraduacion {
    public static function de(OrigenMvp $origen, string $motor, string $modo): self; // puede lanzar ErrorDeGraduacion
    public string $huella; public string $motor; public string $modo;
}
final class CommitDelMvp {                       // NUEVO en la Tarea 5
    public static function en(string $raiz): ?string;   // sha de HEAD, o null si no hay git o repo
}
```

`OrigenMvp`, `ErrorDeGraduacion`, `Paso`, `ResultadoDePaso`, `ContextoDeGraduacion`, `GraduacionJson`, `CorredorDeFases`, `DocumentoDeGraduacion` y `ComandoGraduar` (argumento `mvp`; `--motor`, `--modo`, `--plan`, `--canal`, `--json`) no cambian de firma pública.

## Tarea 1 — OrigenMvp, ErrorDeGraduacion y PasoVerificarOrigen — CUMPLIDA

Aprobada en las revisiones 1 y 2 (incluye el `realpath` de los E2E). No tocar, salvo `PasoVerificarOrigen.php` en la Tarea 5.

- Criterios de aceptación (ya en verde): los 10 casos de `tests/Generador/Graduar/OrigenMvpTest.php` del plan original.
- Verificación: ya registrada (par rojo/verde de la tarea 1). No repetir.

## Tarea 2 — EstadoDeGraduacion y GraduacionJson (+ schema) — CUMPLIDA

Aprobada (el schema condicional fue el ítem 6 de la revisión 1, corregido). No tocar, salvo `EstadoDeGraduacion.php` en la Tarea 4.

- Criterios (ya en verde): `EstadoDeGraduacionTest.php`, `GraduacionJsonTest.php`, `schemas/test/*.test.mjs`.
- Verificación: ya registrada. No repetir.

## Tarea 3 — ComandoGraduar — CUMPLIDA

Aprobada salvo lo que corrigen las Tareas 5, 6 y 7.

- Criterios (ya en verde): los casos actuales de `tests/Generador/Graduar/ComandoGraduarTest.php`.
- Verificación: ya registrada. No repetir.

## Tarea 4 — [REPETIDO 1] Un estado sin identidad no se reutiliza

**Archivos:** `tests/Generador/Graduar/EstadoDeGraduacionTest.php` (agregar), `generador/Graduar/EstadoDeGraduacion.php` (modificar).

**Paso 1 — test.** Agregar AL FINAL de `tests/Generador/Graduar/EstadoDeGraduacionTest.php`, sin tocar lo existente:

```php
it('un estado en disco sin identidad válida no se reutiliza: sus fases vuelven a correr', function (mixed $identidadEnDisco) {
    // El repo del MVP lo arma el cliente: puede traer un graduacion/estado.json
    // escrito a mano con fases «hechas» y sin identidad. Eso no es de ESTA
    // graduación y no puede saltarse ninguna fase.
    $dir = Prueba::dir();
    $doc = [
        'version' => EstadoDeGraduacion::VERSION,
        'motor' => 'postgres',
        'modo' => 'verificacion',
        'pasos' => [
            'volcar-datos' => ['ok' => true, 'motivo' => null, 'datos' => ['volcado' => ['formato' => 'pg_dump -Fc']]],
        ],
    ];
    if ($identidadEnDisco !== 'AUSENTE') {
        $doc['identidad'] = $identidadEnDisco;
    }
    file_put_contents($dir.'/'.EstadoDeGraduacion::ARCHIVO, Prueba::json($doc));

    $estado = EstadoDeGraduacion::cargar($dir, identidadDePrueba());

    expect($estado->hecho('volcar-datos'))->toBeFalse('se reutilizó una fase de un estado sin identidad')
        ->and($estado->datosDe('volcar-datos'))->toBeNull();

    $enDisco = json_decode((string) file_get_contents($dir.'/'.EstadoDeGraduacion::ARCHIVO), true);

    expect($enDisco['pasos'])->toBe([], 'el estado ajeno quedó escrito en disco');
})->with([
    'sin la clave identidad' => ['AUSENTE'],
    'identidad null' => [null],
    'identidad numérica' => [123],
    'identidad lista' => [['a']],
    'identidad de otra graduación' => ['0000000000000000000000000000000000000000000000000000000000000000'],
]);
```

**Paso 2 — rojo:**
`bash $S/verificar.sh graduar-g1 4 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/EstadoDeGraduacionTest.php'`
Esperado: FALLA (4 de los 5 casos del dataset fallan con «se reutilizó una fase de un estado sin identidad»).

**Paso 3 — código.** En `generador/Graduar/EstadoDeGraduacion.php`, reemplazar EXACTAMENTE estas líneas (59-63):

```php
        // Lo que se hizo para otra graduación no se reutiliza.
        $pasos = $disco['pasos'];
        if ($disco['identidad'] !== null && $disco['identidad'] !== $identidad->huella) {
            $pasos = [];
        }
```

por:

```php
        // Lo que se hizo para otra graduación no se reutiliza. Un estado SIN
        // identidad tampoco: no se sabe de qué graduación es, y el repo del MVP
        // lo arma el cliente (puede traer un estado.json escrito a mano).
        $pasos = $disco['pasos'];
        if ($disco['identidad'] !== $identidad->huella) {
            $pasos = [];
        }
```

No tocar nada más del archivo. Prohibido volver a escribir `!== null` en esa condición.

**Paso 4 — verde:**
`bash $S/verificar.sh graduar-g1 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/EstadoDeGraduacionTest.php'`
Esperado: salida 0, 0 fallos (13 tests: 8 previos + 5 del dataset).

**Paso 5 — commit:** `git commit --only -m "fix(graduar): un estado sin identidad no se reutiliza" -- generador/Graduar/EstadoDeGraduacion.php tests/Generador/Graduar/EstadoDeGraduacionTest.php`

**Criterios de aceptación:**
- La línea de la condición es literalmente `if ($disco['identidad'] !== $identidad->huella) {`.
- Los 5 casos del dataset pasan y los 8 tests previos del archivo siguen en verde.

## Tarea 5 — [REPETIDO 2] La huella identifica el origen validado (HEAD + mvp.json + scaffold.json)

**Archivos:**
- Crear `generador/Graduar/CommitDelMvp.php`.
- Crear `tests/Generador/Graduar/IdentidadDeGraduacionTest.php`.
- Modificar `generador/Graduar/PasoVerificarOrigen.php`, `generador/Graduar/IdentidadDeGraduacion.php`, `tests/Generador/Graduar/ayudas.php`, `tests/Generador/Graduar/ComandoGraduarTest.php`.

**Paso 1 — ayudas de test.** En `tests/Generador/Graduar/ayudas.php`:

a) Agregar a los `use` de arriba, en orden alfabético (después de `Symfony\Component\Filesystem\Filesystem`):

```php
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;
```

b) DENTRO del bloque `if (! class_exists(Prueba::class, false)) { ... }`, justo antes de su llave de cierre final (después de la clase `FalsoPaso`), agregar:

```php
    /** ¿Hay git en este equipo? Los tests que arman un repo se saltan si no. */
    function hayGit(): bool
    {
        return (new ExecutableFinder)->find('git') !== null;
    }

    /**
     * Corre git en un directorio de prueba, sin firma ni hooks ni identidad del equipo.
     */
    function gitEn(string $dir, string ...$args): string
    {
        $proceso = new Process([
            'git', '-C', $dir,
            '-c', 'user.name=Prueba',
            '-c', 'user.email=prueba@example.test',
            '-c', 'commit.gpgsign=false',
            '-c', 'core.hooksPath=/dev/null',
            ...$args,
        ]);
        $proceso->mustRun();

        return trim($proceso->getOutput());
    }

    /** Convierte la copia del fixture en un repo git con un commit. Devuelve su HEAD. */
    function mvpConGit(string $dir): string
    {
        gitEn($dir, 'init', '-q');
        gitEn($dir, 'add', '-A');
        gitEn($dir, 'commit', '-q', '-m', 'uno');

        return gitEn($dir, 'rev-parse', 'HEAD');
    }

    /** Cambia el `scaffold.json` de una copia que ya existe. */
    function modificarScaffold(string $dir, callable $cambia): void
    {
        $ruta = $dir.'/scaffold.json';
        /** @var array<string, mixed> $doc */
        $doc = json_decode((string) file_get_contents($ruta), true);
        $cambia($doc);
        file_put_contents($ruta, Prueba::json($doc));
    }
```

**Paso 2 — test unitario nuevo.** Crear `tests/Generador/Graduar/IdentidadDeGraduacionTest.php` con este contenido completo:

```php
<?php

declare(strict_types=1);

use Generador\Graduar\IdentidadDeGraduacion;
use Generador\Graduar\OrigenMvp;

require_once __DIR__.'/ayudas.php';

/**
 * La identidad de una graduación: a qué origen, motor y modo pertenece lo hecho.
 *
 * La huella tiene que cambiar cuando cambia CUALQUIER cosa del origen validado:
 * el commit del MVP, su mvp.json o su scaffold.json. Si no, una fase corrida
 * sobre el código anterior quedaría «hecha» para el código nuevo.
 */
afterEach(function () {
    Prueba::limpiar();
});

function huellaDe(string $dir, string $motor = 'postgres', string $modo = 'verificacion'): string
{
    return IdentidadDeGraduacion::de(OrigenMvp::desde($dir), $motor, $modo)->huella;
}

it('el mismo MVP sin cambios da siempre la misma huella', function () {
    $dir = Prueba::mvp();

    expect(huellaDe($dir))->toBe(huellaDe($dir))
        ->and(huellaDe($dir))->toMatch('/^[0-9a-f]{64}$/');
});

it('el mismo MVP en dos commits distintos da huellas distintas', function () {
    $dir = Prueba::mvp();
    $primerCommit = mvpConGit($dir);
    $antes = huellaDe($dir);

    gitEn($dir, 'commit', '-q', '--allow-empty', '-m', 'dos');
    $segundoCommit = gitEn($dir, 'rev-parse', 'HEAD');

    expect($segundoCommit)->not->toBe($primerCommit)
        ->and(huellaDe($dir))->not->toBe($antes, 'la huella no cambió con un commit nuevo');
})->skip(fn (): bool => ! hayGit(), 'no hay git en este equipo');

it('el mismo commit da la misma huella', function () {
    $dir = Prueba::mvp();
    mvpConGit($dir);

    expect(huellaDe($dir))->toBe(huellaDe($dir));
})->skip(fn (): bool => ! hayGit(), 'no hay git en este equipo');

it('cambiar mvp.json sin tocar su versión cambia la huella', function () {
    $dir = Prueba::mvp();
    $antes = huellaDe($dir);

    Prueba::modificarMvp($dir, function (array &$doc): void {
        $doc['modulos'] = [['id' => 'reportes', 'version' => '1.0.0']];
    });

    expect(huellaDe($dir))->not->toBe($antes, 'la huella no cambió al cambiar mvp.json');
});

it('cambiar scaffold.json cambia la huella', function () {
    $dir = Prueba::mvp();
    $antes = huellaDe($dir);

    modificarScaffold($dir, function (array &$doc): void {
        $doc['scaffold_version'] = 'v2.0.1';
    });

    expect(huellaDe($dir))->not->toBe($antes, 'la huella no cambió al cambiar scaffold.json');
});

it('otro motor u otro modo dan otra huella', function () {
    $dir = Prueba::mvp();

    expect(huellaDe($dir, 'mariadb'))->not->toBe(huellaDe($dir, 'postgres'))
        ->and(huellaDe($dir, 'postgres', 'corte'))->not->toBe(huellaDe($dir, 'postgres', 'verificacion'));
});
```

**Paso 3 — tests del comando.** En `tests/Generador/Graduar/ComandoGraduarTest.php`, insertar estos tres tests inmediatamente DESPUÉS del test `'cambiar el MVP invalida lo que ya se hizo: la fase vuelve a correr'` (termina en la línea 266) y ANTES de `'al reanudar, la fase que ya salió bien no se vuelve a correr'`:

```php
it('cambiar mvp.json sin tocar su versión invalida lo que ya se hizo', function () {
    $dir = Prueba::mvp();
    $contador = new PasoContador;
    $comando = new ComandoGraduar([new PasoVerificarOrigen, $contador]);

    (new CommandTester($comando))->execute(['mvp' => $dir]);
    Prueba::modificarMvp($dir, function (array &$doc): void {
        $doc['modulos'] = [['id' => 'reportes', 'version' => '1.0.0']];
    });
    (new CommandTester($comando))->execute(['mvp' => $dir]);

    expect($contador->corridas)->toBe(2, 'la fase no se volvió a correr al cambiar mvp.json');
});

it('cambiar scaffold.json invalida lo que ya se hizo', function () {
    $dir = Prueba::mvp();
    $contador = new PasoContador;
    $comando = new ComandoGraduar([new PasoVerificarOrigen, $contador]);

    (new CommandTester($comando))->execute(['mvp' => $dir]);
    modificarScaffold($dir, function (array &$doc): void {
        $doc['scaffold_version'] = 'v2.0.1';
    });
    (new CommandTester($comando))->execute(['mvp' => $dir]);

    expect($contador->corridas)->toBe(2, 'la fase no se volvió a correr al cambiar scaffold.json');
});

it('un commit nuevo en el MVP invalida lo que ya se hizo y el documento lleva el commit nuevo', function () {
    $dir = Prueba::mvp();
    mvpConGit($dir);
    $contador = new PasoContador;
    $comando = new ComandoGraduar([new PasoVerificarOrigen, $contador]);

    (new CommandTester($comando))->execute(['mvp' => $dir]);
    gitEn($dir, 'commit', '-q', '--allow-empty', '-m', 'dos');
    $nuevo = gitEn($dir, 'rev-parse', 'HEAD');
    (new CommandTester($comando))->execute(['mvp' => $dir]);

    expect($contador->corridas)->toBe(2, 'la fase no se volvió a correr con un commit nuevo')
        ->and(graduacionDe($dir)['mvp_origen']['commit'])->toBe($nuevo, 'el documento quedó con el commit viejo');
})->skip(fn (): bool => ! hayGit(), 'no hay git en este equipo');
```

**Paso 4 — rojo:**
`bash $S/verificar.sh graduar-g1 5 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/IdentidadDeGraduacionTest.php tests/Generador/Graduar/ComandoGraduarTest.php'`
Esperado: FALLA (como mínimo: «dos commits distintos», «cambiar mvp.json…», «cambiar scaffold.json…» y los tres tests nuevos del comando).

**Paso 5 — código, en este orden.**

a) Crear `generador/Graduar/CommitDelMvp.php` con este contenido completo:

```php
<?php

declare(strict_types=1);

namespace Generador\Graduar;

use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;
use Throwable;

/**
 * En qué commit está el MVP.
 *
 * Lo usan dos: la fase que verifica el origen (para anotar de qué commit se
 * graduó) y la identidad de la graduación (para que un commit nuevo invalide
 * lo que se hizo sobre el anterior). Tiene que ser el MISMO cálculo en los
 * dos lados; por eso vive acá y no dentro de una fase.
 */
final class CommitDelMvp
{
    /** El sha de HEAD del MVP, o `null` si el repo no está en git (o no hay git). */
    public static function en(string $raiz): ?string
    {
        $git = (new ExecutableFinder)->find('git');
        if ($git === null) {
            return null;
        }

        try {
            $proceso = new Process([$git, '-C', $raiz, 'rev-parse', 'HEAD'], null, null, null, 30);
            $proceso->run();
            $salida = trim($proceso->getOutput());

            return $proceso->isSuccessful() && $salida !== '' ? $salida : null;
        } catch (Throwable) {
            return null;
        }
    }
}
```

b) En `generador/Graduar/PasoVerificarOrigen.php`:
- Cambiar `'commit' => self::commitEn($origen->raiz),` por `'commit' => CommitDelMvp::en($origen->raiz),`.
- BORRAR el método privado `commitEn()` completo, con su docblock (líneas 43-60).
- BORRAR los tres `use` de arriba (`ExecutableFinder`, `Process`, `Throwable`). `CommitDelMvp` está en el mismo namespace y no necesita `use`.

c) En `generador/Graduar/IdentidadDeGraduacion.php`:

- Reemplazar el arreglo inicial `$partes = [ ... ];` (líneas 37-41) por:

```php
        $partes = [
            'raiz:'.$origen->raiz,
            'slug:'.$origen->slug,
            'cliente:'.$origen->cliente,
            // El código del MVP: un commit nuevo es otro origen, aunque
            // mvp.json no haya cambiado.
            'commit:'.(CommitDelMvp::en($origen->raiz) ?? 'sin-git'),
            // Los dos manifiestos, enteros: cualquier campo que cambie
            // (módulos, puertos, plan, versión del scaffold) es otro origen.
            'mvp.json:'.self::sha256De($origen->raiz.'/mvp.json'),
            'scaffold.json:'.self::sha256De($origen->raiz.'/scaffold.json'),
        ];
```

- El resto del método `de()` (versión, e2e, motor, modo, `return`) queda IGUAL.
- Agregar al final de la clase, antes de la llave de cierre:

```php
    /**
     * @throws ErrorDeGraduacion si el archivo no se puede leer
     */
    private static function sha256De(string $ruta): string
    {
        $huella = is_file($ruta) ? hash_file('sha256', $ruta) : false;
        if ($huella === false) {
            throw new ErrorDeGraduacion("no se pudo leer {$ruta}.");
        }

        return $huella;
    }
```

- En el docblock de la clase, reemplazar el último párrafo («La huella junta lo que define…») por:

```
 * La huella junta lo que define a la graduación: el MVP de origen (dónde está,
 * quién es, en qué commit está, el contenido de su mvp.json y de su
 * scaffold.json, y qué evidencia aprobó), el motor de destino y el modo. Si
 * cualquiera cambia, la huella cambia y el estado anterior deja de contar.
```

- Agregar `@throws ErrorDeGraduacion si un manifiesto del MVP no se puede leer` al docblock de `de()`.

**Paso 6 — verde:**
`bash $S/verificar.sh graduar-g1 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/IdentidadDeGraduacionTest.php tests/Generador/Graduar/ComandoGraduarTest.php'`
Esperado: salida 0, 0 fallos (con git instalado, 0 saltados).

**Paso 7 — commit:**
`git add generador/Graduar/CommitDelMvp.php tests/Generador/Graduar/IdentidadDeGraduacionTest.php`
`git commit --only -m "fix(graduar): la huella lleva el commit y los manifiestos del MVP" -- generador/Graduar/CommitDelMvp.php generador/Graduar/IdentidadDeGraduacion.php generador/Graduar/PasoVerificarOrigen.php tests/Generador/Graduar/IdentidadDeGraduacionTest.php tests/Generador/Graduar/ComandoGraduarTest.php tests/Generador/Graduar/ayudas.php`

**Criterios de aceptación:**
- `IdentidadDeGraduacion::de` produce huellas distintas para el mismo MVP en dos commits, con `mvp.json` cambiado sin tocar `version`, y con `scaffold.json` cambiado.
- Con `PasoContador`, `corridas === 2` en los tres casos nuevos del comando.
- `mvp_origen.commit` del documento es el HEAD nuevo.
- `PasoVerificarOrigen` ya no contiene `commitEn` ni importa `Process`.
- El test existente `'al reanudar, la fase que ya salió bien no se vuelve a correr'` sigue en verde (`corridas === 1`).

## Tarea 6 — [REPETIDO 4] La lista de fases se valida antes de escribir nada en el MVP

**Archivos:** `tests/Generador/Graduar/ComandoGraduarTest.php`, `tests/Generador/Graduar/CorredorDeFasesTest.php`, `generador/Consola/ComandoGraduar.php`.

**Paso 1 — tests.**

a) En `tests/Generador/Graduar/ComandoGraduarTest.php`, REEMPLAZAR el test completo `'una lista de fases que no sirve se avisa y no se gradúa'` (líneas 284-293) por estos dos:

```php
it('una lista de fases que no sirve se avisa y no se gradúa ni escribe en el MVP', function () {
    $dir = Prueba::mvp();
    $comando = new ComandoGraduar([new FalsoPaso('Contador')]);

    $tester = new CommandTester($comando);
    $tester->execute(['mvp' => $dir]);

    expect($tester->getStatusCode())->toBe(1)
        ->and($tester->getDisplay())->toContain('Contador')
        ->and(is_dir($dir.'/graduacion'))->toBeFalse('escribió en el MVP con una lista de fases inválida');
});

it('dos fases con el mismo nombre se avisan y no se escribe en el MVP', function () {
    $dir = Prueba::mvp();
    $comando = new ComandoGraduar([new FalsoPaso('contador'), new FalsoPaso('contador')]);

    $tester = new CommandTester($comando);
    $tester->execute(['mvp' => $dir]);

    expect($tester->getStatusCode())->toBe(1)
        ->and($tester->getDisplay())->toContain('contador')
        ->and(is_dir($dir.'/graduacion'))->toBeFalse('escribió en el MVP con fases duplicadas');
});
```

b) En `tests/Generador/Graduar/CorredorDeFasesTest.php`:
- BORRAR el test completo `'una lista inválida se rechaza antes de tocar el estado'` (líneas 36-43). Lo pide la revisión 2: no prueba nada, y lo reemplazan los dos tests de arriba.
- BORRAR la línea `use Generador\Graduar\EstadoDeGraduacion;` (línea 7), que queda sin uso.
- No tocar los otros tres tests.

**Paso 2 — rojo:**
`bash $S/verificar.sh graduar-g1 6 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/ComandoGraduarTest.php tests/Generador/Graduar/CorredorDeFasesTest.php'`
Esperado: FALLA (los dos tests nuevos, con «escribió en el MVP…»).

**Paso 3 — código.** En `generador/Consola/ComandoGraduar.php`:

a) En `execute()`, inmediatamente DESPUÉS del bloque

```php
        $opciones = $this->opciones($input, $err);
        if ($opciones === null) {
            return self::INVALID;
        }
```

y ANTES de `$raiz = $this->raizDelMvp($input, $err);`, insertar:

```php
        // La lista de fases también se mira antes de tocar nada: el corredor
        // valida los nombres al construirse, y con una lista que no sirve no se
        // crea ni el directorio de graduación en el repo del MVP.
        try {
            $corredor = new CorredorDeFases($this->pasos);
        } catch (ErrorDeGraduacion $e) {
            $err->writeln('<error>✘ '.$e->getMessage().'</error>');

            return Command::FAILURE;
        }
```

b) En `execute()`, cambiar la línea
`$corrida = $this->correrFases($origen, $dirGraduacion, $opciones, $err);`
por
`$corrida = $this->correrFases($corredor, $origen, $dirGraduacion, $opciones, $err);`

c) Reemplazar el método `correrFases()` COMPLETO (firma y cuerpo, líneas 136-150; el docblock se conserva) por:

```php
    private function correrFases(CorredorDeFases $corredor, OrigenMvp $origen, string $dirGraduacion, array $opciones, OutputInterface $err): ?array
    {
        try {
            $identidad = IdentidadDeGraduacion::de($origen, $opciones['motor'], $opciones['modo']);
            $estado = EstadoDeGraduacion::cargar($dirGraduacion, $identidad);
            $ctx = new ContextoDeGraduacion($origen, $dirGraduacion, $opciones['motor'], $opciones['modo'], $estado);

            return $corredor->correr($ctx, $estado);
        } catch (ErrorDeGraduacion $e) {
            $err->writeln('<error>✘ '.$e->getMessage().'</error>');

            return null;
        }
    }
```

Después de este cambio, `new CorredorDeFases(` debe aparecer UNA sola vez en el archivo, dentro de `execute()` y antes de `$this->preparar(`. No mover la validación al constructor de `ComandoGraduar`: un `throw` ahí rompería el registro de todos los comandos en `Aplicacion.php`.

**Paso 4 — verde:**
`bash $S/verificar.sh graduar-g1 6 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/ComandoGraduarTest.php tests/Generador/Graduar/CorredorDeFasesTest.php'`
Esperado: salida 0, 0 fallos.

**Paso 5 — commit:** `git commit --only -m "fix(graduar): la lista de fases se valida antes de escribir en el MVP" -- generador/Consola/ComandoGraduar.php tests/Generador/Graduar/ComandoGraduarTest.php tests/Generador/Graduar/CorredorDeFasesTest.php`

**Criterios de aceptación:**
- Con una lista de fases de nombre inválido o duplicado: código 1, el mensaje nombra la fase y `graduacion/` NO existe en el MVP.
- En `ComandoGraduar.php` el `new CorredorDeFases` está antes de `preparar()`.
- `IdentidadDeGraduacion::de` queda dentro del `try`.

## Tarea 7 — [revisión 2, ítem 3] El rechazo se escribe aunque el slug o el cliente del MVP no sirvan

**Archivos:** `tests/Generador/Graduar/ComandoGraduarTest.php`, `generador/Graduar/DocumentoDeGraduacion.php`.

**Paso 1 — tests.** En `tests/Generador/Graduar/ComandoGraduarTest.php`:

a) Agregar a los `use` de arriba, en orden alfabético (después de `ContextoDeGraduacion`): `use Generador\Graduar\DocumentoDeGraduacion;`

b) Insertar estos tres tests inmediatamente DESPUÉS del test `'un MVP que no es del scaffold no se gradúa'`:

```php
it('un MVP con un slug que no sirve deja el rechazo escrito, sin el slug', function () {
    $dir = Prueba::mvpModificado(function (array &$doc): void {
        $doc['slug'] = 'Taller-Perez';
    });

    $proceso = binarioGraduar($dir);

    expect($proceso->getExitCode())->toBe(1, $proceso->getErrorOutput())
        ->and(is_file($dir.'/graduacion/'.GraduacionJson::ARCHIVO))->toBeTrue('no se escribió el rechazo: '.$proceso->getErrorOutput());

    $doc = graduacionDe($dir);

    expect($doc['estado'])->toBe('rechazado')
        ->and($doc['motivo'])->toContain('slug')
        ->and($doc)->not->toHaveKey('slug')
        ->and($doc['cliente'])->toBe('taller-perez');
});

it('un MVP con un cliente que no sirve deja el rechazo escrito, sin el cliente', function () {
    $dir = Prueba::mvpModificado(function (array &$doc): void {
        $doc['cliente'] = 'Taller Perez';
    });

    $proceso = binarioGraduar($dir);

    expect($proceso->getExitCode())->toBe(1, $proceso->getErrorOutput())
        ->and(is_file($dir.'/graduacion/'.GraduacionJson::ARCHIVO))->toBeTrue('no se escribió el rechazo: '.$proceso->getErrorOutput());

    $doc = graduacionDe($dir);

    expect($doc['estado'])->toBe('rechazado')
        ->and($doc['motivo'])->toContain('cliente')
        ->and($doc)->not->toHaveKey('cliente')
        ->and($doc['slug'])->toBe('taller-perez');
});

it('con un slug que no sirve no se inventa la imagen a partir de él', function () {
    $doc = DocumentoDeGraduacion::armar(['slug' => 'Taller-Perez', 'cliente' => 'taller-perez'], [], 'rechazado', 'mvp.json.slug inválido');

    expect($doc)->not->toHaveKey('slug')
        ->and($doc)->not->toHaveKey('imagen')
        ->and($doc['cliente'])->toBe('taller-perez')
        ->and(GraduacionJson::validar($doc))->toBe([]);
});
```

**Paso 2 — rojo:**
`bash $S/verificar.sh graduar-g1 7 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/ComandoGraduarTest.php'`
Esperado: FALLA (los tres tests nuevos).

**Paso 3 — código.** En `generador/Graduar/DocumentoDeGraduacion.php`:

a) Reemplazar las líneas 38-39

```php
        $slug = self::texto($mvp['slug'] ?? null);
        $cliente = self::texto($mvp['cliente'] ?? null);
```

por

```php
        // Sólo se copian si son slugs: con un `slug: "Taller-Perez"` el origen
        // se rechaza, y un rechazo que lleva ese slug no pasa el contrato y no
        // se podría escribir. Tampoco se deriva la imagen de un slug que no sirve.
        $slug = self::slug($mvp['slug'] ?? null);
        $cliente = self::slug($mvp['cliente'] ?? null);
```

b) Agregar este método privado justo ANTES de `private static function texto(`:

```php
    private static function slug(mixed $valor): ?string
    {
        return is_string($valor) && ValidadorDeGraduacion::esSlug($valor) ? $valor : null;
    }
```

Nada más cambia: el bloque `imagen` (líneas 49-54) queda igual, porque su `elseif ($slug !== null)` ya no se cumple con un slug inválido. `texto()` se conserva (lo usan `imagen` y `base_licitud`).

**Paso 4 — verde:**
`bash $S/verificar.sh graduar-g1 7 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Graduar/ComandoGraduarTest.php'`
Esperado: salida 0, 0 fallos.

**Paso 5 — commit:** `git commit --only -m "fix(graduar): el rechazo se escribe aunque el slug del MVP no sirva" -- generador/Graduar/DocumentoDeGraduacion.php tests/Generador/Graduar/ComandoGraduarTest.php`

**Criterios de aceptación:**
- Con `slug` o `cliente` inválido en `mvp.json`: código 1, existe `graduacion/graduacion.json` con `estado: rechazado`, `motivo` que contiene `slug` (o `cliente`) y sin esa clave.
- Con slug inválido y sin `imagen` en el MVP, el documento no trae `imagen`.

## Tarea final

Correr en serie, en este orden:

1. `bash $S/verificar.sh graduar-g1 final 'php -d memory_limit=2G vendor/bin/pest tests/Generador && node --test schemas/test/*.test.mjs && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
   - Esperado: salida 0; Pest sin fallos, PHPStan `[OK] No errors`, Pint `passed`.
   - Si `verificacion.txt` ya tiene un `final` verde con una cadena distinta de esta, repetir TAMBIÉN esa cadena exacta: la compuerta exige que el último resultado de cada cadena sea verde.
   - Los fallos conocidos y ajenos (`ComandoNewTest` por `edgesOut` de npm, `HeadlessRebuildOutboxSkipLockedTest`) se repiten una vez y se anotan en `reporte.md`.
2. `bash $S/verificar.sh graduar-g1 final 'red-team-fuzzer .'` — esperado: 0 ALTO.
3. `bash $S/verificar.sh graduar-g1 final 'universal-pattern-detector --with-semgrep .'` — esperado: sin hallazgos ALTO. Los BAJO se anotan y no se siguen.
4. `ElGeneradorNoViajaNiContaminaTest` y `LosTestsDelGeneradorNoViajanTest` van dentro de la suite del punto 1 y deben quedar en verde. `CommitDelMvp.php` está bajo `generador/Graduar/`, ya cubierto.
5. Comprobación de los tres repetidos (`reporte.md` debe citar la salida):
   - `git grep -n "identidad'\] !== null" -- generador/Graduar/EstadoDeGraduacion.php` → sin resultados.
   - `git grep -n "commitEn" -- generador` → sin resultados.
   - `git grep -c "new CorredorDeFases" -- generador/Consola/ComandoGraduar.php` → `generador/Consola/ComandoGraduar.php:1`.
6. Cuatro commits locales nuevos (uno por tarea, 4 a 7), en español, sin atribución a IA. Sin push.

## Cambios al plan

- **Ningún criterio de aceptación de las Tareas 1-3 cambia.** Se agregan las Tareas 4-7, una por ítem de la revisión 2.
- **Contrato:** `EstadoDeGraduacion::cargar()` exige `IdentidadDeGraduacion` (consecuencia de la revisión 1, aceptada en la 2). Los planes de G2-G4 deben usar esa firma.
- **Clase nueva `CommitDelMvp`:** el plan anterior dejaba el `git rev-parse HEAD` dentro de `PasoVerificarOrigen`. Se extrae para que la identidad y la fase usen el mismo cálculo (ítem 2).
- **Se elimina un test** (`CorredorDeFasesTest.php:36-43`) a pedido expreso de la revisión 2. Su intención queda cubierta por los dos tests nuevos del comando en la Tarea 6.
- **Comando `final`:** incluye `node --test schemas/test/*.test.mjs`, el superconjunto que la revisión 2 aceptó.
- **Instrucción distinta en los repetidos:**
  - Ítem 1: ahora trae el reemplazo literal de la línea y un dataset de 5 formas de identidad.
  - Ítem 2: trae el arreglo `$partes` exacto y un test con repo git real.
  - Ítem 4: fija el punto de inserción exacto en `execute()` y el método `correrFases` completo.

## Fuera de alcance

- Copia de datos, anonimización, compuerta (Pest/Playwright/registro/WCAG), cifrado age y aprobación del cliente (G2-G4); MariaDB (G5); MVPs Supabase-puro (v2).
- `ComandoUpgrade`, `ComandoEvidence` y el CI generado (dev-8d).
- `composer.json`, `composer.lock`, `package.json`: no se agregan dependencias.
- `OrigenMvp.php`, `GraduacionJson.php`, `ValidadorDeGraduacion.php`, `Caminos.php`, `EscrituraSegura.php`, `CorredorDeFases.php`, `schemas/graduacion/v1.schema.json`, `schemas/test/**` y el fixture `tests/Generador/fixtures/mvp-minimo/**`: no se modifican.
- Detectar un árbol git sucio en el MVP (cambios sin commit fuera de los dos manifiestos): no lo pide la revisión; queda para el carril de la compuerta.
- Partir `ValidadorDeGraduacion.php` (hallazgo BAJO de 390 líneas): no bloquea.
- Push, merge o PR.

PLAN_LISTO
