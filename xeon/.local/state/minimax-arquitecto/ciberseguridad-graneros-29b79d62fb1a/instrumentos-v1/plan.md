# Plan: instrumentos de ciberseguridad v1 (revisión Opus, insumos aprobados, recorte y CI)

## Datos de cliente: no

Repo: `Graneros-Municipalidad/ciberseguridad-graneros`, rama `feature/instrumentos-ciberseguridad` (base `develop`).
Son documentos Markdown, no código de aplicación. Borradores en d151385; revisión Opus en
`instrumentos/REVISION-OPUS.md` (commit 1336541; sus números de línea se refieren a d151385, que nadie editó después).

Antes de tocar nada, leer completos `instrumentos/REGLAS.md` y `instrumentos/REVISION-OPUS.md`. `REGLAS.md` manda
sobre este plan **salvo su línea 12 («No generar el PDF»)**: en este plan el constructor sí regenera los PDF.

**El constructor no abre ningún archivo de `~/Dev/reports/`** ni otro repo. Las categorías del Diagnóstico son la
única fuente de los insumos. Nada de IP, nombres de producto, de cuenta, de proveedor, de servidor ni de herramienta.

## Diagnóstico

Medido el 6-dic con el test de aceptación: 70 fallas.

1. **Revisión Opus** (`instrumentos/REVISION-OPUS.md`): 6× CAMBIOS, 3 bloqueantes (Política l.68 y l.224, PCO l.45)
   y siete hallazgos transversales T1–T7 (nombres canónicos, RTO/RPO PCO↔DRP, escalas, quién gestiona la crisis,
   plazo de revisión posterior, directorio de contactos, integración del Comité), más tablas por documento.
2. **Extensión.** PDF de 16, 18, 22, 22, 20 y 20 páginas; 4.747, 5.440, 5.996, 7.205, 6.341 y 6.582 palabras.
   Objetivo: ≤ 4.800 palabras y ≤ 16 páginas de PDF (portada e índice incluidos).
3. **RTO/RPO** (`3-plan-continuidad/documento.md:57,122-143` contra `4-plan-recuperacion-desastres/documento.md:70,95,103-121`):
   cada documento dice que fija los plazos el otro; valores distintos; el DRP cuenta desde la declaración y define
   desde la interrupción; seguridad pública y telefonía sin categoría en el DRP.
   **Decisión del arquitecto (sigue a Opus T2):** el PCO es la fuente, porque el BIA lo hacen las Direcciones que
   conocen el impacto. Regla: cada categoría del DRP adopta el **RPO más exigente** de sus filas del PCO y un **RTO
   técnico igual al menor RTO de servicio** de sus filas. Frase literal que reemplaza PCO:57 y DRP:70:
   «El PCO fija la criticidad y los RTO/RPO de servicio. El DRP agrupa los servicios en categorías y, para cada una,
   adopta el RPO más exigente y un RTO técnico no mayor que el menor RTO de servicio de sus filas.»

   Mapeo fijo de las filas de la tabla 4.2 del PCO (número de fila → categoría DRP), que el test comprueba:
   1→2, 2→2, 3→3, 4→3, 5→3, 6→3, 7→6, 8→«No aplica (sin sistema)», 9→4, 10→4, 11→4, 12→5, 13→2, 14→6, 15→7,
   16→6, 17→6, 18→1, 19→1, 20→9. Las filas conservan su número aunque se acorten los textos.

   Tabla 4.2 final del DRP (las celdas RTO y RPO son exactas y son las **dos últimas columnas**; la columna
   «Categoría» empieza con el número y un punto, como hoy):

   | Categoría | Descripción | Criticidad | RTO | RPO |
   |---|---|---|---|---|
   | 1. Servicios de base | Red interna, identidad y autenticación, servicios de nombres, acceso remoto seguro | Crítica | 2 horas | 1 hora |
   | 2. Seguridad pública y telefonía | Despacho, cámaras y alarmas comunitarias, coordinación de emergencias, telefonía institucional | Crítica | 1 hora | 15 minutos |
   | 3. Sistemas críticos de gestión | Finanzas y tesorería, remuneraciones, cobro de derechos y patentes | Crítica | 4 horas | 1 hora |
   | 4. Servicios ciudadanos críticos | Portal de trámites y pagos en línea, solicitudes y reclamos, servicios sociales | Alta | 4 horas | 4 horas |
   | 5. Correo y colaboración | Correo institucional en la nube, calendarios, mensajería interna | Alta | 4 horas | 1 hora |
   | 6. Sistemas de gestión de apoyo | Obras, gestión documental, contabilidad y adquisiciones, personal | Media | 48 horas | 24 horas |
   | 7. Sitio web informativo y transparencia | Contenido público informativo y de transparencia activa | Media | 72 horas | 24 horas |
   | 8. Almacenamiento de archivos | Documentos de trabajo de las Direcciones | Media | 48 horas | 24 horas |
   | 9. Respaldos y repositorios | Copias de respaldo y repositorios de información | Crítica | 8 horas | Según el sistema respaldado |
   | 10. Equipos de usuario | Computadores y periféricos | Baja a media | 5 días hábiles | No aplica: los datos deben estar en almacenamiento central |
   | 11. Sistemas de baja prioridad | Entornos de prueba, archivos históricos de consulta | Baja | 10 días hábiles | 7 días |

   La renumeración (la seguridad pública entra como 2 y los respaldos como 9) se propaga a toda mención
   «categoría N» del DRP y del Inventario, con estos textos literales:
   - Nota de DRP:118: «Un sistema depende de los de menor número, salvo la categoría 9, que se recupera junto con la
     1 porque las demás se restauran desde ella.»
   - Fila de DRP 5.3 (hoy l.149): «Bases de datos de categorías 1 a 5: con la frecuencia que exija el RPO de su
     categoría (registro continuo de transacciones donde el RPO sea de 1 hora o menos), más copia completa diaria».
   - DRP 7.4, paso 4 (hoy «categorías 1 a 3», l.279): «Servicios de categorías 1 a 5».
   - DRP §8, tabla de oleadas: 0 = llaves, credenciales de emergencia y Equipo de Gestión de Crisis reunido;
     1 = categorías 1 y 9; 2 = categoría 2; 3 = categoría 3; 4 = categoría 4; 5 = categoría 5;
     6 = categorías 6 y 8; 7 = categoría 7; 8 = categorías 10 y 11.
   - DRP §8 (hoy l.326): «La oleada 5 puede adelantarse si el correo es el único canal de coordinación fiable; en
     ese caso se documenta la decisión.»
   - DRP:192: «Una prueba fallida se registra como riesgo en la Metodología de Gestión de Riesgos de
     Ciberseguridad y se corrige antes de la siguiente prueba.»
   - PCO fila 20, modo alternativo: «Copia de respaldo fuera del servidor (ver DRP 5.5)».
   - DRP Decisiones pendientes: «un RTO de 8 horas para los respaldos (categoría 9) es incompatible con los RTO
     menores de las categorías que se restauran desde ellos; el Comité decide si lo baja».
4. **Regla de Riesgos 7.2** (`5-gestion-riesgos/documento.md:243`, «se sube un nivel»): la decidió el constructor;
   es decisión del Comité.
5. **Insumos aprobados que faltan** (solo por categoría):
   - **Red:** red plana sin segmentación. Propuesta: segmentar por función (servidores críticos, puestos
     administrativos, atención de público, invitados, dispositivos embebidos y cámaras, gestión de la red), con
     denegación por defecto entre segmentos, registro de lo denegado hacia servidores críticos y gestión, y un corte
     por etapas hacia la base de datos del sistema de gestión financiera heredado (primero observación de orígenes,
     luego corte en una ventana fuera de cierres y pagos, con reversa). La fecha la decide la autoridad.
   - **Cuenta compartida:** el sistema de gestión financiera heredado se conecta a su base de datos con una cuenta
     de máximo privilegio compartida por todos los puestos; segmentar no lo mitiga. Mitigación: cuentas por función
     con privilegio mínimo, dependiente del contrato con el proveedor.
   - **Hallazgo:** había credenciales guardadas en texto plano en una planilla compartida; se restringió el acceso
     y se están trasladando a un gestor de secretos y rotando.
   - **Respaldos (decisión de la autoridad técnica, 6-dic):**
     - Cada sistema propio con base de datos tiene respaldo diario cifrado en el servidor.
     - Existe una **copia de respaldo fuera del servidor**: un equipo portátil municipal ubicado de forma permanente en un edificio municipal distinto del sitio del servidor la trae a diario de madrugada, con acceso de solo lectura, e incluye los volcados
       cifrados de todos los sistemas propios con base de datos y las copias de los archivos subidos.
       Almacenamiento cifrado. Retención local: unos 100 días de bases de datos y 16 copias de archivos.
     - No hay copia en la nube (descartada). Para 2027 está planificado un almacenamiento en red propio.
     - Frase literal (va en PCO y DRP): «La copia de respaldo fuera del servidor se guarda en un edificio municipal
       **distinto del sitio del servidor**; un siniestro en ese edificio (incendio, robo o inundación) destruye la
       copia y, si coincide con una falla del servidor, no queda otra.»
     - Riesgo físico: un incendio, robo o inundación del edificio afecta a la copia (el servidor está en otro sitio).
       Mitigación: el almacenamiento propio de 2027 y, mientras tanto, guardar el equipo en otra sala o sacarlo
       periódicamente del edificio.
     - Riesgo de credencial: la llave con que el equipo de copia accede al servidor vive en un equipo portátil.
       Mitigación: solo lectura y alcance acotado a los respaldos (en curso).
     - La **clave de descifrado** no está ni en el servidor ni en el equipo de copia; la custodia su responsable
       (rol: Jefatura del Departamento de Informática [verificar custodio]). Restaurar exige esa clave.
     - Las pruebas de restauración nunca se hacen en el servidor de producción: se hacen en un entorno aislado.
     - Lo que la Política 7.4 y el DRP 5.1, 5.3 y 5.4 exigen y hoy no se cumple (copia inmutable o desconectada,
       respaldos cada 4 horas, custodia de la clave por dos personas) **se mantiene como meta** y cada diferencia
       se anota como brecha en Decisiones pendientes del DRP. No se rebaja la meta para que calce con lo actual.
   - **Lección:** una limpieza automática por agenda borró versiones antiguas de las imágenes de despliegue; la
     producción no se afectó, pero se perdió la posibilidad de volver a versiones anteriores.
   - **Inventario de referencia:** unos 209 equipos de usuario y menos de 10 servidores en varias dependencias, cifras
     de un informe previo que se contrastan con el sistema de inventario.
   - **Descartado** (no se propone en ningún instrumento): automatización sin revisión humana, revocación automática
     de credenciales sin aprobación, envío de datos municipales a servicios de IA externos sin seudonimizar.
   - **Decisiones de la autoridad:** designación por decreto del Encargado/a de Ciberseguridad y su rol de
     contraparte ante la ANCI; encargado de datos personales (Ley N° 21.719); fecha de la ventana de corte.

## Nota sobre la crítica del plan

Opus criticó el plan cuatro veces (copilot y deepseek están vetados en repos municipales). Todas las objeciones
de las cuatro rondas quedaron incorporadas: las de la cuarta son precisiones de redacción (filas exactas, textos
literales) y no cambian el diseño. Se sella con `ARQ_CRITICA_PLAN=0` para no gastar una quinta ronda; la revisión
Opus de la entrega comprueba el resultado contra este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son documentos Markdown y un script de verificación lineal; no hay código con variantes ni acoplamiento que lo justifique.

## Comprobaciones hechas por el arquitecto (6-dic; el constructor no las repite)

- `gh api repos/actions/checkout/commits/v7.0.1 --jq .sha` devolvió `3d3c42e5aac5ba805825da76410c181273ba90b1`.
- `informe-graneros --help` lista `-o/--salida`, `--linea`, `--fecha`, `--clasificacion` y `--version`.
- `gh repo view Graneros-Municipalidad/ciberseguridad-graneros --json visibility` devolvió `PRIVATE`.

## Reglas para el constructor (todas las tareas)

- Editar solo lo que cada tarea nombra. Español formal de Chile, sin emojis. Estructura de `REGLAS.md`.
- **Aplicar todos los hallazgos BLOQUEANTE, IMPORTANTE y MENOR de `REVISION-OPUS.md`** del documento de cada tarea,
  con la corrección que propone Opus. Si una corrección de Opus choca con este plan, manda el plan.
- Reemplazar una línea citada significa reemplazar solo la oración indicada; el resto del párrafo o bullet se
  conserva (por ejemplo, en DRP:119 se conserva «Suponen que existe al menos una persona de Informática…»).
- Recortar a ≤ 4.800 palabras: eliminar repeticiones entre instrumentos (cada tema se desarrolla en uno y los demás
  lo citan por su nombre canónico), fusionar tablas y listas redundantes, sacar ejemplos que no aportan. Las
  plantillas y checklists largos se reemplazan por una línea en una sección de anexos **ubicada antes de
  `## Decisiones pendientes`**, nunca al final. No eliminar: plazos ANCI, roles, pasos, registros, frecuencia de
  revisión ni los «[verificar]».
- PDF (el arquitecto comprobó que `--version` existe en `informe-graneros --help`):
  `informe-graneros instrumentos/<d>/documento.md -o instrumentos/<d>/<d>.pdf --linea "Departamento de Informática · Ciberseguridad" --clasificacion "<clasificación>" --fecha 2026-12-06 --version 0.1`
  con `<clasificación>` = **«Reservado / confidencial»** para PCO, DRP y Riesgos (describen debilidades reales,
  dónde está la copia y quién custodia la clave) y «Uso interno» para Política, Incidentes e Inventario. Si
  el «Control del documento» ya tiene la fila «Clasificación», se **reemplaza** su valor completo; si no, se
  agrega. Cada documento queda con una sola fila «Clasificación».
- Para ubicar una línea citada por Opus o por este plan (numeración de d151385):
  `git show d151385:instrumentos/<d>/documento.md | sed -n '<l>p'` y buscar ese texto en la versión actual.
- Verificación de una tarea con documentos `<re>` (expresión regular de sus carpetas):
  `bash $S/verificar.sh instrumentos-v1 <N> 'out=$(bash scripts/verificar-instrumentos.sh 2>&1); echo "$out"; grep -q "^RESULTADO:" <<<"$out" && ! grep -qE "^FALLA: (<re>)" <<<"$out"'`
- Commit local por tarea con `git commit --only -- <rutas>` (mensaje en español, sin atribución a IA ni
  `Co-Authored-By`). Sin `--no-verify`. Sin push.

## Tarea 1: test de aceptación en el repo y CI de GitHub

- `scripts/verificar-instrumentos.sh`: copia **byte a byte** de `.superpowers/minimax/instrumentos-v1/aceptacion.sh`,
  `chmod +x`. No se modifica; si algo del test parece incorrecto, se escribe en `bloqueo.md` y se sigue con lo demás.
- `.github/workflows/instrumentos.yml`, exactamente:

```yaml
name: instrumentos
on:
  pull_request:
  push:
    branches: [develop, main]
permissions:
  contents: read
jobs:
  verificar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - name: Instalar poppler
        run: sudo apt-get update -q && sudo apt-get install -y -q poppler-utils
      - name: Verificar instrumentos
        run: bash scripts/verificar-instrumentos.sh
```

Verificación: `bash $S/verificar.sh instrumentos-v1 1 'cmp scripts/verificar-instrumentos.sh .superpowers/minimax/instrumentos-v1/aceptacion.sh'` (salida 0)
y `bash $S/verificar.sh instrumentos-v1 1 --rojo 'bash scripts/verificar-instrumentos.sh'` (rojo esperado).

## Tarea 2: hallazgos transversales en los seis (antes de recortar)

En los seis `documento.md`:
- **T1:** nombres canónicos de la tabla de `REVISION-OPUS.md` en todas las menciones (incluida la tabla de la
  Política l.288–292; luego se quita el «[verificar]» de Política l.294).
- **T3:** en Riesgos, todo «Moderado» o «Moderados» que sea **nivel de riesgo** pasa a «Medio»/«Medios» (Resumen
  ejecutivo, matriz de calor, 7.1, §8, §12, §13 y §14); solo la escala de **impacto** conserva el nivel
  «3 Moderado». Inventario agrega el nivel de criticidad «Crítica»: campo 10 (l.169) «Crítica, Alta, Media o Baja»; tabla
  7.3 con fila nueva «Crítica | … | Horas (según el BIA del PCO)»; campos 18 y 19 «criticidad crítica, alta y
  media» y «criticidad crítica y alta»; en la tabla 7.4 pasan a «Crítica» INF-08, HW-01, HW-02, RED-01, RED-03,
  RED-04 y SOF-06. Incidentes §3 agrega una «Tabla de correspondencia»
  que PCO y DRP citan: Crítico → DRP «3. Desastre» / PCO «3. Crisis mayor»; Alto → «2. Mayor» / «2. Activación
  parcial»; Medio → «1. Menor» / «1. Alerta»; Bajo → no activa ninguno.
- **T4:** en el DRP, la crisis la gestiona el «Equipo de Gestión de Crisis (PCO §8.5)», no el Comité; la crisis
  mayor la declara el Alcalde/sa o quien lo subrogue, a propuesta del Administrador/a Municipal.
- **T5:** revisión posterior en **10 días hábiles** en Incidentes, PCO y DRP.
- **T6:** directorio de contactos **trimestral** y ante cada cambio de personal clave en Incidentes, PCO y DRP.
- **T7:** PCO y Riesgos remiten a la integración del Comité de la Política, sección 6.2.

Verificación (tarea 2):
`bash $S/verificar.sh instrumentos-v1 2 'out=$(bash scripts/verificar-instrumentos.sh --sin-pdf 2>&1); echo "$out"; grep -q "^RESULTADO:" <<<"$out" && ! grep -qE "nombre no canónico|sin «y Ciberseguridad»|Gestión de Riesgos» fuera|Moderado» usado|frase ancla «(Tabla de correspondencia|10 días hábiles|trimestral|Equipo de Gestión de Crisis)»|ninguna celda «\| Crítica \|»|/15 días hábiles/|/15 días (posteriores|tras)|/cada seis meses/" <<<"$out" && grep -qF "quien lo subrogue" instrumentos/4-plan-recuperacion-desastres/documento.md && grep -qF "sección 6.2" instrumentos/3-plan-continuidad/documento.md && grep -qF "sección 6.2" instrumentos/5-gestion-riesgos/documento.md'`

## Tarea 3: Política e Incidentes

`1-politica-seguridad/documento.md` (además de su tabla en `REVISION-OPUS.md`):
- 7.2: clasificación con los cuatro niveles del Inventario y sus nombres exactos («Público», «Uso interno»,
  «Reservado / confidencial», «Datos personales y sensibles», con 4A y 4B), remitiendo al Procedimiento e Inventario
  de Activos de Información. Desaparece «reservada o sensible».
- 7.10: **reemplazar** el bullet de seguridad de red (l.246) por: segmentación por función con **denegación por
  defecto** entre segmentos y registro de lo denegado hacia servidores críticos y gestión de la red; acceso a bases
  de datos de sistemas críticos solo desde orígenes autorizados; cambios de red por etapas con plan de reversa.
  Sin números de VLAN ni rangos.
- 7.1: las cuentas compartidas siguen prohibidas; agregar solo «las excepciones vigentes se registran en la
  Metodología de Gestión de Riesgos de Ciberseguridad». La Política (que se reparte a todo el personal) **no nombra**
  el sistema financiero heredado ni la cuenta de máximo privilegio.
- §5, fila del Encargado/a de Ciberseguridad en la tabla de roles (l.105): se designa **por decreto** y actúa como
  contraparte ante la ANCI [verificar si corresponde delegado o encargado inscrito]. Agregar la designación a
  Decisiones pendientes.
- 7.10: **reemplazar** el bullet de IA (l.252) por: no se ingresan datos personales, reservados ni credenciales en
  servicios de IA externos; si un uso autorizado por el Comité requiere datos personales, se deben **seudonimizar**
  antes. Y agregar: la automatización de seguridad no revoca credenciales ni cambia sistemas en producción sin
  **aprobación humana**.
- Bloqueantes l.68 y l.224 con la redacción de Opus (la de l.224 incluye «[verificar criterio de reportabilidad]»).

`2-procedimiento-incidentes/documento.md` (además de su tabla en `REVISION-OPUS.md`):
- Se mantienen alerta temprana 3 horas, actualización 72 horas e informe final 15 días [verificar].
- Regla práctica nueva: encontrar credenciales en **texto plano** se trata como incidente (rotación de todas las
  expuestas, registro y evaluación de reporte).
- La mención de ISO/IEC 27035 o NIST SP 800-61 que propone Opus lleva «[verificar versión]» en la misma línea.

Recorte y PDF de ambos. Verificación con `<re>` = `1-politica|2-procedimiento`, tarea `3`.

## Tarea 4: PCO y DRP

`3-plan-continuidad/documento.md` (además de su tabla en `REVISION-OPUS.md`):
- PCO:57 y DRP:70: la frase literal del Diagnóstico 3.
- Tabla 4.2: columna nueva «Categoría DRP» con el mapeo fijo del Diagnóstico 3 (fila 8: «No aplica (sin sistema)»).
- Respaldo y riesgo físico según el Diagnóstico 5, con su frase literal; remitir a DRP 5.5 y a Riesgos R-14 y R-15.
- l.196 («respaldos fuera de línea»): «copia de respaldo fuera del servidor (ver DRP 5.5)».
- l.197: agregar «Este plan **no recomienda el pago** (ver DRP 7.2)».
- Decisiones pendientes: el Comité confirma los RPO del BIA frente a respaldos que hoy son diarios.

`4-plan-recuperacion-desastres/documento.md` (además de su tabla en `REVISION-OPUS.md`):
- Tabla 4.2 exactamente la del Diagnóstico 3, con su renumeración propagada. l.119: «Los tiempos **se cuentan
  desde la interrupción**; la declaración debe hacerse dentro de los primeros 30 minutos (PCO 8.4).»
- Nota en 4.2: con respaldos diarios, el RPO real es de hasta 24 horas; todo RPO menor es meta y su diferencia se
  registra como brecha en la Metodología de Gestión de Riesgos de Ciberseguridad.
- 5.5 y 5.6: la **copia de respaldo fuera del servidor** según el Diagnóstico 5, con su frase literal (solo lectura,
  almacenamiento cifrado, retención, sin nube, almacenamiento propio planificado para 2027). Las metas de 5.1, 5.3 y
  5.4 se mantienen y sus diferencias van como brechas a Decisiones pendientes.
- 5.4 o 7: restaurar exige la **clave de descifrado**, que no está en el servidor ni en el equipo de copia y la
  custodia su responsable; las pruebas de restauración se hacen en un entorno aislado, nunca en producción.
- l.241: redacción de Opus («…**el cifrado local puede continuar**…»).
- Sección 13: subsección nueva «13.1 Lecciones registradas» con el caso de las versiones de imágenes de despliegue
  borradas por una limpieza automática, y la regla de **retención de versiones**: ninguna limpieza automática borra
  versiones de despliegue sin una retención mínima definida y aprobada.
- Decisiones pendientes: el Comité confirma los RPO.

Recorte y PDF de ambos (el DRP es el más largo: el checklist de §9 y la tabla de §11 pasan a anexo).
Verificación con `<re>` = `3-plan|4-plan`, tarea `4`.

## Tarea 5: Gestión de Riesgos e Inventario

`5-gestion-riesgos/documento.md` (además de su tabla en `REVISION-OPUS.md`). El rótulo de §14 cambia a: «R-01 a
R-10 son ejemplos genéricos que no corresponden a una evaluación real; R-11 a R-15 son **Hallazgos identificados
por el Departamento de Informática**, pendientes de validar por el Comité.» Además: título «## 14. Registro inicial de
riesgos (a validar)», columna «Riesgo» (sin «(ejemplo)»), «### 14.2 Detalle de los riesgos», y en 14.3 la
agrupación exacta Crítico = R-03, R-07, R-12; Alto = R-01, R-02, R-04, R-06, R-10, R-11, R-13; Medio = R-05, R-08,
R-09, R-14, R-15, con un párrafo en prosa que explique la prioridad de R-12 (red plana) y de R-11 (cuenta de
máximo privilegio compartida, que la segmentación no mitiga). Filas nuevas en 14.1 **y** en 14.2. En 14.1 el nombre corto lleva la frase indicada, en minúsculas tal cual, y las celdas P, I y nivel
exactas:

| ID | Nombre corto en 14.1 (contiene) | Celdas exactas | Tratamiento (14.2) |
|---|---|---|---|
| R-11 | «cuenta de máximo privilegio compartida» | `\| 3 \| 4 \| 12 Alto \|` | Cuentas por función con privilegio mínimo; depende del contrato con el proveedor. La segmentación no lo mitiga. |
| R-12 | «red plana» | `\| 4 \| 4 \| 16 Crítico \|` | Segmentación por función con denegación por defecto y corte por etapas (ver Política 7.10). |
| R-13 | «credenciales en texto plano» | `\| 3 \| 4 \| 12 Alto \|` | Gestor de secretos, rotación de las expuestas, prohibición en la Política. |
| R-14 | «edificio municipal» | `\| 2 \| 4 \| 8 Medio \|` | Almacenamiento propio en 2027; mientras tanto, el equipo en otra sala o fuera del edificio periódicamente. Distinto de R-04, que trata de respaldos no probados. |
| R-15 | «equipo portátil» | `\| 2 \| 3 \| 6 Medio \|` | Acceso de solo lectura y acotado a los respaldos. |

- R-04 deja de decir «fuera de línea»: se refiere a respaldos no probados; la ubicación de la copia es R-14. R-14 en
  14.2 usa la frase literal del Diagnóstico 5 («distinto del sitio del servidor»).
- 7.2: la regla de «subir un nivel» deja de ser regla vigente (se borra la viñeta) y pasa a Decisiones pendientes:
  «el Comité decide si adopta la regla de subir un nivel…».

`6-inventario-activos/documento.md` (además de su tabla en `REVISION-OPUS.md`):
- 7.4: fila nueva exacta `| RED-07 | Redes y comunicaciones | Segmentos de red y reglas de flujo | Jefatura del Departamento de Informática; supervisa: Encargado/a de Ciberseguridad | 3 | Crítica |` (no crear una categoría nueva).
- 7.3: filas «Crítica | Su indisponibilidad compromete vida, seguridad o derechos de personas, o genera daño
  financiero o legal inmediato | Horas (según el BIA del PCO)» y «Alta | … | Hasta un día hábil (según el BIA del
  PCO)», sin «[verificar]».
- Cifras de referencia, solo como viñeta nueva en «Observaciones al inventario inicial» (tras l.255) y en ningún
  otro lugar: «unos 209 equipos de usuario y menos de 10 servidores, en varias dependencias
  [verificar contra el sistema de inventario]». Sin la cantidad exacta de servidores ni de dependencias.
- Ampliar la regla de 7.2 que prohíbe guardar secretos: prohibidas las **credenciales en texto plano** en el
  inventario o en planillas; el inventario registra solo que existe la credencial y dónde se custodia.
- Borrado seguro (l.306–307), textos exactos: niveles 1 y 2: «Borrado normal dentro de la Municipalidad; todo
  soporte que salga de su custodia recibe borrado seguro»; nivel 3: «Borrado criptográfico o comando de borrado
  seguro del fabricante; la sobrescritura solo en discos magnéticos; si el soporte no admite borrado, destrucción
  física».
- NUB-06: se marca «dado de baja: no existe copia en la nube» (el código no se reutiliza) y se agrega la fila
  `HW-07 | Hardware | Equipo de copia de respaldo fuera del servidor | Jefatura del Departamento de Informática | 3 | Crítica`
  (ajustando las columnas a las de la tabla 7.4).
- En la introducción de 7.4, en prosa: «…los segmentos de red y sus reglas de flujo se registran como RED-07».

Recorte y PDF de ambos. Verificación con `<re>` = `5-gestion|6-inventario`, tarea `5`.


## Tarea 6: verificación final y estado

- `instrumentos/ESTADO.md`: tabla con palabras (`wc -w`), páginas (`pdfinfo <pdf> | awk '/^Pages:/{print $2}'`) y
  «[verificar]» (`grep -o '\[verificar' documento.md | wc -l`) de cada instrumento; pendientes actualizados (quitar
  lo hecho; quedan los «[verificar]» con la normativa oficial y el organigrama). Commit con
  `git commit --only -- instrumentos/ESTADO.md`.
- `bash $S/verificar.sh instrumentos-v1 final 'bash scripts/verificar-instrumentos.sh'` → `RESULTADO: OK (6 instrumentos)`.
- `bash $S/verificar.sh instrumentos-v1 final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh instrumentos-v1 final 'universal-pattern-detector --with-semgrep .'`.

## Fuera de alcance

- Resolver los «[verificar]» con la normativa oficial o el organigrama (lo deciden la autoridad o Jurídica).
- Cualquier cambio en la red, el firewall, los servidores o los respaldos: los instrumentos solo describen.
- Push y PR: los hace el arquitecto después de la revisión, previa comprobación de que el repositorio sigue
  `PRIVATE`; si no lo es, PCO, DRP y Riesgos no se publican. Va **un solo PR** con los seis (el test exige los seis
  juntos y la coherencia entre ellos no se puede revisar por separado).
- Editar `REGLAS.md`, `README.md`, `REVISION-OPUS.md` o el test de aceptación.

PLAN_LISTO
