> **Borrador — no usar sin revisión de abogado.**
> Redactado el 2026-09-30. No es asesoría legal.
> **Pregunta abierta para César:** qué persona jurídica es el responsable (¿KraftDo SpA u otra?). Aquí se escribe `[RAZÓN SOCIAL]`.

# Política de privacidad — portal y servicios de Hefesto

**Responsable:** `[RAZÓN SOCIAL]`, RUT `[RUT]`, domicilio `[DOMICILIO]`, contacto de privacidad `[CORREO DE CONTACTO]`.
Versión `[VERSIÓN]` · `[FECHA]`.

**Alcance.** Esta política cubre los datos que `[RAZÓN SOCIAL]` trata **como responsable**: visitantes del portal, prospectos, cuentas de clientes registrados, facturación y cobro, soporte, y la función de boceto con IA. **No cubre** los datos que nuestros clientes cargan en sus propios sistemas (sus clientes, proveedores, trabajadores): de ellos el cliente es el responsable y nosotros somos **encargado** (ver Términos de servicio y contrato de encargo).

> Marco: Ley 19.628 modificada por la Ley 21.719 (BCN, idNorma 1209272), que entra en vigencia el **15 de octubre de 2027** (Ley 21.855, Diario Oficial 23-11-2026, BCN idNorma 1230520); hasta esa fecha rige la Ley 19.628 y Hefesto se prepara para la nueva. Las referencias de artículos de abajo se tomaron de los documentos de esta carpeta y **no se pudieron cotejar una a una** con el texto: cada una va marcada "NO VERIFICADO".

## 1. Datos que tratamos, para qué y con qué base
| Categoría | Ejemplos | Finalidad | Base de licitud (NO VERIFICADO art.) |
|---|---|---|---|
| Visitantes del portal | IP, navegador, páginas vistas, registros de servidor | Seguridad, funcionamiento, prevención de abuso | Interés legítimo |
| Prospectos / contacto | Nombre, correo, teléfono, mensaje, rubro, **alcance de proyecto y archivos adjuntos** | Responder consultas, cotizar proyectos de Estudio | Medidas precontractuales / consentimiento |
| Cuenta de cliente | Nombre, correo, RUT, razón social, cargo, credenciales (contraseña con hash) | Crear y administrar la cuenta y el servicio | Ejecución del contrato |
| Facturación y cobro | Datos de contacto y tributarios, estado de pagos, identificador del pago en Flow.cl (**no guardamos datos de tarjeta**) | Cobrar, emitir documentos, dunning, suspensión | Contrato y obligación legal/tributaria |
| Soporte | Mensajes, tickets, registros de acceso administrativo | Atender requerimientos, acreditar medidas de seguridad | Contrato, interés legítimo, obligación de seguridad (art. 14 quinquies, NO VERIFICADO) |
| Boceto de idea con IA (opcional) | Texto que el prospecto escribe | Mostrar un boceto como gancho comercial | **Consentimiento** expreso y previo (opt-in) |
| Marketing | Correo, preferencias | Enviarte novedades | Consentimiento; puedes retirarlo cuando quieras |

No pedimos datos sensibles ni de menores. No los incluyas en formularios ni en el boceto con IA. `[CONFIRMAR: bases del art. 13 y siguientes de la Ley 19.628 modificada, NO VERIFICADO.]`
**Sin decisiones automatizadas.** El alta, el cobro y la suspensión se ejecutan con reglas deterministas, sin IA.

## 2. Conservación
| Dato | Plazo |
|---|---|
| Prospectos sin contratación | `[PLAZO, p. ej. 6–12 meses]` |
| Cuenta y datos de uso | Mientras dure el servicio; luego, hasta el **día 60** desde la cancelación en el servidor, y una copia cifrada fuera de él hasta el **día 120** (ver Términos 4.3 y 4.4) |
| Facturación | El plazo que exija la normativa tributaria: `[PLAZO TRIBUTARIO, confirmar con contador]` |
| Registros de seguridad y acceso | `[PLAZO]` |
| Boceto con IA | `[PLAZO]`; no se usa para entrenar modelos |
| Marketing | Hasta que retires el consentimiento |
> ⚠ Nota interna: calendario 30/60/120 por decisión de César del 1-dic-2026 (retransmitida por el coordinador; reemplaza la DECISIÓN C1 de `../DECISIONES-PARA-CESAR.md`), igual para cancelación voluntaria y por falta de pago (en mora, el día 0 es el vencimiento de la factura impaga: suspensión al día 10, cancelación al día 30). Cambiarlo también en el contrato de encargo §10, el RAT §5 y los workflows de n8n. **Borrador: no se publica sin el visto bueno de César y la revisión del abogado.**

## 3. Destinatarios y subencargados
No vendemos datos. Los compartimos con proveedores que nos prestan servicios, cada uno bajo sus términos de tratamiento. **La lista vigente y su ubicación están en `subencargados.md` (Anexo A)**; en resumen, para esta política:
- **Contabo GmbH** (alojamiento; UE, ubicación del datacenter NO VERIFICADA).
- **Cloudflare, Inc.** (DNS, certificados, posible proxy/WAF; y R2 para respaldos cifrados).
- **Resend** (correo transaccional; EE. UU.).
- **Flow.cl** (pagos de la suscripción; Chile). Probablemente es proveedor propio o responsable independiente, no subencargado (ver nota 1 de `subencargados.md`).
- **Anthropic, PBC** (solo si usas el asistente o el boceto con IA; EE. UU.; texto seudonimizado).
- Meta/WhatsApp y otros canales de chat: solo si los usas en tu sistema, como encargado de tu negocio; no en este portal.
También podemos comunicar datos a autoridades cuando la ley lo exija.

## 4. Transferencias internacionales
Varios proveedores están o procesan datos fuera de Chile (UE y EE. UU.). Nos apoyamos en los acuerdos de tratamiento y cláusulas contractuales estándar de cada proveedor (p. ej. SCC de la UE y Data Privacy Framework en Cloudflare, Resend y Anthropic). `[MECANISMO DEFINITIVO bajo arts. 27 y 28, NO VERIFICADO: a definir por el abogado; no consta lista publicada de países adecuados.]`

## 5. Tus derechos (ARCOP)
Puedes pedir **acceso, rectificación, supresión, oposición, portabilidad y bloqueo temporal** de tus datos. Tienes derecho a reclamar ante la autoridad competente en protección de datos si no respondemos.
- **Cómo:** escribe a `[CORREO DE CONTACTO]` indicando qué derecho ejerces. Podremos pedirte verificar tu identidad, solo con los datos necesarios.
- **Plazo:** te respondemos dentro de **30 días corridos** desde que recibimos la solicitud, **prorrogables por otros 30** una vez, avisándote antes del día 30 con el motivo (art. 11, NO VERIFICADO el texto exacto; ver `arcop-procedimiento.md`).
- **Límites:** algunos datos (p. ej. tributarios) debemos conservarlos por ley; los respaldos expiran según su retención y se documenta en la respuesta.
- Si eres cliente final de uno de nuestros clientes, dirige tu solicitud a ese cliente (el responsable); si nos escribes a nosotros, se la reenviamos.

## 6. Seguridad
Aplicamos medidas técnicas y organizativas proporcionales (art. 14 quinquies, NO VERIFICADO): administración solo por VPN, firewall, aislamiento por cliente, cifrado en tránsito (TLS), respaldos cifrados fuera del servidor, secretos en un gestor y registro de accesos administrativos. **No publicar esta lista sin verificar que cada medida está activa en el servidor** (ver nota en `contrato-encargado.md` cláusula 5). Ante una vulneración actuaremos según `procedimiento-brechas.md` y avisaremos a la autoridad y a los titulares cuando la normativa aplicable lo exija (art. 14 sexies, NO VERIFICADO).

## 7. Cookies y analítica
El portal usa **solo cookies esenciales** (sesión, seguridad, preferencias necesarias). No usamos cookies de publicidad ni de seguimiento. `[OPCIÓN, NO ACTIVADA: analítica con Umami autoalojado, que no usa cookies y no guarda datos personales identificables; si se activa, actualizar esta sección y confirmar con el abogado si requiere aviso o consentimiento. No usar Google Analytics ni similares sin reformular esta política.]` El registro y el formulario pueden incluir una verificación anti-bots: indicar cuál y si trata datos de terceros `[COMPLETAR]`.

## 8. Cambios
Publicaremos aquí las modificaciones, con fecha y versión, y te avisaremos por correo si son relevantes.

## 9. Contacto
`[RAZÓN SOCIAL]` · RUT `[RUT]` · `[DOMICILIO]` · `[CORREO DE CONTACTO]`. `[Delegado de protección de datos, si se designa.]`
