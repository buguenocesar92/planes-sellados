# Aviso al denunciante: consentimiento, baja, registro y tope (Feature 8)

Fecha: 2026-11-24 · Carril asignado por la sesión coordinadora (dev-b4) a pedido de César.

## Intención

Cuando cambia el estado de su aviso, el vecino que lo pidió recibe un correo o un push. Solo se le avisa si dejó un contacto y aceptó, el aviso nunca revela quién atiende ni detalles del procedimiento, tiene un tope y deja registro. Cumple la Ley 21.719: base de licitud explícita (consentimiento) y opción de darse de baja.

## Lo que ya existe (no se reconstruye)

- Correo: `app/Listeners/AvisarAlVecino.php` sale al confirmar (sin_confirmar→pendiente, que el vecino lee como "recibido/revisado"), en el primer despacho ("en camino") y al cerrar. Tiene un tope de 5 correos al día por dirección (`:137-148`). El Mailable `app/Mail/AvisoAlVecino.php` va cifrado en la cola y solo lleva el folio, el estado, un motivo fijo y el enlace a `/consultar`.
- Push: `app/Listeners/EncolarAvisoPushAlVecino.php` → `app/Jobs/EnviarPushAlVecino.php`, con payload fijo `{"t":"novedad","v":1}`. La suscripción ya guarda su consentimiento (`version_aviso`, `consentido_en`) y tiene baja (`PushController::cancelar`).
- Las frases que ve el vecino están en `app/Support/Publico/EstadoParaElVecino.php`. La casilla `avisar_por_correo` es el consentimiento del correo.

## Brechas que cierra este carril

1. **Consentimiento del correo sin prueba.** No se guarda cuándo se dio ni qué texto vio el vecino (el push sí lo guarda).
2. **El correo no tiene baja.** No hay enlace, ruta ni cabecera `List-Unsubscribe`.
3. **No hay registro por envío.** Solo hay líneas `Log::warning` cuando un envío se omite.
4. **El push no tiene tope.**
5. **La casilla no dice todo lo que se envía.** Dice "confirme o cierre", pero también sale un correo en el primer despacho. Tampoco muestra la base de licitud ni la baja.
6. Falta una prueba de regresión explícita de que ningún aviso revela quién atiende (nombre, móvil o patente) ni notas internas.

## Decisiones (del arquitecto; la sesión coordinadora o César las pueden corregir)

- **Momentos.** Se mantienen los tres que ya existen. El "recibido" del pedido corresponde a la confirmación de la central. No se agrega un correo al registrar, porque la pantalla ya entrega el folio, y así un atacante no puede usar el formulario para mandar correo municipal a terceros (pista 20).
- **La baja es por dirección, no por caso.** Quien se da de baja no quiere más correos. Se guarda el índice HMAC (`reportante_correo_indice`), nunca el correo en claro. Una denuncia nueva con la casilla marcada **no** levanta la baja, porque la dirección no está verificada y un tercero podría anularla (corrección del 2026-11-24, plan `aviso-denunciante-baja`). Para volver a suscribirse, el vecino escribe al correo de contacto de privacidad.
- **Cómo funciona la baja.** El enlace firmado vence a los 60 días y el GET solo muestra la confirmación, porque los escáneres de correo abren los enlaces. El POST firmado hace la baja. El POST va sin CSRF, porque la firma lo reemplaza y además lo exige el one-click de RFC 8058, y tiene throttle.
- **Registro.** Tabla propia `registro_avisos_vecino` sin datos personales: incidente, canal, momento, resultado y fecha. Se poda a los 12 meses con `Prunable`.
- **Tope del push.** 10 al día por suscripción (`vecino.push_por_dia`), con la misma clave de RateLimiter de 86400 s que usa el correo.
- **Texto legal.** Sale de `config/privacidad.php` (`aviso_correo_vecino`, `version_aviso_correo_vecino`) y queda como borrador pendiente de Jurídica, igual que `aviso_denuncia`.

## Fuera de alcance

SMS o WhatsApp, avisos de la app de terreno, cambiar los momentos del push, migrar el consentimiento del push y la redacción legal final (Jurídica).
