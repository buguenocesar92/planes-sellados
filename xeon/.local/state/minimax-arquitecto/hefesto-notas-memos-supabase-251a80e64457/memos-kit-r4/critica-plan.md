# Crítica del plan `memos-kit-r4`

Tengo 5 objeciones. Revisé el plan contra el código real del repo en HEAD `031ab46`.

1. **La sección `## Docker permitido` choca con la exigencia de cero skips.**
   - `tests/deploy.bats:81` y `tests/deploy.bats:92` ejecutan `docker compose version` antes de renderizar. El plan (líneas 46-48) solo permite `docker compose ... config` y prohíbe «cualquier otro subcomando».
   - La Tarea final (línea 145) exige `! grep -q "# skip"`. Con eso, el constructor solo puede hacer dos cosas: saltarse la regla o dejar dos skips en local, lo que lo obliga a parar (línea 156).
   - **Corrección:** en `## Docker permitido`, añadir de forma explícita `command -v docker` y `docker compose version` (subcomandos de solo lectura del cliente, sin daemon), además de `config`.

2. **Hay un falso verde que el plan no detecta y que contradice su objetivo** («no pueda salir verde saltándose tests», línea 10).
   - `tests/deploy.bats:100` ejecuta `run python3 - "$render" "$RAIZ"` sin heredoc: Python recibe un programa vacío y sale con 0.
   - Así, el test «los binds de la receta caen en la raíz del repositorio» nunca comprueba nada, ni siquiera con Docker presente.
   - **Corrección:**
     - Añadir una Tarea 2 con un rojo verificable. Escribir el heredoc `<<'PY'` con el programa que carga `sys.argv[1]` (JSON del render) y falla si algún volumen `type == "bind"` tiene un `source` absoluto que no empieza por `sys.argv[2]`. Mismo criterio que `scripts/coolify-check.sh:212-215`.
     - El rojo previo se obtiene con un render manipulado (un JSON en `$BATS_TEST_TMPDIR` con un bind a `/etc`), pasado a ese mismo programa.
     - Si el arquitecto prefiere no tocarlo, debe ir en `## Fuera de alcance` con nombre y línea. Hoy no aparece en ningún lado.

3. **La detección de skips en la CI es demasiado amplia y no se ancla a líneas TAP.**
   - `grep -q '# skip'` (línea 117) también coincide con líneas de diagnóstico (`# ...`) que bats imprime al fallar un test cuya salida contenga ese texto. Por ejemplo, el propio `ci_workflow.bats` cuando falla imprime la salida del bats falso, que incluye `ok 1 x # skip`. El mensaje «Hay pruebas saltadas» confundiría el diagnóstico.
   - Además es incoherente con el conteo remoto de la línea 170, que sí se ancla a `ok [0-9]+ .* # skip`.
   - **Corrección:** en el paso `Suite bats` y en la Tarea final usar `grep -qE '^ok [0-9]+ .* # skip'`. Los tres casos de comportamiento del paso 1 siguen siendo válidos con esa regex.

4. **Una suite vacía pasaría en verde.**
   - Si `bats --tap tests/` emite `1..0` (por ejemplo, porque cambió la ruta o se borraron archivos), no hay skips ni fallos y el paso sale con 0.
   - **Corrección:**
     - El paso `Suite bats` debe exigir al menos una línea `^ok [0-9]+ ` y fallar con `No corrio ninguna prueba` si no la hay.
     - Añadir un octavo caso de comportamiento: `@test "suite de ci falla si bats no corre ninguna prueba"`. El bats falso imprime `1..0` y sale con 0. Se exige `[ "$status" -ne 0 ]` y `[[ "$output" == *"No corrio ninguna prueba"* ]]`.
     - Actualizar «los 7 casos» (línea 128) a 8.

5. **Los comandos de verificación tienen una forma distinta a la declarada.**
   - La línea 7 dice que la evidencia se registra con `env -C <repo> bash $S/verificar.sh ...`. En cambio, los comandos de las líneas 102, 122, 124, 134-136, 145 y 151 omiten `env -C <repo>`.
   - El constructor ejecuta literalmente. Si su cwd no es el repo, `verificar.sh` (que ejecuta en «la raíz del repo», `verificar.sh:14`) puede resolver otro repo o fallar con 64.
   - **Corrección:** anteponer `env -C /home/cesar/Dev/personal/mvp/hefesto-notas-memos-supabase` a todos esos comandos, o declarar una sola vez «todos los comandos se ejecutan desde la raíz del repo» y usar `cd <repo> &&` en el primero.

**Sin objeción:**
- El diagnóstico de YAML (`ci.yml:24-58`, cuerpo de `run: |` a 8 espacios) es correcto.
- Los skips existen donde el plan dice: `backup_restore.bats:15-16`, `secretos.bats:51,58` y `deploy.bats:80-81,91-92`.
- La URL de gitleaks 8.21.2 y el uso de `ci-github.sh --repo Hefesto-spa/...` son correctos. El dueño se mapea a `buguenocesar92` en `ci-github.sh:82`.
- La corrección del comentario de `.gitleaks.toml:13-15` es correcta.

CRITICA: OBJECIONES
