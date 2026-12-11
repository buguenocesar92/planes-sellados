# Manual de usuario del sistema Seguridad Graneros

## Cómo leer este manual

Este manual explica, de punta a punta, cómo se usa el sistema de despacho de la Dirección de Seguridad Pública de la Municipalidad de Graneros: desde instalar la aplicación en el teléfono de la patrulla hasta medir el servicio al final del mes. El vecino avisa, la central despacha, la patrulla resuelve desde su teléfono y la jefatura mide el servicio. Todo queda registrado y auditado.

> **Borrador de prueba.** Las imágenes todavía no están insertadas: cada lugar donde irá una captura de pantalla tiene un marcador `[CAPTURA: …]`. Los datos que el manual no pudo confirmar llevan la marca `[POR CONFIRMAR: …]`.

**Convenciones**

- Cada tarea se explica con el mismo orden: **Qué es**, **Pasos**, **El sistema confirma** y **Quién**.
- Los textos entre comillas angulares, como «Confirmar», son los que aparecen en pantalla. Se escriben tal cual.
- **Disponible desde el release 2** y **Disponible desde el release 3** indican que la función se publica con esa versión del sistema. Si todavía no la ves, tu sistema aún no tiene esa versión.
- Una nota con `>` es una advertencia o un dato que conviene leer antes de seguir.

**El elenco ficticio**

Todos los ejemplos usan personajes inventados. Las capturas se toman con una población de demostración: nunca aparecen nombres, RUT ni teléfonos reales.

| Personaje | Rol | Papel en los ejemplos |
|---|---|---|
| Marta Soto | Vecina | Denuncia un robo desde el celular y sigue su aviso. |
| Luis Carrasco | Afectado | Llama a la central y comparte su ubicación por un enlace. |
| Camila Fuentes | Operadora | Atiende la sala: confirma, despacha y contesta el 1511. |
| Rodrigo Álvarez | Supervisor | Cancela, revisa cierres objetados, escucha audios y resuelve solicitudes ARCOP. |
| Pedro Morales | Patrullero | Móvil P-01; trabaja con la app de terreno. |
| Verónica Paredes | Jefatura | Mide el servicio, mantiene plantillas y flota. |
| Andrés Navarro | Administrador | Cuentas, roles, auditoría, salud del sistema e interruptores. |
| Rodrigo Lagos | Informática | Instala y prepara el teléfono del móvil P-04. |

**Marco legal en una línea**

El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Hoy rige la Ley 19.628. Más detalle en la sección 13.

## 1. Qué es el sistema y cómo se conecta todo

### 1.1 El recorrido de un caso de punta a punta

Este es el hilo conductor del manual. Cada paso se explica en su sección.

1. Rodrigo Lagos instala la app en el teléfono del P-04 y lo inscribe en el catálogo de actualizaciones (sección 2).
2. Andrés Navarro crea las cuentas (sección 11). Camila Fuentes ingresa con su código de 6 dígitos (sección 4) y se abre el turno del P-01 (sección 9).
3. Pedro Morales entra a la app, registra el checklist y sale a la ronda (sección 8).
4. Marta Soto denuncia un robo y recibe su folio (sección 5).
5. La sala recibe el aviso; Camila lo confirma y asigna al P-01 (sección 6). Pedro acepta y llega al lugar.
6. Suena el 1511: aparece la franja «Sonando» y Camila registra el incidente de Luis Carrasco (secciones 6.5 y 7).
7. Luis comparte su ubicación por un enlace (sección 5.8).
8. Pedro resuelve el incidente; Marta ve «Atendido y cerrado.» y responde si quedó conforme.
9. Si una patrulla pide ayuda con el botón de pánico, la sala ve una franja roja y marca «Enterado».
10. Se cierra el turno, se traspasa la novedad y la jefatura revisa los reportes. Cada noche el sistema anonimiza y borra lo que ya cumplió su plazo (sección 12).

[CAPTURA: captura-46.webp — barra superior «En vivo» de la sala con contadores]

### 1.2 Las superficies del sistema

| Superficie | Quién la usa | Para qué sirve |
|---|---|---|
| Sitio público | Vecino, sin cuenta | Números de emergencia, denuncia ciudadana, consulta del aviso. |
| App del vecino | Vecino | Seguir sus avisos desde el teléfono. Se muestra solo si está encendida (ver 1.4). |
| Enlace de ubicación | Afectado | Compartir su ubicación sin crear cuenta. Vence a los 15 minutos. |
| Sala de operaciones | Operador, supervisor | Recibir, confirmar, despachar y resolver incidentes. |
| Panel de gestión | Operador, supervisor, jefatura, administrador | Turnos, flota, reportes, solicitudes ARCOP, cuentas y auditoría. |
| App de terreno | Patrullero | Recibir incidentes, llegar, resolver y pedir ayuda. Funciona con o sin señal. |
| Telefonía 1511 | Operador, supervisor | Franja de llamada entrante y lista de llamadas en la sala. Disponible desde el release 3. |

### 1.3 Quién usa qué

| Área | Vecino | Operador | Supervisor | Patrullero | Jefatura | Administrador | Gestión de riesgo |
|---|---|---|---|---|---|---|---|
| Portada, denuncia y consulta | usa | — | — | — | — | — | — |
| App de terreno | — | — | — | usa | — | — | — |
| Instalar y actualizar la app | — | — | — | usa | — | gestiona | — |
| Sala y llamadas del 1511 | — | gestiona | gestiona | — | ve capas históricas | ve | sin acceso |
| Incidentes (panel) | — | gestiona | gestiona y cancela | — | ve | gestiona | solo emergencias |
| Reportes | — | ve | ve | — | ve | ve | — |
| Usuarios, roles, auditoría e interruptores | — | — | revoca acceso de terreno | — | — | gestiona | — |

Al ingresar, el operador y el supervisor llegan a la sala; la jefatura y el administrador llegan al panel de gestión.

**1.4 Interruptores: qué se ve según lo que esté encendido**

El administrador puede encender o apagar funciones desde «Interruptores del sistema». Varias nacen apagadas, y por eso una pantalla descrita aquí puede no aparecer en tu instalación:

- `pwa-del-vecino`: la app del vecino.
- `denuncia-en-react`: la nueva versión del formulario de denuncia.
- `grabacion-de-terreno`: grabar la intervención y dictar.
- `patente-por-foto`: patente sugerida desde la foto.
- `difuminado-de-caras`: copia difuminada de las fotos.
- `eventos-de-camaras`: incidentes creados desde cámaras.
- `texto-legal-del-correo`: texto legal en los correos.
- `ingreso-con-huella`: ingreso con huella en la app de terreno.
- `transcribir_llamadas`: transcripción de llamadas (ver nota en 7.5).

> [POR CONFIRMAR: estado de `pwa-del-vecino` y `denuncia-en-react` en producción. Al 30 de noviembre de 2026 figuraban apagados.]

## 2. Instalación y puesta en marcha

Esta sección es para el equipo de Informática (en los ejemplos, Rodrigo Lagos). La app de terreno no está en la tienda de aplicaciones: se descarga desde una página de la Municipalidad y se instala a mano.

### 2.1 Antes de empezar

Necesitas:

- Un teléfono Android con conexión a internet.
- Un **código de inscripción**, emitido por el administrador del catálogo. Sirve una sola vez y vale 24 horas.
- Saber si el teléfono es institucional o personal: en uno personal se pide un consentimiento (ver 2.3).

### 2.2 Instalar la app de terreno

**Qué es.** Descargar la app firmada desde la página «Instalar la app de terreno» y habilitar al teléfono para instalarla.

**Pasos.**

1. Escanea el código QR que muestra el panel del catálogo, o abre la ruta `/instalar` y escribe el «Código de inscripción».
2. Toca «Verificar código». Esto no gasta el código.
3. Toca «Descargar la app». El enlace de descarga vale 10 minutos.
4. Abre el archivo descargado (APK). Si Android lo pide, toca «Ajustes» y activa «Permitir desde esta fuente».
5. Toca «Instalar». Si aparece una advertencia de Play Protect, usa «Instalar de todos modos» solo si verificaste la huella sha256 del archivo.

[CAPTURA: captura-1.webp — página «Instalar la app de terreno» con el código ya escrito]

[CAPTURA: captura-2.webp — «Tu código sirve: descarga la app» con versión y tamaño]

[CAPTURA: captura-5.webp — aviso «Permitir desde esta fuente»]

[CAPTURA: captura-4.webp — instalador de Android con «Terreno Graneros»]

**El sistema confirma.** «Tu código sirve: descarga la app», con el nombre, la Versión y el Tamaño. Al terminar, Android dice «App instalada» y aparece el ícono «Terreno Graneros».

**Si algo falla.**

- «No pudimos verificar el código.»: revisa que esté bien escrito y que no haya vencido.
- «Demasiados intentos. Espera unos minutos antes de volver a intentarlo.»
- «Todavía no se puede descargar».
- «App no instalada» o «Conflicto con un paquete existente»: el teléfono tiene una versión firmada de otra forma; desinstálala primero.

[CAPTURA: captura-3.webp — error «No pudimos verificar el código.»]

**Quién.** Informática.

> Disponible desde el release 2: la página `/instalar` y la app versión 1.3.11. [POR CONFIRMAR: que la guía de instalación vigente coincida con estos pasos.]

### 2.3 Inscribir el teléfono en el catálogo de actualizaciones

**Qué es.** Registrar el teléfono para que reciba las versiones nuevas de la app.

**Pasos.**

1. Abre la app. Verás el recuadro «Inscribir este teléfono en el catálogo de actualizaciones».
2. Escribe el «Código de inscripción» y toca «Inscribir».
3. En un teléfono personal aparece antes «Antes de inscribir tu teléfono»: lee el texto, marca «Leí el texto y acepto inscribir mi teléfono» y toca «Aceptar e inscribir».

[CAPTURA: captura-6.webp — recuadro «Inscribir este teléfono en el catálogo de actualizaciones»]

[CAPTURA: captura-7.webp — consentimiento «Antes de inscribir tu teléfono» en teléfono personal]

**El sistema confirma.** El recuadro desaparece y se abre «Preparar este teléfono».

**Si algo falla.**

- «No hay conexión con el catálogo. Intenta de nuevo con señal.»
- «Demasiados intentos. Espera unos minutos y vuelve a intentarlo.»
- «Esta versión de la app no tiene catálogo de actualizaciones.»
- «Este teléfono ya no recibe actualizaciones del catálogo municipal.»: el teléfono fue dado de baja.

**Quién.** Informática; el administrador del catálogo emite el código.

### 2.4 «Preparar este teléfono»: permisos del turno

**Qué es.** Una lista de permisos que el teléfono necesita para que la central vea a la patrulla y la app pueda avisarle.

**Pasos.** En cada ítem que diga «Falta», toca su botón:

| Botón | Para qué |
|---|---|
| «Activar la ubicación» | La central ve el móvil en el mapa. |
| «Permitir todo el tiempo» | La ubicación sigue con la pantalla apagada. |
| «Activar ubicación precisa» | Posición exacta en lugar de aproximada. |
| «Quitar el ahorro de batería» | Android no detiene la app durante el turno. |
| «Permitir actualizaciones» | Instalar versiones nuevas. |
| «Activar notificaciones» | Recibir «Incidente asignado». |
| «Permitir el micrófono» | Dictar y grabar la intervención. |
| «Permitir la cámara» | Fotos de terreno y del tablero. |

En teléfonos Xiaomi, Samsung, OPPO y Huawei aparece además el paso «Inicio automático»: actívalo en los ajustes de la marca y toca «Ya lo activé».

[CAPTURA: captura-8.webp — tarjeta «Preparar este teléfono» con ítems en «Falta»]

[CAPTURA: captura-10.webp — paso «Inicio automático» de una marca]

**El sistema confirma.** «Todo listo: este teléfono está preparado para el turno.»

[CAPTURA: captura-9.webp — «Todo listo: este teléfono está preparado para el turno.»]

**Si algo falla.** «Este teléfono no abrió el ajuste. Pide ayuda a quien instaló la app.»

**Quién.** Informática.

> Disponible desde el release 2: la guía de «Inicio automático» (app 1.3.11).

### 2.5 Probar que todo quedó bien

1. Ingresa con la cuenta del patrullero (ver sección 8.1).
2. Comprueba que la cabecera diga «EN LÍNEA» y «GPS ok».
3. Bloquea el teléfono 5 minutos y verifica con la central que el móvil se mueve en el mapa de la sala.
4. Pide a la central un incidente de prueba y comprueba que el teléfono suena aunque esté bloqueado.

**El sistema confirma.** Cabecera «GPS ok» y «0 · AL DÍA»; la central ve el móvil moverse.

[CAPTURA: captura-11.webp — cabecera «EN LÍNEA» y «GPS ok»]

### 2.6 Instalar la app del vecino en el teléfono

**Qué es.** La app del vecino se instala desde el navegador, sin tienda.

**Pasos.**

1. En el sitio público toca «Abrir la app del vecino».
2. En Android, toca «Instalar la app». En iPhone, toca «Cómo instalar en iPhone»: usa Compartir y luego «Agregar a inicio».

**El sistema confirma.** El ícono queda en la pantalla de inicio. Cuando hay una versión nueva, la app dice «Hay una versión nueva de la app.» con el botón «Actualizar». Sin internet muestra «Sin conexión — No pudimos cargar tus avisos…».

[CAPTURA: captura-12.webp — instalar la app del vecino en Android y guía para iPhone]

**Quién.** Vecino. Solo si el interruptor `pwa-del-vecino` está encendido (ver 1.4).

### 2.7 Cuando algo no funciona

| Mensaje | Qué hacer |
|---|---|
| «No pudimos verificar el código.» | Revisar el código y su vigencia; pedir uno nuevo al administrador del catálogo. |
| «Demasiados intentos…» | Esperar unos minutos. |
| «App no instalada» / «Conflicto con un paquete existente» | Desinstalar la versión anterior y volver a instalar. |
| «No hay conexión con el catálogo. Intenta de nuevo con señal.» | Buscar mejor señal e intentar de nuevo. |
| «Este teléfono no abrió el ajuste. Pide ayuda a quien instaló la app.» | Abrir el ajuste de Android a mano. |
| «Este teléfono ya no recibe actualizaciones del catálogo municipal.» | El teléfono fue dado de baja; consultar al administrador del catálogo. |

## 3. Actualizaciones

### 3.1 Cómo se actualiza la app de terreno sola

**Qué es.** El teléfono consulta el catálogo al abrir la app y cada 6 horas. Instala la versión nueva solo fuera de turno.

**Pasos.** Ninguno. Después de actualizar, abre la app desde su ícono.

**El sistema confirma.**

- En turno: «Hay una versión nueva de la app (X). Se instala al terminar el turno.»
- Tras instalar: «La app se actualizó a la versión X.»
- Si la versión es obligatoria: «Obligatoria: la central dejará de aceptar la versión que tienes.»

[CAPTURA: captura-14.webp — «Hay una versión nueva de la app (X). Se instala al terminar el turno.»]

[CAPTURA: captura-15.webp — «La app se actualizó a la versión X.»]

**Quién.** El patrullero no tiene nada que hacer; lo supervisa Informática.

### 3.2 Actualizar a mano y versión obligatoria

**Pasos.**

1. En la pantalla «Ingresa a tu turno», busca «Actualización disponible: X».
2. Toca «Actualizar ahora». La app se cierra al instalar.
3. Android muestra su instalador. En un teléfono personal siempre pregunta «¿Quieres actualizar esta app?».

[CAPTURA: captura-13.webp — aviso «Actualización disponible: X» con «Actualizar ahora»]

**Quién.** Patrullero o Informática.

### 3.3 Teléfono perdido o dado de baja

**Pasos.**

1. El administrador del catálogo toca «Dar de baja» sobre el teléfono.
2. El supervisor o el administrador usa «Revocar acceso de terreno» en «Usuarios» (ver 11.2).

**El sistema confirma.** El teléfono muestra «Tu sesión se cerró: la central revocó el acceso de este teléfono.»

[CAPTURA: captura-16.webp — «Tu sesión se cerró: la central revocó el acceso de este teléfono.»]

> [POR CONFIRMAR: el nombre exacto de los botones del panel del catálogo de actualizaciones; ese panel no está en el repositorio del sistema.]

**3.4 Qué guarda el catálogo y qué no**

> [POR CONFIRMAR: qué datos del teléfono guarda el catálogo de actualizaciones. El catálogo funcional no lo detalla.]

**3.5 Cómo se despliega una versión nueva del sistema**

Resumen para administración. Los sistemas municipales se despliegan al integrar a la rama principal: el despliegue lo hace el flujo automático, no se arma a mano. Antes de una publicación se verifican los prerrequisitos (respaldos y variables de migración). [POR CONFIRMAR: texto definitivo de esta subsección con Informática; el catálogo funcional no la desarrolla.]

### 3.6 Novedades por versión

| Versión | Qué suma |
|---|---|
| Release 2 | Código de seguimiento de la denuncia (con enlace y QR); modal «Registrar incidente» en la sala; método fuerte para administradores; restablecer el segundo factor; ingreso con huella; agrupar avisos; rol Gestión de riesgo; app de terreno 1.3.11. |
| Release 3 | Telefonía 1511 en la sala: franja de llamada entrante, lista «Llamadas del 1511» y «Registrar desde esta llamada». |

> [POR CONFIRMAR: qué significan exactamente «release 2» y «release 3» para la dirección, y el alcance de «F5b» y «3b»; el manual asume release 2 = lo que está en la rama de desarrollo y aún no en producción.]

## 4. Entrar al sistema

### 4.1 Ingreso con segundo factor

**Qué es.** Todos los funcionarios entran con correo, contraseña y un código de 6 dígitos.

**Pasos.**

1. Abre «Acceso funcionarios».
2. Escribe tu correo y tu contraseña y toca «Entrar».
3. Escribe el «Código de 6 dígitos» de tu método de verificación.
4. Toca «Verificar código».

[CAPTURA: captura-17.webp — Acceso al sistema con correo y contraseña]

[CAPTURA: captura-18.webp — Verificación en dos pasos pidiendo el código]

**El sistema confirma.** El operador y el supervisor aterrizan en la sala; la jefatura y el administrador, en el panel de gestión.

**Si algo falla.**

- «Credenciales inválidas.»: revisa correo y contraseña.
- «El código ingresado es incorrecto o ha expirado.»: espera el código siguiente de tu aplicación autenticadora y vuelve a escribirlo.

[CAPTURA: captura-19.webp — error «El código ingresado es incorrecto o ha expirado.»]

**Quién.** Operador, supervisor, jefatura, administrador.

### 4.2 Recuperar la contraseña

**Pasos.**

1. En el acceso toca «¿Olvidaste tu contraseña?».
2. Escribe tu correo y toca «Enviar enlace».
3. Abre el enlace del correo y escribe tu contraseña nueva.

**El sistema confirma.** «Si el correo está registrado, te enviamos un enlace para restablecer tu contraseña.» y, al terminar, «Tu contraseña fue restablecida. Ya puedes ingresar.»

[CAPTURA: captura-20.webp — recuperar contraseña, mensaje «Si el correo está registrado…»]

**Quién.** Todos los funcionarios.

### 4.3 Métodos de verificación y entrar con la huella

**Qué es.** Además del código, puedes registrar una llave de acceso (passkey), una aplicación autenticadora y códigos de recuperación.

**Pasos.**

1. Abre el menú de usuario y toca «Métodos de verificación».
2. Registra el método que quieras usar.

**El sistema confirma.** El método queda activo. La pantalla de ajustes de métodos solo la abre un administrador que ya pasó el segundo factor con una aplicación autenticadora o una passkey.

[CAPTURA: captura-21.webp — «Métodos de verificación» con la lista de métodos]

**Entrar con la huella en la app de terreno** (Disponible desde el release 2; app 1.3.9; interruptor `ingreso-con-huella`). Tras entrar con contraseña y código, activa la huella. Después puedes ingresar con ella; la autorización vence a los 90 días. La contraseña y el código siguen disponibles. Si se revoca el acceso del teléfono, la huella se borra.

[CAPTURA: captura-22.webp — ingreso con huella activada en la app de terreno]

**4.4 Perfil, cerrar sesión y recorrido guiado**

- **Cerrar sesión.** Menú de usuario, perfil, «Salir». El sistema vuelve a «Acceso al sistema».
- **Recorrido guiado.** El botón «Ayuda» del panel repite el tour, que marca los elementos uno por uno. Lo ven el operador, el supervisor, la jefatura y el administrador.

## 5. El vecino y la cara pública

El vecino no necesita cuenta. Esta sección también sirve a quien atiende consultas, porque muestra qué ve el vecino.

### 5.1 La portada y las preguntas frecuentes

**Qué es.** La puerta del sistema: números de emergencia (133, 132, 131 y 1511), «Cómo funciona» y los accesos.

**Pasos.**

1. Abre el sitio y lee «¿Es una emergencia en curso? Llama».
2. Lee «Cómo funciona».
3. Elige «Denunciar un hecho», «Consulta tu aviso…» o «Abrir la app del vecino» (si está encendida).
4. Para dudas, toca «¿No sabes a quién llamar? Revisa las preguntas frecuentes», luego «Números que ya conoces» y despliega la pregunta.

**El sistema confirma.** Las preguntas frecuentes están marcadas «Borrador — todavía no está validado y puede cambiar.»

[CAPTURA: captura-23.webp — portada pública con números de emergencia]

[CAPTURA: captura-24.webp — preguntas frecuentes con una pregunta abierta]

> [POR CONFIRMAR: texto legal del pie del sitio. Hoy afirma que los datos se tratan según la Ley 21.719; debe decir que el sistema está preparado para esa ley. Ver sección 13.3.]

### 5.2 Hacer una denuncia

**Pasos.**

1. Toca «Denunciar un hecho».
2. En «¿Qué está pasando?» elige el tipo de hecho.
3. En «Cuéntanos qué viste» escribe entre 10 y 2000 caracteres.
4. En «¿Cuándo ocurrió?» indica la fecha y la hora.
5. Escribe la dirección o pon el pin en el mapa.
6. Completa «Tu RUT», «Tu teléfono» y «Tu correo». Si quieres recibir correos cuando cambie el aviso, marca «Avísame por correo».
7. Toca «Enviar aviso».

[CAPTURA: captura-25.webp — formulario de denuncia con datos ficticios]

[CAPTURA: captura-26.webp — mapa de la denuncia con el pin puesto]

**El sistema confirma.** «Aviso recibido», con el texto «Recibimos tu aviso. La central lo va a revisar y, si corresponde, despacha una patrulla.», «Tu número de folio» y el estado «Recibido. La central lo está revisando.» (Disponible desde el release 2: la confirmación suma el código de seguimiento, su enlace y un QR.)

**Si algo falla.**

- «Elige el tipo de hecho para poder registrar tu aviso.»
- «Escribe tu RUT.»
- «Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-9.»
- «La ubicación está fuera de la comuna de Graneros.»
- «Recibimos varios avisos desde tu conexión. Espera un momento antes de enviar otro.»

[CAPTURA: captura-27.webp — error «Revisa tu RUT, no parece válido…»]

**Sin JavaScript o con mala conexión.** El formulario también funciona en una versión sin mapa, y entrega el mismo «Aviso recibido» con comprobante imprimible.

[CAPTURA: captura-28.webp — denuncia sin JavaScript]

**Botón «Emergencia».** Para quien no alcanza a llenar el formulario: manda la ubicación del teléfono a Seguridad Municipal. Toca «Emergencia», lee qué se envía y a quién, y confirma. El sistema crea el aviso de emergencia y muestra el comprobante con su código. El administrador puede apagar este botón desde «Interruptores del sistema».

[CAPTURA: captura-29.webp — botón «Emergencia» con su confirmación]

> Si la emergencia está ocurriendo ahora, llama al 133, 132, 131 o al 1511.

**Quién.** Vecino (Marta Soto en los ejemplos).

### 5.3 Guardar el comprobante y el código de seguimiento

**Pasos.**

1. Toca «Copiar folio». El sistema dice «Folio copiado al portapapeles.»
2. Toca «Guardar comprobante» para imprimirlo o guardarlo como PDF.
3. Disponible desde el release 2: copia el código de seguimiento de 12 caracteres (con la forma `ABCD-EFGH-JKMN`) o escanea el QR.

**El sistema confirma.** El comprobante no lleva el relato ni datos personales. El código se muestra una sola vez: guárdalo.

[CAPTURA: captura-30.webp — «Aviso recibido» con folio, código y QR]

[CAPTURA: captura-31.webp — comprobante en vista de impresión]

### 5.4 Consultar el aviso

**Con folio y RUT (versión vigente en producción).**

1. Toca «Consulta tu aviso».
2. Escribe «Folio» y «Tu RUT» y toca «Consultar».
3. El sistema muestra «Aviso 2026-000123» con el estado en palabras y «Qué ha pasado con tu aviso».
4. Si no lo encuentra: «No encontramos ese aviso — Revisa que el folio y el RUT estén bien escritos…»

[CAPTURA: captura-32.webp — consulta con folio y RUT]

**Con el código de seguimiento** (Disponible desde el release 2; reemplaza a la anterior).

1. En «¿En qué va tu aviso?» escribe el «Código de seguimiento». Son 12 letras y números que aparecen en tu comprobante; si tu código tiene 10, también sirve.
2. Toca «Consultar», o abre el enlace o el QR del comprobante o del correo.
3. El sistema muestra «Consultando tu aviso…» y el estado en palabras. Al pie dice «Solo mostramos el estado del aviso.» con el teléfono de Seguridad Municipal (1511 por defecto).

[CAPTURA: captura-33.webp — consulta con código de seguimiento]

[CAPTURA: captura-34.webp — resultado «Aviso 2026-…» con línea de tiempo]

### 5.5 Recuperar el código de una denuncia anterior

Disponible desde el release 2.

**Pasos.**

1. En la consulta, toca «¿Tu denuncia es anterior y no tienes código?» y luego «Recupera tu código de seguimiento».
2. Escribe «Folio» y «Tu RUT» y toca «Recuperar mi código».

**El sistema confirma.** Muestra el código nuevo y el estado del aviso, con la indicación «Solo para denuncias anteriores al …. Disponible hasta el …».

**Si algo falla.** «No encontramos un aviso con ese folio y ese RUT, o ya no se puede recuperar por esta vía. Llama a Seguridad Municipal.»

[CAPTURA: captura-35.webp — «Recupera tu código de seguimiento», formulario y resultado]

**5.6 Agregar un dato y recibir correos**

**Agregar un dato.** En la consulta, en «¿Conseguiste un dato más?», escribe el dato, tu RUT y toca «Agregar el dato». El sistema dice «Gracias. Tu dato quedó agregado al aviso y la central lo va a ver junto con el resto.»

**Correos.** Si marcaste «Avísame por correo», recibes un correo cada vez que cambia el estado, con el asunto «Tu aviso 2026-000123: <estado>». El correo dice «Por tu privacidad, este correo no incluye el detalle de lo que reportaste.» Desde el release 2 el enlace del correo lleva el código de seguimiento.

[CAPTURA: captura-36.webp — «¿Conseguiste un dato más?» con el dato agregado]

[CAPTURA: captura-37.webp — correo «Tu aviso 2026-…: <estado>»]

### 5.7 La app del vecino

Solo si `pwa-del-vecino` está encendido. Instalación en 2.6.

| Tarea | Pasos | El sistema confirma |
|---|---|---|
| Vincular un aviso | «Vincular un aviso con folio y RUT», escribir «Folio del aviso» y «Tu RUT», «Ver mi aviso». | El aviso queda en «Mis avisos». Error: «No encontramos un aviso con ese folio y ese RUT. Revisa los dos datos…» |
| Hacer una denuncia | «Hacer una denuncia», llenar el formulario, «Enviar aviso». | «Aviso recibido» y el aviso en «Mis avisos». |
| Seguir mis avisos | «Mis avisos», abrir un aviso. Se actualiza cada 30 segundos. | «Una patrulla va en camino.», «Llegada estimada: entre X y Y min.» Nunca muestra dónde está el móvil. Vacío: «Todavía no hay avisos en este teléfono». |
| Activar avisos y sonido | «Ajustes», «Avisarme cuando cambie mi aviso», aceptar el permiso; «Sonido». | «Te avisaremos en este teléfono cuando cambie tu aviso.» La notificación dice «Seguridad Municipal — Tu aviso tiene novedades.» |
| Responder si se resolvió | Abrir el aviso cerrado, «Responder», «¿Se resolvió tu aviso?», calificar, «Enviar respuesta». | «Gracias por tu respuesta.» o «Gracias. Lo revisará un supervisor.» |
| Cambiar o borrar la respuesta (dentro de 7 días) | «Ver o cambiar mi respuesta», «Borrar mi respuesta», «Sí, borrar mi respuesta». | «Borramos tu respuesta.» |
| Recuperar mis avisos en otro teléfono | «Recuperar tus avisos en otro teléfono», escribir el correo, abrir el enlace en el teléfono nuevo, «Abrir mis avisos en este teléfono». | «Si ese correo está en un aviso donde pediste que te avisáramos, te llegará un enlace…» El enlace vale 15 minutos y un solo uso. |
| Dejar de compartir un aviso | «Dejar de compartirlo con los otros teléfonos», «Sí, dejar de compartirlo». | «Listo. Este aviso ya no se sigue desde otros teléfonos.» |
| Olvidar este teléfono | «Ajustes», «Olvidar este teléfono», «Sí, olvidar este teléfono». | «Listo. Este teléfono ya no guarda tus avisos. Tus avisos siguen en la central.» |

[CAPTURA: captura-38.webp — app del vecino, inicio sin avisos]

[CAPTURA: captura-39.webp — app del vecino, «Mis avisos» con un aviso]

[CAPTURA: captura-40.webp — app del vecino, detalle con patrulla en camino]

[CAPTURA: captura-41.webp — app del vecino, «Ajustes» con avisos y sonido activados]

[CAPTURA: captura-42.webp — app del vecino, «¿Se resolvió tu aviso?»]

[CAPTURA: captura-43.webp — app del vecino, diálogo «Olvidar este teléfono»]

### 5.8 El enlace de ubicación para el afectado

**Qué es.** Cuando quien llama no sabe dar la dirección (Luis Carrasco en el ejemplo), la central le envía un enlace para que comparta su ubicación. Cómo lo genera la central se explica en 9.3.

**Pasos para el afectado.**

1. Abre el enlace que le llegó.
2. Toca «Compartir mi ubicación», o escribe la dirección.
3. Toca «Enviar la dirección».

**El sistema confirma.** «Ubicación recibida»: «Gracias. Ya avisamos a la Municipalidad de Graneros para que envíe ayuda a tu ubicación.» El enlace vence a los 15 minutos.

[CAPTURA: captura-44.webp — enlace «Compartir mi ubicación»]

[CAPTURA: captura-45.webp — «Ubicación recibida»]

## 6. La sala de operaciones (operador y supervisor)

La sala es la pantalla de trabajo de Camila Fuentes (operadora) y Rodrigo Álvarez (supervisor).

### 6.1 Entrar y leer la barra

**Pasos.** Ingresa (sección 4). Verás «En vivo», los contadores y el semáforo «Carga». Las pestañas son «Cola», «Tablero» y «Mapa».

**El sistema confirma.** Si se cae el canal en vivo, la barra dice «Sin conexión en vivo · actualizando cada 10 s». La sala sigue funcionando con esa actualización.

[CAPTURA: captura-46.webp — barra superior «En vivo» con contadores]

### 6.2 Confirmar o descartar avisos

**Confirmar.** En «Cola», revisa la tarjeta del aviso y toca «Confirmar». El aviso pasa a «Pendientes» y el vecino ve «Revisado. Esperando una patrulla disponible.»

**Descartar.** Toca «Descartar el aviso», escribe el «Motivo» y confirma. El vecino ve «Cerrado sin despacho.» Si no escribes motivo: «Motivo es obligatorio.»

[CAPTURA: captura-47.webp — «Cola» con un aviso por confirmar]

[CAPTURA: captura-48.webp — diálogo del motivo de descarte]

**Quién.** Operador y supervisor.

**6.3 La ficha del incidente**

Toca «Ficha». Lee el «Relato», el «Protocolo», los «Antecedentes en la cuadra» y el «Historial». Queda en la bitácora que la ficha se abrió.

[CAPTURA: captura-49.webp — ficha del incidente con protocolo]

### 6.4 Asignar, encolar, reasignar

- **Asignar.** Toca «Asignar patrulla…», elige una (el sistema sugiere la más cercana y muestra la distancia por ruta real) y toca «Asignar». La tarjeta muestra «Entregado al teléfono hh:mm» y el vecino ve «Una patrulla va en camino.» Si ninguna está libre: «No hay patrullas disponibles en este momento.»
- **Encolar.** Si la patrulla está ocupada, toca «Encolar en P-02». La tarjeta dice «En cola de P-02 (2.º)». Un pánico no se encola: «un pánico no espera en fila, se despacha ya.»
- **Reasignar o desasignar.** Toca «Reasignar…» o «Desasignar». La tarjeta muestra la patrulla nueva.

[CAPTURA: captura-50.webp — diálogo «Asignar patrulla» con la sugerida]

[CAPTURA: captura-51.webp — tarjeta «En cola de P-02 (2.º)»]

### 6.5 Registrar un incidente desde la sala: el botón «Registrar» y el modal «Registrar incidente»

> **Disponible desde el release 2.**

**Qué es.** Cuando un aviso entra por teléfono, WhatsApp, radio o mesón, la operadora lo anota sin salir de la sala. En la barra superior hay un botón rojo con el texto «Registrar»; al tocarlo se abre el modal «Registrar incidente», un formulario corto. En una pantalla de teléfono el botón se lee «Registrar» y el resto del nombre queda para el lector de pantalla. Solo lo ve quien tiene permiso para crear incidentes.

**Pasos.**

1. Toca el botón «Registrar» de la barra, o presiona la tecla **I**. Se abre el modal «Registrar incidente».
2. Elige el canal. Por defecto es «Llamada telefónica».
3. Elige el tipo de incidente: escribe 2 o 3 letras y elige de la lista.
4. Elige la «Prioridad».
5. Escribe la «Dirección»: «Escribe la calle, elige de la lista y agrega el número». Si prefieres, toca «Marcar en el mapa».
6. Indica «Cuándo ocurrió» (o elige «Ahora»).
7. Si quieres anotar al informante, abre «Informante (opcional)», que viene cerrado.
8. Toca «Registrar», o presiona **Ctrl+Enter**. Si además quieres despachar enseguida, toca «Registrar y asignar» (se ofrece solo a quien tiene permiso para despachar).

[CAPTURA: captura-52.webp — modal «Registrar incidente», vacío, con canal «Llamada telefónica»]

[CAPTURA: captura-53.webp — modal con calle sugerida y «Marcar en el mapa»]

[CAPTURA: captura-55.webp — modal «Registrar incidente» abierto en teléfono]

**El sistema confirma.** El incidente nace «Pendiente», con su folio, y aparece en todas las pantallas; la tarjeta nueva queda a la vista. Con «Registrar y asignar» se abre enseguida «Asignar patrulla».

**Si algo falla.**

- «Revisa los campos marcados: el incidente no se registró.»
- «Indica la fecha y la hora, o elige «Ahora».»
- «No hay conexión con el servidor. Lo que escribiste se conserva: vuelve a intentarlo.»
- «Esa calle no está en la lista. Escribe la dirección a mano…»

[CAPTURA: captura-54.webp — modal con el error «Revisa los campos marcados…»]

**Qué conviene saber.**

- El borrador local nunca guarda el nombre ni el teléfono del informante, caduca a las 2 horas y se borra al guardar o al cerrar sesión.
- Reintentar el mismo registro no lo duplica.
- Hay un tope de 20 registros por minuto.
- El texto de aviso al informante es provisional. [POR CONFIRMAR: texto definitivo, pendiente de validación jurídica.]

**Quién.** Operador y supervisor.

**6.6 Resolver desde la sala**

Toca «Resolver», elige una plantilla de cierre, escribe la «Nota de cierre» y toca «Resolver». El incidente queda «Resuelto» y al vecino se le pregunta si se resolvió.

[CAPTURA: captura-56.webp — diálogo «Resolver el incidente» con plantilla]

### 6.7 Buscar, filtrar, atajos y mapa

- **Buscar:** presiona «/». **Atajos:** presiona «?». **Pantalla oscura:** «Modo noche».
- Si hay filtros puestos, la sala avisa: «Hay filtros puestos: los pánicos se muestran siempre, coincidan o no.»
- **Mapa:** pestaña «Mapa», con las capas «En vivo», «Recorrido», «Calor» y «Cobertura». Las capas históricas también las ve la jefatura. El mapa dice «N móviles · M incidentes en el mapa»; si falla: «No se pudo cargar el mapa…»

[CAPTURA: captura-57.webp — atajos de teclado «?»]

[CAPTURA: captura-58.webp — mapa de la sala, capa «En vivo»]

### 6.8 Alertas de plazo, pánico, avisos de territorio y avisos ámbar

- **Plazos.** ▲ «Por vencer» y ■ «Vencido»: toca «Ver» y luego «Enterado». El «Enterado» queda registrado.
- **Pánico.** Aparece la franja «⚠ PÁNICO»: toca «Ver» y «Enterado». La franja se retira.
- **Avisos de territorio.** Por ejemplo «Móvil P-01 lleva 20 min sin reportar posición» o «salió de la comuna». Toca «Cerrar aviso».
- **Franja ámbar.** Indica que otra persona se adelantó (por ejemplo «Un incidente en estado «Asignado» no puede pasar a «Asignado».»). Toca «Cerrar».

[CAPTURA: captura-59.webp — alertas «Por vencer» y «Vencido»]

[CAPTURA: captura-60.webp — franja roja «⚠ PÁNICO»]

[CAPTURA: captura-61.webp — aviso de territorio «salió de la comuna»]

[CAPTURA: captura-62.webp — franja ámbar «otra persona se adelantó»]

### 6.9 Nota de traspaso, «Mi turno» y muro

- **Nota de traspaso.** «Escribir una novedad» y «Publicar». El sistema dice «Nota de traspaso publicada.» La escriben el operador, el supervisor y la jefatura.
- **«Mi turno».** Muestra «Despachados», «Cerrados» y «Tiempo medio de asignación».
- **Muro.** Pantalla para la pared de la sala: «Incidentes abiertos (N)» y las patrullas en turno.

[CAPTURA: captura-63.webp — nota de traspaso publicada]

[CAPTURA: captura-64.webp — «Mi turno» con datos de demostración]

[CAPTURA: captura-65.webp — muro en pantalla grande]

## 7. Telefonía 1511

> **Disponible desde el release 3.** Si tu sala no muestra la franja «Sonando» ni la columna «Llamadas del 1511», esta versión aún no está instalada. La telefonía en sí (los teléfonos y la central telefónica) es un sistema externo: el manual describe solo lo que ve la sala.

### 7.1 Cómo funciona el 1511 en la sala

Cuando alguien llama al 1511, la llamada suena en los teléfonos de la sala y, al mismo tiempo, la sala muestra una franja de aviso. Los anexos que reciben la llamada se muestran como «Sala 101» y «Guardia 102». Contestar se hace en el teléfono de la sala; el sistema solo ayuda a registrar el incidente.

### 7.2 La franja de llamada entrante «Sonando»

**Qué es.** Una franja bajo el encabezado de la sala. No es una ventana emergente: no te quita el foco ni interrumpe un formulario abierto.

**Pasos.**

1. Mira la franja: «Sonando · Llamada entrante al 1511 · <teléfono enmascarado> · Sala 101 / Guardia 102». Los segundos van corriendo.
2. Contesta en el teléfono de la sala.
3. Toca el botón «Registrar desde esta llamada». Solo lo ven quienes tienen permiso para registrar incidentes.

**El sistema confirma.** La franja desaparece al contestar y la llamada queda en la lista «Llamadas del 1511». Si el número no llegó: «Número oculto». El teléfono se muestra enmascarado.

[CAPTURA: captura-66.webp — franja «Sonando · Llamada entrante al 1511»]

[CAPTURA: captura-67.webp — franja con el botón «Registrar desde esta llamada»]

[CAPTURA: captura-68.webp — franja de llamada en pantalla de teléfono]

**Quién.** Operador y supervisor.

### 7.3 La lista «Llamadas del 1511» y las llamadas previas

**Pasos.** En el «Tablero», busca la columna «Llamadas del 1511». Cada tarjeta muestra el estado en texto (por ejemplo «Estado: Finalizada»), la «Duración», «Hablados» y «N llamadas previas de este número», que se despliega para ver las anteriores.

**El sistema confirma.** El estado siempre está escrito, nunca solo con color. La tarjeta aparece al contestar.

[CAPTURA: captura-69.webp — columna «Llamadas del 1511» con dos llamadas]

[CAPTURA: captura-70.webp — llamadas previas del mismo número desplegadas]

### 7.4 Registrar un incidente desde la llamada

**Pasos.**

1. Toca «Registrar desde esta llamada» (franja) o «Registrar incidente» (en la tarjeta de la llamada).
2. Se abre el modal «Registrar incidente» (ver 6.5) con el canal «Llamada» y el teléfono ya puesto.
3. Completa lo que falta y toca «Registrar».

**El sistema confirma.** El incidente queda vinculado a la llamada. Una llamada ya vinculada no se puede registrar de nuevo. El número completo se pide solo al abrir el modal, queda en la bitácora y nunca viaja por el canal en vivo.

[CAPTURA: captura-71.webp — modal abierto desde la llamada, canal «Llamada», teléfono precargado]

**Quién.** Operador (Camila Fuentes).

### 7.5 Transcripción en vivo de la llamada

> **Función no habilitada.** La transcripción en vivo está apagada en producción. Mientras no esté validada por Asesoría Jurídica no se usa, y este manual no describe pasos para ella.

### 7.6 Modo laboratorio y pruebas de la telefonía

Para Informática y el administrador. Con el modo laboratorio encendido, el sistema acepta solo llamadas de anexos de prueba y las marca como de prueba; las llamadas de otros anexos se rechazan. Las llamadas de prueba se purgan al terminar.

[CAPTURA: captura-75.webp — llamada de prueba marcada (modo laboratorio)]

> [POR CONFIRMAR: disponibilidad de esta función (se rotuló «3b»), cómo se enciende y qué texto exacto muestra en pantalla; el catálogo no lo detalla.]

**7.7 Plazos y purga de llamadas**

Es automático. Las llamadas sin incidente se purgan a los 180 días. Las vinculadas a un incidente pierden el teléfono y el índice al anonimizar al denunciante. [POR CONFIRMAR: el plazo de 180 días figura como propuesto en el catálogo.]

## 8. La app de terreno (patrullero)

La usa Pedro Morales desde el teléfono del móvil P-01. Instalación en la sección 2.

### 8.1 Entrar y pantalla del turno

**Pasos.**

1. En «Ingresa a tu turno» escribe «Correo» y «Contraseña» y toca «Ingresar».
2. La primera vez aparece «Para empezar», con tres tarjetas: Pánico (dos toques), Ronda y procedimiento, y Sin señal (sigue funcionando).
3. Si no hay turno abierto verás «No tienes un turno abierto»: pide a la central que lo abra y toca «Actualizar».
4. Con turno abierto, la pantalla muestra el estado («En línea» o «Sin señal»), «Patrulla y dotación» y «GPS reportando».

**El sistema confirma.** «Reportando tu posición a la central.» y «Todo enviado». Si falta el permiso: «Falta el permiso de ubicación: la central no te ve.» Error de ingreso: «Las credenciales no coinciden.»

[CAPTURA: captura-76.webp — «Ingresa a tu turno»]

[CAPTURA: captura-77.webp — «Para empezar» con tres tarjetas]

[CAPTURA: captura-78.webp — «No tienes un turno abierto»]

[CAPTURA: captura-79.webp — pantalla del turno abierto]

### 8.2 Checklist, disponibilidad y ronda

- **Checklist de salida.** Marca Radio, Chaleco, Luces y sirena, Combustible, Botiquín, Extintor y Odómetro, y toca «Registrar checklist». Confirma: «Checklist de salida registrada.» Si falta la radio o el chaleco, se avisa al supervisor.
- **Disponibilidad.** «Disponible» o «Fuera de servicio»; el cambio se ve al instante en la sala. Si tienes un incidente en curso: «Tienes un incidente en curso: termínalo o pide a la central que lo reasigne.»
- **Ronda.** «Iniciar ronda» y «Cerrar ronda». Confirma: «En curso — En calle desde hh:mm».

[CAPTURA: captura-80.webp — checklist de salida con ítems]

[CAPTURA: captura-81.webp — ronda «En curso»]

### 8.3 Recibir, ir, llegar y resolver un incidente

1. **Recibir.** Llega la notificación «Incidente asignado». Toca «Aceptar incidente». Pasa a «Aceptado» y la sala ve «Entregado al teléfono hh:mm».
2. **Ir.** Se muestra la distancia (por ejemplo «A 1,2 km · ~4 min»). Toca «Cómo llegar» para abrir la navegación.
3. **Llegar.** Toca «Llegué al lugar». Queda «En sitio» y el vecino ve «Una patrulla está en el lugar.»
4. **Resolver.** Elige «Cómo terminó», escribe «Qué pasó» (o dicta), toca «Adjuntar foto» y luego «Resolver». El vecino ve «Atendido y cerrado.» y llega el siguiente incidente de la cola.

[CAPTURA: captura-82.webp — incidente asignado con «Aceptar incidente»]

[CAPTURA: captura-83.webp — «Cómo llegar» con distancia]

[CAPTURA: captura-84.webp — resolver con desenlace y foto]

### 8.4 Pánico

Toca «PÁNICO» y luego, en «¿SEGURO? TOCA DE NUEVO», vuelve a tocar. La sala recibe un incidente «Pánico de patrulla» y muestra la franja roja (ver 6.8). Sin señal, la app avisa: «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo…»

[CAPTURA: captura-85.webp — botón «PÁNICO» armado, «¿SEGURO? TOCA DE NUEVO»]

### 8.5 Procedimientos, infracciones y patente

- **Registrar un procedimiento.** Elige el tipo, toca «Registrar procedimiento», sigue los pasos del protocolo, agrega fotos, usa «Derivar a otra unidad» si corresponde y cierra con «Cerrar procedimiento». El sistema entrega un folio. Si no hay ronda abierta: «Necesitas una ronda abierta para registrar.»
- **Cursar una infracción** (solo en turno mixto con Carabineros). «Cursar una infracción», norma, detalle y N.º de parte, y «Confirmar». Confirma: «1 infracción cursada en este procedimiento.»
- **Patente.** [POR CONFIRMAR: pasos de la lectura de patente por foto (interruptor `patente-por-foto`, PAT-15); el catálogo no los detalla.]

[CAPTURA: captura-86.webp — registrar procedimiento con pasos]

[CAPTURA: captura-87.webp — cursar una infracción]

### 8.6 Grabar la intervención y dictar

Solo con `grabacion-de-terreno` encendido. Toca «Grabar intervención» y «Detener» al terminar; «Dictar» convierte la voz en texto. La app muestra «Grabando · esta intervención queda registrada» y «Texto dictado: revísalo antes de guardar».

[CAPTURA: captura-88.webp — «Grabando · esta intervención queda registrada»]

### 8.7 Trabajar sin señal

Sigue trabajando con normalidad. La app muestra «N acciones esperando señal» y, al recuperar la conexión, «Todo enviado — No queda nada en cola.»

[CAPTURA: captura-89.webp — «1 acción esperando señal»]

### 8.8 Cerrar el turno y salir del dispositivo

- **Cerrar el turno.** «Cerrar turno», escribe el odómetro, toma la «Foto del tablero» y toca «Confirmar cierre». Confirma: «Turno cerrado. Se cerró la sesión de este teléfono.»
- **Salir del dispositivo.** «Salir del dispositivo» vuelve a «Ingresa a tu turno» y borra los datos locales.
- **Lo de hoy.** Al bajar a «Lo de hoy» se ven «Incidentes cerrados hoy», «Procedimientos cerrados hoy» y «Rondas cerradas hoy».

[CAPTURA: captura-90.webp — cerrar el turno con odómetro y foto]

## 9. El panel de gestión

### 9.1 Turnos: abrir, cambiar móvil y cerrar

- **Abrir.** «Turnos», «Nuevo»; elige «Móvil», escribe el «Odómetro inicial (km)», la «Dotación» (con exactamente un conductor) y, si corresponde, «Patrullaje mixto»; guarda. Error: «No se pudo abrir el turno — La dotación tiene que llevar exactamente un conductor.»
- **Cambiar de móvil sin cerrar el turno.** «Cambiar móvil», escribe los odómetros y confirma: «El turno sigue con el móvil P-02».
- **Cerrar.** «Cerrar turno» y «Odómetro final (km)». Confirma: «Turno cerrado — La dotación quedó libre para abrir otro turno.»

[CAPTURA: captura-91.webp — «Turnos», «Nuevo», formulario]

**Quién.** Operador, supervisor y administrador.

### 9.2 Incidentes en el panel

- **Alta por otro canal.** «Incidentes», «Nuevo»; tipo, canal, dirección con «Geocodificar» y «Quién avisa» (se guarda cifrado). Confirma: «Dirección ubicada — Revisa el punto antes de despachar.» Desde el release 2 es preferible el modal de la sala (6.5).
- **En lote.** Marca varios avisos y usa «Confirmar los seleccionados» o «Descartar los seleccionados». Confirma: «N avisos confirmados — Ya están en la cola de despacho.»
- **Patrulla de apoyo.** «Sumar apoyo» y «Sumar»; «Liberar apoyo». Confirma: «P-02 sumada de apoyo — Incidente 2026-000123.»
- **Acuse por radio.** «Aceptar» registra que la patrulla acusó recibo; «En sitio» registra la llegada.
- **Resolver.** «Resolver», «Desenlace», «Plantilla de cierre», «Nota de cierre».

[CAPTURA: captura-92.webp — lista de incidentes con pestañas y filtros]

### 9.3 Pedir ubicación al afectado

En el panel: «Más», «Pedir ubicación al afectado», «Generar» y copia el enlace. El sistema dice «Enlace generado — copialo ahora»; vence a los 15 minutos. Envíaselo a la persona (ver 5.8). En la sala este botón aparece deshabilitado («próximamente»).

### 9.4 Agrupar avisos del mismo hecho y Gestión de riesgo

> Disponible desde el release 2.

**Agrupar.** Toca «Agrupar con otro incidente» (o «Agrupar los seleccionados») y elige el caso principal. El aviso repetido se cierra como descarte con motivo y el principal muestra «Confianza»: «Un aviso», «2 fuentes» o «3 o más fuentes». El vecino sigue viendo el avance de su aviso sin el folio del caso principal. Un pánico no se agrupa. Lo hace el supervisor (necesita el permiso de cancelar) y Gestión de riesgo (solo sobre avisos aún no despachados).

**Gestión de riesgo.** Este rol ve solo las emergencias: los cinco tipos del grupo «Emergencias» (incendio en casa, incendio forestal, inundación, daños por sismo, árbol o cable caído). No ve la sala ni incidentes de otro tipo.

[CAPTURA: captura-93.webp — «Agrupar con otro incidente» y columna «Confianza»]

[CAPTURA: captura-94.webp — panel con el rol Gestión de riesgo, solo emergencias]

> [POR CONFIRMAR: quién será la persona encargada de Gestión de riesgo (la Municipalidad debe indicarlo, Ley 21.364).]

### 9.5 Flota: móviles, combustible, inventario y mantenciones

- «Móviles», «Combustible» e «Inventario»: cada uno con «Nuevo». Los móviles muestran «Señal»: «Al día», «Retrasada» o «Sin señal».
- «Mantenciones» y «Nuevo» (jefatura y administrador): actualiza el kilometraje si es mayor y alimenta la tarjeta «Vencidos / Vencen pronto».

[CAPTURA: captura-95.webp — móviles con «Señal»]

### 9.6 Supervisión

| Tarea | Pasos | El sistema confirma |
|---|---|---|
| Cancelar un incidente | «Cancelar el incidente», «Motivo», confirmar. | El vecino ve «Cerrado por la central.» |
| Revisar cierres objetados | «Respuestas de vecinos», «Leer». | Queda en la bitácora «Respuesta del vecino leída». El supervisor ve solo las respuestas «No». |
| Escuchar y retener audio | «Cronología de audio», reproducir; «Retener por procedimiento en curso», «Motivo», «Retener». | «Grabación retenida». |
| Ver la foto original | «Ver original (queda registrado)», «Motivo», «Ver original». | Queda registrado quién, cuándo y con qué motivo. |
| Reproducir un incidente cerrado | «Reproducir en la consola», «Reproducir», «Velocidad». | Recorrido del móvil e hitos. Si falta: «El rastro GPS de este incidente ya no está disponible…» |
| Revocar acceso de terreno | Ver 11.2. | «Acceso de terreno revocado». |

[CAPTURA: captura-96.webp — diálogo «Cancelar el incidente»]

[CAPTURA: captura-97.webp — «Respuestas de vecinos»]

[CAPTURA: captura-98.webp — «Cronología de audio» con retención]

[CAPTURA: captura-99.webp — «Ver original (queda registrado)»]

[CAPTURA: captura-100.webp — reproducción de un incidente cerrado]

### 9.7 Solicitudes ARCOP: mesón y resolución

Las solicitudes ARCOP son los derechos de acceso, rectificación, supresión y otros sobre datos personales.

**En el mesón (operador).**

1. Si falta, usa «Acreditar edad (ARCOP)». Confirma: «Fecha de nacimiento acreditada — Ya se puede recibir una solicitud ARCOP de esta persona.»
2. Abre «Solicitudes ARCOP», «Nuevo», anota el «RUN leído de la cédula», elige el derecho y guarda.
3. La solicitud queda «Recibida», con su plazo legal.

**Resolver (supervisor o administrador).** «Tomar», luego «Resolver» (con fundamento), «Rectificar» o «Suprimir», y «Descargar el expediente». Confirma: «Solicitud acogida.» o «Rectificación aplicada y solicitud acogida.»

**Seguimiento (jefatura).** En «Solicitudes ARCOP», el filtro «Plazo legal» lista el estado y el vencimiento.

[CAPTURA: captura-101.webp — «Solicitudes ARCOP» con plazos]

[CAPTURA: captura-102.webp — resolver ARCOP con fundamento]

### 9.8 Tipos de incidente y plantillas de cierre

- **Tipos de incidente** (supervisor y administrador): «SLA propio y protocolo». La sala aplica el plazo propio y muestra el protocolo en la ficha.
- **Plantillas de cierre** (jefatura y administrador): «Plantillas de cierre», «Nuevo». La plantilla aparece en «Resolver», en la sala y en el panel.

[CAPTURA: captura-103.webp — tipos de incidente, «SLA propio y protocolo»]

[CAPTURA: captura-104.webp — plantillas de cierre]

## 10. Jefatura: reportes e indicadores

**10.1 Escritorio del panel**

Al entrar al panel de gestión, la jefatura ve tarjetas de satisfacción, flota, ARCOP y alertas.

[CAPTURA: captura-105.webp — escritorio del panel con tarjetas]

**10.2 Reportes, tendencias y tablero de gestión**

- **Reporte de operación.** «Reporte de operación», elige «Desde» y «Hasta» y toca «Descargar histórico (CSV)». Se descarga un CSV en UTF-8. Error: «El período no puede superar los 400 días.» Lo ven la jefatura, el supervisor y el operador.
- **Tendencias.** «Tendencias» y el período: compara el período actual con el anterior por tipo de incidente.
- **Tablero de gestión** (supervisor y jefatura). Elige los meses y el «Mínimo de casos»; muestra la mediana y el percentil 90 por franja y por tipo.

[CAPTURA: captura-106.webp — reporte de operación con «Descargar histórico (CSV)»]

[CAPTURA: captura-107.webp — tendencias con comparación]

[CAPTURA: captura-108.webp — tablero de gestión]

**10.3 Respuestas de los vecinos y entrega de audio por oficio**

- **Moderar respuestas.** Toca «Leer» y luego «Aprobar para el equipo» o «Descartar». Confirma: «Aprobada para el equipo» o «Descartada».
- **Entregar una copia del audio.** «Descargar», escribe «Motivo y destinatario» y toca «Entregar copia». Se descarga por un enlace firmado y queda el registro de entregas.

[CAPTURA: captura-109.webp — «Entregar copia» del audio]

## 11. Administración del sistema

La hace Andrés Navarro.

### 11.1 Cuentas, roles y permisos

- **Crear una cuenta.** «Usuarios», «Nuevo»; nombre, correo, contraseña y «Roles». El sistema dice «Contraseña segura generada — Haz clic en el icono del ojo para verla.»
- **Editar o eliminar.** Abre la cuenta y guarda, o «Eliminar». Cambiar los roles cierra las sesiones de esa cuenta.
- **Último administrador.** El sistema no deja quitarle el rol: «No se puede quitar el rol al último administrador…»
- **Roles y permisos.** «Roles» y marca los permisos de cada uno.

[CAPTURA: captura-110.webp — «Usuarios», «Nuevo» con roles]

[CAPTURA: captura-111.webp — roles y permisos]

### 11.2 Revocar acceso de terreno y restablecer el segundo factor

- **Revocar acceso de terreno** (supervisor y administrador). «Usuarios», «Revocar acceso de terreno», «Motivo», marca las casillas y toca «Revocar». Confirma: «Acceso de terreno revocado».
- **Restablecer el segundo factor de otra cuenta** (administrador con sesión verificada por una aplicación autenticadora o una passkey). Disponible desde el release 2. «Usuarios», «Restablecer segundo factor», escribe el motivo y un código vigente. El sistema borra los métodos de la cuenta, le corta las sesiones y los tokens, y le avisa por correo. Tope de 3 intentos por hora.

[CAPTURA: captura-112.webp — «Revocar acceso de terreno»]

[CAPTURA: captura-113.webp — «Restablecer segundo factor»]

### 11.3 Auditoría y eventos

Abre «Auditoría». En la consola, «Eventos» y «Filtrar eventos». El sistema dice «N de M eventos coinciden con el filtro.»

[CAPTURA: captura-114.webp — auditoría con filtro]

### 11.4 Salud del sistema

Abre «Salud del sistema». En verde dice «Los avisos de denuncias y pánico se están entregando.» Si algo falla se pone en rojo, por ejemplo «Base de datos — No responde…». Los respaldos de la base también se ven aquí. Los demás roles tienen solo lectura.

[CAPTURA: captura-115.webp — salud del sistema en verde]

[CAPTURA: captura-116.webp — salud del sistema con una fila en rojo]

### 11.5 Interruptores, teléfono de emergencia y método fuerte

En «Interruptores del sistema» enciende o apaga cada función indicando el motivo; el cambio queda auditado. Ahí también se configura el «Teléfono de emergencia» (1511 por defecto). Disponible desde el release 2: el «Método fuerte para administradores»; al encenderlo se cierran las sesiones de los administradores y cada uno vuelve a ingresar.

[CAPTURA: captura-117.webp — interruptores del sistema y teléfono de emergencia]

### 11.6 Tours de ayuda y escritorio de la consola

- **Tours.** «Onboarding», «Nuevo» y «Previsualizar».
- **Escritorio de la consola.** Al abrir `/consola` se ven «Cuentas con acceso», «Eventos de hoy» y «Entorno».

[CAPTURA: captura-118.webp — tours de ayuda]

## 12. Lo que el sistema hace solo

**12.1 Escalamientos y alertas**

- **Avisos sin atender.** Se envía un correo «Aviso sin atender · Folio 2026-000123» a la central y al escalón superior.
- **Patrullas sin señal o detenidas.** Aviso en la sala y notificación.
- **Cruce del límite comunal.** «Móvil P-01 salió de la comuna».
- **Checklist incompleto.** Notificación al supervisor y al administrador con el turno y los ítems que faltan.

[CAPTURA: captura-120.webp — correo «Aviso sin atender»]

**12.2 Avisos en vivo y cola automática**

La sala se actualiza al instante; el vecino recibe correo y notificación «Tu aviso tiene novedades.» Cuando el patrullero resuelve, el siguiente de su cola se le entrega y el teléfono suena con un nuevo «Incidente asignado».

**12.3 Cierres, respaldos y cámaras**

- Los turnos olvidados se cierran solos a las 16 horas, con el estado «Cerrado automáticamente».
- La base de datos se respalda; el estado se ve en «Salud del sistema».
- Con `eventos-de-camaras` encendido, las cámaras crean incidentes por el canal «Cámara», con una miniatura.

**12.4 Fotos, audios y transcripciones**

- Las fotos de terreno se limpian de datos EXIF, se sugiere la patente y se hace una copia difuminada.
- Los audios y dictados se transcriben y aparecen en la «Cronología de audio» (supervisor y jefatura).

**12.5 Borrado y anonimización por plazo**

Cada noche el sistema anonimiza y borra lo que cumplió su plazo: «Audio borrado por plazo de conservación» y fichas antiguas sin los datos del denunciante. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.

## 13. Privacidad y seguridad

**13.1 Qué ve y qué nunca ve el vecino**

El vecino ve solo el estado de su aviso en palabras: no ve dónde está el móvil, ni el relato de otras personas, ni el folio de un caso principal al que se agrupó su aviso. El comprobante y los correos no llevan el relato ni datos personales. La app del vecino no muestra la ubicación de las patrullas.

**13.2 Qué datos se guardan, cuánto tiempo y cómo se borran**

- Los datos del informante y del denunciante se guardan cifrados.
- El borrador de «Registrar incidente» no guarda nombre ni teléfono y caduca a las 2 horas.
- Las llamadas del 1511 sin incidente se purgan a los 180 días.
- Cada noche se anonimizan y borran las fichas y los audios que cumplieron su plazo.
- Ver la foto original o escuchar un audio queda registrado con el motivo.

> [POR CONFIRMAR: tabla de plazos de conservación por tipo de dato; el catálogo solo indica el plazo de las llamadas y el borrado nocturno.]

### 13.3 Marco legal

El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Hoy rige la Ley 19.628. Los textos del sitio público que mencionan la Ley 21.719 se están corrigiendo para decir lo mismo.

[CAPTURA: captura-119.webp — pie del sitio público con el texto legal corregido]

## Anexo A. Archivos que genera el sistema

| Archivo | Quién lo recibe |
|---|---|
| Comprobante del aviso (PDF del navegador) con código y QR (código y QR desde el release 2) | Vecino |
| Correo de cambio de estado del aviso | Vecino |
| Correo de recuperación de avisos | Vecino |
| Enlace de ubicación | Afectado |
| Histórico en CSV (reporte de operación) | Jefatura, supervisor, operador |
| Expediente ARCOP en JSON | Supervisor, administrador |
| Copia de audio por enlace firmado | Jefatura |
| Foto original | Supervisor, jefatura |
| Correo de escalamiento «Aviso sin atender» | Central y escalón superior |
| App de terreno (APK firmada) | Informática |

## Anexo B. Glosario

| Término | Significado |
|---|---|
| ARCOP | Derechos de acceso, rectificación, supresión, oposición y portabilidad sobre datos personales. |
| Folio | Número correlativo del aviso, por ejemplo 2026-000123. |
| Código de seguimiento | 12 letras y números que permiten consultar el aviso (release 2). |
| Móvil | Vehículo de patrullaje, por ejemplo P-01. |
| Dotación | Personas asignadas a un móvil en un turno; lleva exactamente un conductor. |
| Ronda | Recorrido de patrullaje que se inicia y se cierra en la app de terreno. |
| Procedimiento | Intervención registrada con pasos de protocolo, fotos y folio. |
| SLA | Plazo máximo de atención de un tipo de incidente. |
| MFA | Segundo factor de autenticación. |
| APK | Archivo de instalación de una app Android. |
| Franja | Barra de aviso que aparece en la sala bajo el encabezado. |

## Anexo C. Números de emergencia

| Número | Servicio |
|---|---|
| 133 | Carabineros |
| 132 | Bomberos |
| 131 | Ambulancia |
| 134 | Policía de Investigaciones |
| 1511 | Seguridad Municipal |

> [POR CONFIRMAR: qué servicio corresponde a cada número 132 y 134 en el sitio público; el catálogo funcional nombra los números pero no su servicio. Los de esta tabla son los números nacionales usuales.]

## Anexo D. Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---|---|
| «Credenciales inválidas.» | Revisar correo y contraseña; si no recuerdas la contraseña, usar «¿Olvidaste tu contraseña?». |
| «El código ingresado es incorrecto o ha expirado.» | Escribir el código vigente de la aplicación autenticadora. |
| «Las credenciales no coinciden.» (app de terreno) | Revisar correo y contraseña. |
| «No tienes un turno abierto» | Pedir a la central que abra el turno y tocar «Actualizar». |
| «Falta el permiso de ubicación: la central no te ve.» | Activar la ubicación en «Preparar este teléfono». |
| «Tienes un incidente en curso: termínalo o pide a la central que lo reasigne.» | Terminar el incidente antes de cambiar de estado. |
| «Necesitas una ronda abierta para registrar.» | Tocar «Iniciar ronda». |
| «Revisa los campos marcados: el incidente no se registró.» | Corregir los campos marcados en el modal «Registrar incidente». |
| «No hay conexión con el servidor. Lo que escribiste se conserva: vuelve a intentarlo.» | Esperar la conexión y repetir; no se pierde lo escrito. |
| «Sin conexión en vivo · actualizando cada 10 s» | La sala sigue actualizándose; avisar a Informática si persiste. |
| «No hay patrullas disponibles en este momento.» | Encolar en una patrulla ocupada o esperar. |
| «Motivo es obligatorio.» | Escribir el motivo. |
| «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo…» | Buscar señal; el aviso se reenvía solo. |
| «El período no puede superar los 400 días.» | Acortar el rango del reporte. |

## Anexo E. Manuales por rol

Ruta de lectura sugerida para cada persona.

| Rol | Lee |
|---|---|
| Vecino | 5 y Anexo C |
| Afectado | 5.8 |
| Operador | 4, 6, 7, 9.1 a 9.3 y 12 |
| Supervisor | 4, 6, 7, 9, 10.2 y 11.2 |
| Patrullero | 2.5, 3, 4.3 y 8 |
| Jefatura | 4, 9.5 a 9.8 y 10 |
| Administrador | 4, 9, 11, 12 y 13 |
| Informática | 2, 3 y 7.6 |
| Gestión de riesgo | 4 y 9.4 |
