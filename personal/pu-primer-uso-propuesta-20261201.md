# Plataforma unificada: primer uso, desde la llegada hasta el primer valor

Fecha: 1-dic-2026. Entidad: Hefesto. Solo lectura: no se tocó ningún repo.
Base: `hefesto-plataforma-unificada/docs/superpowers/specs/2026-11-30-plataforma-unificada-design.md` (§4, §5, §6,
§7, §8, §9, §11, §12). Este informe no repite M1–M12; cuando una propuesta se apoya en una de ellas, la cita.

Convenciones:
- **[PANTALLA NUEVA]**: pantalla nueva de la app pública (Inertia + React). Su diseño se le muestra a César antes de integrarlo.
- **[DECISIÓN CÉSAR]**: decisión de negocio, no técnica.
- Costo: **C** chico (días), **M** mediano (1–3 semanas de un carril), **G** grande (más de un carril o depende de otra línea).
- «No verificado» quiere decir que no encontré fuente oficial. En esos casos no doy la cifra.

---

## 1. Resumen

La spec resuelve bien lo difícil (identidad, aislamiento, órdenes, derechos, cobro, legal), pero casi no describe los
primeros diez minutos. Hoy el recorrido escrito es: llega → escribe su dominio → crea cuenta → **verifica el dominio**
→ recibe el diagnóstico (§4.1). Eso tiene tres problemas:

1. **El primer valor llega después de la tarea más difícil.** Verificar un dominio (TXT o archivo) es justo lo que un
   dueño de pyme no sabe hacer, y muchas veces depende de un tercero (el sobrino, la agencia, NIC Chile). Los mejores
   dejan probar primero y piden la verificación después. Stripe deja todo nuevo en un *sandbox* y pide la
   verificación del negocio solo para operar en vivo. Shopify deja saltarse el cobro y el cuestionario al crear la tienda.
2. **Si el negocio no tiene sitio, no hay puerta de entrada.** Todo el embudo (§4.1, §7 «Diagnostica tu sitio
   gratis») parte de un dominio existente.
3. **En el primer pago no hay valor inmediato.** Contratar Básico crea una orden que hoy tarda «hasta 1 día hábil»
   con una persona en el medio (§5.4). Frente a Vercel o Shopify, que entregan algo funcionando en minutos, esa
   espera se vive como un vacío si el panel no la llena con trabajo útil.

Las diez mejoras de mayor efecto están en §4. El borrador de «§13 Primer uso» para pegar en la spec está en §5.

---

## 2. Qué hacen hoy los mejores (verificado el 1-dic)

| Producto | Qué pide al registrarse | Prueba / gratis | Primer paso guiado | Fuente |
|---|---|---|---|---|
| Shopify | Correo y contraseña, o Google/Apple/Facebook. Cobro **opcional** («Skip»). Cuestionario de rubro **opcional** | Prueba de duración variable («can vary»). Se puede elegir plan durante la prueba sin cobro hasta el final. Si al terminar no hay plan, la tienda queda congelada | Guía de configuración y listas de chequeo | [setup-steps](https://help.shopify.com/en/manual/intro-to-shopify/initial-setup/setup-steps), [free-trial](https://help.shopify.com/manual/intro-to-shopify/pricing-plans/free-trial) |
| Shopify (passkeys) | Las passkeys del comerciante se crean después, en Seguridad; según un análisis externo no sirven para registrarse | — | — | [passkeys](https://help.shopify.com/en/manual/your-account/logging-in/passkeys), [Corbado](https://www.corbado.com/blog/shopify-passkeys) (externo) |
| Shopify Sidekick | — | — | Asistente IA dentro del admin, en cualquier página y en móvil; **no cambia nada sin aprobación** | [Sidekick](https://help.shopify.com/en/manual/ai-powered-tools/sidekick) |
| Shopify Store Migration | — | — | Importa productos y clientes de Square, WooCommerce, Wix, Etsy y otros, por CSV o conexión directa. No migra redirecciones ni pedidos | [app](https://apps.shopify.com/store-migration) |
| Stripe | Cuenta, y entra a un **sandbox**. La verificación del negocio (KYC) se exige solo para operar en vivo | Sandbox sin límite | «Account checklist» antes de salir en vivo. Recomienda passkeys o llaves de seguridad como 2FA | [activate](https://docs.stripe.com/get-started/account/activate), [sandboxes](https://docs.stripe.com/sandboxes) |
| Square | Teléfono o correo; tipo de negocio. Hardware opcional | Plan **Free** de $0 al mes (EE. UU.) y prueba de 30 días de Plus que **baja sola** a Free si no se elige plan | Activación en línea o en la app | [sign up](https://squareup.com/help/us/en/article/4955-sign-up-for-square-point-of-sale), [precios retail](https://square.com/us/en/point-of-sale/retail/pricing) |
| Square (importación) | — | — | Plantilla de planilla en blanco y exportación de la biblioteca. Recomienda Excel antes que CSV | [import](https://squareup.com/help/us/en/article/5153-import-and-export-your-item-library-with-square-for-retail) |
| Linear | Correo de trabajo y espacio | — | **Espacio de demostración** con datos; los cambios quedan en el navegador y se pierden al recargar | [start guide](https://linear.app/docs/start-guide) |
| Notion | Tres preguntas de uso que filtran unas 5 plantillas | — | Espacio precargado según la respuesta | [Candu](https://candu.ai/blog/how-notion-crafts-a-personalized-onboarding-experience-6-lessons-to-guide-new-users) (externo, no verificado en el producto) |
| Vercel | Cuenta Git | — | Plantilla con «Deploy» de un clic; registro de construcción **en tiempo real**; estado «Queued» visible cuando hay cola | [template](https://vercel.com/docs/getting-started-with-vercel/template), [logs](https://vercel.com/docs/deployments/logs), [build queues](https://vercel.com/docs/builds/build-queues) |
| Odoo Online | Demo compartida **sin registro** que dura unas horas; prueba con registro (15 días según fuentes externas) | Ver izquierda | — | [Odoo Online docs](https://www.odoo.com/documentation/19.0/administration/odoo_online.html); 15 días: [Packt](https://subscription.packtpub.com/book/business-and-other/9781800200067/2/ch02lvl1sec06/using-an-odoo-saas-trial-database) (externo) |
| Bsale (Chile) | No verificado (el formulario de alta no está descrito) | «Prueba gratis de 30 días», «Sin tarjetas asociadas». También «Agenda una reunión» y tour guiado | Soporte local por teléfono, chat, WhatsApp, correo y centro de ayuda | [bsale.cl](https://www.bsale.cl/) |
| Tiendanube | Correo, contraseña y nombre de la marca | En Chile, 7 días gratis en planes de pago. El plan gratis solo existe en Argentina y México | Cinco pasos: diseño, primer producto, pagos, envíos | [blog](https://www.tiendanube.com/blog/tiendanube-gratis/) |
| Tiendanube (importación) | — | — | Carga masiva **solo CSV** (no xlsx), hasta 20.000 filas, UTF-8; las imágenes no van en el CSV; página de errores comunes | [carga masiva](https://ayuda.tiendanube.com/es_ES/122710-importar-y-exportar-productos/como-cargar-una-gran-cantidad-de-productos), [errores](https://ayuda.tiendanube.com/es_MX/122710-importar-y-exportar-productos/errores-comunes-de-la-carga-masiva) |
| Alegra | No verificado para Chile | 15 días «sin configurar métodos de pago» (blog y ficha de la app; no es la página chilena) | — | [App Store](https://apps.apple.com/us/app/id1084859936) |
| Nubox | **No verificado**: no encontré página oficial del alta. Una guía externa dice que hay prueba gratis | — | — | [guiadesoftware](https://www.guiadesoftware.com/software/nubox) (externo) |

Normas y umbrales:
- WCAG 2.2, criterio 3.3.8 (autenticación accesible, AA): pegar un código cumple. Las cajas separadas por dígito
  que no aceptan pegar el código completo son el ejemplo de falla. [W3C](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html),
  [F109](https://w3.org/WAI/WCAG22/Techniques/failures/F109).
- INP bueno ≤ 200 ms y malo > 500 ms, medido en el percentil 75 y separado por móvil y escritorio. [web.dev](https://web.dev/articles/inp).
- Ley 19.496, art. 12 A: en la contratación electrónica, acceso a las condiciones antes de contratar y confirmación
  posterior. **No obtuve el texto literal**: el sitio de BCN no cargó. Fuentes: [SERNAC](https://sernac.cl/portal/609/w3-propertyvalue-58906.html),
  [UDP](https://derechodelosnegocios.udp.cl/cms/wp-content/uploads/2021/04/La-formación-del-consentimiento-en-contratos-por-internet.-Términos-condiciones-y-coronavirus.-1.pdf).
- Ley 21.719, art. 3, proporcionalidad: solo los datos necesarios para la finalidad. Texto literal no verificado; ver
  [BCN](https://www.bcn.cl/leychile/navegar?idNorma=1209272) y [Cámara](https://camara.cl/transparencia/leydatospersonales.aspx), que da vigencia desde el 1-dic-2026.

Lo que **no** pude verificar y por eso no afirmo: las secuencias de correos de activación de cada competidor, la
tasa de activación de cualquiera de ellos, el formulario de alta de Bsale, Nubox y Alegra Chile, y si Odoo Online
carga datos de ejemplo en la prueba con registro.

---

## 3. Brechas, una por una

Formato fijo por brecha: spec hoy · qué hacen los mejores · propuesta · costo · fase · métrica · marcas.

### B1. El primer valor depende de verificar el dominio

- **Spec hoy:** §4.1 dice «escribe su dominio, crea la cuenta, verifica el dominio y recibe el diagnóstico». §6.1
  limita el diagnóstico a uno por dominio verificado. §4.2 pone «Verifica tu dominio» como primer paso.
- **Los mejores:** Stripe da el *sandbox* antes del KYC. Shopify deja saltarse el cobro y el cuestionario. Odoo
  ofrece una demo sin registro. En todos, la verificación costosa llega cuando hace falta para operar, no para mirar.
- **Propuesta:** separar el diagnóstico en dos niveles.
  - **Diagnóstico rápido, sin verificar ni registrarse:** determinista y **sin IA**. Mide solo lo público: HTTPS,
    tiempo de carga, si se ve bien en móvil, título y descripción, enlaces rotos de la portada, accesibilidad
    básica. Se muestra en pantalla en menos de 30 s.
  - **Diagnóstico completo, vista previa y todo lo que gasta IA:** piden cuenta y dominio verificado, como hoy.
  - El rápido guarda solo el dominio y un hash de la IP para el tope, sin cuenta. Se borra a los 7 días si nadie
    crea cuenta.
  - **Vector SSRF:** el servidor se conecta a un host que escribió el visitante. Aunque M3 lo exige solo al conectar
    dominios, esta regla va igual aquí: solo `https` al puerto 443, IP resuelta validada al conectar (sin rangos
    privados, de enlace local ni de la propia red de Contabo), sin seguir redirecciones a otro host registrable,
    tope de tamaño y de tiempo, y tope por IP y global.
- **Costo:** M. **Fase:** PU-1 (es parte de «Gratis mínimo»).
- **Métrica:** porcentaje de visitas que ven un diagnóstico rápido; conversión de diagnóstico rápido a cuenta;
  mediana del tiempo entre la llegada y el primer diagnóstico visto.
- **Marcas:** [PANTALLA NUEVA] (resultado del diagnóstico rápido, en la landing o en la app pública).
  [DECISIÓN CÉSAR]: ofrecer valor sin cuenta (costo de máquina y abuso, aunque sin IA el costo es bajo).

### B2. Sin puerta para quien no tiene sitio

- **Spec hoy:** toda puerta (§4.1) y el único botón de la portada (§7.1) suponen un sitio existente. §6.3 define
  paquetes por rubro, pero se entra a ellos con un sitio.
- **Los mejores:** Tiendanube pide solo la marca y guía en cinco pasos para armar la tienda desde cero. Shopify y
  Vercel parten de una plantilla. Notion filtra plantillas según el uso declarado.
- **Propuesta:** un segundo botón, «No tengo sitio: créalo gratis». Lleva a un formulario corto (nombre del
  negocio, rubro, comuna, horario y un contacto público opcional) que genera una vista previa de plantilla por rubro
  en la vitrina, con los mismos topes, marca y purga que la vista previa rescatada (§1, §8). El contacto público es
  dato personal publicado por decisión del titular: se dice en la pantalla y entra en la fila «vitrina» de la tabla de
  tratamientos.
- **Costo:** M (plantillas para los cinco rubros de §6.3 y un generador sin IA, por sustitución).
- **Fase:** PU-1 si entra en «Gratis mínimo»; si no, PU-3 junto con Básico.
- **Métrica:** cuentas creadas por la puerta «sin sitio» y su conversión a Básico, comparadas con las de la puerta
  de rescate.
- **Marcas:** [PANTALLA NUEVA]. [DECISIÓN CÉSAR]: ¿Hefesto vende también a quien parte de cero, o solo rescata?
  Cambia el mensaje de §7.

### B3. Registro: qué se pide y cuándo

- **Spec hoy:** no lo dice. §2 cita el portal (registro, verificación, MFA por correo). M1 trae la passkey para el
  ingreso del Dueño, pero no para el alta. D10 deja la MFA opcional en Gratis.
- **Los mejores:** Shopify pide correo y contraseña o un proveedor social. Tiendanube suma el nombre de la marca.
  Stripe recomienda passkeys como segundo factor. Shopify deja crear passkeys solo después del alta.
- **Propuesta:**
  - El alta pide **solo el correo**. El nombre del negocio se pide en el primer paso útil (el diagnóstico ya lo
    sugiere desde el sitio). RUT, razón social, dirección y teléfono se piden recién al primer pago (para la boleta)
    o al activar WhatsApp. Es el principio de proporcionalidad de la Ley 21.719.
  - **Verificación de correo** con enlace y con un código de 6 dígitos en **un solo campo** que acepta pegar, con
    `autocomplete="one-time-code"` y validez de 15 minutos o más (3.3.8). Se puede seguir usando la app mientras
    tanto: lo único que espera la verificación es lo que gasta o publica.
  - **Passkey ofrecida en el mismo alta** («Entra la próxima vez con tu huella o tu cara»), sin contraseña. El
    correo queda de respaldo. Supera a Shopify, que la deja para después, y adelanta M1.
  - No se ofrece ingreso con Google, Apple ni Facebook en la primera versión: agrega un proveedor de identidad
    externo y su tratamiento. Queda anotado como opción.
  - Ninguna casilla de marketing viene marcada.
- **Costo:** C, encima de U7 y M1. **Fase:** PU-1.
- **Métrica:** tasa de alta completada (correo verificado sobre altas iniciadas); porcentaje de Dueños con passkey a
  los 7 días; tiempo mediano del alta.
- **Marcas:** [PANTALLA NUEVA] (alta y verificación). [DECISIÓN CÉSAR]: ingreso social, sí o no.

### B4. Sin definición de «primer valor» ni de activación

- **Spec hoy:** M10 registra eventos (registro, primer diagnóstico, primera vista previa, primera compra), pero no
  define qué es estar activado en cada producto ni lo usa para guiar al usuario. §4.2 muestra tres pasos fijos.
- **Los mejores:** Stripe tiene su «account checklist» y Shopify su guía de configuración por tareas. Tiendanube
  guía en cinco pasos hasta la primera venta. En todos, la lista cambia según el producto y el rubro.
- **Propuesta:** cada producto del catálogo (§5.5) declara su **hito de activación** y entre 3 y 5 pasos. Cada paso
  se cierra con un evento de M10, nunca a mano. Ejemplos:

  | Producto | Hito de activación (primer valor) |
  |---|---|
  | Gratis (rescate) | Vista previa abierta por el Dueño |
  | Gratis (sin sitio) | Vista previa compartida (enlace copiado o enviado) |
  | Básico | Sitio publicado en el dominio propio y respondiendo |
  | Intermedio (POS) | Primera boleta emitida (de prueba o real) |
  | Servicio gestionado | Primer ingreso exitoso por Central a la instancia |

  La lista de «Primeros pasos» se arma con esos pasos: se puede posponer, se esconde sola al cumplir el hito y nunca
  muestra más de 5 a la vez.
- **Costo:** C (es un campo del catálogo y una vista). **Fase:** PU-1 (Gratis) y PU-3 (Básico).
- **Métrica:** tasa de activación por producto a 1, 7 y 30 días; mediana del tiempo hasta el primer valor (TTFV).
- **Marcas:** ninguna pantalla nueva aparte de §4.2, que ya está prevista.

### B5. La espera de la isla («hasta 1 día hábil») es un vacío

- **Spec hoy:** §5.4 promete un estado real («en preparación, hasta 1 día hábil») y una orden con estados. No dice
  qué ve ni qué puede hacer el cliente mientras espera.
- **Los mejores:** Vercel muestra el registro en vivo y un «Queued» explícito cuando hay cola. Shopify entrega el
  admin al instante.
- **Propuesta:**
  - **[PANTALLA NUEVA] Progreso de la orden:** los estados de §5.4 en lenguaje del cliente («Pago recibido» →
    «Preparando tu sistema» → «Revisando que todo funcione» → «Listo»). Cada uno con su hora, el plazo objetivo y
    quién lo tiene («lo está revisando una persona del equipo»). Anuncio por `aria-live="polite"` y correo al
    terminar. Sin registros técnicos.
  - **Trabajo útil durante la espera**, solo con lo que puede vivir en Central sin romper §1:
    1. Conectar el dominio (M3): el TXT y el DNS tardan en propagarse, así que hacerlo en este momento ahorra tiempo.
       Incluye «Enviar instrucciones a quien maneja tu dominio», un enlace de un solo uso, sin sesión, que muestra
       solo los registros a crear.
    2. Datos del negocio, logo y horario (públicos, para el sitio).
    3. Invitar al equipo (U2).
    4. Subir la planilla de productos (B7): queda cifrada en la orden y la aplica el ejecutor. Se borra de Central
       al quedar «entregada». Esto toca la regla de §1 (Central no guarda datos de operación): necesita la
       aprobación de César o se deja para después de la entrega.
  - Más adelante, **islas precalentadas** sin asignar, con secretos ya generados por el operador (respeta D16): bajan
    la espera a minutos a cambio de recursos ociosos.
- **Costo:** M para la pantalla y las tareas paralelas; G para las islas precalentadas.
- **Fase:** PU-3; las islas precalentadas, después de PU-8.
- **Métrica:** tiempo desde «pagada» hasta «entregada» (mediana y p90); porcentaje de órdenes que llegan a
  «entregada» con el dominio ya verificado; contactos a soporte durante la espera.
- **Marcas:** [PANTALLA NUEVA]. [DECISIÓN CÉSAR]: planilla en tránsito por Central; islas precalentadas.

### B6. Sin datos de ejemplo ni demostración por rubro

- **Spec hoy:** §6.1, regla 4, permite «una demostración compartida de solo lectura» solo para servicios gestionados.
  §6.3 define paquetes por rubro. No hay datos de ejemplo en la isla.
- **Los mejores:** Linear tiene un espacio de demostración que se reinicia al recargar. Odoo, demos compartidas sin
  registro que duran horas. Stripe, *sandbox*.
- **Propuesta:**
  - **Demostración por paquete de rubro**, abierta sin cuenta: una isla de demo por paquete, con datos ficticios
    (generador, nunca datos reales), que se reinicia cada noche. Si se puede escribir en ella, que sea como Linear:
    cambios solo en la sesión del visitante. La tarjeta del paquete (§7.3) muestra «Probar la demo».
  - **Datos de ejemplo en la isla nueva**, opcionales, con una marca visible («Ejemplo») y borrables con un clic.
    No se mezclan nunca con los datos reales en informes ni en boletas: el POS no emite DTE con datos de ejemplo.
- **Costo:** M por rubro (la semilla y la isla de demo). **Fase:** demo, PU-3 (necesita el ejecutor de islas);
  datos de ejemplo, PU-3 en Básico y PU-6 en el paquete.
- **Métrica:** visitas a la demo y su conversión a cuenta; porcentaje de islas nuevas que borran el ejemplo y cargan
  datos reales en 7 días.
- **Marcas:** el interruptor de datos de ejemplo en la isla es UI nueva, a mostrar a César. [DECISIÓN CÉSAR]: costo
  fijo de una isla de demo por rubro.

### B7. Importar lo que ya usa (planillas, otro sistema)

- **Spec hoy:** cubre la migración del sitio (rescate) y del sistema (traductor) como cargos únicos (§6.1). No hay
  importación de planilla de productos, clientes o inventario, que es lo que una pyme sí tiene.
- **Los mejores:** Square entrega una plantilla en blanco y recomienda Excel. Tiendanube acepta solo CSV, hasta
  20.000 filas, y documenta los errores comunes. Shopify tiene una app gratis que importa desde Square, Woo, Wix y
  otros, con vacíos declarados (redirecciones, pedidos).
- **Propuesta:** un importador de planilla en la isla (productos, clientes, stock). Acepta **xlsx y csv** (mejor que
  Tiendanube) con una plantilla en español de Chile. Muestra una **vista previa con errores por fila** («Fila 14: el
  precio “12.990,5” tiene decimales; en pesos van sin decimales») y deja corregir sin volver a subir el archivo.
  Toda importación se **deshace** completa durante 7 días. Seguridad: topes de tamaño y filas, detección de
  comprimidos maliciosos, procesado en cola, fórmulas (`=`, `+`, `-`, `@`) neutralizadas al exportar. Los conectores
  desde otros sistemas chilenos **no se proponen todavía**: primero se registra en M10 qué responden a «¿qué usas hoy?».
- **Costo:** M. **Fase:** PU-3 (Básico ya promete productos, inventario y clientes).
- **Métrica:** porcentaje de islas con una importación exitosa en 7 días; filas rechazadas sobre filas totales;
  importaciones deshechas.
- **Marcas:** UI nueva en la isla, a mostrar a César.

### B8. Ayuda contextual y soporte dentro del producto

- **Spec hoy:** sección «Ayuda» (§4.2), ⌘K, y M6 (casos con plazo). No hay ayuda en el lugar donde el usuario se
  traba, ni canal humano rápido.
- **Los mejores:** Shopify Sidekick funciona en cualquier página y en móvil, y no cambia nada sin aprobación. Bsale
  ofrece teléfono, chat, WhatsApp, correo y centro de ayuda locales.
- **Propuesta:** (1) cada paso (B4) y cada error (B10) enlazan a un artículo corto «¿Cómo se hace?», con capturas en
  móvil; (2) «Pedir ayuda» abre un caso de M6 con solo el contexto técnico (pantalla, estado de la orden, último
  error), que el usuario ve antes de enviar; (3) más adelante, un asistente que responde **solo** desde el centro de
  ayuda, con la entrada delimitada, «no lo encuentro» cuando no alcanza y sin actuar nunca, probado con un jailbreak
  real; (4) horario de atención humana publicado junto al plazo (§8).
- **Costo:** C (1 y 2), M (3). **Fase:** 1 y 2 en PU-1 y PU-3; 3 después de PU-4 (usa el presupuesto de IA de
  Derechos).
- **Métrica:** casos abiertos por cada 100 altas; porcentaje de casos que se resuelven con el artículo enlazado
  (el usuario marca «me sirvió»); tiempo hasta la primera respuesta.
- **Marcas:** [DECISIÓN CÉSAR]: ofrecer WhatsApp como canal de soporte (exige consentimiento y entra en D14 y D18).

### B9. Correos de activación y recuperación de quien abandona

- **Spec hoy:** §8 exige baja y exclusión en los correos del embudo, y §5.5 avisa antes de borrar una cuenta gratis
  inactiva. No hay una secuencia definida.
- **Los mejores:** **no verificado**. No encontré documentación oficial de las secuencias de Shopify, Stripe ni de
  los chilenos, así que no cito ninguna.
- **Propuesta:** a lo más 5 correos por cuenta en los primeros 14 días, y se cortan al cumplir el hito de B4:

  | Cuándo | Correo | Base de licitud |
  |---|---|---|
  | Al registrarse | Bienvenida y verificación | Contrato (transaccional) |
  | 24 h sin verificar | Un solo recordatorio | Contrato |
  | Diagnóstico listo | «Tu diagnóstico está listo», con 3 hallazgos | Contrato |
  | Día 2 y día 7 sin hito | El paso siguiente, con un enlace directo a él | Interés legítimo, **a revisar con el abogado**; baja en un clic |
  | Orden entregada | «Tu sistema está listo» y el primer paso | Contrato |

  Sin píxeles de seguimiento de terceros; el clic se mide con un enlace propio (M10). En español de Chile, en texto
  plano legible y con versión HTML accesible.
- **Costo:** C. **Fase:** PU-1, una vez elegido el proveedor de correo, que la spec deja abierto en U7.
- **Métrica:** activación de los que recibieron el correo del día 2 frente a los que no (grupo de control chico);
  tasa de baja.
- **Marcas:** [DECISIÓN CÉSAR]: base de licitud de los correos del día 2 y 7, a validar con el abogado.

### B10. Estados de error y de espera sin catálogo

- **Spec hoy:** solo «en preparación, hasta 1 día hábil» y el freno automático de ventas (§8). No hay un catálogo de
  fallas del recorrido.
- **Los mejores:** Vercel nombra cada estado («Queued», «Building») y Tiendanube publica sus errores comunes de
  importación. En ninguno de los dos verifiqué el texto exacto de los mensajes.
- **Propuesta:** un catálogo versionado de estados del primer uso. Cada estado tiene: qué pasó, en lenguaje simple;
  qué puede hacer el cliente; quién lo resuelve; y plazo. Mínimo: sitio que no responde o bloquea la lectura; TXT
  que todavía no aparece («puede tardar hasta 48 h; te avisamos por correo»); pago rechazado por Flow, sin perder lo
  configurado; orden fallida después de «pagada» (devolución, §9); tope diario de IA en Gratis; ventas en pausa por
  el freno automático; Central sin respuesta (la isla sigue en gracia, §5.5). Reglas: nunca «error desconocido»; un código corto para soporte; reintento idempotente; anuncio con `role="status"`
  o `role="alert"` según la gravedad; nada se pierde al reintentar.
- **Costo:** C. **Fase:** PU-1 (los estados de Gratis) y PU-3 (los de la orden y el pago).
- **Métrica:** frecuencia de cada estado por cada 100 altas; abandono en los 10 minutos siguientes a un error.
- **Marcas:** las pantallas de error son parte de cada pantalla nueva; se muestran a César con ellas.

### B11. Prueba y paso de Gratis a pago

- **Spec hoy:** Gratis para siempre y sin tarjeta (D4); retracto de 10 días con devolución completa (D11); cambio de
  plan con vista previa (M2, PU-4); precio en UF y en pesos con IVA «al momento del cobro» (§5.5).
- **Los mejores:** Bsale da 30 días sin tarjeta. Alegra, 15 días sin método de pago. Tiendanube, 7 días en Chile.
  Shopify deja elegir plan durante la prueba sin cobrar hasta el final. Square da 30 días de Plus y luego **baja
  sola** al plan gratis.
- **Propuesta:**
  - **No dar prueba de Básico**: cada prueba crearía una isla (§6.1, regla 2). En su lugar, la demo por rubro (B6) y
    el retracto de D11 presentado como garantía («si no te sirve, en 10 días te devolvemos todo y vuelves a Gratis
    sin perder tu cuenta», texto con abogado). Al ejercerlo, la cuenta baja sola a Gratis, como en Square.
  - **Sí probar complementos sobre una isla existente** (p. ej. POS o reservas, 14 días): la isla ya existe y
    Derechos da derechos con vencimiento. Se apaga solo, sin cobro salvo confirmación previa.
  - «Publicar con mi dominio» lleva al **resumen antes de pagar** (B13). **Precio en pesos desde el inicio**, con la
    UF del día y la nota de que el monto final usa la UF del día del cobro.
- **Costo:** C (resumen y precio en pesos); M (prueba de complementos). **Fase:** PU-3 (resumen); PU-4 (prueba de
  complementos, usa Derechos).
- **Métrica:** conversión de Gratis a Básico a 30 y 90 días; tasa de retracto; conversión de prueba de complemento a
  pago.
- **Marcas:** [PANTALLA NUEVA] (resumen antes de pagar). [DECISIÓN CÉSAR]: prueba de complementos, duración y si
  pide tarjeta.

### B12. Móvil primero, español de Chile y vocabulario

- **Spec hoy:** el boceto de §4.2 es de escritorio (con ⌘K). §6.1, regla 7, oculta «Coolify» y «Supabase». No hay
  glosario para el cliente ni una regla de idioma.
- **Los mejores:** Square permite activarse por completo en la app móvil. Shopify Sidekick funciona en móvil.
  Tiendanube escribe en voseo («Configurá», «asegurate») incluso en su ayuda para la región, lo que da a Hefesto una
  ventaja barata si habla como habla un chileno.
- **Propuesta:** todo el recorrido hasta el primer valor se termina en un teléfono de gama media; el DNS se delega
  con el enlace de B5. Tuteo chileno neutro, sin voseo; RUT con dígito verificador, miles con punto, IVA, UF, SII,
  boleta. **Glosario del cliente:** «isla» → «tu sistema»; «orden de alta» → «tu pedido»; «vitrina» → «vista
  previa»; «derechos» → «lo que incluye tu plan». Ninguna palabra interna llega al panel ni a los correos.
- **Costo:** C. **Fase:** PU-1 (criterio de aceptación de cada pantalla).
- **Métrica:** porcentaje de altas y de hitos cumplidos desde móvil; activación de móvil frente a escritorio.
- **Marcas:** el boceto del panel en móvil se suma a la parada con César de PU-1.

### B13. Información antes de contratar (Ley 19.496) y mínimo de datos (Ley 21.719) hechos pantalla

- **Spec hoy:** §8 y §9 lo exigen como condición de venta (precio con IVA, renovación, cancelación, retracto,
  alcance de «gratis para siempre»), pero no dicen dónde ni cómo se muestra en el recorrido.
- **Los mejores:** las fuentes chilenas sobre el art. 12 A piden que las condiciones sean visibles durante la compra
  y que haya una confirmación posterior (ver §2).
- **Propuesta:** **[PANTALLA NUEVA] Resumen antes de pagar**, siempre el mismo para todo producto:
  1. Qué contratas y qué **no** incluye (§7.6).
  2. Precio en UF y en pesos con IVA; si es mensual o anual; fecha del primer cobro y de la renovación.
  3. Retracto de 10 días y cómo ejercerlo (un botón en «Plan y pagos», M2).
  4. Cancelación sin permanencia y plazo de exportación (D11, §5.5).
  5. Plazo real de entrega («hasta 1 día hábil») y qué pasa si falla (devolución).
  6. Enlaces a los términos y al contrato de encargo, en la versión que se registra en las aceptaciones (§5.5).
  7. Datos que se piden ahora y para qué: RUT y razón social, por la boleta.

  Después del pago, un correo de confirmación con el mismo resumen y la versión aceptada.
- **Costo:** C, si las aceptaciones de PU-1 ya existen. **Fase:** PU-3 (condición de la primera venta).
- **Métrica:** abandono en el resumen; reclamos o consultas sobre el cobro por cada 100 ventas; retractos.
- **Marcas:** [PANTALLA NUEVA]. Textos con el abogado. Bloqueado por D8b (razón social).

### B14. Accesibilidad WCAG 2.2 AA del recorrido

- **Spec hoy:** §10 exige WCAG 2.2 AA en general. No hay evidencia comparable verificada de los competidores; la
  referencia es la norma W3C.
- **Propuesta:** criterios de aceptación propios del primer uso: 3.3.8 (código pegable y passkey, sin CAPTCHA visual
  sin alternativa); 3.3.7 (al pagar no se vuelve a pedir lo ya dado); 4.1.3 (progreso anunciado sin mover el foco);
  2.2.1 (códigos y sesiones avisan antes de vencer y se pueden extender); 2.4.11 y 2.5.8 (barra fija y lista de
  pasos en móvil); contraste en claro y oscuro también en la vista previa con la marca «Hecho con Hefesto».
- **Costo:** C. **Fase:** PU-1 y PU-3. **Métrica:** cero fallas AA por pantalla del recorrido; recorrido completo con
  teclado y lector de pantalla grabado como evidencia.

### B15. Rendimiento percibido del recorrido

- **Spec hoy:** LCP < 2,5 s e INP < 200 ms «medidos» (§10), sin decir dónde ni en qué dispositivo. web.dev fija el p75
  separado por móvil y escritorio.
- **Propuesta:** LCP < 2,0 s en 4G y en un teléfono de gama media para la landing, el diagnóstico, el alta y el
  Inicio; el alta no carga el bundle completo del panel. Medición en campo con `web-vitals` hacia M10, sin
  terceros. Esqueletos con dimensiones fijas y resultados parciales del diagnóstico apenas existan.
- **Costo:** C. **Fase:** PU-1. **Métrica:** p75 de LCP e INP por ruta y dispositivo.

### B16. La invitación de Lead Finder y WhatsApp llega sin contexto

- **Spec hoy:** §4.1, enlace de un solo uso hacia la creación de cuenta. **Propuesta:** el enlace lleva solo un
  token opaco que Central resuelve a un dominio, y el diagnóstico rápido (B1) aparece ya hecho. Nunca se prellenan
  nombre, correo ni teléfono en la URL; el token vence y respeta la lista de exclusión. **Costo:** C. **Fase:** al
  activar R11, tras su evaluación de interés legítimo (§8). **Métrica:** conversión de invitación a cuenta.

---

## 4. Las 10 mejoras de mayor efecto, en orden

| # | Mejora | Brecha | Costo | Fase | Pantalla nueva | Decisión de César |
|---|---|---|---|---|---|---|
| 1 | Diagnóstico rápido sin verificar el dominio ni registrarse (sin IA, con protección SSRF) | B1 | M | PU-1 | Sí | Sí |
| 2 | Hito de activación por producto y lista de pasos que se cierra con eventos de M10 | B4 | C | PU-1 / PU-3 | No (ya prevista) | No |
| 3 | Alta solo con el correo, código pegable, passkey en el alta; RUT y teléfono recién cuando hacen falta | B3 | C | PU-1 | Sí | Ingreso social |
| 4 | Pantalla de progreso de la orden con estados reales y tareas útiles mientras espera (DNS delegable, datos, equipo) | B5 | M | PU-3 | Sí | Planilla en tránsito |
| 5 | Resumen antes de pagar, igual para todo producto, y precio en pesos con IVA desde el inicio | B13, B11 | C | PU-3 | Sí | Textos con abogado |
| 6 | Puerta «No tengo sitio» con plantilla por rubro en la vitrina | B2 | M | PU-1 o PU-3 | Sí | Sí |
| 7 | Importador de planilla xlsx/csv con vista previa de errores y deshacer | B7 | M | PU-3 | UI de la isla | No |
| 8 | Catálogo de estados de error y espera del primer uso | B10 | C | PU-1 / PU-3 | Con cada pantalla | No |
| 9 | Demo por rubro sin cuenta, y datos de ejemplo marcados y borrables en la isla | B6 | M | PU-3 / PU-6 | UI de la isla | Costo de las demos |
| 10 | Retracto presentado como garantía, con baja automática a Gratis, y prueba de complementos sobre la isla existente | B11 | C / M | PU-3 / PU-4 | Dentro de M2 | Sí |

Transversales, sin número porque van como criterios de aceptación de todas: B12 (móvil y español de Chile), B14
(WCAG del recorrido), B15 (rendimiento en campo), B8 (ayuda contextual, pasos 1 y 2), B9 (secuencia de correos).

---

## 5. Borrador para la spec: «§13 Primer uso»

> Texto listo para pegar después de §12. Son propuestas, no decisiones de César, igual que §12.

```markdown
## 13. Primer uso: de la llegada al primer valor (1-dic)

Origen: comparación del recorrido de alta y activación con Shopify, Stripe, Square, Linear, Notion, Vercel, Odoo
Online, Bsale, Tiendanube y Alegra (`~/Dev/reports/personal/pu-primer-uso-propuesta-20261201.md`, con fuentes).
Son **propuestas incorporadas, no decisiones de César**. Toda pantalla nueva pasa por la parada con César.

### 13.1 Principio
El primer valor llega antes de la primera tarea difícil. Verificar un dominio, dar el RUT o pagar se piden cuando
hacen falta para operar, no para mirar. Cada producto del catálogo declara su **hito de activación** (primer valor)
y entre 3 y 5 pasos. Cada paso se cierra con un evento de M10, nunca a mano.

| Producto | Hito de activación |
|---|---|
| Gratis (rescate) | Vista previa abierta por el Dueño |
| Gratis (sin sitio) | Vista previa compartida |
| Básico | Sitio publicado en el dominio propio y respondiendo |
| Intermedio | Primera boleta emitida |
| Servicio gestionado | Primer ingreso por Central a la instancia |

### 13.2 Recorrido
1. **Llegada.** Dos puertas: «Diagnostica tu sitio gratis» y «No tengo sitio: créalo gratis».
2. **Diagnóstico rápido sin cuenta.** Determinista, sin IA, solo lo público (HTTPS, móvil, velocidad, título,
   enlaces rotos, accesibilidad básica), en menos de 30 s. El servidor se conecta solo por https:443, valida la IP
   resuelta al conectar (sin rangos privados, de enlace local ni de la red propia), no sigue redirecciones a otro
   dominio registrable y aplica topes por IP y global. Guarda el dominio y un HMAC de la IP; se borra a los 7 días.
   El diagnóstico completo, la vista previa y todo lo que gasta IA siguen pidiendo cuenta y dominio verificado
   (§6.1).
3. **Alta mínima.** Solo el correo. Verificación con enlace o código de 6 dígitos en un solo campo que acepta pegar
   (WCAG 3.3.8), con validez de 15 minutos o más. Passkey ofrecida en el mismo alta (adelanta M1). Nombre del negocio
   en el primer paso útil; RUT, razón social y dirección al primer pago; teléfono solo al activar WhatsApp
   (Ley 21.719, proporcionalidad). Ninguna casilla de marketing marcada.
4. **Inicio con primeros pasos** según el producto y el rubro, que se pueden posponer y se esconden al cumplir el
   hito. Los vacíos muestran una acción principal, «importar» y «ver un ejemplo».
5. **Resumen antes de pagar** (pantalla única para todo producto): qué incluye y qué no; UF y pesos con IVA;
   fechas de cobro y renovación; retracto de 10 días y cómo ejercerlo; cancelación sin permanencia y plazo de
   exportación; plazo real de entrega y devolución si falla; versión de los términos que se acepta; qué datos se
   piden y para qué. Confirmación por correo con el mismo contenido (Ley 19.496, art. 12 A; textos con abogado;
   bloqueado por D8b).
6. **Espera de la isla.** Progreso con los estados de §5.4 en lenguaje del cliente, hora, plazo objetivo y quién lo
   tiene; anuncio accesible y correo al terminar. Mientras espera: conectar el dominio (M3), con un enlace de un
   solo uso «enviar instrucciones a quien maneja tu dominio»; datos públicos del negocio; invitar al equipo.
7. **Primer valor en la isla.** Importador de planilla (xlsx y csv, plantilla en español de Chile, vista previa con
   errores por fila, deshacer durante 7 días, procesado en cola, fórmulas neutralizadas al exportar) y datos de
   ejemplo opcionales, marcados y borrables, que nunca entran a informes ni a boletas.

### 13.3 Demostración, prueba y paso a pago
- Demostración por paquete de rubro (§6.3), sin cuenta, con datos ficticios y reinicio nocturno.
- Sin prueba de planes con isla (§6.1, regla 2). El retracto de D11 se presenta como garantía; al ejercerlo, la
  cuenta vuelve sola a Gratis y conserva su vista previa.
- Prueba de complementos sobre una isla existente, con vencimiento por Derechos y sin cobro automático salvo
  confirmación previa (duración por decidir).
- Precios en pesos con IVA desde la primera pantalla, con la UF del día.

### 13.4 Estados, ayuda y correos
- Catálogo versionado de estados del primer uso (diagnóstico fallido, TXT sin propagar, pago rechazado, orden
  fallida tras el pago, tope de IA, freno de ventas, Central sin respuesta). Cada uno con qué pasó, qué hacer, quién
  lo resuelve, plazo y código de soporte. Nunca «error desconocido»; reintento idempotente.
- Cada paso y cada error enlazan a un artículo corto. «Pedir ayuda» abre un caso de M6 con solo el contexto técnico,
  que el usuario ve antes de enviar.
- A lo más 5 correos en 14 días, cortados al cumplir el hito; baja en un clic; sin píxeles de terceros. La base de
  licitud de los recordatorios del día 2 y 7 la confirma el abogado.

### 13.5 Criterios transversales del recorrido
- Se puede completar entero en un teléfono de gama media.
- Tuteo chileno neutro; RUT con dígito verificador; glosario del cliente («tu sistema», «tu pedido», «vista
  previa», «lo que incluye tu plan»): ninguna palabra interna en el panel ni en los correos.
- WCAG 2.2 AA con foco en 3.3.7, 3.3.8, 4.1.3, 2.2.1, 2.4.11 y 2.5.8.
- LCP < 2,0 s en 4G en las rutas de llegada, diagnóstico, alta e Inicio; INP < 200 ms en p75 por ruta y
  dispositivo, medidos en campo hacia M10.

### 13.6 Métricas de activación (en M10)
Tasa de alta completada; tiempo mediano hasta el primer valor por producto; activación a 1, 7 y 30 días; conversión
de Gratis a Básico a 30 y 90 días; tiempo de «pagada» a «entregada» (mediana y p90); abandono en el resumen antes de
pagar; casos de soporte por cada 100 altas; p75 de LCP e INP del recorrido.

### 13.7 Fases
PU-1: 13.1, pasos 1–4 de 13.2, estados de Gratis, correos, transversales. PU-3: pasos 5–7, demo por rubro, retracto
como garantía, estados de orden y pago. PU-4: prueba de complementos. PU-6: datos de ejemplo del paquete.

### 13.8 Pendiente de César
Diagnóstico sin cuenta; puerta «No tengo sitio»; ingreso social; planilla en tránsito por Central durante la
espera; costo de las demos por rubro; prueba de complementos (duración y tarjeta); WhatsApp como canal de soporte;
islas precalentadas (después de PU-8).
```

---

## 6. Límites de este informe

- No abrí el código del portal ni de U7: lo que se dice del alta actual sale de §2 de la spec.
- Odoo (15 días) y Notion vienen de fuentes externas; el resto, de páginas oficiales leídas el 1-dic.
- No pude leer en BCN el texto literal de los artículos 12 A (Ley 19.496) y 3 (Ley 21.719). Lo legal es
  orientación de diseño y pasa por el abogado. Las métricas no tienen meta: se fija tras las primeras 100 altas.
