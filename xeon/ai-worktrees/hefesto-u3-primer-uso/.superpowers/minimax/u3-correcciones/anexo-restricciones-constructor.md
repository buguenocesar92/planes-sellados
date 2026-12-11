# Anexo al plan sellado u3-correcciones (enmienda para la ronda siguiente)

El plan ya estaba sellado cuando llegó la regla; este anexo se aplica a toda ronda de construcción o corrección desde ahora.

## Restricciones del constructor (regla dev-8a, 1-dic)

- Prohibido invocar `docker` directamente y prohibido inspeccionar contenedores o procesos ajenos (`docker inspect`, `docker exec` en contenedores que no levanta el motor de pruebas, `ps e`, `/proc/<pid>/environ`).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores. Tampoco `.env`.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo y lo corre SOLO el arquitecto: el constructor no ejecuta `pest.sh`, `docker` ni nada que levante contenedores o use la base de datos. Corre solo lo que no use docker (tests sin base de datos, `tsc`/build si aplica). Los pasos `pest.sh` y PHPStan del plan son [ARQUITECTO] y se registran con `verificar.sh` desde la sesión del arquitecto.
- Sigue vigente: nunca subir `CARGA_MAX_*`, nunca tocar `pcre.jit`.

