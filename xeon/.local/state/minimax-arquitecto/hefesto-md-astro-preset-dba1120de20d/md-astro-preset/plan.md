# Plan md-astro-preset — el motor declarativo en el frontend Astro

Rama `feature/md-astro-preset` (base `0473ce2`, sale de `feature/md-preset`), worktree
`/home/cesar/ai-worktrees/hefesto-md-astro-preset`. Entidad: Hefesto.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del worktree.

Objetivo: cuando un proyecto tiene **los dos** presets (`astro-react` y `motor-declarativo`), su frontend Astro
renderiza formularios, tablas y flujos desde `schemas/modulos/*.ui.schema.json` sin escribir un componente por
pantalla. Sin el motor, `astro-react` queda exactamente igual. Sin `astro-react`, el motor no crea nada de Astro.

**Preparación (no es una tarea, no se commitea).** El worktree no tiene `vendor/`. Antes de la Tarea 1:

```bash
[ -d vendor ] || cp -a /home/cesar/ai-worktrees/hefesto-md-preset/vendor vendor
```

Es una COPIA real (mismo `composer.lock`, comprobado con `cmp`); `vendor/` está en `.gitignore`. **Nunca un enlace
simbólico**: el arquitecto rechaza enlaces que salen del repo.

## Diagnóstico

Leído en el worktree y comprobado en un prototipo desechable fuera del repo (27-nov), sin suposiciones:

1. **El frontend se aplica antes que los opcionales, y `operaciones()` se pide antes de que exista el destino.**
   `generador/Generacion/Planificador.php:25-31` arma el orden `preset base → paquete-compartido → frontend →
   opcionales`, y en `:33-38` llama a `operaciones($proyecto)` de TODOS los presets antes de ejecutar ninguno. Las
   operaciones tienen que ser puras (`tests/Generador/Nucleo/ContratosDePresetsTest.php:88-100`). Además `scaffold add`
   sólo acepta opcionales (`generador/Consola/ComandoAdd.php:67`): el frontend se elige al generar y ya está en disco
   cuando llega un `add` (`ComandoAdd.php:80`).
   **Decisión: la lógica vive en `motor-declarativo`**, como una operación más que decide AL APLICAR mirando si existe
   `frontend-astro/package.json`. No puede vivir en `astro-react` («si existe `schemas/modulos`»): cuando `astro-react`
   corre, ni `rust-wasm` ni `motor-declarativo` corrieron todavía, así que `schemas/modulos` nunca existe; y en un
   `add motor-declarativo` posterior `astro-react` no vuelve a correr. No se declara `requiere: ["astro-react"]`: el
   motor sirve igual a un proyecto Livewire o Inertia. No hay incompatibilidad que declarar.
2. **El patrón para «decidir al aplicar» ya existe: un aplicador envuelto.** `presets/astro-react/Preset.php:20-27`
   y `presets/motor-declarativo/Preset.php:81-92` usan `EjecutarHerramienta` con una clausura `comprobar`. La ficha del
   motor ya declara `"idempotente": false` por envolver una herramienta (`ContratosDePresetsTest.php:102-117`).
3. **Ninguno de los dos paquetes versiona su `dist/`.** `packages/hefesto-astro-ui/package.json:7-8` exporta
   `./dist/index.js` y publica sólo `dist`; el preset lo copia SIN `dist` (`presets/motor-declarativo/Preset.php:60-62`).
   `core-rs/npm/validator-wasm` llega con `rust-wasm` sin `dist`
   (`presets/rust-wasm/Preset.php:22-26`) y se construye con `scripts/build.sh` (cargo wasm32 + wasm-bindgen 0.2.130,
   `--target web`). Los dos se construyen en el proyecto, antes de instalar el frontend.
4. **No hay mecanismo previo para paquetes npm locales** (`git grep '"file:'` y `workspaces` no dan nada fuera de los
   locks). Se usan dependencias `file:` con `install-links=true` en `frontend-astro/.npmrc`: npm COPIA el paquete
   (sólo sus `files`) a `node_modules` en vez de enlazarlo. Con el enlace por defecto fallan dos cosas, comprobadas:
   React se resuelve dos veces (el paquete trae `react` en `devDependencies`), y la entrada `link` del lock no lleva
   `license`, que `check-licenses.mjs` exige.
5. **Licencias.** `presets/astro-react/archivos/frontend-astro/scripts/check-licenses.mjs:12-15` falla si una entrada
   `node_modules/*` del lock no trae `license`, ANTES de mirar `overrides` (`:18`); y `UNLICENSED` no está en
   `third-party-licenses.json`. `packages/hefesto-astro-ui/package.json` no declara licencia. Hace falta: `license` en
   ese paquete, `license` en las dos entradas del lock y los dos paquetes en `overrides`.
6. **Presupuesto.** `scripts/check-performance-budget.mjs:29` y `:31-32` suman todo `dist/`. El validador pesa
   953 941 bytes (`core-rs/npm/validator-wasm/README.md:41`) y supera `maxSingleAssetBytes` (512 000) y
   `maxTotalBytes` (716 800) de `performance-budget.json`. Medido con los tres módulos de ejemplo: total 1 299 459,
   JavaScript 250 334 (límite 307 200, no cambia), CSS 18 749, HTML 76 435 (límite 102 400, sin margen). Se suben
   `maxSingleAssetBytes` a 1 048 576, `maxTotalBytes` a 1 765 376 (716 800 + 1 048 576) y `maxDocumentBytes` a 204 800.
7. **Accesibilidad estática.** `scripts/validate-a11y.mjs:30-38` exige por documento `lang`, `title`, descripción,
   exactamente un `h1`, enlace de salto y `main#contenido-principal`. `src/layouts/BaseLayout.astro:14-36` da todo
   menos el `h1`: lo pone la página. Los componentes del paquete sólo emiten `h2`
   (`packages/hefesto-astro-ui/src/HefestoFlow.tsx:231`, `errors.tsx:49`).
8. **CSP.** El preset no define CSP ni nonce (no hay `nonce`, `Content-Security-Policy` ni `_headers` en
   `presets/astro-react/`), y el sitio es estático: no existe nonce por petición. Los componentes sólo emiten
   `<style nonce>` si reciben `cspNonce` (`HefestoForm.tsx:97`, `HefestoFlow.tsx:226`). Decisión: la isla NO pasa
   `cspNonce`, y los archivos nuevos no usan `style=`, `<style>`, `<script>` ni `set:html`. El foco visible y
   `prefers-reduced-motion` ya los da `src/styles/design-system.css:17-32`. Queda documentado que una CSP futura
   necesita `'wasm-unsafe-eval'`.
9. **A dónde se envía.** `HefestoFlow` envía a `flow.submitEndpoint` del manifiesto pasando por `safeRelativePath`
   (`HefestoFlow.tsx:181`); `HefestoForm` recibe `endpoint` por prop y también lo filtra (`HefestoForm.tsx:65`). Un
   manifiesto sin `flow` no declara destino (`manifest.ts:20-26`). Decisión: la página de ejemplo no inventa ninguno:
   con `flow` monta el flujo, sin `flow` monta la tabla; la isla acepta `endpoint` opcional para montar un formulario.
10. **El validador.** El cargador por defecto usa `import(/* @vite-ignore */ …)` (`validator.ts:13-16`): Vite no lo
    empaqueta. La isla pasa su propio cargador con import literal. El tipo `ValidatorWasmModule.default`
    (`validator.ts:5-8`, `(input?: unknown) => …`) no acepta el `init` que declara wasm-bindgen: el cargador devuelve
    un objeto envoltorio (comprobado con `tsc`), sin `as unknown as`.
11. **Tipos.** `npm run check` es `tsc --noEmit` (`frontend-astro/package.json:10`) y el `tsconfig.json` no carga
    `astro/client`: `import.meta.glob` no tipa. Los manifiestos se leen con `node:fs` desde
    `process.cwd()/../schemas/modulos` (`astro build` corre dentro de `frontend-astro/`).
12. **Tailwind.** `design-system.css:1` importa Tailwind, que no mira `node_modules`: las clases del paquete no se
    generan. Se agrega una hoja propia (`motor.css`) con `@import "tailwindcss" source(none)` y un `@source` al `dist`
    del paquete; así no se parcha ningún archivo de `astro-react`.
13. **Ida y vuelta de JSON.** `package.json`, `package-lock.json` y `performance-budget.json` del preset quedan byte a
    byte iguales al pasar por `json_decode` (a objetos) + `json_encode(JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES |
    JSON_UNESCAPED_UNICODE)."\n"`, el formato de `generador/Operaciones/ArchivoJson.php:36-39`.
    `third-party-licenses.json` cambia de formato (arreglos en una línea → uno por línea): aceptado.
14. **Tests que hoy enumeran las operaciones del motor** y hay que actualizar:
    `tests/Generador/PresetMotorDeclarativoTest.php:133` (versión), `:138-139` (ficha), `:148-161` (lista de
    operaciones), `:236-237` (herramientas del resumen), `:365` (`end($operaciones)`) y `:433` (versión en la meta).
15. **Fuera de este plan, pero roto a sabiendas:** `.github/workflows/astro-cloudflare-pages.yml:50` hace `npm ci` y
    `:61`/`:78` compilan sin Rust ni `motor:preparar`. En un proyecto con los dos presets ese workflow falla hasta
    que otro carril lo cablee. Se documenta en la sección de `CLAUDE.md`.

**Comprobado en el prototipo:** `npm run motor:preparar`, `npm ci` y `npm run validate:frontend` (api:check, contrato,
design system, `tsc`, `astro build`, perfil, a11y, licencias y presupuesto) en verde; `astro build` genera
`/motor/ficha_comercio/`, `/motor/onboarding_hogar/` y `/motor/remate_cierre/`; en navegador, la isla del flujo carga
el Wasm y valida («Este campo es obligatorio.»); el lock que escribe la herramienta coincide con el que regenera
`npm install --package-lock-only`; PHPStan nivel 8 completo, Pint y `red-team-fuzzer` sin hallazgos.

## Patrones de diseño (Refactoring Guru)

**No.** La solución es una operación más del preset, con el mismo envoltorio que ya usan `astro-react` y el propio
motor (`EjecutarHerramienta` + `comprobar`), y un aplicador procedural de ~200 líneas sin variantes ni jerarquías que
un patrón ordene. Introducir una abstracción nueva (por ejemplo una operación condicional genérica) para un solo caso
sería complejidad sin uso.

## Tarea 1: Archivos de la integración y licencia de `@hefesto/astro-ui`

**Crear** (contenido EXACTO, incluidos los comentarios; los tests comparan cadenas):

`presets/motor-declarativo/astro/frontend-astro/.npmrc`

```ini
# @hefesto/astro-ui y @hefesto/validator-wasm son dependencias «file:». Con install-links npm las
# COPIA a node_modules (sólo su dist/) en vez de enlazarlas: así React se resuelve una sola vez,
# desde este frontend. Por eso `npm run motor:preparar` va ANTES de `npm ci`.
install-links=true
```

`presets/motor-declarativo/astro/frontend-astro/src/lib/motor-manifiestos.ts`

```ts
import { readdir, readFile } from 'node:fs/promises';
import path from 'node:path';
import process from 'node:process';
import { loadManifest, type LoadedManifest } from '@hefesto/astro-ui';

/** Los manifiestos compilados viven en la raíz del proyecto; `astro build` corre dentro de frontend-astro/. */
export const DIRECTORIO_DE_MODULOS = path.resolve(process.cwd(), '..', 'schemas', 'modulos');

const SUFIJO = '.ui.schema.json';
const SLUG = /^[a-z][a-z0-9_]*$/;

export interface ModuloDelMotor {
    modulo: string;
    titulo: string;
    cargado: LoadedManifest;
}

/** `remate_cierre.ui.schema.json` → `remate_cierre`; cualquier otro nombre → null. */
export function moduloDesdeArchivo(archivo: string): string | null {
    if (!archivo.endsWith(SUFIJO)) return null;
    const modulo = archivo.slice(0, -SUFIJO.length);
    return SLUG.test(modulo) ? modulo : null;
}

/** `remate_cierre` → «Remate cierre». */
export function tituloDeModulo(modulo: string): string {
    const texto = modulo.replace(/_/g, ' ');
    return texto.charAt(0).toUpperCase() + texto.slice(1);
}

/**
 * Lee y verifica cada manifiesto en tiempo de compilación. `loadManifest` comprueba el candado
 * `schema_sha256` antes de parsear: un manifiesto editado a mano detiene `astro build`.
 */
export async function manifiestosDelMotor(directorio: string = DIRECTORIO_DE_MODULOS): Promise<ModuloDelMotor[]> {
    const modulos: ModuloDelMotor[] = [];
    for (const archivo of (await readdir(directorio)).sort()) {
        const modulo = moduloDesdeArchivo(archivo);
        if (modulo === null) continue;
        const cargado = await loadManifest(await readFile(path.join(directorio, archivo), 'utf8'));
        modulos.push({ modulo, titulo: tituloDeModulo(modulo), cargado });
    }
    return modulos;
}
```

`presets/motor-declarativo/astro/frontend-astro/src/components/react/MotorModulo.tsx`

```tsx
import { useEffect, useMemo, useState, type ReactElement } from 'react';
import {
    HefestoFlow,
    HefestoForm,
    HefestoTable,
    createWasmValidator,
    type LoadedManifest,
    type Manifest,
    type Validator,
    type ValidatorWasmModule,
} from '@hefesto/astro-ui';

export interface MotorModuloProps {
    /** Texto exacto del manifiesto, ya verificado en compilación por `loadManifest`. */
    texto: string;
    titulo: string;
    /**
     * Sólo para manifiestos sin `flow`: ruta relativa al propio origen a la que envía el formulario.
     * Sin ella se muestra la tabla. Un manifiesto con `flow` envía siempre a su `flow.submitEndpoint`.
     */
    endpoint?: string;
    /** Filas de la tabla; el servidor ya las proyectó sin los campos `encrypt`. */
    filas?: Array<Record<string, unknown>>;
}

type Estado = { fase: 'cargando' } | { fase: 'listo'; validator: Validator } | { fase: 'error' };

/** Import literal: Vite empaqueta el JS y el .wasm del validador junto a la isla. */
async function cargarValidador(): Promise<ValidatorWasmModule> {
    const modulo = await import('@hefesto/validator-wasm');
    return { validatePayload: modulo.validatePayload, default: () => modulo.default() };
}

export default function MotorModulo({ texto, titulo, endpoint, filas }: MotorModuloProps): ReactElement {
    const schema = useMemo<LoadedManifest>(() => ({ manifest: JSON.parse(texto) as Manifest, text: texto }), [texto]);
    const conFlujo = schema.manifest.flow !== null;
    const conFormulario = conFlujo || endpoint !== undefined;
    const [estado, setEstado] = useState<Estado>({ fase: 'cargando' });

    useEffect(() => {
        if (!conFormulario) return;
        let vigente = true;
        createWasmValidator(cargarValidador)
            .then((validator) => {
                if (vigente) setEstado({ fase: 'listo', validator });
            })
            .catch(() => {
                if (vigente) setEstado({ fase: 'error' });
            });
        return () => {
            vigente = false;
        };
    }, [conFormulario]);

    if (!conFormulario) {
        return <HefestoTable schema={schema} rows={filas ?? []} caption={titulo} />;
    }
    if (estado.fase === 'error') {
        return <p role="alert">No se pudo cargar el validador del formulario. Recarga la página para intentarlo de nuevo.</p>;
    }
    if (estado.fase === 'cargando') {
        return (
            <p role="status" className="min-h-64">
                Cargando formulario…
            </p>
        );
    }
    if (conFlujo) {
        return <HefestoFlow schema={schema} validator={estado.validator} />;
    }
    return <HefestoForm schema={schema} mode="create" validator={estado.validator} endpoint={endpoint ?? ''} />;
}
```

`presets/motor-declarativo/astro/frontend-astro/src/styles/motor.css`

```css
/* Utilidades de Tailwind que usan los componentes de @hefesto/astro-ui. Tailwind no mira
   node_modules: sin este @source el formulario se compila sin sus clases. source(none) evita
   volver a generar las utilidades del resto del sitio, que ya salen de design-system.css. */
@import "tailwindcss" source(none);
@source "../../node_modules/@hefesto/astro-ui/dist";
```

`presets/motor-declarativo/astro/frontend-astro/src/pages/motor/[modulo].astro`

```astro
---
import BaseLayout from '../../layouts/BaseLayout.astro';
import MotorModulo from '../../components/react/MotorModulo';
import { manifiestosDelMotor } from '../../lib/motor-manifiestos';
import '../../styles/motor.css';

export async function getStaticPaths() {
    return (await manifiestosDelMotor()).map(({ modulo, titulo, cargado }) => ({
        params: { modulo },
        props: { titulo, texto: cargado.text, conFlujo: cargado.manifest.flow !== null },
    }));
}

interface Props {
    titulo: string;
    texto: string;
    conFlujo: boolean;
}

const { titulo, texto, conFlujo } = Astro.props;
---

<BaseLayout
    title={`${titulo} — Portal Institucional`}
    description={`${conFlujo ? 'Formulario' : 'Listado'} de ${titulo} generado desde su manifiesto declarativo.`}
>
    <nav aria-label="Migas de pan" class="mb-4 text-sm">
        <a href="/">Inicio</a>
        <span aria-hidden="true"> / </span>
        <span aria-current="page">{titulo}</span>
    </nav>

    <section class="hf-card">
        <span class="hf-badge">Motor declarativo</span>
        <h1 class="mt-2 mb-4 text-2xl font-bold">{titulo}</h1>
        <MotorModulo client:visible texto={texto} titulo={titulo} />
    </section>
</BaseLayout>
```

`presets/motor-declarativo/CLAUDE-motor-astro.md` (empieza con una línea en blanco, como `presets/astro-react/CLAUDE-astro.md`):

```markdown

## Motor declarativo en el frontend Astro

Este proyecto tiene `--frontend=astro-react` y el opcional `motor-declarativo`: el sitio renderiza formularios, tablas y flujos desde `schemas/modulos/*.ui.schema.json` sin escribir un componente por pantalla.

- **Ruta**: `frontend-astro/src/pages/motor/[modulo].astro` genera `/motor/<modulo>/` por cada manifiesto (`remate_cierre.ui.schema.json` → `/motor/remate_cierre/`). `src/lib/motor-manifiestos.ts` los lee en compilación y `loadManifest` verifica el candado `schema_sha256`: un manifiesto editado a mano detiene `astro build`. Un recurso de Filament con slug `motor` chocaría con esta ruta: no lo uses.
- **Isla**: `src/components/react/MotorModulo.tsx`, hidratada con `client:visible`. Manifiesto con `flow` → `<HefestoFlow />`, que envía sólo a `flow.submitEndpoint`. Sin `flow` → `<HefestoTable />` (pásale `filas`), o `<HefestoForm />` si le das `endpoint`. Toda ruta de envío pasa por `safeRelativePath`: relativa al propio origen o no se envía.
- **Dependencias**: `@hefesto/astro-ui` (`file:../packages/hefesto-astro-ui`) y `@hefesto/validator-wasm` (`file:../core-rs/npm/validator-wasm`), copiadas por `install-links=true` (`frontend-astro/.npmrc`). Ninguna versiona su `dist/`: corre `npm run motor:preparar` dentro de `frontend-astro/` **antes** de `npm ci`, y de nuevo (más `npm ci`) cada vez que cambie un paquete. Exige Rust con `wasm32-unknown-unknown` y `wasm-bindgen-cli` 0.2.130.
- **CI**: `.github/workflows/astro-cloudflare-pages.yml` todavía no corre `motor:preparar`; hasta que lo haga, su `astro build` falla por no encontrar `dist/`.
- **Envío desde el sitio público**: la isla hace `fetch` a una ruta relativa, o sea al origen de Cloudflare Pages. El backend sólo publica `/api/v1/*` por el túnel para el compilador: hace falta un proxy del mismo origen (Pages Function o regla de ruta) antes de recibir datos reales.
- **CSP**: el sitio es estático y no hay nonce por petición, así que la isla no pasa `cspNonce` y los archivos del motor no usan `style=` ni `<script>`/`<style>` en línea. Si activas una CSP, `script-src` necesita `'wasm-unsafe-eval'` para el validador. El foco visible y `prefers-reduced-motion` los da `design-system.css`.
- **Presupuesto**: el validador pesa 953 941 bytes (329 737 con gzip) y sólo se descarga cuando la isla de un formulario entra en pantalla. Por eso `performance-budget.json` sube `maxSingleAssetBytes` a 1 048 576, `maxTotalBytes` a 1 765 376 y `maxDocumentBytes` a 204 800; el presupuesto de JavaScript no cambia.
- **Licencias**: los dos paquetes son código propio (`UNLICENSED`) y están en `overrides` de `third-party-licenses.json`.
- **Datos personales**: `<HefestoTable />` no muestra campos `encrypt` y `<HefestoFlow />` no guarda en `sessionStorage` campos `pii` ni `encrypt`; aun así el servidor proyecta las filas antes de enviarlas (Ley 21.719).
```

**Modificar:**

- `packages/hefesto-astro-ui/package.json`: agregar la línea `  "license": "UNLICENSED",` inmediatamente después de
  `  "private": true,`. Nada más.
- `packages/hefesto-astro-ui/package-lock.json`: en la entrada `packages[""]`, agregar `      "license": "UNLICENSED",`
  inmediatamente después de su `      "version": "0.1.0",`. A mano, sin correr npm. Nada más.

En `presets/motor-declarativo/astro/` no va ningún otro archivo (ni `.gitkeep` ni README).

**Test (escribirlo primero):** `tests/Generador/ArchivosDelMotorEnAstroTest.php`

```php
<?php

declare(strict_types=1);

/**
 * Lo que el preset motor-declarativo suma a frontend-astro/ cuando el proyecto también tiene
 * astro-react vive en presets/motor-declarativo/astro/, con la forma del proyecto. Acá se
 * fija su contrato estático: la ruta, la isla, de dónde salen los manifiestos, a dónde se
 * envía y qué no puede aparecer (estilos o scripts en línea, HTML crudo, URL absolutas).
 */
function archivoDelMotorEnAstro(string $relativo): string
{
    $ruta = base_path('presets/motor-declarativo/astro/frontend-astro/'.$relativo);
    expect(is_file($ruta))->toBeTrue("falta presets/motor-declarativo/astro/frontend-astro/{$relativo}");

    return (string) file_get_contents($ruta);
}

it('la integración trae exactamente sus cinco archivos y ninguno pisa uno de astro-react', function (): void {
    $raiz = base_path('presets/motor-declarativo/astro');
    $archivos = [];
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));
    foreach ($iterador as $archivo) {
        $archivos[] = substr($archivo->getPathname(), strlen($raiz) + 1);
    }
    sort($archivos);

    expect($archivos)->toBe([
        'frontend-astro/.npmrc',
        'frontend-astro/src/components/react/MotorModulo.tsx',
        'frontend-astro/src/lib/motor-manifiestos.ts',
        'frontend-astro/src/pages/motor/[modulo].astro',
        'frontend-astro/src/styles/motor.css',
    ]);
    foreach ($archivos as $relativo) {
        expect(file_exists(base_path('presets/astro-react/archivos/'.$relativo)))->toBeFalse("{$relativo} ya existe en astro-react: el motor lo pisaría");
    }
});

it('la página genera una ruta por manifiesto, hidrata la isla con client:visible y no trae nada en línea', function (): void {
    $pagina = archivoDelMotorEnAstro('src/pages/motor/[modulo].astro');

    expect($pagina)->toContain('export async function getStaticPaths()')
        ->and($pagina)->toContain('await manifiestosDelMotor()')
        ->and($pagina)->toContain("import BaseLayout from '../../layouts/BaseLayout.astro';")
        ->and($pagina)->toContain("import '../../styles/motor.css';")
        ->and($pagina)->toContain('<MotorModulo client:visible texto={texto} titulo={titulo} />')
        ->and($pagina)->toContain('description={')
        ->and($pagina)->toContain('<nav aria-label="Migas de pan"')
        ->and(substr_count($pagina, '<h1'))->toBe(1);

    // CSP: el sitio es estático y no hay nonce por petición; nada en línea ni HTML crudo.
    foreach (['style=', '<style', '<script', 'set:html', 'client:load', 'client:only', 'cspNonce', 'http://', 'https://'] as $prohibido) {
        expect(str_contains($pagina, $prohibido))->toBeFalse("la página del motor contiene «{$prohibido}»");
    }
});

it('los manifiestos se leen de schemas/modulos y siempre pasan por loadManifest', function (): void {
    $lib = archivoDelMotorEnAstro('src/lib/motor-manifiestos.ts');

    expect($lib)->toContain("import { loadManifest, type LoadedManifest } from '@hefesto/astro-ui';")
        ->and($lib)->toContain("path.resolve(process.cwd(), '..', 'schemas', 'modulos')")
        ->and($lib)->toContain("const SUFIJO = '.ui.schema.json';")
        ->and($lib)->toContain('const SLUG = /^[a-z][a-z0-9_]*$/;')
        ->and($lib)->toContain('await loadManifest(await readFile(path.join(directorio, archivo), \'utf8\'))')
        ->and($lib)->toContain('export async function manifiestosDelMotor(')
        // El candado se verifica sobre el texto exacto: nadie parsea por su cuenta ni lo trae de la red.
        ->and(str_contains($lib, 'JSON.parse'))->toBeFalse()
        ->and(str_contains($lib, 'fetch('))->toBeFalse();
});

it('la isla elige flujo, formulario o tabla, carga el validador Wasm y nunca decide el destino del flujo', function (): void {
    $isla = archivoDelMotorEnAstro('src/components/react/MotorModulo.tsx');

    expect($isla)->toContain("await import('@hefesto/validator-wasm')")
        ->and($isla)->toContain('createWasmValidator(cargarValidador)')
        // El flujo envía a flow.submitEndpoint del manifiesto: la isla no le pasa ningún destino.
        ->and($isla)->toContain('<HefestoFlow schema={schema} validator={estado.validator} />')
        ->and($isla)->toContain('<HefestoForm schema={schema} mode="create" validator={estado.validator} endpoint={endpoint ?? \'\'} />')
        ->and($isla)->toContain('<HefestoTable schema={schema} rows={filas ?? []} caption={titulo} />')
        ->and($isla)->toContain('<p role="alert">')
        ->and($isla)->toContain('<p role="status"')
        ->and($isla)->toContain('export default function MotorModulo(');

    foreach (['style=', 'dangerouslySetInnerHTML', 'fetch(', 'cspNonce', 'http://', 'https://', ' as unknown as ', 'localStorage', 'sessionStorage'] as $prohibido) {
        expect(str_contains($isla, $prohibido))->toBeFalse("la isla del motor contiene «{$prohibido}»");
    }
});

it('la hoja del motor sólo genera las utilidades del paquete y npm copia los paquetes locales', function (): void {
    $css = archivoDelMotorEnAstro('src/styles/motor.css');
    $npmrc = archivoDelMotorEnAstro('.npmrc');

    expect($css)->toContain('@import "tailwindcss" source(none);')
        ->and($css)->toContain('@source "../../node_modules/@hefesto/astro-ui/dist";')
        ->and(preg_match('/^install-links=true$/m', $npmrc))->toBe(1)
        // Un .npmrc versionado nunca lleva credenciales ni otro registro.
        ->and(preg_match('/_auth|token|registry/i', $npmrc))->toBe(0);
});

it('la sección de CLAUDE.md dice lo que el proyecto tiene que saber', function (): void {
    $seccion = (string) file_get_contents(base_path('presets/motor-declarativo/CLAUDE-motor-astro.md'));

    expect(str_starts_with($seccion, "\n## Motor declarativo en el frontend Astro\n"))->toBeTrue();
    foreach (['npm run motor:preparar', 'install-links=true', 'safeRelativePath', "'wasm-unsafe-eval'", 'schema_sha256', 'client:visible', 'astro-cloudflare-pages.yml', 'performance-budget.json', 'third-party-licenses.json', 'Ley 21.719'] as $esperado) {
        expect(str_contains($seccion, $esperado))->toBeTrue("la sección de CLAUDE.md no menciona {$esperado}");
    }
});

it('@hefesto/astro-ui declara su licencia: sin ella el lock del frontend no pasa check-licenses', function (): void {
    $package = json_decode((string) file_get_contents(base_path('packages/hefesto-astro-ui/package.json')), true, 512, JSON_THROW_ON_ERROR);
    $lock = json_decode((string) file_get_contents(base_path('packages/hefesto-astro-ui/package-lock.json')), true, 512, JSON_THROW_ON_ERROR);
    $validador = json_decode((string) file_get_contents(base_path('core-rs/npm/validator-wasm/package.json')), true, 512, JSON_THROW_ON_ERROR);

    expect($package['license'] ?? null)->toBe('UNLICENSED')
        ->and($lock['packages']['']['license'] ?? null)->toBe('UNLICENSED')
        ->and($package['private'])->toBeTrue()
        ->and($validador['license'])->toBe('UNLICENSED')
        // La herramienta escribe el lock a mano: sólo puede hacerlo si no arrastran dependencias propias.
        ->and($package['dependencies'] ?? [])->toBe([])
        ->and($validador['dependencies'] ?? [])->toBe([]);
});
```

**Verificación:**

```bash
bash $S/verificar.sh md-astro-preset 1 --rojo 'vendor/bin/pest tests/Generador/ArchivosDelMotorEnAstroTest.php'
# con sólo el test escrito: 7 fallan → verificar.sh sale 0
bash $S/verificar.sh md-astro-preset 1 'vendor/bin/pest tests/Generador/ArchivosDelMotorEnAstroTest.php'
# esperado: Tests: 7 passed
```

**Criterios:** los 7 casos en verde; `git status` muestra sólo los 6 archivos nuevos, el test y los dos archivos de
`packages/hefesto-astro-ui`; nada bajo `presets/astro-react/` cambia. Commit local:
`git commit --only -- presets/motor-declarativo/astro presets/motor-declarativo/CLAUDE-motor-astro.md packages/hefesto-astro-ui/package.json packages/hefesto-astro-ui/package-lock.json tests/Generador/ArchivosDelMotorEnAstroTest.php`.

## Tarea 2: `tools/aplicar-motor-en-astro.php`

**Crear** `tools/aplicar-motor-en-astro.php`: PHP suelto, `declare(strict_types=1)`, sin `vendor/autoload.php`, sin
ejecutar ningún proceso (ni `Process`, ni `exec`/`proc_open`/`shell_exec`/`system`/`passthru`/`popen`) y sin red. Lo
analiza PHPStan nivel 8 (`phpstan.neon` incluye `tools`). Seguir la forma de `tools/aplicar-frontend-astro-react.php`
y `tools/sincronizar-lock-composer.php` (función `morir(string): never` que escribe a STDERR y sale con 1).

Uso: `php tools/aplicar-motor-en-astro.php <proyecto>`. Constantes (valores exactos):

```php
const USO = 'Uso: php tools/aplicar-motor-en-astro.php <proyecto>';

const ENCABEZADO_DE_CLAUDE = '## Motor declarativo en el frontend Astro';

const PREPARAR = 'npm --prefix ../packages/hefesto-astro-ui ci --no-audit --no-fund && npm --prefix ../packages/hefesto-astro-ui run build && npm --prefix ../core-rs/npm/validator-wasm run build';

/** Paquete npm => carpeta del proyecto, relativa a frontend-astro/. */
const PAQUETES = [
    '@hefesto/astro-ui' => '../packages/hefesto-astro-ui',
    '@hefesto/validator-wasm' => '../core-rs/npm/validator-wasm',
];

/** Mínimos del presupuesto con el validador Wasm (953 941 bytes) dentro de dist/. */
const PRESUPUESTO = [
    'maxSingleAssetBytes' => 1048576,
    'maxTotalBytes' => 1765376,
    'maxDocumentBytes' => 204800,
];
```

Comportamiento, en este orden (el orden es parte del contrato: **todo se valida antes de escribir**):

1. `$argc !== 2`, argumento vacío o que no es un directorio → `morir(USO)`.
2. Si no existe `__DIR__.'/../presets/motor-declarativo/astro'` → `morir` nombrando esa ruta.
3. Si `realpath($dest) === realpath(__DIR__.'/..')` o existe `$dest/presets/motor-declarativo` →
   `morir('El destino es el propio scaffold: esta herramienta se aplica a un proyecto GENERADO.')`.
4. Si no existe `$dest/frontend-astro/package.json` → imprimir por STDOUT
   `   frontend-astro/ no existe: el proyecto no usa astro-react y no hay nada que conectar.` y `exit(0)` **sin tocar
   nada**.
5. Requisitos, cada uno con quién lo trae; si falta uno,
   `morir("Falta {$relativo} ({$quien}): no puedo conectar el motor declarativo con frontend-astro/.")`:
   `packages/hefesto-astro-ui/package.json` → `lo copia el preset motor-declarativo`;
   `core-rs/npm/validator-wasm/package.json` → `lo copia el preset rust-wasm`;
   `frontend-astro/package-lock.json`, `frontend-astro/performance-budget.json` y
   `frontend-astro/third-party-licenses.json` → `lo copia el preset astro-react`.
   Y si no existe el directorio `schemas/modulos` → `morir` nombrando `schemas/modulos` y `motor-declarativo`.
6. Leer y validar el `package.json` de cada paquete de `PAQUETES` (objeto JSON; `name` igual a la clave; `version`
   cadena; si no → `morir("{$carpeta}/package.json no es el paquete {$nombre} con su versión.")`). Si declara
   `dependencies` u `optionalDependencies` no vacíos →
   `morir("{$nombre} declara {$propias}: su lock ya no se puede escribir a mano. Dentro de frontend-astro/: npm install --package-lock-only --ignore-scripts")`.
   Leer también acá los cuatro JSON del frontend (`package.json`, `package-lock.json`, `third-party-licenses.json`,
   `performance-budget.json`): JSON inválido o que no es objeto → `morir`.
7. Copiar el árbol `presets/motor-declarativo/astro/` sobre `$dest` (crea carpetas, SIEMPRE sobrescribe; incluye el
   archivo oculto `.npmrc`: iterar con `FilesystemIterator::SKIP_DOTS`, que sólo salta `.` y `..`).
8. `frontend-astro/package.json`: `dependencies[<paquete>] = 'file:'.<carpeta>` para los dos, y
   `scripts['motor:preparar'] = PREPARAR`. Una clave nueva va al final de su sección; nada se reordena.
9. `frontend-astro/package-lock.json`: `packages[""].dependencies[<paquete>] = 'file:'.<carpeta>` y una entrada
   `packages["node_modules/<paquete>"]` con las claves **en este orden**: `version` (del `package.json` del paquete),
   `resolved` (`'file:'.<carpeta>`), `license` (la del paquete si es cadena; si no, `'UNLICENSED'`), y después `engines`
   y `peerDependencies`, cada una sólo si el paquete la declara como objeto. Es lo que npm escribe para una dependencia
   `file:` con install-links.
10. `frontend-astro/third-party-licenses.json`: `overrides[<paquete>] = 'Código propio de Hefesto ('.substr($carpeta, 3).').'`
    (o sea `packages/hefesto-astro-ui` y `core-rs/npm/validator-wasm`).
11. `frontend-astro/performance-budget.json`: para cada clave de `PRESUPUESTO`, `max(valor actual, mínimo)` si el
    actual es entero; si falta o no es entero, el mínimo. Nunca baja un valor.
12. `CLAUDE.md` del proyecto: si no contiene `ENCABEZADO_DE_CLAUDE`, `rtrim($claude)."\n".` el contenido de
    `presets/motor-declarativo/CLAUDE-motor-astro.md`. Si ya lo contiene, no se toca.
13. Tres líneas de reporte por STDOUT (cuántos archivos copió, los dos paquetes, y que antes de `npm ci` va
    `npm run motor:preparar`) y `exit(0)`.

Todos los JSON se decodifican a OBJETOS (`json_decode($texto, false, 512, JSON_THROW_ON_ERROR)`, nunca a arreglos: un
`{}` vacío tiene que seguir siendo `{}`) y se escriben con
`json_encode($datos, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)."\n"`.
La clave `""` de `packages` se accede como propiedad `->{''}`. Aplicarla dos veces deja los mismos bytes.

**Test (escribirlo primero):** `tests/Generador/AplicarMotorEnAstroTest.php`

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Finder\Finder;
use Symfony\Component\Process\Process;

/**
 * tools/aplicar-motor-en-astro.php conecta el motor declarativo con frontend-astro/ sólo si el
 * proyecto tiene ese frontend. Se prueba sobre un proyecto mínimo: el frontend lo deja el
 * aplicador real de astro-react y del motor sólo hace falta lo que la herramienta lee (los
 * package.json de los dos paquetes y schemas/modulos).
 */
const PREFIJO_MOTOR_ASTRO = 'motor-en-astro-';

const ARCHIVOS_DEL_MOTOR_EN_ASTRO = [
    'frontend-astro/.npmrc',
    'frontend-astro/src/components/react/MotorModulo.tsx',
    'frontend-astro/src/lib/motor-manifiestos.ts',
    'frontend-astro/src/pages/motor/[modulo].astro',
    'frontend-astro/src/styles/motor.css',
];

const PREPARAR_EL_MOTOR = 'npm --prefix ../packages/hefesto-astro-ui ci --no-audit --no-fund && npm --prefix ../packages/hefesto-astro-ui run build && npm --prefix ../core-rs/npm/validator-wasm run build';

function proyectoMinimoParaMotorEnAstro(bool $conFrontend, bool $conPaquetes): string
{
    $destino = sys_get_temp_dir().'/'.PREFIJO_MOTOR_ASTRO.bin2hex(random_bytes(4));
    mkdir($destino, 0o755, true);
    touch($destino.'/artisan');
    copy(base_path('CLAUDE.md'), $destino.'/CLAUDE.md');
    copy(base_path('.env.example'), $destino.'/.env.example');

    if ($conFrontend) {
        (new Process([PHP_BINARY, base_path('tools/aplicar-frontend-astro-react.php'), $destino, 'hefesto']))->mustRun();
    }
    if ($conPaquetes) {
        foreach (['packages/hefesto-astro-ui', 'core-rs/npm/validator-wasm'] as $paquete) {
            mkdir($destino.'/'.$paquete, 0o755, true);
            copy(base_path($paquete.'/package.json'), $destino.'/'.$paquete.'/package.json');
        }
        mkdir($destino.'/schemas/modulos', 0o755, true);
        foreach (glob(base_path('schemas/modulos/*.ui.schema.json')) ?: [] as $manifiesto) {
            copy($manifiesto, $destino.'/schemas/modulos/'.basename($manifiesto));
        }
    }

    return $destino;
}

function aplicarMotorEnAstro(string ...$argumentos): Process
{
    $proceso = new Process([PHP_BINARY, base_path('tools/aplicar-motor-en-astro.php'), ...$argumentos], base_path(), null, null, 60);
    $proceso->run();

    return $proceso;
}

function huellaParaMotorEnAstro(string $directorio): string
{
    $huella = hash_init('sha256');
    foreach (Finder::create()->files()->in($directorio)->ignoreDotFiles(false)->sortByName() as $archivo) {
        hash_update($huella, $archivo->getRelativePathname()."\0".$archivo->getContents()."\0");
    }

    return hash_final($huella);
}

/** @return array<string, mixed> */
function jsonDelFrontendAstro(string $destino, string $archivo): array
{
    /** @var array<string, mixed> $datos */
    $datos = json_decode((string) file_get_contents($destino.'/frontend-astro/'.$archivo), true, 512, JSON_THROW_ON_ERROR);

    return $datos;
}

afterEach(function (): void {
    foreach (glob(sys_get_temp_dir().'/'.PREFIJO_MOTOR_ASTRO.'*') ?: [] as $ruta) {
        (new Filesystem)->remove($ruta);
    }
});

it('sin frontend-astro no toca el proyecto y sale con 0', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: false, conPaquetes: true);
    $antes = huellaParaMotorEnAstro($destino);

    $proceso = aplicarMotorEnAstro($destino);

    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput())
        ->and($proceso->getOutput())->toContain('no usa astro-react')
        ->and(huellaParaMotorEnAstro($destino))->toBe($antes)
        ->and(is_dir($destino.'/frontend-astro'))->toBeFalse();
});

it('astro-react sin el motor queda byte a byte como su preset', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: true, conPaquetes: false);
    $preset = base_path('presets/astro-react/archivos/frontend-astro');
    $relativas = fn (string $raiz): array => array_values(array_map(
        fn (SplFileInfo $archivo): string => str_replace('\\', '/', substr($archivo->getPathname(), strlen($raiz) + 1)),
        iterator_to_array(Finder::create()->files()->in($raiz)->ignoreDotFiles(false)->sortByName(), false),
    ));

    expect($relativas($destino.'/frontend-astro'))->toBe($relativas($preset));
    foreach ($relativas($preset) as $relativa) {
        if ($relativa === 'src/styles/marca.css') {
            continue; // lo único que el aplicador de astro-react reescribe: la paleta de la entidad
        }
        expect(hash_file('sha256', $destino.'/frontend-astro/'.$relativa))->toBe(hash_file('sha256', $preset.'/'.$relativa), "frontend-astro/{$relativa} cambió sin el motor");
    }
    foreach ([...ARCHIVOS_DEL_MOTOR_EN_ASTRO, 'frontend-astro/src/pages/motor'] as $delMotor) {
        expect(file_exists($destino.'/'.$delMotor))->toBeFalse("{$delMotor} llegó a un proyecto sin el motor declarativo");
    }
    expect(str_contains((string) file_get_contents($destino.'/CLAUDE.md'), '## Motor declarativo en el frontend Astro'))->toBeFalse()
        // El aplicador de astro-react no sabe del motor: la conexión es del preset motor-declarativo.
        ->and(str_contains((string) file_get_contents(base_path('tools/aplicar-frontend-astro-react.php')), 'motor'))->toBeFalse()
        ->and(str_contains((string) file_get_contents(base_path('presets/astro-react/Preset.php')), 'motor'))->toBeFalse();
});

it('con frontend-astro copia la página, la isla y cablea las dependencias file: sin tocar lo demás', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: true, conPaquetes: true);
    $antes = ['package' => jsonDelFrontendAstro($destino, 'package.json'), 'lock' => jsonDelFrontendAstro($destino, 'package-lock.json'), 'licencias' => jsonDelFrontendAstro($destino, 'third-party-licenses.json'), 'presupuesto' => jsonDelFrontendAstro($destino, 'performance-budget.json')];

    $proceso = aplicarMotorEnAstro($destino);
    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput().$proceso->getOutput());

    foreach (ARCHIVOS_DEL_MOTOR_EN_ASTRO as $relativo) {
        expect(is_file($destino.'/'.$relativo))->toBeTrue("falta {$relativo}")
            ->and(hash_file('sha256', $destino.'/'.$relativo))->toBe(hash_file('sha256', base_path('presets/motor-declarativo/astro/'.$relativo)));
    }

    $package = jsonDelFrontendAstro($destino, 'package.json');
    $nuevas = ['@hefesto/astro-ui' => 'file:../packages/hefesto-astro-ui', '@hefesto/validator-wasm' => 'file:../core-rs/npm/validator-wasm'];
    expect($package['dependencies'])->toBe($antes['package']['dependencies'] + $nuevas)
        ->and($package['scripts'])->toBe($antes['package']['scripts'] + ['motor:preparar' => PREPARAR_EL_MOTOR])
        ->and(array_diff_key($package, ['dependencies' => true, 'scripts' => true]))->toBe(array_diff_key($antes['package'], ['dependencies' => true, 'scripts' => true]));

    $lock = jsonDelFrontendAstro($destino, 'package-lock.json');
    $entradas = ['node_modules/@hefesto/astro-ui' => true, 'node_modules/@hefesto/validator-wasm' => true];
    expect($lock['packages']['']['dependencies'])->toBe($antes['lock']['packages']['']['dependencies'] + $nuevas)
        ->and($lock['packages']['node_modules/@hefesto/astro-ui'])->toBe([
            'version' => '0.1.0',
            'resolved' => 'file:../packages/hefesto-astro-ui',
            'license' => 'UNLICENSED',
            'peerDependencies' => ['react' => '^19.2.0', 'react-dom' => '^19.2.0'],
        ])
        ->and($lock['packages']['node_modules/@hefesto/validator-wasm'])->toBe([
            'version' => '0.1.0',
            'resolved' => 'file:../core-rs/npm/validator-wasm',
            'license' => 'UNLICENSED',
            'engines' => ['node' => '>=22'],
        ])
        ->and(array_diff_key($lock['packages'], $entradas + ['' => true]))->toBe(array_diff_key($antes['lock']['packages'], ['' => true]))
        ->and(array_diff_key($lock['packages'][''], ['dependencies' => true]))->toBe(array_diff_key($antes['lock']['packages'][''], ['dependencies' => true]))
        ->and(array_diff_key($lock, ['packages' => true]))->toBe(array_diff_key($antes['lock'], ['packages' => true]));
    // El mismo candado que FrontendValidationTest le pone al lock del preset.
    foreach ($lock['packages'] as $nombre => $metadatos) {
        if (str_starts_with($nombre, 'node_modules/')) {
            expect($metadatos['license'] ?? null)->not->toBeNull("{$nombre} no declara licencia: check-licenses.mjs fallaría");
        }
    }

    $licencias = jsonDelFrontendAstro($destino, 'third-party-licenses.json');
    expect(array_keys($licencias['overrides']))->toBe(['@hefesto/astro-ui', '@hefesto/validator-wasm'])
        ->and($licencias['overrides']['@hefesto/astro-ui'])->toBe('Código propio de Hefesto (packages/hefesto-astro-ui).')
        ->and($licencias['overrides']['@hefesto/validator-wasm'])->toBe('Código propio de Hefesto (core-rs/npm/validator-wasm).')
        ->and(array_diff_key($licencias, ['overrides' => true]))->toBe(array_diff_key($antes['licencias'], ['overrides' => true]));

    $subidos = ['maxSingleAssetBytes' => 1048576, 'maxTotalBytes' => 1765376, 'maxDocumentBytes' => 204800];
    $presupuesto = jsonDelFrontendAstro($destino, 'performance-budget.json');
    expect(array_intersect_key($presupuesto, $subidos))->toEqualCanonicalizing($subidos)
        ->and(array_diff_key($presupuesto, $subidos))->toBe(array_diff_key($antes['presupuesto'], $subidos))
        ->and($presupuesto['maxJavaScriptBytes'])->toBe(307200)
        ->and(array_keys($presupuesto))->toBe(array_keys($antes['presupuesto']));

    $claude = (string) file_get_contents($destino.'/CLAUDE.md');
    expect(substr_count($claude, '## Motor declarativo en el frontend Astro'))->toBe(1)
        ->and(substr_count($claude, '## Frontend público estático e islas (Astro + React + Cloudflare Pages)'))->toBe(1)
        // Los JSON conservan el formato de npm: 4 espacios y salto final.
        ->and((string) file_get_contents($destino.'/frontend-astro/package.json'))->toEndWith("}\n")
        ->and((string) file_get_contents($destino.'/frontend-astro/package.json'))->toContain("\n    \"dependencies\": {\n");
});

it('aplicarla dos veces deja los mismos bytes', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: true, conPaquetes: true);
    expect(aplicarMotorEnAstro($destino)->getExitCode())->toBe(0);
    $primera = huellaParaMotorEnAstro($destino);

    $segunda = aplicarMotorEnAstro($destino);

    expect($segunda->getExitCode())->toBe(0, $segunda->getErrorOutput())
        ->and(huellaParaMotorEnAstro($destino))->toBe($primera, 'aplicar la herramienta por segunda vez cambió el proyecto');
});

it('no baja un presupuesto que el proyecto ya subió', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: true, conPaquetes: true);
    $ruta = $destino.'/frontend-astro/performance-budget.json';
    $presupuesto = jsonDelFrontendAstro($destino, 'performance-budget.json');
    $presupuesto['maxTotalBytes'] = 9000000;
    file_put_contents($ruta, json_encode($presupuesto, JSON_PRETTY_PRINT)."\n");

    expect(aplicarMotorEnAstro($destino)->getExitCode())->toBe(0);

    expect(jsonDelFrontendAstro($destino, 'performance-budget.json')['maxTotalBytes'])->toBe(9000000)
        ->and(jsonDelFrontendAstro($destino, 'performance-budget.json')['maxSingleAssetBytes'])->toBe(1048576);
});

it('con frontend-astro pero sin los paquetes del motor falla antes de escribir, nombrando lo que falta', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: true, conPaquetes: false);
    $antes = huellaParaMotorEnAstro($destino);

    $proceso = aplicarMotorEnAstro($destino);

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput())->toContain('packages/hefesto-astro-ui/package.json')
        ->and($proceso->getErrorOutput())->toContain('motor-declarativo')
        ->and(huellaParaMotorEnAstro($destino))->toBe($antes, 'la herramienta escribió antes de comprobar sus requisitos');
});

it('rechaza un paquete que no es el esperado o que arrastra dependencias propias', function (): void {
    $destino = proyectoMinimoParaMotorEnAstro(conFrontend: true, conPaquetes: true);
    $ruta = $destino.'/packages/hefesto-astro-ui/package.json';
    $original = (string) file_get_contents($ruta);
    $antes = huellaParaMotorEnAstro($destino.'/frontend-astro');

    $conDependencias = json_decode($original, true, 512, JSON_THROW_ON_ERROR);
    $conDependencias['dependencies'] = ['left-pad' => '1.3.0'];
    file_put_contents($ruta, json_encode($conDependencias));
    $arrastra = aplicarMotorEnAstro($destino);

    $otroNombre = json_decode($original, true, 512, JSON_THROW_ON_ERROR);
    $otroNombre['name'] = 'otro-paquete';
    file_put_contents($ruta, json_encode($otroNombre));
    $ajeno = aplicarMotorEnAstro($destino);

    expect($arrastra->getExitCode())->toBe(1)
        ->and($arrastra->getErrorOutput())->toContain('npm install --package-lock-only')
        ->and($ajeno->getExitCode())->toBe(1)
        ->and($ajeno->getErrorOutput())->toContain('@hefesto/astro-ui')
        // Ni package.json ni el lock quedan a medias.
        // Nada queda a medias: ni los archivos copiados ni package.json ni el lock.
        ->and(huellaParaMotorEnAstro($destino.'/frontend-astro'))->toBe($antes, 'la herramienta escribió antes de validar los paquetes');
});

it('sin argumentos, con un destino inexistente o sobre el propio scaffold sale con 1', function (): void {
    $sinArgumentos = aplicarMotorEnAstro();
    $inexistente = aplicarMotorEnAstro(sys_get_temp_dir().'/'.PREFIJO_MOTOR_ASTRO.'no-existe');
    $scaffold = aplicarMotorEnAstro(base_path());

    expect($sinArgumentos->getExitCode())->toBe(1)
        ->and($sinArgumentos->getErrorOutput())->toContain('Uso: php tools/aplicar-motor-en-astro.php <proyecto>')
        ->and($inexistente->getExitCode())->toBe(1)
        ->and($inexistente->getErrorOutput())->toContain('Uso: php tools/aplicar-motor-en-astro.php <proyecto>')
        ->and($scaffold->getExitCode())->toBe(1)
        ->and($scaffold->getErrorOutput())->toContain('proyecto GENERADO');
});

it('no lanza procesos ni toca la red', function (): void {
    $fuente = (string) file_get_contents(base_path('tools/aplicar-motor-en-astro.php'));

    expect(preg_match('/\b(exec|shell_exec|passthru|system|popen|proc_open)\s*\(/', $fuente))->toBe(0, 'la herramienta no ejecuta npm ni ningún otro proceso')
        ->and(str_contains($fuente, 'Process'))->toBeFalse()
        ->and(preg_match('/\b(curl_|fsockopen|stream_socket_client)|https?:\/\//', $fuente))->toBe(0);
});
```

**Verificación:**

```bash
bash $S/verificar.sh md-astro-preset 2 --rojo 'vendor/bin/pest tests/Generador/AplicarMotorEnAstroTest.php'
# con sólo el test escrito: fallan todos los casos menos «astro-react sin el motor queda byte a byte como su preset»
# (ese es un candado: tiene que estar verde antes y después) → verificar.sh sale 0
bash $S/verificar.sh md-astro-preset 2 'vendor/bin/pest tests/Generador/AplicarMotorEnAstroTest.php'
# esperado: Tests: 9 passed
bash $S/verificar.sh md-astro-preset 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# esperado: [OK] No errors
```

**Criterios:** los 9 casos en verde; PHPStan completo sin errores; `git diff --stat 0473ce2 -- presets/astro-react
tools/aplicar-frontend-astro-react.php` vacío. Commit local:
`git commit --only -- tools/aplicar-motor-en-astro.php tests/Generador/AplicarMotorEnAstroTest.php`.

## Tarea 3: El preset `motor-declarativo` conecta con Astro

**Modificar** `presets/motor-declarativo/Preset.php`:

- Dos constantes de clase nuevas, junto a `PAQUETE`:

```php
    private const array ARCHIVOS_EN_ASTRO = [
        'frontend-astro/.npmrc',
        'frontend-astro/src/lib/motor-manifiestos.ts',
        'frontend-astro/src/components/react/MotorModulo.tsx',
        'frontend-astro/src/styles/motor.css',
        'frontend-astro/src/pages/motor/[modulo].astro',
    ];

    private const array PAQUETES_EN_ASTRO = [
        '@hefesto/astro-ui' => 'file:../packages/hefesto-astro-ui',
        '@hefesto/validator-wasm' => 'file:../core-rs/npm/validator-wasm',
    ];
```

- Una operación más, la ÚLTIMA del arreglo de `operaciones()` (después de la de `tools/sincronizar-lock-composer.php`):

```php
            // El frontend se aplica ANTES que los opcionales (Planificador) y `add` sólo llega a un
            // proyecto que ya lo eligió: si hay frontend-astro/ en disco, ya está completo. Se decide
            // al aplicar y no acá, porque operaciones() se pide antes de que exista el destino.
            new EjecutarHerramienta(
                script: 'tools/aplicar-motor-en-astro.php',
                argumentos: ['{destino}'],
                comprobar: self::comprobarAstro(...),
                descripcion: 'tools/aplicar-motor-en-astro.php: si el proyecto tiene frontend-astro/, sumarle la página /motor/<modulo>/, su isla React y las dependencias file: del motor; sin frontend Astro no hace nada',
            ),
```

- Un método `private static function comprobarAstro(Proyecto $p): ?string`:
  1. si no existe `$p->ruta('frontend-astro/package.json')` → `null`;
  2. por cada ruta de `ARCHIVOS_EN_ASTRO` que no sea archivo →
     `"No existe {$relativo}: tools/aplicar-motor-en-astro.php no conectó el motor declarativo con frontend-astro/."`;
  3. decodificar `frontend-astro/package.json` y `frontend-astro/package-lock.json` como arreglos; por cada paquete de
     `PAQUETES_EN_ASTRO`: si `dependencies[<paquete>]` no es su `file:` →
     `"frontend-astro/package.json no declara {$nombre} como {$constraint}."`; si
     `packages['node_modules/'.<paquete>]['resolved']` no es su `file:` →
     `"frontend-astro/package-lock.json no trae {$nombre}: «npm ci» va a fallar."`;
  4. si todo está → `null`.
- Actualizar el docblock de la clase: una frase que diga que, si el proyecto tiene `frontend-astro/`, además lo conecta.

**Modificar** `presets/motor-declarativo/preset.json` (sólo estas dos cadenas; no reformatear el archivo):

- `"version": "1.1.0"`.
- En `descripcion`, insertar inmediatamente antes de ` Requiere rust-wasm (el validador` este texto exacto:

  ` Si el proyecto tiene el frontend astro-react, conecta el motor con frontend-astro/: agrega la página src/pages/motor/[modulo].astro (una ruta /motor/<modulo>/ por manifiesto, verificado en compilación), la isla React MotorModulo.tsx hidratada con client:visible, las dependencias file: @hefesto/astro-ui y @hefesto/validator-wasm con su package-lock.json y un .npmrc con install-links, los declara como código propio en third-party-licenses.json y sube performance-budget.json lo que pesa el validador Wasm (953 941 bytes); antes de npm ci hay que correr npm run motor:preparar, que exige Rust y wasm-bindgen-cli. Sin astro-react no toca nada de eso.`

**Modificar** `tests/Generador/PresetMotorDeclarativoTest.php` (las únicas ediciones permitidas en ese archivo):

- `:133` `->toBe('1.0.0')` → `->toBe('1.1.0')`.
- En el arreglo de `:137-140`, agregar una segunda línea de valores esperados en la ficha:
  `'astro-react', 'frontend-astro/', 'src/pages/motor/[modulo].astro', '@hefesto/astro-ui', '@hefesto/validator-wasm', 'npm run motor:preparar',`
- Título de `:145` → `'sus operaciones son, en este orden: copiar, cablear composer, abrir el paso a la imagen, sincronizar el lock y conectar con Astro'`.
- En la lista de clases de `:148-161`, agregar al final un segundo `EjecutarHerramienta::class,`.
- Al final de ese mismo caso (después de la aserción de `$herramienta->argumentos()`), agregar:

```php

    $astro = $operaciones[12];
    assert($astro instanceof EjecutarHerramienta);
    expect($astro->script())->toBe('tools/aplicar-motor-en-astro.php')
        ->and($astro->argumentos())->toBe(['{destino}'])
        ->and($astro->describir())->toContain('frontend-astro/');
```

- `:236-237` →

```php
        ->and($resumen['herramientas'])->toHaveCount(2)
        ->and($resumen['herramientas'][0])->toContain('tools/sincronizar-lock-composer.php')
        ->and($resumen['herramientas'][1])->toContain('tools/aplicar-motor-en-astro.php');
```

- `:365` `$herramienta = end($operaciones);` → `$herramienta = $operaciones[11];`.
- `:433` `->toBe('1.0.0')` → `->toBe('1.1.0')`.

**Test (escribirlo primero):** `tests/Generador/PresetMotorDeclarativoEnAstroTest.php` (en esta tarea, SIN el caso del
grupo `lento`, que se agrega en la Tarea 4):

```php
<?php

declare(strict_types=1);

use Generador\Generacion\Meta;
use Generador\Generacion\Planificador;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\Manifiesto;
use Generador\Operaciones\EjecutarHerramienta;
use Generador\Operaciones\ErrorDeOperacion;
use Generador\Operaciones\Proyecto;
use Generador\Registro\Registro;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Finder\Finder;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

require_once __DIR__.'/Nucleo/ayudas.php';

/**
 * El preset motor-declarativo conecta el motor con frontend-astro/ cuando el proyecto también
 * tiene astro-react, y no toca nada si no lo tiene. Se prueba con los presets REALES sobre un
 * destino mínimo, en el orden en que el Planificador los aplica: frontend, rust-wasm y motor.
 */
const PREFIJO_PRESETS_MOTOR_ASTRO = 'presets-motor-astro-';

function proyectoParaMotorYAstro(bool $conAstro): Proyecto
{
    $destino = sys_get_temp_dir().'/'.PREFIJO_PRESETS_MOTOR_ASTRO.'destino-'.bin2hex(random_bytes(4));
    mkdir($destino, 0o755, true);
    touch($destino.'/artisan');
    foreach (['composer.json', 'composer.lock', '.dockerignore', 'Dockerfile', 'CLAUDE.md', '.env.example'] as $archivo) {
        copy(base_path($archivo), $destino.'/'.$archivo);
    }
    $proyecto = new Proyecto(origen: base_path(), destino: $destino, nombre: 'Motor Astro', slug: 'motor-astro', entidad: Entidad::Hefesto, puertoApp: 8001, puertoDb: 8002);
    if ($conAstro) {
        aplicarPresetParaMotorYAstro('astro-react', $proyecto);
    }

    return $proyecto;
}

/** Aplica y verifica cada operación en orden, como Ejecutor::ejecutar(), con un composer de mentira en el PATH. */
function aplicarPresetParaMotorYAstro(string $nombre, Proyecto $proyecto): void
{
    $bin = binConComposerFalso(sys_get_temp_dir().'/'.PREFIJO_PRESETS_MOTOR_ASTRO.'bin-'.bin2hex(random_bytes(4)));
    $antes = (string) getenv('PATH');
    putenv('PATH='.$bin);
    $_SERVER['PATH'] = $_ENV['PATH'] = $bin;
    try {
        foreach (Registro::desdeDirectorio(base_path('presets'))->preset($nombre)->operaciones($proyecto) as $operacion) {
            $operacion->aplicar($proyecto);
            $operacion->verificar($proyecto);
        }
    } finally {
        putenv('PATH='.$antes);
        $_SERVER['PATH'] = $_ENV['PATH'] = $antes;
    }
}

function huellaParaMotorYAstro(string $directorio): string
{
    $huella = hash_init('sha256');
    foreach (Finder::create()->files()->in($directorio)->ignoreDotFiles(false)->sortByName() as $archivo) {
        hash_update($huella, $archivo->getRelativePathname()."\0".$archivo->getContents()."\0");
    }

    return hash_final($huella);
}

function conexionDelMotorConAstro(Proyecto $proyecto): EjecutarHerramienta
{
    $operaciones = Registro::desdeDirectorio(base_path('presets'))->preset('motor-declarativo')->operaciones($proyecto);
    $ultima = end($operaciones);
    assert($ultima instanceof EjecutarHerramienta);

    return $ultima;
}

afterEach(function (): void {
    foreach (glob(sys_get_temp_dir().'/'.PREFIJO_PRESETS_MOTOR_ASTRO.'*') ?: [] as $ruta) {
        (new Filesystem)->remove($ruta);
    }
});

it('la conexión con Astro es la última operación del preset y envuelve a su herramienta', function (): void {
    $conexion = conexionDelMotorConAstro(proyectoFicticioDelScaffold());
    $ficha = Registro::desdeDirectorio(base_path('presets'))->ficha('motor-declarativo');

    expect($conexion->script())->toBe('tools/aplicar-motor-en-astro.php')
        ->and($conexion->argumentos())->toBe(['{destino}'])
        ->and($conexion->describir())->toContain('frontend-astro/')
        ->and(is_file(base_path($conexion->script())))->toBeTrue()
        ->and($ficha->version)->toBe('1.1.0', 'el preset cambió lo que hace: su versión sube a 1.1.0')
        ->and($ficha->idempotente)->toBeFalse()
        // astro-react no es un requisito: el motor sirve igual a un proyecto Livewire o Inertia.
        ->and($ficha->requiere)->toBe(['rust-wasm', 'polars'])
        ->and($ficha->incompatibleCon)->toBe([]);
});

it('el plan aplica el frontend antes que el motor, lo declare como lo declare el manifiesto', function (): void {
    $registro = Registro::desdeDirectorio(base_path('presets'));
    $manifiesto = Manifiesto::desdeArray(['esquema' => 1, 'nombre' => 'Motor Astro', 'entidad' => 'hefesto', 'frontend' => 'astro-react', 'opcionales' => ['motor-declarativo', 'polars', 'rust-wasm'], 'puertos' => ['app' => 8001]]);
    $manifiesto->validarContra($registro);

    $pasos = (new Planificador($registro))->planificar($manifiesto, proyectoFicticioDelScaffold());
    $orden = array_values(array_unique(array_map(fn ($paso): string => $paso->preset, $pasos)));

    expect($orden)->toBe(['completo', 'paquete-compartido', 'astro-react', 'rust-wasm', 'polars', 'motor-declarativo'])
        ->and(end($pasos)->operacion)->toBeInstanceOf(EjecutarHerramienta::class)
        ->and(end($pasos)->operacion->describir())->toContain('tools/aplicar-motor-en-astro.php');
});

it('con astro-react y el motor, el frontend recibe la página, la isla y las dependencias', function (): void {
    $proyecto = proyectoParaMotorYAstro(conAstro: true);
    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);

    foreach ([
        'frontend-astro/.npmrc', 'frontend-astro/src/pages/motor/[modulo].astro', 'frontend-astro/src/components/react/MotorModulo.tsx',
        'frontend-astro/src/lib/motor-manifiestos.ts', 'frontend-astro/src/styles/motor.css',
        // Lo que la página y `npm run motor:preparar` necesitan, cada cosa de su preset.
        'schemas/modulos/remate_cierre.ui.schema.json', 'packages/hefesto-astro-ui/package.json', 'packages/hefesto-astro-ui/tsconfig.build.json',
        'packages/hefesto-astro-ui/src/index.ts', 'core-rs/npm/validator-wasm/package.json', 'core-rs/npm/validator-wasm/scripts/build.sh',
    ] as $archivo) {
        expect(is_file($proyecto->ruta($archivo)))->toBeTrue("falta {$archivo}");
    }

    $package = json_decode((string) file_get_contents($proyecto->ruta('frontend-astro/package.json')), true, 512, JSON_THROW_ON_ERROR);
    $lock = json_decode((string) file_get_contents($proyecto->ruta('frontend-astro/package-lock.json')), true, 512, JSON_THROW_ON_ERROR);
    expect($package['dependencies']['@hefesto/astro-ui'])->toBe('file:../packages/hefesto-astro-ui')
        ->and($package['dependencies']['@hefesto/validator-wasm'])->toBe('file:../core-rs/npm/validator-wasm')
        ->and($package['scripts'])->toHaveKey('motor:preparar')
        ->and($lock['packages']['node_modules/@hefesto/astro-ui']['resolved'])->toBe('file:../packages/hefesto-astro-ui')
        ->and($lock['packages']['node_modules/@hefesto/validator-wasm']['resolved'])->toBe('file:../core-rs/npm/validator-wasm')
        // Las rutas file: del frontend apuntan a carpetas que existen en el proyecto.
        ->and(is_dir($proyecto->ruta('frontend-astro').'/../packages/hefesto-astro-ui'))->toBeTrue()
        ->and(is_dir($proyecto->ruta('frontend-astro').'/../core-rs/npm/validator-wasm'))->toBeTrue()
        // Nada instalado ni compilado viaja con el preset.
        ->and(file_exists($proyecto->ruta('frontend-astro/node_modules')))->toBeFalse()
        ->and(file_exists($proyecto->ruta('packages/hefesto-astro-ui/dist')))->toBeFalse();

    // La comprobación de astro-react sigue pasando sobre el frontend ya conectado.
    foreach (Registro::desdeDirectorio(base_path('presets'))->preset('astro-react')->operaciones($proyecto) as $operacion) {
        $operacion->verificar($proyecto);
    }
});

it('con el motor y sin astro-react no aparece nada de Astro', function (): void {
    $proyecto = proyectoParaMotorYAstro(conAstro: false);
    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);

    expect(file_exists($proyecto->ruta('frontend-astro')))->toBeFalse('el motor creó frontend-astro/ en un proyecto que no eligió astro-react')
        ->and(is_file($proyecto->ruta('packages/hefesto-astro-ui/package.json')))->toBeTrue()
        ->and(str_contains((string) file_get_contents($proyecto->ruta('CLAUDE.md')), '## Motor declarativo en el frontend Astro'))->toBeFalse();
});

it('aplicar el motor dos veces sobre un proyecto con Astro deja el proyecto igual', function (): void {
    $proyecto = proyectoParaMotorYAstro(conAstro: true);
    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);
    $primera = huellaParaMotorYAstro($proyecto->destino);

    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);

    expect(huellaParaMotorYAstro($proyecto->destino))->toBe($primera, 'aplicar motor-declarativo por segunda vez cambió el proyecto');
});

it('la comprobación pasa sin frontend Astro y exige la conexión completa cuando lo hay', function (): void {
    $sinAstro = proyectoParaMotorYAstro(conAstro: false);
    expect(fn () => conexionDelMotorConAstro($sinAstro)->verificar($sinAstro))->not->toThrow(ErrorDeOperacion::class);

    // Con frontend y sin haber corrido la herramienta: falta todo.
    $conAstro = proyectoParaMotorYAstro(conAstro: true);
    expect(fn () => conexionDelMotorConAstro($conAstro)->verificar($conAstro))->toThrow(ErrorDeOperacion::class, 'frontend-astro/.npmrc');

    aplicarPresetParaMotorYAstro('rust-wasm', $conAstro);
    aplicarPresetParaMotorYAstro('motor-declarativo', $conAstro);
    expect(fn () => conexionDelMotorConAstro($conAstro)->verificar($conAstro))->not->toThrow(ErrorDeOperacion::class);

    // Alguien quitó la dependencia de package.json: «astro build» ya no resolvería la isla.
    $ruta = $conAstro->ruta('frontend-astro/package.json');
    $package = json_decode((string) file_get_contents($ruta), true, 512, JSON_THROW_ON_ERROR);
    unset($package['dependencies']['@hefesto/validator-wasm']);
    file_put_contents($ruta, json_encode($package, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n");
    expect(fn () => conexionDelMotorConAstro($conAstro)->verificar($conAstro))->toThrow(ErrorDeOperacion::class, '@hefesto/validator-wasm');

    // Y con el lock sin la entrada, «npm ci» fallaría.
    aplicarPresetParaMotorYAstro('motor-declarativo', $conAstro);
    $rutaLock = $conAstro->ruta('frontend-astro/package-lock.json');
    $lock = json_decode((string) file_get_contents($rutaLock), true, 512, JSON_THROW_ON_ERROR);
    unset($lock['packages']['node_modules/@hefesto/astro-ui']);
    file_put_contents($rutaLock, json_encode($lock, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES)."\n");
    expect(fn () => conexionDelMotorConAstro($conAstro)->verificar($conAstro))->toThrow(ErrorDeOperacion::class, 'package-lock.json');
});

it('scaffold add motor-declarativo conecta el frontend de un proyecto que ya tenía astro-react', function (): void {
    $git = (string) (new ExecutableFinder)->find('git');
    $registro = Registro::desdeDirectorio(base_path('presets'));
    $proyecto = proyectoParaMotorYAstro(conAstro: true);
    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
    Meta::escribir($proyecto, Manifiesto::desdeArray(['esquema' => 1, 'nombre' => 'Motor Astro', 'entidad' => 'hefesto', 'frontend' => 'astro-react', 'opcionales' => ['rust-wasm', 'polars'], 'puertos' => ['app' => 8001]]), $registro);
    foreach ([['init', '-q'], ['add', '-A'], ['commit', '-qm', 'inicial']] as $orden) {
        (new Process([$git, '-c', 'user.name=Prueba', '-c', 'user.email=prueba@example.com', '-C', $proyecto->destino, ...$orden]))->mustRun();
    }
    $bin = binConComposerFalso(sys_get_temp_dir().'/'.PREFIJO_PRESETS_MOTOR_ASTRO.'bin-add-'.bin2hex(random_bytes(4)));

    $add = new Process([PHP_BINARY, base_path('bin/scaffold'), 'add', 'motor-declarativo', '--proyecto='.$proyecto->destino], base_path(), ['PATH' => $bin.PATH_SEPARATOR.dirname($git)], null, 300);
    $add->run();

    expect($add->getExitCode())->toBe(0, $add->getErrorOutput().$add->getOutput())
        ->and(is_file($proyecto->ruta('frontend-astro/src/pages/motor/[modulo].astro')))->toBeTrue()
        ->and(json_decode((string) file_get_contents($proyecto->ruta('frontend-astro/package.json')), true)['dependencies']['@hefesto/astro-ui'])->toBe('file:../packages/hefesto-astro-ui')
        ->and(Meta::leer($proyecto->destino)['opcionales']['motor-declarativo'])->toBe('1.1.0');
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'add exige git');
```

**Verificación:**

```bash
bash $S/verificar.sh md-astro-preset 3 --rojo 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PresetMotorDeclarativoTest.php'
# con los tests escritos y el preset sin tocar: fallan → verificar.sh sale 0
bash $S/verificar.sh md-astro-preset 3 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/FrontendAstroReactTest.php'
# esperado: todo en verde (7 casos nuevos + 14 del preset + contratos + astro-react)
bash $S/verificar.sh md-astro-preset 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# esperado: [OK] No errors
```

**Criterios:** verde; la operación nueva es la última; `requiere` e `incompatibleCon` de la ficha no cambian;
`presets/esquema.json` no cambia (no hay preset nuevo). Commit local:
`git commit --only -- presets/motor-declarativo/Preset.php presets/motor-declarativo/preset.json tests/Generador/PresetMotorDeclarativoTest.php tests/Generador/PresetMotorDeclarativoEnAstroTest.php`.

## Tarea 4: Compilación real del frontend con los dos presets (grupo `lento`)

No hay código de producción nuevo: es la evidencia de que `npm ci`, `tsc`, `astro build` y las validaciones del preset
(a11y, presupuesto, licencias, perfil) quedan en verde con el motor. Por eso **no lleva paso `--rojo`**: si falla, el
defecto está en un archivo de las Tareas 1–3 y se corrige ahí (nunca relajando este test ni los scripts de
`presets/astro-react/`).

**Agregar al final de** `tests/Generador/PresetMotorDeclarativoEnAstroTest.php` (usa los helpers de la Tarea 3; el
`use Symfony\Component\Process\ExecutableFinder;` ya está):

```php
it('con los dos presets el frontend instala, compila y pasa todas sus validaciones', function (): void {
    // Con node, npm, cargo y wasm-bindgen REALES: `npm run motor:preparar` compila @hefesto/astro-ui
    // y el validador Wasm, y `npm ci` baja las dependencias del frontend. Si el entorno no puede
    // (faltan las herramientas, la red o el destino wasm32) se salta diciendo por qué.
    $buscador = new ExecutableFinder;
    $cargoBin = [((string) getenv('HOME')).'/.cargo/bin'];
    $herramientas = [
        'node' => $buscador->find('node'), 'npm' => $buscador->find('npm'), 'bash' => $buscador->find('bash'),
        'cargo' => $buscador->find('cargo', null, $cargoBin), 'rustup' => $buscador->find('rustup', null, $cargoBin),
        'wasm-bindgen' => $buscador->find('wasm-bindgen', null, $cargoBin),
    ];
    foreach ($herramientas as $nombre => $ruta) {
        if ($ruta === null) {
            $this->markTestSkipped("{$nombre} no está en el PATH: compilar el frontend con el motor necesita node, npm, bash, cargo, rustup y wasm-bindgen reales.");
        }
    }
    // dirname() de cada herramienta y de sus vecinas (sha256sum, wc, sh…): el PATH del sistema entra entero.
    $entorno = [
        'PATH' => implode(PATH_SEPARATOR, array_unique([...array_map(dirname(...), array_values(array_filter($herramientas))), dirname(PHP_BINARY), ...explode(PATH_SEPARATOR, (string) getenv('PATH'))])),
        'HOME' => (string) getenv('HOME'),
        'CI' => 'true',
    ];

    $proyecto = proyectoParaMotorYAstro(conAstro: true);
    aplicarPresetParaMotorYAstro('rust-wasm', $proyecto);
    aplicarPresetParaMotorYAstro('motor-declarativo', $proyecto);
    $frontend = $proyecto->ruta('frontend-astro');
    $correr = function (array $comando, string $cwd, int $segundos) use ($entorno): Process {
        $proceso = new Process($comando, $cwd, $entorno, null, $segundos);
        $proceso->run();

        return $proceso;
    };

    $sondas = [
        'el registro de npm' => [[(string) $herramientas['npm'], 'ping'], $frontend],
        'wasm-bindgen 0.2.130' => [[(string) $herramientas['wasm-bindgen'], '--version'], $frontend],
        'el destino wasm32-unknown-unknown del toolchain de core-rs' => [[(string) $herramientas['rustup'], 'target', 'list', '--installed'], $proyecto->ruta('core-rs')],
    ];
    $esperado = ['wasm-bindgen 0.2.130' => ' 0.2.130', 'el destino wasm32-unknown-unknown del toolchain de core-rs' => 'wasm32-unknown-unknown'];
    foreach ($sondas as $queCosa => [$comando, $cwd]) {
        $sonda = $correr($comando, $cwd, 300);
        if (! $sonda->isSuccessful() || ! str_contains($sonda->getOutput(), $esperado[$queCosa] ?? '')) {
            $this->markTestSkipped("Este entorno no tiene {$queCosa}: no se puede compilar el frontend con el motor. ".trim(substr($sonda->getErrorOutput().$sonda->getOutput(), 0, 300)));
        }
    }

    // El lock que escribió la herramienta, antes de que npm lo toque.
    $lockEscrito = json_decode((string) file_get_contents($frontend.'/package-lock.json'), true, 512, JSON_THROW_ON_ERROR);

    foreach ([
        'npm run motor:preparar' => [(string) $herramientas['npm'], 'run', 'motor:preparar'],
        'npm ci' => [(string) $herramientas['npm'], 'ci', '--no-audit', '--no-fund'],
        // api:check, contrato, design system, tsc, astro build, perfil, a11y, licencias y presupuesto.
        'npm run validate:frontend' => [(string) $herramientas['npm'], 'run', 'validate:frontend'],
    ] as $paso => $comando) {
        $proceso = $correr($comando, $frontend, 1500);
        expect($proceso->getExitCode())->toBe(0, "{$paso} falló:\n".substr($proceso->getErrorOutput().$proceso->getOutput(), -4000));
    }

    foreach (glob($proyecto->ruta('schemas/modulos').'/*.ui.schema.json') ?: [] as $manifiesto) {
        $modulo = basename($manifiesto, '.ui.schema.json');
        $html = $frontend.'/dist/motor/'.$modulo.'/index.html';
        expect(is_file($html))->toBeTrue("astro build no generó /motor/{$modulo}/");
        $documento = (string) file_get_contents($html);
        expect($documento)->toContain('client="visible"')
            ->and($documento)->toContain('component-export="default"')
            ->and(substr_count($documento, '<h1'))->toBe(1);
    }
    // onboarding_hogar declara flow: su destino llega dentro del manifiesto, no como prop aparte.
    $conFlujo = (string) file_get_contents($frontend.'/dist/motor/onboarding_hogar/index.html');
    expect($conFlujo)->toContain('/api/v1/households/onboarding')
        ->and(str_contains($conFlujo, '&quot;endpoint&quot;'))->toBeFalse('la página le pasó un endpoint propio a un manifiesto con flow');

    $wasm = glob($frontend.'/dist/_astro/*.wasm') ?: [];
    expect($wasm)->toHaveCount(1, 'el validador Wasm no quedó empaquetado en dist/_astro')
        ->and(filesize($wasm[0]))->toBeLessThanOrEqual(1048576);
    $css = implode('', array_map(fn (string $ruta): string => (string) file_get_contents($ruta), glob($frontend.'/dist/_astro/*.css') ?: []));
    expect($css)->toContain('.md\\:grid-cols-2')->and($css)->toContain('.min-h-11');

    // npm regenera el lock desde package.json: tiene que coincidir con el que la herramienta escribió a mano.
    $regenerar = $correr([(string) $herramientas['npm'], 'install', '--package-lock-only', '--ignore-scripts', '--no-audit', '--no-fund'], $frontend, 600);
    expect($regenerar->getExitCode())->toBe(0, $regenerar->getErrorOutput());
    $lockDeNpm = json_decode((string) file_get_contents($frontend.'/package-lock.json'), true, 512, JSON_THROW_ON_ERROR);
    foreach (['node_modules/@hefesto/astro-ui', 'node_modules/@hefesto/validator-wasm'] as $entrada) {
        expect($lockDeNpm['packages'][$entrada])->toEqualCanonicalizing($lockEscrito['packages'][$entrada], "npm escribe {$entrada} distinto a la herramienta");
    }
    expect(array_keys($lockDeNpm['packages']))->toEqualCanonicalizing(array_keys($lockEscrito['packages']));
})->group('lento');
```

Se salta con motivo (`markTestSkipped`) si faltan `node`, `npm`, `bash`, `cargo`, `rustup` o `wasm-bindgen` (los busca
también en `~/.cargo/bin`), si no hay red hacia el registro de npm, si `wasm-bindgen` no es 0.2.130 o si el toolchain
de `core-rs` no tiene `wasm32-unknown-unknown`: es del entorno, igual que
`tests/Generador/MotorDeclarativoPuntaAPuntaTest.php:56-147`. En el Xeon todo eso está y el caso corre (≈30 s–5 min).

**Verificación:**

```bash
bash $S/verificar.sh md-astro-preset 4 'vendor/bin/pest tests/Generador/PresetMotorDeclarativoEnAstroTest.php'
# esperado: Tests: 8 passed  (o «1 skipped, 7 passed» con el motivo de la omisión impreso, si el entorno no puede)
```

**Criterios:** el caso pasa o se salta con un motivo del entorno; nunca queda en rojo. Si se salta en el Xeon, escribir
el motivo en el reporte. Commit local: `git commit --only -- tests/Generador/PresetMotorDeclarativoEnAstroTest.php`.

## Tarea 5: Verificación final

Sin cambios de código salvo los que exija un hallazgo. Correr, en este orden:

```bash
bash $S/verificar.sh md-astro-preset final 'vendor/bin/pest tests/Generador'
# esperado: 0 fallos (los casos del grupo lento pasan o se saltan con motivo)
bash $S/verificar.sh md-astro-preset final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
# esperado: [OK] No errors   (completo, nunca acotado a rutas)
bash $S/verificar.sh md-astro-preset final 'red-team-fuzzer .'
# esperado: 0 ALTO
bash $S/verificar.sh md-astro-preset final 'universal-pattern-detector --with-semgrep .'
# esperado: sale 0
bash $S/verificar.sh md-astro-preset final 'vendor/bin/pint --test tools/aplicar-motor-en-astro.php presets/motor-declarativo/Preset.php tests/Generador/ArchivosDelMotorEnAstroTest.php tests/Generador/AplicarMotorEnAstroTest.php tests/Generador/PresetMotorDeclarativoEnAstroTest.php tests/Generador/PresetMotorDeclarativoTest.php'
# esperado: {"result":"passed"}
bash $S/verificar.sh md-astro-preset final 'git diff --stat 0473ce2 -- presets/astro-react tools/aplicar-frontend-astro-react.php generador | wc -l'
# esperado: 0  (astro-react y el generador no se tocaron)
```

**Criterios:** las seis verificaciones con la salida esperada; ningún `proc_open(`, `exec(`, `shell_exec(`, `system(`,
`passthru(` ni `popen(` en el código nuevo (los tests lanzan procesos sólo con `Symfony\Component\Process\Process` y
el comando en arreglo); `git status` sin archivos sin seguimiento fuera de `vendor/` y `.superpowers/`. Un hallazgo
ALTO de un escáner se corrige en el código, nunca partiendo una línea para esquivar la regla. Escribir
`.superpowers/minimax/md-astro-preset/reporte.md` con lo hecho, el resultado de cada verificación y si el caso lento
corrió o se saltó (y por qué).

## Fuera de alcance

- Publicar `@hefesto/astro-ui` o `@hefesto/validator-wasm` en un registro npm.
- Despliegue a Cloudflare y el workflow `.github/workflows/astro-cloudflare-pages.yml` (hoy no corre
  `npm run motor:preparar` ni instala Rust: queda documentado en la sección de `CLAUDE.md`; lo cablea otro carril).
- `git push`, pull requests y CI.
- Cualquier archivo bajo `presets/astro-react/`, `tools/aplicar-frontend-astro-react.php` y `generador/`.
- El código de `packages/hefesto-astro-ui/src`, `packages/hefesto-mobile-ui`, `packages/hefesto-php`, `core-rs/` y
  `schemas/` (de `packages/hefesto-astro-ui` sólo se toca la línea `license` de `package.json` y de `package-lock.json`).
- Un proxy del mismo origen para que el sitio público pueda enviar a `/api/v1/*`, y la activación de una CSP en el
  sitio Astro.
- Una operación nueva del generador o cambios en `Planificador`, `Registro` o `ComandoAdd`.
- Enlaces simbólicos en el worktree (`vendor/` se copia, no se enlaza).

PLAN_LISTO
