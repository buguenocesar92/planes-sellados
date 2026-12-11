# Analítica — Guía de venta

> Documento interno para quien conversa con una pyme. No es material publicitario.
> **Estado:** el servicio aún NO está disponible. Alta en un clic, respaldos, correo de salida, validación de las
> conexiones y el reparto de roles entre la pyme y Hefesto son **[según diseño, aún no construido]**. No ofrecer
> fechas.
> **Nada se probó en vivo:** las funciones descritas salen de la documentación oficial y del archivo de traducción
> del software (versión 0.65.7), no de una instalación en uso.
> **Precio:** [precio por definir]. No se promete disponibilidad ni niveles de servicio.
> **Solo en el plan más alto de Hefesto:** el producto pide más memoria que los demás servicios.
>
> Analítica funciona con Metabase (edición de código abierto), software libre bajo AGPL-3.0. Código fuente:
> <https://github.com/metabase/metabase>. Hefesto no está afiliado a Metabase. Se menciona así, en texto y sin
> logo en el material de Hefesto. **Dentro del panel la marca del producto sí se ve** (ver sección 8).

## 1. Qué es, en una frase

Un panel donde la pyme mira los datos que ya tiene en su sistema —ventas por semana, por vendedor, por producto—
en tableros que se filtran y se reciben por correo, sin armar la planilla a mano cada vez. Hefesto lo instala y lo
mantiene; los datos siguen en la base de la pyme.

## 2. A quién le sirve (tres perfiles)

**a) Distribuidora o mayorista con vendedores en ruta.** Entre 5 y 30 vendedores, un sistema de ventas o de
pedidos con base de datos propia (hecho a medida, o un sistema de gestión instalado en su servidor). La gerencia
pide cada lunes «las ventas por vendedor» y alguien de administración pasa medio día armándolas en una planilla.

**b) Comercio con varios locales o con tienda en línea propia.** Dos a diez locales, o una tienda en línea
instalada por ellos mismos, con su base de datos. Quieren comparar locales, ver qué productos se mueven y saber
qué días se vende menos.

**c) Empresa de servicios con sistema propio.** Un taller, una clínica veterinaria, una empresa de mantención o
un centro de capacitación que registra atenciones u órdenes de trabajo en un sistema que controlan. Quieren ver
carga por semana, tiempos y pendientes.

Común a los tres: **tienen una base de datos a la que se puede dar acceso de lectura**, y a alguien —aunque sea
medio día a la semana— que entiende qué significa cada tabla.

**A quién no le sirve:**
- A quien lleva todo en planillas sueltas, o en un sistema en la nube que no entrega acceso a su base de datos.
- A quien no tiene a nadie que conozca sus datos (salvo que contrate aparte el armado de tableros).
- A quien necesita que cada persona vea solo sus propias filas (cada vendedor lo suyo, cada cliente lo suyo).
- A quien no está en el plan más alto.

## 3. El dolor que resuelve

- **«El informe del lunes lo arma una persona, a mano, todas las semanas.»** Una vez armado el tablero, se abre
  solo y con los datos del momento.
- **«Cada uno tiene su planilla y los números no coinciden.»** La pregunta se define una vez y todos miran la
  misma.
- **«Para saber algo distinto tengo que pedírselo al que hizo el sistema.»** Quien conoce los datos arma
  preguntas nuevas eligiendo opciones, sin programar.
- **«Me entero tarde.»** El tablero llega por correo a la hora que se elija, y una alerta avisa cuando pasa algo
  que no debería.
- **«Los informes de mi sistema son fijos.»** Aquí se filtran por período, vendedor o categoría.
- **«No quiero instalar ni mantener nada.»** De eso se ocupa Hefesto.

Lo que **no** resuelve: datos mal registrados en el origen. Si el sistema de ventas tiene errores, el tablero los
muestra con buena presentación.

## 4. Cinco preguntas para detectar la necesidad

1. Cuando la gerencia quiere saber cómo va el mes, ¿quién arma ese informe, con qué y cuánto se demora?
2. ¿Dónde quedan registradas sus ventas (o atenciones, o pedidos)? ¿Ese sistema tiene una base de datos a la que
   ustedes o su proveedor puedan dar acceso de lectura?
3. ¿Quién en la empresa sabe qué significa cada dato: qué es una venta válida, cómo se registran las
   devoluciones?
4. ¿Qué tres números mirarían todos los lunes si los tuvieran a mano?
5. ¿Quiénes deberían verlos, y hay algo que algunos **no** deberían ver?

Cómo leer las respuestas:
- Si la 2 es «no sé» o «está en la nube y no nos dan acceso»: **hoy no hay venta.** Primero hay que averiguar si
  el proveedor del sistema entrega acceso a la base.
- Si la 3 es «nadie»: el servicio solo no basta; hay que hablar del armado de tableros como trabajo aparte
  [precio por definir].
- Si la 5 es «cada vendedor solo lo suyo»: decir de inmediato que eso no lo hace (sección 8).

## 5. Demostración de cinco minutos

Requiere una instalación de demostración conectada a una **base ficticia** (pyme «Distribuidora El Maitén», cinco
vendedores inventados; el kit trae un conjunto de ventas de ejemplo para cargar en una base de pruebas).
**Hoy no existe; es el guion para cuando exista.**

| Minuto | Qué mostrar | Qué decir |
|---|---|---|
| 0:00–0:45 | Ingresar como Camila. Abrir «Colecciones» → «Nuestros análisis» → «Ventas» → tablero «Ventas semanales». | «Esto es lo que ve la jefa de ventas el lunes. Nadie le armó una planilla: está leyendo la base del sistema de ventas en este momento.» |
| 0:45–1:45 | Filtro de fecha: «30 días anteriores». Filtro de vendedor: elegir uno, luego otro. | «Filtra ella misma. Lo que elige no cambia el tablero de los demás.» |
| 1:45–2:15 | En un gráfico, menú «…» → «Descargar resultados» → `.xlsx`. Abrir el archivo. | «Si necesita la planilla para la reunión, se la lleva. Ojo: ese archivo ya salió del sistema.» |
| 2:15–3:45 | Ingresar como Felipe. «Nuevo» → «Pregunta». «Elige tus datos iniciales»: ventas. «Resumir»: «Suma de ...» monto. Agrupar por semana y por vendedor. «Visualizar». «Guardar». | «Así se arma una pregunta nueva: eligiendo, sin programar. Quien la arma tiene que conocer los datos.» |
| 3:45–4:30 | Tablero → menú «…» → «Suscripciones» → «Envíalo por email» → «Semanal», lunes en la mañana. | «Y si no quiere acordarse de entrar, le llega por correo.» [Requiere correo de salida: según diseño, aún no construido] |
| 4:30–5:00 | «Admin» → «Permisos»: grupos «Ventas» y «Analistas». Colección «Gerencia» sin acceso para «Ventas». | «Quién ve qué se decide por carpetas. No por filas: eso no lo hace, y se lo explico ahora.» |

Cierre de la demostración: decir lo que no hace (sección 8) antes de que lo pregunten, empezando por la base de
datos, la marca visible y los permisos por fila.

## 6. Objeciones y respuestas honestas

**«Yo ya tengo esto en una planilla.»**
Si la planilla la arma alguien en diez minutos y nadie discute los números, no necesita esto. Sirve cuando el
informe se repite, lo miran varias personas y armarlo cuesta horas.

**«Ya uso Power BI / Looker Studio.»**
Si le funciona, no hay razón urgente para cambiar. Esas herramientas tienen más tipos de conexión, más diseño y
mucha más gente que las sabe usar. Analítica conviene si quiere una instalación dedicada a su empresa, soporte en
español y el mismo proveedor que sus otros servicios de Hefesto. No se afirma que sea más barato: el precio está
[precio por definir].

**«Mis datos están en un sistema en la nube.»**
Depende de si ese sistema da acceso de lectura a su base de datos. Si solo ofrece descargar planillas o una
conexión para programadores, Analítica no se conecta a eso. Hay que preguntarle al proveedor antes de seguir.

**«¿Tengo que abrir mi base de datos a internet?»**
Hay que permitir que el servicio de Hefesto llegue a ella por una conexión cifrada, con un usuario que solo lee y
solo lo necesario. Es una decisión de seguridad de la pyme y conviene tomarla con quien administra esa base. Si
la respuesta es «no podemos abrir nada», no hay servicio.

**«¿Hefesto va a ver mis ventas?»**
Hefesto opera el servicio y no entra a mirar los datos del negocio. Pero hay que ser precisos: el producto tiene
un rol de administrador que puede ver todo, y está por definir si ese rol lo tiene la pyme, Hefesto o ambos
[según diseño, aún no construido]. Además, el servicio guarda las credenciales de la conexión. La respuesta
honesta es: quien tenga el rol de administrador puede ver los datos, y el contrato dice para qué se puede usar
ese acceso.

**«¿Cada vendedor puede ver solo sus ventas?»**
No dentro de un mismo tablero. Los permisos por fila son una función de pago del producto y no se ofrecen. Lo que
sí se puede: una carpeta por vendedor con preguntas hechas solo para él, mantenidas a mano. Con cinco vendedores
es molesto; con treinta, no es viable.

**«¿Puedo entrar con mi cuenta Hefesto?»**
No. El ingreso único es de pago en el producto. Analítica tiene su propio usuario y contraseña.

**«¿Tiene verificación en dos pasos?»**
No en la edición libre. La cuenta se protege solo con la contraseña.

**«¿Puede llevar mi logo y mis colores?»**
No. El panel, los correos, los PDF y lo que se incruste en una página muestran la marca del producto. Cambiarlo
es de pago y Hefesto no modifica el software.

**«Un empleado se fue. ¿Borran su cuenta?»**
La cuenta se desactiva: ya no puede entrar. El producto no la borra. Si esa persona pide el borrado de sus datos,
hay un procedimiento manual (retirar sus suscripciones, reemplazar su nombre y correo, desactivar) y, para el
resto, una intervención de Hefesto [según diseño, aún no construido]. Se le dice a la pyme antes de contratar.

**«¿Es en tiempo real?»**
Cada vez que alguien abre un tablero, se consulta la base. Un tablero en pantalla se puede actualizar solo, como
mínimo cada minuto. No se anuncia «tiempo real»: depende de cuándo se registran los datos en el origen y de
cuánto demore su base en responder.

**«¿Va a poner lento mi sistema de ventas?»**
Puede. Las consultas de los tableros corren sobre su base. Tableros pesados que se actualizan muy seguido la
cargan. Lo recomendable es conectarse a una copia de lectura si la tienen, y cuidar el diseño de los tableros.

**«¿Quién arma los tableros?»**
El servicio entrega el panel funcionando. Los tableros los arma la pyme, o se contrata el armado aparte
[precio por definir]. No vienen tableros listos.

**«¿Por qué solo en el plan más alto?»**
Porque el producto necesita bastante más memoria que los demás servicios para funcionar bien, y eso tiene un
costo.

**«¿Por qué pagar si el software es gratis?»**
El software es libre; lo que se paga es que alguien lo instale, lo actualice, lo respalde y responda cuando
falla. Quien tenga a alguien que haga eso puede instalarlo por su cuenta, y está bien.

**«¿Y si después me quiero ir?»**
Sus datos nunca salieron de su base. Lo que no se lleva tal cual son las preguntas y los tableros: en otra
herramienta hay que rehacerlos. Al ser software libre, también puede seguir usándolo instalado por su cuenta. La
exportación al retirarse es [según diseño, aún no construido].

## 7. Lo que hay que decir antes de vender

- **Los datos de la base conectada son responsabilidad de la pyme.** Hefesto trata, como encargado, los datos de
  las cuentas del panel.
- **Conectar una base expone sus datos** a quien tenga permisos en el panel. Hay que conectarla con un usuario de
  solo lectura y limitado.
- **Una cuenta solo se desactiva.** El borrado a pedido de una persona es un procedimiento manual con límites
  declarados.
- **Un enlace público es público:** sin contraseña y sin vencimiento. Parten apagados.
- **Las suscripciones por correo pueden enviar datos a cualquier dirección.** No se puede limitar a los correos de
  la empresa.
- La pyme acepta un contrato de encargo de tratamiento de datos antes de activar el servicio [según diseño, aún no
  construido].

## 8. Qué NO hace (limitaciones reales)

- **No funciona sin una base de datos de la pyme a la que conectarse.** No trae datos propios. No lee planillas
  sueltas ni sistemas que no dan acceso a su base.
- **No tiene ingreso único.** No se entra con la cuenta Hefesto: usuario y contraseña propios.
- **No borra cuentas, solo las desactiva.**
- **Pide más memoria** que los demás servicios: por eso va **solo en el plan más alto**, y con capacidad
  confirmada.
- **No tiene segundo paso de seguridad** al ingresar (es de pago en el producto).
- **No tiene permisos por fila ni por columna.** No se puede bloquear una tabla a un grupo, ni impedir las
  descargas a quien puede ver.
- **No tiene roles intermedios.** O se es administrador, con poder sobre todo, o no se administra nada. Por eso
  está sin decidir qué puede tocar la pyme y qué opera Hefesto.
- **No permite cambiar la marca.** Panel, correos, PDF, imágenes e incrustaciones muestran la marca del producto.
- **No registra quién vio qué.** El registro de uso es de pago.
- **No limita los destinatarios** de las suscripciones a dominios aprobados.
- **No trae tableros listos** ni indicadores precalculados.
- **No corrige ni valida los datos.** Un gráfico no prueba que el número esté bien.
- **No guarda historia que el sistema de origen no guarde.** Si el origen borra, el tablero ya no lo muestra.
- **No respalda la base del negocio.** El respaldo del servicio cubre la configuración del panel [según diseño,
  aún no construido].
- **No incluye funciones de inteligencia artificial**, ni carga de planillas, ni escritura sobre la base de la
  pyme.
- **No incluye incrustar el panel completo** en el sitio de la pyme con ingreso de sus clientes.
- **No incluye dominio propio** en la primera etapa.
- **Sin correo de salida no hay invitaciones, suscripciones ni alertas por correo**, y ese correo aún no está
  definido [según diseño, aún no construido].

## 9. Contra qué se compara

| Alternativa | Dónde gana la alternativa | Dónde gana Analítica |
|---|---|---|
| Planillas armadas a mano | No cuesta nada, todos saben usarlas, sirven sin base de datos | El informe no se rehace cada semana; todos miran la misma definición |
| Informes del propio sistema de ventas | Ya están, no hay que conectar nada | Preguntas nuevas sin pedirle cambios al proveedor; filtros; envío por correo |
| Power BI | Más conexiones (planillas incluidas), más diseño, permisos por fila, mucha gente formada | Instalación dedicada, soporte local en español, software libre sin atarse a un proveedor |
| Looker Studio | Sin costo de entrada, se conecta fácil a planillas y servicios de Google | Los datos se leen directo de la base de la pyme; permisos por carpetas; instalación propia |
| El mismo software en la nube de su fabricante | Trae las funciones de pago (ingreso único, permisos por fila, marca propia), y lo opera quien lo hace | Soporte local; un solo proveedor para los servicios de Hefesto |
| Instalar el mismo software por cuenta propia | No paga el servicio | No hay que mantener servidor, actualizaciones ni respaldos |
| Encargar informes a medida a un programador | Hace exactamente lo que se le pida, también permisos por fila | Cambios sin programar; no depende de una persona |

No se afirma que Analítica sea más barata que ninguna de estas opciones: el precio está **[precio por definir]**.

## 10. Antes de ofrecerlo: lista de comprobación interna

- [ ] Decidido quién recibe el rol de administrador del producto, y escrito qué puede tocar la pyme.
- [ ] Definido cómo se valida la dirección de una base antes de conectarla, y cerrada la salida de red del
      servicio hacia direcciones internas de Hefesto.
- [ ] Instalación de demostración con base ficticia.
- [ ] Recorrido completo probado: conectar, invitar, permisos, pregunta, tablero, filtro, descarga, suscripción,
      alerta, enlace público, desactivar una cuenta.
- [ ] Procedimiento de acceso y de borrado de una cuenta, ensayado, con la parte manual de Hefesto.
- [ ] Correo de salida definido y probado.
- [ ] Enlaces públicos, cargas de planillas y acciones sobre la base: apagados por omisión y comprobado.
- [ ] Memoria real medida en una instalación con uso.
- [ ] Respaldo con restauración probada.
- [ ] Decidido con el abogado cómo se presenta la marca visible del producto dentro del panel.
- [ ] Precio definido.
- [ ] Textos marcados [sin verificar] en el manual, confirmados en pantalla.
