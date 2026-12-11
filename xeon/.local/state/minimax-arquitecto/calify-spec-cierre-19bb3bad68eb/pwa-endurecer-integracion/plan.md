# Plan: pwa-endurecer-integracion — CSP de estilos con hashes, retorno de pago sin estado y tipos generados

Repo: `calify-fit` (Astro 7 + React 19 + TypeScript 6, Vitest, Playwright). Rama `bugfix/minimax-pwa-endurecer-integracion`, sale de `origin/feature/claude-integracion-20261121` (`157c62c`), que es la integración de la PWA. Node: `export PATH=$HOME/.nvm/versions/node/v22.23.4/bin:$PATH`.

## Diagnóstico

Hallazgos de auditorías independientes de Claude sobre ramas ya integradas:

1. **(Media) `style-src` sigue con `'unsafe-inline'`.** `public/_headers:7` declara `style-src 'self' 'unsafe-inline'`, y se copia a nginx (`scripts/csp-headers.mjs`, generación de `nginx.conf`). `tests/csp-headers.test.ts:93-99` lo fija a propósito, y `dist/index.html` trae un `<style>` inline. Vector: una inyección de HTML (texto de consentimiento del servidor o una etiqueta mal escapada) puede meter `<style>` para alterar la pantalla de consentimiento. Los `style={{…}}` de React (`AuthGate.tsx:20`, `Elements.tsx:7`, `Nutrition.tsx:24`) se aplican por CSSOM y NO necesitan `'unsafe-inline'`.
2. **(Baja) El retorno de pago entrega un estado que viene de la URL.** `src/services/billing.ts:18-21` y `:234-245`: `parseBillingReturn` devuelve `result: 'paid'` tal como llega en la query. Un enlace compartido `…?result=paid&order=X` podría pintar «Pago exitoso» sin pago. Hoy ninguna pantalla lo usa.
3. **(Baja) Faltan tests de regresión del allowlist de Webpay.** `tests/billing.test.ts:248-286` no cubre `javascript:`, `data:`, `http:`, userinfo ni host parecido, aunque el código (`billing.ts:122-142`) ya los rechaza.
4. **(Regla del proyecto) `src/types/generated.d.ts` parece editado a mano** en la rama de pagos. Los tipos se generan desde las Data classes del API (`npm run sync:types`, `scripts/sync-types.mjs`), nunca a mano.
5. **(Baja) Foto inútil en modo conectado.** Desde comida-firmada-json, la foto no sale del dispositivo, y si la persona solo adjunta foto el API guarda el texto fijo «Registro con imagen» (`src/services/api.ts:19`, `MEAL_PHOTO_ONLY_DESCRIPTION`). El profesional ve un registro vacío.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son ajustes a un generador de cabeceras existente (que ya resuelve los hashes de scripts y se reutiliza para estilos), a un parser y a un formulario; no hay variantes ni acoplamiento nuevo.

## Tarea 1: `style-src` sin `'unsafe-inline'`

**Archivos:** `scripts/csp-headers.mjs`, `scripts/write-headers.mjs`, `public/_headers`, `tests/csp-headers.test.ts`, y los componentes que inyecten `<style>` inline si hiciera falta moverlos a CSS.

- Calcular los hashes `sha256-` de los `<style>` inline del `dist` igual que los de los scripts: marcador `__CALIFY_INLINE_STYLE_HASHES__` en `public/_headers`, la misma validación de dos recorridos (`:195-220`) y corte del build si falta alguno. Alternativa válida: si los `<style>` inline los genera Astro y pueden ir a un archivo CSS, sacarlos y dejar `style-src 'self'`.
- `assertStyleSrcLocked` análogo a `assertScriptSrcLocked`: rechaza `'unsafe-inline'`, `'unsafe-hashes'`, `*`, `https:` y `data:` en `style-src`.
- Pages (`_headers`) y nginx emiten la misma política.
- Test (rojo primero): `expect(directive(renderHeaders(TEMPLATE, env, {distRoot:'dist'}), 'style-src')).not.toContain("'unsafe-inline'")` y el build real (`npm run build`) seguido de un e2e que abra la app y compruebe que no hay ninguna `securitypolicyviolation` de `style-src` y que la UI se ve (los estilos de React por CSSOM siguen aplicándose).

## Tarea 2: el retorno de pago no fija estado

**Archivos:** `src/services/billing.ts`, `tests/billing.test.ts`.

- `parseBillingReturn` devuelve solo el identificador de la orden (y, si se quiere, un `hint` explícitamente no confiable). Cualquier pantalla de resultado debe consultar `getBillingOrder` / `getBillingSubscription` antes de mostrar un estado. Documentarlo en el JSDoc.
- Tests:
  - `parseBillingReturn('https://x/r?result=paid&order=o')` no tiene `result: 'paid'`;
  - `it.each(['javascript://webpay3g.transbank.cl/%0a1','data:text/html,x','http://webpay3g.transbank.cl/','https://u:p@webpay3g.transbank.cl/','https://webpay3g.transbank.cl.evil.cl/'])` → `code: 'billing_checkout_host_not_allowed'`.

## Tarea 3: tipos generados, nunca a mano

**Archivos:** `src/types/generated.d.ts` (solo lo que escriba el generador), `tests/` (test nuevo).

- Regenerar con `npm run sync:types` desde el API de `origin/develop` (leer `scripts/sync-types.mjs` para la fuente). El resultado sustituye al archivo actual; si difiere, ajustar el código que dependía de lo escrito a mano.
- Test: correr el generador en un directorio temporal y comparar byte a byte con `src/types/generated.d.ts`; falla si alguien lo edita a mano.

## Tarea 4: la foto en modo conectado

**Archivos:** el formulario de comida (`src/components/views/Today.tsx` o donde viva), sus tests.

- En modo `live`, la descripción es obligatoria: el formulario no permite guardar con solo una foto y explica en texto que la foto se queda en el dispositivo. En modo demo no cambia nada.
- Tests con Testing Library: en `live`, sin descripción el botón «Guardar registro» está deshabilitado y hay un texto de ayuda asociado (`aria-describedby`); con descripción, se envía.

## Verificación final

`npm test && npm run check && npm run build`, la suite e2e completa (`npm run test:e2e`), `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`, todo registrado con `verificar.sh pwa-endurecer-integracion final`.

## Fuera de alcance

- Agregar un endpoint de reporte de CSP en producción (queda como mejora futura).
- El gateway Go (rechazo de multipart) y el API.
- La pantalla de resultado de pago (no existe aún).
- Servidores, despliegues, `VIA=`, sops.


## Enmienda 1 del arquitecto (Claude, 2026-11-22): base de integración nueva

La integración de la PWA avanzó a `71103aa` (`origin/feature/claude-integracion-20261121`, fast-forward desde `157c62c`): trae cuenta-derechos, y la bóveda se ata al `user.id` de la respuesta del login. Antes de la verificación final: `git fetch origin && git merge --no-ff 71103aa` (fusión, nunca rebase). Los conflictos se resuelven conservando el comportamiento de la integración y lo que agrega esta rama. La verificación final (Vitest, check, build, e2e completa, escáneres) corre sobre el código fusionado, y la revisión compara contra `71103aa`.

PLAN_LISTO
