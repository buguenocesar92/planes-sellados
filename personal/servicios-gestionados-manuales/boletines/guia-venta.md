# Boletines — Guía de venta

> Documento interno para quien conversa con una pyme. No es material publicitario.
> **Estado:** el servicio aún NO está disponible. Alta en un clic, ingreso con cuenta Hefesto, respaldos, topes de
> envío y suspensión por rebotes son **[según diseño, aún no construido]**. No ofrecer fechas.
> **Nada se probó en vivo:** las funciones descritas salen de la documentación oficial y del archivo de idioma del
> software, no de una instalación en uso.
> **Precio:** [precio por definir]. No se promete disponibilidad ni niveles de servicio.
>
> Boletines funciona con listmonk, software libre bajo AGPL-3.0. Código fuente:
> <https://github.com/knadh/listmonk>. Hefesto no está afiliado a listmonk. Se menciona así, en texto y sin logo.

## 1. Qué es, en una frase

Un lugar para que la pyme junte los correos de las personas que **pidieron** saber de ella, les envíe un boletín
con su propia marca y vea qué pasó con ese envío. Hefesto se encarga de instalarlo y mantenerlo.

## 2. A quién le sirve (tres perfiles)

**a) Comercio con clientela que vuelve.** Una tostaduría de café, una tienda de vinos o una librería de barrio, con
entre 300 y 5.000 clientes. Hoy avisa las novedades por redes sociales o con un correo con todos en copia oculta.
Quiere contar una vez al mes qué llegó, sin depender de que la red social se lo muestre a alguien.

**b) Academia o centro con alumnos y apoderados.** Un preuniversitario, una escuela de música o un centro
deportivo. Necesita listas separadas (alumnos actuales, exalumnos, interesados) y avisar inicios de curso y cambios
de horario. Le importa que cada persona reciba solo lo suyo.

**c) Organización con socios.** Una asociación gremial, una cooperativa, una comunidad o una fundación. Envía el
informativo del mes a socios o donantes y quiere dejar las ediciones pasadas a la vista en una página pública.

Común a los tres: escriben a **personas que ya los conocen y aceptaron recibir correos**. Ese es el cliente.

**A quién no le sirve:** a quien quiere escribirle a desconocidos, a quien compró una base de datos, o a quien
necesita secuencias automáticas complejas de venta (ver sección 8).

## 3. El dolor que resuelve

- **«Mando el correo con todos en copia oculta.»** Llega a no deseados, no se sabe a quién le llegó y un error de
  copia expone los correos de todos.
- **«La lista está en una planilla que nadie mantiene.»** Las bajas se anotan a mano o no se anotan.
- **«No sé si alguien lo lee.»** No hay cifras de vistas ni de enlaces pulsados.
- **«No tengo cómo demostrar que la persona aceptó.»** Con la doble confirmación queda registrado.
- **«Si alguien me pide sus datos o que lo borre, no sé qué hacer.»** El panel permite descargar los datos de una
  persona y eliminarla.
- **«No quiero instalar ni mantener nada.»** De eso se ocupa Hefesto.

## 4. Cinco preguntas para detectar la necesidad

1. ¿Cómo le avisan hoy a sus clientes cuando hay algo nuevo? ¿Qué pasa cuando la red social no lo muestra?
2. ¿Dónde tienen guardados los correos de sus clientes y quién mantiene esa lista al día?
3. Cuando alguien les pide que no le escriban más, ¿cómo se aseguran de que no vuelva a recibir nada?
4. ¿Pueden mostrar que cada persona de la lista aceptó recibir sus correos?
5. Después del último correo que enviaron, ¿supieron cuántas personas lo abrieron o pulsaron algún enlace?

Si la respuesta a la 2 es «no tenemos lista» y a la 1 es «no avisamos», todavía no hay necesidad: primero
necesitan una forma de juntar suscriptores. El formulario del servicio sirve para empezar, pero la lista parte en
cero y hay que decirlo.

## 5. Demostración de cinco minutos

Requiere una instalación de demostración con datos ficticios (pyme «Tostaduría Los Aromos», correos
`@ejemplo.cl`) y el envío de correo funcionando. **Hoy no existe; es el guion para cuando exista.**

| Minuto | Qué mostrar | Qué decir |
|---|---|---|
| 0:00–1:00 | La página pública de suscripción. Anotar `rosa.carcamo@ejemplo.cl` y pulsar «Suscribirse». Mostrar el aviso «Se le ha enviado un correo electrónico para confirmar su(s) suscripcion(es)». | «Así entra una persona a su lista: ella misma deja su correo.» |
| 1:00–1:45 | La casilla de Rosa: correo de confirmación, botón «Confirmar la suscripción», página «Confirmada». | «Hasta que no confirma, no recibe nada. Esto es lo que respalda que aceptó.» |
| 1:45–3:15 | El panel: «Campañas» → «Crear nueva». Asunto, lista «Novedades», plantilla de la tienda, dos líneas de contenido. «Enviar mensaje de prueba». | «El boletín se arma sobre una plantilla con su marca. Antes de enviarlo a todos, se prueba.» |
| 3:15–3:45 | «Iniciar campaña». Mostrar el estado «En progreso» y luego «Finalizada». | «Se puede enviar ahora o dejarlo agendado.» |
| 3:45–4:30 | La fila de la campaña con «Enviado», «Vistas», «Clics», «Rebotes». | «Estas cifras son aproximadas, sobre todo las vistas, pero muestran la tendencia.» |
| 4:30–5:00 | El pie del boletín: «Darse de baja». Luego, en el panel, la ficha de Rosa: «Descargar datos» y «Eliminar». | «Salirse es un clic. Y si alguien pide sus datos o que lo borren, se hace desde aquí.» |

Cierre de la demostración: mencionar lo que no hace (sección 8) antes de que lo pregunten.

## 6. Objeciones y respuestas honestas

**«Ya uso una plataforma conocida de correo masivo.»**
Si le funciona y el costo le acomoda, no hay razón urgente para cambiar. Boletines conviene cuando quiere su lista
en un servicio dedicado solo a su empresa, soporte en español y en Chile, y el mismo proveedor que sus otros
servicios de Hefesto. El editor de esas plataformas suele ser más pulido y traen más automatizaciones.

**«¿Me garantizan que el correo llega a la bandeja de entrada?»**
No. Nadie puede garantizarlo: depende del proveedor de correo de cada destinatario, de la calidad de la lista y de
la reputación del remitente. Lo que hace el servicio para ayudar: doble confirmación, baja en un clic, control de
rebotes y envío desde un dominio verificado de la pyme [según diseño, aún no construido].

**«Tengo una base de 20.000 correos que compré.»**
No se puede usar. El servicio es solo para listas con consentimiento. Además de ser un problema legal, una lista
comprada rebota y genera quejas, y eso perjudica a todos los clientes del servicio.

**«Tengo mi lista en una planilla. ¿La puedo subir?»**
Sí, se importa desde un archivo de planilla (CSV), siempre que esas personas hayan aceptado recibir correos. Al
quedar en una lista de confirmación doble, tendrán que confirmar; algunas no lo harán y la lista quedará más chica,
pero será una lista real.

**«¿Mis datos quedan mezclados con los de otras empresas?»**
El diseño es una instalación por cliente, con su propia base de datos [según diseño, aún no construido].

**«¿Y si después me quiero ir?»**
El listado de suscriptores se exporta desde el panel en cualquier momento. Al ser software libre, la pyme también
podría instalarlo por su cuenta o con otro proveedor. La exportación completa al retirarse es [según diseño, aún no
construido].

**«¿Cuánto cuesta?»**
[precio por definir]. El costo tiene dos partes: el servicio y el envío de los correos, que depende del proveedor
de envío, aún sin elegir.

**«¿Por qué pagar si el software es gratis?»**
El software es libre; lo que se paga es que alguien lo instale, lo actualice, lo respalde, cuide la reputación de
envío y responda cuando algo falla. Quien tenga a alguien que haga eso puede usarlo directamente, y está bien.

**«¿Puedo entrar con una sola cuenta a todo lo de Hefesto?»**
Ese es el diseño para Boletines [según diseño, aún no construido].

**«¿Sirve para mandar las boletas o avisos de pedido?»**
No es el uso de este servicio. Es para boletines a listas.

## 7. Reglas de uso que hay que decir antes de vender

- **Solo listas con consentimiento.** Nada comprado, arrendado ni recolectado de internet.
- **Doble confirmación** en las listas a las que se envía.
- **La baja se respeta siempre.**
- **Tope de envíos según el plan** [según diseño, aún no construido; el tope está por definir].
- **Suspensión por tasa de rebote:** si una proporción alta de los correos rebota, los envíos de esa cuenta se
  suspenden hasta revisar la lista [según diseño, aún no construido; el umbral está por definir].
- **Dominio de envío propio y verificado** de la pyme [según diseño, aún no construido]. Esto exige que alguien de
  la pyme, o su proveedor de dominio, agregue unos registros; hay que avisarlo porque es el paso donde más se
  demoran.
- La pyme acepta un contrato de encargo de tratamiento de datos antes de activar el servicio [según diseño, aún no
  construido].

## 8. Qué NO hace (limitaciones reales)

- **No envía correos por sí solo.** Necesita un proveedor de envío de correo, que **aún no está elegido**. Mientras
  no se elija, el servicio no puede partir ni siquiera en piloto.
- **No garantiza entrega ni resultados de venta.**
- **No trae automatizaciones de marketing:** no hay secuencias de bienvenida ni envíos encadenados según lo que la
  persona hizo. Quien necesita eso requiere otra herramienta.
- **No guarda segmentos con nombre** para reutilizar: las campañas se envían a listas. Se puede filtrar personas y
  moverlas a una lista, a mano **[sin verificar en la versión 6.2: confirmar en la instalación de prueba]**.
- **El filtro avanzado de suscriptores es técnico:** pide escribir condiciones en un lenguaje de consultas. No es
  para cualquier usuario.
- **No es un sistema de clientes ni de ventas.** No tiene fichas comerciales, oportunidades ni cotizaciones, y no
  incluye conexión con otros sistemas de la pyme.
- **Las cifras de vistas son aproximadas.**
- **Los ajustes generales no los maneja la pyme:** envío, rebotes, privacidad, apariencia de las páginas públicas y
  mantenimiento los opera Hefesto a pedido.
- **Las páginas públicas y el panel tienen el aspecto del software original.** Se puede poner logo y nombre de la
  pyme; no es un diseño a medida. Hefesto no modifica el código del software.
- **Los rebotes dependen del proveedor de envío.** Que aparezcan en el panel depende de una conexión que se define
  junto con el proveedor.
- **Borrar no es lo mismo que bloquear.** Si se elimina a una persona, el sistema ya no recuerda su correo; si
  luego aparece en una importación, vuelve a entrar. Hay que explicarlo a la pyme.
- **Solo correo.** No envía SMS ni mensajes de WhatsApp en este servicio.
- **Dominio propio para las páginas públicas:** no en la primera etapa.

## 9. Contra qué se compara

| Alternativa | Dónde gana la alternativa | Dónde gana Boletines |
|---|---|---|
| Correo normal con copia oculta | No cuesta nada y no hay que aprender nada | Bajas automáticas, confirmación registrada, cifras, menos riesgo de exponer correos |
| Plataformas internacionales de correo masivo (Mailchimp, Brevo, MailerLite y similares) | Editor más pulido, automatizaciones, envío ya incluido, años de reputación de entrega | Instalación propia por cliente, soporte local en español, sin vínculo con una sola plataforma (software libre, lista exportable) |
| Difusión por WhatsApp | Lo lee más gente y más rápido | Formato largo con imágenes y enlaces, archivo público, registro del consentimiento, baja sin conversación |
| Publicar solo en redes sociales | Alcance a gente nueva | La lista es de la pyme; no depende de que una red muestre la publicación |
| Instalar el mismo software por cuenta propia | No paga el servicio | No hay que mantener servidor, actualizaciones, respaldos ni reputación de envío |
| Módulo de correo de un sistema de gestión que ya tenga | Todo en un solo lugar con sus clientes y ventas | Más simple para quien solo quiere boletines |

No se afirma que Boletines sea más barato que ninguna de estas opciones: el precio está **[precio por definir]**.

## 10. Antes de ofrecerlo: lista de comprobación interna

- [ ] Proveedor de envío elegido y probado.
- [ ] Instalación de demostración con datos ficticios.
- [ ] Recorrido completo probado: suscripción, confirmación, campaña, baja, descarga y borrado de una persona.
- [ ] Topes y suspensión por rebotes funcionando.
- [ ] Respaldo con restauración probada.
- [ ] Precio definido.
- [ ] Textos marcados [sin verificar] en el manual, confirmados en pantalla.
