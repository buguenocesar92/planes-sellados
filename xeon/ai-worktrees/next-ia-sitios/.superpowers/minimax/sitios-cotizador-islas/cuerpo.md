# {TITULO}

{ESTADO}

## Diagnóstico

{DEPENDE}
- APIs que este plan usa tal como las dejan esos planes: `Huellas` es inyectable con métodos de **instancia**
  `ip(string $clave)` y `correo(string $email)` y lanza `App\Sitios\Contacto\ClavesFaltantes`;
  `IpCliente::real($request)` (IP del visitante detrás de `cloudflared`, para Turnstile) e
  `IpCliente::clave($request)` (IPv6 agrupada por /64, para hashes y limitadores); `$request->ip()` **no** se usa
  (detrás del túnel sería la de `cloudflared` para todos). Los limitadores llevan una clave distinta por límite
  (`ThrottleRequests` suma un intento por cada `Limit` con la misma clave). `Catalogo::aprobado()` = JSON **y**
  `config('sitios.precios_aprobados')`. En `astro-sitios`: `precioAprobado()`, `aprobadoEnCatalogo()`,
  `marcaPrecio()`, `precioTexto()`, `plazoTexto()`, `clp()`, `servicioPorSlug()` (de `catalogo.ts`),
  `formularioDisponible()` y `MENSAJES` (de `formularioContacto.ts`), `<CanalesDirectos />`; `Base.astro` acepta
  `indexable?: boolean` (falso → `<meta name="robots" content="noindex">` y sin canónica), y `seo.dist.ts` exige
  que toda página indexable esté en `rutasPublicas()`: por eso `/cotizar/` y `/cotizacion/` salen con
  `indexable={false}` (no son contenido para buscadores; `robots.txt` ya excluye `/cotizacion`). Los tests que
  leen `dist/` se llaman `*.dist.ts` y corren con `npm run test:dist`. La CSP se genera en `dist/_headers` con
  `scripts/csp.mjs` (no hay `public/_headers`).
- `filament-admin` corre Larastan nivel 8 (`phpstan.neon`): `config()` devuelve `mixed`, así que todo acceso usa
  `config()->string(…)`, `config()->integer(…)` o `config()->array(…)`; prohibidos `@phpstan-ignore` e
  `ignoreErrors`.
- Hoy la API pública de `filament-admin` es `filament-admin/routes/api.php:17-25` (waitlist y FAQ), sin sesión
  ni CSRF; el único limitador es `waitlist` (`filament-admin/app/Providers/AppServiceProvider.php:41-48`, clave =
  hash de la IP). La API responde JSON en error porque `filament-admin/bootstrap/app.php` fuerza
  `shouldRenderJsonWhen(api/*)`. No hay `config/cors.php`: rigen los valores por omisión del framework
  (`paths: ['api/*']`, orígenes y cabeceras `*`, sin credenciales), así que la preflight de la cabecera
  `X-Cotizacion-Token` se contesta sola; la defensa CSRF es `OrigenSitios`.
- `filament-admin/tests/Pest.php:20-22` aplica `TestCase` y `RefreshDatabase` a `tests/Feature`; `phpunit.xml`
  usa SQLite `:memory:`, `QUEUE_CONNECTION=sync`, `MAIL_MAILER=array` y `CACHE_STORE=array`. **Pest carga todos
  los archivos en el mismo proceso: dos funciones globales con el mismo nombre rompen la suite**
  (`sitios-catalogo-y-paginas` define `catalogoTemporal()`; `sitios-contacto-seguro` define
  `datosContactoSitios()`, `enviarContactoSitios()` y `peticionSitios()`). Este plan usa nombres prefijados y
  distintos por archivo.
- Reglas del motor: spec §6.2 (reglas 1–8, código `NS-AAMM-XXXXXX`), §6.3 (aceptación y retracto), §7 (modelo),
  §9 (vectores: manipulación de precio, IDOR, fuerza bruta), §10 (portafolio, Ley 19.496 art. 3 bis), §13 (copy).
  Catálogo: `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json` (`aprobado_por_cesar: false`,
  `validez_dias: 15`, `terminos_version: "sitios-v1"`; opciones `cantidad|si_no|lista`; `revision_si` mezcla
  expresiones `"<code> > <max>"` con banderas declarables como `"courier"`).
- Números de control (calculados con `round(total / 1.19)`, verificados contra la tabla de la spec §8.1):
  ticket de ejemplo Landing + 2 secciones adicionales + redacción = 79.990 + 29.980 + 19.990 = **129.960** =
  neto **109.210** + IVA **20.750**; MVP 490.000 en modo `mitad` → anticipo **245.000**.
- **Divergencias con la spec, decididas aquí:**
  - Nombres de tabla: el encargo pide `sitios_cotizaciones` y `sitios_cotizacion_eventos` (la spec §7 decía
    `sitios_quotes`/`sitios_quote_events`). Las columnas siguen la spec §7.
  - La demo (spec §6.7) es una cotización del servicio `demo` y la construye **este** plan (así lo deja
    `sitios-contacto-seguro`, cuyo formulario ya no acepta `tipo=demo`): `sin_pago`, sin precio ni anticipo, sin
    exigir portafolio ni aprobación de precios (no muestra montos), con la plantilla elegida y tope de 1 por
    correo (índice ciego) cada 30 días.
  - La URL pública del sitio para el enlace del correo es la constante `config('sitios.sitio_url')` =
    `https://sitios.next-ia.cl` (spec, encabezado), sin variable de entorno nueva: el `ConfiguracionTest` del
    scaffold cuenta las variables `SITIOS_*` y una URL pública no es un secreto ni cambia por entorno.
  - El texto legal de la exclusión del retracto es `[PENDIENTE CÉSAR: …]`; el servidor registra la constancia
    (casilla obligatoria, fecha y versión), no redacta texto legal.
  - El cobro (`/pagar`) y el estado `pago_pendiente` son de `sitios-pago-flow`. El recurso Filament para la
    revisión manual es un slug futuro: mientras tanto César recibe el aviso por Telegram.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: el cotizador es una función pura sobre los datos del
  catálogo; las dos variantes de cálculo (`pagos_online` y `dominio`) son dos ramas explícitas y probadas, y un
  Strategy por servicio repartiría en 11 clases reglas que hoy caben en una y se leen juntas. La persistencia
  usa modelos Eloquent y trabajos en cola corrientes.

## Tarea 1: islas `/cotizar/` y `/cotizacion/` en `astro-sitios`

**Archivos:**

- `astro-sitios/src/lib/cotizacion.ts` (nuevo, funciones puras: no lee `import.meta.env`), firmas exactas:

```ts
import type { Servicio } from "./catalogo";
export type Linea = { concepto: string; cantidad: number; unitario: number; subtotal: number };
export type EstadoCotizacion = "emitida" | "revision" | "aceptada" | "pago_pendiente" | "anticipo_pagado" | "pagada" | "vencida" | "anulada";
export type Cotizacion = { codigo: string; estado: EstadoCotizacion; servicio: { code: string; nombre: string };
  lineas: Linea[]; neto: number | null; iva: number | null; total: number | null; cobro_ahora: number | null;
  modo_pago: "total" | "mitad" | "sin_pago"; plazo: { min: number; max: number }; valida_hasta: string;
  motivo_revision: string | null; terminos_version: string; aceptada_en: string | null };
export type OpcionCotizable =
  | { code: string; etiqueta: string; tipo: "cantidad"; min: number; max: number }
  | { code: string; etiqueta: string; tipo: "si_no" }
  | { code: string; etiqueta: string; tipo: "lista"; valores: Record<string, string>; multiple: boolean; max?: number };
export type Resultado<T> = { ok: true; datos: T }
  | { ok: false; tipo: "validacion"; errores: Record<string, string[]> }
  | { ok: false; tipo: "conflicto"; mensaje: string }
  | { ok: false; tipo: "no_encontrada" | "limite" | "origen" | "servicio" | "red" };
export const TEXTO_RETRACTO = "[PENDIENTE CÉSAR: texto de exclusión del derecho a retracto revisado por abogado]";
export const TEXTO_SIN_PORTAFOLIO = "Si no la marcas, tu cotización queda para revisión manual (sin precio de lanzamiento).";
// Compuerta legal (César, 11-dic): APAGADA hasta que César entregue TEXTO_RETRACTO y la retención; se enciende en el
// mismo commit que reemplaza TEXTO_RETRACTO y `aceptacion_en_linea` de filament-admin/config/sitios.php.
export const ACEPTACION_EN_LINEA = false;
export const TEXTO_ACEPTACION_APAGADA = "La aceptación en línea todavía no está disponible. Escríbenos por WhatsApp o Telegram con tu código para aceptarla.";
export const TEXTO_DEMO_RECIBIDA = "Te mandamos el enlace de tu demo a tu correo.";
export const URL_TURNSTILE = "https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit";
export type CotizacionCreada = { codigo: string; estado: string; motivo: string | null; url: string };
export type RespuestaCreacion = CotizacionCreada | { recibido: true };
export type ScriptMin = { src: string; async: boolean; defer: boolean; addEventListener(evento: "load", fn: () => void, opciones?: { once: boolean }): void };
export type DocMin = { querySelector(selector: string): ScriptMin | null; createElement(etiqueta: "script"): ScriptMin; head: { appendChild(nodo: ScriptMin): unknown } };
export function cargarTurnstile(win: { turnstile?: unknown }, doc: DocMin, alListo: () => void): void;
  // win.turnstile presente → alListo() de inmediato, sin tocar el documento. Ausente → busca
  // `script[src="${URL_TURNSTILE}"]`; si no está, lo crea (src = URL_TURNSTILE, async y defer en true) y lo agrega a
  // doc.head; en los dos casos registra alListo en su "load" con { once: true }.
export function leerFragmento(hash: string): { codigo: string; token: string } | null; // ^#(NS-\d{4}-[0-9A-HJKMNP-TV-Z]{6})\.([0-9a-f]{64})$
export function urlDeCotizacionValida(url: string): boolean; // empieza con "/cotizacion/#" y leerFragmento(url.slice(12)) !== null
export function servicioInicial(search: string): string | null; // ?servicio=<slug> → code con servicioPorSlug; si no existe, null
export function opcionesDe(s: Servicio): OpcionCotizable[];      // valida la forma de cada opción; descarta lo que no calza
export function banderasDe(s: Servicio): string[];               // revision_si sin las expresiones con ">" ni "tld_sin_costo_configurado"
export function estadoTexto(c: Cotizacion): string;
export function armarPedido(opciones: OpcionCotizable[], valores: Record<string, string | boolean | string[]>):
  Record<string, number | boolean | string | string[]>; // cantidad → Number.parseInt (NaN o vacío: se omite), si_no → boolean (ausente = false), lista simple → string, lista múltiple → string[]; claves ajenas a `opciones` se descartan
export function filasDePie(c: Cotizacion): { etiqueta: string; monto: number }[]; // Neto, IVA (19 %), Total y, en "mitad", «A pagar ahora (anticipo 50 %)» y «Saldo a la entrega»; [] si total es null
export function primerErrorCotizador(errores: Record<string, string[]>, opciones: OpcionCotizable[]): string | null;
  // orden fijo: servicio, opciones.<code en el orden de `opciones`>, revision, plantilla, nombre, email, telefono,
  // negocio, acepta_privacidad, acepta_portafolio, cf-turnstile-response; null si ninguna clave de errores está ahí
export function plazoCotizacion(c: Cotizacion): string; // «{min} días hábiles» si min === max; si no «{min} a {max} días hábiles»
export function alcanceDe(code: string): { incluye: string[]; noIncluye: string[] } | null; // desde servicios() de catalogo.ts (incluye / no_incluye); null si el code no existe
export function etiquetaBandera(code: string): string; // code con "_" → " " + " [PENDIENTE CÉSAR: texto de la casilla]"
export async function interpretarRespuesta<T>(r: Response): Promise<Resultado<T>>;
export async function crearCotizacion(datos: Record<string, unknown>, base: string, f?: typeof fetch): Promise<Resultado<RespuestaCreacion>>;
  // 202 con datos.servicio === "demo" y cuerpo {data:{recibido:true}} → { ok: true, datos: { recibido: true } }
  // (decisión de César: la demo nunca devuelve código ni enlace). Cualquier otro 202 (la trampa) → "servicio".
export async function obtenerCotizacion(codigo: string, token: string, base: string, f?: typeof fetch): Promise<Resultado<Cotizacion>>;
export async function aceptarCotizacion(codigo: string, token: string, datos: Record<string, unknown>, base: string, f?: typeof fetch): Promise<Resultado<Cotizacion>>;
```

  `opcionesDe` y `banderasDe` leen `opciones` y `revision_si` con guardas de tipo sobre `unknown` (sin tocar
  `catalogo.ts`). `interpretarRespuesta`: 200/201 → `ok` con `data`; 422 → `validacion` (`errors`, objeto vacío si
  no viene); 409 → `conflicto` (`message`); 404 → `no_encontrada`; 429 → `limite`; 403 → `origen`; cualquier otro
  código (incluidos el 202 y el 503) → `servicio`; la única excepción es el 202 de la demo en `crearCotizacion`
  (ver su comentario). Las tres llamadas usan `credentials: "omit"`,
  `Accept: application/json` y, si llevan cuerpo, `Content-Type: application/json` con `JSON.stringify(datos)`;
  una excepción de red → `red`. El token va **solo** en la cabecera `X-Cotizacion-Token`, nunca en la URL; el
  código pasa por `encodeURIComponent`. `estadoTexto`: `emitida` → `Emitida · válida hasta el DD-MM-AAAA` (de
  `valida_hasta.split("-")` → `${d}-${m}-${a}`, **sin `Date`**: un `new Date("2026-12-25")` es UTC y en Chile
  mostraría el día anterior), `revision` → `En revisión`, `aceptada` → `Aceptada`, `pago_pendiente` → `Pago pendiente`,
  `anticipo_pagado` → `Anticipo pagado`, `pagada` → `Pagada`, `vencida` → `Vencida`, `anulada` → `Anulada`.
- `astro-sitios/src/components/WidgetTurnstile.tsx` (nuevo; `sitios-contacto-seguro` no deja uno reutilizable):
  props `{ siteKey: string; accion: string; alResolver: (token: string) => void; reinicio: number }`; contenedor
  `<div>` propio (ref). En `useEffect` (dependencias `[siteKey, accion]`): `cargarTurnstile(window, document as unknown as DocMin, () => { … })`
  y, **dentro de ese `alListo`** (nunca antes: con el script recién insertado `window.turnstile` todavía es
  `undefined`), `widgetId = window.turnstile?.render(el, { sitekey: siteKey, action: accion, callback: alResolver, "expired-callback": () => { alResolver(""); window.turnstile?.reset(widgetId); } })`.
  La limpieza del efecto llama `window.turnstile?.remove?.(widgetId)` si hay `widgetId` (en `VerCotizacion` el
  widget se monta y se desmonta con las casillas: al volver a montarlo, `window.turnstile` ya existe y
  `cargarTurnstile` dibuja de inmediato). Cuando `reinicio` cambia (otro `useEffect`), `window.turnstile?.reset(widgetId)`
  (el token es de un solo uso). Los tipos de `window.turnstile` son los de `astro-sitios/src/lib/turnstile.d.ts`
  (de `sitios-contacto-seguro`); **no** se declara otro `interface Window`. En ese mismo archivo se agrega solo
  `remove?(id: string): void` a la interfaz existente (ronda 6, obj. 3).
- `astro-sitios/src/components/Cotizador.tsx` (isla): `const apiUrl = import.meta.env.PUBLIC_SITIOS_API_URL ?? ""`,
  `const siteKey = import.meta.env.PUBLIC_SITIOS_TURNSTILE_SITE_KEY ?? ""`; si
  `!formularioDisponible(siteKey, apiUrl)` dibuja solo `<p>{MENSAJES.noDisponible}</p>` (los canales los pone la
  página). Si no, **un solo formulario** con tres `<fieldset>` y su `<legend>` (no es un asistente por pasos: así
  el HTML pre-renderizado trae todos los campos): «¿Qué necesitas?» (`ui/select` con todos los servicios,
  incluida la demo; estado inicial `servicio = "landing"` (el primero del catálogo, que es lo que pre-renderiza el build); en `useEffect`, `servicioInicial(location.search)` lo reemplaza solo si no es `null`), «Ajusta el alcance» (cada
  `OpcionCotizable`: `cantidad` con `ui/input type=number` (`min`/`max` del catálogo), `si_no` con casilla nativa,
  lista simple con `ui/select` **preseleccionada en su primer valor** (es obligatoria), lista `multiple` como
  `<fieldset>` con su `<legend>` y una casilla nativa por valor (nunca `ui/select`); las `banderasDe` como casillas
  nativas con `etiquetaBandera(code)`; en la demo, el campo oculto `plantilla` con `?plantilla=` si viene, y su
  nombre visible en `<p id="campo-plantilla" tabIndex={-1}>` «Plantilla: <id>»; si el servicio es `demo` y no
  viene `?plantilla=`, ese `<p>` dice «Elige una plantilla para tu demo» con un enlace a la galería de
  `sitios-plantillas` (`/plantillas/`) y el botón de envío queda deshabilitado). Destinos de foco y error que no
  son un control simple: el `<fieldset>` de las banderas lleva `id="campo-revision" tabIndex={-1}`; el
  `<fieldset>` de cada lista `multiple` lleva `id="campo-opciones.<code>" tabIndex={-1}`; `campo-plantilla` es el
  `<p>` de arriba; cada uno tiene su `<p id={idError(clave)}>` y `aria-describedby` apuntando a él). El cuerpo del POST sale de `armarPedido(opcionesDe(s), valores)`: el motor
  exige enteros y booleanos, nunca texto. «¿A quién le mandamos la cotización?»
  (`ui/label` + `ui/input`: «Nombre», «Correo», «Teléfono (opcional, para WhatsApp)», «Nombre de tu negocio
  (opcional)»; casillas nativas `acepta_privacidad` «Acepto la política de privacidad (versión sitios-v1)» con
  enlace a `/legal/privacidad/`, obligatoria, y `acepta_portafolio` con `TEXTO_PORTAFOLIO` de
  `formularioContacto.ts`, **desmarcada** por omisión, y a su lado `TEXTO_SIN_PORTAFOLIO`); trampa `sitio_web`
  igual que `FormularioContacto.tsx`, escrita textualmente en JSX (atributos en este orden, del que depende el test
  de `dist/`): `<div aria-hidden="true" style={{ position: "absolute", left: "-10000px" }}><input name="sitio_web" tabIndex={-1} autoComplete="off" /></div>`;
  las casillas de consentimiento con `name` explícito: `<input type="checkbox" name="acepta_privacidad" id="campo-acepta_privacidad" …>`
  y `<input type="checkbox" name="acepta_portafolio" id="campo-acepta_portafolio" …>`; `WidgetTurnstile accion="cotizar"`; botón «Ver mi
  cotización» (`ui/button`). **No calcula precios**: el total sale solo del servidor. Resultado: `ok` con `"recibido" in datos` (la demo) →
  `TEXTO_DEMO_RECIBIDA` en el `<p role="status">` y **sin** `location.assign`; `ok` con código →
  `urlDeCotizacionValida(url) ? location.assign(url) : <error servicio>`; `conflicto` → el `mensaje` y, si es
  «Precios en revisión.», el texto «Los precios están en revisión. Escríbenos por WhatsApp o Telegram y te
  cotizamos a mano.»; `validacion` → errores en texto junto al campo con `atributosError`, `idError` y foco a
  foco al control `campo-<clave>` de `primerErrorCotizador(errores, opcionesDe(s))`; si hay errores con claves
  fuera de esa lista (por ejemplo `opciones` en la demo), `MENSAJES.validacionGeneral` en un `<p role="alert">`.
  El cuerpo exacto del POST:
  `{ servicio, opciones: armarPedido(opcionesDe(s), valores), revision: banderasMarcadas, plantilla: servicio === "demo" ? (plantilla || null) : null, nombre, email, telefono: telefono || null, negocio: negocio || null, acepta_privacidad, acepta_portafolio, sitio_web, "cf-turnstile-response": token }`
  (`banderasMarcadas` = códigos de las casillas de revisión marcadas, en el orden de `banderasDe`; la demo manda
  `opciones: {}` y `revision: []`);
  `limite` → `MENSAJES.limite`; `origen`/`servicio`/`red` → su `MENSAJES`. Tras todo resultado que no sea `ok`,
  incrementa `reinicio`. Estado de envío en `<p role="status">`.
  Mismo patrón que `FormularioContacto.tsx`: `<form method="post" noValidate onSubmit={…}>` (con
  `preventDefault`) y el `<button type="submit">` renderizado con `disabled` hasta que
  `useEffect(() => setHidratado(true), [])` corre (antes de hidratar, un envío nunca pone datos personales en la
  URL). Cada control lleva `id={`campo-${clave}`}` y su `<Label htmlFor>` (`campo-servicio` en el
  `SelectTrigger`, `campo-opciones.<code>` en cada opción, `campo-nombre`, `campo-email`, `campo-telefono`,
  `campo-negocio`, `campo-acepta_privacidad`, `campo-acepta_portafolio`), y Turnstile vive en
  `<div id="campo-cf-turnstile-response" tabIndex={-1}>`.
- `astro-sitios/src/components/VerCotizacion.tsx` (isla; su título «Cotización <código>» es `<h2>`: el `<h1>`
  estático lo pone la página): mismo `apiUrl`/`siteKey`/`formularioDisponible`. Estado
  inicial «Cargando tu cotización…» (es lo que pre-renderiza el build). En `useEffect`: `leerFragmento(location.hash)`;
  sin fragmento válido muestra «No encontramos esta cotización. Revisa el enlace del correo.»; si no,
  `obtenerCotizacion` y muestra: `<h2>` «Cotización <código>»; el estado con `estadoTexto` en una fila de estado
  (franja de 3 px **y** texto); la tabla Concepto · Cantidad · Precio · Subtotal con las filas de
  `filasDePie(c)` al pie (cifras en `--hf-font-mono`, `tabular-nums`, `clp()`), así en el MVP se ve «A pagar ahora
  (anticipo 50 %)» antes de aceptar; en servicios que no son la demo y **antes** de las casillas de aceptación,
  «Plazo: `plazoCotizacion(c)`» y las listas «Incluye» / «No incluye» de `alcanceDe(c.servicio.code)` (si es `null`,
  no se muestran); «Condiciones» («El plazo corre desde el pago
  confirmado y la entrega de tu material.», «Validez: 15 días.», `TEXTO_RETRACTO`, «Los precios incluyen IVA.»);
  si `modo_pago === "sin_pago"` (demo): sin tabla, sin condiciones de pago ni aceptación, solo «Demo sin costo.
  Plazo: {plazo.min} días hábiles. Te escribimos al correo cuando esté lista.»;
  si `estado === "emitida"`, no es demo y `ACEPTACION_EN_LINEA` es `false` (hoy): **en lugar** de las casillas y el
  botón, `<p>{TEXTO_ACEPTACION_APAGADA}</p>` (sin casillas, sin botón y sin `WidgetTurnstile`: no se carga el script
  de Cloudflare). Con `ACEPTACION_EN_LINEA` en `true` (cuando César entregue los textos):
  si `estado === "emitida"` y no es demo, las casillas nativas «Leí y acepto los términos y condiciones ({c.terminos_version}, interpolado) y el
  alcance de esta cotización» (enlace a `/legal/terminos/`) y «Acepto la renuncia al derecho a retracto descrita
  arriba», y el botón «Aceptar cotización»; `WidgetTurnstile accion="aceptar"` se monta **solo cuando las dos
  casillas están marcadas** (el script de Cloudflare no se carga en la página que trae el token en el fragmento
  mientras el visitante solo mira); el cuerpo del POST
  de aceptar es exactamente `{ acepta_terminos: true, terminos_version: c.terminos_version, acepta_exclusion_retracto: true, "cf-turnstile-response": token }`;
  al aceptar (`ok`), «Aceptada el DD-MM-AAAA a las HH:MM. Guardamos la fecha y la versión de los términos.» en
  `role="status"`. Resultados de `aceptarCotizacion` (ronda 6, obj. 4): `conflicto` → su `mensaje` en un
  `<p role="alert">`; `validacion` → el texto junto a la casilla correspondiente con `atributosError` e `idError`;
  `no_encontrada` → el texto de «sin fragmento válido»; `limite`, `servicio`, `red`, `origen` → su `MENSAJES`. Todo
  resultado distinto de `ok` incrementa `reinicio`. Resultados de `obtenerCotizacion`: `no_encontrada` → el mismo
  texto de «sin fragmento válido»; `limite`, `red`, `servicio`, `origen` → su `MENSAJES`. En `revision`:
  «Tu solicitud quedó para revisión: <motivo con `_` cambiados por espacios>. Te escribimos dentro de 1 día hábil
  con una cotización hecha a mano.» En `vencida`: «Esta cotización venció el <fecha>. Pide una nueva: el precio
  puede haber cambiado.»; si además `modo_pago === "sin_pago"` (demo vencida): «Este enlace de demo venció el
  <fecha>. Pide una nueva demo.» Todo texto del servidor va como texto de React (nada de `dangerouslySetInnerHTML`).
- `astro-sitios/src/pages/cotizar.astro`: `Base` con `indexable={false}`, título «Arma tu cotización · Next-IA
  Sitios», h1 «Arma tu cotización» y la bajada de la spec §13; `<Cotizador client:load />`; `<CanalesDirectos />`;
  dentro de `<noscript>`, la tabla de servicios (nombre, `precioTexto`, `marcaPrecio(s, aprobado)` si no es null,
  `plazoTexto`) con `const aprobado = precioAprobado(aprobadoEnCatalogo(), import.meta.env.PUBLIC_PRECIOS_APROBADOS)`.
- `astro-sitios/src/pages/[servicio].astro` (de `sitios-catalogo-y-paginas`): el enlace de la sección `cta` de
  `demo` pasa de `/#contacto` a `/cotizar/?servicio=demo` (como el resto de los servicios). Nada más cambia.
- `astro-sitios/tests/paginas.dist.ts` (de `sitios-catalogo-y-paginas`): en el caso «la demo dice que no tiene
  opciones…», `expect(demo).not.toContain('href="/cotizar/?servicio=demo"')` pasa a
  `expect(demo.slice(demo.indexOf('id="cta"'))).toContain('href="/cotizar/?servicio=demo"')` y
  `expect(demo.slice(demo.indexOf('id="cta"'))).toContain('href="/#contacto"')` pasa a
  `expect(demo.slice(demo.indexOf('id="cta"'))).not.toContain('href="/#contacto"')`; el nombre del caso cambia
  «no manda al cotizador» por «manda al cotizador». Ninguna otra aserción cambia.
- `astro-sitios/src/pages/plantillas/ficha/[id].astro` (de `sitios-plantillas`): la acción «Pedir demo con esta
  plantilla» pasa de `/demo/?plantilla=<id>` a `/cotizar/?servicio=demo&plantilla=<id>` (la isla lee los dos
  parámetros). «Cotizar» y todo lo demás no cambian.
- `astro-sitios/tests/galeria.test.ts` (de `sitios-plantillas`): solo la aserción
  ``expect(m, p.id).toContain(`href="/demo/?plantilla=${p.id}"`)`` pasa a
  ``expect(m, p.id).toMatch(new RegExp(`href="/cotizar/\\?servicio=demo&(?:amp;)?plantilla=${p.id}"`))`` (Astro
  puede escribir el `&` del atributo como `&amp;`; el navegador lo lee igual).
- `astro-sitios/src/lib/asistente.ts` (de `sitios-contacto-seguro`): `enlaceCotizar("demo")` pasa de
  `"/#contacto"` a `"/cotizar/?servicio=demo"`; nada más cambia. En `astro-sitios/tests/libContacto.test.ts`,
  solo la línea `expect(enlaceCotizar("demo")).toBe("/#contacto")` pasa a
  `expect(enlaceCotizar("demo")).toBe("/cotizar/?servicio=demo")` y el caso se llama «arma el enlace de cotizar y
  manda la demo al cotizador».
- `docs/CONTRATO-SITIOS.md`: sección «Prerrequisitos de despliegue»: «No publicar `/cotizar/` hasta tener el
  recurso Filament de cotizaciones (slug futuro): sin él no hay forma operativa de leer el contacto de una
  revisión o una demo.» `docs/ESTADO.md`: una viñeta «`astro-sitios`/`filament-admin`: cotizador listo
  (motor, token, aceptación, demo); **no publicar** `/cotizar/` hasta el recurso Filament de cotizaciones.»
  `docs/ESTADO.md` agrega además, textualmente: «No publicar `/cotizar/` ni `/cotizacion/` mientras
  `TEXTO_RETRACTO`, `/legal/terminos/` o `/legal/privacidad/` contengan `[PENDIENTE CÉSAR`» y «Aceptación en línea
  apagada (`ACEPTACION_EN_LINEA` y `aceptacion_en_linea`) hasta los textos de César» (ronda 6, obj. 5; esas dos
  frases ya están en `CONTRATO-SITIOS.md` desde `sitios-cotizador-aceptar`: no se duplican ahí).
- `astro-sitios/src/pages/cotizacion.astro`: `Base` con `indexable={false}`; `<h1>Tu cotización</h1>` estático
  fuera de la isla (el test de `paginas.dist.ts` exige un solo `h1` por página); `<VerCotizacion client:load />`;
  `<noscript>` «Para ver tu cotización necesitas JavaScript. Escríbenos con tu código y te la mandamos.» y
  `<CanalesDirectos />`.

**Test (primero):** `astro-sitios/tests/cotizacion.test.ts` (unitario, corre con `npm test`)

```ts
import { describe, expect, it, vi } from "vitest";
import { readFileSync } from "node:fs";
import { join } from "node:path";
import { servicioPorSlug } from "../src/lib/catalogo";
import {
  ACEPTACION_EN_LINEA, aceptarCotizacion, alcanceDe, armarPedido, banderasDe, cargarTurnstile, crearCotizacion, estadoTexto, etiquetaBandera,
  filasDePie, leerFragmento, obtenerCotizacion, opcionesDe, plazoCotizacion, primerErrorCotizador, servicioInicial, TEXTO_RETRACTO,
  URL_TURNSTILE, urlDeCotizacionValida, type Cotizacion, type DocMin, type ScriptMin,
} from "../src/lib/cotizacion";

const raiz = new URL("..", import.meta.url).pathname;
const TOKEN = "a".repeat(64);
const respuesta = (status: number, cuerpo: unknown = {}) =>
  vi.fn(async () => new Response(JSON.stringify(cuerpo), { status, headers: { "Content-Type": "application/json" } }));
const comoFetch = (f: unknown) => f as typeof fetch;
function llamada(f: ReturnType<typeof vi.fn>): [string, RequestInit] {
  const c = f.mock.calls[0] as unknown as [string, RequestInit] | undefined;
  if (!c) throw new Error("no hubo llamada");
  return c;
}
const base: Cotizacion = {
  codigo: "NS-2612-7KQ4PZ", estado: "emitida", servicio: { code: "landing", nombre: "Landing" }, lineas: [],
  neto: 109210, iva: 20750, total: 129960, cobro_ahora: 129960, modo_pago: "total", plazo: { min: 3, max: 5 },
  valida_hasta: "2026-12-25", motivo_revision: null, terminos_version: "sitios-v1", aceptada_en: null,
};

describe("fragmento y URL de la cotización", () => {
  it("lee código y token solo con el formato exacto", () => {
    expect(leerFragmento(`#NS-2612-7KQ4PZ.${TOKEN}`)).toEqual({ codigo: "NS-2612-7KQ4PZ", token: TOKEN });
    expect(leerFragmento(`#NS-2612-7KQ4PI.${TOKEN}`)).toBeNull();
    expect(leerFragmento(`#NS-2612-7KQ4PZ.${TOKEN.toUpperCase()}`)).toBeNull();
    expect(leerFragmento("#NS-2612-7KQ4PZ")).toBeNull();
    expect(leerFragmento("")).toBeNull();
  });
  it("solo navega a una URL de cotización bien formada", () => {
    expect(urlDeCotizacionValida(`/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}`)).toBe(true);
    expect(urlDeCotizacionValida(`https://evil.test/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}`)).toBe(false);
    expect(urlDeCotizacionValida(`//evil.test/#NS-2612-7KQ4PZ.${TOKEN}`)).toBe(false);
    expect(urlDeCotizacionValida("/cotizacion/#x")).toBe(false);
  });
  it("traduce el slug de ?servicio= al código del catálogo", () => {
    expect(servicioInicial("?servicio=tienda-online")).toBe("tienda_online");
    expect(servicioInicial("?servicio=demo&plantilla=x")).toBe("demo");
    expect(servicioInicial("?servicio=hackeo")).toBeNull();
    expect(servicioInicial("")).toBeNull();
  });
});

describe("cliente de la API de cotizaciones", () => {
  it("crea con POST JSON, sin credenciales, y entiende 201", async () => {
    const f = respuesta(201, { data: { codigo: "NS-2612-7KQ4PZ", estado: "emitida", motivo: null, url: `/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}` } });
    const r = await crearCotizacion({ servicio: "landing" }, "https://api.test", comoFetch(f));
    expect(r).toEqual({ ok: true, datos: { codigo: "NS-2612-7KQ4PZ", estado: "emitida", motivo: null, url: `/cotizacion/#NS-2612-7KQ4PZ.${TOKEN}` } });
    const [url, init] = llamada(f);
    expect(url).toBe("https://api.test/api/sitios/cotizaciones");
    expect(init.method).toBe("POST");
    expect(init.credentials).toBe("omit");
    expect((init.headers as Record<string, string>)["Content-Type"]).toBe("application/json");
    expect((init.headers as Record<string, string>)["Accept"]).toBe("application/json");
    expect(JSON.parse(init.body as string)).toEqual({ servicio: "landing" });
  });
  it("traduce cada error", async () => {
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(409, { message: "Precios en revisión." }))))
      .toEqual({ ok: false, tipo: "conflicto", mensaje: "Precios en revisión." });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(422, { errors: { "opciones.x": ["mal"] } }))))
      .toEqual({ ok: false, tipo: "validacion", errores: { "opciones.x": ["mal"] } });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(429)))).toEqual({ ok: false, tipo: "limite" });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(403)))).toEqual({ ok: false, tipo: "origen" });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(respuesta(202, { data: { recibido: true } })))).toEqual({ ok: false, tipo: "servicio" });
    const caida = vi.fn(async () => { throw new TypeError("red"); });
    expect(await crearCotizacion({}, "https://api.test", comoFetch(caida))).toEqual({ ok: false, tipo: "red" });
  });
  it("la demo recibe 202 sin código ni enlace y lo da por recibido", async () => {
    const f = respuesta(202, { data: { recibido: true } });
    expect(await crearCotizacion({ servicio: "demo" }, "https://api.test", comoFetch(f))).toEqual({ ok: true, datos: { recibido: true } });
  });
  it("manda el token solo en la cabecera al leer", async () => {
    const f = respuesta(200, { data: base });
    expect(await obtenerCotizacion("NS-2612-7KQ4PZ", TOKEN, "https://api.test", comoFetch(f))).toEqual({ ok: true, datos: base });
    const [url, init] = llamada(f);
    expect(url).toBe("https://api.test/api/sitios/cotizaciones/NS-2612-7KQ4PZ");
    expect(url).not.toContain(TOKEN);
    expect(init.credentials).toBe("omit");
    expect((init.headers as Record<string, string>)["X-Cotizacion-Token"]).toBe(TOKEN);
    expect(await obtenerCotizacion("NS-2612-7KQ4PZ", TOKEN, "https://api.test", comoFetch(respuesta(404)))).toEqual({ ok: false, tipo: "no_encontrada" });
  });
  it("acepta con POST a /aceptar y el token en la cabecera", async () => {
    const f = respuesta(200, { data: { ...base, estado: "aceptada" } });
    await aceptarCotizacion("NS-2612-7KQ4PZ", TOKEN, { acepta_terminos: true }, "https://api.test", comoFetch(f));
    const [url, init] = llamada(f);
    expect(url).toBe("https://api.test/api/sitios/cotizaciones/NS-2612-7KQ4PZ/aceptar");
    expect(url).not.toContain(TOKEN);
    expect(init.method).toBe("POST");
    expect((init.headers as Record<string, string>)["X-Cotizacion-Token"]).toBe(TOKEN);
    expect(JSON.parse(init.body as string)).toEqual({ acepta_terminos: true });
  });
});

describe("textos y opciones", () => {
  it("dice el estado con texto, no solo con color", () => {
    expect(estadoTexto(base)).toBe("Emitida · válida hasta el 25-12-2026");
    expect(estadoTexto({ ...base, valida_hasta: "2027-01-01" })).toBe("Emitida · válida hasta el 01-01-2027");
    expect(estadoTexto({ ...base, estado: "revision" })).toBe("En revisión");
    expect(estadoTexto({ ...base, estado: "vencida" })).toBe("Vencida");
  });
  it("lee las opciones y banderas del catálogo", () => {
    const landing = servicioPorSlug("landing");
    const tienda = servicioPorSlug("tienda-online");
    if (!landing || !tienda) throw new Error("faltan servicios en el catálogo");
    expect(opcionesDe(landing).map((o) => `${o.code}:${o.tipo}`)).toEqual(["seccion_extra:cantidad", "redaccion:si_no", "idioma_extra:si_no"]);
    expect(banderasDe(tienda)).toEqual(["courier", "boleta_sii", "plataforma_shopify", "plataforma_bagisto"]);
    expect(banderasDe(servicioPorSlug("dominio") ?? tienda)).toEqual(["dominio_premium"]);
  });
  it("arma el pedido con enteros, booleanos y listas", () => {
    const landing = servicioPorSlug("landing");
    const pagos = servicioPorSlug("pagos-online");
    if (!landing || !pagos) throw new Error("faltan servicios en el catálogo");
    expect(armarPedido(opcionesDe(landing), { seccion_extra: "2", redaccion: true, hackeo: "x" }))
      .toEqual({ seccion_extra: 2, redaccion: true, idioma_extra: false });
    expect(armarPedido(opcionesDe(pagos), { pasarela: ["flow", "webpay"] })).toEqual({ pasarela: ["flow", "webpay"] });
  });
  it("muestra el anticipo y el saldo en modo mitad", () => {
    expect(filasDePie(base)).toEqual([
      { etiqueta: "Neto", monto: 109210 }, { etiqueta: "IVA (19 %)", monto: 20750 }, { etiqueta: "Total", monto: 129960 },
    ]);
    expect(filasDePie({ ...base, modo_pago: "mitad", total: 490000, neto: 411765, iva: 78235, cobro_ahora: 245000 }).slice(3)).toEqual([
      { etiqueta: "A pagar ahora (anticipo 50 %)", monto: 245000 }, { etiqueta: "Saldo a la entrega", monto: 245000 },
    ]);
    expect(filasDePie({ ...base, modo_pago: "mitad", total: 129961, neto: 109211, iva: 20750, cobro_ahora: 64981 }).slice(4)).toEqual([
      { etiqueta: "Saldo a la entrega", monto: 64980 },
    ]);
    expect(filasDePie({ ...base, total: null, neto: null, iva: null, cobro_ahora: null })).toEqual([]);
  });
  it("lleva el foco al primer error en el orden del formulario", () => {
    const landing = servicioPorSlug("landing");
    if (!landing) throw new Error("falta landing");
    expect(primerErrorCotizador({ email: ["x"], "opciones.seccion_extra": ["y"] }, opcionesDe(landing))).toBe("opciones.seccion_extra");
    expect(primerErrorCotizador({ opciones: ["z"] }, opcionesDe(landing))).toBeNull();
  });
  it("no inventa el texto de las casillas de revisión", () => {
    expect(etiquetaBandera("boleta_sii")).toBe("boleta sii [PENDIENTE CÉSAR: texto de la casilla]");
  });
  it("muestra el plazo de la cotización", () => {
    const c = { plazo: { min: 3, max: 5 } } as Cotizacion;
    expect(plazoCotizacion(c)).toBe("3 a 5 días hábiles");
    expect(plazoCotizacion({ plazo: { min: 2, max: 2 } } as Cotizacion)).toBe("2 días hábiles");
  });
  it("muestra lo que incluye y no incluye el servicio", () => {
    expect(alcanceDe("landing")?.incluye.length).toBe(7);
    expect(alcanceDe("landing")?.noIncluye.length).toBe(4);
    expect(alcanceDe("hackeo")).toBeNull();
  });
  it("no redacta texto legal", () => {
    expect(TEXTO_RETRACTO).toContain("[PENDIENTE CÉSAR");
    expect(readFileSync(join(raiz, "src/components/VerCotizacion.tsx"), "utf8")).toContain("TEXTO_RETRACTO");
  });
  it("la aceptación en línea sigue apagada mientras el texto del retracto esté pendiente", () => {
    if (TEXTO_RETRACTO.includes("[PENDIENTE CÉSAR")) expect(ACEPTACION_EN_LINEA).toBe(false);
    expect(readFileSync(join(raiz, "src/components/VerCotizacion.tsx"), "utf8")).toContain("ACEPTACION_EN_LINEA");
  });
});

describe("carga de Turnstile", () => {
  function docFalso(existente: ScriptMin | null) {
    const oyentes: (() => void)[] = [];
    const creado: ScriptMin = { src: "", async: false, defer: false, addEventListener: (_e, fn) => { oyentes.push(fn); } };
    const agregados: ScriptMin[] = [];
    const doc: DocMin = { querySelector: () => existente, createElement: () => creado, head: { appendChild: (n) => { agregados.push(n); } } };
    return { doc, oyentes, agregados, creado };
  }
  it("con turnstile presente dibuja de inmediato y no inserta el script", () => {
    const { doc, agregados } = docFalso(null);
    const alListo = vi.fn();
    cargarTurnstile({ turnstile: {} }, doc, alListo);
    expect(alListo).toHaveBeenCalledTimes(1);
    expect(agregados).toEqual([]);
  });
  it("sin turnstile inserta el script una vez y espera su load", () => {
    const { doc, oyentes, agregados, creado } = docFalso(null);
    const alListo = vi.fn();
    cargarTurnstile({}, doc, alListo);
    expect(alListo).not.toHaveBeenCalled();
    expect(agregados).toEqual([creado]);
    expect(creado.src).toBe(URL_TURNSTILE);
    expect(creado.async && creado.defer).toBe(true);
    oyentes.forEach((fn) => fn());
    expect(alListo).toHaveBeenCalledTimes(1);
  });
  it("con el script ya insertado pero sin cargar, espera su load sin insertar otro", () => {
    const oyentes: (() => void)[] = [];
    const existente: ScriptMin = { src: URL_TURNSTILE, async: true, defer: true, addEventListener: (_e, fn) => { oyentes.push(fn); } };
    const { doc, agregados } = docFalso(existente);
    const alListo = vi.fn();
    cargarTurnstile({}, doc, alListo);
    expect(agregados).toEqual([]);
    expect(alListo).not.toHaveBeenCalled();
    oyentes.forEach((fn) => fn());
    expect(alListo).toHaveBeenCalledTimes(1);
  });
});
```

**Test (primero):** `astro-sitios/tests/cotizacion.dist.ts` (lee `dist/`, corre con `npm run test:dist`)

```ts
import { describe, expect, it } from "vitest";
import { readFileSync } from "node:fs";
import { join } from "node:path";

const dist = new URL("../dist/", import.meta.url).pathname;
const html = (ruta: string) => readFileSync(join(dist, ruta), "utf8");

describe("páginas del cotizador publicadas", () => {
  it("/cotizar/ pre-renderiza el formulario completo y accesible", () => {
    const h = html("cotizar/index.html");
    expect(h).toContain("Arma tu cotización");
    expect(h).toMatch(/<astro-island[^>]*component-url="[^"]*Cotizador/);
    for (const etiqueta of ["Nombre", "Correo", "Teléfono (opcional, para WhatsApp)", "Nombre de tu negocio (opcional)"]) {
      expect(h).toContain(`>${etiqueta}<`);
    }
    expect(h).toMatch(/<div aria-hidden="true"[^>]*>\s*<input[^>]*name="sitio_web"[^>]*tabindex="-1"/);
    const portafolio = h.match(/<input[^>]*name="acepta_portafolio"[^>]*>/)?.[0] ?? "";
    expect(portafolio).toContain('type="checkbox"');
    expect(portafolio).not.toMatch(/\bchecked\b/);
    expect(h).toContain("Si no la marcas, tu cotización queda para revisión manual (sin precio de lanzamiento).");
    expect(h).toContain('href="/legal/privacidad/"');
    expect(h).toMatch(/<form[^>]*method="post"/);
    expect(h.match(/<button[^>]*type="submit"[^>]*>/)?.[0] ?? "").toMatch(/\bdisabled\b/);
    for (const c of ["nombre", "email", "telefono", "negocio", "acepta_privacidad", "acepta_portafolio"]) {
      expect(h, c).toMatch(new RegExp(`<label[^>]*for="campo-${c}"`));
      expect(h, c).toMatch(new RegExp(`id="campo-${c}"`));
    }
  });
  it("/cotizar/ sin JS muestra los precios marcados como por confirmar", () => {
    expect(html("cotizar/index.html")).toMatch(/<noscript>[\s\S]*Desde \$79\.990[\s\S]*Precio de lanzamiento por confirmar[\s\S]*<\/noscript>/);
  });
  it("las dos páginas no se indexan ni llevan canónica", () => {
    for (const r of ["cotizar/index.html", "cotizacion/index.html"]) {
      expect(html(r), r).toContain('<meta name="robots" content="noindex">');
      expect(html(r), r).not.toContain('rel="canonical"');
    }
  });
  it("la CSP publicada deja funcionar Turnstile y la API en las islas", () => {
    const cabeceras = readFileSync(join(dist, "_headers"), "utf8");
    const csp = cabeceras.match(/Content-Security-Policy: ([^\n]+)/)?.[1] ?? "";
    expect(csp.match(/script-src ([^;]+)/)?.[1] ?? "").toContain("https://challenges.cloudflare.com");
    expect(csp.match(/frame-src ([^;]+)/)?.[1] ?? "").toContain("https://challenges.cloudflare.com");
    expect(csp.match(/connect-src ([^;]+)/)?.[1] ?? "").toContain("https://api.sitios.next-ia.cl");
  });
  it("/cotizacion/ pre-renderiza el estado de carga, no un error", () => {
    const h = html("cotizacion/index.html");
    expect(h).toMatch(/<astro-island[^>]*component-url="[^"]*VerCotizacion/);
    expect(h).toContain("Cargando tu cotización…");
    for (const r of ["cotizar/index.html", "cotizacion/index.html"]) {
      expect((html(r).match(/<h1[\s>]/g) ?? []).length, r).toBe(1);
    }
  });
});
```

**Revisión en vivo (UI, después del verde):** con el build de la verificación, levantar
`~/bin/carga-segura astro-preview -- npm --prefix astro-sitios run preview -- --port 4329` y capturar `/cotizar/` y
`/cotizacion/#NS-2612-7KQ4PZ.<64 ceros>` en 1280×800 y 390×844 con la herramienta de navegador del entorno
(Playwright o chrome-devtools), guardando las capturas en `.superpowers/minimax/sitios-cotizador/capturas/`
(no se commitean). Recorrer el formulario solo con teclado (Tab, Shift+Tab, Espacio en casillas, Enter en el
botón) y anotar en `capturas/notas.md` el orden de foco y cualquier foco invisible o tapado. El sitio solo tiene
modo oscuro (`<html class="dark">`, scaffold): no hay modo claro que capturar. Si el entorno no tiene navegador,
escribirlo en `bloqueo.md` y seguir (no bloquea el commit).

**Verificación:**

```
bash $S/verificar.sh sitios-cotizador-islas 1 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- cotizacion'
bash $S/verificar.sh sitios-cotizador-islas 1 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example")" && rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS PUBLIC_SITIOS_TURNSTILE_SITE_KEY=1x00000000000000000000AA PUBLIC_SITIOS_API_URL=https://api.sitios.next-ia.cl npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-cotizador-islas 1 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-cotizador-islas 1 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-cotizador-islas 1 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

Rojo: `src/lib/cotizacion.ts` no existe. Verde: build en 0; toda la suite de Vitest en verde
(`cotizacion.test.ts` aporta 21 casos; `libContacto.test.ts` con el destino de la demo cambiado; `cspScript.test.ts` y `politicaRed.test.ts` siguen verdes); `test:dist` en verde (`cotizacion.dist.ts` aporta 5 casos; `paginas.dist.ts` y `galeria.test.ts` (corre con `npm test` y lee `dist/`) con su aserción de la demo
cambiada; `publicadoContacto.dist.ts`, `seo.dist.ts` y
`redPublicada.dist.ts` siguen verdes); typecheck sin errores. La CSP de
`dist/_headers` la recalcula `scripts/csp.mjs` con los hashes de las islas nuevas (no se toca).

**Commit:** `git add` acotado de los nuevos y
`git commit --only -m "feat(sitios): islas para cotizar y ver la cotización" -- astro-sitios/src/lib/cotizacion.ts astro-sitios/src/components/WidgetTurnstile.tsx astro-sitios/src/lib/turnstile.d.ts astro-sitios/src/components/Cotizador.tsx astro-sitios/src/components/VerCotizacion.tsx astro-sitios/src/pages/cotizar.astro astro-sitios/src/pages/cotizacion.astro "astro-sitios/src/pages/[servicio].astro" "astro-sitios/src/pages/plantillas/ficha/[id].astro" astro-sitios/src/lib/asistente.ts astro-sitios/tests/libContacto.test.ts astro-sitios/tests/paginas.dist.ts astro-sitios/tests/galeria.test.ts astro-sitios/tests/cotizacion.test.ts astro-sitios/tests/cotizacion.dist.ts docs/CONTRATO-SITIOS.md docs/ESTADO.md`.

{FINAL}
