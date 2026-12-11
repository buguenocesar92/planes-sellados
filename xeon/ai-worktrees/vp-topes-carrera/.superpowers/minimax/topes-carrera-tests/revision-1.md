Revisión contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/vp-topes-carrera-59e4d7272a36/topes-carrera-tests/plan.md):

- **Alcance y archivos modificados**: Solo se modificaron [adminGuardarSectores.test.js](file:///home/cesar/ai-worktrees/vp-topes-carrera/app/functions/tests/integracion/adminGuardarSectores.test.js#L7-L26) y [plantillas.test.js](file:///home/cesar/ai-worktrees/vp-topes-carrera/app/functions/tests/integracion/plantillas.test.js#L8-L70), sin cambios fuera de alcance ni modificaciones en `src/` u otros tests.
- **Cumplimiento de criterios**:
  - En [adminGuardarSectores.test.js](file:///home/cesar/ai-worktrees/vp-topes-carrera/app/functions/tests/integracion/adminGuardarSectores.test.js#L7-L26) se importa `topesSector`, se extrae la constante `SECTORES` y se siembra `topes_sector: topesSector(SECTORES)` en `FERIA`, manteniendo intactas las demás aserciones.
  - En [plantillas.test.js](file:///home/cesar/ai-worktrees/vp-topes-carrera/app/functions/tests/integracion/plantillas.test.js#L67-L70) se importa `topesSector`, se desestructura `{ topes_sector: mapa, ...resto } = nueva`, se verifica que `resto` no tenga claves fuera de `CLAVES_FERIA` y que, si `mapa !== undefined`, coincida con `topesSector(nueva.sectores)`.
- **Commit y verificaciones**: El commit `6f3c3fd89e26024a89e4f2ff3ea17a76baca1897` lleva el mensaje exacto requerido. En [verificacion.txt](file:///home/cesar/ai-worktrees/vp-topes-carrera/.superpowers/minimax/topes-carrera-tests/verificacion.txt) constan las 3 corridas de `test:funciones` de la Tarea 1 (`exit=0`, 31 archivos unitarios / 437 tests y 20 archivos de integración / 224 tests en cada una) más la verificación final (`test:funciones`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, todas con `exit=0` y 0 hallazgos ALTO/MEDIO).
- **Seguridad**: Sin problemas de seguridad ni secretos expuestos.

VEREDICTO: APROBADO
