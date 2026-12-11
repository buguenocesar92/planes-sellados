# Estado de la sesión calidad-mundial (dev-30 / dev-24) al pausar, 6-dic-2026

Pausa hasta el 10-dic por decisión de César, vía dev-8e: paran la Oleada 2 F y los borradores ola-2. No queda ningún
agente ni proceso propio corriendo.

## Cerrado
- **Deuda de tests de las 3 apps.**
  - Parqueadero: ya estaba verde.
  - Ferretería: #3 → develop (38e6e353) y release #4 → main (6a2cf595). Una unidad base por familia: una migración
    quita el índice `unidades_medida_unica_base`, la unidad derivada solo apunta a una base de su ferretería y se
    corrigió un bug latente del test de la bolsa.
  - Panadería: #3 → develop (06b9d3b1) y release #4 → main (8bcb1d52). Una receta sin ingredientes rinde 0.
  - main verde (3 de 3) en las dos. Constructor MiniMax, revisor Opus (autorizado por dev-8e), con decisiones de
    César vía CEREBRO.
- **Borradores ola-2 cerrados con comentario** (rama conservada): hefesto-laravel-shared #7 y
  hefesto-laravel-arcop-panel #7. acceso #10 ya estaba cerrado.

## Pendiente (tras la pausa)
- **Oleada 2 F, `tools/generar-artefactos-qa.mjs` (hefesto-scaffold).**
  - Plan completo **sin sellar** en `~/ai-worktrees/scaffold-artefactos-qa/.superpowers/minimax/generar-artefactos-qa/plan.md`
    (rama `feature/generar-artefactos-qa` desde origin/develop, sin commits).
  - El test de aceptación (11 pruebas) está en el plan, y `tests-del-plan.py` lo da por idéntico. En rojo hoy porque
    el generador no existe.
  - El sellado se cortó durante la crítica (DeepSeek dio 402; Opus no alcanzó a responder).
  - Para retomar: `ARQ_CRITICOS=copilot,deepseek,opus` con `COPILOT_CUENTA=buguenocesar92` y
    `COPILOT_ARQUITECTO_MODEL=auto`, sin envolver en flock; luego construye MiniMax y revisa MiniMax meticuloso.
  - Desvío deliberado: el guion de demo-engine va como `.demo.mjs` y no como `.demo.json`, porque demo-engine solo
    consume guiones ESM (docs/GUIONES.md).
- **Borradores ola-2 sin cerrar:**
  - infra-contabo #66, #67 y #71: cola de dev-71. No están superados: faltan 170 archivos en main.
  - mfa #14: espera a Codex (es auth).
  - ui #19 (listo, CI verde 2c4837c) y patron-oportuno #12: los decide César. ui #19 pide leer la nota de
    procedencia y titularidad.
  - ui #26: lo actualizó otra sesión.

## Notas
- No usar Gemini desde el arnés: se coló en la primera crítica del plan de ferretería, y sus 5 objeciones se
  incorporaron.
- La skill marca como zona sensible toda migración; MiniMax no puede aprobarlas.
- Worktrees de las apps que ya no uso: `~/ai-worktrees/ferreteria-unidad-familia` y `~/ai-worktrees/panaderia-receta-vacia`
  (sus ramas ya están fusionadas; se pueden podar).

## 6-dic tarde: specs de Calify (encargo de dev-8e, aprobado por César)
- calify-fit-api #70 (develop) y calify-fit #23 (base `feature/claude-integracion-20261121`, la rama del #10): solo docs,
  los fusiona dev-8e cuando César apruebe. **Pendiente:** cuando el #10 se fusione a main, `gh pr edit 23 --base main`
  y traer main por merge a `docs/claude-calify-health-connect`.
- Preguntas legales A8–A16 en `calify-puntos-abogado.md`. Worktrees: `~/ai-worktrees/calify-specs-salud-ia` y
  `~/ai-worktrees/calify-pwa-specs`.
- F retomado: 2.ª crítica de Opus (9 objeciones) aplicada al plan; resellado en curso (`sellar-4.log`).
- 6-dic, ~17:40: César aprobó las dos specs de Calify; sus decisiones están en #70 (82af0a7, CI 10/10) y #23 (c345171, CI 2/2). Las construye dev-2b.
- PAUSA hasta el jueves (dev-8e). F quedó sin sellar: falta aplicar la 8.ª pasada de Opus, que trae 7 objeciones. Detalle en
  `~/ai-worktrees/scaffold-artefactos-qa/.superpowers/minimax/generar-artefactos-qa/ESTADO.md`. Sin procesos propios.
