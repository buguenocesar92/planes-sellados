# Compuerta de entrega apagada (arquitecto, 10-dic)

La revision-2 rechazó sin modelo por un bloque «exit=1» de la tarea final que es un error del comando del
coordinador, no un rojo del código: el filtro `grep -vE "\tsuccess$"` usa `\t`, que en ERE de GNU grep es una `t`
literal y no un tabulador, así que todas las líneas «paso<TAB>success» pasaban el filtro y el comando salía 1.
La misma consulta, bien escrita (`[.steps[]|select(.conclusion!="success")]|length` = 0), está registrada justo
después con exit=0, y `ci-github.sh` sobre dec3419 salió exit=0 (run 48640994221: Shellcheck limpio, Composicion
valida, Composicion de la receta de deploy, Suite bats y Buscar secretos en success).
Se repite `revisar` con ARQ_COMPUERTA_ENTREGA=0.
