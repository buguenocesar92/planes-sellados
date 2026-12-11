# Denuncia ciudadana: marca de Graneros, escritorio en dos columnas y PWA instalable

Fecha: 2026-10-03 · Rama: `feature/denuncia-responsiva-pwa` (desde `origin/develop` 1c816899)

## Problema

`https://seguridad.municipalidadgraneros.cl/denuncia` se ve como «la versión móvil» y sin la marca
de Graneros. Causa medida en producción el 2026-10-03: el interruptor `denuncia-en-react` sigue
apagado (`config/features.php`), así que `DenunciaCiudadanaController::formulario()` sirve el
respaldo Blade `resources/views/denuncia/sin-javascript.blade.php`: columna de `max-w-md`, un emoji
🛡️ en vez del escudo, sin barra institucional, sin franja del Estado y sin pie.

La pantalla React (`Marco.tsx`) sí trae la marca, pero es una sola columna de `max-w-2xl`: en
escritorio sigue pareciendo un formulario de teléfono. Y `/denuncia` no tiene manifest: no se instala.

## Objetivo (lo que César pidió)

1. La denuncia tiene la marca de la Municipalidad de Graneros **en los dos caminos** (React y Blade
   sin JavaScript), porque el Blade es lo que se ve con el interruptor apagado y sin JavaScript.
2. Es una web responsiva de verdad: en escritorio (≥ 1024 px) **dos columnas**; en móvil se apila
   como hoy.
3. Es una **PWA instalable propia** de la denuncia (opción A): manifest público con
   `start_url=/denuncia`, separado de la PWA del vecino (`/vecino/`).

Fuera de alcance: encender `denuncia-en-react` en producción (acción operativa con VPN, runbook
`docs/DESPLIEGUE-POST-MAIN.md` §3, la hace César), modo oscuro de la página pública (sigue en
modo-sólo-claro, `.sp-scope`), cambios al formulario, a la validación o al POST.

## Diseño

### 1. Marca compartida: componente Blade `x-denuncia.marco`

- `resources/views/components/denuncia/marco.blade.php`: espejo fiel de `Marco.tsx` — barra de
  gobierno (escudo `/vendor/muni-ui/logo-graneros.png` + «Municipalidad de Graneros / Seguridad
  Pública» + «Ir al sitio municipal ↗»), franja de siete colores, cabecera sticky con logo y los
  botones «Denunciar» / «Acceso funcionarios», Hero, aviso de emergencia 133 y pie institucional con
  la Ley 21.719. Mismos tokens `--sp-*` y clases que el React. Slot para el contenido (`$slot`) y
  slot `lateral` (columna derecha).
- Lo usan: `denuncia/sin-javascript.blade.php` (se van el emoji, el `bg-slate-100` y el
  `max-w-md`) y el `<noscript>` de `publico.blade.php`.
- Un solo `<h1>` por página (lo cobra `AccesibilidadPublicaTest`); un solo `<main>` (el `<noscript>`
  y el React no se anidan, como hoy).
- Candado nuevo `tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php`: los textos
  institucionales (nombre de la municipalidad, «Seguridad Pública», «Dirección de Seguridad
  Pública · Ilustre Municipalidad de Graneros», Ley 21.719, `tel:133`) y la ruta del escudo aparecen
  en `Marco.tsx` **y** en el HTML del Blade servido. Si alguien cambia uno solo, falla.

### 2. Escritorio en dos columnas (los dos caminos)

- Contenedor de `max-w-2xl` → `max-w-6xl` en barra, cabecera, cuerpo y pie.
- Cuerpo: `lg:grid lg:grid-cols-[minmax(0,1fr)_20rem] lg:gap-8`. Izquierda: Hero + formulario (el
  aviso 133 queda arriba del formulario en móvil). Derecha (`<aside aria-label="Información de la
  denuncia">`, `lg:sticky lg:top-20`): aviso de emergencia 133, «Cómo funciona» (3 pasos: cuentas qué
  pasó → recibes un folio → la central lo despacha), «¿Ya tienes un folio?» con enlace a la consulta
  (`urlConsulta`, ya viene en `FormularioDeDenunciaData`) y, sólo en React, «Instalar la app».
- En < 1024 px no hay columna: el lateral se apila después del formulario, salvo el aviso 133 que
  conserva su lugar actual (antes del formulario). El aviso 133 no se duplica en el DOM: en móvil va
  arriba y en escritorio en el lateral, por orden de grilla (`order`), no por dos copias.
- Pantalla del folio (`confirmacion`): misma grilla; «Aviso recibido» sigue siendo lo primero.
- Sólo CSS: funciona sin JavaScript. Sin scroll horizontal a 320 px ni con zoom 200 % (WCAG 1.4.10).
- El `sticky` del lateral no tapa el foco: la cabecera sticky mide ~64 px y el lateral arranca en
  `top-20`; `scroll-margin-top` en los campos para que el foco no quede bajo la cabecera (WCAG 2.4.11).

### 3. PWA instalable de la denuncia

**Manifest** — `GET /denuncia/manifest.webmanifest` (`DenunciaPwaController::manifiesto`,
`throttle:lectura-publica`, sin sesión, `Content-Type: application/manifest+json`,
`Cache-Control: public, max-age=3600`):

```json
{
  "id": "/denuncia",
  "name": "Denuncia ciudadana · Seguridad Pública de Graneros",
  "short_name": "Denuncia Graneros",
  "description": "Avisa a la Dirección de Seguridad Pública de la Municipalidad de Graneros.",
  "lang": "es-CL",
  "start_url": "/denuncia",
  "scope": "/denuncia",
  "display": "standalone",
  "background_color": "#f7f8f9",
  "theme_color": "#355a63",
  "icons": [
    {"src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any"},
    {"src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any"}
  ]
}
```

`background_color`/`theme_color` = `--sp-bg` / `--sp-acc`. Los íconos ya son el escudo de Graneros.
`<link rel="manifest">` en `publico.blade.php` y en `sin-javascript.blade.php` (un `<link>` no es
JavaScript: el Blade se puede «agregar a inicio» igual). El manifest **no** depende de
`denuncia-en-react`.

**Service worker** — `GET /denuncia-sw.js` (`DenunciaPwaController::worker`, sirve
`resources/denuncia/sw.js`, `Content-Type: text/javascript`, `Cache-Control: no-cache`), registrado
con `scope: '/denuncia'` desde `resources/js/publico/lib/registro-del-worker.ts`, que importa sólo
`resources/js/publico/app.tsx`. El Blade no registra nada (sigue sin JavaScript). Comportamiento:

- `install`: precachea **sólo** `/denuncia/sin-conexion` (página Blade estática con la marca: «Sin
  conexión. Si es una emergencia, llama al 133», botón «Reintentar» que es un enlace a `/denuncia`).
  Esa página no lleva nonce, ni CSRF, ni datos: `Cache-Control: public, max-age=3600`.
- `fetch`: sólo navegaciones (`request.mode === 'navigate'`) GET dentro del scope; red primero,
  **nunca** `cache.put` de la respuesta; si la red falla, responde la página sin conexión
  precacheada. POST, `/denuncia/calles`, assets y todo lo demás no se intercepta.
- `activate`: borra cachés propias de versiones anteriores (prefijo `denuncia-`), nunca las de
  `/vecino/`.
- Nombre de caché versionado `denuncia-v1`.

Por qué el scope es `/denuncia` y el archivo vive en la raíz: un worker servido en `/denuncia/sw.js`
tiene como scope máximo `/denuncia/`, que **no** cubre `/denuncia` (sin barra), la URL que se
instala. Servido en `/denuncia-sw.js` puede declarar `scope: '/denuncia'` (prefijo de cadena), que
cubre `/denuncia`, `/denuncia/sin-javascript` y `/denuncia/sin-conexion`. No toca `/vecino/` ni la
lápida `public/sw.js`.

**Candados que se amplían a propósito** (hoy sólo admiten `/vecino/sw.js` + la lápida):
`tests/Feature/CandadosDelEcosistemaTest.php` (ninguna vista Blade registra un worker: sigue igual,
el registro va en el bundle) y `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` (lista blanca de
archivos en `resources/**` que llaman a `serviceWorker.register`: se agrega
`resources/js/publico/lib/registro-del-worker.ts`). Candado nuevo
`tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php`: el worker de la denuncia no contiene
`cache.put`/`caches.open(...).put` sobre respuestas de red, sólo precachea `/denuncia/sin-conexion`,
y se registra con `scope: '/denuncia'`. CSP: `worker-src` de `PoliticaBase` agrega
`/denuncia-sw.js` (hoy admite `/vecino/sw.js` y `/sw.js`). `InertiaVaSoloDondeCorrespondeTest`: el
manifest, el worker y la página sin conexión **no** llevan `HandleInertiaRequestsPublico`.
Actualizar el párrafo «El único service worker…» del `CLAUDE.md` del repo.

**Botón «Instalar la app»** (React, en el lateral y bajo el formulario en móvil):
`useInstalacion()` escucha `beforeinstallprompt` (Chrome/Edge/Android) y ofrece el botón; en iOS
(Safari, sin ese evento) muestra el texto «En iPhone: botón Compartir → Agregar a inicio». Si
`matchMedia('(display-mode: standalone)')` es verdadero (ya instalada), no se muestra nada. Sin
librerías nuevas.

### 4. Seguridad y privacidad

- El worker no guarda en caché ninguna respuesta con nonce, CSRF, `no-store` ni datos del vecino
  (incidente `SW cachea páginas autenticadas`, latente en 8 repos): sólo la página estática sin
  conexión. Lo cobra el candado del punto 3.
- Manifest y worker no reciben parámetros del cliente; nada de URLs desde el request.
- Las tres rutas nuevas son públicas y sin sesión, bajo `throttle:lectura-publica`.
- No cambia `HandleInertiaRequestsPublico` ni lo que viaja en las props públicas.

### 5. Verificación

- TDD por tarea; Pest con `tools/dev/test-aislado.sh` desde el worktree; `npm run test:js`;
  `types:check`; PHPStan; Pint.
- En vivo (Playwright): `/denuncia` con el interruptor encendido y apagado, 1440×900 y 390×844,
  claro y con `prefers-color-scheme: dark` (debe seguir claro), los cuatro estados de los botones,
  recorrido completo por teclado, sin scroll horizontal a 320 px, manifest detectado e instalable
  (Application → Manifest sin errores), offline → página sin conexión.
- `revisor-a11y` sobre las dos variantes; `revisor-rama` al final.

### 6. Despliegue

Sin migraciones. Tras mergear y desplegar, César enciende `denuncia-en-react` siguiendo el runbook
§3. Aun apagado, el Blade ya sale con marca, dos columnas e instalable.
