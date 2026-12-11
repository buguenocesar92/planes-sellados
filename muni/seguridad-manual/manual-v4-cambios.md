# Manual v4 — informe de cambios (correcciones por la verificación contra producción, 5 de diciembre de 2026)

**Origen:** `manual-v3-texto.md` (1.208 líneas, 13 capítulos + 5 anexos, 118 marcadores `[CAPTURA: …]`).
**Salida:** `manual-v4-texto.md` (1.229 líneas, mismos marcadores).
**Fuente de la verdad:** `../manual-verificacion-produccion-5dic.md` (cotejo del manual contra el sitio real, con navegador, el 5-12-2026) y sus evidencias en `../manual-verificacion-produccion-5dic-evidencia/`.
**Regla de trabajo:** los marcadores `[CAPTURA: …]` y sus leyendas no se tocan, **salvo la leyenda de la captura 26**, que describe una pantalla que ya no existe y que el encargo autoriza a corregir (queda §2, cambio 15).

Se aplicaron **20 cambios**: 11 correcciones de texto, 8 bloques nuevos (7 notas y 1 paso nuevo) y 1 leyenda de captura corregida.

---

## 0. Aviso de nombre de archivo (colisión con el informe anterior)

`manual-v4-cambios.md` **ya existía**: era el informe del pase a la app de terreno 1.3.13 (5 de diciembre), aplicado dentro de `manual-v3-texto.md`. Para no perderlo, se copió **sin modificar** a `manual-v4-cambios-1.3.13.md` (md5 `95e180779052e0e9f5a3813a7cb3de0c`) y este archivo pasó a contener el informe nuevo, el que corresponde a `manual-v4-texto.md`.

Si César prefiere que la numeración siga la del pase anterior (v4 = 1.3.13), basta con renombrar: `manual-v4-cambios.md` → `manual-v5-cambios.md` y `manual-v4-texto.md` → `manual-v5-texto.md`. No se tocó ningún otro archivo del directorio salvo esa copia de seguridad.

---

## 1. Cambios aplicados

| # | Sección | Antes | Después | Por qué | Evidencia |
|---|---|---|---|---|---|
| 1 | 1.2 (tabla de superficies) | «Sitio público \| Vecino, sin cuenta \| Números de emergencia, denuncia ciudadana, consulta del aviso.» | «… y consulta del aviso (a la consulta se llega desde la pantalla de denuncia o por dirección web; ver 5.1).» | La tabla no decía cómo se llegaba a la consulta; la portada no ofrece ese acceso. | Verificación, cotejo #16 |
| 2 | 2.2 (nota nueva tras la captura 1) | — (no existía) | Nota que avisa que la página `/instalar` es del catálogo municipal, de otro sistema, y que su pie sigue con el texto legal viejo de la Ley 21.719; la imagen de la captura 1 muestra ese pie. | La primera imagen del manual mostraba un pie que afirma una ley que recién rige en 2027. | Cotejo #15; evidencia `catalogo-pie-ley-21719-viejo.png` |
| 3 | 3.1 (nota de la versión) | «La versión publicada es la **1.3.13** … un teléfono que quedó en una versión anterior (1.3.11 o 1.3.12) ve el aviso …» | Se agrega: «**La 1.3.13 no es obligatoria.** El servidor la entrega marcada como «se puede omitir»: **no rechaza los APK viejos** …». | El manual no decía que la versión fuera obligatoria, pero tampoco lo negaba: con el dato del servidor, la Dirección podía suponer que el parque de teléfonos se actualizó solo. | Cotejo #14 (`obligatoria: false`, `confirmacion: "si-se-puede-omitir"`, `version_code` 10313) |
| 4 | 3.2 (nota nueva tras la captura 13) | — (no existía) | «Al 5 de diciembre de 2026 ninguna versión publicada es obligatoria: la 1.3.13 se puede omitir y el servidor no rechaza los APK viejos (ver 3.1).» | El paso 3.2 anuncia el aviso «Obligatoria…», que hoy no se muestra; sin nota, el lector deduce que es obligatorio. | Cotejo #14 |
| 5 | 5.1 (paso 3) | «Elige «Denunciar un hecho», «Consulta tu aviso con tu código de seguimiento» o «Abrir la app del vecino» (si está encendida).» | «Elige «Denunciar un hecho» o «Cómo funciona». La portada no tiene ningún acceso a la consulta del aviso: se llega desde el panel lateral de la pantalla de denuncia («Ver en qué va mi aviso») o escribiendo la dirección web `…/consultar` (ver 5.4). Tampoco aparece «Abrir la app del vecino» mientras su interruptor siga apagado (ver 1.4).» | En los 13 enlaces de la portada no hay ninguno a la consulta; el texto prometía un botón que no existe. | Cotejo #16 |
| 6 | 5.1 (nota nueva) | — (no existía) | «**Tema de color.** El sitio público se muestra **solo en tema claro** … La zona de acceso de funcionarios (`/login`) sí tiene el conmutador de tema; el modo oscuro existe en el panel, no en la landing.» | El manual no prometía modo oscuro, pero tampoco decía que no lo hubiera: el texto queda ahora con el estado real, que es lo que el lector necesita para no buscar un conmutador inexistente. | Cotejo #5 (0 reglas `prefers-color-scheme` en la landing; `/login` sí lo tiene) |
| 7 | 5.1 (nota nueva) | — (no existía) | «**Pendiente (5 de diciembre de 2026).** En la portada no hay ningún enlace a la consulta del aviso … La Dirección tiene que decidir si se publica en la portada un acceso «Consulta tu aviso con tu código de seguimiento» …» | Deja constancia de la decisión que falta, sin inventar que la pantalla esté tomada. | Cotejo #16 |
| 8 | 5.2 (paso 4) | «En «¿Cuándo ocurrió?» indica la fecha y la hora.» | «… marca «Está pasando ahora», «Hoy, más temprano» u «Otro día». Si elegiste «Otro día», escribe la fecha en «¿Qué día? (solo si fue otro día)». El formulario **no pide la hora**.» | En pantalla hay tres opciones y una fecha; no hay ningún campo de hora. | Cotejo #18 |
| 9 | 5.2 (paso 5) | «Escribe la dirección o pon el pin en el mapa.» | «Escribe la dirección en «Dirección o referencia», cuya pista dice «Calle y número, o una referencia cercana». El formulario **no tiene mapa**: la dirección es texto libre.» | `/denuncia` no carga el JavaScript de la aplicación y no hay mapa en ninguna variante. | Cotejo #17 |
| 10 | 5.2 (paso 6, nuevo) | — (no existía) | «Si quieres adjuntar imágenes, usa el campo «Fotos del hecho (opcional, hasta 3, 8 MB cada una)». El sistema avisa «Les quitamos los datos de ubicación del archivo».» | El manual omitía un campo que sí existe y que el vecino ve. | Cotejo #21 |
| 11 | 5.2 (paso 7) | «Completa «Tu RUT», «Tu teléfono» y «Tu correo». …casilla «Avísame por correo cuando la central revise mi aviso, cuando una patrulla vaya en camino y cuando se cierre.»» | «… y «Tu correo» (el correo es opcional) … Debajo dice: «Solo el folio y el estado, nunca el relato. Puedes darte de baja desde cualquiera de esos correos.»» | El rótulo real del correo es «Tu correo (opcional)» y la casilla tiene un añadido que el manual no recogía. | Cotejos #19 y #20 |
| 12 | 5.2 («Si algo falla») | Lista de cinco literales («Elige el tipo de hecho…», «Escribe tu RUT.», «Revisa tu RUT…», «La ubicación está fuera de la comuna de Graneros.», «Recibimos varios avisos desde tu conexión…»), sin más explicación. | Se explica primero que el formulario tiene **validación del navegador** y que hoy el vecino ve los mensajes nativos, en inglés («Please fill out this field»); los cinco literales quedan identificados como **los del servidor**, que solo se ven cuando el navegador no los intercepta. | En el flujo normal el vecino nunca ve esos literales: el navegador bloquea el envío. El manual describía el camino excepcional como si fuera el habitual. | Cotejo #22 y tabla «No verificado» del informe |
| 13 | 5.2 (nota nueva) | — (no existía) | «**Pendiente de decisión (5 de diciembre de 2026).** Mientras el formulario valide en el navegador, el vecino ve los mensajes nativos, en inglés. Si la Dirección quiere que todos los mensajes del formulario se lean en español, hay que quitar la validación del navegador (`required`) o desactivarla (`novalidate`) …» | Deja la decisión escrita donde le toca al lector, sin prometer un cambio de código. | Cotejo #22, pendiente 3 del veredicto |
| 14 | 5.2 («Sin JavaScript o con mala conexión») | «El formulario también funciona en una versión sin mapa, y entrega el mismo «Aviso recibido» con comprobante imprimible.» | «El formulario es un formulario de servidor: no necesita JavaScript para enviarse y entrega el mismo «Aviso recibido» con comprobante imprimible.» | La «versión sin mapa» no existe: no hay mapa en ninguna variante. | Cotejo #17 |
| 15 | 5.2 (**leyenda de la captura 26**) | «[CAPTURA: captura-26.webp — mapa de la denuncia con el pin puesto]» | «[CAPTURA: captura-26.webp — PENDIENTE DE REHACER: la imagen anterior mostraba un mapa con el pin puesto, mapa que el formulario ya no tiene; debe reemplazarse por el campo «Dirección o referencia» de la denuncia]» | **Única excepción autorizada.** La imagen no puede existir tal como se describía: no hay mapa en el formulario. Se conserva el nombre de archivo y se marca como pendiente de rehacer, porque rehacer la imagen exige capturar la pantalla nueva. | Cotejo #17 («la captura 26 no puede existir tal como está descrita») |
| 16 | 5.4 (paso 1) | «Toca «Consulta tu aviso».» | «Abre la consulta: desde el panel lateral de la pantalla de denuncia, en «Ver en qué va mi aviso», o escribiendo la dirección web `…/consultar`. **En la portada no hay ningún enlace a la consulta** (ver 5.1).» | Único punto de entrada real a `/consultar`. | Cotejo #16 |
| 17 | 5.4 (paso 2) | «… aparecen en tu comprobante**;** si tu código tiene 10, también sirve.» | «… aparecen en tu comprobante**. Si** tu código tiene 10, también sirve.» | En pantalla el punto cierra la frase. El manual dice (L12) que los textos se escriben «tal cual». | Cotejo #7; evidencia `consultar-codigo.png` |
| 18 | 5.4 («El sistema confirma») | «Al pie dice «Solo mostramos el estado del aviso.» con el teléfono de Seguridad Municipal (1511 por defecto).» | «Al pie de la pantalla dice «Solo mostramos el estado del aviso. Si necesitas hablar con alguien, llama a Seguridad Municipal al 1511.»» | Literal exacto del pie, transcrito como lo que el vecino lee. | Cotejo #10; evidencia `consultar-codigo.png` |
| 19 | 5.5 (nota nueva) | — (no existía) | «**Estas dos pantallas no llevan texto legal.** La consulta (`…/consultar`) y la recuperación (`…/consultar/recuperar`) no muestran pie ni mencionan la Ley 19.628 o la Ley 21.719, y esta segunda pide el RUT del vecino …» | La segunda pantalla trata un dato personal sin el aviso de finalidad. | «Observación que no está en el encargo pero conviene decidir» del informe de verificación |
| 20 | 13.3 (nota nueva) | — (no existía) | «**Dos superficies pendientes.** (1) Las pantallas de consulta … (2) El pie del **catálogo de apps municipales** … sigue con el texto viejo: «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide» … La imagen de la captura 1 de este manual muestra ese pie (ver 2.2).» | §13.3 es donde el lector busca el estado del marco legal de toda la superficie pública: ahí quedaban fuera dos pantallas. | Cotejo #15 y la misma observación del informe |

---

## 2. Lo que se marcó y **no** se cambió

| Sección | Qué dice | Por qué no se tocó |
|---|---|---|
| 6.5 (modal «Registrar incidente» de la sala) | «Si prefieres, toca «Marcar en el mapa»» y el error «… marca el punto en el mapa». | **Aquí sí hay mapa**: es el modal de la sala, no el formulario público del vecino. La verificación se refiere solo a `/denuncia`. No se cambió. |
| 6.7 («Pantalla oscura») | «el botón dice «Noche (bajo brillo) activada» o «Noche (bajo brillo) apagada».» | Es el modo de **brillo bajo** de la sala, no un tema de color. No es la landing y no afirma modo oscuro del sitio: no se cambió. |
| 5.2 («El sistema confirma») | «Aviso recibido», «Tu número de folio», el código de seguimiento, su enlace, el QR y el comprobante imprimible. | **No verificado**, no refutado: comprobarlo exige enviar una denuncia real, que escribe en la base de producción y que la verificación no hizo a propósito. No se marcó como falso ni se cambió; sigue siendo lo que muestra la demostración. |
| 5.4 (resultado de la consulta) | «Aviso 2026-000123», «Qué ha pasado con tu aviso». | Ídem: requiere un código de seguimiento válido. No verificado, no cambiado. |
| 5.5 («Solo para denuncias anteriores al …. Disponible hasta el …») | Con puntos suspensivos. | En pantalla aparecen fechas concretas (05/12/2026 → 05/03/2027) que dependen de la fecha de despliegue; con puntos suspensivos el texto sirve para cualquier versión. Se dejó tal cual. |
| 5.1 y 13.3 (pies legales del sitio y de la denuncia) | Transcripción literal del pie del sitio y del pie del formulario. | **Coinciden byte a byte** con producción. No se tocaron. |
| 5.4, 5.5, 1.4, 4.1, 4.2, 5.1 (consulta, código de 12 caracteres, mensaje de error, preguntas frecuentes, acceso) | Textos citados | El informe los verificó como **idénticos** en producción. No se tocaron. |
| Corrección 6 (tema oscuro) | — | El manual **nunca afirmó** que el sitio tuviera modo oscuro: no había texto falso que corregir. Se añadió la nota del cambio 6, que documenta el estado real (landing solo en claro; `/login` con conmutador). |

---

## 3. Verificación

**Los 118 marcadores `[CAPTURA: …]` están intactos y en el mismo orden.** Hay 119 ocurrencias en total: la de más es la de la advertencia de la convención (línea 7), que usa el marcador como ejemplo.

```
$ grep -c '^\[CAPTURA:' manual-v3-texto.md   →  118
$ grep -c '^\[CAPTURA:' manual-v4-texto.md   →  118
$ grep -o '\[CAPTURA:[^]]*\]' manual-v3-texto.md | wc -l   →  119
$ grep -o '\[CAPTURA:[^]]*\]' manual-v4-texto.md | wc -l   →  119
```

Lista de marcadores, v3 contra v4: **una sola diferencia**, la leyenda de la captura 26 (autorizada):

```
$ diff <(grep -o '\[CAPTURA:[^]]*\]' manual-v3-texto.md) \
       <(grep -o '\[CAPTURA:[^]]*\]' manual-v4-texto.md)
28c28
< [CAPTURA: captura-26.webp — mapa de la denuncia con el pin puesto]
---
> [CAPTURA: captura-26.webp — PENDIENTE DE REHACER: la imagen anterior mostraba un mapa con el pin puesto, mapa que el formulario ya no tiene; debe reemplazarse por el campo «Dirección o referencia» de la denuncia]
```

Nombres de archivo y orden, idénticos:

```
$ diff <(grep -o '\[CAPTURA: capture-[0-9]*' manual-v3-texto.md) \
       <(grep -o '\[CAPTURA: capture-[0-9]*' manual-v4-texto.md)   →  sin diferencias
```

El texto fuera de los marcadores cambió en los 20 puntos de la tabla de la §1; el `diff -u` entre v3 y v4 sale en 11 hunks, que agrupan esos 20 puntos.

```
$ diff -u manual-v3-texto.md manual-v4-texto.md | grep -c '^@@'   →  11
```

---

## 4. Pendientes que quedan abiertos (no resueltos por este manual)

1. **Acceso a la consulta en la portada**: publicar un enlace «Consulta tu aviso con tu código de seguimiento» o mantener el estado actual. Hoy el vecino entra por el panel lateral de la pantalla de denuncia o por la dirección web.
2. **Mensajes del formulario en español**: hoy el vecino ve los del navegador, en inglés. Decidir si se quita o desactiva la validación del navegador (`required` / `novalidate`) para mostrar los literales del servidor.
3. **Pie del catálogo de apps municipales** (`dispositivos.municipalidadgraneros.cl/instalar`): sigue con el texto viejo de la Ley 21.719. Es otro sistema y hay que corregirlo allá; mientras tanto, la nota del cambio 2 lo declara en el propio manual.
4. **Texto legal en `/consultar` y `/consultar/recuperar`**: no llevan pie, y la segunda pide el RUT del vecino.
5. **Captura 26**: rehacerla con el campo «Dirección o referencia».
6. **Mapa y hora en el formulario**: decidir si se implementan o si el formulario se queda así (texto libre y sin hora).
7. **Verificación de la confirmación de la denuncia y de la página de resultado de la consulta**: exige una denuncia real o un código válido; la verificación del 5 de diciembre no lo hizo a propósito (solo lectura). Requiere autorización de César.

---

## 5. Resumen en una línea

El manual v4 deja de prometer tres cosas que en producción no existen (el acceso a la consulta desde la portada, el mapa de la denuncia y la hora del hecho), describe lo que el vecino ve de verdad (validación del navegador en inglés, el campo de fotos, la dirección como texto libre), y declara pendientes —con su evidencia— el pie legal del catálogo municipal, la falta de texto legal en las pantallas de consulta y la obligatoriedad de la versión 1.3.13, que **no** es obligatoria.
