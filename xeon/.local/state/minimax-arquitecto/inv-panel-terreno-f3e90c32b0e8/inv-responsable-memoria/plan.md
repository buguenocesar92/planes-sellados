# Plan: inv-responsable-memoria

Rama `bugfix/dev-68-responsable-en-memoria` (desde `origin/develop` @ `1c08029`). Repo municipal `inventario-graneros`.
Worktree: `~/ai-worktrees/inv-responsable-memoria`.

Nota (2026-12-01, tras traer `develop`): la rama se fusionó con `origin/develop` @ `1c9b446` (PR #5, escape de
fórmulas del exportador DAF; el #10 ya era la base). La fusión solo trae PHP (`app/Services/Inventario/ExportadorDaf.php`,
`app/Support/Inventario/FormulasDePlanilla.php`, el lector de planilla y sus tests). Comprobado blob a blob: ningún
archivo citado en este plan cambió (`ronda.ts`, `useInventarioLocal.ts`, `colaOffline.ts`, `EncabezadoInventario.tsx`,
`captura.ts`, `colaInventario.ts`, `CascaraTerreno.tsx`, `e2e/tests/terreno-inventario.spec.ts`, `CHANGELOG.md`) y
`package-lock.json` sigue idéntico al de `inv-verif-ola3`. Todos los `archivo:línea` siguen valiendo; las tareas no
cambian. El plan se vuelve a sellar solo para que la base de la revisión sea el commit posterior a la fusión y el
diff revisado no arrastre el PHP de #5, que ya fue revisado en su propio PR.

Objetivo (decisión de César, Ley 21.719, minimización): el «Responsable de la sala» de la ronda de terreno **deja de
persistirse en el dispositivo**. Queda solo en la memoria de la sesión de la página y se pierde al recargar.
`direccionId` y `recintoId` siguen persistiendo (la cola sin conexión los necesita). Una ronda vieja que traiga
`responsable` se descarta de ese campo y se reescribe sin él.

Reglas para el constructor (valen en todas las tareas):

- **Prohibido** subir o definir `CARGA_MAX_*` (ni `CARGA_MAX_TRABAJOS` ni ninguna otra), y prohibido tocar `.githooks/`,
  `.env`, `.env.*`, `package.json`, `package-lock.json`, `vitest.config.ts`, `tsconfig.json` y los scripts de la skill.
- **No** corras `composer install`, `npm install` ni `npm ci`. Las dependencias se toman prestadas con un enlace:
  `ln -s ~/ai-worktrees/inv-verif-ola3/node_modules node_modules` (mismo `package-lock.json`, comprobado con `cmp`;
  `node_modules` está en `.gitignore`). El arquitecto **rechaza** un enlace simbólico que apunte fuera del repo
  («enlace simbólico fuera del repo»), así que el enlace se crea al empezar y se **quita al terminar**, después de
  la verificación `final` y antes de entregar: `rm node_modules` (solo el enlace; nunca `rm -r` ni con barra final).
- No hay `vendor/` en este worktree: `npm run types:check` (= `php artisan typescript:transform && tsc --noEmit`) no
  puede correr acá. El cambio no toca ninguna Data class de PHP, así que los tipos generados no cambian y la
  comprobación de tipos de este plan es **`npx tsc --noEmit`** (la mitad de `types:check` que sí aplica). El
  `types:check` completo lo corre el CI.
- Los tests de este plan se copian **tal cual**. No se renombran, no se relajan ni se marcan `skip`/`todo`. Si uno
  parece imposible de cumplir, se escribe `bloqueo.md` con el error literal.
- Datos de prueba siempre sintéticos («Jefatura sintética», «Persona Sintética»): ningún nombre real.
- Cada comando se registra con `bash $S/verificar.sh inv-responsable-memoria <N|final> [--rojo] '<comando literal>'`,
  con el comando **exactamente** como está escrito acá. Commit local por tarea con `git commit --only -- <rutas>`,
  mensaje en español, sin atribución a ninguna IA. Sin push.

## Diagnóstico

El responsable de la sala es un dato personal de un tercero (el nombre que la persona escribe para ubicarse) y hoy
queda escrito en el teléfono, en IndexedDB `terreno-inventario-{id}`, almacén `estado`, clave `ronda`:

1. `resources/js/terreno/lib/inventario/ronda.ts:14` — el tipo `Ronda` es
   `{ direccionId; recintoId; responsable }`: lo que se muestra y lo que se guarda son el mismo objeto.
   `ronda.ts:35` y `ronda.ts:51-55` — `validarRonda` devuelve la ronda con `responsable` (recortado a 160).
   `ronda.ts:8-10` — el comentario dice que el dato «no sale de este teléfono»: admite que se guarda.
2. `resources/js/terreno/hooks/useInventarioLocal.ts:130` — `guardarEstado(userId, 'ronda', valida)` escribe la ronda
   **entera**, con `responsable`. `resources/js/terreno/lib/inventario/colaInventario.ts:330-338` hace `put(valor, clave)`
   sin filtrar: lo que llega es lo que queda.
3. `resources/js/terreno/hooks/useInventarioLocal.ts:70` y `:79` — al cargar se lee la ronda guardada y pasa por
   `validarRonda`, que conserva el `responsable` leído del disco: el dato viejo vuelve a la pantalla tras recargar.
4. `resources/js/terreno/components/inventario/EncabezadoInventario.tsx:38`, `:78` y `:84` — el diálogo arma la ronda
   con el responsable y la entrega por `onCambiar` (que es `fijarRonda`). `EncabezadoInventario.tsx:138` — la etiqueta
   dice «Responsable de la sala (solo queda en este teléfono)»: dejará de ser cierta.
5. Dos pantallas montan el hook: `resources/js/terreno/pages/Terreno/Inventario/Captura.tsx:34` y
   `resources/js/terreno/pages/Terreno/Inventario/Escanear.tsx:44`. Con Inertia, pasar de una a otra desmonta y vuelve
   a montar el hook **sin recargar la página**. Un `useState` dentro del hook perdería el responsable en cada cambio
   de pantalla; por eso «la sesión» es la vida del módulo JS (se pierde al recargar), no la de un componente.
6. `resources/js/terreno/components/CascaraTerreno.tsx:55-68` — al cerrar sesión se llama `salir()`
   (`resources/js/terreno/lib/colaOffline.ts:335-337`) y luego `router.post(ruta('salir'))`, una visita Inertia que
   **no garantiza** recarga completa. La memoria del módulo podría sobrevivir al cierre de sesión en un teléfono que
   se presta: hay que vaciarla explícitamente en `salir()` y, además, atarla al `userId`.
7. Comentarios que quedan falsos: `colaOffline.ts:117-120` («la ronda —que puede llevar el nombre de un
   responsable—»), `ronda.ts:1-11`, `useInventarioLocal.ts:1-12` y `:24`, y
   `resources/js/terreno/lib/inventario/captura.ts:9-10`. `EnlaceChecklist.tsx:2-3` sigue siendo cierto (el
   responsable no se usa ahí; el componente solo lee `ronda.recintoId`, `EnlaceChecklist.tsx:12`) y **no se toca**.
8. Lo que **no** cambia: `captura.ts:57` manda solo `recinto_id`; la cola de mutaciones nunca llevó el responsable
   (`captura.test.ts:37`, `checklist.test.ts:159`). El problema es solo la clave `ronda` del almacén `estado`.
9. E2E: `e2e/tests/terreno-inventario.spec.ts:13-54` (5 pruebas) no fija ronda ni toca el responsable, y ningún otro
   spec de `e2e/tests/` lo hace. **No hay e2e de la ronda que ajustar**; la cobertura va en vitest (Tareas 1–4).

Diseño:

- Dos tipos: `RondaGuardada = { direccionId, recintoId }` (lo único que va a IndexedDB) y
  `Ronda = RondaGuardada & { responsable }` (lo que usa la pantalla; no cambia para sus consumidores).
- `rondaParaGuardar(ronda)` arma el objeto a persistir por **lista blanca** (construye uno nuevo con los dos campos).
- `depurarRondaGuardada(valor)` es la migración: a lo leído del teléfono le quita todo campo que no sea
  `direccionId`/`recintoId` y dice si hay que reescribir. No depende del bootstrap: la ronda vieja se limpia aunque
  no se pueda validar.
- `responsableEnMemoria.ts`: una variable de módulo con un solo registro `{ userId, recintoId, responsable }`.
  Sin `localStorage`, `sessionStorage`, IndexedDB, cookies, Cache API, URL ni `history.state`.
- El hook junta: persiste `rondaParaGuardar(...)`, recuerda el responsable en memoria y lo vuelve a unir al cargar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa: dejar de escribir un campo, una función
  pura de migración y una variable de módulo con un solo registro. No hay tres casos concretos ni acoplamiento
  probado que justifiquen un patrón; envolver esa variable en un Singleton, un Repository o un Memento sería
  *patternitis*.

## Tarea 1

**La ronda que se guarda no lleva responsable; la vieja se depura** (funciones puras).

Archivos:

- `resources/js/terreno/lib/inventario/ronda.ts` (modificar)
- `resources/js/terreno/lib/inventario/ronda.test.ts` (reemplazar por el de abajo)

Contratos (firmas exactas; van exportadas desde `ronda.ts`):

```ts
/** Lo único de la ronda que se escribe en el teléfono. */
export type RondaGuardada = { direccionId: number; recintoId: number };

/** La ronda de la pantalla: la guardada más el responsable, que vive solo en la memoria de la sesión. */
export type Ronda = RondaGuardada & { responsable: string };

/** Objeto NUEVO con exactamente `direccionId` y `recintoId` (lista blanca, no `delete` ni spread del original). */
export function rondaParaGuardar(ronda: Ronda): RondaGuardada;

/**
 * Migración de lo ya guardado. `cambio: true` = hay que reescribir la clave con `valor` (`null` = borrarla).
 *  - no es objeto, es null/undefined o es un array  → { valor, cambio: false } (el mismo valor)
 *  - objeto cuyas claves son solo direccionId/recintoId → { valor, cambio: false }
 *  - objeto con CUALQUIER otra clave (p. ej. `responsable`, aunque esté vacío):
 *      · direccionId y recintoId son enteros > 0 → { valor: { direccionId, recintoId }, cambio: true }
 *      · si no                                   → { valor: null, cambio: true }
 */
export function depurarRondaGuardada(valor: unknown): { valor: unknown; cambio: boolean };
```

- «Entero > 0» es el `esIdentificador` que ya existe en `ronda.ts:18-20`: se reutiliza, no se duplica.
- `validarRonda` y `textoDeRonda` **no cambian de comportamiento** (el diálogo sigue validando una ronda con
  responsable). `LARGO_MAXIMO_RESPONSABLE` se conserva.
- En esta tarea no se tocan los comentarios de cabecera (van en la Tarea 4).

Test (escribir primero; archivo completo de `resources/js/terreno/lib/inventario/ronda.test.ts`):

```ts
import { describe, expect, it } from 'vitest';
import { depurarRondaGuardada, rondaParaGuardar, textoDeRonda, validarRonda } from './ronda';

const direcciones = [{ id: 1, nombre: 'Dirección A' }, { id: 2, nombre: 'Dirección B' }];
const recintos = [{ id: 10, nombre: 'Sala 1', direccionId: 1 }, { id: 20, nombre: 'Bodega', direccionId: 2 }];

describe('validarRonda', () => {
    it('acepta un recinto de la dirección elegida', () => {
        expect(validarRonda({ direccionId: 1, recintoId: 10, responsable: '  Jefatura sintética ' }, recintos))
            .toEqual({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' });
    });

    it.each([
        [{ direccionId: 1, recintoId: 20, responsable: '' }],
        [{ direccionId: 1, recintoId: 99, responsable: '' }],
        [{ direccionId: '1', recintoId: 10 }],
        ['ronda'],
        [null],
    ])('rechaza %j', (valor) => {
        expect(validarRonda(valor, recintos)).toBeNull();
    });

    it('al encargado no le deja salir de su dirección', () => {
        expect(validarRonda({ direccionId: 2, recintoId: 20, responsable: '' }, recintos, 1)).toBeNull();
        expect(validarRonda({ direccionId: 1, recintoId: 10, responsable: '' }, recintos, 1)).not.toBeNull();
    });

    it('recorta el responsable a 160', () => {
        expect(validarRonda({ direccionId: 1, recintoId: 10, responsable: 'x'.repeat(300) }, recintos)?.responsable.length).toBe(160);
    });

    it('arma el texto del chip', () => {
        expect(textoDeRonda({ direccionId: 1, recintoId: 10, responsable: '' }, direcciones, recintos)).toBe('Dirección A · Sala 1');
        expect(textoDeRonda({ direccionId: 1, recintoId: 10, responsable: 'Jefatura' }, direcciones, recintos)).toBe('Dirección A · Sala 1 · Jefatura');
    });
});

describe('rondaParaGuardar', () => {
    it('deja solo la dirección y el recinto: el responsable no va al teléfono', () => {
        const paraGuardar = rondaParaGuardar({ direccionId: 1, recintoId: 10, responsable: 'Persona Sintética' });

        expect(paraGuardar).toEqual({ direccionId: 1, recintoId: 10 });
        expect(Object.keys(paraGuardar).sort()).toEqual(['direccionId', 'recintoId']);
        expect(JSON.stringify(paraGuardar)).not.toContain('Persona Sintética');
    });

    it('tampoco deja pasar otro campo que venga colado', () => {
        const conDeMas = { direccionId: 1, recintoId: 10, responsable: '', nota: 'x' } as unknown as Parameters<typeof rondaParaGuardar>[0];

        expect(Object.keys(rondaParaGuardar(conDeMas)).sort()).toEqual(['direccionId', 'recintoId']);
    });
});

describe('depurarRondaGuardada', () => {
    it('a una ronda vieja le quita el responsable y avisa que hay que reescribirla', () => {
        expect(depurarRondaGuardada({ direccionId: 1, recintoId: 10, responsable: 'Persona Sintética' }))
            .toEqual({ valor: { direccionId: 1, recintoId: 10 }, cambio: true });
    });

    it('la quita aunque el responsable guardado esté vacío: el campo no debe existir', () => {
        expect(depurarRondaGuardada({ direccionId: 1, recintoId: 10, responsable: '' }))
            .toEqual({ valor: { direccionId: 1, recintoId: 10 }, cambio: true });
    });

    it('quita cualquier campo que no sea la dirección o el recinto', () => {
        expect(depurarRondaGuardada({ direccionId: 1, recintoId: 10, nota: 'x' }))
            .toEqual({ valor: { direccionId: 1, recintoId: 10 }, cambio: true });
    });

    it('una ronda ya limpia queda igual y no pide reescritura', () => {
        const limpia = { direccionId: 1, recintoId: 10 };

        expect(depurarRondaGuardada(limpia)).toEqual({ valor: limpia, cambio: false });
    });

    it.each([
        [{ responsable: 'Persona Sintética' }],
        [{ direccionId: '1', recintoId: 10, responsable: 'Persona Sintética' }],
        [{ direccionId: 1, recintoId: -3, responsable: 'Persona Sintética' }],
    ])('si trae campos de más y no se puede rescatar, se borra: %j', (valor) => {
        expect(depurarRondaGuardada(valor)).toEqual({ valor: null, cambio: true });
    });

    it.each([[null], [undefined], ['ronda'], [7], [[1, 10]]])('lo que no es un objeto de ronda no se toca: %j', (valor) => {
        expect(depurarRondaGuardada(valor)).toEqual({ valor, cambio: false });
    });
});
```

Verificación:

```bash
# antes de tocar ronda.ts (debe fallar: las funciones no existen)
bash $S/verificar.sh inv-responsable-memoria 1 --rojo 'npx vitest run resources/js/terreno/lib/inventario/ronda.test.ts'
# después
bash $S/verificar.sh inv-responsable-memoria 1 'npx vitest run resources/js/terreno/lib/inventario/ronda.test.ts'
bash $S/verificar.sh inv-responsable-memoria 1 'npx tsc --noEmit'
```

Salida esperada: rojo con `rondaParaGuardar is not a function` / `depurarRondaGuardada is not a function` (14 pruebas
fallan); después `Test Files 1 passed`, `Tests 23 passed`; `tsc` sin salida y código 0.

Criterios de aceptación:

- `rondaParaGuardar` devuelve un objeto con exactamente dos claves aunque le llegue un campo colado.
- `depurarRondaGuardada` cumple la tabla del contrato, incluido `responsable: ''` (el campo no debe existir).
- Las 9 pruebas que ya existían siguen verdes sin modificarse.

## Tarea 2

**El responsable vive en la memoria del módulo y se borra al salir.**

Archivos:

- `resources/js/terreno/lib/inventario/responsableEnMemoria.ts` (nuevo)
- `resources/js/terreno/lib/inventario/responsableEnMemoria.test.ts` (nuevo, el de abajo)
- `resources/js/terreno/lib/colaOffline.ts` (modificar `salir`, `colaOffline.ts:335-337`, y su import en `:48`)

Contratos (`responsableEnMemoria.ts`; el módulo **no importa nada**):

```ts
/** Anota el responsable de esa persona en esa sala. Guarda UNO solo: reemplaza al anterior. `''` lo borra. */
export function recordarResponsable(userId: number, recintoId: number, responsable: string): void;

/** El anotado para esa persona Y esa sala; `''` si no hay, si es de otra persona o de otra sala. */
export function responsableRecordado(userId: number, recintoId: number): string;

/** Vacía la memoria. */
export function olvidarResponsable(): void;
```

- El estado es una variable `let` de módulo (`{ userId, recintoId, responsable } | null`). Prohibido cualquier
  almacenamiento del navegador (`localStorage`, `sessionStorage`, IndexedDB, cookies, Cache API), la URL,
  `history.state`, `window.name` y cualquier propiedad colgada de `window`/`globalThis`.
- La cabecera del archivo explica el porqué: dato personal de un tercero, minimización (Ley 21.719), se pierde al
  recargar y al cerrar sesión, y por qué es de módulo y no un `useState` (Diagnóstico 5).
- `salir(userId)` en `colaOffline.ts` llama a `olvidarResponsable()` **como primera instrucción, antes del `await`**
  del borrado de bases, y sigue sin rechazar nunca. Se actualiza su comentario para decirlo.

Test (escribir primero; archivo completo de `resources/js/terreno/lib/inventario/responsableEnMemoria.test.ts`):

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { salir } from '../colaOffline';
import { olvidarResponsable, recordarResponsable, responsableRecordado } from './responsableEnMemoria';

beforeEach(() => {
    olvidarResponsable();
});

afterEach(() => {
    vi.resetModules();
});

describe('el responsable de la sala, solo en memoria', () => {
    it('sin haber anotado nada, no hay responsable', () => {
        expect(responsableRecordado(7, 10)).toBe('');
    });

    it('recuerda el que se anotó para esa persona y esa sala', () => {
        recordarResponsable(7, 10, 'Jefatura sintética');

        expect(responsableRecordado(7, 10)).toBe('Jefatura sintética');
    });

    it('no se lo muestra a otra persona ni lo arrastra a otra sala', () => {
        recordarResponsable(7, 10, 'Jefatura sintética');

        expect(responsableRecordado(8, 10)).toBe('');
        expect(responsableRecordado(7, 20)).toBe('');
    });

    it('guarda uno solo: anotar otra sala reemplaza al anterior', () => {
        recordarResponsable(7, 10, 'Jefatura sintética');
        recordarResponsable(7, 20, 'Bodega sintética');

        expect(responsableRecordado(7, 10)).toBe('');
        expect(responsableRecordado(7, 20)).toBe('Bodega sintética');
    });

    it('anotarlo vacío lo borra', () => {
        recordarResponsable(7, 10, 'Jefatura sintética');
        recordarResponsable(7, 10, '');

        expect(responsableRecordado(7, 10)).toBe('');
    });

    it('olvidarResponsable lo borra', () => {
        recordarResponsable(7, 10, 'Jefatura sintética');
        olvidarResponsable();

        expect(responsableRecordado(7, 10)).toBe('');
    });

    it('no escribe en ningún almacenamiento del navegador', () => {
        const escribir = vi.spyOn(Storage.prototype, 'setItem');

        recordarResponsable(7, 10, 'Jefatura sintética');

        expect(escribir).not.toHaveBeenCalled();
        expect(JSON.stringify({ ...localStorage })).not.toContain('Jefatura');
        expect(JSON.stringify({ ...sessionStorage })).not.toContain('Jefatura');
        expect(document.cookie).not.toContain('Jefatura');
    });

    it('se pierde al recargar: un módulo recién cargado parte vacío', async () => {
        recordarResponsable(7, 10, 'Jefatura sintética');

        // Recargar la página vuelve a evaluar el módulo; esto es lo mismo.
        vi.resetModules();
        const recargado = await import('./responsableEnMemoria');

        expect(recargado.responsableRecordado(7, 10)).toBe('');
    });

    it('cerrar sesión lo borra aunque la página no se recargue', async () => {
        recordarResponsable(7, 10, 'Jefatura sintética');

        await salir(7);

        expect(responsableRecordado(7, 10)).toBe('');
    });
});
```

Verificación:

```bash
# antes de crear responsableEnMemoria.ts (debe fallar: el módulo no existe)
bash $S/verificar.sh inv-responsable-memoria 2 --rojo 'npx vitest run resources/js/terreno/lib/inventario/responsableEnMemoria.test.ts'
# después
bash $S/verificar.sh inv-responsable-memoria 2 'npx vitest run resources/js/terreno/lib/inventario/responsableEnMemoria.test.ts resources/js/terreno/lib/colaOffline.test.ts'
bash $S/verificar.sh inv-responsable-memoria 2 'npx tsc --noEmit'
```

Salida esperada: rojo con `Failed to resolve import "./responsableEnMemoria"`; después `Test Files 2 passed`, 0 fallos;
`tsc` código 0.

Criterios de aceptación:

- Los 9 casos del test pasan, incluido «se pierde al recargar» (módulo recién evaluado parte vacío) y «cerrar sesión
  lo borra» (`await salir(7)` en jsdom, sin IndexedDB, no rechaza).
- `colaOffline.test.ts` sigue verde sin modificarse.
- `responsableEnMemoria.ts` no tiene ningún `import`.

## Tarea 3

**El hook persiste la ronda sin responsable, migra la vieja y une el responsable de la memoria.**

Archivos:

- `resources/js/terreno/hooks/useInventarioLocal.ts` (modificar)
- `resources/js/terreno/hooks/useInventarioLocal.test.ts` (reemplazar por el de abajo)

Cambios exactos en `useInventarioLocal.ts`:

1. **Carga** (hoy `:70`): lo leído con `leerSinFallar(userId, 'ronda')` pasa por `depurarRondaGuardada`. Si
   `cambio` es `true`, se hace `await guardarEstado(userId, 'ronda', valor)` dentro de un `try/catch` que no propaga
   (si falla, se reintenta en la próxima carga). Esto ocurre **antes** del primer `aplicar(...)` y **sin depender**
   de que haya bootstrap ni señal. De ahí en adelante solo se usa el `valor` depurado: el `responsable` leído del
   disco **nunca** llega a `setRonda`, a un log ni a la memoria.
2. **Estado** (hoy `:79`): si `validarRonda(valorDepurado, …)` da una ronda, se publica
   `{ ...valida, responsable: responsableRecordado(userId, valida.recintoId) }`; si da `null`, `null`.
3. **`fijarRonda`** (hoy `:127-130`): tras validar, `setRonda(valida)`,
   `recordarResponsable(userId, valida.recintoId, valida.responsable)` y
   `guardarEstado(userId, 'ronda', rondaParaGuardar(valida))`. Una ronda inválida sigue sin cambiar nada (ni estado,
   ni memoria, ni disco).
4. La firma pública `EstadoInventarioLocal` no cambia (`fijarRonda: (ronda: Ronda) => Promise<void>`).

Test (escribir primero; archivo completo de `resources/js/terreno/hooks/useInventarioLocal.test.ts`):

```ts
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { guardarEstado, leerEstado } from '../lib/inventario/colaInventario';
import { descargarBootstrap } from '../lib/inventario/apiInventario';
import { olvidarResponsable } from '../lib/inventario/responsableEnMemoria';
import { useInventarioLocal } from './useInventarioLocal';

let contexto: { modo: string | null; puedeCrear: boolean; direccion: { id: number; nombre: string } | null } = { modo: 'ronda', puedeCrear: true, direccion: null };

vi.mock('@inertiajs/react', () => ({ usePage: () => ({ props: { auth: { usuario: { id: 7, nombre: 'x' } }, inventario: contexto } }) }));
vi.mock('../lib/inventario/colaInventario', async (o) => ({ ...(await o<typeof import('../lib/inventario/colaInventario')>()), leerEstado: vi.fn(), guardarEstado: vi.fn() }));
vi.mock('../lib/inventario/apiInventario', async (o) => ({ ...(await o<typeof import('../lib/inventario/apiInventario')>()), descargarBootstrap: vi.fn() }));

const guardado = { direcciones: [{ id: 1, nombre: 'A' }, { id: 2, nombre: 'B' }], recintos: [{ id: 10, nombre: 'S1', direccionId: 1 }, { id: 20, nombre: 'S2', direccionId: 2 }], indice: {}, descargadoEn: '2026-11-25T10:00:00.000Z' };

beforeEach(() => {
    vi.clearAllMocks();
    contexto = { modo: 'ronda', puedeCrear: true, direccion: null };
    vi.mocked(guardarEstado).mockResolvedValue(undefined);
    // Cada prueba parte como una página recién cargada: sin responsable en memoria.
    olvidarResponsable();
});

/** Lo que se escribió en el teléfono bajo la clave `ronda`, en orden. */
function rondasEscritas(): unknown[] {
    return vi.mocked(guardarEstado).mock.calls.filter(([, clave]) => clave === 'ronda').map(([, , valor]) => valor);
}

describe('useInventarioLocal', () => {
    it('sin señal usa el bootstrap y la ronda guardados', async () => {
        vi.spyOn(navigator, 'onLine', 'get').mockReturnValue(false);
        vi.mocked(leerEstado).mockImplementation(async (_u, clave) => (clave === 'bootstrap' ? guardado : { direccionId: 1, recintoId: 10 }) as never);
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));
        expect(result.current.bootstrap?.recintos).toHaveLength(2);
        expect(result.current.ronda?.recintoId).toBe(10);
        expect(descargarBootstrap).not.toHaveBeenCalled();
    });

    it('con señal descarga, guarda y descarta la ronda que ya no vale', async () => {
        vi.spyOn(navigator, 'onLine', 'get').mockReturnValue(true);
        vi.mocked(leerEstado).mockImplementation(async (_u, clave) => (clave === 'bootstrap' ? guardado : { direccionId: 2, recintoId: 20 }) as never);
        vi.mocked(descargarBootstrap).mockResolvedValue({ ...guardado, recintos: [guardado.recintos[0]], descargadoEn: '2026-11-26T10:00:00.000Z' });
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.bootstrap?.descargadoEn).toBe('2026-11-26T10:00:00.000Z'));
        expect(guardarEstado).toHaveBeenCalledWith(7, 'bootstrap', expect.objectContaining({ descargadoEn: '2026-11-26T10:00:00.000Z' }));
        expect(result.current.ronda).toBeNull();
    });

    it('al encargado no le acepta una ronda de otra dirección', async () => {
        contexto = { modo: 'direccion_fija', puedeCrear: true, direccion: { id: 1, nombre: 'A' } };
        vi.spyOn(navigator, 'onLine', 'get').mockReturnValue(false);
        vi.mocked(leerEstado).mockImplementation(async (_u, clave) => (clave === 'bootstrap' ? guardado : null) as never);
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        await act(async () => { await result.current.fijarRonda({ direccionId: 2, recintoId: 20, responsable: '' }); });
        expect(result.current.ronda).toBeNull();
        expect(guardarEstado).not.toHaveBeenCalledWith(7, 'ronda', expect.anything());

        await act(async () => { await result.current.fijarRonda({ direccionId: 1, recintoId: 10, responsable: '' }); });
        expect(result.current.ronda?.recintoId).toBe(10);
        expect(rondasEscritas()).toEqual([{ direccionId: 1, recintoId: 10 }]);
    });
});

describe('el responsable de la sala no se guarda en el teléfono', () => {
    const sinSenal = (ronda: unknown, bootstrap: unknown = guardado) => {
        vi.spyOn(navigator, 'onLine', 'get').mockReturnValue(false);
        vi.mocked(leerEstado).mockImplementation(async (_u, clave) => (clave === 'bootstrap' ? bootstrap : ronda) as never);
    };

    it('al fijar la ronda persiste solo dirección y recinto, y el responsable queda en la sesión', async () => {
        sinSenal(null);
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        await act(async () => { await result.current.fijarRonda({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' }); });

        expect(result.current.ronda).toEqual({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' });
        expect(rondasEscritas()).toEqual([{ direccionId: 1, recintoId: 10 }]);
        expect(JSON.stringify(vi.mocked(guardarEstado).mock.calls)).not.toContain('Jefatura');
    });

    it('al pasar a otra pantalla (el hook se monta de nuevo) el responsable sigue, releyendo una ronda sin él', async () => {
        sinSenal(null);
        const primera = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(primera.result.current.cargando).toBe(false));
        await act(async () => { await primera.result.current.fijarRonda({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' }); });
        primera.unmount();

        // La otra pantalla relee del teléfono exactamente lo que se escribió.
        sinSenal(rondasEscritas()[0]);
        const segunda = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(segunda.result.current.cargando).toBe(false));

        expect(segunda.result.current.ronda).toEqual({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' });
    });

    it('al recargar la página el responsable se pierde y la ronda sigue', async () => {
        sinSenal(null);
        const primera = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(primera.result.current.cargando).toBe(false));
        await act(async () => { await primera.result.current.fijarRonda({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' }); });
        primera.unmount();

        // Recargar vacía la memoria del módulo (lo prueba responsableEnMemoria.test.ts).
        olvidarResponsable();
        sinSenal(rondasEscritas()[0]);
        const recargada = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(recargada.result.current.cargando).toBe(false));

        expect(recargada.result.current.ronda).toEqual({ direccionId: 1, recintoId: 10, responsable: '' });
    });

    it('cambiar de sala sin anotar responsable no arrastra el de la sala anterior', async () => {
        sinSenal(null);
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        await act(async () => { await result.current.fijarRonda({ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' }); });
        await act(async () => { await result.current.fijarRonda({ direccionId: 2, recintoId: 20, responsable: '' }); });

        expect(result.current.ronda).toEqual({ direccionId: 2, recintoId: 20, responsable: '' });
    });

    it('migra una ronda vieja: descarta su responsable y la reescribe sin él', async () => {
        sinSenal({ direccionId: 1, recintoId: 10, responsable: 'Persona Sintética' });
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        expect(result.current.ronda).toEqual({ direccionId: 1, recintoId: 10, responsable: '' });
        expect(rondasEscritas()).toEqual([{ direccionId: 1, recintoId: 10 }]);
        expect(JSON.stringify(vi.mocked(guardarEstado).mock.calls)).not.toContain('Persona Sintética');
    });

    it('migra la ronda vieja aunque no haya recintos en el teléfono para validarla', async () => {
        sinSenal({ direccionId: 1, recintoId: 10, responsable: 'Persona Sintética' }, null);
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        expect(result.current.ronda).toBeNull();
        expect(rondasEscritas()).toEqual([{ direccionId: 1, recintoId: 10 }]);
    });

    it('una ronda vieja que no se puede rescatar se borra del teléfono', async () => {
        sinSenal({ responsable: 'Persona Sintética' });
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        expect(result.current.ronda).toBeNull();
        expect(rondasEscritas()).toEqual([null]);
    });

    it('una ronda ya limpia no se reescribe', async () => {
        sinSenal({ direccionId: 1, recintoId: 10 });
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        expect(result.current.ronda).toEqual({ direccionId: 1, recintoId: 10, responsable: '' });
        expect(rondasEscritas()).toEqual([]);
    });

    it('si la reescritura falla, la pantalla sigue y el responsable viejo no se usa', async () => {
        sinSenal({ direccionId: 1, recintoId: 10, responsable: 'Persona Sintética' });
        vi.mocked(guardarEstado).mockRejectedValue(new Error('sin espacio'));
        const { result } = renderHook(() => useInventarioLocal());
        await waitFor(() => expect(result.current.cargando).toBe(false));

        expect(result.current.ronda).toEqual({ direccionId: 1, recintoId: 10, responsable: '' });
    });
});
```

Verificación:

```bash
# antes de tocar el hook (debe fallar)
bash $S/verificar.sh inv-responsable-memoria 3 --rojo 'npx vitest run resources/js/terreno/hooks/useInventarioLocal.test.ts'
# después
bash $S/verificar.sh inv-responsable-memoria 3 'npx vitest run resources/js/terreno/hooks/useInventarioLocal.test.ts'
bash $S/verificar.sh inv-responsable-memoria 3 'npx tsc --noEmit'
```

Salida esperada: rojo en las pruebas de persistencia y migración (hoy se escribe
`{ direccionId, recintoId, responsable }`); después `Test Files 1 passed`, `Tests 12 passed`; `tsc` código 0.

Criterios de aceptación:

- Persistir y releer: lo escrito bajo `ronda` es exactamente `{ direccionId, recintoId }`; ninguna llamada a
  `guardarEstado` contiene el texto del responsable.
- Sesión: tras desmontar y montar el hook (otra pantalla) el responsable sigue; tras vaciar la memoria (recarga) la
  ronda sigue y el responsable es `''`.
- Migración: ronda vieja → se reescribe sin `responsable` (aun sin bootstrap), la irrecuperable se borra (`null`),
  la limpia no se reescribe, y un fallo al reescribir no rompe la pantalla.
- Cambiar de sala sin anotar responsable no arrastra el de la sala anterior.

## Tarea 4

**La etiqueta dice la verdad, el chip muestra el responsable durante la sesión, y la documentación queda al día.**

Archivos:

- `resources/js/terreno/components/inventario/EncabezadoInventario.tsx` (modificar)
- `resources/js/terreno/components/inventario/EncabezadoInventario.test.tsx` (reemplazar por el de abajo)
- `resources/js/terreno/components/inventario/EncabezadoInventario.sesion.test.tsx` (nuevo, el de abajo)
- Solo comentarios: `resources/js/terreno/lib/inventario/ronda.ts` (cabecera `:1-11`),
  `resources/js/terreno/hooks/useInventarioLocal.ts` (cabecera `:1-12` y el doc de `fijarRonda`),
  `resources/js/terreno/lib/colaOffline.ts` (`:117-120`), `resources/js/terreno/lib/inventario/captura.ts` (`:9-10`)
- `CHANGELOG.md` (una entrada bajo `## Sin publicar`)

Cambios:

1. `EncabezadoInventario.tsx:138`: la etiqueta pasa a ser exactamente `Responsable de la sala (no se guarda)`.
   Nada más cambia en el componente: sigue recibiendo `ronda` por props y mostrando el responsable en el chip
   (`textoDeRonda`) y como valor inicial del diálogo. El componente **no** importa `responsableEnMemoria`.
2. Comentarios: que digan lo que ahora pasa — el responsable no se escribe en el teléfono ni viaja a la API; vive en
   la memoria de la página, se pierde al recargar y al cerrar sesión; en IndexedDB quedan solo dirección y recinto.
   En `colaOffline.ts:117-120` se quita «—que puede llevar el nombre de un responsable—».
3. `CHANGELOG.md`, bajo `## Sin publicar`, una subsección corta (qué cambió y por qué: minimización, Ley 21.719;
   la ronda guardada antes se limpia sola al abrir Inventario o Captura; al cerrar sesión se borra todo como antes).

Tests (escribir primero).

Archivo completo de `resources/js/terreno/components/inventario/EncabezadoInventario.test.tsx`:

```tsx
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { EncabezadoInventario } from './EncabezadoInventario';

const direcciones = [{ id: 1, nombre: 'Dirección A' }, { id: 2, nombre: 'Dirección B' }];
const recintos = [{ id: 10, nombre: 'Sala 1', direccionId: 1 }, { id: 11, nombre: 'Sala 2', direccionId: 1 }, { id: 20, nombre: 'Bodega', direccionId: 2 }];

describe('EncabezadoInventario', () => {
    it('sin acceso al inventario no pinta nada', () => {
        const { container } = render(<EncabezadoInventario contexto={{ modo: null, puedeCrear: false, direccion: null }} direcciones={direcciones} recintos={recintos} ronda={null} onCambiar={vi.fn()} />);
        expect(container.textContent).toBe('');
    });

    it('el encargado ve su dirección fija y solo sus recintos', () => {
        const onCambiar = vi.fn();
        render(<EncabezadoInventario contexto={{ modo: 'direccion_fija', puedeCrear: true, direccion: { id: 1, nombre: 'Dirección A' } }} direcciones={direcciones} recintos={recintos} ronda={null} onCambiar={onCambiar} />);
        expect(screen.getByText('Dirección: Dirección A')).toBeTruthy();
        const select = screen.getByLabelText('Recinto') as HTMLSelectElement;
        const nombres = Array.from(select.options).map((o) => o.textContent);
        expect(nombres).toContain('Sala 1');
        expect(nombres).not.toContain('Bodega');
        fireEvent.change(select, { target: { value: '11' } });
        expect(onCambiar).toHaveBeenCalledWith({ direccionId: 1, recintoId: 11, responsable: '' });
    });

    it('el auditor fija la ronda en un diálogo y no puede guardar un recinto de otra dirección', async () => {
        const onCambiar = vi.fn();
        render(<EncabezadoInventario contexto={{ modo: 'ronda', puedeCrear: true, direccion: null }} direcciones={direcciones} recintos={recintos} ronda={null} onCambiar={onCambiar} />);
        fireEvent.click(screen.getByRole('button', { name: 'Fijar ronda' }));
        const dialogo = await screen.findByRole('dialog');
        expect(dialogo).toBeTruthy();

        fireEvent.click(screen.getByRole('button', { name: 'Guardar' }));
        expect(screen.getByRole('alert').textContent).toContain('Elige una dirección y un recinto de esa dirección.');
        expect(onCambiar).not.toHaveBeenCalled();

        fireEvent.change(screen.getByLabelText('Dirección'), { target: { value: '2' } });
        const opcionesRecinto = Array.from((screen.getByLabelText('Recinto') as HTMLSelectElement).options).map((o) => o.textContent);
        expect(opcionesRecinto).not.toContain('Sala 1');
        fireEvent.change(screen.getByLabelText('Recinto'), { target: { value: '20' } });
        fireEvent.change(screen.getByLabelText('Responsable de la sala (no se guarda)'), { target: { value: 'Jefatura sintética' } });
        fireEvent.click(screen.getByRole('button', { name: 'Guardar' }));

        expect(onCambiar).toHaveBeenCalledWith({ direccionId: 2, recintoId: 20, responsable: 'Jefatura sintética' });
        await waitFor(() => expect(screen.queryByRole('dialog')).toBeNull());
    });

    it('con ronda fijada muestra el chip con su texto y se cierra con Esc', async () => {
        render(<EncabezadoInventario contexto={{ modo: 'ronda', puedeCrear: true, direccion: null }} direcciones={direcciones} recintos={recintos} ronda={{ direccionId: 1, recintoId: 10, responsable: '' }} onCambiar={vi.fn()} />);
        const chip = screen.getByRole('button', { name: 'Cambiar la ronda: Dirección A · Sala 1' });
        fireEvent.click(chip);
        const dialogo = await screen.findByRole('dialog');
        fireEvent.keyDown(dialogo, { key: 'Escape' });
        await waitFor(() => expect(screen.queryByRole('dialog')).toBeNull());
    });

    it('el chip muestra el responsable de la sesión y el diálogo parte con él', async () => {
        render(<EncabezadoInventario contexto={{ modo: 'ronda', puedeCrear: true, direccion: null }} direcciones={direcciones} recintos={recintos} ronda={{ direccionId: 1, recintoId: 10, responsable: 'Jefatura sintética' }} onCambiar={vi.fn()} />);
        fireEvent.click(screen.getByRole('button', { name: 'Cambiar la ronda: Dirección A · Sala 1 · Jefatura sintética' }));
        await screen.findByRole('dialog');
        expect((screen.getByLabelText('Responsable de la sala (no se guarda)') as HTMLInputElement).value).toBe('Jefatura sintética');
    });

    it('la etiqueta ya no promete que el dato queda en el teléfono', async () => {
        render(<EncabezadoInventario contexto={{ modo: 'ronda', puedeCrear: true, direccion: null }} direcciones={direcciones} recintos={recintos} ronda={null} onCambiar={vi.fn()} />);
        fireEvent.click(screen.getByRole('button', { name: 'Fijar ronda' }));
        const dialogo = await screen.findByRole('dialog');
        expect(dialogo.textContent).toContain('Responsable de la sala (no se guarda)');
        expect(dialogo.textContent).not.toContain('queda en este teléfono');
    });
});
```

Archivo completo de `resources/js/terreno/components/inventario/EncabezadoInventario.sesion.test.tsx`:

```tsx
/*
 * El encabezado con el hook de verdad: lo que ve la persona en el chip durante
 * la sesión y lo que queda escrito en el teléfono. El «teléfono» es un Map que
 * hace de almacén `estado` de IndexedDB.
 */
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { useInventarioLocal } from '../../hooks/useInventarioLocal';
import { guardarEstado, leerEstado } from '../../lib/inventario/colaInventario';
import { olvidarResponsable } from '../../lib/inventario/responsableEnMemoria';
import { EncabezadoInventario } from './EncabezadoInventario';

vi.mock('@inertiajs/react', () => ({ usePage: () => ({ props: { auth: { usuario: { id: 7, nombre: 'x' } }, inventario: { modo: 'ronda', puedeCrear: true, direccion: null } } }) }));
vi.mock('../../lib/inventario/colaInventario', async (o) => ({ ...(await o<typeof import('../../lib/inventario/colaInventario')>()), leerEstado: vi.fn(), guardarEstado: vi.fn() }));

const bootstrap = { direcciones: [{ id: 1, nombre: 'Dirección A' }, { id: 2, nombre: 'Dirección B' }], recintos: [{ id: 10, nombre: 'Sala 1', direccionId: 1 }, { id: 20, nombre: 'Bodega', direccionId: 2 }], indice: {}, descargadoEn: '2026-11-25T10:00:00.000Z' };

let telefono: Map<string, unknown>;

function Pantalla() {
    const local = useInventarioLocal();

    if (local.cargando) {
        return null;
    }

    return (
        <EncabezadoInventario
            contexto={{ modo: 'ronda', puedeCrear: true, direccion: null }}
            direcciones={local.bootstrap?.direcciones ?? []}
            recintos={local.bootstrap?.recintos ?? []}
            ronda={local.ronda}
            onCambiar={local.fijarRonda}
        />
    );
}

beforeEach(() => {
    olvidarResponsable();
    telefono = new Map<string, unknown>([['bootstrap', bootstrap]]);
    vi.spyOn(navigator, 'onLine', 'get').mockReturnValue(false);
    vi.mocked(leerEstado).mockImplementation(async (_u, clave) => (telefono.get(clave) ?? null) as never);
    vi.mocked(guardarEstado).mockImplementation(async (_u, clave, valor) => {
        if (valor === null) {
            telefono.delete(clave);
        } else {
            // Como IndexedDB: guarda una copia, no la referencia.
            telefono.set(clave, structuredClone(valor));
        }
    });
});

describe('el responsable de la sala en el chip', () => {
    it('se ve mientras dura la sesión, no queda en el teléfono y se pierde al recargar', async () => {
        const primera = render(<Pantalla />);

        fireEvent.click(await screen.findByRole('button', { name: 'Fijar ronda' }));
        await screen.findByRole('dialog');
        fireEvent.change(screen.getByLabelText('Dirección'), { target: { value: '1' } });
        fireEvent.change(screen.getByLabelText('Recinto'), { target: { value: '10' } });
        fireEvent.change(screen.getByLabelText('Responsable de la sala (no se guarda)'), { target: { value: 'Jefatura sintética' } });
        fireEvent.click(screen.getByRole('button', { name: 'Guardar' }));

        // En la sesión: el chip lo muestra.
        expect(await screen.findByRole('button', { name: 'Cambiar la ronda: Dirección A · Sala 1 · Jefatura sintética' })).toBeTruthy();

        // En el teléfono: dirección y recinto, nada más.
        await waitFor(() => expect(telefono.get('ronda')).toEqual({ direccionId: 1, recintoId: 10 }));
        expect(JSON.stringify([...telefono.values()])).not.toContain('Jefatura');

        // Otra pantalla del inventario (sin recargar): el chip lo sigue mostrando.
        primera.unmount();
        const segunda = render(<Pantalla />);
        expect(await screen.findByRole('button', { name: 'Cambiar la ronda: Dirección A · Sala 1 · Jefatura sintética' })).toBeTruthy();

        // Recarga: la memoria parte vacía; la ronda sigue, el responsable no.
        segunda.unmount();
        olvidarResponsable();
        render(<Pantalla />);
        expect(await screen.findByRole('button', { name: 'Cambiar la ronda: Dirección A · Sala 1' })).toBeTruthy();
        expect(document.body.textContent).not.toContain('Jefatura');
    });

    it('una ronda vieja con responsable se muestra sin él y queda reescrita en el teléfono', async () => {
        telefono.set('ronda', { direccionId: 1, recintoId: 10, responsable: 'Persona Sintética' });

        render(<Pantalla />);

        expect(await screen.findByRole('button', { name: 'Cambiar la ronda: Dirección A · Sala 1' })).toBeTruthy();
        expect(document.body.textContent).not.toContain('Persona Sintética');
        expect(telefono.get('ronda')).toEqual({ direccionId: 1, recintoId: 10 });
        expect(JSON.stringify([...telefono.values()])).not.toContain('Persona Sintética');
    });
});
```

Verificación:

```bash
# antes de cambiar la etiqueta (debe fallar: no existe el label «(no se guarda)»)
bash $S/verificar.sh inv-responsable-memoria 4 --rojo 'npx vitest run resources/js/terreno/components/inventario/EncabezadoInventario.test.tsx resources/js/terreno/components/inventario/EncabezadoInventario.sesion.test.tsx'
# después
bash $S/verificar.sh inv-responsable-memoria 4 'npx vitest run resources/js/terreno/components/inventario/EncabezadoInventario.test.tsx resources/js/terreno/components/inventario/EncabezadoInventario.sesion.test.tsx'
bash $S/verificar.sh inv-responsable-memoria 4 'npx tsc --noEmit'
```

Salida esperada: rojo con `Unable to find a label with the text of: Responsable de la sala (no se guarda)` (4 pruebas
fallan); después `Test Files 2 passed`, `Tests 8 passed`; `tsc` código 0.

Cierre (tarea `final`):

```bash
bash $S/verificar.sh inv-responsable-memoria final '~/bin/carga-segura inv-resp -- npx vitest run resources/js/terreno'
bash $S/verificar.sh inv-responsable-memoria final 'npx tsc --noEmit'
bash $S/verificar.sh inv-responsable-memoria final 'red-team-fuzzer .'
bash $S/verificar.sh inv-responsable-memoria final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `resources/js/terreno` completo con 0 archivos y 0 pruebas fallidas (hoy hay un archivo que se
omite solo; sigue omitido), `tsc` 0 y los dos escáneres en 0. `carga-segura` se usa con su cupo por defecto: **no** se le pasa ni se exporta ningún `CARGA_MAX_*`.

Criterios de aceptación:

- El chip muestra «Dirección · Recinto · Responsable» mientras dura la sesión (también al pasar a otra pantalla) y
  «Dirección · Recinto» después de recargar.
- En el «teléfono» de la prueba, la clave `ronda` es `{ direccionId, recintoId }` y ningún valor guardado contiene
  el responsable; una ronda vieja se ve sin responsable y queda reescrita.
- La cadena «solo queda en este teléfono» no aparece en `resources/js/`.
- Ningún comentario de los archivos listados afirma que el responsable se guarda en el teléfono.

## Fuera de alcance

- Backend, API, Data classes, migraciones, rutas y tipos generados (`generated.d.ts`): no cambian.
- La cola de mutaciones (`colaInventario.ts`), el checklist, el OCR y `captura.ts` salvo su comentario.
- `EnlaceChecklist.tsx`, `FormularioDeCaptura.tsx`, `Captura.tsx`, `Escanear.tsx`, `CascaraTerreno.tsx` y sus tests:
  el tipo `Ronda` conserva `responsable`, así que no necesitan cambios.
- El modo encargado (`EncabezadoInventario.tsx:45-69`): no tiene campo de responsable y no se toca.
- Subir la versión de la base IndexedDB o agregar un `onupgradeneeded`: la migración es de un valor, no de esquema.
- Una migración al arrancar la app para quien **no** vuelve a abrir Inventario ni Captura: su ronda vieja se limpia
  al abrir una de esas pantallas o se borra entera al cerrar sesión (`basesQueSeBorran`). Queda anotado como riesgo
  residual para César, no se resuelve acá.
- E2E de Playwright: no existe un e2e de la ronda (Diagnóstico 9) y no se crea uno en este carril.
- `composer install`, `npm install`, `.githooks/`, `.env*`, `CARGA_MAX_*`, CI y despliegue. Sin push ni PR.

PLAN_LISTO
