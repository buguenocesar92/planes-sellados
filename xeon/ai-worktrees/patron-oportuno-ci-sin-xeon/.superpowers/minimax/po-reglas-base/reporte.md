# Reporte de construcción — po-reglas-base

Repo `patron-oportuno` · carril `po-reglas-base` · plan `.superpowers/minimax/po-reglas-base/plan.md`

## Qué quedó hecho

Las tres reglas del plan, como funciones puras sobre el diccionario que produce el extractor:

- **Unidad no confiable**: un solo veredicto `unidad / evidencia_insuficiente / error_sintaxis`
  y ninguna otra regla para esa unidad (tampoco sus despachos).
- **Extract Method**: dispara por tamaño o hash repetido; exige X1 (fragmento separable) y
  X2 (rangos disjuntos, profundidad ≥ 3, despacho con ≥ 3 brazos de comportamiento o hash
  repetido). Sale `conviene`, `no_conviene` o `evidencia_insuficiente`, nunca por tamaño.
- **Objeto parámetro**: dispara con ≥ 5 parámetros; excluye opcionales, variádicos, promovidos y
  `*Request`; distingue inyección de constructor, uso conjunto y grupo repetido.
- **Despacho**: brazos efectivos sin `LANZA`; `mapa` si son todos datos, `solo_llamadas`, y en
  sombra `Factory Method` y `Strategy` cuando el discriminante se despacha en ≥ 2 sitios del
  archivo.

Archivos: `src/patron_oportuno/reglas.py` y `tests/test_reglas.py` (los 28 casos del plan, tal
cual), más `tests/test_reglas_extra.py` con 9 casos de regresión **fuera del plan** (ver abajo).

No se creó `src/patron_oportuno/__init__.py`, ni extractor, CLI, `pyproject.toml` ni medición:
fuera de alcance de este carril.

## Estado de las tareas

| Tarea | Rojo | Verde | Commit |
|---|---|---|---|
| 1 — unidad no confiable, saneado, Extract Method | `ModuleNotFoundError` (exit 2) | 12 passed | `de3c9b2` |
| 2 — objeto parámetro | 6 failed, 13 passed | 19 passed | `e7ae267` |
| 3 — despacho | 7 failed, 21 passed | 28 passed | `e31d35f` |
| Correcciones | — | 28 passed | `2a1fb24`, `5c4421f` |
| Ajuste de fidelidad al plan | — | 28 + 9 passed | `26b990c` |
| Ronda de corrección (revisión 7) | — | 28 + 9 passed | corrección de evidencia |
| Ronda de corrección (revisión 8) | — | 37 passed | corrección de invocaciones del detector |

**Las tareas 2 y 3 las construyó otra sesión en paralelo, en este mismo worktree y sobre esta
misma rama** (commits `e7ae267`, `e31d35f`, `2a1fb24`, `5c4421f`), mientras yo ejecutaba la
tarea 1. Sus commits están en la historia y su código es la base de lo que quedó.

Las tareas 2 y 3 se verificaron reproduciendo sus estados históricos desde git, porque la
implementación ya estaba presente en este worktree cuando se ejecutaron originalmente. Los
rojos reproducibles quedaron registrados con `verificar.sh --rojo`:

- tarea 2: implementación de `de3c9b2` + tests de `e7ae267` → 6 failed, 13 passed;
  implementación de `e7ae267` → 19 passed.
- tarea 3: implementación de `e7ae267` + tests de `e31d35f` → 7 failed, 21 passed;
  implementación de `e31d35f` → 28 passed.

La tarea 1 también conserva su rojo reproducible (`ModuleNotFoundError`) y su verde de 12 casos.

## Ajustes que hice sobre lo que había

1. **Mensaje en frase en español.** El plan dice «frase en español de a lo sumo 200 caracteres»;
   lo que había era `"{símbolo}: {motivo} (línea {n})"`, con el motivo como código. Ahora los 19
   motivos tienen su frase en una tabla única, con el símbolo saneado y números, y nada de texto
   del código. Un caso de regresión fija la correspondencia 1:1 motivo → frase.
2. **Firma de causa de Extract Method con los hashes de X1** en todos los veredictos de la regla
   (antes, en las ramas `declarativo` y sin-X1, llevaba los hashes de *todos* los fragmentos).
3. **Métricas tolerantes.** `n_sent`, `bytes` y las demás medidas que llegan como texto ya no
   rompen la evaluación: el hook no puede caerse por un dato raro del extractor (spec §4,
   principio 6).
4. **`MOTIVOS` como `frozenset`**: el vocabulario es cerrado y no se puede mutar por accidente.
5. **Estructura**: el constructor del veredicto agrupa sus campos opcionales y las reglas se
   parten en funciones cortas. Los dos olores que el propio detector de este repo señalaba
   (lista larga de parámetros y métodos de más de 50 líneas) desaparecieron; la verificación con
   `ast` confirma que ninguna función del módulo pasa de 5 parámetros ni de 50 líneas.

## Verificación final (registrada con `verificar.sh`, códigos reales)

| Comando | Resultado | exit |
|---|---|---|
| `PYTHONPATH=src python3 -m pytest -q tests/test_reglas.py` | 28 passed | 0 |
| `PYTHONPATH=src python3 -m pytest -q tests/` | 37 passed | 0 |
| `uvx ruff check src/patron_oportuno/reglas.py tests/test_reglas.py tests/test_reglas_extra.py` | All checks passed | 0 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO | 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 0 BAJO; 0 archivos del diff analizados | 0 |

La revisión 8 dejó dos verificaciones en rojo porque se pasaron varias rutas al detector (que
acepta una sola) y porque el directorio temporal no era un repositorio Git. Se corrigieron las
invocaciones: el alcance temporal de los tres archivos se ejecutó con `--todo`, con código 0,
0 hallazgos ALTO/MEDIO y un único hallazgo BAJO informativo de clase masiva sobre `reglas.py`.
La orden final exigida por el plan (`universal-pattern-detector --with-semgrep .`) también queda
registrada con código 0; su modo por defecto analiza solo el diff y por eso informa 0 archivos.

La revisión mecánica quedó corregida: las tareas 1–3 tienen sus verdes exigidos y sus rojos
reproducibles, `ruff` incluye los 9 tests extra, y los analizadores tienen códigos de salida
reales. El detector de patrones encuentra un único hallazgo **BAJO** de clase masiva en el
alcance temporal completo; se conserva como señal informativa. No se introduce un patrón de
diseño para resolverlo: el arquitecto decidió mantener las tres reglas como funciones puras
fijas.

## Lo que quedó fuera de los 28 casos del plan

`tests/test_reglas_extra.py` (9 casos) fija lo que el plan fija en el texto y no tenía prueba:
la frase en español del mensaje, los hashes de X1 en la firma, el conteo de sitios en todo el
archivo, que `evaluar` no modifica la entrada, la tolerancia a métricas textuales, que un hash
vacío no cuenta como fragmento repetido y que `MOTIVOS` es inmutable. Está en un archivo aparte
a propósito: el comando de verificación del plan sigue dando **28 passed**.

## Decisiones que el arquitecto puede revisar

1. **`sitios` cuenta el archivo entero**, incluidos los despachos de unidades no confiables: es
   la lectura literal del plan («despachos de todo el archivo»). El riesgo es que una unidad con
   error de sintaxis infle el conteo y empuje un `Factory Method` o `Strategy` en sombra. Si se
   prefiere excluirlas, es una línea y el caso de regresión que lo fija.
2. **`simbolo` y `firma_causa` conservan el identificador crudo**; el plan manda sanear solo el
   símbolo que se *interpola* en el mensaje. Los nombres de parámetro que van en `firma_causa`
   también van crudos. Consecuencia para el carril de CLI/MCP: **al renderizar hacia un modelo
   hay que sanear también esos campos** (spec §11). `simbolo` crudo es lo que permite casar
   con el corpus, donde los símbolos son cortos y planos.
3. **`confiable` ausente se trata como no confiable** (conservador: no se emite veredicto sobre
   datos desconocidos).

## Lo que no hice

- No hice push ni merge: el plan no los pide y la revisión es la que decide.
- No toqué `corpus/`, `docs/` ni `borradores/`.
- No calibré umbrales: son hipótesis del plan y se calibran con el corpus en la fase de medición.
