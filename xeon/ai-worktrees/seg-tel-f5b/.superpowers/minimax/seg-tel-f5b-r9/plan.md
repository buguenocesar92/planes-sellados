# seg-tel-f5b-r9 — Hallazgos de la segunda casa (Gemini) sobre r8

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual (3169d7c3 + plan). Sin push.

## Diagnóstico (Gemini, segunda casa sobre `f1185047...HEAD`; log `_logs/gemini2-gem-f5b-r8.md`)

1. **Tarjetas aplastadas con dos llamadas o más.** `TarjetaLlamada1511.tsx:37` agrega `min-h-0` al `<li>` cuando hay fragmentos. El `<ul>` (en `Tablero.tsx`) es `flex flex-col gap-2 overflow-y-auto`. Con varias llamadas, los `li` encogen por debajo de su contenido (`flex-shrink: 1` con `min-height: 0`) y se solapan, en vez de que la lista haga scroll. El E2E de r8 solo probó una llamada.
2. **La máscara tapa el foco y el borde (WCAG 2.4.7 y 1.4.11).** En `TranscripcionEnVivo.tsx:74`, `consola-desvanecido-superior` (`consola.css:647-649`, `mask-image`) se aplica al mismo `div role="log"` focusable que tiene el borde y el `focus-visible:outline-offset-2`. `mask-image` recorta todo lo que pinta el elemento: el anillo de foco (que va fuera del borde) desaparece y el borde superior se funde. El cambio del arquitecto en r8 pedía el borde visible con ≥3:1.
3. **Temporizadores del seguidor sin limpiar.** `transcripcionEnVivo.ts:26-89`: el seguidor no expone limpieza. Al desmontar `useSalaEnVivo` (`useSalaEnVivo.ts:442-490`), o al perder `escucharTelefonia`, quedan `setTimeout` pendientes y respuestas tardías que escriben en el store. Además, `porLlamada` guarda entradas de llamadas ajenas a la sala y nunca las poda.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque son tres correcciones locales (una clase de layout, mover una máscara a un nodo interno y un `soltar()` en un objeto que ya existe).

## Docker permitido

Solo para levantar la base y Redis de prueba a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh` y para el entorno E2E del propio worktree (contenedores con prefijo `seg-f5b-`). Ningún otro contenedor.

## Tarea 1 — La lista hace scroll y las tarjetas no se aplastan

- La tarjeta con transcripción no encoge por debajo de su contenido mínimo legible. Quitar el `min-h-0` del `<li>` y dejar el control de alto en la región (`max-h-40` ya acota la transcripción). Si el desborde de r8 vuelve, la solución es `shrink-0` en cada `li` con el `ul` como único contenedor con scroll, no `min-h-0`.
- **Tests:**
  - Vitest en `Tablero.test.tsx` o `TarjetaLlamada1511.test.tsx`: con dos llamadas, una con fragmentos, ningún `li` lleva `min-h-0` y todos llevan `shrink-0` (o la clase equivalente elegida).
  - E2E en `e2e/tests/consola-sala-llamada-1511.spec.ts` (o junto al test de r8): a 1440×900 con **dos** llamadas contestadas y una con transcripción, los rectángulos de los `li` no se solapan (`bottom` del primero ≤ `top` del segundo), cada `li` mide al menos el alto de su contenido (`scrollHeight <= clientHeight + 1`), el `ul` hace scroll si no cabe y `document.documentElement.scrollWidth <= innerWidth`.
- **Rojo primero** con el Vitest y el E2E, antes del arreglo.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r9 1 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- E2E con el comando del E2E de r8 (el mismo script de entorno del worktree), con `[--rojo]` primero.

Commit: `fix(sala): con varias llamadas las tarjetas del 1511 no se aplastan; la lista hace scroll`.

## Tarea 2 — El foco y el borde de la transcripción siempre visibles

- Mover el desvanecido a un nodo interno: el `div role="log"` conserva el borde, el foco y el scroll, y el contenido va en un hijo que lleva `consola-desvanecido-superior` cuando `arriba` es verdadero. Alternativa válida: implementar el desvanecido con un pseudo-elemento superpuesto que no recorte el borde ni el outline. Nada de estilos inline (CSP).
- **Tests:**
  - Vitest: el nodo con `role="log"` nunca lleva la clase `consola-desvanecido-superior`; un hijo sí la lleva cuando el scroll está arriba.
  - E2E: con la región enfocada por teclado y desplazada, `getComputedStyle(region).maskImage === 'none'` y el `outline-style` no es `none`. En oscuro, el contraste del borde contra el fondo de la tarjeta es ≥ 3:1, calculado con `getComputedStyle`.

Verificación: los mismos comandos de la Tarea 1, con el número 2.

Commit: `fix(sala): el desvanecido de la transcripción ya no tapa el anillo de foco ni el borde`.

## Tarea 3 — El seguidor se suelta al desmontar

- `crearSeguidorDeTranscripcion` devuelve también `soltar()`: cancela los temporizadores pendientes, marca el seguidor como soltado (una respuesta que llega después no escribe en el store) y vacía `porLlamada`. `useSalaEnVivo` lo llama en el cleanup del efecto y al perder `escucharTelefonia`.
- `porLlamada` no crea entradas para llamadas que no están en `llamadas1511`, y borra la entrada de una llamada cuando sale del store.
- **Tests Vitest con timers falsos:**
  - después de `soltar()`, avanzar los timers no llama a `pedir`, y una promesa pendiente que se resuelve no cambia el store;
  - un aviso de una llamada ajena no deja entrada en `porLlamada` (exponer un contador o tamaño solo para el test, o comprobarlo por comportamiento);
  - siguen en verde los tests de r4/r6.

Verificación:
- `verificar.sh seg-tel-f5b-r9 3 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r9 3 '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`

Commit: `fix(sala): el seguidor de la transcripción se suelta al desmontar y no guarda llamadas ajenas`.

## Verificación final

- `verificar.sh seg-tel-f5b-r9 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r9 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r9 final '~/bin/carga-segura seg-f5b-build -- npm run build'`
- el E2E de las Tareas 1 y 2, en verde
- `verificar.sh seg-tel-f5b-r9 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r9 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico; un test ajeno que vence por tiempo se repite una vez y, si sigue, se anota en `reporte.md` sin tocarlo.
- `verificacion.txt` es **de solo anexar**: nunca editar líneas existentes.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- Sin estilos inline.
- Si quedan `public/storage` u otros enlaces simbólicos creados por el entorno, borrarlos antes de terminar.
- Detener los contenedores propios al terminar, por nombre.

## Fuera de alcance

El backend, el diseño aprobado por César (ancho de columna, borde, «Ir a lo último»), push, PR y merge.

PLAN_LISTO
