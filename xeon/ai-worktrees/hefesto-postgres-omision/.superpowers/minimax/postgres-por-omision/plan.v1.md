# Plan postgres-por-omision — Hefesto genera en PostgreSQL por omisión; MariaDB queda como escape explícito (`--db=mariadb`)

Worktree `~/ai-worktrees/hefesto-postgres-omision` · rama `feature/postgres-por-omision` · base `origin/develop` (a62d497).
Decisión: D1 de César (28-nov), `~/ai-worktrees/hefesto-graduar/docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` §0:
«motor por omisión **Postgres**; MariaDB opcional». Entidad: Hefesto.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Diagnóstico

Leído en `origin/develop` (a62d497). **El motor por omisión sigue siendo MariaDB en nueve lugares:**

| # | Archivo:línea | Qué fija hoy |
|---|---|---|
| 1 | `generador/Manifiesto/Manifiesto.php:40` | parámetro `string $db = self::DB_MARIADB` del constructor |
| 2 | `generador/Manifiesto/Manifiesto.php:91` | `$db = $datos['db'] ?? self::DB_MARIADB;` (un `scaffold.json` sin `db`) |
| 3 | `generador/Manifiesto/Manifiesto.php:94` | motor de relleno cuando `db` es inválido (`:21` además comenta «el primero es el de por omisión») |
| 4 | `generador/Consola/ComandoNew.php:466` | `'db' => … : Manifiesto::DB_MARIADB` (flags sueltos); textos en `:39`, `:57`, `:124` |
| 5 | `generador/Consola/Asistente.php:66-69` | la pregunta del motor preselecciona `Manifiesto::DB_MARIADB` y lo rotula «por omisión» |
| 6 | `generador/Manifiesto/Esquema.php:29` | `'default' => Manifiesto::DB_MARIADB` → dorado `presets/esquema.json:45` |
| 7 | `generador/Consola/ComandoProvision.php:52` | `--db` con valor por omisión `Manifiesto::DB_MARIADB` (decide el dump del respaldo, `:122-124`) |
| 8 | `generador/Arquitectura/MotorDeRecomendacion.php:238-245` | `auto` ⇒ `mariadb` salvo escala alta o datos analíticos; motivo «MariaDB 11.8: motor por omisión…»; `:116` |
| 9 | `agent-harness/cli_anything_hefesto/cli.py:317` | `provision --db` con `default="mariadb"`, que `:495` siempre reenvía |

Documentación que lo repite: `README.md:26,36-38,253`, `CLAUDE.md:359`, `agent-harness/SKILL.md:62-66,110`,
`presets/completo/preset.json:4`.

**Lo que NO es un valor por omisión de producto (no se toca):**

- **El árbol base del scaffold es MariaDB** (`docker-compose.yml`, `docker-compose.prod.yml`, `.env.example:90-92`,
  `.github/workflows/ci.yml`, `docker/mariadb-init/`). PostgreSQL se obtiene transformando ese árbol con
  `tools/aplicar-motor-db.php`, que `presets/completo/Preset.php:108-124` agrega al plan **solo si**
  `$proyecto->db === 'postgres'`; la herramienta reescribe los dos compose, el CI, `docker/postgres-init`, `.env`,
  `.env.example` (`tools/aplicar-motor-db.php:305-313`) y `tools/dev/test-aislado.sh` (`:319-324`), y ya está cubierta
  por `tests/Generador/MotorPostgresTest.php`. Este plan **cambia qué motor se elige cuando nadie elige**, no el
  árbol base: con el cambio, un `new` sin `--db` pasa por esa herramienta y el proyecto nace con `.env.example`,
  compose y CI en PostgreSQL.
- `generador/Operaciones/Proyecto.php:26` (`public string $db = 'mariadb'`): es el motor **del árbol base**, el valor
  de un `Proyecto` al que nadie le aplicó la herramienta. Lo usan `ComandoAdd.php:123-131` (sobre un proyecto **ya
  generado**, sin motor: no debe ganar el paso de cambio de motor), `Resumen.php:28` y 17 archivos de test. Cambiarlo
  haría que `scaffold add` intentara convertir a PostgreSQL un proyecto existente. `ComandoNew.php:203` siempre pasa
  `db: $manifiesto->db`. **No se toca.**
- `.github/workflows/generador.yml:45-54,186` ya genera una vez por motor con `--db="$MOTOR"` explícito: no cambia.

**Entidad.** `generador/Manifiesto/Entidad.php:13-16` tiene un solo caso, `Hefesto`. La entidad `muni` (Graneros)
**no existe en `origin/develop`**: vive en la rama local `feature/a0-entidad-muni` (`case Muni = 'muni';` en
`Entidad.php:17`, con `match` sin `default` en `titulo()` y `tipoDeOrganizacion()`). Para no romper a Graneros cuando
esa rama entre, el motor por omisión **no puede ser una constante global**: tiene que resolverlo la entidad, con un
`match` sin `default` (al sumar `Muni`, PHPStan nivel 8 y el test de la Tarea 1 obligan a escribir su motor, que es
`mariadb`). La entidad llega al manifiesto por `--shared` (`ComandoNew.php:447-450,463`), por `entidad` de
`scaffold.json` (`Manifiesto.php:77-80`) o por el asistente (`Asistente.php:40-45`); con `--desde`, `--shared` puede
**pisar** la del archivo (`Manifiesto.php:163-165`), así que un motor heredado tiene que volver a derivarse de la
entidad final.

**Proyectos existentes.** Un proyecto generado guarda `scaffold.json` con `db` explícito
(`Meta.php:54-59` escribe `Manifiesto::toArray()`, que siempre incluye `db`, `Manifiesto.php:252`): regenerar desde ese
archivo no cambia de motor. Dos huecos reales:

1. Un `scaffold.json` **sin** `db` (escrito a mano, o anterior a la clave) pasado a `new --desde` cambiaría de MariaDB a
   PostgreSQL **en silencio**. Tiene que avisarlo.
2. `scaffold provision <slug>` no mira el proyecto: sin `--db`, un operador que hoy lo corre para un sistema MariaDB ya
   desplegado obtendría la entrada de respaldo con `motor: postgres` y `variable_clave: POSTGRES_PASSWORD`
   (`ComandoProvision.php:200-202`), es decir **respaldos que fallan sin que nadie lo note**. Tiene que poder leer el
   motor del proyecto y avisar cuando lo supone.

**Tests y dorados que fijan MariaDB por omisión** (se actualizan; el resto de la suite usa `new Proyecto(...)` sin `db`
y no cambia):

- `tests/Generador/Nucleo/ManifiestoTest.php:15-29` (defaults, hoy no mira `db`).
- `tests/Generador/Nucleo/AsistenteTest.php:162-172` («se pregunta con mariadb por defecto», orden `['mariadb','postgres']`).
- `tests/Generador/Nucleo/ArquitectoTest.php:19` (título), `:33` (`'db' => 'mariadb'`), `:272` (`new --dry-run --json`).
- `tests/Generador/Nucleo/ProvisionTest.php:24-38` (dump `motor: mariadb` sin `--db`).
- `tests/Generador/Nucleo/ComandoNewTest.php:342-393` (generación real: `8902:3306"` en `:383`).
- `tests/Generador/Nucleo/EsquemaTest.php:16-20` contra el dorado `presets/esquema.json`.
- `agent-harness/tests/test_cli_anything.py:43` (`recomendacion.db == "mariadb"`).

`new Manifiesto(` no se usa fuera de `Manifiesto::desdeArray` (`Manifiesto.php:118`): el parámetro `$db` puede quedar
sin valor por omisión.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es mover una decisión (el motor cuando nadie elige) de cuatro
  constantes repetidas a **un método del enum que ya existe** (`Entidad::motorPorOmision()`), con un `match` exhaustivo.
  Una **Strategy** por entidad sería una jerarquía para devolver una cadena; un **Factory Method** de manifiestos no
  agrega nada sobre `Manifiesto::desdeArray`, que ya es el único punto de construcción. `Manifiesto::con()` es un
  «wither» de un objeto de valor inmutable, no un Builder. Olor que se quita: *Duplicate Code* / *Shotgun Surgery* (el
  mismo `DB_MARIADB` en `Manifiesto`, `ComandoNew`, `Asistente`, `Esquema`, `ComandoProvision`).

## Contrato (nombres y textos exactos)

### `Generador\Manifiesto\Entidad`

```php
/** Motor de base de datos de un proyecto NUEVO de la entidad cuando nadie lo elige (D1, 28-nov). */
public function motorPorOmision(): string
{
    return match ($this) {
        self::Hefesto => Manifiesto::DB_POSTGRES,
    };
}
```

Sin brazo `default`. Docblock de la clase: una línea que diga que al sumar `Muni` su motor por omisión es
`Manifiesto::DB_MARIADB` (Graneros despliega en MariaDB) y que el `match` sin `default` obliga a escribirlo.

### `Generador\Manifiesto\Manifiesto`

- `:21-22`: `MOTORES_DB` **no cambia de orden** (`[mariadb, postgres]`; lo usa el texto de error de `:93` y de
  `ComandoProvision.php:120`). El comentario pasa a: «Motores que el generador sabe cablear. El de por omisión lo decide
  la entidad (`Entidad::motorPorOmision()`), no el orden de esta lista.»
- Constructor (`:31-41`): `public string $db` **sin** valor por omisión y, después, un parámetro nuevo
  `public bool $dbPorOmision = false` («true si nadie eligió el motor y lo puso la entidad»).
- `desdeArray` (`:91-95`):
  ```php
  $dbDeclarado = ($datos['db'] ?? null) !== null;
  $db = $dbDeclarado ? $datos['db'] : ($entidad?->motorPorOmision() ?? self::MOTORES_DB[0]);
  if (! is_string($db) || ! in_array($db, self::MOTORES_DB, true)) {
      $errores[] = /* el mismo texto de hoy, sin cambios */;
      $db = self::MOTORES_DB[0];
  }
  ```
  (`db: null` equivale a no declararlo, como hoy; con entidad inválida ya hay un error y se lanza igual). El `return`
  (`:118`) pasa `$db, ! $dbDeclarado`.
- Método nuevo:
  ```php
  /**
   * Copia con campos cambiados. Si el motor lo había puesto la entidad y no se cambia acá, se vuelve
   * a derivar de la entidad final (que `$cambios` puede haber cambiado) y sigue contando como heredado.
   *
   * @param array<string, mixed> $cambios
   */
  public function con(array $cambios): self
  {
      $datos = $cambios + $this->toArray();
      if ($this->dbPorOmision && ($cambios['db'] ?? null) === null) {
          unset($datos['db']);
      }

      return self::desdeArray($datos);
  }
  ```
- `conFlags` (`:152-191`): justo antes del `return`, la misma regla — si `$this->dbPorOmision` y `$flags['db']` no es
  string, `unset($datos['db'])`. Un `--db` explícito sigue pisando y avisando como hoy (`:169-171`).
- `toArray` (`:244-258`) **no cambia**: `db` siempre explícito (es lo que protege a los proyectos ya generados).

### `Generador\Manifiesto\Esquema` (`:29`) y el dorado `presets/esquema.json`

`'db'` deja de tener `default` (JSON Schema no expresa «depende de `entidad`») y su descripción pasa a:
`'Motor de base de datos. Si falta, lo decide la entidad ('.implode(', ', array_map(fn (Entidad $e) => "{$e->value}: {$e->motorPorOmision()}", Entidad::cases())).'). VECTOR nativo sólo con mariadb.'`
→ hoy: `Motor de base de datos. Si falta, lo decide la entidad (hefesto: postgres). VECTOR nativo sólo con mariadb.`
El dorado se regenera con `php bin/scaffold esquema --escribir` (nunca a mano).

### `Generador\Consola\ComandoNew`

- `AYUDA`: `:39` → `[--frontend=livewire|inertia-react] [--db=postgres|mariadb]`; `:51` →
  `scaffold new Registro --shared=hefesto --db=mariadb --no-up`; `:57` →
  `--db elige el motor: postgres por omisión en Hefesto; --db=mariadb usa MariaDB (VECTOR nativo sólo con mariadb).`
- `:124`: descripción `'Motor de base de datos: postgres (por omisión en hefesto) | mariadb'`. La opción **sigue sin valor
  por omisión** de Symfony (así se distingue «no lo pasó»).
- `:466`: `'db' => is_string($input->getOption('db')) ? $input->getOption('db') : null,`.
- `:175`, `:513` y `:590`: `Manifiesto::desdeArray([...] + $manifiesto->toArray())` pasa a `$manifiesto->con([...])`
  (conserva `dbPorOmision`).
- `generar()` (`:214`): la línea queda
  `"   Base    : {$manifiesto->db}".($manifiesto->dbPorOmision ? "  (por omisión de {$manifiesto->entidad->value}; se cambia con --db)" : '')`.
- `imprimirResumenJson` (`:267-283`): clave nueva `'db_por_omision' => $manifiesto->dbPorOmision`, inmediatamente
  después de `'db'`.
- `manifiestoDesdeArchivo` (`:478-520`): después de `conFlags` (`:509`) y **antes** del `foreach` de avisos, si
  `$manifiesto->dbPorOmision`, se agrega este aviso (texto exacto, una línea):
  `{$ruta} no declara «db»: se usa {$manifiesto->db}, el motor por omisión de {$manifiesto->entidad->value}. Si el manifiesto es anterior a este cambio y el proyecto era MariaDB, agregale "db": "mariadb" o pasá --db=mariadb.`
  Sale por el mismo `<comment>⚠  …</comment>` de `:515-517`.

### `Generador\Consola\Asistente` (`:63-71`)

```php
$motorPorOmision = Entidad::from($entidad)->motorPorOmision();
$motores = [
    Manifiesto::DB_POSTGRES => 'PostgreSQL 17',
    Manifiesto::DB_MARIADB => 'MariaDB 11 (VECTOR nativo para búsqueda semántica)',
];
$motores[$motorPorOmision] .= " — por omisión en {$entidad}";
// El de por omisión se ofrece primero; después el resto, en el orden de arriba.
$motores = [$motorPorOmision => $motores[$motorPorOmision]] + $motores;
$db = $this->preguntas->elegir('Motor de base de datos', $motores, $motorPorOmision, /* la ayuda de hoy, sin cambios */);
```

### `Generador\Consola\ComandoProvision`

- `:52`: `--db` **sin** valor por omisión; descripción
  `'Motor de la base (postgres | mariadb): decide el dump del respaldo. Sin --db se usa el del proyecto (--proyecto) o postgres'`.
- Opción nueva `--proyecto` (`VALUE_REQUIRED`):
  `'Ruta de un proyecto ya generado: el motor se lee de su scaffold.json (un proyecto existente conserva el suyo)'`.
- Método privado nuevo `motor(InputInterface $input): array` → `array{0: string, 1: string}` = `[motor, origen]`, con
  `origen` ∈ `opcion` | `proyecto` | `omision`; reemplaza a `:118-121`. Orden exacto:
  1. `$opcion = $input->getOption('db')`; si es string y no está en `Manifiesto::MOTORES_DB` →
     `ErrorDeUso("--db={$opcion}: tiene que ser ".implode(' o ', Manifiesto::MOTORES_DB).'.')` (el texto de hoy).
  2. Si `--proyecto` es string no vacío: `$dir = ComandoNew::absoluta($proyecto)`.
     - `! is_file($dir.'/'.Meta::ARCHIVO)` → `ErrorDeUso("--proyecto={$proyecto}: no es un proyecto generado (falta .scaffold-meta.json).")`.
     - `$ruta = $dir.'/'.Meta::MANIFIESTO`; si no es archivo regular (`is_link($ruta)` también se rechaza), pesa más
       de 1 MiB o no decodifica a arreglo → `ErrorDeUso("--proyecto={$proyecto}: no tiene un scaffold.json legible.")`.
     - `$delProyecto = $manifiesto['db'] ?? Manifiesto::DB_MARIADB` — **sin la clave, MariaDB**: es un proyecto
       anterior a `--db`, nacido del árbol base. Si no es string de `MOTORES_DB` →
       `ErrorDeUso("--proyecto={$proyecto}: scaffold.json trae un motor desconocido.")` (el valor **no** se repite).
     - `$opcion !== null && $opcion !== $delProyecto` →
       `ErrorDeUso("--db={$opcion} contradice el scaffold.json del proyecto ({$delProyecto}): un proyecto existente conserva su motor.")`.
     - devuelve `[$delProyecto, 'proyecto']`.
  3. `$opcion !== null` → `[$opcion, 'opcion']`.
  4. → `[Entidad::Hefesto->motorPorOmision(), 'omision']` (provision solo arma islas Hefesto: `CUENTA_GITHUB`, `:40`).
- `generarDatos` (`:135-157`): clave nueva `'db_origen' => $origen`, inmediatamente después de `'db'`.
- `generar` (`:180-184`): si `db_origen === 'omision'`, una línea más en el encabezado, **después** de «Nada de esto se
  aplicó…» y antes de la línea de `─`:
  `# Motor: {$motor} por omisión. Si el proyecto ya existe en otro motor, repetir con --db=mariadb o --proyecto=<ruta>.`
  Con `opcion` o `proyecto` esa línea **no** sale. El comando sigue sin conectarse a nada ni imprimir secretos; de
  `scaffold.json` solo se usa el valor de `db` contra la lista blanca.

### `Generador\Arquitectura\MotorDeRecomendacion`

- `:238-239`: `$db = $preferenciaDb !== 'auto' ? $preferenciaDb : ($vectorSearch ? Manifiesto::DB_MARIADB : Entidad::Hefesto->motorPorOmision());`
  (el recomendador solo admite `hefesto`, `:294-296`). `:240-242` (cascarón E ⇒ `postgres`) no cambia.
- `:243-245`: motivos `'MariaDB 11.8: soporte VECTOR nativo integrado en el scaffold.'` /
  `'PostgreSQL 17: motor por omisión de Hefesto.'`.
- `:116`: `'Motor de base de datos (auto: postgres; mariadb si se pide búsqueda vectorial, por su VECTOR nativo).'`.
- `--db=mariadb` explícito sigue dando `mariadb` (escape).

### `agent-harness`

- `cli.py:317`: `p_prov.add_argument("--db", default=None, help="postgres|mariadb (sin él decide scaffold provision)")` y
  `p_prov.add_argument("--proyecto", help="Proyecto ya generado: el motor se lee de su scaffold.json")`.
- `cli.py:489-496`: `--db=` y `--proyecto=` se agregan a `args` **solo si** vienen (`if ns.db:` / `if ns.proyecto:`),
  siempre como elementos de la lista (nunca cadena de shell).
- `SKILL.md:62-66`: la columna «Recommended `--db`» pasa a `postgres` en las tres filas (`mariadb` solo con búsqueda
  vectorial); `:110` → `--db=postgres`.

## Preparación (no se commitea)

- `vendor/` ya está en el worktree (copia de `~/ai-worktrees/hefesto-ci-guardia-token/vendor`, mismo `composer.lock`).
  No correr `composer install` ni `composer update`. No hace falta `node_modules`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>`, **sin anidar** (una sola `carga-segura` por comando).
- Antes de tocar: `/home/cesar/Dev/scripts/sesion estado .`. Commits: `git commit --only -- <rutas>`.
- Regla del repo (`tests/Generador/NingunCandadoUsaToContainConMensajeTest.php`): nunca `->not->toContain($aguja, $mensaje)`;
  para negar con mensaje, `expect(str_contains($x, $aguja))->toBeFalse($mensaje)`.

## Tarea 1 — La entidad decide el motor: `Entidad::motorPorOmision()`, `Manifiesto` y el esquema

Archivos: `generador/Manifiesto/Entidad.php`, `Manifiesto.php`, `Esquema.php`, `presets/esquema.json` (regenerado),
`tests/Generador/Nucleo/ManifiestoTest.php`, test nuevo.

Test nuevo `tests/Generador/Nucleo/MotorPorOmisionTest.php` (completo):

```php
<?php

declare(strict_types=1);

use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\ErrorDeManifiesto;
use Generador\Manifiesto\Esquema;
use Generador\Manifiesto\Manifiesto;
use Generador\Registro\Registro;

/**
 * D1 (César, 28-nov): Hefesto genera en PostgreSQL cuando nadie elige motor; MariaDB es un
 * escape explícito. El motor por omisión lo decide la ENTIDAD: Graneros (`muni`) conserva
 * MariaDB cuando su caso entre al enum.
 */
const MOTOR_POR_OMISION_DE_CADA_ENTIDAD = ['hefesto' => 'postgres', 'muni' => 'mariadb'];

it('cada entidad tiene escrito su motor por omisión y hefesto es postgres', function () {
    foreach (Entidad::cases() as $entidad) {
        expect(array_key_exists($entidad->value, MOTOR_POR_OMISION_DE_CADA_ENTIDAD))
            ->toBeTrue("la entidad «{$entidad->value}» no tiene motor por omisión decidido en este test: escribirlo es una decisión, no un valor heredado")
            ->and($entidad->motorPorOmision())->toBe(MOTOR_POR_OMISION_DE_CADA_ENTIDAD[$entidad->value]);
    }

    expect(Entidad::Hefesto->motorPorOmision())->toBe(Manifiesto::DB_POSTGRES)
        ->and(MOTOR_POR_OMISION_DE_CADA_ENTIDAD['muni'])->toBe(Manifiesto::DB_MARIADB);
});

it('el motor por omisión no se resuelve con un brazo default', function () {
    $metodo = new ReflectionMethod(Entidad::class, 'motorPorOmision');
    $fuente = implode('', array_slice(
        file((string) $metodo->getFileName()),
        $metodo->getStartLine() - 1,
        $metodo->getEndLine() - $metodo->getStartLine() + 1,
    ));

    expect($fuente)->toContain('match ($this)')
        ->and(str_contains($fuente, 'default'))->toBeFalse('con default, una entidad nueva heredaría el motor de otra sin que nadie lo decida');
});

it('un manifiesto hefesto sin db nace en postgres y lo cuenta como heredado', function () {
    $m = Manifiesto::desdeArray(['nombre' => 'Prueba', 'entidad' => 'hefesto']);

    expect($m->db)->toBe('postgres')
        ->and($m->dbPorOmision)->toBeTrue()
        ->and($m->toArray()['db'])->toBe('postgres');
});

it('db null equivale a no declararlo', function () {
    $m = Manifiesto::desdeArray(['nombre' => 'Prueba', 'entidad' => 'hefesto', 'db' => null]);

    expect($m->db)->toBe('postgres')->and($m->dbPorOmision)->toBeTrue();
});

it('db explícito se respeta en los dos motores y no cuenta como heredado', function (string $motor) {
    $m = Manifiesto::desdeArray(['nombre' => 'Prueba', 'entidad' => 'hefesto', 'db' => $motor]);

    expect($m->db)->toBe($motor)
        ->and($m->dbPorOmision)->toBeFalse()
        ->and($m->toArray()['db'])->toBe($motor);
})->with(['mariadb', 'postgres']);

it('un proyecto existente no cambia de motor: su scaffold.json trae db y regenerar lo conserva', function () {
    // Lo que Meta::escribir deja en el proyecto es toArray(): siempre con db explícito.
    $guardado = Manifiesto::desdeArray(['nombre' => 'Viejo', 'entidad' => 'hefesto', 'db' => 'mariadb'])->toArray();
    $releido = Manifiesto::desdeArray($guardado);

    expect($guardado['db'])->toBe('mariadb')
        ->and($releido->db)->toBe('mariadb')
        ->and($releido->dbPorOmision)->toBeFalse();
});

it('un motor desconocido se rechaza con el mismo mensaje', function (mixed $motor) {
    Manifiesto::desdeArray(['nombre' => 'Prueba', 'entidad' => 'hefesto', 'db' => $motor]);
})->with(['oracle', '', 5, [['postgres']]])->throws(ErrorDeManifiesto::class, 'db: tiene que ser mariadb o postgres');

it('el constructor ya no trae un motor escondido', function () {
    $parametros = [];
    foreach ((new ReflectionClass(Manifiesto::class))->getConstructor()?->getParameters() ?? [] as $parametro) {
        $parametros[$parametro->getName()] = $parametro;
    }

    expect($parametros['db']->isDefaultValueAvailable())->toBeFalse('Manifiesto::__construct conserva un motor por omisión')
        ->and($parametros['dbPorOmision']->getDefaultValue())->toBeFalse();
});

it('con() y conFlags() conservan si el motor fue elegido o heredado', function () {
    $heredado = Manifiesto::desdeArray(['nombre' => 'Prueba', 'entidad' => 'hefesto']);
    $elegido = Manifiesto::desdeArray(['nombre' => 'Prueba', 'entidad' => 'hefesto', 'db' => 'postgres']);

    expect($heredado->con(['nombre' => 'Otro'])->dbPorOmision)->toBeTrue()
        ->and($heredado->con(['nombre' => 'Otro'])->db)->toBe('postgres')
        ->and($heredado->con(['nombre' => 'Otro'])->nombre)->toBe('Otro')
        ->and($heredado->con(['db' => 'mariadb'])->db)->toBe('mariadb')
        ->and($heredado->con(['db' => 'mariadb'])->dbPorOmision)->toBeFalse()
        ->and($elegido->con(['nombre' => 'Otro'])->dbPorOmision)->toBeFalse()
        ->and($elegido->con(['nombre' => 'Otro'])->db)->toBe('postgres');

    [$conPuerto, $avisosPuerto] = $heredado->conFlags(['port' => '8101']);
    [$conMotor, $avisosMotor] = $heredado->conFlags(['db' => 'mariadb']);
    [$mismoMotor] = $elegido->conFlags(['port' => '8101']);

    expect($conPuerto->db)->toBe('postgres')
        ->and($conPuerto->dbPorOmision)->toBeTrue()
        ->and(implode("\n", $avisosPuerto))->toContain('--port')
        ->and(str_contains(implode("\n", $avisosPuerto), '«db»'))->toBeFalse('nadie pasó --db: no hay nada que avisar del motor')
        ->and($conMotor->db)->toBe('mariadb')
        ->and($conMotor->dbPorOmision)->toBeFalse()
        ->and(implode("\n", $avisosMotor))->toContain('--db pisa «db»')
        ->and($mismoMotor->dbPorOmision)->toBeFalse();
});

it('el esquema no promete un motor fijo: lo decide la entidad', function () {
    $db = Esquema::generar(Registro::desdeDirectorio(base_path('presets')))['properties']['db'];

    expect($db['enum'])->toBe(['mariadb', 'postgres'])
        ->and(array_key_exists('default', $db))->toBeFalse('el esquema conserva un default de motor')
        ->and($db['description'])->toBe('Motor de base de datos. Si falta, lo decide la entidad (hefesto: postgres). VECTOR nativo sólo con mariadb.');

    $dorado = json_decode((string) file_get_contents(base_path('presets/esquema.json')), true, flags: JSON_THROW_ON_ERROR);
    expect(array_key_exists('default', $dorado['properties']['db']))->toBeFalse('presets/esquema.json sin regenerar: php bin/scaffold esquema --escribir');
});
```

Dorados y casos existentes que se actualizan:
- `ManifiestoTest.php:15-29`: el caso de defaults gana `->and($m->db)->toBe('postgres')->and($m->dbPorOmision)->toBeTrue()`.
- `ManifiestoTest.php:79-84`: `toHaveKeys` gana `'db'` y `->and($arreglo['db'])->toBe('postgres')`.
- `presets/esquema.json`: regenerado con `php bin/scaffold esquema --escribir` (`EsquemaTest.php:16-20` lo compara byte a byte).

Verificación:
- `bash $S/verificar.sh postgres-por-omision 1 --rojo 'php -r "require \"vendor/autoload.php\"; exit(Generador\\Manifiesto\\Manifiesto::desdeArray([\"nombre\" => \"X\", \"entidad\" => \"hefesto\"])->db === \"postgres\" ? 0 : 1);"'`
  (antes de construir: sale 1 porque `db` es `mariadb`).
- `bash $S/verificar.sh postgres-por-omision 1 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/MotorPorOmisionTest.php'`
  (con el test escrito y sin el código: rojo por `Call to undefined method …::motorPorOmision()`).
- `bash $S/verificar.sh postgres-por-omision 1 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/MotorPorOmisionTest.php tests/Generador/Nucleo/ManifiestoTest.php tests/Generador/Nucleo/EsquemaTest.php'`

## Tarea 2 — `scaffold new` y el asistente: PostgreSQL sin `--db`, MariaDB con `--db=mariadb`, aviso con `--desde`

Archivos: `generador/Consola/ComandoNew.php`, `Asistente.php`, `tests/Generador/Nucleo/ComandoNewTest.php`,
`AsistenteTest.php`, `ArquitectoTest.php` (solo `:272`), test nuevo.

Test nuevo `tests/Generador/Nucleo/NewConMotorPorOmisionTest.php` (completo; todos son `--dry-run`, ninguno copia el árbol):

```php
<?php

declare(strict_types=1);

use Generador\Consola\ComandoNew;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

/**
 * `scaffold new` sin --db genera en PostgreSQL (D1); --db=mariadb es el escape explícito.
 * Un scaffold.json que no declara motor se puede usar, pero avisa: el cambio no es silencioso.
 */
beforeEach(function () {
    $this->raiz = sys_get_temp_dir().'/scaffold-motor-'.bin2hex(random_bytes(4));
    mkdir($this->raiz.'/bin-vacio', 0o755, true);
});

afterEach(function () {
    (new Filesystem)->remove($this->raiz);
});

/** @return array{0: int, 1: string, 2: string} código, stdout, stderr */
function newEnSeco(string $raiz, string ...$args): array
{
    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', ...$args, '--no-up', '--no-git', '--no-assets', '--dry-run'],
        base_path(),
        ['PATH' => $raiz.'/bin-vacio'],
        null,
        120,
    );
    $proceso->run();

    return [(int) $proceso->getExitCode(), $proceso->getOutput(), $proceso->getErrorOutput()];
}

it('sin --db el plan es de PostgreSQL y dice que es el motor por omisión', function () {
    [$codigo, $salida, $errores] = newEnSeco($this->raiz, 'Motor Omitido', $this->raiz, '--shared=hefesto', '--port=8921');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain('Base    : postgres  (por omisión de hefesto; se cambia con --db)')
        ->and($salida)->toContain('tools/aplicar-motor-db.php')
        ->and(is_dir($this->raiz.'/motor-omitido'))->toBeFalse();
});

it('--db=mariadb sigue funcionando: el plan no cambia el motor del árbol base', function () {
    [$codigo, $salida, $errores] = newEnSeco($this->raiz, 'Motor Maria', $this->raiz, '--shared=hefesto', '--port=8921', '--db=mariadb');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain('Base    : mariadb')
        ->and($salida)->toContain('8922:3306')
        ->and(str_contains($salida, 'por omisión de'))->toBeFalse('el motor lo eligió quien generó: no es el de por omisión')
        ->and(str_contains($salida, 'tools/aplicar-motor-db.php'))->toBeFalse('con --db=mariadb no se aplica la herramienta de cambio de motor');
});

it('--db=postgres explícito no se rotula como por omisión', function () {
    [$codigo, $salida, $errores] = newEnSeco($this->raiz, 'Motor Pg', $this->raiz, '--shared=hefesto', '--port=8921', '--db=postgres');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain('Base    : postgres')
        ->and($salida)->toContain('tools/aplicar-motor-db.php')
        ->and(str_contains($salida, 'por omisión de'))->toBeFalse();
});

it('la salida JSON dice el motor y si fue heredado', function (array $extra, string $motor, bool $heredado) {
    [$codigo, $salida, $errores] = newEnSeco($this->raiz, 'Motor Json', $this->raiz, '--shared=hefesto', '--port=8921', '--json', ...$extra);

    expect($codigo)->toBe(0, $errores);
    $json = json_decode($salida, true, flags: JSON_THROW_ON_ERROR);

    expect($json['db'])->toBe($motor)->and($json['db_por_omision'])->toBe($heredado);
})->with([
    'sin --db' => [[], 'postgres', true],
    '--db=mariadb' => [['--db=mariadb'], 'mariadb', false],
    '--db=postgres' => [['--db=postgres'], 'postgres', false],
]);

it('un motor desconocido se rechaza antes de tocar nada', function () {
    [$codigo, , $errores] = newEnSeco($this->raiz, 'Motor Malo', $this->raiz, '--shared=hefesto', '--port=8921', '--db=oracle');

    expect($codigo)->toBe(1)->and($errores)->toContain('db: tiene que ser mariadb o postgres');
});

it('--desde con un manifiesto sin db avisa que usa postgres y cómo conservar MariaDB', function () {
    $manifiesto = $this->raiz.'/scaffold.json';
    file_put_contents($manifiesto, json_encode(['esquema' => 1, 'nombre' => 'Sin Motor', 'entidad' => 'hefesto', 'destino' => $this->raiz]));

    [$codigo, $salida, $errores] = newEnSeco($this->raiz, '--desde='.$manifiesto, '--port=8921');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain($manifiesto.' no declara «db»: se usa postgres, el motor por omisión de hefesto.')
        ->and($salida)->toContain('agregale "db": "mariadb" o pasá --db=mariadb')
        ->and($salida)->toContain('Base    : postgres  (por omisión de hefesto; se cambia con --db)');
});

it('--desde con db declarado lo conserva y no avisa, en los dos motores', function (string $motor) {
    $manifiesto = $this->raiz.'/scaffold.json';
    file_put_contents($manifiesto, json_encode(['esquema' => 1, 'nombre' => 'Con Motor', 'entidad' => 'hefesto', 'destino' => $this->raiz, 'db' => $motor]));

    [$codigo, $salida, $errores] = newEnSeco($this->raiz, '--desde='.$manifiesto, '--port=8921');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain('Base    : '.$motor)
        ->and(str_contains($salida, 'no declara «db»'))->toBeFalse('el manifiesto sí declara el motor')
        ->and(str_contains($salida, 'por omisión de'))->toBeFalse();
})->with(['mariadb', 'postgres']);

it('--desde sin db más --db=mariadb usa MariaDB y avisa que el flag pisa, sin el aviso de motor heredado', function () {
    $manifiesto = $this->raiz.'/scaffold.json';
    file_put_contents($manifiesto, json_encode(['esquema' => 1, 'nombre' => 'Pisa Motor', 'entidad' => 'hefesto', 'destino' => $this->raiz]));

    [$codigo, $salida, $errores] = newEnSeco($this->raiz, '--desde='.$manifiesto, '--port=8921', '--db=mariadb');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain('--db pisa «db»')
        ->and($salida)->toContain('Base    : mariadb')
        ->and(str_contains($salida, 'no declara «db»'))->toBeFalse();
});

it('un nombre posicional sobre --desde no borra que el motor era heredado', function () {
    $manifiesto = $this->raiz.'/scaffold.json';
    file_put_contents($manifiesto, json_encode(['esquema' => 1, 'nombre' => 'Original', 'entidad' => 'hefesto']));

    [$codigo, $salida, $errores] = newEnSeco($this->raiz, 'Renombrado', $this->raiz, '--desde='.$manifiesto, '--port=8921');

    expect($codigo)->toBe(0, $errores)
        ->and($salida)->toContain('Nombre  : Renombrado')
        ->and($salida)->toContain('Base    : postgres  (por omisión de hefesto; se cambia con --db)');
});

it('la ayuda dice que postgres es el motor por omisión y que mariadb se pide', function () {
    expect(ComandoNew::AYUDA)->toContain('[--db=postgres|mariadb]')
        ->and(ComandoNew::AYUDA)->toContain('--db elige el motor: postgres por omisión en Hefesto; --db=mariadb usa MariaDB')
        ->and(str_contains(ComandoNew::AYUDA, 'mariadb por omisión'))->toBeFalse('la ayuda sigue anunciando MariaDB por omisión');
});
```

Dorados y casos existentes que se actualizan:
- `ComandoNewTest.php:342-393` (generación real, grupo `lento`) se convierte en un caso con dataset de **dos**
  generaciones reales: `'sin --db (postgres)' => [[], 'postgres']` y `'--db=mariadb' => [['--db=mariadb'], 'mariadb']`
  (los flags extra se agregan al final de `correrNew(...)`). Todas las comprobaciones de hoy se conservan salvo `:383`,
  que pasa a depender del motor, más estas nuevas (los archivos se releen del destino):
  - postgres: `docker-compose.yml` contiene `8902:5432"`, `image: postgres:17-alpine` y `prueba-generada-app-postgres`,
    y **no** contiene `image: mariadb` ni `8902:3306"`; `docker-compose.prod.yml` contiene `image: postgres:17-alpine`;
    `.env` y `.env.example` contienen la línea `DB_CONNECTION=pgsql` y no `DB_CONNECTION=mariadb`;
    `.github/workflows/ci.yml` contiene `DB_CONNECTION: pgsql`; existe `docker/postgres-init` y no `docker/mariadb-init`;
    `scaffold.json` del proyecto trae `"db": "postgres"`.
  - mariadb: `docker-compose.yml` contiene `8902:3306"` y `image: mariadb:11`, y **no** contiene `image: postgres`;
    `.env.example` contiene `DB_CONNECTION=mariadb`; existe `docker/mariadb-init`; `scaffold.json` trae `"db": "mariadb"`.
  - En los dos: `scaffold.json` del proyecto **siempre** tiene la clave `db` (es lo que evita que el proyecto cambie de
    motor al regenerar) y releerlo con `Manifiesto::desdeArray` da `dbPorOmision === false`.
- `AsistenteTest.php:162-172`: pasa a llamarse «el motor de base de datos se pregunta con postgres por defecto en
  hefesto»; las respuestas fijas usan `'postgres'` en la quinta posición; espera `default === 'postgres'`, opciones
  `['postgres', 'mariadb']` y `$manifiesto->db === 'postgres'`. Caso nuevo al lado: con `'mariadb'` como quinta respuesta,
  `$manifiesto->db === 'mariadb'` y `$manifiesto->dbPorOmision === false` (el asistente siempre declara el motor). Los
  demás casos del archivo (que responden `'mariadb'`, `:80,88,100,113,132`) **no se tocan**: prueban el escape.
- `ArquitectoTest.php:272`: `->and($newJson['db'])->toBe('postgres')->and($newJson['db_por_omision'])->toBeTrue()`.

Verificación:
- `bash $S/verificar.sh postgres-por-omision 2 --rojo 'set -o pipefail; d=$(mktemp -d); php bin/scaffold new "Rojo Motor" "$d" --shared=hefesto --port=35941 --no-up --no-git --no-assets --dry-run --json | jq -e ".db == \"postgres\" and .db_por_omision == true"; rc=$?; rmdir "$d"; exit $rc'`
  (antes de construir: `jq -e` imprime `false` y sale 1 porque `db` es `mariadb`).
- `bash $S/verificar.sh postgres-por-omision 2 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/NewConMotorPorOmisionTest.php'`
- `bash $S/verificar.sh postgres-por-omision 2 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/NewConMotorPorOmisionTest.php tests/Generador/Nucleo/AsistenteTest.php tests/Generador/Nucleo/ArquitectoTest.php tests/Generador/Nucleo/ManifiestoTest.php tests/Generador/Nucleo/MotorPorOmisionTest.php'`
- `bash $S/verificar.sh postgres-por-omision 2 '~/bin/carga-segura pg-omision-t2 -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Nucleo/ComandoNewTest.php'`
  (incluye las dos generaciones reales; el caso de la consola Inertia puede saltarse solo, con su motivo de siempre).

## Tarea 3 — `scaffold provision`: sin `--db` es PostgreSQL y lo dice; `--proyecto` conserva el motor de un proyecto existente

Archivos: `generador/Consola/ComandoProvision.php`, `tests/Generador/Nucleo/ProvisionTest.php`.

Casos en `tests/Generador/Nucleo/ProvisionTest.php` (usa el `correrProvision()` del archivo; los proyectos de prueba se
arman en `sys_get_temp_dir()` y se borran en `finally`). Helper nuevo en el mismo archivo:

```php
/** Un «proyecto generado» mínimo: .scaffold-meta.json y, si se pide, scaffold.json con ese contenido. */
function proyectoParaProvision(?string $scaffoldJson): string
{
    $dir = sys_get_temp_dir().'/provision-proyecto-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    file_put_contents($dir.'/.scaffold-meta.json', "{}\n");
    if ($scaffoldJson !== null) {
        file_put_contents($dir.'/scaffold.json', $scaffoldJson);
    }

    return $dir;
}
```

Casos (argumentos base `['slug' => 'portal', '--uid' => '2101', '--dominio' => 'portal.ejemplo.cl']`):
- **Dorado `:24-38` actualizado** (sin `--db`): la salida contiene
  `{nombre: registrodevisitas-db, contenedor: registrodevisitas-db, motor: postgres, base: sistema, usuario: sistema, variable_clave: POSTGRES_PASSWORD}`,
  `excluir: [/srv/islas/registrodevisitas/datos/postgres]` y la línea exacta
  `# Motor: postgres por omisión. Si el proyecto ya existe en otro motor, repetir con --db=mariadb o --proyecto=<ruta>.`;
  el resto de las comprobaciones de hoy se conserva.
- **Escape:** con `'--db' => 'mariadb'` → `motor: mariadb`, `variable_clave: MARIADB_PASSWORD`, `/datos/mariadb]`, y la
  salida **no** contiene `por omisión`.
- `:40-47` (`--db=postgres`) se conserva y gana: la salida no contiene `por omisión`.
- **JSON** (`'--json' => true`): sin `--db` → `db === 'postgres'`, `motor === 'postgres'`, `db_origen === 'omision'`; con
  `--db=mariadb` → `db === 'mariadb'`, `variable_clave === 'MARIADB_PASSWORD'`, `datadir === 'mariadb'`,
  `db_origen === 'opcion'`.
- **Proyecto existente en MariaDB:** `--proyecto` = `proyectoParaProvision('{"nombre":"X","entidad":"hefesto","db":"mariadb"}')`,
  sin `--db` → código 0, `motor: mariadb`, `variable_clave: MARIADB_PASSWORD`, sin `por omisión`; en JSON
  `db_origen === 'proyecto'`.
- **Proyecto existente anterior a la clave `db`:** `proyectoParaProvision('{"nombre":"X","entidad":"hefesto"}')` →
  `motor: mariadb` (no PostgreSQL).
- **Proyecto existente en PostgreSQL:** `"db":"postgres"` → `motor: postgres`, `db_origen === 'proyecto'`.
- **Contradicción:** proyecto MariaDB + `'--db' => 'postgres'` → código 1 y stderr contiene
  `--db=postgres contradice el scaffold.json del proyecto (mariadb): un proyecto existente conserva su motor.`
  Proyecto MariaDB + `'--db' => 'mariadb'` → código 0.
- **Errores de `--proyecto`** (dataset `[preparación, texto]`, código 1 en todos): un directorio vacío →
  `no es un proyecto generado (falta .scaffold-meta.json)`; `proyectoParaProvision(null)` → `no tiene un scaffold.json legible`;
  `proyectoParaProvision('{roto')` → `no tiene un scaffold.json legible`; `scaffold.json` como **enlace simbólico** a un
  JSON válido fuera del directorio → `no tiene un scaffold.json legible`;
  `proyectoParaProvision('{"db":"oracle-secreto"}')` → `scaffold.json trae un motor desconocido`, y stderr **no** contiene
  `oracle-secreto` (`expect(str_contains($errores, 'oracle-secreto'))->toBeFalse(...)`).
- `:70` (`'motor desconocido' => [['--db' => 'oracle'], '--db=oracle']`) sigue verde sin tocarlo.
- `ArquitectoTest.php:189-200` (`provision --json`) sigue verde sin tocarlo.

Verificación:
- `bash $S/verificar.sh postgres-por-omision 3 --rojo 'set -o pipefail; php bin/scaffold provision portal --uid=2101 --dominio=portal.ejemplo.cl --json | jq -e ".db == \"postgres\" and .db_origen == \"omision\""'`
  (antes de construir: `false`, sale 1: `db` es `mariadb`).
- `bash $S/verificar.sh postgres-por-omision 3 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/ProvisionTest.php'`
- `bash $S/verificar.sh postgres-por-omision 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/ProvisionTest.php tests/Generador/Nucleo/ArquitectoTest.php'`

## Tarea 4 — El recomendador (`architect`) y el arnés de agentes

Archivos: `generador/Arquitectura/MotorDeRecomendacion.php`, `tests/Generador/Nucleo/ArquitectoTest.php`,
`agent-harness/cli_anything_hefesto/cli.py`, `agent-harness/tests/test_cli_anything.py`, `agent-harness/SKILL.md`.

Casos en `tests/Generador/Nucleo/ArquitectoTest.php`:
- **Dorado `:19-35` actualizado:** el título pasa a «recomienda astro-react, postgres y despliegue static…» y `:33` a
  `'db' => 'postgres'`; además `$plan['manifiesto']['db'] === 'postgres'`.
- `:58-65` (escala alta ⇒ `postgres`) y `:67-77` (datos vectoriales ⇒ `mariadb`) siguen verdes **sin tocarlos**.
- Caso nuevo «auto recomienda postgres salvo que se pida búsqueda vectorial; pedir mariadb sigue valiendo»:
  ```php
  $auto = MotorDeRecomendacion::recomendar(['nombre' => 'Interno Simple', 'tipo' => 'interna']);
  $vectorial = MotorDeRecomendacion::recomendar(['nombre' => 'Buscador', 'tipo' => 'interna', 'vector_search' => true]);
  $pedido = MotorDeRecomendacion::recomendar(['nombre' => 'Pide Maria', 'tipo' => 'interna', 'db' => 'mariadb']);
  $mvp = MotorDeRecomendacion::recomendar(['nombre' => 'Mvp', 'cascaron' => 'E', 'vector_search' => true]);

  expect($auto['recomendacion']['db'])->toBe('postgres')
      ->and($auto['manifiesto']['db'])->toBe('postgres')
      ->and($auto['motivos'])->toContain('PostgreSQL 17: motor por omisión de Hefesto.')
      ->and($vectorial['recomendacion']['db'])->toBe('mariadb')
      ->and($vectorial['motivos'])->toContain('MariaDB 11.8: soporte VECTOR nativo integrado en el scaffold.')
      ->and($pedido['recomendacion']['db'])->toBe('mariadb')
      ->and($pedido['manifiesto']['db'])->toBe('mariadb')
      ->and($mvp['recomendacion']['db'])->toBe('postgres');
  foreach ([$auto, $vectorial, $pedido, $mvp] as $plan) {
      expect(str_contains(implode("\n", $plan['motivos']), 'MariaDB 11.8: motor por omisión'))->toBeFalse('el motivo sigue llamando a MariaDB el motor por omisión');
      expect(implode("\n", $plan['comandos_agente']))->toContain('--db='.$plan['recomendacion']['db']);
  }
  expect(MotorDeRecomendacion::esquemaPreguntas()['preguntas']['db']['descripcion'])
      ->toBe('Motor de base de datos (auto: postgres; mariadb si se pide búsqueda vectorial, por su VECTOR nativo).');
  ```

Casos en `agent-harness/tests/test_cli_anything.py`:
- `:43` → `self.assertEqual(data["recomendacion"]["db"], "postgres")`.
- `test_provision_json` (`:93-105`) gana `self.assertEqual(prov["db"], "postgres")` y
  `self.assertEqual(prov["db_origen"], "omision")`.
- Caso nuevo `test_provision_json_db_mariadb`: los mismos argumentos más `"--db=mariadb"` → `prov["db"] == "mariadb"`,
  `prov["variable_clave"] == "MARIADB_PASSWORD"`, `prov["db_origen"] == "opcion"`.
- Caso nuevo `test_provision_json_proyecto_existente`: en un `tempfile.TemporaryDirectory()` escribe `.scaffold-meta.json`
  (`{}`) y `scaffold.json` (`{"nombre": "X", "entidad": "hefesto", "db": "mariadb"}`), corre `provision` con
  `f"--proyecto={tmpdir}"` y sin `--db` → `prov["db"] == "mariadb"` y `prov["db_origen"] == "proyecto"`.
- `:78` (`"db": "mariadb"` dentro de un meta de mentira para `info`) **no se toca**: es un proyecto existente.

Verificación:
- `bash $S/verificar.sh postgres-por-omision 4 --rojo 'set -o pipefail; php bin/scaffold architect --nombre="Rojo Catalogo" --tipo=catalogo --json | jq -e ".recomendacion.db == \"postgres\""'`
  (antes de construir: `false`, sale 1).
- `bash $S/verificar.sh postgres-por-omision 4 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/ArquitectoTest.php'`
- `bash $S/verificar.sh postgres-por-omision 4 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/ArquitectoTest.php'`
- `bash $S/verificar.sh postgres-por-omision 4 'python3 -m unittest discover -s agent-harness/tests -p "test_*.py"'`

## Tarea 5 — Documentación y su candado

Archivos: `README.md`, `CLAUDE.md`, `presets/completo/preset.json`, `CHANGELOG.md`, test nuevo. (`agent-harness/SKILL.md`
ya quedó en la Tarea 4; `ComandoNew::AYUDA`, en la Tarea 2.)

- `README.md:26` → `[--frontend=livewire|inertia-react] [--db=postgres|mariadb]`.
- `README.md:36-38` → «**`--db`** elige el motor: `postgres` (por omisión en Hefesto) o `mariadb` (`--db=mariadb`;
  funciones VECTOR nativas). El árbol base del scaffold es MariaDB y `tools/aplicar-motor-db.php` lo lleva a PostgreSQL:
  cambia el compose de desarrollo y el de producción, el CI y las bases de pruebas.» La frase de
  `MigracionesPortablesTest` (`:39-40`) se conserva. Se agrega: «Un proyecto ya generado conserva su motor: lo dice su
  `scaffold.json` (`db`), y `scaffold provision --proyecto=<ruta>` lo lee de ahí.»
- `README.md:253` → `--frontend=astro-react --db=postgres \`.
- `CLAUDE.md:359` → `` (`hefesto`; `db` opcional: `postgres` por omisión | `mariadb`) ``.
- `presets/completo/preset.json:4`: «MariaDB 11 o PostgreSQL 17 (`--db`)» → «PostgreSQL 17 por omisión o MariaDB 11
  (`--db=mariadb`)». La versión de la ficha no cambia.
- `CHANGELOG.md`, bajo `## Sin publicar`, sección nueva al principio:
  `### Cambio de comportamiento: `scaffold new` genera en PostgreSQL por omisión` con cuatro viñetas: (1) qué cambió y por
  qué (D1, 28-nov); (2) `--db=mariadb` sigue funcionando y la entidad decide el motor por omisión; (3) los proyectos ya
  generados no cambian (`scaffold.json` trae `db`; un manifiesto sin `db` avisa; `provision --proyecto`); (4) `architect`
  recomienda `postgres` en `auto` salvo búsqueda vectorial.

Test nuevo `tests/Generador/Nucleo/DocumentacionDelMotorTest.php` (completo):

```php
<?php

declare(strict_types=1);

it('ningún documento sigue anunciando MariaDB como motor por omisión', function (string $archivo) {
    $texto = (string) file_get_contents(base_path($archivo));

    expect(preg_match('/mariadb`? \((por omisión|default)/iu', $texto))->toBe(0, "{$archivo} sigue diciendo que mariadb es el motor por omisión")
        ->and(str_contains($texto, 'mariadb por omisión'))->toBeFalse("{$archivo} sigue diciendo «mariadb por omisión»")
        ->and(str_contains($texto, '--db=mariadb|postgres'))->toBeFalse("{$archivo} lista mariadb primero, como si fuera el de por omisión");
})->with([
    'README.md',
    'CLAUDE.md',
    'agent-harness/SKILL.md',
    'generador/Consola/ComandoNew.php',
    'generador/Consola/ComandoProvision.php',
    'generador/Consola/Asistente.php',
    'presets/completo/preset.json',
]);

it('README y CLAUDE.md dicen que postgres es el motor por omisión y nombran el escape', function () {
    $readme = (string) file_get_contents(base_path('README.md'));
    $claude = (string) file_get_contents(base_path('CLAUDE.md'));

    expect($readme)->toContain('[--db=postgres|mariadb]')
        ->and($readme)->toContain('`postgres` (por omisión en Hefesto)')
        ->and($readme)->toContain('--db=mariadb')
        ->and($readme)->toContain('scaffold provision --proyecto=')
        ->and($claude)->toContain('`postgres` por omisión | `mariadb`');
});

it('el CHANGELOG cuenta el cambio de motor por omisión y que lo existente no cambia', function () {
    $changelog = (string) file_get_contents(base_path('CHANGELOG.md'));
    $sinPublicar = substr($changelog, (int) strpos($changelog, '## Sin publicar'));

    expect($sinPublicar)->toContain('`scaffold new` genera en PostgreSQL por omisión')
        ->and($sinPublicar)->toContain('--db=mariadb')
        ->and($sinPublicar)->toContain('provision --proyecto');
});

it('fuera de la entidad no queda ningún motor por omisión escrito a mano en el generador', function () {
    // El único lugar que decide es Entidad::motorPorOmision(). Proyecto::$db es el motor del
    // ÁRBOL BASE (lo que hay antes de tools/aplicar-motor-db.php), no un valor de producto.
    $permitidos = ['generador/Manifiesto/Entidad.php', 'generador/Operaciones/Proyecto.php'];
    $sospechosos = [];
    foreach (Symfony\Component\Finder\Finder::create()->files()->in(base_path('generador'))->name('*.php') as $archivo) {
        $relativa = 'generador/'.$archivo->getRelativePathname();
        if (in_array($relativa, $permitidos, true)) {
            continue;
        }
        foreach (explode("\n", $archivo->getContents()) as $n => $linea) {
            if (preg_match('/(\?\?|\? .* :|=)\s*(self|Manifiesto)::DB_(MARIADB|POSTGRES)\s*[;,)]/', $linea) === 1
                && preg_match('/const string DB_|=== |!== |=> \'/', $linea) !== 1
                && ! str_contains($linea, '$vectorSearch')
                && ! str_contains($linea, "\$manifiesto['db'] ??")) {
                $sospechosos[] = $relativa.':'.($n + 1).' '.trim($linea);
            }
        }
    }

    expect($sospechosos)->toBe([], "motor por omisión fuera de Entidad::motorPorOmision():\n".implode("\n", $sospechosos));
});
```

(Las dos excepciones del último caso son las del §Contrato: `$vectorSearch ? Manifiesto::DB_MARIADB : …` en
`MotorDeRecomendacion` y `$manifiesto['db'] ?? Manifiesto::DB_MARIADB` en `ComandoProvision::motor()`, que es el motor
de un proyecto **existente** anterior a la clave. Si la forma final de esas dos líneas difiere, se ajusta la excepción
del test a la línea real, sin ampliar la expresión regular.)

Verificación:
- `bash $S/verificar.sh postgres-por-omision 5 --rojo 'grep -q "\[--db=postgres|mariadb\]" README.md'`
  (antes de construir: sale 1, el README dice `[--db=mariadb|postgres]`).
- `bash $S/verificar.sh postgres-por-omision 5 --rojo 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/DocumentacionDelMotorTest.php'`
- `bash $S/verificar.sh postgres-por-omision 5 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Nucleo/DocumentacionDelMotorTest.php tests/Generador/Nucleo/DocumentacionDeFlagsTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/CatalogoTest.php'`

## Tarea final

- `bash $S/verificar.sh postgres-por-omision final '~/bin/carga-segura pg-omision-final -- bash -c "php -d memory_limit=2G vendor/bin/pest tests/Generador && php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test"'`
  (PHPStan nivel 8, el de `phpstan.neon`; una sola `carga-segura`, sin anidar).
- `bash $S/verificar.sh postgres-por-omision final 'python3 -m unittest discover -s agent-harness/tests -p "test_*.py"'`
- `bash $S/verificar.sh postgres-por-omision final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh postgres-por-omision final 'universal-pattern-detector --with-semgrep .'`
  (salida 1 = hallazgo alto: se corrige; no prueban ausencia de vulnerabilidades).
- `git diff --stat origin/develop` no toca `docker-compose*.yml`, `.env.example`, `.github/workflows/`,
  `tools/aplicar-motor-db.php`, `generador/Operaciones/Proyecto.php`, `composer.json` ni `composer.lock`.
- `git status --short` limpio salvo lo commiteado; no queda ningún `scaffold-motor-*`, `provision-proyecto-*` ni
  proyecto generado dentro del worktree; la skill del arquitecto (`~/.claude/skills/minimax-con-arquitecto-claude`) no fue
  tocada.
- Commits locales por tarea (`git commit --only -- <rutas>`), en español, sin atribución a IA. **Sin push.**

## Fuera de alcance

- **Invertir el árbol base** (que el scaffold mismo viva en PostgreSQL y la herramienta lleve a MariaDB):
  `docker-compose*.yml`, `.env.example`, `.github/workflows/ci.yml`, `docker/mariadb-init/`, `tools/aplicar-motor-db.php`
  y `tools/dev/test-aislado.sh` no se tocan. El proyecto generado sin `--db` ya nace con esos archivos en PostgreSQL
  porque pasa por la herramienta.
- `generador/Operaciones/Proyecto.php:26` (motor del árbol base) y `ComandoAdd` (que arma un `Proyecto` sin motor sobre
  un sistema existente, `ComandoAdd.php:123-131`): se dejan como están.
- Sumar la entidad `muni` al enum (rama `feature/a0-entidad-muni`). Este plan solo deja el lugar: al entrar `Muni`,
  `motorPorOmision()` tiene que devolver `Manifiesto::DB_MARIADB` y el test de la Tarea 1 lo exige.
- Migrar o convertir proyectos ya generados, sus datos o sus respaldos; `scaffold graduar` (rama `feature/graduar`).
- pgvector y la búsqueda vectorial en PostgreSQL: `architect` sigue recomendando MariaDB cuando se pide.
- `.github/workflows/generador.yml` (ya genera una vez por motor con `--db` explícito) y cualquier otro workflow.
- `composer.json` / `composer.lock`: sin dependencias nuevas. Sin push, sin PR.

## Decisiones del arquitecto (29-nov)

- El motor por omisión lo resuelve la **entidad**, no una constante: es lo que impide que Graneros herede PostgreSQL.
- «Proyectos existentes no cambian» se garantiza por tres vías: `scaffold.json` siempre guarda `db`; un manifiesto sin
  `db` avisa al usarlo con `--desde`; `provision` lee el motor del proyecto con `--proyecto` y avisa cuando lo supone.
- `architect` en `auto` conserva MariaDB solo para búsqueda vectorial (VECTOR nativo); es la regla previa, acotada.

PLAN_LISTO
