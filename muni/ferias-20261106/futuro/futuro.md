# Ferias de Graneros — Lo que viene

Documento para autoridades y funcionarios municipales · Municipalidad de Graneros · actualizado el 7 de noviembre de 2026 (noche)

Este documento explica, en lenguaje no técnico, qué ya está en producción (o se despliega esta noche), qué viene en la fase 2, qué queda para el futuro (Webpay) y qué decisión de plataforma se tomó. No contiene datos personales ni credenciales. Las fases no llevan fechas comprometidas.

## 1. Ya en producción: noviembre 2026

Lo siguiente está en producción o se despliega esta noche (noviembre 2026):

- **Formulario sin feria asignable después**: se abre una inscripción sin feria y se vincula a una feria más tarde, con **campos dinámicos**.
- **Matriz final de tres columnas con versiones**: Residentes La Compañía, Residentes Graneros y Público General. Cada cambio se carga como una versión que queda registrada. La procedencia «Otra Comuna» equivale a Público General.
- **Permisos granulares con motivo**: cada administrador recibe solo los permisos que necesita; las acciones sensibles piden un motivo.
- **Plantillas y sectores**: crear una feria copiando otra o una plantilla guardada; catálogo de sectores ordenable.
- **Reportes y bitácora**: reportes por sector, día, procedencia y estado de pago, con exportación minimizada (RUT parcial); la bitácora registra quién hizo qué y cuándo.
- **Cloud Functions en el plan Blaze** para las escrituras administrativas: revisan quién es la persona y su permiso, validan los datos y dejan registro de auditoría.
- **API Laravel sincronizada (tercera entrega)**, incluidos los formularios sin feria. El modo estricto por municipio sigue apagado.

<!--DIAGRAMA:hoy-->

## 2. Fase 2 (próxima)

1. **Doble factor obligatorio** para los operadores, con código por **SMS solo a números de Chile (+56)**. Primero se enrola a cada persona y recién después se exige.
2. **Venta validada en el servidor**: precio, cupo y permisos se comprueban antes de guardar.
3. **Modo estricto por municipio**, que se enciende después del respaldo de tenant.
4. **Interruptor de usuarios en servidor**: los cambios de usuarios pasan solo por las funciones.

### Costos a vigilar

- Blaze es de **pago por uso**: se paga lo que se consume sobre las cuotas gratuitas de Google.
- **SMS a Chile**: según la página oficial de precios de Identity Platform, USD 0,03 por mensaje y los primeros 10 SMS de cada día no se cobran. La cifra se obtuvo el 7 de noviembre de 2026 por búsqueda sobre esa página (no se leyó la tabla directamente); conviene reconfirmarla.
- Se recomiendan **alertas de presupuesto** con un monto mensual definido por la Municipalidad y avisos a varias personas. Las alertas avisan, pero no cortan el servicio: conviene designar quién revisa el gasto cada mes.
- Tarifas generales: firebase.google.com/pricing.

## 3. Futuro: Webpay (Transbank)

La meta es que el feriante pueda **pagar su puesto en línea** con Webpay Plus y que el pago quede conciliado con la venta. Existe un **sandbox en el sistema `feria-graneros`**, pero **no hay producción**.

<!--DIAGRAMA:webpay-->

### Qué hay en el sandbox

- Creación y confirmación de transacciones idempotentes (no se cobra dos veces).
- Consulta de estado y reembolsos totales o parciales, también idempotentes.
- Estados inciertos: si Transbank no responde, el pago queda «desconocido» y se concilia después, sin repetir la operación a ciegas.
- Auditoría sin secretos.

### Qué falta

1. **Credenciales** de Transbank en el gestor de secretos (nunca en el código).
2. **URL pública** con HTTPS a la que Transbank devuelve al feriante.
3. **Pruebas completas con Transbank**: crear, confirmar, consultar y reembolsar; simular un corte de conexión; verificar el abandono del pago.
4. Paso a producción solo por configuración, tras revisar resultados.

### Por qué nunca se marca pagado desde el navegador

El navegador se puede manipular: alguien podría fingir que volvió de Webpay con el pago aprobado. Por eso el sistema **solo considera pagada una venta cuando el servidor consulta a Transbank y este lo confirma**.

## 4. Decisión de plataforma

**Supabase: evaluada y descartada. Seguimos en Firebase Blaze.** No hay migración de base de datos prevista.

El autocompletado de direcciones con Google Maps sigue siendo una mejora **opcional** que requiere facturación activa en Google Cloud. Por la **Ley 21.719**, la dirección es un dato personal: antes de activarlo hay que definir la base de licitud, informarlo en el aviso de privacidad, enviar solo el texto de la dirección (nunca RUT, nombre ni teléfono), permitir escribirla a mano y revisar con Jurídica la transferencia a un proveedor extranjero.

## 5. Cumplimiento

- **Ley 21.719 (protección de datos personales)**: minimización (RUT parcial en pantallas y exportaciones), base de licitud documentada, sin datos personales en bitácoras ni registros técnicos, pseudonimización antes de usar servicios externos y trazabilidad de cada acción.
- **Decreto N.º 1/2015 SEGPRES**: accesibilidad W3C; se aplica WCAG 2.2 nivel AA (contraste, teclado completo, foco visible, errores explicados en texto, menos movimiento).
- **Seguridad**: permisos específicos revisados en el servidor, comprobación de la aplicación (App Check), secretos fuera del código y pagos confirmados solo por el servidor. El doble factor obligatorio llega en la fase 2.

## 6. Línea de tiempo sugerida

Sin fechas comprometidas: cada paso empieza cuando el anterior se verificó.

<!--DIAGRAMA:fases-->

**Ahora — noviembre 2026**: lo descrito en la sección 1, en producción o desplegándose esta noche.

**Fase 2**: doble factor obligatorio (SMS +56) tras enrolar a los operadores; venta validada en servidor; modo estricto por municipio tras el respaldo de tenant; interruptor de usuarios en servidor; alertas de presupuesto y responsable del gasto.

**Futuro**: Webpay a producción (credenciales, URL pública, pruebas con Transbank) y, opcionalmente, autocompletado con Google Maps si hay facturación y visto bueno jurídico.

## Fuentes internas

ADR-001 (backend con funciones); RUNBOOK de despliegue; informe de la tercera entrega de la API (7-nov); procedimiento de despliegue del front; checklist de activación de Blaze. Precios: cloud.google.com/identity-platform/pricing y firebase.google.com/pricing.
