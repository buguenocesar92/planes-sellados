# Bóveda — Guía de venta

> Bóveda es el gestor de contraseñas para el equipo de una pyme, ofrecido por Hefesto. Es compatible con las
> aplicaciones Bitwarden.
> Bóveda funciona con Vaultwarden, software libre bajo AGPL-3.0. Código fuente:
> <https://github.com/dani-garcia/vaultwarden>. Hefesto no está afiliado a Vaultwarden ni a Bitwarden.

## Nota inicial para quien vende

- **El servicio aún no está disponible.** La activación en un clic, el ingreso con la cuenta Hefesto y los respaldos
  con restauración probada son **[según diseño, aún no construido]**. Hoy no hay ninguna Bóveda desplegada.
- **Nada de esta guía se probó en vivo.** Se escribió desde el kit de instalación, la especificación del servicio y
  la documentación oficial. La demostración descrita necesita un entorno de demostración que todavía no existe.
- **No se promete:** precio (usa «[precio por definir]»), plazos, disponibilidad ni niveles de servicio.
- **Nunca** se le llama por el nombre de otra marca ni se usa un logo ajeno. La frase correcta es «compatible con
  las aplicaciones Bitwarden».
- Todos los ejemplos son ficticios.

## Qué es, en una frase

Un lugar único y cerrado donde cada persona del equipo guarda sus claves y la empresa comparte las de trabajo con
quien corresponde, de modo que nadie las pida por chat y nadie se las lleve al irse.

## A qué pyme le sirve: tres perfiles

### 1. La oficina contable o de asesorías (4 a 15 personas)
- **Cómo trabaja hoy:** maneja las claves de portales tributarios, previsionales y bancarios de decenas de clientes.
  Están en una planilla o en un grupo de chat. Todos ven todo.
- **Qué le duele:** un cliente pregunta quién entró a su portal y nadie sabe. Cuando se va un asistente, se lleva
  las claves de todos los clientes en su teléfono.
- **Qué le resuelve Bóveda:** una colección por grupo de clientes, cada asistente ve solo los suyos, y una salida se
  resuelve quitando el acceso y cambiando las claves de una lista conocida.

### 2. La agencia o tienda que vive de cuentas en línea (3 a 10 personas)
- **Cómo trabaja hoy:** redes sociales, plataformas de avisos, tienda en línea, pasarela de pago, proveedores de
  despacho. Varias personas usan la misma cuenta y la clave se dicta o se pega en un chat. Muchas cuentas usan la
  misma clave.
- **Qué le duele:** alguien cambia una clave y deja al resto afuera en plena campaña; un practicante se va con
  acceso a la cuenta de avisos; una clave repetida se filtra y caen varias cuentas.
- **Qué le resuelve Bóveda:** la clave vigente está siempre en un solo lugar, se puede dar acceso para usar una
  cuenta sin mostrar la contraseña, y el generador crea una clave distinta para cada servicio.

### 3. La consulta o centro de atención con recepción (5 a 20 personas)
- **Cómo trabaja hoy:** recepción y profesionales comparten los accesos a la agenda, a portales de convenios, al
  banco y al correo general. La clave está pegada en el monitor o en un cuaderno del mesón.
- **Qué le duele:** hay rotación en recepción; el dueño es el único que sabe ciertas claves y, cuando no está, el
  trabajo se detiene; las claves a la vista del público.
- **Qué le resuelve Bóveda:** cada persona entra con su propia cuenta, el dueño deja de ser el único que sabe, y lo
  delicado (banco) queda en una colección que solo ven dos personas.

**A quién NO ofrecérselo todavía:** a quien trabaja solo (le basta un gestor personal), a quien necesita exigencias
formales de auditoría o certificación, y a quien espera que Hefesto le recupere una contraseña olvidada.

## El dolor que resuelve

1. **Las claves viajan por canales que no se borran.** Lo que se manda por chat o correo queda ahí, en el teléfono
   de cada persona que estuvo en el grupo.
2. **Nadie sabe quién tiene qué.** Sin una lista, no hay cómo cortar el acceso de alguien ni saber qué cambiar.
3. **La empresa depende de la memoria de una persona.** Si esa persona falta, se enferma o se va, el trabajo se
   detiene.
4. **Se repite la misma clave en todas partes.** Una filtración abre todas las puertas.
5. **Las salidas son un riesgo que nadie gestiona.** Quien se fue sigue sabiendo las claves.

## Cinco preguntas para detectar la necesidad

1. «Si mañana entra una persona nueva, ¿cómo recibe las claves que necesita para trabajar?»
   *Señal:* «se las mandamos por WhatsApp», «están en una planilla».
2. «Cuando se fue la última persona del equipo, ¿qué claves cambiaron?»
   *Señal:* silencio, o «ninguna».
3. «Si usted no está una semana, ¿quién puede entrar al banco o al portal de impuestos de la empresa?»
   *Señal:* «nadie» o «todos».
4. «¿Cuántas de sus cuentas usan la misma clave, o una variación de la misma?»
   *Señal:* «casi todas».
5. «¿Guarda claves de sus clientes? ¿Qué les diría si le preguntan cómo las cuida?»
   *Señal:* incomodidad. Es la pregunta que abre la conversación en contadores, agencias y asesorías.

Si responde bien a las cinco, no necesita Bóveda: dilo y no insistas.

## Demostración de 5 minutos

**Requisitos:** un entorno de demostración de Hefesto con datos ficticios **[según diseño, aún no construido]**, dos
navegadores (o dos perfiles) y la extensión instalada en uno. Empresa ficticia: Contadores Araucaria. Personajes:
Rodrigo (encargado) y Camila (asistente nueva). **Nunca se muestra una contraseña real ni legible.** Los nombres de
botones están en `manual-usuario.md`; revísalos en pantalla antes de la primera demostración.

| Minuto | Qué haces | Qué dices |
|---|---|---|
| 0:00–0:40 | Muestras una captura ficticia de un grupo de chat «Claves oficina» con mensajes tachados | «Así se comparten hoy las claves en casi todas las oficinas. Lo que ve acá queda para siempre en el teléfono de cada persona que estuvo en el grupo.» |
| 0:40–1:30 | Entras como Rodrigo. Muestras las tres colecciones y abres «Miembros» | «Rodrigo ordenó las claves en tres grupos. Acá decide quién ve cada uno. Camila, que entró esta semana, ve solo los portales de clientes.» |
| 1:30–2:30 | En el otro navegador, entras como Camila. Abres un sitio de prueba y rellenas con la extensión | «Camila no pidió la clave, no la escribió y no la vio en un chat. La extensión la puso por ella.» |
| 2:30–3:20 | Como Camila, creas un elemento nuevo con una contraseña del generador (queda con puntos) y lo asignas a la colección. Vuelves a Rodrigo: el elemento está ahí | «Un cliente nuevo. Camila guarda su clave y, desde ese momento, es de la oficina, no de Camila.» |
| 3:20–4:10 | Como Rodrigo, quitas a un tercer usuario ficticio (Javier) de «Miembros» | «Javier dejó la oficina. Un clic y deja de ver todo. Y esto es lo que una planilla no le da: la lista exacta de las claves que Javier conocía, para cambiarlas hoy.» |
| 4:10–5:00 | Muestras la pantalla de creación de cuenta con el aviso sobre la contraseña maestra | «Y lo más importante, antes de que me lo pregunte: cada persona tiene una contraseña maestra que solo ella conoce. Si la olvida, nadie la recupera. Nosotros tampoco. Eso es lo que hace que ni Hefesto pueda leer sus claves. Le cuento cómo se prepara una empresa para eso.» |

**Cierre de la demostración:** deja la limitación sobre la mesa tú, antes que el cliente. Vender Bóveda sin decirlo
es preparar un reclamo.

## Objeciones y respuestas honestas

**«¿Y si Hefesto pierde mis claves?»**
Es la pregunta correcta. En este servicio el respaldo es crítico: perderlo es perder las claves del cliente. Por
eso el diseño exige respaldo de cada Bóveda con una restauración probada antes de declarar el servicio disponible.
**Ese requisito todavía no está construido** **[según diseño, aún no construido]**: hoy existen las herramientas
de respaldo y restauración, pero no hay respaldo programado ni una restauración ensayada sobre una instalación
real. Mientras tanto, y también después, la recomendación es la misma: el dueño exporta la caja fuerte de la
organización cada mes, en formato cifrado, y la guarda bajo su control. No dependa solo de nosotros.

**«¿Hefesto puede ver mis claves?»**
No. Las claves se cierran en el equipo de cada persona con su contraseña maestra, que no se guarda en ningún
servidor. Hefesto almacena y respalda el contenido cerrado. Sí vemos datos de la cuenta: correos, nombres, quién
pertenece a la organización y registros de conexión.

**«¿Y si un trabajador olvida su contraseña maestra?»**
Pierde su caja fuerte personal. Nadie puede recuperarla, tampoco Hefesto. Las claves de la empresa no se pierden,
porque están en las colecciones y las siguen teniendo las demás personas. Existen dos mecanismos que se preparan
antes (contacto de emergencia y recuperación de cuenta por la organización), pero hoy están sin habilitar o sin
probar en Bóveda: no se ofrecen.

**«¿Y si yo, el dueño, la olvido?»**
Lo mismo. Por eso el servicio se implanta siempre con dos propietarios y con la contraseña del dueño anotada en
papel y guardada bajo llave.

**«Ya uso el gestor de mi navegador.»**
Sirve para una persona. No sirve para compartir con un equipo con permisos distintos, ni para saber qué claves
conocía alguien que se fue.

**«¿Por qué no contrato directamente un gestor comercial conocido?»**
Puede ser mejor opción si necesita certificaciones, auditoría formal, soporte del fabricante o funciones
empresariales avanzadas. Bóveda ofrece otra cosa: una instalación exclusiva para su empresa, operada por un
proveedor local al que le puede hablar, dentro de la misma cuenta donde tiene sus otros servicios de Hefesto, y
sobre software libre cuyo código es público.

**«Es software libre: ¿puedo instalarlo yo gratis?»**
Sí. El software es libre y su código está publicado. Lo que se paga es que alguien lo instale, lo actualice, lo
respalde y responda cuando falla. Si tiene quién lo haga bien, es una alternativa legítima.

**«¿Es el mismo producto que Bitwarden?»**
No. Bóveda funciona con Vaultwarden, un proyecto independiente y de software libre. Es compatible con las
aplicaciones Bitwarden, que son las que se instalan en el navegador y en el teléfono. Hefesto no está afiliado a
Vaultwarden ni a Bitwarden.

**«¿Qué pasa con mis claves si dejo de pagar o me voy?»**
El diseño prevé avisos en cada etapa, un período para exportar y recién después la eliminación
**[según diseño, aún no construido; plazos por definir]**. Las claves siempre se pueden exportar desde la propia
Bóveda mientras el servicio esté activo, y el archivo se puede llevar a otro gestor.

**«¿Cuánto cuesta?»**
[precio por definir].

**«¿Cumple la ley de datos personales?»**
Lo que se puede afirmar: la empresa cliente es la responsable de los datos; Hefesto actúa como encargado, con un
contrato de encargo que se acepta antes de activar **[según diseño, aún no construido]**. Cada persona puede ver,
corregir, exportar y eliminar su propia cuenta desde la Bóveda. El borrado de una cuenta a la que su titular ya no
puede entrar es una tarea manual de Hefesto cuyo procedimiento aún no está escrito. La ubicación del servidor y de
los respaldos está pendiente de confirmar; no se publica una oferta sin ese dato. No digas «cumple» a secas.

## Qué NO hace

- **No recupera contraseñas maestras olvidadas.** Ni la empresa ni Hefesto.
- **No cambia las claves en los sitios.** Cuando alguien se va, las claves se cambian a mano, sitio por sitio.
- **No impide que alguien anote o copie una clave que puede ver.** El permiso con contraseñas ocultas dificulta,
  no garantiza.
- **No deja que la empresa vea las cajas fuertes personales** de sus trabajadores.
- **No trae hoy** envío seguro por enlace, acceso de emergencia, invitaciones por correo ni avisos instantáneos al
  teléfono: están apagados en la instalación actual y habilitarlos es una decisión pendiente.
- **No ofrece hoy** registro de eventos revisado, auditoría certificada, ni integración con el directorio de
  usuarios de la empresa.
- **No tiene ingreso con la cuenta Hefesto todavía** **[según diseño, aún no construido]**; y cuando lo tenga, la
  contraseña maestra se seguirá pidiendo.
- **No tiene compromiso publicado de disponibilidad.**
- **No es un respaldo de archivos ni un lugar para guardar documentos.** Es para claves y datos cortos.
- **No protege un equipo infectado.** Si el computador tiene un programa malicioso, lo que se escribe en él está
  en riesgo.

## Contra qué se compara

| Alternativa | En qué gana la alternativa | En qué gana Bóveda |
|---|---|---|
| Chat, planilla o cuaderno | No cuesta nada y todos saben usarlo | Las claves no quedan regadas, hay permisos por persona y una lista de qué cambiar cuando alguien se va |
| El gestor del navegador o del teléfono | Ya viene instalado, sin costo | Compartir con un equipo, con permisos distintos por persona |
| Gestores comerciales en la nube (incluido el servicio oficial de Bitwarden) | Producto maduro, soporte del fabricante, funciones empresariales; certificaciones y compromisos de servicio según lo que cada uno publique | Instalación exclusiva por empresa, proveedor local, una sola cuenta y una sola boleta con los demás servicios de Hefesto **[según diseño, aún no construido]** |
| Instalarlo por cuenta propia | Control total y sin mensualidad | No hay que tener a alguien que lo instale, actualice y respalde |

Regla al comparar: no hables mal de las alternativas ni afirmes nada de ellas que no hayas comprobado. Si al
cliente le conviene otra, díselo.

## Lo que hay que tener resuelto antes de vender la primera

1. Respaldo programado, copia externa cifrada y restauración probada sobre una instalación real.
2. Decisión sobre envío de correos, invitaciones, envío seguro y acceso de emergencia (hoy apagados).
3. Procedimiento escrito y probado para eliminar la cuenta de una persona que ya no puede entrar.
4. Ubicación del servidor y de los respaldos confirmada.
5. Precio **[precio por definir]** y tope de personas por plan.
6. Lista de versiones de las aplicaciones compatibles efectivamente probadas.
7. Recorrido completo del manual en una instalación de prueba, con los textos de pantalla reales.
