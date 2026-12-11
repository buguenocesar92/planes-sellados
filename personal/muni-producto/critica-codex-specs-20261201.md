Revisión en sala limpia; no escribí archivos. Tomo como marco la Ley 19.628 vigente y la entrada de la Ley 21.719 el 15-10-2027, conforme a BCN.[Ley 19.628](https://www.bcn.cl/leychile/N?i=141599.0) [Ley 21.855](https://www.bcn.cl/leychile/navegar?idNorma=1230520)

### Aislamiento entre municipios

1. **Arquitectura no demostrable:** una isla tiene base propia, pero además cada tabla exige `tenant_id`; no se define cómo se resuelve el tenant ni cómo se opera el alta, migración y soporte sin tenant. Contradicción entre §4, §5.2, P0-1, P0-7 y P0-8.

2. **Aislamiento aún no probado:** P0-9 depende de `islas-aislamiento-vivo`, y §7 declara que las dependencias necesarias no están en `develop`. El objetivo O1 no puede aceptarse todavía.

3. **Supresión incompleta:** §5.3 y P0-10 prometen borrar datos y respaldos, pero los plazos siguen abiertos y no se cubren explícitamente cachés, llaves, logs, colas, copias externas ni retenciones legales.

4. **Cobertura de IDOR insuficiente:** P0-2 menciona recursos, pero no define pruebas para búsquedas, archivos, colas, exportaciones, métricas, logs y canales de soporte; P0-9 tampoco cubre todos esos vectores.

5. **Accesibilidad no verificable:** §3 exige WCAG 2.2 AA, pero P0-4 solo prueba contraste de tokens. Faltan criterios de aceptación para teclado, foco, reflujo, lector de pantalla, errores y zoom.

**VEREDICTO: CON_OBJECIONES**

### Atención al vecino

1. **Recuperación vulnerable del enlace:** R-A12 autentica con folio y “contacto registrado”, sin demostrar posesión del correo/SMS. Quien conozca ambos puede obtener la credencial bearer del caso. §5.8 y R-A11–R-A12.

2. **Firma institucional ambigua:** R-A21 habla de firmar con la llave de la institución, mientras §3 define firma electrónica simple. No se identifica firmante autorizado, custodia, rotación, revocación ni cómo se prueba la autoridad del acto. Véase también [Ley 19.799](https://www.bcn.cl/leychile/navegar?idNorma=196640).

3. **Folio “sin saltos” imposible de garantizar:** R-A27 lo exige junto con reintentos, idempotencia y operaciones distribuidas, pero no define reserva, rollback ni fallas transaccionales. No hay criterio que permita probarlo.

4. **Retención incompleta:** R-A30 ordena suprimir datos, pero no especifica purga de adjuntos, PDFs, correos, SMS, geocodificación, respaldos y enlaces ya emitidos. La supresión no es demostrable.

5. **Accesibilidad insuficientemente especificada:** §5.9 exige pruebas automáticas, teclado y lector de pantalla, pero no pruebas de reflujo/zoom, formularios complejos, conversación, recuperación de enlace ni equivalencia accesible del mapa de T1.

**VEREDICTO: CON_OBJECIONES**

### Credenciales QR

1. **Verificación offline incompleta:** R-C9 no define distribución de la clave pública, anclaje de confianza, rotación, revocación de claves comprometidas ni prueba offline durante cambios de clave. La autenticidad no es reproducible todavía.

2. **Enlace personal como credencial plena:** T3 permite ver, descargar y suspender desde un enlace bearer; no exige segundo factor, expiración ni reautenticación. Un enlace filtrado permite exposición y denegación de servicio. §5.5, §5.7–§5.8 y R-C16.

3. **Publicación configurable sin barrera jurídica:** R-C10 deja que el tipo decida campos públicos, mientras §5.6 deja la base de licitud “por validar”. Falta un mínimo obligatorio de minimización y una prohibición técnica de publicar campos innecesarios.

4. **Rastreo de verificaciones:** R-C14 conserva un resumen del origen de red, pero no define cómo se evita la reidentificación por combinación de fecha, hora, credencial y logs. El plazo propuesto de 90 días tampoco está justificado.

5. **Dependencia bloqueante:** la spec depende del Paso 0 para tenant, dominio e identidad (§encabezado), pero P0-9 y P0-10 aún no son aceptables. No puede probarse aislamiento ni comportamiento correcto entre municipios.

**VEREDICTO: CON_OBJECIONES**

### Inventario de bienes

1. **Cambio de responsable imposible de garantizar como está escrito:** R-B6 exige acta de devolución y acta de entrega, sin dejar intervalo sin custodio; R-B9 permite firmas separadas o carga posterior. Falta una transacción atómica y un estado para rechazo o firma pendiente.

2. **Conflictos offline incompletos:** R-B16 conserva marcas duplicadas, pero no define conflictos cuando dos dispositivos editan responsable, recinto, condición o situación. R-B15 solo garantiza idempotencia de operaciones, no consistencia semántica.

3. **Enlaces de documentos sin controles suficientes:** R-B27 exige enlaces con vencimiento, pero no exige enlace no enumerable, ligado al destinatario, dominio o segundo factor. Hay riesgo de IDOR y reenvío de actas.

4. **Fotos con posible fuga de datos:** R-B24 exige reducción y privacidad, pero no eliminación de EXIF, GPS, rostros o documentos capturados incidentalmente. §5.7 reconoce expresamente ese riesgo.

5. **Actas y bajas con fuerza probatoria indefinida:** R-B9 y R-B11 aceptan firma electrónica simple/carga de documento, pero no determinan identidad, autoridad del firmante, integridad posterior ni cuándo sería necesaria firma avanzada.

6. **Dependencia no cerrada:** §encabezado depende del inventario genérico “si llega a existir” y del preset `terreno`; R-B15 y R-B19 no pueden aceptarse sin contratos técnicos de sincronización y cierre de campaña.

**VEREDICTO: CON_OBJECIONES**

### Registro y apoyo a personas con discapacidad

1. **Acceso del representante al cumplir 18 años:** R-D3 solo ordena “revisar” el vínculo; no lo suspende ni exige nueva autorización. Hasta la revisión, R-D4 puede seguir permitiendo avisos, agenda, documentos o ejercicio de derechos por el representante anterior.

2. **Enlace bearer expone datos sensibles:** T1–T4 contienen citas, ayudas, documentos y permisos; §5.8 exige segundo dato solo “para ver información sensible”, sin definir qué pantallas quedan protegidas ni cómo se revoca el enlace. R-D11 y §5.5 quedan inseguros ante filtración.

3. **Retiro de consentimiento no es operativo:** R-D5 ordena detener el tratamiento inmediatamente, pero no define qué ocurre con avisos ya enviados, documentos, respaldos, derivaciones, bitácoras y obligaciones de conservación. Tampoco fija evidencia suficiente para consentimiento verbal asistido.

4. **“Necesario” no es una matriz de permisos:** R-D22 permite al resto del equipo ver lo necesario para agendar/contactar, pero no define campos, roles, contexto, excepciones ni pruebas negativas. Es una regla crítica de datos de salud imposible de verificar.

5. **Retención potencialmente indefinida:** R-D23 cuenta desde el último contacto y deja el máximo del producto sin definir; cada interacción puede reiniciar el plazo. Además, R-D19 y §5.6 no precisan protección contra reidentificación combinando sectores y categorías pequeñas.

6. **Accesibilidad de contenidos incompleta:** §5.5 ofrece videos en lengua de señas aportados por cada municipio, pero no exige subtítulos, transcripción, audio equivalente ni revisión de accesibilidad del contenido. WCAG no se satisface solo con el componente visual.

**VEREDICTO: CON_OBJECIONES**
