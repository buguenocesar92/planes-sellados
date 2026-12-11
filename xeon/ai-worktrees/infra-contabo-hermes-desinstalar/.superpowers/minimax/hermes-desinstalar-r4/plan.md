# hermes-desinstalar-r4: cierre de r3 (dos defectos, uno del plan)

Zona sensible: construye Codex (opción B; el script commitea) y revisa Opus. Parte del árbol de trabajo que dejó r3 sin commitear (README.md, playbooks/hermes-retiro.yml, roles/hermes-retiro/tasks/main.yml y preflight.yml, tests/hermes-retiro.bats). Todo lo de r3 se conserva; aquí solo se corrigen dos defectos. El plan sellado de r3 (.superpowers/minimax/hermes-desinstalar-r3/plan.md) sigue mandando en todo lo demás.

## Diagnóstico
1. **Error del plan r3.** El paso 5 exigía una línea literal de 226 caracteres en `playbooks/hermes-retiro.yml:4`. ansible-lint (perfil moderate) falla con `yaml[line-length]: Line too long (226 > 120)` en playbooks/hermes-retiro.yml:4: el `# yamllint disable-line` en una línea de comentario no lo silencia.
2. **Defecto del test 6 de r3.** En `tests/hermes-retiro.bats:366-370`, `validacion` filtra con `str(task.get("that", ""))`, pero `that` está anidado en `task["ansible.builtin.assert"]`, no en el nivel superior. La lista queda vacía y `assert len(validacion) == 1` falla aunque el preflight está bien.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No: es corregir un comentario y una consulta de un test.

## Tarea 1: el comentario del playbook en tres líneas y el filtro del test
1. `playbooks/hermes-retiro.yml`: reemplazar la línea 4 por EXACTAMENTE estas tres líneas, sin `yamllint disable`:
```
#   Sin respaldo (irreversible, solo por -e):
#     ansible-playbook -i inventario/produccion.yml playbooks/hermes-retiro.yml \
#       -e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo
```
2. `tests/hermes-retiro.bats`, dentro del test «sin respaldo: estructura estática…», cambiar el filtro de `validacion` por `"hermes_sin_respaldo" in str((task.get("ansible.builtin.assert") or {}).get("that", ""))`. No se toca nada más de ese test: la aserción del playbook `-e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo` sigue igual y se cumple con la tercera línea.
3. No se toca ningún otro archivo ni test.

## Tests de aceptación
Los mismos tests de r3, ahora todos en verde. El rojo de r4 es el test 6 tal como está hoy, antes del cambio.

## Verificación (de a uno, nunca en paralelo; S=~/.claude/skills/minimax-con-arquitecto-claude/scripts)
- Antes del cambio: `bash $S/verificar.sh hermes-desinstalar-r4 1 --rojo 'bats -f "^sin respaldo: estructura est" tests/hermes-retiro.bats'`
- Después, cada uno con `bash $S/verificar.sh hermes-desinstalar-r4 1 '<cmd>'`:
  - `bats -f "^sin respaldo: estructura est" tests/hermes-retiro.bats`
  - `bats tests/hermes-retiro.bats`
  - `bats tests/separacion-entidades.bats`
  - `ANSIBLE_VARS_ENABLED=host_group_vars ANSIBLE_ROLES_PATH=roles ansible-playbook --syntax-check -i inventario/produccion.yml playbooks/hermes-retiro.yml`
  - `command -v ansible-lint && ansible-lint roles/hermes-retiro playbooks/hermes-retiro.yml`

El commit lo hace el script con `git -c core.fsmonitor=false commit --only --` y las rutas de r3. Prohibido: `.env*`, `.githooks`, `group_vars/**/secretos*`, cualquier variable *_OMITIR y saltarse los hooks del commit.

## Fuera de alcance
Todo lo que no sean los dos defectos de arriba.

PLAN_LISTO
