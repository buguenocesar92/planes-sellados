# Guion del video final · novedades de la venta de puestos de ferias (Graneros)

> Generado por `demo/generar-guion.mjs` desde los guiones de `demo/guiones/` (no editar a mano: se edita el guion y se regenera).
> Duración estimada: **~14:40 min** (1810 palabras de locución a ~150 ppm = ~12:04 de voz, más 2 s de pausa por paso).
> Elenco ficticio: Marta Olivares (administradora), Tomás Rivera (superadmin), Nicolás Sepúlveda (administrador sin «Gestión de Ferias»), Paula Fuentes (vendedora), Rodrigo Valdés (alcalde), Carlos Mena y Rosa Aguirre (vecinos). Datos 100 % sintéticos (RUT 99.xxx.xxx, correos `@ejemplo.invalid`).
> Voz: Kokoro `ef_dora` (respaldo Piper). Subtítulos quemados. Salida 1920×1080.
> Se graba contra `origin/main` (modo `final` de `demo/regrabar.sh`; ver `demo/README.md`).

## Índice por escena y rol

| # | Escena | Rol(es) | Duración | En pantalla |
|---|---|---|---|---|
| 01 | Bienvenida | Locución | 0:35 | láminas |
| 02 | Sesiones seguras | Vendedora, Superadmin | 0:39 | UI real + lámina |
| 03 | Ferias activas e inactivas | Administradora | 0:46 | UI real |
| 04 | La matriz de precios | Superadmin | 1:03 | UI real |
| 05 | La matriz final de 3 columnas | Superadmin | 1:00 | UI real |
| 06 | La agenda de pago | Superadmin | 0:39 | UI real |
| 07 | Equivalencias y sectores | Superadmin | 0:48 | UI real (guardar: Blaze) |
| 08 | Plantillas de feria | Administradora | 0:33 | lámina; UI real con `blaze` |
| 09 | Inscripción solo para forasteros | Ciudadano de Rengo, Ciudadana de Graneros | 0:51 | UI real (envío: lámina sin API) |
| 10 | Formularios sin feria | Superadmin | 1:04 | UI real (crear y vincular: lámina sin API) |
| 11 | Inscritos y asignación | Administradora | 0:41 | UI real (API simulada) + lámina |
| 11b | Citas de pago | Administradora | 1:14 | UI real (API simulada) + lámina |
| 12 | La venta en terreno | Vendedora | 0:54 | UI real |
| 13 | Venta validada en el servidor | Locución | 0:22 | lámina |
| 14 | Permisos granulares | Superadmin, Administrador sin gestión de ferias | 1:02 | UI real + lámina |
| 15 | Reportes y exportación | Administradora | 0:35 | UI real |
| 16 | La bitácora | Alcalde, Superadmin | 0:39 | UI real (búsqueda: Blaze) |
| 17 | Segundo factor: app autenticadora o SMS | Administradora | 0:58 | UI real (elegir método) + lámina (QR y código) |
| 18 | Cierre | Locución | 0:16 | láminas |

**Qué es real y qué es lámina.** «UI real» se graba sobre la app compilada de `origin/main`, contra emuladores locales con el seed sintético. El modo `final` levanta además las Cloud Functions emuladas: plantillas de feria, equivalencias y sectores, bitácora con búsqueda y venta validada en el servidor se graban con UI real. **No** levanta la API de ferias (Laravel): «Inscritos y asignación» (11) y «Citas de pago» (11b) usan la UI real con esa API SIMULADA (respuestas ficticias coherentes con el seed, interceptadas en el navegador de la grabación con `page.route`, modo sanctum forzado en memoria; la build no se toca). Siguen en lámina el envío del formulario público, la pantalla «Formularios», reasignar una cita y los correos (comprobante con la cita). El segundo factor por app autenticadora también es lámina en el QR y el código, porque el emulador de Auth no soporta TOTP; elegir el método sí se graba real contra un segundo front compilado con el segundo factor obligatorio (`DEMO_MFA=1`). El SMS no se envía. Cada escena detecta lo que falta y cae sola a su lámina: el log de la grabación dice cuáles.

## 01. Bienvenida  ·  ~0:35  ·  Locución

- **Catálogo / tema:** Escenas 1-2
- **En pantalla:** láminas
- **Guion técnico:** `demo/guiones/e01-bienvenida.mjs`
- **Palabras de locución:** 72

1. **Locución** (locucion) — Bienvenida y bienvenido. Este video muestra lo nuevo del sistema de venta de puestos de las ferias de Graneros, rol por rol.
2. **Locución** (locucion) — Seguimos a personas ficticias: Marta administra las ferias, Tomás es el superadmin, Nicolás es administrador con menos permisos, Paula vende en terreno y Rodrigo, el alcalde, solo mira. Carlos y Rosa son dos vecinos. Todos los datos son inventados.
3. **Locución** (locucion) — Veremos ferias, precios, formularios, permisos, reportes, bitácora y venta en terreno.

## 02. Sesiones seguras  ·  ~0:39  ·  Vendedora + Superadmin

- **Catálogo / tema:** 2.1-2.2
- **En pantalla:** UI real + lámina
- **Guion técnico:** `demo/guiones/e02-sesiones.mjs`
- **Palabras de locución:** 78

1. **Vendedora** (paula) — Paula entra con su correo y su contraseña, directo al panel de su feria: un vendedor solo ve la feria que le asignaron.
2. **Vendedora** (paula) — La sesión se cuida sola: tras dos horas sin actividad vuelve al inicio, cada cinco minutos comprueba que la cuenta siga activa, y al cerrar el navegador se cierra.
3. **Superadmin** (tomas) — Ahora Tomás, el superadmin, desactiva la cuenta de Paula con un clic.
4. **Vendedora** (paula) — En el mismo instante, el panel de Paula se cierra: su cuenta fue desactivada.

## 03. Ferias activas e inactivas  ·  ~0:46  ·  Administradora

- **Catálogo / tema:** 3.1-3.2
- **En pantalla:** UI real
- **Guion técnico:** `demo/guiones/e03-ferias.mjs`
- **Palabras de locución:** 85

1. **Administradora** (marta) — Marta abre la gestión de ferias, ahora en dos pestañas: activas, las que operan, e inactivas, las del historial, cada una con su conteo.
2. **Administradora** (marta) — Cada feria lleva su etiqueta, Activa o Desactivada. Desactivar no borra su historial ni sus ventas.
3. **Administradora** (marta) — El buscador encuentra por nombre, ubicación o descripción. Marta escribe «Primavera».
4. **Administradora** (marta) — La lista se reparte en páginas de seis.
5. **Administradora** (marta) — Activa y abierta no son lo mismo: activa, la feria opera; abierta, el formulario recibe inscripciones.
6. **Administradora** (marta) — Si se desactiva la feria, su formulario se cierra solo.

## 04. La matriz de precios  ·  ~1:03  ·  Superadmin

- **Catálogo / tema:** 3.4
- **En pantalla:** UI real
- **Guion técnico:** `demo/guiones/e04-matriz.mjs`
- **Palabras de locución:** 123

1. **Superadmin** (tomas) — Cada feria tiene su matriz de precios, una tabla de reglas sin límite. Tomás abre la de Primavera.
2. **Superadmin** (tomas) — Cada regla combina sector, rango de puestos, par o impar, procedencia y rubro. En la Plaza Principal, los pares del uno al doscientos cuestan noventa mil pesos; los impares, cien mil.
3. **Superadmin** (tomas) — «No aplica» en un criterio es cualquier valor; en el precio, esa combinación no se vende.
4. **Superadmin** (tomas) — Si dos reglas se cruzan, gana la más específica, y si empatan, la de mayor prioridad. Si es ambiguo, el sistema avisa en rojo.
5. **Superadmin** (tomas) — Al quitar la regla, vuelve el aviso verde.
6. **Superadmin** (tomas) — Tomás cancela. Cada cambio de precios guardado crea una versión numerada que nadie puede editar ni borrar.
7. **Superadmin** (tomas) — Allí queda la versión dos, con quién y cuándo.

## 05. La matriz final de 3 columnas  ·  ~1:00  ·  Superadmin

- **Catálogo / tema:** Matriz oficial nov. 2026
- **En pantalla:** UI real
- **Guion técnico:** `demo/guiones/e04b-matriz-final.mjs`
- **Palabras de locución:** 125

1. **Superadmin** (tomas) — La matriz final es la del municipio de noviembre de dos mil veintiséis: tres columnas, La Compañía, Graneros y Público General. Tomás abre una feria borrador con un solo precio.
2. **Superadmin** (tomas) — Pulsa «Cargar matriz oficial». El sistema avisa que reemplaza las reglas del editor y que todavía no guarda nada.
3. **Superadmin** (tomas) — Aparecen el molino, el tranque, los estacionamientos y los ambulantes, con tres precios cada uno: los puestos impares del uno al ciento cincuenta y siete del molino cuestan setenta y cuatro mil, ciento once mil y ciento cuarenta y ocho mil pesos.
4. **Superadmin** (tomas) — Los estacionamientos no se venden al público general: «No aplica». Tomás cancela; al guardar, se crearía una nueva versión de la tarifa.
5. **Superadmin** (tomas) — En el historial queda la versión dos: quién la cargó y cuándo.

## 06. La agenda de pago  ·  ~0:39  ·  Superadmin

- **Catálogo / tema:** 3.5
- **En pantalla:** UI real
- **Guion técnico:** `demo/guiones/e05-agenda.mjs`
- **Palabras de locución:** 78

1. **Superadmin** (tomas) — Para que no lleguen todos el mismo día, la feria tiene agenda de pago. En Primavera: doscientos puestos pagan el ocho de diciembre, y doscientos, el nueve.
2. **Superadmin** (tomas) — Cada bloque tiene fecha y cantidad; los puestos ya asignados a otro bloque aparecen bloqueados.
3. **Superadmin** (tomas) — Si Tomás agrega un bloque de treinta puestos y marca solo uno, el sistema lo dice en texto claro al guardar.
4. **Superadmin** (tomas) — Esa fecha sale en el comprobante como «Pago programado». Tomás cancela: no se guardó nada.

## 07. Equivalencias y sectores  ·  ~0:48  ·  Superadmin

- **Catálogo / tema:** Equivalencias, catálogo de sectores
- **En pantalla:** UI real (guardar: Blaze)
- **Requiere:** Blaze para guardar
- **Guion técnico:** `demo/guiones/e05b-equivalencias-sectores.mjs`
- **Palabras de locución:** 100

1. **Superadmin** (tomas) — Los inscritos de fuera de Graneros llegan como «Otra Comuna». Bajo la matriz, las equivalencias dicen que «Otra Comuna» vale «Público General», y por eso pagan esa tarifa.
2. **Superadmin** (tomas) — Si una procedencia no tiene equivalencia, el sistema avisa. Guardarlas lo hace el servidor, que deja constancia; por eso necesita el plan Blaze.
3. **Superadmin** (tomas) — El catálogo de sectores es el mapa de la feria: nombre, cantidad de puestos, color y etiqueta. En «Sectores y puestos», Tomás ve la versión vigente y puede ordenar, renombrar o agregar.
4. **Superadmin** (tomas) — Antes de guardar, el sistema muestra el impacto sobre precios y agenda, y los sectores quedan versionados.

## 08. Plantillas de feria  ·  ~0:33  ·  Administradora

- **Catálogo / tema:** Plantillas
- **En pantalla:** lámina; UI real con `blaze`
- **Requiere:** Blaze
- **Guion técnico:** `demo/guiones/e05c-plantillas.mjs`
- **Palabras de locución:** 67

1. **Administradora** (marta) — Marta guarda la Feria del Molino como plantilla: se copian sectores, matriz, agenda y normas, con las fechas medidas desde el día de inicio.
2. **Administradora** (marta) — No se copian ventas, compradores, inscripciones, cupos, historial ni vendedores: solo la configuración.
3. **Administradora** (marta) — En «Crear desde plantilla», elige la plantilla, el nombre y la fecha de inicio; la agenda se desplaza sola. Duplicar funciona igual. La feria nace desactivada y con inscripciones cerradas.

## 09. Inscripción solo para forasteros  ·  ~0:51  ·  Ciudadano de Rengo + Ciudadana de Graneros

- **Catálogo / tema:** 1.1-1.2 (en producción)
- **En pantalla:** UI real (envío: lámina sin API)
- **Requiere:** DEMO_API_URL para el envío
- **Guion técnico:** `demo/guiones/e06-forasteros.mjs`
- **Palabras de locución:** 113

1. **Ciudadano de Rengo** (carlos) — Ahora, la inscripción, ya en producción: el formulario público es solo para personas de fuera de Graneros. Carlos, de Rengo, escribe sus datos y, en la comuna, «Ren». El sistema sugiere sin importar tildes ni la eñe, y la procedencia queda fija como «Otra Comuna».
2. **Ciudadana de Graneros** (rosa) — Rosa vive en Graneros. Al elegir su comuna, el sistema le avisa al instante que la inscripción es solo para personas de fuera; el servidor también la rechaza. A Rosa la atiende Fomento Productivo, en la oficina.
3. **Ciudadano de Rengo** (carlos) — Carlos envía y ve «Revisa tu correo». Solo cuenta al confirmar desde el enlace, que vence en cuarenta y ocho horas; entonces recibe su número, que empieza con I N S.

## 10. Formularios sin feria  ·  ~1:04  ·  Superadmin

- **Catálogo / tema:** Panel de formularios
- **En pantalla:** UI real (crear y vincular: lámina sin API)
- **Requiere:** rama del panel integrada; DEMO_API_URL
- **Guion técnico:** `demo/guiones/e07-sin-feria.mjs`
- **Palabras de locución:** 134

1. **Superadmin** (tomas) — Para juntar inscritos antes de que exista la feria hay formularios sin feria. En «Formularios», Tomás pulsa «Nuevo formulario» y lo llama «Emprendedores de la Feria Navideña».
2. **Superadmin** (tomas) — Las preguntas son dinámicas: texto, número, selección o sí o no, obligatorias u opcionales. Tomás agrega «¿Tiene toldo?» y «¿Qué rubro trabaja?», con tres opciones.
3. **Superadmin** (tomas) — No se pueden pedir datos sensibles, como RUT, dirección, salud o cuentas: el constructor lo advierte y la API los rechaza.
4. **Superadmin** (tomas) — Elige a quién llega: solo personas de fuera de Graneros, solo algunas comunas, o cualquiera. Fija el plazo y un máximo de ciento cincuenta inscripciones, y lo crea.
5. **Superadmin** (tomas) — En la lista, cada formulario muestra estado, plazo y tope. Cuando la feria existe, Tomás lo vincula: revisa cuántas inscripciones se copian, el formulario queda cerrado y sus inscritos pasan a la feria.

## 11. Inscritos y asignación  ·  ~0:41  ·  Administradora

- **Catálogo / tema:** 5.1-5.5
- **En pantalla:** UI real (API simulada) + lámina
- **Guion técnico:** `demo/guiones/e08-inscritos.mjs`
- **Palabras de locución:** 82

1. **Administradora** (marta) — Marta abre los inscritos: cuántos hay, y cuántos pendientes, asignados o rechazados. El RUT se ve parcial.
2. **Administradora** (marta) — Los que no confirmaron su correo salen «por confirmar» y no se gestionan. Marta filtra pendientes y encuentra a Carlos.
3. **Administradora** (marta) — Con «Asignar puesto» se abre la venta con sus datos; Marta elige el puesto y registra. Carlos pasa a «Asignada» y recibe su voucher.
4. **Administradora** (marta) — El RUT completo solo lo ve el administrador, con un motivo de una lista cerrada: queda registrado quién y para qué.

## 11b. Citas de pago  ·  ~1:14  ·  Administradora

- **Catálogo / tema:** Citas de pago (nov. 2026)
- **En pantalla:** UI real (API simulada) + lámina
- **Requiere:** API de ferias simulada con page.route
- **Guion técnico:** `demo/guiones/e08b-citas-pago.mjs`
- **Palabras de locución:** 155

1. **Administradora** (marta) — Para que los inscritos no lleguen todos juntos a pagar, cada feria reparte a sus inscritos en fechas de pago con cupo. En la gestión de ferias, Marta abre «Citas de pago» de la Feria del Molino.
2. **Administradora** (marta) — Marta indica desde cuándo, cuántos días hábiles y el cupo por día, y pulsa Generar. Cuenta de lunes a viernes; los feriados se quitan a mano, y también se puede marcar un día en el calendario o con «Agregar fecha».
3. **Administradora** (marta) — Cada fecha lleva su cupo, y abajo se fijan el horario y el lugar de atención. Cambiarlos después no reenvía los correos ya enviados. Marta guarda.
4. **Administradora** (marta) — En Inscritos, el panel avisa que hay dos inscritos sin cita. Con «Asignar citas» se reparten por orden de inscripción, respetando el cupo.
5. **Administradora** (marta) — Para mover a alguien, elige una nueva fecha con cupo y pulsa Cambiar cita, o Quitar cita.
6. **Administradora** (marta) — Cada inscrito recibe su comprobante por correo, con fecha, horario y lugar.

## 12. La venta en terreno  ·  ~0:54  ·  Vendedora

- **Catálogo / tema:** 6.1, 7
- **En pantalla:** UI real
- **Guion técnico:** `demo/guiones/e09-venta.mjs`
- **Palabras de locución:** 111

1. **Vendedora** (paula) — Día de feria. Paula ve el mapa de la Feria del Molino y la lista de precios por rango, paridad y procedencia, con «No disponible» donde no se vende.
2. **Vendedora** (paula) — Un feriante quiere el puesto cuatro. Paula lo selecciona: se reserva unos minutos para que nadie más lo venda, y completa los datos.
3. **Vendedora** (paula) — Al elegir la procedencia, el precio aparece solo: puesto par, público general, ciento cuarenta y ocho mil pesos.
4. **Vendedora** (paula) — Registra la venta y el comprobante trae el pago programado: el veintiocho de noviembre, primer bloque de la agenda.
5. **Vendedora** (paula) — Y si un puesto no tiene precio, como un estacionamiento para público general, el sistema no inventa uno y no deja guardar.

## 13. Venta validada en el servidor  ·  ~0:22  ·  Locución

- **Catálogo / tema:** Blaze: registrarVenta
- **En pantalla:** lámina
- **Requiere:** Blaze
- **Guion técnico:** `demo/guiones/e09b-venta-servidor.mjs`
- **Palabras de locución:** 51

1. **Locución** (locucion) — Con el plan Blaze, cada venta se valida en el servidor. El navegador solo manda puestos y comprador; el servidor calcula precio, cupo y fecha de pago, y guarda venta y bitácora en una sola operación. Dos vendedores no pueden vender el mismo puesto, y un reenvío no cobra dos veces.

## 14. Permisos granulares  ·  ~1:02  ·  Superadmin + Administrador sin gestión de ferias

- **Catálogo / tema:** 3.6, 4, 8, 12
- **En pantalla:** UI real + lámina
- **Guion técnico:** `demo/guiones/e10-roles.mjs`
- **Palabras de locución:** 131

1. **Superadmin** (tomas) — Ahora, quién puede qué. Vendedor y alcalde tienen permisos fijos; al administrador, Tomás le marca nueve permisos, uno por uno.
2. **Superadmin** (tomas) — Edita a Nicolás: gestión de ferias, de puestos, registrar ventas, ver historial y las acciones delicadas sobre ventas y puestos. Nicolás tiene todos, menos gestión de ferias.
3. **Superadmin** (tomas) — El servidor hace cumplir los permisos, y las pantallas y las reglas los leen de una sola fuente: quitar uno lo quita de verdad. Queda en la bitácora.
4. **Administrador (sin gestión de ferias)** (nicolas) — Nicolás entra a la gestión de ferias. Un aviso explica que su cuenta no tiene el permiso «Gestión de Ferias», y cada botón apagado repite el motivo.
5. **Administrador (sin gestión de ferias)** (nicolas) — El código de autorización es aparte: aun con permiso, editar o eliminar una feria pide un código de seis dígitos que emite un superadmin y se gasta al usarse.

## 15. Reportes y exportación  ·  ~0:35  ·  Administradora

- **Catálogo / tema:** Reportes y exportación
- **En pantalla:** UI real
- **Guion técnico:** `demo/guiones/e10b-reportes.mjs`
- **Palabras de locución:** 72

1. **Administradora** (marta) — Reportes. Marta abre el panel del Molino y ve las ventas por sector, procedencia y día, con lo pagado y lo pendiente.
2. **Administradora** (marta) — «Exportar Datos» da un informe en PDF o un CSV para Excel. El CSV lleva datos de contacto: solo superadmin y administradores lo exportan.
3. **Administradora** (marta) — Cada exportación queda en la bitácora antes de generarse. Y el RUT completo de un inscrito solo se ve eligiendo un motivo de una lista cerrada.

## 16. La bitácora  ·  ~0:39  ·  Alcalde + Superadmin

- **Catálogo / tema:** Bitácora
- **En pantalla:** UI real (búsqueda: Blaze)
- **Requiere:** Blaze para la búsqueda
- **Guion técnico:** `demo/guiones/e10c-bitacora.mjs`
- **Palabras de locución:** 78

1. **Alcalde** (rodrigo) — Rodrigo, el alcalde, entra en solo lectura: no cambia nada ni ve datos personales completos.
2. **Alcalde** (rodrigo) — En el historial ve cada acción con su responsable: ventas, precios, sectores, permisos, exportaciones. Nadie puede editarla ni borrarla.
3. **Superadmin** (tomas) — Con el plan Blaze, la bitácora se busca en el servidor por feria, tipo de evento, usuario y fechas; lo que registra el servidor lleva la marca «Registrado por el servidor».
4. **Superadmin** (tomas) — Se puede exportar el resultado a CSV, y esa exportación también queda registrada.

## 17. Segundo factor: app autenticadora o SMS  ·  ~0:58  ·  Administradora

- **Catálogo / tema:** 2.3
- **En pantalla:** UI real (elegir método) + lámina (QR y código)
- **Requiere:** Auth real para TOTP; SMS: Blaze
- **Guion técnico:** `demo/guiones/e11-mfa-blaze.mjs`
- **Palabras de locución:** 124

1. **Administradora** (marta) — Administradores, superadmin y vendedores necesitan un segundo factor además de la contraseña. Al entrar, Marta ve «Inscribe tu segundo factor». La app autenticadora es la recomendada, porque funciona sin señal; también puede elegir SMS.
2. **Administradora** (marta) — Con la app, se muestra un código QR y la clave por si no puede escanear. Marta escribe el código de seis dígitos y pulsa «Activar app autenticadora».
3. **Administradora** (marta) — Con SMS, escribe su teléfono, pulsa «Enviar código», ingresa el código recibido y, si no llega, pide otro. En producción requiere el plan Blaze.
4. **Administradora** (marta) — La próxima vez, tras el correo y la contraseña, el sistema pide el código, y si hay dos métodos, se elige cuál usar. Se puede agregar el otro como respaldo; sin segundo factor, no se entra al panel.

## 18. Cierre  ·  ~0:16  ·  Locución

- **Catálogo / tema:** Escena 12
- **En pantalla:** láminas
- **Guion técnico:** `demo/guiones/e12-cierre.mjs`
- **Palabras de locución:** 31

1. **Locución** (locucion) — Repasemos: la matriz final, equivalencias, sectores y plantillas; inscripción solo para forasteros y formularios sin feria; permisos, reportes, bitácora y venta en terreno.
2. **Locución** (locucion) — Todo queda registrado y auditado. Gracias por mirar.

## Pendientes y límites del corte final
1. **API de ferias (Laravel) simulada solo en 11 y 11b**: reasignar una cita y el correo con el comprobante (11b), el envío del formulario público (9) y la pantalla «Formularios» (10) van en lámina. Con `DEMO_API_URL` apuntando a una API levantada, el formulario público y «Formularios» podrían grabarse en vivo.
2. **Segundo factor** (17): el QR y el código de 6 dígitos son lámina (el emulador de Auth no soporta TOTP); el SMS no se envía. Con Firebase Authentication real se podría grabar la inscripción completa.
3. **Exportación «con motivo»**: el motivo de lista cerrada existe para ver el RUT completo de un inscrito y para exportar contacto (permiso aparte); el CSV de ventas deja traza pero no pide motivo. La escena 15 lo cuenta así.
4. Fotos del elenco: hoy iniciales; las fotos IA del catálogo no existen en `demo/assets/`.
