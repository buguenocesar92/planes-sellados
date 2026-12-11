# Textos de la Ley 21.719 que hay que corregir — 5 de diciembre de 2026

Alcance: **solo lectura** sobre `~/Dev/muni/seguridad-graneros` (leído con `git show origin/develop:<ruta>`; la copia
principal está atrasada y no se cambió de rama). Este archivo es el insumo para el agente que aplica los cambios.

- Fórmula exigida (literal): **«el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre
  de 2027»**. Hoy rige la **Ley 19.628**. Nunca «ya cumple» ni «ya rige».
- La postergación ya no es un proyecto: la **Ley 21.855** (D.O. 23-nov-2026, BCN idNorma 1230520) fijó la entrada en
  vigencia de la Ley 21.719 el **15 de octubre de 2027**. Las fechas «1-dic-2026» y «1-dic-2027» que quedan en el
  repo están desactualizadas.

---

## 1. Verificación del informe previo (`seguridad-manual-prep/textos-ley-a-corregir.md`)

Cada punto del informe previo se comprobó contra `origin/develop`:

| Punto del informe previo | Estado verificado |
|---|---|
| `pie.blade.php:23` | **CONFIRMADO** — el texto sigue literal en `origin/develop`. |
| `marco.blade.php:170` | **CONFIRMADO** — el texto sigue literal en `origin/develop`. |
| `Marco.tsx:253` | **CONFIRMADO** — el texto sigue literal en `origin/develop`. |
| `docs/2026-09-21-marco-legal-grabacion-audio.md:209-215` | **CONFIRMADO** — sigue con «1 de diciembre de 2026» y «1 de diciembre de 2027»; además hay que corregir las fuentes (217-223) y el cierre (225-227). |
| `docs/2026-10-01-mdm-isla-rootless-design.md:561` | **CONFIRMADO** — sigue «(vigencia 1-dic-2026, con prórroga en discusión)». |
| «No se encontró «ya rige» referido a la 21.719 en código ni docs» | **CONFIRMADO** — barrido de `app/`, `config/`, `docs/`, `resources/`: cero ocurrencias de «ya rige» / «ya cumple» / «en vigor» / «entra en vigor» junto a «21.719». |

**Lo que el informe previo NO cubría y aparece ahora** (8 hallazgos nuevos, abajo en §3): dos textos visibles del panel
Filament, el aviso legal de un interruptor, la cita literal del pie repetida en tres fuentes del manual, la sección
«Marco legal» de `docs/ALERTAS-TECNICAS.md` (con su test), y el rótulo del demo de video.

**Volumen total de la mención en el repo**: 510 archivos mencionan «Ley 21.719». Solo **23** son textos que alguien
lee (vecino, funcionario, demo, manual). Los otros ~487 son comentarios de código, títulos de sección o documentos
históricos de diseño: **no son afirmaciones legales al usuario y no se tocan** (ver §6).

---

## 2. Tabla de cambios propuestos — textos que alguien lee

Orden: primero lo que ve el vecino, después lo que ve el funcionario, después las fuentes del manual, después los
documentos internos con fecha. «Destino» = en qué archivo debe llegar el cambio.

### 2.1 Vecino — sitio público y denuncia (CRÍTICO)

| archivo:línea | actual (literal) | nuevo (literal) | motivo | destino |
|---|---|---|---|---|
| `resources/views/components/sitio/pie.blade.php:23` | `<span>Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el aviso que los pide.</span>` | `<span>Los datos personales que se entregan en este sistema se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.</span>` | Hoy afirma que se trata «según la Ley 21.719» cuando esa ley no rige. La fórmula exigida deja claro que el sistema está **preparado** y que **la ley aún no aplica**. | repo `seguridad-graneros` → `develop` |
| `resources/views/components/denuncia/marco.blade.php:170-172` | `Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 21.719 sobre protección de datos personales. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.` | `Tus datos se tratan solo para gestionar esta denuncia, de acuerdo con la Ley 19.628 vigente sobre protección de datos personales. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.` | Mismo texto al vecino en la denuncia sin JavaScript. | repo → `develop` |
| `resources/js/publico/components/denuncia/Marco.tsx:253-255` | `Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 21.719 sobre protección de datos personales. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.` | `Tus datos se tratan solo para gestionar esta denuncia, de acuerdo con la Ley 19.628 vigente sobre protección de datos personales. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.` | Es el mismo texto que la vista Blade: si se cambia uno y no el otro, el vecino ve textos distintos según tenga o no JavaScript. | repo → `develop` |

> **Los dos textos de denuncia (`marco.blade.php` y `Marco.tsx`) deben quedar **idénticos carácter por carácter** en la
> parte del marco legal.** Hoy ya lo son; el cambio se aplica a los dos.

> **Riesgo de layout (pie):** el texto del pie pasa de ~110 a ~195 caracteres. El pie es `flex` con cuatro elementos más
> (teléfono, correo, «Preguntas frecuentes», «Acceso funcionarios») y `pie__sp` los separa. En 390 px el pie ya se
> parte en varias líneas; con el texto nuevo growea una línea más. **Revisar el pie a 390 px y en oscuro** (WCAG 2.2 AA:
> foco visible, sin texto tapado). Si molesta, la versión corta es:
> `Los datos personales que se entregan en este sistema se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719 (15 de octubre de 2027).`
> (mismo sentido, sin «que entra en vigencia»; es la que menos cabe).

### 2.2 Funcionario — panel Filament (MENOR, pero es texto que se lee)

| archivo:línea | actual (literal) | nuevo (literal) | motivo | destino |
|---|---|---|---|---|
| `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:389` | `->description('Datos personales: se guardan cifrados en reposo (Ley 21.719). Carga solo lo necesario para volver a contactar.')` | `->description('Datos personales: se guardan cifrados en reposo, con los criterios de la Ley 21.719 (vigente desde el 15 de octubre de 2027). Carga solo lo necesario para volver a contactar.')` | Descripción visible en el formulario de incidente: hoy presenta la 21.719 como marco aplicable. | repo → `develop` |
| `app/Filament/Resources/TipoIncidentes/Schemas/TipoIncidenteForm.php:80` | `'dato de una persona real (Ley 21.719).'` (dentro del `->description()` de la sección «SLA propio y protocolo», líneas 77-81) | `'dato de una persona real (criterio de la Ley 21.719, vigente desde el 15 de octubre de 2027).'` | Texto visible en el alta de tipos de incidente. | repo → `develop` |
| `resources/views/filament/pages/acreditar-edad-arcop.blade.php:3-4` | `No se le pide a todo el que llama a reportar algo. Complétala acá solo cuando alguien va a ejercer un derecho ARCOP (Ley 21.719) y ya está mostrando su cédula en el mesón.` | `No se le pide a todo el que llama a reportar algo. Complétala acá solo cuando alguien va a ejercer un derecho ARCOP (criterio de la Ley 21.719, vigente desde el 15 de octubre de 2027) y ya está mostrando su cédula en el mesón.` | Texto visible del panel. Ver **§5.2**: el marco de los derechos ARCOP completos es la 21.719, que aún no rige. | repo → `develop` |
| `resources/views/filament/pages/mapa-operativo.blade.php:370` | `<span class="flex items-center gap-1 opacity-60">El rastro se guarda 30 días y después se borra (Ley 21.719).</span>` | `<span class="flex items-center gap-1 opacity-60">El rastro se guarda 30 días y después se borra (criterio de la Ley 21.719, vigente desde el 15 de octubre de 2027).</span>` | Leyenda visible en el mapa del panel. | repo → `develop` |
| `app/Support/Interruptores/InterruptoresAdministrables.php:30` | `avisoLegal: 'Grabar voz en terreno es tratamiento de datos personales (Ley 21.719). Confirma que cuentas con la autorización de Asesoría Jurídica.',` | `avisoLegal: 'Grabar voz en terreno es tratamiento de datos personales (criterio de la Ley 21.719, vigente desde el 15 de octubre de 2027). Confirma que cuentas con la autorización de Asesoría Jurídica.',` | `avisoLegal` se muestra al administrador antes de encender el interruptor de grabación. | repo → `develop` |
| `docs/ALERTAS-TECNICAS.md:85` | `## Qué nunca viaja en un aviso (Ley 21.719)` | `## Qué nunca viaja en un aviso (criterio de la Ley 21.719)` | Título de sección de un documento que se muestra en el panel de alertas. **El test `tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php:168` asserta `toContain('Ley 21.719')`: con el título nuevo la cadena sigue presente y el test NO se rompe** (verificado: `criterio de la Ley 21.719` contiene `Ley 21.719`). | repo → `develop` |

### 2.3 Fuentes del manual dentro del repo (si no se corrigen, la próxima compilación devuelve el texto viejo)

| archivo:línea | actual (literal) | nuevo (literal) | motivo | destino |
|---|---|---|---|---|
| `docs/manual/funcional/catalogo-tareas.md:132` | `- **El sistema confirma:** No hay mensaje: la portada es informativa. El pie recuerda «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el aviso que los pide.»` | `- **El sistema confirma:** No hay mensaje: la portada es informativa. El pie recuerda «Los datos personales que se entregan en este sistema se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.»` | **Cita textual** del pie viejo. Es la tarea PUB-01, la que alimenta el capítulo 5.1 del manual. | repo → `develop` |
| `docs/manual/funcional/catalogo-tareas.json:60` | `"confirma": "No hay mensaje: la portada es informativa. El pie recuerda «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el aviso que los pide.»",` | idem el `.md`, con la cadena nueva | Es la versión máquina del mismo catálogo: hay que corregir **las dos** (no hay generador automático entre ellas en el repo). | repo → `develop` |
| `docs/manual/roles/vecino.md:87-88` | `**El sistema confirma:** no hay mensaje; la portada es informativa. Al pie se recuerda que tus datos se tratan según la Ley 21.719, solo para el aviso que los pide.` | `**El sistema confirma:** no hay mensaje; la portada es informativa. Al pie se recuerda que tus datos se tratan solo para el aviso que los pide, que hoy se rigen por la Ley 19.628 y para los que el sistema ya está preparado la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.` | **Cita textual** del pie viejo, en el manual del rol vecino. | repo → `develop` |

### 2.4 Documentos internos con la fecha equivocada (CRÍTICO para el dato duro)

| archivo:línea | actual (literal) | nuevo (literal) | motivo | destino |
|---|---|---|---|---|
| `docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md:208-215` | `La Ley N° 21.719 se publicó el **13 de diciembre de 2024** y su entrada en vigencia está fijada para el **1 de diciembre de 2026**. Crea la Agencia de Protección de Datos Personales y reemplaza el régimen de la Ley 19.628.` + `**Pero**: el 1 de septiembre de 2026 el Ejecutivo ingresó al Senado un proyecto que **posterga la entrada en vigencia al 1 de diciembre de 2027** y aumenta de tres a cinco los consejeros del Consejo Directivo de la Agencia. Al 21-09-2026 es **sólo un proyecto**: mientras no se publique, la fecha vigente sigue siendo el 1 de diciembre de 2026.` | `La Ley N° 21.719 se publicó el **13 de diciembre de 2024**. Creó la Agencia de Protección de Datos Personales y reemplazará el régimen de la Ley 19.628. **Hoy (5-dic-2026) la Ley 21.719 NO está en vigencia: la ley que rige es la Ley 19.628.**` + `La entrada en vigencia quedó **postergada al 15 de octubre de 2027** por la **Ley 21.855**, publicada en el Diario Oficial el **23 de noviembre de 2026** (BCN idNorma 1230520), que además aumenta de tres a cinco los consejeros del Consejo Directivo de la Agencia. El proyecto que el Ejecutivo ingresó al Senado el 1 de septiembre de 2026 es esa ley: ya no es un proyecto, es la norma que fija la fecha.` | Las dos fechas del documento (vigencia y prórroga) están mal. Es el único documento del repo que explica la vigencia con detalle. | repo → `develop` |
| mismo archivo, `:217-223` (fuentes) | lista con `https://www.diarioconstitucional.cl/2026/06/12/la-ley-21-719-entra-en-vigor-el-1-de-diciembre-...` | lista con la fuente de la **Ley 21.855** (`https://www.bcn.cl/leychile/navegar?idNorma=1230520`) y la nota de que la fuente de junio-2026 quedó **superada** | La fuente de junio afirma el 1-dic; sin nota, el documento se contradice a sí mismo. | repo → `develop` |
| mismo archivo, `:225-227` | `**Implicancia práctica para ti:** no cambia nada del diseño. Si la funcionalidad se construye ahora y se despliega en 2027, va a vivir bajo la 21.719 de todos modos. Diseñar para la 21.719 desde el principio es lo barato; adaptarlo después es lo caro.` | `**Implicancia práctica para ti:** no cambia nada del diseño. El sistema ya se construyó con los criterios de la 21.719 y queda bajo ella desde el 15 de octubre de 2027. Diseñar para la 21.719 desde el principio es lo barato; adaptarlo después es lo caro. **Entre la vigencia de la Ley 19.628 y la de la 21.719 el sistema no se declara «conforme a la 21.719»: se declara preparado para ella.**` | Cierra el documento con la distinción que exige el encargo. | repo → `develop` |
| `docs/superpowers/specs/2026-10-01-mdm-isla-rootless-design.md:561` | `## 8. Ley 21.719 (vigencia 1-dic-2026, con prórroga en discusión), régimen laboral y Ley 17.336` | `## 8. Ley 21.719 (vigencia 15-oct-2027, Ley 21.855), régimen laboral y Ley 17.336` | El título dice «con prórroga en discusión» y una fecha que ya no existe. | repo → `develop` |

### 2.5 Demo y video (visible en las demos, no al vecino) — OPCIONAL

| archivo:línea | actual (literal) | nuevo (literal) | motivo | destino |
|---|---|---|---|---|
| `demo/guiones/c20-privacidad.mjs:56` | `capitulo: '20', titulo: 'Privacidad', subtitulo: 'Ley 21.719: derechos del titular y fotos con caras',` | `capitulo: '20', titulo: 'Privacidad', subtitulo: 'Derechos del titular y fotos con caras',` | Rótulo de la tarjeta de portada del capítulo 20 del demo: presenta la ley como marco vigente. Quitar la mención es más limpio que matizarla en un rótulo. Si se quiere conservar: `... subtitulo: 'Privacidad (preparado para la Ley 21.719): derechos del titular y fotos con caras',` | repo → `develop` (el `.mp4` hay que regrabarlo o dejar la incongruencia) |
| `app/Support/Demo/Guiones/PanelYRoles.php:78` | `new PasoDeDemo('Las solicitudes ARCOP de la Ley 21.719: el operador las recibe en el mesón, el supervisor las resuelve y jefatura sigue los plazos.', 5000, ...)` | `new PasoDeDemo('Las solicitudes ARCOP: el operador las recibe en el mesón, el supervisor las resuelve y jefatura sigue los plazos.', 5000, ...)` | Voz en off del demo del panel. | repo → `develop` |

---

## 3. Textos del manual a corregir (§4 del encargo)

### 3.1 Estado: el manual **ya está bien**

| archivo | qué se comprobó | resultado |
|---|---|---|
| `~/Dev/reports/muni/seguridad-manual/manual-seguridad-graneros.md:33` (introducción, «Marco legal en una línea») | `El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Hoy rige la Ley 19.628. Más detalle en la sección 13.` | **Correcto.** |
| mismo `:1008` (12.5 Borrado y anonimización por plazo) | `... El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.` | **Correcto.** |
| mismo `:1028` (13.3 Marco legal) | `El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Hoy rige la Ley 19.628. Los textos del sitio público que mencionan la Ley 21.719 se están corrigiendo para decir lo mismo.` | **Correcto.** La última frase vale como estado del trabajo; si el agente aplica §2.1, se puede dejar «ya dicen lo mismo». |
| `~/Dev/reports/muni/seguridad-manual-prep/indice-manual.md:4` y `:113` | nota legal y título de 13.3 | **Correctos** (los dos). |
| `~/Dev/reports/muni/seguridad-manual-prep/catalogo-funcional.md:6` y `:698` | nota de marco legal | **Correctos.** |
| `~/Dev/reports/muni/seguridad-manual-prep/guion-video-corto.md:56` | `Todo queda registrado y auditado. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.` | **Correcto.** |
| **PDF** `manual-seguridad-graneros.pdf` | extraído con `pdftotext` | **Correcto**: las 3 apariciones de la nota legal están bien. No contiene el texto viejo del pie. |

**El manual NO contiene «se tratan según la Ley 21.719»** (verificado en el `.md` y en el texto del PDF). No hay nada que
corregir en el texto del manual como está.

### 3.2 La única aparición del manual que queda pendiente

| archivo:línea | actual | nuevo | motivo |
|---|---|---|---|
| `manual-seguridad-graneros.md:385` | `> [POR CONFIRMAR: texto legal del pie del sitio. Hoy afirma que los datos se tratan según la Ley 21.719; debe decir que el sistema está preparado para esa ley. Ver sección 13.3.]` | `> [POR CONFIRMAR: texto legal del pie del sitio. Se corrige junto con el pie: «Los datos personales que se entregan en este sistema se tratan solo para el aviso que los pide. Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» Ver sección 13.3.]` | Se **cierra** cuando se aplica `pie.blade.php:23`: el POR CONFIRMAR y el punto 7 de `PENDIENTES.md` quedan resueltos. |
| `~/Dev/reports/muni/seguridad-manual/PENDIENTES.md:23` (punto 7 de «Marcadores [POR CONFIRMAR]») | `\| 7 \| 5.1 \| Texto legal del pie público: hoy dice «se tratan según la Ley 21.719» y debe corregirse. \|` | `\| 7 \| 5.1 \| Texto legal del pie público: **corregido** — dice «Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». Falta tomar la captura 119. \|` | El pendiente se actualiza al aplicar el cambio. |
| `manual-seguridad-graneros.md:1030` | `[CAPTURA: captura-119.webp — pie del sitio público con el texto legal corregido]` | se mantiene | La captura 119 hay que tomarla **después** de aplicar el cambio del pie; hasta entonces el PDF muestra un marcador. |

### 3.3 Textos del manual que se contradicen al recompilar (fuente del repo)

Si alguien recompila el manual desde `docs/manual/**` sin corregir §2.3, el texto viejo vuelve al PDF. Por eso:

- `docs/manual/roles/vecino.md:87-88` → corregir (§2.3).
- `docs/manual/funcional/catalogo-tareas.md:132` y `.json:60` → corregir (§2.3).
- Encabezados de sección que llevan la ley entre paréntesis. **No son afirmaciones de vigencia** (dicen «(Ley 21.719)», no
  «conforme a la Ley 21.719»), pero conviene que la primera vez que aparece la ley en cada documento venga acompañada de
  la nota de marco legal, y hoy no la hay:

| archivo:línea | título actual | propuesta |
|---|---|---|
| `docs/manual/roles/vecino.md:628` | `## 4. Tu privacidad (Ley 21.719)` | **NO cambiar el título** (el índice de `vecino.md:38` enlaza a `#4-tu-privacidad-ley-21719`; cambiarlo rompe el ancla). Añadir al inicio de la sección: `> **Marco legal:** hoy rige la Ley 19.628. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.` |
| `docs/manual/roles/administrador.md:609`, `jefatura.md:569`, `operador.md:789`, `patrullero.md:738`, `supervisor.md:397` | `## 4. Privacidad y buenas prácticas (Ley 21.719)` | Misma propuesta: nota al inicio de la sección. **No tocar el título**: `administrador.md:32` y `jefatura.md:33` enlazan a `#4-privacidad-y-buenas-prácticas-ley-21719`. |
| `docs/manual/roles/afectado.md:107` | `## 4. Tu privacidad (Ley 21.719)` | Nota al inicio de la sección. |
| `docs/manual/roles/telefono-del-patrullero.md:174` | `## 7. Privacidad (Ley 21.719)` | Nota al inicio de la sección. |
| `docs/manual/roles/puesta-en-marcha-telefono.md:270` | `## 8. Privacidad y buenas prácticas (Ley 21.719)` | Nota al inicio de la sección. |
| `docs/manual/funcional/catalogo-tareas.md:1863` | `### AUT-07 · Borrar y anonimizar por plazo (Ley 21.719)` | Nota al inicio de la tarea: `> Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.` |
| `docs/manual/funcional/catalogo-tareas.md:1944` | `# 6. Privacidad y seguridad que el usuario ve (Ley 21.719)` | Nota al inicio de la sección 6, con la misma fórmula. Es el punto de entrada natural: de ahí en adelante todas las menciones quedan bajo esa nota. |
| `docs/manual/funcional/mapa-funcional.md:484, 1054, 1146` (+ `mapa-funcional.json:2000, 2232, 3474`) | `### F15-arcop — Derechos ARCOP (Ley 21.719)` / `#### adm-arcop — «Solicitudes ARCOP» (Ley 21.719)` / `Salir (borra datos locales, Ley 21.719)` | Nota de marco legal al inicio del documento (es la fuente del guion del video y de los manuales por rol). `.md` y `.json` juntos. |
| `docs/manual/que-mas-mostrar-en-el-tutorial.md:440` | `Según `CLAUDE.md`, `docs/privacidad/decisiones-del-municipio.md` (citado en CLAUDE.md) y la Ley 21.719:` | `Según `CLAUDE.md`, `docs/privacidad/decisiones-del-municipio.md` (citado en CLAUDE.md) y la Ley 19.628 vigente — el sistema ya está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027:` |
| `docs/manual/jefatura-y-supervision.md:65` | `datos de nadie en particular (Ley 21.719). Si el caso real necesita ese detalle, el operador` | `datos de nadie en particular (criterio de la Ley 21.719). Si el caso real necesita ese detalle, el operador` |
| `docs/manual/operadores-cambios-fase4.md:233` | `con la Ley 21.719: al volver a entrar, la app parte de nuevo en «Automático».` | `con el criterio de la Ley 21.719, a la que el sistema está preparado (entra en vigencia el 15 de octubre de 2027): al volver a entrar, la app parte de nuevo en «Automático».` |
| `docs/manual/guion-tutorial.md:759` y `:768` | `derechos del titular (Ley 21.719) y acceso a una foto original con motivo.` / `«20 · Privacidad — Ley 21.719: derechos del titular y fotos con caras».` | Ver §2.5 (mismo rótulo que `demo/guiones/c20-privacidad.mjs:56`). |

**Nota sobre el patrón:** la corrección más limpia y de menor riesgo para los nueve encabezados de `docs/manual/roles/*.md` es
**una nota de marco legal al inicio de la sección**, no cambiar el título. Cambiar títulos obliga a rehacer anclas en
`administrador.md:32`, `jefatura.md:33` y `vecino.md:38`, y el manual compilado toma esos títulos como subtítulos.

---

## 4. Coherencia legal: ¿los textos propuestos dejan claro «preparado» y «aún no rige»?

**Sí**, con dos matices:

1. **La fórmula exigida se respeta literal en los tres textos del vecino** (pie, marco Blade, Marco.tsx): «el sistema
   está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». En el pie y en el marco se
   antepone «Hoy rige la Ley 19.628» para que quede claro **qué** ley aplica hoy. Ninguna de las dos redacciones dice
   «cumple», «rige», «conforme» ni «se aplica».
2. **En los textos del panel** la fórmula larga no cabe (descripciones de Filament, leyenda del mapa, `avisoLegal` del
   interruptor). Ahí se usa la variante corta **«criterio de la Ley 21.719, vigente desde el 15 de octubre de 2027»**:
   dice qué se aplica (un criterio de diseño) y cuándo pasa a ser la norma. Es coherente con la fórmula larga, pero
   **no es la redacción exigida literal**: si César exige la literal en todas partes, la alternativa es
   «(el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027)», que duplica el
   texto en pantallas de 40 caracteres. **Decisión de César.**

**Lo que ninguna redacción debe perder:** que el sistema **ya opera** con los criterios de la 21.719 (minimización,
cifrado en reposo, plazos, trazabilidad, ARCOP). «Preparado» no significa «inactivo»: el manual debe poder decir que el
sistema ya funciona así y que la ley llega después.

---

## 5. `config/privacidad.php` y `VECINO_AVISO_CORREO`: hay que tocarlos o no

### 5.1 Respuesta: **NO, no hace falta tocarlos para este carril**

| qué | dónde | qué dice hoy | veredicto |
|---|---|---|---|
| `aviso_denuncia` (borrador) | `config/privacidad.php:26-31` | «Pedimos tu RUT y teléfono para poder contactarte si la patrulla necesita más datos y para atender este aviso. Quedan guardados de forma cifrada y no se comparten con terceros.» | **No menciona ninguna ley.** No afirma nada sobre la 21.719 ni la 19.628. **No hay contradicción que corregir.** No se toca. |
| `VECINO_AVISO_CORREO` (borrador) | `config/privacidad.php:118-123` | «Usamos tu correo solo para avisarte del estado de este aviso, porque tú lo pides (consentimiento). Puedes retirarlo cuando quieras desde cualquiera de esos correos. Texto en revisión por Jurídica.» | **No menciona ninguna ley.** **No se toca.** |
| `aviso_pwa_vecino` / `aviso_push_vecino` / `aviso_enlace_vecino` / `aviso_respuesta_vecino` | `config/privacidad.php:92-137` | sin mención legal | **No se tocan.** |
| `version_aviso_push_vecino` = `'2026-09-24-borrador'`, `version_aviso_correo_vecino` = `'2026-11-24-borrador'` | `config/privacidad.php:106, 125` | versión del texto aceptado | **No se tocan ahora.** Solo si el municipio cambia el texto: la versión se graba con cada aceptación (`RegistroDeDenunciaCiudadana.php:295`), así que un cambio de texto exige cambiar la versión. No aplica a este carril. |

### 5.2 SIGNAKOs que quedan abiertos (no se arreglan acá)

1. **El aviso que el vecino lee antes de enviar la denuncia queda sin base legal declarada.**
   `Formulario.tsx:805-807` y `formulario-sin-javascript.blade.php:251-259` renderizan
   `{{ $formulario->avisoPrivacidad }}` + «Se conservan N días desde que el caso se cierra y después se anonimizan.» +
   «Puedes pedir acceso, rectificación o supresión escribiendo a {correo}».
   Resultado: el pie y el marco de la denuncia dirán «Ley 19.628 vigente / preparado para la 21.719», pero **el aviso de
   privacidad del formulario no menciona ninguna ley**. Es un vacío, no una contradicción. Corregirlo exige una
   redacción de Asesoría Jurídica (es un borrador declarado), no un cambio de este carril.
2. **El texto ofrece «supresión» al vecino.** La supresión es uno de los derechos ARCOP de la Ley 21.719; bajo la Ley
   19.628 vigente el derecho de acceso y rectificación está expresamente contemplado, y la supresión es materia de
   discusión jurídica. **No afirmo el alcance exacto de la 19.628 sin la norma a mano** — lo dejo como pregunta para
   Jurídico, no como conclusión. (Misma salvedad en el panel: `acreditar-edad-arcop.blade.php` presenta los «derechos
   ARCOP» como ejercibles hoy.)
3. **`docs/privacidad/decisiones-del-municipio.md`** (título: «Ley 21.719 — lo que el municipio tiene que decidir…») es el
   documento que reúne las cinco decisiones pendientes del municipio. Debería llevar en la cabecera la misma nota de
   vigencia (hoy no la tiene; solo dice «Fecha: 2026-08-25»), porque es el documento que Jurídica va a leer. No es un
   texto de sistema, pero es el de mayor consecuencia legal del repo.
4. **`docs/privacidad/decisiones-del-municipio.md` es de agosto**: si el municipio decide con la Ley 21.719 ya publicada
   (23-nov-2026), algunas de sus preguntas ya tienen respuesta parcial. No es de este carril.

---

## 6. Lo que NO hay que tocar

- **Comments de código**: 152 archivos en `app/` y 13 en `config/` mencionan «(Ley 21.719)» en comentarios, PHPDoc o
  descripciones de comandos artisan. No son afirmaciones legales al usuario; nombran el criterio con el que se escribió
  el código. **Recomendación: no tocarlos** (ruido y riesgo de romper anclas de test por texto). Si se quiere
  homogeneizar, el patrón es «(criterio de la Ley 21.719)».
- **Tests**: 97 archivos en `tests/` y 9 en `e2e/` mencionan la ley en comentarios y en nombres de `describe`/`it`.
  **No tocarlos.** Excepción: **ninguna**. Se verificó el único assert de texto legal:
  `tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php:168` asserta `toContain('Ley 21.719')` sobre
  `docs/ALERTAS-TECNICAS.md`; con el título propuesto sigue verde sin tocar el test.
- **Specs y planes históricos** (`docs/superpowers/specs/**`, `docs/superpowers/plans/**`): ~60 documentos con
  «(Ley 21.719)» en el título de sección. Salvo los dos con **fecha explícita** (§2.4), son documentos de diseño
  cerrados: se dejan como están. `docs/superpowers/plans/2026-09-15-nivelar-con-scaffold-fase1.md:3344`,
  `docs/superpowers/plans/2026-09-17-denuncia-en-react.md:4832` y
  `docs/superpowers/plans/2026-10-03-denuncia-responsiva-pwa.md:527, 867` copian el texto viejo del pie y del marco: son
  planes ya ejecutados, se dejan como registro de lo que se hizo.
- **`.superpowers/**`, `.ai/rules/**`, `.github/workflows/**`, `tools/**`, `demo/**` ( salvo el guion del cap. 20):
  menciones en comentarios y textos de proceso. No son leídos por el vecino.

---

## 7. Verificaciones que hay que hacer después de aplicar (no las hice: es tarea del agente que edita)

1. `php artisan test` (suite) — el cambio del pie y de los marcos no tiene asserts, pero conviene confirmarlo.
2. `npm run build` / `tsc --noEmit` — `Marco.tsx` es TypeScript: el texto nuevo es un `<p>` con saltos de línea, igual
   que hoy; no cambia la tipografía.
3. **E2E del pie**: `e2e/tests/publico-pie-preguntas-frecuentes.spec.ts` mide el alto de la caja del enlace del pie
   (mínimo 24 px). Si el pie crece, ese test y el layout a 390 px se revisan.
4. **WCAG 2.2 AA**: el pie más largo puede desbordar o tapar foco en móvil. Capturas en claro y oscuro.
5. **Tomar la captura 119** («pie del sitio público con el texto legal corregido») **después** de aplicar el cambio, y
   recién ahí cerrar el POR CONFIRMAR de `manual-seguridad-graneros.md:385` y el punto 7 de `PENDIENTES.md`.
6. Regenerar el PDF del manual (`informe-graneros`) si se recompila el `.md`.

---

## 8. Resumen para la aplicación

- **3 textos del vecino** (§2.1): `pie.blade.php:23`, `marco.blade.php:170`, `Marco.tsx:253`. Los dos de denuncia deben
  quedar idénticos. **Es lo único que el vecino lee.**
- **6 textos del panel** (§2.2): `IncidenteForm.php:389`, `TipoIncidenteForm.php:80`,
  `acreditar-edad-arcop.blade.php:4`, `mapa-operativo.blade.php:370`,
  `InterruptoresAdministrables.php:30`, `docs/ALERTAS-TECNICAS.md:85`.
- **3 citas del pie en las fuentes del manual** (§2.3): `catalogo-tareas.md:132`, `catalogo-tareas.json:60`,
  `roles/vecino.md:87-88`.
- **2 documentos con la fecha mala** (§2.4): `2026-09-21-marco-legal-grabacion-audio.md` (208-215, 217-223, 225-227) y
  `2026-10-01-mdm-isla-rootless-design.md:561`.
- **Manual e índice**: ya correctos. Solo queda cerrar el POR CONFIRMAR de la línea 385 y el punto 7 de `PENDIENTES.md`
  cuando el pie esté corregido, y corregir las fuentes de §2.3 para que la próxima compilación no devuelva el texto viejo.
- **No tocar**: `config/privacidad.php`, `VECINO_AVISO_CORREO`, comentarios de código, tests, specs históricas.
- **Dos textos de demo** (§2.5) quedan como opcionales.
