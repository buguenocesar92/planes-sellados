# venta-puestos — release del 7-dic (sesión del Fiscalizador + piel muni-ui + alcance desde el 27-nov)

- Producción: main 2998cb52 (PR #196). Antes: d7d629d8 (27-nov).
- PR: #191 (sesión del Fiscalizador: 23:59 America/Santiago, cierre remoto con bitácora), #192 (piel muni-ui en /verificar/) y los 20 PR del alcance (venta-puestos-release-alcance.md).
- Revisión de otra casa: Gemini (agy2, `--model gemini-4-neon-high`). #192 APROBADO. #191 APROBADO tras r2 (carga del rol) y r3 (visibilitychange en document). Dos revisiones previas con agy2 resultaron hechas por Claude Opus (modelo por defecto de la cuenta) y se invalidaron.
- CI de GitHub: 13/13 en #191, #192 y #196.
- Despliegue:
  - run 47748236857: hosting y reglas OK; functions con 403 ActAs.
  - run 47806027764 y run 47810110840: el mismo error ActAs.
  - César otorgó roles/iam.serviceAccountUser sobre ferias-graneros@appspot.
  - run 47813457640: functions actualizadas y creadas (adminAgregarPuestoExtra, adminEliminarFeria); solo falló el paso del job de Cloud Scheduler.
  - run 47817367775: success, todo «No changes detected» y «Deploy complete!».
- Verificación en producción (sin credenciales):
  - adminAgregarPuestoExtra, adminEliminarFeria y adminGuardarUsuario responden 401 UNAUTHENTICATED, es decir, existen; una función inexistente da 404.
  - /verificar/ sirve Fiscalizacion.*.js con la piel muni-ui y la vigilancia de visibilitychange.
- No verificado: el flujo autenticado real (cerrar sesiones desde el panel, tope de las 23:59 en un teléfono del inspector).
- Pendientes menores (revisión Gemini): idempotencia de cerrarSesiones con la misma clave, user-not-found en marcarSesionValidaDesde, doble clic sin ref en el botón, marca vieja de inactividad sin red, aserciones de PII en los tests.
