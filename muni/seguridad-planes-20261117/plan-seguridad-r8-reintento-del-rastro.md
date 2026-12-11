# Plan

Corregir la regresión que rompe el escenario de terreno 03 (cupo y caída) en la integración R8: tras un 429 del rastro, la app no reanuda el envío cuando vence el `Retry-After`, sino a los 60 s.

## Diagnóstico

- Introducida por `cf5f2071` («el vaciado de las acciones espera sólo a su cupo»). Comprobado en local: el escenario 03 pasa en `cf5f2071^` y falla en HEAD; en los últimos 15 runs de CI de otras ramas siempre pasó.
- `resources/app-terreno/terreno-nativo.js:935`: el reintento de `sincronizarCuandoSePueda()` se programa con `esperaDelServidorMs('acciones')`. Si solo queda rastro, la espera de acciones es 0 y cae a `ESPERA_ENTRE_REINTENTOS = 60_000`; ese `noAntesDe` además bloquea `pedirVaciado()` (`terreno-nativo.js:960-964`).
- `resources/app-terreno/api.js` (~1424, `entregarLoPendiente()`): ya calcula `rastroEnCola`; falta saber si quedan acciones.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es elegir el cupo correcto para el reintento.

## Tarea 1

- `api.js`: `let accionesEnCola = false`, asignado junto a `rastroEnCola` en `entregarLoPendiente()` con `quedan.some((a) => a.ruta !== RUTA_DE_UBICACION)`, puesto en `false` en `olvidarEsperas()`, y exporta:

```js
export function esperaDelReintentoMs() {
    return esperaDelServidorMs(accionesEnCola || ! rastroEnCola ? 'acciones' : 'rastro');
}
```

- `terreno-nativo.js:935`: usa `esperaDelReintentoMs()` (con su import) en vez de `esperaDelServidorMs('acciones')`.
- Test nuevo en `resources/app-terreno/vaciado-cupo.test.ts` (mismo `servidorFalso` y reloj falso del archivo): solo rastro en la cola, `ubicacion/lote` responde 429 con `retryAfter: '20'`; a los 19 s no hubo pedido nuevo a `ubicacion/lote`; a los 21 s sí. El test existente del pánico (rastro con 300 s, pánico reintenta al minuto) sigue en verde. No cambies la forma del resultado de `vaciarCola()`.

Verificación:

```bash
bash "$S/verificar.sh" r8-reintento-del-rastro 1 --rojo 'npx vitest run resources/app-terreno/vaciado-cupo.test.ts'
bash "$S/verificar.sh" r8-reintento-del-rastro 1 'npx vitest run resources/app-terreno/vaciado-cupo.test.ts'
bash "$S/verificar.sh" r8-reintento-del-rastro 1 'tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/03-cupo-y-caida.escenario.ts'
```

Commit: `fix(terreno): el rastro se reanuda al vencer su propia espera y no a los 60 s`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" r8-reintento-del-rastro final '<comando>'`:

```bash
npm run test:js
npx tsc --noEmit
tools/escenarios-terreno/correr.sh
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG. No corras dos suites a la vez.

## Fuera de alcance

- `medicion.test.ts › con turno: arranque y percentiles…` (inestable en la corrida completa, pasa solo; plan aparte si persiste).

PLAN_LISTO
