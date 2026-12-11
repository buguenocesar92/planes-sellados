# Analítica — Guion de video (explainer)

> **Notas de producción, antes de grabar**
> - **Nada se probó en vivo.** Los textos de pantalla salen del archivo oficial de traducción al español de
>   Metabase 0.65.7 y de su documentación oficial. Antes de grabar hay que recorrer cada escena en una instalación
>   de prueba y corregir lo marcado **[sin verificar]**. El producto mezcla español e inglés («Dashboard»,
>   «Admin»): se graba como sale.
> - El servicio aún no está disponible. Las escenas que muestran el alta en un clic, los respaldos o el correo de
>   salida están marcadas **[según diseño, aún no construido]** y no se pueden grabar todavía.
> - Solo datos ficticios: pyme «Distribuidora El Maitén», correos `@ejemplo.cl`, vendedores y ventas inventados,
>   en una base de pruebas.
> - Marca en las cartas de título y cierre: Hefesto y el nombre «Analítica». El software se menciona solo en
>   texto, sin logo: «Funciona con Metabase (edición de código abierto), software libre bajo AGPL-3.0 ·
>   github.com/metabase/metabase · Hefesto no está afiliado a Metabase».
> - **Las capturas del panel muestran la marca del producto** (logo en el panel, marca en correos y PDF). No se
>   retoca ni se tapa en edición.
> - No se muestran funciones de pago del producto. Si en pantalla aparece una invitación a contratar un plan
>   superior, no se pulsa y se recorta el plano si distrae; no se oculta que existe.
> - Sin precios en el video. Si hace falta una carta de precio: «[precio por definir]».
> - Subtítulos siempre. Cada personaje aparece con rótulo de foto, nombre y rol en texto.

## Elenco

| Personaje | Rol | Retrato |
|---|---|---|
| **Camila Rojas** | Jefa de ventas; consulta los tableros | `demo/assets/camila.png` |
| **Felipe Araya** | Encargado de administración; arma preguntas y tableros | `demo/assets/felipe.png` |
| **Verónica Soto** | Dueña y administradora de la pyme | `demo/assets/veronica.png` |
| **Tomás Rivas** | Operación de Hefesto | `demo/assets/tomas.png` |

Retratos generados una sola vez, ficticios, fondo neutro, tipo carnet. Se reutilizan en todos los capítulos. El
de Tomás es el mismo de los demás servicios.

---

# Video introductorio (duración estimada: 5 min 30 s)

## Escena 1 · Apertura (0:00–0:15)

- **Narración:** «Te damos la bienvenida a Analítica, el servicio de Hefesto para mirar los datos de tu negocio
  sin armar una planilla cada semana.»
- **Se ve:** carta de apertura con la marca Hefesto y el nombre del servicio.
- **Texto en pantalla:** «Analítica · un servicio de Hefesto».

## Escena 2 · Agenda (0:15–0:30)

- **Narración:** «En cinco minutos vas a ver cómo se abre y se filtra un tablero, cómo se arma una pregunta, cómo
  te llega por correo y qué hay que cuidar con los datos.»
- **Se ve:** cuatro tarjetas que aparecen una a una.
- **Texto en pantalla:** «1 · Consultar · 2 · Preguntar · 3 · Recibir · 4 · Cuidar los datos».

## Escena 3 · El elenco (0:30–0:55)

- **Narración:** «Te vas a cruzar con cuatro personas de la Distribuidora El Maitén. Camila, jefa de ventas, que
  consulta. Felipe, que arma las preguntas y los tableros. Verónica, la dueña, que decide quién ve qué. Y Tomás,
  de Hefesto, que mantiene el servicio funcionando.»
- **Se ve:** los cuatro retratos, uno por vez, con nombre y rol.
- **Texto en pantalla:** «Camila · consulta» · «Felipe · arma tableros» · «Verónica · administradora» ·
  «Tomás · operación de Hefesto».

## Escena 4 · De dónde salen los datos (0:55–1:20)

- **Narración:** «Antes de empezar, algo importante. Analítica no guarda tus ventas: se conecta a la base de datos
  que tu sistema ya tiene, y la lee. Si tu negocio no tiene una base a la que conectarse, este servicio no es
  para ti.»
- **Se ve:** carta ilustrada, sin capturas: a la izquierda «Tu sistema de ventas», a la derecha «Analítica», y
  una flecha de un solo sentido que dice «solo lectura».
- **Texto en pantalla:** «Tus datos siguen en tu base · Analítica solo los lee».

## Escena 5 · Camila abre el tablero (1:20–1:55)

- **Narración:** «Es lunes. Camila entra con su correo y su contraseña, abre la colección Ventas y el tablero de
  ventas semanales. Nadie le preparó nada esta mañana: lo que ve se está leyendo ahora.»
- **Se ve:** pantalla de ingreso; clic en «Iniciar sesión». Barra izquierda: «Colecciones» → «Nuestros análisis» →
  «Ventas». El tablero carga sus gráficos.
- **Texto en pantalla:** «Iniciar sesión» · «Nuestros análisis» · título del tablero «Ventas semanales».
- **Rótulo:** Camila Rojas · consulta.

## Escena 6 · Camila filtra y descarga (1:55–2:35)

- **Narración:** «Quiere ver el último mes y mirar a un vendedor por vez. Elige el período, elige el vendedor, y
  los gráficos se recalculan. Lo que ella filtra no cambia el tablero de nadie más. Y si necesita la tabla para la
  reunión, se la descarga.»
- **Se ve:** filtro de fecha → «30 días anteriores»; filtro de vendedor → uno, luego otro. Acercamiento al gráfico
  que cambia. Menú «…» de una tarjeta → «Descargar resultados» → `.xlsx`. La planilla abierta.
- **Texto en pantalla:** «30 días anteriores» · «Descargar resultados».
- **Anotación:** «Un archivo descargado ya no tiene permisos: cuídalo».

## Escena 7 · Felipe arma una pregunta (2:35–3:25)

- **Narración:** «¿Y quién hizo ese tablero? Felipe. Para una pregunta nueva pulsa Nuevo, Pregunta, y elige la
  tabla de ventas. Pide la suma del monto, la agrupa por semana y por vendedor, y pulsa Visualizar. No escribió
  código: eligió opciones. Eso sí, tiene que conocer bien sus datos.»
- **Se ve:** «Nuevo» → «Pregunta». «Elige tus datos iniciales». «Resumir» → «Suma de ...». «Elige una columna
  para agrupar por». Botón «Visualizar». El gráfico de líneas aparece. «Guardar» → «¿Dónde quieres guardar esto?»
  → colección «Ventas».
- **Texto en pantalla:** «Elige tus datos iniciales» · «Resumir» · «Visualizar» · «¿Dónde quieres guardar esto?».
- **Rótulo:** Felipe Araya · arma preguntas y tableros.
- **Anotación:** «Un gráfico no prueba que el número esté bien: compáralo con tu sistema».

## Escena 8 · Felipe la suma al tablero (3:25–3:50)

- **Narración:** «Después la agrega al tablero y le conecta los filtros de fecha y de vendedor, para que Camila
  pueda usarlos.»
- **Se ve:** tablero en modo edición; «Añadir un gráfico»; ícono de filtro → «Selector de fecha»; conexión del
  filtro a la tarjeta; «Guardar».
- **Texto en pantalla:** «Estás editando este dashboard.» · «Añadir un filtro o parámetro» · «Tu Dashboard se
  guardó».

## Escena 9 · Llega por correo (3:50–4:15)

- **Narración:** «Camila no quiere acordarse de entrar. Se suscribe, y cada lunes en la mañana el tablero le llega
  por correo. Felipe, por su parte, deja una alerta: si un día no se registran ventas, le avisa.»
- **Se ve:** menú «…» → «Suscripciones» → «Envíalo por email» → «Semanal». Corte al correo recibido. Luego, en una
  pregunta, «Crear una alerta».
- **Texto en pantalla:** «Configurar una suscripción al dashboard» · «Envíalo por email» · «Crear una alerta» ·
  «Tu alerta ya está lista.»
- **Anotación:** «Quien recibe el correo ve los datos de quien creó la suscripción». Escena **[según diseño, aún
  no construido]**: depende del correo de salida.

## Escena 10 · Verónica decide quién ve qué (4:15–4:45)

- **Narración:** «Nada de esto es para todos. Verónica arma grupos y decide qué colección ve cada uno: Ventas la
  ve el equipo de ventas; Gerencia, solo ella. Los permisos son por carpetas, no por filas: dentro de un tablero,
  todos los que entran ven lo mismo.»
- **Se ve:** «Admin» → «Personas» → «Grupos». Luego la colección «Gerencia» → «Editar permisos»: «Ventas» → «Sin
  acceso».
- **Texto en pantalla:** «Administrar · Ver · Sin acceso».
- **Rótulo:** Verónica Soto · administradora.

## Escena 11 · Cuidar los datos (4:45–5:10)

- **Narración:** «Dos cosas que conviene saber desde el primer día. Los datos de la base que conectas son tuyos y
  tu responsabilidad: conectarla es mostrarla a quien tenga permiso. Y cuando alguien deja la empresa, su cuenta
  se desactiva: el sistema no la borra, y hay un procedimiento para responderle si lo pide.»
- **Se ve:** «Admin» → «Personas» → menú «…» → «Desactivar usuario» y la pregunta de confirmación.
- **Texto en pantalla:** «¿Desactivar {nombre}?» · «{nombre} ya no podrá iniciar sesión.»
- **Anotación:** «Una cuenta se desactiva, no se borra».

## Escena 12 · Lo que hace Hefesto (5:10–5:20)

- **Narración:** «Mientras tanto, Tomás y el equipo de Hefesto se ocupan de lo que no se ve: la instalación y las
  actualizaciones. No arman tus tableros ni miran tus ventas.»
- **Se ve:** carta ilustrada, sin capturas de pantalla.
- **Texto en pantalla:** «Instalación · Actualizaciones · Respaldos [según diseño, aún no construido]».
- **Rótulo:** Tomás Rivas · operación de Hefesto.

## Escena 13 · Cierre (5:20–5:30)

- **Narración:** «Eso es Analítica: tus datos, en tableros que se abren solos. En los capítulos siguientes vemos
  cada parte con calma.»
- **Se ve:** carta de cierre con los cuatro puntos de la agenda marcados.
- **Texto en pantalla:** «Necesita una base de datos tuya a la que conectarse · Ingreso con usuario y contraseña
  propios» y, en letra menor: «Funciona con Metabase (edición de código abierto), software libre bajo AGPL-3.0 ·
  github.com/metabase/metabase · Hefesto no está afiliado a Metabase».

---

# Capítulos por rol

Cada capítulo abre con su carta de título, presenta al personaje con rótulo y cierra con un resumen de una línea.
La referencia entre paréntesis es la tarea del catálogo en `manual-usuario.md`.

## Para quien consulta (Camila)

| Capítulo | Carta de título | Escenas | Cierre en pantalla |
|---|---|---|---|
| 1 | «Capítulo 1 · Entrar» | Ingresar (1.1), recuperar la contraseña (1.2), perfil e historial de ingresos (1.3, 1.4) | «Has actualizado tu contraseña.» |
| 2 | «Capítulo 2 · Abrir y filtrar un tablero» | Encontrarlo (2.1), leerlo (2.2), filtrar y restablecer (2.3), pantalla completa (2.5) | «Restablecer todos los filtros» |
| 3 | «Capítulo 3 · Llevarte los datos» | Descargar resultados (3.1), PDF del tablero (3.2), qué contiene cada archivo | «Descargar resultados» |
| 4 | «Capítulo 4 · Que te llegue por correo» | Suscribirse (4.1), darse de baja (4.3) [según diseño, aún no construido] | «Enviar email ahora» |

## Para quien arma preguntas y tableros (Felipe)

| Capítulo | Carta de título | Escenas | Cierre en pantalla |
|---|---|---|---|
| 5 | «Capítulo 5 · Tu primera pregunta» | Crear (5.1), filtrar, resumir y agrupar (5.2), vista previa | «Visualizar» |
| 6 | «Capítulo 6 · El gráfico y el guardado» | Elegir visualización (5.3), guardar (5.4), comparar con el sistema de origen | «¿Dónde quieres guardar esto?» |
| 7 | «Capítulo 7 · Cambiar sin romper» | Reemplazar o guardar como nueva (5.5), historial y «Revertir» | «¿Reemplazar o guardar como nuevo?» |
| 8 | «Capítulo 8 · Armar un tablero» | Crear y agregar preguntas (6.1), textos y pestañas (6.3), duplicar (6.4) | «Tu Dashboard se guardó» |
| 9 | «Capítulo 9 · Filtros que funcionan» | Agregar, conectar, valor predeterminado (6.2); por qué un filtro no es un permiso | «Añadir un filtro o parámetro» |
| 10 | «Capítulo 10 · Ordenar la casa» | Colecciones (7.1), colección personal (7.2), papelera (7.3) | «Enviar a la papelera» → «Restaurar» |
| 11 | «Capítulo 11 · Alertas» | Crear una alerta (4.2), probarla, qué pasa si se borra la pregunta [según diseño, aún no construido] | «Tu alerta ya está lista.» |

## Para la administradora de la pyme (Verónica)

Los capítulos 12 a 16 muestran tareas que exigen el rol de administrador del producto. Está sin decidir si la pyme
recibe ese rol **[según diseño, aún no construido]**: el reparto final cambia quién aparece en pantalla.

| Capítulo | Carta de título | Escenas | Cierre en pantalla |
|---|---|---|---|
| 12 | «Capítulo 12 · Activar Analítica» | Alta desde el panel de Hefesto [según diseño, aún no construido] | «[según diseño, aún no construido]» |
| 13 | «Capítulo 13 · Conectar tu base» | Preparar el usuario de solo lectura, conectar (9.1), sincronizar y quitar (9.2) | «Añadir una base de datos» → «Guardar cambios» |
| 14 | «Capítulo 14 · Personas y grupos» | Invitar (9.3), grupos (9.4), restablecer contraseña (9.7) | «Hemos enviado una invitación a … con instrucciones para establecer su contraseña.» |
| 15 | «Capítulo 15 · Quién ve qué» | «Crear consultas» (9.5), permisos de colección (9.6), lo que la edición libre no hace | «Administrar · Ver · Sin acceso» |
| 16 | «Capítulo 16 · Mostrar hacia afuera» | Enlace público (8.1), incrustar (8.2), retirar y revisar (8.3) | «Cualquiera puede ver esto si le das el enlace.» |
| 17 | «Capítulo 17 · Cuando alguien se va o pregunta por sus datos» | Desactivar (9.8), responder el acceso (9.9), responder el borrado (9.10) | «… ya no podrá iniciar sesión.» |

## Capítulos transversales

| Capítulo | Carta de título | Escenas |
|---|---|---|
| 18 | «Capítulo 18 · Qué pasa si…» | Seis casos del manual: a Camila le falta un gráfico, cada vendedor quiere ver solo lo suyo, cambié una pregunta y se rompió otro tablero, la base está apagada, se filtró un enlace público, los números no coinciden |
| 19 | «Capítulo 19 · Lo que Analítica no hace» | Carta ilustrada, sin capturas: sin base no hay servicio, sin ingreso con cuenta Hefesto, sin segundo paso, sin permisos por fila, sin marca propia, las cuentas solo se desactivan |

---

# Pendientes para poder grabar

1. Instalación de prueba conectada a una base ficticia de ventas, con los cuatro usuarios del elenco y los grupos
   «Analistas» y «Ventas».
2. Decidir quién recibe el rol de administrador del producto; de eso depende quién protagoniza los capítulos 13 a
   17.
3. Correo de salida funcionando: sin él no se graban las escenas 9 del introductorio ni los capítulos 4 y 11.
4. Confirmar en pantalla los textos marcados [sin verificar] en el manual: etiqueta del botón de compartir, de la
   cuenta propia, de la frecuencia «cada hora», de las opciones de alerta por meta, de la agrupación por semana,
   del botón para crear grupos y del que entrega el código de incrustación; y los avisos al guardar una pregunta,
   una suscripción, unos permisos y una conexión.
5. Generar los retratos de Camila, Felipe y Verónica y guardarlos en `demo/assets/` (el de Tomás ya está definido
   en los demás servicios).
6. El capítulo 12 espera a que exista el alta en un clic.
