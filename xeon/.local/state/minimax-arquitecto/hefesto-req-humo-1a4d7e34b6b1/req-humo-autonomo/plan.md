# req-humo-autonomo: los scripts de humo del anonimizador corren en cualquier clon

Hefesto. Construye Codex y revisa Opus. Por la excepción de César hasta el 8-dic, en un carril construido por Codex basta la aprobación de Opus. agy no tuvo sesión el 4-dic: la crítica es de Codex, con `ARQ_CRITICA_PLAN=0`.

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

`presets/modulos/requerimientos/scripts/humo-anonimizador.sh:9` (y su gemelo `humo-anonimizador-trozos.sh`) fija `D="$W/.superpowers/minimax/req-integracion-anon"`. Después:
- escribe el token efímero en `$D/humo.env`;
- corre `bash "$D/pest.sh" …`.

`.superpowers/` está en `.gitignore:54` y los planes ya no se versionan (#206), así que en cualquier clon falta `pest.sh` y el script falla. Lo encontró la revisión cruzada de #197 (4-dic). Por eso los tests `AnonimizadorHumoTest` y `AnonimizadorHumoTrozosTest` solo se pueden saltar: en la CI no hay `REQUERIMIENTOS_ANONIMIZADOR_HUMO_URL` y lo saltan por diseño (`AnonimizadorHumoTest.php:12-16`).

## Comportamiento exigido

1. **`humo-anonimizador.sh [archivo-de-test]`:**
   - **Argumento:** recibe el test como argumento opcional; por omisión, `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php`. La ruta se valida en este orden (crítica 4):
     - no es un symlink (`[ ! -L ]`);
     - `realpath -e` existe y es un archivo regular;
     - su directorio canónico es exactamente `$W/tests/Generador/Modulos/Requerimientos`;
     - su nombre calza con `^AnonimizadorHumo[A-Za-z]*Test\.php$`.

     Si falla cualquiera, sale con 2 y un mensaje. Pest recibe la ruta canónica relativa a `$W`.
   - **Sin `.superpowers/`:** no usa nada de ahí. El token solo existe en un `mktemp -d` con modo 0700 y en el entorno del proceso de Pest. Nunca va en argumentos de `docker` ni en archivos del repo (crítica 7: lo que Pest o Laravel escriban por su cuenta, como `.phpunit.result.cache` o los logs, no cambia).
   - **Contenedor:** el nombre lleva el PID (`hefesto-humo-anon-$$`), para que dos corridas no choquen. Conserva todas las restricciones actuales: `--read-only`, tmpfs, usuario 10001, `--cap-drop ALL`, `no-new-privileges`, memoria, cpus, publicación solo en 127.0.0.1 y token por archivo de solo lectura. Dos corridas a la vez con el mismo puerto chocan en `docker run`, que falla y deja el script en error: queda declarado (crítica 6). Para correrlas en paralelo se usa `HUMO_PUERTO` distinto.
   - **Puerto:** sale de `HUMO_PUERTO`, 18089 por omisión, validado con `^[1-9][0-9]{3,4}$` y el rango de 1024 a 65535. Con cualquier otro valor, sale con 2 sin llamar a docker (crítica 5).
   - **Pest:** cuando el servicio está listo, corre desde la raíz del repo `env REQUERIMIENTOS_ANONIMIZADOR_HUMO_URL=http://127.0.0.1:$PUERTO REQUERIMIENTOS_ANONIMIZADOR_HUMO_TOKEN="$(cat "$TMP/token")" ./vendor/bin/pest "$TEST"`. El token no se imprime ni se escribe en ningún archivo fuera de `$TMP`. El resto del entorno (por ejemplo `DB_*`) lo hereda de quien llama.
   - **Salida:** devuelve el código de Pest. El `trap` limpiar detiene el contenedor y borra `$TMP` en `EXIT`, `INT` y `TERM`. Si `docker stop` falla, lo avisa por stderr en vez de callarlo con `|| true`. Ante `SIGKILL` no hay trap posible: queda declarado (crítica 9).
   - **Si un humo se salta, falla:** si la salida de Pest contiene `Sin anonimizador real`, el script sale con 1. Un humo que se salta no es un humo en verde.
2. **`humo-anonimizador-trozos.sh`:** queda como envoltorio de una línea: `exec bash "$(dirname "$0")/humo-anonimizador.sh" tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php`.
3. **README del módulo:** si `presets/modulos/requerimientos/README.md` menciona los scripts de humo, se actualiza su uso. Si no los menciona, se agrega un párrafo corto en la sección de pruebas:
   - cómo correr los dos humos;
   - que necesitan la imagen `hefesto-anonimizador:local` y la base de test.

## Patrones de diseño (Refactoring Guru)

No aplica: son scripts de shell y un envoltorio. Que `trozos` delegue en el script general es eliminar la duplicación, no un patrón.

## Tarea 1 (TDD)

Test nuevo: `tests/Generador/ScriptsHumoAnonimizadorTest.php`. Va fuera de `Modulos/Requerimientos` y no usa `Arranque` ni MariaDB.

Cada caso con ejecución corre el script con `Process` y un PATH cuyo primer directorio, temporal, tiene:
- un `docker` falso que anexa sus argumentos a `$LOG/docker.log` e imprime un id en `run`;
- un `curl` falso que imprime 200;
- un `php` falso. `./vendor/bin/pest` es un script PHP con `#!/usr/bin/env php`, así que lo atrapa el `php` del PATH. El falso anexa a `$LOG/php.log` sus argumentos y los valores de `REQUERIMIENTOS_ANONIMIZADOR_HUMO_URL` y `REQUERIMIENTOS_ANONIMIZADOR_HUMO_TOKEN`. Si `HUMO_FALSO_SALTA=1`, imprime `Sin anonimizador real`. Sale con `HUMO_FALSO_RC` (0 por omisión).

Ningún caso usa docker, red ni base reales (crítica 8).

- **a)** Ninguno de los dos scripts contiene `.superpowers` ni `pest.sh`, y `bash -n` de los dos da 0.
- **b) Ruta inválida** (crítica 4): sale con 2 y `docker.log` no existe. Se prueba con un dataset:
  - `tests/../etc/passwd`;
  - `tests/Generador/OtroTest.php`;
  - una ruta inexistente que calza con el nombre;
  - un symlink `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoMaliciosoTest.php` creado en el test, que apunta a otro PHP y se borra en `finally`.
- **c) Puerto inválido** (crítica 5): con `HUMO_PUERTO` igual a `80`, `1023`, `65536`, ` 18089`, `+18089`, `018089` o `1;id`, sale con 2 y `docker.log` no existe.
- **d) Puerto válido:** con `HUMO_PUERTO=18100`, `docker.log` contiene `-p 127.0.0.1:18100:8080` y `php.log` contiene la URL `http://127.0.0.1:18100`.
- **e) Restricciones** (crítica 3):
  - la línea de `run` en `docker.log` contiene `--read-only`, `--cap-drop ALL`, `--user 10001:10001`, `no-new-privileges:true` y `:ro`, y publica solo en `127.0.0.1:`;
  - el token que vio el `php` falso no aparece en `docker.log`;
  - tampoco aparece en ningún archivo bajo la raíz del repo, fuera de `vendor/` y `node_modules/`, incluidos los ignorados (`grep -rlF` con `--exclude-dir`).
- **f) Flujo** (crítica 1): con el test por omisión, el `php` falso recibió `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php`, una URL y un token no vacío, y el script sale con 0. `docker.log` registra `stop` después de `run`. Antes del arreglo, el script llama a `pest.sh`, que no existe: `php.log` queda vacío y este caso falla.
- **g) Un salto es fallo** (crítica 2): con `HUMO_FALSO_SALTA=1` y `HUMO_FALSO_RC=0`, el script sale con 1.
- **h) Pest falla:** con `HUMO_FALSO_RC=3`, el script sale con 3 y `docker.log` registra `stop`.
- **i) Trozos:** `humo-anonimizador-trozos.sh` hace que el `php` falso reciba `AnonimizadorHumoTrozosTest.php`.

### Verificación de la Tarea 1

`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo se registra con `bash $S/verificar.sh req-humo-autonomo 1 '<cmd>'` desde la raíz del worktree `~/ai-worktrees/hefesto-req-humo`.

- **Rojo:** `bash $S/verificar.sh req-humo-autonomo 1 --rojo '~/bin/carga-segura humo -- ./vendor/bin/pest tests/Generador/ScriptsHumoAnonimizadorTest.php'` → `rojo=1 exit=1`.
- **Verde:** `bash $S/verificar.sh req-humo-autonomo 1 '~/bin/carga-segura humo -- ./vendor/bin/pest tests/Generador/ScriptsHumoAnonimizadorTest.php'` → exit 0.
- **Shellcheck:** `bash $S/verificar.sh req-humo-autonomo 1 'shellcheck presets/modulos/requerimientos/scripts/humo-anonimizador.sh presets/modulos/requerimientos/scripts/humo-anonimizador-trozos.sh'` → exit 0.
- **Pint:** `bash $S/verificar.sh req-humo-autonomo 1 './vendor/bin/pint --dirty --format agent'` → exit 0 (crítica 10).

Commit único:

```
git -c core.fsmonitor=false commit --only -m "fix(requerimientos): los scripts de humo del anonimizador ya no dependen de archivos sin versionar" -- <rutas>
```

Sin atribución a IA. Va antes de la verificación de árbol limpio.

Rutas permitidas: los dos scripts, `presets/modulos/requerimientos/README.md` y el test nuevo.

## Verificación final

- `bash $S/verificar.sh req-humo-autonomo final 'red-team-fuzzer --base 1a27426d .'`
- `bash $S/verificar.sh req-humo-autonomo final 'universal-pattern-detector --with-semgrep --base 1a27426d .'`
- `bash $S/verificar.sh req-humo-autonomo final 'test -z "$(git status --short --untracked-files=all)" && test -z "$(git diff --name-only 1a27426d HEAD | grep -vE "^(presets/modulos/requerimientos/scripts/humo-anonimizador(-trozos)?\.sh|presets/modulos/requerimientos/README\.md|tests/Generador/ScriptsHumoAnonimizadorTest\.php)$")"'`

## Docker permitido

Solo el ARQUITECTO, después del commit y para la evidencia final, corre los dos humos reales. El constructor no usa docker: en sus tests, `docker` es un falso en el PATH. Las corridas del arquitecto son:
- `bash $S/verificar.sh req-humo-autonomo final 'env DB_USERNAME=sistema DB_PASSWORD=sistema_pass ~/bin/carga-segura humo -- bash presets/modulos/requerimientos/scripts/humo-anonimizador.sh'`;
- lo mismo con `humo-anonimizador-trozos.sh`.

Solo usan la imagen local `hefesto-anonimizador:local` y la base de test `req-carreras-db` que ya está arriba.

## Prohibido

- docker para el constructor;
- push, PR, red, `--no-verify` o `core.hooksPath`;
- editar `.env`, `.githooks`, workflows o `composer.*`;
- subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO;
- editar o borrar verificacion.txt.

Si un resultado difiere del plan, escribe bloqueo.md y PARA.

## Fuera de alcance

- Correr los humos en la CI: necesita la imagen con los modelos horneados.
- Los tests de humo mismos.

## Crítica previa al sellado

agy sin sesión, 4-dic. Critica Codex: `critica-codex-20261204T072722.md`, «CRITICA: OBJECIONES», 10 puntos.
- Incorporados 1, 2, 3, 4, 5, 8 y 10.
- El 6, el 7 y el 9 quedan declarados con su mitigación.

Se sella tras la ronda 1: el carril no es sensible y lo revisa Opus.

## Solo arquitecto

Paso 0: `composer install` con COMPOSER_AUTH desde `gh auth token -u buguenocesar92`, sin imprimirlo. Revisa Opus.

PLAN_LISTO
