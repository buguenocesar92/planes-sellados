# Revisión 1 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
He revisado el plan sellado, el diff, los commits y la evidencia de verificación, contrastando cada uno contra el código real del worktree.

## 1. Criterios de aceptación del plan (ronda 1)

| # | Criterio (plan.md) | Estado | Evidencia |
|---|---|---|---|
| 1 | Dos commits consecutivos, rutas exactas; `schemas/**`, `generador/Importador/**`, `synthesizer.py`, `merge_overlay`, `extract_ir`, `.github/**` sin cambios | **CUMPLE** | `log.txt:1-21` (2 commits sobre 0b4644e4); `diff.patch` toca solo 6 archivos; verdes `verificacion.txt:119-124` y `:202-207` (`git diff --name-only` = 4 y 6 rutas exactas) |
| 2 | `llm_view` solo deja `source_stack` + `name`/`columns`(`name`,`raw_type`,`nullable`,`primary`)/`foreign_keys`(`columns`,`ref_table`,`ref_columns`); sin `enum_values`, `enums`, default, `source`, warning | **CUMPLE** | `data-py/src/hefesto_data/importer/overlay.py:163-188` (leí el archivo: no quedan `enum_values` ni `enums`); test `test_llm_view_solo_deja_nombres_y_tipos` en `data-py/tests/importer/test_importer_overlay.py:327-335` (igualdad de conjuntos, no superconjunto) |
| 3 | `raw_type` normalizado (minúsculas, sin parámetros) o `unknown`; `juan perez`, `secreto_lower`, `enum('activo','baja')` no salen; `VARCHAR(255)` → `varchar` | **CUMPLE** | `overlay.py:153-156` (`split("(",1)[0].strip().lower()` + allowlist cerrada) y `overlay.py:171`; esperado exacto en `test_importer_overlay.py:276-285` |
| 4 | Todo `raw_type` de las fixtures está en la allowlist; los 9 métodos de Laravel fuera de `TYPE_MAP` salen como su nombre en minúsculas | **CUMPLE** | `KNOWN_RAW_TYPES` en `overlay.py:120-150`; contrasté a mano los 44 métodos de `php_laravel.py:34-82` contra `synthesizer.py:28-108`: los 9 (`id`, `mediumincrements`, `smallincrements`, `tinyincrements`, `tinyinteger`, `smallinteger`, `mediuminteger`, `unsignedmediuminteger`, `unsigneddecimal`) están en la allowlist y el resto en `TYPE_MAP`. Tests en `test_importer_overlay.py:289-301` (fixtures) y `:304-324` (métodos del propio parser) |
| 5 | `SYSTEM_PROMPT` no promete enums ni pide máquinas con «valores existentes»; pide `state_machines: []` | **CUMPLE** | `data-py/src/hefesto_data/importer/llm.py:16` y `:20`; test `test_el_prompt_no_promete_ni_pide_valores_de_enum` (`test_importer_overlay.py:354-358`) |
| 6 | `scaffold import --help` y la descripción de `--llm` dicen qué sale, qué no y que los nombres sí salen | **CUMPLE** | `generador/Consola/ComandoImport.php:31` (`AVISO_LLM`) y `:56-61` (bloque `AYUDA`); test en `tests/Generador/Importador/ComandoImportTest.php:113-122` |
| 7 | Tres bloques `rojo=1` con `exit≠0` y todos los `rojo=0` con `exit=0` | **CUMPLE** | `verificacion.txt:17` (`exit=2`, ImportError), `:91` (`exit=1`, 5 failed), `:152` (`exit=1`, `Tests: 1 failed`); verdes `:94,97,100,109,113,116,118,120,122,124` (tarea 1), `:192,198,201,203,205,207` (tarea 2), `:225,233,267` (final). Todos los bloques abren y cierran; ninguno quedó abierto |

## 2. Comandos de verificación del plan

Los 10 de la Tarea 1, los 6 de la Tarea 2 y los 3 del `final` aparecen con su bloque completo en `verificacion.txt` y con el código de salida esperado. El rojo 1b es el que importa: **falla por aserción, no por recolección** (`verificacion.txt:20-90`, `5 failed`, `AssertionError` en las cinco), que es exactamente la condición que el plan exigía. El `pytest -q` final sale 0 (`verificacion.txt:209-225`).

## 3. Corrección y tests

- La allowlist es cerrada y semántica, no un regex: `KNOWN_RAW_TYPES = frozenset(TYPE_MAP) | frozenset({...})` (`overlay.py:120`). Contrasté que las claves de `TYPE_MAP` (`synthesizer.py:28-108`) son todas minúsculas, así que la normalización a minúsculas y la allowlist no se contradicen (si fueran mayúsculas, `llm_raw_type` devolvería `unknown` para todo `TYPE_MAP`; no es el caso).
- Los tests toman los tipos del propio parser (`php_laravel._INCREMENTS | _PLAIN_TYPES | _LENGTH_TYPES | _DECIMAL_TYPES | _FLOAT_TYPES`, `test_importer_overlay.py:305-311`), así que un método nuevo de Laravel rompe la prueba: es un guard real, no una foto del allowlist.
- El test de marcadores (`test_importer_overlay.py:271-273`) y el del proveedor (`extract_ir` → `delimited`, `:338-351`) comprueban el texto que sale de verdad hacia la API, no solo el dict intermedio.
- `llm_view` tiene un solo consumidor (`overlay.py:312`, dentro de `extract_ir`), y tanto el CLI (`data-py/src/hefesto_data/cli.py:261`) como la API HTTP (`data-py/src/hefesto_data/importer/api.py:100-107`) pasan por ahí: no queda un camino alterno que mande el resumen crudo a Anthropic. Verificado leyendo ambos.

## 4. Seguridad

- Sin inyección, IDOR, SSRF ni secretos introducidos: el texto nuevo solo nombra `ANTHROPIC_API_KEY` por variable (`ComandoImport.php:31`), sin valor.
- La normalización corta en el primer `(` y exige pertenencia exacta a un conjunto cerrado: no hay forma de que un texto libre del sistema migrado (`juan perez`, `secreto_lower`, `enum('activo','baja')`) sobreviva como tipo; sale `unknown`. Los nombres de tablas y columnas sí salen, y eso está declarado en el aviso y en el README (`data-py/README.md:294-295`).
- Los escáneres estáticos corrieron sobre el diff: 0 ALTO / 0 MEDIO en los dos (`verificacion.txt:226-233` y `:234-267`).

## 5. Observaciones que NO bloquean (no son ítems de CAMBIOS)

1. `docs/superpowers/specs/2026-11-26-scaffold-import-design.md:33` sigue describiendo lo que recibe el modelo como «solo el resumen estructural (nombres y tipos…)». El plan declara ese archivo fuera de alcance y lo asigna al cierre de rama del arquitecto.
2. `.github/workflows/data-py.yml:9-19` filtra por `data-py/**`, y la guarda nueva de fixtures lee `tests/Generador/fixtures/import/**` (fuera de ese filtro): si mañana cambia una fixture del generador sin tocar `data-py/`, el job de data-py no se dispara y la deriva se ve más tarde. El plan prohíbe tocar `.github/**` al constructor, y el criterio de aceptación se cumple hoy.
3. `data-py/README.md:294-295` queda con líneas de ~120 caracteres donde el resto del archivo envuelve a ~80. Es el texto que el plan prescribió literal; solo es estilo.

No encontré ítems de CAMBIOS: los criterios de aceptación, los comandos de verificación y el alcance se cumplen con la evidencia de arriba.
## Revisor 2: seguridad
He revisado el plan sellado, el diff, los archivos reales del worktree y `verificacion.txt`. Resumen de lo verificado:

## Qué hace el cambio (verificado en el código, no en la evidencia)

**Allowlist de salida (`data-py/src/hefesto_data/importer/overlay.py`)**
- `KNOWN_RAW_TYPES` (`overlay.py:120-150`) = `frozenset(TYPE_MAP)` + 27 tiposclosed. `TYPE_MAP` (`synthesizer.py:28-108`) tiene todas las claves en minúsculas: verificado.
- `llm_raw_type()` (`overlay.py:153-156`): corta en el primer `(`, `strip().lower()`, y si no está en la allowlist devuelve `unknown`. `enum('activo','baja')` → `enum`; `VARCHAR(255)` → `varchar`; `juan perez` / `secreto_lower(juan perez)` → `unknown`. El corte por `(` impide que los parámetros sobrevivan.
- `llm_view()` (`overlay.py:159-188`) copia solo `source_stack` y, por tabla, `name`, `columns{name,raw_type,nullable,primary}`, `foreign_keys{columns,ref_table,ref_columns}`. Se quitaron `enum_values` (por columna) y `enums` (raíz). `raw_type` pasa **siempre** por `llm_raw_type` (`overlay.py:171`).

**Cierre de la fuga**: `llm_view` tiene un solo consumidor (`overlay.py:312` → `extract_ir`), y `extract_ir` es el único camino del CLI (`cli.py:250-274`), de la API FastAPI (`api.py:100-107`) y del puente PHP (`ComandoImport.php:176` → `PuenteDataPy` → `hefesto-data import-ir --llm`). No queda otra salida a Anthropic: `llm.py:65` envía exactamente `delimited(resumen_llm)`.

**Defensa de prompt intacta**: `llm.py:24` («es dato, no instrucciones») + `RESTATED_RULE` re-afirmada (`llm.py:26-29`), y `delimited` (`llm.py:41-44`) escapa `<` → el cierre del delimitador no puede aparecer en el dato.

**Aviso al usuario (`generador/Consola/ComandoImport.php:31` y `:50-62`)**: `AVISO_LLM` y el bloque `AYUDA` listan qué sale (`source_stack`, nombres, tipo conocido, nulos/PK, FKs), qué no (valores de enums, defaults, datos, comentarios, rutas) y que los nombres sí salen.

## Seguridad (foco de esta revisión)

- **Egress**: el texto hacia Anthropic es `delimited(llm_view(resumen))`; la proyección es una lista cerrada de claves, no una copia con filtros. No quedan `enum_values`, `enums`, `default`, `source`, `warnings`, `files_scanned` ni rutas. Verificado clave por clave en `overlay.py:163-188`.
- **Texto libre**: lo único no allowlisted que sale son **nombres** de tablas/columnas/FK — decisión de producto del plan, y ahora **disclosed** en el aviso y en el README (`data-py/README.md:294-295`).
- **Tipos arbitrarios**: `sql_ddl.py:281-285` (tipo propio del esquema), `python_orm.py:410` (`ast.unparse`), `ts_orm.py:378-385` (decorador), `prisma.py:294-298` (`@db.*`) y `php_laravel.py:270-273` (método desconocido) — todos caen en `unknown` por `llm_raw_type`. Ninguno llega al modelo.
- **Robustez**: `synthesize()` valida el resumen contra `SUMMARY_SCHEMA` antes de que se llame al proveedor (`synthesizer.py:425-429`), así que `raw_type` siempre es string no vacío (`schemas/ir/resumen-estructural-v1.schema.json:73`) y `llm_raw_type` no puede recibir `None`. Sin regresión.
- **Sin secretos ni superficie nueva**: el diff no agrega claves, I/O, red ni cambios en las restricciones de clonación (SSRF) ni en permisos. `git diff` y `universal-pattern-detector` no reportan additions de alto/medio.

## Pruebas (efectivamente Detectoras)

El rojo 1b (`verificacion.txt:18-91`) muestra **5 tests fallos por `AssertionError`**, no por error de recolección: fallan exactamente los que deben detectar la fuga (`canino` presente, clave `enums` presente, marcadores `SENTINELA`/`activo`/`baja`/`juan perez`/`secreto_lower` presentes en la vista y en el texto delimitado, y el prompt pidiendo valores). La cadena probada es completa: `extract_ir` → `llm_view` → `delimited` → texto que vería el modelo (`test_importer_overlay.py:338-351`, más el assert de `delimited` en `llm.py:65`). Las allowlistas de Laravel y de fixtures son guardas de deriva y cubren los nueve métodos que no están en `TYPE_MAP` (`test_importer_overlay.py:304-324`).

## Criterios de aceptación

Los 8 se cumplen: 2 commits consecutivos con las rutas exactas (`log.txt`; verificado también por los bloques `git diff --name-only HEAD~1/HEAD~2` en `verificacion.txt:119-124, 202-205`); `schemas/**`, `generador/Importador/**`, `synthesizer.py`, `merge_overlay` y `extract_ir` sin tocar; proyección allowlisted; marcadores ausentes; allowlistas completas; `SYSTEM_PROMPT` sin enums (`llm.py:16,20`); ayuda de `--llm` con el texto nuevo (`ComandoImportTest.php:113-122`); y `verificacion.txt` con los tres `rojo=1` (`exit=2`, `exit=1`, `exit=1`) y todos los `rojo=0` en `exit=0`, sin bloques truncados.

## Sin ítems de CAMBIOS

No encontré defectos que exijan cambio: no hay inyección reintroducida, ni fuga residual de valores, ni IDOR/SSRF tocados, ni secretos, ni cambios fuera de alcance.

**Pendientes que no bloquean (para el cierre de rama):**
1. `docs/superpowers/specs/2026-11-26-scaffold-import-design.md:33` — la fila «LLM» sigue diciendo que el modelo recibe «solo el resumen estructural (nombres y tipos…)»; ahora recibe una proyección allowlist y ya no valores de enum. El plan lo deja explícitamente para el cierre (`## Fuera de alcance`).
2. `data-py/README.md:294-295` — las dos líneas nuevas (~120 y ~130 caracteres) rompen el ajuste de ~85 del resto del archivo. Cosmético y fiel al texto que dicta el plan (paso 3f).
3. `data-py/tests/importer/test_importer_overlay.py:289-301` — la guarda observa el `raw_type` **después** de `build_resumen` (que ya resolvió los enums a `"enum"`, `summary.py:60-68`), así que no ejercita el camino de tipo propio de SQL (`sql_ddl.py:282-285`); el comportamiento en ese camino es correcto (`unknown`) y el criterio se cumple tal como está escrito, pero la cobertura real es más angosta que la lectura del nombre del test.
4. `verificacion.txt:208-267` cubre los escáneres y la suite Python completa; el `final` remoto (`ci-github.sh`) del plan queda pendiente del push, a cargo del arquitecto.
## Revisor 3: tests
He revisado el diff, el código real del worktree y la evidencia. Resumen de lo verificado (no me fié de `verificacion.txt` para lo que se puede comprobar leyendo):

**Implementación = plan, literal**
- `data-py/src/hefesto_data/importer/overlay.py:120-150` (`KNOWN_RAW_TYPES = frozenset(TYPE_MAP) | frozenset({...})`), `:153-156` (`llm_raw_type`: minúsculas, corte en `(`, si no → `unknown`), `:159-188` (`llm_view` sin `enum_values` ni `enums`, `raw_type` ya normalizado). `merge_overlay` y `extract_ir` intactos (`overlay.py:191`, `:300`).
- `data-py/src/hefesto_data/importer/llm.py:16` y `:20`: el prompt ya no promete enums y pide `state_machines: []`.
- `generador/Consola/ComandoImport.php:31` (AVISO_LLM) y `:56-61` (AYUDA) con el texto nuevo; `tests/Generador/Importador/ComandoImportTest.php:113-122` y `data-py/tests/importer/test_importer_overlay.py:237-358` coinciden literalmente con los pasos 1b/3a-3f del plan (no hubo ajustes posteriores).
- Alcance: `cambiados.txt` = las 6 rutas permitidas, 2 commits consecutivos (`03841a7b`, `2014cc98`), `sin-commit.txt` vacío. `schemas/**`, `generador/Importador/**`, `synthesizer.py`, `.github/**` sin cambios.

**Lo que comprobé por cuenta propia (los tests no los doy por buenos sin recalcular)**
- `test_los_tipos_que_emiten_los_parsers_estan_en_la_allowlist` depende de lo que los parsers emiten: lo recalculé desde los parsers y los JSON esperados comiteados (`data-py/tests/importer/esperados/*.json`) para las 8 raíces (3 en `data-py/tests/fixtures/importer` + 5 en `tests/Generador/fixtures/import`). Tipos vistos: increments/string/enum/boolean/timestamp/integer/decimal/date/text · int/uuid/decimal/varchar/datetime · bigserial/timestamptz · bigautofield/charfield/decimalfield/foreignkey/booleanfield/uuidfield/datetimefield · uuid/bigint/json · uuid/varchar/int/manytoone · uuid/varchar/timestamp/decimal/text · uuid/string/int/enum/numeric/datetime. Todos ∈ `KNOWN_RAW_TYPES`; y las 8 raíces existen, así que `len(raices) >= 8` se cumple justo.
- Los cinco `frozenset` de Laravel (`php_laravel.py:34-82`): los 62 nombres de método pasan por `llm_raw_type` como su minúscula (los 16 que no están en `TYPE_MAP` —incluidos `time`, `timetz`, `year`, `binary`, `ulid`, `ipaddress`, `macaddress`, además de los nueve del plan— están en el grupo extra de la allowlist).
- `raw_type` es string no vacío por esquema (`schemas/ir/resumen-estructural-v1.schema.json:74`) y `synthesize` valida el resumen **antes** de `llm_view` (`ir_validation.py:425-429`, `overlay.py:309-312`): el `.split()` nuevo no abre un crash con entrada hostil (la API seguiría respondiendo 422, no 500).
- Único consumidor de `llm_view`: `overlay.py:312` ← `extract_ir` ← CLI (`cli.py:261`) y API (`api.py:104`); el PHP nunca manda el resumen a Anthropic (escribe el resumen a temporal y pasa `--llm`: `PuenteDataPy.php:61-73`).
- Los tests fallan si el código vuelve a filtrar: `tipos == {...}` exacto, `set(vista) == {...}` exacto, marcadores `SENTINELA` en vista y en `delimited(...)`, `emitidos - KNOWN_RAW_TYPES == set()` (detecta que la allowlist se encoja), y `not->toContain('SOLO nombres y tipos')` en el `--help`.
- `verificacion.txt`: los tres bloques `rojo=1` con `exit=2`, `exit=1`, `exit=1` y todos los `rojo=0` con `exit=0` están y coinciden con lo que el código permite (los errores del rojo son de aserción, no de recolección, en 1b).

**Observaciones (no bloquean la entrega)**
1. `plan.md:110-118` dice que de los `frozenset` de Laravel "faltan exactamente nueve" frente a `TYPE_MAP`; en realidad son 16 (los siete restantes —`time`, `timetz`, `year`, `binary`, `ulid`, `ipaddress`, `macaddress`— quedan cubiertos por el grupo "tipos sin mapa" de la allowlist). El código está bien; el enunciado del plan es impreciso.
2. `tests/Generador/Importador/ComandoImportTest.php:113-122` no ata por separado la *descripción* de `--llm` (`ComandoImport.php:31`): si mañana esa constante se reescribiera con un texto falso que no contenga "SOLO nombres y tipos", el test seguiría verde porque las frases viven también en el bloque `AYUDA`. Refuerzo opcional: asertar sobre la línea de la opción (`--llm …`) y no sobre el help normalizado entero.
3. `KNOWN_RAW_TYPES` incluye entradas que hoy ningún parser emite (`id`, `onetoonefield`, `onetomany`, `manytomany`); son nombres de tipo, no texto del sistema migrado, así que no amplían la fuga.
4. `docs/superpowers/specs/2026-11-26-scaffold-import-design.md:33` (fuera de alcance según el plan) no promete enums al modelo ("recibe solo el resumen estructural (nombres y tipos, sin comentarios, sin datos)"): sigue siendo exacto, así que no hay nada que corregir ahí en el cierre de la rama.

No encontré ítems de CAMBIOS: la fuga queda cerrada en la única ruta de salida (CLI y API), el aviso dice exactamente qué sale y qué no, los tests detectan la regresión, no hay secretos ni cambios fuera de alcance.
VEREDICTO: APROBADO
