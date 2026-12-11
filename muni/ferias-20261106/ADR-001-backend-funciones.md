# ADR-001 — Todo validado en backend con Cloud Functions (Blaze)

Fecha: 2026-11-06 · Estado: aceptada (César: «todo validado en backend, pensando en que ya tenemos el plan Blaze»)

## Contexto
- Frontend `muni-graneros/venta-puestos` (Astro 5 + React 19 + Firebase 12), proyecto Firebase `ferias-graneros`.
- Hoy muchas escrituras de configuración las hace el navegador directo a Firestore y las protegen solo las Rules,
  que ya superan el presupuesto de 1.000 expresiones en el camino de venta.
- Ya existe el patrón construido en el slug `vp-venta-servidor`: `app/functions/` (Node 22, firebase-functions v2,
  región `southamerica-west1`), núcleo puro testeable + handler transaccional, copia verificada por sha256 de módulos
  puros de `app/src/lib` en `app/functions/compartido/`, despliegue opcional por `vars.DEPLOY_FUNCTIONS`.
- Blaze aún NO está activo (billingEnabled=false, verificado 6-nov). Todo se construye y prueba en emulador; se publica
  al activar la facturación.

## Decisión
1. **Toda escritura administrativa o de negocio** nueva (configuración de ferias, sectores y puestos, plantillas,
   permisos, equivalencias de procedencia, textos y plantillas de correo, formularios, exportaciones) pasa por una
   **función callable** `admin<Accion>` o `<dominio><Accion>`. El navegador no escribe esos documentos.
2. Cada función: `enforceAppCheck: true`; auth obligatoria; MFA (`firebase.sign_in_second_factor`) exigida por
   parámetro `EXIGIR_MFA` (defecto true); relee `usuarios/{uid}` (activo, rol, permisos, tenant, ferias asignadas);
   autoriza por **permiso explícito** (no solo rol); valida la entrada con un **validador puro compartido**
   (mismo módulo que usa la UI para mostrar errores, copiado con hash a `functions/compartido/`); escribe en
   **transacción** con su **auditoría** en `historial` (sin PII) en el mismo commit; idempotencia por clave cuando la
   operación pueda reintentarse; errores `HttpsError` con `details.codigo` y mensajes en español.
3. **Rules**: lectura según rol y tenant; **escritura denegada al cliente** para los documentos que gestiona una
   función (corte temprano y barato en expresiones). Nada de reglas largas nuevas.
4. **UI**: cada pantalla nueva llama a la función mediante un cliente único (`app/src/lib/funcionesCliente.js` o el
   existente `ventaServidorCliente.js` generalizado). Bandera de build `PUBLIC_FUNCIONES_ACTIVAS=true` habilita las
   pantallas; sin ella se muestran deshabilitadas con el texto «Disponible al activar el plan Blaze».
5. **Pruebas**: unitarias del núcleo puro (vitest), integración en emulador (functions+firestore+auth) con config
   temporal fuera del repo y `flock /tmp/claude-1000/emulador-ferias.lock`, reglas que confirman el bloqueo de escritura
   del cliente, y E2E de la pantalla con el emulador cuando aplique.
6. **Accesibilidad y diseño**: WCAG 2.2 AA (contraste, foco, teclado, Esc, 24×24, prefers-reduced-motion, errores en
   texto). Mismo lenguaje visual del panel actual.
7. **Datos personales (Ley 21.719)**: minimización, RUT parcial en vistas y exportaciones, sin PII en logs ni
   historial, base de licitud documentada para cada dato nuevo.

## Consecuencias
- Las Rules dejan de crecer; la lógica vive en código testeable.
- Hasta activar Blaze, las pantallas nuevas quedan visibles pero deshabilitadas; el hosting y las reglas actuales
  siguen funcionando.
- Supabase futuro: el núcleo puro y los contratos de las funciones son portables (Edge Functions / Laravel).
