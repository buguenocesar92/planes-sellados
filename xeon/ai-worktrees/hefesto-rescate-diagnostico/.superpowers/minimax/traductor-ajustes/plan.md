# traductor-ajustes — ajustes sobre los contratos y el oráculo en proceso (E1, carril corto)

Repo: hefesto-scaffold, worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1`,
base `cfca3da9` (con `traductor-contratos` y `traductor-oraculo-proceso` aprobados e integrados).
Spec: `docs/superpowers/specs/2026-11-30-traductor-universal-design.md` (§6.2 IR, §6.4 oráculo, §8 seguridad, §13 fila
del step-up MFA). Solo commits locales, uno por tarea, en español, sin atribución a IA. Sin push, PR ni CI.

Abreviaturas usadas en los comandos (escribirlas completas al ejecutar):
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
- Los comandos de data-py corren con `env -C data-py uv run --locked --all-extras …`, porque `verificar.sh` ejecuta
  desde la raíz del repo.

Reglas duras para el constructor:
- Una invocación del constructor sigue con **todas** las tareas pendientes, en orden, hasta la 5; no se detiene tras
  una sola. La cola de `carga-segura` se espera.
- Toda verificación va con `bash $S/verificar.sh traductor-ajustes <N> [--rojo] '<comando>'`, con el **número de la
  tarea**. La Tarea 5 (cierre) registra sus verificaciones con `5`, **no** con `final`.
- `verificacion.txt` no se edita nunca a mano: ni borrar, ni renombrar marcas, ni «retirar» entradas. Si un comando
  salió distinto de 0, se corrige la causa y se repite **el mismo comando, letra por letra, con el mismo número de
  tarea** (la compuerta toma el último resultado de cada par tarea+comando; un nombre nuevo deja el rojo vivo).
  Si un comando del plan no puede salir 0 por una causa ajena al carril, se escribe en `bloqueo.md` y se sigue.
- Todo `pest`, `phpstan`, `pint`, `pytest`, `uv`, `ruff`, `mypy`, `bandit` y los escáneres van por
  `~/bin/carga-segura <nombre> -- <cmd>`. Prohibido exportar o pasar `CARGA_MAX_*` u otra variable `CARGA_*`.
  Un trabajo pesado a la vez. Los comandos largos se lanzan de modo que no los mate el límite de tiempo de la
  herramienta (segundo plano y esperar), para no dejar marcas `inicio` sin `fin`.
- PHPStan corre **siempre sobre el proyecto completo**: `./vendor/bin/phpstan analyse --memory-limit=2G`. Nunca
  acotado a un subdirectorio.
- Python: líneas y docstrings de 100 columnas como máximo (ruff E501). Está permitido pasar `ruff format` y
  `ruff check --fix --select I` sobre los archivos tocados (solo formato y orden de imports); nunca `# noqa` ni
  cambiar lo que un test afirma. PHP: `./vendor/bin/pint` sobre los archivos tocados.
- Los tests de este plan se transcriben tal cual. No se tocan sus aserciones ni las de los tests ya aprobados, **salvo
  los reemplazos que este plan dicta de forma literal** (tres en `EsquemasTraductorTest.php`, uno en
  `test_oraculo_sandbox.py`).
- Ninguna aserción puede depender de que el checkout esté fuera del HOME (este worktree vive bajo el HOME).
- Commits: `git add -- <rutas>` y luego `git commit --only -m "<mensaje>" -- <rutas>` (el índice es compartido). Mensaje
  en español, sin `Co-Authored-By` ni mención alguna a herramientas de IA.
- No se modifica `/home/cesar/Dev/personal/mvp/hefesto-pos-source` (solo lectura). Nunca `npm install` ni scripts del
  origen. Nunca `--ro-bind / /` en bwrap. No tocar `$S/*`.
- Ningún test nuevo puede contener el texto `hefesto_data.importer` (lo prohíbe
  `tests/Generador/ImportadorNoViajaAProyectosTest.php` fuera de `data-py/tests/importer`).
- No se renombran `ejecutar_lote` ni `_version_nodo` dentro de `grabador.py`: los tests de este plan los sustituyen
  con `monkeypatch` por ese nombre.

## Diagnóstico

Leído hoy en el worktree (`cfca3da9`). Los seis ajustes pedidos son defectos o huecos reales; ninguno se retira.
Dos cosas del encargo no son como se describieron y se anotan abajo (validadores y «sha» de `esperados.json`).

**1. Contrato `sistema-ir-v1`.**
- `schemas/traductor/sistema-ir-v1.schema.json:121-135` — `$defs/operacion` es cerrado (`additionalProperties:
  false`) con ocho propiedades, todas requeridas; no hay dónde guardar el identificador original ni el step-up MFA.
  El spec lo deja escrito como pendiente: `docs/superpowers/specs/2026-11-30-traductor-universal-design.md:385`
  («`sistema-ir-v1` necesita `requiere_step_up_mfa` por operación (ajuste pendiente del contrato)»).
- El nombre original hace falta porque el dorado lleva la operación normalizada a snake_case
  (`data-py/src/hefesto_data/traductor/oraculo/casos.py:109-111`, `identificador()`), y el `id` del IR no tiene por
  qué ser esa normalización (el corpus usa `void_sale`).
- **Los validadores no necesitan lógica nueva.** Ambos leen el esquema: `generador/Traductor/Contratos/
  MotorDeEsquema.php:59-93` (ya implementa `$ref`, `type: boolean`, `pattern`) y
  `data-py/src/hefesto_data/traductor/contracts.py:55-65` (jsonschema). Comprobado con una sonda: con el esquema de
  la Tarea 1 los dos devuelven exactamente `[esquema, /operaciones/0/nombre_original]` y
  `[esquema, /operaciones/1/requiere_step_up_mfa]` para los mismos valores. Por eso `contracts.py`,
  `MotorDeEsquema.php`, `SemanticaDeSistemaIr.php` y `ValidadorDeContratos.php` **no se editan**; la paridad se fija
  con tests gemelos. Lo único nuevo en PHP es un lector de la omisión en `generador/Traductor/Contratos/SistemaIr.php`.
- `tests/Generador/Traductor/EsquemasTraductorTest.php:16` — el subconjunto de palabras clave no incluye `default`:
  la omisión (`false`) no puede ir en el esquema; va en `description` y en el lector PHP.
- Tests ya aprobados que el cambio obliga a actualizar: `EsquemasTraductorTest.php:92` (lista exacta de propiedades
  de `operacion`), `:113` (48 inválidos) y `:134` (válidos que citan el módulo). El candado
  `tests/Generador/Traductor/ContratosTraductorTspTest.php:130-132` falla solo mientras `sistema-ir.tsp:90-99` no
  declare los dos nombres.
- **`tests/Generador/fixtures/traductor/esperados.json` no guarda ningún sha**: es `archivo → {codigo, ruta}`. El
  único sha del corpus es `modulo.sha256` de los `sistema-ir` válidos, que apunta a `modulos/pos.modulo.ir.json`
  (`b1cd614d…3cc2`); ese módulo no cambia y el sha tampoco.

**2. Salida del proceso aislado sin tope.**
- `data-py/src/hefesto_data/traductor/oraculo/sandbox.py:213-220` — `subprocess.run(capture_output=True, text=True)`:
  stdout y stderr completos en memoria. Un dominio que escribe en bucle al descriptor 1 hace crecer el proceso de
  Python hasta que venza `timeout` (`:182-184`).
- Hallazgos en las mismas líneas (se corrigen en la misma tarea):
  - `:216-217` decodifica UTF-8 estricto: un byte inválido en stdout lanza `UnicodeDecodeError` sin capturar.
  - `:225` usa `str.splitlines()`, que también corta en U+2028, U+2029 y U+0085. `JSON.stringify` no los escapa:
    un estado con uno de esos caracteres parte la respuesta y da `salida_ilegible`. Reproducido hoy con el arnés
    y la fixture `hostil` (`bytes.splitlines()` da 2 líneas; `str.splitlines()`, 4).
  - `proceso.stderr` no lo lee nadie (`:223-243`): capturarlo solo gasta memoria.
- Sonda de hoy (fuera del repo): leer con tope y `terminate()` corta un bucle de escritura en 0,07 s; `timeout`
  reenvía la señal a bwrap y no queda proceso vivo.

**3. `_huella` lee fuera del origen.**
- `data-py/src/hefesto_data/traductor/oraculo/grabador.py:582-589` — `(origen / modulo).read_bytes()` (`:588`) sin
  contención y sin capturar `OSError`. `cobertura.py:36-43` (`_leer_modulo`) sí valida.
- `casos.py:135-142` (`_referencia`) solo exige que `modulo` sea texto no vacío: un perfil con `../x` llega a
  `_huella`, que mezcla en el hash un archivo del host ajeno al origen.
- `cobertura.py:43` — `read_text` puede lanzar `OSError` o `UnicodeDecodeError` sin convertir.

**4. `_rangos` revienta con una cobertura de forma inesperada.**
- `cobertura.py:90-92` — `guion.get("functions", [])` (`AttributeError`/`TypeError` si no es lista de objetos) y
  `rango["startOffset"]`, `rango["endOffset"]`, `rango["count"]` (`KeyError`).
- **El directorio de cobertura no es de confianza:** `sandbox.py:143-151` lo monta con `--bind` (escritura) dentro
  del sandbox, así que el proceso aislado puede dejar ahí cualquier archivo `*.json`, un enlace simbólico o una
  tubería. `cobertura.py:81` lo abre con `read_text` siguiendo enlaces y sin tope de tamaño; un JSON muy anidado
  lanza `RecursionError`, que `:82` no captura.
- `data-py/tests/traductor/test_oraculo_cobertura.py:60` fija que un archivo que **no decodifica** (`{`) se ignora:
  es el caso legítimo de un proceso matado a media escritura y **se conserva**. Lo nuevo falla cerrado: JSON que sí
  decodifica pero no tiene la forma de V8, o una entrada que no es un archivo regular.

**5. Trazas de casos descartados.**
- `grabador.py:232-233` guarda la traza de todo rechazo sin su identificador; `:578` las junta; `:622-627` las pasa
  todas a `medir` **antes** de calcular qué registros son estables (`:628-637`). `cobertura.py:123` cuenta como
  ejercitado cualquier sitio con traza.
- Decisión: **no cuentan**. Un dorado descartado por inestable no se escribe (`:673-676`) y no respalda nada; contar
  su traza infla la métrica que el spec usa para decidir (§6.4, punto 3). La columna informativa `alcanzada` no
  cambia: sale de V8 y dice que el código corrió, no que haya dorado.
- El POS no cambia: su informe tiene `inestables: []` y 87/87.

**6. Prefijo de Node montado entero.**
- `sandbox.py:76-82` rechaza un prefijo igual a `/`, al HOME o a un ancestro del HOME; `:131` monta el prefijo
  completo en `/nodo`. El Node útil de este host vive en `~/.nvm/versions/node/v22.23.4`.
- Qué expone hoy: `bin/` (npm, npx, corepack), `lib/node_modules/` (todo paquete global instalado con `npm -g`),
  `include/`, `share/` y, cuando existe, `etc/npmrc` (configuración global de npm, donde se guardan credenciales de
  registros). Hoy ese prefijo solo trae `npm` y `corepack` y no tiene `etc/`, pero el montaje no debe depender de eso.
- El binario no necesita nada del prefijo: `ldd` solo pide bibliotecas de `/usr/lib` e ICU va embebido. Sonda de
  hoy con bwrap montando **solo** `<prefijo>/bin/node` en `/nodo/bin/node`: quita tipos de un `.ts`, formatea una
  fecha en `es-CL` con zona `America/Santiago` y `/nodo` no contiene nada más. El cambio es de una línea y de
  riesgo bajo: **entra**.

Comandos y entorno:
- `vendor/` existe; `data-py/.venv` **no** existe en el worktree: se recrea en la preparación de la Tarea 1.
- Pest `php -d memory_limit=1G vendor/bin/pest`; PHPStan nivel 8 sobre todo el proyecto (`phpstan.neon:5`); Pint
  `./vendor/bin/pint --test`. Python (`data-py/pyproject.toml:49-62`): ruff línea 100 con reglas E,F,I,B,UP; mypy
  estricto solo sobre `src`; bandit excluye `tests`.
- `data-py/tests/traductor/conftest.py`: los tests con la fixture `sandbox` se omiten sin bwrap o carga-segura y
  **fallan** con `TRADUCTOR_EXIGIR_SANDBOX=1`.
- `~/bin/carga-segura:101-108` — una llamada anidada ejecuta directo. Toda verificación de este plan corre pytest
  dentro de carga-segura, así que el sandbox no hace fila por cada lote.
- El arquitecto ejecutó los tests de las Tareas 2, 3 y 4 y los de Python de la Tarea 1 contra una implementación de
  referencia en una copia fuera del repo: rojos contra el código actual, verdes con los cambios descritos
  (`ruff`, `mypy` y `bandit` limpios). Los fragmentos «de referencia» de cada tarea son ese código.

## Patrones de diseño (Refactoring Guru)

No: son seis correcciones puntuales. El contrato suma dos propiedades opcionales a un esquema; el sandbox cambia una
captura por una lectura acotada (una función) y un montaje; `cobertura.py` gana validadores de forma que son funciones
privadas de pocas líneas. Un Strategy para «formas de capturar la salida» o un Builder para los argumentos de bwrap
no tendrían segundo caso: hoy hay un solo sandbox y un solo oráculo.

## Tarea 1 — `sistema-ir-v1`: `nombre_original` y `requiere_step_up_mfa` por operación

### Preparación (una vez)

`bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-prep -- env -C data-py uv sync --locked --all-extras'`

`data-py/.venv/` y `vendor/` no se commitean. Si `uv sync` falla por red o por el candado, **detenerse y reportarlo**.

### Decisiones

- `nombre_original`: opcional; texto que casa `^[A-Za-z_][A-Za-z0-9_.-]{0,119}$` (camelCase, PascalCase,
  MAYUSCULAS_CON_GUION_BAJO, kebab, con puntos). Sin espacios, barras, `$`, comillas ni letras fuera de ASCII: el valor
  acabará en código y en informes. Va como `$defs/nombre_original`.
- `requiere_step_up_mfa`: opcional, booleano estricto (`1`, `0`, `"true"` y `null` se rechazan). **Ausente equivale a
  `false`**, como pidió César. Riesgo que queda anotado: la omisión es abierta (un extractor que olvide el campo deja
  la operación sin step-up); que el emisor lo exija para ciertas operaciones es del carril de generación.
- No se agrega semántica: ni unicidad de `nombre_original` ni relación con `id` (ver «Fuera de alcance»).
- `pos.json` y `minimo.json` no se tocan: prueban que los dos campos son opcionales.

### Archivos

Modificar:
- `schemas/traductor/sistema-ir-v1.schema.json`
- `schemas/traductor/sistema-ir.tsp`
- `generador/Traductor/Contratos/SistemaIr.php`
- `tests/Generador/fixtures/traductor/esperados.json`
- `tests/Generador/Traductor/EsquemasTraductorTest.php` (tres reemplazos literales)
- `tests/Generador/Traductor/ValidadorDeContratosTest.php` (añadir al final)
- `data-py/tests/traductor/test_traductor_contracts.py` (añadir al final)

Nuevos:
- `tests/Generador/fixtures/traductor/validos/sistema-ir-v1/pos_origen_mfa.json`
- `tests/Generador/fixtures/traductor/invalidos/sistema-ir-v1/nombre_original_con_espacio.json`
- `tests/Generador/fixtures/traductor/invalidos/sistema-ir-v1/nombre_original_no_texto.json`
- `tests/Generador/fixtures/traductor/invalidos/sistema-ir-v1/step_up_no_booleano.json`

### Esquema (cambios exactos)

En `$defs`, justo después de la línea de `identifier`:
```json
    "nombre_original": { "type": "string", "pattern": "^[A-Za-z_][A-Za-z0-9_.-]{0,119}$" },
```
En `$defs/operacion/properties`, después de `actor` (que gana la coma final). `required` **no cambia**:
```json
        "actor": { "enum": ["texto", "ninguno"] },
        "nombre_original": { "$ref": "#/$defs/nombre_original" },
        "requiere_step_up_mfa": {
          "description": "La operación exige verificación reforzada (step-up MFA). Ausente equivale a false.",
          "type": "boolean"
        }
```

### TypeSpec (cambio exacto)

En `model Operacion` de `schemas/traductor/sistema-ir.tsp`, después de `actor: Actor;`:
```
  nombre_original?: string;
  requiere_step_up_mfa?: boolean;
```
El comentario `/** … */` del modelo se amplía con: «`nombre_original` es el identificador tal como aparece en el
origen; `requiere_step_up_mfa` ausente equivale a `false`.»

### Lector PHP (contrato)

En `generador/Traductor/Contratos/SistemaIr.php`, con `use InvalidArgumentException;`:
```php
    /** Si la operación exige verificación reforzada (step-up MFA). Ausente en el documento equivale a false. */
    public function requiereStepUpMfa(string $idOperacion): bool
    {
        foreach ($this->operaciones() as $operacion) {
            if ($operacion['id'] === $idOperacion) {
                return ($operacion['requiere_step_up_mfa'] ?? false) === true;
            }
        }

        throw new InvalidArgumentException('La operación pedida no existe en el sistema-ir.');
    }
```
El mensaje es fijo: no repite el identificador recibido.

### Corpus

Todos se obtienen de `validos/sistema-ir-v1/pos.json` (mismo sangrado de dos espacios, mismo orden de claves, salto de
línea final), cambiando solo el final del objeto de la operación indicada:

| Archivo | Cambio sobre `pos.json` | Código | Ruta |
|---|---|---|---|
| `validos/sistema-ir-v1/pos_origen_mfa.json` | `sale` gana `"nombre_original": "sale", "requiere_step_up_mfa": false`; `void_sale` gana `"nombre_original": "voidSale", "requiere_step_up_mfa": true` | — | — |
| `invalidos/sistema-ir-v1/nombre_original_con_espacio.json` | `sale` gana `"nombre_original": "receive purchase"` | esquema | — |
| `invalidos/sistema-ir-v1/nombre_original_no_texto.json` | `sale` gana `"nombre_original": 7` | esquema | — |
| `invalidos/sistema-ir-v1/step_up_no_booleano.json` | `void_sale` gana `"requiere_step_up_mfa": 1` | esquema | — |

Las claves nuevas van después de `"actor": "ninguno"` de esa operación, una por línea, con seis espacios de sangrado.
Ejemplo (final de `void_sale` en `pos_origen_mfa.json`):
```json
      "actor": "ninguno",
      "nombre_original": "voidSale",
      "requiere_step_up_mfa": true
    }
```
`esperados.json` gana tres entradas al final, con el formato de las existentes:
`"sistema-ir-v1/nombre_original_con_espacio.json"`, `"sistema-ir-v1/nombre_original_no_texto.json"` y
`"sistema-ir-v1/step_up_no_booleano.json"`, las tres con `{ "codigo": "esquema", "ruta": null }`. Quedan 51.

### Reemplazos literales en `tests/Generador/Traductor/EsquemasTraductorTest.php`

1. En la línea 92, la lista de propiedades de `operacion` pasa de
   `['id', 'entidad', 'entrada', 'precondiciones', 'efectos', 'errores', 'transicion', 'actor']` a
   `['id', 'entidad', 'entrada', 'precondiciones', 'efectos', 'errores', 'transicion', 'actor', 'nombre_original', 'requiere_step_up_mfa']`.
   En esa misma cadena de `expect`, justo después, se añaden dos eslabones:
   ```php
        ->and($sistema['$defs']['operacion']['required'])->toEqualCanonicalizing(['id', 'entidad', 'entrada', 'precondiciones', 'efectos', 'errores', 'transicion', 'actor'])
        ->and($sistema['$defs']['nombre_original'])->toBe(['type' => 'string', 'pattern' => '^[A-Za-z_][A-Za-z0-9_.-]{0,119}$'])
   ```
2. En la línea 113, `->toBe(48)` pasa a `->toBe(51)`.
3. En la línea 134, `foreach (['pos', 'minimo'] as $nombre)` pasa a
   `foreach (['pos', 'minimo', 'pos_origen_mfa'] as $nombre)`.

### Tests de aceptación — añadir al final de `tests/Generador/Traductor/ValidadorDeContratosTest.php`

```php

it('una operación puede declarar su nombre original y si exige step-up MFA', function () {
    $validador = ValidadorDeContratos::delScaffold(base_path());
    $ir = SistemaIr::desdeArchivo(TRADUCTOR_CORPUS.'/validos/sistema-ir-v1/pos_origen_mfa.json', $validador, TRADUCTOR_CORPUS);

    expect(array_column($ir->operaciones(), 'nombre_original', 'id'))->toBe(['sale' => 'sale', 'void_sale' => 'voidSale'])
        ->and(array_column($ir->operaciones(), 'requiere_step_up_mfa', 'id'))->toBe(['sale' => false, 'void_sale' => true])
        ->and($ir->requiereStepUpMfa('sale'))->toBeFalse()
        ->and($ir->requiereStepUpMfa('void_sale'))->toBeTrue()
        ->and(fn () => $ir->requiereStepUpMfa('no_existe'))->toThrow(InvalidArgumentException::class);
});

it('sin los campos nuevos el contrato sigue valiendo y ninguna operación exige step-up MFA', function () {
    $ir = SistemaIr::desdeArchivo(TRADUCTOR_CORPUS.'/validos/sistema-ir-v1/pos.json', ValidadorDeContratos::delScaffold(base_path()), TRADUCTOR_CORPUS);

    expect(array_column($ir->operaciones(), 'nombre_original'))->toBe([])
        ->and(array_column($ir->operaciones(), 'requiere_step_up_mfa'))->toBe([])
        ->and($ir->requiereStepUpMfa('sale'))->toBeFalse()
        ->and($ir->requiereStepUpMfa('void_sale'))->toBeFalse();
});

it('acepta un nombre original con forma de identificador de código', function (string $nombre) {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->operaciones[0]->nombre_original = $nombre;

    expect(paresDelTraductor(Contrato::SistemaIr, $ir))->toBe([]);
})->with([
    'camelCase' => ['receivePurchase'],
    'mayúsculas con guion bajo' => ['ADD_ITEM'],
    'con punto' => ['sale.create'],
    'kebab' => ['add-item'],
    'empieza con guion bajo' => ['_interno'],
    'una letra' => ['a'],
    'de 120 caracteres' => ['a'.str_repeat('b', 119)],
]);

it('rechaza por esquema un nombre original fuera del patrón', function (mixed $nombre) {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->operaciones[0]->nombre_original = $nombre;

    expect(paresDelTraductor(Contrato::SistemaIr, $ir))->toBe([['esquema', '/operaciones/0/nombre_original']]);
})->with([
    'vacío' => [''],
    'empieza con dígito' => ['9lives'],
    'con espacio' => ['a b'],
    'con barra' => ['a/b'],
    'con signo de dólar' => ['a$b'],
    'con salto de línea final' => ["linea\n"],
    'con letra no ASCII' => ['ñandu'],
    'de 121 caracteres' => ['a'.str_repeat('b', 120)],
    'número' => [7],
    'nulo' => [null],
    'booleano' => [true],
]);

it('acepta requiere_step_up_mfa booleano', function (bool $valor) {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->operaciones[1]->requiere_step_up_mfa = $valor;

    expect(paresDelTraductor(Contrato::SistemaIr, $ir))->toBe([]);
})->with(['verdadero' => [true], 'falso' => [false]]);

it('rechaza por esquema un requiere_step_up_mfa que no es booleano', function (mixed $valor) {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->operaciones[1]->requiere_step_up_mfa = $valor;

    expect(paresDelTraductor(Contrato::SistemaIr, $ir))->toBe([['esquema', '/operaciones/1/requiere_step_up_mfa']]);
})->with(['uno' => [1], 'cero' => [0], 'texto' => ['true'], 'nulo' => [null]]);

it('el error de un nombre original rechazado no repite su texto', function () {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->operaciones[0]->nombre_original = 'CENTINELA uno';
    $errores = ValidadorDeContratos::delScaffold(base_path())->erroresDeJson(Contrato::SistemaIr, (string) json_encode($ir), TRADUCTOR_CORPUS);

    expect(array_column($errores, 'ruta'))->toBe(['/operaciones/0/nombre_original']);
    foreach ($errores as $error) {
        expect($error['mensaje'].$error['ruta'])->not->toContain('CENTINELA');
    }
});
```

### Tests de aceptación — añadir al final de `data-py/tests/traductor/test_traductor_contracts.py`

Mismos valores que el test PHP: es el candado de paridad.

```python
ORIGEN_MFA = CORPUS / "validos" / "sistema-ir-v1" / "pos_origen_mfa.json"
NOMBRES_VALIDOS = [
    "receivePurchase",
    "ADD_ITEM",
    "sale.create",
    "add-item",
    "_interno",
    "a",
    "a" + "b" * 119,
]
NOMBRES_INVALIDOS = [
    "",
    "9lives",
    "a b",
    "a/b",
    "a$b",
    "linea\n",
    "ñandu",
    "a" + "b" * 120,
    7,
    None,
    True,
]


@pytest.mark.parametrize("nombre", NOMBRES_VALIDOS)
def test_acepta_un_nombre_original_con_forma_de_identificador(nombre: str) -> None:
    ir = _objeto(POS)
    ir["operaciones"][0]["nombre_original"] = nombre
    assert contract_errors("sistema-ir-v1", ir, CORPUS) == []


@pytest.mark.parametrize("nombre", NOMBRES_INVALIDOS)
def test_rechaza_por_esquema_un_nombre_original_fuera_del_patron(nombre: object) -> None:
    ir = _objeto(POS)
    ir["operaciones"][0]["nombre_original"] = nombre
    assert _pares(contract_errors("sistema-ir-v1", ir, CORPUS)) == [
        ("esquema", "/operaciones/0/nombre_original")
    ]


@pytest.mark.parametrize("valor", [True, False])
def test_acepta_el_step_up_booleano(valor: bool) -> None:
    ir = _objeto(POS)
    ir["operaciones"][1]["requiere_step_up_mfa"] = valor
    assert contract_errors("sistema-ir-v1", ir, CORPUS) == []


@pytest.mark.parametrize("valor", [1, 0, "true", None])
def test_rechaza_por_esquema_un_step_up_que_no_es_booleano(valor: object) -> None:
    ir = _objeto(POS)
    ir["operaciones"][1]["requiere_step_up_mfa"] = valor
    assert _pares(contract_errors("sistema-ir-v1", ir, CORPUS)) == [
        ("esquema", "/operaciones/1/requiere_step_up_mfa")
    ]


def test_el_valido_con_origen_y_mfa_declara_los_campos_nuevos() -> None:
    ir = _objeto(ORIGEN_MFA)
    declarado = [
        (o["id"], o["nombre_original"], o["requiere_step_up_mfa"]) for o in ir["operaciones"]
    ]
    assert declarado == [("sale", "sale", False), ("void_sale", "voidSale", True)]
    assert contract_errors("sistema-ir-v1", ir, CORPUS) == []
    for operacion in _objeto(POS)["operaciones"]:
        assert "nombre_original" not in operacion
        assert "requiere_step_up_mfa" not in operacion


def test_el_error_no_repite_el_nombre_original_rechazado() -> None:
    ir = _objeto(POS)
    ir["operaciones"][0]["nombre_original"] = "CENTINELA uno"
    errores = contract_errors("sistema-ir-v1", ir, CORPUS)
    assert _pares(errores) == [("esquema", "/operaciones/0/nombre_original")]
    assert all("CENTINELA" not in e["mensaje"] + e["ruta"] for e in errores)
```

### Verificación

Orden: (1) preparación; (2) escribir los tests PHP y Python y los tres reemplazos; (3) los dos rojos; (4) esquema,
TypeSpec, lector PHP, corpus y `esperados.json`; (5) los verdes.

```bash
bash $S/verificar.sh traductor-ajustes 1 --rojo '~/bin/carga-segura ta-1-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor'
bash $S/verificar.sh traductor-ajustes 1 --rojo '~/bin/carga-segura ta-1-py -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_traductor_contracts.py'
bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-1-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor'
bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-1-py -- env -C data-py uv run --locked --all-extras pytest tests/traductor/test_traductor_contracts.py'
bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-1-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-1-pint -- ./vendor/bin/pint --test generador/Traductor tests/Generador/Traductor'
bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-1-ruff -- env -C data-py uv run --locked --all-extras ruff check tests/traductor'
bash $S/verificar.sh traductor-ajustes 1 '~/bin/carga-segura ta-1-fmt -- env -C data-py uv run --locked --all-extras ruff format --check tests/traductor'
bash $S/verificar.sh traductor-ajustes 1 'for f in schemas/traductor/sistema-ir-v1.schema.json tests/Generador/fixtures/traductor/esperados.json tests/Generador/fixtures/traductor/validos/sistema-ir-v1/*.json tests/Generador/fixtures/traductor/invalidos/sistema-ir-v1/*.json; do python3 -c "import json,sys; json.load(open(sys.argv[1]))" "$f" || exit 1; done; echo json-ok'
bash $S/verificar.sh traductor-ajustes 1 'git diff --quiet cfca3da9 -- tests/Generador/fixtures/traductor/modulos tests/Generador/fixtures/traductor/validos/sistema-ir-v1/pos.json tests/Generador/fixtures/traductor/validos/sistema-ir-v1/minimo.json && echo corpus-base-intacto'
```
Esperado: los dos rojos fallan; Pest y pytest con salida 0 y sin `failed`; PHPStan `[OK] No errors`; Pint `passed`;
ruff sin hallazgos; `json-ok`; `corpus-base-intacto`.

Criterios: `contracts.py`, `MotorDeEsquema.php`, `SemanticaDeSistemaIr.php`, `ValidadorDeContratos.php`, los otros
tres esquemas y sus `.tsp` sin cambios; `pos.json` y `minimo.json` sin cambios; 51 inválidos.
Commit: `feat(traductor): sistema-ir-v1 admite nombre_original y requiere_step_up_mfa por operación` con
`schemas/traductor/sistema-ir-v1.schema.json schemas/traductor/sistema-ir.tsp generador/Traductor/Contratos/SistemaIr.php
tests/Generador/fixtures/traductor tests/Generador/Traductor/EsquemasTraductorTest.php
tests/Generador/Traductor/ValidadorDeContratosTest.php data-py/tests/traductor/test_traductor_contracts.py`.

## Tarea 2 — Sandbox: tope duro de salida y solo el binario de Node

### Archivos

Modificar: `data-py/src/hefesto_data/traductor/oraculo/sandbox.py`,
`data-py/tests/traductor/fixtures/hostil/dominio.ts`, `data-py/tests/traductor/test_oraculo_sandbox.py`.

### Contrato

- `Limites` gana `salida_bytes: int = 64 * 1024 * 1024` (tope de stdout **por lanzamiento** del arnés). El perfil no
  cambia: `grabador.py:491-493` sigue construyendo `Limites(tiempo_s=…, memoria_mb=…)` y toma la omisión.
- `leer_con_tope(flujo: IO[bytes], tope: int) -> bytes` (pública): lee con `flujo.read(n)`, `n <= 65536`, hasta el
  final. En cuanto el total supera `tope` lanza `PipelineError("salida_excesiva", …)` **sin leer más**. El mensaje
  solo nombra el tope: nunca incluye bytes de la salida.
- El arnés se lanza con `subprocess.Popen` (lista de argumentos, sin shell), `stdin=DEVNULL`, `stdout=PIPE` y
  **`stderr=DEVNULL`**. Decisión sobre stderr: nadie lo lee, así que se descarta en origen; es el tope más duro (cero
  bytes retenidos y ninguna tubería que se llene). El ruido por stderr no hace fallar el lote: el arnés manda ahí
  los `console.*` del dominio, que son legítimos.
- Si `leer_con_tope` lanza: `terminate()` al proceso, cerrar la tubería, esperar hasta 10 s, `kill()` si no terminó,
  y propagar el `PipelineError`. `ejecutar_lote` **no** lo convierte en un fallo por petición ni reintenta el resto:
  falla cerrado todo el lote.
- stdout se procesa **en bytes**: `salida.splitlines()` sobre `bytes` (solo corta en `\n`, `\r` y `\r\n`) y
  `json.loads(linea)` sobre cada línea. Una línea que no es UTF-8 o no es JSON es `ValueError`: sigue el camino
  actual de `salida_ilegible` para esa petición y el lote continúa con las siguientes.
- Los códigos `tiempo_agotado`, `salida_ilegible` y `proceso_terminado` y su orden de precedencia no cambian.
- Node fuera de `/usr` y `/opt`: se monta **solo el binario**, `--ro-bind <nodo> /nodo/bin/node`, en el mismo lugar
  de la lista donde hoy va el prefijo. El ejecutable dentro del sandbox sigue siendo `/nodo/bin/node`. El rechazo
  actual de prefijos (`/`, HOME o ancestro) se conserva tal cual: este carril no afloja nada.

Implementación de referencia (probada; se puede transcribir). Requiere `from typing import IO` y las constantes de
módulo `_BLOQUE = 65536` y `_ESPERA_TRAS_CORTE_S = 10`:
```python
def leer_con_tope(flujo: IO[bytes], tope: int) -> bytes:
    """Lee hasta el final; con más de `tope` bytes lanza `salida_excesiva` sin leer más."""
    trozos: list[bytes] = []
    total = 0
    while trozo := flujo.read(_BLOQUE):
        total += len(trozo)
        if total > tope:
            raise PipelineError("salida_excesiva", f"la salida del sandbox superó {tope} bytes")
        trozos.append(trozo)
    return b"".join(trozos)


def _capturar(orden: Sequence[str], tope: int) -> tuple[bytes, int]:
    """Corre la orden; devuelve (stdout, código de salida). stderr se descarta en origen."""
    with subprocess.Popen(  # nosec B603 - comando fijo por carga-segura+timeout+bwrap, sin shell
        list(orden),
        stdin=subprocess.DEVNULL,
        stdout=subprocess.PIPE,
        stderr=subprocess.DEVNULL,
    ) as proceso:
        flujo = proceso.stdout
        if flujo is None:
            raise PipelineError("proceso_terminado", "no se pudo leer la salida del sandbox")
        try:
            salida = leer_con_tope(flujo, tope)
        except PipelineError:
            proceso.terminate()
            flujo.close()
            try:
                proceso.wait(timeout=_ESPERA_TRAS_CORTE_S)
            except subprocess.TimeoutExpired:
                proceso.kill()
            raise
        return salida, proceso.wait()
```
En `_lanzar`, la llamada a `subprocess.run` se reemplaza por
`salida_cruda, codigo = _capturar(orden, limites.salida_bytes)` (dentro del mismo `try`/`finally` que borra el
directorio de entrada), el bucle recorre `salida_cruda.splitlines()` y los tres `proceso.returncode` pasan a `codigo`.
En `argumentos_bwrap`, `args += ["--ro-bind", str(prefijo), "/nodo"]` pasa a
`args += ["--ro-bind", str(nodo), "/nodo/bin/node"]`.

Límite conocido (no se resuelve aquí): fuera de un scope de carga-segura, `terminate()` llega al `bash` de
carga-segura y el proceso aislado puede seguir vivo hasta que venza su `timeout` (ya sin lector). Dentro de un scope
(toda verificación de este plan) la señal llega a `timeout`, que la reenvía a bwrap.

### Fixture `data-py/tests/traductor/fixtures/hostil/dominio.ts`

Se insertan estas tres líneas **antes** de la última (`throw new Error('Operación desconocida')}`), sin tocar el resto:
```ts
if(a.type==='inundar'){const b=Buffer.alloc(65536,120);for(;;){try{fs.writeSync(1,b)}catch{}}}
if(a.type==='ruido'){const b=Buffer.alloc(65536,120);for(let i=0;i<a.bloques;i++)fs.writeSync(2,b);return {...s,ruido:a.bloques}}
if(a.type==='basura'){fs.writeSync(1,Buffer.from([255,10]));return {...s,basura:true}}
```

### Cambios en `data-py/tests/traductor/test_oraculo_sandbox.py`

Imports: añadir `import io` (antes de `import time`) y, en la lista importada de
`hefesto_data.traductor.oraculo.sandbox`, `leer_con_tope` y `resolver_nodo` (orden alfabético, al final).

Reemplazo literal en el test ya aprobado (el contrato de montaje cambia a propósito):
- `def test_node_fuera_de_usr_monta_solo_su_prefijo() -> None:` pasa a
  `def test_node_fuera_de_usr_monta_solo_el_binario() -> None:`
- en su lista esperada, `"/srv/nvm/versions/node/v22.23.4",` + `"/nodo",` pasan a
  `"/srv/nvm/versions/node/v22.23.4/bin/node",` + `"/nodo/bin/node",`.

Añadir al final del archivo:
```python
class _SinFin(io.BytesIO):
    """Flujo que nunca termina: cuenta cuántos bytes le pidieron."""

    def __init__(self) -> None:
        super().__init__()
        self.servidos = 0

    def read(self, size: int | None = -1, /) -> bytes:
        cantidad = 65536 if size is None or size < 0 else size
        self.servidos += cantidad
        return b"x" * cantidad


def test_leer_con_tope_devuelve_todo_si_cabe() -> None:
    assert leer_con_tope(io.BytesIO(b""), 0) == b""
    assert leer_con_tope(io.BytesIO(b"abc"), 3) == b"abc"
    grande = b"z" * 200_000
    assert leer_con_tope(io.BytesIO(grande), 200_000) == grande


def test_leer_con_tope_falla_cerrado_al_pasarse() -> None:
    with pytest.raises(PipelineError) as error:
        leer_con_tope(io.BytesIO(b"abcd"), 3)
    assert error.value.code == "salida_excesiva"
    assert "abcd" not in error.value.message


def test_leer_con_tope_no_sigue_leyendo_un_flujo_sin_fin() -> None:
    flujo = _SinFin()
    with pytest.raises(PipelineError) as error:
        leer_con_tope(flujo, 1_000_000)
    assert error.value.code == "salida_excesiva"
    assert flujo.servidos <= 1_000_000 + 65536


def test_el_tope_de_salida_tiene_valor_por_omision() -> None:
    assert Limites().salida_bytes == 64 * 1024 * 1024
    assert Limites(tiempo_s=5, memoria_mb=128).salida_bytes == 64 * 1024 * 1024


def test_un_node_bajo_el_home_monta_el_binario_y_no_su_prefijo() -> None:
    nodo = Path.home() / ".nvm" / "versions" / "node" / "v22.23.4" / "bin" / "node"
    args = argumentos_bwrap(
        origen=Path("/srv/origen"), entrada=Path("/srv/entrada"), nodo=nodo, limites=LIMITES
    )
    ternas = list(zip(args, args[1:], args[2:], strict=False))
    assert ("--ro-bind", str(nodo), "/nodo/bin/node") in ternas
    montajes = {"--bind", "--ro-bind", "--ro-bind-try", "--dev-bind"}
    fuentes = [args[i + 1] for i, a in enumerate(args[:-1]) if a in montajes]
    assert str(nodo.parent) not in fuentes
    assert str(nodo.parent.parent) not in fuentes
    assert "/nodo" not in args
    assert "/nodo/bin/node" in args[args.index("--chdir") :]


def test_del_prefijo_de_node_solo_se_ve_el_binario(sandbox: None) -> None:
    nodo = resolver_nodo()
    rutas = ["/nodo/bin/node", "/nodo/bin/npm", "/nodo/lib", "/nodo/include", "/nodo/share"]
    rutas += ["/nodo/etc", "/nodo/README.md"]
    (respuesta,) = ejecutar_lote(
        origen=HOSTIL, peticiones=[hostil("n", {"type": "entorno", "rutas": rutas})]
    )
    final = respuesta["estado_final"]
    assert isinstance(final, dict)
    del_sistema = nodo.is_relative_to("/usr") or nodo.is_relative_to("/opt")
    assert final["visibles"] == ([] if del_sistema else ["/nodo/bin/node"])


def test_la_salida_sin_tope_falla_cerrado(sandbox: None) -> None:
    peticiones = [
        hostil("antes", {"type": "eco", "valor": 1}),
        hostil("inunda", {"type": "inundar"}),
        hostil("despues", {"type": "eco", "valor": 2}),
    ]
    limites = Limites(tiempo_s=10, memoria_mb=128, salida_bytes=1_000_000)
    with pytest.raises(PipelineError) as error:
        ejecutar_lote(origen=HOSTIL, peticiones=peticiones, limites=limites)
    assert error.value.code == "salida_excesiva"


def test_el_ruido_por_stderr_se_descarta_y_no_tumba_el_lote(sandbox: None) -> None:
    ruido, despues = ejecutar_lote(
        origen=HOSTIL,
        peticiones=[
            hostil("ruido", {"type": "ruido", "bloques": 64}),
            hostil("despues", {"type": "eco", "valor": 2}),
        ],
        limites=Limites(tiempo_s=20, memoria_mb=128, salida_bytes=1_000_000),
    )
    assert ruido["aceptada"] is True
    assert despues["aceptada"] is True


def test_bytes_que_no_son_utf8_dan_salida_ilegible_y_el_lote_sigue(sandbox: None) -> None:
    antes, basura, despues = ejecutar_lote(
        origen=HOSTIL,
        peticiones=[
            hostil("antes", {"type": "eco", "valor": 1}),
            hostil("basura", {"type": "basura"}),
            hostil("despues", {"type": "eco", "valor": 2}),
        ],
    )
    assert antes["aceptada"] is True
    assert basura["fallo"]["codigo"] == "salida_ilegible"  # type: ignore[index]
    assert despues["aceptada"] is True


def test_un_separador_de_linea_unicode_en_el_estado_no_rompe_el_protocolo(sandbox: None) -> None:
    valor = "a\u2028b\u2029c\u0085d"
    (eco,) = ejecutar_lote(
        origen=HOSTIL, peticiones=[hostil("eco", {"type": "eco", "valor": valor})]
    )
    assert eco["aceptada"] is True
    final = eco["estado_final"]
    assert isinstance(final, dict)
    assert final["eco"] == valor
```

### Verificación

```bash
bash $S/verificar.sh traductor-ajustes 2 --rojo '~/bin/carga-segura ta-2-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_sandbox.py'
bash $S/verificar.sh traductor-ajustes 2 '~/bin/carga-segura ta-2-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_sandbox.py'
bash $S/verificar.sh traductor-ajustes 2 '~/bin/carga-segura ta-2-todo -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor'
bash $S/verificar.sh traductor-ajustes 2 '~/bin/carga-segura ta-2-mypy -- env -C data-py uv run --locked --all-extras mypy'
bash $S/verificar.sh traductor-ajustes 2 '~/bin/carga-segura ta-2-ruff -- env -C data-py uv run --locked --all-extras ruff check .'
bash $S/verificar.sh traductor-ajustes 2 '~/bin/carga-segura ta-2-bandit -- env -C data-py uv run --locked --all-extras bandit -q -r src'
```
Esperado: el rojo falla (hoy el archivo ni se importa: no existe `leer_con_tope`); el archivo queda con 27 tests en
verde y **ningún `skipped`**; `tests/traductor` completo en verde (los tests con POS se omiten aquí: sin variable de
origen); mypy `Success: no issues found`; ruff `All checks passed!`; bandit salida 0.

Criterios: `test_la_salida_sin_tope_falla_cerrado` termina en menos de un segundo (corta al pasar el tope, no al
vencer el tiempo); no queda ningún proceso `node` del test vivo; `arnes.mjs` sin cambios. Si bandit marca el `Popen`,
el motivo va en el comentario `# nosec B603` de esa línea, como hoy.
Commit: `fix(traductor): el sandbox del oráculo acota la salida y monta solo el binario de Node` con
`data-py/src/hefesto_data/traductor/oraculo/sandbox.py data-py/tests/traductor/fixtures/hostil/dominio.ts
data-py/tests/traductor/test_oraculo_sandbox.py`.

## Tarea 3 — Módulos del perfil contenidos en el origen y cobertura de V8 sin confianza

### Archivos

Modificar: `data-py/src/hefesto_data/traductor/oraculo/cobertura.py`,
`data-py/src/hefesto_data/traductor/oraculo/grabador.py`, `data-py/tests/traductor/test_oraculo_cobertura.py`,
`data-py/tests/traductor/test_oraculo_grabador.py`.

### Contrato

En `cobertura.py`:
- `ruta_de_modulo(origen: Path, modulo: str) -> Path` (pública): la validación que hoy hace `_leer_modulo`, extraída.
  Absoluta, con segmento `..`, que resuelve fuera del origen (incluido un enlace simbólico), igual al origen o que
  no se puede resolver → `PipelineError("ruta_fuera_del_origen", …)`. Dentro pero no es archivo →
  `PipelineError("modulo_no_encontrado", …)`.
- `leer_modulo(origen: Path, modulo: str) -> bytes` (pública): `ruta_de_modulo(...).read_bytes()`; un `OSError` →
  `PipelineError("modulo_ilegible", …)`.
- `_leer_modulo` (texto, la usa `sitios`) pasa a ser `leer_modulo(...).decode("utf-8")`; `UnicodeDecodeError` →
  `PipelineError("modulo_ilegible", …)`.
- `_rangos(archivo, modulo)`, en este orden:
  1. `archivo.lstat()`; si falla o la entrada **no es un archivo regular** (enlace simbólico, directorio, tubería) →
     `PipelineError("cobertura_ilegible", …)`. No se siguen enlaces.
  2. Más de 16 MiB (`16 * 1024 * 1024` bytes) → `cobertura_ilegible`, sin leerlo.
  3. `json.loads(archivo.read_bytes())`: `RecursionError` → `cobertura_ilegible`; `OSError` o `ValueError` (no
     decodifica: archivo truncado) → `[]`, **como hoy**.
  4. Forma: la raíz es un objeto con `result` lista; cada elemento de `result` es un objeto con `url` texto. Solo
     para los guiones cuya `url` termina en `/origen/<modulo>`: `functions` es una lista de objetos, cada uno con
     `ranges` lista de objetos con `startOffset`, `endOffset` y `count` enteros `>= 0` (un booleano no es entero).
     Cualquier otra cosa → `cobertura_ilegible`. Nunca `KeyError`, `AttributeError` ni `TypeError`.
  Los mensajes son textos fijos: no repiten contenido del archivo.

En `grabador.py`:
- `_huella` lee con `leer_modulo(origen, modulo)` (misma concatenación y mismo hash: el `origen_sha256` de un
  origen válido **no cambia**).
- `grabar` calcula la huella **antes** de lanzar nada al sandbox, justo después de `_validar_plan`, y el informe usa
  ese valor. Un perfil que apunta fuera del origen corta ahí: no se ejecuta código del origen ni se crea `salida`.

Implementación de referencia de `cobertura.py` (probada; sustituye a `_leer_modulo` y `_rangos`; requiere
`import stat` y la constante `_MAX_COBERTURA_BYTES = 16 * 1024 * 1024`):
```python
def ruta_de_modulo(origen: Path, modulo: str) -> Path:
    """Ruta real de un módulo del perfil; fuera del origen, `ruta_fuera_del_origen`."""
    fuera = PipelineError("ruta_fuera_del_origen", "el módulo no está dentro del origen")
    try:
        base = origen.resolve()
        ruta = (base / modulo).resolve()
    except (OSError, RuntimeError, ValueError):
        raise fuera from None
    if Path(modulo).is_absolute() or ".." in Path(modulo).parts or base not in ruta.parents:
        raise fuera
    if not ruta.is_file():
        raise PipelineError("modulo_no_encontrado", "el módulo no existe en el origen")
    return ruta


def leer_modulo(origen: Path, modulo: str) -> bytes:
    """Bytes de un módulo del origen, con la contención de `ruta_de_modulo`."""
    try:
        return ruta_de_modulo(origen, modulo).read_bytes()
    except OSError:
        raise PipelineError("modulo_ilegible", "el módulo no se puede leer") from None


def _leer_modulo(origen: Path, modulo: str) -> str:
    try:
        return leer_modulo(origen, modulo).decode("utf-8")
    except UnicodeDecodeError:
        raise PipelineError("modulo_ilegible", "el módulo no es texto UTF-8") from None


def _ilegible(detalle: str) -> PipelineError:
    return PipelineError("cobertura_ilegible", f"la cobertura de V8 no sirve: {detalle}")


def _lista(valor: object, detalle: str) -> list[Any]:
    if not isinstance(valor, list):
        raise _ilegible(detalle)
    return valor


def _objeto(valor: object, detalle: str) -> dict[str, Any]:
    if not isinstance(valor, dict):
        raise _ilegible(detalle)
    return valor


def _entero(valor: object) -> int:
    if isinstance(valor, bool) or not isinstance(valor, int) or valor < 0:
        raise _ilegible("un rango no trae enteros")
    return valor


def _rangos(archivo: Path, modulo: str) -> list[tuple[int, int, int]]:
    """Rangos de V8 para el módulo. El directorio lo escribe el proceso aislado: no se confía."""
    try:
        estado = archivo.lstat()
    except OSError:
        raise _ilegible("un archivo no se puede examinar") from None
    if not stat.S_ISREG(estado.st_mode):
        raise _ilegible("hay una entrada que no es un archivo regular")
    if estado.st_size > _MAX_COBERTURA_BYTES:
        raise _ilegible("un archivo supera 16 MiB")
    try:
        contenido = json.loads(archivo.read_bytes())
    except RecursionError:
        raise _ilegible("un archivo anida demasiado") from None
    except (OSError, ValueError):
        return []
    rangos: list[tuple[int, int, int]] = []
    for crudo in _lista(_objeto(contenido, "la raíz no es un objeto").get("result"), "sin result"):
        guion = _objeto(crudo, "un guion no es un objeto")
        url = guion.get("url")
        if not isinstance(url, str):
            raise _ilegible("un guion no trae url")
        if not url.endswith(f"/origen/{modulo}"):
            continue
        for funcion in _lista(guion.get("functions"), "un guion no trae functions"):
            crudos = _objeto(funcion, "una función no es un objeto").get("ranges")
            for crudo_rango in _lista(crudos, "una función no trae ranges"):
                rango = _objeto(crudo_rango, "un rango no es un objeto")
                rangos.append(
                    (
                        _entero(rango.get("startOffset")),
                        _entero(rango.get("endOffset")),
                        _entero(rango.get("count")),
                    )
                )
    return rangos
```

### Cambios en `data-py/tests/traductor/test_oraculo_cobertura.py`

Imports: añadir `import os`, `from hefesto_data.errors import PipelineError` y, en la lista importada de
`hefesto_data.traductor.oraculo.cobertura`, `leer_modulo` y `ruta_de_modulo` (orden alfabético).

No se escribe un test con una tubería (`mkfifo`) ni con un enlace a `/dev/zero`: contra el código actual el rojo se
quedaría leyendo para siempre. Los cubre la misma comprobación de «archivo regular» que prueban el enlace y el
directorio.

Añadir al final del archivo:
```python
MODULO_URL = "file:///origen/dominio.ts"
RANGO = {"startOffset": 0, "endOffset": 100, "count": 1}


def _guion(funciones: object) -> dict[str, object]:
    return {"scriptId": "1", "url": MODULO_URL, "functions": funciones}


def _con_rango(rango: object) -> dict[str, object]:
    return {"result": [_guion([{"functionName": "f", "ranges": [rango]}])]}


def _directorio(tmp_path: Path) -> Path:
    cobertura = tmp_path / "cobertura"
    cobertura.mkdir()
    return cobertura


FORMAS_INESPERADAS: list[object] = [
    [],
    "texto",
    7,
    None,
    {},
    {"result": {}},
    {"result": None},
    {"result": [7]},
    {"result": [{"scriptId": "1"}]},
    {"result": [{"url": 5, "functions": []}]},
    {"result": [{"url": MODULO_URL}]},
    {"result": [_guion(None)]},
    {"result": [_guion({})]},
    {"result": [_guion([7])]},
    {"result": [_guion([{}])]},
    {"result": [_guion([{"ranges": {}}])]},
    {"result": [_guion([{"ranges": [7]}])]},
    _con_rango({"startOffset": 0, "endOffset": 100}),
    _con_rango({"startOffset": "0", "endOffset": 100, "count": 1}),
    _con_rango({"startOffset": 0, "endOffset": None, "count": 1}),
    _con_rango({"startOffset": 0, "endOffset": 100, "count": True}),
    _con_rango({"startOffset": 0.5, "endOffset": 100, "count": 1}),
    _con_rango({"startOffset": -1, "endOffset": 100, "count": 1}),
]


@pytest.mark.parametrize("contenido", FORMAS_INESPERADAS, ids=range(len(FORMAS_INESPERADAS)))
def test_una_cobertura_con_forma_inesperada_falla_cerrado(
    tmp_path: Path, contenido: object
) -> None:
    cobertura = _directorio(tmp_path)
    (cobertura / "coverage-1.json").write_text(json.dumps(contenido), encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        desplazamientos_alcanzados(cobertura, "dominio.ts", [10])
    assert error.value.code == "cobertura_ilegible"


def test_la_forma_de_v8_sigue_valiendo(tmp_path: Path) -> None:
    cobertura = _directorio(tmp_path)
    (cobertura / "coverage-1.json").write_text(json.dumps(_con_rango(RANGO)), encoding="utf-8")
    assert desplazamientos_alcanzados(cobertura, "dominio.ts", [10, 100]) == {10}


def test_un_enlace_en_la_cobertura_no_se_sigue(tmp_path: Path) -> None:
    fuera = tmp_path / "fuera.json"
    fuera.write_text(json.dumps(_con_rango(RANGO)), encoding="utf-8")
    cobertura = _directorio(tmp_path)
    (cobertura / "enlace.json").symlink_to(fuera)
    with pytest.raises(PipelineError) as error:
        desplazamientos_alcanzados(cobertura, "dominio.ts", [10])
    assert error.value.code == "cobertura_ilegible"


def test_una_entrada_que_no_es_archivo_regular_falla_cerrado(tmp_path: Path) -> None:
    cobertura = _directorio(tmp_path)
    (cobertura / "carpeta.json").mkdir()
    with pytest.raises(PipelineError) as error:
        desplazamientos_alcanzados(cobertura, "dominio.ts", [10])
    assert error.value.code == "cobertura_ilegible"


def test_un_archivo_de_cobertura_desmedido_no_se_lee(tmp_path: Path) -> None:
    cobertura = _directorio(tmp_path)
    with (cobertura / "grande.json").open("wb") as archivo:
        archivo.truncate(16 * 1024 * 1024 + 1)
    with pytest.raises(PipelineError) as error:
        desplazamientos_alcanzados(cobertura, "dominio.ts", [10])
    assert error.value.code == "cobertura_ilegible"


def test_una_cobertura_que_anida_sin_fin_falla_cerrado(tmp_path: Path) -> None:
    cobertura = _directorio(tmp_path)
    (cobertura / "hondo.json").write_text("[" * 200_000, encoding="utf-8")
    with pytest.raises(PipelineError) as error:
        desplazamientos_alcanzados(cobertura, "dominio.ts", [10])
    assert error.value.code == "cobertura_ilegible"


def test_medir_propaga_la_cobertura_ilegible(tmp_path: Path) -> None:
    cobertura = _directorio(tmp_path)
    (cobertura / "coverage-1.json").write_text(json.dumps({"result": [7]}), encoding="utf-8")
    perfil = json.loads(PERFIL.read_text(encoding="utf-8"))
    with pytest.raises(PipelineError) as error:
        medir(origen=JUGUETE, perfil=perfil, trazas=[], cobertura=cobertura)
    assert error.value.code == "cobertura_ilegible"


def _origen_con_fuga(tmp_path: Path) -> Path:
    origen = tmp_path / "origen"
    (origen / "sub").mkdir(parents=True)
    (origen / "sub" / "m.ts").write_text("x", encoding="utf-8")
    (tmp_path / "fuera.ts").write_text("ajeno", encoding="utf-8")
    (origen / "enlace.ts").symlink_to(tmp_path / "fuera.ts")
    return origen


def test_ruta_de_modulo_devuelve_la_ruta_real_dentro_del_origen(tmp_path: Path) -> None:
    origen = _origen_con_fuga(tmp_path)
    assert ruta_de_modulo(origen, "sub/m.ts") == (origen / "sub" / "m.ts").resolve()
    assert leer_modulo(origen, "sub/m.ts") == b"x"


@pytest.mark.parametrize("modulo", ["../fuera.ts", "sub/../../fuera.ts", "enlace.ts", ".", "/"])
def test_un_modulo_fuera_del_origen_no_se_lee(tmp_path: Path, modulo: str) -> None:
    origen = _origen_con_fuga(tmp_path)
    for leer in (ruta_de_modulo, leer_modulo):
        with pytest.raises(PipelineError) as error:
            leer(origen, modulo)
        assert error.value.code == "ruta_fuera_del_origen"
    with pytest.raises(PipelineError) as error:
        sitios(origen, [modulo], ["check"])
    assert error.value.code == "ruta_fuera_del_origen"


def test_una_ruta_absoluta_al_archivo_ajeno_no_se_lee(tmp_path: Path) -> None:
    origen = _origen_con_fuga(tmp_path)
    with pytest.raises(PipelineError) as error:
        leer_modulo(origen, str(tmp_path / "fuera.ts"))
    assert error.value.code == "ruta_fuera_del_origen"


@pytest.mark.parametrize("modulo", ["no-existe.ts", "sub"])
def test_un_modulo_que_no_es_archivo_da_modulo_no_encontrado(tmp_path: Path, modulo: str) -> None:
    with pytest.raises(PipelineError) as error:
        leer_modulo(_origen_con_fuga(tmp_path), modulo)
    assert error.value.code == "modulo_no_encontrado"


def test_un_nombre_de_modulo_con_byte_nulo_no_revienta(tmp_path: Path) -> None:
    with pytest.raises(PipelineError):
        leer_modulo(_origen_con_fuga(tmp_path), "sub/m\x00.ts")


def test_un_modulo_sin_permiso_de_lectura_da_modulo_ilegible(tmp_path: Path) -> None:
    if os.geteuid() == 0:
        pytest.skip("root lee cualquier archivo")
    origen = _origen_con_fuga(tmp_path)
    (origen / "sub" / "m.ts").chmod(0)
    with pytest.raises(PipelineError) as error:
        leer_modulo(origen, "sub/m.ts")
    assert error.value.code == "modulo_ilegible"


def test_un_modulo_que_no_es_utf8_da_modulo_ilegible(tmp_path: Path) -> None:
    origen = _origen_con_fuga(tmp_path)
    (origen / "binario.ts").write_bytes(b"\xff\xfe check(")
    assert leer_modulo(origen, "binario.ts") == b"\xff\xfe check("
    with pytest.raises(PipelineError) as error:
        sitios(origen, ["binario.ts"], ["check"])
    assert error.value.code == "modulo_ilegible"
```

### Cambios en `data-py/tests/traductor/test_oraculo_grabador.py`

Imports: añadir `import hashlib`, `import shutil` y `from hefesto_data.traductor.oraculo import grabador`.

Añadir al final del archivo:
```python
def _sin_sandbox(**_: object) -> list[dict[str, Any]]:
    raise AssertionError("un perfil que apunta fuera del origen no debe llegar al sandbox")


def _perfil_con(tmp_path: Path, lugar: str, modulo: str) -> tuple[Path, Path]:
    origen = tmp_path / "origen"
    shutil.copytree(JUGUETE, origen)
    (tmp_path / "fuera.ts").write_text("export const ajeno=1\n", encoding="utf-8")
    (origen / "enlace.ts").symlink_to(tmp_path / "fuera.ts")
    perfil = json.loads(PERFIL.read_text(encoding="utf-8"))
    if lugar == "consulta":
        perfil["consultas"]["pendientes"]["modulo"] = modulo
    elif lugar == "precondiciones":
        perfil["precondiciones"]["modulos"] = ["dominio.ts", modulo]
    else:
        perfil[lugar]["modulo"] = modulo
    archivo = tmp_path / "perfil.json"
    archivo.write_text(json.dumps(perfil), encoding="utf-8")
    return origen, archivo


@pytest.mark.parametrize("lugar", ["operacion", "semilla", "consulta", "precondiciones"])
@pytest.mark.parametrize("modulo", ["../fuera.ts", "enlace.ts"])
def test_un_modulo_del_perfil_fuera_del_origen_no_se_lee_ni_se_ejecuta(
    lugar: str, modulo: str, tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    origen, perfil = _perfil_con(tmp_path, lugar, modulo)
    monkeypatch.setattr(grabador, "ejecutar_lote", _sin_sandbox)
    with pytest.raises(PipelineError) as error:
        grabar(origen=origen, perfil=perfil, casos=[CASOS], salida=tmp_path / "s")
    assert error.value.code == "ruta_fuera_del_origen"
    assert not (tmp_path / "s").exists()


def test_un_modulo_del_perfil_que_no_existe_corta_antes_del_sandbox(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    origen, perfil = _perfil_con(tmp_path, "consulta", "no-existe.ts")
    monkeypatch.setattr(grabador, "ejecutar_lote", _sin_sandbox)
    with pytest.raises(PipelineError) as error:
        grabar(origen=origen, perfil=perfil, casos=[CASOS], salida=tmp_path / "s")
    assert error.value.code == "modulo_no_encontrado"
    assert not (tmp_path / "s").exists()


def test_la_huella_del_origen_no_cambia_con_la_lectura_contenida(
    sandbox: None, tmp_path: Path
) -> None:
    informe = grabar(origen=JUGUETE, perfil=PERFIL, casos=[CASOS], salida=tmp_path)
    resumen = hashlib.sha256()
    resumen.update(b"dominio.ts\0" + (JUGUETE / "dominio.ts").read_bytes() + b"\0")
    assert informe["origen_sha256"] == resumen.hexdigest()
```

### Verificación

```bash
bash $S/verificar.sh traductor-ajustes 3 --rojo '~/bin/carga-segura ta-3-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_cobertura.py tests/traductor/test_oraculo_grabador.py'
bash $S/verificar.sh traductor-ajustes 3 '~/bin/carga-segura ta-3-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_cobertura.py tests/traductor/test_oraculo_grabador.py'
bash $S/verificar.sh traductor-ajustes 3 '~/bin/carga-segura ta-3-todo -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor'
bash $S/verificar.sh traductor-ajustes 3 '~/bin/carga-segura ta-3-mypy -- env -C data-py uv run --locked --all-extras mypy'
bash $S/verificar.sh traductor-ajustes 3 '~/bin/carga-segura ta-3-ruff -- env -C data-py uv run --locked --all-extras ruff check .'
bash $S/verificar.sh traductor-ajustes 3 '~/bin/carga-segura ta-3-bandit -- env -C data-py uv run --locked --all-extras bandit -q -r src'
```
Esperado: el rojo falla (no existen `leer_modulo` ni `ruta_de_modulo`, y los perfiles con fuga llegan al sandbox
falso); los verdes con salida 0 y sin `failed` ni `skipped`; mypy, ruff y bandit limpios.

Criterios: `test_alcance_segun_la_cobertura_de_v8` (el archivo `{` se ignora) y
`test_el_informe_del_juguete_lista_lo_no_ejercitado` (cobertura real de V8, `alcanzada` verdadera) siguen en verde
sin tocarlos; `casos.py` sin cambios (la validación vive en un solo lugar, `ruta_de_modulo`).
Commit: `fix(traductor): módulos del perfil contenidos en el origen y cobertura de V8 sin confianza` con
`data-py/src/hefesto_data/traductor/oraculo/cobertura.py data-py/src/hefesto_data/traductor/oraculo/grabador.py
data-py/tests/traductor/test_oraculo_cobertura.py data-py/tests/traductor/test_oraculo_grabador.py`.

## Tarea 4 — Un rechazo descartado por inestable no cuenta como precondición ejercitada

### Archivos

Modificar: `data-py/src/hefesto_data/traductor/oraculo/grabador.py`,
`data-py/tests/traductor/test_oraculo_cobertura.py`.
Nuevos: `data-py/tests/traductor/fixtures/descartado/dominio.ts`,
`data-py/tests/traductor/fixtures/descartado.perfil.json`, `data-py/tests/traductor/fixtures/descartado.casos.json`.

### Contrato

- Regla: una precondición está **ejercitada** solo si la traza viene de un rechazo cuyo dorado quedó **estable** (se
  escribe en `dorados.jsonl`). Las trazas de registros inestables (`difiere` o `ausente`) no cuentan.
- `alcanzada` no cambia: sigue saliendo de la cobertura de V8 de la primera corrida.
- `_Tarea.trazas` y `_Corrida.trazas` pasan de lista a `dict[str, list[dict[str, Any]]]` (identificador del registro
  → traza). En `grabar`, la clasificación estable/inestable se calcula **dentro** del bloque `with` del directorio
  temporal y **antes** de `medir`, que recibe
  `trazas=[primera.trazas[r.ident] for r in estables if r.ident in primera.trazas]`.
- La firma de `medir` no cambia. El resto del informe no cambia. Con cero inestables el resultado es idéntico al
  actual (juguete 6/9, POS 87/87).

### Fixtures (contenido exacto)

`data-py/tests/traductor/fixtures/descartado/dominio.ts`:
```ts
export function seed(){return {n:0}}
function check(ok:unknown,msg:string):asserts ok{if(!ok)throw new Error(msg)}
export function act(s:any,a:any){
if(a.type==='firme'){check(a.valor>0,'Valor inválido');return {...s,n:a.valor}}
if(a.type==='voluble'){check(false,'Rechazo '+Math.random());return s}
throw new Error('Operación desconocida')}
```
`data-py/tests/traductor/fixtures/descartado.perfil.json`:
```json
{"formato":"perfil-oraculo-v1","slug":"descartado",
 "operacion":{"modulo":"dominio.ts","funcion":"act","con_actor":false,"campo_operacion":"type","campo_idempotencia":null},
 "semilla":{"modulo":"dominio.ts","funcion":"seed"},
 "consultas":{},
 "precondiciones":{"modulos":["dominio.ts"],"funciones":["check"]},
 "reloj_base":"2026-01-01T12:00:00.000Z","zona":"UTC","limites":{"tiempo_s":20,"memoria_mb":256}}
```
`data-py/tests/traductor/fixtures/descartado.casos.json`:
```json
{"formato":"casos-v1","escenarios":[
 {"id":"firme","fuente":"generado","desde":"semilla","pasos":[{"operacion":{"type":"firme","valor":0},"rechaza":"Valor inválido"}]},
 {"id":"voluble","fuente":"generado","desde":"semilla","pasos":[{"operacion":{"type":"voluble"},"rechaza":"Rechazo"}]}],
 "dirigidos":[]}
```
El rechazo de `voluble` trae un número al azar en el mensaje: las dos corridas difieren y el caso se descarta.

### Cambios en `data-py/tests/traductor/test_oraculo_cobertura.py`

Imports: añadir `from typing import Any`, `from hefesto_data.traductor.oraculo import grabador` y `Sitio` en la lista
importada de `hefesto_data.traductor.oraculo.cobertura`.

Añadir al final del archivo. El primer test no necesita sandbox (corre también en el CI); el segundo lo repite
contra el código real:
```python
DESCARTADO = FIXTURES / "descartado"
PERFIL_DESCARTADO = FIXTURES / "descartado.perfil.json"
CASOS_DESCARTADO = FIXTURES / "descartado.casos.json"


def _rechazo(peticion: dict[str, Any], mensaje: str, sitio: Sitio) -> dict[str, Any]:
    marco = {"modulo": sitio.modulo, "funcion": "act", "linea": sitio.linea}
    return {
        "id": peticion["id"],
        "aceptada": False,
        "error": {"nombre": "Error", "mensaje": mensaje},
        "traza": [{**marco, "columna": sitio.columna}],
        "estado_final": peticion["estado_inicial"],
        "retorno_es_entrada": False,
        "entrada_mutada": False,
        "entrada_tras": None,
        "ids_usados": 0,
    }


def test_un_rechazo_descartado_por_inestable_no_cuenta_como_ejercitado(
    monkeypatch: pytest.MonkeyPatch, tmp_path: Path
) -> None:
    firme, voluble = sitios(DESCARTADO, ["dominio.ts"], ["check"])
    assert (firme.linea, voluble.linea) == (4, 5)

    def falso(
        *, peticiones: list[dict[str, Any]], salida: Path | None, **_: object
    ) -> list[dict[str, Any]]:
        vuelta = "primera" if salida is not None else "segunda"
        respuestas: list[dict[str, Any]] = []
        for peticion in peticiones:
            if peticion["tipo"] == "consulta":
                respuestas.append({"id": peticion["id"], "valor": {"n": 0}})
            elif peticion["entrada"]["type"] == "firme":
                respuestas.append(_rechazo(peticion, "Valor inválido", firme))
            else:
                respuestas.append(_rechazo(peticion, f"Rechazo {vuelta}", voluble))
        return respuestas

    monkeypatch.setattr(grabador, "ejecutar_lote", falso)
    monkeypatch.setattr(grabador, "_version_nodo", lambda: "v0.0.0")
    informe = grabar(
        origen=DESCARTADO, perfil=PERFIL_DESCARTADO, casos=[CASOS_DESCARTADO], salida=tmp_path
    )
    assert informe["inestables"] == [{"id": "e.voluble.001", "motivo": "difiere"}]
    assert informe["dorados"]["total"] == 1
    assert informe["afirmaciones"]["fallidas"] == []
    medida = informe["precondiciones"]
    assert (medida["total"], medida["ejercitadas"], medida["porcentaje"]) == (2, 1, 50.0)
    assert [p["fragmento"][:12] for p in medida["no_ejercitadas"]] == ["check(false,"]


def test_en_el_sandbox_el_rechazo_inestable_tampoco_cuenta(sandbox: None, tmp_path: Path) -> None:
    informe = grabar(
        origen=DESCARTADO, perfil=PERFIL_DESCARTADO, casos=[CASOS_DESCARTADO], salida=tmp_path
    )
    assert informe["inestables"] == [{"id": "e.voluble.001", "motivo": "difiere"}]
    assert informe["fallos"] == []
    medida = informe["precondiciones"]
    assert (medida["total"], medida["ejercitadas"], medida["porcentaje"]) == (2, 1, 50.0)
    (pendiente,) = medida["no_ejercitadas"]
    assert pendiente["fragmento"].startswith("check(false,")
    assert pendiente["alcanzada"] is True
```

### Verificación

```bash
bash $S/verificar.sh traductor-ajustes 4 --rojo '~/bin/carga-segura ta-4-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_cobertura.py'
bash $S/verificar.sh traductor-ajustes 4 '~/bin/carga-segura ta-4-py -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor/test_oraculo_cobertura.py'
bash $S/verificar.sh traductor-ajustes 4 '~/bin/carga-segura ta-4-todo -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 uv run --locked --all-extras pytest tests/traductor'
bash $S/verificar.sh traductor-ajustes 4 '~/bin/carga-segura ta-4-mypy -- env -C data-py uv run --locked --all-extras mypy'
bash $S/verificar.sh traductor-ajustes 4 '~/bin/carga-segura ta-4-ruff -- env -C data-py uv run --locked --all-extras ruff check .'
```
Esperado: el rojo falla en los dos tests nuevos (hoy dan `ejercitadas == 2`); los verdes con salida 0 y sin `failed`
ni `skipped`; mypy y ruff limpios.

Criterios: los tests ya aprobados del juguete (`(9, 6, 66.7)`) y «dos grabaciones dan los mismos bytes» siguen en
verde sin tocarlos.
Commit: `fix(traductor): un rechazo descartado por inestable no cuenta como precondición ejercitada` con
`data-py/src/hefesto_data/traductor/oraculo/grabador.py data-py/tests/traductor/test_oraculo_cobertura.py
data-py/tests/traductor/fixtures/descartado data-py/tests/traductor/fixtures/descartado.perfil.json
data-py/tests/traductor/fixtures/descartado.casos.json`.

## Tarea 5 — Cierre

Un comando a la vez, todos con salida 0, **cada uno registrado con la tarea `5`** (no `final`). Si alguno obliga a
corregir, se corrige, se repite ese mismo comando letra por letra y se hace un commit `fix(traductor): …` con
`git commit --only -- <rutas>`.

```bash
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-pest -- php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-pint -- ./vendor/bin/pint --test'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-ruff -- env -C data-py uv run --locked --all-extras ruff check .'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-fmt -- env -C data-py uv run --locked --all-extras ruff format --check .'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-mypy -- env -C data-py uv run --locked --all-extras mypy'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-bandit -- env -C data-py uv run --locked --all-extras bandit -q -r src'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-pos -- env -C data-py TRADUCTOR_EXIGIR_SANDBOX=1 TRADUCTOR_EXIGIR_POS=1 TRADUCTOR_ORIGEN_POS=/home/cesar/Dev/personal/mvp/hefesto-pos-source uv run --locked --all-extras pytest'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-ci -- env -C data-py uv run --locked --all-extras pytest'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-rtf -- red-team-fuzzer .'
bash $S/verificar.sh traductor-ajustes 5 '~/bin/carga-segura ta-5-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh traductor-ajustes 5 '! grep -nE "CARGA_(MAX|MIN)_[A-Z_]*=[0-9]" .superpowers/minimax/traductor-ajustes/verificacion.txt'
bash $S/verificar.sh traductor-ajustes 5 'test -z "$(git diff --name-only cfca3da9..HEAD -- schemas/ir generador/Importador data-py/src/hefesto_data/importer data-py/pyproject.toml data-py/uv.lock tests/Generador/fixtures/ir schemas/traductor/dorado-v1.schema.json schemas/traductor/informe-traduccion-v1.schema.json schemas/traductor/autorizacion-origen-v1.schema.json schemas/traductor/dorado.tsp schemas/traductor/informe-traduccion.tsp schemas/traductor/autorizacion-origen.tsp generador/Traductor/Contratos/MotorDeEsquema.php generador/Traductor/Contratos/SemanticaDeSistemaIr.php generador/Traductor/Contratos/ValidadorDeContratos.php data-py/src/hefesto_data/traductor/contracts.py data-py/src/hefesto_data/traductor/oraculo/arnes.mjs data-py/src/hefesto_data/traductor/oraculo/casos.py traducciones)" && echo intacto'
bash $S/verificar.sh traductor-ajustes 5 'git log --format=%B cfca3da9..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'
bash $S/verificar.sh traductor-ajustes 5 'git -C /home/cesar/Dev/personal/mvp/hefesto-pos-source status --porcelain'
bash $S/verificar.sh traductor-ajustes 5 'git status --porcelain -- schemas generador tests data-py traducciones && git log --oneline -6'
```
Esperado: Pest sin `failed`; PHPStan `[OK] No errors`; Pint `passed`; ruff, mypy y bandit sin hallazgos; pytest con
POS sin `failed` y **sin ningún `skipped` en `tests/traductor`** (el POS sigue en 87/87 precondiciones y 0
inestables con el binario de Node montado solo y el lector de cobertura estricto); pytest «como el CI» en verde con
las omisiones de sandbox; los dos escáneres con salida 0 (salida 1 = hallazgo alto: se corrige, no se silencia ni se
agrega a una lista de permitidos); el `grep` de `CARGA_` sin líneas; `intacto`; `sin-atribucion`; el repo del POS sin
cambios respecto de su estado previo (hoy: una sola línea, `?? tests/middleware.test.mjs`, ajena a este carril); `git status` sin archivos del carril sin
commitear y cuatro commits del carril.

Si un test de `--testsuite=Generador` ajeno a este carril está rojo, no se toca: se reporta su nombre y su salida en
`bloqueo.md` (sin `git stash` ni `git reset`; el worktree puede tener trabajo de otra sesión).
Si un escáner marca el `subprocess.Popen` del sandbox, se documenta el motivo en su comentario `# nosec` (argumentos
en lista, sin shell, comando fijo); no se desactiva la regla global ni se añade exclusión en `pyproject.toml`.
Sin commit propio salvo correcciones: `chore(traductor): cierre de los ajustes del oráculo y del contrato`.

## Fuera de alcance

- **Semántica nueva para `nombre_original`**: unicidad entre operaciones y relación con `id` o con la `operacion` del
  dorado. Depende de cómo el extractor enlace dorado ↔ operación; se decide en ese carril. Aquí solo forma.
- **Que `requiere_step_up_mfa` sea obligatorio** o que el emisor lo exija para ciertas operaciones: lo pedido es
  opcional con omisión `false`. El emisor PHP que lo consume (Actions, panel) es del carril de generación.
- **`/etc` y `/opt` montados enteros** en el sandbox (`sandbox.py:102-110`): exponen la configuración legible del
  host. No hay red ni canal de salida distinto de los dorados, y recortarlos cambia la lista `BASE` ya aprobada y
  exige sondear qué archivos necesita Node. Hallazgo anotado para un carril de endurecimiento.
- **Llenado de disco por `/salida`**: el directorio de cobertura es escribible desde el sandbox y sin cuota; un
  dominio hostil puede escribir ahí hasta que venza el tiempo. Aquí solo se protege la **lectura** (archivo regular,
  16 MiB, forma). Acotar la escritura pide un tmpfs con tamaño y copia posterior: cambio de diseño, otro carril.
- **Matar el proceso aislado fuera de un scope de carga-segura** al superar el tope (hoy muere al vencer su
  `timeout`) y la espera de hasta 10 s por el vigía de carga-segura en llamadas no anidadas: dependen de
  `~/bin/carga-segura`, que este carril no toca.
- `salida_bytes` configurable desde `perfil-oraculo-v1`: el formato del perfil no cambia; rige la omisión de 64 MiB.
- `arnes.mjs`, `casos.py`, `contracts.py`, `MotorDeEsquema.php`, `SemanticaDeSistemaIr.php`,
  `ValidadorDeContratos.php`, los otros tres contratos y sus `.tsp`, `schemas/ir/*`, `generador/Importador/**` y
  `data-py/src/hefesto_data/importer/**`: no se editan.
- Los casos y el perfil del POS (`traducciones/pos/oraculo/`), regrabar o versionar sus dorados, el repo del POS.
- Extractores, generación PHP, oráculo de caja negra (E2), orquestador `scaffold traducir`.
- Cambios en `.github/workflows/*` (el CI sigue sin ejecutar el sandbox), en `docs/` y en el spec.
- Push, PR, CI, merge.

PLAN_LISTO
