# Fase 4.3 — La dirección, de punta a punta · Documento de diseño

Fecha: **2026-09-22** · Repo `seguridad-graneros` · Rama `fase4-completar` (base `b51e12d`, que ya
contiene la Fase 4.1 y el audio).

**Fuente del alcance:** `docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md`,
sección (D) **Fase 4.3** (F4-16 a F4-23) y medición **M1**.

**Plan de ejecución:** `docs/superpowers/plans/2026-09-22-fase4-3-direccion.md`.

**Decisiones que el análisis dejaba a César y que este spec toma** (pedido del 2026-09-22:
«completa todo lo que falta»; cada una queda explicada en §7 para que la confirme o la corrija).

---

## 1. Objetivo

Que un aviso entre con una dirección que sirva para despachar, por cualquiera de los tres
caminos: la denuncia ciudadana (con y sin JavaScript), el panel de la central y el enlace que se le
manda al afectado. Hoy 4 de cada 5 denuncias entran sin coordenadas, la dirección es texto libre
que el operador interpreta a mano, y el único mapa que existe (el del panel) pide teselas a un
tercero.

Lo que se mide para darla por buena (del análisis, sin cambios): sube el porcentaje de avisos
nuevos con coordenadas; `/denuncia` sigue pidiendo **cero recursos de terceros** y
`publico-presupuesto.spec.ts` sigue verde con MapLibre en `import()` diferido; el pin se mueve sólo
con el teclado; `tile.openstreetmap.org` desaparece de **todas** las CSP; el mapa del panel deja de
dibujar (0,0) —ya lo hace desde 4.1, F4-21— y la bandeja «Sin ubicar» se vacía sola; elegir VIF
muestra 149 y 1455.

---

## 2. Alcance, ítem por ítem, con la decisión tomada

### F4-16 — Callejero local, cero terceros

- Tabla `calles` (`nombre`, `nombre_norm`, `sector`, `centro_lat`, `centro_lng`, `bbox`) cargada
  **una vez** desde el mismo `graneros.osm.pbf` que ya baja `docker/osrm/preparar-datos.sh`, con
  `osmium export` filtrado a `w/highway` y un comando `calles:importar`. No hay geocodificación en
  caliente y ningún tecleo del vecino sale del servidor.
- Endpoint propio `GET /denuncia/calles?q=` en el grupo público: mínimo 3 caracteres, máximo 8
  resultados, limitador `lectura-publica` (el mismo de las otras diez rutas públicas), `no-store`,
  **sin `activity()` ni log de la consulta**: una lista de calles tecleadas con IP es un rastro que
  la Ley 21.719 no justifica. Responde `{calles: [{nombre, sector, lat, lng}]}`.
- El número lo teclea el vecino aparte: OSM no trae numeración en Graneros. El campo `direccion`
  sigue siendo **el que se guarda** (texto libre), y el callejero solo lo ayuda a escribirlo y a
  centrar el mapa.

### F4-17 — Mapa con pin en la denuncia, teselas propias

- **Teselas vectoriales autoalojadas**, generadas con `tilemaker` desde el mismo `.pbf`, en un
  directorio estático `public/teselas/` (git-ignored) que sirve el propio FrankenPHP desde el
  mismo origen: **sin contenedor nuevo ni proxy**. La CSP sigue en `'self'`. Estilo, glifos y
  sprite viven en la misma carpeta. Se prepara con `docker/teselas/preparar-teselas.sh`, que además
  **imprime el peso** (esa es la medición M1: el análisis decía «decenas de MB» sin medir).
- `maplibre-gl` ya es dependencia del repo (el mapa del panel lo usa). Entra al bundle público
  **solo por `import()` diferido** cuando el vecino abre el paso «Dónde»: el LCP de `/denuncia` no
  cambia. Ninguna dependencia nueva.
- Pin arrastrable **con alternativa por teclado**: el mapa recibe foco, las flechas mueven el pin
  10 m (con Shift, 100 m), «Centrar en la dirección escrita» lo lleva al centro de la calle
  elegida. Debajo del mapa, en texto, «Pin en: lat, lng (aprox.)», que se anuncia en `aria-live`.
- El botón «Usar mi ubicación» se conserva: pone el pin donde está el vecino, y el vecino lo
  arrastra si el hecho es en otra parte. `origen_ubicacion` distingue `afectado` (GPS) de `manual`
  (pin movido a mano).

### F4-18 — `/ubicacion/{token}` con dos vías y solo el folio

- La página del afectado suma el mapa con pin (mismo componente compilado en un entrypoint
  mínimo, sin Inertia) y el campo de dirección con callejero como segunda vía cuando el GPS falla.
- **Muestra solo el folio** (E-P9: nunca tipo, relato ni reportante) para que el vecino sepa de qué
  aviso se trata sin que un enlace robado cuente nada más. `<noscript>` con el formulario de
  dirección: sin JS el afectado escribe la dirección y el servidor la guarda como
  `origen_ubicacion = sin_precisar` con texto.

### F4-19 — La CSP pública deja de permitir `tile.openstreetmap.org`

- Se quita de `PoliticaBase` (img-src y connect-src). Como el mapa del panel también pasa a las
  teselas propias en esta fase (T11), **no se mueve a `PoliticaDelPanel`: se elimina**.

### F4-20 — El geocodificador tiene puerta

- Parche local ahora (E-T7): `geo:geocode` exige `--confirmar`, escribe en `activity('geocodificacion')`
  cuántas direcciones y de qué modelo salieron a Nominatim, y se niega sobre `Incidente` sin ese
  flag. H-12 queda anotado en `docs/PENDIENTE.md` y en `docs/privacidad/decisiones-del-municipio.md`
  como decisión 8: la puerta de verdad va en `Muni\Shared\Geocoder` con versión propia (fuera de
  este repo).

### F4-21 — El mapa no dibuja (0,0)

- **Ya está hecho en 4.1** (`MapaOperativo::incidentesSinUbicar()` y la bandeja). Esta fase solo
  le agrega a la bandeja la acción «Ubicar», que abre la ficha con el foco en el mapa.

### F4-22 — Categorías ordenadas, con ayuda y desvío

- Tres columnas nuevas en `tipos_incidente`: `grupo` (string), `ayuda` (string 160) y
  `desvio_a` (string nullable: `149`, `1455`). El catálogo se ordena por `grupo, orden, nombre`
  y se pinta con `<optgroup>` en los dos caminos; «Otro» va al final.
- Al elegir un tipo con `desvio_a`, **antes** del resto del formulario aparece un aviso con el
  número en grande y un `tel:` (E-P2): «Si es violencia intrafamiliar, llama ahora al 149. Puedes
  seguir con el aviso, pero la ayuda inmediata es esa». El envío no se bloquea: la Dirección
  decide, y bloquear deja al vecino sin canal.
- Los textos de ayuda entran como **BORRADOR** en el seeder, marcados en el propio archivo, para
  que la Dirección los valide (E-O6). No hay lorem ipsum: se escriben todos.

### F4-23 — «Cuándo ocurrió»

- Tres botones («Ahora mismo», «Hoy, más temprano», «Otro día») y una fecha solo en el tercer
  caso. En la base: `ocurrido_en` (datetime, nullable) y `cuando` (enum `ahora|hoy|otro`). Es un
  campo del DOMINIO: va en `RegistrarDenunciaRequest::rules()`, y por lo tanto
  `ParidadDeLosDosCaminosDeDenunciaTest` obliga a ponerlo en los dos formularios.

---

## 3. Contratos

### `GET /denuncia/calles?q=est`

```json
{ "calles": [ { "nombre": "Avenida Estación", "sector": "Centro", "lat": -34.0663, "lng": -70.7281 } ] }
```

- 200 siempre (lista vacía si no hay o si `q` tiene menos de 3 caracteres útiles).
- Cabeceras: `Cache-Control: private, no-store`. Limitador `lectura-publica`.
- Sin IP, sin `activity()`, sin `Log::`.

### Campos nuevos de la denuncia (los dos caminos)

| campo | regla | destino |
|---|---|---|
| `cuando` | `required`, `in:ahora,hoy,otro` | `incidentes.cuando` |
| `ocurrido_el` | `required_if:cuando,otro`, `date`, `before_or_equal:today`, `after:-1 year` | `incidentes.ocurrido_en` (calculado) |
| `origen_ubicacion` | **no viaja**: lo decide el servidor (`afectado` si vino GPS, `manual` si el pin se movió: se manda `pin_movido=1`) | `incidentes.origen_ubicacion` |
| `pin_movido` | `sometimes`, `boolean` | — |

`ocurrido_en`: `ahora` → `now()`; `hoy` → `today()` (día, sin hora, se guarda a las 00:00 y el
panel lo muestra como «Hoy»); `otro` → `ocurrido_el` a las 00:00.

### Teselas

- `public/teselas/estilo.json` (estilo MapLibre, fuentes `{fontstack}/{range}.pbf` y sprite del
  mismo directorio), `public/teselas/tiles/{z}/{x}/{y}.pbf` (gzip), `public/teselas/glyphs/`,
  `public/teselas/sprite.*`. Zoom 12–17, bbox de `config('despacho.bbox')`.
- Todo bajo `public/teselas/` está en `.gitignore`. Un test cobra que el estilo no cite ningún
  origen que no sea relativo.

---

## 4. Seguridad y privacidad

- **Nada del vecino sale del servidor**: ni el tecleo (callejero local), ni el mapa (teselas
  propias), ni la dirección (no se geocodifica en caliente). `publico-presupuesto.spec.ts` lo
  cobra de punta a punta en el navegador, en los dos caminos.
- La CSP pública queda **sin ningún origen externo**.
- `/denuncia/calles` no registra la consulta. Un test lo cobra con `Log::spy()` y
  `Activity::count()`.
- El bbox de la comuna sigue validándose en el servidor para latitud y longitud, vengan del GPS o
  del pin.
- `geo:geocode` deja de poder correr «a ciegas» sobre direcciones de vecinos.
- `/ubicacion/{token}` sigue sin mostrar nada del incidente salvo el folio, y el token sigue
  siendo de un solo uso y con vencimiento.

---

## 5. Accesibilidad (WCAG 2.2 AA)

- El mapa es un complemento: **todo se puede hacer sin él** (dirección escrita + «Cuándo»).
- Foco visible en el mapa (contorno de 3 px), pin movible con flechas, anuncio en `aria-live` de la
  posición en texto, botón «Centrar en la dirección escrita» de 44 px.
- El aviso de desvío (149/1455) es un `role="region"` con encabezado, no un color.
- Los tres botones de «Cuándo» son un `radiogroup` con `aria-checked`; la fecha aparece con
  `aria-expanded` y foco al desplegarse.
- Contraste medido por píxel en claro y oscuro con `e2e/tests/contraste.ts` en `/denuncia` y
  `/ubicacion/{token}`; cuatro capturas en `.superpowers/sdd/capturas-fase4-3/`.

---

## 6. Fuera de alcance

- Autocompletado contra Nominatim/Photon (prohibido por política de uso y por la 21.719).
- Numeración de calles (OSM no la trae en Graneros; el vecino la teclea).
- Geocodificar en el servidor lo que teclea el vecino.
- El mapa en la app de terreno (F4-59, fase 4.7) y la capa de cámaras (F4-51, 4.6).
- Un contenedor de teselas separado: si algún día el peso lo exige, se saca de `public/` a un
  volumen, y la ruta relativa `/teselas/` no cambia.

---

## 7. Decisiones tomadas por César (para confirmar o corregir)

| id | Decisión tomada | Por qué |
|---|---|---|
| **E-T2** | Teselas propias, **estáticas en `public/teselas/`**, generadas una vez con `tilemaker`; sin contenedor nuevo | Cero terceros con cero piezas nuevas en el compose; M1 se mide en el mismo script |
| **E-T7** | Puerta del geocodificador **local ahora** (`--confirmar` + traza), paquete compartido después | El paquete afecta a todos los sistemas municipales y pide versión y test aparte; no bloquea esta fase |
| **E-P2** | Desvío a **149 (VIF) y 1455 (delitos sexuales)** como aviso destacado con `tel:`, **sin bloquear** el envío | Bloquear deja al vecino sin canal; el aviso sí cambia la respuesta equivocada de «durante el día hábil» |
| **E-O6** | Textos de ayuda y orden escritos como **BORRADOR** en el seeder, agrupados en 5 grupos | Sin textos no hay ayuda; la Dirección los corrige editando un seeder, no código |
| **E-P9** | `/ubicacion/{token}` muestra **solo el folio** | Es lo mínimo que le confirma al vecino que el enlace es suyo y no revela nada del hecho |
| **M1** | Se mide **dentro de T1** y el resultado va al plan y a `docs/DESPLIEGUE.md` | Planificar sobre «decenas de MB» es exactamente lo que el análisis prohíbe |
