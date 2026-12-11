# Auditoría calify-fit (1-dic-2026)
Rama y commit auditados: `origin/main` (no hay `origin/develop`) · `d2935c15256d29ae5a6421f4b0482ba1cb9f9f2b` (22-nov-2026), worktree `~/ai-worktrees/auditoria-20261201/calify-fit` · Stack: Astro 7 (SSG) + React 19 `client:only` + Tailwind 4 + Recharts; PWA con service worker; bóveda cifrada en el cliente (AES-GCM/PBKDF2 en IndexedDB, worker); despliegue en Cloudflare Pages (`public/_headers`) o contenedor Nginx (`Dockerfile`/`compose.yaml`) · Qué hace: front PWA de Calify & Fit (salud, peso, diario, hábitos, pánico, nutrición, fotos privadas) contra `calify-fit-api` · Toca: auth sí (cliente de login/sesión) / cobro no directamente (CSP admite `form-action` a Webpay) / datos personales y de salud sí (en el dispositivo y hacia la API)

Alcance leído: `src/services/{api,apiConfig,photoVault}.ts`, uso de `setConfig`/`resolveApiConfig` en `src/context/AppContext.tsx`, `public/{sw.js,_headers}`, `scripts/csp-headers.mjs`, `nginx.conf`, `compose.yaml`, `src/styles/global.css` (foco y movimiento), etiquetas de formularios en `AuthGate`, `LockScreen`, `Onboarding`, `Goals`, `Nutrition`, `PanicOverlay` (diálogo), `src/pages/index.astro`, `docs/lighthouse/lighthouse-movil.json`, `backend-kit/` (rutas y controlador), búsqueda de sumideros XSS (`dangerouslySetInnerHTML`, `innerHTML`, `eval`, `href/src` dinámicos) y de secretos en todo el historial (`git log --all -p`, patrones de claves comunes: sin coincidencias).
No se leyó: `src/services/vault/*` en detalle (motor, protocolo de sync, worker), `secureStore.ts` completo, `gateway/{session,signature}.ts` en detalle, `healthStore.ts`, vistas `Today`/`Mind`/`Goals` completas, `e2e/` y `tests/`, `Dockerfile` (solo `compose.yaml`). Nada se verificó en navegador ni en ejecución.

Resumen: el cliente está bien planteado: token y CSRF solo en memoria, la URL de la API no la decide el usuario (solo la del build o loopback), firma HMAC del gateway con clave no extraíble, SW que no cachea `/api/` ni peticiones con `Authorization`, sin sumideros XSS en React. Los hallazgos son de endurecimiento de CSP, despliegue alternativo, metadatos sin cifrar, accesibilidad puntual y LCP móvil.

## Hallazgos

### [MEDIA] CF-1 CSP de producción con `script-src 'unsafe-inline'`; el arreglo existe en una rama sin fusionar
- Categoría: seguridad
- Dónde: `public/_headers:8` (`script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'`); `scripts/csp-headers.mjs` solo reescribe `connect-src` y `form-action`. La rama `origin/bugfix/minimax-csp-sin-inline` (46ab1b1, 21-nov, «cerrar el hash de los scripts inline») NO está en `origin/main`.
- Vector: cualquier inyección de HTML que llegue al DOM (dependencia comprometida, futuro `dangerouslySetInnerHTML`, extensión) puede ejecutar `<script>` en línea con acceso a la bóveda desbloqueada y a la sesión de la API. La CSP no actúa como segunda barrera para una app que guarda datos de salud.
- Test que lo reproduce (vitest):
```ts
import { readFileSync } from 'node:fs';
import { renderHeaders } from '../scripts/csp-headers.mjs';
it('la CSP de producción no permite scripts en línea', () => {
  const out = renderHeaders(readFileSync('public/_headers', 'utf8'), { PUBLIC_API_MODE: 'live', PUBLIC_API_BASE_URL: 'https://api.example.cl' });
  const scriptSrc = /script-src([^;]*)/.exec(out)![1];
  expect(scriptSrc).not.toContain("'unsafe-inline'");
});
```
- Arreglo sugerido: revisar y fusionar `bugfix/minimax-csp-sin-inline` (hashes de los scripts de isla de Astro) a `main`.

### [MEDIA] CF-2 El despliegue en contenedor Nginx sale sin CSP ni HSTS y con otra Permissions-Policy
- Categoría: seguridad
- Dónde: `nginx.conf:7-10` (solo `nosniff`, `Referrer-Policy`, `Permissions-Policy: camera=()`, `X-Frame-Options`); `nginx.conf:14-17` usa `add_header` dentro de `location`, lo que en Nginx anula la herencia de los `add_header` del `server` (los `.js/.css/.wasm` y `/sw.js` salen sin `nosniff` ni `X-Frame-Options`). README:129 presenta este contenedor como vía de despliegue.
- Vector: si se publica por la ruta Nginx (Coolify + túnel), la app que maneja datos de salud queda sin CSP alguna y sin HSTS; `camera=()` además rompe la foto de comida en esa ruta mientras `_headers` la permite (`camera=(self)`).
- Test que lo reproduce (vitest, estático):
```ts
import { readFileSync } from 'node:fs';
it('nginx.conf emite la misma CSP y HSTS que _headers', () => {
  const conf = readFileSync('nginx.conf', 'utf8');
  expect(conf).toMatch(/add_header Content-Security-Policy/);
  expect(conf).toMatch(/add_header Strict-Transport-Security/);
});
```
- Arreglo sugerido: generar `nginx.conf` (o un `include` de cabeceras repetido en cada `location`) desde la misma fuente que `_headers` vía `write-headers.mjs`, o retirar la ruta Nginx si no se usa.

### [MEDIA] CF-3 Las fotos de comida se envían a la API con sus metadatos EXIF (posible GPS) sin limpiar
- Categoría: seguridad (Ley 21.719, minimización)
- Dónde: `src/services/api.ts:296-301` (`form.append('photo', file)` con el `File` original del `<input type="file">`).
- Vector: el usuario fotografía su comida en casa; el JPEG lleva coordenadas GPS, modelo de teléfono y hora; todo viaja al servidor aunque solo se necesita la imagen. Si el backend guarda el archivo, conserva la ubicación del domicilio sin necesidad. (Que el backend lo guarde o lo limpie no se verificó aquí.)
- Test que lo reproduce (vitest):
```ts
it('analyzeMeal no envía EXIF', async () => {
  const jpegConGps = new File([await readFixture('con-gps.jpg')], 'c.jpg', { type: 'image/jpeg' });
  const sent: FormData[] = [];
  globalThis.fetch = vi.fn(async (_u, init) => { sent.push(init.body); return new Response('{"success":true,"data":{}}'); });
  api.setConfig('live', 'http://localhost:8000', 'token');
  await api.analyzeMeal('', jpegConGps);
  const bytes = new Uint8Array(await (sent.at(-1) as any).arrayBuffer?.() ?? new ArrayBuffer(0));
  expect(Buffer.from(bytes).includes(Buffer.from('GPS'))).toBe(false);
});
```
- Arreglo sugerido: re-codificar la imagen en el cliente (canvas/`createImageBitmap` → `toBlob`) antes de enviarla, lo que descarta EXIF y además reduce tamaño; y reafirmarlo en el backend.

### [BAJA] CF-4 Álbum de fotos: etiqueta, fecha y tipo de cada foto quedan en claro en IndexedDB; sin AAD
- Categoría: seguridad
- Dónde: `src/services/photoVault.ts:37-38` (`label`, `timestamp`, `mime` en claro junto al cifrado); `:36` y `:41` cifran sin `additionalData`.
- Vector: alguien con acceso al dispositivo/perfil del navegador (o un respaldo del perfil) lee las etiquetas que el usuario escribió («antes de la cirugía», etc.) sin la contraseña. Sin AAD, se pueden intercambiar los cifrados entre ids sin detección (impacto bajo).
- Test que lo reproduce (vitest + fake-indexeddb):
```ts
it('la etiqueta de la foto no queda legible sin la contraseña', async () => {
  await photoVault.unlock('contraseña-larga-1');
  await photoVault.add(new File([new Uint8Array(10)], 'a.png', { type: 'image/png' }), 'antes de la cirugía');
  photoVault.lock();
  const raw = await leerTodoIndexedDb('calify-private-v1', 'encrypted');
  expect(JSON.stringify(raw)).not.toContain('cirugía');
});
```
- Arreglo sugerido: cifrar `{label, mime, timestamp}` junto con los bytes (o aparte) y usar el `id` como AAD, como ya hace `secureStore`.

### [BAJA] CF-5 `backend-kit/` es código de backend obsoleto dentro del repo del front
- Categoría: seguridad (higiene)
- Dónde: `backend-kit/app/Http/Controllers/Api/V1/CalifyController.php`, `backend-kit/routes/api.php`. Lo reemplaza `calify-fit-api`. Guarda `stress`, `sleep` y `mood` del diario en claro (`:219-230`), y `login` (`:52-55`) responde más rápido cuando el correo no existe (enumeración por tiempo).
- Vector: quien copie este «kit de referencia» a un backend nuevo hereda esos defectos; no está desplegado desde este repo.
- Test que lo reproduce: no aplica (código no ejecutado por este repo); basta un test estático que falle si existe `backend-kit/`.
- Arreglo sugerido: borrar `backend-kit/` y apuntar a `calify-fit-api` en el README.

### [MEDIA] CF-6 La contraseña del álbum de fotos no tiene etiqueta accesible
- Categoría: accesibilidad (WCAG 1.3.1, 3.3.2, 4.1.2)
- Dónde: `src/components/views/Nutrition.tsx:24` (`<div className="vault-unlock"><input type="password" ... placeholder="Contraseña del álbum">` sin `<label>`, `aria-label` ni `id`). El resto de formularios revisados (`AuthGate:21`, `LockScreen:93-94`, `Onboarding:13-15`, `Goals:53`) sí envuelven el campo en `<label>`.
- Vector: un lector de pantalla anuncia «editar, protegido» sin nombre; el placeholder desaparece al escribir. El botón «Desbloquear» queda deshabilitado sin explicar en texto por qué (mínimo 10 caracteres está en el párrafo, no asociado con `aria-describedby`).
- Test que lo reproduce (Playwright + axe):
```ts
test('álbum bloqueado sin violaciones de axe', async ({ page }) => {
  await page.goto('/'); await abrirVista(page, 'Nutrición');
  const r = await new AxeBuilder({ page }).include('.vault-locked').analyze();
  expect(r.violations.map(v => v.id)).not.toContain('label');
});
```
- Arreglo sugerido: `<label>Contraseña del álbum<input … aria-describedby="vault-hint"/></label>` y dar `id="vault-hint"` al párrafo del mínimo.

### [MEDIA] CF-7 LCP móvil sobre el objetivo: toda la app (incluido Recharts) se carga y renderiza en el cliente antes de pintar
- Categoría: rendimiento
- Dónde: `src/pages/index.astro:5` (`<App client:only="react" />`, nada se prerenderiza); `src/components/App.tsx:8-10` importa estáticamente `Nutrition`, `Mind` y `Goals`; `MindCharts.tsx` y `Goals.tsx` importan `recharts`. Medición propia del repo: `docs/lighthouse/lighthouse-movil.json` → `lcpMs: 2741` (> 2.500 ms; objetivo de César < 2,5 s).
- Vector: en móvil de gama media el usuario ve la pantalla vacía hasta descargar, parsear y ejecutar React + Recharts + todas las vistas.
- Test que lo reproduce: el propio `scripts/lighthouse-gate.mjs` con umbral `lcpMs <= 2500` en perfil móvil (hoy daría 2741).
- Arreglo sugerido: `React.lazy` para `Mind`/`Goals`/`Nutrition` (y Recharts solo en esas vistas) y prerender del esqueleto de la pantalla inicial (`client:load` con HTML estático de la cáscara) para que el LCP sea texto del servidor.

## Por confirmar
- Que el backend no persista la foto original de `/meals/analyze` con EXIF (depende de `calify-fit-api`, no auditado aquí en ese punto).
- `Dockerfile` no leído: si construye con `PUBLIC_API_MODE=live`, la CSP de `_headers` no aplica (Nginx no la lee) — refuerza CF-2.
- Contraste de colores: los tokens de `global.css` no se midieron; Lighthouse del repo da 100 en accesibilidad en la pantalla inicial, pero no cubre la vista del álbum ni el modo claro.
- Área táctil 24×24 del botón `remove-photo` (icono de 14 px en `Nutrition.tsx:24`): depende del padding en CSS, no verificado.

## Lo que está bien (breve)
- Token Bearer y CSRF solo en memoria; modo cookie por omisión con `credentials: 'include'` (`api.ts:57-63,139`).
- La URL de la API no la decide el usuario: solo la del build o loopback, y nunca desde `*.pages.dev` (`apiConfig.ts:37-44`, aplicado al cargar y al guardar ajustes en `AppContext.tsx:142,182`); además `assertSecureUrl` exige https.
- Firma HMAC del gateway con `CryptoKey` no extraíble, nonce y tope de cuerpo (`api.ts:103-130`).
- Service worker no cachea `/api/`, otros orígenes ni peticiones con `Authorization` (`sw.js:33`); el rango de audio valida límites.
- Sin `dangerouslySetInnerHTML`/`innerHTML`/`eval`; imágenes del álbum por `blob:` y `alt` descriptivo.
- Foco visible global (`global.css:3`), `prefers-reduced-motion` global (`:8`), diálogo de pánico con `aria-modal` y trampa de foco.
- Sin secretos en el árbol ni en el historial (patrones comunes).
