# Pantallas del área del cliente: revisión pendiente

Revisado el 2026-11-30 contra `develop` (`3b062ed`). Este documento nació como el
[PUNTO DE CONTROL v0]: las pantallas de `/app` se generaban en v0 y César las
revisaba antes de integrarlas. Eso cambió:

- **Ninguna pantalla del repositorio usa código de v0.** Las trece páginas de
  `resources/js/consola/pages/App/` se construyeron a mano sobre el marco y las
  piezas de Hefesto (2026-10-05 y 2026-10-10, PR #7). Los chats de v0 del
  2026-10-02 al 2026-10-04 sirvieron de referencia y ya no hacen falta.
- **Las pantallas nuevas se diseñan en código, sin v0**, desde el 2026-11-27
  (instrucción de César a las sesiones; no consta en este repositorio). La parada
  para mostrárselas a César antes de integrar sigue vigente.
- **El área `/app` se va a mover.** La plataforma unificada (decisión D1,
  2026-11-30) lleva la cuenta y el panel del cliente a «Central». Sin fecha. Lo
  que César apruebe aquí sirve igual: las pantallas se migran, no se rehacen.

La versión anterior de este documento, con los enlaces a los chats de v0 y la
auditoría de cada archivo generado, está en el historial:
`git show b73d897:docs/v0-pendiente-revision.md`.

## Lo que queda

| Qué | Dueño | Estado |
|---|---|---|
| Revisión visual de Mis sistemas, Estudio (lista, pedido nuevo y detalle), Marca, Maquetas y Editar maqueta: escritorio y móvil, claro y oscuro | César | Sin verificar: no hay registro en el repositorio de que se haya hecho |
| Capturas 4× (escritorio y móvil, claro y oscuro) de cada pantalla para esa revisión | Sesión | Verificado 2026-11-30: hay capturas en `docs/capturas/app-cliente/` y `docs/capturas/marca/`; si están al día con el código, sin verificar |
| Recorrido con axe de Maquetas y Editar maqueta | Sesión | Verificado 2026-11-30: `app-cliente.spec.ts` y `a11y-portal.spec.ts` no las incluyen (la función `maquetas` nace apagada) |
| Editor visual GrapesJS en Editar maqueta | César | Dependencia sin aprobar; ver `docs/decisiones-pendientes.md`, fila G |
| Guía «activa el segundo factor en cada producto» en Mis sistemas | Sesión de hefesto-bundle | Sin verificar: espera que se compruebe contra los contenedores del bundle |
| Mensajes dentro del detalle de un pedido de Estudio | Sesión | Sin verificar: el servidor no tenía mensajes de pedido al 2026-10-10 |

## Cerrado desde la versión anterior

| Qué decía | Qué pasó | Estado |
|---|---|---|
| «Turnstile en /app» pendiente | Resuelto el 2026-10-05 (`WidgetTurnstile`, CSP por pantalla) | Verificado 2026-11-30 en `routes/app.php` |
| «Falta el recorrido con axe en navegador» | `e2e/tests/portal/app-cliente.spec.ts` recorre once pantallas de `/app` con axe y capturas | Verificado 2026-11-30 en el código; no se ejecutó |
| «Asistente del FAQ: no generado todavía» y la duda de dónde ponerlo | Se resolvió sin Inertia: `/asistente` es una página Blade que funciona sin JavaScript (`PaginaDelAsistenteController`), detrás de la función `asistente-ia`, con su E2E (`e2e/tests/asistente.spec.ts`) | Verificado 2026-11-30 en `routes/web.php` |
| Marcadores «versión provisional» en Mis sistemas, Estudio, Marca y Maquetas | Reemplazados por las pantallas completas el 2026-10-10 (PR #7) | Verificado 2026-11-30: las páginas y sus pruebas existen |
| Tokens `--muni-*` y `--consola-*` | Renombrados el 2026-10-11 | Verificado 2026-11-30 |

## Registro de lo integrado

Se conserva porque describe lo que hay hoy en el código y la auditoría del código
de terceros que se portó.

## Integrado el 2026-10-10: Mis sistemas y Estudio (lista, pedido y detalle)

Las cuatro pantallas dejaron de ser marcadores «versión provisional» y quedaron completas,
conectadas a los datos reales de sus controladores, sobre el marco y las piezas del diseño
Hefesto (`MarcoDelCliente`, `Piezas`, `Boton`) y sin código de v0 (no se generó: se
construyeron a mano con las mismas restricciones). **César debe revisarlas visualmente**
(escritorio y móvil, claro y oscuro) antes de darlas por cerradas.

| Pantalla | Qué muestra | Datos |
|---|---|---|
| `App/MisSistemas` | Aviso fijo «Cerrar sesión aquí no cierra tus sistemas»; una tarjeta por sistema con su dirección en texto y «Abrir …» (pestaña nueva, `noopener noreferrer`); guía «Cuida tu acceso» sin claves repetidas ni desconocidas; estados sin enlaces (registro caído, sin sistema con «Ver planes»/«Empezar el alta», `aviso` del servidor con enlace a Mi sistema) | `MisSistemasData` (sin cambios) |
| `App/Estudio` | Mis pedidos (enlace al detalle, insignia de estado con ícono y texto, fecha, cotización, «Tiene un pago pendiente») con estado vacío útil; catálogo en tarjetas con precio y plazo del servidor y «Pedir …» | `EstudioPedidosData`; `EstudioResumenData` suma `cotizacion` y `pagoPendiente` |
| `App/EstudioNuevo` | Formulario de alcance (paquete, a medida o Premium) con resumen lateral, contador de caracteres, adjuntos con la lista elegida y aviso si se pasa del máximo, Turnstile, resumen de errores y cada error junto a su campo; el botón queda ocupado mientras envía | `EstudioNuevoData` (sin cambios) |
| `App/EstudioDetalle` | Estado en región viva + qué sigue + línea de avance (`aria-current="step"`, estado en texto); pago del anticipo o del saldo con monto, enlace interno a Flow, «Pedir un enlace de pago nuevo», «Reintentar el pago» y «Volver a consultar»; montos (total, anticipo, saldo); entregables y adjuntos por separado; lo que contó el cliente; historial con `<time>` | `EstudioDetalleData` suma `descripcionEstado`, `creadoEl`, `saldo` y `etapas` (`EtapaDelPedidoData`) |

- Rótulos del E2E conservados: «Estudio», «Pedir: …», «Cuéntanos…», la casilla de
  privacidad, «Enviar pedido», «Pedido: …» y «Estado: …».
- Descarga bloqueada de entregables: `FilaDeArchivo` (`components/app/PiezasDelEstudio.tsx`)
  recibe `descargaBloqueada` y `motivoDescargaBloqueada`, que ya vienen en `AdjuntoData`
  (commit `34e0f62`, PR #7).
- Sin mensajes en el detalle: el backend no tiene mensajes de pedido todavía.
- Pruebas: `pages/App/MisSistemas.test.tsx`, `pages/App/Estudio.test.tsx` (con
  `__tests__/accesibilidadBasica.ts`) y `tests/Feature/Studio/PantallasDelEstudioTest.php`.
  El recorrido con axe en navegador ya existe (`e2e/tests/portal/app-cliente.spec.ts`
  cubre Mis sistemas y Estudio; verificado 2026-11-30 en el código, sin ejecutarlo).

## Integrado el 2026-10-05: identidad Hefesto y seis pantallas del cliente

César revisó y aprobó una entrega de identidad visual (v0 + ChatGPT, «Hefesto · Portal de
clientes»: `hefesto.css`, `HefestoShell.tsx`, `Boton`/`Modal`, `usePollingDelEnvio`, seis
páginas y el logo). Se trató como **código de terceros**: se auditó y se portó a mano, no se
copió. Decisión de marca (no se reabre): la fuente de verdad es la marca pública del sitio.

**Qué entró (adaptado):**

| Del ZIP | En el repo | Cambios al integrarlo |
|---|---|---|
| Tokens de `hefesto.css` | `resources/css/hefesto-identidad.css` (los `--hs-*` del sitio, ahora compartidos) + semánticos de `resources/css/consola.css` | Neutros verdosos del ZIP (#1a211c, #f4f5f3, #e9ece7…) → neutros azul-pizarra del sitio; acento #b73d15/#ff794d → #b74322 (claro) / #ff744b (oscuro, el del sitio). Arial + monoespaciada. Contraste en `lib/temaCss.test.ts`. |
| `HefestoShell.tsx` | `components/app/MarcoDelCliente.tsx` | Gestor de tema propio (`hefesto-theme`, `data-theme`) → el del repo (`lib/tema.ts`, `data-tema`, guion con nonce). `lucide-react` → SVG en línea (`components/app/Iconos.tsx`). Destinos → rutas reales de `routes/app.php`; Marca/Maquetas solo si `secciones` (feature + candado legal). Sin `style` en línea. |
| `MiSistema`, `Alta`, `AltaEnviando`, `Progreso`, `Acciones`, `AccionEstado` | `pages/App/*.tsx` | Props = tipos generados. Hooks del repo (`usePollingDelEnvio` con tope de 60 s, `usePollingDelProgreso`). `Boton`/`Modal`/`ConfirmarAccion` del repo (el `Modal` del repo ya atrapaba foco, cerraba con Esc y devolvía el foco; el del ZIP no aportaba nada). Rótulos que recorre el E2E del alta, conservados. |
| Logo | `public/imagenes/sitio/hefesto-logo-128.webp` (ya existía, 3,5 kB) | Es el mismo PNG del export del sitio (RMSE 0,96 % contra el WebP): no se agregó otro archivo. Procedencia en `docs/THIRD-PARTY-sitio-studio.md`. |

**Qué se descartó:** todo el arnés de Next.js (`app/`, `next.config.mjs`, `components.json`,
`components/ui/button.tsx`, `lib/utils.ts`, `lib/inertia-preview-shim.tsx`, `preview/`,
`pnpm-lock.yaml`, `public/placeholder*`, íconos de Vercel), los tipos inferidos
(`resources/js/types/portal.d.ts`), el `setInterval` sin tope del polling del ZIP y el
`'use client'`. Ninguna dependencia nueva.

**Promesas del ZIP sin respaldo del backend, corregidas:**

- «No se cobra durante los 30 días de prueba» → fuera; los días de prueba solo se muestran
  si el plan los trae (`diasDePrueba`), y se conserva el texto aprobado «Registrarla no
  genera ningún cobro».
- Sufijo «.hefesto.cl» y regla «3–54 caracteres» escritos en el cliente → fuera; los decide
  el servidor (`Subdominio`) y su error va junto al campo.
- Plan a pedido enlazado a `/estudio` (no existe) → `/app/estudio/nuevo?tipo=premium_request`.
- Estado vacío de «Mi sistema» que prometía «tienda en línea, contabilidad chilena y atención
  a clientes» → solo invita a ver los planes y a empezar el alta.
- Acciones: el ZIP perdía «Cambiar la tarjeta» y «Pedir Premium», y calculaba «subir/bajar»
  comparando precios en el cliente → se restituyen las dos y el cálculo lo hace el servidor.
- Rubro como tarjetas de radio → sigue siendo `<select>` (lo recorre el E2E).

**Auditoría (lo vigila `MarcoDelCliente.test.tsx` sobre todo `pages/App` y `components/app`):**
sin `fetch`, sin `dangerouslySetInnerHTML`, sin `style` en línea, sin URLs externas, sin
analytics ni `@vercel/*`, sin `lucide-react`/shadcn/`next/*`, sin precios ni datos de ejemplo.

**Lo que estaba pendiente entonces** (resuelto, salvo la revisión visual de César):

- ~~Turnstile en /app~~ (resuelto 2026-10-05): `WidgetTurnstile` renderiza el widget de forma
  explícita en el alta y en el pedido de Estudio, con el guion cargado con nonce; la CSP de
  `/app/alta`, `/app/estudio/nuevo` y `/app/maquetas` lo admite sólo con Turnstile listo
  (`PoliticaDeLaAppConTurnstile`; en maquetas `PoliticaDeLaAppConMaquetasYTurnstile`, que
  conserva el origen de la vista previa) y la visita Inertia desde otra pantalla se vuelve
  carga completa (`RecargaCompletaParaTurnstile`). Maquetas lleva su formulario mínimo de
  subida con el widget (`maqueta-subida`); el editor no sube con Turnstile.
- Las pantallas que el ZIP no traía (Mis sistemas, Estudio ×3, Marca, Maquetas, Editar
  maqueta) pasaron al marco y a los tokens. Mis sistemas y Estudio ×3 quedaron completas
  el 2026-10-10 (sección de arriba); Marca, Maquetas y Editar maqueta también, el
  2026-10-10 (ver §8 y §10). César debe revisarlas visualmente.
- Los tokens `--muni-*` y `--consola-*` de `consola.css` ya no existen (2026-10-11): los semánticos son `--tema-*` y el resto lee `--hs-*` directo.

## Marca: logo propio, variantes generadas y aviso INAPI — `App/Marca`

> **Integrada el 2026-10-10 — pendiente de la revisión visual de César.** No se usó el código
> de v0: la pantalla se armó sobre el marco y las piezas de Hefesto (`Tarjeta`, `Aviso`,
> `Insignia`, `Boton`) con los datos reales. Componentes: `components/app/MarcaGeneracion.tsx`,
> `MarcaLogoPropio.tsx`, `MarcaMuestraDeColor.tsx`. Lo que cubre:
>
> - Marca vigente del registro (nombre, colores con el código en texto, remitente, versión y
>   si está aplicada) y el logo en uso; el último envío `marca` con su estado.
> - Logo propio (multipart; lo valida y sanea el servidor) y vista previa solo en `<img>`
>   de la ruta firmada. Muestras de color con `<rect fill>` de SVG (sin `style` en línea).
> - Logos con IA: sin feature, sin proveedor (`ninguno`) o sin textos aprobados →
>   `disponible: false` y un aviso, sin título «Generar» (E2E `marca.spec.ts`). Sin
>   tarjeta → cómo habilitarla. Con todo: aviso `logo_notice` antes del botón, casilla sin
>   premarcar, tandas incluidas restantes TAL COMO llegan del servidor (la lógica de cupos
>   es de otro frente) y, con 0, la tanda adicional en Acciones. Nuevo `marca.tandas`
>   (`TandaDeLogoData`): las 5 últimas tandas con estado en texto, variantes y si fue
>   adicional, sin uuid, proveedor ni código de error.
> - Aplicar: logo (subidos y variantes generadas, con radio), paletas con contraste en
>   texto u «Mis propios colores» (parte de la paleta elegida; el error de contraste del
>   servidor sale junto al campo con un botón «Usar el tono sugerido»), estilo del sitio y
>   frase de portada («no se usa para generar el logo»). Polling de 5 s con tope de 2 min.
> - Pruebas: `pages/App/Marca.test.tsx` (13), `PantallaDeMarcaTest` (+2).

Toda la pantalla está detrás de la función `marca`, y la generación además de
`logo-generation`; las dos nacen apagadas.

## Maquetas desde una imagen — `App/Maquetas` y `App/MaquetaEditar`

> **Integradas el 2026-10-10 — pendientes de la revisión visual de César.** Sin v0: sobre el
> marco y las piezas de Hefesto, con los datos reales. Componentes: `MaquetaEstado`,
> `MaquetaSeccionEditable`, `MaquetaFotos`, `MaquetaCotizacion` y el hook
> `lib/usePollingDeLasMaquetas.ts` (5 s, tope 3 min). Lo que cubre:
>
> - `App/Maquetas`: el contrato del aviso `mockup_notice` se conserva; cupos que manda el
>   servidor (maquetas incluidas y subidas que quedan hoy: lo menor entre cuenta y
>   conexión, `CupoDeSubidas::restantesHoy`); sin generación, sin maquetas incluidas o sin
>   subidas del día, no se ofrece subir y se dice por qué; subida con Turnstile
>   `maqueta-subida`; aviso si no hay `MAQUETAS_HOST` (`vistaPreviaDisponible`); lista con
>   estado en insignia (ícono + texto) y enlace normal al editor solo si hay versión.
> - `App/MaquetaEditar`: **solo el panel accesible** (colores, tipografía, espaciado y, por
>   sección, variante, título, texto e imagen; «Subir»/«Bajar» con foco que sigue a la
>   sección y anuncio en región viva; agregar/quitar dentro de mínimo y máximo). Guarda por
>   PUT con `origen: panel`; la validación local de `especificacion.ts` avisa antes y el
>   servidor decide. Vista previa SOLO en `<iframe sandbox="">` del origen aislado (CSP
>   `PoliticaDeLaAppConMaquetas`); sin host, texto claro y sin iframe. Fotos propias
>   (multipart, `preserveState`). «Pedir cotización real» con confirmación y casilla de
>   privacidad sin premarcar cuando falta (`MaquetaEditorData::pideConsentimiento`).
> - **GrapesJS NO está**: es una dependencia nueva sin aprobar. El panel cubre la edición
>   completa; si César aprueba GrapesJS, guardaría la MISMA especificación por la MISMA ruta.
> - Pruebas: `Maquetas.test.tsx` (13), `MaquetaEditar.test.tsx` (10),
>   `usePollingDeLasMaquetas.test.tsx` (3), `SubidaTest` (+2), `GuardarTest` (+2).
