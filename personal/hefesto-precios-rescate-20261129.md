# Hefesto — «Rescatar mi sitio»: cobro, precios, aceptación legal e intervención humana

Propuesta del 29-nov-2026 para decisión de César. Precios en UF + IVA (UF ≈ $41.500, dólar ≈ $971, nov-2026).
Las cifras de mercado son de páginas comerciales chilenas, no de un estudio independiente; los costos propios son
estimaciones a medir en las primeras 10 migraciones.

## 1. Regla de producto
Hefesto migra DESDE WordPress, WooCommerce, Odoo y similares HACIA el núcleo Hefesto. Odoo puede quedar conectado
cuando es el sistema central del cliente. No se construyen sitios nuevos en WordPress.

## 2. Flujo y momento de cada pago

| Paso | Qué pasa | Pago |
|---|---|---|
| 1. Cuenta | El cliente se registra y acepta Términos + Política de privacidad | — |
| 2. Verificar dominio | Registro DNS TXT o archivo en su sitio; sin esto no se rastrea nada | — |
| 3. Diagnóstico automático | Detecta plataforma, cuenta páginas/productos/clientes, marca lo que necesita persona | **Gratis** (1 por dominio verificado) |
| 4. Cotización | Precio cerrado en el panel según el diagnóstico | — |
| 5. Aceptación | Contrato de servicio + Contrato de encargo de tratamiento (Ley 21.719) + declaración de titularidad (Ley 17.336) | **50% de la migración** (anticipo) |
| 6. Conexión | El cliente crea su clave de solo lectura (WordPress/WooCommerce/Odoo) y la carga | — |
| 7. Vista previa | MVP en subdominio de prueba; hasta 2 rondas de ajustes incluidas | — |
| 8. Aprobación | El cliente aprueba la vista previa | **50% restante + primer mes del plan** |
| 9. Salida a producción | Cambio de DNS, redirecciones 301, borrado de las claves del cliente | — |
| 10. Operación | Suscripción mensual o anual | Mensual por adelantado (anual = paga 10 meses) |

Por qué así: el diagnóstico gratis capta clientes y cuesta casi nada; el anticipo cubre el costo de IA y revisión antes
de gastarlo; el saldo se cobra con el resultado a la vista, que es lo que da confianza (el mercado chileno usa 50/50).

## 3. Precios propuestos vs mercado

### Migración (pago único)
| Servicio | Alcance | Precio Hefesto | Mercado Chile |
|---|---|---|---|
| Rescate Sitio | WordPress o estático, hasta 10 páginas, medios y formularios | **8 UF** (~$332.000) | Sitio pyme nuevo $350.000–$1.500.000; migración de hosting $102.000–$340.000 |
| Rescate Tienda | WooCommerce hasta 500 productos, clientes y pedidos | **18 UF** (~$747.000); +2 UF por cada 1.000 productos extra | Migración WooCommerce→Shopify $500.000–$3.000.000 o desde 30 UF |
| Rescate Gestión | Odoo, módulos estándar (productos, clientes, inventario, ventas) | **desde 30 UF** (~$1.245.000), cotizado sobre el diagnóstico | Software a medida 150–3.000 UF |
| Lógica a medida | Plugins o módulos propios del cliente | **1 UF por hora** (~$41.500), cotizado antes | Senior freelance ~US$35/h (~$34.000); hora urgente de soporte $25.000 netos |

### Suscripción (los tres planes que ya muestra el sitio)
| Plan | Incluye | Precio Hefesto | Comparable |
|---|---|---|---|
| Básico | Sitio, gestión y contabilidad, productos e inventario, clientes y ventas | **1,5 UF/mes** (~$62.000) | Jumpseller $14.400–$28.800 + Bsale inventario 1,9 UF ≈ 2,3–2,6 UF |
| Intermedio | Básico + punto de venta + atención WhatsApp y redes + dominio propio + 1 h/mes de soporte humano | **3 UF/mes** (~$125.000) | Shopify Grow ~US$65 + 2% por venta sin Shopify Payments |
| Premium | Entorno independiente, dominio propio, alcance a medida + 4 h/mes | **desde 7 UF/mes** (~$290.000) | Mantención WooCommerce desde 7 UF/mes |

Hefesto no cobra comisión por venta; el cliente paga solo la comisión de su pasarela.

### Costo propio estimado por operación (para margen)
| Operación | Costo IA (estimado) | Horas de César | Costo total aprox. | Precio | Margen aprox. |
|---|---|---|---|---|---|
| Diagnóstico | < US$1 | 0 | < $1.000 | gratis | captación |
| Rescate Sitio | US$5–15 | 1–2 h | ~2,5 UF | 8 UF | ~70% |
| Rescate Tienda | US$10–30 | 3–5 h | ~5 UF | 18 UF | ~70% |
| Rescate Gestión | US$20–60 | 8–12 h | ~11 UF | 30 UF | ~60% |

Base del costo IA: los escaneos de seguridad con Sonnet 5.5 de hoy costaron entre 1 y 12 USD por repo. Hora de César
valorada en 1 UF. Falta medir el costo de servidor por cliente en Contabo y sumar la comisión de pago
(Webpay Plus 2,29% + IVA en crédito y 1,49% + IVA en débito para comercios nuevos; Flow 2,89% + IVA): confirmar con
Transbank antes de publicar.

## 4. Aceptación legal (todo registrado)
El cliente marca cada casilla por separado (nada premarcado) antes de pagar:
1. Términos y condiciones del servicio (alcance, plazos, rondas, reembolso).
2. Contrato de encargo de tratamiento de datos (Ley 21.719): Hefesto trata los datos de sus clientes solo para migrar
   y operar; finalidad, medidas de seguridad, subencargados, borrado al terminar, aviso de brechas.
3. Declaración de titularidad (Ley 17.336): el sitio, sus contenidos y su código son del cliente o tiene derecho a
   usarlos, y autoriza a Hefesto a copiarlos para migrarlos.
4. Autorización de uso de IA: el código y la estructura se analizan con IA; los datos personales nunca se envían al
   modelo (se pseudonimizan o se excluyen).
5. Política de privacidad y de cookies.

Cada aceptación guarda: documento y versión, hash del texto, fecha y hora, usuario, IP hasheada. El cliente puede
descargar sus aceptaciones desde el panel. Boleta o factura electrónica del SII por cada pago.
Revisar con abogado: derecho de retracto en contratación electrónica (Ley 19.496 art. 3 bis y Ley 20.416 para pymes)
y la redacción del contrato de encargo.

## 5. Cuándo interviene César (y cómo se cobra)
El sistema se detiene y abre un caso en el panel del cliente cuando:
- el diagnóstico encuentra plugins o módulos propios, o una API que no responde;
- los datos traen inconsistencias (productos sin precio, clientes duplicados, caracteres rotos);
- el cliente pide cambios fuera de las 2 rondas incluidas;
- hay que mover correo, subdominios o integraciones de terceros;
- llega una solicitud legal (derechos ARCOP, requerimiento de autoridad).

Reglas:
- Nunca se cobra trabajo humano sin aprobación previa: el panel muestra horas estimadas × 1 UF y el cliente acepta.
- Si el problema es de Hefesto, no se cobra.
- Urgencias fuera de horario: 1,5 UF por hora, solo si el cliente las pide.
- Horas incluidas: Intermedio 1 h/mes y Premium 4 h/mes; no se acumulan.
- Tiempo de respuesta: Básico 2 días hábiles, Intermedio 1 día hábil, Premium 4 horas hábiles.

## 6. Reembolsos
- Si el diagnóstico promete algo que Hefesto no logra migrar: se devuelve el anticipo completo.
- Si el cliente no aprueba tras las 2 rondas: se devuelve el 50% del anticipo (la otra mitad cubre el trabajo hecho).
- Suscripción: se cancela cuando quiera; exporta todos sus datos (CSV/JSON y medios) sin costo.

## 7. Pendiente de decidir por César
- Confirmar o ajustar los precios.
- KraftDo como «primer cliente» en el sitio.
- Si el diagnóstico gratis pide tarjeta o no.

## 8. Decisión de César (29-nov tarde): modelo FREEMIUM
Reemplaza «diagnóstico gratis + anticipo 50%» como puerta de entrada:
- Gratis para siempre: cuenta, panel, diagnóstico y una vista previa limitada en subdominio hefesto (hasta 5 páginas,
  marca «Hecho con Hefesto», sin dominio propio, sin tienda ni gestión), con tope de gasto de IA por cuenta.
- Pago desde: dominio propio, tienda/gestión, sitio completo, sacar la marca, soporte humano → planes Básico/Intermedio/
  Premium y migraciones completas como en las secciones 2-3 (el 50/50 sigue aplicando a la migración completa).
- Antiabuso obligatorio: dominio verificado, 1 vista previa por dominio, tope diario de IA por cuenta y por IP, cola con
  prioridad baja para cuentas gratis, borrado de vistas previas inactivas a los 60 días.
- «Ganamos maquetas e información», con límites legales: el contenido y el diseño son del cliente (Ley 17.336) y sus
  datos personales tienen la finalidad de la migración (Ley 21.719). Solo se puede reutilizar, con casilla OPCIONAL y
  separada: estructura anonimizada (tipo de secciones, orden, rubro) para mejorar plantillas y métricas agregadas.
  Nunca textos, imágenes, logos ni datos de sus clientes. Sin esa casilla no se usa nada.
