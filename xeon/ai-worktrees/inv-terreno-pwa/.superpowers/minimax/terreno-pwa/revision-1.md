Revisé la implementación de MiniMax contra el plan sellado, con sus correcciones r1, r2 y r3. No encontré nada que corregir.

**Cumplimiento del plan**
- **Alcance:** el diff solo toca las rutas permitidas. `public/manifest.webmanifest` y `public/icons/icon-*.png` quedaron intactos. Hay tres commits, uno por tarea, con mensaje en español y sin atribución a una IA.
- **Tarea 1:**
  - `tools/iconos-pwa/generar.sh` usa exactamente los comandos de la corrección r3 3. Usa `-trim +repage`, Lanczos con `x450`/`x169` sobre fondo transparente y `-strip` con `PNG32:`.
  - El maskable usa `x282` sobre `#00404C` (r2 2) y el icono de Apple usa `x140` sobre `180x180` (r3 4).
  - `public/terreno.webmanifest` trae todos los valores pedidos. Lleva tres iconos y el de Apple no está en el manifiesto.
  - Los tests prueban el comportamiento real: cada valor del manifiesto, que el tamaño de cada icono coincide con lo que declara, el color petróleo opaco del maskable, la zona segura con `hypot(x+0.5-256, y+0.5-256) <= 204.8`, la esquina transparente del icono de 512 y el md5 del escudo.
- **Tarea 2:**
  - La vista tiene los cuatro tags, con el apple-touch-icon apuntando a `terreno-apple-180.png` (r3 4). El `theme-color` `#0b0f14` sigue ahí.
  - `app.tsx` importa `../pwa.js` con su comentario.
  - En `sw.js`, `ASSETS` suma los cinco archivos nuevos y `CACHE` pasa a `sistema-municipal-v2`, con el comentario de r2 5.
  - Los tests se dividieron según r1 1 y r3 1. Ninguno declara funciones globales (r2 1).
  - `PwaDeTerrenoTest.php` copia el patrón de `PoliticaDeContenidoDeTerrenoTest.php`: `LazilyRefreshDatabase`, `EscenarioDeAuditoria`, segundo factor en sesión y `terreno.historial`.
  - El caso de CSP se eliminó, como pide r1 4.
- **Tarea 3:** `e2e/tests/terreno-pwa.spec.ts` cubre todo lo pedido:
  - usa `Pixel 7` en modo oscuro;
  - espera `waitForLoadState('load')` y hace un `Promise.race` de 10 s;
  - exige que `scope` sea igual a `new URL('/', page.url()).href` y que `scriptURL` termine en `/sw.js`;
  - consulta `getInstallabilityErrors` y excluye `in-incognito` con su comentario;
  - salta los navegadores que no sean Chromium.

  El typecheck de `e2e` salió con 0.

**Verificaciones según `verificacion.txt`**
- Las tareas 1 y 2 tienen su corrida en rojo antes de la verde. El rojo de la tarea 2 falla justo en los cuatro casos nuevos.
- En verde, la reproducibilidad de los iconos (el `diff` de md5) y `shellcheck` pasaron con `set -e`.
- La verificación final pasó entera: Pest focal, vitest (707 tests), pint sin diff y los dos escáneres sin hallazgos.
- Las advertencias `file_get_contents(/home/…)` de Pest ya salen en la corrida en rojo y también en casos existentes de `ServiceWorkerPwaTest`. Son del entorno, no del cambio.

**Seguridad**
- Son archivos estáticos y del mismo origen. No hay entrada de usuario ni secretos.
- El manifiesto y el worker caen a `default-src 'self'` y `script-src 'self'`, que ya cubren lo nuevo. La CSP no se tocó.

**Queda pendiente**
- Con el `git status --porcelain -- public/icons` después del commit (r1 6) comprobaste que el script es reproducible: debe salir vacío.
- `PwaDeTerrenoTest.php` y el E2E solo corren en GitHub. El E2E no bloquea la CI, así que según r8 hay que leer el resultado del paso `resto` y el `playwright-report` antes de aprobar.

VEREDICTO: APROBADO
