# Despliegue API ferias-api-graneros a producción, segunda tanda (7-nov)

Autorización explícita de César (7-nov), incluido AUTORIZAR_MAIN=1 para el merge a `main`.
Rama: `feature/claude-api-sincronizacion-20261107` (29 commits sobre develop 8e2c20d). Sin valores de .env, secretos, tokens ni datos personales en este registro.

| Hora | Paso | Resultado |
|---|---|---|
| 09:45 | inicio | informe anterior y runbook leídos; marcador de sesión ajena en el repo (api-formularios-admin, otra rama): se trabaja solo en este worktree |
| 09:50 | prerrequisito permisos | `permisos-admins.py --dry-run` (token renovado): 5 usuarios, roles devs/vendedor/alcalde (permisos fijos del contrato), **0 admins** sin permisos → nada que asignar |
| 09:46 | línea base | isla app-ferias en 85840a36 (frankenphp y worker healthy); .ultimo-sha-desplegado=85840a36; APLICAR_MIGRACIONES=false |
| 09:46 | 1. push + PR | push sin hallazgos del escáner de secretos (no hizo falta la rama limpia); PR #34 → develop |
| 09:48 | PAUSA | orden del arquitecto jefe: la revisión de seguridad halló 2 fallos medios (fail-open de tenant en InscripcionController::notificarAsignacion con feria inexistente; ConfiguracionFeriaController sin feriaDelTenant). Detenido antes de cualquier merge |
| 11:27 | reanudación | corrección `api-sincronizacion-tenant` aprobada (4d54fb7, 5ea9f0e); worktree limpio; marcador de sesión ajena (api-formularios-admin) visto, sin tocar |
| 11:27 | 1. push | 9310135..5ea9f0e, escáner de secretos sin hallazgos; PR #34 actualizada |
| 11:35 | 2. CI PR #34 | 4/4 en verde (gitleaks, Pint+Pest, Playwright E2E, Trivy), head 5ea9f0e, CLEAN |
| 11:36 | 2. merge #34 → develop | MERGED 14:35:59Z, oid 079c7eb6 |
| 11:37 | 3. PR develop→main | #35 abierta; migración nueva 2026_11_06_130000 (solo crea 2 tablas); FERIAS_ROLES_CONFIGURAR opcional con default, sin cambios en archivos de entorno |
| 11:46 | 3. CI PR #35 | 4/4 en verde, head 079c7eb6, CLEAN; línea base re-verificada: isla en 85840a36 healthy |
| 11:46 | 4. APLICAR_MIGRACIONES | `false` → `true` |
| 11:46 | 4. merge #35 → main | AUTORIZAR_MAIN=1, MERGED 14:46:24Z, oid `f54cb41cd8e124ac6fccfc33f76903bb67e79d8d` |
| 11:58 | 5. CI main | run 42383162512 success (f54cb41c); único run de Despliegue 42383799154 (workflow_run) |
| 11:59 | 5. Despliegue intento 1 | failure en «Construir la imagen»: connection reset by peer al exportar la caché de GitHub Actions (infraestructura); instalación skipped, producción intacta. Relanzado el mismo run (--failed, intento 2) |
| 12:08 | 5. Despliegue intento 2 | run 42383799154 success (construir + instalar); sigue siendo el único run de Despliegue de f54cb41c |
| 12:09 | 6. verificación | frankenphp y worker en `f54cb41cd8e124ac6fccfc33f76903bb67e79d8d` (healthy); `.ultimo-sha-desplegado` = f54cb41c; /up 200; migrate:status 0 pendientes, 2026_11_06_130000 (contenido de feria) Ran en el lote 6; GET /api/v1/ferias 200; `ferias:formulario-inscritos Bn1qSWPiSiHbYQ6pD5TQ` sale 0 (Total 0, Confirmadas 0); logs de los últimos 10 min sin error/exception en ambos contenedores |
| 12:10 | 7. APLICAR_MIGRACIONES | `true` → `false` (comprobado) |

## Resultado
Release 2 de la API en producción: PR #34 → develop (079c7eb6), PR #35 → main (f54cb41c). Sin rollback. Rollback disponible a la imagen 85840a36 según runbook §6.1 (la migración nueva solo crea tablas).

## Pendientes
- Prueba del aviso de asignación por el camino legacy (operador).
- Despliegue del front con permisos granulares (vp-permisos-granulares) sigue aparte.

## Estado exacto al pausar (histórico, 09:48)
- Rama `feature/claude-api-sincronizacion-20261107` publicada en origin (head 9310135).
- PR #34 → develop: **OPEN, sin mergear**. CI: gitleaks pass; Pint+Pest, Playwright E2E y Trivy pendientes al pausar.
- Sin PR develop→main abierta. No se hizo merge a main.
- `APLICAR_MIGRACIONES=false` (sin tocar).
- Producción sin cambios: isla app-ferias en 85840a36 (healthy).
- Para retomar: corregir los 2 fallos en la rama (push actualiza la PR #34), CI verde, y seguir desde el paso 2 (merge a develop).
