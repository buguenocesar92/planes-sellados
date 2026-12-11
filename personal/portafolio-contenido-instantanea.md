# portafolio · contenido-instantanea — aprobado (29-nov-2026)

- **Rama:** `feature/contenido-instantanea` (worktree `~/ai-worktrees/portafolio-contenido-instantanea`), local, sin
  push ni PR. Base `d4e0a7e`, cabeza `822a6ee`.
- **Qué hace:** el sitio deja de consultar un backend por HTTP en el build. Lee una instantánea de contenido desde
  un directorio (`CONTENIDO_DIR`), verifica su firma Ed25519 y los hashes, valida con Zod, renderiza el Markdown
  sin dejar pasar HTML crudo ni esquemas peligrosos, y entrega los casos a las páginas existentes. `cms.ts`
  eliminado. Única ruta nueva: `/en/cases/<slug>/`, con el mismo diseño.
- **Falla cerrado:** con `CONTENIDO_DIR`, cualquier error aborta el build; con `CONTENIDO_EXIGIR=1` no hay respaldo
  en Markdown.
- **Roles:** arquitecto Fable 5.2; constructor MiniMax (cuenta principal), 2 rondas; revisó Claude (ronda 1 Fable,
  ronda 2 Sonnet incremental) porque Codex y Copilot no tenían cuota y Antigravity no tenía sesión. El plan se
  selló sin crítica externa (DeepSeek lo descartó por un falso positivo de su detector de secretos).
- **Evidencia:** 47 tests en verde (corridos también por el arquitecto tras la aprobación); 9 verificaciones del
  plan y escáneres en `verificacion.txt`; veredicto en `revision-2.md`.
- **Errores del plan que encontró el constructor:** regla bilingüe contradictoria con el test (`resumen` admite
  ambos nulos) y uso de `$TMPDIR`, que no existe en su entorno.
- **Pendiente:**
  - El contrato no rechaza slugs duplicados en `casos` (plan posterior).
  - Falta la clave pública real (`config/contenido-clave-publica.pem`), que llega con el backend.
  - La descarga desde R2, la compuerta contra instantáneas antiguas y el workflow de despliegue van en el plan
    del backend.
  - No se ha hecho `/code-review` de cierre de rama ni push: esperan a que César valide el spec.
