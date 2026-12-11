# Decisiones pendientes

Lo que falta decidir o hacer en el portal, con su dueño. Revisado el 2026-11-30
contra `develop` (`3b062ed`). «Verificado» quiere decir que se comprobó ese día en
el código o en GitHub; «sin verificar» quiere decir que depende de otro
repositorio, de producción o de una persona, y no se pudo comprobar desde aquí.

El texto completo de cada hallazgo original (riesgo, opciones, rutas y líneas)
quedó en el historial: `git show b73d897:docs/decisiones-pendientes.md`.

## Lo que queda abierto

| # | Tema | Qué falta | Dueño | Estado |
|---|---|---|---|---|
| A | Textos legales (candado L19) | Que el abogado revise términos, privacidad y encargo, y que se marque la aprobación en el panel. Sin eso el registro, el alta y los pedidos nuevos responden 503 | César / jurídica | Sin verificar (el estado de los textos vive en la base de producción) |
| B | Política de borrado de cuentas (antes §2, H3) | Escribir la política: qué se borra o anonimiza al pedir la baja, qué se conserva por obligación tributaria y por cuánto, y si alguien con un pedido en curso puede darse de baja. Debe quedar en la política de privacidad antes de construir la pantalla | César / jurídica | Verificado 2026-11-30: existen `User::anonimizar()` con su prueba (`SupresionDeCuentaTest`) y los comandos `contacto:suprimir` y `contacto:exportar` (PR #33), pero no se encontró ninguna llamada a `anonimizar()` en `app/`: el cliente no tiene cómo pedir la baja desde el portal |
| C | Retención de los mensajes de contacto | Confirmar que la política de privacidad cubre guardar los mensajes 180 días (`config/contacto.php`; los borra `contacto:purgar`) | César / jurídica | Sin verificar |
| D | Chat público | Antes de encender `asistente-ia`: revisión legal del envío de preguntas al proveedor del modelo, e importar en n8n el workflow propuesto (`docs/n8n/chat-publico.workflow.json`) | César / jurídica; después la sesión | Verificado 2026-11-30: la función nace apagada en `config/features.php`. Si está encendida en producción: sin verificar |
| E | Maquetas: aviso `mockup_notice` | Revisión del abogado (L17, L19) y sumar al proveedor del modelo en `subencargados.md` y en la política de privacidad (L4, L10) | César / jurídica | Sin verificar |
| F | Maquetas: host de la vista previa (B6) | Decidir el dominio de `MAQUETAS_HOST`. Sin él no hay vista previa | César | Sin verificar |
| G | Maquetas: editor visual GrapesJS | Aprobar o descartar la dependencia. Hoy se edita con el panel accesible, que cubre toda la edición | César | Verificado 2026-11-30: `grapesjs` no está en `package.json` |
| H | Tope de gasto de logos (antes §3) | El tope mensual es uno solo para todos los clientes. Se aceptó así para los pilotos (2026-10-10); hay que revisarlo al abrir la operación | César | Sin verificar si hubo cambios después del 2026-10-10 |
| I | Purga de prospectos (antes §6d) | Decidir si un pedido vivo renueva el plazo de purga, si se avisa al cliente antes de purgar, y si la purga manual del panel también debe saltar los pedidos en curso | César | Verificado 2026-11-30: la purga automática ya los salta (PR #3) y el plazo son seis meses exactos (PR #16). Lo demás, sin verificar |
| J | Subdominios `maquetas` y `leads` (antes §6g) | Sumarlos a `SLUGS_RESERVADOS` de `hefesto-bundle` y aplicar la migración `0015` de `hefesto-registro` en producción | Sesión de hefesto-bundle / César | Portal: verificado 2026-11-30 (`app/Rules/Subdominio.php`). Registro: la migración existe en el checkout local de ese repositorio. Bundle y producción: sin verificar |
| K | Plantilla de entorno | Tres cambios a mano en `.env.example` (ver `docs/env-pendiente.md`) | César (un hook impide a los agentes editar ese archivo) | Verificado 2026-11-30: siguen sin aplicar |
| L | Revisión visual de las pantallas del cliente | Ver `docs/v0-pendiente-revision.md` | César | Sin verificar |
| M | Auditoría de dependencias del CI | El paso `composer audit` del job «Pint + Pest» falló en la PR #36 el 2026-11-27: 7 avisos en 5 paquetes, entre ellos `league/csv` y `symfony/html-sanitizer`. Hay que subir esas dependencias | Sesión | Verificado 2026-11-30 en el registro de esa corrida |
| N | Environment `produccion` de GitHub | `README-despliegue.md` pide un revisor obligatorio; hoy solo tiene la regla de ramas | César | Verificado 2026-11-30 con `gh api` |
| O | Área `/app` y API de cliente | Se migran a «Central» (plataforma unificada, decisión D1 del 2026-11-30). Sin fecha; mientras tanto se mantienen aquí | Sesión de la plataforma unificada | Spec aprobado; plan sin verificar |

## Cerrado, con su evidencia

Las fechas son las del commit o de la fusión en hora de Chile. «Verificado
2026-11-30» quiere decir que el commit está en `develop` y que la prueba o el
archivo citado existe; las pruebas no se ejecutaron hoy.

| Antes | Qué se decidió | Evidencia | Estado |
|---|---|---|---|
| §1 Descarga del entregable antes de pagar el saldo | Se bloquea hasta que el pedido esté pagado; el cliente ve el archivo listado, sin enlace | Commit `34e0f62`, PR #7 (2026-10-10). `EntregableBloqueadoHastaPagarTest` | Verificado 2026-11-30 |
| §3 (parte) Variantes de logo | Las variantes generadas no cuentan para el máximo de logos; el cliente siempre puede subir el suyo | PR #7 (2026-10-10) | Verificado 2026-11-30: `MarcaController` solo cuenta los logos de origen propio |
| §4 Un error del proveedor gastaba una tanda gratis | Dos cuentas separadas: el tope global cuenta las fallidas, el cupo del cliente no | PR #7 (2026-10-10). `CupoDeLogosSeparadoDelTopeTest` | Verificado 2026-11-30 |
| §5 Cobros del Estudio solo para el dueño | Las rutas de cobro llevan `SoloDuenoDelTenant` | Commit `b101ca1`, PR #1 (2026-10-05). `SoloElDuenoDelTenantTest` | Verificado 2026-11-30 en `routes/app.php` |
| §6a Cuenta abierta con el correo de otra persona | Aviso al dueño del correo y recuperación de clave en `/recuperar-clave` | PR #7 (2026-10-10). `RecuperarClaveTest`, `AvisoDeRegistroRepetidoTest` | Verificado 2026-11-30 |
| §6b Reintentar el alta sin Turnstile | El reintento reenvía el cuerpo ya enviado y exige Turnstile | Commit `3065dce`, PR #7 (2026-10-10) | Verificado 2026-11-30 |
| §6c Tope horario de subidas fuera del candado | La comprobación y el conteo van dentro del candado de cuota | Commit `5485a59`, PR #7 (2026-10-10) | Verificado 2026-11-30 |
| §6d (parte) Purga con pedidos en curso | La purga automática salta los prospectos con un pedido vivo | PR #3 | Verificado 2026-11-30 |
| §6e Sin antivirus en las subidas | ClamAV dentro de la isla, en fallo cerrado (cuarentena) | Commit `34e0f62`, PR #7 (2026-10-10). `AntivirusClamavTest` | Verificado 2026-11-30 en el código; en producción sin verificar |
| §6f Respuesta de n8n sin firma | La firma es obligatoria en producción y la aplicación no arranca si se apaga | Commit `4a51fad`, PR #7 (2026-10-10) | Verificado 2026-11-30. Queda la línea de la plantilla (fila K) |
| §6g (parte) Subdominio `maquetas` sin reservar | Reservados `maquetas` y `leads` en el portal | Commit `d1ddae6` (2026-10-05) | Verificado 2026-11-30. Queda el bundle (fila J) |
| §6h Propuestas de simplificación | Una sola consulta de textos legales, `ResolverTenantContext::exigido()` y una sola lectura del archivo subido | Commits `3665175` y `34e0f62`, PR #7 (2026-10-10) | Verificado 2026-11-30: los commits están en `develop` |
| Deuda de marca: tokens `--muni-*` y `--consola-*` | Renombrados a `--tema-*` | PR #7 (2026-10-10) | Verificado 2026-11-30 en `resources/css/consola.css` |
| SQL manual de `contact_messages` | Regenerado con la herramienta del repositorio | `docs/migraciones/2026-11-16-contact-messages.sql`, PR #33 (2026-11-21) | Verificado 2026-11-30: el archivo existe |

## Nota técnica que sigue vigente

Los PDF subidos se rechazan si traen `/OpenAction`, actualizaciones incrementales
(varios `%%EOF`, típico de un PDF firmado o editado y guardado encima) o si qpdf
tiene que repararlos. Es una decisión conservadora: algunos PDF legítimos se van a
rechazar y el cliente tendrá que volver a exportarlos o «imprimir a PDF». Si eso
molesta en la práctica, el camino es regenerar el PDF con Ghostscript en un
contenedor aislado (ver `app/Services/Uploads/UploadValidator.php`).

Lo que quedó con el valor más seguro en Maquetas y no espera decisión (anotado
el 2026-10-10; sin verificar hoy contra `config/maquetas.php`): el ítem de
cotización es `mvp` (a medida, sin cobro), tres subidas al día por conexión,
comentario opcional de 280 caracteres y anonimizado, la maqueta pertenece al
prospecto y no hay modelo de respaldo.
