# Plan: `api_get` no puede dar éxito con un cuerpo vacío, cortado o viejo

Repo: `buguenocesar92/ci-xeon` (personal). Worktree: `~/ai-worktrees/ci-xeon-api-get-endurecer`, rama
`feature/despachador-api-get-endurecer`, apilada sobre `feature/despachador-cuota-propia` @ `777be15`. Slug:
`despachador-api-get-endurecer`. Va encima del plan `despachador-cuota-propia`: este plan sólo endurece lo que aquél
introdujo.

Ayuda (opcional): la etiqueta local `cuota-propia-endurecido-e82f6ee` contiene una implementación previa de casi todo
esto (commits `7858c1b`, `7e7894b` y `bd1b9a3`). Puedes mirarla con `git show` o partir de ella con
`git cherry-pick -n`, pero lo que entregues tiene que cumplir ESTE plan (en particular: el stderr de `gh` se descarta,
como quedó en `bd1b9a3`, no se mezcla como en `7e7894b`) y pasar por rojo → verde como cualquier tarea.

**Reglas para el constructor (obligatorias):**

- Trabaja SOLO en este worktree. No toques `~/Dev/scripts/ci-xeon` (el vivo), no reinicies ningún servicio y no
  ejecutes `despachador.sh` fuera del arnés de tests.
- **No llames al `gh` real ni a la API de GitHub**: todo se prueba con los falsos del arnés.
- Todo lo pesado (bats, shellcheck, escáneres) va por `~/bin/carga-segura <nombre> -- <comando>`. **Prohibido definir,
  exportar o modificar cualquier variable `CARGA_MAX_*`**, y editar `~/bin/carga-segura` o `~/.config/carga-segura.max`.
- Ejecuta siempre `verificar.sh` con `< /dev/null` (hay tests viejos cuyo `sudo` falso lee stdin y se cuelga si queda
  abierto).
- No modifiques `tests/test-llamadas-vuelta.bats`, `tests/test-app-token.bats`, `tests/test-app-token-estricto.bats`
  ni `tests/ayuda-cuota-propia.bash`, ni este plan, ni nada de `~/.claude/skills/`. Si un test de aceptación te parece
  imposible, escribe `bloqueo.md` con el motivo exacto y para.
- Nunca imprimas ni escribas en disco una credencial. Nunca `set -x` en el código nuevo.
- Commits locales, uno por tarea, con `git commit --only -- <rutas>`; mensajes en español, Conventional Commits,
  **sin atribución a ninguna IA**. Sin push.
- Registra cada verificación con `bash $S/verificar.sh despachador-api-get-endurecer <N|final> [--rojo] '<comando>' < /dev/null`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).

## Diagnóstico

Una revisión de fallos silenciosos sobre `api_get` (la función que el plan anterior añadió a `despachador.sh` para
los GET con caché condicional) encontró caminos en los que devuelve 0 con un cuerpo que no sirve. El despachador lee
ese cuerpo como «cero jobs» o «runner ocioso» y no avisa: es el modo de falla que más daño ha hecho en este repo.
Los números de línea son los de `despachador.sh` en la base de este plan (búscalos por el nombre de la función si se
movieron):

1. **Escritura de la caché sin comprobar** (`api_get`, rama del 200): si falla el `awk` que extrae el cuerpo, un `mv` o
   el `printf` del etag (directorio sin permiso de escritura, disco lleno: ya pasó en este host el 28-nov), se hace
   `cat "$cuerpo"` y `return 0` igual. Sin caché previa sale un cuerpo vacío con éxito; con caché previa sale el cuerpo
   viejo, y además el etag nuevo queda emparejado con el cuerpo viejo: los 304 siguientes lo repiten hasta
   `CI_ETAG_MAX_S`. La llamada queda anotada como `200` en «api-vuelta», así que el journal se ve sano.
2. **`estado_runner` con cuerpo vacío**: `jq` no imprime nada, `estado=""` y `busy=""`; `decidir_slot` recibe
   `${busy:-false}` y, pasado `CI_OCIOSO_MAX`, responde `ocioso` → `apagar_slot`: se apaga la VM de un job sano. Con
   el `2>&1` de `estado_runner`, además, el mensaje de error de un `mv` fallido queda delante del JSON.
3. **Un 200 con el cuerpo cortado** se guarda con su etag y los 304 lo repiten hasta `CI_ETAG_MAX_S`.
4. **`api_get` depende de crear temporales en `$ESTADO`** (los dos `mktemp` del principio), también con
   `CI_API_CONDICIONAL=0`: si no puede, devuelve 1 sin mensaje y sin anotar el error, y todos los repos dan «0 0». El
   `api` de antes no escribía en disco para leer la cola. Afecta también a la instancia personal.
5. **La cola de un repo que no se puede leer no se avisa** (`jobs_en_cola` manda el stderr a `/dev/null`): ya pasaba
   antes, pero ahora es más probable. Una GitHub App instalada en «repositorios seleccionados» a la que le falte un
   repo de `CI_REPOS` responde 404 en cada lectura, y ese repo queda en cero jobs sin que el journal diga cuál. Y el
   cero falso se guarda 150 s en `cache-cola-<repo>`.
6. **`runners_esperando`**: con un cuerpo vacío y `jq` saliendo con 0, `n=""` se guarda en caché y la aritmética
   `cola - $(runners_esperando …)` del bucle principal revienta: el daemon sale con error.
7. Menores: la sonda de `token_vuelta` culpa al token («la API no aceptó el token») ante un simple fallo de red;
   `CI_APP_RENOVAR_S` mayor que la vida del token (3600 s) haría pedir uno nuevo en cada vuelta; el comentario de
   cabecera dice que el token «no se escribe en ningún archivo», y `app-token.sh` sí lo tiene unos instantes en un
   directorio temporal 700; los `.app-token.*` huérfanos de `$ESTADO` no se podan.

Los tests V11 a V16 de `tests/test-llamadas-vuelta.bats` reproducen los puntos 1 a 6 (rojos sobre la base).

**Medido con el `gh` real 2.106.0:** `gh api -i` imprime SIEMPRE la línea de estado por stdout cuando hubo respuesta
HTTP (comprobado con 200, 304 y 404). El código HTTP se lee de ahí; el stderr de `gh` no hace falta para nada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es endurecer el manejo de errores de una función de shell (validar
  antes de dar éxito y escribir la caché después); no hay tres casos ni un acoplamiento que un patrón resuelva.

## Tarea 1 — Contrato nuevo de `api_get` y lecturas que avisan

**Archivos:** `despachador.sh`, `tests/test-prestamo-despachador.bats` (sólo su `gh` falso).

**Contrato de `api_get <ruta>`.** Sale 0 **sólo** con un cuerpo que es JSON válido (objeto o lista) y no vacío por
stdout. En cualquier otro caso: stdout vacío, UNA línea de texto fijo en stderr y salida ≠ 0. En éxito, stderr vacío
(aunque falle la escritura de la caché).

- **Sin archivos temporales para leer.** La salida de `gh` va a una variable; el stderr de `gh` se descarta
  (`2>/dev/null`, nunca `2>&1`: un aviso de `gh` pegado al cuerpo lo volvería inválido). El único disco que toca
  `api_get` es la caché de `$ESTADO/condicional/` (y los contadores, que ya toleran no poder escribir).
- **Validación:** una función `json_valido <texto>` (`jq -e 'type == "object" or type == "array"'` sobre el texto, sin
  salida) decide si un cuerpo sirve. Vacío o no-JSON = no sirve.
- **Siempre `gh api -i`**, también con `CI_API_CONDICIONAL` distinto de `1` (ahí sin `If-None-Match` y sin caché): el
  código HTTP sale de la línea de estado, y así `estado_runner`/`estado_run` siguen distinguiendo un 404 en las dos
  instancias sin depender del stderr de `gh`.
- **Uso de la caché** (sólo con `CI_API_CONDICIONAL=1`): la caché de una ruta se usa si los dos archivos son
  regulares (no enlaces), el etag casa con `ETAG_RE`, el cuerpo tiene menos de `CI_ETAG_MAX_S` **y el cuerpo guardado
  pasa `json_valido`**. El cuerpo guardado se lee a una variable ANTES de la llamada. Si no pasa `json_valido`, se
  borran los dos archivos de esa ruta y la petición va sin condición.
- **Respuesta:**
  - Primera línea `HTTP/<v> 304` habiendo mandado etag → se imprime el cuerpo guardado (desde la variable),
    `vuelta_anotar 304`, sin línea en `CUOTA_GASTO`, 0.
  - Primera línea `HTTP/<v> 200`, `gh` salió con 0 y el cuerpo (lo que sigue a la primera línea vacía) pasa
    `json_valido` → se anota el 200 (contador y `CUOTA_GASTO`), se imprime el cuerpo **desde la variable** y **después**,
    en mejor esfuerzo y sólo con la condicional encendida, se guarda la caché: `mkdir -p`, temporal en el mismo
    directorio y `mv -f`, todo con `2>/dev/null`. Si cualquier paso falla, o el `Etag` falta o no casa con `ETAG_RE`,
    se borran los dos archivos de esa ruta y sus temporales: nunca queda un etag nuevo con un cuerpo viejo, ni se
    escribe nada en stderr.
  - `HTTP/<v> 200` con `gh` ≠ 0 o cuerpo no válido → error `respuesta sin JSON válido (HTTP 200)`; **no se toca la
    caché** (la buena que hubiera se conserva).
  - Sin línea `HTTP/` (un `gh` que no imprime cabeceras): si `gh` salió 0 y todo stdout pasa `json_valido`, es un 200
    sin caché; si no, error `sin respuesta HTTP (gh salió con <n>)`.
  - Cualquier otro código (incluido un 304 sin haber mandado etag) → error `HTTP <código>`.
  - Jamás se responde con el cuerpo guardado ante un error.
- **Error:** `vuelta_anotar error`, una línea en `CUOTA_GASTO` y en stderr `api_get: <texto de arriba>`. Nunca el
  cuerpo ni cabeceras.
- `estado_runner`, `estado_run` y la lectura del job en `limpiar_slots` conservan su forma: siguen bien con `2>&1`
  porque en éxito stderr está vacío, y reconocen `HTTP 404` en la línea de error.

**`jobs_en_cola`.** La lista de runs se pide primero a una variable (`lista="$(api_get … 2>&1)"`). Si falla:
`log "AVISO <repo>: no pude leer la cola (<la línea de error de api_get>); esta vuelta la trato como sin jobs."`, se
imprime `0 0` y se vuelve **sin escribir** `cache-cola-<repo>`, `cola-runs-<repo>`, `cola-release-<repo>` ni
`progreso-<repo>` (se reintenta en la vuelta siguiente en vez de fijar un cero falso 150 s). `log` va a stderr: stdout
sigue siendo sólo `<permitidos> <rechazados>`. Si la lista se leyó bien, todo sigue como hoy, con el bucle leyendo de
`jq -r '<mismo filtro>' <<<"$lista"`.

**`runners_esperando`.** Si el resultado no casa con `^[0-9]+$`, imprime `99` (el valor de falla de hoy) y **no lo
guarda en caché**.

**`tests/test-prestamo-despachador.bats`.** Su `gh` falso responde el 404 del runner borrado sólo por stderr. Cuando
recibe `-i` (o `--include`) entre sus argumentos tiene que imprimir además por stdout `HTTP/2.0 404 Not Found` y una
línea vacía, como hace el `gh` real. Se toca sólo el falso: ni una aserción.

**Tests (ya escritos, no se tocan):** `tests/test-llamadas-vuelta.bats`, V11 a V16 (8 tests; el V15
«runners_esperando…» ya pasa y es sólo un guardia).

**Verificación:**

```bash
bash $S/verificar.sh despachador-api-get-endurecer 1 --rojo '~/bin/carga-segura ae-t1-rojo -- bats -f "V1[1-6]" tests/test-llamadas-vuelta.bats' < /dev/null   # antes del código
bash $S/verificar.sh despachador-api-get-endurecer 1 '~/bin/carga-segura ae-t1 -- bats tests/test-llamadas-vuelta.bats tests/test-app-token.bats tests/test-prestamo-despachador.bats' < /dev/null
bash $S/verificar.sh despachador-api-get-endurecer 1 '~/bin/carga-segura ae-t1-desp -- bash tests/test-despachador.sh' < /dev/null
bash $S/verificar.sh despachador-api-get-endurecer 1 '~/bin/carga-segura ae-t1-sc -- shellcheck -x despachador.sh config.sh app-token.sh' < /dev/null
```

**Criterios de aceptación:** V1 a V16 en verde; `tests/test-prestamo-despachador.bats` en verde sin tocar sus
aserciones; `api_get` no crea ningún archivo fuera de `$ESTADO/condicional/`.

## Tarea 2 — Menores y documentación

**Archivos:** `despachador.sh`, `config.sh`, `docs/cuota-propia.md`.

1. `token_vuelta`: el motivo de la sonda fallida pasa a `no pude comprobar el token contra la API`.
2. `config.sh`: tras validar que `CI_APP_RENOVAR_S` es un entero, si es mayor que 3000 vale 3000 (comentario con el
   porqué: un token dura 3600 s).
3. `condicional_podar`: además borra los `.app-token.*` de `$ESTADO` de más de un día
   (`find "$ESTADO" -maxdepth 1 -name '.app-token.*' -mmin +1440 -delete`, silencioso).
4. Comentarios: el de cabecera de `despachador.sh` («El token: …») dice que en el despachador el token vive sólo en
   memoria y que `app-token.sh` lo tiene unos instantes en un directorio temporal 700 que borra al salir. El comentario
   de `api_get` describe el contrato nuevo.
5. `docs/cuota-propia.md`: el contrato de `api_get`, el aviso «no pude leer la cola» (y qué revisar: que el repo esté
   en la instalación de la App) y los riesgos al día.

**Tests:** un archivo nuevo `tests/test-cuota-propia-menores.bats` (escríbelo tú, primero y en rojo), con al menos:
`CI_APP_RENOVAR_S=99999` deja `3000` tras `source config.sh`; `CI_APP_RENOVAR_S=600` se conserva; `condicional_podar`
borra un `.app-token.viejo` de hace dos días en `$ESTADO` y conserva uno reciente.

**Verificación:**

```bash
bash $S/verificar.sh despachador-api-get-endurecer 2 --rojo '~/bin/carga-segura ae-t2-rojo -- bats tests/test-cuota-propia-menores.bats' < /dev/null   # antes del código
bash $S/verificar.sh despachador-api-get-endurecer 2 '~/bin/carga-segura ae-t2 -- bats tests/test-cuota-propia-menores.bats tests/test-app-token.bats' < /dev/null
```

**Criterios de aceptación:** los tests nuevos en verde; D1 a D7 de `tests/test-app-token.bats` siguen en verde.

## Verificación final

```bash
bash $S/verificar.sh despachador-api-get-endurecer final "~/bin/carga-segura ae-final-bats -- find tests -maxdepth 1 -name '*.bats' ! -name test-config.bats ! -name test-instalar-cuota.bats ! -name test-instalar-personal.bats -exec bats {} +" < /dev/null
bash $S/verificar.sh despachador-api-get-endurecer final '~/bin/carga-segura ae-final-desp -- bash tests/test-despachador.sh' < /dev/null
bash $S/verificar.sh despachador-api-get-endurecer final '~/bin/carga-segura ae-final-sc -- shellcheck -x despachador.sh config.sh app-token.sh' < /dev/null
bash $S/verificar.sh despachador-api-get-endurecer final '~/bin/carga-segura ae-final-rtf -- red-team-fuzzer .' < /dev/null
bash $S/verificar.sh despachador-api-get-endurecer final '~/bin/carga-segura ae-final-upd -- universal-pattern-detector --with-semgrep .' < /dev/null
```

La suite completa se corre **sin** `test-config.bats`, `test-instalar-cuota.bats` y `test-instalar-personal.bats`:
esos tres archivos traen 5 tests que ya están rojos en `1e2e078`, la base de la rama de abajo (comprobado por el
arquitecto en un worktree de esa base: «config.sh sirve credenciales-graneros», tres de `test-instalar-cuota.bats` y
«si la unidad municipal no declara CI_SLOTS…» de `test-instalar-personal.bats`), y este plan no los toca.

## Fuera de alcance

- Desplegar, reiniciar servicios, tocar el checkout vivo, push, PR o merge.
- Cambiar `app-token.sh`, `vendor/github-app/` o lo que el plan anterior ya dejó revisado fuera de lo que aquí se nombra.
- Arreglar los 5 tests que ya están rojos en la base.
- Cambiar la instancia personal o sus valores por defecto; cambiar TTL, intervalos o umbrales de cuota.
- Subir cualquier `CARGA_MAX_*` o tocar `carga-segura`.

PLAN_LISTO
