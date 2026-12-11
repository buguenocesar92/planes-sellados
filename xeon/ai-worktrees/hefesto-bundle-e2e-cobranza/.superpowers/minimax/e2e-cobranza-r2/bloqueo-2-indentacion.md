Bloqueo al iniciar la Tarea 2: el test de aceptación escrito quedó mal formado y el plan prohíbe editarlo después de escribirlo.

Salida exacta de:

```text
1..15
ok 1 e2e-n8n: el workflow existe y es YAML válido
not ok 2 e2e-n8n: se dispara a mano y en push a main, nunca en push a develop ni en un PR
# (from function `py' in file tests/estaticos/e2e-n8n-workflow.bats, line 21,
#  in test file tests/estaticos/e2e-n8n-workflow.bats, line 43)
#   `py '' failed
# Traceback (most recent call last):
#   File "<string>", line 8, in <module>
#     exec(sys.argv[2])
#     ~~~~^^^^^^^^^^^^^
#   File "<string>", line 2, in <module>
#     import sys, yaml
#            ^^^^^^^^^
# AssertionError: ['pull_request', 'workflow_dispatch']
ok 3 e2e-n8n: permisos de solo lectura, concurrencia que cancela lo viejo del mismo ref y tope de tiempo
not ok 4 e2e-n8n: un solo paso corre make test-n8n, en C, desde el checkout del bundle y con el registro al lado
# (from function `py' in file tests/estaticos/e2e-n8n-workflow.bats, line 21,
#  in test file tests/estaticos/e2e-n8n-workflow.bats, line 74)
#   `py '' failed
# Traceback (most recent call last):
#   File "<string>", line 8, in <module>
#     exec(sys.argv[2])
#     ~~~~^^^^^^^^^^^^^
#   File "<string>", line 11, in <module>
# AssertionError: {'LANG': 'C', 'LC_ALL': 'C', 'HEFESTO_REGISTRO': '${{ github.workspace }}/hefesto-registro', 'BATS_FILTRO': "${{ inputs.bats_filtro || (github.event.pull_request.draft && '^b:' || '') }}"}
not ok 5 e2e-n8n: los checkouts no dejan credenciales y el registro se lee con un secret de solo lectura
# (from function `py' in file tests/estaticos/e2e-n8n-workflow.bats, line 21,
#  in test file tests/estaticos/e2e-n8n-workflow.bats, line 89)
#   `py '' failed
# Traceback (most recent call last):
#   File "<string>", line 8, in <module>
#     exec(sys.argv[2])
#     ~~~~^^^^^^^^^^^^^
#   File "<string>", line 5, in <module>
#     jobs = w["jobs"]
#                ^^^^^
# AssertionError: actions/checkout@v7
ok 6 e2e-n8n: ninguna expresión de GitHub dentro de un run y el único secret es REGISTRO_READ_TOKEN
not ok 7 e2e-n8n: falla claro si falta el secret, antes de clonar el registro
# (from function `py' in file tests/estaticos/e2e-n8n-workflow.bats, line 21,
#  in test file tests/estaticos/e2e-n8n-workflow.bats, line 116)
#   `py '' failed
# Traceback (most recent call last):
#   File "<string>", line 8, in <module>
#     exec(sys.argv[2])
#     ~~~~^^^^^^^^^^^^^
#   File "<string>", line 2, in <module>
#     import sys, yaml
#         ^^^^^^^^^^
# StopIteration
not ok 8 e2e-n8n: el log se sube como artefacto solo si falla, y no se sube nada más
# (from function `py' in file tests/estaticos/e2e-n8n-workflow.bats, line 21,
#  in test file tests/estaticos/e2e-n8n-workflow.bats, line 126)
#   `py '' failed
# Traceback (most recent call last):
#   File "<string>", line 5
#     assert u["uses"] == "actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9", u["uses"]
# IndentationError: unexpected indent
ok 9 CI: el paso de bats sin docker dice que tests/n8n corre en e2e-n8n.yml
ok 10 e2e-n8n: el paso del secret, ejecutado, falla sin REGISTRO_READ_TOKEN y pasa con un valor
ok 11 e2e-n8n: el paso de make falla si make falla aunque tee salga 0 (pipefail explícito en el run)
ok 12 e2e-n8n: el filtro ^b: de cobranza calza exactamente los 3 tests de tests/n8n/82_cobranza_b.bats
ok 13 CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)
not ok 14 aislamiento: todo job que lee REGISTRO_READ_TOKEN declara environment e2e-n8n y su workflow solo corre a mano o en push a main
# (in test file tests/estaticos/e2e-n8n-workflow.bats, line 236)
#   `[ "$status" -eq 0 ] || { echo "$output"; return 1; }' failed
# Traceback (most recent call last):
#   File "<string>", line 31, in <module>
#     assert not malos, malos
#            ^^^^^^^^^
# AssertionError: ['e2e-n8n.yml: queda la cuenta vieja buguenocesar92', "e2e-n8n.yml:e2e: trigger no permitido ['pull_request']", 'e2e-n8n.yml:e2e: environment None']
not ok 15 e2e-n8n: toda acción está fijada por SHA completo con su versión en comentario
# (from function `py' in file tests/estaticos/e2e-n8n-workflow.bats, line 21,
#  in test file tests/estaticos/e2e-n8n-workflow.bats, line 240)
#   `py '' failed
# Traceback (most recent call last):
#   File "<string>", line 8, in <module>
#     exec(sys.argv[2])
#     ~~~~^^^^^^^^^^^^^
#   File "<string>", line 6, in <module>
#     job = next(iter(jobs.values()))
#                ^^^^^
# AssertionError: actions/checkout@v7
```

El segundo comando rojo no pudo ejecutarse en paralelo porque `verificar.sh` bloqueó la verificación concurrente:

```text
verificar.sh: otra verificación en curso para e2e-cobranza-r2; espera a que termine.
```

Al reintentarlo en serie, la salida exacta fue:

```text
1..1
not ok 1 aislamiento: todo job que lee REGISTRO_READ_TOKEN declara environment e2e-n8n y su workflow solo corre a mano o en push a main
# (in test file tests/estaticos/e2e-n8n-workflow.bats, line 236)
#   `[ "$status" -eq 0 ] || { echo "$output"; return 1; }' failed
# Traceback (most recent call last):
#   File "<string>", line 31, in <module>
#     assert not malos, malos
#            ^^^^^^^^^
# AssertionError: ['e2e-n8n.yml: queda la cuenta vieja buguenocesar92', "e2e-n8n.yml:e2e: trigger no permitido ['pull_request']", 'e2e-n8n.yml:e2e: environment None']
```
