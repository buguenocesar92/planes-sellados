# 07 · Hefesto Prevención: gestión preventiva bajo el DS 44. Brief de brainstorming (1-dic-2026)

**Entidad:** Hefesto. Trabajo de solo lectura: no se editó ningún repo.
**Fuentes:**
- Ficha §2.7 de `hefesto-sistemas-nuevos-propuesta-20261201.md`.
- Plataforma unificada §5.3 y §6.1.
- Piezas comunes (`hefesto-piezas-comunes/.../2026-12-01-nucleo-piezas-comunes-design.md`).
- Brief 02 Karin.
- `hefesto-scaffold` (`origin/develop` y ramas `feature/md-sync` y `feature/cumplimiento-spec`).
- Web oficial, consultada el 1-dic-2026.

**Marcas:**
- **[V]**: verificado en fuente oficial.
- **[V-3º]**: verificado solo en el sitio del propio proveedor.
- **[I]**: inferencia propia.
- **[no lo sé]**: no se pudo verificar.

Copia local temporal del DS 44 y de la Circular 3855: `/tmp/claude-1000/-home-cesar-Dev/5ab72ec0-9bff-41c5-bbfd-d6779d111bd1/scratchpad/ds44/`.

---

## A. Brief para la parada con César

### Lo que entiendo
Prevención es una herramienta para cumplir el DS 44 en terreno. Sus partes:
- matriz de peligros y riesgos (MIPER);
- programa de trabajo preventivo con responsables y plazos;
- información de riesgos al ingresar (la ex ODI);
- capacitaciones y charlas firmadas por los trabajadores;
- entrega de EPP;
- inspecciones con foto;
- investigación de accidentes;
- comité paritario o delegado.

Todo queda registrado como evidencia sellada y ordenada como pide la SUSESO.

El cliente que multiplica la venta es el **prevencionista externo que atiende a varias pymes**. Detrás vienen las constructoras pequeñas, los talleres, el agro y el transporte. El valor no está en «digitalizar la carpeta», porque eso las mutualidades ya lo regalan. Está en tres cosas que el regalo no trae: **captura sin señal con firma y foto en la faena**, **vista multiempresa del asesor** y **evidencia verificable** ante una fiscalización.

### Hallazgos que cambian el diseño

**Corrigen o invalidan la ficha**
1. **No es «DS 44 de 2024».** Es el Decreto 44 **de 2023** del MINTRAB: promulgado el 3-ago-2023, publicado en el Diario Oficial el 27-jul-2024 y **vigente desde el 1-feb-2025**. Deroga por completo el DS 40 y el DS 54 de 1969 [V: bcn.cl/leychile/navegar?idNorma=1205298].
2. **El sustituto gratis lo exige la norma.**
   - El art. 72 del DS 44 y la Circular SUSESO 3855 (27-ene-2025, Anexo 62) obligan a cada organismo administrador a dar a sus adherentes un sistema digital de registro. Debe traer formatos de MIPER, programa, investigación de accidentes, CPHS, EPP, capacitación e inspecciones [V: suseso.gob.cl/612/w3-article-745856.html].
   - Ya lo ofrecen ACHS Gestión, la plataforma de la Mutual y el Sistema de Registro de Mi ISL. IST solo publica formatos descargables [V-3º].
   - El dolor de la ficha, «lo llevan en carpetas», ya tiene solución gratis. Lo que no traen esos sistemas es modo sin conexión, firma en terreno ni vista multiempresa [V-3º, según lo que publican].
3. **«Competidor: no lo sé» es falso: el mercado está poblado** (§C). Worklite y Tazki ya venden firma sin señal y DS 44. Asymetrics tiene un **plan asesor a $49.990 y $79.990 al mes**, y Quiero Prevención cobra **10 UF + IVA al mes**.
4. **Las mutualidades y el ISL no tienen API para terceros.** La DIAT y el registro de incidentes se hacen en el portal de cada organismo. El web service SISESAT de la SUSESO lo usan los organismos administradores, no las empresas [V: suseso.cl/606/articles-19908_evast_f_ws.pdf]. «Reportes para la mutualidad» solo puede significar **un paquete exportable y una guía**, como el paquete para Mi DT de Karin.
5. **La firma electrónica de la entrega de EPP no está asegurada.**
   - La DT autoriza los sistemas de documentación electrónica caso a caso (Dictamen 0789/15).
   - **Rechazó** comprobantes electrónicos de EPP (Ord. 738/2024 y 096/2026) y **aprobó** otros (Ord. 754/2025, y el 421/2026 para capacitaciones de un tercero) [V: dt.gob.cl/legislacion/1624/w3-article-126715.html].
   - El DS 44 sí prefiere el formato electrónico para registros y actas (arts. 39 y 72).
   - Conclusión: no se puede vender «firma válida ante la DT» sin más, aunque un competidor lo haga.
6. **El Reglamento Interno de Higiene y Seguridad (RIHS) lo exige el DS 44 a *todo* empleador** (art. 56). Se ingresa en la web de la DT y de la SEREMI 30 días antes de que rija. El umbral de 10 trabajadores del art. 153 del Código del Trabajo es el del reglamento interno de orden, higiene y seguridad (RIOHS).

**Reglas que entran al modelo [V: DS 44 y Ley 16.744, idNorma 28650]**
- **Tramos por dotación, medida por empresa, faena o sucursal:**
  - Delegado de SST de 10 a 25 trabajadores (art. 66).
  - Sistema de gestión simplificado hasta 25 (art. 64).
  - Comité paritario (CPHS) sobre 25 (art. 23 DS 44; art. 66 de la Ley 16.744).
  - Sistema de gestión SST de la empresa principal cuando, sumando contratistas, hay más de 50 (art. 66 bis; el DS 76 sigue vigente [I, por inferencia del texto]).
  - Departamento de Prevención sobre 100 (art. 50). Sus tablas de horas no las pude leer.
  - Estos tramos deciden **qué módulos se activan**.
- **Plazos que hay que cronometrar:**
  - programa dentro de 30 días desde la MIPER (art. 8);
  - MIPER anual, y además ante un accidente, una enfermedad profesional, un cambio o un riesgo grave (art. 7);
  - curso de 8 horas cada 2 años como máximo (art. 16);
  - EPP: 1 hora al ingresar y cada año (art. 13);
  - CPHS: reunión mensual, actas «preferentemente digitales», mandato de 2 años y calendario de elección (arts. 26–43);
  - simulacro anual (art. 19);
  - DIAT en 24 horas (DS 101 art. 71, según ChileAtiende; no leí el DS 101);
  - accidente grave o fatal: aviso **inmediato** a la Inspección y a la SEREMI y suspensión de faenas (art. 76 Ley 16.744).
  - Casi todo se cuenta en días corridos. El calendario de días hábiles de Karin casi no se usa aquí [I].
- **Indicadores:** tasas de accidentabilidad (anual), frecuencia (mensual) y gravedad (semestral), desagregadas por sexo (arts. 73–75).
- **Investigación de accidentes:** con la metodología que indique el organismo administrador (art. 71). Que sea árbol de causas lo leí solo en la ficha de la Circular 3850.
- **Riesgos psicosociales, violencia y acoso con enfoque de género** van dentro de la MIPER (art. 7). Es el **puente natural con Karin**: el mismo empleador, el mismo protocolo y la misma evidencia.
- **Ley 21.719:** rige desde el 15-oct-2027 (ya verificado en el brief 02). Mientras tanto se diseña con su estándar: la vigilancia de salud (art. 67) y los datos de accidentados son datos sensibles.

### Preguntas para César (cada una cambia lo que se construye)

**1. ¿A quién se le vende primero?**
- (a) Al prevencionista externo, con modo asesor: una cuenta que ve N empresas, cada una aislada.
- (b) A la empresa directamente.
- (c) A las dos desde el primer día.

Lo que intercambian:
- (a) es el canal que multiplica y el segmento donde hay precio público comparable (Asymetrics: $49.990 a $79.990 al mes). Exige un modelo de membresía entre organizaciones que U2 todavía no tiene, el mismo que Karin dejó para su fase 2.
- (b) es más simple, pero compite de frente con lo que la mutualidad regala.
- (c) duplica el recorrido y el precio.

**Recomiendo (a).** Construir la membresía multiempresa una vez sirve a Karin, a Prevención y luego a Remuneraciones.

**2. ¿Dónde corre?**
- (a) Un módulo multi-tenant dentro de Central, la misma decisión que Karin (a): RLS y una llave por organización.
- (b) Una isla por empresa cliente.
- (c) Una isla por prevencionista con sus N empresas dentro.

Lo que intercambian:
- (b) no calza con un precio cercano a 1–2 UF ni con un asesor de 20 pymes.
- (c) es razonable en costo, pero mezcla en una base a empleadores distintos bajo el control de un tercero, y si el prevencionista se va hay que separarlos.
- (a) rompe la regla «pago = isla» de la plataforma (§5.3), igual que Karin.

**Recomiendo (a)**, con la regla de que las empresas son tenants y el prevencionista es un miembro invitado, nunca el dueño de los datos. **Depende de lo que César responda a la pregunta 1 de Karin.** Si allá dice isla, acá también.

**3. ¿Qué valor legal tiene la firma en terreno?**
- (a) Firma simple: trazo en pantalla, RUT y PIN del trabajador, hora, GPS y hash sellado en la bitácora. Se presenta como *registro de gestión* y la herramienta no dice que «vale ante la DT».
- (b) Lo de (a), más un expediente preparado para que cada cliente pida su pronunciamiento a la DT según el Dictamen 0789/15.
- (c) Solo papel: imprimir, firmar y subir el escaneo con su hash, como las actas de Karin.

Lo que intercambian:
- (a) es lo que vende la competencia, pero queda expuesta a un rechazo como el del Ord. 738/2024.
- (b) suma trabajo documental, no de código.
- (c) es seguro, pero pierde la razón de existir del producto.

**Recomiendo (a) con la salida de (c) para el EPP y con (b) como servicio.** Un abogado laboral revisa los textos antes de la spec.

**4. ¿Cómo es el modo sin conexión? (lo comparte con Campo)**
- (a) PWA sobre `hefesto-mobile-ui`, con IndexedDB cifrado y outbox idempotente, ya en develop.
- (b) App instalable con Tauri (el puente nativo ya está declarado), con cámara y almacenamiento más confiables.
- (c) Lo de (a) en el MVP y (b) cuando Campo lo pida.

Lo que intercambian:
- (a) se publica sin tiendas, pero falta todo lo binario: hoy la cola solo lleva JSON, así que fotos y trazos son nuevos. Además, el navegador puede borrar el almacenamiento de una PWA en iOS. Esto último lo sé de memoria y no lo verifiqué hoy.
- (b) suma firma de binarios, tiendas y D8b, porque la razón social bloquea Apple.

**Recomiendo (c).** El *contrato* de captura sin conexión se define una sola vez para Prevención y Campo: entidades, adjuntos por contenido con hash y sincronización.

**5. ¿Qué entra en el MVP y qué en Gratis?**
- (a) MVP de hasta 25 trabajadores por faena: MIPER, programa, información de riesgos, charlas y capacitación, EPP, inspecciones, accidentes y delegado. Sin CPHS ni Departamento.
- (b) Lo de (a) más el CPHS completo: elecciones, actas y acuerdos.
- (c) Lo de (a) más contratistas y acreditación.

Lo que intercambian:
- (a) cubre a la mayoría de las pymes y deja fuera lo que ACHS ya regala para comités.
- (b) abre empresas de 26 a 100 trabajadores, que pagan más.
- (c) es otro producto, el de Acredix, con otra competencia.

**Recomiendo (a), con (b) en la fase 2.** Para Gratis, solo una MIPER y un programa de una empresa, sin captura en terreno: es la puerta del asesor, no lo que la mutualidad ya regala.

### Enfoques de construcción
- **A. Módulo del núcleo con un front de terreno aparte (recomendado).**
  - Panel del asesor y de la empresa en Filament `->spa()`.
  - Captura en terreno como PWA en React con `hefesto-mobile-ui`, en una página completa, nunca dentro de Filament.
  - Sincronización por `SyncBatchController` (rama `md-sync`).
  - Evidencia en el módulo Cumplimiento.
  - Lo que se paga una vez sirve para Campo.
- **B. Solo la «capa de terreno» sobre lo que regala la mutualidad.**
  - Captura sin conexión y firma, con export en la estructura del Anexo 62 para cargarlo en ACHS Gestión o en Mi ISL.
  - Es más chico (tamaño S–M) y no compite con lo gratis. Pero no hay API para cargar, así que el cliente sube a mano, y el producto vale menos.
- **C. Comprar o integrar un SaaS existente y revenderlo.** No encontré uno con API ni programa de socios. Descartado [no lo sé].

### MVP vendible
**Dentro del MVP:**
- Empresas y faenas con su dotación. El tramo activa los módulos.
- Trabajadores con RUT cifrado.
- MIPER por proceso, tarea y puesto, con la pestaña psicosocial enlazada a Karin, más su versión anual o por evento.
- Programa con medidas, responsables, plazos y aprobación del representante legal.
- Información de riesgos al ingresar.
- Capacitaciones y charlas de 5 minutos con firma masiva en el celular del supervisor.
- Entrega de EPP con firma o con acta en papel.
- Inspecciones con checklist, foto y GPS con consentimiento, y hallazgo → acción correctiva.
- Accidente: registro, investigación con máquina de estados, medidas y relojes, aviso de grave o fatal con la lista de llamadas, y paquete para la DIAT con su guía.
- Delegado.
- Tasas por sexo.
- Repositorio en la estructura del Anexo 62.
- Vista multiempresa del asesor.

**Fuera del MVP:**
- CPHS completo.
- Departamento de Prevención.
- Contratistas y DS 76.
- RIHS asistido.
- App Tauri.
- Integración con mutualidades (no existe).
- IA (R8) sobre accidentes.
- Vigilancia de salud (PREXOR y otros).

**Riesgos legales y su mitigación:**

| Riesgo | Mitigación |
|---|---|
| Un cumplimiento incompleto termina en accidente y el cliente culpa a la herramienta | Términos: herramienta, no asesoría ni reemplazo del experto. Los módulos obligatorios por tramo se muestran como pendientes, nunca se ocultan |
| Firma rechazada por la DT | Pregunta 3. Sin la frase «válida ante la DT». Salida en papel para el EPP. Expediente para el pronunciamiento |
| Datos de salud de accidentados (sensibles) | Minimización: lo clínico va en la DIAT del organismo, no aquí. Se guardan días perdidos y tipo de lesión codificado. Acceso por asignación al caso, como en Karin, y evaluación de impacto |
| Fotos con rostros y GPS de trabajadores | Consentimiento y finalidad declarados. GPS solo en el momento de la captura, sin seguimiento. Retención definida. Las fotos nunca quedan en la caché del service worker |
| Cadena de encargo (empresa → prevencionista → Hefesto) | Contrato de encargo con la empresa, que es la responsable. El prevencionista entra como usuario invitado, no como dueño. Subencargados declarados |
| Ley 21.719, vigente desde el 15-oct-2027 | Diseño desde ya con su estándar: registro de tratamiento, exportación y supresión por titular (P1/ARCOP) |

### Tamaño y dependencias
- **Tamaño:** **M alto, de 6 a 9 semanas [I].** La ficha decía M, pero suben el esfuerzo:
  - los adjuntos binarios sin conexión;
  - la firma con trazo;
  - los tramos;
  - la MIPER;
  - el modo asesor.
- **Bloqueantes:**
  - `comun` y P6 `documentos` de las piezas comunes;
  - fusionar `feature/md-sync` en develop (hoy son 43 archivos fuera de develop);
  - el módulo Cumplimiento (spec en rama, sin código);
  - U2 más la membresía multiempresa (pregunta 1);
  - la decisión de Karin sobre dónde corre;
  - definir el contrato de captura sin conexión **antes** que Campo.
- **Bloqueantes no técnicos:**
  - un abogado laboral para la firma, los términos y la retención;
  - la evaluación de impacto;
  - un prevencionista piloto que valide la MIPER y los flujos.

---

## B. Verificación legal (fuente oficial, consultada el 1-dic-2026)

| Norma o punto | Vigente, en resumen | URL | ¿Cambia el diseño? |
|---|---|---|---|
| DS 44/2023 MINTRAB | Publicado en el Diario Oficial el 27-jul-2024 y vigente desde el 1-feb-2025. Deroga el DS 40 y el DS 54. Arts. 7 (MIPER), 8 (programa en 30 días), 13 (EPP y capacitación de 1 h), 15 (información de riesgos), 16 (curso de 8 h cada 2 años o menos), 19 (simulacro anual), 20 (coordinación con contratistas), 23–43 (CPHS), 50–55 (Departamento), 56–57 (RIHS para todos), 64–66 (simplificado y delegado), 71 (investigación), 72 (registro, preferentemente electrónico), 73–75 (tasas por sexo) | https://www.bcn.cl/leychile/navegar?idNorma=1205298 | Sí: el modelo completo |
| Ley 16.744 | Art. 66 (CPHS sobre 25 y Departamento sobre 100), 66 bis (empresa principal con más de 50), 68 (EPP gratuito), 76 (denuncia inmediata; grave o fatal con aviso a la Inspección y a la SEREMI y suspensión de faenas; multa de 50 a 150 UTM) | https://www.bcn.cl/leychile/navegar?idNorma=28650 | Sí: alertas |
| DIAT en 24 h | DS 101 art. 71, citado por ChileAtiende. Se presenta ante la mutual o el ISL. No leí el DS 101 | https://www.chileatiende.gob.cl/fichas/68785 | Sí: reloj y paquete |
| Circular SUSESO 3850 (26-dic-2024) | Adecúa el Libro IV del Compendio al DS 44. La metodología de investigación la fija el organismo administrador | https://www.suseso.gob.cl/612/w3-article-744080.html | Sí |
| Circular SUSESO 3855 (27-ene-2025) | Capacitaciones (orientación de 8 h, CPHS de 20 h). Anexo 62: sistema de registro documental (carpetas por tema y año, identificador único, formatos abiertos, vínculos). Plataforma de incidentes (P13 en GRIS, trimestral) | https://www.suseso.gob.cl/612/w3-article-745856.html | Sí: estructura del repositorio y del export |
| Circulares 3866 y 3900 | Autoevaluación y Plan Anual 2026. Solo las vi por buscador | — | No lo sé |
| Circular 3335 | Derogada; integrada al Libro IV, Título II, letra H (accidentes graves y fatales) | https://www.suseso.gob.cl/612/w3-article-41203.html | No |
| Documentación electrónica DT | Dictamen 0789/15: se autoriza caso a caso. Rechazos de EPP: Ord. 738/2024 y 096/2026. Aprobaciones: 754/2025 y 421/2026 | https://www.dt.gob.cl/legislacion/1624/w3-article-126715.html | Sí: pregunta 3 |
| API SUSESO (SISESAT) | Web service XML con token. Lo usan los organismos administradores, no los empleadores | https://www.suseso.cl/606/articles-19908_evast_f_ws.pdf | Sí: sin integración |
| Protocolos MINSAL | PREXOR, TMERT, psicosocial y PLANESI publicados. No encontré UV ni CEAL-SM en MINSAL | https://www.minsal.cl/salud-ocupacional/ | Fuera del MVP |
| Sin verificar | Tablas de los arts. 54–55 (horas del experto), DS 76, DS 101 y retención de los registros | — | No lo sé |

---

## C. Mercado (sitios visitados el 1-dic-2026; los datos son los que publica cada proveedor)

| Competidor | Lo que destaca | ¿Nombra el DS 44? | Precio público |
|---|---|---|---|
| Worklite (worklite.cl) | MIPER, charlas con PIN, EPP firmado, firma sin señal, contratistas | Sí | No |
| Tazki (tazki.cl) | MIPER, EPP firmado por las dos partes, inspecciones sin conexión, árbol de causas | Sí | No |
| Clodi (clodi.cl) | IPER, EPP, permisos, accidentes, app | Sí | No |
| Asymetrics (asymetrics.cl) | Matrices, firma «válida ante la DT», **panel de asesor multiempresa** | Sí | Asesor $49.990 al mes, Asesor PRO $79.990 al mes (supongo CLP) |
| SFTI Pro (sfti.cl) | Incluye **CPHS**, árbol de causas, ART | «En adaptación» | No |
| Quiero Prevención (quieroprevencion.cl/app) | Capacitaciones, QR por trabajador, varios RUT | Sí | 10 UF + IVA al mes (hasta 100 trabajadores) … 30 UF |
| Acredix (acredix.cl/precios) | Acreditación de contratistas con IA | Solo formatos | 4,37 / 6,21 / 8,17 UF + IVA al mes; tiene plan gratis |
| Buk (módulo SST) | Obligaciones precargadas; firma «próximamente» | Sí | No |
| Confirmer360, ZYGHT | ISO 45001 y HSE para grandes empresas | Varía | No |
| SafetyCulture → Mitti (mitti.com/pricing) | Checklists genéricos | No | Gratis hasta 10 usuarios; USD 24 por usuario al mes |
| Prevenciona (consultora con software) | Asesoría más software | Sí | Desde 10 UF al mes |
| **Mutualidades** | ACHS Gestión, Mutual y Mi ISL: registro DS 44 gratis por norma. IST: formatos | Sí | **Gratis** |

- **Sin confirmar:** Prevsis (existe, pero su sitio rechazó la conexión), Foco en Obra y Pharus (solo citados por un competidor) y una lista larga de nombres sin sitio.
- **Asesoría externa:** hora del prevencionista de 2 a 2,5 UF; plan pyme con 2 visitas a $315.000 al mes (chileprevencion.cl/tarifario-2027) [V-3º].
- **Precio [supuesto]:**
  - Para el asesor, entre 1,2 y 2 UF al mes por cuenta con N empresas, lo que calza con Asymetrics.
  - Para la empresa, un complemento de 0,5 a 1 UF.
  - Una isla por empresa no cabe en ninguno de los dos.

---

## D. Mapa de reutilización

| Pieza | Dónde | ¿Sirve? |
|---|---|---|
| P1 `clientes` y `comun` | Spec de piezas comunes §5–§6 (`PerteneceATenant`, `IndiceDeBusqueda`, `CifradoCast`, `com_transiciones`, `comun:vencimientos`, `com_outbox`, ARCOP compuesto) | **Sí** para tenant, RUT cifrado con hash, vencimientos e historial. El **trabajador no es un `Cliente`**: es un titular nuevo que se registra como fuente en `BuscaTitularesCompuesto` |
| P6 `documentos` | §8.2 (PDF con dompdf, QR, sha256, emisión inmutable, disco privado) | **Sí:** actas de charla, comprobante de EPP, informe de accidente y paquete DIAT |
| P8 máquinas de estado | `packages/hefesto-php/src/StateMachine/`, `hefesto.statemachine/v1` (sin plazos; los vencimientos van por comando) | **Sí:** accidente, acción correctiva, MIPER y programa |
| P4 `inventario` | §8.4: tipos `venta…conteo` | **Parcial:** el stock de EPP sí; la *entrega a un trabajador* no es un tipo existente, así que va en el módulo propio con movimiento `merma` o `ajuste`, o se pide el tipo `consumo` [I] |
| Kit Snipe-IT (ficha) | Servicio gestionado (AGPL) | **No** para el EPP: no se copia código AGPL al núcleo (orden §1). Como mucho, una integración aparte |
| Sin conexión: `hefesto-mobile-ui` | develop: `packages/hefesto-mobile-ui/src/{outbox/engine.ts,storage/indexeddb.ts,crypto.ts,native/bridge.ts,ui/HefestoMobileForm.tsx}`; `SYNC_PATH='/api/v1/sync/batch'` (engine.ts:52); estados `applied/duplicate/conflict/rejected` | **Sí:** es la base. **Falta:** la cola no soporta binarios (fotos y trazo), y en la web el puente solo trae `getPosition`, sin cámara |
| Sincronización en el servidor | Rama `feature/md-sync`: `packages/hefesto-php/src/Declarativo/Sync/{SyncBatchController,SyncBatchProcessor,SyncLedger,SyncThrottle}.php` y la migración `hefesto_sync_mutations` | **Sí**, pero **no está en develop**: es un bloqueante |
| `presets/terreno` (Cascarón D) | develop: `frontend-terreno/src/{sw.ts,lib/queue.ts,lib/crypto.ts}`; el README exige que el service worker no guarde PII en caché y pide consentimiento para el GPS y las fotos | **El patrón sí** (cola AES-GCM y service worker sin PII). Es un esqueleto con nombres «aegis» y depende de `aegis-control-plane`, así que conviene converger en `hefesto-mobile-ui` [I] |
| `OfflinePolicy` | `packages/hefesto-php/src/Declarativo/OfflinePolicy.php` (`sync`, `conflictStrategy`, `ttlSeconds`) | **Sí:** declarar qué entidades se capturan sin conexión |
| Cumplimiento (bitácora sellada y recibos) | Rama `feature/cumplimiento-spec`, `2026-11-29-modulo-cumplimiento-design.md` (cadena por tenant, anclaje, recibo Ed25519, «no es firma de la Ley 19.799») | **Sí:** sella firmas, fotos y actas. Todavía no tiene código |
| Karin (02) | Brief 02 §A y §D | **Sí:** máquina de investigación con relojes, acceso por asignación al caso (accidentes con datos de salud), cifrado por caso, paquete exportable con guía (Mi DT ↔ DIAT), actas en papel con hash como salida, y la MIPER psicosocial enlazada al protocolo. **Casi no se usa** su calendario de días hábiles, porque el DS 44 cuenta en días corridos |
| U2 equipo | `hefesto-u2-u6-spec/.../2026-11-29-nucleo-equipo-e-invitaciones-design.md` | **Parcial:** sirve para invitar. El **asesor con N organizaciones** y el **firmante sin cuenta** (trabajador con RUT y PIN) son nuevos |
| Central y R1 | Plataforma §5.3 (l. 250) y §6.1 (l. 450); spec de cobro recurrente | **Sí:** cuenta, derechos, complemento y suscripción. Rompe «pago = isla» (pregunta 2) |
| MFA | `~/Dev/personal/hefesto-laravel-mfa` | **Sí:** para el asesor y para quien ve accidentes |
| R7 WhatsApp y R8 IA | — | **No** en el MVP: hay datos de salud y Hefesto no inicia conversaciones de marketing |

**Nuevo de verdad:**
- tramos por dotación y faena que activan módulos;
- la MIPER y su versión por evento;
- el programa con aprobación;
- la cola sin conexión con **adjuntos binarios** y la firma con trazo, RUT y PIN;
- el modo asesor multiempresa;
- las tasas por sexo;
- el repositorio y export con la estructura del Anexo 62;
- el paquete DIAT con su guía y la alerta de accidente grave o fatal;
- los textos legales.
