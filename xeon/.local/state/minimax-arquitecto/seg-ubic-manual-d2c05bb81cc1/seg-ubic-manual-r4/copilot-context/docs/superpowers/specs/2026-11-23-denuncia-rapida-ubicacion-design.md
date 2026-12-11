# Denuncia ciudadana más rápida: ubicación al inicio y dirección autocompletada

Fecha: 2026-11-23 · Sistema: seguridad-graneros · Pedido de César (vía dev-b4)

## Problema
Hoy la sección «Dónde» de la denuncia (`resources/js/publico/components/denuncia/Formulario.tsx:440-510`)
pide tres cosas separadas: un campo «Calle» con autocompletado contra el callejero propio
(`Callejero.tsx`, `/denuncia/calles`), un campo «Dirección o referencia» y, después, el bloque
`Ubicacion.tsx` con «Usar mi ubicación». La ubicación queda al final de la sección, después de
escribir; y si el callejero propio no conoce la calle, no hay más ayuda.

## Decisiones
1. **«Usar mi ubicación» al inicio del formulario, grande.** Un bloque «¿Estás donde ocurre el hecho?»
   va primero, antes de «Qué pasó», con un botón de ancho completo (mínimo 44×44 px, uso en terreno).
   El permiso se pide SOLO al pulsarlo (gesto del usuario); nunca al cargar la página. Texto que dice
   para qué: «Úsala solo si estás donde ocurre el hecho. La usamos para ubicar el aviso en el mapa y
   enviarlo a la patrulla. Para buscar la dirección, consultamos a OpenStreetMap con la ubicación
   aproximada, sin tus datos.» Si no está en el lugar, sigue de largo: la
   sección «Dónde» (dirección + mapa con pin) queda igual que hoy, y el bloque `Ubicacion` de esa
   sección pasa a mostrar el estado de la misma ubicación (un solo estado `geoFase` para los dos).
2. **Al aceptar:** lat/lng van como hoy (`origen_ubicacion = afectado`, `pin_movido = false`) y la
   dirección se rellena sola si está vacía, con geocodificación inversa en el servidor (endpoint
   propio). Si la dirección ya tenía texto, no se pisa.
   La inversa es una ayuda: si falla o no está disponible, el campo queda como estaba y no hay error.
3. **El autocompletado de la dirección se amplía, sin rehacer el combobox.** `Callejero.tsx` ya es un
   combobox WAI-ARIA (flechas, Enter, Esc, `aria-activedescendant`, región viva) y lo usa también la
   página de ubicación (`UbicacionMapa.tsx`), así que se conserva. Cambia la fuente de `/denuncia/calles`:
   (a) callejero propio (`Calle::sugerencias`, sin salida a terceros) y (b) si (a) trae menos de 3,
   `Geocoder::sugerencias()` (Photon) decodificado con `decodificarSugerencia()` y filtrado con
   `LimiteComunal::contiene()`, para que solo queden puntos de Graneros. La respuesta mantiene la forma
   `{calles: [{nombre, sector, lat, lng}]}` más `fuente: 'callejero'|'osm'`. Elegir una sugerencia OSM
   copia su texto completo (con número, si lo trae) a «Dirección o referencia» y centra el mapa; no
   fija el pin ni cambia `origen_ubicacion`.
4. **Endpoints propios, el cliente no elige host.** `GET /denuncia/calles` (existente) amplía su
   respuesta con la fuente externa; `POST /denuncia/direccion-de-coordenadas` (nuevo) recibe
   `latitud`/`longitud`, valida dentro de la comuna (mismas reglas que `RegistrarDenunciaRequest`),
   CSRF del grupo web y `throttle` propio (`denuncia-geocodificacion`, 20/min por IP), y devuelve
   `{direccion: string|null}`. Las URL van en las props de la página con `route()`.
5. **Inversa del paquete compartido.** laravel-muni-shared v1.25.0 trae `Geocoder::inversa()`
   (Nominatim `/reverse`, misma política, UA y limitador). Se sube el paquete a `^1.26` moviendo sólo
   ese paquete en el lock, y el controlador lo usa directo: si devuelve `null` o una `comuna` que no es
   Graneros, no se rellena nada. Sin costura propia.
6. **Sin JavaScript no cambia nada:** `formulario-sin-javascript.blade.php` queda igual.

## Solo direcciones de Graneros (ampliación de César, vía dev-b4)
Alcance: formulario público de denuncia (con y sin JS) y emergencia ciudadana (con y sin JS). Panel,
consola y app de terreno son del carril geolocalizar-panel.
- Cada campo de dirección lleva el texto de ayuda visible y permanente «Solo direcciones dentro de
  Graneros.», enlazado con `aria-describedby` (no solo como placeholder).
- El autocompletado solo ofrece puntos de Graneros: el callejero propio y Photon con dos barreras. La
  primera es la del paquete, `sugerencias(..., 'Graneros')` de laravel-muni-shared 1.26.0. La segunda,
  propia, es una sola función con el límite comunal, porque el recuadro del paquete es más grande que
  la comuna.
- El combobox anuncia cuántas sugerencias hay («N direcciones en Graneros.»).
- Sin sugerencias: «No encontramos esa dirección en Graneros. Marca el punto en el mapa.» en la denuncia;
  en la emergencia, que no tiene mapa: «No encontramos esa dirección en Graneros. Escribe una referencia
  cercana, como una esquina o un negocio.» Nunca un error mudo, y nunca bloquea el envío.
- El campo de emergencia pasa a ser el combobox (un solo campo); Enter con la lista cerrada envía igual.
- Sin JS (denuncia y emergencia) solo cambia el texto de ayuda: no hay sugerencias ni geocodificación al
  enviar (decisión vigente).
- Coordenadas fuera de la comuna se rechazan como hoy, también en el endpoint inverso.

## Privacidad (Ley 21.719)
- Mínimo necesario: lat/lng solo si el vecino pulsa y acepta; precisión se guarda como hoy.
- A Photon y Nominatim solo viaja el texto tecleado o las coordenadas, sin IP, sin RUT, sin teléfono,
  sin identificador; el User-Agent es el institucional del paquete.
- Nada en logs: ni el texto, ni las coordenadas, ni la respuesta (hay test que lo cobra, como el de
  `CallesPublicasController`). `Cache-Control: no-store` en ambos endpoints.
- **Anonimización:** `AnonimizarDenunciantes` hoy conserva la georreferencia como estadística. Cuando
  `origen_ubicacion = afectado` (es la posición del denunciante, no solo del hecho), al vencer el plazo
  se redondean `latitud`/`longitud` a 3 decimales (~110 m).
  Así queda la estadística por zona y desaparece la posición exacta de la persona. Aplica también a los pánicos (mismo origen `afectado`).

## Fuera de alcance
- Geocodificar la dirección escrita en el servidor al registrar (decisión vigente: lo ubica el operador).
- La app de terreno y el botón de pánico.
- Cambiar la Permissions-Policy (`geolocation=(self)` ya alcanza).

## Tests de aceptación (resumen)
- Vitest/RTL: geolocalización mockeada en los tres casos (acepta → lat/lng y dirección autocompletada;
  rechaza → aviso y flujo escrito; sin `navigator.geolocation` → aviso y flujo escrito); el permiso no se
  pide al montar; combobox con teclado (flechas, Enter, Esc) y `aria-activedescendant`.
- Pest: `/denuncia/calles` mezcla callejero propio + Photon (Http::fake) y descarta puntos fuera de la
  comuna; el endpoint inverso exige CSRF, valida comuna, aplica throttle (429 al pasar el tope), no
  escribe logs y devuelve `null` sin la inversa; `AnonimizarDenunciantes` redondea coordenadas de
  origen `afectado` y no toca las de otros orígenes; aviso de privacidad presente en la página.
- Playwright: flujo móvil con geolocalización concedida y denegada; capturas 390×844 claro y oscuro.
