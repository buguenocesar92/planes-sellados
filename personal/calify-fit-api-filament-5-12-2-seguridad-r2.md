# calify-fit-api: candado de Filament 5.12.2 (PR #54, 2-dic)

- PR #54 https://github.com/buguenocesar92/calify-fit-api/pull/54 → develop, head a60055c. Zona sensible.
- Qué: `tools/security/filament-seguro.sh` (+ test) falla si Filament baja de 5.12.1 o si composer audit lo marca; ronda 2 (Codex): falla cerrado ante composer.lock/composer.json ilegibles, packages no-array y error de PHP (sin process substitution que oculte el código), y una falla de autenticación de composer audit sale 2 sin copiar credenciales. Tarea 2: evidencia del merge #51 (assets idénticos al zip oficial 25/25, lock y revisión Codex del diff de #51 = APROBADO).
- Evidencia: el r2 quedó con un bloque abierto (corte de 10 min del Bash headless) → r3 con el mismo código (a60055c). El sellado del r3 borró `revision-51-codex.md` (calza con revision-*.md); se rehízo con el comando exacto del plan cuando Codex recuperó cuota (copia en dev64-herramientas/revision-51-codex-r3.md).
- Revisión final: APROBADO de **Claude Opus** (consultas.log 2026-12-02T07:46, Gemini en enfriamiento). Control manual OK. Ningún verde con «(0 assertions)».
- CI: el log del final lista los checks (9: 7 pass + 2 skipping), headRefOid = HEAD, MERGEABLE.
- Pendiente: merge (coordinador). Limpieza: ref-v5.12.2/ y su zip quedan en .superpowers (rm denegado antes).
