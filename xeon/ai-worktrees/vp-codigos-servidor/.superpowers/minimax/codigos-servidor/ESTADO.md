# ESTADO — plan `codigos-servidor` cerrado (2026-12-06)

- Las 4 tareas del plan están implementadas, commiteadas y verificadas:
  - `f5809d59` — fusión de `graneros/develop` (revocación de sesión y guardias) con los 5 conflictos resueltos.
  - `96cbdb96` — `emitirCodigoAutorizacion` rechaza la sesión revocada (guardia `exigirSesionVigente`).
  - `f8302b8` — el panel muestra el mensaje del servidor (`no_autorizado`, `sin_permiso`, `sin_nombre`, `validacion`).
  - La Tarea 4 (reglas) no cambió código: se comprobó que `codigos_autorizacion` sigue con `allow create: if false`.
- Evidencia: 27 bloques en `verificacion.txt`, todos en verde; el espejo fuera del repo es byte a byte igual.
  La compuerta de entrega (`comprobar-entrega.sh`) sale 0, sin motivos.
- Suites: reglas 98 archivos / 1300 tests; `app/functions` 39 / 568; `app` 574 / 6292; escáneres 0 ALTO y 0 MEDIO.
- Sin verificar: `npm --prefix app run test:funciones` (integración con emuladores) — requiere push/PR; pendiente
  antes de mergear.
- Pendiente del carril (fuera de esta tarea): revisión del arquitecto, push, PR que reemplaza a #119 y `ci-github`.
  El despliegue lo decide César, fuera del horario de feria.
- Nota de esta corrida: el bloque de la Tarea 4 que había quedado interrumpido (marca `inicio` sin `fin`) se retiró
  con una nota y se repitió el mismo comando completo, que quedó registrado con su código de salida real.
