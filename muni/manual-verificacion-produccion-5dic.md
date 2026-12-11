# Verificación del manual v3 contra producción — 5 de diciembre de 2026

Manual verificado: `/home/cesar/Dev/reports/muni/seguridad-manual/manual-v3-texto.md`
Sistemas navegados (producción, sin autenticación):

| URL | Verificado |
|---|---|
| `https://seguridad.municipalidadgraneros.cl/` | sí |
| `https://seguridad.municipalidadgraneros.cl/denuncia` | sí |
| `https://seguridad.municipalidadgraneros.cl/denuncia/emergencia` | sí |
| `https://seguridad.municipalidadgraneros.cl/consultar` | sí |
| `https://seguridad.municipalidadgraneros.cl/consultar/recuperar` | sí |
| `https://seguridad.municipalidadgraneros.cl/preguntas-frecuentes` | sí |
| `https://seguridad.municipalidadgraneros.cl/login` | sí |
| `https://seguridad.municipalidadgraneros.cl/api/terreno/version` | sí (API) |
| `https://dispositivos.municipalidadgraneros.cl/instalar` | sí |

Capturas de evidencia: `/home/cesar/Dev/reports/muni/manual-verificacion-produccion-5dic-evidencia/`
(`pie-movil-390.png`, `pie-escritorio-1440.png`, `consultar-codigo.png`, `catalogo-pie-ley-21719-viejo.png`)

Solo lectura: no se envió ninguna denuncia ni se forzó ninguna autenticación. El único POST fue la
búsqueda de un código inexistente en `/consultar` (no escribe nada) y el intento de enviar el
formulario de denuncia **vacío**, que el navegador bloqueó por validación HTML5 antes de llegar
al servidor (no se creó ningún registro).

---

## 1. Tabla de cotejo

| # | Qué afirma el manual (línea) | Qué se ve en producción | ¿Coincide? | Acción si no |
|---|---|---|---|---|
| 1 | L454: el pie del sitio dice «Los datos personales que se entregan en este sistema se tratan conforme a la Ley 19.628, solo para el aviso que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.» | `footer` de `/` — texto **idéntico byte a byte** (comparación exacta programática: `coincidencia EXACTA: True`) | **Sí** | — |
| 2 | L455: el pie del formulario de denuncia dice «Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 19.628 sobre protección de datos personales. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.» | `footer` de `/denuncia` — texto **idéntico byte a byte** (`coincidencia EXACTA: True`) | **Sí** | — |
| 3 | El pie no desborda en móvil 390 px (punto del encargo) | 390×844: `scrollWidth = clientWidth = 390`, sin scroll horizontal; ningún elemento del pie fuera del viewport (el único `-9999 px` es el enlace «Saltar al contenido») | **Sí** | — |
| 4 | El pie no desborda en escritorio (punto del encargo) | 1440×900: `scrollWidth = clientWidth = 1440`, sin scroll horizontal, ningún elemento fuera | **Sí** | — |
| 5 | «la landing pública quizá no tenga tema oscuro» (punto del encargo) | **La landing NO tiene tema oscuro.** El CSS de producción `/build/assets/sitio-DVxWzjGc.css` tiene **0 reglas** `prefers-color-scheme`; con `prefers-color-scheme: dark` emulado los colores no cambian (body `rgb(247,248,249)` / texto `rgb(22,30,34)` / pie `#fff`). La zona de acceso `/login` **sí** tiene conmutador «Tema claro»: el modo oscuro existe en el panel, no en la landing. | **Anotado** | Si el manual promete modo oscuro en el sitio público, es falso; si no lo promete, no hay que hacer nada. La landing debería documentar que es solo claro. |
| 6 | L513: la consulta pública pide **solo el código de seguimiento** de 12 caracteres; «el formulario ya no pide el folio ni el RUT» | `/consultar` tiene **un solo campo**: «Código de seguimiento», placeholder `ABCD-EFGH-JKMN`. Sin campo de folio, sin campo de RUT | **Sí** | — |
| 7 | L518: «Son 12 letras y números que aparecen en tu comprobante; si tu código tiene 10, también sirve.» | «Son 12 letras y números que aparecen en tu comprobante. Si tu código tiene 10, también sirve.» | **Sí**, salvo el signo de puntuación (`;` en el manual vs `.` en pantalla) | Crítico de forma: el manual (L12) dice que los textos se escriben «tal cual». Ajustar el manual a punto, o al revés. |
| 8 | L523: «No encontramos un aviso con ese código. Revisa que esté bien escrito.» | Consulté `ZZZZ-ZZZZ-ZZZZ`: el `<h1>` de la respuesta es **exactamente** ese texto | **Sí** | — |
| 9 | L521: el sistema muestra «Consultando tu aviso…» | La cadena está presente en el HTML servido por `/consultar` | **Sí** | — |
| 10 | L521: al pie dice «Solo mostrando el estado del aviso.» con el teléfono de Seguridad Municipal | «Solo mostramos el estado del aviso. Si necesitas hablar con alguien, llama a Seguridad Municipal al 1511.» (tel. 1511 en `tel:1511`) | **Sí** | — |
| 11 | L539: en la consulta, «¿Tu denuncia es anterior y no tienes código?» → «Recupera tu código de seguimiento»; el enlace dice «Recupéralo con tu RUT y el folio de tu aviso» | `/consultar` muestra la pregunta y el enlace **«Recupéralo con tu RUT y el folio de tu aviso»** → `/consultar/recuperar`, cuyo `<h1>` es **«Recupera tu código de seguimiento»** | **Sí** | — |
| 12 | L540-542: pantalla de recuperación pide Folio y RUT, botón «Recuperar mi código», texto «Solo para denuncias anteriores al …. Disponible hasta el …» | `/consultar/recuperar`: campos `Folio` (`2026-000123`) y `Tu RUT` (`12.345.678-5`), botón «Recuperar mi código», texto «Solo para denuncias anteriores al **05/12/2026**. Disponible hasta el **05/03/2027**.» | **Sí** | — |
| 13 | L142, 253, 304, 312, 318: la app de terreno vigente es la **1.3.13** | `/api/terreno/version` → `"version_code": 10313, "version_name": "1.3.13"` | **Sí** | — |
| 14 | L251: «Si la versión es obligatoria: “Obligatoria: la central dejará de aceptar la versión que tienes.”» (el manual no afirma que la 1.3.13 lo sea) | `"obligatoria": false`, `"confirmacion": "si-se-puede-omitir"` → **el servidor NO rechaza los APK viejos**; un teléfono en 1.3.11/1.3.12 la puede omitir | **Sí** | Ninguna. Aclarar en el manual que la 1.3.13 **no** es obligatoria, para que la Dirección no asuma que el parque de telefonos se actualizó. |
| 15 | L121 (captura 1 del manual: página «Instalar la app de terreno») y L1128: «Los textos del sitio público que mencionan la Ley 21.719 ya están corregidos» | El pie de `dispositivos.municipalidadgraneros.cl/instalar` dice **«Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.»** — texto **viejo**: no menciona la 19.628 ni la fecha 15-10-2027. Es el pie que aparece en la captura 1 del manual. | **NO** | **Pendiente.** Corregir el pie del catálogo municipal al mismo texto de la Ley 19.628 + preparación para la 21.719, o declarar en el manual que ese sistema es ajeno y va aparte (hoy el manual sólo dice en L142 que «la página `/instalar` es del sistema de dispositivos, no de este sistema», lo que no exime la contradicción visual de la captura 1). |
| 16 | L445 (5.1 paso 3): en la portada se elige «Denunciar un hecho», «Consulta tu aviso con tu código de seguimiento» o «Abrir la app del vecino» | Los **13 enlaces** de la portada son: Saltar al contenido, Municipalidad de Graneros, Ir al sitio municipal, Denunciar, Acceso funcionarios, Denunciar un hecho, Cómo funciona, 133, 132, 131, 1511, «¿No sabes a quién llamar? Revisa las preguntas frecuentes», Preguntas frecuentes, Acceso funcionarios. **No existe ningún acceso a la consulta.** (La app del vecino sí falta, y eso es correcto: interruptor apagado, L95.) | **NO** | **Pendiente (2 opciones).** (a) Publicar en la portada un acceso «Consulta tu aviso con tu código de seguimiento» → `/consultar`; (b) corregir el manual en 5.1 paso 3, en 5.4 paso 1 («Toca “Consulta tu aviso”») y en la tabla de superficies (L58). Hoy la consulta sólo se alcanza desde el panel lateral de `/denuncia` («Ver en qué va mi aviso») o escribiendo la URL. |
| 17 | L465 (5.2 paso 5): «Escribe la dirección **o pon el pin en el mapa**» + L471 («funciona en una versión sin mapa») + captura 26 «mapa de la denuncia con el pin puesto» | `/denuncia` **no carga ningún JavaScript de la aplicación** (el único `<script>` es el deofuscador de correos de Cloudflare); no hay Leaflet, ni Mapbox, ni iframe de mapa. La dirección es un campo de texto «Dirección o referencia» (placeholder «Calle y número, o una referencia cercana»). **No hay mapa en ninguna variante.** | **NO** | **Pendiente.** Decidir: implementar el mapa o reescribir 5.2 (quitar el paso 5, cambiar la nota de «versión sin mapa» por «el formulario no tiene mapa») y retirar/regenerar la captura 26. |
| 18 | L464 (5.2 paso 4): «En «¿Cuándo ocurrió?» indica la fecha **y la hora**» | Tres radios: «Está pasando ahora» / «Hoy, más temprano» / «Otro día», más un `date` «¿Qué día? (solo si fue otro día)». **No hay campo de hora.** | **NO** | Corregir el manual (quitar «y la hora» o indicar cómo se marca la hora). |
| 19 | L466 (5.2 paso 6): pide «Tu RUT», «Tu teléfono» y «Tu correo» | Presentes y con esos rótulos exactos; el correo es «Tu correo (opcional)» | **Sí** (el manual no dice que el correo sea obligatorio; L466 dice «marca la casilla» para el aviso por correo) | Ninguna. |
| 20 | L466 (5.2): casilla «Avísame por correo cuando la central revise mi aviso, cuando una patrulla vaya en camino y cuando se cierre.» | La casilla existe con ese texto **más** un añadido: «Solo el folio y el estado, nunca el relato. Puedes darte de baja desde cualquiera de esos correos.» | **Sí** (el manual cita el texto parcial) | Opcional: el manual podría citar la casilla completa, que es más tranquilizadora para el vecino. |
| 21 | L466-469 (5.2): no menciona fotos en el formulario | Existe un campo extra: **«Fotos del hecho (opcional, hasta 3, 8 MB cada una)»** con aviso «Les quitamos los datos de ubicación del archivo» | **No (el manual omite un campo que sí existe)** | Agregar el paso al manual 5.2. |
| 22 | L477-481 (5.2 «Si algo falla»): «Elige el tipo de hecho para poder registrar tu aviso.», «Escribe tu RUT.», «Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-5.», «La ubicación está fuera de la comuna de Graneros.», «Recibimos varios avisos desde tu conexión…» | El formulario tiene **validación HTML5 del navegador** (`required` en tipo de hecho, descripción `minlength=10`, dirección, RUT, teléfono y radio de cuándo). Al enviarlo vacío el navegador **bloquea el envío**: no llega al servidor y no se muestra ninguno de esos mensajes; el vecino ve los mensajes nativos del navegador («Please fill out this field»), que **no están en español**. Los literales del manual son los del **servidor** (solo visibles con JS deshabilitado o POST directo). | **No verificable / discrepancia de experiencia** | Confirmar con el municipio qué mensaje ve realmente el vecino y alinear el manual. Si el objetivo es que el vecino lea mensajes en español, conviene quitar el `required` HTML5 o aplicar `novalidate` y mostrar los mensajes del servidor. **No verificado** en producción (no se pudo forzar el envío vacío por el bloqueo del navegador y no conviene enviar una denuncia real). |
| 23 | L473 (5.2 «El sistema confirma»): «Aviso recibido», «Recibimos tu aviso. La central lo va a revisar y, si corresponde, despacha una patrulla.», «Tu número de folio», estado «Recibido. La central lo está revisando.» + código, enlace y QR; L497-505 (5.3) comprobante imprimible | **NO VERIFICADO**: exige enviar una denuncia real, que escribe en la base de producción. No lo hice (instrucción de solo lectura). | **No verificado** | Verificar con una denuncia de prueba autorizada por César, en un entorno de pruebas o con un aviso real de la Dirección. |
| 24 | L521 (5.4): el resultado muestra «Aviso 2026-000123» con el estado en palabras y «Qué ha pasado con tu aviso» | La cadena «Qué ha pasado con tu aviso» **no está** en el HTML servido por `/consultar` (se renderiza en la vista de resultado tras una consulta válida) | **No verificado** | Verificar con un código real. |
| 25 | L448 (5.1): la página de preguntas frecuentes lleva un aviso «Borrador» que dice que está pendiente de revisión por la Dirección de Seguridad Pública y que lo marcado «[POR CONFIRMAR]» todavía no está validado y puede cambiar | `/preguntas-frecuentes` muestra el bloque **«Borrador»**: «Esta página está pendiente de revisión por la Dirección de Seguridad Pública. Los teléfonos de emergencia son los mismos que ya usa el resto del sitio; lo marcado como [POR CONFIRMAR] todavía no está validado y puede cambiar.» | **Sí** | Ninguna. |
| 26 | L377 (4.1): la pantalla de ingreso se titula «Acceso al sistema»; L401: botón «¿Olvidaste tu contraseña?» | `/login`: `<h1>` = «Acceso al sistema», enlace «¿Olvidaste tu contraseña?» | **Sí** | Ninguna. |
| 27 | L439 (5.1): la portada muestra los números 133, 132, 131 y 1511 | La portada muestra 133 (Carabineros), 132 (Bomberos), 131 (Ambulancia/SAMU), 1511 (Seguridad Municipal) | **Sí** | Ninguna. |
| 28 | L95: la app del vecino (`pwa-del-vecino`) está apagada y `denuncia-en-react` está apagada | **Consistente con la observación pública:** no hay manifest web (`/manifest.webmanifest` y `/manifest.json` → 404), `/app` → 404, y la portada no enlaza «Abrir la app del vecino»; `/denuncia` muestra el formulario clásico de servidor (select «¿Qué está pasando?»), no la versión nueva | **Sí (por observación externa)** | El estado real de los interruptores vive en el panel, que exige autenticación: **no verificado**. Confirmarlo en «Interruptores del sistema». |

---

## 2. Lo que el manual describe y en producción NO existe (o al revés)

### Discrepancias que hay que corregir (5)

1. **Falta el acceso a la consulta en la portada.** El manual dice (5.1 paso 3, 5.4 paso 1) que el vecino
   «elige» «Consulta tu aviso con tu código de seguimiento» desde la portada. En producción ese botón
   **no existe** en ninguna parte de la portada. La consulta es alcanzable, pero sólo desde el panel
   lateral de la pantalla de denuncia («Ver en qué va mi aviso») o por URL directa. Para un manual
   dirigido al vecino, esto es un agujero de navegación.
2. **El formulario de denuncia no tiene mapa.** El manual (5.2 paso 5, la nota de «sin JavaScript» y la
   captura 26) supone un mapa con pin. En producción la página no carga JavaScript de la aplicación y
   no hay mapa en ninguna variante: la dirección es texto libre. La captura 26 no puede existir tal como
   está descrita.
3. **El formulario de denuncia no pide hora.** El manual (5.2 paso 4) dice «indica la fecha y la hora»;
   la pantalla sólo ofrece ahora / hoy más temprano / otro día + fecha.
4. **El formulario de denuncia tiene un campo de fotos que el manual no describe** («Fotos del hecho
   (opcional, hasta 3, 8 MB cada una)»).
5. **Los mensajes de error que el manual cita no son los que ve el vecino** en el flujo normal: el
   navegador los bloquea con validación HTML5 en inglés. Es el punto con más impacto en la
   experiencia del vecino (L477-481) y el menos claro de los cinco.

### Pendiente de un sistema ajeno (1)

6. **El pie del catálogo de apps municipales sigue con el texto legal viejo**: «…se tratan según la Ley
   21.719, solo para el trámite que los pide». La Ley 21.719 no está en vigor hasta el 15-10-2027, así
   que el texto es incorrecto hoy. Es un sistema distinto (catálogo de dispositivos), pero es
   precisamente el pie que se ve en la **captura 1 del manual** (L121), de modo que el manual
   muestra, en su primera imagen, el texto que dice haber corregido.

### Lo que el manual describe y SÍ existe (confirmado en producción)

- Pie legal nuevo del sitio y del formulario de denuncia, **idénticos byte a byte** al manual (L454-455).
- Consulta pública con **sólo** el código de seguimiento de 12 caracteres, sin folio ni RUT (L513).
- Mensaje de error exacto «No encontramos un aviso con ese código. Revisa que esté bien escrito.» (L523).
- Texto «Consultando tu aviso…» (L521) y el bloque «Solo mostramos el estado del aviso… 1511».
- Pantalla de recuperación de código con Folio + RUT y la ventana «Solo para denuncias anteriores al
  05/12/2026. Disponible hasta el 05/03/2027.» (L542).
- Versión de la app de terreno **1.3.13 (10313)** servida por el servidor, **no obligatoria**
  (`obligatoria: false`, `confirmacion: "si-se-puede-omitir"`): el servidor **no** rechaza los APK viejos.
- Aviso «Borrador» en las preguntas frecuentes (L448).
- «Acceso al sistema» y «¿Olvidaste tu contraseña?» en `/login` (L377, L401).
- Números 133/132/131/1511 en la portada (L439).

### No verificado (requiere autenticación o escritura)

| Ítem | Por qué |
|---|---|
| Estado real de los interruptores `pwa-del-vecino` y `denuncia-en-react` (L95) | Sólo se ven en el panel «Interruptores del sistema», con sesión de administrador. La evidencia pública es consistente, pero no es el interruptor real. |
| Pantallas de sala, panel, app de terreno, ARCOP,.reportes, salud del sistema, interrupts (secciones 6, 9, 10, 11) | Exigen autenticación. No se forzaron. |
| «Aviso recibido», folio, código de seguimiento, QR, enlace y comprobante imprimible (5.2, 5.3) | Requieren enviar una denuncia real: escribe en la base de producción. |
| Página de resultado de la consulta («Aviso 2026-000123», «Qué ha pasado con tu aviso», «¿Conseguiste un dato más?») | Requiere un código de seguimiento válido. |
| Validación del servidor del formulario de denuncia (mensajes «Elige el tipo de hecho…», «Revisa tu RUT…», «La ubicación está fuera de la comuna…», «Recibimos varios avisos desde tu conexión…») | Bloqueada por la validación HTML5 del navegador; se verían con JS deshabilitado o POST directo. |
| Texto de la conclusión del aviso en React (`denuncia-en-react`) | Interruptor apagado: no aplica hoy. |

### Observación que no está en el encargo pero conviene decidir

**Las páginas de consulta no llevan texto legal.** `/consultar` y `/consultar/recuperar` no tienen pie
y no mencionan ni la Ley 19.628 ni la Ley 21.719, aunque la segunda pide el RUT del vecino. El manual
(13.3, L1128) sólo afirma que están corregidos «el pie del sitio y el pie del formulario de denuncia»,
así que no es una contradicción con el manual, pero deja una pantalla que trata un dato personal
(RUT) sin el aviso de finalidad. Si el municipio quiere que el marco legal cubra toda la superficie
pública, esa es la pantalla que falta.

---

## 3. Veredicto

El **núcleo legal que el manual promete está correcto y verificado en producción**: el pie del sitio y
el del formulario de denuncia dicen exactamente, byte a byte, lo que el manual transcribe; la consulta
pide sólo el código de seguimiento; el mensaje de error es el literal; y la app de terreno que sirve
el servidor es la 1.3.13.

Lo que queda es de dos clases. **Una forma pendiente de decidir** (¿se agrega el acceso a la consulta
en la portada, se implementa el mapa, se pide la hora, se documentan las fotos?) y **un texto legal
que sigue viejo en otro sistema** (el pie del catálogo de dispositivos, que es la imagen de apertura
del manual). Nada de esto invalida el manual, pero la captura 1 muestra un pie con la Ley 21.719 como
si rigiera, en el mismo documento que explica que todavía no rige.

Pendientes en orden de urgencia:

1. Pie del catálogo `dispositivos.municipalidadgraneros.cl` — corregir el texto de la Ley 21.719.
2. Acceso a la consulta desde la portada — o corregir el manual.
3. Mensajes de validación en español del formulario de denuncia (hoy el vecino ve los nativos del navegador, en inglés).
4. Mapa y hora del formulario — decidir e ajustar manual y capturas en el mismo movimiento.
5. Verificación con código y folio reales de la confirmación de denuncia, el QR y el comprobante imprimible.
