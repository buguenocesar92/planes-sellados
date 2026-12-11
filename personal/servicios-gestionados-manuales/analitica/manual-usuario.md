# Analítica — Catálogo funcional y manual de usuario

> **Analítica** es el servicio de Hefesto para que una pyme mire los datos de su propio negocio en tableros y les
> haga preguntas sin escribir código: ventas por semana, por vendedor, por producto.
> Tiene una sola cara: el **panel**, al que se entra con usuario y contraseña. Lo único público es lo que la pyme
> decida publicar con un enlace.
> Analítica no guarda los datos del negocio: **se conecta a una base de datos que la pyme ya tiene** y la lee.
> Funciona con Metabase (edición de código abierto), software libre bajo AGPL-3.0. Código fuente:
> <https://github.com/metabase/metabase>. Hefesto no está afiliado a Metabase.

## Nota inicial: cómo leer este documento

- **Nada de esto se probó en vivo.** El servicio aún no está disponible y no había una instalación donde entrar.
  Los textos de pantalla salen del archivo oficial de traducción al español de Metabase 0.65.7 (`locales/es.po`) y
  de la documentación oficial de esa misma versión (metabase.com/docs). Se citan tal cual, con su mezcla de
  español e inglés (el producto dice «Dashboard», «Admin», «Host»).
- El archivo de traducción confirma que un texto **existe** en el producto, no en qué pantalla aparece. La
  ubicación de cada botón sale de la documentación, que está en inglés. Donde no se pudo unir las dos cosas con
  seguridad, el texto lleva la marca **[sin verificar]**.
- En este manual se dice «tablero»; en la pantalla el producto dice «Dashboard».
- Lo que depende de Hefesto y todavía no existe lleva la marca **[según diseño, aún no construido]**: alta en un
  clic, respaldos, correo de salida, quién recibe el rol de administrador y cómo se validan las conexiones.
- **Solo se documenta la edición libre.** Lo que el producto reserva a sus planes de pago está listado en la
  sección «Edición libre y funciones de pago» y **no está disponible** en Analítica.
- El kit local de Hefesto fija la versión 0.64.1; la especificación del servicio apunta a 0.65.x. Los textos son
  de 0.65.7 y pueden diferir de lo que finalmente se instale.
- Los datos de ejemplo son ficticios (correos `@ejemplo.cl`).
- Precio del servicio: **[precio por definir]**. Analítica se ofrece solo en el plan más alto de Hefesto, porque
  necesita más memoria que los demás servicios.
- Convención de cada tarea: **Qué es / Pasos / El sistema confirma / Quién**.

---

# El elenco (quiénes lo usan)

La pyme del ejemplo es la **Distribuidora El Maitén**, una distribuidora ficticia de abarrotes con cinco
vendedores en ruta. Sus ventas quedan registradas en el sistema de ventas que ya usa, que tiene su propia base de
datos.

- **Camila Rojas** — consulta · foto: `demo/assets/camila.png` · jefa de ventas; quiere abrir el tablero el lunes
  y saber cómo le fue a cada vendedor, sin pedirle una planilla a nadie. Correo: `camila.rojas@ejemplo.cl`.
- **Felipe Araya** — arma preguntas y tableros · foto: `demo/assets/felipe.png` · encargado de administración;
  conoce los datos de la distribuidora y quiere dejar de armar el mismo informe a mano cada semana.
- **Verónica Soto** — administradora de la pyme · foto: `demo/assets/veronica.png` · dueña; decide quién entra, qué
  ve cada uno y qué base se conecta, y responde cuando alguien pregunta por sus datos.
- **Tomás Rivas** — operación de Hefesto · foto: `demo/assets/tomas.png` · mantiene el servicio funcionando:
  instalación, actualizaciones, respaldos, correo de salida. No arma tableros ni mira los datos de la pyme.

> Prompt de cada retrato (se generan aparte, una sola vez por personaje): rostro ficticio, expresión amable, fondo
> neutro, foto tipo carnet. Camila: mujer de unos 35 años. Felipe: hombre de unos 30. Verónica: mujer de unos 50.
> Tomás: hombre de unos 35 (el mismo retrato que en los demás servicios). Nunca una persona real.

# El recorrido de un caso (de punta a punta)

**Verónica** quiere ver las ventas de la distribuidora por semana y por vendedor. Hoy esa información existe, pero
está encerrada en el sistema de ventas. Pide que Analítica se conecte a la base de datos de ese sistema, con un
usuario que solo puede leer y solo las tablas de ventas. Después invita a Felipe y a Camila, y arma dos grupos:
«Analistas» y «Ventas».

**Felipe** entra, pulsa «Nuevo» → «Pregunta», elige la tabla de ventas, pide la suma del monto, agrupa por semana y
por vendedor, y pulsa «Visualizar». Guarda la pregunta en la colección «Ventas». Hace dos más (ventas por producto
y cantidad de pedidos) y las junta en un tablero, «Ventas semanales», al que le agrega un filtro de fecha y otro de
vendedor.

El lunes **Camila** abre el tablero, elige «30 días anteriores» en el filtro de fecha y mira a un vendedor por vez.
Descarga la tabla de un gráfico para llevarla a la reunión. Como no quiere acordarse de entrar, se suscribe: cada
lunes en la mañana el tablero le llega por correo.

Felipe crea además una alerta: si un día no se registra ninguna venta, le llega un correo.

Meses después un vendedor deja la empresa y pide que borren su cuenta. **Verónica** descubre que el producto no
borra cuentas: la desactiva, y sigue el procedimiento de este manual para responderle con la verdad. **Tomás**, de
Hefesto, no vio ningún dato de ventas en todo esto: su trabajo fue que el servicio estuviera arriba y respaldado.

**Traspasos:** lo que Verónica conecta y permite es lo único que Felipe puede consultar. Lo que Felipe guarda en
una colección es lo único que Camila puede abrir. Lo que Camila recibe por correo sale con los permisos de quien
creó la suscripción, no con los de ella.

---

# Parte 1 · Entrar

## 1.1 Ingresar

- **Qué es / para qué:** la entrada de todas las personas de la pyme. Analítica tiene cuenta propia: **no se entra
  con la cuenta Hefesto**, porque el ingreso único es una función de pago del producto.
- **Pasos:**
  1. Abrir Analítica desde el panel de cliente de Hefesto **[según diseño, aún no construido]** o con la
     dirección que llegó en la invitación.
  2. Escribir «Dirección de correo electrónico» y «Contraseña».
  3. Opcional: dejar marcada «Recuérdame».
  4. Pulsar «Iniciar sesión».
- **El sistema confirma:** se abre la página de «Inicio».
- **Quién:** Camila, Felipe, Verónica.
- **Si algo falla:** «no coincidió con la contraseña almacenada» **[sin verificar: el texto existe; no se confirmó
  que sea el que muestra la pantalla de ingreso]** · «Tu cuenta está deshabilitada. Ponte en contacto con tu
  administrador.» (la cuenta fue desactivada, ver 9.8).
- **Para saber:** la edición libre no ofrece segundo paso de seguridad (código del teléfono). La cuenta queda
  protegida solo por la contraseña: conviene que sea larga y que no se use en otro sitio.

## 1.2 Recuperar la contraseña

- **Qué es / para qué:** volver a entrar si se olvidó la clave.
- **Pasos:** en la pantalla de ingreso, pulsar «Parece que olvidé mi contraseña», escribir el correo y pulsar
  «Enviar email de restablecimiento de contraseña». Seguir el enlace que llega.
- **El sistema confirma:** «Si el email existe, enviaremos instrucciones sobre cómo restablecer tu contraseña.» y,
  al terminar, «Has actualizado tu contraseña.»
- **Quién:** todos.
- **Si algo falla:** si el servicio no tiene correo de salida configurado, la pantalla dice «Ponte en contacto con
  un administrador para que restablezca tu contraseña.» (ver 9.7). El correo de salida de Analítica es **[según
  diseño, aún no construido]**. Los enlaces de recuperación vencen pasado un rato; se pide otro.

## 1.3 Revisar el perfil, el idioma y la contraseña

- **Qué es / para qué:** corregir el nombre, cambiar el correo, elegir el idioma o cambiar la clave.
- **Pasos:** pulsar el ícono de arriba a la derecha y luego el propio nombre y correo. En «Perfil»: «Nombre»,
  «Apellido», correo e «Idioma». En la pestaña de contraseña: «Contraseña actual» y la nueva.
- **El sistema confirma:** los datos quedan guardados **[sin verificar: el texto del aviso]**.
- **Quién:** todos.
- **Cuidado:** cambiar el correo cambia la dirección con la que se ingresa.

## 1.4 Revisar el historial de ingresos

- **Qué es / para qué:** ver desde dónde se entró con la cuenta propia y detectar un ingreso ajeno.
- **Pasos:** en la cuenta propia, abrir «Historial de inicio de sesión».
- **El sistema confirma:** una lista con cada ingreso, una ubicación aproximada cuando está disponible y el
  navegador usado.
- **Quién:** todos.
- **Lo que pasa solo:** cuando se ingresa desde un equipo que el sistema no reconoce, llega un correo de aviso (si
  hay correo de salida). Si no fue la persona: cambiar la contraseña y avisar a Verónica.

---

# Parte 2 · Consultar: abrir un tablero y filtrarlo

## 2.1 Encontrar un tablero

- **Qué es / para qué:** llegar a lo que otra persona ya preparó.
- **Pasos:**
  1. En la barra de la izquierda, abrir «Colecciones» → «Nuestros análisis» y entrar a la colección del área
     («Ventas»).
  2. O escribir en «Buscar…» el nombre del tablero.
  3. Para tenerlo a mano, abrirlo y marcarlo: queda en «Marcadores».
- **El sistema confirma:** se abre el tablero. Los abiertos hace poco aparecen también en «Recientes».
- **Quién:** Camila (y todos).
- **Si algo falla:** si una colección no aparece, es que el grupo de la persona no tiene permiso para verla. Al
  abrir un enlace sin permiso: «Lo sentimos, no tienes permiso para ver eso.» Si la dirección está mal: «No se
  pudo encontrar la página que solicitaste.»

## 2.2 Leer un tablero

- **Qué es / para qué:** un tablero es una página con varios gráficos y tablas sobre un mismo tema. Cada gráfico
  sale de una «pregunta» guardada.
- **Pasos:** abrir el tablero y esperar a que carguen los gráficos. Pasar el cursor sobre un punto o una barra para
  ver el valor exacto. Si el tablero tiene pestañas, cambiar de pestaña arriba.
- **El sistema confirma:** cada gráfico muestra sus datos. Si una consulta no devuelve nada: «Sin resultados».
- **Quién:** Camila.
- **Si algo falla:** «Lo siento, no tienes permiso para ver esta tarjeta.» en un gráfico significa que ese gráfico
  está guardado en otra colección a la que la persona no entra; el resto del tablero se ve igual. «Hubo un
  problema con tu pregunta» significa que la consulta falló (por ejemplo, la base de la pyme no respondió): avisar
  a quien armó el tablero.
- **Para saber:** los datos se leen de la base de la pyme en el momento de abrir. No es una copia: si la base está
  lenta o apagada, el tablero también.

## 2.3 Filtrar un tablero

- **Qué es / para qué:** ver solo un período, un vendedor o una categoría, sin cambiar el tablero para los demás.
- **Pasos:**
  1. Pulsar el filtro arriba del tablero (por ejemplo «Fecha»).
  2. Elegir un valor: un período como «30 días anteriores», o uno o más vendedores de la lista.
  3. Si el tablero no aplica los filtros solo, pulsar «Aplicar».
  4. Para volver atrás: «Restablecer el filtro al estado predeterminado» en ese filtro, o el menú «…» →
     «Restablecer todos los filtros».
- **El sistema confirma:** los gráficos conectados a ese filtro se vuelven a calcular.
- **Quién:** Camila.
- **Para saber:**
  - El filtro vale solo para quien lo puso. Otra persona que mira el mismo tablero no lo ve.
  - El sistema recuerda los últimos valores usados: la próxima vez el tablero abre con ellos y no con los
    predeterminados.
  - Hay filtros que cambian **cómo** se muestra, no **qué**: «Agrupación de tiempo» pasa un gráfico de días a
    semanas o meses.
  - Un filtro obligatorio no se puede dejar vacío.

## 2.4 Mirar el detalle detrás de un gráfico

- **Qué es / para qué:** pulsar una barra o un punto para ver qué hay debajo.
- **Pasos:** pulsar el elemento del gráfico y elegir una opción del menú que aparece, como «Desglosar por…» o
  «Acercar».
- **El sistema confirma:** se abre una vista nueva con ese detalle, sin modificar el tablero.
- **Quién:** quien tenga permiso para crear consultas sobre esos datos (Felipe). **Camila, que solo consulta, no
  ve ese menú:** es una consecuencia de sus permisos, no una falla.

## 2.5 Dejar el tablero en una pantalla

- **Qué es / para qué:** mostrar el tablero en un televisor de la oficina y que se actualice solo.
- **Pasos:** pulsar «Entrar en pantalla completa» y, en el ícono del reloj, elegir cada cuánto se actualiza
  («Actualización automática»: 1, 5, 10, 15, 30 o 60 minutos).
- **El sistema confirma:** el tablero ocupa la pantalla y se recarga en el intervalo elegido.
- **Quién:** Camila, Felipe.
- **Cuidado:** cada actualización vuelve a consultar la base de la pyme. Un intervalo corto en un tablero grande
  la carga.

## 2.6 Abrir una pregunta suelta

- **Qué es / para qué:** ver un solo gráfico o tabla que no está en ningún tablero.
- **Pasos:** abrirla desde su colección o desde «Buscar…».
- **El sistema confirma:** se muestra el resultado. Las tablas largas avisan «Mostrando las primeras {n} filas».
- **Quién:** Camila (y todos).

---

# Parte 3 · Descargar

## 3.1 Descargar los resultados de un gráfico o una tabla

- **Qué es / para qué:** llevarse los datos a una planilla.
- **Pasos (desde un tablero):** pasar el cursor sobre el gráfico, abrir el menú «…», elegir «Descargar resultados»
  y luego el formato: `.csv`, `.xlsx`, `.json` o `.png` (solo si es un gráfico).
- **Pasos (desde una pregunta):** pulsar el botón de descarga abajo a la derecha y elegir formato.
- **El sistema confirma:** «Descargando…» y luego «Descarga completada» **[sin verificar: que sean esos los avisos
  de esta acción]**. El archivo queda en la carpeta de descargas del equipo.
- **Quién:** cualquiera que pueda ver el gráfico. En la edición libre **no se puede impedir la descarga** a quien
  ya puede ver (ese permiso es de pago).
- **Con o sin formato:** por omisión el archivo sale como se ve en pantalla (fechas y montos con su formato). Para
  obtener los valores crudos, mantener presionada la tecla `Alt` (`Option` en Mac) al elegir el formato. En las
  tablas dinámicas hay además una opción «Mantener los datos en tabla dinámica».
- **Cuidado:** el archivo descargado ya no tiene permisos: lo ve quien lo reciba. Si trae nombres, correos o RUT
  de clientes, es un dato personal en una carpeta del computador.

## 3.2 Descargar el tablero completo en PDF

- **Qué es / para qué:** una copia del tablero para imprimir o adjuntar.
- **Pasos:** en el tablero, abrir el botón de compartir **[sin verificar: su etiqueta en español]** y elegir
  «Exportar como PDF». Si el tablero tiene pestañas: «Exportar pestaña como PDF» exporta la que está a la vista.
- **El sistema confirma:** se descarga un PDF.
- **Quién:** cualquiera que pueda ver el tablero.

**Qué contiene cada archivo**

| Archivo | Qué contiene | Límites |
|---|---|---|
| `.csv` | Las filas del resultado, separadas por comas, con una fila de títulos | Hasta 1.048.575 filas |
| `.xlsx` | Las mismas filas en una planilla de Excel. Una tabla dinámica sale como tabla plana, no como tabla dinámica de Excel | 1.048.575 filas; 32.767 caracteres por celda |
| `.json` | Las mismas filas en un formato para programas | Hasta 1.048.575 filas |
| `.png` | La imagen del gráfico, con la marca «Hecho con» Metabase | Solo gráficos |
| PDF del tablero | Capturas de los gráficos tal como se ven en ese momento, con los filtros puestos. No trae los datos de fondo | Con la marca del producto |

La marca del producto en las imágenes, los PDF y los correos no se puede quitar en la edición libre.

---

# Parte 4 · Recibir por correo

Las suscripciones y las alertas necesitan que el servicio pueda enviar correo. Ese correo de salida es **[según
diseño, aún no construido]**: mientras no exista, las tareas de esta parte no funcionan.

## 4.1 Suscribirse a un tablero

- **Qué es / para qué:** que el tablero llegue por correo cada cierto tiempo, sin entrar a mirarlo.
- **Pasos:**
  1. En el tablero, abrir el menú «…» y elegir «Suscripciones».
  2. En «Configurar una suscripción al dashboard», elegir «Envíalo por email».
  3. Escribir los destinatarios («Introduce nombres de usuario o direcciones de correo electrónico»).
  4. Elegir la frecuencia: cada hora **[sin verificar: la etiqueta]**, «Diario», «Semanal» o «Mensual», y la hora.
  5. Opcional: «Adjuntar resultados» (en `.csv` o `.xlsx`), «Adjuntar un PDF del Dashboard», «Enviar solo
     archivos adjuntos (sin gráficos)» y «No enviar si no hay resultados».
  6. Probar con «Enviar email ahora» y terminar con «Listo».
- **El sistema confirma:** la suscripción aparece en el panel lateral del tablero **[sin verificar: el texto del
  aviso]**.
- **Quién:** cualquiera que pueda ver el tablero (Camila).
- **Qué llega:** un correo con los gráficos del tablero. Las tablas muestran las primeras 20 filas y una nota del
  tipo «Showing 20 of 1,250 rows» **[sin verificar: su texto en español]**. El resto va en el adjunto, si se
  pidió. Los filtros con valor predeterminado se aplican; no se puede fijar un valor distinto para cada
  suscripción (eso es de pago).
- **Cuidado, y es importante:**
  - Se puede escribir **cualquier correo**, también de personas sin cuenta. La edición libre no permite limitar
    los destinatarios a los correos de la empresa.
  - Quien recibe el correo ve los datos **con los permisos de quien creó la suscripción**, no con los suyos. Una
    suscripción es una forma de sacar datos hacia afuera.
  - «Enviar email ahora» manda el correo a **todos** los destinatarios. Para probar, dejar primero solo el correo
    propio.
- **Para dejar de recibirla:** ver 4.3. Para borrarla: elegirla y pulsar «Eliminar esta suscripción».

## 4.2 Crear una alerta sobre una pregunta

- **Qué es / para qué:** recibir un correo solo cuando pasa algo: una pregunta devuelve resultados, o una serie
  cruza una meta.
- **Pasos:**
  1. Abrir una pregunta **guardada**.
  2. Menú «…» → «Crear una alerta».
  3. Responder «¿Sobre qué quieres recibir alertas?»: «Cuando esta pregunta tenga resultados», o —si el gráfico
     tiene una «Línea de objetivo»— cuando la serie quede sobre o bajo la meta **[sin verificar: las etiquetas de
     esas dos opciones]**.
  4. Elegir cada cuánto se revisa y a quién se avisa.
  5. Opcional: que se envíe una sola vez **[sin verificar: la etiqueta]**.
  6. Probar con «Enviar ahora» y terminar con «Listo».
- **El sistema confirma:** «Tu alerta ya está lista.»
- **Quién:** cualquiera que pueda ver la pregunta (Felipe).
- **Qué llega:** un correo con el resultado y, adjunto, un archivo `.csv` con las filas. Si el archivo pesa más de
  10 MB, no se adjunta.
- **Ejemplo del caso:** Felipe guarda una pregunta que lista los días hábiles sin ventas de la última semana.
  Normalmente no devuelve nada. Cuando devuelve algo, llega el correo.
- **Para saber:** las alertas son de preguntas; las suscripciones, de tableros. Si se borra la pregunta, se borra
  la alerta. Si a un gráfico se le quita la línea de objetivo, la alerta pasa a ser «cuando tenga resultados».
  Valen los mismos cuidados de 4.1 sobre destinatarios y permisos.

## 4.3 Ver las notificaciones propias y darse de baja

- **Qué es / para qué:** saber qué correos automáticos recibe uno y cortar los que sobran.
- **Pasos:** en la cuenta propia (1.3), abrir «Notificaciones» y usar «Darse de baja» en la que corresponda.
- **El sistema confirma:** la notificación deja de aparecer en la lista. El sistema avisa además por correo cuando
  alguien queda dado de baja de una alerta o un administrador lo agrega a una.
- **Quién:** todos.

---

# Parte 5 · Armar preguntas

Una **pregunta** es una consulta guardada con su gráfico. Se arma eligiendo opciones, sin escribir código.

## 5.1 Crear una pregunta con el editor visual

- **Qué es / para qué:** responder algo como «¿cuánto vendimos por semana?».
- **Pasos:**
  1. Arriba a la derecha, «Nuevo» → «Pregunta».
  2. En «Elige tus datos iniciales», elegir la tabla (por ejemplo, la de ventas). También se puede partir de otra
     pregunta guardada.
  3. Armar la consulta con los pasos de 5.2.
  4. Pulsar «Visualizar».
- **El sistema confirma:** aparece la tabla o el gráfico con el resultado.
- **Quién:** quien tenga permiso para crear consultas sobre esos datos (Felipe, Verónica).
- **Para saber:** a la derecha de cada paso hay una «Vista previa» con las primeras 10 filas hasta ahí. Sirve para
  comprobar antes de seguir.

## 5.2 Filtrar, resumir y agrupar

- **Qué es / para qué:** pasar de «todas las filas» a «el total por semana y por vendedor».
- **Pasos:**
  1. «Filtro»: quedarse con lo que interesa (solo ventas no anuladas, solo este año).
  2. «Resumir» → «Elige una función o métrica»: «Recuento de filas», «Suma de ...», «Promedio de ...», «Número de
     valores distintos de ...».
  3. «Elige una columna para agrupar por»: la fecha (y elegir que agrupe por semana **[sin verificar: la
     etiqueta]**) y luego el vendedor.
  4. Opcional: «Unir datos» (traer el nombre del vendedor desde otra tabla), «Columna personalizada» (un cálculo
     propio, como monto menos descuento), «Ordenar» y «Límite de filas» (los 10 primeros).
- **El sistema confirma:** la «Vista previa» de cada paso muestra el efecto.
- **Quién:** Felipe.
- **Cuidado con los números:** que aparezca un gráfico no prueba que el número esté bien. Antes de confiar en un
  indicador, compararlo con un período conocido del sistema de origen, y acordar por escrito qué es una venta
  válida, qué pasa con anulaciones y devoluciones, la moneda y la zona horaria.

## 5.3 Elegir cómo se ve

- **Qué es / para qué:** elegir el tipo de gráfico y sus ajustes.
- **Pasos:** pulsar «Visualización» y elegir: «Tabla», «Línea», «Barra», «Área», «Fila», «Circular», «Número»,
  «Tendencia», «Tabla dinámica», «Progreso», «Medidor», «Embudo» o «Mapa». En los ajustes (ícono del engranaje) se
  cambian títulos, colores y formato, y se puede marcar una «Línea de objetivo».
- **El sistema confirma:** el gráfico cambia en pantalla.
- **Quién:** Felipe.
- **Cuidado:** ocultar una columna en los ajustes de una tabla **no** la protege: quien ve la pregunta puede
  volver a mostrarla. Para que una columna no salga, hay que quitarla en el paso de datos de la consulta.

## 5.4 Guardar la pregunta

- **Pasos:** pulsar «Guardar», escribir el nombre y responder «¿Dónde quieres guardar esto?» eligiendo una
  colección o un tablero. Confirmar con «Guardar».
- **El sistema confirma:** la pregunta queda con su nombre y su dirección propia **[sin verificar: el texto del
  aviso]**.
- **Quién:** Felipe.
- **Para saber:** dónde se guarda decide quién la ve (Parte 7). Una pregunta guardada **dentro** de un tablero
  solo sirve a ese tablero. Lo que se guarda en la colección personal no lo ven los demás, salvo los
  administradores.

## 5.5 Cambiar una pregunta que ya existe

- **Qué es / para qué:** corregir o ampliar una pregunta guardada.
- **Pasos:** abrirla, entrar al editor, cambiar y pulsar «Guardar». El sistema pregunta «¿Reemplazar o guardar
  como nuevo?»: «Reemplazar la pregunta original, "…"» o «Guardar como nueva pregunta».
- **El sistema confirma:** queda guardada la versión elegida.
- **Quién:** quien pueda administrar la colección donde está y crear consultas sobre esos datos.
- **Cuidado:** reemplazar cambia la pregunta en **todos** los tableros que la usan. Si hay duda, guardar como
  nueva.
- **Para arrepentirse:** en «Historial» se ven hasta quince versiones anteriores y se vuelve a una con «Revertir».

## 5.6 Preguntas escritas en SQL

- **Qué es / para qué:** para quien sabe el lenguaje de consultas, «Nuevo» → «Consulta SQL» permite escribirla
  directamente.
- **Quién:** solo los grupos con el permiso «Constructor de consultas y nativo» (9.5).
- **Cuidado:** quien escribe SQL puede leer **todo** lo que el usuario de la conexión puede leer en esa base, sin
  importar las colecciones. Por eso la conexión debe hacerse con un usuario de solo lectura y limitado a lo
  necesario (9.1). Este manual no enseña SQL.

---

# Parte 6 · Armar tableros

## 6.1 Crear un tablero y ponerle preguntas

- **Pasos:**
  1. «Nuevo» → «Dashboard». Escribir nombre y descripción, elegir la colección y pulsar «Crear».
  2. El tablero abre vacío («Este Dashboard está vacío»). Pulsar «Añadir un gráfico» y elegir una pregunta
     guardada, o crear una nueva ahí mismo.
  3. Arrastrar y cambiar el tamaño de cada tarjeta.
  4. Pulsar «Guardar».
- **El sistema confirma:** mientras se edita, «Estás editando este dashboard.»; al guardar, «Tu Dashboard se
  guardó».
- **Quién:** Felipe (quien pueda administrar la colección de destino).
- **Otra entrada:** desde una pregunta guardada, menú «…» → «Añadir al dashboard».
- **Para saber:** una pregunta de la colección personal solo se puede poner en tableros de la colección personal.
  Para usarla en un tablero compartido, moverla antes.

## 6.2 Agregar filtros al tablero

- **Qué es / para qué:** que quien consulta pueda elegir período, vendedor o categoría (2.3).
- **Pasos:**
  1. Entrar a editar el tablero (ícono del lápiz).
  2. Pulsar el ícono de filtro («Añadir un filtro o parámetro») y elegir el tipo: «Selector de fecha»,
     «Agrupación de tiempo», «Ubicación», «Texto o categoría», «Número» o «ID».
  3. **Conectar** el filtro: en cada tarjeta, elegir a qué columna se aplica. Un filtro sin conectar no hace nada
     y no se muestra.
  4. Opcional: fijar un «Valor predeterminado» o activar «Exigir siempre un valor».
  5. «Guardar».
- **El sistema confirma:** «Tu Dashboard se guardó». El filtro aparece arriba del tablero.
- **Quién:** Felipe.
- **Para saber:** si el tablero es pesado, en «Editar ajustes» se puede apagar «Aplicar filtros automáticamente»;
  entonces quien consulta elige todos los filtros y pulsa «Aplicar».
- **Límite real:** un filtro del tablero **no es un permiso**. Quien ve el tablero puede cambiarlo o quitarlo. No
  sirve para que cada vendedor vea solo lo suyo (ver «Qué pasa si…»).

## 6.3 Ordenar el tablero: títulos, textos y pestañas

- **Pasos:** en modo edición, «Añadir un encabezado o cuadro de texto» para separar secciones y explicar qué
  muestra cada gráfico; agregar pestañas para separar temas («Resumen», «Por vendedor»). «Guardar».
- **El sistema confirma:** «Tu Dashboard se guardó».
- **Quién:** Felipe.
- **Recomendación:** escribir bajo cada indicador cómo se calcula. Evita la discusión de «¿este total incluye las
  devoluciones?».

## 6.4 Duplicar un tablero

- **Qué es / para qué:** partir de uno existente para hacer otro parecido.
- **Pasos:** menú «…» → «Duplicar», elegir nombre y colección.
- **El sistema confirma:** se abre la copia.
- **Quién:** Felipe.

---

# Parte 7 · Ordenar: colecciones y papelera

## 7.1 Crear colecciones y mover cosas

- **Qué es / para qué:** una colección es una carpeta. Ordena preguntas y tableros y, sobre todo, **decide quién
  los ve** (9.6).
- **Pasos:**
  1. «Nuevo» → «Colección» **[sin verificar: la etiqueta del menú; el texto «Nueva colección» existe]**. Escribir
     el nombre y elegir dentro de cuál queda.
  2. Para mover algo: menú «…» del elemento → «Mover» y elegir el destino. Se pueden marcar varios a la vez.
  3. Para destacar un elemento arriba de la colección: «Fijar esto».
- **El sistema confirma:** el elemento aparece en la colección de destino.
- **Quién:** quien tenga permiso «Administrar» sobre la colección (Felipe en «Ventas»).
- **Para saber:** todo cuelga de «Nuestros análisis». Una subcolección nueva hereda los permisos de la que la
  contiene; las que ya existían, no cambian solas.
- **Sugerencia:** guardar en la misma colección el tablero y todas sus preguntas. Si quedan repartidas, a alguien
  le va a faltar un gráfico (2.2).

## 7.2 Usar la colección personal

- **Qué es / para qué:** un espacio propio para borradores («Tu colección personal»).
- **Pasos:** al guardar, elegir la colección personal. Cuando esté listo, «Mover» a una colección compartida.
- **Quién:** todos.
- **Para saber:** no es privada frente a los administradores: ellos ven y editan todas en «Colecciones personales
  de otros usuarios».

## 7.3 Enviar a la papelera, restaurar y eliminar

- **Pasos:**
  1. Menú «…» del elemento → «Enviar a la papelera».
  2. Para recuperarlo: abrir «Papelera» (abajo en la barra izquierda), marcarlo y pulsar «Restaurar».
  3. Para borrarlo del todo: en «Papelera», marcarlo y pulsar «Eliminar permanentemente».
- **El sistema confirma:** el elemento desaparece de su colección y aparece en «Papelera», o vuelve a su lugar.
- **Quién:** quien tenga permiso «Administrar» sobre la colección.
- **Qué arrastra:**
  - Una pregunta en la papelera se quita de los tableros que la usaban y **sus alertas se borran y no vuelven** al
    restaurarla.
  - Un tablero en la papelera deja en pausa sus suscripciones; vuelven al restaurarlo.
  - Enviar una colección a la papelera se lleva todo lo que tiene dentro. Las colecciones no se eliminan
    permanentemente.
  - «Eliminar permanentemente» no tiene vuelta atrás.

---

# Parte 8 · Compartir hacia afuera

Estas dos funciones muestran datos **a personas sin cuenta**. Solo las puede usar quien tenga el rol de
administrador del producto, y en el servicio de Hefesto parten apagadas: se activan por decisión expresa de la
pyme **[según diseño, aún no construido]**.

## 8.1 Crear un enlace público

- **Qué es / para qué:** una dirección que muestra una pregunta o un tablero a cualquiera que la tenga, sin
  ingresar.
- **Pasos:** abrir la pregunta o el tablero, pulsar el botón de compartir **[sin verificar: su etiqueta]**, elegir
  «Crear un enlace público» y «Copiar enlace». En una pregunta se puede elegir además un enlace que descarga
  directamente el `.csv`, el `.xlsx` o el `.json`.
- **El sistema confirma:** aparece el «Enlace público» con la advertencia «Cualquiera puede ver esto si le das el
  enlace.»
- **Quién:** solo un administrador del producto.
- **Qué ve la otra persona:** el resultado, solo para mirar. Puede usar los filtros del tablero y descargar. No
  puede entrar al detalle ni ver otras cosas.
- **Cuidado:**
  - No hay contraseña ni vencimiento. El enlace funciona hasta que se retira (8.3) y se puede reenviar.
  - Si el tablero muestra datos de personas (clientes, vendedores), publicarlo es comunicar esos datos a
    cualquiera. No publicar tableros con datos personales.
  - Probar el enlace en una ventana privada del navegador antes de enviarlo.

## 8.2 Incrustar un tablero en una página

- **Qué es / para qué:** mostrar un gráfico o un tablero dentro de otra página web.
- **Pasos (incrustación pública):** botón de compartir → «Incrustar» → copiar el fragmento de código que entrega
  el sistema **[sin verificar: la etiqueta del botón que lo entrega]** y pasárselo a quien mantiene el sitio.
- **El sistema confirma:** el fragmento queda disponible para copiar.
- **Quién:** solo un administrador del producto.
- **Límites de la edición libre:**
  - La incrustación pública es, en el fondo, el mismo enlace público dentro de un marco: quien encuentre la
    dirección puede abrirla y quitarle los filtros.
  - Existe una incrustación «de invitado», más cerrada, que permite fijar filtros que el visitante no puede
    cambiar. Requiere que un programador firme cada solicitud desde el sitio de la pyme: no es una tarea de
    usuario y no está incluida en el servicio.
  - En la edición libre lo incrustado muestra un aviso con la marca del producto («Powered by Metabase»). No se
    puede quitar ni personalizar colores y tipografía: eso es de pago.
  - Incrustar el panel completo, con ingreso de cada visitante, es de pago: **no está disponible**.

## 8.3 Retirar un enlace y revisar todo lo publicado

- **Pasos (uno):** en la pregunta o el tablero, botón de compartir → «Enlace público» → «Eliminar enlace público».
- **Pasos (todos):** «Admin» → ajustes → «Compartir públicamente»: lista todo lo que tiene enlace activo, y cada
  uno se retira desde ahí. El interruptor «Habilitar uso compartido público» apaga todos de una vez.
- **El sistema confirma:** el enlace deja de funcionar.
- **Quién:** solo un administrador del producto.
- **Para saber:** si se apaga el uso compartido y se vuelve a encender, los enlaces antiguos **vuelven a
  funcionar**, salvo los que se retiraron uno por uno.

---

# Parte 9 · Administración de la pyme

**Antes de leer esta parte.** El producto, en su edición libre, tiene un solo rol con poder: pertenecer al grupo
«Administradores». No hay un rol intermedio: quien es administrador conecta bases, ve **todos** los datos, entra a
todas las colecciones (también las personales) y cambia todos los ajustes. Los roles intermedios son de pago.
Por eso está **sin decidir** si en el servicio de Hefesto la pyme recibe ese rol o si estas tareas las ejecuta
Hefesto a pedido **[según diseño, aún no construido]**. Las tareas se describen como las hace el producto; donde
dice «Verónica», léase «quien tenga el rol de administrador».

## 9.1 Conectar una base de datos

- **Qué es / para qué:** decirle a Analítica de dónde leer. Sin esto no hay nada que mirar.
- **Antes de empezar (lo hace quien administra la base de la pyme, no Analítica):**
  1. Crear en la base un **usuario de solo lectura**, distinto del que usa el sistema de ventas.
  2. Darle acceso solo a las tablas o vistas necesarias. Mejor aún: preparar vistas sin las columnas que no hacen
     falta (RUT, teléfono, dirección de clientes).
  3. Permitir que el servicio de Hefesto llegue a esa base por una conexión cifrada.
- **Pasos:**
  1. «Admin» → «Bases de datos» → «Añadir una base de datos».
  2. Elegir el «Tipo de base de datos» (PostgreSQL, MySQL, MariaDB, SQL Server, entre otros).
  3. Completar «Nombre para mostrar», «Host», «Puerto», «Nombre de la base de datos», «Nombre de usuario» y
     «Contraseña», y activar la conexión segura.
  4. Pulsar «Guardar cambios».
- **El sistema confirma:** la base aparece en la lista como conectada **[sin verificar: el texto del aviso]** y el
  sistema empieza a leer su estructura (nombres de tablas y columnas).
- **Quién:** un administrador del producto.
- **En el servicio de Hefesto:** la dirección de la base («Host» y «Puerto») es justamente lo que la pyme no
  debería poder escribir libremente, porque el servicio se conecta a donde se le diga. El diseño pide que esa
  dirección la revise Hefesto antes de aceptarla **[según diseño, aún no construido]**.
- **Tres advertencias que no son de formulario:**
  - **Los datos de esa base son responsabilidad de la pyme.** Analítica no los copia ni los corrige: los muestra.
  - **Conectar una base expone sus datos** a todo administrador y a toda persona a la que se le dé permiso. Lo que
    el usuario de la conexión pueda leer, alguien lo va a poder ver.
  - **Nunca conectar con el usuario principal de la base** ni con uno que pueda escribir.
- **Para saber:** el producto puede traer una «Base de datos de ejemplo» para practicar. Conviene quitarla antes
  de invitar al equipo, para que nadie la confunda con datos reales.

## 9.2 Actualizar o quitar una conexión

- **Pasos:** «Admin» → «Bases de datos» → elegir la base. «Sincronizar esquema de la base de datos» vuelve a leer
  tablas y columnas (útil si el sistema de ventas agregó una). «Volver a escanear valores de campo» actualiza las
  listas de los filtros. «Editar detalles de conexión» cambia usuario o clave.
- **El sistema confirma:** las tablas nuevas aparecen al armar preguntas.
- **Quién:** un administrador del producto.
- **Cuidado:** «Quitar esta base de datos» **no tiene vuelta atrás y borra todas las preguntas y tarjetas de
  tableros** hechas sobre ella.

## 9.3 Invitar a una persona

- **Pasos:**
  1. «Admin» → «Personas» → «Invitar a alguien».
  2. Escribir «Nombre», «Apellido» (opcionales) y el correo, y elegir sus grupos.
  3. Pulsar «Crear».
- **El sistema confirma:** «Hemos enviado una invitación a {correo} con instrucciones para establecer su
  contraseña.» Si el servicio no puede enviar correo, entrega una «Contraseña temporal» para pasársela a la
  persona por otro medio.
- **Quién:** un administrador del producto.
- **Para saber:**
  - La cuenta queda activa desde que se crea, aunque la persona nunca entre.
  - Toda persona nueva queda en el grupo «Todos los usuarios»: revisar antes qué puede ver ese grupo (9.5, 9.6).
  - La cantidad de personas que la pyme puede tener depende del plan **[precio por definir]**; el producto por sí
    solo no pone tope.
  - Desde un tablero también se puede usar «Invita a alguien a ver esto».

## 9.4 Crear grupos y poner personas en ellos

- **Qué es / para qué:** los permisos se dan a grupos, no a personas.
- **Pasos:** «Admin» → «Personas» → «Grupos» → «Crear un grupo» **[sin verificar: que sea la etiqueta del
  botón]**. Entrar al grupo y pulsar «Añadir miembros».
- **El sistema confirma:** la persona aparece en el grupo.
- **Quién:** un administrador del producto.
- **Para saber:**
  - Hay dos grupos fijos: «Administradores» (todo el poder) y «Todos los usuarios» (toda persona, siempre).
  - Los permisos **se suman**: si una persona está en dos grupos, vale el más amplio. Por eso «Todos los usuarios»
    debe tener el permiso más bajo; si no, anula las restricciones de los demás.
  - Un grupo nuevo no tiene acceso a nada hasta que se le da.
  - Ejemplo del caso: «Analistas» (Felipe) y «Ventas» (Camila).

## 9.5 Decidir quién puede armar consultas sobre los datos

- **Qué es / para qué:** separar a quien solo mira de quien explora y crea.
- **Pasos:**
  1. «Admin» → «Permisos» → «Datos».
  2. Elegir el grupo y la base.
  3. En «Crear consultas», elegir: «No» (solo ve lo que otros guardaron), «Solo constructor de consultas» (arma
     preguntas con el editor visual) o «Constructor de consultas y nativo» (además escribe SQL).
  4. Pulsar «Guardar cambios».
- **El sistema confirma:** antes de guardar pregunta «¿Guardar tus cambios?» **[sin verificar: que sea ese el
  texto de esta pantalla]**.
- **Quién:** un administrador del producto.
- **Configuración sugerida para partir:** «Todos los usuarios» → «No». «Analistas» → «Solo constructor de
  consultas». «Constructor de consultas y nativo», para nadie que no sea de plena confianza.
- **Límites de la edición libre (importantes):**
  - **No se puede bloquear una tabla ni una base para un grupo.** El único control sobre los datos es «Crear
    consultas»; el resto se controla con las colecciones (9.6).
  - **No hay permisos por fila ni por columna.** No se puede hacer que cada vendedor vea solo sus ventas dentro
    del mismo tablero.
  - **No se puede impedir la descarga** a quien puede ver.
  - Quien tiene «Solo constructor de consultas» sobre una tabla puede leer **todas** sus filas y columnas.

## 9.6 Decidir quién ve cada colección

- **Pasos:**
  1. Abrir la colección, menú «…» → «Editar permisos» («Permisos para esta colección»).
  2. Para cada grupo, elegir: «Administrar» (ve, edita, mueve y borra), «Ver» (solo mira) o «Sin acceso» (no la
     ve).
  3. Opcional: «Cambiar también las subcolecciones».
  4. Guardar. La vista general está en «Ver todos los permisos de colecciones».
- **El sistema confirma:** los permisos quedan guardados **[sin verificar: el texto del aviso]**.
- **Quién:** un administrador del producto.
- **Ejemplo del caso:** colección «Ventas»: «Analistas» → «Administrar»; «Ventas» → «Ver»; «Todos los usuarios» →
  «Sin acceso». Colección «Gerencia»: solo Verónica.
- **Para saber:**
  - Quien puede **ver** una pregunta puede ver también **cómo está hecha**, incluido el SQL si lo tiene.
  - Los administradores ven todo, siempre.

## 9.7 Restablecer la contraseña de una persona

- **Pasos:** «Admin» → «Personas» → menú «…» de la persona → «Restablecer contraseña».
- **El sistema confirma:** «Correo de restablecimiento de contraseña enviado a {correo}», o —sin correo de
  salida— «Aquí tienes una contraseña temporal que puede usar para iniciar sesión y luego cambiar su contraseña.»
- **Quién:** un administrador del producto.

## 9.8 Desactivar y reactivar una cuenta

- **Qué es / para qué:** cortarle el acceso a quien deja la empresa. **El producto no borra cuentas: solo las
  desactiva.**
- **Pasos:**
  1. Antes: en el menú «…» de la persona, usar «Darse de baja de todas las suscripciones / alertas». Borra las que
     creó y la saca como destinataria de las demás.
  2. Menú «…» → «Desactivar usuario». El sistema pregunta «¿Desactivar {nombre}?» y explica «{nombre} ya no podrá
     iniciar sesión.» Confirmar con «Desactivar».
- **El sistema confirma:** la persona pasa a la lista de cuentas desactivadas («Desactivado»).
- **Quién:** un administrador del producto.
- **Qué queda:** sus preguntas y tableros siguen existiendo y funcionando. Una alerta suya con otros destinatarios
  **sigue enviándose** a los demás si no se hizo el paso 1.
- **Reactivar:** en la lista de desactivados, «Reactivar». «Podrá iniciar sesión de nuevo y se le volverá a
  colocar en los grupos en los que estaba antes de que se desactivara su cuenta.»

## 9.9 Responder a quien pide ver sus datos (acceso)

- **Qué es / para qué:** una persona con cuenta en Analítica pregunta qué se guarda de ella. Es el derecho de
  acceso de la Ley 19.628 (y de la Ley 21.719, que entra en vigencia el 15 de octubre de 2027). Se refiere a los datos de **su cuenta**, no a los datos del negocio (ver «Datos
  personales»).
- **Pasos:**
  1. Comprobar que quien pide es el dueño de la cuenta (por ejemplo, respondiéndole a ese mismo correo).
  2. Si la persona todavía entra: indicarle que en su cuenta ve su «Perfil», su «Historial de inicio de sesión» y
     sus «Notificaciones» (1.3, 1.4, 4.3), y lo que tiene en «Tu colección personal».
  3. Como administrador: en «Admin» → «Personas», copiar lo que muestra su fila (nombre, correo, grupos, último
     ingreso) y listar lo que creó.
  4. Si pide el registro completo (todos sus ingresos, su actividad): pedirlo a Hefesto, que lo extrae a mano
     **[según diseño, aún no construido]**.
- **El sistema confirma:** nada. **El producto no tiene un botón para descargar los datos de una persona** [sin
  verificar: no se encontró ninguno en la documentación leída]. La respuesta se arma a mano.
- **Quién:** Verónica (la pyme es la responsable); Hefesto la asiste como encargado.

## 9.10 Responder a quien pide que borren su cuenta

- **Qué es / para qué:** una persona pide que se elimine lo que Analítica guarda de ella. El producto **no puede
  borrar la cuenta**; lo que sigue es lo más cerca que se llega desde el panel, y hay que decírselo así.
- **Pasos:**
  1. Comprobar la identidad, igual que en 9.9.
  2. «Darse de baja de todas las suscripciones / alertas» (9.8, paso 1).
  3. «Editar usuario»: reemplazar nombre, apellido y correo por un texto neutro (por ejemplo «Cuenta retirada» y
     una dirección que no sea de nadie).
  4. «Desactivar usuario».
  5. Revisar su colección personal y decidir qué se conserva (moverlo a una colección de la empresa) y qué se
     elimina (7.3).
  6. Pedir a Hefesto la eliminación del registro que el panel no alcanza: historial de ingresos y de actividad de
     esa cuenta. Es una intervención manual sobre la base del servicio **[según diseño, aún no construido]**.
  7. Responderle a la persona qué se hizo y qué no se pudo hacer.
- **El sistema confirma:** «{nombre} ya no podrá iniciar sesión.» No confirma ningún borrado, porque no lo hay.
- **Quién:** Verónica → Tomás.
- **Para saber:**
  - Los pasos 3 y 4 adaptan lo que la documentación del producto recomienda para cuentas creadas con datos
    equivocados (cambiar nombre y correo, desactivar y crear otra). No es una función de borrado.
  - Las preguntas y tableros que la persona creó siguen existiendo, ahora a nombre de la cuenta retirada.
  - Las copias de respaldo ya hechas conservan la cuenta hasta que caducan **[según diseño, aún no construido]**.
  - Si los datos de la persona están además **en la base del negocio** (es vendedor y aparece en las ventas), eso
    se resuelve en el sistema de origen, no en Analítica.

## 9.11 Pedir a Hefesto lo que la pyme no puede hacer

- **Qué es / para qué:** hay cosas que opera Hefesto.
- **Qué se pide:** correo de salida para invitaciones, suscripciones y alertas; activar o apagar los enlaces
  públicos; revisar una conexión nueva; extraer o eliminar el registro de una persona (9.9, 9.10); restaurar un
  respaldo.
- **Pasos:** escribir a soporte desde el panel de cliente de Hefesto **[según diseño, aún no construido]**.
- **Quién:** Verónica → Tomás.

---

# Parte 10 · Lo que el servicio hace solo

- **Lee la estructura de la base conectada** cada cierto tiempo, para enterarse de tablas y columnas nuevas, y
  guarda listas de valores para los filtros (por ejemplo, los nombres de los vendedores). No copia las ventas.
- **Envía las suscripciones y revisa las alertas** a la hora fijada, en la hora de Chile.
- **Avisa por correo** cuando alguien ingresa desde un equipo nuevo, y cuando una persona queda agregada a una
  alerta o dada de baja de ella.
- **Guarda versiones:** hasta quince versiones anteriores de cada pregunta y tablero.
- **Recuerda los filtros** que cada persona usó la última vez en cada tablero.
- **Guarda en la papelera** lo que se quita, hasta que alguien lo elimina del todo.
- **Respaldo diario cifrado con prueba de restauración [según diseño, aún no construido].** Respalda la
  configuración de Analítica (cuentas, preguntas, tableros, permisos, conexiones). **No respalda la base del
  negocio:** esa es de la pyme y la respalda la pyme.
- **Alta en un clic [según diseño, aún no construido]** y actualizaciones del producto a cargo de Hefesto.

# Qué archivos y correos genera

| Qué | Quién lo recibe | Qué contiene |
|---|---|---|
| `.csv`, `.xlsx`, `.json` de un resultado | Quien lo descarga | Las filas del resultado (3.1) |
| `.png` de un gráfico | Quien lo descarga | La imagen del gráfico, con la marca del producto |
| PDF de un tablero | Quien lo descarga | Capturas de los gráficos como se ven en ese momento |
| Correo de suscripción | Los destinatarios, con o sin cuenta | Los gráficos del tablero; tablas con las primeras 20 filas; adjuntos si se pidieron |
| Correo de alerta | Los destinatarios | El resultado de la pregunta y un `.csv` adjunto |
| Correo de invitación | La persona invitada | Enlace para fijar su contraseña |
| Correo de restablecimiento | Quien olvidó su clave | Enlace que vence pasado un rato |
| Correo de ingreso desde equipo nuevo | El dueño de la cuenta | Aviso del ingreso |
| Enlace público | Cualquiera que lo tenga | La pregunta o el tablero, solo para mirar y descargar |

Todos los correos y las exportaciones llevan la marca del producto.

# Edición libre y funciones de pago

Analítica usa **solo** la edición de código abierto. Lo de la columna derecha existe en los planes de pago del
producto y **no está disponible** en Analítica. Hefesto no activa esas funciones ni busca cómo saltarse sus
candados.

| Disponible (edición libre) | No disponible (de pago en el producto) |
|---|---|
| Preguntas con el editor visual y en SQL | Permisos por fila y por columna |
| Tableros, filtros, pestañas, pantalla completa | Bloquear una tabla o una base para un grupo |
| Colecciones y permisos «Administrar / Ver / Sin acceso» | Impedir o limitar las descargas |
| Grupos y permiso «Crear consultas» | Roles intermedios (administrar un grupo, ajustes o conexiones sin ser administrador) |
| Suscripciones y alertas por correo | Limitar los destinatarios a dominios aprobados; filtros distintos por suscripción |
| Descargas `.csv`, `.xlsx`, `.json`, `.png` y PDF | Quitar la marca del producto de correos, exportaciones e incrustaciones |
| Enlaces públicos e incrustación pública | Cambiar logo, colores, tipografía y nombre del panel |
| Incrustación de invitado, con aviso de la marca | Incrustar el panel completo con ingreso de cada visitante |
| Ingreso con correo y contraseña | Ingreso único (OIDC, SAML, JWT) y alta automática de cuentas |
| Historial de versiones y papelera | Segundo paso de seguridad (código del teléfono) |
| Historial de ingresos de la cuenta propia | Registro de uso: quién vio qué, y la lista de todas las suscripciones y alertas |
| | Colecciones oficiales, contenido verificado, limpieza automática de colecciones |

Tres aclaraciones:
- El producto ofrece en su edición libre ingreso con cuenta de Google y con directorio de empresa (LDAP). No son
  el ingreso con la cuenta Hefesto y el diseño del servicio no los contempla **[según diseño, aún no construido]**.
- El producto trae en su edición libre otras funciones que este manual no cubre porque exigen escribir en la base
  de la pyme (cargar planillas, acciones sobre los datos) o conectar otros servicios (Slack, avisos a otros
  sistemas). En el servicio de Hefesto parten apagadas **[según diseño, aún no construido]**.
- La frontera entre lo libre y lo de pago la fija el proyecto y puede moverse entre versiones. Esta tabla
  corresponde a la documentación de la 0.65.7.

# Datos personales (Ley 19.628 hoy; Ley 21.719 desde el 15 de octubre de 2027): quién hace qué

> La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y nos estamos preparando para ella en este servicio; abajo se indica qué se puede hacer hoy y qué no.

Hay **dos clases de datos** y no hay que confundirlas.

**1. Los datos de las cuentas de Analítica (las personas de la pyme que entran).**
- **Qué se guarda de cada una:** nombre y apellido, correo, contraseña (guardada de forma que no se puede leer
  **[sin verificar: el mecanismo]**), idioma, grupos, fecha del último ingreso, historial de ingresos con
  ubicación aproximada y navegador, lo que creó (preguntas, tableros, colecciones) y sus suscripciones y alertas.
  También quedan los **correos de destinatarios sin cuenta** que alguien haya escrito en una suscripción. El
  producto registra además qué consultas ejecutó cada cuenta **[sin verificar en la documentación leída]**.
- **Quién responde:** la pyme es la responsable de esos datos frente a su equipo; Hefesto es el encargado y los
  trata solo para operar el servicio.
- **Acceso:** se responde a mano (9.9). No hay descarga por persona.
- **Rectificación:** la persona corrige su perfil (1.3) o lo hace un administrador con «Editar usuario».
- **Borrado:** **una cuenta solo se desactiva.** Se responde con el procedimiento 9.10 (retirar suscripciones,
  reemplazar nombre y correo, desactivar) y, para lo que el panel no alcanza, con una intervención manual de
  Hefesto. Hay que decirle a la persona qué quedó y por qué. Es una limitación declarada del servicio.

**2. Los datos de la base que la pyme conecta (clientes, vendedores, ventas).**
- **Son responsabilidad de la pyme.** Analítica los muestra; no los guarda como propios, no los corrige y no los
  borra.
- **Conectar la base los expone** a todo administrador y a quien tenga permiso sobre las colecciones, y los saca
  del sistema cada vez que alguien descarga, se suscribe o publica un enlace.
- Si un cliente de la pyme pide ver, corregir o borrar sus datos, eso se hace **en el sistema de origen**. En
  Analítica solo cambia lo que se ve después.
- Analítica guarda una parte chica de esa base para funcionar: nombres de tablas y columnas, y listas de valores
  para los filtros. Si una columna con datos personales se usa como filtro, sus valores quedan en esa lista.
- **Recomendaciones:** conectar con un usuario de solo lectura y sobre vistas que no traigan las columnas
  personales; armar tableros con totales, no con listados de personas; no publicar con enlace nada que identifique
  a alguien; no suscribir correos externos a tableros con datos de clientes.

Este manual no entrega plazos ni asesoría legal: describe lo que el producto permite.

# Casos «qué pasa si…»

| Qué pasa si… | Respuesta |
|---|---|
| …la pyme no tiene una base de datos a la que conectarse | Analítica no sirve. No trae datos propios ni se conecta a planillas sueltas o a sistemas que no dan acceso a su base. |
| …la base de la pyme está apagada o lenta | Los tableros fallan o demoran: «Hubo un problema con tu pregunta». Analítica no guarda una copia. |
| …una persona olvida su contraseña y no hay correo de salida | Un administrador usa «Restablecer contraseña» y le pasa la «Contraseña temporal» (9.7). |
| …alguien deja la empresa | Darlo de baja de suscripciones y alertas, y «Desactivar usuario» (9.8). Lo que creó sigue funcionando. |
| …esa persona pide que borren su cuenta | El producto no borra cuentas. Procedimiento 9.10 y respuesta honesta sobre lo que queda. |
| …quiero que cada vendedor vea solo sus ventas | No se puede dentro de un mismo tablero: los permisos por fila son de pago. La alternativa es una pregunta por vendedor, con el vendedor fijado dentro de la consulta, en una colección por vendedor, y esos grupos con «Crear consultas» en «No». Es trabajo manual que hay que mantener. |
| …puse un filtro de vendedor para que no vean a los demás | No protege: quien ve el tablero cambia el filtro. Un filtro no es un permiso. |
| …oculté una columna en la tabla para que no la vean | No protege: se puede volver a mostrar. Quitarla en la consulta (5.3). |
| …a Camila le falta un gráfico del tablero | Ese gráfico está guardado en una colección que su grupo no ve. Moverlo a la colección del tablero (7.1). |
| …Camila no puede pulsar una barra para ver el detalle | Su grupo tiene «Crear consultas» en «No». Es lo esperado. |
| …cambié una pregunta y se rompió otro tablero | La pregunta estaba en ambos. «Historial» → «Revertir» (5.5), y la próxima vez guardar como nueva. |
| …envié a la papelera una pregunta con alerta | La alerta se borró y no vuelve al restaurar. Crearla de nuevo. |
| …quité una base de datos por error | No tiene vuelta atrás desde el panel: se pierden sus preguntas y tarjetas. Pedir a Hefesto la restauración del respaldo [según diseño, aún no construido]. |
| …una suscripción le llega a alguien que ya no debería recibirla | Abrir «Suscripciones» en el tablero y quitar el correo, o eliminarla. La edición libre no tiene una lista de todas las suscripciones: se revisa tablero por tablero. |
| …quiero saber quién miró un tablero | No se puede: el registro de uso es de pago. |
| …se filtró un enlace público | «Eliminar enlace público» de inmediato (8.3) y avisar a Verónica. Lo que ya se vio o descargó no se recupera. |
| …apagué los enlaces públicos y los volví a encender | Los enlaces antiguos vuelven a funcionar. Retirarlos uno por uno si no deben volver. |
| …quiero entrar con mi cuenta Hefesto | No se puede: el ingreso único es de pago en el producto. Analítica tiene cuenta propia. |
| …quiero el código del teléfono al ingresar | No está en la edición libre. |
| …quiero mi logo y mis colores | No se puede: la apariencia propia es de pago. El panel muestra la marca del producto. |
| …los números no coinciden con el sistema de ventas | Revisar filtros, anulaciones, devoluciones y zona horaria (5.2). Analítica calcula lo que se le pidió. |
| …la pyme deja el servicio | Las preguntas y tableros no se llevan a otra herramienta tal cual: hay que rehacerlos. Los datos del negocio nunca salieron de la base de la pyme. La exportación al retirarse es [según diseño, aún no construido]. |

# Matriz de cobertura por rol

| Área | Consulta (Camila) | Arma preguntas y tableros (Felipe) | Administradora (Verónica) | Operación Hefesto (Tomás) |
|---|---|---|---|---|
| Ingresar, perfil, contraseña | usa | usa | usa | — |
| Abrir y filtrar tableros | usa (lo que su grupo ve) | usa | usa (todo) | — |
| Ver el detalle detrás de un gráfico | sin acceso | usa | usa | — |
| Descargar resultados y PDF | usa | usa | usa | — |
| Suscripciones y alertas | crea las suyas | crea las suyas | crea, y edita las de todos | provee el correo de salida |
| Preguntas (editor visual) | sin acceso | gestiona | gestiona | — |
| Preguntas en SQL | sin acceso | sin acceso (sugerido) | según decida | — |
| Tableros y filtros | ve | gestiona en sus colecciones | gestiona | — |
| Colecciones y papelera | ve | gestiona las suyas | gestiona todas | — |
| Enlaces públicos e incrustación | sin acceso | sin acceso | decide (por definir quién ejecuta) | habilita |
| Conectar una base | sin acceso | sin acceso | decide (por definir quién ejecuta) | revisa la dirección |
| Personas, grupos y permisos | sin acceso | sin acceso | decide (por definir quién ejecuta) | — |
| Acceso y borrado de una cuenta | lo pide | lo pide | resuelve | ejecuta lo manual |
| Instalación, actualizaciones, respaldos | — | — | — | gestiona |

«Por definir quién ejecuta»: depende de si la pyme recibe el rol de administrador del producto (ver el inicio de
la Parte 9). Tomás no entra a mirar los datos del negocio; pero quien conserve el rol de administrador del
producto **puede** verlos, y eso hay que decírselo a la pyme.

---

# Manuales por rol

## Manual de Camila (quien consulta)

**Quién eres y qué vas a lograr:** quieres saber cómo va el negocio sin pedirle un informe a nadie.

*Tu lunes:*
1. **Entras** con tu correo y tu contraseña (1.1).
2. **Abres el tablero** de tu área desde «Colecciones» o «Marcadores» (2.1, 2.2).
3. **Filtras** por período y por vendedor (2.3).
4. **Descargas** la tabla que necesitas para la reunión (3.1) o el tablero en PDF (3.2).
5. **Te suscribes** para que el tablero te llegue por correo (4.1).
6. Si un correo automático ya no te sirve, **te das de baja** (4.3).

*Lo que conviene recordar:* tus filtros no cambian el tablero de los demás; un archivo descargado ya no tiene
permisos, cuídalo; si te falta un gráfico o no puedes ver el detalle, es por permisos: pregúntale a Felipe o a
Verónica.

## Manual de Felipe (quien arma preguntas y tableros)

**Quién eres y qué vas a lograr:** conviertes los datos de la empresa en respuestas que el resto puede abrir solo.

*Para armar un tablero nuevo:*
1. **Acuerdas con quien lo pidió** qué quiere ver y cómo se calcula (5.2, el cuidado con los números).
2. **Creas las preguntas** con el editor visual (5.1, 5.2), eliges el gráfico (5.3) y **las guardas** en la
   colección del área (5.4).
3. **Comparas** cada número con un período conocido del sistema de ventas.
4. **Creas el tablero** y le pones las preguntas (6.1).
5. **Agregas filtros** y los conectas a cada tarjeta (6.2).
6. **Ordenas** con títulos y textos que expliquen cada indicador (6.3).
7. **Avisas** a quienes lo van a usar y revisas con Verónica que su grupo vea la colección (9.6).

*Cada semana:*
8. **Corriges** preguntas cuando cambia algo; si la pregunta está en varios tableros, guardas como nueva (5.5).
9. **Ordenas** colecciones y vacías lo que sobra (7.1, 7.3).
10. **Creas alertas** para lo que no debería pasar (4.2).

*Lo que conviene recordar:* un filtro no es un permiso; ocultar una columna no la protege; antes de enviar una
pregunta a la papelera, mira si tiene alertas.

## Manual de Verónica (administradora de la pyme)

**Quién eres y qué vas a lograr:** decides qué datos de tu empresa se pueden mirar y quién los mira, y respondes
por eso.

*Al comenzar (una vez):*
1. **Activas Analítica** desde el panel de Hefesto **[según diseño, aún no construido]**. Solo en el plan más
   alto. Precio: **[precio por definir]**.
2. **Preparas la base**: usuario de solo lectura, solo las tablas necesarias, sin columnas personales que no hagan
   falta (9.1, «antes de empezar»).
3. **Conectas la base** (9.1) y quitas la base de ejemplo.
4. **Creas los grupos** (9.4) y dejas «Todos los usuarios» con «Crear consultas» en «No» (9.5).
5. **Creas las colecciones** por área y defines quién ve cada una (7.1, 9.6).
6. **Invitas** al equipo (9.3).
7. **Decides** si habrá enlaces públicos. Si no se necesitan, quedan apagados (Parte 8).

*Cada mes:*
8. **Revisas** la lista de personas y desactivas a quien ya no corresponde (9.8).
9. **Revisas** los enlaces públicos activos (8.3) y las suscripciones de los tableros con datos sensibles (4.1).

*Cuando ocurra:*
10. **Restableces** una contraseña (9.7).
11. **Respondes** a quien pide ver sus datos (9.9) o que borren su cuenta (9.10).
12. **Pides a Hefesto** lo que no puedes hacer tú (9.11).

*Lo que conviene recordar:* conectar una base es mostrarla; los datos de esa base son tuyos y tu responsabilidad;
una cuenta no se borra, se desactiva.

---

# Cómo usar esto

## Para los manuales

- Uno por persona, ordenado como su día real (los tres de arriba). Cada uno abre con «quién eres y qué vas a
  lograr».
- El manual de Camila es además la hoja de ayuda que la pyme le entrega a quien solo consulta.
- Antes de publicar cualquier manual: instalar el servicio de prueba con una base ficticia, recorrer cada tarea y
  reemplazar las marcas [sin verificar] por el texto real de la pantalla. Varias etiquetas del producto están en
  inglés o a medio traducir; hay que copiarlas como salen.
- Antes de publicar la Parte 9: decidir quién recibe el rol de administrador del producto y reescribir el «Quién»
  de cada tarea.

## Para los guiones

- Video introductorio = el recorrido del caso (ver `guion-video.md`).
- Después, un capítulo por parte; cada tarea es una escena: «Qué es» se narra, «Pasos» se graba, «El sistema
  confirma» cierra.
- Los capítulos por rol se graban entrando con el usuario de ese rol, contra una base ficticia, y con el aspecto
  original del producto.
