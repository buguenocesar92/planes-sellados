# Plan

Que el CI de main de R9 (PR #288) vuelva a verde: la E2E `e2e/tests/publico-denuncia-pwa.spec.ts:199`
(«tabulando por toda la página ningún campo con foco queda tapado por la cabecera pegajosa») falla de forma
determinista en las 8 combinaciones (React apagada/encendida × teléfono/escritorio, con reintento), con
`elementos con foco tapados por la cabecera pegajosa (WCAG 2.4.11): a (paso 0)`.

## Diagnóstico

- El paso 0 (primer Tab) es el enlace «Saltar al formulario» que agregó la rama de accesibilidad de la denuncia:
  `resources/views/components/denuncia/marco.blade.php:44-48` y `resources/js/publico/components/denuncia/Marco.tsx:55-61`.
  Es `fixed left-4 top-[-100vh] z-50 … focus:top-4`: con foco queda en 16 px y mide `min-h-11` (44 px), así que su
  caja se SOLAPA con la cabecera `sticky top-0 z-20` (`marco.blade.php:63`), que con la página arriba empieza bajo la
  barra de gobierno y la franja (~49 px). Como es `z-50`, se pinta ENCIMA de la cabecera: no está tapado.
- La prueba de `publico-denuncia-pwa.spec.ts:236-241` marca `tapado` si lo pintado en el centro es de la cabecera
  **o** si las cajas se solapan geométricamente (`caja.top < cabecera.bottom && caja.bottom > cabecera.top`). La
  segunda condición no distingue «encima» de «debajo».
- `e2e/tests/denuncia-foco-no-oculto.spec.ts:86-93` ya documenta y excluye este caso a propósito («el enlace para
  saltar al formulario … se pinta ENCIMA de la cabecera, así que la comparación con el borde de la cabecera no le
  corresponde») y `:297` prueba que aparece al recibir el foco. Las dos ramas pasaban por separado; el choque nació
  al integrarlas en R9.
- WCAG 2.4.11 (Focus Not Obscured, mínimo): el componente con foco no puede quedar **enteramente oculto por contenido
  del autor**. Lo que se pinta encima de la cabecera no está oculto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es afinar el criterio de una medición en una prueba.

## Tarea 1

Que la prueba mida «tapado» como lo define 2.4.11, sin aflojarla para los controles que sí pueden quedar debajo.

- En `e2e/tests/publico-denuncia-pwa.spec.ts`, dentro del `page.evaluate` del recorrido (`:213-243`):
  - Calcula si el elemento con foco está **pintado encima**: para el centro y las cuatro esquinas de su caja
    (cada esquina 2 px hacia adentro, recortadas al viewport), `document.elementFromPoint(x, y)` devuelve el propio
    `activo` o un descendiente suyo (`activo.contains(encima)`). Sólo si los CINCO puntos cumplen, está encima.
  - `tapado` = `!cabecera.contains(activo) && !pintadoEncima && (bajoLaCabecera || solapa)`, con `solapa` igual a la
    condición geométrica actual. Es decir: un control que se solapa con la cabecera y NO está pintado encima sigue
    contando como tapado, igual que hoy.
  - Comentario corto que cite 2.4.11 y `denuncia-foco-no-oculto.spec.ts` (mismo criterio).
- En el mismo `test(...)`, después del recorrido, una aserción positiva para que el cambio no esconda el enlace:
  vuelve a `page.goto('/denuncia')`, un Tab, y exige que el activo sea el enlace `getByRole('link', { name: 'Saltar al
  formulario' })`, que `toBeVisible()` y que el elemento pintado en su centro sea él mismo.
- **Prohibido**: tocar `marco.blade.php`, `Marco.tsx`, el CSS, `denuncia-foco-no-oculto.spec.ts`, bajar el número de
  pasos, quitar `bajoLaCabecera`, o excluir el enlace por nombre/selector.

Verificación (con la app levantada como en el CI o como el carril `denuncia-a11y-produccion` de
`/tmp/ai-worktrees/seguridad-rend-panel-r6/.superpowers/minimax/denuncia-a11y-produccion/verificacion.txt`, con su
propio contenedor y puerto; cuenta en `reporte.md` cómo la levantaste):

```bash
bash "$S/verificar.sh" foco-salto-denuncia 1 --rojo 'cd e2e && BASE_URL=<url> npx playwright test tests/publico-denuncia-pwa.spec.ts -g "tabulando por toda la página" --no-deps --reporter=list'
bash "$S/verificar.sh" foco-salto-denuncia 1 'cd e2e && BASE_URL=<url> npx playwright test tests/publico-denuncia-pwa.spec.ts -g "tabulando por toda la página" --no-deps --reporter=list'
bash "$S/verificar.sh" foco-salto-denuncia 1 'cd e2e && BASE_URL=<url> npx playwright test tests/publico-denuncia-pwa.spec.ts tests/denuncia-foco-no-oculto.spec.ts --no-deps --reporter=list'
bash "$S/verificar.sh" foco-salto-denuncia 1 'cd e2e && npx tsc --noEmit -p tsconfig.json'
```

Salida esperada: el rojo falla con `a (paso 0)` (las 8 combinaciones con el interruptor `denuncia-en-react` apagado y
encendido, como en el CI); el verde pasa; los dos specs completos pasan.

Prueba de que la prueba sigue mordiendo (en `reporte.md`, sin commitearlo): baja temporalmente el `z-50` del enlace a
`z-10` en `marco.blade.php`, corre el verde y muestra que falla con `a (paso 0)`; restáuralo con `git checkout --`.

Commit: `test(denuncia): el foco que se pinta encima de la cabecera no cuenta como tapado (WCAG 2.4.11)`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" foco-salto-denuncia final '<comando>'`:

```bash
cd e2e && BASE_URL=<url> npx playwright test tests/publico-denuncia-pwa.spec.ts tests/denuncia-foco-no-oculto.spec.ts tests/publico-accesibilidad.spec.ts --no-deps --reporter=list
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG.

## Fuera de alcance

- Las fallas sueltas de un solo intento en `vecino-vincular.spec.ts:65` y `vecino-inicio.spec.ts:139` (distintas en
  cada intento: inestabilidad, no este choque). Anótalas en `reporte.md` si las ves.
- Cambiar el enlace de salto, la cabecera o su CSS.

PLAN_LISTO
