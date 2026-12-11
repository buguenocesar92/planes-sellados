Revisé la ronda 3 de forma incremental, desde `b597f49`. Los cuatro ítems de la revisión 2 quedaron corregidos.

1. **`verificar.yml:62-86`, rutas de `/opt/hermes` (era [REPETIDO]): corregido.** Se quitaron `/opt/hermes`, `/opt/hermes/claude/` y `/opt/hermes/gh/` del bucle `hermes_retiro_rutas_final`. Ahora esas tres rutas las cubre solo `hermes_retiro_opt_final` (líneas 93-104), que es condicional según `hermes_retiro_compartidos_seguros`.

2. **`verificar.yml:167`, clave del bucle: corregido.** La línea usa `selectattr('hermes_ruta_opt', 'in', [...])`, que coincide con el `loop_var` de la tarea en la línea 101.

3. **`preflight.yml:137-153`, exclusión de las cuentas Hermes (era [REPETIDO]): corregido.**
   - El bloque pasó a `|` (literal), y cada línea es una instrucción completa terminada en `;`.
   - Los programas `awk` van en variables entre comillas simples y se pasan como `"$usuario_hermes_awk"` y `"$uid_hermes_awk"`, así que ya no se parten en dos líneas.
   - No contienen `{{` ni `{%` que Jinja vaya a interpretar.
   - Aunque `ps -o user=` trunque los nombres largos como `hermes-agente`, la comprobación por UID con `getent` (línea 148) excluye el proceso igual.
   - `tr '\n' ' '` en `argumentos` y `cmdline` asegura una sola línea de cuatro campos.

4. **`tests/hermes-retiro.bats`, pruebas que solo buscaban texto: corregido.**
   - **Prueba (a), preflight:** carga el YAML con `yaml.safe_load` y extrae el script de la tarea. Lo pasa por `bash -n` y lo ejecuta con stubs de `ps` y `getent` en tres casos:
     - usuario `hermes-agente`: rc 0 y salida vacía;
     - usuario `otro`: una sola línea de 4 campos;
     - PID que desaparece: rc distinto de 0.
     
     Con el bloque `>-` anterior, el caso Hermes habría fallado, así que la prueba sí detecta el defecto.
   - **Prueba (b), verificación final:** saca la expresión real del assert y la evalúa con Jinja2 sobre resultados que tienen la forma real de Ansible: clave `hermes_ruta_opt` y sin `item`. Cubre los dos casos:
     - compartidos no seguros, con `claude/` y `gh/` presentes: el assert pasa;
     - compartidos seguros, con cualquiera de las tres rutas presente: el assert falla.

**Evidencia en `verificacion.txt` (último bloque):**
- `bats tests/hermes-retiro.bats`: 20/20, incluidas las pruebas 15 y 16 nuevas.
- `hermes-retirado.bats` 3/3 y `separacion-entidades.bats` 3/3.
- Los `--syntax-check` de `hermes-retiro.yml` y `site.yml`.
- `make lint`: yamllint, ansible-lint, shellcheck y gitleaks sin hallazgos.
- La suite completa contra la base: 4 fallos en la rama, todos dentro de los 9 de la base, sin fallos nuevos.
- `red-team-fuzzer` sin hallazgos.

Todo con exit 0, y coincide con el diff.

**Seguridad y alcance:** no hay secretos en el código, `no_log` sigue en las tareas que inspeccionan rutas, no hay `rm -rf` y no hay cambios fuera del plan.

**Pendiente, sin bloqueo:** la observación de la revisión 2 sobre `lsof +D /opt/hermes` sigue sin documentarse en el README. Si un consumidor ajeno tiene `claude` o `gh` corriendo, el retiro se detiene de todas formas; conviene dejarlo escrito.

VEREDICTO: APROBADO
