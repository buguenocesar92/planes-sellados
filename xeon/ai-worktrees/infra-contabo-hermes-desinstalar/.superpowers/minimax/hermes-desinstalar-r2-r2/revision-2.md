**Revisión ronda 2 (incremental desde `eb96f04`)**

**Evidencia:** `verificacion.txt` trae los comandos del plan con exit 0:
- `bats tests/hermes-retiro.bats` 19/19 y `bats tests/hermes-retirado.bats` 3/3.
- `bats tests/separacion-entidades.bats` 3/3.
- `--syntax-check` de los dos playbooks.
- `make lint`, que incluye ansible-lint, shellcheck y gitleaks.
- `make-test-vs-base`: 4 fallos en la rama, todos dentro de los 9 de la base.
- red-team-fuzzer.

**Ítems de la revisión anterior:**
- **`borrar.yml`:** quedó bien. El borrado de `/opt/hermes`, `claude/` y `gh/` solo ocurre si `hermes_retiro_compartidos_seguros` es verdadero. Si no, se borran los demás hijos.
- **README:** quedó actualizado.
- **`reject('search','(?i)hermes')`:** se quitó.
- **Sin corregir:** la verificación final y la exclusión de cuentas Hermes. Los tests nuevos son de texto y no detectan ninguno de los dos fallos.

1. **[REPETIDO] `roles/hermes-retiro/tasks/verificar.yml:63-65` y `:163`: la verificación siempre falla cuando los directorios se conservan.**
   - **Qué pasa:** el bucle `hermes_retiro_rutas_final` sigue incluyendo `/opt/hermes`, `/opt/hermes/claude/` y `/opt/hermes/gh/`. La línea 163 exige que ninguna de esas rutas exista, sin mirar ninguna condición.
   - **Consecuencia:** con `hermes_retiro_compartidos_seguros=false`, `claude/` y `gh/` se conservan a propósito, así que el assert falla siempre. Era justo lo que pedía la revisión anterior: exigir la ausencia solo cuando los compartidos son seguros.
   - **Corrección:** quitar esas tres entradas de la lista de las líneas 63-65. Esas rutas ya las cubre `hermes_retiro_opt_final`.

2. **`roles/hermes-retiro/tasks/verificar.yml:170`: la rama que conserva los directorios nunca puede cumplirse.**
   - **Qué pasa:** el filtro es `selectattr('item', 'in', [...])`, pero la tarea de las líneas 96-107 usa `loop_var: hermes_ruta_opt`. Con un `loop_var` propio, Ansible guarda cada resultado bajo la clave `hermes_ruta_opt`, no bajo `item`.
   - **Consecuencia:** el filtro nunca da `length == 2`, o lanza un error de variable indefinida. En los dos casos la rama `not compartidos_seguros` del assert no se cumple nunca.
   - **Corrección:** `selectattr('hermes_ruta_opt', 'in', ['/opt/hermes/claude/', '/opt/hermes/gh/'])`.

3. **[REPETIDO] `roles/hermes-retiro/tasks/preflight.yml:145-150`: la exclusión por cuenta Hermes no funciona.**
   - **Qué pasa:** el comando va en un bloque `>-` de YAML. Las líneas 146-147 y 149-150 tienen más sangría que el resto del bloque, y en ese caso YAML conserva los saltos de línea en vez de juntarlas con un espacio. Bash recibe entonces `awk -F: -v user="$usuario"` seguido de un salto de línea:
     - el `awk` corre sin programa y termina con error de uso;
     - la línea siguiente, `'$1 == user && …'`, se ejecuta como comando y da 127;
     - la condición del `if` nunca es verdadera, y `set -e` no corta dentro de una condición de `if`.
   - **Consecuencia:** los procesos de `hermes-puente`, `hermes-agente` y `hermes-gh` nunca se excluyen. El preflight corre antes de detener las unidades, así que cualquier proceso Hermes que ejecute `claude` o `gh` cuenta como consumidor ajeno. El resultado queda en «se conservan» de forma permanente: falla cerrado, pero no cumple lo que piden la enmienda 3 y la revisión anterior.
   - **Corrección:** dejar cada `if` en una sola línea, con la sangría base del bloque. Por ejemplo:
     `if getent passwd hermes-puente hermes-agente hermes-gh | awk -F: -v u="$usuario" -v id="$uid" '$1==u || $3==id {f=1} END {exit !f}'; then exit 0; fi;`
     También sirve pasar el bloque a `|` (literal) y escribirlo como un script de varias líneas.

4. **`tests/hermes-retiro.bats:501-553`: las dos pruebas nuevas buscan texto y no prueban el comportamiento.**
   - **Qué pasa:** comprueban que existan `"length == 2"`, `"set -e"`, `"getent passwd"` y `'[ -n "$ejecutable" ]'`.
   - **Consecuencia:** pasan con los fallos 1, 2 y 3 presentes.
   - **Corrección esperada:**
     - **(a) Preflight:** cargar `preflight.yml` con `yaml.safe_load` y extraer el texto de la tarea «Inspeccionar ejecutable real y cmdline de cada proceso». Reemplazar `{{ hermes_pid | int }}` por `$$` y correr `bash -n` sobre el resultado. Después, ejecutarlo con `PATH` apuntando a stubs de `ps` y `getent`:
       - si `ps` devuelve el usuario `hermes-agente`, la salida debe ser vacía con rc 0;
       - si devuelve `otro`, debe salir una línea con cuatro campos separados por tabuladores;
       - si devuelve vacío, porque el PID desapareció, el rc debe ser distinto de 0.
     - **(b) Verificación final:** evaluar las expresiones de las líneas 163-171 con el Templar de Ansible o con Jinja2. Los resultados simulados deben tener la forma real de Ansible: clave `hermes_ruta_opt` y sin `item`. Deben cubrirse los dos casos:
       - `compartidos_seguros=false` con `claude/` y `gh/` presentes: el assert pasa;
       - `compartidos_seguros=true` con cualquiera de las tres rutas presente: el assert falla.

**Observación sin bloqueo, dentro del plan (enmienda 4c):** si un consumidor ajeno tiene `claude` o `gh` corriendo, el `lsof +D /opt/hermes` de `comprobar.yml` detiene el retiro de todas formas. Las líneas 144-145 de `verificar.yml` también fallarían, porque la ruta del ejecutable contiene «hermes». La rama que conserva los directorios solo llega a término si el consumidor no está corriendo en ese momento; conviene dejarlo escrito en el README.

**Sin hallazgos en:** seguridad (sin secretos, `no_log` presente, sin `rm -rf`) y alcance (nada fuera de lo pedido).

VEREDICTO: CAMBIOS
