# Manual de usuario del sistema Seguridad Graneros

## Cómo leer este manual

Este manual explica, de punta a punta, cómo se usa el sistema de despacho de la Dirección de Seguridad Pública de la Municipalidad de Graneros: desde instalar la aplicación en el teléfono de la patrulla hasta medir el servicio al final del mes. El vecino avisa, la central despacha, la patrulla resuelve desde su teléfono y la jefatura mide el servicio. Todo queda registrado y auditado.

> **Borrador de prueba.** Las imágenes todavía no están insertadas: cada lugar donde irá una captura de pantalla tiene un marcador `[CAPTURA: …]`. Los datos que el manual no pudo confirmar llevan la marca `[POR CONFIRMAR: …]`.

**Convenciones**

- Cada tarea se explica con el mismo orden: **Qué es**, **Pasos**, **El sistema confirma** y **Quién**.
- Los textos entre comillas angulares, como «Confirmar», son los que aparecen en pantalla. Se escriben tal cual.
- Las funciones que se publicaron después de la primera versión dicen la fecha en que llegaron. La única sección con funciones que todavía no están instaladas es la 7 (Telefonía 1511).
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
6. Suena el 1511: Camila registra el incidente de Luis Carrasco (secciones 6.5 y 7). La franja «Sonando» todavía no está publicada (ver 7).
7. Luis comparte su ubicación por un enlace (sección 5.8).
8. Pedro resuelve el incidente; Marta ve «Atendido y cerrado.» y responde si quedó conforme.
9. Si una patrulla pide ayuda con el botón de pánico, la sala ve una franja roja y marca «Enterado (confirmado por radio)».
10. Se cierra el turno, se traspasa la novedad y la jefatura revisa los reportes. Cada noche el sistema anonimiza y borra lo que ya cumplió su plazo (sección 12).

[CAPTURA: captura-46.webp — barra superior «En vivo» de la sala con contadores]

### 1.2 Las superficies del sistema

| Superficie | Quién la usa | Para qué sirve |
|---|---|---|
| Sitio público | Vecino, sin cuenta | Números de emergencia, denuncia ciudadana y consulta del aviso (a la consulta se llega desde la pantalla de denuncia o por dirección web; ver 5.1). |
| App del vecino | Vecino | Seguir sus avisos desde el teléfono. Se muestra solo si está encendida (ver 1.4). |
| Enlace de ubicación | Afectado | Compartir su ubicación sin crear cuenta. Vence a los 15 minutos. |
| Sala de operaciones | Operador, supervisor | Recibir, confirmar, despachar y resolver incidentes. |
| Panel de gestión | Operador, supervisor, jefatura, administrador | Turnos, flota, reportes, solicitudes ARCOP, cuentas y auditoría. |
| App de terreno | Patrullero | Recibir incidentes, llegar, resolver y pedir ayuda. Funciona con o sin señal. |
| Telefonía 1511 | Operador, supervisor | Franja de llamada entrante y lista de llamadas en la sala. Todavía no está instalada: se publica con la próxima versión de la sala. |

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

> La transcripción en vivo de la llamada todavía no se puede encender: no hay ningún interruptor para ella en «Interruptores del sistema». Viene con la próxima versión de la sala (ver 7.5).

> Al 5 de diciembre de 2026, en producción: la **app del vecino** (`pwa-del-vecino`) está **apagada** y la **denuncia en la página nueva** (`denuncia-en-react`) está **apagada**. Lo que el vecino usa hoy es el formulario simple de denuncia; la app del vecino todavía no está instalada para nadie.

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
4. Abre el archivo descargado (APK). Si el teléfono avisa que no puede instalarlo, toca «Configuración» y activa «instalar apps desconocidas» para tu navegador.
5. Toca «Instalar». Si aparece una advertencia de Play Protect, usa «Instalar de todos modos» solo si verificaste la huella sha256 del archivo.

[CAPTURA: captura-1.webp — página «Instalar la app de terreno» con el código ya escrito]

> **Ojo al pie de esta imagen.** La página `/instalar` pertenece al catálogo de apps municipales de la Municipalidad, que es otro sistema y no este (ver la nota al final de esta sección). Su pie todavía dice «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide»: es el texto legal viejo, porque la Ley 21.719 no está en vigor hasta el 15 de octubre de 2027. Está pendiente de corrección en ese sistema (ver 13.3).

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

> La app de terreno vigente es la **1.3.13** (5 de diciembre de 2026). La página `/instalar` es del sistema de dispositivos de la Municipalidad, no de este sistema. La guía vigente es «Puesta en marcha de un teléfono de patrulla» (`docs/manual/roles/puesta-en-marcha-telefono.md`, §2).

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

En teléfonos Xiaomi, Samsung, OPPO, realme, OnePlus, Huawei y Honor aparece además el paso «Inicio automático»: actívalo en los ajustes de la marca y toca «Ya lo activé».

[CAPTURA: captura-8.webp — tarjeta «Preparar este teléfono» con ítems en «Falta»]

[CAPTURA: captura-10.webp — paso «Inicio automático» de una marca]

**El sistema confirma.** «Todo listo: este teléfono está preparado para el turno.»

[CAPTURA: captura-9.webp — «Todo listo: este teléfono está preparado para el turno.»]

**Si algo falla.** «Este teléfono no abrió el ajuste. Pide ayuda a quien instaló la app.»

**Quién.** Informática.

> La guía de «Inicio automático» viene con la app 1.3.12 y con las posteriores.

### 2.5 Probar que todo quedó bien

1. Ingresa con la cuenta del patrullero (ver sección 8.1).
2. Comprueba que la cabecera diga «En línea» y «GPS ok».
3. Bloquea el teléfono 5 minutos y verifica con la central que el móvil se mueve en el mapa de la sala.
4. Pide a la central un incidente de prueba y comprueba que el teléfono suena aunque esté bloqueado.

**El sistema confirma.** Cabecera «GPS ok» y «Al día»; la central ve el móvil moverse.

[CAPTURA: captura-11.webp — cabecera «EN LÍNEA» y «GPS ok»]

### 2.6 Instalar la app del vecino en el teléfono

**Qué es.** La app del vecino se instala desde el navegador, sin tienda.

**Pasos.**

1. En el sitio público toca «Abrir la app del vecino».
2. En Android, toca «Instalar la app». En iPhone, toca «Cómo instalar en iPhone»: usa Compartir y luego «Agregar a inicio».

**El sistema confirma.** El ícono queda en la pantalla de inicio. Cuando hay una versión nueva, la app dice «Hay una versión nueva de la app.» con el botón «Actualizar». Sin internet muestra «Sin conexión» y, debajo, «No pudimos cargar tus avisos porque este teléfono no tiene internet en este momento.»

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

> La versión publicada es la **1.3.13** (5 de diciembre de 2026) y ya está sincronizada al servidor que entrega la app, que sirve esa misma versión. Por eso un teléfono que quedó en una versión anterior (1.3.11 o 1.3.12) ve el aviso «Hay una versión nueva de la app» hasta que la instala.
>
> **La 1.3.13 no es obligatoria.** El servidor la entrega marcada como «se puede omitir»: **no rechaza los APK viejos**, de modo que un teléfono que no actualiza sigue entrando en turno. El aviso «Obligatoria: la central dejará de aceptar la versión que tienes.» no aparece hoy, con ninguna versión publicada.

[CAPTURA: captura-14.webp — «Hay una versión nueva de la app (X). Se instala al terminar el turno.»]

[CAPTURA: captura-15.webp — «La app se actualizó a la versión X.»]

**Quién.** El patrullero no tiene nada que hacer; lo supervisa Informática.

### 3.2 Actualizar a mano y versión obligatoria

**Pasos.**

1. En la pantalla «Ingresa a tu turno», busca «Actualización disponible: X».
2. Toca «Actualizar ahora». La app se cierra al instalar.
3. Android muestra su instalador. En un teléfono personal siempre pregunta «¿Quieres actualizar esta app?».

[CAPTURA: captura-13.webp — aviso «Actualización disponible: X» con «Actualizar ahora»]

> Al 5 de diciembre de 2026 ninguna versión publicada es obligatoria: la 1.3.13 se puede omitir y el servidor no rechaza los APK viejos (ver 3.1).

**Quién.** Patrullero o Informática.

### 3.3 Teléfono perdido o dado de baja

**Pasos.**

1. El administrador del catálogo toca «Dar de baja» sobre el teléfono.
2. El supervisor o el administrador usa «Revocar acceso de terreno» en «Usuarios» (ver 11.2).

**El sistema confirma.** El teléfono muestra «Tu sesión se cerró: la central revocó el acceso de este teléfono.»

[CAPTURA: captura-16.webp — «Tu sesión se cerró: la central revocó el acceso de este teléfono.»]

> El panel del catálogo de actualizaciones se llama «Teléfonos». Los botones son: «Emitir código de inscripción» (para dar de alta un teléfono), «Dar de baja» (para darlo de baja) y, en el diálogo del código, «Copiar enlace» y «Listo, ya lo anoté».
>
> Para dar de alta un teléfono: elige si el teléfono es municipal o personal, escribe un alias (sin nombre de persona, por ejemplo «Móvil 3 – teléfono A») y, si es municipal, el n.º de inventario. El código, su QR y su enlace de instalación se muestran **una sola vez** y vencen a las 24 horas. Entrégalos sólo a quien inscribe el teléfono.

**3.4 Qué guarda el catálogo y qué no**

**Qué guarda.** Un alias de trabajo (sin nombre de persona, por ejemplo «Móvil 3 – teléfono A»), si el teléfono es municipal o personal, el canal de actualización, la versión instalada, el nivel de Android y, solo en los municipales, el modelo y el n.º de inventario. El código de inscripción se guarda **cifrado como huella**, nunca en claro; también se guarda la huella (no la dirección) de la IP desde la que se usó.

**Qué no guarda.** Ni el RUT, ni el nombre, ni el teléfono de quien lo usa; y en un teléfono personal **no** se guarda el modelo. Al dar de baja, se borran los datos de uso y sólo queda la huella del token, para poder responder que el teléfono ya no está.

**3.5 Cómo se despliega una versión nueva del sistema**

**Qué es.** Los sistemas municipales se despliegan al integrar a la rama principal: el despliegue lo hace el flujo automático, no se arma a mano. Antes de una publicación se verifican los prerrequisitos (respaldos y variables de migración).

**Pasos.**

1. Nada se instala a mano: cuando una versión queda aprobada, se integra a la rama principal (`main`) y el sistema la despliega solo: el flujo automático espera a que el CI de esa rama termine en verde y despliega el commit que lo pasó, nunca en paralelo con él. No hay una hora fija: el despliegue ocurre en cuanto termina el CI.
2. Antes de tocar nada se toma un **respaldo** de la base de datos y se comprueba que ese respaldo sirve.
3. Si la versión trae cambios de estructura en la base, el despliegue **se detiene** y avisa: esos cambios se aplican en una ventana acordada, con su propia revisión. Nunca se aplican solos.
4. El despliegue levanta la versión nueva, comprueba que la central esté sana y deja el sistema en servicio. Si algo falla, vuelve solo a la versión anterior y avisa. Ojo: volver la imagen anterior no deshace una migración que ya se aplicó; si la versión nueva traía cambios de estructura, la base queda en la versión nueva y hay que corregirla a mano.
5. La app de terreno (el APK del teléfono) es un caso aparte: se publica como una versión numerada (la última al 5 de diciembre de 2026 es la **1.3.13**) y cada teléfono la baja por su cuenta desde el catálogo de actualizaciones, sin que nadie tenga que ir a instalarla.
6. Después del despliegue se revisan los indicadores de salud del sistema; si algo sale mal, el personal de Informática lo ve en el panel «Salud del sistema».
7. En cada despliegue se borran los respaldos con más de 37 días, para no dejar copias de datos de vecinos por más tiempo del necesario.

**Quién.** Informática.

### 3.6 Novedades por versión

Las versiones se nombran por el día en que se publicaron. La app del terreno lleva su propio número de versión: la última es la **1.3.13**, del 5 de diciembre de 2026. El resto del sistema se actualiza solo, sin que nadie tenga que hacer nada.

| Versión | Qué suma |
|---|---|
| 5 de diciembre de 2026 | La acreditación presencial de cédula deja de guardar un número que se podía reconstruir. |
| 5 de diciembre de 2026 (app de terreno 1.3.13) | La evidencia de la acreditación presencial deja de guardar el RUN, ni siquiera como hash reversible; el tipo de documento se valida contra una lista cerrada en el servidor; el texto legal del pie del sitio y del formulario de denuncia pasa a la Ley 19.628, la que rige hoy; el paquete `laravel-muni-shared` sube a 1.27.3 y ya no acepta un RUN en la bitácora de evidencia; el comando `privacidad:comprobar-evidencia-cedula` para el municipio; la app de terreno 1.3.13. |
| 4 de diciembre de 2026 (app de terreno 1.3.12) | El código de seguimiento de la denuncia, con su enlace y su QR; el modal «Registrar incidente» en la sala; el método fuerte para administradores; el restablecimiento del segundo factor; el ingreso con la huella; la agrupación de avisos del mismo hecho; el rol Gestión de riesgo; la app de terreno 1.3.12. |
| Todavía no está | La telefonía 1511 en la sala (franja «Sonando», lista «Llamadas del 1511» y «Registrar desde esta llamada»), la transcripción en vivo de la llamada y el modo laboratorio de telefonía. Se cuentan en la sección 7. |

**5 de diciembre de 2026**

- **Qué se agregó.** En la acreditación presencial de cédula (panel, «Solicitudes ARCOP») el sistema dejó de guardar el número de cédula del vecino en una forma que se podía volver a obtener. Ahora comprueba que el número coincide con el documento registrado y guarda solo quién acreditó y que coincidió.
- **Quién lo usa.** El administrador y el supervisor que resuelven solicitudes ARCOP, y quien revise la auditoría.
- **Qué cambia para él.** En pantalla nada: el resultado es el mismo. Lo que cambia es que la cédula del vecino no queda guardada en una forma reconstruible.

**5 de diciembre de 2026 (app de terreno 1.3.13)**

- **Qué se agregó.**
  - La **evidencia de la acreditación presencial** ya no guarda el RUN del vecino, ni siquiera como un hash que se pudiera revertir: el servidor comprueba que el número coincide con el documento registrado y guarda solo quién acreditó y que coincidió.
  - El **tipo de documento** con que se acreditó la edad se valida contra una **lista cerrada en el servidor** («Cédula de identidad», «Pasaporte», «Certificado de nacimiento», «Otro documento oficial»): ya no se puede escribir un número de documento en el registro de evidencia.
  - El **texto legal del sitio** cambió: el pie del sitio y el marco de la denuncia ya no dicen que los datos «se tratan según la Ley 21.719», sino que se tratan conforme a la **Ley 19.628**, la que rige hoy, y que el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (ver 13.3).
  - El paquete **laravel-muni-shared** sube de 1.26.0 a 1.27.3: ahora el propio paquete rechaza que se escriba un RUN en la bitácora de evidencia.
  - El comando **`privacidad:comprobar-evidencia-cedula`** para el municipio, con las fases `previa`, `posterior`, `limpiar` e `historicas`.
  - La **app de terreno 1.3.13**, que es el mismo binario que la 1.3.12 con el número de versión subido.
- **Quién lo usa.**
  - El vecino: el texto legal del pie del sitio y del formulario de denuncia.
  - El operador y el supervisor que resuelven solicitudes ARCOP: la acreditación de edad, que ya no deja el RUN guardado.
  - El administrador: la auditoría, que ya no encuentra el RUN ni un hash reversible.
  - Informática y el municipio: el comando `privacidad:comprobar-evidencia-cedula`.
  - El patrullero: la app 1.3.13, que no cambia nada de lo que hace.
- **Qué cambia para él.**
  - El vecino ve un texto legal distinto en el pie del sitio y en el formulario de denuncia; la denuncia, en sí, no cambia.
  - Quien resuelve una solicitud ARCOP no ve cambios en pantalla: lo que cambia es que la evidencia ya no guarda el RUN.
  - Quien audita ya no puede reconstruir el RUN de una acreditación: antes podía hacerlo por fuerza bruta.
  - El patrullero no tiene que hacer nada: la app 1.3.13 es la misma que ya usaba, con el número de versión nuevo.

**4 de diciembre de 2026 (app de terreno 1.3.12)**

- **Qué se agregó.**
  - El vecino recibe, junto al folio, un **código de seguimiento** de 12 caracteres, un enlace y un QR. Con ese código consulta su aviso sin escribir su RUT, y puede recuperar el código de una denuncia anterior.
  - En la sala aparece el botón rojo **«Registrar»**, que abre el modal **«Registrar incidente»** (ver 6.5).
  - El administrador puede **restablecer el segundo factor** de otra cuenta (ver 11.2).
  - El **método fuerte para administradores** (ver 11.5): al encenderlo, cada administrador vuelve a ingresar y sus sesiones abiertas se cierran.
  - La **agrupación de avisos del mismo hecho** (ver 9.4).
  - El **rol Gestión de riesgo** (ver 9.4).
  - La **app de terreno 1.3.12**, con la guía «Inicio automático» para los teléfonos Xiaomi, Samsung, OPPO, realme, OnePlus, Huawei y Honor (ver 2.4) y con el acceso con la huella (ver 4.3).
- **Quién lo usa.**
  - El vecino: el código de seguimiento y la consulta del aviso.
  - El operador y el supervisor de la sala: el modal «Registrar incidente» y la agrupación de avisos.
  - El administrador: el restablecimiento del segundo factor, el método fuerte y el rol Gestión de riesgo.
  - El patrullero: la app 1.3.12, la huella y la guía «Inicio automático».
- **Qué cambia para él.**
  - El vecino ya no necesita su RUT para volver a ver su aviso, y su código no queda pegado a su cédula.
  - La operadora ya no tiene que salir de la sala para anotar un aviso que llega por teléfono, radio, WhatsApp o mesón.
  - El administrador puede recuperar el acceso de un funcionario sin pedirle la contraseña.
  - El patrullero puede entrar con la huella y dejar de perder el turno cuando el sistema del teléfono lo manda a segundo plano.

## 4. Entrar al sistema

### 4.1 Ingreso con segundo factor

**Qué es.** Todos los funcionarios entran con correo, contraseña y un código de 6 dígitos.

**Pasos.**

1. En el sitio público, abre el botón «Acceso funcionarios»; la pantalla de ingreso se titula «Acceso al sistema».
2. Escribe tu correo y tu contraseña y toca «Entrar».
3. En «Verificación en dos pasos» escribe el «Código de 6 dígitos» de tu método de verificación.
4. Toca «Verificar e ingresar».

[CAPTURA: captura-17.webp — Acceso al sistema con correo y contraseña]

[CAPTURA: captura-18.webp — Verificación en dos pasos pidiendo el código]

**El sistema confirma.** El operador y el supervisor aterrizan en la sala; la jefatura y el administrador, en el panel de gestión.

**Si algo falla.**

- «Credenciales inválidas.»: revisa correo y contraseña.
- «El código ingresado es incorrecto o ha expirado.»: espera el código siguiente de tu aplicación autenticadora y vuelve a escribirlo. Si no llegó, toca «Enviar otro código»; si no eres tú, «¿No eres tú? Cerrar sesión».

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

**Entrar con la huella en la app de terreno** (app 1.3.10 o posterior; interruptor `ingreso-con-huella`, que enciende el administrador). Tras entrar con contraseña y código, activa la huella. Después puedes ingresar con ella; la autorización vence a los 90 días. La contraseña y el código siguen disponibles. Si se revoca el acceso del teléfono, la huella se borra.

[CAPTURA: captura-22.webp — ingreso con huella activada en la app de terreno]

**4.4 Perfil, cerrar sesión y recorrido guiado**

- **Cerrar sesión.** Abre «Mi Perfil» y toca «Salir». El sistema vuelve a «Acceso al sistema».
- **Recorrido guiado.** El botón «Ayuda» del panel repite el tour, que marca los elementos uno por uno. Lo ven el operador, el supervisor, la jefatura y el administrador.

## 5. El vecino y la cara pública

El vecino no necesita cuenta. Esta sección también sirve a quien atiende consultas, porque muestra qué ve el vecino.

### 5.1 La portada y las preguntas frecuentes

**Qué es.** La puerta del sistema: números de emergencia (133, 132, 131 y 1511), «Cómo funciona» y los accesos.

**Pasos.**

1. Abre el sitio y lee «¿Es una emergencia en curso? Llama».
2. Lee «Cómo funciona».
3. Elige «Denunciar un hecho» o «Cómo funciona». La portada no tiene ningún acceso a la consulta del aviso: se llega desde el panel lateral de la pantalla de denuncia («Ver en qué va mi aviso») o escribiendo la dirección web `…/consultar` (ver 5.4). Tampoco aparece «Abrir la app del vecino» mientras su interruptor siga apagado (ver 1.4).
4. Para dudas, toca «¿No sabes a quién llamar? Revisa las preguntas frecuentes», luego «Números que ya conoces» y despliega la pregunta.

**El sistema confirma.** La página de preguntas frecuentes lleva arriba un aviso «Borrador» que dice que está pendiente de revisión por la Dirección de Seguridad Pública, y que lo marcado como «[POR CONFIRMAR]» todavía no está validado y puede cambiar.

[CAPTURA: captura-23.webp — portada pública con números de emergencia]

[CAPTURA: captura-24.webp — preguntas frecuentes con una pregunta abierta]

> El pie del sitio dice: «Los datos personales que se entregan en este sistema se tratan conforme a la Ley 19.628, solo para el aviso que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.»
> (El pie del formulario de denuncia dice lo mismo, con su redacción propia: «Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 19.628 sobre protección de datos personales. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Puedes pedir acceder a ellos o rectificarlos ante la Municipalidad de Graneros.»; ver sección 13.3.)

> **Tema de color.** El sitio público se muestra **solo en tema claro**: no cambia de colores cuando el sistema del teléfono o del computador está en modo oscuro. La zona de acceso de funcionarios (`/login`) sí tiene el conmutador de tema; el modo oscuro existe en el panel, no en la landing.

> **Pendiente (5 de diciembre de 2026).** En la portada no hay ningún enlace a la consulta del aviso: hoy se llega a ella desde el panel lateral de la pantalla de denuncia («Ver en qué va mi aviso») o escribiendo la dirección web. La Dirección tiene que decidir si se publica en la portada un acceso «Consulta tu aviso con tu código de seguimiento». Este manual describe el estado real de hoy, no el de esa decisión pendiente.

### 5.2 Hacer una denuncia

**Pasos.**

1. Toca «Denunciar un hecho».
2. En «¿Qué está pasando?» elige el tipo de hecho.
3. En «Cuéntanos qué viste» escribe entre 10 y 2000 caracteres.
4. En «¿Cuándo ocurrió?» marca «Está pasando ahora», «Hoy, más temprano» u «Otro día». Si elegiste «Otro día», escribe la fecha en «¿Qué día? (solo si fue otro día)». El formulario **no pide la hora**.
5. Escribe la dirección en «Dirección o referencia», cuya pista dice «Calle y número, o una referencia cercana». El formulario **no tiene mapa**: la dirección es texto libre.
6. Si quieres adjuntar imágenes, usa el campo «Fotos del hecho (opcional, hasta 3, 8 MB cada una)». El sistema avisa «Les quitamos los datos de ubicación del archivo».
7. Completa «Tu RUT», «Tu teléfono» y «Tu correo» (el correo es opcional). Si quieres recibir correos cuando cambie el aviso, marca la casilla «Avísame por correo cuando la central revise mi aviso, cuando una patrulla vaya en camino y cuando se cierre.» Debajo dice: «Solo el folio y el estado, nunca el relato. Puedes darte de baja desde cualquiera de esos correos.»
8. Toca «Enviar aviso».

[CAPTURA: captura-25.webp — formulario de denuncia con datos ficticios]

[CAPTURA: captura-26.webp — PENDIENTE DE REHACER: la imagen anterior mostraba un mapa con el pin puesto, mapa que el formulario ya no tiene; debe reemplazarse por el campo «Dirección o referencia» de la denuncia]

**El sistema confirma.** «Aviso recibido», con el texto «Recibimos tu aviso. La central lo va a revisar y, si corresponde, despacha una patrulla.», «Tu número de folio» y el estado «Recibido. La central lo está revisando.» La confirmación además suma el código de seguimiento, su enlace y un QR.

**Si algo falla.**

El formulario tiene **validación del navegador**: si falta el tipo de hecho, la descripción (10 caracteres como mínimo), la dirección, el RUT, el teléfono o la marca de «¿Cuándo ocurrió?», el navegador **no deja enviar** y muestra su propio mensaje, en el idioma del navegador. **Hoy esos mensajes no están en español**: el vecino ve textos nativos como «Please fill out this field».

Los literales que devuelve el **servidor**, y que solo ve el vecino cuando el navegador no los intercepta (por ejemplo, con JavaScript deshabilitado o con una recarga de la página), son:

- «Elige el tipo de hecho para poder registrar tu aviso.»
- «Escribe tu RUT.»
- «Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-5.»
- «La ubicación está fuera de la comuna de Graneros.»
- «Recibimos varios avisos desde tu conexión. Espera un momento antes de enviar otro.»

[CAPTURA: captura-27.webp — error «Revisa tu RUT, no parece válido…»]

> **Pendiente de decisión (5 de diciembre de 2026).** Mientras el formulario valide en el navegador, el vecino ve los mensajes nativos, en inglés. Si la Dirección quiere que todos los mensajes del formulario se lean en español, hay que quitar la validación del navegador (`required`) o desactivarla (`novalidate`) y mostrar en pantalla los mensajes del servidor. Hoy no está decidido.

**Sin JavaScript o con mala conexión.** El formulario es un formulario de servidor: no necesita JavaScript para enviarse y entrega el mismo «Aviso recibido» con comprobante imprimible.

[CAPTURA: captura-28.webp — denuncia sin JavaScript]

**Botón «Emergencia».** Para quien no alcanza a llenar el formulario: manda la ubicación del teléfono a Seguridad Municipal. Toca «Emergencia», lee qué se envía y a quién, y confirma. El sistema crea el aviso de emergencia y muestra el comprobante con su código. El administrador puede apagar este botón desde «Interruptores del sistema».

[CAPTURA: captura-29.webp — botón «Emergencia» con su confirmación]

> Si la emergencia está ocurriendo ahora, llama al 133, 132, 131 o al 1511.

**Quién.** Vecino (Marta Soto en los ejemplos).

### 5.3 Guardar el comprobante y el código de seguimiento

**Pasos.**

1. Toca «Copiar folio». El sistema dice «Folio copiado al portapapeles.»
2. Toca «Guardar comprobante» para imprimirlo o guardarlo como PDF.
3. Copia el código de seguimiento de 12 caracteres (con la forma `ABCD-EFGH-JKMN`) o escanea el QR. El botón «Copiar enlace» copia el enlace de consulta.

**El sistema confirma.** El comprobante no lleva el relato ni datos personales. El código se muestra una sola vez: guárdalo.

[CAPTURA: captura-30.webp — «Aviso recibido» con folio, código y QR]

[CAPTURA: captura-31.webp — comprobante en vista de impresión]

### 5.4 Consultar el aviso

**Qué es.** La consulta pública pide **solo el código de seguimiento** de 12 caracteres. El formulario ya no pide el folio ni el RUT: el código va incluido en el enlace y en el QR del comprobante y del correo.

**Pasos.**

1. Abre la consulta: desde el panel lateral de la pantalla de denuncia, en «Ver en qué va mi aviso», o escribiendo la dirección web `…/consultar`. **En la portada no hay ningún enlace a la consulta** (ver 5.1).
2. En «¿En qué va tu aviso?» escribe el «Código de seguimiento». Son 12 letras y números que aparecen en tu comprobante. Si tu código tiene 10, también sirve.
3. Toca «Consultar», o abre el enlace o el QR del comprobante o del correo.

**El sistema confirma.** El sistema muestra «Consultando tu aviso…» y después «Aviso 2026-000123» con el estado en palabras y «Qué ha pasado con tu aviso». Al pie de la pantalla dice «Solo mostramos el estado del aviso. Si necesitas hablar con alguien, llama a Seguridad Municipal al 1511.»

**Si algo falla.** «No encontramos un aviso con ese código. Revisa que esté bien escrito.»

[CAPTURA: captura-32.webp — consulta con el código de seguimiento]

[CAPTURA: captura-33.webp — consulta con código de seguimiento]

[CAPTURA: captura-34.webp — resultado «Aviso 2026-…» con línea de tiempo]

**Si no tienes el código.** Si tu denuncia es anterior, ver 5.5: con el folio y el RUT se puede recuperar el código de seguimiento.

### 5.5 Recuperar el código de una denuncia anterior

**Qué es.** La única forma en que todavía se piden el folio y el RUT: recuperar el código de una denuncia que se hizo antes de que existiera el código de seguimiento.

**Pasos.**

1. En la consulta, toca «¿Tu denuncia es anterior y no tienes código?» y luego «Recupera tu código de seguimiento». El enlace dice «Recupéralo con tu RUT y el folio de tu aviso».
2. Escribe «Folio» y «Tu RUT» y toca «Recuperar mi código».

**El sistema confirma.** Muestra el código nuevo y el estado del aviso, con la indicación «Solo para denuncias anteriores al …. Disponible hasta el …».

**Si algo falla.** «No encontramos un aviso con ese folio y ese RUT, o ya no se puede recuperar por esta vía. Llama a Seguridad Municipal.»

[CAPTURA: captura-35.webp — «Recupera tu código de seguimiento», formulario y resultado]

> **Estas dos pantallas no llevan texto legal.** La consulta (`…/consultar`) y la recuperación (`…/consultar/recuperar`) no muestran pie ni mencionan la Ley 19.628 o la Ley 21.719, y esta segunda pide el RUT del vecino. Si la Municipalidad quiere que el marco legal cubra toda la superficie pública, son las dos pantallas que faltan. Pendiente de decisión (ver 13.3).

**5.6 Agregar un dato y recibir correos**

**Agregar un dato.** En la consulta, en «¿Conseguiste un dato más?», escribe el dato y toca «Agregar el dato». No hay que escribir el RUT: el código ya viaja con la consulta. El sistema dice «Gracias. Tu dato quedó agregado al aviso y la central lo va a ver junto con el resto.»

**Correos.** Si marcaste «Avísame por correo», recibes un correo cada vez que cambia el estado, con el asunto «Tu aviso 2026-000123: <estado>». El correo dice «Por tu privacidad, este correo no incluye el detalle de lo que reportaste.» El enlace del correo lleva el código de seguimiento.

[CAPTURA: captura-36.webp — «¿Conseguiste un dato más?» con el dato agregado]

[CAPTURA: captura-37.webp — correo «Tu aviso 2026-…: <estado>»]

### 5.7 La app del vecino

Solo si `pwa-del-vecino` está encendido. Instalación en 2.6.

| Tarea | Pasos | El sistema confirma |
|---|---|---|
| Vincular un aviso | «Vincular un aviso con folio y RUT», escribir «Folio del aviso» y «Tu RUT», «Ver mi aviso». | El aviso queda en «Mis avisos». Error: «No encontramos un aviso con ese folio y ese RUT. Revisa los dos datos…» |
| Hacer una denuncia | «Hacer una denuncia», llenar el formulario, «Enviar aviso». | «Aviso recibido» y el aviso en «Mis avisos». |
| Seguir mis avisos | «Mis avisos», abrir un aviso. Se actualiza cada 30 segundos. | «Una patrulla va en camino.», «Llegada estimada: entre X y Y min.» Nunca muestra dónde está el móvil. Vacío: «Todavía no hay avisos en este teléfono». |
| Activar avisos y sonido | «Ajustes», «Avisarme cuando cambie mi aviso», aceptar el permiso; «Sonido». | «Te avisaremos en este teléfono cuando cambie tu aviso.» La notificación llega con el título «Seguridad Municipal» y el cuerpo «Tu aviso tiene novedades.» |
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

**Pasos.** Ingresa (sección 4). Verás «En vivo», los contadores y el semáforo «Carga: Normal», «Carga: Exigida» o «Carga: Saturada». Las pestañas son «Cola», «Tablero» y «Mapa».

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

**Qué es.** Cuando un aviso entra por teléfono, WhatsApp, radio o mesón, la operadora lo anota sin salir de la sala. En la barra superior hay un botón rojo con el texto «Registrar incidente»; al tocarlo se abre el modal «Registrar incidente», un formulario corto. En una pantalla de teléfono el botón se lee «Registrar» y el resto del nombre queda para el lector de pantalla. Solo lo ve quien tiene permiso para crear incidentes.

**Pasos.**

1. Toca el botón «Registrar incidente» de la barra, o presiona la tecla **I**. Se abre el modal «Registrar incidente».
2. Elige el canal. Por defecto es «Llamada telefónica».
3. Elige el tipo de incidente: escribe unas letras y elige de la lista.
4. Elige la «Prioridad».
5. Escribe la «Dirección»: «Escribe la calle, elige de la lista y agrega el número. Si no aparece, escribe la dirección a mano». Si prefieres, toca «Marcar en el mapa».
6. Escribe «Qué pasa (obligatorio)»: una o dos frases, entre 5 y 2 000 caracteres.
7. Indica «Cuándo ocurrió» (o elige «Ahora»).
8. Si quieres anotar al informante, abre «Informante (opcional)», que viene cerrado.
9. Toca «Registrar», o presiona **Ctrl+Enter**. Si además quieres despachar enseguida, toca «Registrar y asignar» (se ofrece solo a quien tiene permiso para despachar).

[CAPTURA: captura-52.webp — modal «Registrar incidente», vacío, con canal «Llamada telefónica»]

[CAPTURA: captura-53.webp — modal con calle sugerida y «Marcar en el mapa»]

[CAPTURA: captura-55.webp — modal «Registrar incidente» abierto en teléfono]

**El sistema confirma.** El incidente nace «Pendiente», con su folio, y aparece en todas las pantallas; la tarjeta nueva queda a la vista. Con «Registrar y asignar» se abre enseguida «Asignar patrulla».

**Si algo falla.**

- «Revisa los campos marcados: el incidente no se registró.»
- «Describe qué pasa con al menos 5 caracteres.»
- «Indica la fecha y la hora, o elige «Ahora».»
- «No hay conexión con el servidor. Lo que escribiste se conserva: vuelve a intentarlo.»
- «Esa calle no está en la lista. Escribe la dirección a mano y, si quieres, marca el punto en el mapa.»

[CAPTURA: captura-54.webp — modal con el error «Revisa los campos marcados…»]

**Qué conviene saber.**

- El borrador local nunca guarda el nombre ni el teléfono del informante, caduca a las 2 horas y se borra al guardar o al cerrar sesión.
- Si cierras el modal sin registrar, lo que estabas escribiendo vuelve a aparecer la próxima vez que lo abres: «Recuperamos lo que estabas escribiendo (hace X min).» Puedes continuar o tocar «Descartar borrador».
- Reintentar el mismo registro no lo duplica.
- Hay un tope de 20 registros por minuto.
- El texto de aviso al informante dice: «Sus datos se usan solo para atender este aviso y contactarlo si hace falta. Puede no darlos.» El operador lo dice **en voz alta** antes de anotarlos.
  > [POR CONFIRMAR: el texto definitivo del aviso al informante. El que aparece en pantalla es un borrador —el propio sistema lo marca como pendiente de validación jurídica— y lo que falta es la validación de Asesoría Jurídica.]

**Quién.** Operador y supervisor.

**6.6 Resolver desde la sala**

Toca «Resolver», elige una plantilla de cierre, escribe la «Nota de cierre» y toca «Resolver». El incidente queda «Resuelto» y al vecino se le pregunta si se resolvió.

[CAPTURA: captura-56.webp — diálogo «Resolver el incidente» con plantilla]

### 6.7 Buscar, filtrar, atajos y mapa

- **Buscar:** presiona «/». **Atajos:** presiona «?». **Pantalla oscura:** el botón dice «Noche (bajo brillo) activada» o «Noche (bajo brillo) apagada».
- Si hay filtros puestos, la sala avisa: «Hay filtros puestos: los pánicos se muestran siempre, coincidan o no.»
- **Mapa:** pestaña «Mapa», con las capas «En vivo», «Recorrido», «Calor» y «Cobertura». Las capas históricas también las ve la jefatura. El mapa dice «N móviles · M incidentes en el mapa»; si falla: «No se pudo cargar el mapa. Revisa la conexión y vuelve a intentarlo.»

[CAPTURA: captura-57.webp — atajos de teclado «?»]

[CAPTURA: captura-58.webp — mapa de la sala, capa «En vivo»]

### 6.8 Alertas de plazo, pánico, avisos de territorio y avisos ámbar

- **Plazos.** ▲ «Por vencer» y ■ «Vencido»: toca «Ver» y luego «Enterado (confirmado por radio)». Queda registrado que la alerta fue atendida.
- **Pánico.** Aparece la franja «⚠ PÁNICO» y, en la tarjeta del incidente, la insignia «▲ PÁNICO»: toca «Ver» y «Enterado (confirmado por radio)». La franja se retira. Si lo marcaste por error, la tarjeta del pánico ofrece «Deshacer Enterado» y el pánico vuelve a contar su plazo.
- **Avisos de territorio.** Por ejemplo «Móvil P-01 lleva 20 min sin reportar posición» o «salió de la comuna». Toca «Cerrar aviso».
- **Franja ámbar.** Aparece cuando la acción que intentabas ya no se puede hacer porque otra persona movió el incidente antes: «Otra persona cambió este incidente antes que tú. Un incidente en estado «Asignado» no puede pasar a «Asignado». La sala ya se actualizó.» Toca «Cerrar».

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

> **Todavía no está publicada.** La franja «Sonando» y la columna «Llamadas del 1511» vienen con la próxima versión de la sala. Si tu sala no las muestra, es porque todavía no están instaladas. La telefonía en sí (los teléfonos y la central telefónica) es un sistema externo: el manual describe solo lo que ve la sala.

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

> **Todavía no está publicada.** La transcripción en vivo de la llamada no viene con la versión de hoy. Mientras no esté validada por Asesoría Jurídica no se usa, y este manual no describe pasos para ella.

### 7.6 Modo laboratorio y pruebas de la telefonía

> **Sección de una función que todavía no está publicada.** El modo laboratorio de la central viene con la próxima versión de la sala. Cuando se publique, esta sección explicará cómo se enciende y qué muestra.

**Para Informática y el administrador.** Con el modo laboratorio encendido, el sistema acepta solo llamadas de anexos de prueba y las marca como de prueba; las llamadas de otros anexos se rechazan. Las llamadas de prueba se purgan al terminar.

[CAPTURA: captura-75.webp — llamada de prueba marcada (modo laboratorio)]

> [POR CONFIRMAR: la marca de «prueba» en pantalla y la disponibilidad de la función. La función no está publicada: viene con la próxima versión de la sala. Además, hoy el sistema no muestra ninguna marca «de prueba» en la tarjeta de la llamada: el dato queda en la base y en los reportes, pero no se ve en pantalla. Si la Dirección quiere que se vea, hay que cambiar el código.]

**7.7 Plazos y purga de llamadas**

Es automático. Las llamadas del 1511 que no pasaron a un aviso se borran solas a los **180 días**. Las que sí pasaron a un aviso no se borran: cuando el aviso se anonimiza, a la llamada se le quita el número de teléfono y el índice que lo buscaba, y queda sólo como estadística de la central. La transcripción en vivo, cuando exista, se purga con el mismo plazo de 180 días.

> El plazo de 180 días es el valor con que el sistema funciona; el plazo oficial lo fija la Municipalidad.

## 8. La app de terreno (patrullero)

La usa Pedro Morales desde el teléfono del móvil P-01. Instalación en la sección 2.

### 8.1 Entrar y pantalla del turno

**Pasos.**

1. En «Ingresa a tu turno» escribe «Correo» y «Contraseña» y toca «Ingresar».
2. La primera vez aparece «Para empezar», con tres tarjetas: Pánico (dos toques), Ronda y procedimiento, y Sin señal (sigue funcionando).
3. Si no hay turno abierto verás «Esperando que la central abra tu turno»: avisa a la central que ya ingresaste y espera. La pantalla cambia sola cuando abran el turno; no hay botón «Actualizar». Si el teléfono está sin cobertura, avisa «Sin señal: no se pudo consultar tu turno» y llama a la central.
4. Con turno abierto, la pantalla muestra el estado («En línea» o «Sin señal»), «Patrulla y dotación» y «GPS reportando».

**El sistema confirma.** «Reportando tu posición a la central.» y «Todo enviado». Si falta el permiso: «Falta el permiso de ubicación: la central no te ve.» Error de ingreso: «Las credenciales no coinciden.»

[CAPTURA: captura-76.webp — «Ingresa a tu turno»]

[CAPTURA: captura-77.webp — «Para empezar» con tres tarjetas]

[CAPTURA: captura-78.webp — «No tienes un turno abierto»]

[CAPTURA: captura-79.webp — pantalla del turno abierto]

### 8.2 Checklist, disponibilidad y ronda

- **Checklist de salida.** Marca Radio, Chaleco, Luces y sirena, Combustible sobre el mínimo, Botiquín, Extintor y Odómetro revisado, y toca «Registrar checklist» (si ya está registrada, «Guardar cambios»). Confirma: «Checklist de salida registrada.» Si falta la radio o el chaleco, se avisa al supervisor.
- **Disponibilidad.** «Disponible» o «Fuera de servicio»; el cambio se ve al instante en la sala. Si tienes un incidente en curso: «Tienes un incidente en curso: termínalo o pide a la central que lo reasigne.»
- **Ronda.** «Iniciar ronda» y «Cerrar ronda». Confirma: «En curso» y, aparte, «En calle desde hh:mm».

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

Toca «PÁNICO» y luego, en «¿SEGURO? TOCA DE NUEVO», vuelve a tocar. La sala recibe un incidente «Pánico de patrulla» y muestra la franja roja (ver 6.8). Sin señal, la app avisa: «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo. Pide apoyo por radio ahora mismo.» En esa misma pantalla ofrece «Llamar a la central» y «Enviar SMS a la central».

[CAPTURA: captura-85.webp — botón «PÁNICO» armado, «¿SEGURO? TOCA DE NUEVO»]

### 8.5 Procedimientos, infracciones y patente

- **Registrar un procedimiento.** Elige el tipo, toca «Registrar procedimiento», sigue los pasos del protocolo, agrega fotos, usa «Derivar a otra unidad» si corresponde y cierra con «Cerrar procedimiento». El sistema entrega un folio. Si no hay ronda abierta: «Necesitas una ronda abierta para registrar.»
- **Cursar una infracción** (solo en turno mixto con Carabineros). «Cursar una infracción», norma, detalle y N.º de parte, y «Confirmar». Confirma: «1 infracción cursada en este procedimiento.»
- **Patente por foto.** Hoy **no está habilitada**: el interruptor `patente-por-foto` está apagado. Cuando se encienda, el procedimiento funciona así: (1) el patrullero toma la foto del vehículo; (2) el sistema lee la patente y se la propone, marcada «confianza baja» si no está seguro; (3) el patrullero la revisa y toca «Usar esta patente» o escribe la correcta y toca «Guardar corrección»; (4) queda en la ficha del procedimiento como «Patente confirmada». **El sistema nunca escribe una patente por su cuenta**: siempre la acepta o la corrige una persona.

[CAPTURA: captura-86.webp — registrar procedimiento con pasos]

[CAPTURA: captura-87.webp — cursar una infracción]

### 8.6 Grabar la intervención y dictar

Solo con `grabacion-de-terreno` encendido. Toca «Grabar intervención» y «Detener» al terminar; «Dictar» convierte la voz en texto. La app muestra «Grabando · esta intervención queda registrada» y «Texto dictado: revísalo antes de guardar».

[CAPTURA: captura-88.webp — «Grabando · esta intervención queda registrada»]

### 8.7 Trabajar sin señal

Sigue trabajando con normalidad. La app muestra «N acciones esperando señal» y, al recuperar la conexión, dos mensajes: «Todo enviado» y «No queda nada en cola.»

[CAPTURA: captura-89.webp — «1 acción esperando señal»]

### 8.8 Cerrar el turno y salir del dispositivo

- **Cerrar el turno.** «Cerrar turno», escribe el odómetro, toma la «Foto del tablero» y toca «Confirmar cierre». Confirma: «Turno cerrado. Se cerró la sesión de este teléfono.»
- **Salir del dispositivo.** «Salir del dispositivo» vuelve a «Ingresa a tu turno» y borra los datos locales.
- **Lo de hoy.** Al bajar a «Lo de hoy (N)» se ven «Incidentes», «Procedimientos» y «Rondas», con el número de cada uno.

[CAPTURA: captura-90.webp — cerrar el turno con odómetro y foto]

## 9. El panel de gestión

### 9.1 Turnos: abrir, cambiar móvil y cerrar

- **Abrir.** «Turnos», «Abrir turno»; elige «Móvil», escribe el «Odómetro inicial (km)», la «Dotación» (con exactamente un conductor) y, si corresponde, «Patrullaje mixto»; guarda. Error: el aviso «No se pudo abrir el turno» y, debajo, «La dotación tiene que llevar exactamente un conductor.»
- **Cambiar de móvil sin cerrar el turno.** «Cambiar móvil», escribe los odómetros y confirma: «El turno sigue con el móvil P-02».
- **Cerrar.** «Cerrar turno» y «Odómetro final (km)». Confirma: el aviso «Turno cerrado» y, debajo, «La dotación quedó libre para abrir otro turno.»

[CAPTURA: captura-91.webp — «Abrir turno», formulario del turno]

**Quién.** Operador, supervisor y administrador.

### 9.2 Incidentes en el panel

- **Alta por otro canal.** «Incidentes», «Nuevo»; tipo, canal, dirección con «Geocodificar» y «Quién avisa» (se guarda cifrado). Confirma: el aviso «Dirección ubicada» y, debajo, «Revisa el punto antes de despachar.» (si el punto quedó aproximado, en vez de eso: «Resultado APROXIMADO: confirma el punto antes de despachar.»). Es preferible el modal de la sala (6.5).
- **En lote.** Marca varios avisos y usa «Confirmar los seleccionados» o «Descartar los seleccionados». Confirma: «N avisos confirmados — Ya están en la cola de despacho.»
- **Patrulla de apoyo.** «Sumar apoyo» y «Sumar»; «Liberar apoyo». Confirma: «P-02 sumada de apoyo — Incidente 2026-000123.»
- **Acuse por radio.** «Aceptar» registra que la patrulla acusó recibo; «En sitio» registra la llegada.
- **Resolver.** «Resolver», «Desenlace», «Plantilla de cierre», «Nota de cierre».

[CAPTURA: captura-92.webp — lista de incidentes con pestañas y filtros]

### 9.3 Pedir ubicación al afectado

En el panel: «Más», «Pedir ubicación», «Generar» y copia el enlace. El sistema dice «Enlace generado — cópialo ahora»; vence a los 15 minutos. Envíaselo a la persona (ver 5.8). Hoy este botón está solo en el panel; en la sala todavía no existe.

### 9.4 Agrupar avisos del mismo hecho y Gestión de riesgo

**Agrupar.** Toca «Agrupar con otro incidente» (o «Agrupar los seleccionados») y elige el caso principal. El aviso repetido se cierra como descarte con motivo y el principal muestra «Confianza»: «Un aviso», «2 fuentes» o «3 o más fuentes». El vecino sigue viendo el avance de su aviso sin el folio del caso principal. Un pánico no se agrupa. Lo hace el supervisor (necesita el permiso de cancelar) y Gestión de riesgo (solo sobre avisos aún no despachados).

**Gestión de riesgo.** La persona encargada de la gestión de riesgo —la que designe la Municipalidad conforme a la Ley 21.364— tiene asignado el rol «Gestión de riesgo». No hay ninguna pantalla con ese nombre: es un rol que acota el panel. Con él entra al sistema, ve los avisos del grupo «Emergencias» y los agrupa cuando son el mismo hecho; no opera la central ni despacha patrullas. Este rol ve solo las emergencias: los cinco tipos del grupo «Emergencias» («Incendio en una casa o edificio», «Incendio de pastizal o forestal», «Inundación o anegamiento», «Daños por sismo», «Árbol o cable caído»). No ve la sala ni incidentes de otro tipo.

[CAPTURA: captura-93.webp — «Agrupar con otro incidente» y columna «Confianza»]

[CAPTURA: captura-94.webp — panel con el rol Gestión de riesgo, solo emergencias]

> [POR CONFIRMAR: el nombre de la persona encargada de Gestión de riesgo. El rol ya existe en el panel y funciona; lo que falta es la decisión de la Municipalidad: quién lo ocupa, con qué cargo y en qué unidad, conforme a la Ley 21.364. Mientras la Municipalidad no designe a nadie, el rol queda sin asignar.]

### 9.5 Flota: móviles, combustible, inventario y mantenciones

- «Móviles», «Combustible» e «Inventario»: cada uno con «Nuevo». Los móviles muestran «Señal»: «Al día», «Retrasada» o «Sin señal».
- «Mantenciones» y «Nuevo» (jefatura y administrador): actualiza el kilometraje si es mayor. La tarjeta «Vencidos» y «Vencen pronto» no es de Mantenciones: es de la flota, está en el Escritorio y también se puede filtrar en «Móviles» con «Vencimientos».

[CAPTURA: captura-95.webp — móviles con «Señal»]

### 9.6 Supervisión

| Tarea | Pasos | El sistema confirma |
|---|---|---|
| Cancelar un incidente | «Cancelar el incidente», «Motivo», confirmar. | El vecino ve «Cerrado por la central.» |
| Revisar cierres objetados | «Respuestas de vecinos», «Leer». | Queda en la bitácora «Respuesta del vecino leída». El supervisor ve solo las respuestas «No». |
| Escuchar y retener audio | «Cronología de audio», reproducir; «Retener por procedimiento en curso», «Motivo», «Retener». | «Grabación retenida». |
| Ver la foto original | En la ficha del procedimiento, «Ver original», «Motivo», «Ver original». | Queda registrado quién, cuándo y con qué motivo. |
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

1. Si falta, usa «Acreditar edad (ARCOP)». Confirma: el aviso «Fecha de nacimiento acreditada» y, debajo, «Ya se puede recibir una solicitud ARCOP de esta persona.»
2. Abre «Solicitudes ARCOP», «Nuevo», anota el «RUN leído de la cédula», elige el derecho y guarda. El sistema no guarda el número de la cédula: comprueba que coincide con el documento registrado y guarda solo quién acreditó y que coincidió.
3. La solicitud queda «Recibida», con su plazo legal.

**Resolver (supervisor o administrador).** «Tomar», luego «Resolver» (con fundamento), «Rectificar» o «Suprimir», y «Descargar el expediente». Confirma: «Solicitud acogida.» o «Rectificación aplicada y solicitud acogida.»

**Seguimiento (jefatura).** En «Solicitudes ARCOP», el filtro «Plazo legal» lista el estado y el vencimiento.

> **Marco legal.** Hoy rige la Ley 19.628. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (ver 13.3).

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
- **Tablero de gestión** (supervisor y jefatura). Elige los meses y el «Mínimo de casos:»; muestra la mediana y el percentil 90 por franja y por tipo.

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

- **Crear una cuenta.** «Usuarios», «Nuevo»; nombre, correo, contraseña y «Roles». El sistema avisa «Contraseña segura generada» y, debajo, «Haz clic en el icono del ojo para verla.»
- **Editar o eliminar.** Abre la cuenta y guarda, o «Eliminar». Cambiar los roles cierra las sesiones de esa cuenta.
- **Último administrador.** El sistema no deja quitarle el rol: «No se puede quitar el rol al último administrador: el sistema quedaría sin nadie que lo administre.»
- **Roles y permisos.** «Roles» y marca los permisos de cada uno.

[CAPTURA: captura-110.webp — «Usuarios», «Nuevo» con roles]

[CAPTURA: captura-111.webp — roles y permisos]

### 11.2 Revocar acceso de terreno y restablecer el segundo factor

- **Revocar acceso de terreno** (supervisor y administrador). «Usuarios», «Revocar acceso de terreno», «Motivo», marca las casillas y toca «Revocar». Confirma: «Acceso de terreno revocado».
- **Restablecer el segundo factor de otra cuenta** (administrador con sesión verificada por una aplicación autenticadora o una passkey). «Usuarios», «Restablecer segundo factor», escribe el motivo y un código vigente. El sistema borra los métodos de la cuenta, le corta las sesiones y los tokens, y le avisa por correo. Tope de 3 intentos por hora.

[CAPTURA: captura-112.webp — «Revocar acceso de terreno»]

[CAPTURA: captura-113.webp — «Restablecer segundo factor»]

### 11.3 Auditoría y eventos

Abre «Auditoría». En la consola, «Eventos» y «Filtrar eventos». El sistema cuenta cuántos de los eventos más recientes coinciden con el filtro: «{visibles} de los {total} eventos más recientes coinciden con el filtro.» (si solo hay un evento: «{visibles} del evento más reciente coincide con el filtro.»).

[CAPTURA: captura-114.webp — auditoría con filtro]

### 11.4 Salud del sistema

Abre «Salud del sistema». En verde dice «Los avisos de denuncias y pánico se están entregando.» Si algo falla se pone en rojo: la fila «Base de datos» muestra el detalle «No responde. No se puede tomar ninguna denuncia.» Los respaldos de la base también se ven aquí. Los demás roles tienen solo lectura.

[CAPTURA: captura-115.webp — salud del sistema en verde]

[CAPTURA: captura-116.webp — salud del sistema con una fila en rojo]

### 11.5 Interruptores, teléfono de emergencia y método fuerte

En «Interruptores del sistema» enciende o apaga cada función indicando el motivo; el cambio queda auditado. Ahí también se configura el «Teléfono de emergencia» (1511 por defecto). El «Método fuerte para administradores»: al encenderlo se cierran las sesiones de los administradores y cada uno vuelve a ingresar.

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

- Las fotos de terreno se limpian de datos EXIF. La lectura de la patente por foto (ver 8.5) y la copia difuminada de caras son funciones que hoy están apagadas.
- Los audios y dictados se transcriben y aparecen en la «Cronología de audio» (supervisor y jefatura).

**12.5 Borrado y anonimización por plazo**

Cada noche el sistema anonimiza y borra lo que cumplió su plazo: «Audio borrado por plazo de conservación. La fila se conserva como registro.» y fichas antiguas sin los datos del denunciante. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.

## 13. Privacidad y seguridad

**13.1 Qué ve y qué nunca ve el vecino**

El vecino ve solo el estado de su aviso en palabras: no ve dónde está el móvil, ni el relato de otras personas, ni el folio de un caso principal al que se agrupó su aviso. El comprobante y los correos no llevan el relato ni datos personales. La app del vecino no muestra la ubicación de las patrullas.

**13.2 Qué datos se guardan, cuánto tiempo y cómo se borran**

Los datos del informante y del denunciante se guardan cifrados. El borrador de «Registrar incidente» no guarda nombre ni teléfono y caduca a las 2 horas. Ver la foto original o escuchar un audio queda registrado con el motivo.

La tabla siguiente muestra los plazos con que el sistema funciona hoy. Son valores por omisión: cuando la Municipalidad fija un plazo distinto, se cambia en el servidor, sin tocar el código y sin volver a instalar nada. Las tres filas de telefonía 1511 son de una función que todavía no está publicada: el sistema todavía no borra esas llamadas ni las transcripciones (ver la sección 7). Los tres últimos casos de la tabla no tienen plazo todavía: el mecanismo está listo, pero no borra nada hasta que la Municipalidad lo defina.

| Dato | Plazo | Cómo se borra |
|---|---|---|
| RUT, teléfono, correo e identidad del denunciante de un aviso resuelto | **180 días** | Cada noche, al anonimizar a los denunciantes. |
| Rastro GPS de los móviles | **30 días** | Cada noche. |
| Fotos de evidencia (cierre de incidente), de procedimiento y adjuntas del vecino | **180 días** | Cada noche. |
| Foto del odómetro (respaldo de combustible) | **365 días** | Cada noche. |
| Audio de la intervención | **180 días** | Cada noche. |
| Dictado por voz (texto) | **1 día** | Cada noche. |
| Capturas de cámara: descartada | **7 días** | Cada noche. |
| Capturas de cámara: confirmada | **180 días** | Cada noche. |
| Avisos del CAD | **90 días** | Cada noche. |
| Bitácora del canal del vecino | **180 días** | Cada noche. |
| Registro de avisos al vecino (sin datos personales) | **12 meses** | Cada noche. |
| Teléfono del vecino (app) sin uso | **90 días** | Cada noche. |
| Vínculo teléfono↔aviso y respuesta del vecino | **180 días** (mismo plazo del denunciante) | Cada noche. |
| Enlace mágico de la app del vecino | **15 minutos** | Cuando vence. |
| Token de acceso | **7 días** | Cada noche. |
| Trabajos fallidos de la cola (guardan sus argumentos) | **30 días** | Cada noche. |
| Respaldos de la base | **37 días** (7 con todo + 30 con uno por día) | Cada noche. |
| Llamadas del 1511 sin incidente | **180 días** (todavía no publicada; ver 7.7) | Cada noche. |
| Transcripción en vivo | **180 días** (todavía no publicada; ver 7.5) | Cada noche. |
| Llamadas e incidentes de la prueba de laboratorio | **24 horas** (todavía no publicada; ver 7.6) | Cada noche. |
| Borrador local del modal «Registrar incidente» (en el navegador) | **2 horas** | Al guardar o al cerrar la sesión. |
| Registro de lecturas de fichas | **Sin plazo definido** | El mecanismo está listo, pero no borra nada hasta que la Municipalidad lo defina. |
| Teléfonos de terreno (rastro de acceso) | **Sin plazo definido** | Ídem. |
| Espejo de personas (copia de quien aparece en un incidente) | **Sin plazo definido** | Ídem. |

### 13.3 Marco legal

El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Hoy rige la Ley 19.628. Los textos del sitio público que mencionan la Ley 21.719 ya están corregidos: el pie del sitio y el pie del formulario de denuncia dicen, en los dos casos, que el sistema «está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027».

> **Dos superficies pendientes.** (1) Las pantallas de consulta (`…/consultar` y `…/consultar/recuperar`) no llevan texto legal, y la segunda pide el RUT del vecino (ver 5.5). (2) El pie del **catálogo de apps municipales** (`dispositivos.municipalidadgraneros.cl/instalar`), que es otro sistema y no este, sigue con el texto viejo: «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide». La Ley 21.719 no está en vigor hasta el 15 de octubre de 2027, así que ese texto es incorrecto hoy; está pendiente de corrección en ese sistema. La imagen de la captura 1 de este manual muestra ese pie (ver 2.2).

[CAPTURA: captura-119.webp — pie del sitio público con el texto legal corregido]

## Anexo A. Archivos que genera el sistema

| Archivo | Quién lo recibe |
|---|---|
| Comprobante del aviso (PDF del navegador) con código y QR | Vecino |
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
| Código de seguimiento | 12 letras y números que permiten consultar el aviso. |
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
| 131 | Ambulancia (SAMU) |
| 134 | Policía de Investigaciones (PDI) |
| 1511 | Seguridad Municipal |

> El 1511 es el número que muestra el sitio público. La Municipalidad puede cambiarlo o dejarlo vacío desde «Interruptores del sistema» (ver 11.5): si el sitio muestra otro número, ese es el vigente.

## Anexo D. Mensajes frecuentes y qué hacer

| Mensaje | Qué hacer |
|---|---|
| «Credenciales inválidas.» | Revisar correo y contraseña; si no recuerdas la contraseña, usar «¿Olvidaste tu contraseña?». |
| «El código ingresado es incorrecto o ha expirado.» | Escribir el código vigente de la aplicación autenticadora. |
| «Las credenciales no coinciden.» (app de terreno) | Revisar correo y contraseña. |
| «Esperando que la central abra tu turno» | Avisar a la central que ya ingresaste y esperar: la pantalla cambia sola cuando abran el turno. |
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
