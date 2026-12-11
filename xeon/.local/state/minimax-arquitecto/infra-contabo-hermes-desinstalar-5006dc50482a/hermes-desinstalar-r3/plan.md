# hermes-desinstalar-r3 — borrar sin respaldo, solo con aceptación explícita

Zona sensible (borrado irreversible en producción). Construye Codex (opción B: sin red, sin docker y sin gh; el script commitea). Revisa Opus.

## Decisión (César, 4-dic, vía Brain)
El `--check --diff` contra Contabo se detuvo en `roles/hermes-retiro/tasks/respaldar.yml:17-25` («Hay datos de Hermes, pero el rol respaldos no está habilitado…»), porque en Contabo `respaldos_activo` es falso y hay datos en /opt/hermes y en /root/.ssh/hermes_despliegue*. César decide borrar SIN respaldo. Necesitamos una variable explícita que salte SOLO la etapa de respaldo. Todas las demás salvaguardas quedan iguales: confirmar_retiro_hermes, inventario de producción, preflight, detener, comprobar, conservar los compartidos y la verificación final.

## Diagnóstico
- `roles/hermes-retiro/tasks/main.yml:13` hace `import_tasks: respaldar.yml` sin condición.
- `respaldar.yml` completo (stat de 3 archivos, fail si respaldos no está activo, assert, slurp de backend, validación de R2/prefijo, entorno restic, backup y verificación) se condiciona con `hermes_retiro_hay_datos` y, en sus primeras tareas, con `hermes_retiro_simular_fallo_respaldo`; las tareas restic (:122-200) dependen de `hermes_retiro_hay_datos` y `not ansible_check_mode`. El `when` del import las cubre a todas.
- `roles/hermes-retiro/defaults/main.yml:5` define `hermes_retiro_simular_fallo_respaldo: false`.
- Tests del respaldo: `tests/hermes-retiro.bats:234` y `:335`.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No: es una condición sobre una etapa existente del rol (guard clause); el patrón de etapas fail-closed ya existe en main.yml.

## Tarea 1 — variable `hermes_sin_respaldo` (una sola implementación, fija)
1. `roles/hermes-retiro/defaults/main.yml` NO se toca: `hermes_sin_respaldo` no se define en defaults, porque la regla var-naming[no-role-prefix] de ansible-lint lo rechazaría. Todas las expresiones usan `| default('')`.
2. `roles/hermes-retiro/tasks/main.yml:12-13`: al import de `respaldar.yml` se le agrega EXACTAMENTE `when: (hermes_sin_respaldo | default('') | string) != 'si_lo_asumo'`. NO se toca `respaldar.yml`.
3. En `main.yml`, entre el import de `respaldar.yml` y el de `borrar.yml`, va una tarea `ansible.builtin.debug` con `name: Avisar que el retiro omite la copia por decisión del operador` (el nombre NO contiene «SIN RESPALDO») y `msg` entre comillas dobles en una sola línea: `msg: "SIN RESPALDO: hermes_sin_respaldo=si_lo_asumo; los datos de Hermes se borran sin copia (decisión del operador)"` y `when: (hermes_sin_respaldo | default('') | string) == 'si_lo_asumo'`.
4. `roles/hermes-retiro/tasks/preflight.yml`, JUSTO DESPUÉS del assert de confirmación (después de la línea 11): un `ansible.builtin.assert` con `name: Validar hermes_sin_respaldo antes de cualquier paso`, `quiet: true`, en UNA sola línea, con comillas dobles y sin `>-`, `fail_msg: "hermes_sin_respaldo solo acepta el valor exacto si_lo_asumo y no se combina con hermes_retiro_simular_fallo_respaldo; no se tocó ningún recurso."` y dos condiciones: `(hermes_sin_respaldo | default('') | string) in ['', 'si_lo_asumo']` y `not ((hermes_sin_respaldo | default('') | string) == 'si_lo_asumo' and (hermes_retiro_simular_fallo_respaldo | bool))`. La igualdad es EXACTA: no se aceptan `si`, `true`, `yes` ni mayúsculas.
5. `playbooks/hermes-retiro.yml`: después de la línea 3, la línea literal `#   Sin respaldo (irreversible, solo por -e): ansible-playbook -i inventario/produccion.yml playbooks/hermes-retiro.yml -e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo`.
6. `README.md`: una subsección NUEVA `### Retirar Hermes sin respaldo`, insertada justo ANTES del encabezado `### Prueba de punta a punta (T12)` (hoy en README.md:2198, que va después de `### Retirar el token municipal (separación de entidades)`:2171). No se modifica la subsección del token municipal. La subsección nueva contiene literalmente `-e hermes_sin_respaldo=si_lo_asumo`, `irreversible` y `group_vars`; además que explique qué hace `-e hermes_sin_respaldo=si_lo_asumo`, que es irreversible, que solo salta el respaldo, y que César decidió el 4-dic-2026 usarla en Contabo porque el rol respaldos no está habilitado allí. Debe decir que la variable SOLO se pasa con `-e` y nunca se fija en group_vars, host_vars ni inventario. La subsección NO contiene `muni-graneros` ni `gh_lectura_muni` (lo prohíbe tests/separacion-entidades.bats:50-56), ni ningún otro encabezado `##` o `###` dentro.
Única modificación autorizada de un test existente: en `tests/hermes-retiro.bats:199-202` (test «orden: detener/deshabilitar…»), la lista `backup` suma la condición `and "hermes_sin_respaldo" not in blob(t)`, y nada más en ese test.
Prohibido modificar `crear_harness_local` o `ejecutar_harness`, quitar `--check` del harness, tocar otras salvaguardas o aflojar tests existentes.

## Tests de aceptación
Casos nuevos en `tests/hermes-retiro.bats`. Usan el harness existente (que corre en `--check`) con un fixture con datos: un sentinel en var/lib/hermes-agente, como en :234. No pasan `hermes_retiro_simular_fallo_respaldo` salvo en el test 5, y `respaldos_activo` queda falso o sin definir.
1. «sin respaldo: sin la variable, con datos y sin respaldos activo, se detiene y no borra» (`-e confirmar_retiro_hermes=si -e respaldos_activo=false`): status ≠ 0, la salida contiene `Hay datos de Hermes`, NO contiene `Borrar archivos` ni `SIN RESPALDO`, y el sentinel existe.
2. «sin respaldo: con hermes_sin_respaldo=si_lo_asumo llega al borrado sin pasar por el respaldo» (`-e confirmar_retiro_hermes=si -e respaldos_activo=false -e hermes_sin_respaldo=si_lo_asumo`): status 0. Se invoca como `ANSIBLE_DISPLAY_SKIPPED_HOSTS=true ejecutar_harness "$FIX" …`: es un prefijo de entorno, no toca el harness. El orden de las cadenas prueba que esas etapas están antes del borrado, no que se ejecutaron. La salida contiene `SIN RESPALDO:` y NO contiene `Hay datos de Hermes` ni `fatal`. Además contiene, en este orden (se comparan las posiciones de cada cadena en $output): `Detener y deshabilitar units y timers de Hermes`, `Buscar procesos cuyo usuario o comando contiene Hermes` y `Borrar archivos y directorios de Hermes`. El sentinel SIGUE existiendo, porque el harness corre en --check.
3. «sin respaldo: un valor distinto (si) falla en preflight sin tocar nada» (`-e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si`): status ≠ 0, la salida contiene `si_lo_asumo`, NO contiene `Detener y deshabilitar` y el sentinel existe.
4. «sin respaldo: sin confirmar_retiro_hermes=si la variable no basta» (`-e respaldos_activo=false -e hermes_sin_respaldo=si_lo_asumo`, sin confirmación): status ≠ 0, la salida contiene `confirm`, NO contiene `Detener y deshabilitar` ni `SIN RESPALDO`, y el sentinel existe. Segunda corrida en el mismo test, sobre el mismo $FIX: `ANSIBLE_VARS_ENABLED=host_group_vars ANSIBLE_ROLES_PATH="$RAIZ/roles" run ansible-playbook --check -i "$RAIZ/inventario/produccion.yml" "$P" -e ansible_connection=local -e "hermes_retiro_raiz=$FIX" -e hermes_sin_respaldo=si_lo_asumo </dev/null 2>&1` ($P es el playbook, como en :294-300). Se exige `[ "$status" -ne 0 ]`, que la salida contenga `Salvaguarda`, que NO contenga `hermes-retiro :` y que exista `$FIX/var/lib/hermes-agente/sentinel`.
5. «sin respaldo: combinado con simular_fallo_respaldo falla en preflight» (`-e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo -e hermes_retiro_simular_fallo_respaldo=true`): status ≠ 0, la salida contiene `si_lo_asumo`, NO contiene `Detener y deshabilitar` y el sentinel existe.
6. «sin respaldo: estructura estática del import condicionado, el aviso y el assert de preflight» (bats que llama a `python3 -c` con yaml.safe_load): en `tasks/main.yml`, la tarea que importa `respaldar.yml` tiene un `when` que contiene `hermes_sin_respaldo` y `'si_lo_asumo'`, y su `when` contiene `!= 'si_lo_asumo'`. La tarea debug tiene un `when` con `== 'si_lo_asumo'`, y su índice cumple i_respaldar < i_debug < i_borrar. En `tasks/preflight.yml`, el assert cuya condición menciona `hermes_sin_respaldo` está en el índice 1 (el 0 es la confirmación) y su `fail_msg` contiene `si_lo_asumo`. Además, la sección `### Retirar Hermes sin respaldo` del README se recorta en Python: va desde la línea que es exactamente `### Retirar Hermes sin respaldo` hasta la primera línea siguiente que empiece con `## ` o `### `, sin incluirla. Se exige `assert seccion.strip()`, y la sección contiene las tres cadenas del paso 6 y NO contiene `muni-graneros` ni `gh_lectura_muni`. `playbooks/hermes-retiro.yml` contiene `-e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo`. Ninguna tarea de `roles/hermes-retiro/tasks/*.yml` tiene `set_fact` ni `vars` con la clave `hermes_sin_respaldo`.
7. «sin respaldo: la variable nunca queda fija en la configuración»: se corre `git -C "$RAIZ" grep --untracked -n 'hermes_sin_respaldo' -- group_vars host_vars inventario playbooks roles scripts Makefile`. Los estados válidos son 0 y 1; cualquier otro falla. Solo se aceptan líneas que cumplan `^playbooks/hermes-retiro\.yml:[0-9]+:[[:space:]]*#`, `^roles/hermes-retiro/tasks/(main|preflight)\.yml:`, esta última solo si la línea además contiene `hermes_sin_respaldo | default('') | string` o `hermes_sin_respaldo=si_lo_asumo`. Para preflight.yml también se aceptan `^roles/hermes-retiro/tasks/preflight\.yml:[0-9]+:[[:space:]]*- name: Validar hermes_sin_respaldo antes de cualquier paso$` y `^roles/hermes-retiro/tasks/preflight\.yml:[0-9]+:[[:space:]]*fail_msg: "hermes_sin_respaldo solo acepta el valor exacto si_lo_asumo`. Cualquier otra línea hace fallar el test.
Los tests 2, 3, 5 y 6 deben verse ROJOS antes del cambio (`verificar.sh --rojo`). El 1 y el 4 son regresiones que pueden estar verdes desde el inicio.

## Verificación (comandos exactos; S=~/.claude/skills/minimax-con-arquitecto-claude/scripts)
Todos los `verificar.sh` se ejecutan de a uno, nunca en paralelo, cada uno con timeout 7200000. Los 4 `--rojo` van antes de cualquier edición del rol.
- Antes del cambio, un registro `--rojo` por test, con `bash $S/verificar.sh hermes-desinstalar-r3 1 --rojo '<cmd>'`; después del cambio, los mismos 4 comandos en verde, sin `--rojo`:
  - `bats -f "^sin respaldo: con hermes_sin_respaldo=si_lo_asumo llega" tests/hermes-retiro.bats`
  - `bats -f "^sin respaldo: un valor distinto" tests/hermes-retiro.bats`
  - `bats -f "^sin respaldo: combinado con simular" tests/hermes-retiro.bats`
  - `bats -f "^sin respaldo: estructura est" tests/hermes-retiro.bats`
- Después del cambio, también en verde: `bats -f "^orden: detener/deshabilitar" tests/hermes-retiro.bats`
- Después, cada uno con `bash $S/verificar.sh hermes-desinstalar-r3 1 '<comando>'`:
- `bats tests/hermes-retiro.bats`
- `bats tests/separacion-entidades.bats`
- `ANSIBLE_VARS_ENABLED=host_group_vars ANSIBLE_ROLES_PATH=roles ansible-playbook --syntax-check -i inventario/produccion.yml playbooks/hermes-retiro.yml`
- `command -v ansible-lint && ansible-lint roles/hermes-retiro playbooks/hermes-retiro.yml` (estaba en verde el 4-dic). Si sale distinto de 0 porque falta el binario, NO se instala nada: el registro queda en rojo tal cual y se reporta como pendiente.

Commit: `git -c core.fsmonitor=false commit --only -- <rutas>` (lo hace el script). Prohibido: `.env*`, `.githooks`, `group_vars/**/secretos*`, *_OMITIR y --no-verify.

## Crítica
Ronda 1 (opus, 12 objeciones): incorporadas todas. 1 y 2: el test 2 se ajusta al --check y se prohíbe tocar el harness. 3, 4 y 5: una sola implementación fija. 6 y 7: aserciones literales. 8: rojos declarados. 9: vars plugins. 10: test estático. 11: ansible-lint. 12: test 5.
Ronda 9 (opus, 2): autorización acotada en el test de orden :199-202 y git grep --untracked.
Ronda 7-8 (opus): la variable no va en defaults (var-naming, y cualquier aparición en defaults hace fallar el test 7), el msg va entre comillas y el comando de la segunda corrida del test 4 está completo.
Ronda 6 (opus, 3 menores): incorporadas. Verificaciones en serie, el README no afirma un uso futuro y la línea del playbook es literal.
Ronda 5 (opus, 3 objeciones): incorporadas todas. 1: patrones de preflight en el test 7. 2: el comentario de defaults va en la línea anterior. 3: recorte del README.
Ronda 4 (opus, 5 objeciones): incorporadas todas. 1: un rojo por test. 2: display_skipped. 3: README sin cadenas muni. 4: el test 7 no acepta set_fact ni vars. 5: ansible-lint sin binario.
Ronda 3 (opus, 7 objeciones): incorporadas todas. 1: argumentos de los tests. 2: subsección propia en el README. 3: el test 7 cubre roles, scripts y Makefile, con patrones fijos. 4: assert en el índice 1. 5: comandos de la compuerta. 6: respaldos_activo=false explícito. 7: playbook real en el test 4.
Ronda 2 (opus, 9 objeciones): incorporadas todas. 1: «Hay datos de Hermes» en vez de nombres de tarea. 2, 3 y 4: nombres y fail_msg fijos. 5: test 7, la variable nunca va fija. 6: orden en el test estático. 7: detener y comprobar en el test 2. 8: ubicación en el README. 9: diagnóstico.

## Fuera de alcance
- Habilitar el rol respaldos en Contabo.
- Revocar las deploy keys en GitHub (lo hace el coordinador aparte).
- Cambiar el orden de las etapas.

PLAN_LISTO
