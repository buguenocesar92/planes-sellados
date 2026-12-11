# Despliegue API ferias-api-graneros a producción, tercera entrega (7-nov)

Autorización explícita de César (7-nov), incluido AUTORIZAR_MAIN=1 para el merge a `main`.
Contenido: develop @ 1e6c27c4 = PRs #36 (formularios-admin), #37 (FERIAS_TENANT_ESTRICTO, apagado), #38 (endurecimiento H2–H5), #39 (contrato de permisos).
Sin valores de .env, secretos, tokens ni datos personales en este registro.

| Hora | Paso | Resultado |
|---|---|---|
| 19:40 | inicio | informes 1 y 2, runbook, prerrequisitos y memorias leídos; `sesion estado`: sin marcador en el repo |
| 19:41 | línea base | isla app-ferias en f54cb41c (frankenphp y worker healthy, 8 h); `.ultimo-sha-desplegado` = f54cb41c; /up 200; APLICAR_MIGRACIONES=false |
| 19:41 | 1. prerrequisitos | `git diff origin/main..origin/develop --stat`: 52 archivos (+10164/−2472); **sin migraciones**, sin cambios en workflows, Docker ni composer → APLICAR_MIGRACIONES se deja en `false`. Única variable nueva: `FERIAS_TENANT_ESTRICTO` (en `.env.example` comentada, `config/ferias.php` default `false`). La lectura de los archivos de entorno la bloquea el hook (correcto): se comprueba por efecto tras el deploy |
| 19:43 | 2. PR develop→main | #40 abierta (head 1e6c27c4) |
| 19:52 | 2. CI PR #40 | 4/4 en verde: gitleaks (run 42421944063), Pint+Pest, Playwright E2E, Trivy (run 42421944045); CLEAN |
| 19:53 | 2. merge #40 → main | AUTORIZAR_MAIN=1, `--merge` sin `--delete-branch`; MERGED 22:53:05Z, oid `1ff8316874f323895b3acd62255c098b6a473b45` |
| 20:06 | 3. CI main | CI run 42422683355 success, Secretos run 42422683352 success (1ff83168) |
| 20:06 | 3. Despliegue | run 42423339914 (workflow_run) success, intento 1; único run de Despliegue de 1ff83168 |
| 20:07 | 3. verificación isla | frankenphp y worker en `1ff8316874f323895b3acd62255c098b6a473b45` (healthy); `.ultimo-sha-desplegado` = 1ff83168; `migrate:status --pending` → "No pending migrations"; `config('ferias.tenant_estricto')` = `false` (efecto: modo estricto apagado); `route:list --path=api/v1/formularios` → 9 rutas; `ferias:formulario-inscritos Bn1qSWPiSiHbYQ6pD5TQ` → Total 0, Confirmadas 0; logs de 15 min sin error/exception en ambos contenedores |
| 20:07 | 3. humo HTTP | /up 200; GET /api/v1/ferias 200 con 20 elementos (igual que antes: las ferias sin tenant siguen saliendo, otro efecto de estricto apagado); `/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ` en el front 200 |
| 20:07 | 3. endpoints nuevos sin token | GET /api/v1/formularios, /destinos, /{id}, /{id}/inscritos, /{id}/vinculacion → **401**; POST /api/v1/formularios, /{id}/estado, /{id}/configuracion, /{id}/vinculacion → **401**. Ningún 404/500 |
| — | 4. tag/release | No se crea: las entregas 1 y 2 no crearon tag ni release y el repo no tiene ninguno (`gh release list` vacío). Se sigue el mismo procedimiento |
| — | 5. sincronizar develop | No se hace: las entregas 1 y 2 no sincronizaron develop con main (main sigue sin ser ancestro de develop; solo difiere en los commits de merge) |

## Resultado
Release 3 de la API en producción: PR #40 → main (1ff83168), deploy run 42423339914. Sin rollback.
APLICAR_MIGRACIONES no se tocó (false todo el tiempo). Rollback: `gh workflow run desplegar.yml --ref main` sobre f54cb41c o revert de la PR #40 (runbook §6.1); no hay cambios de esquema.

## Pendientes
- Probar los endpoints de formularios con un token Sanctum real (habilidad `ferias:formularios` + permiso `gestion_ferias`) desde el panel: solo se verificó el rechazo sin token.
- Encender FERIAS_TENANT_ESTRICTO solo tras el backfill del tenant y el preflight `--estricto` en verde (deuda registrada en el runbook).
