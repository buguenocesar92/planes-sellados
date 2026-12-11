# Plan: `scaffold import` y `module add` (carril 6a, slug `import-cli-e2e`)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import`, rama `feature/scaffold-import`.
Arranca cuando los carriles 1-5 ya están fusionados en `feature/scaffold-import`. Diseño (LEERLO ANTES):
`docs/superpowers/specs/2026-11-26-scaffold-import-design.md`, secciones 1, 2 y 5. Plan del carril 1 (clases que se
usan aquí): `.superpowers/minimax/import-ir-contrato/plan.md`.

Este carril se partió en dos planes: **este** (`import-cli-e2e`) cubre la orquestación PHP (forma del IR,
compilador, origen, puente a Python, `import`, `module add`). El segundo (`import-e2e-modulo`) cubre el harness, el
empaquetado del extra `importer`, el módulo de ejemplo versionado, los e2e con las 4 fixtures, la portabilidad en
PG17/MariaDB 11 (con RLS) y el cierre con `scaffold test/lint/security`.

## Diagnóstico

- Comandos: se registran en `generador/Consola/Aplicacion.php:18-31` con `$this->addCommand(new ComandoX($this))`;
  `Aplicacion::raiz()` en `:38`. Errores de uso a stderr con salida 1: patrón `generador/Consola/ComandoAdd.php:40-52`
  y `generador/Consola/ComandoNew.php:143-152` (`<error>✘ …</error>` por `getErrorOutput()`).
  `ComandoNew::absoluta()` en `generador/Consola/ComandoNew.php:348-351`.
- Árbol git limpio: `generador/Consola/ComandoAdd.php:103-114` (`ExecutableFinder` + `git -C <dir> status --porcelain`).
  El «ya aplicado» se comprueba **antes** del árbol limpio (`ComandoAdd.php:71-76`): `module add` hace lo mismo con
  `ya_instalado`.
- Meta: `generador/Generacion/Meta.php` — `ESQUEMA = 1` (`:28`), `leer()` (`:64-77`, lanza `ErrorDeGeneracion`),
  `agregarOpcional()` (`:79-98`), `guardar()` privado (`:101-104`). `ComandoInfo` solo lee `opcionales`
  (`generador/Consola/ComandoInfo.php:46-59`): una clave nueva `modulos` no rompe nada. Tests de Meta:
  `tests/Generador/Nucleo/MetaTest.php` (helpers globales `proyectoParaMeta`, `manifiestoParaMeta`).
- Helpers globales de tests que **no** se pueden redeclarar (Pest carga todos los archivos en un proceso):
  `proyectoMinimoParaAdd`, `gitEnElProyectoDeAdd`, `binarioDeInfoYAdd` (`tests/Generador/Nucleo/InfoYAddTest.php:26-64`),
  `binarioDeModule`, `moduloDePrueba` (carril 1, `tests/Generador/Importador/ComandoModuleTest.php`),
  `irDelCorpus` (`tests/Generador/Importador/ValidadorIrTest.php`). Este plan usa nombres propios.
- `symfony/process` v8.1.10 (`composer.lock`): `Process` **hereda** el entorno del padre y mezcla el que se le pasa
  (`vendor/symfony/process/Process.php:329-343`); para quitar una variable hay que pasarla con valor `false`. Por eso
  el clon arma el entorno con todas las claves de `getenv()` y `$_ENV` en `false` salvo la lista permitida.
- `git version 2.53.0` en el equipo: soporta `GIT_CONFIG_GLOBAL` y `GIT_CONFIG_NOSYSTEM`.
- data-py: `uv 0.13.5`; `uv run --project <raiz>/data-py --locked --quiet hefesto-data --json version` responde
  `{"command":"version","data":{"version":"0.1.0"},"error":null,"ok":true}` (comprobado). Con error, el sobre sale
  igual por **stdout** con `ok:false` y salida 1/2 (`data-py/src/hefesto_data/cli.py:197-208`): el puente parsea
  stdout aunque la salida no sea 0. `data-py/.gitignore` ignora `.venv/` (lo crea `uv run` la primera vez).
- `presets/` entero está excluido de los proyectos generados (`generador/Operaciones/Exclusiones.php:99`): los
  módulos en `presets/modulos/` no viajan.
- Fixtures: el corpus IR del carril 1 vive en `tests/Generador/fixtures/ir/`; las de origen las deja el carril 2
  en `tests/Generador/fixtures/import/{nodejs-prisma,python-django,supabase-sql,laravel-legacy}/` (minúscula,
  confirmado por el coordinador).
- Carril 1 APROBADO en `59f657f` (rama `feature/scaffold-import`); firmas leídas en ese commit:
  - `generador/Importador/VerificadorDeModulo.php:40` — `public function verificar(string $dirModulo, ValidadorIr $validador): array`.
  - `generador/Importador/DirectorioDeModulos.php:19` `raiz(string $raizScaffold): string` (honra
    `SCAFFOLD_MODULOS_DIR`) y `:29` `deModulo(string $raizScaffold, string $slug): string` (lanza `ErrorDeUso` con
    slug fuera de `^[a-z][a-z0-9_]{1,39}$`).
  - `generador/Consola/ComandoModule.php`: `ACCIONES = ['list', 'verify']` (`:24`), `match` en `execute()`
    (`:44-49`) que **solo atrapa `ErrorDeUso`** (`:50`), `listar()` usa `glob($raiz.'/*', GLOB_ONLYDIR)` (`:63`:
    ignora los directorios con punto, así que los temporales `.<slug>.tmp-<hex>` no aparecen), `verificar()` en
    `:112` (llama al verificador en `:118`), `self::json()` en `:137`.
  - `generador/Importador/Ir/ModuloIr.php`: `desdeArchivo(string, ValidadorIr)` (`:17`), `desdeArray` (`:40`),
    `slug/version/nombre/sourceStack/entidades/aArray` (`:48-82`).
- **Verificar al empezar** (carriles 4 y 5; escribir contra el comportamiento, adaptar solo nombres):
  `Generador\Importador\Emisor\Emisor` (interfaz, `emitir(ModuloIr): list<ArchivoEmitido>`) y `ArchivoEmitido` (este
  plan asume propiedades públicas `ruta` y `contenido` y constructor `new ArchivoEmitido(string $ruta, string $contenido)`),
  y que los 8 emisores se construyen sin argumentos.
- Carril 3 deja `jsonschema`, `fastapi` y `anthropic` como extra opcional `importer` de data-py: el puente corre
  `uv run … --locked --extra importer …` (`uv 0.13.5`: `uv run --extra` y `uv sync --all-extras` existen).
  El código del importador (`data-py/src/hefesto_data/importer`, `data-py/tests/importer`) no debe viajar a los
  proyectos que nacen con el opcional `polars`: `presets/polars/Preset.php:17-21` copia `data-py` entero con
  `Exclusiones::deArtefactosDeCompilacion()` (`generador/Operaciones/Exclusiones.php:173-190`, acepta patrones
  extra; un patrón con `/` se ancla a la raíz copiada, `:200-202`). El CI del generador compara con
  `diff -r "$GITHUB_WORKSPACE/data-py" data-py` (`.github/workflows/generador.yml:201`) y `data-py.yml:53` hace
  `uv sync --locked`, que fija `tests/Generador/CiDelNucleoTest.php:189-201` (hoy `toContain('uv sync --locked')`
  sobre el texto unido de los `run`, `:71-74`). Test del preset: `tests/Generador/PresetsDelNucleoPoliglotaTest.php`
  (helpers globales `origenFalsoDelNucleo`, `proyectoSobreOrigen`, `archivosBajo`: no redeclarar).
- Carril 4 emite `app/Modulos/<S>/Http/Middleware/FijarTenantEnPostgres.php` cuando el IR tiene `multi_tenant_key`
  (la migración hace `FORCE ROW LEVEL SECURITY`). `module add` lo registra en `bootstrap/app.php` del proyecto con
  la semántica de `generador/Operaciones/ParchearPorAncla.php:27-46` (ancla exactamente una vez, no-op si el texto
  ya está). Ancla: `->withMiddleware(function (Middleware $middleware) {`, presente una vez en
  `bootstrap/app.php:46` del scaffold. El panel Filament no pasa por el grupo `web` (declara su pila en
  `AdminPanelProvider`), así que — decisión del coordinador — `module add` **también** lo registra en la pila
  autenticada del panel: `app/Providers/Filament/AdminPanelProvider.php:241-251`, `->authMiddleware([` con
  `Authenticate::class` como primer elemento (`use Filament\Http\Middleware\Authenticate;` en `:25`). Ancla
  literal `"->authMiddleware([\n                Authenticate::class,"` (16 espacios): aparece exactamente 1 vez en el
  scaffold y en 5 proyectos generados revisados (`calify-fit-api`, `hefesto-portal`, `recordatorios`,
  `hefesto-cotizador`, `cas-graneros`); ningún preset ni `tools/` reescribe ese bloque. Se inserta **después**
  del ancla (después de `Authenticate`: hace falta el usuario autenticado para conocer su tenant).
- Contradicción con el carril 1: al sumar `no_determinista` a `module verify`, el módulo artesanal de
  `moduloDePrueba()` (un archivo `"<?php\n"` que ningún emisor produce) deja de verificar. Salida: la Tarea 3
  reescribe ese helper para que compile el corpus con el `Compilador` y las mutaciones apunten a una migración real.
- Endurecimiento del clon además del pedido: `-c core.symlinks=false` (los enlaces del origen llegan como archivos
  de texto, nada puede apuntar fuera del tmp) y `-c http.followRedirects=false` (un redirect no lleva el clon a otro
  host; un repo renombrado falla y hay que usar la URL nueva).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** El compilador recorre una lista fija de emisores que ya comparten
  la interfaz `Emisor` de los carriles 4-5; el resto es orquestación lineal y una interfaz mínima
  `EjecutorDeProcesos` para inyectar el ejecutor en los tests (inyección de dependencias, no un patrón GoF). No hay
  tres variantes reales de nada nuevo.

## Tarea 1: el IR distingue `{}` de `[]` y las fórmulas no aceptan ceros iniciales

Problema 1: `ModuloIr::desdeArchivo` (`generador/Importador/Ir/ModuloIr.php:24`) decodifica con `assoc=true`, así que
`"relations": {}` llega como `[]` y `ValidadorIr` lo acepta como arreglo (`generador/Importador/Ir/ValidadorIr.php:294-295`:
`[]` cumple `array` y `object` a la vez), mientras `jsonschema` (carril 3) lo rechaza: se rompe la paridad.

Problema 2: el tokenizador de `regla_expresion` acepta números con ceros iniciales — PHP
`ValidadorIr::TOKEN` (`generador/Importador/Ir/ValidadorIr.php:32`, `(?<num>\d+(?:\.\d+)?)`) y Python `_TOKEN`
(`data-py/src/hefesto_data/importer/ir_validation.py:20-23` del carril 3, ya fusionado; misma regex). En el PHP
emitido `010` es octal (8) y `08` no compila. Gramática nueva (decisión del coordinador; el carril 4 ya la aplica en
su compilador): `(?:0|[1-9]\d*)(?:\.\d+)?`. **Ojo:** solo con esa alternancia `010` se tokeniza como `0` + `10` y
pasaría; hay que cerrarla con `(?!\d)`. Comprobado el 26-nov en PHP 8.4 y Python 3: con
`(?<num>(?:0|[1-9]\d*)(?:\.\d+)?(?!\d))` se rechazan `round(peso_kg * 010, 2)` y `08`, y se aceptan `0`,
`peso_kg * 0.5`, `peso_kg * 10` y `10.25`.

Archivos:
- `generador/Importador/Ir/ValidadorIr.php:32` — `TOKEN = '/\s*(?:(?<num>(?:0|[1-9]\d*)(?:\.\d+)?(?!\d))|(?<id>[a-z_][a-z0-9_]*)|(?<op>[-+*\/(),]))/A'`.
- `data-py/src/hefesto_data/importer/ir_validation.py:21-23` — `_TOKEN = re.compile(r"\s*(?:(?P<num>(?:0|[1-9]\d*)(?:\.\d+)?(?!\d))|(?P<id>[a-z_][a-z0-9_]*)|(?P<op>[-+*/(),]))", re.ASCII)`;
  se conserva el comentario «Misma regex que ValidadorIr::TOKEN».
- `tests/Generador/fixtures/ir/invalidos/regla_expresion_octal.json` — copia de `validos/veterinaria.json` con la
  expresión de `calculo_dosis_mg` cambiada a `"round(peso_kg * 010, 2)"` (un solo defecto: `peso_kg` sigue en
  `inputs`), y `"regla_expresion_octal.json": "regla_expresion"` en `esperados.json`. Los tests de paridad ya la
  recorren solos: PHP «rechaza cada IR inválido…» (`ValidadorIrTest`) y Python
  `test_rechaza_cada_invalido_con_su_codigo` (`data-py/tests/test_importer_ir_validation.py:44-51`), ambos leen
  `esperados.json`; también el de Python cubre `relations_objeto.json`.
- `data-py/tests/test_importer_ir_validation.py` — agregar:

```python
@pytest.mark.parametrize(
    "expresion,valida",
    [("round(peso_kg * 010, 2)", False), ("peso_kg * 08", False), ("peso_kg * 0.5", True), ("peso_kg * 10", True), ("0", True)],
)
def test_los_numeros_no_aceptan_ceros_iniciales(expresion: str, valida: bool) -> None:
    from hefesto_data.importer.ir_validation import expression_problem

    assert (expression_problem(expresion, ["peso_kg"]) is None) is valida
```

- `generador/Importador/Ir/ValidadorIr.php` — dos métodos públicos nuevos:
  ```php
  /** @return list<array{codigo: string, ruta: string, mensaje: string}>  $crudo decodificado con assoc=false */
  public function erroresDeForma(mixed $crudo): array;
  /** @return list<array{codigo: string, ruta: string, mensaje: string}> 'json' si no decodifica; luego forma; luego errores() */
  public function erroresDeJson(string $json): array;
  ```
  `erroresDeForma` recorre el valor junto al esquema (resolviendo `$ref`; en `anyOf` sigue la primera rama cuyo
  `type` admite la clase JSON del nodo; si ninguna, no dice nada y lo resuelve `errores()`): nodo `stdClass` donde
  el `type` declarado no incluye `object` ⇒ `{codigo:'esquema', ruta:<JSON Pointer>, mensaje:'se esperaba un arreglo y llegó un objeto'}`;
  nodo arreglo PHP (arreglo JSON) donde el `type` no incluye `array` ⇒ `'se esperaba un objeto y llegó un arreglo'`.
  Baja por `properties` (solo las presentes) e `items`. Sin `type` declarado no opina. `erroresDeJson`: decodifica
  con `assoc=false` (`JsonException` ⇒ `[{codigo:'json', ruta:'', mensaje:'JSON inválido: …'}]`), si
  `erroresDeForma` no está vacío lo devuelve, si no decodifica con `assoc=true` y devuelve `errores()`.
- `generador/Importador/Ir/ModuloIr.php` — método nuevo `public static function desdeJson(string $json, ValidadorIr $validador): self`:
  `erroresDeJson($json)`; con errores lanza `ErrorDeIr($errores)`; si no, `desdeArray(json_decode($json, true))`.
  `desdeArchivo` lee el archivo (mismo error `json` si no se puede leer) y delega en `desdeJson`. Lo usa también
  `ComandoImport` con el IR que devuelve Python (Tarea 2), para no perder la distinción en el camino.
- `tests/Generador/fixtures/ir/invalidos/relations_objeto.json` — copia de `validos/minimo.json` con
  `"relations": {}` en la entidad (si el carril 3 ya la creó, no duplicarla: verificar que sea esa misma variante)
  y su entrada `"relations_objeto.json": "esquema"` en `tests/Generador/fixtures/ir/esperados.json`.
- `tests/Generador/Importador/ValidadorIrTest.php` (carril 1): en el caso «rechaza cada IR inválido con el código
  esperado» reemplazar `->errores(irDelCorpus(base_path("tests/Generador/fixtures/ir/invalidos/{$archivo}")))` por
  `->erroresDeJson((string) file_get_contents(base_path("tests/Generador/fixtures/ir/invalidos/{$archivo}")))`
  (así el corpus se lee como lo lee `ModuloIr`) y agregar al final del archivo:

```php
it('distingue un objeto vacío de un arreglo vacío', function () {
    $validador = ValidadorIr::delScaffold(base_path());
    $minimo = (string) file_get_contents(base_path('tests/Generador/fixtures/ir/validos/minimo.json'));
    $relacionesObjeto = str_replace('"relations": []', '"relations": {}', $minimo);
    $moduloArreglo = preg_replace('/"module":\s*\{.*?\n  \}/s', '"module": []', $minimo, 1);

    expect($relacionesObjeto)->not->toBe($minimo)
        ->and($validador->erroresDeJson($minimo))->toBe([])
        ->and(array_column($validador->erroresDeJson($relacionesObjeto), 'ruta'))->toBe(['/entities/0/relations'])
        ->and(array_column($validador->erroresDeJson($relacionesObjeto), 'codigo'))->toBe(['esquema'])
        ->and(array_column($validador->erroresDeJson((string) $moduloArreglo), 'codigo'))->toContain('esquema')
        ->and(array_column($validador->erroresDeJson('{'), 'codigo'))->toBe(['json']);
});

it('ModuloIr rechaza relations como objeto aunque PHP lo decodifique como arreglo', function () {
    $ruta = tempnam(sys_get_temp_dir(), 'ir');
    file_put_contents((string) $ruta, str_replace('"relations": []', '"relations": {}', (string) file_get_contents(base_path('tests/Generador/fixtures/ir/validos/minimo.json'))));

    expect(fn () => ModuloIr::desdeArchivo((string) $ruta, ValidadorIr::delScaffold(base_path())))->toThrow(ErrorDeIr::class, 'relations');
    unlink((string) $ruta);
});

it('las fórmulas no aceptan números con ceros iniciales', function (string $expresion, bool $valida) {
    $ir = irDelCorpus(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'));
    $ir['business_rules'][0]['expression'] = $expresion;
    $codigos = array_column(ValidadorIr::delScaffold(base_path())->errores($ir), 'codigo');

    expect(in_array('regla_expresion', $codigos, true))->toBe(! $valida);
})->with([
    'octal' => ['round(peso_kg * 010, 2)', false],
    'ocho con cero' => ['peso_kg * 08', false],
    'decimal bajo uno' => ['round(peso_kg * 0.5, 2)', true],
    'diez' => ['peso_kg * 10', true],
    'cero solo' => ['peso_kg * 0', true],
]);
```

  **Verificar al empezar** que `minimo.json` escribe `"relations": []` con ese espaciado (si no, ajustar solo el
  literal del `str_replace`) y que el bloque `"module"` cierra con `\n  }`; el `expect(...)->not->toBe($minimo)` lo
  delata si no calza.

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.
3. `cd data-py && uv run --locked --extra importer pytest -q tests/test_importer_ir_validation.py` → verde (paridad
   con `relations_objeto.json` y `regla_expresion_octal.json` incluidos).
4. `cd data-py && uv run --locked --extra importer ruff check . && uv run --locked --extra importer mypy` → sin errores.

Criterios: `relations_objeto.json` falla con `esquema` y `regla_expresion_octal.json` con `regla_expresion` en PHP
y en Python; los válidos siguen pasando; `esperados.json` sigue teniendo un esperado por inválido
(`EsquemasIrTest` y `test_el_corpus_tiene_un_esperado_por_cada_invalido`).

## Tarea 2: ejecutor de procesos, origen endurecido y puente a data-py

Archivos nuevos:
- `generador/Importador/Procesos/ResultadoDeProceso.php` — `final readonly class ResultadoDeProceso { public function __construct(public int $codigo, public string $stdout, public string $stderr) {} }`.
- `generador/Importador/Procesos/EjecutorDeProcesos.php` — interfaz:
  ```php
  /** @param list<string> $orden  @param array<string, string|false> $entorno */
  public function ejecutar(array $orden, ?string $cwd, array $entorno, float $timeout): ResultadoDeProceso;
  ```
- `generador/Importador/Procesos/EjecutorSymfony.php` — `new Process($orden, $cwd, $entorno, null, $timeout)`,
  `run()`; `ProcessTimedOutException` ⇒ `ErrorDeUso("«{$orden[0]}» superó el tiempo límite de {$timeout} s.")`.
  Nunca cadena de shell.
- `generador/Importador/OrigenDeImportacion.php`:
  ```php
  final class OrigenDeImportacion
  {
      public const string PATRON_GITHUB = '~\Ahttps://github\.com/([A-Za-z0-9](?:[A-Za-z0-9-]{0,38}))/([A-Za-z0-9_.-]{1,100})\z~D';
      public function __construct(private readonly EjecutorDeProcesos $ejecutor, private readonly string $git = 'git', private readonly float $timeout = 120.0) {}
      public static function esUrlDeGithub(string $origen): bool;
      /** @template T  @param \Closure(string): T $usar  @return T */
      public function conDirectorio(string $origen, \Closure $usar): mixed;
  }
  ```
  Reglas de `conDirectorio`:
  1. Si coincide `PATRON_GITHUB`: repo = grupo 2 sin sufijo `.git`; `''`, `.` o `..` ⇒ `ErrorDeUso`. La URL que
     se clona se **reconstruye** (`https://github.com/{owner}/{repo}.git`), nunca se pasa el texto del usuario.
     Crea `tmp = sys_get_temp_dir().'/scaffold-import-'.bin2hex(random_bytes(8))` (0700) con `home/` vacío y
     `clon` como destino (no existe antes del clon). Orden exacta:
     `[$git, '-c','core.hooksPath=/dev/null', '-c','core.fsmonitor=false', '-c','core.symlinks=false', '-c','protocol.allow=never', '-c','protocol.https.allow=always', '-c','submodule.recurse=false', '-c','http.followRedirects=false', 'clone','--depth','1','--no-tags','--single-branch','--', $url, "{$tmp}/clon"]`,
     cwd `$tmp`. Entorno: todas las claves de `getenv()` y de `$_ENV` en `false`, más
     `PATH` (el del padre), `HOME => "{$tmp}/home"`, `GIT_TERMINAL_PROMPT => '0'`, `GIT_CONFIG_NOSYSTEM => '1'`,
     `GIT_CONFIG_GLOBAL => '/dev/null'`, `LANG => 'C'`. Salida ≠ 0 ⇒ `ErrorDeUso("No se pudo clonar {$url} (salida N): <stderr recortado a 500>")`.
     Llama `$usar("{$tmp}/clon")` y **siempre** borra `$tmp` en `finally` (`Filesystem::remove`).
  2. Si no coincide pero parece URL (`preg_match('~\A[A-Za-z][A-Za-z0-9+.-]*:~', $o)`, o contiene `::`, o
     `preg_match('~\A[^/\s]+@[^/\s]+:~', $o)`) ⇒ `ErrorDeUso("Origen no permitido: solo se aceptan directorios locales o https://github.com/<owner>/<repo>.")`. El ejecutor no se llama.
  3. Si no, ruta local: `realpath()`; no existe ⇒ `ErrorDeUso("El origen {$o} no existe.")`; no es directorio ⇒
     `ErrorDeUso("El origen {$o} no es un directorio.")`. Llama `$usar($real)` y no borra nada.
- `generador/Importador/PuenteDataPy.php`:
  ```php
  final class PuenteDataPy
  {
      public function __construct(private readonly string $raizScaffold, private readonly EjecutorDeProcesos $ejecutor, private readonly string $uv = 'uv', private readonly float $timeout = 600.0) {}
      public static function delScaffold(string $raizScaffold): self;   // uv por ExecutableFinder; ausente ⇒ ErrorDeUso
      /** @return array<string, mixed> el `data.resumen` del sobre */
      public function escanear(string $origen): array;
      /** @return array{ir_json: string, warnings: list<string>} el IR re-serializado sin perder {} frente a [] */
      public function sintetizar(string $archivoResumen, string $slug, ?string $nombre, ?string $version, bool $llm): array;
  }
  ```
  Orden base: `[$uv, 'run', '--project', "{$raiz}/data-py", '--locked', '--extra', 'importer', '--quiet', 'hefesto-data', '--json', …]`;
  `escanear` agrega `['import-scan', $origen]`; `sintetizar` agrega `['import-ir', '--resumen', $archivo, '--slug', $slug]`,
  luego `--name`, `--version` solo si no son null, y `--llm` si corresponde. cwd = raíz del scaffold, entorno `[]`
  (hereda: `--llm` necesita `ANTHROPIC_API_KEY`). Parseo: `json_decode(trim(stdout), true)`; si no es array con
  `ok` bool ⇒ `ErrorDeUso("hefesto-data no devolvió un sobre JSON (salida N): <stderr recortado a 500>")`;
  `ok:false` ⇒ `ErrorDeUso("hefesto-data {command}: {error.code}: {error.message}")`; `data.resumen` / `data.ir`
  ausentes o no array ⇒ mismo error de sobre. Para `ir_json`, `sintetizar` decodifica stdout **también** con
  `assoc=false` y devuelve `json_encode($crudo->data->ir, JSON_UNESCAPED_SLASHES|JSON_UNESCAPED_UNICODE|JSON_THROW_ON_ERROR)`
  (así un `{}` de Python sigue siendo `{}` al llegar a `ModuloIr::desdeJson`). `uv` ausente en `delScaffold` ⇒
  `ErrorDeUso('import necesita uv (https://docs.astral.sh/uv/) para leer el origen; o usá --desde-ir=<archivo>.')`.

Test primero — `tests/Generador/Importador/OrigenYPuenteTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Consola\ErrorDeUso;
use Generador\Importador\OrigenDeImportacion;
use Generador\Importador\Procesos\EjecutorDeProcesos;
use Generador\Importador\Procesos\ResultadoDeProceso;
use Generador\Importador\PuenteDataPy;
use Symfony\Component\Filesystem\Filesystem;

/** Guarda cada orden y responde con el closure; no ejecuta nada. */
final class EjecutorFalsoDeImportacion implements EjecutorDeProcesos
{
    /** @var list<array{orden: list<string>, cwd: ?string, entorno: array<string, string|false>, timeout: float}> */
    public array $llamadas = [];

    /** @param Closure(list<string>): ResultadoDeProceso $responder */
    public function __construct(private readonly Closure $responder) {}

    public function ejecutar(array $orden, ?string $cwd, array $entorno, float $timeout): ResultadoDeProceso
    {
        $this->llamadas[] = ['orden' => $orden, 'cwd' => $cwd, 'entorno' => $entorno, 'timeout' => $timeout];

        return ($this->responder)($orden);
    }
}

function clonFalsoQueEscribe(): EjecutorFalsoDeImportacion
{
    return new EjecutorFalsoDeImportacion(function (array $orden): ResultadoDeProceso {
        $destino = $orden[array_key_last($orden)];
        mkdir($destino, 0o700, true);
        file_put_contents("{$destino}/schema.prisma", 'model X { id String @id }');

        return new ResultadoDeProceso(0, '', '');
    });
}

it('rechaza toda URL que no sea https://github.com/<owner>/<repo> sin llamar a git', function (string $url) {
    $ejecutor = clonFalsoQueEscribe();

    expect(fn () => (new OrigenDeImportacion($ejecutor))->conDirectorio($url, fn (string $d) => $d))->toThrow(ErrorDeUso::class)
        ->and($ejecutor->llamadas)->toBe([]);
})->with([
    'http' => ['http://github.com/acme/demo'],
    'file' => ['file:///etc'],
    'ssh' => ['ssh://git@github.com/acme/demo.git'],
    'scp' => ['git@github.com:acme/demo.git'],
    'ip' => ['https://1.2.3.4/acme/demo'],
    'ipv6' => ['https://[::1]/acme/demo'],
    'otro host' => ['https://gitlab.com/acme/demo'],
    'sufijo de host' => ['https://github.com.evil.example/acme/demo'],
    'host en la ruta' => ['https://evil.example/github.com/acme/demo'],
    'userinfo' => ['https://user@github.com/acme/demo'],
    'puerto' => ['https://github.com:443/acme/demo'],
    'query' => ['https://github.com/acme/demo?x=1'],
    'fragmento' => ['https://github.com/acme/demo#main'],
    'subruta' => ['https://github.com/acme/demo/tree/main'],
    'barra final' => ['https://github.com/acme/demo/'],
    'salto de línea' => ["https://github.com/acme/demo\n"],
    'esquema en mayúscula' => ['HTTPS://github.com/acme/demo'],
    'www' => ['https://www.github.com/acme/demo'],
    'sin repo' => ['https://github.com/acme'],
    'owner con guion inicial' => ['https://github.com/-acme/demo'],
    'repo punto punto' => ['https://github.com/acme/..'],
    'repo solo .git' => ['https://github.com/acme/.git'],
    'espacio' => ['https://github.com/acme/de mo'],
    'remote helper' => ['ext::sh -c touch% /tmp/pwned'],
]);

it('clona github con la orden endurecida, entorno mínimo y borra el tmp al terminar', function (string $url, string $clonada) {
    $ejecutor = clonFalsoQueEscribe();
    $visto = null;

    $resultado = (new OrigenDeImportacion($ejecutor))->conDirectorio($url, function (string $dir) use (&$visto) {
        $visto = $dir;

        return is_file("{$dir}/schema.prisma");
    });

    $llamada = $ejecutor->llamadas[0];
    $destino = $llamada['orden'][array_key_last($llamada['orden'])];
    expect($resultado)->toBeTrue()
        ->and($ejecutor->llamadas)->toHaveCount(1)
        ->and(array_slice($llamada['orden'], 0, -1))->toBe(['git', '-c', 'core.hooksPath=/dev/null', '-c', 'core.fsmonitor=false', '-c', 'core.symlinks=false', '-c', 'protocol.allow=never', '-c', 'protocol.https.allow=always', '-c', 'submodule.recurse=false', '-c', 'http.followRedirects=false', 'clone', '--depth', '1', '--no-tags', '--single-branch', '--', $clonada])
        ->and($visto)->toBe($destino)
        ->and(str_starts_with($destino, sys_get_temp_dir().'/scaffold-import-'))->toBeTrue()
        ->and(file_exists($destino))->toBeFalse()
        ->and(file_exists(dirname($destino)))->toBeFalse();

    $permitidas = array_keys(array_filter($llamada['entorno'], fn ($v) => $v !== false));
    expect($permitidas)->toEqualCanonicalizing(['PATH', 'HOME', 'GIT_TERMINAL_PROMPT', 'GIT_CONFIG_NOSYSTEM', 'GIT_CONFIG_GLOBAL', 'LANG'])
        ->and($llamada['entorno']['GIT_TERMINAL_PROMPT'])->toBe('0')
        ->and($llamada['entorno']['GIT_CONFIG_NOSYSTEM'])->toBe('1')
        ->and($llamada['entorno']['GIT_CONFIG_GLOBAL'])->toBe('/dev/null')
        ->and($llamada['entorno']['HOME'])->toBe(dirname($destino).'/home');
    foreach (array_keys(getenv()) as $heredada) {
        if (! in_array($heredada, $permitidas, true)) {
            expect($llamada['entorno'][$heredada] ?? null)->toBeFalse();
        }
    }
})->with([
    'simple' => ['https://github.com/acme/demo', 'https://github.com/acme/demo.git'],
    'con .git' => ['https://github.com/acme/demo.git', 'https://github.com/acme/demo.git'],
    'con puntos y guiones' => ['https://github.com/Acme-Org/mi.repo_1', 'https://github.com/Acme-Org/mi.repo_1.git'],
]);

it('un clon fallido o un error del consumidor también borran el tmp', function () {
    $fallido = new EjecutorFalsoDeImportacion(function (array $orden): ResultadoDeProceso {
        mkdir($orden[array_key_last($orden)], 0o700, true);

        return new ResultadoDeProceso(128, '', 'fatal: repository not found');
    });
    expect(fn () => (new OrigenDeImportacion($fallido))->conDirectorio('https://github.com/acme/demo', fn (string $d) => $d))
        ->toThrow(ErrorDeUso::class, 'No se pudo clonar');
    $destinoFallido = $fallido->llamadas[0]['orden'][array_key_last($fallido->llamadas[0]['orden'])];

    $bueno = clonFalsoQueEscribe();
    expect(fn () => (new OrigenDeImportacion($bueno))->conDirectorio('https://github.com/acme/demo', function (string $d) {
        throw new RuntimeException('el consumidor falló');
    }))->toThrow(RuntimeException::class, 'el consumidor falló');
    $destinoBueno = $bueno->llamadas[0]['orden'][array_key_last($bueno->llamadas[0]['orden'])];

    expect(file_exists(dirname($destinoFallido)))->toBeFalse()
        ->and(file_exists(dirname($destinoBueno)))->toBeFalse();
});

it('un origen local se resuelve con realpath, no se clona ni se borra', function () {
    $dir = sys_get_temp_dir().'/origen-local-'.bin2hex(random_bytes(4));
    mkdir("{$dir}/sub", 0o755, true);
    $ejecutor = clonFalsoQueEscribe();

    $visto = (new OrigenDeImportacion($ejecutor))->conDirectorio("{$dir}/sub/..", fn (string $d) => $d);

    expect($visto)->toBe(realpath($dir))
        ->and($ejecutor->llamadas)->toBe([])
        ->and(is_dir($dir))->toBeTrue();
    (new Filesystem)->remove($dir);
});

it('un origen local inexistente o que no es directorio es error de uso', function () {
    $archivo = tempnam(sys_get_temp_dir(), 'origen');
    $origen = new OrigenDeImportacion(clonFalsoQueEscribe());

    expect(fn () => $origen->conDirectorio('/no/existe/'.bin2hex(random_bytes(4)), fn (string $d) => $d))->toThrow(ErrorDeUso::class, 'no existe')
        ->and(fn () => $origen->conDirectorio((string) $archivo, fn (string $d) => $d))->toThrow(ErrorDeUso::class, 'no es un directorio');
    unlink((string) $archivo);
});

it('el puente corre uv run con argumentos en arreglo y devuelve resumen e IR', function () {
    $ejecutor = new EjecutorFalsoDeImportacion(fn (array $orden): ResultadoDeProceso => in_array('import-scan', $orden, true)
        ? new ResultadoDeProceso(0, '{"command":"import-scan","data":{"resumen":{"resumen_version":"1"}},"error":null,"ok":true}'."\n", '')
        : new ResultadoDeProceso(0, '{"command":"import-ir","data":{"ir":{"ir_version":"1","relations":{}},"warnings":["w1"]},"error":null,"ok":true}', ''));
    $puente = new PuenteDataPy('/raiz', $ejecutor, 'uv');

    expect($puente->escanear('/origen'))->toBe(['resumen_version' => '1'])
        ->and($puente->sintetizar('/tmp/r.json', 'veterinaria', 'Veterinaria', '1.2.0', true))->toBe(['ir_json' => '{"ir_version":"1","relations":{}}', 'warnings' => ['w1']])
        ->and($puente->sintetizar('/tmp/r.json', 'veterinaria', null, null, false))->toBe(['ir_json' => '{"ir_version":"1","relations":{}}', 'warnings' => ['w1']]);

    $base = ['uv', 'run', '--project', '/raiz/data-py', '--locked', '--extra', 'importer', '--quiet', 'hefesto-data', '--json'];
    expect($ejecutor->llamadas[0]['orden'])->toBe([...$base, 'import-scan', '/origen'])
        ->and($ejecutor->llamadas[1]['orden'])->toBe([...$base, 'import-ir', '--resumen', '/tmp/r.json', '--slug', 'veterinaria', '--name', 'Veterinaria', '--version', '1.2.0', '--llm'])
        ->and($ejecutor->llamadas[2]['orden'])->toBe([...$base, 'import-ir', '--resumen', '/tmp/r.json', '--slug', 'veterinaria'])
        ->and($ejecutor->llamadas[0]['cwd'])->toBe('/raiz');
});

it('el puente traduce ok:false y salidas que no son sobre a ErrorDeUso', function (string $stdout, int $codigo, string $mensaje) {
    $puente = new PuenteDataPy('/raiz', new EjecutorFalsoDeImportacion(fn (): ResultadoDeProceso => new ResultadoDeProceso($codigo, $stdout, 'Traceback: algo')), 'uv');

    expect(fn () => $puente->escanear('/origen'))->toThrow(ErrorDeUso::class, $mensaje);
})->with([
    'ok false' => ['{"command":"import-scan","data":null,"error":{"code":"origen_invalido","message":"no es un directorio"},"ok":false}', 1, 'origen_invalido: no es un directorio'],
    'no json' => ['Traceback (most recent call last)', 1, 'no devolvió un sobre JSON'],
    'sin resumen' => ['{"command":"import-scan","data":{},"error":null,"ok":true}', 0, 'no devolvió un sobre JSON'],
]);
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/OrigenYPuenteTest.php` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.

Criterios: ningún test ejecuta git ni uv de verdad; el tmp del clon no sobrevive en ningún camino.

## Tarea 3: `Compilador` atómico y `no_determinista` en `module verify`

Archivos:
- `generador/Importador/Compilador.php`:
  ```php
  final class Compilador
  {
      public const string GENERADOR = 'scaffold-import/1';
      /** @var list<class-string<Emisor>> orden fijo */
      public const array EMISORES = [MigracionPortableEmitter::class, ModeloEloquentEmitter::class, HashDeBusquedaEmitter::class, AlcanceDeTenantEmitter::class, FilamentResourceEmitter::class, PoliticaEmitter::class, TestModuloEmitter::class, FastApiModuleEmitter::class];
      /** @param list<Emisor>|null $emisores null = los de EMISORES */
      public function __construct(?array $emisores = null);
      public static function irCanonico(ModuloIr $ir): string;   // json_encode(aArray(), PRETTY|UNESCAPED_SLASHES|UNESCAPED_UNICODE|THROW)."\n"
      /** @return array<string, string> ruta => contenido; incluye modulo.ir.json y manifest.json; ordenado por ruta (ksort SORT_STRING) */
      public function emitirEnMemoria(ModuloIr $ir): array;
      /** @return list<string> rutas escritas (las claves de emitirEnMemoria) */
      public function compilar(ModuloIr $ir, string $raizModulos, bool $reemplazar): array;
      /** @param array<string, string> $archivos  @return list<string> */
      public static function escribirAtomico(string $raizModulos, string $slug, array $archivos, bool $reemplazar): array;
      /** @return list<array{codigo: string, ruta: string, mensaje: string}> */
      public function diferencias(string $dirModulo, ModuloIr $ir): array;
  }
  ```
  - Cada ruta emitida se valida con `~\A(?!/)(?!.*\.\.)[A-Za-z0-9_./-]+\z~D` (el patrón de `archivos` del manifiesto),
    no puede ser `manifest.json` ni `modulo.ir.json`, y no puede repetirse entre emisores. Cualquier violación ⇒
    `ErrorDeUso` con la ruta y el emisor, **antes** de escribir nada.
  - `manifest.json` (cumple `schemas/ir/manifiesto-modulo-v1.schema.json`), mismo `json_encode` + `"\n"`:
    `slug`, `version` (del IR), `ir_sha256 = hash('sha256', irCanonico($ir))`, `generador = GENERADOR`,
    `requires_presets` (del IR), `arcop`: `{Entidad: {campo: {"exportable": bool, "erasable": string}}}` con cada campo
    cuyo `security.arcop_exportable === true` o `security.arcop_erasable !== 'not_applicable'`, en el orden del IR;
    entidades sin esos campos se omiten; vacío ⇒ `{}` (`(object) []`). `archivos`: ruta ⇒ sha256 de cada emitido,
    ordenado por ruta.
  - `escribirAtomico`: escribe todo en `{$raiz}/.{$slug}.tmp-<hex16>` (crea `$raiz` si falta), luego:
    destino inexistente ⇒ `rename(tmp, destino)`; existe y `! $reemplazar` ⇒ borrar tmp y
    `ErrorDeUso("presets/modulos/{$slug} ya existe; usá --reemplazar para regenerarlo.")`; existe y `$reemplazar` ⇒
    `rename(destino, .{$slug}.old-<hex16>)`, `rename(tmp, destino)` (si falla, devolver el viejo a su lugar y lanzar),
    borrar el viejo. Nunca deja `.{$slug}.tmp-*` ni `.{$slug}.old-*`. El slug ya viene validado por `DirectorioDeModulos`.
  - `diferencias`: re-emite en memoria y compara con disco: por cada ruta emitida (sin `manifest.json`) archivo
    ausente o contenido distinto ⇒ `{codigo:'no_determinista', ruta, mensaje:'el archivo no coincide con lo que emite el IR actual'}`;
    rutas de `archivos` del manifiesto en disco que el IR ya no emite ⇒ mismo código.
- `generador/Consola/ComandoModule.php` (acción `verify`): si `VerificadorDeModulo::verificar()` devuelve `[]`, sumar
  `(new Compilador)->diferencias($dir, ModuloIr::desdeArchivo("{$dir}/modulo.ir.json", $validador))`.
  Así el JSON de `verify` puede traer `no_determinista` (mismo sobre, salida 1).
- `tests/Generador/Importador/ComandoModuleTest.php` (del carril 1): reemplazar el cuerpo de `moduloDePrueba()` por
  ```php
  $ir = Generador\Importador\Ir\ModuloIr::desdeArchivo(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), Generador\Importador\Ir\ValidadorIr::delScaffold(base_path()));
  (new Generador\Importador\Compilador)->compilar($ir, $raiz, false);

  return "{$raiz}/{$slug}";
  ```
  (el parámetro `$slug` queda, solo vale `'veterinaria'`), y en el dataset de mutaciones cambiar la ruta fija de
  la migración por `(glob("{$d}/database/migrations/*.php") ?: [''])[0]`. No cambiar nada más de ese archivo.

Test primero — `tests/Generador/Importador/CompiladorTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Consola\ErrorDeUso;
use Generador\Importador\Compilador;
use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\Emisor;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Generador\Importador\VerificadorDeModulo;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\Process;

final class EmisorFijoDePrueba implements Emisor
{
    /** @param list<string> $rutas */
    public function __construct(private readonly array $rutas) {}

    public function emitir(ModuloIr $ir): array
    {
        return array_map(fn (string $r) => new ArchivoEmitido($r, "contenido de {$r}\n"), $this->rutas);
    }
}

function irParaCompilar(string $nombre = 'veterinaria'): ModuloIr
{
    return ModuloIr::desdeArchivo(base_path("tests/Generador/fixtures/ir/validos/{$nombre}.json"), ValidadorIr::delScaffold(base_path()));
}

/** @return list<string> */
function restosTemporalesDe(string $raiz): array
{
    return array_values(array_filter(scandir($raiz) ?: [], fn (string $n) => str_starts_with($n, '.') && $n !== '.' && $n !== '..'));
}

beforeEach(function () {
    $this->raiz = sys_get_temp_dir().'/compilador-'.bin2hex(random_bytes(4));
});

afterEach(function () {
    (new Filesystem)->remove($this->raiz);
});

it('emite los mismos bytes dos veces y el manifiesto declara cada archivo con su sha256', function (string $nombre) {
    $a = (new Compilador)->emitirEnMemoria(irParaCompilar($nombre));
    $b = (new Compilador)->emitirEnMemoria(irParaCompilar($nombre));
    $manifiesto = json_decode($a['manifest.json'], true, flags: JSON_THROW_ON_ERROR);
    $emitidos = array_diff_key($a, ['manifest.json' => 1, 'modulo.ir.json' => 1]);
    $ordenadas = array_keys($a);
    sort($ordenadas, SORT_STRING);

    expect($a)->toBe($b)
        ->and(array_keys($a))->toBe($ordenadas)
        ->and($manifiesto['generador'])->toBe('scaffold-import/1')
        ->and($manifiesto['ir_sha256'])->toBe(hash('sha256', $a['modulo.ir.json']))
        ->and(array_keys($manifiesto['archivos']))->toEqualCanonicalizing(array_keys($emitidos))
        ->and(preg_grep('~^database/migrations/\d{4}_create_[a-z0-9_]+_table\.php$~', array_keys($emitidos)))->not->toBe([]);
    foreach ($emitidos as $ruta => $contenido) {
        expect($manifiesto['archivos'][$ruta])->toBe(hash('sha256', $contenido));
    }
})->with(['veterinaria', 'minimo', 'multitenant_sin_rls']);

it('el mapa ARCOP del manifiesto sale del IR', function () {
    $ir = irParaCompilar();
    $arcop = json_decode((new Compilador)->emitirEnMemoria($ir)['manifest.json'], true, flags: JSON_THROW_ON_ERROR)['arcop'];
    $esperado = [];
    foreach ($ir->entidades() as $entidad) {
        foreach ($entidad['fields'] as $campo) {
            $s = $campo['security'];
            if ($s['arcop_exportable'] === true || $s['arcop_erasable'] !== 'not_applicable') {
                $esperado[$entidad['name']][$campo['name']] = ['exportable' => $s['arcop_exportable'], 'erasable' => $s['arcop_erasable']];
            }
        }
    }

    expect($esperado)->not->toBe([])
        ->and($arcop)->toBe($esperado);
});

it('compila a presets/modulos/<slug>, sin restos temporales, y el módulo verifica', function () {
    $rutas = (new Compilador)->compilar(irParaCompilar(), $this->raiz, false);
    $dir = "{$this->raiz}/veterinaria";

    expect($rutas)->toContain('manifest.json')->toContain('modulo.ir.json')
        ->and((new VerificadorDeModulo)->verificar($dir, ValidadorIr::delScaffold(base_path())))->toBe([])
        ->and((new Compilador)->diferencias($dir, irParaCompilar()))->toBe([])
        ->and(restosTemporalesDe($this->raiz))->toBe([]);
});

it('si el módulo existe falla sin tocarlo, y con reemplazar lo reemplaza entero', function () {
    (new Compilador)->compilar(irParaCompilar(), $this->raiz, false);
    file_put_contents("{$this->raiz}/veterinaria/sobrante.txt", 'x');

    expect(fn () => (new Compilador)->compilar(irParaCompilar(), $this->raiz, false))->toThrow(ErrorDeUso::class, '--reemplazar')
        ->and(is_file("{$this->raiz}/veterinaria/sobrante.txt"))->toBeTrue();

    (new Compilador)->compilar(irParaCompilar(), $this->raiz, true);

    expect(is_file("{$this->raiz}/veterinaria/sobrante.txt"))->toBeFalse()
        ->and(is_file("{$this->raiz}/veterinaria/manifest.json"))->toBeTrue()
        ->and(restosTemporalesDe($this->raiz))->toBe([]);
});

it('una ruta emitida peligrosa o repetida se rechaza antes de escribir', function (array $emisores) {
    expect(fn () => (new Compilador($emisores))->compilar(irParaCompilar(), $this->raiz, false))->toThrow(ErrorDeUso::class)
        ->and(file_exists("{$this->raiz}/veterinaria"))->toBeFalse();
})->with([
    'sube de nivel' => [[new EmisorFijoDePrueba(['app/../../x.php'])]],
    'absoluta' => [[new EmisorFijoDePrueba(['/etc/x.php'])]],
    'pisa el manifiesto' => [[new EmisorFijoDePrueba(['manifest.json'])]],
    'repetida entre emisores' => [[new EmisorFijoDePrueba(['app/A.php']), new EmisorFijoDePrueba(['app/A.php'])]],
]);

it('module verify detecta un archivo que el IR ya no emite igual (no_determinista)', function () {
    (new Compilador)->compilar(irParaCompilar(), $this->raiz, false);
    $dir = "{$this->raiz}/veterinaria";
    $migracion = (glob("{$dir}/database/migrations/*.php") ?: [''])[0];
    file_put_contents($migracion, file_get_contents($migracion)."// editado a mano\n");
    $manifiesto = json_decode((string) file_get_contents("{$dir}/manifest.json"), true, flags: JSON_THROW_ON_ERROR);
    $manifiesto['archivos'][substr($migracion, strlen($dir) + 1)] = hash_file('sha256', $migracion);
    file_put_contents("{$dir}/manifest.json", json_encode($manifiesto, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)."\n");

    $p = new Process([PHP_BINARY, base_path('bin/scaffold'), 'module', 'verify', 'veterinaria', '--json'], base_path(), ['SCAFFOLD_MODULOS_DIR' => $this->raiz]);
    $p->run();
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(1)
        ->and(array_column($salida['errores'], 'codigo'))->toBe(['no_determinista']);
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde (incluye el `ComandoModuleTest` adaptado).
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador generador/Consola` → `[OK] No errors`.

Criterios: mismo IR ⇒ mismos bytes; nunca quedan directorios `.<slug>.tmp-*`/`.old-*`; un módulo editado a mano no verifica.

## Tarea 4: comando `import`

Archivos:
- `generador/Consola/ComandoImport.php` — `#[AsCommand(name: 'import', description: 'Importa el esquema de un repo (local o GitHub) a presets/modulos/<slug> sin ejecutar nada del origen')]`.
  Argumento `origen` (OPTIONAL). Opciones: `--slug=`, `--name=`, `--version=` (VALUE_REQUIRED), `--dry-run`,
  `--solo-ir`, `--desde-ir=` (VALUE_REQUIRED), `--llm`, `--reemplazar`, `--json`. Texto de `--llm`:
  `'Envía a la API de Anthropic SOLO nombres y tipos del resumen estructural (sin datos ni comentarios); requiere ANTHROPIC_API_KEY'`.
  `setHelp()` repite esa advertencia y el formato de origen permitido.
  Flujo (`try` que atrapa `ErrorDeUso|ErrorDeIr|ErrorDeGeneracion` ⇒ stderr, salida 1, nada en stdout):
  1. `--dry-run` y `--solo-ir` juntos ⇒ `ErrorDeUso`. `--slug` presente y no cumple `^[a-z][a-z0-9_]{1,39}$` ⇒ `ErrorDeUso` (antes de todo).
  2. Con `--desde-ir`: `ModuloIr::desdeArchivo(ComandoNew::absoluta(...), ValidadorIr::delScaffold($raiz))`;
     `--slug` distinto del slug del IR ⇒ `ErrorDeUso`. `warnings = []`. El origen se ignora.
  3. Sin `--desde-ir`: sin origen ⇒ `ErrorDeUso('Falta el origen. Uso: scaffold import <directorio|https://github.com/owner/repo> [--slug=]')`.
     Slug por defecto: `basename` del origen (sin `.git`), minúsculas, `[^a-z0-9_]` ⇒ `_`; si no cumple la regex ⇒
     `ErrorDeUso` pidiendo `--slug`. Luego `(new OrigenDeImportacion(new EjecutorSymfony, <git de ExecutableFinder o ErrorDeUso>))->conDirectorio($origen, fn ($dir) => …)`
     **antes** de buscar uv (un origen inexistente falla sin depender de Python). Dentro: `PuenteDataPy::delScaffold($raiz)`,
     `escanear($dir)`, escribir el resumen en un tmp (`tempnam` + `json_encode`), `sintetizar(...)`, borrar el tmp
     en `finally`, `ModuloIr::desdeJson($resultado['ir_json'], $validador)` (el PHP vuelve a validar lo que da
     Python, forma `{}`/`[]` incluida).
  4. Destino: `DirectorioDeModulos::deModulo($raiz, $slug)`.
     - `--dry-run`: `archivos = array_keys((new Compilador)->emitirEnMemoria($ir))`; no escribe nada; el JSON suma `"ir": $ir->aArray()`.
     - `--solo-ir`: `Compilador::escribirAtomico(DirectorioDeModulos::raiz($raiz), $slug, ['modulo.ir.json' => Compilador::irCanonico($ir)], $reemplazar)`.
     - normal: `(new Compilador)->compilar($ir, DirectorioDeModulos::raiz($raiz), $reemplazar)`.
  5. Salida JSON (stdout, `JSON_PRETTY_PRINT|UNESCAPED_SLASHES|UNESCAPED_UNICODE|THROW`):
     `{"ok":true,"command":"import","slug":…,"dry_run":bool,"solo_ir":bool,"destino":<ruta absoluta>,"archivos":[…ordenados],"warnings":[…]}`
     (+ `ir` en dry-run). Sin `--json`: una línea por archivo y los avisos con `<comment>`.
- `generador/Consola/Aplicacion.php`: `$this->addCommand(new ComandoImport($this));`.

Test primero — `tests/Generador/Importador/ComandoImportTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

function binarioDeImport(string $modulos, string ...$args): Process
{
    $proceso = new Process([PHP_BINARY, base_path('bin/scaffold'), ...$args], base_path(), ['SCAFFOLD_MODULOS_DIR' => $modulos], null, 900);
    $proceso->run();

    return $proceso;
}

function irVeterinariaParaImport(): string
{
    return base_path('tests/Generador/fixtures/ir/validos/veterinaria.json');
}

function dirDeFixturesDeOrigen(): string
{
    return base_path('tests/Generador/fixtures/import');
}

beforeEach(function () {
    $this->modulos = sys_get_temp_dir().'/import-'.bin2hex(random_bytes(4));
    mkdir($this->modulos);
});

afterEach(function () {
    (new Filesystem)->remove($this->modulos);
});

it('import --desde-ir --json compila el módulo y module verify lo aprueba', function () {
    $p = binarioDeImport($this->modulos, 'import', '--desde-ir='.irVeterinariaParaImport(), '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($salida)->toMatchArray(['ok' => true, 'command' => 'import', 'slug' => 'veterinaria', 'dry_run' => false, 'solo_ir' => false, 'destino' => "{$this->modulos}/veterinaria", 'warnings' => []])
        ->and($salida['archivos'])->toContain('manifest.json')->toContain('modulo.ir.json');
    foreach ($salida['archivos'] as $ruta) {
        expect(is_file("{$this->modulos}/veterinaria/{$ruta}"))->toBeTrue();
    }

    $verify = binarioDeImport($this->modulos, 'module', 'verify', 'veterinaria', '--json');
    expect($verify->getExitCode())->toBe(0, $verify->getOutput());
});

it('--dry-run no escribe nada y devuelve el IR y la lista que emitiría', function () {
    $p = binarioDeImport($this->modulos, 'import', '--desde-ir='.irVeterinariaParaImport(), '--dry-run', '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($salida['dry_run'])->toBeTrue()
        ->and($salida['ir']['module']['slug'])->toBe('veterinaria')
        ->and($salida['archivos'])->toContain('manifest.json')
        ->and(scandir($this->modulos))->toBe(['.', '..']);
});

it('--solo-ir escribe solo modulo.ir.json', function () {
    $p = binarioDeImport($this->modulos, 'import', '--desde-ir='.irVeterinariaParaImport(), '--solo-ir', '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and(json_decode($p->getOutput(), true)['archivos'])->toBe(['modulo.ir.json'])
        ->and(array_values(array_diff(scandir("{$this->modulos}/veterinaria") ?: [], ['.', '..'])))->toBe(['modulo.ir.json']);
});

it('sin --reemplazar no pisa un módulo existente; con --reemplazar sí', function () {
    binarioDeImport($this->modulos, 'import', '--desde-ir='.irVeterinariaParaImport(), '--json');
    file_put_contents("{$this->modulos}/veterinaria/sobrante.txt", 'x');

    $otra = binarioDeImport($this->modulos, 'import', '--desde-ir='.irVeterinariaParaImport(), '--json');
    expect($otra->getExitCode())->toBe(1)
        ->and($otra->getOutput())->toBe('')
        ->and($otra->getErrorOutput())->toContain('--reemplazar');

    $reemplazo = binarioDeImport($this->modulos, 'import', '--desde-ir='.irVeterinariaParaImport(), '--reemplazar', '--json');
    expect($reemplazo->getExitCode())->toBe(0, $reemplazo->getErrorOutput())
        ->and(is_file("{$this->modulos}/veterinaria/sobrante.txt"))->toBeFalse();
});

it('los errores van a stderr con salida 1 y no escriben nada', function (array $args) {
    $p = binarioDeImport($this->modulos, 'import', ...$args);

    expect($p->getExitCode())->toBe(1)
        ->and($p->getOutput())->toBe('')
        ->and($p->getErrorOutput())->not->toBe('')
        ->and(scandir($this->modulos))->toBe(['.', '..']);
})->with([
    'origen inexistente' => [['/no/existe/'.bin2hex(random_bytes(4)), '--slug=demo', '--json']],
    'url no permitida' => [['http://github.com/acme/demo', '--slug=demo', '--json']],
    'git por ssh' => [['git@github.com:acme/demo.git', '--slug=demo', '--json']],
    'slug inválido' => [[base_path('tests'), '--slug=Mal-Slug', '--json']],
    'sin origen ni IR' => [['--json']],
    'slug distinto del IR' => [['--desde-ir='.base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), '--slug=otro', '--json']],
    'IR inválido' => [['--desde-ir='.base_path('tests/Generador/fixtures/ir/invalidos/tenant.json'), '--json']],
    'dry-run y solo-ir' => [['--desde-ir='.base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), '--dry-run', '--solo-ir', '--json']],
]);

it('importa una fixture real pasando por data-py', function () {
    $p = binarioDeImport($this->modulos, 'import', dirDeFixturesDeOrigen().'/nodejs-prisma', '--slug=vet_prisma', '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($salida['slug'])->toBe('vet_prisma')
        ->and(binarioDeImport($this->modulos, 'module', 'verify', 'vet_prisma', '--json')->getExitCode())->toBe(0);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('uv') === null ? 'uv' : null), 'import desde un origen necesita uv');
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/ComandoImportTest.php` → verde (el último caso corre con uv; la primera vez `uv run` crea `data-py/.venv`, ignorado por git).
2. `php bin/scaffold import --help` → muestra `--desde-ir`, `--llm` con la advertencia de Anthropic.
3. `./vendor/bin/phpstan analyse --memory-limit=2G generador` → `[OK] No errors`.

Criterios: `--desde-ir` no toca Python; ningún error escribe en `SCAFFOLD_MODULOS_DIR`; stdout queda vacío en error.

## Tarea 5: `Meta::agregarModulo` y `module add`

Archivos:
- `generador/Generacion/Meta.php`: método nuevo (no tocar `ESQUEMA` ni los existentes):
  ```php
  /** @param list<string> $archivos rutas relativas al proyecto */
  public static function agregarModulo(string $directorio, string $slug, string $version, array $archivos): void
  ```
  Lee la meta, `modulos[$slug] = ['version' => $version, 'archivos' => $archivos ordenados]`, guarda `modulos`
  como objeto (`(object)`), conserva todo lo demás. No toca `scaffold.json`.
- `generador/Consola/ComandoModule.php`: acción `add` con argumento `slug`, opción nueva `--proyecto=` (VALUE_REQUIRED;
  obligatoria para `add`, `ErrorDeUso` si falta). Ayuda de acciones válidas: `list, verify, add`. Pasos (todo
  `ErrorDeUso|ErrorDeGeneracion|ErrorDeIr|ErrorDeOperacion` ⇒ stderr salida 1; hoy `execute()` solo atrapa
  `ErrorDeUso`, `ComandoModule.php:49`: ampliar el `catch`, y sumar `'add'` a `ACCIONES` y al `match`):
  1. `$dirModulo = DirectorioDeModulos::deModulo(...)`; no existe ⇒ `ErrorDeUso`. Verificación completa (verificador +
     `Compilador::diferencias`); con errores ⇒ `ErrorDeUso("El módulo {$slug} no pasa module verify:\n" . códigos)`.
  2. `$proyecto = ComandoNew::absoluta(...)`; `Meta::leer($proyecto)`. `modulos[$slug].version` igual a la del
     manifiesto ⇒ salida 0 con `"ya_instalado": true`, `archivos: []`, sin tocar nada (antes del chequeo git, como
     `ComandoAdd.php:71-76`). Versión distinta ⇒ `ErrorDeUso("{$slug} ya está instalado en la versión X; module add no actualiza.")`.
  3. Árbol git limpio: mismo código que `ComandoAdd.php:103-114`.
  4. Plan de copia desde `manifest.archivos` (nunca listando el disco):
     - `~\Adatabase/migrations/(\d{4})_create_([a-z][a-z0-9_]{0,62})_table\.php\z~` ⇒
       `database/migrations/{$reloj->format('Y_m_d_His')}_{$slug}_{$1}_create_{$2}_table.php` (mismo reloj para todas).
     - `data-py/{$slug}/…` ⇒ igual, solo si `is_dir("{$proyecto}/data-py")`; si no, va a `omitidos`.
     - `app/…` y `tests/…` ⇒ misma ruta.
     - Cualquier otra ruta ⇒ `ErrorDeUso("Ruta no permitida en el módulo: …")`.
     Reloj: `getenv('SCAFFOLD_RELOJ')` no vacío ⇒ `DateTimeImmutable::createFromFormat('!Y-m-d\TH:i:s', …)` (inválido ⇒
     `ErrorDeUso`); si no, `new DateTimeImmutable`. Es el gancho de los tests.
  5. **Comprobar TODO antes de escribir**: por destino, si existe con contenido distinto ⇒ conflicto (se juntan todos
     y se lanza un solo `ErrorDeUso` listándolos); si existe igual ⇒ se omite la escritura pero cuenta como instalado;
     si el destino es un symlink, o el `realpath` del ancestro existente más profundo no queda dentro de
     `realpath($proyecto).'/'` ⇒ `ErrorDeUso`. Si el módulo trae
     `~\Aapp/Modulos/([A-Z][A-Za-z0-9]*)/Http/Middleware/FijarTenantEnPostgres\.php\z~`: `bootstrap/app.php` del
     proyecto debe existir y, salvo que ya contenga `\App\Modulos\{$1}\Http\Middleware\FijarTenantEnPostgres::class`,
     tener el ancla `->withMiddleware(function (Middleware $middleware) {` exactamente una vez; y
     `app/Providers/Filament/AdminPanelProvider.php` debe existir y, salvo que ya contenga esa clase, tener el ancla
     "->authMiddleware([\n                Authenticate::class," exactamente una vez. Si falla cualquiera ⇒
     `ErrorDeUso('<archivo> no tiene el ancla … : registrá a mano el middleware …')`, sin escribir nada.
  6. Escribir (`mkdir` recursivo + `file_put_contents`), registrar ServiceProvider: por cada ruta destino que cumpla
     `~\Aapp/Modulos/([A-Z][A-Za-z0-9]*)/([A-Z][A-Za-z0-9]*ServiceProvider)\.php\z~`, si existe
     `bootstrap/providers.php` y no contiene `App\Modulos\{$1}\{$2}::class`, insertar
     `    \App\Modulos\{$1}\{$2}::class,` antes del último `];`. Registrar el middleware de tenant (si el módulo
     lo trae) con `new ParchearPorAncla('bootstrap/app.php', '->withMiddleware(function (Middleware $middleware) {', $inserta)`
     y `aplicar()` + `verificar()` sobre un `Proyecto` armado desde la meta como en `ComandoAdd.php:117-131`;
     `$inserta = "\n        // Módulo {$slug} (scaffold module add): fija app.tenant_id por petición para la RLS de PostgreSQL.\n        \$middleware->web(append: [\\App\\Modulos\\{$S}\\Http\\Middleware\\FijarTenantEnPostgres::class]);\n"`.
     Si `bootstrap/app.php` ya contiene la clase, no se toca (idempotente aunque alguien haya movido la línea).
     Igual en el panel: `new ParchearPorAncla('app/Providers/Filament/AdminPanelProvider.php', "->authMiddleware([\n                Authenticate::class,", $insertaPanel)`
     con `$insertaPanel = "\n                // Módulo {$slug} (scaffold module add): app.tenant_id para la RLS de PostgreSQL.\n                \\App\\Modulos\\{$S}\\Http\\Middleware\\FijarTenantEnPostgres::class,"`;
     si el archivo ya contiene la clase, no se toca.
     Al final `Meta::agregarModulo($proyecto, $slug, $version, $archivosDestino)`.
  7. JSON: `{"ok":true,"command":"module add","slug":…,"version":…,"proyecto":…,"ya_instalado":bool,"archivos":[…],"omitidos":[…]}`.

Test primero — `tests/Generador/Importador/ModuleAddTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Generacion\Meta;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\Manifiesto;
use Generador\Operaciones\Proyecto;
use Generador\Registro\Registro;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

function proyectoParaModuleAdd(bool $conDataPy = false): string
{
    $dir = sys_get_temp_dir().'/module-add-'.bin2hex(random_bytes(4));
    mkdir("{$dir}/bootstrap", 0o755, true);
    mkdir("{$dir}/database/migrations", 0o755, true);
    file_put_contents("{$dir}/composer.json", "{}\n");
    file_put_contents("{$dir}/bootstrap/providers.php", "<?php\n\nreturn [\n    App\\Providers\\AppServiceProvider::class,\n];\n");
    mkdir("{$dir}/app/Providers/Filament", 0o755, true);
    file_put_contents("{$dir}/app/Providers/Filament/AdminPanelProvider.php", panelDePruebaParaModuleAdd(''));
    file_put_contents("{$dir}/bootstrap/app.php", "<?php\n\nuse Illuminate\\Foundation\\Application;\nuse Illuminate\\Foundation\\Configuration\\Middleware;\n\nreturn Application::configure(basePath: dirname(__DIR__))\n    ->withMiddleware(function (Middleware \$middleware) {\n        //\n    })\n    ->create();\n");
    if ($conDataPy) {
        mkdir("{$dir}/data-py", 0o755);
        file_put_contents("{$dir}/data-py/pyproject.toml", "[project]\nname = \"x\"\n");
    }
    $proyecto = new Proyecto(origen: base_path(), destino: $dir, nombre: 'Clinica', slug: 'clinica', entidad: Entidad::Hefesto, puertoApp: 8201, puertoDb: 8202);
    Meta::escribir($proyecto, Manifiesto::desdeArray(['esquema' => 1, 'nombre' => 'Clinica', 'entidad' => 'hefesto', 'puertos' => ['app' => 8201]]), Registro::desdeDirectorio(base_path('presets')));
    gitDeModuleAdd($dir, 'init', '-q');
    gitDeModuleAdd($dir, 'add', '-A');
    gitDeModuleAdd($dir, 'commit', '-qm', 'inicial');

    return $dir;
}

/** El bloque authMiddleware tal cual lo trae el scaffold (app/Providers/Filament/AdminPanelProvider.php:241-251). */
function panelDePruebaParaModuleAdd(string $extra): string
{
    return "<?php\n\nnamespace App\\Providers\\Filament;\n\nuse Filament\\Http\\Middleware\\Authenticate;\nuse Filament\\Panel;\nuse Filament\\PanelProvider;\n\nclass AdminPanelProvider extends PanelProvider\n{\n    public function panel(Panel \$panel): Panel\n    {\n        return \$panel\n            ->authMiddleware([\n                Authenticate::class,{$extra}\n                'sesion.acotada',\n                'mfa',\n            ]);\n    }\n}\n";
}

function gitDeModuleAdd(string $dir, string ...$args): Process
{
    $p = new Process(['git', '-c', 'user.name=Prueba', '-c', 'user.email=prueba@example.com', '-C', $dir, ...$args]);
    $p->mustRun();

    return $p;
}

function scaffoldDeModuleAdd(string $modulos, string ...$args): Process
{
    $p = new Process([PHP_BINARY, base_path('bin/scaffold'), ...$args], base_path(), ['SCAFFOLD_MODULOS_DIR' => $modulos, 'SCAFFOLD_RELOJ' => '2026-11-26T10:20:30']);
    $p->run();

    return $p;
}

/** @return array<string, string> */
function archivosDelModuloVeterinaria(string $modulos): array
{
    return json_decode((string) file_get_contents("{$modulos}/veterinaria/manifest.json"), true, flags: JSON_THROW_ON_ERROR)['archivos'];
}

beforeEach(function () {
    $this->modulos = sys_get_temp_dir().'/modulos-add-'.bin2hex(random_bytes(4));
    mkdir($this->modulos);
    scaffoldDeModuleAdd($this->modulos, 'import', '--desde-ir='.base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), '--json')->getExitCode() === 0 || throw new RuntimeException('no compiló el módulo de prueba');
    $this->proyecto = proyectoParaModuleAdd();
});

afterEach(function () {
    (new Filesystem)->remove([$this->modulos, $this->proyecto]);
});

it('copia el módulo, renombra las migraciones con la hora y lo anota en la meta', function () {
    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    $salida = json_decode($p->getOutput(), true);
    $origen = archivosDelModuloVeterinaria($this->modulos);
    $migraciones = preg_grep('~^database/migrations/~', array_keys($origen));

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($salida)->toMatchArray(['ok' => true, 'command' => 'module add', 'slug' => 'veterinaria', 'version' => '1.0.0', 'ya_instalado' => false])
        ->and($migraciones)->not->toBe([]);
    foreach ($migraciones as $ruta) {
        $nueva = preg_replace('~^database/migrations/(\d{4})_~', 'database/migrations/2026_11_26_102030_veterinaria_$1_', $ruta);
        expect(file_get_contents("{$this->proyecto}/{$nueva}"))->toBe(file_get_contents("{$this->modulos}/veterinaria/{$ruta}"));
    }
    foreach (array_keys($origen) as $ruta) {
        if (str_starts_with($ruta, 'app/') || str_starts_with($ruta, 'tests/')) {
            expect(file_get_contents("{$this->proyecto}/{$ruta}"))->toBe(file_get_contents("{$this->modulos}/veterinaria/{$ruta}"));
        }
        if (str_starts_with($ruta, 'data-py/')) {
            expect($salida['omitidos'])->toContain($ruta)
                ->and(file_exists("{$this->proyecto}/{$ruta}"))->toBeFalse();
        }
    }
    expect(Meta::leer($this->proyecto)['modulos']['veterinaria'])->toBe(['version' => '1.0.0', 'archivos' => $salida['archivos']])
        ->and(Meta::leer($this->proyecto)['esquema'])->toBe(1);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('con data-py en el proyecto copia también el Python del módulo', function () {
    $conPy = proyectoParaModuleAdd(true);
    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$conPy, '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and(json_decode($p->getOutput(), true)['omitidos'])->toBe([]);
    foreach (preg_grep('~^data-py/~', array_keys(archivosDelModuloVeterinaria($this->modulos))) as $ruta) {
        expect(is_file("{$conPy}/{$ruta}"))->toBeTrue();
    }
    (new Filesystem)->remove($conPy);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('la misma versión ya instalada sale 0 sin tocar nada, aunque el árbol esté sucio', function () {
    scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    $antes = gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput();
    $metaAntes = file_get_contents($this->proyecto.'/'.Meta::ARCHIVO);

    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and(json_decode($p->getOutput(), true))->toMatchArray(['ya_instalado' => true, 'archivos' => []])
        ->and(gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput())->toBe($antes)
        ->and(file_get_contents($this->proyecto.'/'.Meta::ARCHIVO))->toBe($metaAntes);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('otra versión instalada, conflicto de archivo, árbol sucio, módulo alterado o sin meta fallan sin escribir', function (Closure $preparar, string $mensaje) {
    $preparar($this->proyecto, $this->modulos);
    $estadoAntes = gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput();

    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');

    expect($p->getExitCode())->toBe(1)
        ->and($p->getOutput())->toBe('')
        ->and($p->getErrorOutput())->toContain($mensaje)
        ->and(glob("{$this->proyecto}/database/migrations/*veterinaria*"))->toBe([])
        ->and(gitDeModuleAdd($this->proyecto, 'status', '--porcelain')->getOutput())->toBe($estadoAntes);
})->with([
    'otra versión' => [function (string $proy) {
        Meta::agregarModulo($proy, 'veterinaria', '0.9.0', []);
        gitDeModuleAdd($proy, 'commit', '-qam', 'meta vieja');
    }, '0.9.0'],
    'conflicto' => [function (string $proy, string $mods) {
        $app = array_values(preg_grep('~^app/~', array_keys(archivosDelModuloVeterinaria($mods))))[0];
        mkdir(dirname("{$proy}/{$app}"), 0o755, true);
        file_put_contents("{$proy}/{$app}", "<?php // mío\n");
        gitDeModuleAdd($proy, 'add', '-A');
        gitDeModuleAdd($proy, 'commit', '-qm', 'archivo propio');
    }, 'app/'],
    'árbol sucio' => [fn (string $proy) => file_put_contents("{$proy}/sucio.txt", 'x'), 'no está limpio'],
    'módulo alterado' => [function (string $proy, string $mods) {
        $m = (glob("{$mods}/veterinaria/database/migrations/*.php") ?: [''])[0];
        file_put_contents($m, "<?php // roto\n");
    }, 'module verify'],
    'bootstrap/app.php sin ancla' => [function (string $proy) {
        file_put_contents("{$proy}/bootstrap/app.php", "<?php\n\nreturn 1;\n");
        gitDeModuleAdd($proy, 'commit', '-qam', 'app sin ancla');
    }, 'bootstrap/app.php'],
    'panel sin ancla' => [function (string $proy) {
        file_put_contents("{$proy}/app/Providers/Filament/AdminPanelProvider.php", "<?php\n\nreturn 1;\n");
        gitDeModuleAdd($proy, 'commit', '-qam', 'panel sin ancla');
    }, 'AdminPanelProvider.php'],
    'sin meta' => [function (string $proy) {
        unlink($proy.'/'.Meta::ARCHIVO);
        gitDeModuleAdd($proy, 'commit', '-qam', 'sin meta');
    }, Meta::ARCHIVO],
])->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('registra el ServiceProvider del módulo una sola vez si el módulo lo trae', function () {
    $proveedores = preg_grep('~^app/Modulos/[A-Z][A-Za-z0-9]*/[A-Z][A-Za-z0-9]*ServiceProvider\.php$~', array_keys(archivosDelModuloVeterinaria($this->modulos)));
    $antes = (string) file_get_contents("{$this->proyecto}/bootstrap/providers.php");

    scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    $despues = (string) file_get_contents("{$this->proyecto}/bootstrap/providers.php");

    if ($proveedores === []) {
        expect($despues)->toBe($antes);
    } else {
        foreach ($proveedores as $ruta) {
            $clase = 'App\\'.str_replace('/', '\\', substr($ruta, 4, -4)).'::class';
            expect(substr_count($despues, $clase))->toBe(1);
        }
    }
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('registra el middleware de tenant en el grupo web y en la pila autenticada del panel, una sola vez', function () {
    $rutas = preg_grep('~^app/Modulos/[A-Z][A-Za-z0-9]*/Http/Middleware/FijarTenantEnPostgres\.php$~', array_keys(archivosDelModuloVeterinaria($this->modulos)));
    expect($rutas)->toHaveCount(1, 'el IR veterinaria tiene multi_tenant_key: el carril 4 debe emitir FijarTenantEnPostgres');
    $clase = '\\App\\'.str_replace('/', '\\', substr(array_values($rutas)[0], 4, -4)).'::class';

    $rutaPanel = "{$this->proyecto}/app/Providers/Filament/AdminPanelProvider.php";

    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');
    $app = (string) file_get_contents("{$this->proyecto}/bootstrap/app.php");
    $panel = (string) file_get_contents($rutaPanel);
    scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and(substr_count($app, "\$middleware->web(append: [{$clase}]);"))->toBe(1)
        ->and(strpos($app, $clase))->toBeGreaterThan(strpos($app, '->withMiddleware(function (Middleware $middleware) {'))
        ->and(substr_count($panel, $clase))->toBe(1)
        ->and(strpos($panel, $clase))->toBeGreaterThan(strpos($panel, 'Authenticate::class,'))
        ->and(strpos($panel, $clase))->toBeLessThan(strpos($panel, "'sesion.acotada'"))
        ->and((string) file_get_contents("{$this->proyecto}/bootstrap/app.php"))->toBe($app)
        ->and((string) file_get_contents($rutaPanel))->toBe($panel);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('si el proyecto ya registró el middleware a mano, no lo duplica', function () {
    $rutas = preg_grep('~^app/Modulos/[A-Z][A-Za-z0-9]*/Http/Middleware/FijarTenantEnPostgres\.php$~', array_keys(archivosDelModuloVeterinaria($this->modulos)));
    $clase = '\\App\\'.str_replace('/', '\\', substr(array_values($rutas)[0], 4, -4)).'::class';
    $rutaPanel = "{$this->proyecto}/app/Providers/Filament/AdminPanelProvider.php";
    file_put_contents($rutaPanel, panelDePruebaParaModuleAdd("\n                {$clase},"));
    $app = "{$this->proyecto}/bootstrap/app.php";
    file_put_contents($app, str_replace("        //\n", "        \$middleware->web(append: [{$clase}]);\n", (string) file_get_contents($app)));
    gitDeModuleAdd($this->proyecto, 'commit', '-qam', 'registrado a mano');
    $panelAntes = (string) file_get_contents($rutaPanel);
    $appAntes = (string) file_get_contents($app);

    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$this->proyecto, '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and((string) file_get_contents($rutaPanel))->toBe($panelAntes)
        ->and((string) file_get_contents($app))->toBe($appAntes);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');

it('add sin --proyecto es error de uso', function () {
    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--json');

    expect($p->getExitCode())->toBe(1)
        ->and($p->getOutput())->toBe('');
});
```

Y `tests/Generador/Nucleo/MetaModulosTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Generacion\Meta;
use Symfony\Component\Filesystem\Filesystem;

it('agregarModulo suma módulos sin tocar el resto de la meta', function () {
    $dir = sys_get_temp_dir().'/meta-modulos-'.bin2hex(random_bytes(4));
    mkdir($dir);
    file_put_contents($dir.'/'.Meta::ARCHIVO, json_encode(['esquema' => 1, 'entidad' => 'hefesto', 'opcionales' => ['alfa' => '1.0.0']], JSON_THROW_ON_ERROR));

    Meta::agregarModulo($dir, 'veterinaria', '1.0.0', ['b.php', 'a.php']);
    Meta::agregarModulo($dir, 'ferias', '2.0.0', []);
    $meta = Meta::leer($dir);

    expect($meta['esquema'])->toBe(1)
        ->and($meta['opcionales'])->toBe(['alfa' => '1.0.0'])
        ->and($meta['modulos'])->toBe(['veterinaria' => ['version' => '1.0.0', 'archivos' => ['a.php', 'b.php']], 'ferias' => ['version' => '2.0.0', 'archivos' => []]])
        ->and(Meta::ESQUEMA)->toBe(1);
    (new Filesystem)->remove($dir);
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/ModuleAddTest.php tests/Generador/Nucleo` → verde (incluye `MetaTest` e `InfoYAddTest` sin cambios).
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador` → `[OK] No errors`.

Criterios: si algo falla no queda ningún archivo nuevo en el proyecto; reinstalar la misma versión es un no-op.

## Tarea 6: escáneres y cierre del plan

- `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` → verde (hoy tarda ~95 s en este equipo).
- `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`. Si el equipo está cargado y sale
  «Child process timed out after 600.0 seconds» (pasó el 26-nov con load 150), repetir con un neon temporal fuera
  del repo que incluya `phpstan.neon` y fije `parameters.parallel.processTimeout: 1800.0` (`-c <ese archivo>`).
- `./vendor/bin/pint --test` → `passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-cli-e2e final 'red-team-fuzzer .'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-cli-e2e final 'universal-pattern-detector --with-semgrep .'`
- Corregir cualquier hallazgo alto (salida 1) en archivos de este carril.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-cli-e2e <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias composer ni de Python. No tocar `presets/esquema.json` ni nada fuera de los archivos listados.
- Ningún test ejecuta `git clone` real ni sale a la red; los ejecutores se inyectan.

## Fuera de alcance

- Harness `cli-anything-hefesto` y empaquetado del extra `importer` (preset polars, workflows): plan `import-e2e-modulo`.
- `presets/modulos/veterinaria/` versionado, e2e de las 4 fixtures, portabilidad en PG17/MariaDB 11 y
  `scaffold test/lint/security`: plan `import-e2e-modulo`.
- Cambios en parsers, sintetizador o emisores (carriles 2-5), salvo la regex `_TOKEN` de `ir_validation.py` (Tarea 1) y nombres que haya que adaptar al empezar.
- `module remove`/actualización de versión de un módulo instalado.

PLAN_LISTO
