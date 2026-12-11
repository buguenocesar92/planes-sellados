Revisé el plan contra el código real en `2f6aa6c`. Lo que comprobé y está bien:

- **Números de línea:** los que cita para `bin/claude-free` son correctos: `:59`, `:117`, `:140`, `:154`, `:162`.
- **Workflow:** las líneas de `.github/workflows/ci.yml:35-45` existen tal cual las cita.
- **Basura versionada:** los `.old_*` existen y son salidas de tests.
- **Tests nuevos:** `tests/run.sh:8` recoge cualquier `tests/test_*.sh`, así que los tests nuevos entran solos en la suite.
- **Conteos del rojo:** salen como dice el plan. Tarea 2 da 3 fallas, Tarea 3 da 6 y Tarea 4 da 3.
- **Commit con borrados:** `git commit --only` con las rutas ya borradas funciona porque siguen en HEAD.

Objeciones:

1. **La Tarea 4 promete más de lo que consigue.** En `plan.md:175-179` el riesgo descrito es que el agente de la sesión lee la clave con la herramienta Bash y se la manda al proveedor gratuito. Quitar el `export` cierra solo una vía. Con el mismo usuario el agente todavía puede leer la clave de dos formas:
   - **Desde el entorno de CCR:** `/proc/<pid de ccr>/environ`. CCR recibe la clave en su entorno según el contrato `OPENROUTER_API_KEY="$clave" "$(cs_free_ccr_bin)" start …`.
   - **Desde el estado de CCR en disco:** el SQLite de `$HOME/.config/configsync/ccr`, que guarda la clave en texto plano mientras dura la sesión. Lo reconocen los comentarios de `bin/claude-free:123-128` y `lib/free.sh:247-251`.

   **Corrección:**
   - En el diagnóstico de la Tarea 4, después de «la clave viajaría al proveedor», añadir: «Riesgo residual que esta tarea no cierra: con el mismo uid, el agente puede leer la clave desde `/proc/<pid de CCR>/environ` y desde el SQLite de `~/.config/configsync/ccr` mientras dura la sesión. Esta tarea quita solo la vía trivial (`env`/`printenv`).»
   - Añadir el mismo punto a «Fuera de alcance» como decisión pendiente de César. Las mitigaciones posibles son: correr CCR con otro uid, usar una clave de OpenRouter con límite de crédito bajo y solo para `claude-free`, o rotar la clave.
   - Cambiar la última viñeta de «Fuera de alcance» (`plan.md:251-252`) para que no diga «la Tarea 4 lo cubre». Debe decir «la Tarea 4 solo lo comprueba leyendo el texto del lanzador».

2. **El test de la Tarea 4 puede pasar aunque la clave se siga filtrando.** Solo busca tres líneas exactas. Un `export OPENROUTER_API_KEY` escrito de otra forma no lo detecta, por ejemplo `declare -x OPENROUTER_API_KEY=…` o `export CLAVE="$clave"`.
   **Corrección:** añadir dos asserts a `tests/test_claude_free_clave.sh`:
   ```bash
   assert_eq "0" "$(grep -cE '(export|declare[[:space:]]+-[a-zA-Z]*x)[^#]*\$\{?clave' "$LANZ")" \
       "ningun export ni declare -x lleva la clave"
   assert_eq "1" "$(grep -c '\$clave' "$LANZ" | tr -d ' ')" ... 
   ```
   El segundo assert no sirve así: `$clave` también aparece en `:46` y `:82`. Por eso conviene dejar solo el primero. Con eso el rojo sigue en 3, porque el primer assert hoy también falla por `:117`. Entonces hay que actualizar `--rojo` a `[[ $n -ne 4 ]]` y escribir `fallas=4` en `plan.md:216`.

3. **La puerta final de shellcheck puede salir verde en falso.** El comando de `plan.md:227` corre sin `--norc`. Un `.shellcheckrc` en `/home/cesar`, en `/home/cesar/ai-worktrees` o en cualquier carpeta superior apagaría avisos en local sin que el CI lo note. El test de la Tarea 3 sí usa `--norc`, pero solo con `-maxdepth 2` dentro del repo.
   **Corrección:** en `plan.md:227`, usar `shellcheck --norc -S style …` y `shellcheck --norc -S warning -x tests/*.sh`.

CRITICA: OBJECIONES
