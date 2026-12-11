# Despliegue API ferias-api-graneros a producción (7-nov)

Autorización explícita de César (7-nov), incluido AUTORIZAR_MAIN=1 para el merge de la PR #33.
Sin valores de .env, secretos, tokens ni datos personales en este registro.

| Hora | Paso | Resultado |
|---|---|---|
| 03:58:40 | inicio | runbook y memorias leídos |
| 03:59:08 | línea base | isla app-ferias corre `a9dd9a8aaa5bab654ebb6693240a62ac866bd4ee` (frankenphp y worker healthy); `.ultimo-sha-desplegado` = a9dd9a8; sin marcador de sesión en el repo; APLICAR_MIGRACIONES=false |
| 03:59:08 | 1. checks PR #33 | head develop 8e2c20dd; esperando CI (gitleaks pass; Pint+Pest, Playwright, Trivy en cola) |
| 04:07:39 | 1. checks PR #33 | 4/4 en verde (gitleaks, Trivy, Pint+Pest, Playwright E2E); head 8e2c20dd; mergeStateStatus CLEAN |
| 04:07:45 | 2. archivos de entorno | respaldos `.bak-20261107` de ambos (app-ferias:app-ferias, 600); 4 claves fijadas en ambos con conteo 1 e igualdad comprobada; FIREBASE_PROJECT_ID, FIREBASE_PROJECT_NUMBER y FERIAS_CORS_ORIGENES presentes (conteo 1 en ambos) |
| 04:07:46 | 3. APLICAR_MIGRACIONES | valor anterior `false` → `true` |
| 04:07:54 | 4. merge PR #33 | MERGED 07:07:49Z, oid `85840a36d5f03bb5d3d730f202663d2421c725c3` |
| 04:18:26 | 5. CI main | run 42349961781 success (85840a36); un único run de Despliegue: 42350698530 (workflow_run) |
| 04:25:43 | 5. Despliegue | run 42350698530 success (construir + instalar), único run |
| 04:25:43 | 6. verificación | frankenphp y worker en `85840a36d5f03bb5d3d730f202663d2421c725c3` (healthy); `.ultimo-sha-desplegado` = 85840a36; /up 200; migrate:status 0 pendientes, 2026_11_06_120000 (firebase_identities) y 120001 (personal_access_tokens) Ran; GET /api/v1/ferias 200 con 20 elementos en data (hay meta: puede estar paginado); logs últimos 30 min sin error/exception en ambos contenedores |
| 04:25:44 | 7. APLICAR_MIGRACIONES | `true` → `false` |
| 04:26:10 | 8. formulario | `ferias:formulario-crear "Formulario temporal" --abrir` → ID `Bn1qSWPiSiHbYQ6pD5TQ`, ruta `/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ`; `formulario-estado` sin opción exige --abrir/--cerrar, con --abrir (idempotente) → abierto; `formulario-inscritos` → Total 0, Confirmadas 0; https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ responde 200 (solo HTTP; no se probó el envío) |

## Pendientes
- Hotfix del front (runbook §6.2) aún no desplegado: el envío real del formulario en el navegador queda sin probar.
- Respaldos `.env.bak-20261107` y `.env.host.bak-20261107` en /srv/app-ferias/app (600): conservarlos para rollback y borrarlos tras estabilizar.
- Prueba del aviso de asignación por el camino legacy (runbook §6.1, último punto) la tiene que hacer un operador.
