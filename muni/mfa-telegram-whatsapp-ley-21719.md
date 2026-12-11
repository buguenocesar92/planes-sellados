# MFA por Telegram y WhatsApp: qué falta para encenderlos (Municipalidad de Graneros)

Revisado el 16–17 de noviembre de 2026. No es un informe en derecho: lo marcado «Jurídica» requiere pronunciamiento de la Dirección Jurídica.
Ambos canales quedan integrados y **apagados** en el paquete MFA; el correo sigue siendo el canal siempre disponible.

## 1. Ley 21.719 (datos personales)

**Vigencia.** El art. primero transitorio fija la vigencia el día 1 del mes 24 tras su publicación (13-12-2024), es decir, el **1 de diciembre de 2026** [1].
Hay un proyecto que la posterga (Boletín 18.623-07): el Senado lo aprobó el 28-10-2026 con nueva fecha **15 de octubre de 2027** y pasó a la Cámara [3][4].
No encontré su publicación como ley al 17-11-2026; mientras no se publique, rige el 1-12-2026 [3]. Verificar en camara.cl antes de decidir.
Recomendación: diseñar para la ley nueva de todos modos (los artículos citados abajo son de la Ley 19.628 ya modificada [2]).

**Qué dato se trata en cada canal.**
- Telegram: el `chat_id` (identificador persistente vinculado a un funcionario identificado, por tanto dato personal). El webhook además trae nombre, apellido, usuario e idioma de la cuenta [7]: **no deben guardarse ni registrarse en logs**. Telegram ve que el funcionario conversa con el bot municipal y el contenido del código (los chats con bots no son secretos de extremo a extremo; Telegram conserva las claves) [9]. No se pide teléfono.
- WhatsApp: el **número de teléfono** del funcionario (normalmente personal), más el contenido de la plantilla y metadatos de entrega, que recibe Meta. Es el canal más intrusivo de los dos.

**Base de licitud.** Art. 20: el órgano público trata datos sin consentimiento cuando lo hace para cumplir sus funciones legales dentro de su competencia [2]. La seguridad del acceso se apoya en el deber de seguridad (art. 14 quinquies) y en los Decretos 7 y 9 (sección 2).
Pero el art. 22 exige **consentimiento del titular para comunicar datos a privados** (salvo fiscalización) [2]. Enviar el identificador y el código a Telegram/Meta puede leerse así (Jurídica).
Salida prudente: canal **voluntario**, con consentimiento expreso al vincular (art. 12) y alternativa equivalente siempre disponible (correo/TOTP), para que el consentimiento sea libre pese a la relación laboral.

**Transferencia internacional (arts. 27 y 28).** Es lícita hacia países declarados adecuados por la Agencia, o con cláusulas/garantías adecuadas; en su defecto, con consentimiento expreso para una transferencia «específica y que no sea habitual» [2].
Problema real: no hay listado de países adecuados publicado, la municipalidad no tiene contrato negociado con Telegram, y el envío de códigos es habitual. Para Meta habría que evaluar si sus términos contractuales sirven como garantía de la letra b). **Punto abierto para Jurídica**; no lo doy por resuelto.

**Minimización (art. 3).** Guardar solo el `chat_id` cifrado (o el teléfono cifrado), fecha de vinculación y de último uso. Token de vinculación de un solo uso y corta vida. Código con expiración breve y sin texto que identifique el sistema ni al funcionario. Borrado al desvincular o al cesar funciones.

**Información al titular (art. 14 ter).** La política publicada debe declarar: categorías de datos, finalidad, base de legitimidad, destinatarios (Telegram / Meta), transferencia a un tercer país y si ofrece o no nivel adecuado, plazo de conservación y derechos [2]. Hoy habría que actualizarla.

**Registro de actividades.** No encontré en el texto consolidado una obligación de «registro de actividades de tratamiento» al estilo europeo [2]. Lo exigible es la información pública del art. 14 ter, el registro de vulneraciones del art. 14 sexies y, por el Decreto 9 art. 13, la trazabilidad de autenticaciones [6]. Aun así conviene una ficha interna por canal (dato, finalidad, base, destinatario, plazo): es la evidencia para acreditar licitud (art. 13 inc. final).

**Evaluación de impacto (art. 15 ter).** Es obligatoria ante alto riesgo, tratamiento masivo o datos sensibles; este caso no calza en esos supuestos, y el art. 21 no lista el 15 ter entre las normas que remite a órganos públicos [2]. **Conviene igual una evaluación breve** (1–2 páginas: necesidad, proporcionalidad, riesgos, mitigaciones), porque hay transferencia internacional y un proveedor sin contrato. El art. 44 hace responsable al jefe superior del servicio [2].

## 2. Ley 21.180 y normas técnicas

- **Decreto 9/2023 (autenticación)** [6]: el art. 3 obliga a usar mecanismos oficiales (ClaveÚnica) para el acceso de **interesados**; otro mecanismo requiere autorización previa de SEGPRES. El art. 15 permite **factores adicionales**. Conclusión: Telegram/WhatsApp solo como segundo factor de **funcionarios**, nunca como reemplazo de ClaveÚnica para vecinos. El art. 14 remite a la Ley 19.628 y el art. 13 exige registro de trazabilidad de accesos.
- **Decreto 7/2023 (seguridad de la información)** [5]: el art. 8 incluye «autenticación y control de acceso» en la función de protección; el art. 7 incluye la gestión de riesgos y de proveedores en la nube; el art. 5 exige una Política de Seguridad aprobada por acto administrativo. Los canales nuevos deben quedar recogidos en esa política y en el análisis de riesgos.
- Ambos decretos se aplican con la gradualidad del DFL 1/2020 (arts. 13 y 20). **No verifiqué** en qué fase está Graneros ni las obligaciones de la Ley 21.663 (marco de ciberseguridad) para municipios: confirmarlo.

## 3. Operativo

| Tema | Telegram | WhatsApp Cloud API |
|---|---|---|
| Quién lo crea | El bot se crea con @BotFather desde una cuenta de Telegram, que queda como dueña con control total [8]. Debe ser una cuenta con **línea telefónica institucional** custodiada por Informática, con verificación en dos pasos; nunca la cuenta de un funcionario. | Portafolio comercial de Meta y cuenta de WhatsApp Business a nombre de la municipalidad, con token permanente [12]. Los requisitos de verificación del negocio, número dedicado y medio de pago **no los pude confirmar** en la documentación consultada. |
| Costo | Sin costo: «bots are able to message their users at no cost» (hasta ~30 mensajes/segundo) [8b]. | **De pago, por mensaje entregado** (ya no por conversación, desde 1-7-2025) [10]. Chile, categoría Authentication: **USD 0,02 o CLP 17,6584 por mensaje**, tarifa de lista vigente desde el 1-10-2026; el primer tramo de volumen (tarifa de lista) llega al menos a 100.000 mensajes/mes [11]. |
| Webhook | HTTPS con certificado válido, puertos 443/80/88/8443, sin redirecciones; validar la cabecera `X-Telegram-Bot-Api-Secret-Token` [7][8b]. | Requiere un endpoint de webhook [12]; validación de firma no verificada en esta revisión. |
| Rotación del token | `/token` en BotFather genera uno nuevo [8]. Rotar al menos cada 6 meses y ante cualquier salida de personal con acceso. | Token de usuario del sistema; rotarlo con la misma política. |

- **Webhook público:** los sistemas municipales están tras VPN. Hay que publicar **solo** la ruta del webhook por el borde, con límite de tasa y validación del secreto. Es superficie de ataque nueva: revisarla antes de abrirla.
- **Secretos:** token del bot y secreto del webhook en el almacén de secretos del despliegue, nunca en el repositorio ni en logs.
- **Caídas de Telegram/Meta:** el envío falla con tiempo de espera corto y el funcionario usa correo (siempre disponible) o TOTP. Ningún usuario debe quedar solo con Telegram o WhatsApp como único segundo factor.
- **Riesgo propio de WhatsApp:** un cambio de número o de SIM entrega el código a otra persona; exige proceso de baja y revalidación periódica.

## 4. Recomendación

Encender **Telegram primero** (sin costo, sin teléfono, dato mínimo) como canal voluntario de funcionarios. Dejar **WhatsApp apagado** hasta resolver transferencia internacional, presupuesto y titularidad de la cuenta.

**Texto sugerido al vincular (Telegram):**
> «Vas a vincular tu cuenta de Telegram para recibir códigos de verificación. La Municipalidad de Graneros guardará, cifrado, solo el identificador de tu chat con el bot; no guardamos tu nombre, usuario ni teléfono. Los códigos viajan por los servidores de Telegram, empresa extranjera con la que la Municipalidad no tiene contrato y cuyo país no ha sido declarado con nivel adecuado de protección. Este canal es voluntario: puedes seguir usando el correo institucional o la aplicación de códigos, y desvincularlo cuando quieras desde tu perfil, lo que borra el identificador. Finalidad única: verificar tu identidad al ingresar. Para ejercer tus derechos: [correo de contacto]. ☐ Acepto vincular Telegram y que mis códigos se envíen por ese medio.»

Para WhatsApp, el mismo texto cambiando: «guardaremos, cifrado, tu número de teléfono» y «Meta Platforms» como destinatario.

**Lista de verificación para decidir el encendido**
1. Pronunciamiento de Jurídica sobre art. 22 (comunicación a privados) y arts. 27–28 (transferencia internacional).
2. Estado del Boletín 18.623-07 confirmado a la fecha de la decisión.
3. Evaluación breve de riesgos firmada, y canales incorporados a la Política de Seguridad (Decreto 7).
4. Política de datos publicada actualizada con destinatarios, transferencia y plazo de conservación (art. 14 ter).
5. Bot y cuenta de WhatsApp creados con línea y cuenta **institucionales**, con dos responsables designados por escrito.
6. Token y secreto del webhook en el almacén de secretos; calendario de rotación definido.
7. Webhook expuesto solo en su ruta, con validación del secreto y límite de tasa, revisado por seguridad.
8. Pantalla de consentimiento y desvinculación con borrado probadas; el correo siempre queda como alternativa.
9. Registro de trazabilidad sin `chat_id` ni teléfono en claro, y sin el contenido del código.
10. Solo WhatsApp: presupuesto aprobado (CLP 17,66 por código), medio de pago institucional y proceso para cambio de número.

## Fuentes
1. Ley 21.719, texto y transitorios (BCN): https://www.bcn.cl/leychile/navegar?idNorma=1209272
2. Ley 19.628 con las modificaciones de la Ley 21.719, versión al 1-12-2026 (BCN): https://www.bcn.cl/leychile/navegar?idNorma=141599
3. Garrigues, 30-10-2026, Senado aprueba postergar al 15-10-2027: https://www.garrigues.com/es_ES/noticia/senado-chileno-aprueba-proyecto-ley-busca-postergar-15-octubre-2027-entrada-vigencia-nueva
4. Cámara de Diputados, Comisión aprobó postergar (no pude abrirla: error 403; citada por el buscador): https://www.camara.cl/cms/?p=100841
5. Decreto 7/2023 SEGPRES, seguridad de la información y ciberseguridad (BCN): https://www.bcn.cl/leychile/navegar?idNorma=1195120
6. Decreto 9/2023 SEGPRES, norma técnica de autenticación (BCN): https://www.bcn.cl/leychile/navegar?idNorma=1195122
7. Telegram Bot API (webhook, datos del usuario): https://core.telegram.org/bots/api
8. Telegram, funciones de bots (enlace profundo, `/token`, traspaso de propiedad): https://core.telegram.org/bots/features — 8b. Preguntas frecuentes (costo, límites, webhook): https://core.telegram.org/bots/faq
9. Política de privacidad de Telegram: https://telegram.org/privacy
10. Meta, precios de WhatsApp Business Platform: https://developers.facebook.com/docs/whatsapp/pricing
11. Meta, hojas de tarifas en USD y CLP (archivos enlazados desde [10], sección «Rate cards and volume tiers», «effective October 1, 2026»; fila Chile leída el 17-11-2026).
12. Meta, primeros pasos con Cloud API: https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started
