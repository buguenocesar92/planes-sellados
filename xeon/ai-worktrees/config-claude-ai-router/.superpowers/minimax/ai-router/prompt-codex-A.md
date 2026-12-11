Eres el constructor del plan sellado `.superpowers/minimax/ai-router/plan.md` de este repo. Léelo ENTERO; la sección «Ajustes de la crítica 6» manda sobre lo anterior.

FASE A (solo tests y mocks). Escribe ÚNICAMENTE en `skills/minimax-con-arquitecto-claude/tests/`:
1. `router.bats` nuevo, con los tests 1–27 de la Tarea 1 y los ajustes.
2. `aislar.bash`: el `unset` ampliado y el `export AI_ROUTER_STATE="${BATS_TEST_TMPDIR:?}/router/cooldowns.json"`.
3. En `criticos.bats`, `respaldo.bats` y `critico-gemini-copia.bats`:
   - los mocks de agy en stream-json, `responder_agy_error`, `responder_agy_status`, y el stdin de agy y de copilot-worker guardado;
   - los tests nuevos de las Tareas 2 y 3 (con los ajustes);
   - los ajustes de tests existentes que el plan lista. No relajes ninguna aserción de seguridad.

No toques `scripts/`, `SKILL.md` ni nada fuera de `tests/`. Puedes correr `bats` sobre esos archivos solo para comprobar que cargan. Lo esperado es que los tests nuevos FALLEN porque falta el código, y que los existentes no relacionados sigan pasando. No corras `verificar.sh`, `carga-segura`, la suite completa, `git commit` ni agy, gh o copilot reales. No uses red, docker ni push. No leas `.env`, `~/.gemini` ni credenciales.

Al terminar, imprime `git status --short`, `git diff --stat` y, para cada bats, cuántos tests fallan y cuáles (solo los nombres).
