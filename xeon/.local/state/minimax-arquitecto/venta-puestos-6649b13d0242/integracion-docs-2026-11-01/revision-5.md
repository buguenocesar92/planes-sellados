Revisión completa. Contrasté el diff con el plan, con la revisión anterior y con la salida de verificación, y leí de forma independiente los trece archivos de `docs/` para confirmar que no quedan referencias a reCAPTCHA v3.

**Cumplimiento del plan**

- **Tarea 1.** `docs/deploy-produccion.md` cambia el título de la sección 3, la fila de tipo de clave, elimina la prohibición de Enterprise, reescribe 3.1 y 3.2 e incluye el párrafo exacto "no se registra una clave secreta". El proveedor se cita como `ReCaptchaEnterpriseProvider` sin números de línea. `gh secret set PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` se mantiene y las instrucciones de `FIREBASE_SERVICE_ACCOUNT` no se tocan. `docs/ci-y-despliegue.md` y `docs/hardening-2026-10-27.md` reciben los reemplazos pedidos. El test `app/tests/unit/appCheckDocumentation.test.js` es idéntico al del plan.
- **Tarea 2.** La subsección "Probar el formulario localmente" deja explícito el puerto 4321, los emuladores existentes, la CSP productiva sin `localhost` ni `127.0.0.1` y que la prueba va por Astro Dev. El test `app/tests/unit/localFormCspDocumentation.test.js` es idéntico al del plan. Confirmé en `app/firebase.json` que el bloque `/inscripcion/**` no contiene orígenes locales y que los nueve `localhost` restantes están en rutas autenticadas, sin cambios.
- **Tarea 3.** Solo cambian los cinco archivos previstos, en dos commits convencionales. `app/.env.example`, `.worktrees/` y `app/firebase.json` quedan fuera del diff.

**Verificación.** La salida muestra rojo antes y verde después para ambos tests, la suite unitaria completa en verde, el chequeo textual de `docs/` en OK, `git diff --check` limpio y `app/firebase.json` sin cambios. Los conteos coinciden con los tests del diff. La línea `✓ tests/unit/... (2 tests)` de la salida esperada no aparece porque el reporter por defecto de Vitest 5 omite el detalle de archivos aprobados en modo no interactivo; las líneas de resumen sí coinciden. Mi búsqueda independiente coincide con el resultado de MiniMax: ningún documento de `docs/` conserva `ReCaptchaV3Provider` ni "reCAPTCHA v3".

**Seguridad y alcance.** Solo documentación y tests de lectura de archivos con rutas fijas. No hay valores de secretos, inyección, IDOR ni SSRF. No se modificó código de producción, CI ni Hosting.

**Revisión anterior.** La ronda 4 no dejó ítems pendientes, así que no hay nada que marcar como repetido.

**Observación no bloqueante.** El paso 1 de la sección 5 de `docs/ci-y-despliegue.md` sigue diciendo "consola de Google Cloud → App Check", redacción heredada que el plan no pidió cambiar. App Check vive en la consola de Firebase y la site key Enterprise se crea en la consola de reCAPTCHA de Google Cloud. Vale la pena corregirlo en una tarea posterior.

VEREDICTO: APROBADO
