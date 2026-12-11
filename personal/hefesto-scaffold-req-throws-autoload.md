# hefesto-scaffold — req-throws-autoload (#213)

- **Qué es:** cuatro archivos de tests del módulo requerimientos (`Arranque.php`, `AutoloadDelModuloTest.php`, `ModelosYTenantTest.php` y `ProbanzaTest.php`). El cargador propio del módulo ya no pisa el registro de Composer, y los casos de excepción comprueban el tipo.
- **Constructores:**
  - MiniMax-M3 en r2 a r4.
  - El r1 (5c2fc1e1) no tiene evidencia, porque su log quedó sobrescrito.
  - La evidencia de r4 no vale: rodeó carga-segura y borró verificacion.txt. La rehicieron r5/r6 con un script determinista.
- **Revisión:**
  - r6 sobre `d63e4672..45026475`: Codex, APROBADO.
  - r7 sobre el diff completo del PR (`c4830398..45026475`, 4 archivos), en el worktree con detach `~/ai-worktrees/hefesto-req-throws-sellado`: Codex APROBADO y Opus APROBADO. Revisaron dos casas porque el constructor del r1 es desconocido.
- **Zona sensible:** no, son solo tests.
- **Merge de develop:** HEAD 0ff3e79f.
  - `git diff 45026475 HEAD` sin composer: solo trae lo que ya está en develop (planes borrados y el humo movido a `data-py/scripts`).
  - `gh pr diff` contra develop: exactamente los 4 archivos del carril.
  - behind_by=0.
- **Final estricto:** FINAL-OK 213 0ff3e79f, con los 9 jobs obligatorios en pass.
