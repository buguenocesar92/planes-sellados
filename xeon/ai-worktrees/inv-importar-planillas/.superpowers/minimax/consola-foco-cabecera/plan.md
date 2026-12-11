# Plan: la cabecera fija de la consola tapa el foco (dev-68)

Rama `bugfix/dev-68-consola-foco-cabecera`, desde `origin/develop` @ `31078fc`. Worktree
`~/ai-worktrees/inv-consola-foco-cabecera`. Manda la skill `inertia-react-design` (todo vive bajo `/consola`).

## Diagnóstico

Fallo verificado en vivo el 2026-11-30 (reporte `~/Dev/reports/muni/inventario-graneros-verificacion-pendientes-20261130.md`,
punto d) y vuelto a medir en este carril contra el stack local (`medicion-antes.json`, ver «Mediciones»).

1. `resources/js/consola/components/ui/Marco.tsx:89` — la cabecera es `sticky top-0 z-40` **en cualquier ventana**.
2. `resources/js/consola/components/ui/Marco.tsx:90` — su contenido es `flex flex-wrap`: cuando no cabe en una fila se
   parte en varias. Mide 60 px en una fila, 164 px a 390 px de ancho (tres filas) y 212 px a 320 px.
3. `resources/css/consola.css:343-349` — `html { scroll-padding-top: 5rem; }`: **un número fijo (80 px) que asume una
   cabecera de una sola fila**. En cuanto la cabecera mide más, el navegador alinea el control enfocado *debajo* de ella.

Consecuencias medidas:

- 390×844: al volver con Mayús+Tab (el navegador alinea el control arriba), los botones de orden de la bitácora quedan
  63–66 % tapados.
- 320×256 (lo mismo que 1280×1024 con zoom al 400 %, la condición de WCAG 1.4.10): la cabecera ocupa 212 de 256 px
  (83 %) y tapa el 100 % del filtro, de los botones de orden y de casi todos los «Ver detalle», ya con Tab hacia adelante.
- Criterios incumplidos: WCAG 2.2 — 2.4.11 «Foco no oscurecido» (AA) y 1.4.10 «Reflow» (AA); Decreto N.º 1/2015 SEGPRES;
  regla de la skill: «El foco no puede quedar tapado por headers fijos».

Causa raíz (son dos, y hay que cerrar las dos):

- **A. El margen de desplazamiento no sale del alto real de la cabecera.** Mientras sea un número escrito a mano, cualquier
  cosa que haga crecer la barra (ventana angosta, nombre de usuario largo, espaciado de texto de WCAG 1.4.12, una entrada
  de navegación más) vuelve a tapar el foco sin que nada lo delate.
- **B. La cabecera se queda fija aunque no quede sitio para el contenido.** Con poco alto o poco ancho, una barra pegada
  de 164–212 px no deja ver la página aunque el margen fuera exacto: ahí tiene que dejar de ser fija e irse con la página.

Decisión de diseño (del arquitecto; no se rediscute en la construcción):

- La cabecera es fija **solo** cuando la ventana tiene al menos `48rem` de ancho **y** `30rem` de alto. Por debajo es
  estática (se desplaza con la página): cubre el teléfono (390×844) y el zoom al 400 % (320×256).
- Cuando es fija, `scroll-padding-top` vale **el alto real de la cabecera** (variable CSS `--consola-alto-cabecera`, que
  publica un medidor con `ResizeObserver`) **más 0,75rem** de holgura para que el anillo de foco (3 px + 2 px de
  separación) se vea entero. Si el medidor todavía no corrió, el valor de respaldo es el de hoy (`5rem`).
- La condición `@media` vive **una sola vez**, en `consola.css`, y gobierna las dos cosas (posición y margen): no puede
  quedar una sin la otra.
- La variable se escribe por CSSOM (`style.setProperty`), que la CSP de la consola permite; **no** se usa el atributo
  `style` en el marcado ni la prop `style` de React para esto.

### Replan v2 (tras `bloqueo.md` de la ronda 1 de construcción)

El constructor implementó las Tareas 1–3 según el plan v1 y paró con `bloqueo.md`: 13 de 15 en verde y 2 en rojo
(768×600, claro y oscuro) por **un defecto del test del arquitecto, no del producto**. La parada que fallaba es el
`<div role="region" tabindex="0">` de `resources/js/consola/components/ui/Tabla.tsx:142-146`, que con 41 filas mide más
que el hueco visible bajo la barra (600 − 112 = 488 px): ningún desplazamiento lo deja entero, Chrome no lo mueve al
enfocarlo porque ya se ve en parte, y el spec v1 exigía 0 % de solape también a ese elemento (medía 1 %). WCAG 2.4.11
pide que el foco no quede oculto; un elemento que llena todo el hueco bajo la barra no lo está.

Cambio del plan v2, y nada más:

- El spec deja de contar como tapada una parada **más alta que el hueco bajo la barra** si llena ese hueco entero
  (empieza en la barra o antes y llega al borde inferior de la ventana). Todo lo demás del spec queda igual: los botones,
  campos y enlaces (que sí caben) siguen con 0 % de solape. El rojo previo no se debilita: contra el código sin arreglar
  siguen fallando 390×844, 320×256 y 768×600 (`evidencia-rojo-v2-antes-del-arreglo.log`, corrido por el arquitecto
  quitando temporalmente el arreglo y reconstruyendo los assets).
- La Tarea 1 pasa a ser «dejar el spec ya commiteado (`00d1d7a`, contenido v1) con el contenido sellado v2».
- La Tarea 3 añade `php artisan octane:reload` después de `npm run build` (Octane conserva en memoria el manifiesto de
  Vite anterior y sirve páginas vacías; hallazgo del constructor).
- `cabecera.ts` y `cabecera.test.ts` (commit `4b1a9cd`) quedan como están, incluida la guarda `isConnected`: la Tarea 2
  solo se vuelve a verificar.
- `consola.css` y `Marco.tsx` ya están modificados en el árbol conforme a la Tarea 3: se verifican y se commitean.

### Mediciones (stack local, datos sintéticos)

Bitácora con 41 eventos sintéticos; 43 paradas de tabulador, 38 fuera de la cabecera (`medicion-antes.json`, capturas `capturas/antes-*.png`).

| Ventana | Cabecera | `scroll-padding-top` | Tapadas con Tab | Tapadas con Mayús+Tab | Solape máximo |
|---|---|---|---|---|---|
| 390×844 | `sticky`, 164 px | 80 px | 5 de 38 | 7 de 38 | 100 % |
| 320×256 | `sticky`, 212 px (83 % del alto) | 80 px | 35 de 38 | 37 de 38 | 100 % |
| 768×600 | `sticky`, 112 px (dos filas) | 80 px | 1 de 38 | 12 de 38 | 73 % |
| 1024×768 | `sticky`, 60 px | 80 px | 0 | 0 | 0 % |
| 1280×800 | `sticky`, 60 px | 80 px | 0 | 0 | 0 % |

Claro y oscuro miden igual. La fila de 768×600 es la que prueba la causa A: ahí la barra cabe y debe seguir fija, pero
ya mide más que el número escrito a mano. El borrador del spec corrido contra este código: **6 fallidos** (390×844,
320×256 y 768×600, en claro y oscuro) y 2 en verde (1280×800), `evidencia-rojo-antes-del-arreglo.log`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa: dos reglas CSS bajo una misma `@media` y una
  función de 20 líneas que mide un elemento. Hay un solo caso concreto (una cabecera), no tres, y ningún acoplamiento que
  desarmar; el `ResizeObserver` es la API del navegador, no un Observer propio que haya que diseñar.

## Tarea 1

**Test de aceptación en rojo: el foco no queda bajo la cabecera.**

Archivos:

- Dejar `e2e/tests/consola-foco-no-tapado.spec.ts` (existe desde el commit `00d1d7a` con el contenido v1) con **exactamente** el contenido v2 de
  `.superpowers/minimax/consola-foco-cabecera/borrador/consola-foco-no-tapado.spec.ts` (copiarlo byte a byte:
  `cp .superpowers/minimax/consola-foco-cabecera/borrador/consola-foco-no-tapado.spec.ts e2e/tests/`). Ese archivo es el
  test de aceptación completo, escrito y corrido por el arquitecto contra el código sin arreglar (rojo comprobado). **No
  se edita**: ni las ventanas, ni los topes, ni las aserciones. Si algo de él parece imposible de cumplir, se escribe
  `bloqueo.md` y se para.

Contenido sellado del spec (el borrador es esta misma cosa, lista para copiar):

```ts
import { expect, test, type Page } from '@playwright/test';

/**
 * El foco del teclado nunca queda debajo de la cabecera de la consola.
 *
 * WCAG 2.2 — 2.4.11 «Foco no oscurecido» (AA) y 1.4.10 «Reflow» (AA); Decreto
 * N.º 1/2015 SEGPRES. Es el fallo que axe no ve y una captura tampoco: hay que
 * tabular de verdad, hacia adelante Y hacia atrás (al volver con Mayús+Tab el
 * navegador alinea el control arriba, justo donde está la barra pegada).
 *
 * Lo que se midió el 2026-11-30 antes del arreglo: la cabecera era `sticky` en
 * cualquier ventana y `scroll-padding-top` un número fijo (5rem) que asumía una
 * barra de una sola fila. A 390 px la barra se parte en tres filas (164 px) y
 * tapaba el 63–66 % de los botones de orden; a 320×256 —lo mismo que 1280×1024
 * con zoom al 400 %— medía 212 de 256 px y tapaba el 100 % de casi todo.
 *
 * Qué exige este archivo, en claro y en oscuro:
 *
 * 1. Ninguna parada del tabulador fuera de la cabecera queda tapada por ella:
 *    0 % de solape. La única excepción es lo que se pinta ENCIMA de la barra
 *    (el enlace «Saltar al contenido»): eso se ve entero, y se comprueba
 *    preguntándole al navegador qué elemento pinta en la zona de solape.
 *    Tampoco cuenta un elemento MÁS ALTO que el hueco bajo la barra (la región
 *    desplazable de la tabla) mientras llene ese hueco entero: no hay forma de
 *    mostrar más de él, y sus controles de dentro sí se miden uno por uno.
 * 2. Una barra que se queda pegada no puede ocupar más de un cuarto del alto de
 *    la ventana (Reflow): con zoom alto deja de ser fija y se va con la página.
 * 3. En escritorio la barra SIGUE siendo fija: el arreglo no la quita.
 *
 * No depende de que la bitácora tenga filas: el filtro y los botones de orden
 * existen siempre. Con filas la página es más larga y la prueba es más dura.
 */

/*
 * La consola no usa WebGL; se apaga igual para que el navegador de pruebas no
 * levante el rasterizador por software, que en el equipo de CI ahoga a los
 * demás trabajos.
 */
test.use({ launchOptions: { args: ['--disable-webgl', '--disable-webgl2', '--disable-gpu'] } });

const PANTALLAS = [
  { nombre: 'escritorio de la consola', ruta: '/consola', permiso: 'access_panel_admin', paradasMinimas: 0 },
  { nombre: 'bitácora de la consola', ruta: '/consola/eventos', permiso: 'view_any_activity', paradasMinimas: 3 },
];

const VENTANAS = [
  { nombre: 'teléfono 390×844', ancho: 390, alto: 844, barraFija: false },
  { nombre: '320×256 (1280×1024 con zoom al 400 %)', ancho: 320, alto: 256, barraFija: false },
  { nombre: 'tableta 768×600', ancho: 768, alto: 600, barraFija: true },
  { nombre: 'escritorio 1280×800', ancho: 1280, alto: 800, barraFija: true },
];

/** Tope de pulsaciones por recorrido: la bitácora trae un botón por fila. */
const MAXIMO_DE_PULSACIONES = 200;

/** Fracción máxima del alto de la ventana que puede ocupar una barra pegada. */
const TOPE_DE_BARRA_PEGADA = 0.25;

interface Parada {
  indice: number;
  nombre: string;
  enCabecera: boolean;
  porcentajeBajoLaCabecera: number;
  tapada: boolean;
  arriba: number;
  bordeDeLaCabecera: number;
  desplazamiento: number;
}

/** Mide, dentro de la página, el elemento que tiene el foco contra la cabecera. */
function medirElFoco(): Parada | null {
  const enfocado = document.activeElement as HTMLElement | null;

  if (!enfocado || enfocado === document.body || enfocado === document.documentElement) {
    return null;
  }

  const cabecera = document.querySelector('header');

  if (!cabecera) {
    throw new Error('La consola no tiene <header>: no hay cabecera contra la que medir.');
  }

  const caja = enfocado.getBoundingClientRect();
  const barra = cabecera.getBoundingClientRect();
  const izquierda = Math.max(caja.left, barra.left);
  const derecha = Math.min(caja.right, barra.right);
  const arriba = Math.max(caja.top, barra.top);
  const abajo = Math.min(caja.bottom, barra.bottom);
  // Medio píxel de holgura: las cajas vienen en fracciones y dos elementos que
  // solo se tocan por el borde no se solapan.
  const haySolape = derecha - izquierda > 0.5 && abajo - arriba > 0.5;
  const enCabecera = cabecera.contains(enfocado);

  let tapada = false;

  if (haySolape && !enCabecera) {
    // ¿Quién pinta en el centro de la zona compartida? Si es el propio control
    // (o algo suyo), está ENCIMA de la barra y se ve; si es la barra, está tapado.
    const pintado = document.elementFromPoint((izquierda + derecha) / 2, (arriba + abajo) / 2);

    tapada = !(pintado && (pintado === enfocado || enfocado.contains(pintado)));
  }

  if (tapada) {
    // Un elemento más alto que el hueco que queda bajo la barra (la región
    // desplazable de una tabla larga) no cabe entero de ninguna forma, y el
    // navegador no lo desplaza al enfocarlo si ya se ve en parte. No está
    // oscurecido mientras LLENE ese hueco: empieza en la barra o antes y llega
    // hasta el borde inferior de la ventana, o sea que no se podría mostrar más.
    const hueco = window.innerHeight - Math.max(0, barra.bottom);
    const llenaElHueco = caja.height > hueco && caja.top <= barra.bottom && caja.bottom >= window.innerHeight;

    if (llenaElHueco) {
      tapada = false;
    }
  }

  const area = caja.width * caja.height;

  return {
    indice: Array.from(document.querySelectorAll('*')).indexOf(enfocado),
    nombre: `${enfocado.tagName.toLowerCase()} «${(enfocado.getAttribute('aria-label') || enfocado.textContent || '').trim().slice(0, 40)}»`,
    enCabecera,
    porcentajeBajoLaCabecera: haySolape && area > 0 ? Math.round((100 * (derecha - izquierda) * (abajo - arriba)) / area) : 0,
    tapada,
    arriba: Math.round(caja.top),
    bordeDeLaCabecera: Math.round(barra.bottom),
    desplazamiento: Math.round(window.scrollY),
  };
}

/**
 * Recorre la página entera con el tabulador y devuelve cada parada medida.
 *
 * Termina cuando el foco sale del documento (vuelve a `body`) o cuando repite un
 * elemento. Al empezar hacia atrás el foco viene de salir del documento, así que
 * se toleran un par de pulsaciones en vacío antes de la primera parada.
 */
async function recorrer(page: Page, tecla: 'Tab' | 'Shift+Tab'): Promise<Parada[]> {
  const paradas: Parada[] = [];
  const vistas = new Set<number>();
  let enVacio = 0;

  for (let i = 0; i < MAXIMO_DE_PULSACIONES; i++) {
    await page.keyboard.press(tecla);

    const parada = await page.evaluate(medirElFoco);

    if (parada === null) {
      if (paradas.length > 0 || ++enVacio > 2) {
        break;
      }

      continue;
    }

    if (vistas.has(parada.indice)) {
      break;
    }

    vistas.add(parada.indice);
    paradas.push(parada);
  }

  return paradas;
}

/** Abre una pantalla de la consola; un 403 o un rebote al ingreso no es accesibilidad. */
async function abrir(page: Page, ruta: string, permiso: string) {
  const respuesta = await page.goto(ruta);

  if (respuesta?.status() === 403) {
    throw new Error(
      `«${ruta}» respondió 403: al usuario de pruebas (e2e/tests/auth.setup.ts) le falta el permiso «${permiso}». ` +
        'No es un fallo de accesibilidad.',
    );
  }

  if (page.url().includes('/login') || page.url().includes('/mfa')) {
    throw new Error(`«${ruta}» rebotó a «${page.url()}»: la sesión de «.auth/user.json» no sirve. Tampoco es accesibilidad.`);
  }

  await page.waitForLoadState('networkidle');
  await expect(page.locator('main')).toBeVisible();
}

/** Luminancia aproximada de un color «rgb(r, g, b)» calculado por el navegador. */
function claridadDe(color: string): number {
  const [r = 255, g = 255, b = 255] = (color.match(/\d+/g) ?? []).map(Number);

  return (0.299 * r + 0.587 * g + 0.114 * b) / 255;
}

for (const ventana of VENTANAS) {
  for (const modo of ['light', 'dark'] as const) {
    test(`la cabecera no tapa el foco · ${ventana.nombre} · modo ${modo === 'light' ? 'claro' : 'oscuro'}`, async ({ page }) => {
      await page.setViewportSize({ width: ventana.ancho, height: ventana.alto });
      // Sin movimiento: el desplazamiento suave dejaría medir a mitad de camino.
      await page.emulateMedia({ colorScheme: modo, reducedMotion: 'reduce' });
      // La sesión se comparte con el panel: sin esto su recorrido guiado se cruza.
      await page.addInitScript(() => localStorage.setItem('admin_tour_seen', 'true'));

      for (const pantalla of PANTALLAS) {
        await test.step(pantalla.nombre, async () => {
          await abrir(page, pantalla.ruta, pantalla.permiso);

          const fondo = await page.evaluate(() => getComputedStyle(document.body).backgroundColor);

          if (modo === 'dark') {
            expect(claridadDe(fondo), `La consola no quedó en modo oscuro: el fondo es ${fondo}`).toBeLessThan(0.5);
          } else {
            expect(claridadDe(fondo), `La consola no quedó en modo claro: el fondo es ${fondo}`).toBeGreaterThan(0.5);
          }

          const posicion = await page.evaluate(() => getComputedStyle(document.querySelector('header')!).position);

          if (ventana.barraFija) {
            expect(posicion, `En ${ventana.nombre} la barra tiene que seguir fija arriba`).toBe('sticky');
          }

          const adelante = await recorrer(page, 'Tab');
          const atras = await recorrer(page, 'Shift+Tab');
          const fuera = adelante.filter((parada) => !parada.enCabecera);

          // Que el recorrido haya pasado de verdad por el contenido: una prueba
          // que no llegó a ningún control fuera de la barra queda verde sin medir.
          expect(
            fuera.length,
            `El tabulador recorrió ${adelante.length} paradas en «${pantalla.nombre}» y solo ${fuera.length} fuera de la cabecera`,
          ).toBeGreaterThanOrEqual(pantalla.paradasMinimas);
          expect(atras.length, 'El recorrido hacia atrás (Mayús+Tab) no encontró ninguna parada').toBeGreaterThan(0);

          for (const [sentido, paradas] of [['Tab', adelante], ['Mayús+Tab', atras]] as const) {
            const tapadas = paradas.filter((parada) => !parada.enCabecera && parada.tapada);
            const detalle = tapadas
              .map(
                (parada) =>
                  `• ${parada.nombre}: ${parada.porcentajeBajoLaCabecera} % bajo la cabecera ` +
                  `(arriba=${parada.arriba}px, borde de la cabecera=${parada.bordeDeLaCabecera}px, scrollY=${parada.desplazamiento})`,
              )
              .join('\n');

            expect(
              tapadas.length,
              `Con ${sentido} en «${pantalla.nombre}» (${ventana.ancho}×${ventana.alto}, ${modo}) la cabecera tapa ${tapadas.length} de ${paradas.length} paradas:\n${detalle}`,
            ).toBe(0);
          }

          // Reflow: se baja hasta el final y se mira cuánto de la ventana sigue
          // ocupando la barra. Si la página no se desplaza no hay nada que medir.
          const barra = await page.evaluate(() => {
            window.scrollTo(0, document.documentElement.scrollHeight);

            const caja = document.querySelector('header')!.getBoundingClientRect();
            const visible = Math.max(0, Math.min(caja.bottom, window.innerHeight) - Math.max(caja.top, 0));

            return { desplazamiento: window.scrollY, fraccion: visible / window.innerHeight, alto: Math.round(caja.height) };
          });

          if (barra.desplazamiento > barra.alto) {
            expect(
              barra.fraccion,
              `Con la página desplazada, la cabecera (${barra.alto}px) sigue ocupando el ${Math.round(barra.fraccion * 100)} % ` +
                `de una ventana de ${ventana.alto}px de alto`,
            ).toBeLessThanOrEqual(TOPE_DE_BARRA_PEGADA);
          }
        });
      }
    });
  }
}
```

Qué exige el test (resumen; manda el archivo):

- Ventanas 390×844, 320×256, 768×600 y 1280×800; cada una en claro y en oscuro (8 casos); en cada caso recorre
  `/consola` y `/consola/eventos` con Tab hasta el final y de vuelta con Mayús+Tab.
- Ninguna parada fuera de `<header>` queda tapada por la cabecera (0 % de solape, salvo lo que se pinta encima de ella,
  como «Saltar al contenido», que se comprueba con `elementFromPoint`).
- Con la página desplazada, una cabecera pegada no ocupa más del 25 % del alto de la ventana.
- En 768×600 y 1280×800 la cabecera sigue con `position: sticky` (escritorio no se rompe).

Verificación. El rojo contra el código sin arreglar quedó registrado en la ronda 1 (`verificacion.txt`, tarea 1,
`rojo=1 exit=1`: 6 fallidos) y el arquitecto lo repitió con el spec v2 (`evidencia-rojo-v2-antes-del-arreglo.log`). En
esta ronda los assets ya traen el arreglo, así que el comando `--rojo` de abajo **no se vuelve a correr** (saldría
verde): basta el `cmp` en verde. Se conserva escrito como referencia de cómo se obtuvo el rojo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh consola-foco-cabecera 1 --rojo \
  '~/bin/carga-segura inv-d -- bash -c "cd e2e && BASE_URL=http://127.0.0.1:8043 npx playwright test --config ../.superpowers/minimax/consola-foco-cabecera/pw.config.cjs consola-foco-no-tapado --project=chromium"'
```

Salida esperada: el comando **falla** (rojo): `6 failed` (390×844, 320×256 y 768×600, claro y oscuro) y `3 passed`
(`auth.setup` y 1280×800), con mensajes «la cabecera tapa N de M paradas» o «sigue ocupando el 83 %»; `verificar.sh --rojo` sale 0.

Y el registro en verde que exige la compuerta para esta tarea (el spec es idéntico al sellado):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh consola-foco-cabecera 1 \
  'cmp .superpowers/minimax/consola-foco-cabecera/borrador/consola-foco-no-tapado.spec.ts e2e/tests/consola-foco-no-tapado.spec.ts'
```

Criterios de aceptación:

- El spec existe, es idéntico al borrador (`diff` vacío) y está en rojo por la razón correcta (paradas tapadas, no un error
  de sesión ni de sintaxis).
- Commit local: `git add e2e/tests/consola-foco-no-tapado.spec.ts && git commit --only -m "…" -- e2e/tests/consola-foco-no-tapado.spec.ts`
  (mensaje en español, sin atribución a ninguna IA).

## Tarea 2

**Medidor del alto de la cabecera (TDD con Vitest).**

Archivos:

- Crear `resources/js/consola/lib/cabecera.test.ts` con **exactamente** el contenido de
  `.superpowers/minimax/consola-foco-cabecera/borrador/cabecera.test.ts` (copia byte a byte; no se edita).
- Crear `resources/js/consola/lib/cabecera.ts`.

Contenido sellado del test:

```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { VARIABLE_DE_ALTO_DE_CABECERA, publicarAltoDeCabecera } from './cabecera';

/** Una cabecera de mentira cuyo alto se puede cambiar: jsdom no maqueta. */
function cabeceraDe(altoInicial: number) {
    const cabecera = document.createElement('header');
    let alto = altoInicial;

    cabecera.getBoundingClientRect = () => ({ height: alto }) as DOMRect;
    document.body.append(cabecera);

    return {
        cabecera,
        medir(nuevo: number) {
            alto = nuevo;
        },
    };
}

function altoPublicado(): string {
    return document.documentElement.style.getPropertyValue(VARIABLE_DE_ALTO_DE_CABECERA);
}

afterEach(() => {
    vi.unstubAllGlobals();
    document.documentElement.style.removeProperty(VARIABLE_DE_ALTO_DE_CABECERA);
    document.body.replaceChildren();
});

describe('alto de la cabecera de la consola', () => {
    it('la variable se llama --consola-alto-cabecera, que es la que lee consola.css', () => {
        expect(VARIABLE_DE_ALTO_DE_CABECERA).toBe('--consola-alto-cabecera');
    });

    it('publica en <html> el alto real de la cabecera, redondeado hacia arriba', () => {
        const { cabecera } = cabeceraDe(163.4);

        publicarAltoDeCabecera(cabecera);

        expect(altoPublicado()).toBe('164px');
    });

    it('vuelve a medir cuando cambia el tamaño de la ventana', () => {
        const { cabecera, medir } = cabeceraDe(60);

        publicarAltoDeCabecera(cabecera);
        medir(212);
        window.dispatchEvent(new Event('resize'));

        expect(altoPublicado()).toBe('212px');
    });

    it('vuelve a medir cuando la cabecera cambia de alto sin que cambie la ventana (ResizeObserver)', () => {
        const avisos: Array<() => void> = [];
        const observados: Element[] = [];
        const desconectar = vi.fn();

        vi.stubGlobal(
            'ResizeObserver',
            class {
                constructor(aviso: () => void) {
                    avisos.push(aviso);
                }
                observe(elemento: Element) {
                    observados.push(elemento);
                }
                unobserve() {}
                disconnect() {
                    desconectar();
                }
            },
        );

        const { cabecera, medir } = cabeceraDe(60);
        const soltar = publicarAltoDeCabecera(cabecera);

        expect(observados).toEqual([cabecera]);

        medir(112);
        avisos.forEach((aviso) => aviso());

        expect(altoPublicado()).toBe('112px');

        soltar();

        expect(desconectar).toHaveBeenCalledTimes(1);
    });

    it('sin ResizeObserver (navegador viejo, jsdom) no lanza y mide igual', () => {
        vi.stubGlobal('ResizeObserver', undefined);

        const { cabecera } = cabeceraDe(80);

        expect(() => publicarAltoDeCabecera(cabecera)).not.toThrow();
        expect(altoPublicado()).toBe('80px');
    });

    it('al soltar quita la variable y deja de escuchar la ventana', () => {
        const { cabecera, medir } = cabeceraDe(60);
        const soltar = publicarAltoDeCabecera(cabecera);

        soltar();

        expect(altoPublicado()).toBe('');

        medir(300);
        window.dispatchEvent(new Event('resize'));

        expect(altoPublicado()).toBe('');
    });
});
```

Contrato de `cabecera.ts` (lo fija el test):

```ts
/** Variable CSS que lee `consola.css` para `scroll-padding-top`. */
export const VARIABLE_DE_ALTO_DE_CABECERA = '--consola-alto-cabecera';

/**
 * Publica en `<html>` el alto real de la cabecera y lo mantiene al día.
 * Devuelve la función que deja de observar y quita la variable.
 */
export function publicarAltoDeCabecera(cabecera: HTMLElement): () => void;
```

Comportamiento exigido:

- Mide con `cabecera.getBoundingClientRect().height`, redondea hacia arriba (`Math.ceil`) y escribe
  `document.documentElement.style.setProperty(VARIABLE_DE_ALTO_DE_CABECERA, `${alto}px`)`. Mide una vez al llamarla.
- Vuelve a medir en el evento `resize` de `window` y, si existe `ResizeObserver` (`typeof ResizeObserver !== 'undefined'`),
  también cuando el observador avisa (se observa **la cabecera**). Sin `ResizeObserver` no lanza.
- La función devuelta: `disconnect()` del observador, `removeEventListener('resize', …)` y
  `style.removeProperty(VARIABLE_DE_ALTO_DE_CABECERA)`.
- Sin dependencias nuevas de npm. Sin `any`. Comentarios en español explicando el porqué (WCAG 2.4.11), al estilo de
  `resources/js/consola/lib/tema.ts`.

Orden TDD: primero el test (rojo porque el módulo no existe), después el módulo.

Verificación (dentro del contenedor del carril, que es donde están instalados los binarios nativos de `node_modules`):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
# rojo, con el test creado y SIN cabecera.ts:
bash $S/verificar.sh consola-foco-cabecera 2 --rojo '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx vitest run resources/js/consola/lib/cabecera.test.ts'
# verde, con cabecera.ts:
bash $S/verificar.sh consola-foco-cabecera 2 '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx vitest run resources/js/consola/lib/cabecera.test.ts'
```

Salida esperada del verde: `Test Files  1 passed`, `Tests  6 passed`.

Criterios de aceptación: los 6 tests pasan sin tocar el archivo de test; commit local con
`git commit --only -- resources/js/consola/lib/cabecera.ts resources/js/consola/lib/cabecera.test.ts`.

## Tarea 3

**La cabecera solo es fija donde cabe, y el margen de desplazamiento sale de su alto real.**

Archivos:

- Modificar `resources/css/consola.css` (bloque `html { … }` de las líneas 343-349).
- Modificar `resources/js/consola/components/ui/Marco.tsx` (línea 89 e imports).

Cambio en `consola.css` — reemplazar el bloque `html { scroll-padding-top: 5rem; }` (con su comentario) por esto, con un
comentario en español que explique el porqué (las dos causas del diagnóstico, WCAG 2.4.11 y 1.4.10, y que la condición
`@media` se escribe una sola vez a propósito):

```css
html {
    scroll-padding-top: 0.75rem;
}

@media (min-width: 48rem) and (min-height: 30rem) {
    html {
        scroll-padding-top: calc(var(--consola-alto-cabecera, 5rem) + 0.75rem);
    }

    .consola-cabecera {
        position: sticky;
        top: 0;
    }
}
```

Reglas del fragmento: van **fuera** de cualquier `@layer` (igual que el `html` actual), los valores son exactamente esos,
y no se agrega ninguna otra `@media` para esto. No se toca nada más del archivo (ni paleta, ni `@theme`, ni la variante
`dark`: `resources/js/consola/lib/temaCss.test.ts` tiene que seguir en verde).

Cambio en `Marco.tsx`:

- En el `className` del `<header>` (línea 89): quitar `sticky top-0` y poner la clase `consola-cabecera`. Se conservan
  `z-40 bg-barra text-barra-txt shadow-md [--muni-focus:var(--consola-barra-foco)]` tal cual.
- Darle al `<header>` un `ref` (`useRef<HTMLElement>(null)`) y, en un `useEffect` con dependencias `[]`, llamar a
  `publicarAltoDeCabecera(ref.current)` (si no es `null`) devolviendo su función de limpieza. Import con alias:
  `import { publicarAltoDeCabecera } from '@/consola/lib/cabecera';`.
- Actualizar el comentario del componente para que diga por qué la barra deja de ser fija en ventanas chicas.
- No se cambia el marcado, el orden de tabulación, los landmarks, el enlace «Saltar al contenido», ni ninguna otra clase.
- **No se toca `resources/js/consola/pages/Eventos.tsx`** (es de otro carril).

Verificación (reconstruye los assets dentro del contenedor y corre los E2E contra el stack):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh consola-foco-cabecera 3 '~/bin/carga-segura inv-d -- bash -c "docker exec inv-d-consola npm run build && docker exec inv-d-consola php artisan octane:reload"'
bash $S/verificar.sh consola-foco-cabecera 3 '~/bin/carga-segura inv-d -- bash -c "cd e2e && BASE_URL=http://127.0.0.1:8043 npx playwright test --config ../.superpowers/minimax/consola-foco-cabecera/pw.config.cjs consola-foco-no-tapado consola-accesibilidad --project=chromium"'
```

Salida esperada: `vite build` termina sin errores; Playwright: `16 passed` (1 de `auth.setup`, 8 de
`consola-foco-no-tapado`, 7 de `consola-accesibilidad`), 0 fallidos, 0 «flaky». Si `consola-accesibilidad` salta un caso
por falta de filas, se informa tal cual; no cuenta como fallo.

Criterios de aceptación:

- Los 8 casos de `consola-foco-no-tapado.spec.ts` en verde **sin editar el spec**.
- `consola-accesibilidad.spec.ts` sigue en verde (axe claro/oscuro y recorrido por teclado).
- A 1280×800 la cabecera sigue fija (lo exige el propio spec).
- Commit local con `git commit --only -- resources/css/consola.css resources/js/consola/components/ui/Marco.tsx`.

## Tarea 4

**Verificación final.**

Sin archivos nuevos. Todo por `verificar.sh … final`:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh consola-foco-cabecera 4 '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx vitest run'
bash $S/verificar.sh consola-foco-cabecera 4 '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx tsc --noEmit'
bash $S/verificar.sh consola-foco-cabecera final '~/bin/carga-segura inv-d -- red-team-fuzzer .'
bash $S/verificar.sh consola-foco-cabecera final '~/bin/carga-segura inv-d -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: Vitest con todos los archivos en verde (incluidos `cabecera.test.ts`, `temaCss.test.ts`,
`Eventos.test.tsx`); `tsc --noEmit` sin salida y código 0; los dos escáneres con código 0 (un hallazgo alto sobre el diff
se corrige; del detector de patrones solo cuenta `conveniencia.conveniente == true`).

Criterios de aceptación: los cuatro comandos en verde y `git status --short` sin cambios pendientes fuera de
`.superpowers/` (y de `vendor/`, `node_modules/`, `public/build/`, que están ignorados).

## Fuera de alcance

- `resources/js/consola/pages/Eventos.tsx` y `.github/workflows/consola.yml`: son del carril dev-28. No se tocan.
- El panel Filament (barra lateral móvil, punto c del reporte) y la PWA de terreno: otros carriles.
- Que la columna «Sobre qué» quede parcialmente fuera del ancho visible dentro de la región desplazable de la tabla a
  390 px (observación del reporte): no es la cabecera; se mide y se informa, no se arregla acá.
- Rediseñar la cabecera móvil (menú colapsable, menos filas) o tocar `SelectorDeTema`, `Boton`, `Tabla`.
- `CHANGELOG.md`, `README.md`, `PENDIENTE.md`: los lleva la sesión de documentación de dev-68; tocarlos acá crea conflicto.
- Dependencias nuevas (npm o Composer), cambios de versión, `types/generated.d.ts`.
- Push, PR y limpieza del stack local: los hace el arquitecto después del APROBADO.


---

# Ronda 2 (ampliación del arquitecto, 2026-12-01): hallazgos de la revisión de Codex sobre el PR #6

Las Tareas 1 a 4 de arriba están cerradas y aprobadas. Tras publicar la rama, la revisión de Codex (`VEREDICTO: CAMBIOS`)
encontró cuatro defectos **solo en los tests**: no cambian el código de producción (`cabecera.ts`, `Marco.tsx`,
`consola.css` no se tocan). Desde `0df2e7e` el spec se llama `e2e/tests/accesibilidad-consola-foco-no-tapado.spec.ts` (para
que corra en el paso bloqueante `npx playwright test accesibilidad` de `.github/workflows/ci.yml:359`); el nombre viejo
`consola-foco-no-tapado.spec.ts` ya no existe y **el `borrador/` queda como historia: ya no es idéntico al spec** y no hay
que volver a comparar con él. No se renombra nada más.

## Diagnóstico de la ronda 2

1. `e2e/tests/accesibilidad-consola-foco-no-tapado.spec.ts:216-220` — solo se afirma `sticky` cuando `barraFija` es `true`.
   Nada afirma lo contrario en 390×844 y 320×256: una regresión a `sticky`/`fixed` allí pasaría.
2. Mismo archivo `:261-267` — la comprobación de Reflow está dentro de `if (barra.desplazamiento > barra.alto)`: si la página
   no desplaza lo suficiente, se omite **en silencio** y el caso queda verde sin medir.
3. Mismo archivo `:42` y `:226-231` — `/consola` tiene `paradasMinimas: 0`: el caso puede no medir ningún control fuera de la
   cabecera y pasar igual.
4. `resources/js/consola/lib/cabecera.test.ts:36,44,46,74,92,100` — los tests descartan o no guardan la función de limpieza
   que devuelve `publicarAltoDeCabecera`, y dejan listeners `resize` retenidos durante toda la suite.

## Tarea 5

**Limpieza en `afterEach` de `cabecera.test.ts` (Vitest).** Archivo: `resources/js/consola/lib/cabecera.test.ts`, y solo ese.

- Añadir `const limpiezas: Array<() => void> = [];` y una función `publicar(cabecera: HTMLElement)` que llame a
  `publicarAltoDeCabecera(cabecera)`, guarde en `limpiezas` la función devuelta y la devuelva.
- Sustituir **todas** las llamadas directas a `publicarAltoDeCabecera(...)` dentro de los `it` por `publicar(...)` (el
  `it` de `expect(() => publicarAltoDeCabecera(cabecera)).not.toThrow()` pasa a `expect(() => publicar(cabecera)).not.toThrow()`).
  El import de `publicarAltoDeCabecera` se queda (lo usa `publicar`).
- En el `afterEach` existente, **antes** de lo que ya hace, ejecutar cada limpieza y vaciar el arreglo:
  `limpiezas.splice(0).forEach((soltar) => soltar());`. La función de limpieza es idempotente (`disconnect`,
  `removeEventListener` y `removeProperty` repetidos son inocuos), así que los `it` que ya llaman `soltar()` a mano siguen igual.
- Ninguna aserción existente cambia. No hay que cambiar `cabecera.ts`.

Verificación:

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh consola-foco-cabecera 5 '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx vitest run resources/js/consola/lib/cabecera.test.ts'
```

Salida esperada: 6 tests en verde. Además, `grep -c "publicarAltoDeCabecera(" resources/js/consola/lib/cabecera.test.ts`
debe dar 1 (la llamada dentro de `publicar`; el import no lleva paréntesis) y
`grep -n "limpiezas.splice" resources/js/consola/lib/cabecera.test.ts` debe mostrar el `afterEach`.

Criterios de aceptación: los 6 tests en verde; ninguna llamada a `publicarAltoDeCabecera` fuera de `publicar`; el `afterEach`
llama a todas las limpiezas. Commit local: `git commit --only -m "…" -- resources/js/consola/lib/cabecera.test.ts`
(español, sin atribución a ninguna IA).

## Tarea 6

**Endurecer el spec (Playwright).** Archivo: `e2e/tests/accesibilidad-consola-foco-no-tapado.spec.ts`, y solo ese. No cambia
nada del código de producción.

1. **Contraparte de `sticky` (hallazgo 1).** Reemplazar el bloque `if (ventana.barraFija) { … }` (`:218-220`) por:

```ts
          if (ventana.barraFija) {
            expect(posicion, `En ${ventana.nombre} la barra tiene que seguir fija arriba`).toBe('sticky');
          } else {
            expect(
              ['sticky', 'fixed'],
              `En ${ventana.nombre} la barra no puede quedarse fija (position=${posicion}): taparía el contenido (Reflow)`,
            ).not.toContain(posicion);
          }
```

2. **Reflow siempre se mide (hallazgo 2).** Antes de bajar al final, si la página no desplaza lo bastante, se añade al final de
   `<body>` un relleno que sí la haga desplazar; después la comprobación es incondicional y falla con mensaje claro si aun así
   no desplaza. El relleno va **después** de los recorridos con Tab, así que no altera las paradas medidas. Sustituir `:250-267`
   (comentario, `const barra = …` y el `if`) por:

```ts
          // Reflow: se baja hasta el final y se mira cuánto de la ventana sigue
          // ocupando la barra. La medición corre SIEMPRE: si la página no desplaza
          // lo bastante se le añade un relleno (aria-hidden, al final del body,
          // cuando ya terminaron los recorridos con el tabulador) y, si aun así
          // no desplaza, el caso falla en vez de pasar sin medir.
          const barra = await page.evaluate(() => {
            const cabecera = document.querySelector('header')!;
            const alto = Math.round(cabecera.getBoundingClientRect().height);

            if (document.documentElement.scrollHeight - window.innerHeight <= alto) {
              const relleno = document.createElement('div');

              relleno.setAttribute('aria-hidden', 'true');
              relleno.style.height = `${window.innerHeight * 3}px`;
              document.body.append(relleno);
            }

            window.scrollTo(0, document.documentElement.scrollHeight);

            const caja = cabecera.getBoundingClientRect();
            const visible = Math.max(0, Math.min(caja.bottom, window.innerHeight) - Math.max(caja.top, 0));

            return { desplazamiento: window.scrollY, fraccion: visible / window.innerHeight, alto: Math.round(caja.height) };
          });

          expect(
            barra.desplazamiento,
            `La página no desplaza (scrollY=${barra.desplazamiento}) más que la cabecera (${barra.alto}px) ni con relleno: no se pudo medir el Reflow`,
          ).toBeGreaterThan(barra.alto);
          expect(
            barra.fraccion,
            `Con la página desplazada, la cabecera (${barra.alto}px) sigue ocupando el ${Math.round(barra.fraccion * 100)} % ` +
              `de una ventana de ${ventana.alto}px de alto`,
          ).toBeLessThanOrEqual(TOPE_DE_BARRA_PEGADA);
```

   (`style.height` por CSSOM es válido con la política de contenido: no es el atributo `style` en el marcado.)

3. **Controles medidos en cada página (hallazgo 3).** Primero **medir**: con el stack arriba, un script desechable (en
   `.superpowers/minimax/consola-foco-cabecera/`, no en `e2e/`) recorre `/consola` con Tab en las cuatro ventanas y cuenta las
   paradas fuera de `<header>` (copiar la lógica de `recorrer`/`medirElFoco` del spec). Con ese dato:
   - Si en **las cuatro ventanas** `/consola` tiene al menos 1 parada fuera de la cabecera: `paradasMinimas: 1` para `/consola`.
   - Si en alguna no tiene ninguna: sacar `/consola` de `PANTALLAS` (el test cubre entonces solo `/consola/eventos`, que sí tiene 3 o
     más) y dejar escrito en este mismo plan, en una sección `## Resultado de la construcción de la Tarea 6`, el recuento medido por
     ventana y por qué `/consola` no tiene controles fuera de la cabecera. En ese caso el comentario de `PANTALLAS` en el spec
     explica lo mismo en una línea.
   - En cualquiera de los dos casos, `paradasMinimas` queda como número ≥ 1 en todas las entradas que sigan en `PANTALLAS`.

Verificación (usa el nombre nuevo del archivo):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh consola-foco-cabecera 6 '~/bin/carga-segura inv-d -- bash -c "cd e2e && BASE_URL=http://127.0.0.1:8043 npx playwright test --config ../.superpowers/minimax/consola-foco-cabecera/pw.config.cjs accesibilidad-consola-foco-no-tapado --project=chromium"'
```

(Si el stack no está arriba: `bash .superpowers/minimax/consola-foco-cabecera/stack-arriba.sh`, siempre por `~/bin/carga-segura inv-d --`. Si hay
que reconstruir assets: `docker exec inv-d-consola npm run build && docker exec inv-d-consola php artisan octane:reload`.)

Salida esperada: `8 passed` más `auth.setup` (0 fallidos, 0 «flaky»). Para demostrar que el endurecimiento muerde, el constructor
comprueba una vez a mano (y deja la línea en `construccion-3.log`) que con la cabecera forzada a `position: sticky` a 390×844
(una copia desechable del spec fuera de `e2e/` con un `page.addStyleTag` que fuerce `header { position: sticky !important }`) el caso
de 390×844 falla con el mensaje «no puede quedarse fija». No se commitea esa copia: el estado final del árbol de producción es el de `4c61bd0`.

Criterios de aceptación: los 8 casos en verde; `git diff --stat` de la tarea solo muestra el spec; la comprobación de Reflow
no tiene ningún `if` que la omita; ninguna entrada de `PANTALLAS` con `paradasMinimas` menor que 1. Commit local:
`git commit --only -m "…" -- e2e/tests/accesibilidad-consola-foco-no-tapado.spec.ts` (español, sin atribución a ninguna IA).

## Tarea 7

**Verificación final de la ronda 2.** Sin archivos nuevos.

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh consola-foco-cabecera 7 '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx vitest run'
bash $S/verificar.sh consola-foco-cabecera 7 '~/bin/carga-segura inv-d -- docker exec inv-d-consola npx tsc --noEmit'
bash $S/verificar.sh consola-foco-cabecera final '~/bin/carga-segura inv-d -- red-team-fuzzer .'
bash $S/verificar.sh consola-foco-cabecera final '~/bin/carga-segura inv-d -- universal-pattern-detector --with-semgrep .'
```

Salida esperada: Vitest completo en verde; `tsc --noEmit` sin salida y código 0; los dos escáneres con código 0.
Criterios de aceptación: los cuatro en verde y `git status --short` sin cambios pendientes fuera de `.superpowers/`.

## Fuera de alcance de la ronda 2

- Todo lo de «Fuera de alcance» de arriba, y además: **no se toca el código de producción** (`cabecera.ts`, `Marco.tsx`,
  `consola.css`), `.github/`, los hooks de git, archivos de entorno, ni este `plan.md` salvo la sección
  `## Resultado de la construcción de la Tarea 6` si aplica.
- No subir el cupo de `carga-segura` (variables `CARGA_MAX_*`): un trabajo a la vez, carga ≤ 30, guarda de 8 GB. El navegador de
  Playwright lo cierra el propio runner al terminar; si queda un Chrome abierto, se cierra antes de continuar.
- Renombrar de nuevo el spec, tocar el borrador, merge, push y PR: el push lo hace el arquitecto tras el APROBADO.

PLAN_LISTO
