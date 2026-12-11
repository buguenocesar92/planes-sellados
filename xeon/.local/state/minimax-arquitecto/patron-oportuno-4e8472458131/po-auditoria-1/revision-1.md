### Revisión de la implementación de MiniMax frente al plan sellado (`po-auditoria-1`)

Se ha revisado en detalle la implementación realizada por MiniMax contrastando el diff ([diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/po-auditoria-1-25c8ca98e8d8/po-auditoria-1/diff.patch)), el historial de commits ([log.txt](file:///home/cesar/.local/state/minimax-arquitecto/po-auditoria-1-25c8ca98e8d8/po-auditoria-1/log.txt)), la lista de archivos ([archivos.txt](file:///home/cesar/.local/state/minimax-arquitecto/po-auditoria-1-25c8ca98e8d8/po-auditoria-1/archivos.txt)) y el registro de verificaciones ([verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/.superpowers/minimax/po-auditoria-1/verificacion.txt)) contra el plan sellado ([plan.md](file:///home/cesar/.local/state/minimax-arquitecto/po-auditoria-1-25c8ca98e8d8/po-auditoria-1/plan.md)).

---

#### 1. Cumplimiento de criterios de aceptación y corrección técnica

- **Tarea 1 (M-1 — Órdenes git en el top):**
  - En [revision.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/revision.py#L464) se fijó `g.top = str(top)` tras resolver `info.top`, unificando el marco de ejecución de `rev-parse`, `ls-tree` y `ls-files`. Los pathspecs y rutas devueltas quedan en el mismo marco relativo.
  - Se añadieron y pasaron los tests en [test_revision_base.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_revision_base.py#L627-L666) y [test_cli_revisar_arbol.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_cli_revisar_arbol.py#L183-L196).

- **Tarea 2 (B-1 — `core.worktree` hostil):**
  - Se implementó `worktree_coherente(directorio, top)` en [flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/flanco.py#L399-L412), verificando que `top` coincida con el directorio del `.git` más cercano (fail-closed puramente en filesystem, sin llamadas git adicionales).
  - En `info_git` ([flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/flanco.py#L430-L451)) se retorna `(None, "worktree_ajeno")` ante discrepancias tanto en ruta rápida como en HEAD sin nacer.
  - En [revision.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/revision.py#L450-L461) se traduce a `ErrorUso("fuera_de_raiz")` y se añadió guarda explícita de contención (`is_relative_to(top)`).
  - En [hook.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/hook.py#L195-L197) se anota como `omitido` con motivo `fuera_de_raiz` sin alterar `estado.EVENTOS`.
  - Tests añadidos en [test_git.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_git.py#L207-L235), [test_revision_base.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_revision_base.py#L668-L693), [test_hook.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_hook.py#L418-L424) y [test_cli_revisar_arbol.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_cli_revisar_arbol.py#L199-L207).

- **Tarea 3 (B-2 — Recorrido seguro por descriptores con `O_NOFOLLOW`):**
  - En [revision.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/revision.py#L111-L189) se definió `_abrir_dir` y se reescribió `recorrer` abriendo cada componente relativo a `fd_raiz` con `FLAGS_DIR` (`O_RDONLY | O_DIRECTORY | O_NOFOLLOW | O_CLOEXEC`). Cualquier enlace intermedio introducido por carrera da `OSError` y se descarta de forma segura. Se cierran todos los descriptores en bloques `finally`. MiniMax protegió además el `os.dup` inicial con `try/except OSError`.
  - Tests añadidos en [test_revision_todo.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_revision_todo.py#L224-L278), verificando que enlaces no filtren nombres y que no queden fds abiertos en `/proc/self/fd`.

- **Tarea 4 (B-3 — Manejo de carrera en `readlink`):**
  - En [revision.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/revision.py#L490-L499) se envolvió `os.readlink` en `try/except OSError`, marcando enlaces efímeros o desaparecidos como `omitido: "enlace"` en lugar de abortar con excepción no controlada.
  - Test añadido en [test_revision_base.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_revision_base.py#L695-L714).

- **Tarea 5 (I-1 — Bloqueo de protocolos con nombre en `argv_git`):**
  - En [flanco.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/src/patron_oportuno/flanco.py#L336-L358) se insertó la tupla `PROTOCOLOS_BLOQUEADOS` con opciones `-c protocol.<nombre>.allow=never`, ganando sobre la configuración del repositorio.
  - Tests actualizados y añadidos en [test_git.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_git.py#L86-L92) y [test_git.py](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/tests/test_git.py#L237-L248).

---

#### 2. Calidad de los tests y contrastación de verificaciones

- Cada tarea cuenta con su evidencia completa de TDD (rojo esperado con fallo controlado → implementación mínima → verde).
- Los tests evalúan comportamiento real: crean repositorios git temporales con subdirectorios, prueban subprocesos CLI reales, simulan carreras de filesystem mediante espías/monkeypatch y verifican estados y descriptores. No hay aserciones triviales ni falsos positivos.
- En la verificación final:
  - `uv pip install ... && pytest -q`: 614 passed (exit 0). Las fluctuaciones por carga externa en el benchmark de pared preexistente (`test_mil_niveles_if_foreach`) quedaron justificadas y resueltas con la corrida limpia registrada en [verificacion.txt](file:///home/cesar/.local/share/ai-worktrees/po-auditoria-1/.superpowers/minimax/po-auditoria-1/verificacion.txt#L635-L653).
  - `ruff check`: sin errores (exit 0).
  - `red-team-fuzzer`: 0 ALTO, 0 MEDIO (exit 0).
  - `universal-pattern-detector`: 0 ALTO, 0 MEDIO (exit 0).

---

#### 3. Seguridad y cambios fuera de alcance

- **Seguridad:** No hay inyecciones de comandos (se usa invocación por argv sin shell), IDOR, SSRF ni secretos expuestos en código. Los privilegios de git y el acceso al sistema de archivos quedan estrictamente confinados.
- **Alcance:**
  - El diff modifica exactamente los 8 archivos de código y tests planificados: `flanco.py`, `hook.py`, `revision.py`, `test_git.py`, `test_revision_base.py`, `test_revision_todo.py`, `test_hook.py` y `test_cli_revisar_arbol.py` (más los artefactos en `.superpowers/`).
  - Se respetaron los límites fuera de alcance: `cli.py`, `reglas.py`, extractores y `estado.EVENTOS` permanecieron inalterados.
  - Commits atómicos, en español, sin atribución a IA.

VEREDICTO: APROBADO
