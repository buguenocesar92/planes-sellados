# Plan: la pantalla del revisor QR (Terreno/Scanner) pasa a muni-ui

Zona sensible: no (solo presentación)

## Datos de cliente: no

## Docker permitido: no

Repo `feria-graneros` (Municipalidad de Graneros, entidad muni) · worktree
`/home/cesar/ai-worktrees/feria-qr-muniui` · rama `feature/claude-scanner-muni-ui-20261206`, base `origin/develop`
**d2f175f**. Orden de César (excepción a la pausa): la pantalla del revisor QR pasa a muni-ui. **Solo componentes y
marca**: no se toca la lógica del escáner, la cola offline, el GPS, los endpoints ni los textos de negocio.

Archivos de la orden: `resources/js/pages/Terreno/Scanner.tsx`, `resources/js/components/terreno/CascaraTerreno.tsx`,
`resources/js/components/terreno/ResultadoFicha.tsx`, `resources/js/components/terreno/FormularioVisita.tsx`.

Construye: **MiniMax** (sesión `claude-switch minimax`, decisión de César 6-dic). **Sin despliegue mientras haya
ferias.** Entregable explícito: las 10 capturas de la Tarea 5 en `/home/cesar/Dev/reports/muni/feria-qr-muniui/`
(móvil 390×844 en claro y oscuro × normal, QR válido, QR inválido y sin conexión, más 2 de escritorio). César las ve
antes de cualquier merge. `reporte.md` lleva además la sección «Pantallas que heredan la cabecera sin capturas: Puestos,
Registro, Historial» (ver «Rutas fijas»): esas tres pantallas cambian de cabecera y no tienen capturas.

Reglas de trabajo para quien construye:
- Un commit local por tarea, mensaje en español con el porqué, **sin ninguna atribución a IA**. Siempre
  `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`; un archivo nuevo necesita antes `git add -- <ruta>`.
  Nada de push, PR ni merge.
- No leer ni crear `.env`. No tocar `.githooks/`, `.github/`, `composer.json`, `package.json`, los `package-lock.json`,
  `vendor/`, ni nada fuera de las rutas que cada tarea nombra.
- No cambiar dependencias (CLAUDE.md del repo: «Do not change the application's dependencies without approval»).
- Prohibido `docker`, `podman`, `nsenter`, y leer entorno o credenciales ajenas.
- `verificacion.txt` lo escribe solo `verificar.sh` (solo anexar). No se edita, no se borra, no se regenera.
- El motor de pruebas es el comando literal de cada `verificar.sh` de este plan. No hay alternativas.
- Si algo exige salirse de estas reglas, se escribe
  `/home/cesar/ai-worktrees/feria-qr-muniui/.superpowers/minimax/feria-qr-muniui/bloqueo.md` con el motivo exacto y
  se detiene. No se busca un rodeo.

## Entorno

- **Sin `.env`, sin Docker, sin base de datos.** Las suites Pest que tocan BD (`tests/Feature/Feria/*`) y el E2E
  contra el stack vivo corren en GitHub (CI), no acá.
- **No borrar nada en `/tmp`.** El 6-dic `/tmp` (tmpfs) quedó con **0 inodos libres** durante la redacción de este
  plan (`df -i /tmp` → 1048576/1048576): Playwright murió con `ENOSPC` al crear `/tmp/playwright-transform-cache-1000`.
  Por eso TODO comando de Node/Playwright de este plan exporta
  `TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp` (crearlo con `mkdir -p` si no existe). Si aun así sale `ENOSPC`,
  `bloqueo.md` con la salida de `df -i /tmp` y se detiene.
- Rutas absolutas. Sin `cd X && …` (hay un hook que lo bloquea): usar `npm --prefix`, `git -C`, o el binario por ruta.
  `verificar.sh` ya corre cada comando con `bash -c` en la raíz del repo, así que dentro de sus comandos las rutas
  relativas a la raíz valen.
- Node: `/home/cesar/.nvm/versions/node/v22.23.4/bin` (v22.23.4). Todo comando lleva
  `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`.
- PHP: `/tmp/pest-privado-develop-verde/bin/php` (8.5.13). **Control previo, antes de la Tarea 1:**
  `test -x /tmp/pest-privado-develop-verde/bin/php`. Si sale ≠0: `bloqueo.md` («falta el PHP 8.5 de pruebas») y
  detenerse; no buscar ni instalar otro PHP. Medido por el arquitecto el 6-dic: sale 0.
- Estado que dejó el arquitecto (ignorado por git, no se commitea): `node_modules/` (raíz), `e2e/node_modules/`,
  `vendor/` (trae `muni-graneros/laravel-muni-ui` **v0.22.4**, la del `composer.lock`) y `public/build/`.
  - Si falta `node_modules/` o `e2e/node_modules/`, se reinstalan con el lock (no cambia dependencias):
    - `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui ci --no-audit --no-fund`
    - `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e ci --no-audit --no-fund`
  - **Composer solo haría falta si falta `vendor/`.** Este plan no da Composer: si `test -d /home/cesar/ai-worktrees/feria-qr-muniui/vendor/muni-graneros/laravel-muni-ui/resources/css`
    sale ≠0, `bloqueo.md` («falta vendor/») y detenerse.
- Navegador: Playwright 1.65.2 (`e2e/node_modules`) con el Chromium ya instalado en `~/.cache/ms-playwright`. No
  ejecutar `playwright install --with-deps` (pide sudo).
- **Antes de la Tarea 1**, comprobar que el árbol está limpio: `git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain`
  debe salir vacío. Si aparecen `e2e/harness/` o `e2e/harness.config.ts` sin seguimiento, son restos de la medición del
  arquitecto: `bloqueo.md` («restos de medición en el árbol») y detenerse; no se borran ni se reutilizan a mano.

Alias de comandos usados abajo (se escriben literales en cada `verificar.sh`):
- **ARNÉS** = `export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness`
- **TSC** = `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck`
- **BUILD** = `export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build`
- **PIEL** = `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never` (no usa BD; medido: 9 passed en la base)

El repo **no tiene** ESLint ni Prettier (`package.json` raíz solo trae `build`, `dev`, `typecheck`): el «lint» del front es
TSC (raíz + `e2e/`). No se agrega ninguno.

## Diagnóstico

### Qué ofrece muni-ui para React: nada en React; tokens + contratos Blade

- `laravel-muni-ui` v0.22.4 (`composer.lock`; instalada en `vendor/muni-graneros/laravel-muni-ui`) **no trae ningún
  componente React/TSX**: `find` de `*.tsx|*.jsx` en el paquete y en `/home/cesar/Dev/muni/laravel-muni-ui` = 0
  resultados. `registry.json:7` lo dice: «Los componentes se usan como `<x-muni::NOMBRE>`» (Blade).
- `resources/css/muni-ui.css` (502 líneas) define **tokens** `--muni-*` (≈55: `--muni-accent`, `--muni-surface*`,
  `--muni-ok|warn|danger|info-{fg,bg,border}`, `--muni-field-border`, `--muni-focus`, `--muni-ring`, `--muni-dur`
  —baja a 0 ms con `prefers-reduced-motion`, l.353—, `--muni-logo-plate`, `--muni-gob-*` de la franja…), las dos
  paletas (`:root` claro; `.dark` / `[data-muni-theme="dark"]` l.232-234; `[data-muni-theme="light"]` l.294) y solo
  clases de armazón (`.muni-topbar`, `.muni-sb`, `.muni-toast`, `.muni-skip-link`…). **No define `.muni-btn`,
  `.muni-card`, `.muni-badge`, `.muni-alert`**: esas reglas viven dentro de cada Blade en bloques `@once <style>`
  (p. ej. `resources/views/components/button.blade.php`, bloque `@once`: `.muni-btn--primary|ghost|subtle|danger`) o
  como `style="…"` en línea (`badge.blade.php`, `card.blade.php`, `alert.blade.php`, `skeleton.blade.php`,
  `gob-stripe.blade.php`, `gob-escudo.blade.php`, `tabs-ruta.blade.php`). Una página React no carga nada de eso.
- Escudo: `resources/images/logo-graneros.png` del paquete, publicado en el repo como
  `public/vendor/muni-ui/logo-graneros.png`; la app ya sirve `public/images/logo-graneros.png` y el servidor lo pasa
  como prop `logoUrl` (`app/Http/Controllers/Feria/ScannerController.php:70`). La prop **no se toca**.
- La skill `inertia-react-design` (§«Equivalencias muni-ui → React») manda exactamente esto: «Se portan los 10–12
  componentes que la consola use, **dentro del proyecto**»; tokens se consumen, no se inventan; nada de hex en TSX.

**Conclusión:** el «equivalente de muni-ui» en React son **componentes locales delgados** en
`resources/js/components/muni/` que emiten las clases `muni-*` con los mismos nombres, variantes y tonos que los Blade
(`button`: primary|ghost|subtle|danger, sm|md|lg; `alert`: ok|warn|danger|info con un glifo por tono; `badge`:
neutral|ok|warn|danger|info con punto; `card`; `input`/`select`/`textarea`; `skeleton`; `gob-stripe`; `gob-escudo`;
`tabs-ruta`), y una hoja local `resources/css/muni-react.css` que porta a clases las reglas de esos Blade usando solo
tokens `--muni-*`. **No se crea nada en el kit muni-ui** (eso iría por `/design-sync`).

### La pantalla hoy (base d2f175f): lógica vs. presentación

El terreno ya pinta con tokens municipales, pero a través de la capa shadcn: `resources/css/terreno.css:83-142` mapea
`--primary`→`--muni-accent`, etc., y `resources/js/components/ui/*` son primitives shadcn (CVA + Radix). Hay un
candado Pest de esa capa (`tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php`) que exige que **los
archivos** `components/ui/*.tsx` existan (l.61-84, `primitivesDeShadcnDelTerreno`) y que `app.blade.php` lleve
`class="dark"` (l.360-368). Las otras pantallas (Puestos, Registro, Historial) siguen usando `components/ui/*`:
**no se borra ningún primitive**.

`Scanner.tsx` (487 líneas):
- **Lógica (no se toca, ni una línea):** l.1-9 imports de lógica (`useColaOffline`, `useGps`, `postJson`, `avisar`,
  `BotonInstalar`, hijos), l.16-23 tipos, l.25-343: estado, `detenerCamara`, limpieza al desmontar, `pitido`,
  `buscar` (POST `/fiscalizar/buscar` `{q}`, l.171), `alDecodificar`, `iniciarCamara` (html5-qrcode, `id="reader"`,
  l.215-236), `alternarCamara`, `limpiar`, `encolarOffline` (l.268-298), `registrar` (GPS l.310, POST
  `/fiscalizar/visitas` l.318, caída a la cola l.324/337). Textos de negocio: l.31-38 y todos los literales del JSX.
- **Presentación (sí):** l.10-15 imports de `components/ui` (Alert, Button, Card, Input, Label, Skeleton); l.345-353
  `iconoMensaje`/`varianteMensaje` (solo eligen ícono y color del aviso); JSX l.355-486 (clases, primitives).
- Contratos del JSX que se conservan literales: `id="reader"` + `ref={readerRef}`, `data-tour="scan-camara"`,
  `data-tour="scan-buscar"`, `data-testid` `busqueda-puesto` / `boton-buscar`, `id="scan-termino"` + su label sr-only,
  `aria-live="polite" aria-atomic="true"` (l.458), `role="status"` del aviso (l.460) y del contador (l.448), `key={ficha.id}`
  del formulario, la animación `animate-scan-line … motion-reduce:animate-none` (l.382).

`CascaraTerreno.tsx` (149 líneas):
- **Lógica (no se toca):** `PESTANAS` l.32-43 (rutas, `data-tour` `ftab-*`, textos), `usePage` + iniciales l.54-56,
  `document.title` l.58-60, registro del service worker l.62-67, `iniciarTour` l.69-75, `<Toaster />` l.146.
- **Presentación:** imports l.5-8 (TabsNav, Separator, Tooltip*, Toaster), JSX l.77-148. Bug medido en 390 px (captura
  del arnés, 6-dic): la cabecera fija `h-13` desborda — el título parte en tres líneas y el chip del usuario y el
  enlace de iniciales quedan cortados fuera de pantalla. El enlace a `/feria` mide 32×32 (`size-8`, l.115): bajo el
  44×44 de terreno. El escudo va en una placa `bg-white` fija (l.83), no en `--muni-logo-plate`.
- Contratos: `data-tour` de las 4 pestañas, enlaces de verdad (`<a href>`) con rol `link` (lo usan los E2E),
  `aria-current="page"` en la activa, botón con nombre «Ayuda» (`e2e/tests/*`), `title="Volver al inicio"`.
  Tests Pest que leen este archivo como texto: `TerrenoDataTourTest.php:27-65`, `RegistroPuestoTest.php:289-306`,
  `TerrenoSinLivewireNiAdminTest.php:331-341`, `AdminFeriaRetiradoTest.php:34-49` (ftab-*, sin «Admin»).

`ResultadoFicha.tsx` (108 líneas):
- **Lógica:** `iniciales()` l.15-20, `formatear()` l.106-108 (exportada), los textos del banner (vienen del servidor,
  l.36-37, 66) y los rótulos l.75-97.
- **Presentación:** imports l.2-7, JSX l.31-102. La traducción de clases del servidor a variantes está en
  `resources/js/lib/estados.ts:22-40` (la usa también Puestos: **no se toca**; se envuelve).
- Contratos: `data-testid="ficha-puesto"` y `"estado-puesto"` (E2E `feria.spec.ts:22-23`, `e2e/tests/manual.spec.ts:32-33`,
  `accesibilidad.spec.ts:295-300`), el `style` con `avatar_fondo`/`avatar_color` del servidor (l.46-50).

`FormularioVisita.tsx` (129 líneas):
- **Lógica:** Props l.11-18, `nuevoUuid` l.25-36 (idempotencia), estado l.52-55, `enviar` l.57-71.
- **Presentación:** imports l.6-9, JSX l.73-128.
- Contratos: `htmlFor="visita-resultado"`, `htmlFor="visita-observacion"`, `maxLength={maximoObservacion}`
  (`FiscalizacionFotoTest.php:251-262` los lee como texto), `data-testid` `resultado-visita` / `observacion-visita` /
  `enviar-visita`, `<select>` NATIVO (los E2E usan `selectOption`, `ui/select.tsx` lo explica), `EntradaFoto` hijo.

### `punto_clase` siempre acompaña a `estado_clase`

El único que arma el banner es `app/Actions/Feria/BuscarPuestoTerrenoAction.php:112-160` (`banner()`), con un
`match` cerrado de cuatro ramas: `'ok'` → `status-ok` + `dot-green` (l.120-121); `'moroso'` → `status-bad` + `dot-red`
(l.131-132); `'vence'` → `status-warn` + `dot-amber` (l.142-143); `default` → `status-warn` + `dot-amber` (l.153-154).
No hay otra fuente (`grep -rn "punto_clase" app/` solo da ese archivo). Por lo tanto, pintar el punto con el tono de
`estado_clase` da exactamente el mismo color que `claseDelPunto(punto_clase)` en los cuatro casos: no cambia la
lógica. `lib/estados.ts` (`claseDelPunto`) queda intacto porque lo usan otras pantallas. Si algún día el servidor
separa punto y estado, ese cambio de contrato tendrá que tocar también `ResultadoFicha`.

### Tests que leen estos archivos (grep)

`grep -rn "CascaraTerreno\|ResultadoFicha\|FormularioVisita\|Scanner.tsx\|terreno.css" tests/` (6-dic, sobre d2f175f):

```
tests/Feature/TerrenoSinLivewireNiAdminTest.php:337   (comentario)
tests/Feature/TerrenoSinLivewireNiAdminTest.php:338   lee CascaraTerreno.tsx: sin pestaña «Admin» (texto: '…Admin')
tests/Feature/RecorridoDelTourDeTerrenoTest.php:99    (comentario: las pestañas se pintan desde la tabla `tour: 'x'`)
tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php:34,46,248,251,262,373,391,419   mapa de tokens de terreno.css, vista raíz
tests/Feature/Feria/RegistroPuestoTest.php:291,302    lee CascaraTerreno.tsx: contiene 'ftab-registro', no 'ftab-admin' ni '/fiscalizar/admin'
tests/Feature/Feria/TerrenoDataTourTest.php:30,31,57  CascaraTerreno.tsx (ftab-scanner/puestos/registro/historial) y Scanner.tsx (scan-camara, scan-buscar)
tests/Feature/Feria/AdminFeriaRetiradoTest.php:38     lee CascaraTerreno.tsx: sin '/fiscalizar/admin' ni 'ftab-admin'
tests/Feature/Feria/FiscalizacionFotoTest.php:253     lee FormularioVisita.tsx: htmlFor="visita-resultado", htmlFor="visita-observacion", maxLength={maximoObservacion}
```

Todos piden literales que el plan conserva (la tabla `PESTANAS` no se toca; los `htmlFor` y `maxLength` se escriben
igual). `RecorridoDelTourDeTerrenoTest` busca `tour: 'x'` en la tabla de pestañas: intacta. Solo
`TerrenoUsaShadcnSobreTokensMunicipalesTest` corre sin BD (PIEL); el resto, en el CI de GitHub.

### Foco invisible en la base (medido)

Con Tab desde el principio de la página, en 390 px, sobre d2f175f: escudo, «Ayuda», enlace al panel y las 4 solapas
tienen `outline-style: solid`, pero «Activar cámara», el campo de búsqueda y «Buscar» tienen **`none`**. La utilidad
`outline-none` de `ui/button.tsx:16` y `ui/input.tsx:22` (capa `utilities`) le gana al `:focus-visible` de
`terreno.css:178-181` (capa `base`): hoy esos controles no muestran el foco (WCAG 2.4.7). Los componentes muni no
llevan `outline-none` y declaran su `:focus-visible` en `components`, así que la pantalla lo arregla; T3 lo fija.

### Intermitencia del arnés: causa medida

Al repetir T1 sobre la base salieron fallos sueltos (1-2 de 9 por corrida; con `--repeat-each=3`, 1 de 27) siempre en
`abrir()`: página en blanco. Diagnóstico con un spec de 40 cargas que registra `requestfailed`: Chromium abortó la
carga de varios módulos de Vite con **`net::ERR_NETWORK_CHANGED`** (cambian interfaces de red del host). No es `/tmp`
ni Vite (no hubo recarga por optimización de dependencias). `abrir()` reintenta la carga **solo** si falló una petición
con ese error exacto, hasta 3 veces; cualquier otro fallo sale tal cual. Con eso: **3 corridas × 27 (`--repeat-each=3`)
= 81 de 81 en verde** sobre la base. (El otro fallo de las primeras mediciones era un selector mal encadenado en «QR
inválido», `filter({ has })` con un localizador absoluto: corregido.)

### Pruebas existentes y cómo se prueba acá

- No hay Vitest ni Testing Library (`package.json` raíz sin ellos). Agregarlos es cambiar dependencias: **no**.
- Los E2E (`e2e/`, Playwright 1.65.2 + `@axe-core/playwright`) van contra el stack vivo (`playwright.config.ts`:
  `php artisan serve` + BD sembrada): imposible sin `.env` ni BD. Corren en el CI de GitHub (`.github/workflows/ci.yml`
  job `e2e`).
- **Lo que se usa (medido en este entorno, 6-dic):** un **arnés** Vite que monta la página REAL `Terreno/Scanner` con el
  `App` de Inertia 3.9.1 y props ficticias, servido por el Vite 8.3.4 del repo con `@tailwindcss/vite` y
  `@vitejs/plugin-react` (ya son dependencias), y Playwright de `e2e/` con `page.route` simulando `/fiscalizar/*` y
  `context.setOffline(true)` para la cola. Medición: 8 capturas (4 estados × 2 temas) en 8,9 s, los 4 estados
  alcanzables. Tests de caracterización de la Tarea 1 tal como quedan en este plan, sobre la base sin tocar:
  **9 de 9, tres corridas con `--repeat-each=3` (81/81)**, tras corregir el selector de «QR inválido» y el reintento
  por `ERR_NETWORK_CHANGED` (ver arriba). `tsc` de `e2e/` con `harness/**/*.ts` incluido: exit 0.
  Medición con la configuración final del arnés (6-dic): `server.fs.allow` restringido a `resources/`, `node_modules/`,
  `e2e/node_modules/` (caché `.vite` de dependencias), `vendor/muni-graneros/laravel-muni-ui/resources` y la carpeta del
  arnés; `publicDir` = solo `public/images/` (el escudo se sirve como `/logo-graneros.png`; `public/sw.js` y
  `public/storage` no quedan expuestos); `serviceWorkers: 'block'` en Playwright. Resultados:
  - T1 sobre la base: **81/81** (tres corridas × 27 con `--repeat-each=3`).
  - Con el Vite del arnés levantado, `/@fs/<repo>/composer.json`, `/@fs/<repo>/config/app.php` y
    `/@fs/<repo>/.superpowers/…/plan.md` responden **403**; `/@fs/<repo>/resources/css/terreno.css`, 200.
  - Prueba completa del plan, por etapas y en el orden de las tareas (los archivos extraídos tal cual de este
    documento sobre d2f175f; luego revertidos): T1 27/27 con `--repeat-each=3`; rojo T2 **8 failed**; verde T2
    **17 passed**; rojo T3 **11 failed** y T3g 1 passed; verde T3 **29 passed**; T4 **9 passed**; suite completa
    **38 passed** antes y después de poner `capturas.spec.ts` en el árbol (sin `CAPTURAS_DIR`); control `--list` 0
    («Total: 38 tests in 3 files», ninguno de capturas); `--project=capturas` con `CAPTURAS_DIR` en un directorio
    temporal de `~/.cache` **10 passed** y 10 PNG (en claro, el `<select>` y el campo de archivo se ven claros);
    TSC raíz y `e2e/` 0; build 0; PIEL 9 passed; guardas de lógica de T2 (`103 108`) y T3 (`53 77`) 0;
    `git status --porcelain -uall -- ':!.superpowers'` sin commits lista exactamente las 30 rutas del plan y nada
    más (`node_modules/`, `vendor/`, `public/build/`, `e2e/test-results/` están ignorados).
  - T4 mide el fondo de «Activar cámara» = `--muni-accent` (`rgb(245, 158, 11)` oscuro, `rgb(15, 118, 110)` claro) y
    el de la ficha = `--muni-surface` (`rgb(17, 22, 32)` / `rgb(255, 255, 255)`); T2 mide las iniciales con los hex
    del servidor: fondo `rgb(13, 45, 26)`, texto `rgb(34, 197, 94)`, borde `1px solid rgba(34, 197, 94, 0.267)`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Son componentes de presentación sin estado que emiten clases; la única traducción
(clases del servidor → tono muni) es una función pura de tres ramas que reutiliza `varianteDelBanner`. Un Adapter o un
Strategy formales serían ceremonia sin un segundo consumidor. Se reusa lo que hay (`cn` de `lib/utils.ts`,
`estados.ts`), sin capas nuevas.

## Diseño (lo que se construye)

1. `resources/css/muni-react.css` (nuevo): porta a clases, dentro de `@layer components`, las reglas de los Blade de
   muni-ui v0.22.4 usando **solo** tokens `--muni-*` (cero hex). Se importa desde `resources/css/terreno.css` con una
   línea `@import './muni-react.css';` justo **después** del `@import` de `muni-ui.css` (l.69). No se toca ninguna
   variable del mapa de `terreno.css` (el candado PIEL lo vigila).
2. `resources/js/components/muni/*.tsx` (nuevos): `MuniBoton`, `MuniBotonEnlace`, `MuniTarjeta`, `MuniAviso`,
   `MuniInsignia`, `MuniCampo`, `MuniDesplegable`, `MuniAreaTexto`, `MuniEtiqueta`, `MuniEsqueleto`,
   `MuniIniciales`, `MuniFranjaGob`, `MuniEscudo`, `MuniSolapas`/`MuniSolapa`, y `tonos.ts`.
3. Los 4 archivos cambian **solo** imports de presentación y JSX: ningún import de `components/ui/*` salvo
   `ui/sonner` (`avisar` y `Toaster` son el mecanismo de avisos que usa la lógica: se conservan; excepción explícita).
4. Cabecera nueva: franja institucional de 7 colores, escudo sobre `--muni-logo-plate`, título truncado, «Ayuda» como
   `MuniBoton` ghost, chip del usuario oculto bajo 640 px (el nombre sigue en el `aria-label` del enlace al panel),
   enlace al panel de 44×44, solapas `MuniSolapas`. `html` recibe `scroll-padding-top` para que el foco no quede bajo
   la cabecera fija (WCAG 2.4.11).
5. Tema: producción sigue **siempre oscura** (`app.blade.php` no se toca). El arnés prueba también la paleta clara
   (`data-muni-theme="light"`) para demostrar que los componentes salen de tokens con las dos ramas.

---

## Tarea 1: arnés sin Laravel + caracterización de la lógica (test que fija que nada cambia)

Archivos (todos nuevos salvo el último): `e2e/harness.config.ts`, `e2e/harness/terreno/index.html`,
`e2e/harness/terreno/main.tsx`, `e2e/harness/terreno/vite.config.mjs`, `e2e/harness/tests/datos.ts`,
`e2e/harness/tests/scanner-logica.spec.ts`, y `e2e/tsconfig.json` (modificado: una entrada en `include`).

**Rojo** (antes de crear nada; el arnés no existe):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 1 --rojo 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
```

Esperado: `Error: …/e2e/harness.config.ts does not exist`, exit 1, **0 tests ejecutados**. (Es una caracterización: el
rojo es la ausencia del arnés; el verde se toma sobre el código de la base SIN tocar, y desde ahí es la red de
seguridad de las tareas 2-4.)

### `e2e/harness.config.ts`

```ts
import { defineConfig, devices } from '@playwright/test';

/**
 * Pruebas del ARNÉS de la app de terreno: la pantalla del revisor QR montada
 * con Vite y endpoints simulados. No necesita Laravel, base de datos, Docker
 * ni `.env` (a diferencia de `playwright.config.ts`, que va contra el stack
 * vivo). Proyecto `harness`: pruebas. Proyecto `capturas`: las 10 capturas de
 * revisión (exige CAPTURAS_DIR).
 */
const PUERTO = Number(process.env.HARNESS_PORT ?? '5199');

export default defineConfig({
  workers: 1,
  retries: 0,
  timeout: 30_000,
  expect: { timeout: 5_000 },
  reporter: [['list']],
  webServer: {
    command: `node ../node_modules/vite/bin/vite.js --config harness/terreno/vite.config.mjs --port ${PUERTO} --strictPort`,
    cwd: __dirname,
    url: `http://127.0.0.1:${PUERTO}/`,
    timeout: 60_000,
    reuseExistingServer: false,
  },
  use: {
    ...devices['Pixel 7'],
    baseURL: `http://127.0.0.1:${PUERTO}`,
    viewport: { width: 390, height: 844 },
    deviceScaleFactor: 2,
    locale: 'es-CL',
    permissions: [],
    // CascaraTerreno registra /sw.js: en el arnés no hay service worker (estado persistente que la prueba no controla).
    serviceWorkers: 'block',
  },
  projects: [
    { name: 'harness', testDir: './harness/tests' },
    { name: 'capturas', testDir: './harness/capturas' },
  ],
});
```

(`e2e/package.json` no tiene `"type": "module"`: el config se carga como CommonJS y por eso usa `__dirname`; con
`import.meta` falla — medido.)

### `e2e/harness/terreno/index.html`

```html
<!doctype html>
<html lang="es" class="dark">
    <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1" />
        <meta name="csrf-token" content="csrf-ficticio" />
        <title>Arnés de la app de terreno (solo pruebas)</title>
    </head>
    <body>
        <div id="app"></div>
        <script type="module" src="./main.tsx"></script>
    </body>
</html>
```

### `e2e/harness/terreno/main.tsx`

```tsx
/**
 * Arnés de pruebas de la pantalla del revisor QR (Terreno/Scanner).
 *
 * Monta la página REAL con el `App` de Inertia y props ficticias, sin Laravel,
 * sin base de datos y sin `.env`. Los endpoints (`/fiscalizar/*`) los simula
 * cada prueba con `page.route`. Datos 100 % inventados (Ley 21.719).
 *
 * `?tema=claro` quita la clase `dark` y fija `data-muni-theme="light"`: la app
 * de calle en producción es SIEMPRE oscura (`resources/views/app.blade.php`);
 * el claro existe aquí solo para medir que los tokens funcionan en las dos
 * paletas.
 */
import '../../../resources/css/terreno.css';
import { App } from '@inertiajs/react';
import { createRoot } from 'react-dom/client';
import Scanner from '../../../resources/js/pages/Terreno/Scanner';

const tema = new URLSearchParams(window.location.search).get('tema');

if (tema === 'claro') {
    document.documentElement.classList.remove('dark');
    document.documentElement.setAttribute('data-muni-theme', 'light');
} else {
    document.documentElement.setAttribute('data-muni-theme', 'dark');
}

const props = {
    resultado: null,
    token: null,
    banner: null,
    resultadoPorDefecto: null,
    mensaje: null,
    mensajeTipo: null,
    resultados: [
        { value: 'al_dia', label: 'Al día (ficticio)' },
        { value: 'moroso', label: 'Moroso (ficticio)' },
    ],
    maximoObservacion: 500,
    logoUrl: '/logo-graneros.png',
    user: { name: 'Fiscalizadora Demo' },
};

const pagina = {
    component: 'Terreno/Scanner',
    props,
    url: '/fiscalizar',
    version: null,
    clearHistory: false,
    encryptHistory: false,
} as never;

const raiz = document.getElementById('app');

if (raiz === null) {
    throw new Error('Falta #app en el arnés.');
}

createRoot(raiz).render(
    <App initialPage={pagina} initialComponent={Scanner as never} resolveComponent={() => Scanner as never} />,
);
```

### `e2e/harness/terreno/vite.config.mjs`

```js
/**
 * Vite del arnés de pruebas de la app de terreno. NO es parte del bundle de
 * producción (ese es `vite.config.js` de la raíz). Usa los mismos plugins que
 * la raíz (Tailwind 4 y React) y sirve SOLO `public/images/` del repo (en la
 * raíz del arnés) para que el escudo real (`/logo-graneros.png`) cargue; ni
 * `public/sw.js` ni `public/storage` quedan expuestos.
 */
import { defineConfig } from 'vite';
import tailwindcss from '@tailwindcss/vite';
import react from '@vitejs/plugin-react';

const raizRepo = `${import.meta.dirname}/../../..`;

export default defineConfig({
    root: import.meta.dirname,
    publicDir: `${raizRepo}/public/images`,
    plugins: [tailwindcss(), react({ include: '**/*.tsx' })],
    server: {
        host: '127.0.0.1',
        // Solo lo que el arnés necesita (minimización): ni storage/, ni config/, ni database/, ni .superpowers/.
        // `public/images/` ya lo sirve publicDir.
        fs: {
            strict: true,
            allow: [
                import.meta.dirname,
                `${raizRepo}/resources`,
                `${raizRepo}/node_modules`,
                `${raizRepo}/e2e/node_modules`,
                `${raizRepo}/vendor/muni-graneros/laravel-muni-ui/resources`,
            ],
        },
    },
});
```

(Sin `node:url` ni `node:path`, a propósito: `import.meta.dirname`, igual que `vite.config.js` de la raíz.)

### `e2e/harness/tests/datos.ts`

```ts
import type { Page, Request } from '@playwright/test';

/**
 * Datos y simulaciones del arnés. TODO es ficticio (Ley 21.719): ningún RUT,
 * nombre ni puesto real. El RUT 11.111.111-1 es el de ejemplo de siempre.
 */
export type Tema = 'oscuro' | 'claro';

export const TEMAS: Tema[] = ['oscuro', 'claro'];

export const FICHA = {
  id: 9001,
  numero_puesto: 'A-12',
  nombre: 'Ana',
  apellido: 'Prueba',
  rut: '11.111.111-1',
  rubro: 'Frutas (ficticio)',
  vence: '31-12-2026',
  deuda: 0,
  estado: 'ok',
};

/*
 * Banners con el MISMO contrato que `BuscarPuestoTerrenoAction::banner()`
 * (app/Actions/Feria/BuscarPuestoTerrenoAction.php:112-160): clases, ícono y
 * colores del avatar son los del servidor, en hex literal (ResultadoFicha arma
 * el borde con `${avatar_color}44`, así que un `var(--…)` daría CSS inválido).
 * Solo los textos llevan «(ficticio)».
 */
export const BANNER_OK = {
  clase: 'banner-ok',
  icono: 'fa-circle-check',
  titulo: 'Puesto al día (ficticio)',
  detalle: 'Patente y pagos vigentes (ficticio).',
  estado_clase: 'status-ok',
  punto_clase: 'dot-green',
  estado_texto: 'AL DÍA',
  avatar_fondo: '#0D2D1A',
  avatar_color: '#22C55E',
};

export const BANNER_MOROSO = {
  clase: 'banner-bad',
  icono: 'fa-ban',
  titulo: 'Puesto moroso (ficticio)',
  detalle: 'Deuda pendiente (ficticio).',
  estado_clase: 'status-bad',
  punto_clase: 'dot-red',
  estado_texto: 'MOROSO',
  avatar_fondo: '#2D0D0D',
  avatar_color: '#EF4444',
};

export const BANNER_POR_VENCER = {
  clase: 'banner-warn',
  icono: 'fa-triangle-exclamation',
  titulo: 'Patente por vencer (ficticio)',
  detalle: 'Patente vence pronto (ficticio).',
  estado_clase: 'status-warn',
  punto_clase: 'dot-amber',
  estado_texto: 'POR VENCER',
  avatar_fondo: '#2D1D00',
  avatar_color: '#F59E0B',
};

export const BANNERS = [BANNER_OK, BANNER_MOROSO, BANNER_POR_VENCER];

export const RESPUESTA_VALIDA = {
  ok: true,
  resultado: FICHA,
  banner: BANNER_OK,
  resultadoPorDefecto: 'al_dia',
  token: 'token-ficticio',
  mensaje: null,
  mensajeTipo: null,
};

export const RESPUESTA_MOROSO = {
  ...RESPUESTA_VALIDA,
  resultado: { ...FICHA, estado: 'moroso', deuda: 12500 },
  banner: BANNER_MOROSO,
  resultadoPorDefecto: 'moroso',
};

export const RESPUESTA_POR_VENCER = {
  ...RESPUESTA_VALIDA,
  resultado: { ...FICHA, estado: 'vence' },
  banner: BANNER_POR_VENCER,
};

export const MENSAJE_INVALIDO = 'Puesto no encontrado (ficticio).';

/** Avisos de búsqueda de los otros dos tonos (`mensajeTipo` 'warn' y 'ok'). */
export const MENSAJE_AVISO = {
  warn: 'Demasiadas búsquedas seguidas (ficticio).',
  ok: 'Búsqueda lista (ficticio).',
} as const;

export function respuestaConMensaje(tipo: keyof typeof MENSAJE_AVISO) {
  return {
    ok: false,
    resultado: null,
    banner: null,
    resultadoPorDefecto: null,
    token: null,
    mensaje: MENSAJE_AVISO[tipo],
    mensajeTipo: tipo,
  };
}

export const RESPUESTA_INVALIDA = {
  ok: false,
  resultado: null,
  banner: null,
  resultadoPorDefecto: null,
  token: null,
  mensaje: MENSAJE_INVALIDO,
  mensajeTipo: 'bad',
};

/**
 * Abre el arnés en el tema pedido, con la sincronización de la cola simulada.
 *
 * Reintento ACOTADO a una sola causa medida (6-dic): en este host Chromium
 * aborta de vez en cuando la carga de módulos de Vite con
 * `net::ERR_NETWORK_CHANGED` (interfaces de red del host que cambian, ~1 de
 * cada 30 cargas) y la página queda en blanco. Solo si falló una petición por
 * ESE motivo se recarga, hasta 3 intentos; cualquier otro fallo sale tal cual.
 */
export async function abrir(page: Page, tema: Tema = 'oscuro'): Promise<void> {
  await page.route('**/fiscalizar/sincronizar', (ruta) =>
    ruta.fulfill({ json: { ok: true, sincronizadas: 0, pendientes: [] } }),
  );

  for (let intento = 1; ; intento++) {
    let redCambio = false;
    const alFallar = (peticion: Request): void => {
      if (peticion.failure()?.errorText === 'net::ERR_NETWORK_CHANGED') {
        redCambio = true;
      }
    };

    page.on('requestfailed', alFallar);

    try {
      await page.goto(`/?tema=${tema}`);
      await page.getByTestId('busqueda-puesto').waitFor({ state: 'visible', timeout: 10_000 });

      return;
    } catch (error) {
      if (!redCambio || intento >= 3) {
        throw error;
      }
    } finally {
      page.off('requestfailed', alFallar);
    }
  }
}

/** Simula `/fiscalizar/buscar` y devuelve las peticiones que llegaron. */
export async function simularBusqueda(page: Page, cuerpo: unknown, demoraMs = 0): Promise<Request[]> {
  const peticiones: Request[] = [];

  await page.route('**/fiscalizar/buscar', async (ruta) => {
    peticiones.push(ruta.request());

    if (demoraMs > 0) {
      await new Promise((resolver) => setTimeout(resolver, demoraMs));
    }

    await ruta.fulfill({ json: cuerpo });
  });

  return peticiones;
}

/** Busca un término con la búsqueda manual (equivale a leer el QR). */
export async function buscar(page: Page, termino: string): Promise<void> {
  await page.getByTestId('busqueda-puesto').fill(termino);
  await page.getByTestId('boton-buscar').click();
}

/** Lleva la pantalla al estado «QR válido» (ficha + formulario). */
export async function estadoValido(page: Page, tema: Tema = 'oscuro'): Promise<void> {
  await abrir(page, tema);
  await simularBusqueda(page, RESPUESTA_VALIDA);
  await buscar(page, 'A-12');
  await page.getByTestId('ficha-puesto').waitFor({ state: 'visible' });
}

/** Lleva la pantalla al estado «QR inválido» (aviso del servidor). */
export async function estadoInvalido(page: Page, tema: Tema = 'oscuro'): Promise<void> {
  await abrir(page, tema);
  await simularBusqueda(page, RESPUESTA_INVALIDA);
  await buscar(page, 'ZZ-99');
  await page.getByRole('main').getByRole('status').filter({ hasText: MENSAJE_INVALIDO }).waitFor();
}

/**
 * Lleva la pantalla al estado «sin conexión»: con la ficha abierta se corta la
 * red y se registra la visita, que cae a la cola offline del dispositivo.
 */
export async function estadoSinConexion(page: Page, tema: Tema = 'oscuro'): Promise<void> {
  await estadoValido(page, tema);
  await page.context().setOffline(true);
  await page.getByTestId('enviar-visita').click();
  await page.getByText('1 visita pendiente de sincronizar.').waitFor();
}

/** Espera a que los avisos flotantes (sonner) terminen de entrar. */
export async function avisosQuietos(page: Page): Promise<void> {
  const avisos = page.locator('[data-sonner-toast]');
  const total = await avisos.count();

  for (let i = 0; i < total; i++) {
    await avisos.nth(i).evaluate((nodo) =>
      Promise.all(nodo.getAnimations({ subtree: true }).map((animacion) => animacion.finished)),
    );
  }
}
```

### `e2e/harness/tests/scanner-logica.spec.ts`

```ts
import { expect, test } from '@playwright/test';
import {
  abrir,
  buscar,
  FICHA,
  MENSAJE_INVALIDO,
  RESPUESTA_INVALIDA,
  RESPUESTA_VALIDA,
  simularBusqueda,
} from './datos';

/**
 * CARACTERIZACIÓN de la pantalla del revisor QR: fija lo que NO puede cambiar
 * al pasarla a muni-ui (textos de negocio, endpoints, cuerpos de las
 * peticiones, cola offline, selectores del tour y de los E2E). Pasa en verde
 * sobre la base d2f175f y tiene que seguir en verde después de cada tarea.
 */
test.describe('T1 · la lógica del revisor QR no cambia', () => {
  test('T1 · estado normal: textos, pestañas y selectores del tour', async ({ page }) => {
    await abrir(page);

    await expect(page).toHaveTitle('Feria Control — Fiscalización en terreno');
    await expect(page.getByText('Feria — Municipalidad')).toBeVisible();
    await expect(page.getByText('Sistema de Fiscalización')).toBeVisible();
    await expect(page.getByRole('button', { name: 'Ayuda' })).toBeVisible();
    await expect(page.getByRole('button', { name: 'Activar cámara' })).toBeVisible();
    await expect(page.getByText('Cámara inactiva')).toBeVisible();
    await expect(page.getByText('Apunta al código QR del puesto')).toBeVisible();
    await expect(page.getByText('o buscar manualmente')).toBeVisible();
    await expect(page.getByLabel('RUT, N° de puesto o QR')).toHaveAttribute('placeholder', 'RUT, N° puesto o QR...');
    await expect(page.getByRole('button', { name: 'Buscar', exact: true })).toBeVisible();

    const pestanas: Array<[string, string, string]> = [
      ['Escanear QR', '/fiscalizar', 'ftab-scanner'],
      ['Puestos', '/fiscalizar/puestos', 'ftab-puestos'],
      ['Registrar', '/fiscalizar/registro', 'ftab-registro'],
      ['Historial', '/fiscalizar/historial', 'ftab-historial'],
    ];

    for (const [nombre, href, tour] of pestanas) {
      const enlace = page.locator(`[data-tour="${tour}"]`);

      await expect(enlace).toHaveAttribute('href', href);
      await expect(enlace).toContainText(nombre);
    }

    await expect(page.locator('[data-tour="ftab-scanner"]')).toHaveAttribute('aria-current', 'page');
    await expect(page.locator('[data-tour="scan-camara"]')).toHaveCount(1);
    await expect(page.locator('[data-tour="scan-buscar"]')).toHaveCount(1);
    await expect(page.locator('#reader')).toHaveCount(1);
    await expect(page.locator('a[href="/feria"]')).toHaveCount(1);
    await expect(page.locator('a[href="/fiscalizar"][title="Volver al inicio"]')).toBeVisible();
    await expect(page.getByRole('link', { name: 'Municipalidad de Graneros', exact: true })).toHaveAttribute(
      'href',
      '/fiscalizar',
    );
  });

  test('T1 · búsqueda vacía: avisa y no llama al servidor', async ({ page }) => {
    await abrir(page);
    const peticiones = await simularBusqueda(page, RESPUESTA_VALIDA);

    await page.getByTestId('boton-buscar').click();

    await expect(page.getByText('Ingresa un RUT, N° de puesto o escanea un QR.')).toBeVisible();
    expect(peticiones).toHaveLength(0);
  });

  test('T1 · QR válido: POST /fiscalizar/buscar con {q} y ficha completa', async ({ page }) => {
    await abrir(page);
    const peticiones = await simularBusqueda(page, RESPUESTA_VALIDA);

    await buscar(page, '  A-12  ');

    await expect(page.getByTestId('ficha-puesto')).toBeVisible();
    expect(peticiones).toHaveLength(1);
    expect(peticiones[0].method()).toBe('POST');
    expect(new URL(peticiones[0].url()).pathname).toBe('/fiscalizar/buscar');
    expect(peticiones[0].postDataJSON()).toEqual({ q: 'A-12' });
    expect(peticiones[0].headers()['x-csrf-token']).toBe('csrf-ficticio');

    const ficha = page.getByTestId('ficha-puesto');

    await expect(page.getByText('Puesto al día (ficticio)')).toBeVisible();
    await expect(page.getByText('Patente y pagos vigentes (ficticio).')).toBeVisible();
    await expect(ficha).toContainText('Ana Prueba');
    await expect(ficha).toContainText('RUT: 11.111.111-1');
    await expect(ficha).toContainText('AP');
    await expect(page.getByTestId('estado-puesto')).toHaveText(/AL DÍA/);

    for (const [rotulo, valor] of [
      ['N° Puesto', 'A-12'],
      ['Rubro', 'Frutas (ficticio)'],
      ['Patente vigente hasta', '31-12-2026'],
      ['Deuda pendiente', '$ 0 (Sin deuda)'],
    ]) {
      await expect(ficha).toContainText(rotulo);
      await expect(ficha).toContainText(valor);
    }

    await expect(page.getByLabel('Resultado de la visita')).toHaveValue('al_dia');
    await expect(page.getByLabel('Observación (opcional)')).toHaveAttribute('maxlength', '500');
    await expect(
      page.getByText('Describe lo que ves en el puesto. No escribas RUT, nombres ni otros datos personales.'),
    ).toBeVisible();
    await expect(page.getByText('0 / 500')).toBeVisible();
    await expect(page.getByRole('button', { name: 'Registrar visita' })).toBeVisible();
    await expect(page.getByRole('main').getByRole('link', { name: 'Historial' })).toHaveAttribute(
      'href',
      '/fiscalizar/historial',
    );
    await expect(page.getByRole('button', { name: 'Nueva búsqueda' })).toBeVisible();
  });

  test('T1 · deuda: formato chileno con punto de miles', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, { ...RESPUESTA_VALIDA, resultado: { ...FICHA, deuda: 12500 } });

    await buscar(page, 'A-12');

    await expect(page.getByTestId('ficha-puesto')).toContainText('$ 12.500');
  });

  test('T1 · registrar visita en línea: POST /fiscalizar/visitas con el contrato de siempre', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, RESPUESTA_VALIDA);
    const visitas: Array<Record<string, unknown>> = [];

    await page.route('**/fiscalizar/visitas', async (ruta) => {
      visitas.push(ruta.request().postDataJSON() as Record<string, unknown>);
      await ruta.fulfill({ json: { ok: true, mensaje: 'Visita registrada (ficticia).', tipo: 'ok', visita_id: 1 } });
    });

    await buscar(page, 'A-12');
    await page.getByTestId('resultado-visita').selectOption('moroso');
    await page.getByTestId('observacion-visita').fill('  Todo en orden (ficticio)  ');
    await page.getByTestId('enviar-visita').click();

    await expect(page.getByText('Visita registrada (ficticia).')).toBeVisible();
    expect(visitas).toHaveLength(1);
    expect(Object.keys(visitas[0]).sort()).toEqual(['client_uuid', 'observacion', 'resultado', 'token']);
    expect(visitas[0].client_uuid).toMatch(/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/);
    expect(visitas[0].resultado).toBe('moroso');
    expect(visitas[0].observacion).toBe('Todo en orden (ficticio)');
    expect(visitas[0].token).toBe('token-ficticio');
    await expect(page.getByTestId('ficha-puesto')).toHaveCount(0);
    await expect(page.getByTestId('busqueda-puesto')).toHaveValue('');
  });

  test('T1 · nueva búsqueda limpia la ficha', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, RESPUESTA_VALIDA);
    await buscar(page, 'A-12');
    await expect(page.getByTestId('ficha-puesto')).toBeVisible();

    await page.getByRole('button', { name: 'Nueva búsqueda' }).click();

    await expect(page.getByTestId('ficha-puesto')).toHaveCount(0);
    await expect(page.getByTestId('busqueda-puesto')).toHaveValue('');
  });

  test('T1 · QR inválido: aviso anunciado con el texto del servidor y sin ficha', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, RESPUESTA_INVALIDA);

    await buscar(page, 'ZZ-99');

    await expect(
      page.locator('main [aria-live="polite"] [role="status"]').filter({ hasText: MENSAJE_INVALIDO }),
    ).toBeVisible();
    await expect(page.getByTestId('ficha-puesto')).toHaveCount(0);
  });

  test('T1 · sin conexión al buscar: avisa «Sin conexión con el servidor.»', async ({ page }) => {
    await abrir(page);
    await page.route('**/fiscalizar/buscar', (ruta) => ruta.abort('internetdisconnected'));

    await buscar(page, 'A-12');

    await expect(page.getByText('Sin conexión con el servidor.')).toBeVisible();
  });

  test('T1 · sin conexión al registrar: la visita va a la cola offline', async ({ page }) => {
    await abrir(page);
    await simularBusqueda(page, RESPUESTA_VALIDA);
    let visitasEnviadas = 0;

    await page.route('**/fiscalizar/visitas', async (ruta) => {
      visitasEnviadas++;
      await ruta.abort('internetdisconnected');
    });

    await buscar(page, 'A-12');
    await expect(page.getByTestId('ficha-puesto')).toBeVisible();
    await page.context().setOffline(true);
    await page.getByTestId('enviar-visita').click();

    await expect(page.getByText(/Conexión ausente\. La fiscalización se guardó localmente en el dispositivo/)).toBeVisible();
    await expect(page.getByText('1 visita pendiente de sincronizar.')).toBeVisible();
    await expect(page.getByTestId('ficha-puesto')).toHaveCount(0);
    expect(visitasEnviadas).toBe(0);
  });
});
```

### `e2e/tsconfig.json`

Cambiar solo la línea de `include`:

```json
  "include": ["*.ts", "tests/**/*.ts", "manual/**/*.ts", "harness/**/*.ts"],
```

(`main.tsx` del arnés no entra en ningún `tsc`: lo compila Vite. Es aceptable: es código de prueba de 50 líneas.)

**Verde** (sobre el código de la base, sin tocar `resources/`), dos veces seguidas para descartar intermitencia:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 1 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness && e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 1 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
```

Esperado: `9 passed` dos veces; TSC exit 0. Si un test de T1 falla sobre la base, el arnés está mal: corregir
SOLO el arnés (nunca `resources/`) y, si no se puede, `bloqueo.md`.

Commit:

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui add -- e2e/harness.config.ts e2e/harness/terreno/index.html e2e/harness/terreno/main.tsx e2e/harness/terreno/vite.config.mjs e2e/harness/tests/datos.ts e2e/harness/tests/scanner-logica.spec.ts
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "test(terreno): arnés sin Laravel y caracterización del revisor QR antes de pasarlo a muni-ui" -- e2e/harness.config.ts e2e/harness/terreno/index.html e2e/harness/terreno/main.tsx e2e/harness/terreno/vite.config.mjs e2e/harness/tests/datos.ts e2e/harness/tests/scanner-logica.spec.ts e2e/tsconfig.json
```

Controles post-commit (si cualquiera ≠0: `bloqueo.md`):

```
test "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui show --name-only --format= HEAD | sort | tr '\n' ' ')" = "e2e/harness.config.ts e2e/harness/terreno/index.html e2e/harness/terreno/main.tsx e2e/harness/terreno/vite.config.mjs e2e/harness/tests/datos.ts e2e/harness/tests/scanner-logica.spec.ts e2e/tsconfig.json "
test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ':!.superpowers')"
```

---

## Tarea 2: componentes muni locales + hoja `muni-react.css` + ResultadoFicha y FormularioVisita

Archivos: nuevos `resources/css/muni-react.css`, `resources/js/components/muni/{MuniBoton,MuniTarjeta,MuniAviso,
MuniInsignia,MuniCampo,MuniDesplegable,MuniAreaTexto,MuniEtiqueta,MuniEsqueleto,MuniIniciales,MuniFranjaGob,
MuniEscudo,MuniSolapas}.tsx`, `resources/js/components/muni/tonos.ts`, `e2e/harness/tests/scanner-muni-ui.spec.ts`;
modificados `resources/css/terreno.css` (una línea), `resources/js/components/terreno/ResultadoFicha.tsx`,
`resources/js/components/terreno/FormularioVisita.tsx`.

(Los componentes de la cabecera —franja, escudo, solapas, esqueleto— se crean acá porque son la misma capa; se usan en
la Tarea 3.)

### Test primero: `e2e/harness/tests/scanner-muni-ui.spec.ts` (bloque T2; la Tarea 3 le agrega el bloque T3)

```ts
import { readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { expect, test } from '@playwright/test';
import {
  abrir as abrirNormal,
  BANNERS,
  buscar,
  estadoValido,
  RESPUESTA_MOROSO,
  RESPUESTA_POR_VENCER,
  simularBusqueda,
} from './datos';

/**
 * La pantalla del revisor QR usa los componentes muni (resources/js/components/muni)
 * y ya no los primitives genéricos de resources/js/components/ui. La única
 * excepción es `ui/sonner` (`avisar` y `Toaster`): es el mecanismo de avisos
 * que usa la lógica y se conserva.
 */
const RAIZ = resolve(__dirname, '../../..');

function codigo(relativo: string): string {
  return readFileSync(resolve(RAIZ, relativo), 'utf8');
}

const IMPORT_UI_GENERICO = /from\s+['"][^'"]*\/ui\/(?!sonner['"])[^'"]*['"]/g;
const IMPORT_MUNI = /from\s+['"][^'"]*\/muni\/[^'"]+['"]/;

function comprobarImports(relativo: string): void {
  const fuente = codigo(relativo);

  expect(fuente.match(IMPORT_UI_GENERICO) ?? [], `${relativo} todavía importa components/ui`).toEqual([]);
  expect(fuente, `${relativo} no importa ningún componente muni`).toMatch(IMPORT_MUNI);
}

test.describe('T2 · ResultadoFicha y FormularioVisita usan muni-ui', () => {
  test('T2 · ResultadoFicha.tsx no importa components/ui y sí components/muni', () => {
    comprobarImports('resources/js/components/terreno/ResultadoFicha.tsx');
  });

  test('T2 · FormularioVisita.tsx no importa components/ui y sí components/muni', () => {
    comprobarImports('resources/js/components/terreno/FormularioVisita.tsx');
  });

  test('T2 · la ficha se pinta con tarjeta, aviso, insignia e iniciales muni', async ({ page }) => {
    await estadoValido(page);

    const ficha = page.getByTestId('ficha-puesto');

    await expect(ficha).toHaveClass(/\bmuni-card\b/);
    await expect(page.locator('.muni-alert[data-tono="ok"]')).toContainText('Puesto al día (ficticio)');
    await expect(page.getByTestId('estado-puesto')).toHaveClass(/\bmuni-badge\b/);
    await expect(page.getByTestId('estado-puesto')).toHaveAttribute('data-tono', 'ok');
    await expect(ficha.locator('.muni-iniciales')).toHaveText('AP');
    // La ficha no contiene ningún primitive shadcn (todos llevan data-slot).
    await expect(ficha.locator('[data-slot]')).toHaveCount(0);
  });

  test('T2 · el formulario usa campos, etiquetas y botones muni (select nativo)', async ({ page }) => {
    await estadoValido(page);

    await expect(page.locator('label.muni-label[for="visita-resultado"]')).toHaveCount(1);
    await expect(page.locator('label.muni-label[for="visita-observacion"]')).toHaveCount(1);
    await expect(page.locator('select#visita-resultado')).toHaveClass(/\bmuni-field\b/);
    await expect(page.locator('textarea#visita-observacion')).toHaveClass(/\bmuni-field\b/);
    await expect(page.getByTestId('enviar-visita')).toHaveClass(/\bmuni-btn\b/);
    await expect(page.getByRole('main').getByRole('link', { name: 'Historial' })).toHaveClass(/\bmuni-btn\b/);
    await expect(page.getByRole('button', { name: 'Nueva búsqueda' })).toHaveClass(/\bmuni-btn--primary\b/);
  });

  test('T2 · el estado del puesto se dice con texto e ícono, no solo con color', async ({ page }) => {
    await estadoValido(page);

    const aviso = page.locator('.muni-alert[data-tono="ok"]');
    const icono = aviso.locator('.muni-alert__icono');

    await expect(icono).toHaveAttribute('aria-hidden', 'true');
    await expect(icono.locator('svg, i')).toHaveCount(1);
    // Con `icono` (el del servidor) se pinta ese y no el glifo del tono.
    await expect(icono.locator('i.fa-solid.fa-circle-check')).toHaveCount(1);
    await expect(aviso.locator('.muni-alert__titulo')).toHaveText('Puesto al día (ficticio)');

    const insignia = page.getByTestId('estado-puesto');

    await expect(insignia.locator('.muni-badge__punto')).toHaveAttribute('aria-hidden', 'true');
    await expect(insignia).toHaveText(/\S/);
  });

  for (const [nombre, respuesta, tono] of [
    ['por vencer', RESPUESTA_POR_VENCER, 'warn'],
    ['moroso', RESPUESTA_MOROSO, 'danger'],
  ] as const) {
    test(`T2 · estado ${nombre}: aviso e insignia con tono ${tono}`, async ({ page }) => {
      await abrirNormal(page);
      await simularBusqueda(page, respuesta);
      await buscar(page, 'A-12');
      await page.getByTestId('ficha-puesto').waitFor({ state: 'visible' });

      await expect(page.locator(`main .muni-alert[data-tono="${tono}"]`)).toContainText(respuesta.banner.titulo);
      await expect(page.getByTestId('estado-puesto')).toHaveAttribute('data-tono', tono);
      await expect(page.getByTestId('estado-puesto')).toContainText(respuesta.banner.estado_texto);
    });
  }

  test('T2 · las iniciales usan los colores del servidor y su borde es CSS válido', async ({ page }) => {
    // Los fixtures llevan hex, como el servidor: nunca `var(--…)` (el borde es `${avatar_color}44`).
    for (const banner of BANNERS) {
      expect(banner.avatar_fondo).toMatch(/^#[0-9A-F]{6}$/);
      expect(banner.avatar_color).toMatch(/^#[0-9A-F]{6}$/);
    }

    await estadoValido(page);

    const iniciales = page.getByTestId('ficha-puesto').locator('.muni-iniciales');

    await expect(iniciales).toHaveCount(1);

    const avatar = await iniciales.evaluate((nodo) => {
      const estilo = getComputedStyle(nodo);

      return {
        fondo: estilo.backgroundColor,
        color: estilo.color,
        borde: `${estilo.borderTopWidth} ${estilo.borderTopStyle} ${estilo.borderTopColor}`,
      };
    });

    // #0D2D1A, #22C55E y #22C55E44 (alfa 0x44/255).
    expect(avatar).toEqual({
      fondo: 'rgb(13, 45, 26)',
      color: 'rgb(34, 197, 94)',
      borde: '1px solid rgba(34, 197, 94, 0.267)',
    });
  });
});
```

(La Tarea 3 agrega su bloque al final de este mismo archivo y reutiliza `comprobarImports`.)

**Rojo:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 2 --rojo 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness -g "T2 ·"'
```

Esperado: **8 failed, 0 passed** (los 2 estáticos encuentran `from '../ui/…'`; los 6 de DOM no encuentran clases
`muni-*`: ficha, formulario, texto+ícono, por vencer, moroso e iniciales).

### Implementación

**`resources/css/terreno.css`**: agregar UNA línea inmediatamente después de
`@import '../../vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui.css';` (l.69):

```css
@import './muni-react.css';
```

Nada más cambia en `terreno.css`.

**`resources/css/muni-react.css`** (contenido completo):

```css
/*
 * COMPONENTES MUNI PARA LA APP REACT DE TERRENO
 * ============================================================================
 * `laravel-muni-ui` (v0.22.4) no trae componentes React: sus componentes son
 * Blade (`<x-muni::button>`…) y sus reglas viven en bloques `@once <style>` o
 * en `style="…"` dentro de cada Blade, que una página React no carga. Esta hoja
 * PORTA esas reglas a clases con los mismos nombres (`.muni-btn`, `.muni-card`,
 * `.muni-alert`, `.muni-badge`, `.muni-skel`, `.muni-gob-stripe`…) para que
 * los componentes de `resources/js/components/muni/` se vean como los del panel.
 *
 * Solo tokens `--muni-*` (cero colores literales): el color, el radio, la
 * sombra y la duración salen del paquete, en las dos paletas. Si falta un tono,
 * se agrega EN EL PAQUETE, no acá. Fuente de cada regla: el Blade homónimo en
 * vendor/muni-graneros/laravel-muni-ui/resources/views/components/.
 *
 * Diferencia deliberada con el Blade: alto y ancho mínimos de 44 px en todo lo
 * que se toca (terreno: guantes, sol, teléfono propio; WCAG 2.2 AA 2.5.8 pide
 * 24 y el ecosistema fija 44 en terreno).
 */
@layer components {
    /* ── button.blade.php ─────────────────────────────────────────────── */
    .muni-btn {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        gap: 7px;
        min-height: 44px;
        min-width: 44px;
        font-family: var(--muni-font-sans);
        font-weight: 600;
        line-height: 1;
        white-space: nowrap;
        cursor: pointer;
        border-radius: var(--muni-radius-sm);
        border: 1px solid transparent;
        text-decoration: none;
        transition:
            background-color var(--muni-dur) var(--muni-ease),
            border-color var(--muni-dur) var(--muni-ease),
            transform var(--muni-dur) var(--muni-ease),
            box-shadow var(--muni-dur) var(--muni-ease);
    }

    .muni-btn--sm { padding: 6px 12px; font-size: 12.5px; }
    .muni-btn--md { padding: 9px 16px; font-size: 13.5px; }
    .muni-btn--lg { padding: 11px 20px; font-size: 15px; }

    .muni-btn:focus-visible {
        outline: 3px solid var(--muni-focus);
        outline-offset: 2px;
        box-shadow: var(--muni-ring);
    }

    .muni-btn:active { transform: translateY(1px); }

    .muni-btn:disabled,
    .muni-btn[aria-disabled='true'] {
        opacity: 0.5;
        cursor: not-allowed;
        pointer-events: none;
    }

    .muni-btn--primary { background: var(--muni-accent); color: var(--muni-on-accent); }
    .muni-btn--primary:hover { background: var(--muni-accent-strong); box-shadow: var(--muni-shadow); }

    .muni-btn--ghost { background: transparent; color: var(--muni-text); border-color: var(--muni-border); }
    .muni-btn--ghost:hover { background: var(--muni-surface-2); border-color: var(--muni-border-2); }

    .muni-btn--subtle { background: var(--muni-surface-2); color: var(--muni-text); }
    .muni-btn--subtle:hover { background: var(--muni-surface-3); }

    /* El Blade pinta el hover de peligro con un blanco literal; acá no hay
       literales: el hover solo refuerza el borde. */
    .muni-btn--danger {
        background: var(--muni-danger-bg);
        color: var(--muni-danger-fg);
        border-color: var(--muni-danger-border);
    }
    .muni-btn--danger:hover { border-color: var(--muni-danger-fg); }

    /* ── card.blade.php ───────────────────────────────────────────────── */
    .muni-card {
        background: var(--muni-surface);
        color: var(--muni-text);
        border: 1px solid var(--muni-border);
        border-radius: var(--muni-radius-lg);
        box-shadow: var(--muni-shadow);
        overflow: hidden;
        transition: box-shadow var(--muni-dur) var(--muni-ease);
    }

    /* ── alert.blade.php ──────────────────────────────────────────────── */
    .muni-alert {
        display: flex;
        align-items: flex-start;
        gap: 10px;
        width: 100%;
        padding: 12px 14px;
        border: 1px solid;
        border-radius: var(--muni-radius);
        font-family: var(--muni-font-sans);
        font-size: 13.5px;
        line-height: 1.45;
    }
    .muni-alert--ok { color: var(--muni-ok-fg); background: var(--muni-ok-bg); border-color: var(--muni-ok-border); }
    .muni-alert--warn { color: var(--muni-warn-fg); background: var(--muni-warn-bg); border-color: var(--muni-warn-border); }
    .muni-alert--danger { color: var(--muni-danger-fg); background: var(--muni-danger-bg); border-color: var(--muni-danger-border); }
    .muni-alert--info { color: var(--muni-info-fg); background: var(--muni-info-bg); border-color: var(--muni-info-border); }
    .muni-alert__icono { display: inline-flex; flex-shrink: 0; margin-top: 2px; }
    .muni-alert__cuerpo { display: flex; flex-direction: column; gap: 2px; min-width: 0; }
    .muni-alert__titulo { font-weight: 700; }

    /* ── badge.blade.php ──────────────────────────────────────────────── */
    .muni-badge {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        padding: 3px 9px;
        font-family: var(--muni-font-mono);
        font-size: 11px;
        font-weight: 600;
        line-height: 1;
        letter-spacing: 0.02em;
        white-space: nowrap;
        border-radius: 999px;
        border: 1px solid;
    }
    .muni-badge--neutral { color: var(--muni-muted); background: var(--muni-surface-3); border-color: var(--muni-border); }
    .muni-badge--ok { color: var(--muni-ok-fg); background: var(--muni-ok-bg); border-color: var(--muni-ok-border); }
    .muni-badge--warn { color: var(--muni-warn-fg); background: var(--muni-warn-bg); border-color: var(--muni-warn-border); }
    .muni-badge--danger { color: var(--muni-danger-fg); background: var(--muni-danger-bg); border-color: var(--muni-danger-border); }
    .muni-badge--info { color: var(--muni-info-fg); background: var(--muni-info-bg); border-color: var(--muni-info-border); }
    .muni-badge__punto {
        width: 6px;
        height: 6px;
        border-radius: 50%;
        background: currentColor;
        box-shadow: var(--muni-glow);
    }

    /* ── input / select / textarea .blade.php ─────────────────────────── */
    .muni-field {
        display: block;
        width: 100%;
        min-width: 0;
        min-height: 44px;
        padding: 8px 12px;
        font-family: var(--muni-font-sans);
        font-size: 16px; /* bajo 16 px iOS hace zoom al enfocar */
        color: var(--muni-text);
        background: var(--muni-surface);
        border: 1px solid var(--muni-field-border); /* 3:1 contra la superficie (1.4.11) */
        border-radius: var(--muni-radius-sm);
        transition: border-color var(--muni-dur) var(--muni-ease);
    }
    .muni-field::placeholder { color: var(--muni-muted); }
    .muni-field:focus-visible { outline: 3px solid var(--muni-focus); outline-offset: 2px; }
    .muni-field[aria-invalid='true'] { border-color: var(--muni-field-border-error); }
    .muni-field:disabled { opacity: 0.5; cursor: not-allowed; }
    .muni-field--area { min-height: 64px; resize: vertical; }

    .muni-label {
        display: block;
        font-family: var(--muni-font-sans);
        font-size: 12px;
        font-weight: 600;
        line-height: 1.3;
        color: var(--muni-muted);
    }

    /* ── skeleton.blade.php ───────────────────────────────────────────── */
    .muni-skel {
        position: relative;
        display: block;
        overflow: hidden;
        background: var(--muni-surface-3);
        border-radius: var(--muni-radius-sm);
    }
    .muni-skel::after {
        content: '';
        position: absolute;
        inset: 0;
        background: linear-gradient(90deg, transparent, color-mix(in srgb, var(--muni-text) 6%, transparent), transparent);
        transform: translateX(-100%);
        animation: muni-shimmer 1.4s infinite;
    }
    @media (prefers-reduced-motion: reduce) {
        .muni-skel::after { animation: none; }
    }

    /* ── avatar.blade.php (iniciales del feriante; color lo manda el servidor) ── */
    .muni-iniciales {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        width: 48px;
        height: 48px;
        border-radius: var(--muni-radius);
        font-family: var(--muni-font-sans);
        font-size: 20px;
        font-weight: 700;
        background: var(--muni-surface-3);
        color: var(--muni-text);
        border: 1px solid var(--muni-border);
    }

    .muni-avatar-enlace {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        width: 44px;
        height: 44px;
        border-radius: 50%;
        font-family: var(--muni-font-sans);
        font-size: 13px;
        font-weight: 700;
        text-decoration: none;
        background: var(--muni-accent-soft);
        color: var(--muni-accent);
        border: 1px solid var(--muni-border);
    }
    .muni-avatar-enlace:focus-visible { outline: 3px solid var(--muni-focus); outline-offset: 2px; }

    .muni-sep { flex-shrink: 0; height: 1px; width: 100%; background: var(--muni-border); }

    /* ── topbar.blade.php + gob-stripe.blade.php + gob-escudo.blade.php ── */
    .muni-topbar {
        display: flex;
        align-items: center;
        gap: 10px;
        padding: 5px 12px 0; /* los 5 px de arriba son de la franja */
        background: var(--muni-surface);
        border-bottom: 1px solid var(--muni-border);
    }
    .muni-gob-stripe {
        position: absolute;
        top: 0;
        left: 0;
        right: 0;
        display: flex;
        height: 5px;
    }
    /* Ancho y estilo por separado, NUNCA el atajo `border-top: 5px solid`: el
       atajo fija el color en currentColor y, con especificidad (0,1,1), le gana
       a las siete clases de color (0,1,0): la franja saldría de un solo color. */
    .muni-gob-stripe > i { flex: 1; border-top-width: 5px; border-top-style: solid; }
    .muni-gob-stripe__lima { border-top-color: var(--muni-gob-lima); }
    .muni-gob-stripe__petroleo { border-top-color: var(--muni-gob-petroleo); }
    .muni-gob-stripe__oro { border-top-color: var(--muni-gob-oro); }
    .muni-gob-stripe__naranja { border-top-color: var(--muni-gob-naranja); }
    .muni-gob-stripe__celeste { border-top-color: var(--muni-gob-celeste); }
    .muni-gob-stripe__carmin { border-top-color: var(--muni-gob-carmin); }
    .muni-gob-stripe__gris { border-top-color: var(--muni-gob-gris); }

    /* Placa del escudo: el PNG tiene contorno petróleo casi negro y sobre la
       superficie oscura se pierde; la placa es un token con dos ramas. */
    .muni-escudo-placa {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        flex-shrink: 0;
        min-width: 44px;
        min-height: 44px;
        padding: 4px 8px;
        background: var(--muni-logo-plate);
        border-radius: var(--muni-radius-sm);
        text-decoration: none;
    }
    .muni-escudo-placa:focus-visible { outline: 3px solid var(--muni-focus); outline-offset: 2px; }
    .muni-escudo { display: block; flex-shrink: 0; object-fit: contain; }

    /* ── tabs-ruta.blade.php (solapas que son ENLACES entre páginas) ───── */
    .muni-solapas {
        display: flex;
        align-items: stretch;
        gap: 4px;
        overflow-x: auto;
        background: var(--muni-surface);
        border-bottom: 1px solid var(--muni-border);
    }
    .muni-solapa {
        display: inline-flex;
        align-items: center;
        gap: 8px;
        flex-shrink: 0;
        min-height: 44px;
        padding: 0 14px;
        font-family: var(--muni-font-sans);
        font-size: 14px;
        font-weight: 500;
        white-space: nowrap;
        text-decoration: none;
        color: var(--muni-muted);
        border-bottom: 2px solid transparent;
        transition: color var(--muni-dur) var(--muni-ease), border-color var(--muni-dur) var(--muni-ease);
    }
    .muni-solapa:hover { color: var(--muni-text); }
    .muni-solapa[aria-current='page'] { color: var(--muni-accent); border-bottom-color: var(--muni-accent); }
    .muni-solapa:focus-visible { outline: 3px solid var(--muni-focus); outline-offset: -3px; }
}

@keyframes muni-shimmer {
    100% {
        transform: translateX(100%);
    }
}

/* El foco nunca queda tapado por la cabecera fija del terreno (WCAG 2.2 AA
   2.4.11): 56 px de cabecera + 45 px de solapas + 8 de aire. Las medidas son
   las de CascaraTerreno (h-14, top-14). */
html:has(.muni-topbar) {
    scroll-padding-top: 112px;
}

/* `terreno.css` fija `html { color-scheme: dark }` (la app de calle es siempre
   oscura). Solo cuando alguien pide la paleta clara de muni-ui (hoy, el arnés
   de pruebas: `app.blade.php` nunca pone `data-muni-theme="light"`) los
   controles nativos —el <select>, las barras de desplazamiento— se pintan en
   claro. Especificidad (0,1,1) > `html` (0,0,1): gana sin `!important`. */
html[data-muni-theme='light'] {
    color-scheme: light;
}
```

**`resources/js/components/muni/tonos.ts`**:

```ts
import { varianteDelBanner } from '../../lib/estados';
import type { TipoMensaje } from '../../lib/tipos';

/** Los tonos de estado de muni-ui (alert y badge). */
export type TonoMuni = 'ok' | 'warn' | 'danger' | 'info';

/**
 * El tono muni de una clase de estado del servidor (`banner-ok`,
 * `status-warn`, `banner-bad`…). Reusa `varianteDelBanner` —la misma
 * traducción que usan Puestos y la versión shadcn— para que no haya dos
 * verdades sobre qué clase es qué estado.
 */
export function tonoDelEstado(clase: string): Exclude<TonoMuni, 'info'> {
    const variante = varianteDelBanner(clase);

    if (variante === 'destructive') {
        return 'danger';
    }

    return variante === 'warning' ? 'warn' : 'ok';
}

/** El tono del aviso de búsqueda (`ok` | `warn` | cualquier otro → peligro). */
export function tonoDelMensaje(tipo: TipoMensaje | null): Exclude<TonoMuni, 'info'> {
    if (tipo === 'ok') {
        return 'ok';
    }

    return tipo === 'warn' ? 'warn' : 'danger';
}
```

**`resources/js/components/muni/MuniBoton.tsx`**:

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Variantes y tamaños de `<x-muni::button>` (muni-ui). */
export type VarianteBoton = 'primary' | 'ghost' | 'subtle' | 'danger';
export type TamanoBoton = 'sm' | 'md' | 'lg';

interface Apariencia {
    variante?: VarianteBoton;
    tamano?: TamanoBoton;
}

function clases(variante: VarianteBoton, tamano: TamanoBoton, className?: string): string {
    return cn('muni-btn', `muni-btn--${variante}`, `muni-btn--${tamano}`, className);
}

/** Botón de muni-ui (`<x-muni::button>`) para React. Mínimo 44×44 (terreno). */
export function MuniBoton({
    variante = 'primary',
    tamano = 'md',
    type = 'button',
    className,
    ...props
}: ComponentProps<'button'> & Apariencia) {
    return <button type={type} className={clases(variante, tamano, className)} {...props} />;
}

/** El mismo botón cuando navega (`<x-muni::button href>`): un `<a>` de verdad. */
export function MuniBotonEnlace({
    variante = 'primary',
    tamano = 'md',
    className,
    ...props
}: ComponentProps<'a'> & Apariencia & { href: string }) {
    return <a className={clases(variante, tamano, className)} {...props} />;
}
```

**`resources/js/components/muni/MuniTarjeta.tsx`**:

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Tarjeta de muni-ui (`<x-muni::card flush>`): sin relleno, lo pone el contenido. */
export function MuniTarjeta({ className, ...props }: ComponentProps<'section'>) {
    return <section className={cn('muni-card', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniAviso.tsx`** — los cuatro glifos se copian **tal cual** (mismos `viewBox`,
`path`, `circle`, `stroke-width="1.8"`, `width`/`height` 16) del arreglo `$glifos` de
`vendor/muni-graneros/laravel-muni-ui/resources/views/components/alert.blade.php`, pasados a JSX
(`stroke-width`→`strokeWidth`, `stroke-linecap`→`strokeLinecap`, `stroke-linejoin`→`strokeLinejoin`):

```tsx
import type { ReactNode } from 'react';
import { cn } from '../../lib/utils';
import type { TonoMuni } from './tonos';

interface Props {
    tono: TonoMuni;
    titulo?: ReactNode;
    /** Ícono propio (marcado del desarrollador, nunca datos); sin él, el glifo del tono. */
    icono?: ReactNode;
    /** El rol lo decide quien lo usa (como en muni-ui ≥0.19): status | alert | note. */
    role?: 'status' | 'alert' | 'note';
    className?: string;
    children?: ReactNode;
}

/** Atributos comunes de los cuatro glifos (los de alert.blade.php). */
const SVG = {
    viewBox: '0 0 20 20',
    fill: 'none',
    stroke: 'currentColor',
    strokeWidth: 1.8,
    width: 16,
    height: 16,
    'aria-hidden': true,
    focusable: false,
} as const;

/**
 * Glifo por tono, para que el estado no se comunique solo con el color
 * (WCAG 1.4.1): círculo con visto, triángulo, octógono con cruz, círculo con «i».
 * Copiados de vendor/muni-graneros/laravel-muni-ui/resources/views/components/alert.blade.php:56-61 (v0.22.4).
 */
function Glifo({ tono }: { tono: TonoMuni }) {
    switch (tono) {
        case 'ok':
            return (
                <svg {...SVG} data-glifo="ok">
                    <circle cx="10" cy="10" r="7.5" />
                    <path d="M6.6 10.3l2.3 2.3 4.6-4.9" strokeLinecap="round" strokeLinejoin="round" />
                </svg>
            );
        case 'warn':
            return (
                <svg {...SVG} data-glifo="warn">
                    <path d="M10 3.2L18 17H2L10 3.2z" strokeLinejoin="round" />
                    <path d="M10 8.2v4M10 14.4v.2" strokeLinecap="round" />
                </svg>
            );
        case 'danger':
            return (
                <svg {...SVG} data-glifo="danger">
                    <path d="M6.7 2.5h6.6l4.2 4.2v6.6l-4.2 4.2H6.7l-4.2-4.2V6.7z" strokeLinejoin="round" />
                    <path d="M7.5 7.5l5 5M12.5 7.5l-5 5" strokeLinecap="round" />
                </svg>
            );
        default:
            return (
                <svg {...SVG} data-glifo="info">
                    <circle cx="10" cy="10" r="7.5" />
                    <path d="M10 9.2v4.6M10 6.4v.2" strokeLinecap="round" />
                </svg>
            );
    }
}

/** Aviso de muni-ui (`<x-muni::alert>`) para React. */
export function MuniAviso({ tono, titulo, icono, role, className, children }: Props) {
    return (
        <div className={cn('muni-alert', `muni-alert--${tono}`, className)} data-tono={tono} role={role}>
            <span className="muni-alert__icono" aria-hidden="true">
                {icono ?? <Glifo tono={tono} />}
            </span>
            <div className="muni-alert__cuerpo">
                {titulo !== undefined ? <div className="muni-alert__titulo">{titulo}</div> : null}
                {children}
            </div>
        </div>
    );
}
```

(Los cuatro SVG son los del Blade, ya en JSX; no hace falta abrir el Blade. Cuando se pasa `icono`, el glifo no se
pinta: lo cubre T2 con el ícono del servidor en la ficha; el caso sin `icono` lo cubre T3 con
`svg[data-glifo="danger"]` en el aviso de QR inválido.)

**`resources/js/components/muni/MuniInsignia.tsx`**:

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';
import type { TonoMuni } from './tonos';

/** Insignia de muni-ui (`<x-muni::badge>`): texto + punto del tono. */
export function MuniInsignia({
    tono = 'neutral',
    punto = true,
    className,
    children,
    ...props
}: ComponentProps<'span'> & { tono?: TonoMuni | 'neutral'; punto?: boolean }) {
    return (
        <span className={cn('muni-badge', `muni-badge--${tono}`, className)} data-tono={tono} {...props}>
            {punto ? <span className="muni-badge__punto" aria-hidden="true" /> : null}
            {children}
        </span>
    );
}
```

**`resources/js/components/muni/MuniCampo.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Campo de texto de muni-ui (`<x-muni::input>`, solo el control: la etiqueta va aparte). */
export function MuniCampo({ className, type = 'text', ...props }: ComponentProps<'input'>) {
    return <input type={type} className={cn('muni-field', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniDesplegable.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** `<select>` NATIVO a propósito (`<x-muni::select>`): los E2E usan selectOption (ver ui/select.tsx). */
export function MuniDesplegable({ className, ...props }: ComponentProps<'select'>) {
    return <select className={cn('muni-field', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniAreaTexto.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Área de texto de muni-ui (`<x-muni::textarea>`). */
export function MuniAreaTexto({ className, ...props }: ComponentProps<'textarea'>) {
    return <textarea className={cn('muni-field', 'muni-field--area', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniEtiqueta.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Etiqueta de muni-ui. `htmlFor` obligatorio: la etiqueta siempre apunta a su control. */
export function MuniEtiqueta({ className, ...props }: ComponentProps<'label'> & { htmlFor: string }) {
    return <label className={cn('muni-label', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniEsqueleto.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Esqueleto de muni-ui (`<x-muni::skeleton>`). Decorativo: el estado lo anuncia la región viva de la pantalla. */
export function MuniEsqueleto({ className, ...props }: ComponentProps<'span'>) {
    return <span aria-hidden="true" className={cn('muni-skel', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniIniciales.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Iniciales del feriante. El `style` con avatar_fondo/avatar_color lo manda el servidor y se respeta. */
export function MuniIniciales({ className, ...props }: ComponentProps<'span'>) {
    return <span className={cn('muni-iniciales', className)} {...props} />;
}
```

**`resources/js/components/muni/MuniFranjaGob.tsx`** (contenido completo; no necesita imports):

```tsx
/** La franja de 7 colores del sitio municipal (gob-stripe.blade.php). Decorativa. */
const COLORES = ['lima', 'petroleo', 'oro', 'naranja', 'celeste', 'carmin', 'gris'] as const;

export function MuniFranjaGob() {
    return (
        <div className="muni-gob-stripe" role="presentation" aria-hidden="true">
            {COLORES.map((color) => (
                <i key={color} className={`muni-gob-stripe__${color}`} />
            ))}
        </div>
    );
}
```

**`resources/js/components/muni/MuniEscudo.tsx`** (contenido completo; no necesita imports):

```tsx
/**
 * Escudo oficial (gob-escudo.blade.php). La URL la manda el servidor (prop `logoUrl` de la página).
 * `alt` por prop: dentro de un enlace, el alt ES el nombre del enlace y tiene que decir el destino
 * (WCAG 2.4.4), no describir la imagen. Por omisión, el del Blade.
 */
export function MuniEscudo({
    src,
    tamano = 36,
    alt = 'Escudo de la Municipalidad de Graneros',
}: {
    src: string;
    tamano?: number;
    alt?: string;
}) {
    return <img src={src} width={tamano} height={tamano} alt={alt} className="muni-escudo" />;
}
```

**`resources/js/components/muni/MuniSolapas.tsx`** (contenido completo):

```tsx
import type { ComponentProps } from 'react';
import { cn } from '../../lib/utils';

/** Solapas que son ENLACES (tabs-ruta.blade.php): cada una es una página con su URL. */
export function MuniSolapas({ className, ...props }: ComponentProps<'nav'>) {
    return <nav className={cn('muni-solapas', className)} {...props} />;
}

export function MuniSolapa({
    activo = false,
    className,
    ...props
}: ComponentProps<'a'> & { activo?: boolean; href: string }) {
    return <a className={cn('muni-solapa', className)} aria-current={activo ? 'page' : undefined} {...props} />;
}
```

**`resources/js/components/terreno/ResultadoFicha.tsx`** (contenido completo; se escribe el archivo entero tal cual).
Cambia: la l.2 de la base (`import { varianteDelBanner, varianteDelEstado, claseDelPunto } …`) se borra (`estados.ts`
no se toca); los imports l.3-7 pasan a `components/muni`; el JSX usa `MuniAviso`, `MuniTarjeta`, `MuniIniciales`,
`MuniInsignia` y el separador `muni-sep`; y **el `<CardContent className="flex flex-col gap-2.5 p-4">` de la base
(l.72) pasa a ser un `<div className="flex flex-col gap-2.5 p-4">` simple** (mismas clases; `MuniTarjeta` no tiene
subcomponente de contenido). Las l.9-30 (Props, `iniciales`, comentario, firma) y l.103-108 (`formatear`) son las de la
base; el bloque nombre/RUT (base l.55-60) y las cuatro filas (base l.73-98) están copiados literalmente abajo:

```tsx
import type { BannerEstado, FichaPuesto } from '../../lib/tipos';
import { MuniAviso } from '../muni/MuniAviso';
import { MuniIniciales } from '../muni/MuniIniciales';
import { MuniInsignia } from '../muni/MuniInsignia';
import { MuniTarjeta } from '../muni/MuniTarjeta';
import { tonoDelEstado } from '../muni/tonos';

interface Props {
    ficha: FichaPuesto;
    banner: BannerEstado;
}

/** Iniciales del feriante para el avatar de la ficha. */
function iniciales(ficha: FichaPuesto): string {
    const nombre = ficha.nombre.trim();
    const apellido = ficha.apellido.trim();

    return `${nombre.charAt(0)}${apellido.charAt(0)}`.toUpperCase();
}

/**
 * Ficha del puesto encontrado: banner del semáforo + datos.
 *
 * Los textos del banner los arma el SERVIDOR (regla de negocio): el cliente
 * solo los pinta, para que no haya dos verdades sobre qué dice cada estado.
 * Lo que sí traduce esta capa son las clases del servidor a las variantes del
 * design system (ver `lib/estados.ts`).
 */
export default function ResultadoFicha({ ficha, banner }: Props) {
    return (
        <>
            <MuniAviso
                tono={tonoDelEstado(banner.clase)}
                role="status"
                titulo={banner.titulo}
                icono={<i className={`fa-solid ${banner.icono}`} aria-hidden="true" />}
            >
                <div className="text-xs">{banner.detalle}</div>
            </MuniAviso>

            <MuniTarjeta className="mt-2.5" data-testid="ficha-puesto">
                <div className="flex items-start gap-3.5 p-4">
                    <MuniIniciales
                        style={{
                            background: banner.avatar_fondo,
                            color: banner.avatar_color,
                            border: `1px solid ${banner.avatar_color}44`,
                        }}
                    >
                        {iniciales(ficha)}
                    </MuniIniciales>
                    <div className="min-w-0 flex-1">
                        <div className="mb-0.5 text-base font-semibold">
                            {ficha.nombre} {ficha.apellido}
                        </div>
                        <div className="font-mono text-xs text-muted-foreground">RUT: {ficha.rut}</div>
                    </div>
                    <MuniInsignia tono={tonoDelEstado(banner.estado_clase)} data-testid="estado-puesto" className="uppercase">
                        {banner.estado_texto}
                    </MuniInsignia>
                </div>

                <div className="muni-sep" aria-hidden="true" />

                <div className="flex flex-col gap-2.5 p-4">
                    <div className="flex items-center justify-between gap-2 rounded-md border border-border bg-secondary px-2.5 py-2">
                        <span className="text-[11px] font-medium uppercase tracking-[0.6px] text-muted-foreground">
                            N° Puesto
                        </span>
                        <span className="font-mono text-[13px] font-medium">{ficha.numero_puesto}</span>
                    </div>
                    <div className="flex items-center justify-between gap-2 rounded-md border border-border bg-secondary px-2.5 py-2">
                        <span className="text-[11px] font-medium uppercase tracking-[0.6px] text-muted-foreground">
                            Rubro
                        </span>
                        <span className="font-mono text-[13px] font-medium">{ficha.rubro}</span>
                    </div>
                    <div className="flex items-center justify-between gap-2 rounded-md border border-border bg-secondary px-2.5 py-2">
                        <span className="text-[11px] font-medium uppercase tracking-[0.6px] text-muted-foreground">
                            Patente vigente hasta
                        </span>
                        <span className="font-mono text-[13px] font-medium">{ficha.vence}</span>
                    </div>
                    <div className="flex items-center justify-between gap-2 rounded-md border border-border bg-secondary px-2.5 py-2">
                        <span className="text-[11px] font-medium uppercase tracking-[0.6px] text-muted-foreground">
                            Deuda pendiente
                        </span>
                        <span className="font-mono text-[13px] font-medium">
                            {ficha.deuda > 0 ? `$ ${formatear(ficha.deuda)}` : '$ 0 (Sin deuda)'}
                        </span>
                    </div>
                </div>
            </MuniTarjeta>
        </>
    );
}

/** Miles con punto: 12.500 (formato chileno). */
export function formatear(monto: number): string {
    return new Intl.NumberFormat('es-CL').format(Math.round(monto));
}
```

**`resources/js/components/terreno/FormularioVisita.tsx`** (contenido completo; se escribe el archivo entero tal cual).
Cambia: los imports l.6-9 de la base pasan a `components/muni`; `Label`→`MuniEtiqueta`, `Select`→`MuniDesplegable`,
`SelectItem`→`<option>` nativo, `Textarea`→`MuniAreaTexto`, los tres `Button`→`MuniBoton`/`MuniBotonEnlace`, y
`EntradaFoto` (fuera de alcance, no se toca) se envuelve en `<div data-fuera-alcance="entrada-foto" className="contents">`
para que los tests de área táctil y axe la excluyan de forma explícita (`display: contents` = el contenedor no existe
para el layout, así que la columna con `gap-2` queda igual). Las l.1-5 y l.10-72 (Props, `nuevoUuid`, estado,
`enviar`) son las de la base, copiadas abajo:

```tsx
import { useState } from 'react';
import type { FormEvent } from 'react';
import EntradaFoto from './EntradaFoto';
import { useFotoComprimida } from '../../hooks/useFotoComprimida';
import type { DatosVisita, OpcionCatalogo, ResultadoFiscalizacion } from '../../lib/tipos';
import { MuniAreaTexto } from '../muni/MuniAreaTexto';
import { MuniBoton, MuniBotonEnlace } from '../muni/MuniBoton';
import { MuniDesplegable } from '../muni/MuniDesplegable';
import { MuniEtiqueta } from '../muni/MuniEtiqueta';

interface Props {
    resultados: OpcionCatalogo[];
    valorInicial: ResultadoFiscalizacion;
    maximoObservacion: number;
    enviando: boolean;
    onRegistrar: (datos: DatosVisita) => Promise<void>;
    onLimpiar: () => void;
}

/**
 * Identificador de la visita. Es la IDEMPOTENCIA: si el fiscalizador reintenta
 * (o toca dos veces) el mismo registro, el servidor reconoce el `client_uuid`
 * y no duplica la fiscalización.
 */
export function nuevoUuid(): string {
    if (typeof crypto !== 'undefined' && typeof crypto.randomUUID === 'function') {
        return crypto.randomUUID();
    }

    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, (caracter) => {
        const r = (Math.random() * 16) | 0;
        const v = caracter === 'x' ? r : (r & 0x3) | 0x8;

        return v.toString(16);
    });
}

/**
 * Formulario de la visita: resultado, observación y foto.
 *
 * El resultado lo elige el fiscalizador; el valor de partida lo propone el
 * servidor según el estado del puesto (`valorInicial`).
 */
export default function FormularioVisita({
    resultados,
    valorInicial,
    maximoObservacion,
    enviando,
    onRegistrar,
    onLimpiar,
}: Props) {
    const [resultado, setResultado] = useState<ResultadoFiscalizacion>(valorInicial);
    const [observacion, setObservacion] = useState('');
    const { foto, error, procesando, elegir } = useFotoComprimida();
    const [uuid] = useState(nuevoUuid);

    const enviar = async (evento: FormEvent<HTMLFormElement>): Promise<void> => {
        evento.preventDefault();

        const datos: DatosVisita = {
            client_uuid: uuid,
            resultado,
            observacion: observacion.trim(),
        };

        if (foto !== null) {
            datos.foto = foto;
        }

        await onRegistrar(datos);
    };

    return (
        <form onSubmit={enviar}>
            <div className="flex flex-col gap-2 border-t border-border p-4">
                <MuniEtiqueta htmlFor="visita-resultado">Resultado de la visita</MuniEtiqueta>
                <MuniDesplegable
                    id="visita-resultado"
                    data-testid="resultado-visita"
                    value={resultado}
                    onChange={(evento) => setResultado(evento.target.value as ResultadoFiscalizacion)}
                >
                    {resultados.map((opcion) => (
                        <option key={opcion.value} value={opcion.value}>
                            {opcion.label}
                        </option>
                    ))}
                </MuniDesplegable>

                <MuniEtiqueta htmlFor="visita-observacion">Observación (opcional)</MuniEtiqueta>
                <MuniAreaTexto
                    id="visita-observacion"
                    data-testid="observacion-visita"
                    rows={2}
                    maxLength={maximoObservacion}
                    value={observacion}
                    onChange={(evento) => setObservacion(evento.target.value)}
                    aria-describedby="visita-observacion-ayuda"
                    className="font-normal"
                />
                <p
                    id="visita-observacion-ayuda"
                    className="m-0 font-mono text-[11px] text-muted-foreground"
                >
                    Describe lo que ves en el puesto. No escribas RUT, nombres ni otros datos personales.{' '}
                    <span>
                        {observacion.length} / {maximoObservacion}
                    </span>
                </p>

                <div data-fuera-alcance="entrada-foto" className="contents">
                    <EntradaFoto foto={foto} error={error} procesando={procesando} onElegir={elegir} />
                </div>
            </div>

            <div className="flex flex-wrap gap-2 border-t border-border bg-muted p-3">
                <MuniBoton type="submit" tamano="sm" variante="ghost" data-testid="enviar-visita" disabled={enviando}>
                    <i className="fa-solid fa-pen-to-square" aria-hidden="true" /> Registrar visita
                </MuniBoton>
                <MuniBotonEnlace href="/fiscalizar/historial" tamano="sm" variante="ghost">
                    <i className="fa-solid fa-clipboard-list" aria-hidden="true" /> Historial
                </MuniBotonEnlace>
                <MuniBoton type="button" tamano="sm" className="ml-auto" onClick={onLimpiar}>
                    Nueva búsqueda
                </MuniBoton>
            </div>
        </form>
    );
}
```

**Verde:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 2 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 2 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 2 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 2 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 2 'f() { git -C /home/cesar/ai-worktrees/feria-qr-muniui diff -U0 d2f175f -- "$1" | awk -v a="$2" -v b="$3" -v f="$1" "/^@@/ {split(\$2,x,\",\"); s=substr(x[1],2)+0; n=(x[2]==\"\"?1:x[2]+0); if (n==0) {t=(s>=a && s<b)} else {t=(s<=b && s+n-1>=a)}; if (t) {print \"bloque en lógica de \" f \": \" \$0; m=1}} END{exit m}"; }; f resources/js/components/terreno/FormularioVisita.tsx 1 5 && f resources/js/components/terreno/FormularioVisita.tsx 10 72 && f resources/js/components/terreno/ResultadoFicha.tsx 1 1 && f resources/js/components/terreno/ResultadoFicha.tsx 8 30 && f resources/js/components/terreno/ResultadoFicha.tsx 103 108 && ! grep -nE "#[0-9a-fA-F]{3,8}\b" resources/css/muni-react.css resources/js/components/muni/*.tsx'
```

Esperado: arnés `17 passed` (9 T1 + 8 T2); TSC 0; build 0; PIEL `9 passed`; la guarda de lógica y de hex sale 0 (ningún
bloque del diff se TRASLAPA con la lógica: FormularioVisita l.1-5 y l.10-72, ResultadoFicha l.1, l.8-30 y l.103-108;
el `awk` mide el bloque entero —inicio y largo— y una inserción pura cuenta solo si cae dentro del rango; sin
`pipefail`, así que un archivo sin cambios no da un falso rojo; y cero colores literales). Medido sobre la base: 0; con
un bloque `-6,8` en FormularioVisita (cruza a Props): 1, como debe.

Commit:

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui add -- resources/css/muni-react.css resources/js/components/muni e2e/harness/tests/scanner-muni-ui.spec.ts
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "feat(terreno): componentes muni para React y la ficha y el formulario del revisor QR con la piel de muni-ui (muni-ui no trae React)" -- resources/css/muni-react.css resources/css/terreno.css resources/js/components/muni resources/js/components/terreno/ResultadoFicha.tsx resources/js/components/terreno/FormularioVisita.tsx e2e/harness/tests/scanner-muni-ui.spec.ts
```

Controles post-commit (si ≠0: `bloqueo.md`):

```
! git -C /home/cesar/ai-worktrees/feria-qr-muniui show --name-only --format= HEAD | grep -vE '^(resources/css/(muni-react|terreno)\.css|resources/js/components/muni/[A-Za-z]+\.(tsx|ts)|resources/js/components/terreno/(ResultadoFicha|FormularioVisita)\.tsx|e2e/harness/tests/scanner-muni-ui\.spec\.ts)$' | grep -q .
test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ':!.superpowers')"
```

---

## Tarea 3: CascaraTerreno y Scanner con muni-ui (cabecera, escudo, franja, solapas) + área táctil, foco y movimiento

Archivos: `resources/js/components/terreno/CascaraTerreno.tsx`, `resources/js/pages/Terreno/Scanner.tsx`,
`e2e/harness/tests/scanner-muni-ui.spec.ts` (se le agrega el bloque T3 al final; nada de lo existente cambia).

### Test primero: agregar al final de `scanner-muni-ui.spec.ts`

```ts
test.describe('T3 · CascaraTerreno y Scanner usan muni-ui', () => {
  test('T3 · CascaraTerreno.tsx no importa components/ui (salvo sonner) y sí components/muni', () => {
    comprobarImports('resources/js/components/terreno/CascaraTerreno.tsx');
  });

  test('T3 · Scanner.tsx no importa components/ui (salvo sonner) y sí components/muni', () => {
    comprobarImports('resources/js/pages/Terreno/Scanner.tsx');
  });

  test('T3 · cabecera municipal: franja de 7 colores, escudo sobre placa y solapas muni', async ({ page }) => {
    await estadoValido(page);

    const cabecera = page.locator('header.muni-topbar');

    await expect(cabecera).toHaveCount(1);
    await expect(cabecera.locator('.muni-gob-stripe > i')).toHaveCount(7);

    // Siete colores DISTINTOS de verdad (los tokens --muni-gob-* son 7 hex distintos en las dos paletas, medido).
    const colores = await cabecera
      .locator('.muni-gob-stripe > i')
      .evaluateAll((franjas) => franjas.map((franja) => getComputedStyle(franja).borderTopColor));

    expect(new Set(colores).size).toBe(7);

    // El nombre del enlace al inicio sigue siendo el de hoy (WCAG 2.4.4: dice el destino).
    const escudo = cabecera.locator('a.muni-escudo-placa img[alt="Municipalidad de Graneros"]');

    await expect(escudo).toBeVisible();
    expect(await escudo.evaluate((img) => (img as HTMLImageElement).naturalWidth)).toBeGreaterThan(0);
    await expect(page.getByRole('link', { name: 'Municipalidad de Graneros', exact: true })).toHaveClass(
      /\bmuni-escudo-placa\b/,
    );
    await expect(page.locator('nav.muni-solapas a.muni-solapa')).toHaveCount(4);
    await expect(page.locator('nav.muni-solapas a.muni-solapa[aria-current="page"]')).toHaveAttribute(
      'data-tour',
      'ftab-scanner',
    );
    await expect(page.getByRole('button', { name: 'Ayuda' })).toHaveClass(/\bmuni-btn\b/);
    await expect(page.locator('a[href="/feria"]')).toHaveAttribute('aria-label', 'FI · Fiscalizadora Demo — volver al panel');
    await expect(page.locator('header [data-slot], nav [data-slot]')).toHaveCount(0);
  });

  test('T3 · controles del lector y aviso de QR inválido con muni-ui (glifo del tono, sin ícono propio)', async ({ page }) => {
    await estadoInvalido(page);

    await expect(page.getByRole('button', { name: 'Activar cámara' })).toHaveClass(/\bmuni-btn--primary\b/);
    await expect(page.getByRole('button', { name: 'Buscar', exact: true })).toHaveClass(/\bmuni-btn--primary\b/);
    await expect(page.getByTestId('busqueda-puesto')).toHaveClass(/\bmuni-field\b/);

    const aviso = page.locator('main .muni-alert[data-tono="danger"]');

    await expect(aviso).toHaveAttribute('role', 'status');
    await expect(aviso.locator('.muni-alert__icono[aria-hidden="true"] svg[data-glifo="danger"]')).toHaveCount(1);
    await expect(aviso).toContainText('Puesto no encontrado (ficticio).');
  });

  for (const tipo of ['warn', 'ok'] as const) {
    test(`T3 · aviso de búsqueda con tono ${tipo} y su glifo`, async ({ page }) => {
      await abrirNormal(page);
      await simularBusqueda(page, respuestaConMensaje(tipo));
      await buscar(page, 'A-12');

      const aviso = page.locator(`main .muni-alert[data-tono="${tipo}"]`);

      await expect(aviso).toHaveAttribute('role', 'status');
      await expect(aviso.locator(`.muni-alert__icono svg[data-glifo="${tipo}"]`)).toHaveCount(1);
      await expect(aviso).toContainText(MENSAJE_AVISO[tipo]);
    });
  }

  test('T3 · área táctil ≥ 44×44 en todo lo que se toca (terreno), salvo lo marcado fuera de alcance', async ({ page }) => {
    await estadoValido(page);

    // EntradaFoto y BotonInstalar quedan fuera de alcance (deuda anotada en el plan): se excluyen
    // de forma explícita por su contenedor `data-fuera-alcance`, sin tocarlos.
    const fuera = ':not([data-fuera-alcance] *)';
    const selector = ['header a', 'header button', 'nav a', 'main a', 'main button', 'main input:not([type="hidden"])', 'main select', 'main textarea']
      .map((parte) => `${parte}${fuera}`)
      .join(', ');

    const chicos = await page.locator(selector).evaluateAll((nodos) =>
      nodos
        .filter((nodo) => {
          const caja = nodo.getBoundingClientRect();
          const estilo = getComputedStyle(nodo);

          return caja.width > 0 && caja.height > 0 && estilo.visibility !== 'hidden' && !nodo.classList.contains('sr-only');
        })
        .map((nodo) => {
          const caja = nodo.getBoundingClientRect();

          return { nodo: nodo.outerHTML.slice(0, 80), ancho: Math.round(caja.width), alto: Math.round(caja.height) };
        })
        .filter((c) => c.ancho < 44 || c.alto < 44),
    );

    expect(chicos).toEqual([]);
    await expect(page.locator('[data-fuera-alcance="entrada-foto"] #visita-foto')).toHaveCount(1);
  });

  test('T3 · la cabecera cabe en 390 px sin desbordar ni cortar controles', async ({ page }) => {
    await abrirNormal(page);

    const medida = await page.locator('header.muni-topbar').evaluate((cabecera) => ({
      desborda: cabecera.scrollWidth > cabecera.clientWidth + 1,
      fuera: Array.from(cabecera.querySelectorAll('a, button'))
        .map((nodo) => nodo.getBoundingClientRect())
        .filter((caja) => caja.width > 0 && (caja.left < 0 || caja.right > window.innerWidth)).length,
    }));

    expect(medida).toEqual({ desborda: false, fuera: 0 });
  });

  test('T3 · el foco queda visible bajo la cabecera fija al llegar con Tab', async ({ page }) => {
    // Alto 500: hace falta página suficiente para dejar el campo DEBAJO de la cabecera fija.
    await page.setViewportSize({ width: 390, height: 500 });
    await estadoValido(page);

    const campo = page.getByTestId('busqueda-puesto');
    const absoluto = await campo.evaluate((nodo) => nodo.getBoundingClientRect().top + window.scrollY);

    await page.getByRole('button', { name: 'Activar cámara' }).focus();
    await page.evaluate((y) => window.scrollTo(0, y), absoluto - 60); // el campo queda tapado por la cabecera
    await page.keyboard.press('Tab');

    await expect(campo).toBeFocused();

    const { arriba, borde } = await page.evaluate(() => ({
      arriba: document.querySelector('[data-testid="busqueda-puesto"]')?.getBoundingClientRect().top ?? -1,
      borde: document.querySelector('nav.muni-solapas')?.getBoundingClientRect().bottom ?? Number.POSITIVE_INFINITY,
    }));

    expect(arriba).toBeGreaterThanOrEqual(borde);
  });

  test('T3 · recorrido con Tab: orden de siempre y foco visible en cada parada', async ({ page }) => {
    await abrirNormal(page);

    const paradas: Array<{ id: string; contorno: string; ancho: number }> = [];

    for (let i = 0; i < 10; i++) {
      await page.keyboard.press('Tab');
      paradas.push(
        await page.evaluate(() => {
          const activo = document.activeElement as HTMLElement;
          const estilo = getComputedStyle(activo);
          const nombre = (activo.getAttribute('aria-label') ?? activo.textContent ?? '').trim();

          return {
            id: `${activo.tagName.toLowerCase()}|${activo.getAttribute('href') ?? activo.dataset.testid ?? nombre}`,
            contorno: estilo.outlineStyle,
            ancho: parseFloat(estilo.outlineWidth),
          };
        }),
      );
    }

    expect(paradas.map((parada) => parada.id)).toEqual([
      'a|/fiscalizar',
      'button|Ayuda',
      'a|/feria',
      'a|/fiscalizar',
      'a|/fiscalizar/puestos',
      'a|/fiscalizar/registro',
      'a|/fiscalizar/historial',
      'button|Activar cámara',
      'input|busqueda-puesto',
      'button|boton-buscar',
    ]);
    expect(paradas.filter((parada) => parada.contorno === 'none' || parada.ancho < 2)).toEqual([]);
  });

  test('T3 · movimiento reducido: el esqueleto no anima y los botones no transicionan', async ({ page }) => {
    await page.emulateMedia({ reducedMotion: 'reduce' });
    await abrirNormal(page);
    await simularBusqueda(page, RESPUESTA_VALIDA, 1_500);
    await buscar(page, 'A-12');

    const esqueleto = page.locator('main .muni-skel').first();

    await expect(esqueleto).toBeAttached();
    expect(await esqueleto.evaluate((nodo) => getComputedStyle(nodo, '::after').animationName)).toBe('none');
    expect(
      await page.getByTestId('boton-buscar').evaluate((nodo) =>
        getComputedStyle(nodo)
          .transitionDuration.split(',')
          .every((duracion) => parseFloat(duracion) === 0),
      ),
    ).toBe(true);
  });
});

/** Guardia (pasa antes y después): la cabecera de escritorio no desborda y muestra el chip del usuario. */
test.describe('T3g · cabecera en escritorio', () => {
  test('T3g · a 1024 px la cabecera no desborda y el chip del usuario se ve', async ({ page }) => {
    await page.setViewportSize({ width: 1024, height: 768 });
    await abrirNormal(page);

    const medida = await page.locator('header').first().evaluate((cabecera) => ({
      desborda: cabecera.scrollWidth > cabecera.clientWidth + 1,
      fuera: Array.from(cabecera.querySelectorAll('a, button'))
        .map((nodo) => nodo.getBoundingClientRect())
        .filter((caja) => caja.width > 0 && (caja.left < 0 || caja.right > window.innerWidth)).length,
    }));

    expect(medida).toEqual({ desborda: false, fuera: 0 });
    await expect(page.getByText('Fiscalizadora Demo', { exact: true })).toBeVisible();
  });
});
```

y agregar a los imports del archivo (primera línea de imports de `./datos`):

```ts
import {
  abrir as abrirNormal,
  BANNERS,
  buscar,
  estadoInvalido,
  estadoValido,
  MENSAJE_AVISO,
  RESPUESTA_MOROSO,
  RESPUESTA_POR_VENCER,
  RESPUESTA_VALIDA,
  respuestaConMensaje,
  simularBusqueda,
} from './datos';
```

(reemplaza al `import { … } from './datos';` del bloque T2, que va de `import {` a `} from './datos';`).

**Rojo** (con la Tarea 2 ya hecha):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 --rojo 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness -g "T3 ·"'
```

Esperado: **11 failed, 0 passed** (el `-g "T3 ·"` no recoge el bloque `T3g ·`, que es guardia y pasa antes y después).
Por qué cada uno falla en este punto: los 2 estáticos (Cascara importa `../ui/tabs`, `separator`, `tooltip`; Scanner
importa `ui/alert`, `button`, `card`, `input`, `label`, `skeleton`); cabecera (no hay `header.muni-topbar`);
controles (botones shadcn, sin `.muni-alert`); avisos de tono warn y ok (el aviso de la búsqueda sigue siendo
el `Alert` shadcn, sin `.muni-alert`); área táctil (el enlace a `/feria` mide 32×32, `CascaraTerreno.tsx:115`);
cabecera en 390 (no hay `header.muni-topbar`; además hoy desborda: medido en la captura del arnés); foco bajo la
cabecera (no hay `nav.muni-solapas`; además, medido sobre la base con 390×500: el campo queda en `top=60` bajo unas
solapas que terminan en 97; con `scroll-padding-top: 112px` el mismo Tab lo deja en `top=284`); recorrido con Tab
(medido sobre la base: el orden de las 10 paradas ya es el esperado, pero «Activar cámara», el campo y «Buscar» tienen
`outline-style: none`); movimiento (no hay `.muni-skel`). Si el número no es 11, anotar cuál pasó y por qué en
`reporte.md` antes de seguir; si alguno pasa por un motivo que no está en esta lista, `bloqueo.md`.

Guardia T3g, sobre la base y después: `-g "T3g ·"` → `1 passed` (medido en la base: sin desborde a 1024 px y chip
visible).

### Implementación

**Control previo (antes de editar `CascaraTerreno.tsx`)**: que ningún E2E del stack vivo lea el título o el tooltip del
enlace a `/feria`:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 '! grep -rnE "Volver al panel|volver al panel|tooltip" e2e/tests e2e/manual'
```

Si sale ≠0 (encontró algo): `bloqueo.md` con las líneas encontradas y detenerse. Medido por el arquitecto el 6-dic sobre
d2f175f: sale 0, sin coincidencias (lo único parecido es `title="Ver ficha"` en `e2e/manual/capturas.spec.ts:106,399`,
que no es este enlace).

**`resources/js/components/terreno/CascaraTerreno.tsx`** (contenido completo; se escribe el archivo entero tal cual).
Cambia solo: imports l.5-7 de la base (`ui/tabs`, `ui/separator`, `ui/tooltip`) → `components/muni` (la l.8, `Toaster`
de `../ui/sonner`, **se queda**); el comentario de la función, base l.45-52 (**l.44-52 son editables: solo ese
comentario**); y el JSX, base l.78-147. Las l.1-4, l.9-43 (`Pestana`, `Props`, `PESTANAS`) y l.53-77 (cuerpo hasta
`return (` incluido) son las de la base, copiadas abajo. En el enlace a `/feria` el `title="Volver al panel"` queda
**tal cual** y solo se agrega `aria-label` = iniciales · nombre — volver al panel (antes el nombre accesible eran solo
las iniciales; el nombre empieza por el texto visible, «FI», para cumplir WCAG 2.5.3 *Label in Name*: quien usa
control por voz y dice «FI» lo encuentra); se retira el Tooltip
de Radix (en un teléfono no hay puntero para abrirlo; su texto pasa a la `aria-label`).

```tsx
import { useEffect } from 'react';
import type { ReactNode } from 'react';
import { usePage } from '@inertiajs/react';
import type { PageProps } from '../../lib/types';
import { MuniBoton } from '../muni/MuniBoton';
import { MuniEscudo } from '../muni/MuniEscudo';
import { MuniFranjaGob } from '../muni/MuniFranjaGob';
import { MuniSolapa, MuniSolapas } from '../muni/MuniSolapas';
import { Toaster } from '../ui/sonner';

export type Pestana = 'scanner' | 'puestos' | 'registro' | 'historial';

interface Props {
    titulo: string;
    logoUrl: string;
    activo: Pestana;
    children: ReactNode;
}

/**
 * Envoltura de la app de terreno: barra superior, pestañas y contenido.
 *
 * Replica el shell que estaba en `layouts/fiscalizar.blade.php`. Las pestañas
 * conservan sus `data-tour`: el tour guiado navega de una pantalla a otra
 * CLICKANDO esos selectores, así que si React no los pinta, el tour se rompe
 * en silencio.
 *
 * La pestaña «Admin» se RETIRÓ (fase 2b): esa administración vive en el panel
 * Filament, con sus propios permisos. Dejarla aquí equivalía a dejar la
 * configuración de la feria y el alta de fiscalizadores al alcance de
 * cualquiera con «usar_app_feria» (H-2).
 */
const PESTANAS: Array<{
    clave: string;
    href: string;
    tour: string;
    icono: string;
    texto: string;
}> = [
    { clave: 'scanner', href: '/fiscalizar', tour: 'ftab-scanner', icono: 'fa-solid fa-camera', texto: 'Escanear QR' },
    { clave: 'puestos', href: '/fiscalizar/puestos', tour: 'ftab-puestos', icono: 'fa-solid fa-folder-open', texto: 'Puestos' },
    { clave: 'registro', href: '/fiscalizar/registro', tour: 'ftab-registro', icono: 'fa-solid fa-plus', texto: 'Registrar' },
    { clave: 'historial', href: '/fiscalizar/historial', tour: 'ftab-historial', icono: 'fa-solid fa-clipboard-list', texto: 'Historial' },
];

/**
 * El armazón de la app de calle.
 *
 * La piel es la de muni-ui (tokens `--muni-*` con la paleta oscura, la misma
 * del panel y de la capa pública): franja de gobierno, escudo sobre su placa,
 * botón y solapas de `components/muni`, que portan los Blade del paquete
 * porque laravel-muni-ui no trae React. Las solapas son enlaces de verdad
 * (navegan entre páginas) y los avisos flotantes siguen siendo `sonner`.
 */
export default function CascaraTerreno({ titulo, logoUrl, activo, children }: Props) {
    const pagina = usePage<PageProps>();
    const nombreUsuario = pagina.props.user?.name ?? 'Invitado';
    const iniciales = nombreUsuario.slice(0, 2).toUpperCase();

    useEffect(() => {
        document.title = titulo;
    }, [titulo]);

    useEffect(() => {
        // Service worker de la app de terreno (PWA). Mismo alcance que antes.
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('/sw.js', { scope: '/fiscalizar' }).catch(() => {});
        }
    }, []);

    const iniciarTour = (): void => {
        const fn = (window as unknown as { startFeriaTour?: () => void }).startFeriaTour;

        if (typeof fn === 'function') {
            fn();
        }
    };

    return (
        <div className="min-h-screen bg-background text-foreground">
            <header className="muni-topbar fixed inset-x-0 top-0 z-100 h-14">
                <MuniFranjaGob />
                <a href="/fiscalizar" className="muni-escudo-placa" title="Volver al inicio">
                    <MuniEscudo src={logoUrl} tamano={36} alt="Municipalidad de Graneros" />
                </a>
                <div className="flex min-w-0 flex-1 flex-col leading-tight">
                    <span className="truncate text-[13px] font-bold text-foreground">Feria — Municipalidad</span>
                    <span className="truncate text-[11px] text-muted-foreground">Sistema de Fiscalización</span>
                </div>
                <MuniBoton
                    variante="ghost"
                    tamano="sm"
                    onClick={iniciarTour}
                    title="Iniciar recorrido de ayuda"
                    className="shrink-0 font-mono"
                >
                    <i className="fa-solid fa-circle-question" aria-hidden="true" /> Ayuda
                </MuniBoton>
                <div className="hidden min-h-11 items-center gap-2 rounded-md border border-border bg-secondary px-2 py-1 font-mono text-[10px] text-muted-foreground sm:inline-flex">
                    <span className="size-1.5 rounded-full bg-success" aria-hidden="true" />
                    {nombreUsuario}
                </div>
                <a
                    href="/feria"
                    title="Volver al panel"
                    aria-label={`${iniciales} · ${nombreUsuario} — volver al panel`}
                    className="muni-avatar-enlace"
                >
                    {iniciales}
                </a>
            </header>

            <MuniSolapas aria-label="Secciones de la app de terreno" className="fixed inset-x-0 top-14 z-99 px-3">
                {PESTANAS.map((pestana) => (
                    <MuniSolapa
                        key={pestana.clave}
                        href={pestana.href}
                        data-tour={pestana.tour}
                        activo={activo === pestana.clave}
                    >
                        <span>
                            <i className={pestana.icono} aria-hidden="true" />
                        </span>
                        {pestana.texto}
                    </MuniSolapa>
                ))}
            </MuniSolapas>

            <main className="mx-auto mt-[108px] max-w-[900px] p-4 pb-16">{children}</main>

            <Toaster />
        </div>
    );
}
```

**`resources/js/pages/Terreno/Scanner.tsx`**: tres ediciones, nada más.

1. Los imports l.10-15 de la base (las seis líneas `import { Alert } …` a `import { Skeleton } …`) se reemplazan por:

```tsx
import { MuniAviso } from '../../components/muni/MuniAviso';
import { MuniBoton } from '../../components/muni/MuniBoton';
import { MuniCampo } from '../../components/muni/MuniCampo';
import { MuniEsqueleto } from '../../components/muni/MuniEsqueleto';
import { MuniEtiqueta } from '../../components/muni/MuniEtiqueta';
import { MuniTarjeta } from '../../components/muni/MuniTarjeta';
import { tonoDelMensaje } from '../../components/muni/tonos';
```

2. Las l.1-9 y l.16-343 **no se tocan** (lógica: cámara, cola offline, GPS, `postJson`, búsqueda, registro).

3. Desde la l.344 (la línea en blanco después de `[enviando, ficha, token, obtener, encolarOffline, limpiar],` y `);`)
hasta el final del archivo, todo se reemplaza por este bloque literal (se borran `iconoMensaje` y `varianteMensaje`,
base l.345-353: el tono y su glifo los da `MuniAviso`; `BotonInstalar`, fuera de alcance, se envuelve sin tocarlo en
`<div data-fuera-alcance="boton-instalar" className="contents">`):

```tsx

    return (
        <CascaraTerreno titulo="Feria Control — Fiscalización en terreno" logoUrl={props.logoUrl} activo="scanner">
            <section>
                <div className="flex flex-col items-center gap-5 py-5">
                    <div className="relative size-[260px] overflow-hidden rounded-2xl border border-border bg-muted">
                        <div
                            id="reader"
                            ref={readerRef}
                            className={camaraActiva ? 'size-full' : 'hidden'}
                        />
                        {!camaraActiva ? (
                            <div className="absolute inset-0 flex flex-col items-center justify-center gap-2 text-muted-foreground">
                                <span className="text-4xl">
                                    <i className="fa-solid fa-camera" aria-hidden="true" />
                                </span>
                                <span className="font-mono text-[11px]">Cámara inactiva</span>
                            </div>
                        ) : null}
                        {ESQUINAS.map((esquina) => (
                            <div
                                key={esquina}
                                className={`pointer-events-none absolute size-7 border-primary ${esquina}`}
                                aria-hidden="true"
                            />
                        ))}
                        {camaraActiva ? (
                            <div
                                className="pointer-events-none absolute left-3 right-3 top-3 z-3 h-[1.5px] animate-scan-line bg-gradient-to-r from-transparent via-primary to-transparent motion-reduce:animate-none"
                                aria-hidden="true"
                            />
                        ) : null}
                    </div>

                    <MuniBoton type="button" data-tour="scan-camara" onClick={alternarCamara}>
                        {camaraActiva ? (
                            <span>
                                <i className="fa-solid fa-stop" aria-hidden="true" /> Detener cámara
                            </span>
                        ) : (
                            <span>
                                <i className="fa-solid fa-camera" aria-hidden="true" /> Activar cámara
                            </span>
                        )}
                    </MuniBoton>
                    <p className="font-mono text-[11px] text-muted-foreground">
                        Apunta al código QR del puesto
                    </p>

                    <div className="flex w-full max-w-[320px] items-center gap-2.5" aria-hidden="true">
                        <span className="h-px flex-1 bg-border" />
                        <span className="font-mono text-[11px] text-muted-foreground">
                            o buscar manualmente
                        </span>
                        <span className="h-px flex-1 bg-border" />
                    </div>

                    <div className="flex w-full max-w-[320px] gap-2" data-tour="scan-buscar">
                        <MuniEtiqueta htmlFor="scan-termino" className="sr-only">
                            RUT, N° de puesto o QR
                        </MuniEtiqueta>
                        <MuniCampo
                            id="scan-termino"
                            data-testid="busqueda-puesto"
                            type="text"
                            placeholder="RUT, N° puesto o QR..."
                            value={termino}
                            onChange={(evento) => setTermino(evento.target.value)}
                            onKeyDown={(evento) => {
                                if (evento.key === 'Enter') {
                                    evento.preventDefault();
                                    void buscar(termino);
                                }
                            }}
                            className="font-mono"
                        />
                        <MuniBoton
                            type="button"
                            data-testid="boton-buscar"
                            onClick={() => void buscar(termino)}
                            disabled={buscando}
                        >
                            Buscar
                        </MuniBoton>
                    </div>

                    {buscando ? (
                        <div className="w-full max-w-[320px]">
                            <MuniEsqueleto className="h-4 w-full" />
                            <MuniEsqueleto className="mt-2 h-4 w-2/3" />
                        </div>
                    ) : null}

                    {pendientes > 0 ? (
                        <p className="font-mono text-[11px] text-muted-foreground" role="status">
                            {pendientes} {pendientes === 1 ? 'visita pendiente' : 'visitas pendientes'} de
                            sincronizar.
                        </p>
                    ) : null}

                    <div data-fuera-alcance="boton-instalar" className="contents">
                        <BotonInstalar />
                    </div>

                    {/* El resultado de la búsqueda se anuncia (aria-live) para que el
                        fiscalizador no dependa de mirar la pantalla. */}
                    <div aria-live="polite" aria-atomic="true">
                        {mensaje !== null ? (
                            <MuniAviso tono={tonoDelMensaje(mensajeTipo)} role="status" className="max-w-[480px]">
                                <div>{mensaje}</div>
                            </MuniAviso>
                        ) : null}

                        {ficha !== null && banner !== null && porDefecto !== null ? (
                            <div className="w-full max-w-[480px]">
                                <ResultadoFicha ficha={ficha} banner={banner} />
                                <MuniTarjeta className="mt-2.5">
                                    <FormularioVisita
                                        key={ficha.id}
                                        resultados={props.resultados}
                                        valorInicial={porDefecto}
                                        maximoObservacion={props.maximoObservacion}
                                        enviando={enviando}
                                        onRegistrar={registrar}
                                        onLimpiar={limpiar}
                                    />
                                </MuniTarjeta>
                            </div>
                        ) : null}
                    </div>
                </div>
            </section>
        </CascaraTerreno>
    );
}
```

**Verde:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 3 'f() { git -C /home/cesar/ai-worktrees/feria-qr-muniui diff -U0 d2f175f -- "$1" | awk -v a="$2" -v b="$3" -v f="$1" "/^@@/ {split(\$2,x,\",\"); s=substr(x[1],2)+0; n=(x[2]==\"\"?1:x[2]+0); if (n==0) {t=(s>=a && s<b)} else {t=(s<=b && s+n-1>=a)}; if (t) {print \"bloque en lógica de \" f \": \" \$0; m=1}} END{exit m}"; }; f resources/js/pages/Terreno/Scanner.tsx 1 9 && f resources/js/pages/Terreno/Scanner.tsx 16 343 && f resources/js/components/terreno/CascaraTerreno.tsx 1 4 && f resources/js/components/terreno/CascaraTerreno.tsx 9 43 && f resources/js/components/terreno/CascaraTerreno.tsx 53 77 && grep -q "ftab-registro" resources/js/components/terreno/CascaraTerreno.tsx && ! grep -nE "ftab-admin|/fiscalizar/admin" resources/js/components/terreno/CascaraTerreno.tsx && ! grep -nE "#[0-9a-fA-F]{3,8}\b" resources/js/components/terreno/CascaraTerreno.tsx resources/js/pages/Terreno/Scanner.tsx'
```

Esperado: arnés **29 passed** (9 T1 + 8 T2 + 11 T3 + 1 T3g); TSC 0; build 0; PIEL `9 passed`; guarda 0 (ningún bloque
del diff se traslapa con la lógica: Scanner l.1-9 y l.16-343, Cascara l.1-4, l.9-43 y l.53-77 —la l.77 es `return (` y no cambia; las l.44-52, el comentario, son editables y quedan fuera de la guarda a propósito—; los `data-tour` y la
ausencia de «Admin» que leen los Pest con BD siguen; cero hex). Medido sobre la base: 0.

Commit:

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "feat(terreno): cabecera y lector QR con muni-ui (escudo, franja, solapas) y 44 px, foco visible bajo la cabecera y movimiento reducido" -- resources/js/components/terreno/CascaraTerreno.tsx resources/js/pages/Terreno/Scanner.tsx e2e/harness/tests/scanner-muni-ui.spec.ts
```

Controles post-commit (si ≠0: `bloqueo.md`):

```
test "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui show --name-only --format= HEAD | sort | tr '\n' ' ')" = "e2e/harness/tests/scanner-muni-ui.spec.ts resources/js/components/terreno/CascaraTerreno.tsx resources/js/pages/Terreno/Scanner.tsx "
test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ':!.superpowers')"
```

---

## Tarea 4: WCAG 2.2 AA con axe en los 4 estados y los 2 temas (guardia)

Archivo nuevo: `e2e/harness/tests/scanner-a11y.spec.ts`.

Esta tarea es una **guardia**, no TDD clásico: los requisitos de accesibilidad con conducta propia (44×44, texto+ícono,
foco, movimiento) ya tienen su rojo en T2/T3. Aquí axe mide contraste por tokens y semántica en los 8 casos. **No hay
paso `--rojo`** (no se puede garantizar que axe falle sobre la Tarea 3; un rojo inventado sería un falso rojo). Se
registra igual la primera corrida.

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';
import { abrir, avisosQuietos, estadoInvalido, estadoSinConexion, estadoValido, TEMAS } from './datos';
import type { Tema } from './datos';

/**
 * WCAG 2.2 AA (Decreto N.º 1/2015 SEGPRES) del revisor QR en los cuatro
 * estados y en las dos paletas de muni-ui. Los avisos flotantes de sonner
 * (`ui/sonner`, fuera de alcance de esta pasada) se excluyen del escaneo.
 */
const ESTADOS: Record<string, (page: import('@playwright/test').Page, tema: Tema) => Promise<void>> = {
  normal: abrir,
  'qr-valido': estadoValido,
  'qr-invalido': estadoInvalido,
  'sin-conexion': estadoSinConexion,
};

test.describe('T4 · accesibilidad WCAG 2.2 AA del revisor QR', () => {
  for (const tema of TEMAS) {
    for (const [estado, preparar] of Object.entries(ESTADOS)) {
      test(`T4 · axe sin violaciones · ${tema} · ${estado}`, async ({ page }) => {
        await page.emulateMedia({ reducedMotion: 'reduce' });
        await preparar(page, tema);
        await avisosQuietos(page);

        const resultado = await new AxeBuilder({ page })
          .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'])
          .exclude('[data-sonner-toaster]')
          .exclude('[data-fuera-alcance]')
          .analyze();

        expect(
          resultado.violations.map((v) => `${v.id}: ${v.nodes.map((n) => n.target.join(' ')).join(' | ')}`),
        ).toEqual([]);
      });
    }
  }

  test('T4 · las dos paletas llegan a los componentes nuevos (botón primario y ficha)', async ({ page }) => {
    const medir = async (tema: Tema) => {
      await estadoValido(page, tema);

      return {
        boton: await page
          .getByRole('button', { name: 'Activar cámara' })
          .evaluate((nodo) => getComputedStyle(nodo).backgroundColor),
        ficha: await page.getByTestId('ficha-puesto').evaluate((nodo) => getComputedStyle(nodo).backgroundColor),
      };
    };

    const oscuro = await medir('oscuro');
    const claro = await medir('claro');

    // --muni-accent: #f59e0b en oscuro y #0f766e en claro (muni-ui.css v0.22.4, l.256 y l.320).
    expect(oscuro.boton).toBe('rgb(245, 158, 11)');
    expect(claro.boton).toBe('rgb(15, 118, 110)');
    // --muni-surface: #111620 en oscuro y #ffffff en claro (muni-ui.css v0.22.4, l.236 y l.296).
    expect(oscuro.ficha).toBe('rgb(17, 22, 32)');
    expect(claro.ficha).toBe('rgb(255, 255, 255)');
    expect(oscuro.ficha).not.toBe(claro.ficha);
  });
});
```

Comando (registrar):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 4 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness -g "T4 ·"'
```

Esperado: `9 passed`. Si axe reporta violaciones:
- en clases/markup de los 4 archivos o de `muni-react.css` → se corrigen ahí (ese es el trabajo de esta tarea) y se
  vuelve a correr;
- de **contraste de un token** de `muni-ui.css` (p. ej. un par fg/bg que no llega a 4,5:1 en la paleta clara) → NO se
  inventa un color: se anota en `reporte.md` con el par exacto y la razón medida, y se escribe `bloqueo.md` («tono
  faltante en el paquete: va por /design-sync»);
- `EntradaFoto` y `BotonInstalar` (fuera de alcance) están excluidos con `.exclude('[data-fuera-alcance]')`: no
  pueden aparecer. Si aparecen, el contenedor `data-fuera-alcance` está mal puesto: se corrige el contenedor, no el
  componente.

Luego TSC (mismo comando de la Tarea 3, con `4`) y la suite completa del arnés:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 4 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
```

Esperado: `38 passed` (9 T1 + 8 T2 + 11 T3 + 1 T3g + 9 T4), TSC 0.

Commit (más las rutas de los 4 archivos / `muni-react.css` / `components/muni` si hubo que corregir algo):

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui add -- e2e/harness/tests/scanner-a11y.spec.ts
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "test(terreno): axe WCAG 2.2 AA del revisor QR en sus cuatro estados y en las dos paletas de muni-ui" -- e2e/harness/tests/scanner-a11y.spec.ts
```

Controles post-commit: `git show --name-only --format= HEAD` solo con rutas de este plan (si aparece otra: `bloqueo.md`)
y `test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ':!.superpowers')"`.

---

## Tarea 5: CAPTURAS (las hace el constructor)

Archivo nuevo: `e2e/harness/capturas/capturas.spec.ts`. Salida: `/home/cesar/Dev/reports/muni/feria-qr-muniui/`
(fuera del repo; crearla con `mkdir -p`). Móvil 390×844 (DPR 2), oscuro y claro, 4 estados = 8 PNG, más escritorio 1280×800, oscuro y claro, estado normal =
2 PNG: **10 PNG**, datos ficticios.

```ts
import { mkdirSync } from 'node:fs';
import { join } from 'node:path';
import { test } from '@playwright/test';
import { abrir, avisosQuietos, estadoInvalido, estadoSinConexion, estadoValido, TEMAS } from '../tests/datos';

/**
 * Capturas de revisión del revisor QR (no son pruebas): 390×844 en dos temas
 * y cuatro estados, y 1280×800 en dos temas (estado normal, con el chip del
 * usuario a la vista). Datos ficticios (Ley 21.719). Exige CAPTURAS_DIR.
 */
const DESTINO = process.env.CAPTURAS_DIR ?? '';

// El control va en beforeAll, NO al nivel del módulo: un throw al cargar el
// archivo tumbaría también la carga de cualquier otra corrida que lo recoja.
test.beforeAll(() => {
  if (DESTINO === '') {
    throw new Error('Falta CAPTURAS_DIR (carpeta de salida de las capturas).');
  }

  mkdirSync(DESTINO, { recursive: true });
});

const ESTADOS = [
  ['1-normal', abrir],
  ['2-qr-valido', estadoValido],
  ['3-qr-invalido', estadoInvalido],
  ['4-sin-conexion', estadoSinConexion],
] as const;

for (const tema of TEMAS) {
  for (const [nombre, preparar] of ESTADOS) {
    test(`captura ${tema} ${nombre}`, async ({ page }) => {
      await preparar(page, tema);
      await avisosQuietos(page);
      await page.screenshot({
        path: join(DESTINO, `scanner-390x844-${tema}-${nombre}.png`),
        fullPage: true,
        animations: 'disabled',
      });
    });
  }

  test(`captura escritorio ${tema} 1-normal`, async ({ page }) => {
    await page.setViewportSize({ width: 1280, height: 800 });
    await abrir(page, tema);
    await page.screenshot({
      path: join(DESTINO, `scanner-1280x800-${tema}-1-normal.png`),
      fullPage: true,
      animations: 'disabled',
    });
  });
}
```

Comando:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui 5 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH CAPTURAS_DIR=/home/cesar/Dev/reports/muni/feria-qr-muniui; mkdir -p $TMPDIR $CAPTURAS_DIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=capturas && test "$(ls $CAPTURAS_DIR/scanner-*.png | wc -l)" -eq 10 && ls -la $CAPTURAS_DIR'
```

Esperado: `10 passed` y 10 archivos:
`scanner-390x844-{oscuro,claro}-{1-normal,2-qr-valido,3-qr-invalido,4-sin-conexion}.png` y
`scanner-1280x800-{oscuro,claro}-1-normal.png`.

Después de las capturas, el constructor escribe en `reporte.md` la sección «Pantallas que heredan la cabecera sin
capturas: Puestos, Registro, Historial» (texto en «Rutas fijas»).

El constructor **mira** las 10 capturas (las abre) y anota en `reporte.md`, por captura, una línea: qué se ve, si la
cabecera cabe, si el escudo carga, si el aviso/insignia muestran texto + ícono. No se declara «verde visual» sin
haberlas abierto.

Cómo se levanta la pantalla sin Docker ni `.env` (lo mismo para pruebas y capturas): Playwright arranca
`node ../node_modules/vite/bin/vite.js --config harness/terreno/vite.config.mjs --port 5199 --strictPort` (cwd `e2e/`),
Vite sirve `harness/terreno/index.html`, que monta `Terreno/Scanner` real con `App` de Inertia y props ficticias; las
rutas `/fiscalizar/buscar|visitas|sincronizar` las responde `page.route`; «sin conexión» = `context.setOffline(true)`
+ registrar (cae a IndexedDB). Puerto ocupado → `HARNESS_PORT=5198` delante del comando.

Commit:

```
git -C /home/cesar/ai-worktrees/feria-qr-muniui add -- e2e/harness/capturas/capturas.spec.ts
git -C /home/cesar/ai-worktrees/feria-qr-muniui -c core.fsmonitor=false commit --only -m "test(terreno): capturas de revisión del revisor QR en 390 px, dos paletas y cuatro estados" -- e2e/harness/capturas/capturas.spec.ts
```

Controles post-commit: solo esa ruta en `HEAD` y árbol sin cambios con seguimiento (si ≠0: `bloqueo.md`). Las PNG
**no** se commitean (viven en `~/Dev/reports`).

---

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; mkdir -p $TMPDIR; lista=$(CAPTURAS_DIR= e2e/node_modules/.bin/playwright test --config e2e/harness.config.ts --project=harness --list) && ! grep -q captura <<<"$lista" && grep -q "Total: 38 tests in 3 files" <<<"$lista"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run typecheck && npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui/e2e run typecheck'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'export TMPDIR=/home/cesar/.cache/feria-qr-muniui-tmp PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix /home/cesar/ai-worktrees/feria-qr-muniui run build'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php --colors=never'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'diff <(git diff --name-only d2f175f | sort) <(printf "%s\n" e2e/harness.config.ts e2e/harness/capturas/capturas.spec.ts e2e/harness/terreno/index.html e2e/harness/terreno/main.tsx e2e/harness/terreno/vite.config.mjs e2e/harness/tests/datos.ts e2e/harness/tests/scanner-a11y.spec.ts e2e/harness/tests/scanner-logica.spec.ts e2e/harness/tests/scanner-muni-ui.spec.ts e2e/tsconfig.json resources/css/muni-react.css resources/css/terreno.css resources/js/components/muni/MuniAreaTexto.tsx resources/js/components/muni/MuniAviso.tsx resources/js/components/muni/MuniBoton.tsx resources/js/components/muni/MuniCampo.tsx resources/js/components/muni/MuniDesplegable.tsx resources/js/components/muni/MuniEscudo.tsx resources/js/components/muni/MuniEsqueleto.tsx resources/js/components/muni/MuniEtiqueta.tsx resources/js/components/muni/MuniFranjaGob.tsx resources/js/components/muni/MuniIniciales.tsx resources/js/components/muni/MuniInsignia.tsx resources/js/components/muni/MuniSolapas.tsx resources/js/components/muni/MuniTarjeta.tsx resources/js/components/muni/tonos.ts resources/js/components/terreno/CascaraTerreno.tsx resources/js/components/terreno/FormularioVisita.tsx resources/js/components/terreno/ResultadoFicha.tsx resources/js/pages/Terreno/Scanner.tsx | sort)'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'test -z "$(git -C /home/cesar/ai-worktrees/feria-qr-muniui status --porcelain -- ":!.superpowers")"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'git diff d2f175f -- resources/css/terreno.css | grep -E "^[-+][^-+]" | tr -d " " | diff - <(printf "%s\n" "+@import'"'"'./muni-react.css'"'"';")'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'red-team-fuzzer --help | grep -q -- --base && universal-pattern-detector --help | grep -q -- --base'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'red-team-fuzzer --base d2f175f .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh feria-qr-muniui final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base d2f175f .'
```

Esperado: arnés `38 passed`, con `capturas.spec.ts` ya en el árbol y sin `CAPTURAS_DIR` (el proyecto `harness` solo
mira `harness/tests/`); control `--list` 0 (ningún test de capturas en el proyecto `harness`, exactamente 38 tests en
3 archivos); TSC 0; build 0; PIEL `9 passed`; alcance exacto (diff vacío: exactamente esas 30 rutas); árbol sin cambios ni archivos sin seguimiento fuera de
`.superpowers/` (`node_modules/`, `vendor/`, `public/build/` y `e2e/test-results/` están ignorados por git y no
aparecen; las capturas viven en `~/Dev/reports`);
`terreno.css` con una sola línea agregada; el control de `--help` sale 0 (**medido por el arquitecto el 6-dic**: la
línea `usage:` de los dos escáneres trae `[--base BASE]` —`red-team-fuzzer --help` línea 1 de 11 y
`universal-pattern-detector --help` línea 1 de 14— y el control combinado sale 0; si un día sale ≠0, `bloqueo.md`
«los escáneres ya no aceptan --base», sin cambiar a otra forma); `red-team-fuzzer` y `universal-pattern-detector` salen 0 (medidos sobre la
base: ambos 0). **Cualquier salida ≠0 → `bloqueo.md`.**

Suites que **no** corren acá (BD/stack vivo) y van en GitHub sobre el commit publicado (skill, «Suites en GitHub»,
`ci-github.sh`): Pest completo (incluye `TerrenoDataTourTest`, `FiscalizacionFotoTest`, `RegistroPuestoTest`,
`TerrenoSinLivewireNiAdminTest`, `AdminFeriaRetiradoTest`, `CandadosDelEcosistemaTest`, que leen estos archivos como
texto o vigilan la etapa de assets), PHPStan 8 y el job `e2e` (incluye `accesibilidad.spec.ts` sobre la pantalla real
en oscuro). Este plan **no** publica: lo hace el coordinador cuando corresponda.

Rutas fijas:
- Reporte: `/home/cesar/ai-worktrees/feria-qr-muniui/.superpowers/minimax/feria-qr-muniui/reporte.md` (por tarea:
  comandos, exit, conteos; las 10 líneas de las capturas; desvíos). Además lleva, **obligatorias y con estos títulos**:
  - `## Pantallas que heredan la cabecera sin capturas: Puestos, Registro, Historial` — una línea: `CascaraTerreno` es
    compartida; en las tres cambian la cabecera (`h-13`→`h-14`, franja, escudo con placa, solapas muni), el
    desplazamiento del contenido (`mt-24`→`mt-[108px]`) y el chip del usuario se oculta bajo 640 px. Ninguna de las 10
    capturas las muestra: **la aprobación de las capturas no aprueba esas tres pantallas.**
  - `## Deudas` — al menos estas cuatro:
    1. Documentación que queda desactualizada y este plan no puede tocar: `resources/css/terreno.css:1-25` y el docblock
       de `tests/Feature/TerrenoUsaShadcnSobreTokensMunicipalesTest.php:20-23` siguen diciendo que la app de terreno se
       compone de los «PRIMITIVES de shadcn»; el Scanner y la cabecera ya usan `components/muni`.
    2. Al imprimir, la cabecera de terreno desaparece: el paquete aplica `.muni-topbar { display: none !important }` en
       `@media print` (`vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui.css:477-480`).
    3. `EntradaFoto` (botón de vista previa bajo 44×44 con foto cargada) y `BotonInstalar` (sin foco visible): ver
       «Fuera de alcance».
    4. El resto de las pantallas con `ui/button` e `ui/input` sigue con `outline-none` (foco invisible).
- Bloqueo: `/home/cesar/ai-worktrees/feria-qr-muniui/.superpowers/minimax/feria-qr-muniui/bloqueo.md`.

## Fuera de alcance

- **Lógica**: hooks, handlers, cámara (html5-qrcode), pitido/vibración, `postJson`, la cola offline
  (`useColaOffline`, `lib/colaOffline.ts`), el GPS (`useGps`), los endpoints y sus cuerpos, `lib/estados.ts`,
  `lib/tipos.ts`, los controladores PHP y la prop `logoUrl`.
- **Textos de negocio**: ningún literal visible cambia (los del servidor tampoco).
- Los primitives `resources/js/components/ui/*` (los usan Puestos, Registro, Historial, EntradaFoto, BotonInstalar y
  los vigila `TerrenoUsaShadcnSobreTokensMunicipalesTest`): no se borran ni se editan. `ui/sonner` sigue siendo el
  sistema de avisos del Scanner (excepción explícita).
- `EntradaFoto.tsx` y `BotonInstalar.tsx` (siguen con `ui/input`, `ui/label`, `ui/sheet`, `ui/button`). Se envuelven
  sin tocarlos en `<div data-fuera-alcance=… className="contents">` y los tests de área táctil (T3) y axe (T4) los
  excluyen de forma explícita. **Deuda anotada** (va a `reporte.md`, no a `bloqueo.md`): el botón de vista previa de
  `EntradaFoto.tsx:65-68` (`p-1`, sin mínimo) mide menos de 44×44 con una foto cargada y ese estado («con foto») no se
  prueba en el arnés; `BotonInstalar` (`ui/button`, `outline-none`) no muestra el foco y solo aparece cuando el
  navegador ofrece instalar, cosa que el arnés no simula.
- Las páginas Puestos, Registro e Historial (heredan la cabecera nueva por `CascaraTerreno`, pero su contenido no se
  toca). **Su revisión visual a 390 px queda pendiente para César antes del merge.**
- `resources/views/app.blade.php` y la paleta: producción sigue **siempre oscura**.
- El kit `laravel-muni-ui` (nada nuevo allí; un tono faltante va por `/design-sync`) y la extracción de un
  `muni-ui-react`.
- CI (`.github/`), dependencias, `.githooks/`, `.env`, Docker.
- **Producción: NADA.** Ni push, ni PR, ni merge, ni despliegue: hay ferias en curso.

## Crítica del plan

1. **Riesgo de entorno real:** `/tmp` quedó sin inodos durante la redacción (Bash del arquitecto dejó de arrancar). Si
   el constructor corre sobre el mismo host y su arnés escribe en `/tmp`, puede no poder ni empezar. `TMPDIR` mitiga
   Node/Playwright, no al arnés de la sesión.
2. **`CascaraTerreno` es compartida**: Puestos, Registro e Historial heredan la cabecera nueva sin capturas propias.
   El cambio es solo de piel y sus contratos (`data-tour`, roles, textos) quedan fijados por T1 y por los Pest con BD
   en CI, pero nadie las mira en 390 px en este plan. Mitigación: `reporte.md` lo declara en su sección «Pantallas que heredan la
   cabecera sin capturas» y «Fuera de alcance» deja su revisión visual a 390 px pendiente para César antes del merge.
3. **muni-ui no trae React**: `muni-react.css` es una copia a clases de reglas que en el paquete viven dentro de Blade.
   Puede derivar del paquete en la próxima versión sin que nada avise. Lo correcto a mediano plazo es extraer
   `muni-ui-react` en el paquete (la skill lo prevé «con el primer consumidor real»: este lo es), fuera de alcance.
4. **El arnés no corre en CI**: protege localmente y en la revisión, pero un cambio futuro puede romperlo sin que
   GitHub lo note. Sumar un job es tocar `.github/` (fuera de alcance); queda como pendiente para César.
5. **El tema claro solo existe en el arnés**: se prueba para cumplir «claro y oscuro», pero en producción la app es
   oscura por decisión documentada (sol en la calle). Si axe encuentra un par claro sin contraste, es deuda del
   paquete, no de esta pantalla.
6. **Toasts excluidos de axe**: sonner queda fuera; su contraste lo cubre el E2E real (`accesibilidad.spec.ts`) solo
   en oscuro.
7. Los números mágicos de la cabecera (`h-14`, `top-14`, `mt-[108px]`, `scroll-padding-top: 112px`) están acoplados
   entre TSX y CSS; T3 los vigila con un Tab real que deja el campo bajo la cabecera y mide que el foco quede debajo
   de las solapas (medido en la base: `top=60` contra 97 sin el relleno; `top=284` con él).
8. El test de intermitencia: en la medición, 1 de 9 tests de T1 falló al abrir la página (timeout) en la misma corrida
   en que `/tmp` se llenó; no se pudo repetir. Por eso la Tarea 1 exige dos corridas seguidas en verde.
9. Lo que la regla de «una línea en `terreno.css`» no cubre: que `muni-react.css` no pise utilidades de Tailwind. Va en
   `@layer components`, que Tailwind 4 ordena antes de `utilities`; si no fuese así, T2/T3 lo verían.

10. **Reintento por `ERR_NETWORK_CHANGED`** en `abrir()`: es un reintento, y los reintentos esconden fallos. Está
    acotado a ese error exacto de Chromium (medido como causa, ~1 de 30 cargas en este host) y a 3 intentos; cualquier
    otro fallo sale tal cual. La alternativa (servir un bundle compilado con `vite preview`) reduce la exposición pero
    no la elimina y suma un paso de build al arnés.
11. **La pantalla arregla un fallo de foco de la base** (botones y campo con `outline-none`, ver Diagnóstico). Es un
    cambio visible de conducta (aparece el anillo de foco), deseado por WCAG 2.4.7; el resto de las pantallas que usan
    `ui/button` e `ui/input` sigue con el fallo (fuera de alcance, deuda para otra pasada).
12. `data-fuera-alcance` es un contenedor nuevo en dos archivos solo para que los tests excluyan lo que no se toca.
    Con `display: contents` no cambia el layout, pero es marcado que existe por los tests.

PLAN_LISTO
