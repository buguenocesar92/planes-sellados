1. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:141-154`: el test solo busca fragmentos, por lo que una comprobación puede faltar o estar en un comentario/otro paso. Corrección: exigir en cada bloque el comando completo, su predicado y `set -euo pipefail`; verificar además que los seis pasos estén entre `docker build` y el humo.

2. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:94-116`: las variables se validan con coincidencias de texto sobre todo el paso, incluyendo comentarios; podrían faltar del bloque `env:` y el test seguir pasando. Corrección: extraer el mapa `env:` hasta `run:` y comparar exactamente cada clave y valor requerido.

No encontré problemas nuevos de inyección, IDOR, SSRF ni secretos en el diff.

VEREDICTO: CAMBIOS
1. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:141-154`: el test solo busca fragmentos, por lo que una comprobación puede faltar o estar en un comentario/otro paso. Corrección: exigir en cada bloque el comando completo, su predicado y `set -euo pipefail`; verificar además que los seis pasos estén entre `docker build` y el humo.

2. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:94-116`: las variables se validan con coincidencias de texto sobre todo el paso, incluyendo comentarios; podrían faltar del bloque `env:` y el test seguir pasando. Corrección: extraer el mapa `env:` hasta `run:` y comparar exactamente cada clave y valor requerido.

No encontré problemas nuevos de inyección, IDOR, SSRF ni secretos en el diff.

VEREDICTO: CAMBIOS
