# Hefesto: 10 sistemas nuevos con potencial de venta para pymes chilenas (1-dic-2026)

Entidad: **Hefesto** (cuenta `buguenocesar92`). Trabajo de solo lectura: no se editó ningún repo ni se ejecutó nada pesado.

## 0. Método y límites

- **Qué revisé para saber qué existe:**
  - Los 84 directorios de `~/Dev/personal/mvp` (nombres y READMEs).
  - Los repos de `~/Dev/personal`.
  - `orden-plataforma-unificada-20261130.md`, `hefesto-benchmark-global-20261129.md`, `verticales-hefesto-app-20261114.md` y
    `servicios-gestionados-datos-personales-catalogo-20261130.md`.
  - Las memorias `project-hefesto-*`, `project-mvps-coolify-*`, `project-motor-hefesto-*` y `project-calify-primero-*`.
- **Sin investigación de mercado.** No consulté fuentes externas en esta tarea.
  - Los tamaños de mercado, la disposición a pagar y los precios **no están en este documento**. Donde aparece algo
    parecido, va marcado como **[supuesto]**.
  - Las referencias legales se marcan así:
    - **[conocido]**: norma que conozco con seguridad razonable.
    - **[verificar]**: hay que confirmarla con fuente oficial (BCN, DT, SII o ChileCompra) antes de diseñar.
- **Competidores:** solo nombro uno cuando estoy seguro de que existe y opera en Chile en ese rubro. Si no, escribo «no lo
  sé con seguridad».
- **Tamaño:** estimación propia [I].
  - **S**: ≤ 3 semanas, unos 3–5 planes sellados.
  - **M**: 3–8 semanas.
  - **L**: más de 8 semanas.
- **Valor/esfuerzo:** juicio propio [I] que combina cuatro cosas: qué tan obligatorio o doloroso es el problema, cuánto
  del núcleo se reutiliza, el riesgo legal y si ya hay un competidor fuerte instalado. No es un cálculo con datos de
  mercado.

### Lo que Hefesto YA tiene o tiene en curso (por eso no se propone)

| Área | Pieza existente o en curso |
|---|---|
| Venta | POS (`hefesto-pos`), cotizador, distribuidora y mantenciones (Odoo/Supabase) |
| Agenda y servicios | Reservas (`hefesto-reservas-*`, Easy!Appointments), taller, soporte, arriendos |
| Salud | Calify (salud/fitness), 27 verticales `hefesto-app-*` en borrador sin ejecutar nunca (clínica dental, clínica salud, psicología, colegio, flota, gimnasio, inmobiliaria, agencia de viajes, viña, etc.) |
| Cobro y documentos | R1 cobro recurrente (Oneclick/Fintoc), R2 DTE vía proveedor, LibreDTE como kit, firmas (DocuSeal, SignuDoc) |
| Canales | R7 WhatsApp transaccional, R9 multicourier (Shipit/Envíame), R8 asistente IA con RAG y anonimizador |
| Captación | Rescatar mi sitio (R3/R4), Lead Finder (R11), Studio y fábrica de MVP, servicios gestionados (53 kits) |
| Confianza | Panel ARCOP, `cumplimiento-abierto`, `hefesto-probanza` (eje de evidencia), página de estado (R6), informe mensual (R10) |

**Nota:** «colegios», «clínicas pequeñas», «flotas» y «agenda de servicios» ya tienen borrador o pieza. Por eso no
entran como sistemas nuevos; ver §3.

---

## 1. Ranking por valor/esfuerzo

| # | Sistema | Dolor principal | Tamaño | Riesgo legal |
|---|---|---|---|---|
| 1 | **Hefesto Cobra** (cuentas por cobrar) | Facturas impagas y caja ahogada | S–M | Medio |
| 2 | **Hefesto Karin** (canal de denuncias y protocolo) | Obligación legal vigente para todo empleador | S | Alto (datos sensibles) |
| 3 | **Hefesto Licita** (radar Mercado Público) | Perder licitaciones por no enterarse a tiempo | S | Bajo |
| 4 | **Hefesto Caja** (conciliación y facturas recibidas) | Cuadrar banco, SII y ventas a mano | M | Medio |
| 5 | **Hefesto Vuelve** (fidelización por RUT y WhatsApp) | El cliente compra una vez y no vuelve | S | Medio |
| 6 | **Hefesto Comunidad** (condominios) | Gastos comunes, morosidad y asambleas | M | Medio |
| 7 | **Hefesto Prevención** (DS 44) | Exigencias de prevención y mutualidad en papel | M | Medio–alto |
| 8 | **Hefesto Campo** (cosecha a trato y cuaderno de campo) | Pago a temporeros y trazabilidad en planillas | M | Medio–alto |
| 9 | **Hefesto Turismo** (cabañas y hostales) | Sobreventa entre canales, cobro y exención de IVA | M | Medio |
| 10 | **Hefesto Remuneraciones** (Previred y LRE) | Liquidaciones, Previred, LRE y finiquitos | L | **Alto** |

**Por qué Remuneraciones va última pese a ser el dolor más universal:**
- Es la más cara (L).
- Un error de cálculo genera multas y demandas al cliente.
- Tiene competidores fuertes e instalados.

Conviene construirla después, y apoyada en Cobra, Caja y Karin, que ya dejan relación con el área de personas y la de
finanzas.

---

## 2. Fichas

### 1. Hefesto Cobra: cuentas por cobrar y cobranza amable

- **Dolor que resuelve:** la pyme vende a crédito (factura a 30, 60 o 90 días), no persigue los pagos por pudor o por
  falta de tiempo, y se queda sin caja.
- **A quién se le vende:**
  - Distribuidoras, servicios B2B, talleres con convenio, imprentas y agencias.
  - Cualquier pyme que emita facturas a otras empresas.
- **Qué reutiliza del núcleo:**
  - R2 (DTE): lee las facturas emitidas.
  - R1 (pasarela): botón «pagar ahora» con Webpay o Fintoc.
  - R7 (WhatsApp utility) y correo.
  - R8 (asistente): «¿quién me debe más de 60 días?».
  - Motor declarativo/CRUD, Filament, `hefesto-chile` (RUT, montos en enteros).
- **Qué hay que construir nuevo:**
  - Cartera por cliente con antigüedad de deuda (aging).
  - Secuencias de recordatorio configurables (tono, días, canal).
  - Portal del deudor sin cuenta, con enlace firmado y vencimiento.
  - Registro de promesas de pago.
  - Marca de pagado automática cuando entra el pago por la pasarela.
  - Exportación para factoring [supuesto: integración con factoring solo como exportación, no como socio].
- **Competidor en Chile:** no lo sé con seguridad. Hay ERPs y software contable con módulos de cobranza, pero no
  verifiqué un producto específico de cobranza para pymes.
- **Diferenciador «mejor que el top mundial»:**
  - Las herramientas globales de cuentas por cobrar no conocen la factura chilena.
  - Cobra parte del DTE ya aceptado y respeta el plazo de reclamo.
  - Envía el recordatorio por WhatsApp con el PDF del DTE y un enlace de pago local.
  - No cobra comisión sobre lo recaudado [supuesto comercial, coherente con §D del benchmark].
- **Tamaño:** S–M. La mayor parte son piezas que ya están en curso.
- **Riesgo legal (medio):**
  - La cobranza extrajudicial a **consumidores** está regulada en la Ley 19.496 (art. 37: horarios, prohibición de
    contactar a terceros, gastos de cobranza) [conocido el artículo; verificar el texto vigente tras sus
    modificaciones].
  - En B2B el riesgo es menor.
  - Ley 21.719: base de licitud para tratar los datos de contacto del deudor.
  - WhatsApp: el mensaje utility exige opt-in.
  - Hefesto no debe actuar como cobrador por cuenta del cliente: la herramienta la opera el propio negocio.

### 2. Hefesto Karin: protocolo, canal de denuncias e investigación

- **Dolor que resuelve:**
  - La Ley 21.643 («Ley Karin», vigente desde el 1-ago-2024 [conocido]) obliga a los empleadores a:
    - tener un protocolo de prevención del acoso laboral, el acoso sexual y la violencia en el trabajo;
    - recibir denuncias;
    - investigar dentro de plazos.
  - Las pymes lo resuelven con un correo y un PDF, lo que es frágil ante una fiscalización de la DT.
- **A quién se le vende:**
  - A todo empleador con trabajadores. Esta es la propuesta de mercado más amplia de la lista.
  - Canal fuerte: contadores y asesores laborales que atienden a varias pymes.
- **Qué reutiliza del núcleo:**
  - `cumplimiento-abierto` y `hefesto-probanza`: bitácora sellada de evidencia.
  - Bóveda/cripto del núcleo (`hefesto-crypto`): cifrar la denuncia de punta a punta.
  - MFA.
  - Firmas (DocuSeal/SignuDoc) para las actas.
  - Patrón del panel ARCOP: plazos, estados y trazabilidad.
- **Qué hay que construir nuevo:**
  - Formulario de denuncia, con opción anónima y código de seguimiento.
  - Flujo de investigación con plazos legales y alertas, y medidas de resguardo.
  - Plantilla de protocolo editable.
  - Registro de capacitaciones.
  - Informe para la DT [verificar el formato y el canal exactos].
  - Separación estricta de roles: quien investiga no ve otras causas.
- **Competidor en Chile:** existen proveedores de canal de denuncias. No verifiqué nombres concretos.
- **Diferenciador «mejor que el top mundial»:**
  - Las plataformas globales de canal de denuncias están hechas para cumplimiento corporativo, cobran por empleado y no
    traen los plazos ni el flujo de la ley chilena.
  - Karin trae:
    - la ley chilena modelada;
    - cifrado en el que el servidor no lee las denuncias (el patrón «guarda cifrado sin leer» de Calify);
    - evidencia sellada y verificable.
- **Tamaño:** S.
- **Riesgo legal (alto por la naturaleza de los datos):**
  - Datos sensibles: salud, vida sexual y testigos.
  - Riesgo de represalia si se filtra la identidad del denunciante.
  - Exige cifrado, mínimo acceso, auditoría visible, retención definida y nada de IA externa sobre el contenido.
  - Se debe aclarar por escrito que Hefesto provee la herramienta, no la investigación ni la asesoría legal.

### 3. Hefesto Licita: radar y preparación de licitaciones de Mercado Público

- **Dolor que resuelve:**
  - Las pymes que venden al Estado revisan Mercado Público a mano.
  - Se les pasan oportunidades y plazos.
  - Arman ofertas con documentos vencidos.
- **A quién se le vende:** proveedores del Estado: construcción menor, aseo, alimentación, TI, insumos, transporte y
  capacitación.
- **Qué reutiliza del núcleo:**
  - Lead Finder (motor de rastreo y puntaje).
  - Kit `changedetection` y alertas `ntfy`.
  - R7 (WhatsApp) y R8 (IA para resumir bases y calificar el encaje).
  - Gestor documental (Paperless/Nextcloud) y firmas.
- **Qué hay que construir nuevo:**
  - Conector a la API de Mercado Público. Existe una API pública con ticket de acceso [conocido; verificar los
    términos de uso y los límites].
  - Perfil del proveedor (rubros, regiones, montos).
  - Calificación del encaje con explicación.
  - Calendario de hitos: preguntas, cierre y adjudicación.
  - Bóveda de documentos con vencimiento (certificados, garantías).
  - Lista de chequeo por licitación.
  - Histórico de adjudicaciones de la competencia [verificar la disponibilidad en la API].
- **Competidor en Chile:** hay servicios de alertas de licitaciones. No verifiqué cuáles ni su alcance.
- **Diferenciador «mejor que el top mundial»:**
  - Los agregadores globales de licitaciones (tipo GovSpend o Tenders) no cubren bien ChileCompra ni el flujo de la
    pyme local.
  - Licita lee las bases con IA, responde «no lo encuentro» cuando no hay dato y deja el expediente listo para firmar.
- **Tamaño:** S.
- **Riesgo legal (bajo):**
  - Términos de uso de la API.
  - Ley 19.886 de compras públicas y su reforma reciente [verificar: Ley 21.634].
  - La IA resume, no decide.
  - Cuidar que no se interprete como asesoría que garantiza adjudicación.

### 4. Hefesto Caja: conciliación bancaria, facturas recibidas y flujo de caja

- **Dolor que resuelve:**
  - Cuadrar a mano el banco, las ventas, las compras del SII y los pagos.
  - Dejar pasar el plazo para reclamar una factura recibida: 8 días según la Ley 19.983 [conocido; verificar el
    detalle].
  - No saber cuánta caja habrá el mes siguiente.
- **A quién se le vende:**
  - Pymes con más de 50 movimientos al mes.
  - Contadores externos que llevan varias empresas.
- **Qué reutiliza del núcleo:**
  - R2 (DTE) y Cobra (#1).
  - Polars (`data-py`) para el cruce masivo.
  - R8 («¿por qué bajó la caja?»).
  - Exportación total (R5).
  - Kit `actual-budget` como referencia de modelo.
- **Qué hay que construir nuevo:**
  - Ingesta de movimientos bancarios. Fintoc tiene API de movimientos bancarios [verificar el alcance y el costo]; la
    carga de cartola es el respaldo.
  - Motor de calce por reglas y sugerencias.
  - Bandeja de facturas recibidas desde el Registro de Compras y Ventas del SII, con aceptar o reclamar dentro del
    plazo [verificar la vía oficial de acceso: certificado digital y API o servicio SII; **no** usar rastreo con clave
    tributaria].
  - Proyección de caja con lo que se cobra (#1) y lo que se paga.
- **Competidor en Chile:** Chipax (gestión financiera, conciliación y flujo de caja para pymes) [conocido; no verifiqué
  su alcance actual].
- **Diferenciador «mejor que el top mundial»:**
  - Las herramientas globales tipo Xero o QuickBooks concilian el banco, pero no conocen el SII ni el plazo de reclamo.
  - Caja une DTE, SII, banco y cobranza en un solo calce y explica cada sugerencia.
- **Tamaño:** M.
- **Riesgo legal (medio):**
  - Credenciales bancarias y tributarias: nunca guardar la clave tributaria. Usar delegación o certificado con
    consentimiento y revocación.
  - Secreto bancario: el cliente consiente.
  - Ley 21.719.
  - Responsabilidad si un reclamo de factura no sale a tiempo: hace falta SLA claro y alertas redundantes.

### 5. Hefesto Vuelve: fidelización por RUT, WhatsApp y Wallet

- **Dolor que resuelve:**
  - El comercio de barrio, el café o la peluquería no sabe quién vuelve.
  - Las tarjetas de sellos de papel se pierden.
  - El marketing masivo es caro.
- **A quién se le vende:** clientes del POS y de Reservas: cafés, minimarkets, peluquerías, ópticas, veterinarias y
  tiendas.
- **Qué reutiliza del núcleo:**
  - POS (venta con RUT opcional) y Reservas.
  - R7 (WhatsApp) y Listmonk/Mautic para correo.
  - R8 (segmentos en lenguaje natural).
  - Panel ARCOP para la baja y la portabilidad.
- **Qué hay que construir nuevo:**
  - Reglas de puntos, sellos y cupones.
  - Pase de Apple Wallet y Google Wallet [verificar los requisitos de las cuentas de desarrollador].
  - Cupones de cumpleaños y de reactivación.
  - Atribución: cuánto vendió cada campaña.
  - Registro de consentimiento para mensajes promocionales.
- **Competidor en Chile:** no lo sé con seguridad.
- **Diferenciador «mejor que el top mundial»:**
  - Las apps globales de lealtad (tipo Square Loyalty) viven dentro de su propio POS.
  - Vuelve viene de serie en el POS y en Reservas de Hefesto, mide la venta real con la boleta y trae el
    consentimiento auditado.
- **Tamaño:** S.
- **Riesgo legal (medio):**
  - Ley 19.496: comunicaciones promocionales con opción de baja [verificar el art. 28 B] y reglas de promociones
    (bases).
  - Ley 21.719: perfilamiento y finalidad. El RUT es un dato personal, así que debe ser opcional.
  - WhatsApp marketing: opt-in demostrable y costo por mensaje.

### 6. Hefesto Comunidad: administración de condominios (Ley 21.442)

- **Dolor que resuelve:**
  - Cálculo y cobro de gastos comunes, morosidad y fondo de reserva.
  - Asambleas con quórum.
  - Reservas de quincho o sala.
  - Bitácora de conserjería y visitas.
  - La nueva ley de copropiedad (Ley 21.442, 2022 [conocido]) sube las exigencias de transparencia y registro.
- **A quién se le vende:**
  - Administradores profesionales de condominios. Un cliente puede tener muchas comunidades, lo que da un buen ticket
    [supuesto].
  - Comités de administración autogestionados.
- **Qué reutiliza del núcleo:**
  - Cobra (#1) y R1 (pago).
  - Caja (#4) para la conciliación.
  - Reservas, R7 (avisos) y firmas (actas).
  - Kits Rallly/LimeSurvey como base para votaciones.
  - Isla por cliente (D2), que da una comunidad por administrador.
- **Qué hay que construir nuevo:**
  - Prorrateo por alícuota.
  - Emisión del aviso de cobro.
  - Asamblea telemática con quórum y votación [verificar los requisitos legales de votación remota].
  - App del residente.
  - Libro de conserjería.
  - Control de visitas y encomiendas.
- **Competidor en Chile:** ComunidadFeliz [conocido; existen otros que no verifiqué].
- **Diferenciador «mejor que el top mundial»:**
  - El software global de HOA (asociaciones de propietarios) no conoce la Ley 21.442.
  - Frente al competidor local, Hefesto puede ofrecer cuatro cosas:
    - conciliación bancaria y DTE integrados;
    - privacidad auditada de los residentes;
    - WhatsApp nativo;
    - sin cobro por unidad hasta un tope [supuesto comercial].
- **Tamaño:** M.
- **Riesgo legal (medio):**
  - Publicar la lista de morosos tiene límites legales [verificar].
  - Datos de residentes y visitas, y cámaras si se integran: Ley 21.719.
  - Validez legal de la votación remota.

### 7. Hefesto Prevención: gestión preventiva bajo el DS 44

- **Dolor que resuelve:**
  - El DS 44 (2024) del Ministerio del Trabajo reemplazó al DS 40 y al DS 54 en la gestión preventiva [verificar el
    número, la fecha de vigencia y el alcance].
  - Obliga a llevar:
    - matriz de riesgos;
    - información a los trabajadores;
    - registro de EPP;
    - investigación de accidentes;
    - comité paritario cuando corresponde.
  - Las pymes lo llevan en carpetas, y el prevencionista externo pierde tiempo en papeleo.
- **A quién se le vende:**
  - Prevencionistas independientes que atienden a varias pymes (canal multiplicador).
  - Constructoras pequeñas, talleres, agro y transporte.
- **Qué reutiliza del núcleo:**
  - Motor declarativo (formularios de inspección).
  - Firmas (charlas y entrega de EPP).
  - App móvil y PWA del núcleo: modo terreno con foto y GPS.
  - Kit de activos (Snipe-IT) para el EPP y los equipos.
  - `cumplimiento-abierto` para evidencia sellada.
- **Qué hay que construir nuevo:**
  - Matriz de identificación de peligros y evaluación de riesgos.
  - Planes de acción con responsable y fecha.
  - Charla de 5 minutos con firma masiva en el móvil.
  - Control de EPP por trabajador.
  - Flujo de investigación de accidentes.
  - Reportes para la mutualidad [verificar qué acepta cada mutual y si hay API].
- **Competidor en Chile:** no lo sé con seguridad.
- **Diferenciador «mejor que el top mundial»:**
  - Las suites globales de seguridad y salud laboral (tipo SafetyCulture) son genéricas y en inglés.
  - Prevención trae el DS 44 modelado y evidencia sellada y verificable ante una fiscalización.
  - Funciona sin conexión en faena.
- **Tamaño:** M.
- **Riesgo legal (medio–alto):**
  - Si la herramienta induce a un cumplimiento incompleto y ocurre un accidente, el cliente podría alegar
    responsabilidad. Hacen falta términos claros: la herramienta no reemplaza al experto en prevención.
  - Datos de salud de los trabajadores accidentados (sensibles).

### 8. Hefesto Campo: cosecha a trato, temporeros y cuaderno de campo

- **Dolor que resuelve:**
  - En fruta y hortalizas se paga a trato (por bin, caja o kilo) con planillas en papel, y los errores generan
    conflictos.
  - Las exportadoras y certificadoras exigen trazabilidad y registro de aplicaciones fitosanitarias.
- **A quién se le vende:** productores medianos y pequeños, contratistas agrícolas y packings pequeños.
- **Qué reutiliza del núcleo:**
  - PWA con modo sin conexión.
  - `hefesto-chile` (RUT de cada temporero).
  - Firmas.
  - Polars para las liquidaciones de temporada.
  - R7 para enviar el resumen diario al trabajador.
  - Kit de activos para la maquinaria.
- **Qué hay que construir nuevo:**
  - Registro de cosecha con QR o tarjeta por trabajador, en el celular del capataz y sin señal.
  - Tarifas por labor y cuartel.
  - Resumen diario por trabajador.
  - Cuaderno de campo: aplicaciones, carencias y reingreso.
  - Trazabilidad de lote a bin.
  - Exportación para remuneraciones (#10) o para la contadora.
- **Competidor en Chile:** no lo sé con seguridad.
- **Diferenciador «mejor que el top mundial»:**
  - El software agrícola global gestiona el cultivo, no al temporero chileno pagado a trato.
  - Campo une las dos cosas.
  - Trae transparencia diaria para el trabajador por WhatsApp, lo que baja los conflictos.
  - Funciona sin conexión de verdad.
- **Tamaño:** M.
- **Riesgo legal (medio–alto):**
  - Código del Trabajo, contrato de trabajadores agrícolas de temporada [verificar los artículos].
  - Un error en el registro del trato es un error de remuneración.
  - Datos de trabajadores, muchos de ellos migrantes: Ley 21.719.
  - Normativa SAG sobre plaguicidas: el registro debe ser fiel [verificar].

### 9. Hefesto Turismo: cabañas, hostales y tour operadores locales

- **Dolor que resuelve:**
  - Sobreventa entre Booking, Airbnb y reservas directas.
  - Cobro del abono.
  - Check-in.
  - Exención de IVA a turistas extranjeros que pagan en divisa [verificar el requisito exacto del SII].
  - Comunicación con el huésped.
- **A quién se le vende:** cabañas, hostales y lodges pequeños del sur y de zonas turísticas, y operadores de tours.
- **Qué reutiliza del núcleo:**
  - Reservas, R1 (abono), R2 (boleta o factura de exportación de servicios [verificar]) y R7.
  - Fidelización (#5) para los huéspedes que vuelven.
  - Rescatar mi sitio (#R3/R4): muchas cabañas tienen un WordPress viejo.
  - Multi-idioma (P3 del benchmark).
- **Qué hay que construir nuevo:**
  - Calendario de disponibilidad con sincronización iCal con las OTA. Es el mínimo viable; un channel manager real
    exige ser partner de cada OTA [verificar].
  - Motor de reserva directa.
  - Registro de huéspedes.
  - Check-in en línea.
  - Tarifas por temporada.
  - Tratamiento tributario del extranjero.
- **Competidor en Chile:** no lo sé con seguridad. Hay channel managers globales que operan en Chile, pero no verifiqué
  cuáles.
- **Diferenciador «mejor que el top mundial»:**
  - Los channel managers globales no emiten DTE ni aplican la exención de IVA chilena.
  - Turismo une reserva directa, DTE y WhatsApp en una sola cuenta.
  - Se puede vender junto al rescate del sitio.
- **Tamaño:** M.
- **Riesgo legal (medio):**
  - Tributario: aplicar mal la exención de IVA.
  - Ley 19.496: retracto y cancelación en reservas en línea [verificar].
  - Datos de pasaporte (Ley 21.719): minimizar y retener solo lo exigido.
  - Términos de uso de las OTA.

### 10. Hefesto Remuneraciones: liquidaciones, Previred, LRE y finiquitos

- **Dolor que resuelve:**
  - Calcular sueldos, cotizaciones, impuesto único y horas extra.
  - Generar el archivo de Previred.
  - Enviar el Libro de Remuneraciones Electrónico a la DT [conocido].
  - Hacer finiquitos y vacaciones.
  - Adaptarse a la Ley 21.561 de 40 horas, que reduce la jornada por etapas [conocido; verificar el calendario].
- **A quién se le vende:**
  - Pymes de 5 a 100 trabajadores.
  - Contadores que procesan las remuneraciones de muchas empresas (canal).
- **Qué reutiliza del núcleo:**
  - `hefesto-chile`, ampliado con indicadores previsionales (UF, UTM, topes).
  - Polars para el cálculo masivo.
  - Firmas (contrato, anexos y liquidación).
  - R7 (liquidación por WhatsApp con enlace firmado).
  - Campo (#8) y Karin (#2) como fuentes.
- **Qué hay que construir nuevo:**
  - Motor de cálculo con vectores de prueba compartidos Rust y PHP (patrón del núcleo).
  - Tablas de AFP, salud, AFC y mutual, con fecha de vigencia.
  - Generador del archivo de Previred [verificar el formato vigente].
  - Generador del LRE [verificar el formato de la DT].
  - Finiquito.
  - Portal del trabajador.
  - Control de asistencia, que tiene requisitos de la DT para sistemas electrónicos [verificar] y puede ser un
    proyecto aparte.
- **Competidor en Chile:** Buk y Talana [conocido]. Los grandes software contables también tienen módulos de
  remuneraciones.
- **Diferenciador «mejor que el top mundial»:**
  - Los proveedores globales de nómina (Deel, Rippling) no calculan la remuneración chilena para pymes locales.
  - Frente a los locales, el ángulo realista es:
    - integración nativa con Campo (trato) y con el POS (comisiones);
    - precio sin cobro por trabajador hasta un tope [supuesto];
    - cálculo con vectores públicos verificables.
  - Es el más difícil de diferenciar de la lista.
- **Tamaño:** L.
- **Riesgo legal (alto):**
  - Un cálculo errado genera diferencias de cotizaciones, multas de la DT y demandas.
  - Las tablas cambian cada mes.
  - Exige un contador o auditor laboral que valide los vectores antes de vender.

---

## 3. Descartadas o fusionadas (y por qué)

| Tema pedido | Decisión |
|---|---|
| SII y boleta | Ya está en R2. Hefesto Caja (#4) suma la parte de compras y reclamos que falta. |
| Inventario multisucursal | Existen el POS, el borrador de almacén y la distribuidora. Es una **mejora del POS** (traspasos y guía de despacho, DTE 52), no un sistema nuevo. |
| Delivery y couriers | Ya está en R9. |
| Agenda de servicios | Ya existen Reservas y Easy!Appointments. |
| Ley 21.719 | Ya existen el panel ARCOP, `cumplimiento-abierto` y `probanza`. Karin (#2) reutiliza ese eje. |
| Flotas | Hay un borrador `hefesto-app-flota-vehiculos`, nunca ejecutado. Conviene evaluarlo por demanda. |
| Colegios | Hay un borrador. Es un rubro con mucha normativa propia (Mineduc, SIGE) [verificar] y ciclo de venta largo: no está entre los 10. |
| Clínicas pequeñas | Hay borradores (dental, salud, psicología) y está Calify. Ficha clínica y Ley 20.584 [verificar]: conviene como vertical sobre Calify, no como sistema nuevo. |

## 4. Orden de construcción sugerido [I]

1. **Cobra, Karin y Licita.**
   - Las tres son de tamaño S y se apoyan en R1, R2 y R7 o en el eje de evidencia.
   - Son vendibles solas.
   - Karin y Licita no dependen del DTE.
2. **Caja y Vuelve.**
   - Caja cierra el circuito financiero junto con Cobra.
   - Vuelve agrega valor al POS y a Reservas.
3. **Comunidad, Prevención, Campo y Turismo.**
   - Son verticales que combinan las piezas anteriores.
   - Prevención y Campo comparten el modo terreno sin conexión.
4. **Remuneraciones.**
   - Solo con un validador laboral externo contratado y con los vectores de prueba firmados.

## 5. Pendientes antes de escribir specs

- Verificar cada **[verificar]** con fuente oficial (BCN, DT, SII, ChileCompra, SAG, mutuales).
- **Hacer la investigación de mercado:**
  - competidores reales por sistema;
  - precios;
  - disponibilidad de API (Mercado Público, Fintoc movimientos, RCV del SII, mutuales).
  Este documento no la contiene.
- Confirmar con César cuáles entran al catálogo de la plataforma unificada, para no abrir carriles nuevos mientras
  R1–R11 y la calidad (U1–U8) siguen en curso. La orden del 29-nov pone «calidad antes que ingresos».
