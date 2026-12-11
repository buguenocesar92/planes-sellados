# seg-tel-f5b-r8 — Diseño de la transcripción en la Sala según la parada de diseño con César

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. Sin push. Manda la skill `inertia-react-design` (tokens, WCAG 2.2 AA, sin hex en TSX, sin `style` inline generado por JS, CSP sin `unsafe-inline`).

## Diagnóstico (capturas en `/home/cesar/ai-worktrees/_capturas/f5b/`, decisiones de César del 1-dic)

1. **Columna estrecha.** En `resources/js/consola/components/sala/Tablero.tsx:187-190` las tres columnas (`Pendientes`, `En curso`, `ColumnaDeLlamadas1511`) son `flex-1`. A 1440 px la tarjeta mide unos 208 px y cada frase ocupa 3 o 4 líneas.
2. **Borde invisible en oscuro.** En `TranscripcionEnVivo.tsx`, la región usa `bg-superficie-2` sin borde, y en oscuro casi no se distingue de la tarjeta (`bg-superficie`).
3. **Primera línea cortada.** Al seguir el final, la línea superior visible de la región (`max-h-40`) queda cortada a media altura.
4. **El botón se llama «Ir al final»**; César pidió «Ir a lo último». La pausa al subir el scroll ya existe (`alFinal`).
5. **Desborde aparente en escritorio.** En `escritorio-claro.png`, la tarjeta llega al borde inferior de la ventana sin su borde inferior: parece desbordar la columna. `ColumnaDeLlamadas1511` (`Tablero.tsx:72`) usa `min-h-0 flex-1` y la de incidentes usa `xl:min-h-0`. Hay que reproducirlo y hallar la causa, por ejemplo un `ul` con `overflow-y-auto` sin alto acotado o un `li` cortado por un ancestro con `overflow-hidden`.

**Decisiones de César (vía dev-ec) y del arquitecto:**
- **(1)** Desde `lg`, si alguna llamada visible tiene fragmentos de transcripción, la columna del 1511 crece al doble: `flex-[2]` frente a `flex-1` de las otras. Sin transcripción vuelve a `flex-1`.
  - Todas las columnas llevan `min-w-0`, para que nada fuerce scroll horizontal.
  - La transición es `motion-safe:transition-[flex-grow] motion-safe:duration-200`. Con `prefers-reduced-motion` no hay transición.
  - El dato «hay transcripción» sale del store, con el mismo selector que usa `TarjetaLlamada1511` para sus `fragmentos`. Se calcula en `Tablero` y se pasa como clase, nunca como `style` inline.
- **(2)** La región lleva el borde `border border-borde-control`. Ese token ya existe (`--consola-borde-control`, `resources/css/consola.css:186` y `:305`) y está pensado para UI de 3:1. **Test de contraste** en los dos modos: borde contra `--color-superficie` ≥ 3:1. Sigue el patrón de `resources/js/consola/botonRegistrarContraste.test.ts`. Si en algún modo no llega a 3:1, no se inventa un hex: se anota en `reporte.md` y el arquitecto decide.
- **(3)** **La línea cortada se resuelve con un desvanecido superior.**
  - Cuando la región no está arriba del todo (`scrollTop > 0`), se agrega una clase con `mask-image: linear-gradient(to bottom, transparent, #000 1.25rem)`.
  - Va como utilidad de Tailwind o como clase en `consola.css`. **Nunca** como `style` inline.
  - La línea parcial queda como un fundido intencional.
  - Se mantiene la pausa: al subir, deja de seguir el final y aparece el botón **«Ir a lo último»**. Al pulsarlo vuelve abajo, retoma el seguimiento y el foco pasa a la región, como hoy.
- **(4)** El aviso de errores queda tal cual.
- **(5)** El desborde se corrige en su causa. No se corrige con `overflow-hidden` encima.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Son clases condicionales, un token existente, un botón renombrado y un arreglo de layout.

## Tarea 1 — Columna que se ensancha y sin desborde

1. En `Tablero.tsx`:
   - calcular `conTranscripcion` desde el store;
   - pasar las clases `lg:flex-[2]` o `lg:flex-1` a `ColumnaDeLlamadas1511`, con `min-w-0` en las tres columnas y la transición `motion-safe`.
2. Reproducir y corregir el desborde de la tarjeta (punto 5 del diagnóstico) y documentar la causa en `reporte.md`.
3. **Tests (Vitest, `Tablero.test.tsx`):**
   - sin fragmentos, la columna del 1511 tiene `lg:flex-1` y no `lg:flex-[2]`;
   - con una llamada con fragmentos tiene `lg:flex-[2]`;
   - las columnas de incidentes conservan `lg:flex-1`, y las tres tienen `min-w-0`;
   - la transición solo existe bajo `motion-safe:`.
4. **Test E2E (Playwright, junto a las e2e de la sala, por ejemplo `e2e/tests/consola-sala-*.spec.ts`):**
   - a 1440×900 con una llamada con transcripción: `document.documentElement.scrollWidth <= innerWidth`;
   - el `getBoundingClientRect().bottom` de la tarjeta no pasa el `bottom` de su lista con scroll.
   - Si montar el E2E con llamada exige infraestructura que no existe en las e2e actuales, anotarlo en `reporte.md` y cubrir la medida con Vitest + jsdom hasta donde se pueda. **No inventar** fixtures de backend fuera de F5b.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r8 1 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`

Commit: `feat(sala): la columna del 1511 se ensancha mientras hay una transcripción en vivo`.

## Tarea 2 — Región de transcripción: borde, desvanecido y «Ir a lo último»

1. En `TranscripcionEnVivo.tsx`:
   - agregar `border border-borde-control` a la región;
   - aplicar el desvanecido superior cuando `scrollTop > 0`, con un estado `arriba` que se actualiza en `alDesplazar` y tras el auto-scroll;
   - renombrar el botón a «Ir a lo último»;
   - actualizar el comentario de cabecera.
2. **Tests (Vitest, `TranscripcionEnVivo.test.tsx`):**
   - con la región arriba del todo no hay clase de desvanecido; al desplazar (`scrollTop = 40` + evento `scroll`) sí la hay;
   - subir el scroll muestra «Ir a lo último»; al pulsarlo desaparece, `scrollTop === scrollHeight` y el foco queda en la región;
   - con la región pausada, un fragmento nuevo **no** mueve `scrollTop`;
   - el texto «Ir al final» ya no existe;
   - **test de contraste** del borde (`--consola-borde-control` contra `--color-superficie` en claro y en oscuro) ≥ 3:1, leyendo los valores de `resources/css/consola.css` como hace `botonRegistrarContraste.test.ts`.

Verificación:
- `verificar.sh seg-tel-f5b-r8 2 [--rojo] '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r8 2 '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`

Commit: `feat(sala): la transcripción tiene borde visible, desvanece la línea cortada y ofrece «Ir a lo último»`.

## Verificación final

- `verificar.sh seg-tel-f5b-r8 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r8 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r8 final '~/bin/carga-segura seg-f5b-build -- npm run build'`
- `verificar.sh seg-tel-f5b-r8 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r8 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- Si un test **ajeno** vence por tiempo, repetir una vez; si sigue fallando, anotar y detenerse sin tocarlo.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- No tocar tests ajenos ni el backend.
- Sin hex nuevos en TSX.
- Sin `style` inline.

## Fuera de alcance

Las capturas nuevas (las hace el arquitecto después), el backend, el aviso de errores, cargar `llamadas1511` en `sala/cargar`, push, PR y merge.

## Crítica del plan

Aplica la parada de diseño de César. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus todo F5b (base `ac32c474`) y Codex confirma.

PLAN_LISTO
