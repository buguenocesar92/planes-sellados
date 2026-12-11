# Extractor de TypeScript — cierre del plan `po-extractor-ts`

Fecha: 2026-11-17. Entidad: Hefesto (personal). Repo: `~/Dev/personal/patron-oportuno`, rama
`feature/po-extractor-ts`. Plan sellado: `.superpowers/minimax/po-extractor-ts/plan.md` (5 tareas).
Evidencia completa: `.superpowers/minimax/po-extractor-ts/verificacion.txt`.

## Qué quedó

Un extractor de medidas para TypeScript y TSX con el **mismo contrato de salida** que el extractor de
PHP, para que `reglas.evaluar` funcione sin cambios. El patrón que el plan eligió es **Strategy** en su
forma mínima: un diccionario de funciones por extensión, y no una clase base.

| Capa | Qué es |
|---|---|
| `src/patron_oportuno/typescript.py` (nuevo) | `extraer(fuente: bytes, tsx: bool = False) -> dict`: unidades, parámetros, despachos (`switch` y cadenas `if`), fragmentos con entradas/salidas, bloque de datos y uso conjunto de parámetros |
| Gramáticas | `tree-sitter-typescript==0.23.2`: `language_typescript()` y `language_tsx()`, cargadas una vez a nivel de módulo |
| `src/patron_oportuno/cli.py` | `medidas` elige la extracción por sufijo: `.ts` → TypeScript, `.tsx` → TSX; cualquier otro sufijo sigue yendo a PHP, con el mismo formato de salida y los mismos códigos de salida |
| `tests/test_typescript.py` (nuevo) | 37 pruebas: unidades y símbolos, parámetros (desestructurados, variádicos, promovidos), errores de sintaxis, TSX, paridad de contrato con PHP y dos casos patológicos de rendimiento |

Sin tocar `php.py` ni `reglas.py`: `git diff 9dfcd43 -- src/patron_oportuno/reglas.py
src/patron_oportuno/php.py` sale vacío.

## Verificación

- Suite completa: **126 pasan** (87 de la base + 37 de `test_typescript.py` + 2 de `test_cli.py`), salida 0.
- `ruff check src tests`: `All checks passed!`, salida 0. Se fijó `ruff==0.12.12` en los extras de
  desarrollo: desde 0.17 ruff amplía su selección por defecto y el repo —cuyo código es anterior a ese
  cambio— falla con 18 hallazgos en archivos que este plan declara fuera de alcance. Con el pin, la
  política de lint es la misma de siempre y ningún archivo ajeno se tocó.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff: 0 altos, 0 medios,
  salida 0. Queda un aviso BAJO por el tamaño del módulo (un solo archivo, como fija el plan).
- Rendimiento: los dos casos patológicos del plan (30 000 niveles de anidamiento y 2 000 `if` hermanos)
  se procesan en 0,34 s y 0,25 s, con el límite de 2 s. Sin recursión de Python sobre el árbol.
- Medición informativa sobre los **60 archivos `.ts`/`.tsx`** del corpus: 1,42 s de extracción en total,
  máximo 131 ms por archivo, ninguno omitido y uno con `tiene_error` (un `?.` seguido de un literal
  numérico en `ts-01.tsx`, un caso real del corpus y no un defecto del extractor).

## Dictamen del arquitecto

- Ronda 1 — compuertas mecánicas: CAMBIOS, por el `ruff` instalado con la selección por defecto nueva.
  Resuelto con el pin de la versión.
- Ronda 2 — Gemini: **APROBADO** (salida 0), sin ítems de CAMBIOS. Validó el pin de `ruff` como la
  corrección correcta: alinea el linter con la configuración original del repo sin tocar los archivos
  prohibidos.

## Qué queda pendiente de una decisión humana

- Sin push, sin merge y sin despliegue: el objetivo de este plan no los incluía.
- El aviso BAJO del tamaño de `typescript.py` queda para un refactor posterior, cuando el carril de
  Python aparezca y convenga unificar los helpers duplicados (`_recorrido`, `_texto`, `_linea`).
- El carril de Python es paralelo: cuando llegue, agrega su entrada `.py` al diccionario `ESTRATEGIAS`
  de `cli.py` (una línea).
