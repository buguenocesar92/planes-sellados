Revisé el plan contra el código. Ninguna objeción bloquea la ejecución.

**Diagnóstico 1: línea larga del playbook. Correcto.**
- En `playbooks/hermes-retiro.yml:4` hay una línea de comentario de 226 caracteres con `# yamllint disable-line`.
- La evidencia de r3 (`verificacion.espejo:298-303`) lo confirma: ansible-lint da **1** sola falla, `yaml[line-length] (226 > 120)`, en `playbooks/hermes-retiro.yml:4`.
- `roles/hermes-retiro/tasks/preflight.yml:17-18` también supera los 120 caracteres con la directiva al final de la línea. Esas dos líneas no fallan, así que el plan hace bien en no tocar preflight.
- Las tres líneas nuevas caben: la más larga tiene unos 81 caracteres. Las tres empiezan con `#` y un espacio, lo que cumple la regla `comments` de `.yamllint`.

**Diagnóstico 2: el filtro del test 6. Correcto.**
- En `tests/hermes-retiro.bats:368` se busca `that` en el primer nivel de la tarea, pero en `preflight.yml:15` está dentro de `ansible.builtin.assert`.
- La evidencia de r3 (`verificacion.espejo:243-250`) muestra el fallo: `assert len(validacion) == 1`.
- Con el filtro corregido solo coincide la tarea 1 (`preflight.yml:13-19`). La tarea 0 (`:4-11`) no menciona `hermes_sin_respaldo`, y en el resto del archivo (`:21-238`) no hay ningún otro `assert`. Por lo tanto quedan `i_validacion == 1` y el nombre esperado, y se cumplen las aserciones de `:372-376`.
- El test no pasaría con un preflight mal hecho: si falta la validación, la lista queda vacía; si cambia de lugar, falla `i_validacion == 1`.
- La aserción de `tests/hermes-retiro.bats:391-392` busca `-e confirmar_retiro_hermes=si -e hermes_sin_respaldo=si_lo_asumo` en el playbook. La tercera línea nueva contiene ese texto exacto, así que se sigue cumpliendo.
- El test 1 (`:32-66`) lee el YAML ya interpretado, donde los comentarios desaparecen, así que el cambio no lo afecta.

**Verificación.** Los comandos son los mismos que en r3, que ya funcionaban (`verificacion.espejo:275-305`). El rojo previo de r4 sale como el plan espera: el test 6 falla hoy en `:370`.

Tres puntos que no bloquean:
1. **Codex sin cuota.** El aviso de la sesión dice «codex sin cuota hace 1 min», y el plan asigna la construcción a Codex. Si `minimax-construye.sh` no busca otro constructor cuando falta cuota, la ejecución se detiene por el entorno, no por el plan. Conviene revisar la cuota antes de lanzarlo.
2. **Rutas del commit.** El plan dice «las rutas de r3» y las nombra solo en la línea 3, de pasada. Sería más claro listarlas junto al paso del commit: `README.md playbooks/hermes-retiro.yml roles/hermes-retiro/tasks/main.yml roles/hermes-retiro/tasks/preflight.yml tests/hermes-retiro.bats`. No es obligatorio: las cinco coinciden con lo que está sin commitear en el árbol.
3. **Ejecución local.** No corrí ni bats ni ansible-lint, porque esta revisión fue solo de lectura. Lo anterior se apoya en el código y en la evidencia de r3.

CRITICA: SIN_OBJECIONES
