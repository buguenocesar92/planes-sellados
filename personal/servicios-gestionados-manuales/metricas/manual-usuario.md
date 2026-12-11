# Métricas — Catálogo funcional y manual de usuario

> **Métricas** es el servicio de Hefesto para que una pyme sepa cuánta gente visita su sitio web, de dónde llega,
> qué páginas mira y qué botones pulsa, sin usar cookies de seguimiento.
> Tiene tres caras: el **código de seguimiento** que se pone en el sitio de la pyme, el **panel** donde se miran las
> cifras y el **enlace compartido**, una página de solo lectura para quien no tiene cuenta.
> Funciona con Umami, software libre bajo licencia MIT. Hefesto no está afiliado a Umami.

## Nota inicial: cómo leer este documento

- **Nada de esto se probó en vivo.** El servicio aún no está disponible y no había una instalación donde entrar.
  Los nombres de pantallas, botones y mensajes salen de dos fuentes: el archivo de idioma español de Umami 3.4.0
  (`public/intl/messages/es-ES.json`, la versión que fija el kit de Hefesto) y la documentación oficial
  (docs.umami.is, que describe la versión más reciente y está en inglés). Los textos en español se citan tal cual.
- La documentación nombra los botones en inglés. Aquí se usa la etiqueta española que el archivo de idioma trae
  para ese mismo botón. La **ubicación** de cada botón viene de la documentación; el **texto**, del archivo de
  idioma. Que ambos coincidan en pantalla no se comprobó.
- Lo que no se pudo confirmar en ninguna de las dos fuentes lleva la marca **[sin verificar]**.
- Lo que depende de Hefesto y todavía no existe lleva la marca **[según diseño, aún no construido]**: alta en un
  clic, ingreso con la cuenta Hefesto, respaldos, pedidos a Hefesto desde el panel de cliente.
- La documentación oficial describe funciones de versiones posteriores a la 3.4.0. Donde se sabe, se indica.
- Los datos de ejemplo son ficticios (dominios `ejemplo.cl`).
- Precio del servicio: **[precio por definir]**.
- Este manual describe lo que el producto hace. **No es asesoría legal:** si el sitio de la pyme necesita o no un
  aviso o un consentimiento para medir visitas es una evaluación legal que está pendiente.
- Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**.

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es **Cerámica Quillay**, una tienda ficticia que vende loza hecha a mano por internet. Su sitio
es `ceramicaquillay.ejemplo.cl`.

- **Carolina Araya** — dueña, mira las cifras · foto: `demo/assets/carolina.png` · hace la loza y decide en qué
  gastar la plata de publicidad; quiere saber, sin tecnicismos, si la campaña sirvió.
- **Javiera Muñoz** — lleva el Instagram de la tienda, por horas · foto: `demo/assets/javiera.png` · no tiene
  cuenta en el panel; recibe un enlace compartido para ver cómo le fue a sus publicaciones.
- **Benjamín Soto** — mantiene el sitio web · foto: `demo/assets/benjamin.png` · arma y arregla la tienda en
  línea; pone el código de seguimiento y marca los botones que interesa medir.
- **Patricia Lagos** — administradora de la pyme · foto: `demo/assets/patricia.png` · socia de Carolina, lleva lo
  administrativo; decide quién entra, qué se comparte y responde cuando alguien pregunta por sus datos.
- **Tomás Rivas** — operación de Hefesto · foto: `demo/assets/tomas.png` · mantiene el servicio funcionando: crea
  las cuentas, cuida las actualizaciones y los respaldos. No interpreta las cifras por la pyme.

> Prompt de cada retrato (se generan aparte, una sola vez por personaje): rostro ficticio, expresión amable, fondo
> neutro, foto tipo carnet. Carolina: mujer de unos 40 años. Javiera: mujer de unos 25. Benjamín: hombre de unos
> 30. Patricia: mujer de unos 50. Tomás: hombre de unos 35. Nunca una persona real.

# El recorrido de un caso (de punta a punta)

**Carolina** va a pagar publicidad en Instagram para la colección de Navidad y quiere saber si eso trae visitas a
la tienda. Hasta hoy solo ve los «me gusta».

**Patricia** activa Métricas. **Benjamín** agrega el sitio de la tienda en el panel, copia el código de seguimiento
y lo pega en la tienda en línea. Además marca el botón «Pedir por WhatsApp» para que cada pulsación se cuente como
un evento. Desde ese momento empiezan a aparecer visitas.

**Javiera** publica la campaña. Para poder distinguirla del resto de las visitas, en la biografía y en los anuncios
no pone la dirección de la tienda a secas: usa un enlace de campaña que Benjamín creó en el panel.

Una semana después, **Carolina** abre el panel, elige «Últimos 7 días» y mira el resumen: visitantes, visitas,
páginas más vistas y de dónde llegó la gente. Filtra por Instagram y pulsa «Comparar» contra el periodo anterior.
Ve que las visitas desde Instagram subieron, que casi todas llegan desde el teléfono y que el botón de WhatsApp se
pulsó más que la semana pasada. No ve nombres ni correos de nadie: ve cantidades.

**Patricia** crea un enlace compartido con solo el resumen y se lo manda a **Javiera**, que lo abre sin cuenta ni
contraseña. Cuando termina la campaña, Patricia quita ese enlace.

En enero una clienta escribe preguntando qué datos guarda la tienda sobre sus visitas. **Patricia** le responde con
lo que el servicio registra y lo que no, y explica que las visitas no quedan asociadas a su nombre. **Tomás**, de
Hefesto, no miró las cifras en ningún momento: creó las cuentas y mantuvo el servicio andando.

**Traspasos:** lo que Benjamín instala en el sitio produce las cifras que Carolina mira. Lo que Carolina filtra,
Patricia lo comparte con Javiera como página de solo lectura. Lo que Patricia no puede hacer sola (crear o eliminar
cuentas, borrar un registro puntual) lo hace Tomás a pedido de ella.

---

# Parte 1 · Lo que se ve sin cuenta: el enlace compartido

## 1.1 Abrir un enlace compartido

- **Qué es / para qué:** una página de solo lectura con las cifras de un sitio. Sirve para mostrarlas a alguien de
  fuera (una agencia, un socio, quien lleva las redes) sin darle una cuenta.
- **Pasos:**
  1. Abrir la dirección que envió la pyme.
  2. Mirar las cifras. Se pueden cambiar las fechas **[sin verificar: qué controles quedan disponibles para quien
     mira]**.
- **El sistema confirma:** se abre la página con las vistas que la pyme eligió mostrar, y nada más.
- **Quién:** cualquier persona que tenga la dirección (Javiera).
- **Para saber:**
  - No pide usuario ni contraseña. **Quien tenga la dirección, entra.** No hay que publicarla ni reenviarla sin
    pensar.
  - La página muestra el nombre del software: el archivo de idioma trae el texto «Analíticas de {nombre}» para el
    pie de estas páginas. Quitarlo es una función de pago del servicio propio de Umami; Hefesto no modifica el
    software, así que el nombre queda a la vista.
- **Si algo falla:** «No encontrado» o «Página no encontrada»: la pyme quitó el enlace o la dirección está mal
  copiada.

## 1.2 Leer las cifras principales

- **Qué es / para qué:** entender los cinco números de arriba, que son los mismos en el enlace compartido y en el
  panel.
- **Pasos:** leer la fila de cifras del resumen:
  - **«Visitantes»**: cuántos navegadores distintos entraron. No son personas con nombre: la misma persona desde
    el teléfono y desde el computador cuenta dos veces.
  - **«Visitas»**: cuántas veces entraron. Un mismo visitante puede hacer varias visitas.
  - **«Vistas»**: cuántas páginas se abrieron en total.
  - **«Porcentaje de rebote»**: de cada cien visitas, cuántas vieron una sola página y se fueron.
  - **«Tiempo promedio de visita»**: cuánto duran, en promedio, las visitas de más de una página.
- **El sistema confirma:** bajo las cifras hay un gráfico por día u hora, y tarjetas con «Páginas», «Referido
  desde», «Navegadores», «Sistema», «Dispositivos», «Países» y otras **[sin verificar: la lista exacta de tarjetas
  y su orden]**.
- **Quién:** Javiera, Carolina.
- **Leer con cuidado:** son cifras aproximadas. Los bloqueadores de publicidad y los navegadores que piden no ser
  medidos dejan visitas fuera. Sirven para ver tendencias y comparar, no para cuadrar con las ventas.

---

# Parte 2 · Entrar al panel

## 2.1 Ingresar

- **Qué es / para qué:** la entrada de quienes trabajan en la pyme.
- **Pasos (diseño de Hefesto):** abrir Métricas desde el panel de cliente de Hefesto **[según diseño, aún no
  construido]**. El software no admite el ingreso con una cuenta externa, así que no habrá botón «Entrar con
  Hefesto»: cada persona tiene un usuario y una contraseña propios de Métricas.
- **Pasos (lo que el producto trae):** escribir «Nombre de usuario» y «Contraseña», y pulsar «Iniciar sesión».
- **El sistema confirma:** se abre el panel con la lista de sitios.
- **Quién:** Carolina, Benjamín, Patricia.
- **Si algo falla:** «Nombre de usuario o contraseña incorrectos.»
- **Si olvidé la contraseña:** las fuentes consultadas no describen una recuperación por correo. El camino es
  pedirle a quien administra las cuentas que fije una clave nueva (tarea 7.5) y cambiarla al entrar (2.2).
- **Cómo llega la primera contraseña:** **[según diseño, aún no construido]**. El diseño de Hefesto habla de un
  enlace para que cada persona fije su clave; el producto no trae esa función en las fuentes consultadas, así que
  este paso está sin resolver.

## 2.2 Cambiar la contraseña

- **Pasos:**
  1. Pulsar el botón de perfil en la barra lateral y elegir «Ajustes».
  2. Abrir «Seguridad» y pulsar «Cambiar contraseña». (En la versión 3.4.0 ese botón podría estar en «Perfil»: la
     documentación dice que se movió a «Seguridad» en la versión siguiente.)
  3. Escribir «Contraseña actual», «Nueva contraseña» y «Confirmar contraseña», y «Guardar».
- **El sistema confirma:** «Guardado».
- **Quién:** cada persona, para su propia cuenta.
- **Si algo falla:** «Las contraseñas no coinciden» · «Longitud mínima de {n} caracteres».

## 2.3 Activar el segundo paso de seguridad

- **Qué es / para qué:** pedir, además de la clave, un código del teléfono.
- **Pasos:**
  1. Botón de perfil → «Ajustes» → «Seguridad».
  2. En «Autenticación de dos factores», pulsar «Habilitar 2FA».
  3. «Paso 1»: «Escanear código QR» con una aplicación de autenticación. Si no se puede: «¿No puedes escanear el
     código QR?» → «Introduzca este secreto en su lugar:».
  4. «Paso 2»: «Ingrese el código de 6 dígitos que ve en su aplicación de autenticación.»
  5. En «Guarde sus códigos de respaldo», pulsar «Descargar códigos» y marcar «He guardado mis códigos de
     respaldo».
- **El sistema confirma:** «Autenticación de dos factores habilitada» y el estado «Activo».
- **Quién:** cada persona. Quien administra las cuentas puede exigirlo a una persona, a un equipo o a todos.
- **Para saber:**
  - Los códigos de respaldo son diez, sirven una vez cada uno y no se vuelven a mostrar. El archivo que se
    descarga lleva el título «Umami - Códigos de respaldo de autenticación de dos factores».
  - Si se pierde el teléfono: al entrar, elegir «Utilice un código de respaldo en su lugar». Si tampoco hay
    códigos, quien administra las cuentas usa «Restablecer 2FA».
- **Si algo falla:** «Código de verificación no válido. Por favor inténtalo de nuevo.» · «Este código ya ha sido
  utilizado. Espere el siguiente código.» · «Demasiados intentos fallidos. Su cuenta está bloqueada
  temporalmente.» (según la documentación, cinco intentos fallidos bloquean por 15 minutos).

## 2.4 Ajustar idioma, zona horaria y fechas por defecto

- **Qué es / para qué:** que el panel hable español y que los días empiecen a la hora de Chile.
- **Pasos:** botón de perfil → «Ajustes» → «Preferencias». Elegir «Intervalo por defecto», «Zona horaria»,
  «Idioma» y «Tema».
- **El sistema confirma:** el panel cambia de inmediato **[sin verificar: si muestra un aviso]**.
- **Quién:** cada persona.
- **Para saber:** estas preferencias se guardan en el navegador. En otro computador o en el teléfono hay que
  elegirlas de nuevo. Si la zona horaria está mal, las visitas de la noche aparecen en el día equivocado.

---

# Parte 3 · Mirar las cifras

## 3.1 Abrir el resumen de un sitio

- **Qué es / para qué:** la pantalla principal: cuánta gente entró y qué miró.
- **Pasos:**
  1. Pulsar «Sitios web» en la barra lateral.
  2. En la fila del sitio, pulsar «Visualizar».
- **El sistema confirma:** se abre «Resumen» con las cifras de 1.2, el gráfico y las tarjetas. Si todavía no hay
  visitas: «No hay información disponible.»
- **Quién:** Carolina, Benjamín, Patricia.
- **Si no aparece ningún sitio:** «No tienes ningún sitio web configurado.» Falta agregarlo (6.1) o falta que te
  sumen al equipo que lo tiene (7.2).

## 3.2 Elegir las fechas

- **Qué es / para qué:** decidir qué periodo se mira.
- **Pasos:** usar el selector de fechas de la parte superior. El archivo de idioma trae estas opciones: «Hoy»,
  «Ayer», «Esta semana», «Este mes», «Este año», «Últimas {x} horas», «Últimos {x} días», «Últimos {x} meses»,
  «Todos los tiempos» e «Intervalo personalizado» **[sin verificar: cuáles aparecen y con qué números]**.
- **El sistema confirma:** todas las cifras y tarjetas se recalculan para ese periodo.
- **Quién:** Carolina, Benjamín, Patricia.
- **Para saber:** las fechas elegidas en el resumen se mantienen al pasar a las demás pantallas e informes del
  mismo sitio.

## 3.3 Filtrar

- **Qué es / para qué:** responder preguntas concretas: «¿y solo desde el teléfono?», «¿y solo los que llegaron
  desde Instagram?».
- **Pasos:**
  1. Pulsar «Filtro», o pulsar directamente una fila de cualquier tarjeta del resumen (por ejemplo, «Móvil» en
     «Dispositivos»).
  2. Elegir el campo. La documentación los agrupa así: dirección de la página («Ruta», «Parámetros de consulta»,
     «Título de página»), origen («Referido»), lugar («País», «Región», «Ciudad»), equipo («Navegador»,
     «Sistema», «Dispositivo»), campaña («UTM Fuente», «UTM Medio», «UTM Campaña», «UTM Contenido», «UTM
     Término») y otros («Nombre de host», «ID distinto», «Etiqueta», «Evento»).
  3. Elegir la condición: «Es igual a», «No es igual a», «Contiene», «No contiene», «Coincide con expresión
     regular» o «No coincide con expresión regular».
  4. Con más de un filtro, elegir en «Coincidencia» si deben cumplirse «Todo» o «Cualquiera».
  5. «Aplicar».
- **El sistema confirma:** los filtros activos quedan a la vista arriba de la página. Sin resultados: «No se
  encontraron resultados.»
- **Quién:** Carolina, Benjamín, Patricia.
- **Para quitar:** «Limpiar todo».

## 3.4 Comparar con un periodo anterior

- **Qué es / para qué:** saber si esta semana fue mejor o peor que la anterior.
- **Pasos:** abrir «Comparar» y elegir «Periodo anterior» (el mismo largo de tiempo, justo antes) o «Año
  anterior» (las mismas fechas, un año atrás).
- **El sistema confirma:** cada cifra muestra su variación en porcentaje y el gráfico agrega las líneas del periodo
  anterior.
- **Quién:** Carolina, Patricia.
- **Para saber:** la variación se marca con color verde o rojo, y también con el número. Si el periodo elegido aún
  no termina («Hoy», «Este mes»), la comparación correcta contra la parte ya transcurrida llegó en una versión
  posterior a la 3.4.0; en la del kit conviene comparar periodos ya cerrados.

## 3.5 Ver quién está en el sitio ahora

- **Qué es / para qué:** mirar la actividad del momento, útil justo después de publicar algo.
- **Pasos:** abrir «Tiempo real».
- **El sistema confirma:** el número de visitantes del momento («{x} activos») y un registro que se va llenando
  con líneas como «Visitante desde **Chile** usando **Chrome** en **Android** **Móvil**» y «**pedir_whatsapp** en
  /coleccion-navidad».
- **Quién:** Carolina, Benjamín.

## 3.6 Ver de dónde llega la gente

- **Qué es / para qué:** la pregunta del caso: ¿la campaña trae visitas?
- **Pasos:** hay tres formas, de la más simple a la más precisa.
  1. **Mirar «Referido desde»** en el resumen: lista los sitios desde donde llegó la gente. Quien no viene de
     ningún sitio aparece como «Directo». El panel agrupa además por «Canales»: «Directo», «Búsqueda orgánica»,
     «Social orgánico», «Social pagado», «Anuncios pagados», «Referencia» y otros.
  2. **Usar un enlace de campaña** (tarea 4.5) en la biografía y en los anuncios, y mirar cuántas veces se pulsó.
  3. **Abrir el informe «UTM»**, que separa las visitas por las etiquetas de campaña que se agregan al final de la
     dirección (`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`).
- **El sistema confirma:** la lista con cantidades por origen.
- **Quién:** Carolina, Patricia.
- **Tres advertencias honestas:**
  - **El informe «UTM» puede salir vacío.** La plantilla de código que trae el kit de Hefesto le indica al sitio
    que **no** registre lo que va después del signo `?` en la dirección, para no guardar datos personales por
    accidente. Las etiquetas de campaña van justo ahí. Para usarlas hay que cambiar ese ajuste del código (6.3), y
    eso se decide con Hefesto.
  - **Instagram no siempre se identifica.** Mucha gente abre los enlaces desde la aplicación del teléfono, y esa
    visita puede aparecer como «Directo». Por eso conviene el enlace de campaña.
  - **Una visita no es una venta.** El panel dice cuánta gente llegó y qué pulsó, no cuánto compró.

## 3.7 Mirar las sesiones

- **Qué es / para qué:** una lista de visitas, una por una, con lo que hizo cada una. Sirve para entender
  recorridos, no para identificar personas.
- **Pasos:** abrir «Sesiones». Pulsar el avatar de una fila para ver el detalle.
- **El sistema confirma:** el detalle de esa sesión: país, región y ciudad aproximados, navegador, sistema,
  dispositivo, «Primera vez visto», «Visto por última vez» y la lista de páginas vistas y eventos, en orden.
- **Quién:** Benjamín, Patricia.
- **Lo que hay que saber:** aquí no aparece ningún nombre, correo ni teléfono. Pero sí queda el recorrido de un
  navegador concreto, con ciudad y equipo. La documentación del propio software dice que su identificador «no es
  una garantía de anonimato absoluto». Ver «Datos de los visitantes: qué se guarda y qué no».

## 3.8 Guardar un filtro para reutilizarlo (segmento)

- **Qué es / para qué:** no armar cada vez el mismo filtro («visitas desde Instagram en teléfono»).
- **Pasos:** en «Resumen», aplicar los filtros y pulsar «Guardar segmento». Para usarlo después: agregar un
  filtro, abrir la pestaña «Segmentos», elegirlo y «Aplicar».
- **El sistema confirma:** «Guardado».
- **Quién:** Carolina, Benjamín, Patricia (quien solo puede ver no guarda).
- También se administran desde «Segmentos» en la barra lateral; el texto del botón para crear uno ahí está **[sin
  verificar]**.

---

# Parte 4 · Eventos, objetivos e informes

## 4.1 Marcar un botón para contarlo (evento)

- **Qué es / para qué:** contar una acción que no es abrir una página: pulsar «Pedir por WhatsApp», descargar el
  catálogo, enviar el formulario de contacto.
- **Pasos:**
  1. Elegir un nombre corto y claro para el evento, por ejemplo `pedir_whatsapp`. Máximo 50 caracteres.
  2. En el código del sitio, agregar al botón el atributo `data-umami-event="pedir_whatsapp"`.
  3. Publicar el cambio y pulsar el botón una vez para probar.
- **El sistema confirma:** el evento aparece en «Eventos» del sitio y en «Tiempo real».
- **Quién:** Benjamín (hay que editar el sitio; no se hace desde el panel).
- **Reglas que cuidan los datos:**
  - **Nunca enviar datos de personas** como parte de un evento: ni nombre, ni RUT, ni correo, ni teléfono, ni lo
    que alguien escribió en un formulario.
  - El evento «formulario enviado» se marca cuando el envío resultó bien, no al pulsar el botón.
  - Un clic en WhatsApp mide intención; no dice si hubo conversación ni venta.

## 4.2 Ver los eventos

- **Pasos:** abrir «Eventos» en el sitio. La pestaña «Propiedades» muestra los datos adicionales que el sitio
  envía con cada evento, si los hay.
- **El sistema confirma:** un gráfico y una tabla con cada evento y cuántas veces ocurrió. Sin eventos: «No hay
  datos de eventos disponibles.»
- **Quién:** Carolina, Benjamín, Patricia.

## 4.3 Crear un objetivo

- **Qué es / para qué:** medir cuántos visitantes hicieron lo que a la pyme le importa: llegar a la página
  «gracias por tu compra» o pulsar el botón de WhatsApp.
- **Pasos:**
  1. Abrir «Objetivos» en el sitio y pulsar el botón para agregar uno **[sin verificar: el texto del botón en
     español]**.
  2. Elegir el tipo: «Página vista» (y escribir la dirección, por ejemplo `/gracias`) o «Evento lanzado» (y
     escribir el nombre, por ejemplo `pedir_whatsapp`).
  3. «Guardar».
- **El sistema confirma:** el objetivo aparece con su «Tasa de conversión»: de todos los visitantes del periodo,
  qué parte lo cumplió.
- **Quién:** Carolina, Benjamín, Patricia (quien solo puede ver no crea objetivos).
- «Realice un seguimiento de sus objetivos de páginas vistas y eventos.»

## 4.4 Los demás informes

- **Qué es / para qué:** preguntas más finas. Se abren desde el menú del sitio, agrupados en «Tráfico»,
  «Comportamiento» y «Crecimiento».

| Informe | Qué responde | Texto del producto |
|---|---|---|
| «Desglose» | Las cifras cruzadas por dos o más campos (por ejemplo, país y dispositivo) | — |
| «Embudos» | De quienes vieron el producto, cuántos llegaron al carro y cuántos al pago | «Comprender conversión y abandono de usuarios.» |
| «Viajes» | Qué página miran después de cuál | «Comprenda cómo los usuarios navegan por su sitio web.» |
| «Retención» | Cuántos vuelven en los días siguientes | «Medir la frecuencia con la que los usuarios vuelven a tu sitio web.» |
| «UTM» | Visitas por etiqueta de campaña (ver la advertencia de 3.6) | «Realice un seguimiento de sus campañas a través de parámetros UTM.» |
| «Atribución» | A qué origen se le asigna cada objetivo cumplido, por «Primer clic» o «Último clic» | «Vea cómo los usuarios interactúan con su marketing y qué impulsa las conversiones.» |
| «Ganancias» | Montos por periodo, **solo si** el sitio envía el valor de cada compra como evento | «Analice sus ganancias a lo largo del tiempo.» |

- **Quién:** Benjamín arma embudos y objetivos; Carolina y Patricia los leen.
- **Para saber:** «Retención» depende de reconocer al mismo navegador, y ese reconocimiento se renueva cada mes
  (ver «Datos de los visitantes»). No sirve para medir quién vuelve de un mes a otro. «Ganancias» no se conecta
  sola con la tienda en línea: alguien tiene que programar el envío de cada compra.

## 4.5 Crear un enlace de campaña

- **Qué es / para qué:** una dirección corta que lleva a la tienda y cuenta cada vez que alguien la pulsa. Es la
  forma más simple de medir una campaña de Instagram.
- **Pasos:**
  1. Pulsar «Enlaces» en la barra lateral y luego «Añadir enlace».
  2. Escribir «Nombre» (por ejemplo, «Instagram Navidad») y «URL de destino» (la página de la colección).
  3. Opcional: completar la sección «UTM» para que la visita llegue etiquetada, y la vista previa para redes
     sociales **[sin verificar: los textos en español de esas secciones]**.
  4. «Guardar».
- **El sistema confirma:** se genera una dirección corta de la forma `https://<dirección de Métricas>/q/abc123`.
  Su resumen muestra pulsaciones, visitantes, de dónde vinieron y desde qué países.
- **Quién:** Benjamín, Patricia.
- **Si algo falla:** «URL no válida».
- **Para saber:** la dirección corta usa el dominio de Métricas, no el de la tienda. En una biografía de Instagram
  se ve una dirección que la gente no reconoce; hay que evaluarlo. La función existe desde la versión 3.0.

## 4.6 Armar un tablero propio

- **Qué es / para qué:** una pantalla con solo los gráficos que a Carolina le interesan, de uno o varios sitios.
- **Pasos:** pulsar «Tableros» → «Añadir tablero». Dentro, pulsar «Diseño», «Seleccionar sitio web» y luego
  «Seleccionar componente» para ir agregando gráficos. «Guardar».
- **El sistema confirma:** el tablero queda en la lista. Uno recién creado dice «Tu panel está vacío. Haz clic en
  Diseño para añadir tu primer componente.»
- **Quién:** Carolina, Patricia.
- Detalle de los componentes disponibles: **[sin verificar]**.

---

# Parte 5 · Compartir y sacar los datos

## 5.1 Crear un enlace compartido

- **Qué es / para qué:** generar la página de solo lectura de 1.1.
- **Pasos:**
  1. «Sitios web» → «Editar» en la fila del sitio.
  2. En la sección «Compartir URL», pulsar «Añadir».
  3. Elegir qué vistas se muestran. La documentación las lista por grupo: tráfico (resumen, eventos, sesiones,
     tiempo real, comparar, desglose), comportamiento (objetivos, embudos, viajes, retención) y crecimiento (UTM,
     ganancias, atribución).
  4. «Guardar» y copiar la dirección que se genera.
- **El sistema confirma:** «Esta es la URL pública para Cerámica Quillay.» seguido de la dirección.
- **Quién:** Patricia, Benjamín (quien pueda editar el sitio).
- **Recomendaciones:**
  - Compartir **solo el resumen**, salvo que haga falta más. En particular, dejar fuera «Sesiones»: muestra visitas
    una por una.
  - Las cifras de un sitio son privadas hasta que alguien crea un enlace. Un enlace creado es público para quien
    tenga la dirección.
- **Para saber:** en la versión 3.4.0 el archivo de idioma trae además el texto «Habilitar compartir URL», de una
  forma anterior de esta pantalla (un interruptor en vez de una lista). Cuál de las dos se ve está **[sin
  verificar]**.

## 5.2 Quitar un enlace compartido

- **Qué es / para qué:** cerrar la puerta cuando ya no hace falta o si la dirección llegó a quien no debía.
- **Pasos:** «Sitios web» → «Editar» → «Compartir URL» → «Eliminar» en la fila del enlace. Responder «¿Seguro que
  quieres eliminar …?».
- **El sistema confirma:** el enlace desaparece de la lista; quien abra la dirección ve «No encontrado» **[sin
  verificar: el texto exacto que ve]**.
- **Quién:** Patricia, Benjamín.

## 5.3 Exportar las cifras

- **Qué es / para qué:** sacar los datos a planillas, para guardarlos o llevarlos a otro lado.
- **Qué contiene:** según la documentación, un archivo comprimido con una planilla (CSV) por cada tema: **eventos,
  páginas, orígenes, navegadores, sistemas, dispositivos y países**, para el sitio y el periodo que se pidan. Son
  totales, no una lista de visitas una por una. Las columnas de cada planilla están **[sin verificar]**.
- **Pasos:** la documentación describe el botón solo para el servicio propio de Umami (botón de perfil → «Ajustes»
  → sección de datos → exportar, y llega un correo con el archivo). Que ese botón exista en la instalación de
  Hefesto está **[sin verificar]**. Lo confirmado es que la exportación se puede pedir por la vía técnica del
  producto. Por eso, en el diseño de Hefesto, **la pyme la pide a Hefesto** **[según diseño, aún no construido]**.
- **El sistema confirma:** se entrega el archivo comprimido.
- **Quién:** Patricia la pide; Tomás la genera.
- **Mientras tanto:** cualquier tabla del panel se puede copiar a mano, y el enlace compartido sirve para mostrar
  las cifras sin sacarlas.

---

# Parte 6 · El sitio y su código de seguimiento

## 6.1 Agregar un sitio

- **Qué es / para qué:** decirle a Métricas qué sitio se va a medir. Se hace una vez por sitio.
- **Pasos:**
  1. «Sitios web» → «Nuevo sitio web» (arriba a la derecha).
  2. Escribir «Nombre» (cualquiera; lo habitual es el nombre de la tienda) y «Dominio»
     (`ceramicaquillay.ejemplo.cl`, sin `https://`).
  3. «Guardar».
- **El sistema confirma:** «Guardado» y el sitio aparece en la lista.
- **Quién:** Benjamín, Patricia.
- **Si algo falla:** «Dominio inválido» (el texto en inglés aclara: sin `http` ni `https`) · «Obligatorio».
- **Para saber:** el dominio sirve para que las páginas del propio sitio no aparezcan como origen de las visitas.
  Si el sitio debe ser de todo el equipo y no de una persona, crearlo dentro del equipo o traspasarlo (7.4).

## 6.2 Obtener el código de seguimiento

- **Qué es / para qué:** el trozo de código que hace que el sitio avise cada visita.
- **Pasos:** «Sitios web» → «Editar» en la fila del sitio → sección «Código de rastreo» → copiar.
- **El sistema confirma:** el código queda copiado. En la misma pantalla está el «ID del sitio web».
- **Quién:** Benjamín.
- **Para saber:** ese identificador no es una clave secreta: queda a la vista en el código del sitio.
- **Usar la plantilla de Hefesto, no el código a secas.** El kit trae una plantilla con cuatro ajustes agregados:
  solo funciona en los dominios de la pyme, respeta a los navegadores que piden no ser medidos, no registra lo que
  va después del `?` en la dirección y no registra lo que va después del `#`.

## 6.3 Instalar el código en el sitio

- **Pasos:**
  1. Pegar el código **una sola vez** en la cabecera de todas las páginas del sitio (la sección `<head>`).
  2. En una tienda hecha con un armador de sitios, usar el lugar que este ofrece para «código de cabecera».
  3. Publicar.
- **El sistema confirma:** nada en el panel hasta que llegue la primera visita (6.4).
- **Quién:** Benjamín.
- **Cuidados:**
  - Pegarlo dos veces duplica las cifras.
  - Si alguna dirección del sitio lleva datos de personas (un correo, un número de pedido con nombre), avisar a
    Hefesto antes de instalar.
  - Si el sitio ya tiene un aviso de privacidad o un gestor de consentimiento, el código de Métricas debe
    obedecerlo. La plantilla no trae uno. Qué exige la ley en cada caso es una evaluación pendiente.

## 6.4 Comprobar que está contando

- **Pasos:**
  1. Abrir el sitio en otra pestaña y recorrer dos páginas.
  2. En el panel, abrir «Tiempo real» del sitio.
- **El sistema confirma:** aparece la visita propia. Según la documentación, los datos se ven de inmediato.
- **Quién:** Benjamín.
- **Si no aparece nada:** revisar que el navegador no tenga un bloqueador de publicidad activo, que no tenga
  activada la opción de «no rastrear», que el dominio escrito en el código sea exactamente el del sitio (con o sin
  `www` importa) y que la memoria temporal del sitio se haya renovado.

## 6.5 No contar las visitas propias

- **Qué es / para qué:** que las horas que Benjamín y Carolina pasan en su propia tienda no inflen las cifras.
- **Pasos:** el producto lo resuelve navegador por navegador, con una instrucción que se escribe una vez en la
  consola del navegador estando en el sitio (`localStorage.setItem('umami.disabled', 1)`). Es un paso técnico: lo
  hace Benjamín en cada computador y teléfono del equipo.
- **El sistema confirma:** nada; las visitas desde ese navegador dejan de aparecer.
- **Quién:** Benjamín.
- **Para saber:** no hay, en la instalación de Hefesto, un filtro por dirección de red de la oficina (es una
  función del servicio propio de Umami).

## 6.6 Reiniciar las cifras de un sitio

- **Qué es / para qué:** borrar todo lo medido y partir de cero, por ejemplo después de las pruebas.
- **Pasos:** «Sitios web» → «Editar» → «Reiniciar analíticas» → «Reiniciar». Escribir la palabra de confirmación
  que pide la pantalla («Escriba … en el cuadro a continuación para confirmar.»).
- **El sistema confirma:** antes de hacerlo advierte: «Todas las estadísticas de esta página serán eliminadas,
  pero el código de rastreo permanecerá intacto.»
- **Quién:** Patricia, Benjamín.
- **Sin vuelta atrás** desde el panel. El código instalado sigue sirviendo.

## 6.7 Eliminar un sitio

- **Qué es / para qué:** dejar de medir un sitio y borrar todo lo que se guardó de él.
- **Pasos:**
  1. Quitar primero el código de seguimiento del sitio (si no, el sitio sigue intentando avisar visitas que nadie
     recibe).
  2. «Sitios web» → «Editar» → «Eliminar sitio» → «Eliminar».
  3. Escribir la palabra de confirmación.
- **El sistema confirma:** advierte «Toda la información relacionada será eliminada.» y el sitio sale de la lista.
- **Quién:** Patricia, Benjamín. Quien solo puede ver, no.
- **Las copias de respaldo:** el borrado en el panel no alcanza a las copias de respaldo ya hechas; esas se
  eliminan cuando caducan **[según diseño, aún no construido]**.

---

# Parte 7 · Equipos, personas y administración

El producto tiene **dos niveles de permisos**, y conviene entenderlos antes de seguir.

- **La cuenta de cada persona** tiene un rol: «Administrador» (todo, incluida la creación de cuentas), «Usuario»
  (todo menos las cuentas de otros) o «Ver sólo».
- **Dentro de un equipo**, cada persona tiene otro rol: «Admin. del equipo» (todo, incluido eliminar el equipo),
  «Jefe de equipo» (lo mismo, salvo eliminarlo), «Miembro del equipo» (ve y administra sitios, no los ajustes del
  equipo) o «Vista solo del equipo» (solo mira).

**Solo un «Administrador» crea o elimina cuentas.** En el diseño de Hefesto ese rol lo conserva Hefesto, y la pyme
recibe cuentas «Usuario». Consecuencia práctica: Patricia arma el equipo y reparte los roles, pero para que
exista una cuenta nueva, o para eliminar una, tiene que pedírselo a Hefesto.

## 7.1 Crear un equipo

- **Qué es / para qué:** un equipo agrupa personas y sitios, para que las cifras no dependan de la cuenta de una
  sola persona.
- **Pasos:** botón de perfil → «Ajustes» → «Equipos» → «Crear equipo». Escribir el «Nombre del equipo» y
  «Guardar».
- **El sistema confirma:** el equipo aparece en la lista y quien lo creó queda como «Admin. del equipo». Sin
  equipos: «No has creado ningún equipo.»
- **Quién:** Patricia.

## 7.2 Sumar a una persona al equipo

- **Qué es / para qué:** que Carolina y Benjamín vean los sitios del equipo.
- **Pasos:**
  1. La persona ya debe tener cuenta en Métricas (7.5).
  2. Patricia abre «Equipos», elige el equipo y copia el «Código de acceso» del primer panel.
  3. Se lo entrega a la persona por un medio privado.
  4. La persona entra a «Equipos», pulsa «Unirse al equipo», escribe el código y pulsa «Unir».
- **El sistema confirma:** el equipo aparece en la lista de la persona. Entra como miembro; el rol se ajusta
  después (7.3) **[sin verificar: con qué rol entra]**.
- **Quién:** Patricia entrega; cada persona se une.
- **Si algo falla:** «Equipo no encontrado.» (código mal escrito o cambiado) · «Ya eres miembro de este equipo.»
- **Para saber:** el código sirve para cualquiera que tenga cuenta. Después de que alguien se va, pulsar
  «Regenerar» para cambiarlo. Las invitaciones por correo son solo del servicio propio de Umami.
- «Las analíticas de tus sitios web pueden ser vistas por cualquier miembro del equipo.»

## 7.3 Cambiar el rol de alguien o sacarlo del equipo

- **Pasos:** «Equipos» → el equipo → tabla «Miembros». «Editar» para cambiar el «Rol»; «Eliminar» para sacarlo.
  Responder «¿Estás seguro de que desea eliminar …?» (texto tal cual).
- **El sistema confirma:** la tabla se actualiza.
- **Quién:** Patricia («Admin. del equipo»).
- **Importante:** sacar a alguien del equipo **no elimina su cuenta**. Sigue pudiendo entrar a Métricas y ver los
  sitios que haya creado a su nombre. Para cerrar el acceso del todo hay que eliminar la cuenta (7.6).
- Una persona también puede salirse sola: «Abandonar equipo» → «¿Seguro que quieres abandonar …?».

## 7.4 Traspasar un sitio al equipo

- **Qué es / para qué:** que el sitio sea del equipo y no de la cuenta personal de Benjamín. Hacerlo **antes** de
  que alguien deje la pyme.
- **Pasos:** «Sitios web» → «Editar» → «Transferir sitio web» → «Transferir». Elegir el equipo («Seleccione el
  equipo al que transferir este sitio web.») y confirmar.
- **El sistema confirma:** el sitio pasa a «Sitios web del equipo».
- **Quién:** el dueño del sitio, hacia un equipo donde sea «Admin. del equipo» o «Jefe de equipo».
- El camino inverso existe: «¿Transferir este sitio web a su cuenta?».

## 7.5 Crear una cuenta para alguien de la pyme

- **Qué es / para qué:** dar acceso a una persona nueva.
- **Pasos (diseño de Hefesto):** Patricia elige, en el panel de cliente de Hefesto, qué personas de la pyme usan
  Métricas; Hefesto crea la cuenta **[según diseño, aún no construido]**.
- **Pasos (lo que hace quien tiene el rol «Administrador»):** botón de perfil → «Administrador» → «Usuarios» →
  «Crear usuario». Completar «Nombre de usuario», «Contraseña» y «Rol» («Usuario» o «Ver sólo»). «Guardar».
- **El sistema confirma:** «Guardado» y la cuenta aparece en la lista.
- **Quién:** Patricia lo pide; Tomás lo ejecuta.
- **Qué rol pedir:** «Ver sólo» para quien solo mira (Carolina puede partir así). «Usuario» para quien agrega
  sitios, crea objetivos o administra el equipo (Benjamín, Patricia).
- **Punto sin resolver:** la cuenta nace con una contraseña que alguien escribió. Cómo llega esa primera clave a
  la persona sin que Hefesto la conozca está **[según diseño, aún no construido]** (ver 2.1).

## 7.6 Eliminar la cuenta de una persona

- **Qué es / para qué:** cerrar el acceso de alguien que dejó la pyme, o atender a un trabajador que pide que
  borren su cuenta.
- **Pasos:**
  1. Patricia traspasa al equipo los sitios que estén a nombre de esa persona (7.4). **Primero esto.**
  2. Patricia la saca del equipo (7.3) y pulsa «Regenerar» en el código de acceso.
  3. Patricia pide a Hefesto que elimine la cuenta **[según diseño, aún no construido]**.
  4. Tomás: «Administrador» → «Usuarios» → la fila de la persona → «Eliminar usuario» → confirmar.
- **El sistema confirma:** «Usuario eliminado.»
- **Quién:** Patricia lo pide; Tomás lo ejecuta. La pyme no puede hacerlo sola con el rol que recibe.
- **Qué pasa con los sitios a nombre de la persona eliminada:** **[sin verificar]**. Podrían eliminarse junto con
  la cuenta; por eso el paso 1 va primero.
- **Qué se guarda de una cuenta:** el nombre de usuario, la contraseña en forma ilegible y, si lo activó, el
  segundo paso de seguridad. El producto no pide nombre completo ni teléfono. Conviene usar nombres de usuario que
  no sean el RUT ni datos personales.

## 7.7 Activar el servicio

- **Qué es / para qué:** que la pyme tenga su propia instalación de Métricas.
- **Pasos:** en el panel de cliente de Hefesto, abrir el catálogo, leer la ficha de Métricas y pulsar «Activar».
  Requisitos previstos: correo verificado, un plan que lo admita y el contrato de encargo de datos aceptado. Todo
  **[según diseño, aún no construido]**.
- **El sistema confirma:** aviso en el panel de cliente con la dirección de acceso **[según diseño, aún no
  construido]**.
- **Quién:** Patricia.
- **Precio:** **[precio por definir]**.
- **Estado real:** mientras no se decida cómo ingresan las personas a los servicios que no admiten la cuenta
  Hefesto, Métricas se entrega a pedido, con intervención de una persona de Hefesto.

## 7.8 Responder a un visitante que pregunta por sus datos o pide que los borren

- **Qué es / para qué:** atender los derechos de acceso y de borrado de la Ley 19.628 (y de la Ley 21.719, que entra en vigencia el 15 de octubre de 2027) con lo que el producto
  permite de verdad.
- **Lo que el producto permite:**
  - **No hay cómo buscar a una persona.** El panel no tiene nombres, correos ni teléfonos, y no ofrece una búsqueda
    por persona. Cada visita queda bajo un código que el servicio calcula y que la pyme no puede relacionar con
    alguien.
  - **No hay botón para borrar una visita** en las fuentes consultadas. Existe una vía técnica para eliminar una
    sesión y sus datos, que puede usar Hefesto.
- **Pasos para una solicitud de acceso:**
  1. Responderle a la persona con la lista de lo que el servicio registra y lo que no (sección «Datos de los
     visitantes»).
  2. Explicarle que las visitas no quedan asociadas a su identidad y que por eso no es posible separar «las suyas».
  3. Si la persona entrega datos suficientes para acotar (día y hora aproximados, ciudad, tipo de teléfono o
     computador, páginas que visitó), Patricia puede buscar en «Sesiones» las visitas que calcen. Serán
     **probables**, no seguras: decirlo así.
  4. Dejar registro de la solicitud y de la respuesta.
- **Pasos para una solicitud de borrado:**
  1. Si se ubicó una sesión probable, pedir a Hefesto que la elimine **[según diseño, aún no construido]**.
  2. Si no se puede ubicar, explicarlo. Las alternativas que sí existen son drásticas: reiniciar las cifras del
     sitio (6.6) o eliminar el sitio (6.7), que borran las visitas de todos.
  3. Indicarle cómo evitar que se registren sus visitas futuras: activar en su navegador la opción de «no
     rastrear», que la plantilla de Hefesto respeta.
- **El sistema confirma:** nada propio; la constancia la lleva la pyme.
- **Quién:** Patricia responde (la pyme es la responsable de los datos); Tomás asiste.
- **Un caso distinto:** si el sitio de la pyme fue programado para enviar un identificador propio de cada cliente
  (el producto lo llama «ID distinto»), las visitas **sí** quedan asociadas a una persona y se pueden filtrar por
  ese identificador. La recomendación de este manual es no usarlo.
- Este manual no entrega plazos ni asesoría legal: describe lo que el producto permite.

---

# Parte 8 · Lo que el servicio hace solo

- **Cuenta cada página abierta** en cuanto el código está instalado, también en sitios que cambian de página sin
  recargar.
- **Calcula el lugar aproximado** (país, región, ciudad) a partir de la conexión del visitante.
- **Agrupa las visitas** de un mismo navegador sin usar cookies, con un código que se renueva cada mes.
- **Clasifica los orígenes** en canales (directo, buscadores, redes sociales, anuncios, otros sitios).
- **No mide a quien pidió no ser medido** en su navegador, si se usa la plantilla de Hefesto.
- **Bloquea el ingreso** por un rato tras varios intentos fallidos del segundo paso de seguridad.
- **No envía correos.** Ni informes periódicos, ni avisos, ni recuperación de contraseña: esas funciones son del
  servicio propio de Umami o no aparecen en las fuentes consultadas.
- **No borra nada por su cuenta.** Según la documentación, una instalación como la de Hefesto conserva los datos
  indefinidamente mientras nadie los elimine. Un plazo de conservación con borrado automático está **[según
  diseño, aún no construido]**.
- **Respaldo cifrado con prueba de restauración** **[según diseño, aún no construido]**. Con el kit actual, hacer
  un respaldo detiene el servicio unos minutos, y las visitas de ese rato no se registran.

# Qué archivos y páginas genera

| Qué | Quién lo recibe | Qué contiene |
|---|---|---|
| Enlace compartido | Cualquiera que tenga la dirección | Las vistas que la pyme eligió, en solo lectura |
| Enlace de campaña (`…/q/…`) | Quien lo pulsa | Lo lleva a la página de destino; la pulsación queda contada |
| Exportación de un sitio | Quien la pide | Archivo comprimido con planillas de eventos, páginas, orígenes, navegadores, sistemas, dispositivos y países [sin verificar: columnas] |
| Códigos de respaldo del segundo paso | Cada persona, al activarlo | Diez códigos de un solo uso |
| Código de seguimiento | Quien mantiene el sitio | El trozo de código y el identificador del sitio |

El servicio no genera informes en PDF ni envía resúmenes por correo.

# Datos de los visitantes: qué se guarda y qué no

**Lo que se guarda de cada visita:**

- La página visitada (dirección y título) y la hora.
- El sitio desde donde llegó.
- Navegador, sistema, tipo de dispositivo, tamaño de pantalla e idioma.
- País, región y ciudad **aproximados**.
- Los eventos que el sitio marcó (por ejemplo, `pedir_whatsapp`) y los datos adicionales que el sitio envíe con
  ellos.
- Un código de sesión que agrupa las visitas de un mismo navegador.

**Lo que no se guarda:**

- Cookies de seguimiento: el producto no las usa.
- Nombre, correo, teléfono ni RUT, salvo que el sitio de la pyme los envíe por error o a propósito (por eso las
  reglas de 4.1 y la recomendación de no usar el «ID distinto»).
- Lo que va después del `?` y del `#` en la dirección, si se usa la plantilla de Hefesto.
- Grabaciones de pantalla ni mapas de calor: el producto los ofrece, pero en este servicio quedan apagados.

**La dirección de red (IP) del visitante — el punto que hay que explicar bien:**

- El servicio **usa** la dirección de red de cada visitante para dos cosas: calcular el lugar aproximado y
  calcular el código de sesión (junto con el sitio, el navegador y una clave que cambia cada mes).
- Según la documentación oficial, la dirección **no se guarda** en el registro de la visita, pero puede quedar en
  los registros técnicos del servidor.
- La política de datos que acompaña al kit de Hefesto dice, en cambio, que la dirección de red **sí** se guarda.
  Las dos fuentes se contradicen y **no se pudo comprobar** en una instalación. Hasta resolverlo, lo prudente es
  informar que la dirección de red se trata y puede quedar registrada.
- La propia documentación advierte que su código de sesión «no es una garantía de anonimato absoluto». Con el
  recorrido, la ciudad y el equipo, en un sitio con pocas visitas alguien podría reconocer a una persona.

**Qué significa todo esto para el aviso del sitio:** el producto no pone cookies. Eso **no** resuelve por sí solo
si el sitio de la pyme necesita un aviso, una política de privacidad actualizada o un consentimiento. Esa
evaluación legal está pendiente y depende también de lo demás que el sitio use.

**Quién hace qué (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027):**

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.

- **La pyme es la responsable** de los datos de quienes visitan su sitio. **Hefesto es el encargado**: los trata
  solo para operar el servicio.
- **Cuentas del panel:** se crean y se eliminan como indican 7.5 y 7.6.
- **Visitantes:** acceso y borrado, como indica 7.8, con sus límites.
- **Conservación:** hoy no hay un plazo automático; la pyme decide cuánto guarda y pide el borrado.

# Casos «qué pasa si…»

| Qué pasa si… | Respuesta |
|---|---|
| …instalé el código y no aparece nada | Revisar 6.4: bloqueador, opción de «no rastrear», dominio escrito igual (con o sin `www`), memoria temporal del sitio. |
| …las cifras son más bajas que las de otra herramienta | Es esperable: Métricas no cuenta a quien usa bloqueadores ni a quien pidió no ser medido, y cada herramienta cuenta distinto. Comparar tendencias, no números exactos. |
| …las cifras se duplicaron | El código quedó pegado dos veces en el sitio. |
| …el informe «UTM» está vacío | La plantilla de Hefesto no registra lo que va después del `?`. Usar un enlace de campaña (4.5) o pedir a Hefesto que se cambie ese ajuste. |
| …las visitas de Instagram aparecen como «Directo» | Pasa cuando el enlace se abre desde la aplicación. Usar un enlace de campaña. |
| …el mismo cliente aparece como dos visitantes | Entró desde dos equipos o navegadores, o pasó el cambio de mes. El servicio no reconoce personas. |
| …quiero saber quién visitó la tienda | No se puede y no es la finalidad. No hay nombres ni correos. |
| …quiero ver cuánto vendí por la campaña | El panel no lo sabe. Solo si alguien programa que el sitio envíe cada compra como evento (4.4, «Ganancias»). |
| …las visitas de la noche aparecen en otro día | La «Zona horaria» está mal en ese navegador (2.4). |
| …el enlace compartido llegó a quien no debía | Quitarlo (5.2) y crear otro. |
| …Benjamín deja de trabajar con la pyme | Traspasar sus sitios al equipo, sacarlo, cambiar el código de acceso y pedir a Hefesto que elimine su cuenta (7.6). |
| …olvidé mi contraseña | Pedir a quien administra las cuentas una clave nueva; no hay recuperación por correo en las fuentes consultadas (2.1). |
| …perdí el teléfono con el segundo paso | Usar un código de respaldo; si no hay, pedir «Restablecer 2FA» (2.3). |
| …reinicié las cifras por error | No hay vuelta atrás desde el panel. Preguntar a Hefesto si existe un respaldo [según diseño, aún no construido]. |
| …cambio el dominio de mi sitio | Actualizar el «Dominio» del sitio en el panel y la lista de dominios del código instalado; si no, el código deja de contar. |
| …un visitante pide sus datos o que los borren | Ver 7.8. Se responde con lo que el servicio registra; no hay búsqueda por persona. |
| …no encuentro «Administrador» en el menú | Es correcto: ese rol lo conserva Hefesto. El producto responde «No autorizado» o «Prohibido» si se intenta entrar. |
| …alguien de la pyme enciende las grabaciones de sesión | El interruptor existe en la edición del sitio y lo puede mover quien administra el sitio; para que grabe hace falta además instalar un segundo código. En este servicio no se usa. Si ocurre, avisar a Hefesto. |
| …la pyme deja el servicio | Puede pedir la exportación (5.3). La exportación completa y el retiro de la instalación son [según diseño, aún no construido]. Hay que quitar el código del sitio. |

# Matriz de cobertura por rol

| Área | Con el enlace (Javiera) | Mira las cifras (Carolina) | Mantiene el sitio (Benjamín) | Administradora (Patricia) | Operación Hefesto (Tomás) |
|---|---|---|---|---|---|
| Enlace compartido | ve | — | crea y quita | crea y quita | — |
| Resumen, fechas, filtros, comparar | ve lo compartido | ve | ve | ve | — |
| Tiempo real y sesiones | solo si se compartió | ve | ve | ve | — |
| Segmentos, objetivos, embudos | — | ve (crea si su cuenta es «Usuario») | gestiona | gestiona | — |
| Eventos (marcar botones en el sitio) | — | — | gestiona | — | — |
| Enlaces de campaña y tableros | — | ve | gestiona | gestiona | — |
| Sitios (agregar, editar, reiniciar, eliminar) | — | sin acceso (sugerido) | gestiona | gestiona | — |
| Código de seguimiento | — | — | instala | — | entrega la plantilla |
| Equipo (miembros y roles) | — | se une | se une | gestiona | — |
| Cuentas (crear, eliminar, restablecer) | — | — | — | pide | ejecuta |
| Exportación | — | — | — | pide | ejecuta |
| Solicitudes de acceso o borrado | — | deriva | deriva | responde | asiste |
| Instalación, actualizaciones, respaldos | — | — | — | — | gestiona |

La columna de Carolina supone una cuenta «Ver sólo»; el reparto lo define la pyme.

---

# Manuales por rol

## Manual de Carolina (la dueña, que mira las cifras)

**Quién eres y qué vas a lograr:** quieres saber si lo que haces para atraer gente a tu tienda funciona, en cinco
minutos y sin aprender una herramienta técnica.

*Tu rutina de los lunes:*
1. **Entras** al panel (2.1).
2. **Abres tu sitio** y miras el resumen (3.1, 1.2).
3. **Eliges «Últimos 7 días»** (3.2) y **comparas** con la semana anterior (3.4).
4. **Miras de dónde llegó la gente** (3.6) y, si hay campaña, cuántas veces se pulsó el enlace de campaña (4.5).
5. **Miras los eventos**: cuántas veces se pulsó «Pedir por WhatsApp» (4.2).
6. **Filtras** cuando tengas una duda concreta (3.3) y guardas el filtro si lo vas a repetir (3.8).

*El día que publicas algo:* abres «Tiempo real» y ves llegar las visitas (3.5).

*Lo que conviene recordar:* son cifras aproximadas y sirven para comparar; una visita no es una venta; no vas a
ver quién es cada visitante. Si te piden mostrar las cifras a alguien de fuera, pídele a Patricia un enlace
compartido en vez de prestar tu clave.

*Si no tienes cuenta (como Javiera):* tu manual es la Parte 1.

## Manual de Benjamín (quien mantiene el sitio web)

**Quién eres y qué vas a lograr:** dejas el sitio midiendo bien desde el primer día, sin duplicar cifras y sin
mandar datos de personas.

*Al comenzar (una vez):*
1. **Entras** y cambias tu contraseña (2.1, 2.2). Activas el segundo paso (2.3).
2. **Agregas el sitio** (6.1), de preferencia dentro del equipo de la pyme.
3. **Copias el código** y lo adaptas con la plantilla de Hefesto (6.2).
4. **Lo instalas** una sola vez en la cabecera (6.3) y **compruebas** que cuenta (6.4).
5. **Excluyes** los navegadores del equipo (6.5).
6. **Reinicias las cifras** para borrar las pruebas (6.6).

*Cuando la pyme quiere medir algo nuevo:*
7. **Marcas el botón** como evento (4.1) y revisas que aparezca (4.2).
8. **Creas el objetivo** o el embudo que corresponda (4.3, 4.4).
9. **Creas el enlace de campaña** antes de cada campaña (4.5).

*Lo que conviene recordar:* nada de datos de personas en eventos ni en direcciones; un solo código por página; si
vas a dejar de trabajar con la pyme, traspasa tus sitios al equipo (7.4).

## Manual de Patricia (administradora de la pyme)

**Quién eres y qué vas a lograr:** respondes por el servicio: quién entra, qué se comparte hacia afuera y qué se
le contesta a quien pregunta por sus datos.

*Al comenzar (una vez):*
1. **Activas Métricas** (7.7) **[según diseño, aún no construido]**. Precio: **[precio por definir]**.
2. **Pides las cuentas** de tu gente, con el rol justo para cada una (7.5).
3. **Creas el equipo** (7.1) y **sumas a las personas** (7.2).
4. **Revisas con Benjamín** que los sitios queden a nombre del equipo (7.4).
5. **Revisas el aviso de privacidad** del sitio con quien te asesore: Métricas registra lo que dice la sección
   «Datos de los visitantes».

*Cuando haga falta:*
6. **Compartes** las cifras con alguien de fuera (5.1) y **quitas** el enlace al terminar (5.2).
7. **Pides una exportación** (5.3).
8. **Cambias roles** o sacas a alguien del equipo (7.3) y **pides eliminar su cuenta** (7.6).
9. **Respondes** a un visitante que pregunta por sus datos (7.8).
10. **Decides** si se reinician las cifras o se elimina un sitio (6.6, 6.7).

*Lo que conviene recordar:* sacar a alguien del equipo no cierra su cuenta; el enlace compartido no tiene clave;
el servicio no borra nada por su cuenta.

---

# Cómo usar esto

## Para los manuales

- Uno por persona, ordenado como su día real (los tres de arriba). Cada uno abre con «quién eres y qué vas a
  lograr».
- La Parte 1 es además la guía para quien recibe un enlace compartido.
- La sección «Datos de los visitantes» es la base para el texto de privacidad que la pyme revise con su asesor.
- Antes de publicar cualquier manual: instalar el servicio de prueba, recorrer cada tarea y reemplazar las marcas
  [sin verificar] por el texto real de la pantalla. En especial, resolver la contradicción sobre la dirección de
  red.

## Para los guiones

- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol y solo con datos ficticios: un sitio de
  demostración con visitas generadas para la grabación, nunca las de un sitio real.
