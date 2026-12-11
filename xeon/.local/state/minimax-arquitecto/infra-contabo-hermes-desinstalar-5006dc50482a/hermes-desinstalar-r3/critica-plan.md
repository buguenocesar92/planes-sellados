Revisé el plan contra el código. Ninguna afirmación del plan resultó falsa y no tengo objeciones que bloqueen.

**Referencias comprobadas:**
- `roles/hermes-retiro/tasks/main.yml:12-13`: el import de `respaldar.yml` no tiene condición.
- `roles/hermes-retiro/tasks/preflight.yml:4-11`: el assert de confirmación está en el índice 0. El nuevo assert quedaría en el índice 1, que es lo que exige el test 6.
- `respaldar.yml:17-25`: el mensaje «Hay datos de Hermes…» aparece solo cuando la tarea falla. Por eso el test 2 prueba de verdad que el respaldo se saltó: si el import no queda condicionado, el test cae en ese `fail`.
- Lo que va después del respaldo no usa nada calculado en `respaldar.yml`. Los borrados (`borrar.yml`) y `verificar.yml` dependen solo de lo que calcula el preflight (`hermes_retiro_compartidos_seguros`, `hermes_retiro_claude_dir_solo_hermes`). Saltar toda la etapa no deja variables sin definir.
- Los nombres de tarea que el test 2 compara existen tal cual:
  - `detener.yml:2`: «Detener y deshabilitar units y timers de Hermes»
  - `comprobar.yml:4`: «Buscar procesos cuyo usuario o comando contiene Hermes»
  - `borrar.yml:46`: «Borrar archivos y directorios de Hermes»
- `tests/hermes-retiro.bats:199-202`: sin el cambio autorizado, el nuevo assert del preflight contiene «respal». Pasaría a ser la «primera tarea de respaldo» (índice 1), antes de detener/comprobar, y el test de orden fallaría. La exclusión por `hermes_sin_respaldo` es necesaria y no afloja nada más: `respaldar.yml` no se toca y la línea 226 sigue exigiendo `hermes_retiro_simular_fallo_respaldo`.
- `README.md:2171` y `:2198` coinciden con lo que dice el plan. El `sed '/^### Retirar el token municipal/,/^### /d'` de `tests/separacion-entidades.bats:51` corta ahora en la nueva subsección. Su cuerpo queda visible para ese test, y el plan ya le prohíbe `muni-graneros` y `gh_lectura_muni`.
- `ansible.cfg` no cambia `display_skipped_hosts`, cuyo valor por defecto es `true`. Antes del cambio, las aserciones «NO contiene `Detener y deshabilitar`» de los tests 3 a 5 sí detectan el error. Además, los tests 3 y 5 exigen `si_lo_asumo`, que solo el nuevo assert puede imprimir, así que no pasan sin la implementación.
- El prefijo `ANSIBLE_DISPLAY_SKIPPED_HOSTS=true` antes de `ejecutar_harness` funciona: bash exporta esas asignaciones a los procesos hijos durante la llamada a la función. No hace falta tocar el harness.
- Seguridad:
  - La variable no está en defaults y entra solo por `-e`.
  - El test 7 impide que quede fija en el inventario, `group_vars` o roles.
  - La confirmación del playbook (`playbooks/hermes-retiro.yml:12-27`) y la del rol (`preflight.yml:4-11`) siguen antes de todo, y el test 4 lo cubre en sus dos corridas.
  - No hay inyección: la variable solo se compara contra un literal.

**Mejora opcional, no la exijo:** anteponer `ANSIBLE_DISPLAY_SKIPPED_HOSTS=true` también en los tests 3, 4 y 5. Así sus aserciones negativas no dependerían de que el entorno no tenga esa variable en `false`. Hoy ese caso no los deja vacíos, porque igual exigen `si_lo_asumo`, `confirm` o `Salvaguarda`.

CRITICA: SIN_OBJECIONES
