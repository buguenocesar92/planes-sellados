tokens used
63.673
## SPEC 2026-12-01-muni-producto-paso0-aislamiento-design.md

### 1. Huecos de seguridad

1. **Alta.** El aislamiento entre islas todavía no está probado: la sonda de red, archivos, base y Redis queda pendiente y bloquea el cierre del paso 0. La aceptación no define condiciones de fallo, evidencia ni respuesta ante contaminación entre islas. (§0, líneas 42–43; §6, P0-9, línea 154; §7, líneas 160–163).

2. **Alta.** El acceso de soporte exige autorización, MFA y bitácora, pero no define expiración efectiva, revocación, alcance por recurso, terminación de sesiones ni control de accesos de emergencia. (§5.2, líneas 126–127; §6, P0-11, línea 156).

3. **Media.** El emblema se describe como mapa de bits “validado”, sin límites concretos de tamaño, dimensiones, reprocesamiento, almacenamiento privado, descarga segura ni protección contra archivos maliciosos. (§5.1, líneas 101–104).

4. **Media.** La no enumeración de identificadores solo exige responder “no encontrado”; no cubre igualdad de códigos HTTP, tiempos, tamaños de respuesta, cachés, logs ni límites de frecuencia. (§5.2, líneas 124–125; §6, P0-5, línea 150).

5. **Media.** No se especifica una superficie SSRF ni criterios para validar dominios configurables, resolver DNS o impedir redirecciones hacia redes privadas. (§5.1, líneas 101–104; §5.2, líneas 124–125).

### 2. Ley 21.719

1. **Alta.** No existe inventario de datos, base de licitud, minimización, conservación ni derechos para el perfil institucional, contactos, soporte, bitácoras, respaldos y datos operacionales. La spec solo declara obligaciones generales y delega el cumplimiento a otro módulo. (§3, líneas 66–70; §7, líneas 160–163).

2. **Alta.** Los plazos de exportación y supresión siguen abiertos: 30/60 días son solo una opción. La enmienda menciona rotación de respaldos, pero no fija un plazo máximo verificable. (§5.3, líneas 131–134; §11b, línea 208).

3. **Alta.** La ubicación del país de alojamiento está declarada, pero la transferencia internacional, su justificación y sus medidas contractuales quedan para una revisión futura. (§cabecera, líneas 15–17; §8, líneas 171–173).

4. **Media.** No hay criterios de aceptación para acceso, rectificación, supresión, oposición u otros derechos del titular; solo se menciona el módulo transversal de cumplimiento. (§7, líneas 160–163).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige `tenant_id`, scope y tenant fijo, pero la formulación principal de §5.2 no incorpora explícitamente `TenantFijo`; esa aclaración aparece solo en la enmienda posterior. Puede implementarse una ruta sin tenant si se toma únicamente el diseño principal. (§5.2, líneas 120–127; §11b, línea 206).

2. **Media.** El paso 0 afirma que no existe multi-tenencia en `develop`, mientras que las specs de credenciales, atención e inventario dependen de ese aislamiento ya resuelto. La dependencia queda reconocida, pero no hay contrato común verificable para tablas, archivos, colas, cachés, logs y PWA. (§0, líneas 30–35; §5.2, líneas 120–127; specs dependientes, cabeceras).

### 4. Requisitos no probables

1. **Alta.** P0-2 exige probar “cada recurso de cada producto”, pero no existe inventario cerrado de rutas, consultas, exportaciones, métricas, bitácoras, archivos, colas y operaciones de soporte. (§6, P0-2, línea 147; §11b, línea 209).

2. **Media.** P0-6 no define carga tipo, duración, percentiles, límites aceptables ni entorno para declarar conocido el costo de una isla. (§6, P0-6, línea 151).

3. **Media.** P0-7 y P0-8 no identifican el comando, parámetros, entorno, número de islas, comportamiento de rollback ni criterio de “sin trabajo manual”. (§6, P0-7–P0-8, líneas 152–153).

4. **Media.** P0-10 no define qué significa “exportación completa”, qué almacenes deben comprobarse ni cómo se verifica la eliminación de respaldos y copias cifradas. (§6, P0-10, línea 155; §11b, línea 208).

5. **Baja.** P0-11 no define los campos mínimos de la bitácora, su interfaz visible para el municipio ni el plazo de disponibilidad. (§6, P0-11, línea 156).

SPEC 2026-12-01-muni-producto-paso0-aislamiento-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-credenciales-qr-design.md

### 1. Huecos de seguridad

1. **Alta.** La verificación offline descarga llaves públicas y listas de revocación, pero no define la raíz de confianza, autenticación de ese conjunto, protección contra sustitución, versionado ni comportamiento ante datos obsoletos. Un sitio falso podría publicar otra llave. (§5.3, R-C9, líneas 100–101; §10b, R-C9b, línea 202).

2. **Alta.** No se define protección contra clonación o reutilización de un QR válido: el contenido firmado no incluye explícitamente el identificador público ni un mecanismo de detección de duplicados, replay o copia física. (§5.3, R-C8–R-C9, líneas 100–101).

3. **Alta.** Las fotos y fondos solo se restringen a mapa de bits y dimensiones “acotadas”; faltan valores, límites de memoria, protección contra bombas de descompresión, cuotas, eliminación de metadatos y controles de descarga. (§5.3, R-C18, línea 110).

4. **Media.** “Topes de frecuencia” no define límites, claves, respuestas ante bloqueo ni protección específica para ataques distribuidos contra verificación, solicitudes y reportes de pérdida. (§5.3, R-C15, línea 107; §5.7, líneas 154–158).

5. **Media.** La prevención de SSRF solo dice que el cliente no decide la URL; no especifica allowlist técnica, bloqueo de IP privadas, validación de DNS, redirecciones ni egress. (§5.7, líneas 154–158).

6. **Media.** La verificación pública puede revelar nombre y rostro a cualquier persona que posea el identificador; no hay control adicional, expiración del enlace público ni protección contra cachés, indexación o referers. (§5.3, R-C8, R-C10–R-C11, líneas 100–104).

### 2. Ley 21.719

1. **Alta.** Las bases de licitud por tipo siguen pendientes de validación jurídica y no se define cómo se documenta, revisa o modifica la necesidad de cada campo público. (§5.6, líneas 147–150).

2. **Alta.** La conservación no cubre de forma completa credenciales vencidas, reemplazadas o revocadas, bitácoras, llaves antiguas, plantillas, avisos, solicitudes aprobadas y copias impresas. Solo hay un plazo concreto para fotos de solicitudes no aprobadas. (§5.3, R-C19–R-C21, líneas 111–113; §5.6, líneas 140–145).

3. **Alta.** Los derechos del titular se reducen a un canal del municipio y una fuente ARCOP; no se especifican solicitudes de acceso, rectificación, supresión, oposición, portabilidad, verificación de identidad, plazos ni excepciones. (§5.6, líneas 147–150).

4. **Media.** La supresión del titular conserva el historial de credenciales en estado revocado, pero no se define qué datos se anonimizan, qué identificadores permanecen ni cómo se compatibiliza esa conservación con minimización y supresión. (§5.3, R-C13, línea 105; §5.6, líneas 140–145).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige que los identificadores solo resuelvan bajo el dominio municipal; la verificación offline de un QR puede operar fuera de ese dominio, pero no se distingue formalmente autenticidad offline, contexto municipal y estado de tenant. (§5.2 del paso 0, líneas 120–127; §5.3, R-C8–R-C9, líneas 100–101).

2. **Media.** R-C4 indica que el público verá “reemplazada por una más reciente”, mientras R-C11 establece que una credencial no vigente solo muestra estado, institución, tipo y qué hacer. No se define si “reemplazada” es un estado admisible o información adicional. (§5.3, R-C4, R-C11, líneas 96, 103).

3. **Media.** El enlace personal se describe originalmente como suficiente para reportar pérdida, pero la enmienda exige código adicional para suspenderla; la regla principal no fue armonizada con la enmienda. (§5.3, R-C16, línea 108; §10b, R-C16b, línea 203).

### 4. Requisitos no probables

1. **Alta.** O1 no fija dispositivo, red, percentil, tamaño de respuesta ni condiciones para verificar “menos de 2 s”. (§2, O1, línea 35).

2. **Alta.** R-C9 no permite probar una verificación offline reproducible: faltan formato canónico firmado, versión, algoritmo normativo, validación temporal, confianza de llaves y sincronización fallida. (§5.3, R-C9, línea 101; §10b, R-C9b, línea 202).

3. **Media.** R-C10 y R-C11 dependen de campos configurables, pero no hay una matriz cerrada de campos permitidos, casos de credencial vencida, reemplazada, suspendida y revocada. (§5.3, R-C10–R-C12, líneas 102–105; §10b, línea 204).

4. **Media.** R-C14 exige un resumen no reversible del origen, pero no define método de irreversibilidad, exactitud del borrado en logs y respaldos ni prueba de que no pueda recomponerse. (§5.3, R-C14, línea 106; §10b, línea 205).

5. **Baja.** R-C18 y R-C19 no fijan tamaños, dimensiones, formatos operativos, plazos de ejecución de la tarea ni condiciones de alerta verificable. (§5.3, R-C18–R-C19, líneas 110–111).

SPEC 2026-12-01-muni-producto-credenciales-qr-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-atencion-vecino-design.md

### 1. Huecos de seguridad

1. **Alta.** El enlace del caso es una credencial bearer; no se define expiración, rotación, revocación, invalidación por cierre ni recuperación ante filtración del enlace principal. La enmienda solo regula enlaces recuperados. (§5.3, R-A11–R-A12, líneas 111–112; §10b, R-A12b, línea 238).

2. **Alta.** La reserva de identidad no tiene una matriz completa de salidas: pantallas, documentos, exportaciones, correos, SMS, logs, búsquedas similares y respaldos. La propia spec reconoce el riesgo, pero no lo convierte en criterio de aceptación. (§5.3, R-A16, línea 116; §7, línea 205).

3. **Alta.** Los adjuntos tienen tipos, tamaños y antivirus, pero no almacenamiento privado, descarga autorizada, desarme de contenido, protección contra archivos comprimidos maliciosos, límites de recursos ni control de documentos activos. (§5.3, R-A23, línea 123; §5.8, líneas 184–188).

4. **Alta.** El contacto para avisos puede quedar asociado al ingreso sin verificación de posesión; registrar consentimiento no impide secuestro o envío de información a un tercero. (§5.3, R-A18–R-A19, líneas 118–119).

5. **Media.** El proveedor de geocodificación se selecciona desde una lista cerrada, pero no se especifican bloqueo de red privada, validación de DNS, redirecciones, timeouts ni egress para evitar SSRF. (§5.7, líneas 176–178; §5.8, líneas 184–186).

6. **Media.** El folio es correlativo por año y participa en recuperación; no se define igualdad de respuestas frente a diferencias de tiempo, estado, tamaño, caché o errores. (§5.3, R-A11–R-A12 y R-A27, líneas 111–112, 127; §10b, líneas 238–240).

### 2. Ley 21.719

1. **Alta.** La base de licitud se formula genéricamente como función legal, aunque las descripciones libres y adjuntos pueden contener datos sensibles y datos de terceros. No se define base, minimización ni tratamiento para esas categorías. (§5.7, líneas 165–180).

2. **Alta.** La retención depende de plazos configurables por tipo y no fija valores, reglas de respaldo, conservación legal, bloqueo, excepciones ni responsables de aprobación. (§5.3, R-A30, línea 130; §10b, R-A30b, línea 241).

3. **Alta.** Los derechos del titular se delegan al módulo transversal sin criterios verificables para identidad, acceso, rectificación, supresión, oposición, respuesta y trazabilidad. (§5.7, líneas 174–180; §9, pregunta 8, líneas 228–229).

4. **Media.** La ubicación puede ser domicilio y se conserva junto con descripciones y adjuntos; no hay reglas de minimización, generalización o supresión de precisión cuando la ubicación exacta no sea necesaria. (§5.7, líneas 167–178).

5. **Media.** Geocodificación, correo, SMS y antivirus pueden involucrar encargados externos, pero no se exige inventario completo de encargados, contratos, países, subencargados ni transferencia internacional para todos ellos. (§5.7, líneas 176–180).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige aislamiento de tablas, archivos, cachés, colas, sesiones, búsquedas, respaldos y bitácoras; esta spec exige aislar casos, asignaciones, hilos, adjuntos, exportaciones y mapas, pero no declara cómo se aplica ese tenant fijo a cada uno. (§5.2 del paso 0, líneas 120–127; §5.3, R-A6, R-A16, R-A22 y R-A29, líneas 106, 116, 122, 129).

2. **Alta.** R-A10 declara el caso cerrado inmutable, mientras R-A30/R-A30b exige suprimir datos personales, adjuntos, PDFs, coordenadas y enlaces. No se define qué significa “inmutable” después de la supresión. (§5.3, R-A10, línea 110; R-A30, línea 130; §10b, línea 241).

3. **Media.** R-A6 limita a cada unidad a sus asignaciones e hilo, pero R-A7 y R-A20 atribuyen a la mesa de entrada acceso y control transversal de mensajes; no existe una excepción explícita en la matriz de permisos. (§5.3, R-A6–R-A7 y R-A20, líneas 106–107, 120; §5.4, líneas 133–139).

### 4. Requisitos no probables

1. **Alta.** R-A1 y R-A2 no fijan zona horaria, reglas de inicio y término, feriados modificados, cambios retroactivos de materia ni cálculo en fronteras de días hábiles. (§5.1, líneas 84–85; §5.3, R-A1–R-A2, líneas 101–102).

2. **Alta.** R-A14 no define qué constituye un ingreso duplicado ni cómo se evita fusionar casos legítimamente similares. (§5.3, R-A14–R-A15, líneas 114–115).

3. **Media.** R-A15 no define el algoritmo, umbral ni datos usados para detectar casos similares, con riesgo de falsos positivos y revelación de información. (§5.3, R-A15, línea 115).

4. **Media.** R-A21/R-A21b no especifican formato de firma, canonización, validación de llave, rotación, revocación ni pruebas de documentos falsificados. (§5.3, R-A21, línea 121; §10b, línea 239).

5. **Media.** R-A23 no fija tipos, tamaños, antivirus, timeout, cuarentena ni resultado esperado ante archivos no analizables. (§5.3, R-A23, línea 123).

6. **Media.** R-A29 y R-A30 no definen campos de auditoría, cobertura de exportaciones, eliminación de índices, copias de avisos ni prueba de que no quede PII en claro. (§5.3, R-A29–R-A30, líneas 129–130; §10b, línea 241).

7. **Baja.** O1, LCP e INP no fijan dispositivo, red, percentiles, tamaño de datos ni número de concurrentes para reproducir las mediciones. (§2, O1, línea 39; §5.9, líneas 192–194).

SPEC 2026-12-01-muni-producto-atencion-vecino-design.md: OBJECIONES

---

## SPEC 2026-12-01-muni-producto-inventario-bienes-design.md

### 1. Huecos de seguridad

1. **Alta.** El IDOR entre municipios, unidades, recintos y personas se menciona como prueba, pero no se define una matriz de recursos para panel, PWA offline, sincronización, exportaciones, documentos, fotos, bitácoras e indicadores. (§5.4, líneas 146–153; §5.8, líneas 184–189).

2. **Alta.** La PWA conserva datos offline y solo indica cifrado y borrado al cerrar sesión; no define expiración de credenciales, claves locales, revocación offline, bloqueo por pérdida del dispositivo, borrado ante cierre forzado ni protección contra replay durante sincronización. (§5.3, R-B15–R-B16, líneas 130–131; §5.8, líneas 186–189; §10b, línea 239).

3. **Alta.** Las imágenes se rechazan si no son imágenes, pero no se definen tamaño, dimensiones, reprocesamiento, protección contra bombas de descompresión, cuotas, control de descargas ni tratamiento de documentos adjuntos. (§5.3, R-B24, línea 139; §10b, línea 241).

4. **Media.** R-B22 protege exportaciones contra fórmulas, pero R-B21 no define controles para fórmulas, macros, enlaces externos o contenido activo en planillas importadas. (§5.3, R-B21–R-B22, líneas 136–137).

5. **Media.** Los enlaces de actas tienen vencimiento y destinatario, pero no se especifican uso único, revocación, rate limiting, control de reenvío ni invalidación al cambiar permisos. (§5.3, R-B27, línea 142; §10b, línea 240).

6. **Media.** No se describe una superficie SSRF; tampoco se define una prohibición verificable para que importadores, documentos o futuras integraciones no acepten URLs remotas. (§5.3, R-B21 y R-B24, líneas 136, 139).

### 2. Ley 21.719

1. **Alta.** R-B12 exige que nada se borre y que el historial permanezca consultable completo, mientras §5.7 prevé seudonimización al vencer plazos. No se define cómo se cumple supresión, minimización o limitación de acceso del titular. (§5.3, R-B12–R-B13, líneas 127–128; §5.7, líneas 174–182).

2. **Alta.** La base de licitud queda propuesta y pendiente de validación; los derechos del titular se delegan completamente a otra pieza, sin flujo ni criterio de aceptación dentro del producto. (§5.7, líneas 180–182).

3. **Alta.** “Mientras dure el cargo y el plazo del expediente” y “retención por tipo” no son plazos determinados ni incluyen respaldos, fotos, documentos, bitácoras, firmas, datos de proveedores y copias offline. (§5.7, líneas 174–178).

4. **Media.** Las fotos pueden captar personas o papeles, y los datos de responsables, firmas y RUT de proveedores se conservan; no hay reglas de minimización, redacción, clasificación de terceros ni necesidad por campo. (§5.3, R-B24 y R-B26, líneas 139, 141; §5.7, líneas 174–178).

### 3. Contradicciones con las otras specs o el paso 0

1. **Alta.** El paso 0 exige separación de archivos, caché, colas, sesiones y bitácoras por isla; la PWA offline añade almacenamiento local y cola de sincronización, pero no define tenant, cifrado, alcance ni separación de ese almacenamiento. (§5.2 del paso 0, líneas 120–127; §5.5, líneas 160–163; §5.8, líneas 186–189).

2. **Alta.** “Nada se borra” es incompatible, salvo excepción explícita, con supresión o anonimización de datos personales al vencer la finalidad o por ejercicio de derechos. (§5.3, R-B12, línea 127; §5.7, líneas 180–182).

3. **Media.** R-B5 exige responsable o custodio para todo bien en servicio, pero R-B7 deja bienes pendientes de devolución al terminar funciones; no se define su estado operacional durante ese intervalo. (§5.3, R-B5–R-B7, líneas 120–122).

4. **Media.** R-B15 permite altas offline, mientras la enmienda posterior restringe los campos de autoridad a operación online y convierte las altas en provisionales; la regla principal no está consolidada. (§5.3, R-B15, línea 130; §10b, R-B16b, línea 239).

5. **Media.** R-B9 acepta firma simple en pantalla o documento cargado, pero R-B11b agrega identidad MFA, cargo vigente, huella y verificación por código; no se define si ambos mecanismos tienen el mismo valor ni cómo se valida el documento subido. (§5.3, R-B9, línea 124; §10b, línea 242).

### 4. Requisitos no probables

1. **Alta.** R-B15 no define protocolo de idempotencia, identificador de operación, reintentos, autenticación de la cola ni resultado esperado ante sincronización parcial. (§5.3, R-B15–R-B16, líneas 130–131; §10b, línea 239).

2. **Media.** R-B1 y R-B2 no definen gramática del código, normalización, colaciones, unicidad entre clases ni casos de concurrencia y restauración. (§5.3, R-B1–R-B2, líneas 116–117).

3. **Media.** R-B21 no define clave de importación, criterio de repetición, tamaño máximo, número de filas, formatos aceptados ni comportamiento ante una transacción parcialmente fallida. (§5.3, R-B21, línea 136).

4. **Media.** R-B22 no identifica qué prefijos, codificaciones, hojas y celdas deben neutralizarse ni cómo se prueba que una exportación no ejecutará contenido en los clientes. (§5.3, R-B22, línea 137).

5. **Media.** R-B24 usa “varias fotos”, “reducidas”, “privadas” y “por evento” sin valores de cantidad, calidad, tamaño, retención, permisos ni prueba de aislamiento. (§5.3, R-B24, línea 139; §10b, línea 241).

6. **Media.** R-B26 no define la matriz concreta que determina quién “necesita” ver el nombre del responsable; R-B25 tampoco especifica respuestas para cada consulta, filtro, exportación y documento. (§5.3, R-B25–R-B26, líneas 140–141; §5.4, líneas 148–153).

7. **Baja.** El requisito de INP no fija modelo de teléfono, navegador, red, cantidad de operaciones concurrentes ni percentil de medición. (§5.9, líneas 191–196).

SPEC 2026-12-01-muni-producto-inventario-bienes-design.md: OBJECIONES
