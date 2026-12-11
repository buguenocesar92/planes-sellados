> **Borrador — no usar sin revisión de abogado.**
> Redactado el 2026-09-30. No es asesoría legal.
> **Pregunta abierta para César:** qué persona jurídica presta el servicio (¿KraftDo SpA u otra?). Aquí se escribe `[ENCARGADO]`. Los datos de identificación se completan recién cuando se decida.

# Términos de servicio — Hefesto (Plataforma y Estudio)

**Prestador:** `[RAZÓN SOCIAL]`, RUT `[RUT]`, domicilio `[DOMICILIO]`, contacto `[CORREO DE CONTACTO]` (en adelante, "`[ENCARGADO]`" o "nosotros").
**Cliente:** la persona natural o jurídica que se registra y acepta estos términos.
Versión: `[VERSIÓN]` · Vigencia desde: `[FECHA]`.

## 1. Qué ofrecemos
**1.1 Hefesto Plataforma.** Suscripción mensual a un conjunto de sistemas (bundle) alojado y operado por nosotros para el Cliente, según el plan **Básico, Intermedio o Premium** y el pack por rubro elegido. Los sistemas incluidos en cada plan y sus límites se publican en `[URL DEL DETALLE DE PLANES]` y forman parte de estos términos. La Plataforma se provisiona de forma automática tras el registro.
**1.2 Hefesto Estudio.** Proyectos por encargo (MVP, sistema a medida, paquetes de personalización como landing, sitio, tienda o branding). **No se provisionan automáticamente:** cada proyecto se revisa y se confirma su alcance con el Cliente antes de aceptarlo (cláusula 5).
**1.3** Son servicios distintos: el mes de prueba, la suspensión y el borrado de la cláusula 4 aplican solo a la Plataforma.

## 2. Cuenta
2.1 El Cliente declara que los datos de registro son verdaderos y que tiene facultades para contratar. Debe verificar su correo antes de activar el pago.
2.2 El Cliente responde por las credenciales de sus usuarios y debe avisarnos sin demora si sospecha un acceso no autorizado.
2.3 Podemos rechazar o cerrar registros que parezcan automatizados o abusivos.

## 3. Mes de prueba, precio y cobro (Plataforma)
3.1 **Prueba de 1 mes.** El Cliente ingresa un medio de pago a través de Flow.cl; el primer cobro se agenda para el día 30 de la prueba. Si cancela antes, no se cobra y el sistema se hiberna (no se borra de inmediato; ver cláusula 4).
3.2 Si no cancela, se cobra automáticamente el plan elegido y se renueva cada mes hasta que cancele. Precios, moneda e impuestos: `[PRECIOS E IVA]`.
3.3 **No almacenamos datos de tarjeta:** los procesa Flow.cl.
3.4 **Cobro fallido.** Avisaremos por correo con un enlace para actualizar el medio de pago. Hay una gracia de `[3 A 5]` días; vencida, **suspendemos** el servicio (sin borrar datos). Si se regulariza el pago, se reactiva.
3.5 Cambios de plan y reembolsos de suscripción: `[POLÍTICA DE CAMBIO DE PLAN Y REEMBOLSO]`.

## 4. Suspensión, cancelación, exportación y borrado
4.1 El Cliente puede cancelar cuando quiera desde `[LUGAR DE CANCELACIÓN]`. Al cancelar, el servicio se **suspende de inmediato**.
4.2 **Ventana de exportación.** Durante la suspensión el Cliente puede descargar una exportación completa de sus datos (bases de datos y archivos). Enviaremos recordatorios a `[DÍAS DE RECORDATORIO]`.
4.3 **Retiro y borrado permanente.** Contado desde la cancelación: hasta el **día 30** el Cliente puede exportar sus datos o reactivar el servicio; el **día 60**, si no volvió, guardamos una copia cifrada de sus datos fuera del servidor y eliminamos el sistema y sus datos del servidor; el **día 120** eliminamos de forma definitiva esa copia cifrada. Si el Cliente vuelve entre el día 30 y el 60, recupera su sistema con sus datos y se le cobra solo desde que vuelve.
> ⚠ Nota interna: calendario 30/60/120 por decisión de César del 1-dic-2026 (retransmitida por el coordinador; reemplaza la DECISIÓN C1 de `../DECISIONES-PARA-CESAR.md`), igual para cancelación voluntaria y por falta de pago (en mora, el día 0 es el vencimiento de la factura impaga: suspensión al día 10, cancelación al día 30). Cambiarlo también en el contrato de encargo §10, el RAT §5 y los workflows de n8n. **Borrador: no se publica sin el visto bueno de César y la revisión del abogado.**
4.4 **Respaldos.** Al ejecutar el borrado se **eliminan también los respaldos** del Cliente (incluidos los de Cloudflare R2), de modo que después del día 60 solo queda la copia cifrada del punto 4.3, y después del día 120 no queda ninguna. `[Nota interna: el diseño ya incluye la purga (paso `backups.purge` del workflow d: `restic forget --prune` del repositorio del tenant y borrado de la exportación); falta verificarla cuando esté construida.]`
4.5 Podemos conservar lo que la ley nos obligue (p. ej. documentos tributarios propios de la facturación al Cliente; plazo `[PLAZO TRIBUTARIO]`).
4.6 Hibernación de pruebas sin uso: si en el mes de prueba no hay ingreso ni conversión, hibernamos el sistema; los datos se borran el **día 31** contado desde el fin de la prueba, con aviso previo al correo de la cuenta `[decisión de César del 1-dic-2026: las pruebas mantienen el plazo corto, con aviso]`.

## 5. Proyectos de Estudio
5.1 El Cliente envía un formulario de alcance. El proyecto **no queda aceptado** hasta que lo confirmemos por escrito.
5.2 Se cobra un **anticipo del 50%** `[CONFIRMAR CON EL DOCUMENTO DE PRECIOS]` que reserva el cupo y dispara la revisión. El saldo se paga según `[CONDICIONES DE SALDO]`.
5.3 Si **declinamos** el proyecto, **reembolsamos el anticipo** completo vía Flow.cl y lo notificamos.
5.4 Entrega, cambios de alcance, plazos y garantías: `[CONDICIONES DEL PROYECTO / COTIZACIÓN]`.

## 6. Uso aceptable
El Cliente no puede usar el servicio para: contenido o actividades ilegales; vulnerar derechos de terceros; enviar spam o mensajes masivos no solicitados, **incluidas plantillas de WhatsApp**; incumplir las políticas de Meta (WhatsApp Business, Instagram, Messenger) ni las de otros proveedores conectados; distribuir malware; atacar o sobrecargar la infraestructura; ni revender el servicio sin autorización. Podemos suspender de inmediato ante un incumplimiento grave o un riesgo de seguridad, avisando en cuanto sea posible.
**Datos sensibles y de menores:** el plan estándar no los contempla; el Cliente debe avisarnos por escrito antes de tratarlos `[DEFINIR SI SE PROHÍBE O SE OFRECE ANEXO]`.

## 7. Datos personales de los clientes del Cliente
7.1 Respecto de los datos personales que el Cliente carga en sus sistemas (sus clientes, prospectos, proveedores, trabajadores), **el Cliente es el responsable** y `[ENCARGADO]` actúa como **encargado**, conforme al *Contrato de encargo de tratamiento* que forma parte de estos términos (`contrato-encargado.md`, con su Anexo de subencargados).
7.2 El Cliente es responsable de contar con base de licitud, informar a sus titulares (incluida su propia política de privacidad), atender solicitudes ARCOP y avisar a la autoridad y a los titulares ante brechas cuando la normativa aplicable lo exija. Nosotros le damos las herramientas técnicas y el apoyo pactado.
7.3 Los textos legales y plantillas que entreguemos son un punto de partida: el Cliente debe revisarlos. `[ALCANCE DE NUESTRA RESPONSABILIDAD POR LAS PLANTILLAS]`
7.4 Los datos propios del Cliente (facturación, cuenta) los tratamos como responsable; ver la **Política de privacidad**.

## 8. Asistente de IA (opcional)
Solo si el Cliente lo activa expresamente (opt-in). Envía texto de consultas, previamente seudonimizado, a Anthropic como subencargado, en EE. UU. La seudonimización no es infalible y esos datos siguen siendo personales. El Cliente puede desactivarlo en cualquier momento. La generación de **logos y diseños** con IA es un punto de partida: **no garantizamos que estén libres de parecido con marcas existentes**; el Cliente debe verificarlo en **INAPI** antes de registrarlos o usarlos comercialmente.

## 9. Disponibilidad, respaldos y límites
9.1 Prestamos el servicio con **mejor esfuerzo**, sin garantía de disponibilidad continua. Objetivo de disponibilidad: `[PORCENTAJE A DEFINIR POR CÉSAR/ABOGADO]`; créditos por incumplimiento: `[SÍ/NO Y CÓMO]`. Puede haber mantenciones, que avisaremos cuando sea razonable.
9.2 Hacemos **respaldos diarios cifrados** fuera del servidor, con retención según plan (Básico: 7 diarios; Intermedio: 7 diarios y 4 semanales; Premium: 7 diarios, 4 semanales y 3 mensuales). Los respaldos son una medida de recuperación ante fallas, **no un archivo histórico** ni sustituyen las copias propias del Cliente. Se prueban restauraciones periódicamente `[FRECUENCIA]`.
9.3 Cada plan tiene límites de almacenamiento, usuarios y recursos: `[URL DEL DETALLE DE PLANES]`. Uso excesivo sostenido puede requerir cambio de plan.

## 10. Propiedad intelectual
10.1 El Cliente conserva la titularidad de **sus datos y contenidos** y nos otorga solo la licencia necesaria para prestar el servicio.
10.2 `[ENCARGADO]` conserva la titularidad del software, plantillas, configuraciones y automatizaciones propias. El Cliente recibe un derecho de uso mientras dure el servicio.
10.3 Los componentes de código abierto (p. ej. WordPress, WooCommerce, Odoo, Chatwoot, InvoiceNinja) **mantienen sus propias licencias**, que prevalecen sobre estos términos respecto de ese código. `[VERIFICAR: licencias de cada componente para uso comercial como servicio alojado.]`
10.4 Entregables de Estudio: titularidad y licencia según `[CONDICIONES DEL PROYECTO]`.

## 11. Limitación de responsabilidad
`[CLÁUSULA DE LIMITACIÓN: tope, exclusiones y seguros, a redactar por el abogado.]` Nada de lo anterior limita la responsabilidad que la ley no permita limitar, ni la responsabilidad del encargado por apartarse de las instrucciones del responsable (art. 15 bis Ley 19.628 modificada, NO VERIFICADO su texto exacto).

## 12. Cambios a estos términos
Podemos modificarlos; avisaremos por correo con `[30]` días de anticipación cuando el cambio afecte al Cliente. Si no está de acuerdo, puede cancelar sin costo y exportar sus datos. El uso posterior a la vigencia implica aceptación `[VALIDAR]`.

## 13. Ley aplicable y disputas
Se rigen por las leyes de la República de Chile. Jurisdicción: `[TRIBUNALES DE ...]`. Mediación o arbitraje: `[SÍ/NO]`.

## 14. Consumidores (nota para el abogado)
> ⚠ **Punto abierto:** ¿la Ley 19.496 (protección del consumidor) puede aplicar a microempresas o pequeños negocios que contratan la Plataforma? Si aplica, pueden requerirse: derecho a retracto en contratación a distancia, información precontractual, cláusulas abusivas prohibidas, y restricciones a la renovación automática y a la limitación de responsabilidad. No suponer que solo se vende a empresas.

## 15. Contacto
`[RAZÓN SOCIAL]` · RUT `[RUT]` · `[DOMICILIO]` · `[CORREO DE CONTACTO]`.
