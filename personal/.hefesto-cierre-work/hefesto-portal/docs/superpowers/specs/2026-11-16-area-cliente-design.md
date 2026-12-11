# Área de cliente por API (plan 8, primera rebanada) — diseño

Fecha: 2026-11-16 · Rama: `feature/claude-area-cliente` · Base: `feature/claude-contacto-endurecer`

## 1. Qué es el «plan 8» y qué hay escrito

No existe un plan 8 escrito en el repositorio (`docs/`, `docs/superpowers/`, `.superpowers/`) ni en las memorias. El
nombre viene de la hoja de ruta de la migración a «público en Astro + React por túnel, backoffice Filament tras la
VPN»: la fila 8 es «Portal: área de cliente de Inertia a Astro + React», descrita como una reescritura de 13
pantallas con pagos y MFA que va al final. Esta especificación es, por lo tanto, el primer documento del plan 8 y
solo cubre su primera rebanada del lado servidor.

### Lo que ve hoy un cliente autenticado (Inertia)

| Pieza | Dónde | Notas |
|---|---|---|
| Ingreso y salida | `routes/web.php` (`/ingresar`, `/cuenta/salir`), `Cuenta\IngresoController` | Blade. Tope por cuenta y por origen, mensaje único, hash ficticio, caja de tiempo, sin «Recordarme», rechaza a quien entra al panel |
| Registro, verificación de correo, recuperar clave | `routes/web.php`, `Cuenta\*` | Blade, con Turnstile y candado legal del registro |
| Segundo factor | `/verificar-mfa`, `Livewire\VerificarMfa`, middleware `mfa` | Código de 6 dígitos por correo, 10 min. Encendido para clientes (`routes/app.php`) |
| Inicio: «Mi sistema» | `App\MiSistemaController` | Estado del tenant leído del registro; el tenant sale de la membresía |
| «Mis sistemas», progreso | `App\MisSistemasController`, `App\ProgresoController` | Enlaces y sondeo del aprovisionamiento |
| Estudio: lista, detalle, pedir, pagar | `App\EstudioController` | El pedido se busca acotado a `user_id`; el de otro da 404 |
| Alta, acciones, marca, maquetas, descargas | resto de `routes/app.php` | Comandos a n8n, Flow, subidas, Turnstile |

Pila de `/app`: `web`, `auth`, `auth.session`, `verified`, `throttle:app`, `sesion.acotada`, `mfa`, «no-store»,
`ResolverTenantContext`.

## 2. Alcance de esta rebanada

Una API JSON autenticada en `/api/v1/cliente`, equivalente a lo que hoy da Inertia para:

1. estado de sesión, ingreso y salida;
2. segundo factor (pedir código y verificarlo), porque el portal ya lo exige a los clientes;
3. perfil;
4. inicio («Mi sistema») y el listado de pedidos de Estudio con su detalle.

No se toca el frontend, no se borra ninguna vista Inertia ni Blade, y las dos puertas (Blade y API) comparten
lógica y contadores.

## 3. Autenticación entre orígenes: decisión

El sitio Astro vive en otro origen que la API (por ejemplo `https://hefesto.cl` y `https://api.hefesto.cl`).

### Opciones

| | A. Cookie de sesión + CORS con credenciales | B. Tokens (Sanctum) |
|---|---|---|
| Instalado hoy | Sí: sesión en base, `web`, CSRF, `auth.session`, MFA, vida acotada | No: `laravel/sanctum` no está en `composer.json` |
| Dónde vive el secreto | Cookie `HttpOnly` + `Secure`: JavaScript no la lee | En memoria o `localStorage` del navegador: un XSS en el sitio se la lleva |
| Revocación | Ya resuelta: rotar la contraseña cierra las sesiones, 2 h de inactividad, 12 h absolutas, supresión borra sesiones | Hay que rehacerla para tokens |
| MFA | La marca vive en la sesión; se reutiliza | Hay que inventar «token a medio verificar» |
| Riesgo propio | CSRF (se cierra abajo) | Robo de token por XSS, sin mitigación equivalente |
| Requisito | Sitio y API bajo el mismo dominio registrable | Ninguno de dominio |

### Elegida: A

Cookie de sesión de primera parte, con estas condiciones:

- **Cookie solo del host de la API.** `SESSION_DOMAIN` queda vacío a propósito. Con `.hefesto.cl` la cookie
  viajaría a todos los subdominios, y los sistemas de los tenants (`<prefijo><subdominio>.<zona>`) pueden vivir ahí:
  un WordPress de tenant recibiría la sesión del portal.
- **`HttpOnly`, `Secure`, `SameSite=Lax`** (lo que ya hay). `Lax` alcanza porque sitio y API son el mismo *sitio*.
- **CORS con credenciales solo en `/api/v1/cliente`**, con lista exacta de orígenes (`AREA_CLIENTE_ORIGENES`), sin
  comodines, sin patrones; «*» se descarta. La API pública (`/api/v1/publico`) sigue sin credenciales: son dos
  configuraciones separadas, y por eso el CORS del área cliente va en un middleware propio y no en `config/cors.php`.
- **CSRF en tres capas.** `SameSite` no protege de un subdominio hermano (un tenant es «mismo sitio»), así que:
  1. toda escritura exige cabecera `Origin` dentro de la lista (un navegador no deja falsificarla); sin lista
     configurada, ninguna escritura pasa (falla cerrado);
  2. el token CSRF de Laravel (`X-CSRF-TOKEN`), que el sitio lee del cuerpo de `GET /sesion`; solo los orígenes de la
     lista pueden leer esa respuesta. No se usa la cookie `XSRF-TOKEN`: exigiría compartir cookie con el sitio;
  3. cuerpo `application/json`, que fuerza preflight.
- **Sin «Recordarme»**, como hoy.

Si César decide dominios distintos para sitio y API (no solo subdominios), la opción A deja de funcionar: los
navegadores bloquean cookies de terceros. En ese caso hay que rehacer esta decisión (ver §9).

### Límite conocido de las pruebas

El middleware CSRF de Laravel 13 (`PreventRequestForgery`) se salta a sí mismo cuando corre la suite. Las pruebas
cubren la capa 1 (origen); la capa 2 se comprueba a mano contra un servidor levantado.

## 4. Contrato

Prefijo `/api/v1/cliente`. Siempre JSON, siempre `Cache-Control: no-store`. Errores: `{error, message}` con texto
fijo (nunca el mensaje de la excepción); en validación se añade `fields` con los nombres de campo.

| Método y ruta | Sesión | Respuesta |
|---|---|---|
| `GET /sesion` | no | 200 `SesionData`. Abre sesión anónima y entrega `csrfToken` |
| `POST /sesion` `{email, password}` | no | 200 `SesionData` · 422 `credenciales_invalidas` · 422 `datos_invalidos` · 429 `demasiados_intentos` |
| `DELETE /sesion` | no | 204 siempre (idempotente) |
| `POST /segundo-factor/codigo` `{reenviar?: bool}` | sí | 202 `{enviado, correoEnmascarado}` · 429 |
| `POST /segundo-factor/verificar` `{code}` | sí | 200 `SesionData` · 422 `codigo_invalido` · 422 `codigo_anulado` · 429 |
| `GET /perfil` | sí + MFA + correo verificado | 200 `PerfilData` |
| `GET /mi-sistema` | ídem | 200 `MiSistemaData` (la misma clase que Inertia) |
| `GET /pedidos` | ídem | 200 `{pedidos: EstudioResumenData[]}` |
| `GET /pedidos/{uuid}` | ídem | 200 `EstudioDetalleData` con `pago: null` · 404 |

`SesionData`: `autenticado` (bool), `segundoFactor` (`no_requerido` · `pendiente` · `verificado`),
`correoVerificado` (bool), `csrfToken` (string). Sin nombre ni correo: eso es del perfil.

`PerfilData`: `nombre`, `correo`, `correoVerificado`, `tieneSistema`, `rol` (`owner` · `member` · null).

Códigos de estado comunes: 401 `no_autenticado` · 401 `sesion_expirada` · 403 `segundo_factor_pendiente` ·
403 `correo_sin_verificar` · 403 `no_permitido` (personal del panel) · 403 `origen_no_permitido` · 404
`no_encontrado` · 419 `csrf` · 429 `demasiadas_peticiones`.

Los tipos TypeScript salen de las Data classes (`typescript:transform`), nunca a mano.

## 5. Seguridad

- **Enumeración de cuentas.** Correo inexistente, contraseña mala y cuenta del personal dan la misma respuesta
  (mismo estado, mismo cuerpo) y el mismo tiempo: una comparación de hash siempre y caja de tiempo mínima. El tope
  por cuenta se cuenta también para correos que no existen. `GET /sesion` no dice nada de ninguna cuenta.
- **Fuerza bruta.** Los contadores son los de la puerta Blade (5 fallos por cuenta por minuto, 20 por conexión): un
  atacante no duplica cupo alternando puertas. La llave por conexión pasa a `LlaveDeConexion` (IPv6 por /64, HMAC).
  El segundo factor conserva sus topes (5 por minuto, 5 por código, 20 por día, 3 reenvíos cada 5 min, 5 códigos
  cada 30 min), con las mismas llaves que la pantalla Livewire.
- **IDOR.** Ninguna ruta recibe `tenant_uuid`, `client_id` ni `user_id`. El tenant sale de la membresía
  (`ResolverTenantContext`). El pedido se busca acotado a `user_id` y además pasa por la policy de dueño; el de otro
  responde 404 idéntico al inexistente.
- **Personal del panel.** Comparte el guard `web`; no entra por esta puerta y, si llega con una sesión del panel,
  recibe 403.
- **PII en registros.** Ningún registro lleva correo, nombre ni contraseña: solo ids internos y la clase del error.
- **SSRF.** Ningún endpoint hace peticiones a un destino que venga del cliente.
- **Sesión fijada.** La sesión se regenera al ingresar y se invalida al salir.
- **Ley 21.719.** No se recogen datos nuevos; el perfil devuelve al titular sus propios datos; los límites cuentan
  con HMAC, sin guardar direcciones.

## 6. Diseño

- **Una sola lógica por regla, dos puertas.** Se extraen `AutenticadorDeClientes` (credenciales y topes) y
  `SegundoFactorPorCorreo` (emitir, reenviar, verificar) y las usan la puerta Blade/Livewire y la API. `ConsultarMiSistema`
  arma `MiSistemaData` para Inertia y para la API.
- **Un solo middleware de segundo factor.** `mfa` aprende a responder JSON 403 en `/api/v1/cliente` en vez de
  redirigir, y exime las rutas de sesión y de segundo factor. Así el candado «ninguna ruta de `api/` sin `mfa`»
  sigue en pie sin tocarlo. `sesion.acotada` responde 401 JSON en ese prefijo.
- **Policy de dueño.** `StudioRequestPolicy::verComoDueno`: el pedido es de quien lo creó. Las demás acciones de esa
  policy siguen siendo las del panel.

## 7. Archivos compartidos con otros carriles que se tocan

`bootstrap/app.php` (grupo, rutas, errores, CORS), `app/Providers/AppServiceProvider.php` (un limitador),
`.env.example` (una variable), `resources/js/consola/types/generated.d.ts` (regenerado). No se tocan
`routes/api-publica.php`, `config/cors.php` ni `docs/API-PUBLICA.md`: el contrato va en `docs/API-CLIENTE.md`.

## 8. Fuera de alcance

Registro, verificación de correo y recuperación de clave por API (dependen de Turnstile en otro host y del candado
legal); «Mis sistemas», progreso, alta, acciones, marca, maquetas, subidas y descargas; todo pago (anticipo, saldo,
Flow, cambio de tarjeta); crear pedidos; el cliente Astro/React; la entrada por túnel y el DNS.

## 9. Decisiones que son de César

1. **Hosts.** Origen del sitio y host de la API. La opción A exige el mismo dominio registrable. Mientras
   `AREA_CLIENTE_ORIGENES` esté vacío, la API no acepta escrituras.
2. **Zona de los tenants.** Si los sistemas de tenants cuelgan del mismo dominio que el portal, conviene moverlos a
   otro dominio registrable o aceptar el riesgo residual (queda cubierto por origen + token, no por `SameSite`).
3. **MFA de clientes.** Sigue encendida (regla del ecosistema). La spec del portal la dejaba opcional en v1.
4. **Pagos.** Flow hoy; Transbank, precios y montos no se tocan. El detalle del pedido sale sin bloque de pago
   hasta que se decida cómo se paga desde el sitio nuevo.
5. **Textos legales.** Registro y pedidos nuevos siguen tras el candado legal; no se abren por API.
6. **Turnstile en el ingreso.** Hoy el ingreso Blade no lo lleva; la API tampoco. Si se quiere, hay que admitir el
   host del sitio en el verificador (pendiente ya anotado por el carril del sitio Astro).
