# Traspaso de MVP: transformación (dev-a2 [a3c0cb], 6-dic)

Carril asignado por dev-8e: los 25 de transformación (grupos B y C de
`~/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`), más 6 repos que dev-9f pasó desde el grupo A.
Los diagnósticos están en esta carpeta: `diag-b1.md`, `diag-b2.md`, `diag-c1.md`, `diag-c2.md`, `diag-d.md` y
`base-hefesto.md`. Son de solo lectura, medidos sobre origin el 6-dic.

## Hallazgo que cambia el plan

- **De las 10 apps «propias» del grupo B, solo `hefesto-app-veterinaria` es Laravel.**
  - Lead-finder es Python/FastAPI.
  - Probanza es Node puro.
  - Vault es Python con Authelia.
  - Arriendos, cotizaciones, reservas, soporte, taller-v2.1 y pos son el mismo starter Next/vinext.
- El punto 1 del criterio de cierre (paquetes `hefesto/laravel-*`) y el `BuscadorDePersonas` no se pueden aplicar tal cual. **Decisión de César:** se exigen igual, lo que implica regenerar, o se redefinen para las apps no Laravel (por ejemplo OIDC y un contrato HTTP `comoSeBusca`).
- **El grupo C no es «sin código»:** 8 de sus 15 son kits de software externo, que corresponden al grupo A de dev-9f.
  - appsmith, correo-mailu, ia-aplicada-dify, observabilidad-ia-langfuse, mvps-coolify (el orquestador de los 54 kits), respaldo-kopia, secretos-infisical y vps-administrado-coolify.

## Destino por repo (propuesta)

| Repo | Propuesta | ¿Sensible? |
|---|---|---|
| hefesto-lead-finder (local `-coolify`) | Transformar como servicio Python: guarda de repo en el despliegue, WCAG/marca y despliegue verificado | La guarda no; la privacidad sí |
| hefesto-probanza | Transformar: CI, Dockerfile, guarda de acceso, Ley 21.719 en LIMITES, tema y merge develop→main | CI y Dockerfile no; guarda y privacidad sí |
| hefesto-app-veterinaria | Transformar la API Laravel (paquetes, login G2/G6, privacidad, despliegue) y rehacer la web Nuxt/Vue (stack vetado): pantallas nuevas con parada de César | Casi todo es sensible (auth) |
| arriendos / cotizaciones-supabase-odoo | Unificar con reservas, soporte y taller-v2.1 en un producto parametrizado; archivar los sobrantes | Auth sí |
| reservas / soporte / taller-v2.1-supabase-odoo | Lo mismo: 129 de 158 rutas son idénticas | Auth sí |
| hefesto-vault-onedrive-api-2fa-v3 | Transformar acotado (CI, digest de imágenes, hardening) o archivar si no hay cliente | Sí: espera a Codex el 10-dic |
| hefesto-pos-source | Dejar archivado; regenerar el POS en el scaffold cuando toque | No |
| arriendos-odoo / cotizaciones-odoo | Fusionar sus docs en su par `*-supabase-odoo`; sus PR #1 (de dev-2c traductor) quedan sin objeto | No |
| hefesto-home-sentinel | NO archivar: main tiene 288 archivos (`services/`, `web/`). El diagnóstico anterior se hizo sobre una copia local atrasada; ver `diag-home-sentinel.md` | Por ver |
| hefesto-soporte-odoo | Publicar la rama local `feature/soporte-odoo-integracion-20261206`, 24 commits sin publicar (¿de quién?) | Por ver |
| soporte-odoo-docs / -extract / -impl | Son worktrees de soporte-odoo: quitarlos tras publicar | No |
| hefesto-verticales | ARCHIVADO el 6-dic: estaba vacío, sin PR ni ramas | No |
| appsmith, mailu, dify, langfuse, mvps-coolify, kopia, infisical, vps-coolify | Devolver al grupo A (dev-9f) | No |
| hefesto-studio | Transformar: fijar acciones por SHA, permissions y guarda de repo | No |
| hefesto-studio-codigo | Fusionar en studio: es un subconjunto (1.931 blobs idénticos) | No |
| distribuidora-odoo / mantenciones-odoo | Transformar: tenants Odoo 19; `permissions` en `tests.yml`, SHA y guarda | No |
| distribuidora-y-mantenciones | Archivar: fuente Next del dataset, alojada en chatgpt.site | No |
| taller-odoo (Odoo 18) | Fusionar en taller-v2.1; antes, comprobar que v2.1 tiene el fix de RUT del PR #2 | Por ver |

Los 8 kits externos se devolvieron a dev-9f el 6-dic (con confirmación de dev-8e).

## Carriles en marcha

| Slug | Repo | Estado |
|---|---|---|
| probanza-ci-org | hefesto-probanza | Plan escrito; sin sellar: no hay crítico de otra casa |
| lead-finder-guarda-repo | hefesto-lead-finder | Plan escrito; sin sellar: no hay crítico de otra casa |

## Bloqueos

- **Crítica de planes (6-dic 14:40):**
  - DeepSeek no tiene saldo.
  - Copilot está en enfriamiento desde las 14:17; el 4-dic tuvo un 402 mensual.
  - Gemini no se puede usar desde el arnés (rompe la sesión de César).
  - Opus es la misma casa que el arquitecto.
  - Por la regla del 3-dic no se sella con `ARQ_CRITICA_PLAN=0`.
