# Crítica del plan `auditoria-triggers-caja-r2`

Contrasté el plan con `privado/sala-limpia/caja.sh`, `privado/pruebas/caja.bats`, `src/Bitacora/Base/SentenciasPgsql.php`, `database/roles/{pgsql,mariadb}.sql`, `tests/Integracion/Bitacora/{RolDeAplicacionTest,InmutabilidadEnBaseTest}.php`, `tests/Soporte/{Sql,ConexionDePrueba}.php` y `bats-exclusivo.sh`. La Tarea 1 está bien: las líneas citadas existen, los privilegios de `pgsql.sql:13-14` permiten el `INSERT` y el `UPDATE` de los casos, y `mariadb.sql:5-6` no concede `CREATE TEMPORARY TABLES`. No encontré objeciones en esa tarea. Los problemas están en la Tarea 3.

1. **Bloqueante: el chequeo de `core.hooksPath` rechaza todos los repos.**
   - **Problema:** el plan (Tarea 3, paso 2) lee `core.hooksPath` con `GIT_DIR="$repo/.git" git_anfitrion config --get core.hooksPath`. Pero `git_anfitrion` siempre agrega `-c core.hooksPath=/dev/null`, y `git config --get` también lee la configuración pasada por línea de comandos. Esa consulta devuelve siempre `/dev/null`, así que la caja sale 2 con cualquier repo.
   - **Consecuencias:** fallan los 15 casos existentes, «dentro de la caja se puede commitear» y casi todos los nuevos. El constructor quedaría bloqueado.
   - **Falso verde:** el caso «rechaza un repo con core.hooksPath configurado» pasaría igual, aunque el código esté mal.
   - **Corrección:** reemplazar ese `if` por
     `if [[ -n "$(git config --file "$repo/.git/config" --includes --get core.hooksPath 2> /dev/null || true)" ]]; then`
     Con `--file` solo se lee el config del repo; `--includes` sigue los `include.path`, que con `--file` vienen apagados por omisión.
   - **Control positivo:** en ese caso de bats, antes de `git -C "$REPO" config core.hooksPath .githooks`, agregar
     `run "$CAJA" "$REPO" -- true` y `[ "$status" -eq 0 ]`.

2. **Hueco de detección: un submódulo commiteado y sacado del índice pasa sin aviso.**
   - **Problema:** `alteraciones_de_git` solo mira `ls-files --stage`. Desde adentro de la caja se puede hacer `git init sub && git add sub && git commit && git rm --cached sub`. El índice queda limpio y la caja sale 0, pero quedan `sub/.git` (con `core.fsmonitor` en su config) y un commit con el gitlink.
   - **Cómo se dispara después:** basta con que el anfitrión haga `git reset --hard`, un checkout o un `git add -A`. El gitlink vuelve al índice y el siguiente `git status` corre git dentro de `sub/`, es decir, ejecuta su fsmonitor fuera de bwrap. Lo mismo pasa con un `.git/modules/*` creado con `absorbgitdirs`.
   - **Corrección:** en `alteraciones_de_git`, después del `awk`, agregar:
     - `find "$repo" -mindepth 2 -path "$repo/.git" -prune -o -name .git -printf 'repo anidado %P\n'`
     - `[[ ! -e "$repo/.git/modules" ]] || echo ".git/modules"`
   - **Caso nuevo en `caja.bats`:** «un repo anidado sin gitlink hace salir 3», con `caja sh -c 'git init -q sub'`, que espera `status 3` y `*"repo anidado sub/.git"*`.
   - **Conteos:** la suite pasa a 28 casos; actualizar 4a y el filtro `--rojo` de la Tarea 3 (agregar `|repo anidado`).

3. **Efecto no documentado: el comando dentro de la caja hereda SIGINT ignorado.**
   - **Problema:** bwrap se lanza con `&` desde un script no interactivo, así que nace con SIGINT ignorado. El plan lo reconoce para bwrap, pero el comando de adentro también lo hereda. Un programa que espera morir por SIGINT, por ejemplo workers que su padre detiene con INT, ya no muere.
   - **Corrección:** agregar a la cabecera de `caja.sh` la línea
     `# El comando corre con SIGINT ignorado (lanzado en segundo plano); la caja lo detiene con TERM.`
     Alternativa: `set -m` antes de lanzar bwrap, si se prefiere conservar SIGINT. En ese caso hay que comprobar con el caso de TERM.

4. **Shellcheck puede fallar por un código que el plan no prevé.**
   - **Problema:** las versiones recientes de shellcheck separan el aviso «función nunca invocada» en SC2329, distinto de SC2317. Las funciones que solo llama un `trap` (`al_salir`, `detener`, `comprobar_git`) pueden disparar SC2329. Con eso, `shellcheck -e SC2088` sale distinto de 0, y el constructor tiene prohibido ajustar.
   - **Corrección:** usar `# shellcheck disable=SC2317,SC2329` en los tres comentarios.

5. **Premisa sin medir: «hoy el repo no tiene `core.hooksPath`».**
   - **Problema:** el diagnóstico de CA-2 lo afirma, pero solo midió `core.fsmonitor`. Si el checkout principal tuviera `core.hooksPath`, la caja corregida lo rechazaría.
   - **Corrección:** en el paso 5 de la Tarea final y en la última verificación de la Tarea 3, agregar
     `&& test -z "$(git -C ~/Dev/personal/cumplimiento-abierto config --local --get core.hooksPath)"`.
     También agregar esa lectura a la lista de lecturas permitidas del checkout principal en las Reglas para el constructor.

CRITICA: OBJECIONES
