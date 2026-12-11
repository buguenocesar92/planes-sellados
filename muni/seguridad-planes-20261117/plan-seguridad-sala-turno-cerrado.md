# Plan

Que la sala de la consola descarte la posición tardía de un turno que ya vio cerrarse, para que un móvil con el turno cerrado no reaparezca en el mapa y en «Patrullas en turno». Va sobre `feature/claude-posiciones-en-vivo-20261118` (worktree `/tmp/ai-worktrees/seguridad-posiciones-en-vivo`), no sobre `develop`.

## Diagnóstico

Líneas sobre `c7c560a5` (`feature/claude-posiciones-en-vivo-20261118`).

- `App\Events\TurnoActualizado` es `ShouldBroadcastNow` (`app/Events/TurnoActualizado.php:40`): el cierre del turno sale en el acto. `App\Events\VehiculoActualizoPosicion` es `ShouldBroadcast` y va por la cola `posiciones` (`app/Events/VehiculoActualizoPosicion.php:23`, `:47-50`). Una posición que espera en esa cola puede llegar a la sala **después** del cierre.
- En la sala, `turno/actualizado` con `abierto: false` borra la patrulla (`resources/js/consola/sala/store.ts:429-441`) sin recordar que ese turno se cerró, y `aplicarPosicion()` (`store.ts:260-279`), usada por `patrulla/posicion` (`:399`) y `patrulla/posiciones` (`:409`), crea la patrulla para cualquier `turno_id` no nulo. Resultado: la posición tardía vuelve a crear al móvil con un turno que ya no existe, hasta la próxima reconciliación.
- Esta rama ya cerró la mitad del lado del cliente: `useSalaEnVivo.ts:379-390` vacía el búfer de posiciones ANTES de aplicar `turno/actualizado` (commit `54725361`). Eso no cubre la posición que todavía está en la cola del servidor.
- Un turno cerrado no se reabre (no hay ningún camino que ponga `cerrado_en` en null para `Turno`; los `turno_id` son autoincrementales): recordar el `turno_id` cerrado y descartar sus posiciones es seguro.
- Por qué en esta rama: reescribe exactamente esas líneas del store (`aplicarPosicion()` y el evento por lotes `patrulla/posiciones` no existen en `develop`). Hacerlo sobre `develop` chocaría al fusionar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un campo más en el estado del reductor y una condición en una función que ya existe.

## Tarea 1

**El store recuerda los turnos cerrados y descarta sus posiciones tardías.**

Archivos: `resources/js/consola/sala/store.ts`, `resources/js/consola/sala/store.test.ts`, `CHANGELOG.md`.

Reglas:
- `EstadoDeSala` gana `turnosCerrados: Record<number, true>` con un docblock que explica la carrera (cierre en el acto, posición por la cola `posiciones`); `estadoInicial()` lo inicia en `{}`.
- `aplicarPosicion(patrullas, p, turnosCerrados)`: devuelve las MISMAS `patrullas` (sin cambio de estado) si `p.turno_id === null` **o** `p.turno_id in turnosCerrados`. `patrulla/posicion` y `patrulla/posiciones` le pasan `estado.turnosCerrados`.
- `turno/actualizado` con `abierto: false` y el turno presente en `estado.patrullas`: además de borrarlo, agrega `[t.turno_id]: true` a `turnosCerrados`. Si el turno no estaba en la sala, sigue devolviendo el MISMO estado (lo cobra el test existente «un turno abierto agrega la patrulla…», última línea; no se cambia).
- `sala/cargar` conserva `turnosCerrados` (ya lo hace al usar `...estado`; no tocar).
- Nada cambia en `useSalaEnVivo.ts`, en el servidor ni en los payloads. Crece un `turno_id` por turno cerrado mientras la pestaña está abierta: decenas por día, sin tope necesario.
- CHANGELOG, en `### Corregido`: «**Un móvil con el turno cerrado ya no reaparece en la sala.** El cierre del turno llega a la sala en el acto y la posición del móvil pasa por la cola: una posición que esperaba en la cola llegaba después del cierre y volvía a dibujar al móvil hasta la siguiente actualización. Ahora la sala descarta la posición de un turno que ya vio cerrarse. Candado: `resources/js/consola/sala/store.test.ts`.»

Test de aceptación, al final de `resources/js/consola/sala/store.test.ts` (usa `reducir`, `estadoInicial` y `sala()` que ya están en el archivo; `sala([])` trae la patrulla del turno 7):

```ts
/*
 * Carrera de la sala (deuda técnica del 19-nov-2026): `TurnoActualizado` sale
 * en el acto (`ShouldBroadcastNow`) y `.vehiculo.posicion` pasa por la cola
 * `posiciones`. Una posición que esperaba en la cola puede llegar DESPUÉS del
 * cierre y volvía a crear al móvil en la sala, con un turno que ya no existe.
 * Un turno cerrado no se reabre: su posición tardía se descarta.
 */
describe('posición tardía de un turno ya cerrado', () => {
    const posicion = (turno_id: number, actualizado_en: string) => ({
        id: 3, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado: 'disponible', estado_label: 'Disponible',
        estado_despacho_para_mostrar: 'disponible', turno_id, latitud: -34.02, longitud: -70.71, actualizado_en,
    });
    const cerrar = (turno_id: number) => ({ tipo: 'turno/actualizado' as const, turno: { turno_id, abierto: false, patrulla: null } });

    it('una posición suelta que llega después del cierre no vuelve a crear al móvil', () => {
        const cerrada = reducir(reducir(estadoInicial(), { tipo: 'sala/cargar', sala: sala([]) }), cerrar(7));
        expect(cerrada.patrullas[7]).toBeUndefined();

        const tardia = reducir(cerrada, { tipo: 'patrulla/posicion', patrulla: posicion(7, '2026-09-22T10:05:00Z') });

        expect(tardia.patrullas[7]).toBeUndefined();
        expect(tardia).toBe(cerrada);
    });

    it('en un lote, la posición del turno cerrado se descarta y la de otro turno entra', () => {
        const cerrada = reducir(reducir(estadoInicial(), { tipo: 'sala/cargar', sala: sala([]) }), cerrar(7));

        const lote = reducir(cerrada, { tipo: 'patrulla/posiciones', patrullas: [posicion(7, '2026-09-22T10:05:00Z'), posicion(9, '2026-09-22T10:05:00Z')] });

        expect(lote.patrullas[7]).toBeUndefined();
        expect(lote.patrullas[9]).toMatchObject({ latitud: -34.02 });
    });

    it('una carga nueva de la sala no olvida los turnos cerrados', () => {
        const cerrada = reducir(reducir(estadoInicial(), { tipo: 'sala/cargar', sala: sala([]) }), cerrar(7));
        const recargada = reducir(cerrada, { tipo: 'sala/cargar', sala: { ...sala([]), patrullas: [], generado_en: '2026-09-22T10:10:00Z' } });

        expect(reducir(recargada, { tipo: 'patrulla/posicion', patrulla: posicion(7, '2026-09-22T10:11:00Z') }).patrullas[7]).toBeUndefined();
    });
});
```

Verificación:
bash "$S/verificar.sh" sala-turno-cerrado 1 --rojo 'npx vitest run resources/js/consola/sala/store.test.ts'
bash "$S/verificar.sh" sala-turno-cerrado 1 'npx vitest run resources/js/consola/sala/'
bash "$S/verificar.sh" sala-turno-cerrado 1 'npx tsc --noEmit'

Commit: `fix(sala): la posición tardía de un turno ya cerrado no vuelve a mostrar al móvil`

## Tarea final

Cada comando con bash "$S/verificar.sh" sala-turno-cerrado final '<cmd>':
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .

(Cambio sólo del reductor, sin cambio visual: no hace falta Playwright.)

## Fuera de alcance

- El caso de un turno que se abre y se cierra mientras la sala no lo tenía (por ejemplo, entre dos recargas) y cuya posición llega después: el cierre de un turno desconocido sigue sin cambiar el estado, como cobra el test existente. Lo corrige la reconciliación siguiente.
- Ordenar en el servidor la difusión de la posición respecto del cierre (por ejemplo, descartar en el job una posición de un turno ya cerrado): complementa esto, pero es otro plan.
- Cualquier cambio en `useSalaEnVivo.ts`, el búfer o el muro.

PLAN_LISTO
