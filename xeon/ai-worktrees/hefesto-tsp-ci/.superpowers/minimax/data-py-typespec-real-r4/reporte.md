# Reporte del carril `data-py-typespec-real-r4`

Carril **solo de evidencia**: el código no cambia. `HEAD` sigue en `0b9c91af` y los tres
commits del carril (`413480bc`, `43246688`, `0b9c91af`) quedan como estaban. **No hay commit
nuevo**: el plan lo pide así («este r4 solo produce evidencia, sin commits») y el árbol quedó
limpio, verificado por el paso final 4 (`test -z "$(git status --short --untracked-files=all)"` → 0).

## Qué se corrió

| Bloque | Comando | Resultado |
| --- | --- | --- |
| Tarea 1 | los tres `test` del árbol (HEAD, blob del test, `git diff --name-only`) | `exit=0` |
| final 1 | `universal-pattern-detector --with-semgrep data-py/tests/test_requerimientos_tsp.py` | `exit=0` · «1 archivos analizados» · 0 ALTO, 0 MEDIO, 0 BAJO |
| final 2 | `red-team-fuzzer --base c4830398d8a9238a0f9fe715433cd333b75c7e09 .` | `exit=0` · «diff contra c4830398d8a9 · 2 archivos analizados» · 0 ALTO, 0 MEDIO |
| final 3 | `actionlint .github/workflows/data-py.yml && bash tools/security/check-workflow-policy.sh` | `exit=0` |
| final 4 | `test -z "$(git status --short --untracked-files=all)"` | `exit=0` |
| final 5 (extra) | `red-team-fuzzer .` | `exit=0` · 0 ALTO, 0 MEDIO |
| final 6 (extra) | `universal-pattern-detector --with-semgrep .` | `exit=0` · «0 archivos analizados» · 0 hallazgos |

Los dos últimos son el barrido de cierre que pide el flujo; el segundo sale con **0 archivos
analizados** y eso es lo correcto, no un verde vacío: en modo repositorio el detector excluye
`tests/` (`EXCLUIR_RUTAS`, `universal-pattern-detector:935-938`) y no soporta `.yml`
(`EXTENSIONES_SOPORTADAS`, línea 1586), así que ninguno de los dos archivos del carril entra en
el barrido. El archivo de Python se analiza en modo **archivo explícito**, donde las exclusiones
no aplican (`seleccionar()`, línea 1115-1118), y ahí sí da «1 archivos analizados» y 0 hallazgos:
de ahí que el paso final 1 lo apunte a la ruta y no al repositorio.

Todos los comandos se extrajeron del `plan.md` con `sed` (no a mano), para que el texto del `cmd=`
sea byte a byte el del plan.

## El rojo de la primera corrida: colación del locale

La primera corrida de la Tarea 1 salió con `exit=1`. No era el árbol: los tres `test` del plan
pasan, y lo que fallaba era **el orden** de la lista que `sort` produce.

El plan espera `.github/workflows/data-py.yml,data-py/tests/test_requerimientos_tsp.py`, que es el
orden por bytes. El host tiene `LANG=es_ES.UTF-8`, y en esa colación `sort` ignora la puntuación:
compara «github/…» contra «data-py/…» y pone `data-py` primero. El `LC_ALL=C` no servía porque,
escrito como `LC_ALL=C git diff … | sort | paste`, el prefijo Environment solo alcanza al `git`: el
`sort` seguía con la colación del host.

La corrección no toca el patrón: se exportó `LC_ALL=C` en el entorno con el que se invoca
`verificar.sh`, de modo que la cadena del comando es **exactamente** la del plan (el `cmd=` del
bloque es idéntico al de la corrida roja) y ahora produce la cadena esperada:

```
$ LC_ALL=C git diff --name-only c4830398 HEAD | sort | paste -sd,
.github/workflows/data-py.yml,data-py/tests/test_requerimientos_tsp.py
```

El bloque rojo queda en `verificacion.txt` como historial (es de solo anexar) y el **último**
bloque del par `(tarea=1, cmd=…)` sale con `exit=0`, que es lo que exige la compuerta de entrega.
No se editó ninguna marca ni se borró salida.

## Comprobaciones de la compuerta

`comprobar-entrega.sh` se corrió a mano con las dos bases posibles y sale con `exit=0` en ambas:

- base `0b9c91af` (el `base.txt` del slug): el diff contra la base está vacío.
- base `c4830398` (la base del carril completo): cambian `.github/workflows/data-py.yml` y
  `data-py/tests/test_requerimientos_tsp.py`, y los dos escáneres salen con `exit=0`.

El espejo `verificacion.espejo` (fuera del repo) es idéntico byte a byte al `verificacion.txt` del
repo. No hay ningún otro archivo `verificacion*` al lado.

## Lo que no se corrió

La sección «Solo arquitecto» del plan (push de la rama, final estricto del PR #214 y el run
`pull_request` de Data PY en el HEAD) es explícitamente del arquitecto: el constructor no usa
`gh`, `push` ni red. Queda pendiente para quien cierre el carril.
