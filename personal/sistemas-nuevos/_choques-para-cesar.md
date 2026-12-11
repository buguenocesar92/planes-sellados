# Choques entre lo aprobado el 1-dic y la plataforma unificada (para subir a César juntos)

## Karin (spec d6d5a00b)
- **K-1:** «Karin en Central», pregunta 1 aprobada, choca con PU §5.3 (pago con datos personales va en isla) y con §6.1-3 (todo complemento con datos exige plan Básico). La spec lo deja como excepción explícita, con mitigaciones. César debe confirmar la excepción o mover Karin a isla.
- **K-2:** «El plan Gratis incluye el registro de entregas», pregunta 4 aprobada, choca con PU §6.1-2: lo gratis no guarda nombre ni RUT de trabajadores.
- **K-3:** el brief ponía Filament para el investigador, pero Filament es solo para staff tras VPN. Todo va en Inertia + React, con parada de diseño por pantalla.
- **K-4:** «Ni Hefesto puede leer» no es cierto sin cifrado de extremo a extremo: quien tenga la llave maestra y la base puede descifrar. La spec lo dice tal cual.
- **Pieza nueva:** el calendario de días hábiles con feriados versionados, que piezas comunes no trae.

## Caja/tesorería (spec afab6bcb)
- **T-1:** la spec de la plataforma unificada (§8) dice que la Ley 21.719 rige desde el 1-dic-2026. Está desactualizada: la Ley 21.855 la pasó al 15-oct-2027. Avisar a dev-e7.
- **T-2:** agrega dependencias que hoy no están en composer: `phpoffice/phpspreadsheet` (cartolas en Excel) y `spatie/laravel-data`, que exige el stack Inertia pero aún no está instalado.
- **T-3:** pendiente, dato de César: quién firma con Fintoc (depende de la razón social).
- **Convención para todas las specs:** se cifra con CifradoCast (piezas comunes §6.1), no con EncryptedSeguro.

## Vuelve (spec 7453f971)
- **V-1:** «WhatsApp solo entrante» obliga igual a cambiar R7. Hoy R7 solo procesa palabras de baja y envía plantillas, y para responder «PUNTOS» le faltan palabras clave y mensajes de servicio en texto libre (pedido R7-E1, dueño de R7).
- **V-2:** el proveedor de WhatsApp no está decidido: D18 sigue entre Twilio y 360dialog.
- **V-3:** pide cambios al POS (PV-1 identificar al cliente en el terminal, PV-2 canje) y a la agenda (PA-1 publicar `cita.completada`). Reservas no tiene spec en el núcleo.
- **V-4:** el consentimiento por escrito no lo puede marcar el cajero por el cliente, así que el cliente se inscribe en su propio teléfono.
- **Pendiente de César (razón social):** Apple Wallet, verificación en Meta y cuenta del proveedor de WhatsApp.

## Comunidad (spec c215fc01)
- **C-1:** piezas comunes (§3.1) define `tenant_id` como el ULID de una organización de Central, pero una comunidad no es una organización de Central. Hay que aceptar una excepción o crear «sub-organizaciones» en Central (D-1).
- **C-2:** en la plataforma unificada, el acceso delegado (M11) lo otorga y revoca el Dueño, y aquí el Dueño es el administrador fiscalizado por el comité. La spec hace nacer el acceso del comité del acta de elección (D-3).
- **C-3:** choque de nombres. El catálogo de la plataforma unificada (§6.3) ya tiene un paquete «Comunidad» (sitio, boletín y encuestas) que no es este sistema.
- **C-4:** Cobra no acepta deudas sin DTE. Se le pide un puerto `FuenteDeCartera` para el gasto común.
- **C-5:** queda para el abogado: si la firma simple con MFA da mérito ejecutivo al aviso de cobro (D-2), y la base del quórum (D-4).
- **Común a varias specs:** el calendario de días hábiles con feriados no existe. Lo piden Karin, Comunidad y Prevención, y conviene que sea una pieza común única.

## Licita (spec 4eb600be)
- **L-1:** la plataforma unificada no deja guardar en Central el perfil del radar. Hay que ampliar la lista de lo que Central guarda.
- **L-2:** salen dos módulos: `licita-radar` en Central y `licita` en la isla.
- **L-3:** el seudonimizador de R8 detecta solo RUT, correo y teléfono. Los nombres de funcionarios llegarían al LLM: se le pide a R8 detectar nombres antes de usar la IA sobre las bases.
- **L-4:** un servicio comercial que depende del ticket personal de ChileCompra de una persona es un riesgo legal y operativo. Bloquea el carril L0 hasta que César diga el titular.

## Campo (spec 0251f3f0)
- **F-1:** la PWA del capataz no puede ser Inertia, porque tiene que funcionar sin red. Es una excepción a la regla de las tres capas que César debe aprobar. Prevención tiene la misma.
- **F-2:** md-sync exige UUIDv7 y piezas comunes usa ULID. Queda como excepción explícita.
- **F-3:** md-sync no resuelve conflictos ni identifica aparatos, y no hay Sanctum en develop. El carril común C0 (Campo + Prevención) agrega el gancho de validación de dominio, la identidad de aparato y la credencial por aparato.
- **F-4:** hay dos colas offline, la del preset `terreno` (clave fija de compilación) y la de `hefesto-mobile-ui`. Hay que elegir una. La clave fija de compilación además huele a defecto de seguridad: revisar.
- **F-5:** abiertas: la vigencia de la Res. SAG 243, el redondeo del trato (por operación o por día), el cupo de aparatos y el precio.
- **F-4, detalle verificado:** `presets/terreno/archivos/frontend-terreno/src/main.ts:11` toma la clave AES de la cola desde `window.TERRENO_QUEUE_KEY`, que la página inyecta y que es la misma para todos. Esa clave viaja en el HTML que cachea el service worker, junto a los datos cifrados, así que el cifrado en reposo protege poco. Propuesta para C0: una clave por aparato, generada con WebCrypto como no extraíble (`extractable=false`) y guardada en IndexedDB, que se revoca junto con la credencial del aparato. Es un hallazgo de diseño del preset, no una vulnerabilidad explotada.

## Remuneraciones (spec 8547b59c, NO SELLABLE sin validador)
- **R-1:** el agente se apartó de la recomendación del brief en la pregunta 5: puso «sin plan gratis» en vez de la calculadora pública, porque esa calculadora usaría un motor sin validar.
- **R-2:** la UF la carga Hefesto en un paquete mensual firmado. Las islas no consultan al Banco Central.
- **R-3:** no hay definición de cómo entra el trabajador al portal. La cuenta de U7 es la del cliente del negocio. Falta un acceso para el «trabajador del cliente».
- **R-4:** el validador debe decidir si el SIS de 1,79% va dentro del 2,5% de la Ley 21.735; también el art. 94 (saldos de temporada) y el plazo de Previred (día 10 o 13).
- **R-5:** el plazo de conservación de los documentos laborales no está verificado, así que la supresión automática queda apagada.
- **R-6:** no se encontró en buk.cl/precios el plan «Buk Starter gratis hasta 20» que citaba el brief. Hay que corregirlo en la ficha.
- **Común:** los eventos de Campo deben unificarse como `campo.periodo_cerrado`, con referencias opacas y sin PII en el outbox.

## Turismo/alojamiento (spec 4a5b4f57)
- **A-1, también afecta al POS:** R2 NO consume el evento `documento.emitido` de piezas comunes. Solo conoce los orígenes `pos_venta`, `tienda_pedido` y `cobro_recurrente`. Las specs del POS y de alojamiento dan por hecho ese evento. Hay que alinear R2 con piezas comunes (dueño de R2 y dev-a3) antes de producción.
- **A-2:** una reserva «posible exento» no se documenta sola. El dueño elige entre emitir con IVA o marcarla como documentada fuera, con MFA, para no documentar dos veces la misma estadía.
- **A-3:** el pasaporte se pide solo si el negocio está inscrito en el registro de exportación del SII.
- **Convención (otra vez):** CifradoCast y no EncryptedSeguro, porque EncryptedSeguro devuelve el texto crudo si no puede descifrar. Esto es además un posible defecto de EncryptedSeguro que hay que revisar aparte.

## Cobra (spec b2e1c904)
- **B-1:** los eventos de R2 no traen el receptor de la factura. Se le pide `ServicioDte::receptorDe()`. Además, `DteAceptado` marca la aceptación del SII y no la del receptor, así que no sirve para el plazo de reclamo (pedido a R2).
- **B-2:** los eventos de Caja no traen `actor_id`. Pedido a Caja: agregarlo y renombrar `cobranza.factura` a `cobra.cuenta`.
- **B-3:** R7 todavía cifra con `EncryptedSeguro`. Hay que llevarlo a `CifradoCast`.
- **B-4, para el abogado:** si «mediar al menos dos días» significa dos días completos, y si el sábado cuenta como hábil. Envíos solo entre 08:00 y 19:00.
- **B-5:** el portal del deudor se abre solo con el enlace, sin segundo factor. Es aceptable si el enlace es firmado y vence, y si no muestra datos de terceros.
- **Pendiente de César:** el titular de la cuenta WhatsApp Business de cada acreedor y la razón social para el contrato de encargo.

## Prevención (spec 0c07f286)
- **P-1, una sola decisión para Karin y Prevención:** ¿se permiten módulos con datos de gestión en Central? Hoy chocan con PU §5.3, con §6.1-3 y con el criterio de Campo.
- **P-2:** el modo asesor (un prevencionista atiende a N empresas) lo construye Prevención y Karin lo hereda. Necesita tres cosas que hoy no existen: el patrocinio en Derechos (un pago cubre N empresas), una llave de cifrado por empresa (la misma que pide Karin) y `Tenancy::ejecutarComo` en `comun`.
- **P-3:** el trabajador queda registrado por separado en Prevención, Campo y Remuneraciones. Se propone una pieza común `personal` más adelante.
- **P-4:** el stock de EPP queda fuera del MVP, porque el módulo `inventario` vive solo en las islas.
- **P-5, para el abogado o un experto:** las fórmulas de las tasas (arts. 73–75 del DS 40), si se guarda 5 años lo general y 2 las fotos, y si la firma simple vale ante la DT. Tazki y Asymetrics dicen en su web que la suya vale.
- **Común con Campo:** C0 debe atar la credencial de cada aparato a un usuario y una empresa.

## Resueltos 1-dic noche
- **Datos de gestión en Central (K-1, K-2, P-1):** no. Karin y Prevención pasan a la isla desde Básico; en Central quedan los ganchos gratis sin datos personales `karin-protocolo` y `prevencion-inicio` (patrón Licita). El registro de entregas de Karin sale de lo gratis (opción conservadora). Modo asesor (P-2): N tenants patrocinados en la isla del asesor.
- **R2 y `documento.emitido` (A-1, B-1):** R2 publica `documento.emitido` v1 por com_outbox con `receptor_id` opaco, tipo, folio y monto; expone `ServicioDte::receptorDe()` y el evento `dte.acuse_receptor`, distinto de `DteAceptado`. POS, Cobra y alojamiento lo citan como pedido a R2, no como bloqueante.
- **PWA offline (F-1, F-4):** aprobada fuera de Inertia, solo para la captura de terreno de Campo y Prevención, sobre `hefesto-mobile-ui`. C0 cambia la clave fija de `presets/terreno/.../main.ts:11` por una clave por aparato, no extraíble y revocable con la credencial.
- **Calendario (pieza común):** `calendario` en piezas comunes, a cargo de dev-a3, con feriados versionados y su norma; cada plazo declara si es hábil o corrido. Lo citan Karin, Comunidad, Cobra, Remuneraciones y Prevención.
- **UI y marca:** UI Hefesto original con animaciones del kit, `prefers-reduced-motion`, sin regresión de INP ni CLS. Filament de staff con marca y tokens. Pantallas nuevas a César antes de main. La paleta es la de hefesto-studio.cl y la estructura, la del artifact 7WMVBiqsCNJy6M1TtHhZw8; el código usa solo `var(--hf-*)`.
- **Remuneraciones (R-4):** el validador laboral sigue abierto y la spec sigue NO SELLABLE.
- **Ley 21.719 (T-1):** en las specs: «rige el 15-oct-2027 (Ley 21.855, BCN idNorma 1230520); hoy rige la 19.628». El texto público dice exactamente «Estamos preparados para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» Cada spec trae la regla y su test.
- **Reautenticación NIST SP 800-63B:** regla común de las 12 specs. Con AAL2 se reautentica cada 1 h y la sesión dura como máximo 12 h (8 h en el POS).
- **POS R-PIN:** mostrador compartido con una `caja_sesion` y cajeros habilitados. El PIN solo reactiva a quien ya hizo login con MFA en ese terminal, y el actor es el cajero activo validado por el servidor. El PIN propio no autoriza las operaciones propias (R-AUT). Va en el carril POS-1.
