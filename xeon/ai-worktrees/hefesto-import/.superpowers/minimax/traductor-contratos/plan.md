# traductor-contratos — contratos del traductor universal (E1, carril 1)

Repo: hefesto-scaffold, worktree `/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1` (sobre la
rama de `scaffold import`). Spec: `docs/superpowers/specs/2026-11-30-traductor-universal-design.md` §6.2, §6.4, §6.7, §7, §8.
Solo contratos: esquemas, validadores PHP y Python con los mismos códigos, corpus de paridad y espejo TypeSpec.
Ninguna lógica de traducción. Solo commits locales; sin push, PR ni CI.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando pesado va como
`bash $S/verificar.sh traductor-contratos <N|final> '~/bin/carga-segura <nombre> -- <cmd>'`. Prohibido exportar o
tocar `CARGA_MAX_*` y cualquier cupo de `carga-segura`. Un trabajo pesado a la vez.

## Diagnóstico

Patrones que este carril sigue (leídos hoy en el worktree):

- **Esquema.** `schemas/ir/modulo-ir-v1.schema.json:1-22`: `$schema` 2020-12, `$id` `https://hefesto.cl/schemas/<nombre>.json`,
  `title`, `description`, `type: object`, `additionalProperties: false`, `required`, propiedad `$schema` de tipo string y
  campo de versión `{"const": "1"}` (`:11`). Tipos compartidos en `$defs` (`:24-35`: `identifier`, `entity_name`,
  `enum_value`). Lo vigila `tests/Generador/Importador/EsquemasIrTest.php:11-18` (cabecera) y `:34-41` (corpus).
- **Validador PHP.** `generador/Importador/Ir/ValidadorIr.php:11-24` (dos fases: esquema leído del archivo, luego
  semántica solo si la primera no encontró nada), `:35-36` (forma del error `{codigo, ruta, mensaje}`, ruta JSON
  Pointer), `:107-120` (`erroresDeJson`: `json` → forma → resto), `:138-177` (subconjunto de JSON Schema que
  implementa: `$ref`, `const`, `enum`, `type`, `anyOf`, `not`, cadenas, números, listas, objetos con `properties`,
  `required`, `additionalProperties`, `propertyNames`), `:182-197` (`anyOf` con `null | X`), `:293-311` (`$ref` local),
  `:721-735` (`calza` con modificador `D`, `segmento`, `json`). **No** implementa `allOf`, `if/then`, `oneOf`,
  `maxItems` ni `patternProperties`: los esquemas nuevos no pueden usarlos.
- **No es reutilizable tal cual.** `ValidadorIr::errores()` llama a `semanticos()` (`:77-79`, `:491-496`), que lee
  `$ir['entities']`: con otro esquema revienta. El importador no se toca (PR #141 en curso), así que el motor de
  esquema del traductor es una clase nueva. Además `ValidadorIr` trabaja sobre `assoc=true` y necesita un segundo
  recorrido (`forma()`, `:343-383`) para distinguir `{}` de `[]`; un objeto con claves `"0","1"` lo ve como lista
  (`:174`). Los dorados llevan estados de forma libre: el motor nuevo recorre el valor decodificado con `assoc=false`.
- **Objeto validado y error.** `generador/Importador/Ir/ModuloIr.php:15-51` (`desdeArchivo` → `desdeJson` → valida) y
  `generador/Importador/Ir/ErrorDeIr.php:15-27` (todos los errores, mensaje saneado con
  `Generador\Consola\TextoDeTerminal::linea`, `generador/Consola/TextoDeTerminal.php:20`).
- **Validador Python.** `data-py/src/hefesto_data/importer/ir_validation.py:43-48` (`schemas_dir` con variable de
  entorno), `:51-60` (`compiled_pattern`: `\d` ASCII y `$` como `\Z`), `:72-89` (`_validator`: Draft 2020-12 con
  `pattern` propio y `number` finito, import diferido de `jsonschema`), `:108-130` (`safe_pointer`, `_issues`: nunca
  el valor), `:133-139` (`schema_errors`), `:288-299` (`ir_errors`, `validate_ir`, `IrValidationError`).
  `jsonschema>=4.23,<5` viene en el extra `importer` (`data-py/pyproject.toml:30-37`).
- **Corpus de paridad.** `tests/Generador/fixtures/ir/{validos,invalidos}/*.json` y `esperados.json` (archivo → código);
  los recorren `tests/Generador/Importador/ValidadorIrTest.php:17-33` y
  `data-py/tests/importer/test_importer_ir_validation.py:17-51` (con salto si el corpus no viajó, `:20-26`).
- **Espejo TypeSpec.** `schemas/ir/modulo-ir.tsp:1-3` (espejo de forma; nada en el repo lo compila: `grep -rn
  "modulo-ir.tsp" tests .github schemas/package.json` solo devuelve `ContratoIrTspTest`) y el candado
  `tests/Generador/Importador/ContratoIrTspTest.php:41-98` (lector por expresiones regulares; compara nombres de
  propiedad y valores de enum en los dos sentidos). El spec §7 exige espejo para los cuatro esquemas: va en la Tarea 5.
- **Lo del scaffold no viaja a los proyectos generados.** `presets/polars/Preset.php:19-20` excluye
  `/src/hefesto_data/importer` y `/tests/importer`; `.github/workflows/generador.yml:194-203` compara con
  `diff -r --exclude=importer`; lo fija `tests/Generador/ImportadorNoViajaAProyectosTest.php:11-73` (`:51` exige esa
  cadena exacta; `:59-73` prohíbe `hefesto_data.importer` fuera de `tests/importer`). El paquete Python nuevo
  (`data-py/src/hefesto_data/traductor/`, spec §7) importa del importador, así que tampoco puede viajar.
- **Comandos reales.** Pest: `php -d memory_limit=1G ./vendor/bin/pest` (`.github/workflows/ci.yml:173`), suite
  `Generador` en `phpunit.xml:16-18`. PHPStan nivel 8 con `generador` en `paths` (`phpstan.neon:5`, `:35`); `tests/`
  no se analiza. Pint: `./vendor/bin/pint --test` (`ci.yml:140`). Python (`data-py.yml:66-83`, directorio `data-py`):
  `uv sync --locked --all-extras`, `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy`
  (`pyproject.toml:55-59`: estricto, solo `src`), `uv run bandit -q -r src`, `uv run pytest`.
- **Estado del worktree.** No existen `vendor/` ni `data-py/.venv` (verificado con `ls`). Tampoco `schemas/traductor/`,
  `generador/Traductor/`, `tests/Generador/Traductor/` ni `data-py/src/hefesto_data/traductor/`: todo es nuevo.

## Patrones de diseño (Refactoring Guru)

No: son cuatro esquemas y un validador de dos fases que copia la estructura de `ValidadorIr`; no hay tres casos
concretos que pidan Strategy o Template Method (un `match` por contrato basta para la semántica).

## Tarea 1 — esquemas JSON y corpus

### Preparación (una vez, antes del primer test)

```bash
~/bin/carga-segura tc-composer -- composer install --no-interaction --prefer-dist
~/bin/carga-segura tc-uv -- bash -c "cd data-py && uv sync --locked --all-extras"
```
Si `composer install` falla por credenciales de paquetes privados: **detenerse y reportarlo**; no copiar `vendor/` de
otro worktree ni de otra rama. `vendor/` y `data-py/.venv/` no se commitean.

### Archivos nuevos

`schemas/traductor/sistema-ir-v1.schema.json`, `dorado-v1.schema.json`, `informe-traduccion-v1.schema.json`,
`autorizacion-origen-v1.schema.json`; `tests/Generador/fixtures/traductor/**`;
`tests/Generador/Traductor/EsquemasTraductorTest.php`.

Reglas comunes de los cuatro esquemas: JSON con sangría de 2 espacios; **solo** estas palabras clave: `$schema`, `$id`,
`title`, `description`, `type`, `additionalProperties`, `required`, `properties`, `$defs`, `$ref`, `const`, `enum`,
`anyOf`, `pattern`, `minLength`, `maxLength`, `minimum`, `maximum`, `minItems`, `uniqueItems`, `items`,
`propertyNames`. Todo `type: object` lleva `additionalProperties` (false o un esquema), salvo los estados de forma
libre del dorado. Claves en español sin tildes (la del spec §6.2 y §6.4).

#### `schemas/traductor/sistema-ir-v1.schema.json` (contenido exacto)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hefesto.cl/schemas/sistema-ir-v1.json",
  "title": "Contrato sistema-ir v1: operaciones, consultas, mapas, pantallas y flujos de un sistema traducido",
  "description": "Fuente de verdad. schemas/traductor/sistema-ir.tsp es su espejo, con candado de deriva en ContratosTraductorTspTest. Referencia un modulo-ir-v1 por ruta y sha256; no lo reemplaza.",
  "type": "object",
  "additionalProperties": false,
  "required": ["sistema_ir_version", "modulo", "operaciones", "consultas", "mapas", "pantallas", "flujos", "procedencia"],
  "properties": {
    "$schema": { "type": "string" },
    "sistema_ir_version": { "const": "1" },
    "modulo": { "$ref": "#/$defs/modulo" },
    "operaciones": { "type": "array", "items": { "$ref": "#/$defs/operacion" } },
    "consultas": { "type": "array", "items": { "$ref": "#/$defs/consulta" } },
    "mapas": {
      "type": "object",
      "propertyNames": { "$ref": "#/$defs/clave_de_mapa" },
      "additionalProperties": { "$ref": "#/$defs/mapa" }
    },
    "pantallas": { "type": "array", "items": { "$ref": "#/$defs/pantalla" } },
    "flujos": { "type": "array", "items": { "$ref": "#/$defs/flujo" } },
    "procedencia": {
      "type": "object",
      "propertyNames": { "$ref": "#/$defs/clave_de_nodo" },
      "additionalProperties": { "$ref": "#/$defs/procedencia" }
    }
  },
  "$defs": {
    "identifier": { "type": "string", "pattern": "^[a-z][a-z0-9_]{0,62}$" },
    "entity_name": { "type": "string", "pattern": "^[A-Z][A-Za-z0-9]{0,63}$" },
    "enum_value": { "type": "string", "pattern": "^[a-z0-9_]{1,63}$" },
    "sha256": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "dorado_id": { "type": "string", "pattern": "^[a-z0-9][a-z0-9_.-]{0,119}$" },
    "clave_de_mapa": { "type": "string", "pattern": "^[A-Z][A-Za-z0-9]{0,63}\\.[a-z][a-z0-9_]{0,62}$" },
    "clave_de_nodo": {
      "type": "string",
      "pattern": "^(?:(?:operaciones|consultas|pantallas|flujos)/[a-z][a-z0-9_]{0,62}(?:/precondiciones/[a-z][a-z0-9_]{0,62})?|mapas/[A-Z][A-Za-z0-9]{0,63}\\.[a-z][a-z0-9_]{0,62})$"
    },
    "tipo_dato": {
      "enum": ["string", "text", "int", "decimal", "boolean", "date", "datetime", "enum", "uuid", "json", "lista", "objeto"]
    },
    "modulo": {
      "type": "object",
      "additionalProperties": false,
      "required": ["ruta", "sha256"],
      "properties": {
        "ruta": {
          "type": "string",
          "maxLength": 200,
          "pattern": "^[A-Za-z0-9_][A-Za-z0-9._-]*(?:/[A-Za-z0-9_][A-Za-z0-9._-]*)*$"
        },
        "sha256": { "$ref": "#/$defs/sha256" }
      }
    },
    "campo_entrada": {
      "type": "object",
      "additionalProperties": false,
      "required": ["campo", "tipo", "requerido"],
      "properties": {
        "campo": { "$ref": "#/$defs/identifier" },
        "tipo": { "$ref": "#/$defs/tipo_dato" },
        "requerido": { "type": "boolean" },
        "limites": { "$ref": "#/$defs/limites" },
        "elementos": { "type": "array", "items": { "$ref": "#/$defs/campo_entrada" } }
      }
    },
    "limites": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "min": { "type": "number" },
        "max": { "type": "number" },
        "largo_max": { "type": "integer", "minimum": 1 },
        "valores": {
          "type": "array",
          "minItems": 1,
          "uniqueItems": true,
          "items": { "type": "string", "minLength": 1, "maxLength": 200 }
        }
      }
    },
    "precondicion": {
      "type": "object",
      "additionalProperties": false,
      "required": ["id", "mensaje_original"],
      "properties": {
        "id": { "$ref": "#/$defs/identifier" },
        "mensaje_original": { "type": "string", "minLength": 1, "maxLength": 500 },
        "expresion": { "type": "string", "minLength": 1, "maxLength": 1000 }
      }
    },
    "efecto": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "entidad", "campos"],
      "properties": {
        "tipo": { "enum": ["crear", "actualizar", "eliminar"] },
        "entidad": { "$ref": "#/$defs/entity_name" },
        "campos": { "type": "array", "uniqueItems": true, "items": { "$ref": "#/$defs/identifier" } }
      }
    },
    "error": {
      "type": "object",
      "additionalProperties": false,
      "required": ["mensaje", "precondicion"],
      "properties": {
        "mensaje": { "type": "string", "minLength": 1, "maxLength": 500 },
        "precondicion": { "$ref": "#/$defs/identifier" }
      }
    },
    "transicion": {
      "type": "object",
      "additionalProperties": false,
      "required": ["campo", "desde", "hacia"],
      "properties": {
        "campo": { "$ref": "#/$defs/identifier" },
        "desde": { "type": "array", "minItems": 1, "uniqueItems": true, "items": { "$ref": "#/$defs/enum_value" } },
        "hacia": { "$ref": "#/$defs/enum_value" }
      }
    },
    "operacion": {
      "type": "object",
      "additionalProperties": false,
      "required": ["id", "entidad", "entrada", "precondiciones", "efectos", "errores", "transicion", "actor"],
      "properties": {
        "id": { "$ref": "#/$defs/identifier" },
        "entidad": { "$ref": "#/$defs/entity_name" },
        "entrada": { "type": "array", "items": { "$ref": "#/$defs/campo_entrada" } },
        "precondiciones": { "type": "array", "items": { "$ref": "#/$defs/precondicion" } },
        "efectos": { "type": "array", "items": { "$ref": "#/$defs/efecto" } },
        "errores": { "type": "array", "items": { "$ref": "#/$defs/error" } },
        "transicion": { "anyOf": [{ "type": "null" }, { "$ref": "#/$defs/transicion" }] },
        "actor": { "enum": ["texto", "ninguno"] }
      }
    },
    "consulta": {
      "type": "object",
      "additionalProperties": false,
      "required": ["id", "entrada", "salida"],
      "properties": {
        "id": { "$ref": "#/$defs/identifier" },
        "entrada": { "type": "array", "items": { "$ref": "#/$defs/campo_entrada" } },
        "salida": { "$ref": "#/$defs/tipo_dato" }
      }
    },
    "mapa": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/valor_de_mapa" } },
    "valor_de_mapa": {
      "type": "object",
      "additionalProperties": false,
      "required": ["original", "ir"],
      "properties": {
        "original": { "type": "string", "minLength": 1, "maxLength": 200 },
        "ir": { "$ref": "#/$defs/enum_value" },
        "etiqueta": { "type": "string", "minLength": 1, "maxLength": 200 }
      }
    },
    "pantalla": {
      "type": "object",
      "additionalProperties": false,
      "required": ["id", "ruta", "proposito", "operaciones", "entidades"],
      "properties": {
        "id": { "$ref": "#/$defs/identifier" },
        "ruta": { "type": "string", "minLength": 1, "maxLength": 300 },
        "proposito": { "type": "string", "minLength": 1, "maxLength": 300 },
        "operaciones": { "type": "array", "uniqueItems": true, "items": { "$ref": "#/$defs/identifier" } },
        "entidades": { "type": "array", "uniqueItems": true, "items": { "$ref": "#/$defs/entity_name" } }
      }
    },
    "flujo": {
      "type": "object",
      "additionalProperties": false,
      "required": ["id", "pasos"],
      "properties": {
        "id": { "$ref": "#/$defs/identifier" },
        "pasos": { "type": "array", "minItems": 1, "items": { "$ref": "#/$defs/identifier" } }
      }
    },
    "procedencia": {
      "anyOf": [
        { "$ref": "#/$defs/procedencia_extraido" },
        { "$ref": "#/$defs/procedencia_observado" },
        { "$ref": "#/$defs/procedencia_inferido" }
      ]
    },
    "procedencia_extraido": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "archivo", "linea"],
      "properties": {
        "tipo": { "const": "extraido" },
        "archivo": { "type": "string", "minLength": 1, "maxLength": 300 },
        "linea": { "type": "integer", "minimum": 1 }
      }
    },
    "procedencia_observado": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "dorados"],
      "properties": {
        "tipo": { "const": "observado" },
        "dorados": { "type": "array", "minItems": 1, "uniqueItems": true, "items": { "$ref": "#/$defs/dorado_id" } }
      }
    },
    "procedencia_inferido": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "modelo", "hash"],
      "properties": {
        "tipo": { "const": "inferido" },
        "modelo": { "type": "string", "minLength": 1, "maxLength": 120 },
        "hash": { "$ref": "#/$defs/sha256" }
      }
    }
  }
}
```

Nodos con procedencia obligatoria y su clave en `procedencia` (la comprueba la semántica, Tarea 3):
`operaciones/<id>`, `operaciones/<id>/precondiciones/<id>`, `consultas/<id>`, `mapas/<Entidad.campo>`, `pantallas/<id>`,
`flujos/<id>`. Entradas, efectos y errores heredan la procedencia de su operación.

#### `schemas/traductor/dorado-v1.schema.json` (contenido exacto)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hefesto.cl/schemas/dorado-v1.json",
  "title": "Contrato dorado v1: un caso grabado del oráculo (operación o consulta)",
  "description": "Fuente de verdad. schemas/traductor/dorado.tsp es su espejo. Los estados y la entrada conservan la forma del sistema original y por eso son objetos abiertos; todo lo demás es cerrado. Solo datos sintéticos.",
  "type": "object",
  "additionalProperties": false,
  "required": ["dorado_version", "id", "fuente", "sintetico", "caso"],
  "properties": {
    "$schema": { "type": "string" },
    "dorado_version": { "const": "1" },
    "id": { "$ref": "#/$defs/dorado_id" },
    "fuente": { "enum": ["test_origen", "generado", "cobertura", "propuesto_llm"] },
    "sintetico": { "const": true },
    "caso": { "anyOf": [{ "$ref": "#/$defs/caso_operacion" }, { "$ref": "#/$defs/caso_consulta" }] }
  },
  "$defs": {
    "identifier": { "type": "string", "pattern": "^[a-z][a-z0-9_]{0,62}$" },
    "dorado_id": { "type": "string", "pattern": "^[a-z0-9][a-z0-9_.-]{0,119}$" },
    "instante": {
      "type": "string",
      "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(?:\\.[0-9]{1,3})?Z$"
    },
    "caso_operacion": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "operacion", "estado_inicial", "entrada", "actor", "reloj", "ids", "resultado"],
      "properties": {
        "tipo": { "const": "operacion" },
        "operacion": { "$ref": "#/$defs/identifier" },
        "estado_inicial": { "type": "object" },
        "entrada": { "type": "object" },
        "actor": { "type": ["string", "null"], "maxLength": 200 },
        "reloj": { "$ref": "#/$defs/instante" },
        "ids": { "type": "array", "items": { "type": "string", "minLength": 1, "maxLength": 100 } },
        "resultado": {
          "anyOf": [{ "$ref": "#/$defs/resultado_aceptado" }, { "$ref": "#/$defs/resultado_rechazado" }]
        }
      }
    },
    "resultado_aceptado": {
      "type": "object",
      "additionalProperties": false,
      "required": ["aceptada", "estado_final"],
      "properties": {
        "aceptada": { "const": true },
        "estado_final": { "type": "object" }
      }
    },
    "resultado_rechazado": {
      "type": "object",
      "additionalProperties": false,
      "required": ["aceptada", "error", "estado_final"],
      "properties": {
        "aceptada": { "const": false },
        "error": { "type": "string", "minLength": 1, "maxLength": 500 },
        "estado_final": { "type": "object" }
      }
    },
    "caso_consulta": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "consulta", "estado", "entrada", "reloj", "resultado"],
      "properties": {
        "tipo": { "const": "consulta" },
        "consulta": { "$ref": "#/$defs/identifier" },
        "estado": { "type": "object" },
        "entrada": { "type": "object" },
        "reloj": { "$ref": "#/$defs/instante" },
        "resultado": {
          "anyOf": [{ "$ref": "#/$defs/valor_de_consulta" }, { "$ref": "#/$defs/error_de_consulta" }]
        }
      }
    },
    "valor_de_consulta": {
      "type": "object",
      "additionalProperties": false,
      "required": ["valor"],
      "properties": { "valor": {} }
    },
    "error_de_consulta": {
      "type": "object",
      "additionalProperties": false,
      "required": ["error"],
      "properties": { "error": { "type": "string", "minLength": 1, "maxLength": 500 } }
    }
  }
}
```

#### `schemas/traductor/informe-traduccion-v1.schema.json` (contenido exacto)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hefesto.cl/schemas/informe-traduccion-v1.json",
  "title": "Contrato informe-traduccion v1: cobertura por plano de una corrida del traductor",
  "description": "Fuente de verdad. schemas/traductor/informe-traduccion.tsp es su espejo. Cuenta nodos; nunca lleva código ni datos del origen.",
  "type": "object",
  "additionalProperties": false,
  "required": ["informe_version", "slug", "generado_en", "planos", "procedencia", "ia", "anadidos_pendientes"],
  "properties": {
    "$schema": { "type": "string" },
    "informe_version": { "const": "1" },
    "slug": { "type": "string", "pattern": "^[a-z][a-z0-9_]{1,39}$" },
    "generado_en": { "$ref": "#/$defs/instante" },
    "planos": { "$ref": "#/$defs/planos" },
    "procedencia": { "$ref": "#/$defs/procedencia" },
    "ia": { "$ref": "#/$defs/ia" },
    "anadidos_pendientes": {
      "type": "array",
      "items": { "type": "string", "minLength": 1, "maxLength": 500 }
    }
  },
  "$defs": {
    "instante": {
      "type": "string",
      "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(?:\\.[0-9]{1,3})?Z$"
    },
    "conteo": { "type": "integer", "minimum": 0 },
    "planos": {
      "type": "object",
      "additionalProperties": false,
      "required": ["datos", "funciones", "front"],
      "properties": {
        "datos": { "$ref": "#/$defs/plano" },
        "funciones": { "$ref": "#/$defs/plano" },
        "front": { "$ref": "#/$defs/plano" }
      }
    },
    "plano": {
      "type": "object",
      "additionalProperties": false,
      "required": ["total", "sin_ia", "con_ia_verificados", "necesita_persona", "inferidos_sin_dorado"],
      "properties": {
        "total": { "$ref": "#/$defs/conteo" },
        "sin_ia": { "$ref": "#/$defs/conteo" },
        "con_ia_verificados": { "$ref": "#/$defs/conteo" },
        "necesita_persona": { "type": "array", "items": { "$ref": "#/$defs/pendiente" } },
        "inferidos_sin_dorado": { "$ref": "#/$defs/conteo" }
      }
    },
    "pendiente": {
      "type": "object",
      "additionalProperties": false,
      "required": ["nodo", "motivo"],
      "properties": {
        "nodo": { "type": "string", "minLength": 1, "maxLength": 200 },
        "motivo": { "type": "string", "minLength": 1, "maxLength": 500 }
      }
    },
    "procedencia": {
      "type": "object",
      "additionalProperties": false,
      "required": ["extraido", "observado", "inferido"],
      "properties": {
        "extraido": { "$ref": "#/$defs/conteo" },
        "observado": { "$ref": "#/$defs/conteo" },
        "inferido": { "$ref": "#/$defs/conteo" }
      }
    },
    "ia": {
      "type": "object",
      "additionalProperties": false,
      "required": ["llamadas", "costo_usd", "aciertos_cache"],
      "properties": {
        "llamadas": { "$ref": "#/$defs/conteo" },
        "costo_usd": { "type": "number", "minimum": 0 },
        "aciertos_cache": { "$ref": "#/$defs/conteo" }
      }
    }
  }
}
```

#### `schemas/traductor/autorizacion-origen-v1.schema.json` (contenido exacto)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://hefesto.cl/schemas/autorizacion-origen-v1.json",
  "title": "Contrato autorizacion-origen v1: quién declara titularidad de un origen y con qué licencia se sigue",
  "description": "Fuente de verdad. schemas/traductor/autorizacion-origen.tsp es su espejo. Registro legal (Ley 17.336): nunca entra a un prompt ni a un informe.",
  "type": "object",
  "additionalProperties": false,
  "required": ["autorizacion_version", "declarante", "origen", "fecha", "texto_aceptado", "texto_sha256", "licencia"],
  "properties": {
    "$schema": { "type": "string" },
    "autorizacion_version": { "const": "1" },
    "declarante": { "$ref": "#/$defs/declarante" },
    "origen": {
      "anyOf": [
        { "$ref": "#/$defs/origen_repositorio" },
        { "$ref": "#/$defs/origen_directorio" },
        { "$ref": "#/$defs/origen_dominio" }
      ]
    },
    "fecha": { "$ref": "#/$defs/instante" },
    "texto_aceptado": { "type": "string", "minLength": 1, "maxLength": 4000 },
    "texto_sha256": { "$ref": "#/$defs/sha256" },
    "licencia": { "$ref": "#/$defs/licencia" }
  },
  "$defs": {
    "sha256": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "commit": { "type": "string", "pattern": "^[0-9a-f]{40}$" },
    "instante": {
      "type": "string",
      "pattern": "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(?:\\.[0-9]{1,3})?Z$"
    },
    "declarante": {
      "type": "object",
      "additionalProperties": false,
      "required": ["nombre", "calidad"],
      "properties": {
        "nombre": { "type": "string", "minLength": 1, "maxLength": 120 },
        "calidad": { "enum": ["titular", "representante", "interno_hefesto"] }
      }
    },
    "origen_repositorio": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "url", "commit"],
      "properties": {
        "tipo": { "const": "repositorio" },
        "url": {
          "type": "string",
          "pattern": "^https://github\\.com/[A-Za-z0-9_.-]{1,100}/[A-Za-z0-9_.-]{1,100}$"
        },
        "commit": { "$ref": "#/$defs/commit" }
      }
    },
    "origen_directorio": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "ruta", "commit"],
      "properties": {
        "tipo": { "const": "directorio" },
        "ruta": { "type": "string", "minLength": 1, "maxLength": 300 },
        "commit": { "$ref": "#/$defs/commit" }
      }
    },
    "origen_dominio": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tipo", "dominio"],
      "properties": {
        "tipo": { "const": "dominio" },
        "dominio": {
          "type": "string",
          "maxLength": 253,
          "pattern": "^(?:[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?\\.)+[a-z]{2,63}$"
        }
      }
    },
    "licencia": {
      "type": "object",
      "additionalProperties": false,
      "required": ["spdx", "estado"],
      "properties": {
        "spdx": { "anyOf": [{ "type": "null" }, { "type": "string", "pattern": "^[A-Za-z0-9.+-]{1,64}$" }] },
        "estado": { "enum": ["permitida", "ausente_con_titularidad", "bloqueado_licencia", "decision_registrada"] },
        "decision": { "type": "string", "minLength": 1, "maxLength": 500 }
      }
    }
  }
}
```

### Corpus `tests/Generador/fixtures/traductor/`

Todo inventado a mano; nada copiado de pos-source ni de otro repo. Sin nombres de personas reales, sin secretos.

```
modulos/pos.modulo.ir.json   modulos/roto.modulo.ir.json
validos/sistema-ir-v1/{pos,minimo}.json
validos/dorado-v1/{pos_sale_aceptada,pos_sale_rechazada_stock,pos_balance}.json
validos/informe-traduccion-v1/pos.json
validos/autorizacion-origen-v1/{interna_directorio,repositorio}.json
invalidos/<contrato>/<caso>.json          (48 archivos, tabla de abajo)
esperados.json
```

**`modulos/pos.modulo.ir.json`** — un `modulo-ir-v1` válido. `SEG` abrevia, y se escribe expandido en cada campo,
`{ "classification": "internal", "storage": "plain", "searchable_hash": false, "arcop_exportable": false, "arcop_erasable": "not_applicable" }`:

```json
{
  "$schema": "https://hefesto.cl/schemas/modulo-ir-v1.json",
  "ir_version": "1",
  "module": { "slug": "pos", "name": "Punto de venta", "version": "1.0.0", "source_stack": "mixed", "requires_presets": [], "multi_tenant_key": null },
  "entities": [
    {
      "name": "Producto", "table": "pos_productos", "soft_deletes": false, "auditable": true, "rls_isolated": false, "expose_headless": false,
      "fields": [
        { "name": "id", "type": "uuid", "nullable": false, "security": SEG, "primary": true },
        { "name": "nombre", "type": "string", "nullable": false, "security": SEG, "length": 120 },
        { "name": "precio", "type": "int", "nullable": false, "security": SEG },
        { "name": "stock", "type": "int", "nullable": false, "security": SEG }
      ],
      "relations": [], "state_machine": null
    },
    {
      "name": "Venta", "table": "pos_ventas", "soft_deletes": false, "auditable": true, "rls_isolated": false, "expose_headless": false,
      "fields": [
        { "name": "id", "type": "uuid", "nullable": false, "security": SEG, "primary": true },
        { "name": "total", "type": "int", "nullable": false, "security": SEG },
        { "name": "estado", "type": "enum", "nullable": false, "security": SEG, "values": ["completada", "anulada"] },
        { "name": "medio_pago", "type": "enum", "nullable": false, "security": SEG, "values": ["efectivo", "tarjeta", "fiado"] }
      ],
      "relations": [], "state_machine": null
    }
  ],
  "business_rules": []
}
```
`modulos/roto.modulo.ir.json`: el mismo contenido con `"ir_version": "2"`.

**`validos/sistema-ir-v1/pos.json`** — `<SHA_POS>` es la salida de
`sha256sum tests/Generador/fixtures/traductor/modulos/pos.modulo.ir.json`, calculada después de escribir el módulo:

```json
{
  "$schema": "https://hefesto.cl/schemas/sistema-ir-v1.json",
  "sistema_ir_version": "1",
  "modulo": { "ruta": "modulos/pos.modulo.ir.json", "sha256": "<SHA_POS>" },
  "operaciones": [
    {
      "id": "sale",
      "entidad": "Venta",
      "entrada": [
        {
          "campo": "lineas", "tipo": "lista", "requerido": true,
          "elementos": [
            { "campo": "producto_id", "tipo": "uuid", "requerido": true },
            { "campo": "cantidad", "tipo": "int", "requerido": true, "limites": { "min": 1 } }
          ]
        },
        { "campo": "medio_pago", "tipo": "enum", "requerido": true, "limites": { "valores": ["Efectivo", "Tarjeta", "Fiado"] } },
        { "campo": "pagado", "tipo": "int", "requerido": true, "limites": { "min": 0 } }
      ],
      "precondiciones": [
        { "id": "carrito_no_vacio", "mensaje_original": "Agrega al menos un producto" },
        { "id": "stock_suficiente", "mensaje_original": "Stock insuficiente", "expresion": "producto.stock >= linea.cantidad" },
        { "id": "pago_cubre_total", "mensaje_original": "El pago no cubre el total" }
      ],
      "efectos": [
        { "tipo": "crear", "entidad": "Venta", "campos": ["id", "total", "estado", "medio_pago"] },
        { "tipo": "actualizar", "entidad": "Producto", "campos": ["stock"] }
      ],
      "errores": [
        { "mensaje": "Agrega al menos un producto", "precondicion": "carrito_no_vacio" },
        { "mensaje": "Stock insuficiente", "precondicion": "stock_suficiente" },
        { "mensaje": "El pago no cubre el total", "precondicion": "pago_cubre_total" }
      ],
      "transicion": null,
      "actor": "ninguno"
    },
    {
      "id": "void_sale",
      "entidad": "Venta",
      "entrada": [{ "campo": "venta_id", "tipo": "uuid", "requerido": true }],
      "precondiciones": [{ "id": "venta_completada", "mensaje_original": "Solo se anula una venta completada" }],
      "efectos": [
        { "tipo": "actualizar", "entidad": "Venta", "campos": ["estado"] },
        { "tipo": "actualizar", "entidad": "Producto", "campos": ["stock"] }
      ],
      "errores": [{ "mensaje": "Solo se anula una venta completada", "precondicion": "venta_completada" }],
      "transicion": { "campo": "estado", "desde": ["completada"], "hacia": "anulada" },
      "actor": "ninguno"
    }
  ],
  "consultas": [
    {
      "id": "balance",
      "entrada": [{ "campo": "medio_pago", "tipo": "enum", "requerido": false, "limites": { "valores": ["Efectivo", "Tarjeta", "Fiado"] } }],
      "salida": "int"
    }
  ],
  "mapas": {
    "Venta.estado": [
      { "original": "Completada", "ir": "completada" },
      { "original": "Anulada", "ir": "anulada" }
    ],
    "Venta.medio_pago": [
      { "original": "Efectivo", "ir": "efectivo" },
      { "original": "Tarjeta", "ir": "tarjeta" },
      { "original": "Fiado", "ir": "fiado" }
    ]
  },
  "pantallas": [],
  "flujos": [],
  "procedencia": {
    "operaciones/sale": { "tipo": "extraido", "archivo": "src/pos.ts", "linea": 41 },
    "operaciones/sale/precondiciones/carrito_no_vacio": { "tipo": "extraido", "archivo": "src/pos.ts", "linea": 43 },
    "operaciones/sale/precondiciones/stock_suficiente": { "tipo": "observado", "dorados": ["pos_sale_rechazada_stock"] },
    "operaciones/sale/precondiciones/pago_cubre_total": { "tipo": "inferido", "modelo": "modelo-de-ejemplo", "hash": "1111111111111111111111111111111111111111111111111111111111111111" },
    "operaciones/void_sale": { "tipo": "extraido", "archivo": "src/pos.ts", "linea": 77 },
    "operaciones/void_sale/precondiciones/venta_completada": { "tipo": "extraido", "archivo": "src/pos.ts", "linea": 78 },
    "consultas/balance": { "tipo": "extraido", "archivo": "src/pos.ts", "linea": 120 },
    "mapas/Venta.estado": { "tipo": "observado", "dorados": ["pos_sale_aceptada"] },
    "mapas/Venta.medio_pago": { "tipo": "extraido", "archivo": "src/pos.ts", "linea": 12 }
  }
}
```

**`validos/sistema-ir-v1/minimo.json`** (con este texto exacto en la línea de `mapas`: `  "mapas": {},`):

```json
{
  "$schema": "https://hefesto.cl/schemas/sistema-ir-v1.json",
  "sistema_ir_version": "1",
  "modulo": { "ruta": "modulos/pos.modulo.ir.json", "sha256": "<SHA_POS>" },
  "operaciones": [],
  "consultas": [],
  "mapas": {},
  "pantallas": [],
  "flujos": [],
  "procedencia": {}
}
```

**`validos/dorado-v1/pos_sale_aceptada.json`**:

```json
{
  "$schema": "https://hefesto.cl/schemas/dorado-v1.json",
  "dorado_version": "1",
  "id": "pos_sale_aceptada",
  "fuente": "generado",
  "sintetico": true,
  "caso": {
    "tipo": "operacion",
    "operacion": "sale",
    "estado_inicial": {
      "productos": [{ "id": "p-1", "nombre": "Producto de prueba", "precio": 1500, "stock": 3 }],
      "ventas": []
    },
    "entrada": { "lineas": [{ "producto_id": "p-1", "cantidad": 2 }], "medio_pago": "Efectivo", "pagado": 3000 },
    "actor": null,
    "reloj": "2026-01-15T12:00:00Z",
    "ids": ["id-0001"],
    "resultado": {
      "aceptada": true,
      "estado_final": {
        "productos": [{ "id": "p-1", "nombre": "Producto de prueba", "precio": 1500, "stock": 1 }],
        "ventas": [{ "id": "id-0001", "total": 3000, "estado": "Completada", "medio_pago": "Efectivo" }]
      }
    }
  }
}
```
`pos_sale_rechazada_stock.json`: igual, con `"id": "pos_sale_rechazada_stock"`, `"cantidad": 5`, `"pagado": 7500`, `"ids": []` y
`"resultado": { "aceptada": false, "error": "Stock insuficiente", "estado_final": <idéntico a estado_inicial> }`.

**`validos/dorado-v1/pos_balance.json`**:

```json
{
  "$schema": "https://hefesto.cl/schemas/dorado-v1.json",
  "dorado_version": "1",
  "id": "pos_balance",
  "fuente": "test_origen",
  "sintetico": true,
  "caso": {
    "tipo": "consulta",
    "consulta": "balance",
    "estado": {
      "productos": [],
      "ventas": [{ "id": "id-0001", "total": 3000, "estado": "Completada", "medio_pago": "Efectivo" }]
    },
    "entrada": { "medio_pago": "Efectivo" },
    "reloj": "2026-01-15T12:00:00Z",
    "resultado": { "valor": 3000 }
  }
}
```

**`validos/informe-traduccion-v1/pos.json`**:

```json
{
  "$schema": "https://hefesto.cl/schemas/informe-traduccion-v1.json",
  "informe_version": "1",
  "slug": "pos",
  "generado_en": "2026-11-30T12:00:00Z",
  "planos": {
    "datos": { "total": 2, "sin_ia": 2, "con_ia_verificados": 0, "necesita_persona": [], "inferidos_sin_dorado": 0 },
    "funciones": {
      "total": 6, "sin_ia": 3, "con_ia_verificados": 2,
      "necesita_persona": [{ "nodo": "operaciones/void_sale", "motivo": "El cuerpo no pasó sus dorados tras dos reintentos" }],
      "inferidos_sin_dorado": 1
    },
    "front": { "total": 0, "sin_ia": 0, "con_ia_verificados": 0, "necesita_persona": [], "inferidos_sin_dorado": 0 }
  },
  "procedencia": { "extraido": 6, "observado": 2, "inferido": 1 },
  "ia": { "llamadas": 4, "costo_usd": 0.12, "aciertos_cache": 0 },
  "anadidos_pendientes": ["Sin regla de IVA: una boleta necesita neto, IVA y total", "Cobro presencial sin contrato"]
}
```

**`validos/autorizacion-origen-v1/interna_directorio.json`** — `<SHA_TEXTO>` es el sha256 de los bytes UTF-8 de
`texto_aceptado` (`printf '%s' '<texto>' | sha256sum`):

```json
{
  "$schema": "https://hefesto.cl/schemas/autorizacion-origen-v1.json",
  "autorizacion_version": "1",
  "declarante": { "nombre": "Hefesto (declaración interna)", "calidad": "interno_hefesto" },
  "origen": { "tipo": "directorio", "ruta": "origenes/pos-de-prueba", "commit": "2222222222222222222222222222222222222222" },
  "fecha": "2026-11-30T12:00:00Z",
  "texto_aceptado": "TEXTO DE EJEMPLO PARA PRUEBAS: declaro la titularidad del sistema indicado y autorizo su traducción.",
  "texto_sha256": "<SHA_TEXTO>",
  "licencia": { "spdx": null, "estado": "ausente_con_titularidad" }
}
```
`repositorio.json`: igual, con `"declarante": { "nombre": "Titular de prueba", "calidad": "titular" }`,
`"origen": { "tipo": "repositorio", "url": "https://github.com/ejemplo/pos-de-prueba", "commit": "2222222222222222222222222222222222222222" }`
y `"licencia": { "spdx": "MIT", "estado": "permitida" }`.

**Inválidos.** Cada uno es su base con **una** mutación. Base por contrato, salvo que la fila diga otra:
sistema-ir → `validos/sistema-ir-v1/pos.json`; dorado → `pos_sale_aceptada.json`; informe → `pos.json`;
autorización → `interna_directorio.json`.

| Archivo (`invalidos/…`) | Mutación | código | ruta |
|---|---|---|---|
| `sistema-ir-v1/version_2.json` | `sistema_ir_version: "2"` | esquema | — |
| `sistema-ir-v1/propiedad_extra.json` | raíz gana `"extra": 1` | esquema | — |
| `sistema-ir-v1/sin_procedencia_raiz.json` | se quita `procedencia` | esquema | — |
| `sistema-ir-v1/mapas_arreglo.json` | `"mapas": []` | esquema | — |
| `sistema-ir-v1/precondicion_sin_mensaje.json` | `sale.precondiciones[0]` sin `mensaje_original` | esquema | — |
| `sistema-ir-v1/observado_sin_dorado.json` | procedencia de `stock_suficiente`: `"dorados": []` | esquema | — |
| `sistema-ir-v1/inferido_sin_hash.json` | procedencia de `pago_cubre_total` sin `hash` | esquema | — |
| `sistema-ir-v1/extraido_sin_linea.json` | procedencia de `operaciones/sale` sin `linea` | esquema | — |
| `sistema-ir-v1/modulo_ruta_escapa.json` | `modulo.ruta: "../modulos/pos.modulo.ir.json"` | esquema | — |
| `sistema-ir-v1/clave_de_nodo_mala.json` | procedencia gana la clave `"operaciones/Sale"` (extraido) | esquema | — |
| `sistema-ir-v1/modulo_inexistente.json` | `modulo.ruta: "modulos/no_existe.json"` | modulo_ruta | `/modulo/ruta` |
| `sistema-ir-v1/modulo_sha256.json` | `modulo.sha256`: 64 ceros | modulo_sha256 | `/modulo/sha256` |
| `sistema-ir-v1/modulo_invalido.json` | `modulo`: `modulos/roto.modulo.ir.json` con su sha256 real | modulo_invalido | `/modulo/ruta` |
| `sistema-ir-v1/operacion_duplicada.json` | se agrega al final de `operaciones` una copia de `sale` | id_duplicado | `/operaciones/2/id` |
| `sistema-ir-v1/precondicion_duplicada.json` | `sale.precondiciones` gana `{ "id": "carrito_no_vacio", "mensaje_original": "Repetida" }` | id_duplicado | `/operaciones/0/precondiciones/3/id` |
| `sistema-ir-v1/operacion_entidad.json` | `sale.entidad: "Boleta"` | entidad_inexistente | `/operaciones/0/entidad` |
| `sistema-ir-v1/efecto_entidad.json` | `void_sale.efectos[1].entidad: "Bodega"` | entidad_inexistente | `/operaciones/1/efectos/1/entidad` |
| `sistema-ir-v1/error_sin_precondicion.json` | `sale.errores[0].precondicion: "no_existe"` | referencia_inexistente | `/operaciones/0/errores/0/precondicion` |
| `sistema-ir-v1/pantalla_operacion.json` | `pantallas: [{ "id": "caja", "ruta": "/caja", "proposito": "Vender", "operaciones": ["sale", "refund"], "entidades": ["Venta"] }]` y procedencia gana `"pantallas/caja"` (extraido) | referencia_inexistente | `/pantallas/0/operaciones/1` |
| `sistema-ir-v1/flujo_paso.json` | `flujos: [{ "id": "venta_y_anulacion", "pasos": ["sale", "anular"] }]` y procedencia gana `"flujos/venta_y_anulacion"` (observado, `["pos_sale_aceptada"]`) | referencia_inexistente | `/flujos/0/pasos/1` |
| `sistema-ir-v1/transicion_sin_mapa.json` | `void_sale.transicion.campo: "medio_de_pago"` | transicion_mapa | `/operaciones/1/transicion/campo` |
| `sistema-ir-v1/transicion_hacia.json` | `void_sale.transicion.hacia: "devuelta"` | transicion_mapa | `/operaciones/1/transicion/hacia` |
| `sistema-ir-v1/transicion_desde.json` | `void_sale.transicion.desde: ["completada", "pendiente"]` | transicion_mapa | `/operaciones/1/transicion/desde/1` |
| `sistema-ir-v1/mapa_campo.json` | la clave `Venta.medio_pago` de `mapas` pasa a `Venta.total` y la de procedencia a `mapas/Venta.total` | mapa | `/mapas/Venta.total` |
| `sistema-ir-v1/mapa_valor.json` | `mapas["Venta.estado"]` gana `{ "original": "Devuelta", "ir": "devuelta" }` | mapa | `/mapas/Venta.estado/2/ir` |
| `sistema-ir-v1/mapa_original_repetido.json` | `mapas["Venta.estado"]` gana `{ "original": "Completada", "ir": "anulada" }` | mapa | `/mapas/Venta.estado/2/original` |
| `sistema-ir-v1/procedencia_faltante.json` | procedencia pierde `consultas/balance` | procedencia_faltante | `/consultas/0` |
| `sistema-ir-v1/precondicion_sin_procedencia.json` | procedencia pierde `operaciones/sale/precondiciones/pago_cubre_total` | procedencia_faltante | `/operaciones/0/precondiciones/2` |
| `sistema-ir-v1/procedencia_huerfana.json` | procedencia gana `"operaciones/refund"` (extraido) | procedencia_huerfana | `/procedencia/operaciones~1refund` |
| `dorado-v1/version_2.json` | `dorado_version: "2"` | esquema | — |
| `dorado-v1/no_sintetico.json` | `sintetico: false` | esquema | — |
| `dorado-v1/aceptada_con_error.json` | `resultado` gana `"error": "x"` | esquema | — |
| `dorado-v1/rechazada_sin_error.json` | base `pos_sale_rechazada_stock.json`, `resultado` sin `error` | esquema | — |
| `dorado-v1/consulta_valor_y_error.json` | base `pos_balance.json`, `resultado` gana `"error": "x"` | esquema | — |
| `dorado-v1/estado_arreglo.json` | `caso.estado_inicial: []` | esquema | — |
| `dorado-v1/tipo_desconocido.json` | `caso.tipo: "flujo"` | esquema | — |
| `dorado-v1/reloj_malo.json` | `caso.reloj: "ayer"` | esquema | — |
| `informe-traduccion-v1/version_2.json` | `informe_version: "2"` | esquema | — |
| `informe-traduccion-v1/sin_plano_front.json` | `planos` sin `front` | esquema | — |
| `informe-traduccion-v1/costo_infinito.json` | `"costo_usd": 1e400` (escrito a mano: es texto JSON, no pasa por un serializador) | esquema | — |
| `informe-traduccion-v1/total_no_cuadra.json` | `planos.funciones.total: 7` | informe_totales | `/planos/funciones/total` |
| `informe-traduccion-v1/inferidos_mayor_que_total.json` | `planos.datos.inferidos_sin_dorado: 3` | informe_totales | `/planos/datos/inferidos_sin_dorado` |
| `autorizacion-origen-v1/version_2.json` | `autorizacion_version: "2"` | esquema | — |
| `autorizacion-origen-v1/sin_texto.json` | sin `texto_aceptado` | esquema | — |
| `autorizacion-origen-v1/url_no_github.json` | base `repositorio.json`, `origen.url: "https://gitlab.com/ejemplo/pos"` | esquema | — |
| `autorizacion-origen-v1/commit_corto.json` | `origen.commit: "2222222"` | esquema | — |
| `autorizacion-origen-v1/calidad_desconocida.json` | `declarante.calidad: "amigo"` | esquema | — |
| `autorizacion-origen-v1/texto_alterado.json` | `texto_aceptado` gana al final `" Y algo más."` (el sha no cambia) | autorizacion_texto | `/texto_sha256` |

**`esperados.json`**: un objeto con una entrada por fila de la tabla, clave `"<contrato>/<archivo>"` y valor
`{ "codigo": "<código>", "ruta": <"ruta" o null si el código es esquema> }`. Ejemplo de dos entradas:
`"sistema-ir-v1/version_2.json": { "codigo": "esquema", "ruta": null }`,
`"sistema-ir-v1/modulo_sha256.json": { "codigo": "modulo_sha256", "ruta": "/modulo/sha256" }`.

### Test de aceptación `tests/Generador/Traductor/EsquemasTraductorTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Importador\Ir\ValidadorIr;

/** Contrato → su campo de versión. */
const TRADUCTOR_ESQUEMAS = [
    'sistema-ir-v1' => 'sistema_ir_version',
    'dorado-v1' => 'dorado_version',
    'informe-traduccion-v1' => 'informe_version',
    'autorizacion-origen-v1' => 'autorizacion_version',
];

/** Lo único que entienden los dos validadores (MotorDeEsquema en PHP, jsonschema en Python). */
const TRADUCTOR_PALABRAS = ['$schema', '$id', 'title', 'description', 'type', 'additionalProperties', 'required', 'properties', '$defs', '$ref', 'const', 'enum', 'anyOf', 'pattern', 'minLength', 'maxLength', 'minimum', 'maximum', 'minItems', 'uniqueItems', 'items', 'propertyNames'];

/** Objetos de forma libre: el estado y la entrada del sistema original, tal cual los grabó el oráculo. */
const TRADUCTOR_ABIERTOS = [
    'dorado-v1' => [
        '/$defs/caso_operacion/properties/estado_inicial',
        '/$defs/caso_operacion/properties/entrada',
        '/$defs/resultado_aceptado/properties/estado_final',
        '/$defs/resultado_rechazado/properties/estado_final',
        '/$defs/caso_consulta/properties/estado',
        '/$defs/caso_consulta/properties/entrada',
    ],
];

function esquemaDelTraductor(string $contrato): array
{
    return json_decode((string) file_get_contents(dirname(__DIR__, 3)."/schemas/traductor/{$contrato}.schema.json"), true, flags: JSON_THROW_ON_ERROR);
}

/**
 * @param  array<mixed>  $nodo
 * @param  list<string>  $abiertos
 * @return list<string>
 */
function problemasDeEsquemaDelTraductor(array $nodo, string $ruta, array $abiertos): array
{
    $problemas = [];
    foreach (array_keys($nodo) as $clave) {
        if (! in_array($clave, TRADUCTOR_PALABRAS, true)) {
            $problemas[] = "{$ruta}: palabra clave fuera del subconjunto «{$clave}»";
        }
    }
    if (($nodo['type'] ?? null) === 'object' && ! array_key_exists('additionalProperties', $nodo) && ! in_array($ruta, $abiertos, true)) {
        $problemas[] = "{$ruta}: objeto abierto sin declarar";
    }
    foreach (['properties', '$defs'] as $mapa) {
        foreach ($nodo[$mapa] ?? [] as $nombre => $hijo) {
            $problemas = [...$problemas, ...problemasDeEsquemaDelTraductor($hijo, "{$ruta}/{$mapa}/{$nombre}", $abiertos)];
        }
    }
    foreach (['items', 'additionalProperties', 'propertyNames'] as $unico) {
        if (is_array($nodo[$unico] ?? null)) {
            $problemas = [...$problemas, ...problemasDeEsquemaDelTraductor($nodo[$unico], "{$ruta}/{$unico}", $abiertos)];
        }
    }
    foreach ($nodo['anyOf'] ?? [] as $i => $rama) {
        $problemas = [...$problemas, ...problemasDeEsquemaDelTraductor($rama, "{$ruta}/anyOf/{$i}", $abiertos)];
    }

    return $problemas;
}

it('cada esquema es JSON 2020-12 con su $id, cerrado en la raíz y con versión const', function (string $contrato, string $version) {
    $esquema = esquemaDelTraductor($contrato);

    expect($esquema['$schema'])->toBe('https://json-schema.org/draft/2020-12/schema')
        ->and($esquema['$id'])->toBe("https://hefesto.cl/schemas/{$contrato}.json")
        ->and($esquema['type'])->toBe('object')
        ->and($esquema['additionalProperties'])->toBeFalse()
        ->and($esquema['properties'][$version])->toBe(['const' => '1'])
        ->and($esquema['required'])->toContain($version)
        ->and($esquema['properties']['$schema'])->toBe(['type' => 'string']);
})->with(array_map(null, array_keys(TRADUCTOR_ESQUEMAS), array_values(TRADUCTOR_ESQUEMAS)));

it('cada esquema usa solo el subconjunto soportado y no deja objetos abiertos sin declarar', function (string $contrato) {
    $problemas = problemasDeEsquemaDelTraductor(esquemaDelTraductor($contrato), '', TRADUCTOR_ABIERTOS[$contrato] ?? []);

    expect($problemas)->toBe([], implode("\n", $problemas));
})->with(array_keys(TRADUCTOR_ESQUEMAS));

it('cada contrato declara exactamente las propiedades del diseño', function () {
    $sistema = esquemaDelTraductor('sistema-ir-v1');
    $dorado = esquemaDelTraductor('dorado-v1');

    expect(array_keys($sistema['properties']))->toEqualCanonicalizing(['$schema', 'sistema_ir_version', 'modulo', 'operaciones', 'consultas', 'mapas', 'pantallas', 'flujos', 'procedencia'])
        ->and($sistema['required'])->toEqualCanonicalizing(['sistema_ir_version', 'modulo', 'operaciones', 'consultas', 'mapas', 'pantallas', 'flujos', 'procedencia'])
        ->and(array_keys($sistema['$defs']['operacion']['properties']))->toEqualCanonicalizing(['id', 'entidad', 'entrada', 'precondiciones', 'efectos', 'errores', 'transicion', 'actor'])
        ->and(array_keys($sistema['$defs']['modulo']['properties']))->toEqualCanonicalizing(['ruta', 'sha256'])
        ->and($sistema['$defs']['precondicion']['required'])->toEqualCanonicalizing(['id', 'mensaje_original'])
        ->and(array_column($sistema['$defs']['procedencia']['anyOf'], '$ref'))->toBe(['#/$defs/procedencia_extraido', '#/$defs/procedencia_observado', '#/$defs/procedencia_inferido'])
        ->and($sistema['$defs']['procedencia_observado']['properties']['dorados']['minItems'])->toBe(1)
        ->and(array_keys($dorado['properties']))->toEqualCanonicalizing(['$schema', 'dorado_version', 'id', 'fuente', 'sintetico', 'caso'])
        ->and(array_column($dorado['properties']['caso']['anyOf'], '$ref'))->toBe(['#/$defs/caso_operacion', '#/$defs/caso_consulta'])
        ->and($dorado['properties']['sintetico'])->toBe(['const' => true])
        ->and(array_keys($dorado['$defs']['caso_operacion']['properties']))->toEqualCanonicalizing(['tipo', 'operacion', 'estado_inicial', 'entrada', 'actor', 'reloj', 'ids', 'resultado'])
        ->and(array_keys($dorado['$defs']['caso_consulta']['properties']))->toEqualCanonicalizing(['tipo', 'consulta', 'estado', 'entrada', 'reloj', 'resultado'])
        ->and(array_keys(esquemaDelTraductor('informe-traduccion-v1')['properties']))->toEqualCanonicalizing(['$schema', 'informe_version', 'slug', 'generado_en', 'planos', 'procedencia', 'ia', 'anadidos_pendientes'])
        ->and(array_keys(esquemaDelTraductor('informe-traduccion-v1')['$defs']['plano']['properties']))->toEqualCanonicalizing(['total', 'sin_ia', 'con_ia_verificados', 'necesita_persona', 'inferidos_sin_dorado'])
        ->and(array_keys(esquemaDelTraductor('autorizacion-origen-v1')['properties']))->toEqualCanonicalizing(['$schema', 'autorizacion_version', 'declarante', 'origen', 'fecha', 'texto_aceptado', 'texto_sha256', 'licencia']);
});

it('el corpus tiene un esperado por cada inválido y válidos de los cuatro contratos', function () {
    $raiz = base_path('tests/Generador/fixtures/traductor');
    $esperados = json_decode((string) file_get_contents("{$raiz}/esperados.json"), true, flags: JSON_THROW_ON_ERROR);
    $archivos = array_map(fn (string $ruta): string => basename(dirname($ruta)).'/'.basename($ruta), glob("{$raiz}/invalidos/*/*.json") ?: []);

    expect(array_keys($esperados))->toEqualCanonicalizing($archivos)
        ->and(count($archivos))->toBe(48)
        ->and(array_values(array_unique(array_column($esperados, 'codigo'))))->toEqualCanonicalizing(['esquema', 'modulo_ruta', 'modulo_sha256', 'modulo_invalido', 'id_duplicado', 'entidad_inexistente', 'referencia_inexistente', 'transicion_mapa', 'mapa', 'procedencia_faltante', 'procedencia_huerfana', 'informe_totales', 'autorizacion_texto']);
    foreach ($esperados as $archivo => $esperado) {
        expect(array_keys($esperado))->toBe(['codigo', 'ruta'], $archivo)
            ->and($esperado['codigo'] === 'esquema' ? $esperado['ruta'] === null : str_starts_with((string) $esperado['ruta'], '/'))->toBeTrue($archivo);
    }
    foreach (array_keys(TRADUCTOR_ESQUEMAS) as $contrato) {
        expect(glob("{$raiz}/validos/{$contrato}/*.json") ?: [])->not->toBeEmpty()
            ->and(glob("{$raiz}/invalidos/{$contrato}/*.json") ?: [])->not->toBeEmpty();
    }
});

it('el módulo POS del corpus es un modulo-ir-v1 válido sin máquina de estados y pos.json lo cita por su sha256', function () {
    $raiz = base_path('tests/Generador/fixtures/traductor');
    $json = (string) file_get_contents("{$raiz}/modulos/pos.modulo.ir.json");
    $modulo = json_decode($json, true, flags: JSON_THROW_ON_ERROR);
    $validador = ValidadorIr::delScaffold(base_path());

    expect($validador->erroresDeJson($json))->toBe([])
        ->and(array_column($modulo['entities'], 'state_machine'))->toBe([null, null])
        ->and($validador->erroresDeJson((string) file_get_contents("{$raiz}/modulos/roto.modulo.ir.json")))->not->toBe([]);
    foreach (['pos', 'minimo'] as $nombre) {
        $ir = json_decode((string) file_get_contents("{$raiz}/validos/sistema-ir-v1/{$nombre}.json"), true, flags: JSON_THROW_ON_ERROR);
        expect($ir['modulo'])->toBe(['ruta' => 'modulos/pos.modulo.ir.json', 'sha256' => hash('sha256', $json)]);
    }
});

it('las autorizaciones y los dorados válidos son de ejemplo: texto con su sha256 y datos sintéticos', function () {
    $raiz = base_path('tests/Generador/fixtures/traductor/validos');
    foreach (glob("{$raiz}/autorizacion-origen-v1/*.json") ?: [] as $ruta) {
        $autorizacion = json_decode((string) file_get_contents($ruta), true, flags: JSON_THROW_ON_ERROR);
        expect($autorizacion['texto_sha256'])->toBe(hash('sha256', $autorizacion['texto_aceptado']), $ruta)
            ->and($autorizacion['texto_aceptado'])->toStartWith('TEXTO DE EJEMPLO PARA PRUEBAS');
    }
    foreach (glob("{$raiz}/dorado-v1/*.json") ?: [] as $ruta) {
        expect(json_decode((string) file_get_contents($ruta), true, flags: JSON_THROW_ON_ERROR)['sintetico'])->toBeTrue($ruta);
    }
});
```

### Verificación

```bash
bash $S/verificar.sh traductor-contratos 1 --rojo '~/bin/carga-segura tc-t1-rojo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/EsquemasTraductorTest.php'
bash $S/verificar.sh traductor-contratos 1 '~/bin/carga-segura tc-t1-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/EsquemasTraductorTest.php'
bash $S/verificar.sh traductor-contratos 1 '~/bin/carga-segura tc-t1-ir -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/EsquemasIrTest.php tests/Generador/Importador/ValidadorIrTest.php'
bash $S/verificar.sh traductor-contratos 1 'for f in $(find schemas/traductor tests/Generador/fixtures/traductor -name "*.json" ! -name costo_infinito.json); do python3 -c "import json,sys; json.load(open(sys.argv[1]))" "$f" || exit 1; done; echo json-ok'
```
Esperado: el primero (rojo) falla antes de crear los archivos; los dos de Pest terminan con salida 0 y sin `failed`;
el último imprime `json-ok`.

Criterios: los cuatro esquemas con el contenido exacto de arriba; 48 inválidos, uno por fila; `git diff --stat` no
toca `schemas/ir/` ni `tests/Generador/fixtures/ir/`.
Commit: `git commit --only -m "feat(traductor): esquemas y corpus de los contratos del traductor" -- schemas/traductor tests/Generador/fixtures/traductor tests/Generador/Traductor/EsquemasTraductorTest.php`.

## Tarea 2 — motor de esquema PHP

### Archivos nuevos

`generador/Traductor/Contratos/MotorDeEsquema.php`, `tests/Generador/Traductor/MotorDeEsquemaTest.php`.

### Contrato

```php
namespace Generador\Traductor\Contratos;

final class MotorDeEsquema
{
    /** @param array<string, mixed> $esquema  el esquema decodificado con assoc=true */
    public function __construct(private readonly array $esquema) {}

    /** RuntimeException si el archivo no se lee, no es JSON o no es un objeto (mismos textos que ValidadorIr::desdeArchivo, con «del contrato»). */
    public static function desdeArchivo(string $rutaEsquema): self;

    /**
     * @param  mixed  $crudo  el documento decodificado con json_decode($json, false): objeto = stdClass, lista = array
     * @return list<array{codigo: string, ruta: string, mensaje: string}>  todos con código `esquema`
     */
    public function errores(mixed $crudo): array;
}
```

Es el porte de la fase 1 de `ValidadorIr` (`generador/Importador/Ir/ValidadorIr.php:138-335` y `:708-735`), método
por método y con los mismos mensajes, con estas diferencias y ninguna otra:

1. El valor llega con `assoc=false`. «Es objeto» = `$valor instanceof \stdClass`; «es lista» = `is_array($valor)`.
   No hay `array_is_list` ni recorrido `forma()`: un objeto con claves `"0"`, `"1"` es un objeto y `[]` nunca lo es.
   Las propiedades se recorren con `get_object_vars()` y la clave siempre se convierte a string.
2. `uniqueItems` compara `json_encode` de cada elemento (como hoy).
3. No se portan `not` ni las condicionales `allOf`/`if`: los esquemas del traductor no los usan. Una palabra clave de
   `type` desconocida o un `$ref` que no empiece por `#/` siguen lanzando `RuntimeException`.
4. Ningún mensaje incluye el valor del documento (solo constantes del esquema), igual que el original.
5. Las rutas son JSON Pointer con `~0`/`~1` (`segmento()`), raíz `''`.

Orden de errores de un objeto: primero las requeridas que faltan (`<ruta>/<propiedad>`, «es requerida»), después cada
propiedad en el orden del documento; una propiedad no declarada con `additionalProperties: false` da un error en
`<ruta>/<propiedad>` («propiedad no permitida»). `anyOf` sin coincidencia: si quitando la rama `null` queda una sola,
se informan los errores de esa rama; si no, un error en la ruta del valor.

### Test de aceptación `tests/Generador/Traductor/MotorDeEsquemaTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Contratos\MotorDeEsquema;

const MOTOR_CORPUS = __DIR__.'/../fixtures/traductor';

/**
 * @param  array<string, mixed>  $esquema
 * @return list<string>
 */
function rutasDelMotor(array $esquema, string $json): array
{
    $errores = (new MotorDeEsquema($esquema))->errores(json_decode($json, false, flags: JSON_THROW_ON_ERROR));
    foreach ($errores as $error) {
        expect(array_keys($error))->toBe(['codigo', 'ruta', 'mensaje'])->and($error['codigo'])->toBe('esquema');
    }

    return array_column($errores, 'ruta');
}

function motorDelContrato(string $contrato): MotorDeEsquema
{
    return MotorDeEsquema::desdeArchivo(base_path("schemas/traductor/{$contrato}.schema.json"));
}

const MOTOR_NODO = [
    '$defs' => ['nodo' => ['type' => 'object', 'additionalProperties' => false, 'properties' => ['hijos' => ['type' => 'array', 'items' => ['$ref' => '#/$defs/nodo']]]]],
    '$ref' => '#/$defs/nodo',
];

it('aplica cada palabra clave del subconjunto', function (array $esquema, string $json, array $rutas) {
    expect(rutasDelMotor($esquema, $json))->toBe($rutas);
})->with([
    'objeto vacío es objeto' => [['type' => 'object'], '{}', []],
    'arreglo vacío no es objeto' => [['type' => 'object'], '[]', ['']],
    'objeto vacío no es arreglo' => [['type' => 'array'], '{}', ['']],
    'objeto con claves numéricas es objeto' => [['type' => 'object'], '{"0":1,"1":2}', []],
    'requerida ausente' => [['type' => 'object', 'required' => ['a']], '{}', ['/a']],
    'propiedad no declarada' => [['type' => 'object', 'additionalProperties' => false, 'properties' => ['a' => ['type' => 'integer']]], '{"a":1,"x":1}', ['/x']],
    'additionalProperties con esquema' => [['type' => 'object', 'additionalProperties' => ['type' => 'integer']], '{"x":"s","y":2}', ['/x']],
    'propertyNames' => [['type' => 'object', 'propertyNames' => ['type' => 'string', 'pattern' => '^[a-z]+$']], '{"A":1}', ['/A']],
    'clave con barra y tilde' => [['type' => 'object', 'additionalProperties' => false], '{"a/b~c":1}', ['/a~1b~0c']],
    'patrón sin salto de línea final' => [['type' => 'string', 'pattern' => '^a$'], '"a\n"', ['']],
    'patrón que calza' => [['type' => 'string', 'pattern' => '^a$'], '"a"', []],
    'largo mínimo' => [['type' => 'string', 'minLength' => 2], '"a"', ['']],
    'largo máximo cuenta caracteres' => [['type' => 'string', 'maxLength' => 2], '"ñañ"', ['']],
    'const' => [['const' => '1'], '"2"', ['']],
    'const booleano' => [['const' => true], 'false', ['']],
    'enum' => [['enum' => ['a', 'b']], '"c"', ['']],
    'tipo múltiple' => [['type' => ['string', 'null']], 'null', []],
    'entero con parte decimal cero' => [['type' => 'integer'], '1.0', []],
    'entero con decimales' => [['type' => 'integer'], '1.5', ['']],
    'mínimo' => [['type' => 'integer', 'minimum' => 1], '0', ['']],
    'máximo' => [['type' => 'number', 'maximum' => 1], '1.5', ['']],
    'número fuera de rango' => [['type' => 'number'], '1e400', ['']],
    'minItems' => [['type' => 'array', 'minItems' => 1], '[]', ['']],
    'uniqueItems con objetos' => [['type' => 'array', 'uniqueItems' => true, 'items' => ['type' => 'object']], '[{"a":1},{"a":1}]', ['']],
    'items' => [['type' => 'array', 'items' => ['type' => 'integer']], '[1,"x",3,"y"]', ['/1', '/3']],
    'anyOf null o X informa el error de X' => [['anyOf' => [['type' => 'null'], ['type' => 'object', 'required' => ['a']]]], '{}', ['/a']],
    'anyOf null o X acepta null' => [['anyOf' => [['type' => 'null'], ['type' => 'object', 'required' => ['a']]]], 'null', []],
    'anyOf sin coincidencia' => [['anyOf' => [['type' => 'string'], ['type' => 'integer']]], 'true', ['']],
    'anyOf con variantes cerradas' => [['anyOf' => [['type' => 'object', 'additionalProperties' => false, 'required' => ['a'], 'properties' => ['a' => ['const' => 1]]], ['type' => 'object', 'additionalProperties' => false, 'required' => ['b'], 'properties' => ['b' => ['const' => 2]]]]], '{"b":2}', []],
    'esquema vacío acepta todo' => [['type' => 'object', 'properties' => ['valor' => []]], '{"valor":[1,{"x":null}]}', []],
    'referencia recursiva' => [MOTOR_NODO, '{"hijos":[{"hijos":[{"x":1}]}]}', ['/hijos/0/hijos/0/x']],
]);

it('una referencia rota o externa es un error del esquema, no del documento', function (string $referencia) {
    expect(fn () => (new MotorDeEsquema(['$ref' => $referencia]))->errores(1))->toThrow(RuntimeException::class);
})->with(['#/$defs/no_existe', 'https://ejemplo.invalid/otro.json']);

it('desdeArchivo falla con un archivo que no existe', function () {
    expect(fn () => MotorDeEsquema::desdeArchivo('/no/existe.schema.json'))->toThrow(RuntimeException::class);
});

it('ningún mensaje repite un valor del documento', function () {
    $errores = (new MotorDeEsquema(['type' => 'object', 'additionalProperties' => false, 'properties' => ['a' => ['type' => 'string', 'pattern' => '^[a-z]+$'], 'b' => ['enum' => ['x']], 'c' => ['const' => 'y']]]))
        ->errores(json_decode('{"a":"CENTINELA_1","b":"CENTINELA_2","c":"CENTINELA_3"}', false, flags: JSON_THROW_ON_ERROR));

    expect(array_column($errores, 'ruta'))->toBe(['/a', '/b', '/c']);
    foreach ($errores as $error) {
        expect($error['mensaje'])->not->toContain('CENTINELA');
    }
});

it('cada válido del corpus cumple el esquema de su contrato', function (string $contrato, string $ruta) {
    expect(motorDelContrato($contrato)->errores(json_decode((string) file_get_contents($ruta), false, flags: JSON_THROW_ON_ERROR)))->toBe([]);
})->with(function () {
    $casos = [];
    foreach (glob(MOTOR_CORPUS.'/validos/*/*.json') ?: [] as $ruta) {
        $casos[basename(dirname($ruta)).'/'.basename($ruta)] = [basename(dirname($ruta)), $ruta];
    }

    return $casos;
});

it('cada inválido del corpus se rechaza en el esquema si y solo si su código esperado es esquema', function (string $archivo, string $codigo) {
    [$contrato] = explode('/', $archivo);
    $errores = motorDelContrato($contrato)->errores(json_decode((string) file_get_contents(MOTOR_CORPUS."/invalidos/{$archivo}"), false, flags: JSON_THROW_ON_ERROR));

    expect($errores !== [])->toBe($codigo === 'esquema');
})->with(function () {
    $esperados = json_decode((string) file_get_contents(MOTOR_CORPUS.'/esperados.json'), true, flags: JSON_THROW_ON_ERROR);
    $casos = [];
    foreach ($esperados as $archivo => $esperado) {
        $casos[$archivo] = [$archivo, $esperado['codigo']];
    }

    return $casos;
});
```

### Verificación

```bash
bash $S/verificar.sh traductor-contratos 2 --rojo '~/bin/carga-segura tc-t2-rojo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/MotorDeEsquemaTest.php'
bash $S/verificar.sh traductor-contratos 2 '~/bin/carga-segura tc-t2-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/MotorDeEsquemaTest.php'
bash $S/verificar.sh traductor-contratos 2 '~/bin/carga-segura tc-t2-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G generador/Traductor'
bash $S/verificar.sh traductor-contratos 2 '~/bin/carga-segura tc-t2-pint -- ./vendor/bin/pint --test generador/Traductor tests/Generador/Traductor'
```
Esperado: rojo falla (la clase no existe); Pest con salida 0 y sin `failed`; PHPStan `[OK] No errors`; Pint `passed`.
Si Pint pide formato, correr `./vendor/bin/pint generador/Traductor tests/Generador/Traductor` (solo cambia espacios; las
aserciones no se tocan) y repetir.

Criterios: `git diff --stat` no toca `generador/Importador/`; el motor no importa nada de `Generador\Importador`.
Commit: `git commit --only -m "feat(traductor): motor de esquema que distingue objetos de listas" -- generador/Traductor/Contratos/MotorDeEsquema.php tests/Generador/Traductor/MotorDeEsquemaTest.php`.

## Tarea 3 — validador de contratos PHP y su semántica

### Archivos nuevos

`generador/Traductor/Contratos/{Contrato,ValidadorDeContratos,SemanticaDeSistemaIr,ErrorDeContrato,SistemaIr}.php`,
`tests/Generador/Traductor/ValidadorDeContratosTest.php`.

### Contrato

```php
namespace Generador\Traductor\Contratos;

enum Contrato: string
{
    case SistemaIr = 'sistema-ir-v1';
    case Dorado = 'dorado-v1';
    case InformeDeTraduccion = 'informe-traduccion-v1';
    case AutorizacionDeOrigen = 'autorizacion-origen-v1';

    public function archivoDeEsquema(): string;   // "{$this->value}.schema.json"
}

final class ValidadorDeContratos
{
    public function __construct(private readonly string $raizScaffold) {}
    public static function delScaffold(string $raiz): self;

    /**
     * `json` si no decodifica; si no, los de esquema (MotorDeEsquema); si no hay, los semánticos del contrato.
     * $directorioBase: contra él se resuelve `modulo.ruta` de un sistema-ir. Los otros contratos lo ignoran.
     *
     * @return list<array{codigo: string, ruta: string, mensaje: string}>
     */
    public function erroresDeJson(Contrato $contrato, string $json, ?string $directorioBase = null): array;

    /** Lanza ErrorDeContrato con todos los errores. */
    public function validarJson(Contrato $contrato, string $json, ?string $directorioBase = null): void;
}

/** Mismo patrón que ErrorDeIr: una línea por error, saneada con TextoDeTerminal::linea. */
final class ErrorDeContrato extends \RuntimeException
{
    /** @param list<array{codigo: string, ruta: string, mensaje: string}> $errores */
    public function __construct(public readonly Contrato $contrato, public readonly array $errores);
}

/** Un sistema-ir ya validado (patrón de ModuloIr). */
final class SistemaIr
{
    /** $directorioBase null = el directorio del archivo. ErrorDeContrato (código `json`) si no se puede leer. */
    public static function desdeArchivo(string $ruta, ValidadorDeContratos $validador, ?string $directorioBase = null): self;
    public static function desdeJson(string $json, ValidadorDeContratos $validador, string $directorioBase): self;
    /** @return list<array<string, mixed>> */
    public function operaciones(): array;
    /** @return list<array<string, mixed>> */
    public function consultas(): array;
    /** @return array<string, list<array<string, string>>> */
    public function mapas(): array;
    public function rutaDelModulo(): string;
    public function sha256DelModulo(): string;
    /** @return array<string, mixed> */
    public function aArray(): array;
}
```

Esquemas en `{$raizScaffold}/schemas/traductor/`. El `modulo-ir-v1` referido se valida con
`Generador\Importador\Ir\ValidadorIr::delScaffold($raizScaffold)->erroresDeJson($contenido)` (solo se usa, no se edita).
La semántica trabaja sobre `json_decode($json, true)` (ya pasó el esquema: las formas están garantizadas).

### Semántica (idéntica en PHP y en Python; mismos códigos y mismas rutas)

**sistema-ir-v1** (`SemanticaDeSistemaIr`), en este orden:

- **S1 módulo.** Sin directorio base, o `realpath` del directorio falla → `modulo_ruta` en `/modulo/ruta`. Se resuelve
  `realpath(base.'/'.ruta)`: si no existe, no es archivo o no queda **dentro** del directorio base real (prefijo
  `base.DIRECTORY_SEPARATOR`; así un enlace simbólico que sale no se lee) → `modulo_ruta` en `/modulo/ruta`. El
  archivo se lee **una vez**; sobre esos mismos bytes: sha256 distinto de `modulo.sha256` → `modulo_sha256` en
  `/modulo/sha256`; si coincide y el contenido no es un `modulo-ir-v1` válido → `modulo_invalido` en `/modulo/ruta`.
  Con cualquier error de S1 no hay entidades: S3 y S5 se saltan.
- **S2 ids únicos.** Repetido en `operaciones`, `consultas`, `pantallas` o `flujos` → `id_duplicado` en
  `/<colección>/<i>/id` (la segunda aparición y siguientes). Repetido en las `precondiciones` de una operación →
  `id_duplicado` en `/operaciones/<i>/precondiciones/<j>/id`.
- **S3 entidades.** No está en el módulo → `entidad_inexistente` en `/operaciones/<i>/entidad`,
  `/operaciones/<i>/efectos/<k>/entidad` o `/pantallas/<p>/entidades/<q>`.
- **S4 referencias.** `errores[k].precondicion` que no es una precondición de esa operación →
  `referencia_inexistente` en `/operaciones/<i>/errores/<k>/precondicion`; operación desconocida en
  `/pantallas/<p>/operaciones/<q>` o `/flujos/<f>/pasos/<s>` → `referencia_inexistente`.
- **S5 mapas.** Clave `Entidad.campo`: si la entidad no existe, o el campo no existe o no es `enum` → `mapa` en
  `/mapas/<clave>` (y no se revisan sus valores). Si no: `ir` que no está en `values` del campo → `mapa` en
  `/mapas/<clave>/<m>/ir`; `original` repetido dentro del mapa → `mapa` en `/mapas/<clave>/<m>/original`. Un mismo
  `ir` puede repetirse (varios textos del original pueden caer en un valor).
- **S6 transiciones.** Operación con `transicion`: la clave `<entidad de la operación>.<campo>` no está en `mapas` →
  `transicion_mapa` en `/operaciones/<i>/transicion/campo`. Si está: cada `desde[d]` que no sea un `ir` de ese mapa →
  `/operaciones/<i>/transicion/desde/<d>`; `hacia` que no lo sea → `/operaciones/<i>/transicion/hacia`.
- **S7 procedencia.** Nodo sin su clave en `procedencia` → `procedencia_faltante` en la ruta del nodo
  (`/operaciones/<i>`, `/operaciones/<i>/precondiciones/<j>`, `/consultas/<i>`, `/mapas/<clave>`, `/pantallas/<i>`,
  `/flujos/<i>`). Clave de `procedencia` que no corresponde a ningún nodo → `procedencia_huerfana` en
  `/procedencia/<clave>`. Que un nodo `observado` cite al menos un dorado, y que `extraido` lleve archivo y línea e
  `inferido` modelo y hash, lo impone el esquema (`procedencia_*`): sale con código `esquema`.

`<clave>` va como segmento de JSON Pointer (`/` → `~1`): `operaciones/refund` → `/procedencia/operaciones~1refund`.

**informe-traduccion-v1**: por cada plano `p` de `datos`, `funciones`, `front`: `total` distinto de
`sin_ia + con_ia_verificados + count(necesita_persona)` → `informe_totales` en `/planos/<p>/total`;
`inferidos_sin_dorado > total` → `informe_totales` en `/planos/<p>/inferidos_sin_dorado`.

**autorizacion-origen-v1**: sha256 de los bytes UTF-8 de `texto_aceptado` distinto de `texto_sha256` →
`autorizacion_texto` en `/texto_sha256`.

**dorado-v1**: sin semántica (sus dos variantes y resultados los cierra el esquema).

Los mensajes son en español y pueden nombrar identificadores ya validados por patrón (ids, entidades, claves);
nunca textos libres del documento (`mensaje_original`, `texto_aceptado`, estados, `declarante.nombre`).

### Test de aceptación `tests/Generador/Traductor/ValidadorDeContratosTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Traductor\Contratos\Contrato;
use Generador\Traductor\Contratos\ErrorDeContrato;
use Generador\Traductor\Contratos\SistemaIr;
use Generador\Traductor\Contratos\ValidadorDeContratos;
use Symfony\Component\Filesystem\Filesystem;

const TRADUCTOR_CORPUS = __DIR__.'/../fixtures/traductor';

/** Como cadenas y no como casos del enum: los datasets se resuelven al cargar el archivo. */
const TRADUCTOR_CONTRATOS = ['sistema-ir-v1', 'dorado-v1', 'informe-traduccion-v1', 'autorizacion-origen-v1'];

function documentoDelTraductor(string $relativa): stdClass
{
    return json_decode((string) file_get_contents(TRADUCTOR_CORPUS.'/'.$relativa), false, flags: JSON_THROW_ON_ERROR);
}

/**
 * @return list<array{0: string, 1: string}>
 */
function paresDelTraductor(Contrato $contrato, mixed $documento, ?string $base = TRADUCTOR_CORPUS): array
{
    $json = (string) json_encode($documento, JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRESERVE_ZERO_FRACTION);

    return array_map(
        fn (array $error): array => [$error['codigo'], $error['ruta']],
        ValidadorDeContratos::delScaffold(base_path())->erroresDeJson($contrato, $json, $base),
    );
}

it('acepta cada documento válido del corpus', function (string $contrato, string $ruta) {
    $errores = ValidadorDeContratos::delScaffold(base_path())->erroresDeJson(Contrato::from($contrato), (string) file_get_contents($ruta), TRADUCTOR_CORPUS);

    expect($errores)->toBe([]);
})->with(function () {
    $casos = [];
    foreach (glob(TRADUCTOR_CORPUS.'/validos/*/*.json') ?: [] as $ruta) {
        $casos[basename(dirname($ruta)).'/'.basename($ruta)] = [basename(dirname($ruta)), $ruta];
    }

    return $casos;
});

it('rechaza cada inválido con el código y la ruta esperados', function (string $archivo, string $codigo, ?string $ruta) {
    [$contrato] = explode('/', $archivo);
    $errores = ValidadorDeContratos::delScaffold(base_path())->erroresDeJson(Contrato::from($contrato), (string) file_get_contents(TRADUCTOR_CORPUS."/invalidos/{$archivo}"), TRADUCTOR_CORPUS);

    expect($errores)->not->toBe([]);
    foreach ($errores as $error) {
        expect(array_keys($error))->toBe(['codigo', 'ruta', 'mensaje'])
            ->and($error['ruta'] === '' || str_starts_with($error['ruta'], '/'))->toBeTrue();
    }
    if ($codigo === 'esquema') {
        expect(array_values(array_unique(array_column($errores, 'codigo'))))->toBe(['esquema']);
    } else {
        expect(array_map(fn (array $error): array => [$error['codigo'], $error['ruta']], $errores))->toBe([[$codigo, $ruta]]);
    }
})->with(function () {
    $esperados = json_decode((string) file_get_contents(TRADUCTOR_CORPUS.'/esperados.json'), true, flags: JSON_THROW_ON_ERROR);
    $casos = [];
    foreach ($esperados as $archivo => $esperado) {
        $casos[$archivo] = [$archivo, $esperado['codigo'], $esperado['ruta']];
    }

    return $casos;
});

it('un JSON roto da el código json', function (string $contrato) {
    $errores = ValidadorDeContratos::delScaffold(base_path())->erroresDeJson(Contrato::from($contrato), '{');

    expect(array_column($errores, 'codigo'))->toBe(['json'])->and($errores[0]['ruta'])->toBe('');
})->with(TRADUCTOR_CONTRATOS);

it('rechaza lo que no es objeto', function (string $contrato, string $json) {
    $errores = ValidadorDeContratos::delScaffold(base_path())->erroresDeJson(Contrato::from($contrato), $json, TRADUCTOR_CORPUS);

    expect(array_values(array_unique(array_column($errores, 'codigo'))))->toBe(['esquema']);
})->with(TRADUCTOR_CONTRATOS)->with(['null', '"texto"', '[1,2]']);

it('los errores de esquema cortan antes de los semánticos', function () {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->modulo->sha256 = str_repeat('0', 64);   // semántico
    $ir->sistema_ir_version = '2';                // esquema

    expect(array_values(array_unique(array_column(paresDelTraductor(Contrato::SistemaIr, $ir), 0))))->toBe(['esquema']);
});

it('mapas vacío es un objeto y no un arreglo', function () {
    $validador = ValidadorDeContratos::delScaffold(base_path());
    $minimo = (string) file_get_contents(TRADUCTOR_CORPUS.'/validos/sistema-ir-v1/minimo.json');
    $arreglo = str_replace('"mapas": {}', '"mapas": []', $minimo);
    $errores = $validador->erroresDeJson(Contrato::SistemaIr, $arreglo, TRADUCTOR_CORPUS);

    expect($arreglo)->not->toBe($minimo)
        ->and($validador->erroresDeJson(Contrato::SistemaIr, $minimo, TRADUCTOR_CORPUS))->toBe([])
        ->and(array_column($errores, 'ruta'))->toBe(['/mapas'])
        ->and(array_column($errores, 'codigo'))->toBe(['esquema']);
});

it('un estado con claves numéricas sigue siendo un objeto', function () {
    $dorado = documentoDelTraductor('validos/dorado-v1/pos_sale_aceptada.json');
    $dorado->caso->estado_inicial = (object) ['0' => 1, '1' => 2];

    expect(paresDelTraductor(Contrato::Dorado, $dorado))->toBe([]);
});

it('sin directorio base no se resuelve el módulo', function () {
    expect(paresDelTraductor(Contrato::SistemaIr, documentoDelTraductor('validos/sistema-ir-v1/minimo.json'), null))->toBe([['modulo_ruta', '/modulo/ruta']]);
});

it('un módulo alcanzado por un enlace que sale del directorio base no se lee', function () {
    $raiz = sys_get_temp_dir().'/traductor-enlace-'.bin2hex(random_bytes(4));
    mkdir("{$raiz}/base", 0o755, true);
    mkdir("{$raiz}/fuera");
    copy(TRADUCTOR_CORPUS.'/modulos/pos.modulo.ir.json', "{$raiz}/fuera/pos.modulo.ir.json");
    symlink("{$raiz}/fuera/pos.modulo.ir.json", "{$raiz}/base/enlace.json");
    $ir = documentoDelTraductor('validos/sistema-ir-v1/minimo.json');
    $ir->modulo->ruta = 'enlace.json';

    expect(paresDelTraductor(Contrato::SistemaIr, $ir, "{$raiz}/base"))->toBe([['modulo_ruta', '/modulo/ruta']]);

    copy(TRADUCTOR_CORPUS.'/modulos/pos.modulo.ir.json', "{$raiz}/base/dentro.json");
    $ir->modulo->ruta = 'dentro.json';
    expect(paresDelTraductor(Contrato::SistemaIr, $ir, "{$raiz}/base"))->toBe([]);
    (new Filesystem)->remove($raiz);
});

it('ningún error repite un texto libre del documento', function () {
    $ir = documentoDelTraductor('validos/sistema-ir-v1/pos.json');
    $ir->operaciones[0]->precondiciones[0]->mensaje_original = 'CENTINELA uno';
    $ir->operaciones[0]->id = 'CENTINELA_dos';
    $autorizacion = documentoDelTraductor('validos/autorizacion-origen-v1/interna_directorio.json');
    $autorizacion->texto_aceptado = 'CENTINELA tres';
    $autorizacion->declarante->nombre = 'CENTINELA cuatro';
    $validador = ValidadorDeContratos::delScaffold(base_path());
    $errores = [
        ...$validador->erroresDeJson(Contrato::SistemaIr, (string) json_encode($ir), TRADUCTOR_CORPUS),
        ...$validador->erroresDeJson(Contrato::AutorizacionDeOrigen, (string) json_encode($autorizacion)),
    ];

    expect(array_values(array_unique(array_column($errores, 'codigo'))))->toBe(['esquema', 'autorizacion_texto']);
    foreach ($errores as $error) {
        expect($error['mensaje'].$error['ruta'])->not->toContain('CENTINELA');
    }
});

it('SistemaIr expone lo validado y ErrorDeContrato lleva todos los errores', function () {
    $validador = ValidadorDeContratos::delScaffold(base_path());
    $ir = SistemaIr::desdeArchivo(TRADUCTOR_CORPUS.'/validos/sistema-ir-v1/pos.json', $validador, TRADUCTOR_CORPUS);

    expect(array_column($ir->operaciones(), 'id'))->toBe(['sale', 'void_sale'])
        ->and(array_column($ir->consultas(), 'id'))->toBe(['balance'])
        ->and(array_keys($ir->mapas()))->toBe(['Venta.estado', 'Venta.medio_pago'])
        ->and($ir->rutaDelModulo())->toBe('modulos/pos.modulo.ir.json')
        ->and($ir->sha256DelModulo())->toBe(hash_file('sha256', TRADUCTOR_CORPUS.'/modulos/pos.modulo.ir.json'))
        ->and($ir->aArray()['sistema_ir_version'])->toBe('1');

    $capturado = null;
    try {
        SistemaIr::desdeArchivo(TRADUCTOR_CORPUS.'/invalidos/sistema-ir-v1/modulo_sha256.json', $validador, TRADUCTOR_CORPUS);
    } catch (ErrorDeContrato $e) {
        $capturado = $e;
    }
    expect($capturado)->toBeInstanceOf(ErrorDeContrato::class)
        ->and($capturado?->contrato)->toBe(Contrato::SistemaIr)
        ->and(array_column($capturado->errores ?? [], 'codigo'))->toBe(['modulo_sha256'])
        ->and($capturado?->getMessage())->toContain('/modulo/sha256')->toContain('[modulo_sha256]')
        ->and(fn () => SistemaIr::desdeArchivo(TRADUCTOR_CORPUS.'/no-existe.json', $validador))->toThrow(ErrorDeContrato::class)
        ->and(fn () => $validador->validarJson(Contrato::Dorado, '{'))->toThrow(ErrorDeContrato::class);
});

it('el mensaje de ErrorDeContrato no arrastra secuencias de terminal', function () {
    $error = new ErrorDeContrato(Contrato::Dorado, [['codigo' => 'esquema', 'ruta' => "/a\e[31m", 'mensaje' => "rojo\e[0m"]]);

    expect($error->getMessage())->not->toContain("\e")
        ->and($error->errores[0]['ruta'])->toBe("/a\e[31m");
});

it('cada contrato nombra su archivo de esquema y existe', function (string $contrato) {
    expect(Contrato::from($contrato)->archivoDeEsquema())->toBe("{$contrato}.schema.json")
        ->and(is_file(base_path("schemas/traductor/{$contrato}.schema.json")))->toBeTrue();
})->with(TRADUCTOR_CONTRATOS);

it('el enum no tiene más contratos que los cuatro del diseño', function () {
    expect(array_column(Contrato::cases(), 'value'))->toBe(TRADUCTOR_CONTRATOS);
});
```

### Verificación

```bash
bash $S/verificar.sh traductor-contratos 3 --rojo '~/bin/carga-segura tc-t3-rojo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/ValidadorDeContratosTest.php'
bash $S/verificar.sh traductor-contratos 3 '~/bin/carga-segura tc-t3-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor'
bash $S/verificar.sh traductor-contratos 3 '~/bin/carga-segura tc-t3-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G generador/Traductor'
bash $S/verificar.sh traductor-contratos 3 '~/bin/carga-segura tc-t3-pint -- ./vendor/bin/pint --test generador/Traductor tests/Generador/Traductor'
```
Esperado: rojo falla; Pest (las tres baterías del traductor) con salida 0 y sin `failed`; PHPStan `[OK] No errors`;
Pint `passed`.

Criterios: cada fila semántica de la tabla da **exactamente un** error con su código y su ruta; si una fixture da dos,
el defecto está en el validador o en la fixture, nunca se arregla cambiando `esperados.json`. `generador/Importador/`
sin cambios.
Commit: `git commit --only -m "feat(traductor): validador de contratos con semántica del sistema-ir" -- generador/Traductor/Contratos tests/Generador/Traductor/ValidadorDeContratosTest.php`.

## Tarea 4 — validador Python con paridad, y el traductor no viaja a los proyectos

### Archivos

Nuevos: `data-py/src/hefesto_data/traductor/__init__.py` (solo un docstring de una línea),
`data-py/src/hefesto_data/traductor/contracts.py`, `data-py/tests/traductor/test_traductor_contracts.py`,
`tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php`.
Modificados (una línea cada uno, más su comentario):
- `presets/polars/Preset.php:19-20` → comentario «El importador de `scaffold import` y el traductor son del scaffold,
  no del proyecto.» y `Exclusiones::deArtefactosDeCompilacion('/src/hefesto_data/importer', '/tests/importer', '/src/hefesto_data/traductor', '/tests/traductor')`.
- `.github/workflows/generador.yml:203` → `diff -r --exclude=importer --exclude=traductor "$GITHUB_WORKSPACE/data-py" data-py`
  y el comentario de `:194-196` nombra también `src/hefesto_data/traductor` y `tests/traductor`.
- `tests/Generador/ImportadorNoViajaAProyectosTest.php:48-53` → el título pasa a «…dejando fuera solo el importador y
  el traductor» y la cadena esperada de `:51` a la línea nueva de `generador.yml`. Nada más de ese archivo.

No se toca `data-py/pyproject.toml` ni `uv.lock`: `jsonschema` ya viene en el extra `importer`.

### Contrato de `contracts.py`

```python
CONTRACTS: dict[str, str]   # "sistema-ir-v1" -> "sistema-ir-v1.schema.json", y los otros tres
ValidationIssue = dict[str, str]

class ContractValidationError(PipelineError):   # code "contrato_invalido"; .errors: list[ValidationIssue]
    def __init__(self, code: str, message: str, errors: list[ValidationIssue]) -> None: ...

def schemas_dir() -> Path
    # HEFESTO_TRADUCTOR_SCHEMAS_DIR si está; si no, Path(__file__).resolve().parents[4] / "schemas" / "traductor".
    # PipelineError("esquemas_no_encontrados", ...) si falta alguno de los cuatro archivos.
def schema_errors(contract: str, document: object) -> list[ValidationIssue]
def contract_errors(contract: str, document: object, base_dir: Path | None = None) -> list[ValidationIssue]
    # contrato desconocido -> PipelineError("contrato_desconocido", ...)
    # errores de esquema; si no hay y el documento es dict, los semánticos de la Tarea 3 (S1-S7, informe, autorización)
def validate_contract(contract: str, document: object, base_dir: Path | None = None) -> None
```

Reglas:
- La fase de esquema **reutiliza** el importador sin editarlo: `from hefesto_data.importer import ir_validation` y
  usa `ir_validation._validator(str(schemas_dir()), CONTRACTS[contract])`, `ir_validation.declared_names` e
  `ir_validation._issues` (misma semántica de patrones ASCII, números finitos y rutas sin texto del documento que
  `schema_errors` de `ir_validation.py:133-139`).
- S1: `base_dir.resolve(strict=True)`, `(base / ruta).resolve(strict=True)`, `is_file()` e `is_relative_to(base)`;
  cualquier `OSError` → `modulo_ruta`. `read_bytes()` una vez; `hashlib.sha256`; `json.loads` (un
  `ValueError`/`RecursionError` → `modulo_invalido`) y `ir_validation.ir_errors(...)` distinto de `[]` → `modulo_invalido`.
- Mismos códigos y mismas rutas que el PHP. Los mensajes pueden diferir en redacción; tampoco repiten textos libres.
- `mypy` estricto y `ruff` limpios. Tras escribir: `uv run ruff format src/hefesto_data/traductor tests/traductor`
  (solo formato; las aserciones del test no se cambian).
- El test no contiene la cadena `hefesto_data.importer` (lo prohíbe `ImportadorNoViajaAProyectosTest.php:59-73`).

### Test de aceptación `data-py/tests/traductor/test_traductor_contracts.py`

```python
import json
from pathlib import Path
from typing import Any

import pytest

from hefesto_data.errors import PipelineError
from hefesto_data.traductor.contracts import (
    CONTRACTS,
    ContractValidationError,
    contract_errors,
    schemas_dir,
    validate_contract,
)

RAIZ = Path(__file__).resolve().parents[3]
CORPUS = RAIZ / "tests" / "Generador" / "fixtures" / "traductor"

# Igual que el corpus del IR: data-py viaja a los proyectos generados y tests/Generador no.
if not CORPUS.is_dir():
    if (RAIZ / "generador").is_dir():
        raise RuntimeError("falta el corpus de paridad tests/Generador/fixtures/traductor")
    pytest.skip("proyecto generado: el corpus de paridad no viaja", allow_module_level=True)

VALIDOS = sorted((CORPUS / "validos").glob("*/*.json"))
POS = CORPUS / "validos" / "sistema-ir-v1" / "pos.json"
MINIMO = CORPUS / "validos" / "sistema-ir-v1" / "minimo.json"
AUTORIZACION = CORPUS / "validos" / "autorizacion-origen-v1" / "interna_directorio.json"


def _leer(ruta: Path) -> object:
    return json.loads(ruta.read_text(encoding="utf-8"))


def _objeto(ruta: Path) -> dict[str, Any]:
    datos = _leer(ruta)
    assert isinstance(datos, dict)
    return datos


def _esperados() -> dict[str, dict[str, str | None]]:
    return _objeto(CORPUS / "esperados.json")


def _pares(errores: list[dict[str, str]]) -> list[tuple[str, str]]:
    return [(e["codigo"], e["ruta"]) for e in errores]


@pytest.mark.parametrize("ruta", VALIDOS, ids=lambda p: f"{p.parent.name}/{p.name}")
def test_acepta_cada_valido_del_corpus(ruta: Path) -> None:
    assert contract_errors(ruta.parent.name, _leer(ruta), CORPUS) == []


@pytest.mark.parametrize("archivo,esperado", sorted(_esperados().items()))
def test_rechaza_cada_invalido_con_el_mismo_codigo_y_ruta_que_el_php(
    archivo: str, esperado: dict[str, str | None]
) -> None:
    contrato = archivo.split("/")[0]
    errores = contract_errors(contrato, _leer(CORPUS / "invalidos" / archivo), CORPUS)
    assert errores != []
    for error in errores:
        assert set(error) == {"codigo", "ruta", "mensaje"}
        assert error["ruta"] == "" or error["ruta"].startswith("/")
    if esperado["codigo"] == "esquema":
        assert {e["codigo"] for e in errores} == {"esquema"}
    else:
        assert _pares(errores) == [(esperado["codigo"], esperado["ruta"])]


def test_el_corpus_cubre_los_cuatro_contratos() -> None:
    assert {p.parent.name for p in VALIDOS} == set(CONTRACTS)
    invalidos = {f"{p.parent.name}/{p.name}" for p in (CORPUS / "invalidos").glob("*/*.json")}
    assert set(_esperados()) == invalidos
    assert {archivo.split("/")[0] for archivo in invalidos} == set(CONTRACTS)


@pytest.mark.parametrize("contrato", sorted(CONTRACTS))
@pytest.mark.parametrize("documento", [None, "texto", [1, 2]])
def test_rechaza_lo_que_no_es_objeto(contrato: str, documento: object) -> None:
    assert {e["codigo"] for e in contract_errors(contrato, documento, CORPUS)} == {"esquema"}


def test_los_errores_de_esquema_cortan_antes_de_los_semanticos() -> None:
    ir = _objeto(POS)
    ir["modulo"]["sha256"] = "0" * 64
    ir["sistema_ir_version"] = "2"
    assert {e["codigo"] for e in contract_errors("sistema-ir-v1", ir, CORPUS)} == {"esquema"}


def test_sin_directorio_base_no_se_resuelve_el_modulo() -> None:
    assert _pares(contract_errors("sistema-ir-v1", _leer(MINIMO))) == [
        ("modulo_ruta", "/modulo/ruta")
    ]


def test_un_enlace_que_sale_del_directorio_base_no_se_lee(tmp_path: Path) -> None:
    base = tmp_path / "base"
    fuera = tmp_path / "fuera"
    base.mkdir()
    fuera.mkdir()
    modulo = (CORPUS / "modulos" / "pos.modulo.ir.json").read_bytes()
    (fuera / "pos.modulo.ir.json").write_bytes(modulo)
    (base / "enlace.json").symlink_to(fuera / "pos.modulo.ir.json")
    ir = _objeto(MINIMO)
    ir["modulo"]["ruta"] = "enlace.json"
    assert _pares(contract_errors("sistema-ir-v1", ir, base)) == [("modulo_ruta", "/modulo/ruta")]

    (base / "dentro.json").write_bytes(modulo)
    ir["modulo"]["ruta"] = "dentro.json"
    assert contract_errors("sistema-ir-v1", ir, base) == []


def test_un_estado_con_claves_numericas_es_un_objeto() -> None:
    dorado = _objeto(CORPUS / "validos" / "dorado-v1" / "pos_sale_aceptada.json")
    dorado["caso"]["estado_inicial"] = {"0": 1, "1": 2}
    assert contract_errors("dorado-v1", dorado) == []


def test_ningun_error_repite_un_texto_libre_del_documento() -> None:
    ir = _objeto(POS)
    ir["operaciones"][0]["precondiciones"][0]["mensaje_original"] = "CENTINELA uno"
    ir["operaciones"][0]["id"] = "CENTINELA_dos"
    autorizacion = _objeto(AUTORIZACION)
    autorizacion["texto_aceptado"] = "CENTINELA tres"
    autorizacion["declarante"]["nombre"] = "CENTINELA cuatro"
    errores = contract_errors("sistema-ir-v1", ir, CORPUS) + contract_errors(
        "autorizacion-origen-v1", autorizacion
    )
    assert {e["codigo"] for e in errores} == {"esquema", "autorizacion_texto"}
    assert all("CENTINELA" not in e["mensaje"] + e["ruta"] for e in errores)


def test_validate_contract_lanza_con_la_lista_de_errores() -> None:
    invalido = _leer(CORPUS / "invalidos" / "sistema-ir-v1" / "modulo_sha256.json")
    with pytest.raises(ContractValidationError) as capturado:
        validate_contract("sistema-ir-v1", invalido, CORPUS)
    assert capturado.value.code == "contrato_invalido"
    assert _pares(capturado.value.errors) == [("modulo_sha256", "/modulo/sha256")]
    validate_contract("sistema-ir-v1", _leer(POS), CORPUS)


def test_un_contrato_desconocido_es_un_error_con_codigo() -> None:
    with pytest.raises(PipelineError) as capturado:
        contract_errors("otro-v9", {})
    assert capturado.value.code == "contrato_desconocido"


def test_la_variable_de_entorno_cambia_la_ubicacion_de_los_esquemas(
    monkeypatch: pytest.MonkeyPatch, tmp_path: Path
) -> None:
    monkeypatch.setenv("HEFESTO_TRADUCTOR_SCHEMAS_DIR", str(tmp_path))
    with pytest.raises(PipelineError) as capturado:
        schemas_dir()
    assert capturado.value.code == "esquemas_no_encontrados"
    monkeypatch.setenv("HEFESTO_TRADUCTOR_SCHEMAS_DIR", str(RAIZ / "schemas" / "traductor"))
    assert schemas_dir() == RAIZ / "schemas" / "traductor"
```

### Test de aceptación `tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Manifiesto\Entidad;
use Generador\Operaciones\Proyecto;
use Generador\Registro\Registro;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Finder\Finder;

it('el preset polars no copia el traductor ni sus tests al data-py del proyecto', function () {
    $raiz = sys_get_temp_dir().'/traductor-no-viaja-'.bin2hex(random_bytes(4));
    $semilla = [
        'data-py/pyproject.toml' => "[project]\n",
        'data-py/src/hefesto_data/__init__.py' => "\n",
        'data-py/src/hefesto_data/importer/__init__.py' => "\n",
        'data-py/src/hefesto_data/traductor/__init__.py' => "\n",
        'data-py/src/hefesto_data/traductor/contracts.py' => "\n",
        'data-py/tests/test_cli.py' => "\n",
        'data-py/tests/traductor/test_traductor_contracts.py' => "\n",
        '.github/workflows/data-py.yml' => "name: Data PY\n",
    ];
    foreach ($semilla as $relativa => $contenido) {
        $ruta = "{$raiz}/origen/{$relativa}";
        if (! is_dir(dirname($ruta))) {
            mkdir(dirname($ruta), 0o755, true);
        }
        file_put_contents($ruta, $contenido);
    }
    mkdir("{$raiz}/destino");
    $proyecto = new Proyecto(origen: "{$raiz}/origen", destino: "{$raiz}/destino", nombre: 'Datos', slug: 'datos', entidad: Entidad::Hefesto, puertoApp: 8401, puertoDb: 8402);
    $operaciones = Registro::desdeDirectorio(base_path('presets'))->preset('polars')->operaciones($proyecto);
    foreach ($operaciones as $operacion) {
        $operacion->aplicar($proyecto);
    }
    foreach ($operaciones as $operacion) {
        $operacion->verificar($proyecto);
    }
    $copiados = [];
    foreach ((new Finder)->files()->in("{$raiz}/destino")->ignoreDotFiles(false) as $archivo) {
        $copiados[] = $archivo->getRelativePathname();
    }
    sort($copiados);

    expect($copiados)->toBe(['.github/workflows/data-py.yml', 'data-py/pyproject.toml', 'data-py/src/hefesto_data/__init__.py', 'data-py/tests/test_cli.py']);
    (new Filesystem)->remove($raiz);
});

it('el CI del generador compara data-py dejando fuera el importador y el traductor', function () {
    $workflow = (string) file_get_contents(base_path('.github/workflows/generador.yml'));

    expect($workflow)->toContain('diff -r --exclude=importer --exclude=traductor "$GITHUB_WORKSPACE/data-py" data-py')
        ->and(substr_count($workflow, '"$GITHUB_WORKSPACE/data-py" data-py'))->toBe(1);
});

it('ningún test del traductor vive fuera de data-py/tests/traductor', function () {
    $fuera = [];
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('data-py/tests'), FilesystemIterator::SKIP_DOTS));
    foreach ($iterador as $archivo) {
        $ruta = str_replace(base_path('data-py/tests').'/', '', $archivo->getPathname());
        if (str_starts_with($ruta, 'traductor/') || ! str_ends_with($ruta, '.py')) {
            continue;
        }
        if (str_contains((string) file_get_contents($archivo->getPathname()), 'hefesto_data.traductor')) {
            $fuera[] = $ruta;
        }
    }

    expect($fuera)->toBe([])
        ->and(is_file(base_path('data-py/tests/traductor/test_traductor_contracts.py')))->toBeTrue();
});
```

### Verificación

```bash
bash $S/verificar.sh traductor-contratos 4 --rojo '~/bin/carga-segura tc-t4-rojo -- bash -c "cd data-py && uv run --locked --extra importer pytest tests/traductor"'
bash $S/verificar.sh traductor-contratos 4 --rojo '~/bin/carga-segura tc-t4-rojo-php -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php'
bash $S/verificar.sh traductor-contratos 4 '~/bin/carga-segura tc-t4-pytest -- bash -c "cd data-py && uv run --locked --extra importer pytest tests/traductor tests/importer/test_importer_ir_validation.py"'
bash $S/verificar.sh traductor-contratos 4 '~/bin/carga-segura tc-t4-lint -- bash -c "cd data-py && uv run --locked --all-extras ruff check . && uv run --locked --all-extras ruff format --check . && uv run --locked --all-extras mypy && uv run --locked --all-extras bandit -q -r src"'
bash $S/verificar.sh traductor-contratos 4 '~/bin/carga-segura tc-t4-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor tests/Generador/ImportadorNoViajaAProyectosTest.php'
```
Esperado: los dos rojos fallan antes de implementar; pytest con salida 0 y sin `failed`; ruff, mypy y bandit sin
hallazgos; Pest con salida 0.

Criterios: cada inválido del corpus da en Python el mismo código que en PHP y, si es semántico, la misma ruta y un solo
error; `data-py/pyproject.toml`, `uv.lock` y `data-py/src/hefesto_data/importer/` sin cambios (`git diff --stat`).
Commit: `git commit --only -m "feat(traductor): validador Python con paridad y exclusión del traductor en proyectos generados" -- data-py/src/hefesto_data/traductor data-py/tests/traductor presets/polars/Preset.php .github/workflows/generador.yml tests/Generador/ImportadorNoViajaAProyectosTest.php tests/Generador/Traductor/TraductorNoViajaAProyectosTest.php`.

## Tarea 5 — espejo TypeSpec y candado de deriva

### Archivos nuevos

`schemas/traductor/sistema-ir.tsp`, `dorado.tsp`, `informe-traduccion.tsp`, `autorizacion-origen.tsp`;
`tests/Generador/Traductor/ContratosTraductorTspTest.php`.

Reglas de los `.tsp` (patrón de `schemas/ir/modulo-ir.tsp`):
- Primera línea: `// Espejo del JSON Schema; la fuente de verdad es <nombre>-v1.schema.json. ContratosTraductorTspTest compara nombres y valores.`
  y una segunda que diga que patrones, rangos y variantes cerradas viven en el JSON Schema y en los validadores.
- `namespace Hefesto.Traductor.SistemaIr;` (y `.Dorado`, `.InformeDeTraduccion`, `.AutorizacionDeOrigen`).
- Un `model` por cada `$defs` con `properties` y uno para la raíz, con **los nombres que fija el test**; mismas
  propiedades, las no requeridas con `?`; un `enum` por cada enumerado que fija el test. Comentario `/** … */` por tipo.
- El lector del candado corta el cuerpo de un `model` en la primera `}`: **ningún cuerpo lleva llaves anidadas**.
  Mapas: `Record<ValorDeMapa[]>`, `Record<Procedencia>`; estados de forma libre: `Record<unknown>`; `valor: unknown`.
  Las uniones van en `alias` fuera de los modelos (`alias Procedencia = ProcedenciaExtraido | ProcedenciaObservado | ProcedenciaInferido;`,
  `alias Caso = CasoDeOperacion | CasoDeConsulta;`, `alias Origen = …`). Constantes como literal: `tipo: "extraido";`,
  `sintetico: true;`. Miembros de enum que son palabras reservadas, entre comillas invertidas (`` `string` ``,
  `` `boolean` ``, `` `enum` ``), como en `modulo-ir.tsp:22-38`.
- No se compilan (igual que `modulo-ir.tsp`: nada del repo lo compila); el candado es el test.

### Test de aceptación `tests/Generador/Traductor/ContratosTraductorTspTest.php`

```php
<?php

declare(strict_types=1);

/**
 * Candado de deriva entre los JSON Schema del traductor (fuente de verdad) y sus espejos TypeSpec.
 * Mismo criterio que ContratoIrTspTest: NOMBRES de propiedades y VALORES de enums, en los dos sentidos.
 * Por espejo: esquema, modelo raíz, `$defs` → `model`, y `enum` → ruta del enumerado dentro del esquema.
 */
const TRADUCTOR_TSP = [
    'sistema-ir' => [
        'esquema' => 'sistema-ir-v1',
        'raiz' => 'SistemaIr',
        'modelos' => [
            'modulo' => 'ModuloReferido',
            'campo_entrada' => 'CampoDeEntrada',
            'limites' => 'Limites',
            'precondicion' => 'Precondicion',
            'efecto' => 'Efecto',
            'error' => 'ErrorDeOperacion',
            'transicion' => 'Transicion',
            'operacion' => 'Operacion',
            'consulta' => 'Consulta',
            'valor_de_mapa' => 'ValorDeMapa',
            'pantalla' => 'Pantalla',
            'flujo' => 'Flujo',
            'procedencia_extraido' => 'ProcedenciaExtraido',
            'procedencia_observado' => 'ProcedenciaObservado',
            'procedencia_inferido' => 'ProcedenciaInferido',
        ],
        'enums' => [
            'TipoDeDato' => ['$defs', 'tipo_dato'],
            'TipoDeEfecto' => ['$defs', 'efecto', 'properties', 'tipo'],
            'Actor' => ['$defs', 'operacion', 'properties', 'actor'],
        ],
    ],
    'dorado' => [
        'esquema' => 'dorado-v1',
        'raiz' => 'Dorado',
        'modelos' => [
            'caso_operacion' => 'CasoDeOperacion',
            'resultado_aceptado' => 'ResultadoAceptado',
            'resultado_rechazado' => 'ResultadoRechazado',
            'caso_consulta' => 'CasoDeConsulta',
            'valor_de_consulta' => 'ValorDeConsulta',
            'error_de_consulta' => 'ErrorDeConsulta',
        ],
        'enums' => ['Fuente' => ['properties', 'fuente']],
    ],
    'informe-traduccion' => [
        'esquema' => 'informe-traduccion-v1',
        'raiz' => 'InformeDeTraduccion',
        'modelos' => [
            'planos' => 'Planos',
            'plano' => 'Plano',
            'pendiente' => 'Pendiente',
            'procedencia' => 'ConteoDeProcedencia',
            'ia' => 'UsoDeIa',
        ],
        'enums' => [],
    ],
    'autorizacion-origen' => [
        'esquema' => 'autorizacion-origen-v1',
        'raiz' => 'AutorizacionDeOrigen',
        'modelos' => [
            'declarante' => 'Declarante',
            'origen_repositorio' => 'OrigenRepositorio',
            'origen_directorio' => 'OrigenDirectorio',
            'origen_dominio' => 'OrigenDominio',
            'licencia' => 'Licencia',
        ],
        'enums' => [
            'Calidad' => ['$defs', 'declarante', 'properties', 'calidad'],
            'EstadoDeLicencia' => ['$defs', 'licencia', 'properties', 'estado'],
        ],
    ],
];

/**
 * @return array{models: array<string, list<string>>, enums: array<string, list<string>>}
 */
function leerTspDelTraductor(string $tsp): array
{
    $sinComentarios = (string) preg_replace(['#/\*.*?\*/#s', '#//[^\n]*#'], '', $tsp);
    $resultado = ['models' => [], 'enums' => []];

    preg_match_all('/\bmodel\s+(\w+)\s*\{(.*?)\}/s', $sinComentarios, $modelos, PREG_SET_ORDER);
    foreach ($modelos as [, $nombre, $cuerpo]) {
        preg_match_all('/^\s*`?([$\w-]+)`?\??\s*:/m', $cuerpo, $propiedades);
        $resultado['models'][$nombre] = $propiedades[1];
    }

    preg_match_all('/\benum\s+(\w+)\s*\{(.*?)\}/s', $sinComentarios, $enums, PREG_SET_ORDER);
    foreach ($enums as [, $nombre, $cuerpo]) {
        preg_match_all('/^\s*`?([$\w-]+)`?\s*(?::\s*"([^"]*)")?\s*,?\s*$/m', $cuerpo, $miembros, PREG_SET_ORDER);
        $resultado['enums'][$nombre] = array_map(fn (array $m) => ($m[2] ?? '') !== '' ? $m[2] : $m[1], $miembros);
    }

    return $resultado;
}

/**
 * @param  list<string>  $esquema
 * @param  list<string>  $typespec
 * @return list<string>
 */
function compararNombresTspDelTraductor(string $donde, array $esquema, array $typespec): array
{
    $diferencias = [];
    foreach (array_diff($esquema, $typespec) as $falta) {
        $diferencias[] = "{$donde}: «{$falta}» está en el JSON Schema y falta en el TypeSpec";
    }
    foreach (array_diff($typespec, $esquema) as $sobra) {
        $diferencias[] = "{$donde}: «{$sobra}» está en el TypeSpec y falta en el JSON Schema";
    }

    return $diferencias;
}

/**
 * @param  array<string, mixed>  $esquema
 * @param  array{raiz: string, modelos: array<string, string>, enums: array<string, list<string>>}  $mapa
 * @return list<string>
 */
function diferenciasTspDelTraductor(string $tsp, array $esquema, array $mapa): array
{
    $leido = leerTspDelTraductor($tsp);
    $diferencias = compararNombresTspDelTraductor($mapa['raiz'], array_keys($esquema['properties']), $leido['models'][$mapa['raiz']] ?? []);

    foreach ($mapa['modelos'] as $def => $modelo) {
        $diferencias = [...$diferencias, ...compararNombresTspDelTraductor("{$def} ↔ {$modelo}", array_keys($esquema['$defs'][$def]['properties']), $leido['models'][$modelo] ?? [])];
    }
    foreach ($mapa['enums'] as $enum => $puntero) {
        $nodo = $esquema;
        foreach ($puntero as $paso) {
            $nodo = $nodo[$paso];
        }
        $diferencias = [...$diferencias, ...compararNombresTspDelTraductor("enum {$enum}", array_map('strval', $nodo['enum']), $leido['enums'][$enum] ?? [])];
    }

    return $diferencias;
}

function esquemaParaTspDelTraductor(string $nombre): array
{
    return json_decode((string) file_get_contents(base_path("schemas/traductor/{$nombre}.schema.json")), true, flags: JSON_THROW_ON_ERROR);
}

function tspDelTraductor(string $espejo): string
{
    return (string) file_get_contents(base_path("schemas/traductor/{$espejo}.tsp"));
}

it('cada espejo TypeSpec declara los mismos nombres y valores que su JSON Schema', function (string $espejo) {
    $mapa = TRADUCTOR_TSP[$espejo];
    $diferencias = diferenciasTspDelTraductor(tspDelTraductor($espejo), esquemaParaTspDelTraductor($mapa['esquema']), $mapa);

    expect($diferencias)->toBe([], implode("\n", $diferencias));
})->with(array_keys(TRADUCTOR_TSP));

it('el mapa del candado cubre todo $defs con propiedades y todo enumerado del esquema', function (string $espejo) {
    $mapa = TRADUCTOR_TSP[$espejo];
    $esquema = esquemaParaTspDelTraductor($mapa['esquema']);
    $conPropiedades = array_keys(array_filter($esquema['$defs'], fn (array $def): bool => isset($def['properties'])));
    $enumerados = [];
    $pendientes = [[[], $esquema]];
    while ($pendientes !== []) {
        [$ruta, $nodo] = array_pop($pendientes);
        if (isset($nodo['enum'])) {
            $enumerados[] = implode('/', $ruta);
        }
        foreach ($nodo as $clave => $hijo) {
            if (is_array($hijo) && $clave !== 'enum' && $clave !== 'required') {
                $pendientes[] = [[...$ruta, (string) $clave], $hijo];
            }
        }
    }

    expect(array_keys($mapa['modelos']))->toEqualCanonicalizing($conPropiedades)
        ->and(array_map(fn (array $puntero): string => implode('/', $puntero), array_values($mapa['enums'])))->toEqualCanonicalizing($enumerados);
})->with(array_keys(TRADUCTOR_TSP));

it('el candado detecta una propiedad quitada del TypeSpec', function () {
    $mutado = (string) preg_replace('/^\s*hash\s*:[^\n]*\n/m', '', tspDelTraductor('sistema-ir'), 1, $reemplazos);

    expect($reemplazos)->toBe(1)
        ->and(diferenciasTspDelTraductor($mutado, esquemaParaTspDelTraductor('sistema-ir-v1'), TRADUCTOR_TSP['sistema-ir']))
        ->toBe(['procedencia_inferido ↔ ProcedenciaInferido: «hash» está en el JSON Schema y falta en el TypeSpec']);
});

it('el candado detecta un valor de enum agregado solo al TypeSpec', function () {
    $mutado = (string) preg_replace('/(enum\s+Fuente\s*\{)/', "$1\n  inventado,", tspDelTraductor('dorado'), 1, $reemplazos);

    expect($reemplazos)->toBe(1)
        ->and(diferenciasTspDelTraductor($mutado, esquemaParaTspDelTraductor('dorado-v1'), TRADUCTOR_TSP['dorado']))
        ->toBe(['enum Fuente: «inventado» está en el TypeSpec y falta en el JSON Schema']);
});
```

### Verificación

```bash
bash $S/verificar.sh traductor-contratos 5 --rojo '~/bin/carga-segura tc-t5-rojo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/ContratosTraductorTspTest.php'
bash $S/verificar.sh traductor-contratos 5 '~/bin/carga-segura tc-t5-pest -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Traductor/ContratosTraductorTspTest.php tests/Generador/Importador/ContratoIrTspTest.php'
bash $S/verificar.sh traductor-contratos 5 '~/bin/carga-segura tc-t5-pint -- ./vendor/bin/pint --test tests/Generador/Traductor'
```
Esperado: rojo falla (no hay `.tsp`); Pest con salida 0 y sin `failed`; Pint `passed`.

Criterios: si el test «el mapa del candado cubre…» falla, se corrige el `.tsp` o se reporta la diferencia; **no** se
edita el esquema de la Tarea 1 ni el mapa del test para hacerlo pasar. `schemas/ir/modulo-ir.tsp` sin cambios.
Commit: `git commit --only -m "feat(traductor): espejo TypeSpec de los contratos con candado de deriva" -- schemas/traductor/sistema-ir.tsp schemas/traductor/dorado.tsp schemas/traductor/informe-traduccion.tsp schemas/traductor/autorizacion-origen.tsp tests/Generador/Traductor/ContratosTraductorTspTest.php`.

## Tarea 6 — cierre

Una a la vez, todas con salida 0. Si alguna obliga a corregir, se corrige, se repite desde la primera y se hace un
commit `fix(traductor): …` con `git commit --only -- <rutas>`.

```bash
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-pest -- php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-pint -- ./vendor/bin/pint --test'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-ruff -- bash -c "cd data-py && uv run --locked --all-extras ruff check . && uv run --locked --all-extras ruff format --check ."'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-mypy -- bash -c "cd data-py && uv run --locked --all-extras mypy && uv run --locked --all-extras bandit -q -r src"'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-pytest -- bash -c "cd data-py && uv run --locked --all-extras pytest"'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-rtf -- red-team-fuzzer .'
bash $S/verificar.sh traductor-contratos final '~/bin/carga-segura tc-fin-upd -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh traductor-contratos final 'test -z "$(git diff --name-only 257faca7..HEAD -- schemas/ir generador/Importador data-py/src/hefesto_data/importer data-py/pyproject.toml data-py/uv.lock tests/Generador/fixtures/ir)" && echo intacto'
bash $S/verificar.sh traductor-contratos final 'git log --format=%B 257faca7..HEAD | grep -ciE "co-authored|claude|generated with" | grep -qx 0 && echo sin-atribucion'
```
Esperado: Pest sin `failed`; PHPStan `[OK] No errors`; Pint `passed`; ruff, mypy y bandit sin hallazgos; pytest sin
`failed`; los dos escáneres con salida 0 (salida 1 = hallazgo alto: se corrige, no se silencia ni se agrega a una
lista de permitidos); `intacto`; `sin-atribucion`.

Si un test de `--testsuite=Generador` ajeno a este carril está rojo, no se toca: se reporta su nombre y su salida
(sin `git stash` ni `git reset`; el worktree puede tener trabajo de otra sesión).
Antes de pedir revisión: `git status --short` no muestra nada sin commitear (`vendor/`, `data-py/.venv/` y
`.superpowers/` están ignorados).

## Fuera de alcance

- Toda lógica de traducción: ingesta, lectores, oráculo, generación, comando `scaffold traducir`, emisores, caché,
  plantillas, puertos de boleta y cobro. Solo contratos.
- `schemas/ir/*`, `generador/Importador/**` y `data-py/src/hefesto_data/importer/**`: se usan, no se editan. Extraer
  el motor de esquema a una clase compartida con `ValidadorIr` queda para cuando #141 esté en develop.
- Extra `traductor` en `data-py/pyproject.toml` y `uv.lock` (tree-sitter): lo crea el carril de extractores; este
  carril solo necesita `jsonschema`, que ya trae el extra `importer`.
- Compilar los `.tsp` con el compilador de TypeSpec: el patrón del repo es espejo más candado, sin compilación.
- Disparadores de `data-py.yml` (`paths`) para `schemas/traductor/**` y el corpus: el mismo hueco existe hoy para
  `schemas/ir/**`; se corrige junto, en otro carril.
- Chequeos semánticos no pedidos: que los `campos` de un efecto existan en la entidad, que la entrada de un dorado
  cumpla la `entrada` de su operación, que los dorados citados en `procedencia` existan en disco, política de
  licencias (GPL ⇒ bloqueado) y verificación de dominio. Van con ingesta y oráculo.
- Texto legal real de la autorización (lo confirma César, spec §11.1.4): el corpus solo lleva texto de ejemplo.
- Push, PR, CI, merge, cambios en `docs/` y en el spec.

PLAN_LISTO
