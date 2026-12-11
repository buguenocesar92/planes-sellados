# Métricas — Guion de video (explainer)

> **Notas de producción, antes de grabar**
> - **Nada se probó en vivo.** Los textos de pantalla salen del archivo de idioma español de Umami 3.4.0 y de su
>   documentación oficial (en inglés, de la versión más reciente). Antes de grabar hay que recorrer cada escena en
>   una instalación de prueba y corregir lo marcado **[sin verificar]**.
> - El servicio aún no está disponible. Las escenas que muestran el alta en un clic, la entrega de cuentas, la
>   exportación o los respaldos están marcadas **[según diseño, aún no construido]** y no se pueden grabar todavía.
> - No habrá escena de «Entrar con Hefesto»: el software no admite el ingreso con una cuenta externa. Se entra con
>   usuario y contraseña de Métricas.
> - Solo datos ficticios: pyme «Cerámica Quillay», sitio `ceramicaquillay.ejemplo.cl`, visitas generadas para la
>   grabación. Nunca las cifras de un sitio real.
> - Marca en pantalla: Hefesto y el nombre «Métricas». El software se menciona solo en texto, sin logo: «Funciona
>   con Umami, software libre bajo licencia MIT · Hefesto no está afiliado a Umami».
> - El panel y la página compartida muestran el nombre y el aspecto del software original; no se retocan ni se
>   tapan en edición.
> - Sin precios en el video. Si hace falta una carta de precio: «[precio por definir]».
> - El guion no dice que el servicio exima de avisos o consentimientos. Dice qué hace el producto.
> - Subtítulos siempre. Cada personaje aparece con rótulo de foto, nombre y rol en texto.

## Elenco

| Personaje | Rol | Retrato |
|---|---|---|
| **Carolina Araya** | Dueña de la tienda; mira las cifras | `demo/assets/carolina.png` |
| **Javiera Muñoz** | Lleva el Instagram; recibe el enlace compartido | `demo/assets/javiera.png` |
| **Benjamín Soto** | Mantiene el sitio web | `demo/assets/benjamin.png` |
| **Patricia Lagos** | Administradora de la pyme | `demo/assets/patricia.png` |
| **Tomás Rivas** | Operación de Hefesto | `demo/assets/tomas.png` |

Retratos generados una sola vez, ficticios, fondo neutro, tipo carnet. Se reutilizan en todos los capítulos.

---

# Video introductorio (duración estimada: 5 min 30 s)

## Escena 1 · Apertura (0:00–0:15)

- **Narración:** «Te damos la bienvenida a Métricas, el servicio de Hefesto para saber qué pasa en tu sitio web.»
- **Se ve:** carta de apertura con la marca Hefesto y el nombre del servicio.
- **Texto en pantalla:** «Métricas · un servicio de Hefesto».

## Escena 2 · Agenda (0:15–0:30)

- **Narración:** «En cinco minutos vas a ver cómo se leen las cifras, cómo se mide una campaña, cómo se comparten
  los resultados y qué datos de tus visitantes se guardan.»
- **Se ve:** cuatro tarjetas que aparecen una a una.
- **Texto en pantalla:** «1 · Leer las cifras · 2 · Medir una campaña · 3 · Compartir · 4 · Los datos de tus
  visitantes».

## Escena 3 · El elenco (0:30–0:55)

- **Narración:** «Te vas a cruzar con cinco personas. Carolina, dueña de Cerámica Quillay. Javiera, que lleva el
  Instagram de la tienda. Benjamín, que mantiene el sitio web. Patricia, socia y administradora. Y Tomás, de
  Hefesto, que mantiene el servicio funcionando.»
- **Se ve:** los cinco retratos, uno por vez, con nombre y rol.
- **Texto en pantalla:** «Carolina · mira las cifras» · «Javiera · redes sociales» · «Benjamín · sitio web» ·
  «Patricia · administradora» · «Tomás · operación de Hefesto».

## Escena 4 · La pregunta (0:55–1:15)

- **Narración:** «Carolina va a pagar publicidad en Instagram para su colección de Navidad. Los "me gusta" los ve
  en la red. Lo que no sabe es cuánta de esa gente llega de verdad a su tienda.»
- **Se ve:** carta ilustrada: un teléfono con una publicación y una flecha con signo de interrogación hacia una
  tienda en línea. Sin capturas de pantalla.
- **Texto en pantalla:** «¿La campaña trae visitas?».
- **Rótulo:** Carolina Araya · dueña.

## Escena 5 · Benjamín deja el sitio midiendo (1:15–1:55)

- **Narración:** «Primero hay que conectar el sitio. Benjamín agrega la tienda en el panel, copia un pequeño
  código y lo pega una sola vez en el sitio. Desde ese momento, cada página que alguien abre queda contada.»
- **Se ve:** «Sitios web» → «Nuevo sitio web». Campos «Nombre» y «Dominio». «Guardar». Luego «Editar» y la sección
  «Código de rastreo». Corte al editor del sitio con el código pegado en la cabecera.
- **Texto en pantalla:** «Nombre: Cerámica Quillay» · «Dominio: ceramicaquillay.ejemplo.cl» · «Código de rastreo».
- **Anotación:** «Un solo código por página. Pegado dos veces, duplica las cifras».
- **Rótulo:** Benjamín Soto · sitio web.

## Escena 6 · El botón que importa (1:55–2:25)

- **Narración:** «A Carolina le interesa un botón en particular: Pedir por WhatsApp. Benjamín lo marca, y cada
  pulsación pasa a contarse como un evento. Mide interés; no dice si hubo venta.»
- **Se ve:** el botón en la tienda; acercamiento al atributo agregado en el código; corte a «Tiempo real», donde
  aparece la pulsación de prueba.
- **Texto en pantalla:** `data-umami-event="pedir_whatsapp"` · «**pedir_whatsapp** en /coleccion-navidad».
- **Anotación:** «Nunca enviar nombres, correos ni RUT como parte de un evento».

## Escena 7 · El enlace de la campaña (2:25–2:55)

- **Narración:** «Para distinguir la campaña del resto de las visitas, Benjamín crea un enlace de campaña. Javiera
  lo pone en la biografía y en los anuncios. Cada vez que alguien lo pulsa, queda anotado.»
- **Se ve:** «Enlaces» → «Añadir enlace». Campos «Nombre» y «URL de destino». «Guardar». La dirección corta
  generada. Corte a una biografía de Instagram ficticia con esa dirección.
- **Texto en pantalla:** «Nombre: Instagram Navidad» · dirección corta de ejemplo `…/q/abc123`.
- **Rótulo:** Javiera Muñoz · redes sociales.

## Escena 8 · Carolina lee las cifras (2:55–3:45)

- **Narración:** «Una semana después, Carolina abre el panel. Arriba, cinco cifras: visitantes, visitas, vistas,
  porcentaje de rebote y tiempo promedio de visita. Más abajo, las páginas más vistas y de dónde llegó la gente.
  Pulsa la fila de Instagram, y todo se recalcula solo para ese origen.»
- **Se ve:** «Sitios web» → «Visualizar». El «Resumen» con «Últimos 7 días». Acercamiento a cada cifra. La tarjeta
  «Referido desde»; clic en la fila de Instagram; el filtro activo arriba.
- **Texto en pantalla:** «Visitantes · Visitas · Vistas · Porcentaje de rebote · Tiempo promedio de visita» ·
  «Referido desde» · «Filtros».
- **Anotación:** «Son cantidades, no personas con nombre».
- **Rótulo:** Carolina Araya · mira las cifras.

## Escena 9 · ¿Mejor o peor que antes? (3:45–4:10)

- **Narración:** «¿Y eso es mucho o poco? Carolina compara con la semana anterior. Las visitas subieron, y el
  botón de WhatsApp se pulsó más veces. Son cifras aproximadas: sirven para ver hacia dónde va la cosa, no para
  cuadrar con las ventas.»
- **Se ve:** «Comparar» → «Periodo anterior»; las variaciones en porcentaje. Corte a «Eventos» con `pedir_whatsapp`.
- **Texto en pantalla:** «Comparar» · «Periodo anterior» · «Eventos».
- **Anotación:** «Aproximadas: no cuenta a quien usa bloqueadores ni a quien pidió no ser medido».

## Escena 10 · Compartir sin prestar la clave (4:10–4:35)

- **Narración:** «Javiera también quiere ver cómo le fue. Patricia no le presta su clave: crea un enlace
  compartido, de solo lectura, con el resumen y nada más. Cuando la campaña termina, lo quita.»
- **Se ve:** «Sitios web» → «Editar» → «Compartir URL» → «Añadir»; selección de vistas; «Guardar». La página
  compartida abierta en otra ventana, sin sesión.
- **Texto en pantalla:** «Compartir URL» · «Esta es la URL pública para Cerámica Quillay.»
- **Anotación:** «Sin contraseña: quien tenga la dirección, entra».
- **Rótulo:** Patricia Lagos · administradora.

## Escena 11 · Qué se guarda de tus visitantes (4:35–5:05)

- **Narración:** «¿Y qué se guarda de cada visita? La página que se abrió, la hora, desde dónde llegó, el tipo de
  equipo y el lugar aproximado. No se guardan nombres ni correos, y el servicio no usa cookies de seguimiento. Para
  calcular el lugar, sí utiliza la dirección de red de cada visitante. Qué debe informar tu sitio a quienes lo
  visitan es algo que tienes que revisar con tu asesor.»
- **Se ve:** carta ilustrada con dos columnas, sin capturas de pantalla.
- **Texto en pantalla:** columna «Se guarda»: «Página y hora · Origen · Navegador y equipo · Lugar aproximado ·
  Botones marcados». Columna «No se guarda»: «Nombre · Correo · Teléfono · Cookies de seguimiento». Al pie: «La
  dirección de red se utiliza para calcular el lugar aproximado [sin verificar: si además queda guardada]».

## Escena 12 · Lo que hace Hefesto (5:05–5:20)

- **Narración:** «Mientras tanto, Tomás y el equipo de Hefesto se ocupan de lo que no se ve: la instalación, las
  cuentas de tu equipo y las actualizaciones.»
- **Se ve:** carta ilustrada, sin capturas de pantalla.
- **Texto en pantalla:** «Instalación · Cuentas · Actualizaciones · Respaldos [según diseño, aún no construido]».
- **Rótulo:** Tomás Rivas · operación de Hefesto.

## Escena 13 · Cierre (5:20–5:30)

- **Narración:** «Eso es Métricas: pocas cifras, claras, para decidir mejor. En los capítulos siguientes vemos cada
  parte con calma.»
- **Se ve:** carta de cierre con los cuatro puntos de la agenda marcados.
- **Texto en pantalla:** «Tendencias, no personas · Una visita no es una venta» y, en letra menor: «Funciona con
  Umami, software libre bajo licencia MIT · Hefesto no está afiliado a Umami».

---

# Capítulos por rol

Cada capítulo abre con su carta de título, presenta al personaje con rótulo y cierra con un resumen de una línea.
La referencia entre paréntesis es la tarea del catálogo en `manual-usuario.md`.

## Para quien mira las cifras (Carolina y Javiera)

| Capítulo | Carta de título | Escenas | Cierre en pantalla |
|---|---|---|---|
| 1 | «Capítulo 1 · El enlace compartido» | Abrir el enlace (1.1), leer las cinco cifras (1.2) | «Visitantes · Visitas · Vistas» |
| 2 | «Capítulo 2 · Entrar y dejar el panel a tu gusto» | Ingresar (2.1), cambiar contraseña (2.2), segundo paso (2.3), idioma y zona horaria (2.4) | «Autenticación de dos factores habilitada» |
| 3 | «Capítulo 3 · El resumen, las fechas y los filtros» | Resumen (3.1), fechas (3.2), filtrar (3.3), guardar segmento (3.8) | «Filtros» activos en pantalla |
| 4 | «Capítulo 4 · ¿Mejor o peor que antes?» | Comparar (3.4), tiempo real (3.5) | «Periodo anterior» |
| 5 | «Capítulo 5 · De dónde llega la gente» | Orígenes y canales (3.6), enlace de campaña (4.5), por qué «UTM» puede salir vacío | «Una visita no es una venta» |
| 6 | «Capítulo 6 · Botones y objetivos» | Ver eventos (4.2), crear un objetivo (4.3), los demás informes (4.4), tablero propio (4.6) | «Tasa de conversión» |

## Para quien mantiene el sitio (Benjamín)

| Capítulo | Carta de título | Escenas | Cierre en pantalla |
|---|---|---|---|
| 7 | «Capítulo 7 · Conectar el sitio» | Agregar sitio (6.1), copiar el código y la plantilla de Hefesto (6.2), instalarlo (6.3) | «Código de rastreo» |
| 8 | «Capítulo 8 · Comprobar y limpiar» | Comprobar que cuenta (6.4), excluir visitas propias (6.5), reiniciar las cifras de prueba (6.6) | «Todas las estadísticas de esta página serán eliminadas, pero el código de rastreo permanecerá intacto.» |
| 9 | «Capítulo 9 · Marcar un botón» | Evento con atributo (4.1), reglas de datos, verlo en «Eventos» (4.2) | «Nada de datos de personas en los eventos» |
| 10 | «Capítulo 10 · Preparar una campaña» | Enlace de campaña (4.5), sesiones (3.7), embudo (4.4) | Dirección corta `…/q/…` |

## Para la administradora de la pyme (Patricia)

| Capítulo | Carta de título | Escenas | Cierre en pantalla |
|---|---|---|---|
| 11 | «Capítulo 11 · Activar Métricas y pedir las cuentas» | Alta (7.7) y cuentas (7.5) [según diseño, aún no construido] | «[según diseño, aún no construido]» |
| 12 | «Capítulo 12 · El equipo» | Crear equipo (7.1), código de acceso y unirse (7.2), roles (7.3), traspasar un sitio (7.4) | «Las analíticas de tus sitios web pueden ser vistas por cualquier miembro del equipo.» |
| 13 | «Capítulo 13 · Compartir y exportar» | Crear enlace compartido solo con el resumen (5.1), quitarlo (5.2), pedir exportación (5.3) [según diseño, aún no construido] | «Esta es la URL pública para Cerámica Quillay.» |
| 14 | «Capítulo 14 · Cuando alguien se va» | Traspasar sitios, sacar del equipo, «Regenerar» el código, pedir eliminar la cuenta (7.6) | «Usuario eliminado.» |
| 15 | «Capítulo 15 · Cuando un visitante pregunta por sus datos» | Qué se guarda y qué no, responder acceso y borrado con sus límites (7.8), eliminar un sitio (6.7) | «No hay búsqueda por persona» |

## Capítulo transversal

| Capítulo | Carta de título | Escenas |
|---|---|---|
| 16 | «Capítulo 16 · Qué pasa si…» | Seis casos del manual: no aparece nada, cifras duplicadas, «UTM» vacío, Instagram como «Directo», olvidé la contraseña, el enlace compartido llegó a quien no debía |

---

# Pendientes para poder grabar

1. Instalación de prueba con un sitio de demostración y visitas generadas para la grabación.
2. Confirmar en pantalla los textos marcados [sin verificar] en el manual: tarjetas del resumen, opciones de
   fechas, botón para agregar un objetivo y un segmento, forma de la pantalla «Compartir URL» en la versión 3.4.0,
   qué controles tiene quien mira un enlace compartido, con qué rol entra quien se une a un equipo, qué pasa con
   los sitios de una cuenta eliminada, si existe el botón de exportación.
3. Resolver antes de grabar la escena 11: comprobar si la dirección de red del visitante queda guardada. La
   documentación oficial y la política de datos del kit dicen cosas distintas.
4. Generar los cinco retratos y guardarlos en `demo/assets/`.
5. Los capítulos 11, 13 (exportación) y 14 (eliminar la cuenta) esperan a que exista el circuito de pedidos a
   Hefesto y a que se decida cómo ingresan las personas.
