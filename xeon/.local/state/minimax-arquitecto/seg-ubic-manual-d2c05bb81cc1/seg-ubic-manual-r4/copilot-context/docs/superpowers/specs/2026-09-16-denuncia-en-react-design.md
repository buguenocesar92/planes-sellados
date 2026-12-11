# Fase 2: la denuncia ciudadana en Inertia + React

Fecha: 2026-09-16 · Estado: aprobado en brainstorming, pendiente de plan · Decide: César

**Dependencia:** este documento es sólo diseño. Su implementación **no empieza hasta que la Fase 1
(`feat/nivelar-con-scaffold`, PR #29) esté mergeada en `develop`**: todo lo que acá se da por
existente —la consola Inertia, `HandleInertiaRequests`, la lista blanca de Ziggy, Pennant, el
módulo `sitio`— llega con esa rama. Por eso esta rama (`feat/denuncia-en-react`) sale de
`origin/develop` y no de la Fase 1: hoy no comparte código con ella, sólo la precede.

## 1. Qué se construye

La denuncia ciudadana (`/denuncia`) —la puerta por la que un vecino avisa a Seguridad Pública— pasa
de Blade + Alpine a Inertia + React + TypeScript, con un **camino de respaldo sin JavaScript** que
va al mismo controlador, el mismo Form Request y el mismo throttle.

Hoy esa pantalla es un formulario de una sola vista hecho a mano: un componente Alpine
(`resources/js/denuncia.js:10-97`) montado con `x-data` sobre una vista Blade
(`resources/views/denuncia/formulario.blade.php:16`) que envía por `fetch` a `POST /denuncia`
(`resources/js/denuncia.js:56-95`) y pinta la respuesta JSON del controlador
(`app/Http/Controllers/DenunciaCiudadanaController.php:108-111`). No hay Livewire en ninguna
superficie del vecino: la migración no porta componentes, reimplementa un formulario.

### Entra en la Fase 2

1. `/denuncia` servida por Inertia + React, con Data classes y tipos generados desde PHP.
2. `/denuncia/sin-javascript`: el mismo formulario en Blade, sin una línea de JS, enlazado desde un
   `<noscript>` en la página React.
3. Un **Form Request único** (`RegistrarDenunciaRequest`), extraído de la validación que hoy vive
   inline en el controlador (`DenunciaCiudadanaController.php:59-73`), compartido por los dos
   caminos, con un test de paridad que lo afirma.
4. **Antiabuso propio**: campo señuelo invisible y tiempo mínimo de llenado, comprobados en el
   servidor y compartidos por los dos caminos.
5. **La política de contenido de `/denuncia` se endurece**: al salir Alpine se le quita
   `'unsafe-eval'` (hoy se lo concede `PoliticaConAlpine`, `routes/web.php:253-259`).
6. Un **middleware de Inertia propio para la superficie pública**, con props compartidas distintas
   de las de la consola y **sin Ziggy**.
7. La regla de arquitectura «Inertia sólo en `/consola`» se reescribe, y con ella su candado.

### Queda fuera, explícitamente

**La consulta de folio (`/consultar`) y la ubicación del afectado (`/ubicacion/{token}`) se quedan
en Blade.** No es pereza ni falta de alcance: hoy las dos funcionan **sin una sola línea de
JavaScript** —`/consultar` es un `<form method="POST">` con recarga completa y errores por
`$errors` de sesión; `/ubicacion/{token}` es un `<script nonce>` de doce líneas que llama a
`navigator.geolocation` y hace `submit()` de un formulario oculto— y en una superficie ciudadana
eso es una virtud, no una deuda. Migrarlas a React sería cambiar dos pantallas que ya funcionan en
cualquier teléfono viejo, con cualquier conexión y con cualquier lector de pantalla, por dos
pantallas que dependen de que un bundle cargue. La denuncia se migra porque **sí** tiene estado de
cliente real (geolocalización, envío asíncrono, errores por campo); esas dos no tienen ninguno.

Tampoco entra: la portada (`/`, ya migrada a Blade estático en la Fase 1), `/offline`, el panel
Filament, la capa de terreno (eso es Fase 3), el modelo `Incidente`, el evento `IncidenteCreado`,
el catálogo `TipoIncidente`, el plazo de conservación ni el texto del aviso de privacidad.

## 2. Decisiones tomadas

1. **Sólo se migra la denuncia.** Ver arriba. `/consultar` y `/ubicacion/{token}` se quedan en
   Blade y siguen bajo `PoliticaDelSitio` (sin `unsafe-eval`, que es donde ya están).
2. **Respaldo sin JavaScript, no degradación elegante.** La página React lleva un `<noscript>` que
   enlaza a `/denuncia/sin-javascript`, una ruta hermana en Blade con el mismo formulario. Los dos
   caminos hacen `POST /denuncia`: mismo controlador, mismo Form Request, mismo limitador. La
   validación y los límites viven en el servidor, una sola vez. Un test de paridad lo fija, porque
   la forma en que esto se pudre es que alguien agregue un campo en React y se olvide del otro.
3. **Antiabuso propio, sin terceros.** Campo señuelo invisible más tiempo mínimo de llenado, ambos
   comprobados en el servidor. **Nada de CAPTCHA ni de Turnstile**: meter a un tercero en el camino
   de un canal de denuncias municipal significa mandarle a ese tercero la IP y la huella del
   navegador de cada vecino que denuncia, lo que exige base de licitud y evaluación bajo la Ley
   21.719 —y además exige JavaScript, que es justo lo que el camino de respaldo no tiene—.
4. **Se rompe a propósito la regla de la Fase 1.** Hoy el repo declara, en su `CLAUDE.md` y en
   `tests/Feature/Consola/InertiaVaSoloEnLaConsolaTest.php`, que Inertia vive **sólo** en
   `/consola`. La Fase 2 la invalida. La regla nueva:

   > Inertia vive en `/consola` y en la denuncia ciudadana. **Nunca dentro de una página Livewire o
   > Filament**, y nunca mitad React y mitad Blade en la misma pantalla.

   El motivo de la prohibición no era «Inertia es peligroso»: era que el morphing de Livewire y el
   ciclo de vida de React se pisan el mismo DOM, y que `HandleInertiaRequests` colgado del grupo
   `web` publicaría permisos y el mapa de rutas en cada respuesta del sistema. Las dos razones
   siguen en pie y el candado nuevo las sigue midiendo; lo que cambia es que la lista de superficies
   Inertia pasa de una a dos, enumeradas.
5. **Se quita `'unsafe-eval'` de `/denuncia`.** Verificado: hoy las dos rutas de denuncia llevan
   `AddCspHeaders::class.':'.PoliticaConAlpine::class` (`routes/web.php:253-259`), y esa política
   añade `Keyword::UNSAFE_EVAL` a `script-src` (`app/Support/Csp/PoliticaConAlpine.php:28-33`)
   porque Alpine compila cada expresión con `new AsyncFunction()`. Sin Alpine no hace falta:
   `/denuncia` y `/denuncia/sin-javascript` pasan a `PoliticaDelSitio` —`script-src 'self'
   'nonce-…'`, la política por omisión del sistema—. `PoliticaConAlpine` **no se borra**: sigue
   siendo la de `/terreno`, que monta Alpine hasta la Fase 3.
6. **La denuncia no se cachea.** Ver §3.5.
7. **Interruptor de Pennant y vuelta atrás sin redeploy.** Ver §3.9.

## 3. Cómo queda cada pieza

### 3.1 Rutas y middleware

Las rutas se quedan en `routes/web.php`, donde ya están, y **no** se mueven a un archivo propio
como hizo la consola: la denuncia necesita sesión y CSRF, o sea el grupo `web`, que ya tiene. Un
`routes/publico.php` cargado desde el `then:` obligaría a redeclarar `web` para no ganar nada.

| Ruta | Verbo | Middleware |
|---|---|---|
| `denuncia` | GET `/denuncia` | `throttle:lectura-publica`, CSP `PoliticaDelSitio`, sin caché, `HandleInertiaRequestsPublico` |
| `denuncia.sin-js` | GET `/denuncia/sin-javascript` | `throttle:lectura-publica`, CSP `PoliticaDelSitio`, sin caché |
| `denuncia.registrar` | POST `/denuncia` | `throttle:denuncia-ciudadana`, CSP `PoliticaDelSitio`, sin caché, `HandleInertiaRequestsPublico` |

El limitador `denuncia-ciudadana` (`app/Providers/AppServiceProvider.php:384-392`) **no se toca**:
sigue siendo 30/min por IP más 3/min y 10/hora por RUT normalizado, y sigue leyendo
`$request->input('rut')`, que funciona igual venga el cuerpo de `useForm` de Inertia o de un
`<form>` clásico. `lectura-publica` (`AppServiceProvider.php:361`) tampoco. Ningún limitador nuevo
se define en archivos de rutas: producción corre `route:cache` y no los cargaría.

`HandleInertiaRequestsPublico` va en el POST además del GET porque Inertia necesita ver la
redirección de vuelta para convertir los errores de validación en la prop `errors`.

### 3.2 Un controlador, un Form Request, una respuesta para los dos caminos

Hoy el controlador valida inline (`DenunciaCiudadanaController.php:59-73`) y devuelve `201` con un
JSON (`:108-111`) que sólo el `fetch` de Alpine sabe leer. Las dos cosas cambian:

- **`App\Http\Requests\RegistrarDenunciaRequest`**: se le mueve, tal cual, la validación de
  `:59-73` —`tipo_incidente_id`, `descripcion` (min 10, max 2000), `rut` con `RutValido`,
  `telefono`, `direccion`, `latitud`/`longitud` acotadas al bbox de `config('despacho.bbox')`— más
  sus mensajes en español, más las dos comprobaciones antiabuso de §3.6. La revalidación del tipo
  contra el scope `paraCiudadano()` (`:79-85`) se queda en el controlador o baja a una regla: lo
  que no puede es duplicarse.
- **La respuesta pasa a ser una redirección con flash**, para los dos caminos y por el mismo
  código. Es el contrato de Inertia y también el de un formulario Blade clásico: un `302` con
  errores en sesión lo entiende el navegador sin JS *y* lo convierte Inertia en la prop `errors`.
  En el camino feliz, el controlador guarda `folio` y `mensaje` en flash y redirige al formulario
  del que vino —`route('denuncia')` si la petición trae la cabecera `X-Inertia`, si no
  `route('denuncia.sin-js')`—, y esa pantalla pinta la confirmación. El destino sale de una lista
  cerrada de dos rutas nombradas; no se construye con nada que mande el cliente.
- **El `201` con JSON se retira.** Nadie más lo consume: `resources/js/denuncia.js` se borra junto
  con `resources/views/denuncia/formulario.blade.php` y su entrada de `vite.config.js`. Los casos
  de `tests/Feature/CanalCiudadanoTest.php` que hoy hacen `postJson` y leen `$respuesta->json('folio')`
  se reescriben contra la redirección y la sesión flash; ninguno se borra y ninguna afirmación de
  dominio cambia (entra como `sin_confirmar`, origen ciudadano, RUT y teléfono cifrados, IP
  hasheada, el cliente no decide estado ni prioridad).

**El test de paridad** (`ParidadDeLosDosCaminosDeDenunciaTest`) afirma tres cosas:

1. Las dos rutas GET publican exactamente el mismo conjunto de campos editables: la lista de
   `name`/`id` del formulario Blade coincide con la lista que declara la Data class del formulario
   React. Un campo nuevo en un lado y no en el otro rompe el test.
2. Una denuncia idéntica enviada por los dos caminos produce el mismo `Incidente` (mismos
   atributos guardados, mismo estado, mismo origen) y el mismo folio correlativo.
3. Las dos rutas POST resuelven al **mismo** controlador, con el **mismo** Form Request y el
   **mismo** limitador declarado —comprobado sobre la ruta registrada, no sobre el texto del
   archivo—. Sólo hay una ruta POST, y este caso existe para que siga habiendo una sola.

### 3.3 Inertia sin sesión: qué ve un visitante anónimo

Éste es el problema de verdad de la Fase 2. Todo el molde de la consola se diseñó para un operador
autenticado: `HandleInertiaRequests` comparte `auth.usuario` con los permisos del usuario y `ziggy`
con la lista blanca de rutas de la consola. Nada de eso puede viajar a una superficie pública.

**Se crea un segundo middleware, `App\Http\Middleware\HandleInertiaRequestsPublico`**, y no se
reutiliza el de la consola con condicionales. El motivo es el mismo que justifica que la lista de
Ziggy sea `only` y no `except` (`config/ziggy.php`): un `if (auth()->check())` dentro de un
`share()` compartido es una pieza que alguien puede invertir sin querer, y el borde de salida de
datos de la superficie pública no puede depender de que un condicional esté bien escrito. Dos
clases, dos contratos, dos candados.

Qué comparte, enumerado y cerrado:

| Prop | Contenido | Por qué |
|---|---|---|
| `errors` | lo que aporta `parent::share()` | Contrato de Inertia: sin él, un 422 no pinta nada |
| `app.nombre` | `config('app.name')` | Título y encabezado |
| `flash.exito`, `flash.error` | texto, leído con `get()` y no `pull()` | Mensajes tras la redirección |

Qué **no** viaja nunca, y el candado lo mide por ausencia:

- **`auth`, en cualquier forma.** Ni el usuario, ni `null`, ni un booleano «hay sesión». Un
  funcionario con la sesión abierta que entre a `/denuncia` no debe encontrar en el HTML ni un dato
  de su cuenta ni el catálogo de sus permisos, y un vecino no debe poder deducir del HTML si el
  navegador que usa tiene sesión de funcionario.
- **`ziggy`, entera.** La denuncia necesita exactamente tres direcciones —el POST, el camino sin
  JS y el enlace a la consulta de folio— y las recibe como props de página, calculadas con `route()`
  en el servidor. Publicar el mapa de rutas a un visitante anónimo es regalarle el plano de la
  superficie de ataque a cualquiera que abra la URL más indexada del sistema, y es exactamente lo
  que `config/ziggy.php` explica que no se hace ni con los operadores. `ziggy-js` no se importa en
  el bundle público.
- **Nada del dominio.** Ni incidentes, ni contadores, ni la última denuncia recibida.

**Vista raíz propia y bundle propio.** `resources/views/publico.blade.php` (`$rootView = 'publico'`)
con sus dos entradas de Vite, `resources/css/publico.css` y `resources/js/publico/app.tsx`,
declaradas junto a las demás en `vite.config.js` —que se fusiona a mano, nunca se copia, como fijó
la Fase 1—. No se reusa `resources/views/consola.blade.php`: compartir la vista raíz significa
compartir el bundle, y el bundle de la consola contiene las pantallas del operador. La vista raíz
pública copia de la de la consola lo que sí aplica —sin un solo `<script>` en línea, sin `@routes`,
`color-scheme` en `<meta>` para que la primera pintura no destelle— y agrega el `<noscript>` de
§3.7.

Estructura, calcada de la de la consola: `app/Data/Publico/*` para las Data classes,
`resources/js/publico/{app.tsx,pages/,components/,types/}`, tipos generados con
`npm run types:generate` y vigilados por el mismo mecanismo que
`tests/Feature/Consola/TiposGeneradosAlDiaTest.php`. Las convenciones de código, foco, teclado,
contraste y animación las manda la skill `inertia-react-design`; donde esa skill y este repo
difieran (el repo usa `pages/` y `types/generated.d.ts`, y una lista blanca de Ziggy enumerada ruta
a ruta en vez de `consola.*`), manda lo que ya está escrito en el repo y verificado por sus
candados.

### 3.4 Datos personales (Ley 21.719)

La migración **no afloja nada**. Lo que hay hoy, verificado:

| Dato | Cómo se guarda | En la Fase 2 |
|---|---|---|
| RUT del denunciante | `reportante_rut_norm`, cast `EncryptedSeguro`, IV aleatorio | Igual |
| Teléfono | `reportante_telefono`, cast `EncryptedSeguro` | Igual |
| Dirección (texto libre) | en claro | Igual |
| Latitud / longitud | en claro | Igual |
| IP | `ip_hash`, HMAC-SHA256 con `config('app.key')` (`DenunciaCiudadanaController.php:101`) | Igual |

Y la regla de salida: **la Data class no publica de vuelta al navegador nada que hoy no se
publique**. Hoy el vecino recibe `folio` y un mensaje genérico, y nada más. En la Fase 2:

- `App\Data\Publico\FormularioDeDenunciaData` lleva sólo lo que la pantalla necesita para dibujarse:
  la lista de tipos ofrecibles al ciudadano (`id`, `nombre`, ya filtrada por el scope
  `paraCiudadano()`), los textos de privacidad leídos de `config('privacidad.*')` y
  `config('despacho.denuncia_conservacion_dias')`, las tres URLs de §3.3 y el testigo antiabuso de
  §3.6.
- `App\Data\Publico\DenunciaRecibidaData` lleva `folio` y `mensaje`. Nada más: ni el id del
  incidente, ni su estado interno, ni la prioridad que le asignó el catálogo, ni la patrulla.
- **El bbox de la comuna no se publica.** Hoy vive sólo en el servidor
  (`config('despacho.bbox')`) y ahí se queda: la pantalla no lo necesita —el servidor valida— y
  mandarlo sería publicar un dato de configuración operativa a cambio de nada. El mensaje de error
  «La ubicación está fuera de la comuna de Graneros» ya existe y basta.
- **Ninguna Data class hace `toArray()` de un modelo.** El candado equivalente a
  `tests/Feature/Consola/PropsDeLaConsolaSonDataTest.php` se extiende a `app/Data/Publico`.

**El aviso de privacidad está marcado en el propio código como BORRADOR pendiente de aprobación
jurídica municipal** (`config/privacidad.php:12-24`: quién es el responsable formal del tratamiento,
la base de licitud exacta y si el RUT debe seguir siendo obligatorio para toda denuncia lo decide la
Municipalidad, no este repositorio). **Este spec no lo aprueba y la Fase 2 no lo redacta.** Lo que
sí hace la Fase 2 es no empeorarlo: el texto se sigue leyendo de `config('privacidad.*')` en el
servidor y se pasa como prop, nunca se escribe dentro de un `.tsx`, para que cambiarlo siga siendo
editar un archivo de configuración o una variable de entorno y no un despliegue de frontend. Queda
en §8 como pendiente con dueño.

### 3.5 Caché y nonce

La portada de la Fase 1 se sirve cacheable —`cache.headers:public;max_age=300;s_maxage=300;etag` en
el grupo `sitio` de `bootstrap/app.php`— y para eso el `PortadaController` tuvo que calcular el ETag
sobre el HTML **con el nonce quitado**, porque el nonce cambia en cada petición y si no el `304` no
llegaba nunca.

**La denuncia no repite ese ejercicio: `/denuncia`, `/denuncia/sin-javascript` y `POST /denuncia`
responden `Cache-Control: private, no-store` explícito, y no entran al grupo `sitio`.** Tres motivos,
cualquiera de ellos suficiente:

1. **El nonce.** La página React lleva nonce de CSP. Una respuesta con nonce y `Cache-Control:
   public` guardada en un proxy compartido le sirve a todos los visitantes siguientes el nonce de
   uno solo: el valor deja de ser único por petición y una inyección puede reutilizarlo, que es
   exactamente lo que el nonce venía a impedir.
2. **El token CSRF y la sesión.** El formulario lleva token CSRF y la respuesta emite cookie de
   sesión. Cachear eso en un proxy es repartir la sesión de un visitante entre todos.
3. **La confirmación con folio.** La pantalla de «aviso recibido» muestra el folio del vecino, leído
   de flash. Es un dato que no puede quedar en la caché del navegador de un equipo compartido ni
   repintarse con «Atrás».

El sistema ya tiene `SinCacheParaAutenticados`, pero es condicional a que haya sesión autenticada
(por eso la Fase 1 lo conservó frente al del scaffold): acá hace falta incondicional. Se aplica con
el mecanismo que ya usa el sistema —el middleware `cache.headers`, o un middleware propio si esa
combinación no expresa `no-store`— y el candado mide **la cabecera de la respuesta**, no el
mecanismo.

### 3.6 Antiabuso: señuelo y tiempo mínimo

Hoy la única barrera contra un script que inunde el canal es el throttle. Se le suman dos, baratas y
sin terceros, comprobadas **en el servidor** dentro de `RegistrarDenunciaRequest` y por tanto
idénticas en los dos caminos:

- **Campo señuelo.** Un campo de texto que un humano nunca ve ni enfoca, con un nombre plausible que
  no es ninguno de los reales. Si llega con contenido, la petición se rechaza. Se esconde **fuera de
  pantalla con CSS**, no con `required` ni con validación de cliente, y lleva `aria-hidden="true"`,
  `tabindex="-1"`, `autocomplete="off"` y una etiqueta asociada que diga que no se complete: un
  señuelo que atrapa a un lector de pantalla es una barrera de accesibilidad, no una de seguridad.
- **Tiempo mínimo de llenado.** El GET del formulario inserta un testigo con la marca de tiempo del
  render, **firmado por el servidor** (`Crypt::encryptString`), en un campo oculto. El POST lo
  descifra y exige que hayan pasado al menos unos segundos y no más de un par de horas. Sin firma el
  campo sería un número que el cliente elige; firmado, el cliente no puede fabricarlo.

Qué **no** hacen, dicho para que nadie se confíe: no frenan a un atacante que pida el formulario,
espere y conteste —para eso está el throttle por IP y por RUT, que no se toca—. Frenan al bot
trivial que hace POST directo al endpoint, que es la mayoría del ruido. El rechazo es un error de
validación normal en un campo real («no pudimos procesar el envío, intentá de nuevo»), nunca un
mensaje que le diga al bot cuál de las dos comprobaciones lo detectó.

### 3.7 Indexación y SEO

`/denuncia` es una de las tres rutas que el sistema **sí** indexa a propósito
(`config('sitio.rutas_indexables')`, y el comentario en la vista actual lo argumenta: una dirección
que no aparece en un buscador es una dirección que nadie teclea). Una página Inertia sin renderizado
en servidor entrega al rastreador un `<div>` vacío. Riesgo real, y se cubre así:

- El `<noscript>` de la vista raíz pública **no es un aviso, es contenido**: el encabezado, el
  párrafo que explica para qué sirve la página, el número de emergencia y el enlace a
  `/denuncia/sin-javascript`. Es lo que ve un rastreador que no ejecuta JS y lo que ve un vecino con
  el JS bloqueado.
- `/denuncia/sin-javascript` lleva `noindex` y una canónica apuntando a `/denuncia`, para no
  competir como contenido duplicado con la URL que la gente busca.
- **Inertia SSR se descarta**: obliga a un proceso Node vivo junto a Octane en el VPS municipal, con
  su arranque, su supervisión y su modo de fallar, a cambio de una página. Si Search Console
  mostrara que `/denuncia` se cae del índice, se reabre esa decisión en su propio frente.

### 3.8 El candado de Inertia, reescrito

Tres archivos de la Fase 1 expresan hoy la regla vieja y hay que reescribirlos, no borrarlos:

- **`tests/Feature/Consola/InertiaVaSoloEnLaConsolaTest.php`** pasa a llamarse
  `InertiaVaSoloDondeCorrespondeTest` y se mueve fuera de `tests/Feature/Consola/`, porque ya no es
  un candado de la consola. Su último caso —el barrido de todas las rutas registradas, que es el que
  sobrevive al paso del tiempo— pasa de «ninguna ruta fuera de `/consola` lleva
  `HandleInertiaRequests`» a **dos afirmaciones**: `HandleInertiaRequests` (el de la consola) sólo
  en rutas bajo `/consola`, y `HandleInertiaRequestsPublico` sólo en las tres rutas de la denuncia,
  enumeradas por nombre. El caso «no lo cuelga del grupo `web` global» se conserva **para las dos
  clases**: ése es el hallazgo original y no cambia. Y se agrega uno nuevo: **ninguna ruta lleva los
  dos middleware a la vez**.
- **`tests/Feature/Consola/FronteraDeLaConsolaTest.php`** barre las vistas Blade buscando
  `js/consola`, `@inertia`, `x-inertia::` e `inertia::`, exceptuando `consola.blade.php`. La
  excepción pasa a ser una lista de dos —`consola.blade.php` y `publico.blade.php`— y se le suma la
  afirmación que de verdad importa y que hoy sale gratis: **ninguna vista de Livewire ni de Filament
  monta nada de Inertia**, y ninguna vista de las dos raíces carga el bundle de la otra. La regla no
  se afloja: se enumera.
- **`tests/Feature/CabecerasDeSeguridadTest.php:174-177`** («deja funcionar Alpine en la denuncia
  ciudadana», que hoy **exige** `unsafe-eval` en `/denuncia`) se invierte: pasa a exigir que
  `script-src` de `/denuncia` y `/denuncia/sin-javascript` **no** contenga `unsafe-eval` ni
  `unsafe-inline`. El caso de `/terreno` (`:169-171`) se conserva intacto. Los conjuntos de datos de
  `:191`, `:208` y `:224` siguen incluyendo `/denuncia` y se les agrega `/denuncia/sin-javascript`.

Y el `CLAUDE.md` del repo: el párrafo de «Restricciones que no se negocian» que hoy dice «React con
Inertia queda acotado a `/consola`» se reescribe con la regla de §2.4, en el mismo commit que el
candado. Una regla escrita en prosa y un candado que dice otra cosa es peor que ninguna de las dos.

### 3.9 Interruptor y vuelta atrás

La Fase 1 dejó Pennant instalado y `config/features.php` con `consola-operador => false`. La Fase 2
declara ahí **`denuncia-en-react => false`**: nace apagada y se enciende con
`php artisan feature denuncia-en-react encendida`, que surte efecto en la petición siguiente, sin
redeploy y sin entrar por VPN a tocar el `.env` de la Muni.

Con el interruptor **apagado**, `GET /denuncia` sirve el formulario Blade sin JavaScript —el mismo
de `/denuncia/sin-javascript`— y no el viejo de Alpine. Es la decisión que hace limpia la vuelta
atrás: el camino de respaldo que se construye igual **es** el plan de contingencia, así que no hay
que conservar `resources/js/denuncia.js` ni `PoliticaConAlpine` sobre `/denuncia` «por si acaso», y
`unsafe-eval` se puede quitar el mismo día. El POST es el mismo en los dos estados del interruptor,
así que apagarlo no pierde ninguna denuncia en vuelo.

### 3.10 Dos errores que Inertia muestra mal

Dos respuestas que hoy el `fetch` de Alpine traduce a un mensaje en español
(`resources/js/denuncia.js:78-86`) se convierten, bajo Inertia, en el modal de error del
desarrollador o en una página en blanco. Se resuelven en el servidor, en `bootstrap/app.php`, para
las peticiones de la denuncia:

- **429 (`ThrottleRequestsException`)**: redirección de vuelta con `flash.error` («Recibimos varios
  avisos desde tu conexión. Esperá un momento antes de enviar otro.»), el mismo texto que hoy.
- **419 (`TokenMismatchException`, sesión vencida con la pestaña abierta)**: redirección al
  formulario con `flash.error` pidiendo reintentar. Es un caso real en esta pantalla: un vecino
  puede dejarla abierta un rato largo antes de enviar.

## 4. Accesibilidad — WCAG 2.2 AA y Decreto N.º 1/2015 SEGPRES

**Los dos caminos cumplen.** No hay un camino de primera y uno de segunda: el de respaldo es el que
usa quien tiene el JavaScript bloqueado o un dispositivo viejo, que es exactamente la población que
más lo necesita.

Lo que se exige en los dos: `label` asociado a cada campo; el error descrito **en texto** y
vinculado con `aria-describedby`, nunca sólo en rojo; foco visible y no tapado; área táctil mínima
24×24 px; `prefers-reduced-motion: reduce` respetado; el color nunca como único portador de
información. Dos cosas que la pantalla actual ya resolvió bien y que la versión React **no puede
perder**:

- El texto de los botones va **dentro** del botón desde el servidor, no sólo en un atributo que
  rellena el JS: hoy el botón de ubicación lleva el texto en el HTML *y* en `x-text`
  (`resources/views/denuncia/formulario.blade.php:82-91`) justamente para que un lector de pantalla
  no anuncie «botón» y nada más si el JS no llegó. En React el equivalente es que el estado inicial
  del componente rinda el texto, no un placeholder vacío.
- El error de geolocalización se anuncia con `aria-live="polite"` (`:93-95`): aparece por JS y sin
  eso quien no ve la pantalla se queda esperando sin saber que falló.

**Cómo se verifica.** La batería `e2e/tests/publico-accesibilidad.spec.ts` ya cubre `/denuncia` en su
lista `PAGINAS` (`:24-28`) con contraste, foco visible por teclado, área táctil y
`prefers-reduced-motion`. **Tiene que seguir cubriéndola**, y se le agrega:

1. `/denuncia/sin-javascript` a la misma lista.
2. Un recorrido completo **sólo con teclado** de la denuncia en React, del estilo del que ya existe
   para `/consultar` (`:184`), incluyendo el envío.
3. Un caso con **JavaScript apagado** (contexto de Playwright con `javaScriptEnabled: false`) que
   entre a `/denuncia`, siga el enlace del `<noscript>` y complete una denuncia de punta a punta.
4. Contraste verificado por píxel en claro y oscuro, en 1440 px y 390 px (390 es como llega el
   vecino, `:141`).

`e2e/tests/publico-presupuesto.spec.ts` sigue midiendo `/denuncia` con LCP < 2500 ms y CLS < 0.1
bajo 4G lenta y CPU 4× más lenta, y sigue exigiendo que la página **no dependa de ningún recurso de
terceros**. Ese presupuesto es criterio de aceptación, no una aspiración: ver §6.

## 5. Lo que no se toca

El modelo `Incidente` y sus casts. El evento `IncidenteCreado` y su `broadcastWith()` sin PII. El
catálogo `TipoIncidente` y su scope `paraCiudadano()`. El plazo de conservación y la anonimización.
Los limitadores. El panel Filament, Shield y sus permisos. La capa de terreno y su APK.
`/consultar`, `/ubicacion/{token}`, `/offline` y `/`. `PoliticaConAlpine`, que sigue siendo la de
`/terreno`. Las props compartidas de la consola y su lista blanca de Ziggy. `.env` y `.env.example`.

## 6. Riesgos

| Riesgo | Cómo se cubre |
|---|---|
| La superficie pública hereda props de la consola (usuario, permisos, mapa de rutas) | Middleware propio `HandleInertiaRequestsPublico` con `share()` enumerado y cerrado; candado que afirma la ausencia de `auth` y de `ziggy`, y que ninguna ruta lleva los dos middleware |
| Un campo nuevo se agrega en React y se olvida en el camino de respaldo (o al revés) | Test de paridad de §3.2, sobre los campos, sobre el incidente resultante y sobre la ruta POST única |
| Una validación o un límite se duplican y divergen | Un solo Form Request, un solo controlador, un solo limitador; el candado los comprueba sobre la ruta registrada |
| El bundle de React empeora el LCP de la pantalla de emergencia | Bundle público propio y separado del de la consola, resolución perezosa de páginas, cero dependencias nuevas, cero mapas; `publico-presupuesto.spec.ts` como criterio de aceptación, no como aspiración |
| `/denuncia` se cae del índice de buscadores al dejar de ser HTML del servidor | `<noscript>` con contenido real y enlace al camino sin JS; `/denuncia/sin-javascript` con `noindex` + canónica; Inertia SSR descartado y anotado como reapertura si Search Console lo muestra |
| El nonce de CSP se comparte entre visitantes por una caché pública | `private, no-store` explícito en las tres rutas; la denuncia no entra al grupo `sitio`; candado sobre la cabecera |
| Una respuesta 429 o 419 deja al vecino frente a un modal de desarrollador en lugar de un mensaje | Manejadores en `bootstrap/app.php` que redirigen con `flash.error` (§3.10), con los mismos textos que hoy da Alpine |
| El camino de respaldo nace como ciudadano de segunda y no cumple accesibilidad | Está en la misma batería de `publico-accesibilidad.spec.ts` y en el recorrido por teclado; además es lo que sirve el interruptor apagado, así que se usa de verdad |
| Quitar `unsafe-eval` rompe otra pantalla sin dar error visible | Sólo cambia la política de las rutas de denuncia; `/terreno` conserva `PoliticaConAlpine` y su caso en `CabecerasDeSeguridadTest:169-171` intacto; verificación en navegador de las dos superficies |
| El señuelo antiabuso atrapa a un lector de pantalla | Fuera de pantalla con CSS, `aria-hidden`, `tabindex="-1"`, etiqueta que pide no completarlo; caso propio en la batería de accesibilidad |
| Se publica el aviso de privacidad BORRADOR como si estuviera aprobado | La Fase 2 no lo redacta ni lo aprueba; sigue viniendo de `config/privacidad.php` y queda en §8 con dueño |
| Otra sesión trabajando el mismo repo | Worktree `seguridad-nivelar` con marcador de sesión tomado; commits con `git commit --only -- <rutas>` |

## 7. Criterios de aceptación

- La suite completa en verde, sin tests saltados nuevos. PHPStan nivel 8 sin baseline y Pint
  limpios. `npm run build` verde con las entradas existentes más las dos del bundle público.
  `npm run types:check` verde y los tipos generados commiteados al día.
- `tests/Feature/CanalCiudadanoTest.php` verde, reescrito contra la redirección: **los 18 casos
  siguen existiendo**, incluidos los de cifrado del RUT y el teléfono, IP hasheada, tipo interno
  rechazado, estado y prioridad impuestos por el servidor, y los tres de throttle (mismo
  denunciante, CGNAT, cambio de IP).
- El test de paridad de §3.2 en verde, y **falla** si se le agrega un campo a uno solo de los dos
  formularios (verificado revirtiendo).
- Una denuncia completa, de punta a punta, **con el JavaScript del navegador apagado**, desde
  `/denuncia` siguiendo el enlace del `<noscript>`: se guarda el incidente y el vecino ve el folio.
- `/denuncia` y `/denuncia/sin-javascript` responden con `script-src` sin `unsafe-eval` ni
  `unsafe-inline`, y sin una sola violación de CSP en la consola del navegador. `/terreno` sigue
  con `unsafe-eval` y funcionando.
- Las tres rutas responden `Cache-Control: private, no-store`, y no emiten `Cache-Control: public`
  en ninguna circunstancia.
- El HTML de `/denuncia` **no contiene** la palabra `ziggy`, ni una clave `auth`, ni el correo o el
  nombre de un usuario autenticado —comprobado con una sesión de funcionario abierta en el mismo
  navegador—.
- `publico-accesibilidad.spec.ts` verde con las cuatro adiciones de §4, en claro y oscuro, en
  1440 px y 390 px, y con el recorrido completo por teclado de los dos caminos.
- `publico-presupuesto.spec.ts` verde: LCP < 2500 ms y CLS < 0.1 en `/denuncia` bajo 4G lenta y CPU
  4× más lenta, y cero recursos de terceros.
- El envío 429 y el 419 muestran un mensaje en español dentro de la pantalla, no un modal de error.
- `php artisan feature denuncia-en-react apagada` deja `/denuncia` sirviendo el formulario Blade sin
  JS, en la petición siguiente y sin redeploy; encenderla vuelve a React. En los dos estados, el
  POST guarda la denuncia.
- El candado de Inertia reescrito **falla** si se cuelga `HandleInertiaRequestsPublico` del grupo
  `web`, si se pone en una ruta que no sea de la denuncia, o si una ruta lleva los dos middleware
  (verificado revirtiendo, los tres casos).
- `CLAUDE.md` del repo actualizado con la regla nueva, en el mismo commit que el candado.

## 8. Pendientes con dueño (no bloquean la Fase 2)

- **Texto del aviso de privacidad de la denuncia** — `config/privacidad.php:12-24`. Dueño:
  Municipalidad de Graneros (Secretaría Municipal / Asesoría Jurídica). Falta decidir quién es el
  responsable formal del tratamiento, la base de licitud exacta y si el RUT sigue siendo obligatorio
  para toda denuncia o sólo para las que identifican a alguien. Hasta que se decida, lo que se
  muestra es un borrador razonable, y así está marcado en el código. La Fase 2 no lo cambia; sólo
  garantiza que siga siendo editable sin desplegar frontend.
- **Quién atiende el buzón de derechos** (`DENUNCIA_CORREO_CONTACTO`, `config/privacidad.php:38-45`).
  Mismo dueño. El correo ya se publica en el formulario y se seguirá publicando.
