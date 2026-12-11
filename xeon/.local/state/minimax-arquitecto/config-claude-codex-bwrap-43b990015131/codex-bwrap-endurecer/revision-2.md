La ronda 2 corrige los cuatro ítems de la revisión 1. Revisé el diff incremental (commit `5dca840`) contra esa revisión y contra `verificacion.txt`.

**Ítems de la revisión 1:**

1. **Enlace simbólico en `auth.json`: corregido.** La nueva función `_archivo_propio` (`proveedores.sh:219-224`) solo acepta un archivo regular, que no sea enlace simbólico y que tenga un único enlace duro (`stat -c %h` = 1). La copia de vuelta pasa por esa función (`proveedores.sh:336`). El test nuevo `codex-aislado.bats:262-268` deja un enlace a `$HOME/otro.json` y exige que `~/.codex/auth.json` siga siendo `{"ok":1}`. En la corrida en rojo de `verificacion.txt` falla con el código anterior (`not ok 15`) y pasa con el arreglo.
2. **Enlace simbólico en el archivo de `-o`: corregido.** La respuesta ahora se lee solo si `_archivo_propio "$salida"` se cumple y el archivo no está vacío (`proveedores.sh:346`). El test `codex-aislado.bats:270-275` exige que no aparezca `SECRETO-SSH` y que la función termine con error. Hay un rojo real antes del arreglo (`not ok 16`, «filtró la llave por el enlace») y verde después.
3. **Documentación que exageraba el aislamiento: corregido.** Se quitó «Ve solo el repo en revisión». `SKILL.md:45` y el comentario de `proveedores.sh:239-250` ahora dicen que el resto de la raíz sigue legible en solo lectura, salvo las máscaras.
4. **Test de `config.toml`: corregido.** El codex falso agrega `notify = ["x"]` a `$CODEX_HOME/config.toml` cuando `FAKE_CODEX_CONFIG` está activo. El test `codex-aislado.bats:277-283` exige que `~/.codex/config.toml` siga siendo exactamente `modelo = "x"`. Ese test ya pasaba en rojo, y es lo esperable: el código anterior tampoco copiaba de vuelta `config.toml`, así que este test protege contra una regresión futura.

**Verificaciones que registró MiniMax:**
- `codex-aislado.bats` pasa los 17 casos y `bats tests/` pasa los 346, sin ningún `not ok` en las corridas finales.
- La prueba con el Codex real (Tarea 3) responde `LISTO` sin el error de namespace.
- La verificación final sale con código 0, y `red-team-fuzzer` y `universal-pattern-detector` no reportan hallazgos.
- El diff solo toca `proveedores.sh`, `codex-aislado.bats` y `SKILL.md`, todos dentro de lo que permite el filtro del comando final.

**Observación que no bloquea:** `SKILL.md:45` y `proveedores.sh:248` todavía dicen que el revisor «no ve otros repos». Eso solo vale para `~/Dev`. Los worktrees de `~/ai-worktrees/`, que pueden ser de otra entidad, siguen visibles. Sería más exacto escribir «no ve los repos de `~/Dev`». Tapar `~/ai-worktrees` sigue fuera del alcance de este plan.

VEREDICTO: APROBADO
