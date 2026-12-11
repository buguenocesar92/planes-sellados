## Revisión de configsync-claude-free (ronda 1)

No encontré nada que corregir. Las cuatro tareas y la verificación final cumplen el plan.

**Tarea 1 (solo verificar).** Corrieron `test_free.sh`, `test_claude_free.sh` y `test_instalar.sh`, y los tres salieron con 0. Los commits de MiniMax (`1fb4c0e`, `26006fa`, `219ce03`) no tocan `lib/free.sh`, `lib/openrouter.sh`, `docs/` ni los tests que ya existían.

**Tarea 2 (basura `.old_*`).** `tests/test_sin_basura.sh` es idéntico al del plan. El test en rojo dio `fallas=3`, como pedía el plan. Los cinco `.old_*` se borraron del repo en `1fb4c0e`. `.gitignore` tiene el comentario y la regla `/.old_*` al final, como se especificó. Después el test pasa en verde.

**Tarea 3 (CI y shellcheck).** `tests/test_ci_claude_free.sh` es idéntico al del plan, y el rojo dio `fallas=6`, que era lo esperado.
- **Directivas:** `bin/claude-free:106-111` tiene una directiva por cada `source`, con el comentario exacto.
- **Los dos `export` con sustitución de comando:** están separados en dos líneas, en `:144-145` (`node_dir`) y `:241-242` (`ANTHROPIC_BASE_URL`).
- **Workflow:** `.github/workflows/ci.yml` cambia solo en las dos líneas indicadas.
- **YAML:** el archivo carga sin errores (salida 0).
- **Tamaño del cambio:** el diff del lanzador (+8 −2) coincide con lo que pedía el plan, sin nada extra.

**Tarea 4 (la clave de OpenRouter no llega a la sesión).** `tests/test_claude_free_clave.sh` es idéntico al del plan, y el rojo dio `fallas=4`, como se esperaba.
- **`unset`:** el `export` de la clave ya no está. Justo después de `done < <(cs_free_entorno_ccr)` vienen el comentario exacto y `unset OPENROUTER_API_KEY`, en `:203-204`.
- **Arranque de CCR:** la clave se le pasa solo a CCR, en la línea de arranque (`:227`).
- **Ninguna otra vía:** `clave` queda como variable del script y no se exporta, así que `claude` no la hereda.
- **Catálogo de modelos:** la consulta manda la clave por stdin.
- **Token local:** a la sesión le llega el token local, no la clave de OpenRouter.

**Verificación final.**
- **Tests:** `tests/run.sh` terminó en `Todo verde.`
- **Shellcheck, sintaxis y gitleaks:** shellcheck con los flags del CI y `--norc` salió con 0. `bash -n` salió con 0. gitleaks 8.30.1 informó `no leaks found`.
- **Escáneres estáticos:** `red-team-fuzzer` dio 0 hallazgos sobre 17 archivos. `universal-pattern-detector` analizó 0 archivos, algo que el plan ya avisaba que pasaría; su verde no aporta nada.
- **Evidencia contrastada:** la salida coincide con lo esperado en cada paso y concuerda con el diff y con los tests leídos en el repo. El working tree está limpio.

**Seguridad.** No vi problemas de inyección, SSRF ni secretos en el código.
- **La clave sigue visible para el agente** mientras dura la sesión, por otras vías: `/proc/<pid de CCR>/environ` y el SQLite de CCR. El plan lo declara fuera de alcance; cerrarlo sigue pendiente de tu decisión.
- **Aviso al arrancar:** el mensaje solo dice «gratuito». No avisa que el proveedor puede usar los prompts. Eso también queda fuera de alcance y pendiente de tu decisión.
- **Token local débil, fuera de alcance:** en `lib/free.sh:311`, si `/dev/urandom` no existiera, el token local saldría de la hora y del PID, y sería predecible. No lo marco como cambio porque el plan prohíbe tocar `lib/free.sh`.

VEREDICTO: APROBADO
