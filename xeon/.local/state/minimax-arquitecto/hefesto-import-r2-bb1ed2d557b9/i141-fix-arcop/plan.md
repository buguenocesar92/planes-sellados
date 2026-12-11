# Plan `i141-fix-arcop`: `module verify` acepta un `arcop` mal formado o falso en `manifest.json` (PR #141)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-import-r2`, rama `feature/scaffold-import-fixture-r2` (PR #141), base 884a65ec
(develop mergeado en la rama; no tocó los archivos de este plan; árbol limpio). Este plan va PRIMERO en la serie
(arcop → medios → credenciales → emisores-datos → stepup → llm-privacidad). Origen: revisión de otra casa (Codex), informe
`~/Dev/reports/personal/hefesto-141-revision-otra-casa/import-ir-contrato.md`, hallazgos A (medio) y B (bajo).
Constructor: Codex en opción B (solo edita las rutas permitidas; un script determinista corre los `verificar.sh`
literales y commitea). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`). Todos los comandos se corren desde la raíz del worktree.

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en `critica-codex.txt`
(veredicto literal: `CRITICA: OBJECIONES`). Objeciones incorporadas:

1. Tests de forma sin `toContain`: cada caso compara la lista COMPLETA de errores (`toBe` con el arreglo exacto, en el
   orden en que los emite el verificador); los tres errores del «hallazgo» son un solo caso.
2. Tarea 2 agrega un segundo módulo no veterinario (`multitenant_sin_rls`, slug `academia`, mapa
   `{"Alumno":{"email":...}}`) con caso positivo y negativo, para que no valga una derivación hecha a medida de un fixture.
3. Se quita «sellado»: el cambio cierra la adulteración aislada de `arcop`, no la autenticidad del módulo (ver
   «Fuera de alcance»).
4. `moduloConArcop()` comprueba con `expect` que `ir_sha256` y `archivos` quedan idénticos antes y después.
5. Pint: `vendor/bin/pint --dirty --format agent` antes de cada commit; el `--test` queda como verde.
6. Base actualizada a 884a65ec; las comprobaciones de commits usan `HEAD~1`/`HEAD~2`.

Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

### A — `arcop` del manifiesto sin validación estructural ni de coherencia (entra)

- `generador/Importador/VerificadorDeModulo.php:162-164` solo exige que `arcop` sea un arreglo PHP que no sea lista
  no vacía. No mira nombres de entidad o campo, ni el tipo de `exportable`, ni el enum de `erasable`, ni propiedades
  extra, y como el manifiesto se decodifica con `assoc=true` (`:105`), `[]` pasa por `{}` en cualquier nivel.
- El contrato ya es estricto: `schemas/ir/manifiesto-modulo-v1.schema.json:19-35` (entidad `^[A-Z][A-Za-z0-9]{0,63}$`,
  campo `^[a-z][a-z0-9_]{0,62}$`, `exportable` boolean, `erasable` en `purge|anonymize|retain_legal|not_applicable`,
  `additionalProperties: false`, ambos requeridos). El docblock de `validarManifiesto` (`:121`) dice que es «validación a
  mano» de ese esquema: el código no cumple su propio contrato. El esquema no cambia: no hay trabajo de paridad
  TypeSpec/Rust/TS ni dorados afectados.
- Quién escribe `arcop`: `generador/Importador/Compilador.php:223` con `Compilador::arcop()` (`:229-249`, privado),
  derivado de `security.arcop_exportable/arcop_erasable` del IR (mismo enum en `modulo-ir-v1.schema.json:171-172`).
  `{}` cuando no hay campos (`:248`). `ModeloEloquentEmitter.php:205-206` usa los mismos valores para el modelo.
- `arcop` no entra en ningún hash (`ir_sha256` cubre el IR; `archivos` cubre lo emitido). Por eso, además de la forma,
  un `arcop` bien formado pero falso (p. ej. `exportable:false` en `tutor_rut`) también pasa hoy. Se cierra exigiendo
  que sea idéntico al que `Compilador::arcop()` deriva del IR ya validado y cuyo hash coincide con `ir_sha256` (coherencia interna, no autenticidad). Hoy nadie en código lee el
  `arcop` del manifiesto (grep de `arcop` en `generador/`: solo `Compilador.php` y `VerificadorDeModulo.php`); es el
  registro ARCOP auditable del módulo (Ley 21.719) y `verify` promete «exactamente lo que `scaffold import` emitió»
  (docblock `:17-18`).
- No hay validador JSON Schema en `vendor/` (ni opis ni justinrainbow). `ValidadorIr` es un subconjunto propio pensado
  para el IR: `errores()` corre además reglas condicionales y semánticas del IR y `forma()` no recorre
  `additionalProperties`, así que no distingue `{"Paciente":[]}`. Decisión: seguir el patrón existente (validación a
  mano en `VerificadorDeModulo`), recorriendo el JSON decodificado con `assoc=false` para distinguir `{}` de `[]`.
  Reutilizar `ValidadorIr` exigiría tocar su motor; no se justifica para un subárbol de tres niveles.
- Rojo reproducido sin tocar el repo (4-dic): módulo `veterinaria` compilado en el scratchpad
  (`/tmp/claude-1000/-home-cesar-Dev/5cd83131-49cf-4f81-b64c-4c7d2aa7d02f/scratchpad/arcop/armar.php`) y solo `arcop`
  reemplazado (`adulterar.php`, hashes intactos). `SCAFFOLD_MODULOS_DIR=<scratch>/mods php bin/scaffold module verify
  veterinaria --json` da `{"ok":true,...,"errores":[]}` y salida 0 con cada uno de:
  `{"Paciente":{"rut":{"exportable":"no","erasable":"invalido","extra":1}}}`, `[]`, `{"Paciente":[]}`,
  `{"paciente":{"tutor_rut":{"exportable":true,"erasable":"purge"}}}` y
  `{"Paciente":{"tutor_rut":{"exportable":false,"erasable":"purge"}}}`.
- Módulos reales que pasan por `verify`: `tests/Generador/fixtures/modulos/veterinaria` (`ModuloVeterinariaVersionadoTest.php:16-20`)
  tiene `arcop` idéntico (`===`) al derivado del IR (comprobado con `coherencia.php` del scratchpad); el compilado de
  `minimo.json` emite `"arcop": {}`. `presets/modulos/{requerimientos,soporte}` no son módulos importados (no tienen
  `manifest.json` ni IR): no cambian.
- Los tests de `ComandoModuleTest.php` muestran hoy 13 avisos `file_get_contents(<worktree>/.env)` con salida 0:
  el worktree no tiene `.env`. Es del entorno, no del plan; no se crea `.env`.

### B — `source.file` acepta rutas absolutas o con `..` (queda FUERA)

`schemas/ir/modulo-ir-v1.schema.json:235-243` (`$defs/source`, usado en `:80` por cada entidad) solo exige
`minLength: 1`. Se buscó todo uso de `source`/`file` en PHP, Python, JS/TS, Rust y TypeSpec:

- PHP: ningún archivo de `generador/`, `bin/` ni `packages/` lee `entities[*].source` (`grep -rnE "\['source'\]|'source' *=>|->source\b"`
  solo da `generador/Consola/CompiladorDeEsquemasUi.php:74`, que es otro JSON —la salida de `tools/compilar-esquemas-ui.mjs`—
  y solo lo imprime). `ModuloIr.php` no expone `source` (solo `sourceStack()`, `:68`). Ningún emisor lo usa: el test
  `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:226-241` mete `*/ system('id'); /*` en
  `entities[0].source.file` y comprueba que no llega a ningún archivo emitido.
- Python (`data-py`): el valor nace en `hefesto_data/importer/parsers/base.py:95` desde la ruta relativa que arma
  `scanner.py:73-74` (`ruta.relative_to(raiz)`, con chequeo de que no escape de la raíz en `:81`); luego solo se
  interpola en avisos de texto (`scanner.py:212-216`, `summary.py:110`) y se copia al IR (`synthesizer.py:280`).
  `overlay.py:117` lo excluye de lo que ve el LLM. Nunca se usa para `open`, `Path`, `read_*` ni copia.
- JS/TS/Rust/TypeSpec: `core-rs/` no lo menciona; `schemas/ir/modulo-ir.tsp:175-178` solo declara `model Source`.
- `module add` copia solo lo que está en `manifest.json#/archivos`, cuyo patrón ya prohíbe `/` inicial y `..`
  (`VerificadorDeModulo.php:30`, `manifiesto-modulo-v1.schema.json:38`).

Conclusión: `source.file` es metadato de procedencia que solo se imprime o se copia; no hay lectura de archivos con
él, así que no hay path traversal y B no sube. Endurecer el patrón obligaría a tocar el esquema, el `.tsp` espejo y
la paridad Rust/Python/PHP sin cerrar ningún vector: queda en «Fuera de alcance».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos validaciones más dentro del verificador existente, con el
  mismo estilo de «validación a mano» que ya usa para el resto del manifiesto.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.github/`, `.githooks/`
  ni la skill (`/home/cesar/.claude/skills/**`).
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`.
- No crear `.env` para silenciar los avisos de `file_get_contents(.env)`.
- Solo se editan las rutas permitidas de cada tarea. En particular no se tocan `ModeloEloquentEmitter.php`,
  `MigracionPortableEmitter.php`, `FastApiModuleEmitter.php` ni `data-py/**/security_tagger.py` (otros planes en
  paralelo), ni `schemas/**`.

## Hooks omitidos

Ninguno.

## Tarea 1 — Validación estructural estricta de `arcop`

**Rutas permitidas:** `generador/Importador/VerificadorDeModulo.php`, `tests/Generador/Importador/ComandoModuleTest.php`.

**Pasos**

1. Al final de `tests/Generador/Importador/ComandoModuleTest.php` (después del último `->with(...)`), agregar tal
   cual (los `use` necesarios ya están en el archivo):

```php

/**
 * Reemplaza solo `arcop` en el manifest.json del módulo y comprueba que `ir_sha256` y `archivos` no cambian.
 */
function moduloConArcop(string $dir, string $arcop): void
{
    $antes = json_decode((string) file_get_contents("{$dir}/manifest.json"), false, flags: JSON_THROW_ON_ERROR);
    $manifiesto = json_decode((string) file_get_contents("{$dir}/manifest.json"), false, flags: JSON_THROW_ON_ERROR);
    $manifiesto->arcop = json_decode($arcop, false, flags: JSON_THROW_ON_ERROR);
    file_put_contents("{$dir}/manifest.json", json_encode($manifiesto, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)."\n");
    $despues = json_decode((string) file_get_contents("{$dir}/manifest.json"), false, flags: JSON_THROW_ON_ERROR);

    expect($despues->ir_sha256)->toBe($antes->ir_sha256)
        ->and($despues->archivos)->toEqual($antes->archivos);
}

/**
 * @param  list<array{0: string, 1: string}>  $pares  [ruta JSON Pointer dentro del manifiesto, mensaje]
 * @return list<array{codigo: string, ruta: string, mensaje: string}>
 */
function erroresDeArcop(array $pares): array
{
    return array_map(fn (array $par) => ['codigo' => 'manifiesto_invalido', 'ruta' => "manifest.json#{$par[0]}", 'mensaje' => $par[1]], $pares);
}

it('verify rechaza un arcop mal formado con exactamente los errores esperados aunque los hashes estén intactos', function (string $arcop, array $pares) {
    moduloConArcop(moduloDePrueba($this->modulos), $arcop);
    $p = binarioDeModule($this->modulos, 'verify', 'veterinaria', '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(1, $p->getOutput())
        ->and($salida['ok'])->toBeFalse()
        ->and($salida['errores'])->toBe(erroresDeArcop($pares));
})->with([
    'hallazgo: tres errores del mismo campo' => ['{"Paciente":{"rut":{"exportable":"no","erasable":"invalido","extra":1}}}', [
        ['/arcop/Paciente/rut/extra', 'propiedad no permitida'],
        ['/arcop/Paciente/rut/exportable', 'debe ser booleano'],
        ['/arcop/Paciente/rut/erasable', 'debe ser uno de: purge, anonymize, retain_legal, not_applicable'],
    ]],
    'exportable numérico' => ['{"Paciente":{"tutor_rut":{"exportable":1,"erasable":"anonymize"}}}', [['/arcop/Paciente/tutor_rut/exportable', 'debe ser booleano']]],
    'exportable ausente' => ['{"Paciente":{"tutor_rut":{"erasable":"anonymize"}}}', [['/arcop/Paciente/tutor_rut/exportable', 'debe ser booleano']]],
    'erasable null' => ['{"Paciente":{"tutor_rut":{"exportable":true,"erasable":null}}}', [['/arcop/Paciente/tutor_rut/erasable', 'debe ser uno de: purge, anonymize, retain_legal, not_applicable']]],
    'erasable ausente' => ['{"Paciente":{"tutor_rut":{"exportable":true}}}', [['/arcop/Paciente/tutor_rut/erasable', 'debe ser uno de: purge, anonymize, retain_legal, not_applicable']]],
    'arcop lista vacía' => ['[]', [['/arcop', 'debe ser un objeto']]],
    'arcop lista' => ['[{"tutor_rut":{"exportable":true,"erasable":"anonymize"}}]', [['/arcop', 'debe ser un objeto']]],
    'arcop null' => ['null', [['/arcop', 'debe ser un objeto']]],
    'arcop texto' => ['"x"', [['/arcop', 'debe ser un objeto']]],
    'entidad lista vacía' => ['{"Paciente":[]}', [['/arcop/Paciente', 'debe ser un objeto']]],
    'campo lista vacía' => ['{"Paciente":{"tutor_rut":[]}}', [['/arcop/Paciente/tutor_rut', 'debe ser un objeto']]],
    'campo booleano' => ['{"Paciente":{"tutor_rut":true}}', [['/arcop/Paciente/tutor_rut', 'debe ser un objeto']]],
    'entidad en minúscula' => ['{"paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"}}}', [['/arcop/paciente', 'nombre de entidad inválido']]],
    'entidad con barra' => ['{"Pa/ciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"}}}', [['/arcop/Pa~1ciente', 'nombre de entidad inválido']]],
    'campo con guion' => ['{"Paciente":{"tutor-rut":{"exportable":true,"erasable":"anonymize"}}}', [['/arcop/Paciente/tutor-rut', 'nombre de campo inválido']]],
    'campo numérico' => ['{"Paciente":{"0":{"exportable":true,"erasable":"anonymize"}}}', [['/arcop/Paciente/0', 'nombre de campo inválido']]],
    'entidad y campo inválidos a la vez' => ['{"paciente":{"tutor-rut":{"exportable":true,"erasable":"anonymize"}}}', [
        ['/arcop/paciente', 'nombre de entidad inválido'],
        ['/arcop/paciente/tutor-rut', 'nombre de campo inválido'],
    ]],
]);

it('verify --json aprueba un módulo sin campos ARCOP, cuyo arcop es {}', function () {
    $ir = ModuloIr::desdeArchivo(base_path('tests/Generador/fixtures/ir/validos/minimo.json'), ValidadorIr::delScaffold(base_path()));
    (new Compilador)->compilar($ir, $this->modulos, false);
    $p = binarioDeModule($this->modulos, 'verify', 'notas', '--json');

    expect((string) file_get_contents("{$this->modulos}/notas/manifest.json"))->toContain('"arcop": {},')
        ->and($p->getExitCode())->toBe(0, $p->getOutput())
        ->and(json_decode($p->getOutput(), true))->toBe(['ok' => true, 'command' => 'module verify', 'slug' => 'notas', 'errores' => []]);
});
```

   Los tests no se ajustan después. Si alguno no puede pasar con el código del paso 3, escribir `bloqueo.md` y PARAR.

2. Rojo (con los tests ya agregados y `VerificadorDeModulo.php` sin tocar):
   `bash "$S/verificar.sh" i141-fix-arcop 1 --rojo '~/bin/carga-segura i141-arcop-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoModuleTest.php'`
   → el comando sale 1 (fallan 14 de los 17 casos de «mal formado»; `arcop lista`, `arcop null` y `arcop texto` ya los rechaza el código actual con ese mismo error y quedan como guardas; el positivo de `{}` pasa).

3. Editar `generador/Importador/VerificadorDeModulo.php`, exactamente así:

   a. Después de `use SplFileInfo;` (`:14`) agregar la línea `use stdClass;`.

   b. Después de `private const SHA256 = '/^[0-9a-f]{64}$/D';` (`:32`) agregar:

```php

    private const ENTIDAD_ARCOP = '/^[A-Z][A-Za-z0-9]{0,63}$/D';

    private const CAMPO_ARCOP = '/^[a-z][a-z0-9_]{0,62}$/D';

    private const BORRADO_ARCOP = ['purge', 'anonymize', 'retain_legal', 'not_applicable'];
```

   c. En `leerManifiesto()`, dentro del `try` (`:104-106`), justo después de
      `$datos = json_decode($contenido, true, flags: JSON_THROW_ON_ERROR);` agregar
      `$crudo = json_decode($contenido, false, flags: JSON_THROW_ON_ERROR);`
      y cambiar `return $this->validarManifiesto($datos);` (`:117`) por
      `return $this->validarManifiesto($datos, $crudo);`.

   d. En el docblock de `validarManifiesto()` (`:120-125`), después de la línea `@param  array<mixed>  $datos` agregar
      `     * @param  mixed  $crudo  el mismo JSON decodificado con assoc=false: distingue {} de []`
      y cambiar la firma a `private function validarManifiesto(array $datos, mixed $crudo): ?array`.

   e. Reemplazar las líneas `:162-164`:

```php
        if (array_key_exists('arcop', $datos) && (! is_array($datos['arcop']) || array_is_list($datos['arcop']) && $datos['arcop'] !== [])) {
            $invalido('/arcop', 'debe ser un objeto');
        }
```

      por:

```php
        if (array_key_exists('arcop', $datos)) {
            $this->validarArcop($crudo instanceof stdClass && property_exists($crudo, 'arcop') ? $crudo->arcop : null);
        }
```

   f. Inmediatamente después del cierre de `validarManifiesto()` (antes del docblock de `compararIdentidad`), agregar:

```php

    /**
     * `arcop` de `schemas/ir/manifiesto-modulo-v1.schema.json`: objeto de entidades, cada una objeto
     * de campos, cada campo `{exportable: bool, erasable: enum}` sin otras propiedades. Recorre el
     * JSON decodificado con assoc=false para que `[]` no pase por `{}`.
     */
    private function validarArcop(mixed $arcop): void
    {
        if (! $arcop instanceof stdClass) {
            $this->manifiestoInvalido('/arcop', 'debe ser un objeto');

            return;
        }
        foreach ((array) $arcop as $entidad => $campos) {
            $entidad = (string) $entidad;
            $rutaEntidad = '/arcop/'.self::segmento($entidad);
            if (preg_match(self::ENTIDAD_ARCOP, $entidad) !== 1) {
                $this->manifiestoInvalido($rutaEntidad, 'nombre de entidad inválido');
            }
            if (! $campos instanceof stdClass) {
                $this->manifiestoInvalido($rutaEntidad, 'debe ser un objeto');

                continue;
            }
            foreach ((array) $campos as $campo => $politica) {
                $campo = (string) $campo;
                $rutaCampo = $rutaEntidad.'/'.self::segmento($campo);
                if (preg_match(self::CAMPO_ARCOP, $campo) !== 1) {
                    $this->manifiestoInvalido($rutaCampo, 'nombre de campo inválido');
                }
                if (! $politica instanceof stdClass) {
                    $this->manifiestoInvalido($rutaCampo, 'debe ser un objeto');

                    continue;
                }
                $this->validarPoliticaArcop($politica, $rutaCampo);
            }
        }
    }

    private function validarPoliticaArcop(stdClass $politica, string $ruta): void
    {
        foreach (array_keys((array) $politica) as $clave) {
            $clave = (string) $clave;
            if (! in_array($clave, ['exportable', 'erasable'], true)) {
                $this->manifiestoInvalido($ruta.'/'.self::segmento($clave), 'propiedad no permitida');
            }
        }
        if (! property_exists($politica, 'exportable') || ! is_bool($politica->exportable)) {
            $this->manifiestoInvalido("{$ruta}/exportable", 'debe ser booleano');
        }
        if (! property_exists($politica, 'erasable') || ! in_array($politica->erasable, self::BORRADO_ARCOP, true)) {
            $this->manifiestoInvalido("{$ruta}/erasable", 'debe ser uno de: '.implode(', ', self::BORRADO_ARCOP));
        }
    }

    private function manifiestoInvalido(string $ruta, string $mensaje): void
    {
        $this->error('manifiesto_invalido', self::MANIFIESTO.'#'.$ruta, $mensaje);
    }

    /** Un segmento de JSON Pointer (RFC 6901). */
    private static function segmento(string $clave): string
    {
        return str_replace(['~', '/'], ['~0', '~1'], $clave);
    }
```

   Nada más cambia en el archivo (las rutas de `/archivos` de `:173` y `:176` se quedan como están).

4. `vendor/bin/pint --dirty --format agent` (formatea; solo deben quedar modificados esos dos archivos: comprobar con
   `git status --short`).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(importador): module verify valida arcop del manifiesto contra el esquema (forma, nombres, tipos y enum)" --only -- generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php`

6. Verdes, cada uno con `1`, en este orden (`bash "$S/verificar.sh" i141-fix-arcop 1 '<cmd>'`):
   - `~/bin/carga-segura i141-arcop-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoModuleTest.php`
   - `~/bin/carga-segura i141-arcop-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php`
   - `~/bin/carga-segura i141-arcop-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `vendor/bin/pint --test generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php "`
   - `! git diff HEAD~1 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`

## Tarea 2 — `arcop` idéntico al que se deriva del IR

**Rutas permitidas:** `generador/Importador/Compilador.php`, `generador/Importador/VerificadorDeModulo.php`,
`tests/Generador/Importador/ComandoModuleTest.php`.

**Pasos**

1. Al final de `tests/Generador/Importador/ComandoModuleTest.php` agregar tal cual. El JSON de referencia es el
   `arcop` que emite hoy el fixture `veterinaria`
   (`{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}`):

```php

it('verify rechaza un arcop bien formado que no coincide con el que se deriva del IR', function (string $arcop) {
    moduloConArcop(moduloDePrueba($this->modulos), $arcop);
    $p = binarioDeModule($this->modulos, 'verify', 'veterinaria', '--json');

    expect($p->getExitCode())->toBe(1, $p->getOutput())
        ->and(json_decode($p->getOutput(), true)['errores'])->toBe([
            ['codigo' => 'arcop_distinto', 'ruta' => 'manifest.json#/arcop', 'mensaje' => 'el mapa ARCOP no coincide con el que se deriva de modulo.ir.json'],
        ]);
})->with([
    'exportable rebajado' => ['{"Paciente":{"tutor_rut":{"exportable":false,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}'],
    'borrado cambiado' => ['{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"retain_legal"},"tutor_telefono":{"exportable":true,"erasable":"purge"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}'],
    'campo omitido' => ['{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}'],
    'campo inventado' => ['{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"},"nombre":{"exportable":true,"erasable":"purge"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}'],
    'entidad omitida' => ['{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"}}}'],
    'vacío' => ['{}'],
    'orden alterado' => ['{"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}},"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"}}}'],
]);

it('verify aprueba el arcop reescrito con el mismo contenido que emitió el compilador', function () {
    moduloConArcop(moduloDePrueba($this->modulos), '{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}');
    $p = binarioDeModule($this->modulos, 'verify', 'veterinaria', '--json');

    expect($p->getExitCode())->toBe(0, $p->getOutput())
        ->and(json_decode($p->getOutput(), true))->toBe(['ok' => true, 'command' => 'module verify', 'slug' => 'veterinaria', 'errores' => []]);
});
```


```php

/** Compila el fixture `multitenant_sin_rls` (slug `academia`, arcop distinto de veterinaria y no vacío). */
function moduloAcademia(string $raiz): string
{
    $ir = ModuloIr::desdeArchivo(base_path('tests/Generador/fixtures/ir/validos/multitenant_sin_rls.json'), ValidadorIr::delScaffold(base_path()));
    (new Compilador)->compilar($ir, $raiz, false);

    return "{$raiz}/academia";
}

it('verify aprueba academia, un módulo no veterinario con arcop no vacío, y rechaza su arcop adulterado', function (string $arcop, bool $aprueba) {
    $dir = moduloAcademia($this->modulos);
    expect(json_decode((string) file_get_contents("{$dir}/manifest.json"), true)['arcop'])
        ->toBe(['Alumno' => ['email' => ['exportable' => true, 'erasable' => 'purge']]]);
    moduloConArcop($dir, $arcop);
    $p = binarioDeModule($this->modulos, 'verify', 'academia', '--json');
    $errores = json_decode($p->getOutput(), true)['errores'];

    expect($p->getExitCode())->toBe($aprueba ? 0 : 1, $p->getOutput())
        ->and($errores)->toBe($aprueba ? [] : [
            ['codigo' => 'arcop_distinto', 'ruta' => 'manifest.json#/arcop', 'mensaje' => 'el mapa ARCOP no coincide con el que se deriva de modulo.ir.json'],
        ]);
})->with([
    'tal como lo emitió el compilador' => ['{"Alumno":{"email":{"exportable":true,"erasable":"purge"}}}', true],
    'exportable rebajado' => ['{"Alumno":{"email":{"exportable":false,"erasable":"purge"}}}', false],
    'borrado cambiado' => ['{"Alumno":{"email":{"exportable":true,"erasable":"anonymize"}}}', false],
    'vacío' => ['{}', false],
    'el arcop de veterinaria' => ['{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"},"tutor_telefono":{"exportable":true,"erasable":"purge"}},"AtencionClinica":{"diagnostico":{"exportable":true,"erasable":"retain_legal"}}}', false],
]);
```

   Los tests no se ajustan después. Si alguno no puede pasar con el código del paso 3, escribir `bloqueo.md` y PARAR.

2. Rojo (tests agregados, código sin tocar):
   `bash "$S/verificar.sh" i141-fix-arcop 2 --rojo '~/bin/carga-segura i141-arcop-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoModuleTest.php'`
   → sale 1 (fallan los 7 casos de «no coincide» de veterinaria y los 4 negativos de academia; los dos positivos pasan).

3. Editar:

   a. `generador/Importador/Compilador.php:233`: cambiar `private static function arcop(ModuloIr $ir): array|object`
      por `public static function arcop(ModuloIr $ir): array|object`. Nada más cambia en ese archivo.

   b. `generador/Importador/VerificadorDeModulo.php`: reemplazar en todo el archivo (5 apariciones, `:90`, `:124`,
      `:186`, `:191`, `:210` antes de la Tarea 1) el texto
      `ir_sha256: string, archivos: array<string, string>}` por
      `ir_sha256: string, arcop: array<mixed>, archivos: array<string, string>}`.

   c. En `verificar()`, justo después de `$this->compararIdentidad($slugDelDirectorio, $manifiesto, $modulo);`
      agregar la línea `            $this->compararArcop($manifiesto, $modulo);`.

   d. Inmediatamente después del cierre de `compararIdentidad()` agregar:

```php

    /**
     * `arcop` no entra en ningún hash: se exige idéntico (valores, tipos y orden) al que
     * {@see Compilador::arcop()} deriva del IR validado, cuyo hash coincide con `ir_sha256` (coherencia interna del módulo, no autenticidad).
     *
     * @param  array{slug: string, version: string, ir_sha256: string, arcop: array<mixed>, archivos: array<string, string>}  $manifiesto
     */
    private function compararArcop(array $manifiesto, ?ModuloIr $modulo): void
    {
        if ($modulo === null) {
            return;
        }
        $esperado = Compilador::arcop($modulo);
        if ($manifiesto['arcop'] !== (is_array($esperado) ? $esperado : [])) {
            $this->error('arcop_distinto', self::MANIFIESTO.'#/arcop', 'el mapa ARCOP no coincide con el que se deriva de modulo.ir.json');
        }
    }
```

   (`Compilador` está en el mismo espacio de nombres `Generador\Importador`: no lleva `use`.)

4. `vendor/bin/pint --dirty --format agent` (formatea; solo deben quedar modificados esos tres archivos: comprobar con
   `git status --short`).

5. Commit:
   `git -c core.fsmonitor=false commit -m "fix(importador): module verify exige que arcop del manifiesto coincida con el derivado del IR, porque no lo cubre ningún hash" --only -- generador/Importador/Compilador.php generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php`

6. Verdes con `2` y después con `final`, en este orden:
   - `~/bin/carga-segura i141-arcop-pest -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador/ComandoModuleTest.php`
   - `~/bin/carga-segura i141-arcop-pest-mod -- env DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/ImportadorUniversalTest.php`
   - `~/bin/carga-segura i141-arcop-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   - `vendor/bin/pint --test generador/Importador/Compilador.php generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php`
   - `test "$(git diff --name-only HEAD~1 HEAD | sort | tr "\n" " ")" = "generador/Importador/Compilador.php generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php "`
   - `test "$(git diff --name-only HEAD~2 HEAD | sort | tr "\n" " ")" = "generador/Importador/Compilador.php generador/Importador/VerificadorDeModulo.php tests/Generador/Importador/ComandoModuleTest.php "`
   - `! git diff HEAD~2 HEAD | grep -E "^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)"`
   - `git diff HEAD~1 HEAD -- generador/Importador/Compilador.php | grep -cE "^[-+] " | grep -qx 2`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

## Criterios de aceptación

- Dos commits nuevos sobre 884a65ec (más solo commits de `.superpowers/`, si los hay), con exactamente las rutas de
  cada tarea. `schemas/**`, `data-py/**`, `.github/**` y los emisores no cambian.
- `module verify --json` sale 1 con `manifiesto_invalido` y la ruta JSON Pointer exacta para cada violación de forma
  de `arcop` (tipo, enum, propiedad extra, requeridos, `[]` frente a `{}` en los tres niveles, nombres), y con
  `arcop_distinto` para un `arcop` bien formado que no es el derivado del IR. Sale 0 con los módulos compilados
  (`veterinaria`, `academia` con `Alumno.email`, `minimo` con `"arcop": {}`) y con `tests/Generador/fixtures/modulos/veterinaria`.
- `verificacion.txt` tiene los dos rojos (`--rojo` de las tareas 1 y 2) y todos los verdes de la Tarea 1 con `1`, y
  de la Tarea 2 con `2` y con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push a la rama del PR)

`gh pr checks 141` con su código de salida, `headRefOid` igual al HEAD local, y estos 9 jobs comprobados por nombre,
todos en bucket `pass` (un `cancelled` o `skipping` no cuenta como verde): "Pint + Pest", "Tests, tipos y seguridad
del motor de datos", "Secretos (gitleaks)", "Proyecto generado (mariadb, stan + test)", "Proyecto generado (postgres,
stan + test)", "Proyecto generado con los tres flags, de punta a punta", "Paridad Rust/Wasm, Python y PHP", "Política
de workflows", "Trivy (vulnerabilidades)".

## Fuera de alcance

- Hallazgo B (`source.file` sin patrón de ruta relativa): es metadato que solo se imprime o se copia (ver
  Diagnóstico); no se toca `schemas/ir/modulo-ir-v1.schema.json`, el `.tsp` espejo ni la paridad.
- Distinguir `[]` de `{}` en `archivos` y en la raíz del manifiesto (mismo patrón que `arcop`, pero un `archivos: []`
  solo puede declarar menos, y `recorrer()` marca todo archivo no declarado).
- Autenticidad del módulo: este cambio cierra la adulteración aislada de `arcop`, no que el módulo sea auténtico.
  `ir_sha256` vive en el mismo `manifest.json` mutable: quien reescriba de forma coherente IR, hash, archivos y `arcop`
  pasa `verify` (y `module add` volvería a derivar todo desde ese IR). Firmar o anclar el módulo es otro trabajo.
- Cambiar `Compilador::arcop()` (su semántica) o el esquema del manifiesto.
- Los avisos `file_get_contents(.env)` de la suite en el worktree.
- Push, final remoto y merge de #141: los hace el arquitecto.

PLAN_LISTO
