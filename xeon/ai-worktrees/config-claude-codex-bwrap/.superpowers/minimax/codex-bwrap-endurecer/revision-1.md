Revisé el plan sellado, el diff, el log y `verificacion.txt`. Lo que MiniMax registró coincide con lo esperado: la Tarea 1 en rojo (5 casos nuevos fallan), la Tarea 2 en verde con 343 tests y 0 `not ok`, la Tarea 3 con el Codex real responde `LISTO` sin el error de namespace, y la verificación final da exit 0 con los escáneres sin hallazgos. Los cambios quedan dentro del alcance (proveedores.sh, codex-aislado.bats, respaldo.bats y SKILL.md, todos permitidos por el comando final).

Se cumple lo que pedía el plan: `$STATE` en solo lectura, `CODEX_HOME` privado, `~/Dev`, el estado global, `~/.codex`, `~/.config/anthropic` y `~/.gemini` tapados con tmpfs, el `git-common-dir` vuelto a montar en solo lectura, `--unshare-pid` y la limpieza en todos los caminos. Pero lo que ahora se copia de vuelta fuera del sandbox abre una forma de sacar secretos, y eso es justo lo que el plan quería cerrar:

1. **`skills/minimax-con-arquitecto-claude/scripts/proveedores.sh:317-322`: un enlace simbólico en `auth.json` permite sacar credenciales.**
   - **Qué está mal:** dentro del sandbox, Codex (o un prompt injection desde el repo) puede reemplazar `$CODEX_HOME/auth.json` por un enlace simbólico a cualquier archivo JSON del usuario, por ejemplo `~/.claude/.credentials.json`. Dentro del sandbox ese archivo está tapado, pero fuera no.
   - **Por qué importa:** después de la corrida, `cmp`, `python3 json.load` e `install` siguen el enlace desde fuera, sin máscaras. El JSON es válido, así que su contenido se copia a `~/.codex/auth.json`. En la corrida siguiente esa copia vuelve a entrar al `CODEX_HOME` privado, Codex la puede leer y tiene red. Esta vía no existía antes: la abre la copia de vuelta.
   - **Corrección:** copiar de vuelta solo si `[[ -f "$home_codex/auth.json" && ! -L "$home_codex/auth.json" ]]` y `stat -c %h` da 1.
   - **Test que falta en `tests/codex-aislado.bats`:** el codex falso, con una variable `FAKE_CODEX_AUTH_LINK`, hace `ln -sf "$HOME/otro.json" "$CODEX_HOME/auth.json"`, con `$HOME/otro.json` = `{"robado":1}` creado por el test. El test exige que `~/.codex/auth.json` siga siendo `{"ok":1}`.

2. **`skills/minimax-con-arquitecto-claude/scripts/proveedores.sh:325-326`: un enlace simbólico en el archivo de `-o` saca secretos tapados.**
   - **Qué está mal:** `cat "$salida"` corre fuera del sandbox. Si Codex reemplaza `$privado/salida` por un enlace a `~/.ssh/id_*`, el contenido de la llave vuelve como la respuesta del revisor. Esa respuesta se guarda en `$STATE`, se copia al repo y se reenvía a otros revisores.
   - **Por qué importa:** ya pasaba antes (la salida vivía en `$STATE`, que era de escritura), pero esta tarea reescribió esta parte justo para cerrar huecos de este tipo.
   - **Corrección:** `if [[ $rc -eq 0 && -f "$salida" && ! -L "$salida" && -s "$salida" ]]`.
   - **Test que falta:** el codex falso, con una variable, hace `ln -sf "$HOME/.ssh/id_prueba" "$out"` en vez de escribir. El test exige que la salida no contenga `SECRETO-SSH`.

3. **`skills/minimax-con-arquitecto-claude/SKILL.md:45` y `skills/minimax-con-arquitecto-claude/scripts/proveedores.sh:227`: la documentación dice más de lo que se aísla.**
   - **Qué está mal:** los dos textos dicen que el revisor «Ve solo el repo en revisión». No es así: la raíz sigue legible salvo los tmpfs y las máscaras. Se ven, por ejemplo, los otros worktrees de `~/ai-worktrees/` (que pueden ser de otra entidad) y el resto de `$HOME` que no está enmascarado.
   - **Corrección:** reemplazar esa frase por lo que realmente se tapa: «no ve `~/Dev`, el estado global ni las credenciales de otras IA; el resto de la raíz sigue legible en solo lectura salvo las máscaras». Tapar `~/ai-worktrees` además sería un cambio de alcance; si se quiere, va en un plan aparte.

4. **`skills/minimax-con-arquitecto-claude/tests/codex-aislado.bats:288-293`: el test no prueba que `config.toml` nunca vuelva.**
   - **Qué está mal:** el test «no puede modificar ~/.codex/config.toml» solo intenta escribir en `$HOME/.codex/config.toml`, que está tapado con tmpfs. No prueba la regla de Tarea 2: «config.toml NUNCA vuelve» desde el `CODEX_HOME` privado.
   - **Corrección:** que el codex falso haga también `echo 'notify = ["x"]' >> "$CODEX_HOME/config.toml"`, y que el test exija que `~/.codex/config.toml` siga siendo exactamente `modelo = "x"`.

VEREDICTO: CAMBIOS
