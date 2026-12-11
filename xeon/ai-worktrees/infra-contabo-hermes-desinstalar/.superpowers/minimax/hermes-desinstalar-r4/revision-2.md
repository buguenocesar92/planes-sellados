Revisé la ronda 2 de `hermes-desinstalar-r4` comparando el plan sellado con `diff.patch`, el commit `33817ff` y `verificacion.txt`. Falta la evidencia del rojo: el resto se cumple, así que hay un único ítem de CAMBIOS.

**Lo que se cumple:**
- **Corrección 1, comentario del playbook:** `playbooks/hermes-retiro.yml:4-6` tiene exactamente las tres líneas que pide el plan, sin `yamllint disable`. En la tercera aparece la cadena `-e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo` que exige el test estático. El test «la variable nunca queda fija» ignora las líneas de comentario del playbook, así que esas líneas no lo rompen.
- **Corrección 2, filtro del test:** `tests/hermes-retiro.bats:368` usa el filtro exacto del plan, `(task.get("ansible.builtin.assert") or {}).get("that", "")`. El resto de ese test quedó igual.
- **Alcance:** solo cambian los cinco archivos que ya venía tocando r3, y la parte nueva de r4 son esas dos correcciones.
- **Revisión anterior:** los dos ítems de `revision-1.md` están resueltos. `red-team-fuzzer` y `universal-pattern-detector` aparecen en `verificacion.txt` con salida 0. Ojo: `universal-pattern-detector` dice «0 archivos analizados», así que su resultado no prueba nada en este repo.
- **Seguridad:** no hay credenciales en el código ni casos de inyección, SSRF o IDOR. `hermes_sin_respaldo` solo entra por `-e`, el preflight la valida y la exige junto a `confirmar_retiro_hermes=si`.
- **Verificaciones en verde según `verificacion.txt`:** el test focal, `bats tests/hermes-retiro.bats` (27/27), `bats tests/separacion-entidades.bats` (3/3), `--syntax-check` y `ansible-lint` (0 fallos).

**CAMBIOS**

1. **`.superpowers/minimax/hermes-desinstalar-r4/verificacion.txt:1-4`: el rojo obligatorio dio `exit=0`.**
   - **Qué está mal:** el plan dice que «El rojo de r4 es el test 6 tal como está hoy, antes del cambio». El registro muestra `### VERIFICAR inicio tarea=1 rojo=1 …` seguido de `ok 1 …` y `exit=0`. El filtro viejo, `task.get("that", "")` al primer nivel, siempre deja la lista `validacion` vacía. Con él, `assert len(validacion) == 1` habría fallado. El rojo, por lo tanto, se corrió con el filtro ya corregido y no demuestra que el test detectara el defecto.
   - **Corrección esperada:**
     1. Cambiar temporalmente `tests/hermes-retiro.bats:368` al filtro de r3, `"hermes_sin_respaldo" in str(task.get("that", ""))`, sin commitear.
     2. Correr `bash $S/verificar.sh hermes-desinstalar-r4 1 --rojo 'bats -f "^sin respaldo: estructura est" tests/hermes-retiro.bats'` y confirmar `exit` distinto de 0, con el `AssertionError` de `len(validacion)`.
     3. Restaurar la línea 368 al filtro de r4 y comprobar que `git diff` queda vacío.
     4. Repetir en serie, con la misma cadena, el verde focal y `bats tests/hermes-retiro.bats`.
     5. No editar las entradas que ya están en `verificacion.txt`: el archivo es de solo anexar.

VEREDICTO: CAMBIOS
