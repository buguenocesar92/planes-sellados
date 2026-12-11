# Corrección de CVE: estado de esta continuación

El usuario confirmó que también quiere corregir los CVE. La tarea incluye cambios, pruebas, auditoría y revisión; un inventario limpio de un archivo no acredita todo el sistema desplegado.

| Frente | Estado comprobado | Condición de cierre |
|---|---|---|
| Dependencias de venta-puestos | Plan `venta-dependencias-20261026` sellado e incorporado a la cola activa | Instalar versiones compatibles, probar PDF/build/gRPC y auditorías completas sin críticos/altos; revisión final |
| Redis Discapacidad | Tres commits construidos; revisión pidió evidencia completa de suite; MiniMax está corrigiéndola | Pruebas completas con fallos de base identificados y aprobación final; despliegue depende de secreto real en SOPS |
| Redis Seguridad/Web y HIGH Licencias/RRHH | Planes sellados dentro de la cola de ocho frentes | Construcción y revisión, sin publicar ni desplegar automáticamente |
| PHP/upload_progress ferias-api | Corrección construida y PR #10 abierto hacia develop | Checks, integración autorizada y comprobar imagen efectiva antes de declarar desplegado |
| PHP/upload_progress scaffold y plataforma/personas | Se detectó falta de apagado explícito en la fuente inspeccionada; planes mínimos en preparación | Directiva Off en la configuración usada por la imagen y verificación efectiva de PHP |
| Dependencias de la rama MFA | Reauditoría PHP/Node en curso para concretar la actualización de sus locks | Corregir los advisories reales en worktree propio sin alterar la rama ajena; pruebas y revisión |
| Paramiko/network_discovery | Mitigación ya integrada; riesgo residual aceptado previamente por compatibilidad con ProCurve | Validación autorizada de equipos y migración compatible, sin ocultar el advisory |
| Node del host | Versiones por debajo de los mínimos del inventario; no se modificó el host | Plan concreto, aprobación de infraestructura y ventana para probar runners/herramientas |
| Python OCR/SIGDOM y cobertura de imágenes | Hay diferencias entre los manifiestos auditados y paquetes/entornos efectivos | Completar auditoría de las versiones reales; corregir hallazgos confirmados sin atribuir CVE a una ausencia de medición |

La ejecución se registra en `ejecucion.jsonl`. Los planes se construyen con MiniMax y sus subagentes dentro de la capacidad real del host. La segunda tanda de CVE se serializa con la primera; no se resellan planes ya ejecutados para borrar su diff.

Evidencia: `cve-runtimes-cobertura.md`, `network-discovery-objetivo.md`, los planes sellados de esta carpeta, `cola.json` y la revisión de Redis Discapacidad en su worktree. Los informes PHP/Node complementarios se incorporan cuando terminen sus consultas.

No se declara «todos los CVE corregidos» mientras queden auditorías, aprobaciones o despliegues por comprobar.
