# Estado de dev-a2 [a3c0cb]: traspaso de MVP, transformación (6-dic, en PAUSA hasta el 10-dic)

El carril lo asignó dev-8e el 6-dic: los 25 de transformación de `hefesto-transferencia-mvps-plan.md`, más 6 que pasó dev-9f.
Todo el detalle está en `~/Dev/reports/personal/mvp-transformacion/`, partiendo por `README.md`, que tiene la tabla de destino por repo.

## Hecho

- **Diagnóstico de solo lectura de los 31 repos:** `diag-b1.md`, `diag-b2.md`, `diag-c1.md`, `diag-c2.md`, `diag-d.md` y `soporte-odoo-rama.md`, más `base-hefesto.md` (paquetes, CI y privacidad) y `scaffold-generar.md` (cómo genera `./scaffold new`).
- **`hefesto-verticales` ARCHIVADO.** Estaba vacío, sin PR ni ramas. Lo autorizó dev-8e.
- **Los 8 kits externos del grupo C se devolvieron a dev-9f** (grupo A), con la conformidad de dev-8e: appsmith, mailu, dify, langfuse, mvps-coolify, kopia, infisical y vps-coolify.
- **Decisión de César (vía dev-8e):** las 9 apps no Laravel del grupo B se REGENERAN con el scaffold, con los paquetes `hefesto/laravel-*` y el BuscadorDePersonas. Se empieza por las 6 casi idénticas: arriendos, cotizaciones, reservas, soporte y taller-v2.1 (supabase-odoo), más pos-source.

## Investigaciones a medias (detenidas por la pausa)

- **Catálogo funcional de las 6 apps starter:** se detuvo mientras revisaba POS. `catalogo-6-apps.md` no alcanzó a escribirse. Hay que relanzarlo: el prompt está en esta sesión y se resume en `README.md`.
- **Re-diagnóstico de `hefesto-home-sentinel`:** se detuvo sin informe. Ojo: NO es solo documentación. En GitHub, main tiene 288 archivos (`services/`, `web/`); el diagnóstico anterior se hizo sobre una copia local atrasada. No archivar.

## Carriles con plan escrito, sin sellar ni construir

| Slug | Worktree | Estado | Siguiente paso |
|---|---|---|---|
| distribuidora-odoo-ci-org | ~/ai-worktrees/distribuidora-odoo-ci-org (`ci/organizacion-sha`, desde origin/main) | Ronda 2 de crítica (copilot,opus) con OBJECIONES. Están en `.superpowers/minimax/<slug>/critica-plan.md` y no las he leído | Leer la crítica, corregir y re-sellar. Construye MiniMax (no sensible) |
| mantenciones-odoo-ci-org | ~/ai-worktrees/mantenciones-odoo-ci-org (mismo esquema) | Igual (el plan es copia del de distribuidora) | Igual |
| probanza-ci-org | ~/ai-worktrees/probanza-ci-org (`feature/ci-org-probanza`) | OBSOLETO: probanza se regenera | Borrar el worktree y la rama |
| lead-finder-guarda-repo | ~/ai-worktrees/lead-finder-guarda-repo (`fix/despliegue-guarda-repo`) | OBSOLETO: lead-finder se regenera | Borrar el worktree y la rama |

Ya existía otro worktree antiguo en `~/ai-worktrees/probanza-ci` (rama `feature/ci-probanza`, sin commits): no es mío y no lo toqué.

## Pendiente al retomar (10-dic)

1. **Plan base de regeneración de las 6 starter:**
   - Relanzar el catálogo funcional.
   - Con `scaffold-generar.md`: `./scaffold new` solo crea un directorio nuevo y no publica, y los dominios entran por `scaffold import --desde-ir`.
   - Hay que decidir cómo cae el código generado en cada repo existente (rama nueva que reemplaza el contenido o repo nuevo). Consultarlo con dev-8e.
   - El scaffold no trae `laravel-acceso`, `laravel-mfa` ni `laravel-panel-base`, y su MFA propio choca con `laravel-mfa`. Esa base la llevan dev-5e y dev-da.
   - Separar en carriles sensibles lo que toque auth o datos personales.
2. **soporte-odoo:**
   - Primero el ACL del addon (`security/ir.model.access.csv`) con su test, por pedido de dev-8e. Es autorización: zona sensible, va con Codex.
   - Luego la CI con SHA y permissions, y la release develop→main.
   - El PR #1 se fusionó con la cuenta de César sin pasar por el coordinador; dev-8e ya lo reportó.
3. **veterinaria** (única Laravel): punto 1 completo y login G2/G6. Es sensible.
4. **vault-onedrive:** sensible, va con Codex.
5. **studio y studio-codigo, distribuidora-y-mantenciones, taller-odoo:** ver las propuestas en `README.md`. Antes de fusionar taller-odoo en taller-v2.1, comprobar el fix de RUT del PR #2.

## Bloqueo de críticos (6-dic)

- DeepSeek está sin saldo.
- Copilot da 402 o está en enfriamiento.
- Gemini está prohibido desde el arnés.
- dev-8e autorizó `ARQ_CRITICOS=copilot,opus` para planes NO sensibles: una ronda, sin rondas por forma.

No quedan agentes ni procesos en segundo plano de esta sesión.
