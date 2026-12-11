# plataforma-graneros — plat-rollback-limpieza (4-dic-2026)

Integrado en develop: PR #147 → merge 5c91a0bb (tareas 1 y 2). Sin release ni despliegue.

- Tarea 1 (f000a92): `volver_atras` de imagen-registro-accesos/imagen-escaneo-archivos usa `--pull missing` (patrón atencionvecino).
- Tarea 2 (0b4f195): limpieza-ghcr.yml elige /orgs o /users por tipo de dueño; sin `schedule:` (solo workflow_dispatch; borrar requiere autorización de César).
- Tarea 3 (77e1daa, nombre de imagen de monitoreo en minúsculas): aprobada, en la rama `bugfix/rollback-limpieza-ghcr` (#146 cerrado). Espera el carril de vulnerabilidades de uptime-kuma: la compuerta Trivy de imagen-monitoreo.yml falla desde el 29-nov (1 CRITICAL + 23 HIGH con arreglo).

Proceso: plan sellado tras 4 rondas de crítica (último sellado con ARQ_CRITICA_PLAN=0 por decisión del coordinador); construyó Codex (commits del arquitecto: el sandbox no escribe el índice del worktree); revisó Opus (Copilot sin acceso a muni), APROBADO. CI: ci-github.sh 12/12 verdes en 0b4f195.

Verificado en CI: bats en bats/bats:1.11.0 (62/65 ok según rama), Pest de LimpiezaGhcrTest y WorkflowVuelveAtrasTest pasados, no saltados.

No probado: que `--pull missing` gane a `pull_policy: always` en una vuelta atrás real (solo ayuda de Compose v5.8.0).

Pendiente: limpieza-ghcr no se ejecuta hasta que César lo autorice; monitoreo: publicar imagen bajo la organización, visibilidad del paquete, digest de la isla y compose (tras resolver Trivy).
