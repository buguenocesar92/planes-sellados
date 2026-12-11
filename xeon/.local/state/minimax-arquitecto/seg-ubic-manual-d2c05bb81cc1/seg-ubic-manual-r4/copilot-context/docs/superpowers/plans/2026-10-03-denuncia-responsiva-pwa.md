# Denuncia con marca de Graneros, dos columnas y PWA instalable — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que `/denuncia` tenga la marca de la Municipalidad de Graneros en los dos caminos (React y Blade sin JavaScript), dos columnas en escritorio y una PWA instalable propia (manifest + worker que nunca cachea respuestas de red).

**Architecture:** `Marco.tsx` pasa a una grilla `lg:grid-cols-[minmax(0,1fr)_20rem]` con un lateral (`<aside>`); un componente Blade anónimo `x-denuncia.marco` lo espeja para `sin-javascript.blade.php` y el `<noscript>` de `publico.blade.php`, con un candado de paridad de textos. La PWA son tres rutas sin sesión en `routes/denuncia-pwa.php` (`DenunciaPwaController`), un worker estático en `resources/denuncia/sw.js` registrado desde el bundle público con `scope: '/denuncia'`, y un botón «Instalar la app» en React.

**Tech Stack:** Laravel 13 (PHP 8.5, Octane/FrankenPHP), Inertia 3 + React 19 + TypeScript 7, Tailwind 4 (bundle `publico.css`), Pest 4, Vitest, `node --test`, Playwright. Sin dependencias nuevas.

**Spec:** `docs/superpowers/specs/2026-10-03-denuncia-responsiva-pwa-design.md`

**Worktree:** `/home/cesar/Dev/seguridad-graneros-denuncia-pwa` (rama `feature/denuncia-responsiva-pwa`). **No tocar `/home/cesar/Dev/seguridad-graneros`** (checkout principal: otra sesión trabaja ahí). Todas las rutas de este plan son relativas a la raíz del worktree; los comandos `git` van con `git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa …`, nunca `cd x && git …` (el hook `guard-bash.sh` lo rechaza).

---

## Desvíos respecto del spec (ajustados a la realidad del código)

1. **CSP `worker-src`**: el spec dice «agrega `/denuncia-sw.js`». `PoliticaBase` declara `worker-src 'self' blob:`, y `'self'` ya cubre cualquier ruta del propio origen (así cubre hoy `/vecino/sw.js` y `/sw.js`, que tampoco están enumerados). No se agrega ningún origen: sólo se actualiza el comentario y se cobra con un test que `/denuncia` y `/denuncia-sw.js` salen con `worker-src 'self' blob:`.
2. **El candado del emoji contradice al spec.** `tests/Feature/AccesibilidadPublicaTest.php` tiene `it('los emojis decorativos del camino sin JavaScript no se leen')`, que exige `<p aria-hidden="true">🛡️`. El spec saca el emoji y pone el escudo: ese `it` se reemplaza por uno que exige el `<img>` del escudo con `alt` y que ya no haya 🛡️.
3. **El aviso del 133 no va DENTRO del `<aside aria-label="Información de la denuncia">`**, sino como hermano en la misma grilla (`lg:col-start-2 lg:row-start-1`). Motivo: en el teléfono tiene que ir ANTES del formulario y el lateral DESPUÉS; con un solo `<aside>` eso exigiría `display: contents` (pierde el landmark en navegadores viejos) o dos copias (lo que el spec prohíbe). Visualmente en escritorio queda arriba del lateral, en la columna derecha, como pide el spec.
4. **Los candados nuevos se reparten en dos archivos** para que las tareas no se pisen: `tests/Feature/Publico/PwaDeLaDenunciaTest.php` (lo que se sirve por HTTP: manifiesto, worker, página sin conexión, CSP) y `tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php` (candados de archivo: el worker no hace `cache.put`, el registro con `scope: '/denuncia'`, un solo registro por superficie). El spec nombraba sólo el segundo.
5. **La página sin conexión no usa `x-denuncia.marco` ni `publico.css`.** Sin red la hoja del bundle no llega (el worker precachea SÓLO `/denuncia/sin-conexion`, como exige el spec), así que la página es autocontenida: CSS en línea (style-src ya admite `'unsafe-inline'`), marca en texto + franja de siete colores, sin `<img>` del escudo (una imagen rota diría menos que ninguna), modo claro como la denuncia.
6. **Ubicación real de los tests que nombra el spec:** `ParidadDeLosDosCaminosDeDenunciaTest` y `AccesibilidadPublicaTest` viven en `tests/Feature/`, no en `tests/Feature/Publico/`. `ParidadDeMarcaDeLaDenunciaTest` (nuevo) sí va en `tests/Feature/Publico/` como dice el spec.
7. **Las rutas nuevas van en `routes/denuncia-pwa.php`**, cargado desde `bootstrap/app.php` como `routes/vecino.php`, y no en el bloque `/denuncia` de `routes/web.php`: ese archivo entra entero al grupo `web` (sesión + CSRF + Set-Cookie) y estas tres respuestas se guardan en el teléfono.
8. **El worker se registra tras `load`** (`registrarCuandoCargue()`), no al evaluar el bundle: `e2e/tests/publico-presupuesto.spec.ts` mide el LCP de `/denuncia` en 4G lenta y el worker no debe competir con el bundle.
9. **`PwaDelVecinoAcotadaTest` compara la lista blanca ORDENADA**: `RecursiveDirectoryIterator` no garantiza orden y con dos archivos el `toBe([...])` sería frágil.
10. **El enlace del lateral se llama «Ver en qué va mi aviso»**, no «Consultar mi aviso»: en la pantalla del folio ya existe un botón con ese nombre en `Confirmacion.tsx`, y dos enlaces con el mismo nombre accesible confunden al lector de pantalla.
11. **`e2e/tests/publico-comprobante.spec.ts:114`** buscaba el h1 viejo «Avisar a Seguridad Pública» (ya no existe: el h1 del Blade pasa a ser «Denuncia ciudadana», el de `Marco.tsx`). Se cambia por la navegación «Principal». El `<title>` de `sin-javascript.blade.php` NO cambia (lo cita el manual de usuario).
12. **`e2e/tests/publico-accesibilidad.spec.ts`**, caso «la denuncia sin JavaScript se completa sólo con el teclado»: asumía que el primer `Tab` cae en `#tipo`. Con la marca delante hay cinco enlaces antes del formulario: el caso tabula hasta `#tipo` (acotado, sin caer en nada oculto) y recién ahí afirma el orden.
13. **No existe forma de levantar un stack para un worktree** (ni `docker-compose.worktree.yml`, ni script en `tools/`, ni nota en `docs/`): `tools/dev/test-aislado.sh` sólo corre Pest/Pint/Vitest. La verificación en vivo (Tarea 9) la levanta el orquestador con `docker run` a mano, con base de datos y puerto propios, sin tocar el checkout principal. Las órdenes exactas están en esa tarea.
14. **«Instalar la app» sólo aparece en la superficie que optó**: `/vecino/denuncia` reexporta la MISMA página React (`resources/js/vecino/pages/Denuncia.tsx`), y el bundle del vecino no llama a `capturarInstalacion()` de este módulo, así que ahí el estado es siempre `nada`. El spec no lo preveía.

## Global Constraints

- Un solo `<h1>` y un solo `<main>` por página (`AccesibilidadPublicaTest`); encabezados sin saltos de nivel.
- Sin `<script>` en línea en ninguna vista (CSP con nonce, sin `'unsafe-inline'` en `script-src`). Ninguna vista Blade llama a `serviceWorker.register(` (`CandadosDelEcosistemaTest`).
- Colores sólo por tokens `--sp-*` (`bg-[var(--sp-…)]`), sin hex sueltos en clases. Tailwind 4 del bundle público (`resources/css/publico.css`), que debe escanear con `@source` todo Blade nuevo que use utilidades.
- Sin dependencias nuevas (`package.json` y `composer.json` no cambian).
- El worker NUNCA hace `cache.put` de una respuesta de red; precachea sólo `/denuncia/sin-conexion`; sólo intercepta navegaciones GET del propio origen dentro de `/denuncia`; borra sólo cachés con prefijo `denuncia-`.
- Manifiesto y worker no leen nada del request. Las tres rutas nuevas son públicas, sin sesión (sin grupo `web`), bajo `throttle:lectura-publica`.
- `HandleInertiaRequestsPublico` y sus props no cambian. `/denuncia`, `/denuncia/sin-javascript` y el POST siguen con `no-store, private`.
- Modo sólo claro en la página pública (`.sp-scope`, `color-scheme: light`): con `prefers-color-scheme: dark` se ve igual.
- Textos en español neutro con «tú» (nunca voseo). Código, nombres y commits en inglés sólo donde el repo ya lo hace; los mensajes de commit van en español, sin ninguna atribución a IA.
- Cada tarea termina con los checks del repo en verde (los que toque: Pest, Vitest, `node --test`, `tsc`, Pint, PHPStan) y un commit local. Nada de push.

## Cómo se corren los checks DESDE EL WORKTREE

`make test`/`make stan`/`make pint` prueban el checkout principal (`docker compose exec app`): **no usarlos**.

| Check | Comando (desde la raíz del worktree) | Dónde |
|---|---|---|
| Pest (un archivo) | `tools/dev/test-aislado.sh <nombre> tests/Feature/Publico/XTest.php` | **FUERA del sandbox de Claude Code** (`dangerouslyDisableSandbox: true`): necesita el socket de Docker y la red del compose. Sin `--parallel`. `<nombre>` es `[a-z0-9_]{1,32}` y da la base `sistema_def_<nombre>_test`: cada tarea usa el suyo (abajo). |
| Pest (filtro) | `tools/dev/test-aislado.sh <nombre> --filter='texto del it'` | ídem |
| Pint | `tools/dev/test-aislado.sh <nombre> --pint` (corre `pint --dirty`: **antes** de commitear, con los archivos aún sucios) | fuera del sandbox |
| PHPStan (nivel 8, sin baseline) | `docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v /home/cesar/Dev/seguridad-graneros-denuncia-pwa:/app -v /home/cesar/Dev/seguridad-graneros/vendor:/app/vendor:ro -w /app -e HOME=/tmp seguridad-graneros-app php -d memory_limit=1G ./vendor/bin/phpstan analyse --no-progress` (equivalente de `make stan`; el `vendor/` del principal en sólo lectura, igual que hace `test-aislado.sh`, porque `composer.lock` no cambia en esta rama) | fuera del sandbox |
| Vitest | `npx vitest run <ruta>` (o `tools/dev/test-aislado.sh js --js <ruta>`) | dentro del sandbox sirve |
| Worker en `node:vm` | `node --test tests/js/sw-de-la-denuncia.test.js` | dentro del sandbox sirve |
| Tipos | `npx tsc --noEmit` (los tipos generados no cambian: ninguna Data class se toca, así que `npm run types:check` no hace falta y `TiposGeneradosAlDiaTest` no se ve afectado) | dentro del sandbox sirve |
| Playwright | Tarea 9 (stack propio, `BASE_URL` y `E2E_CONTENEDOR`) | fuera del sandbox |

`node_modules/` no existe en el worktree: lo resuelve la Tarea 0. `vendor/` tampoco: `test-aislado.sh` monta el del principal en sólo lectura.

## Review Focus

Entradas que el spec implica y ningún caso suyo ejercitaba; cada una tiene ya su test en la tarea dueña:

1. **Un POST o una visita de Inertia (`X-Inertia`) dentro de `/denuncia` sin red**: el worker NO debe interceptarlos ni responderlos con la página sin conexión (un envío de denuncia no se «cae» a una página estática). → Tarea 3, `tests/js/sw-de-la-denuncia.test.js`.
2. **El manifiesto con el interruptor `denuncia-en-react` APAGADO** (lo que hay hoy en producción): tiene que existir igual, y enlazarse desde el Blade. → Tarea 4 y Tarea 6.
3. **`/vecino/denuncia` reexporta la misma página React**: no debe ofrecer «Instalar la app» de la denuncia ni registrar su worker. → Tarea 7 (`InstalarLaApp.test.tsx`, «sin captura») y Tarea 5 (candado sobre `resources/js/vecino/app.tsx`).
4. **La pantalla del folio sin JavaScript** (sesión con `folio`): un solo h1 («Aviso recibido»), el 133 después, un solo `<main>`. → Tarea 2, `ParidadDeMarcaDeLaDenunciaTest`.
5. **195 px (zoom 200 %) y 320 px**: la grilla de dos columnas no puede forzar scroll horizontal ni el lateral pegajoso tapar el foco. → Tarea 9 (E2E, además de los casos ya existentes de 195 px).

## Orden y paralelismo

| Tarea | Tier | Depende de | Archivos que toca (para no pisarse) |
|---|---|---|---|
| 0 Preparar el worktree | integración | — | ninguno (instala `node_modules`) |
| 1 `Marco.tsx` en dos columnas | transcripción | 0 | `resources/js/publico/components/denuncia/Marco.tsx`, `Marco.test.tsx`, `resources/js/publico/pages/Denuncia.tsx` |
| 2 `x-denuncia.marco` (Blade) + paridad | integración | 1 (los textos del lateral) | `resources/views/components/denuncia/marco.blade.php`, `resources/views/denuncia/sin-javascript.blade.php`, `resources/views/publico.blade.php`, `resources/css/publico.css`, `tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php`, `tests/Feature/AccesibilidadPublicaTest.php` |
| 3 `resources/denuncia/sw.js` + test en `node:vm` | transcripción | 0 | `resources/denuncia/sw.js`, `tests/js/sw-de-la-denuncia.test.js` |
| 4 Rutas, controlador, manifiesto y página sin conexión | integración | 3 | `routes/denuncia-pwa.php`, `bootstrap/app.php`, `app/Http/Controllers/DenunciaPwaController.php`, `resources/views/denuncia/sin-conexion.blade.php`, `app/Support/Csp/PoliticaBase.php` (comentario), `tests/Feature/Publico/PwaDeLaDenunciaTest.php`, `tests/Feature/InertiaVaSoloDondeCorrespondeTest.php` |
| 5 Registro del worker desde el bundle + candados | transcripción | 3 | `resources/js/publico/lib/registro-del-worker.ts`, `registro-del-worker.test.ts`, `resources/js/publico/app.tsx`, `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php`, `tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php` |
| 6 `<link rel="manifest">` en las dos vistas | transcripción | 2 y 4 | `resources/views/publico.blade.php`, `resources/views/denuncia/sin-javascript.blade.php`, `tests/Feature/Publico/ManifiestoDeLaDenunciaEnlazadoTest.php` |
| 7 «Instalar la app» (React) | transcripción | 1 y 5 | `resources/js/publico/lib/instalacion.ts`, `instalacion.test.ts`, `resources/js/publico/lib/useInstalacion.ts`, `resources/js/publico/components/denuncia/InstalarLaApp.tsx`, `InstalarLaApp.test.tsx`, `resources/js/publico/pages/Denuncia.tsx`, `resources/js/publico/app.tsx` |
| 8 CLAUDE.md y CHANGELOG | transcripción | 1–7 (sólo texto) | `CLAUDE.md`, `CHANGELOG.md` |
| 9 E2E nuevo + verificación en vivo (orquestador) | integración | 1–8 | `e2e/tests/publico-denuncia-pwa.spec.ts`, `e2e/tests/publico-accesibilidad.spec.ts`, `e2e/tests/publico-comprobante.spec.ts` |
| 10 Suite completa, Pint, PHPStan, tsc | integración | 1–9 | ninguno (sólo corre y, si hace falta, el número del README) |

En paralelo sin pisarse: **{1, 3}** primero; después **{2, 4, 5}** (2 depende de 1; 4 y 5 de 3); después **{6, 7}**; después 8; después 9 y 10 en serie. Nombres para `test-aislado.sh`: `pwa_t0`, `pwa_t2`, `pwa_t4`, `pwa_t5`, `pwa_t6`, `pwa_t10`.

---

### Task 0: Preparar el worktree [integración]

**Files:** ninguno del repo (crea `node_modules/`, `e2e/node_modules/`, `.env` vacío; los tres están en `.gitignore`).

- [ ] **Step 1: Confirmar rama y limpieza**

Run: `git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa branch --show-current`
Expected: `feature/denuncia-responsiva-pwa`

Run: `git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa status --short`
Expected: vacío.

- [ ] **Step 2: Instalar dependencias de Node (raíz y e2e)**

Fuera del sandbox (el `postinstall` de `ffmpeg-static` baja un binario de GitHub):

Run: `npm --prefix /home/cesar/Dev/seguridad-graneros-denuncia-pwa ci --no-audit --no-fund`
Run: `npm --prefix /home/cesar/Dev/seguridad-graneros-denuncia-pwa/e2e ci --no-audit --no-fund`

Si hay que hacerlo dentro del sandbox: agregar `--ignore-scripts` a los dos (Vitest, tsc y Playwright no necesitan ningún `postinstall`; esbuild toma su binario de `optionalDependencies`). Los navegadores de Playwright ya están en `~/.cache/ms-playwright` (los instaló el checkout principal, mismo usuario).

- [ ] **Step 3: Línea base en verde**

Run: `npx --prefix /home/cesar/Dev/seguridad-graneros-denuncia-pwa tsc --noEmit -p /home/cesar/Dev/seguridad-graneros-denuncia-pwa/tsconfig.json`
Expected: sin salida (exit 0).

Run: `npx --prefix /home/cesar/Dev/seguridad-graneros-denuncia-pwa vitest run --root /home/cesar/Dev/seguridad-graneros-denuncia-pwa resources/js/publico/components/denuncia/Marco.test.tsx`
Expected: 4 tests PASS.

Run (fuera del sandbox): `/home/cesar/Dev/seguridad-graneros-denuncia-pwa/tools/dev/test-aislado.sh pwa_t0 tests/Feature/Publico/DenunciaEnReactTest.php`
Expected: 6 tests PASS. (Si dice «No corre seguridad-graneros-app-mariadb», el stack del principal está abajo: avisar al orquestador, no levantarlo desde acá.)

No hay nada que commitear.

---

### Task 1: `Marco.tsx` en dos columnas con lateral [transcripción]

**Files:**
- Modify: `resources/js/publico/components/denuncia/Marco.tsx` (reemplazo completo)
- Modify: `resources/js/publico/components/denuncia/Marco.test.tsx` (reemplazo completo)
- Modify: `resources/js/publico/pages/Denuncia.tsx:28` (una prop más)

**Interfaces:**
- Produces: `Marco({ urlSitio, urlIngreso, urlConsulta, confirmacion?, lateral?, children })`. `urlConsulta: string` es nueva y obligatoria; `lateral?: ReactNode` se pinta al final del `<aside aria-label="Información de la denuncia">`. Los textos del lateral («Cómo funciona», «¿Ya tienes un folio?», «Ver en qué va mi aviso») y las clases de la grilla son los que copia la Tarea 2 al Blade: no cambiarlos sin cambiar los dos.

- [ ] **Step 1: Escribir el test que falla**

Reemplazar `resources/js/publico/components/denuncia/Marco.test.tsx` entero por:

```tsx
/**
 * El marco de /denuncia: cabecera, aviso de emergencia y, desde el spec
 * 2026-10-03, la grilla de dos columnas con el lateral.
 *
 * Lo que se afirma son las clases que dan la forma: la cabecera tiene que
 * verse como la de la portada Blade (`components/sitio/cabecera.blade.php`,
 * `.nav__links` con `justify-content: flex-end` y `.btn` en 600), el ícono
 * del aviso del 133 tiene que llenar su círculo, y en escritorio el cuerpo
 * es una grilla `lg:grid-cols-[minmax(0,1fr)_20rem]` con el lateral a la
 * derecha. El resultado visual se mira en el navegador; esto evita que vuelva
 * a divergir sin que nadie lo note. `x-denuncia.marco` (Blade) copia estas
 * mismas clases: ParidadDeMarcaDeLaDenunciaTest las cruza.
 */
import { render, screen, within } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { Marco } from './Marco';

function montar(confirmacion = false) {
    return render(
        <Marco urlSitio="/" urlIngreso="/ingresar" urlConsulta="/consultar" confirmacion={confirmacion}>
            <p>contenido</p>
        </Marco>,
    );
}

const clasesDe = (el: Element) => (el.getAttribute('class') ?? '').split(/\s+/);

describe('la cabecera de /denuncia se ve como la de la portada', () => {
    it('los dos botones van alineados a la derecha, en negrita y con alto táctil', () => {
        montar();

        const nav = screen.getByRole('navigation', { name: 'Principal' });
        expect(clasesDe(nav)).toContain('justify-end');

        for (const nombre of ['Denunciar', 'Acceso funcionarios']) {
            // Acotado a la barra: `getByRole` con nombre sobre todo el marco calculaba en
            // jsdom el estilo y el nombre de cada enlace de la página, y con dos suites a
            // la vez esta prueba pasaba el plazo de 5 s.
            const clases = clasesDe(within(nav).getByRole('link', { name: nombre }));
            expect(clases).toContain('font-semibold');
            expect(clases).toContain('min-h-11');
            // `flex-1` los estiraba a media pantalla cada uno en el teléfono;
            // en la portada miden lo que su texto.
            expect(clases).not.toContain('flex-1');
        }
    });
});

describe('el aviso de emergencia', () => {
    it('el ícono del teléfono llena el círculo de 48 px, no queda diminuto', () => {
        const { container } = montar();

        const circulo = container.querySelector('aside span.size-12');
        const icono = circulo?.querySelector('svg');
        expect(icono).not.toBeNull();
        expect(clasesDe(icono!)).toContain('size-6');
    });

    it('existe una sola vez y, en el teléfono, va antes del formulario', () => {
        const { container } = montar();

        const avisos = container.querySelectorAll('a[href="tel:133"]');
        expect(avisos).toHaveLength(1);

        // Orden del DOM = orden del teléfono: el 133 antes del <main> del formulario.
        const main = container.querySelector('main')!;
        expect(avisos[0].compareDocumentPosition(main) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();

        // En escritorio lo mueve la grilla a la columna derecha, primera fila.
        const celda = avisos[0].closest('[role="note"]')!.parentElement!;
        expect(clasesDe(celda)).toContain('lg:col-start-2');
        expect(clasesDe(celda)).toContain('lg:row-start-1');
    });
});

describe('escritorio en dos columnas', () => {
    it('el cuerpo es una grilla y el lateral queda a la derecha, pegajoso', () => {
        montar();

        const lateral = screen.getByRole('complementary', { name: 'Información de la denuncia' });
        for (const clase of ['lg:col-start-2', 'lg:row-start-2', 'lg:sticky', 'lg:top-20', 'lg:self-start']) {
            expect(clasesDe(lateral)).toContain(clase);
        }

        const grilla = lateral.parentElement!;
        for (const clase of ['lg:grid', 'lg:grid-cols-[minmax(0,1fr)_20rem]', 'max-w-6xl']) {
            expect(clasesDe(grilla)).toContain(clase);
        }
    });

    it('ningún contenedor conserva el ancho de teléfono', () => {
        const { container } = montar();

        expect(container.querySelector('.max-w-2xl')).toBeNull();
        expect(container.querySelectorAll('.max-w-6xl').length).toBeGreaterThanOrEqual(4);
    });

    it('el lateral trae cómo funciona, la consulta del folio y lo que la página agregue', () => {
        render(
            <Marco urlSitio="/" urlIngreso="/ingresar" urlConsulta="/consultar" lateral={<p>extra del lateral</p>}>
                <p>contenido</p>
            </Marco>,
        );

        const lateral = screen.getByRole('complementary', { name: 'Información de la denuncia' });
        expect(within(lateral).getByRole('heading', { name: 'Cómo funciona', level: 2 })).not.toBeNull();
        expect(within(lateral).getAllByRole('listitem')).toHaveLength(3);
        expect(within(lateral).getByRole('heading', { name: '¿Ya tienes un folio?', level: 2 })).not.toBeNull();
        expect(within(lateral).getByRole('link', { name: 'Ver en qué va mi aviso' }).getAttribute('href')).toBe('/consultar');
        expect(within(lateral).getByText('extra del lateral')).not.toBeNull();
    });

    it('en la pantalla del folio el contenido va primero y ocupa las dos filas', () => {
        const { container } = montar(true);

        const main = container.querySelector('main')!;
        expect(clasesDe(main)).toContain('lg:row-span-2');

        const aviso = container.querySelector('a[href="tel:133"]')!;
        expect(main.compareDocumentPosition(aviso) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();
        expect(container.querySelector('#denuncia')).toBeNull();
    });
});

describe('el botón «Denunciar» de la barra siempre lleva a un formulario', () => {
    it('en la pantalla del folio no apunta a un ancla que no existe', () => {
        montar(true);

        const href = screen.getByRole('link', { name: 'Denunciar' }).getAttribute('href') ?? '';
        // Sin el Hero no hay `id="denuncia"`: un fragmento no llevaría a ningún lado.
        expect(href.startsWith('#')).toBe(false);
        expect(href).toBe('/denuncia');
    });

    it('con el formulario a la vista sigue saltando al ancla que sí existe', () => {
        montar();

        const href = screen.getByRole('link', { name: 'Denunciar' }).getAttribute('href') ?? '';
        expect(href).toBe('#denuncia');
        expect(document.querySelector(href)).not.toBeNull();
    });
});
```

- [ ] **Step 2: Correrlo y verlo fallar**

Run: `npx vitest run resources/js/publico/components/denuncia/Marco.test.tsx`
Expected: FAIL (TS no acepta `urlConsulta`/`lateral`; «Unable to find role complementary»; `.max-w-2xl` existe).

- [ ] **Step 3: Escribir `Marco.tsx`**

Reemplazar `resources/js/publico/components/denuncia/Marco.tsx` entero por:

```tsx
import type { ReactNode } from 'react';
import { IconoTelefono } from './iconos';

/*
 * Escritorio en dos columnas (spec 2026-10-03 §2): el cuerpo es una grilla
 * `lg:grid-cols-[minmax(0,1fr)_20rem]`. A la izquierda el Hero y el
 * formulario; a la derecha el aviso del 133 y el lateral (cómo funciona,
 * consulta del folio y lo que la página agregue por `lateral`). Bajo 1024 px
 * no hay columna: todo se apila en el orden del DOM, y ese orden es el del
 * teléfono -Hero, aviso 133, formulario, lateral-. El aviso existe UNA sola
 * vez: en escritorio lo mueve la grilla (`lg:col-start-2 lg:row-start-1`),
 * no una segunda copia.
 *
 * `x-denuncia.marco` (resources/views/components/denuncia/marco.blade.php)
 * es el espejo Blade de este archivo para el camino sin JavaScript:
 * ParidadDeMarcaDeLaDenunciaTest cobra que los textos institucionales y las
 * clases de la grilla sigan siendo los mismos en los dos.
 */
export function Marco({
    urlSitio,
    urlIngreso,
    urlConsulta,
    confirmacion = false,
    lateral = null,
    children,
}: {
    urlSitio: string;
    urlIngreso: string;
    /** La consulta del folio («¿Ya tienes un folio?», en el lateral). */
    urlConsulta: string;
    /**
     * Pantalla del folio: sin el Hero del formulario («Cuando envíes, te
     * damos un folio…», ya enviado) y con el aviso del 133 DESPUÉS de la
     * confirmación, para que «Aviso recibido» sea lo primero que se ve.
     */
    confirmacion?: boolean;
    /** Lo que la página suma al final del lateral (p. ej. «Instalar la app»). */
    lateral?: ReactNode;
    children: ReactNode;
}) {
    return (
        <div className="sp-scope flex min-h-dvh flex-col bg-[var(--sp-bg)] text-[var(--sp-tinta)]">
            <GobBar urlSitio={urlSitio} />
            <FranjaChile />
            <NavSistema urlIngreso={urlIngreso} confirmacion={confirmacion} />
            <div className="flex-1">
                <div className="mx-auto w-full max-w-6xl px-4 py-6 sm:py-9 lg:grid lg:grid-cols-[minmax(0,1fr)_20rem] lg:gap-x-8 lg:gap-y-6">
                    {confirmacion ? <main className="lg:col-start-1 lg:row-start-1 lg:row-span-2">{children}</main> : <Hero />}
                    <div className="mt-5 lg:col-start-2 lg:row-start-1 lg:mt-0">
                        <EmergenciaBanner />
                    </div>
                    {confirmacion ? null : <main className="mt-5 lg:col-start-1 lg:row-start-2 lg:mt-0">{children}</main>}
                    <Lateral urlConsulta={urlConsulta} extra={lateral} />
                </div>
            </div>
            <PieInstitucional />
        </div>
    );
}

function GobBar({ urlSitio }: { urlSitio: string }) {
    return (
        <div className="bg-[var(--sp-gob)] text-[var(--sp-gob-tinta)]">
            <div className="mx-auto flex w-full max-w-6xl flex-wrap items-center gap-x-2 px-4 text-[12.5px] leading-none">
                <a href={urlSitio} className="inline-flex min-h-11 items-center gap-2 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-gob-tinta)]">
                    <img src="/vendor/muni-ui/logo-graneros.png" alt="Escudo de Graneros" width={22} height={22} className="size-[22px] shrink-0 object-contain" />
                    <span className="font-medium">Municipalidad de Graneros</span>
                </a>
                <span aria-hidden="true" className="opacity-50">/</span>
                <span className="opacity-90">Seguridad Pública</span>
                <span className="flex-1" />
                <a
                    href={urlSitio}
                    className="hidden min-h-11 items-center opacity-90 underline-offset-2 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-gob-tinta)] min-[560px]:inline-flex"
                >
                    Ir al sitio municipal ↗
                </a>
            </div>
        </div>
    );
}

/** Franja de siete colores del Estado de Chile. Séptimos exactos, orden oficial. */
function FranjaChile() {
    return (
        <div aria-hidden="true" className="flex h-[5px] w-full">
            <span className="flex-1 bg-[var(--sp-fr1)]" />
            <span className="flex-1 bg-[var(--sp-fr2)]" />
            <span className="flex-1 bg-[var(--sp-fr3)]" />
            <span className="flex-1 bg-[var(--sp-fr4)]" />
            <span className="flex-1 bg-[var(--sp-fr5)]" />
            <span className="flex-1 bg-[var(--sp-fr6)]" />
            <span className="flex-1 bg-[var(--sp-fr7)]" />
        </div>
    );
}

/*
 * `flex-wrap` en la barra, el menú y el aviso de emergencia: con zoom al 200 %
 * en un teléfono (195 px CSS) no caben en una fila y sin envolver obligaban a
 * scroll horizontal (WCAG 1.4.10). Nada se oculta: sólo bajan de línea.
 *
 * La cabecera copia la de la portada Blade (`components/sitio/cabecera.blade.php`):
 * los botones miden lo que su texto, van a la derecha y en negrita; aquí
 * además con 44 px de alto táctil.
 */
function NavSistema({ urlIngreso, confirmacion }: { urlIngreso: string; confirmacion: boolean }) {
    return (
        <header className="sticky top-0 z-20 border-b border-[var(--sp-linea)] bg-[var(--sp-sup)]">
            <div className="mx-auto flex w-full max-w-6xl flex-wrap items-center justify-between gap-x-3 gap-y-2 px-4 py-2.5">
                <div className="flex items-center gap-2.5">
                    <img src="/vendor/muni-ui/logo-graneros.png" alt="" width={38} height={38} className="size-[30px] shrink-0 object-contain min-[560px]:size-[38px]" />
                    <span className="flex flex-col leading-tight">
                        <b className="text-[var(--sp-tinta)]">Seguridad Pública</b>
                        <small className="hidden text-xs text-[var(--sp-gris)] min-[560px]:block">Ilustre Municipalidad de Graneros</small>
                    </span>
                </div>
                <nav aria-label="Principal" className="flex w-full flex-wrap justify-end gap-2 min-[560px]:w-auto">
                    <a
                        // En la pantalla del folio no hay Hero, o sea no hay
                        // `id="denuncia"`: se va al formulario (mismo camino que
                        // el «Denunciar» de la cabecera Blade) y sale uno nuevo.
                        href={confirmacion ? '/denuncia' : '#denuncia'}
                        className="inline-flex min-h-11 items-center justify-center rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 text-sm font-semibold text-[var(--sp-acc-d)] transition-colors duration-150 hover:bg-[var(--sp-acc-l)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
                    >
                        Denunciar
                    </a>
                    <a
                        href={urlIngreso}
                        className="inline-flex min-h-11 items-center justify-center rounded-lg border border-transparent bg-[var(--sp-acc)] px-4 text-sm font-semibold text-[var(--sp-sup)] transition-colors duration-150 hover:bg-[var(--sp-acc-d)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
                    >
                        Acceso funcionarios
                    </a>
                </nav>
            </div>
        </header>
    );
}

function Hero() {
    return (
        <header id="denuncia" className="lg:col-start-1 lg:row-start-1">
            <p className="text-sm font-medium text-[var(--sp-acc-d)]">Dirección de Seguridad Pública</p>
            <h1 className="mt-1 text-3xl font-semibold text-balance text-[var(--sp-tinta)]">Denuncia ciudadana</h1>
            <p className="mt-2 max-w-prose text-pretty leading-relaxed text-[var(--sp-gris)]">
                Cuéntanos qué pasó en tu barrio y lo registramos de inmediato en el sistema de despacho
                municipal. Cuando envíes, te damos un folio para seguir tu caso.
            </p>
        </header>
    );
}

function EmergenciaBanner() {
    return (
        <aside role="note" className="flex flex-wrap items-center gap-4 rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
            <span aria-hidden="true" className="grid size-12 shrink-0 place-items-center rounded-full border-2 border-[var(--sp-err)] text-[var(--sp-err)]">
                <IconoTelefono className="size-6" />
            </span>
            <div className="min-w-32 flex-1">
                <p className="font-semibold text-[var(--sp-tinta)]">¿Es una emergencia ocurriendo ahora?</p>
                <p className="mt-0.5 text-sm text-[var(--sp-gris)]">Este formulario no es para urgencias. Llama directo.</p>
            </div>
            <a
                href="tel:133"
                className="inline-flex min-h-11 shrink-0 items-center justify-center gap-1.5 rounded-lg bg-[var(--sp-err)] px-4 py-2 font-semibold text-[var(--sp-sup)] transition-[filter] duration-150 hover:brightness-95 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]"
            >
                <IconoTelefono />
                133
            </a>
        </aside>
    );
}

/*
 * La columna derecha en escritorio; en el teléfono, lo que viene después del
 * formulario. Pegajosa bajo la cabecera (`top-20` = 80 px: la cabecera mide
 * ~60) y `self-start` para que la grilla no la estire a la altura del
 * formulario (sin eso `sticky` no tiene dónde deslizar).
 */
function Lateral({ urlConsulta, extra }: { urlConsulta: string; extra: ReactNode }) {
    return (
        <aside
            aria-label="Información de la denuncia"
            className="mt-8 flex flex-col gap-4 lg:sticky lg:top-20 lg:col-start-2 lg:row-start-2 lg:mt-0 lg:self-start"
        >
            <section aria-labelledby="denuncia-como-funciona" className="rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
                <h2 id="denuncia-como-funciona" className="font-semibold text-[var(--sp-tinta)]">Cómo funciona</h2>
                <ol className="mt-3 flex flex-col gap-3">
                    <Paso numero={1} titulo="Cuentas qué pasó" detalle="Qué viste, dónde y cuándo. Con fotos si las tienes." />
                    <Paso numero={2} titulo="Recibes un folio" detalle="Al instante, para seguir tu aviso." />
                    <Paso numero={3} titulo="La central lo despacha" detalle="Un funcionario lo revisa y, si corresponde, manda una patrulla." />
                </ol>
            </section>
            <section aria-labelledby="denuncia-ya-tienes-folio" className="rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
                <h2 id="denuncia-ya-tienes-folio" className="font-semibold text-[var(--sp-tinta)]">¿Ya tienes un folio?</h2>
                <p className="mt-1 text-sm text-[var(--sp-gris)]">Con el folio y tu RUT puedes ver en qué va tu aviso.</p>
                <a
                    href={urlConsulta}
                    className="mt-3 inline-flex min-h-11 w-full items-center justify-center rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 text-sm font-semibold text-[var(--sp-acc-d)] transition-colors duration-150 hover:bg-[var(--sp-acc-l)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
                >
                    Ver en qué va mi aviso
                </a>
            </section>
            {extra}
        </aside>
    );
}

function Paso({ numero, titulo, detalle }: { numero: number; titulo: string; detalle: string }) {
    return (
        <li className="flex items-start gap-3">
            <span aria-hidden="true" className="mt-0.5 grid size-6 shrink-0 place-items-center rounded-full bg-[var(--sp-acc)] text-xs font-semibold text-[var(--sp-sup)]">
                {numero}
            </span>
            <span className="min-w-0">
                <span className="block font-medium text-[var(--sp-tinta)]">{titulo}</span>
                <span className="block text-sm text-[var(--sp-gris)]">{detalle}</span>
            </span>
        </li>
    );
}

function PieInstitucional() {
    return (
        <footer className="mt-10 border-t border-[var(--sp-linea)] bg-[var(--sp-sup)]">
            <div className="mx-auto w-full max-w-6xl px-4 py-6">
                <p className="text-sm font-medium text-[var(--sp-tinta)]">Dirección de Seguridad Pública · Ilustre Municipalidad de Graneros</p>
                <p className="mt-2 text-xs leading-relaxed text-[var(--sp-gris)]">
                    Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 21.719
                    sobre protección de datos personales. Puedes pedir acceder a ellos o rectificarlos ante
                    la Municipalidad de Graneros.
                </p>
            </div>
        </footer>
    );
}
```

- [ ] **Step 4: Pasar `urlConsulta` desde la página**

En `resources/js/publico/pages/Denuncia.tsx`, reemplazar la línea

```tsx
        <Marco urlSitio={formulario.urlSitio} urlIngreso={formulario.urlIngreso} confirmacion={recibida !== null}>
```

por

```tsx
        <Marco urlSitio={formulario.urlSitio} urlIngreso={formulario.urlIngreso} urlConsulta={formulario.urlConsulta} confirmacion={recibida !== null}>
```

- [ ] **Step 5: Verde**

Run: `npx vitest run resources/js/publico`
Expected: todo PASS (incluye `Denuncia.test.tsx`, `Confirmacion.test.tsx`, `Formulario.test.tsx`).

Run: `npx tsc --noEmit`
Expected: exit 0.

- [ ] **Step 6: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add resources/js/publico/components/denuncia/Marco.tsx resources/js/publico/components/denuncia/Marco.test.tsx resources/js/publico/pages/Denuncia.tsx
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "Denuncia en dos columnas en escritorio con lateral de ayuda

En escritorio la pantalla React seguía siendo una columna de teléfono
(max-w-2xl). El marco pasa a una grilla de dos columnas desde 1024 px con el
aviso del 133 y un lateral (cómo funciona, consulta del folio) a la derecha;
en el teléfono se apila en el mismo orden de siempre, sin duplicar el 133."
```

---

### Task 2: `x-denuncia.marco` para el camino sin JavaScript + candado de paridad [integración]

**Files:**
- Create: `resources/views/components/denuncia/marco.blade.php`
- Modify: `resources/views/denuncia/sin-javascript.blade.php` (reemplazo completo)
- Modify: `resources/views/publico.blade.php:49-75` (el `<noscript>`)
- Modify: `resources/css/publico.css:18-24` y final (`@source` + `scroll-margin-top`)
- Create: `tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php`
- Modify: `tests/Feature/AccesibilidadPublicaTest.php:175-179` (el `it` del emoji)

**Interfaces:**
- Consumes: los textos y clases de `Marco.tsx` (Tarea 1).
- Produces: componente anónimo `<x-denuncia.marco :url-sitio :url-ingreso :url-consulta :confirmacion="false">{{ $slot }}<x-slot:lateral>…</x-slot:lateral></x-denuncia.marco>` con un único `<main>` adentro. La Tarea 6 agrega `<link rel="manifest">` a estas dos vistas: no agregarlo acá.

- [ ] **Step 1: Escribir el test que falla**

Crear `tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

/**
 * La marca de Graneros va en LOS DOS caminos de la denuncia (spec 2026-10-03
 * §1): `Marco.tsx` (React) y `x-denuncia.marco` (Blade: lo que sirve /denuncia
 * con el interruptor apagado, /denuncia/sin-javascript y el <noscript> de la
 * pantalla React). Si alguien cambia un texto institucional o la grilla en uno
 * solo, esto falla.
 *
 * Se mira el .tsx como texto y el Blade ya dibujado: lo que importa es lo que
 * llega al navegador por cada camino.
 */
uses(RefreshDatabase::class);

/** Lo que identifica a la Municipalidad y a la pantalla, tal como aparece en los dos marcos. */
const TEXTOS_DE_LA_MARCA = [
    'Municipalidad de Graneros',
    'Seguridad Pública',
    'Ilustre Municipalidad de Graneros',
    'Dirección de Seguridad Pública · Ilustre Municipalidad de Graneros',
    'Ley 21.719',
    'href="tel:133"',
    '/vendor/muni-ui/logo-graneros.png',
    'Escudo de Graneros',
    'Ir al sitio municipal',
    'Acceso funcionarios',
    '¿Es una emergencia ocurriendo ahora?',
    'Cómo funciona',
    '¿Ya tienes un folio?',
    'Ver en qué va mi aviso',
    'Información de la denuncia',
];

/** Las clases que dan la forma de escritorio, idénticas en Marco.tsx y en el Blade. */
const CLASES_DE_LA_GRILLA = [
    'max-w-6xl',
    'lg:grid-cols-[minmax(0,1fr)_20rem]',
    'lg:sticky lg:top-20 lg:col-start-2 lg:row-start-2',
    'lg:col-start-2 lg:row-start-1',
];

function marcoReact(): string
{
    return (string) file_get_contents(resource_path('js/publico/components/denuncia/Marco.tsx'));
}

dataset('caminos blade', [
    '/denuncia con el interruptor apagado' => ['/denuncia', false],
    '/denuncia/sin-javascript' => ['/denuncia/sin-javascript', false],
    'el <noscript> de /denuncia encendida' => ['/denuncia', true],
]);

it('lleva los textos institucionales de Marco.tsx', function (string $ruta, bool $encendida) {
    $encendida ? Feature::activate('denuncia-en-react') : Feature::deactivate('denuncia-en-react');

    $html = (string) $this->get($ruta)->assertOk()->getContent();
    $marco = marcoReact();

    // `toContain` de Pest es variádico: un segundo argumento es otra aguja, no
    // un mensaje. Por eso `str_contains` + `toBeTrue($mensaje)`.
    foreach (TEXTOS_DE_LA_MARCA as $texto) {
        expect(str_contains($marco, $texto))->toBeTrue("Marco.tsx perdió «{$texto}»: actualizar también el Blade y esta lista");
        expect(str_contains($html, $texto))->toBeTrue("«{$ruta}» no lleva «{$texto}»: la marca del Blade dejó de ser la de React");
    }
})->with('caminos blade');

it('tiene la grilla de dos columnas y ya no la columna de teléfono ni el emoji', function (string $ruta, bool $encendida) {
    $encendida ? Feature::activate('denuncia-en-react') : Feature::deactivate('denuncia-en-react');

    $html = (string) $this->get($ruta)->assertOk()->getContent();
    $marco = marcoReact();

    foreach (CLASES_DE_LA_GRILLA as $clases) {
        expect(str_contains($marco, $clases))->toBeTrue("Marco.tsx perdió «{$clases}»");
        expect(str_contains($html, $clases))->toBeTrue("«{$ruta}» no lleva «{$clases}»: el Blade no tiene la grilla de escritorio");
    }

    expect(str_contains($html, 'max-w-md'))->toBeFalse("«{$ruta}» conserva la columna de teléfono (max-w-md)");
    expect(str_contains($html, 'max-w-2xl'))->toBeFalse("«{$ruta}» conserva el ancho viejo (max-w-2xl)");
    expect(str_contains($html, '🛡️'))->toBeFalse("«{$ruta}» conserva el emoji en vez del escudo");
})->with('caminos blade');

it('el aviso del 133 existe una sola vez y va antes del formulario', function (string $ruta, bool $encendida) {
    $encendida ? Feature::activate('denuncia-en-react') : Feature::deactivate('denuncia-en-react');

    $html = (string) $this->get($ruta)->assertOk()->getContent();

    // Sin tipos sembrados no hay enlaces de desvío (149/1455): el único tel: es el 133.
    expect(substr_count($html, 'href="tel:133"'))->toBe(1, "«{$ruta}» duplica (o pierde) el aviso del 133");
    expect((int) strpos($html, 'href="tel:133"'))->toBeLessThan((int) strpos($html, '<form'), "«{$ruta}»: en el teléfono el 133 tiene que ir antes del formulario");
    expect(preg_match_all('/<main[\s>]/i', $html))->toBe(1, "«{$ruta}» no tiene exactamente un <main>");
})->with('caminos blade');

it('la pantalla del folio sin JavaScript tiene un solo h1, «Aviso recibido», y el 133 después', function () {
    Feature::deactivate('denuncia-en-react');

    $html = (string) $this->withSession(['folio' => '2026-000123', 'mensaje' => 'Recibimos tu aviso.'])
        ->get('/denuncia/sin-javascript')
        ->assertOk()
        ->getContent();

    expect(preg_match_all('/<h1[\s>]/i', $html))->toBe(1);
    expect($html)->toMatch('/<h1[^>]*>\s*Aviso recibido\s*<\/h1>/');
    expect((int) strpos($html, 'Aviso recibido'))->toBeLessThan((int) strpos($html, 'href="tel:133"'));
    expect(str_contains($html, 'Cuando envíes, te damos un folio'))->toBeFalse('la pantalla del folio conserva el Hero del formulario');
    expect(preg_match_all('/<main[\s>]/i', $html))->toBe(1);
});
```

En `tests/Feature/AccesibilidadPublicaTest.php`, reemplazar

```php
it('los emojis decorativos del camino sin JavaScript no se leen', function () {
    $html = (string) $this->get('/denuncia/sin-javascript')->assertOk()->getContent();

    expect($html)->toMatch('/<p[^>]*aria-hidden="true"[^>]*>\s*🛡️/u');
});
```

por

```php
it('el camino sin JavaScript lleva el escudo de Graneros con texto alternativo, ya no un emoji', function () {
    // Desde el spec 2026-10-03 la marca es la misma que en React: el escudo
    // real, con `alt`, en vez de un emoji que había que esconder.
    $html = (string) $this->get('/denuncia/sin-javascript')->assertOk()->getContent();

    expect($html)->toContain('<img src="/vendor/muni-ui/logo-graneros.png" alt="Escudo de Graneros"');
    expect(str_contains($html, '🛡️'))->toBeFalse('volvió el emoji del escudo al camino sin JavaScript');
});
```

- [ ] **Step 2: Correrlos y verlos fallar**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t2 tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/AccesibilidadPublicaTest.php`
Expected: FAIL en los cuatro `it` nuevos de paridad y en el del escudo; el resto de `AccesibilidadPublicaTest` PASS.

- [ ] **Step 3: Crear el componente Blade**

Crear `resources/views/components/denuncia/marco.blade.php`:

```blade
{{--
    Marco de la denuncia para el camino SIN JavaScript: espejo fiel de
    resources/js/publico/components/denuncia/Marco.tsx (spec 2026-10-03 §1).
    Mismos textos, mismos tokens --sp-* y la misma grilla de dos columnas en
    escritorio. Lo usan `denuncia/sin-javascript.blade.php` (lo que sirve
    /denuncia con `denuncia-en-react` apagada) y el <noscript> de
    `publico.blade.php`. ParidadDeMarcaDeLaDenunciaTest falla si uno de los
    dos marcos cambia un texto institucional o una clase de la grilla sin el
    otro.

    Un solo <main> (el de acá) y un solo <h1> por página: el Hero cuando hay
    formulario; con `confirmacion`, el h1 lo pone el contenido («Aviso
    recibido»). El aviso del 133 existe UNA vez y en el teléfono va antes del
    formulario; en escritorio lo mueve la grilla a la columna derecha.

    Las clases viven acá y en Marco.tsx, y publico.css escanea este archivo
    (@source): sin eso Tailwind no las generaría para el Blade. Sin ningún
    <script>: este marco también sirve con el JavaScript apagado.
--}}
@props([
    'urlSitio',
    'urlIngreso',
    'urlConsulta',
    'confirmacion' => false,
])
<div class="sp-scope flex min-h-dvh flex-col bg-[var(--sp-bg)] text-[var(--sp-tinta)]">
    <div class="bg-[var(--sp-gob)] text-[var(--sp-gob-tinta)]">
        <div class="mx-auto flex w-full max-w-6xl flex-wrap items-center gap-x-2 px-4 text-[12.5px] leading-none">
            <a href="{{ $urlSitio }}" class="inline-flex min-h-11 items-center gap-2 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-gob-tinta)]">
                <img src="/vendor/muni-ui/logo-graneros.png" alt="Escudo de Graneros" width="22" height="22" class="size-[22px] shrink-0 object-contain">
                <span class="font-medium">Municipalidad de Graneros</span>
            </a>
            <span aria-hidden="true" class="opacity-50">/</span>
            <span class="opacity-90">Seguridad Pública</span>
            <span class="flex-1"></span>
            <a href="{{ $urlSitio }}" class="hidden min-h-11 items-center opacity-90 underline-offset-2 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-gob-tinta)] min-[560px]:inline-flex">Ir al sitio municipal ↗</a>
        </div>
    </div>
    {{-- Franja de siete colores del Estado de Chile. Séptimos exactos, orden oficial. --}}
    <div aria-hidden="true" class="flex h-[5px] w-full">
        <span class="flex-1 bg-[var(--sp-fr1)]"></span>
        <span class="flex-1 bg-[var(--sp-fr2)]"></span>
        <span class="flex-1 bg-[var(--sp-fr3)]"></span>
        <span class="flex-1 bg-[var(--sp-fr4)]"></span>
        <span class="flex-1 bg-[var(--sp-fr5)]"></span>
        <span class="flex-1 bg-[var(--sp-fr6)]"></span>
        <span class="flex-1 bg-[var(--sp-fr7)]"></span>
    </div>
    <header class="sticky top-0 z-20 border-b border-[var(--sp-linea)] bg-[var(--sp-sup)]">
        <div class="mx-auto flex w-full max-w-6xl flex-wrap items-center justify-between gap-x-3 gap-y-2 px-4 py-2.5">
            <div class="flex items-center gap-2.5">
                <img src="/vendor/muni-ui/logo-graneros.png" alt="" width="38" height="38" class="size-[30px] shrink-0 object-contain min-[560px]:size-[38px]">
                <span class="flex flex-col leading-tight">
                    <b class="text-[var(--sp-tinta)]">Seguridad Pública</b>
                    <small class="hidden text-xs text-[var(--sp-gris)] min-[560px]:block">Ilustre Municipalidad de Graneros</small>
                </span>
            </div>
            <nav aria-label="Principal" class="flex w-full flex-wrap justify-end gap-2 min-[560px]:w-auto">
                {{-- En la pantalla del folio no hay Hero (no hay id="denuncia"): se va al formulario y sale uno nuevo. --}}
                <a href="{{ $confirmacion ? route('denuncia', [], false) : '#denuncia' }}" class="inline-flex min-h-11 items-center justify-center rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 text-sm font-semibold text-[var(--sp-acc-d)] transition-colors duration-150 hover:bg-[var(--sp-acc-l)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">Denunciar</a>
                <a href="{{ $urlIngreso }}" class="inline-flex min-h-11 items-center justify-center rounded-lg border border-transparent bg-[var(--sp-acc)] px-4 text-sm font-semibold text-[var(--sp-sup)] transition-colors duration-150 hover:bg-[var(--sp-acc-d)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">Acceso funcionarios</a>
            </nav>
        </div>
    </header>
    <div class="flex-1">
        <div class="mx-auto w-full max-w-6xl px-4 py-6 sm:py-9 lg:grid lg:grid-cols-[minmax(0,1fr)_20rem] lg:gap-x-8 lg:gap-y-6">
            @if ($confirmacion)
                <main class="lg:col-start-1 lg:row-start-1 lg:row-span-2">{{ $slot }}</main>
            @else
                <header id="denuncia" class="lg:col-start-1 lg:row-start-1">
                    <p class="text-sm font-medium text-[var(--sp-acc-d)]">Dirección de Seguridad Pública</p>
                    <h1 class="mt-1 text-3xl font-semibold text-balance text-[var(--sp-tinta)]">Denuncia ciudadana</h1>
                    <p class="mt-2 max-w-prose text-pretty leading-relaxed text-[var(--sp-gris)]">
                        Cuéntanos qué pasó en tu barrio y lo registramos de inmediato en el sistema de despacho
                        municipal. Cuando envíes, te damos un folio para seguir tu caso.
                    </p>
                </header>
            @endif
            <div class="mt-5 lg:col-start-2 lg:row-start-1 lg:mt-0">
                <aside role="note" class="flex flex-wrap items-center gap-4 rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
                    <span aria-hidden="true" class="grid size-12 shrink-0 place-items-center rounded-full border-2 border-[var(--sp-err)] text-[var(--sp-err)]">
                        <svg viewBox="0 0 20 20" width="18" height="18" aria-hidden="true" focusable="false" class="size-6"><path d="M6.2 3.4 8 3.6c.3 0 .5.2.6.5l.7 2.2c.1.3 0 .6-.2.8L7.7 8.5a11 11 0 0 0 3.8 3.8l1.4-1.4c.2-.2.5-.3.8-.2l2.2.7c.3.1.5.3.5.6l.2 1.8c0 .4-.2.7-.6.8-4.9 1-9.9-4-8.9-8.9.1-.4.4-.6.8-.6Z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>
                    </span>
                    <div class="min-w-32 flex-1">
                        <p class="font-semibold text-[var(--sp-tinta)]">¿Es una emergencia ocurriendo ahora?</p>
                        <p class="mt-0.5 text-sm text-[var(--sp-gris)]">Este formulario no es para urgencias. Llama directo.</p>
                    </div>
                    <a href="tel:133" class="inline-flex min-h-11 shrink-0 items-center justify-center gap-1.5 rounded-lg bg-[var(--sp-err)] px-4 py-2 font-semibold text-[var(--sp-sup)] transition-[filter] duration-150 hover:brightness-95 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]">
                        <svg viewBox="0 0 20 20" width="18" height="18" aria-hidden="true" focusable="false"><path d="M6.2 3.4 8 3.6c.3 0 .5.2.6.5l.7 2.2c.1.3 0 .6-.2.8L7.7 8.5a11 11 0 0 0 3.8 3.8l1.4-1.4c.2-.2.5-.3.8-.2l2.2.7c.3.1.5.3.5.6l.2 1.8c0 .4-.2.7-.6.8-4.9 1-9.9-4-8.9-8.9.1-.4.4-.6.8-.6Z" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"/></svg>
                        133
                    </a>
                </aside>
            </div>
            @unless ($confirmacion)
                <main class="mt-5 lg:col-start-1 lg:row-start-2 lg:mt-0">{{ $slot }}</main>
            @endunless
            <aside aria-label="Información de la denuncia" class="mt-8 flex flex-col gap-4 lg:sticky lg:top-20 lg:col-start-2 lg:row-start-2 lg:mt-0 lg:self-start">
                <section aria-labelledby="denuncia-como-funciona" class="rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
                    <h2 id="denuncia-como-funciona" class="font-semibold text-[var(--sp-tinta)]">Cómo funciona</h2>
                    <ol class="mt-3 flex flex-col gap-3">
                        @foreach ([
                            ['Cuentas qué pasó', 'Qué viste, dónde y cuándo. Con fotos si las tienes.'],
                            ['Recibes un folio', 'Al instante, para seguir tu aviso.'],
                            ['La central lo despacha', 'Un funcionario lo revisa y, si corresponde, manda una patrulla.'],
                        ] as $numero => [$titulo, $detalle])
                            <li class="flex items-start gap-3">
                                <span aria-hidden="true" class="mt-0.5 grid size-6 shrink-0 place-items-center rounded-full bg-[var(--sp-acc)] text-xs font-semibold text-[var(--sp-sup)]">{{ $numero + 1 }}</span>
                                <span class="min-w-0">
                                    <span class="block font-medium text-[var(--sp-tinta)]">{{ $titulo }}</span>
                                    <span class="block text-sm text-[var(--sp-gris)]">{{ $detalle }}</span>
                                </span>
                            </li>
                        @endforeach
                    </ol>
                </section>
                <section aria-labelledby="denuncia-ya-tienes-folio" class="rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
                    <h2 id="denuncia-ya-tienes-folio" class="font-semibold text-[var(--sp-tinta)]">¿Ya tienes un folio?</h2>
                    <p class="mt-1 text-sm text-[var(--sp-gris)]">Con el folio y tu RUT puedes ver en qué va tu aviso.</p>
                    <a href="{{ $urlConsulta }}" class="mt-3 inline-flex min-h-11 w-full items-center justify-center rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 text-sm font-semibold text-[var(--sp-acc-d)] transition-colors duration-150 hover:bg-[var(--sp-acc-l)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">Ver en qué va mi aviso</a>
                </section>
                {{ $lateral ?? '' }}
            </aside>
        </div>
    </div>
    <footer class="mt-10 border-t border-[var(--sp-linea)] bg-[var(--sp-sup)]">
        <div class="mx-auto w-full max-w-6xl px-4 py-6">
            <p class="text-sm font-medium text-[var(--sp-tinta)]">Dirección de Seguridad Pública · Ilustre Municipalidad de Graneros</p>
            <p class="mt-2 text-xs leading-relaxed text-[var(--sp-gris)]">
                Tus datos se tratan solo para gestionar esta denuncia y de acuerdo con la Ley 21.719
                sobre protección de datos personales. Puedes pedir acceder a ellos o rectificarlos ante
                la Municipalidad de Graneros.
            </p>
        </div>
    </footer>
</div>
```

- [ ] **Step 4: Usarlo en `sin-javascript.blade.php`**

Reemplazar `resources/views/denuncia/sin-javascript.blade.php` entero por:

```blade
<!DOCTYPE html>
<html lang="es" class="h-full">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
    <meta name="theme-color" content="#355a63">
    {{-- Esta pantalla NO se indexa (App\Support\Indexacion): compite como
         contenido duplicado con /denuncia, que es la que se busca. La
         cabecera X-Robots-Tag sale sola porque esta ruta no está en
         config('sitio.rutas_indexables'); la canónica de acá abajo es el
         complemento en el propio HTML. --}}
    <link rel="canonical" href="{{ route('denuncia') }}">
    <title>Avisar a Seguridad, sin conexión a internet estable — Municipalidad de Graneros</title>
    {{-- La hoja del bundle PÚBLICO, no la del panel (app.css): es la que trae
         el comprobante imprimible (F4-54, `@media print`), los tokens --sp-* y
         las clases del marco. Esta página y el componente están en su lista de @source. --}}
    @vite(['resources/css/publico.css'])
</head>
<body class="min-h-full">
    {{-- El marco (x-denuncia.marco) trae la marca de Graneros, la grilla de
         escritorio y el ÚNICO <main> de la página, igual que Marco.tsx (spec
         2026-10-03 §1): esta vista es lo que sirve /denuncia con
         `denuncia-en-react` apagada, y salía como una columna de teléfono sin
         escudo. Con folio en sesión el marco va en modo confirmación: sin
         Hero, y el h1 es «Aviso recibido». --}}
    <x-denuncia.marco
        :url-sitio="$formulario->urlSitio"
        :url-ingreso="$formulario->urlIngreso"
        :url-consulta="$formulario->urlConsulta"
        :confirmacion="session()->has('folio')"
    >
        @if (session('folio'))
            {{-- `.sp-comprobante`: lo único que sale al imprimir (F4-54, publico.css).
                 Sin JavaScript no hay botón que llame a window.print(): el vecino
                 imprime o guarda como PDF desde el navegador, y la hoja deja sólo
                 este bloque. Las líneas `print:block` sólo existen en el papel. --}}
            <div class="sp-comprobante rounded-xl border-2 border-emerald-500 bg-white p-5 text-center">
                <p class="hidden text-sm font-semibold print:block">Comprobante de aviso · Municipalidad de Graneros, Seguridad Pública</p>
                <p class="text-3xl print:hidden" aria-hidden="true">✅</p>
                {{-- Sin el Hero (marco en modo confirmación), éste es el h1 de la página. --}}
                <h1 class="mt-2 text-2xl font-semibold">Aviso recibido</h1>
                <p class="mt-1 text-sm text-slate-600 print:hidden">{{ session('mensaje') }}</p>
                <p class="mt-3 text-xs uppercase tracking-wide text-slate-500">Tu número de folio</p>
                <p class="font-mono text-lg font-bold">{{ session('folio') }}</p>
                <p class="hidden text-sm print:block">Fecha: {{ now()->translatedFormat('d/m/Y') }}</p>
                <p class="hidden text-sm print:block">Estado: Recibido. La central lo está revisando.</p>
                <p class="hidden text-sm print:block">Consulta en qué va con tu folio y tu RUT en: {{ route('consulta') }}</p>
                <p class="mt-3 text-xs text-slate-500 print:hidden">
                    Guárdalo: con él y tu RUT puedes
                    <a href="{{ route('consulta') }}" class="font-semibold underline">consultar en qué va tu aviso</a>.
                </p>
                <p class="mt-2 text-xs text-slate-500 print:hidden">
                    Para guardar este comprobante, imprime la página o guárdala como PDF
                    (Ctrl+P, o «Compartir → Imprimir» en el teléfono).
                </p>
            </div>
        @else
            {{-- El 429 (límite de envío) y el 419 (sesión vencida) vuelven acá con
                 el mensaje en `error`. Sin esto el vecino recibía el formulario
                 en silencio. --}}
            @if (session('error'))
                <div role="alert" class="mb-4 rounded-xl border-2 border-red-700 bg-white p-4 text-sm text-slate-800">
                    <p class="font-semibold">No pudimos registrar tu denuncia</p>
                    <p class="mt-1">{{ session('error') }}</p>
                </div>
            @endif
            @include('denuncia.partials.formulario-sin-javascript', ['formulario' => $formulario])
        @endif
    </x-denuncia.marco>
</body>
</html>
```

- [ ] **Step 5: Usarlo en el `<noscript>` de `publico.blade.php`**

En `resources/views/publico.blade.php`, reemplazar desde la línea `<noscript>` hasta `</noscript>` (líneas 49-75) por:

```blade
    <noscript>
        {{-- Con JavaScript el <noscript> no se analiza y el «main» lo pone React
             (Marco.tsx); sin él, el <main> es el de x-denuncia.marco: no quedan
             anidados. Es el MISMO marco (marca, grilla y lateral) que el camino
             sin JavaScript, y ParidadDeMarcaDeLaDenunciaTest lo cruza con React. --}}
        @isset($formulario)
            <x-denuncia.marco
                :url-sitio="$formulario->urlSitio"
                :url-ingreso="$formulario->urlIngreso"
                :url-consulta="$formulario->urlConsulta"
            >
                @include('denuncia.partials.formulario-sin-javascript', ['formulario' => $formulario])

                <p class="mt-4 text-center text-sm text-[var(--sp-gris)]">
                    También puedes usar la
                    <a class="text-[var(--sp-acc-d)] underline" href="{{ route('denuncia.sin-js') }}">versión sin JavaScript de esta página</a>.
                </p>
            </x-denuncia.marco>
        @endisset
    </noscript>
```

El comentario Blade largo que precede al `<noscript>` (líneas 26-48, «Esto NO es un aviso: es contenido…») se conserva tal cual; sólo se le agrega al final, antes de `--}}`, la línea: `El marco es x-denuncia.marco desde el spec 2026-10-03.`

- [ ] **Step 6: `publico.css`: escanear el componente y margen del foco**

En `resources/css/publico.css`, después de la línea `@source '../views/denuncia/sin-javascript.blade.php';` agregar:

```css
/* El marco Blade de la denuncia (espejo de Marco.tsx, spec 2026-10-03): sus
 * clases también salen de acá. Sin esta línea el camino sin JavaScript se
 * vería sin la grilla ni la marca. */
@source '../views/components/denuncia/marco.blade.php';
```

Y al final del archivo (después del bloque `@media print { … }`) agregar:

```css

/*
 * La cabecera es pegajosa (~60 px) y el lateral de escritorio también: un
 * control que recibe el foco no puede quedar escondido debajo (WCAG 2.4.11,
 * spec 2026-10-03 §2). `scroll-margin-top` deja ese margen cuando el
 * navegador desplaza hasta el control enfocado, con o sin JavaScript.
 */
.sp-scope :where(input, select, textarea, button, a, [tabindex]) {
    scroll-margin-top: 5rem;
}
```

- [ ] **Step 7: Verde**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t2 tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/AccesibilidadPublicaTest.php tests/Feature/Publico/DenunciaEnReactTest.php tests/Feature/InterruptorDenunciaEnReactTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/AccesibilidadFormularioSinJavascriptTest.php tests/Feature/Publico/DenunciaSinCacheTest.php tests/Feature/CandadosDelEcosistemaTest.php`
Expected: todo PASS.

Run: `npm run build` (desde la raíz del worktree; genera `public/build/`, git-ignored) y comprobar que la hoja compilada trae la grilla:
Run: `grep -l "grid-cols-\\\\\[minmax(0,1fr)_20rem\\\\\]" public/build/assets/publico-*.css`
Expected: imprime un archivo (la clase se generó para el Blade).

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t2 --pint`
Expected: sin cambios (o los que aplique: volver a correr los tests si tocó algo).

- [ ] **Step 8: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add resources/views/components/denuncia/marco.blade.php resources/views/denuncia/sin-javascript.blade.php resources/views/publico.blade.php resources/css/publico.css tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/AccesibilidadPublicaTest.php
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "La marca de Graneros también en el camino sin JavaScript

Producción sirve el Blade de respaldo (denuncia-en-react apagada) y se veía
como una versión móvil sin escudo, sin barra de gobierno ni pie. El componente
x-denuncia.marco espeja Marco.tsx (textos, tokens y grilla de dos columnas) y
lo usan la página sin JavaScript y el noscript de la pantalla React; un
candado de paridad falla si uno de los dos marcos cambia sin el otro."
```

---

### Task 3: El worker de la denuncia (`resources/denuncia/sw.js`) ejecutado en `node:vm` [transcripción]

**Files:**
- Create: `resources/denuncia/sw.js`
- Create: `tests/js/sw-de-la-denuncia.test.js`

**Interfaces:**
- Produces: un worker estático (sin marcadores) con `CACHE = 'denuncia-v1'`, `SIN_CONEXION = '/denuncia/sin-conexion'`, funciones globales `decidir(url, request)` y `navegar(request)`. La Tarea 4 lo sirve en `/denuncia-sw.js`; la Tarea 5 lo cobra como archivo.

- [ ] **Step 1: Escribir el test que falla**

Crear `tests/js/sw-de-la-denuncia.test.js`:

```js
/**
 * El worker de la PWA de la denuncia, ejecutado de verdad en un contexto
 * aislado (node:vm) con Cache Storage y fetch falsos. Lo que se fija es lo que
 * el spec 2026-10-03 §3 exige: sólo navegaciones GET del propio origen dentro
 * de /denuncia; red primero; NUNCA se guarda una respuesta de red; sin red,
 * la página sin conexión precacheada; sólo se borran cachés `denuncia-`.
 */
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import vm from 'node:vm';

const ORIGEN = 'https://seguridad.test';
const SIN_CONEXION = '/denuncia/sin-conexion';

/** Cache Storage en memoria que además CUENTA los `put`: el worker no debe hacer ninguno. */
function cachesEnMemoria({ red = async (url) => new Response(`pagina:${url}`) } = {}) {
    const almacenes = new Map();
    const escrituras = [];
    const ruta = (pedido) => new URL(typeof pedido === 'string' ? pedido : pedido.url, ORIGEN).pathname;

    return {
        almacenes,
        escrituras,
        async open(nombre) {
            if (!almacenes.has(nombre)) almacenes.set(nombre, new Map());
            const almacen = almacenes.get(nombre);

            return {
                async match(pedido) {
                    const guardada = almacen.get(ruta(pedido));
                    return guardada ? guardada.clone() : undefined;
                },
                async put(pedido, respuesta) {
                    escrituras.push(ruta(pedido));
                    almacen.set(ruta(pedido), respuesta);
                },
                async add(url) {
                    const respuesta = await red(url);
                    if (!respuesta.ok) throw new TypeError(`add: ${respuesta.status}`);
                    almacen.set(url, respuesta);
                },
                async keys() {
                    return [...almacen.keys()].map((pathname) => ({ url: `${ORIGEN}${pathname}` }));
                },
                sembrar(lista) {
                    for (const url of lista) almacen.set(url, new Response(`pagina:${url}`));
                },
            };
        },
        async keys() {
            return [...almacenes.keys()];
        },
        async delete(nombre) {
            return almacenes.delete(nombre);
        },
    };
}

function cargarWorker({ caches = cachesEnMemoria(), fetch = async () => new Response('red') } = {}) {
    const fuente = readFileSync(new URL('../../resources/denuncia/sw.js', import.meta.url), 'utf8');
    const oyentes = {};
    let saltos = 0;
    const self = {
        location: new URL(`${ORIGEN}/denuncia-sw.js`),
        addEventListener: (tipo, funcion) => {
            oyentes[tipo] = funcion;
        },
        registration: { unregister: async () => true },
        clients: { claim: async () => {} },
        skipWaiting: async () => {
            saltos++;
        },
    };

    const contexto = vm.createContext({ self, caches, fetch, Response, Headers, URL, console });
    vm.runInContext(fuente, contexto);

    return { contexto, oyentes, caches, saltos: () => saltos };
}

const pedido = (ruta, extra = {}) => ({
    url: `${ORIGEN}${ruta}`,
    method: 'GET',
    mode: 'navigate',
    headers: new Headers(),
    ...extra,
});

test('decide: sólo navegaciones GET del propio origen a /denuncia o /denuncia/…', () => {
    const { contexto } = cargarWorker();
    const decidir = (p) => contexto.decidir(new URL(p.url), p);

    assert.equal(decidir(pedido('/denuncia')), 'navegacion');
    assert.equal(decidir(pedido('/denuncia/sin-javascript')), 'navegacion');
    assert.equal(decidir(pedido('/denuncia?x=1')), 'navegacion');
    // Nada que no sea una navegación: ni el callejero, ni assets, ni Inertia.
    assert.equal(decidir(pedido('/denuncia/calles?q=a', { mode: 'cors' })), 'ignorar');
    assert.equal(decidir(pedido('/build/assets/publico-abc.js', { mode: 'no-cors' })), 'ignorar');
    assert.equal(decidir(pedido('/denuncia', { headers: new Headers({ 'X-Inertia': 'true' }) })), 'ignorar');
    // Nunca un POST: el envío de la denuncia no se «cae» a una página estática.
    assert.equal(decidir(pedido('/denuncia', { method: 'POST' })), 'ignorar');
    // Fuera del scope: la PWA del vecino y cualquier otra página.
    assert.equal(decidir(pedido('/vecino/')), 'ignorar');
    assert.equal(decidir(pedido('/consultar')), 'ignorar');
    assert.equal(decidir(pedido('/denunciar')), 'ignorar');
    assert.equal(decidir({ ...pedido('/denuncia'), url: 'https://otro.example/denuncia' }), 'ignorar');
});

test('un POST, el callejero o una visita de Inertia no llaman a respondWith', () => {
    const { oyentes } = cargarWorker();
    let intercepto = false;

    for (const p of [
        pedido('/denuncia', { method: 'POST' }),
        pedido('/denuncia/calles?q=a', { mode: 'cors' }),
        pedido('/denuncia', { headers: new Headers({ 'X-Inertia': 'true' }) }),
    ]) {
        oyentes.fetch({ request: p, respondWith: () => { intercepto = true; }, waitUntil: () => {} });
    }

    assert.equal(intercepto, false);
});

test('con red, una navegación responde la red y no escribe nada en la caché', async () => {
    const caches = cachesEnMemoria();
    const { contexto } = cargarWorker({ caches, fetch: async () => new Response('desde-la-red', { status: 200 }) });

    const respuesta = await contexto.navegar(pedido('/denuncia'));

    assert.equal(await respuesta.text(), 'desde-la-red');
    assert.deepEqual(caches.escrituras, [], 'el worker guardó una respuesta de red: lleva nonce, CSRF o el folio');
});

test('sin red y con la página precacheada, la sirve', async () => {
    const caches = cachesEnMemoria();
    (await caches.open('denuncia-v1')).sembrar([SIN_CONEXION]);
    const { contexto } = cargarWorker({ caches, fetch: async () => { throw new TypeError('sin red'); } });

    const respuesta = await contexto.navegar(pedido('/denuncia/sin-javascript'));

    assert.equal(await respuesta.text(), `pagina:${SIN_CONEXION}`);
});

test('sin red y sin caché responde 503 con un texto fijo que nombra el 133', async () => {
    const { contexto } = cargarWorker({ fetch: async () => { throw new TypeError('sin red'); } });

    const respuesta = await contexto.navegar(pedido('/denuncia'));

    assert.equal(respuesta.status, 503);
    assert.match(await respuesta.text(), /Sin conexión.*133/);
});

test('install precachea SÓLO la página sin conexión y toma el control enseguida', async () => {
    const { red, pedidos } = redQueCuenta();
    const caches = cachesEnMemoria({ red });
    const { oyentes, saltos } = cargarWorker({ caches, fetch: red });

    const promesas = [];
    oyentes.install({ waitUntil: (p) => promesas.push(p) });
    await Promise.all(promesas);

    assert.deepEqual(Object.keys(pedidos), [SIN_CONEXION]);
    assert.deepEqual([...caches.almacenes.get('denuncia-v1').keys()], [SIN_CONEXION]);
    assert.deepEqual(caches.escrituras, []);
    assert.equal(saltos(), 1, 'un worker que sólo sirve la página sin conexión se activa de inmediato');
});

test('activate borra sólo sus cachés viejas: ni las del vecino ni otras del origen', async () => {
    const caches = cachesEnMemoria();
    await caches.open('denuncia-v0');
    await caches.open('denuncia-v1');
    await caches.open('vecino-shell-abc');
    await caches.open('otra-cosa');
    const { oyentes } = cargarWorker({ caches });

    const promesas = [];
    oyentes.activate({ waitUntil: (p) => promesas.push(p) });
    await Promise.all(promesas);

    assert.deepEqual((await caches.keys()).sort(), ['denuncia-v1', 'otra-cosa', 'vecino-shell-abc']);
});

/** Red falsa que cuenta pedidos por ruta. */
function redQueCuenta() {
    const pedidos = {};
    const red = async (url) => {
        const ruta = new URL(typeof url === 'string' ? url : url.url, ORIGEN).pathname;
        pedidos[ruta] = (pedidos[ruta] ?? 0) + 1;
        return new Response(`pagina:${ruta}`);
    };

    return { red, pedidos };
}
```

- [ ] **Step 2: Correrlo y verlo fallar**

Run: `node --test tests/js/sw-de-la-denuncia.test.js`
Expected: FAIL con `ENOENT … resources/denuncia/sw.js`.

- [ ] **Step 3: Escribir el worker**

Crear `resources/denuncia/sw.js`:

```js
/**
 * Service worker de la PWA de la denuncia (spec 2026-10-03 §3). Se sirve en
 * /denuncia-sw.js (DenunciaPwaController::worker, desde este archivo, nunca
 * desde public/) y se registra con scope '/denuncia' desde
 * resources/js/publico/lib/registro-del-worker.ts. Vive en la raíz porque un
 * worker servido en /denuncia/sw.js tendría como scope máximo «/denuncia/»,
 * que NO cubre «/denuncia» (sin barra), la URL que se instala.
 *
 * Hace UNA sola cosa: si una navegación dentro de /denuncia falla por falta de
 * red, responde la página sin conexión que precacheó al instalarse. Nada más:
 *
 *  - NUNCA guarda una respuesta de red (no hay `cache.put`): las páginas de la
 *    denuncia llevan nonce, token CSRF y el folio del vecino, y un worker que
 *    las cachea deja eso en el disco del teléfono (incidente «SW cachea
 *    páginas autenticadas», latente en 8 repos). Lo cobran
 *    PwaDeLaDenunciaAcotadaTest y tests/js/sw-de-la-denuncia.test.js.
 *  - Sólo intercepta navegaciones GET del propio origen a /denuncia o
 *    /denuncia/…: POST, /denuncia/calles, assets, visitas de Inertia y
 *    /vecino/ pasan de largo (sin respondWith).
 *  - Borra sólo sus cachés viejas (prefijo `denuncia-`); las de /vecino/ y
 *    cualquier otra del origen no se tocan.
 *  - Sin importScripts, sin eval, sin ninguna URL absoluta.
 */
const CACHE = 'denuncia-v1';
const SIN_CONEXION = '/denuncia/sin-conexion';
const SCOPE = '/denuncia';

function decidir(url, request) {
    if (request.method !== 'GET') {
        return 'ignorar';
    }

    if (url.origin !== self.location.origin) {
        return 'ignorar';
    }

    if (request.mode !== 'navigate') {
        return 'ignorar';
    }

    if (request.headers && request.headers.get('X-Inertia')) {
        return 'ignorar';
    }

    if (url.pathname !== SCOPE && !url.pathname.startsWith(`${SCOPE}/`)) {
        return 'ignorar';
    }

    return 'navegacion';
}

// Red primero, siempre. Si falla, la página sin conexión precacheada; nunca
// la caché de esa misma petición (guardaría una página con datos).
async function navegar(request) {
    try {
        return await fetch(request);
    } catch {
        const cache = await caches.open(CACHE);
        const pagina = await cache.match(SIN_CONEXION);

        if (pagina) {
            return pagina;
        }

        return new Response('Sin conexión. Vuelve a intentarlo cuando tengas señal. Si es una emergencia, llama al 133.', {
            status: 503,
            headers: { 'Content-Type': 'text/plain; charset=utf-8', 'Cache-Control': 'no-store' },
        });
    }
}

self.addEventListener('install', (event) => {
    // Lo ÚNICO que entra a la caché, y entra por `add` (lo pide a la red el
    // propio worker): una página estática sin nonce, sin CSRF y sin datos.
    // `skipWaiting`: no hay estado que una versión nueva pueda pisar.
    event.waitUntil(
        caches
            .open(CACHE)
            .then((cache) => cache.add(SIN_CONEXION))
            .then(() => self.skipWaiting()),
    );
});

self.addEventListener('activate', (event) => {
    event.waitUntil((async () => {
        const claves = await caches.keys();

        await Promise.all(
            claves
                .filter((clave) => clave.startsWith('denuncia-') && clave !== CACHE)
                .map((clave) => caches.delete(clave)),
        );

        await self.clients.claim();
    })());
});

self.addEventListener('fetch', (event) => {
    if (decidir(new URL(event.request.url), event.request) === 'ignorar') {
        return;
    }

    event.respondWith(navegar(event.request));
});
```

- [ ] **Step 4: Verde**

Run: `node --test tests/js/sw-de-la-denuncia.test.js`
Expected: 7 tests PASS.

Run: `node --test tests/js/*.test.js`
Expected: todo PASS (el resto de la batería no cambia).

- [ ] **Step 5: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add resources/denuncia/sw.js tests/js/sw-de-la-denuncia.test.js
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "Worker de la denuncia: sólo la página sin conexión, nunca una respuesta de red

Las páginas de /denuncia llevan nonce, token CSRF y el folio del vecino: un
worker que las cachee las deja en el disco del teléfono. Éste precachea una
sola página estática y la sirve cuando una navegación dentro de /denuncia
falla sin red; POST, callejero, assets e Inertia no se interceptan. Se prueba
ejecutándolo en node:vm."
```

---

### Task 4: Rutas, controlador, manifiesto y página sin conexión [integración]

**Files:**
- Create: `routes/denuncia-pwa.php`
- Modify: `bootstrap/app.php` (una llamada más dentro de `then:`, tras `Route::group([], base_path('routes/vecino.php'));`)
- Create: `app/Http/Controllers/DenunciaPwaController.php`
- Create: `resources/views/denuncia/sin-conexion.blade.php`
- Modify: `app/Support/Csp/PoliticaBase.php:68-73` (sólo el comentario)
- Create: `tests/Feature/Publico/PwaDeLaDenunciaTest.php`
- Modify: `tests/Feature/InertiaVaSoloDondeCorrespondeTest.php` (un `it` al final)

**Interfaces:**
- Consumes: `resources/denuncia/sw.js` (Tarea 3).
- Produces: rutas con nombre `denuncia.manifiesto` (`GET /denuncia/manifest.webmanifest`), `denuncia.worker` (`GET /denuncia-sw.js`), `denuncia.sin-conexion` (`GET /denuncia/sin-conexion`). Las tres sin grupo `web`, con `CabecerasDeEndurecimiento`, `NoncePorPeticion`, `AddCspHeaders` y `throttle:lectura-publica`.

- [ ] **Step 1: Escribir los tests que fallan**

Crear `tests/Feature/Publico/PwaDeLaDenunciaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\HandleInertiaRequestsPublico;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Feature;

/**
 * Lo que la PWA de la denuncia sirve por HTTP (spec 2026-10-03 §3): el
 * manifiesto, el worker y la página sin conexión. Los tres sin sesión -se
 * guardan en el teléfono y no pueden llevar Set-Cookie-, sin Inertia y sin
 * depender del interruptor `denuncia-en-react`: apagada (lo que hay hoy en
 * producción) la denuncia tiene que ser instalable igual.
 */
uses(RefreshDatabase::class);

function tokenDePublicoCss(string $token): string
{
    $css = (string) file_get_contents(resource_path('css/publico.css'));

    expect(preg_match('/'.preg_quote($token, '/').':\s*(#[0-9a-f]{6})\s*;/i', $css, $coincidencia))->toBe(1, "{$token} no está en publico.css");

    return strtolower($coincidencia[1]);
}

it('sirve el manifiesto con el interruptor apagado, cacheable y sin sesión', function () {
    Feature::deactivate('denuncia-en-react');

    $respuesta = $this->get('/denuncia/manifest.webmanifest')->assertOk();

    expect((string) $respuesta->headers->get('Content-Type'))->toStartWith('application/manifest+json');

    $cache = (string) $respuesta->headers->get('Cache-Control');
    expect(str_contains($cache, 'public'))->toBeTrue("el manifiesto salió «{$cache}»: tiene que poder cachearse")
        ->and(str_contains($cache, 'max-age=3600'))->toBeTrue("el manifiesto salió «{$cache}»");
    expect($respuesta->headers->getCookies())->toBe([]);

    $manifiesto = $respuesta->json();
    expect($manifiesto['id'])->toBe('/denuncia')
        ->and($manifiesto['start_url'])->toBe('/denuncia')
        ->and($manifiesto['scope'])->toBe('/denuncia')
        ->and($manifiesto['display'])->toBe('standalone')
        ->and($manifiesto['lang'])->toBe('es-CL')
        ->and($manifiesto['name'])->toBe('Denuncia ciudadana · Seguridad Pública de Graneros')
        ->and($manifiesto['short_name'])->toBe('Denuncia Graneros');

    foreach ($manifiesto['icons'] as $icono) {
        expect(file_exists(public_path(ltrim($icono['src'], '/'))))->toBeTrue("falta {$icono['src']}");
    }
});

it('los colores del manifiesto son los tokens --sp-bg y --sp-acc de publico.css', function () {
    $manifiesto = $this->get('/denuncia/manifest.webmanifest')->assertOk()->json();

    expect($manifiesto['background_color'])->toBe(tokenDePublicoCss('--sp-bg'))
        ->and($manifiesto['theme_color'])->toBe(tokenDePublicoCss('--sp-acc'));
});

it('sirve el worker desde resources/, como JavaScript, sin caché intermedia y sin sesión', function () {
    $respuesta = $this->get('/denuncia-sw.js')->assertOk();

    expect((string) $respuesta->headers->get('Content-Type'))->toStartWith('text/javascript');
    expect((string) $respuesta->headers->get('Cache-Control'))->toContain('no-cache');
    expect($respuesta->headers->getCookies())->toBe([]);

    expect((string) $respuesta->getContent())->toBe((string) file_get_contents(resource_path('denuncia/sw.js')));
});

it('la página sin conexión es HTML estático: sin sesión, sin script, sin nonce, sin CSRF, con el 133 y la vuelta a /denuncia', function () {
    $respuesta = $this->get('/denuncia/sin-conexion')->assertOk();

    expect($respuesta->headers->getCookies())->toBe([]);

    $cache = (string) $respuesta->headers->get('Cache-Control');
    expect(str_contains($cache, 'public'))->toBeTrue("la página sin conexión salió «{$cache}»")
        ->and(str_contains($cache, 'max-age=3600'))->toBeTrue("la página sin conexión salió «{$cache}»");

    $html = (string) $respuesta->getContent();
    expect($html)->toContain('Sin conexión')
        ->toContain('href="tel:133"')
        ->toContain('href="/denuncia"')
        ->toContain('Municipalidad de Graneros')
        ->toMatch('/<html[^>]*\blang\s*=\s*"es/i');
    expect(preg_match_all('/<h1[\s>]/i', $html))->toBe(1);
    expect(str_contains($html, '<script'))->toBeFalse('la página sin conexión lleva un <script>: se cachea y nunca tendría un nonce válido');
    expect(str_contains($html, 'nonce='))->toBeFalse('la página sin conexión lleva un nonce: se guarda en el teléfono');
    expect(str_contains($html, '_token'))->toBeFalse('la página sin conexión lleva un token CSRF');
    expect(preg_match('/\d{4}-\d{6}/', $html))->toBe(0, 'la página sin conexión lleva algo que parece un folio');
});

it('las tres rutas van sin el grupo web, sin Inertia y con el límite de lectura pública', function (string $nombre) {
    $ruta = Route::getRoutes()->getByName($nombre);

    expect($ruta)->not->toBeNull("la ruta «{$nombre}» no está registrada");

    $capas = array_map(
        fn (mixed $capa): string => is_string($capa) ? $capa : $capa::class,
        $ruta->gatherMiddleware(),
    );

    expect(in_array('web', $capas, true))->toBeFalse("«{$nombre}» lleva el grupo «web»: emitiría Set-Cookie en una respuesta que el teléfono guarda");
    expect(in_array(HandleInertiaRequestsPublico::class, $capas, true))->toBeFalse("«{$nombre}» lleva Inertia");
    expect(in_array('throttle:lectura-publica', $capas, true))->toBeTrue("«{$nombre}» no lleva throttle:lectura-publica");
})->with(['denuncia.manifiesto', 'denuncia.worker', 'denuncia.sin-conexion']);

it('la política de contenido deja nacer el worker del propio origen', function (string $ruta) {
    // `worker-src 'self'` ya cubre /denuncia-sw.js (y /vecino/sw.js): no hace
    // falta enumerarlo. Lo que se cobra es que siga ahí en las dos respuestas.
    Feature::deactivate('denuncia-en-react');

    expect((string) $this->get($ruta)->assertOk()->headers->get('Content-Security-Policy'))
        ->toContain("worker-src 'self' blob:");
})->with(['/denuncia', '/denuncia-sw.js']);

it('no agrega nada a public/: ni worker ni manifiesto', function () {
    expect(glob(public_path('*sw*.js')) ?: [])->toBe([public_path('sw.js')])
        ->and(glob(public_path('manifest*.webmanifest')) ?: [])->toBe([])
        ->and(file_exists(public_path('denuncia/manifest.webmanifest')))->toBeFalse();
});
```

Al final de `tests/Feature/InertiaVaSoloDondeCorrespondeTest.php` agregar:

```php

it('el manifiesto, el worker y la página sin conexión de la denuncia no llevan Inertia ni sesión', function (string $nombre) {
    // Se guardan en el teléfono (spec 2026-10-03 §3): sin props de Inertia y
    // sin el grupo «web», que emitiría Set-Cookie.
    $capas = middlewareDeLaRuta($nombre);

    expect(in_array(HandleInertiaRequestsPublico::class, $capas, true))->toBeFalse(
        "«{$nombre}» lleva «HandleInertiaRequestsPublico»: una respuesta que se cachea en el teléfono no puede llevar props",
    );

    expect(in_array('web', $capas, true))->toBeFalse(
        "«{$nombre}» lleva el grupo «web»: emitiría una cookie de sesión en una respuesta que el teléfono guarda",
    );
})->with(['denuncia.manifiesto', 'denuncia.worker', 'denuncia.sin-conexion']);
```

- [ ] **Step 2: Correrlos y verlos fallar**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t4 tests/Feature/Publico/PwaDeLaDenunciaTest.php tests/Feature/InertiaVaSoloDondeCorrespondeTest.php`
Expected: FAIL (404 en las tres rutas; «la ruta «denuncia.manifiesto» no está registrada»).

- [ ] **Step 3: Las rutas**

Crear `routes/denuncia-pwa.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Controllers\DenunciaPwaController;
use App\Http\Middleware\CabecerasDeEndurecimiento;
use App\Http\Middleware\NoncePorPeticion;
use Illuminate\Support\Facades\Route;
use Spatie\Csp\AddCspHeaders;

/*
|--------------------------------------------------------------------------
| PWA de la denuncia ciudadana (spec 2026-10-03 §3)
|--------------------------------------------------------------------------
|
| El manifiesto, el worker y la página sin conexión. SIN el grupo `web`: ni
| sesión ni CSRF ni Set-Cookie, porque estas tres respuestas se guardan en el
| teléfono (mismo motivo que routes/vecino/worker.php). Sí van las tres piezas
| de cabeceras de seguridad, igual que /up y /salud. No dependen del
| interruptor `denuncia-en-react`: apagada, el Blade sin JavaScript se instala
| igual. No viven en routes/web.php porque ese archivo entero entra al grupo
| `web`.
|
| El worker va en la RAÍZ (/denuncia-sw.js) y no en /denuncia/sw.js: un worker
| sólo puede controlar rutas bajo su propio directorio, y «/denuncia» (sin
| barra, la URL que se instala) no está bajo «/denuncia/». Desde la raíz
| declara `scope: '/denuncia'`, que cubre /denuncia, /denuncia/sin-javascript
| y /denuncia/sin-conexion, y no toca /vecino/ ni la lápida public/sw.js.
*/
Route::middleware([
    CabecerasDeEndurecimiento::class,
    NoncePorPeticion::class,
    AddCspHeaders::class,
    'throttle:lectura-publica',
])->group(function (): void {
    Route::get('/denuncia-sw.js', [DenunciaPwaController::class, 'worker'])->name('denuncia.worker');
    Route::get('/denuncia/manifest.webmanifest', [DenunciaPwaController::class, 'manifiesto'])->name('denuncia.manifiesto');
    Route::get('/denuncia/sin-conexion', [DenunciaPwaController::class, 'sinConexion'])->name('denuncia.sin-conexion');
});
```

En `bootstrap/app.php`, justo después de

```php
            Route::group([], base_path('routes/vecino.php'));
```

agregar:

```php

            // La PWA de la denuncia: manifiesto, worker y página sin conexión,
            // sin sesión (routes/denuncia-pwa.php declara su propio grupo).
            Route::group([], base_path('routes/denuncia-pwa.php'));
```

- [ ] **Step 4: El controlador**

Crear `app/Http/Controllers/DenunciaPwaController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use Illuminate\Http\JsonResponse;
use Illuminate\Http\Response;

/**
 * Manifiesto, worker y página sin conexión de la PWA de la denuncia (spec
 * 2026-10-03 §3). Sin sesión: las tres respuestas se guardan en el teléfono
 * y no pueden llevar Set-Cookie. Nada de acá lee el request: el manifiesto y
 * el worker son los mismos para todo el mundo.
 *
 * Es una PWA APARTE de la del vecino (/vecino/, WorkerController): otro
 * manifiesto, otro worker, otro scope, y sin interruptor -apagada
 * `denuncia-en-react`, el Blade sin JavaScript se instala igual-.
 */
final class DenunciaPwaController extends Controller
{
    public function manifiesto(): JsonResponse
    {
        return response()->json([
            'id' => '/denuncia',
            'name' => 'Denuncia ciudadana · Seguridad Pública de Graneros',
            'short_name' => 'Denuncia Graneros',
            'description' => 'Avisa a la Dirección de Seguridad Pública de la Municipalidad de Graneros.',
            'lang' => 'es-CL',
            'start_url' => '/denuncia',
            'scope' => '/denuncia',
            'display' => 'standalone',
            // --sp-bg y --sp-acc de resources/css/publico.css (PwaDeLaDenunciaTest los cruza).
            'background_color' => '#f7f8f9',
            'theme_color' => '#355a63',
            'icons' => [
                ['src' => '/icons/icon-192.png', 'sizes' => '192x192', 'type' => 'image/png', 'purpose' => 'any'],
                ['src' => '/icons/icon-512.png', 'sizes' => '512x512', 'type' => 'image/png', 'purpose' => 'any'],
            ],
        ], 200, [
            'Content-Type' => 'application/manifest+json',
            'Cache-Control' => 'public, max-age=3600',
        ], JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE);
    }

    /**
     * El worker se sirve desde resources/, nunca desde public/: así el candado
     * de la lápida (`CandadosDelEcosistemaTest`) sigue viendo un solo sw.js.
     */
    public function worker(): Response
    {
        return response((string) file_get_contents(resource_path('denuncia/sw.js')), 200, [
            'Content-Type' => 'text/javascript; charset=utf-8',
            // El navegador ya salta la caché HTTP para el script del worker,
            // pero un proxy intermedio no debe retenerlo.
            'Cache-Control' => 'no-cache',
        ]);
    }

    /**
     * Lo único que el worker precachea: estática, sin nonce, sin CSRF y sin
     * datos, por eso puede ser `public`.
     */
    public function sinConexion(): Response
    {
        return response()->view('denuncia.sin-conexion')->header('Cache-Control', 'public, max-age=3600');
    }
}
```

- [ ] **Step 5: La página sin conexión**

Crear `resources/views/denuncia/sin-conexion.blade.php`:

```blade
{{--
    Página sin conexión de la PWA de la denuncia (spec 2026-10-03 §3). Es lo
    ÚNICO que precachea resources/denuncia/sw.js y lo que sirve cuando una
    navegación a /denuncia falla por falta de red. Estática a propósito: sin
    sesión, sin token CSRF, sin nonce, sin JavaScript y sin @vite -el CSS va
    en línea (style-src ya admite 'unsafe-inline') porque sin red tampoco
    llegaría la hoja del bundle-. La marca va en texto y en la franja: el
    escudo no se precachea (sería un segundo archivo en la caché, y el spec
    pide uno solo) y una imagen rota diría menos que ninguna. Mismos colores
    que los tokens --sp-* de publico.css, modo claro como la denuncia.
    «Reintentar» es un enlace a /denuncia: funciona sin JavaScript.
--}}
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
    <meta name="color-scheme" content="light">
    <meta name="theme-color" content="#355a63">
    <title>Sin conexión · Denuncia ciudadana · Municipalidad de Graneros</title>
    <style>
        :root { color-scheme: light; --sp-bg: #f7f8f9; --sp-sup: #ffffff; --sp-tinta: #161e22; --sp-gris: #677278; --sp-linea: #dde3e6; --sp-acc: #355a63; --sp-acc-d: #22424b; --sp-err: #ca3048; --sp-gob: #00404c; --sp-gob-tinta: #e8f1f2; }
        body { margin: 0; background: var(--sp-bg); color: var(--sp-tinta); font: 1.0625rem/1.5 system-ui, sans-serif; }
        .gob { background: var(--sp-gob); color: var(--sp-gob-tinta); font-size: .8125rem; padding: .75rem 1rem; }
        .gob b { font-weight: 500; }
        .franja { display: flex; height: 5px; }
        .franja span { flex: 1; }
        .cabecera { background: var(--sp-sup); border-bottom: 1px solid var(--sp-linea); padding: .75rem 1rem; line-height: 1.25; }
        .cabecera b { display: block; }
        .cabecera small { color: var(--sp-gris); }
        main { max-width: 36rem; margin: 0 auto; padding: 1.5rem 1rem; }
        h1 { font-size: 1.75rem; margin: 0 0 .75rem; }
        p { margin: 0 0 .75rem; }
        .gris { color: var(--sp-gris); }
        .botones { display: flex; flex-wrap: wrap; gap: .5rem; margin-top: 1rem; }
        a { display: inline-flex; align-items: center; justify-content: center; min-height: 44px; padding: 0 1rem; border-radius: .5rem; font-weight: 600; text-decoration: none; }
        a:focus-visible { outline: 3px solid var(--sp-acc); outline-offset: 3px; }
        .llamar { background: var(--sp-err); color: var(--sp-sup); }
        .reintentar { border: 1px solid var(--sp-acc); color: var(--sp-acc-d); background: var(--sp-sup); }
        footer { color: var(--sp-gris); font-size: .875rem; padding: 1rem; border-top: 1px solid var(--sp-linea); background: var(--sp-sup); margin-top: 2rem; }
    </style>
</head>
<body>
    <div class="gob"><b>Municipalidad de Graneros</b> / Seguridad Pública</div>
    {{-- Franja de siete colores del Estado de Chile (orden oficial): los mismos --sp-fr1…7 de publico.css. --}}
    <div class="franja" aria-hidden="true">
        <span style="background:#adcd60"></span><span style="background:#355a63"></span><span style="background:#eab02c"></span><span style="background:#c76421"></span><span style="background:#7ccbe1"></span><span style="background:#ca3048"></span><span style="background:#9c9b9b"></span>
    </div>
    <header class="cabecera"><b>Seguridad Pública</b><small>Ilustre Municipalidad de Graneros</small></header>
    <main>
        <h1>Sin conexión</h1>
        <p>No pudimos abrir la denuncia porque este teléfono no tiene internet en este momento.</p>
        <p class="gris">Nada de lo que escribas se guarda en el teléfono: cuando vuelva la señal, entra de nuevo y envía tu aviso.</p>
        <p><strong>Si es una emergencia, llama al 133.</strong></p>
        <p class="botones">
            <a class="llamar" href="tel:133">Llamar al 133</a>
            <a class="reintentar" href="/denuncia">Reintentar</a>
        </p>
    </main>
    <footer>Dirección de Seguridad Pública · Ilustre Municipalidad de Graneros</footer>
</body>
</html>
```

- [ ] **Step 6: El comentario de `PoliticaBase`**

En `app/Support/Csp/PoliticaBase.php`, reemplazar las líneas

```php
            // `worker-src 'self'` cubre al service worker de la PWA del vecino
            // (/vecino/sw.js, scope /vecino/, spec 2026-09-24 §7.4) y a la
            // lápida `/sw.js` de la PWA de terreno retirada, que desinstala al
            // worker viejo de los teléfonos que lo tengan. Ninguno necesita
            // nonce (no es un <script>): son del propio origen.
```

por

```php
            // `worker-src 'self'` cubre a los dos service workers del sistema
            // -el de la PWA del vecino (/vecino/sw.js, scope /vecino/, spec
            // 2026-09-24 §7.4) y el de la PWA de la denuncia (/denuncia-sw.js,
            // scope /denuncia, spec 2026-10-03 §3)- y a la lápida `/sw.js` de
            // la PWA de terreno retirada, que desinstala al worker viejo de los
            // teléfonos que lo tengan. Ninguno necesita nonce (no es un
            // <script>) ni enumerarse: son del propio origen.
```

- [ ] **Step 7: Verde**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t4 tests/Feature/Publico/PwaDeLaDenunciaTest.php tests/Feature/InertiaVaSoloDondeCorrespondeTest.php tests/Feature/Publico/DenunciaSinCacheTest.php tests/Feature/CabecerasDeSeguridadTest.php tests/Feature/PoliticaDeSpatieTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/Vecino/WorkerDelVecinoTest.php tests/Feature/RetiroDeLaPwaDeTerrenoTest.php`
Expected: todo PASS.

Run (fuera del sandbox): PHPStan (comando de la tabla «Cómo se corren los checks»).
Expected: `[OK] No errors`.

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t4 --pint`

- [ ] **Step 8: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add routes/denuncia-pwa.php bootstrap/app.php app/Http/Controllers/DenunciaPwaController.php resources/views/denuncia/sin-conexion.blade.php app/Support/Csp/PoliticaBase.php tests/Feature/Publico/PwaDeLaDenunciaTest.php tests/Feature/InertiaVaSoloDondeCorrespondeTest.php
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "PWA propia de la denuncia: manifiesto, worker y página sin conexión

/denuncia no era instalable: no tenía manifiesto. Tres rutas sin sesión (se
guardan en el teléfono, no pueden emitir cookie) con start_url y scope en
/denuncia, separadas de la PWA del vecino y sin interruptor, para que el
Blade de respaldo que hoy sirve producción también se pueda agregar al
inicio. El worker vive en la raíz porque desde /denuncia/ no podría cubrir
/denuncia sin barra."
```

---

### Task 5: Registro del worker desde el bundle público + candados de archivo [transcripción]

**Files:**
- Create: `resources/js/publico/lib/registro-del-worker.ts`
- Create: `resources/js/publico/lib/registro-del-worker.test.ts`
- Modify: `resources/js/publico/app.tsx` (dos líneas antes de `void createInertiaApp`)
- Modify: `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` (el primer `it`)
- Create: `tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php`

**Interfaces:**
- Consumes: `resources/denuncia/sw.js` (Tarea 3).
- Produces: `registrarCuandoCargue(ventana?, nav?)`, `registrarWorkerDeLaDenuncia(nav?, ventana?)`, `SCOPE_DE_LA_DENUNCIA = '/denuncia'`, `URL_DEL_WORKER_DE_LA_DENUNCIA = '/denuncia-sw.js'`. La Tarea 7 agrega una línea más a `app.tsx` justo encima de `registrarCuandoCargue();`.

- [ ] **Step 1: Escribir los tests que fallan**

Crear `resources/js/publico/lib/registro-del-worker.test.ts`:

```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import {
    SCOPE_DE_LA_DENUNCIA,
    URL_DEL_WORKER_DE_LA_DENUNCIA,
    registrarCuandoCargue,
    registrarWorkerDeLaDenuncia,
} from './registro-del-worker';

const ventanaSuelta = { self: window, top: window };

describe('registro del worker de la denuncia', () => {
    afterEach(() => {
        vi.restoreAllMocks();
    });

    it('registra /denuncia-sw.js con scope /denuncia explícito, sin barra final', async () => {
        const registro = {} as ServiceWorkerRegistration;
        const register = vi.fn().mockResolvedValue(registro);
        const nav = { serviceWorker: { register } } as unknown as Navigator;

        expect(await registrarWorkerDeLaDenuncia(nav, ventanaSuelta)).toBe(registro);
        expect(register).toHaveBeenCalledWith(URL_DEL_WORKER_DE_LA_DENUNCIA, { scope: SCOPE_DE_LA_DENUNCIA });
        expect(SCOPE_DE_LA_DENUNCIA).toBe('/denuncia');
        expect(URL_DEL_WORKER_DE_LA_DENUNCIA).toBe('/denuncia-sw.js');
    });

    it('dentro de un marco (la vista de demostración) no registra nada', async () => {
        const register = vi.fn();
        const nav = { serviceWorker: { register } } as unknown as Navigator;

        expect(await registrarWorkerDeLaDenuncia(nav, { self: window, top: {} as Window })).toBeNull();
        expect(register).not.toHaveBeenCalled();
    });

    it('sin service worker, o si el registro falla, sigue sin él', async () => {
        expect(await registrarWorkerDeLaDenuncia({} as Navigator, ventanaSuelta)).toBeNull();

        const nav = { serviceWorker: { register: vi.fn().mockRejectedValue(new Error('no')) } } as unknown as Navigator;
        expect(await registrarWorkerDeLaDenuncia(nav, ventanaSuelta)).toBeNull();
    });

    it('espera a load para no competir con el bundle, y registra enseguida si ya cargó', async () => {
        const register = vi.fn().mockResolvedValue({} as ServiceWorkerRegistration);
        const nav = { serviceWorker: { register } } as unknown as Navigator;

        vi.spyOn(document, 'readyState', 'get').mockReturnValue('loading');
        registrarCuandoCargue(window, nav);
        expect(register).not.toHaveBeenCalled();

        window.dispatchEvent(new Event('load'));
        await Promise.resolve();
        expect(register).toHaveBeenCalledTimes(1);

        vi.spyOn(document, 'readyState', 'get').mockReturnValue('complete');
        registrarCuandoCargue(window, nav);
        await Promise.resolve();
        expect(register).toHaveBeenCalledTimes(2);
    });
});
```

Crear `tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php`:

```php
<?php

declare(strict_types=1);

/**
 * Candados de ARCHIVO sobre la PWA de la denuncia (spec 2026-10-03 §3), como
 * los que ya leen el worker del vecino. Lección del incidente «SW cachea
 * páginas autenticadas»: un worker que guarda una navegación deja en el disco
 * del teléfono páginas con nonce, CSRF y el folio del vecino.
 */
function fuenteDelWorkerDeLaDenuncia(): string
{
    return (string) file_get_contents(resource_path('denuncia/sw.js'));
}

function cuerpoDeFuncionDelWorker(string $fuente, string $firma, string $cierre = "\n}\n"): string
{
    $inicio = strpos($fuente, $firma);
    expect($inicio)->not->toBeFalse("no está «{$firma}» en el worker de la denuncia");

    $fin = strpos($fuente, $cierre, (int) $inicio);
    expect($fin)->not->toBeFalse("no se encontró el final de «{$firma}»");

    return substr($fuente, (int) $inicio, (int) $fin - (int) $inicio);
}

it('el worker nunca guarda una respuesta de red: ni put ni addAll', function () {
    $fuente = fuenteDelWorkerDeLaDenuncia();

    expect(str_contains($fuente, '.put('))->toBeFalse('el worker de la denuncia hace cache.put: guardaría páginas con nonce, CSRF o folio');
    expect(str_contains($fuente, 'addAll('))->toBeFalse('el worker de la denuncia precachea una lista: sólo puede precachear la página sin conexión');
    expect(substr_count($fuente, '.add('))->toBe(1);
    expect($fuente)->toContain('add(SIN_CONEXION)')
        ->toContain("SIN_CONEXION = '/denuncia/sin-conexion'")
        ->toContain("CACHE = 'denuncia-v1'");
});

it('una navegación nunca se responde con la caché de esa misma petición', function () {
    $navegar = cuerpoDeFuncionDelWorker(fuenteDelWorkerDeLaDenuncia(), 'async function navegar(request)');

    expect(str_contains($navegar, 'match(request)'))->toBeFalse()
        ->and($navegar)->toContain('match(SIN_CONEXION)');

    $decidir = cuerpoDeFuncionDelWorker(fuenteDelWorkerDeLaDenuncia(), 'function decidir(url, request)');
    expect($decidir)->toContain("request.mode !== 'navigate'")
        ->toContain("request.method !== 'GET'")
        ->toContain("'X-Inertia'");
});

it('borra sólo sus propias cachés viejas y nunca las del vecino', function () {
    $fuente = fuenteDelWorkerDeLaDenuncia();

    expect(substr_count($fuente, 'caches.delete('))->toBe(1)
        ->and($fuente)->toContain("clave.startsWith('denuncia-') && clave !== CACHE");
    expect(str_contains($fuente, "startsWith('vecino"))->toBeFalse('el worker de la denuncia toca las cachés del vecino');
});

it('no carga código de nadie', function () {
    $fuente = fuenteDelWorkerDeLaDenuncia();

    expect(str_contains($fuente, 'importScripts'))->toBeFalse()
        ->and(str_contains($fuente, 'eval('))->toBeFalse()
        ->and(preg_match('#https?://#', $fuente))->toBe(0);
});

it('se registra con scope /denuncia desde el bundle público, tras load, y desde ningún otro sitio', function () {
    $registro = (string) file_get_contents(resource_path('js/publico/lib/registro-del-worker.ts'));

    expect($registro)->toContain("SCOPE_DE_LA_DENUNCIA = '/denuncia'")
        ->toContain("URL_DEL_WORKER_DE_LA_DENUNCIA = '/denuncia-sw.js'")
        ->toContain('scope: SCOPE_DE_LA_DENUNCIA');
    expect(str_contains($registro, "'/vecino/"))->toBeFalse('el registro de la denuncia nombra el worker del vecino');
    expect(str_contains($registro, "register('/sw.js'"))->toBeFalse();

    expect((string) file_get_contents(resource_path('js/publico/app.tsx')))->toContain('registrarCuandoCargue()');

    // /vecino/denuncia reexporta la misma página React, pero su bundle no
    // registra el worker de la denuncia: cada superficie registra el suyo.
    expect(str_contains((string) file_get_contents(resource_path('js/vecino/app.tsx')), 'publico/lib/registro-del-worker'))->toBeFalse();
});
```

En `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php`, reemplazar el docblock y el primer `it` (líneas 5-28) por:

```php
/**
 * Los ÚNICOS `serviceWorker.register` del repositorio son dos, uno por
 * superficie y cada uno con su scope: el del vecino ('/vecino/', spec
 * 2026-09-24 §7.1) y el de la denuncia ('/denuncia', spec 2026-10-03 §3).
 * Ninguna vista Blade registra un worker (CandadosDelEcosistemaTest) y ningún
 * guion registra uno con scope '/'.
 */
it('sólo los registros del vecino y de la denuncia llaman a serviceWorker.register', function () {
    $conRegistro = [];

    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(resource_path(), FilesystemIterator::SKIP_DOTS));

    foreach ($archivos as $archivo) {
        $ruta = $archivo->getPathname();

        if (! preg_match('/\.(ts|tsx|js|jsx|php)$/', $ruta) || str_contains($ruta, '.test.')) {
            continue;
        }

        if (str_contains((string) file_get_contents($ruta), 'serviceWorker.register(')) {
            $conRegistro[] = str_replace(resource_path().'/', '', $ruta);
        }
    }

    // Ordenado: el iterador recorre el disco en el orden que le toca.
    sort($conRegistro);

    expect($conRegistro)->toBe([
        'js/publico/lib/registro-del-worker.ts',
        'js/vecino/lib/registro-del-worker.ts',
    ]);
});
```

- [ ] **Step 2: Correrlos y verlos fallar**

Run: `npx vitest run resources/js/publico/lib/registro-del-worker.test.ts`
Expected: FAIL (el módulo no existe).

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t5 tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php`
Expected: FAIL en «se registra con scope /denuncia…» y en «sólo los registros del vecino y de la denuncia…».

- [ ] **Step 3: El registro**

Crear `resources/js/publico/lib/registro-del-worker.ts`:

```ts
/**
 * El registro del service worker de la PWA de la denuncia (spec 2026-10-03
 * §3). Scope '/denuncia' EXPLÍCITO y sin barra final: un worker servido en
 * /denuncia/sw.js tendría como scope máximo «/denuncia/», que NO cubre
 * «/denuncia», la URL que se instala; por eso el archivo vive en la raíz
 * (/denuncia-sw.js) y declara el prefijo. Nunca '/', que es el de la lápida
 * de terreno. PwaDelVecinoAcotadaTest y PwaDeLaDenunciaAcotadaTest cobran que
 * éste y el del vecino sean los únicos registros del repo.
 */
export const SCOPE_DE_LA_DENUNCIA = '/denuncia';
export const URL_DEL_WORKER_DE_LA_DENUNCIA = '/denuncia-sw.js';

/**
 * Dentro de un marco (la vista de demostración) no se registra nada: quedaría
 * instalado en el navegador de quien presenta. Con `top` inaccesible, se
 * asume marco.
 */
export function estaIncrustada(ventana: Pick<Window, 'self' | 'top'> = window): boolean {
    try {
        return ventana.self !== ventana.top;
    } catch {
        return true;
    }
}

export async function registrarWorkerDeLaDenuncia(
    nav: Navigator = navigator,
    ventana: Pick<Window, 'self' | 'top'> = window,
): Promise<ServiceWorkerRegistration | null> {
    if (estaIncrustada(ventana)) {
        return null;
    }

    if (!('serviceWorker' in nav)) {
        return null;
    }

    try {
        return await nav.serviceWorker.register(URL_DEL_WORKER_DE_LA_DENUNCIA, { scope: SCOPE_DE_LA_DENUNCIA });
    } catch {
        return null;
    }
}

/**
 * Registra DESPUÉS de `load`: el worker no compite con el bundle ni con las
 * teselas por la red del teléfono (publico-presupuesto.spec.ts mide el LCP de
 * /denuncia en 4G lenta). Si la página ya cargó, registra enseguida.
 */
export function registrarCuandoCargue(ventana: Window = window, nav: Navigator = navigator): void {
    if (ventana.document.readyState === 'complete') {
        void registrarWorkerDeLaDenuncia(nav, ventana);

        return;
    }

    ventana.addEventListener(
        'load',
        () => {
            void registrarWorkerDeLaDenuncia(nav, ventana);
        },
        { once: true },
    );
}
```

- [ ] **Step 4: Llamarlo desde el bundle**

En `resources/js/publico/app.tsx`, después de `import { resolverPagina } from './paginas';` agregar:

```ts
import { registrarCuandoCargue } from './lib/registro-del-worker';
```

y justo antes de `void createInertiaApp({` agregar:

```ts
// La PWA de la denuncia (spec 2026-10-03 §3): el worker se registra desde el
// bundle -nunca desde la vista (CandadosDelEcosistemaTest)- y recién tras
// `load`, para no competir con el bundle por la red del teléfono.
registrarCuandoCargue();

```

- [ ] **Step 5: Verde**

Run: `npx vitest run resources/js/publico` → PASS. Run: `npx tsc --noEmit` → exit 0.

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t5 tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/Vecino/CandadosDelWorkerDelVecinoTest.php`
Expected: todo PASS.

- [ ] **Step 6: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add resources/js/publico/lib/registro-del-worker.ts resources/js/publico/lib/registro-del-worker.test.ts resources/js/publico/app.tsx tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "Registrar el worker de la denuncia desde el bundle público, con scope /denuncia

El registro va en el bundle y tras load, nunca en una vista Blade ni antes del
primer pintado. Los candados que admitían un solo registro en el repo pasan a
admitir exactamente dos, uno por superficie, y uno nuevo lee el worker de la
denuncia como archivo: sin cache.put, sin importScripts, sólo sus cachés."
```

---

### Task 6: `<link rel="manifest">` en las dos vistas [transcripción]

**Files:**
- Modify: `resources/views/publico.blade.php` (`<head>`)
- Modify: `resources/views/denuncia/sin-javascript.blade.php` (`<head>`)
- Create: `tests/Feature/Publico/ManifiestoDeLaDenunciaEnlazadoTest.php`

**Interfaces:** consume la ruta `denuncia.manifiesto` (Tarea 4) y las vistas ya reescritas por la Tarea 2.

- [ ] **Step 1: Escribir el test que falla**

Crear `tests/Feature/Publico/ManifiestoDeLaDenunciaEnlazadoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

/**
 * Un <link rel="manifest"> no es JavaScript: el Blade de respaldo -lo que
 * sirve producción con `denuncia-en-react` apagada- se puede «agregar a
 * inicio» igual que la pantalla React (spec 2026-10-03 §3).
 */
uses(RefreshDatabase::class);

dataset('pantallas de la denuncia', [
    '/denuncia apagada' => ['/denuncia', false],
    '/denuncia/sin-javascript' => ['/denuncia/sin-javascript', false],
    '/denuncia encendida' => ['/denuncia', true],
]);

it('enlaza el manifiesto y el ícono de iOS', function (string $ruta, bool $encendida) {
    $encendida ? Feature::activate('denuncia-en-react') : Feature::deactivate('denuncia-en-react');

    $html = (string) $this->get($ruta)->assertOk()->getContent();

    expect($html)->toContain('<link rel="manifest" href="/denuncia/manifest.webmanifest">')
        ->toContain('<link rel="apple-touch-icon" href="/icons/icon-192.png">');
})->with('pantallas de la denuncia');

it('no enlaza el manifiesto del vecino ni registra ningún worker desde la vista', function (string $ruta, bool $encendida) {
    $encendida ? Feature::activate('denuncia-en-react') : Feature::deactivate('denuncia-en-react');

    $html = (string) $this->get($ruta)->assertOk()->getContent();

    expect(str_contains($html, '/vecino/manifest.webmanifest'))->toBeFalse("«{$ruta}» enlaza el manifiesto del vecino");
    expect(str_contains($html, 'serviceWorker.register('))->toBeFalse("«{$ruta}» registra un worker desde la vista: va en el bundle");
})->with('pantallas de la denuncia');
```

- [ ] **Step 2: Correrlo y verlo fallar**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t6 tests/Feature/Publico/ManifiestoDeLaDenunciaEnlazadoTest.php`
Expected: FAIL en «enlaza el manifiesto…» (3 casos).

- [ ] **Step 3: Los dos `<link>`**

En `resources/views/publico.blade.php`, después de `<meta name="theme-color" content="#355a63">` agregar:

```blade
    {{-- PWA instalable de la denuncia (spec 2026-10-03 §3): el manifiesto no
         depende del interruptor, y el worker lo registra el bundle, no esta vista. --}}
    <link rel="manifest" href="/denuncia/manifest.webmanifest">
    <link rel="apple-touch-icon" href="/icons/icon-192.png">
```

En `resources/views/denuncia/sin-javascript.blade.php`, después de `<meta name="theme-color" content="#355a63">` agregar:

```blade
    {{-- PWA instalable también sin JavaScript (spec 2026-10-03 §3): un <link>
         no es un script, así que este camino se «agrega a inicio» igual. --}}
    <link rel="manifest" href="/denuncia/manifest.webmanifest">
    <link rel="apple-touch-icon" href="/icons/icon-192.png">
```

- [ ] **Step 4: Verde**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t6 tests/Feature/Publico/ManifiestoDeLaDenunciaEnlazadoTest.php tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/Publico/DenunciaEnReactTest.php`
Expected: todo PASS.

- [ ] **Step 5: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add resources/views/publico.blade.php resources/views/denuncia/sin-javascript.blade.php tests/Feature/Publico/ManifiestoDeLaDenunciaEnlazadoTest.php
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "Enlazar el manifiesto de la denuncia en los dos caminos

Un <link rel=manifest> no es JavaScript: el Blade de respaldo que sirve
producción se puede agregar a la pantalla de inicio igual que la pantalla
React, con el ícono de iOS incluido."
```

---

### Task 7: «Instalar la app» en el lateral (React) [transcripción]

**Files:**
- Create: `resources/js/publico/lib/instalacion.ts`
- Create: `resources/js/publico/lib/instalacion.test.ts`
- Create: `resources/js/publico/lib/useInstalacion.ts`
- Create: `resources/js/publico/components/denuncia/InstalarLaApp.tsx`
- Create: `resources/js/publico/components/denuncia/InstalarLaApp.test.tsx`
- Modify: `resources/js/publico/pages/Denuncia.tsx` (prop `lateral`)
- Modify: `resources/js/publico/app.tsx` (una línea antes de `registrarCuandoCargue();`)

**Interfaces:**
- Consumes: `Marco` con `lateral` (Tarea 1); `app.tsx` con `registrarCuandoCargue()` (Tarea 5).
- Produces: `capturarInstalacion(w)`, `estadoDeInstalacion(w): 'disponible' | 'ios' | 'nada'`, `pedirInstalacion()`, `useInstalacion()`, `<InstalarLaApp />`.

- [ ] **Step 1: Escribir los tests que fallan**

Crear `resources/js/publico/lib/instalacion.test.ts`:

```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { capturarInstalacion, estadoDeInstalacion, olvidarCapturaParaPruebas, pedirInstalacion } from './instalacion';

const ANDROID_CHROME = 'Mozilla/5.0 (Linux; Android 14; SM-A146M) AppleWebKit/537.36 Chrome/128.0 Mobile Safari/537.36';
const IPHONE = 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 Version/17.5 Mobile/15E148 Safari/604.1';

function eventoDeInstalacion(eleccion: 'accepted' | 'dismissed' = 'accepted') {
    const evento = new Event('beforeinstallprompt', { cancelable: true }) as Event & {
        prompt: ReturnType<typeof vi.fn>;
        userChoice: Promise<{ outcome: string; platform: string }>;
    };
    evento.prompt = vi.fn(() => Promise.resolve());
    evento.userChoice = Promise.resolve({ outcome: eleccion, platform: 'web' });

    return evento;
}

function navegador(ua: string): void {
    vi.spyOn(window.navigator, 'userAgent', 'get').mockReturnValue(ua);
}

afterEach(() => {
    olvidarCapturaParaPruebas();
    vi.restoreAllMocks();
});

describe('la captura es el opt-in de la superficie', () => {
    it('sin capturar (otra superficie reexporta la página) el estado es siempre nada', () => {
        navegador(IPHONE);

        expect(estadoDeInstalacion(window)).toBe('nada');
    });

    it('capturado y sin evento, en Android no ofrece nada', () => {
        navegador(ANDROID_CHROME);
        capturarInstalacion(window);

        expect(estadoDeInstalacion(window)).toBe('nada');
    });

    it('cancela el aviso del navegador, guarda el evento y ofrece instalar', () => {
        navegador(ANDROID_CHROME);
        capturarInstalacion(window);
        const evento = eventoDeInstalacion();

        window.dispatchEvent(evento);

        expect(evento.defaultPrevented).toBe(true);
        expect(evento.prompt).not.toHaveBeenCalled();
        expect(estadoDeInstalacion(window)).toBe('disponible');
    });

    it('prompt() sólo corre al pedirlo y el evento no se reutiliza', async () => {
        capturarInstalacion(window);
        const evento = eventoDeInstalacion('dismissed');
        window.dispatchEvent(evento);

        expect(await pedirInstalacion()).toBe('dismissed');
        expect(evento.prompt).toHaveBeenCalledTimes(1);
        expect(estadoDeInstalacion(window)).toBe('nada');
        expect(await pedirInstalacion()).toBe('sin-evento');
    });

    it('tras appinstalled no ofrece nada más', () => {
        capturarInstalacion(window);
        window.dispatchEvent(eventoDeInstalacion());
        window.dispatchEvent(new Event('appinstalled'));

        expect(estadoDeInstalacion(window)).toBe('nada');
    });

    it('capturar dos veces no duplica los oyentes', () => {
        capturarInstalacion(window);
        capturarInstalacion(window);
        const evento = eventoDeInstalacion();
        let avisos = 0;
        window.addEventListener('beforeinstallprompt', () => avisos++);

        window.dispatchEvent(evento);

        expect(avisos).toBe(1);
        expect(estadoDeInstalacion(window)).toBe('disponible');
    });
});

describe('iOS y modo app', () => {
    it('en iPhone (sin beforeinstallprompt) muestra el camino de Safari', () => {
        navegador(IPHONE);
        capturarInstalacion(window);

        expect(estadoDeInstalacion(window)).toBe('ios');
    });

    it('ya instalada (display-mode: standalone) no ofrece nada aunque haya evento', () => {
        const original = window.matchMedia;
        Object.defineProperty(window, 'matchMedia', { configurable: true, value: vi.fn().mockReturnValue({ matches: true }) });
        try {
            capturarInstalacion(window);
            window.dispatchEvent(eventoDeInstalacion());

            expect(estadoDeInstalacion(window)).toBe('nada');
        } finally {
            Object.defineProperty(window, 'matchMedia', { configurable: true, value: original });
        }
    });
});
```

Crear `resources/js/publico/components/denuncia/InstalarLaApp.test.tsx`:

```tsx
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { act } from 'react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { capturarInstalacion, olvidarCapturaParaPruebas } from '../../lib/instalacion';
import { InstalarLaApp } from './InstalarLaApp';

const IPHONE = 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_5 like Mac OS X) AppleWebKit/605.1.15 Version/17.5 Mobile/15E148 Safari/604.1';

function eventoDeInstalacion() {
    const evento = new Event('beforeinstallprompt', { cancelable: true }) as Event & {
        prompt: ReturnType<typeof vi.fn>;
        userChoice: Promise<{ outcome: string; platform: string }>;
    };
    evento.prompt = vi.fn(() => Promise.resolve());
    evento.userChoice = Promise.resolve({ outcome: 'accepted', platform: 'web' });

    return evento;
}

afterEach(() => {
    olvidarCapturaParaPruebas();
    vi.restoreAllMocks();
});

describe('«Instalar la app» en el lateral de la denuncia', () => {
    it('sin captura (como en /vecino/denuncia, que reexporta la página) no pinta nada', () => {
        vi.spyOn(window.navigator, 'userAgent', 'get').mockReturnValue(IPHONE);

        const { container } = render(<InstalarLaApp />);

        expect(container.innerHTML).toBe('');
    });

    it('con beforeinstallprompt ofrece el botón y prompt() sólo corre con el toque', async () => {
        capturarInstalacion(window);
        render(<InstalarLaApp />);
        const evento = eventoDeInstalacion();

        await act(async () => {
            window.dispatchEvent(evento);
        });

        const boton = await screen.findByRole('button', { name: 'Instalar la app' });
        expect(evento.prompt).not.toHaveBeenCalled();
        expect(screen.getByRole('heading', { name: 'Instalar la app', level: 2 })).not.toBeNull();

        fireEvent.click(boton);

        await waitFor(() => expect(evento.prompt).toHaveBeenCalledTimes(1));
    });

    it('en iPhone muestra el camino de Safari en vez del botón', () => {
        vi.spyOn(window.navigator, 'userAgent', 'get').mockReturnValue(IPHONE);
        capturarInstalacion(window);

        render(<InstalarLaApp />);

        expect(screen.getByText('En iPhone: botón Compartir → Agregar a inicio.')).not.toBeNull();
        expect(screen.queryByRole('button')).toBeNull();
    });

    it('ya instalada (display-mode: standalone) no pinta nada', async () => {
        const original = window.matchMedia;
        Object.defineProperty(window, 'matchMedia', { configurable: true, value: vi.fn().mockReturnValue({ matches: true }) });
        try {
            capturarInstalacion(window);
            const { container } = render(<InstalarLaApp />);

            await act(async () => {
                window.dispatchEvent(eventoDeInstalacion());
            });

            expect(container.innerHTML).toBe('');
        } finally {
            Object.defineProperty(window, 'matchMedia', { configurable: true, value: original });
        }
    });
});
```

- [ ] **Step 2: Correrlos y verlos fallar**

Run: `npx vitest run resources/js/publico/lib/instalacion.test.ts resources/js/publico/components/denuncia/InstalarLaApp.test.tsx`
Expected: FAIL (módulos inexistentes).

- [ ] **Step 3: La lógica**

Crear `resources/js/publico/lib/instalacion.ts`:

```ts
/**
 * «Instalar la app» de la denuncia (spec 2026-10-03 §3). Hermano de
 * resources/js/vecino/lib/instalar.ts, con estado PROPIO: las dos superficies
 * no comparten módulo ni ventana capturada.
 *
 * Chrome, Edge y Android avisan con `beforeinstallprompt`; se cancela el aviso
 * del navegador y se guarda el evento: el botón del lateral llama a `prompt()`
 * sólo con el toque del vecino. iOS no tiene el evento: ahí se muestra el
 * texto «Compartir → Agregar a inicio». Ya instalada (`display-mode:
 * standalone`) o tras `appinstalled`, nada.
 *
 * La captura (`capturarInstalacion`, desde app.tsx) es además el OPT-IN de la
 * superficie: /vecino/denuncia reexporta la misma página React y su bundle no
 * captura nada por este módulo, así que ahí el estado es siempre `nada` y el
 * lateral no ofrece instalar una app que no es la suya.
 */
interface EventoAntesDeInstalar extends Event {
    prompt: () => Promise<void>;
    userChoice: Promise<{ outcome: 'accepted' | 'dismissed'; platform: string }>;
}

export type EstadoDeInstalacion = 'disponible' | 'ios' | 'nada';
export type ResultadoDeInstalacion = 'accepted' | 'dismissed' | 'sin-evento';

let eventoGuardado: EventoAntesDeInstalar | null = null;
let instalada = false;
let ventanaCapturada: Window | null = null;
const oyentes = new Set<() => void>();

function avisar(): void {
    oyentes.forEach((oyente) => oyente());
}

function alLlegarElAviso(evento: Event): void {
    evento.preventDefault();
    eventoGuardado = evento as EventoAntesDeInstalar;
    avisar();
}

function alInstalarse(): void {
    eventoGuardado = null;
    instalada = true;
    avisar();
}

export function capturarInstalacion(w: Window = window): void {
    if (ventanaCapturada === w) {
        return;
    }

    ventanaCapturada = w;
    w.addEventListener('beforeinstallprompt', alLlegarElAviso);
    w.addEventListener('appinstalled', alInstalarse);
}

export function suscribirseALaInstalacion(oyente: () => void): () => void {
    oyentes.add(oyente);

    return () => {
        oyentes.delete(oyente);
    };
}

export function estaEnModoApp(w: Window = window): boolean {
    const standalone = (w.navigator as Navigator & { standalone?: boolean }).standalone === true;

    return standalone || w.matchMedia?.('(display-mode: standalone)').matches === true;
}

/** El iPad moderno se presenta como Mac: se distingue por la pantalla táctil. */
export function esIos(ua: string, toques = 0): boolean {
    return /iPhone|iPad|iPod/.test(ua) || (/Macintosh/.test(ua) && toques > 1);
}

export function estadoDeInstalacion(w: Window = window): EstadoDeInstalacion {
    if (ventanaCapturada !== w || instalada || estaEnModoApp(w)) {
        return 'nada';
    }

    if (eventoGuardado) {
        return 'disponible';
    }

    return esIos(w.navigator.userAgent, w.navigator.maxTouchPoints) ? 'ios' : 'nada';
}

/** Sólo desde el manejador de un toque: el evento vale una vez y se descarta. */
export async function pedirInstalacion(): Promise<ResultadoDeInstalacion> {
    const evento = eventoGuardado;

    if (!evento) {
        return 'sin-evento';
    }

    eventoGuardado = null;
    avisar();
    await evento.prompt();
    const { outcome } = await evento.userChoice;

    return outcome;
}

export function olvidarCapturaParaPruebas(): void {
    if (ventanaCapturada) {
        ventanaCapturada.removeEventListener('beforeinstallprompt', alLlegarElAviso);
        ventanaCapturada.removeEventListener('appinstalled', alInstalarse);
    }

    ventanaCapturada = null;
    eventoGuardado = null;
    instalada = false;
    oyentes.clear();
}
```

Crear `resources/js/publico/lib/useInstalacion.ts`:

```ts
import { useSyncExternalStore } from 'react';
import { estadoDeInstalacion, suscribirseALaInstalacion, type EstadoDeInstalacion } from './instalacion';

/** El estado de instalación como store externo: cambia con `beforeinstallprompt`, `appinstalled` y `prompt()`. */
export function useInstalacion(): EstadoDeInstalacion {
    return useSyncExternalStore(suscribirseALaInstalacion, () => estadoDeInstalacion(), () => 'nada');
}
```

Crear `resources/js/publico/components/denuncia/InstalarLaApp.tsx`:

```tsx
import { pedirInstalacion } from '../../lib/instalacion';
import { useInstalacion } from '../../lib/useInstalacion';

/*
 * «Instalar la app» (spec 2026-10-03 §3), al final del lateral: en escritorio
 * a la derecha, en el teléfono debajo del formulario. Tres casos según
 * `useInstalacion`: `disponible` (botón; el aviso del navegador sólo se abre
 * con el toque), `ios` (Safari no tiene el evento: el camino a mano) y `nada`
 * (ya instalada, o una superficie que no capturó: /vecino/denuncia).
 */
export function InstalarLaApp() {
    const estado = useInstalacion();

    if (estado === 'nada') {
        return null;
    }

    return (
        <section aria-labelledby="denuncia-instalar" className="rounded-xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] p-4 shadow-sm">
            <h2 id="denuncia-instalar" className="font-semibold text-[var(--sp-tinta)]">Instalar la app</h2>
            <p className="mt-1 text-sm text-[var(--sp-gris)]">Ten la denuncia a un toque en tu teléfono, sin abrir el navegador.</p>
            {estado === 'disponible' ? (
                <button
                    type="button"
                    onClick={() => void pedirInstalacion()}
                    className="mt-3 inline-flex min-h-11 w-full items-center justify-center rounded-lg bg-[var(--sp-acc)] px-4 text-sm font-semibold text-[var(--sp-sup)] transition-colors duration-150 hover:bg-[var(--sp-acc-d)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
                >
                    Instalar la app
                </button>
            ) : (
                <p className="mt-2 text-sm text-[var(--sp-tinta)]">En iPhone: botón Compartir → Agregar a inicio.</p>
            )}
        </section>
    );
}
```

- [ ] **Step 4: Enchufarlo**

En `resources/js/publico/pages/Denuncia.tsx`:

- después de `import { Formulario } from '../components/denuncia/Formulario';` agregar `import { InstalarLaApp } from '../components/denuncia/InstalarLaApp';`
- en el `<Marco …>` agregar la prop `lateral={<InstalarLaApp />}`, quedando:

```tsx
        <Marco
            urlSitio={formulario.urlSitio}
            urlIngreso={formulario.urlIngreso}
            urlConsulta={formulario.urlConsulta}
            confirmacion={recibida !== null}
            lateral={<InstalarLaApp />}
        >
```

En `resources/js/publico/app.tsx`:

- después de `import { registrarCuandoCargue } from './lib/registro-del-worker';` agregar `import { capturarInstalacion } from './lib/instalacion';`
- justo antes de `registrarCuandoCargue();` agregar:

```ts
// Antes de montar: Chrome puede disparar `beforeinstallprompt` antes de que la
// página exista y, sin oyente, el evento se pierde. Capturarlo acá es además
// lo que hace que el lateral ofrezca «Instalar la app» SÓLO en esta superficie.
capturarInstalacion(window);
```

- [ ] **Step 5: Verde**

Run: `npx vitest run resources/js/publico` → todo PASS (`Denuncia.test.tsx` incluido: sin captura, `InstalarLaApp` no pinta nada).
Run: `npx tsc --noEmit` → exit 0.
Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t5 tests/Feature/Publico/PwaDeLaDenunciaAcotadaTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php` → PASS (el candado de paridad lee `Formulario.tsx`, que no cambia).

- [ ] **Step 6: Commit**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add resources/js/publico/lib/instalacion.ts resources/js/publico/lib/instalacion.test.ts resources/js/publico/lib/useInstalacion.ts resources/js/publico/components/denuncia/InstalarLaApp.tsx resources/js/publico/components/denuncia/InstalarLaApp.test.tsx resources/js/publico/pages/Denuncia.tsx resources/js/publico/app.tsx
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "Botón «Instalar la app» en el lateral de la denuncia

Chrome y Android avisan con beforeinstallprompt; se guarda el evento y el aviso
sólo se abre con el toque del vecino. En iPhone se muestra el camino de Safari
y ya instalada no se ofrece nada. La captura es el opt-in de la superficie:
/vecino/denuncia reexporta la misma página y no debe ofrecer esta app."
```

---

### Task 8: `CLAUDE.md` y `CHANGELOG.md` [transcripción]

**Files:**
- Modify: `CLAUDE.md` (dos párrafos del service worker único + una sección nueva)
- Modify: `CHANGELOG.md` (dos entradas bajo `## [Sin publicar]`)

- [ ] **Step 1: El párrafo de «Restricciones que no se negocian»**

En `CLAUDE.md`, reemplazar exactamente:

```
  con Bearer, sin props, sin sesión ni Ziggy (ver «App de terreno» al final). El único service
  worker que se registra en todo el sistema, aparte de la lápida `public/sw.js`, es
  `/vecino/sw.js` con `scope: '/vecino/'`, registrado sólo por
  `resources/js/vecino/lib/registro-del-worker.ts` (bundle del vecino, que carga únicamente
  `vecino.blade.php`): `tests/Feature/CandadosDelEcosistemaTest.php` recorre todas las vistas Blade y
  falla ante cualquier registro en ellas, y `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` recorre
  `resources/**` y sólo admite ese archivo.
```

por:

```
  con Bearer, sin props, sin sesión ni Ziggy (ver «App de terreno» al final). Los únicos service
  workers que se registran en todo el sistema, aparte de la lápida `public/sw.js`, son dos:
  `/vecino/sw.js` con `scope: '/vecino/'` (registrado sólo por
  `resources/js/vecino/lib/registro-del-worker.ts`, bundle del vecino) y `/denuncia-sw.js` con
  `scope: '/denuncia'` (registrado sólo por `resources/js/publico/lib/registro-del-worker.ts`, bundle
  público; ver «Marca, dos columnas y PWA instalable»). Ninguna vista Blade registra nada:
  `tests/Feature/CandadosDelEcosistemaTest.php` recorre todas las vistas y falla ante cualquier
  registro en ellas, y `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` recorre `resources/**` y sólo
  admite esos dos archivos.
```

- [ ] **Step 2: El párrafo de «PWA del vecino»**

Reemplazar exactamente:

```
- El único service worker que se registra en todo el sistema, aparte de la lápida `public/sw.js`
  de la PWA de terreno retirada (ver «App de terreno»), es `/vecino/sw.js` con
  `scope: '/vecino/'`, registrado sólo por `resources/js/vecino/lib/registro-del-worker.ts` (el
  bundle que carga `vecino.blade.php`; la vista misma no llama a `serviceWorker.register`).
  `tests/Feature/CandadosDelEcosistemaTest.php` recorre TODAS las vistas Blade del repo y falla si
  aparece un registro en ellas, y `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` recorre
  `resources/**` y sólo admite ese archivo.
```

por:

```
- Los únicos service workers que se registran en todo el sistema, aparte de la lápida
  `public/sw.js` de la PWA de terreno retirada (ver «App de terreno»), son éste -`/vecino/sw.js`
  con `scope: '/vecino/'`, registrado sólo por `resources/js/vecino/lib/registro-del-worker.ts` (el
  bundle que carga `vecino.blade.php`; la vista misma no llama a `serviceWorker.register`)- y el
  de la PWA de la denuncia (`/denuncia-sw.js`, `scope: '/denuncia'`, ver «Marca, dos columnas y PWA
  instalable»): scopes distintos, cachés con prefijos distintos (`vecino-shell-` / `denuncia-`),
  ninguno toca las del otro. `tests/Feature/CandadosDelEcosistemaTest.php` recorre TODAS las vistas
  Blade del repo y falla si aparece un registro en ellas, y
  `tests/Feature/Vecino/PwaDelVecinoAcotadaTest.php` recorre `resources/**` y sólo admite esos dos
  archivos.
```

- [ ] **Step 3: La sección nueva**

Insertar justo antes de la línea `# App de terreno (APK, React sin Inertia; Fase 3, 2026-09)`:

```
## Marca, dos columnas y PWA instalable (2026-10-03)

Spec `docs/superpowers/specs/2026-10-03-denuncia-responsiva-pwa-design.md`; plan
`docs/superpowers/plans/2026-10-03-denuncia-responsiva-pwa.md`.

- **La marca de Graneros va en los dos caminos.** `Marco.tsx` (React) y `x-denuncia.marco`
  (`resources/views/components/denuncia/marco.blade.php`, lo que usan `denuncia/sin-javascript.blade.php`
  y el `<noscript>` de `publico.blade.php`) son espejos: mismos textos, mismos tokens `--sp-*`, misma
  grilla. `tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php` falla si cambia uno solo.
  `publico.css` escanea el componente Blade (`@source`): sin esa línea sus clases no se generan.
- **Escritorio en dos columnas** (≥ 1024 px): `lg:grid-cols-[minmax(0,1fr)_20rem]`; a la derecha el
  aviso del 133 y el lateral (`<aside aria-label="Información de la denuncia">`, pegajoso bajo la
  cabecera). En el teléfono todo se apila en el orden del DOM: Hero, 133, formulario, lateral. El 133
  existe UNA vez y lo mueve la grilla, no una copia. `scroll-margin-top` en los controles para que el
  foco no quede bajo la cabecera pegajosa (WCAG 2.4.11).
- **PWA propia de la denuncia**, separada de la del vecino y SIN interruptor: `GET
  /denuncia/manifest.webmanifest` (`start_url` y `scope` `/denuncia`), `GET /denuncia-sw.js` (sirve
  `resources/denuncia/sw.js`; vive en la raíz porque un worker en `/denuncia/sw.js` no podría cubrir
  `/denuncia` sin barra) y `GET /denuncia/sin-conexion` (estática: sin sesión, sin nonce, sin CSRF,
  con el 133 y «Reintentar» → `/denuncia`). Rutas en `routes/denuncia-pwa.php`, cargado desde
  `bootstrap/app.php`, SIN el grupo `web` (se guardan en el teléfono: no pueden emitir Set-Cookie), con
  `throttle:lectura-publica`. El worker **nunca hace `cache.put` de una respuesta de red**: precachea
  sólo la página sin conexión y la sirve cuando una navegación GET dentro de `/denuncia` falla sin red;
  POST, `/denuncia/calles`, assets e Inertia no se interceptan. Lo cobran
  `tests/Feature/Publico/PwaDeLaDenunciaTest.php` (HTTP), `PwaDeLaDenunciaAcotadaTest.php` (archivo)
  y `tests/js/sw-de-la-denuncia.test.js` (el worker ejecutado en `node:vm`). El Blade no registra nada:
  el registro va en el bundle (`resources/js/publico/lib/registro-del-worker.ts`, tras `load`).
  «Instalar la app» (`components/denuncia/InstalarLaApp.tsx`, `lib/instalacion.ts`) sólo aparece en la
  superficie que llamó a `capturarInstalacion()` (el bundle público): en `/vecino/denuncia`, que
  reexporta la misma página, no se ofrece.
- Verificación en vivo desde un worktree: no hay stack de worktree; se levanta con `docker run`
  (base y puerto propios) y Playwright apunta con `BASE_URL` y `E2E_CONTENEDOR` (ver el plan, Tarea 9).

```

- [ ] **Step 4: `CHANGELOG.md`**

Bajo `## [Sin publicar]` → `### Cambiado`, agregar como PRIMER bullet (antes de «**El mapa operativo vive sólo en la consola.**»):

```
- **La denuncia ciudadana con la marca de Graneros en los dos caminos y en dos columnas en escritorio**
  (spec `docs/superpowers/specs/2026-10-03-denuncia-responsiva-pwa-design.md`). El Blade sin JavaScript
  -lo que sirve `/denuncia` con `denuncia-en-react` apagada, como hoy en producción- deja de verse como
  una columna de teléfono con un emoji: lleva la barra de gobierno, el escudo, la franja, la cabecera con
  «Denunciar» / «Acceso funcionarios» y el pie con la Ley 21.719, igual que la pantalla React. Desde
  1024 px las dos pantallas son dos columnas: formulario a la izquierda; aviso del 133, «Cómo funciona» y
  «¿Ya tienes un folio?» a la derecha. En el teléfono se apila como siempre.
```

Bajo `### Agregado`, agregar como PRIMER bullet (antes de «**Demo guiada completa**»):

```
- **La denuncia se puede instalar en el teléfono** («Agregar a inicio»), con JavaScript o sin él:
  manifiesto propio (`/denuncia/manifest.webmanifest`, `start_url` `/denuncia`), separado de la PWA del
  vecino y sin interruptor, y un service worker (`/denuncia-sw.js`, scope `/denuncia`) que sólo hace una
  cosa: si se abre la denuncia sin señal, muestra una página «Sin conexión» con el 133 y «Reintentar».
  Nunca guarda en el teléfono una página con datos (ni nonce, ni token, ni folio). En la pantalla React,
  «Instalar la app» en el lateral (Chrome/Android) o el camino de Safari en iPhone.
```

- [ ] **Step 5: Verde y commit**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t6 tests/Feature/DocumentacionAlDiaTest.php`
Expected: PASS.

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add CLAUDE.md CHANGELOG.md
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "Documentar la marca común, las dos columnas y la PWA de la denuncia

CLAUDE.md decía que el único worker del sistema era el del vecino: ahora son
dos, con scopes y cachés separados, y el párrafo lo dice. El CHANGELOG anota
lo que cambia para quien opera: el respaldo Blade ya sale con marca y la
denuncia se puede agregar a inicio."
```

---

### Task 9: E2E nuevo y verificación en vivo desde el worktree [integración]

**Files:**
- Create: `e2e/tests/publico-denuncia-pwa.spec.ts`
- Modify: `e2e/tests/publico-accesibilidad.spec.ts` (la lista `PAGINAS` y el caso «la denuncia sin JavaScript se completa sólo con el teclado»)
- Modify: `e2e/tests/publico-comprobante.spec.ts:114`

**Quién hace qué:** el spec y los retoques los escribe el implementador (Steps 1-3). Levantar el stack del worktree (Step 4) y correr Playwright (Step 5) **lo hace el orquestador, fuera del sandbox**: necesita Docker, el puerto `127.0.0.1:8099` del host (invisible desde el sandbox: Playwright levantaría `php artisan serve` en el host y daría 500 por `db`) y la red del compose del principal. No hay forma hecha de levantar un stack para un worktree (desvío 13) y copiar archivos al principal NO es aceptable mientras otra sesión trabaje ahí.

- [ ] **Step 1: El spec nuevo**

Crear `e2e/tests/publico-denuncia-pwa.spec.ts`:

```ts
import { expect, test, type Page } from '@playwright/test';

import { detallarContraste, textosSinContraste } from './contraste';
import { enLaAplicacion } from './tinker';
import { violacionesDeAxe } from './vecino';

/**
 * La denuncia con marca, dos columnas y PWA (spec 2026-10-03), medida en un
 * navegador de verdad y en LAS DOS posiciones del interruptor `denuncia-en-react`:
 * apagada es lo que hay en producción (el Blade sin JavaScript) y encendida es
 * la pantalla React. Lo que se afirma es lo que ninguna prueba de PHP puede ver:
 * dónde quedan las columnas, el contraste pintado, el foco bajo la cabecera
 * pegajosa, el manifiesto que el navegador lee y el worker sirviendo la página
 * sin conexión con la red cortada.
 *
 * El interruptor se deja APAGADO al terminar: la rama se entrega así.
 */
test.use({ storageState: { cookies: [], origins: [] } });

const MODOS = [
  { modo: 'light' as const, nombre: 'claro' },
  { modo: 'dark' as const, nombre: 'oscuro' },
];

const ANCHOS = [
  { ancho: 1440, alto: 900, nombre: 'escritorio' },
  { ancho: 390, alto: 844, nombre: 'teléfono' },
];

function interruptor(estado: 'encendida' | 'apagada'): void {
  const metodo = estado === 'encendida' ? 'activate' : 'deactivate';
  enLaAplicacion(`Laravel\\Pennant\\Feature::${metodo}("denuncia-en-react"); echo "ok";`);
}

/** Capturas para la revisión (desktop/móvil × claro/oscuro) sólo si se pide una carpeta. */
async function capturar(page: Page, nombre: string): Promise<void> {
  const carpeta = process.env.CAPTURAS_DENUNCIA_PWA;

  if (carpeta) {
    await page.screenshot({ path: `${carpeta}/${nombre}.png`, fullPage: true });
  }
}

for (const estado of ['apagada', 'encendida'] as const) {
  test.describe(`/denuncia con denuncia-en-react ${estado}`, () => {
    test.beforeAll(() => interruptor(estado));
    test.afterAll(() => interruptor('apagada'));

    test('escritorio en dos columnas; teléfono en una, con el 133 antes del formulario', async ({ page }) => {
      await page.setViewportSize({ width: 1440, height: 900 });
      await page.goto('/denuncia');
      await page.waitForLoadState('networkidle');

      // Una sola marca, un solo 133, un solo main.
      expect(await page.locator('a[href="tel:133"]').count()).toBe(1);
      expect(await page.locator('main').count()).toBe(1);
      await expect(page.getByRole('link', { name: 'Escudo de Graneros Municipalidad de Graneros' })).toBeVisible();

      const lateral = page.getByRole('complementary', { name: 'Información de la denuncia' });
      const formulario = page.locator('form').first();
      const [cajaLateral, cajaFormulario] = await Promise.all([lateral.boundingBox(), formulario.boundingBox()]);

      expect(cajaLateral, 'no hay lateral').not.toBeNull();
      expect(cajaFormulario, 'no hay formulario').not.toBeNull();
      // A la derecha del formulario y de 20rem (320 px) de ancho.
      expect(cajaLateral!.x).toBeGreaterThan(cajaFormulario!.x + cajaFormulario!.width - 1);
      expect(Math.abs(cajaLateral!.width - 320)).toBeLessThan(2);

      await page.setViewportSize({ width: 390, height: 844 });
      const [movilLateral, movilFormulario, movil133] = await Promise.all([
        lateral.boundingBox(),
        formulario.boundingBox(),
        page.locator('a[href="tel:133"]').boundingBox(),
      ]);

      // Apilado: el 133 arriba del formulario, el lateral debajo.
      expect(movil133!.y).toBeLessThan(movilFormulario!.y);
      expect(movilLateral!.y).toBeGreaterThan(movilFormulario!.y + movilFormulario!.height - 1);
    });

    for (const { modo, nombre: enModo } of MODOS) {
      for (const { ancho, alto, nombre: enAncho } of ANCHOS) {
        test(`contraste y captura (${enModo}, ${enAncho})`, async ({ page }) => {
          await page.emulateMedia({ colorScheme: modo });
          await page.setViewportSize({ width: ancho, height: alto });
          await page.goto('/denuncia');
          await page.waitForLoadState('networkidle');

          // Modo sólo claro: con `dark` el fondo sigue siendo el claro de .sp-scope.
          const fondo = await page.evaluate(() => getComputedStyle(document.querySelector('.sp-scope')!).backgroundColor);
          expect(fondo).toBe('rgb(247, 248, 249)');

          const hallazgos = await textosSinContraste(page);
          expect(hallazgos, `Textos sin contraste en /denuncia (${estado}, ${enModo}, ${ancho}px):${detallarContraste(hallazgos)}`).toEqual([]);

          await capturar(page, `denuncia-${estado}-${enAncho}-${enModo}`);
        });
      }

      test(`axe no encuentra violaciones WCAG 2.2 AA (${enModo})`, async ({ page }) => {
        await page.emulateMedia({ colorScheme: modo });
        await page.setViewportSize({ width: 1440, height: 900 });
        await page.goto('/denuncia');
        await page.waitForLoadState('networkidle');

        const violaciones = await violacionesDeAxe(page);
        expect(violaciones, `axe en /denuncia (${estado}, ${enModo}):\n  ${violaciones.join('\n  ')}`).toEqual([]);
      });
    }

    test('no obliga a scroll horizontal a 320 px', async ({ page }) => {
      await page.setViewportSize({ width: 320, height: 700 });
      await page.goto('/denuncia');
      await page.waitForLoadState('networkidle');

      const { scroll, visible } = await page.evaluate(() => ({
        scroll: document.documentElement.scrollWidth,
        visible: document.documentElement.clientWidth,
      }));

      expect(scroll, `a 320 px la página mide ${scroll}px (visible ${visible}px)`).toBeLessThanOrEqual(visible);
    });

    test('el foco no queda escondido bajo la cabecera pegajosa', async ({ page }) => {
      await page.setViewportSize({ width: 390, height: 600 });
      await page.goto('/denuncia');
      await page.waitForLoadState('networkidle');

      // Un campo del final del formulario: al enfocarlo el navegador desplaza.
      const telefono = page.getByLabel(/tu teléfono/i);
      await telefono.focus();
      await expect(telefono).toBeFocused();

      const { arribaDelCampo, abajoDeLaCabecera } = await page.evaluate(() => {
        const campo = document.activeElement as HTMLElement;
        const cabecera = document.querySelector('header.sticky') as HTMLElement;

        return {
          arribaDelCampo: campo.getBoundingClientRect().top,
          abajoDeLaCabecera: cabecera.getBoundingClientRect().bottom,
        };
      });

      expect(arribaDelCampo, 'el campo enfocado quedó debajo de la cabecera pegajosa (WCAG 2.4.11)').toBeGreaterThanOrEqual(abajoDeLaCabecera);
    });

    test('el recorrido por teclado llega al lateral después del botón de enviar, sin caer en nada oculto', async ({ page }) => {
      await page.setViewportSize({ width: 1440, height: 900 });
      await page.goto('/denuncia');
      await page.waitForLoadState('networkidle');

      let llegoAlLateral = false;

      for (let paso = 0; paso < 40 && !llegoAlLateral; paso++) {
        await page.keyboard.press('Tab');

        const { oculto, enLateral } = await page.evaluate(() => {
          const activo = document.activeElement;

          return {
            oculto: activo !== null && activo.closest('[aria-hidden="true"]') !== null,
            enLateral: activo !== null && activo.closest('aside[aria-label="Información de la denuncia"]') !== null,
          };
        });

        expect(oculto, `el foco entró en un subárbol aria-hidden en el paso ${paso}`).toBe(false);
        llegoAlLateral = enLateral;
      }

      expect(llegoAlLateral, 'tabulando 40 veces nunca se llegó al lateral').toBe(true);
      await expect(page.getByRole('link', { name: 'Ver en qué va mi aviso' })).toBeFocused();
    });

    test('el manifiesto está enlazado, el navegador lo puede leer y apunta a /denuncia', async ({ page }) => {
      await page.goto('/denuncia');

      const href = await page.locator('link[rel="manifest"]').getAttribute('href');
      expect(href).toBe('/denuncia/manifest.webmanifest');

      const respuesta = await page.request.get(href!);
      expect(respuesta.ok()).toBe(true);
      expect(respuesta.headers()['content-type']).toContain('application/manifest+json');

      const manifiesto = await respuesta.json();
      expect(manifiesto.start_url).toBe('/denuncia');
      expect(manifiesto.scope).toBe('/denuncia');
      expect(manifiesto.display).toBe('standalone');

      for (const icono of manifiesto.icons as { src: string }[]) {
        expect((await page.request.get(icono.src)).ok(), `falta ${icono.src}`).toBe(true);
      }
    });
  });
}

test.describe('la PWA de la denuncia', () => {
  test('encendida, el bundle registra el worker con scope /denuncia; sin red sirve la página sin conexión; nunca guarda otra cosa', async ({ page, context }) => {
    interruptor('encendida');

    try {
      await page.goto('/denuncia');
      await page.waitForLoadState('networkidle');

      const scope = await page.evaluate(async () => (await navigator.serviceWorker.ready).scope);
      expect(new URL(scope).pathname).toBe('/denuncia');

      const enCache = () =>
        page.evaluate(async () => {
          const cache = await caches.open('denuncia-v1');

          return (await cache.keys()).map((pedido) => new URL(pedido.url).pathname);
        });

      expect(await enCache()).toEqual(['/denuncia/sin-conexion']);

      await context.setOffline(true);
      await page.goto('/denuncia/sin-javascript');
      await expect(page.getByRole('heading', { name: 'Sin conexión', level: 1 })).toBeVisible();
      await expect(page.getByRole('link', { name: 'Llamar al 133' })).toHaveAttribute('href', 'tel:133');
      await expect(page.getByRole('link', { name: 'Reintentar' })).toHaveAttribute('href', '/denuncia');
      await context.setOffline(false);

      // Con la red de vuelta, navegar no deja nada nuevo en la caché.
      await page.goto('/denuncia');
      await page.waitForLoadState('networkidle');
      await page.goto('/denuncia/sin-javascript');
      await page.waitForLoadState('networkidle');
      expect(await enCache()).toEqual(['/denuncia/sin-conexion']);
      expect(await page.evaluate(async () => (await caches.keys()).filter((clave) => clave.startsWith('vecino-')))).toEqual([]);
    } finally {
      await context.setOffline(false);
      interruptor('apagada');
    }
  });

  test('apagada, el Blade no registra ningún worker', async ({ page }) => {
    interruptor('apagada');

    await page.goto('/denuncia');
    await page.waitForLoadState('networkidle');

    const registros = await page.evaluate(async () => (await navigator.serviceWorker.getRegistrations()).length);
    expect(registros).toBe(0);
  });
});
```

- [ ] **Step 2: `publico-accesibilidad.spec.ts`**

En la lista `PAGINAS`, después de `{ ruta: '/denuncia/sin-javascript', nombre: 'denuncia sin JavaScript' },` agregar:

```ts
  // La página sin conexión de la PWA de la denuncia: estática, pero es lo que ve
  // el vecino sin señal y tiene que cumplir lo mismo (contraste, foco, 24 px).
  { ruta: '/denuncia/sin-conexion', nombre: 'denuncia sin conexión' },
```

En el caso `test('del primer campo al folio, sin ratón, y con el foco en su orden', …)` del `describe('la denuncia sin JavaScript se completa sólo con el teclado')`, reemplazar el bloque

```ts
    const visitados: string[] = [];

    // El orden esperado de los campos (con el de fotos, opcional y sin nada que escribir); el foco nunca cae en el señuelo.
    for (const id of ['tipo', 'descripcion', 'cuando-ahora', 'ocurrido_el', 'direccion', 'fotos', 'rut', 'telefono']) {
      await page.keyboard.press('Tab');
```

por

```ts
    const visitados: string[] = [];

    // El marco de la marca (barra de gobierno, cabecera, aviso del 133) va
    // ANTES del formulario desde el spec 2026-10-03: se tabula hasta el primer
    // campo, sin caer en nada oculto, y recién ahí empieza el orden que se afirma.
    for (let paso = 0; paso < 8 && (await enFoco()).id !== 'tipo'; paso++) {
      await page.keyboard.press('Tab');
      expect((await enFoco()).oculto, 'el foco entró en un subárbol aria-hidden antes del formulario').toBe(false);
    }
    expect((await enFoco()).id, 'tabulando desde el marco no se llegó a «tipo»').toBe('tipo');

    // El orden esperado de los campos (con el de fotos, opcional y sin nada que escribir); el foco nunca cae en el señuelo.
    for (const id of ['tipo', 'descripcion', 'cuando-ahora', 'ocurrido_el', 'direccion', 'fotos', 'rut', 'telefono']) {
      if (id !== 'tipo') {
        await page.keyboard.press('Tab');
      }
```

- [ ] **Step 3: `publico-comprobante.spec.ts`**

Reemplazar la línea

```ts
    await expect(page.getByRole('heading', { name: /avisar a seguridad pública/i })).toBeHidden();
```

por

```ts
    // Desde el spec 2026-10-03 el camino sin JavaScript lleva el marco con la
    // marca: la navegación «Principal» es lo que se apaga en el papel.
    await expect(page.getByRole('navigation', { name: 'Principal' })).toBeHidden();
```

Run: `npm --prefix e2e run typecheck`
Expected: exit 0.

- [ ] **Step 4 (orquestador, fuera del sandbox): levantar el stack del worktree**

Todo con rutas absolutas, una orden por línea. Antes, confirmar que el stack del principal está arriba (`docker inspect seguridad-graneros-app-mariadb` responde) y que `npm run build` del worktree ya corrió (Tarea 2, Step 7) — si no, `npm --prefix /home/cesar/Dev/seguridad-graneros-denuncia-pwa run build`.

```bash
# 1. La red del compose del principal (como la deduce tools/dev/test-aislado.sh).
RED="$(docker inspect seguridad-graneros-app-mariadb --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}' | awk '{print $1}')"

# 2. Base de datos propia (el root se lee del propio contenedor, nunca se imprime).
docker exec seguridad-graneros-app-mariadb sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e "CREATE DATABASE IF NOT EXISTS sistema_denuncia_pwa; GRANT ALL PRIVILEGES ON sistema_denuncia_pwa.* TO \`$MARIADB_USER\`@\`%\`;"'
DB_USERNAME="$(docker exec seguridad-graneros-app-mariadb printenv MARIADB_USER)"
DB_PASSWORD="$(docker exec seguridad-graneros-app-mariadb printenv MARIADB_PASSWORD)"

# 3. .env mínimo del worktree (git-ignored): con APP_KEY el entrypoint no corre key:generate.
printf 'APP_KEY=base64:%s\n' "$(head -c 32 /dev/urandom | base64)" > /home/cesar/Dev/seguridad-graneros-denuncia-pwa/.env

# 4. La app, con la imagen del stack y el vendor/ del principal en sólo lectura.
#    El entrypoint de desarrollo migra, siembra y arranca Octane (vendor y
#    public/build ya existen: no corre composer ni npm). --user: sin él
#    storage/ y bootstrap/cache quedan de root en el worktree.
docker run -d --name seguridad-graneros-denuncia-pwa-app --network "$RED" --user "$(id -u):$(id -g)" -p 127.0.0.1:8099:8000 -v /home/cesar/Dev/seguridad-graneros-denuncia-pwa:/app -v /home/cesar/Dev/seguridad-graneros/vendor:/app/vendor:ro -w /app -e HOME=/tmp -e COMPOSER_HOME=/tmp/composer -e XDG_CONFIG_HOME=/tmp/caddy-config -e XDG_DATA_HOME=/tmp/caddy-data -e APP_ENV=local -e APP_DEBUG=true -e APP_URL=http://localhost:8099 -e DB_CONNECTION=mariadb -e DB_HOST=db -e DB_PORT=3306 -e DB_DATABASE=sistema_denuncia_pwa -e DB_USERNAME="$DB_USERNAME" -e DB_PASSWORD="$DB_PASSWORD" -e REDIS_HOST=redis -e REDIS_DB=12 -e REDIS_CACHE_DB=13 -e REDIS_PREFIX=denuncia_pwa_ -e PRIVACIDAD_SISTEMA=seguridad -e REVERB_APP_ID=denuncia-pwa -e REVERB_APP_KEY=denuncia-pwa -e REVERB_APP_SECRET=denuncia-pwa-secreto-local seguridad-graneros-app

# 5. Esperar a Octane (migra y siembra primero: ~1-2 min).
docker logs -f seguridad-graneros-denuncia-pwa-app
#    …hasta ver «Iniciando Octane». Después:
curl -fsS -o /dev/null -w '%{http_code}\n' http://localhost:8099/up
#    Expected: 204
curl -fsS http://localhost:8099/denuncia/manifest.webmanifest
#    Expected: el JSON con "start_url":"/denuncia"
```

Si `docker logs` muestra `UnexpectedValueException … storage/logs`, el `--user` faltó: `docker rm -f seguridad-graneros-denuncia-pwa-app`, `sudo chown -R "$(id -u):$(id -g)" /home/cesar/Dev/seguridad-graneros-denuncia-pwa/storage /home/cesar/Dev/seguridad-graneros-denuncia-pwa/bootstrap/cache` y repetir el paso 4.

- [ ] **Step 5 (orquestador, fuera del sandbox): correr Playwright contra el worktree**

```bash
mkdir -p /tmp/claude/capturas-denuncia-pwa
BASE_URL=http://localhost:8099 E2E_CONTENEDOR=seguridad-graneros-denuncia-pwa-app CAPTURAS_DENUNCIA_PWA=/tmp/claude/capturas-denuncia-pwa npm --prefix /home/cesar/Dev/seguridad-graneros-denuncia-pwa/e2e test -- tests/publico-denuncia-pwa.spec.ts tests/publico-accesibilidad.spec.ts tests/publico-comprobante.spec.ts tests/publico-presupuesto.spec.ts tests/publico-sin-filtracion.spec.ts
```

Expected: todo PASS (el `webServer` de `playwright.config.ts` reutiliza `http://127.0.0.1:8099` porque ya responde; `enLaAplicacion()` entra por `docker exec` al contenedor del worktree). `publico-accesibilidad` corre con el interruptor apagado (sus casos de React se saltan solos): para medir también la pantalla React, encender con `docker exec -w /app seguridad-graneros-denuncia-pwa-app php artisan feature denuncia-en-react encendida`, repetir `tests/publico-accesibilidad.spec.ts tests/publico-comprobante.spec.ts tests/publico-presupuesto.spec.ts`, y apagar con `… apagada`.

Mirar las ocho capturas de `/tmp/claude/capturas-denuncia-pwa/` (apagada/encendida × escritorio/teléfono × claro/oscuro): escudo y barra de gobierno arriba, dos columnas a 1440, una a 390 con el 133 antes del formulario, pie con la Ley 21.719, y el mismo claro en «oscuro». Si algo no se ve como el spec, es un defecto de la rama: volver a la tarea dueña, no retocar a mano el checkout.

Dejar `revisor-a11y` sobre `http://localhost:8099/denuncia` en las dos posiciones del interruptor y sobre `/denuncia/sin-conexion` (contraste por píxel, foco, teclado, 24×24, reduced-motion).

- [ ] **Step 6 (orquestador): bajar el stack del worktree**

```bash
docker rm -f seguridad-graneros-denuncia-pwa-app
docker exec seguridad-graneros-app-mariadb sh -c 'mariadb -uroot -p"$MARIADB_ROOT_PASSWORD" -e "DROP DATABASE IF EXISTS sistema_denuncia_pwa;"'
```

(`.env` y `public/build/` del worktree quedan: están git-ignored.)

- [ ] **Step 7: Commit del E2E**

```bash
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa add e2e/tests/publico-denuncia-pwa.spec.ts e2e/tests/publico-accesibilidad.spec.ts e2e/tests/publico-comprobante.spec.ts
git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa commit --no-verify -m "E2E de la denuncia con marca, dos columnas y PWA, en las dos posiciones del interruptor

Mide en un navegador lo que PHP no ve: dónde quedan las columnas a 1440 y
390 px, el contraste pintado en claro y en oscuro, que el foco no quede bajo
la cabecera pegajosa, el manifiesto que lee el navegador y el worker
sirviendo la página sin conexión con la red cortada sin guardar nada más. Los
casos viejos que asumían que no había marca antes del formulario se ajustan."
```

---

### Task 10: Suite completa, Pint, PHPStan, tipos [integración]

**Files:** ninguno, salvo `README.md` si el contador de pruebas lo exige.

- [ ] **Step 1: La suite PHP entera (serie, ~17 min)**

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t10 --exclude-group=concurrencia`
Expected: todo PASS. Si falla `DocumentacionAlDiaTest` «el README declara N pruebas y la suite tiene M»: hoy la suite declara 3688 casos y el README dice `3650+`; esta rama suma ~25, así que no debería hacer falta, pero si M − 100 > 3650, cambiar en `README.md:54` el número por el que diga el mensaje (redondeado hacia abajo a la decena) y commitear eso solo: `git -C … commit --no-verify -m "README: contador de pruebas al día"`.

Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t10 --group=concurrencia`
Expected: PASS.

- [ ] **Step 2: Los demás checks**

Run: `node --test tests/js/*.test.js` → PASS.
Run: `npx vitest run` → PASS (consola, público, vecino, terreno, geo, demo).
Run: `npx tsc --noEmit` → exit 0.
Run (fuera del sandbox): PHPStan (comando de la tabla) → `[OK] No errors`.
Run (fuera del sandbox): `tools/dev/test-aislado.sh pwa_t10 --pint --test` → sin cambios pendientes (`--test` sólo informa; si lista archivos, correr sin `--test`, revisar el diff y commitear «Pint»).

- [ ] **Step 3: Qué queda sin probar acá (decirlo, no esconderlo)**

- La instalación real en un teléfono (Android: aviso de Chrome; iPhone: «Agregar a inicio») sólo se ve en un aparato: el E2E comprueba manifiesto, worker y botón, no el diálogo del sistema.
- `php artisan octane:reload` en producción tras el deploy (Octane cachea el manifiesto de Vite) y encender `denuncia-en-react` siguen siendo del runbook (`docs/DESPLIEGUE-POST-MAIN.md` §3), fuera de esta rama.

- [ ] **Step 4: Estado final**

Run: `git -C /home/cesar/Dev/seguridad-graneros-denuncia-pwa log --oneline origin/develop..HEAD`
Expected: el commit del spec, el del plan y los nueve de las tareas 1-9 (más «Pint» o «README» si hubo). Nada de push: lo pide César.

---

## Self-review (hecho al escribir el plan)

- **Cobertura del spec:** §1 marca compartida → T1, T2 (componente, dos consumidores, un h1, un main, candado de paridad). §2 dos columnas → T1, T2 (`max-w-6xl`, grilla, aside pegajoso, orden sin duplicar el 133, confirmación, sólo CSS, `scroll-margin-top`), T9 (320 px, foco). §3 manifiesto → T4, T6; worker → T3, T4, T5 (candados ampliados: `PwaDelVecinoAcotadaTest`, `PwaDeLaDenunciaAcotadaTest`, `InertiaVaSoloDondeCorrespondeTest`, CSP, `CLAUDE.md` en T8); botón «Instalar la app» → T7. §4 seguridad → T3/T5 (sin `cache.put`), T4 (nada del request, sin sesión, throttle), props públicas intactas (ningún cambio en `HandleInertiaRequestsPublico`). §5 verificación → T9, T10. §6 sin migraciones: ninguna tarea crea una.
- **Placeholders:** ninguno; todo el código está escrito.
- **Consistencia de nombres:** `urlConsulta` (T1 ↔ `FormularioDeDenunciaData`), `lateral` (T1 ↔ T7), `registrarCuandoCargue` (T5 ↔ T7 ↔ candado), `SCOPE_DE_LA_DENUNCIA`/`URL_DEL_WORKER_DE_LA_DENUNCIA` (T5 ↔ candado), `denuncia.manifiesto`/`denuncia.worker`/`denuncia.sin-conexion` (T4 ↔ `InertiaVaSoloDondeCorrespondeTest`), `CACHE = 'denuncia-v1'`/`SIN_CONEXION` (T3 ↔ T5 ↔ T9), «Ver en qué va mi aviso» (T1 ↔ T2 ↔ T9), «Información de la denuncia» (T1 ↔ T2 ↔ T9).
- **Review Focus:** los cinco tienen test en su tarea (ver la sección).
