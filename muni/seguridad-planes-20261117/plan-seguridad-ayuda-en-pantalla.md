# Plan

Etapa 1 de «ayuda en pantalla»: una guía rápida dentro de la sala (`/consola/sala`) y de la app de terreno, breve y por pantalla, en diálogos accesibles que nunca se abren solos, con el texto en un solo archivo versionado por superficie y sin dependencias nuevas.

## Diagnóstico

Diseño completo: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-ayuda-en-pantalla.md`.

### A. Qué ayuda existe hoy

- **Sala.** El botón «?» de la barra (`resources/js/consola/components/sala/BarraDeSala.tsx:313`, nombre accesible «Ayuda de atajos de teclado») y la tecla `?` (`resources/js/consola/sala/atajos.ts`, mapa `'?': 'ayuda'`) abren `resources/js/consola/components/sala/AyudaDeAtajos.tsx:19`: un `<Modal>` titulado «Atajos de teclado» con el interruptor de atajos y la leyenda. Sólo atajos. En el teléfono ese botón vive dentro de «Más» (`BarraDeSala.tsx:398`): la única ayuda estaba detrás del menú que no se entendió.
- **App de terreno.** Ya existe la hoja «Ayuda» (`resources/app-terreno/ui/Ayuda.tsx`): diálogo con foco atrapado, `Esc`, fondo inerte y el pánico alcanzable (`ui/dialogo.ts`). Muestra tres tarjetas fijas (`TARJETAS_DE_AYUDA`, `ui/PrimeraVez.tsx:12`), el número de la central y la versión. El botón está en `ui/PantallaSinTurno.tsx:102` y `ui/PantallaDeTurno.tsx:258`. No dice nada de la pantalla en que se abre.
- **Panel Filament.** Tiene su propio sistema de recorridos (`OnboardingTour*`, `resources/js/tour.js`). Fuera de esta etapa.

### B. Qué falta (este plan)

1. Sala: una guía rápida dentro del mismo diálogo, y que el botón se reconozca («Ayuda» en vez de «?»).
2. Terreno: que la hoja «Ayuda» explique la pantalla desde la que se abrió.
3. El texto en un archivo por superficie, con una prueba que lo ate al código.

### C. De dónde sale cada afirmación del texto (verificado leyendo el código)

Sala (`resources/js/consola/`):

- La denuncia nueva entra a «Por confirmar» (`components/sala/ColaDeAvisos.tsx:75`); bajo 1280 px esa lista es la pestaña «1 · Cola» (`pages/Sala.tsx:54-57`, `components/sala/ZonasDeLaSala.tsx:34`). Suena un tono de dos notas graves salvo en «Silenciado», y la pestaña lleva la cuenta de los no vistos (`sala/useAvisosNuevos.ts`, `sala/sonido.ts`, `components/sala/AvisosDeSla.tsx:449`). «Confirmar» la pasa a pendiente y «Descartar…» pide motivo (`components/sala/TarjetaDeIncidente.tsx:305-308`, `app/Http/Controllers/Consola/AccionesDeSalaController.php:52-63`). El pánico nace pendiente (`app/Services/Despacho/RegistroDePanico.php:89`).
- «Patrullas en turno» va arriba de las columnas del tablero (`components/sala/Tablero.tsx:148`) y muestra estado, incidente y antigüedad de la posición aunque no haya GPS (`components/sala/PatrullasEnTurno.tsx`). El turno lo abre la central en el Panel, en Turnos → «Abrir turno» (`app/Filament/Resources/Turnos/Pages/CreateTurno.php:36`, `docs/manual/roles/operador.md:90-98`).
- «Más» y su contenido: `components/sala/BarraDeSala.tsx:134` (`MenuMas`), `:267-317` (`secundarios`), `:327-351` (`salidaDelMenu`) y `:398-413`.
- Asignar: «Asignar patrulla…», «Sugerida», «Reasignar…», «Desasignar», «Resolver…», «Cercanas», «Mapa», «Ficha» (`components/sala/TarjetaDeIncidente.tsx:311-356`, `components/sala/ModalDeAsignacion.tsx:219`).
- «Sin conexión en vivo», el intervalo y «Recargar estado»: `components/sala/BarraDeSala.tsx:72-90` y `:386-390`; el intervalo sale de `INTERVALO_BASE_MS` (`sala/contingencia.ts:20`) y el texto lo interpola, no lo copia.

Terreno (`resources/app-terreno/`):

- Sin turno: lo abre la central, la pantalla cambia sola y la app revisa cada minuto (`ui/PantallaSinTurno.tsx:9-21` y `:73-90`).
- Turno: el incidente va arriba (`ui/PantallaDeTurno.tsx:249-250`); «Aceptar incidente», «Llegué al lugar», «Resolver» y «Cómo llegar» (`ui/IncidenteAsignado.tsx:305-353`, `:534`; `turno.ts:4086-4100`); «Patrulla y dotación», «Disponible», «Fuera de servicio» (`ui/Dotacion.tsx:50-102`); «Ronda», «Iniciar ronda», «Cerrar ronda» (`ui/Ronda.tsx:59-90`); «Todo en orden» (`ui/TodoEnOrden.tsx`).

### D. Reglas que valen para todas las tareas

- **Nada aparece solo.** La ayuda se abre únicamente con su botón (o `?` en la sala). Sin globos, sin recorridos, sin `driver.js`, sin dependencias nuevas.
- **Accesible (WCAG 2.2 AA).** Se reutilizan los diálogos que ya existen (`<Modal>` en la sala; `useDialogo` en terreno): foco adentro, `Esc`, foco de vuelta al disparador. En la sala cada `summary` mide 44 px y muestra foco. En terreno el pánico sigue alcanzable con la ayuda abierta: no se toca `dialogo.ts`.
- **El texto vive en un archivo por superficie:** `resources/js/consola/sala/ayuda.ts` y `resources/app-terreno/ayuda.ts`. Ningún otro archivo lleva frases de ayuda nuevas. La app de terreno se compila aparte y no importa nada de fuera de su carpeta: por eso son dos archivos y no uno.
- **El texto se transcribe tal cual está en este plan.** Lo va a corregir César después; no «mejorarlo» al construir. Cada etiqueta entre «» tiene que existir escrita igual en el código (lo cobra `ayuda.test.ts`).
- **No cambian los selectores existentes:** el nombre accesible del botón de la sala sigue siendo «Ayuda de atajos de teclado» y el título del diálogo sigue conteniendo «atajos de teclado» (lo usan `resources/js/consola/pages/Sala.test.tsx:231`, `e2e/tests/consola-sala.spec.ts:99` y `e2e/tests/consola-sala-reflow.spec.ts:69`).
- Sin migraciones, sin interruptor: es contenido de ayuda, no una función de riesgo. No tocar `phpunit.xml`.
- Cada verificación se registra con `bash "$S/verificar.sh" ayuda-en-pantalla <N|final> [--rojo] '<comando>'`, de a una; el `--rojo` va ANTES de escribir el código de la tarea.
- El código de este plan fue prototipado fuera del repo: las pruebas nuevas pasaron ahí, junto con `npm run test:js` completo, `node --test tests/js/*.test.js` y `npx tsc --noEmit`. Si algo no calza, comparar con el bloque del plan antes de cambiar una prueba.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos archivos de contenido y dos componentes que los pintan dentro de diálogos que ya existen.

## Tarea 1

**La guía rápida de la sala, y el botón que dice «Ayuda».**

Archivo nuevo `resources/js/consola/sala/ayuda.ts` (el texto de ayuda de la sala, completo):

```ts
/*
 * La guía rápida de la sala: el texto que abre el botón «Ayuda» (tecla `?`).
 *
 * TODO el texto de ayuda de la sala vive acá, a propósito: corregir una frase
 * es un commit de un archivo. Reglas del contenido:
 *   · Breve y en «tú»: pocas frases por tema, sin jerga.
 *   · Cada nombre de botón o de zona va entre «» y escrito IGUAL que en la
 *     pantalla: `ayuda.test.ts` falla si la etiqueta ya no existe en el código.
 *   · Nada de datos personales ni de ejemplos con personas reales.
 */
import { INTERVALO_BASE_MS } from './contingencia';

export interface TemaDeAyuda {
    clave: string;
    titulo: string;
    pasos: readonly string[];
}

export const GUIA_DE_LA_SALA: ReadonlyArray<TemaDeAyuda> = [
    {
        clave: 'denuncia-nueva',
        titulo: 'Cómo llega una denuncia nueva',
        pasos: [
            'Aparece en «Por confirmar». En el teléfono y en pantallas angostas esa lista está en la pestaña «Cola», la número 1.',
            'Suena un tono de dos notas graves. Con la sala en «Silenciado» no suena, pero el aviso aparece igual.',
            'Si estás mirando otra pestaña, «Cola» muestra cuántos avisos nuevos quedaron sin ver.',
            '«Confirmar» la pasa a «Pendientes», lista para asignar. «Descartar…» pide un motivo.',
            'Un pánico de patrulla no pasa por «Por confirmar»: entra directo a «Pendientes», con una franja roja y una sirena.',
        ],
    },
    {
        clave: 'patrulla-en-turno',
        titulo: 'Dónde aparece la patrulla cuando se abre su turno',
        pasos: [
            'En «Patrullas en turno», arriba del tablero. En pantallas angostas el tablero es la pestaña «Tablero», la número 2.',
            'Cada móvil muestra su estado, el incidente que atiende y hace cuánto reportó su posición.',
            'Aparece apenas se abre el turno, aunque el teléfono todavía no reporte posición. En el mapa se ve cuando la reporta.',
            'El turno se abre en el Panel, en Turnos, con «Abrir turno». El patrullero no lo abre desde su teléfono.',
        ],
    },
    {
        clave: 'menu-mas',
        titulo: 'El menú «Más» del teléfono',
        pasos: [
            'En el teléfono, la barra de arriba muestra la conexión, la hora y el botón «Más».',
            '«Más» reúne lo demás: quién está en la sala, «Escritorio», «Panel», «Métodos de verificación», el modo noche, el sonido, «Pantalla completa» y esta ayuda.',
            'Al final están «Mi turno», «Eventos» y «Salir». Algunos enlaces dependen de tus permisos.',
            'Se cierra con la tecla Esc o tocando fuera del menú.',
        ],
    },
    {
        clave: 'asignar',
        titulo: 'Asignar una patrulla',
        pasos: [
            'En un incidente de «Pendientes», «Asignar patrulla…» abre la lista de patrullas. Si el incidente está ubicado en el mapa, la primera viene marcada «Sugerida».',
            'En «En curso» puedes usar «Reasignar…» o «Desasignar». «Resolver…» aparece cuando la patrulla ya está en el lugar.',
            '«Cercanas» muestra las patrullas más cercanas, «Mapa» lleva el mapa al incidente y «Ficha» abre el relato completo, las fotos y el historial.',
        ],
    },
    {
        clave: 'sin-conexion',
        titulo: 'Si la barra dice «Sin conexión en vivo»',
        pasos: [
            `La sala sigue funcionando: se actualiza sola cada ${INTERVALO_BASE_MS / 1_000} segundos.`,
            '«Recargar estado» la actualiza al momento.',
            'Mientras dure, no se muestra quién más está en la sala.',
            'Si dice que la sesión expiró, recarga la página y vuelve a entrar.',
        ],
    },
];
```

`resources/js/consola/components/sala/AyudaDeAtajos.tsx` (título nuevo, la guía antes de los atajos, un subtítulo para los atajos):

```diff
--- a/resources/js/consola/components/sala/AyudaDeAtajos.tsx
+++ b/resources/js/consola/components/sala/AyudaDeAtajos.tsx
@@ -2,6 +2,7 @@
 import { Boton } from '@/consola/components/ui/Boton';
 import { Modal } from '@/consola/components/ui/Modal';
 import { guardarPreferenciaDeAtajos, leerPreferenciaDeAtajos, LEYENDA_DE_ATAJOS } from '@/consola/sala/atajos';
+import { GUIA_DE_LA_SALA } from '@/consola/sala/ayuda';
 
 export function AyudaDeAtajos({ abierto, alCerrar }: { abierto: boolean; alCerrar: () => void }) {
     // PR #42, WCAG 2.1.4: interruptor visible para apagar o reactivar los
@@ -16,7 +17,35 @@
     }
 
     return (
-        <Modal abierto={abierto} titulo="Atajos de teclado" alCerrar={alCerrar} acciones={<Boton type="button" onClick={alCerrar}>Cerrar</Boton>}>
+        // El título conserva «atajos de teclado»: es como lo conocen quienes ya usan `?`.
+        <Modal abierto={abierto} titulo="Ayuda de la sala y atajos de teclado" alCerrar={alCerrar} acciones={<Boton type="button" onClick={alCerrar}>Cerrar</Boton>}>
+            {/*
+              * La guía rápida (`sala/ayuda.ts`): un `<details>` nativo por tema, todos
+              * plegados. Teclado y lector de pantalla sin JS extra, y el diálogo abre
+              * corto: quien vino por los atajos los tiene a un vistazo. Nunca se abre
+              * sola: sólo con «Ayuda» o con `?`.
+              */}
+            <section aria-labelledby="ayuda-guia-rapida" className="mb-5">
+                <h3 id="ayuda-guia-rapida" className="mb-2 font-semibold">
+                    Guía rápida
+                </h3>
+                <div className="flex flex-col gap-1">
+                    {GUIA_DE_LA_SALA.map((tema) => (
+                        <details key={tema.clave} data-tema={tema.clave} className="rounded-consola-sm border border-borde">
+                            <summary className="flex min-h-[44px] cursor-pointer items-center px-3 text-sm font-semibold text-texto focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco">
+                                {tema.titulo}
+                            </summary>
+                            <ul className="list-disc space-y-1 px-3 pb-3 pl-8 text-sm">
+                                {tema.pasos.map((paso) => (
+                                    <li key={paso}>{paso}</li>
+                                ))}
+                            </ul>
+                        </details>
+                    ))}
+                </div>
+            </section>
+
+            <h3 className="mb-2 font-semibold">Atajos de teclado</h3>
             <Boton type="button" variante="secundario" aria-pressed={activados} onClick={alternarAtajos} className="mb-4 w-full sm:w-auto">
                 Atajos de teclado: {activados ? 'activados' : 'desactivados'}
             </Boton>
```

`resources/js/consola/components/sala/BarraDeSala.tsx` (sólo el texto visible del botón; `aria-label` y `aria-keyshortcuts` no cambian):

```diff
--- a/resources/js/consola/components/sala/BarraDeSala.tsx
+++ b/resources/js/consola/components/sala/BarraDeSala.tsx
@@ -311,7 +311,7 @@
                 Pantalla completa
             </Boton>
             <Boton type="button" onClick={alPedirAyuda} className="!min-h-[32px] !px-2 !py-1 text-xs" aria-label="Ayuda de atajos de teclado" aria-keyshortcuts="?">
-                ?
+                Ayuda
             </Boton>
         </div>
     );
```

Tests de aceptación. Archivo nuevo `resources/js/consola/sala/ayuda.test.ts`:

```ts
// @vitest-environment node
/*
 * La guía rápida de la sala (`ayuda.ts`): breve, en «tú» y atada al código.
 *
 * El candado que importa es el último: cada etiqueta que la guía cita entre «»
 * tiene que existir, escrita igual, en algún fuente de la consola (o, para lo
 * que vive en el Panel, en el fuente PHP que la define). Si alguien renombra
 * un botón y no corrige la ayuda, esta prueba lo dice.
 */
import { readdirSync, readFileSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';
import { GUIA_DE_LA_SALA } from './ayuda';

const CONSOLA = fileURLToPath(new URL('..', import.meta.url)); // resources/js/consola/
const RAIZ = fileURLToPath(new URL('../../../..', import.meta.url)); // raíz del repo

/** Etiquetas que no están en la consola sino en el Panel: dónde se definen. */
const DEL_PANEL: Readonly<Record<string, string>> = {
    'Abrir turno': 'app/Filament/Resources/Turnos/Pages/CreateTurno.php',
};

function fuentes(carpeta: string): string[] {
    return readdirSync(carpeta).flatMap((nombre) => {
        const ruta = join(carpeta, nombre);

        if (statSync(ruta).isDirectory()) {
            return fuentes(ruta);
        }

        const esFuente = /\.tsx?$/.test(nombre) && !/\.test\.tsx?$/.test(nombre) && !nombre.endsWith('.d.ts') && !ruta.endsWith(join('sala', 'ayuda.ts'));

        return esFuente ? [ruta] : [];
    });
}

const textos = GUIA_DE_LA_SALA.flatMap((tema) => [tema.titulo, ...tema.pasos]);

describe('guía rápida de la sala', () => {
    it('tiene los tres temas que no se entendieron en la prueba en terreno', () => {
        expect(GUIA_DE_LA_SALA.map((tema) => tema.clave)).toEqual(expect.arrayContaining(['denuncia-nueva', 'patrulla-en-turno', 'menu-mas']));
    });

    it('es breve: pocos temas, pocas frases y frases cortas', () => {
        expect(GUIA_DE_LA_SALA.length).toBeGreaterThan(0);
        expect(GUIA_DE_LA_SALA.length).toBeLessThanOrEqual(6);

        for (const tema of GUIA_DE_LA_SALA) {
            expect(tema.titulo.trim()).not.toBe('');
            expect(tema.pasos.length, tema.clave).toBeGreaterThan(0);
            expect(tema.pasos.length, tema.clave).toBeLessThanOrEqual(5);

            for (const paso of tema.pasos) {
                expect(paso.length, paso).toBeLessThanOrEqual(200);
            }
        }
    });

    it('las claves no se repiten', () => {
        const claves = GUIA_DE_LA_SALA.map((tema) => tema.clave);

        expect(new Set(claves).size).toBe(claves.length);
    });

    it('habla de «tú»: sin voseo ni «usted»', () => {
        const voseo = /(?<![\p{L}])(?:vos|usted(?:es)?|tenés|podés|querés|tocá|abrí|cerrá|usá|mirá|confirmá|recargá|volvé|esperá|avisá|elegí)(?![\p{L}])/giu;

        expect(textos.flatMap((texto) => Array.from(texto.matchAll(voseo)).map((m) => m[0]))).toEqual([]);
    });

    it('cada etiqueta citada entre «» existe, escrita igual, en el código', () => {
        const consola = fuentes(CONSOLA);
        expect(consola.length).toBeGreaterThan(50);
        const codigo = consola.map((ruta) => readFileSync(ruta, 'utf8')).join('\n');

        const citadas = Array.from(new Set(textos.flatMap((texto) => Array.from(texto.matchAll(/«([^»]+)»/g)).map((m) => m[1] as string))));
        expect(citadas.length).toBeGreaterThan(10);

        const huerfanas = citadas.filter((etiqueta) => {
            const delPanel = DEL_PANEL[etiqueta];

            return delPanel === undefined ? !codigo.includes(etiqueta) : !readFileSync(join(RAIZ, delPanel), 'utf8').includes(etiqueta);
        });

        expect(huerfanas).toEqual([]);
    });
});
```

Archivo nuevo `resources/js/consola/components/sala/AyudaDeAtajos.guia.test.tsx`:

```tsx
import { fireEvent, render, screen, within } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { GUIA_DE_LA_SALA } from '@/consola/sala/ayuda';
import { AyudaDeAtajos } from './AyudaDeAtajos';

/*
 * La ayuda de la sala (prueba en terreno del 18-nov-2026): además de los
 * atajos, una guía rápida por tema. En un diálogo (foco atrapado y Esc, los da
 * `<Modal>`), con cada tema plegado: nada tapa controles ni se abre solo.
 */
describe('AyudaDeAtajos — guía rápida', () => {
    it('cerrada no muestra nada: la ayuda nunca aparece sola', () => {
        render(<AyudaDeAtajos abierto={false} alCerrar={() => {}} />);

        expect(document.querySelector('dialog[open]')).toBeNull();
    });

    it('es un diálogo con nombre, con la guía rápida y los atajos como secciones con título', () => {
        render(<AyudaDeAtajos abierto alCerrar={() => {}} />);

        const dialogo = screen.getByRole('dialog', { name: 'Ayuda de la sala y atajos de teclado' });
        expect(within(dialogo).getByRole('heading', { level: 3, name: 'Guía rápida' })).not.toBeNull();
        expect(within(dialogo).getByRole('heading', { level: 3, name: 'Atajos de teclado' })).not.toBeNull();
        // Los atajos siguen estando: la guía se suma, no los reemplaza.
        expect(within(dialogo).getByText('Ir a la cola de avisos')).not.toBeNull();
    });

    it('muestra un tema plegable por cada tema de la guía, con su título en el `summary` y 44 px de alto', () => {
        render(<AyudaDeAtajos abierto alCerrar={() => {}} />);

        const temas = Array.from(document.querySelectorAll<HTMLDetailsElement>('details[data-tema]'));
        expect(temas.map((tema) => tema.dataset.tema)).toEqual(GUIA_DE_LA_SALA.map((tema) => tema.clave));

        temas.forEach((tema, indice) => {
            const resumen = tema.querySelector('summary') as HTMLElement;
            expect(resumen.textContent).toBe(GUIA_DE_LA_SALA[indice]?.titulo);
            expect(resumen.className.split(/\s+/)).toContain('min-h-[44px]');
            expect(resumen.className).toContain('focus-visible:outline-foco');
            // Plegado de entrada: el diálogo abre corto.
            expect(tema.open).toBe(false);
        });
    });

    it('cada tema trae todas sus frases, en una lista', () => {
        render(<AyudaDeAtajos abierto alCerrar={() => {}} />);

        for (const tema of GUIA_DE_LA_SALA) {
            const bloque = document.querySelector(`details[data-tema="${tema.clave}"]`) as HTMLElement;
            const frases = Array.from(bloque.querySelectorAll('ul > li')).map((li) => li.textContent);

            expect(frases).toEqual([...tema.pasos]);
        }
    });

    it('explica lo que no se entendió en terreno: la denuncia nueva, la patrulla al abrir turno y el menú «Más»', () => {
        render(<AyudaDeAtajos abierto alCerrar={() => {}} />);

        const texto = (clave: string) => (document.querySelector(`details[data-tema="${clave}"]`) as HTMLElement).textContent ?? '';

        expect(texto('denuncia-nueva')).toContain('«Por confirmar»');
        expect(texto('patrulla-en-turno')).toContain('«Patrullas en turno»');
        expect(texto('menu-mas')).toContain('«Más»');
    });

    it('«Cerrar» avisa al que la abrió', () => {
        let cerrada = 0;
        render(<AyudaDeAtajos abierto alCerrar={() => { cerrada += 1; }} />);

        fireEvent.click(screen.getByText('Cerrar', { selector: 'button' }));

        expect(cerrada).toBe(1);
    });
});
```

Archivo nuevo `resources/js/consola/components/sala/BarraDeSala.ayuda.test.tsx`:

```tsx
import { fireEvent, render, screen } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { restablecerParaPruebas } from '@/consola/sala/store';
import { BarraDeSala } from './BarraDeSala';

/*
 * Prueba en terreno del 18-nov-2026: el botón de ayuda era un «?» que nadie
 * reconoció. Ahora dice «Ayuda». El nombre accesible no cambia (contiene el
 * texto visible, WCAG 2.5.3) y el atajo `?` sigue declarado.
 */
vi.mock('@inertiajs/react', () => ({
    Link: ({ href, children, ...resto }: { href: string; children: React.ReactNode }) => (
        <a href={href} {...resto}>
            {children}
        </a>
    ),
}));

vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => (nombre: string) => `/${nombre}` }));

vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => false }));

beforeEach(() => {
    restablecerParaPruebas();
});

describe('BarraDeSala — botón de ayuda', () => {
    it('dice «Ayuda» a la vista, con un nombre accesible que lo contiene y el atajo declarado', () => {
        render(<BarraDeSala alPantallaCompleta={() => {}} alAyuda={() => {}} />);

        const boton = screen.getByRole('button', { name: 'Ayuda de atajos de teclado' });

        expect(boton.textContent).toBe('Ayuda');
        expect(boton.getAttribute('aria-label')).toContain(boton.textContent);
        expect(boton.getAttribute('aria-keyshortcuts')).toBe('?');
    });

    it('al pulsarlo pide la ayuda', () => {
        const alAyuda = vi.fn();
        render(<BarraDeSala alPantallaCompleta={() => {}} alAyuda={alAyuda} />);

        fireEvent.click(screen.getByRole('button', { name: 'Ayuda de atajos de teclado' }));

        expect(alAyuda).toHaveBeenCalledTimes(1);
    });
});
```

Documentación (misma tarea):

- `CHANGELOG.md`, en `## [Sin publicar]` → `### Agregado`, como primer ítem:

```markdown
- **La sala tiene una guía rápida dentro del sistema.** Prueba en terreno del 18-nov-2026: no era evidente cómo llega una denuncia nueva, dónde aparece la patrulla al abrir su turno ni qué hay en «Más». El botón de ayuda de la barra ahora dice **«Ayuda»** (antes «?»; la tecla `?` sigue abriéndola) y el diálogo suma, antes de los atajos de teclado, una **guía rápida** de cinco temas plegables: la denuncia nueva, la patrulla en turno, el menú «Más» del teléfono, asignar una patrulla y qué hacer sin conexión en vivo. No aparece sola ni tapa controles. El texto vive en un solo archivo (`resources/js/consola/sala/ayuda.ts`) y una prueba falla si cita un botón que ya no existe. **Al desplegar:** nada que configurar; no hay migraciones ni variables nuevas. Candados: `resources/js/consola/sala/ayuda.test.ts`, `resources/js/consola/components/sala/AyudaDeAtajos.guia.test.tsx`, `resources/js/consola/components/sala/BarraDeSala.ayuda.test.tsx`.
```

- `docs/manual/roles/operador.md`, dos reemplazos de texto exactos:
  - `**Sonido**, **Pantalla completa** y **?** (atajos de teclado).` → `**Sonido**, **Pantalla completa** y **Ayuda** (guía rápida y atajos de teclado; también se abre con la tecla **?**).`
  - `**Atajos de teclado** (toca **?** para verlos):` → `**Atajos de teclado** (toca **Ayuda** o la tecla **?** para verlos):`

Verificación:

```bash
bash "$S/verificar.sh" ayuda-en-pantalla 1 --rojo 'npx vitest run resources/js/consola/sala/ayuda.test.ts resources/js/consola/components/sala/AyudaDeAtajos.guia.test.tsx resources/js/consola/components/sala/BarraDeSala.ayuda.test.tsx'
bash "$S/verificar.sh" ayuda-en-pantalla 1 'npx vitest run resources/js/consola/sala/ayuda.test.ts resources/js/consola/components/sala/AyudaDeAtajos.guia.test.tsx resources/js/consola/components/sala/BarraDeSala.ayuda.test.tsx'
bash "$S/verificar.sh" ayuda-en-pantalla 1 'npx vitest run resources/js/consola/components/sala/AyudaDeAtajos.test.tsx resources/js/consola/components/sala/BarraDeSala.test.tsx resources/js/consola/components/sala/BarraDeSala.movil.test.tsx resources/js/consola/components/sala/BarraDeSala.salida.test.tsx resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/acentoDeLosControles.test.ts'
bash "$S/verificar.sh" ayuda-en-pantalla 1 'npx tsc --noEmit'
bash "$S/verificar.sh" ayuda-en-pantalla 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ManualesReemplazadosTest.php tests/Feature/CapturasDelManualTest.php'
```

Commit: `feat(sala): la ayuda de la sala suma una guía rápida y el botón dice «Ayuda»`

## Tarea 2

**La «Ayuda» de la app de terreno explica la pantalla en la que se abre.**

Archivo nuevo `resources/app-terreno/ayuda.ts` (todo el texto de ayuda del terreno; las tres tarjetas se MUEVEN acá sin cambiar una letra):

```ts
/*
 * Los textos de ayuda de la app de terreno, en un solo archivo.
 *
 *   · `TARJETAS_DE_AYUDA`: las tres cosas del primer turno («Para empezar» y la
 *     hoja «Ayuda»).
 *   · `GUIA_POR_PANTALLA`: lo que hay que saber de la pantalla desde la que se
 *     abrió la ayuda.
 *
 * Corregir una frase es un commit de este archivo (y un APK nuevo: el texto
 * viaja dentro de la app). Breve, en «tú», y con los nombres de los botones
 * escritos IGUAL que en la pantalla: `ayuda.test.ts` falla si dejan de existir.
 */
export const TARJETAS_DE_AYUDA: { clave: string; titulo: string; texto: string }[] = [
    {
        clave: 'panico',
        titulo: 'Pánico: dos toques',
        texto: 'El botón rojo de abajo siempre está a mano. El primer toque lo arma y el segundo avisa a la central con tu posición. No hay nada que leer ni confirmar.',
    },
    {
        clave: 'ronda',
        titulo: 'Ronda y procedimiento',
        texto: 'Abre la ronda al salir a la calle. Con la ronda abierta puedes registrar un procedimiento: eliges el tipo, cumples los pasos y lo cierras con el relato.',
    },
    {
        clave: 'senal',
        titulo: 'Sin señal, sigue',
        texto: 'Lo que registras queda guardado en el teléfono y se envía solo cuando vuelve la cobertura. La cabecera te dice cuántas acciones esperan.',
    },
];

export type PantallaConAyuda = 'sin-turno' | 'turno';

export const GUIA_POR_PANTALLA: Readonly<Record<PantallaConAyuda, { titulo: string; pasos: readonly string[] }>> = {
    'sin-turno': {
        titulo: 'Mientras esperas el turno',
        pasos: [
            'El turno lo abre la central, con la dotación y el móvil. No se abre desde el teléfono.',
            'Avisa a la central que ya ingresaste.',
            'Cuando lo abran, esta pantalla cambia sola: la app revisa cada minuto y también cuando vuelves a ella.',
            'Si dice «Sin señal», tu sesión sigue bien: la app vuelve a consultar cuando haya cobertura.',
        ],
    },
    turno: {
        titulo: 'Qué hay en esta pantalla',
        pasos: [
            'Arriba va el incidente que te asignó la central. Sus botones siguen un orden: «Aceptar incidente», «Llegué al lugar» y «Resolver».',
            '«Cómo llegar» abre la navegación del teléfono hacia el incidente.',
            'En «Patrulla y dotación» marcas «Disponible» o «Fuera de servicio». Mientras atiendes un incidente no se puede cambiar.',
            'En «Ronda», toca «Iniciar ronda» al salir a la calle y «Cerrar ronda» al volver. Para registrar un procedimiento necesitas la ronda abierta.',
            '«Todo en orden» agrupa lo que está al día: checklist, GPS, avisos y cola. Lo que necesita atención queda a la vista.',
            'La central ve tu móvil desde que abre el turno. En su mapa apareces cuando el teléfono envía la posición.',
        ],
    },
};
```

`resources/app-terreno/ui/PrimeraVez.tsx` (las tarjetas salen de este archivo; se reexportan porque `Ayuda.test.tsx` y otros las importan desde acá):

```diff
--- a/resources/app-terreno/ui/PrimeraVez.tsx
+++ b/resources/app-terreno/ui/PrimeraVez.tsx
@@ -1,31 +1,15 @@
+import { TARJETAS_DE_AYUDA } from '../ayuda';
 import { Boton } from './Boton';
 import { IconoEscudo, IconoIniciar, IconoSinSenal } from './iconos';
 import { Seccion } from './Seccion';
 import type { ReactNode } from 'react';
 
-/**
- * Las tres cosas que un patrullero nuevo necesita saber en el primer turno
- * (F4-34). Las mismas tarjetas se muestran una vez al abrir el turno y, para
- * siempre, dentro de la hoja «Ayuda». Una sola lista: si se corrige un texto,
- * se corrige en los dos sitios.
+/*
+ * Las tarjetas se muestran una vez al abrir el turno y, para siempre, dentro de
+ * la hoja «Ayuda». Su texto vive en `../ayuda.ts`, con el resto de la ayuda; se
+ * reexporta acá porque las pruebas y la hoja lo importan desde este módulo.
  */
-export const TARJETAS_DE_AYUDA: { clave: string; titulo: string; texto: string }[] = [
-    {
-        clave: 'panico',
-        titulo: 'Pánico: dos toques',
-        texto: 'El botón rojo de abajo siempre está a mano. El primer toque lo arma y el segundo avisa a la central con tu posición. No hay nada que leer ni confirmar.',
-    },
-    {
-        clave: 'ronda',
-        titulo: 'Ronda y procedimiento',
-        texto: 'Abre la ronda al salir a la calle. Con la ronda abierta puedes registrar un procedimiento: eliges el tipo, cumples los pasos y lo cierras con el relato.',
-    },
-    {
-        clave: 'senal',
-        titulo: 'Sin señal, sigue',
-        texto: 'Lo que registras queda guardado en el teléfono y se envía solo cuando vuelve la cobertura. La cabecera te dice cuántas acciones esperan.',
-    },
-];
+export { TARJETAS_DE_AYUDA };
 
 const ICONO: Record<string, ReactNode> = {
     panico: <IconoEscudo tamano={26} />,
```

`resources/app-terreno/ui/Ayuda.tsx` (prop `pantalla` opcional y la guía antes de las tarjetas):

```diff
--- a/resources/app-terreno/ui/Ayuda.tsx
+++ b/resources/app-terreno/ui/Ayuda.tsx
@@ -1,4 +1,5 @@
 import { useRef } from 'react';
+import { GUIA_POR_PANTALLA, type PantallaConAyuda } from '../ayuda';
 import { Boton } from './Boton';
 import { useDialogo } from './dialogo';
 import { IconoAyuda } from './iconos';
@@ -6,8 +7,9 @@
 import { TarjetasDeAyuda } from './PrimeraVez';
 
 /**
- * La hoja «Ayuda» (F4-34): las mismas tres tarjetas de la primera vez, el
- * número de la central y la versión instalada, que es lo que quien da soporte
+ * La hoja «Ayuda» (F4-34): la guía de la pantalla desde la que se abrió
+ * (`pantalla`, texto en `../ayuda.ts`), las mismas tres tarjetas de la primera
+ * vez, el número de la central y la versión instalada, que es lo que quien da soporte
  * pregunta primero. Es un diálogo modal de verdad: foco adentro, `Esc` cierra
  * y el foco vuelve al botón que la abrió. La modalidad la da `inert` sobre el
  * fondo, no `aria-modal`: el pánico, que vive fuera, sigue al alcance del lector.
@@ -19,7 +21,10 @@
     alAbrir,
     alCerrar,
     alLlamar,
+    pantalla,
 }: {
+    /** Desde qué pantalla se abre: elige la guía «de esta pantalla». Sin ella, sólo las tarjetas. */
+    pantalla?: PantallaConAyuda;
     abierta: boolean;
     telefonoCentral: string | null;
     version: string;
@@ -31,6 +36,8 @@
     const caja = useRef<HTMLDivElement>(null);
     const velo = useRef<HTMLDivElement>(null);
 
+    const guia = pantalla === undefined ? null : GUIA_POR_PANTALLA[pantalla];
+
     useDialogo(abierta, { caja, disparador: botonDeApertura, velo, alCerrar });
 
     return (
@@ -46,6 +53,19 @@
                             Ayuda
                         </h2>
 
+                        {guia !== null ? (
+                            <section aria-labelledby="ayuda-de-la-pantalla">
+                                <h3 className="tarjeta__titulo" id="ayuda-de-la-pantalla">
+                                    {guia.titulo}
+                                </h3>
+                                <ul className="guia">
+                                    {guia.pasos.map((paso) => (
+                                        <li key={paso}>{paso}</li>
+                                    ))}
+                                </ul>
+                            </section>
+                        ) : null}
+
                         <TarjetasDeAyuda />
 
                         {telefonoCentral === null || telefonoCentral === '' ? (
```

`resources/app-terreno/ui/PantallaSinTurno.tsx`:

```diff
--- a/resources/app-terreno/ui/PantallaSinTurno.tsx
+++ b/resources/app-terreno/ui/PantallaSinTurno.tsx
@@ -100,6 +100,7 @@
                 <div className="herramientas">
                     <LlamarALaCentral telefono={telefonoCentral} alLlamar={alLlamar} />
                     <Ayuda
+                        pantalla="sin-turno"
                         abierta={ayudaAbierta}
                         telefonoCentral={telefonoCentral}
                         version={version}
```

`resources/app-terreno/ui/PantallaDeTurno.tsx`:

```diff
--- a/resources/app-terreno/ui/PantallaDeTurno.tsx
+++ b/resources/app-terreno/ui/PantallaDeTurno.tsx
@@ -256,6 +256,7 @@
                 <div className="herramientas">
                     <LlamarALaCentral telefono={estado.centralTelefono} alLlamar={llamarALaCentral} />
                     <Ayuda
+                        pantalla="turno"
                         abierta={ayudaAbierta}
                         telefonoCentral={estado.centralTelefono}
                         version={version}
```

`resources/app-terreno/ui/terreno.css` (una regla nueva, con los tokens que ya usa la hoja; sin `:hover`):

```diff
--- a/resources/app-terreno/ui/terreno.css
+++ b/resources/app-terreno/ui/terreno.css
@@ -1633,6 +1633,19 @@
     color: var(--tenue);
 }
 
+/* La guía «de esta pantalla» dentro de la hoja «Ayuda»: frases cortas, una por línea. */
+.guia {
+    display: flex;
+    flex-direction: column;
+    gap: 0.375rem;
+    margin: 0.5rem 0 0;
+    padding-left: 1.25rem;
+    list-style: disc;
+    font-size: 0.95rem;
+    line-height: 1.4;
+    color: var(--tinta);
+}
+
 /*
  * El conmutador de tema, al final del contenido en «Ajustes de la pantalla»
  * (D38: en la cabecera fija le quitaba alto a todas las pantallas). Los
```

Tests de aceptación. Archivo nuevo `resources/app-terreno/ayuda.test.ts`:

```ts
// @vitest-environment node
/*
 * Los textos de ayuda del terreno (`ayuda.ts`): breves y atados al código.
 *
 * Cada etiqueta que la guía cita entre «» tiene que existir, escrita igual, en
 * algún fuente de la app. Si alguien renombra un botón y no corrige la ayuda,
 * esta prueba lo dice. (El voseo lo vigila `sin-voseo.test.ts`, que lee todos
 * los fuentes del terreno, este incluido.)
 */
import { readdirSync, readFileSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';
import { GUIA_POR_PANTALLA, TARJETAS_DE_AYUDA } from './ayuda';

const RAIZ = fileURLToPath(new URL('.', import.meta.url)); // resources/app-terreno/

function fuentes(carpeta: string): string[] {
    return readdirSync(carpeta).flatMap((nombre) => {
        const ruta = join(carpeta, nombre);

        if (statSync(ruta).isDirectory()) {
            return fuentes(ruta);
        }

        const esFuente = /\.tsx?$/.test(nombre) && !/\.test\.tsx?$/.test(nombre) && !nombre.endsWith('.d.ts') && ruta !== join(RAIZ, 'ayuda.ts');

        return esFuente ? [ruta] : [];
    });
}

const guias = Object.values(GUIA_POR_PANTALLA);
const textos = guias.flatMap((guia) => [guia.titulo, ...guia.pasos]);

describe('ayuda del terreno', () => {
    it('hay guía para la pantalla sin turno y para la del turno', () => {
        expect(Object.keys(GUIA_POR_PANTALLA).sort()).toEqual(['sin-turno', 'turno']);
    });

    it('es breve: pocas frases por pantalla y frases cortas', () => {
        for (const guia of guias) {
            expect(guia.titulo.trim()).not.toBe('');
            expect(guia.pasos.length).toBeGreaterThan(0);
            expect(guia.pasos.length).toBeLessThanOrEqual(6);

            for (const paso of guia.pasos) {
                expect(paso.length, paso).toBeLessThanOrEqual(170);
            }
        }
    });

    it('las tres tarjetas del primer turno siguen siendo tres', () => {
        expect(TARJETAS_DE_AYUDA.map((tarjeta) => tarjeta.clave)).toEqual(['panico', 'ronda', 'senal']);
    });

    it('cada etiqueta citada entre «» existe, escrita igual, en el código de la app', () => {
        const rutas = fuentes(RAIZ);
        expect(rutas.length).toBeGreaterThan(50);
        const codigo = rutas.map((ruta) => readFileSync(ruta, 'utf8')).join('\n');

        const citadas = Array.from(new Set(textos.flatMap((texto) => Array.from(texto.matchAll(/«([^»]+)»/g)).map((m) => m[1] as string))));
        expect(citadas.length).toBeGreaterThan(8);

        expect(citadas.filter((etiqueta) => !codigo.includes(etiqueta))).toEqual([]);
    });
});
```

`resources/app-terreno/ui/Ayuda.test.tsx` (un `import` y un `describe` nuevo al final; los casos existentes no cambian):

```diff
--- a/resources/app-terreno/ui/Ayuda.test.tsx
+++ b/resources/app-terreno/ui/Ayuda.test.tsx
@@ -1,6 +1,7 @@
 import { cleanup, fireEvent, render, screen } from '@testing-library/react';
 import { afterEach, describe, expect, it, vi } from 'vitest';
 import { Ayuda } from './Ayuda';
+import { GUIA_POR_PANTALLA } from '../ayuda';
 import { TARJETAS_DE_AYUDA } from './PrimeraVez';
 
 afterEach(cleanup);
@@ -134,4 +135,44 @@
             expect(enInerte(screen.getByRole('button', { name: 'Tema' }))).toBe(false);
         });
     });
+
+    describe('la guía de la pantalla desde la que se abrió', () => {
+        const props = { telefonoCentral: null, version: '1.4.0', alAbrir: vi.fn(), alCerrar: vi.fn(), alLlamar: vi.fn() };
+
+        it.each(['sin-turno', 'turno'] as const)('en «%s» muestra el título de su guía y todas sus frases, antes de las tarjetas', (pantalla) => {
+            render(<Ayuda abierta pantalla={pantalla} {...props} />);
+
+            const guia = GUIA_POR_PANTALLA[pantalla];
+            const dialogo = screen.getByRole('dialog');
+            const titulo = screen.getByRole('heading', { level: 3, name: guia.titulo });
+            const seccion = titulo.closest('section') as HTMLElement;
+
+            expect(seccion.getAttribute('aria-labelledby')).toBe(titulo.id);
+            expect(Array.from(seccion.querySelectorAll('ul > li')).map((li) => li.textContent)).toEqual([...guia.pasos]);
+            // Primero lo de ESTA pantalla, después las tres tarjetas de siempre.
+            const primeraTarjeta = screen.getByRole('heading', { level: 3, name: TARJETAS_DE_AYUDA[0]?.titulo });
+            expect(titulo.compareDocumentPosition(primeraTarjeta) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();
+            expect(dialogo.contains(seccion)).toBe(true);
+        });
+
+        it('la guía de una pantalla no trae la de la otra', () => {
+            render(<Ayuda abierta pantalla="sin-turno" {...props} />);
+
+            expect(screen.queryByRole('heading', { level: 3, name: GUIA_POR_PANTALLA.turno.titulo })).toBeNull();
+        });
+
+        it('sin `pantalla` la hoja queda como antes: sólo las tres tarjetas', () => {
+            render(<Ayuda abierta {...props} />);
+
+            expect(document.getElementById('ayuda-de-la-pantalla')).toBeNull();
+            expect(screen.getAllByRole('heading', { level: 3 })).toHaveLength(TARJETAS_DE_AYUDA.length);
+        });
+
+        it('cerrada no pinta ninguna guía: la ayuda nunca aparece sola', () => {
+            render(<Ayuda abierta={false} pantalla="turno" {...props} />);
+
+            expect(screen.queryByRole('dialog')).toBeNull();
+            expect(document.body.textContent).not.toContain(GUIA_POR_PANTALLA.turno.titulo);
+        });
+    });
 });
```

`resources/app-terreno/ui/PantallaSinTurno.test.tsx` (un caso nuevo al final):

```diff
--- a/resources/app-terreno/ui/PantallaSinTurno.test.tsx
+++ b/resources/app-terreno/ui/PantallaSinTurno.test.tsx
@@ -147,4 +147,14 @@
 
         expect(screen.getByRole('contentinfo').textContent).toBe('v1.4.0 · seguridad.municipalidadgraneros.cl');
     });
+
+    it('la ayuda de esta pantalla explica la espera del turno', () => {
+        render(<PantallaSinTurno {...props()} />);
+
+        fireEvent.click(boton('Ayuda'));
+
+        const ayuda = screen.getByRole('dialog', { name: 'Ayuda' });
+        expect(within(ayuda).getByText('Mientras esperas el turno', { selector: 'h3' })).toBeTruthy();
+        expect(ayuda.textContent).toContain('El turno lo abre la central');
+    });
 });
```

`resources/app-terreno/ui/Terreno.test.tsx` (un caso nuevo, antes de «la ayuda del turno se abre, dice la versión y se cierra»):

```diff
--- a/resources/app-terreno/ui/Terreno.test.tsx
+++ b/resources/app-terreno/ui/Terreno.test.tsx
@@ -549,6 +549,17 @@
             expect(screen.queryByText('Para empezar')).toBeNull();
         });
 
+        it('la ayuda del turno explica qué hay en la pantalla del turno', () => {
+            simulado.estado = estadoDePrueba();
+            render(<Terreno />);
+
+            fireEvent.click(boton('Ayuda'));
+            const ayuda = screen.getByRole('dialog', { name: 'Ayuda' });
+
+            expect(within(ayuda).getByText('Qué hay en esta pantalla', { selector: 'h3' })).toBeTruthy();
+            expect(ayuda.textContent).toContain('«Iniciar ronda»');
+        });
+
         it('la ayuda del turno se abre, dice la versión y se cierra', () => {
             simulado.estado = estadoDePrueba();
             render(<Terreno />);
```

Documentación (misma tarea):

- `CHANGELOG.md`, en `## [Sin publicar]` → `### Agregado`, debajo del ítem de la Tarea 1:

```markdown
- **La «Ayuda» de la app de terreno explica la pantalla en la que se abre.** Arriba de las tres tarjetas de siempre, la hoja «Ayuda» muestra «Mientras esperas el turno» (sin turno abierto) o «Qué hay en esta pantalla» (con turno): quién abre el turno, el orden de los botones del incidente, la disponibilidad, la ronda y «Todo en orden». Todo el texto de ayuda del terreno vive en un solo archivo (`resources/app-terreno/ayuda.ts`). **Al desplegar:** el texto viaja dentro de la app: llega a los teléfonos con el próximo APK. Candados: `resources/app-terreno/ayuda.test.ts`, `resources/app-terreno/ui/Ayuda.test.tsx`.
```

- `docs/manual/roles/patrullero.md`: en el párrafo que empieza con `Puedes volver a verlas cuando quieras con el botón **Ayuda**`, agregar al final del párrafo esta frase: `Arriba de las tarjetas, la ayuda explica la pantalla en la que estás: qué hacer mientras esperas el turno, o qué es cada parte de la pantalla del turno.`

Verificación:

```bash
bash "$S/verificar.sh" ayuda-en-pantalla 2 --rojo 'npx vitest run resources/app-terreno/ayuda.test.ts resources/app-terreno/ui/Ayuda.test.tsx resources/app-terreno/ui/PantallaSinTurno.test.tsx resources/app-terreno/ui/Terreno.test.tsx'
bash "$S/verificar.sh" ayuda-en-pantalla 2 'npx vitest run resources/app-terreno/ayuda.test.ts resources/app-terreno/ui/Ayuda.test.tsx resources/app-terreno/ui/PantallaSinTurno.test.tsx resources/app-terreno/ui/Terreno.test.tsx'
bash "$S/verificar.sh" ayuda-en-pantalla 2 'npx vitest run resources/app-terreno/sin-voseo.test.ts resources/app-terreno/ui/hoja.test.ts resources/app-terreno/ui/paleta.test.ts resources/app-terreno/ui/sin-guion.test.tsx resources/app-terreno/ui/sin-color-solo.test.tsx resources/app-terreno/ui/PrimeraVez.test.tsx resources/app-terreno/ui/PantallaDeTurno.test.tsx resources/app-terreno/ui/objetivos-de-demo.test.ts'
bash "$S/verificar.sh" ayuda-en-pantalla 2 'npx tsc --noEmit'
bash "$S/verificar.sh" ayuda-en-pantalla 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CruceClienteServidorTerrenoTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/ManualesReemplazadosTest.php tests/Feature/CapturasDelManualTest.php'
```

Commit: `feat(terreno): la ayuda explica la pantalla en la que se abre y su texto vive en un solo archivo`

## Tarea final

```bash
bash "$S/verificar.sh" ayuda-en-pantalla final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" ayuda-en-pantalla final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" ayuda-en-pantalla final 'npm run test:js'
bash "$S/verificar.sh" ayuda-en-pantalla final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" ayuda-en-pantalla final 'npx tsc --noEmit'
bash "$S/verificar.sh" ayuda-en-pantalla final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" ayuda-en-pantalla final './vendor/bin/pint --test'
bash "$S/verificar.sh" ayuda-en-pantalla final 'red-team-fuzzer .'
bash "$S/verificar.sh" ayuda-en-pantalla final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" ayuda-en-pantalla final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" ayuda-en-pantalla final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar consola-sala.spec.ts consola-sala-reflow.spec.ts terreno-a11y-fase4.spec.ts terreno-pantalla-chica.spec.ts terreno-texto-ampliado.spec.ts'
bash "$S/verificar.sh" ayuda-en-pantalla final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

Qué cobra cada spec de Playwright: `consola-sala.spec.ts` abre la ayuda con `?` y la cierra con `Esc`; `consola-sala-reflow.spec.ts` mide que el botón de ayuda (ahora más ancho) siga dentro de la pantalla a 390, 320 y 195 px; `terreno-a11y-fase4.spec.ts` recorre la hoja «Ayuda» del terreno (foco, fondo inerte, pánico alcanzable) con el contenido nuevo; los otros dos miden que la hoja no desborde en pantalla chica ni con el texto ampliado. Ningún spec se modifica: si alguno falla, el arreglo va en el componente, no en el spec.

## Fuera de alcance

- Ayuda en el panel Filament y cualquier cambio a su sistema de recorridos (`OnboardingTour*`, `tour.js`, `driver.js`).
- Ayuda en otras pantallas de la consola («Mi turno», «Eventos», el muro, la reproducción) y en el sitio público o la PWA del vecino.
- Renombrar el nombre accesible del botón de la sala («Ayuda de atajos de teclado») o el título del diálogo de modo que deje de contener «atajos de teclado»: obliga a cambiar selectores de Vitest y de Playwright.
- Recorridos guiados, globos sobre controles, ayuda que se abre sola o «la primera vez» en la sala.
- Cambiar las tres tarjetas «Para empezar» del terreno o cuándo se muestran.
- Un archivo de texto común a la sala y al terreno.
- Capturas nuevas para los manuales (`docs/manual/img/`) y regenerar los PDF.
- Publicar el APK con el texto nuevo: es un paso de despliegue aparte.
- Corregir el texto de ayuda con la central: lo hace César sobre los dos archivos `ayuda.ts`.

PLAN_LISTO
