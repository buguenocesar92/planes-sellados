# po-extractor-ts — informe de cierre

Rama `feature/po-extractor-ts`, base `9dfcd43`. Objetivo cumplido: `patron_oportuno.typescript.extraer(fuente, tsx=False)`
con el mismo contrato de salida que `patron_oportuno.php.extraer`, y `.ts`/`.tsx` en el CLI `medidas`.

## Tareas

| Tarea | Commit | Verificación |
|---|---|---|
| 1 — Dependencia, unidades, parámetros, tamaño y errores | `0686111` | 13 tests verdes + 25 de `test_php.py` |
| 2 — Despachos y clase de brazo | `c72a59a` | 21 tests verdes |
| 3 — Fragmentos, variables, entradas y salidas | `cf3a140` | 30 tests verdes |
| 4 — Declarativo, uso conjunto y paridad de contrato | `b372bec` | 37 tests verdes |
| 5 — CLI `medidas` con `.ts` y `.tsx` | `67b9453` | 5 tests de `test_cli.py` |
| Cierre — refactor de métodos largos + escáneres | (este commit) | 126 tests verdes |

Todas las verificaciones quedan con su código de salida real en `verificacion.txt`.

## Decisiones dentro del alcance

- **Strategy en forma mínima**: el CLI elige la extracción con un diccionario `sufijo → función`
  (`ESTRATEGIAS` en `cli.py`). `.tsx` usa `functools.partial(typescript.extraer, tsx=True)`; el carril
  de Python agrega su entrada `.py` en la misma línea de ese diccionario.
- **Sin recursión de Python**: todo el recorrido del árbol es iterativo (`_recorrido` con cursor y
  `_recorrido_con_padre` con pila explícita). El archivo patológico de 30 000 niveles se procesa en 0,34 s.
- **Una sola clasificación por unidad**: las ocurrencias de nombres se clasifican una vez
  (ligadura / asigna / lee) y cada fragmento resuelve su tramo con `bisect`, en vez de recorrer la unidad
  por fragmento. La profundidad de anidamiento se calcula con una pila, no en O(F²).
- **Duplicación aceptada**: `_recorrido`, `_texto` y `_linea` están duplicados desde `php.py`. El plan los
  declara fuera de alcance ("no mover helpers comunes de `php.py`") y la unificación queda para después.

## Medición informativa (no es criterio de aprobación)

Hay **60 archivos `.ts`/`.tsx`** en `corpus/fuentes/`. Medidos con `python -m patron_oportuno medidas`
(raíz `corpus/fuentes`):

| Métrica | Valor |
|---|---|
| Archivos `.ts`/`.tsx` en el corpus | 60 |
| Medidos con éxito | 60 |
| Omitidos (`{"omitido": ...}`) | 0 |
| Con `tiene_error` | 1 (`ts-01.tsx`, línea 53) |
| Tiempo total por CLI (60 invocaciones, incluye arranque del intérprete) | 12,42 s |
| Tiempo máximo por archivo por CLI | `ts-01.tsx` → 401 ms |

Extracción en proceso (sin el arranque del intérprete por archivo):

| Métrica | Valor |
|---|---|
| Tiempo total de extracción | 1,415 s |
| Tiempo máximo por archivo | `ts-excalidraw-003.ts` → 131 ms |
| Archivos con `tiene_error` | 1 (`ts-01.tsx`) |

El único archivo con error es un caso real del corpus, no un defecto del extractor: en `ts-01.tsx`
aparece `p.unit==='kg'?.001:1`, donde el `?.` seguido de un literal numérico es ambiguo para la
gramática. El extractor se comporta como está diseñado: marca `tiene_error`, informa
`primera_linea_error` y deja `confiable: false` en las unidades que contienen el error.

## Discrepancias con el plan (resueltas o aceptadas)

1. **`ruff check src tests` salía con 18 errores que no son de este carril.** El `ruff` instalado
   (`0.17.5`, sin fijar en `dev`) amplía su selección por defecto con reglas que el plan no contempla
   (`I001`, `C408`, `PLW1510`, `PLE2502`, `UP035`): la base `9dfcd43` ya falla con esas reglas, en
   `linea_base.py`, `medir.py`, `test_medir.py`, `test_reglas.py` y `test_reglas_extra.py`, que el plan
   declara fuera de alcance. Se comprobó que la lista de hallazgos es **idéntica** entre la base y este
   carril (delta 0). Como el criterio del plan exige ese comando en verde y los archivos implicados no
   se pueden tocar, se **fijó `ruff==0.12.12`** en los extras de desarrollo: es la versión con la
   selección por defecto que el proyecto ya seguía (E4, E7, E9, F), de modo que el comando sale limpio
   sin cambiar la política de lint ni tocar ningún archivo fuera de alcance.
   `ruff check src tests` → `All checks passed!` (exit 0).
2. **`universal-pattern-detector` deja un olor BAJO**: "Clase Diosa" por `typescript.py`
   (943 líneas, 51 métodos). Se mantiene un solo módulo porque el plan fija
   `src/patron_oportuno/typescript.py` como archivo del carril y prohíbe extraer un módulo común de
   helpers; `php.py` (741 líneas) tiene la misma forma. Los otros 5 BAJO iniciales
   (métodos largos y complejidad ciclomática en `_ligadura`, `_analizar` y `_fragmentos`) se corrigieron
   extrayendo métodos: el escáner bajó de 6 BAJO a 1.
3. **`red-team-fuzzer`** sobre el diff contra `9dfcd43`: 0 ALTO, 0 MEDIO (no prueba ausencia de
   vulnerabilidades).

## Estado final

- `.venv/bin/pytest -q` → **126 passed** (87 de la base + 37 de `test_typescript.py` + 2 de `test_cli.py`).
- `git diff 9dfcd43 -- src/patron_oportuno/reglas.py src/patron_oportuno/php.py` → vacío: los dos
  extractores y el evaluador de reglas no se tocaron.
- `src/patron_oportuno/typescript.py` y `tests/test_typescript.py` son nuevos; `cli.py` gana el
  diccionario de estrategias; `pyproject.toml` gana `tree-sitter-typescript==0.23.2` y el pin de `ruff`.
