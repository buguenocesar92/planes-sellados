# Métricas — Guía de venta

> Documento interno para quien conversa con una pyme. No es material publicitario.
> **Estado:** el servicio aún NO está disponible. Alta en un clic, ingreso con cuenta Hefesto, respaldos y pedidos a
> Hefesto desde el panel de cliente son **[según diseño, aún no construido]**. No ofrecer fechas.
> **Nada se probó en vivo:** las funciones descritas salen de la documentación oficial y del archivo de idioma del
> software, no de una instalación en uso.
> **Precio:** [precio por definir]. No se promete disponibilidad ni niveles de servicio.
> **No es asesoría legal:** se dice qué hace el producto. Si el sitio del cliente necesita aviso o consentimiento
> para medir visitas es una evaluación legal pendiente. No afirmar lo contrario en una conversación de venta.
>
> Métricas funciona con Umami, software libre bajo licencia MIT. Hefesto no está afiliado a Umami. Se menciona
> así, en texto y sin logo.

## 1. Qué es, en una frase

Un panel para que la pyme vea cuánta gente entra a su sitio web, de dónde llega y qué pulsa, sin cookies de
seguimiento y con los datos en una instalación solo para ella. Hefesto se encarga de instalarlo y mantenerlo.

## 2. A quién le sirve (tres perfiles)

**a) Tienda en línea chica que paga publicidad.** Una tienda de loza, de ropa o de alimentos, con una o dos
personas. Invierte en Instagram o en anuncios de buscadores y solo ve «me gusta» y alcance. Quiere saber si esa
plata se convierte en gente que entra a la tienda y pulsa «comprar» o «pedir por WhatsApp».

**b) Servicio profesional que vive de que lo contacten.** Una consulta dental, un estudio contable, un taller
mecánico o una corredora de propiedades. Su sitio existe para que alguien llame, escriba o reserve. Quiere saber
qué páginas se leen y cuántas veces se pulsa el botón de contacto.

**c) Negocio al que le hicieron el sitio y no sabe si alguien lo ve.** Un hostal, un restaurante o una empresa de
arriendo de maquinaria que pagó por un sitio hace años. Tiene una herramienta de medición instalada que nadie
abre, o ninguna. Quiere una respuesta simple una vez al mes.

Común a los tres: necesitan **pocas cifras claras**, no un sistema de análisis.

**A quién no le sirve:** a quien necesita saber quién es cada visitante, a quien hace publicidad que depende de
perseguir al visitante en otros sitios, y a quien no tiene a nadie que pueda pegar un código en su sitio (ver
sección 7).

## 3. El dolor que resuelve

- **«Pago publicidad y no sé si sirve.»** Se ve cuántas visitas llegaron por cada origen y cuántas pulsaron el
  botón que importa.
- **«Tengo una herramienta de medición, pero no la entiendo.»** Aquí hay una pantalla con cinco cifras y unas
  listas.
- **«No sé qué páginas de mi sitio se leen.»** La lista de páginas más vistas lo muestra.
- **«Quiero mostrarle las cifras a mi socio o a la agencia sin darles mi clave.»** Existe el enlace compartido, de
  solo lectura.
- **«No quiero que los datos de mis visitantes los use otra empresa para publicidad.»** Los datos quedan en la
  instalación de la pyme; el software no los cruza con redes de publicidad.
- **«No quiero instalar ni mantener nada.»** De eso se ocupa Hefesto.

## 4. Cinco preguntas para detectar la necesidad

1. ¿Cómo saben hoy si la última campaña que pagaron trajo gente a su sitio?
2. ¿Qué quieren que haga una persona cuando entra al sitio: comprar, escribir por WhatsApp, reservar? ¿Saben
   cuántas lo hacen?
3. ¿Tienen alguna herramienta de medición instalada? ¿Quién la abrió por última vez y qué concluyó?
4. ¿Quién mantiene el sitio y puede agregarle un código?
5. ¿Qué dice hoy su sitio sobre los datos de quienes lo visitan? ¿Les han preguntado por eso?

Si la respuesta a la 4 es «nadie», hay que resolver eso primero: sin alguien que instale el código, el servicio no
mide nada. Si la respuesta a la 2 es «no sé», la conversación útil es ayudarles a elegir una sola acción que medir.

## 5. Demostración de cinco minutos

Requiere una instalación de demostración con un sitio ficticio («Cerámica Quillay») y visitas generadas para la
demostración. **Hoy no existe; es el guion para cuando exista.** Nunca mostrar las cifras de un cliente real.

| Minuto | Qué mostrar | Qué decir |
|---|---|---|
| 0:00–1:00 | El «Resumen» del sitio: «Visitantes», «Visitas», «Vistas», «Porcentaje de rebote», «Tiempo promedio de visita» y el gráfico. Elegir «Últimos 7 días». | «Esto es lo que pasó en su sitio esta semana. Son cantidades, no personas con nombre.» |
| 1:00–2:00 | La tarjeta «Referido desde» y los «Canales». Pulsar la fila de Instagram para filtrar. | «Aquí se ve de dónde llegó la gente. Pulsando una fila, todo lo demás se recalcula para ese origen.» |
| 2:00–2:45 | «Comparar» → «Periodo anterior». | «Y así se ve si esta semana fue mejor que la anterior.» |
| 2:45–3:30 | «Eventos»: el evento `pedir_whatsapp` con su cantidad. | «Este botón lo marcamos al instalar. Cada pulsación se cuenta. Mide interés, no ventas.» |
| 3:30–4:15 | «Enlaces»: el enlace de campaña «Instagram Navidad» y su cantidad de pulsaciones. | «Para una campaña, se usa una dirección corta como esta. Así se distingue del resto de las visitas.» |
| 4:15–5:00 | «Sitios web» → «Editar» → «Compartir URL». Abrir el enlace compartido en una ventana sin sesión. | «Y esto es lo que ve su agencia o su socio: solo lectura, sin cuenta. Ojo: quien tenga la dirección, entra.» |

Cierre de la demostración: mencionar lo que no hace (sección 7) antes de que lo pregunten, y que la página
compartida muestra el nombre del software.

## 6. Objeciones y respuestas honestas

**«Ya tengo Google Analytics y es gratis.»**
Si lo usan y lo entienden, no hay razón urgente para cambiar. Esa herramienta hace mucho más: se conecta con la
publicidad de Google, estima datos de audiencia y tiene informes que Métricas no tiene. Métricas conviene cuando
nadie abre la herramienta actual porque es demasiado, o cuando la pyme prefiere que los datos de sus visitantes no
queden en una plataforma de publicidad.

**«Entonces, con esto ¿puedo quitar el aviso de cookies?»**
No lo podemos afirmar. Lo que sí se puede decir es qué hace el producto: no pone cookies de seguimiento. Pero el
servicio igual trata datos de cada visita, incluida la dirección de red para calcular el lugar aproximado, y el
aviso del sitio depende también de todo lo demás que el sitio use (mapas, videos, chat, botones de redes). Esa
evaluación legal está pendiente y la tiene que hacer la pyme con su asesor.

**«¿Los visitantes quedan anónimos?»**
No ve nombres, correos ni teléfonos, y el servicio no reconoce a la misma persona de un mes a otro. Pero el panel
sí muestra visitas una por una, con ciudad aproximada, tipo de equipo y recorrido. La documentación del propio
software dice que eso «no es una garantía de anonimato absoluto». Decirlo así.

**«¿Las cifras son exactas?»**
No. Quedan fuera los visitantes con bloqueador de publicidad y los que pidieron en su navegador no ser medidos. Las
cifras sirven para ver tendencias y comparar periodos, no para cuadrar con las ventas.

**«¿Me dice cuánto vendí por la campaña?»**
No por sí solo. Dice cuánta gente llegó y qué botones pulsó. Para ver montos, alguien tiene que programar que la
tienda en línea envíe cada compra al servicio; eso no viene incluido.

**«¿Puedo entrar con mi cuenta de Hefesto?»**
No. El software no admite el ingreso con una cuenta externa. Cada persona tiene un usuario y una contraseña
propios de Métricas, con segundo paso de seguridad disponible. Cómo se entrega la primera clave está por resolver
[según diseño, aún no construido].

**«¿Puedo crear yo las cuentas de mi equipo?»**
No directamente. Crear y eliminar cuentas lo hace Hefesto a pedido de la pyme [según diseño, aún no construido].
La pyme sí arma su equipo, reparte los roles y decide qué se comparte.

**«¿Va a decir Hefesto o va a decir otra cosa?»**
El panel y la página compartida muestran el nombre del software, Umami. Hefesto no modifica el software para
ocultarlo. La ficha del servicio lo declara.

**«¿Me llega un informe al correo todos los meses?»**
No. El servicio no envía correos. Las cifras se miran en el panel o en el enlace compartido.

**«¿Mis datos quedan mezclados con los de otras empresas?»**
El diseño es una instalación por cliente, con su propia base de datos [según diseño, aún no construido].

**«¿Y si después me quiero ir?»**
Se puede pedir una exportación con planillas de eventos, páginas, orígenes, navegadores, sistemas, dispositivos y
países. Al ser software libre, la pyme también podría instalarlo por su cuenta o con otro proveedor. La
exportación completa al retirarse es [según diseño, aún no construido].

**«¿Cuánto cuesta?»**
[precio por definir].

**«¿Por qué pagar si el software es gratis?»**
El software es libre; lo que se paga es que alguien lo instale, lo actualice, lo respalde y responda cuando algo
falla. Quien tenga a alguien que haga eso puede usarlo directamente, y está bien.

## 7. Qué NO hace (limitaciones reales)

- **No identifica personas.** No hay nombres, correos ni teléfonos. No sirve para «ver quién visitó».
- **No reconoce al mismo visitante entre meses** ni entre un teléfono y un computador.
- **No mide ventas ni plata** por sí solo.
- **No se instala solo.** Alguien tiene que pegar un código en el sitio de la pyme y, para medir un botón, editar
  ese botón. Si la pyme no tiene quién, hay que acordarlo aparte.
- **Las etiquetas de campaña no funcionan con la plantilla tal como viene.** La plantilla de Hefesto no registra
  lo que va después del `?` en la dirección, para no guardar datos personales por accidente; ahí van justamente
  las etiquetas de campaña. Para una campaña se usa un enlace de campaña del propio servicio, o se cambia ese
  ajuste a conciencia.
- **Las visitas desde aplicaciones de redes sociales pueden aparecer como «Directo».**
- **No envía correos:** ni informes, ni avisos, ni recuperación de contraseña.
- **No hay ingreso con la cuenta Hefesto.**
- **La pyme no crea ni elimina cuentas por sí misma.**
- **No hay búsqueda ni borrado por persona.** Si un visitante pide sus datos, la pyme responde con lo que el
  servicio registra; no puede separar «sus» visitas salvo de forma aproximada. Borrar una visita puntual requiere a
  Hefesto.
- **No borra datos antiguos por su cuenta.** Un plazo de conservación automático es [según diseño, aún no
  construido].
- **No trae los datos históricos de otra herramienta.** Parte en cero el día que se instala el código.
- **El enlace compartido no tiene contraseña.**
- **La exportación no es un botón para la pyme,** hasta comprobar lo contrario: se pide a Hefesto.
- **No incluye grabaciones de pantalla ni mapas de calor.** El producto los ofrece; en este servicio quedan
  apagados.
- **No es un panel de datos del negocio.** No se conecta con ventas, inventario ni contabilidad.
- **Aspecto y marca del software original.** No es un diseño a medida.
- **Dominio propio para el panel:** no en la primera etapa. Los enlaces de campaña usan la dirección de Métricas,
  no la de la pyme.

## 8. Contra qué se compara

| Alternativa | Dónde gana la alternativa | Dónde gana Métricas |
|---|---|---|
| No medir nada | No cuesta ni exige nada | Se sabe si el sitio y la publicidad sirven |
| Google Analytics | Sin costo, conexión con la publicidad de Google, muchos más informes, datos históricos | Pantalla simple, sin cookies de seguimiento, datos en una instalación de la pyme, soporte en español |
| Las estadísticas de Instagram o Facebook | Ya están ahí; muestran alcance e interacción dentro de la red | Muestra lo que pasa **después** del clic, en el sitio de la pyme |
| Las estadísticas que trae el armador de la tienda en línea | Incluyen ventas y vienen integradas | Sirve para cualquier sitio, mide botones a elección y permite compartir solo lectura |
| Otros servicios de medición sin cookies (Plausible, Fathom, Matomo y similares) | Producto pulido, informes por correo, soporte propio del fabricante | Instalación por cliente operada por Hefesto, junto al resto de sus servicios |
| El servicio propio de Umami | Lo opera quien hace el software; trae informes por correo, invitaciones, marca propia y exportación con un botón | Soporte local en español; mismo proveedor que los demás servicios de la pyme |
| Instalar el mismo software por cuenta propia | No paga el servicio | No hay que mantener servidor, actualizaciones ni respaldos |

No se afirma que Métricas sea más barato que ninguna de estas opciones: el precio está **[precio por definir]**.

## 9. Antes de ofrecerlo: lista de comprobación interna

- [ ] Decidido cómo ingresan las personas (el software no admite la cuenta Hefesto) y cómo reciben su primera clave.
- [ ] Decidido el rol que recibe la pyme y el circuito para crear y eliminar cuentas.
- [ ] Comprobado en una instalación si la dirección de red del visitante se guarda o no, y corregida la política
      de datos del kit o este material, según corresponda.
- [ ] Decidido el plazo de conservación y cómo se aplica.
- [ ] Decidido si la plantilla registra o no las etiquetas de campaña.
- [ ] Evaluación legal del aviso y del consentimiento en el sitio del cliente.
- [ ] Ficha del servicio con la marca visible del software declarada.
- [ ] Instalación de demostración con datos ficticios.
- [ ] Recorrido completo probado: agregar sitio, instalar código, evento, enlace de campaña, enlace compartido,
      exportación, eliminar cuenta, eliminar sitio.
- [ ] Respaldo con restauración probada.
- [ ] Precio definido.
- [ ] Textos marcados [sin verificar] en el manual, confirmados en pantalla.
