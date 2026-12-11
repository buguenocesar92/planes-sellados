# 05 · Hefesto Vuelve: fidelización por RUT, WhatsApp y Wallet. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:**
- Ficha §2.5 de `hefesto-sistemas-nuevos-propuesta-20261201.md`.
- Specs de Studio (`hefesto-studio-spec`, a74564c0), R7 (`hefesto-r7-whatsapp`, b913bcb4), R8 y plataforma unificada (§5.3, §6, §11, §12).
- Inventario `mvp-a-nucleo-inventario-20261201.md`.
- `hefesto-pos` (0766f32), MVP `hefesto-reservas-supabase-odoo` y `hefesto-scaffold` en `origin/develop` (a62d497a).
- Web oficial. Todo consultado el 1-dic-2026.

**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en la página del propio proveedor.
- **[no lo sé]**: no se pudo verificar.

## Lo que entiendo

Vuelve es un programa de fidelización propio de cada comercio: café, peluquería, minimarket, óptica o veterinaria. El cliente final junta sellos o puntos al comprar en el POS o al completar una reserva, y recibe cupones de cumpleaños o de «te echamos de menos». Lleva su tarjeta en el teléfono (Wallet o enlace). El dueño ve cuánto vendió cada campaña.

Cada comercio opera su programa en su isla: es el responsable de los datos y Hefesto es el encargado. Ningún cliente final se comparte entre comercios. Va pegado al POS (plan Intermedio) y a Reservas (complemento).

## Hallazgos que cambian el diseño

### Invalidan la ficha

- **El tamaño no es S.** Vuelve no tiene de dónde leer ventas hasta que existan el POS y Reservas en el núcleo, y hoy no están:
  - `presets/modulos/` no existe en `origin/develop` (`git ls-tree`). Tampoco hay agenda ni reservas.
  - El POS es un MVP Next/Workers con todo el estado en JSON (`hefesto-pos/lib/pos.ts:170`). Portarlo es tamaño **L** (inventario, fila `pos-source`).
  - Reservas es un MVP JSON y portarlo es **M** (inventario, fila `reservas-supabase-odoo`).
  - El orden aprobado los pone en los pasos 2 y 3 del punto 1, después de las piezas comunes.
- **Hay competidores en Chile con puntos incluidos en el POS:**
  - Bsale incluye «Puntos de fidelización» en sus planes Estándar (1,9 UF) y Full (2,9 UF) [V-3º: bsale.cl/sheet/precios].
  - Justo incluye loyalty («Coins») en sus planes desde Ecom (2 UF) [V-3º: getjusto.com/planes].
  - Fudo tiene el módulo «Fidelidad: puntos», con planes desde $25.500 + IVA; no está claro si se cobra aparte [V-3º: fu.do/es-cl/precios].
  - Reservo.cl menciona un «Club de puntos» [V-3º]. AgendaPro ofrece gift cards y recompensas [V-3º].
  - **Consecuencia:** el argumento de la ficha («las globales viven en su POS») no diferencia frente a ellos. Lo que sí diferencia:
    - el consentimiento auditado y la baja por canal;
    - Wallet;
    - la atribución con la boleta de R2;
    - estar en la misma isla que POS, Reservas y R7, sin comisión.
- **WhatsApp: la regla de Studio no prohíbe Vuelve, pero R7 hoy sí.** Confirmé la regla «Hefesto nunca inicia la conversación por WhatsApp» (Studio, decisión 5, línea 5 y §9, línea 180).
  - Esa regla gobierna el canal **Hefesto ↔ su cliente**. Vuelve usa el canal **comercio → su cliente final**, con el número del comercio (R7, «Reconciliación», líneas 84–100).
  - Pero R7 **bloquea marketing por construcción**: `TemplateCatalog` falla si una plantilla no es `utility` (R7, líneas 15 y 21).
  - Meta pone como ejemplo de **marketing** justo el cupón de fidelización: «gracias por tu compra, usa el código loyal15» [V: template-categorization].
  - Por eso Vuelve con WhatsApp saliente exige **cambiar R7**, que está aprobado y sin fusionar.
- **Costo y vía técnica de WhatsApp marketing:**
  - Tarifa para Chile desde el 1-oct-2026, según el rate card oficial [V: developers.facebook.com/…/pricing]:
    - marketing: USD 0,0889 (CLP 78,49) por mensaje entregado;
    - utility y service: USD 0,02 (CLP 17,66);
    - service gratis solo los primeros 1.000 mensajes al mes por número.
  - Meta retira el marketing de la Cloud API [V: …/marketing-messages/overview]:
    - las cuentas creadas desde el **13-abr-2027** ya no pueden enviar marketing por la Cloud API;
    - el **13-oct-2027** se apaga para todas.
    - El marketing tiene que ir por la Marketing Messages API, con límites dinámicos por usuario (error 131049, esperar 24 h).
  - Con D14 y D18 (plataforma, líneas 746–748), Hefesto intermedia vía Twilio con un cupo por plan.
  - **[no lo sé]:** si Twilio expone la Marketing Messages API.
- **Wallet:**
  - **Apple Wallet:**
    - Requiere Apple Developer Program de organización: USD 99 al año, D-U-N-S, persona jurídica y sitio web [V: developer.apple.com/programs/enroll].
    - Cada pase se firma con un Pass Type ID y su certificado. Para actualizarlo hace falta un web service propio más push de APNs. **No necesita una app iOS** [V: developer.apple.com/documentation/walletpasses].
    - Depende de D8b (razón social), que sigue abierta.
    - **[no lo sé]:** si Apple permite que un solo Pass Type ID de Hefesto firme pases con la marca de muchos comercios.
  - **Google Wallet:**
    - La cuenta emisora es gratis en lo que leí.
    - Para pasar a producción hay que pedir «publishing access», que revisa Google [V: developers.google.com/wallet/retail/loyalty-cards].
    - Tope de 3 avisos por pase cada 24 h [V-3º: resumen de la página].
    - **[no lo sé]:** si Chile tiene pases habilitados.
  - **Wallet sirve como canal gratuito:** una actualización del pase («te faltan 2 sellos») llega al teléfono sin pagarle a Meta.

### Legal (texto vigente)

- **Ley 19.628, art. 4, que rige hoy:** el uso de datos para marketing requiere consentimiento **expreso, informado y por escrito**, revocable [V: idNorma=141599]. El art. 3 da derecho a oponerse al uso con fines de publicidad.
  - Con la Ley 21.719 (desde el 15-oct-2027), el consentimiento debe ser libre, informado, específico por finalidad, previo e inequívoco. Se revoca por un medio equivalente y gratis, y la carga de probarlo es del responsable (art. 12) [V: idNorma=1209272].
  - Excepción útil del art. 12: cuando los datos son la única contraprestación de un beneficio gratuito, el consentimiento no se presume forzado. Es el caso del programa.
  - **Consecuencia:** casillas separadas y sin marcar para programa, correo promocional, WhatsApp promocional y segmentación.
- **Segmentar es perfilar.** El art. 2 w incluye en «perfiles» predecir preferencias. Por eso:
  - hay derecho de oposición al marketing directo, perfiles incluidos (art. 8 b);
  - hay derecho a no ser objeto de decisiones automatizadas con efecto significativo (art. 8 bis).
  - Un cupón distinto por segmento probablemente no llega a «significativo», pero la segmentación debe ser explicable y desactivable por persona.
  - **Portabilidad (art. 9):** aplica, porque la base es el consentimiento.
- **El RUT no tiene régimen especial.** Es un identificador común y lo cubre la minimización: **opcional**, y nunca la única forma de identificarse.
- **Menores (art. 16 quáter):**
  - menores de 14 años: consentimiento de padres o cuidadores;
  - de 14 a 17 años: reglas de adulto, salvo los datos sensibles de menores de 16.
  - **Consecuencia:** declaración de mayoría de edad al inscribirse. Prudencia propia: sin perfiles a menores.
- **Ley 19.496, art. 28 B:** todo envío promocional por correo lleva asunto, remitente y una dirección para pedir la suspensión; en «mensajería telefónica», una forma expedita de baja. La prohibición rige **desde la solicitud**, sin plazo de gracia. No exige opt-in, pero la Ley 19.628 sí [V: idNorma=1160403].
- **«No Molestar» (D. 62/2019, Economía):** el proveedor debe consultar la plataforma de SERNAC antes de cada campaña (art. 5). Usarla no reemplaza la baja propia (art. 6) [V: idNorma=1142343].
  - SERNAC no nombra WhatsApp; entra razonablemente como «mensajería telefónica».
  - **[no lo sé]:** si la plataforma tiene una API para consultarla en forma automática.
- **Promociones:** sellos, puntos y cupones calzan en «promociones» (art. 1 N°7). El art. 35 exige informar bases y duración, y lo ofrecido es exigible.
  - No encontré ninguna norma ni circular de SERNAC sobre puntos o su vencimiento [no lo sé].
  - **Consecuencia:** bases versionadas y aceptadas al inscribirse; cambiar las reglas no puede quitar puntos ya ganados sin aviso.

## Preguntas para César

1. **¿Vuelve envía WhatsApp promocional?**
   - (a) **Solo entrante.** El cliente escanea un QR en la caja o escribe «PUNTOS» a `wa.me` y recibe una respuesta de servicio: saldo y enlace a su tarjeta. Las promociones van por correo y Wallet. Costo cercano a cero (1.000 mensajes de servicio gratis por número al mes) y sin tocar el bloqueo de marketing de R7.
   - (b) También campañas salientes por plantilla de marketing: CLP 78 por mensaje entregado, dentro del cupo D14. Exige extender R7 con una categoría `marketing` separada, la Marketing Messages API y confirmar que Twilio la soporta.
   - **Recomiendo (a) en el MVP** y (b) en una fase 2, con su propio plan sellado. Mismo espíritu que Studio, y R7 no se reabre antes de fusionarse.
2. **¿Qué Wallet en el MVP?**
   - (a) Tarjeta web: enlace firmado con QR, agregable a la pantalla de inicio. Sin cuentas de terceros.
   - (b) Más Google Wallet: gratis, pero espera la aprobación de Google.
   - (c) Más Apple Wallet: USD 99 al año más D-U-N-S, bloqueado por D8b. Falta confirmar si un solo Pass Type ID sirve para todos los comercios.
   - **Recomiendo (a) y (b) en el MVP, y (c) apenas exista la razón social.** Apple es la mitad del mercado: sin él, «Wallet» no se puede anunciar.
3. **¿Con qué se identifica el cliente en la caja?**
   - (a) RUT: familiar en Chile, pero es el dato más sensible a la minimización y facilita cruzar datos.
   - (b) Teléfono: sirve para WhatsApp, pero también es dato personal y cambia.
   - (c) QR de la tarjeta, con teléfono o RUT como búsqueda opcional.
   - **Recomiendo (c).** El RUT queda opcional (el nombre del producto debería dejar de decir «por RUT»). Además, el `Customer` del POS hoy tiene RUT sin teléfono (`lib/pos.ts:3`) y el de Reservas, teléfono sin RUT (`lib/domain.ts:18`): la pieza común Clientes (P1) tiene que unificarlos.
4. **¿Qué mecánica entra primero?**
   - (a) Sellos («el 10° café gratis») más cupones de cumpleaños y de reactivación.
   - (b) Puntos por monto con canje en catálogo.
   - (c) Las dos, configurables.
   - **Recomiendo (a).** Es lo que pide el comercio de barrio, no exige contabilizar un pasivo de puntos y las bases son cortas. (b) va en fase 2.
5. **¿Cómo se vende, frente a Bsale que incluye puntos en 1,9 UF?**
   - (a) Incluido en Intermedio, que ya trae POS y R7, y complemento para Básico con Reservas.
   - (b) Complemento de pago en todos los planes.
   - **Recomiendo (a).** Cobrar aparte algo que el competidor directo regala no vende.

## Enfoques de construcción

- **A. Módulo `fidelizacion` del núcleo, en la isla (recomendado).**
  - Escucha los eventos de dominio `VentaRegistrada` (POS) y `ReservaCompletada` (Reservas): hoy son la acción `sale` en `lib/pos.ts:188` y la transición a `Completada` en `lib/domain.ts:23`.
  - Máquina de estados de cupón con `hefesto-statemachine`.
  - Consentimiento propio, por finalidad y canal, con el mismo patrón de `whatsapp_consents` de R7.
  - Envío de correo desde la isla y emisión de pases detrás de un puerto `EmisorDePase` (web, Google, Apple).
- **B. Programa multi-tenant en Central.** Rompe la regla 2 de §6.1 («lo gratis no crea isla ni trata datos de terceros») y §5.3: Central no guarda clientes finales. **Descartar.**
- **C. Campañas en un servicio gestionado (Mautic/Listmonk) y solo las reglas en el núcleo.** Tiene dos problemas:
  - parte el consentimiento en dos sistemas;
  - Mautic restringe su marca (informe de servicios gestionados, 30-nov).
  - Sirve como canal de correo masivo para Premium, no como base.

## MVP vendible

**Entra:**
- Inscripción en la caja o la reserva, o con un QR. Casillas por finalidad sin marcar, declaración de mayoría de edad y bases versionadas.
- Sellos por compra o por reserva completada, con anulación (la anulación o devolución del POS revierte el sello).
- Cupones de cumpleaños y de reactivación por inactividad de N días, con reglas fijas, sin IA.
- Tarjeta web con QR y Google Wallet.
- WhatsApp solo entrante: «PUNTOS» y «BAJA».
- Correo promocional con asunto, remitente y baja en un clic (art. 28 B).
- Lista de supresión permanente y carga manual del listado «No Molestar».
- Atribución: ventas con cupón canjeado, por campaña.
- Exportación y supresión por el panel ARCOP (`hefesto-laravel-arcop-panel`).
- Panel Filament del comercio y vista Inertia del cliente final, con parada ante César.

**Queda fuera:**
- WhatsApp marketing saliente y Apple Wallet (fase 2).
- Puntos por monto y catálogo de canje.
- Segmentos en lenguaje natural con R8: es perfilamiento y saca datos hacia un LLM. R8 hoy es solo de consulta y por herramientas (spec R8, D1).
- Coaliciones entre comercios.
- Cashback en dinero.

**Riesgos legales y su mitigación:**
- **Marketing sin consentimiento:** la Ley 19.628, art. 4, lo exige hoy por escrito. Sin casilla vigente por canal no sale nada; la regla vive en el código, igual que en R7.
- **Baja que no se respeta:** la supresión se revisa en el momento del envío, no solo al encolar; test incluido.
- **Perfilamiento:** solo reglas explicables, oposición por persona y ningún dato hacia un LLM.
- **Menores:** bloqueo a los menores de 14 sin un adulto responsable.
- **Fuga de datos entre comercios:** una isla por comercio, sin tablas de clientes en Central. Anti-objetivo con test.
- **Promociones:** bases publicadas y versionadas; plantillas revisadas por abogado.
- **PII:** RUT, teléfono y correo con `EncryptedSeguro` y hash de búsqueda (P1); logs sin datos personales.

## Tamaño y dependencias

**Tamaño:** **M** (3–5 semanas) para el módulo. Sale **L** si se cuenta el porte del POS y de Reservas, sin los cuales no tiene datos de origen.

**Bloqueantes:**
1. Patrón `presets/modulos/` en `develop` (no está).
2. P1 Clientes (RUT y PII cifrada), que unifica el `Customer` del POS y el de Reservas.
3. POS portado al núcleo (orden, paso 2) o Reservas portada (paso 3). Reservas puede llegar primero si el POS se atrasa.
4. R7 fusionado en `develop`: hoy solo está en `feature/r7-whatsapp-spec`. La fase 2 necesita además R7 con marketing, D18 (Twilio) y PU-4 Derechos para el cupo D14.
5. R2, solo para atribuir con la boleta. Sin R2, se atribuye por la venta del POS.
6. D8b (razón social), para Apple (D-U-N-S) y para la verificación de empresa en Meta.

**Reutilización:**
- `hefesto-statemachine` y `packages/hefesto-php/src/StateMachine`.
- `app/Models/Persona.php`, `app/Rules/RutValido.php` y `packages/hefesto-php/src/Chile/Rut.php`.
- El patrón de consentimiento y de webhook firmado de R7.
- El panel ARCOP.
- `BaseLicitud` de `hefesto/laravel-shared`.

**Lo nuevo de verdad:**
- el motor de sellos y cupones con reversa;
- el consentimiento por finalidad y canal más la supresión;
- el emisor de pases;
- la atribución.
