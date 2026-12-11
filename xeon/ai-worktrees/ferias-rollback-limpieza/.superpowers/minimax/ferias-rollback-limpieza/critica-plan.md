## Crítica del plan `ferias-rollback-limpieza`

Hay 4 objeciones; la que más pesa es la 1. Lo que comprobé contra el código y está bien:

- **Líneas citadas.** Coinciden: `desplegar.yml:369` (vuelta atrás, sangrada), `:401` (`$COMPOSE pull`) y `:296` (`COMPOSE=…`); `limpieza-ghcr.yml:64-69`, `:73` y `:124`; `docker-compose.prod.yml:12` y `:83` (`pull_policy: always`).
- **`WorkflowDeDespliegueTest.php:116`.** Busca `"\n\$COMPOSE up -d --wait --wait-timeout 240\n"` sin sangría, así que encuentra la línea 500 (despliegue normal) y no la 369. El cambio no lo rompe.
- **El doble de `docker` y la aserción nueva.** Con `$COMPOSE` real (`compose --env-file … -f docker-compose.prod.yml up -d --wait --wait-timeout 240 --pull missing`), la expresión `compose .* up -d .*--pull missing` calza. En la base, el doble deja el marcador, el `curl` falso sale 7 y aparece «TAMPOCO responde». El rojo es el previsto.
- **El `gh` falso.** `"api users/"*` captura solo la consulta del tipo, no el listado `--paginate /users/…`. Con los datos falsos, la versión 101 se conserva y la 202 se borra. En la base, solo el caso de usuario pasa.
- **`rojo-esperado.py`.** Los motivos que exige (líneas 14-20) son subcadenas de los textos buscados por la primera aserción de cada caso. Ninguna salida contiene «Error:» con mayúscula; solo `::error::`.
- **`grep -c '/users/'` = 0 tras el cambio.** El bloque nuevo usa `"users/$OWNER"` sin barra inicial y el mensaje dice «/users.», sin barra final.
- **Archivos auxiliares.** `.superpowers/` está en `.gitignore:60`, así que `rojo.xml` no ensucia `git status`. `tests/Unit` no usa TestCase (`tests/Pest.php:21-23`), y `dirname(__DIR__, 2)` es el patrón de `ImagenEnMinusculasTest.php:12`.
- **Borrado de imágenes en el servidor.** `desplegar.yml` no tiene ningún `prune`/`rmi`, así que la imagen anterior sigue en disco cuando se vuelve atrás.

### Objeciones

1. **Los pasos 0b-0c se contradicen y dejan un estado sin salida.** El paso 0c (`plan.md:68-69`) dice «Si sale 1, se corrigen los TESTS… y se repiten 0b y 0c». «Reintentos» (`plan.md:228`) dice «Los pasos 0, 0a, 0b y 0c se ejecutan UNA sola vez».
   - Hay además un hueco. Si la sesión se corta entre 0a y un 0c verde, el paso 0 falla: `git diff --quiet 1d94… -- .github tests` sale 1 porque `DespliegueVuelveAtrasTest.php` ya cambió. Pero no es un «reintento» (no hay 0c verde) ni cae en la rama de `bloqueo.md` (los workflows no difieren y no hay commits). El constructor no tiene instrucción.
   - **Corrección:** en «Reintentos», cambiar «se ejecutan UNA sola vez» por: «0 y 0a se ejecutan una vez; 0b y 0c se repiten hasta que 0c salga 0, corrigiendo solo los tests». Agregar un tercer caso: «Si hay un bloque `--rojo` de 0b pero ningún verde de 0c, y los workflows no difieren de 1d94bd8 ni hay commits posteriores: saltar 0 y 0a, corregir los tests y repetir 0b y 0c».

2. **La verificación no corre dos tests que leen `desplegar.yml`.** `tests/Feature/WorkflowDeDespliegueTest.php` (incluida la aserción de `:116` sobre la línea del `up`) y `tests/Feature/DespliegueEsperaAlCiTest.php` quedan fuera. Se excluyen por el omitido local que rompe `--fail-on-skipped`, pero así una regresión en la línea del despliegue normal solo saldría en el CI.
   - **Corrección:** agregar a la verificación de la tarea 1 y a la final una corrida aparte, sin `--fail-on-skipped`: `./vendor/bin/pest tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueEsperaAlCiTest.php`. Antes de sellar, el arquitecto la mide sobre la base y anota en el diagnóstico el número exacto de pasados y omitidos.

3. **No se define qué es `salida` en `limpiezaGhcrDuenoEjecutar`** (`plan.md:163`). Los casos 3 y 4 afirman sobre ella, y en `DespliegueVuelveAtrasTest.php:119` es stdout más stderr. Si el constructor captura solo stderr, el rojo y el verde cambian.
   - **Corrección:** agregar «`salida` = `$proceso->getOutput().$proceso->getErrorOutput()`; `codigo` = `(int) $proceso->getExitCode()`; `bitacora` = `(string) @file_get_contents(<bitácora>)`, leído antes de borrar el directorio».

4. **La consulta del tipo descarta el error de la API** (`plan.md:91`, `2>/dev/null`). Si falla por un 401 o 403 del token, el log solo dirá «No se pudo consultar», sin la causa. El listado de la línea 73 sí conserva el error con `2>err.txt` y `head -c 200`.
   - **Corrección:** `if ! TIPO="$(gh api "users/$OWNER" --jq .type 2>err.txt)"; then echo "::error::No se pudo consultar el tipo de $OWNER ($(head -c 200 err.txt)): la API de paquetes necesita /orgs o /users. No se borró nada."; exit 1; fi`. Sigue diciendo «No se borró nada», así que el caso 3 y `rojo-esperado.py` no cambian.

CRITICA: OBJECIONES
