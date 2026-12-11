# Puesta en marcha de un teléfono de patrulla

> Seguridad Pública · Municipalidad de Graneros. Guía para **quien instala** la app «Terreno Graneros» en
> el teléfono de un móvil: encargado de informática o la persona que la jefatura designe. En los ejemplos
> aparece **Rodrigo Lagos**, un personaje ficticio, preparando el teléfono del móvil **P-04**. Todos los
> nombres, códigos y datos son inventados: **no escribas nunca en un documento, correo o chat el código de
> inscripción real ni los datos de acceso**.

## 1. Para quién es y qué vas a lograr

Esta guía es para ti si vas a dejar **un teléfono listo para salir a la calle**. Al terminar, el teléfono:

- tiene instalada la app firmada de la Municipalidad (no una copia de otro origen);
- está **inscrito en el catálogo de actualizaciones**, así que desde ahora se actualiza solo, fuera de
  turno, sin que nadie vuelva a pasar con un cable;
- tiene los permisos que hacen que la central **vea la patrulla aunque la pantalla esté apagada**;
- quedó probado: ingresa, muestra «GPS ok» y no avisa que algo falte.

Quien después usa el teléfono es el patrullero; su guía es
[Tu teléfono de patrulla: revisión y problemas frecuentes](telefono-del-patrullero.md) y el manual completo
de su día es [patrullero.md](patrullero.md).

**Qué necesitas antes de empezar**

| Qué | Para qué |
|---|---|
| El teléfono Android del móvil (Android 15 o 16 probados), cargado y con datos o Wi-Fi | La instalación y la inscripción necesitan conexión |
| El **archivo APK firmado** de la versión vigente y su **huella** (el código de verificación `sha256` que acompaña al archivo) | Instalar y comprobar que el archivo no fue alterado |
| Un **código de inscripción** del catálogo (lo emite el administrador del catálogo; ver sección 3) | Inscribir el teléfono. Es de **un solo uso** y **vence a las 24 horas** |
| La cuenta del patrullero (correo y contraseña municipales) | La prueba final de ingreso |

> **El APK de depuración no sirve.** Si en el teléfono hay una versión «de pruebas» o una «Terreno Graneros»
> instalada por otro medio, instalar la oficial encima falla: el teléfono rechaza una app con otra firma.
> Hay que desinstalar la vieja **antes** (se pierden sus datos locales, por eso se hace en la visita de
> instalación y no con el teléfono en la calle). Nunca instales una «Terreno Graneros» que te llegue por
> WhatsApp, un enlace suelto o un correo.

## 2. Instalar la app

### 2.0 La forma más simple: la página «Instalar la app de terreno»

Si el administrador del catálogo ya te dio un **código de inscripción** (sección 3.1), puedes descargar e
instalar la app con él, sin pasar archivos por cable ni por chat:

1. **Desde el teléfono donde vas a instalar**, escanea el **QR** que muestra el panel del catálogo con la
   cámara. Se abre la página **«Instalar la app de terreno»** con el código ya escrito. (Sin QR: escribe la
   dirección `/instalar` del servidor del catálogo que te indique el administrador y teclea el código en
   **«Código de inscripción»**; da igual si lo escribes con espacios, guiones o en minúsculas.)
2. Toca **Verificar código**. **No gasta el código**: se usa recién cuando inscribes el teléfono.
3. Si el código sirve, la página dice **«Tu código sirve: descarga la app»** y muestra el nombre, la
   **Versión** y el **Tamaño** de la app. Toca **Descargar la app**. El botón funciona **10 minutos**; si
   pasa ese tiempo, vuelve a escribir el código en la página.
4. Sigue **«Después de descargarla»**: abre el archivo descargado (si el teléfono dice que no puede
   instalarlo, toca **Configuración**, activa «instalar apps desconocidas» para el navegador, vuelve y
   toca **Instalar**), abre la app y toca **«Inscribir este teléfono en el catálogo de actualizaciones»**
   para escribir **el mismo código** (sección 3.2).

**Si algo sale mal** (los mensajes son los de la página)

- **«No pudimos verificar el código.»** — el código está mal escrito, ya se usó o pasaron más de 24 horas.
  Revísalo; si sigue igual, pide uno nuevo al administrador del catálogo. Por seguridad el mensaje es el
  mismo en todos los casos.
- **«Demasiados intentos. Espera unos minutos antes de volver a intentarlo.»** — espera y reintenta.
- **«Todavía no se puede descargar»** — el código sirve (no se gastó), pero la app aún no tiene una versión
  publicada. Avisa al administrador y vuelve más tarde.

Con este camino la verificación de la huella no es necesaria: la descarga viene del catálogo de la
Municipalidad. Si recibes el APK por otro medio, usa 2.1.

### 2.1 Descargar el APK firmado (si no usas la página anterior)

**Qué es:** la app no está en la tienda de Google; la Municipalidad entrega el archivo.

**Pasos**

1. Obtén el APK de la versión vigente por el canal que definió la Dirección (el enlace que te entrega
   informática, o directamente por cable USB desde el computador de quien lo publicó).
2. Verifica su **huella `sha256`** contra la que acompaña al archivo. En el teléfono no es cómodo: hazlo en
   el computador **antes** de pasarlo. Si no coincide, **no lo instales** y avisa a quien lo publicó.
3. Si el APK ya está en el teléfono, ábrelo desde el administrador de archivos o la lista de descargas.

**El sistema confirma:** el teléfono muestra el instalador de Android con el nombre «Terreno Graneros».

### 2.2 Dar el permiso «Instalar apps desconocidas»

**Qué es:** Android bloquea instalar apps que no vienen de la tienda. El permiso se concede **por app**
(la que abre el archivo: el navegador o el administrador de archivos), no para todo el teléfono. **Además**
es el mismo permiso que usará «Terreno Graneros» después para actualizarse sola.

**Pasos**

1. Al tocar el APK, Android dice que no puede instalar desde esa fuente. Toca **Ajustes** en el aviso.
2. Activa **Permitir desde esta fuente** para la app que abrió el archivo y vuelve.
3. Toca **Instalar**.
4. Si **Play Protect** avisa de una app que no conoce: es esperado, porque la app no viene de la tienda.
   Elige **Instalar de todos modos** solo si verificaste la huella en el paso 2.1.
5. Toca **Abrir**. Todavía **no ingreses con la cuenta del patrullero**: falta inscribir el teléfono (sección 3).

**El sistema confirma:** Android dice «App instalada» y en la pantalla de inicio aparece el ícono de la app.

> **Segundo permiso, el de la propia app.** Para que «Terreno Graneros» pueda actualizarse sola sin
> preguntar, también hay que dar **Instalar apps desconocidas** a **Terreno Graneros**. No lo busques en los
> menús del teléfono: lo hace la tarjeta **«Preparar este teléfono»** con el botón **Permitir
> actualizaciones** (sección 4). En un teléfono **municipal** con ese permiso, la actualización es
> silenciosa; sin él, la app te lleva a ese ajuste y hay que volver a tocar «Actualizar ahora». En un
> teléfono **personal**, Android siempre pregunta «¿Quieres actualizar esta app?», aunque el permiso esté
> dado.

**Si algo sale mal**

- «App no instalada» o «Conflicto con un paquete existente» — hay otra versión con otra firma. Desinstálala
  y repite (se pierden sus datos locales).
- El archivo no abre el instalador — la descarga quedó cortada; vuelve a descargarla y compara la huella.

## 3. Inscribir el teléfono en el catálogo de actualizaciones

### 3.1 El administrador del catálogo emite el código

**Qué es:** el **catálogo** es el servicio de la Municipalidad que guarda la versión vigente de la app y
sabe qué teléfonos la tienen. Su panel **solo se abre por la VPN municipal**. Un teléfono se **inscribe**
con un **código de inscripción**; así el catálogo sabe que es uno de los nuestros y no cualquiera.

**Quién:** el **administrador del catálogo** (distinto del administrador de Seguridad Pública).

**Pasos del administrador del catálogo** *(los nombres exactos de los botones del panel del catálogo no
están en este manual: salen de su propia documentación)*

1. Entra al panel del catálogo por la VPN.
2. Emite un **código de inscripción** y elige el **tipo** de teléfono:
   - **Municipal**: es un teléfono de la Municipalidad. El catálogo guarda su modelo y su inventario.
   - **Personal**: es el teléfono del funcionario. El catálogo **nunca** guarda su modelo. Antes de inscribir
     se le muestra un texto de consentimiento que debe aceptar. Se usa solo si Jurídica ya respondió.
3. En la lista de teléfonos del catálogo toca **Emitir código de inscripción**, elige el tipo, un alias y
   el canal. El panel muestra una ventana con el **código** (por ejemplo `ABCDE FGHJK`, un ejemplo
   inventado), su **QR** y un **enlace**, con el aviso «El código, el QR y el enlace se muestran una sola
   vez y vencen en 24 horas». Anótalo o entrégalo ahí mismo y toca **Listo, ya lo anoté**.
4. Entrega el código (o muestra el QR) **en persona** a quien instala. Es de **10 letras y números**, sirve **una sola vez**
   y **vence a las 24 horas**. No lo mandes por un chat de grupo ni lo dejes escrito.

**El sistema confirma:** el panel muestra el código recién emitido (se ve una sola vez).

### 3.2 Escribir el código en el teléfono

**Pasos**

1. Abre «Terreno Graneros». Si aún no ingresas, estás en **«Ingresa a tu turno»**.
2. Baja hasta el recuadro plegable **«Inscribir este teléfono en el catálogo de actualizaciones»** y ábrelo.
3. Escribe el **Código de inscripción** y toca **Inscribir**.
4. Si el código es de un teléfono **personal**, aparece **«Antes de inscribir tu teléfono»** con el texto de
   consentimiento. Léelo con la persona, marca **«Leí el texto y acepto inscribir mi teléfono»** y toca
   **Aceptar e inscribir**.

**El sistema confirma:** el recuadro de inscripción **desaparece**: el teléfono ya está inscrito, y en su
lugar se abre la tarjeta **«Preparar este teléfono»** (sección 4). En el
panel del catálogo aparece en el listado de dispositivos con la versión que tiene instalada. Abajo de la
pantalla, el pie dice la versión de la app y el servidor, por ejemplo «v1.1.0 · seguridad…».

**Si algo sale mal**

- «No hay conexión con el catálogo. Intenta de nuevo con señal.» — el teléfono no tiene datos o Wi-Fi. No
  gastó el código: vuelve a intentarlo con conexión.
- «Demasiados intentos. Espera unos minutos y vuelve a intentarlo.» — escribiste mal el código varias
  veces. Espera y revisa el código letra por letra (no tiene letras confusas como O, I, L ni el número 0 o 1).
- Un mensaje del catálogo (código ya usado, vencido, o que no existe) — pide uno nuevo al administrador del
  catálogo.
- «Esta versión de la app no tiene catálogo de actualizaciones.» — instalaste un APK que no es el
  oficial de producción; vuelve al paso 2.1.
- «El catálogo respondió algo que no se puede usar. Avisa al administrador.» — avisa al administrador del
  catálogo; no repitas el código.

> **Si este teléfono ya estaba inscrito y se dio de baja**, la app dice «Este teléfono ya no recibe
> actualizaciones del catálogo municipal» y vuelve a ofrecer la inscripción: pide un código nuevo.

> **Por qué conviene inscribir el teléfono.** Desde la versión 1.3.5, el servidor de Seguridad Pública solo
> entrega la app a quien inició sesión con su cuenta de patrullero. Un teléfono sin sesión, o con una app tan
> vieja que el servidor ya no la deja entrar, solo se actualiza por el catálogo. Por eso hay que inscribirlo.

| Si el teléfono... | Qué hacer |
|---|---|
| No está inscrito y la app ya no deja ingresar (pide actualizar y no se puede) | Informática lo rescata de una de dos formas: reinstala la app con el APK oficial, o emite un código de inscripción para que el teléfono se actualice por el catálogo |
| Está inscrito, pero la app es antigua | Se actualiza por el catálogo, sin hacer nada más |
| Tiene la app 1.3.5 o posterior, sin sesión iniciada | Ingresa con la cuenta de patrullero y toca **Actualizar ahora** |

## 4. Dejar el teléfono listo: la tarjeta «Preparar este teléfono»

**Qué es:** la app revisa sola los **ajustes** del teléfono de los que depende el turno y, para cada
uno, muestra **Listo** o **Falta** con un botón que abre **la pantalla exacta** del sistema. No hay que
recorrer menús: cambian según la marca y la versión de Android, y la app le pide a Android que abra el
ajuste correcto.

**Cuándo aparece:** sola, **apenas inscribes el teléfono** (sección 3.2) y cada vez que algo se pierde. Si
no la ves, toca **Preparar este teléfono** arriba en la pantalla **«Ingresa a tu turno»**.

| Ítem | Por qué importa | Botón si falta | Qué eliges en Android |
|---|---|---|---|
| **Ubicación del teléfono** | Sin ella no hay GPS | **Activar la ubicación** | Enciende **Usar ubicación** |
| **Permiso de ubicación** | Sin «todo el tiempo» la central deja de ver al móvil con la pantalla apagada; con la ubicación **aproximada** el móvil aparece a cuadras de donde está | **Dar permiso de ubicación** / **Permitir todo el tiempo** / **Activar ubicación precisa** | **Precisa**, **Mientras se usa la app**; después **Permitir todo el tiempo** y **Usar ubicación precisa** activado |
| **Ahorro de batería** | Android congela la app en el bolsillo y corta el reporte aunque los permisos estén bien | **Quitar el ahorro de batería** | **Permitir** en «¿Permitir que la app se ejecute siempre en segundo plano?» |
| **Instalar actualizaciones** | Sin él, la app no puede instalar sus actualizaciones | **Permitir actualizaciones** | Activa **Permitir desde esta fuente** |
| **Notificaciones** | Hacen sonar y vibrar el teléfono bloqueado cuando se despacha un incidente | **Activar notificaciones** | **Permitir** (si ya se negó, se abre la pantalla de notificaciones de la app: actívalas) |
| **Micrófono** | Sin él no se puede grabar la intervención ni dictar | **Permitir el micrófono** | Android abre su diálogo: **Permitir** (si ya lo negaste antes, se abre la ficha de la app: actívalo en **Permisos**) |
| **Cámara** | Sin ella no se pueden sacar fotos del procedimiento ni del odómetro | **Permitir la cámara** | Android abre su diálogo: **Permitir** (si ya la negaste antes, se abre la ficha de la app: actívala en **Permisos**) |

**Micrófono y cámara.** Son permisos de runtime: se conceden **tocando el botón de su propio ítem**
(**Permitir el micrófono** y **Permitir la cámara**), y **la app nunca los pide sola**: ni al arrancar, ni al
ingresar, ni al abrir esta tarjeta. Concédelos **antes de empezar el turno**. En el turno, que falte uno de
los dos no hace aparecer la tarjeta, porque el diálogo del sistema te cortaría el operativo.

**Pasos**

1. Toca el botón del primer ítem que dice **Falta**.
2. Android abre su diálogo o su pantalla de ajustes: elige lo que dice la última columna.
3. Vuelve a la app con el botón atrás. **La lista se revisa sola** y el ítem pasa a **Listo**.
4. Repite hasta que no quede ninguno.

**El sistema confirma:** «Todo listo: este teléfono está preparado para el turno.» y todos los ítems en
**Listo**. Toca **Cerrar**.

**Si algo sale mal**

- Un botón te lleva a la ficha de la app («Información de la app») en vez de al diálogo: Android ya no
  vuelve a preguntar porque el permiso se negó antes. Entra a **Permisos** y concédelo ahí; al volver, la
  tarjeta lo revisa.
- «Este teléfono no abrió el ajuste. Pide ayuda a quien instaló la app.» — el fabricante quitó esa
  pantalla. Anota el modelo en la bitácora y avisa a informática.
- En marcas con capas propias de ahorro (algunas listas de «apps protegidas» o «inicio automático»), la
  tarjeta cubre lo que Android estándar permite revisar. Si tras la prueba de la sección 5 el móvil se
  queda quieto en el mapa con todo en **Listo**, avisa a informática con el modelo.

## 5. Probar que todo quedó bien

1. En el teléfono, ingresa con la cuenta del patrullero en **«Ingresa a tu turno»** (la central debe abrir el
   turno con ese móvil). Mira la cabecera: **EN LÍNEA** y **GPS ok**, y «0 · AL DÍA» en la cola.
2. Bloquea la pantalla 5 minutos y camina o sube al vehículo. En la sala de operaciones, el móvil debe
   seguir **moviéndose** en el mapa. Si se queda quieto, abre **Preparar este teléfono** y revisa que los
   todos los ítems digan **Listo**.
3. Pide a la central un incidente de prueba y comprueba que el teléfono **suena y vibra bloqueado**.
4. Anota en la planilla de puesta en marcha: patrulla, tipo (municipal o personal), «APK instalado»,
   «Ingresó y vio su turno», «Inscrito en el catálogo» y quién lo confirmó.

## 6. Cuando algo no funciona

| Qué ves | Qué significa y qué hacer |
|---|---|
| **«Sin GPS»** en la cabecera, o «GPS sin reportar — No se pudo leer el GPS.» | El teléfono no entrega posición. La tarjeta **«Preparar este teléfono»** aparece sola si se apagó la ubicación o se perdió un permiso: arregla lo que diga **Falta** (sección 4). Si todo está en **Listo**, sal a cielo abierto: dentro de un edificio puede tardar. Si persiste, reinicia el teléfono |
| «GPS sin reportar — Falta el permiso de ubicación: la central no te ve.» | El permiso se quitó. En la tarjeta **«Preparar este teléfono»**, **Dar permiso de ubicación** (sección 4) |
| «Dejarás de reportar con la pantalla apagada: activa «Permitir todo el tiempo».» | Falta el «todo el tiempo». En la tarjeta, **Permitir todo el tiempo** (sección 4) |
| «Instala la app para reportar con la pantalla apagada.» | Estás usando el navegador, no la app instalada |
| **«No hay conexión con el catálogo. Intenta de nuevo con señal.»** | Sin datos, o el catálogo no responde. Revisa la conexión del teléfono; el catálogo solo es el servicio de actualizaciones: **no impide trabajar** el turno |
| «Esta versión de la app no tiene catálogo de actualizaciones.» | APK distinto del oficial. Reinstala el oficial |
| «Este teléfono ya no recibe actualizaciones del catálogo municipal.» | Se dio de baja. Pide un código nuevo y repite la sección 3 |
| La app se cerró sola al actualizarse | Es normal: Android cierra la app al instalar y no la reabre. Ábrela desde su ícono; dirá «La app se actualizó a la versión X.» |
| «Tu sesión se cerró: la central revocó el acceso de este teléfono.» | Un supervisor cortó el acceso (teléfono perdido, baja). No es un fallo; habla con él |

## 7. Actualizaciones: qué pasa solo

- Cada vez que se abre la app, y cada 6 horas, el teléfono **consulta el catálogo**. Si hay una versión
  nueva, la instala **solo fuera de turno** (al ingresar o sin turno abierto). **Nunca interrumpe un
  turno**: en turno, la app solo dice «Hay una versión nueva de la app (X). Se instala al terminar el
  turno.»
- La Municipalidad puede marcar una versión como **obligatoria**: «Obligatoria: la central dejará de aceptar
  la versión que tienes.»
- El catálogo guarda lo mínimo: versión de la app, versión de Android y cuándo consultó por última vez. **No
  guarda ubicación, número de teléfono, IMEI ni la lista de aplicaciones.** En un teléfono personal tampoco
  guarda el modelo.
- Para dar de baja un teléfono (se perdió o cambió de uso), el administrador del catálogo usa «Dar de baja».
  Para cortar además su sesión de terreno, un supervisor o el administrador revoca el acceso (ver el
  [manual del supervisor](supervisor.md), sección 2.11).

## 8. Privacidad y buenas prácticas (Ley 21.719)

- Esta app reporta la **ubicación de un trabajador** de forma continua durante el turno. Por eso el reporte
  solo existe **mientras el turno está abierto** y el rastro se borra a los 30 días.
- **Un teléfono personal** se inscribe solo con el consentimiento de su dueño, expresado en pantalla; el
  catálogo nunca guarda su modelo.
- **Códigos de inscripción:** de un solo uso, entregados en persona, jamás escritos en chats o planillas.
- Si el teléfono se pierde, avisa **de inmediato** a un supervisor: puede cortar el acceso de terreno.

## 9. Referencias

- [Tu teléfono de patrulla: revisión y problemas frecuentes](telefono-del-patrullero.md) — la guía para quien
  lo usa.
- [Manual del patrullero](patrullero.md) — el día completo en la app.
- [Manual del supervisor](supervisor.md), sección 2.11 — revocar el acceso de terreno.
- [Manual del administrador](administrador.md) — cuentas y roles.
