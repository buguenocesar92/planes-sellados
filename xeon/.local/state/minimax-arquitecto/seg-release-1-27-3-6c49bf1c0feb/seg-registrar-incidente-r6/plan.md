# seg-registrar-incidente-r6 — la tarjeta nueva queda a la vista sin mover la ventana

Worktree `/home/cesar/ai-worktrees/seg-registrar-incidente`, rama `feature/registrar-incidente-sala`, base = HEAD actual. Sin push. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-registrar-incidente-r5.md`).

## Diagnóstico

1. **Se mueve la ventana entera.** `resources/js/consola/sala/enfocarTarjeta.ts:81` desplaza con `destino.scrollIntoView({ block: 'center' })`. La cabecera del mismo archivo (`:14-20`, D49) explica por qué está prohibido: `scrollIntoView` también mueve la ventana, la barra de la sala sube y queda una banda vacía abajo. `Sala.tsx:355` dice que la sala nunca mueve la ventana.
2. **Mock que no se restaura.** `resources/js/consola/pages/Sala.test.tsx:188` pisa `Element.prototype.scrollIntoView` y no lo restaura, y no prueba el caso `prefers-reduced-motion`.
3. **Aserción débil.** `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php:441`: `not->toMatch('/campo direccion/')` deja de coincidir con solo una tilde. La línea 434 ya compara el mensaje exacto.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se cambia cómo se desplaza un contenedor.

## Tarea 1 — Desplazar solo el contenedor de la columna

1. **Tests primero (rojo, Vitest):**
   - **(s1)** Tras registrar:
     - `window.scrollTo` y `scrollIntoView` **no** se llaman (espiarlos, con `vi.spyOn` y `mockRestore` en `afterEach`);
     - el `scrollTop` del contenedor desplazable de la columna de la tarjeta cambia para que la tarjeta quede dentro de su área visible. Medir con `getBoundingClientRect` mockeado o con la utilidad que ya use el archivo para D49.
   - **(s2)** Con `prefers-reduced-motion: reduce` (`matchMedia` mockeado), el desplazamiento es inmediato: sin `behavior: 'smooth'`.
   - **(s3)** El foco queda en la tarjeta nueva (`document.activeElement`) con `focus({ preventScroll: true })`.
2. **Implementación** en `enfocarTarjeta.ts`:
   - Buscar el ancestro desplazable de la tarjeta: el primero con `overflow-y: auto|scroll` y `scrollHeight > clientHeight`.
   - Calcular el `scrollTop` que centra la tarjeta, o que la deja visible con el mínimo movimiento, y asignarlo con `scrollTo({ top, behavior })` **sobre ese contenedor**. Nunca sobre `window`.
   - Enfocar con `preventScroll: true`.
   - Si la tarjeta está en una pestaña de móvil que la oculta (lista con altura 0, el defecto que decide César), no hacer nada más que enfocar.
   - Actualizar el comentario D49.
3. Corregir el mock de `Sala.test.tsx:188` para que se restaure en `afterEach`.
4. En `RegistrarIncidenteEnSalaTest.php:441`, cambiar a una comprobación robusta, por ejemplo que el mensaje no contenga el nombre técnico del atributo ignorando tildes, o borrarla si duplica la línea 434. Anotar cuál de las dos se eligió.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r6 1 [--rojo] '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/sala resources/js/consola/pages/Sala.test.tsx resources/js/consola/components/sala/ModalDeRegistro.test.tsx resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx'`
- `verificar.sh seg-registrar-incidente-r6 1 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php'`

Commit: `fix(sala): la tarjeta nueva se muestra desplazando su columna, sin mover la ventana`.

## Verificación final

- `verificar.sh seg-registrar-incidente-r6 final '<el Vitest de la Tarea 1>'`
- `verificar.sh seg-registrar-incidente-r6 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-registrar-incidente-r6 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

La lista vacía en móvil y el color del botón en oscuro (los decide César), push, PR y merge.

## Crítica del plan

Ronda mínima por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
