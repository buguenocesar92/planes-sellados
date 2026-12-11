# Compuerta de entrega apagada (10-dic)

Motivo: GitHub Actions de la cuenta `buguenocesar92` no corre por facturación («recent account payments have failed
or your spending limit needs to be increased»), así que la CI del PR #5 sale roja sin culpa del código. César aceptó
la CI local como evidencia (caso vigilancia-ia, 10-dic). Las mismas puertas del CI (`tests/run.sh`, shellcheck con los
flags del workflow, `bash -n`, gitleaks) más los escáneres quedaron registradas con `verificar.sh` en
`verificacion.txt`. Se revisa con `ARQ_COMPUERTA_ENTREGA=0`.
