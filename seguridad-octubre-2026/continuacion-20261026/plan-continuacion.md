# Continuación de la campaña, 26 de octubre de 2026

Objetivo autorizado: completar los planes de arquitectura pendientes y encargar las correcciones a MiniMax con sus subagentes. Preservar el trabajo en curso, revisar las implementaciones y continuar la publicación autorizada del rescate antes de Strix sobre venta-puestos. No se autoriza desplegar Control de Acceso por inferencia.

## Estado comprobado

- Los procesos del host confirman tres construcciones heredadas: Redis Discapacidad, HIGH Licencias y redacción del rescate. El aviso `unrecognized_model` es del cliente: no acredita fallo de la API. Ya hay cambios de Redis y el commit de redacción `5ef90f794fed31c0f41e7f7eed3bc02c33196c0c`.
- Redis Seguridad y Web, y HIGH RRHH, tienen planes sellados y esperan sus colas originales. Seguridad usa `.worktrees/redis-clave-seg`; `.worktrees/redis-clave-seguridad` es un directorio común, no un worktree.
- ferias-api PR [#10](https://github.com/muni-graneros/ferias-api-graneros/pull/10) está abierto hacia develop; sus checks estaban en cola en la comprobación. No está integrado ni desplegado por este trabajo.
- ferias-api sí tiene dos escaneos Strix con Claude: el segundo identificó tres MEDIUM. Venta-puestos todavía no tiene escaneo completado.

## Orden y límites

1. Conservar las colas anteriores. No relanzar sus workers ni modificar sus planes sellados en plena construcción.
2. Preparar planes separados de los tres MEDIUM de ferias-api y de las dependencias de venta-puestos; crear worktrees exclusivos desde referencias remotas actualizadas y sellarlos con la skill.
3. Encargar los planes a una única cola de continuación con bloqueo propio. Esperar a las colas heredadas y exigir al menos 14 GiB disponibles. Un constructor MiniMax a la vez; sus subagentes trabajan dentro del plan con archivos disjuntos. Un solo escritor de manifests/lockfiles y de cada git-common-dir.
4. Revisar también las cinco construcciones heredadas. Repetir los CAMBIOS dentro de las rondas de la skill. Un error o revisión sin proveedor queda registrado; una aprobación provisional no habilita publicación.
5. Revisar el commit de redacción del rescate cuando termine su worker. Solo con aprobación final y verificaciones completas: publicar tag y rama por push normal, abrir PR a main sin fusionarlo y ejecutar Strix sobre el worktree saneado, no sobre el checkout principal que aún contiene el rescate.

La cola de continuación no hace push, merge, despliegue, migraciones, cambios de secretos ni avisos externos. El orquestador conserva el control de las publicaciones que el usuario ya autorizó. Los despliegues Redis requieren previamente contraseñas reales en SOPS según el plan original; no provisionarlas por inferencia.

## Frentes nuevos

- `ferias-api-medios-plan.md`: cerrar escalada mediante gestión delegada de usuarios/roles, dejar de persistir el identificador literal en accesos fallidos y construir URLs de recuperación firmadas con el origen canónico antes de firmar. Probar los flujos reales y conservar administración legítima, auditoría mínima y validez de firma.
- `venta-puestos-dependencias-plan.md`: corregir advisories npm con versiones compatibles verificadas, conservar Hosting estático y flujos PDF. No mezclar el PR draft de hardening ni tocar Node del host, CI, rescate o allowlists.
- `network-discovery-objetivo.md`: no duplicar mitigación integrada. Hay riesgo SHA-1 residual aceptado por compatibilidad con ProCurve. Paramiko 5 sí elimina SHA-1; migrar depende de comprobar los equipos reales. Las 45 pruebas existentes pertinentes pasan; no acreditan runtime desplegado ni compatibilidad física.

## Restauración de Seguridad

La restauración solicitada del pin se completó por el mecanismo de aprobación: `git apply` terminó con salida 0. El archivo local vuelve a `be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6`, idéntico al escáner auténtico. Las fuentes Git, el parche validado y el rechazo automático anterior `[Security Weaken]` están conservados en `seguridad-pin-evidencia.md`. No se desactivó ningún hook. La restauración es local, sin commit, como la modificación recuperada.

## Petición de cobertura CVE confirmada por el usuario

El usuario volvió a pedir expresamente la corrección de CVE durante esta continuación. La cobertura comprende PHP, Python y Node del inventario, no solo los hallazgos de Strix. Los informes `cve-php-cobertura.md`, `cve-node-cobertura.md` y `cve-runtimes-cobertura.md` contrastan pendientes contra los refs actuales. Una ausencia de parche, un riesgo aceptado previo o una migración pendiente no se etiquetan como corregidos.

La cola de ocho frentes ya está lanzada (PID registrado en `cola-proceso.json`) y espera a los constructores heredados y memoria disponible. Venta-puestos PR #7 ya está publicado; el tag conserva un bloqueo específico del hook de ramas. Se solicitó la excepción humana solo para ese tag y se mantiene pendiente. Strix no se lanza contra el checkout principal ni antes de resolver la publicación prevista.

## Evidencia de ejecución

- `cola.json`: worktrees, ramas y slugs exactos de la continuación.
- `ejecucion.jsonl`: transiciones y códigos de salida, sin valores de secretos.
- Logs independientes por tarea/etapa. No sobrescribir los logs anteriores.
- Planes sellados y revisiones originales permanecen en el estado externo de la skill. No resellar tareas ya construidas para vaciar su diff.

No se considera cerrado un frente por tener proceso vivo, plan sellado, PR abierto o tests aún pendientes. El cierre requiere la verificación y revisión que le correspondan.
