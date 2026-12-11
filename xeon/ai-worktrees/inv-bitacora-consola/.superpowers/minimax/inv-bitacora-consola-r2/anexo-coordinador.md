# Anexo del arquitecto (3-dic): revisión 3 de Codex

## Punto 1: NO se revierte (decisión del arquitecto)

El cambio en `e2e/tests/accesibilidad-consola-bitacora.spec.ts` (commit `7d0dd10`) lo hizo el arquitecto, no el
constructor, después de una ronda de CI:

- el `catch` silencioso pasa a lanzar «No pude sembrar…»;
- `test.skip(cuantas === 0)` pasa a ser `expect(cuantas, …).toBeGreaterThan(0)`.

Motivo: con el `skip`, el test de aceptación podía pasar en verde **sin haber probado nada** si la siembra fallaba. El
cambio solo endurece el test protegido: no quita ninguna aserción ni relaja ningún criterio. Revertirlo «byte a byte»
reabriría ese verde falso. **No toques ese archivo.**

## Punto 2: corrígelo

En `tests/Feature/Consola/BitacoraLegibleTest.php:209-218`, agrega `expect($eventos)->not->toBeEmpty()` antes del
`foreach`. Conserva las comprobaciones de ausencia del nombre y del id.

Primero un rojo que demuestre que hoy pasa con una respuesta vacía; si no puedes provocarlo sin tocar código de la
aplicación, deja escrito por qué. Después el verde:

```bash
bash $S/verificar.sh inv-bitacora-consola-r2 5 '~/bin/carga-segura inv-bitacora -- /home/cesar/ai-worktrees/.herramientas/inv-bitacora-pest.sh tests/Feature/Consola/BitacoraLegibleTest.php'
```

- Lanza `verificar.sh` en **segundo plano** y no lo cortes aunque `carga-segura` tarde.
- Commit: `PHPSTAN_HOOK_OMITIR=1 git -c core.fsmonitor=false commit --only -m '…' -- tests/Feature/Consola/BitacoraLegibleTest.php`.
- Sin push, sin Docker y sin `skip`.

## Revisión 4 (Codex): aceptada con desacuerdo (3-dic)

- Punto 2 cerrado en `d286612` (rojo y verde de la tarea 5; CI 5/5 en pass, `headRefOid=HEAD=d286612`).
- Codex repitió el punto 1 (revertir `7d0dd10`). Se rechaza: revertirlo reabre el falso verde del `test.skip`.
- Decisión de CEREBRO (3-dic): opción (a), se mantiene `7d0dd10`. Su revisión del diff vale como confirmación de otra
  casa que Codex. Condición antes del merge: comprobar que el CI corrió con `7d0dd10` incluido y que la siembra del spec
  no lanza error en CI; si lanza, es un defecto real y se corrige.
