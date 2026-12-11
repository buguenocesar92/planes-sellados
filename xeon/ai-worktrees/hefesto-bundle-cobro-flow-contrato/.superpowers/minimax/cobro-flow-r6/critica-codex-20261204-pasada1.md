# Crítica Codex (codex exec -s read-only), 4-dic — veredicto literal

No ejecuté tests ni accedí a red. Objeciones:

1. **La mutación falla por la razón equivocada.** El comando de `plan.md:60-62` copia `makefile.bats`, pero no `tests/lib/comun.bash`, que el test carga en `tests/estaticos/makefile.bats:5`. Bats fallaría por un helper ausente y luego `test $r -ne 0` lo consideraría éxito.  
   Corrección: copiar también `tests/lib/comun.bash` y exigir que la salida contenga específicamente `falta env LANG/LC_ALL=C en el paso de bats`.

2. **La mutación elimina precisamente el caso que pretende probar.** `yaml.safe_load`/`safe_dump` en `plan.md:62` descarta el comentario inicial de `.github/workflows/ci.yml:52`; por tanto, el predicado antiguo de `makefile.bats:69` ya no se ejercita contra un `run` que comienza con comentario.  
   Corrección: mutar una copia textual preservando comentarios y líneas vacías, quitando solo `LC_ALL: C`.

3. **La base de integración está desactualizada y la compuerta no comprueba la dependencia declarada.** El plan llama a `d5e5ced` “origin/develop” en `plan.md:5`, pero la referencia local `origin/develop` es `060a4dd`; además, el propio plan exige integrar `060a4dd` en `plan.md:91`. La verificación final solo exige que `d5e5ced` sea ancestro (`plan.md:78`).  
   Corrección: actualizar la base declarada y exigir `git merge-base --is-ancestor 060a4dd HEAD` después de la integración.

4. **La verificación de seguridad no demuestra que el control remoto se ejecutó.** `plan.md:80` solo consulta la existencia de la política de ramas y del nombre del secreto. El workflow real usa el environment y el secreto en `.github/workflows/fixture-registro.yml:17-38`, pero no se comprueba una ejecución exitosa posterior al merge ni el alcance real de la credencial.  
   Corrección: exigir también el `workflow run` exitoso de `fixture-registro.yml` en `develop`; registrar aparte una comprobación administrativa del alcance mínimo de la credencial, sin imprimir su valor.

5. **Referencia documental rota.** `plan.md:7` cita `critica-codex-20261204.md` sin ruta, pero no existe una copia para `cobro-flow-r6`; solo aparecen las de r3, r4 y r5.  
   Corrección: indicar la ruta exacta de la crítica aplicable o añadir el artefacto de r6.

CRITICA: OBJECIONES
