# 09 · Hefesto Turismo: cabañas, hostales y tour operadores locales. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Fuentes:**
- Ficha §2.9 de `hefesto-sistemas-nuevos-propuesta-20261201.md` y sus §0, §4 y §5.
- Plataforma unificada (§6.1 y §6.3), piezas comunes (`hefesto-piezas-comunes`, spec 2026-12-01), spec de arriendos (`hefesto-spec-arriendos`, 2026-12-01), R1 y R2 (`hefesto-cobro-dte-spec`), inventario `mvp-a-nucleo-inventario-20261201.md` y brief 05 (Vuelve).
- MVP `hefesto-reservas-supabase-odoo` y `hefesto-arriendos-supabase-odoo` (`lib/domain.ts`), y `hefesto-scaffold` en `origin/develop` (a62d497a).
- Web oficial (bcn.cl, sii.cl, sernatur.cl, sernac.cl, diariooficial, connect.booking.com, airbnb.com, developers.expediagroup.com) y páginas de proveedores. Todo consultado el 1-dic-2026.

**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en la página del propio proveedor o en un resumen de terceros.
- **[no lo sé]**: no se pudo verificar.

## Lo que entiendo

Turismo es el sistema de una cabaña, un hostal o un lodge chico, de 1 a 20 unidades, que hoy vende por Booking, Airbnb y WhatsApp y lleva la ocupación en un cuaderno. Tiene cuatro dolores:
- la sobreventa entre canales;
- el cobro del abono;
- el documento tributario correcto, incluida la factura de exportación exenta al turista extranjero;
- avisarle al huésped cómo llegar.

Turismo une en su isla un calendario por unidad y por noche, la reserva directa desde su propio sitio, el abono, el registro de huéspedes y el DTE. El dueño es el responsable de los datos y Hefesto el encargado. Se vende junto al rescate del sitio, porque muchas cabañas tienen un WordPress viejo.

## Hallazgos que cambian el diseño

### Invalidan la ficha

- **«Reutiliza Reservas» es falso para el alojamiento.**
  - Reservas cuenta por minutos dentro de un mismo día: profesional, jornada, duración más *buffer* (`hefesto-reservas-supabase-odoo/lib/domain.ts:17`).
  - La pieza `agenda` (P5) hereda ese modelo y exige que la cita termine el mismo día (piezas comunes §8.5).
  - Una estadía es un rango de **noches**: la noche de salida no se ocupa.
  - El patrón que sirve es el de **arriendos**, con ocupación por rango de días, candado por equipo, verificación de traslape en la transacción y garantía en custodia (spec de arriendos §1, §5.1 `arr_ocupaciones` y §5.3).
  - Arriendos usa extremos **inclusivos** (`dias = fin − inicio + 1`, spec §5.3.2). El alojamiento necesita el fin exclusivo, así que no se reutiliza tal cual: se copia el patrón.
- **R2 no emite factura de exportación ni trabaja en otra moneda.**
  - Los tipos de R2 v1 son 33, 34, 39, 41 y 61. La exportación (110–112) es un no-objetivo explícito (spec R2, líneas 30 y 35).
  - Los totales son «enteros CLP» (línea 175).
  - Sin extender R2, **no existe la exención de IVA**, que es el diferenciador central de la ficha.
- **R1 no cobra el abono.** El pago único (Webpay Plus) y el cobro en USD son no-objetivos (spec R1, línea 51). El cobro de un tenant a sus huéspedes es el «Uso 2», que exige comercio propio y el carril P12, fuera del primer hito (líneas 448–456 y 521).
- **No hay conexión directa a las OTA:**
  - **Booking.com tiene pausada la incorporación** de proveedores de conectividad: *"we are pausing integrations with new connectivity providers until further notice"* [V: connect.booking.com].
  - **Airbnb no acepta solicitudes nuevas de API.** Lo afirman respuestas de Airbnb en su foro [V-3º]; en sus páginas oficiales no encontré la frase [no lo sé].
  - **Expedia** publica un proceso de cinco pasos con PCI DSS obligatorio y no dice que esté cerrado [V: developers.expediagroup.com/supply/lodging]. Costo y mínimos: [no lo sé].
  - La ficha ya intuía que hacía falta ser partner. La realidad es más dura: hoy no hay vía directa a las dos OTA que importan.
- **iCal es más limitado que lo supuesto:**
  - Airbnb importa el calendario externo **cada 3 horas** y solo maneja noches bloqueadas, sin precio ni datos del huésped [V: airbnb.com/help/article/99].
  - Booking.com acepta iCal solo con **20 tipos de habitación o menos y una unidad por tipo** [V-3º: fragmento de su ayuda oficial; la página dio 403].
  - **Consecuencia:** iCal sirve para cabañas, donde cada cabaña es su propio tipo, pero no para un hostal con 6 habitaciones dobles iguales. Además deja ventanas de horas en que se puede vender la misma noche dos veces.
- **Los tour operadores no comparten la exención.** El N°17 es solo para hoteles y arriendos amoblados. El SII califica al tour operador como intermediación gravada (Oficio 2278/2018) y solo recupera IVA si Aduanas califica el servicio como exportación [V: sii.cl/destacados/exportador_servicios]. Una agencia que facturó exento sin ser hotelera perdió ante el tribunal tributario [V-3º: jj4349/2016]. Además, el producto de tours es otro: cupos por salida, guías y punto de encuentro.
- **Multi-idioma no existe en el núcleo.** `git grep` sobre `origin/develop/presets` no encuentra i18n, y tampoco hay nada de iCal. Es trabajo nuevo, no reutilización.

### Legal y tributario (texto vigente)

- **Registro SERNATUR (Ley 20.423 y DS 19/2018 de Economía):**
  - El art. 34 lo hace **obligatorio para el alojamiento turístico** (cabañas, hostal, hostel, B&amp;B, lodge, departamentos turísticos, camping) **y para el turismo aventura**. Para agencias y tour operadores es voluntario [V: manual SERNATUR de formalización; texto de la ley de 2020].
  - Multas del art. 50: alojamiento sin registro, 5–10 UTM; turismo aventura sin registro, 5–20 UTM; turismo aventura sin los estándares de seguridad, 25–35 UTM. Se denuncia ante el Juzgado de Policía Local [V]. **[no lo sé]** si hubo reformas después de 2020.
  - El **DS 69/2026** (DO 13-ago-2026) reemplazó el art. 21 del reglamento: el registro pasa a ser requisito para participar en programas, ferias y difusión de SERNATUR [V: diariooficial, 13-ago-2026].
  - Que deba mostrarse el número de registro en la publicidad: [no lo sé]. Sí está verificado que la inspección revisa que las tarifas se publiquen **en pesos y con impuestos incluidos** [V: manual SERNATUR].
  - **Consecuencia:** Turismo pide el número de registro al configurar el negocio, lo muestra en el sitio y avisa si falta. Es un gancho de venta: «formalízate con nosotros».
- **Exención de IVA al turista extranjero (DL 825, art. 12 E N°17):**
  - Exime los ingresos **en moneda extranjera** de empresas hoteleras **y de quienes arriendan inmuebles amoblados**, inscritos en el registro del SII, por servicios a turistas extranjeros sin domicilio ni residencia en Chile [V: bcn.cl idNorma=6369, versión 5-feb-2026].
  - Los arriendos amoblados los agregó la Ley 21.210 de 2020 [V-3º]. Eso supera el Oficio 609/2015, que negaba la exención a las cabañas [V].
  - Cubre alimentación, lavandería y otros servicios **solo si se prestan junto con el alojamiento** (Circular 37/2014) [V].
  - Se documenta con **factura de exportación en moneda extranjera** que identifica al turista y su calidad de turista al ingresar (Oficio 3282/1999) [V].
  - El formato DTE del SII (feb-2026) trae un código de hotelería y el tipo de documento del turista [V-3º]. Que el tipo sea el 110: [no lo sé], no lo abrí.
  - Si un pago con tarjeta extranjera **en pesos** califica: [no lo sé].
  - **Consecuencia:** la exención necesita tres cosas: un tenant inscrito en el registro del SII, una reserva en USD con el dato de pasaporte y residencia, y R2 con el tipo 110. Sin cualquiera de ellas, la reserva va con IVA. La regla la valida un contador antes de construir.
- **IVA del arriendo de cabañas:** el arriendo de inmuebles amoblados está gravado (DL 825, art. 8 g) [V]. Si es habitual, obliga a iniciar actividades y a emitir **boleta o factura** [V: sii.cl FAQ 001_130_0793]. Airbnb y Booking pagan IVA solo sobre su comisión (art. 8 n); el IVA del alojamiento es del anfitrión [V el texto legal, mi interpretación para las OTA]. Airbnb informa al SII el RUT y los montos del anfitrión dos veces al año [V-3º: su ayuda 3102]. Es otro gancho: el anfitrión informal queda visible ante el SII.
- **Registro de huéspedes para la PDI:** la Ley 21.325 no obliga a los alojamientos a informar a los extranjeros [V, solo esa ley]. Otra norma que lo exija: [no lo sé]. **Consecuencia:** se guarda solo lo que exige la factura de exportación (documento, país, calidad de turista) y lo que el dueño declare necesario, no una «ficha policial».
- **Ley 19.496 en la reserva en línea:**
  - El retracto de 10 días (art. 3 bis b) aplica a servicios contratados a distancia, salvo que el proveedor lo **excluya** de forma clara y destacada **antes de pagar**. Sin la confirmación escrita del art. 12 A, el plazo sube a 90 días [V: texto publicado por SERNAC].
  - Precio total visible antes de contratar (art. 30) y en moneda de curso legal, pudiendo agregar otra (art. 32) [V].
  - **Consecuencia:** el precio se muestra en CLP con IVA (o en CLP y USD para el extranjero). La política de cancelación y la exclusión del retracto se aceptan antes de pagar, y la confirmación se envía por escrito. Choca de frente con la tarifa en USD de la exención: hay que mostrar las dos monedas.

### Mercado (precios publicados, sin IVA salvo que se diga)

- **Proveedores chilenos que ya emiten factura de exportación:**
  - **HotelDrive** emite boleta, factura y exportación vía Bsale; sin precio [V-3º: hoteldrive.cl/pms-chile].
  - **HotelTec** emite DTE automáticos, incluida la exportación; sin precio [V-3º: hoteltec.cl].
  - **Paxer** cobra por volumen de DTE desde USD 20 al mes; la **factura de exportación es un módulo aparte de 0,5 UF al mes** [V-3º: paxer.ai/facturacion-chile-planes].
- **Baratos sin DTE propio:** **HostManager** cobra de CLP 12.000 a 24.000 al mes para cabañas y de CLP 49.990 a 229.990 para hoteles. Pide «tu propio proveedor de facturación» aparte [V-3º: hostmanager.cl].
- **Con boleta y factura pero sin exportación ni channel manager:** **DoliOne**, desde 2 UF al mes [V-3º: dolione.com].
- **Regionales e internacionales:**
  - **Pxsol** cobra CLP 55.400 al mes por módulo (PMS, motor y channel), sin SII [V-3º].
  - **Cloudbeds** tiene DTE vía el socio SiFactura, «en piloto» [V-3º].
  - Ni **Beds24** (€14,90 por cuenta + €3 por habitación), ni **Smoobu** (desde €29), ni **Sirvoy**, ni **Bókun** (tours, desde USD 49 + 1,5%) hablan del SII [V-3º].
- **Capa de canales comprable:** **Channex WhiteLabel** cuesta **USD 130 al mes fijos más USD 0,50 por unidad vacacional o USD 7 por hotel**, sin comisión, con 78 canales (Booking, Airbnb, Expedia) y sandbox gratis. Pasar a producción exige su certificación y la autorización de cada cuenta OTA [V: channex.io/pricing]. Su estatus de partner ante cada OTA: [no lo sé].
- **Consecuencia:** el diferenciador de la ficha («las globales no emiten DTE ni aplican la exención») sigue siendo cierto frente a las globales, pero **no frente a HotelDrive, HotelTec ni Paxer**. Lo que sí diferencia:
  - sitio propio rescatado más motor de reserva directa sin comisión;
  - exención con la regla validada en código (moneda, documento y registro), no un PDF a mano;
  - WhatsApp R7 y Vuelve en la misma isla;
  - precio en un solo plan.
  Frente a HostManager a CLP 12.000, Hefesto no compite por precio.

## Preguntas para César

1. **¿Qué segmento entra?**
   - (a) Solo alojamiento: cabañas, hostales y lodges.
   - (b) Alojamiento más tour operadores.
   - (c) Dos productos separados.
   - **Recomiendo (a).** Tours tiene otro régimen tributario (sin exención, intermediación gravada), registro voluntario salvo turismo aventura, y otro modelo: cupos por salida, guías y la seguridad del turismo aventura. Tours queda como vertical aparte, más tarde, comparando contra Bókun.
2. **¿Cómo se evita la sobreventa con las OTA?**
   - (a) Solo iCal de entrada y salida, con aviso explícito del riesgo. Gratis, pero no sirve a hostales con habitaciones iguales en Booking y deja ventanas de hasta 3 h.
   - (b) iCal en el MVP, y **Channex WhiteLabel** como puerto `CanalDeVenta` cuando haya clientes que lo paguen. Da tarifas y reservas reales con Booking, Airbnb y Expedia. Costo fijo de USD 130 al mes más USD 0,50–7 por propiedad; exige un encargo de tratamiento con un tercero extranjero.
   - (c) Ser partner directo de cada OTA: **descartado**, porque Booking está pausado y Airbnb cerrado.
   - **Recomiendo (b).** El MVP se vende a cabañas (una unidad por tipo); el complemento «Canales» llega cuando haya suficientes clientes para absorber el fijo.
3. **¿La exención de IVA entra en el MVP?**
   - (a) Sí: extender R2 con el tipo 110 y el monto en moneda extranjera. Depende de que el proveedor de D0 (OpenFactura o Bsale) emita 110 [no lo sé] y del visto bueno de un contador.
   - (b) No: el MVP emite 39/33 con IVA y marca «posible exento» con los datos del turista, para que el contador emita fuera. Exportable en CSV.
   - **Recomiendo (b) en el MVP y (a) en la fase 2**, como carril R2 propio con vectores firmados por el contador. Aplicar mal la exención es el riesgo tributario más alto del sistema, y es del cliente.
4. **¿Cómo paga el huésped el abono?**
   - (a) Transferencia o tarjeta del propio negocio, registrada a mano en `caja` (P3), con plazo de pago y liberación automática de la reserva si vence.
   - (b) Link de pago del comercio propio del tenant (R1 Uso 2 más pago único y P12): automático, pero bloqueado hasta P12.
   - (c) Pagar a través de Hefesto: **descartado**, convierte a Hefesto en facilitador de pagos (R1 §7.3).
   - **Recomiendo (a) en el MVP.** Para la exención, el cobro en USD también se registra a mano (cuenta en dólares o POS del negocio).
5. **¿Cómo se vende?**
   - (a) Complemento «Alojamiento» de 0,5–1 UF sobre Básico (1,5 UF): queda en 2–2,5 UF, unas cuatro veces HostManager.
   - (b) Paquete de rubro «Turismo» (§6.3): rescate del sitio (8 UF único) más Básico más Alojamiento, vendido como «tu sitio con reservas sin comisión».
   - **Recomiendo (b).** El argumento es la comisión que deja de pagarle a Booking (15–18% [supuesto, no verificado]) y el DTE, no el precio del PMS.

## Enfoques de construcción

- **A. Módulo `alojamiento` del núcleo, en la isla (recomendado).**
  - Patrón `presets/modulos/alojamiento`, prefijo `alo_`.
  - Unidades y tipos de unidad; ocupación por noche con el **mismo contrato que `arr_ocupaciones`** (candado por unidad, traslape en la transacción, test de carrera, exclusión con `btree_gist` solo como refuerzo, B-P8), pero con fin exclusivo.
  - Tarifas por temporada y estadía mínima.
  - Reserva con máquina de estados (`hefesto-statemachine`).
  - El abono y la garantía como `Cobrable` de `caja` (B-P1, B-P2).
  - Huéspedes en `clientes` (P1), con datos de viaje en una tabla propia cifrada y registrada como `FuenteDeDatosDelCliente` (anexo C, V4).
  - Puertos `CanalDeVenta` (iCal ahora, Channex después) y `EmisorDte` (R2).
- **B. Extender `agenda` (P5) con días completos.** Rompe la invariante «termina el mismo día» de la pieza que ya usan veterinaria y taller, y mezcla dos modelos de disponibilidad. **Descartar.**
- **C. Revender un PMS o channel manager (Channex o Beds24) y poner solo DTE y sitio encima.** Es más rápido, pero los datos del huésped viven fuera de la isla, hay costo por propiedad desde el primer cliente y el producto no es propio. Sirve como capa de canales (pregunta 2), no como base.

## MVP vendible

**Entra:**
- Unidades (cabaña o habitación) con capacidad, fotos y servicios.
- Calendario por noche sin doble reserva bajo concurrencia.
- Tarifas por temporada, por noche y por persona extra, con estadía mínima y precio en CLP con IVA.
- Motor de reserva directa en el sitio (Inertia, con parada ante César) en español e inglés:
  - política de cancelación y exclusión del retracto aceptadas antes de enviar;
  - confirmación por correo;
  - throttle, ip_hash y CSRF.
- Abono con plazo: la reserva queda «pendiente de abono» y se libera sola al vencer. Pago registrado en `caja`.
- iCal de entrada y salida por unidad. URL de exportación firmada y rotable; importación con lista blanca de hosts de OTA (contra **SSRF**: el cliente no decide a qué host se conecta el servidor) y tope de tamaño.
- Aviso de conflicto cuando un iCal entrante pisa una reserva propia.
- Registro de huéspedes mínimo: titular, acompañantes solo en número, y país más documento solo si el titular es extranjero.
- Check-in en línea con un enlace firmado que reúne datos de llegada y aceptación de las reglas de la casa.
- Boleta 39 o factura 33 vía R2 al pagar el saldo, y marca «posible exento» con exportación CSV.
- Número de registro SERNATUR en la configuración y en el sitio.
- Mensajes utility por WhatsApp (R7) con confirmación e instrucciones de llegada, solo con consentimiento del huésped.
- Panel Filament del dueño.

**Queda fuera:**
- Channex y tarifas sincronizadas con las OTA (fase 2).
- Factura de exportación 110 y cobro en USD automatizados (fase 2, con contador).
- Tours y actividades.
- Links de pago (P12).
- Cerraduras inteligentes.
- Revenue management.
- Marketing por WhatsApp (Vuelve fase 2).
- Más idiomas que español e inglés.

**Riesgos legales y su mitigación:**
- **Exención de IVA mal aplicada:** en el MVP no se emite exento; la fase 2 trae vectores firmados por un contador y una guarda que exige el registro del SII, la moneda extranjera y el documento.
- **Retracto y cancelación (Ley 19.496):** textos revisados por abogado; la aceptación se guarda con versión y fecha; precio en CLP con impuestos.
- **Pasaporte y datos de viaje:**
  - base de licitud: obligación legal, solo cuando hay factura de exportación; ejecución del contrato para el resto (Ley 21.719, art. 13, desde el 15-oct-2027; hoy Ley 19.628);
  - cifrado con `EncryptedSeguro`, sin copia del documento escaneado por omisión;
  - conservación ligada al plazo tributario (decisión D2 de piezas comunes) y supresión por el panel ARCOP.
- **Menores:** no se registran sus datos personales, solo el número de acompañantes.
- **Encargo con terceros:** contrato con Channex en la fase 2 (transferencia internacional) y aviso en la política del tenant.
- **Términos de las OTA:** iCal es una función pública de cada OTA. No se hace *scraping* ni se usan credenciales del anfitrión en Booking o Airbnb (anti-objetivo).
- **Fuga entre tenants:** una isla por negocio y URL de iCal con token por unidad; test de aislamiento.

## Tamaño y dependencias

**Tamaño: M alto (6–8 semanas)** para el MVP, no M a secas. Los motivos son el modelo de noches con concurrencia, el motor público bilingüe, iCal y el check-in. La fase 2 (Channex más la exportación 110) suma otro **M**.

**Bloqueantes:**
1. Patrón `presets/modulos/` en `develop`: hoy no está (`git ls-tree origin/develop presets/`).
2. Piezas comunes `comun`, `clientes` (P1), `articulos` y `documentos` (P2/P6) y `caja` (P3), en ese orden (piezas comunes §12). Hoy no hay código.
3. Spec de arriendos aprobada y su contrato de ocupación construido. Es el patrón que se copia; si arriendos llega primero, se extrae una pieza «ocupación por rango» en una v2 (como P7 del anexo B).
4. R2 D0 y D1 para la boleta y la factura. Para la fase 2, R2 con el tipo 110 y moneda extranjera: hoy es un no-objetivo.
5. R7 fusionado en `develop` (hoy solo en `feature/r7-whatsapp-spec`).
6. Rescate del sitio (R3/R4) para el paquete; PU-4 Derechos para venderlo como complemento.
7. Contador que valide la regla del N°17 y el formato del DTE de exportación; abogado para la política de cancelación.

**Reutilización:**
- `hefesto-statemachine` y `packages/hefesto-php/src/StateMachine`.
- `hefesto-chile`: `iva`, `checkout` y `rut`.
- `app/Models/Persona.php`, `app/Rules/RutValido.php` y `BlindIndex`.
- El contrato de ocupación y garantía de arriendos (spec §5.1, §5.3 y §5.5).
- `Cobrable`, `FuenteDeDatosDelCliente` y `PropagaSupresion` (piezas comunes, anexos B y C).
- El patrón de consentimiento de R7 y el enlace firmado del receptor de R2.
- Vuelve (05) para huéspedes que regresan, solo después de su MVP.
- `reservas-odoo` (7 modelos) sirve solo como referencia de lista de espera y reglas multiempresa.

**Lo nuevo de verdad:**
- inventario por noche con tarifas por temporada;
- el motor público bilingüe;
- iCal con defensa contra SSRF;
- el check-in en línea;
- la regla de la exención de IVA y la factura de exportación (fase 2).
