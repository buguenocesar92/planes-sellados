# seg-tel-f5b-r4 — El seguidor de transcripción no repite pedidos sin progreso

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. Sin push.

## Diagnóstico (revisión Opus de `seg-tel-f5b-r3`)

En `resources/js/consola/sala/transcripcionEnVivo.ts`, después de cada GET que sale bien, `pedirFragmentos` vuelve a pedir si `seguimiento.anunciada > ultimaSecuencia(...)` (`:37`). No comprueba que el GET haya traído algo nuevo. Esto pasa en dos casos:
- **La llamada no está en el store.** `sala/cargar` no carga `llamadas1511` (`store.ts:431-445`), así que después de una recarga la sala puede recibir avisos de una llamada que no conoce. `aplicarFragmentos` los descarta y `ultimaSecuencia` queda en -1.
- **El GET devuelve `fragmentos: []`.**

En los dos casos el GET se repite sin pausa hasta el 429 de `throttle:consola`. Ese límite es compartido con todas las acciones de la sala (despachar, registrar). Cada aviso nuevo, aproximadamente cada 3 s, vuelve a arrancar el bucle. Además, el callback de `crearSeguidorDeTranscripcion` (`:54`) no ignora avisos de llamadas que la sala no tiene.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Son dos guardas de progreso en una función existente, con sus tests.

## Tarea 2 — Guardas de progreso

1. En el callback que devuelve `crearSeguidorDeTranscripcion` (`:54`), la condición de `return` temprano pasa a ser:
   `!leerEstado().llamadas1511.some((l) => l.id === aviso.llamada_id) || aviso.secuencia <= ultimaSecuencia(...) || seguimiento.enVuelo`.
2. En `pedirFragmentos`:
   - antes del `await`, guardar `const antes = ultimaSecuencia(leerEstado().transcripciones1511, llamadaId)`;
   - después, calcular `const despues = ultimaSecuencia(...)`;
   - y `sigue = despues > antes && seguimiento.anunciada > despues`.
3. Tests nuevos en `resources/js/consola/sala/transcripcionEnVivo.test.tsx`:
   - un aviso de una llamada que no está en `llamadas1511` no hace ningún `pedir`;
   - con `pedirFalso.mockResolvedValue({ fragmentos: [] })` y un aviso de secuencia 3 para L1 (presente en el store), después de varios `await vaciar()`, `pedirFalso` se llamó **exactamente una vez**.
   - Los tests existentes siguen en verde: el caso de huecos (pide `desde = última + 1`), el de un solo pedido en vuelo y el de repetir al terminar si llegó otro aviso, este último **solo con progreso**.

**Rojo primero:** con los dos tests nuevos escritos y sin el arreglo, registrar con `--rojo` el comando de Vitest de abajo. Después, arreglo y verde con el comando idéntico.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r4 2 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r4 2 '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`

Commit: `fix(sala): el seguidor de transcripción no repite pedidos sin progreso ni sigue llamadas ajenas a la sala`.

## Verificación final

- `verificar.sh seg-tel-f5b-r4 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r4 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r4 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r4 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**, sin cambiar código entre una corrida y otra.
- Si un test **ajeno** a F5b vence por tiempo, repetir una vez. Si sigue fallando, anotar y detenerse sin tocarlo.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- No tocar archivos que no sean de F5b.

## Fuera de alcance

Cargar `llamadas1511` en `sala/cargar` (es otro comportamiento; se anota para después), el backend, push, PR y merge.

## Crítica del plan

Aplica la corrección exacta de Opus. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus todo F5b (base `ac32c474`) y Codex confirma.

PLAN_LISTO
