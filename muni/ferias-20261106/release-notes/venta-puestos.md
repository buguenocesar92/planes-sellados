# Notas de versión: Venta de Puestos (ferias de Graneros)

**Borrador del 7-nov-2026. No publicado.** Repo `muni-graneros/venta-puestos`. Ramas: `hotfix/claude-formulario-forasteros-20261106` (desde `main`), `feature/minimax-integracion-origin-main-2026-11-05` (desde `main`), `feature/claude-auth-exchange-20261106`, `feature/claude-venta-servidor-20261106` y `feature/claude-reglas-certificacion-20261106` (desde `9201592`).

---

## Para funcionarios

### Nuevo
- **Inscripción pública solo para personas de fuera de Graneros.** El ciudadano elige su comuna de una lista oficial de 346 comunas. La búsqueda no distingue tildes ni la "ñ". Si escribe Graneros, el formulario lo explica y no lo deja inscribirse.
- **Gestión de ferias por pestañas.** Las ferias se separan en Activas e Inactivas, con búsqueda y paginación.
- **Feria activa y formulario abierto son dos interruptores distintos.** Desactivar una feria cierra su formulario público en la misma operación.
- **Matriz de precios por feria.** El precio sale solo del rubro, la procedencia y el puesto. Cada cambio de tarifa queda como versión en el Historial. Un puesto sin precio no se puede vender.
- **Agenda de pago por feria.** Cada venta hereda la fecha de pago programada.
- **Sesión que se cuida sola.** Se cierra por inactividad (2 horas por defecto). Cada 5 minutos confirma que la cuenta siga activa; si el administrador la desactiva, la sesión se cierra.
- **Segundo factor por SMS para operadores (MFA).** Está preparado y apagado. Se activa cuando se cumplan los pasos de la sección "Se activa con Blaze".
- **Venta validada en el servidor.** Preparada detrás de una marca por feria (`ventaServidor`). Mientras esté apagada, la venta sigue igual que hoy.

### Cambios
- La pregunta "¿Local o de otra comuna?" desaparece del formulario público. Ahora se pide la comuna. La procedencia la fija el servidor como "Otra Comuna" y el ciudadano no la elige.
- El formulario público lee sus opciones (campos opcionales, preguntas, ventana de fechas y cupo) desde la configuración de la feria.
- Las acciones delicadas (corregir, anular, agregar o quitar puestos) siguen pidiendo código de autorización a administradores y vendedores, como antes.

### Seguridad
- **Aislamiento por municipio en las reglas de datos.** Cada operador solo lee y escribe ferias y ventas de su municipio. Las reglas tienen un chequeo previo a publicarse que revisa los datos existentes.
- **Cerrar sesión siempre cierra la sesión.** Aunque falle el registro de auditoría, el cierre se completa.
- **Token de la API en memoria.** Se pide al iniciar sesión con MFA, no se guarda en el navegador y se revoca al cerrar sesión.
- **La comuna se valida contra una lista local, sin servicios externos.** Así no se envía el texto que escribe la persona a otro servicio.
- **Revelar el RUT completo exige motivo y deja registro** en el Historial (ya existía; se mantiene).

### Requiere configuración
Ver el detalle técnico. Resumen en orden:
1. **Antes de nada:** completar la habilitación del backend de Firebase (sección técnica, B1 a B3) y el respaldo de permisos de los administradores actuales. Sin eso, los administradores pierden botones y avisos.
2. **Hotfix del formulario (urgente, lunes 9-nov):** se publica primero. Solo reglas y formulario, sin las funciones nuevas.
3. **Venta por servidor, MFA y permisos finos:** cada uno se enciende por separado y con su verificación. No se activan en el mismo despliegue.
4. **No publicar** las reglas de la rama de integración mientras no pasen sus 877 pruebas (hoy fallan 83).

### Se activa con Blaze
- **Estado verificado el 7-nov:** el proyecto `ferias-graneros` ya tiene facturación habilitada (plan Blaze). Lo que falta es lo siguiente:
  - **Venta validada en el servidor:** necesita las APIs de funciones en la nube habilitadas, una cuenta de despliegue con permisos y la función `registrarVenta` publicada. Mientras ninguna feria tenga `ventaServidor` encendido, la función no recibe tráfico.
  - **Segundo factor por SMS:** necesita actualizar la autenticación a Identity Platform (no tiene vuelta atrás), limitar los SMS solo a Chile y habilitar MFA con números de prueba antes de los usuarios reales.
  - **Alerta de presupuesto:** la crea quien administra la cuenta de facturación. Sugerido: USD 20 al mes, con avisos al 50 %, 90 % y 100 %. Un presupuesto avisa pero no corta el gasto.
- **Costos esperados:** hasta 50.000 usuarios activos por mes es gratis. Un SMS a Chile cuesta USD 0,03 (los primeros diez por día no se cobran). El riesgo real es el abuso por SMS, y por eso se limita a Chile.

---

## Detalle técnico

### Nuevo
- `feat(inscripcion)`: lista oficial de comunas (CUT SUBDERE) con búsqueda sin tildes; combobox accesible con lista local; validación exige comuna oficial; se elimina la pregunta de procedencia. Commits `d220771`, `f9e83a7`, `13aabea`, `a5e5488`.
- `feat(inscripcion)`: el formulario lee la configuración del espejo con el mismo contrato que la API (`9e93359`), valida avisos según opcionales, preguntas, comunas y cupo (`e8cb10d`) y muestra la ventana de inscripción (`f1f6937`).
- `feat(matriz)`: versiones tarifarias inmutables (`25caa53`); matriz dinámica con validación de matriz oficial (`ba4ebb7`, `f73bbc0`).
- `feat(auth)`: cliente `apiAuth` con intercambio Sanctum en memoria, activable con `PUBLIC_API_AUTH_MODO` (`5898b92`); enrolamiento SMS autoservicio y exigencia efectiva con modo Sanctum (`48da85e`); pantalla de inscripción SMS (`f36e118`).
- `feat(funciones)`: `registrarVenta` como callable con transacción, idempotencia y auditoría (`007095a`); núcleo puro de la venta en servidor (`bed4b1f`); venta por servidor detrás de `ventaServidor` y `PUBLIC_VENTAS_SERVIDOR` (`985e53b`, `512cf80`, `794592b`).
- `feat(panel)`: pestañas Activas/Inactivas (`3.1` del catálogo).

### Cambios
- Sesión: cierre por inactividad y revalidación cada 5 minutos (`AuthGuard`). Límite absoluto de duración **no** existe en el panel; lo impone el servidor (token de 480 min, MFA con antigüedad máxima de 720 min).
- `fix(precios)`: una venta no se guarda con un puesto sin precio (`f73bbc0`); una venta no mezcla sectores (`a9533fb`).
- `fix(inscripcion)`: el error de comuna se lee por encima de la lista abierta (`e72599e`); la comuna rechazada se explica aunque la API no traiga errores por campo (`d031a60`); la ventana acepta fechas de Firestore (`3d3683f`).
- Pendiente de cableado: los permisos finos del administrador se guardan, pero las pantallas de puestos y ferias solo miran el rol (catálogo, punto 4).

### Seguridad
- Aislamiento por tenant en lecturas y escrituras de reglas (`9e0b2c1`), con listado y borrado de ferias limitados (`178027f`) y costo de la expresión reducido (`d6abb8d`). Límite conocido: el presupuesto de expresiones de reglas (`4546db5`).
- `fix(auth)`: logout garantizado aunque falle la auditoría (`087d0ef`); el token no cambia de identidad ni revive una sesión cerrada (`d77ba46`); una respuesta antigua del intercambio no borra la caché del token nuevo (`bafda58`).
- `fix(auth)`: logout revoca Sanctum (`b541231`). `ci(deploy)`: preflight de datos bloqueante antes de publicar reglas con aislamiento por tenant (`993714c`).
- `fix(funciones)`: `registrarVenta` exige `ventaServidor` true dentro de la transacción (`794592b`).
- `feat(mfa)`: MFA operativa bajo bandera opt-in (`760471d`).
- `feat(inscripcion)`: sin servicios externos para comunas (`f9e83a7`).
- Riesgo abierto (no bloqueante): `operaciones_venta` no tiene TTL ni límite de frecuencia por operador, y no hay `consumeAppCheckToken` (`docs/venta-servidor.md`, pendiente).

### Requiere configuración

**Variables de la app pública (build del front):**
- `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY`: debe ser la clave registrada en App Check. **No verificado**: se confirma en el navegador después del despliegue.
- `PUBLIC_API_AUTH_MODO`: modo de autenticación contra la API (`5898b92`). Activar solo cuando la API esté lista (ver notas de la API).
- `PUBLIC_EXIGIR_MFA_OPERADORES`: encender solo después de habilitar MFA en Firebase y tener operadores enrolados.
- `PUBLIC_VENTAS_SERVIDOR`: nueva; no existe hoy en el repo. Encender solo para pruebas.
- `PUBLIC_AUTH_IDLE_TIMEOUT_MS`: opcional; por defecto 2 horas, mínimo 5 minutos.

**Variables de repositorio (GitHub):**
- `DEPLOY_FIREBASE=true`: ya existe (solo para despliegues manuales de `main`).
- `DEPLOY_FUNCTIONS`: nueva; no existe hoy. Ponerla en `false` hasta tener la función lista.
- `PUBLIC_VENTAS_SERVIDOR`: ver arriba.

**Migraciones:** ninguna en este repo (las reglas de Firestore y el front no tienen migración de base de datos).

**Pasos del runbook (`/home/cesar/Dev/reports/muni/ferias-20261106/RUNBOOK-DESPLIEGUE.md`):**
- **B1, B2 (César):** habilitar en GCP `cloudfunctions`, `run`, `cloudbuild`, `artifactregistry`, `eventarc`, `compute` e `iam`. Crear una cuenta de despliegue dedicada (`gh-deploy-ferias`) con sus roles, en vez de usar `firebase-adminsdk-fbsvc` (tiene tres claves vivas). Guardar solo esa clave en el secreto `FIREBASE_SERVICE_ACCOUNT`.
- **B3:** crear las variables `DEPLOY_FUNCTIONS` y `PUBLIC_VENTAS_SERVIDOR` (ver arriba).
- **B4:** agregar `tenantId = municipio-graneros` a los 5 documentos de `usuarios` en Firestore. Sin esto, la API rechaza a los 5 operadores una vez definida `FERIAS_TENANT_ID`.
- **B7:** alerta de presupuesto (la crea quien administra la facturación).
- **B9/B10:** PR del hotfix a `main` y merge con `AUTORIZAR_MAIN=1` del owner; luego deploy manual (`gh workflow run ci-cd.yml --ref main`).
- **§6.4 Función:** política de limpieza de Artifact Registry (`functions:artifacts:setpolicy`), luego `DEPLOY_FUNCTIONS=true` y un despliegue manual.
- **§6.5 MFA:** actualizar a Identity Platform (irreversible); política SMS `allowlistOnly` con `CL`; `mfa.state = ENABLED` con `PHONE_SMS`; TOTP opcional; enrolamiento de los 10 usuarios; verificar `accounts:query`.
- **§6.6:** `FERIAS_LEGACY_FIREBASE_AUTH=false` en la API; luego `PUBLIC_VENTAS_SERVIDOR=true`; probar en una feria de prueba con `ventaServidor: true`; después, feria por feria.
- **Antes del despliegue:** asignar en `usuarios/{uid}.permisos` los permisos que hoy usa cada administrador (el preflight debe quedar en verde).
- **Dominio:** App Check solo funciona desde `ferias.municipalidadgraneros.cl`. Desde `*.web.app` y `*.firebaseapp.com` la función responde `no_autorizado`.

**Verificaciones y rollback:** ver las secciones 6.2 a 6.6 del runbook. Rollback del front: Hosting, release anterior. Rollback de la venta por servidor: `ventaServidor: false` en la feria (sin redeploy).

### Se activa con Blaze (técnico)
- Facturación ya habilitada (`billingEnabled: true`, verificado el 7-nov). La cuenta de owner del proyecto no tiene permisos para administrar la cuenta de facturación; el presupuesto lo crea quien sí los tenga.
- `registrarVenta`: función v2 callable en `southamerica-west1`, `maxInstances: 10`, parámetro `VENTAS_EXIGIR_MFA` (default `true`). Requiere Cloud Run, Cloud Build y Artifact Registry habilitados.
- MFA SMS: requiere Identity Platform (`subtype: IDENTITY_PLATFORM`; hoy es `FIREBASE_AUTH`), región SMS `CL`, y `emailVerification` (hoy 1 de 10 usuarios no verificado).
- Costos según la documentación de Identity Platform consultada el 7-nov: MAU de 0 a 50.000 gratis; SMS a Chile USD 0,03; primeros diez SMS diarios sin cobro.

### Fuera de alcance de esta versión
- Venta validada en servidor **activa** para ferias reales: no. Solo pruebas, con la marca apagada por defecto.
- MFA **exigida** para todos los operadores: no. Está preparada.
- Pantalla de inscripción con autocompletado de comunas en el hotfix: el catálogo funcional dice que no está integrada, pero el hotfix ya trae el combobox (`f9e83a7`). Confirmar en la prueba del navegador antes de grabar.
