# Revisiones previas del carril (4-dic, superadas el 11-dic)

Son el historial de la corrida anterior, antes de que el merge de develop moviera la rama
y el árbol del worktree dejara de coincidir con el plan. El 11-dic el árbol volvió a 0b9c91af, así
que el ítem de la revisión 2 quedó cubierto (ver anexo-11dic-arbol-y-sellado.md).

## Revisión 1 (4-dic)

# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): R=Hefesto-spa/hefesto-scaffold; test "$(gh pr view 214 -R $R --json headRefName -q .headRefName)" = ci/data-py-typespec-real && gh pr checks 214 -R $R --watch --interval 300 && test "$(gh pr view 214 -R $R --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 214 -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Tests, tipos y seguridad del motor de datos"; do test "$(gh pr checks 214 -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done
VEREDICTO: CAMBIOS

## Revisión 2 (4-dic)

1. `composer.json:22`, `composer.lock:7` — El árbol real no coincide con el plan: `HEAD` es `52361780`, no `0b9c91af`, y añade una actualización de Laravel y dependencias fuera de alcance. `verificacion.txt:1-4` es inconsistente: el predicado falló inicialmente y el supuesto `pass` contradice el árbol actual. Corrección exacta: dejar `HEAD` en `0b9c91af` y que el diff desde `c4830398` contenga únicamente `.github/workflows/data-py.yml` y `data-py/tests/test_requerimientos_tsp.py`; retirar los cambios de Composer.

VEREDICTO: CAMBIOS
1. `composer.json:22`, `composer.lock:7` — El árbol real no coincide con el plan: `HEAD` es `52361780`, no `0b9c91af`, y añade una actualización de Laravel y dependencias fuera de alcance. `verificacion.txt:1-4` es inconsistente: el predicado falló inicialmente y el supuesto `pass` contradice el árbol actual. Corrección exacta: dejar `HEAD` en `0b9c91af` y que el diff desde `c4830398` contenga únicamente `.github/workflows/data-py.yml` y `data-py/tests/test_requerimientos_tsp.py`; retirar los cambios de Composer.

VEREDICTO: CAMBIOS
