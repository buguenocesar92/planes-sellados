# Manual v2 — informe de cambios

> **Qué es este archivo.** El registro de todo lo que se cambió en
> `/home/cesar/Dev/reports/muni/seguridad-manual/manual-v2-texto.md` (copia de trabajo del manual, con el texto
> actualizado). El original `manual-seguridad-graneros.md` **no se tocó**: otro agente está ahí reemplazando los
> marcadores de captura.
>
> **Fecha:** 5 de diciembre de 2026.
> **Base:** `novedades-5dic.md`, `por-confirmar-resueltos.md`, `textos-ley-5dic.md`, `catalogo-revision-5dic.md` y las
> correcciones de fondo verificadas que llegaron con el encargo.
> **Estado:** 62 bloques de texto reemplazados. Los 119 marcadores `[CAPTURA: …]` quedaron **idénticos, carácter por
> carácter**, y en el mismo orden. Los encabezados (`#`, `##`, `###`) quedaron idénticos: no se agregó, se borró ni se
> renumeró ninguna sección.

---

## 1. Cambios aplicados

### 1.1 Versiones, fechas y nombres de release

| Sección | Antes | Después | De dónde sale |
|---|---|---|---|
| «Cómo leer este manual» · convenciones | «**Disponible desde el release 2** y **Disponible desde el release 3** indican que la función se publica con esa versión del sistema…» | «Las funciones que se publicaron después de la primera versión dicen la fecha en que llegaron. La única sección con funciones que todavía no están instaladas es la 7 (Telefonía 1511).» | `novedades-5dic.md` §3.2 (línea 13) |
| 1.2 · fila «Telefonía 1511» | «…Disponible desde el release 3.» | «…Todavía no está instalada: se publica con la próxima versión de la sala.» | `novedades-5dic.md` §3.2 (línea 64) |
| 1.1 · punto 6 del recorrido | «Suena el 1511: aparece la franja «Sonando» y Camila registra…» | «Suena el 1511: Camila registra… La franja «Sonando» todavía no está publicada (ver 7).» | Coherencia con 7.2 (telefonía sin publicar) |
| 2.2 · nota al pie | «Disponible desde el release 2: la página `/instalar` y la app versión 1.3.11.» | «La app de terreno vigente es la **1.3.12** (4 de diciembre de 2026). La página `/instalar` es del sistema de dispositivos de la Municipalidad, no de este sistema. La guía vigente es «Puesta en marcha de un teléfono de patrulla» (`docs/manual/roles/puesta-en-marcha-telefono.md`, §2).» | `novedades-5dic.md` §3.2 (línea 141) + `por-confirmar-resueltos.md` punto 2 |
| 2.4 · nota al pie | «Disponible desde el release 2: la guía de «Inicio automático» (app 1.3.11).» | «La guía de «Inicio automático» viene con la app 1.3.12.» | `novedades-5dic.md` §3.2 (línea 199) |
| 2.4 · marcas con «Inicio automático» | «Xiaomi, Samsung, OPPO y Huawei» | «Xiaomi, Samsung, OPPO, realme, OnePlus, Huawei y Honor» | `novedades-5dic.md` §3.6 (texto final) |
| 3.1 · nota nueva | (no existía) | «La versión publicada es la **1.3.12** (4 de diciembre de 2026). El servidor que entrega la app todavía sirve la **1.3.11** porque la sincronización no se ha lanzado: por eso un teléfono puede estar en 1.3.11 y ver el aviso «Hay una versión nueva de la app».» | Corrección de fondo del encargo |
| 4.3 · huella | «(Disponible desde el release 2; app 1.3.9; interruptor `ingreso-con-huella`)» | «(app 1.3.10 o posterior; interruptor `ingreso-con-huella`, que enciende el administrador)» | `novedades-5dic.md` §3.2 (línea 355) + `catalogo-revision-5dic.md` PAT-21 |
| 3.6 · toda la sección | Tabla «Release 2 / Release 3» + marcador | Tabla por fecha (5-dic, 4-dic con app 1.3.12, «Todavía no está») + los dos bloques «Qué se agregó / Quién lo usa / Qué cambia para él» | `novedades-5dic.md` §«Sección 3.6 — texto final», literal |
| 5.2 · confirmación | «…(Disponible desde el release 2: la confirmación suma el código de seguimiento…)» | «…La confirmación además suma el código de seguimiento, su enlace y un QR.» | `novedades-5dic.md` §3.2 (línea 403) |
| 5.3 · paso 3 | «3. Disponible desde el release 2: copia el código…» | «3. Copia el código de seguimiento de 12 caracteres… o escanea el QR. El botón «Copiar enlace» copia el enlace de consulta.» | `novedades-5dic.md` §3.2 (línea 433) + `catalogo-revision-5dic.md` PUB-05 |
| 5.6 · correos | «Desde el release 2 el enlace del correo lleva el código de seguimiento.» | «El enlace del correo lleva el código de seguimiento.» | `novedades-5dic.md` §3.2 (línea 481) |
| 6.5 · encabezado | «> **Disponible desde el release 2.**» | (línea eliminada) | `novedades-5dic.md` §3.2 (línea 573) |
| 9.2 · alta por otro canal | «Desde el release 2 es preferible el modal de la sala (6.5).» | «Es preferible el modal de la sala (6.5).» | `novedades-5dic.md` §3.2 (línea 821) |
| 9.4 · encabezado | «> Disponible desde el release 2.» | (línea eliminada) | `novedades-5dic.md` §3.2 (línea 835) |
| 11.2 · segundo factor | «…passkey). Disponible desde el release 2. «Usuarios»…» | «…passkey). «Usuarios», «Restablecer segundo factor»…» | `novedades-5dic.md` §3.2 (línea 947) |
| 11.5 · interruptores | «…(1511 por defecto). Disponible desde el release 2: el «Método fuerte para administradores»;…» | «…(1511 por defecto). El «Método fuerte para administradores»:…» | `novedades-5dic.md` §3.2 (línea 969) |
| Anexo A | «…con código y QR (código y QR desde el release 2)» | «…con código y QR» | `novedades-5dic.md` §3.2 (línea 1036) |
| Anexo B | «…que permiten consultar el aviso (release 2).» | «…que permiten consultar el aviso.» | `novedades-5dic.md` §3.2 (línea 1053) |

**Consecuencia:** no queda en el manual ninguna aparición de «release 2», «release 3», «F5b» ni «3b». Son nombres de
trabajo que la dirección no conoce. La única versión nombrada es la **1.3.12** (4-dic-2026).

### 1.2 La consulta pública (5.4) — reescritura

| Sección | Antes | Después | De dónde sale |
|---|---|---|---|
| 5.4 · toda la sección | Dos flujos: «**Con folio y RUT (versión vigente en producción)**» y, después, «**Con el código de seguimiento** (Disponible desde el release 2; reemplaza a la anterior)». | Un solo flujo: «**Qué es.** La consulta pública pide **solo el código de seguimiento** de 12 caracteres. El formulario ya no pide el folio ni el RUT…» + **Pasos** (3) + **El sistema confirma** + **Si algo falla** («No encontramos un aviso con ese código. Revisa que esté bien escrito.»). Al pie: «**Si no tienes el código.** Si tu denuncia es anterior, ver 5.5…» | Corrección de fondo del encargo + `novedades-5dic.md` §3.4 (línea 443) + `catalogo-revision-5dic.md` PUB-06 y `ConsultaDeFolioController.php:143` («Folio y RUT enviados acá se ignoran») |
| 5.5 · encabezado | «Disponible desde el release 2.» + **Pasos** | «**Qué es.** La única forma en que todavía se piden el folio y el RUT: recuperar el código de una denuncia que se hizo antes de que existiera el código de seguimiento.» + **Pasos** | `novedades-5dic.md` §3.2 (línea 464) + `catalogo-revision-5dic.md` PUB-10 (el enlace dice «Recupéralo con tu RUT y el folio de tu aviso») |
| 5.6 · «Agregar un dato» | «…escribe el dato, **tu RUT** y toca «Agregar el dato».» | «…escribe el dato y toca «Agregar el dato». **No hay que escribir el RUT**: el código ya viaja con la consulta.» | `catalogo-revision-5dic.md` PUB-07 (`resultado.blade.php:49,64-68`, campo `codigo` oculto) |

### 1.3 La sala y la telefonía 1511

| Sección | Antes | Después | De dónde sale |
|---|---|---|---|
| 7 · encabezado | «> **Disponible desde el release 3.** Si tu sala no muestra la franja «Sonando»… esta versión aún no está instalada.» | «> **Todavía no está publicada.** La franja «Sonando» y la columna «Llamadas del 1511» vienen con la próxima versión de la sala…» | `novedades-5dic.md` §3.2 (línea 64) y §3.5 (línea 659) |
| 7.5 · transcripción en vivo | «> **Función no habilitada.** La transcripción en vivo **está apagada en producción**.» | «> **Todavía no está publicada.** La transcripción en vivo de la llamada **no viene con la versión de hoy**.» | `novedades-5dic.md` §3.4 (línea 711): la frase «está apagada» era falsa; no es un interruptor apagado, es código que no existe en `develop` ni en `main` |
| 7.6 · modo laboratorio | Descripción como si existiera, sin aviso de indisponibilidad | Aviso de encabezado: «> **Sección de una función que todavía no está publicada.** El modo laboratorio de la central viene con la próxima versión de la sala…», con el párrafo «**Para Informática y el administrador**» | `por-confirmar-resueltos.md` punto 9 + `novedades-5dic.md` §3.4 (líneas 713-719) |
| 7.7 · plazos de llamadas | «Las llamadas sin incidente se purgan a los 180 días… [POR CONFIRMAR: el plazo de 180 días figura como propuesto en el catálogo.]» | «Las llamadas del 1511 que no pasaron a un aviso se borran solas a los **180 días**. Las que sí pasaron a un aviso no se borran: …queda sólo como estadística de la central. La transcripción en vivo, cuando exista, se purga con el mismo plazo de 180 días.» + nota «El plazo de 180 días es el valor con que el sistema funciona; el plazo oficial lo fija la Municipalidad.» | `por-confirmar-resueltos.md` punto 10 (RESUELTO) |
| 9.3 · «Pedir ubicación al afectado» | «En la sala este botón aparece **deshabilitado** («próximamente»).» | «Hoy este botón está **solo en el panel**; en la sala todavía no existe.» | `novedades-5dic.md` §3.1 (línea 831) + `catalogo-revision-5dic.md` OPE-19: el botón **no existe** en la sala; `git grep -iE "Pedir ubicaci"` sobre `resources/js/consola/**` no devuelve nada |

### 1.4 Textos de pantalla que el manual copiaba mal

Vienen de `catalogo-revision-5dic.md` §2 «Tabla OBSOLETO» y §2.2 «Correcciones menores».

| Sección | Antes | Después | Literal real (archivo:línea) |
|---|---|---|---|
| 2.5 | «EN LÍNEA» · «0 · AL DÍA» | «En línea» · «Al día» | `turno.ts:611` (`'En línea'`), `ui/TrioDeEstado.tsx:38,43` (`'GPS ok'`, `'Al día'`) |
| 4.1 | «Escribe el «Código de 6 dígitos»…» / «Toca «Verificar código».» | «En «Verificación en dos pasos» escribe el «Código de 6 dígitos»…» / «Toca «Verificar e ingresar».» | `verificar-mfa.blade.php:8,135` |
| 4.1 · si algo falla | (sin más opciones) | Se agregan «Enviar otro código» y «¿No eres tú? Cerrar sesión» | `verificar-mfa.blade.php:326,358` |
| 4.4 | «Menú de usuario, perfil, «Salir».» | «Abre «Mi Perfil» y toca «Salir».» | `resources/views/profile.blade.php:266`, ruta `/dashboard/perfil` |
| 5.1 · preguntas frecuentes | «Las preguntas frecuentes están marcadas «Borrador — todavía no está validado y puede cambiar.»» | Se cita el aviso real de la página | `preguntas-frecuentes.blade.php:18-24` |
| 5.2 · error de RUT | «Ejemplo: 12.345.678-9.» | «Ejemplo: 12.345.678-5.» | `Formulario.tsx:387` |
| 6.5 · paso 3 | «escribe 2 o 3 letras» (regla) | «escribe unas letras» (el filtro acepta cualquier cantidad) | `sala/ayuda.ts:65` es texto de ayuda, no regla; `ModalDeRegistro.tsx:164` |
| 6.5 · pasos | (faltaba el campo obligatorio) | Se agrega el paso «6. Escribe «Qué pasa (obligatorio)»: una o dos frases, entre 5 y 2 000 caracteres.» (los pasos 6-8 pasan a 7-9) | `ModalDeRegistro.tsx:806-809`, `RegistrarIncidenteRequest.php:60` |
| 6.5 · si algo falla | ««Esa calle no está en la lista. Escribe la dirección a mano…»» | «…a mano **y, si quieres, marca el punto en el mapa**.»» + se agrega ««Describe qué pasa con al menos 5 caracteres.»» | `ModalDeRegistro.tsx:765` |
| 6.5 · conviene saber | (no estaba) | Se agrega la recuperación del borrador: «Recuperamos lo que estabas escribiendo (hace X min).» | `ModalDeRegistro.tsx:661,663`, `sala/borradorDeRegistro.ts:21` |
| 6.7 | «**Pantalla oscura:** «Modo noche».» | ««Noche (bajo brillo)».» | `components/sala/BotonDeModoNoche.tsx:29-30` |
| 6.7 · mapa | ««No se pudo cargar el mapa…»» | ««No se pudo cargar el mapa. Revisa la conexión y vuelve a intentarlo.»» | `MapaVivo.tsx:551` |
| 6.8 · plazos y pánico | «toca «Ver» y luego «Enterado»» | «toca «Ver» y luego «Enterado (confirmado por radio)»» (+ «Deshacer Enterado» en el pánico) | `components/sala/AvisosDeSla.tsx:93-97`, `TarjetaDeIncidente.tsx:390` |
| 6.8 · franja ámbar | «Indica que otra persona se adelantó (por ejemplo «Un incidente en estado…»)» | Texto real: «Otra persona cambió este incidente antes que tú. … La sala ya se actualizó.» | `pages/Sala.tsx:437-457`, `sala/acciones.ts:63-67` |
| 8.1 · sin turno | ««No tienes un turno abierto»: pide a la central que lo abra y toca «Actualizar».» | ««Esperando que la central abra tu turno»: avisa a la central que ya ingresaste y espera… no hay botón «Actualizar».» | `ui/PantallaSinTurno.tsx:77,16,94` |
| 8.2 · checklist | «Combustible» · «Odómetro» | «Combustible sobre el mínimo» · «Odómetro revisado» (+ «Guardar cambios» si ya está registrada) | `ui/ChecklistDeSalida.tsx:16-22,178` |
| 8.2 · ronda | ««En curso — En calle desde hh:mm»» | ««En curso» y, aparte, «En calle desde hh:mm»» | `ui/Ronda.tsx:64,73,90` (son dos elementos) |
| 8.4 · pánico sin señal | «…se reintenta solo…» | «…se reintenta solo. Pide apoyo por radio ahora mismo.» + «Llamar a la central» / «Enviar SMS a la central» | `ui/BotonDePanico.tsx:117`, `mensajes-de-error.js:68` |
| 8.8 · «Lo de hoy» | ««Incidentes cerrados hoy», «Procedimientos cerrados hoy» y «Rondas cerradas hoy»» | ««Incidentes», «Procedimientos» y «Rondas», con el número de cada uno» | `ui/LoDeHoy.tsx:52-89` (los rótulos largos son `aria-label`; los visibles son los cortos) |
| 11.3 · auditoría | ««N de M eventos coinciden con el filtro.»» | ««N de los M eventos más recientes coinciden con el filtro.»» | `pages/Eventos.tsx:47` |
| 9.7 · ARCOP | «anota el «RUN leído de la cédula»» | Se agrega: «El sistema no guarda el número de la cédula: comprueba que coincide con el documento registrado y guarda solo quién acreditó y que coincidió.» | `catalogo-revision-5dic.md` §5.4 (PR #396, `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php`) |
| 12.4 · fotos | «se sugiere la patente y se hace una copia difuminada» | «La lectura de la patente por foto (ver 8.5) y la copia difuminada de caras son funciones que hoy están **apagadas**.» | `por-confirmar-resueltos.md` punto 1 (estado real en la tabla `features`) |

### 1.5 Los 15 `[POR CONFIRMAR]`

| # | Sección | Estado | Qué se hizo |
|---|---|---|---|
| 1 | 1.4 · interruptores | RESUELTO | Marcador eliminado. Se dejó la nota con el estado real de producción (5-dic-2026): `pwa-del-vecino` **apagada**, `denuncia-en-react` **apagada**. |
| 2 | 2.2 · instalación | RESUELTO | Marcador eliminado. Nota con la app 1.3.12 y la guía vigente; paso 4 corregido al texto real de `/instalar` («Configuración» / «instalar apps desconocidas»). |
| 3 | 3.3 · catálogo | RESUELTO | Marcador eliminado. Se documentó el panel «Teléfonos» y los botones exactos («Emitir código de inscripción», «Dar de baja», «Copiar enlace», «Listo, ya lo anoté») y el alta de un teléfono. |
| 4 | 3.4 · qué guarda | RESUELTO | Marcador eliminado. Se escribió «**Qué guarda**» y «**Qué no guarda**» con los campos reales (alias, tipo, canal, huella del token, versión, Android; modelo e inventario solo en municipales; IP hasheada; el código nunca en claro). |
| 5 | 3.5 · despliegue | RESUELTO | Marcador eliminado. Texto de 7 pasos («Qué es / Pasos / Quién»), sin jerga. |
| 6 | 3.6 · novedades | RESUELTO | Marcador eliminado. Sección reescrita por fecha (ver 1.1). |
| 7 | 5.1 · texto legal del pie | RESUELTO | Marcador eliminado. Se dejó el texto final del pie con la fórmula legal y una parenthetical que aclara que el sitio público todavía muestra la redacción anterior hasta que se aplique el cambio. |
| 8 | 6.5 · aviso al informante | **PARCIAL** | El marcador **se conserva**, con la evidencia: el texto real («Sus datos se usan solo para atender este aviso y contactarlo si hace falta. Puede no darlos.»), que el operador lo dice en voz alta, y que lo que falta es la validación de Asesoría Jurídica (el propio código lo marca como borrador). |
| 9 | 7.6 · modo laboratorio | **PARCIAL** | El marcador **se conserva**, con la evidencia: la función no está publicada, y además **hoy no hay ninguna marca «de prueba» en pantalla** (el dato queda en la base y en los reportes, pero no se ve en la tarjeta de la llamada). Si la Dirección quiere que se vea, hay que cambiar el código. |
| 10 | 7.7 · plazo de 180 días | RESUELTO | Marcador eliminado. Texto final + nota de que el plazo oficial lo fija la Municipalidad. |
| 11 | 8.5 · patente por foto | RESUELTO | Marcador eliminado. Los 4 pasos + el aviso de que hoy está apagada. |
| 12 | 9.4 · Gestión de riesgo | **DEPENDE DE CÉSAR** | El marcador **se conserva**, con la evidencia: el rol ya existe y funciona; falta la decisión de la Municipalidad (quién lo ocupa, con qué cargo y en qué unidad, conforme a la Ley 21.364). Mientras no se designe a nadie, el rol queda sin asignar. |
| 13 | 13.2 · plazos | RESUELTO | Marcador eliminado. Tabla de 24 filas (plazo y forma de borrado, en lenguaje de usuario) + los tres casos sin plazo todavía. |
| 14 | Anexo C · números | RESUELTO | Marcador eliminado. Tabla con los valores reales del sitio público + nota de que el 1511 es configurable desde «Interruptores del sistema». |
| 15 | Línea 7 · aviso de portada | (no era un marcador real) | Se conservó: es la explicación de la convención `[POR CONFIRMAR: …]`. |

### 1.6 Ley 21.719

| Sección | Antes | Después |
|---|---|---|
| 5.1 · pie del sitio | Marcador `[POR CONFIRMAR]` | «Los datos personales que se entregan en este sistema se tratan solo para el aviso que los pide. **Hoy rige la Ley 19.628; el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.**» + nota de que el sitio todavía muestra la redacción anterior |
| 9.7 · ARCOP | (sin marco legal) | Se agregó: «> **Marco legal.** Hoy rige la Ley 19.628. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (ver 13.3).» |
| 33 · «Marco legal en una línea» | (ya correcto) | Sin cambio |
| 1062 · 12.5 | (ya correcto) | Sin cambio |
| 1105 · 13.3 | (ya correcto) | Sin cambio |

**Fórmula usada en todo el documento, sin excepciones:** «el sistema está preparado para la Ley 21.719, que entra en
vigencia el 15 de octubre de 2027» + «Hoy rige la Ley 19.628». No aparece «ya cumple», «ya rige», «conforme» ni
«vigente» referido a la 21.719. Se comprobó con `grep` sobre el archivo final.

---

## 2. `[POR CONFIRMAR]` que quedan en `manual-v2-texto.md`

| Línea | Sección | Por qué queda | Quién decide |
|---|---|---|---|
| 660 | 6.5 · texto de aviso al informante | El texto existe y está citado literal (`resources/js/consola/sala/avisoAlInformante.ts`), pero **el propio código lo declara pendiente de validación jurídica** (decisión P4 del spec `2026-11-30-registrar-incidente-en-sala-design.md`). No es un dato: es una aprobación. | Asesoría Jurídica / César |
| 771 | 7.6 · modo laboratorio | Doble motivo: (a) la función **no está publicada** (vive en una rama que no es ancestro de `develop`); (b) aunque se publicara, **no hay marca «de prueba» visible en pantalla** (`Llamada1511Data.php` no expone `es_prueba` y `TarjetaLlamada1511.tsx` no tiene la palabra «prueba»). Para que el manual diga lo que dice la pantalla hay que cambiar el código. | César (publicar + decidir si la marca se implementa) |
| 897 | 9.4 · persona encargada de Gestión de riesgo | El **rol** existe (`gestion_riesgo`, permisos `view_any_incidente`, `view_incidente`, `agrupar_incidente`) y funciona. Lo que falta es la **designación**: quién lo ocupa, con qué cargo y en qué unidad (Ley 21.364). No se puede inventar un nombre. | La Municipalidad, por definición de César |

Además, la línea 7 (aviso de portada) menciona la convención `[POR CONFIRMAR: …]` y la línea 425 cita el aviso del sitio
público, que usa esa misma marca («lo marcado como «[POR CONFIRMAR]»»). Ninguna de las dos es un marcador pendiente.

---

## 3. Lo que no se pudo verificar o no se hizo

1. **El pie del sitio público no se cambió.** El manual ya dice el texto final, pero `pie.blade.php:23`,
   `marco.blade.php:170` y `Marco.tsx:253` **siguen diciendo «según la Ley 21.719»** en el código. El manual lo
   aclara en una nota al pie de 5.1, pero hay que aplicar el cambio de código y después tomar la captura 119.
2. **`captura-32` queda con su leyenda vieja.** La leyenda dice «consulta con folio y RUT» y ese formulario **ya no
   existe**: el formulario público pide solo el código de seguimiento. El marcador se conservó literal (por
   instrucción), pero **hay que rehacer esa captura** como «consulta con código de seguimiento» o eliminarla, porque
   hoy no hay pantalla que la respalde. Mismo caso de **`captura-11`**: su leyenda dice «cabecera «EN LÍNEA»» y el
   texto real es «En línea»; la imagen se puede mantener, pero la leyenda debería ajustarse.
3. **La transcripción en vivo y el modo laboratorio no se pudieron probar en vivo**: no están publicados. Las secciones
   7.5 y 7.6 describen lo verificado en código, con aviso de que no se puede hacer hoy.
4. **Los 15 CAS «FALTA» de la revisión del catálogo no se agregaron** al manual (`catalogo-revision-5dic.md` §3:
   OPE-33 a OPE-39, PUB-12, PAT-11, PAT-15, PAT-22 a PAT-25, JEF-09). Son funciones que **ya están en producción** y
   que el manual no describe: asignar a una patrulla fuera de la comuna, marcar un punto fuera de la comuna, retomar el
   borrador, sacar un incidente de la cola, deshacer el «Enterado» de un pánico, avisos por proximidad, seguir a un
   móvil en el mapa, dejar de recibir los correos del aviso, segundo factor en la app, «Preparar este teléfono» desde la
   app, inscribir y actualizar desde la app, llamar a la central desde la app, quitar la huella del teléfono, corregir
   el odómetro y **el reporte diario a jefatura por correo**. Agregarlos exige redactar tareas nuevas **y** decidir sus
   capturas; es un alcance aparte del que se pidió.
5. **Defecto conocido que no se documentó en el manual** (por decisión propia, para no publicar un defecto en un
   documento oficial): el alta de incidentes desde el panel (`CreateIncidente.php`) no guarda operador ni bitácora
   (`docs/PENDIENTE.md:31-33`). Queda anotado acá para que la Dirección lo sepa y para que se corrija antes de que un
   vecino o un funcionario pregunte.
6. **El estado de los interruptores se verificó solo para tres** (`pwa-del-vecino`, `denuncia-en-react`,
   `patente-por-foto`): son los que el manual nombra como función «encendida» o «apagada». El resto de la lista de 1.4
   no se auditó contra la tabla `features` en este trabajo.
7. **La frase sobre la sincronización al VPS** (nota de 3.1: «el servidor que entrega la app todavía sirve la 1.3.11
   porque la sincronización no se ha lanzado») viene del encargo, no de los archivos de material. Si al compilar el
   PDF la sincronización ya está hecha, esa nota hay que quitarla o actualizarla.
8. **Los plazos de 180/30/365/90/12 días son valores por omisión del sistema**, no políticas aprobadas por la
   Municipalidad. El manual lo dice en 13.2 («son valores por omisión… el plazo oficial lo fija la Municipalidad»), pero
   la Dirección debería fijarlos.
9. **No se compiló el PDF.** `manual-v2-texto.md` es el texto; el PDF se genera aparte con `informe-graneros` cuando el
   otro agente haya insertado las imágenes.

---

## 4. Verificaciones ejecutadas sobre el archivo final

| Verificación | Resultado |
|---|---|
| Marcadores `[CAPTURA: …]` | **119, idénticos carácter por carácter** al original y en el mismo orden (`diff` de las cadenas extraídas: sin diferencias) |
| Encabezados `#`, `##`, `###` | **Idénticos** al original (`diff` sin diferencias). No se agregó, borró ni renumeró ninguna sección |
| Marcadores `[POR CONFIRMAR: …]` | 3 (los de 6.5, 7.6 y 9.4), los tres con su evidencia y con quién decide. Los 11 RESUELTO se eliminaron |
| Menciones de «release 2 / release 3 / F5b / 3b» | **0** |
| Menciones de «próximamente» | **0** |
| Menciones de «1.3.9» | **0**. «1.3.11» aparece **1 vez**, y es correcto: la nota de 3.1 sobre la sincronización pendiente |
| Texto de la Ley 21.719 | 6 apariciones, **todas** con la fórmula «preparado para… entra en vigencia el 15 de octubre de 2027» + «Hoy rige la Ley 19.628». **Ninguna** afirma que ya rige |
| Archivos tocados | Solo `manual-v2-texto.md` y este informe. `manual-seguridad-graneros.md` **no se modificó** (se comprobó con `diff` contra `manual-seguridad-graneros.md.bak-antes-de-capturas`: sin diferencias). **No se tocó ningún repositorio.** |
