# 10 · Hefesto Remuneraciones: liquidaciones, Previred, LRE y finiquitos. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto.
**Condición de César:** no se vende sin un validador laboral externo contratado y sin vectores de prueba firmados.
**Fuentes:**
- Ficha §2.10 de `hefesto-sistemas-nuevos-propuesta-20261201.md` (y sus §0, §4 y §5).
- Specs de piezas comunes (P1–P8), plataforma unificada y U2.
- Briefs 01 (Cobra) y 02 (Karin).
- `hefesto-scaffold` en `origin/develop` (a62d497a).
- Web oficial. Todo consultado el 1-dic-2026.

**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en fuente de terceros o en la página del propio proveedor.
- **[no lo sé]**: no se pudo verificar.

## Lo que entiendo

Es un módulo para la pyme de 1 a 100 trabajadores, y en una fase 2 para el contador que procesa varias empresas. Hace cinco cosas:
- calcula la liquidación mensual (haberes, gratificación, horas extra, cotizaciones, impuesto único y descuentos);
- genera el archivo de Previred y el CSV del LRE para subirlos a mano;
- calcula el finiquito;
- avisa de los plazos legales;
- da al trabajador su liquidación y sus documentos.

No paga sueldos ni cotizaciones, y tampoco emite el finiquito: eso pasa en Previred y en Mi DT.

El riesgo es que un error de cálculo genera diferencias de cotizaciones, multas y demandas para el cliente. Por eso el motor solo se vende con vectores firmados por un validador externo.

## Hallazgos que cambian el diseño

### Invalidan o corrigen la ficha
- **«Ley 21.578, aporte del empleador» no existe con ese contenido.** La 21.578 es el reajuste del ingreso mínimo de 2023 [V-3º: sinim.gov.cl; no la confirmé en bcn.cl]. El aporte del empleador lo crea la **Ley 21.735** (reforma de pensiones) y hoy ya pesa:
  - **3,5% desde agosto de 2026**: 0,1% a la cuenta individual, 0,9% a rentabilidad protegida y 2,5% de SIS más expectativa de vida.
  - **4,25% desde agosto de 2027.**
  - Sube por tramos hasta **8,5% en agosto de 2033**.
  - Cada componente tiene una base distinta: unos se calculan solo sobre los días trabajados; otros también sobre la licencia, con la RIMA [V: nota técnica de previsionsocial.gob.cl; PPT de Previred de agosto 2026].
- **No hay API en ninguna de las tres salidas.** Previred, el LRE y el finiquito electrónico funcionan solo por carga o portal (Mi DT con ClaveÚnica, Previred web) [V para el LRE y el finiquito; para la API de Previred: no lo sé, y no encontré documentación]. El producto genera archivos y guía la carga; **no integra**. Eso baja el alcance, pero también el diferenciador.
- **El LRE vence a los 15 días hábiles, no el «día 15».** Lo fija el D.S. 14/2023. Es un CSV separado por «;» con unos 147 códigos de 4 dígitos. El suplemento técnico publicado es de **enero 2022** y sus ejemplos usan la jornada de 45 h [V: dt.gob.cl, article-119843]. No sé si existe una versión más nueva: **el validador debe confirmarlo**.
- **Previred: formato de 105 campos, versión 101 (nov-2026), largo fijo de 861 caracteres.** La reforma no agregó campos, pero cambió el uso de los campos 27–29, 92, 94 y 95 [V: previred.com/documents/FormatosArchivos]. El formato tiene que ser versionado y llevar archivos de referencia por versión.
- **Topes y tasas cambian dentro del año, no solo cada año.** Los topes 2026 son 90 UF (AFP, salud y accidentes del trabajo) y 135,2 UF (AFC). Cambiaron en febrero, no en enero. El SIS es 1,79% y las tasas de AFP van de 10,46% a 11,45% [V: previred.com/indicadores-previsionales, spensiones.cl]. Todo parámetro se guarda **con vigencia por fecha**, y el cálculo aplica la del período que se paga (Previred lo exige para los retroactivos).
- **Jornada de 42 h desde el 26-abr-2026** y de 40 h desde el 26-abr-2028 (Ley 21.561). Cambia el valor de la hora extra [V: dt.gob.cl, ORD. 142/09 y 253/21].
- **El control de asistencia no puede ir en el MVP.** La Res. Ex. 38/2024 exige **certificación de un tercero independiente** y, después, **autorización de la DT** [V: ORD. 83 y 751]. En el MVP solo se importan marcas desde un sistema ya autorizado.
- **El diferenciador de la ficha («precio sin cobro por trabajador») no diferencia.** Nubox ya cobra por tramos (1,5 UF hasta 10 trabajadores). Buk Starter es **gratis hasta 20**. Kame cuesta 1 UF con contabilidad incluida. El hueco está entre 0 y 1,5 UF y es angosto (tabla de mercado).
- **No hay base open source chilena viva.** Lo de Odoo está abandonado desde 2018 o tiene licencia OPL-1 propietaria [V-3º: GitHub]. El motor se escribe desde cero, y mantenerlo **cada mes** es el costo real del producto.

### Datos sensibles que la ficha no nombra
Pasan por el sistema tres tipos de datos sensibles en el sentido de la Ley 21.719 (rige desde el 15-oct-2027; hoy, la 19.628):
- licencias médicas y días de licencia (salud);
- la Isapre y su plan (salud);
- **la cuota sindical, que revela la afiliación sindical**.

Además están la retención de la pensión de alimentos (orden judicial) y las cuentas bancarias.

## Preguntas para César

**1. ¿Dónde corre y quién es el cliente?**
- (a) Un módulo en la isla de la pyme (complemento sobre Básico). Aísla mejor los datos sensibles, pero suma más de 2 UF al mes y queda sobre Nubox o Buk Basic.
- (b) Un módulo multi-tenant en Central, como Karin. Es barato, pero lleva sueldos, licencias y sindicato a una base compartida y choca con §5.3: Central no guarda datos de gestión.
- (c) «Isla del contador»: el contador es el cliente y procesa N empleadores aislados por tenant (modo `membresia` de U7). Es el canal con más volumen y Nubox es el único que lo publica con precio. Exige subencargo por cada empleador.
- **Recomiendo (a) en el MVP y (c) en la fase 2.** La pyme que ya paga Básico o Intermedio lo agrega sin isla nueva, y el piloto sale con pocos clientes y bajo control.

**2. ¿Qué regímenes cubre el MVP?** Cada régimen suma vectores y horas del validador.
- (a) Solo lo estándar: contrato indefinido y a plazo fijo, jornada completa y parcial (art. 40 bis), AFP, Fonasa o Isapre, gratificación del art. 50, horas extra, comisiones con semana corrida, asignación familiar, anticipos y descuentos voluntarios.
- (b) Lo anterior más la temporada agrícola a trato (para Campo), casa particular y pensionados que siguen trabajando.
- (c) Todo, incluidos trabajadores extranjeros con convenio, artistas y faena.
- **Recomiendo (a).** Agregaría (b) solo cuando Campo tenga cliente pagando, porque cada régimen exige su propio lote de vectores firmados.

**3. ¿Cómo se contrata y qué firma el validador?**
- (a) Un contador auditor laboral externo, pagado por hora o por versión, que firma los vectores con firma electrónica avanzada sobre su sha256.
- (b) Un contador socio que también revende: más barato, pero con conflicto de interés.
- (c) Validación solo en paralelo contra el software actual del piloto.
- **Recomiendo (a) más un paralelo de 2 a 3 meses con cada piloto.** (c) sola no basta: compara contra otro software, que también puede equivocarse.

**4. ¿Qué responsabilidad asume Hefesto?**
- (a) Solo software: el empleador revisa y carga, y los términos limitan la responsabilidad.
- (b) Servicio gestionado: Hefesto procesa y revisa. Cobra más, pero es asesoría laboral y exige seguro de responsabilidad civil profesional.
- **Recomiendo (a)**, con un bloqueo duro: no se cierra el período sin la revisión del usuario. Los términos los ve un abogado.

**5. ¿Hay plan gratis frente a Buk Starter?**
- (a) No hay plan gratis.
- (b) Una calculadora pública de liquidación, sin guardar datos (landing Blade), como embudo.
- (c) Gratis hasta N trabajadores: rompe la regla «lo gratis no trata datos de terceros».
- **Recomiendo (b).** Captura búsquedas sin tratar datos personales, y reutiliza el motor y sus vectores.

## Enfoques de construcción

- **A. Módulo `remuneraciones` en el núcleo, con el motor en `hefesto/php` (recomendado).**
  - El motor va en `Hefesto\Chile\Remuneraciones`, como funciones puras.
  - Los vectores van en `core-rs/vectores/v1/remuneraciones/*.json`, con el mismo patrón que `iva.json` y `venta.json`. Un vector es un caso completo: entradas, tablas vigentes y salida esperada.
  - Una paridad en Rust se puede agregar después, sin reescribir los vectores.
  - El módulo sigue el molde `presets/modulos/<slug>`, con el tenant de `comun`.
- **B. Polars o Python para el cálculo masivo, como dice la ficha.** Es innecesario hasta 100 trabajadores y suma un segundo lenguaje que el validador tendría que auditar. **Descartado en el MVP.**
- **C. Revender o integrar un motor existente.** No hay API pública; el módulo de Odoo es OPL-1. **Descartado.**

## MVP vendible

**Entra:**
- Ficha del trabajador cifrada, contrato y anexos con alerta de registro en la DT: 15 días hábiles (art. 9 bis) [V].
- Tablas paramétricas con vigencia:
  - UF diaria desde la API del Banco Central (BDE, gratis, con clave en `.env`) [V];
  - UTM mensual cargada desde el SII y confirmada por una persona [V: sin API];
  - topes, tasas de AFP, SIS, AFC, mutual, Ley SANNA (0,03%), asignación familiar e ingreso mínimo ($553.553 desde mayo 2026) [V];
  - aporte de la Ley 21.735 por componente.
- Liquidación mensual con su máquina de estados: borrador → calculada → revisada → cerrada. Lo cerrado es inmutable y una corrección se hace con una reliquidación.
- Impuesto único con los tramos en UTM, contrastado con la tabla en pesos que publica el SII.
- Gratificación del art. 50 con tope de 4,75 ingresos mínimos al año [V].
- Archivo de Previred v101 y CSV del LRE, más una lista de plazos: Previred el día 13, el LRE a los 15 días hábiles.
- Cálculo y borrador del finiquito: indemnizaciones, aviso previo y feriado proporcional. Plazo de 10 días hábiles. Alerta de la Ley Bustos si hay cotizaciones impagas (art. 162). La emisión se hace en Mi DT [V].
- Portal del trabajador en Inertia, con parada con César: liquidaciones en PDF con sha256 y sus certificados.

**Queda fuera:**
- control de asistencia;
- pago de sueldos (nómina bancaria) y de cotizaciones;
- regímenes especiales (pregunta 2);
- multiempresa del contador;
- WhatsApp (R7): una liquidación no viaja por WhatsApp, solo el aviso «hay un documento nuevo»;
- IA (R8) sobre sueldos;
- declaraciones juradas anuales al SII (DJ 1887) [no lo sé: formato no verificado].

**Riesgos legales y su mitigación:**

| Riesgo | Mitigación |
|---|---|
| Error de cálculo, con multas (art. 506: 1–60 UTM) y demandas | Vectores firmados por versión del motor. Un cambio de regla o de formato no se despliega sin vectores nuevos firmados. Paralelo con cada piloto. Bloqueo de cierre sin revisión |
| Datos sensibles (salud, sindicato, alimentos) | `CifradoCast` por campo; un permiso «remuneraciones» separado de los roles de U2; bitácora de lecturas; logs sin montos ni RUT; evaluación de impacto antes de vender |
| Rol de Hefesto | El empleador es el responsable y Hefesto el encargado, con contrato de encargo. Subencargados declarados: Banco Central no, porque solo se le consultan índices |
| Retención | El LRE y la liquidación se conservan el plazo que diga el validador [no lo sé]. Supresión con constancia al vencer |
| Tablas desactualizadas | La tarea mensual no cierra un período si falta la UTM, la tasa de AFP o el SIS de ese período: falla en voz alta, nunca usa el valor anterior |

## Qué valida el validador externo y con qué vectores

**Qué valida:**
- (1) que cada regla del motor corresponda a la norma vigente que se cita;
- (2) los vectores de cálculo;
- (3) que un archivo de Previred y uno del LRE generados por el sistema **se carguen sin rechazo** en una cuenta real del piloto;
- (4) los textos del finiquito y los términos de uso, junto con el abogado.

Firma un manifiesto con el sha256 de cada vector y la versión del motor. Revalida en cada cambio de regla: enero (ingreso mínimo), agosto de cada año (escalón de la Ley 21.735), el 26-abr-2028 (40 h) y cada versión nueva de Previred o del LRE. Los cambios mensuales de UF, UTM y tasas no exigen una firma nueva, porque los vectores las reciben como entrada.

**Lotes de vectores (unos 60 casos):**
- **Bordes de tope:** 89,99, 90 y 90,01 UF (AFP y salud) y 135,2 UF (AFC). Una Isapre pactada en UF por sobre el 7%.
- **Impuesto único:** cada límite de tramo (13,5, 30, 50, 70, 90, 120 y 310 UTM) ±1 peso, con la tabla de dic-2026 del SII.
- **Ley 21.735:** un mes con licencia parcial (RIMA; rentabilidad protegida solo por los días trabajados) y la retroactividad entre julio y agosto de 2026.
- **Mes parcial:** ingreso y egreso a mitad de mes.
- **Gratificación:** con y sin tope de 4,75 ingresos mínimos.
- **Horas extra:** con 42 h y con 44 h según la fecha.
- **Semana corrida:** con comisiones.
- **Asignación familiar:** tramos A a D en sus bordes.
- **AFC:** contrato indefinido, plazo fijo e indefinido con 11 años o más.
- **Descuentos:** cuota sindical, retención de alimentos y anticipo.
- **Finiquito:** por necesidades de la empresa con 11 años o más, renuncia con feriado proporcional y despido con cotizaciones impagas (bloqueo).
- **Archivos:** un archivo Previred y un LRE «dorados» por versión de formato, comparados byte a byte.

## Frontera con Campo (08) y Karin (02)

- **Campo** registra la producción a trato por temporero y día y la cierra por período. Entrega a Remuneraciones un evento de outbox (`campo.periodo_cerrado`) o un CSV con haberes variables por RUT: monto del trato, días y labor.
  - Campo **no** calcula liquidaciones, cotizaciones ni el piso del ingreso mínimo.
  - El piso del ingreso mínimo y el tope de regalías del 50% en temporada agrícola [V-3º: folleto antiguo de la DT; verificar con el validador] los valida Remuneraciones.
  - El maestro del trabajador es Remuneraciones cuando el cliente tiene los dos módulos. Sin Remuneraciones, Campo exporta un CSV para el contador.
- **Karin** vive en Central (brief 02) y Remuneraciones en la isla.
  - En el MVP no hay sincronización automática: Remuneraciones exporta la nómina (nombre y correo, sin montos) para que Karin registre la entrega del protocolo.
  - Remuneraciones **nunca** recibe datos de un caso. Las medidas de resguardo de Karin no pueden rebajar la remuneración (ORD. 196/17 de 2026, ya verificado en el brief 02), pero eso lo cumple el empleador: no hace falta un vínculo técnico.

## Mapa de reutilización

| Pieza | Dónde | Uso |
|---|---|---|
| `comun` | spec de piezas comunes §5 (líneas 107–140) | Tenant, `Dinero`, `IndiceDeBusqueda` (búsqueda por RUT), historial de transiciones, reloj `America/Santiago`, idempotencia, outbox (Campo → Remuneraciones) y ARCOP compuesto |
| P6 `documentos` | piezas comunes §8.2 | Solo el PDF más sha256 y la emisión inmutable de la liquidación cerrada. La numeración comercial no aplica |
| P8 máquinas | `packages/hefesto-php/src/StateMachine/` | Liquidación y finiquito |
| RUT | `packages/hefesto-php/src/Chile/Rut.php:16-178` | Trabajador |
| UF/UTM a pesos | `core-rs/crates/hefesto-chile/src/indices.rs` (`to_clp`, half-up) | **Existe solo en Rust**; hay que portarlo a `hefesto-php` con su vector |
| Cifrado | `CifradoCast` (laravel-shared, `Privacidad/CifradoCast.php:34`) | Licencias, Isapre, sindicato, cuenta bancaria |
| U2 roles | spec U2:241-243 | owner y manager, más una habilidad nueva «remuneraciones» |
| Calendario de días hábiles y feriados | **Nuevo en Karin** (brief 02) | Plazos del LRE, del finiquito y del registro de contratos. Debe ser una pieza común, no de Karin |
| U1 notificaciones | piezas comunes §3.6 | Avisos de plazos |
| PU-4 Derechos | plataforma, línea 629 | Venta como complemento |

**Lo nuevo de verdad:**
- el motor de cálculo y sus vectores;
- las tablas paramétricas con vigencia y su actualización;
- los generadores de Previred v101 y del LRE;
- el finiquito;
- el portal del trabajador.

## Tamaño y dependencias

**Tamaño: L, de 10 a 14 semanas de construcción [I],** más el tiempo del validador y 2 a 3 meses de paralelo con un piloto antes de vender.

**Bloqueantes:**
1. `presets/modulos/` y `comun` en `develop` (hoy no están).
2. El calendario de feriados como pieza común.
3. U2 integrado.
4. PU-4 Derechos.
5. **El validador contratado** antes de sellar el plan del motor: los vectores son las pruebas de aceptación del plan.
6. Un piloto dispuesto a correr en paralelo.

---

## Anexo A: verificación legal (fuente oficial, 1-dic-2026)

| Punto | Vigente, en resumen | URL | ¿Cambia el diseño? |
|---|---|---|---|
| LRE | Art. 62 (5 o más trabajadores; los demás pueden usarlo) y art. 515 (Ley 21.327); D.S. 14/2023; 15 días hábiles; CSV con «;» y unos 147 códigos; solo Mi DT; rectificable; vale el último archivo. Si hoy es obligatorio para todos: [no lo sé] | dt.gob.cl/portal/1626/w3-article-119843.html · …/1628/w3-article-119851.html · suplemento: …/articles-119843_recurso_4.pdf | Sí |
| Finiquito electrónico | Art. 177: voluntario para el trabajador; si lo rechaza, se hace presencial. Plazo de 10 días hábiles. Mi DT consulta a Previred. Sin API | dt.gob.cl/portal/1626/w3-article-117245.html | Sí: solo cálculo y borrador |
| Ley Bustos | Art. 162: sin cotizaciones pagadas, el despido no termina el contrato | Código del Trabajo, ed. DT dic-2026 | Sí: bloqueo |
| Gratificación | Art. 50: 25% de lo devengado, con tope de 4,75 ingresos mínimos al año | idem | Sí |
| Ingreso mínimo | $553.553 desde el 1-may-2026 (Ley 21.830); $539.000 antes (Ley 21.751) | bcn.cl idNorma=1225354 · 1214530 | Sí: tabla con vigencia |
| 40 horas | 42 h desde el 26-abr-2026; 40 h desde el 26-abr-2028 | dt.gob.cl/legislacion/1624/w3-article-129008.html | Sí |
| Asistencia | Res. Ex. 38/2024: certificación de un tercero más autorización de la DT | dt.gob.cl/legislacion/1624/w3-article-127454.html | Sí: fuera del MVP |
| Registro de contratos | Art. 9 bis: 15 días hábiles (los anexos también) | dt.gob.cl/portal/1626/w3-article-121013.html | Sí: alertas |
| Previred | 105 campos, v101 (nov-2026), 861 caracteres; pago el día 10, o el 13 si es electrónico. API: [no lo sé] | previred.com/documents/FormatosArchivos/FormatoLargoFijoPorPosicion.pdf · spensiones.cl/…/w3-article-16885.html | Sí |
| Topes 2026 | 90 UF (AFP, salud y accidentes) y 135,2 UF (AFC), desde febrero | previred.com/indicadores-previsionales/ | Sí |
| Tasas | SIS 1,79%; AFP de 10,46% a 11,45%; AFC 0,6 + 2,4 (indefinido), 3% (plazo fijo) y 0,8% (11 años o más); SANNA 0,03%; ISL básica 0,93% [composición: no lo sé] | previred.com · suseso.cl/607/articles-775108_archivo_01.pdf · isl.gob.cl/cotizaciones | Sí |
| Ley 21.735 | Empleador: 3,5% (ago-2026), 4,25% (ago-2027) y hasta 8,5% (ago-2033); campos 28, 29, 94 y 95 | previsionsocial.gob.cl/…/Nota-Tecnica-Reforma-de-Pensiones-Ley-N°21.735.pdf · previred.com/wp-content/uploads/2026/07/PPT-Cambios-Reforma-Agosto-2026.pdf | Sí |
| «Ley 21.578» | Es el reajuste del ingreso mínimo 2023, no un aporte | sinim.gov.cl/archivos/home/894/Ley_N21_578.pdf [V-3º] | Corrige la ficha |
| Impuesto único | Tabla mensual en pesos; UTM de dic-2026: $72.802; exento hasta 13,5 UTM; 40% sobre 310 UTM | sii.cl/valores_y_fechas/impuesto_2da_categoria/impuesto2026.htm · …/utm/utm2026.htm | Sí |
| Asignación familiar | A $22.601 (hasta $649.039), B $13.870, C $4.382, D $0, desde mayo 2026 | previred.com/indicadores-previsionales/ [no la vi en IPS] | Sí |
| UF | API de la BDE del Banco Central: gratis, con registro y token, 5 consultas por segundo | si3.bcentral.cl/estadisticas/Principal1/Web_Services/acceso_api.html | Sí |

**No verificado:**
- API o certificación de software de Previred.
- Versión del LRE posterior a 2022.
- Certificado de cumplimiento del LRE.
- Multa específica por no cargar el LRE.
- Plazo de conservación del LRE.
- DJ 1887.
- Artículos de la temporada agrícola (arts. 93 y siguientes).

## Anexo B: mercado (1-dic-2026)

| Producto | Precio público | Notas |
|---|---|---|
| Buk | Starter **gratis hasta 20**; Basic 1,5 UF + IVA; Advanced desde 2,6 UF [V-3º: buk.cl/precios] | Starter, «cálculo limitado», no menciona LRE |
| Nubox | 1,5 UF hasta 10 trabajadores; 1,8 hasta 50; 2,1 hasta 100; +0,2 UF por trabajador adicional; empresas ilimitadas [V-3º: nubox.com/planes-y-precios] | Portal (1 UF) y Mi DT (0,45 UF) se cobran aparte. Es el único que vende al contador con precio público |
| Rex+ | 0,039 UF por colaborador, mínimo 4 UF [V-3º: rexmas.com] | LRE, Previred y finiquito con firma; deja fuera a la micro |
| Kame (Siigo) | Mi PYME 1 UF (promoción) [V-3º] | Incluye contabilidad |
| Laudus | 2 UF más 4 UF de implementación [V-3º] | ERP |
| Talana, Defontana, Softland, Transtecnia | Solo cotización | Talana: 0,08–0,15 UF por colaborador, según Laudus (competidor) [V-3º] |
| Open source | Nada mantenido (`odoo-chile/l10n_cl_hr_payroll`, 2018; módulo OPL-1) | El motor es propio |

**Lectura:** competir por precio con Buk gratis no da. Lo que diferencia de verdad es tener Remuneraciones dentro de la misma isla que el POS (comisiones), Campo (trato) y Caja, más vectores públicos verificables firmados por un tercero.
