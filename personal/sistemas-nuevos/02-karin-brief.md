# 02 · Hefesto Karin: protocolo, canal de denuncias e investigación — brief de brainstorming (1-dic-2026)

Entidad: **Hefesto**. Trabajo de solo lectura: no se editó ningún repo.
- Fuentes oficiales consultadas el 1-dic-2026: LeyChile, DT, SUSESO y Diario Oficial.
- Copia local de los textos: `/tmp/claude-1000/-home-cesar-Dev/5ab72ec0-9bff-41c5-bbfd-d6779d111bd1/scratchpad/legal/`.
  Es temporal y puede borrarse.

---

## A. Brief para la parada con César

### Lo que entiendo
Karin es una herramienta para que un empleador privado chileno cumpla la Ley 21.643 sin depender de un correo y un PDF.
Cubre:
- el protocolo de prevención, versionado y con registro de su entrega a cada trabajador;
- la recepción de denuncias, con comprobante;
- la investigación con los plazos del DS 21: hábiles y corridos, con alertas;
- el expediente listo para subir a Mi DT y el reporte al organismo administrador (Anexo 67).

Se vende a pymes y, sobre todo, a contadores y asesores laborales que atienden a varias empresas. El valor está en dos
cosas que casi nadie trae bien: los plazos legales y la evidencia sellada, con datos sensibles tratados con el rigor de la
Ley 21.719. Hefesto provee la herramienta. No investiga ni asesora.

### Hallazgos que cambian el diseño (o invalidan la ficha)
1. **La «denuncia anónima» no existe como denuncia Ley Karin.**
   - El DS 21 art. 11 exige nombre, RUT y correo de la persona afectada.
   - La DT dice que una denuncia anónima no abre investigación (ORD. 497/21 de 2024 y 146/13 de 2026).
   - Un buzón anónimo solo puede ser una *alerta*, en un flujo aparte y rotulado así. Venderlo como «canal Ley Karin
     anónimo» induce a error, y la competencia lo hace.
2. **El DS 21/2024 regula la investigación, no el protocolo.**
   - El protocolo está en el art. 211-A del CT y en la Circular SUSESO 3813 (7-jun-2024). Esa circular trae el Anexo 53
     (modelo de protocolo) y el Anexo 54 (pauta para empresas de menos de 10 trabajadores), y exige una política firmada
     por la máxima autoridad.
   - Hay que corregir la atribución.
3. **Las medidas de resguardo son «inmediatas» (211-B bis), no un plazo de días.**
   - Plazos:
     - **3 días hábiles** para avisar a la DT del inicio de la investigación o para derivarle la denuncia;
     - **30 días hábiles** de investigación, que no se suspenden por feriado ni licencia;
     - **2 días** para depositar el informe;
     - **30 días** para que la DT se pronuncie;
     - **15 días corridos** para aplicar las medidas;
     - **≤ 5 días hábiles** para reportar al organismo administrador (Circular SUSESO 3854, Anexo 67).
   - El DS 21 dice que sus plazos son hábiles salvo que se indique otra cosa.
   - **Lo que no sirve tal cual:** `PlazoLegal` y `Solicitud::diasRestantes()` de laravel-shared cuentan días corridos.
     Hace falta un calendario de hábiles con feriados.
4. **La derivación a la DT es obligatoria** si el denunciado es gerente, administrador o quien representa al empleador
   (art. 4 CT), o si quien denuncia la pide. No depende del tamaño de la empresa.
5. **Las declaraciones de partes y testigos deben constar «en papel y con firma de quienes comparecen en todas sus hojas»**
   (DS 21 art. 15).
   - DocuSeal o SignuDoc **no la reemplaza**.
   - El flujo es: generar el acta, imprimirla, firmarla, escanearla, subirla y sellar su hash.
6. **La DT no tiene API.**
   - El trámite es manual en Mi DT, con ClaveÚnica y un representante laboral electrónico, en tres motivos: Aviso de
     inicio, Derivación y Depósito. Admite adjuntos de hasta 50 MB.
   - Ningún competidor puede enviar a la DT de forma automática. Lo que ofrecemos es un paquete PDF listo para subir,
     más la guía.
7. **Umbral del reglamento interno: 10 o más trabajadores permanentes** (art. 153).
   - Bajo ese umbral (art. 154 bis), el protocolo se entrega por escrito al firmar el contrato.
   - Hay que registrar esa entrega y aplicar la pauta del Anexo 54.
8. **La Ley 21.719 NO entra en vigencia hoy.**
   - La Ley 21.855 (D.O. 23-nov-2026) la aplazó al **15-oct-2027**. Lo verifiqué en LeyChile, idNorma 1230520.
   - Hoy rige la 19.628. Igual diseñamos con el estándar de la 21.719: datos sensibles bajo el art. 16 e) (ámbito
     laboral), con evaluación de impacto obligatoria (art. 15 ter).
9. **Ninguna norma fija un plazo de retención del expediente.** Hay que decidirlo y justificarlo (pregunta 5).
10. **Otras reglas que entran al modelo:**
    - Las medidas de resguardo no pueden rebajar la remuneración, incluida la variable (ORD. 196/17 de 2026).
    - El desistimiento se registra por escrito (ORD. 515/21 de 2025).
    - Se puede recusar al investigador (DS 21 art. 14).
    - Cada semestre hay que informar los canales de denuncia (211-A).
11. **El régimen público y municipal es otro:** Estatuto Municipal, con sumario y la Contraloría. **Queda fuera.** Karin
    es solo para empleadores regidos por el Código del Trabajo. No se mezcla con Graneros.
12. **Mercado:**
    - Hay competencia real con precio público:
      - micanaldedenuncia.cl: CLP 14.990 + IVA al mes;
      - ChVox: desde 0,88 UF al mes;
      - Janus GRC: CLP 140.000 al mes.
    - Las suites de RR.HH. (Buk, Talana, Rex+, Defontana) traen un canal básico sin plazos ni DT.
    - Solo Janus y Netxa modelan plazos y evidencia con hash.
    - Lo gratis (ACHS, ISL, IST) cubre el protocolo modelo, la capacitación y la atención psicológica, pero no el canal ni
      el control de plazos.
    - El precio tiene que rondar entre 0,4 y 0,9 UF al mes **[supuesto]**. Una isla por empleador no cabe en ese precio.

### Preguntas para César (cada una cambia lo que se construye)

**1. ¿Dónde corre y para quién es la cuenta?**
- (a) Un módulo multi-tenant dentro de Central, con RLS y una llave por organización, que se vende como Complemento.
- (b) Una isla por empleador.
- (c) Un módulo dentro de Central, más un «modo asesor»: el contador ve N empresas, cada una aislada.

Lo que intercambian:
- (a) es barato por cliente y calza con el precio del mercado, pero las denuncias de muchos empleadores comparten base.
- (b) da el aislamiento máximo, pero cuesta más que la competencia.
- (c) es (a) más el canal de venta fuerte, pero exige ampliar el modelo de membresía de U2.

**Recomiendo (a) en el MVP y (c) en la fase 2.**
- El riesgo de compartir base se mitiga con cifrado por caso (pregunta 2), RLS y la regla de que el staff de Hefesto no
  tiene acceso.

**2. ¿Qué tan ciego es el servidor frente al contenido?**
- (a) De extremo a extremo: las llaves viven en el navegador de los investigadores y el servidor nunca lee. Es el patrón
  de Calify.
- (b) Cifrado de sobre: llave por caso, envuelta con la llave de la organización (age). El servidor solo descifra dentro
  de la sesión de una persona autorizada en ese caso y con MFA; el staff de Hefesto queda sin acceso y cada lectura se
  registra.

Lo que intercambian:
- (a) vende mejor («ni Hefesto puede leer»). A cambio, el PDF para la DT se arma en el cliente, no hay búsqueda, y si se
  pierde la llave se pierde un expediente que la DT o un tribunal pueden pedir. Además, la recuperación por quórum es un
  proyecto en sí.
- (b) es más simple y recuperable.

**Recomiendo (b) en el MVP**, con (a) como evolución usando `hefesto-crypto` (`vault`, `recovery`).

**3. ¿Ofrecemos un buzón anónimo?**
- (a) No: solo denuncia identificada, con reserva.
- (b) Sí, como «alerta anónima» con código de seguimiento y chat. Va rotulada como alerta que no inicia una investigación
  Ley Karin, e invita a formalizar la denuncia.

Lo que intercambian:
- (a) es lo más limpio legalmente, pero pierde contra un mercado que vende anonimato.
- (b) compite y no engaña, pero suma un flujo y obliga a no guardar IP ni metadatos.

**Recomiendo (b)**, con el texto del rótulo revisado por un abogado laboral.

**4. ¿Qué entra en el plan Gratis?**
- (a) Nada: se vende solo como Complemento de pago.
- (b) Gratis: el protocolo desde el Anexo 53 o 54, el registro de entregas y el recordatorio semestral. De pago: el canal,
  la investigación y los expedientes.
- (c) Gratis hasta N denuncias al año.

Lo que intercambian:
- (b) usa el embudo freemium de Central con lo que las mutualidades ya regalan en PDF, y no regala lo sensible.
- (c) regala justamente lo de mayor riesgo.

**Recomiendo (b).**

**5. ¿Cuánto se retiene el expediente?** Ninguna norma lo fija.
- (a) 2 años desde el término de la relación laboral, por la prescripción del art. 510 CT. Lo cito de memoria, sin
  verificar; además, el sistema no sabe cuándo termina esa relación.
- (b) 5 años desde el cierre del caso, configurable hacia abajo, con supresión automática y su constancia.
- (c) Lo decide cada empleador, sin valor por defecto.

**Recomiendo (b)**, validado por un abogado laboral antes de la spec. Un default proporcional y justificado es lo que
pediría la 21.719.

### Enfoques de construcción
- **A. Módulo Laravel del núcleo en Central (recomendado).**
  - Usa: máquina de estados declarativa, calendario de hábiles, bitácora sellada de `cumplimiento-abierto` y cifrado de
    sobre.
  - Panel del investigador en Filament con `->spa()`. Formulario público de denuncia y alerta en Blade más Alpine, sin
    React: es una página pública, accesible y liviana.
  - Reutiliza la cuenta, los derechos y el cobro de Central.
- **B. Servicio gestionado de un canal libre, más una capa Ley Karin.**
  - Ejemplo: GlobaLeaks. Que sea AGPL y cifre de extremo a extremo lo sé de memoria; no lo verifiqué hoy.
  - Trae anonimato fuerte de serie. Pero los plazos chilenos, la DT, el Anexo 67 y el protocolo quedan fuera de su
    modelo, y no se puede copiar su código al núcleo.
- **C. Isla por empleador generada por el scaffold.** Es técnicamente igual a A, pero su costo no calza con el precio.

### MVP vendible
**Dentro del MVP:**
- Protocolo desde una plantilla de los Anexos 53 y 54, con versiones y registro de entrega o acuse por trabajador.
- Recordatorio semestral de canales.
- Denuncia identificada (web o acta verbal) con comprobante.
- Alerta anónima rotulada.
- Caso con estados y relojes: resguardo inmediato, 3 días hábiles para avisar o derivar a la DT, 30 días hábiles de
  investigación, 2 días para el depósito, 30 días de la DT y 15 días corridos para aplicar medidas.
- Derivación forzada si el denunciado es del art. 4.
- Asignación y recusación del investigador. Bitácora de accesos por caso.
- Actas de declaración para imprimir, firmar y subir con su hash sellado.
- Informe con el contenido del art. 16.
- Paquete PDF para Mi DT y Anexo 67 para el organismo administrador.
- Correo de aviso **sin contenido**: solo «tienes una tarea en el caso X».

**Fuera del MVP:**
- Modo asesor multiempresa.
- Cifrado de extremo a extremo.
- WhatsApp (R7): el canal no es apto para datos sensibles.
- Cualquier IA (R8) sobre el contenido de los casos.
- Encuesta CEAL-SM: la aplica la mutualidad.
- Régimen público o municipal.
- Integración automática con la DT: no existe.

**Riesgos legales y su mitigación:**

| Riesgo | Mitigación |
|---|---|
| Fuga de la identidad del denunciante, que expone a represalias (art. 485 CT) | Cifrado por caso; acceso por asignación, no por rol; MFA obligatoria; staff de Hefesto sin acceso; bitácora de lecturas visible para el empleador |
| Datos sensibles: salud, vida sexual, testigos | Base de licitud art. 16 e) declarada en el registro de tratamiento; evaluación de impacto antes de vender; minimización (los campos del DS 21 art. 11, nada más); sin datos reales en entornos de prueba |
| Hefesto es encargado del tratamiento | Contrato de encargo con cada empleador; subencargados declarados; aviso de brecha al empleador sin dilación |
| Inducir a un cumplimiento incompleto (por ejemplo, vender el anonimato como si fuera denuncia) | Textos legales revisados por un abogado laboral; términos que dicen «herramienta, no asesoría ni investigación» |
| Plazos mal calculados | Tabla de feriados versionada con su norma de origen; tests con vectores de plazo firmados por el abogado |

### Tamaño y dependencias
- **Tamaño: M, entre 4 y 6 semanas [I].** La ficha decía S, pero suben el esfuerzo:
  - el calendario de hábiles,
  - la alerta anónima,
  - el cifrado por caso,
  - el control de acceso por caso,
  - los PDF y
  - el Anexo 67.
- **Bloqueantes:**
  - Central PU-1, o la decisión de construir Karin antes de Central;
  - U2 (equipo e invitaciones);
  - una versión publicada de `cumplimiento-abierto`, que hoy dice «no published version yet»;
  - el calendario de feriados, que es nuevo.
- **Bloqueantes no técnicos:**
  - un abogado laboral que valide los textos, los vectores de plazo y la retención;
  - la evaluación de impacto.

---

## B. Verificación legal (fuente oficial, consultada el 1-dic-2026)

| Norma o punto | Vigente, en resumen | URL | ¿Cambia el diseño? |
|---|---|---|---|
| Ley 21.643 | Publicada el 15-ene-2024, rige desde el 1-ago-2024. Modifica los arts. 2 y 154 N°12, agrega el 154 bis y reemplaza los arts. 211-A a 211-E del CT. También modifica el Estatuto Administrativo y el Municipal. Art. 6: reporte del organismo administrador a la SUSESO | https://www.bcn.cl/leychile/navegar?idNorma=1200096 | Sí: solo régimen del Código del Trabajo |
| Art. 211-A CT: protocolo | Lo dicta el empleador. Contenido mínimo a–e: riesgos psicosociales con perspectiva de género, medidas, capacitación y resguardo de la privacidad. Informar los canales cada semestre | https://www.bcn.cl/leychile/navegar?idNorma=207436 | Sí |
| Circular SUSESO 3813 (7-jun-2024) | Política firmada, Anexo 53 (modelo de protocolo), Anexo 54 (menos de 10 trabajadores), CEAL-SM obligatorio, confidencialidad y protección contra represalias | https://www.suseso.gob.cl/612/articles-732037_archivo_01.pdf | Sí: plantillas |
| Circular SUSESO 3854 (22-ene-2025) | Reporte de cada denuncia al organismo administrador, Anexo 67, en ≤ 5 días hábiles; rige desde el 3-ene-2025 | https://www.suseso.gob.cl/606/articles-746780_archivo_01.pdf | Sí: export nuevo |
| Circulares 3851, 3869 y 3876 | La 3851 trata el registro de casos (resumen). La 3869 y la 3876 no las verifiqué | — | No lo sé |
| DS 21/2024 MINTRAB (D.O. 3-jul-2024) | Directrices de la **investigación**, no del protocolo. Art. 11: contenido de la denuncia. Art. 12: 3 días y derivación del art. 4. Art. 13: resguardo. Art. 14: investigador y recusación. Art. 15: actas en papel firmadas. Art. 16: informe. Art. 17: 30 días hábiles. Art. 18: 2 días y la DT. Art. 19: 15 días corridos | https://www.bcn.cl/leychile/navegar?idNorma=1204689 | Sí |
| Dictámenes DT | 362/19 (2024): alcance de la ley. 497/21 (2024): no hay investigación sin denuncia identificada. 385/9 y 386/10 (2025): plazos hábiles sin suspensión (solo leí el resumen). 515/21 (2025): formación del investigador y desistimiento. 146/13 (2026): individualizar a quien denuncia. 196/17 (2026): la remuneración no se toca | https://www.dt.gob.cl/legislacion/1624/w3-article-126519.html · https://www.dt.gob.cl/legislacion/1624/w3-article-129021.html | Sí |
| Trámite DT | Mi DT con ClaveÚnica: Aviso de inicio, Derivación y Depósito; adjuntos de hasta 50 MB (guía de abril de 2026). Sin API | https://www.dt.gob.cl/portal/1626/articles-126453_recurso_1.pdf · https://tramitesjuridico.dt.gob.cl/ | Sí: solo export |
| Art. 153 CT: reglamento interno | 10 o más trabajadores permanentes. Bajo ese umbral se aplica el art. 154 bis | idNorma 207436 | Sí |
| Ley 21.719 | Datos sensibles (art. 2 g); art. 16 e) para el ámbito laboral; evaluación de impacto (art. 15 ter); brechas (art. 14 sexies); multas de hasta 20.000 UTM. **Vigencia: 15-oct-2027** por la Ley 21.855 | https://www.bcn.cl/leychile/navegar?idNorma=1209272 · https://www.bcn.cl/leychile/navegar?idNorma=1230520 | Calendario sí; requisitos no |
| Retención | Ninguna norma la fija | — | Sí: es la pregunta 5 |

---

## C. Mercado (sitios visitados el 1-dic-2026; los datos son los que publican los propios proveedores)

| Competidor | Plazos y DT | Precio público |
|---|---|---|
| Buk (https://www.buk.cl/productos/administracion/canal-de-denuncias) | Canal y seguimiento; no menciona plazos ni DT | No |
| Talana (https://web.talana.com/canal-denuncias-interno) | Canal anónimo e investigación; plazos sin verificar | No |
| Rex+ (https://rexmas.com/ley-karin-canal-de-denuncias/) | Canal y estados | No |
| Defontana (dentro del ERP) | Canal básico | No |
| micanaldedenuncia.cl | Canal con revisión de abogados | CLP 14.990 + IVA al mes (12 meses) |
| ChVox (https://chvox.cl/) | Estados, SLA y auditoría | 0,88 / 1,76 / 3,51 UF al mes |
| Janus GRC (https://www.janusgrc.cl/) | Plazos hábiles, expediente con SHA-256 y QR; no presenta ante la DT | CLP 140.000 al mes; Enterprise desde 22 UF |
| Netxa (https://netxa.cl/canal-ley-karin.html) | Plazos de 30 y 15 días, 14 plantillas, huella criptográfica | Tarifa plana, sin monto publicado |
| LIET, GlobalSuite, FaceUp | Canales genéricos o corporativos | No |
| ACHS, ISL e IST | Protocolo modelo, guías y capacitación gratis; sin canal. El ISL exige su propio formulario de registro de denuncias | Gratis |

- **Sin confirmar**, no contarlos como competidores: GeoVictoria, Lirmi, Ethics Global, Resguarda, EthicsPoint en Chile y
  KarinApp (el dominio no resuelve).
- **API necesarias:**
  - DT: no hay.
  - SUSESO y mutualidades: el Anexo 67 se entrega según lo que pida cada organismo; no encontré API.
  - Feriados: no verifiqué una fuente oficial con API. La tabla se carga a mano desde las leyes de feriados.

---

## D. Mapa de reutilización

| Pieza | Dónde | ¿Sirve? |
|---|---|---|
| Bitácora encadenada (PHP, Apache-2.0) | `~/Dev/personal/cumplimiento-abierto/src/Bitacora/Eslabon.php:14` (sha256 del anterior y el canónico) y `BitacoraEnBase.php:23` (`asentar` por `Inquilino`) | **Sí:** es la base de la evidencia sellada del caso. Bloqueo: no tiene versión publicada |
| hefesto-probanza (Node, sin dependencias) | `~/Dev/personal/mvp/hefesto-probanza/nucleo/ancla.mjs:28` (anclaje externo con guarda de cabeza) y `recibo.mjs` (Ed25519 sobre el hash, nunca sobre el texto) | **El diseño sí, el código no:** es Node y la orden lo porta al módulo Cumplimiento. El anclaje externo y el «recibo sin texto» son lo que necesita el paquete para la DT. Su verificador de consentimientos (ARCOP con anonimizador) no aplica a Karin. Ojo: el recibo no es firma electrónica (Ley 19.799) |
| Panel ARCOP | `~/Dev/personal/hefesto-laravel-arcop-panel/src/Vista/Semaforo.php`, `Bitacora/LineaDeTiempo.php`, bandeja vencidas/por vencer en `Http/Controllers/SolicitudesController.php:43-49` y comprobante de recepción en `RecepcionController.php:195` | **El patrón sí:** semáforo de plazo, línea de tiempo y bandeja de urgentes. **El paquete no:** es Blade sin Filament y modela la solicitud ARCOP |
| laravel-shared · Privacidad | `PlazoLegal.php:24` y `Modelos/Solicitud.php:78` (días corridos); `Solicitudes.php:101` (`addDays`) | **No tal cual:** Karin necesita días hábiles y feriados (es nuevo). Sí sirven `BitacoraInmutable`, `Brechas` (vencimiento de la notificación), `AplicarRetencion`, `ExcepcionDatoSensible` y la auditoría de accesos |
| laravel-shared · `CifradoCast.php` | Cifrado con la APP_KEY | **Insuficiente:** una sola llave por aplicación. Karin necesita una llave por caso envuelta por organización |
| laravel-shared · `Ciclo/SeparacionDeFunciones.php` | Avisa, no prohíbe | **Hay que endurecerlo:** en Karin, el investigador recusado o involucrado **no ve** el caso |
| Crates de core-rs | `~/ai-worktrees/hefesto-barrido-calidad/core-rs/crates/`: `hefesto-statemachine` (máquina JSON v1 pura), `hefesto-crypto` (`aead`, `vault`, `blind_index`, `recovery`, `merkle`) y `hefesto-chile` (`rut`) | **Sí:** ciclo del caso, cifrado de sobre, búsqueda por RUT sin texto plano y, más adelante, cifrado de extremo a extremo. No están en el checkout local del scaffold (rama `feature/headless-api-openapi-contract`) |
| hefesto-laravel-mfa | `~/Dev/personal/hefesto-laravel-mfa` | **Sí:** MFA obligatoria para receptores e investigadores |
| U2 equipo | `hefesto-u2-u6-spec/.../2026-11-29-nucleo-equipo-e-invitaciones-design.md:241-243` (owner, manager y seller por nivel) | **Parcial:** sirven las invitaciones y los invariantes. El acceso **por asignación al caso** (receptor e investigador) es nuevo y no cabe en la escalera de niveles |
| Central | `hefesto-plataforma-unificada/.../2026-11-30-plataforma-unificada-design.md` §5.3 (aislamiento, l. 250), §5.5 (derechos, l. 331) y §6.1 (Complementos de 0,3 a 1 UF, l. 450) | **Sí:** cuenta, derechos, catálogo y plan Gratis. Karin rompe la regla «pago = isla» de §5.3; es la pregunta 1 |
| R1 cobro | Spec `2026-11-29-cobro-recurrente-design.md` | **Sí:** la suscripción |
| R7 WhatsApp, R8 IA | — | **No**, por diseño: datos sensibles |
| DocuSeal / SignuDoc | Kits | **Solo** para la aceptación del protocolo y la política. **No** para las declaraciones (DS 21 art. 15 exige papel firmado) |

**Nuevo de verdad:**
- calendario de días hábiles con feriados;
- modelo del caso Ley Karin con sus relojes y la derivación del art. 4;
- alerta anónima sin metadatos;
- acceso por asignación al caso y recusación;
- cifrado por caso;
- plantillas de los Anexos 53 y 54 y registro de entregas;
- paquete PDF para Mi DT y export del Anexo 67;
- textos legales.
