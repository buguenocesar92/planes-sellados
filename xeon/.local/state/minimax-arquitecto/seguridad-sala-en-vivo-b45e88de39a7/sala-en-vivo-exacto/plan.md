# Plan sala-en-vivo-exacto — las E2E de la sala afirman el estado conectado exacto, no `/en vivo/i`

Base: `origin/develop` 679b7189. Rama `bugfix/sala-en-vivo-exacto`, worktree `~/ai-worktrees/seguridad-sala-en-vivo`.

## Diagnóstico

- El indicador vive en `resources/js/consola/components/sala/BarraDeSala.tsx:377`, con
  `role="status" aria-label="Estado de la conexión"`. Su texto sale de `textoDeConexion`, en `:74-89`:
  - `'Conectando'`;
  - `'En vivo'`, solo con `conexion === 'en_vivo'`;
  - con el WebSocket caído o en contingencia: `'Sin conexión en vivo · actualizando cada N s'`, `'… · no se pudo
    actualizar…'` o `'… · La sesión expiró…'`.
- Seis aserciones en cinco specs esperan la conexión con
  `toContainText(/en vivo/i, { timeout: 15_000 })`. **«Sin conexión en vivo» también cumple ese regex**, así que con el
  socket caído pasan igual:
  - `e2e/tests/consola-sala.spec.ts:30`;
  - `e2e/tests/consola-sala-protocolo-del-tipo.spec.ts:59`;
  - `e2e/tests/consola-sala-asignar-con-un-clic.spec.ts:66`;
  - `e2e/tests/consola-sala-semaforo-de-carga.spec.ts:70` y `:88`;
  - `e2e/tests/consola-sala-foco-avisos.spec.ts:90`.
- El 30-nov, en un contenedor efímero, `consola-sala.spec` dejó pasar la línea 30 con «Sin conexión en vivo» y luego
  falló, confuso, en la línea 35, cuando la tarjeta no llegó. Lo midió el arquitecto del carril pendientes-movil-altura.
- Playwright 1.61 (`e2e/node_modules/@playwright/test`) tiene `page.routeWebSocket`, que permite cortar el socket sin
  tocar el servidor.

## Patrones de diseño (Refactoring Guru)

No aplica ninguno de los del catálogo GoF: se extrae una función auxiliar de prueba para quitar la duplicación de las
seis aserciones. Es una refactorización de «Extract Function», no un patrón.

## Entorno para la E2E (lo levanta el arquitecto antes de construir)

Es el mismo que el del carril pendientes-movil-altura:
- un contenedor `seg-sev-app` desde la imagen `seguridad-graneros-app` sobre la red del stack;
- base propia `seguridad_sev` y puerto `127.0.0.1:8077`;
- `DEMO_USER_PASSWORD=solo-e2e-no-es-secreto`, `--user 1000:1000`;
- `vendor/`, `node_modules/`, `e2e/node_modules/` y `public/build` listos.

Variables de la E2E: `BASE_URL=http://127.0.0.1:8077`, `E2E_CONTENEDOR=seg-sev-app` y `DEMO_USER_PASSWORD=solo-e2e-no-es-secreto`.
- Playwright corre desde `e2e/`, con `auth.setup` dentro del filtro.
- El contenedor se reinicia (`docker restart seg-sev-app`) antes de la corrida verde final, para empezar con la
  conexión en vivo limpia.
- El constructor no toca el entorno salvo ese reinicio. Tampoco lee `.env`.

## Tarea 1 — Guarda roja: hoy la aserción acepta un socket caído

### Test (rojo primero)

Crear `e2e/tests/consola-sala-en-vivo.spec.ts`:

```ts
import { expect, test } from '@playwright/test';
import { conTeselasSimuladas } from './teselasDeTerceros';
import { esperarSalaEnVivo } from './sala-en-vivo';

conTeselasSimuladas();

/*
 * El indicador dice «En vivo» sólo con el WebSocket conectado; caído dice
 * «Sin conexión en vivo · …». Las E2E buscaban «en vivo» sin distinguir
 * mayúsculas, que acepta las dos: con el socket caído seguían adelante y fallaban más
 * tarde, lejos de la causa (30-nov-2026). `esperarSalaEnVivo` exige el estado exacto.
 */

test('con el WebSocket cortado, esperarSalaEnVivo falla y el indicador no dice «En vivo»', async ({ page }) => {
  test.slow();
  await page.routeWebSocket(/.*/, (ws) => ws.close());
  await page.goto('/consola/sala');

  const estado = page.getByRole('status', { name: 'Estado de la conexión' });
  await expect(estado).toContainText('Sin conexión en vivo', { timeout: 45_000 });

  // La aserción vieja la habría dado por buena: queda documentado.
  await expect(estado).toContainText(/en vivo/i);

  await expect(esperarSalaEnVivo(page, { timeout: 3_000 })).rejects.toThrow(/toHaveText|En vivo/);
});

test('con el WebSocket arriba, esperarSalaEnVivo pasa', async ({ page }) => {
  await page.goto('/consola/sala');
  await esperarSalaEnVivo(page);
  await expect(page.getByRole('status', { name: 'Estado de la conexión' })).toHaveText('En vivo');
});
```

Crear `e2e/tests/sala-en-vivo.ts`. **Rojo:** esta primera versión reproduce la aserción vieja, así que la prueba 1 falla,
porque la promesa se resuelve en vez de rechazarse:

```ts
import { expect, type Page } from '@playwright/test';

/** Espera a que la sala esté conectada en vivo (WebSocket arriba). */
export async function esperarSalaEnVivo(page: Page, { timeout = 15_000 }: { timeout?: number } = {}): Promise<void> {
  await expect(page.getByRole('status', { name: /conexión/i })).toContainText(/en vivo/i, { timeout });
}
```

El corte lleva a contingencia en unos 20 s más la carga: Pusher pasa a `unavailable` y luego corre el plazo de 10 s de
`echo.ts:220-226`. Por eso el timeout es de 45 s y la prueba lleva `test.slow()`.

**El rojo de la Tarea 1 es este**: con el helper de la Tarea 1, que conserva la aserción vieja, la prueba 1 tiene que
fallar porque `esperarSalaEnVivo` se resuelve en vez de rechazar.
- Tras ese rojo se hace un primer commit con el spec y el helper viejo, junto con `test.fail()` en la prueba 1 y un
  comentario «se corrige en el commit siguiente». Así el verde de la Tarea 1 queda registrable y documenta el defecto.
- La Tarea 2 quita ese `test.fail()`.

En `nota-constructor.md` se anota el host del WebSocket que se vio cortado: Reverb, según las `<meta name="reverb-*">`
de `echo.ts:36-40`.

### Verificación (rojo)
```bash
bash $S/verificar.sh sala-en-vivo-exacto 1 --rojo 'cd e2e && BASE_URL=http://127.0.0.1:8077 E2E_CONTENEDOR=seg-sev-app DEMO_USER_PASSWORD=solo-e2e-no-es-secreto $HOME/bin/carga-segura sev -- npx playwright test auth.setup consola-sala-en-vivo --retries=0'
```
Tiene que fallar en el `rejects.toThrow(...)` de la prueba 1, y no en el `goto` ni en el login. La prueba 2 pasa.

Después se agrega `test.fail()` a la prueba 1, con el comentario, y se registra el verde de la Tarea 1 con el mismo comando
sin `--rojo`:
```bash
bash $S/verificar.sh sala-en-vivo-exacto 1 'cd e2e && BASE_URL=http://127.0.0.1:8077 E2E_CONTENEDOR=seg-sev-app DEMO_USER_PASSWORD=solo-e2e-no-es-secreto $HOME/bin/carga-segura sev -- npx playwright test auth.setup consola-sala-en-vivo --retries=0'
```
Luego viene el commit 1, con `e2e/tests/consola-sala-en-vivo.spec.ts` y `e2e/tests/sala-en-vivo.ts`.

## Tarea 2 — Aserción exacta y las seis llamadas al helper

Cambios:
- `e2e/tests/sala-en-vivo.ts`: el cuerpo pasa a
  `await expect(page.getByRole('status', { name: 'Estado de la conexión' })).toHaveText('En vivo', { timeout });`.
  - Es coincidencia exacta de texto normalizado.
  - Se agrega un comentario de 2 líneas con el porqué.
- Reemplazar las seis aserciones del Diagnóstico por `await esperarSalaEnVivo(page);`, importando desde
  `./sala-en-vivo`, y quitar los imports que queden sin uso.
- Que no quede ningún `/en vivo/i` en `e2e/tests`, salvo la línea documental de `consola-sala-en-vivo.spec.ts`.
  Comprobación: `grep -rn "en vivo/i" e2e/tests` muestra solo esa.
- En móvil el indicador muestra el texto corto con `aria-hidden` y el largo en `sr-only` (`BarraDeSala.tsx:379-383`).
  Eso solo ocurre en contingencia; con «En vivo» hay un único texto. Si un spec de los seis corre en móvil, confirmar
  que `toHaveText('En vivo')` pasa.
- Quitar el `test.fail()` y su comentario de la prueba 1.
- En `e2e/tests/consola-sala.spec.ts:29`, quitar `.not.toContainText(/caído/i)`. Es una aserción muerta: ningún texto de
  `textoDeConexion` dice «caído».
- El commit 2 lleva el helper, el spec nuevo y los cinco specs.

### Verificación
```bash
bash $S/verificar.sh sala-en-vivo-exacto 2 'cd e2e && BASE_URL=http://127.0.0.1:8077 E2E_CONTENEDOR=seg-sev-app DEMO_USER_PASSWORD=solo-e2e-no-es-secreto $HOME/bin/carga-segura sev -- npx playwright test auth.setup consola-sala-en-vivo consola-sala.spec consola-sala-protocolo-del-tipo consola-sala-asignar-con-un-clic consola-sala-semaforo-de-carga consola-sala-foco-avisos --retries=0'
bash $S/verificar.sh sala-en-vivo-exacto 2 'test "$(grep -rn "en vivo/i" e2e/tests | wc -l)" = 1'
bash $S/verificar.sh sala-en-vivo-exacto 2 'cd e2e && $HOME/bin/carga-segura sev -- npm run typecheck'
```
- Antes de la primera línea:
  `docker restart seg-sev-app && for i in $(seq 1 60); do curl -fsS -o /dev/null http://127.0.0.1:8077/up && break; sleep 5; done`.
- `npm run typecheck` en `e2e/` es el mismo chequeo que corre el CI (`ci.yml:710-712`).
- Si un spec de los cinco falla por algo ajeno a la aserción, se escribe en `bloqueo.md` con la salida, y no se
  debilita nada.

## Verificación final
```bash
bash $S/verificar.sh sala-en-vivo-exacto final 'test -z "$(git status --porcelain --untracked-files=no)"'
bash $S/verificar.sh sala-en-vivo-exacto final 'red-team-fuzzer --base 679b7189 .'
bash $S/verificar.sh sala-en-vivo-exacto final 'universal-pattern-detector --base 679b7189 --with-semgrep .'
```

## Reglas para el constructor
- TDD; commit con `git commit --only -m '<español, con el porqué>' -- <rutas>`, sin atribución a IA.
- Prohibido:
  - variables `CARGA_*`;
  - leer, imprimir o commitear `.env`;
  - tocar `vendor/` o `resources/`, porque no hay cambio de producto;
  - push, merge, stash o cambiar de rama;
  - tocar los contenedores `seguridad-graneros-app-*`;
  - editar el plan o la skill.
- Se cierra el navegador al terminar; Playwright lo hace solo al acabar el proceso.

## Fuera de alcance
- No cambia el comportamiento del indicador (`BarraDeSala.tsx`).
- No se agrega `data-estado`: el texto exacto ya distingue el estado, y el atributo sería producto nuevo sin
  consumidor.
- Otros specs que esperen la conexión por otra vía quedan fuera.

PLAN_LISTO
