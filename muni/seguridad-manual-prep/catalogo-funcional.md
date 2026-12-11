# Seguridad Pública de Graneros — Catálogo funcional para el manual nuevo y el video demo

> Material previo (sin capturas ni grabación). Sistema de despacho de la Dirección de Seguridad Pública de la Municipalidad de Graneros: el vecino avisa, la central despacha, la patrulla resuelve desde su teléfono y la jefatura mide el servicio. Todo queda registrado y auditado.
> Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**. Los mensajes van entre «», tomados del código o de los manuales vigentes.
> Datos personales: nunca reales. Todo ejemplo usa el elenco ficticio y la población de demo.
> Marco legal: el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027 (Ley 21.855). Hoy rige la Ley 19.628.

## Fuentes y estado de cada pieza

| Marca | Qué significa | Fuente |
|---|---|---|
| (sin marca) | Ya en producción (`main`) | `docs/manual/funcional/catalogo-tareas.md` (verificado contra el código de develop), manuales de `docs/manual/roles/` |
| **(sale en release 2)** | En `develop` y no en `main` (CHANGELOG «Sin publicar»): código de seguimiento, «Registrar incidente» en la sala, método fuerte que sella sesiones, restablecer segundo factor, huella, agrupar avisos, gestión de riesgo, app 1.3.11 | `/home/cesar/ai-worktrees/seg-e2e-develop` (`CHANGELOG.md`) |
| **(sale en release 3)** | Telefonía 1511 solo la app: franja de llamada entrante, lista «Llamadas del 1511», «Registrar desde esta llamada» | rama `release3/telefonia-app` (último commit 2026-12-01) |
| **(sale en F5b)** | Transcripción en vivo dentro de la tarjeta de la llamada, en la sala (`/consola/sala`, Inertia + React) | `/home/cesar/ai-worktrees/seg-tel-f5b` |
| **(sale en 3b)** | Ajustes de diseño de la llamada del 1511 (decisión de César, 30-nov) y modo laboratorio de telefonía (anexos de prueba) | `/home/cesar/ai-worktrees/seg-tel-lab`, commit `74d755c8` |

Interruptores que nacen apagados y condicionan lo que se ve: `pwa-del-vecino`, `denuncia-en-react`, `grabacion-de-terreno`, `patente-por-foto`, `difuminado-de-caras`, `eventos-de-camaras`, `texto-legal-del-correo`, `ingreso-con-huella`, `transcribir_llamadas` (ajuste de telefonía). Al 30-nov `pwa-del-vecino` y `denuncia-en-react` figuran apagados en producción: confirmar el estado antes de grabar.

# 1. El elenco (ficticio, una foto IA por personaje)

| Personaje | Rol | Línea |
|---|---|---|
| Marta Soto | Vecina | Ve forzar una reja, denuncia desde el celular y sigue su aviso. |
| Luis Carrasco | Afectado | Llama a la central; no sabe dar la dirección; comparte su ubicación por enlace. |
| Camila Fuentes | Operadora | Pasa el turno en la sala: confirma, despacha, atiende las llamadas del 1511. |
| Rodrigo Álvarez | Supervisor | Decide: cancela, revisa cierres objetados, escucha audios, resuelve ARCOP. |
| Pedro Morales | Patrullero | Móvil P-01; trabaja desde la app de terreno con o sin señal. |
| Verónica Paredes | Jefatura | Mide el servicio, mantiene plantillas y flota, entrega copias por oficio. |
| Andrés Navarro | Administrador | Cuentas, roles, auditoría, salud del sistema, interruptores. |
| Rodrigo Lagos | Informática | Instala y prepara el teléfono del móvil P-04 (personaje de la guía de puesta en marcha). |

Retratos y prompts: ver `docs/manual/funcional/catalogo-tareas.md` §1 (assets `demo/assets/<nombre>.png`).

# 2. El recorrido de un caso (hilo del video y del manual)

1. Rodrigo Lagos instala la APK en el teléfono del P-04 y lo inscribe en el catálogo (INS-01 a INS-05).
2. Andrés crea las cuentas (ADM-01); Camila ingresa con código de 6 dígitos (ACC-01) y abre el turno del P-01 (OPE-01).
3. Pedro entra a la app, registra el checklist y sale a la ronda (PAT-01, PAT-04, PAT-06).
4. Marta denuncia un robo y recibe folio y código de seguimiento (PUB-03, PUB-05).
5. La sala recibe el aviso; Camila lo confirma y asigna a P-01 (OPE-05, OPE-08). TRASPASO a la calle: Pedro acepta y llega (PAT-07, PAT-09).
6. Suena el 1511: aparece la franja «Sonando»; Camila toca «Registrar desde esta llamada» y registra el incidente de Luis (TEL-01, TEL-03). **(release 3)** Con la transcripción activa ve el texto en vivo (TEL-05). **(F5b)**
7. Luis comparte su ubicación por el enlace (OPE-19, AFE-01).
8. Pedro resuelve (PAT-10); Marta ve «Atendido y cerrado.» y responde (VEC-07 o PUB-09).
9. Pánico de una patrulla: franja roja y «Enterado» (PAT-12, OPE-15).
10. Cierre de turno, traspaso, reportes y auditoría (PAT-18, OPE-25, JEF-06, ADM-04). Cada noche el sistema anonimiza y purga (AUT-07).

---

# 3. Tareas

## Parte A · Instalar y actualizar la app de terreno (APK)

### INS-01 · Descargar la app con un código de inscripción
- **Qué es:** el administrador del catálogo emite un código de un solo uso (24 h); quien instala descarga la app firmada desde la página «Instalar la app de terreno».
- **Pasos:** 1) Escanear el QR del panel del catálogo (o abrir `/instalar` y teclear el «Código de inscripción»). 2) «Verificar código» (no gasta el código). 3) «Descargar la app» (vale 10 minutos).
- **El sistema confirma:** «Tu código sirve: descarga la app», con nombre, Versión y Tamaño. Errores: «No pudimos verificar el código.» / «Demasiados intentos. Espera unos minutos antes de volver a intentarlo.» / «Todavía no se puede descargar».
- **Quién:** Informática (Rodrigo Lagos). **(sale en release 2: la página /instalar y la app 1.3.11; confirmar en la guía vigente)**

### INS-02 · Instalar el APK y dar el permiso «Instalar apps desconocidas»
- **Qué es:** la app no está en la tienda; Android pide permiso por app.
- **Pasos:** abrir el APK → «Ajustes» → «Permitir desde esta fuente» → «Instalar»; Play Protect: «Instalar de todos modos» solo si se verificó la huella sha256.
- **El sistema confirma:** «App instalada» y el ícono «Terreno Graneros». Errores: «App no instalada» / «Conflicto con un paquete existente» (otra firma: desinstalar primero).
- **Quién:** Informática.

### INS-03 · Inscribir el teléfono en el catálogo de actualizaciones
- **Pasos:** abrir la app → recuadro «Inscribir este teléfono en el catálogo de actualizaciones» → «Código de inscripción» → «Inscribir». En teléfono personal: «Antes de inscribir tu teléfono» → «Leí el texto y acepto inscribir mi teléfono» → «Aceptar e inscribir».
- **El sistema confirma:** el recuadro desaparece y se abre «Preparar este teléfono». Errores: «No hay conexión con el catálogo. Intenta de nuevo con señal.» / «Demasiados intentos. Espera unos minutos y vuelve a intentarlo.» / «Esta versión de la app no tiene catálogo de actualizaciones.» / «Este teléfono ya no recibe actualizaciones del catálogo municipal.»
- **Quién:** Informática; administrador del catálogo emite el código.

### INS-04 · «Preparar este teléfono» (permisos del turno)
- **Pasos:** tocar el botón de cada ítem en «Falta»: «Activar la ubicación», «Permitir todo el tiempo», «Activar ubicación precisa», «Quitar el ahorro de batería», «Permitir actualizaciones», «Activar notificaciones», «Permitir el micrófono», «Permitir la cámara»; en Xiaomi/Samsung/OPPO/Huawei el paso «Inicio automático» + «Ya lo activé» (app 1.3.11).
- **El sistema confirma:** «Todo listo: este teléfono está preparado para el turno.» Error: «Este teléfono no abrió el ajuste. Pide ayuda a quien instaló la app.»
- **Quién:** Informática. **(la guía de «Inicio automático» sale en release 2, app 1.3.11)**

### INS-05 · Probar que el teléfono quedó bien
- **Pasos:** ingresar con la cuenta del patrullero; ver «EN LÍNEA» y «GPS ok»; bloquear 5 minutos y comprobar que el móvil se mueve en el mapa de la sala; pedir un incidente de prueba y ver que suena bloqueado.
- **El sistema confirma:** cabecera «GPS ok», «0 · AL DÍA»; la central ve el móvil moverse.
- **Quién:** Informática con la central.

### INS-06 · Actualizaciones automáticas fuera de turno
- **Qué es:** el teléfono consulta el catálogo al abrir y cada 6 horas; instala solo fuera de turno.
- **Pasos:** ninguno; tras actualizar, abrir la app desde su ícono.
- **El sistema confirma:** en turno: «Hay una versión nueva de la app (X). Se instala al terminar el turno.»; tras instalar: «La app se actualizó a la versión X.»; versión obligatoria: «Obligatoria: la central dejará de aceptar la versión que tienes.»
- **Quién:** Patrullero (nada que hacer); Informática.

### INS-07 · Actualizar a mano
- **Pasos:** en «Ingresa a tu turno» tocar «Actualizar ahora» en «Actualización disponible: X» (la app se cierra al instalar).
- **El sistema confirma:** pantalla del instalador de Android; en teléfono personal siempre pregunta «¿Quieres actualizar esta app?».
- **Quién:** Patrullero, Informática.

### INS-08 · Dar de baja un teléfono perdido
- **Pasos:** administrador del catálogo: «Dar de baja»; supervisor: «Revocar acceso de terreno» (ver SUP-06).
- **El sistema confirma:** «Tu sesión se cerró: la central revocó el acceso de este teléfono.»
- **Quién:** Administrador del catálogo, Supervisor.

## Parte B · Lo público (vecino sin cuenta)

### PUB-01 · Conocer la portada
- **Qué es:** puerta del sistema: números de emergencia (133, 132, 131 y 1511), «Cómo funciona», accesos.
- **Pasos:** abrir el sitio; leer «¿Es una emergencia en curso? Llama»; «Cómo funciona»; elegir «Denunciar un hecho», «Consulta tu aviso…» o «Abrir la app del vecino» (si está encendida).
- **El sistema confirma:** pie con «Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el aviso que los pide.» (texto a corregir, ver `textos-ley-a-corregir.md`).
- **Quién:** Vecino.

### PUB-02 · Preguntas frecuentes
- **Pasos:** «¿No sabes a quién llamar? Revisa las preguntas frecuentes» → «Números que ya conoces» → desplegar la pregunta.
- **El sistema confirma:** página marcada «Borrador — todavía no está validado y puede cambiar.»
- **Quién:** Vecino.

### PUB-03 · Hacer una denuncia ciudadana
- **Pasos:** «Denunciar un hecho» → «¿Qué está pasando?» → «Cuéntanos qué viste» (10 a 2000 caracteres) → «¿Cuándo ocurrió?» → dirección o pin del mapa → «Tu RUT», «Tu teléfono», «Tu correo» con «Avísame por correo» → «Enviar aviso».
- **El sistema confirma:** «Aviso recibido» con «Recibimos tu aviso. La central lo va a revisar y, si corresponde, despacha una patrulla.», «Tu número de folio» y el estado «Recibido. La central lo está revisando.» **(release 2: la confirmación suma el código de seguimiento, su enlace y un QR)**
- **Errores:** «Elige el tipo de hecho para poder registrar tu aviso.» / «Escribe tu RUT.» / «Revisa tu RUT, no parece válido. Ejemplo: 12.345.678-9.» / «La ubicación está fuera de la comuna de Graneros.» / «Recibimos varios avisos desde tu conexión. Espera un momento antes de enviar otro.»
- **Quién:** Vecino.

### PUB-04 · Denunciar sin JavaScript o con mala conexión
- **Pasos:** misma denuncia, versión sin mapa.
- **El sistema confirma:** «Aviso recibido» y el comprobante imprimible.
- **Quién:** Vecino.

### PUB-05 · Guardar el comprobante y el código de seguimiento
- **Pasos:** «Copiar folio» → «Guardar comprobante» (imprimir o PDF). **(release 2)** Copiar el código de 12 caracteres `ABCD-EFGH-JKMN` o escanear el QR.
- **El sistema confirma:** «Folio copiado al portapapeles.» El comprobante no lleva relato ni datos personales; el código se muestra una sola vez.
- **Quién:** Vecino.

### PUB-06 · Consultar el aviso con folio y RUT (versión vigente en producción)
- **Pasos:** «Consulta tu aviso» → «Folio» y «Tu RUT» → «Consultar».
- **El sistema confirma:** «Aviso 2026-000123» con el estado en palabras y «Qué ha pasado con tu aviso». Error: «No encontramos ese aviso — Revisa que el folio y el RUT estén bien escritos…»
- **Quién:** Vecino. (Reemplazada por PUB-09 en release 2.)

### PUB-09 · Consultar el aviso con el código de seguimiento **(sale en release 2)**
- **Qué es:** `/consultar` se abre solo con el código (o su enlace); el folio es correlativo y el RUT no es secreto.
- **Pasos:** «¿En qué va tu aviso?» → «Código de seguimiento» («Son 12 letras y números que aparecen en tu comprobante. Si tu código tiene 10, también sirve.») → «Consultar»; o abrir el enlace/QR del comprobante o del correo.
- **El sistema confirma:** «Consultando tu aviso…» y el estado en palabras; «Solo mostramos el estado del aviso.» más el teléfono de Seguridad Municipal (1511 por defecto).
- **Quién:** Vecino.

### PUB-10 · Recuperar el código de una denuncia anterior **(sale en release 2)**
- **Pasos:** «¿Tu denuncia es anterior y no tienes código?» → «Recupera tu código de seguimiento» → «Folio» y «Tu RUT» → «Recuperar mi código».
- **El sistema confirma:** muestra el código nuevo y el estado del aviso («Solo para denuncias anteriores al …. Disponible hasta el …»). Error: «No encontramos un aviso con ese folio y ese RUT, o ya no se puede recuperar por esta vía. Llama a Seguridad Municipal.»
- **Quién:** Vecino.

### PUB-07 · Agregar un dato a un aviso ya enviado
- **Pasos:** en la consulta, «¿Conseguiste un dato más?» → dato + RUT → «Agregar el dato».
- **El sistema confirma:** «Gracias. Tu dato quedó agregado al aviso y la central lo va a ver junto con el resto.»
- **Quién:** Vecino.

### PUB-08 · Recibir el correo cuando cambia el aviso
- **Pasos:** ninguno; abrir «Consultar mi aviso».
- **El sistema confirma:** asunto «Tu aviso 2026-000123: <estado>»; «Por tu privacidad, este correo no incluye el detalle de lo que reportaste.» **(release 2: el enlace lleva el código)**
- **Quién:** Vecino.

### PUB-11 · Botón «Emergencia» de la denuncia
- **Qué es:** para quien no alcanza a llenar el formulario: manda la ubicación del teléfono a Seguridad Municipal.
- **Pasos:** «Emergencia» → leer qué se envía y a quién → confirmar.
- **El sistema confirma:** aviso de emergencia creado y comprobante con código. Se puede apagar desde «Interruptores del sistema».
- **Quién:** Vecino.

## Parte C · La app del vecino (PWA; interruptor `pwa-del-vecino`, apagado al 30-nov)

### VEC-01 · Abrir e instalar la app del vecino
- **Pasos:** «Abrir la app del vecino» → «Instalar la app» (Android) o «Cómo instalar en iPhone» (Compartir → «Agregar a inicio»).
- **El sistema confirma:** ícono en pantalla de inicio; «Hay una versión nueva de la app.» con «Actualizar». Sin internet: «Sin conexión — No pudimos cargar tus avisos…»
- **Quién:** Vecino.

### VEC-02 · Vincular un aviso con folio y RUT
- **Pasos:** «Vincular un aviso con folio y RUT» → «Folio del aviso», «Tu RUT» → «Ver mi aviso».
- **El sistema confirma:** el aviso queda en «Mis avisos». Error: «No encontramos un aviso con ese folio y ese RUT. Revisa los dos datos…» (sigue con folio y RUT en release 2).
- **Quién:** Vecino.

### VEC-03 · Hacer una denuncia desde la app
- **Pasos:** «Hacer una denuncia» → mismo formulario → «Enviar aviso».
- **El sistema confirma:** «Aviso recibido» y el aviso en «Mis avisos».
- **Quién:** Vecino.

### VEC-04 · Seguir mis avisos
- **Pasos:** «Mis avisos» → abrir un aviso; se actualiza cada 30 s.
- **El sistema confirma:** «Una patrulla va en camino.», «Llegada estimada: entre X y Y min.»; nunca muestra dónde está el móvil. Vacío: «Todavía no hay avisos en este teléfono».
- **Quién:** Vecino.

### VEC-05 · Activar avisos y sonido
- **Pasos:** «Ajustes» → «Avisarme cuando cambie mi aviso» → aceptar permiso; «Sonido».
- **El sistema confirma:** «Te avisaremos en este teléfono cuando cambie tu aviso.»; la notificación dice «Seguridad Municipal — Tu aviso tiene novedades.»
- **Quién:** Vecino.

### VEC-07 · Responder si se resolvió
- **Pasos:** abrir el aviso cerrado → «Responder» → «¿Se resolvió tu aviso?» → calificar → «Enviar respuesta».
- **El sistema confirma:** «Gracias por tu respuesta.» / «Gracias. Lo revisará un supervisor.»
- **Quién:** Vecino.

### VEC-08 · Cambiar o borrar la respuesta (7 días)
- **Pasos:** «Ver o cambiar mi respuesta» → «Borrar mi respuesta» → «Sí, borrar mi respuesta».
- **El sistema confirma:** «Borramos tu respuesta.»
- **Quién:** Vecino.

### VEC-09 · Recuperar mis avisos en otro teléfono
- **Pasos:** «Recuperar tus avisos en otro teléfono» → correo → abrir el enlace en el teléfono nuevo → «Abrir mis avisos en este teléfono».
- **El sistema confirma:** «Si ese correo está en un aviso donde pediste que te avisáramos, te llegará un enlace…» (válido 15 min, un uso).
- **Quién:** Vecino.

### VEC-10 · Dejar de compartir el aviso con otros teléfonos
- **Pasos:** «Dejar de compartirlo con los otros teléfonos» → «Sí, dejar de compartirlo».
- **El sistema confirma:** «Listo. Este aviso ya no se sigue desde otros teléfonos.»
- **Quién:** Vecino.

### VEC-11 · Olvidar este teléfono
- **Pasos:** «Ajustes» → «Olvidar este teléfono» → «Sí, olvidar este teléfono».
- **El sistema confirma:** «Listo. Este teléfono ya no guarda tus avisos. Tus avisos siguen en la central.»
- **Quién:** Vecino.

### AFE-01 · Compartir mi ubicación desde el enlace
- **Pasos:** abrir el enlace → «Compartir mi ubicación» o escribir la dirección → «Enviar la dirección».
- **El sistema confirma:** «Ubicación recibida»: «Gracias. Ya avisamos a la Municipalidad de Graneros para que envíe ayuda a tu ubicación.» El enlace vence en 15 minutos.
- **Quién:** Afectado (Luis).

## Parte D · Entrar al sistema (funcionarios)

### ACC-01 · Ingresar con segundo factor
- **Pasos:** «Acceso funcionarios» → correo y contraseña → «Entrar» → «Código de 6 dígitos» → «Verificar código».
- **El sistema confirma:** operador y supervisor aterrizan en la sala; jefatura y administrador en el panel. Errores: «Credenciales inválidas.» / «El código ingresado es incorrecto o ha expirado.»
- **Quién:** Operador, Supervisor, Jefatura, Administrador.

### ACC-02 · Recuperar la contraseña
- **Pasos:** «¿Olvidaste tu contraseña?» → correo → «Enviar enlace» → nueva contraseña.
- **El sistema confirma:** «Si el correo está registrado, te enviamos un enlace para restablecer tu contraseña.» / «Tu contraseña fue restablecida. Ya puedes ingresar.»
- **Quién:** Todos los funcionarios.

### ACC-03 · Perfil y cerrar sesión
- **Pasos:** menú de usuario → perfil → «Salir».
- **El sistema confirma:** vuelve a «Acceso al sistema».
- **Quién:** Todos.

### ACC-04 · Repetir el recorrido guiado
- **Pasos:** botón «Ayuda» del panel.
- **El sistema confirma:** el tour marca los elementos uno por uno.
- **Quién:** Operador, Supervisor, Jefatura, Administrador.

### ACC-05 · Métodos de verificación (passkey, autenticador, códigos de recuperación)
- **Pasos:** menú de usuario → «Métodos de verificación» → registrar.
- **El sistema confirma:** el método queda activo. `/mfa/ajustes` solo lo abre el administrador que pasó el segundo factor con TOTP o passkey.
- **Quién:** Todos los funcionarios; administrador para ajustes.

## Parte E · La app de terreno (patrullero)

### PAT-01 · Entrar a la app
- **Pasos:** «Ingresa a tu turno» → «Correo», «Contraseña» → «Ingresar».
- **El sistema confirma:** primera vez «Para empezar» (Pánico: dos toques / Ronda y procedimiento / Sin señal, sigue). Error: «Las credenciales no coinciden.»
- **Quién:** Patrullero.

### PAT-02 · Sin turno abierto
- **Pasos:** leer «No tienes un turno abierto», pedir a la central, «Actualizar».
- **El sistema confirma:** al abrirse el turno, entra a la pantalla del turno.
- **Quién:** Patrullero.

### PAT-03 · Pantalla del turno
- **Pasos:** leer estado («En línea», «Sin señal»), «Patrulla y dotación», «GPS reportando»; selector de tema.
- **El sistema confirma:** «Reportando tu posición a la central.» / «Todo enviado». Avisos: «Falta el permiso de ubicación: la central no te ve.»
- **Quién:** Patrullero.

### PAT-04 · Checklist de salida
- **Pasos:** marcar Radio, Chaleco, Luces y sirena, Combustible, Botiquín, Extintor, Odómetro → «Registrar checklist».
- **El sistema confirma:** «Checklist de salida registrada.»; si falta radio o chaleco se avisa al supervisor.
- **Quién:** Patrullero.

### PAT-05 · Disponible o fuera de servicio
- **Pasos:** «Disponible» / «Fuera de servicio».
- **El sistema confirma:** cambia en la sala al instante. Error: «Tienes un incidente en curso: termínalo o pide a la central que lo reasigne.»
- **Quién:** Patrullero.

### PAT-06 · Iniciar y cerrar la ronda
- **Pasos:** «Iniciar ronda» / «Cerrar ronda».
- **El sistema confirma:** «En curso — En calle desde hh:mm».
- **Quién:** Patrullero.

### PAT-07 · Recibir y aceptar un incidente
- **Pasos:** notificación «Incidente asignado» → «Aceptar incidente».
- **El sistema confirma:** pasa a «Aceptado»; la sala ve «Entregado al teléfono hh:mm».
- **Quién:** Patrullero.

### PAT-08 · «Cómo llegar»
- **Pasos:** ver «A 1,2 km · ~4 min» → «Cómo llegar».
- **El sistema confirma:** abre la navegación con la ruta.
- **Quién:** Patrullero.

### PAT-09 · Marcar la llegada
- **Pasos:** «Llegué al lugar».
- **El sistema confirma:** «En sitio»; el vecino ve «Una patrulla está en el lugar.»
- **Quién:** Patrullero.

### PAT-10 · Resolver el incidente
- **Pasos:** «Cómo terminó» → «Qué pasó» (o dictar) → «Adjuntar foto» → «Resolver».
- **El sistema confirma:** el vecino ve «Atendido y cerrado.»; llega el siguiente de la cola.
- **Quién:** Patrullero.

### PAT-12 · Pánico
- **Pasos:** «PÁNICO» → «¿SEGURO? TOCA DE NUEVO».
- **El sistema confirma:** incidente «Pánico de patrulla» y franja roja en la sala. Sin señal: «La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo…»
- **Quién:** Patrullero.

### PAT-13 · Registrar un procedimiento
- **Pasos:** tipo → «Registrar procedimiento» → pasos del protocolo → fotos → «Derivar a otra unidad» → «Cerrar procedimiento».
- **El sistema confirma:** procedimiento cerrado con folio. Error: «Necesitas una ronda abierta para registrar.»
- **Quién:** Patrullero.

### PAT-14 · Cursar una infracción (solo con Carabineros)
- **Pasos:** «Cursar una infracción» → norma, detalle, N.º de parte → «Confirmar».
- **El sistema confirma:** «1 infracción cursada en este procedimiento.»
- **Quién:** Patrullero en turno mixto.

### PAT-16 · Grabar la intervención y dictar (`grabacion-de-terreno`)
- **Pasos:** «Grabar intervención» → «Detener»; «Dictar».
- **El sistema confirma:** «Grabando · esta intervención queda registrada»; «Texto dictado: revísalo antes de guardar».
- **Quién:** Patrullero.

### PAT-17 · Trabajar sin señal
- **Pasos:** seguir normal.
- **El sistema confirma:** «N acciones esperando señal»; luego «Todo enviado — No queda nada en cola.»
- **Quién:** Patrullero.

### PAT-18 · Cerrar el turno
- **Pasos:** «Cerrar turno» → odómetro y «Foto del tablero» → «Confirmar cierre».
- **El sistema confirma:** «Turno cerrado. Se cerró la sesión de este teléfono.»
- **Quién:** Patrullero.

### PAT-19 · Salir del dispositivo
- **Pasos:** «Salir del dispositivo».
- **El sistema confirma:** vuelve a «Ingresa a tu turno»; borra los datos locales.
- **Quién:** Patrullero.

### PAT-20 · Lo de hoy
- **Pasos:** bajar a «Lo de hoy».
- **El sistema confirma:** «Incidentes cerrados hoy», «Procedimientos cerrados hoy», «Rondas cerradas hoy».
- **Quién:** Patrullero.

### PAT-21 · Entrar con la huella **(sale en release 2; app 1.3.9, interruptor `ingreso-con-huella`)**
- **Pasos:** tras entrar con contraseña y código, activar la huella; después ingresar con ella (vence a los 90 días).
- **El sistema confirma:** ingreso sin teclear; contraseña y código siguen disponibles. Revocar el teléfono borra la huella.
- **Quién:** Patrullero.

## Parte F · La sala de operaciones (operador y supervisor)

### OPE-04 · Entrar a la sala y leer la barra
- **Pasos:** ingresar → ver «En vivo», contadores, semáforo «Carga» → pestañas «Cola», «Tablero», «Mapa».
- **El sistema confirma:** «Sin conexión en vivo · actualizando cada 10 s» si se cae el canal.
- **Quién:** Operador, Supervisor.

### OPE-05 · Confirmar un aviso ciudadano
- **Pasos:** «Cola» → revisar tarjeta → «Confirmar».
- **El sistema confirma:** pasa a «Pendientes»; el vecino ve «Revisado. Esperando una patrulla disponible.»
- **Quién:** Operador, Supervisor.

### OPE-06 · Descartar un aviso con motivo
- **Pasos:** «Descartar el aviso» → «Motivo» → confirmar.
- **El sistema confirma:** «Cerrado sin despacho.» al vecino. Error: «Motivo es obligatorio.»
- **Quién:** Operador, Supervisor.

### OPE-07 · Abrir la ficha
- **Pasos:** «Ficha» → leer «Relato», «Protocolo», «Antecedentes en la cuadra», «Historial».
- **El sistema confirma:** queda en la bitácora que se abrió.
- **Quién:** Operador, Supervisor.

### OPE-08 · Asignar una patrulla
- **Pasos:** «Asignar patrulla…» → elegir (sugerida con distancia por ruta real) → «Asignar».
- **El sistema confirma:** «Entregado al teléfono hh:mm»; vecino: «Una patrulla va en camino.» Error: «No hay patrullas disponibles en este momento.»
- **Quién:** Operador, Supervisor.

### OPE-09 · Encolar en una patrulla ocupada
- **Pasos:** «Encolar en P-02».
- **El sistema confirma:** «En cola de P-02 (2.º)». Error: «un pánico no espera en fila, se despacha ya.»
- **Quién:** Operador, Supervisor.

### OPE-10 · Reasignar o desasignar
- **Pasos:** «Reasignar…» o «Desasignar».
- **El sistema confirma:** la tarjeta refleja la nueva patrulla.
- **Quién:** Operador, Supervisor.

### OPE-11 · Resolver desde la sala
- **Pasos:** «Resolver» → plantilla → «Nota de cierre» → «Resolver».
- **El sistema confirma:** «Resuelto»; al vecino se le pregunta si se resolvió.
- **Quién:** Operador, Supervisor.

### OPE-12 · Buscar, filtrar y atajos
- **Pasos:** «/» buscar; filtros; «?» atajos; «Modo noche».
- **El sistema confirma:** «Hay filtros puestos: los pánicos se muestran siempre, coincidan o no.»
- **Quién:** Operador, Supervisor.

### OPE-13 · Mapa de la sala
- **Pasos:** «Mapa» → capa «En vivo», «Recorrido», «Calor», «Cobertura».
- **El sistema confirma:** «N móviles · M incidentes en el mapa». Error: «No se pudo cargar el mapa…»
- **Quién:** Operador, Supervisor, Jefatura (capas históricas).

### OPE-14 · Alertas de plazo
- **Pasos:** ▲ «Por vencer», ■ «Vencido» → «Ver» → «Enterado».
- **El sistema confirma:** el «Enterado» queda registrado.
- **Quién:** Operador, Supervisor.

### OPE-15 · Atender un pánico
- **Pasos:** franja «⚠ PÁNICO» → «Ver» → «Enterado».
- **El sistema confirma:** la franja se retira.
- **Quién:** Operador, Supervisor.

### OPE-16 · Avisos de territorio
- **Pasos:** leer «Móvil P-01 lleva 20 min sin reportar posición» / «salió de la comuna» → «Cerrar aviso».
- **El sistema confirma:** el aviso desaparece.
- **Quién:** Operador, Supervisor.

### OPE-17 · Aviso ámbar «otra persona se adelantó»
- **Pasos:** leer la franja ámbar y «Cerrar».
- **El sistema confirma:** «Un incidente en estado «Asignado» no puede pasar a «Asignado».»
- **Quién:** Operador, Supervisor.

### OPE-30 · Registrar un incidente desde la sala (modal «Registrar incidente», componente ModalDeRegistro) **(sale en release 2)**
- **Qué es:** el aviso que entra por teléfono, WhatsApp, radio o mesón se anota sin salir de la sala. El botón rojo «Registrar incidente» de la barra (tecla I) abre el formulario corto.
- **Pasos:** 1) «Registrar incidente» o tecla I. 2) Canal (por defecto «Llamada telefónica»), tipo (escribir 2 o 3 letras y elegir), «Prioridad», «Dirección» con el callejero local («Escribe la calle, elige de la lista y agrega el número») y «Marcar en el mapa», «Cuándo ocurrió». 3) «Informante (opcional)», cerrado por defecto. 4) «Registrar» o Ctrl+Enter.
- **El sistema confirma:** el incidente nace «Pendiente», con folio, y aparece en todas las pantallas; la tarjeta nueva queda a la vista. Errores: «Revisa los campos marcados: el incidente no se registró.» / «Indica la fecha y la hora, o elige «Ahora».» / «No hay conexión con el servidor. Lo que escribiste se conserva: vuelve a intentarlo.» / «Esa calle no está en la lista. Escribe la dirección a mano…»
- **Casos de borde:** el borrador local nunca guarda nombre ni teléfono, caduca a las 2 h y se borra al guardar o cerrar sesión; reintentar con la misma clave no duplica; tope de 20 registros por minuto; el texto del aviso al informante es provisional (pendiente de validación jurídica).
- **Quién:** Operador (Camila), Supervisor.

### OPE-31 · «Registrar y asignar» **(sale en release 2)**
- **Pasos:** en el modal, «Registrar y asignar».
- **El sistema confirma:** se registra y abre enseguida «Asignar patrulla».
- **Quién:** Operador, Supervisor.

## Parte G · Telefonía 1511 en la sala

### TEL-01 · Atender la llamada entrante (franja BarraLlamadaEntrante) **(sale en release 3; diseño ajustado en 3b)**
- **Qué es:** cuando suena el 1511 aparece una franja bajo el encabezado de la sala (no un popup: no roba el foco ni interrumpe un modal).
- **Pasos:** 1) Ver «Sonando · Llamada entrante al 1511 · <teléfono enmascarado> · Sala 101 / Guardia 102» con los segundos corriendo. 2) Contestar en el teléfono de la sala (la telefonía es externa). 3) Tocar «Registrar desde esta llamada».
- **El sistema confirma:** la franja desaparece al contestar y la llamada queda en la lista. Número sin dato: «Número oculto».
- **Quién:** Operador, Supervisor (con permiso para registrar incidentes).

### TEL-02 · Ver la lista «Llamadas del 1511» **(sale en release 3)**
- **Pasos:** en el Tablero, columna «Llamadas del 1511»; leer la tarjeta: estado en texto («Estado: Finalizada»), «Duración», «Hablados», «N llamadas previas de este número» (desplegable).
- **El sistema confirma:** cada llamada con su estado en texto, nunca solo color. La tarjeta aparece al contestar.
- **Quién:** Operador, Supervisor.

### TEL-03 · Registrar un incidente desde la llamada **(sale en release 3)**
- **Pasos:** «Registrar desde esta llamada» (franja) o «Registrar incidente» (tarjeta) → el modal se abre con canal «Llamada» y el teléfono ya puesto → completar y «Registrar».
- **El sistema confirma:** el incidente queda vinculado a la llamada. Una llamada ya vinculada responde 409. El número completo se pide solo al abrir, queda en bitácora y nunca viaja por el canal en vivo.
- **Quién:** Operador (Camila).

### TEL-04 · Probar la telefonía en modo laboratorio **(sale en 3b)**
- **Qué es:** con el modo laboratorio encendido, el sistema acepta solo llamadas de anexos de prueba y las marca como de prueba (se purgan al terminar).
- **Pasos:** administrador/informática: encender el modo y declarar los anexos de prueba en la configuración; simular una llamada con el comando de simulación del equipo técnico.
- **El sistema confirma:** las llamadas de otros anexos se rechazan sin tocar la base; las de prueba aparecen marcadas.
- **Quién:** Administrador, informática. (No va en el video del vecino ni en el del operador.)

### TEL-05 · Leer la transcripción en vivo de la llamada **(sale en F5b)**
- **Qué es:** el texto de lo que dice quien llama aparece dentro de la tarjeta de la llamada, en la sala, mientras habla. Solo si el ajuste `transcribir_llamadas` está encendido; nace apagado hasta la validación de Asesoría Jurídica (aviso al inicio de la llamada, base de licitud y plazo).
- **Pasos:** abrir la tarjeta de la llamada; leer el recuadro; si se desplazó hacia arriba, tocar «Ir a lo último».
- **El sistema confirma:** recuadro «Transcripción en vivo de la llamada» con el aviso «Transcripción automática: puede tener errores. No reemplaza lo que dice el vecino.» La columna del 1511 se ensancha mientras hay transcripción.
- **Casos de borde:** el texto se guarda cifrado, no viaja por el aviso en vivo y se purga por plazo (180 días propuestos).
- **Quién:** Operador, Supervisor.

### TEL-06 · El sistema purga las llamadas y transcripciones **(sale en release 3 / F5b)**
- **Pasos:** ninguno.
- **El sistema confirma:** las llamadas sin incidente se purgan a los 180 días; las vinculadas pierden teléfono e índice al anonimizar al denunciante.
- **Quién:** Todos (automático).

## Parte H · Panel de gestión (operador, supervisor, jefatura, administrador)

### OPE-01 · Abrir el turno de una patrulla
- **Pasos:** «Turnos» → «Nuevo» → «Móvil», «Odómetro inicial (km)», «Dotación» (un conductor), «Patrullaje mixto» → guardar.
- **El sistema confirma:** «El turno queda abierto al guardar…» Errores: «No se pudo abrir el turno — La dotación tiene que llevar exactamente un conductor.»
- **Quién:** Operador, Supervisor, Administrador.

### OPE-02 · Cambiar el móvil sin cerrar el turno
- **Pasos:** «Cambiar móvil» → odómetros → confirmar.
- **El sistema confirma:** «El turno sigue con el móvil P-02».
- **Quién:** Operador, Supervisor, Administrador.

### OPE-03 · Cerrar un turno desde el panel
- **Pasos:** «Cerrar turno» → «Odómetro final (km)».
- **El sistema confirma:** «Turno cerrado — La dotación quedó libre para abrir otro turno.»
- **Quién:** Operador, Supervisor, Administrador.

### OPE-18 · Registrar un incidente por otro canal desde el panel
- **Pasos:** «Incidentes» → «Nuevo» → tipo, canal, dirección «Geocodificar» → «Quién avisa» (cifrado).
- **El sistema confirma:** aparece en la sala; «Dirección ubicada — Revisa el punto antes de despachar.»
- **Quién:** Operador, Supervisor, Administrador. (Desde release 2 se prefiere OPE-30.)

### OPE-19 · Pedir la ubicación al afectado con un enlace
- **Pasos:** «Más» → «Pedir ubicación al afectado» → «Generar» → copiar el enlace.
- **El sistema confirma:** «Enlace generado — copialo ahora»; vence a los 15 minutos. En la sala el botón aparece deshabilitado («próximamente»).
- **Quién:** Operador, Supervisor.

### OPE-20 · Confirmar o descartar en lote
- **Pasos:** pestañas de «Incidentes» → marcar → «Confirmar los seleccionados» / «Descartar los seleccionados».
- **El sistema confirma:** «N avisos confirmados — Ya están en la cola de despacho.»
- **Quién:** Operador, Supervisor.

### OPE-21 · Sumar o liberar una patrulla de apoyo
- **Pasos:** «Sumar apoyo» → «Sumar»; «Liberar apoyo».
- **El sistema confirma:** «P-02 sumada de apoyo — Incidente 2026-000123.»
- **Quién:** Operador, Supervisor.

### OPE-22 · Registrar por radio el acuse o la llegada
- **Pasos:** «Aceptar» → «Registrar que la patrulla acusó recibo»; «En sitio».
- **El sistema confirma:** estado «Aceptado» y luego «En sitio».
- **Quién:** Operador, Supervisor.

### OPE-23 · Resolver desde el panel con desenlace
- **Pasos:** «Resolver» → «Desenlace» → «Plantilla de cierre» → «Nota de cierre».
- **El sistema confirma:** «Resuelto» con su desenlace.
- **Quién:** Operador, Supervisor.

### OPE-25 · Nota de traspaso de turno
- **Pasos:** «Escribir una novedad» → «Publicar».
- **El sistema confirma:** «Nota de traspaso publicada.»
- **Quién:** Operador, Supervisor, Jefatura.

### OPE-26 · «Mi turno»
- **Pasos:** abrir «Mi turno».
- **El sistema confirma:** «Despachados», «Cerrados», «Tiempo medio de asignación».
- **Quién:** Operador, Supervisor.

### OPE-27 · Vista muro
- **Pasos:** abrir «Muro» en la pantalla de la pared.
- **El sistema confirma:** «Incidentes abiertos (N)» y patrullas en turno.
- **Quién:** Operador, Supervisor.

### OPE-28 · Recibir una solicitud ARCOP en el mesón
- **Pasos:** «Acreditar edad (ARCOP)» si falta → «Solicitudes ARCOP» → «Nuevo» → «RUN leído de la cédula» → derecho → guardar.
- **El sistema confirma:** «Fecha de nacimiento acreditada — Ya se puede recibir una solicitud ARCOP de esta persona.»; la solicitud queda «Recibida» con su plazo legal.
- **Quién:** Operador.

### OPE-29 · Mantener la flota
- **Pasos:** «Móviles», «Combustible», «Inventario» → «Nuevo».
- **El sistema confirma:** mensaje estándar de guardado; «Señal» (Al día / Retrasada / Sin señal).
- **Quién:** Operador, Supervisor, Administrador.

### OPE-32 · Agrupar avisos del mismo hecho **(sale en release 2)**
- **Pasos:** «Agrupar con otro incidente» (o «Agrupar los seleccionados») → elegir el caso principal.
- **El sistema confirma:** el repetido se cierra como descarte con motivo; el principal muestra «Confianza» («Un aviso», «2 fuentes», «3 o más fuentes»). El vecino sigue viendo el avance sin el folio del caso principal. Un pánico no se agrupa.
- **Quién:** Supervisor (exige permiso de cancelar), Gestión de riesgo (solo avisos no despachados).

### GRI-01 · Gestión de riesgo ve solo las emergencias **(sale en release 2)**
- **Pasos:** ingresar → ver los cinco tipos del grupo «Emergencias» (incendio en casa, incendio forestal, inundación, daños por sismo, árbol o cable caído) y agrupar repetidos.
- **El sistema confirma:** no ve consola, canales en vivo ni incidentes que no son emergencias.
- **Quién:** Gestión de riesgo (la Muni debe confirmar quién es el encargado, Ley 21.364).

### SUP-01 · Cancelar un incidente con motivo
- **Pasos:** «Cancelar el incidente» → «Motivo» → confirmar.
- **El sistema confirma:** el vecino ve «Cerrado por la central.»
- **Quién:** Supervisor, Administrador.

### SUP-02 · Revisar los cierres objetados
- **Pasos:** «Respuestas de vecinos» → «Leer».
- **El sistema confirma:** queda en la bitácora «Respuesta del vecino leída».
- **Quién:** Supervisor (solo «No»), Jefatura.

### SUP-03 · Escuchar y retener el audio de terreno
- **Pasos:** «Cronología de audio» → reproducir; «Retener por procedimiento en curso» → «Motivo» → «Retener».
- **El sistema confirma:** «Grabación retenida».
- **Quién:** Supervisor, Jefatura.

### SUP-04 · Ver la foto original
- **Pasos:** «Ver original (queda registrado)» → «Motivo» → «Ver original».
- **El sistema confirma:** queda registrado quién, cuándo y con qué motivo.
- **Quién:** Supervisor, Jefatura.

### SUP-05 · Reproducir un incidente cerrado
- **Pasos:** «Reproducir en la consola» → «Reproducir» / «Velocidad».
- **El sistema confirma:** recorrido del móvil e hitos. Error: «El rastro GPS de este incidente ya no está disponible…»
- **Quién:** Supervisor, Jefatura.

### SUP-06 · Revocar el acceso de terreno
- **Pasos:** «Usuarios» → «Revocar acceso de terreno» → «Motivo» → casillas → «Revocar».
- **El sistema confirma:** «Acceso de terreno revocado».
- **Quién:** Supervisor, Administrador.

### SUP-07 · Tablero de gestión
- **Pasos:** «Tablero de gestión» → meses y «Mínimo de casos».
- **El sistema confirma:** mediana y percentil 90 por franja y por tipo.
- **Quién:** Supervisor, Jefatura.

### SUP-08 · Resolver una solicitud ARCOP y entregar el expediente
- **Pasos:** «Tomar» → «Resolver» (con fundamento) / «Rectificar» / «Suprimir» → «Descargar el expediente».
- **El sistema confirma:** «Solicitud acogida.» / «Rectificación aplicada y solicitud acogida.»
- **Quién:** Supervisor, Administrador.

### SUP-09 · Tipos de incidente (SLA y protocolo)
- **Pasos:** «Tipos de incidente» → «SLA propio y protocolo».
- **El sistema confirma:** la sala aplica el plazo propio y muestra el protocolo en la ficha.
- **Quién:** Supervisor, Administrador.

### JEF-01 · Escritorio del panel
- **Pasos:** entrar a `/admin`.
- **El sistema confirma:** tarjetas de satisfacción, flota, ARCOP y alertas.
- **Quién:** Jefatura (y demás según permisos).

### JEF-02 · Plantillas de cierre
- **Pasos:** «Plantillas de cierre» → «Nuevo».
- **El sistema confirma:** aparece en «Resolver» de la sala y del panel.
- **Quién:** Jefatura, Administrador.

### JEF-03 · Mantenciones y vencimientos
- **Pasos:** «Mantenciones» → «Nuevo».
- **El sistema confirma:** actualiza el kilometraje si es mayor; tarjeta «Vencidos / Vencen pronto».
- **Quién:** Jefatura, Administrador.

### JEF-04 · Moderar respuestas de vecinos
- **Pasos:** «Leer» → «Aprobar para el equipo» o «Descartar».
- **El sistema confirma:** «Aprobada para el equipo» / «Descartada».
- **Quién:** Jefatura.

### JEF-05 · Entregar una copia del audio
- **Pasos:** «Descargar» → «Motivo y destinatario» → «Entregar copia».
- **El sistema confirma:** descarga por enlace firmado y queda el registro de entregas.
- **Quién:** Jefatura.

### JEF-06 · Reporte de operación y CSV
- **Pasos:** «Reporte de operación» → «Desde» / «Hasta» → «Descargar histórico (CSV)».
- **El sistema confirma:** descarga del CSV UTF-8; error «El período no puede superar los 400 días.»
- **Quién:** Jefatura, Supervisor, Operador.

### JEF-07 · Tendencias
- **Pasos:** «Tendencias» → período.
- **El sistema confirma:** actual contra anterior por tipo.
- **Quién:** Jefatura, Supervisor, Operador.

### JEF-08 · Seguir solicitudes ARCOP
- **Pasos:** «Solicitudes ARCOP» → filtro «Plazo legal».
- **El sistema confirma:** listado con estado y vencimiento.
- **Quién:** Jefatura.

### ADM-01 · Crear una cuenta y asignarle rol
- **Pasos:** «Usuarios» → «Nuevo» → nombre, correo, contraseña, «Roles».
- **El sistema confirma:** «Contraseña segura generada — Haz clic en el icono del ojo para verla.» Error: «No se puede quitar el rol al último administrador…»
- **Quién:** Administrador.

### ADM-02 · Editar o eliminar una cuenta
- **Pasos:** abrir la cuenta → guardar o «Eliminar».
- **El sistema confirma:** cambiar roles cierra las sesiones de esa cuenta.
- **Quién:** Administrador.

### ADM-03 · Roles y permisos
- **Pasos:** «Roles» → marcar permisos.
- **El sistema confirma:** guardado.
- **Quién:** Administrador.

### ADM-04 · Auditoría
- **Pasos:** «Auditoría»; en la consola «Eventos» → «Filtrar eventos».
- **El sistema confirma:** «N de M eventos coinciden con el filtro.»
- **Quién:** Administrador.

### ADM-05 · Salud del sistema
- **Pasos:** «Salud del sistema».
- **El sistema confirma:** «Los avisos de denuncias y pánico se están entregando.»; rojo: «Base de datos — No responde…»
- **Quién:** Administrador (lectura para los demás).

### ADM-06 · Tours de ayuda
- **Pasos:** «Onboarding» → «Nuevo» → «Previsualizar».
- **El sistema confirma:** guardado.
- **Quién:** Administrador.

### ADM-07 · Escritorio de la consola
- **Pasos:** abrir `/consola`.
- **El sistema confirma:** «Cuentas con acceso», «Eventos de hoy», «Entorno».
- **Quién:** Administrador y demás.

### ADM-08 · Restablecer el segundo factor de otra cuenta **(sale en release 2)**
- **Pasos:** «Usuarios» → «Restablecer segundo factor» → motivo → código TOTP vigente.
- **El sistema confirma:** borra los métodos de la cuenta, le corta sesiones y tokens y avisa por correo. Tope de 3 intentos por hora.
- **Quién:** Administrador (sesión verificada con TOTP o passkey).

### ADM-09 · Interruptores del sistema y método fuerte **(sale en release 2 en lo nuevo)**
- **Pasos:** «Interruptores del sistema» → encender o apagar con motivo; «Teléfono de emergencia» (1511 por defecto); «Método fuerte para administradores».
- **El sistema confirma:** el cambio queda auditado; encender el método fuerte cierra las sesiones de los administradores y cada uno vuelve a ingresar.
- **Quién:** Administrador.

## Parte I · Lo que el sistema hace solo

### AUT-01 · Escalar los avisos sin atender
- **El sistema confirma:** correo «Aviso sin atender · Folio 2026-000123».
- **Quién:** Central y escalón superior.

### AUT-02 · Patrullas sin señal o detenidas
- **El sistema confirma:** aviso en la sala y notificación.
- **Quién:** Central.

### AUT-03 · Cruce del límite comunal
- **El sistema confirma:** «Móvil P-01 salió de la comuna».
- **Quién:** Central.

### AUT-04 · Avisar al vecino y a la central en vivo
- **El sistema confirma:** sala al instante; correo y notificación «Tu aviso tiene novedades.»
- **Quién:** Central, Vecino.

### AUT-05 · Entregar el siguiente de la cola
- **El sistema confirma:** el teléfono suena con el nuevo «Incidente asignado».
- **Quién:** Patrullero, Central.

### AUT-06 · Cerrar turnos olvidados
- **El sistema confirma:** estado «Cerrado automáticamente» tras 16 horas.
- **Quién:** Central.

### AUT-07 · Anonimizar y borrar por plazo
- **El sistema confirma:** «Audio borrado por plazo de conservación»; fichas antiguas sin datos del denunciante. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.
- **Quién:** Todos.

### AUT-08 · Respaldar la base de datos
- **El sistema confirma:** se ve en «Salud del sistema».
- **Quién:** Administrador.

### AUT-09 · Incidentes desde las cámaras (`eventos-de-camaras`)
- **El sistema confirma:** canal «Cámara» con miniatura.
- **Quién:** Central.

### AUT-10 · Procesar las fotos de terreno
- **El sistema confirma:** fotos sin EXIF; patente sugerida; copia difuminada.
- **Quién:** Todos.

### AUT-11 · Transcribir audios y dictados
- **El sistema confirma:** transcripción en la «Cronología de audio».
- **Quién:** Supervisor, Jefatura.

### AUT-12 · Avisar de un checklist incompleto
- **El sistema confirma:** notificación con el turno y los ítems faltantes.
- **Quién:** Supervisor, Administrador.

# 4. Archivos que se generan

Comprobante del aviso (PDF del navegador) con código y QR (release 2) · correo de cambio de estado · correo de recuperación de avisos · enlace de ubicación · histórico CSV (JEF-06) · expediente ARCOP en JSON (SUP-08) · copia de audio (JEF-05) · foto original (SUP-04) · correo de escalamiento (AUT-01) · APK firmada (INS-01).

# 5. Matriz de cobertura por rol

| Área | Vecino | Operador | Supervisor | Patrullero | Jefatura | Administrador | Gestión de riesgo |
|---|---|---|---|---|---|---|---|
| Portada, denuncia, consulta | usa | — | — | — | — | — | — |
| App de terreno | — | — | — | usa | — | — | — |
| Instalar y actualizar APK | — | — | — | usa | — | gestiona | — |
| Sala y llamadas 1511 | — | gestiona | gestiona | — | ve capas | ve | sin acceso |
| Incidentes (panel) | — | gestiona | gestiona + cancela | — | ve | gestiona | solo emergencias |
| Reportes | — | ve | ve | — | ve | ve | — |
| Usuarios, roles, auditoría, interruptores | — | — | revoca terreno | — | — | gestiona | — |

# 6. Lo que no se pudo determinar

- Qué significan exactamente «release 2», «release 3» y «3b» para César: se asumió release 2 = develop sobre main, release 3 = rama `release3/telefonia-app`, 3b = ajustes de diseño de la llamada y modo laboratorio. Confirmar.
- Mensajes no verificados en vivo (se leyeron del código y manuales); confirmar al grabar.
- El nombre exacto de los botones del panel del catálogo de actualizaciones (no está en este repo).
- Qué texto exacto muestra el modo laboratorio en la interfaz (no hay pantalla propia visible en el código leído).
- Si `pwa-del-vecino` y `denuncia-en-react` estarán encendidos en la demo.
