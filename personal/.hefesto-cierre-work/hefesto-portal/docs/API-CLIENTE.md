# API autenticada del área de cliente — `/api/v1/cliente`

La puerta que usa el sitio nuevo (Astro + React) para hablar con el portal
cuando el cliente ya tiene sesión. Habla JSON y usa la **cookie de sesión** del
portal: no hay tokens, no hay `Authorization`, no hay Sanctum.

No es la API pública (`/api/v1/publico`, sin sesión y sin credenciales): son
dos contratos distintos, con dos configuraciones de CORS distintas, y esta
exige credenciales.

## Endpoints

| Método | Ruta | Sesión | Respuesta |
|---|---|---|---|
| GET | `/api/v1/cliente/sesion` | no | `{autenticado, segundoFactor, correoVerificado, csrfToken}` |
| POST | `/api/v1/cliente/sesion` | no | 200 `{autenticado, segundoFactor, correoVerificado, csrfToken}` |
| DELETE | `/api/v1/cliente/sesion` | no | 204 sin cuerpo |
| GET | `/api/v1/cliente/perfil` | sí | `{nombre, correo, correoVerificado, tieneSistema, rol}` |
| POST | `/api/v1/cliente/segundo-factor/codigo` | sí | 202 `{enviado, correoEnmascarado}` |
| POST | `/api/v1/cliente/segundo-factor/verificar` | sí | 200 `{autenticado, segundoFactor, correoVerificado, csrfToken}` |
| GET | `/api/v1/cliente/mi-sistema` | sí | `{tieneSistema, registroDisponible, tenant, suscripcion, marca}` |
| GET | `/api/v1/cliente/pedidos` | sí | `{pedidos[]}` |
| GET | `/api/v1/cliente/pedidos/{pedido}` | sí | el detalle del pedido (`pago` en `null`) |

`segundoFactor` es `no_requerido` (el segundo factor está apagado), `pendiente`
o `verificado`. `csrfToken` es el testigo de formularios de la sesión: el
sitio lo lee en `GET /api/v1/cliente/sesion` y lo manda en `X-CSRF-TOKEN` en
las escrituras.

### Cuerpos

- `POST /api/v1/cliente/sesion`: `{email, password}` (los dos obligatorios;
  `remember` se ignora: esta API no emite cookie de recordar). Responde igual
  —`422 credenciales_invalidas`— para una contraseña mala, un correo que no
  existe y una cuenta del personal del panel.
- `POST /api/v1/cliente/segundo-factor/codigo`: cuerpo opcional `{reenviar:
  true}` para pedir un código nuevo en vez de reutilizar el vigente.
- `POST /api/v1/cliente/segundo-factor/verificar`: `{code}` (6 dígitos).
  El código **nunca** viaja en una respuesta, ni con `mfa.show_code` encendido.

### Errores

Siempre `{"error": "<código>", "message": "<texto fijo>"}` con
`Cache-Control: no-store`. El 422 de validación agrega `fields` con los
**nombres** de los campos que fallaron (nunca sus valores). El mensaje nunca
es el de la excepción.

| Estado | `error` | Cuándo |
|---|---|---|
| 401 | `no_autenticado` | Sin sesión |
| 401 | `sesion_expirada` | La sesión superó su vida máxima y se cerró: hay que volver a ingresar |
| 403 | `segundo_factor_pendiente` | El segundo factor está pendiente |
| 403 | `correo_sin_verificar` | El correo del cliente no está verificado |
| 403 | `no_permitido` | El personal del panel no usa esta API |
| 403 | `origen_no_permitido` | El `Origin` no está en la lista, o una escritura vino sin `Origin` |
| 404 | `no_encontrado` | Ruta, pedido o recurso inexistente (el pedido ajeno responde igual) |
| 419 | `csrf` | Venció el testigo de formularios |
| 422 | `datos_invalidos` | Cuerpo inválido (`fields` con los nombres de campo) |
| 422 | `credenciales_invalidas` | Credenciales incorrectas |
| 422 | `codigo_invalido` | El código del segundo factor es incorrecto o venció |
| 422 | `codigo_anulado` | El código quedó anulado por demasiados intentos |
| 429 | `demasiados_intentos` | Tope de intentos (trae `Retry-After`) |
| 429 | `demasiadas_peticiones` | Tope de peticiones (trae `Retry-After`) |
| otro 4xx/5xx | `error_http` | Cualquier otro error HTTP (p. ej. 405 método no admitido); el estado es el real y el mensaje es fijo |
| 500 | `error_interno` | Cualquier fallo que no sea un error HTTP, sin detalle |

Cuando más de una compuerta falla a la vez, manda la primera en este orden:
`sesion_expirada` (la sesión se cerró), `no_permitido` (es personal del panel),
`correo_sin_verificar`, y recién después `segundo_factor_pendiente`. O sea:
al sitio le dicen primero qué tiene que arreglar de la cuenta, y solo después
que le falta el segundo factor.

## Cómo se autentica el sitio

1. El sitio abre el ingreso: `POST /api/v1/cliente/sesion` con
   `credentials: 'include'`. El portal responde con la cookie de sesión.
2. Cada llamada lleva `credentials: 'include'`: la cookie viaja sola, sin
   token en el cuerpo ni en la cabecera.
3. Cada escritura lleva además `X-CSRF-TOKEN`, con el valor que devolvió
   `GET /api/v1/cliente/sesion` (o el que devuelva la página). Sin él, el
   `web` del portal responde `419 csrf`.
4. Cada llamada lleva `Origin` con el dominio del sitio. Si no está en
   `AREA_CLIENTE_ORIGENES`, la respuesta es `403 origen_no_permitido` y no
   trae cabeceras `Access-Control-*`.
5. El CORS con credenciales lo concede el portal, no el navegador: el origen
   tiene que estar en la lista exacta. `*` no sirve (con credenciales el
   navegador lo rechaza) y el portal lo descarta aunque alguien lo escriba.

## Configuración

| Variable | Qué hace | Por omisión |
|---|---|---|
| `AREA_CLIENTE_ORIGENES` | Orígenes admitidos, separados por coma; cada uno es un origen exacto (p. ej. `https://hefesto.cl`, sin ruta ni barra; `http` solo para `localhost`, `127.0.0.1` y `[::1]`). `*`, comodines, credenciales, IP y `http` público se descartan, y en producción una entrada descartada o local impide arrancar. Vacío = ningún origen: **mientras no se configure, no pasa ninguna escritura** (falla cerrado). | vacío |
| `AREA_CLIENTE_POR_MINUTO` | Peticiones por minuto: por usuario cuando hay sesión y por conexión cuando no la hay (IPv6 agrupada por /64, llave con HMAC). | 120 |

### Mismo dominio registrable

La cookie de sesión y el testigo de formularios viven en el portal, así que el
sitio tiene que estar en el **mismo dominio registrable** que el portal (por
ejemplo `hefesto.cl` y `app.hefesto.cl`). `SESSION_DOMAIN` va **vacío** (en
`.env.example`, `null`: la cookie es del host que la emite) y
`SESSION_SECURE_COOKIE` en `true` cuando el sitio va por HTTPS. Un sitio en
otro dominio no puede usar esta API con cookies: habría que cambiar el modelo
de autenticación, no la configuración.

## Seguridad (revisión por vector)

- **IDOR:** el tenant sale de la **membresía** (`ResolverTenantContext`), nunca
  de un parámetro: `tenant_uuid`, `client_id`, `user_id` o una cabecera del
  request no cambian el sistema que se consulta. Los pedidos se buscan
  acotados al usuario de la sesión y además pasan por la regla de dueño
  (`StudioRequestPolicy::verComoDueno`); el pedido de otro responde `404`
  con el mismo cuerpo que uno que no existe, así que no se confirma que
  exista.
- **Enumeración de cuentas:** el ingreso responde igual para una contraseña
  mala, un correo inexistente y una cuenta del personal del panel
  (`422 credenciales_invalidas`); el detalle del pedido no se distingue del
  que no existe; los correos de las respuestas van enmascarados
  (`an•••@ejemplo.cl`).
- **Fuerza bruta:** topes compartidos con la puerta Blade: 5 intentos por
  cuenta y 20 por conexión para el ingreso, 5 por minuto y 20 por día para el
  segundo factor, 3 reenvíos de código cada 5 minutos. Un tope agotado
  responde `429` **sin comparar la contraseña** y con `Retry-After`.
- **CSRF:** dos capas. La del `web` de Laravel (el testigo `X-CSRF-TOKEN` de
  la sesión) y la del control de origen: las escrituras sin `Origin`, o con
  un `Origin` que no está en la lista, se rechazan con `403`.
- **CORS:** con credenciales solo para los orígenes de la lista, con `Vary:
  Origin`, y sin ninguna cabecera `Access-Control-*` para un origen ajeno. La
  API pública sigue sin credenciales (configuración aparte).
- **PII en los registros:** ningún `Log::` de esta API lleva correo, nombre,
  contraseña ni código: solo ids internos y la clase del error. El código del
  segundo factor tampoco se escribe en un registro.
- **SSRF:** ningún endpoint hace peticiones salientes decididas por el
  cliente; el registro de tenants sale de configuración y se lee por
  membresía.
- **Scope:** el personal del panel no entra por esta API (`SoloClientes`), y
  el segundo factor y el correo verificado son obligatorios para los datos.

## Fuera de esta rebanada

Registro, verificación de correo y recuperación de contraseña; «Mis
sistemas», progreso, alta, acciones, marca, maquetas, subidas y descargas;
todo lo de pagos (el detalle del pedido va con `pago: null`); crear o
modificar pedidos.
