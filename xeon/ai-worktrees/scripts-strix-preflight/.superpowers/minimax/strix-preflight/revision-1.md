**Revisión ronda 1 — `strix-preflight`**

Sin ítems de cambio: el diff cumple el plan sellado en las tres tareas. No ejecuté nada; contrasté `diff.patch`, el script en disco, `suite.tap` y `verificacion.txt`.

**Cumplimiento por tarea**
- **Tarea 1 (copia):** `DIRS_AJENOS`, el bucle de `--exclude="/$ajeno/"` en `copiar_aislado` y la poda en `podar_excluidos` son literales al plan (`strix-guard/strix-guard:233-244`, `:282-288`, `:412-419`). La exclusión queda anclada a la raíz y no sigue symlinks. No se tocaron `sensibles` ni `.claude/worktrees`.
- **Tarea 2 (directorio de allowlists):** `dir_allowlists` es idéntica al plan (`:582-608`). Usa `git_identidad` (definida en `:148`, antes del uso) sobre el `$DIR` del propio script, nunca sobre el repo escaneado. `STRIX_GUARD_ALLOWLIST_DIR` conserva la precedencia y la cabecera tiene las dos líneas de comentario.
- **Tarea 3 (informe):** `ALLOWLIST_SUGERIDA` solo se anota, sin cambiar el orden de resolución. El bloque Python es literal al plan (`:885-916`) y queda un solo `fi`. `PREFLIGHT_MOTIVO`, el mensaje de `error`, los `return 1` y el camino limpio están intactos (`:924-944`). El README trae la sección nueva al final.

**Tests**
- `preflight-copia.bats` coincide con el plan: 9 + 5 + 4 tests, con los mismos helpers y `setup`.
- Los tests prueban el comportamiento con gitleaks real: afirman salida 3, que Strix no se llama, que la copia no contiene los directorios, y el modo 600 del informe.
- El valor de prueba se arma por concatenación; no hay cadena completa con forma de token en el repo.

**Verificación contrastada**
- Los rojos coinciden con lo esperado: Tarea 1 con 5 de 9 `not ok` (tests 1, 2, 4, 5, 7), Tarea 2 con 2 de 5, Tarea 3 con 3 de 4.
- Los verdes son 9/9, 5/5 y 4/4, y los chequeos de suite 298, 303 y 307 salen 0.
- `suite.tap` en disco muestra `1..307` con exactamente los 4 `not ok` preexistentes (40, 89, 96, 276). Los 18 tests nuevos (164-181) y los de pin están en `ok`.
- La verificación final sale 0, con `red-team-fuzzer` en 0 ALTO / 0 MEDIO.

**Alcance y seguridad**
- El diff toca solo los 5 archivos permitidos; en `instalar-hooks.bats:18` y `hallazgos-rango.bats:19` cambia únicamente `PIN_FLOTA`, con el mismo valor en ambos.
- Hay 3 commits con los mensajes del plan y sin atribución a IA.
- No se añadió ninguna variable ni rama que permita saltar el preflight; sigue fallando cerrado.
- El informe solo lleva regla, ruta y conteo, y `limpio()` neutraliza caracteres de control en nombres de fichero.
- No hay secretos en el código.

**Observaciones no bloqueantes**
- `universal-pattern-detector` reporta «0 archivos analizados»: no analiza shell, así que su 0 no aporta evidencia ni a favor ni en contra. La cobertura estática real aquí es `shellcheck` y `red-team-fuzzer`.
- El `sha256` de `PIN_FLOTA` no lo recalculé; lo respaldan los tests de pin en verde dentro de `suite.tap`, que es salida de MiniMax.
- Riesgo residual aceptado por el plan: lo que un repo ponga en `.claude/` o `.agents/` de su raíz ya no lo ve el LLM ni el preflight; solo lo ve el gate del pre-push.

VEREDICTO: APROBADO
