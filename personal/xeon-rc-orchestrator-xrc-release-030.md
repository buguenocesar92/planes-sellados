# xeon-rc-orchestrator — carril xrc-release-030 (cierre)

**Qué es.** Revisión del release v0.3.0 de `buguenocesar92/xeon-rc-orchestrator` (develop → main, PR #7),
que ya estaba fusionado en `main` (26b8078) cuando se reabrió este carril.

**Veredicto.** APROBADO. Estado sellado: ronda 4, revisor `codex`, `revision-4.md` con
`VEREDICTO: APROBADO` (`~/.local/state/minimax-arquitecto/xrc-release-030-460a262bd810/xrc-release-030/`).
La release completa ya la había revisado Opus en la ronda 1 y Codex en la ronda 2; el carril `xrc-release-030-r2`
(entrada 0.3.0 del CHANGELOG) lo aprobó Opus el 10-dic.

**Qué se cambió en este carril** (2 commits locales, sin push/PR/merge; anclados en la rama local
`fix/xrc-git-limite-nul`):

- `5b68bc4` **Formatea con ruff src/ y tests/** — el plan exige `ruff format --check .` en la verificación
  final y fallaba con 26 archivos sin formatear (deuda anterior a la base `69497aa`, comprobado archivo por
  archivo). Sin cambio de comportamiento.
- `451cdd1` **La guarda de .git rechaza un archivo mayor que el limite** — `_gitdir_permitido` solo leía los
  primeros 4096 bytes: un `.git` con la primera línea válida y un NUL (o bytes inválidos) **después** del
  límite pasaba la validación y el panel se aceptaba como si el `.git` fuera válido. Ahora se rechaza lo que
  excede `LIMITE_GIT` y se valida la lectura completa. Dos pruebas nuevas (rojo primero: `2 failed`).

**Evidencia** (`verificacion.txt`, solo anexar): comando literal del plan (`pytest` completo con `-rs`,
`ruff check`, `ruff format --check`, `bash -n`, `shellcheck`) → `424 passed`, `64 files already formatted`,
exit=0. Escáneres: `red-team-fuzzer .` → 0 alto/0 medio (exit 0); `universal-pattern-detector --with-semgrep .`
→ exit 0 (solo BAJO, smells).

**Pendiente para César.**
1. Los dos commits están **solo en local**: no hubo push, PR ni merge (regla del encargo). El fix de seguridad
   no está publicado.
2. El remoto tiene `v0.1.0` y `v0.2.0` pero **no `v0.3.0`**, aunque `main` ya tiene el merge del release.
3. La base sellada (`base.txt`) se movió de `69497aa` a `2d27447` a las 04:56 por un proceso externo a este
   carril (no por este carril: el `plan.md` quedó intacto). Efecto: las rondas 3 y 4 juzgaron solo los dos
   commits nuevos y la zona sensible `deploy/` dejó de aparecer en el diff (por eso la aprobación final quedó
   en vez de provisional). La release completa ya estaba cubierta por Opus (ronda 1) y Codex (ronda 2).
4. Sin CI en GitHub (Actions sin facturación y runner del Xeon apagado): la evidencia es la suite local.
