Revisé el diff completo contra las cinco tareas. No pude ejecutar nada, así que los resultados de bats y shellcheck vienen solo de `verificacion.txt`.

**Lo que está bien**
- **Verificación:** la última corrida da 199 tests en verde. El número cuadra con los 175 previos más los 24 que añade el diff. shellcheck deja 3 avisos, SC2174 y SC2034 sobre código de Copilot, sin relación con este cambio. Esa corrida es de las 11:42:32 y el último commit de las 11:43:40; el árbol está limpio.
- **Tests del plan:** los 16 están presentes y sin debilitar.
- **Tareas 1 a 5:** el montaje de bwrap, la cadena por sesión, el `confirmar` cruzado y los hooks cumplen el plan.

**Fuera del plan, pero lo acepto**
- **Veto por `--git-common-dir`:** refuerza la Tarea 2.
- **Cambio de `ARQUITECTO_CADENA` inválida:** era necesario porque `gemini` ahora es válido.
- **`CLAVE_PRUEBA`:** sale del alcance literal, pero es inocuo, está declarado en el commit y hacía falta para que pasara el escáner.

**Cambios requeridos**

1. **`skills/minimax-con-arquitecto-claude/scripts/proveedores.sh:266` (secretos):** `gemini_lectura` lanza `agy` con todo el entorno heredado. En la sesión MiniMax, justo donde corre Gemini, eso incluye `ANTHROPIC_AUTH_TOKEN` y `ANTHROPIC_API_KEY`. `agy` tiene terminal, según el diagnóstico del plan, y corre con una cuenta personal. Ocultar `~/.config/minimax` no sirve si el token va en el entorno, y `claude_nativo` ya limpia estas variables por esa misma razón.
   - **Corrección:** insertar `env -u ANTHROPIC_BASE_URL -u ANTHROPIC_AUTH_TOKEN -u ANTHROPIC_API_KEY -u ANTHROPIC_CUSTOM_HEADERS -u GH_TOKEN -u GITHUB_TOKEN` entre `"${prefijo[@]}"` y `agy`.
   - **Test:** añadir uno que exporte esas variables con un valor falso y compruebe con `grep` que no aparecen en `$BATS_TEST_TMPDIR/agy.env.1`.
   - **Alcance:** `codex_lectura` tiene el mismo problema, pero es anterior y no se toca en esta tarea.

2. **`scripts/proveedores.sh:161-168` y `:219-241`, `SKILL.md` (sección de Gemini y fila de la tabla de variables), `tests/aislar.bash:8`, `tests/respaldo.bats:721-754` (fuera de alcance):** `ARQ_GEMINI_REPOS_PERMITIDOS` y `_canon_remoto` son una función nueva que el plan no pide.
   - **Corrección:** eliminar la variable, `_canon_remoto`, sus 4 tests, sus menciones en `SKILL.md` y su entrada en `aislar_entorno`. El `return 0` final de `_gemini_permitido` queda justo después del veto por remoto. Si César la quiere, debe entrar con un plan nuevo.
   - **Test defectuoso:** `tests/respaldo.bats:747` ("con ruta atada") no prueba lo que dice. `$BATS_TEST_TMPDIR/otro` nunca se crea, así que `realpath -e` falla y la comparación de rutas no se ejecuta.

3. **`scripts/claude-arquitecto.sh:46-65` y `scripts/proveedores.sh:650-652` (inyección):** `GEMINI_ARQUITECTO_MODELOS` y `GEMINI_TIMEOUT_S` no se validan, a diferencia de los demás modelos. Un valor con `../` llega a `marcar_agotado` y `limpiar_agotado` como ruta (`rm -f "$ARQ_GLOBAL/cuota/$clave"`). Un valor que empiece con `-` se pasa a `--model` como si fuera una opción.
   - **Corrección:** en `_validar_entorno`, exigir que `GEMINI_ARQUITECTO_MODELOS` cumpla `^[A-Za-z0-9._:][A-Za-z0-9._:-]{0,63}(,[A-Za-z0-9._:][A-Za-z0-9._:-]{0,63})*$` y `GEMINI_TIMEOUT_S` cumpla `^[0-9]{1,5}$`.
   - **Test:** añadir uno que compruebe que un valor inválido sale con error sin llamar a `agy`.

4. **`tests/respaldo.bats:637` (tests insuficientes):** tres comportamientos pedidos pueden romperse sin que falle ningún test. Añadir:
   - **Máscaras:** con `$REPO/.env`, `$HOME/.ssh`, `$HOME/.codex` y `$HOME/.config/anthropic` presentes, comprobar que `bwrap.args` los oculta y que cada máscara va después del `--ro-bind` del repo. Hoy se podría quitar `MASCARAS` de `gemini_lectura` y todo seguiría en verde.
   - **Sin credencial:** sin `~/.gemini`, con `ARQUITECTO_CADENA=gemini,codex`, esperar `status` 0, `llamadas agy` igual a 0 y `gemini sin-credencial` en `consultas.log` (Tarea 2).
   - **Cuota real de `agy`:** `responder agy 1 'RESOURCE_EXHAUSTED (code 429)' 3` debe pasar al modelo siguiente y dejar la marca en `cuota/gemini-gemini-4-argon-high`. `sin_cuota` usa el texto de Claude, no el formato real documentado en el plan.

5. **`skills/minimax-con-arquitecto-claude/SKILL.md:3`, `:27`, `:30` y `:32` (documentación incorrecta):**
   - **Línea 3:** dice que sin cuota de Claude la cadena sigue por Codex, Gemini y Copilot. La cadena de la sesión Claude no incluye Gemini y va `codex → minimax → copilot`. Debe describir cada sesión por separado.
   - **Línea 27:** dice que el APROBADO de un respaldo queda provisional. Fuera de zona sensible, el de Codex y Gemini es final. Debe decir: «Codex y Gemini son finales fuera de zona sensible; en zona sensible, y siempre Copilot y MiniMax, quedan provisionales hasta `confirmar`».
   - **Línea 32:** dice que el cruce Codex/Copilot «no es una segunda opinión», pero la línea 30 y el código lo aceptan. El plan pide advertir que es más débil. Debe decir: «su cruce es más débil, porque comparten proveedor de modelo».

VEREDICTO: CAMBIOS
