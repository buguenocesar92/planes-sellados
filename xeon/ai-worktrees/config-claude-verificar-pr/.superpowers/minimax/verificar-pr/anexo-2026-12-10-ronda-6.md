# Anexo — qué se hizo con la ronda 6 (2026-12-10)

La ronda 6 (codex) devolvió CAMBIOS con dos ítems. Los dos están aplicados, con TDD y commit
`97a0e80`.

## Ítem 1: `tests/verificar-pr.bats` vuelve a ser el bloque exacto del plan

El plan dice que ese archivo es «nuevo, contenido exacto de abajo, no se modifica». El archivo había
crecido (el gh falso escribía `watch output\n`, el nombre del primer test había cambiado y sus
aserciones comparaban stdout exacto en vez de buscar la marca). Ahora es **byte a byte** el bloque
del plan (`plan.md` líneas 54-162, sin la valla de cierre), comprobado con un diff.

Lo que la ronda 2 pidió (que el éxito imprima exactamente `VERIFICAR_PR_OK…`, sin la salida del
`--watch` de gh) sigue cubierto, pero en el archivo nuevo
`skills/minimax-con-arquitecto-claude/tests/verificar-pr-limites.bats`: el archivo del plan no
puede crecer sin romper el contenido exacto que la revisión exige.

## Ítem 2: `VERIFICAR_PR_INTERVALO` vacío es 64, no una omisión

El plan: «`I` = `VERIFICAR_PR_INTERVALO` (por omisión 300; si no es entero positivo, salida 64)».
Con `${VERIFICAR_PR_INTERVALO:-300}` una variable presente pero vacía tomaba el 300 y el script
seguía a la red. Ahora es `${VERIFICAR_PR_INTERVALO-300}`: el valor por defecto se aplica solo
cuando la variable **no** está, y la vacía cae en la validación → 64 sin llamar a `gh`.

TDD: primero el test (rojo: el intervalo vacío salía 0 en vez de 64), después el cambio del script
(verde: 14/14 y `shellcheck -S warning` limpio).

## Nota

`tests/verificar-pr-limites.bats` es un archivo que el plan no nombra. La razón: los dos archivos
que el plan sí nombra (`verificar-pr.bats`, con contenido exacto, y `verificar-pr-vista.bats`, con el
bloque que la ronda 3 fijó) no admiten el caso del intervalo vacío sin romper su contenido exacto, y
el ítem 2 pedía un test. Va en un archivo aparte, con los dos casos que el plan no trae.
