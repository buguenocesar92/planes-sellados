# Plan: Seguridad — la sala siempre al día, aviso de denuncia nueva y patrullas en el tablero

Slug: `sala-al-dia-y-patrullas`. Base: `<<BASE>>` = la punta de `release/claude-integracion-3-20261117` (al escribir este plan, `b9b86651`). Se construye en una rama nueva que parte de ese commit, en su propio worktree. El diagnóstico se leyó en `/tmp/ai-worktrees/seguridad-integracion-3` (esa misma rama): si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: prueba en terreno del 18-nov-2026 en producción, desde un teléfono con la sala `/consola/sala` abierta. Cinco hallazgos, una tarea por cada uno.

## Diagnóstico

### A. La denuncia de las 08:06:40 no se vio hasta el pánico de las 08:09:50 — hipótesis CONFIRMADA en el código

El evento es el mismo para una denuncia y para un pánico: `App\Events\IncidenteCreado` (`app/Events/IncidenteCreado.php:38`, `ShouldBroadcastNow`), canal privado `central` (`:50`), nombre `incidente.creado` (`:55`). Lo emiten igual `RegistroDeDenunciaCiudadana` (`app/Services/Publico/RegistroDeDenunciaCiudadana.php:105`) y `RegistroDePanico` (`app/Services/Despacho/RegistroDePanico.php:115`). El servidor no distingue: el hueco está en el navegador.

El denunciante llenó el formulario en el MISMO teléfono, en otra pestaña: la pestaña de la sala quedó en segundo plano y el navegador le suspendió el WebSocket y los temporizadores. Un evento de Reverb que se emite mientras el socket está suspendido o cortado **no se repite**. Lo que hace hoy la sala para recuperarlo:

1. **Al volver a primer plano: nada.** `resources/js/consola/sala/useSalaEnVivo.ts` no escucha `visibilitychange`, `pageshow` ni `online` (no aparecen en el archivo). El único `visibilitychange` de la sala es el de `useSesionViva.ts:31-38`, que pide `GET /consola/sala/estado` cada 10 minutos **y descarta la respuesta** (`useSesionViva.ts:28`: `void pedir(url.current).catch(() => {})`): mantiene la sesión, no actualiza la sala.
2. **Al reconectar el socket: sólo si llegó a «caído».** `useSalaEnVivo.ts:302` reconcilia únicamente con `estuvoCaida || ultima === 'caido'`. «Caído» lo declara `echo.ts:220-225` con un `setTimeout` de 10 s que sólo se arma en los estados `unavailable`, `disconnected` o `failed` de Pusher (`echo.ts:220`). Una reconexión `connected → connecting → connected` no arma nada, y con la pestaña en segundo plano ese temporizador está congelado: al volver, Pusher reconecta en menos de 10 s, nunca se dice «caído» y **no se reconcilia**.
3. **Sondeo de respaldo en vivo: no existe.** Tras una consulta exitosa sólo se programa otra si la sala está en contingencia (`useSalaEnVivo.ts:187`: `if (esperaMs !== null && (enContingencia || resultado.tipo !== 'exito'))`). El test `useSalaEnVivo.test.tsx:224-226` lo fija a propósito («Con el éxito, fuera de contingencia, no se sigue consultando»).
4. **Por qué el pánico «destrabó» la denuncia.** `store.ts:265-290`: `incidente/creado` agrega la tarjeta y deja `necesitaReconciliar: true` (`:289`); el hook pide `GET /consola/sala/estado` con un rebote de 2 s (`useSalaEnVivo.ts:23`, `:246-248`) y esa respuesta trae TODO lo abierto, incluida la denuncia perdida tres minutos antes. Es exactamente lo observado, sin fallo de emisión ni pausa de Reverb.

Lo que ya protege contra peticiones solapadas y se reutiliza tal cual: `enVuelo` (`useSalaEnVivo.ts:132`, `:193`), el único temporizador (`:131`, `:246`), la generación que descarta respuestas viejas (`:197`, `:206`), la sesión vencida (`:137`, `:230`) y el bloqueo por 429 (`:228`).

### B. Una denuncia «Por confirmar» no suena ni avisa

- `resources/js/consola/sala/alertas.ts` sólo avisa por SLA y por pánico (`:85-90`: `esPanico`). Un `sin_confirmar` recién llegado no produce ninguna alerta hasta que pasa la mitad de su plazo.
- `resources/js/consola/sala/sonido.ts:81-104`: tres patrones (por vencer, vencido, pánico). Ninguno para «llegó un aviso».
- `resources/js/consola/pages/Sala.tsx:348-354`: bajo 1280 px (`xl:hidden`) hay tres pestañas («1 · Cola», «2 · Tablero», «3 · Mapa») y `:377-381` esconde la zona que no es la actual (`hidden`). Un aviso nuevo en la Cola es invisible si el operador está en Tablero o Mapa: lo único que cambia es el contador «Sin confirmar» de la barra (`BarraDeSala.tsx:384`), que no suena ni se anuncia.
- La preferencia de silencio existe y se respeta: `sonido.ts:106-112` (`leerPreferencia`), `Sala.tsx:157` (`conSonido`).

### C. «Al abrir turno no aparece la patrulla en el tablero»

- `resources/js/consola/components/sala/Tablero.tsx:144-146`: dos columnas de incidentes («Pendientes», «En curso»). Ninguna lista de patrullas.
- El turno recién abierto SÍ llega al navegador: `App\Events\TurnoActualizado` (`app/Events/TurnoActualizado.php:57`, `turno.actualizado`), `useSalaEnVivo.ts:333`, `store.ts:391-415` (lo guarda en `estado.patrullas`). Sólo se ve como marcador del mapa (y sólo si ya tiene GPS) y en el contador «Patrullas disponibles».
- `App\Data\Consola\Sala\PatrullaDeSalaData` (`app/Data/Consola/Sala/PatrullaDeSalaData.php:14-39`) trae: `turno_id`, `codigo`, `tipo`, `tipo_label`, `estado_despacho`, `estado_label`, `estado_despacho_para_mostrar`, `latitud`, `longitud`, `actualizado_en`, `incidente_id`, `en_panico`. **No trae tripulación** (ni nombres ni roles): es a propósito, identifica al MÓVIL y viaja también al muro por `central.muro` (`TurnoActualizado.php:36-38`, `:48-51`; `app/Data/Consola/Muro/MuroData.php:20-21`).

### D. El menú «Más» de la sala en el teléfono

- `resources/js/consola/components/sala/BarraDeSala.tsx:256-310` (`secundarios`) y `:357-373` (`MenuMas`): Escritorio, Panel, Métodos de verificación, tema, modo noche, sonido, pantalla completa y ayuda. No hay «Mi turno», «Eventos» ni «Salir».
- `resources/js/consola/components/ui/Marco.tsx:35-40` sí los tiene (`consola.mi_turno` con `view_any_incidente`, `consola.eventos` con `view_any_activity`) y la salida es `router.clearHistory()` + `router.post(ruta('salir'))` (`Marco.tsx:95-112`), dentro de un `<form>` (`:253-270`).
- La barra de pestañas (`Sala.tsx:348`) va en flujo: bajo 1280 px la columna entera se desplaza (`Sala.tsx:251`, `overflow-y-auto`) y las pestañas se van hacia arriba. La franja de pánico ya es `sticky top-0 z-30` y publica su alto en `--consola-alto-franja-panico`, que `Sala.tsx:251` usa de `scroll-padding-top`; lo fija `Sala.test.tsx:120`.

### E. La lista de incidentes del panel no se refresca sola

- `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:47-49`: `return $table->modifyQueryUsing(...)`, sin `poll`. Ninguna tabla de `app/` usa `->poll(`.
- API real instalada (Filament `v5.11.3`): `vendor/filament/tables/src/Table/Concerns/CanPollRecords.php:11` (`public function poll(string | Closure | null $interval = '10s'): static`) y `:18` (`getPollingInterval(): ?string`). Se pinta en `vendor/filament/tables/resources/views/index.blade.php:934-935` como `wire:poll.{{ $pollingInterval }}`. El refresco re-renderiza el componente entero, así que los contadores de las pestañas (`ListIncidentes.php:40-73`) también se actualizan.

### F. Decisiones de este plan

1. **Reconciliar = pedir lo mismo de siempre.** No se crea una segunda vía de consulta: todo pasa por `despachar({ tipo: 'reconciliar' })`, que ya tiene el rebote de 2 s, `enVuelo`, la generación, la sesión vencida y el 429. Se suma un módulo puro (`alDia.ts`) que decide CUÁNDO pedir: al volver a primer plano, al volver del caché de página, al recuperar la red y cada 60 s **sólo con la pestaña visible**. Oculta, no hay temporizador.
2. **En contingencia el respaldo no pide.** Ahí ya hay un sondeo de 10 s con su backoff; pedir además reiniciaría el backoff (`useSalaEnVivo.ts:237-243`).
3. **Reconexión = cualquier «en vivo» que llega después de otro «en vivo»**, haya pasado o no por «caído». La PRIMERA conexión no reconcilia (la página acaba de cargar con su estado); el hueco entre la carga y la primera conexión queda cubierto por el respaldo de 60 s.
4. **Esto cambia un contrato que dos tests existentes fijan** («en vivo no se consulta nunca más»). Se editan esas dos aserciones, y sólo esas (Tarea 1, Paso 5).
5. **Aviso nuevo.** Suena con un patrón propio (dos tonos graves que BAJAN: 587 Hz → 440 Hz; el «por vencer» son dos que suben y el pánico es una sirena), se anuncia en una región `role="status"` que existe siempre, y deja una insignia con número en «1 · Cola» mientras el operador esté en otra pestaña. Lo que ya estaba al abrir la sala no suena. La insignia no anima (nada que apagar con `prefers-reduced-motion`) y lleva número y texto: el color no es el único portador. Con «Silenciado» no suena, pero la insignia y el anuncio siguen.
6. **Patrullas en el tablero SIN tocar la Data.** La franja muestra lo que `PatrullaDeSalaData` ya trae: móvil, tipo, estado, incidente que atiende y antigüedad de la última posición. **La tripulación no se muestra: el dato no existe en `PatrullaDeSalaData`** y agregarlo lo mandaría también al muro. Queda en «Fuera de alcance», con el motivo. Por lo mismo este plan no regenera tipos.
7. **«Mi turno», «Eventos» y «Salir» van en «Más» (teléfono)**, con los mismos permisos y la misma salida que el `Marco`. La salida se extrae a `lib/salir.ts` para que haya UNA sola implementación.
8. **Panel: `->poll('30s')`** en la tabla de incidentes.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- El worktree necesita su `vendor/` y su `node_modules/` (los mismos `composer.lock` y `package-lock.json` de `<<BASE>>`).
- Tests de la consola: `npx vitest run <archivos>`. Tipos: `npx tsc --noEmit`. Tests PHP: SIEMPRE `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros), nunca `php artisan test` directo.
- Cada verificación se registra con `bash "$S/verificar.sh" sala-al-dia-y-patrullas <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió leyendo el código, sin levantar contenedores ni correr suites. Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre de ruta, un simulacro que falta), se escribe `.superpowers/minimax/sala-al-dia-y-patrullas/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- **Tipos de datos:** los tipos TS de las Data classes se generan con `npm run types:generate` (`php artisan typescript:transform`, escribe `resources/js/consola/types/generated.d.ts`); nunca a mano. **Este plan no cambia ninguna Data class y por eso NO corre ese comando.** Si una tarea pareciera necesitar un campo nuevo en una Data, se escribe `bloqueo.md`.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/` ni `node_modules/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()`, `->todo()`, `it.skip` ni `it.only`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si algo del plan resulta imposible, se escribe `bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son dos módulos puros con una función cada uno (`alDia.ts` decide cuándo pedir; `avisosNuevos.ts` compara dos listas), dos componentes de presentación que leen el store que ya existe y una línea de configuración en la tabla de Filament. La reconciliación reutiliza el mecanismo existente (`despachar({ tipo: 'reconciliar' })`), que ya es el patrón de la sala (store con reductor puro y suscriptores, `store.ts:1-15`); agregarle un Observer o un Strategy propio duplicaría lo que el store ya hace y abriría una segunda vía de consulta, justo lo que hay que evitar.

## Tarea 1: la sala se reconcilia al volver a primer plano, al reconectar y con un sondeo de respaldo

**Archivos:**

- Nuevo: `resources/js/consola/sala/alDia.ts`
- Nuevo: `resources/js/consola/sala/alDia.test.ts`
- Nuevo: `resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx`
- Modificar: `resources/js/consola/sala/useSalaEnVivo.ts`
- Modificar: `resources/js/consola/sala/useSalaEnVivo.test.tsx` (dos aserciones, Paso 5)

**Contrato:**

- `INTERVALO_DE_RESPALDO_MS = 60_000`.
- `mantenerAlDia({ pedir, intervaloMs?, documento?, ventana? }): () => void` — llama a `pedir()`: (a) cada `intervaloMs` mientras `documento.visibilityState === 'visible'`; (b) en el acto cuando la pestaña vuelve a verse (`visibilitychange`), y ahí el intervalo vuelve a contar desde cero; (c) en `pageshow` con `persisted === true`; (d) en `online`. Oculta, no deja ningún temporizador. Devuelve la función que suelta oyentes y temporizador.
- `useSalaEnVivo`: monta `mantenerAlDia` con un `pedir` que despacha `{ tipo: 'reconciliar' }` salvo en contingencia; y reconcilia en toda reconexión (un `en_vivo` posterior a otro `en_vivo`, o tras «caído»), nunca en la primera conexión.

**Paso 1 — el test del módulo, completo (crear `resources/js/consola/sala/alDia.test.ts`):**

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { INTERVALO_DE_RESPALDO_MS, mantenerAlDia } from './alDia';

/*
 * Producción, 18-nov-2026: una denuncia entró a las 08:06:40 con la pestaña de
 * la sala en segundo plano y el operador no la vio hasta que un pánico, tres
 * minutos después, obligó a la sala a pedir su estado. Un evento que llega con
 * el socket suspendido no se repite: la sala tiene que preguntar sola al
 * volver a verse y, por si acaso, cada minuto mientras se ve.
 */
let visibilidad: DocumentVisibilityState;

function cambiarVisibilidad(v: DocumentVisibilityState): void {
    visibilidad = v;
    document.dispatchEvent(new Event('visibilitychange'));
}

beforeEach(() => {
    vi.useFakeTimers();
    visibilidad = 'visible';
    Object.defineProperty(document, 'visibilityState', { configurable: true, get: () => visibilidad });
});

afterEach(() => {
    vi.useRealTimers();
    delete (document as unknown as { visibilityState?: unknown }).visibilityState;
});

describe('mantenerAlDia', () => {
    it('el respaldo es de un minuto', () => {
        expect(INTERVALO_DE_RESPALDO_MS).toBe(60_000);
    });

    it('a la vista pide cada minuto, nunca antes', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        vi.advanceTimersByTime(59_999);
        expect(pedir).not.toHaveBeenCalled();
        vi.advanceTimersByTime(1);
        expect(pedir).toHaveBeenCalledTimes(1);
        vi.advanceTimersByTime(120_000);
        expect(pedir).toHaveBeenCalledTimes(3);

        soltar();
    });

    it('oculta desde el principio no pide ni deja un temporizador', () => {
        visibilidad = 'hidden';
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        expect(vi.getTimerCount()).toBe(0);
        vi.advanceTimersByTime(600_000);
        expect(pedir).not.toHaveBeenCalled();

        soltar();
    });

    it('al ocultarse deja de pedir; al volver pide en el acto y el minuto cuenta de nuevo', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        vi.advanceTimersByTime(30_000);
        cambiarVisibilidad('hidden');
        expect(vi.getTimerCount()).toBe(0);
        vi.advanceTimersByTime(600_000);
        expect(pedir).not.toHaveBeenCalled();

        cambiarVisibilidad('visible');
        expect(pedir).toHaveBeenCalledTimes(1);
        vi.advanceTimersByTime(59_999);
        expect(pedir).toHaveBeenCalledTimes(1);
        vi.advanceTimersByTime(1);
        expect(pedir).toHaveBeenCalledTimes(2);

        soltar();
    });

    it('volver a verse dos veces seguidas no deja dos temporizadores', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        cambiarVisibilidad('visible');
        cambiarVisibilidad('visible');
        expect(vi.getTimerCount()).toBe(1);

        soltar();
    });

    it('al volver del caché de página (bfcache) pide; una carga normal no', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        window.dispatchEvent(Object.assign(new Event('pageshow'), { persisted: false }));
        expect(pedir).not.toHaveBeenCalled();
        window.dispatchEvent(Object.assign(new Event('pageshow'), { persisted: true }));
        expect(pedir).toHaveBeenCalledTimes(1);

        soltar();
    });

    it('al recuperar la red pide, sólo si la pestaña se ve', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        window.dispatchEvent(new Event('online'));
        expect(pedir).toHaveBeenCalledTimes(1);

        cambiarVisibilidad('hidden');
        window.dispatchEvent(new Event('online'));
        expect(pedir).toHaveBeenCalledTimes(1);

        soltar();
    });

    it('el intervalo se puede fijar', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir, intervaloMs: 5_000 });

        vi.advanceTimersByTime(15_000);
        expect(pedir).toHaveBeenCalledTimes(3);

        soltar();
    });

    it('al soltar no queda temporizador ni oyente', () => {
        const pedir = vi.fn();
        const soltar = mantenerAlDia({ pedir });

        soltar();
        expect(vi.getTimerCount()).toBe(0);

        cambiarVisibilidad('hidden');
        cambiarVisibilidad('visible');
        window.dispatchEvent(new Event('online'));
        window.dispatchEvent(Object.assign(new Event('pageshow'), { persisted: true }));
        vi.advanceTimersByTime(600_000);
        expect(pedir).not.toHaveBeenCalled();
    });
});
```

**Paso 2 — el test de integración con el hook, completo (crear `resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx`):**

```tsx
import { act, render } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { leerEstado, restablecerParaPruebas } from './store';
import type { Incidente, Sala } from './tipos';
import { useSalaEnVivo } from './useSalaEnVivo';

vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => false, useUsuario: () => null }));
vi.mock('./avisosDeTerritorio', () => ({ agregarAvisoDeTerritorio: () => {} }));

const reverb = vi.hoisted(() => ({
    cambiar: null as ((estado: 'conectando' | 'en_vivo' | 'caido') => void) | null,
    /** Sin `reverb-key`: `crearEcho()` devuelve `null` y la sala queda en contingencia. */
    sin: false,
}));

vi.mock('./echo', () => {
    // Un canal de mentira: cada método devuelve el mismo canal, como los de Echo.
    const canal: Record<string, unknown> = {};
    for (const metodo of ['listen', 'notification', 'here', 'joining', 'leaving']) {
        canal[metodo] = () => canal;
    }

    return {
        crearEcho: () => (reverb.sin ? null : { private: () => canal, join: () => canal, leave: () => {}, disconnect: () => {} }),
        observarConexion: (_echo: unknown, alCambiar: (estado: 'conectando' | 'en_vivo' | 'caido') => void) => {
            reverb.cambiar = alCambiar;

            return () => {};
        },
    };
});

const sala: Sala = { incidentes: [], patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };

const denuncia: Incidente = {
    id: 9, folio: '2026-000009', tipo: 'Ruidos molestos', tipo_codigo: 'ruidos', prioridad: 'media', estado: 'sin_confirmar', estado_label: 'Sin confirmar', origen: 'ciudadano',
    direccion: 'Santa Julia 120', latitud: null, longitud: null, resumen: null, es_panico: false, turno_id: null, patrulla: null,
    creado_en: '2026-11-18T08:06:40-03:00', asignado_en: null, recibido_en: null, actualizado_en: '2026-11-18T08:06:40-03:00', en_cola_de: null, posicion_en_cola: null,
    sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null, turno_origen_id: null, patrulla_origen: null, enterado_en: null,
};

const conLaDenuncia: Sala = { ...sala, incidentes: [denuncia] };

function respuesta(estado: number, cuerpo: unknown) {
    return { ok: estado >= 200 && estado < 300, status: estado, json: async () => cuerpo, headers: new Headers() };
}

/** `fetch` falso: siempre la misma respuesta. */
function servidor(estado = 200, cuerpo: unknown = conLaDenuncia) {
    const fetchFalso = vi.fn(async () => respuesta(estado, cuerpo));
    vi.stubGlobal('fetch', fetchFalso);

    return fetchFalso;
}

function Sonda() {
    useSalaEnVivo(sala, '/consola/sala/estado');

    return null;
}

const avanzar = (ms: number) => act(async () => { await vi.advanceTimersByTimeAsync(ms); });

let visibilidad: DocumentVisibilityState;

function cambiarVisibilidad(v: DocumentVisibilityState): void {
    visibilidad = v;
    act(() => {
        document.dispatchEvent(new Event('visibilitychange'));
    });
}

beforeEach(() => {
    restablecerParaPruebas();
    vi.useFakeTimers();
    // Jitter al centro: las esperas de la contingencia salen exactas (10 s, 20 s…).
    vi.spyOn(Math, 'random').mockReturnValue(0.5);
    visibilidad = 'visible';
    Object.defineProperty(document, 'visibilityState', { configurable: true, get: () => visibilidad });
    reverb.cambiar = null;
    reverb.sin = false;
});

afterEach(() => {
    vi.useRealTimers();
    vi.unstubAllGlobals();
    vi.restoreAllMocks();
    delete (document as unknown as { visibilityState?: unknown }).visibilityState;
});

/*
 * Producción, 18-nov-2026 (08:06:40 → 08:09:50): la sala no pedía su estado al
 * volver a primer plano, ni tras una reconexión corta, ni por su cuenta
 * mientras estaba «en vivo». Lo perdido con el socket suspendido no volvía
 * hasta el siguiente evento.
 */
describe('la sala se pone al día sola', () => {
    it('la primera conexión no pide nada: la página acaba de cargar', async () => {
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        await avanzar(5_000);
        expect(fetchFalso).not.toHaveBeenCalled();
    });

    it('una reconexión corta, sin llegar a «caído», reconcilia una vez y trae lo perdido', async () => {
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));
        await avanzar(5_000);

        act(() => reverb.cambiar?.('conectando'));
        act(() => reverb.cambiar?.('en_vivo'));
        expect(fetchFalso).not.toHaveBeenCalled();

        await avanzar(2_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
        expect(fetchFalso).toHaveBeenLastCalledWith('/consola/sala/estado', expect.anything());
        expect(leerEstado().incidentes[9]?.folio).toBe('2026-000009');
        expect(leerEstado().listas.avisos).toEqual([9]);
    });

    it('repetir «en vivo» sin haber dejado de estarlo no pide nada', async () => {
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));
        act(() => reverb.cambiar?.('en_vivo'));

        await avanzar(5_000);
        expect(fetchFalso).not.toHaveBeenCalled();
    });

    it('al volver a primer plano pide el estado: lo que entró con la pestaña oculta aparece', async () => {
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        cambiarVisibilidad('hidden');
        await avanzar(190_000);
        expect(fetchFalso).not.toHaveBeenCalled();

        cambiarVisibilidad('visible');
        await avanzar(2_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
        expect(leerEstado().listas.avisos).toEqual([9]);
    });

    it('volver a primer plano y reconectar a la vez es UNA sola petición', async () => {
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        cambiarVisibilidad('hidden');
        await avanzar(70_000);
        act(() => reverb.cambiar?.('conectando'));
        cambiarVisibilidad('visible');
        act(() => reverb.cambiar?.('en_vivo'));

        await avanzar(2_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
        await avanzar(10_000);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
    });

    it('en vivo y a la vista consulta sola una vez por minuto (respaldo)', async () => {
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        await avanzar(59_000);
        expect(fetchFalso).not.toHaveBeenCalled();
        await avanzar(3_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
        await avanzar(60_000);
        expect(fetchFalso).toHaveBeenCalledTimes(2);
    });

    it('oculta no consulta: sin respaldo en segundo plano', async () => {
        visibilidad = 'hidden';
        const fetchFalso = servidor();
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        await avanzar(600_000);
        expect(fetchFalso).not.toHaveBeenCalled();
    });

    it('una consulta lenta no se solapa con otra', async () => {
        // En un objeto y no en un `let`: asignado dentro de un callback, TypeScript lo estrecharía a «nunca asignado».
        const consulta = { soltar: (): void => {} };
        const fetchFalso = vi.fn(() => new Promise((resolver) => {
            consulta.soltar = () => resolver(respuesta(200, conLaDenuncia));
        }));
        vi.stubGlobal('fetch', fetchFalso);
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        // A los 60 s el respaldo pide; a los 62 s sale la consulta y queda en vuelo.
        await avanzar(62_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);

        // Con una en vuelo, ni volver a primer plano ni el respaldo siguiente lanzan otra.
        cambiarVisibilidad('hidden');
        cambiarVisibilidad('visible');
        await avanzar(100_000);
        expect(fetchFalso).toHaveBeenCalledTimes(1);

        // Cuando por fin responde, el respaldo vuelve a su ritmo.
        await act(async () => {
            consulta.soltar();
            await vi.advanceTimersByTimeAsync(0);
        });
        expect(leerEstado().listas.avisos).toEqual([9]);
        await avanzar(30_000);
        expect(fetchFalso).toHaveBeenCalledTimes(2);
    });

    it('con la sesión vencida el respaldo no insiste', async () => {
        const fetchFalso = servidor(419, {});
        render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));

        await avanzar(62_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
        expect(leerEstado().sondeo.estado).toBe('sesion_expirada');

        await avanzar(300_000);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
    });

    it('en contingencia el respaldo no reinicia el backoff: 0 s, 20 s y 60 s, nada más antes de los 120 s', async () => {
        reverb.sin = true;
        const fetchFalso = servidor(500, {});
        render(<Sonda />);
        await avanzar(0);
        expect(fetchFalso).toHaveBeenCalledTimes(1);

        // Si el respaldo de los 60 s pidiera, el backoff volvería a 20 s y habría una cuarta a los 80 s.
        await avanzar(100_000);
        expect(fetchFalso).toHaveBeenCalledTimes(3);
    });

    it('al desmontar no queda ningún temporizador vivo', async () => {
        servidor();
        const { unmount } = render(<Sonda />);
        act(() => reverb.cambiar?.('en_vivo'));
        await avanzar(0);
        expect(vi.getTimerCount()).toBeGreaterThan(0);

        unmount();
        expect(vi.getTimerCount()).toBe(0);
    });
});
```

**Paso 3 — rojo:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 1 --rojo 'npx vitest run resources/js/consola/sala/alDia.test.ts resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx'
```

**Paso 4 — `resources/js/consola/sala/alDia.ts` (crear, completo):**

```ts
/*
 * Que la sala no se quede atrás en silencio (prueba en terreno del
 * 18-nov-2026). Un evento de Reverb que se emite con el socket suspendido —la
 * pestaña en segundo plano, el teléfono bloqueado, un corte de red corto— no
 * se repite, y la sala sólo pedía su estado al recibir OTRO evento: una
 * denuncia quedó tres minutos sin verse hasta que entró un pánico.
 *
 * Este módulo sólo decide CUÁNDO pedir; no pide nada por sí mismo. `pedir`
 * lo pone `useSalaEnVivo`, y pasa por el mismo camino de siempre (rebote de
 * 2 s, una sola consulta en vuelo, sesión vencida, 429).
 *
 *   · Al volver a verse la pestaña: en el acto.
 *   · Al volver del caché de página (bfcache) y al recuperar la red: en el acto.
 *   · Cada minuto mientras la pestaña se ve: el respaldo por si un evento se
 *     perdió con el socket «conectado».
 *   · Oculta: nada. No queda ningún temporizador en segundo plano.
 */
export const INTERVALO_DE_RESPALDO_MS = 60_000;

export interface OpcionesDeAlDia {
    /** Pide reconciliar. Se llama sólo con la pestaña a la vista. */
    pedir: () => void;
    intervaloMs?: number;
    documento?: Document;
    ventana?: Window;
}

export function mantenerAlDia({ pedir, intervaloMs = INTERVALO_DE_RESPALDO_MS, documento = document, ventana = window }: OpcionesDeAlDia): () => void {
    let respaldo: ReturnType<typeof setInterval> | null = null;

    const visible = (): boolean => documento.visibilityState === 'visible';

    const detener = (): void => {
        if (respaldo !== null) {
            clearInterval(respaldo);
            respaldo = null;
        }
    };

    const arrancar = (): void => {
        if (respaldo !== null || !visible()) {
            return;
        }

        respaldo = setInterval(() => {
            if (visible()) {
                pedir();
            }
        }, intervaloMs);
    };

    const alCambiarVisibilidad = (): void => {
        if (!visible()) {
            detener();

            return;
        }

        // El minuto vuelve a contar desde acá: se acaba de pedir.
        detener();
        pedir();
        arrancar();
    };

    const alVolverDelCache = (evento: Event): void => {
        if ((evento as PageTransitionEvent).persisted === true && visible()) {
            pedir();
        }
    };

    const alRecuperarLaRed = (): void => {
        if (visible()) {
            pedir();
        }
    };

    documento.addEventListener('visibilitychange', alCambiarVisibilidad);
    ventana.addEventListener('pageshow', alVolverDelCache);
    ventana.addEventListener('online', alRecuperarLaRed);
    arrancar();

    return () => {
        detener();
        documento.removeEventListener('visibilitychange', alCambiarVisibilidad);
        ventana.removeEventListener('pageshow', alVolverDelCache);
        ventana.removeEventListener('online', alRecuperarLaRed);
    };
}
```

**Paso 5 — `resources/js/consola/sala/useSalaEnVivo.ts` (tres ediciones) y los dos tests que fijaban el contrato viejo:**

5.1. Agregar este import en una línea nueva, inmediatamente ANTES de la línea `import { pedir } from './api';` (no se cambia ningún otro import: `despachar` y `leerEstado` ya están importados de `./store`):

```ts
import { mantenerAlDia } from './alDia';
```

5.2. Insertar este efecto nuevo ENTRE el final del segundo `useEffect` (la línea `}, [urlDeEstado]);`) y el `useEffect` que empieza con `const echo = crearEcho();`:

```ts
    /*
     * Red de seguridad (18-nov-2026, `alDia.ts`): al volver a primer plano, al
     * recuperar la red y cada minuto mientras la pestaña se ve, la sala pide
     * su estado aunque no haya llegado ningún evento. Pasa por `reconciliar`:
     * el efecto de arriba pone el rebote y garantiza una sola consulta en
     * vuelo. En contingencia no se pide: ahí ya corre el sondeo de 10 s y
     * pedir reiniciaría su backoff.
     */
    useEffect(() => mantenerAlDia({
        pedir: () => {
            if (leerEstado().conexion !== 'contingencia') {
                despachar({ tipo: 'reconciliar' });
            }
        },
    }), []);
```

5.3. En el tercer `useEffect`, reemplazar este bloque:

```ts
        let ultima: EstadoDeConexion = 'conectando';
        let estuvoCaida = false;
        const soltarConexion = observarConexion(echo, (estado) => {
            if (estado === 'caido') {
                estuvoCaida = true;
            }
            // `caido` es la causa; lo que la sala muestra y hace es la contingencia.
            despachar({ tipo: 'conexion', conexion: estado === 'caido' ? 'contingencia' : estado });
            if (estado === 'en_vivo' && (estuvoCaida || ultima === 'caido')) {
                estuvoCaida = false;
                // Pedir el estado tras una reconexión: lo perdido no vuelve solo.
                // Después de `conexion`, para que el sondeo ya esté detenido.
                despachar({ tipo: 'reconciliar' });
            }
            ultima = estado;
        });
```

por este:

```ts
        let ultima: EstadoDeConexion = 'conectando';
        let estuvoCaida = false;
        /** Ya hubo una conexión en vivo: el próximo «en vivo» es una RECONEXIÓN. */
        let estuvoEnVivo = false;
        const soltarConexion = observarConexion(echo, (estado) => {
            if (estado === 'caido') {
                estuvoCaida = true;
            }
            // `caido` es la causa; lo que la sala muestra y hace es la contingencia.
            despachar({ tipo: 'conexion', conexion: estado === 'caido' ? 'contingencia' : estado });
            /*
             * Toda reconexión pide el estado, haya llegado o no a «caído»: lo
             * perdido no vuelve solo. Antes sólo se pedía tras «caído», que
             * exige 10 s seguidos sin conexión con el temporizador corriendo;
             * con la pestaña en segundo plano ese temporizador está congelado
             * y la reconexión al volver nunca pasaba por ahí (18-nov-2026).
             * La primera conexión no pide: la página acaba de cargar.
             * Después de `conexion`, para que el sondeo ya esté detenido.
             */
            if (estado === 'en_vivo' && ultima !== 'en_vivo' && (estuvoCaida || estuvoEnVivo)) {
                estuvoCaida = false;
                despachar({ tipo: 'reconciliar' });
            }
            if (estado === 'en_vivo') {
                estuvoEnVivo = true;
            }
            ultima = estado;
        });
```

5.4. En el comentario de cabecera del archivo, agregar este párrafo justo antes de la línea ` */` que lo cierra:

```ts
 *
 * Siempre al día (18-nov-2026): además, la sala pide su estado al volver a
 * primer plano, en cada reconexión y una vez por minuto mientras se ve
 * (`alDia.ts`). Un evento que llega con el socket suspendido no se repite.
```

5.5. `resources/js/consola/sala/useSalaEnVivo.test.tsx` — DOS ediciones, y ninguna más. Esos dos tests fijaban «en vivo no se consulta nunca más»; ahora existe el respaldo de 60 s, así que la espera final se acorta para quedar por debajo del minuto. No se toca ninguna otra línea del archivo.

En el test `'un fallo de reconciliación fuera de contingencia vuelve a intentarse, con backoff'`, reemplazar:

```ts
        // Con el éxito, fuera de contingencia, no se sigue consultando.
        await avanzar(120_000);
        expect(fetchFalso).toHaveBeenCalledTimes(2);
```

por:

```ts
        // Con el éxito, fuera de contingencia, no queda el sondeo de 10 s. Lo único
        // que sigue es el respaldo de un minuto (`alDia.ts`, useSalaEnVivo.alDia.test.tsx):
        // acá van 22,2 s y se esperan 30 s más, por debajo del minuto.
        await avanzar(30_000);
        expect(fetchFalso).toHaveBeenCalledTimes(2);
```

En el test `'al caer la conexión entra en contingencia; al volver deja de consultar y reconcilia una vez'`, reemplazar:

```ts
        await avanzar(60_000);
        expect(fetchFalso).toHaveBeenCalledTimes(3);
```

por:

```ts
        // Deja el sondeo de 10 s. El respaldo de un minuto (`alDia.ts`) cae a los 60 s
        // de montada: acá van 12,1 s y se esperan 40 s más.
        await avanzar(40_000);
        expect(fetchFalso).toHaveBeenCalledTimes(3);
```

**Paso 6 — verde y vecinos:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 1 'npx vitest run resources/js/consola/sala/alDia.test.ts resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx resources/js/consola/sala/useSalaEnVivo.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/pages/Muro.test.tsx'
bash "$S/verificar.sh" sala-al-dia-y-patrullas 1 'npx tsc --noEmit'
```

**Paso 7 — commit:**

```bash
git add -- resources/js/consola/sala/alDia.ts resources/js/consola/sala/alDia.test.ts resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx
git commit --only -m "fix(sala): la sala se reconcilia al volver a primer plano, al reconectar y cada minuto" -- resources/js/consola/sala/alDia.ts resources/js/consola/sala/alDia.test.ts resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx resources/js/consola/sala/useSalaEnVivo.ts resources/js/consola/sala/useSalaEnVivo.test.tsx
```

**Aceptación:**

- Volver a primer plano, una reconexión (con o sin «caído»), el regreso del caché de página y la red recuperada piden `GET /consola/sala/estado` con el rebote de siempre; la primera conexión no.
- En vivo y a la vista, una consulta por minuto; oculta, ninguna y ningún temporizador.
- Nunca dos consultas en vuelo; la sesión vencida y el 429 se siguen respetando; en contingencia el ritmo y el backoff no cambian.
- El muro (`pages/Muro.tsx`) usa el mismo hook y queda cubierto sin cambios propios.

## Tarea 2: un aviso nuevo por confirmar suena, se anuncia y deja una insignia en «1 · Cola»

**Archivos:**

- Nuevo: `resources/js/consola/sala/avisosNuevos.ts`
- Nuevo: `resources/js/consola/sala/avisosNuevos.test.ts`
- Nuevo: `resources/js/consola/sala/useAvisosNuevos.ts`
- Nuevo: `resources/js/consola/sala/useAvisosNuevos.test.tsx`
- Nuevo: `resources/js/consola/sala/sonido.test.ts`
- Nuevo: `resources/js/consola/components/sala/ZonasDeLaSala.tsx`
- Nuevo: `resources/js/consola/components/sala/ZonasDeLaSala.test.tsx`
- Nuevo: `resources/js/consola/pages/Sala.avisosNuevos.test.tsx`
- Modificar: `resources/js/consola/sala/sonido.ts`
- Modificar: `resources/js/consola/pages/Sala.tsx`

**Contrato:**

- `evaluarAvisosNuevos(anterior, avisos, viendoLaCola): { estado, nuevos }` — puro. La primera evaluación (`anterior === null`) no tiene nuevos. `nuevos` = ids de `avisos` que no estaban. `estado.sinVer` = los nuevos acumulados que siguen en la cola, o vacío si `viendoLaCola`.
- `textoDeAvisosNuevos(nuevos, incidentes): string` — uno: `Aviso nuevo por confirmar: <folio> · <tipo>`; varios: `<n> avisos nuevos por confirmar.`. Sólo folio y tipo: nunca dirección ni datos del reportante.
- `useAvisosNuevos(conSonido): { sinVer: number; anuncio: string }` — lee `listas.avisos` y `pestana` del store; suena `sonar('aviso_nuevo')` sólo si `conSonido`.
- `sonar` acepta además `'aviso_nuevo'` (tipo `Sonido`): dos tonos senoidales, 587 Hz y luego 440 Hz.
- `ZonasDeLaSala({ zonas, pestana, avisosSinVer, alElegir })` — el `<nav aria-label="Zonas de la sala" data-demo="zonas">` que hoy vive en `Sala.tsx`, con la insignia en la zona `cola`.
- Un pánico nace `pendiente`, no `sin_confirmar` (`store.ts:271-273`): nunca pasa por acá y su sirena no se duplica.

**Paso 1 — los tests, completos.**

Crear `resources/js/consola/sala/avisosNuevos.test.ts`:

```ts
import { describe, expect, it } from 'vitest';
import { evaluarAvisosNuevos, textoDeAvisosNuevos } from './avisosNuevos';
import type { Incidente } from './tipos';

function incidente(extra: Partial<Incidente> & { id: number }): Incidente {
    return {
        folio: `2026-00000${extra.id}`, tipo: 'Ruidos molestos', tipo_codigo: 'ruidos', prioridad: 'media', estado: 'sin_confirmar', estado_label: 'Sin confirmar', origen: 'ciudadano',
        direccion: 'Santa Julia 120', latitud: null, longitud: null, resumen: 'Relato del vecino', es_panico: false, turno_id: null, patrulla: null,
        creado_en: '2026-11-18T08:06:40-03:00', asignado_en: null, recibido_en: null, actualizado_en: '2026-11-18T08:06:40-03:00', en_cola_de: null, posicion_en_cola: null,
        sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null, turno_origen_id: null, patrulla_origen: null, enterado_en: null, ...extra,
    };
}

describe('evaluarAvisosNuevos', () => {
    it('lo que ya estaba al abrir la sala no es nuevo', () => {
        const r = evaluarAvisosNuevos(null, [1, 2], false);

        expect(r.nuevos).toEqual([]);
        expect(r.estado.sinVer.size).toBe(0);
    });

    it('un id que no estaba es nuevo, y queda sin ver si no se mira la cola', () => {
        const inicio = evaluarAvisosNuevos(null, [1], false);
        const r = evaluarAvisosNuevos(inicio.estado, [1, 2], false);

        expect(r.nuevos).toEqual([2]);
        expect([...r.estado.sinVer]).toEqual([2]);
    });

    it('mirando la cola es nuevo igual (suena), pero no queda sin ver', () => {
        const inicio = evaluarAvisosNuevos(null, [1], true);
        const r = evaluarAvisosNuevos(inicio.estado, [1, 2], true);

        expect(r.nuevos).toEqual([2]);
        expect(r.estado.sinVer.size).toBe(0);
    });

    it('los sin ver se acumulan y volver a la cola los limpia', () => {
        let estado = evaluarAvisosNuevos(null, [1], false).estado;
        estado = evaluarAvisosNuevos(estado, [1, 2], false).estado;
        const conTres = evaluarAvisosNuevos(estado, [1, 2, 3], false);

        expect(conTres.nuevos).toEqual([3]);
        expect([...conTres.estado.sinVer].sort()).toEqual([2, 3]);

        const enLaCola = evaluarAvisosNuevos(conTres.estado, [1, 2, 3], true);
        expect(enLaCola.nuevos).toEqual([]);
        expect(enLaCola.estado.sinVer.size).toBe(0);
    });

    it('un aviso confirmado o descartado deja de contarse', () => {
        let estado = evaluarAvisosNuevos(null, [1], false).estado;
        estado = evaluarAvisosNuevos(estado, [1, 2], false).estado;
        const r = evaluarAvisosNuevos(estado, [1], false);

        expect(r.nuevos).toEqual([]);
        expect(r.estado.sinVer.size).toBe(0);
    });

    it('la misma lista otra vez (una reconciliación) no vuelve a avisar', () => {
        let estado = evaluarAvisosNuevos(null, [1], false).estado;
        estado = evaluarAvisosNuevos(estado, [1, 2], false).estado;
        const r = evaluarAvisosNuevos(estado, [1, 2], false);

        expect(r.nuevos).toEqual([]);
        expect([...r.estado.sinVer]).toEqual([2]);
    });
});

describe('textoDeAvisosNuevos', () => {
    it('uno: folio y tipo, sin dirección ni relato', () => {
        const texto = textoDeAvisosNuevos([2], { 2: incidente({ id: 2 }) });

        expect(texto).toBe('Aviso nuevo por confirmar: 2026-000002 · Ruidos molestos');
        expect(texto).not.toContain('Santa Julia');
        expect(texto).not.toContain('Relato');
    });

    it('uno sin tipo dice «Sin tipo»', () => {
        expect(textoDeAvisosNuevos([2], { 2: incidente({ id: 2, tipo: null }) })).toBe('Aviso nuevo por confirmar: 2026-000002 · Sin tipo');
    });

    it('uno que no está en el store no inventa un folio', () => {
        expect(textoDeAvisosNuevos([2], {})).toBe('Aviso nuevo por confirmar.');
    });

    it('varios: sólo la cantidad', () => {
        expect(textoDeAvisosNuevos([2, 3], { 2: incidente({ id: 2 }), 3: incidente({ id: 3 }) })).toBe('2 avisos nuevos por confirmar.');
    });
});
```

Crear `resources/js/consola/sala/useAvisosNuevos.test.tsx`:

```tsx
import { act, renderHook } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from './store';
import type { Incidente, PayloadIncidenteCreado, Sala } from './tipos';
import { useAvisosNuevos } from './useAvisosNuevos';

const sonados = vi.hoisted(() => [] as string[]);
vi.mock('./sonido', () => ({ sonar: (nivel: string) => { sonados.push(nivel); } }));

function incidente(extra: Partial<Incidente> & { id: number }): Incidente {
    return {
        folio: `2026-00000${extra.id}`, tipo: 'Ruidos molestos', tipo_codigo: 'ruidos', prioridad: 'media', estado: 'sin_confirmar', estado_label: 'Sin confirmar', origen: 'ciudadano',
        direccion: null, latitud: null, longitud: null, resumen: null, es_panico: false, turno_id: null, patrulla: null,
        creado_en: '2026-11-18T08:00:00-03:00', asignado_en: null, recibido_en: null, actualizado_en: '2026-11-18T08:00:00-03:00', en_cola_de: null, posicion_en_cola: null,
        sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null, turno_origen_id: null, patrulla_origen: null, enterado_en: null, ...extra,
    };
}

function sala(incidentes: Incidente[]): Sala {
    return { incidentes, patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };
}

/** Lo que trae `.incidente.creado` por Reverb (contrato de `IncidenteCreado::broadcastWith()`). */
function creado(id: number, extra: Partial<PayloadIncidenteCreado> = {}): PayloadIncidenteCreado {
    return { id, folio: `2026-00000${id}`, tipo: 'Ruidos molestos', tipo_codigo: 'ruidos', prioridad: 'media', estado: 'sin_confirmar', direccion: null, latitud: null, longitud: null, origen: 'ciudadano', creado_en: '2026-11-18T08:06:40-03:00', ...extra };
}

beforeEach(() => {
    restablecerParaPruebas();
    sonados.length = 0;
    despachar({ tipo: 'sala/cargar', sala: sala([incidente({ id: 1 })]) });
});

/*
 * Producción, 18-nov-2026: una denuncia «Por confirmar» entraba muda. Bajo
 * 1280 px la sala muestra una zona a la vez, así que con el operador en el
 * tablero o en el mapa nada decía que había un aviso nuevo en la cola.
 */
describe('useAvisosNuevos', () => {
    it('lo que ya estaba al abrir la sala no suena ni cuenta', () => {
        const { result } = renderHook(() => useAvisosNuevos(true));

        expect(sonados).toEqual([]);
        expect(result.current).toEqual({ sinVer: 0, anuncio: '' });
    });

    it('un aviso nuevo suena con su propio sonido y se anuncia, aunque se esté mirando la cola', () => {
        const { result } = renderHook(() => useAvisosNuevos(true));

        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(2) }));

        expect(sonados).toEqual(['aviso_nuevo']);
        expect(result.current.anuncio).toBe('Aviso nuevo por confirmar: 2026-000002 · Ruidos molestos');
        expect(result.current.sinVer).toBe(0);
    });

    it('en otra zona el aviso queda sin ver, se acumula, y al volver a la cola se limpia', () => {
        const { result } = renderHook(() => useAvisosNuevos(true));

        act(() => despachar({ tipo: 'pestana', pestana: 'tablero' }));
        expect(result.current.sinVer).toBe(0);

        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(2) }));
        expect(result.current.sinVer).toBe(1);
        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(3) }));
        expect(result.current.sinVer).toBe(2);
        expect(sonados).toEqual(['aviso_nuevo', 'aviso_nuevo']);

        act(() => despachar({ tipo: 'pestana', pestana: 'cola' }));
        expect(result.current.sinVer).toBe(0);
    });

    it('en silencio no suena, pero cuenta y anuncia igual', () => {
        const { result } = renderHook(() => useAvisosNuevos(false));

        act(() => despachar({ tipo: 'pestana', pestana: 'mapa' }));
        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(2) }));

        expect(sonados).toEqual([]);
        expect(result.current.sinVer).toBe(1);
        expect(result.current.anuncio).toBe('Aviso nuevo por confirmar: 2026-000002 · Ruidos molestos');
    });

    it('la preferencia de sonido se respeta en caliente', () => {
        const { rerender } = renderHook(({ conSonido }: { conSonido: boolean }) => useAvisosNuevos(conSonido), { initialProps: { conSonido: true } });

        rerender({ conSonido: false });
        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(2) }));
        expect(sonados).toEqual([]);

        rerender({ conSonido: true });
        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(3) }));
        expect(sonados).toEqual(['aviso_nuevo']);
    });

    it('un aviso que sale de la cola (confirmado o descartado) deja de contarse', () => {
        const { result } = renderHook(() => useAvisosNuevos(true));

        act(() => despachar({ tipo: 'pestana', pestana: 'tablero' }));
        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(2) }));
        expect(result.current.sinVer).toBe(1);

        act(() => despachar({ tipo: 'incidente/estado', incidente: { id: 2, folio: '2026-000002', estado: 'cancelado', estado_label: 'Cancelado', turno_id: null, patrulla: null, abierto: false } }));
        expect(result.current.sinVer).toBe(0);
    });

    it('la reconciliación que trae el mismo aviso no vuelve a sonar', () => {
        renderHook(() => useAvisosNuevos(true));

        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(2) }));
        act(() => despachar({ tipo: 'sala/cargar', sala: sala([incidente({ id: 1 }), incidente({ id: 2 })]) }));

        expect(sonados).toEqual(['aviso_nuevo']);
    });

    it('un aviso que llega por reconciliación (el evento se perdió) también suena', () => {
        const { result } = renderHook(() => useAvisosNuevos(true));

        act(() => despachar({ tipo: 'pestana', pestana: 'tablero' }));
        act(() => despachar({ tipo: 'sala/cargar', sala: sala([incidente({ id: 1 }), incidente({ id: 2 }), incidente({ id: 3 })]) }));

        expect(sonados).toEqual(['aviso_nuevo']);
        expect(result.current.sinVer).toBe(2);
        expect(result.current.anuncio).toBe('2 avisos nuevos por confirmar.');
    });

    it('un pánico no pasa por acá: nace pendiente y tiene su propia sirena', () => {
        const { result } = renderHook(() => useAvisosNuevos(true));

        act(() => despachar({ tipo: 'pestana', pestana: 'tablero' }));
        act(() => despachar({ tipo: 'incidente/creado', incidente: creado(5, { tipo: 'Pánico', tipo_codigo: 'panico_patrulla', prioridad: 'alta', estado: 'pendiente' }) }));

        expect(sonados).toEqual([]);
        expect(result.current).toEqual({ sinVer: 0, anuncio: '' });
    });
});
```

Crear `resources/js/consola/sala/sonido.test.ts`:

```ts
import { beforeAll, beforeEach, describe, expect, it, vi } from 'vitest';
import { sonar } from './sonido';

interface OsciladorFalso {
    type: string;
    frecuencias: number[];
}

const osciladores: OsciladorFalso[] = [];

/** Lo justo de Web Audio para ver qué se pidió sonar: el tipo de onda y las frecuencias fijadas. */
class ContextoFalso {
    state = 'running';

    currentTime = 0;

    destination = {};

    createOscillator() {
        const oscilador = {
            type: 'sine',
            frecuencias: [] as number[],
            frequency: {
                setValueAtTime: (frecuencia: number) => { oscilador.frecuencias.push(frecuencia); },
                linearRampToValueAtTime: () => {},
            },
            connect: (destino: unknown) => destino,
            start: () => {},
            stop: () => {},
        };
        osciladores.push(oscilador);

        return oscilador;
    }

    createGain() {
        return { gain: { setValueAtTime: () => {}, linearRampToValueAtTime: () => {} }, connect: (destino: unknown) => destino };
    }

    resume() {
        return Promise.resolve();
    }
}

beforeAll(() => {
    vi.stubGlobal('AudioContext', ContextoFalso);
});

beforeEach(() => {
    osciladores.length = 0;
});

describe('sonar', () => {
    it('el aviso nuevo son dos tonos senoidales que BAJAN: 587 Hz y luego 440 Hz', () => {
        sonar('aviso_nuevo');

        expect(osciladores.map((o) => o.type)).toEqual(['sine', 'sine']);
        expect(osciladores.map((o) => o.frecuencias[0])).toEqual([587, 440]);
    });

    it('no se confunde con el pánico, que es una sola sirena de diente de sierra', () => {
        sonar('panico');

        expect(osciladores.map((o) => o.type)).toEqual(['sawtooth']);
    });

    it('ni con el «por vencer», que son dos tonos que SUBEN', () => {
        sonar('por_vencer');

        expect(osciladores.map((o) => o.frecuencias[0])).toEqual([660, 784]);
    });
});
```

Crear `resources/js/consola/components/sala/ZonasDeLaSala.test.tsx`:

```tsx
import { fireEvent, render } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import type { Pestana } from '@/consola/sala/tipos';
import { ZonasDeLaSala } from './ZonasDeLaSala';

const ZONAS: ReadonlyArray<{ clave: Pestana; etiqueta: string }> = [
    { clave: 'cola', etiqueta: 'Cola' },
    { clave: 'tablero', etiqueta: 'Tablero' },
    { clave: 'mapa', etiqueta: 'Mapa' },
];

const nav = () => document.querySelector<HTMLElement>('nav[aria-label="Zonas de la sala"]') as HTMLElement;
const botones = () => Array.from(nav().querySelectorAll('button'));
const insignia = () => nav().querySelector<HTMLElement>('[data-insignia="avisos-nuevos"]');

describe('ZonasDeLaSala', () => {
    it('tres pestañas numeradas, con la actual marcada y el objetivo de la demo', () => {
        render(<ZonasDeLaSala zonas={ZONAS} pestana="tablero" avisosSinVer={0} alElegir={() => {}} />);

        expect(nav().getAttribute('data-demo')).toBe('zonas');
        expect(nav().className).toContain('xl:hidden');
        expect(botones().map((b) => b.textContent)).toEqual(['1 · Cola', '2 · Tablero', '3 · Mapa']);
        expect(botones().map((b) => b.getAttribute('aria-pressed'))).toEqual(['false', 'true', 'false']);
    });

    it('sin avisos sin ver no hay insignia', () => {
        render(<ZonasDeLaSala zonas={ZONAS} pestana="tablero" avisosSinVer={0} alElegir={() => {}} />);

        expect(insignia()).toBeNull();
    });

    it('con avisos sin ver, «1 · Cola» lleva la cantidad a la vista y en palabras para el lector', () => {
        render(<ZonasDeLaSala zonas={ZONAS} pestana="mapa" avisosSinVer={2} alElegir={() => {}} />);

        const cola = botones()[0]!;
        expect(cola.contains(insignia())).toBe(true);
        // El número va a la vista (no sólo un punto de color) y la frase completa es para el lector.
        expect(insignia()!.querySelector('[aria-hidden="true"]')!.textContent).toBe('+2');
        expect(insignia()!.querySelector('.sr-only')!.textContent).toBe('2 avisos nuevos sin ver');
        // Sólo la cola la lleva.
        expect(botones()[1]!.querySelector('[data-insignia]')).toBeNull();
        expect(botones()[2]!.querySelector('[data-insignia]')).toBeNull();
    });

    it('con uno, en singular', () => {
        render(<ZonasDeLaSala zonas={ZONAS} pestana="mapa" avisosSinVer={1} alElegir={() => {}} />);

        expect(insignia()!.querySelector('.sr-only')!.textContent).toBe('1 aviso nuevo sin ver');
    });

    it('la insignia no anima: no hay nada que apagar con prefers-reduced-motion', () => {
        render(<ZonasDeLaSala zonas={ZONAS} pestana="mapa" avisosSinVer={3} alElegir={() => {}} />);

        expect(insignia()!.className).not.toContain('animate');
        expect(botones()[0]!.className).not.toContain('animate');
    });

    it('cada pestaña avisa su número al pulsarla', () => {
        const alElegir = vi.fn();
        render(<ZonasDeLaSala zonas={ZONAS} pestana="cola" avisosSinVer={0} alElegir={alElegir} />);

        botones().forEach((b) => fireEvent.click(b));

        expect(alElegir.mock.calls.map((c) => c[0])).toEqual([1, 2, 3]);
    });
});
```

Crear `resources/js/consola/pages/Sala.avisosNuevos.test.tsx`:

```tsx
import type { ReactNode } from 'react';
import { act, fireEvent, render } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import Sala from './Sala';

vi.mock('@inertiajs/react', () => ({ Head: () => null, Link: (p: { children: unknown }) => <a>{String(p.children)}</a>, usePage: () => ({ props: { app: { nombre: 'Seguridad', demostracion: false }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: [] } } } }) }));
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/marco', () => ({ estaEnUnMarco: () => false }));
vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: () => {} }));
vi.mock('@/consola/sala/useMapaEnOtraVentana', () => ({ useMapaEnOtraVentana: () => ({ abierta: false, ocultoAqui: false, abrir: vi.fn(), ocultarAqui: vi.fn(), mostrarAqui: vi.fn() }) }));
vi.mock('@/consola/components/sala/MapaVivo', () => ({ MapaVivo: ({ barra }: { barra?: ReactNode }) => <section aria-label="Mapa">{barra}</section> }));
vi.mock('@/consola/components/sala/FichaDeIncidente', () => ({ FichaDeIncidente: () => null }));
vi.mock('@/consola/components/sala/ResaltadoDeDemostracion', () => ({ ResaltadoDeDemostracion: () => null }));
vi.mock('@/consola/components/sala/ModoDemostracion', () => ({
    useModoDemostracion: () => ({ estado: null, reproduccion: { paso: null, reproduciendo: false, ocupado: false, error: null }, aviso: null, guiado: true, setGuiado: () => {}, reproductor: {}, detener: async () => {}, panelRef: { current: null } }),
    BotonDeDemostracion: () => null,
    PanelDeDemostracion: () => null,
}));

const SALA = { incidentes: [], patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };

const denunciaNueva = { id: 2, folio: '2026-000002', tipo: 'Ruidos molestos', tipo_codigo: 'ruidos', prioridad: 'media', estado: 'sin_confirmar', direccion: 'Santa Julia 120', latitud: null, longitud: null, origen: 'ciudadano', creado_en: '2026-11-18T08:06:40-03:00' };

const nav = () => document.querySelector<HTMLElement>('nav[aria-label="Zonas de la sala"]') as HTMLElement;
const insignia = () => nav().querySelector<HTMLElement>('[data-insignia="avisos-nuevos"]');
const anuncio = () => document.querySelector<HTMLElement>('[data-anuncio="avisos-nuevos"]') as HTMLElement;

beforeEach(() => restablecerParaPruebas());

/*
 * Producción, 18-nov-2026: con el operador en «2 · Tablero» o «3 · Mapa», una
 * denuncia nueva caía en una zona escondida y nada en la pantalla lo decía.
 */
describe('Sala: aviso de denuncia nueva', () => {
    it('la región del anuncio existe desde el primer render, vacía (si naciera con su texto, el lector no lo anunciaría)', () => {
        render(<Sala sala={SALA} />);

        expect(anuncio()).not.toBeNull();
        expect(anuncio().getAttribute('role')).toBe('status');
        expect(anuncio().className).toContain('sr-only');
        expect(anuncio().textContent).toBe('');
        expect(insignia()).toBeNull();
    });

    it('en otra zona, una denuncia nueva deja la insignia en «1 · Cola» y se anuncia sin la dirección', () => {
        render(<Sala sala={SALA} />);
        act(() => despachar({ tipo: 'pestana', pestana: 'tablero' }));

        act(() => despachar({ tipo: 'incidente/creado', incidente: denunciaNueva }));

        expect(insignia()).not.toBeNull();
        expect(insignia()!.textContent).toContain('1 aviso nuevo sin ver');
        expect(anuncio().textContent).toBe('Aviso nuevo por confirmar: 2026-000002 · Ruidos molestos');
        expect(anuncio().textContent).not.toContain('Santa Julia');
    });

    it('al pasar a la cola la insignia se va', () => {
        render(<Sala sala={SALA} />);
        act(() => despachar({ tipo: 'pestana', pestana: 'mapa' }));
        act(() => despachar({ tipo: 'incidente/creado', incidente: denunciaNueva }));
        expect(insignia()).not.toBeNull();

        fireEvent.click(nav().querySelector('button') as HTMLButtonElement);

        expect(insignia()).toBeNull();
    });

    it('mirando la cola no hay insignia, pero se anuncia igual', () => {
        render(<Sala sala={SALA} />);

        act(() => despachar({ tipo: 'incidente/creado', incidente: denunciaNueva }));

        expect(insignia()).toBeNull();
        expect(anuncio().textContent).toBe('Aviso nuevo por confirmar: 2026-000002 · Ruidos molestos');
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 2 --rojo 'npx vitest run resources/js/consola/sala/avisosNuevos.test.ts resources/js/consola/sala/useAvisosNuevos.test.tsx resources/js/consola/sala/sonido.test.ts resources/js/consola/components/sala/ZonasDeLaSala.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx'
```

**Paso 3 — `resources/js/consola/sala/avisosNuevos.ts` (crear, completo):**

```ts
/*
 * Avisos nuevos por confirmar (prueba en terreno del 18-nov-2026): una
 * denuncia entraba muda. `alertas.ts` sólo avisa por plazo y por pánico; esto
 * avisa de la LLEGADA de un `sin_confirmar`.
 *
 * Lógica pura, como `alertas.ts`: compara la lista de avisos de ahora con la
 * de la evaluación anterior.
 *
 *   · La primera evaluación no avisa nada: lo que ya estaba al abrir la sala
 *     no es nuevo.
 *   · `nuevos`: los ids que no estaban. Son los que suenan y se anuncian.
 *   · `sinVer`: los nuevos que llegaron mientras el operador miraba otra zona
 *     y siguen en la cola. Mirar la cola los limpia; confirmar o descartar un
 *     aviso lo saca.
 *
 * Un pánico nunca pasa por acá: nace `pendiente`, no `sin_confirmar`.
 */
import type { Incidente } from './tipos';

export interface EstadoDeAvisosNuevos {
    /** Los avisos de la evaluación anterior. */
    conocidos: ReadonlySet<number>;
    /** Los que llegaron sin que se mirara la cola y siguen ahí. */
    sinVer: ReadonlySet<number>;
}

export function evaluarAvisosNuevos(
    anterior: EstadoDeAvisosNuevos | null,
    avisos: readonly number[],
    viendoLaCola: boolean,
): { estado: EstadoDeAvisosNuevos; nuevos: number[] } {
    const conocidos = new Set(avisos);

    if (anterior === null) {
        return { estado: { conocidos, sinVer: new Set() }, nuevos: [] };
    }

    const nuevos = avisos.filter((id) => !anterior.conocidos.has(id));
    const sinVer = new Set<number>();

    if (!viendoLaCola) {
        for (const id of anterior.sinVer) {
            if (conocidos.has(id)) {
                sinVer.add(id);
            }
        }
        for (const id of nuevos) {
            sinVer.add(id);
        }
    }

    return { estado: { conocidos, sinVer }, nuevos };
}

/**
 * Lo que dice la región viva. Sólo folio y tipo: ni la dirección ni nada del
 * reportante (lo mismo que ya muestra la alerta de plazo).
 */
export function textoDeAvisosNuevos(nuevos: readonly number[], incidentes: Record<number, Incidente>): string {
    if (nuevos.length > 1) {
        return `${nuevos.length} avisos nuevos por confirmar.`;
    }

    const unico = nuevos[0] === undefined ? undefined : incidentes[nuevos[0]];

    if (!unico) {
        return 'Aviso nuevo por confirmar.';
    }

    return `Aviso nuevo por confirmar: ${unico.folio} · ${unico.tipo ?? 'Sin tipo'}`;
}
```

**Paso 4 — `resources/js/consola/sala/sonido.ts` (tres ediciones):**

4.1. En el comentario de cabecera, reemplazar el bloque:

```ts
 * Tres patrones que se distinguen sin mirar la pantalla:
 *   · por vencer: dos tonos suaves.
 *   · vencido / recordatorio: tres tonos agudos.
 *   · pánico: una sirena que sube y baja.
```

por:

```ts
 * Cuatro patrones que se distinguen sin mirar la pantalla:
 *   · por vencer: dos tonos suaves que suben.
 *   · vencido / recordatorio: tres tonos agudos.
 *   · pánico: una sirena que sube y baja.
 *   · aviso nuevo por confirmar: dos tonos graves que BAJAN (18-nov-2026).
```

4.2. Reemplazar la línea `export function sonar(nivel: NivelDeAlerta): void {` por:

```ts
/** Lo que puede sonar: los niveles de alerta y la llegada de un aviso por confirmar. */
export type Sonido = NivelDeAlerta | 'aviso_nuevo';

export function sonar(nivel: Sonido): void {
```

4.3. Dentro del `switch (nivel)` de `sonar`, después del bloque de `case 'por_vencer': case 'resumen':` (después de su `break;`) y antes de la `}` que cierra el `switch`, agregar:

```ts
        case 'aviso_nuevo':
            // Al revés que «por vencer» (660 → 784, sube): acá baja, para no confundirlos.
            tono(c, 587, 0, 0.12, 0.14);
            tono(c, 440, 0.16, 0.2, 0.14);
            break;
```

**Paso 5 — `resources/js/consola/sala/useAvisosNuevos.ts` (crear, completo):**

```ts
/*
 * Conecta `avisosNuevos.ts` con la sala: suena, cuenta los que quedaron sin
 * ver y arma el texto de la región viva. Lo usa `pages/Sala.tsx`, una vez.
 *
 * El sonido respeta la preferencia de siempre (`sonido.ts`, «Silenciado»):
 * en silencio no suena, pero la insignia y el anuncio siguen. El sonido nunca
 * es el único aviso.
 */
import { useEffect, useRef, useState } from 'react';
import { type EstadoDeAvisosNuevos, evaluarAvisosNuevos, textoDeAvisosNuevos } from './avisosNuevos';
import { sonar } from './sonido';
import { leerEstado, useSala } from './store';

export interface AvisosNuevos {
    /** Cuántos avisos llegaron sin que se mirara la cola y siguen ahí. */
    sinVer: number;
    /** El texto de la región viva; vacío hasta el primer aviso nuevo. */
    anuncio: string;
}

export function useAvisosNuevos(conSonido: boolean): AvisosNuevos {
    const avisos = useSala((e) => e.listas.avisos);
    const pestana = useSala((e) => e.pestana);
    const estado = useRef<EstadoDeAvisosNuevos | null>(null);
    const sonido = useRef(conSonido);
    sonido.current = conSonido;
    const [sinVer, setSinVer] = useState(0);
    const [anuncio, setAnuncio] = useState('');

    useEffect(() => {
        const r = evaluarAvisosNuevos(estado.current, avisos, pestana === 'cola');
        estado.current = r.estado;
        setSinVer(r.estado.sinVer.size);

        if (r.nuevos.length === 0) {
            return;
        }

        if (sonido.current) {
            sonar('aviso_nuevo');
        }
        setAnuncio(textoDeAvisosNuevos(r.nuevos, leerEstado().incidentes));
    }, [avisos, pestana]);

    return { sinVer, anuncio };
}
```

**Paso 6 — `resources/js/consola/components/sala/ZonasDeLaSala.tsx` (crear, completo):**

```tsx
/*
 * Las pestañas de zona de la sala por debajo de 1280 px (Cola, Tablero, Mapa):
 * ahí se ve UNA zona a la vez. Vivían sueltas en `pages/Sala.tsx`.
 *
 * La insignia de «1 · Cola» (18-nov-2026): cuántos avisos por confirmar
 * llegaron mientras el operador miraba otra zona. El número va a la vista y la
 * frase completa es para el lector de pantalla: el color nunca va solo. No
 * anima, así que no hay nada que apagar con `prefers-reduced-motion`.
 * `bg-acento` + `text-sobre-acento` es el par del botón primario, medido en
 * `Boton.tsx` (7,5:1 en claro, 9,2:1 en oscuro).
 */
import type { Pestana } from '@/consola/sala/tipos';

interface PropsDeZonas {
    zonas: ReadonlyArray<{ clave: Pestana; etiqueta: string }>;
    pestana: Pestana;
    /** Avisos por confirmar que llegaron sin que se mirara la cola. */
    avisosSinVer: number;
    alElegir: (numero: 1 | 2 | 3) => void;
}

export function ZonasDeLaSala({ zonas, pestana, avisosSinVer, alElegir }: PropsDeZonas) {
    return (
        <nav data-demo="zonas" aria-label="Zonas de la sala" className="flex gap-1 border-b border-borde px-4 py-1 xl:hidden">
            {zonas.map((zona, indice) => (
                <button
                    key={zona.clave}
                    type="button"
                    aria-pressed={pestana === zona.clave}
                    onClick={() => alElegir((indice + 1) as 1 | 2 | 3)}
                    className="inline-flex min-h-[36px] items-center gap-1.5 rounded-consola-sm px-3 text-sm aria-pressed:bg-superficie-2 aria-pressed:font-bold focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco"
                >
                    <span>{`${indice + 1} · ${zona.etiqueta}`}</span>
                    {zona.clave === 'cola' && avisosSinVer > 0 ? (
                        <span data-insignia="avisos-nuevos" className="rounded-full bg-acento px-1.5 text-xs font-bold tabular-nums text-sobre-acento">
                            <span aria-hidden="true">{`+${avisosSinVer}`}</span>
                            <span className="sr-only">{avisosSinVer === 1 ? '1 aviso nuevo sin ver' : `${avisosSinVer} avisos nuevos sin ver`}</span>
                        </span>
                    ) : null}
                </button>
            ))}
        </nav>
    );
}
```

Nota para el test del Paso 1: `botones().map((b) => b.textContent)` espera `'1 · Cola'` exacto cuando no hay insignia; por eso el texto va en UN `<span>` con una sola cadena.

**Paso 7 — `resources/js/consola/pages/Sala.tsx` (cuatro ediciones; `const PESTANAS` y `enfocarZona` NO se tocan):**

7.1. Imports. Después de la línea `import { Tablero } from '@/consola/components/sala/Tablero';` agregar:

```tsx
import { ZonasDeLaSala } from '@/consola/components/sala/ZonasDeLaSala';
```

y después de la línea `import { desbloquear, guardarPreferencia, leerPreferencia } from '@/consola/sala/sonido';` agregar:

```tsx
import { useAvisosNuevos } from '@/consola/sala/useAvisosNuevos';
```

7.2. Después de la línea `const [conSonido, setConSonido] = useState(leerPreferencia);` agregar:

```tsx
    // Avisos por confirmar recién llegados (18-nov-2026): suenan, se anuncian y dejan la insignia en «1 · Cola».
    const avisosNuevos = useAvisosNuevos(conSonido);
```

7.3. Inmediatamente después de la línea `<AvisosDeTerritorio />` agregar:

```tsx
            {/*
             * Región viva de los avisos nuevos por confirmar. Existe SIEMPRE,
             * vacía: un `role="status"` que se monta junto con su texto no se
             * anuncia. Arriba y no junto a las pestañas: `sr-only` es absoluto y
             * acá queda dentro de la primera pantalla, sin alargar la columna.
             */}
            <p role="status" data-anuncio="avisos-nuevos" className="sr-only">{avisosNuevos.anuncio}</p>
```

7.4. Reemplazar el bloque completo:

```tsx
            <nav data-demo="zonas" aria-label="Zonas de la sala" className="flex gap-1 border-b border-borde px-4 py-1 xl:hidden">
                {PESTANAS.map((p, indice) => (
                    <button key={p.clave} type="button" aria-pressed={pestana === p.clave} onClick={() => enfocarZona((indice + 1) as 1 | 2 | 3)} className="min-h-[36px] rounded-consola-sm px-3 text-sm aria-pressed:bg-superficie-2 aria-pressed:font-bold focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco">
                        {indice + 1} · {p.etiqueta}
                    </button>
                ))}
            </nav>
```

por:

```tsx
            <ZonasDeLaSala zonas={PESTANAS} pestana={pestana} avisosSinVer={avisosNuevos.sinVer} alElegir={enfocarZona} />
```

**Paso 8 — verde y vecinos:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 2 'npx vitest run resources/js/consola/sala/avisosNuevos.test.ts resources/js/consola/sala/useAvisosNuevos.test.tsx resources/js/consola/sala/sonido.test.ts resources/js/consola/components/sala/ZonasDeLaSala.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/pages/Sala.sinDemostracion.test.tsx resources/js/consola/pages/Sala.demo.test.tsx resources/js/consola/components/sala/AvisosDeSla.test.tsx resources/js/consola/components/sala/BotonDeSonido.test.tsx'
bash "$S/verificar.sh" sala-al-dia-y-patrullas 2 'npx tsc --noEmit'
```

**Paso 9 — commit:**

```bash
git add -- resources/js/consola/sala/avisosNuevos.ts resources/js/consola/sala/avisosNuevos.test.ts resources/js/consola/sala/useAvisosNuevos.ts resources/js/consola/sala/useAvisosNuevos.test.tsx resources/js/consola/sala/sonido.test.ts resources/js/consola/components/sala/ZonasDeLaSala.tsx resources/js/consola/components/sala/ZonasDeLaSala.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx
git commit --only -m "feat(sala): un aviso nuevo por confirmar suena, se anuncia y deja una insignia en la cola" -- resources/js/consola/sala/avisosNuevos.ts resources/js/consola/sala/avisosNuevos.test.ts resources/js/consola/sala/useAvisosNuevos.ts resources/js/consola/sala/useAvisosNuevos.test.tsx resources/js/consola/sala/sonido.ts resources/js/consola/sala/sonido.test.ts resources/js/consola/components/sala/ZonasDeLaSala.tsx resources/js/consola/components/sala/ZonasDeLaSala.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx resources/js/consola/pages/Sala.tsx
```

**Aceptación:**

- Un `sin_confirmar` que llega (por evento o por reconciliación) suena con `aviso_nuevo`, distinto del pánico y del «por vencer»; en «Silenciado» no suena.
- Con el operador en Tablero o Mapa, «1 · Cola» muestra `+N` y el lector lee «N avisos nuevos sin ver»; al pasar a la cola se limpia.
- La región `role="status"` existe vacía desde el primer render y anuncia sólo folio y tipo.
- Lo que ya estaba al abrir no suena; un pánico no pasa por acá; nada anima.

## Tarea 3: «Patrullas en turno» en el tablero

**Archivos:**

- Nuevo: `resources/js/consola/components/sala/PatrullasEnTurno.tsx`
- Nuevo: `resources/js/consola/components/sala/PatrullasEnTurno.test.tsx`
- Modificar: `resources/js/consola/components/sala/Tablero.tsx`

**Contrato:**

- `PatrullasEnTurno()` — una franja (`<section aria-labelledby="patrullas-en-turno-titulo" data-demo="franja:patrullas">`) con el título «Patrullas en turno» y la cantidad, y una ficha por cada patrulla de `estado.patrullas`, ordenadas por código (orden numérico: `M-2` antes que `M-10`). Cada ficha (`<li data-patrulla="<codigo>">`) dice: código y tipo; estado con forma + palabra (`estado_label` del servidor, o `PÁNICO` si `en_panico`); «Atiende <folio>» si `incidente_id` no es null; y la antigüedad de la posición.
- Se dibuja SIEMPRE: sin patrullas dice «Ninguna patrulla con turno abierto.»; una patrulla sin GPS dice «Sin posición aún».
- Un botón «Ocultar / Ver» (`aria-expanded`, `aria-controls`) pliega la lista; 44 px de alto en el teléfono.
- `antiguedadDePosicion(patrulla, ahora): string` — exportada: `Sin posición aún` (sin coordenadas o sin fecha), `Posición recién` (< 1 min), `Posición hace N min` (< 60), `Posición hace N h`.
- Se actualiza sola con `turno.actualizado` y `vehiculo.posicion` porque lee el store. La antigüedad se recalcula una vez por minuto (no con cada tic del reloj).
- **No muestra tripulación**: `PatrullaDeSalaData` no la trae (ver «Fuera de alcance»).

**Paso 1 — el test, completo (crear `resources/js/consola/components/sala/PatrullasEnTurno.test.tsx`):**

```tsx
import { act, fireEvent, render, screen } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import type { Incidente, Patrulla, Sala } from '@/consola/sala/tipos';
import { antiguedadDePosicion, PatrullasEnTurno } from './PatrullasEnTurno';
import { Tablero } from './Tablero';

// Sólo los necesita `Tablero` (la franja lee nada más que el store).
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string, p?: { incidente?: number; record?: number }) => `/${nombre}/${p?.incidente ?? p?.record ?? ''}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => true }));

const AHORA = Date.parse('2026-11-18T08:10:00-03:00');

function patrulla(extra: Partial<Patrulla> & { turno_id: number; codigo: string }): Patrulla {
    return { tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: null, longitud: null, actualizado_en: null, incidente_id: null, en_panico: false, ...extra };
}

function incidente(extra: Partial<Incidente> & { id: number }): Incidente {
    return { folio: `2026-00000${extra.id}`, tipo: 'Robo', tipo_codigo: null, prioridad: 'media', estado: 'pendiente', estado_label: 'Pendiente', origen: 'ciudadano', direccion: null, latitud: null, longitud: null, resumen: null, es_panico: false, turno_id: null, patrulla: null, creado_en: '2026-11-18T08:00:00-03:00', asignado_en: null, recibido_en: null, actualizado_en: '2026-11-18T08:00:00-03:00', en_cola_de: null, posicion_en_cola: null, sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null, turno_origen_id: null, patrulla_origen: null, enterado_en: null, ...extra };
}

function sala(incidentes: Incidente[], patrullas: Patrulla[]): Sala {
    return { incidentes, patrullas, umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };
}

const franja = () => document.querySelector<HTMLElement>('section[data-demo="franja:patrullas"]') as HTMLElement;
const fichaDe = (codigo: string) => franja().querySelector<HTMLElement>(`[data-patrulla="${codigo}"]`);
const codigos = () => Array.from(franja().querySelectorAll<HTMLElement>('[data-patrulla]')).map((f) => f.getAttribute('data-patrulla'));

beforeEach(() => {
    restablecerParaPruebas();
    despachar({ tipo: 'tick', ahora: AHORA });
});

/*
 * Producción, 18-nov-2026: «al abrir turno no aparece la patrulla en el
 * tablero». El tablero sólo tenía columnas de incidentes; un móvil con turno
 * abierto se veía en el mapa (y sólo con GPS) y en un contador.
 */
describe('PatrullasEnTurno', () => {
    it('se dibuja siempre: sin patrullas ni incidentes lo dice con palabras', () => {
        render(<PatrullasEnTurno />);

        expect(screen.getByRole('region', { name: /patrullas en turno/i })).toBe(franja());
        expect(franja().textContent).toContain('Ninguna patrulla con turno abierto.');
        expect(franja().querySelector('h2')!.textContent).toContain('0');
    });

    it('un turno recién abierto aparece en el acto, aunque todavía no tenga GPS', () => {
        render(<PatrullasEnTurno />);

        act(() => despachar({ tipo: 'turno/actualizado', turno: { turno_id: 4, abierto: true, patrulla: patrulla({ turno_id: 4, codigo: 'M-04' }) } }));

        const ficha = fichaDe('M-04');
        expect(ficha).not.toBeNull();
        expect(ficha!.textContent).toContain('M-04');
        expect(ficha!.textContent).toContain('Automóvil');
        expect(ficha!.textContent).toContain('Disponible');
        expect(ficha!.textContent).toContain('Sin posición aún');
        expect(franja().querySelector('h2')!.textContent).toContain('1');
        expect(franja().textContent).not.toContain('Ninguna patrulla con turno abierto.');
    });

    it('con incidentes abiertos también aparece, y la ocupada dice qué atiende y hace cuánto reportó', () => {
        despachar({
            tipo: 'sala/cargar',
            sala: sala(
                [incidente({ id: 9, estado: 'asignado', estado_label: 'Asignado', turno_id: 7, patrulla: 'P-07' }), incidente({ id: 3 })],
                [patrulla({ turno_id: 7, codigo: 'P-07', estado_despacho: 'en_camino', estado_label: 'En camino', estado_despacho_para_mostrar: 'en_camino', latitud: -34.07, longitud: -70.73, actualizado_en: '2026-11-18T08:07:00-03:00', incidente_id: 9 })],
            ),
        });
        render(<PatrullasEnTurno />);

        const ficha = fichaDe('P-07')!;
        expect(ficha.textContent).toContain('En camino');
        expect(ficha.textContent).toContain('Atiende 2026-000009');
        expect(ficha.textContent).toContain('Posición hace 3 min');
    });

    it('si atiende un incidente que la sala no tiene a la vista, no inventa un folio', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 7, codigo: 'P-07', incidente_id: 99 })]) });
        render(<PatrullasEnTurno />);

        expect(fichaDe('P-07')!.textContent).toContain('Atiende un incidente');
    });

    it('la antigüedad avanza con el reloj de la sala', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 7, codigo: 'P-07', latitud: -34.07, longitud: -70.73, actualizado_en: '2026-11-18T08:07:00-03:00' })]) });
        render(<PatrullasEnTurno />);
        expect(fichaDe('P-07')!.textContent).toContain('Posición hace 3 min');

        act(() => despachar({ tipo: 'tick', ahora: AHORA + 2 * 60_000 }));

        expect(fichaDe('P-07')!.textContent).toContain('Posición hace 5 min');
    });

    it('la primera posición GPS reemplaza «Sin posición aún»', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04' })]) });
        render(<PatrullasEnTurno />);
        expect(fichaDe('M-04')!.textContent).toContain('Sin posición aún');

        act(() => despachar({ tipo: 'patrulla/posicion', patrulla: { id: 1, codigo: 'M-04', tipo: 'auto', tipo_label: 'Automóvil', estado: null, estado_label: null, estado_despacho_para_mostrar: null, turno_id: 4, latitud: -34.07, longitud: -70.73, actualizado_en: '2026-11-18T08:09:40-03:00' } }));

        expect(fichaDe('M-04')!.textContent).toContain('Posición recién');
        expect(fichaDe('M-04')!.textContent).toContain('Disponible');
    });

    it('un turno cerrado sale de la franja', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04' })]) });
        render(<PatrullasEnTurno />);
        expect(fichaDe('M-04')).not.toBeNull();

        act(() => despachar({ tipo: 'turno/actualizado', turno: { turno_id: 4, abierto: false, patrulla: null } }));

        expect(fichaDe('M-04')).toBeNull();
        expect(franja().textContent).toContain('Ninguna patrulla con turno abierto.');
    });

    it('una patrulla con su propio pánico lo dice con palabra y forma, no con color', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04', en_panico: true })]) });
        render(<PatrullasEnTurno />);

        expect(fichaDe('M-04')!.textContent).toContain('PÁNICO');
        expect(fichaDe('M-04')!.textContent).toContain('⚠');
        expect(fichaDe('M-04')!.textContent).not.toContain('Disponible');
    });

    it('cada estado lleva una forma además de la palabra', () => {
        despachar({
            tipo: 'sala/cargar',
            sala: sala([], [
                patrulla({ turno_id: 1, codigo: 'M-01' }),
                patrulla({ turno_id: 2, codigo: 'M-02', estado_despacho: 'en_sitio', estado_label: 'En sitio', estado_despacho_para_mostrar: 'en_sitio' }),
                patrulla({ turno_id: 3, codigo: 'M-03', estado_despacho: 'fuera_servicio', estado_label: 'Fuera de servicio', estado_despacho_para_mostrar: 'fuera_servicio' }),
            ]),
        });
        render(<PatrullasEnTurno />);

        expect(fichaDe('M-01')!.textContent).toContain('● Disponible');
        expect(fichaDe('M-02')!.textContent).toContain('■ En sitio');
        expect(fichaDe('M-03')!.textContent).toContain('○ Fuera de servicio');
    });

    it('van ordenadas por código, con orden numérico', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 10, codigo: 'M-10' }), patrulla({ turno_id: 2, codigo: 'M-2' }), patrulla({ turno_id: 1, codigo: 'B-1' })]) });
        render(<PatrullasEnTurno />);

        expect(codigos()).toEqual(['B-1', 'M-2', 'M-10']);
    });

    it('se puede plegar: el botón dice su estado, mide 44 px en el teléfono y esconde la lista', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04' })]) });
        render(<PatrullasEnTurno />);

        const boton = franja().querySelector('button') as HTMLButtonElement;
        const lista = document.getElementById(boton.getAttribute('aria-controls')!) as HTMLElement;
        expect(boton.getAttribute('aria-expanded')).toBe('true');
        expect(boton.getAttribute('aria-label')).toBe('Ocultar las patrullas en turno');
        expect(boton.className).toContain('min-h-[44px]');
        expect(boton.className).toContain('focus-visible:outline-foco');
        expect(lista.hidden).toBe(false);

        fireEvent.click(boton);

        expect(boton.getAttribute('aria-expanded')).toBe('false');
        expect(boton.getAttribute('aria-label')).toBe('Ver las patrullas en turno');
        expect(lista.hidden).toBe(true);
        // Plegada sigue diciendo cuántas hay.
        expect(franja().querySelector('h2')!.textContent).toContain('1');
    });

    it('no muestra a nadie por su nombre: la franja identifica al móvil', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04' })]) });
        render(<PatrullasEnTurno />);

        expect(franja().textContent).not.toMatch(/conductor|acompañante/i);
    });
});

describe('antiguedadDePosicion', () => {
    const conPunto = { latitud: -34.07, longitud: -70.73 };

    it('sin coordenadas o sin fecha: sin posición', () => {
        expect(antiguedadDePosicion({ latitud: null, longitud: null, actualizado_en: null }, AHORA)).toBe('Sin posición aún');
        expect(antiguedadDePosicion({ latitud: null, longitud: null, actualizado_en: '2026-11-18T08:09:00-03:00' }, AHORA)).toBe('Sin posición aún');
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: null }, AHORA)).toBe('Sin posición aún');
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: 'no es una fecha' }, AHORA)).toBe('Sin posición aún');
    });

    it('menos de un minuto: recién', () => {
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: '2026-11-18T08:09:30-03:00' }, AHORA)).toBe('Posición recién');
    });

    it('una fecha del futuro (relojes desfasados) no da minutos negativos', () => {
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: '2026-11-18T08:12:00-03:00' }, AHORA)).toBe('Posición recién');
    });

    it('minutos y horas', () => {
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: '2026-11-18T08:09:00-03:00' }, AHORA)).toBe('Posición hace 1 min');
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: '2026-11-18T07:11:00-03:00' }, AHORA)).toBe('Posición hace 59 min');
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: '2026-11-18T07:10:00-03:00' }, AHORA)).toBe('Posición hace 1 h');
        expect(antiguedadDePosicion({ ...conPunto, actualizado_en: '2026-11-18T05:00:00-03:00' }, AHORA)).toBe('Posición hace 3 h');
    });
});

describe('Tablero', () => {
    it('lleva la franja de patrullas arriba de las columnas, aunque no haya ningún incidente', () => {
        despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04' })]) });
        render(<Tablero />);

        const pendientes = document.querySelector('section[data-demo="columna:pendientes"]') as HTMLElement;
        const enCurso = document.querySelector('section[data-demo="columna:en-curso"]') as HTMLElement;
        expect(fichaDe('M-04')).not.toBeNull();
        expect(pendientes).not.toBeNull();
        expect(enCurso).not.toBeNull();
        // La franja va antes que las dos columnas en el DOM (y por lo tanto en la tabulación).
        expect(franja().compareDocumentPosition(pendientes) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();
        expect(franja().compareDocumentPosition(enCurso) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 3 --rojo 'npx vitest run resources/js/consola/components/sala/PatrullasEnTurno.test.tsx'
```

**Paso 3 — `resources/js/consola/components/sala/PatrullasEnTurno.tsx` (crear, completo):**

```tsx
/*
 * «Patrullas en turno» (prueba en terreno del 18-nov-2026): el tablero sólo
 * tenía columnas de incidentes, y un móvil con turno abierto se veía en el
 * mapa —sólo si ya tenía GPS— y en un contador. Acá va cada móvil con turno
 * abierto, haya o no incidentes y tenga o no posición.
 *
 * Lee `estado.patrullas` del store, que ya se actualiza con `turno.actualizado`
 * (abrir, cerrar, disponibilidad) y con `vehiculo.posicion`: no pide nada.
 *
 * Muestra sólo lo que trae `PatrullaDeSalaData`: el MÓVIL, nunca quién lo
 * conduce. La tripulación no está en ese dato a propósito (viaja también al
 * muro).
 *
 * Accesibilidad: el estado va con forma + palabra, nunca sólo con color; el
 * botón de plegar mide 44 px en el teléfono; nada anima. La antigüedad se
 * recalcula una vez por minuto: el selector devuelve el minuto, no el segundo,
 * así la franja no se repinta con cada tic del reloj.
 */
import { useId, useMemo, useState } from 'react';
import { useSala } from '@/consola/sala/store';
import type { Patrulla } from '@/consola/sala/tipos';

/** Una forma por estado (`estado_despacho_para_mostrar`): el color nunca va solo. */
const FORMA_DE_ESTADO: Record<string, string> = {
    disponible: '●',
    en_camino: '▶',
    en_sitio: '■',
    fuera_servicio: '○',
};

/** Hace cuánto reportó posición, en palabras. Sin coordenadas o sin fecha, lo dice. */
export function antiguedadDePosicion(patrulla: Pick<Patrulla, 'latitud' | 'longitud' | 'actualizado_en'>, ahora: number): string {
    if (patrulla.latitud === null || patrulla.longitud === null || patrulla.actualizado_en === null) {
        return 'Sin posición aún';
    }

    const desde = Date.parse(patrulla.actualizado_en);

    if (Number.isNaN(desde)) {
        return 'Sin posición aún';
    }

    const minutos = Math.max(0, Math.floor((ahora - desde) / 60_000));

    if (minutos < 1) {
        return 'Posición recién';
    }

    if (minutos < 60) {
        return `Posición hace ${minutos} min`;
    }

    return `Posición hace ${Math.floor(minutos / 60)} h`;
}

export function PatrullasEnTurno() {
    const patrullas = useSala((e) => e.patrullas);
    const incidentes = useSala((e) => e.incidentes);
    // El minuto en curso, en milisegundos: cambia una vez por minuto.
    const ahora = useSala((e) => Math.floor(e.ahora / 60_000) * 60_000);
    const [abierta, setAbierta] = useState(true);
    const idLista = useId();

    const lista = useMemo(() => Object.values(patrullas).sort((a, b) => a.codigo.localeCompare(b.codigo, 'es', { numeric: true })), [patrullas]);

    return (
        <section aria-labelledby="patrullas-en-turno-titulo" data-demo="franja:patrullas" className="flex-none rounded-consola border border-borde bg-superficie p-3">
            <div className="flex items-center gap-2">
                <h2 id="patrullas-en-turno-titulo" className="text-sm font-semibold uppercase tracking-wide text-atenuado">
                    Patrullas en turno <span className="ml-1 rounded-consola-sm bg-superficie-2 px-1.5 tabular-nums text-texto">{lista.length}</span>
                </h2>
                <button
                    type="button"
                    aria-expanded={abierta}
                    aria-controls={idLista}
                    // Contiene el texto visible («Ocultar» / «Ver») (2.5.3).
                    aria-label={`${abierta ? 'Ocultar' : 'Ver'} las patrullas en turno`}
                    onClick={() => setAbierta((a) => !a)}
                    className="ml-auto min-h-[44px] min-w-[44px] rounded-consola-sm border border-borde-control px-3 text-xs font-semibold text-texto focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco md:min-h-[32px]"
                >
                    {abierta ? 'Ocultar' : 'Ver'}
                </button>
            </div>

            <div id={idLista} hidden={!abierta}>
                {lista.length === 0 ? (
                    <p className="mt-2 text-sm text-atenuado">Ninguna patrulla con turno abierto.</p>
                ) : (
                    <ul className="mt-2 flex flex-wrap gap-2">
                        {lista.map((p) => {
                            const forma = p.en_panico ? '⚠' : (FORMA_DE_ESTADO[p.estado_despacho_para_mostrar] ?? '●');
                            const estado = p.en_panico ? 'PÁNICO' : p.estado_label;
                            const atiende = p.incidente_id === null ? null : `Atiende ${incidentes[p.incidente_id]?.folio ?? 'un incidente'}`;

                            return (
                                <li key={p.turno_id} data-patrulla={p.codigo} className="rounded-consola-sm border border-borde bg-superficie-2 px-2.5 py-1.5 text-sm text-texto">
                                    <p className="font-bold">
                                        {p.codigo} <span className="font-normal text-atenuado">{`· ${p.tipo_label}`}</span>
                                    </p>
                                    <p className={p.en_panico ? 'font-bold' : undefined}>
                                        <span aria-hidden="true">{`${forma} `}</span>
                                        {estado}
                                    </p>
                                    {atiende !== null ? <p>{atiende}</p> : null}
                                    <p className="text-xs text-atenuado">{antiguedadDePosicion(p, ahora)}</p>
                                </li>
                            );
                        })}
                    </ul>
                )}
            </div>
        </section>
    );
}
```

Nota para el test: `'● Disponible'` se arma con el `<span aria-hidden>` que contiene la forma MÁS un espacio (`{`${forma} `}`) seguido del texto del estado; no se cambia ese espacio.

**Paso 4 — `resources/js/consola/components/sala/Tablero.tsx` (dos ediciones):**

4.1. Después de la línea `import { ModalDeMotivo } from './ModalDeMotivo';` agregar:

```tsx
import { PatrullasEnTurno } from './PatrullasEnTurno';
```

4.2. En el `return` de `Tablero()`, reemplazar estas tres líneas (la apertura del contenedor y las dos columnas; las columnas se copian EXACTAMENTE como están, sin cambiar ninguna prop):

```tsx
        <div className="flex h-full flex-col gap-4 lg:flex-row">
            <Columna id="pendientes" titulo="Pendientes" incidentes={pendientes} filtrada={filtrada && listas.pendientes.length > 0} umbrales={umbrales} ahora={ahora} permisos={permisos} seleccion={seleccion} onAccion={onAccion} onAsignarPatrulla={onAsignarPatrulla} llegadas={SIN_LLEGADAS} enlaceAlPanel={enlaceAlPanel} />
            <Columna id="en-curso" titulo="En curso" incidentes={enCurso} filtrada={filtrada && listas.enCurso.length > 0} umbrales={umbrales} ahora={ahora} permisos={permisos} seleccion={seleccion} onAccion={onAccion} onAsignarPatrulla={onAsignarPatrulla} llegadas={llegadas} enlaceAlPanel={enlaceAlPanel} />
```

por:

```tsx
        <div className="flex h-full flex-col gap-4">
            {/* Los móviles con turno abierto, arriba y siempre: haya o no incidentes (18-nov-2026). */}
            <PatrullasEnTurno />
            <div className="flex min-h-0 flex-1 flex-col gap-4 lg:flex-row">
                <Columna id="pendientes" titulo="Pendientes" incidentes={pendientes} filtrada={filtrada && listas.pendientes.length > 0} umbrales={umbrales} ahora={ahora} permisos={permisos} seleccion={seleccion} onAccion={onAccion} onAsignarPatrulla={onAsignarPatrulla} llegadas={SIN_LLEGADAS} enlaceAlPanel={enlaceAlPanel} />
                <Columna id="en-curso" titulo="En curso" incidentes={enCurso} filtrada={filtrada && listas.enCurso.length > 0} umbrales={umbrales} ahora={ahora} permisos={permisos} seleccion={seleccion} onAccion={onAccion} onAsignarPatrulla={onAsignarPatrulla} llegadas={llegadas} enlaceAlPanel={enlaceAlPanel} />
            </div>
```

Los modales (`<ModalDeAsignacion …/>`, los dos `<ModalDeMotivo …/>` y el `<Modal …>`) quedan donde están, DESPUÉS del `</div>` nuevo y dentro del contenedor de afuera, cuyo `</div>` de cierre no cambia. Actualizar también la primera línea del comentario de cabecera del archivo: `El tablero (spec §4.1): pendientes y en curso` pasa a `El tablero (spec §4.1): las patrullas en turno arriba, y pendientes y en curso`.

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 3 'npx vitest run resources/js/consola/components/sala/PatrullasEnTurno.test.tsx resources/js/consola/components/sala/Tablero.test.tsx resources/js/consola/components/sala/listasDeLaSala.renders.test.tsx resources/js/consola/components/sala/rendersDeTarjetas.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx'
bash "$S/verificar.sh" sala-al-dia-y-patrullas 3 'npx tsc --noEmit'
```

**Paso 6 — commit:**

```bash
git add -- resources/js/consola/components/sala/PatrullasEnTurno.tsx resources/js/consola/components/sala/PatrullasEnTurno.test.tsx
git commit --only -m "feat(sala): el tablero muestra las patrullas en turno, con o sin GPS e incidentes" -- resources/js/consola/components/sala/PatrullasEnTurno.tsx resources/js/consola/components/sala/PatrullasEnTurno.test.tsx resources/js/consola/components/sala/Tablero.tsx
```

**Aceptación:**

- El tablero muestra «Patrullas en turno» arriba de «Pendientes» y «En curso», también con cero incidentes y con cero patrullas.
- Un turno recién abierto aparece con el evento `turno.actualizado`, sin GPS («Sin posición aún»); uno cerrado sale.
- Cada ficha: código, tipo, estado con forma y palabra, incidente que atiende y antigüedad de la posición. Ningún nombre de persona.
- El botón de plegar tiene `aria-expanded`, foco visible y 44 px en el teléfono.

## Tarea 4: «Mi turno», «Eventos» y «Salir» en el menú «Más», y las pestañas de zona fijas

**Archivos:**

- Nuevo: `resources/js/consola/lib/salir.ts`
- Nuevo: `resources/js/consola/lib/salir.test.ts`
- Nuevo: `resources/js/consola/components/sala/BarraDeSala.salida.test.tsx`
- Nuevo: `resources/js/consola/components/sala/ZonasDeLaSala.fija.test.tsx`
- Modificar: `resources/js/consola/components/ui/Marco.tsx`
- Modificar: `resources/js/consola/components/sala/BarraDeSala.tsx`
- Modificar: `resources/js/consola/components/sala/ZonasDeLaSala.tsx`
- Modificar: `resources/js/consola/pages/Sala.tsx`
- Modificar: `resources/js/consola/pages/Sala.test.tsx` (una aserción, Paso 8)

**Contrato:**

- `cerrarSesion(urlDeSalida: string): void` — `router.clearHistory()` y después `router.post(urlDeSalida)`, en ese orden. Es la salida que ya hacía el `Marco`, movida a un solo lugar; el `Marco` pasa a llamarla.
- En el teléfono, el menú «Más» de la sala suma, al final: enlace «Mi turno» (`consola.mi_turno`, sólo con `view_any_incidente`), enlace «Eventos» (`consola.eventos`, sólo con `view_any_activity`) y botón «Salir» (siempre; un `<form>` cuyo envío llama a `cerrarSesion(ruta('salir'))`). 44 px cada uno. En escritorio la barra no cambia.
- La barra de pestañas de zona queda `sticky` bajo 1280 px, debajo de la franja de pánico (`top` = `--consola-alto-franja-panico`), con fondo opaco, y sus botones pasan a 44 px. La columna que se desplaza suma el alto de esa barra (3,5 rem) a su `scroll-padding-top`, para que un control que recibe el foco no quede debajo (WCAG 2.4.11).

**Paso 1 — los tests, completos.**

Crear `resources/js/consola/lib/salir.test.ts`:

```ts
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { cerrarSesion } from './salir';

const llamadas = vi.hoisted(() => [] as string[]);
vi.mock('@inertiajs/react', () => ({
    router: {
        clearHistory: () => { llamadas.push('clearHistory'); },
        post: (url: string) => { llamadas.push(`post ${url}`); },
    },
}));

beforeEach(() => {
    llamadas.length = 0;
});

describe('cerrarSesion', () => {
    it('borra la clave del historial cifrado ANTES de pedir la salida, y la pide por POST', () => {
        cerrarSesion('/salir');

        // Sin clave, «Atrás» no puede descifrar la sala desde el historial (Ley 21.719).
        expect(llamadas).toEqual(['clearHistory', 'post /salir']);
    });
});
```

Crear `resources/js/consola/components/sala/BarraDeSala.salida.test.tsx`:

```tsx
import { fireEvent, render, screen, within } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { BarraDeSala } from './BarraDeSala';

const { rutaFalsa, permisos, salidas } = vi.hoisted(() => ({
    rutaFalsa: (nombre: string) => `/${nombre}`,
    permisos: { lista: [] as string[] },
    salidas: [] as string[],
}));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/permisos', () => ({ usePermiso: (nombre: string) => permisos.lista.includes(nombre) }));
vi.mock('@/consola/lib/salir', () => ({ cerrarSesion: (url: string) => { salidas.push(url); } }));

/** Simula un teléfono: la consulta `max-width: 767px` (bajo `md`) coincide. */
function simularPantalla(movil: boolean): void {
    vi.stubGlobal('matchMedia', (consulta: string) => ({
        matches: movil && consulta.includes('max-width'),
        media: consulta,
        addEventListener: () => {},
        removeEventListener: () => {},
    }));
}

beforeEach(() => {
    restablecerParaPruebas();
    despachar({ tipo: 'conexion', conexion: 'en_vivo' });
    permisos.lista = ['view_any_incidente', 'view_any_activity'];
    salidas.length = 0;
});
afterEach(() => vi.unstubAllGlobals());

const barra = () => render(<BarraDeSala alPantallaCompleta={() => {}} alAyuda={() => {}} nombre="Seguridad" />);
const mas = () => screen.getByRole('button', { name: /más opciones/i });

/** Abre «Más» y devuelve el menú. */
function abrirMenu(): HTMLElement {
    const boton = mas();
    fireEvent.click(boton);

    return document.getElementById(boton.getAttribute('aria-controls')!) as HTMLElement;
}

/*
 * Prueba en terreno, 18-nov-2026: desde el teléfono, la sala no tenía cómo
 * salir de la sesión ni cómo ir a «Mi turno» o a «Eventos»; había que pasar
 * por el Escritorio.
 */
describe('BarraDeSala en móvil: «Mi turno», «Eventos» y «Salir» en «Más»', () => {
    beforeEach(() => simularPantalla(true));

    it('«Más» ofrece «Mi turno» y «Eventos» como enlaces a sus pantallas', () => {
        barra();
        const menu = abrirMenu();

        expect(within(menu).getByRole('link', { name: 'Mi turno' }).getAttribute('href')).toBe('/consola.mi_turno');
        expect(within(menu).getByRole('link', { name: 'Eventos' }).getAttribute('href')).toBe('/consola.eventos');
    });

    it('«Salir» cierra la sesión con la misma salida que el Marco, por la ruta «salir»', () => {
        barra();
        const menu = abrirMenu();
        const salir = within(menu).getByRole('button', { name: 'Salir' });

        // Un formulario y un botón de envío: la salida cambia estado, nunca es un enlace.
        expect(salir.getAttribute('type')).toBe('submit');
        expect(salir.closest('form')).not.toBeNull();
        expect(salidas).toEqual([]);

        fireEvent.click(salir);

        expect(salidas).toEqual(['/salir']);
    });

    it('sin view_any_activity no se ofrece «Eventos»; sin view_any_incidente no se ofrece «Mi turno»; «Salir» está siempre', () => {
        permisos.lista = [];
        barra();
        const menu = abrirMenu();

        expect(within(menu).queryByRole('link', { name: 'Eventos' })).toBeNull();
        expect(within(menu).queryByRole('link', { name: 'Mi turno' })).toBeNull();
        expect(within(menu).getByRole('button', { name: 'Salir' })).not.toBeNull();
    });

    it('los tres miden 44 px y tienen foco visible', () => {
        barra();
        const menu = abrirMenu();

        for (const control of [within(menu).getByRole('link', { name: 'Mi turno' }), within(menu).getByRole('link', { name: 'Eventos' }), within(menu).getByRole('button', { name: 'Salir' })]) {
            expect(control.className).toContain('min-h-[44px]');
            expect(control.className).toContain('focus-visible:outline-foco');
        }
    });

    it('van al final del menú, agrupados y con nombre; «Salir» es lo último que se tabula y Tab vuelve al principio', () => {
        barra();
        const menu = abrirMenu();

        const grupo = within(menu).getByRole('navigation', { name: 'Otras pantallas y salida' });
        expect(grupo.contains(within(menu).getByRole('button', { name: 'Salir' }))).toBe(true);

        const enfocables = menu.querySelectorAll<HTMLElement>('a[href], button:not([disabled])');
        const ultimo = enfocables[enfocables.length - 1]!;
        expect(ultimo.textContent).toBe('Salir');

        ultimo.focus();
        fireEvent.keyDown(ultimo, { key: 'Tab' });
        expect(document.activeElement).toBe(enfocables[0]);
    });

    it('con el menú cerrado no están en la pantalla', () => {
        barra();

        expect(screen.queryByRole('button', { name: 'Salir' })).toBeNull();
        expect(screen.queryByRole('link', { name: 'Mi turno' })).toBeNull();
    });
});

describe('BarraDeSala en escritorio', () => {
    beforeEach(() => simularPantalla(false));

    it('la barra de escritorio no cambia: sin «Más», sin «Salir», sin «Mi turno» ni «Eventos»', () => {
        barra();

        expect(screen.queryByRole('button', { name: /más opciones/i })).toBeNull();
        expect(screen.queryByRole('button', { name: 'Salir' })).toBeNull();
        expect(screen.queryByRole('link', { name: 'Mi turno' })).toBeNull();
        expect(screen.queryByRole('link', { name: 'Eventos' })).toBeNull();
    });
});
```

Crear `resources/js/consola/components/sala/ZonasDeLaSala.fija.test.tsx`:

```tsx
import { render } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import type { Pestana } from '@/consola/sala/tipos';
import { ZonasDeLaSala } from './ZonasDeLaSala';

const ZONAS: ReadonlyArray<{ clave: Pestana; etiqueta: string }> = [
    { clave: 'cola', etiqueta: 'Cola' },
    { clave: 'tablero', etiqueta: 'Tablero' },
    { clave: 'mapa', etiqueta: 'Mapa' },
];

/*
 * Prueba en terreno, 18-nov-2026: en el teléfono, al desplazar la sala las
 * pestañas de zona se iban hacia arriba y había que volver al principio para
 * cambiar de zona (y para ver la insignia de avisos nuevos).
 */
describe('ZonasDeLaSala: fija bajo 1280 px', () => {
    it('queda pegada arriba, debajo de la franja de pánico, con fondo opaco', () => {
        const { container } = render(<ZonasDeLaSala zonas={ZONAS} pestana="cola" avisosSinVer={0} alElegir={() => {}} />);
        const clases = (container.querySelector('nav') as HTMLElement).className.split(/\s+/);

        expect(clases).toContain('sticky');
        // Debajo de la franja de pánico, que es `sticky top-0` y publica su alto en esta variable.
        expect(clases).toContain('top-[var(--consola-alto-franja-panico,0px)]');
        // Por encima del contenido que se desplaza y por debajo de la franja (z-30) y del menú «Más» (z-40).
        expect(clases).toContain('z-20');
        // Opaca: sin fondo, las tarjetas se verían a través de las pestañas.
        expect(clases).toContain('bg-lienzo');
        expect(clases).toContain('xl:hidden');
    });

    it('cada pestaña mide 44 px: es lo que más se toca en el teléfono', () => {
        const { container } = render(<ZonasDeLaSala zonas={ZONAS} pestana="cola" avisosSinVer={0} alElegir={() => {}} />);

        for (const boton of Array.from(container.querySelectorAll('button'))) {
            expect(boton.className).toContain('min-h-[44px]');
            expect(boton.className).not.toContain('min-h-[36px]');
        }
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 4 --rojo 'npx vitest run resources/js/consola/lib/salir.test.ts resources/js/consola/components/sala/BarraDeSala.salida.test.tsx resources/js/consola/components/sala/ZonasDeLaSala.fija.test.tsx'
```

**Paso 3 — `resources/js/consola/lib/salir.ts` (crear, completo):**

```ts
/*
 * Cerrar la sesión de la consola. Una sola implementación: la usan el `Marco`
 * y el menú «Más» de la sala.
 *
 * POST y no un enlace: cerrar sesión cambia el estado del servidor, y un GET
 * que cambia estado lo dispara cualquier precargador, cualquier antivirus que
 * sigue enlaces y cualquier `<img src>` que un tercero meta en un correo.
 * Inertia adjunta solo el `X-XSRF-TOKEN` de la cookie, así que la petición
 * sigue pasando por `VerifyCsrfToken`.
 *
 * Antes, la clave del historial cifrado (Ley 21.719): sin ella, las entradas
 * de la sala que quedan en el historial de esta pestaña son ilegibles, y
 * «Atrás» —por bfcache o antes de que termine la navegación a /login— hace
 * que Inertia vuelva a pedir la página al servidor, que ya no tiene sesión.
 * El servidor manda además `clearHistory` en la próxima página (ver
 * `routes/web.php`).
 *
 * La URL la arma quien llama con Ziggy (`ruta('salir')`): este archivo nunca
 * decide el destino.
 */
import { router } from '@inertiajs/react';

export function cerrarSesion(urlDeSalida: string): void {
    router.clearHistory();
    router.post(urlDeSalida);
}
```

**Paso 4 — `resources/js/consola/components/ui/Marco.tsx` (tres ediciones):**

4.1. Reemplazar `import { Head, Link, router, usePage } from '@inertiajs/react';` por:

```tsx
import { Head, Link, usePage } from '@inertiajs/react';
```

4.2. Después de la línea `import { useRuta } from '@/consola/lib/ruta';` agregar:

```tsx
import { cerrarSesion } from '@/consola/lib/salir';
```

4.3. Reemplazar la función `salir()` completa (desde `function salir() {` hasta su `}` de cierre, con todo su comentario) por:

```tsx
    function salir() {
        // POST y con la clave del historial borrada antes: ver `lib/salir.ts`.
        cerrarSesion(ruta('salir'));
    }
```

**Paso 5 — `resources/js/consola/components/sala/BarraDeSala.tsx` (cuatro ediciones):**

5.1. Después de la línea `import { useRuta } from '@/consola/lib/ruta';` agregar:

```tsx
import { cerrarSesion } from '@/consola/lib/salir';
```

5.2. Inmediatamente ANTES de la línea `const ENFOCABLES = 'a[href], button:not([disabled]), input:not([disabled]), select:not([disabled])';` agregar:

```tsx
/** Enlaces de «Más» a otras pantallas de la consola: 44 px, se tocan con el dedo. */
const CLASE_DE_ENLACE_DEL_MENU = 'flex min-h-[44px] items-center rounded-consola-sm px-3 text-sm font-medium text-texto underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco';

```

5.3. Dentro de `BarraDeSala()`, después de la línea `const irAlPanel = usePermiso('access_panel_admin');` agregar:

```tsx
    // Los mismos permisos que exige el `Marco` para estas dos pantallas. Sólo esconden.
    const verMiTurno = usePermiso('view_any_incidente');
    const verEventos = usePermiso('view_any_activity');
```

e inmediatamente ANTES de la línea `return (` del componente (la que abre `<header className="relative flex-none text-texto">`) agregar:

```tsx
    /*
     * Sólo en «Más» (teléfono, prueba en terreno del 18-nov-2026): la sala no
     * tenía cómo cerrar la sesión ni cómo ir a «Mi turno» o a «Eventos» sin
     * pasar por el Escritorio. `<Link>` de Inertia, en ESTA pestaña, como
     * «Escritorio»: son pantallas de la consola. La salida es un formulario
     * con POST, igual que en el `Marco` (`lib/salir.ts`). Sin mirar al
     * usuario: la sala exige sesión, así que «Salir» va siempre.
     */
    const salidaDelMenu = (
        <nav aria-label="Otras pantallas y salida" className="flex w-full flex-wrap items-center gap-2 border-t border-borde pt-3">
            {verMiTurno ? (
                <Link href={ruta('consola.mi_turno')} className={CLASE_DE_ENLACE_DEL_MENU}>
                    Mi turno
                </Link>
            ) : null}
            {verEventos ? (
                <Link href={ruta('consola.eventos')} className={CLASE_DE_ENLACE_DEL_MENU}>
                    Eventos
                </Link>
            ) : null}
            <form
                onSubmit={(evento) => {
                    evento.preventDefault();
                    cerrarSesion(ruta('salir'));
                }}
            >
                <Boton type="submit" variante="secundario">
                    Salir
                </Boton>
            </form>
        </nav>
    );
```

5.4. Dentro de `<MenuMas>`, reemplazar:

```tsx
                                <>
                                    {presencia}
                                    {secundarios(y(alPantallaCompleta), y(alAyuda), cerrar)}
                                </>
```

por:

```tsx
                                <>
                                    {presencia}
                                    {secundarios(y(alPantallaCompleta), y(alAyuda), cerrar)}
                                    {salidaDelMenu}
                                </>
```

La rama de escritorio (`{presencia}` + `{secundarios(alPantallaCompleta, alAyuda)}`) NO se toca. En el comentario de cabecera del archivo, en la frase que enumera lo que lleva «Más» (`lleva la presencia, Escritorio, Panel, modo noche, sonido, pantalla completa y la ayuda`), agregar al final de esa enumeración `, y al final «Mi turno», «Eventos» y «Salir»`.

**Paso 6 — `resources/js/consola/components/sala/ZonasDeLaSala.tsx` (dos ediciones):**

6.1. Reemplazar la línea del `<nav …>`:

```tsx
        <nav data-demo="zonas" aria-label="Zonas de la sala" className="flex gap-1 border-b border-borde px-4 py-1 xl:hidden">
```

por:

```tsx
        /*
         * Fija bajo 1280 px (18-nov-2026): ahí la columna de la sala se
         * desplaza entera y las pestañas —y su insignia de avisos nuevos— se
         * iban hacia arriba. `top` es el alto de la franja de pánico, que es
         * `sticky top-0 z-30` y lo publica en esa variable: las pestañas
         * quedan debajo de ella, no encima. `bg-lienzo`: opaca. `z-20`: sobre
         * el contenido, bajo la franja (30) y el menú «Más» (40). Mide 53 px
         * (44 + 8 de relleno + 1 de borde): `Sala.tsx` reserva 3,5 rem en su
         * `scroll-padding-top` para que no tape el foco (WCAG 2.4.11).
         */
        <nav data-demo="zonas" aria-label="Zonas de la sala" className="sticky top-[var(--consola-alto-franja-panico,0px)] z-20 flex gap-1 border-b border-borde bg-lienzo px-4 py-1 xl:hidden">
```

6.2. En el `className` del `<button>`, reemplazar `min-h-[36px]` por `min-h-[44px]` (nada más cambia en esa línea).

**Paso 7 — `resources/js/consola/pages/Sala.tsx` (dos ediciones):**

7.1. En el `<div>` raíz del `return`, reemplazar la clase `scroll-pt-[var(--consola-alto-franja-panico,0px)]` por `scroll-pt-[calc(var(--consola-alto-franja-panico,0px)_+_3.5rem)]`. La línea queda:

```tsx
        <div className={`flex h-dvh flex-col overflow-y-auto scroll-pt-[calc(var(--consola-alto-franja-panico,0px)_+_3.5rem)] bg-lienzo text-texto xl:overflow-visible xl:scroll-pt-0 ${modoNoche && temaOscuro ? 'modo-noche' : ''}`}>
```

(Los guiones bajos son los espacios de `calc()` en una clase arbitraria de Tailwind: no se reemplazan por espacios.)

7.2. En el comentario que está justo arriba de ese `<div>`, agregar al final del párrafo que empieza con `` `scroll-pt-…` (WCAG 2.4.11) `` (antes del ` */` que cierra el comentario):

```tsx
         *
         * A ese alto se le suman 3,5 rem: las pestañas de zona también quedan
         * pegadas arriba bajo 1280 px (`ZonasDeLaSala.tsx`, 53 px) y taparían
         * igual el control que recibe el foco.
```

**Paso 8 — `resources/js/consola/pages/Sala.test.tsx` (UNA aserción; nada más del archivo):**

En el test `'WCAG 2.4.11: la columna que se desplaza reserva arriba el alto de la franja de pánico pegada'`, reemplazar:

```tsx
        expect(clases).toContain('scroll-pt-[var(--consola-alto-franja-panico,0px)]');
```

por:

```tsx
        // Más 3,5 rem: las pestañas de zona también quedan pegadas arriba (ZonasDeLaSala.fija.test.tsx).
        expect(clases).toContain('scroll-pt-[calc(var(--consola-alto-franja-panico,0px)_+_3.5rem)]');
```

La línea siguiente (`expect(clases).toContain('xl:scroll-pt-0');`) no cambia.

**Paso 9 — verde y vecinos:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 4 'npx vitest run resources/js/consola/lib/salir.test.ts resources/js/consola/components/sala/BarraDeSala.salida.test.tsx resources/js/consola/components/sala/ZonasDeLaSala.fija.test.tsx resources/js/consola/components/sala/ZonasDeLaSala.test.tsx resources/js/consola/components/sala/BarraDeSala.test.tsx resources/js/consola/components/sala/BarraDeSala.movil.test.tsx resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx resources/js/consola/components/ui/Marco.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx'
bash "$S/verificar.sh" sala-al-dia-y-patrullas 4 'npx tsc --noEmit'
```

**Paso 10 — commit:**

```bash
git add -- resources/js/consola/lib/salir.ts resources/js/consola/lib/salir.test.ts resources/js/consola/components/sala/BarraDeSala.salida.test.tsx resources/js/consola/components/sala/ZonasDeLaSala.fija.test.tsx
git commit --only -m "feat(sala): el menú del teléfono suma Mi turno, Eventos y Salir, y las pestañas de zona quedan fijas" -- resources/js/consola/lib/salir.ts resources/js/consola/lib/salir.test.ts resources/js/consola/components/sala/BarraDeSala.salida.test.tsx resources/js/consola/components/sala/ZonasDeLaSala.fija.test.tsx resources/js/consola/components/ui/Marco.tsx resources/js/consola/components/sala/BarraDeSala.tsx resources/js/consola/components/sala/ZonasDeLaSala.tsx resources/js/consola/pages/Sala.tsx resources/js/consola/pages/Sala.test.tsx
```

**Aceptación:**

- En el teléfono, «Más» termina con «Mi turno» y «Eventos» (según permisos) y «Salir» (siempre); «Salir» llama a `cerrarSesion(ruta('salir'))`, la misma función que ahora usa el `Marco`.
- El foco sigue atrapado en el menú y «Salir» es el último enfocable.
- Bajo 1280 px las pestañas de zona quedan pegadas arriba, debajo de la franja de pánico, con fondo opaco y 44 px; la columna reserva su alto para no tapar el foco.
- La barra de escritorio y el `Marco` se ven y se comportan igual que antes.

## Tarea 5: la lista de incidentes del panel se refresca sola, y la documentación

**Archivos:**

- Nuevo: `tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php`
- Modificar: `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php`
- Modificar: `CHANGELOG.md`
- Modificar (sólo si el candado lo pide, Paso 6): `README.md`

**Contrato:**

- La tabla de `IncidenteResource` declara `->poll('30s')` (API de Filament 5.11.3: `Filament\Tables\Table\Concerns\CanPollRecords::poll()`). Vale para las cinco pestañas de `ListIncidentes` y refresca también los contadores de las pestañas (es el mismo componente Livewire).

**Paso 1 — el test, completo (crear `tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * Prueba en terreno, 18-nov-2026: con la lista de incidentes del panel
 * abierta, una denuncia nueva no aparecía hasta recargar la página a mano. La
 * sala de la consola se entera por Reverb; el panel no tenía nada.
 *
 * El contrato: la tabla se refresca sola cada 30 segundos, en todas las
 * pestañas del embudo. El refresco es del componente entero, así que los
 * contadores de las pestañas se actualizan con él.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
});

it('la tabla de incidentes declara un refresco automático de 30 segundos', function () {
    $this->actingAs($this->operador);

    $tabla = Livewire::test(ListIncidentes::class)->instance()->getTable();

    expect($tabla->getPollingInterval())->toBe('30s');
});

it('el refresco llega al HTML en cada pestaña del embudo', function (string $pestana) {
    $this->actingAs($this->operador);

    Livewire::test(ListIncidentes::class, ['activeTab' => $pestana])
        ->assertSeeHtml('wire:poll.30s');
})->with(['todos', 'sin_confirmar', 'pendientes', 'en_curso', 'cerrados']);
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php'
```

**Paso 3 — `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php` (una edición):** en `configure()`, reemplazar:

```php
        return $table
            // En una central, lo urgente y lo que lleva más tiempo esperando va arriba.
```

por:

```php
        return $table
            // La lista se refresca sola (18-nov-2026): una denuncia nueva no
            // aparecía hasta recargar a mano. 30 s y no menos: cada refresco
            // repite la consulta y los cinco contadores de las pestañas.
            // Livewire lo espacia solo cuando la pestaña queda en segundo plano.
            ->poll('30s')
            // En una central, lo urgente y lo que lleva más tiempo esperando va arriba.
```

No se cambia ninguna otra línea del archivo ni `ListIncidentes.php`.

**Paso 4 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado` (antes de la viñeta «Desvincular funcionario»), seguida de una línea en blanco:

```markdown
- **La sala de la consola ya no se queda atrás en silencio, y avisa cuando entra una denuncia.** Prueba en terreno del 18-nov-2026: una denuncia entró con la pestaña de la sala en segundo plano y no se vio hasta tres minutos después. Ahora la sala pide su estado al volver a primer plano, en cada reconexión y una vez por minuto mientras se ve (oculta no consulta). Un aviso nuevo «Por confirmar» suena con un tono propio (distinto del pánico; respeta «Silenciado»), se anuncia para el lector de pantalla y, en el teléfono, deja una insignia con la cantidad en «1 · Cola» mientras se mira otra zona. El tablero suma «Patrullas en turno»: cada móvil con turno abierto, su estado, el incidente que atiende y hace cuánto reportó posición, aunque no tenga GPS ni haya incidentes (muestra el móvil, no la tripulación). En el teléfono, «Más» suma «Mi turno», «Eventos» y «Salir», y las pestañas de zona quedan fijas al desplazar. En el panel, la lista de incidentes se refresca sola cada 30 segundos. **Al desplegar:** nada que configurar; no hay migraciones ni variables nuevas. **A saber:** con la lista de incidentes del panel abierta y a la vista, la sesión no vence por inactividad (el refresco cuenta como actividad), igual que ya ocurre con la sala. Candados: `resources/js/consola/sala/alDia.test.ts`, `resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx`, `resources/js/consola/sala/useAvisosNuevos.test.tsx`, `resources/js/consola/components/sala/PatrullasEnTurno.test.tsx`, `resources/js/consola/components/sala/BarraDeSala.salida.test.tsx`, `tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php`.

```

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php tests/Feature/IncidentesTablaCabeEnLaPantallaTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/CapturaEnLaTablaDeIncidentesTest.php tests/Feature/IncidentesTableRechazosTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" sala-al-dia-y-patrullas 5 './vendor/bin/pint --test app/Filament/Resources/Incidentes/Tables/IncidentesTable.php tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php'
bash "$S/verificar.sh" sala-al-dia-y-patrullas 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

**Paso 6 — el contador del README (sólo si hace falta):** `tests/Feature/DocumentacionAlDiaTest.php:303-322` exige que el número de `(N+ pruebas)` del `README.md` (hoy `README.md:54`, «4750+ pruebas») no supere la cantidad real de `it(`/`test(` de `tests/Feature` y `tests/Unit` ni quede más de 100 por debajo. Este plan suma 2 declaraciones PHP, así que normalmente NO hay que tocarlo. **Sólo si** `DocumentacionAlDiaTest.php` falla en el Paso 5 con el mensaje «El README declara … pruebas y la suite ya tiene …», se reemplaza en `README.md:54` el número por la cantidad real que dice ese mensaje, redondeada hacia abajo a la decena (p. ej. 4853 → `4850+ pruebas`), se repite el Paso 5 y `README.md` se suma al commit. Si el test pasa, `README.md` no se toca.

**Paso 7 — commit:**

```bash
git add -- tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php
git commit --only -m "feat(panel): la lista de incidentes se refresca sola cada 30 segundos" -- tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php app/Filament/Resources/Incidentes/Tables/IncidentesTable.php CHANGELOG.md
```

(Si el Paso 6 obligó a tocar `README.md`, agregar `README.md` al final de la lista de rutas de ese `git commit --only`.)

**Aceptación:**

- `getPollingInterval()` de la tabla de incidentes devuelve `'30s'` y el HTML de las cinco pestañas lleva `wire:poll.30s`.
- `CHANGELOG.md` cuenta las cinco mejoras y el efecto sobre la sesión; `DocumentacionAlDiaTest.php` pasa.

## Verificación final

Después del commit de la Tarea 5, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" sala-al-dia-y-patrullas final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final 'npm run test:js'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final 'npx tsc --noEmit'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final './vendor/bin/pint --test'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" sala-al-dia-y-patrullas final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (un solo proceso con toda la suite agota la memoria). `tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php` cae en la segunda mitad.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(panel): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/sala-al-dia-y-patrullas/reporte.md`: `git log --oneline -6` y las últimas 30 líneas de `verificacion.txt`.
- **UI: este plan no verifica nada en un navegador.** Queda para la revisión de rama (`revisor-a11y`), en `/consola/sala` a 390 × 844 y a 1440 × 900, en claro y en oscuro: (1) la insignia `+N` de «1 · Cola» y su contraste; (2) la franja «Patrullas en turno» con cero, una y varias patrullas, plegada y desplegada; (3) las pestañas de zona pegadas arriba al desplazar, con y sin un pánico activo, y que ningún control enfocado quede debajo (recorrido completo con teclado); (4) el menú «Más» con «Mi turno», «Eventos» y «Salir», foco atrapado y `Esc`; (5) que el tono del aviso nuevo se distinga del «por vencer» a oído. Y revisar `e2e/tests/consola-sala-foco-avisos.spec.ts` (mide controles tapados e incluye `nav[aria-label="Zonas de la sala"]`): con las pestañas ahora `sticky` puede necesitar un ajuste; este plan no corre Playwright.
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Lo que nunca se afloja

- **Una sola vía de consulta.** Todo lo nuevo pide el estado con `despachar({ tipo: 'reconciliar' })`. No se llama a `pedir()` ni a `fetch` desde `alDia.ts`, desde el efecto nuevo ni desde ningún componente. Nunca dos consultas en vuelo.
- **Sin sondeo en segundo plano.** Con la pestaña oculta no queda ningún temporizador de `alDia.ts`. El intervalo no baja de 60 s.
- **La contingencia no se toca.** Ni su intervalo de 10 s, ni su backoff, ni el 429, ni la sesión vencida. `contingencia.ts`, `echo.ts`, `store.ts` y `api.ts` no se modifican.
- **De `useSalaEnVivo.test.tsx` cambian DOS aserciones** (las del Paso 5.5 de la Tarea 1) y de `Sala.test.tsx` UNA (Paso 8 de la Tarea 4). Ningún otro test existente se edita, se borra ni se salta.
- **Ningún dato personal nuevo en pantalla ni en un anuncio.** El anuncio del aviso nuevo lleva folio y tipo, nunca dirección ni reportante. La franja de patrullas muestra el móvil, nunca nombres.
- **No se toca ninguna Data class** (`app/Data/**`), ni `generated.d.ts`, ni los eventos (`app/Events/**`), ni los canales. `PatrullaDeSalaData` viaja también al muro por `central.muro`: agregarle tripulación mostraría dotación en el televisor de la central.
- **El muro no cambia.** `pages/Muro.tsx` no recibe ni la franja, ni la insignia, ni el sonido; sólo se beneficia de la reconciliación, que vive en el hook compartido.
- **El sonido nunca es el único aviso** y respeta «Silenciado». El aviso nuevo no usa la sirena ni interrumpe la región `assertive` del pánico: va en `role="status"` (cortés).
- **Nada anima.** Ni la insignia ni la franja llevan clases `animate-*` ni transiciones.
- **La salida es POST con el historial borrado antes.** `cerrarSesion` conserva el orden `clearHistory` → `post`; «Salir» es un `<button type="submit">` dentro de un `<form>`, nunca un enlace.
- **Los permisos del cliente sólo esconden.** «Mi turno» y «Eventos» siguen protegidos por sus Gates en el servidor; este plan no toca rutas ni policies.
- **Las pestañas fijas no tapan el foco.** Si se cambia el alto de `ZonasDeLaSala`, se cambia el `3.5rem` de `Sala.tsx` en el mismo commit.
- **En el panel, sólo `->poll('30s')`** y sólo en la tabla de incidentes. No se baja el intervalo ni se agrega a otras tablas.

## Fuera de alcance

- **La tripulación en «Patrullas en turno»** (quién conduce y quién acompaña, por nombre o por rol). `PatrullaDeSalaData` no la trae y es la misma Data que reciben el muro (`MuroData`) y el canal `central.muro` (`TurnoActualizado`): sumarla exige decidir qué ve el televisor de la central (Ley 21.719), separar la Data de la sala de la del muro, cargar `ocupantes` en `ArmadorDeSala`, `TurnoActualizado` y `VehiculoActualizoPosicion`, regenerar tipos con `npm run types:generate` y revisar los tests de lista cerrada. Es un plan propio, con decisión del dueño.
- **«Salir», «Mi turno» y «Eventos» en la barra de ESCRITORIO de la sala.** Se pidió el menú «Más»; en escritorio se sigue saliendo por el Escritorio.
- **Reconciliar en la primera conexión del socket** (el hueco entre la carga de la página y la suscripción). Lo acota el respaldo de 60 s; cerrarlo del todo cambia más tests del hook.
- **Cambiar cuándo Echo declara «caído»** (`echo.ts`: armar el plazo también en `connecting`) y el texto de conexión de la barra.
- **Aviso del sistema operativo (Notification) y título de la pestaña para una denuncia nueva.** Hoy sólo los usan las alertas urgentes de plazo y el pánico (`AvisosDeSla.tsx`). Con la pestaña suspendida el navegador tampoco deja sonar: para avisar con la sala en segundo plano hace falta push con service worker, que es otra etapa.
- **Repetir el sonido de un aviso que nadie confirma.** Para eso ya está el plazo («por vencer», «vencido») de `alertas.ts`.
- **«Cercanas» sin posición** (el botón exige GPS de la patrulla y del incidente) y cualquier cambio en `TarjetaDeIncidente`, `ModalDeAsignacion`, `filtros.ts` o el mapa.
- **Tiempo real en el panel de Filament** (Reverb en la lista de incidentes), refresco de otras tablas o widgets, y cambiar la duración de la sesión.
- **La app de terreno**, el formulario público de denuncia, los eventos y canales del servidor, y los cupos de la API.
- **Playwright y la demo guiada** (`e2e/`, `demo/guiones/`): no se corren ni se actualizan acá; ver la nota de la verificación final.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.

PLAN_LISTO
