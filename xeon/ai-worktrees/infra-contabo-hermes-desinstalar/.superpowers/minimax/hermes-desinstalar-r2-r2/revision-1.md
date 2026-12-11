Revisé el plan sellado, el diff completo desde `d21aff7`, los tests y `verificacion.txt`.

**Lo que cumple:**
- **Evidencia:** `verificacion.txt` coincide con el plan:
  - `bats tests/hermes-retiro.bats` 17/17 y `bats tests/hermes-retirado.bats` 3/3.
  - `--syntax-check` de los dos playbooks y `make lint` (ansible-lint, shellcheck, gitleaks) en verde.
  - Suite completa contra la base: 4 fallos en la rama, todos dentro de los 9 de la base. Son los rojos de entorno conocidos (pki, sshd/Coolify, sudoers/visudo, setup_file).
  - La diferencia de cantidad de tests (1360 contra 1495) cuadra con los bats de Hermes borrados.
- **Orden:** preflight → detener → comprobar → respaldar → borrar → usuarios → verificar, como pide la enmienda 4. La salvaguarda va en `tasks:` antes del `import_role`.
- **Respaldo:** sigue la enmienda 5. Arma `RESTIC_REPOSITORY` igual que el script `respaldo`, no crea repositorio ni clave, exige un snapshot nuevo y aplica el `forget` solo a su tag.
- **Tarea 2:** las referencias se retiran y la separación de entidades se conserva (las aserciones se trasladaron, no se perdieron).
- **Seguridad y alcance:** sin secretos en el código y sin cambios fuera de alcance.

**Hay dos defectos que contradicen la enmienda 3:**

1. **`roles/hermes-retiro/tasks/borrar.yml:4-6`: conservar claude y gh deja enlaces rotos.**
   - **Qué pasa:** el rol original crea `/usr/local/bin/claude` y `/usr/local/bin/gh` como enlaces simbólicos hacia `/opt/hermes/claude/<versión>/claude` y `/opt/hermes/gh/<versión>/.../bin/gh`. `borrar.yml` borra `/opt/hermes/claude/`, `/opt/hermes/gh/` y `/opt/hermes` siempre, sin mirar `hermes_retiro_compartidos_seguros`.
   - **Consecuencia:** cuando el preflight decide que los binarios «se conservan» porque otro los usa, los enlaces quedan apuntando a nada y ese consumidor se rompe igual. La enmienda 3 pide «se dejan». La verificación final no lo detecta.
   - **Corrección esperada:**
     - Sacar esas tres rutas del bucle incondicional.
     - Si `hermes_retiro_compartidos_seguros` es verdadero, borrar `/opt/hermes` entero, como ahora.
     - Si no, borrar solo lo de `/opt/hermes` que no sea `claude/` ni `gh/` (`src`, `venv`, etc.) y conservar esos dos directorios.
     - En `verificar.yml:1386-1388`, exigir la ausencia de `/opt/hermes`, `/opt/hermes/claude/` y `/opt/hermes/gh/` solo cuando los compartidos sean seguros. En el otro caso, exigir que esos dos directorios existan.
     - Registrarlo en `roles/hermes-retiro/README.md`.
     - Agregar en `tests/hermes-retiro.bats` una prueba estática que falle si cualquier tarea `state: absent` sobre `/opt/hermes/claude`, `/opt/hermes/gh` o `/opt/hermes` no está condicionada a `hermes_retiro_compartidos_seguros`.

2. **`roles/hermes-retiro/tasks/preflight.yml:1065-1071` (y su tarea de inspección en `:996-1003`): el preflight no ve a los otros consumidores.**
   - **Qué pasa:** antes de buscar procesos que usen los binarios compartidos, el filtro descarta toda línea que contenga «hermes». Esa línea incluye el ejecutable ya resuelto, que por construcción es `/opt/hermes/claude/...` o `/opt/hermes/gh/...`.
   - **Consecuencia:** cualquier proceso no-Hermes que ejecute `claude` o `gh` se clasifica como Hermes y no cuenta como consumidor. Hoy lo frena de rebote el `lsof +D /opt/hermes` de `comprobar.yml`, pero el preflight no cumple lo que promete.
   - **Segundo problema:** el comentario y el README dicen que un PID que desaparece deja el resultado como inseguro. No es así: el shell no corta ante errores y siempre termina con el `printf`, así que la tarea devuelve 0 igual.
   - **Corrección esperada:**
     - Excluir solo los procesos cuyo usuario esté en {`hermes-puente`, `hermes-agente`, `hermes-gh`} o cuyo UID sea el de esas cuentas, obtenido con `getent passwd`. Nunca filtrar por subcadena sobre la ruta del ejecutable.
     - En el shell, anteponer `set -e` o terminar con `[ -n "$ejecutable" ]` para que un PID desaparecido dé un rc distinto de 0 y el preflight cierre como inseguro, como documenta.
     - Agregar un test estático que compruebe que el filtro de Hermes no se aplica sobre el campo del ejecutable.

VEREDICTO: CAMBIOS
