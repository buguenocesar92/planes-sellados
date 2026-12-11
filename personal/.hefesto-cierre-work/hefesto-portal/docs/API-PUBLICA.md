# API pública headless — `/api/v1/publico`

Fuente de datos del sitio público en Astro + React (Cloudflare Pages). Solo lectura salvo `POST /api/v1/publico/contacto`
y `POST /api/v1/publico/chat`, sin sesión ni cookies. Sigue la forma del contrato del preset `astro-react` del scaffold
(`openapi/headless-v1.json`) con las diferencias de la última sección.

## Endpoints

| Método | Ruta | Respuesta |
|---|---|---|
| GET | `/api/v1/publico/schema` | `{version, api_version, contract_version, generated_at, resources[]}` |
| GET | `/api/v1/publico/resources/{resource}` | `{resource, slug_key, fields, total, data[]}` |
| GET | `/api/v1/publico/resources/{resource}/{slug}` | `{resource, data}` |
| POST | `/api/v1/publico/contacto` | `202 {"status": "recibido"}` (ver «Contacto») |
| POST | `/api/v1/publico/chat` | `200 {"status": "ok"\|"no_encontrado", "respuesta": "…"}` (ver «Chat») |

Cada registro: `{id, slug, title, attributes}`. `id` es el slug (texto), nunca un id interno.
`attributes` trae exactamente las claves de `fields`, en ese orden.

Recursos:

- `/api/v1/publico/resources/planes` — planes de la plataforma, leídos del registro de tenants.
  Campos: `codigo, tier, precio_mensual, moneda, dias_de_prueba, a_pedido, caracteristicas`.
- `/api/v1/publico/resources/estudio` — catálogo del Estudio. Campos:
  `codigo, tipo (paquete|a_medida), descripcion, precio, plazo` (textos ya formateados).
- `/api/v1/publico/resources/legal` — términos y privacidad publicados (los avisos de logo y de maqueta no son públicos).
  Campos: `tipo (tos|privacy), version, vigente, aprobado, publicado_en, sha256, cuerpo_html`. Slug estable de la
  vigente: `terminos` y `privacidad`; una versión anterior: `terminos-v1`, `privacidad-v1`. `cuerpo_html` es `null`
  mientras el abogado no apruebe esa versión, en CUALQUIER entorno (L17/L19). El HTML sale de
  `App\Support\Legal\MarkdownLegal`, el mismo de `/legal/*`: el HTML crudo del Markdown va escapado y sin enlaces `javascript:`.
- `/api/v1/publico/resources/contenido-es` y `/api/v1/publico/resources/contenido-en` — textos de las páginas públicas
  (`comun`, `portada`, `plataforma`, `estudio`, `precios`), editables en el panel (`/admin` › «Textos del sitio»).
  Campos: `clave, pagina, orden, texto`. Slug = la clave con `.` y `_` cambiados por `-` (`hero.titulo_1` → `hero-titulo-1`).
  Solo lo publicado. `texto` es TEXTO PLANO: la lista blanca de formato está vacía (ninguna etiqueta HTML). Se rechaza al
  guardar y, si una fila la trae igual, la API no la entrega. El sitio lo pinta como texto, nunca con `set:html`.
  Los marcadores `:moneda`, `:n`, `:dias`, `:anio`, `:plan`, `:nombre` quedan tal cual: los reemplaza el sitio.
- `/api/v1/publico/resources/faq-es` y `/api/v1/publico/resources/faq-en` — preguntas frecuentes, editables en el panel
  (`/admin` › «Preguntas frecuentes»). Campos: `ref, clave, categoria (sitio|asistente), orden, pregunta, respuesta, actualizado`.
  Slug = `clave` (estable: no se reescribe). `ref` es el identificador público no secuencial de la fila (ULID en minúsculas) y
  `actualizado` la última edición en ISO 8601: los usará el asistente para citar su fuente. Solo lo publicado. El corpus del
  asistente (`categoria = asistente`) nace sin publicar mientras `config/asistente/faq.yml` diga `estado: borrador`. Texto
  plano y sin cifras de precio (los precios salen solo del registro).

## Contacto (`POST /api/v1/publico/contacto`)

Cuerpo JSON: `nombre` (2–100, una línea), `email` (RFC, una línea), `mensaje` (10–3000), `idioma` (`es`|`en`),
`acepta_privacidad` (`true`), `version_privacidad` (texto; la versión de la política de privacidad que se le
mostró a la persona junto a la casilla), `cf-turnstile-response` (widget con `data-action="contacto"`) y
`web_url` (señuelo: vacío o ausente). Cualquier otro campo se ignora; el destino es `CONTACTO_DESTINO`, nunca
algo del cliente.

- Siempre `202 {"status": "recibido"}` con `Cache-Control: no-store`, exista o no la dirección y haya pasado o no su
  tope por hora: la respuesta no dice nada de un correo (ni siquiera si hay uno).
- El mensaje se guarda SIEMPRE. Pasado el tope por correo (3/h) solo se deja de mandar el aviso: nadie puede callar
  el correo de otra persona mandando mensajes en su nombre.
- Se guarda en `contact_messages`: nombre, correo y mensaje cifrados (`EncryptedSeguro`), idioma, la versión de
  la política de privacidad que la persona vio (comprobada contra la vigente) e `ip_hash` (HMAC de la conexión,
  nunca la IP). El aviso sale por la cola (`EnviarMensajeDeContacto`, solo lleva el id). Panel: `/admin` ›
  «Mensajes de contacto» (solo lectura, cada apertura en `portal_audit`). `contacto:purgar` los borra a los 180
  días (`contacto.retencion_dias`).
- El correo de la API es un **aviso sin datos personales**: solo el enlace a la ficha del panel y sin `Reply-To`.
  Nombre, correo y texto se ven únicamente en la ficha, que deja rastro de cada apertura; el listado del panel no
  muestra ni el nombre.
- Límites: los de la API, más 5/h por conexión (IPv4 exacta, IPv6 por /64, llave con HMAC) antes de validar, y
  60/h en todo el sitio, compartidos con `/contacto`. El tope de todo el sitio cuenta solo **mensajes aceptados**
  (validación y Turnstile aprobados): una petición inválida no lo gasta. Al agotarse, `429`.
- El formulario Blade (`/contacto`) no cambia de naturaleza: no guarda nada y su correo sí lleva la consulta, con
  `Reply-To` a quien escribió.
- Turnstile exige que el `hostname` del token sea el de `APP_URL`: un sitio Astro en otro host hoy se rechaza.
- `version_privacidad` sale de `GET /api/v1/publico/resources/legal/privacidad` → `data.attributes.version` (con
  `aprobado: true`): es la versión vigente y aprobada. El servidor responde `422` con `fields:
  ["version_privacidad"]` si no es esa. El sitio estático **no debe dejar la versión fija del build**: la lee en
  el navegador al mostrar el formulario (o se reconstruye al publicar una versión nueva) y, ante ese `422`, vuelve
  a pedir el recurso, muestra el texto nuevo y pide aceptar otra vez. La lectura se cachea 300 s, así que hasta 5
  minutos después de publicar una versión nueva un cliente puede recibir ese `422` y debe reintentar.

### Derechos del titular (Ley 21.719)

Los mensajes se buscan por un **índice ciego** del correo (`email_index`, HMAC-SHA256 con
`CONTACTO_INDICE_HMAC_KEY`): no se muestra en el panel ni sale por la API, y no permite recuperar el
correo. Los comandos que atienden las solicitudes son:

- `php artisan contacto:exportar --salida=…` — **acceso**: entrega los mensajes de esa dirección
  descifrados en un archivo JSON con permisos `0600` (nunca en pantalla, y nunca sobrescribe uno que ya exista).
- `php artisan contacto:suprimir` — **supresión**: borra los mensajes de esa dirección (`--seco` solo cuenta,
  `--force` no pregunta, `--referencia` identifica la solicitud).
- `php artisan contacto:indexar [--todo]` — rellena el índice de las filas que ya existían y lo recalcula
  después de rotar la clave.

El rastro queda en `portal_audit` (`export.contact_messages`, `erase.contact_messages`) con la cantidad y la
referencia, nunca con el correo. Conviene **omitir el correo del argumento** para que no quede en el historial
de la terminal: el comando lo pregunta. Los respaldos conservan los mensajes hasta que rotan: suprimir un
mensaje no los borra de ahí.

## Chat (`POST /api/v1/publico/chat`)

El chat del sitio: una pregunta, una respuesta, apoyada en las preguntas frecuentes **publicadas**.
El portal arma el prompt (el texto de sistema fijo, los fragmentos del FAQ del idioma pedido y la pregunta
delimitada, con la regla re-afirmada después), lo manda a n8n por el canal interno firmado y trata lo que
vuelve como **dato no confiable**: lo filtra antes de mostrarlo. Nace **apagado**: sin la feature
`asistente-ia` encendida la ruta no existe (404).

Cuerpo JSON: `pregunta` (2 a 500 caracteres, texto plano), `idioma` (`es` en la v1) y `cf-turnstile-response`
(widget con `data-action="chat"`; uno por mensaje, porque la API no tiene sesión donde recordar que ya
pasó). `web_url` es el señuelo: ausente o vacío. Cualquier otro campo se ignora: nada del cliente decide
a qué host conecta el servidor ni qué se le entrega al modelo.

| Estado | Cuerpo | Cuándo |
|---|---|---|
| 200 | `{"status":"ok","respuesta":"<texto plano>"}` | Hay respuesta apoyada en el FAQ publicado. |
| 200 | `{"status":"no_encontrado","respuesta":"No lo encuentro en la información de Hefesto. Puedes escribirnos por el formulario de contacto y te respondemos."}` | El FAQ no alcanza, no hay FAQ publicado, o el filtro de salida descartó la respuesta: el cuerpo es idéntico en los tres casos, no delata qué filtro actuó. |
| 403 | `{"error":"error_http","message":…}` | Textos legales sin aprobar (candado L19). |
| 404 | `{"error":"no_encontrado","message":…}` | Feature `asistente-ia` apagada. |
| 422 | `{"error":"datos_invalidos","message":…,"fields":[…]}` | Datos inválidos o Turnstile rechazado. Nunca nombra el señuelo. |
| 429 | `{"error":"demasiadas_peticiones","message":…}` + `Retry-After` | Límite superado. |
| 503 | `{"error":"no_disponible","message":…}` | Apagado, anonimizador caído, n8n sin configurar, n8n no respondió a tiempo o respondió fuera de contrato. |

`respuesta` es texto plano (máximo 1.200 caracteres): el sitio la pinta como texto, nunca con `set:html`.

- Límites: 20/h por conexión (IPv6 por /64), 40/h por /48 de IPv6, 300/h y 1.500/día para todo el sitio
  (llaves con HMAC: no se guarda la IP). Además, Turnstile por mensaje, señuelo y 500 caracteres.
- Lo que debe hacer el sitio: renderizar Turnstile con `data-action="chat"` y **reiniciarlo después de cada
  envío** (el token es de un solo uso); tratar el 200 `no_encontrado` como respuesta normal (ofreciendo el
  enlace al contacto) y el 429/503 como «intenta más tarde»; escribir la respuesta en una región con
  `aria-live="polite"`; y esperar hasta ~25 s (el servidor corta a los 20 s).
- Lo que NO se guarda: ni la pregunta ni la respuesta (tampoco anonimizadas). En `assistant_queries` queda
  una fila por consulta con el ámbito, el modelo, la latencia, el conteo de entidades y el resultado.

## Errores

Siempre `{"error": "<código>", "message": "<texto>"}` (el 422 agrega `fields`) y `Cache-Control: no-store`.

| Estado | `error` | Cuándo |
|---|---|---|
| 403 | `error_http` | Contacto o chat con los textos legales sin aprobar (candado L19) |
| 404 | `no_encontrado` | Recurso, slug o ruta inexistente (incluye parámetros fuera de `[a-z0-9-]`); también el chat con la feature `asistente-ia` apagada (nace apagada: la ruta no existe) |
| 422 | `datos_invalidos` | Contacto o chat con datos inválidos; `fields` lista los campos (nunca el señuelo). Incluye una `version_privacidad` que no es la vigente |
| 429 | `demasiadas_peticiones` | Límite por conexión superado (trae `Retry-After`) |
| 503 | `no_disponible` | La fuente no responde (p. ej. el registro de planes). También el esquema entero: el build falla y Cloudflare Pages conserva el deploy anterior. Y el chat: apagado, anonimizador caído o n8n que no respondió como dice el contrato |
| 500 | `error_interno` | Cualquier otro fallo, sin detalle |

## Caché, CORS y límite

- Lecturas correctas: `Cache-Control: public, max-age=300, s-maxage=300` + `ETag`; `If-None-Match` da 304.
- CORS solo para `API_PUBLICA_ORIGENES` (coma; cada entrada es un origen exacto `https://dominio`, sin ruta ni barra;
  `http` solo para `localhost`, `127.0.0.1` y `[::1]`; `*`, comodines, credenciales, IP y `http` público se descartan, y en
  producción una entrada descartada o local impide arrancar). La misma lista fija los hosts de Turnstile del sitio
  (solo para `contacto` y `chat`). Permite `GET` y, solo en
  `/api/v1/publico/contacto` y `/api/v1/publico/chat`, `POST`, sin credenciales.
  Cloudflare no respeta `Vary: Origin`: con caché en el borde, usar un solo origen.
- `API_PUBLICA_POR_MINUTO` (por omisión 120) peticiones por minuto por conexión (IPv6 por /64, llave con HMAC).
  Detrás de Cloudflare Tunnel hace falta que `TRUSTED_PROXIES` incluya a cloudflared; si no, todos comparten cubeta.

## Seguridad (vector por endpoint)

- **SSRF:** ningún endpoint hace peticiones salientes decididas por el cliente; el registro sale de configuración.
- **IDOR / datos de clientes:** solo catálogo público; ningún dato de tenants, prospectos ni del área `/app`; sin ids secuenciales.
- **Inyección:** `resource` y `slug` acotados por expresión regular en la ruta y comparados en PHP; ninguna consulta usa la entrada.
- **Enumeración:** todo lo enumerable es público por diseño (lo lista el esquema); lo demás es 404 detrás del límite.
- **Envenenamiento de caché:** las URLs del esquema son relativas; la respuesta no depende del `Host`.
- **`legal`:** lee `legal_documents` publicados de tipo `tos`/`privacy`; nunca la nota de aprobación ni quién aprobó (dato
  personal). Un borrador no publica su texto (puede traer notas internas). El slug se compara en PHP; ninguna consulta usa la entrada.
- **`contenido-*` (XSS almacenado hacia el sitio):** quien edita está en el panel (WireGuard + sesión + MFA + permiso
  `update_site_content`); aun así, el modelo rechaza cualquier `<letra`, `</letra`, `<!` o `<?` al guardar, y la API
  vuelve a filtrar al leer. Solo filas `is_published`; el idioma va en la ruta, nunca en una consulta armada con la entrada.
- **`faq-*` (XSS almacenado hacia el sitio y, después, hacia el asistente; precios inventados):** quien edita está en el
  panel (WireGuard + sesión + MFA + permisos `create_faq`/`update_faq`/`reorder_faq`); el modelo rechaza etiquetas HTML y
  cifras de precio al guardar y la API vuelve a filtrar el HTML al leer. Sin escritura pública, sin ids secuenciales (`ref`
  es un ULID) y solo filas `is_published`; el idioma va en la ruta, nunca en una consulta armada con la entrada.
- **`contacto` (spam, enumeración, XSS, inyección de cabeceras, CSRF):** Turnstile en el servidor (acción y hostname),
  señuelo y cuatro límites (5/h por conexión con HMAC y IPv6 agrupada por /64, 3/h por correo con HMAC, 60/h en todo
  el sitio contando solo mensajes aceptados); respuesta 202 idéntica exista o no la dirección; texto guardado tal cual,
  escapado en el panel y enviado solo como `text/plain`; `nombre` y `email` sin `\r`/`\n`; sin cookies ni sesión, así que
  no hay CSRF que explotar, y CORS anuncia `POST` solo aquí, al origen exacto y sin credenciales. El aviso por correo
  no lleva datos personales: solo el enlace a la ficha del panel.
- **`chat` (SSRF, inyección de prompt, PII, abuso, fallo cerrado):** el destino es la configuración de n8n más una ruta
  constante, sin redirecciones: ningún campo ni cabecera del request participa, así que un 3xx es un fallo y no un salto
  a otro host. La pregunta va delimitada y escapada, con la regla re-afirmada después, y la respuesta de n8n se trata
  como dato no confiable (filtro de salida; los 21 jailbreaks reales de `tests/Asistente/eval/jailbreaks.yml` se
  contienen). La pregunta pasa por el anonimizador en fallo cerrado antes de armar el prompt, y ni el log ni la base
  guardan el texto de la pregunta o de la respuesta. Turnstile por mensaje, señuelo, 500 caracteres y cuatro límites con
  llaves HMAC (sin guardar la IP). Todo lo que no sale como dice el contrato es un 503 sin texto del modelo.

## Diferencias con el contrato del scaffold

- Prefijo `/api/v1/publico` (el preset usa `/api/v1`): el cliente Astro debe ajustar `HEFESTO_API_PREFIX`.
- Sin Bearer `read:ssg` ni Cloudflare Access: los datos son públicos.
- Sin `openapi.json` ni webhook de reconstrucción todavía (etapas siguientes); las dos escrituras son el contacto y el chat.
- Idioma por recurso (`contenido-es`, `contenido-en`, `faq-es`, `faq-en`), no por parámetro de consulta: la URL completa es la llave de
  caché del borde y de las rutas estáticas del build. `planes`, `estudio` y `legal` existen solo en español.
