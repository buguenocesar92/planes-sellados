# Compuerta apagada (arquitecto Opus, 10-dic): error de comando del plan

La última evidencia de la Tarea final filtraba el log del CI por el título completo del test
(`grep -F "liberan disco antes de preparar buildx, siempre (el CI corre en ubuntu-latest)"`), pero Pest trunca el
título en el log («…liberan disco antes de pr…»), así que el comando sale 1 aunque el test pase. Además la rama
remota es `bugfix/ci-sin-xeon` (el pre-push bloquea `ci/*`, ver `notas.md`).

Evidencia del run 48635239794 (ci.yml, headSha = HEAD f01d615): bajo `PASS Tests\Feature\ImagenBaseLiberaDiscoTest`
hay dos líneas `✓ it los jobs que construyen la imagen base liberan disco antes de pr…` (construir y publicar).
Registrada con un comando nuevo (cadena distinta) que cuenta las dos líneas `✓` tras la cabecera del archivo y
comprueba el headSha. El rojo del comando literal queda en `verificacion.txt` (solo anexar): `revisar` corre con
`ARQ_COMPUERTA_ENTREGA=0`.
